# Implementation plan: `sra_cache_service` (SRACache)

## Context

`PLAN-sra-precache-service.md` (this repo, root) is a mature design sketch —
every architectural decision (API shape, cache placement, eviction, AIMD
concurrency, CLI compatibility with `p3-sra`) is already made through several
rounds of review. This document turns that sketch into a buildable,
dependency-ordered sequence of phases. It does not relitigate any decision in
the design doc; it only adds the scaffolding facts needed to actually build
in this codebase's Go conventions, which the design doc didn't cover: this is
**the first Go-based JSONRPC service** in the tree (confirmed by the user
directly, and independently by grep — every existing `jsonrpc` reference in
Go code is client-side), the only prior Go *service* (`Workspace/go`'s
`ws-download`) has no `deploy`/`install` target or daemon-supervision story
at all, and there is no sqlite usage anywhere in Go in this repo. Those three
gaps are real, unsolved work, not "standard plumbing" — they get their own
phases below rather than being hand-waved.

Repo/module name: **`sra_cache_service`**, created at
`https://github.com/BV-BRC/sra_cache_service` (2026-09-28).

---

## Sequencing

| Phase | Deliverable | Depends on |
|---|---|---|
| 0 | Two `BV-BRC-Go-SDK` PRs: extend `sra.Record` + `LookupAll`; promote `p3auth` | — |
| 1 | New repo skeleton, config, bootable binary (`/ping` only) | 0 (via `go.mod replace`, non-blocking) |
| 2 | JSONRPC 1.1 dispatcher + auth gate | 1 |
| 3 | **Deployability spike**: Go binary under monit | 2 |
| 4 | `get_metadata` | 0 (PR A), 2 |
| 5 | Catalog (sqlite) + cache layout + eviction | 1 |
| 6 | AIMD limiter + fetcher + pool → `start_precache`/`precache_status` | 2, 5 |
| 7 | Data plane + signed URLs → `get_sra_data` | 5, 6 |
| 8 | `p3-sra-precache` | 6 |
| 9 | `p3-sra-dump` (p3-sra drop-in) | 4, 7, 8 |
| 10 | Production deployment + live verification | all |

Phases 4 and 5 are independent of each other and can run in parallel once
1-2 land. Phase 3 is deliberately pulled forward (not left adjacent to the
rest of deployment work) because it's the one genuinely unsolved piece with
no precedent anywhere in this repo, and it only needs a binary that answers
`/ping` — retiring that risk early is worth more than sequencing it near the
"deployment" label.

---

## Cross-cutting conventions (every phase)

- **`CGO_ENABLED=0`, `-buildvcs=false`** on every build (the tree mixes git
  and svn checkouts; `BV-BRC-Go-SDK/Makefile:18-21` documents why
  `-buildvcs=false` is required). Version stamped via `-ldflags -X`.
  `CGO_ENABLED=0` is why the catalog needs a **pure-Go sqlite driver**
  (`modernc.org/sqlite`), not `mattn/go-sqlite3`.
- **Config**: the same `deploy.cfg`/`deployment.cfg` INI the Perl services
  read, via `--config`/`$KB_DEPLOYMENT_CONFIG` + `--section`/
  `$KB_SERVICE_NAME`. Port `Workspace/go/internal/wsconfig/wsconfig.go`'s
  `parseINI` (including its `"null"` → unset convention) rather than writing
  a new parser.
- **Logging**: `log/slog` text handler to stderr, level by flag.
- **Shutdown**: `signal.NotifyContext(SIGINT, SIGTERM)` → `Shutdown(30s)`.
  No `WriteTimeout` on the data-plane server (would truncate large
  transfers).
