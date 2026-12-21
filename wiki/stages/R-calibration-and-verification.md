[Home](../README.md) › [Stages](README.md) › R — Calibration and verification workflows

# Calibration and verification workflows (stage R)

These workflows keep a CT system's measurements tied to the metre: the system is tested when it is installed and at intervals, [reference objects](../glossary/r.md#reference-object) are calibrated, and objects of known size are scanned beside real work.
They do not change the data of a single scan, but they decide whether its results can be trusted, and they supply the references that every experimental [uncertainty](../glossary/u.md#uncertainty) route needs.

Previous: [stage Q (uncertainty)](Q-uncertainty.md) · Next: [stage S (results data model)](S-results-data-model.md) · Works on: every data level, [D0 (raw projections)](../data-levels/D0-raw-projections.md) to [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md); at D4 only the whole chain, including the system's own surface determination, can be tested

## In brief

- Three documents for CT [acceptance](../glossary/a.md#acceptance-test) and [reverification tests](../glossary/r.md#reverification-test) are in use side by side: a German guideline, an American standard and a Japanese standard. The ISO draft was abandoned.
- They measure calibrated spheres for [probing errors](../glossary/p.md#probing-error) and calibrated lengths for [length errors](../glossary/l.md#length-measurement-error); the newer documents state limits per [material class](../glossary/m.md#material-class).
- The surface threshold alone can turn a passed test into a failed one.
- Calibrated workpieces serve the [substitution method](../glossary/s.md#substitution-method); simple calibrated spheres and lengths correct scale in the multiple-orientation route.
- Virtual reference objects and [digital replicas](../glossary/d.md#digital-twin) of a scanner are emerging; German drafts set tests for them.
- No open code evaluates an acceptance test as such, beyond generic fitting.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): acceptance and reverification tests; artefact calibration; [geometry calibration](../glossary/g.md#geometry-calibration) ([stage C (geometry calibration)](C-geometry-calibration.md)) inside the workflow; the orientation method of a European project; tests of fitting software.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D0.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): as D0, but the system geometry can no longer be recalibrated; scale is corrected through [stage G (scale correction)](G-scale-correction.md).
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): a test of the whole chain, including the system's [surface determination](../glossary/s.md#surface-determination); meshes of artefacts can be compared with their calibrated values.

## Workflows

### Acceptance and reverification tests

Standards themselves are on [Acceptance and reverification test documents for CT](../topics/ct-standards-and-verification/ct-acceptance-test-documents.md).

- The ISO draft for CT measuring systems (ISO/DIS 10360-11) defines, per material class (plastic, aluminium, steel), four errors with a [maximum permissible error](../glossary/m.md#maximum-permissible-error) each [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md).
  - Probing form dispersion error, probing [form error](../glossary/f.md#form-error), probing size error, and volumetric length [measurement error](../glossary/m.md#measurement-error).
  - An [obstructive body](../glossary/o.md#obstructive-body) of the same material class raises the [penetration length](../glossary/p.md#penetration-length); limits may depend on measured and penetrated length, for example A + B·L + C·L_p.
  - Results found with prior knowledge such as CAD carry a qualifier. The project was deleted in 2022 without publication.
- A meeting report states that the draft was abandoned after twelve years, mainly over which test artefacts to use, and that a new ISO technical specification on CT was started [Balsamo 2023](../sources/i/iso-tc213-wg10-ct-artefact-debate_balsamo_2023.md).
  - The working group compared a [sphere forest](../glossary/s.md#sphere-forest), a [ball plate](../glossary/b.md#ball-plate) and a cylinder with spheres; whether to prescribe one artefact or set design criteria was left open.
- The German guideline VDI/VDE 2630-1.3 applies the ISO 10360 tests to CT: probing error, length measurement error, monitoring, and material and geometry influence [VDI/VDE 2630-1.3](../sources/v/vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011.md).
- ASME B89.4.23-2020 tests sphere centre distances, size and form on sphere-based objects in three material classes, with an obstructing body; it does not make testing mandatory [ASME B89.4.23-2020](../sources/a/asme-b89-4-23-xct-performance-evaluation_asme_2020.md).
  - As reported by NIST authors: for one rated material, 112 test lengths in four planes and 32 form values.
- A NIST simulation of 55 geometry error sources found that a reference object filling the measuring volume reached a sensitivity ratio of at least 0.9 to all of them [Muralikrishnan et al. 2021a](../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md).
  - A centred object scaled to 66 % detected about one tenth at full sensitivity; form tests caught more sources than distance tests but were more prone to outliers.
- JIS B 7440-11:2024 was set up in Japan from the ISO draft [JIS B 7440-11:2024](../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md).
  - It names probing form errors at 100 % and 95 % of points, probing size error and volumetric length error, with examples of acceptance, reverification and [interim check](../glossary/i.md#interim-check), and uses the default [decision rule](../glossary/d.md#decision-rule) of the Japanese counterpart of ISO 14253-1.
- In one test the threshold decided the outcome on a micro-CT system [Moroni & Petrò 2016](../sources/t/threshold-performance-verification-ct_moroni_2016.md).
  - With the 50 % threshold the probing size error was 9.9 µm and the length test failed; with the threshold set on a second calibrated sphere it was 2.2 µm and the test passed.
  - In the German guideline the length error includes the probing errors, so a size bias passes into it.

### Artefact calibration

Artefact designs are on [Reference objects and calibration artefacts](../topics/reference-objects/README.md).

- A thesis groups CT artefacts by purpose: performance verification and scale, specific properties ([resolution](../glossary/r.md#resolution), [focal spot](../glossary/f.md#focal-spot), drift, [porosity](../glossary/p.md#porosity)), geometry calibration, and uncertainty evaluation with calibrated workpieces [Heřmánek 2017](../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
  - Its catalogue runs from [ball bars](../glossary/b.md#ball-bar) and ball plates to step cylinders, hole plates and free-form standards.
  - Carbon-fibre frames with ruby spheres recur for stability, stiffness and contrast; polymers are noted as not stable in the long term.
- A keynote review catalogues artefacts per purpose and their calibration [Dewulf et al. 2022](../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
  - Scale can be calibrated at the same time as the part, with a tube scanned alongside or calibrated lengths built into the part.
  - Several artefacts of different sizes may be needed to detect stage errors at all magnifications.
  - Rescaling from calibrated lengths after reconstruction can carry errors from an uncorrected geometry.
  - The test-value uncertainty of an acceptance test includes the artefact's calibration, its form deviations and its thermal expansion.

### Scale correction inside the uncertainty routes

- In the multiple-orientation route, six calibrated 1 mm spheres on a carbon-fibre support corrected scale; they need not resemble the part [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md).
- The EUCoM project's orientation method takes an average [scale error](../glossary/s.md#scale-error) from length standards and probing errors from a test sphere [Sato & Balsamo 2021](../sources/e/eucom-d1-report_euramet_2022.md).
- Another route finds the maximum permissible error on several calibrated artefacts and uses it in the budget [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md).
- Scale correction as a stage is on [Scale correction (stage G)](G-scale-correction.md).

### Reference-part substitution

- ISO 15530-3 uses [calibrated workpieces](../glossary/c.md#calibrated-workpiece) and includes reverification and interim checks [ISO 15530-3:2011](../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md).
- The CT guideline adds an interim check and a drift term taken from recalibration [VDI/VDE 2630-2.1](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md).
- The orientation method can itself calibrate workpieces that later serve for substitution [Sato & Balsamo 2021](../sources/e/eucom-d1-report_euramet_2022.md).
- The routes are compared on [Experimental uncertainty routes](experimental-uncertainty-routes.md).

### Virtual and digital reference objects

- A digital porosity twin modelled a 3.8 mm cylinder with 1 % porosity of spherical pores, simulated it at four levels of physical detail and analysed it like a real scan [Bircher et al. 2021](../sources/t/traceable-porosity-digital-twins_bircher_2021.md).
  - Detected pores fell from 1813 to 1722–1767 across the scenarios; porosity error ranged from −0.1 % to −6.8 %, and −10.4 % after a [median filter](../glossary/m.md#median-filter).
  - The motivation was the similarity a substitution reference must have; only spherical pores were modelled.
- A research project builds digital replicas of real scanners from characterisation of geometry, detector and focal spot [Reuter et al. 2023](../sources/c/ctsimu2-realistic-simulation_reuter_2023.md).
- German drafts set a basic test for simulation software and a planned test of a digital replica against the real measurement [VDI/VDE 2630-2.2 (draft)](../sources/v/vdi-vde-2630-2-2-simulation-software-draft_vdi_2026.md) [VDI/VDE 2630-2.3 (project)](../sources/v/vdi-vde-2630-2-3-digital-twin-project_vdi.md).
- Test data with known answers for fitting software are on [Reference data and testing of fitting software](fitting-software-reference-data.md).

## Open-source tools

- Acceptance tests are evaluated with the fitting tools of [stage N (dimensional evaluation)](N-dimensional-evaluation.md); see [Dimensional evaluation (stage N)](N-dimensional-evaluation.md).
- [EUCoM open software](../software/eucom-open-software.md) (CC-BY-NC-3.0, non-commercial) holds components of the orientation method.
- [CTSimU toolbox](../software/ctsimu-toolbox.md) (Apache-2.0) evaluates the simulation [qualification tests](../glossary/q.md#qualification-test) and a twin test.
- Not found as open code: evaluation of acceptance tests as such, generation of reference data for fitting-software tests, and scale correction at any level.

## Uncertainty

- What the stage passes on: maximum permissible errors and test results for the system, calibrated values of artefacts and workpieces with their uncertainty, and [scale factors](../glossary/s.md#scale-factor).
  The experimental routes of [stage Q (uncertainty)](Q-uncertainty.md) use them.
- Where the chain breaks:
  - A maximum permissible error is a global figure, valid only inside the calibrated range [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md).
  - The ISO draft states its limits only for homogeneous single-material standards in air [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md).
  - How artefact calibration uncertainty carries over to parts of other material and size is open.
  - Separating operator choices (threshold, fit, filter) from system performance is open.

## Gaps and open questions

- Which document a CT acceptance test should cite while no ISO part is published.
- How to score [interlaboratory comparisons](../glossary/i.md#interlaboratory-comparison) when task uncertainties are poorly known, and how to run small ones with seven or fewer participants.
- Whether artefacts with low and high [material influence](../glossary/m.md#material-influence) test the same error sources; findings on [step cylinders](../glossary/s.md#step-cylinder), [hole plates](../glossary/h.md#hole-plate) and asymmetric gauges conflict.
- How to calibrate internal features without tactile access; artefacts for heavy metals and megavolt sources.
- Not read: the reports of three CT interlaboratory comparisons, several artefact papers, a national metrology monograph, numerical artefacts with correlated form errors, and a paper on reference data sets for mathematical software.
- The project's spreadsheets and open data were recorded but not opened.

## See also

- [Acceptance and reverification test documents for CT](../topics/ct-standards-and-verification/ct-acceptance-test-documents.md) and [How the CT acceptance test designs differ](../topics/ct-standards-and-verification/ct-acceptance-test-designs-compared.md) — the acceptance test documents in full, and how their designs differ.
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md) — artefact designs and materials.
- [How reference objects are calibrated](../topics/reference-objects/calibrating-reference-objects.md) — how reference objects are calibrated: tactile, optical and microscopic routes.
- [Virtual reference objects and digital records](../topics/reference-objects/virtual-reference-objects.md) — simulated reference objects, and how replicas are checked against real scanners.
- [Traceability and the calibration hierarchy](../topics/uncertainty-and-conformity/traceability-and-calibration-hierarchy.md) — the calibration hierarchy that ties results to the metre.
- [Experimental uncertainty routes](experimental-uncertainty-routes.md) — how calibrated references become an uncertainty.
- [Geometry calibration (stage C)](C-geometry-calibration.md) and [Scale correction (stage G)](G-scale-correction.md) — calibration of geometry and scale as processing stages.

## Sources

- [ASME B89.4.23-2020](../sources/a/asme-b89-4-23-xct-performance-evaluation_asme_2020.md) — ASME B89.4.23-2020 — X-Ray Computed Tomography (CT) Performance Evaluation
- [Balsamo 2023](../sources/i/iso-tc213-wg10-ct-artefact-debate_balsamo_2023.md) — Riunione della ISO/TC213 Dimensional and Geometrical Product Specification and Verification, Londra (GB), 2023-02-27/03-10 [Report on the ISO/TC 213 meeting, London …
- [Bircher et al. 2021](../sources/t/traceable-porosity-digital-twins_bircher_2021.md) — High-resolution X-ray computed tomography for additive manufacturing: towards traceable porosity defect measurements using digital twins
- [CTSimU toolbox](../software/ctsimu-toolbox.md)
- [Dewulf et al. 2022](../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [EUCoM open software](../software/eucom-open-software.md)
- [Heřmánek 2017](../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [ISO 15530-3:2011](../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md) — ISO 15530-3:2011 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 3: Use of calibrated workpieces or measurement standards
- [ISO/DIS 10360-11:2021](../sources/i/iso-dis-10360-11-preview_iso_2021.md) — ISO/DIS 10360-11:2021 — Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the …
- [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md) — Experimental approach for the uncertainty assessment of 3D complex geometry dimensional measurements using computed tomography at the mm and sub-mm scales
- [JIS B 7440-11:2024](../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md) — JIS B 7440-11:2024 — 製品の幾何特性仕様（GPS）－座標測定システム（CMS）の受入検査及び定期検査－第11部：X線CTの原理を用いた座標測定システム / Geometrical product specifications (GPS) — Acceptance and reverification tests …
- [Moroni & Petrò 2016](../sources/t/threshold-performance-verification-ct_moroni_2016.md) — Impact of the threshold on the performance verification of computerized tomography scanners
- [Muralikrishnan et al. 2021a](../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md) — ASME B89.4.23 performance evaluation tests and geometry errors in X-ray computed tomography systems
- [Reuter et al. 2023](../sources/c/ctsimu2-realistic-simulation_reuter_2023.md) — Introduction to "Realistic Simulation of real CT systems with a basic-qualified Simulation Software — CTSimU2"
- [Sato & Balsamo 2021](../sources/e/eucom-d1-report_euramet_2022.md) — EUCoM Deliverable D1: report describing the procedure for a posteriori (type A) evaluation of measurement uncertainty
- [VDI/VDE 2630 Blatt 1.3:2011-12](../sources/v/vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011.md) — VDI/VDE 2630 Blatt 1.3:2011-12 — = VDI/VDE 2617 Blatt 13:2011-12 Leitfaden zur Anwendung von DIN EN ISO 10360 für Koordinatenmessgeräte mit CT-Sensoren / Guideline for …
- [VDI/VDE 2630 Blatt 2.1:2015-06](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md) — VDI/VDE 2630 Blatt 2.1:2015-06 — Bestimmung der Messunsicherheit und der Prüfprozesseignung von Koordinatenmessgeräten mit CT-Sensoren / Determination of the uncertainty …
- [VDI/VDE 2630 Blatt 2.2](../sources/v/vdi-vde-2630-2-2-simulation-software-draft_vdi_2026.md) — VDI/VDE 2630 Blatt 2.2 — Entwurf:2026-01 Bestimmung der Messunsicherheit durch Simulation — Basisqualifizierung von Software zur Durchstrahlungssimulation / …
- [VDI/VDE 2630 Blatt 2.3](../sources/v/vdi-vde-2630-2-3-digital-twin-project_vdi.md) — VDI/VDE 2630 Blatt 2.3 — Bestimmung der Messunsicherheit durch Simulation — Qualifizierung von digitalen Nachbildungen von CT-Simulationen / Qualification of digital …
- [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md) — Uncertainty determination of X-ray computed tomography dimensional measurements of additively manufactured metal lattice structures. euspen's 21st International …

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row R; scope note for the proposed area on virtual reference objects
- [areas/T01/digest.md](../../areas/T01/digest.md) — overview; topics 2, 7 and 8; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 2.5 row R, row notes and source list; § 3.1 step 2; § 3.3 step 1; § 3.5 step 1; § 5.4; § 5.5
- [overviews/P0.md](../../overviews/P0.md) — § 3.3; § 4 block T01; § 5.1 block T01 (P0-07 and P0-09 items); § 5.2 items for T01
- [STATUS.md](../../STATUS.md) — "Open items": the project spreadsheets
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table (EUCoM open software)

<!-- referenced-by:start -->
## Referenced by

- [Acceptance and reverification test documents for CT](../topics/ct-standards-and-verification/ct-acceptance-test-documents.md)
- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [CT interlaboratory comparisons](../topics/ct-standards-and-verification/ct-interlaboratory-comparisons.md)
- [CT standards and performance verification](../topics/ct-standards-and-verification/README.md)
- [Data quality and limits (stage P)](P-data-quality.md)
- [Digital quality infrastructure](../topics/digital-quality-infrastructure/README.md)
- [Experimental uncertainty routes](experimental-uncertainty-routes.md)
- [Families of reference objects](../topics/reference-objects/reference-object-families.md)
- [First article inspection](../topics/first-article-inspection/README.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: I](../glossary/i.md)
- [How reference objects are calibrated](../topics/reference-objects/calibrating-reference-objects.md)
- [Measurement system analysis and capability](../topics/uncertainty-and-conformity/measurement-capability-and-msa.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reference data and testing of fitting software](fitting-software-reference-data.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Report and output formats](../topics/report-formats/README.md)
- [Reports of laboratories and inspection bodies](../topics/report-formats/laboratory-and-inspection-body-reports.md)
- [Results data model (stage S)](S-results-data-model.md)
- [Scale correction (stage G)](G-scale-correction.md)
- [Simulation-based uncertainty](simulation-based-uncertainty.md)
- [Statements of conformity and guard bands in practice](../topics/uncertainty-and-conformity/statements-of-conformity-in-practice.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [The processing pipeline](../start/pipeline.md)
- [Traceability and the calibration hierarchy](../topics/uncertainty-and-conformity/traceability-and-calibration-hierarchy.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Using certificates automatically](../topics/digital-quality-infrastructure/automated-use-of-certificates.md)
- [Virtual reference objects and digital records](../topics/reference-objects/virtual-reference-objects.md)
<!-- referenced-by:end -->
