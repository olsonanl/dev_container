# Plan: bind a Dropbox folder as a top-level BV-BRC workspace

Status: **plan only, nothing implemented.** Written 2026-09-30.

## Context

Users keep sequencing data in Dropbox and currently have to download it and
re-upload it into the Workspace by hand before they can run anything on it, then
reverse the process to get results back. We want a user's Dropbox folder to
simply *be* a workspace, readable and writable, so `p3-ls`, `p3-cp` and batch
jobs work against it with no new concepts and no new tools.

**The binding granularity is a whole workspace, not a subfolder.** A user's
`Dropbox/BV-BRC` folder maps onto a new top-level workspace,
`/olson@patricbrc.org/Dropbox` — a sibling of their `home` workspace, not a
folder nested inside it. The switch between Dropbox-backed storage and the
existing local/Shock storage happens exactly at the workspace boundary: every
object inside `/olson@patricbrc.org/Dropbox/...` is Dropbox-backed, every object
outside it is not, and nothing mixes the two inside one directory tree.

This is a stronger design than mounting a subtree, and it falls out of the
existing code almost for free: **every object read already resolves its parent
workspace document** (`$object->{wsobj} = $self->_wscache(...)`,
`WorkspaceImpl.pm:672`), so tagging the *workspace* document as Dropbox-backed
means every downstream check — `ls`, `du`, delete, create, copy/move — can
dispatch off `$object->{wsobj}{provider}` with **no per-object marker at all**.
Copy/move only needs a cross-provider check once, at the two workspaces, not per
file. BV-BRC's own sharing/permission model (`set_permissions`,
`global_permission`) still applies uniformly to the whole workspace, exactly as
it does today — only the byte storage backend differs.

Dropbox is the first provider; the interface is written for a second (S3, Box,
Drive) but nothing else is implemented.

Decisions already taken: **App-folder** Dropbox app for the pilot (no Dropbox
production review, no team-namespace handling) with Full Dropbox later;
**per-file** deletes inside a mount propagate to Dropbox (its own 30-day trash is
the safety net); **unlinking the whole workspace does not** touch Dropbox — it
only stops syncing (asymmetric on purpose: one is a targeted user action, the
other is workspace teardown and must never be a surprise data-loss event); jobs
**may** write output into a mount, with throttling handled in the gateway; the
binding step goes through a new Workspace RPC method rather than the new service
writing `workspaces` rows directly, so Workspace's own permission checks and
local-disk invariants stay intact.

---

## 1. Architecture

```
p3-ls / p3-cp / apps          (unchanged)
      │ JSONRPC                      │ HTTP "Shock dialect"
      ▼                              ▼
 Workspace (Perl)            extstore gateway (Go)  ──► Dropbox API
      │                              │
      └──────► MongoDB `objects` ◄───┘  (reconciler upserts shadow rows,
                `workspaces` ◄──────┘   scoped to one workspace_uuid)
```

**A. `p3_extstore` — a new Go JSONRPC service.** Owns everything Dropbox:
per-user OAuth bindings and refresh tokens, the per-workspace mount registry, the
reconciler, and the data gateway. Modelled directly on
`modules/sra_cache_service-integrated/`, whose `internal/jsonrpc/` package was
written to be promoted on exactly this occasion (see its package doc) — this is
its second caller. Copy the layout: `cmd/`, `internal/{config,jsonrpc,rpcapi,
dataplane}`, `service/*.tt`, a `.spec` with typecomp-generated clients.

