# CEPI-PPI: `predict_ppi.py` throughput rework and command-line interface

Status: proposed, nothing implemented.
Companion to `PLAN-cepi-ppi-model-deployment.md`, which covers model staging,
the container build and the CUDA index. This plan covers only the behaviour of
`service-scripts/predict_ppi.py` once a job is running.

Two clones must stay byte-identical, as they have through the seq_type and
NumPy 2 fixes:

- `/home/olson/P3/dev-ubuntu/modules/CEPI-PPI/service-scripts/predict_ppi.py`
- `/home/olson/P3/dev-apptainer/dev_container/modules/CEPI-PPI/service-scripts/predict_ppi.py`

Both are on `main` at blob `76a50a8`.

---

## 1. Summary

The program is **not GPU-bound and cannot be made faster by using the GPU
harder**. Measured on an idle H200 (`coconut` GPU 7, 2026-09-09) against the
real `checkpoint-3798` with 8 pairs of 250+250 aa (503 tokens):

| stage | per batch of 8 | per pair | share |
|---|---:|---:|---:|
| GPU forward | 5.7 ms | 0.71 ms | 2% |
| `process_output` | 243 ms | 30 ms | 98% |

End-to-end throughput is about **33 pairs/s** while the forward pass alone
sustains **1,410 pairs/s**. The GPU duty cycle is roughly 2%.

Substantially all of the 243 ms is one loop in `process_output` that reads the
prediction tensor off the device one scalar at a time. Fixing that is a ~118×
change to the dominant stage and moves the program to GPU-bound, at which point
batching and overlap become worth doing — in that order, not before.

The same rework is the natural moment to give the script a real command-line
interface. It currently accepts exactly one positional argument
(`main(sys.argv[1])`, line 580) and has no `--help`, so it cannot be run or
tuned outside a full app invocation.

### Expected result

| | today | after §3 A–E |
|---|---:|---:|
| throughput | ~33 pairs/s | ~1,200–1,700 pairs/s (GPU-bound) |
| GPU memory | grows 3.5 GiB per 100k pairs | flat |
| a 10,000-pair job | ~5 min inference + ~1 min join | ~10 s |

Throughput figures are for 250+250 aa pairs. Longer pairs cost proportionally
more GPU time but the ratio between the stages is not sensitive to length.

---

## 2. Measurements

All from `coconut`, GPU 7 idle, `CEPI-PPI/conda` (torch 2.11.0+cu130,
transformers 5.8.0, pandas 3.0.3), real checkpoint, `attn_implementation=sdpa`.

### 2.1 Batch scaling — the GPU is already near its ceiling

```
B=  8    5.67 ms   0.709 ms/pair   1410 pairs/s
B= 16    9.81 ms   0.613 ms/pair   1631 pairs/s
B= 32   18.59 ms   0.581 ms/pair   1722 pairs/s
B= 64   34.42 ms   0.538 ms/pair   1860 pairs/s
B=128   66.43 ms   0.519 ms/pair   1927 pairs/s
B=256  128.35 ms   0.501 ms/pair   1995 pairs/s
```

A 32× batch increase buys **1.41×**. The model is 7.4M parameters, 6 layers,
hidden 320, 20 heads — the kernels are small and launch- and bandwidth-bound,
not FLOP-bound. This is the quantitative reason multiple CUDA streams, multiple
worker processes per GPU, or MPS are not worth pursuing: they subdivide a
resource that is already 98% idle and only 1.4× from saturated.

### 2.2 Where `process_output` spends its time (B=8)

```
sigmoid/round (on gpu)       5.70 ms
tokenizer.decode x8          1.85 ms
labels -> cpu lists          0.19 ms
outer DataFrame(zip)         1.95 ms      preds[0] type = Tensor
per-example tdf + 4 masks  239.80 ms      <-- 99%
```

`pred_labels` (line 153) never leaves the device. So `pdf.preds[i]` is a CUDA
tensor, and at line 186

```python
tdf = pd.DataFrame(zip(pdf.preds[i], pdf.actual[i]), columns = ["preds", "actual"])
```

iterates it element by element — 503 separate 0-dim CUDA tensors per example,
each one a device→host round trip — and then runs four boolean masks over an
object-dtype column.

Two fixes, both measured:

- Move the rounded tensor to host once before building the frame: 528 → 141 ms
  on the first call, **3.7×**. One line.
- Compute the four counts as tensor ops over the whole batch:
  **2.05 ms including decode, 118×**.

### 2.3 Unbounded GPU retention

`get_test_results` (lines 356-363) appends every model output **and** every
batch to Python lists, both still on the device:

```
model resident on gpu:  28.3 MiB   (weights only)
after   1 batch  ( 8 pairs):   61.4 MiB
after 200 batches (1600 pairs): 86.0 MiB
retained per batch of 8: 295.5 KiB  ->  3.5 GiB per 100k pairs
```

Transient peak with nothing retained: 161 MiB at B=8, 854 MiB at B=64, 3.2 GiB
at B=256, 6.4 GiB at B=512.

The comment at line 344 — `# Use 8 because higher tends to cause Out of Memory
issues` — is therefore describing the accumulation, not the batch size. B=8
costs 161 MiB on cards with 12–143 GiB free. The batch size is small for the
wrong reason.

### 2.4 The results file is written, then read back and re-parsed

`main` writes `inference_results.tsv`, then `produce_class_output` reads it with
`pd.read_csv` and runs `ast.literal_eval` on every `Labels1`/`Labels2` cell:

```
ast.literal_eval of a 250-float label list: 0.232 ms
  -> 2 columns x 100k rows = 46 s just to re-parse the labels
  serialized size ~3.4 KiB/row -> 0.3 GiB TSV at 100k pairs
```

The dataframe was already in memory a few lines earlier.

---

## 3. The changes

Ordered by value. A and B are the whole story; C–E are worth doing once A and B
land, and are close to pointless before.

### A. Stop retaining outputs and batches on the device

`get_test_results` returns `(output_list, batch_list)` and
`evaluate_test_results` walks them afterwards. Collapse the two into a single
loop that post-processes each batch as it comes out and keeps only the small
result frame. Nothing else consumes the retained tensors.

- Effect: GPU memory flat instead of +3.5 GiB/100k pairs; unblocks C.
- Risk: none. `get_inference_results` / `get_inference_results_s3` are the only
  callers, and both immediately hand the pair to the matching evaluator.

### B. Vectorize `process_output` and `process_output_s3`

Replace the per-example `pd.DataFrame` + four boolean masks with tensor ops over
the padded batch:

```python
keep = labels != -100
tp = ((preds == 1) & (labels == 1) & keep).sum(1)
tn = ((preds == 0) & (labels == 0) & keep).sum(1)
fp = ((preds == 1) & (labels == 0) & keep).sum(1)
fn = ((preds == 0) & (labels == 1) & keep).sum(1)
```

This is exactly equivalent: the collator pads labels with `-100`, so masking the
full padded row reproduces the current `tdf[tdf.actual != -100]` filter without
special-casing padding.

Three details that must be preserved to keep output bit-identical:

1. **Keep the `sigmoid`/`round` on the device** and move the *rounded* tensor
   once. Doing the arithmetic on host floats risks last-bit differences in the
   `Labels*` columns.
2. `Labels*` stay lists of Python floats, `Actual*` lists of plain ints (the
   latter as established by the NumPy 2 fix in `cc17273`).
3. Per-sequence slicing still uses `len(prot1)` etc. — see D, which changes
   where those strings come from.

- Effect: 243 ms → ~2 ms per batch of 8.
- Risk: moderate; equivalence must be demonstrated, not assumed. See §6.

**Decision needed — the metrics columns.** `get_seq_combinations` fabricates the
ground truth as `"0" * len(seq)`, so `Actual*` is all zeros, `TP` and `FP` are
structurally 0, and `produce_class_output` reads back only
`Prot1/Prot2/Labels1/Labels2`. The four columns are degenerate by construction
and unread downstream. Recommendation: **keep them, computed vectorized** — the
cost is then negligible, the results file stays format-compatible for anything
outside this tree that reads it, and `--no-metrics` (§4) offers the exit. Only
remove them outright if you know nothing consumes them.

### C. Raise the batch size, and batch by token count

Default `batch_size` 8 → 64, and add a `--max-tokens` cap so that a batch of
long pairs is split rather than blowing past the memory a short-pair batch
needed. 64 × 1024 tokens is 854 MiB, comfortable on every card in the pool.

