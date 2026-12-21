[Home](../README.md) › [Glossary](README.md) › P

# Glossary: P

### Partial-volume effect

*Also: partial volume; mixed voxel; partial-volume voxel*

A voxel that straddles an interface holds a mix of the grey values of the materials on both sides; thin gaps are then hard to separate from the material.
[Deng et al. 2016](../sources/i/iterative-local-thresholding-fracture_deng_2016.md) [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md)

Main article: [Interpolation and sampling (stage H)](../stages/H-interpolation.md)

### Phase contrast

*Also: propagation-based phase contrast; in-line phase contrast; edge enhancement*

Contrast caused by the refraction of X-rays rather than by their absorption.
With a microfocus source it adds bright and dark fringes along edges in the projections. [Boone et al. 2012](../sources/s/single-image-phase-retrieval-comparison_boone_2012.md)

Main article: [Phase-contrast edge effects](../stages/phase-contrast-edge-effects.md)

### Phase retrieval

*Also: single-distance phase retrieval; Paganin phase retrieval; SPAR; modified Bronnikov algorithm*

Processing of the projections that recovers an attenuation-like image from data with phase effects, so that edge fringes are reduced before reconstruction.
Single-distance methods need one projection per angle but assume a homogeneous or pure-phase object. [Boone et al. 2012](../sources/s/single-image-phase-retrieval-comparison_boone_2012.md)

Main article: [Phase-contrast edge effects](../stages/phase-contrast-edge-effects.md)

### Point spread function

*Also: PSF*

The blurred image of a single point, which describes how an imaging system blurs detail.
In X-ray radiography its width combines source size, scatter, detector cross-talk and motion. [Panas et al. 2020](../sources/u/uncertainty-limits-xray-radiographic-metrology_panas_2020.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Poisson surface reconstruction

*Also: PSR; stochastic Poisson surface reconstruction*

A method that fits a surface to points with normals as the zero level set of an implicit function over space.
The stochastic variant treats that function as a Gaussian process and adds a variance field. [Sellán & Jacobson 2022](../sources/s/stochastic-poisson-surface-reconstruction_sellan_2022.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Prewitt operator

*Also: Prewitt; 3D Prewitt*

An edge-detection filter; a 3D version can find surfaces and material interfaces where no single global grey value fits.
[Busch & Hausotte 2022](../sources/e/edge-detection-surface-determination-ct_busch_2022.md)

Main article: [Multi-material interfaces](../stages/multi-material-interfaces.md)

### Probabilistic marching cubes

*Also: PMC*

A variant of marching cubes that treats the corner values of each cell as jointly Gaussian random values and computes a level-crossing probability per cell.
[Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md)

Main article: [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)

### Probing error

*Also: P_F; P_S; probing form error; probing size error*

In CT acceptance tests, the errors found when a calibrated sphere is measured: the form error (P_F) and the size error (P_S).
The surface-determination threshold affects both. [Moroni & Petrò 2016](../sources/t/threshold-performance-verification-ct_moroni_2016.md)

Main article: [CT standards and performance verification](../topics/ct-standards-and-verification/README.md)
