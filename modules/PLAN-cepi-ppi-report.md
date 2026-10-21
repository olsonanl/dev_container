# CEPI-PPI: a summary report for job output

Status: proposal. A working mockup exists (§6) but nothing is committed.

The app currently produces three TSV/TXT files and no report. A user who runs a
query set against a target set gets back three tables whose largest columns are
Python list literals of per-residue floats, one row per pair. That is a fine
archival format and an unusable answer.

This proposes a single self-contained HTML page — one file, no JavaScript
libraries, matching the house report style already used by viral_assembly and
subspecies_classification — that answers "what did the model find" across all
pairs at once.

---

## 1. What the job produces today

Sample job: `/olson@patricbrc.org/test/ppi-4` (1 query &times; 1 target,
510 + 510 aa, threshold 0.5).

```
.ppi-4/2026_0909_1607_inference_results.tsv   Prot1 Prot2 Labels1 Labels2 Actual1 Actual2 TP TN FP FN
.ppi-4/2026_0909_1607_class_labels.txt        ids Prot1 Prot2 Labels1 Labels2 Classes1 Classes2
.ppi-4/2026_0909_1607_sequence_ids.txt        ids Prot1 Prot2
```

`Labels*` are per-residue interface probabilities rounded to 3 dp; `Classes*`
are those thresholded to 0/1; `Actual*` and the four counts are ground truth the
application fabricates as all zeros (there is no known answer for a prediction
input), so **TP and FP are structurally 0 and the four columns carry no
information**. All three files inline the full sequences.

On the sample job the answer is: **no residue in either protein reaches 0.5**.
Max probability is 0.371 on the query and 0.421 on the target. Nothing in the
output says so; the user has to parse a 25 KB list literal to find out. That
"the model found nothing" case is normal, probably common, and is the first
thing the report must state plainly.

Because one pair cannot exercise a multi-sequence summary, the design below was
built and checked against a **5 &times; 6 = 30-pair run** of real *E. coli*
proteins (`511145.12`) through the same script and checkpoint:

```
pairs with >=1 predicted interface residue : 21 / 30 (70%)
residues scored                            : 13,650
residues predicted interface               : 1,059 (7.8%)
per-pair max probability                   : 0.457 .. 0.869
```

---

## 2. What the report should say

Seven sections, in this order. Everything is derivable from the three existing
files plus the two input FASTAs — **no change to `predict_ppi.py` is required**.

### 2.1 Run

Query file and count, target file and count, pairs scored, threshold, model. Four
lines. Its job is to let someone six months later know what was run.

### 2.2 Summary

One row: pairs with at least one call, residues scored, residues called, overall
rate. When the count is zero, a callout saying so in words — *"No interface
residues were predicted for any pair at threshold 0.5. This is a normal outcome;
it is not an error."* On the `ppi-4` sample that sentence **is** the report.

### 2.3 Interaction matrix

Query &times; target grid, one cell per pair, shaded by the fraction of residues
called across both partners, with the raw counts in the cell. This is the view
that makes an all-vs-all run legible at a glance, and it is what the one-pair
sample cannot show.

It also immediately exposes structure a ranked list hides. In the 30-pair run:

```
query \ target   peg.246  peg.249  peg.2001  peg.988  peg.2827  peg.4247
peg.648              0/0      0/0       0/0      0/1       0/2      4/48
peg.1166            35/3    20/16     22/17    49/41      20/0     20/38
peg.473              0/0      0/2      1/10      0/0       0/0      1/33
peg.3328             0/0      0/3       2/7      0/0       0/0      0/34
peg.393            67/40     80/9     99/51     64/0      86/21     61/52
```

The structure is in the margins, not the cells. `peg.393` (D-Ala–D-Ala ligase)
scores high against every target; `peg.4247` (arginine-catabolism regulator)
draws 33–52 calls from every query including the three that are otherwise silent;
`peg.473` and `peg.3328` produce almost nothing against anyone. A top-N table
would just report "peg.393 vs each target" five times over. The matrix says the
real finding, which is that the score is substantially a property of the single
sequence — on both axes — rather than of the pairing.

**Scaling.** Render the matrix while `n_query * n_target <= 2500`; above that,
say it was omitted and fall through to §2.4. A 100 &times; 100 job is 10,000
cells and no longer a table anyone reads.

### 2.4 Top pairs

Ranked by fraction called: query, target, the two lengths, calls per partner,
percent, max probability, and **longest contiguous patch**. Capped at 25 rows
with a pointer to the TSV. The patch column is the one worth adding that is not
already implicit — see §2.7.

### 2.5 Per-sequence summary

This is the section that answers the multi-sequence question directly, and it is
the one the current output makes hardest to get. One row per *input sequence*
rather than per pair: length, number of partners, mean percent called across
them, and two counts —

- **constitutive**: residues called against *every* partner
- **union**: residues called against *at least one*

The gap between them separates a sequence with one stable predicted patch from
one whose calls move around per partner. Measured on the 30-pair run:

```
          sequence   len  partners  constitutive  union
query     peg.393    364         6            48    107
query      peg.1166  279         6            14     51
query      peg.3328  142         6             0      2
target     peg.4247  253         5            32     57
target     peg.2001  328         5             0     55
target      peg.988  172         5             0     41
```

`peg.4247` has 32 residues called against all five of its partners; `peg.2001`
has 55 residues called somewhere and not one called consistently. Those are
different results and today they look identical. Only 2 of the 11 input
sequences have any constitutive residues at all.

