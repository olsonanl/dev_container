# PLAN — CEPI-PPI model assets: what to stage at deployment time

Status: **draft for review** · Analysis 2026-09-09 · Module `modules/CEPI-PPI`
(`olsonanl/CEPI-PPI`, HEAD `273d44e`)

Deployment target: the GPU Apptainer container built by
`~/BV-BRC/runtime_build/gpu-builds/cuda-12.2-cudnn-8.9.6/build-gpu-container`
(§6), which is where the CEPI-PPI conda env will live.

## 1. Problem

The PPI app loads its model at job runtime, and part of that load is a **network
fetch from huggingface.co on every job with a cold cache**. We want to know
exactly which model artifacts to pre-stage at deployment so no job pays that
cost, and so a job does not fail when the Hub is unreachable or rate-limits us.

This document answers "which models" empirically — by measuring what the
deployed stack actually requests — and then proposes how to remove the fetch.

## 2. Inventory: what the app loads

All model loading is three calls in `service-scripts/predict_ppi.py:503-524`:

| # | line | call | source | network? |
|---|---|---|---|---|
| 1 | 503 | `AutoTokenizer.from_pretrained(pt_model, …)` | HF Hub id | **yes** |
| 2 | 523 | `EsmConfig.from_pretrained(pt_model)` | HF Hub id | **yes** |
| 3 | 524 | `EsmForTokenClassification.from_pretrained(model_path, config=mconfig)` | local dir | no |

The two operands:

- **`pt_model`** — a Hugging Face Hub repo id. Supplied by
  `app_specs/cepi-ppi.json:97`, whose `enum` (`:99-102`) contains exactly one
  value: **`facebook/esm2_t6_8M_UR50D`**. So this is the only hub id the app can
  request today.
- **`model_path`** — the fine-tuned checkpoint, hardcoded at
  `service-scripts/App-PPI.pl:190` as
  `application_backend_dir . "/CEPI-PPI/models/checkpoint-3798"`.
  `application_backend_dir` is `/vol/bvbrc/production/application-backend`
  (`app_service/lib/Bio/KBase/AppService/AppConfig.pm:21`).

A source-tree sweep (`grep -rE "from_pretrained|snapshot_download|hf_hub_download|load_dataset"`,
excluding the vendored `conda/`) finds no other model or dataset acquisition —
no `load_dataset`, no `snapshot_download`. `datasets` is used only over an
in-memory pandas frame (`Dataset.from_pandas`, `:517`).

### 2.1 The one downloaded artifact — `facebook/esm2_t6_8M_UR50D`

Measured on a cold cache against the deployed stack
(`runtime/cepi_ppi/conda`: transformers 5.8.0, huggingface-hub 1.14.0,
torch 2.11.0, python 3.14.4). The fetch is **4 files, 1,088 bytes**:

| file | bytes |
|---|---|
| `config.json` | 775 |
| `special_tokens_map.json` | 125 |
| `tokenizer_config.json` | 95 |
| `vocab.txt` | 93 |

Resolved revision: **`c731040fcd8d73dceaa04b0a8e6329b345b0f5df`**.

Three further paths are probed and recorded as negative-cache entries under
`.no_exist/` — `added_tokens.json`, `chat_template.jinja`, `tokenizer.json`.
None exist in the repo; `EsmTokenizer` is a slow tokenizer driven by
`vocab.txt`. A pre-staged cache should carry these `.no_exist` markers too, or
each run re-probes them.

**No weights are downloaded.** The 31 MB `model.safetensors` comes from the
local checkpoint via call 3; the Hub copy of ESM2's masked-LM weights is never
requested.

### 2.2 The local artifact — `checkpoint-3798`

`/vol/bvbrc/production/application-backend/CEPI-PPI/models/checkpoint-3798`,
88 MB. Only two of its files are read at inference:

| file | bytes | needed at inference |
|---|---|---|
| `model.safetensors` | 30,964,700 | **yes** |
| `config.json` | 776 | **yes** (see §4) |
| `tokenizer_config.json` | 1,184 | see §4 |
| `special_tokens_map.json` | 125 | see §4 |
| `vocab.txt` | 93 | see §4 |
| `optimizer.pt` | 59,361,338 | no — training residue |
| `rng_state.pth` | 14,244 | no |
| `scheduler.pt` | 1,192 | no |
| `trainer_state.json` | 3,712 | no |
| `training_args.bin` | 5,304 | no |

The sibling `checkpoint-3111` is not referenced by production; the only pointer
to it is `tests/test_config.json:6`, and that names an `/nfs/ml_lab/...` path
that will not exist on a compute node.

## 3. Cost of the cold fetch

Same code path, three cache states:

| cache state | wall clock |
|---|---|
| **cold** (no `HF_HOME`) | **1 m 45 s** |
| warm, online | 7.7 s |
| warm, `HF_HUB_OFFLINE=1` | 6.3 s |

The 6.3 s floor is `import torch` + `import transformers`; it is not
attributable to model loading. So:

- pre-staging the cache saves **~98 s per cold job**;
- additionally setting `HF_HUB_OFFLINE=1` saves ~1.4 s of revalidation
  round-trips, and — more importantly — makes the job independent of
  huggingface.co being reachable.

105 seconds for 1,088 bytes is latency and rate-limiting, not bandwidth. The run
also emits `You are sending unauthenticated requests to the HF Hub. Please set a
HF_TOKEN to enable higher rate limits`, so the cold path is exposed to
anonymous-tier throttling across however many concurrent jobs a node runs.

