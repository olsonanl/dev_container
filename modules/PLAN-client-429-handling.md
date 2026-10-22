# Plan: HTTP 429 handling in the BV-BRC clients

**Status:** client work still **proposed, nothing implemented** (re-verified 2026-10-21).
**§8 Phase 1 is DONE** — the alpha image exists and resolves to alpha, 2026-10-22.
**Spec:** `BV-BRC/BV-BRC-API` `Docs/CLIENT-429.md` (2026-10-16, normative)
**Date:** 2026-10-19 · status re-checked 2026-10-21 · Phase 1 result and the
429/503 split decision added 2026-10-22

---

## Context

The data API is adding admission control: when concurrent *heavy* requests exceed the
pool, it sheds them with `429 Too Many Requests` and a `Retry-After` header. Solr's own
circuit breakers and rate limiter emit the same thing, and `app.js`'s terminal error
handler now propagates `Retry-After` for both origins (`app.js:273-279` — the Solr half
was missing until 2026-10-16).

**Admission control is currently disabled on the live API specifically because no client
implements the contract.** Implementing it here is what unblocks enabling it.

The urgency is not politeness. Retry amplification was identified as the cause of the
2026-06-05 coordinator crash, and a 429 is most dangerous precisely when it is mishandled:
the server sheds load, the client hammers, the condition worsens. The spec names
**`P3DataAPI` as the highest-priority client** — it issues `limit(25000)` on every
`query_cb`, so *every* query it makes is heavy-classified and shed-eligible.

Current state, measured:

| | today |
|---|---|
| **Go SDK** | **429 is a hard, immediate failure.** `doQueryRequest` retries `>= 500` but returns anything `>= 400` straight to the caller (`api/client.go:330-334`), so one shed page kills a multi-hour dump. `Retry-After` appears **nowhere in the repository**. Backoff is `1<<(attempt-1)` s, no jitter. `Count`/`GetByID`/`GetSchema` have no retry at all. |
| **Perl framework** | Better placed: `classify_response` already calls 429 retryable and `retry_after_seconds` already parses both header spellings. But the **300 s budget silently defeats it** — `retry_request:869` stops when `elapsed + delay > max_elapsed`, so a `Retry-After: 600` produces **zero** retries. |
| **Perl reporting** | `is_cloudflare_block` has no 429 exemption (its narrow twin `is_cloudflare_policy_block:617` does), so a shed user is told *"blocked by Cloudflare … the user agent presented was …"* — the 1010 message, which is actively misleading. `submit_query`'s custom `on_retry` is **silent on a terminal** while the solr path prints. |
| **Perl CLI** | No HTTP flags at all on any of the 137 scripts. A failure surfaces as a raw `Failed: 429 Too Many Requests` with exit 255. |
| **Python** | **Not in this plan's scope, and surveyed 2026-10-22 it is the worst of the three.** ~22 HTTP-using modules, **zero** setting a User-Agent, **zero** `bvbrc-*` strings, no shared client, no classification, no retry policy. One 429-aware path exists (`sra_tools.py:44-64`) and it is unbounded and ignores `Retry-After`. Worst of all, **a failed request is widely rendered as an empty result set** — the one outcome the spec singles out as unacceptable. `Python-urllib` is **already 1010-blocked on `www.bv-brc.org/api`**, the default endpoint that `libwww-perl` still passes. `wrap_python3.sh` has no `WRAP_VARIABLES` seam, so the Perl env-var fix does not transfer. See §10. |

### Re-verified 2026-10-21 — still nothing implemented

Every row above was re-measured against the working trees. The table stands unchanged;
what follows is the evidence, so the next reader can re-run it rather than re-trust it.

| check | command | result |
|---|---|---|
| `P3ClientUA` size | `grep -c '^sub ' p3_auth/lib/P3ClientUA.pm` | **19** — the plan's own pre-429 baseline, unmoved |
| the six §1 subs | `grep -c 'sub shed_delay\|sub default_mode\|sub default_max_wait\|sub shed_budget_remaining\|sub _charge_shed\|sub reset_shed_budget'` | **0** of 6 |
| `SHED` class | `grep -c SHED p3_auth/lib/P3ClientUA.pm` | **0** |
| Go SDK | `grep -ri 'retry-after' --include='*.go' .` | **0 occurrences repo-wide** |
| `p3_core` | `grep -n 429 p3_core/lib/P3DataAPI.pm` | **1 hit, and it is a comment** (`:1010`) |
| `p3_cli` | retry flags across `scripts/` | **0** |

