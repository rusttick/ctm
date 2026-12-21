[Home](../README.md) › [Glossary](README.md) › D

# Glossary: D

### Dark field

*Also: dark fields; dark image; dark frame; offset image; offset correction; Dunkelbild*

An image taken without X-rays, giving each pixel's signal with no radiation; it is subtracted before the flat-field division.
One practice paper counts this offset correction as part of detector calibration. [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md)

Main article: [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md)

### Data fusion

*Also: fusion; multi-scan fusion; Datenfusion; image-domain fusion*

Combining several data sets of the same part into one result that is better than each alone in some respect. (general definition)
In CT it ranges from one joint reconstruction of scans at several poses to correcting a dense point cloud with sparse, more accurate points. [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md) [Ding et al. 2020](../sources/g/gp-multisensor-fusion-complex-surfaces_ding_2020.md)

Main article: [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)

### Datum

*Also: datums; datum feature; datum features; datum plane; datum planes; datum target*

A reference (plane, axis, point) established from a real feature of the part, from which other features are located and toleranced. (general definition)
ISO 5459 sets out how datums and datum systems are specified. [ISO 5459:2024](../sources/i/iso-5459-datums-datum-systems_iso_2024.md)

Main article: [Datum and best-fit alignment](../stages/datum-and-best-fit-alignment.md)

### Datum reference frame

*Also: DRF; datum system; datum systems; datum coordinate system*

A coordinate system built from up to three datums taken in order of precedence: primary, secondary, tertiary. (general definition)
One paper breaks it into a point, a line through the point and a plane containing the line. [Wu & Gu 2016](../sources/d/drf-composition-principle_wu_2016.md)

Main article: [Datum and best-fit alignment](../stages/datum-and-best-fit-alignment.md)

### Deconvolution

*Also: deconvolve; deconvolved; deconvolving; Entfaltung*

Undoing a blur of an image or volume with the help of a model of the blur, usually a point spread function.
It sharpens edges but can amplify noise and cause ringing. [Zhang et al. 2014](../sources/p/psf-modeling-image-restoration-cone-beam-ct_zhang_2014.md) [Song et al. 2022](../sources/v/volume-deconvolution-measured-psf-ct-calcification_song_2022.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Denoising

*Also: denoise; denoised; denoiser; noise reduction*

Reducing random noise in an image or volume while keeping its structures. (general definition)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Detector lag

*Also: lag; afterglow; ghosting*

A residual signal that stays in the detector after an exposure and appears in later frames.
In amorphous-silicon panels it is several percent, mainly from trapped charge, and causes ghosting and a "radar" artefact. [Starman et al. 2012](../sources/d/detector-lag-forward-bias-a-si-flat-panel_starman_2012.md)

Main article: [Projection correction (stage B)](../stages/B-projection-correction.md)

### Detector shifting

*Also: detector shift; detector displacement*

Moving the detector by small amounts between views so that pixel errors do not add up to rings.
The shift differs per view in both directions, so the reconstruction must know it for every view. [Topcicek et al. 2026](../sources/m/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Detector tilt

*Also: detector slant; detector skew; in-plane rotation; out-of-plane angle*

A rotation of the detector away from its ideal orientation, about any of its three axes.
Tilt towards the rotation axis is poorly determined from projections alone. [Graetz (Dittmann) 2021](../sources/c/cone-beam-autocalibration-vector-geometry_graetz_2021.md) [Ferrucci et al. 2015](../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Dice score

*Also: Dice; Dice coefficient; DSC; Dice similarity coefficient; Dice loss*

A measure of the overlap between two segmentations, from 0 (none) to 1 (identical). (general definition)
Several segmentation sources report it; one finds that networks trained with a Dice loss give overconfident probabilities. [Grolig et al. 2025](../sources/h/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.md) [Mehrtash et al. 2020](../sources/c/confidence-calibration-segmentation_mehrtash_2020.md)

Main article: [Learned segmentation](../stages/learned-segmentation.md)

### Digital volume correlation

*Also: DVC; volume correlation*

Matching sub-volumes of two 3D images to measure displacement and strain fields, for example in deforming materials. [SPAM](../software/spam.md)
On CAD-versus-CT pairs it lost accuracy because the two volumes' grey values correlate poorly. [Chand et al. 2025](../sources/d/dl-3d-volume-correlation-am-xct_chand_2025.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### DIRECTT

*Also: direct iterative reconstruction of computed tomography trajectories*

An iterative reconstruction algorithm that builds the image pixel by pixel from back-projections. [DIRECTT reconstruction GUI](../software/directt-reconstruction-gui.md)
Combined with a model of cone-beam artefacts, it removed the grey-value fall-off along the axis of a circular scan. [Magkos et al. 2021](../sources/c/cone-beam-artefacts-directt_magkos_2021.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Dual contouring

*Also: DC; manifold dual contouring*

A mesh extraction method that places one vertex inside each grid cell, where an error function built from the cell's edge crossings and normals is smallest, so sharp edges and corners are kept. [Ju et al. 2002](../sources/d/dual-contouring-hermite-data_ju_2002.md)
The manifold variant allows several vertices per cell so that the output is always a closed manifold. [Schaefer et al. 2007](../sources/m/manifold-dual-contouring_schaefer_2007.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Dual-energy CT

*Also: DECT; dual energy*

Scanning the same part at a low and a high X-ray energy and combining the two results.
In one industrial workflow the two volumes are registered and fused, each contributing where its edges are reliable. [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md)

Main article: [Multi-material interfaces](../stages/multi-material-interfaces.md)
