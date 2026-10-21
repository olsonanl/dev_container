# Cursor-only pagination and resumable bulk downloads for the Go CLI — plan

Status: **Phases 0 and 1 done 2026-10-14; Phase 2 not started.** Target repo
`BV-BRC/BV-BRC-Go-SDK`. Working prototype of the resume mechanism (shell, not
Go): `modules/p3-cursor-dump.sh`.

Three phases, independently shippable in order:

- **Phase 0 — delete offset pagination.** ✅ **Merged** as
  [PR #14](https://github.com/BV-BRC/BV-BRC-Go-SDK/pull/14) (`59554b3`),
  −1,354/+713 across 34 files. Cursor is the only mode; `--cursor` is a hidden
  deprecated no-op; `TestNoCommandUsesOffsetPagination` guards it. Reduced Solr
  load for every user immediately and unblocked the rest.
- **Phase 1 — resume for the 12 whole-core dump commands.** ✅ **Built**, branch
  `feature/resumable-dumps` (three commits, not yet pushed or merged). See
  "Phase 1 — as built" below.
- **Phase 2 — resume for the 26 key-driven `p3-get-*` commands.** Not started.
  `TestEveryDataCommandSupportsResume`'s `notYetResumable` list is the work
  queue: 18 names, each coming off as its command is converted.

**What Phase 0 changed for Phases 1–2.** The resume hook now exists: the
start-mark support (Phase 0, step 1) is live, so `q.Cursor(mark)` is honored
and `ChunkInfo.CursorMark` reaches every callback.
Phase 1 no longer needs any `api` change — it is `internal/cli/resume.go`, the
append-mode output, the flags, and the 12 command wirings. Phase 2's old
"13 of 26 have no cursor path" problem is also gone: `client.Query` is itself
cursor-backed now, so the distinction that matters for shape B is only
*buffered-per-batch* vs *streamed-per-key*, not whether a cursor exists.

## Context

A user needs to dump a pgfam of ~255M rows. Measured against production
(2026-10-14), the CLI can do it only one way and only barely:

| path | 180 s of `p3-get-family-features --ftype pgfam` on `PGF_01000105` (16.5M rows) |
|---|---|
| default (offset paging, `client.Query`) | **0 rows written**, RSS 190 MB and climbing |
| `--cursor` (`QueryCallbackWithCursor`) | 824,965 rows, no duplicates, RSS **38 MB flat** |

Two separate problems fall out of that. Offset pagination is the wrong
mechanism and should not be an option at all — a single `limit(2,1000000)`
against `genome_feature` measured **96.7 s** (Solr QTime 96,573 ms), and the
cost is borne by the shared Solr tier, not by the client that asked for it.
And even the good path has no durability: at ~4,000 rows/s a 255M-row dump is
**~17 hours** in one process, with a hardcoded 30 s HTTP timeout
(`api/client.go:141`), 3 retries (`api/client.go:26`), and no resume.

### Why offset paging is the server's problem, not the client's

Solr satisfies `start=N&rows=M` by having **every shard** collect and rank
`N+M` documents and the aggregator merge them — work proportional to the
offset, repeated on every page, discarded every time. The 96.7 s measurement
is one page at offset 1,000,000; a 255M-row dump paged this way would walk the
offset to 255M across 10,200 requests. Cursor paging is O(M) per page
regardless of depth.

It is also **more correct**. Without a deterministic total order, Solr's
ordering of equally-ranked documents across shards is not guaranteed stable
between requests (the responses show `shards.preference`, so this collection is
sharded), which means offset paging can repeat or skip documents even when the
index is static. Cursor paging is defined against a total order and cannot.

### What the shell prototype established

`modules/p3-cursor-dump.sh` implements the intended resume mechanism end to end
and was verified against production, so Phases 1–2 are a port of a known-good
design rather than a design exercise:

- 6 pages in one run vs 3 pages + kill + resume + 3 pages produced
  **byte-identical** files (150,000 rows, zero duplicates).
- Garbage appended past the checkpointed offset was **rolled back** on resume
  and the continuation still matched the reference run.
- SIGTERM mid-page → exit 2, resume picked up at the right page.

### Measurements that constrain the design

- **Cursor is universally available.** Verified on 10 cores (`genome`,
  `genome_feature`, `genome_sequence`, `protein_family_ref`, `taxonomy`,
  `feature_sequence`, `sp_gene`, `subsystem_ref`, `protein_feature`,
  `genome_amr`) against **both** production endpoints — `www.bv-brc.org/api`
  *and* `p3.theseed.org/services/data_api`. All 20 returned `X-Cursor-Mark`.
  The "cursor may not be supported by this API endpoint… try
  `alpha.bv-brc.org`" error text pasted into ~27 commands is stale and wrong.
- **Cursor is correct under a user-supplied non-unique sort.** The API appends
  a uniqueKey tiebreaker: walking `eq(genus,Brucella)&sort(+genome_length)` at
  50 rows/page gave 1,909 rows, all distinct, with **zero** set difference
  against a single-shot fetch of the same query. This was the main technical
  objection to cursor-only and it does not hold.
- **Nothing in the CLI needs random access.** There is no `--offset`/`--skip`
  flag anywhere in `internal/cli` or `api`; `--limit` is a row cap, and `Count`
  uses `limit(1)` plus `numFound`. Cursor's inability to jump to page *N*
  costs nothing here.
- **The API caps a page at 25,000 rows.** `limit(25000)`, `limit(50000)` and
  `limit(100000)` all return exactly 25,000. `DefaultChunkSize`
  (`api/client.go:24`) is already optimal; there is no page-size lever.
- **`Content-Range: items 0-25000/16515868`** comes back on every page: the
  per-page row count is `end - start` and the grand total is free, so progress
  and ETA need no extra count query.
- **The request body is percent-decoded** by the API (a mark sent as
  `%2F`…`%3D` returned the identical row), but a literal `+` is *not* turned
  into a space — the echoed Solr param was `product:"Mobile+element+protein"`.
  So the current raw interpolation of the mark (`api/query.go:205`) is safe
  today. Percent-encode anyway: it removes a dependency on a decoder rule we
  do not control, for the cost of one `url.QueryEscape`.

## Phase 0 — make cursor the only pagination mode — DONE (merged `59554b3`)

*Everything below describes what was built. Two things came out differently
from the plan: the `--timeout` flag was deferred to Phase 1 (it is a CLI-surface
change, not a pagination one), and `p3-get-family-features` needed hand
treatment because its non-cursor branch called the buffering `client.Query`
rather than being a duplicate of the cursor branch — the streaming branch was
kept. Live A/B against `main` confirmed byte-identical output for all 274,971
rows compared, and no throughput change.*

### The shape of the change

The win is that this is a **library** change, not a 41-command change. Rewrite
the three offset-paged entry points to page by cursor internally, keeping their
signatures:

| entry point | today | after |
|---|---|---|
| `Client.Query` (`api/client.go:154`) | offset loop, buffers all rows | cursor loop, buffers all rows |
| `Client.QueryCallback` (`:617`) | offset loop, streams | cursor loop, streams |
| `Client.Stream` (`:360`) | offset loop, channel | cursor loop, channel |

All **54 call sites** keep compiling and immediately stop deep-offset paging —
including the 14 `p3-get-*` commands that have no `--cursor` branch at all, and
`api/validate.go:19` (`RequireGenomeIDs`), which is on the submit path of every
genome-bearing `p3-submit-*`. Note this does *not* fix `Query`'s unbounded
buffering; that is Phase 1/2's business and is deliberately out of scope here.

`QueryWithCursor` / `QueryCallbackWithCursor` / `StreamWithCursor` become thin
deprecated aliases. Keep them for one release — the SDK is nominally a public
library, even though `go install …/v2` does not currently work (see the
module-path note in `CLAUDE.md`).

### Steps

1. **`api/client.go`:** extract the cursor loop into one unexported helper and
   express all six public entry points in terms of it. Fold in the start-mark
   support Phase 1 needs: honor `q.CursorMark` when non-empty instead of
   hardcoding `"*"` (`:739`, `:824`, `:898`), making the already-present but
   dead `Query.Cursor()` setter (`api/query.go:140`) live.
2. **`api/query.go:205`:** percent-encode the mark.
3. **`internal/cli/options.go`:** mark `--cursor` deprecated and hidden
   (`flags.MarkDeprecated`/`MarkHidden`) so existing scripts and the submit
   suite keep working, and drop `DataOptions.Cursor` from the struct once no
   command reads it. Do **not** delete the flag outright — `--cursor` appears
   in `README.md:319` and in user scripts.
4. **The 27 commands with a dual branch:** delete the `if dataOpts.Cursor {…}
   else {…}` fork and the duplicated callback body, and delete all ~27 copies
   of the stale `alpha.bv-brc.org` error string. This is pure subtraction —
   roughly 40 lines removed per command.
5. **`README.md`:** replace the `--cursor` row with a note that pagination is
   always cursor-based.

### The one user-visible behavior change

**Row order changes for queries with no explicit `--sort`.** Measured on
`eq(genus,Brucella)` with no sort:

```
offset:  1104320.3  1104321.3  1029825.4  204722.15  204722.21
cursor:  1004954.3  1004954.6  1004955.3  1004956.3  1004957.3
```

Offset mode returns Solr's internal/relevance order; cursor mode returns
uniqueKey order. The new behavior is deterministic and reproducible where the
old one was neither, so this is an improvement — but it is a visible one.
Anything diffing CLI output against a stored expectation will show a
whole-file reordering exactly once. Call it out in the release notes, and
check `test/submit-suite/` for golden comparisons before shipping.

### Verification

- Unit: a hermetic `httptest` server asserting every entry point sends
  `cursor(...)`, never `limit(n,offset)`.
- Live: for each of the ~20 core/endpoint pairs already probed, walk a
  bounded query to exhaustion and assert the row set matches a single-shot
  fetch — the check already run by hand for `genome`+sort.
- A guard test that no `cmd/` file references offset pagination, so the
  pattern cannot creep back.

## Phase 1 — resume for shape A (12 commands)

With Phase 0 done, every command is cursor-paged and the resume hook is
uniform.

### Command taxonomy

**Shape A — one query, no key input (17 commands).** Twelve are the bulk-dump
set: the ten `p3-all-*` plus `p3-find-serology-data` and
`p3-find-surveillance-data`. The other five (`p3-genus-species`,
`p3-get-feature-group`, `p3-get-features-by-sequence`,
`p3-get-features-in-regions`, `p3-submit-genome-annotation`) are bounded
lookups, not dumps. Reference: `cmd/p3-all-genomes/main.go:168`.

**Shape B — keys from stdin, batched (26 commands).** Phase 2. Two sub-shapes,
and **8 commands contain both**, selected at runtime: *batch* (one query per
batch of keys via `query.In(field, keys...)`, 17 commands) and *per-key* (a
nested loop, one query per key, 15 commands). Canonical both-shapes example:
`cmd/p3-get-genome-features/main.go:208` vs `:246`.

### The enabler already in the tree

`QueryCallbackWithCursor` hands the callback a `*api.ChunkInfo` whose
`CursorMark` is read straight from the response header (`api/client.go:290`) —
**the mark for the next page, delivered exactly when the current page's rows
have been handed over.** That is the checkpoint token, obtainable with no
signature change.

### The checkpoint

A sidecar JSON file, default `<output>.state`, overridable with `--state`:

```json
{
  "version": 1,
  "signature": "sha256 of url|core|query|fields|pagesize[|input identity]",
  "bytes": 5636888,
  "rows": 150000,
  "pages": 6,
  "cursor": "AoE/ElBBVFJJQy4x…",
  "position": { "batch": 0, "key": 0 }
}
```

`position` is Phase 2 only. `cursor` is set to the sentinel `"done"` on clean
completion, so a re-run is a no-op rather than a silent re-download.

### The ordering invariant

This is the whole correctness argument, and it is easy to get backwards:

> **rows → `TabWriter.Flush()` → `File.Sync()` → write checkpoint (temp +
> rename).**

`TabWriter` wraps a `bufio.Writer` (`internal/cli/tabular.go:157`) and today
flushes only on a deferred call, so a mark recorded at callback time can name a
page whose rows are still in userspace memory. Checkpointing before the data is
durable loses rows on a crash and — because the mark advances past them —
loses them *silently and permanently*. `TabWriter.Flush()` is already exported
(`:175`); what is missing is that nothing calls it per page and nothing tracks
bytes.

The opposite crash is recoverable and handled on resume: if the output is
**longer** than `bytes`, truncate it back (a page was appended but never
committed); if **shorter**, refuse — that is corruption or the wrong file.

### Steps

1. **`internal/cli/resume.go` (new, ~200 lines):** `Checkpoint` with `Load`,
   `Save` (temp + `os.Rename`) and `Signature`; `OpenResumableOutput`
   (`O_APPEND|O_CREATE`, truncate-to-`bytes`, the two refusals);
   a `Committer` wrapping `*TabWriter` + `*os.File` + `*Checkpoint` whose
   `CommitPage(mark string, rows int) error` is the **only** path that writes a
   checkpoint, enforcing the ordering above and taking `bytes` from
   `File.Seek(0, io.SeekCurrent)`; a progress reporter fed by `ChunkInfo`
   (rows, percent, ETA from `Content-Range`'s total; `\r` to a TTY, one line
   per page otherwise).
2. **`internal/cli/tabular.go`:** add an append-mode sibling to `OpenOutput`
   (`:188`, currently `os.Create`, which unconditionally truncates) rather
   than changing it, so non-resume behavior is untouched.
3. **Flags on the shared seam** (`internal/cli/options.go:421`): `--resume`,
   `--state FILE`, and `--timeout DURATION` wired to
   `Client.HTTPClient.Timeout`. `--resume` **requires `-o FILE`** and is
   rejected for stdout: a pipe cannot be truncated back to an offset and the
   consumer has already seen the rows.
4. **Wire the 12 commands** — about ten lines each: construct the committer,
   call `CommitPage(info.CursorMark, len(records))` at the end of the callback,
   return false on commit error.
5. **Raise the retry budget** in the same PR. Resume makes a failed run
   survivable; a longer backoff makes it rarer. Doing it separately ships a
   feature whose trigger is still needlessly common.

### Tests

- **Hermetic resume test** (`internal/cli/resume_test.go`): an `httptest`
  server serving synthetic cursor pages with `X-Cursor-Mark` and
  `Content-Range`, configurable to fail at page N. Assert run-to-completion and
  run→fail→resume produce **byte-identical** output — the property verified by
  hand against production for the shell prototype.
- **Ordering test:** write a page then fail before `CommitPage`; assert the
  rollback and that no row is lost or duplicated.
- **Guards:** signature mismatch exits non-zero; `--resume` without `-o` is
  rejected; a completed checkpoint makes a re-run a no-op.
- **`TestEveryDataCommandSupportsResume`**, in the style of
  `internal/cliproduct/cliproduct_test.go:33` and
  `internal/cliroot/cliroot_test.go:225` — parse every `cmd/*/main.go`, require
  the seam, with an explicit exception list so a new data command has to come
  here and remove itself. Without it the next command silently ships without
  resume, which is how the `p3-*`-only packaging glob happened.
- **One live run:** a `p3-all-*` dump against `www.bv-brc.org/api`, killed and
  resumed, compared to an uninterrupted run.

### What resume does not promise

Solr's cursorMark guarantees you never re-see a document you have passed, but
it is **not a point-in-time snapshot**. Documents indexed while the dump runs —
or between a failure and a resume the next morning — appear if they sort after
the current position. A 17-hour dump is a union over index states, not a
consistent read. Say so in `--help`.

### Phase 1 — as built

Three commits on `feature/resumable-dumps`: `1949032` (api), `389392f` (the
seam), `bf8a29b` (the 12 wirings + guard + README). Each builds on its own.

What came out differently from the plan above:

- **The seam is one type, `cli.Dump`, not a `Committer` plus a separate
  `OpenResumableOutput`.** Collapsing them means the non-resume path goes
  through the same object — `OpenDump` without `--resume` is exactly the old
  `OpenOutput` + `NewTabWriter`, `CommitPage` is a no-op — so the 12 commands
  have a single code path rather than a fork. Per-command cost came to ~20
  lines, not ten, because `ApplyTo`/`Complete`/`Resumed` are explicit calls
  rather than hidden in the constructor.
- **`internal/cli/tabular.go` was not touched.** The append-mode sibling to
  `OpenOutput` lives in `resume.go`, where the rollback logic that needs it is.
- **`--timeout` went on `DataOptions`, not the resume seam** — it is an HTTP
  concern every data command shares, and nothing about it is resume-specific.
- **One API behaviour the plan did not anticipate:** the walk does not end on
  the last *data* page. The API keeps returning a fresh mark and signals
  exhaustion only with an empty page, so a complete dump commits one extra
  zero-row page. Harmless — but `CommitPage` records `DoneMark` rather than a
  position whenever the mark fails to advance, which closes the window where a
  crash between the final commit and `Finish` would resume onto a mark that
  re-delivers the last page.

**Live verification** (`www.bv-brc.org/api`, `p3-all-genomes --eq
genus,Escherichia`, 121,293 rows / 6 pages): SIGKILL after two committed pages,
then resume → **byte-identical** to the uninterrupted run (md5
`49c8ac68…`), zero duplicate ids. 48 bytes of garbage appended past the
checkpoint → rolled back, continuation still identical. Re-running a completed
dump is a no-op. `--resume` without `-o` and a changed-query signature both
exit 1. The checkpoint's `bytes` matched the file exactly at the kill point
(2,388,228).

## Phase 2 — resume for shape B (26 commands)

### The position problem

Shape A's position is one scalar. Shape B's is three levels — batch index, key
index within the batch, cursor mark within that key's query — and the command
may switch sub-shape at runtime:

- **Per-key:** position is `{batch, key, cursor}`. Resume replays the input to
  batch *b*, skips to key *k*, and starts that key's query at the saved mark.
- **Batch:** the whole batch arrives in one buffered `Query` call, so the
  finest honest granularity is **the batch**. A crash mid-batch re-runs it,
  correct only because rollback discards its partial output first. With the
  default batch size this is a bounded, acceptable redo — it is not row-level
  resume and should not be described as such.

Record the sub-shape in the checkpoint and refuse to resume across a change of
it: the `selective` flag flipping between runs changes what `position` means.

### Input re-read

Resume re-reads the input, so Phase 2 **requires `-i FILE`**: stdin is not
seekable, and the downstream half of a `p3-all-genomes | p3-get-genome-features`
pipeline cannot be resumed at all. Add the input's path/size/mtime to the
signature — a resumed run against an edited input would silently skip or
duplicate keys. `TabReader` has no skip primitive; add `SkipBatches(n, size int)`
next to `ReadBatch` (`internal/cli/tabular.go:72`) rather than open-coding the
replay in 26 commands.

### Steps

1. Extend `Checkpoint` with `position` and the sub-shape tag; extend the
   signature with input identity.
2. `TabReader.SkipBatches`, with tests for the header interaction (`Headers()`
   must be consumed before skipping) and for a short final batch.
3. Convert the 15 per-key commands first — they get true row-level resume.
4. Convert the 17 batch commands to batch-granularity resume.
5. For the 8 both-shapes commands, commit the sub-shape tag and test both
   branches.
6. Hermetic tests mirroring Phase 1's, plus sub-shape-change-refused and
   edited-input-refused.

### Open question to settle in-phase

Whether the batch sub-shape should become per-key (making all of shape B
uniform and row-resumable). Against: `query.In(field, keys...)` over a key
batch is a different query shape from a single-key scan, and per the `p3_core`
RQL notes in `CLAUDE.md` an `in()` list interacts badly with companion
clauses — benchmark the shape the code actually sends, not the operator in
isolation.

## Effort

Phase 0 ≈ half a day, mostly deletion. Phase 1 ≈ 1 day. Phase 2 ≈ 1 day.
Phase 0 stands alone and is worth shipping on its own; Phase 1 is where the
resume benefit is concentrated.

## Risks

- **Silent row loss from a mis-ordered commit** — the one way this can be worse
  than no feature. Mitigated by making `CommitPage` the only writer of a
  checkpoint, and by the ordering test.
- **Unsorted row order changes in Phase 0** — measured above; one-time, visible,
  and an improvement, but it needs release-note treatment and a check of any
  golden-output comparisons.
- **Index drift during long runs** — inherent to cursor paging, documented, not
  fixable here.
- **Scope creep into a 41-command refactor.** The shared-runner refactor that
  would collapse the 41 copies of the client-construction block is a separate,
  larger change; Phase 0 deletes the pagination fork and nothing else.
- **Merge order.** Single-repo, so the `p3_core`/`p3_auth` skew trap does not
  apply — but if split into stacked PRs, see the stacked-PR gotcha in
  `CLAUDE.md` and verify `main` really contains the work before tagging.

## Follow-on, out of scope here

The same argument applies to the Perl side: `P3DataAPI` uses cursor paging by
default, but any remaining offset path in `p3_core` imposes the same cost on
the same Solr tier. Worth auditing separately — the server does not care which
language sent the `start=1000000`.

## Critical files

| file | why |
|---|---|
| `api/client.go:154,360,617` | the three offset entry points Phase 0 rewrites |
| `api/client.go:714,796,877` | the three cursor entry points that become aliases |
| `api/client.go:739,824,898` | the hardcoded `"*"` start marks |
| `api/client.go:290` | where `ChunkInfo.CursorMark` is populated — the enabler |
| `api/client.go:141` | the 30 s timeout |
| `api/query.go:140,205` | the dead `Cursor()` setter; mark interpolation |
| `api/validate.go:19` | library caller of `Query`, on every submit path |
| `internal/cli/tabular.go:72,155,175,188` | `ReadBatch`, `TabWriter`, `Flush`, truncating `OpenOutput` |
| `internal/cli/options.go:421` | `AddIOFlags`; where `--resume`/`--state` land |
| `cmd/p3-all-genomes/main.go:162-196` | the dual branch to delete; shape A reference |
| `cmd/p3-get-genome-features/main.go:185,208,246` | shape B, both sub-shapes |
| `internal/cliproduct/cliproduct_test.go:33` | the enforcement-test pattern to copy |
| `README.md:319` | documents `--cursor` |
| `modules/p3-cursor-dump.sh` | the verified prototype of the resume mechanism |
