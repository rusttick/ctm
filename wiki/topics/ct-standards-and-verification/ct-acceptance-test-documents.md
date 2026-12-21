[Home](../../README.md) › [Topics](../README.md) › [CT standards and performance verification](README.md) › Acceptance test documents

# Acceptance and reverification test documents for CT

These documents say how the maker of a CT system states its dimensional accuracy and how the user checks that statement on site.
Four of them exist side by side, because the planned international part for CT was never published.

## In brief

- A CT system that measures dimensions is treated as a [coordinate measuring system](../../glossary/c.md#coordinate-measuring-system) and tested like a [coordinate measuring machine](../../glossary/c.md#coordinate-measuring-machine): spheres for [probing errors](../../glossary/p.md#probing-error), calibrated lengths for [length errors](../../glossary/l.md#length-measurement-error).
- The draft ISO/DIS 10360-11 (2021) set four characteristics per [material class](../../glossary/m.md#material-class), with [obstructive bodies](../../glossary/o.md#obstructive-body) and qualifiers for prior knowledge; the project was deleted in 2022.
- The German guideline VDI/VDE 2630-1.3 (2011) applies the ISO 10360 tests to CT and was for years the only published document.
- ASME B89.4.23-2020 tests sphere distances, size and form in three material classes and leaves the extent of testing to maker and user.
- JIS B 7440-11:2024 is a Japanese standard set up independently, with the ISO draft as reference.
- ISO 10360-102:2026 fixes only how the symbols of the characteristics are built.

## What the tests are for

- An [acceptance test](../../glossary/a.md#acceptance-test) checks that a newly installed system meets the maker's stated [maximum permissible errors](../../glossary/m.md#maximum-permissible-error) (MPEs) [JIS B 7440-11:2024](../../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md).
- A [reverification test](../../glossary/r.md#reverification-test) repeats it so the user can check the system periodically; an [interim check](../../glossary/i.md#interim-check) is a shorter check in between.
- The tests check the whole measuring chain on calibrated test objects. They do not give the [uncertainty](../../glossary/u.md#uncertainty) of a measurement on a real part; that is [task-specific uncertainty](../../glossary/t.md#task-specific-uncertainty) ([Task-specific uncertainty and test-process suitability for CT](ct-task-specific-uncertainty-standards.md)).
- How these tests are run as a workflow is on [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md).

## ISO/DIS 10360-11 (draft, 2021)

Only the free preview was read: cover, contents, foreword, introduction, scope, normative references and clauses 3 to 5.1 [ISO/DIS 10360-11](../../sources/i/iso-dis-10360-11-preview_iso_2021.md).

- Scope: systems that use attenuation-contrast X-ray CT as a single sensor to measure technical workpieces. Medical uses and native NDT uses such as [defect](../../glossary/d.md#defect) analysis are excluded.
- It aims at comparability with tactile and optical systems and follows ISO 10360-2, -5 and -8 closely.
- Annex A covers hardware configurations; Annex B covers scan modes: axial [fan beam](../../glossary/f.md#fan-beam) and [cone beam](../../glossary/c.md#cone-beam), and [helical](../../glossary/h.md#helical-scan).
- MPEs apply to homogeneous single-material reference standards without gradients; surface [roughness](../../glossary/r.md#roughness) effects are not covered.
- Other sensors count only where they set up the CT measurement; multi-sensor measurement belongs to ISO 10360-9.

Mandatory characteristics, each with an MPE, for each material class j (Pl plastic, Al aluminium, Fe steel):

- probing form dispersion error P_Form.Sph.D95%.j::CT, the width of the spherical shell that holds 95 % of the points on a test sphere;
- probing [form error](../../glossary/f.md#form-error) P_Form.Sph.All.j::CT, from all points;
- probing size error P_Size.Sph.All.j::CT, the least-squares diameter minus the calibrated diameter;
- volumetric length [measurement error](../../glossary/m.md#measurement-error) E_Vol.j::CT, a two-point distance between fitted elements such as sphere centres.

Other concepts in the preview:

- A [bidirectional length error](../../glossary/l.md#length-measurement-error) E_Bi is an option (Annex D); the draft states it is larger in magnitude than E_Vol in nearly all cases.
- An obstructive body is an uncalibrated piece of the same material class placed beside the reference standard to lengthen the X-ray path.
- The [penetration length](../../glossary/p.md#penetration-length) L_p sums the paths through standard, obstructive body and auxiliary material. The maker rates a maximum L_p,max(j), with [tube voltage](../../glossary/t.md#tube-voltage), power, [prefilter](../../glossary/p.md#prefilter), [exposure time](../../glossary/e.md#exposure-time) and measurement parameters.
- MPEs may depend on measured length L and penetrated length L_p; an example form is A + B·L + C·L_p.
- If needed, MPEs may also depend on [source-to-detector distance](../../glossary/s.md#source-to-detector-distance), [measurement volume](../../glossary/m.md#measurement-volume) and temperature.
  - A minimum and a maximum measurement volume (V1, V2) are tied to magnifications M1 and M2; single-scan projection times τ_min and τ_max are stated.
- A characteristic found with prior knowledge (nominal composition, CAD geometry, nominal normals) carries a [pre-knowledge qualifier](../../glossary/p.md#pre-knowledge-qualifier), PreK or CAD.
  - A full set of mandatory characteristics must be stated either with or without prior knowledge.
- The specification is for reference standards in air; the software version should be stated.

Seen only as headings in the contents: material classes and homogeneity, thermal expansion of reference standards, roughness and form of standards, the test procedures, [conformity](../../glossary/c.md#conformity) for the three kinds of test, and data-sheet indication.
The annexes cover reference standards for length errors, optional characteristics, [resolution](../../glossary/r.md#resolution) statements, a normative adjustment for standards with unusual [thermal expansion](../../glossary/c.md#coefficient-of-thermal-expansion), normative [test value uncertainty](../../glossary/t.md#test-value-uncertainty), a report template and the [GPS matrix](../../glossary/g.md#gps-matrix).

## VDI/VDE 2630-1.3 (Germany, 2011)

- VDI/VDE 2630 Blatt 1.3:2011-12 is the same document as VDI/VDE 2617 Blatt 13; its draft appeared in 2009 [VDI/VDE 2630-1.3](../../sources/v/vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011.md).
- It specifies accuracy characteristics of coordinate measuring machines with CT sensors and their tests, following DIN EN ISO 10360. Only a five-page preview was read.
- Contents: fundamentals and sensor types; an acceptance test with probing error and length measurement error; monitoring with test specimens.
- A clause treats material- and geometry-dependent influence by measuring [calibrated workpieces](../../glossary/c.md#calibrated-workpiece) and test specimens.
- Annex A covers [structural resolution](../../glossary/s.md#structural-resolution) for dimensional measurement (structural standard, definition, test, statement); Annex B gives old and new symbols.
- As the guideline defines it, the length error includes the probing errors [Moroni & Petrò 2016](../../sources/t/threshold-performance-verification-ct_moroni_2016.md); see [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md).
- NIST authors wrote in 2019 that it was then the only published CT guideline and that its tests were not exhaustive [Muralikrishnan et al. 2019a](../../sources/x/xct-performance-detector-geometry-errors_muralikrishnan_2019.md).
- The guideline belongs to a German series: [The VDI/VDE 2630 guideline series](vdi-vde-2630-series.md).

## ASME B89.4.23-2020 (United States)

- Dated 30 November 2020 in a library record and released early in 2021 according to NIST authors; 40 pages; not read [ASME B89.4.23-2020](../../sources/a/asme-b89-4-23-xct-performance-evaluation_asme_2020.md).
- It specifies the dimensional accuracy of industrial CT for sphere centre-to-centre lengths and for sphere size and form, on sphere-based test objects of homogeneous material.
- A test object combines spheres with an uncalibrated obstructing body of any shape that imitates the material of complex workpieces.
- Three material classes: plastic polymers, aluminium alloys and steel alloys. Other materials, multi-material parts, [density gradients](../../glossary/d.md#density-gradient) and medical CT are out of scope.
- It applies at the material–air interface, internal cavities included; systems with several sources, detectors or scan modes may be specified per mode.
- Testing is not mandatory: extent and cost are agreed between maker and user.
- It gives no MPEs for detecting high-frequency form errors, because contrast is limited under heavy penetration.
- The test layout reported by NIST authors (112 lengths in four planes, two magnifications) is on [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md).

## JIS B 7440-11:2024 (Japan)

The free preview was read: cover, committee page, contents, foreword, introduction and clause 1 [JIS B 7440-11:2024](../../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md).

- Established 21 March 2024. Its introduction states that the ISO project was withdrawn unpublished and that the JIS was set up independently, using ISO/DIS 10360-11 as reference.
- It is a GPS general standard. It applies JIS B 0024 principles and the default [decision rule](../../glossary/d.md#decision-rule) of JIS B 0641-1, the Japanese counterpart of ISO 14253-1.
- Two aims: a test of form and size errors on spheres, and a test of the indication error on calibrated lengths. The stated benefit is direct [traceability](../../glossary/t.md#traceability) to the metre.
- Characteristics: probing form error at 100 % and at 95 % of points, probing size error, and volumetric length measurement error.
- Clauses cover conformity for acceptance and reverification, examples of acceptance, reverification and interim check, and data-sheet indication.
- Annex A describes test standards for the volumetric length error.
- No clause titles for material classes, obstructive bodies or prior-knowledge qualifiers appear in the contents. Whether clauses 5 and 6 contain them is not visible.
- The Japanese calibration scheme for coordinate measuring machines lists it among its standards: see [Accreditation of CT laboratories](accreditation-of-ct-laboratories.md).

## Symbol grammar: ISO 10360-102:2026

- This first edition sets the grammar of the symbols for characteristics across the ISO 10360 series, for example P_Form.Sph.D95%.j::CT or E_Vol.j:PreK:CT,MPE [ISO 10360-102:2026](../../sources/i/iso-10360-102-symbol-grammar_iso_2026.md).
- It does not define what the symbols mean; the parts that introduce them do. The text was not read.

## Gaps and open questions

- Which document a CT acceptance test should cite while no ISO part is published.
- The MPE forms, material classes and test layout of JIS B 7440-11 beyond its contents page are unknown.
- The test clauses, annexes and conformity rules of the ISO draft were beyond the preview.
- The research holds no description of the scope or content of ASTM CT standards; see [NDT standards for CT systems](ndt-ct-standards.md).
- How results found with CAD knowledge relate to CAD-based [surface determination](../../glossary/s.md#surface-determination) is open.

## See also

- [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md) — the test layouts side by side.
- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md) — the tests as a workflow.
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../reference-objects/sphere-based-length-standards.md) — the spheres, ball plates and other objects the tests use.
- [Statements of conformity and guard bands in practice](../uncertainty-and-conformity/statements-of-conformity-in-practice.md) — test value uncertainty and decision rules for verification.

## Sources

- [ASME B89.4.23-2020](../../sources/a/asme-b89-4-23-xct-performance-evaluation_asme_2020.md) — ASME B89.4.23-2020 — X-Ray Computed Tomography (CT) Performance Evaluation
- [ISO 10360-102:2026](../../sources/i/iso-10360-102-symbol-grammar_iso_2026.md) — ISO 10360-102:2026 — GPS — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 102: Grammar of symbols for metrological characteristics and …
- [ISO/DIS 10360-11:2021](../../sources/i/iso-dis-10360-11-preview_iso_2021.md) — ISO/DIS 10360-11:2021 — Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the …
- [JIS B 7440-11:2024](../../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md) — JIS B 7440-11:2024 — 製品の幾何特性仕様（GPS）－座標測定システム（CMS）の受入検査及び定期検査－第11部：X線CTの原理を用いた座標測定システム / Geometrical product specifications (GPS) — Acceptance and reverification tests …
- [Moroni & Petrò 2016](../../sources/t/threshold-performance-verification-ct_moroni_2016.md) — Impact of the threshold on the performance verification of computerized tomography scanners
- [Muralikrishnan et al. 2019a](../../sources/x/xct-performance-detector-geometry-errors_muralikrishnan_2019.md) — X-ray computed tomography instrument performance evaluation, Part I: Sensitivity to detector geometry errors
- [VDI/VDE 2630 Blatt 1.3:2011-12](../../sources/v/vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011.md) — VDI/VDE 2630 Blatt 1.3:2011-12 — = VDI/VDE 2617 Blatt 13:2011-12 Leitfaden zur Anwendung von DIN EN ISO 10360 für Koordinatenmessgeräte mit CT-Sensoren / Guideline for …

## Built from

- [areas/P0-07/digest.md](../../../areas/P0-07/digest.md) — L3 overview (acceptance tests, terminology, open questions); L2 topic "Acceptance and reverification tests"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-07; § 3.2 and 3.5; § 3.10 (JIS)

<!-- referenced-by:start -->
## Referenced by

- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md)
- [CT standards and performance verification](README.md)
- [Design criteria and the choice of artefact](../reference-objects/artefact-design-and-choice.md)
- [Families of reference objects](../reference-objects/reference-object-families.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: H](../../glossary/h.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: O](../../glossary/o.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: R](../../glossary/r.md)
- [Good-practice certificates and the refType vocabulary](../digital-quality-infrastructure/good-practice-certificates-and-reftypes.md)
- [History and status of CT standardisation](ct-standardisation-history-and-status.md)
- [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md)
- [National CT standards and practice](national-ct-standards.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
- [NDT standards for CT systems](ndt-ct-standards.md)
- [Penetration limits and voltage selection](../xray-physics-and-material-limits/penetration-limits-and-voltage-selection.md)
- [Reference data and testing of fitting software](../../stages/fitting-software-reference-data.md)
- [Results from the system software (data level D5)](../../data-levels/D5-system-results.md)
- [Surface determination (stage I)](../../stages/I-surface-determination.md)
- [The VDI/VDE 2630 guideline series](vdi-vde-2630-series.md)
- [Topics](../README.md)
<!-- referenced-by:end -->