**Groundwork that does exist**, inherited from the merged retry work (p3_auth PR #8) — §1 is
there to *re-route* 429 into its own budget, not to build retry from nothing:

- `retry_after_seconds` (`P3ClientUA.pm:681`) already parses both header spellings
- `classify_response` (`:497`) already returns 429 as retryable, today as `MAYBE_SENT`
- `retry_request` (`:859`) already consults `Retry-After`
- `is_cloudflare_policy_block` (`:617`) already exempts 429

**Two defects confirmed present, not merely predicted:**

1. **The 300 s budget defeats the 429 handling that already exists.**
   `$default_max_elapsed = 300` (`:731`) and `retry_request` stops once
   `elapsed + delay > max_elapsed`, so a `Retry-After: 600` yields **zero** retries.
   The two-budget split in §1 fixes this by construction; raising the number does not.
2. **A shed user is shown the Cloudflare 1010 text.** `is_cloudflare_block` contains
   **no** 429 exemption (0 matches inside the sub) — only the narrow
   `is_cloudflare_policy_block` has one. A rate-limited user is told "blocked by
   Cloudflare … the user agent presented was …".

**Nothing external has moved either:** admission control remains disabled on the live API
pending a conforming client, so no 429 is reaching any caller today. That is why none of
this has been forced, and why the §8 image is the only way to verify the work.

---

## The contract, condensed

- **429 and 503 are identical.** `Retry-After` is an integer number of seconds, always
  sent, minimum 1 — but tolerate it missing.
- **Honour `Retry-After` as a floor**, never substitute something shorter.
  `actual_wait = base × (1.0 + random(0, 0.3))`.
- **Two modes.** *Interactive*: 3 retries, then an honest "the server is currently busy"
  failure — a stalled UI is worse than an error. *Unattended*: **never give up on attempt
  count**; escalate and hold.

  ```
  attempt 1-3    honour Retry-After exactly
  attempt 4-6    30 s
  attempt 7-10   60 s
  attempt 11+    300 s  (ceiling — hold here indefinitely)
  ```
- Missing/unparseable header → exponential from **2 s**, doubling, same jitter and cap.
- **Never** increase concurrency or split into parallel pieces in response to a 429.
- **Log every backoff** — a silent 5-minute pause looks like a crash.
- **Never** render a shed request as an empty result set. That is the worst outcome: the
  user believes their data is missing.

---

## Decisions (locked)

**1. Bounded by default; unbounded is opt-in. The budget is per-process, not per-call.
The mode is declared, not sniffed.** *(Revised 2026-10-19 after surveying the callers —
§6. The spec's "never give up on attempt count" is written for a checkpointed bulk job,
and in this tree almost nothing is one.)*

Three findings forced this:

- **An unbounded inner wait is not bounded by the caller's patience, and exceeding it
  duplicates the work.** A service worker that waits out a data API shed is still holding
  a synchronous JSONRPC request; when its caller's transport timeout fires, the caller is
  gone and the work is wasted, or re-issued against a second worker. The governing
  deadline for an in-process caller is therefore someone else's, and waiting past it buys
  nothing. (This is a *composition* hazard between an inner wait and an outer timeout —
  not a nested data-API retry. See the note below on what the generated clients actually
  do.)
- **The worker pools are small and monit is watching.** app_service 5
  (`app_service/Makefile:33`), p3_minhash 5, genome_annotation 6, p3_compare_regions 8.
  `process.app_service.tt` restarts the service when a TCP probe fails for **15 seconds**,
  and stops monitoring after `3 restarts within 5 cycles`. All workers parked in 429 waits
  trips exactly that.
- **A per-call budget cannot be reasoned about**, because chunking is invisible to the
  caller: `P3Utils::get_data_keyed` splits at 200 (`P3Utils.pm:1132`), `gto_of` is ~5
  queries per genome (`P3DataAPI.pm:4139-4221`), `App-GenomeComparison.pl:500` issues one
  call *per feature* over up to 25,000. 300 s × N is not a number anyone can set.

> **Adjacent, and explicitly *not* part of this plan: the typecomp-generated JSONRPC
> clients.** `typecomp/lib/Bio/KBase/KIDL/client_stub.tt` (and `simple_client_stub.tt`)
> emit an overridden `call` carrying
> `@retries = (1,2,5,10,20,60,60,60,60,60,60)` and
> `%codes_to_retry = qw(110 408 502 503 504 200)`, with
> `$ENV{CDMI_TIMEOUT} || (30*60)` per attempt — e.g.
> `homology_service/.../Client.pm:90,1462-1528`, and twins in `genome_annotation`,
> `p3_minhash`, `p3_compare_regions`, `seed_core/ClientThing.pm`.
>
> **These call the synchronous services, not the data API**, so they are outside this
> work. Two properties are worth recording for whoever does take them on: **`429` appears
> zero times in any generated client**, so a service that ever sheds is not retried at
> all by its own clients; and `110` (client-side timeout) *is* retried, so any slow
> service call is re-issued wholesale up to 11 times. Both are template-level, i.e. one
> fix reaches every generated client. Note this is a *different* template from the
> `p3_client_stub.tt` retry work in §5.4.

So: `max_wait` is a **cumulative, process-wide** shed budget held in the `P3ClientUA`
package, not a per-`retry_request` figure — the only unit an operator can state. `0` means
unbounded and must be chosen explicitly.

**No TTY sniffing.** `-t STDOUT` is wrong here in both directions: 82 of ~135 `p3_cli`
scripts are documented pipeline stages (the tutorial's own two-stage example would give
the upstream stage "unattended" and the downstream "interactive" from one keystroke),
`system()`-spawned children never see a TTY, and the longest-running resumable jobs —
`p3-role-matrix.pl`, `p3-uni-roles.pl` — write output to a positional file and use stdout
only for progress, so a TTY check calls them *interactive*, which is backwards. Mode comes
from an explicit flag or `P3_RETRY_MODE`, which (like the existing
`P3_HTTP_RETRY_MAX_ELAPSED`) inherits across both a pipe and a `system()`.

**2. 504 stops being retried — as a status code only.** Verified in the API source: a
direct 504 comes from exactly one place, `lib/internalQuery.js:222-230`, which upgrades a
Solr `armTimeout` rejection (default `SOLR_REQUEST_TIMEOUT_MS` = 120 s) for the `/data/*`
composite routes. **Neither of our clients calls `/data/*`** — they POST `/api/<core>`
through `middleware/APIMethodHandler.js`, where the same timeout arrives with no `status`
and `app.js:281` renders it `error.status || 500`. So honouring the spec here is nearly
free, and correct if that path ever changes: each retry repeats a 120 s Solr timeout.

> **Carve-out that must not be lost.** The 504 our clients *do* see is HAProxy's
> `504 Gateway Time-out` **wrapped inside an API 500**, matched deliberately by
> `P3ClientUA::_wraps_upstream_5xx` (`p3_auth/lib/P3ClientUA.pm:551`) and retried. That is
> "the load balancer has no backend", not "your query was too expensive" — and the POD at
> `:515-518` records that classifying it as a genuine 500 "is how a node outage killed
> both BLAST build drivers outright". **Leave `_wraps_upstream_5xx` untouched** and say so
> in a comment. Cloudflare's origin timeout is **524**, not 504, and stays in the retried
> 52x family.

**3. Perl knobs live in `P3Utils::script_opts`** — one edit reaches all 137 scripts,
mirroring the Go SDK's root-level `--debug-http`.

**4. Scope includes the four adjacent gaps** (§5).

---

## 1. `p3_auth` — `lib/P3ClientUA.pm` (merges first)

This is the whole policy layer. **It must merge before any caller.** `p3_core` depends on
`p3_auth`, never the reverse, and merging the caller first is what left `p3_core` master
calling an undefined `retry_request` for three weeks (CLAUDE.md, p3_auth notes).

> **Decision (2026-10-22): land 429 alone; move 503 across separately.**
> Routing 429 and 503 to `SHED` in one change is the only part of §1 with a
> behavioural delta against *today's* production, and the delta is carried entirely
> by 503.
>
> 429 is a non-event pre-admission-control: prod never emits one, and
> `classify_response:497` already retries it, so re-routing it to `SHED` changes
> nothing observable. **503 is different — prod emits it now**, from Cloudflare, a
> load balancer, or Solr's circuit breakers (it is both in `%cf_status` at `:145`
> and retried at `:498`). Moving it to `SHED` takes a sustained-503 episode from
> "fail this call at 300 s" to "escalate to the 300 s ceiling and hold until the
> cumulative budget is spent" — and since `default_mode()` falls back to
> `unattended`, that budget is **1 h** for any caller that has not explicitly
> declared `service` mode. On pools of 5-6 workers with monit's 15 s probe, that is
> precisely the failure §Decision 1 exists to prevent, arriving through 503 rather
> than 429.
>
> So the safety of the coupled change rests entirely on §6's mode assignment being
> right first time, with no live 429 to have exercised it. Splitting removes that
> dependency: ship the full contract for the server that is coming, with a
> provably zero delta against the server that is here, and move 503 once admission
> control is live and the behaviour can be measured. Cost is one extra line in
> `classify_response` and one follow-up PR.

**New classification `SHED`.** `classify_response` returns it for **429 and 503** instead
of `MAYBE_SENT` (**but see the decision above: 429 first, 503 in a follow-up**). This is
additive and backward-compatible: every existing consumer tests
`$class eq NO_RETRY` (retries anything else) or `$class eq MAYBE_SENT` (the
`idempotent_only` guard). A shed request never reached the backend, so it is *always* safe
to replay — `idempotent_only` must **not** suppress it, and falling out of the
`MAYBE_SENT` comparison gives that for free.

**Two independent budgets.** This is the crux, and it fixes the `Retry-After: 600` bug by
construction rather than by raising a number:

| class | budget |
|---|---|
| `NEVER_SENT` / `MAYBE_SENT` | `max_elapsed`, default 300 s, **per call — unchanged** |
| `SHED` | `max_wait`, a **cumulative process-wide** budget; plus the interactive 3-attempt cap |

