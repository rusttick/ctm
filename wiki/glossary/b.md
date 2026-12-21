[Home](../README.md) › [Glossary](README.md) › B

# Glossary: B

### Bayesian reconstruction

*Also: posterior variance; posterior mean*

A reconstruction that returns a probability distribution for the volume instead of a single estimate, usually as a mean and a variance per voxel.
The variance says how uncertain each grey value is. [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) [Khoeiniha et al. (about 2025)](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md)

Main article: [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)

### Beam hardening

*Also: BH*

In a polychromatic X-ray beam the mean photon energy rises along the path through material, because low-energy photons are absorbed first.
The reconstruction then shows streaks and cupping, and measured edges shift. [Glinz et al. 2022](../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md) [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md)

Main article: [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md)

### Beam-hardening correction

*Also: BHC*

A correction for beam hardening, for example a polynomial applied to the data with coefficients tuned to the case.
Too little or too much correction changes the edge offset of measured features. [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)
