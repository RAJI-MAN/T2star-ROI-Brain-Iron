# ROI-Based Brain Iron Analysis Using T2* MRI

## Overview
This project presents a Master’s-level quantitative MRI analysis investigating
regional differences in T2* relaxation times as a surrogate marker of brain iron
content. Voxel-wise T2* maps were generated from multi-echo gradient echo (GRE)
MRI data, followed by a region-of-interest (ROI) based comparison between deep
grey matter and cortical brain regions.

## Dataset
Multi-echo GRE MRI data were obtained from an openly available neuroimaging
dataset hosted on OpenNeuro. Only magnitude images were used in this study.
Raw imaging data are not included in this repository.

## Methods

### T2* Mapping
- Loaded multi-echo GRE magnitude images
- Defined echo times from acquisition metadata
- Applied a simple intensity-based brain mask
- Estimated voxel-wise T2* values using log-linear fitting
- Generated and saved quantitative T2* maps

### ROI Analysis
- Defined approximate anatomical ROIs representing:
  - Iron-rich deep grey matter regions
  - Cortical brain regions
- Extracted voxel-wise T2* values from each ROI
- Computed regional mean T2* values
- Visualised regional differences using boxplots

## Results
Deep grey matter regions exhibited lower mean T2* values compared to cortical
regions, consistent with the known distribution of iron in the human brain.
These findings support the use of T2* relaxometry as a sensitivity-weighted
measure of regional iron content, while acknowledging known confounding factors.

## Limitations
- ROIs were defined using spatial approximations rather than atlas-based
  segmentation
- Susceptibility effects from myelin and field inhomogeneity were not corrected
- Analysis was limited to a single subject

## Tools
- Python
- NumPy, SciPy
- nibabel
- matplotlib

## Outputs
- Voxel-wise T2* map
- ROI-based regional comparison plot

## Author
Rajeev
