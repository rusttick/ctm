[Home](../README.md) › [Glossary](README.md) › C

# Glossary: C

### Canny edge detector

*Also: Canny*

An edge-detection method that marks voxels lying on grey-value edges.
In CT surface determination it can supply start points that a sub-voxel step then refines. [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Centre of rotation

*Also: CoR; COR; rotation axis; centre-of-rotation offset*

The axis about which the part turns during the scan, and where it falls on the detector; a wrong value blurs and distorts the reconstruction. (general definition)
Open tools find it from image sharpness or cross-correlation. [CIL](../software/cil.md) [tomopy](../software/tomopy.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Chamfer distance

*Also: Chamfer*

A distance between two point sets: the mean distance from each point to the nearest point of the other set, taken both ways. (general definition)
A survey of point-cloud denoising uses it to score results. [Wang et al. 2025](../sources/d/deep-learning-point-cloud-denoising-survey_wang_2025.md)

Main article: [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md)

### Cone beam

*Also: cone-beam; cone-beam CT; CBCT; circular cone beam*

A scan geometry in which X-rays spread in a cone from a small source onto a flat detector, so each projection covers a 3D region. (general definition)
With a circular orbit the data are incomplete away from the central plane. [Xue et al. 2014](../sources/f/fdk-geometric-deviation-cone-beam-measurement_xue_2014.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Cone-beam artefact

*Also: cone-beam artefacts; cone-angle artefact; cone-angle artefacts*

A reconstruction error in circular cone-beam CT that grows away from the central plane, where the data are incomplete.
With FDK it appears as a geometric deviation that depends on position. [Xue et al. 2014](../sources/f/fdk-geometric-deviation-cone-beam-measurement_xue_2014.md) [Sidky & Pan 2008](../sources/a/asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Confidence calibration

*Also: calibration of probabilities; probability calibration; calibrated probabilities; expected calibration error; ECE; reliability diagram*

How well the probabilities a model gives match how often it is right: a calibrated model that says 80 % is right about 80 % of the time. (general definition)
Segmentation networks trained with a Dice loss were overconfident, and ensembling improved their calibration. [Mehrtash et al. 2020](../sources/c/confidence-calibration-segmentation_mehrtash_2020.md)

Main article: [Segmentation uncertainty and probabilistic labels](../stages/segmentation-uncertainty.md)

### Conformal prediction

*Also: split conformal prediction; conformal risk control; conformal label sets; conformal*

A way to turn the scores of a trained model into sets of answers that contain the true one at a chosen rate, using a separate labelled calibration set.
For segmentation it keeps, per pixel, every class above a threshold fixed on the calibration set; the guarantee holds on average over images, not per pixel. [Mossina et al. 2024](../sources/c/conformal-semantic-segmentation-posthoc_mossina_2024.md)

Main article: [Segmentation uncertainty and probabilistic labels](../stages/segmentation-uncertainty.md)

### Conjugate gradient least squares

*Also: CGLS*

An iterative least-squares reconstruction method, shown in the CIL framework paper together with a discussion of when to stop its iterations. [Jørgensen et al. 2021b](../sources/c/core-imaging-library-python-framework-tomography_jorgensen_2021.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Contrast-to-noise ratio

*Also: CNR*

The difference between the mean grey values of a feature and its background, divided by the noise.
One simulation study uses (mean of object − mean of background) / (standard deviation of object + standard deviation of background). [Reuter et al. 2021](../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md)

Main article: [Measuring resolution and noise](../stages/resolution-and-noise-measurement.md)

### Convolutional neural network

*Also: CNN; neural network; neural networks; deep learning; deep network*

A neural network made of learned image filters and trained on examples. (general definition)
In this wiki such networks reduce artefacts, estimate scatter or act as a prior in reconstruction. [Pramanik et al. 2025](../sources/l/learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025.md) [Iskender & Bresler 2021](../sources/s/scatter-correction-physics-inspired-deep-learning_iskender_2021.md)

### Coordinate measuring machine

*Also: CMM*

A machine that measures the coordinates of points on a part, usually by touching it with a probe; CT results are often checked against CMM measurements (general definition).

### Correlated noise

*Also: noise correlation; correlated noise model*

Noise whose values in neighbouring pixels or voxels are not independent of each other.
Detector blur correlates the noise of projections, and reconstruction correlates the noise between voxels. [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md) [Hendriksen et al. 2020](../sources/n/noise2inverse-denoising-tomography_hendriksen_2020.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Cupping

An image artefact in which a homogeneous object shows lower grey values towards its centre than near its edges (general definition).
