[Home](../README.md) › [Glossary](README.md) › H

# Glossary: H

### Half-value layer

*Also: HVL; half-value layers; first HVL*

The thickness of a reference material that halves the beam's intensity; a one-number description of beam quality. (general definition)
SpekPy Web estimates the first HVL within 1.1–3.5 % of international reference beam qualities. [Vorbau & Poludniowski 2024](../sources/s/spekpy-web-spectrum-calculations_vorbau_2024.md)

Main article: [X-ray tubes and spectrum models](../topics/xray-physics-and-material-limits/xray-tubes-and-spectrum-models.md)

### Hash

*Also: hash value; hashes; cryptographic hash; content hash; SHA-256; hash function*

A short fixed-length value computed from data, which changes completely if the data change in any way. (general definition)
One inspection ledger binds stored images to their records by a SHA-256 hash. [Hafez et al. 2026](../sources/b/bladechain-engine-blade-inspection-traceability_hafez_2026.md)

Main article: [Provenance and integrity of result records](../stages/result-record-provenance-and-integrity.md)

### Hash chain

*Also: hash chains; hash-chained ledger; hash-chained log*

A log in which each entry includes the hash of the one before, so that any change, insertion or deletion breaks the chain when it is checked. [Nakrani 2026](../sources/a/auditweave-tamper-evident-evidence-layer_nakrani_2026.md)
Someone able to recompute the whole chain can defeat it, so the newest hash must be anchored elsewhere.

Main article: [Provenance and integrity of result records](../stages/result-record-provenance-and-integrity.md)

### Hausdorff distance

*Also: symmetric Hausdorff distance; Hausdorff*

