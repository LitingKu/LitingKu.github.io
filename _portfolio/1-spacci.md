---
title: "SpaCCI: Spatially Aware Cell–Cell Interaction Analysis"
excerpt: "An R package for detecting ligand–receptor-mediated cell–cell interactions in spatial transcriptomics at local, regional and global scales, especially for spot-level spatial transcriptomics such as 10X Visium.<br/><span class='badges'><a href='https://CRAN.R-project.org/package=SpaCCI'><img src='https://cranlogs.r-pkg.org/badges/grand-total/SpaCCI' alt='CRAN downloads (total)'></a> <a href='https://CRAN.R-project.org/package=SpaCCI'><img src='https://www.r-pkg.org/badges/version/SpaCCI' alt='CRAN version'></a> <a href='https://github.com/LitingKu/SpaCCI/stargazers'><img src='https://img.shields.io/github/stars/LitingKu/SpaCCI?style=social' alt='GitHub stars'></a></span><br/><img src='/images/projects/spacci-diagram.jpg'>"
collection: portfolio
kind: software
---

<style>.badges img{display:inline-block;margin:0 4px 4px 0;vertical-align:middle;}</style>
<p class="badges"><a href="https://CRAN.R-project.org/package=SpaCCI"><img src="https://cranlogs.r-pkg.org/badges/grand-total/SpaCCI" alt="CRAN downloads (total)"></a> <a href="https://CRAN.R-project.org/package=SpaCCI"><img src="https://www.r-pkg.org/badges/version/SpaCCI" alt="CRAN version"></a> <a href="https://github.com/LitingKu/SpaCCI/stargazers"><img src="https://img.shields.io/github/stars/LitingKu/SpaCCI?style=social" alt="GitHub stars"></a></p>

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