A shed wait must **not** consume `max_elapsed`: the server did no work, and counting its
own requested delay against our transient budget is what produces the zero-retry case
today.

New subs:

- `shed_delay($attempt, $retry_after)` — the escalation schedule above, with the `2 s`
  doubling fallback and the `× (1.0 + rand × 0.3)` jitter. Note this jitter is **one-sided
  and upward**, unlike `backoff_delay`'s `(0.5 + rand())`; keep them separate rather than
  generalising one into the other.
- `default_mode()` — `$ENV{P3_RETRY_MODE}`, else the compiled-in default `unattended`.
  **No TTY check** (see Decision 1).
- `default_max_wait()` — `$ENV{P3_MAX_WAIT}`, accepting `6h` / `30m` / `900`; `0` means
  unbounded. Mirrors the shape of the existing `default_max_elapsed`.
- `shed_budget_remaining()` / `_charge_shed($secs)` — the **process-wide** accumulator.
  A package global, deliberately: the whole point is that 500 invisible chunked calls
  share one budget, so it cannot live on the `retry_request` invocation or on the
  `P3DataAPI` object (`get_data_keyed` and `gto_of` make many calls on one object, and
  `p3x-resubmit-load-files.pl:115` makes one object per item).
- `reset_shed_budget()` — for a long-lived service worker that must not carry one
  request's spent budget into the next (§6, class C).

`retry_request` gains `mode`, `max_wait` and `shed_retries`, defaulted from the above.
Everything else — the `$make_request` closure contract, the `send`/`sleeper`/`now` hooks —
is unchanged, so no call site needs rewriting to keep working.

**Default values**, each chosen to sit under the nearest real external deadline:

| mode | shed policy | default budget | rationale |
|---|---|---|---|
| `interactive` | 3 attempts, then fail | — | spec §3 |
| `unattended` | escalate to the 300 s ceiling | **1 h cumulative** | survives any realistic shedding episode; `--max-wait 0` for genuinely unbounded |
| `service` | escalate, but give up fast | **30 s cumulative** | must stay far under the 30-minute `CDMI_TIMEOUT` the calling client uses, and under monit's 15 s probe |

`service` is a third tier the spec does not name, for in-process service and preflight
callers. It is not a hedge: for those callers the governing constraint is someone else's
timeout, and exceeding it does not save the work — it duplicates it onto another worker.

Also here:

- **`is_cloudflare_block`: exempt 429**, copying the rationale already written at
  `:606-617`. Without this the two `P3DataAPI` failure paths report a 1010 user-agent block
  for a rate limit.
- **504 → `NO_RETRY`** in `classify_response:498`, with a comment pointing at
  `_wraps_upstream_5xx` so the next reader does not "simplify" the two together.
- **`_log_retry` grows a shed voice.** Per spec rule 7, a `SHED` retry prints
  `The server is busy. Retrying in 12s (attempt 2 of 3)…` to STDERR **unconditionally**,
  not behind a verbosity flag.

**Tests:** new `client-tests/p3-client-429.t`, using the existing injected-clock `harness`
at `p3-client-retry.t:364-385` (`now`/`sleeper`/`send` overrides, `$ua` is literally
`undef`). Pin: the schedule at attempts 1/4/7/11; `Retry-After` honoured as a floor and
never undercut; jitter bounded to `[1.0, 1.3)`; interactive stops at exactly 3; unattended
survives 20 sheds and then succeeds; a shed wait does not consume `max_elapsed`; 504 is not
retried while a 500 wrapping haproxy's 504 still is.

---

## 2. `p3_core` — `lib/P3DataAPI.pm`

- Constructor takes `retry_mode` and `max_wait`, defaulting from `P3ClientUA`. The spec
  requires the mode be *exposed*, not hardcoded: this object is used both from a terminal
  and inside pipeline stages.
- Thread them through all three `retry_request` call sites — `submit_query:409`,
  `_unique_key_for_core:723`, `_solr_post:1046`.
- **`submit_query`'s custom `on_retry` (`:444`) must stop swallowing shed notices.** It
  currently writes only to `$g_log_fh` and `$self->_log`, both opt-in, so the RQL path —
  the one every `p3-*` uses — is silent while the solr path prints. Keep its logging, add
  the shed line to STDERR.
- **Terminal message.** When a shed is finally given up on, both `die` sites (`:458-463`
  and `:1063-1065`) must say *"The server is currently busy. Please try again in a few
  minutes."* — not `Failed: 429 …`, and (once §1 lands) not the Cloudflare 1010 text.

**Tests:** extend `t/client-tests/p3-solr-retry.t`. `err_response` already takes trailing
header pairs, so `ScriptedUA` needs no change. **Gotcha:** this file uses the real
`select()` sleeper and `Retry-After` outranks backoff upward, so a literal `Retry-After: 1`
makes the suite sleep a real second — inject `now`/`sleeper` as in style A, or use `0`.

---

## 3. `p3_cli` — `lib/P3Utils.pm` and the 137 scripts

Add to **`script_opts`** (`:1174-1194`), the universal front door:

```
--max-wait DURATION    cumulative budget for waiting out a busy server (0 = no limit)
--retry-mode MODE      interactive | unattended | service  (default: unattended, 1 h)
--debug-http           dump headers of a failed exchange (same as P3_DEBUG_HTTP)
```

These set `$ENV{P3_MAX_WAIT}` / `$ENV{P3_RETRY_MODE}` / `$ENV{P3_DEBUG_HTTP}` rather than
being threaded through 137 scripts — exactly the idiom `p3_auth/scripts/p3-login.pl:61`
already uses. `script_opts` is also already in the business of setting environment
(`PERL_LWP_SSL_VERIFY_HOSTNAME` at `:1183`), so this is not a new kind of thing.

No per-script edits. The scripts have no error-handling layer to change — a `die`
propagates to Perl's default handler, which is acceptable once the message is right.

---

## 4. `BV-BRC-Go-SDK`

Branch note: this work sits on top of **`feature/resumable-dumps`** (`bf8a29b`, unpushed).
Resume and 429 are the same story — the spec's unattended checklist ends with "resume from
a checkpoint if they do abort".

**`api/client.go` — a real policy, replacing the attempt-index arithmetic.**

- `RateLimitPolicy{Mode, MaxRetries: 3, Ceiling: 300s, MaxWait: 0}` on the `Client`, plus
  `WithRateLimitPolicy` / `WithMode`.
- Classify **429 and 503 before** the `>= 500` branch, which today swallows 503 into the
  no-jitter exponential path and drops 429 on the floor at `:330`.
- Read `Retry-After` (integer **and** HTTP-date — a proxy may rewrite it, as
  `lib/solrHttpError.js` notes on the server side). This is the first `Retry-After` reader
  in the repository.
- Same escalation schedule and one-sided jitter as Perl.
- **Exclude 504** from the `>= 500` retry branch. No `_wraps_upstream_5xx` equivalent
  exists in Go, and the wrapped haproxy case arrives as a 500, so nothing regresses.
- **Typed `*RateLimitError`**, so a caller can tell a shed from a query error. Every
  failure in this package is a `fmt.Errorf` string today.