Also sort by padded length before batching, so that batches are internally
uniform and padding waste falls. Pairs are currently generated by a nested loop
(query outer, target inner), so consecutive pairs share a query but vary
arbitrarily in target length.

- **Row order must be restored before writing.** Sorting changes the order of
  `inference_results.tsv`. Carry the original index and reorder at the end.
- Effect: ~1.4× on the GPU stage once B is done. Not worth doing before.

### D. Carry the input sequences through instead of decoding them back

`process_output` recovers the sequences by `tokenizer.decode`-ing the input ids
and splitting on `<eos>`. The originals are already in the dataset as `seq1` /
`seq2`. Carrying them through removes the decode (0.21 ms/pair, the largest
remaining CPU cost after B) and fixes a **silent data-loss bug**:

ESM2's vocabulary is 33 tokens and covers `B O U X Z` but **not `J`** (verified).
A sequence containing `J` — or any other out-of-vocab character — round-trips as
`<unk>`, which lines 173-174 rewrite to `X`. The ids file, meanwhile, holds the
original `seq1`. `produce_class_output` then inner-joins on
`["Prot1", "Prot2"]`, so that pair is **dropped from the class-label output with
no message**.

The same join has a second failure mode: it is a many-to-many merge on sequence
text, so two FASTA entries with identical sequences but different ids produce a
cartesian fan-out. Carrying the `ids` column through and joining on it — or not
joining at all, per E — fixes both.

- Effect: correctness, plus ~0.2 ms/pair.
- Risk: low, but it changes what appears in `Prot1`/`Prot2` for sequences
  containing `J` (from `X` back to `J`). That is the fix, but it is an
  output change; note it in the commit.

### E. Do not round-trip the results through a TSV

`main` writes `inference_results.tsv`, then `produce_class_output` reads it back
and `ast.literal_eval`s every label list (§2.4, ~46 s per 100k pairs). Pass the
dataframe directly and keep writing the TSV as an output artifact only.

- Effect: removes a stage that is O(46 s / 100k pairs) and 0.3 GiB of parse.
- Risk: low. `produce_class_output` keeps its file-reading signature for any
  standalone use; add an in-memory path alongside it.

### F. Honour the device, and the `gpu_flag` parameter

Not a performance item, but it belongs in the same edit. Today:

```python
352:    device = "cuda"
353:    model.to(device)
```

No `torch.cuda.is_available()` check, no device index, no CPU path, and
`gpu_flag` — `required: true` in `app_specs/CEPI-PPI.json` — is never read. On a
node with no GPU this raises inside `cublasCreate` rather than falling back;
that failure mode is written up as §8.5 of the deployment plan.

Resolve a device once, early, from `--device` / `params.gpu_flag` /
availability, log it, and use it throughout. See §4.

### Not recommended

- **Multiple CUDA streams, or several inference processes per GPU.** §2.1: the
  GPU is 98% idle and 1.4× from its ceiling. This adds real complexity to
  subdivide a resource that is not scarce.
- **bf16/fp16 autocast.** sm_90 supports it and it would help a FLOP-bound
  model. The 1.41× batch-scaling curve says this one is not FLOP-bound, so
  expect little, and it perturbs the `Labels*` values. Revisit only if profiling
  after A–E says the matmuls dominate.
- **`non_blocking=True`.** `pin_memory=True` is already set with a plain
  `.to(device)`, so the pinning currently buys nothing — but the transfer is
  ~0.2 ms against a 34 ms batch. Set it for tidiness, not for throughput.
- **Overlapping CPU postprocess with GPU compute** — the original question.
  Today it would recover 5.7 ms out of 249 (2%). *After* A–E it becomes the next
  real lever, worth perhaps 1.4× by hiding the readback and frame assembly
  behind the forward pass. Third in line, not first.

---

## 4. Command-line interface

### 4.1 Constraints

- `App-CEPI-PPI.pl:240` runs `("predict_ppi", "config.json")` with cwd set to
  the job directory. **That invocation must keep working unchanged.**
- The wrapper in `$KB_TOP/bin/predict_ppi` is generated by `wrap_python3.sh`
  and passes arguments through, so `argparse` needs nothing special.
