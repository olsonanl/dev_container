# Retry-on-failure for the Perl Workspace clients — plan, as built

Status: **implemented 2026-08-31**, all six steps landed as local commits across four
modules. Nothing pushed; no PRs opened; nothing deployed.

This document is the original plan updated with what implementation actually found.
Sections marked **[found during implementation]** were not in the approved plan.

---

## Context

Two production incidents, both transient network faults against `www.bv-brc.org`:

**A — a GenomeAnnotationGenbank job died** writing its output:
```
Error invoking method create: 500 Can't connect to www.bv-brc.org:443
  (SSL connect attempt failed error:0A000126:SSL routines::unexpected eof while reading)
  at .../WorkspaceClient.pm line 248
  ...WorkspaceClientExt::save_file_to_file called at .../GenomeAnnotationCore.pm line 431
```

**B — the workspace health check paged**: `ping failed: 500 read timeout` after 10.19s.
Every subsequent operation in the same run succeeded (`create` dir 4.7s, then all
sub-second) — a ~10–15s service stall. The same run also emitted
`# Looks like you planned 1 test but ran 2.`

Neither is a bug in the Workspace service. Both are one-off transport faults that a retry
absorbs. Before this change the Workspace client had **no retry at any layer**.

### The finding that shaped the plan (confirmed in implementation)

typecomp already shipped a retry loop (`p3_client_stub.tt`), enabled per-module by
`compile_typespec --enable-retries`. `genome_annotation`, `homology_service` and
`p3_compare_regions` pass it; `Workspace`, `app_service`, `bvbrc_solr_proxy` and
`p3_solr_pipeline` do not.

**Simply adding the flag would not have fixed Failure A.** The template gated
LWP-internal errors on `$msg =~ /timeout|connection refused/i`. Verified against real
LWP 6.72 message strings:

| message | old regex |
|---|---|
| `Can't connect to …:443 (SSL connect attempt failed …unexpected eof while reading)` | **no match** ← Failure A |
| `Can't connect to …:443 (Connection timed out)` | **no match** (LWP says "timed out") |
| `Can't connect to …:443 (System error)` — DNS failure | **no match** |
| `Can't connect to 127.0.0.1:35603` — TLS handshake, no parenthetical at all | **no match** |
| `Server closed connection without sending any data back` | **no match** (keep-alive race) |
| `Connection reset by peer` / `(Bad hostname)` | **no match** |
| `read timeout` / `(Connection refused)` | match |

The fix is to anchor on the prefix, not enumerate reasons. `LWP/Protocol/http.pm:38`
builds `"Can't connect to $host:$port"` **unconditionally, before it knows why**,
appending a parenthetical only when it can extract one. Matching that prefix covers every
connect-phase failure including ones LWP hasn't invented yet.

Confirmed live by loopback fault injection: `Can't connect to 127.0.0.1:1 (Connection
refused)` and a bare `Can't connect to 127.0.0.1:42683` (failed TLS handshake, no
parenthetical) both classify `NEVER_SENT`.

So the change was **widen the predicate first, then turn it on** — in that order.

### Hazards that constrained the design

**1. A retried `HTTP::Request` silently uploads nothing.** Both Shock PUTs set
`local $HTTP::Request::Common::DYNAMIC_FILE_UPLOAD = 1`, making the body a closure that
**destructively `shift`s** its captured `@parts` (`HTTP/Request/Common.pm:236-269`).
Measured:

```
attempt 1 streamed: 50190 bytes
attempt 2 streamed: 0 bytes
>>> REPLAY SENDS 0 BYTES UNDER Content-Length: 50190 <<<
```

A partially-streamed replay instead croaks `length of data sent did not match calculated
Content-Length header`. **This rules out a `LWP::UserAgent` subclass**
(`RateLimitedUserAgent`, `LWP::UserAgent::Determined`) — they re-issue the same request
object. The retry helper takes a **request factory closure**, so the unsafe thing is
unexpressible: `retry_request` dies unless `$make_request` is a CODE ref.

**2. `is_cloudflare_block` is the wrong bail predicate.** It covers `403, 429, 503,
520..527, 530`. CF 520–527 are *origin-unreachable* errors — exactly what a retry is for.
Bailing on them would be worse than no retry. A narrower `is_cloudflare_policy_block` (the
1010/WAF family, genuinely `retryable:false`) was added and `is_cloudflare_block` left
alone — its tests pin it and `P3DataAPI.pm:503-508` depends on its current meaning.