- `OnBackoff` hook, printing to stderr **unconditionally** — not gated behind `--verbose`,
  which is what `Verbose` does for ordinary retries today.
- Extend retry to **`Count`, `GetByID`, `GetSchema`**, each a single-shot `Do` today, so
  `--count` and `--fields` have zero resilience.
- Fix in passing: `MaxRetries < 0` makes the loop body never run, returning
  `(nil, nil, nil)` and panicking in `cursorPages` on the nil `chunkInfo`.

**`internal/cli/options.go` — a `DataOptions.ClientOptions()` helper.** 38 commands
hand-copy the eight-line client-option block and **only 12 of 38 wire `api.WithTimeout`**,
so `--timeout` is advertised by all 38 and silently ignored by 26. Adding a rate-limit
option to that pattern would reproduce the bug immediately. Collapse it to one method, add
`--max-wait` and `--retry-mode`, and convert all 38 call sites.

Mode detection without a new dependency: `os.Stdout.Stat()` and test `ModeCharDevice`
rather than pulling in `golang.org/x/term`.

**Guard test** in `internal/cliroot`, following `TestEveryDataCommandSupportsResume`
(`resume_test.go:18-110`) — required-substring scan plus a stale-allowlist check plus a
floor on the number of commands examined. Assert every `AddDataFlags` command builds its
client through `ClientOptions()`. That retires the `--timeout` class of bug permanently.

**`--resume` interaction:** the 12 resumable dumps are **the one caller in either tree
that matches the spec's unattended case exactly** — long-running, nobody watching, and
genuinely checkpointed. They should default to `--max-wait 0` (unbounded), which is the
behaviour the spec's verification point 6 tests for. Everything else in the Go CLI takes
the 1 h default. The existing ordering argument in `CommitPage` is unaffected: a shed page
is never written, so there is nothing to roll back.

Budget scope in Go is per-`Client`, which is per-process in practice (one client per
command). That is the equivalent of the Perl package global and needs no extra machinery —
but it must be on the `Client`, not on the call, for the same N-amplification reason:
`cursorPages` makes one call per page and a whole-core dump is thousands of pages.

**Tests:** new `api/retry_test.go` (greenfield — the retry loop has no test today).
`sra/sra_test.go:167` is the closest template for a 429 httptest server, and
`internal/cli/resume_test.go:57-96` for the cursor-server shape.

---

## 5. The four adjacent gaps

1. **`is_cloudflare_block` 429 exemption** — folded into §1; it is squarely in the 429 path.
2. **`P3DataAPI::solr_query_raw_multi` (`:1127-1220`)** — fans out via `HTTP::Async`,
   bypassing `$self->ua` and the retry layer entirely; a failure only `warn`s and leaves
   the slot `undef`, so **a 429 is silently lost and the caller sees missing rows** — the
   exact outcome spec rule 7 names as the worst. It is also a concurrency fan-out, which
   rule 6 addresses: a shed must **pause the whole batch**, not retry one slot harder.
3. **`P3Utils::list_object_fields` (`:1742-1747`)** — the `--fields` path of every `p3-*`
   script, a bare `$ua->request` that dies on the first 429. Route through `retry_request`.
4. **The two other copies of the Retry-After rule** — `P3WorkspaceClient`'s hand-rolled
   loop (`:2491-2530`) and `typecomp`'s `p3_client_stub.tt` (`~:286-360`). Three copies
   exist; a 429 change touches all three or they drift. Collapse both onto
   `retry_request`. The template is also the lever for the ~12 generated `*Client.pm` that
   have **no retry at all** — regenerating them is explicitly *out of scope here*, but the
   template should be correct when someone does.

---

## 6. Caller classes — who gets which mode

Surveyed 2026-10-19 across all 28 modules that reference `P3DataAPI`. Nothing in the Perl
tree bounds a data API call externally today: `grep` for `alarm(` / `$SIG{ALRM}` across
every `P3DataAPI` caller returns **nothing**. There is no backstop under any of this.

**Class A — `service`: in-process, someone else's timeout governs.** Set the mode at the
service entry point, not per call site.

- `p3_compare_regions/lib/P3SEEDImpl.pm:132,199` → `P3DataAPI.pm:3142` →
  `solr_query_raw_multi:1127`. **The worst fan-out in the tree**: one browser click on the
  genome-browser widget holds *one in-flight HTTP request per genome* (10-50, UI-supplied)
  in one of 8 workers, and `:1189 while ($async->not_empty)` has no timeout of its own.
- `app_service/lib/Bio/KBase/AppService/Util.pm:185` — the preflight chain, `IPC::Run::run`
  with no timeout, inside a **5-worker** pool with the monit restart above. Plus the six
  apps that call P3DataAPI from `preflight`:
  `App-ComparativeSystems.pl:41` (one unbounded call *per genome group*, serial, user
  watching the submit button), `App-CodonTree.pl:152`, `App-GeneTree.pl:53`,
  `App-MSA.pl:43`, `App-PhylogeneticTree.pl:84`, `App-GenomeComparison.pl:73`,
  `HomologySearch.pm:1202,1259`.
- `homology_service/.../Util.pm:162,212,258,330` — `query_cb` paging plus a 500-genome
  chunking loop (`:321-340 while (@todo) { splice(@todo, 0, 500) }`) with no shared
  deadline: a 5,000-genome BLAST subject list is 10 sequential queries, each able to wait
  independently, all holding one starman worker.
- `genome_annotation/.../GenomeAnnotationImpl.pm:5493` — one cheap taxonomy lookup, but a
  **fresh `P3DataAPI` per call**, 6 workers, hit by every viral annotation job. No shared
  client means no way to coordinate backoff across the herd. Cheapest call to abandon.
- `p3_minhash/.../MinhashImpl.pm:450,482,921` — `:450` is a full contig download, 5 workers.

**Class B — `unattended` with the default budget**: compute-node app bodies under a Slurm
`--time` derived from preflight (`SlurmCluster.pm:788`; note `runtime => 0` means **3
days**, not unlimited — `p3x-submit-job.pl:128-130`). `App-GenomeAnnotation.pl:111`,
`App-MetagenomicReadMapping.pl:141`, `App-Variation.pl:624,664`, `Circos.pm:281`, the
`bvbrc_*` app bodies. The budget must stay well under the declared runtime, or an inner
wait converts a clean resumable stage boundary into a hard Slurm kill.

**Class C — `unattended`, budget reset per work item**: cron and batch scans that would
otherwise overlap their own next invocation —
`homology_service/service-scripts/p3x-check-blast-dbs.pl:71`,
`app_service/service-scripts/p3x-resubmit-load-files.pl:115`,
`p3x-find-jobs-to-transfer.pl:85`.

**Class D — exempt, keep as-is.** `Workspace/service-scripts/p3x-workspace-health-check.pl`
is the model to copy, not change: `:202` `local $ENV{P3_HTTP_RETRY_DISABLE} = 1`, `:238`
`new_ua(timeout => 10)`, `:265` an explicit opt-in `max_elapsed => 60`, with the reason at
`:231-236` — *"a check that retried with them would stop being able to see the thing it
exists to see."* An unattended default here makes the 15-minute monitor overlap itself and
go blind during exactly the incident it exists to catch.

