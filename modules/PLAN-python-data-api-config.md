# Plan: a configurable data API endpoint (and a conforming user agent) for the Python tools

**Status:** proposed, nothing implemented.
**Date:** 2026-10-23.
**Companions:** `PLAN-client-429-handling.md` (the retry/shed contract, Perl-first),
`PLAN-internal-service-endpoints.md` (which *host* a job should talk to, and why
`p3.theseed.org` vs `www.bv-brc.org` is decided at build time).

---

## Context

Every BV-BRC Python program hardcodes the data API endpoint. There is no Python
equivalent of `$FIG_Config::p3_data_api_url`, so the alpha container **cannot
retarget any of them** — it retargets Perl and Go only. The `bvbrc-*` user-agent
migration (nine PRs, merged 2026-10-21) likewise did not touch Python: a tree-wide
grep finds zero files setting a `User-Agent`.

These are one piece of work because of an ordering trap (§4): the single tool using
a *non*-standard URL is the one tool currently immune to the Cloudflare 1010 rule,
and standardizing its URL is what exposes it.

### The seam already exists and already works — it is just barely used

`app_service/AppConfig.pm.tt:3` is `use constant data_api_url => '[% data_api_url %]'`,
filled from the **same `deploy.cfg` key** as `FIG_Config::p3_data_api_url`. Verified
inside the alpha build-3 image (`ubuntu-alpha-3-build12-2.sif`, 2026-10-22):

```
use constant data_api_url         => 'https://alpha.bv-brc.org/api';
use constant binning_data_api_url => 'https://alpha.bv-brc.org/api';
    our $p3_data_api_url = "https://alpha.bv-brc.org/api";
```

Five apps ride it — `sra_import/App-SRA.pl:48`, `bvbrc_treesort/…/App-TreeSort.pl:64`,
`bvbrc_viral_assembly/…/App-ViralAssembly.pl:66`, `bvbrc_rnaseq/…/App-RNASeq.pl:284`
and `p3_fqutils` — reading `AppConfig->data_api_url` and passing `{"data_api": …}`
to the Python side as `--sstring`.

**But the apps that pass it also ignore it.** `App-RNASeq.pl:285` sends alpha's URL
while `bvbrc_rnaseq/lib/process.py:383,405` hardcode `www.bv-brc.org`. On the alpha
container an RNASeq job therefore fetches **genome_feature from alpha and
pathway/subsystem from production**, and writes a plausible-looking report. That
split-brain, not the missing mechanism, is the real defect.

---

## 1. Inventory

23 call sites in 11 files. Five of them are a duplicated nested
`codon_trees/comparative_systems_service/` checkout — one fix, two paths.

### `p3.theseed.org/services/data_api` — not behind Cloudflare

| file | line |
|---|---|
| `codon_trees/lib/patric_api.py` | 19 (`Base_url`) |
| `bvbrc_rnaseq/scripts/run_rnaseq.py` | 294 (the `--sstring` default) |

### `www.patricbrc.org/api` — the oldest spelling

| file | line |
|---|---|
| `p3_core/lib/bvbrc_api.py` | 14 (`Base_url`), 62 |
| `bvbrc_differential_expression/lib/diffexp_api.py` | 17 |

### `www.bv-brc.org/api` — right host, still unretargetable

| file | line |
|---|---|
| `p3_core/lib/bvbrc_api.py` | 97, 134 |
| `comparative_systems_service/lib/compare_systems_lib.py` | 88, 153, 166, 331, 606 |
| `codon_trees/comparative_systems_service/lib/compare_systems_lib.py` | same five (duplicate checkout) |
| `bvbrc_rnaseq/lib/experiment.py` | 53 |
| `bvbrc_rnaseq/lib/process.py` | 383, 405 |
| `p3_fqutils/lib/fqutil_api.py` | 12 |
| `bvbrc_ha_subtype_conversion/scripts/run_ha_subtype_numbering_conversion.py` | 44 |
| `bvbrc_treesort/scripts/run_treesort.py` | 25, 28 |

`p3_core/lib/bvbrc_api.py` names **two different hosts in one module**: `Base_url`
(`:14`) and `:62` say patricbrc, `:97`/`:134` say bv-brc and ignore `Base_url`
entirely.

### Out of scope

The `p3.theseed.org/services/{Workspace,app_service,SRACache,SolrProxy,NCBILookup,genome_annotation}`
URLs in the generated JSONRPC clients are **service** endpoints, legitimately on that
host, and are a different axis — see `PLAN-internal-service-endpoints.md`.
Two venv copies (`p3_fqutils/venv/lib/fqutil_api.py:17,28`,
`bvbrc_synteny_graph/venv/…/fam_to_graph.py:622`) are unresolved; see §8.

---

## 2. Design

