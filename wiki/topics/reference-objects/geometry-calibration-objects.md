[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Objects for geometry and voxel-size calibration

# Objects for geometry and voxel-size calibration

A CT scanner's source, rotation axis and detector must be where the reconstruction assumes, and the [voxel size](../../glossary/v.md#voxel-size) must be right; small objects with well-known marker positions are imaged to find both.
This page describes those objects; the methods that use them are on [Geometry calibration (stage C)](../../stages/C-geometry-calibration.md) and [Scale correction (stage G)](../../stages/G-scale-correction.md).

## In brief

- Some objects are used in single radiographs, some in full scans; radiographic ones may use dense materials such as steel, tomographic ones must be fully penetrated.
- Point-marker [phantoms](../../glossary/p.md#phantom) carry small spheres or balls at known places; many designs come from medical cone-beam CT.
- Thin [hole grids](../../glossary/h.md#hole-grid-standard) in [invar](../../glossary/i.md#invar) foil, imaged in two radiographs 180° apart, gave the voxel size to about 1e-5 at moderate magnification.
- A tungsten-on-aluminium hole-grid plate was calibrated for detector distortion with 5 µm [uncertainty](../../glossary/u.md#uncertainty).
- [Multi-sphere standards](../../glossary/m.md#multi-sphere-standard) calibrated down to 100 nm served geometry determination in a European project.
- Imaging methods often assume a perfectly known phantom; its manufacturing errors enter the estimate.

## Radiographic and tomographic use

- A review notes that geometry-calibration artefacts used in radiographs may be of high-attenuation material such as steel, while those used tomographically need full penetration [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).

## Point-marker and sphere phantoms

- A review of [geometry calibration](../../glossary/g.md#geometry-calibration) lists the objects in use [Ferrucci et al. 2015](../../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md):
  - calibrated sphere plates for scale, vertical stacks of spheres for scale that varies with height, and grids for detector distortion;
  - point markers such as ball bearings, imaged at several rotation positions;
  - cubes of 26 spheres, helical sphere arrangements, two rings of 24 ball bearings, and orthogonal sets of 13–14 points.
  - More spheres and a steeper helix improve the estimate; marker positions are often assumed perfectly known.
- PTB and BAM built a PMMA cylinder carrying 0.5 mm zirconia spheres [Neukamm et al. 2010](../../sources/c/ct-geometry-test-body-photogrammetry_neukamm_2010.md):
  - the spheres sit in drilled holes at 90° steps and growing distance from the central plane, so no two overlap in any [projection](../../glossary/p.md#projection);
  - the spheres are grade 3, with form deviation below 0.08 µm as specified;
  - a removable "dumbbell" of two zirconia spheres on a carbon-fibre tube, calibrated at PTB, sets the scale;
  - [bundle adjustment](../../glossary/b.md#bundle-adjustment) gave reprojection differences of at most 0.075 pixel, about 0.85 µm in the object.
  - Source motion could not be separated, because the body was small against the source–detector distance.
- BAM calibrated a freely movable 450 kV set-up from about 30 projections of three steel spheres in a 3D-printed frame [Zscherpel et al. 2022](../../sources/m/mesofocus-450kv-ct-geometric-calibration_zscherpel_2022.md).
- A two-piece ball phantom with two planes of nine ruby balls each, calibrated by a national institute, gives the geometry from one rotation position [Zhao et al. 2015a](../../sources/g/geometric-parameters-two-piece-ball-micro-ct_zhao_2015.md).
- A cylinder with steel beads whose positions need not be known precisely gave results comparable to a precision phantom in one study [Ladikos & Wein 2012](../../sources/g/geometric-calibration-bundle-adjustment-cbct_ladikos_2012.md).
- The [CT calibration tube](../../glossary/c.md#ct-calibration-tube) carries steel spheres; its geometry is found by minimisation, with Monte Carlo uncertainty [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- A keynote names a sub-millimetre sphere pair for small fields of view and multi-sphere artefacts in several sizes [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
  - Scale can also be calibrated with the part: a tube scanned alongside, or calibrated lengths built into the workpiece.

## Hole grids

### Invar foils for radiographic scale

- PTB's hole-grid standards are 50 µm etched Invar foils with 40 × 40 holes [Neuschaefer-Rube et al. 2022](../../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md):
  - 1591 holes, nine left out as orientation marks; hole diameter two-thirds of the pitch;
  - grid edges of 7.5, 15 and 30 mm, also 60 and 120 mm; measured expansion coefficient below 1e-6 /K;
  - mean grid distance known to about 2 nm ([standard uncertainty](../../glossary/s.md#standard-uncertainty)), from about 4 h of optical CMM work per foil.
  - A holder of polycarbonate, PET and a PEEK clamp lets the foil expand freely.
  - Hole positions deviated from design by about 1.5 µm; tilting the foil by less than 1/20° adds under 0.4 ppm.
- Imaged in [two radiographs 180° apart](../../glossary/r.md#radiography-in-reversal-orientation), it gave voxel sizes within about 1e-5 of [reference objects](../../glossary/r.md#reference-object) at moderate magnification.
  - One example: a glass-ceramic multi-sphere standard gave 8.460078 µm, the foil 8.459819 µm.
  - Spectrum-dependent penetration into the detector limits the accuracy; very high magnification needs further study.

### Plates for detector distortion

- A Japanese reference for flat-panel distortion is a 50 × 50 × 4 mm plate of tungsten bonded to aluminium [Kajima et al. 2014](../../sources/d/detector-distortion-reference-xct_kajima_2014.md).
  - It has 81 holes of about 1 mm at 5 mm pitch, measured on an imaging CMM in four orientations.
  - Holes deviated from nominal by up to 13 µm; expanded uncertainty 5 µm (k = 2), limited by edge detection on machined metal.
- A keynote also names hole-grid circuit boards for reversal radiographs [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).

## Multi-sphere standards for geometry

- A European project made 3D multi-sphere standards (low-expansion ceramic and aluminium) and 2D Invar hole foils for geometry determination [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md).
  - Several national institutes and one instrument maker calibrated them, with uncertainties down to 100 nm (as stated).
  - Geometry calibration from a multi-sphere standard was slightly better than the industrial method at the calibration position (below 1e-5), but degraded away from it.
  - In-situ monitoring with sphere standards gave sphere-to-sphere standard deviations below 50 nm at high magnification.
- A simulation project characterises scanner geometry with PTB's Invar hole-grid plate and a METAS glass-ceramic multi-sphere standard [Reuter et al. 2023](../../sources/c/ctsimu2-realistic-simulation_reuter_2023.md).

## Objects for voxel-size checks

- Two-sphere bars, [ball plates](../../glossary/b.md#ball-plate) and calibrated [ball bars](../../glossary/b.md#ball-bar) used to correct the voxel size are described on [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](sphere-based-length-standards.md).
- A radiology group found phantom-based correction improved all three systems it tested [Scherberich et al. 2025](../../sources/t/two-ball-phantom-ct-measurement-accuracy_scherberich_2025.md).
- A ball plate's correction factor drifted from 1.0003 to 0.9931 over four months; this is instrument drift, not artefact drift [Vigorelli 2023](../../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md).
- A low-expansion ceramic sphere object, scanned repeatedly, tracks three scale and three squareness errors of the volume [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md).
- A carbon-fibre ball bar and a 100 µm sphere tracked heating and focal-spot drift [Katić et al. 2020](../../sources/t/temperature-induced-errors-xct_katic_2020.md).

## Gaps and open questions

- Traceable geometric calibration was not yet established at the time of the 2015 review.
- How detector penetration depth limits radiographic scale calibration on dense parts was stated as open in 2022.
- No uncertainty analysis was given for the three-sphere calibration of the 450 kV set-up.

## See also

- [stage C (geometry calibration)](../../stages/C-geometry-calibration.md) — the geometry-calibration methods.
- [stage G (scale correction)](../../stages/G-scale-correction.md) — scale correction from these objects.
- [Describing projection geometry in files](../ct-data-formats/projection-geometry-conventions.md) — how the parameters found are written down.
- [Test positions and sensitivity to geometry errors](../ct-standards-and-verification/ct-test-positions-and-geometry-errors.md) — which errors the tests see.

## Sources

- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Ferrucci et al. 2015](../../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md) — Towards geometrical calibration of x-ray computed tomography systems — a review
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Kajima et al. 2014](../../sources/d/detector-distortion-reference-xct_kajima_2014.md) — 画像測定機によるX線CT装置用検出器画像ひずみ基準器の評価 [Evaluation of a reference for X-ray CT detector distortion using a CMM with an imaging probing system]
- [Katić et al. 2020](../../sources/t/temperature-induced-errors-xct_katic_2020.md) — Investigation of temperature-induced errors in XCT metrology
- [Ladikos & Wein 2012](../../sources/g/geometric-calibration-bundle-adjustment-cbct_ladikos_2012.md) — Geometric calibration using bundle adjustment for cone-beam computed tomography devices
- [Neukamm et al. 2010](../../sources/c/ct-geometry-test-body-photogrammetry_neukamm_2010.md) — Untersuchung der geometrischen Eigenschaften industrieller CT mit Hilfe eines neuartigen Prüfkörpers und den Methoden der Photogrammetrie [Investigation of the geometric …
- [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md) — 17IND08 AdvanCT — Advanced Computed Tomography for dimensional and surface measurements in industry
- [Neuschaefer-Rube et al. 2022](../../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md) — Validation of a fast and traceable radiographic scale calibration of dimensional computed tomography
- [Reuter et al. 2023](../../sources/c/ctsimu2-realistic-simulation_reuter_2023.md) — Introduction to "Realistic Simulation of real CT systems with a basic-qualified Simulation Software — CTSimU2"
- [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md) — Simple interim check of measuring performance for X-ray computed tomography used as coordinate measuring system
- [Scherberich et al. 2025](../../sources/t/two-ball-phantom-ct-measurement-accuracy_scherberich_2025.md) — Measurement accuracy of CT systems: The importance of calibration phantoms
- [Vigorelli 2023](../../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md) — Dimensional measurements with X-ray computed tomography and application to cultural heritage
- [Zhao et al. 2015a](../../sources/g/geometric-parameters-two-piece-ball-micro-ct_zhao_2015.md) — Geometric parameters estimation and calibration in cone-beam micro-CT. Sensors 15(9):22811-22825
- [Zscherpel et al. 2022](../../sources/m/mesofocus-450kv-ct-geometric-calibration_zscherpel_2022.md) — Neue Möglichkeiten für die CT durch Mesofocus-Röhren mit 450 kV [New possibilities for CT with 450 kV mesofocus tubes]

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 "Radiographic scale and geometry artefacts" and language-sweep geometry items; L2 "Geometry/detector", "Drift and interim checks"
- [overviews/P0.md](../../../overviews/P0.md) — § 3.4; § 4 tracks T08 and T09, stage table rows C and G

<!-- referenced-by:start -->
## Referenced by

- [Families of reference objects](reference-object-families.md)
- [Geometry calibration (stage C)](../../stages/C-geometry-calibration.md)
- [Glossary: C](../../glossary/c.md)
- [Reference objects and calibration artefacts](README.md)
- [Scale correction (stage G)](../../stages/G-scale-correction.md)
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](sphere-based-length-standards.md)
<!-- referenced-by:end -->