**3. [found during implementation] LWP reports a truncated body as `200 OK`.** A server
that closes the connection mid-body yields a response that `is_success`, carries the full
`Content-Length`, and has **no `X-Died`, `Client-Aborted` or `Client-Warning` header of
any kind**. Measured: `status=200 OK is_success=1 bytes_delivered=400` against a promised
1000, classifying `NO_RETRY`. Silent truncation of a download is worse than a failed
download, and nothing in the classifier could see it. This is what
`detect_truncated_body` exists for; it was not in the approved plan.

---

## Design

A three-way classifier keyed on **evidence of delivery**, not on method name (the template
serves 7 services with disjoint method sets):

```
NEVER_SENT   provably not delivered — connect/DNS/TLS-handshake failure, CF 521/522/523.
             Safe to retry ANY method, including create/copy/delete.  ← Failure A
MAYBE_SENT   on the wire, answer lost — read timeout, empty reply, 408/429/502/503/504.
NO_RETRY     4xx, genuine origin 5xx, CF policy block, certificate verify failed.
```

Default retries **both** tiers. Restricting MAYBE_SENT would be a behavior regression for
the three modules that have retried 502/503/504 on mutating methods for years. The actual
failing call is `create(… overwrite => 1)`, which `WorkspaceImpl.pm:914` makes idempotent
for files.

`app_service` is the sharp edge — retrying `start_app` on a 504 submits two jobs — so
`--retry-idempotent-only` (NEVER_SENT only) exists for it to use if it ever enables
retries. **Not enabled anywhere in this change.**

The classifier lives in **`P3ClientUA`** (p3_auth): one place, unit-testable, and every
`--patric` client already depends on p3_auth. The retry log line carries `$obj->{method}`
— so when a duplicate `create` later errors "already exists", the line above explains why.

---

## What landed

| module | branch | base | commits |
|---|---|---|---|
| `p3_auth` | `feature/http-client-retry` | `bvbrc/master` @ `162e8b0` | `fc2bb2a`, `ab703c5` |
| `typecomp` | `feature/retry-classifier` | `origin/master` | `3f060f0` |
| `Workspace` | `feature/client-retry` | `origin/master` (+6 pre-existing local) | `798ceb4`, `2cab8c5`, `013e59a` |
| `p3_cli` | `feature/http-diagnostics-cloudflare` | `upstream/master` (+2 pre-existing local) | `1efc96a` |

Remotes worth noting: p3_auth's BV-BRC remote is **`bvbrc`** (not `upstream`); typecomp has
only `origin` = `olsonanl/typecomp`; Workspace and p3_cli both have `upstream` = BV-BRC.

### Step 0 — branch state (resolved)

The plan flagged that `P3ClientUA` sat on an unmerged `feature/client-product-identity`.
That resolved itself mid-flight: **p3_auth master absorbed the
`fix/p3dataapi-user-agent` / `feature/http-diagnostics-cloudflare` work** (`bvbrc/master`
= `162e8b0`, "Merge pull request #6"). The retry branch is based on that merged master, so
nothing downstream is blocked on an unmerged prerequisite any more.

### Step A — `p3_auth`: the shared policy

`lib/P3ClientUA.pm`, commit `fc2bb2a`:

- `is_cloudflare_policy_block($res)` — `CF-Mitigated`, or 403 + the 10xx body markers only.
- `classify_response($res)` → `NO_RETRY` / `NEVER_SENT` / `MAYBE_SENT`.
  - `NO_RETRY` if `is_success`, or `is_cloudflare_policy_block`.
  - LWP-internal branch: `code == 500 && header('client-warning') eq 'Internal response'`.
    This discriminator is what keeps genuine origin 500s from looping.
    - `certificate verify failed` → `NO_RETRY` (**tested before the prefix** — LWP extracts
      it as a parenthetical on the `Can't connect` string, `Protocol/http.pm:43`).
    - `/^Can't connect to /m`, proxy connect failed, DNS strings → `NEVER_SENT`.
    - `read timeout`, `Server closed connection without sending`, `Connection reset by
      peer`, `Broken pipe`, `write failed`, `SSL read error`, `unexpected eof` →
      `MAYBE_SENT`.
  - CF origin codes when the response looks like Cloudflare: 521/522/523 → `NEVER_SENT`;
    520/524/525/526/527/530 → `MAYBE_SENT`.
  - `408/429/502/503/504` → `MAYBE_SENT`.