### Reproduction

```bash
CONDA=/home/olson/P3/dev-ubuntu/runtime/cepi_ppi/conda
export HF_HOME=$(mktemp -d /tmp/hfprobe.XXXXXX)
time $CONDA/bin/python -c "
import transformers
pt='facebook/esm2_t6_8M_UR50D'
transformers.AutoTokenizer.from_pretrained(pt, do_lower_case=False, is_split_into_tokens=True)
transformers.models.esm.configuration_esm.EsmConfig.from_pretrained(pt)"
find $HF_HOME -type f | sed "s|$HF_HOME/||" | sort
```

## 4. Finding: the download is redundant

`checkpoint-3798` **already ships** all four files the Hub fetch retrieves —
`config.json`, `tokenizer_config.json`, `special_tokens_map.json`, `vocab.txt`.
Pointing calls 1 and 2 at `model_path` instead of `pt_model` produces a
bit-identical model.

Verified by loading both ways in one process (offline, deployed conda env):

```
tokenizer vocab equal : True
tokenization equal    : True
config equal          : True   (modulo _name_or_path/architectures/transformers_version)
weights identical     : True
logits identical      : True
```

The two `config.json`s differ on exactly three keys, all provenance:

| key | Hub | checkpoint |
|---|---|---|
| `_name_or_path` | `/tmp/facebook/esm2_t6_8M_UR50D` | `facebook/esm2_t6_8M_UR50D` |
| `architectures` | `["EsmForMaskedLM"]` | `["EsmForTokenClassification"]` |
| `transformers_version` | `4.25.0.dev0` | `4.44.2` |

Every architectural hyperparameter (`hidden_size` 320, `num_hidden_layers` 6,
`num_attention_heads` 20, `vocab_size` 33, `position_embedding_type` rotary, …)
is identical, and `num_labels` resolves to 2 either way. `architectures` is
inert here because the code names the class explicitly at `:524`.

`vocab.txt` and `special_tokens_map.json` are byte-identical. The checkpoint's
`tokenizer_config.json` is a superset (it carries an explicit
`added_tokens_decoder` block and the special-token strings that the Hub copy
leaves to `special_tokens_map.json`); the resulting vocab and tokenization are
equal, as measured above.

## 5. Options

### A — Load tokenizer and config from `model_path` (recommended)

Two lines in `predict_ppi.py`. Removes the network dependency outright; nothing
to stage, nothing to keep in sync, no cache to go stale. `pt_model` remains the
user-visible label that selects a model family.

Sketch, keeping the Hub as a fallback so a future checkpoint that omits the
files still works:

```python
def _local_or_hub(model_path, pt_model, needed):
    """Prefer the checkpoint's own copies — identical to the Hub's (verified
    2026-09-09) and needs no network. Fall back to the Hub id if absent."""
    if all(os.path.exists(os.path.join(model_path, f)) for f in needed):
        return model_path
    return pt_model

tok_src = _local_or_hub(model_path, pt_model, ("vocab.txt", "tokenizer_config.json"))
cfg_src = _local_or_hub(model_path, pt_model, ("config.json",))

tokenizer = transformers.AutoTokenizer.from_pretrained(
    tok_src, do_lower_case=False, is_split_into_tokens=True)
mconfig   = transformers.models.esm.configuration_esm.EsmConfig.from_pretrained(cfg_src)
model     = transformers.EsmForTokenClassification.from_pretrained(model_path, config=mconfig)
```

Cost: a code change to a module we do not own upstream (`olsonanl/CEPI-PPI`,
authored elsewhere) — needs sign-off from the model author, since it changes
which `config.json` governs the run even though the two are provably equivalent
*for this checkpoint*.

### B — Pre-stage the Hub cache at deploy, run offline

