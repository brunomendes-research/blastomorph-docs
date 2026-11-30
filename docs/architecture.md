# Computational Architecture

BlastoMorph is a local desktop research application for preparing and analyzing blastocyst images. It integrates temporal selection, anatomical segmentation, computational delineation, quality control and structured export.

## Processing modes

| Mode | Input | Purpose |
| --- | --- | --- |
| Direct image analysis | Pre-selected blastocyst images | Analyze images without temporal frame selection |
| Sequence analysis | Time-lapse embryo sequences | Select a representative frame for subsequent anatomical analysis |

Both modes share the anatomical analysis and review pipeline.

## Logical architecture

```mermaid
flowchart TD
    A[Selected images] --> C[Anatomical analysis]
    B[Time-lapse sequences] --> T[Temporal frame selection]
    T --> C
    C --> I[ICM segmentation]
    C --> E[TE segmentation]
    I --> L[Blastocoel delineation]
    E --> L
    L --> Q[Anatomical quality control]
    Q -->|Accepted| O[Structured export]
    Q -->|Requires review| R[Review workflow]
```

## Functional components

| Component | Responsibility |
| --- | --- |
| Desktop interface | Configure input, inspect samples and review outputs |
| Temporal selector | Identify a representative frame in a sequence |
| Anatomical analysis | Estimate ICM and TE masks using trained segmentation models |
| Cavity delineation | Derive the blastocoel from the anatomical masks when a suitable enclosed cavity exists |
| Quality control | Flag outputs that do not satisfy anatomical criteria |
| Export | Organize image modalities and analysis records for downstream research |

The application supports local processing and structured batch outputs. The original input images are not modified by the analysis workflow.

## Experimental 3D visualization

The experimental 3D module is separate from the consolidated 2D release. It explores geometric visualization from 2D segmentation outputs. The depth dimension is inferred rather than measured by volumetric acquisition.

This document describes the logical architecture, not internal interfaces, proprietary implementation details or a clinical deployment architecture.


[Back to project overview](../README.md)
