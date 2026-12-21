[Home](../README.md) › [Stages](README.md) › N — Dimensional evaluation

# Dimensional evaluation (stage N)

Dimensional evaluation turns aligned CT data into the numbers of an [inspection report](../glossary/i.md#inspection-report): deviations from the [CAD model](../glossary/c.md#cad-model), sizes, [form errors](../glossary/f.md#form-error), [wall thickness](../glossary/w.md#wall-thickness) and a verdict for each tolerance.
Every such number depends on the fitting rule, filter and sampling used to compute it, so two programs given the same points can report different values.

Previous: [stage M (multi-scan fusion)](M-multi-scan-fusion.md) · Next: [stage O (defects, voids and fill)](O-defects-voids-fill.md) · Works on: [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md), [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md); [D0 (raw projections)](../data-levels/D0-raw-projections.md) and [D1 (corrected projections)](../data-levels/D1-corrected-projections.md) through one's own reconstruction

## In brief

- Nearly all fitting and tolerance sources were written for points from a [coordinate measuring machine](../glossary/c.md#coordinate-measuring-machine); they apply to CT points, but few state a CT link.
- [Least-squares fits](../glossary/l.md#least-squares-fit) have exact reference algorithms; [minimum zone](../glossary/m.md#minimum-zone), [maximum inscribed](../glossary/m.md#maximum-inscribed-fit) and [minimum circumscribed](../glossary/m.md#minimum-circumscribed-fit) fits are harder, and tested software failed on some.
- A deviation to CAD needs a distance to the nominal surface and a sign for inside or outside; defective meshes make the sign hard.
- Wall thickness has several definitions; it is the one topic with methods for voxel grids as well as for meshes.
- For the profile and surface filters of ISO 16610, the record holds one standard preview and one comparison paper.
- No open code was found for minimum-zone fitting, ISO 16610 profile filters, point assignment to STEP faces or warpage.
- Covariances of fitted features can be computed from a point-cloud covariance, but no open source gives that covariance for CT points.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): everything listed for D2 and D4 on one's own reconstruction; in addition, dimensional measurement on radiographs with a model of edge-position [uncertainty](../glossary/u.md#uncertainty) [Panas et al. 2020](../sources/u/uncertainty-limits-xray-radiographic-metrology_panas_2020.md).
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D0.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): deviations measured along CAD normals inside the volume without a mesh [Malik et al. 2008](../sources/v/variance-comparison-volumetric-industrial-ct_malik_2008.md); [conformity](../glossary/c.md#conformity) checked on [grey values](../glossary/g.md#grey-value) against a voxelised [tolerance zone](../glossary/t.md#tolerance-zone), with no surface [Petrò et al. 2021](../sources/s/segmentation-free-ct-geometric-inspection_petro_2021.md); [local thickness](../glossary/l.md#local-thickness) on voxel grids [Dahl & Dahl 2023](../sources/f/fast-local-thickness_dahl_2023.md).
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2; no source studies evaluation on post-processed volumes.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): fitting, tolerance assessment, deviation to CAD, thickness on meshes, [warpage](../glossary/w.md#warpage), filters and sampling. After [stage I (surface determination)](I-surface-determination.md), all of these also apply to data that entered at D2 or D3.

## Method families

### Fitting geometric elements

Details, numbers and tools are on [Fitting geometric elements](fitting-geometric-elements.md).

- A fit replaces a feature's points by an ideal [substitute feature](../glossary/s.md#substitute-feature); the criterion decides which one [Feng & Hopp 1991](../sources/r/review-geometric-tolerancing-theories-algorithms_feng_1991.md).
- Least-squares planes and lines come from a [singular value decomposition](../glossary/s.md#singular-value-decomposition); other elements need iteration from a start value [Shakarji 1998](../sources/l/ls-fitting-nist-ats_shakarji_1998.md) [Forbes 1991](../sources/l/least-squares-best-fit-geometric-elements_forbes_1989.md).
- [Chebyshev fits](../glossary/c.md#chebyshev-fit) have costs with corners and hidden local minima [Shakarji c. 2000](../sources/o/one-two-sided-fitting-algorithms-industrial-software_shakarji_2000.md).
  - Families: mathematical programming, [convex hull](../glossary/c.md#convex-hull) and essential-subset methods [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md), [simulated annealing](../glossary/s.md#simulated-annealing), and [Voronoi diagram](../glossary/v.md#voronoi-diagram) search [Shakarji & Srinivasan 2018](../sources/c/constrained-ls-circles-spheres-algorithms_shakarji_2018.md).
- Cylinders can be found in a [point cloud](../glossary/p.md#point-cloud) by a two-step [Hough transform](../glossary/h.md#hough-transform) before fitting [Rabbani & van den Heuvel 2005](../sources/h/hough-transform-cylinders-point-clouds_rabbani_2005.md).
- Unequal point density biases a discrete least-squares fit unless points are weighted by area [Srinivasan et al. 2012](../sources/e/enduring-appeal-ls-fitting_srinivasan_2012.md).

### Deviation to CAD and tolerance assessment

Details are on [Deviation to CAD and tolerance assessment](deviation-to-cad-and-tolerance-assessment.md).

- The closest point on a [NURBS](../glossary/n.md#nurbs) face is found by iteration from a start point [Beer 2022](../sources/g/geometrical-operations-nurbs-surfaces_beer_2022.md).
- [Generalised winding numbers](../glossary/w.md#winding-number) and offset-surface [signed distance](../glossary/s.md#signed-distance) fields give the sign on meshes with holes or [self-intersections](../glossary/s.md#self-intersection) [Barill et al. 2018](../sources/f/fast-winding-numbers-soups-clouds_barill_2018.md) [Xu & Barbic 2014](../sources/s/signed-distance-fields-polygon-soup_xu_2014.md).
- A tolerance can be assessed as a constrained optimisation: can the nominal be placed so that all points meet the constraints? [Forbes 1999](../sources/g/geometric-tolerance-assessment_forbes_1999.md) [Butler et al. 1994](../sources/a/algorithms-geometric-tolerance-assessment_butler_1994.md)
- ISO [geometrical product specifications](../glossary/g.md#geometrical-product-specifications) (GPS) do not say how to get a single value from most zone tolerances; one paper proposes a definition [Frizza & Balsamo 2024](../sources/m/measurand-iso-gps-verification_frizza_2024.md).
- At D2, conformity can be judged from grey values by [mutual information](../glossary/m.md#mutual-information) with a voxelised nominal [Moroni et al. 2017](../sources/g/gps-verification-additive-manufacturing_moroni_2017.md) [Petrò et al. 2021](../sources/s/segmentation-free-ct-geometric-inspection_petro_2021.md).
- Alignment to datums comes first; see [Datum and best-fit alignment](datum-and-best-fit-alignment.md).

### ISO 16610 filters

Details are on [ISO 16610 profile and surface filters](iso-16610-filters.md).

- These filters split a measured profile or surface into [roughness](../glossary/r.md#roughness), waviness and form; they differ from the filters of [stage D (reconstruction)](D-reconstruction.md), [stage F (noise and resolution)](F-noise-and-resolution.md) and [stage K (surface representation)](K-surface-representation.md).
- The [robust Gaussian regression filter](../glossary/r.md#robust-gaussian-regression-filter) of ISO/TS 16610-31 gives spikes zero weight [ISO/TS 16610-31:2010](../sources/i/iso-ts-16610-31-robust-gaussian-regression-filter_iso_2010.md).
- [Singular spectrum analysis](../glossary/s.md#singular-spectrum-analysis) matched Gaussian-filter roughness values on stylus profiles, not CT [Pang et al. 2025](../sources/s/ssa-roughness-profile-separation_pang_2025.md).

### Wall thickness and warpage

Details are on [Wall thickness and warpage](wall-thickness-and-warpage.md).

- Thickness on a mesh is defined by an inward ray or by the [maximum inscribed sphere](../glossary/m.md#maximum-inscribed-sphere); each fails in known places [Baltadouros & Duflou 2026](../sources/p/process-aware-thickness-analysis-cad_baltadouros_2026.md).
- Other definitions use the [medial axis](../glossary/m.md#medial-axis), the [shape diameter function](../glossary/s.md#shape-diameter-function) or thin-feature maps [Cabiddu & Attene 2017](../sources/e/epsilon-shapes-thin-features_cabiddu_2017.md).
- The [shrinking sphere](../glossary/s.md#shrinking-sphere) algorithm handled meshes of about two million polygons in several minutes [Inui et al. 2016](../sources/s/shrinking-sphere-thickness-3d-objects_inui_2016.md).
- On voxel volumes, a faster local-thickness algorithm avoids dilation with ever larger spheres [Dahl & Dahl 2023](../sources/f/fast-local-thickness_dahl_2023.md).
- Warpage was reduced to five single-number metrics of the deviation from CAD after alignment [Martin et al. 2021](../sources/w/warpage-metrics-composite-components_martin_2021.md).

### Reference data and testing of fitting software

Details are on [Reference data and testing of fitting software](fitting-software-reference-data.md).

- NIST built [reference software](../glossary/r.md#reference-software) and a test service for least-squares fitting [Shakarji 1998](../sources/l/ls-fitting-nist-ats_shakarji_1998.md) [Diaz 1995](../sources/a/atep-cms-algorithm-testing-program_diaz_1995.md).
- [Null-space data generation](../glossary/n.md#null-space-data-generation) makes test data with a known answer without reference software [Cox & Forbes 1999](../sources/s/strategies-testing-form-assessment-software_cox_1999.md) [Cox et al. 2001](../sources/v/validation-cmm-form-assessment-software_cox_2001.md).
- ISO 10360-6 tests only least-squares features [ISO 10360-6:2001](../sources/i/iso-10360-6-gaussian-associated-features-software-test_iso_2001.md); no standard test exists for minimum zone, inscribed or circumscribed fits.

## Open-source tools

- Point-to-mesh and signed distances: [libigl](../software/libigl.md) (MPL-2.0, [copyleft](../glossary/c.md#copyleft) part GPL-3.0; also winding numbers), [trimesh](../software/trimesh.md) (MIT), [Open3D](../software/open3d.md) (MIT), [CloudCompare](../software/cloudcompare.md) (GPL version 2 or later), [VCGlib and MeshLab](../software/vcglib-and-meshlab.md) (GPL-3.0).
- Thickness on voxel volumes: [localthickness](../software/localthickness.md) (GPL-3.0), [ITK Thickness3D](../software/itk-thickness3d.md) (Apache-2.0), [BoneJ](../software/bonej.md) (BSD-2-Clause), [PoreSpy](../software/porespy.md) (MIT); on meshes, the shape diameter function in libigl.
- Reading CAD, [STEP](../glossary/s.md#step), [PMI](../glossary/p.md#pmi) and tessellated nominals: [Open CASCADE Technology](../software/open-cascade-technology.md) (LGPL-2.1 with an exception) and the wrappers and readers built on it or beside it.
  Their licences are listed on [Deviation to CAD and tolerance assessment](deviation-to-cad-and-tolerance-assessment.md).
- Areal filters on height maps: [surfalize](../software/surfalize.md) (GPL-3.0). Fit sensitivity matrices: [EUCoM open software](../software/eucom-open-software.md) (CC-BY-NC-3.0).
- [scan2cad-deviation](../software/scan2cad-deviation.md) computes per-point deviations to a CAD mesh but has no licence (all rights reserved).
- Only plain least-squares fits exist, in general libraries.
- Not found as open code: minimum-zone, Chebyshev or [one-sided](../glossary/o.md#one-sided-fit) fitting; a [datum reference frame](../glossary/d.md#datum-reference-frame) solver; a GD&T zone evaluator; ISO 16610 profile filters.
  Nor point assignment to STEP faces, warpage tools or grey-value conformity.

## Uncertainty

- The record offers a point-cloud [covariance](../glossary/c.md#covariance) with spatially correlated errors, modelled for coordinate measuring machines [Forbes et al. 2022](../sources/e/eucom-d2-report_euramet_2022.md) [Forbes 2024](../sources/c/cmm-influence-factors-length-uncertainty_forbes_2024.md).
- Sensitivity matrices carry such a covariance into the parameters of least-squares features [Forbes 2022](../sources/s/sensitivity-gaussian-associated-features_forbes_2022.md).
- Software is a recognised contributor that budgets usually ignore [Shakarji & Raffaldi 2004](../sources/c/cmm-software-geometry-uncertainties_shakarji_2004.md).
- The number of points sets part of the uncertainty of a [roundness](../glossary/r.md#roundness) value (abstract only) [Kusojin et al. 1984](../sources/r/roundness-uncertainty-number-of-points_kusojin_1984.md).
- Where the chain breaks: no open source gives the covariance of a CT point cloud; one statistical point-cloud model was not read [Senin et al. 2021](../sources/s/statistical-point-cloud-uncertainty_senin_2021.md).
- Data entering at D4 have lost every grey-value contributor: [surface determination](../glossary/s.md#surface-determination), [segmentation](../glossary/s.md#segmentation) and noise.
- No source links [registration](../glossary/r.md#registration) covariance to dimensional results ([Registration (stage L)](L-registration.md)); the whole chain is on [Uncertainty from end to end](../threads/uncertainty-end-to-end.md).
- Grey-value conformity yields no measured value; it estimates consumer's and [producer's risks](../glossary/p.md#producers-risk) by simulation instead [Petrò et al. 2021](../sources/s/segmentation-free-ct-geometric-inspection_petro_2021.md).

## Gaps and open questions

- No algorithm source for ISO 14405 [two-point and statistical sizes](../glossary/t.md#two-point-size), for [runout](../glossary/r.md#runout), or for the partitioning and default filter that ISO 1101 leaves undefined.
- Free-form minimum zone and [profile tolerance](../glossary/p.md#profile-tolerance) on tessellated nominals at CT point density: walled leads only. Chebyshev fits of cones and tori: not found.
- No open benchmark of ray, sphere and medial-axis thickness on CT data; no CT wall-thickness uncertainty model.
- Areal, spline, morphological and wavelet filters on CT surfaces: leads were walled.
- Open from the standards: [combined zone](../glossary/c.md#combined-zone) optionality (SZ, CZ, CZR), the default roundness filter and probe tip, and the [measurand](../glossary/m.md#measurand) of zone specifications.
  [General tolerances](../glossary/g.md#general-tolerance), rounding rules and tolerances on tessellated-only nominals are open as well.
- Product-standard dialects (EN 755-9, EN 12020-2, EN 10243, ISO 1328) were not read; one paper maps extruded-profile tolerances to ISO GPS [Humienny & Błaszczyk 2021](../sources/a/aluminium-extruded-profiles-tolerances-iso-gps_humienny_2021.md).
- Not read (walled): reference data sets (Forbes et al. 2016), minimum zone for spheres, cylinders and cones (Forbes 2013), areal [filtering](../glossary/f.md#filtering) of CT surfaces (Townsend et al. 2017).
  Also walled: an ISO 14405 size thesis (Peng 2015) and CT-specific GD&T papers.
- The open literature looks close to saturation for fitting and software testing; it is not saturated for CT-specific evaluation or for filters.

## See also

- [Multi-scan fusion (stage M)](M-multi-scan-fusion.md) and [Registration (stage L)](L-registration.md) — the alignment and fusion that come before evaluation.
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md) — the next stage; surface-breaking defects at D4 show up only as deviations here.
- [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md) — the ISO and ASME tolerancing standards themselves.
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md) — how tolerances and CAD nominals enter the pipeline.
- [Uncertainty (stage Q)](Q-uncertainty.md) and [Results data model (stage S)](S-results-data-model.md) — uncertainty of the results and how they are recorded.
- [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md) — what a tolerance asks to be measured, and the choices of fit, filter and sampling left open.
- [The ISO GPS system and its concepts](../topics/tolerancing-gdt-gps/gps-system-and-concepts.md) — the GPS operator model, features and characteristics.
- [Measuring and recording results in first article inspection](../topics/first-article-inspection/fai-measurement-and-results.md) — how measured values are recorded in first article inspection.

## Sources

- [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md) — Chebyshev best-fit geometric elements
- [Baltadouros & Duflou 2026](../sources/p/process-aware-thickness-analysis-cad_baltadouros_2026.md) — Process-Aware Thickness Analysis in CAD Models using Hybrid Geometric Methods
- [Barill et al. 2018](../sources/f/fast-winding-numbers-soups-clouds_barill_2018.md) — Fast Winding Numbers for Soups and Clouds
- [Beer 2022](../sources/g/geometrical-operations-nurbs-surfaces_beer_2022.md) — Algorithms for geometrical operations with NURBS surfaces
- [BoneJ](../software/bonej.md)
- [Butler et al. 1994](../sources/a/algorithms-geometric-tolerance-assessment_butler_1994.md) — Algorithms for geometric tolerance assessment
- [Cabiddu & Attene 2017](../sources/e/epsilon-shapes-thin-features_cabiddu_2017.md) — Epsilon-shapes: characterizing, detecting and thickening thin features in geometric models
- [CloudCompare](../software/cloudcompare.md)
- [Cox & Forbes 1999](../sources/s/strategies-testing-form-assessment-software_cox_1999.md) — Strategies for testing form assessment software
- [Cox et al. 2001](../sources/v/validation-cmm-form-assessment-software_cox_2001.md) — Validation of CMM form and tolerance assessment software
- [Dahl & Dahl 2023](../sources/f/fast-local-thickness_dahl_2023.md) — Fast Local Thickness
- [Diaz 1995](../sources/a/atep-cms-algorithm-testing-program_diaz_1995.md) — Algorithm Testing and Evaluation Program for Coordinate Measuring Systems: Long Range Plan
- [EUCoM open software](../software/eucom-open-software.md)
- [Feng & Hopp 1991a](../sources/r/review-geometric-tolerancing-theories-algorithms_feng_1991.md) — A Review of Current Geometric Tolerancing Theories and Inspection Data Analysis Algorithms
- [Forbes 1991](../sources/l/least-squares-best-fit-geometric-elements_forbes_1989.md) — Forbes, A.B. (1991, revised ed. of the April 1989 report). Least-squares best-fit geometric elements. NPL Report DITC 140/89 (Crown copyright; ISSN 0262-5369).
- [Forbes 1999](../sources/g/geometric-tolerance-assessment_forbes_1999.md) — Geometric tolerance assessment
- [Forbes 2022](../sources/s/sensitivity-gaussian-associated-features_forbes_2022.md) — Sensitivity analysis for Gaussian-associated features
- [Forbes 2024](../sources/c/cmm-influence-factors-length-uncertainty_forbes_2024.md) — CMM influence factors and uncertainty associated with length measurement
- [Forbes et al. 2022](../sources/e/eucom-d2-report_euramet_2022.md) — EUCoM Deliverable D2: guidelines on uncertainty of coordinate measurements a priori using type B evaluation
- [Frizza & Balsamo 2024](../sources/m/measurand-iso-gps-verification_frizza_2024.md) — The measurand in ISO GPS verification
- [Humienny & Błaszczyk 2021](../sources/a/aluminium-extruded-profiles-tolerances-iso-gps_humienny_2021.md) — Tolerances for aluminium alloy-extruded profiles according to EN 755-9 and EN 12020-2 versus definitions of tolerances according to the ISO GPS system
- [Inui et al. 2016](../sources/s/shrinking-sphere-thickness-3d-objects_inui_2016.md) — Shrinking sphere: A parallel algorithm for computing the thickness of 3D objects
- [ISO 10360-6:2001](../sources/i/iso-10360-6-gaussian-associated-features-software-test_iso_2001.md) — ISO 10360-6:2001 — Geometrical product specifications (GPS) - Acceptance and reverification tests for coordinate measuring machines (CMM) - Part 6: Estimation of errors …
- [ISO/TS 16610-31:2010](../sources/i/iso-ts-16610-31-robust-gaussian-regression-filter_iso_2010.md) — ISO/TS 16610-31:2010 — Geometrical product specifications (GPS) - Filtration - Part 31: Robust profile filters: Gaussian regression filters
- [ITK Thickness3D](../software/itk-thickness3d.md)
- [Kusojin et al. 1984](../sources/r/roundness-uncertainty-number-of-points_kusojin_1984.md) — Relation between the number of measured points and the uncertainty of the estimated roundness
- [libigl](../software/libigl.md)
- [localthickness](../software/localthickness.md)
- [Malik et al. 2008](../sources/v/variance-comparison-volumetric-industrial-ct_malik_2008.md) — Variance Comparison for Volumetric Industrial CT Data
- [Martin et al. 2021](../sources/w/warpage-metrics-composite-components_martin_2021.md) — Quantitative Characterization of Warpage for Composite Components
- [Moroni et al. 2017](../sources/g/gps-verification-additive-manufacturing_moroni_2017.md) — Geometrical product specification and verification in additive manufacturing
- [Open CASCADE Technology](../software/open-cascade-technology.md)
- [Open3D](../software/open3d.md)
- [Panas et al. 2020](../sources/u/uncertainty-limits-xray-radiographic-metrology_panas_2020.md) — A Systems Approach to Estimating the Uncertainty Limits of X-Ray Radiographic Metrology
- [Pang et al. 2025](../sources/s/ssa-roughness-profile-separation_pang_2025.md) — Surface roughness profile separation using singular spectrum analysis
- [Petrò et al. 2021](../sources/s/segmentation-free-ct-geometric-inspection_petro_2021.md) — Conformance and nonconformance in segmentation-free X-ray computed tomography geometric inspection
- [PoreSpy](../software/porespy.md)
- [Rabbani & van den Heuvel 2005](../sources/h/hough-transform-cylinders-point-clouds_rabbani_2005.md) — Efficient Hough transform for automatic detection of cylinders in point clouds
- [scan2cad-deviation](../software/scan2cad-deviation.md)
- [Senin et al. 2021](../sources/s/statistical-point-cloud-uncertainty_senin_2021.md) — Statistical point cloud model to investigate measurement uncertainty in coordinate metrology
- [Shakarji & Raffaldi 2004](../sources/c/cmm-software-geometry-uncertainties_shakarji_2004.md) — Evaluating Coordinate Measuring Machine Software Geometry Uncertainties Using National and International Standards
- [Shakarji & Srinivasan 2018](../sources/c/constrained-ls-circles-spheres-algorithms_shakarji_2018.md) — On Algorithms and Heuristics for Constrained Least-Squares Fitting of Circles and Spheres to Support Standards
- [Shakarji 1998](../sources/l/ls-fitting-nist-ats_shakarji_1998.md) — Least-Squares Fitting Algorithms of the NIST Algorithm Testing System
- [Shakarji c. 2000](../sources/o/one-two-sided-fitting-algorithms-industrial-software_shakarji_2000.md) — Shakarji, C.M. (c. 2000; year not printed, latest reference 1998). Evaluation of one- and two-sided geometric fitting algorithms in industrial software. NIST sh
- [Srinivasan et al. 2012](../sources/e/enduring-appeal-ls-fitting_srinivasan_2012.md) — On the Enduring Appeal of Least-Squares Fitting in Computational Coordinate Metrology
- [surfalize](../software/surfalize.md)
- [trimesh](../software/trimesh.md)
- [VCGlib and MeshLab](../software/vcglib-and-meshlab.md)
- [Xu & Barbic 2014](../sources/s/signed-distance-fields-polygon-soup_xu_2014.md) — Signed Distance Fields for Polygon Soup Meshes

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row N; note on the four senses of "filtering"
- [areas/T05/digest.md](../../areas/T05/digest.md) — overview; topics 1–8; gaps; saturation; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 1; § 2.4 row N and the "N:" source list; § 3.3 step 13; § 3.5 losses, steps 6 and 7; § 4.1 row N; § 4.4 characteristic table; § 5.1–5.5 items on N; § 6.3
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T05; § 5.1 block T05
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table; topic "Dimensional evaluation N"; not found as open code
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table (BoneJ, PoreSpy)

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](../topics/cad-and-pmi-inputs/README.md)
- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md)
- [Datum and best-fit alignment](datum-and-best-fit-alignment.md)
- [Defects by material and process](../topics/defects-by-material-and-process/README.md)
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md)
- [Deviation to CAD and tolerance assessment](deviation-to-cad-and-tolerance-assessment.md)
- [First article inspection](../topics/first-article-inspection/README.md)
- [Fitting geometric elements](fitting-geometric-elements.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [ISO 16610 profile and surface filters](iso-16610-filters.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Measuring and recording results in first article inspection](../topics/first-article-inspection/fai-measurement-and-results.md)
- [Mesh and point-cloud processing](mesh-and-point-cloud-processing.md)
- [Multi-scan fusion (stage M)](M-multi-scan-fusion.md)
- [Noise and resolution (stage F)](F-noise-and-resolution.md)
- [Overview](../start/overview.md)
- [Pipeline from D2, steps 8 to 14](../data-levels/pipeline-from-d2-steps-8-to-14.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Propagating uncertainty through point clouds and fitted features](point-cloud-uncertainty-propagation.md)
- [Reference data and testing of fitting software](fitting-software-reference-data.md)
- [Registration (stage L)](L-registration.md)
- [Report and output formats](../topics/report-formats/README.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [The ISO GPS system and its concepts](../topics/tolerancing-gdt-gps/gps-system-and-concepts.md)
- [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md)
- [The processing pipeline](../start/pipeline.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty of the surface position](surface-position-uncertainty.md)
- [Wall thickness and warpage](wall-thickness-and-warpage.md)
<!-- referenced-by:end -->