- `retry_after_seconds($res)` — integer and HTTP-date forms, clamped to remaining budget.
- `retry_request($ua, $make_request, %opts)` — **`$make_request` is a closure returning a
  fresh `HTTP::Request`, never a request object; the function dies if handed anything but
  a CODE ref.** Opts: `what`, `idempotent_only`, `max_elapsed`, `on_retry`, and injectable
  `sleeper`/`now` so backoff is testable in milliseconds.

**Dead entries dropped** from the inherited status set, with a comment so they aren't
cargo-culted back: `200` is unreachable (`is_success` is tested first) and `110` is the
`ETIMEDOUT` errno, not an HTTP status — LWP puts 500 in `->code` for every internal
failure. Both came from `ClientThing.pm:673`, which has the same dead entries.

**Backoff:** exponential with full jitter, `min(60, 2**n) * (0.5 + rand())`, bounded by a
wall-clock budget. The old fixed `(1,2,5,10,20,60×6)` table is second-aligned, so a stall
wakes hundreds of concurrent annotation jobs on the same second.

Env vars:
- **`P3_HTTP_RETRY_DISABLE=1`** — hard off. Not a nicety: without it the health check can
  no longer observe the outage it exists to detect, and CI hangs for minutes per failing
  assert.
- **`P3_HTTP_RETRY_MAX_ELAPSED`** (seconds, default 300) — a *time* budget, not a count.
  Operators reason in "must not hang more than N minutes". No count knob; two knobs
  disagree.

**[found during implementation]** commit `ab703c5` adds `detect_truncated_body($res,
$received)`: returns `$res` untouched unless it `is_success` and has a `Content-Length`
that exceeds what was actually received, in which case it synthesizes
`502 Truncated response body: received N of M bytes` carrying the original headers and
request. `$received` may be passed explicitly (the `:content_cb` paths count bytes
themselves); otherwise it is `length($res->content)`. Chunked responses (no
`Content-Length`) and already-failed responses pass through. Requires `use HTTP::Response;`
at the top of the module and is exported via `@EXPORT_OK`.

Test `client-tests/p3-client-retry.t` — **103 tests, all passing** (up from the planned
~91; the extra 12 are the truncation work). Reuses `p3-client-ua.t`'s `cf_block_*_response`
fixtures. `make test` in p3_auth is pre-existing-broken (`test-libs` cds into a
nonexistent `Bio-KBase-Auth`); run `perl client-tests/p3-client-retry.t` directly.

### Step B — `typecomp`: widen the predicate, delegate to the shared policy

`lib/Bio/KBase/KIDL/p3_client_stub.tt`, commit `3f060f0`:
- `[% IF enable_client_retry %]use P3ClientUA;[% END %]`. **Gated on the retry flag, not on
  `authenticated`** — the `RpcClient` package is emitted for unauthenticated `--patric`
  specs too, which have no guaranteed p3_auth dependency.
- fixed table and `%codes_to_retry` deleted; inline predicate replaced with
  `P3ClientUA::classify_response($result)`.
- jittered backoff + elapsed budget; `$obj->{method}` added to the log line.
- `[% IF retry_idempotent_only %]` stops on `MAYBE_SENT`.
- `scripts/compile_typespec.pl` gained `--retry-idempotent-only`, mirroring
  `--enable-retries`.

**[found during implementation] Template chomp is load-bearing; leave it alone.** The
generated retry clients contain a cosmetically ugly `while (1)\n\n{`. Changing
`[% END %]` to `[% END -%]` fixes that *and* silently removes a blank line from every
**non**-retry client (app_service, bvbrc_solr_proxy, p3_solr_pipeline) the next time
anyone regenerates them. Verified empirically with a standalone TT script (run under
`/home/olson/P3/dev-ubuntu/runtime/bin/perl` — the system perl has no `Template.pm`). The
change was reverted; the blank line stays so non-retry clients stay byte-identical.

