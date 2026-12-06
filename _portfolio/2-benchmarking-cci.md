---
title: "Benchmarking Cell–Cell Interaction Tools for Spatial Transcriptomics"
excerpt: "Code and analysis workflows for our <em>Genome Biology</em> (2026) benchmark of methods that infer cell–cell interactions from spatially resolved transcriptomics.<br/><span class='badges'><a href='https://doi.org/10.1186/s13059-026-04063-5'><img src='https://img.shields.io/badge/Genome%20Biology-2026-0a7bbc' alt='Genome Biology 2026'></a> <a href='https://benchmarking-cci.readthedocs.io/en/latest/'><img src='https://readthedocs.org/projects/benchmarking-cci/badge/?version=latest' alt='Documentation'></a> <a href='https://github.com/LitingKu/Benchmarking-CCI/stargazers'><img src='https://img.shields.io/github/stars/LitingKu/Benchmarking-CCI?style=social' alt='GitHub stars'></a></span><br/><img src='/images/projects/benchmark-thumb.jpg'>"
collection: portfolio
kind: software
---

<style>.badges img{display:inline-block;margin:0 4px 4px 0;vertical-align:middle;}</style>
<p class="badges"><a href="https://doi.org/10.1186/s13059-026-04063-5"><img src="https://img.shields.io/badge/Genome%20Biology-2026-0a7bbc" alt="Genome Biology 2026"></a> <a href="https://benchmarking-cci.readthedocs.io/en/latest/"><img src="https://readthedocs.org/projects/benchmarking-cci/badge/?version=latest" alt="Documentation"></a> <a href="https://github.com/LitingKu/Benchmarking-CCI/stargazers"><img src="https://img.shields.io/github/stars/LitingKu/Benchmarking-CCI?style=social" alt="GitHub stars"></a></p>

<a href="https://github.com/LitingKu/Benchmarking-CCI" target="_blank">Code on GitHub</a> · <a href="https://benchmarking-cci.readthedocs.io/en/latest/index.html" target="_blank">Documentation</a> · <a href="https://doi.org/10.1186/s13059-026-04063-5" target="_blank">Paper</a>

This repository contains the source code and analysis workflows used to benchmark computational methods for inferring cell–cell interactions from spatially resolved transcriptomics data.

We compared spatial cell–cell interaction tools, including CellPhoneDB v3, CellChat v2, SpaTalk, SpatialDM, COMMOT, SCOTIA, NicheDE, SpaCCI and CellNEST, on simulated single-cell and spot-level data and on real 10x Visium, Stereo-seq and Xenium 5K datasets. We evaluated each tool's spatial range, accuracy (precision, recall, F1, specificity), agreement with other tools, and pathway-level results.

<img src="/images/projects/benchmark-overview.jpg" alt="Overview of the benchmarking study design">

<span style="font-size:0.85em;color:#7a7a7a;">Figure 1: study overview, from Ku et al., <em>Genome Biology</em> (2026).</span>

**Citation**

Ku, L-T., Bernard, V., Min, J., Yuan, Y., Koay, E. J., Maitra, A., Li, L. and Li, Z. Benchmarking tools for deciphering cellular crosstalk in spatially-resolved transcriptomics. *Genome Biology* 27, 163 (2026). <https://doi.org/10.1186/s13059-026-04063-5>
