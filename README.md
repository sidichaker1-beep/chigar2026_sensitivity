```markdown
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20511166.svg)](https://doi.org/10.5281/zenodo.20511166)

# A Pre-Registered Framework for Composite Sensitivity Analysis Under Explicit Null Models

**Author:** Hicham Chigar  
**Status:** Submitted to *JGR: Atmospheres* (AGU), 2026  
**License:** CC BY 4.0  
**DOI:** [10.5281/zenodo.20511166](https://doi.org/10.5281/zenodo.20511166)

---

## Overview

This repository contains the complete manuscript source and figures for:

> Chigar, H. (2026). *A Pre-Registered Framework for Composite Sensitivity Analysis Under Explicit Null Models: An Illustrative Cross-Domain Case Study.* Submitted to *Journal of Geophysical Research: Atmospheres.*

The paper presents a **pre-registered composite sensitivity framework** for exploratory statistical analysis of pre-specified cross-domain correspondences. All results are conditional on the stated null models and mapping assumptions; no causal or physical inference is claimed.

**Zenodo Archive (Version 3.0):**  
[https://doi.org/10.5281/zenodo.20511166](https://doi.org/10.5281/zenodo.20511166)

---

## Repository Structure

```

chigar2026_sensitivity/
├── manuscript/
│   ├── main.tex
│   ├── references.bib
│   └── figures/
│       ├── fig1_grb_lightcurve.png
│       ├── fig2_solar_corona.png
│       ├── fig3_stratosphere.png
│       ├── fig4_superluminal.png
│       ├── fig5_sonogram.png
│       ├── fig6_lunar_perception.png
│       ├── fig7_repeating_grb.png
│       ├── fig8_lockdown_test.png
│       └── fig9_surrogate_results.png
├── README.md
├── LICENSE
├── CITATION.cff
└── .gitignore

```

---

## Compilation

### Overleaf
1. Upload the entire `manuscript/` folder while preserving the directory structure.
2. Set the compiler to **pdfLaTeX**.
3. Compile twice to resolve citations and references.

### Local (pdfLaTeX + BibTeX)
```bash
cd manuscript
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Requirements

· geometry, graphicx, amsmath, amssymb, booktabs, apacite, setspace, fancyhdr, xcolor, colortbl, enumitem, caption, hyperref
· All packages are available through standard TeX Live and MiKTeX distributions.

---

Data Availability

All observational datasets used in the study are publicly available:

Dataset Source
Fermi/GBM https://fermi.gsfc.nasa.gov/
NASA SDO/AIA https://sdo.gsfc.nasa.gov/
MERRA-2 https://gmao.gsfc.nasa.gov/reanalysis/MERRA-2/
NASA Open Data Portal https://data.nasa.gov/

The historical text used for hypothesis extraction is archived at:
https://nasser-alyamani.org/showthread.php?p=485327 (accessed 2025-05-14)
No endorsement of content is implied.

Supplementary null model specifications (null_specifications.csv) are described in the manuscript and may be obtained from the author.

---

Key Methodological Constraints

· All nine hypotheses were pre-registered before data access
· All reported values are conditional on stated null models and mapping rules
· No causal, predictive, or physical inference is claimed
· Bonferroni correction applied: α_corr = 0.05 / 9 = 0.0056
· Domains are treated as statistically independent systems
· The manuscript is intended as a methodological contribution rather than evidence for any physical anomaly

---

Zenodo Record

Current archived release (Version 3.0):
DOI: 10.5281/zenodo.20511166

Citation:

```
Chigar, H. (2026). A Pre-Registered Framework for Composite Sensitivity Analysis Under Explicit Null Models. Zenodo. https://doi.org/10.5281/zenodo.20511166
```

---

Citation

See CITATION.cff for machine-readable citation metadata.

Plain-text citation:

```text
Chigar, H. (2026). A Pre-Registered Framework for Composite Sensitivity Analysis Under Explicit Null Models. Zenodo. https://doi.org/10.5281/zenodo.20511166
```

BibTeX:

```bibtex
@misc{chigar2026framework,
  author       = {Chigar, Hicham},
  title        = {A Pre-Registered Framework for Composite Sensitivity Analysis Under Explicit Null Models},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {3.0},
  doi          = {10.5281/zenodo.20511166},
  url          = {https://doi.org/10.5281/zenodo.20511166}
}
```

---

License

This work is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

https://creativecommons.org/licenses/by/4.0/

You are free to share and adapt the material provided appropriate attribution is given to the author.
