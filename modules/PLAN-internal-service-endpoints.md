# Plan: reach BV-BRC services over internal endpoints instead of hairpinning through Cloudflare

Status: **plan only, nothing implemented.** Companion to `PLAN-workspace-client-retry.md`
(the retry work that absorbs these faults rather than avoiding them). Retry treats the
symptom; this treats the path.

---

## 1. What we actually measured (2026-08-31, from this workstation)

| host | server | addresses | notes |
|---|---|---|---|
| `p3.theseed.org` | `nginx` | `140.221.78.42` (A only) | **direct to origin, no Cloudflare** |
| `www.bv-brc.org` | `cloudflare` | `2606:4700:78::90:0:180-182` (anycast) | CF-fronted; `cf-ray` on every reply |
| `www.patricbrc.org` | `cloudflare` | anycast | CF-fronted |

TLS: `p3.theseed.org` presents a Let's Encrypt cert whose **only** SAN is `p3.theseed.org`.
There is no wildcard and no internal name on it.

So the two service hostnames in play are not equivalent, and which one a job uses is decided
at **build time** (§2). The in-tree default and both local deployment trees
(`dev-ubuntu/deployment{,2}/lib/Bio/P3/Workspace/WorkspaceClient.pm`) say `p3.theseed.org`;
the failing production job's traceback said `www.bv-brc.org:443`. **Production is hairpinning
and this tree is not** — that difference is unexplained and is open question Q1 below.

### Endpoints a single annotation job touches

| dependency | URL source | where it is set | CF-fronted today |
|---|---|---|---|
| Workspace JSONRPC | baked into `WorkspaceClient.pm:32` | `Workspace/Makefile:18 SERVICE_URL` → `--url` | prod: yes / tree: no |
| Shock (bulk bytes) | **returned by the Workspace at runtime** — `create()` reply field `$res->[11]`, and `$meta->shock_url` on read | server-side `[Workspace] shock-url` (`WorkspaceImpl.pm:161`) | follows whatever the server advertises |
| AppService JSONRPC | baked into `AppServiceClient.pm` | `app_service/Makefile:17` | as configured |
| Data API | `P3DataAPI.pm:80` → `https://www.bv-brc.org/api` (overridable by `$FIG_Config::data_api_url` / env) | FIG_Config | **yes** |
| Token public keys | `P3AuthConstants.pm:5` (generated from `Constants.pm.tt`) → `user.patricbrc.org/public_key` etc. | generated constant | yes |
| Login | `P3AuthLogin.pm:8` → `user.patricbrc.org/authenticate` | literal | yes |
| SEED clearinghouse (SOAP) | `[GenomeAnnotation] seed-id-clearinghouse` (`GenomeAnnotationImpl.pm:487`) | deploy.cfg | separate host entirely |

Note the shape of the list: **two of these are already runtime-configurable** (clearinghouse,
Shock-as-advertised), one is semi-configurable (data API), and the JSONRPC clients — the ones
that failed — are the only hard compile-time constants.

---

## 2. The seam, and why there isn't one today

```
Workspace/Makefile:18   SERVICE_URL = https://p3.theseed.org/services/$(SERVICE)
Workspace/Makefile:101      --url $(SERVICE_URL)
        ↓ compile_typespec
WorkspaceClient.pm:32   $url = 'https://p3.theseed.org/services/Workspace';   # a literal
```

Facts established by grep, each of which closes off an obvious workaround:

1. **No runtime override exists.** Searching both workspace clients for `$ENV{...URL}` /
   `...WORKSPACE...` / `...WS_...` finds only `WS_AUTH_TOKEN` (`WorkspaceImpl.pm:2091`).
   Nothing reads an environment variable for the endpoint.
2. **No caller passes a URL.** Every `WorkspaceClientExt->new(...)` / `P3WorkspaceClientExt->new()`
   in `p3_cli`, `p3_core` and the service scripts calls it argument-less.
   `AppScript.pm:297` and `:763` pass `$self->workspace_url`, but `workspace_url` appears only
   in the accessor list at `AppScript.pm:29` and is **never assigned** — so every app job
   uses the compiled-in default.
3. **The deploy.cfg stanza that looks like the answer is vestigial.**
   `deploy.cfg:140` has `[workspace] service-url = http://localhost:7125`, commented
   "compile time configs used by auto-deploy". Nothing in `tools/` reads it —
   `grep -rn "SERVICE_URL\|service.url" tools/` returns nothing. It is inherited KBase
   auto-deploy furniture.
4. **The top-level make forwards almost nothing.** `dev_container/Makefile` lines 49/65/81
   pass only `TARGET`, `DEPLOY_RUNTIME`, `DEPLOY_TARGET` to each module make. A command-line
   `make deploy SERVICE_URL=…` would propagate via `MAKEFLAGS`, but `SERVICE_URL` is composed
   per-module as `…/services/$(SERVICE)` — one global value cannot serve seven modules.
   There is no `SERVICE_URL_BASE` to override.
