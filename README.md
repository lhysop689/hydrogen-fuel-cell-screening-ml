# Accelerated Catalyst Screening for Fuel Cells Using SEM and Machine Learning

This project was developed in collaboration with **Sydrogen Energy**, an industry partner working on
hydrogen fuel cell technology. It addresses a practical problem: evaluating the performance of
**platinum-on-carbon (Pt/C)** catalysts — a critical component of proton exchange membrane fuel cells
— traditionally requires electrochemical testing, which is time-consuming, equipment-intensive, and
not easily scalable for batch screening. The pipeline instead takes an SEM image of the catalyst
surface and outputs a binary **high / low current-density** classification at 0.6 V, offering a faster,
non-destructive screening tool.

This repository contains my contribution to the project: the **semi-automated pipeline**, the
scientifically rigorous variant. It applies physical standardisation to make SEM images from different
papers, microscopes, and magnifications directly comparable, extracts morphological features through a
human-validated detection process, and feeds them into a Random Forest classifier.

> **Note on data & scope.** The SEM images are cropped from figures in published papers — not
> proprietary Sydrogen data (no matched image/performance data was available). Only the
> **open-access (CC BY) images are redistributed here**; the ACS- and Elsevier-licensed images are
> omitted and must be fetched from their DOIs (see [`SOURCES.md`](SOURCES.md) and
> [`data/raw/README.md`](data/raw/README.md)). This repository covers the semi-automated pipeline only;
> a separate deployment-ready "fully automated" variant (narrower magnification range, a single
> simulation-derived proxy parameter, Telegram-bot front-end) is not included. Please treat it as a
> portfolio snapshot.

---

## Problem

Evaluating Pt/C catalyst performance traditionally requires electrochemical testing —
time-consuming, equipment-intensive and not easily scalable for batch screening. The core hypothesis
is that the **surface morphology** of a Pt/C catalyst visible in an SEM image — the size, shape,
clustering and proximity of platinum particles and agglomerates on the carbon support — differs
systematically between high- and low-performing catalysts, and can be quantified from images alone.

Because no proprietary images with matched performance data were available, the dataset was assembled
from published literature: **12 Pt/C SEM images** with known high/low labels at 0.6 V, captured under
heterogeneous imaging conditions and magnifications. As the set is small, it is expanded through
**spatial cropping** — wider images are split into left / centre / right crops — to inflate the
effective training set to **16 standardised crops** fed to the model.

## Approach

Two Jupyter notebooks, run in order:

1. **Standardisation & feature extraction** — parse each scale bar to nm-per-pixel, crop a fixed
   300 nm physical window resized to 512×512 px (augmenting wide images into multiple spatial crops),
   then extract six morphological features — *Pt particle density, Pt area fraction, pore area
   fraction, mean cluster aspect ratio, centroid spacing variance, mean edge-to-edge cluster distance*
   — through a human-validated particle / cluster / pore detection workflow. Every reviewer decision is
   logged to `validation_record.json`, so the review is resumable across sessions.
   → [`notebooks/1_preprocessing_feature_extraction.ipynb`](notebooks/1_preprocessing_feature_extraction.ipynb)
2. **Classification** — Random Forest with Leave-One-Out cross-validation (suited to small,
   heterogeneous data), plus prediction on new images.
   → [`notebooks/2_ml_classification.ipynb`](notebooks/2_ml_classification.ipynb)

## Selected results

**Physical-window standardisation & spatial-crop augmentation**

Each image is cropped to a fixed 300 nm window and resized to 512×512 px so one pixel represents the
same real distance everywhere — the key step that makes cross-image comparison valid.

![Single crop](docs/figures/crop_single.png)

*Narrow image → one centre crop. Orange = the 255 px crop box; green = the 300 nm physical window that
becomes the standardised 512×512 crop.*

Wider images are augmented into multiple spatial crops — split into left / centre / right windows, each
processed into its own standardised sample — to enlarge the small dataset.

**Classification performance** (Random Forest, Leave-One-Out CV, 16 crops)

![Performance](docs/figures/performance_summary.png)

| Metric | Value |
|---|:---:|
| F1 (primary) | **0.76** |
| AUC-ROC | 0.65 |
| Accuracy | 0.69 *(majority baseline 0.63)* |

**Key finding:** Pt-dispersion features (particle density, area fraction) and inter-cluster spacing
carry most of the signal — consistent with the physics, where Pt dispersion and agglomeration drive
electrochemically active surface area. Performance is bounded mainly by inconsistent imaging across
sources and the small dataset, not by the morphological approach itself.

**Prediction on a new image**

Notebook 2 pushes any new image through the identical pipeline and returns HIGH/LOW with a probability
— shown here on the held-out `[LM]` image.

![End-to-end prediction](docs/figures/prediction_workflow.png)

## Repository layout

```
notebooks/
  1_preprocessing_feature_extraction.ipynb   # scale-bar → crop/augment → human-validated features → CSV
  2_ml_classification.ipynb                   # Random Forest + LOOCV → metrics; predict on new images
data/
  raw/            # open-access (CC BY) training images; restricted ones omitted — see data/raw/README.md
  test/           # bundled [LM] demo image (drop your own here to predict)
outputs/
  summary_features.csv     # feature table from Notebook 1
  validation_record.json   # human validation decisions (resumable)
  ml/                      # ROC, feature importance, distributions, trained model + scaler
docs/figures/     # figures shown above
references/       # source papers (PDFs kept local; cited in SOURCES.md)
```

Standardised crops and per-crop validation summaries are regenerated by Notebook 1 and are git-ignored.

## Filename convention

All metadata is read from the filename — no manual scale entry:

```
[Source] PtC_<index>_<high|low>_<scaleNm>nm_<barPx>px_<barFrac>f.png
```

e.g. `[CCM] PtC_10_low_100nm_70.67px_0.0559f.png` → CCM source, low performer, 100 nm scale bar that is
70.67 px long and spans 5.59 % of the image width.

## Running it

```bash
pip install -r requirements.txt
jupyter lab      # or: jupyter notebook
```

**Notebook 1** is interactive by design (respond `all` / `1,3,5` / `none` / `exclude`, or `ok`/`reject`
for pores). Because `validation_record.json` ships with the repo, it **loads the recorded decisions
instead of re-prompting** and reproduces `summary_features.csv` as-is.

**Notebook 2** — to reproduce the reported result, enter at the two prompts: sample exclusions
`12,15,16,20`, then retain features `2,1,6,3,5,4`. To predict on a new image, drop it in `data/test/`
using the filename convention above and set its name in the last cell.

## Author

**Lee Hui Yu, Sophia** — semi-automated pipeline for an industry project (MS3015) with Sydrogen Energy.

## Licensing

No license is granted at this time. Code and figures are shared for portfolio review only; the SEM
images remain © their respective publishers and are used for non-commercial academic reproducibility
(see [`SOURCES.md`](SOURCES.md)).