### 2.6 Consensus interface residues

Per sequence, the sequence itself with called positions highlighted, shaded by
how many partners called them. Collapsed by default, one `<details>` per
sequence, 60 residues per line with a position ruler. This is the only place the
report shows *where* on the protein the prediction is, which is the actual
biological content, and folding it across partners is what makes it a summary
rather than a reprint of the input.

### 2.7 Interpreting these results

Four caveats, stated in the report rather than left to be rediscovered:

- **All-vs-all pairing is not evidence of interaction.** Every query is scored
  against every target whether or not the two proteins ever meet. A high score
  means "these residues look like interface residues", not "these two proteins
  bind". Given §2.3, this is the single most important sentence on the page.
- **Patch structure.** In the 30-pair run there are 200 contiguous runs of
  called residues, of which **88 (44%) are a single isolated residue** (median
  run 2, p90 16, max 33). Real epitopes are contiguous, so the isolated calls
  are the least trustworthy part of the output, and the report should say what
  fraction of this particular run is made of them.
- **The threshold is a dial.** Everything shown is at p &ge; 0.5; the
  probabilities are in the TSV for re-cutting.
- **The TP/TN/FP/FN columns are not meaningful here** (see §1).

### 2.8 Files

The three output files and one line each on what they contain.

---

## 3. What it deliberately does not do

- **No sequence-level "does A interact with B" call.** The model is a
  *per-residue* classifier; there is no calibrated pair-level score, and
  inventing one by thresholding a percentage would present a guess as a result.
  The matrix shows the aggregate and names it as such.
- **No structure rendering.** Out of scope, and there is no structure input.
- **No JavaScript libraries, no external assets** beyond the Work Sans
  stylesheet the other BV-BRC report templates already use. One file, opens from
  the workspace.

---

## 4. Wiring

`App-CEPI-PPI.pl` runs `("predict_ppi", "config.json")` and then copies the
output directory. Adding the report is one script and one save:

1. `service-scripts/ppi_report.py <outdir> <query.fasta> <target.fasta> <threshold> <model> <dest.html>`,
   wrapped to `bin/ppi_report` by the existing `WRAP_PYTHON_SCRIPT` rule.
2. Run it after `predict_ppi` returns, before the output copy.
3. Save as `<output_file>_report.html` with workspace type **`html`**, matching
   `App-PhylogeneticTree.pl:277`.

The generator needs the two input FASTAs because **the pair ids cannot be
split**: `get_seq_combinations` builds them as `record1.name + "_" +
record2.name`, and real ids contain underscores —
`511145.12.peg.648_511145.12.peg.246` has no recoverable split point. The
generator maps sequence text back to FASTA name instead, which is exact. (Worth
fixing at the source with separate `query_id` / `target_id` columns; until then
the report must not try to parse the id.)

If the §3 optimization work lands first, the report is better generated from the
in-memory dataframe than by re-reading the TSV — but it does not depend on that
work and can go in first.

---

## 5. Defects found while building this

Two are new. Both are recorded here rather than fixed.

### 5.1 The label vector is misaligned with the tokens by one position

`preprocess_fn` builds `labels = l1 + [-100] + l2`, which is
`len(p1) + 1 + len(p2)` entries. The tokenizer produces
`<cls> p1 <eos> p2 <eos>`, which is `len(p1) + len(p2) + 3`. The label vector is
**two short**, and `DataCollatorForTokenClassification` right-pads it with
`-100` — so every label sits one position to the left of the token it describes.
Minimal reproduction, p1 = `ACDEFGHIK`, p2 = `MNPQRS`:

```
 idx  token   label
   0  <cls>     1      <- gets residue A's label
   1  A         1      <- gets residue C's label
   ...
   9  K       -100     <- last residue of p1 gets the separator
  10  <eos>     2      <- gets residue M's label
  16  S       -100     <- last residue of p2 gets padding
  17  <eos>   -100
```

**In inference this is nearly harmless**: predictions are sliced by token index,
so `Labels1`/`Labels2` line up with the residues correctly. Only `Actual*` is
shifted, which is why every `Actual1`/`Actual2` in the sample job ends in `-100`
where it should end in `0` — and those columns are degenerate anyway.

**The open question is whether the same function produced the training data.**
No training script is present in this module, so this cannot be settled here. If
it did, the checkpoint learned each residue's label at the preceding token, and
that is a model-level defect rather than a reporting one. Worth asking whoever
trained `checkpoint-3798` before reading too much into any of the output above.

### 5.2 Pair ids are not parseable

`record1.name + "_" + record2.name` with underscore-containing ids — see §4.
Any consumer that splits on `_` is wrong. Add explicit id columns.

---

## 6. Mockup

Built and run against both datasets:

- `/tmp/ppi4/report/ppi_report.py` — the generator, ~200 lines, stdlib + no deps
- `/tmp/ppi4/report/ppi-report.html` — the 30-pair *E. coli* run (all seven sections populated)
- `/tmp/ppi4/report/ppi-report-sample.html` — the real `ppi-4` job (exercises the zero-call path)
- `/tmp/ppi4/report/ppi-report-artifact.html` — the same 30-pair report restyled with
  light/dark theme tokens; a browser-viewable variant, not the shipping form

Both render from the unmodified output of the current `predict_ppi.py`.
