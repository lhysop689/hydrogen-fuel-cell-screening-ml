# Training images

The study used **12 Pt/C SEM images** from five papers. Only the images under an **open-access
CC BY licence** are redistributed here; the rest are omitted for copyright and must be downloaded from
the source papers (see [`../../SOURCES.md`](../../SOURCES.md) for full citations and DOIs).

### Included (open-access, CC BY — free to redistribute with attribution)

| Source | Images | Licence |
|---|---|---|
| `ATO` | 2 | *Scientific Reports* — CC BY 4.0 |
| `DoubleCL` | 1 | *RSC Advances* — CC BY |

(The held-out demo image in [`../test/`](../test) — `LM`, *Scientific Reports*, CC BY 4.0 — is included
for the same reason.)

### Not included (all rights reserved — download from the cited papers)

| Source | Images | Publisher |
|---|---|---|
| `CCM` | 8 | *ACS Catalysis* (© ACS) |
| `ULTRA` | 1 | *Journal of Power Sources* (© Elsevier) |

To reproduce the full pipeline, obtain these figures from their DOIs and save them here using the
filename convention in the main [`../../README.md`](../../README.md), e.g.
`[CCM] PtC_10_low_100nm_70.67px_0.0559f.png`.

The trained model, feature table (`outputs/summary_features.csv`) and results in this repository were
computed from the **complete 12-image set** — those derived numeric outputs are unaffected by the
images omitted here.