**Class E — want a *loud bounded failure*, not patience**, because a short read is
silently wrong rather than visibly broken:

- `P3DataAPI.pm:1213-1218` `solr_query_raw_multi` — `warn`s and leaves `$out[$n]` undef;
  the caller reads that as "this region has no genes".
- `P3DataAPI.pm:2934-2952` `genome_name` — a failed 500-id chunk drops those ids, which
  `App-CodonTree.pl:179-215` reports to the user as
  `"Cannot find the following genomes to process"` — i.e. *your genomes don't exist*.
- `P3DataAPI.pm:1247-1279` `retrieve_contigs_in_genomes` — opens the output file lazily
  inside the callback, so a genome that returns nothing produces **no file at all**;
  `wgSNPanalysis.pm:105` and `CoreGenomeMLST.pm:215` never check it appeared.
- `p3-put-genome-group.pl:52-60` / `p3-put-feature-group.pl` — always the tail of a
  pipeline, no row-count check; a short read **overwrites a persistent workspace group**
  with a truncated one.
- `p3-role-matrix.pl:162` — a genome whose query returned nothing emits an **all-zeros
  row**, a valid-looking data point that feeds downstream clustering.

These need a row-count or definedness assertion alongside the retry work; retrying harder
does not fix a failure that is already being swallowed.

---

## 7. Pre-existing unbounded loops (fix, or we are nesting under them)

**In scope — these talk to the data API**, so the new inner retry would nest inside them:

| file:line | shape |
|---|---|
| `pattyfam_compute/scripts/pf-load-genomes-to-cache.pl:247-263` | `while (1) { last if is_success; sleep(10) }` around `core_post` — `core_url` resolves to `--solr-url`, default `https://www.patricbrc.org/api`. Fixed 10 s, forever, no jitter, **per worker** under `LPTScheduler->new($opt->parallel)` |
| `p3_solr_pipeline/lib/SolrAPI.pm:421-425` | `if ($code == 502) { sleep 60 }` inside a retry loop; **429 falls through to the `die` branch** and is never retried. `SolrAPI->new($opt->data_api_url, ...)` |

**Adjacent — these target other services, so they are context, not work.** Recorded
because each is a live example of the failure mode this plan is trying not to add, and
because it is easy to misread them as data-API callers (I did):

| file:line | target | shape |
|---|---|---|
| `p3_solr_pipeline/lib/P3RateLimitedUserAgent.pm:56-68` | **NCBI eutils** (`rast2solr.pl:1163`) | 429-specific and **hot-spins**: `rand(0.5)` delay, never escalates, `$retry_count` incremented and never read |
| `app_service/.../RateLimitedUserAgent.pm:26-58` | NCBI | twin of the above, `rand(2) + $retry_count`, no ceiling, no cap |
| `p3_cli/lib/RASTlib.pm:131-134` | RAST service | `while (! check(...)) { sleep $sleepInterval }` — no cap, no deadline |
| `app_service/.../ClientExt.pm:29-33` | app_service | `my $end_time = time + $timeout;` **inside an `if` block shadows** the outer declaration, so the timeout is dead and `await_task_completion` polls forever. Second copy: `ComprehensiveGenomeAnalysis.pm:603-636` |

The `ClientExt` shadowing bug is worth fixing on its own merits — a one-line change that
restores a timeout two callers already believe they are passing
(`MetagenomeBinning.pm:1118`, `ComprehensiveAnalysis.pm:597-626`) — but it is **not part
of this plan**.

---

## 8. The alpha test image (prerequisite for verification)

Admission control is disabled in production and will be enabled on a test deployment
first, so verifying any of the above needs a compute image whose jobs talk to
**`https://alpha.bv-brc.org/api`**. That image is built **outside this repository**, in
`~/sing/deployment`; this section records what was found there so the verification step
below is actionable.

**The build chain.** `production-distributions/distribs/bvbrc-ubuntu-image/`:
`setup-build <n>` → `create-manifest -I ../../cores -I ../../site-definition` → `build-image <n>`;
then `run-build <n> [prod|dev]` → `singularity build` against the generated
`build-{prod,dev}-image.<n>.def`. `build-image` calls
`checkout-from-manifest --override k=v`, which expands `distro.cfg` into a generated
`<checkout>/dev_container/deploy.cfg` — and *that* is what `auto-deploy` turns into
`DATA_API_URL=…` make overrides. So the seam is the same one described in §Decision 1 of
the deploy plumbing; it is simply driven from templates rather than a hand-written file.

**The macro.** `site-definition/global-config.tt:38-39`:

```
   data_api			  = "$site_url/api-internal"
   data_api_internal		  = "http://$p3_api_host:$p3_api_port"
```

with `site_url = 'https://www.bv-brc.org'`. Production therefore uses **`/api-internal`** —
which is why that string appears nowhere in this repo's source. It is injected here.

**The alpha override is already written, and is dead code.** `build-image:42-50`:

```perl
# As of Sep 2021, alpha is using production API so no overrides needed for that.
my @alpha_api  = (['data_api' => 'https://alpha.bv-brc.org/api'],
		  ['data_api_internal' => 'https://alpha.bv-brc.org/api']);

my @overrides  = (['website_url_base' => 'https://alpha.bv-brc.org'], …);
my @oparam = map { ("--override", join("=", @$_)) } @overrides;
```

`@alpha_api` is never referenced — `@oparam` maps over `@overrides` only.

**Recommended shape: a sibling distrib, not an edit to `build-image`.** The
`bvbrc-ubuntu-image` directory builds *both* the prod and dev `.sif` from one config, so
enabling `@alpha_api` there retargets both. Each distrib already carries its own
`CONTAINER_NAME` + `distro.cfg` (+ optional `localize.cfg`) — `sars-build` → `sars`,
`gpu-cuda-12.2-cudnn-8.9.6` → `cuda-12.2`. So: copy the directory to
`distribs/bvbrc-ubuntu-alpha/`, give it a new `CONTAINER_NAME`, and add a `localize.cfg`.
That also pairs with `p3x-set-site-container.pl`, which routes a job to a container by the
host of its `base_url` — i.e. one image per site is the existing operating model.

Two traps:

- **Precedence is inverted.** `checkout-from-manifest` applies `--override` first
  (`:121-128`), then reads `localize.cfg` (`:130-138`) and assigns unconditionally, so
  **`localize.cfg` wins over `--override`** — including over `build-image`'s hardcoded
  `@overrides`.
- **The key is `data_api`, not `data_api_url`.** The cores reference `[% data_api %]`. The
  one existing precedent (`containers/apps/localize.cfg`) spells it `data_api_url`, which
  is from an older `distro.cfg` and would be a **silent no-op** here.

```
data_api		https://alpha.bv-brc.org/api
data_api_internal	https://alpha.bv-brc.org/api
```

(Confirm alpha has no `api-internal` equivalent before settling on plain `/api` for both.)

**Coverage gaps — the override only reaches two modules.** `[% data_api %]` is consumed by
`cores/app-service-core.cfg:14` (`[app_service]` → `AppConfig.pm`),
`cores/anno-core.cfg:72` (`[p3_seedtk]` → `FIG_Config.pm`), and `cores/model-core.cfg:17`
(**skipped** — `distro.cfg` sets `SKIP_MODEL = 1`). These have active stanzas but no key,
so they keep their Makefile defaults and stay on production:

| missing key | consequence |
|---|---|
| `binning_data_api_url` — set **nowhere in the config tree** | `p3_binning` stays on `p3.theseed.org/services/data_api` |
| `[p3_app_shepherd] data_api_url` | `-DDATA_API_URL` **compiled into C++**, in the process wrapping every containerised task |
| `[genome_report] data_api_url` | `config.json` stays on production |
| `[bvbrc_solr_proxy] data_api_url` | bakes `''` (its Makefile references `$(DATA_API_URL)` without defining it) |

Plus the source-level bypasses no config layer can reach: the Python literals
(`p3_core/lib/bvbrc_api.py` and ~8 others), the Go SDK's 11 commands that build an
`api.Client` without registering `DataOptions`, and
`homology_service/.../Util.pm:458`. For the 429 work specifically, the Go gap matters
most — it is the same `api.NewClient` seam §4 is already touching, so add the env default
there in the same change.

**Two corrections to earlier notes in this file's research, recorded so they are not
re-derived:** a real image has **no** `FIG_Config` / `AppConfig` divergence — both receive
`[% data_api %]`; the split between `www.bv-brc.org/api` and
`p3.theseed.org/services/data_api` exists only in a local dev tree whose `deploy.cfg`
carries no data-api key. And `@overrides` already sets
`website_url_base => 'https://alpha.bv-brc.org'` (consumed at `cores/anno-core.cfg:65`),
so current production images appear to label report links with alpha URLs while querying
production — likely a leftover from the same 2021 change that stranded `@alpha_api`, and
worth settling while in here.

### Fix plan

Ordered so that each phase is independently verifiable and the risky parts come last. The
organising principle is **one resolver per language**, not N edits — the reason this
problem exists is that there was never a single place to change.

**Phase 1 — make the switch expressible, with no application source changes.**
Proves the whole template → `deploy.cfg` → `auto-deploy` → baked-constant chain works
before touching any code.

1. `cp -r distribs/bvbrc-ubuntu-image distribs/bvbrc-ubuntu-alpha`; set `CONTAINER_NAME`
   to something distinct; drop the `build-*/`, `perform-*-build.*`, `setup.out.*` and
   `build-*.def` history so the new directory starts at build 1.
2. Add `distribs/bvbrc-ubuntu-alpha/localize.cfg` with the two `data_api` /
   `data_api_internal` lines above. **Not** `data_api_url` — see the trap.
3. Add the four missing keys in `cores/`: `binning_data_api_url` in `[app_service]`,
   and `data_api_url = [% data_api %]` in `[p3_app_shepherd]`, `[genome_report]`,
   `[bvbrc_solr_proxy]`. These are shared with the production distrib, so they must
   resolve to `[% data_api %]` (unchanged for prod), never to a literal.
4. Fix `bvbrc_solr_proxy/Makefile`, which references `$(DATA_API_URL)` without defining
   it — give it the same `?=` default the other modules use, so an unset key bakes the
   production URL rather than `''`.

*Acceptance:* run `setup-build 1` in the new distrib and diff the generated
`build-1/dev_container/deploy.cfg` against the production one. Exactly the data-api keys
should differ, and all six of them should be present.

> ### ✅ Phase 1 DONE — acceptance met 2026-10-22 (`ubuntu-alpha-3`)
>
> `deploy.cfg` differs from `bvbrc-ubuntu-image/build-214` by **17 lines, all six
> data-api keys and nothing else**: `data_api_url` in `[p3_seedtk]`, `[app_service]`,
> `[p3_app_shepherd]`, `[genome_report]`, `[bvbrc_solr_proxy]` plus
> `binning_data_api_url` in `[app_service]`. The container was built
> (`/vol/patric3/production/containers/ubuntu-alpha-3-build12-2.sif`, 40.5 GB) and
> verified from inside: `$FIG_Config::p3_data_api_url = https://alpha.bv-brc.org/api`.
> The template → `deploy.cfg` → `auto-deploy` → baked-constant chain is proven.
>
> **Three traps cost two wasted builds. All three fail silently; none errors.**
>
> 1. **`localize.cfg` is `key<TAB>value` — no `=`, no quotes.** The parser takes
>    everything after the key verbatim. `data_api = "https://…"` yielded
>    `data_api_url = = "https://…"` in the generated config, and the intermediate fix
>    (quotes but no `=`) would have baked the quotes into the value. Only the bare
>    tab-separated form is right; `distribs/sars-build/localize.cfg` is the reference.
>    A malformed value generates cleanly and is caught only by reading the diff.
> 2. **Step 1's cleanup must not delete `build-image.def.tt` or `perform-build.tt`.**
>    `build-image.def.tt` matches a naive `rm build-*`, which is the likely way it
>    went missing here.
> 3. **A missing template is not an error — it is a wrong answer.** `build-image`
>    uses `INCLUDE_PATH => ".:../p3-compute-image"`, so an absent template silently
>    resolves to the *compute image's*, which generates a plausible `.def` for a
>    different image: `From:` hardcoded to a CentOS 6 runtime instead of `{{base}}`,
>    `%post` instead of `%post -c /bin/bash`, plus `pip_cache` and an `R/library`
>    removal, and a dropped `tigr-glimmer` PATH. The failure surfaced ~30 minutes
>    later as singularity's `FATAL: unused build args: base` — a message naming the
>    build-arg, not the template. **Verify both templates exist in the new distrib
>    before the first build.**
>
> Unresolved, and worth settling before the image is used for verification:
> production splits `data_api_url` onto `www.bv-brc.org/api-**internal**` while alpha
> points both `data_api` and `data_api_internal` at `alpha.bv-brc.org/api`. That
> collapses a distinction production maintains. Deliberate or not, it is a behavioural
> difference beyond "point at alpha".

**Phase 2 — the env seam, and the tool that proves it.**

5. `p3_core/lib/P3DataAPI.pm:80` → `$ENV{P3_DATA_API_URL} || $FIG_Config::p3_data_api_url
   || …`. Note the existing `||` (not `//`) already means an empty `FIG_Config` value
   falls through; keep that, but it is why `bvbrc_solr_proxy`'s `''` is dangerous.
6. Go `api.NewClient` — default `BaseURL` from the same variable before applying options,
   so `--api-url` still wins. **This is the same function §4 is already editing for the
   retry policy; do it in that change, not a separate one.** It is also the only thing
   that reaches the 11 commands that build an `api.Client` without registering
   `DataOptions` (verified count).
7. **`p3x-show-data-api-config`** — a small script that prints the URL in effect for every
   layer: `$FIG_Config::p3_data_api_url`, `AppConfig::data_api_url`,
   `AppConfig::binning_data_api_url`, `genome_report/config.json`'s `dataAPIUrl`,
   `strings` on the `p3x-app-shepherd` binary, the Python resolver, and a Go
   `p3-ls --version`-style report. Run inside the image, it turns a nine-module audit
   into one command — and it is the acceptance test for every later phase.

*Acceptance:* `singularity exec <alpha.sif> p3x-show-data-api-config` shows alpha
everywhere it should, and the same command on the production image shows production.

**Phase 3 — Python, the largest gap and all of it inside compute jobs.**