**[found during implementation] The three other modules could not be committed.**
The plan said to regenerate and commit `genome_annotation`, `homology_service` and
`p3_compare_regions` clients deliberately. In practice:
- `genome_annotation/lib/Bio/KBase/GenomeAnnotation/Client.pm` regenerates with **709
  changed lines**, because the tree carries unrelated `feature/analysis-events` spec drift
  (`viral_family`, `tool_version`, `success`, `metadata`). Committing it would fold two
  unrelated changes together. **Reverted, not committed.**
- `homology_service` and `p3_compare_regions` **do not track their generated clients at
  all** — there is nothing to commit.

All three still pick up the new retry policy at build/deploy time, when their client is
regenerated. The intent of the plan item (no invisible arming) is served by this note
rather than by a commit.

### Step C — `Workspace`: turn retries on

Commit `798ceb4`:
- `Makefile` — `--enable-retries \` added after `--patric \`.
- `DEPENDENCIES` (was empty) — `p3_auth typecomp`.
- regenerated `lib/Bio/P3/Workspace/WorkspaceClient.pm`, **+72 lines, confined to
  `RpcClient::call`**, committed in the same commit so the generated file never disagrees
  with the Makefile. The default-URL landmine did not fire: `WorkspaceClient.pm:32` still
  matches `Makefile:18 SERVICE_URL`.

### Step D — `WorkspaceClientExt.pm` Shock paths

Commit `2cab8c5`, +94/−23. Largest data-integrity exposure; not reachable from the
template at all.

- explicit `use HTTP::Request::Common;` and `use P3ClientUA;`. (Neither was loaded
  explicitly; it worked only because the preceding `create` RPC lazily required it. Not a
  live bug — `$DYNAMIC_FILE_UPLOAD` is `our … ||= 0` so the `local` survives a later load
  — but one refactor away from one.)
- all four bare `LWP::UserAgent->new()` → `P3ClientUA::new_ua()` (`save_file_to_file` keeps
  `timeout => 86400`). These previously sent LWP's default UA — the string Cloudflare
  1010-bans — and got no HTTP diagnostics.
- both Shock PUTs build their request in a **factory closure defined inside the
  `local $DYNAMIC_FILE_UPLOAD = 1` scope**.
- `copy_files_to_handles` gained the **write-mark guard**: `my $mark = tell($fh)` before
  the first attempt, a byte counter `$got` incremented by the `:content_cb`, and a `$send`
  closure that on any retry either rewinds (`seek` + `truncate` back to `$mark`) or dies
  rather than append a second copy. Handles are caller-supplied and may be pipes, where
  `tell` returns −1 and the rewind is refused. The bare `warn` on failure was promoted to
  `die`.
- **[found during implementation]** that same `$send` returns
  `P3ClientUA::detect_truncated_body($u->request($req, $cb), $got)`, so a short download is
  a 502 that retries rather than a silent success. `shock_read_bytes` routes through it too.
- the uncommitted `print STDERR $sres->headers->as_string;` that was firing on every
  successful upload is gone.

Retries are on the **PUT**, not the whole create-plus-PUT: each re-run of
`create({createUploadNodes => 1})` would mint a fresh Shock node and abandon the last.

### Step E — `p3_cli` fork

`lib/P3WorkspaceClient.pm`, commit `1efc96a`, +126/−17. This is a vendored, older-generation
client (`use base 'JSON::RPC::Legacy::Client'`) — not regenerated, so it got the same logic
by hand. `RpcClient::call` there returns a `JSON::RPC::Legacy::ReturnObject`, not a decoded
hashref: textually similar to the template, structurally not.

- `use HTTP::Request::Common;` + `use P3ClientUA;` in the top package.
- `$ua->agent(P3ClientUA::user_agent_string());` — **standalone bug fix**; this path was
  sending `libwww-perl/6.72` on every workspace RPC. It now reports `BV-BRC P3 Client`.
- hand-written retry loop replacing the empty bare block in `RpcClient::call`.
- the same rewind/truncation guard in `copy_files_to_handles`; factory closures in both
  `save_*_to_file`.
- `save_file_to_file` **never checked `is_success`** — it `print STDERR Dumper(...)` and
  returned as though the upload had worked. Now dies with the status line and body. Fixed
  regardless of the retry work.

### Step F — health check

`Workspace/service-scripts/p3x-workspace-health-check.pl`, commit `013e59a`. The file was
**untracked**; the commit adds all 579 lines.

- **Two probes, not a retried ping.** The whole check body runs under
  `local $ENV{P3_HTTP_RETRY_DISABLE} = 1` — one attempt per operation, which is raw
  availability and the signal Failure B actually was. The connectivity subtest then probes
  again with retries on (`local $ENV{P3_HTTP_RETRY_DISABLE} = 0` inside that one closure,
  `max_elapsed => 60`) and reports it as user-visible availability. `plan tests => 2`.
  Metrics `ws_ping` and `ws_ping_retried`; a blip reads as `ws_ping_ok 0` alongside
  `ws_ping_retried_ok 1`. Neither meaning is hidden.
- **`ws_ping_retried` is emitted on every run**, reusing the raw timing when the first
  probe succeeded — otherwise the Ganglia gauge goes stale between incidents. The reuse
  looks the metric up by name (`grep { $_->[0] eq 'ws_ping' } @metrics`); an earlier draft
  indexed `$metrics[-1][1]` and would have broken the moment another metric was appended.
- **The `plan tests` bug was systemic, not local.** `$timed` called `Test::More::fail` and
  the caller then ran its own `ok(...)`, so *every* subtest was under-planned by one per
  failing operation. `$timed` now `diag`s; the caller's `ok(defined $result, ...)` is the
  sole assertion and no plan numbers change.
- `P3ClientUA::new_ua(timeout => 10)` for the ping UA.

**[found during implementation] Where the disable is scoped matters.** An early draft put
`local $ENV{P3_HTTP_RETRY_DISABLE} = 1;` inside the raw-ping closure, where a plain
`$ua->get` never consults it — dead code that read as protection. It belongs immediately
before the `WorkspaceClientExt->new(...)` that the rest of the check drives.

---

## Verification (all performed)

**Unit** — `p3_auth/client-tests/p3-client-retry.t`, offline, 103 assertions:

| fixture | expect | result |
|---|---|---|
| 500 + `Internal response` + `Can't connect to …(SSL connect attempt failed …unexpected eof)` | `NEVER_SENT` — **Failure A regression test** | pass |
| … `(Connection timed out)` / `(Connection refused)` / `(System error)` / `(Bad hostname)` / bare `Can't connect to h:443` | `NEVER_SENT` | pass |
| … `read timeout` | `MAYBE_SENT` — Failure B's shape | pass |
| … `Server closed connection without sending…` / `Connection reset by peer` | `MAYBE_SENT` | pass |
| … `(certificate verify failed)` | `NO_RETRY` | pass |
| 500 **without** `client-warning` | `NO_RETRY` — real origin 500s don't loop | pass |
| CF 1010, all three body forms | `NO_RETRY` | pass |
| CF 522 html vs CF 429 | `NEVER_SENT` / `MAYBE_SENT` | pass |
| 404 / 401 / 400 | `NO_RETRY` | pass |
| `Retry-After: 30` and HTTP-date form | correct seconds, clamped | pass |
| **replay regression** — drain a `DYNAMIC_FILE_UPLOAD` body to exhaustion, call again | second call yields nothing | pass |
| **[new]** truncated body: complete unchanged; 400-of-1000 → 502; explicit `$received` honored; chunked untouched; failures untouched | | pass |
| **[new]** live-socket `SKIP` block: fork a server that sends 400 of a promised 1000 | `ok($res->is_success, 'LWP reports a truncated body as a success (this is the defect)')` then `detect_truncated_body` catches it | pass |