Leaves `predict_ppi.py` untouched. Stage into the backend dir alongside the
checkpoint, then point the app at it. (In the container the cache belongs in the
ESM preload area `/local_databases/esm` — §6.4 — and **must not** be exported as
`HF_HOME` unless esmfold's is consolidated with it; see §6.3.)

```bash
CONDA=/kb/runtime/cepi_ppi/conda
CACHE=/vol/bvbrc/production/application-backend/CEPI-PPI/hf-cache
HF_HOME=$CACHE $CONDA/bin/hf download facebook/esm2_t6_8M_UR50D \
    --revision c731040fcd8d73dceaa04b0a8e6329b345b0f5df \
    --include 'config.json' 'tokenizer_config.json' 'special_tokens_map.json' 'vocab.txt'
```

then export `HF_HOME=$CACHE` and `HF_HUB_OFFLINE=1` for the job.

Caveats:
- `hf download` does **not** create the `.no_exist/` markers that a real
  `from_pretrained` run leaves. Under `HF_HUB_OFFLINE=1` a missing marker is
  treated as "file absent" without a network call, so this is harmless — but
  it means the staged tree is not byte-identical to a warmed one. Warming by
  running the two `from_pretrained` calls once (as in §3) produces the exact
  tree and is the safer recipe.
- Pinning `--revision` to the commit hash is deliberate: an unpinned stage
  followed by an upstream repo edit would silently change the config a job runs
  against.
- The cache must be readable from every compute node, which `/vol/...` is.

### C — Do both

A makes the common path hermetic; B keeps the app working if `pt_model` ever
gains a second enum value whose checkpoint does not carry its own config.

### Decision (2026-09-09): **option B**

Pre-stage the cache; leave `predict_ppi.py` alone. This avoids changing a
module authored elsewhere and keeps the Hub id in `pt_model` meaning what it
says, at the cost of a staged artifact to keep in sync. §4 stands as the record
that the fetch is redundant — option A remains available later as a
simplification, not as a prerequisite.

Two consequences that fix the rest of the plan:

- the cache is exported as the tool-scoped **`CEPI_PPI_HF_HOME`**, chai/boltz
  style, **not** as `HF_HOME` (§6.3); esmfold's cache is left where it is and
  the consolidation floated in §6.4 is **not** being done;
- `App-PPI.pl` translates it to `HF_HOME` before invoking `predict_ppi` (§7).

## 6. Deployment target: the GPU Apptainer container

The conda env is to be built by the GPU container mechanism in
`~/BV-BRC/runtime_build/gpu-builds/cuda-12.2-cudnn-8.9.6`, not as a standalone
`runtime/cepi_ppi/conda`. That changes where things land and introduces one hard
conflict (§6.3).

### 6.1 How the mechanism works

`build-gpu-container` concatenates an ordered list of def files with
`merge_singularity_defs.py` into `$BUILD_DIR/build.<date>.<n>.def`, then:

```bash
apptainer build --fakeroot \
    --build-arg packages="$PACKAGES" --build-arg runtime="$RUNTIME" \
    "$SIF_FILE" "$DEF_FILE"
```

Current `DEF_FILES`: `base-build.def`, then `reqts-{alphafold,chai,boltz,diffdock,esmfold,openfold,predict-structure}.def`,
then `../add-runtime.def`, `../add-packages.def`. Adding CEPI-PPI means a new
`reqts-cepi-ppi.def` inserted into that list.

Every tool follows the same shape — one conda env per tool at `/opt/conda-<tool>`,
built in `%post -c /bin/bash`, cleaned with `conda clean --all --force-pkgs-dirs
--yes` + `pip cache purge`, with a `%environment` block exporting its paths.
`reqts-esmfold.def` and `reqts-predict-structure.def` are the two smallest and
are the right templates. So: **`/opt/conda-cepi-ppi`**, created from the module's
own `environment.yml` (python 3.14.4, transformers 5.8.0, torch 2.11.0,
cuda-toolkit 13.0.2).

Note the CUDA skew: the container base is CUDA 12.2 / cuDNN 8.9.6, while
`environment.yml` pins `cuda-toolkit==13.0.2` and torch 2.11. The other tools
pin their own wheels against a specific CUDA (`torch … --index-url
.../whl/cu124` in esmfold), so a per-env toolkit is normal here — but this pair
has not been run on that base and needs a GPU smoke test, not just a build.

### 6.2 The `/local_databases/<tool>` convention

Model caches are **bind-mounted from the host**, not baked into the SIF, and each
tool's def guards its export on the mount being present:

| tool | directory | env var |
|---|---|---|
| chai | `/local_databases/chai` | `CHAI_DOWNLOADS_DIR` |
| boltz | `/local_databases/boltz` | `BOLTZ_CACHE` |
| openfold | `/local_databases/openfold` | `OPENFOLD_DATA_DIR` |
| esmfold | `/local_databases/esmfold` | **`HF_HOME`** |
| diffdock | *(baked into the image at `/opt/esm_models`)* | `BVDOCK_ESM_MODEL` |

```
%environment

if [[ -d /local_databases/esmfold ]] ; then
    export HF_HOME=/local_databases/esmfold
fi
```

`/local_databases/esmfold` is 4.2 GB and is a plain HF hub cache —
`hub/models--facebook--esmfold_v1/{blobs,snapshots,refs,.no_exist}` plus `xet/`.
That is exactly the layout §5-B would stage for CEPI-PPI, at 1 KB instead of
4.2 GB.

### 6.3 Conflict: `HF_HOME` is already claimed, globally

`%environment` is sourced on **every** container exec regardless of which tool
is being run, and `merge_singularity_defs.py` only dedups *unconditional
top-level* exports — exports inside `if`/`for`/`while` blocks are preserved
intact and in order, by design (the nesting-aware branch added 2026-06). So a
second guarded `export HF_HOME=/local_databases/esm` would **not** be
deduped against esmfold's; both blocks would run and the later one wins for
*both* tools. On a host with both directories mounted, one of the two tools gets
the other's cache.

**Resolution (decided): the chai/boltz/openfold pattern.** `reqts-cepi-ppi.def`
exports a tool-scoped variable, never `HF_HOME`:

```
%environment
    export PATH=/opt/conda-cepi-ppi/bin:$PATH

if [[ -d /local_databases/esm/hub ]] ; then
    export CEPI_PPI_HF_HOME=/local_databases/esm
fi
```

`App-PPI.pl` translates it to `HF_HOME` in-process immediately before invoking
`predict_ppi` (§7 — implemented). esmfold's `export
HF_HOME=/local_databases/esmfold` is left exactly as it is, so nothing about
that tool changes and the two caches cannot steal each other.

The guard is on `/local_databases/esm/**hub**`, not on `/local_databases/esm`:
the directory exists today but contains only the broken artifact of §6.4, and
`HF_HOME` pointing at a cache-less root would send every job back to the network
while looking configured. The `hub/` subdirectory appears only once the cache is
actually staged.

Note this leaves `%environment` sourcing the guarded esmfold and CEPI-PPI blocks
in every container exec regardless of tool. That is fine here — they now write
different variable names — but it is the reason a future tool must not reach for
`HF_HOME` either.

### 6.4 `/local_databases/esm` — the ESM preload area

`/local_databases/esm` is the place ESM models are preloaded for this
environment: fast local disk (`/scratch`, 27 T, 32% used on this workstation),
present on every GPU machine. **That is where CEPI-PPI's ESM2 artifacts should
go** if we stage any (§5 option B). Nothing needs to be invented.

Two things to fix or account for first.

**What is in it today is a bad artifact.** The directory holds exactly one file,
`esm2_t33_650M_UR50D` (Apr 14), and it is **36,515 bytes of HTML** — a GitLab
blob-view page (`<title>tensorflow_graphs/ESM/esm2_t33_650M_UR50D · main ·
Moritz Ertelt / ML Graphs · GitLab</title>`). A `wget` that followed a web page
instead of a download link, and it was never noticed because nothing reads it:
no def file references `/local_databases/esm`, and diffdock — the only consumer
of a 650M ESM2 — downloads its own copy into `/opt/esm_models` during `%post`
(`reqts-diffdock.def:127`, `BVDOCK_ESM_MODEL`). Worth repairing on its own
account; the correct source is
`https://dl.fbaipublicfiles.com/fair-esm/models/esm2_t33_650M_UR50D.pt` plus its
`-contact-regression.pt`, which is exactly what diffdock's `%post` fetches — and
once it is right, diffdock could read it from here rather than baking a second
copy into every image.

**Two formats have to coexist in the directory, and can.** The `.pt` files above
are **fair-esm** checkpoints, referenced by absolute path. CEPI-PPI needs the
**HF-transformers** form of a different model — `esm2_t6_8M_UR50D`, 6 layers /
8M params vs 33 / 650M — which is not a file but a hub cache tree
(`hub/models--facebook--esm2_t6_8M_UR50D/{blobs,snapshots,refs,.no_exist}`,
resolved by pointing `HF_HOME` at the root). These do not collide: an `HF_HOME`
root ignores anything outside `hub/`, so

```
/local_databases/esm/
    esm2_t33_650M_UR50D.pt                          # fair-esm, by path
    esm2_t33_650M_UR50D-contact-regression.pt
    hub/models--facebook--esm2_t6_8M_UR50D/…        # HF cache, via HF_HOME
```

is a valid layout serving both. What does *not* work is treating the 650M `.pt`
as a substitute for the 8M HF tree — different serialization, different model.

**Consolidating esmfold into it was considered and rejected.**
`facebook/esmfold_v1` is also an HF-form ESM model, so moving its 4.2 GB cache
under the same `hub/` would make one `HF_HOME=/local_databases/esm` correct for
both tools and remove the §6.3 collision at its root. It was not chosen: it
means editing `reqts-esmfold.def` and moving 4.2 GB on every GPU node to solve a
problem the tool-scoped variable solves for free, and it couples a working tool
to this deployment. Recorded here in case the same collision comes up a third
time — at that point the shared root is probably worth it.

### 6.5 Where `checkpoint-3798` goes: it stays in `application_backend_dir`

`application_backend_dir` is bind-mounted into the job container at the **same
path**, so `App-PPI.pl:190`'s
`application_backend_dir . "/CEPI-PPI/models/checkpoint-3798"` resolves inside
the container exactly as it does outside. Nothing to move, nothing to bake into
the SIF.

The binding is unconditional and already in place — `slurm_batch.tt:175`:

```sh
NFS_bindings="/vol/bvbrc/production/application-backend /vol/blastdb/bvbrc-service \
              /vol/patric3/tmp /vol/structure /local_databases"
for dir in $NFS_bindings ; do
    if [[ -d $dir ]] ; then nfs_bindings="$nfs_bindings,$dir" ; fi
done
```

fed to `apptainer exec -B $WORKDIR:/tmp${data_bind}${nfs_bindings}${mg_bind}`
(`:246`); `p3x-submit-job.pl:300-305` does the same for the non-Slurm path, with
the same `-d` guard. Note that `/local_databases` is bound by the *same
mechanism and the same list* — so both the app-backend tree and the ESM preload
area are available to a PPI job with no new plumbing.

That settles the division cleanly:

| artifact | home | why |
|---|---|---|
| `checkpoint-3798` (fine-tuned, app-specific) | `application_backend_dir/CEPI-PPI/models/` | already there, already bound, versioned with the app's data |
| ESM2 base artifacts, if staged at all (§5 option B) | `/local_databases/esm` | shared upstream model, fast local disk, shared with other ESM consumers |

The one change `App-PPI.pl:190` still wants is unrelated to location: it
hardcodes the path over the spec's `model_path` parameter (§9). Honour the
submitted value, keeping the current expression as the default.

### 6.6 The Perl/AppService side, and two mechanism warts

- **`reqts-bvbrc-service.def`** is the existing template for layering a BV-BRC
  AppService app into this container (two-stage bootstrap from
  `dxkb/dev_container:cuda12-ubuntu22.04`, copies the runtime and deployment
  trees, `make deploy-service`, writes an `/entrypoint.sh` dispatcher, exports
  `KB_TOP`/`KB_DEPLOYMENT`/`PERL5LIB`/`IN_BVBRC_CONTAINER=1`). It is **not** in
  `build-gpu-container`'s `DEF_FILES` — it is applied as a separate layered
  build. `App-PPI.pl` would arrive that way, not via `reqts-cepi-ppi.def`.
- **`all-build.def` is stale and defective** — it was generated in April by a
  pre-fix merger, so its `%environment` has empty `if [[ -d … ]] ; then / fi`
  guards with the exports hoisted out unconditionally, no esmfold/`HF_HOME`
  section at all, and a `BVDOC_ESM_MODEL` typo (`reqts-diffdock.def:127` says
  `BVDOCK_ESM_MODEL`). `BUILD-SOP.md` still documents it as the full-rebuild
  path. Regenerate it from the current def files before relying on it; do not
  hand-add a CEPI-PPI section to it.
- The layered-sandbox route in `BUILD-SOP.md` (`unsquashfs -offset` → `apptainer
  exec --fakeroot --writable` → repack → `/scout/containers/` with
  `folding_{latest,dev,prod}.sif` symlinks) is the faster way to add one env to
  an existing image, and is how esmfold and predict-structure were added. Use it
  to prototype `reqts-cepi-ppi.def`'s `%post` before committing the def.

## 7. Wiring caveat — the Python wrapper has no env-var seam

`tools/wrap_python3.sh` supports `KB_CONDA_ENV` and `PATH_ADDITIONS` only. It
has **no `WRAP_VARIABLES` loop**, unlike `wrap_perl.sh:41`, `wrap_sh.sh:33` and
`wrap_nodejs.sh:31`. So `HF_HOME` / `HF_HUB_OFFLINE` cannot be baked into the
generated `bin/predict_ppi` the way `P3_CLIENT_PRODUCT` is baked into the Perl
wrappers.

Three ways out, in increasing order of blast radius:

1. **Set it in `App-PPI.pl`** before it runs `predict_ppi`. Module-local, no
   shared-tool change.
2. **Set it inside `predict_ppi.py`** before `import transformers`. Ordering is
   load-bearing — `huggingface_hub` reads these at import.
3. **Add a `WRAP_VARIABLES` loop to `tools/wrap_python3.sh`**, mirroring the
   other three wrappers. Correct long-term, but it changes a shared build tool
   used by every Python module in the tree, so it wants its own review.

**Decided: option 1, and implemented.** `App-PPI.pl` now translates
`CEPI_PPI_HF_HOME` (§6.3) into `HF_HOME` immediately before the `predict_ppi`
run:

```perl
if (my $hf_home = $ENV{CEPI_PPI_HF_HOME})
{
    if (-d $hf_home)
    {
        $ENV{HF_HOME} = $hf_home;
        $ENV{HF_HUB_OFFLINE} = 1;
        print STDERR "Using HF cache $hf_home (offline)\n";
    }
    else
    {
        warn "CEPI_PPI_HF_HOME=$hf_home is not a directory; falling back to the Hub\n";
    }
}
else
{
    warn "CEPI_PPI_HF_HOME is not set; model metadata will be fetched from huggingface.co\n";
}
```

Three properties worth keeping if this is edited:

- **`HF_HUB_OFFLINE` is set only alongside a cache that exists.** Setting it
  unconditionally would convert "no cache staged" from a slow job into a failed
  one. Unset-and-absent degrades to the current behaviour (a ~98 s Hub fetch)
  and says so on stderr, which is the right failure mode for a staging error.
- **`IPC::Run::run` inherits `%ENV`**, so assigning to `$ENV{...}` before the
  call is sufficient; no `local`/env-wrapper needed. It is set at the run site
  rather than at file scope so the value is not in effect during preflight.
- **The `-d` check is against the translated path, not the raw variable**, so a
  def-file guard that passed at container build time but a bind mount that
  did not happen at run time is caught and reported rather than silently
  producing an empty cache.

## 8. Rollout

Reflects the §5 decision (option B) and the §6.3 decision (tool-scoped
variable). Step 1 is done.

1. ~~Translate `CEPI_PPI_HF_HOME` → `HF_HOME` + `HF_HUB_OFFLINE` in
   `App-PPI.pl`~~ — **done** (§7); `perl -c` clean.
2. ~~Write the preload script~~ — **done**:
   `gpu-builds/cuda-12.2-cudnn-8.9.6/preload-cepi-ppi-models.sh`. Run once per
   GPU node (the cache is node-local disk, not shared); pass the SIF path to
   warm through the container's own env rather than a host python. Tested
   end-to-end against a temp cache: 20 KB staged, revision asserted, offline
   load verified. **See §8.1 — the pin must not be passed to the fetch.**
3. ~~Write `reqts-cepi-ppi.def`~~ — **done**, in the same directory.
   `/opt/conda-cepi-ppi`, python 3.14 + torch 2.11.0, `%environment` exporting
   `PATH` and the guarded `CEPI_PPI_HF_HOME` and **nothing named `HF_HOME`**.
   Verified to merge cleanly: `merge_singularity_defs.py base-build.def
   reqts-esmfold.def reqts-cepi-ppi.def` keeps both guarded blocks intact with
   esmfold's `HF_HOME` untouched. Still worth prototyping the `%post` in a
   sandbox per §6.6 before the first full build — see §8.2 on the CUDA index.
4. Leave `checkpoint-3798` in `application_backend_dir` (§6.5 — already
   bind-mounted at the same path); make `App-PPI.pl:190` honour the spec's
   `model_path` with that as the default rather than hardcoding it.
5. ~~Add the def to a build and build it~~ — **done 2026-09-09**:
   `build-cepi-test` (base + `reqts-cepi-ppi` + add-runtime + add-packages)
   produced `base-gpu.2026-09-09.003.sif`. The first attempt failed with
   `conda: command not found`; see §8.3. **The GPU smoke test now passes**
   (`coconut`, 2026-09-09, on an idle card):
   ```
   torch       2.11.0+cu126     available   True
   built for   12.6             device      NVIDIA H200 NVL  capability (9, 0)
   free/total  139.3 / 139.8 GiB    512x512 matmul on cuda: OK
   ```
   The matmul is the point, not `is_available()` — it forces `cublasCreate`,
   which is exactly what failed in §8.5, so this exercises the same code path a
   job does rather than merely detecting a device.
6. Validate with the network to huggingface.co blocked — the job must complete,
   and must complete in ~7 s of model-load time rather than ~105 s. Check the
   `Using HF cache … (offline)` line is on the job's stderr; its absence, or
   either warning from §7, means the staging or the bind did not take.
7. Confirm no collision: in the built image run an esmfold job and a PPI job and
   check each sees its own cache (`HF_HOME` should be
   `/local_databases/esmfold` in the first and `/local_databases/esm` in the
   second, set only inside the PPI process).
8. ~~Record the pinned revision hash durably~~ — **done**. It is
   `c731040fcd8d73dceaa04b0a8e6329b345b0f5df`, asserted by `EXPECT` in the
   preload script, written by it to
   `/local_databases/esm/REVISION.esm2_t6_8M_UR50D`, and recorded in §2.1 and
   here. Staging on `coconut` 2026-09-09 resolved exactly that commit.
9. Note the standing sync obligation option B carries: if `pt_model` ever gains
   a second enum value, or the Hub repo is re-pointed, the staged cache must be
   re-staged. §4 remains the escape hatch — the checkpoint already carries
   equivalent files, so switching to option A later is a two-line change.

### 8.1 The pin must be asserted, not requested

Warming the cache with `from_pretrained(…, revision=<sha>)` produces a cache the
app **cannot read offline**. Measured 2026-09-09:

| warmed with | `refs/main` written | unpinned load under `HF_HUB_OFFLINE=1` |
|---|---|---|
| `revision='c731040…'` | **no** | **fails** — `couldn't connect to huggingface.co … couldn't find them in the cached files` |
| no `revision` | yes (`c731040…`) | OK |

`predict_ppi.py` calls `from_pretrained('facebook/esm2_t6_8M_UR50D')` with no
revision, so it resolves `main`; a revision-pinned warm writes
`snapshots/<sha>/` but leaves no `refs/main` for that resolution to land on.
Offline, there is no way to recover, and the failure looks like a network
problem rather than a staging one.

So the script fetches `main` and then **asserts** the resolved commit equals
`c731040fcd8d73dceaa04b0a8e6329b345b0f5df`, failing loudly if upstream has
moved. That pins exactly as tightly for our purposes — a moved repo stops the
deploy — while leaving a cache the app can actually use. It also writes
`REVISION.esm2_t6_8M_UR50D` next to the cache, satisfying step 8.

The same run verifies the four files are present and then does a real
`HF_HUB_OFFLINE=1` load, so a staging error is caught on the node that has the
problem rather than in the first job.

### 8.2 Which CUDA index — settled by the driver on the nodes

`environment.yml` was captured from a machine that took PyPI's default torch
2.11.0, which is the **cu13** stack (`nvidia-cudnn-cu13` 9.19, `nvidia-nccl-cu13`,
`cuda-toolkit==13.0.2`) and needs an **r580+** host driver. The image base is
CUDA 12.2.

`reqts-cepi-ppi.def` takes **cu126** instead — torch ships its own runtime, and
12.x minor-version compatibility means any r525+ driver runs it. torch 2.11.0
cp314 is published for cu126/cu128/cu130 but **not cu124**, so it cannot be
lowered to match the base exactly.

**The nodes settle it, and they are not uniform.** Both measured 2026-09-09:

| node | GPUs | driver | cu126 | cu130 |
|---|---|---|---|---|
| `peach` | 2× Tesla V100-PCIE-32GB | `535.183.06` | yes | **no** — needs r580+ |
| `coconut` | 8× H200 NVL (sm_90) | `580.95.05` | yes | yes |

cu126 is the **only** index that runs on both. The author's exact cu13 stack
would have worked on `coconut` and failed on `peach` — a split that presents as
a flaky node rather than as a build decision, which is the expensive way to
learn this. Check any node added to the pool:

```bash
nvidia-smi --query-gpu=driver_version --format=csv,noheader
```

The `torch_index` variable at the top of `%post` is the single switch if the
pool ever becomes uniformly r580+; there is no reason to throw it while a V100
node remains. The pairing is now proven on hardware — see step 5: torch
`2.11.0+cu126` reports `available True` on an sm_90 H200 and completes a cublas
matmul, so a cu126 build runs unmodified on the newest card in the pool.

### 8.3 `conda` is not on `PATH` during `%post`

The first build of `reqts-cepi-ppi.def` died at the `conda create` line with
`conda: command not found`.

`base-build.def` installs Miniforge to `/opt/miniforge` and runs
`/opt/miniforge/bin/conda init bash`, but the only thing that puts
`/opt/miniforge/bin` on `PATH` is its **`%environment`** block — which Apptainer
does not source during `%post`. Inside `%post`, `conda` exists solely as the
shell function that `. /opt/miniforge/etc/profile.d/conda.sh` defines.

Four defs (`esmfold`, `boltz`, `chai`, `predict-structure`) call `conda create`
*before* sourcing that file and work anyway — but only because
`merge_singularity_defs.py` concatenates every `%post` into one script and
`reqts-diffdock.def` / `reqts-alphafold.def` source it at the top of theirs.
Whoever merges first pays for everyone. `build-cepi-test` merges only
base + cepi-ppi + add-runtime + add-packages, so nothing sourced it and the
latent bug surfaced.

`reqts-cepi-ppi.def` now sources conda.sh before its first `conda` call, like
diffdock and alphafold, with a comment saying why. **The other four remain
order-dependent** and will fail the same way in any merge that does not happen
to include diffdock or alphafold ahead of them — a one-line fix each, not done
here.

Note this is a *different* problem from commit `a4625ec` ("Fix pip/python path
resolution in merged container builds"), which addressed `pip` not being on
`PATH` after `conda activate`. That fix was already satisfied here: the def
creates the env with `pip` and calls `$conda_dir/bin/pip` throughout.

### 8.4 Staging is per node, and the cache directory may not be writable

`/local_databases` is node-local disk, not a share — that is the point of it
(§6.4), and it means **the preload script must run on every GPU node**, not
once. Measured 2026-09-09:

| node | `/local_databases/esm` |
|---|---|
| `coconut` | staged — `hub/`, 48 KB, revision asserted, offline load verified |
| `peach` | only the broken 36,515-byte `esm2_t33_650M_UR50D` HTML file; no `hub/` |

Two consequences worth planning around:

- **A node that has not been staged degrades quietly and correctly.** The
  `%environment` guard is on `hub/`, which does not exist on `peach`, so
  `CEPI_PPI_HF_HOME` is unset there, `App-PPI.pl` emits its "not set" warning,
  and the job fetches from the Hub exactly as it does today. Nothing breaks —
  it just pays the ~98 s again. That is the designed fallback, but it also
  means a missed node is invisible unless someone reads the job's stderr.
- **The directory is `p3`-owned and not group-writable** (`drwxr-xr-x p3 p3` on
  `peach`; `olson` is not in group `p3`). The staging run therefore has to
  happen as `p3` or via whatever mechanism populates the other
  `/local_databases/<tool>` trees — the `coconut` run succeeded, so the two
  nodes' permissions are not uniform either. Worth settling before this is
  handed to whoever rolls it out across the pool.

### 8.5 `CUBLAS_STATUS_ALLOC_FAILED` is a full card, not a broken CUDA stack

The first job to reach real GPU compute died at
`transformers/models/esm/modeling_esm.py:166` (the rotary-embedding matmul),
reached from `predict_ppi.py:352 outputs = model(**batch.to(device))`:

```
RuntimeError: CUDA error: CUBLAS_STATUS_ALLOC_FAILED when calling `cublasCreate(handle)`
```

This reads like a torch/CUDA pairing failure and is not one. Measured on
`coconut` at the time of the failure:

| GPU | total | used | free |
|---|---|---|---|
| **0** | 143771 MiB | 142463 MiB | **694 MiB** |
| 7 | 143771 MiB | 0 MiB | 143157 MiB |

Six unrelated processes held ~130 GB each. `device = "cuda"` with no index means
**card 0**, which had 694 MiB free. `cublasCreate` allocates its workspace before
any model tensor is placed, so the failure lands at handle creation and never
reaches a message with the word "memory" in it. Re-running on an idle card
succeeded, and the step 5 smoke test completes a cublas matmul on the same image
on an idle card — so **nothing here implicates cu126 on the CUDA 12.2 base**.

Recognising it matters more than fixing it: the next person to see this error
will reasonably suspect the CUDA build decision in §8.2 and re-litigate it. The
check is one command:

```bash
nvidia-smi --query-gpu=index,memory.free --format=csv
```

**Under Slurm this is mostly shielded, but not by this code.** `slurm_batch.tt`
requests `[% sbatch_gpus %]` and adds `--nv` only when that is set
(`slurm_batch.tt:238-239`); Slurm then sets `CUDA_VISIBLE_DEVICES`, so the job's
`cuda:0` is an *allocated* card rather than the busiest one on the box. The
exposure is everything outside that path — interactive runs, manual QA, and any
node where GPUs are not allocated exclusively. That is exactly how this was hit.

**Three real defects in the device handling, none of them the OOM itself**
(`predict_ppi.py:343-344`):

1. `device = "cuda"` is unconditional — there is no `torch.cuda.is_available()`
   check. On a CPU-only node, or in a container run without `--nv`, the job dies
   with a CUDA internals traceback instead of a sentence naming the problem.
2. **There is no CPU path at all.** The model is 8M parameters at batch size 8;
   it would run on CPU, slower. Today a busy or absent GPU is a hard failure.
3. **`gpu_flag` is `required: true` in `cepi-ppi.json` and is read nowhere in
   `predict_ppi.py`.** The failing run submitted `gpu_flag => false` and still
   went to CUDA. A required parameter that no code consumes is worse than no
   parameter: it tells the submitter they have made a choice they have not made.

The minimal honest fix is to resolve the device once, honouring `gpu_flag`,
falling back to CPU with a logged reason, and failing with a clear message when
a GPU was explicitly demanded and is unusable — rather than letting `cublasCreate`
report it three libraries down.

## 9. Adjacent issues found while tracing (out of scope, but deployment-relevant)

These are not model-staging problems, but each blocks or degrades a production
deployment of this module:

- **~~`seq_type` crashed every job~~ — fixed 2026-09-09** (both clones, at
  `70f8aa7`). `predict_ppi.py:489` reads `config["params"]["seq_type"]` into a
  local that was then never used, and `:534` re-read it as `config["seq_type"]`
  — a key that does not exist, because `App-PPI.pl:186` nests the whole params
  hash under `params`. Confirmed against the failed run's own `config.json`:
  top-level keys are `input_data_dir, model_path, output_data_dir, params,
  query, target, threshold, work_data_dir` — no `seq_type`. Every job died with
  `KeyError: 'seq_type'` *after* the full 46 s tokenizer map, i.e. after all the
  expensive work.
  **A second bug sat behind it.** The comparison is against the string `"3"`,
  but nothing coerces the value: `AppScript::preprocess_parameters` special-cases
  only `bool` and `enum` (`AppScript.pm:680,711`), so an `int`-typed param
  arrives as whatever the submitter sent. The observed run carried the *string*
  `'2'`; the app spec's own default (`cepi-ppi.json:83`) is the *number* `2`.
  With a number, `3 != "3"` is `True` in Python — so a tripartite request would
  have taken the **bipartite** branch silently and returned wrong results
  instead of crashing. The fix uses the existing local and normalises:
  `if str(seq_type) != "3":`. Worth checking the other `params` reads for the
  same string-vs-number assumption.
- **`preflight` is entirely commented out** (`App-PPI.pl`, the whole body) and
  returns nothing, so the scheduler gets no cpu/memory/runtime estimate. The
  app spec sets `default_memory: 100G` (`app_specs/cepi-ppi.json:6`), which is
  what every job will therefore reserve — for a 31 MB model.
- **`model_path` is a declared app-spec parameter (`:88-95`) that is ignored** —
  `App-PPI.pl:190` hardcodes the value, overwriting whatever was submitted.
  Either wire it up or drop it from the spec.
- **`gpu_flag` is `required: true`** in the spec but is not read anywhere in
  `predict_ppi.py`; device selection is left to torch's default.
- **`tests/test_config.json`** points `model_path` at
  `/nfs/ml_lab/projects/ml_lab/cmann/.../checkpoint-3111/`, which is not
  reachable from a compute node.
- **A shadowed lexical makes two assignments dead**, once for each input.
  `my $out;` at `:95` / `:155` is shadowed by `if (open(my $out, ">", …))` at
  `:98` / `:158`, whose `$out` is scoped to the `if` condition — so
  `$config_vars{query} = $out` (`:109`) and `$config_vars{target} = $out`
  (`:169`) both assign the outer, still-undef variable. Harmless today only
  because `:195-196` unconditionally overwrite both with the staging paths, but
  it reads as a bug and would bite anyone who removes those lines.
- **The module vendors a full conda env** (`modules/CEPI-PPI/conda/`, python
  3.14 + torch 2.11) inside the git working tree. The container build makes it
  `/opt/conda-cepi-ppi` from `environment.yml` (§6.1); the in-module copy should
  not be committed either way.
- **The ESM preload area holds a 36 KB HTML page, not a model** (§6.4).
  `/local_databases/esm/esm2_t33_650M_UR50D` is a `wget` of a GitLab web page.
  Independent of CEPI-PPI — but it means the preload area is currently empty in
  practice, and it would mislead anyone who assumes ESM weights are staged
  there. Repairing it also lets diffdock read the `.pt` from here instead of
  baking a copy into every image.

- **~~NumPy 2 `DeprecationWarning` on every batch~~ — fixed 2026-09-09** (both
  clones). `predict_ppi.py:156` and `:245` both did
  `list(np.array(batch["labels"][i].detach().cpu()))`. Under NumPy 2 that calls
  `Tensor.__array__(dtype=None, copy=False)`, which torch does not accept, so
  each batch emitted a `DeprecationWarning` — noise proportional to dataset
  size, in a job whose real errors are already easy to lose. Replaced with
  `.tolist()`, which drops numpy from the path entirely.
  **It was also producing `np.int64` scalars in the output.** `lab1`/`lab2` are
  `.tolist()`-ed before being appended, but `act1`/`act2` are appended as-is, so
  the `Actual1`/`Actual2` columns of the returned frame carried numpy scalars.
  `.tolist()` gives plain ints. Verified equivalent in the built image: same
  values, same slicing, same `!= -100` filter counts, zero warnings.
  (`import numpy as np` at `:8` is now unused — left in place deliberately as a
  separate, cosmetic change.)

## 10. Summary answer to "which models do we download at deployment time"

**One:** `facebook/esm2_t6_8M_UR50D`, revision
`c731040fcd8d73dceaa04b0a8e6329b345b0f5df`, and only its four metadata files
(`config.json`, `tokenizer_config.json`, `special_tokens_map.json`,
`vocab.txt`) — 1,088 bytes. Not its weights.

**And one we do not download but must ensure is staged:** the fine-tuned
`checkpoint-3798` on
`/vol/bvbrc/production/application-backend/CEPI-PPI/models/`, of which only
`model.safetensors` (31 MB) and `config.json` are read at inference. It needs no
relocation for the container — `application_backend_dir` is bind-mounted at the
same path (§6.5).

**Decided (§5): we pre-stage those four files** rather than remove the fetch.
Their home is `/local_databases/esm/hub` — the ESM preload area, fast local
disk, on every GPU node, and bound into the job container by the same list that
binds the app backend. It holds a broken 36 KB HTML file today and nothing else,
so staging into it starts from empty (§6.4).

The cache is reached through `CEPI_PPI_HF_HOME`, exported by the container def
and translated to `HF_HOME` inside `App-PPI.pl` (§6.3, §7) so that esmfold's
global `HF_HOME` is untouched.

Worth keeping on the record: **the checkpoint already contains everything the
Hub fetch retrieves** (§4), so a two-line change to `predict_ppi.py` would
remove the dependency instead of staging it. That was deferred, not refuted.
