[Home](../README.md) › [Stages](README.md) › I — Surface determination

# Surface determination (stage I)

[Surface determination](../glossary/s.md#surface-determination) finds where the surface of a part lies inside a CT volume, usually to a fraction of a [voxel](../glossary/v.md#voxel), and turns it into surface points.
Almost every dimension measured by CT is computed from these points, so the method and its settings move the measured sizes directly.

Previous: [stage H (interpolation and sampling)](H-interpolation.md) · Next: [stage J (segmentation)](J-segmentation.md) · Works on: [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md)

## In brief

- Published methods fall into three groups: thresholds, region methods and boundary (edge) methods.
  Points are then extracted by [marching cubes](../glossary/m.md#marching-cubes), a [gravity-centre algorithm](../glossary/g.md#gravity-centre-algorithm) or a [gradient maximum along the normal](../glossary/g.md#gradient-maximum-along-the-normal).
- The choice of [global threshold](../glossary/g.md#global-threshold) alone shifts measured diameters and can turn a passed [acceptance test](../glossary/a.md#acceptance-test) into a failed one.
- Local and edge-based methods aim at a [sub-voxel](../glossary/s.md#sub-voxel) position taken from the grey-value profile across the edge.
- An [edge offset](../glossary/e.md#edge-offset) remains even in ideal simulation, and its direction depends on [beam-hardening correction](../glossary/b.md#beam-hardening-correction).
- Interfaces between two materials, and edge fringes from [phase contrast](../glossary/p.md#phase-contrast), are covered on their own pages.
- Quality values and probabilities exist per point or per cell, but no source turns them into a [traceable](../glossary/m.md#metrological-traceability) [standard uncertainty](../glossary/s.md#standard-uncertainty) per point.
- Open code covers only generic thresholds and gradient filters.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): all D2 options on one's own reconstruction.
  In addition, a model of edge position in the [projections](../glossary/p.md#projection), and [dual-energy CT](../glossary/d.md#dual-energy-ct) fusion of two scans.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): all D2 options on one's own reconstruction; [phase retrieval](../glossary/p.md#phase-retrieval) can be applied to the projections first.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): global [ISO50 threshold](../glossary/i.md#iso50-threshold); local adaptive and iterative local thresholds; gradient maxima; [watershed](../glossary/w.md#watershed) with [elastic surface nets](../glossary/e.md#elastic-surface-nets);
  per-point [quality values](../glossary/l.md#local-quality-value); [level-crossing probability](../glossary/l.md#level-crossing-probability); voxel distributions from [Bayesian reconstruction](../glossary/b.md#bayesian-reconstruction).
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2. No source studies how post-processing moves the surface position.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): not applicable. The surface already exists, made by the system's own method with its own parameters.

## Method families

### Global thresholds

- A global threshold uses one [grey value](../glossary/g.md#grey-value) for the whole volume.
  ISO50 takes the value halfway between the background and material peaks of the histogram [Moroni & Petrò 2016](../sources/t/threshold-performance-verification-ct_moroni_2016.md).
- The [Otsu method](../glossary/o.md#otsu-method) is another global choice [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md).
- Five threshold strategies were applied to the same scans of ruby spheres and carbon-fibre rods (13 µm voxels) [Kraemer & Lanza 2016](../sources/m/measurement-procedure-dimensional-ct_kraemer_2016.md).
  - A fixed ISO50 value gave diameter offsets up to about 18.5 µm.
  - Distances were less affected by the threshold than diameters.
  - A threshold set by hand varied from user to user.
- In a CT acceptance test, the threshold alone decided pass or fail on a micro-CT system [Moroni & Petrò 2016](../sources/t/threshold-performance-verification-ct_moroni_2016.md).
  - With the 50 % threshold, the [probing error](../glossary/p.md#probing-error) of size was 9.9 µm and the length test failed.
  - With the threshold set so that a second calibrated sphere measured right, it was 2.2 µm and the test passed.
- On one workpiece, a global Otsu threshold left holes in the surface [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md).

### Local adaptive and iterative local thresholds

- A [local adaptive threshold](../glossary/l.md#local-adaptive-threshold) starts from a global surface, often ISO50, and moves each point to a local threshold within a search distance
  [Kraemer & Lanza 2016](../sources/m/measurement-procedure-dimensional-ct_kraemer_2016.md). The adapted strategies agreed well with each other.
- A simulated steel pin inside a steel [step cylinder](../glossary/s.md#step-cylinder) was measured with a local adaptive threshold [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md).
  - A non-zero edge offset remained even with a [monochromatic](../glossary/m.md#monochromatic) source and no [scatter](../glossary/s.md#scatter).
  - Internal and external features had different offsets; with no or over-corrected [beam hardening](../glossary/b.md#beam-hardening) correction the offset flipped or grew.
  - The diameter step where the pin enters the cylinder was about 2.5 µm with no correction, 3.5 µm over-corrected and near zero when optimised.
  - One offset term cannot correct parts where internal and external features coexist.
- [Iterative local thresholding](../glossary/i.md#iterative-local-thresholding) targets thin gaps full of [partial-volume](../glossary/p.md#partial-volume-effect) voxels [Deng et al. 2016](../sources/i/iterative-local-thresholding-fracture_deng_2016.md).
  - A mask around a first gap estimate sharpens the histogram; mask and threshold are iterated until stable.
  - Other methods compared overestimated gap volume by up to 80 % and surface area by up to 60 %.
  - It was developed on limestone cores; the record notes the image-processing method transfers to cracks in engineered parts.

### Gradient-based edge methods

- [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md): a [Canny edge detector](../glossary/c.md#canny-edge-detector) supplies start voxels.
  Each point then moves along the gradient to its maximum, found with a third-order Taylor expansion.
  - Tested on a multi-stepped aluminium part calibrated on a [coordinate measuring machine](../glossary/c.md#coordinate-measuring-machine), [voxel size](../glossary/v.md#voxel-size) about 32 µm.
  - Size errors were comparable with other methods and [form errors](../glossary/f.md#form-error) improved (as stated); one simple geometry only.
- [Busch & Hausotte 2022](../sources/e/edge-detection-surface-determination-ct_busch_2022.md): a 3D [Prewitt operator](../glossary/p.md#prewitt-operator) finds the start contour where no single grey value fits.
  It gives the start contour only; the host software refines it. Details on [Multi-material interfaces](multi-material-interfaces.md).
- [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md): initial surface points move along the normal to the maximum of the gradient magnitude.

### Region methods

- Watershed on the gradient-magnitude image gives a binary volume; constrained elastic [surface nets](../glossary/s.md#surface-nets) then make a smooth mesh that keeps features
  [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md).
  - Against CMM diameters, deviations were tens of µm; on one workpiece the mean deviation to CAD was ±36 µm where Otsu left holes.
- Region growing, marker-controlled watershed and the Chan-Vese [level set](../glossary/l.md#level-set) are named in one classification [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md).
  Level-set methods for CT metrology appear nowhere else in the record.

### Edge-profile model fitting

- An error-function fit to an edge profile gives the edge location and the blur width.
  One source used it to measure [resolution](../glossary/r.md#resolution) on projections and slices [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md).
- Locating CT surfaces by fitting a [point spread function](../glossary/p.md#point-spread-function) or [edge spread function](../glossary/e.md#edge-spread-function) model appeared only in slide material that was not used.
  No peer-reviewed open paper on it was read.

### Interfaces and fringes

- [Multi-material interfaces](multi-material-interfaces.md): edge-based start contours, dual-energy fusion, probability volumes per material, representation vocabulary.
- [Phase-contrast edge effects](phase-contrast-edge-effects.md): refraction fringes at edges in laboratory micro-CT and their removal by phase retrieval.

### Measuring without a surface

- A CT volume can be compared directly with a voxel model of the nominal by normalised [mutual information](../glossary/m.md#mutual-information), skipping surface determination
  [Moroni et al. 2017](../sources/g/gps-verification-additive-manufacturing_moroni_2017.md).
- Whether such a comparison can state [conformity](../glossary/c.md#conformity) is an open question.

## Open-source tools

- [ITK](../software/itk.md) (Apache-2.0), [SimpleITK](../software/simpleitk.md) (Apache-2.0) and [scikit-image](../software/scikit-image.md) (BSD-3-Clause) offer generic thresholds (including Otsu) and gradient filters.
- [tomopy](../software/tomopy.md) (BSD-style licence with a marking clause) and [CIL](../software/cil.md) (Apache-2.0) have Paganin-type phase-retrieval processors for projections.
- No open code was found for sub-voxel surface determination with per-point [uncertainty](../glossary/u.md#uncertainty), or for point spread or edge spread function fitting.

## Uncertainty

- What this stage can produce, each from its own source (details on [Uncertainty of the surface position](surface-position-uncertainty.md)):
  - a heuristic local quality value per surface point [Fleßner et al. 2014a](../sources/l/local-quality-value-surface-points-ct_flessner_2014.md);
  - a level-crossing probability per cell from per-voxel mean and [covariance](../glossary/c.md#covariance) [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md);
  - the difference between [interpolation](../glossary/i.md#interpolation) orders per vertex [Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md);
  - a model of edge position and blur in the projections [Panas et al. 2020](../sources/u/uncertainty-limits-xray-radiographic-metrology_panas_2020.md).
- Where the chain breaks: no source turns per-voxel variance into a standard uncertainty per surface point with [traceability](../glossary/t.md#traceability).
- Experimental routes treat the surface method as one contributor, for example ISO50 against an offset-compensated method
  [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md).
- At [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md), every contributor based on grey values is lost.

## Gaps and open questions

- Not read (paywalled or blocked): gradient-operator comparisons (Ontiveros 2018; Jiménez 2017 in Procedia Manufacturing and Jiménez 2020; Torralba 2018; Yagüe-Fabra 2018).
- Also not read: Lifton 2015 on the uncertainty of surface determination; Stopp 2020 on sub-voxel multi-material points; Hiller 2012.
- The research estimates its coverage of openly readable items at about 50 %; the core CT-metrology literature sits behind paywalls.
  German theses and Chinese papers were not searched.
- No source on how post-processing (filters, [denoising](../glossary/d.md#denoising), [deconvolution](../glossary/d.md#deconvolution)) moves the surface position.
- No source on per-point standard uncertainty with traceability; no open code for it.
- How the "pre-knowledge" and CAD qualifiers of the draft acceptance test [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md)
  interact with CAD-based surface determination is open.

## See also

- [Interpolation and sampling (stage H)](H-interpolation.md) — how values between voxel centres are estimated before the surface is placed.
- [Uncertainty of the surface position](surface-position-uncertainty.md) — what the record holds on the uncertainty of surface points.
- [Multi-material interfaces](multi-material-interfaces.md) and [Phase-contrast edge effects](phase-contrast-edge-effects.md) — sub-pages of this stage.
- [Segmentation (stage J)](J-segmentation.md) — dividing the volume into materials, which shares methods with this stage.
- [Surface representation (stage K)](K-surface-representation.md) — turning surface points into a mesh.
- [Acceptance and reverification test documents for CT](../topics/ct-standards-and-verification/ct-acceptance-test-documents.md) — the acceptance tests in which the threshold choice matters.
- [Operator choices in CT performance tests](../topics/ct-standards-and-verification/operator-choices-in-ct-verification.md) — threshold, protocol and prior knowledge as operator choices in performance tests.
- [Metal and multi-material effects](../topics/xray-physics-and-material-limits/metal-and-multi-material-effects.md) — metal next to lighter materials, and phase contrast in laboratory sources.
- [Uncertainty from pixels, voxels and quantisation](../topics/uncertainty-and-conformity/discretisation-and-quantisation-uncertainty.md) — uncertainty from pixel and voxel grids.

## Sources

- [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md) — Data-Driven Computation of Probabilistic Marching Cubes for Efficient Visualization of Level-Set Uncertainty
- [Busch & Hausotte 2022](../sources/e/edge-detection-surface-determination-ct_busch_2022.md) — Application of an edge detection algorithm for surface determination in industrial X-ray computed tomography
- [CIL](../software/cil.md)
- [Deng et al. 2016](../sources/i/iterative-local-thresholding-fracture_deng_2016.md) — Quantifying fracture geometry with X-ray tomography: Technique of Iterative Local Thresholding (TILT) for 3D image segmentation
- [Fleßner et al. 2014a](../sources/l/local-quality-value-surface-points-ct_flessner_2014.md) — Evaluating and visualizing the quality of surface points determined from computed tomography volume data
- [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md) — Analysis and Visualization of Industrial CT Data
- [ISO/DIS 10360-11:2021](../sources/i/iso-dis-10360-11-preview_iso_2021.md) — ISO/DIS 10360-11:2021 — Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the …
- [ITK](../software/itk.md)
- [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md) — Experimental approach for the uncertainty assessment of 3D complex geometry dimensional measurements using computed tomography at the mm and sub-mm scales
- [Kraemer & Lanza 2016](../sources/m/measurement-procedure-dimensional-ct_kraemer_2016.md) — Assessment of the Measurement Procedure for Dimensional Metrology with X-ray Computed Tomography
- [Moroni & Petrò 2016](../sources/t/threshold-performance-verification-ct_moroni_2016.md) — Impact of the threshold on the performance verification of computerized tomography scanners
- [Moroni et al. 2017](../sources/g/gps-verification-additive-manufacturing_moroni_2017.md) — Geometrical product specification and verification in additive manufacturing
- [Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md) — Estimation and Visualization of Isosurface Uncertainty from Linear and High-Order Interpolation Methods
- [Panas et al. 2020](../sources/u/uncertainty-limits-xray-radiographic-metrology_panas_2020.md) — A Systems Approach to Estimating the Uncertainty Limits of X-Ray Radiographic Metrology
- [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md) — A Surface Determination Technique for Dimensional and Geometrical Analysis in Industrial X-ray Computed Tomography
- [scikit-image](../software/scikit-image.md)
- [SimpleITK](../software/simpleitk.md)
- [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md) — Simulation-aided investigation of beam hardening induced errors in CT dimensional metrology
- [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md) — Model-based iterative reconstruction for flat-panel cone-beam CT with focal spot blur, detector blur, and correlated noise
- [tomopy](../software/tomopy.md)

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row I
- [areas/T02/digest.md](../../areas/T02/digest.md) — topics 1–3; terminology; saturation; gaps carried on
- [overviews/T12.md](../../overviews/T12.md) — § 2.3 row I and the "I:" source list; § 3.1 step 10; § 3.3 step 7; § 3.4 step 6; § 3.5; § 4.1 row "H, I"; § 5.2; § 5.4; § 7
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T02; § 5.1 blocks T01 (pre-knowledge qualifiers) and T02
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; topic "Interpolation, surface determination"

<!-- referenced-by:start -->
## Referenced by

- [Beam-hardening correction and material data](beam-hardening-reprojection-and-material-data.md)
- [CT standards and performance verification](../topics/ct-standards-and-verification/README.md)
- [Data quality and limits (stage P)](P-data-quality.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: I](../glossary/i.md)
- [Glossary: L](../glossary/l.md)
- [Glossary: O](../glossary/o.md)
- [Glossary: S](../glossary/s.md)
- [Interpolation and sampling (stage H)](H-interpolation.md)
- [Material and defect coverage](../threads/material-and-defect-coverage.md)
- [Measuring resolution and noise](resolution-and-noise-measurement.md)
- [Multi-material interfaces](multi-material-interfaces.md)
- [Noise and resolution (stage F)](F-noise-and-resolution.md)
- [Operator choices in CT performance tests](../topics/ct-standards-and-verification/operator-choices-in-ct-verification.md)
- [Phase-contrast edge effects](phase-contrast-edge-effects.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Segmentation (stage J)](J-segmentation.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Surface representation (stage K)](K-surface-representation.md)
- [The processing pipeline](../start/pipeline.md)
- [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty from pixels, voxels and quantisation](../topics/uncertainty-and-conformity/discretisation-and-quantisation-uncertainty.md)
- [Uncertainty of the surface position](surface-position-uncertainty.md)
- [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md)
<!-- referenced-by:end -->
