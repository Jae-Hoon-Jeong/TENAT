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
  <a href="#citation-and-acknowledgments">Citation</a> ·
  <a href="#license">License</a>
</p>

## Overview

TENAT detects, classifies, and outlines nuclei in H&E-stained whole-slide images.
A lightweight base model performs all three tasks, and two optional refinements
improve the nucleus type or the nucleus boundary when the analysis needs it.

- **Selectable refinement:** classification and boundary refinement are switched
  on independently at inference, without retraining.
- **Computation matched to the task:** refining only what the analysis needs
  takes less time than running the full model.
- **Selective routing:** classification refinement can be limited to the patches
  with the most uncertain nucleus types.

<p align="center">
  <img src="assets/tenat_overview.png" width="850" alt="Overview of TENAT. (a) Conventional nuclei analysis fixes the trade-off between accuracy and cost at the model level. (b) TENAT runs a lightweight base model and lets classification refinement and boundary refinement be selected independently, giving the Eff, Cls, Seg, and Full modes.">
</p>

See the [project page](https://jae-hoon-jeong.github.io/projects/TENAT/) for the method, visualizations, and the interactive
whole-slide demo.

## Inference Modes

All four modes come from one trained model.

| Mode | Classification refinement (semantic) | Boundary refinement (spatial) | Added computation | Typical use |
|---|:---:|:---:|---|---|
| **Eff** | – | – | None | Lowest compute |
| **Cls** | ✓ | – | Foundation-model forward pass | Nucleus type matters most |
| **Seg** | – | ✓ | Local spatial refiner | Nucleus boundary matters most |
| **Full** | ✓ | ✓ | Both | Both matter |

## Models and Data

| Artifact | Contents | Availability |
|---|---|---|
| Pretrained checkpoints | Base model and refinement module | Coming soon |
| Benchmark datasets | [PanNuke](https://warwick.ac.uk/fac/cross_fac/tia/data/pannuke), [PAIP2020](https://paip2020.grand-challenge.org/), [TCGA](https://portal.gdc.cancer.gov) | From the original providers; preparation guide coming soon |
| Configuration files | Model, training, and evaluation settings | Coming soon |

## Setup

### Environment

Supported platforms and hardware requirements. *Coming soon.*

### Dependencies

Required packages and versions. *Coming soon.*

### Installation

Installation steps and an installation check. *Coming soon.*

## Inference

### Patch-level inference

Commands and output format for image patches. *Coming soon.*

### Whole-slide inference

Commands and output format for whole-slide images. *Coming soon.*
Example predictions are available in the [demo viewer](https://jae-hoon-jeong.github.io/projects/TENAT/#demo).

### Selective refinement and routing

Choosing a mode and setting the share of patches that receive classification
refinement. *Coming soon.*

## Training

### Base model training

*Coming soon.*

### Refinement module training

*Coming soon.*

### Training configurations

*Coming soon.*

## Evaluation

### Benchmark preparation

Dataset layout, splits, and preprocessing. *Coming soon.*

### Evaluation commands

mPQ and bPQ follow the official
[PanNuke metrics](https://github.com/TissueImageAnalytics/PanNuke-metrics).
Commands: *Coming soon.*

### Reproduction of reported results

Checkpoints, configurations, and commands for each reported result. *Coming soon.*

## Reported Results

PanNuke accuracy (×100, higher is better) and the cost of processing one
whole-slide image (lower is better):

| Method | mPQ | bPQ | avgPQ | Runtime (min) | GPU energy (Wh) |
|---|---:|---:|---:|---:|---:|
| HoVer-Net | 46.29 | 65.96 | 39.7 | 24.78 | 49.0 |
| CellViT-SAM-H | 49.80 | 67.93 | 43.1 | 25.15 | 54.3 |
| PromptNucSeg-H | 51.23 | 69.24 | 44.3 | 37.96 | 112.4 |
| NuHTC | 50.95 | 69.48 | 44.9 | 52.67 | 80.2 |
| NuLite-T | 49.0 | 67.0 | 41.9 | 17.27 | **11.8** |
| NuLite-H | 49.6 | 67.7 | 42.5 | 17.45 | 15.7 |
| **TENAT Eff** | 50.07 | 68.02 | 44.3 | **7.66** | 12.1 |
| **TENAT Cls** | 50.87 | 68.02 | 45.1 | 14.66 | 49.1 |
| **TENAT Seg** | 52.24 | **70.88** | 46.4 | 22.12 | 58.4 |
| **TENAT Full** | **53.07** | **70.88** | **47.3** | 32.30 | 100.3 |

<p align="center">
  <a href="https://jae-hoon-jeong.github.io/projects/TENAT/#cost">
    <img src="assets/pareto_runtime.svg" width="620" alt="Pareto frontier of PanNuke avgPQ against whole-slide runtime. The four TENAT modes extend the frontier of the comparison methods.">
  </a>
  <br>
  <sub>Accuracy and runtime. Dashed: frontier of the comparison methods. Solid: frontier with TENAT.</sub>
</p>

<sub>Accuracy and cost come from separate measurements. TENAT accuracy is the mean
over three PanNuke splits; the accuracy of the other methods is as reported in
their papers. Cost was measured on one TCGA slide with one RTX A5000, using the
TENAT v1.0.1 package and public checkpoints of the other methods. avgPQ is the mean PQ of the five
nucleus types.</sub>

More results on the project page:
[PanNuke](https://jae-hoon-jeong.github.io/projects/TENAT/#results) ·
[Efficiency and routing](https://jae-hoon-jeong.github.io/projects/TENAT/#cost) ·
[Tumour-region analysis](https://jae-hoon-jeong.github.io/projects/TENAT/#tumour)

## Documentation

| Topic | Guide |
|---|---|
| Installation, checkpoints, and dataset preparation | Coming soon |
| Patch-level and whole-slide inference | Coming soon |
| Training | Coming soon |
| Evaluation and reproduction | Coming soon |

## Release Status

| Item | Status |
|---|---|
| Project page and demo viewer | [Available](https://jae-hoon-jeong.github.io/projects/TENAT/) (draft) |
| Paper | Manuscript in preparation |
| Inference, training, and evaluation code | Coming soon |
| Model weights | Coming soon |

TENAT is a research project and is not intended for clinical or diagnostic use.

## Citation and acknowledgments

BibTeX: *coming soon, with the paper.*

We thank the providers of PanNuke, PAIP2020, and TCGA, and the authors of
[PanNuke-metrics](https://github.com/TissueImageAnalytics/PanNuke-metrics),
[HoVer-Net](https://github.com/vqdang/hover_net),
[CellViT](https://github.com/TIO-IKIM/CellViT),
[PromptNucSeg](https://github.com/windygoo/PromptNucSeg),
[NuHTC](https://github.com/boyden/NuHTC), and
[NuLite](https://github.com/CosmoIknosLab/NuLite) for their public code and models.
Third-party components used in TENAT will be listed with the code release.

## License

*Coming soon.* The license will be specified with the code release.
