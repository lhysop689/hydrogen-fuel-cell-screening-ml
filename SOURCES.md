# Image sources & references

The SEM images in this project are **cropped from figures in published papers** — they are not
proprietary data from the industry partner. Each image's filename begins with a short source tag in
square brackets (e.g. `[CCM]`) identifying the paper it came from; performance labels (`high` / `low`
current density) are taken from the electrochemical results reported in that paper.

## Redistribution

Only images published under an **open-access CC BY licence are redistributed in this repository** —
`ATO` and `DoubleCL` (training set) and the `LM` demo image — and are used with attribution. The
`CCM` (*ACS Catalysis*, © ACS) and `ULTRA` (*Journal of Power Sources*, © Elsevier) images are all
rights reserved and are **not included**; download them from the DOIs below to reproduce the full
pipeline (see [`data/raw/README.md`](data/raw/README.md)). Numeric outputs — the feature table, trained
model and results — were computed from the complete 12-image set and are unaffected.

Full reference PDFs are kept locally under `references/` but are **not redistributed**; they are cited
below with DOIs instead.

## Training-set image sources

| Tag | Images | Licence | In repo | Reference |
|---|---|---|:--:|---|
| `ATO` | 2 | *Scientific Reports* — CC BY 4.0 | ✅ | Tsai, D.-C., Kuo, B.-H., Chen, H.-P., Chen, E.-C., & Shieu, F.-S. (2023). *Enhanced performance of proton exchange membrane fuel cells by Pt/carbon/antimony-doped tin dioxide triple-junction catalyst.* **Scientific Reports, 13**, 23076. https://doi.org/10.1038/s41598-023-50080-w |
| `DoubleCL` | 1 | *RSC Advances* — CC BY | ✅ | Dao, D. V., Adilbish, G., Le, T. D., Lee, I.-H., & Yu, Y.-T. (2019). *Triple phase boundary and power density enhancement in PEMFCs of a Pt/C electrode with double catalyst layers.* **RSC Advances, 9.** https://doi.org/10.1039/c9ra01741k |
| `CCM` | 8 | *ACS Catalysis* — © ACS | ❌ | Strandberg, L., Shokhen, V., Skoglundh, M., & Wickman, B. (2024). *Carbon Support Corrosion in PEMFCs Followed by Identical Location Electron Microscopy.* **ACS Catalysis, 14**, 8494–8504. https://doi.org/10.1021/acscatal.4c00417 |
| `ULTRA` | 1 | *J. Power Sources* — © Elsevier | ❌ | Yakovlev, Y. V., Lobko, Y. V., Gamón Rodríguez, M., Darabut, A. M., Blanco Redondo, L., Kalabis, D., & Matolínová, I. (2025). *Investigation of fuel cell behavior with different catalyst loadings at varying humidities and temperatures.* **Journal of Power Sources**, 238804. https://doi.org/10.1016/j.jpowsour.2025.238804 |

## Held-out demo image (Notebook 2 prediction)

| Tag | Images | Licence | In repo | Reference |
|---|---|---|:--:|---|
| `LM` | 1 | *Scientific Reports* — CC BY 4.0 | ✅ | Daio, T., Staykov, A., Guo, L., Liu, J., Tanaka, M., Lyth, S. M., & Sasaki, K. (2015). *Lattice Strain Mapping of Platinum Nanoparticles on Carbon and SnO₂ Supports.* **Scientific Reports, 5**, 13126. https://doi.org/10.1038/srep13126 |

## Background reading (methodology, not image sources)

- Kim, H., Han, J., & Han, T. Y.-J. (2020). *Machine vision-driven automatic recognition of particle
  size and morphology in SEM images.* **Nanoscale, 12**, 19461–19469. https://doi.org/10.1039/d0nr04140h
  — informed the morphological feature-extraction approach.
- Zhao, J., Liu, H., & Li, X. (2023). *Structure, Property, and Performance of Catalyst Layers in
  Proton Exchange Membrane Fuel Cells.* **Electrochemical Energy Reviews, 6**, 13.
  https://doi.org/10.1007/s41918-022-00175-1 — background on catalyst-layer structure–property links.

---

Licence notes reflect the publishing journal's standard terms and are provided in good faith. If you
are a rights holder and would like an image removed, please open an issue.