`P3_DATA_API_URL` in the environment, resolved by one shared function, with the
deployment setting it through two seams that mirror the Perl ones exactly.

**Precedence:** explicit argument (`--sstring`) → `P3_DATA_API_URL` → built-in
default `https://www.bv-brc.org/api`.

Rejected alternative: generating a `p3_config.py` alongside `FIG_Config.pm` from a
new `*.py.tt`. There is no Python config template in the tree today, and the env-var
route reuses two already-proven patterns. Its one real weakness is recorded in §8.

---

## 3. Phases

### Phase 0 — `p3_core/lib/bvbrc_api.py`: resolver + header builder

`p3_core/lib` is on `KB_PYTHON_PATH`, so this module is importable from every other
module.

```python
def data_api_url():
    """Base URL for the BV-BRC data API; the deployment overrides it."""

def user_agent():
    """This client's User-Agent; always begins `bvbrc-`."""

def request_headers(session=None, accept="text/tsv", content_type=...):
    """Standard headers for a data API request, including the user agent."""
```

**`request_headers` matters more than it looks.** `bvbrc_api.py` threads a
`requests.Session` around purely as a carrier for `Authorization`, but every actual
call is module-level `requests.post(url=…, headers=headers)` (`:29`, `:43`, `:68`,
`:104`, `:139`, `:226`, `:256`, `:284`) — so **`Session.headers` never reaches the
wire** and setting a user agent there would be silently inert. The six inline header
dicts (`:64`, `:99`, `:136`, `:225`, `:254`, `:282`) are the real seam. The one
exception is `:202`, which genuinely uses `Session.get`.

User agent: default `bvbrc-client-python`, overridden by `P3_CLIENT_PRODUCT`, then by
`P3_USER_AGENT` (whole string) — the order p3_auth#9 established for Perl.

`Base_url` stays as a module-level alias for compatibility; nothing outside the file
imports it today, but other modules have same-named globals and the symmetry helps.

### Phase 1 — the two seams

| repo | change |
|---|---|
| `dev_container/tools/wrap_python3.sh` | add the `WRAP_VARIABLES` loop, verbatim from `wrap_perl.sh:36-42` (7 lines), before the `PATH_ADDITIONS` loop |
| `app_service` `lib/Bio/KBase/AppService/AppScript.pm` | `$ENV{P3_DATA_API_URL} \|\|= data_api_url;` at load — it already has `use …AppConfig ':all'` at `:21` |

The `AppScript.pm` line covers all 50 `App-*.pl` and therefore every Python child
they spawn. `wrap_python3.sh` covers directly-invoked tools (`p3-sra`, `p3-fqutils`).
`||=` so an explicit environment value still wins.

**Free side effect, worth taking in the same commit:** `wrap_python3.sh` gaining
`WRAP_VARIABLES` is also the missing piece for `P3_CLIENT_PRODUCT` on the three
non-Perl wrappers, i.e. the Python half of the 19-of-158 product-identity gap.

**Two traps, both already paid for once on the Perl side:**
- the wrappers must depend on the Makefile (`$(BIN_PYTHON): Makefile`) or an existing
  tree keeps shipping the old baked values until someone empties `bin/`;
- that rule must come **after** `all:`, or it silently becomes make's default goal.

### Phase 2 — `p3_core`'s own call sites

`bvbrc_api.py` `Base_url` (`:14`) and the three inline bases (`:62`, `:97`, `:134`)
become `data_api_url()`; the six header dicts become `request_headers(...)`.
Lands in the same PR as Phase 0 — a resolver with no consumer is the
producer-with-no-consumer shape that left `P3_CLIENT_PRODUCT` dead for two months.

### Phase 3 — consumers, one commit/PR per repo

| repo | sites | note |
|---|---|---|
| `codon_trees` | `patric_api.py:19` | **ordering-critical, §4** |
| `comparative_systems_service` | `compare_systems_lib.py` ×5 | fix both checkouts |
| `bvbrc_rnaseq` | `experiment.py:53`, `process.py:383,405`, `run_rnaseq.py:294` | also fixes the split-brain |
| `p3_fqutils` | `fqutil_api.py:12` | |
| `bvbrc_differential_expression` | `diffexp_api.py:17` | |
| `bvbrc_ha_subtype_conversion` | `run_ha_subtype_numbering_conversion.py:44` | |
| `bvbrc_treesort` | `run_treesort.py:25,28` | `:291` reads `P3_BASE_URL` with **no default** — `KeyError` if unset; give it one |

Also normalize the `data_api` key shape. `App-RNASeq.pl:285` sends a *full core URL*
(`$data_api/genome_feature`); `p3_fqutils` sends a *base* and formats
`{data_api}/genome_sequence/`. Same key name, two meanings. Make it always a base.

### Phase 4 — guard test

