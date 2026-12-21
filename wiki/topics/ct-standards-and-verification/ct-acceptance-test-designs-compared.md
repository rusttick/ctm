[Home](../../README.md) › [Topics](../README.md) › [CT standards and performance verification](README.md) › Test designs compared

# How the CT acceptance test designs differ

The CT [acceptance test](../../glossary/a.md#acceptance-test) documents agree on the principle, spheres for [probing errors](../../glossary/p.md#probing-error) and calibrated lengths for length errors, but differ in what they measure, where, how often and against which limit.
Because results from one design cannot simply be compared with another, the choice of document shapes what a stated accuracy means.

## In brief

- The German guideline adds the probing errors into the length error; the ISO draft and the American standard keep length, size and form separate.
- The ISO draft and the American standard state limits per [material class](../../glossary/m.md#material-class) and add an [obstructive body](../../glossary/o.md#obstructive-body); the German guideline treats [material influence](../../glossary/m.md#material-influence) with [calibrated workpieces](../../glossary/c.md#calibrated-workpiece).
- Longest test lengths differ: at least 66 % of the longest possible length in the American standard and the earlier ISO drafts, at least 85 % of the volume diagonal in the 2021 ISO draft.
- One paper judged the American layout (112 lengths in four planes) not compatible with the German and ISO approach.
- Limits are written as a constant plus a length term; the ISO draft adds a term for penetrated length.
- Bidirectional, unidirectional and centre-to-centre lengths react differently to scale and local errors.
- Which document to cite while no ISO part exists is an open question in the record.

## Characteristics side by side

| document | probing tests | length test | material |
|---|---|---|---|
| VDI/VDE 2630-1.3 | form P_F and size P_S on one sphere | E, includes P_S and P_F | calibrated workpieces; G_S, G_F, G_G |
| ISO/DIS 10360-11 | form (95 % and all points), size | E_Vol; E_Bi optional | Pl, Al, Fe; obstructive body; L_p,max |
| ASME B89.4.23 | sphere form, sphere size | sphere centre-to-centre distance | three classes; obstructing body |
| JIS B 7440-11 | form (100 % and 95 %), size | volumetric length | not visible in the preview |

- Sources: [VDI/VDE 2630-1.3](../../sources/v/vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011.md), [ISO/DIS 10360-11](../../sources/i/iso-dis-10360-11-preview_iso_2021.md), [ASME B89.4.23-2020](../../sources/a/asme-b89-4-23-xct-performance-evaluation_asme_2020.md), [JIS B 7440-11:2024](../../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md).
- The German length error is |E| = |L_ka − L_kr + P_S| + P_F; a size bias in the spheres therefore passes into it, unlike the separate ISO 10360 tests for CMMs [Moroni & Petrò 2016](../../sources/t/threshold-performance-verification-ct_moroni_2016.md).
  - A later paper writes it as E = L_ka − L_kr + P_S + P_F [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
- The material- and geometry-dependent errors G_S (diameter), G_F (form of a circular section) and G_G ([straightness](../../glossary/s.md#straightness) of a bore axis) come from a [step cylinder](../../glossary/s.md#step-cylinder) [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md).

## Test lengths, directions and planes

- German guideline, as applied: five test lengths in seven spatial directions, each measured three times [Moroni & Petrò 2016](../../sources/t/threshold-performance-verification-ct_moroni_2016.md) [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
- An ISO committee draft of about 2016, as summarised in a Polish paper [Ratajczyk & Kowaluk 2016](../../sources/c/ct-accuracy-verification-methods_ratajczyk_2016.md):
  - seven directions (four required), five lengths, three repeats: typically 210 length measurements over two sizes of measuring volume;
  - shortest length at least 30 mm, longest at least 66 % of the volume diagonal;
  - form and [roughness](../../glossary/r.md#roughness) of the reference standard below 20 % of any probing MPE;
  - two measuring modes, stationary "in-image" (St, no [stitching](../../glossary/s.md#stitching) of partial images) and translational "on-image" (Tr), with symbols such as E_Bi:Tr:CT, E_Bi:St:CT and E_Uni::CT;
  - G_S, G_F and G_G from a stepped cylinder, and a [multi-sphere standard](../../glossary/m.md#multi-sphere-standard) usable for both probing and length tests.
- The 2021 ISO draft, as reported: longest length at least 85 % of the volume diagonal, shortest at most 20 %, test object at least one third of the volume diameter [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
  - Its German publication (E DIN EN ISO 10360-11:2021-04) uses lengths up to 85 % of the largest distance in the volume, against 66 % in the German guideline and the American standard [Wohlgemuth et al. 2022](../../sources/a/acceptance-reverification-ct-simulative-misalignments_wohlgemuth_2022.md).
  - The 66 % rule comes from ISO 10360-2, -7 and -8 for other [coordinate measuring systems](../../glossary/c.md#coordinate-measuring-system) [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- American standard, as reported by NIST authors for one rated material [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md):
  - 112 test lengths in four planes, 28 per plane, at least eight spheres per plane;
  - planes horizontal, vertical, diagonal (about 45° to the rotation axis) and one chosen by the user; six mandatory line orientations in the first three;
  - planes split between two magnifications; at least one line per plane of at least 66 % of the longest possible length in that plane;
  - 32 form values from unconstrained least-squares spheres; 2D or 3D [reference objects](../../glossary/r.md#reference-object) and several scans allowed.
- One paper judged the American layout not compatible with the German and ISO approach (eight coplanar spheres, 28 lengths, six lines, three planes, three materials) [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
- Whether 85 % is needed was studied by simulation: see [Test positions and sensitivity to geometry errors](ct-test-positions-and-geometry-errors.md).

## Forms of the error limit

- ISO draft: MPE as a function of L and L_p, for example A + B·L + C·L_p [ISO/DIS 10360-11](../../sources/i/iso-dis-10360-11-preview_iso_2021.md).
- German guideline as used in practice: E_MPE = A + L/B; makers also state a unidirectional [sphere distance error](../../glossary/s.md#sphere-distance-error) limit SD_MPE [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
- Examples of stated limits:
  - a micro-CT with E_MPE = (0.02 L + 20) µm [Moroni & Petrò 2016](../../sources/t/threshold-performance-verification-ct_moroni_2016.md);
  - a laboratory metrology CT with MPE (4.5 + L/100) µm, written MPE_E = ±(A + L/K) [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md).
- A test of four systems suggested limits that depend on [voxel size](../../glossary/v.md#voxel-size); the best fixed-gradient fit to its data was 11.1 + (L/mm)/50 µm [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
- Whether a limit linear in length holds up to 85 % of the diagonal is open.

## Which lengths see which errors

- A tutorial compares bidirectional, unidirectional and centre-to-centre lengths with the probing size and [form errors](../../glossary/f.md#form-error) [Matsuzaki 2022](../../sources/x/xct-measurement-performance_matsuzaki_2022.md):
  - a [scale error](../../glossary/s.md#scale-error) affects all three lengths;
  - local distortion affects only bidirectional lengths and the probing errors.
- The Japanese calibration guidance for [coordinate measuring machines](../../glossary/c.md#coordinate-measuring-machine) distinguishes three measurement types [NITE IAJapan 2026a](../../sources/j/jcss-technical-guidance-cmm-jct20113_nite_2026.md):
  - size measurement, with opposite probing directions (bidirectional);
  - spacing measurement, which includes unidirectional lengths;
  - volumetric length measurement, as in JIS B 7440-11 and -13, insensitive to probing direction.

## Test value uncertainty and conformity

- The ISO draft has a normative annex on [test value uncertainty](../../glossary/t.md#test-value-uncertainty) and one on adjusting results for reference standards with unusual thermal expansion [ISO/DIS 10360-11](../../sources/i/iso-dis-10360-11-preview_iso_2021.md).
- The earlier draft asked for a standard with an expansion coefficient above 2 × 10⁻⁶ K⁻¹. Otherwise it allowed a substitute calculation for 8–13 × 10⁻⁶ K⁻¹ or an extra length of about 50 % of the largest [Ratajczyk & Kowaluk 2016](../../sources/c/ct-accuracy-verification-methods_ratajczyk_2016.md).
- ISO 14253-5 sets test value [uncertainty](../../glossary/u.md#uncertainty) for verification tests, and ISO/TS 23165 for coordinate measuring machines [ISO 14253-5:2015](../../sources/i/iso-14253-5-uncertainty-verification-testing_iso_2015.md) [ISO/TS 23165:2006](../../sources/i/iso-ts-23165-cmm-test-uncertainty_iso_2006.md).
  - The Japanese calibration guidance references ISO/TS 23165 [NITE IAJapan 2026a](../../sources/j/jcss-technical-guidance-cmm-jct20113_nite_2026.md).
- One test computed it with a Student t factor for two [degrees of freedom](../../glossary/d.md#degrees-of-freedom) and a thermal term [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
- JIS B 7440-11 uses the default [decision rule](../../glossary/d.md#decision-rule) of JIS B 0641-1, the counterpart of ISO 14253-1 [JIS B 7440-11:2024](../../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md) [ISO 14253-1:2017](../../sources/i/iso-14253-1-decision-rules_iso_2017.md).

## Applying the German parameters with in-house gauges

A Warsaw group applied the German parameter set to a laboratory metrology CT [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md).

- Length error with sphere gauges: in-house 13- and 16-sphere gauges gave 78 and 120 reference distances in six series; a 22-stylus gauge from the maker served for the test.
- G_S, G_F and G_G with an aluminium stepped cylinder: seven steps from 40 to 10 mm, a 5 mm through-bore, calibrated on a CMM.
- Conditions: 130 kV, 39 W, magnification 2.86, three repeats; the stepped cylinder was measured ten times per diameter.
- All length-error series stayed within the maker's MPE, with deviations up to 1.8 µm, as stated.
- G_S ran from −11 to −22 µm for outer diameters; for inner diameters from about −1 µm to above 0.1 mm, the largest attributed to a damaged bore. G_G was 0.057 mm.
- The authors note that [gauge blocks](../../glossary/g.md#gauge-block) are limited to about 30 mm because the beam crosses the whole block; sphere-based gauges avoid this.
- The paper reads the two Polish mode names as fan-beam (2D) and cone-beam (3D) measurement, labelled TS and TT; the summary of the ISO draft reads them as stationary and translational modes (St, Tr).

## Gaps and open questions

- Which document a CT acceptance test should cite while no ISO part is published.
- Whether an MPE linear in length remains valid up to 85 % of the volume diagonal.
- How the JIS test layout compares; only its contents were read.
- The ISO committee drafts before 2021 are known only through one Polish summary.

## See also

- [Acceptance and reverification test documents for CT](ct-acceptance-test-documents.md) — each document on its own.
- [Test positions and sensitivity to geometry errors](ct-test-positions-and-geometry-errors.md) — why lengths and positions are chosen as they are.
- [Operator choices in CT performance tests](operator-choices-in-ct-verification.md) — how threshold and protocol change the outcome.
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../reference-objects/sphere-based-length-standards.md) and [Artefacts for material influence and multi-material parts](../reference-objects/material-influence-artefacts.md) — the sphere gauges, ball plates and step cylinders.

## Sources

- [ASME B89.4.23-2020](../../sources/a/asme-b89-4-23-xct-performance-evaluation_asme_2020.md) — ASME B89.4.23-2020 — X-Ray Computed Tomography (CT) Performance Evaluation
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [ISO 14253-1:2017](../../sources/i/iso-14253-1-decision-rules_iso_2017.md) — ISO 14253-1:2017 — Geometrical product specifications (GPS) — Inspection by measurement of workpieces and measuring equipment — Part 1: Decision rules for verifying …
- [ISO 14253-5:2015](../../sources/i/iso-14253-5-uncertainty-verification-testing_iso_2015.md) — ISO 14253-5:2015 — GPS — Inspection by measurement of workpieces and measuring equipment — Part 5: Uncertainty in verification testing of indicating measuring …
- [ISO/DIS 10360-11:2021](../../sources/i/iso-dis-10360-11-preview_iso_2021.md) — ISO/DIS 10360-11:2021 — Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the …
- [ISO/TS 23165:2006](../../sources/i/iso-ts-23165-cmm-test-uncertainty_iso_2006.md) — ISO/TS 23165:2006 — GPS — Guidelines for the evaluation of coordinate measuring machine (CMM) test uncertainty
- [JIS B 7440-11:2024](../../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md) — JIS B 7440-11:2024 — 製品の幾何特性仕様（GPS）－座標測定システム（CMS）の受入検査及び定期検査－第11部：X線CTの原理を用いた座標測定システム / Geometrical product specifications (GPS) — Acceptance and reverification tests …
- [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md) — Wzorce do badania dokładności przemysłowych tomografów komputerowych i przykłady ich zastosowania [Gauges for accuracy tests of industrial CT scanners and examples of …
- [Matsuzaki 2022](../../sources/x/xct-measurement-performance_matsuzaki_2022.md) — X線CTの計測性能 [Introduction of the measurement performance of X-ray CT]
- [Moroni & Petrò 2016](../../sources/t/threshold-performance-verification-ct_moroni_2016.md) — Impact of the threshold on the performance verification of computerized tomography scanners
- [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md) — ASME B89.4.23 performance evaluation tests and geometry errors in X-ray computed tomography systems
- [NITE IAJapan 2026a](../../sources/j/jcss-technical-guidance-cmm-jct20113_nite_2026.md) — JCSS技術的要求事項適用指針 登録に係る区分：長さ 校正手法の区分の呼称：形状測定器 計量器等の種類：座標測定機 (JCT20113-09), 9th edition, revised 2026-04-01
- [Ratajczyk & Kowaluk 2016](../../sources/c/ct-accuracy-verification-methods_ratajczyk_2016.md) — Metody sprawdzania dokładności przemysłowych tomografów komputerowych [Methods of accuracy verification of industrial CT scanners]
- [VDI/VDE 2630 Blatt 1.3:2011-12](../../sources/v/vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011.md) — VDI/VDE 2630 Blatt 1.3:2011-12 — = VDI/VDE 2617 Blatt 13:2011-12 Leitfaden zur Anwendung von DIN EN ISO 10360 für Koordinatenmessgeräte mit CT-Sensoren / Guideline for …
- [Wohlgemuth et al. 2022](../../sources/a/acceptance-reverification-ct-simulative-misalignments_wohlgemuth_2022.md) — Acceptance and reverification testing for industrial computed tomography – a simulative study on geometrical misalignments
- [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md) — Performance testing of dimensional X-ray computed tomography systems

## Built from

- [areas/P0-07/digest.md](../../../areas/P0-07/digest.md) — L3 overview (open questions, terminology); L2 topic "Acceptance and reverification tests"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-07; § 3.3; § 5.1 items for P0-07

<!-- referenced-by:start -->
## Referenced by

- [Acceptance and reverification test documents for CT](ct-acceptance-test-documents.md)
- [Accreditation of CT laboratories](accreditation-of-ct-laboratories.md)
- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md)
- [CT standards and performance verification](README.md)
- [Design criteria and the choice of artefact](../reference-objects/artefact-design-and-choice.md)
- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: S](../../glossary/s.md)
- [History and status of CT standardisation](ct-standardisation-history-and-status.md)
- [Hole plates, calotte standards and step gauges](../reference-objects/hole-plates-and-step-gauges.md)
- [Material and defect coverage](../../threads/material-and-defect-coverage.md)
- [National CT standards and practice](national-ct-standards.md)
- [Operator choices in CT performance tests](operator-choices-in-ct-verification.md)
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../reference-objects/sphere-based-length-standards.md)
- [Statements of conformity and guard bands in practice](../uncertainty-and-conformity/statements-of-conformity-in-practice.md)
- [Task-specific uncertainty and test-process suitability for CT](ct-task-specific-uncertainty-standards.md)
- [Test positions and sensitivity to geometry errors](ct-test-positions-and-geometry-errors.md)
<!-- referenced-by:end -->
