<p align="center">
  <img src="assets/banner.png" alt="BlastoMorph: AI-driven blastocyst selection and morphological analysis; conceptual illustration" width="100%">
</p>

<h1 align="center">BlastoMorph</h1>
<p align="center"><strong>AI-Driven Blastocyst Selection and Morphological Analysis</strong></p>
<p align="center">Computational Embryology · Biomedical Image Analysis · Deep Learning</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&amp;logo=opencv&amp;logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/Status-Research%20Software-2563EB?style=flat-square" alt="Research software">
  <img src="https://img.shields.io/badge/Access-Public%20Documentation-64748B?style=flat-square" alt="Public documentation">
</p>

## Overview

BlastoMorph is a research software platform designed to automate representative blastocyst frame selection, anatomical segmentation, and morphological image analysis. It combines deep learning and computer vision to prepare structured imaging outputs for computational embryology research.

## Core Capabilities

- Representative frame selection from time-lapse embryo sequences.
- Deep learning-based segmentation of the inner cell mass and trophectoderm.
- Computational delineation of the blastocoel from anatomical masks.
- Anatomical quality control and review of uncertain cases.
- Export of structured images and metadata for downstream research.

## Anatomical Segmentation

| Structure | Abbreviation | Approach | Overlay color |
| --- | --- | --- | --- |
| Inner cell mass | ICM | Deep learning segmentation | Blue |
| Trophectoderm | TE | Deep learning segmentation | Magenta |
| Blastocoel | BC | Computational delineation | Green |

The blastocoel is a fluid-filled cavity. Its delineation is derived from anatomical masks rather than an independent neural network in the documented pipeline.

<p align="center">
  <img src="assets/segmentation.png" alt="Original image, ICM overlay, blastocoel overlay and combined anatomical overlay" width="100%">
</p>

*Illustrative example of software segmentation outputs; not a quantitative validation result.*

## Computational Workflow

BlastoMorph supports two input modes: direct analysis of pre-selected images and temporal selection from time-lapse sequences. Both converge on the same anatomical analysis workflow.

```mermaid
flowchart TD
    A[Pre-selected blastocyst images] --> C[ICM and TE segmentation]
    B[Time-lapse embryo sequences] --> T[Temporal frame selection]
    T --> C
    C --> D[Blastocoel delineation]
    D --> Q[Anatomical quality control]
    Q -->|Accepted| O[Structured research outputs]
    Q -->|Requires review| R[Review workflow]
```

## Scientific Quality and Traceability

The documented pipeline flags anatomically unsuitable cases for review instead of generating synthetic masks to compensate for missing boundaries. Versioned releases, controlled configurations, release manifests, automated verification routines and structured exports support research traceability. These mechanisms do not establish independent reproducibility or clinical validation.

## Technical Documentation

| Document | Scope |
| --- | --- |
| [Computational architecture](docs/architecture.md) | Processing modes and logical system components |
| [Scientific methodology](docs/methodology.md) | Temporal selection, anatomical segmentation and interpretation |
| [Anatomical quality control](docs/quality-control.md) | Review criteria and handling of unsuitable outputs |
| [Reproducibility and traceability](docs/reproducibility.md) | Versioning, verification mechanisms and evidence limits |
| [Development milestones and roadmap](docs/roadmap.md) | Consolidated release and experimental development |


## Software Interface

The desktop interface supports processing of selected images or complete sequences. The following screenshot shows the input configuration screen, with the local filesystem path obscured.

<p align="center">
  <img src="assets/interface-preview.png" alt="BlastoMorph desktop input configuration" width="100%">
</p>

## Experimental 3D Reconstruction

An experimental visualization module explores geometric reconstruction from segmented two-dimensional images. Depth along the Z axis is computationally inferred; the visualization does not represent directly acquired volumetric data or independently validated three-dimensional anatomy.

<p align="center">
  <img src="assets/reconstruction-3d.png" alt="Experimental 3D visualization with inferred depth" width="100%">
</p>

*Experimental visualization of inferred geometry. Not a direct volumetric acquisition.*

## Technology Stack

| Domain | Technologies and methods |
| --- | --- |
| Programming | Python |
| Deep learning | PyTorch |
| Computer vision | OpenCV |
| Desktop interface | PyQt6 |
| Computational methods | Ensemble inference, image segmentation, temporal analysis |

## Research Applications

Computational embryology, biomedical image segmentation, morphological characterization, automated image analysis, and preparation of imaging data for downstream predictive modeling. BlastoMorph is not itself a gestational outcome prediction model.

## Project Status and Access

The consolidated 2D research software release v1.0.0 dates to August 2026. The experimental 3D module is a separate development direction. Research software remains under continued development and evaluation. This repository provides public-facing documentation only. Source code, trained weights, restricted datasets, and unpublished experimental results are not distributed here. The software is not presented as a clinically validated diagnostic or decision-making system.

## Author

**Bruno Gomes Mendes**  
Biotechnology Engineer · AI & Computer Vision Researcher  
São Paulo State University (UNESP), Brazil

[GitHub](https://github.com/brunomendes-research) · [ORCID](https://orcid.org/0009-0007-9590-6196) · [Google Scholar](https://scholar.google.com/citations?user=Y5M4ZEwAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/bruno-mendes-ai/)
