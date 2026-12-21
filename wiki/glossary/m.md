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

### Mass fraction

*Also: mass fractions; weight fraction; atom fraction; elemental composition*

The share of each element in a material by mass (weight fraction) or by number of atoms (atom fraction).
A public-domain compendium lists both, with density, for about 410 materials. [Detwiler et al. 2021](../sources/m/material-composition-compendium-radiation-transport_detwiler_2021.md)

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)

### Mass-attenuation spectrum

A single unknown that merges the incident X-ray spectrum with the energy dependence of the material's attenuation, so neither needs to be known separately.
It is estimated together with the density in a blind reconstruction of a single-material object. [Gu & Dogandžić 2015](../sources/p/polychromatic-reconstruction-mass-attenuation-spectrum_gu_2015.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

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

### Median filter

*Also: median filtering; 3D median filter*

A filter that replaces each value by the median of the values around it. (general definition)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Metal artefact

*Also: metal artefacts; metal artifact; metal artifacts; metal-induced artefacts*

Streaks and dark bands around dense metal in a reconstruction, which hide the lighter material nearby. [Amirkhanov et al. 2011](../sources/p/projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Metal artefact reduction

*Also: MAR; metal-artefact reduction; metal artifact reduction*

Methods that reduce metal artefacts, either by replacing the metal trace in the projections or by removing an estimated artefact image from the volume.
[Amirkhanov et al. 2011](../sources/p/projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011.md) [Park et al. 2017](../sources/n/nonlinear-decomposition-ct-metal-artifact-reduction_park_2017.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Metal trace

*Also: metal traces; metal footprint*

The region of each projection covered by metal, found by forward-projecting a metal mask from a first reconstruction.
Metal artefact reduction treats it as void and fills it by interpolation. [Amirkhanov et al. 2011](../sources/p/projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Metrological traceability

*Also: traceability; traceable*

The property of a measurement result that relates it to a reference through a documented, unbroken chain of calibrations, each adding to the uncertainty.
[VIM (JCGM 200)](../sources/v/vim3-vocabulary-metrology_jcgm_2012.md)

Main article: [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)

### Mixture rule

*Also: Bragg additivity*

The attenuation of a compound or mixture taken as the mass-weighted sum of the attenuation of its elements.
It assumes a homogeneous material. [Berger et al. 2010](../sources/x/xcom-photon-cross-sections_berger_2010.md) [Hubbell & Seltzer 2004](../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md)

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)

### Model-based iterative reconstruction

*Also: MBIR; statistical reconstruction; statistical image reconstruction; model-based reconstruction*

An iterative reconstruction whose cost holds a model of the measurement physics and noise (for example Poisson counts, spectrum or geometry) plus a regularisation term.
[Elbakri & Fessler 2002](../sources/p/polyenergetic-statistical-reconstruction_elbakri_2002.md) [Pramanik et al. 2025](../sources/l/learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025.md) [Topcicek et al. 2026](../sources/m/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Modulation transfer function

*Also: MTF; MTF-10; MTF-50; MTF10; MTF50*

A curve that shows how much contrast an imaging system keeps at each spatial frequency; it is computed as the Fourier transform of the line spread function.
MTF-10 and MTF-50 are the points where it falls to 10 % and 50 %. [Shan et al. 2026](../sources/n/non-uniform-spatial-resolution-xct-mtf_shan_2026.md)

Main article: [Measuring resolution and noise](../stages/resolution-and-noise-measurement.md)

### Monochromatic

*Also: monochromatic beam; monoenergetic; single energy*

X-rays of a single photon energy, as from a synchrotron monochromator or in an idealised simulation; laboratory tubes give a polychromatic beam. (general definition)

### Monte Carlo reconstruction

*Also: MCR*

An uncertainty method that samples the inputs of the reconstruction, such as the scanner geometry, from their uncertainty and reconstructs once per trial.
The result is a distribution of grey values per voxel. [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md)

Main article: [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)

### Monte Carlo simulation

*Also: MC simulation; Monte Carlo photon transport; Monte Carlo transport*

Simulating many single photon paths with random interactions to predict detector signals, including scatter. Codes used include Geant4 (through GATE) and MCNP6.
[Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) [Tisseur et al. 2018](../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md)

Main article: [Scatter estimation and correction](../stages/scatter-estimation-and-correction.md)

### Multi-material hole cube

*Also: MM-HC; hole cube*

A calibrated 30 mm cube made of an aluminium half and a titanium half with bore holes, built by PTB for multi-material length tests in CT.
It has also been used to benchmark beam-hardening corrections on lengths. [Reiter et al. 2019](../sources/b/beam-hardening-multi-material-reference_reiter_2018.md)

Main article: [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