8. Give `p3_core/lib/bvbrc_api.py` a real resolver — `data_api_url()` reading
   `P3_DATA_API_URL` then a module default — and **fix the three functions that ignore
   the existing `Base_url`**: `getFeatureDataFrame:62`, `getSubsystemsDataFrame:97`,
   `getPathwayDataFrame:134` each re-spell the host inline, and in two different
   hostnames (`:14` and `:62` are still `patricbrc.org`). Changing `Base_url` today fixes
   three of six call sites, which is worse than none.
9. Repoint the per-app literals at that resolver:
   `comparative_systems_service/lib/compare_systems_lib.py` (5 literals) — **and its
   byte-identical twin** under `codon_trees/` (verified same md5; fix both in one commit
   or they diverge); `bvbrc_rnaseq/lib/experiment.py:53`, `lib/process.py:383,405`;
   `codon_trees/lib/patric_api.py:19`; `p3_fqutils/lib/fqutil_api.py:12`;
   `bvbrc_treesort/scripts/run_treesort.py:28`;
   `bvbrc_ha_subtype_conversion/.../run_ha_subtype_numbering_conversion.py:44`;
   `bvbrc_differential_expression/lib/diffexp_api.py:17`.
10. Two specific traps in that set:
    - `p3_fqutils/lib/fastq_utils.py:501-502` rewrites `patricbrc.org` → `bv-brc.org` in a
      URL *returned by the API*. On alpha that silently forces the host back. Make it
      conditional on the configured host, or delete it.
    - `bvbrc_rnaseq/scripts/run_rnaseq.py:294` has a **production fallback in a
      `required=False` argument** — omit `--sstring` and it goes to production with no
      error. Make it required, or default it from the resolver.
11. `tools/wrap_python3.sh` has no `WRAP_VARIABLES` loop (the Perl/sh/nodejs wrappers do),
    so a Python tool cannot be given an env var the way `p3_cli` gives `P3_CLIENT_PRODUCT`.
    Add it if step 8's env path needs to reach wrapped scripts.

**Phase 4 — the remaining source bypasses.**

| file:line | fix |
|---|---|
| `homology_service/.../Util.pm:458` | `$ua->post("https://www.patricbrc.org/api/genome", …)` on a bare `LWP::UserAgent` — route through `AppConfig::data_api_url` **and** `P3ClientUA::new_ua()` (it would also trip Cloudflare 1010 today) |
| `p3_core/lib/P3UserAPI.pm:30` | guards on `$FIG_Config::p3_user_api_url`, which the template **never emits** — add `p3_user_api_url` to `FIG_Config.pm.tt` + a `user_url` key, or the `||` stays dead |
| `pattyfam_compute/scripts/pf-*.pl` (4 files) | `--solr-url` defaults to production and nothing in-tree passes the flag; default it from `FIG_Config` instead of a literal |
| `genome_annotation/service-scripts/create-spgene-lookup.pl:31-34` | reference-data build, 4× `curl` to a literal; low urgency, but trivially parameterised |
| `p3_core/lib/P3DataAPI.pm:2275,2840` | `http://spruce:6100/lookup` and `http://holly.mcs.anl.gov:6101` — **dead experimental code; delete rather than configure** (confirmed with the author, and by call-graph). `compute_reference_pin`/`compute_reference_genomes` (holly) have **zero callers** anywhere. `compute_pin_features_by_family_lookup` (spruce) is reachable only from `compare_regions_for_peg_new`, whose only caller gates on `$self->{_new_service}` — a key **read twice in `P3SEEDImpl.pm` (`:126`, `:193`) and never set anywhere**. The live compare-regions path is the `else` branch, `compare_regions_for_peg`. Removing these also deletes the unconditional `print STDERR "compare_regions_for_peg: context=$context\n"` at `P3DataAPI.pm:2174` |
| `p3_mauve/Makefile:25` | `DATA_API_URL` defined but no `.tt` consumes it — delete, don't wire |

**Phase 5 — stop the regression.**

12. A literal scan, in the spirit of the Go `TestEveryCommandDeclaresAProduct` guards:
    fail the build on a new `https?://…(bv-brc|patricbrc|theseed)\.org/(api|services/data_api)`
    literal outside an allowlist of resolver modules and docs/tests. Without this, the
    nine modules above re-accumulate — that is exactly how they got here.
13. Settle `website_url_base`: either stop overriding it to alpha in the production
    distrib's `@overrides`, or move it into the per-distrib `localize.cfg` alongside
    `data_api` so site and API always agree. The current state — alpha links, production
    data — is the one combination nobody wants.

The other issues this investigation surfaced have homes already: the unbounded retry loops
in §7, and the swallow-a-short-read sites in §6 class E.

---

## 9. Cleanup: auth tokens written to logs (adjacent — not part of this work)

Found while confirming the dead hostnames in §8's Phase 4. Unrelated to 429 handling and
to the image build, recorded here so it is not lost. All four are **unconditional** — no
debug flag involved.

| file:line | what it logs | path |
|---|---|---|
| `p3_compare_regions/lib/P3SEEDImpl.pm:124` and `:191` | `print STDERR "Compare region using token $api->{token}\n"` | **Live and hot.** Above the `_new_service` branch, so it runs on every call — and this is the genome-browser widget, the highest-QPS `P3DataAPI` consumer on the site. Every request writes the caller's token to the starman log. |
| `codon_trees/bvbrc_gene_tree/service-scripts/App-GeneTree.pl:1229` | `print STDERR "get_ws_file: base=$base, file=$file, ws=$ws, token=$token\n"` | compute job; workspace token into the job's stderr, which is retained with the job output |
| `app_service/lib/Bio/KBase/AppService/Monitor.pm:41` | `print STDERR Dumper($impl, session('token'))` | Dancer `get '/'` route. Dumps the session token **and the whole `$impl` object**, i.e. the service's configuration, not just a token. Note it constructs `Bio::KBase::AppService::Awe` — AWE is long dead (`deploy.cfg`'s `awe-server` points at a decommissioned host), so this route is likely dead too; confirm, then delete the route rather than just the print. |

The fix is deletion in every case — none of these is load-bearing. Two reasons to do it
rather than leave it:

- It contradicts the posture the rest of the tree takes. The `P3_DEBUG_HTTP` work
  deliberately redacts `Authorization` / `Cookie` / `X-Auth-Token` as
  `<redacted, N bytes>`, and both test suites assert a token cannot appear in a dump.
  Here the token is printed in the clear on the normal path, with no flag to turn off.
- A token in a log is a credential at rest with a different lifetime and a different
  audience than the request that carried it.

Checked tree-wide while here: the other near-misses are already commented out
(`AppServiceImpl.pm:123`, `MinhashImpl.pm:429`, `App-GeneTree.pl:509`) or are parser
tokens rather than auth tokens (`MOTree.pm:84`, `typedoc.pm:1195`). Worth a
`print.*token` grep as part of §8 Phase 5's literal scan, since the same guard pass can
cover both.

---

## 10. Python — out of scope here, but it blocks the claim (added 2026-10-22)

This plan covers Perl and Go. A survey of the Python clients found a third
implementation that no one had looked at, and it is in the worst state of the three.
**Until it is addressed, "the clients implement the contract" is not a true statement**
— which matters because that claim is the gate on enabling admission control.