`p3-client-ua.t` still 27/27 — the pre-existing suite is unbroken.

**Fault injection** (live, no outage needed — all four work):
1. Connection refused — `http://127.0.0.1:1/` → `(Connection refused)`.
2. Read timeout — `IO::Socket::INET->new(Listen => 5)`, never `accept`; the kernel backlog
   completes the handshake, so this works single-process, no fork.
3. TLS handshake failure — `https://` to that same plaintext listener → bare
   `Can't connect to 127.0.0.1:PORT`. Closest reproduction of Failure A needing no certs,
   and the case the old regex missed.
4. DNS — `http://no-such-host-xyzzy.invalid/` → `(System error)`.

**Integration:**
- **Replay hazard proven mitigated end-to-end**, not just unit-tested. A forked server that
  503s the first attempt and drains the second: `promised=10000201 received=10000201`. The
  factory re-streamed all 10 MB.
- **Download rewind guard proven.** Pre-write a `PREEXISTING:` prefix, mark, truncate the
  first attempt (caught as `502 Truncated response body: received 400 of 1000 bytes`),
  retry: exactly one full copy, prefix intact, no duplication.
- **Both clients live against production.** 2 MB Shock round-trips through
  `Bio::P3::Workspace::WorkspaceClientExt` and `P3WorkspaceClientExt` to
  `/olson@patricbrc.org/PATRIC-QA/retry-smoke{,2}`, md5 identical both ways,
  `shock_read_bytes` returning exactly 64 bytes; artifacts deleted afterwards.
