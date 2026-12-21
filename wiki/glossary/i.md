[Home](../README.md) › [Glossary](README.md) › I

# Glossary: I

### Image domain

*Also: image-domain; volume domain; volume-domain; image space*

Processing that acts on the reconstructed images or volume, as opposed to the projections.
One review sorts learned artefact methods by whether they work on projections, on the volume or inside the reconstruction. [Amirian et al. 2024](../sources/a/artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Intensity-based registration

*Also: volume-to-volume registration; image registration; grey-value registration*

Registration that compares the grey values of two images directly, built from a similarity metric, a transform model and an optimiser, without extracting surfaces first. [Avants et al. 2014](../sources/i/itk-image-registration-framework_avants_2014.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Interpolation

*Also: resampling; interpolation kernel; interpolator*

Estimating a value between the points of a grid from the neighbouring grid values, for example with a nearest-neighbour, linear, cubic or B-spline kernel (general definition).

Main article: [Interpolation and sampling (stage H)](../stages/H-interpolation.md)

### Iso-surface

*Also: isosurface; iso-value; iso-level*

The surface on which the interpolated grey value equals a chosen value, the iso-value; a global threshold defines one.
Marching cubes extracts it as a mesh. [Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### ISO50 threshold

*Also: ISO50; ISO 50 % threshold; 50 % method*

A global threshold set halfway between the grey value of the background and that of the material, taken from the two peaks of the histogram.
[Moroni & Petrò 2016](../sources/t/threshold-performance-verification-ct_moroni_2016.md) Local adaptive methods often start from it. [Kraemer & Lanza 2016](../sources/m/measurement-procedure-dimensional-ct_kraemer_2016.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Iterative closest point

*Also: ICP; point-to-point ICP; ICP variants*

A local registration method that repeats two steps: pair points of one set with nearby points of the other, then find the rigid transformation that best aligns the pairs.
It needs a rough initial alignment. [Rusinkiewicz & Levoy 2001](../sources/i/icp-variants-efficient_rusinkiewicz_2001.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Iterative local thresholding

*Also: TILT*

A local-threshold segmentation for thin gaps: a mask is grown around a first estimate, a threshold is computed inside it, and both are repeated until stable.
[Deng et al. 2016](../sources/i/iterative-local-thresholding-fracture_deng_2016.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Iterative reconstruction

*Also: iterative reconstructions; iterative methods*

A reconstruction that improves a volume step by step until its simulated projections agree with the measured ones within a tolerance, often with a regularisation term. [Sidky & Pan 2008](../sources/a/asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008.md) [Pramanik et al. 2025](../sources/l/learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)