- **Go version**: 1.24+ (forced by `BV-BRC-Go-SDK/go.mod`'s `go 1.24.0`).
- **Cross-repo dependency on `BV-BRC-Go-SDK`**: no existing module in this
  tree depends on another's Go code, so there's no precedent to follow —
  decided here: a `go.mod replace` directive during Phases 0-9 (so
  development isn't blocked on the SDK PRs merging), removed for a pinned
  version before Phase 10's release build. Enforce with a test that fails
  the release build if a `replace` is still present.
- **No always-on network in the default test suite**: gate live tests on
  `BVBRC_TEST_INTEGRATION=1`, the existing SDK convention
  (`BV-BRC-Go-SDK/p3_test.go:306`) — don't invent a new variable.

### JSONRPC 1.1 wire format (verified against real generated code + a captured production error)

- Request: `{"params": [...positional...], "method": "Module.func", "version": "1.1", "id": "<string>"}`.
  `params` is always a JSON array. **Accept either `version` or `jsonrpc` as
  the version-tag field name and ignore its value** — the generated JS
  client emits `version`, a curl example elsewhere in this codebase's docs
  uses `jsonrpc`; don't validate one spelling and reject the other.
- Success: `{"id": <echoed>, "result": [...], "version": "1.1"}`. `result`
  is **always an array**, one element per declared return value. All four
  `SRACache` funcdefs declare exactly one return, so implement the wrapping
  as arity-driven (not hardcoded to length 1) so a future multi-return
  method is a spec change, not a dispatcher change.
- Errors are **HTTP 500**, body `{"error": {"name": "JSONRPCError", "code",
  "message", "error", "data"}, "id", "version": "1.1"}`. `-32603` covers
  internal errors and both `required`-but-missing and `required`-but-invalid
  auth failures (confirmed in `AsyncService.pm:235,243`). `message` is a
  short string, `error` carries the full detail — mirror the Perl side's
  short/full split even though Go has no `$@`.
- `id` must round-trip as `json.RawMessage` (JS sends a numeric string,
  Perl may send a number).
- **Do not require `Content-Type: application/json`** — the generated JS
  client sends the JSON body under jQuery's default form-encoded type.
  Decode the body unconditionally regardless of declared content type.
- Auth token: `Authorization: <raw token>`, **no `Bearer` prefix**
  (`P3AuthToken` convention).

---

## Phase 0 — Cross-repo prerequisites (`BV-BRC-Go-SDK`)

Two independent PRs against `BV-BRC-Go-SDK/sra/sra.go`. Both proceed under a
local `go.mod replace` so they don't serially block Phase 1.

### PR A: extend `sra.Record`, and fix the multi-run gap

Additive changes to `experimentPackage`'s XML struct and `Record`
(`sra.go:41-55`, `284-300`):

- `Platform`: the value is an **element tag name**, not element content
  (`EXPERIMENT/PLATFORM/*[1]`, then the tag name — `sra_tools.py:87`).
  `encoding/xml` needs `[]struct{ XMLName xml.Name; ... }` with `xml:",any"`
  and reading `[0].XMLName.Local`.
- `LibraryLayout`: presence test on `LIBRARY_LAYOUT/PAIRED` (a `*struct{}`
  field as the presence probe) → `"PAIRED"`/`"SINGLE"`, matching
  `sra_tools.py:107`.
- A new `RunRecord` (`Accession`, `SizeBytes`, `TotalBases`, `TotalSpots`,
  `NReads`, `ReadLength`). **Port `sra_tools.py:144-153`'s nreads-counting
  logic exactly** (count `Statistics` children with `count > 0`; the naive
  `@nreads` attribute lies — carry forward the `# nreads might lie. cf
  SRR6263255` comment as the reason).

**Also required, not in the original design doc**: `matchAccession`
(`sra.go:158-186`) returns on the **first matching experiment package** —
verified directly. For an `SRP` study accession, every package in the study
matches, but `Lookup` returns only one. `get_metadata` needs one row per
constituent run across the whole study (matching `parse_accession_metadata`'s
existing flattening behavior). Add `LookupAll(ctx, accessions) (map[string][]Record, missing []string, err error)`
returning every matching package; reimplement `Lookup` as a first-match
wrapper over it so `--validate-srr` is unaffected.

**Tests**: extend `sra/sra_test.go`'s existing `httptest` fixture harness
(`sra/testdata/*.xml`) with cases for ILLUMINA-paired, `PACBIO_SMRT`-single,
an SRP spanning ≥3 packages (asserting `LookupAll` returns all of them), and
SRR6263255's lying-nreads case. One `BVBRC_TEST_INTEGRATION=1` test against
live eutils.

### PR B: promote `p3auth` to a public SDK package

**Decision: promote, don't copy.** New `BV-BRC-Go-SDK/p3auth/` (lift from
`Workspace/go/internal/p3auth/`), imported by the new service.

Why not copy: this exact file already has a documented near-miss —
`p3auth.go:47` records that two *documentation* copies of the trusted-signer
list (`PORT_STATUS.md`, `PORT_PLAN.md`) drifted to 4 entries, missing
`https://user.beta.patricbrc.org/public_key` (verified directly in the
source comment). A third live copy in the new service is the same bug
waiting to happen, in security-critical code, failing silently (rejecting
valid beta tokens). The package is stdlib-only (`crypto/rsa`, `crypto/x509`,
`net/http`) so promoting it costs nothing measurable in the SDK's CLI
binaries, and the new service already depends on the SDK for `sra`, so this
adds no new dependency edge.

Non-blocking follow-up, explicitly out of scope here: migrating
`Workspace/go` itself to the promoted package (its own call, a separate PR,
would give that module its first SDK dependency).

**Tests**: the existing `p3auth_test.go` moves unchanged; `go build ./...`
clean.

---

## Phase 1 — Module skeleton, bootable binary

**Depends on**: nothing blocking (Phase 0 proceeds via `replace`).

Go module at the **repo root** (not a `go/` subdirectory like `Workspace` —
that module is Perl-first with Go bolted on; this one is Go-first, matching
how `BV-BRC-Go-SDK` puts `go.mod` at root).

```
sra_cache_service/
  go.mod  go.sum  README.md
  SRACache.spec
  Makefile                      # include $(TOP_DIR)/tools/Makefile.common
  deploy.cfg
  cmd/sra-cache-server/main.go
  internal/config/config.go
  lib/                          # generated Perl/Python/JS clients
  service/                      # Phase 3
```

- `go.mod`: module `github.com/BV-BRC/sra_cache_service`, `go 1.24`. Deps:
  `BV-BRC-Go-SDK` (via `replace`), `spf13/pflag` (server), `spf13/cobra`
  (CLIs, matching the SDK), `modernc.org/sqlite`.
- `internal/config/config.go`: port `wsconfig.go`'s `parseINI` verbatim.
  Validate at load: cache root exists/writable, `max-cache-size` parses,
  `download-secret` non-empty (see Phase 10 — refuse to start otherwise).
- `cmd/sra-cache-server/main.go`: structural clone of `ws-download/main.go`
  — pflag flags (`--config`, `--section`, `--listen`, `--data-listen`,
  `--log-level`, `--pid-file`, `--version`), `signal.NotifyContext`, two
  `http.Server`s each with `Shutdown(30s)`. Serves only `/ping` at this
  phase.
- `Makefile`: `TOP_DIR = ../..`, `include $(TOP_DIR)/tools/Makefile.common`,
  `SERVICE = SRACache`, `SERVICE_PORT = 7141`, `DATA_SERVICE_PORT = 7142`.
  Targets: `default` (`CGO_ENABLED=0 go build -buildvcs=false ...`), `test`,
  `test-race`, `compile-typespec`, `clean`; deploy targets stubbed until
  Phase 3.
- `compile-typespec`: client-only — `compile_typespec.pl` with `--client
  --py --js` and no `--impl`/`--psgi`/`--service`, generating Perl/Python/JS
  clients with no server stub (the server is Go). **Verify this works on
  first run** — if the tool insists on producing a service module, delete
  the unwanted artifact the way `Workspace/Makefile:103-105` does.
- `SRACache.spec`: §6 of the design doc, verbatim.

**Done when**: `make` builds `bin/sra-cache-server`; it starts against a
test `deploy.cfg`, `curl :7141/ping` → `OK`; SIGTERM exits within 30s;
`go test ./...` and `go vet ./...` clean; `make compile-typespec` produces
the three generated clients.

---

## Phase 2 — JSONRPC 1.1 dispatcher (new, foundational code)

**Depends on**: Phase 1. Can complete against a fake `Validator` before
Phase 0 PR B merges.

Package: `internal/jsonrpc` (in the new service, not the SDK — there's no
second Go JSONRPC server to share it with yet; note it as a promotion
candidate in the package doc if that changes).

- `jsonrpc.go`: envelope types (`id json.RawMessage`, tolerant
  `version`/`jsonrpc` decode), `Server.Register(method, AuthPolicy, arity,
  Handler)`, `ServeHTTP`. Method names split on the last `.`; unknown →
  `-32601`. Decode the body regardless of `Content-Type`. Only `POST` is
  dispatched.
- `errors.go`: `{Name: "JSONRPCError", Code, Message, Error, Data}`;
  constructors for `-32603`/`-32602`/`-32700`/`-32601`. **Auth failure
  messages copied verbatim** from `typecomp/lib/Bio/KBase/KIDL/p3_server_stub.tt:261`
  / `AsyncService.pm:235,243`: `"Authentication required for SRACache but no
  authentication header was passed"` and `"Token validation failed: <err>"`.
- `auth.go`: `AuthPolicy` (`None`/`Optional`/`Required`), `Validator
  interface { Validate(token string) error }` (satisfied by `p3auth.Validator`
  once Phase 0 PR B lands, and by a test fake meanwhile). Gate logic ported
  from `p3_server_stub.tt:245-277` with its exact asymmetry preserved:
  `required` + missing/invalid token → error; **`optional` + invalid token →
  proceed unauthenticated, no error** (must serve both anonymous callers and
  callers with an expired token). On success, put `UserID`/`Token`/
  `Authenticated` on the request context. `ClientIP` via X-Forwarded-For →
  X-Real-IP → `RemoteAddr` — diagnostic only, never authorization.
- `ping.go`: `/ping` → `200 "OK\n"`; `/auth_ping` → 401/403/200, byte-for-byte
  from `p3_server_stub.tt:191-230`. This is what Phase 3's monit check
  backstops.

**Done when**: a golden test posts the exact JS-client body (`Content-Type:
application/x-www-form-urlencoded`, `{"params":[...],"method":"SRACache.echo","version":"1.1","id":"12345"}`)
and gets back the matching envelope; same request with `"jsonrpc":"1.1"`
instead of `"version"` succeeds identically; a `Required` method with no
`Authorization` header → HTTP 500 with the exact Perl error text; an
`Optional` method with a garbage token → HTTP 200,
`Authenticated == false`; numeric and string `id` both round-trip;
`go test -race ./internal/jsonrpc/...` clean.

---

## Phase 3 — Deployability spike: Go binary under monit

**Depends on**: Phase 2 (a binary answering `/ping`).

The genuinely unsolved piece: no Go service in this tree has ever had a
`deploy`/`install` Makefile target or a systemd/monit unit —
`Workspace/go/Makefile` stops at building the binary. The shared convention
(`Workspace`, `p3_minhash`, others) is `deploy-service`/`deploy-monit`
rendering `service/*.tt` via `tpage`, but the existing `start_service.tt`
launches `starman --daemonize --pid $pid_file` — PSGI-specific, does neither
forking nor pidfile-writing the way a static Go binary needs.

- `service/start_service.tt`: same env preamble as the Perl templates
  (`KB_TOP`, `KB_RUNTIME`, `KB_DEPLOYMENT_CONFIG`, etc.), then `setsid` the
  binary into the background (stdout/stderr → `$KB_SERVICE_LOG_DIR/service.log`),
  passing `--pid-file $KB_SERVICE_LOG_DIR/service.pid` — **the binary writes
  its own pidfile** (so a crash-and-restart leaves a correct file, and the
  binary can refuse to start if a live process already holds it), not the
  shell via `$!`. Poll briefly for the pidfile to appear; exit nonzero if it
  never does. Prepend `/vol/patric3/cli/ubuntu-runtime/bin` to `PATH` (where
  `prefetch` actually lives on this host — it's not on `PATH` by default) as
  a fallback; `prefetch-bin` in deploy.cfg wins if set.
- `service/stop_service.tt`: **use `TERM`, matching
  `Workspace/service/stop_service.tt:32-33`'s `download.pid`/`completion.pid`
  lines — not line 31's `QUIT`, which is starman-specific.** `SIGQUIT` to a
  Go process triggers the runtime's default stack-dump-and-die, killing
  in-flight transfers; `signal.NotifyContext` watches `SIGTERM` already.
  This precedent already exists in the same file the new template is
  copied from, so it's a copy-the-right-stanza problem, not new design.
- `service/process.SRACache.tt`: monit config from
  `Workspace/service/process.Workspace.tt`'s shape — `check process SRACache
  with pidfile <log_dir>/service.pid`, start/stop via the two scripts above,
  `if failed port 7141 type tcp ... then restart` and the same for 7142.
  **Verify with `monit -t` that two `if failed port` clauses on one `check
  process` are accepted** — if not, fall back to one port check plus an
  HTTP `/ping` check.
- Makefile: `deploy`, `deploy-client`, `deploy-service` (build
  `CGO_ENABLED=0 GOOS=linux GOARCH=amd64`, install to
  `$(TARGET)/services/SRACache/bin/`), `deploy-monit`, following
  `Workspace/Makefile:107-131`'s `TPAGE_*` pattern. Client CLIs
  (`deploy-client`) need **no `wrap_*.sh` wrapper** — they're static
  binaries, unlike the Perl/Python script path; note this in the Makefile so
  nobody adds one later.

**Done when**: `make deploy TARGET=/tmp/deployment` renders all three files
with substitutions resolved; `start_service` → pidfile appears, `curl
:7141/ping` → `OK`; `stop_service` → process and pidfile gone, exit 0;
running `stop_service` twice is harmless; `monit -t -c <rendered file>`
parses.

---

## Phase 4 — `get_metadata`

**Depends on**: Phase 0 PR A (`LookupAll` + fields), Phase 2. Parallel with
Phase 5.

First real method, deliberately pure/stateless (no sqlite, no subprocess) —
proves the dispatcher against real data before the stateful phases.

- `internal/accession/accession.go`: prefix ∈
  `{SRX,SRP,SRR,DRX,DRP,DRR,ERR,ERX,ERP}` (`sra_import/scripts/p3-sra.py:27`),
  then digits-only, 6-12 char bound (loose on purpose — NCBI has extended
  accession length over time; `p3-sra.py` itself only checks the prefix, so
  this is additive tightening, not a break). `IsRunLevel()` →
  prefix ∈ `{SRR,DRR,ERR}`.
- `internal/metadata/metadata.go`: wraps `sra.Client`, `Lookup(ctx, ids)
  ([]SRAMetadata, error)`. Accepts run/experiment/study accessions, always
  emits **run-level** rows (preserving `parse_accession_metadata`'s existing
  behavior). Maps to the design doc's typed fields — `accession`, `platform`
  (raw NCBI tag, not canonicalized — `ReadSet.pm`/`fastq_utils.py` already
  disagree with each other; don't add a third opinion), `library_layout`,
  `n_reads`, `size_bytes`; everything else `parse_accession_metadata`
  computes goes in `extra`.
- `internal/rpcapi/rpcapi.go`: the `Service` struct wiring deps to methods
  (grown in later phases); `internal/rpcapi/metadata.go`: the
  `SRACache.get_metadata` handler, `AuthOptional`.

**Done when**: dispatcher round-trips a mixed run/study/garbage id list
correctly; and — the real acceptance test — for 3-5 real accessions, the
output's `accession`/`platform`/`library_layout`/`n_reads`/`size_bytes`
**matches `p3-sra --metaonly --metadata-file` field-for-field** (allowing
the `platform_name`→`platform`, `size`→`size_bytes` renames). This is what
actually protects the four downstream `p3-sra` metadata readers the design
doc identified.

---

## Phase 5 — Catalog, cache layout, eviction

**Depends on**: Phase 1 only. No RPC surface yet — tested in isolation so
Phase 6 doesn't relitigate storage correctness.

- `internal/catalog/catalog.go`: `database/sql` over `modernc.org/sqlite`.
  One row per accession (`state`, `message`, `size_bytes`, `queued_time`,
  `cached_time`, `last_access_time`, `pinned_until`, `error_count`).
  Operations: `Get`/`GetMany`/`Upsert`/`Enqueue`/`SetState`/`TouchAccess`/
  `Pin(accession, until)`/`TotalCachedBytes`/`EvictionCandidates(now)`
  (ordered by `last_access_time`, excluding unexpired `pinned_until`)/
  `Requeue` (restart recovery for anything stuck `in_progress`).
  **First task in this phase**: resolve `modernc.org/sqlite`'s DSN/pragma
  syntax and connection-pool discipline — zero precedent in this repo.
  Given V1 is explicitly single-host/single-writer, start with
  `SetMaxOpenConns(1)` on a dedicated write handle plus a separate read
  pool, WAL mode.
- `internal/cache/cache.go`: SSD layout `<cache-root>/sra/<acc[0:3]>/<acc[0:6]>/<acc>/<acc>.sra`
  (mirrors NCBI's own sharding). `Publish` is temp-then-rename within the
  same filesystem (matching `p3_minhash --fetch-dir` / the homology-db
  build's discipline) — a reader never sees a partial file.
- `internal/cache/evict.go`: LRU by `last_access_time`, skipping unexpired
  `pinned_until`. Enforces the three design-doc decisions: evict = delete,
  no NetApp cold tier in V1; pin = the signed URL's own `expires` (no
  separate refcount protocol — wired up fully in Phase 7); an accession
  whose own size exceeds `max-cache-size` → `error` state, never served
  uncached. Runs before publishing a new file.

**Done when**: `go test -race ./internal/catalog/... ./internal/cache/...`
passes, with each of these asserted by name: LRU order, pinned-entry
survival, oversize rejection, eviction freeing exactly enough space and no
more, and partial-file invisibility to a concurrent reader.

---

## Phase 6 — AIMD limiter, fetcher, worker pool → `start_precache`/`precache_status`

**Depends on**: Phase 2, Phase 5.

- `internal/ratelimit/aimd.go`: the design doc's adaptive limiter —
  `Acquire(ctx) (release func())`, `ReportSuccess()`, `ReportThrottle()`,
  `Current() int` (exposed as a metric). Starts at `initial-concurrent-prefetch`
  (2-4, explicitly an unvalidated guess), +1 per success window,
  multiplicative backoff on any throttle signal, hard-capped by
  `max-concurrent-prefetch`. **Decided: do not persist the ceiling across
  restarts — always re-ramp from the conservative start.** A persisted value
  carries a stale optimistic number forward across exactly the events most
  likely to have invalidated it (config change, network change, a restart
  caused by NCBI-side trouble); the ramp costs seconds and buys correctness.
  Window size / backoff factor are config-overridable constants, deliberately
  left untuned pending Phase 10's live observation (that's the point of
  AIMD — it's discovered, not pre-measured).
- `internal/fetcher/fetcher.go`: `exec.CommandContext` on `prefetch`
  (path from `prefetch-bin` config) into a staging dir. Startup probe
  (`prefetch --version` + a settings-file stat) that logs loudly if the
  service account has no `~/.ncbi/user-settings.mkfg`, rather than failing
  silently differently at first real request.
- `internal/fetcher/classify.go`: exit code + stderr → `precache_state`.
  Reuse `sra_tools.py:369-372`'s proven `/failed to resolve/m` match →
  `not_found`; 429/503/`Retry-After`/reset patterns → `ratelimit.ReportThrottle()`;
  else → `error` with the stderr tail as `message`.
- `internal/fetcher/pool.go`: bounded worker pool draining `queued` rows,
  deduping in-flight accessions, requeuing anything stuck `in_progress` on
  startup.
- `internal/rpcapi/precache.go`: `start_precache` (`AuthRequired`),
  `precache_status` (`AuthOptional`). Both enforce **run-level accessions
  only** — `SRX`/`SRP` → `invalid_id` with message `"SRX/SRP accessions must
  be expanded via get_metadata first"`, keeping every method's request/response
  a clean 1:1.

**Testing note**: the key testability move is a **fake `prefetch` shell
script** on `PATH` in tests (writes a canned file, exits with a canned code,
prints canned stderr) — exercises the full classify/publish/error path with
no network and no real toolkit.

**Done when**: against a running server, `start_precache` → `queued` →
(polling `precache_status`) → `cached`, file present at the expected cache
path with the catalog's recorded size; `start_precache(["SRX000001"])` →
`invalid_id` with the expansion message; missing `Authorization` on
`start_precache` → the `-32603` auth error, while `precache_status` without
one succeeds. One `BVBRC_TEST_INTEGRATION=1` test does one real `prefetch`.

---

## Phase 7 — Data plane + signed URLs → `get_sra_data`

**Depends on**: Phase 5, Phase 6. Modeled on `Workspace/go/internal/dlservice`
+ `Workspace.get_download_url`.

- `internal/dataplane/signer.go`: HMAC-SHA256 over
  `accession | expires | nonce`, keyed by `download-secret`.
  `Mint(accession, ttl) (url, expires)`, `Verify(key) (accession, error)`
  (constant-time compare). **The minted `expires` is the eviction lease from
  Phase 5** — no separate refcount protocol.
- `internal/dataplane/dataplane.go`: `GET`/`HEAD /sra/{key}/{accession}.sra`,
  HTTP range support, `Content-Disposition: attachment`. No `WriteTimeout`.
  On completion, `catalog.TouchAccess`.
- `internal/dataplane/accesslog.go`: **log `ttfb` and `total` transfer time
  as separate fields from day one.** `Workspace/CLAUDE.md` records that a
  multi-day download-stall investigation was solved on first use of exactly
  this split (small ttfb + large total = slow client; large ttfb = slow
  dependency) — build it in now, not after the first incident.
- `internal/rpcapi/data.go`: `get_sra_data` (`AuthOptional`) — validates
  run-level; if not cached, enqueues (the design doc's stated side effect)
  and returns current state with an empty `url`; if cached, mints the URL,
  writes `pinned_until = expires` to the catalog, returns `state`/`url`/`expires`.
- Config: `data-plane-base-url` must be explicit (not inferred) — it may not
  equal `http://<host>:7142` if something fronts it later.

**Done when**: full loop over curl — cold `get_sra_data` → `queued`/empty
url; polling → `cached`/URL; `curl`-ing the URL's bytes sha256-match the
cached file; tampered or expired key → error; and — the cross-cutting
invariant between Phases 5 and 7 — **a minted, unexpired URL blocks
eviction of its accession even under cache pressure**, proven by a test.

---

## Phase 8 — `p3-sra-precache`

**Depends on**: Phase 6.

- `internal/rpcclient/client.go`: a small generic JSONRPC 1.1 client (~60
  lines) — cheaper than generalizing one of the SDK's service-specific
  clients cross-repo.
- `internal/sracacheclient/client.go`: typed wrappers for the four methods.
- `internal/cliroot/cliroot.go`: local copy of the cobra root glue
  (`--version`, `--debug-http`). **Deliberately copied, not promoted** —
  unlike `p3auth`, this is flag registration with no security semantics and
  nothing to drift; cheap to duplicate, not worth a cross-repo PR. The parts
  that do need sharing (`version.SetProduct`, `version.UserAgent`,
  `P3_USER_AGENT`) are already public in `BV-BRC-Go-SDK/version` — import
  those directly.
- `cmd/p3-sra-precache/main.go`: `<accession>...` positional, `--wait`
  (poll `precache_status` to terminal, print a table), default
  fire-and-forget.

**Done when**: `p3-sra-precache --wait SRR...` against a live Phase-6
server prints a table and exits 0; a bogus accession exits nonzero;
`--version` prints the correct `bvbrc-cli-go/<v>` UA line.

---

## Phase 9 — `p3-sra-dump` (drop-in for `p3-sra`)

**Depends on**: Phases 4, 7, 8.

- `cmd/p3-sra-dump/main.go`: `<accession>...`, `--format fastq|fasta`,
  `--fasterq-dump-opts`, `--fastq-dump-opts`, `--staging-dir`, `--outdir`,
  plus compatibility aliases — `--bin`, `--id`, `--out`, `--metaonly`,
  `--metadata-file`, `--sra-metadata-file`, `--gzip`.
- `internal/dumper/dumper.go`: staging precedence `--staging-dir` →
  `$TMPDIR` → `/tmp` (standard Unix precedence, matching what
  `sra_tools.py:294-296` already does for `-t`). Tool selection reproducing
  `sra_tools.py:288-299` exactly: `PACBIO_SMRT` → `fastq-dump --outdir OUT
  <run_id>` (no split); else `fasterq-dump -t <tmpdir> --outdir OUT
  --split-files -f <run_id>`. Dump options passed through opaquely.
  `--gzip` gzips the produced fastq as today. **Cleanup is best-effort on
  normal exit only** (`defer`) — no signal-handler cleanup attempt, per the
  design doc's stated non-goal (promising kill-signal cleanup and half
  delivering it is worse than documenting that it doesn't happen).
- `internal/dumper/metafile.go`: builds the `p3-sra`-compatible
  `--metadata-file` JSON by merging the `get_metadata` response with the
  post-dump file listing (`files`: glob `<outdir>/*<run_id>*`, basenames —
  `sra_tools.py:331-333` verbatim). `files` cannot come from the service; it's
  a post-dump artifact.
- `--sra-metadata-file` (raw NCBI XML): the design doc keeps this flag for
  compatibility but `sra_metadata` doesn't carry the XML (it's write-only
  everywhere it's used today — provenance only, nothing parses it back).
  **Decided**: `p3-sra-dump` fetches the XML directly from eutils itself,
  **only when `--sra-metadata-file` is given** — a rare flag, no schema
  change, bounded to one small efetch on an uncommon path.
- `--staging-dir` help text: the design doc's drafted wording (§7.1),
  verbatim, including the `/dev/shm` memory-cgroup caveat and the
  no-cleanup-after-kill sentence.

**Testing note**: fake `fasterq-dump`/`fastq-dump` scripts on `PATH` (same
trick as Phase 6) for the PacBio-branch/cleanup/golden-metadata tests
without needing the real toolkit.

**Done when**: side-by-side `p3-sra --id SRR... --metadata-file a.json` vs.
`p3-sra-dump SRR... --metadata-file b.json` produce identical fastq
filenames and matching load-bearing metadata keys, for one Illumina-paired,
one Illumina-single, and one PacBio accession.

---

## Phase 10 — Production deployment and live verification

**Depends on**: all.

- Dev_container-side changes: add the repo to `core-modules`, add the
  module + a `[SRACache]` section to the top-level `deploy.cfg`, update
  `modules/CLAUDE.md`'s module table and port list.
- If nginx fronts this service, copy the `proxy_set_header X-Forwarded-For
  $remote_addr;` form `Workspace/CLAUDE.md` documents — **not**
  `$proxy_add_x_forwarded_for`, which lets a client spoof the first hop that
  `ClientIP` reads (diagnostic-only, but still worth getting right).
- `deploy.cfg` shape (two sections, matching the `Workspace`/
  `homology_service` lowercase-compile-time / CamelCase-runtime convention):
  cache root/staging/catalog-db paths, `max-cache-size`, `prefetch-bin`
  (defaulting to `/vol/patric3/cli/ubuntu-runtime/bin/prefetch`),
  `initial-concurrent-prefetch`/`max-concurrent-prefetch`, AIMD tuning
  constants, `data-plane-port`/`data-plane-base-url`, `download-lifetime`,
  `download-secret`, `ncbi-api-key`.
  **`download-secret` and `ncbi-api-key` are bearer secrets; module
  `deploy.cfg` is checked into git.** Ship them empty in the repo copy; real
  values go only into the deployed `deployment.cfg`. **The service must
  refuse to start with an empty `download-secret`** rather than default to
  anything — a guessable signing key makes the whole cache publicly
  readable.

### Live verification checklist

1. Prefetch 20-50 real accessions of varied size; watch `ratelimit.Current()`
   — first real data on the AIMD starting guess, and the only thing that
   establishes the true ceiling (per design, deliberately not
   pre-benchmarked).
2. Artificially small `max-cache-size` on staging: confirm LRU eviction,
   pinned survival, oversize→`error`.
3. Real production token through `/auth_ping` — the only way to exercise
   the real RSA/SHA-1 signer-fetch path end to end.
4. Run one real BV-BRC app that calls `p3-sra` today — `ReadSet.pm`'s path
   is the highest-value target since it's a confirmed `--metadata-file`
   reader — against `p3-sra-dump`, diff the job output.
5. Confirm monit restarts the service when killed, without flapping.
6. Re-verify ports 7141/7142 are actually free on the target host (the
   design doc's evidence is a repo-wide grep; there's no central registry).

---

## Testing strategy, consolidated

| Layer | Default suite | Live-gated (`BVBRC_TEST_INTEGRATION=1`) |
|---|---|---|
| Accession syntax | table tests | — |
| Metadata | `httptest` over XML fixtures | 1 real SRR + 1 SRP |
| JSONRPC dispatcher | golden wire bytes | — |
| Auth | fake `Validator` | real token via `/auth_ping` (Phase 10) |
| Catalog/cache/eviction | `t.TempDir()`, `-race` | — |
| Fetcher/classify | fake `prefetch` script on `PATH` | 1 real `prefetch` |
| AIMD | synthetic success/throttle sequences | observed in Phase 10 |
| Data plane | `httptest` + range tests | — |
| CLIs | `httptest` server + fake dump-tool scripts | side-by-side vs. real `p3-sra` |

Five things that must be live-verified and cannot be honestly faked: real
efetch XML shape across platform types; `prefetch` 3.1.0's real exit-code/
stderr taxonomy; AIMD behavior under actual NCBI throttling; real
`fasterq-dump` output filenames (feeds the `files` field); real token
validation against the production signer.

---

## Remaining implementation-time unknowns (not blocking, resolve in-phase)

- `modernc.org/sqlite` DSN/pragma specifics — Phase 5, first task.
- Whether monit accepts two `if failed port` clauses on one check — Phase 3,
  verify with `monit -t`.
- Whether `compile_typespec.pl` cleanly omits `--impl`/`--psgi`/`--service`
  — Phase 1, first run.
- `prefetch`'s VDB-config behavior under a headless service account with no
  `~/.ncbi/user-settings.mkfg` — Phase 6/10, needs testing as the real
  service user, not just as an interactive user.

---

## Critical files

- `PLAN-sra-precache-service.md` — the fixed design; every decision here
  traces to a section of it.
- `BV-BRC-Go-SDK/sra/sra.go` — Phase 0 PR A target (`Record`,
  `experimentPackage`, and the `matchAccession` first-match gap).
- `BV-BRC-Go-SDK/p3auth`-to-be (currently `Workspace/go/internal/p3auth/p3auth.go`)
  — Phase 0 PR B target.
- `Workspace/go/cmd/ws-download/main.go` — template for
  `cmd/sra-cache-server/main.go`'s config/flag/logger/shutdown skeleton.
- `typecomp/lib/Bio/KBase/KIDL/p3_server_stub.tt` — authoritative JSONRPC
  1.1 server semantics to reproduce (auth gating, `/ping`/`/auth_ping`,
  client-IP derivation, error shape).
- `Workspace/Makefile` + `Workspace/service/{start_service,stop_service,process.Workspace}.tt`
  — the deploy/monit convention Phase 3 adapts from PSGI to a static Go
  binary (note: `stop_service.tt`'s `download.pid`/`completion.pid` lines
  already show the `TERM`-not-`QUIT` pattern to copy).
- `sra_import/lib/sra_tools.py` — the compatibility contract for Phases 4
  and 9 (`parse_accession_metadata`, the nreads-counting logic, the dump
  invocation shapes, the `files` glob rule).