**B. Workspace-level binding.** Creating `/olson@patricbrc.org/Dropbox` goes
through a small addition to `Workspace.spec` /`WorkspaceImpl.pm`:
`create_external_workspace(user, workspace, provider, provider_config,
permission, metadata)`, implemented as a thin wrapper around the existing
`_create_workspace` (`WorkspaceImpl.pm:1079`) — the same function `_create`
(`:1071-1073`) already calls when a `create()` request's path and name are both
empty. The wrapper folds two extra fields into the `workspaces` insert:
`provider => "dropbox"` and `provider_binding => <binding-uuid>`. Because this
goes through `_create_workspace` itself, the existing owner/adminmode check
(`:1085-1087`) and local `mkpath` (`:1090`, harmless — never used for a
Dropbox-backed workspace's data) apply unchanged. The extstore service is the
*caller* of this RPC, authenticated as the user; it never writes the
`workspaces` collection directly.

**C. The shadow index, scoped to one workspace.** A reconciler walks the bound
Dropbox folder with `files/list_folder` + `/continue`, keeping the cursor, and
upserts rows into the Workspace's `objects` collection — all of them carrying
that one `workspace_uuid`. Because `ls`, `du`, `objects_exist`, recursive listing
and the app framework all read Mongo, materialising rows makes every read path
work without reimplementing any of them. Dropbox is the source of truth for that
workspace; Mongo is a bounded-staleness cache.

*Writing another service's collection is already idiomatic here* —
`p3x-bulk-delete.pl`, `p3x-transfer-ownership.pl`, `p3x-find-files.pl` and the Go
`dlstore` all do it for `objects`. What is new is that this is the first
*continuous* external writer, which is why the upsert-key rule in §3 matters.

**D. The gateway speaks Shock, not a new protocol.** Rows get `shock => 1` and
`shocknode => https://<host>/services/extstore/v1/read/<workspace_uuid>/<file-id>/<rev>`.
Every existing client then works unmodified — the workspace_uuid *is* the mount
identifier, since binding is 1:1 with a workspace.

---

## 2. The Shock wire dialect — 7 endpoints to emulate

This is the whole compatibility surface. Emulating it is what buys "no client
changes". Verified call sites:

| # | Request | Callers |
|---|---|---|
| 1 | `GET <url>?download[&seek=N&length=M]` | `WorkspaceClientExt.pm:337`, `WorkspaceImpl.pm:1925`, `go/internal/workspace/shock.go:37`, `BV-BRC-Go-SDK/workspace/client.go:633`, `WSFileMember.pm:96` |
| 2 | `GET <url>` → `{"data":{"file":{"name":…,"size":…}}}` | `_update_shock_node:830` |
| 3 | `GET <url>/acl/` → `{"data":{"read":[…]}}` | `_make_shock_node_public:799` |
| 4 | `PUT <url>/acl/read?users=X` | `:812`, `:1823`, `:3165`, Go `EnsureShockReadACL` |
| 5 | `PUT <url>/acl/all?users=X` | `_retrieve_object_data:343` |
| 6 | `PUT <url>` multipart, part name `upload` | `WorkspaceClientExt.pm:454` |
| 7 | `POST <url>/node` | `_create_shock_node:787` only — we never call it, skip |

Notes that matter:

- **Endpoint 2 has an emptiness protocol.** `WorkspaceImpl.pm:834` reads an empty
  `file.name` as "upload not finished". Our node JSON must return a real name and
  size, or callers will treat the object as incomplete forever.
- **The ACL endpoints (3–5) are no-ops that must still answer correctly.**
  Usernames are interpolated into the query string **unescaped** and contain `@`.
- **Never answer a read with a 302 to Dropbox.** `_send_ws_file` uses
  `AnyEvent::HTTP::http_request` (`WorkspaceImpl.pm:1957`), which follows
  redirects by default and re-sends the original headers — a redirect to
  `content.dropboxapi.com` would **leak the user's BV-BRC token to Dropbox**.
  The gateway proxies bytes; `get_temporary_link` is not usable here.
- Keep the URL **unmatchable** by `(?i)node/([a-f0-9-]+)$`
  (`go/internal/shockstore/shockstore.go:30`). A non-match falls back cleanly to
  the HTTP source (`dlservice/service.go:648`); a *match* would send the Go
  service down the direct-disk path and hard-500 on `ErrIntegrity`.

---

## 3. Perl changes — the honest list

"Zero Perl changes" does not survive contact with the code. Five small patches
to `Workspace/lib/Bio/P3/Workspace/WorkspaceImpl.pm`. Every check below reads
`$object->{wsobj}{provider}` — already attached to every object by
`_query_database:672` — never a new per-object field.

1. **New: `create_external_workspace`.** Thin wrapper around `_create_workspace`
   (`:1079`) that folds `provider`/`provider_binding` into the `workspaces`
   insert (`:1097-1105`). Needs a `Workspace.spec` addition + `make
   compile-typespec`.
2. **`_query_database:676` — suppress the refresh.** It calls
   `_update_shock_node` whenever `shock==1 && size==0`, and that fires on first
   sight of a uuid regardless of the `$force` argument (`:816-818`), issuing a
   **serial, timeout-less** `LWP` GET per row on the single-threaded Twiggy loop.
   An `ls` of a Dropbox workspace with genuine 0-byte files would stall the whole
   download service — the same failure class as the documented 2026-09-24
   incident. Skip when `$object->{wsobj}{provider}` is set.
3. **`_update_shock_node:831` and `_make_shock_node_public:801` — guard the
   `decode()`.** Both decode `$res->content` with no status check and no `eval`,
   so any gateway hiccup (401, a proxy's HTML 502, a timeout) dies *inside* `ls`
   or `get`. Worth fixing on its own merits.
4. **`_delete_object:977` — propagate, workspace-scoped.** Currently drops the
   Mongo row and `unlink`s a path that does not exist. When
   `$obj->{wsobj}{provider}` is set, call the gateway's `Remove` before dropping
   the row. Without this the Dropbox file survives and the reconciler resurrects
   it, so `p3-rm` appears to work and the file comes back. This also breaks
   **overwrite**, because `create` (`:2439`) runs
   `_delete_validated_object_set` *before* creating — so `p3-cp` over an existing
   mounted file would silently keep the old content. Showstopper; not optional.
   (Deleting the *workspace itself*, `_delete_workspace`, does **not** call this
   — see the unlink-semantics decision above; it only removes the Mongo rows and
   mount registration.)
5. **`_create_object:1112` — mint an upload ticket.** When `$specs->{wsobj}
   {provider}` is set and `createUploadNodes` is requested, return a gateway
   ticket URL instead of calling `_create_shock_node`. Also: folder creation
   must call the provider (`:1149` currently `mkpath`s locally), and
   `_copy_or_move_objects:700` must **materialize** rather than alias when
   source and destination workspaces disagree on `provider` — `:1153` copies
   `shocknode` verbatim today, which would leave a second row pointing at a
   Dropbox object outside the reconciler's ownership.

Out-of-band breakage to fix or guard: `p3x-bulk-delete.pl:99` does
`$id or die "No id found in '$shocknode'"` and will die on any tree containing a
Dropbox-backed workspace.

**The upsert key is `(workspace_uuid, path, name)`, never `uuid`.**
`_query_database:678-690` deletes duplicate rows *during a read* keyed on that
triple; a reconciler that upserts on uuid will have its rows randomly deleted by
ordinary `ls` traffic. Preserve `uuid`, `creation_date` and user `metadata` across
upserts or `update_metadata` gets wiped on the next poll.

---

## 4. Data model

Two new collections, in the Workspace database (the reconciler already needs a
connection there):

- `extstore_bindings` — `{user, provider, account_id, refresh_token_enc, scopes,
  created, last_refresh}`. One per linked Dropbox account, independent of any
  workspace — a user could bind more than one Dropbox-backed workspace to
  folders under the same account. Refresh tokens encrypted at rest
  (AES-256-GCM) with a key from a root-only file; follow the `bvbrc_solr_proxy`
  credentials-file precedent for provisioning, since nothing better exists in
  this tree.
- `extstore_mounts` — `{workspace_uuid, binding, remote_root, cursor, state,
  last_sync, policy:{allow_delete,…}}`. **1:1 with a Dropbox-backed workspace** —
  `workspace_uuid` is the primary key, not a generated mount id, since binding
  granularity is the whole workspace.

The lightweight `provider`/`provider_binding` fields live directly on the
`workspaces` document (written by `create_external_workspace`) so the hot path
(`_wscache` → `$object->{wsobj}`) needs no join; `extstore_mounts` holds the
sync-state fields that would otherwise churn the `workspaces` document on every
poll.

Per-user third-party credentials are **entirely greenfield** — there is no
existing OAuth flow, credential store, or encryption-at-rest convention anywhere
in the tree. Budget for it as real work, not glue.

**Binding flow (PKCE, no client secret on the CLI):**
1. `p3-link-dropbox` (once per account) — calls `begin_binding` (authenticated)
   → gets `{authorize_url, state}` → user authorizes in a browser with
   `token_access_type=offline` → Dropbox redirects to the service's
   `/oauth/callback`, which exchanges the code and stores the refresh token
   against the BV-BRC user identified by `state` → CLI polls `binding_status`.
   Access tokens are ~4 h; refresh tokens do not expire unless asked to.
2. `p3-create-dropbox-workspace <name> [--dropbox-folder <path>]` (once per
   workspace) — calls the extstore service, which calls
   `Workspace.create_external_workspace` as the user, then registers the
   `extstore_mounts` row and starts the reconciler.

---

## 5. Provider interface

Dropbox behind an interface, in `internal/provider`:

```go
type Provider interface {
    List(ctx, mount, cursor string) (entries []Entry, next string, more bool, err error)
    Open(ctx, mount, ref string, offset, length int64) (io.ReadCloser, error)
    Write(ctx, mount, relPath string, r io.Reader, size int64) (Entry, error)
    Mkdir(ctx, mount, relPath string) (Entry, error)
    Remove(ctx, mount, ref string) error
    Move(ctx, mount, from, to string) (Entry, error)
    Stat(ctx, mount, ref string) (Entry, error)
}
```

`mount` here is a `workspace_uuid`. `Entry` carries the stable id, `path_lower`,
size, `rev`, `content_hash`, `server_modified`, `is_folder`, `is_downloadable`.
This mirrors the `Store` sketch already in
`Workspace/docs/plan-workspace-go-port.md:256-314`, widened from blob-only to
namespace operations because a mount needs the hierarchy, not just the bytes.

Dropbox specifics: uploads ≤150 MiB single-shot, above that `upload_session/*` in
4 MiB multiples (max ~2 TiB); `files/download` honours HTTP Range, which is what
makes `?download&seek=&length=` work; `content_hash` is a 4 MiB-block SHA-256
tree, used for change detection and integrity.

---

## 6. Consistency and safety

The Workspace assumes a recorded nonzero size means the bytes are complete and
immutable (`Workspace/CLAUDE.md`). Dropbox guarantees neither, and `size` is
load-bearing on the wire — `_send_ws_file:1882,1895,1925` derives `Content-Length`
and `Content-Range` from it, so a stale size yields a truncated or hung download
rather than an error.

**Policy: pin the `rev` in the URL and fail loudly on mismatch.** The gateway
re-stats on open; if the `rev` in the URL no longer matches, it fails the read
with a 409-class error. A failed read is recoverable; a silently truncated FASTQ
feeding an annotation job is not. The reconciler repairs the row on the next poll
and the retry succeeds.

Rate limits are unpublished. The gateway must honour `Retry-After` on 429, treat
`too_many_write_operations` (namespace lock contention, `Retry-After: 0`) as an
immediate retry, batch metadata operations up to 1,000 entries, and serialize
writes per namespace.

Change detection: **poll the cursor, plus `list_folder/longpoll`.** Webhooks carry
account ids only — no paths — so they are a wake-up at best and still require the
cursor walk. Not worth a public callback endpoint in v1.

---

## 7. Name mapping

| Hazard | Policy |
|---|---|
| `:` legal in Dropbox, rejected by `_validate_object_name:377` | **Skip the file, warn once per workspace.** Do not mangle — a mangled name cannot round-trip a write. |
| Cloud docs (`is_downloadable=false`) | Skip in v1. `files/export` later if asked for. |
| Shared / team namespaces | **Refuse to mount.** App-folder scope makes this mostly moot for the pilot. |
| Dropbox case-insensitive, Workspace case-sensitive | Key on the stable `id`, not the path — a case-only rename otherwise reads as delete+create. Workspace is the stricter side, so no new collisions. |
| 260-char path limit | Constrains *writes*; reject early with a clear message rather than failing mid-upload. |
| `type` vocabulary is closed (`typeslist.txt`) | Map by extension, default `unspecified`. Pick a type with no `ws-autometa-*` script, or a read forks a metadata job (`_compute_autometadata:2130`). |

---

## 8. Phases

**Phase 0 — `p3-dropbox-import` (days, zero server changes).** A CLI that walks a
Dropbox folder and `save_file_to_file`s it into an ordinary workspace path. Works
with every existing tool today, and tells us whether users actually want a live
binding or just a good one-shot import. *Do this before building the service.*

**Phase 1 — read-only binding.** Service skeleton (promote
`sra_cache_service-integrated/internal/jsonrpc`), OAuth binding + credential
store, `create_external_workspace` RPC, reconciler, read gateway (dialect
endpoints 1–5). Perl patches 1–3 above. Milestone: `p3-ls` and `p3-cp` ws→local
work against a real `/user@host/Dropbox` workspace, and a job can read a file
from it.

**Phase 2 — delete and overwrite correctness.** Perl patch 4, provider `Remove`.
Without this Phase 1 lies to users about deletes.

**Phase 3 — writes.** Perl patch 5, upload tickets, `upload_session` chunking,
folder creation, materialize-on-cross-provider-copy. Milestone: `p3-cp`
local→Dropbox-workspace and a job writing its result folder there.

**Phase 4 — operational hardening.** longpoll, 429 backoff under load, a
read-through byte cache if job throughput demands it, `p3x-bulk-delete` guard.

**Cut from v1:** shared folders, cloud docs, webhooks, mixed-provider objects
within one workspace, archive (`get_archive_url`) support, FUSE integration,
Full Dropbox scope, multiple mounts per Dropbox-backed workspace.

---

## 9. Verification

- **Dialect conformance:** a Go test suite that replays the seven request shapes
  captured from the real clients against the gateway, plus a diff of a real Shock
  node JSON against ours.
- **No-redirect assertion:** an explicit test that the read endpoint never
  answers 3xx, guarding the token-leak path in §2.
- **Reconciler safety:** a test that hammers `ls` (which triggers the
  delete-on-read dedupe at `_query_database:678`) concurrently with reconciler
  upserts, asserting no row loss — this is the specific race the shadow index
  introduces.
- **End-to-end, against real Dropbox:** link an account, create the workspace,
  then `p3-ls`, `p3-cp` both directions, `p3-rm` a file (confirm it disappears
  from the real Dropbox client), overwrite an existing file and confirm the
  *new* content reads back, delete the whole workspace and confirm Dropbox is
  untouched, and submit one real annotation job reading input from and writing
  output to the workspace.
- **Perl patches:** `perl -c` needs the deployment runtime
  (`source /home/olson/P3/dev-ubuntu/user-env.sh`); `WorkspaceImpl.pm` cannot be
  compiled standalone.
- **Load:** a `p3-cp -r` of a few hundred files to characterise the undocumented
  Dropbox rate limits before letting jobs write to Dropbox-backed workspaces.

## 10. Open risks

1. **Per-user OAuth is greenfield** — credential encryption, key provisioning,
   revocation, and the callback endpoint have no precedent in this tree.
2. **Full Dropbox scope needs Dropbox production approval** past 50 linked users.
   App-folder sidesteps it for the pilot but limits us to data users copy into
   `/Apps/BV-BRC`. **Low severity for this rollout:** initial deployment targets
   a small number of internal users, well under the cap.
3. **Unconfirmed: whether an app's access type (App-folder vs Full Dropbox) can
   be changed in-place, or requires registering a new app** (new app key, every
   already-linked user re-authorizing). Could not confirm from documentation in
   this session — web search is unavailable in this environment and the
   specific App Console behavior isn't covered by the pages fetched directly.
   **Low severity for the same reason as #2**: with only a handful of internal
   pilot users, a forced re-link if it comes to that is a minor inconvenience,
   not a migration project. Worth a two-minute check in the Dropbox App Console
   before Full Dropbox work starts, just not a blocker for planning.
4. **Job throughput through a proxy** is unmeasured against unpublished limits.
5. The two divergent copies of `WorkspaceClientExt` (`Workspace/lib/...` vs the
   hardened one embedded in `p3_cli/lib/P3WorkspaceClient.pm`) should converge
   before we depend on retry behaviour.
6. **`Workspace.spec` change is a real coordination point** — `create_external_workspace`
   needs a `make compile-typespec` run, which regenerates the Perl/Python/JS
   clients tracked (or not) per the module's existing convention; sequence this
   before the extstore service depends on the new method.

---

## 11. A second provider: Box.com — personal, and multi-institution (research only, not scheduled)

Prompted first by ANL's `anl.box.com` — an enterprise Box instance federated via
SSO to Argonne's own identity provider — then widened to the general case:
users from **any number of different institutions**, each potentially running
their own separate Box enterprise with its own admins, plus users with plain
personal Box accounts. Researched 2026-09-30 via Box's developer docs
(`developer.box.com`, `box.com/pricing`); not built, not decided on. Fits the
existing `Provider` interface (§5) unchanged in shape —
`List`/`Open`/`Write`/`Mkdir`/`Remove`/`Move`/`Stat` all map onto Box
operations — but several things differ enough from Dropbox to be worth
recording before they're forgotten.

**Auth — resolved recommendation: plain per-user OAuth2, not Service Account +
`As-User`, specifically because of the multi-institution goal.**

| | Per-user OAuth2 (mirrors the Dropbox design) — **recommended** | Service Account + `As-User` (JWT or CCG) |
|---|---|---|
| User experience | Each user does one OAuth authorize, exactly like `p3-link-dropbox` | **No per-user auth step at all** — the service acts as any enterprise user via an `As-User` header |
| Trust delegated to the institution | Standard third-party app | One credential that can impersonate **any** managed user, gated by an admin-granted toggle |
| Token lifecycle | Access token 1 h; refresh token **60 days, rotating on every use** — unlike Dropbox's non-expiring refresh token, an unused binding silently dies, so `extstore_bindings` needs a periodic background touch, not just a lazy refresh-on-use | Single service credential, no per-user rows in `extstore_bindings` at all for this provider |
| SSO impact | None — confirmed Box transparently detects an SSO-federated enterprise (e.g. Argonne's IdP) and routes the browser accordingly; the app only ever talks to Box's standard `/authorize` + callback | N/A — JWT/CCG never does an interactive login |
| **Admin-approval requirement** | **Conditional per institution** — depends on that enterprise's own "block unpublished third-party apps" setting; some institutions need zero admin action | **Unconditional, every institution, no exceptions** — Box always requires explicit admin authorization for a Service Account, regardless of that enterprise's other settings |
| **Personal (non-enterprise) accounts** | **No gate at all**, by strong inference — the entire approval mechanism is an Enterprise Admin Console feature (Platform Apps Manager, per-enterprise settings) that simply doesn't exist for Box's Individual/Personal Pro tiers. Not an explicit statement in Box's docs, but there is no admin-console surface for a personal account to apply it to. | N/A — Service Accounts are an enterprise concept; not applicable to personal accounts |

**Why this settles it:** the approval question was researched specifically
because the goal is users from *any* institution, or with a personal account,
linking their own Box storage — not one institution's users. **Enterprise
approval is per-institution with no global bypass found**: each enterprise's
admin authorizes an app *by Client ID* in *their own* Admin Console (with even
a per-enterprise cap — up to 10,000 apps, raisable only via a support request
to that specific enterprise); nothing in Box's docs describes a marketplace
listing or "verified app" certification that covers more than one enterprise at
once (not confirmed absent either — just not found). Under Service Account/JWT,
*every* institution is a separate, unconditional admin negotiation with no
exceptions. Under plain OAuth2, that same negotiation is only sometimes
necessary — and personal accounts need it not at all. OAuth2 is therefore the
model to standardize on for this feature; Service Account + `As-User` is only
worth reconsidering if a specific institution (e.g. ANL) actively prefers
granting that broader trust over asking each of their users to authorize
individually — a preference to surface with their admins, not to assume.

**Two structural deltas from Dropbox, both favorable, one adds mechanism:**

- **Box is ID-keyed, not path-keyed** — every folder/file has a stable numeric
  id; a rename or move is a metadata patch on that same id, with
  `path_collection` just recomputed. This sidesteps the entire
  case-insensitive-path class of hazard catalogued for Dropbox (§7) for free —
  there is no path-casing layer to get wrong.
- **No single call does both the initial walk and the incremental sync.**
  Dropbox's `list_folder(recursive=true)` + `/continue` serves both jobs with
  one cursor. Box has **no recursive listing endpoint** — the initial hierarchy
  walk is a genuinely separate recursive `GET /folders/:id/items` per subfolder
  (offset-paginated by default, max 1000/page, or `usemarker=true` for large
  folders), and only the *incremental* side gets a cursor: the Events API
  (`GET /events`, `stream_position`), whose per-event payload names the actual
  `item_id`/`item_name`/`parent` — real per-item identification, unlike
  Dropbox's account-wide, path-free webhook. A Box `Provider` implementation is
  two mechanisms stitched together where Dropbox's reconciler is one; more
  reconciler code, not more risk.
- **Webhooks can be scoped per-folder** (v2; v1 was account-wide only), with the
  full changed-object payload attached — a real path-carrying wake-up signal,
  which Dropbox cannot offer at all.

**Write-path numbers, both confirmed:** single-shot upload cap is **50 MB**
(vs. Dropbox's 150 MiB); the chunked Upload Session API kicks in at **20 MB**,
not Dropbox's ~150 MiB threshold — meaningful for FASTQ-sized files, not a
blocker. Sessions live 7 days; parts can upload in parallel. Integrity uses a
`sha1` field on the File object (vs. Dropbox's 4 MB-block hash tree).

**Rate limits are actually published**, unlike Dropbox's undocumented numbers:
1000 requests/min/user general, 240 upload requests/min/user, 429 responses
carry a `retry-after` header. This makes load-testing something plannable
in advance rather than something to discover in production.

**Left unconfirmed** (dead links or docs not reached in the research pass):
exact Events-API long-poll mechanics (the capability exists — Box's own SDKs
implement it — but the URL documenting timeout/setup 404'd), webhook HMAC
signature header names, `If-Match`/etag conflict handling on the simple (non-
chunked) upload endpoint, `sha1` population timing relative to upload
completion, default trash retention period for a Business/Enterprise plan, and
how external-collaboration items or enterprise retention/legal-hold policies
affect what a normal API app can see.

**Status:** not scheduled. Whether it's worth building a second provider at all
should wait on what Phase 0's `p3-dropbox-import` tells us about real demand for
live cloud-storage binding. If it does move forward, default to plain OAuth2
per §11's recommendation; only revisit Service Account + `As-User` if a specific
institution's admins ask for it explicitly, since that model trades a one-time
per-institution admin negotiation for a much larger standing trust grant.
