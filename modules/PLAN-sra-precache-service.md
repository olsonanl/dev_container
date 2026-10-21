# SRA precache + toolkit service — initial sketch (for review)

Status: **sketch only**, not an implementation plan. Purpose is to fix the
shape of the API and the major components before committing to file-level
design.

## 1. Scope

A new BV-BRC-style JSONRPC service, implemented in Go, that:

1. Precaches `.sra` files from NCBI on request (`prefetch`), tracking
   per-accession status.
2. Serves SRA run metadata for a set of accessions.
3. Serves the cached `.sra` data itself to clients.
4. Ships a client-side CLI that can trigger a precache and run the SRA
   toolkit dump utilities (`fasterq-dump` / `fastq-dump`) against the result,
   passing through toolkit options.

Working name: `sra_cache_service` (module dir), service name `SRACache` in
the spec. Not committed to.

## 2. Cache placement and data transfer

### 2.1 Server-side cache: local SSD, never the NetApp hot path

Confirmed for this design: **local SSD on the service host(s)**, served to
clients over the network by the service itself — the same shape as
`ws-download`'s data plane (`Workspace/go/internal/dlservice`), not an NFS
mount clients read directly.

This site's shared NetApp storage is spinning-disk-backed. That rules it out
as the tier anything does *random*-access I/O against: `.sra`/VDB is a
columnar format, and `prefetch`/`fasterq-dump` do non-sequential cursor
access across the file, which spinning disk handles very poorly (~100-200
IOPS/spindle vs. SSD's tens of thousands), especially through NFS's added
latency under concurrent load. So the cache's own hot storage must be SSD;
the NetApp is at most a candidate **cold/overflow tier** — sequential
writes to it (e.g. evicting a cold accession off SSD, or an initial bulk
copy) are fine, but nothing should run `fasterq-dump`/`prefetch` I/O
directly against a file living there. Not scoped for V1.

This also downgrades an idea raised earlier: SRA Toolkit's "site repository"
mechanism (a shared, read-only repository `prefetch`/`fasterq-dump` consult
before hitting the network) looked like a way to give clients transparent,
data-plane-free access to an NFS-mounted cache. Given the NetApp is spinning
disk, having clients run their random-access dump directly against files
sitting on that mount would likely be worse than the SSD + network-transfer
design below. Keeping it in mind only as a possible **cold-tier** read path,
not the primary one.

### 2.2 Client-side staging: client picks the landing directory, not the service

**Decision: the service and its client tool are agnostic to where the
downloaded `.sra` lands locally — the caller passes a target directory to
the download/dump tool, same as any other `-o`/`--outdir`-style option.**
Neither the JSONRPC API nor the server needs an opinion here; the choice
(local SSD scratch vs. `/dev/shm`) depends on per-job resources the service
has no visibility into (a Slurm allocation's memory vs. scratch disk grant),
so it belongs entirely to the caller/operator, not to us.

Concretely, `p3-sra-dump` picks the staging directory with the standard Unix
temp-file precedence — an explicit `--staging-dir` flag, else `$TMPDIR`, else
`/tmp` — rather than inventing a BV-BRC-specific rule (details in §7). The
staged `.sra` is deleted once the dump completes; nothing is meant to persist
there past a single invocation.

Why this works: transferring the cached `.sra` over the network is a
sequential read (server's SSD cache) → sequential stream (10G core network)
→ sequential write (client's chosen directory), regardless of what that
directory is backed by. The random-access cost only appears once a tool
opens the file to extract reads — and by then it's fully local, so ordinary
`fasterq-dump`/`fastq-dump` usage against a local path works unmodified.
This is also why the design does **not** depend on streaming bytes directly
into `fasterq-dump`'s stdin: VDB is not stream-consumable in the way flat
sequential formats are (this was an open question in the previous draft;
buffering the whole file first sidesteps needing to answer it definitively).

Dumping happens **client-side by default**, not on the service: dumping
server-side would mean transferring the *larger* fastq output instead of the
more compact `.sra` (fastq's plain ASCII bases + quality strings are bigger
than the toolkit's packed encoding), and would concentrate every dump's CPU
cost on the one shared service instead of letting Slurm's existing per-job
CPU/memory allocation absorb it on whatever node the job already landed on.
Server-side dump-and-stream remains available as an **opt-in** mode for
pipe-oriented workflows that want to feed a downstream tool (aligner, etc.)
without landing any copy on the client's disk at all — not the default path.

**Operational caveat to document for client-tool users, not something the
service enforces:** if the caller points the tool at `/dev/shm`, that usage
is tmpfs/`shmem` and is charged against the job's Slurm memory cgroup
(`ConstrainRAMSpace=yes` setups) just like RSS — it is not free scratch
space alongside the job's normal memory request, and sizing a job needs to
account for `.sra` size + the dump tool's own working set. It's also **not**
auto-reclaimed when the process exits (tmpfs content persists until
deleted), so the client tool must clean up its staged file on exit; and
`/dev/shm` may be a single node-wide filesystem shared by every job on that
node (with its own `size=` cap independent of any per-job cgroup limit)
unless the cluster has `job_container/tmpfs` configured for per-job
isolation. None of this needs solving in the service — it's guidance for
whoever documents/operates the client tool.

## 3. Component sketch

Modeled directly on `Workspace`'s split between a JSONRPC control plane
(`Workspace.spec` / `WorkspaceImpl.pm`) and a separate HTTP data plane
(`ws-download`), and reusing what already exists in `BV-BRC-Go-SDK/sra`
(NCBI efetch client: batching, retry, `NCBI_API_KEY` handling) rather than
rewriting it.

```
sra_cache_service/
  SRACache.spec                  # JSONRPC control-plane API (below)
  cmd/
    sra-cache-server/main.go     # runs both listeners in one process
    p3-sra-precache/main.go      # client: submit + poll precache
    p3-sra-dump/main.go          # client: ensure cached, run *-dump
  internal/
    catalog/                     # sqlite: accession -> state/size/timestamps
    fetcher/                     # prefetch invocation; wraps BV-BRC-Go-SDK/sra
    ratelimit/                   # shared token bucket, all NCBI-bound calls
    cache/                       # local SSD layout, quota/eviction
    dataplane/                   # HTTP handlers, modeled on dlservice
  deploy.cfg
  Makefile
```

- **Control plane** (JSONRPC, new port — see §5): `start_precache`,
  `precache_status`, `get_metadata`, `get_sra_data`. Auth follows the
  existing pattern (`P3AuthToken`/`internal/serviceauth`, already present in
  `Workspace/go`).
- **Data plane** (plain HTTP, new port): streams cached `.sra` bytes,
  addressed by a short-lived signed URL minted by `get_sra_data` — the same
  shape as `Workspace.get_download_url` minting a `/download/{key}/{name}`
  URL served by `ws-download`.
- **Fetch worker pool**: bounded concurrency (configurable, see §4), each
  worker runs `prefetch <accession>` into a staging path, verifies the
  result, then atomically publishes it into the cache (temp-then-rename, the
  same pattern `p3_minhash`'s `--fetch-dir` and the homology-db build use to
  avoid a reader ever seeing a partial file).
- **Catalog**: sqlite, one row per accession — `state`, `size_bytes`,
  `queued_time`, `cached_time`, `last_access_time`, `error_message`. Same
  choice `homology_service` made for its BLAST-db catalog (`db.sqlite`), for
  the same reason (small, embedded, no separate service dependency).
- **Cache eviction**: the SSD cache has a configured `max-cache-size`
  (deploy.cfg); when a completed prefetch would push total cached bytes over
  that limit, the cache evicts **least-recently-used** entries (by
  `last_access_time`, bumped on every `get_sra_data` completion) until there
  is room, before publishing the new file — same generational
  temp-then-rename discipline as the fetch worker itself, so an evicting
  reader never races a serving one.

  **The three loose ends here are now decided, kept simple for V1:**
  - **No NetApp cold tier in V1 — eviction just deletes.** NCBI is always
    the ultimate source of truth, so re-fetching a cold accession on demand
    is always correct, just slower; a cold tier is a pure latency
    optimization with no correctness payoff, not worth the complexity
    (publish-to-NetApp path, second read path, another place for a stale
    copy to drift) until eviction churn is actually observed to hurt.
  - **Pinning an in-flight read reuses the signed URL's own `expires`
    (§6) as its lease** — an entry with any unexpired signed URL is not
    eligible for eviction, full stop. This piggybacks on state the API
    already carries instead of adding a separate refcount/heartbeat
    protocol, at the cost of pinning for the URL's whole lifetime even if
    the actual transfer finished in seconds — an acceptable trade for how
    much simpler it is, and self-healing (no "client crashed mid-read and
    never released its pin" case to handle).
  - **An accession whose own size exceeds `max-cache-size` is rejected**
    (`error` state, message says why) rather than served once without
    caching — a second, uncached data path just for this edge case isn't
    worth it for V1; the fix is an operator raising `max-cache-size`, not
    new code.
- **Metadata**: `BV-BRC-Go-SDK/sra.Client` handles the batching/retry/
  `NCBI_API_KEY` plumbing already, but its `Record` type only carries
  accession/title/study fields (`sra/sra.go:41-55`) — it does not parse
  `PLATFORM`, `LIBRARY_LAYOUT`, or the `RUN_SET/RUN` stats block at all
  (`sra/sra.go:284-299`), which is exactly the field set §6/§7.2 identify as
  load-bearing for compatibility. So "reuse the SDK's metadata client
  as-is" (the previous draft's claim) was wrong.

  **Decided: extend `sra.Record` rather than fork a second parser** — one
  parser beats two that can silently drift, and `sra`'s own `--validate-srr`
  feature gets richer output for free. Scope is small and additive, no
  breaking change to `Record`/`Client.Lookup`'s existing shape: add
  `Platform` (`EXPERIMENT/PLATFORM/*[1]` tag name), `LibraryLayout`
  (presence of `LIBRARY_LAYOUT/PAIRED`), `NReads` and `SizeBytes` (from
  `RUN_SET/RUN`'s `Statistics`/`@size` attributes) to `experimentPackage`'s
  XML struct, porting `parse_accession_metadata`'s existing `nreads`
  counting logic (`sra_tools.py:144-153`) rather than re-deriving it. This
  is a small, standalone `BV-BRC-Go-SDK` PR that should land before or
  alongside the new service's implementation, not bundled into it.

## 4. Concurrency / not getting banned by NCBI

Two independent knobs, both configurable at runtime (deploy.cfg + admin
override), because they bound different resources:

- **Metadata queries** (efetch): already rate-limited in
  `BV-BRC-Go-SDK/sra.go` — 3 req/s without `NCBI_API_KEY`, 10 with it. Reuse
  as-is.
- **Prefetch downloads**: bulk data transfer, not efetch, so the same
  per-second limit doesn't directly apply — but concurrent connections from
  one IP can still trigger throttling/blocks. Per-request retry mirrors the
  framework already in `P3ClientUA` (Perl) and `sra.go`'s `get()` (Go)
  rather than inventing a third policy: exponential backoff, honor
  `429`/`503`/`Retry-After` on any NCBI-facing call.

  **Decided: don't pick the concurrency ceiling as a static number —
  discover it adaptively, AIMD-style (the same idea TCP congestion control
  uses for an analogous problem: bound your load on a shared resource whose
  true capacity you can't know in advance).** A global limiter starts at a
  conservative `initial-concurrent-prefetch` (2-4, an unvalidated starting
  guess, not a measured value); on a window of consecutive successes it
  increases by one; on any throttling signal (429/503, `Retry-After`,
  connection resets under load) it multiplicatively backs off (e.g. halves)
  before resuming the climb. `max-concurrent-prefetch` in config becomes a
  hard operator-set ceiling-on-the-ceiling the adaptive controller can't
  exceed, not the operating point itself; the live value should be exposed
  as a metric.

  This also sidesteps a real complication a single fixed number would miss:
  `prefetch` resolves accessions through NCBI's SRA Data Locator, which for
  many public runs serves the actual bytes from an AWS/GCP mirror rather
  than NCBI's own servers — so the true safe concurrency isn't necessarily
  one constant across all accessions in the first place. An adaptive
  controller reacts to whatever throttling it actually observes regardless
  of which backend served a given accession; a pre-measured constant would
  have to assume one answer for both.

  **Not scoped here, and no longer blocking**: an actual empirical run to
  sanity-check the starting guess. The toolkit exists on this host at
  `/vol/patric3/cli/ubuntu-runtime/bin/` (`prefetch`, `fasterq-dump`,
  `vdb-config`, v3.1.0 — not on `PATH` by default) whenever that's wanted,
  but the adaptive mechanism above is what actually establishes the real
  ceiling in production, not a synthetic pre-launch benchmark.

## 5. Ports

No central port registry exists (`p3_deployment` has none); the list below
is everything found by grepping `Makefile`/`deploy.cfg` across modules.

| Port | Service |
|---|---|
| 3002 | p3_seedtk |
| 6014 | p3_compare_regions |
| 7050 | genome_annotation (alt 7136) |
| 7099 | bvbrc_solr_proxy |
| 7105 | kmer service (external, redwood) |
| 7106 | genome_annotation KSER_PORT |
| 7124 | app_service |
| 7125 | Workspace (JSONRPC) |
| 7129 | Workspace download service |
| 7134 | homology_service (alt 7135, commented out) |
| 7138 | p3_minhash |
| 7140 | Workspace completion service |
| 7200 | p3_solr_pipeline |

Proposal: **7141** (control plane, JSONRPC) and **7142** (data plane, HTTP),
the next free pair after Workspace's 7140 — unused as of this grep, not
otherwise reserved anywhere in the tree.

## 6. API sketch

```
module SRACache {
    /* SRR/SRX/SRP/DRR/DRX/DRP/ERR/ERX/ERP */
    typedef string sra_accession;
    typedef string timestamp;

    /* queued      - accepted, not yet started
       in_progress - prefetch running
       cached      - .sra present and verified in local cache
       invalid_id  - fails accession syntax check (fast, no NCBI round trip)
       not_found   - well-formed id, NCBI has no such accession
       error       - prefetch failed; message set; caller may retry */
    typedef string precache_state;

    typedef structure {
        sra_accession accession;
        precache_state state;
        string message;
        int size_bytes;
        timestamp queued_time;
        timestamp cached_time;
    } precache_status;

    typedef structure {
        int priority;
    } precache_options;

    funcdef start_precache(list<sra_accession> ids, precache_options options)
        returns (list<precache_status> status) authentication required;

    funcdef precache_status(list<sra_accession> ids)
        returns (list<precache_status> status) authentication optional;

    /* Reconciled against real consumers, not guessed (see §7.2): 10 call
       sites for `p3-sra` were found across the tree, but only 4 actually
       read fields out of its --metadata-file JSON. The load-bearing set is
       narrow — accession, platform_name, library_layout, n_reads, size —
       so those are the named fields below. Everything else
       sra_tools.parse_accession_metadata also computes today (exp_id,
       study_id, instrument_model, library_strategy/selection, sample_*,
       spots, bases, estimated_size, read_length) has no confirmed reader
       anywhere in this repo, so it's carried in `extra` rather than
       promoted to typed fields nothing needs yet — cheaper to add a field
       later than to carry six unused ones now.

       Deliberately NOT here: `files` (the dumped fastq filenames). That's
       a post-dump artifact of how the toolkit actually split/named its
       output — a metadata *lookup* can't predict it. p3-sra-dump has to
       build its own p3-sra-compatible metadata file by merging this
       response with its own post-dump file listing (§7.2).

       `platform` is passed through as NCBI's raw PLATFORM tag (ILLUMINA,
       PACBIO_SMRT, OXFORD_NANOPORE, ION_TORRENT, ...), not canonicalized —
       ReadSet.pm and fastq_utils.py each already maintain their own,
       slightly different platform-name→local-name map; the service
       shouldn't add a third one that disagrees with both. `library_layout`
       and `n_reads` are both kept, matching ReadSet.pm's real precedence
       (prefers n_reads, falls back to library_layout) rather than
       collapsing them into an invented boolean. */
    typedef structure {
        sra_accession accession;
        string platform;
        string library_layout;
        int n_reads;
        int size_bytes;
        mapping<string,string> extra;
    } sra_metadata;

    funcdef get_metadata(list<sra_accession> ids)
        returns (list<sra_metadata> metadata) authentication optional;

    /* triggers a precache as a side effect if not already cached;
       state in the response reflects that, url is only valid once cached */
    typedef structure {
        sra_accession accession;
        precache_state state;
        string url;
        timestamp expires;
    } sra_data_location;

    funcdef get_sra_data(list<sra_accession> ids)
        returns (list<sra_data_location> locations) authentication optional;
};
```

**Decided: SRX/SRP (experiment/project) expansion happens only in
`get_metadata`, never in `start_precache`/`get_sra_data`.** The alternative
— letting a project accession fan out into N `precache_status`/
`sra_data_location` rows — breaks the 1-input-1-output-row contract every
other part of this API assumes, and forces every caller to handle a
response longer than its request. Instead:

- `get_metadata` accepts any accession type (run, experiment, or study) and
  always returns **run-level** records — this already matches
  `sra_tools.parse_accession_metadata`'s existing behavior (an
  experiment/study id returns one record per constituent run in
  `run_meta`), so it's not new behavior to design, just to preserve.
- `start_precache`/`get_sra_data` **require run-level accessions only**
  (`SRR`/`DRR`/`ERR`) and reject anything else with `state = invalid_id` and
  a `message` explaining why (e.g. "SRX/SRP accessions must be expanded via
  get_metadata first"), rather than a silent 1:1-breaking fan-out.
- This matches the natural client flow anyway: `p3-sra-dump` already has to
  call `get_metadata` first to learn `platform`/`library_layout` (to decide
  `fasterq-dump` vs. `fastq-dump`, split vs. not) before it can dump
  anything, so expansion happens for free on the path every caller already
  takes.

## 7. Client CLI sketch

Two commands, Go, living in the new module's own `cmd/` (not
`BV-BRC-Go-SDK`, though nothing prevents moving them there later — same
relationship `homology_service` and `p3_minhash` have to their own
scripts vs. the SDK):

- **`p3-sra-precache <accession>...`** — calls `start_precache`; `--wait`
  polls `precache_status` to a terminal state and prints a per-id table;
  default is fire-and-forget.
- **`p3-sra-dump <accession>... --format fastq|fasta [--fasterq-dump-opts "..."] [--fastq-dump-opts "..."] [--staging-dir DIR] --outdir DIR`**
  — calls `get_sra_data` (auto-precaches), polls to `cached` (bounded
  timeout), fetches the `.sra` bytes into a staging directory chosen by
  **standard Unix temp-file precedence**: `--staging-dir` if given, else
  `$TMPDIR`, else `/tmp` — not a BV-BRC-specific default (see §2.2). Then
  execs `fasterq-dump`/`fastq-dump` with the passed-through options against
  that local file (PacBio → `fastq-dump`, no split, matching `sra_tools.py`'s
  existing branch), writing output to `--outdir`, and **removes the staged
  `.sra` once the unpack completes** — it's transient scratch, not a second
  cache. Dump options are passed through opaquely, not individually declared
  as flags — mirrors how the service should stay agnostic of toolkit version
  skew.

Both should follow the CLI conventions already established for this repo's
Go tools: shared root (`internal/cliroot`-style `--version`/`--debug-http`),
product-identity UA (`version.SetProduct`), `P3_USER_AGENT` override.

### 7.1 `--staging-dir` help text (closes the `/dev/shm` documentation gap)

The §2.2 caveats need to reach whoever actually runs this tool, not just
this design doc — draft wording for `p3-sra-dump --help`:

```
--staging-dir DIR   Directory to buffer the .sra file in before unpacking
                     it. Deleted automatically once the unpack completes.
                     Default: $TMPDIR, or /tmp if unset.

                     Pointing this at /dev/shm can speed up large dumps by
                     keeping the random-access unpack step in memory instead
                     of on disk, but it comes out of your job's memory
                     allocation, not disk quota -- size your job for
                     ".sra size + normal memory use" if you do. Under Slurm,
                     files here are not freed automatically if the job is
                     killed; they are cleaned up on normal exit only.
```

This is a real behavior spec, not just prose: it commits the tool to (a)
`$TMPDIR`-or-`/tmp` as the default, matching the precedence decided in §2.2,
and (b) best-effort cleanup on normal exit, explicitly *not* promising
cleanup after a kill signal — worth carrying into the eventual
implementation plan as a stated non-goal rather than leaving it ambiguous.

### 7.2 Drop-in compatibility with `sra_import`'s `p3-sra`

The existing standard tooling is `sra_import/scripts/p3-sra.py`
(→ `sra_import/lib/sra_tools.py`), invoked as:

```
p3-sra --bin <fasterq-dump path> --out <fastq dir> --id <accession>
       [--metaonly] [--metadata-file F] [--sra-metadata-file F] [--gzip]
```

Worth preserving as-is, since it's almost certainly load-bearing for
something downstream:

- The exact accepted prefix set (`SRX/SRP/SRR/DRX/DRP/DRR/ERR/ERX/ERP`).
- `--metaonly`, `--metadata-file`, `--sra-metadata-file`, `--gzip` — same
  names, same behavior (parsed-JSON metadata / raw NCBI XML / gzip fastq
  after dump).
- The default `fasterq-dump` invocation shape it already uses —
  `-t $TMPDIR-or-/tmp --outdir OUT --split-files -f RUN_ID` — including the
  PacBio special case (`fastq-dump`, no `--split-files`). Note it already
  does the `$TMPDIR`-or-`/tmp` fallback for `-t`; it just has no CLI override
  today, which `--staging-dir` above adds.
- `--bin` (path to the `fasterq-dump` binary) — cheap to keep as an alias.

Worth flagging as deliberate divergence rather than silently different:

- `p3-sra` takes a single `--id`; this sketch's `p3-sra-dump` takes
  `<accession>...` positionally (supporting a batch is the whole point of a
  shared cache). **Decided: also accept `--id` as an alias for a single
  accession** (equivalent to one positional arg) — cheap to support, and
  avoids a hard break for any caller that's scripted against `p3-sra`'s
  exact flag today.
- `p3-sra` shells out to `prefetch` itself, once, synchronously, for all run
  ids in one call; `p3-sra-dump` instead talks to the service and never runs
  `prefetch` locally at all. Same output contract, different mechanism — but
  anything that scrapes `p3-sra`'s stderr for prefetch progress/errors will
  need to change.
- `p3-sra` never deletes the file `prefetch` leaves in the toolkit's own
  default cache (`~/ncbi/public/sra/`) — this sketch's explicit
  stage-then-delete behavior (this message) is a deliberate improvement, not
  something to match.
- **Reconciled against real callers, not guessed.** Ten call sites for
  `p3-sra` exist across the tree (`sra_import/App-SRA.pl`,
  `app_service/lib/.../ReadSet.pm` ×2, `bvbrc_rnaseq/scripts/run_rnaseq.py`,
  `sars2_assembly` ×3, `p3_fqutils/lib/fastq_utils.py`,
  `bvbrc_variation/.../App-Variation.pl` ×2,
  `p3_assembly/.../analyze-assembly-data3.pl`,
  `p3_binning/.../MetagenomeBinning.pm`,
  `bvbrc_viral_assembly/scripts/run_viral_assembly.py`,
  `p3_minhash/.../MinhashImpl.pm`), but most only pass `--id`/`--out` and
  never touch `--metadata-file` at all. Of the four that do read it,
  none read more than: `accession`, `size`, `library_layout`/`n_reads`
  (paired-vs-single), `platform_name`, and `files` (output filenames,
  `run_rnaseq.py`/`fastq_utils.py` only). `--sra-metadata-file` (raw NCBI
  XML) is write-only everywhere it's passed — nothing parses it back; it's
  a provenance artifact. §6's `sra_metadata` typedef now reflects this.
- Two things found along the way, noted but out of scope here:
  `p3_assembly/service-scripts/analyze-assembly-data3.pl:82-90` scrapes
  `p3-sra --metaonly`'s **stdout** for a `total_bases` regex, but the
  matching `print` in `sra_tools.py` is commented out — that code path
  looks already broken today, not a live compatibility target. And
  `ReadSet.pm`'s and `fastq_utils.py`'s platform-name maps have quietly
  diverged from each other; the new service deliberately doesn't add a
  third opinion (see §6) rather than trying to referee that.

## 8. Open questions to resolve before a real implementation plan

1. ~~Can `fasterq-dump`/`fastq-dump` consume the cached file over a true
   stream?~~ **Sidestepped, not answered**: the design always buffers the
   whole `.sra` to a local path (client-chosen directory, §2.2) before
   invoking the toolkit, so it never needs to. Left here as a reminder that
   the underlying fact (VDB is columnar/randomly-accessed, historically not
   stream-friendly) is still unconfirmed — it just no longer blocks V1.
2. ~~Safe prefetch concurrency ceiling~~ **Decided**: discovered adaptively
   at runtime (AIMD-style ramp/backoff, §4) rather than fixed from a
   pre-launch benchmark. Still open within that: the exact
   window-size/backoff-factor constants, and whether the adaptive state
   persists across service restarts or always re-ramps from the
   conservative starting guess.
3. ~~Eviction policy for the SSD cache once it fills~~ **Decided, fully**:
   a configured `max-cache-size` with LRU eviction by `last_access_time`
   (§3); no NetApp cold tier in V1 (evict = delete, re-fetch from NCBI on
   demand); an in-flight read is pinned by reusing its signed URL's
   `expires` as the lease, not a separate refcount protocol; an
   over-`max-cache-size` accession is rejected outright rather than served
   uncached. No remaining sub-questions.
4. **Multi-node scale-out — deferred to V2, shape sketched, not designed.**
   V1 is deliberately one cache host (matches the single local-SSD-cache
   assumption throughout this doc). If load demands more: the catalog would
   need to move off single-writer sqlite to something shared (the
   `homology_service`/BLAST-db precedent this design leans on elsewhere is
   itself single-host, so there's no in-repo model to copy directly — closer
   precedent would be `app_service`'s MySQL-backed scheduler DB), and
   accession→host placement would need a consistent-hashing scheme so a
   given accession always lands on the same host (avoiding N duplicate
   copies of the same `.sra` across hosts). Not worth designing further
   until V1's actual load pattern is known.
5. **Accession syntax validation — decided.** Prefix check against the same
   9-value set `sra_import/scripts/p3-sra.py` already uses
   (`SRX/SRP/SRR/DRX/DRP/DRR/ERR/ERX/ERP`), then digits-only for the
   remainder with a generous length bound (roughly 6-12 digits) rather than
   an exact count — NCBI has extended accession length over time as the
   namespace grew, so pinning today's exact digit count would risk rejecting
   a future-valid accession as `invalid_id`. Note `p3-sra.py` itself only
   ever checks the prefix (`str.startswith`, no digit/length check at all)
   — this is a new, additive check, not a tightening of something callers
   already relied on being loose.
6. ~~Extend `BV-BRC-Go-SDK/sra.Record` or write a second XML parser?~~
   **Decided**: extend it (§3's Metadata bullet has the field list and the
   scope of the PR).
7. ~~`/dev/shm` guidance needs to live somewhere clients will read it~~
   **Drafted**: `--help` wording is in §7.1, including the explicit
   non-goal (no cleanup guarantee after a kill signal). Still genuinely
   unknown and out of this repo's reach: whether `job_container/tmpfs` is
   configured on this cluster and the actual `size=` cap on compute-node
   `/dev/shm` mounts — both are cluster-admin facts to confirm separately,
   not something either of us can resolve from the module tree.
