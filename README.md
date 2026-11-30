
### [BlastoMorph](https://github.com/brunomendes-research/blastomorph-docs)
**AI-Driven Blastocyst Selection and Morphological Analysis**

Computational Embryology | Biomedical Image Analysis | Deep Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Status](https://img.shields.io/badge/Status-Research%20Software-2563EB?style=flat-square)
![Access](https://img.shields.io/badge/Access-Public%20Documentation-64748B?style=flat-square)

---

## Overview

BlastoMorph is a research software platform designed for automated blastocyst frame selection, anatomical segmentation, and morphological analysis.

The platform integrates artificial intelligence, deep learning, and computer vision to support computational embryology and the preparation of structured image data for biomedical research.

## Scientific Background

Blastocyst morphology is an important component of embryo assessment in assisted reproductive technologies.

Computational approaches to embryo image analysis may support the systematic identification and characterization of morphological structures, facilitating quantitative analyses and downstream research applications.

BlastoMorph was developed to investigate computational solutions for these challenges.

## Project Objectives

- Automate representative blastocyst frame selection.
- Segment relevant blastocyst anatomical structures.
- Support standardized morphological image analysis.
- Implement anatomical quality control and review mechanisms.
- Generate structured image outputs for downstream research.

## Anatomical Structures

| Structure | Abbreviation | Computational Approach |
| --- | --- | --- |
| Inner Cell Mass | ICM | Deep learning segmentation |
| Trophectoderm | TE | Deep learning segmentation |
| Blastocoel | BC | Computational delineation |

Blastocoel delineation is derived from anatomical segmentation outputs rather than an independent neural network.

## Computational Workflow

```mermaid
flowchart TD
    A[Time-lapse embryo images] --> B[Temporal frame selection]
    B --> C[ICM segmentation]
    B --> D[TE segmentation]
    C --> E[Blastocoel delineation]
    D --> E
    E --> F[Anatomical quality control]
    F --> G[Structured research outputs]
```

## Technical Capabilities

- Automated temporal frame selection.
- Deep learning-based anatomical segmentation.
- Ensemble-based inference.
- Image processing and morphological analysis.
- Anatomical quality assessment.
- Identification of cases requiring review.
- Structured image and metadata export.

## Technology Stack

| Category | Technologies |
| --- | --- |
| Programming | Python |
| Deep Learning | PyTorch |
| Computer Vision | OpenCV |
| Graphical Interface | PyQt6 |
| Research Methods | Ensemble Learning, Image Segmentation, Temporal Analysis |

## Research Applications

BlastoMorph is designed to support research in:

- Computational embryology.
- Biomedical image segmentation.
- Blastocyst morphological characterization.
- Automated image analysis.
- Preparation of imaging data for predictive modeling.

The platform is not itself a gestational outcome prediction model.

## Project Status

BlastoMorph is research software under continued development and evaluation.

This repository provides public-facing project documentation. Source code, trained model weights, restricted datasets, and unpublished experimental results are not publicly distributed.

The platform is intended for research purposes and is not presented as a clinically validated diagnostic or decision-making system.

## Author

**Bruno Gomes Mendes**

Biotechnology Engineer and AI & Computer Vision Researcher

São Paulo State University (UNESP), Brazil

- [GitHub](https://github.com/brunomendes-research)
- [ORCID](https://orcid.org/0009-0007-9590-6196)
- [Google Scholar](https://scholar.google.com/citations?user=Y5M4ZEwAAAAJ&hl=en)
- [LinkedIn](https://www.linkedin.com/in/bruno-mendes-ai/)

---

*BlastoMorph — Artificial Intelligence for Computational Embryology.*
