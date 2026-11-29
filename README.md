# 23N Field Tests

**Small, repeatable, real-world AI studies on open data, from [23N AI Labs](https://23nlabs.com), Gandhinagar.**

Each Field Test takes one industry and one open dataset and asks one question. The notebook runs end-to-end on a free Colab or Kaggle GPU, computes a headline number, launches a live demo, and renders its own 60-second video.

| # | Field Test | Industry | Techniques | Notebook |
|---|---|---|---|---|
| 01 | The Solar Dust Tax | Renewable energy | Computer vision + time series | [ft01-solar-dust-tax](ft01-solar-dust-tax/) |
| 02 | Small Model, Big Factory | Manufacturing | Anomaly detection, edge inference | [ft02-small-model-defects](ft02-small-model-defects/) |
| 03 | Gujarat from Space | Government / economy | Satellite imagery + natural-language Q&A | [ft03-night-lights-gujarat](ft03-night-lights-gujarat/) |
| 04 | Ask India's Payments Data | Finance | Text-to-SQL in Hindi and English with a small open model | [ft04-ask-upi-data](ft04-ask-upi-data/) |

## Latest results (free Colab, 15 Nov 2026)

| # | Headline | Full results |
|---|---|---|
| 01 | Estimate: dust costs a 1 GW solar park in Kutch **~₹55 crore/yr** if it is only cleaned by rain; washing every 7 days wins back **~₹52 crore** | [results](ft01-solar-dust-tax/#results-free-colab-t4-15-nov-2026) · [HTML](https://23nlabs.github.io/field-tests/ft01_solar_dust_tax_executed.html) |
| 02 | A ResNet-18 on a ₹45,000 CPU box flags **88% of defects** at **₹0.16 per 1,000 parts** (mean AUROC 0.985, against 0.993 for a 6× larger model) | [results](ft02-small-model-defects/#results-free-colab-t4-15-nov-2026) · [HTML](https://23nlabs.github.io/field-tests/ft02_small_model_defects_executed.html) |
| 03 | From space, **Morbi** grew its night lights **156%** from 2014 to 2021, the fastest in Gujarat (state +57%) | [results](ft03-night-lights-gujarat/#results-free-colab-cpu-15-nov-2026) · [HTML](https://23nlabs.github.io/field-tests/ft03_night_lights_gujarat_executed.html) |
| 04 | A 3B open model answers **16/25** UPI questions: **English 11/12, Hindi 5/13** | [results](ft04-ask-upi-data/#results-free-colab-t4-15-nov-2026) · [HTML](https://23nlabs.github.io/field-tests/ft04_ask_upi_data_executed.html) |

Each folder holds a clean notebook to run (`ftNN_*.ipynb`) and a copy saved with its outputs from the run above (`ftNN_*_executed.ipynb`).

## How to run
1. Open a notebook with its **Open in Colab** badge.
2. Set *Runtime → Change runtime type → T4 GPU* (most notebooks also run on CPU, just more slowly).
3. Click **Runtime → Run all**.
4. You get the headline result, a public Gradio demo link, `ftNN_video.mp4`, a cover image, and ready-to-paste LinkedIn and X post text.

## Principles
- **Open data only.** Each folder's README lists the sources and licences.
- **Computed, not claimed.** Every headline number is calculated at runtime, and its assumptions are named variables you can change.
- **Independent.** These are independent studies on public data. They imply no affiliation with any company or government body mentioned.
- **Honest limits.** Every notebook ends with a section on its limitations.

## From Field Test to paper

A few Field Tests, once run on real data, carry a finding strong enough to become a formal 23N working paper on [23nlabs.com/research](https://23nlabs.com/research). [GRADUATION.md](GRADUATION.md) defines when a test graduates, which current tests are closest, and the exact steps to turn a notebook into a reviewed, published paper with its arXiv/Zenodo kit.

**Graduation is a config flip, not code.** A test's lifecycle runs `todo → built → run → posted → graduated` (see [BACKLOG.md](BACKLOG.md)). To graduate one after its paper is published:

1. **Publish the paper** — in the website repo's `config/research-papers.json`, set the paper's slug to `{ "visible": true, "email_required": false }`.
2. **Flip the test to graduated** — in the website repo's `config/field-tests.json`, add `"paper": "<paper-slug>"` to that test's entry. Its Field Tests card then shows a **"Graduated to a paper → Read the paper"** cross-link automatically.

No deploy or code change is needed — both are one-line switches, merged like any publish.

## Brand
From Field Test #05 onwards, every notebook, chart, video, cover and post uses the 23N AI Labs brand kit. The kit matches [23nlabs.com](https://23nlabs.com): paper, ink and moss colours, with Bricolage Grotesque, IBM Plex Sans and IBM Plex Mono type. The rules are in [BRAND.md](BRAND.md), and the code is in [`brand/brand23n.py`](brand/brand23n.py).

## Licence
Code: MIT. Datasets keep their own licences. Some (e.g. MVTec AD) are non-commercial.
