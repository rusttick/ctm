[Home](../README.md) › [Stages](README.md) › C — Geometry calibration

# Geometry calibration (stage C)

Geometry calibration finds where the X-ray source, the rotation axis and the detector really are, and how the detector is turned, for every image of the scan.
The reconstruction assumes this geometry, so an error in it distorts the volume and shifts or scales every measured dimension.

Previous: [stage B (projection correction)](B-projection-correction.md) · Next: [stage D (reconstruction)](D-reconstruction.md) · Works on: [D0 (raw projections)](../data-levels/D0-raw-projections.md); [D1 (corrected projections)](../data-levels/D1-corrected-projections.md) if projections of a calibration object are delivered

## In brief

- [Geometry calibration](../glossary/g.md#geometry-calibration) estimates distances, offsets and [tilts](../glossary/d.md#detector-tilt), either as a few parameters for a circular scan or as a full geometry per [projection](../glossary/p.md#projection).
- Most methods image a [phantom](../glossary/p.md#phantom) of beads or balls; others fit a known object, sharpen the image, or use recorded detector motion.
- A projection-based calibration cannot fix the global scale of the volume without outside knowledge; scale is [stage G (scale correction)](G-scale-correction.md).
- Geometry errors are carried into [uncertainty](../glossary/u.md#uncertainty) by two model-based routes: a cheap edge-displacement model and [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction).
- Open code covers centre-of-rotation finding and geometry description, not phantom-based [cone beam](../glossary/c.md#cone-beam) calibration.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): bead and ball phantoms, [bundle adjustment](../glossary/b.md#bundle-adjustment), known-object fits, differentiable per-view poses, view-dependent detector offsets.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): the same, applied to projections of a calibration object if the system delivers them (the stage map tags this stage as needing D0).
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): not applicable; geometry recalibration is lost once the volume exists. The substitute is [stage G (scale correction)](G-scale-correction.md).
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md), [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): not applicable (lost).

## Describing the geometry

- A circular cone-beam scan can be described by a few numbers: detector size and pixel size, [source-to-object distance](../glossary/s.md#source-to-object-distance), [object-to-detector distance](../glossary/o.md#object-to-detector-distance) and the list of angles
  [van Aarle et al. 2016](../sources/a/astra-toolbox-fast-flexible_vanaarle_2016.md).
  - This form cannot [express](../glossary/e.md#express) detector tilt or shift without interpolating the projections, which the authors say introduces inaccuracies.
- The [vector geometry](../glossary/v.md#vector-geometry) form gives four 3D vectors per projection (source, detector centre, two pixel axes), 12 numbers, so tilt, shift and any [trajectory](../glossary/t.md#trajectory) fit directly
  [van Aarle et al. 2016](../sources/a/astra-toolbox-fast-flexible_vanaarle_2016.md).
- A middle form uses nine named parameters per projection, stored only when they vary, plus a 3×4 [projection matrix](../glossary/p.md#projection-matrix) for each view [RTK Consortium 2026](../sources/r/rtk-3d-circular-geometry_rtk_2026.md).
- Since version 3, every TIGRE geometry parameter except volume and detector size may be given per projection [Biguri et al. 2025](../sources/t/tigre-v3-iterative-toolbox_biguri_2025.md).
- One paper gives the exact conversion between a projection matrix and the vector form [Graetz (Dittmann) 2021](../sources/c/cone-beam-autocalibration-vector-geometry_graetz_2021.md).
  - It states what a projection matrix cannot fix: the length unit and object scale, the zero angle, the origin along the axis, and a joint change of detector scale and distance.
  - Detector tilt towards the rotation axis is poorly determined; resolving these needs prior knowledge of the sample or the detector.
- No data container requires per-projection geometry, and conversions between conventions exist only pairwise ([Describing projection geometry in files](../topics/ct-data-formats/projection-geometry-conventions.md)).

## Method families

### Reference-object (phantom) methods

- A review groups the methods into imaging of [reference objects](../glossary/r.md#reference-object) and direct measurement with reference instruments [Ferrucci et al. 2015](../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md).
  - Objects: sphere plates for scale, sphere stacks, grids for detector distortion, point markers at several rotation positions, sphere cubes, helices, rings of balls.
  - Many phantom designs come from medical cone-beam CT and are purely geometric, so they transfer.
  - Imaging methods often assume a fixed stage and exactly known markers; traceable geometric calibration was not established at the time.
- Bundle adjustment with a low-cost bead phantom whose bead positions need not be known precisely [Ladikos & Wein 2012](../sources/g/geometric-calibration-bundle-adjustment-cbct_ladikos_2012.md).
  - Bead centres are found to sub-pixel precision; a projection matrix per view is refined, then geometry and bead positions are optimised together.
  - The result is a geometry per projection with no circular-orbit assumption, so reproducible gantry deviations are calibrated.
  - Simulation: 0.1 mm detector pixels, source-to-object 340 mm, [source-to-detector distance](../glossary/s.md#source-to-detector-distance) 530 mm, 5° source tilt, 360 views.
  - Point extraction was expected at 0.1–0.2 px for 5–10 % image noise. One (dental-type) device was tested; beads must show in every view.
- A two-plane phantom with nine ruby balls per plane, calibrated by a [national metrology institute](../glossary/n.md#national-metrology-institute), is imaged at a single rotation position
  [Zhao et al. 2015a](../sources/g/geometric-parameters-two-piece-ball-micro-ct_zhao_2015.md).
  - Source and detector offsets and three tilt angles are estimated iteratively; it converged in 3–5 iterations.
  - The stage is not turned, so rotation-stage errors do not enter. Focal-spot drift is not handled.
- A body of three steel spheres in a printed frame, imaged in about 30 projections, calibrates a freely movable 450 kV set-up without mechanical alignment
  [Zscherpel et al. 2022](../sources/m/mesofocus-450kv-ct-geometric-calibration_zscherpel_2022.md).
  - Example results: a detector shift of about 7.4 px and tilts of about 2.24° and 0.13°. Slides only; no uncertainty analysis of the calibration.
- A hole-grid plate (81 holes of about 1 mm at 5 mm pitch) serves as a reference for detector image distortion [Kajima et al. 2014](../sources/d/detector-distortion-reference-xct_kajima_2014.md).
  - Calibrated on an optical [coordinate measuring machine](../glossary/c.md#coordinate-measuring-machine): largest deviation from nominal 13 µm, expanded uncertainty 5 µm (k = 2).

### Known-object fit

- Five fan-beam geometry parameters are found by maximising the cross-correlation between a known-size object and its reconstruction
  [Senchukova et al. 2022](../sources/g/geometry-parameter-estimation-sparse-xray-log-imaging_senchukova_2022.md).
  - Several parameter sets gave almost equal scores and adequate reconstructions, so the aim is image quality, not unique parameters.
  - The scanner images sawmill logs; the method is object-agnostic, two-dimensional, and the calibration object must be scanned with the part.

### Self-calibration from the image

- An analytic gradient of [forward projection](../glossary/f.md#forward-projection) and [back-projection](../glossary/b.md#back-projection) with respect to pose allows per-view calibration by optimising image sharpness
  [Jiang et al. 2025](../sources/d/differentiable-projector-rigid-motion-geometry_jiang_2025.md).
  - It covers six [degrees of freedom](../glossary/d.md#degrees-of-freedom) per view (three shifts, three rotations); nine degrees, including detector parameters, are future work.
  - For [registration](../glossary/r.md#registration) it was about 8 times faster than an existing differentiable projector at comparable accuracy (authors).
  - The sharpness objective can be non-convex, which limits the capture range. Tests were on medical C-arm style orbits.
- Calibration from rotating markers of unknown position is the method of one paper; the research records its geometry results only [Graetz (Dittmann) 2021](../sources/c/cone-beam-autocalibration-vector-geometry_graetz_2021.md).
- [Self-calibration](../glossary/s.md#self-calibration) from projections alone appears in further papers that were not read (see gaps).

### Per-view geometry in the forward model

- [Detector shifting](../glossary/d.md#detector-shifting) moves the detector between views to reduce rings; the motion varies per view and cannot be described by fixed offsets
  [Topcicek et al. 2026](../sources/m/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.md).
  - The recorded displacement of each view enters the projector of a [model-based iterative reconstruction](../glossary/m.md#model-based-iterative-reconstruction); projections are not interpolated.
  - On an industrial data set (1080 views): forward-projection [NRMSE](../glossary/n.md#normalised-root-mean-square-error) 0.0338; volume [SSIM](../glossary/s.md#structural-similarity-index) 0.9404 and NRMSE 0.0406, against 0.5396 and 0.1740 with a fixed detector.
- Both this source and bundle adjustment give geometry per view, which a circular-orbit file format cannot record.

### Drift and focal spot

- [Thermal drift](../glossary/t.md#thermal-drift) moves the [focal spot](../glossary/f.md#focal-spot) and the manipulator during a scan; one correction re-takes the first projection at the end [de Oliveira et al. 2014](../sources/t/thermal-drift-geometric-errors-ct_deoliveira_2014.md).
  Details are on [Projection correction (stage B)](B-projection-correction.md).
- The research found no readable source that estimates focal-spot movement from the projections.

### Sensitivity to geometry errors

- Simulated sensitivity charts show how each geometry error moves distance and [form errors](../glossary/f.md#form-error) on a sphere object, by stage position, detector position and detector size
  [Muralikrishnan et al. 2021b](../sources/x/xct-sensitivity-geometry-errors-nistir8393_muralikrishnan_2021.md).
  - Near and far positions gave the highest sensitivities; some errors cause no distance error and others no form error, so both must be tested.

## Open-source tools

- [CIL](../software/cil.md) (Apache-2.0): [centre of rotation](../glossary/c.md#centre-of-rotation) correctors (image sharpness, cross-correlation) and a [laminography](../glossary/l.md#laminography) geometry corrector.
- [tomopy](../software/tomopy.md) (BSD-style Argonne licence with a marking clause): centre finding and alignment.
- [tomosipo](../software/tomosipo.md) (GPL-3.0-only) and [RTK](../software/rtk.md) (Apache-2.0): geometry description layers.
- [XCal](../software/xcal.md) (BSD-3-Clause) calibrates the spectrum, not the geometry.
- No open code was found for phantom-based cone-beam geometry calibration.

## Uncertainty

- A cheap model forward-projects CAD surface points with the nominal geometry and back-projects them with a misaligned one, giving the edge shift each geometry error causes
  [Ametova et al. 2018](../sources/g/geometry-misalignment-uncertainty-model-ct_ametova_2018.md).
  - One run took about 1 s against tens of minutes to hours for a full simulated scan; only a sphere object and some parameters were tested.
- [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction) samples the geometry parameters from their uncertainty and reconstructs again for each trial [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md).
  The result, a grey-value interval per [voxel](../glossary/v.md#voxel), is described on [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md).
- Where the chain breaks: no exported volume in any source carries the per-voxel spread, and at [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) the geometry can no longer be recalibrated.

## Gaps and open questions

- No open code for phantom-based cone-beam calibration.
- No readable source on estimating drift or focal-spot movement from projections.
- Not read (paywalled or blocked): projection-only self-calibration (Patel 2009; Meng 2012); self-calibration of geometric and radiometric parameters (Wein 2011); calibration from [sinogram](../glossary/s.md#sinogram) symmetry (Cai 2017).
- Several sources are medical or use wood; transfer to laboratory industrial scanners is stated by the authors only for some.

## See also

- [Projection correction (stage B)](B-projection-correction.md) — the other projection-side stage.
- [Reconstruction (stage D)](D-reconstruction.md) — where the calibrated geometry is used.
- [Scale correction (stage G)](G-scale-correction.md) — fixing the voxel scale when geometry cannot be recalibrated.
- [Objects for geometry and voxel-size calibration](../topics/reference-objects/geometry-calibration-objects.md) — point-marker phantoms, hole-grid foils and plates, and multi-sphere standards for geometry.
- [Describing projection geometry in files](../topics/ct-data-formats/projection-geometry-conventions.md) — how data formats describe projection geometry, as circular or per-projection parameters.
- [Test positions and sensitivity to geometry errors](../topics/ct-standards-and-verification/ct-test-positions-and-geometry-errors.md) — how geometry errors show up in acceptance-test results.
- [Focal spot, geometric unsharpness and source stability](../topics/xray-physics-and-material-limits/focal-spot-and-source-stability.md) — drift of the focal spot and stability of the source.
- [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md) — Monte Carlo reconstruction over geometry parameters.

## Sources

- [Ametova et al. 2018](../sources/g/geometry-misalignment-uncertainty-model-ct_ametova_2018.md) — A computationally inexpensive model for estimating dimensional measurement uncertainty due to X-ray computed tomography instrument misalignments
- [Biguri et al. 2025](../sources/t/tigre-v3-iterative-toolbox_biguri_2025.md) — TIGRE v3: Efficient and easy to use iterative computed tomographic reconstruction toolbox for real datasets
- [CIL](../software/cil.md)
- [de Oliveira et al. 2014](../sources/t/thermal-drift-geometric-errors-ct_deoliveira_2014.md) — Characterization and Correction of Geometric Errors Induced by Thermal Drift in CT Measurements
- [Ferrucci et al. 2015](../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md) — Towards geometrical calibration of x-ray computed tomography systems — a review
- [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) — Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography
- [Graetz (Dittmann) 2021](../sources/c/cone-beam-autocalibration-vector-geometry_graetz_2021.md) — Auto-calibration of cone beam geometries from arbitrary rotating markers using a vector geometry formulation of projection matrices
- [Jiang et al. 2025](../sources/d/differentiable-projector-rigid-motion-geometry_jiang_2025.md) — Differentiable forward and back-projector for rigid motion estimation in X-ray imaging
- [Kajima et al. 2014](../sources/d/detector-distortion-reference-xct_kajima_2014.md) — 画像測定機によるX線CT装置用検出器画像ひずみ基準器の評価 [Evaluation of a reference for X-ray CT detector distortion using a CMM with an imaging probing system]
- [Ladikos & Wein 2012](../sources/g/geometric-calibration-bundle-adjustment-cbct_ladikos_2012.md) — Geometric calibration using bundle adjustment for cone-beam computed tomography devices
- [Muralikrishnan et al. 2021b](../sources/x/xct-sensitivity-geometry-errors-nistir8393_muralikrishnan_2021.md) — Sensitivity to X-ray computed tomography instrument geometry errors as a function of rotation stage position, detector position, and detector size
- [RTK](../software/rtk.md)
- [RTK Consortium 2026](../sources/r/rtk-3d-circular-geometry_rtk_2026.md) — 3D projection geometry (ThreeDCircularProjectionGeometry)
- [Senchukova et al. 2022](../sources/g/geometry-parameter-estimation-sparse-xray-log-imaging_senchukova_2022.md) — Geometry parameter estimation for sparse X-ray log imaging
- [tomopy](../software/tomopy.md)
- [tomosipo](../software/tomosipo.md)
- [Topcicek et al. 2026](../sources/m/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.md) — Model-based iterative reconstruction with view-dependent detector displacements for cone-beam CT. arXiv:2609.22032 (18 Sep 2026)
- [van Aarle et al. 2016](../sources/a/astra-toolbox-fast-flexible_vanaarle_2016.md) — Fast and flexible X-ray tomography using the ASTRA toolbox
- [XCal](../software/xcal.md)
- [Zhao et al. 2015a](../sources/g/geometric-parameters-two-piece-ball-micro-ct_zhao_2015.md) — Geometric parameters estimation and calibration in cone-beam micro-CT. Sensors 15(9):22811-22825
- [Zscherpel et al. 2022](../sources/m/mesofocus-450kv-ct-geometric-calibration_zscherpel_2022.md) — Neue Möglichkeiten für die CT durch Mesofocus-Röhren mit 450 kV [New possibilities for CT with 450 kV mesofocus tubes]

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row C
- [areas/T08/digest.md](../../areas/T08/digest.md) — topics 2 (drift) and 5; cross-area notes; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 2.1 row C and the "C:" source list; § 3.1 step 4; § 3.2 step 4; § 4.1 row "C, D"; § 5.2; § 5.3 row on self-calibration; § 5.4; § 6
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T08 (C); § 5.1 block T08 (P0-04)
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; topic "Geometry calibration (C)"

<!-- referenced-by:start -->
## Referenced by

- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md)
- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [CT data formats and metadata](../topics/ct-data-formats/README.md)
- [CT standards and performance verification](../topics/ct-standards-and-verification/README.md)
- [Describing projection geometry in files](../topics/ct-data-formats/projection-geometry-conventions.md)
- [Focal spot, geometric unsharpness and source stability](../topics/xray-physics-and-material-limits/focal-spot-and-source-stability.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: O](../glossary/o.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: V](../glossary/v.md)
- [Objects for geometry and voxel-size calibration](../topics/reference-objects/geometry-calibration-objects.md)
- [Processing stages](README.md)
- [Projection correction (stage B)](B-projection-correction.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reconstruction (stage D)](D-reconstruction.md)
- [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Scale correction (stage G)](G-scale-correction.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Test positions and sensitivity to geometry errors](../topics/ct-standards-and-verification/ct-test-positions-and-geometry-errors.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md)
<!-- referenced-by:end -->