- Precedence: **command-line flag > config.json > built-in default.** With
  `--query`, `--target` and `--model-path` given, no config file is needed —
  which is what makes the script testable without a job.

### 4.2 Proposed `--help`

```
usage: predict_ppi [-h] [--version] [options] [config.json]

Predict protein-protein interface residues for every pair of a query set
against a target set, using a fine-tuned ESM2 token-classification model.

Settings come from a BV-BRC app config (config.json) written by
App-CEPI-PPI.pl. Any of them may also be given on the command line, which
takes precedence. With --query, --target and --model-path supplied, no
config file is needed.

positional arguments:
  config.json            App config written by App-CEPI-PPI.pl. Optional if
                         --query, --target and --model-path are all given.

options:
  -h, --help             show this help message and exit
  --version              show the version and exit

input:
  --query FASTA          Protein FASTA of query sequences.        [query]
  --target FASTA         Protein FASTA of target sequences; every query is
                         paired with every target.               [target]
  --model-path DIR       Directory holding the fine-tuned checkpoint.
                                                             [model_path]
  --pt-model NAME        Pretrained base model supplying the tokenizer and
                         config.                        [params.pt_model]
                         (default: facebook/esm2_t6_8M_UR50D)
  -o, --output-dir DIR   Directory for the output files. [output_data_dir]
                         (default: the current directory)

prediction:
  --seq-type {2,3}       2 = bipartite (protein vs protein), 3 = pseudo-
                         tripartite (antibody heavy+light vs antigen).
                                                       [params.seq_type]
  --threshold FLOAT      Probability at or above which a residue is called
                         interfacial.  (default: 0.5) [params.threshold]
  --seed INT             Seed for transformers.set_seed.
                         (default: 212121)                [params.t_seed]
  --max-pair-tokens N    Skip pairs longer than N tokens, reporting each on
                         stderr. 0 accepts any length. (default: 0)

performance:
  --device DEV           auto | cpu | cuda | cuda:N.  "auto" uses a visible
                         and usable GPU, else the CPU. A false
                         params.gpu_flag forces cpu.     (default: auto)
  -b, --batch-size N     Sequence pairs per forward pass. (default: 64)
  --max-tokens N         Cap on padded tokens per batch; splits a batch that
                         would exceed it. 0 disables.  (default: 65536)
  -j, --num-workers N    DataLoader worker processes.
                         (default: min(4, P3_ALLOCATED_CPU or cpu_count))
  --no-sort-by-length    Feed pairs in input order rather than grouping
                         similar lengths. Slower; for reproducing an
                         older run.
  --no-metrics           Omit the TP/TN/FP/FN columns. They compare against
                         ground-truth labels this program fabricates as all
                         zeros, so they carry no information here.

output:
  --prefix STR           Filename prefix for the outputs.
                         (default: the start time, YYYY_MMDD_HHMM)
  -q, --quiet            Errors only.
  -v, --verbose          Per-batch progress to stderr.
  --timing               Print a per-stage timing summary on exit.

diagnostics:
  -n, --dry-run          Resolve settings, read the FASTAs, report the pair
                         count and the chosen device, then exit without
                         loading the model.

Writes three files into the output directory:
  <prefix>_inference_results.tsv   per-pair sequences, per-residue
                                   probabilities, and counts
  <prefix>_sequence_ids.txt        pair id -> the two input sequences
  <prefix>_class_labels.txt        per-residue 0/1 calls at --threshold
```

### 4.3 Startup banner

At default verbosity, one block to stderr before the model loads, so a job log
says what actually ran:

```
predict_ppi 1.1.0
  query        staging/query.fasta        128 sequences
  target       staging/target.fasta        64 sequences
  pairs        8192
  model        .../models/checkpoint-3798
  base model   facebook/esm2_t6_8M_UR50D
  device       cuda:0  NVIDIA H200 NVL (139.3 GiB free)
  batch        64 pairs / 65536 tokens, sorted by length, 4 workers
```

With `--timing`, one block at the end:

```
  tokenize   1.9 s     forward  4.4 s     postprocess  2.1 s
  write      0.8 s     total    9.6 s     (853 pairs/s)
```

### 4.4 Error messages

Each of these is a failure that currently produces either a bare traceback or
nothing at all. Each should print one line naming the offending path or value
and exit non-zero:

