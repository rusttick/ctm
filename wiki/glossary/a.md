[Home](../README.md) › [Glossary](README.md) › A

# Glossary: A

### Aleatoric uncertainty

*Also: aleatoric; heteroscedastic aleatoric uncertainty*

Uncertainty that comes from the input data themselves, such as sensor noise or the shape of the scene; "heteroscedastic" means it changes from one input to the next.
One learned method predicts it for each pair of point clouds aligned by iterative closest point. [De Maio & Lacroix 2022](../sources/d/deep-bayesian-icp-covariance_demaio_2022.md)

Main article: [Uncertainty of a registration](../stages/registration-uncertainty.md)

### Algebraic reconstruction

*Also: ART; SART; SIRT; OS-SART; algebraic reconstruction technique; simultaneous algebraic reconstruction technique; simultaneous iterative reconstruction technique*

A family of iterative reconstruction methods: ART, SART, SIRT and the ordered-subsets variant OS-SART.
Their settings (subset choice, start volume, number of iterations) changed measured dimensions when few projections were used. [Yue et al. 2025](../sources/o/os-sart-limited-projections-xct-geometric-measurement_yue_2025.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Algorithm Testing System

*Also: ATS; ATEP-CMS; Algorithm Testing and Evaluation Program*

NIST's system for checking fitting software: a data generator, reference algorithms and a comparator. [Shakarji 1998](../sources/l/ls-fitting-nist-ats_shakarji_1998.md)
Under ATEP-CMS, NIST sent data sets to users of coordinate measuring systems and compared their fit results with its own. [Diaz 1995](../sources/a/atep-cms-algorithm-testing-program_diaz_1995.md)

Main article: [Reference data and testing of fitting software](../stages/fitting-software-reference-data.md)

### Anti-scatter grid

*Also: anti-scatter grids; 2D anti-scatter grid*

A grid of thin absorbing plates in front of the detector that passes rays coming straight from the source and blocks much of the scattered radiation.
One industrial study used a printed tungsten grid at 450 kV; it needs a second scan. [Lifton et al. 2025](../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md)

Main article: [Scatter estimation and correction](../stages/scatter-estimation-and-correction.md)

### ASD-POCS

*Also: adaptive steepest descent POCS; constrained total-variation minimisation; OS-ASD-POCS*

A reconstruction that minimises the total variation of the volume while its simulated projections stay within a tolerance of the measured ones and all values stay non-negative.
It is meant for few views or a limited angular range. [Sidky & Pan 2008](../sources/a/asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Attenuation coefficient

*Also: attenuation coefficients; linear attenuation coefficient; mass attenuation coefficient; mass attenuation coefficients; attenuation values; μ/ρ*

How strongly a material weakens a narrow X-ray beam per unit path length; divided by density it is the mass attenuation coefficient.
It depends on photon energy and composition, and tables give it for elements and compounds. [Hubbell & Seltzer 2004](../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md) [Berger et al. 2010](../sources/x/xcom-photon-cross-sections_berger_2010.md)

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)
