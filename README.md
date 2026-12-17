> **This book has moved.** The second edition, *Soft Sensors in Python: A lifecycle methodology with pysoftsensor*, is published together with its toolbox: [web edition](https://complexsystemsintelligence.github.io/pysoftsensor/book/) · [PDF](https://complexsystemsintelligence.github.io/pysoftsensor/pysoftsensor-book.pdf) · [EPUB](https://complexsystemsintelligence.github.io/pysoftsensor/pysoftsensor-book.epub) · sources in [ComplexSystemsIntelligence/pysoftsensor](https://github.com/ComplexSystemsIntelligence/pysoftsensor/tree/main/book). This repository keeps the first (Quarto) edition for reference; its web address redirects to the new edition.

<a href="https://uni-pannon.hu/en/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo/pe-cimer-nevjel-fekvo-feher.svg">
  <img src="assets/logo/pe-cimer-nevjel-fekvo-kek.svg" alt="University of Pannonia" height="64">
</picture></a>

# Soft Sensors in Practice

**A Lifecycle Methodology with Python**<br>
János Abonyi · Alex Kummer · Pál Péter Hanzelik · University of Pannonia, Veszprém, 2026

<img src="assets/cover.png" alt="Cover of the book" width="210" align="right">

An open-access book on soft sensors – models that estimate hard-to-measure quality variables from
routine process measurements – and on everything that makes them work in industry: data preparation
and the alignment of delayed laboratory results, input selection, data-driven and hybrid models, data
reconciliation, process-aware validation and prediction intervals, interpretability, deployment,
monitoring, adaptation, and an MLOps lifecycle methodology. Every method is implemented in the
companion Python package [**pysoftsensor**](https://github.com/ComplexSystemsIntelligence/pysoftsensor)
and demonstrated on three simulated industrial cases that return the true value of the quality.

| Reading and practice | |
|---|---|
| Web book (searchable, interactive) | <https://complexsystemsintelligence.github.io/soft-sensors/> |
| PDF (printable, B5) | [soft-sensors.pdf](https://complexsystemsintelligence.github.io/soft-sensors/soft-sensors.pdf) |
| EPUB (for e-book readers) | [soft-sensors.epub](https://complexsystemsintelligence.github.io/soft-sensors/soft-sensors.epub) |
| Python package | [pysoftsensor](https://github.com/ComplexSystemsIntelligence/pysoftsensor) – documentation: <https://complexsystemsintelligence.github.io/pysoftsensor/> |
| Browser apps (9) | [apps/](apps/README.md) – no installation needed |
| Colab notebooks (17) | [notebooks/](notebooks/README.md) – runnable with one click |
| Teaching materials: slides and self-check quizzes (230 questions) | <https://complexsystemsintelligence.github.io/soft-sensors/teaching/> – description: [teaching/](teaching/README.md) |

## Who is the book for?

Process, control and chemical engineers who build or maintain soft sensors; data scientists who work
with industrial data; and graduate students of chemical, process and systems engineering. The book
assumes basic statistics and Python; the mathematics is summarised in an appendix.

## The lifecycle

<p align="center"><img src="assets/readme/lifecycle.png" alt="The lifecycle of a soft sensor after CRISP-ML(Q)" width="760"></p>

The methodology follows the lifecycle of a soft sensor from the charter to retirement, adapted from
CRISP-ML(Q): business and data understanding, data engineering, model engineering, model evaluation,
deployment, and monitoring and maintenance, with a deliverable at the end of each phase – the soft
sensor card and the registry entry among them.

## Three running cases

| Case | Target | What makes it hard |
|---|---|---|
| **Pannon Column** – a debutaniser | butane in the bottom product | delayed laboratory, gross errors, a new crude, fouling and cleaning, an analyser calibration drift, a drifting thermocouple |
| **Pannon Polymer** – a gas-phase polyethylene reactor | melt index | four grades, residence-time mixing in transitions, a new catalyst batch |
| **Pannon Spectra** – a spectroscopic blending step | analyte concentration | scatter, baselines, temperature band shifts, a lamp change |

The simulators are part of `pysoftsensor.datasets`; they return the measured data, the planted events
and the truth, so that every method can be judged against what really happened.

## Structure of the book

| Part | Chapters |
|---|---|
| I. Foundations | [1. What a Soft Sensor Does](https://complexsystemsintelligence.github.io/soft-sensors/chapters/01-soft-sensors.html) · [2. The Nature of Industrial Process Data](https://complexsystemsintelligence.github.io/soft-sensors/chapters/02-process-data.html) |
| II. Development | [3. Preparing Data](https://complexsystemsintelligence.github.io/soft-sensors/chapters/03-data-preparation.html) · [4. Choosing Inputs and Placing Sensors](https://complexsystemsintelligence.github.io/soft-sensors/chapters/04-input-selection.html) · [5. Data-Driven Model Families](https://complexsystemsintelligence.github.io/soft-sensors/chapters/05-data-driven-models.html) · [6. Hybrid and Semi-Mechanistic Models](https://complexsystemsintelligence.github.io/soft-sensors/chapters/06-hybrid-models.html) · [7. Data Reconciliation and Data Fusion](https://complexsystemsintelligence.github.io/soft-sensors/chapters/07-reconciliation-fusion.html) · [8. Validation and Uncertainty](https://complexsystemsintelligence.github.io/soft-sensors/chapters/08-validation.html) · [9. Interpretable Soft Sensors](https://complexsystemsintelligence.github.io/soft-sensors/chapters/09-interpretability.html) |
| III. Operation | [10. Deployment](https://complexsystemsintelligence.github.io/soft-sensors/chapters/10-deployment.html) · [11. Monitoring](https://complexsystemsintelligence.github.io/soft-sensors/chapters/11-monitoring.html) · [12. Adaptation and Maintenance](https://complexsystemsintelligence.github.io/soft-sensors/chapters/12-adaptation.html) · [13. MLOps for Soft Sensors](https://complexsystemsintelligence.github.io/soft-sensors/chapters/13-mlops.html) |
| IV. Case Studies | [14. The Pannon Column](https://complexsystemsintelligence.github.io/soft-sensors/chapters/14-case-column.html) · [15. Melt Index in Grade Transitions](https://complexsystemsintelligence.github.io/soft-sensors/chapters/15-case-polymer.html) · [16. Spectroscopic Soft Sensors](https://complexsystemsintelligence.github.io/soft-sensors/chapters/16-case-spectroscopy.html) · [17. Beyond Process Plants](https://complexsystemsintelligence.github.io/soft-sensors/chapters/17-beyond-process-plants.html) |
| V. Practice and Outlook | [18. Industrial Practice](https://complexsystemsintelligence.github.io/soft-sensors/chapters/18-industrial-practice.html) · [19. Outlook](https://complexsystemsintelligence.github.io/soft-sensors/chapters/19-outlook.html) |
| Appendices | [A. pysoftsensor](https://complexsystemsintelligence.github.io/soft-sensors/appendices/a-pysoftsensor.html) · [B. The running cases](https://complexsystemsintelligence.github.io/soft-sensors/appendices/b-running-cases.html) · [C. Mathematical summary](https://complexsystemsintelligence.github.io/soft-sensors/appendices/c-mathematics.html) · [D. Glossary](https://complexsystemsintelligence.github.io/soft-sensors/appendices/d-glossary.html) |

Every chapter starts with a short roadmap and learning outcomes, and ends with a method summary, sample
prompts for an AI assistant, review questions, exercises and further reading.

## Running the examples

**In Colab** (no installation): the badges in [notebooks/](notebooks/README.md) open the notebook of a
chapter; its first cell installs `pysoftsensor`.

**On your own computer** (Python ≥ 3.10):

```bash
git clone https://github.com/ComplexSystemsIntelligence/soft-sensors.git
cd soft-sensors
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

```python
import pysoftsensor as pss
column = pss.datasets.make_column()          # process, laboratory, analyser, truth, events
dev, ops = column.split("2026-05-01")
sensor = pss.SoftSensor(pss.models.PLSRegressor(), ["T_tray6", "T_tray12", "T_bottom", "P_top"],
                        window="30min").fit(dev.process, dev.lab)
pss.simulate_operation(sensor, ops.process, ops.lab, adapt="bias").summary(ops.truth.C4_bottom)
```

## Repository structure

```
_quarto.yml               configuration of the book (Quarto book: HTML, PDF, EPUB)
index.qmd                 preface
chapters/                 source of the 19 chapters (Quarto Markdown + Python)
appendices/               source of Appendices A–D
references.bib            bibliography (BibTeX)
figures/tikz/             source of the TikZ figures; figures/build/: compiled PDF and SVG
apps/                     interactive apps running in the browser (HTML + JavaScript)
notebooks/                Colab notebooks (generated from the chapters)
scripts/                  figure compilation, notebook generation and testing, release helper
teaching/                 self-check quizzes, question banks and the slide generator
_extensions/pannon/       design of the textbook series (SCSS, LaTeX header, TikZ style, Lua filters)
_freeze/                  results of the executed chapter code (cache)
.github/workflows/        automatic build of the book and test of the notebooks
```

## Building the book

Requirements: Python ≥ 3.10 with `requirements.txt`, [Quarto](https://quarto.org) ≥ 1.6, XeLaTeX
(TeX Live) and `pdftocairo` (poppler-utils). The fonts (IBM Plex, Raleway) are included.

```bash
python scripts/build_figures.py          # TikZ figures (only the changed ones)
python scripts/make_notebooks.py         # Colab notebooks from the chapters
quarto render                            # HTML + PDF + EPUB into _book/
python scripts/test_notebooks.py         # test that the notebooks execute
python teaching/generator/build.py quiz  # self-check quizzes from the question banks
```

## Publishing and archiving

After every push to `main`, the [`publish.yml`](.github/workflows/publish.yml) workflow builds the book
and publishes it on GitHub Pages; [`notebooks.yml`](.github/workflows/notebooks.yml) tests the notebooks.
Releases are archived by the Zenodo–GitHub integration, which assigns a DOI; the archive metadata are in
[`.zenodo.json`](.zenodo.json).

## Licence

The text, figures and tables are licensed under [CC BY 4.0](LICENSE); the program code (chapter code,
notebooks, apps, scripts) under the [MIT licence](LICENSE-CODE). The University of Pannonia logos are not
covered by these licences.

Supported by the National Research, Development and Innovation Office of Hungary (NKFIH), grant
OTKA K 143482.

## Citation

```bibtex
@book{abonyi2026softsensors,
  author    = {Abonyi, J{\'a}nos and Kummer, Alex and Hanzelik, P{\'a}l P{\'e}ter},
  title     = {Soft Sensors in Practice: A Lifecycle Methodology with Python},
  publisher = {University of Pannonia},
  address   = {Veszpr{\'e}m},
  year      = {2026},
  url       = {https://complexsystemsintelligence.github.io/soft-sensors/}
}
```