- **Health check, dead endpoint** (`--url http://127.0.0.1:1`): exit 25, zero
  `planned … but ran` mismatches, plan lines `1..2 / 1..3 / 1..4 / 1..4` matching their
  assertion counts. Operations fail in ~0.001s (retries disabled for the body) while the
  retried probe correctly spends 33.9s across 5 backed-off attempts.
- **Health check, live** against `p3.theseed.org`: exit 0, all 10 subtests green, ping
  0.134s. With a stub `gmetric` on `PATH`, both `ws_ping_retried` and `ws_ping_retried_ok`
  confirmed on the wire.
- `git diff --stat` after Workspace regeneration: one file, changes confined to
  `RpcClient::call`.

**Not done:** resubmitting the GenomeAnnotationGenbank job that produced Failure A. That
needs a deploy first.

---

## Risks (unchanged unless noted)

1. **Silent truncation via request replay** — mitigated by the factory signature, pinned by
   the replay regression test.
2. **`:content_cb` double-write** on download retry — mitigated by the write-mark guard,
   which refuses (dies) rather than duplicate when the handle cannot be rewound.
3. **Retries hiding outages from monitoring** — mitigated by `P3_HTTP_RETRY_DISABLE` and the
   two-probe health check.
4. **Duplicate mutations on the MAYBE_SENT tier** — bounded, and pre-existing for three
   modules. `--retry-idempotent-only` is the answer when `app_service` enables retries.
5. **Orphaned Shock nodes** if a retry re-runs `create({createUploadNodes => 1})` — a leak,
   not corruption. Avoided by retrying the PUT rather than the create.
6. **Re-PUT to a node with a partial upload** — Shock may 4xx; the classifier won't retry a
   4xx, so it surfaces as an honest error. **Still unconfirmed against live Shock** — the
   integration test exercised a 503-then-success, not a partial-then-re-PUT.
7. **Latency amplification** — a 300s budget × 1000 files is days. The app-service job
   timeout is the backstop; the retry log line names the method so a job log can be
   diagnosed.
8. **Backoff schedule changes for three live modules** (fixed table → jittered exponential)
   the next time their clients regenerate. Called out in `3f060f0`'s message.
9. **Regeneration churn** — realized, and worse than expected for `genome_annotation`
   (709 lines of unrelated spec drift). See Step B.
10. **Don't "fix" `is_cloudflare_block`** to serve the retry path — its tests and two
    callers depend on its current meaning.

---

## Deploy sequencing

`deploy-client: compile-typespec`, so the Makefile flag takes effect at deploy time and
regenerates *in the deploy tree* — if the committed file and the deploy-time regeneration
disagree, **deploy wins silently**. In a deployed build `compile_typespec` resolves the
template from `$TARGET/lib/Bio/KBase/KIDL/`, so **typecomp must deploy before Workspace in
the same pass**. In a dev build `PERL5LIB` puts `modules/typecomp/lib` first, so the source
template is used directly.

Dependency order for the whole change: **p3_auth → typecomp → Workspace**, with p3_cli
depending only on p3_auth.

## Remaining work

- Push the four branches and open PRs (p3_auth → `bvbrc`, typecomp → `origin`, Workspace →
  `upstream`, p3_cli → `upstream`). Note SSH to GitHub is broken on this host; push with an
  explicit HTTPS URL.
- Deploy in the order above and resubmit the Failure-A job.
- Confirm risk 6 (re-PUT over a partial upload) against live Shock.
- Decide whether `app_service` should adopt `--retry-idempotent-only`. Nothing in this
  change enables it.
