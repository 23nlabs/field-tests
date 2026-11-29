# Field Test → Paper: the graduation path

Field Tests are fast, lightweight studies. A few of them, once run on real data,
carry a finding strong enough to stand as a formal 23N working paper on
[23nlabs.com/research](https://23nlabs.com/research). This document defines when a
Field Test should *graduate* and exactly how to turn one into a published paper.

The two homes:

| | Field Test | Paper |
|---|---|---|
| Lives in | `23nlabs/field-tests` | `23n-research-desk` → `/research` on the site |
| Form | one notebook + README + demo + video | `report.md` + code + results + evidence + review + journal kit |
| Bar | one computed headline, honest limits | reproducible finding that survives independent review, with an arXiv/Zenodo kit |
| Audience | LinkedIn/X, quick readers | citation, GEO/SEO authority, researchers |

Graduating is **additive**: the Field Test stays live; the paper is the deeper,
reviewed version, cross-linked to it.

## Graduation criteria (all must hold)

A Field Test is paper-ready only when:

1. **Run on real data.** Status is `run` (results in `main`), not `built`/synthetic. The headline is computed, not hard-coded.
2. **Open, redistributable data.** The licence allows the use and any redistribution. Flag non-commercial sets (e.g. MVTec AD) — they can still be a paper, but you redistribute *pointers + pins*, not the data.
3. **Reproducible.** The notebook runs end-to-end on a free GPU/CPU; datasets are **pinned** (versions/dates/IDs captured in `evidence/dataset-pins.json`), environment captured.
4. **A finding, not a demo.** It reports a *measurement* or a *comparison* that is novel or useful — not merely "a model can do X."
5. **Honest limits.** A limitations section already exists and is specific.
6. **Fits a 23N research program** (efficient models · multilingual · evaluation · routing/collective · edge). A fit is a strong signal; a study that advances the lab's stated agenda graduates first.

A study that fails 2 or 3 isn't a reject — it's a *revision*: fix the data/repro gap, then re-assess.

## Current readiness (as of 2026-11-15 runs)

| FT | Finding | Paper-ready? | Notes |
|---|---|---|---|
| **04 — Ask UPI Data** | 3B open model, UPI text-to-SQL: 16/25, **EN 11/12 vs HI 5/13** | **Strongest** | Clean multilingual eval-gap finding; lands squarely in the **Multilingual Model Systems** program. Open data. Graduate first. |
| **03 — Night Lights** | Morbi **+156%** 2014–21, Gujarat **+57%** | **Strong** | Open VIIRS data, reproducible, novel regional measurement. Good evaluation/open-data paper. |
| **02 — Factory Defects** | ResNet-18 **AUROC 0.985** vs 0.993 (6× larger), 88% caught at ₹0.16/1k | **Ready, with a caveat** | Solid efficient-model benchmark (**Efficient Model Formation** + **Edge**). MVTec AD is non-commercial → redistribute pins, not data. |
| **01 — Solar Dust Tax** | ~₹55 cr/yr dust loss, ~₹52 cr won back by 7-day washing | **Analysis, not measurement** | Assumption-driven economic estimate. Can be an *analysis note*; weaker as an empirical paper unless anchored to measured soiling data. |

**Recommendation: graduate FT04 first** (multilingual gap = on-agenda, clean finding, open data), then FT03.

## Conversion process (notebook → published paper)

Target structure is a `23n-research-desk/paper/<slug>/` folder matching the
existing papers (see `paper/compiler-keeps-it-honest/`):

```
report.md  SUMMARY.md  sources.md  review.md  revision.md  OPERATIONS.md
code/            # notebook logic split into fetch/study/analyze/checks/render
results/         # summary.json, table.md, runs.jsonl  (from the notebook outputs)
evidence/        # dataset-pins.json, environment.txt, check-table.md
post/            # lead.svg (hero) + a chart .svg + preview.html  (brand kit)
publish/meta.json        publish/references.bib
```

Steps:

1. **Confirm the gate.** Re-run the Field Test on real data; capture the headline, the dataset pins and the environment. (Criteria above.)
2. **Scaffold the paper folder** `paper/<slug>/` in `23n-research-desk`.
3. **Split the notebook into `code/`** — `fetch.py` (pull + pin data), `study.py` (the experiment), `analyze.py` (tables/metrics), `checks.py` (sanity checks), `render.py` (figures). Each runnable standalone.
4. **Write `report.md`** — question, data + licence, method, results (the computed numbers + tables), limitations, reproducibility. This is the real writing step; the notebook is the source, not the paper.
5. **Fill `results/` and `evidence/`** from the run — `summary.json`, `table.md`, `dataset-pins.json`, `environment.txt`, a `check-table.md`.
6. **Figures in `post/`** — a `lead.svg` hero and at least one chart `.svg` via the 23N brand kit (`brand/brand23n.py`), plus `preview.html`. (Every current paper has a lead visual — don't ship a figure-less paper; see the eMudhra lesson.)
7. **Journal kit** — `publish/meta.json` (title, authors, date, keywords, arXiv primary+cross categories, Zenodo upload config, licence, AI disclosure) and `publish/references.bib` with **real** references. **Never invent authors or citations.** Build the arXiv/Zenodo kits per the house convention.
8. **Independent review** → write `review.md`, address it in `revision.md`. No paper publishes unreviewed.
9. **Publish to the site** — add `includes/research-packages/<slug>.php` in the website repo and flip `config/research-papers.json` → `{ "visible": true, "email_required": false }`; PR → owner merge → the `deploy.php` webhook pulls (works cleanly now that origin SSL is fixed).
10. **Flip the graduation flag** — in the website repo's `config/field-tests.json`, add `"paper": "<paper-slug>"` to this test's entry. The Field Tests card then automatically shows a **"Graduated to a paper → Read the paper"** cross-link to `/research/<paper-slug>`, and the paper links back to the Field Test (code/demo/video). The two tracks then reinforce each other. Advance the test's `BACKLOG.md` status to `graduated`.

**The flip in one place.** Graduation is config, not code — two one-line switches, both merged like any publish:

| Switch | File (website repo) | Effect |
|---|---|---|
| Publish the paper | `config/research-papers.json` → slug `{ "visible": true, "email_required": false }` | the paper appears on `/research` |
| Mark the test graduated | `config/field-tests.json` → add `"paper": "<paper-slug>"` | the Field Tests card cross-links to the paper |

## Conventions (non-negotiable)

- **Byline:** Sandeep Ajay J., with 23N AI Labs as the affiliation — per the house publication rules. Never invent co-authors.
- **Never auto-publish.** Graduation is owner-approved, one paper at a time; the final merge is the owner's.
- **Computed, not claimed.** Every number in the paper traces to code + pinned data in the folder.
- **Material changes = a new version**, preserving the published one.

## Cadence

Not every Field Test graduates — most stay as Field Tests. Aim to promote the
**one strongest `run` study per cycle**. That gives `/research` a steady stream of
reviewed papers fed by the cheaper, faster Field Test funnel.
