# SEM → Performance: a morphology-based screening pipeline for Pt/C fuel-cell catalysts

Predicting whether a **platinum-on-carbon (Pt/C)** catalyst is a *high* or *low* current-density
performer **directly from an SEM image** of its surface — no electrochemical testing required.

This repository contains the **semi-automated pipeline**: the scientifically rigorous half of a
larger industry-partnered project on hydrogen fuel-cell catalyst screening. It standardises
heterogeneous SEM images to a common physical scale, extracts morphological features through a
human-validated detection workflow, and classifies performance with a Random Forest.

> **Headline result:** on 16 pooled, physically-standardised images, Leave-One-Out cross-validation
> gives **F1 = 0.76** and **AUC-ROC = 0.65** (accuracy 0.69 vs a 0.63 majority-class baseline).

---

## Why this matters

Evaluating Pt/C catalyst performance normally requires electrochemical testing — slow,
equipment-intensive, and hard to scale for batch screening. The hypothesis here is that the
**surface morphology** visible in an SEM image (size, shape, clustering and spacing of Pt particles
and agglomerates on the carbon support) carries information that correlates with electrochemical
performance. If so, image analysis becomes a fast, non-destructive first-pass screen.

The dataset is assembled from **SEM figures in published literature**, each with a known
high/low performance label at 0.6 V operating conditions. Because the images come from different
papers, microscopes and magnifications, the central engineering challenge — and the core
contribution of this pipeline — is making them **directly comparable** before any feature is measured.

---

## Pipeline at a glance

Two Jupyter notebooks, run in order:

| Notebook | Role |
|---|---|
| [`1_preprocessing_feature_extraction.ipynb`](notebooks/1_preprocessing_feature_extraction.ipynb) | Scale-bar parsing → physical-window cropping & augmentation → preprocessing → **human-validated** Pt-particle / cluster / pore detection → 6 morphological features → `summary_features.csv` |
| [`2_ml_classification.ipynb`](notebooks/2_ml_classification.ipynb) | Feature review → Random Forest with Leave-One-Out CV → metrics, ROC, feature importance → prediction on new images |

### 1 · Physical-window standardisation & cropping

Each filename encodes its scale bar (physical length in nm, pixel length, and length as a fraction of
image width). From these the pipeline computes **nm-per-pixel** for every image, crops a fixed
**300 nm × 300 nm physical window**, and resizes to **512 × 512 px** — so one pixel represents the
**same real-world length across the entire dataset**, regardless of the original magnification.
Wider images are augmented into multiple spatial crops (left / centre / right) to enlarge the
effective dataset.

![Crop strategy](docs/figures/crop_strategy.png)

### 2 · Human-validated feature extraction

Detection is **semi-automated**: the notebook proposes Pt particles, Pt clusters and pores on each
crop, displays them with numbered labels, and asks the reviewer to confirm which detections are
physically meaningful. Every decision is written to `outputs/validation_record.json`, so the review
can be **paused and resumed across sessions** without repeating completed work. The ledger below is
rendered directly from that record.

![Human validation ledger](docs/figures/validation_ledger.png)

From the confirmed detections, **six morphological features** are computed per crop:

1. Pt particle density
2. Pt area fraction
3. Pore area fraction
4. Mean cluster aspect ratio
5. Centroid spacing variance
6. Mean edge-to-edge cluster distance

Features were chosen from a combination of literature grounding in catalyst morphology and empirical
class-separation scores measured on this dataset. Crops from the same source image are **averaged
before training** to reduce pseudo-replication.

### 3 · Classification & results

A **Random Forest** with **Leave-One-Out cross-validation** was chosen for small, heterogeneous data:
it resists overfitting, captures non-linear feature interactions, and exposes interpretable feature
importances.

![Performance summary](docs/figures/performance_summary.png)

Pt-related features (particle density, area fraction) and inter-cluster spacing carry most of the
signal — consistent with the physical intuition that Pt dispersion and agglomeration drive
electrochemically active surface area.

---

## Repository structure

```
.
├── notebooks/
│   ├── 1_preprocessing_feature_extraction.ipynb
│   └── 2_ml_classification.ipynb
├── data/
│   ├── raw/          # 12 source SEM images (literature; see SOURCES.md)
│   └── test/         # drop a new image here to predict on it
├── outputs/
│   ├── summary_features.csv       # feature table produced by Notebook 1
│   ├── validation_record.json     # human validation decisions (resumable)
│   ├── crops/                     # standardised 300 nm crops
│   ├── validation/                # per-crop detection review summaries
│   └── ml/                        # ROC, feature importance, distributions, trained model
├── docs/figures/     # figures used in this README
├── requirements.txt
└── SOURCES.md        # image attribution
```

## Filename convention

The pipeline reads all metadata from the filename — no manual scale entry:

```
[Source] PtC_<index>_<high|low>_<scaleNm>nm_<barPx>px_<barFrac>f.png
         └ paper tag   └ label          └ scale-bar length, pixel length, and fraction of image width
```

Example: `[CCM] PtC_10_low_100nm_70.67px_0.0559f.png` → CCM source, low performer, 100 nm scale bar
that is 70.67 px long and spans 5.59 % of the image width.

## Running it

Tested with Python ≥ 3.9 (Anaconda). Install dependencies and launch Jupyter:

```bash
pip install -r requirements.txt
jupyter lab        # or: jupyter notebook
```

Run **Notebook 1** top to bottom. It is interactive by design: at each detection step, respond in the
input box (`all`, a list like `1,3,5`, `none`, `exclude`, or `ok`/`reject` for pores). Because
`outputs/validation_record.json` is already included, the notebook will **load the recorded decisions
instead of re-prompting**, and reproduce `summary_features.csv` as-is.

Then run **Notebook 2**. To reproduce the reported result exactly, at the two interactive prompts enter:

- **Sample exclusions:** `12,15,16,20`  (drops one redundant crop and three low-quality crops)
- **Retain features:** `2,1,6,3,5,4`  (the six features above; `pt_particle_size` and the composite
  score are dropped for weak separation)

To classify a **new image**, place it in `data/test/` following the filename convention, set its name
in the final cell of Notebook 2, and run — the image is pushed through the identical preprocessing and
the trained model returns HIGH/LOW with a probability.

---

## Scope, dataset notes & limitations

- **What's here:** the semi-automated pipeline only. The wider project also included a separate
  deployment-oriented "fully automated" variant (narrower magnification range, single proxy feature,
  Telegram-bot front-end); that is **not** part of this repository.
- **Own-capture experiment:** SEM images were also captured in-house on a lab scope to try to improve
  data quality. Adding them did **not** improve results over the literature-sourced set, so the final
  model reported here uses the literature images only.
- **Limitations:** performance is bounded mainly by (i) inconsistent imaging conditions across
  literature sources and (ii) the small dataset (16 pooled images), rather than by the morphological
  approach itself. Treat the model as a proof-of-concept screen, not a calibrated instrument.

## Attribution

The SEM images in `data/raw/` are extracted from figures in published literature and are included here
for academic, non-commercial reproducibility. See [SOURCES.md](SOURCES.md). If you are a rights holder
and would like an image removed, please open an issue.
