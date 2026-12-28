<h1 align="center">SENA<br><sub>Scalable and efficient nuclei analysis with selectable semantic and spatial computation</sub></h1>

<p align="center">
  <a href="https://jae-hoon-jeong.github.io/">Jaehoon Jeong</a><sup>1</sup> ·
  <a href="https://medicalai.postech.ac.kr/members/principal-investigator">Sang Hyun Park</a><sup>2,*</sup>
  <br>
  <sup>1</sup>DGIST &nbsp;&nbsp; <sup>2</sup>POSTECH &nbsp;&nbsp; <sup>*</sup>Corresponding author
</p>

<p align="center">
  <a href="https://jae-hoon-jeong.github.io/projects/SENA/"><img src="https://img.shields.io/badge/Project-Page-7254c8?style=for-the-badge" alt="Project page"></a>
  <a href="https://jae-hoon-jeong.github.io/projects/SENA/#demo"><img src="https://img.shields.io/badge/Demo-Whole--slide_viewer-337f78?style=for-the-badge" alt="Whole-slide demo viewer"></a>
  <a href="#release-status"><img src="https://img.shields.io/badge/Paper-Coming_Soon-8a919c?style=for-the-badge" alt="Paper: coming soon"></a>
  <a href="#release-status"><img src="https://img.shields.io/badge/Model_Weights-Coming_Soon-8a919c?style=for-the-badge" alt="Model weights: coming soon"></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#inference-modes">Inference Modes</a> ·
  <a href="#release-status">Release Status</a> ·
  <a href="#citation">Citation</a> ·
  <a href="#contact">Contact</a>
</p>

## Overview

SENA detects, types, and outlines nuclei in H&E-stained whole-slide images.
A lightweight base model performs all three tasks. Two optional refinements can
be switched on at inference, independently and without retraining: a semantic
refinement for nucleus type and a spatial refinement for nucleus boundaries.
Users can therefore choose the computation that their analysis needs.

<p align="center">
  <img src="assets/sena_overview.svg" width="1000" alt="SENA overview: a lightweight base model followed by optional semantic and spatial refinement, giving the Eff, Cls, Seg, and Full modes">
</p>

## Inference modes

All four modes come from one trained model.

| Mode | Semantic refinement | Spatial refinement | Added computation | Typical use |
|---|:---:|:---:|---|---|
| **Eff** | – | – | None | Lowest compute |
| **Cls** | ✓ | – | Foundation-model forward pass | Nucleus type matters most |
| **Seg** | – | ✓ | Local spatial refiner | Nucleus boundary matters most |
| **Full** | ✓ | ✓ | Both | Both matter |

The [demo viewer](https://jae-hoon-jeong.github.io/projects/SENA/#demo) shows
the predictions of each mode on whole-slide images.

## Release status

**The code and model weights have not been released yet.** This repository
currently contains only this README and the overview figure.

| Item | Status |
|---|---|
| Project page and demo viewer | [Available](https://jae-hoon-jeong.github.io/projects/SENA/) (draft) |
| Paper | Manuscript in preparation |
| Inference code | Coming soon |
| Training and evaluation code | Coming soon |
| Model weights | Coming soon |
| License | To be specified with the code release |

SENA is a research project and is not intended for clinical or diagnostic use.

## Citation

Citation information will be added when the paper is available.

## Contact

For questions, please [open an issue](https://github.com/Jae-Hoon-Jeong/SENA/issues).
