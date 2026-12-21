[Home](../README.md) › [Glossary](README.md) › M

# Glossary: M

### Marching cubes

*Also: MC*

A method that builds a triangle mesh of an iso-surface cell by cell, placing each vertex on a cell edge by linear interpolation between corner values.
[Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Markov chain Monte Carlo

*Also: MCMC; MALA; LipMALA*

A family of methods that draw random samples from a probability distribution step by step.
In CT reconstruction it gives a distribution of grey values per voxel. [Khoeiniha et al. (about 2025)](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md)

### Material fraction field

*Also: fraction field; label field*

A way to store a multi-material volume in which each voxel holds the share of each material.
In a label field, by contrast, each voxel names one material. [Fayolle et al. 2021](../sources/m/multi-material-volumes-modeling_fayolle_2021.md)

Main article: [Multi-material interfaces](../stages/multi-material-interfaces.md)

### Maximum permissible error

*Also: MPE*

The largest measurement error that a specification allows an instrument to have. [VIM (JCGM 200)](../sources/v/vim3-vocabulary-metrology_jcgm_2012.md)
CT acceptance tests state one for each tested characteristic. [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md)

Main article: [CT standards and performance verification](../topics/ct-standards-and-verification/README.md)

### Measurement uncertainty

*Also: uncertainty; uncertainty of measurement*

A non-negative parameter that describes the spread of the values that can reasonably be attributed to the quantity being measured.
[VIM (JCGM 200)](../sources/v/vim3-vocabulary-metrology_jcgm_2012.md) [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md)

Main article: [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)

### Metrological traceability

*Also: traceability; traceable*

The property of a measurement result that relates it to a reference through a documented, unbroken chain of calibrations, each adding to the uncertainty.
[VIM (JCGM 200)](../sources/v/vim3-vocabulary-metrology_jcgm_2012.md)

Main article: [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)

### Monte Carlo reconstruction

*Also: MCR*

An uncertainty method that samples the inputs of the reconstruction, such as the scanner geometry, from their uncertainty and reconstructs once per trial.
The result is a distribution of grey values per voxel. [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md)

Main article: [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)
