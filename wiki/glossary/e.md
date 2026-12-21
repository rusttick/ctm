[Home](../README.md) › [Glossary](README.md) › E

# Glossary: E

### Edge offset

The systematic difference between the surface position that a surface-determination method finds and the true surface.
It can differ between internal and external features and changes with beam-hardening correction. [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Edge spread function

*Also: ESF; edge response*

The grey-value profile across a sharp edge in an image; differentiated, it gives the line spread function and from that the resolution of the system.
An error-function fit to it gives the edge location and the blur width. [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md)

### Elastic surface nets

*Also: constrained elastic surface nets*

A method that turns a binary volume into a smooth surface mesh while keeping features; one CT metrology pipeline uses it after a watershed. [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Empirical cupping correction

*Also: ECC*

An empirical beam-hardening correction that was benchmarked on a multi-material hole cube, where it reduced the extreme length errors by more than a factor of 4. [Reiter et al. 2019](../sources/b/beam-hardening-multi-material-reference_reiter_2018.md)
The research holds no description of how it works.

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)

### Empirical dual-energy calibration

*Also: EDEC*

An empirical beam-hardening correction using two spectra; on a multi-material hole cube it made grey values more even but left a slightly larger error range. [Reiter et al. 2019](../sources/b/beam-hardening-multi-material-reference_reiter_2018.md)
The research holds no description of how it works.

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)

### Epistemic uncertainty

*Also: epistemic*

Uncertainty about the model itself rather than about the data. (general definition)
One learned method for the covariance of iterative closest point estimates it with a variational Bayesian approximation. [De Maio & Lacroix 2022](../sources/d/deep-bayesian-icp-covariance_demaio_2022.md)

Main article: [Uncertainty of a registration](../stages/registration-uncertainty.md)

### Error-function edge model

*Also: erf fit; erf edge model; error-function fit; error function; erf*

A smooth step-shaped model of a blurred edge profile; fitting it gives the edge location and the blur width. [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md)

Main article: [Measuring resolution and noise](../stages/resolution-and-noise-measurement.md)

### Expectation-maximisation

*Also: EM; EM algorithm; expectation maximisation; expectation-maximization*

An iterative fitting procedure for probabilistic models; coherent point drift uses it to fit its Gaussian mixture to a point set. [Myronenko & Song 2010](../sources/c/coherent-point-drift-registration_myronenko_2010.md)
The research holds no description of how it works.
