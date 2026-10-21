# Analysis Scripts → Claude → Deep Processing & Reporting

**Status:** design notes / not yet implemented (2026-07-16)
**Context:** BV-BRC `app_service` apps. Related: `PLAN-job-outcome-model.md`,
`PLAN-job-outcome-model-user-overview.md` — the structured verdict this pattern
produces feeds the job-outcome model's `outcome`/`diagnosis_category`/
`diagnosis_summary`/`remediation` columns.

---

## Goal

Have analysis scripts do the heavy, deterministic bioinformatics work, then hand
Claude a **compact, structured digest** (not raw data) for deep processing and
report generation. Keeps it accurate (Claude reasons over computed numbers, not
gigabytes of FASTA it must parse), cheap (tokens scale with the digest, not the
dataset), and reproducible.

## The shape of the pattern

```
analysis script (Perl/Python)          reporting step (Python)              output
─────────────────────────────          ───────────────────────              ──────
run tools, compute stats,      ──►      shape digest into a prompt   ──►     report.md / report.html
emit a structured digest                call Claude (Messages API)           + structured diagnosis
(JSON: metrics, flags, tables)          get prose report + JSON verdict       → workspace + DB
```

Three deliberate boundaries:

1. **Digest boundary.** The script emits JSON — metrics, quality flags, top-N
   tables, thresholds crossed. **Never** raw reads/contigs/alignments. This is
   where ~95% of the token savings and accuracy live. A genome-quality digest is
   ~2 KB; the assembly it came from is gigabytes.
2. **Prompt boundary.** A thin reporting step turns that JSON into a prompt +
   system instructions and calls Claude.
3. **Output boundary.** Claude returns both human prose (the report) and a
   machine-readable verdict (structured output). The verdict is exactly what
   feeds `diagnosis_summary` / `diagnosis_category` / `remediation` in the
   job-outcome model.

## Language: analysis in Perl/Python, Claude call in Python

There is **no official Anthropic Perl SDK.** So the Claude-calling layer should
be **Python using the official `anthropic` SDK** (`pip install anthropic`), even
where the app is Perl. A Perl App-XX script runs its analysis, writes a digest
JSON, and shells out to a small Python reporter (`p3x-report-<app>`, wrapped via
the usual `wrap_python3`). If an app is already Python, it's one process.

If a call *must* originate from Perl (pure-Perl service, no Python nearby): raw
HTTP via `HTTP::Tiny` to `POST /v1/messages`. Workable, but you lose the SDK's
retries, streaming helpers, and structured-output validation. Prefer the Python
reporter.

## Reporter skeleton (grounded in the current API)

Uses **structured output** (`output_config.format`) so the verdict is
schema-valid and drops straight into the DB, and **adaptive thinking** since
diagnosis is a reasoning task. Model: `claude-opus-4-8` (default).

```python
import json, os, anthropic

client = anthropic.Anthropic()   # reads ANTHROPIC_API_KEY from env — never hardcode

# The digest the analysis script produced (metrics, flags, small tables — NOT raw data)
digest = json.load(open("Viral_Anno.quality_digest.json"))

SYSTEM = """You are a BV-BRC bioinformatics analyst. You are given a structured
digest of results from a completed job stage. Produce (1) a concise plain-language
report for an experienced researcher, and (2) a structured verdict. Base every
statement on the digest — do not invent findings. If the digest shows the stage
produced no usable result, say so plainly and, when the cause is in the input
data, explain what the user could change."""

VERDICT_SCHEMA = {
    "type": "object",
    "properties": {
        "outcome": {"type": "string",
                    "enum": ["succeeded", "no_output", "input_error", "failed"]},
        "category": {"type": "string"},
        "summary": {"type": "string"},
        "remediation": {"type": "string"},
        "report_markdown": {"type": "string"},
    },
    "required": ["outcome", "category", "summary", "remediation", "report_markdown"],
    "additionalProperties": False,
}

resp = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    system=SYSTEM,
    output_config={"format": {"type": "json_schema", "schema": VERDICT_SCHEMA}},
    messages=[{"role": "user",
               "content": "Digest:\n" + json.dumps(digest, indent=2, sort_keys=True)}],
)

verdict = json.loads(next(b.text for b in resp.content if b.type == "text"))
# verdict["report_markdown"] -> write to the workspace as the report
# verdict["outcome"/"category"/"summary"/"remediation"] -> job-outcome DB columns
```

The `verdict` object is the bridge to the job-outcome model. `outcome` maps to the
four-outcome vocabulary; `category`/`summary`/`remediation` are the scalar
columns.

## First adopter: lowvan viral annotation

Very clean fit. `bvbrc_lowvan/Viral_Annotation/viral_genome_quality.pl` (stage 4)
**already computes** structured `genome_quality` (Good/Poor) + `genome_quality_flags`
and throws it away at exit 0. That is the ready-made digest. Plan:

1. Change the lowvan stage to **emit the quality digest as JSON** (instead of
   discarding it).
2. Add a reporter that turns the digest into a report + the four-outcome verdict.
3. Land the report in the workspace and the verdict in the scheduler DB (once the
   job-outcome columns exist).

The hand-designed lowvan diagnoses in `PLAN-job-outcome-model.md` become
Claude-generated from the structured flags — same vocabulary, less bespoke code.

## Scaling knobs that matter for BV-BRC

- **Prompt caching** — when reporting over many genomes that share a large
  reference context or instruction block, put the stable content first with
  `cache_control: {type: "ephemeral"}`. ~90% cheaper on the cached prefix, pays
  off from the second genome on. Keep the per-genome digest *after* the cached
  prefix.
- **Batch API** (`/v1/messages/batches`) — for "report on all N genomes in this
  job" where latency doesn't matter: 50% cost, up to 100k requests/batch. Ideal
  for an end-of-pipeline or nightly reporting sweep rather than per-genome
  interactive calls.
- **Files API / document input** — if a digest is genuinely large (big feature
  TSV, multi-page PDF), upload once and reference by `file_id` across several
  questions rather than re-embedding. But prefer shrinking the digest first — a
  computed summary beats a raw table.
- **Don't truncate silently** — if a digest is too big for one call, chunk it
  (per-contig, per-feature-class) and synthesize. If a digest is that big, it's a
  signal to summarize more in the analysis step.

## Auth / deployment

- API key in the BV-BRC deployment config / environment (`ANTHROPIC_API_KEY`),
  surfaced like any other service secret — not in the repo, not in `app_specs`.
- The reporter is a normal wrapped script (`p3x-report-<app>` via `wrap_python3`),
  picks up `KB_*` env, runs on the cluster like the rest of the pipeline.
- **Network egress:** compute nodes need outbound HTTPS to `api.anthropic.com`.
  Confirm for the Slurm nodes before wiring into a production app (same class of
  gotcha as the Go SDK hitting Cloudflare 1010 on `patricbrc.org`).

## Open design decision (before writing code)

**Standalone Python reporter per app** (simplest, matches the wrapped-script
convention) **vs. a shared `p3x-claude-report` library** that every app's digest
feeds into with an app-specific prompt/schema. The shared library is more work up
front but gives the "consistent across all applications" property the job-outcome
design is aiming for.

## Next steps (not yet done)

- Decide per-app-reporter vs shared-library.
- lowvan: emit quality digest JSON from stage 4; write the reporter; wire report
  → workspace and verdict → DB (after job-outcome columns land).
- Confirm compute-node egress to `api.anthropic.com`.
