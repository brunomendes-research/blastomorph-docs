# Reproducibility and Traceability

BlastoMorph incorporates software engineering practices intended to support controlled computational research.

## Documented mechanisms

| Mechanism | Purpose |
| --- | --- |
| Versioned releases | Distinguish consolidated software states from ongoing development |
| Controlled configurations | Track changes to scientific processing settings |
| SHA-256 release manifests | Record expected hashes for release components |
| Automated tests and verification routines | Support checks of software behavior and release integrity |
| Structured image and metadata exports | Facilitate downstream analysis and review |
| Temporal analysis records | Support traceability of frame selection in sequence-processing workflows |

The consolidated v1.0.0 release documents these mechanisms, including structured spreadsheet exports and auxiliary temporal-analysis records.

## Recommended research records

For an authorized internal experiment, the software version, configuration revision, model identifiers, input provenance and evaluation protocol should be recorded together. This helps distinguish results obtained under different experimental conditions.

## Public access and evidence limits

This repository distributes documentation only. Source code, model weights, datasets and unpublished results are not provided.

The existence of tests, manifests and verification routines does not demonstrate that every artifact has been independently verified or that training has been reproduced. Independent reproducibility and clinical validation are not claimed by this documentation.


[Back to project overview](../README.md)