Repo idiom is the source-parsing hermetic test (`TestEveryCommandDeclaresAProduct`,
`TestNoCommandUsesOffsetPagination`). New `p3_core/tests/test_no_hardcoded_api_host.py`:
walk the tree's `.py` files and fail on a literal `patricbrc.org/api`,
`bv-brc.org/api` or `p3.theseed.org/services/data_api` outside a small allowlist (the
resolver's own default, HTML report links, the JSONRPC service clients). Include a
`checked < N` floor so a layout change fails loudly instead of inspecting nothing.

### Phase 5 — verification

1. `P3_DATA_API_URL=https://alpha.bv-brc.org/api` locally; trace one
   `compare_systems` and one RNASeq run and confirm **every** request goes to alpha.
2. Rebuild the alpha container; confirm a wrapped Python tool's `bin/` wrapper
   carries the export and that `data_api_url()` returns alpha inside the image.
3. Re-run the §4 matrix against alpha with the new agent.

---

## 4. The ordering constraint

Measured 2026-10-22, `/api/genome/?limit(1)`:

| agent | `p3.theseed.org/…/data_api` | `www.bv-brc.org/api` | `alpha.bv-brc.org/api` |
|---|---|---|---|
| `python-requests/2.31.0` | 200 | 200 | 200 |
| `Python-urllib/3.11` | **200** | **403** | **403** |
| `bvbrc-client-python` | 200 | 200 | 200 |
| `cf-ray` present | **no** | yes | yes |

`p3.theseed.org` is not behind Cloudflare at all. So **`codon_trees` is currently
immune to the 1010 rule only because its URL is the wrong one**, and moving it to the
standard URL is the change that first exposes it. It uses `requests`, so it survives
today and fails the day the rule becomes the agreed `bvbrc-*` allowlist.

**Therefore Phase 0 is a hard prerequisite for Phase 3, not merely ordered before
it** — the user agent and the URL must reach `codon_trees` together.

---

## 5. What this does *not* do

The `getQueryData` generator defect (`bvbrc_api.py:32-35`: `return None` on
`if not r.ok` raises `StopIteration`, so the caller's `for` loop runs zero times and
a 1010, a 429 and "no features" are indistinguishable) lives in the same file and
will be tempting to fix here. It belongs to the 429 work. A retarget that also
changes error semantics is hard to bisect, and the silent-empty-result class deserves
its own change with its own tests.

Likewise: no retry policy, no `Retry-After` handling, no response classification.
Those are `PLAN-client-429-handling.md`'s Python phase, which this unblocks by
creating the shared module they belong in.

---

## 6. Commit / PR order

```
p3_core            Phase 0 + 2   (resolver, header builder, own call sites)
dev_container      Phase 1a      (tools/wrap_python3.sh)
app_service        Phase 1b      (AppScript.pm)
  -- then, in any order --
codon_trees · comparative_systems_service · bvbrc_rnaseq · p3_fqutils ·
bvbrc_differential_expression · bvbrc_ha_subtype_conversion · bvbrc_treesort
p3_core            Phase 4       (guard test, once the tree is clean)
```

`p3_core` first for the same reason `p3_auth` went first in the UA sweep: every
consumer imports from it, and a consumer merged ahead of its dependency is the skew
that left `p3_core` master calling an undefined `retry_request` for three weeks.

---

## 7. Why the env var and not a generated module

- `AppConfig.pm.tt` → `deploy.cfg` already carries the value and is verified
  retargeting on alpha; nothing new has to be plumbed through the build.
- `AppScript.pm` is the one place all 50 app scripts load — the same single-line
  leverage that gave `bvbrc-app-perl` its identity.
- `wrap_perl.sh`'s `WRAP_VARIABLES` loop is proven; `wrap_python3.sh` is missing
  exactly that loop and nothing else.

---

## 8. Open risks

- **`subprocess` environment inheritance is the assumption the whole route rests
  on.** It holds for `IPC::Run`/`system` in the app scripts, but anything spawning
  Python through a sanitized environment falls back to the default — which is
  `www.bv-brc.org`, i.e. **production**. On an alpha container that is a quiet wrong
  answer rather than an error, so the Phase 5 trace is load-bearing, not a formality.
  If this proves fragile, the generated-`p3_config.py` alternative is the fallback.
- **Two venv copies hold their own URLs** (`p3_fqutils/venv/lib/fqutil_api.py:17,28`,
  `bvbrc_synteny_graph/venv/…/fam_to_graph.py:622`). Whether either is shipped or
  stray is unestablished; settle it before claiming coverage.
- **`bvbrc_rnaseq` and `p3_fqutils` disagree on what `data_api` means** (full core
  URL vs base). Changing either shape without the other breaks that app.
- **The default is production.** A misconfigured alpha container reaches real data
  rather than failing. Consider whether the alpha image should set the variable
  unconditionally rather than relying on inheritance.
