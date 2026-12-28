<h1 align="center">TENAT<br><sub>Task-adaptive and efficient nuclei analysis beyond conventional trade-offs</sub></h1>

<p align="center">
  <a href="https://jae-hoon-jeong.github.io/">Jaehoon Jeong</a><sup>1</sup> ·
  <a href="https://medicalai.postech.ac.kr/members/principal-investigator">Sang Hyun Park</a><sup>2,*</sup>
  <br>
  <sup>1</sup>DGIST &nbsp;&nbsp; <sup>2</sup>POSTECH &nbsp;&nbsp; <sup>*</sup>Corresponding author
</p>

<p align="center">
  <a href="https://jae-hoon-jeong.github.io/projects/TENAT/"><img src="https://img.shields.io/badge/Project-Page-7254c8?style=for-the-badge" alt="Project page"></a>
  <a href="https://jae-hoon-jeong.github.io/projects/TENAT/#demo"><img src="https://img.shields.io/badge/Demo-Whole--slide_viewer-337f78?style=for-the-badge" alt="Whole-slide demo viewer"></a>
  <a href="#release-status"><img src="https://img.shields.io/badge/Paper-Coming_Soon-8a919c?style=for-the-badge" alt="Paper: coming soon"></a>
  <a href="#release-status"><img src="https://img.shields.io/badge/Model_Weights-Coming_Soon-8a919c?style=for-the-badge" alt="Model weights: coming soon"></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#inference-modes">Inference Modes</a> ·
  <a href="#models-and-data">Models &amp; Data</a> ·
  <a href="#setup">Setup</a> ·
  <a href="#inference">Inference</a> ·
  <a href="#training">Training</a> ·
  <a href="#evaluation">Evaluation</a>
  <br>
  <a href="#reported-results">Results</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="#release-status">Release Status</a> ·
  <a href="#citation">Citation</a>
</p>

## Overview

TENAT detects, types, and outlines nuclei in H&E-stained whole-slide images.
A lightweight base model performs all three tasks. Two optional refinements can
be switched on at inference, independently and without retraining: a semantic
refinement for nucleus type and a spatial refinement for nucleus boundaries.
Users can therefore choose the computation that their analysis needs.

<p align="center">
  <img src="assets/tenat_overview.png" width="850" alt="Overview of TENAT. (a) Conventional nuclei analysis fixes the trade-off between accuracy and cost at the model level. (b) TENAT runs a lightweight base model and lets classification refinement and boundary refinement be selected independently, giving the Eff, Cls, Seg, and Full modes.">
</p>

## Inference modes

All four modes come from one trained model.

| Mode | Semantic refinement | Spatial refinement | Added computation | Typical use |
|---|:---:|:---:|---|---|
| **Eff** | – | – | None | Lowest compute |
| **Cls** | ✓ | – | Foundation-model forward pass | Nucleus type matters most |
| **Seg** | – | ✓ | Local spatial refiner | Nucleus boundary matters most |
| **Full** | ✓ | ✓ | Both | Both matter |

The [demo viewer](https://jae-hoon-jeong.github.io/projects/TENAT/#demo) shows
the predictions of each mode on whole-slide images.

## Models and data

| Artifact | Contents | Availability |
|---|---|---|
| Pretrained models | Checkpoints for the four inference modes | Coming soon |
| Benchmark datasets | Dataset access and preparation instructions | Coming soon |
| Configuration files | Model, training, and evaluation settings | Coming soon |

## Setup

Installation instructions, supported environments, and dependencies will be
provided with the code release.

## Inference

### Patch-level inference

Example commands and output formats will be added with the inference code.

### Whole-slide inference

Instructions for running TENAT on whole-slide images will be added with the
code release. The [interactive demo](https://jae-hoon-jeong.github.io/projects/TENAT/#demo)
is available now.

### Selective refinement

Examples for choosing Eff, Cls, Seg, and Full and allocating semantic refinement
to selected patches will be provided with the inference guide.

## Training

Training commands, configuration files, and pretrained initialization
instructions will be provided with the training code.

## Evaluation

Benchmark preparation, evaluation commands, and metric definitions will be
provided with the evaluation code.

## Reported results

Benchmark accuracy, computational efficiency, and downstream analysis results
will be added when the manuscript results are publicly released.

## Documentation

| Topic | Guide |
|---|---|
| Environment and installation | Coming soon |
| Model weights and dataset preparation | Coming soon |
| Patch and whole-slide inference | Coming soon |
| Training and evaluation | Coming soon |
| Reproduction of reported results | Coming soon |

## Release status

**The code and model weights have not been released yet.** This repository
currently contains only this README and the overview figure.

| Item | Status |
|---|---|
| Project page and demo viewer | [Available](https://jae-hoon-jeong.github.io/projects/TENAT/) (draft) |
| Paper | Manuscript in preparation |
| Inference code | Coming soon |
| Training and evaluation code | Coming soon |
| Model weights | Coming soon |
| License | To be specified with the code release |

TENAT is a research project and is not intended for clinical or diagnostic use.

## Citation

Citation information will be added when the paper is available.

## Contact

For questions, please [open an issue](https://github.com/Jae-Hoon-Jeong/TENAT/issues).