Findings, all verified:

- **No shared client exists.** ~22 modules call the data API or a JSONRPC service
  directly with `requests` or `urllib.request`. There is no Python `P3ClientUA`: no
  agent, no `classify_response`, no retry budget, no backoff.
- **No User-Agent is set anywhere.** Zero `.py` files in the tree set one and zero
  contain a `bvbrc-*` string. `Python-urllib` is **already blocked** with 403
  `error code: 1010` on `www.bv-brc.org/api` — the default endpoint, which
  `libwww-perl` still passes — so some of this is broken today rather than at the
  allowlist cutover. `requests` is unblocked for now.
- **One 429-aware path exists and should not be the model.** `sra_tools.py:44-64`:
  `while True:` with no cap, delay `retry_count + random.uniform(0, 2)` which
  **ignores `Retry-After`** and can retry in ~0 s, 400 lumped in with 429.
- **The blocking problem is silent-empty-result**, not the agent. The root is
  `p3_core/lib/bvbrc_api.py:32-35` `getQueryData`, a **generator** whose
  `return None` on `not r.ok` raises `StopIteration` rather than returning — the
  caller's `for` loop simply runs zero times, so a shed request and an empty result
  are indistinguishable. `compare_systems_lib.py:92` consumes it and writes an empty
  protein-families report **with a zero exit status**. The pattern repeats in
  `fqutil_api.py`, `diffexp_api.py`, `codon_trees/lib/patric_api.py` and
  `run_ha_subtype_numbering_conversion.py:117-121`.

**Sequencing.** Fixing the silent-empty cases is worth doing *independently of 429* and
should not wait for this plan: they already mistranslate a Cloudflare block or a 503
into "no data", and the fix (`raise_for_status()`, which `run_treesort.py` and the
JSONRPC template already use correctly) carries no policy question.

**Leverage, and the order it has to happen in.**

1. **`typecomp/lib/Bio/KBase/KIDL/python_client.tt`** — one template emits all eight
   Python JSONRPC clients, and its `_call` is their entire HTTP surface, so both the
   agent (`self._headers`, `:122`, currently `AUTHORIZATION` only) and any 429
   handling belong there. Twelve Makefiles run `compile_typespec`, so **a patch to a
   generated client is reverted by the next build** — the template must go first.
   This is the same two-sided fix the Perl templates needed, and it has the same
   catch: **two of the eight are tracked** (`Workspace`'s `WorkspaceClient.py` and
   `sra_cache_service`'s `SRACacheClient.py`) and need their own edit on top of the
   template; the other six regenerate. The tracked *Python* set is not the same as
   the tracked *Perl* set, so do not reason across from one.
2. **`p3_core/lib/bvbrc_api.py`** — the agent plus the silent-empty cluster; shared
   by ComparativeSystems and RNASeq.
3. **`p3_fqutils/lib/{fqutil_api,fastq_utils}.py`** — the user-facing `p3-fqutils`.
4. The standalone service scripts (`codon_trees/lib/patric_api.py`,
   `diffexp_api.py`, `run_ha_subtype_numbering_conversion.py`, the two
   `expression_transform*.py`, `run_rnaseq.py`).

Ruled out by the survey, so nobody re-walks them: the server-side `*Impl.py` files
make no outbound HTTP calls (the hundreds of `.bak-*` copies beside them are editor
backups), the Snakemake files contain no HTTP, and `CEPI-PPI/conda/` is a vendored
environment rather than project code.

**Not a risk despite appearances:** `p3-sra` is a wrapped Python tool but talks only to
NCBI, so it is outside the 1010 problem. `p3-fqutils` is inside it.

---

## Merge order

**`p3_auth` → `p3_core` → `p3_cli`**, each merged and pushed before the next is opened.
The Go SDK is independent and can land in parallel. Non-negotiable: see the three-week
`Undefined subroutine &P3ClientUA::retry_request` outage recorded in CLAUDE.md.

Quick skew check: `grep -c '^sub ' p3_auth/lib/P3ClientUA.pm` — 19 today, higher after §1.

The §8 image work is independent of all of it and can proceed in parallel — but it gates
the live half of Verification, so start it early.

---

## Verification

**Unit** — `cd p3_auth && perl client-tests/p3-client-429.t` (note `make test` is
pre-existing-broken here: `test-libs` does `cd Bio-KBase-Auth`, which does not exist).
`cd p3_core && make test-client`. `cd BV-BRC-Go-SDK && go test ./...`.

**Against a real shedding server** — needs the alpha test image from §8, and the spec
ships the driver:

```bash
node scripts/verify-protections.js <endpoint> --expect-429 --concurrency 40
```

Run on a test deployment **with admission control enabled**, then confirm, per the spec's
own checklist:

- *Interactive*: receives 429s without erroring; waits **approximately `Retry-After`, and
  measurably not less** (the spec singles this out as worth measuring rather than
  eyeballing — "a client that handles 429 by retrying after 100 ms is worse than one that
  fails immediately"); gives up at 3; shows a busy message, not an empty result; does not
  open more connections while backing off.
- *Unattended*: **hold the server shedding for several minutes, then release it, and
  confirm the job finishes on its own with no human intervention.** This is the one point
  to test deliberately — it is the entire purpose of the mode. Check the backoff log shows
  waits growing to ~300 s and holding there, rather than retrying at the original
  `Retry-After` forever.
- A killed unattended Go dump resumes byte-identically with `--resume`.

**Cross-check the two tools agree** — the submit-suite pattern: run the same query under
`p3-all-genomes` (Go) and its Perl counterpart against the shedding endpoint and compare
row counts and exit status.

---

## Open risks

- **We are knowingly not spec-exact on one point.** The spec says an unattended client
  must never give up on attempt count; we give it a finite default budget (§Decision 1).
  The justification is §6 and §7 — in this tree the unbounded case is served by an
  *outer* retry that is already hostile, and almost nothing checkpoints. Worth raising
  with the API team rather than quietly diverging: the one caller that genuinely matches
  the spec's intent is the Go `--resume` bulk dump, and that one should default to
  `--max-wait 0`.
- **A process-wide budget is global state**, with the usual hazards: a long-lived service
  worker must reset it per request (`reset_shed_budget`, class C/A), and a forked child
  inherits a copy rather than sharing — which is the behaviour we want under
  `LPTScheduler`/`pareach`, but it means N workers can collectively wait N × budget.
  Document it; do not try to share it across processes.
- **The default mode is a compiled-in constant, so getting it wrong is silent.** There is
  no TTY tell-tale to fall back on. The mitigation is that the backoff log names the mode
  and the remaining budget on every line.
- **`Retry-After` is only as good as the server's estimate.** If admission control is
  tuned to emit a large value under sustained load, interactive clients will give up after
  three long waits and users will read that as an outage. Worth a measurement pass once
  admission control is enabled on alpha.
- **The 429 carve-out in `is_cloudflare_block` changes an error message users have been
  taught to recognise.** Anyone who learned to read "blocked by Cloudflare" as "rate
  limited" will see new text.
- **`mode` defaults differ by stream.** Perl keys off `-t STDOUT`; a script redirecting
  only stderr gets unattended. That is the intended heuristic, but it means the same
  command behaves differently under `| head`. The explicit flag is the escape hatch.