5. **Deploy regenerates.** `deploy-client: compile-typespec`, so the URL in effect is the one
   the *deploy-time* Makefile produces; a committed `*Client.pm` that disagrees is silently
   overwritten. (And `typecomp` must deploy before `Workspace` in the same pass — see
   `PLAN-workspace-client-retry.md`.)

### Two precedents already in the tree — copy these, don't invent

- **`AppService` already separates internal from public.** `AppServiceImpl.pm:280-281` reads
  both `service-url` and `public-service-url`, and uses the *public* one only when composing
  URLs it hands back to users (`:998-999`, the stdout/stderr links). That is exactly the
  two-URL model this plan needs, already working in production.
- **The Workspace already advertises a configurable Shock endpoint** — `[Workspace] shock-url`
  (`WorkspaceImpl.pm:161`); the local deploy.cfg has it as an RFC1918 address, `10.1.16.5`.
  So relocating bulk transfers is a **server-side config change, not a client change**.

---

## 3. Options

### A. Runtime environment override in the clients — *recommended primary*

Give every generated `--patric` client, and the two hand-maintained ones, a URL resolution
order:

```
explicit ->new($url)  →  $ENV{P3_SERVICE_URL_<SERVICE>}  →  $ENV{P3_SERVICE_URL_BASE}/<Service>  →  compiled-in default
```

- Implemented once in `typecomp/lib/Bio/KBase/KIDL/p3_client_stub.tt` (the same file the
  retry work touches), plus by hand in `p3_cli/lib/P3WorkspaceClient.pm:37-42` (vendored,
  not regenerated) and any other hand-maintained client.
- Name it in house style — `P3_DEBUG_HTTP`, `P3_USER_AGENT`, `P3_CLIENT_PRODUCT`,
  `P3_HTTP_RETRY_DISABLE` are all `P3_*`. `P3_SERVICE_URL_WORKSPACE` is the specific form;
  `P3_SERVICE_URL_BASE` covers "everything at this site" in one variable.
- **Log the resolved URL once per client construction** when `P3ClientUA::debug_enabled()`.
  An endpoint chosen from the environment must never be invisible in a job log — that is the
  single biggest failure mode of this whole idea.

Pros: no rebuild to change; per-node, per-job, per-queue; trivially revertible by unsetting;
testable; visible in the job environment dump. Cons: needs the env var to actually reach the
job (Slurm `--export` / container env — see §5); a typo silently falls back to the default,
so the debug log line is not optional.

### B. Build-time `SERVICE_URL_BASE` — *recommended companion*

Add to `tools/Makefile.common`:

```make
SERVICE_URL_BASE ?= https://p3.theseed.org/services
```

and change the seven module Makefiles to `SERVICE_URL = $(SERVICE_URL_BASE)/$(SERVICE)`.
Then a whole deployment retargets with one variable, and the existing per-module Makefile
lines stay as the override for anything special. This makes the *existing* seam operable
instead of requiring a source edit per site — and it is almost certainly the mechanism
production is already abusing (Q1).

### C. Split-horizon DNS or `/etc/hosts` on compute nodes — *not recommended*

Point `www.bv-brc.org` at the origin address from inside the perimeter. Zero code.

Rejected because:
- **The cert doesn't work.** The origin can present `p3.theseed.org` (single-SAN LE cert) but
  not `www.bv-brc.org` — that cert lives at Cloudflare. Clients would fail hostname
  verification, and the fix (`verify_hostname => 0`) disables the protection that matters
  most on a path carrying bearer tokens.
- **It is invisible.** A job log saying `www.bv-brc.org` while the bytes went somewhere else
  makes every future incident harder, and it defeats the HTTP diagnostics work outright.
- It cannot be varied per job, only per host.

Keep it in the back pocket as an *emergency* mitigation during an edge outage, documented as
such, not as the design.

### D. Local reverse proxy on each compute node — *optional, later*

nginx/haproxy on `127.0.0.1:7125` forwarding to the origin; clients point at localhost via A
or B. Buys connection pooling and a single place to change routing, and makes the client
config trivially uniform. Cost: another daemon to deploy and monitor per node. Worth it only
if A alone shows connection-setup cost is material.

**Recommendation: A + B.** A is the operational knob, B makes the default sane per site.
C is documented and explicitly rejected. D is deferred.

---

## 4. The wrinkles that will bite

1. **Shock is where the bytes are, and its URL comes from the server.** Pointing the Workspace
   *RPC* at an internal endpoint moves the metadata calls and leaves every upload/download on
   whatever host the server advertised. Fix server-side via `[Workspace] shock-url` (§2
   precedent) — but note the advertised value is also handed to browsers/CLI users outside the
   perimeter, so this is the **two-URL problem**, not a single retarget. Options: advertise the
   public URL and have internal clients rewrite the host (ugly but local), or have the
   Workspace choose per-caller. Decide this before touching anything else; it is the largest
   item and the one that carries the actual traffic.
