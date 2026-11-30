# Anatomical Quality Control

## Purpose

The quality control workflow identifies potentially unsuitable anatomical outputs before downstream analysis. It is designed to support research review rather than provide a clinical assessment of embryo viability.

## Review principles

- Evaluate the plausibility of predicted anatomical structures.
- Inspect the consistency of the ICM and TE masks and the enclosed cavity.
- Flag cases with inadequate or uncertain anatomical delineation.
- Avoid artificial closure or synthetic replacement of a missing TE boundary.
- Preserve original input images and, when configured, retain flagged cases for review.

## Decision workflow

```mermaid
flowchart TD
    A[Anatomical masks] --> B[Evaluate anatomical criteria]
    B --> C{Criteria satisfied?}
    C -->|Yes| D[Accepted research output]
    C -->|No| E[Flag for review]
    E --> F[Researcher inspection]
```

An accepted result indicates that the configured checks were satisfied. It does not imply that the mask is correct against a reference annotation, that the embryo is viable, or that the software is clinically validated.

## Traceability

Optional overlays, sample inspection and exported analysis records support review of the computational outputs. The application provides mechanisms to preserve flagged cases rather than silently replace inadequate anatomical predictions.

Specific thresholds, experimental configurations and validation results remain outside the scope of the public repository.


[Back to project overview](../README.md)
