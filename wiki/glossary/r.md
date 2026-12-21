[Home](../README.md) › [Glossary](README.md) › R

# Glossary: R

### Random walker

*Also: random walker segmentation; random walks*

A seeded segmentation that gives each pixel or voxel a probability for each class, computed on a graph whose edge weights follow the image.
One variant derives the weights from a noise model. [Drees et al. 2022](../sources/n/noise-model-aware-random-walker-segmentation_drees_2022.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Regularisation

*Also: regularization; regulariser; regularizer; regularisation term*

A term added to the reconstruction cost that favours plausible volumes, such as smooth or piecewise constant ones; its weight must be set by hand or automatically.
[Pramanik et al. 2025](../sources/l/learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025.md) [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Reprojection-based beam-hardening correction

*Also: Joseph-Spital method; Joseph-Spital framework; JS method; segmentation-based beam-hardening correction; segmentation-based multi-material linearisation; reprojection correction*

A beam-hardening correction that segments a first reconstruction into materials, simulates polychromatic and monochromatic projections through them, and uses the difference to correct the data.
[Van Gompel et al. 2011](../sources/i/iterative-beam-hardening-correction-ct_vangompel_2011.md) [Cao et al. 2019](../sources/m/multi-material-beam-hardening-segmentation_cao_2019.md) [Zhao et al. 2018](../sources/m/multi-material-beam-hardening-correction-ct_zhao_2018.md)

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)

### Richardson-Lucy deconvolution

*Also: Richardson-Lucy; Lucy-Richardson; RL; damped Richardson-Lucy*

An iterative deconvolution with a known point spread function; it has been applied to projections and to whole volumes.
A damped variant takes a damping threshold and a noise array from a homogeneous region. [Zhang et al. 2014](../sources/p/psf-modeling-image-restoration-cone-beam-ct_zhang_2014.md) [Song et al. 2022](../sources/v/volume-deconvolution-measured-psf-ct-calcification_song_2022.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Ring artefact

*Also: ring artefacts; ring artifact; ring artifacts; stripe artefact; stripe artefacts; Ringartefakt; artefact en anneaux*

Rings centred on the rotation axis in reconstructed slices, caused by detector pixels whose response is not fully corrected; in the sinogram they are straight stripes.
[Vågberg et al. 2017](../sources/r/ring-artifact-removal-scintillator-variations_vagberg_2017.md) [Wedekind et al. 2023](../sources/r/ring-artifact-correction-feature-sensitive_wedekind_2022.md)

Main article: [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md)

### Ringing

*Also: ringing artefact*

Oscillations of grey values next to sharp edges, which sharpening or deconvolution can produce. (general definition)
One volume deconvolution source names it as a risk for edges and small objects. [Song et al. 2022](../sources/v/volume-deconvolution-measured-psf-ct-calcification_song_2022.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)
