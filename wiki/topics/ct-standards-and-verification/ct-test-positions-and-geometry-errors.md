[Home](../../README.md) › [Topics](../README.md) › [CT standards and performance verification](README.md) › Test positions and geometry errors

# Test positions and sensitivity to geometry errors

An [acceptance test](../../glossary/a.md#acceptance-test) only finds a fault if some of its test lengths or spheres sit where that fault shows up.
A series of simulation studies, written to support the American and ISO test documents, asked which positions are most sensitive to each error in the scanner's geometry.

## In brief

- NIST simulated detector errors, rotation-stage errors and their dependence on stage and detector distances, and recommended sphere positions to standards committees.
- Spheres far from the rotation axis, at the lowest and highest positions, give face and body diagonals that are sensitive to detector errors.
- Two low-magnification set-ups, a "near" and a "far" one, gave the largest sensitivities; magnification alone does not describe a test set-up.
- Some errors change lengths but not sphere form, others the reverse, so both kinds of test are needed.
- A [reference object](../../glossary/r.md#reference-object) filling the [measurement volume](../../glossary/m.md#measurement-volume) was sensitive to all 55 error sources studied; a centred object scaled to 66 % was not.
- Another simulation found that probing [form error](../../glossary/f.md#form-error) plus lengths up to 66 % detected every misalignment studied, so lengths to 85 % were not needed.

## Detector geometry errors

- NIST Part I studied cone-beam CT with errors in detector position (X, Y, Z), tilt and in-plane rotation [Muralikrishnan et al. 2019a](../../sources/x/xct-performance-detector-geometry-errors_muralikrishnan_2019.md).
  - Nominal geometry: source to rotation axis 400 mm, source to detector 1177 mm.
  - [Measurands](../../glossary/m.md#measurand): sphere centre-to-centre distance error, and sphere form error (maximum minus minimum residual of a [least-squares sphere](../../glossary/l.md#least-squares-fit)).
- It introduced [single-point ray tracing](../../glossary/s.md#single-point-ray-tracing): sphere centres are projected with the faulty geometry and back-projected assuming the ideal one, then intersected by least squares.
  - It ran in under five minutes, against hours for full radiograph simulation, reconstruction and [surface determination](../../glossary/s.md#surface-determination), with comparable results.
- Recommendation: eight spheres at index angles 0°, 90°, 180° and 270°, as far from the axis as possible, at the lowest and highest positions.
  - This gives four face diagonals and four body diagonals that are sensitive to [detector errors](../../glossary/d.md#detector-tilt).
  - Sphere form error far from the central ray is a quick check for some detector errors.
- Limits as stated: stationary detector, non-helical scans, one geometry; [beam hardening](../../glossary/b.md#beam-hardening), [scatter](../../glossary/s.md#scatter) and other error sources were not studied.

## Rotation-stage errors

- NIST Part II covered the location of the [rotation axis](../../glossary/c.md#centre-of-rotation) and its error motions, studied one at a time [Muralikrishnan et al. 2019b](../../sources/x/xct-performance-rotation-stage-errors_muralikrishnan_2019.md):
  - axial, radial and wobble [error motions](../../glossary/e.md#error-motion), and encoder [scale error](../../glossary/s.md#scale-error);
  - the parameterisation follows a review of geometrical calibration [Ferrucci et al. 2015](../../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md);
  - a fixed tilt of the axis relative to the detector is treated as a detector angular error by the coordinate convention.
- It gives the most sensitive sphere centre locations for each error, for use by standards committees.
- The same single geometry was used, and error magnitudes were made large on purpose for visibility.
- [Geometry calibration](../../glossary/g.md#geometry-calibration) as a processing step is on [Geometry calibration (stage C)](../../stages/C-geometry-calibration.md).

## Stage and detector distances

- NIST Part III varied the source–stage distance d and the source–detector distance D [Jaganmohan et al. 2021](../../sources/x/xct-performance-magnifications_jaganmohan_2021.md).
- Two combinations gave the largest sensitivities, both at low [magnification](../../glossary/g.md#geometric-magnification):
  - "near": stage closest to the source and detector closest to the stage (d = 200 mm, D = 300 mm in the simulation);
  - "far": detector farthest from the source and stage closest to the detector (d = 1100 mm, D = 1200 mm).
- The authors state that magnification alone does not specify a performance test; d and D must be stated.
- A data report adds the full sensitivity charts over stage distance, detector distance and detector size [Muralikrishnan et al. 2021b](../../sources/x/xct-sensitivity-geometry-errors-nistir8393_muralikrishnan_2021.md):
  - error sources: detector geometry, stage Z location, axial, radial and wobble motions, and angular indexing scale error;
  - some sources cause no distance error and some no form error, so both tests are needed;
  - the most sensitive position can differ between distance and form error;
  - larger detectors give larger sensitivities because they fit a larger reference object.

## Layout of the reference object

- A NIST study applied the method to objects that meet the American standard's tests, with 55 detector and stage error sources [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md).
  - An object filling the measurement volume reached a sensitivity ratio of at least 0.9 to all of them.
  - A centred object scaled to 66 % detected about one tenth of the sources at maximum sensitivity.
  - Form tests caught more sources than distance tests but were more prone to outliers and limited by how the spheres are mounted.
  - Spheres far from the axis in the top and bottom planes, and lines rotated about the object axis, added sensitivity.
  - Material penetration, obstructive bodies and size error were not considered.
- A keynote review summarises effects found by several studies [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md):
  - an error in Z position gives a uniform scale error;
  - errors in X and Y position give local form errors with little effect on unidirectional lengths;
  - detector angular errors act mainly in planes away from the central slice;
  - several artefacts of different sizes may be needed to be sensitive to stage errors at every magnification.
- Artefact designs are on [Reference objects and calibration artefacts](../reference-objects/README.md).

## Is 85 % of the diagonal needed?

- A simulation study compared the 2021 ISO draft (lengths to 85 % of the largest distance) with the German guideline and the American standard (66 %) [Wohlgemuth et al. 2022](../../sources/a/acceptance-reverification-ct-simulative-misalignments_wohlgemuth_2022.md).
  - Question: does sphere-distance error grow faster than linearly with length, so that a limit linear in length (ISO 10360-1) would miss it?
  - Method: simulated radiographs of a virtual aluminium artefact with 132 spheres of 4 mm, reconstructed and evaluated like real data.
  - Misalignments, single and combined, were scaled to give sphere-distance errors of 10–20 µm.
- The authors propose an automatic worst-case test: [convex hulls](../../glossary/c.md#convex-hull) of error against length, with and without points beyond 66 %, flag growth that is more than linear.
  - A Pearson [correlation](../../glossary/c.md#correlation) alone did not suffice as a gauge of linearity.
- Results as stated: 10 of 182 simulations were flagged; two were in fact linear, and eight involved dynamic rotary-table misalignments that also gave clear probing form errors.
  - Scaling misalignments (shifts of table, source or detector along the beam) gave the smallest form errors, but sphere-distance errors linear in length.
  - Every other misalignment was detectable to some extent through form error.
- The authors conclude that probing form error plus lengths up to 66 % detect every misalignment studied.
- Stated limits: simulation only, estimated and reduced misalignments, an idealised detector and material. The authors state that two CT system makers funded the study.
- An earlier paper also reported a test of four systems against the 85 % condition: see [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md).

## Gaps and open questions

- Whether an MPE linear in length holds up to 85 % of the volume diagonal: one simulation says 66 % suffices with form error; a test of real systems points to limits that depend on [voxel size](../../glossary/v.md#voxel-size).
- All position studies are simulations of geometry errors only; physical effects such as beam hardening and scatter were left out.
- The studies use one rated material; how obstructive bodies change the sensitivities is not studied.

## See also

- [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md) — the test layouts these studies inform.
- [Geometry calibration (stage C)](../../stages/C-geometry-calibration.md) — finding and correcting geometry errors.
- [Scale correction (stage G)](../../stages/G-scale-correction.md) — correcting the scale error that Z-position errors cause.
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../reference-objects/sphere-based-length-standards.md) — the sphere objects themselves.

## Sources

- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Ferrucci et al. 2015](../../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md) — Towards geometrical calibration of x-ray computed tomography systems — a review
- [Jaganmohan et al. 2021](../../sources/x/xct-performance-magnifications_jaganmohan_2021.md) — X-ray computed tomography instrument performance evaluation, Part III: Sensitivity to detector geometry and rotation stage errors at different magnifications
- [Muralikrishnan et al. 2019a](../../sources/x/xct-performance-detector-geometry-errors_muralikrishnan_2019.md) — X-ray computed tomography instrument performance evaluation, Part I: Sensitivity to detector geometry errors
- [Muralikrishnan et al. 2019b](../../sources/x/xct-performance-rotation-stage-errors_muralikrishnan_2019.md) — X-ray computed tomography instrument performance evaluation, Part II: Sensitivity to rotation stage errors
- [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md) — ASME B89.4.23 performance evaluation tests and geometry errors in X-ray computed tomography systems
- [Muralikrishnan et al. 2021b](../../sources/x/xct-sensitivity-geometry-errors-nistir8393_muralikrishnan_2021.md) — Sensitivity to X-ray computed tomography instrument geometry errors as a function of rotation stage position, detector position, and detector size
- [Wohlgemuth et al. 2022](../../sources/a/acceptance-reverification-ct-simulative-misalignments_wohlgemuth_2022.md) — Acceptance and reverification testing for industrial computed tomography – a simulative study on geometrical misalignments

## Built from

- [areas/P0-07/digest.md](../../../areas/P0-07/digest.md) — L3 overview (design of test positions; snowball additions on applying tests; open questions); L2 topic "Acceptance and reverification tests"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-07; § 3.3

<!-- referenced-by:start -->
## Referenced by

- [CT standards and performance verification](README.md)
- [Design criteria and the choice of artefact](../reference-objects/artefact-design-and-choice.md)
- [Geometry calibration (stage C)](../../stages/C-geometry-calibration.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: S](../../glossary/s.md)
- [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md)
- [National CT standards and practice](national-ct-standards.md)
- [Objects for geometry and voxel-size calibration](../reference-objects/geometry-calibration-objects.md)
- [Scale correction (stage G)](../../stages/G-scale-correction.md)
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../reference-objects/sphere-based-length-standards.md)
<!-- referenced-by:end -->