| condition | today |
|---|---|
| no arguments | `IndexError: list index out of range` |
| config path does not exist | `FileNotFoundError` traceback |
| query or target FASTA missing | `read_fasta` writes the exception to stderr and returns an **unbound** `seqs` → `UnboundLocalError` |
| FASTA parses to zero sequences | empty dataset, empty outputs, exit 0 |
| every sequence rejected as DNA | ids printed, then the same empty-output path |
| `model_path` missing or not a checkpoint | HF traceback |
| `--device cuda` with no usable GPU | `CUBLAS_STATUS_ALLOC_FAILED` from inside the forward pass (deployment plan §8.5) |
| output directory not writable | traceback after all the compute is done |

The last is worth checking up front: the job spends its whole runtime before
discovering it cannot write.

Note also that `filter_long_examples` (line 122) is **dead code** — referenced
only from the commented-out loader at line 517. Pairs over 1024 tokens are not
filtered, and they do run: rotary position embeddings mean there is no hard
limit, and a 1803-token pair returns logits normally. It is simply outside the
training window, silently. `--max-pair-tokens` makes that a choice rather than
an accident; the default of 0 preserves today's behaviour.

---

## 5. Suggested sequencing

Each step is independently committable and independently testable.

1. **Golden fixture first** (§6). Nothing else is safe without it.
2. **F** — device resolution. Small, isolated, and it is the difference between
   a clean message and a `cublasCreate` failure on a CPU node.
3. **A** — collapse the retain-then-walk loop. Pure refactor, no output change.
4. **B** — vectorize both `process_output` variants. The 118×. Output must be
   byte-identical against the fixture.
5. **C** — batch size, token cap, length sorting with order restored.
6. **D** — carry `ids`/`seq1`/`seq2` through; drop the decode. Output changes
   for `J`-containing sequences; that is the bug fix.
7. **E** — remove the TSV round-trip.
8. **CLI** (§4) — argparse, banner, error messages. Last, so it is written
   against the options that actually exist by then.

Steps 3–5 preserve output exactly. Steps 6–7 change it only in the ways noted.

## 6. Validation

- **Golden fixture.** A small query/target pair set (say 8 × 6 = 48 pairs)
  including at least one sequence with `J`, one with `B/O/U/X/Z`, one near
  1024 tokens, and one duplicate sequence under two ids. Capture all three
  output files from the current code at `main` before touching anything.
- **Byte-identical through step 5.** `diff` all three files after each of steps
  3, 4 and 5. A difference is a bug, not an improvement.
- **Explicit diff review at steps 6 and 7.** Expect exactly: `J` restored in
  `Prot1`/`Prot2`, and the previously-dropped rows now present in
  `class_labels.txt`. Anything else needs explaining.
- **Both `seq_type` paths.** `process_output_s3` has the same hot loop and the
  same fix; `get_test_results` is shared. The tripartite path is reachable via
  `--seq-type 3` and must be exercised — note that `assign_output_labels` only
  handles `Labels1`/`Labels2`, so `Labels3` is dropped from the class output
  today. That is a pre-existing defect; record it, do not fix it here.
- **CPU parity.** Run the fixture with `--device cpu` and confirm the class
  calls agree with the GPU run (the raw probabilities may differ in the last
  decimal place; the 0/1 calls at threshold should not).
- **A real timing run** on the fixture scaled to a few thousand pairs, before
  and after, with `--timing`, recorded in this plan.

## 7. Open questions

1. **The metrics columns** — keep (recommended), or drop? §3 B.
2. **Does anything outside this tree read `inference_results.tsv`?** If a
   downstream tool or notebook parses it, the column set is frozen and
   `--no-metrics` must stay off by default.
3. **`preflight` in `App-CEPI-PPI.pl:251` is a no-op** — the entire body is
   commented out, so the job declares no cpu, memory, runtime or GPU. Any
   default for `--num-workers` that reads `P3_ALLOCATED_CPU` is reading
   something nobody set. Filling in preflight is out of scope here but is a
   prerequisite for `-j` meaning anything in production.
4. **Version string** — `--version` needs a source. There is no version in the
   module today; simplest is a `__version__` literal in the script, bumped by
   hand, matching how the rest of the module works.