2. **Tokens are signature-verified, so auth survives — but the validator needs the key host.**
   `P3TokenValidator` fetches signer public keys over HTTP and caches them; the signer list is
   in the **generated** `P3AuthConstants.pm` (from `Constants.pm.tt` — never hand-edit). If the
   key host is unreachable internally, validation fails closed after the cache expires. Either
   include the key host in the internal routing or leave that one call on the public path.
3. **TLS inside the perimeter.** An internal name needs its own certificate, or you run
   plaintext. Plaintext carries the user's bearer token in an `Authorization` header — only
   acceptable on a segment you are prepared to call trusted, and it should be an explicit,
   written decision rather than a side effect of `http://` in a config file.
4. **Bypassing the edge means giving up what the edge does.** TLS termination, DDoS/WAF, and
   rate limiting all live at Cloudflare. Internal traffic is our own compute fleet, so the WAF
   value is low — but the fleet is also exactly what can stampede an origin, and today CF is
   the only thing between a 1000-task array job and the Workspace. Combine this work with the
   jittered backoff from `PLAN-workspace-client-retry.md`, not instead of it.
5. **Failure shapes change, and the retry classifier notices.**
   `P3ClientUA::classify_response` gates the 520–527 tier behind `_looks_like_cloudflare`
   (`Server: cloudflare` or a `CF-Ray`). An internal endpoint emits neither, so a stalled
   origin stops arriving as `524` and starts arriving as a plain `read timeout` (→
   `MAYBE_SENT`) or a connect error (→ `NEVER_SENT`). Both are already handled — but the test
   matrix must cover *both* paths, and monitoring that greps for `524` will go quiet without
   the problem going away.
6. **The health check must probe both.** `p3x-workspace-health-check.pl` should be runnable
   against the internal and the public URL and report them as separate metrics. An internal
   probe that is green while users are getting 524s is worse than no probe.
7. **The UA/product-identity work still applies.** The 1010 rule only exists on the CF path, so
   internal calls will never exercise it — keep sending `bvbrc-cli-perl` / `bvbrc-auth-perl`
   anyway so a client behaves identically on either path and origin logs stay attributable.

---

## 5. Rollout

**Phase 0 — answer Q1.** Find where production's `www.bv-brc.org` Workspace URL comes from.
Until that is known, any change here is liable to be silently overwritten at the next deploy.

**Phase 1 — make the seam exist (no behavior change).** Option B in `tools/Makefile.common`
plus the seven module Makefiles; option A in the typecomp template and `P3WorkspaceClient.pm`.
Default resolution is byte-identical to today when no variable is set. Land with a test that
asserts the fallback order.

**Phase 2 — prove the internal path from one compute node.** Set
`P3_SERVICE_URL_WORKSPACE` by hand, run `p3x-workspace-health-check.pl` against it, then one
real job. Measure: latency per RPC, and whether Shock traffic followed (it will not, until
phase 3).

**Phase 3 — Shock.** Decide the two-URL question in wrinkle 1 and implement it server-side.
This is where the bandwidth win actually lands.

**Phase 4 — turn it on by queue.** Set the variable in the Slurm submit environment /
container env for one cluster partition first. Keep the public URL as the default so an
internal outage degrades to today's behavior rather than to a hard failure.

**Phase 5 — the remaining dependencies** (data API, token keys, clearinghouse) one at a time,
each with its own before/after measurement.

---

## 6. Verification

- Unit: URL resolution order, including "unset env ⇒ compiled-in default, byte-identical".
- `P3_DEBUG_HTTP=1` shows the resolved endpoint in the request dump for every client.
- Health check green against internal and public URLs, reported as distinct Ganglia metrics.
- One annotation job end-to-end on the internal path, with `tcpdump`/netstat confirmation that
  no connection to a Cloudflare anycast address was opened (after phase 3; before it, expect
  Shock to still go out).
- Retry tests re-run against a non-CF endpoint to confirm the `_looks_like_cloudflare` gate
  isn't load-bearing for the internal failure shapes (wrinkle 5).

---

## 7. Open questions

- **Q1. Where does production's `https://www.bv-brc.org/services/Workspace` come from?** It is
  in no Makefile in this tree. Most likely a `SERVICE_URL=` override or an edited Makefile on
  the deployment host. Must be found first.
- **Q2. Do compute nodes have a route to the origin at all**, and on which address/VLAN? All
  of this is moot otherwise.
- **Q3. Is `p3.theseed.org` (140.221.78.42) the same origin that `www.bv-brc.org` fronts,** or
  a different deployment? The plan assumes "reachable origin exists"; it does not assume they
  are the same box.
- **Q4. What terminates TLS at the origin, and can it get a cert for an internal name** — or is
  plaintext-inside-the-perimeter the accepted answer (wrinkle 3)?
- **Q5. Is the Cloudflare edge actually the fault domain** for the observed 500s, or is the
  origin stalling regardless (see the commentary in §1 of `PLAN-workspace-client-retry.md`)?
  If the origin is the problem, this work reduces latency and blast radius but will not stop
  the failures.
