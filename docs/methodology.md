# Scientific Methodology

## Research scope

BlastoMorph investigates computational approaches to representative blastocyst frame selection and anatomical image analysis. Its outputs are intended for research and can support subsequent studies in computational embryology.

## Temporal selection

For time-lapse sequences, the workflow evaluates candidate frames to select a representative blastocyst image. Candidate assessment considers segmentation quality and temporal consistency. Pre-selected images bypass this stage.

Frame selection is not a ranking of embryos by implantation potential or clinical suitability.

## Anatomical analysis

The inner cell mass (ICM) and trophectoderm (TE) are estimated using supervised deep learning segmentation. Ensemble inference is used in the documented pipeline.

| Structure | Role in the analysis | Output |
| --- | --- | --- |
| Inner cell mass (ICM) | Cellular region within the blastocyst | Estimated anatomical mask |
| Trophectoderm (TE) | Peripheral cellular layer | Estimated anatomical mask |
| Blastocoel (BC) | Fluid-filled cavity | Computationally delineated region |

The blastocoel is derived from the cavity enclosed by the TE mask, excluding the ICM and TE regions. An independent neural network is not used to delineate the blastocoel in the documented pipeline. If the necessary anatomical conditions are not met, the case is flagged for review rather than filled with a synthetic replacement.

## Research outputs

The workflow organizes original images, structure-specific outputs, optional overlays and analysis records. These outputs can be used in subsequent morphological and computational studies.

## Interpretation and limitations

Segmentation masks are model-derived estimates. Agreement among ensemble members does not establish agreement with independent reference annotations. Representative frame selection does not establish clinical embryo quality.

The experimental 3D visualization uses inferred depth; it is not a direct volumetric measurement. Validation of segmentation, temporal selection and inferred geometry requires distinct evaluation procedures.

BlastoMorph is not itself a gestational outcome prediction model. No quantitative performance claims or unpublished experimental results are provided in this public documentation.


[Back to project overview](../README.md)
