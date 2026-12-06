---
title: "SpaCCI: Spatially Aware Cell–Cell Interaction Analysis"
excerpt: "An R package for detecting ligand–receptor-mediated cell–cell interactions in spatial transcriptomics at local, regional and global scales.<br/><img src='/images/projects/spacci-diagram.jpg'>"
collection: portfolio
kind: software
---

<a href="https://github.com/LitingKu/SpaCCI" target="_blank">Code on GitHub</a> · <a href="https://litingku.github.io/SpaCCI/" target="_blank">Documentation &amp; tutorials</a> · <a href="https://doi.org/10.1101/2025.06.20.660757" target="_blank">Related paper (bioRxiv)</a>

SpaCCI was developed for, and applied in, <em>A spatial atlas of chemoradiation therapy in pancreatic cancer identifies cellular and microenvironmental determinants of persister populations</em> (Bernard*, Ku* et al., bioRxiv 2025).

SpaCCI infers cell–cell interactions from spatial transcriptomics data (e.g. 10x Visium). It:

- **Uses spatial information:** it accounts for how close cells are and where cell types sit in the tissue.
- **Handles mixed spots:** it estimates cell-type-specific expression in each spot with non-negative least squares, using cell-type proportions.
- **Works at three scales:** local, regional and global, borrowing information from neighboring spots.
- **Combines ligand–receptor databases:** CellChat, CellPhoneDB, Cellinker, ICELLNET and ConnectomeDB, for human and mouse.

**Install**

```r
install.packages("SpaCCI")                  # from CRAN
# or the development version:
devtools::install_github("LitingKu/SpaCCI")
```

<img src="/images/projects/spacci-diagram.jpg" alt="SpaCCI method overview">
