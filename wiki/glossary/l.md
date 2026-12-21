[Home](../README.md) › [Glossary](README.md) › L

# Glossary: L

### Leave-one-out cross-validation

*Also: leave-one-out*

Estimating an error by leaving out each data point in turn, fitting with the others and checking the point left out. (general definition)
For point-based registration it underestimated the error in simulations. [Potier et al. 2021](../sources/r/registration-error-estimation-framework-correlative_potier_2021.md)

Main article: [Uncertainty of a registration](../stages/registration-uncertainty.md)

### Level set

*Also: zero level set; level-set method; Chan-Vese*

The set of points where a function defined over space takes a given value; a surface can be described as the zero level set of such a function.
[Sellán & Jacobson 2022](../sources/s/stochastic-poisson-surface-reconstruction_sellan_2022.md) The Chan-Vese level-set method is named among region-based surface-determination methods. [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md)

### Level-crossing probability

*Also: LCP*

The probability that a chosen iso-level passes through a grid cell, computed from the mean and covariance of the cell's corner values.
It shows where a surface may lie, cell by cell; it is not a length uncertainty. [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md)

Main article: [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)

### Limited-angle tomography

*Also: limited angle; limited angles; limited angular range*

A scan that covers only part of the full rotation, so some viewing directions are missing from the data. (general definition)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Line spread function

*Also: LSF*

The derivative of the edge spread function; its Fourier transform gives the modulation transfer function. [Shan et al. 2026](../sources/n/non-uniform-spatial-resolution-xct-mtf_shan_2026.md) [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md)

Main article: [Measuring resolution and noise](../stages/resolution-and-noise-measurement.md)

### Line-pair structure

*Also: line pairs; line-pair; line-pair test; LP/mm; Linienpaarstrukturen*

A test body with alternating material and air bars of equal width; the contrast of each bar size gives the resolution in line pairs per millimetre.
Bars well below 1 mm cannot be made, so it suits large parts. [Staude & Goebbels 2011](../sources/s/spatial-resolution-mtf-line-pairs-ct_staude_2011.md)

Main article: [Measuring resolution and noise](../stages/resolution-and-noise-measurement.md)

### Local adaptive threshold

*Also: locally adaptive threshold; local threshold; local adaptive thresholding*

A surface-determination method that starts from a global surface and sets, for each point, its own threshold from the grey values within a search distance.
[Kraemer & Lanza 2016](../sources/m/measurement-procedure-dimensional-ct_kraemer_2016.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Local quality value

*Also: LQV*

A number given to each extracted surface point that rates its reliability, from the sharpness and symmetry of the grey-value transition or the homogeneity of grey values nearby.
It is an indicator, not a calibrated uncertainty. [Fleßner et al. 2014a](../sources/l/local-quality-value-surface-points-ct_flessner_2014.md)

Main article: [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)
