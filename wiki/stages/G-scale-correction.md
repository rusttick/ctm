[Home](../README.md) › [Stages](README.md) › G — Scale correction

# Scale correction (stage G)

Every length measured in a CT volume is a number of [voxels](../glossary/v.md#voxel) times the [voxel size](../glossary/v.md#voxel-size), so a voxel size that is slightly wrong makes all lengths too long or too short by the same factor.
Scale correction finds that factor from objects of known size scanned with or near the part, and removes it.

Previous: [stage F (noise and resolution)](F-noise-and-resolution.md) · Next: [stage H (interpolation and sampling)](H-interpolation.md) · Works on: [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md) and [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md), as the stage map tags it; the methods that measure the scale from radiographs, or that recalibrate the geometry, need [D0 (raw projections)](../data-levels/D0-raw-projections.md)

## In brief

- The voxel size is detector pixel size divided by the [geometric magnification](../glossary/g.md#geometric-magnification), so errors in the set-up distances become a [scale error](../glossary/s.md#scale-error).
- Three routes: calibrate the distances before reconstruction, rescale the voxel size afterwards, or calibrate the whole geometry.
- Rescaling removes the length-proportional error but not the distortions a wrong geometry leaves.
- The scale can be measured without a CT scan, from two [radiographs](../glossary/p.md#projection) of a calibrated [hole-grid standard](../glossary/h.md#hole-grid-standard).
- The scale drifts with tube warm-up, over a series of scans, and over months.
- No open code was found for scale correction at any [data level](../glossary/d.md#data-level).

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): [geometry calibration](../glossary/g.md#geometry-calibration) from a sphere framework, then a new reconstruction; scale from radiographs of a hole grid; voxel size as a function of table position from projections of a sphere.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D0, when the projections of the reference are delivered.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): rescaling from calibrated lengths in or beside the part; the multiple-orientation route with a sphere standard; drift regression across a scan series; temperature. Geometry adjustment is lost.
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2. If the system rescaled the grid, the calibrated voxel size must be the one after rescaling. No source works on post-processed volumes.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): rescaling a [mesh](../glossary/t.md#triangle-mesh) has no source; the factor would have to come from artefact meshes measured in the same set-up.

## Method families

Geometry calibration from projections is on [Geometry calibration (stage C)](C-geometry-calibration.md); scale correction as part of the calibration workflow is on [Calibration and verification workflows (stage R)](R-calibration-and-verification.md).

### Where the scale error comes from

- Rescaling acts on data reconstructed with an imperfect geometry [Ferrucci & Ametova 2021](../sources/t/traceability-dimensional-xct-review_ferrucci_2021.md).
- A keynote table relates geometry errors to effects: an error in source or detector position along the beam gives a uniform scale error [Dewulf et al. 2022](../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- Slides show measured lengths changing by 1–2 µm with the workpiece position along the [magnification axis](../glossary/m.md#magnification-axis) [Dewulf 2013](../sources/c/ct-traceability-calibration-accuracy-slides_dewulf_2013.md).
- In one study the detector's position along the beam varied by up to 100 µm with [tube voltage](../glossary/t.md#tube-voltage), as a review reports [Ferrucci & Ametova 2021](../sources/t/traceability-dimensional-xct-review_ferrucci_2021.md).

### Three routes to the scale

A review compares the ways to calibrate the length scale [Ferrucci & Ametova 2021](../sources/t/traceability-dimensional-xct-review_ferrucci_2021.md):

- Calibrate the [source-to-object distance](../glossary/s.md#source-to-object-distance) and [source-to-detector distance](../glossary/s.md#source-to-detector-distance) before reconstruction.
- Rescale the voxel size after reconstruction, from a linear fit of measured against calibrated lengths of a [reference object](../glossary/r.md#reference-object) scanned with the part, or of calibrated features built into it.
- Calibrate the full geometry (seven parameters) from projections of a calibrated sphere framework, whose sphere centres act as the length standard.
- [Validation](../glossary/v.md#validation) needs a separate object; validating on the calibration object can mislead.
- As reported there, a two-sphere method for the distances gave centre distances within 0.05 voxel.

### Rescaling against geometry adjustment

- In simulation, the geometry was measured by minimising the [reprojection error](../glossary/r.md#reprojection-error) of sphere centres on a calibrated tube [Ferrucci et al. 2018b](../sources/g/geometry-calibration-reprojection-simulated_ferrucci_2018.md).
  - The reference need not be aligned; its pose enters as [nuisance parameters](../glossary/n.md#nuisance-parameter).
  - Sphere-centre errors up to 1175 µm in the misaligned data fell below 220 µm after rescaling and within 2 µm after geometry adjustment (magnification 2.94).
  - Radius errors up to about 100 µm were unchanged by rescaling and within 1 µm after adjustment.
- On a real instrument, the largest centre-to-centre error on a validation object was 843 µm misaligned, about 82 µm after rescaling and under 20 µm after adjustment [Ferrucci et al. 2018a](../sources/g/geometry-calibration-reprojection-experimental_ferrucci_2018.md).
  - Rescaling removed the length-dependent part of the error but not the distortion of sphere form.

### Rescaling from calibrated lengths

- A two-sphere artefact on a carbon-fibre rod corrected the scale of two micro-CTs and a clinical CT [Scherberich et al. 2025](../sources/t/two-ball-phantom-ct-measurement-accuracy_scherberich_2025.md).
  - Errors before correction reached about 2 % on one micro-CT, largest at the smallest voxel size; the correction reduced errors on all devices.
- A thesis built a [ball bar](../glossary/b.md#ball-bar) and a [ball plate](../glossary/b.md#ball-plate) of alumina spheres on carbon fibre and took a [scale factor](../glossary/s.md#scale-factor) from 300 centre distances [Vigorelli 2023](../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md).
  - After correction the deviations centred on zero and almost all [E_n](../glossary/n.md#normalised-error) values were below 1.
  - On real objects, diameters and lengths deviated with mixed signs, attributed to the threshold, the software and the references.
- A keynote describes scale calibration at the same time as the part: a tube artefact scanned beside it, or calibrated lengths built into it [Dewulf et al. 2022](../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- Slides add calibration by measuring the workpiece itself by CT and by [coordinate measuring machine](../glossary/c.md#coordinate-measuring-machine) [Dewulf 2013](../sources/c/ct-traceability-calibration-accuracy-slides_dewulf_2013.md).
- In the [multiple measurements approach](../glossary/m.md#multiple-measurements-approach), six calibrated 1 mm spheres corrected scale; they need not resemble the part [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md). The route is on [Experimental uncertainty routes](experimental-uncertainty-routes.md).

### Scale from projections

- [Radiography in reversal orientation](../glossary/r.md#radiography-in-reversal-orientation) images a calibrated hole grid twice, 180° apart, and takes the voxel size from the mean of the two magnifications, without a CT scan [Neuschaefer-Rube et al. 2022](../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md).
  - Three institutes validated it against 3D reference objects; relative deviations were about 1e-5 at moderate magnification.
  - The grid is a 50 µm Invar foil with a [coefficient of thermal expansion](../glossary/c.md#coefficient-of-thermal-expansion) below 1e-6 /K.
  - Stated limits: the detector's spectrum-dependent penetration depth, [form errors](../glossary/f.md#form-error) at about 100× magnification, and the need for a precise rotary axis.
- Another method measures a calibrated 19 mm steel ball in projections at several table positions and fits voxel size as a linear function of position [Yang et al. 2013](../sources/v/voxel-size-automatic-calibration-cbct_yang_2013.md).
  - Against a coordinate measuring machine, four dimensions of a [phantom](../glossary/p.md#phantom) deviated by 0.14–0.42 %. Linearity was assumed; the method was not assessed for [traceability](../glossary/m.md#metrological-traceability).

### Drift and temperature

- In repeated scans, measured lengths [drifted](../glossary/t.md#thermal-drift) linearly with scan order; the authors attribute this to uncorrected [thermal expansion](../glossary/c.md#coefficient-of-thermal-expansion) [Schlecht et al. 2014](../sources/m/material-thickness-ct-metrology-thermal-drift_schlecht_2014.md).
  - A linear regression over the series, described as equal to a thermal-expansion correction, put about 90 % of values within 1 µm of the fit line.
  - No temperature sensor measured the drift.
- In one cabinet the [focal spot](../glossary/f.md#focal-spot) moved about 35 µm during warm-up, closely following the source temperature [Katić et al. 2020](../sources/t/temperature-induced-errors-xct_katic_2020.md).
- One correction re-takes the first projection at the end of the scan and shares the measured shift over all projections in proportion [de Oliveira et al. 2014](../sources/t/thermal-drift-geometric-errors-ct_deoliveira_2014.md). Drift within a scan is on [stage B (projection correction)](B-projection-correction.md).
- A ball-plate scale factor moved from 1.0003 to 0.9982 after three months and 0.9931 after four (±0.0003) [Vigorelli 2023](../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md).
- Slides list source drift and tilts as influences; [repeatability](../glossary/r.md#repeatability) spanned 15 µm at fixed settings and 30 µm with varying settings, without temperature control [Dewulf 2013](../sources/c/ct-traceability-calibration-accuracy-slides_dewulf_2013.md).

## Open-source tools

- No open code was found that derives a scale factor from reference measurements, at any level; the correction itself is a single number.
- Tools for geometry calibration and its description are on [Geometry calibration (stage C)](C-geometry-calibration.md).

## Uncertainty

- What the stage passes on: a voxel size, or the source and detector distances, with a residual [uncertainty](../glossary/u.md#uncertainty) that enters the [uncertainty budget](../glossary/u.md#uncertainty-budget) [Ferrucci & Ametova 2021](../sources/t/traceability-dimensional-xct-review_ferrucci_2021.md).
- Where the chain breaks:
  - Rescaling after reconstruction can carry errors from an uncorrected geometry [Dewulf et al. 2022](../sources/m/metrological-traceability-performance-xct_dewulf_2022.md); form distortions remain [Ferrucci et al. 2018a](../sources/g/geometry-calibration-reprojection-experimental_ferrucci_2018.md).
  - The scale factor drifts, so its age matters [Vigorelli 2023](../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md).
- For [traceability](../glossary/t.md#traceability), each calibration link needs a stated result with documented uncertainty and its references [Possolo et al. 2021b](../sources/m/metrological-traceability-faq-nist-policy_possolo_2021.md).
- One paper keeps calibration status on a [ledger](../glossary/b.md#blockchain), so a withdrawn calibration reaches every dependent device [Shah et al. 2020](../sources/s/secure-calibration-traceability-iot_shah_2020.md).
- A paper on the [standard uncertainty](../glossary/s.md#standard-uncertainty) due to voxel size was not read (walled).

## Gaps and open questions

- No open paper compares scale-correction strategies when only a [reconstructed volume](../glossary/r.md#reconstructed-volume) and a calibrated voxel size are delivered.
- No paper on scale correction of [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md) meshes.
- Which spacing counts as "the calibrated voxel size" when the system has rescaled the grid.
- Not read (walled or blocked): voxel-size correction with a reference workpiece (Lifton); small-field voxel calibration (Zemek); grid methods (Illemann); a [multi-sphere standard](../glossary/m.md#multi-sphere-standard).
- Also not read: focal-spot source tracking; tube target displacement with temperature; flat-panel geometry correction.
- A national institute's good-practice guide on CT was not fetched (its host reserves AI use).
- The search ran in English only; scale correction was not judged saturated.

## See also

- [Geometry calibration (stage C)](C-geometry-calibration.md) — calibrating the geometry from projections, when D0 is available.
- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md) — scale correction inside [acceptance tests](../glossary/a.md#acceptance-test) and uncertainty routes.
- [Objects for geometry and voxel-size calibration](../topics/reference-objects/geometry-calibration-objects.md) — hole-grid plates and multi-sphere standards for geometry and voxel-size calibration.
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../topics/reference-objects/sphere-based-length-standards.md) — ball bars, ball plates and other sphere arrangements with calibrated lengths.
- [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md) — which spacing a file calls the voxel size.
- [Test positions and sensitivity to geometry errors](../topics/ct-standards-and-verification/ct-test-positions-and-geometry-errors.md) — how scale and other geometry errors show up in length tests.
- [Experimental uncertainty routes](experimental-uncertainty-routes.md) — routes that correct scale with simple calibrated standards.
- [Scan planning (stage A)](A-scan-planning.md) — set-up choices that affect the scale.

## Sources

- [de Oliveira et al. 2014](../sources/t/thermal-drift-geometric-errors-ct_deoliveira_2014.md) — Characterization and Correction of Geometric Errors Induced by Thermal Drift in CT Measurements
- [Dewulf 2013](../sources/c/ct-traceability-calibration-accuracy-slides_dewulf_2013.md) — CT Traceability - Calibration and Accuracy
- [Dewulf et al. 2022](../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Ferrucci & Ametova 2021](../sources/t/traceability-dimensional-xct-review_ferrucci_2021.md) — Charting the course towards dimensional measurement traceability by x-ray computed tomography
- [Ferrucci et al. 2018a](../sources/g/geometry-calibration-reprojection-experimental_ferrucci_2018.md) — Measurement of the X-ray computed tomography instrument geometry by minimization of reprojection errors - implementation on experimental data
- [Ferrucci et al. 2018b](../sources/g/geometry-calibration-reprojection-simulated_ferrucci_2018.md) — Measurement of the X-ray computed tomography instrument geometry by minimization of reprojection errors - implementation on simulated data
- [Katić et al. 2020](../sources/t/temperature-induced-errors-xct_katic_2020.md) — Investigation of temperature-induced errors in XCT metrology
- [Neuschaefer-Rube et al. 2022](../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md) — Validation of a fast and traceable radiographic scale calibration of dimensional computed tomography
- [Possolo et al. 2021b](../sources/m/metrological-traceability-faq-nist-policy_possolo_2021.md) — Metrological Traceability: Frequently Asked Questions and NIST Policy
- [Scherberich et al. 2025](../sources/t/two-ball-phantom-ct-measurement-accuracy_scherberich_2025.md) — Measurement accuracy of CT systems: The importance of calibration phantoms
- [Schlecht et al. 2014](../sources/m/material-thickness-ct-metrology-thermal-drift_schlecht_2014.md) — Evaluating CT for Metrology: The Influence of Material Thickness on Measurements
- [Shah et al. 2020](../sources/s/secure-calibration-traceability-iot_shah_2020.md) — Secure Calibration for Safety-Critical IoT: Traceability for Safety Resilience
- [Vigorelli 2023](../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md) — Dimensional measurements with X-ray computed tomography and application to cultural heritage
- [Yang et al. 2013](../sources/v/voxel-size-automatic-calibration-cbct_yang_2013.md) — Automatic Calibration Method of Voxel Size for Cone-beam 3D-CT Scanning System
- [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md) — Uncertainty determination of X-ray computed tomography dimensional measurements of additively manufactured metal lattice structures. euspen's 21st International …

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row G
- [areas/T09/digest.md](../../areas/T09/digest.md) — overview; topic 3; data levels per method; gaps; saturation; blocked leads
- [overviews/T12.md](../../overviews/T12.md) — § 2.2 row G and the "G:" source list; § 3.1 step 8; § 3.3 step 4; § 3.4 step 4; § 3.5 step 3; § 5.1; § 5.2 "Scale (G)"; § 5.3 row on voxel-size calibration; § 5.4
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T09 (G bearing)
- [areas/T10/digest.md](../../areas/T10/digest.md) — not-found list (scale correction)

<!-- referenced-by:start -->
## Referenced by

- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md)
- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [CT data formats and metadata](../topics/ct-data-formats/README.md)
- [Gaps and open questions](../threads/gaps-and-open-questions.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Geometry calibration (stage C)](C-geometry-calibration.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: H](../glossary/h.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: V](../glossary/v.md)
- [Interpolation and sampling (stage H)](H-interpolation.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Noise and resolution (stage F)](F-noise-and-resolution.md)
- [Objects for geometry and voxel-size calibration](../topics/reference-objects/geometry-calibration-objects.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Scan planning (stage A)](A-scan-planning.md)
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../topics/reference-objects/sphere-based-length-standards.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Test positions and sensitivity to geometry errors](../topics/ct-standards-and-verification/ct-test-positions-and-geometry-errors.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty from pixels, voxels and quantisation](../topics/uncertainty-and-conformity/discretisation-and-quantisation-uncertainty.md)
- [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md)
<!-- referenced-by:end -->