The largest distance from a point on one surface to the nearest point on the other, taken both ways. (general definition)
It is used to compare iso-surface methods with analytic shapes; quadric decimation does not bound it. [Patera & Skala 2004](../sources/c/comparison-isosurface-extraction-methods_patera_2005.md) [Garland & Heckbert 1997](../sources/s/surface-simplification-quadric-error-metrics_garland_1997.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### HDF5

*Also: Hierarchical Data Format 5; HDF; HDF5 file*

A binary container format for many named, typed arrays with attributes in one file, with optional chunking and compression. [HDF5 format specification](../sources/h/hdf5-file-format-specification-4_hdfgroup_2026.md)
NeXus, Data Exchange and netCDF-4 are built on it.

Main article: [HDF5, NeXus and Data Exchange](../topics/ct-data-formats/hdf5-nexus-and-data-exchange.md)

### Header

*Also: headers; file header; detached header; detached headers; text header*

The part of a file, or a separate small file, that describes the data: type, size, byte order and often spacing and origin. (general definition)
A detached NRRD or MetaImage header can describe an existing RAW file without changing it. [NRRD definition (Kindlmann)](../sources/n/nrrd-format-definition_kindlmann_2005.md) [MetaIO documentation](../sources/m/metaio-metaimage-documentation_itk_2012.md)

Main article: [RAW volumes and volume headers](../topics/ct-data-formats/raw-and-volume-headers.md)

### Heel effect

The variation of intensity and spectrum across the beam with the direction in which X-rays leave the target. (general definition)
SpekPy v2 models it; for industrial reflection targets it is barely quantified. [Poludniowski et al. 2021](../sources/s/spekpy-v2-toolkit-spectra_poludniowski_2021.md)

Main article: [X-ray tubes and spectrum models](../topics/xray-physics-and-material-limits/xray-tubes-and-spectrum-models.md)

### Helical scan

*Also: helical; helical CT; helical scanning; helical scans*

A scan in which the object moves along the rotation axis while it turns, so the source traces a helix around it. (general definition)
The ISO CT draft lists it among the scan modes it covers. [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md)

Main article: [Acceptance and reverification test documents for CT](../topics/ct-standards-and-verification/ct-acceptance-test-documents.md)

### Hermite data

The points where a surface crosses the edges of a grid, each with the surface normal there; dual contouring builds its mesh from them. [Ju et al. 2002](../sources/d/dual-contouring-hermite-data_ju_2002.md)
A sampled CT volume gives grey values, so these data must come from a sub-voxel surface model.

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Hertzian deformation

*Also: Hertz correction; ヘルツの弾性変形*

The elastic flattening where a probe or anvil presses on a curved surface, which shortens a contact measurement. (general definition)
One sphere-diameter machine corrects for it at 0.7 N gauging force. [Kondo 2022](../sources/s/sphere-diameter-calibration-micro-cmm_kondo_2022.md)

Main article: [How reference objects are calibrated](../topics/reference-objects/calibrating-reference-objects.md)

### Hessian matrix

*Also: Hessian; Hessian eigenvalue; Hessian eigenvalues*

The matrix of second derivatives of the grey values at a point; its eigenvalues show whether the local structure is a line, a plane or a blob. (general definition)
A fibre-tracking method separates fibre from matrix voxels by its smallest eigenvalue. [Martulli et al. 2025](../sources/f/fibre-length-orientation-automated-microct-sfrp_martulli_2025.md)

Main article: [Fibre orientation and length](../stages/fibre-orientation-and-length.md)

### Hidden defect

*Also: hidden defects; explicit defect; apparent defect; скрытый дефект; явный дефект; skrytá vada; zjevná vada*

A defect that cannot be seen without special means, as opposed to an explicit or apparent one.
Russian and Czech casting practice use this split; many die-casting defects stay hidden until machining or leak testing. [Chechukha & Sadokha 2023](../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md) [Jakubec 2015](../sources/s/steel-casting-defects-classification_jakubec_2015.md)

Main article: [Defect, imperfection, flaw and discontinuity](../topics/defects-by-material-and-process/defect-imperfection-flaw-vocabulary.md)

### Hierarchical segmentation

*Also: ultrametric watershed; ultrametric watersheds; watershed cut; watershed cuts; segmentation hierarchy*

A nested series of segmentations from fine to coarse, made by merging small regions step by step.
One paper proves that every such hierarchy corresponds to an ultrametric watershed, so a watershed can compute it; picking a level needs an outside criterion. [Najman 2011](../sources/u/ultrametric-watersheds-hierarchical-segmentations_najman_2011.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### High-pressure die casting

*Also: HPDC; high-pressure die-cast; die casting; die-cast*

Casting by forcing molten metal into a steel mould under high pressure; it is prone to gas and shrinkage porosity. (general definition)
One study compared radiography, metallography and CT of porosity in die-cast A356 aluminium. [Nourian-Avval & Fatemi 2020](../sources/p/porosity-hpdc-metallography-radiography-microct_nourian-avval_2020.md)

Main article: [Defect criticality and acceptance](../stages/defect-criticality-and-acceptance.md)

### Hit/miss data

*Also: hit/miss; hit-miss; hit/miss POD*

Inspection results recorded only as found or not found for each flaw of known size; a POD curve is then fitted to these binary calls.
A NASA guide asks for 60 flaws in a hit/miss study, against 40 for signal response. [NASA Engineering and Safety Center 2022](../sources/p/pod-nasa-nde-standard-study_nesc_2022.md) [Le Gratiet et al. 2016](../sources/m/model-assisted-pod-metamodel-methodology_le-gratiet_2016.md)

Main article: [Probability of detection](../stages/probability-of-detection.md)

### Hole artefact

*Also: hole artefacts; 圆孔伪影*

A beam-hardening artefact in which dark bands between holes in a dense part cross and form regular spots that can be mistaken for real features. [Chen et al. 2016](../sources/b/beam-hardening-new-manifestation-correction_chen_2016.md)

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)

### Hole plate

*Also: hole plates; Lochplatte; ホールプレート; 穴空き平板ゲージ; 孔板标准器*

A plate with an array of holes whose positions and diameters are calibrated, used to test length and size measurement. (general definition)
A calibrated aluminium hole plate with 56 holes served to separate physical effects in CT simulations. [Yosifov et al. 2026](../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md)

Main article: [Hole plates, calotte standards and step gauges](../topics/reference-objects/hole-plates-and-step-gauges.md)

### Hole-grid standard

*Also: hole grid; hole grids; hole grid standard; HGS; grid standard*

A thin foil with a calibrated grid of holes, imaged in radiographs to measure the magnification and so the voxel size. [Neuschaefer-Rube et al. 2022](../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md)

Main article: [Scale correction (stage G)](../stages/G-scale-correction.md)

### Hot tear

*Also: hot tears; hot crack; strappi a caldo; горячая трещина*

A crack that forms in a casting while it is still hot and weak, as it shrinks against a restraint. (general definition)
Hot tears and cracks are type I of the twelve surface-irregularity types for steel castings. [MSS SP-55-2011](../sources/m/mss-sp-55-steel-castings-visual-surface-irregularities_mss_2011.md)

Main article: [Casting defects](../topics/defects-by-material-and-process/casting-defects.md)

### Hough transform

*Also: Hough; sequential Hough transform*

A detection method in which each data point votes for all shapes it could belong to; shapes with many votes are found. (general definition)
One paper finds cylinders in point clouds in two low-dimensional steps: axis direction, then centre and radius. [Rabbani & van den Heuvel 2005](../sources/h/hough-transform-cylinders-point-clouds_rabbani_2005.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Hounsfield unit

*Also: HU; Hounsfield units; nominal HU; CT number*

A medical grey-value scale on which water is 0 and air is −1000. (general definition)
It is DICOM's default rescale type for CT; one source states that industrial CT systems are not calibrated to it. [DICOM PS3](../sources/d/dicom-ps3_nema_2026.md) [Song 2026](../sources/h/heritage-ct-dicom-pipeline_song_2026.md)

Main article: [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md)

### Hourglass standard

*Also: hourglass; hourglass artefact; hourglass standards*

A structural-resolution standard of two equal spheres touching; the size of the blurred neck where they meet measures resolution. [Moroni & Petrò 2018](../sources/p/performance-verification-3d-xct-discussion_moroni_2018.md) [Zanini 2017](../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md)

Main article: [Objects for resolution, image quality and the focal spot](../topics/reference-objects/resolution-and-image-quality-objects.md)

### Human-readable form

*Also: human-readable; human-readable part; human-readable rendering; human-viewable*

A version of a digital certificate meant for people, such as an embedded PDF or a rendered view, beside the data meant for machines. [Wiedenhöfer et al. 2019](../sources/d/dcc-universal-structure_wiedenhoefer_2019.md)

Main article: [The digital calibration certificate: concept and structure](../topics/digital-quality-infrastructure/dcc-concept-and-structure.md)
