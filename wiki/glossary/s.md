[Home](../README.md) › [Glossary](README.md) › S

# Glossary: S

### Scatter

*Also: scattered radiation; X-ray scatter; scattered photons; Compton scatter*

X-ray photons that change direction in the object, the cabinet or the detector and still reach the detector, adding a smooth background.
It lowers contrast and causes cupping and streaks; at industrial energies Compton scattering dominates. [Lifton et al. 2025](../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) [Bhatia 2016](../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md)

Main article: [Scatter estimation and correction](../stages/scatter-estimation-and-correction.md)

### Scatter kernel superposition

*Also: SKS; scatter kernels; kernel superposition*

A scatter estimate made by adding up blur kernels whose shape depends on the local object thickness or transmission. [Bhatia 2016](../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md) [Sun et al. 2025](../sources/s/scatter-correction-microfocus-dual-source_sun_2025.md)

Main article: [Scatter estimation and correction](../stages/scatter-estimation-and-correction.md)

### Scatter-to-primary ratio

*Also: SPR*

The scattered signal divided by the direct (primary) signal at a point of the detector; it varies across a projection and with material and voltage. [Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md)

Main article: [Scatter estimation and correction](../stages/scatter-estimation-and-correction.md)

### Scintillator

*Also: scintillator screen*

The detector layer that turns X-rays into visible light, which the pixels then record. (general definition)
Thickness variation of a powder scintillator can cause rings, and light spreading in it causes veiling glare. [Vågberg et al. 2017](../sources/r/ring-artifact-removal-scintillator-variations_vagberg_2017.md) [Lifton et al. 2025](../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md)

### Self-calibration

*Also: auto-calibration; online calibration; on-line calibration*

Geometry calibration from the projections of the scan itself, or from markers of unknown position, instead of a separately calibrated phantom.
[Graetz (Dittmann) 2021](../sources/c/cone-beam-autocalibration-vector-geometry_graetz_2021.md) [Jiang et al. 2025](../sources/d/differentiable-projector-rigid-motion-geometry_jiang_2025.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Signal-to-noise ratio

*Also: SNR*

The strength of a signal divided by the strength of its noise; a larger value means a cleaner signal. (general definition)

### Sinogram

*Also: sinograms*

The projection data of one detector row arranged by angle, one line per view; a point in the object traces a sine curve in it. (general definition)

Main article: [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md)

### Source-to-detector distance

*Also: SDD; DSD; source–detector distance*

The distance from the X-ray focal spot to the detector. (general definition)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Source-to-object distance

*Also: SOD; DSO; source-to-rotation-axis distance; source-to-isocentre distance*

The distance from the X-ray focal spot to the rotation axis on which the part sits. (general definition)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Sparse-view CT

*Also: sparse view; sparse-view; few views; few-view; sparse-view reconstruction*

CT from far fewer projections than usual, for example to shorten the scan; reconstruction then relies on extra assumptions or prior knowledge.
[Sidky & Pan 2008](../sources/a/asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008.md) [Bussy 2024](../sources/c/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Standard uncertainty

*Also: combined standard uncertainty; expanded uncertainty*

Measurement uncertainty expressed as a standard deviation.
Standard uncertainties of all inputs combine into a combined standard uncertainty; multiplied by a coverage factor, it gives the expanded uncertainty. [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md)

Main article: [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)

### Structural resolution

*Also: metrological structural resolution; interface structural resolution*

How small a structure a CT measurement can still resolve in dimensional terms; one proposal measures how well the whole chain transmits spatial frequencies of a surface.
[Fleßner et al. 2014b](../sources/s/structural-resolution-frequency-response_flessner_2014.md) The interface variant asks whether two facing surfaces can still be told apart. [Busch & Hausotte 2023](../sources/i/interface-structural-resolution-simulation_busch_2023.md)

Main article: [Reference objects and calibration artefacts](../topics/reference-objects/README.md)

### Structural similarity index

*Also: SSIM*

A score that compares two images in local structure, brightness and contrast; 1 means identical. (general definition)

### Sub-voxel

*Also: sub-voxeling; Subvoxelierung; sub-voxel accuracy*

Finer than one voxel: a sub-voxel method places surface points between voxel centres, using the grey-value profile across the edge.
[Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Surface determination

*Also: Oberflächenbestimmung; surface extraction*

Finding the surface of a part in a CT volume and turning it into surface points, which a later step joins into a mesh.
[Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Synchrotron

*Also: synchrotron source; synchrotron data*

A large accelerator facility that produces a very intense, nearly parallel X-ray beam. (general definition)
