[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Design criteria and the choice of artefact

# Design criteria and the choice of artefact

What an artefact can reveal depends on its features, materials, size and layout, so the sources state rules for designing one and argue about which kind a standard should require.
The disagreement over artefacts is the reason given for abandoning the ISO draft for CT [acceptance tests](../../glossary/a.md#acceptance-test) after twelve years.

## In brief

- Stated design rules: match the [measurands](../../glossary/m.md#measurand) to the application, prefer continuous features and simple shapes, prefer features whose position does not depend on the surface threshold, and plan for transport.
- Size must follow the scanner: an object filling the measuring volume was far more sensitive to geometry errors than a smaller centred one.
- Material-neutral artefacts (spheres) and material-sensitive ones ([hole plates](../../glossary/h.md#hole-plate), [step cylinders](../../glossary/s.md#step-cylinder)) expose different errors, and sources disagree whether one kind suffices.
- Same-material artefacts were built to match real parts, against the use of standard ruby or ceramic spheres.
- An ISO working group compared artefact types in a decision matrix and left open whether to prescribe one type or only design criteria.
- Japanese test proposals paired four provisional tests with four kinds of gauge.

## Design rules stated by the sources

- A Padova good-practice guide [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md):
  - match measurands to the final application; prefer continuous over discrete features and simple geometric primitives;
  - design for few machining set-ups and for transport and packaging;
  - choose materials by use, stability, attenuation, machinability, cost, homogeneity and joining.
- A Croatian thesis adds rules beyond the German guideline [Horvatić Novak 2018](../../sources/c/ct-traceability-dimensional-metrology-thesis_horvaticnovak_2018.md):
  - features independent of the grey-value threshold; material penetrable at the available power; material stable in time;
  - the whole object visible at high magnification; low-attenuation fixtures that leave the grey-value histogram undisturbed.
  - It states that no existing [reference object](../../glossary/r.md#reference-object) removes all systematic errors in general.
- A Zaragoza design derives rules from the reference instruments' access and from CT penetration, with polymer [wall thickness](../../glossary/w.md#wall-thickness) tied to [tube voltage](../../glossary/t.md#tube-voltage) [Albajez et al. 2021](../../sources/r/reference-standard-xct-macro-micro_albajez_2021.md).
- PTB scales hole-plate size and hole diameter to tube voltage and material [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md); see [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md).
- A geometry test body places spheres so that no two overlap in any [projection](../../glossary/p.md#projection) [Neukamm et al. 2010](../../sources/c/ct-geometry-test-body-photogrammetry_neukamm_2010.md).
- A Chinese step [ball plate](../../glossary/b.md#ball-plate) found its sphere layout by simulation, response surfaces and clustering [Tan et al. 2025](../../sources/s/step-ball-plate-xray-3d-measuring-machine_tan_2025.md).
- Since scan time does not grow with the number of features, redundant features cost nothing [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md).

## Size and layout

- In a NIST simulation, only an object filling the volume reached a sensitivity ratio of at least 0.9 to all 55 geometry errors; a 66 % centred one caught about a tenth [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md).
- Magnification alone does not fix sensitivity; both source–object and source–detector distances must be stated [Jaganmohan et al. 2021](../../sources/x/xct-performance-magnifications_jaganmohan_2021.md).
- Near-planar [sphere forests](../../glossary/s.md#sphere-forest) gain from several heights [Fujimoto et al. 2015](../../sources/d/dimensional-xct-development_fujimoto_2015.md).
- Several artefacts of different sizes may be needed to see stage errors at all magnifications [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- One test object was made at two scales to fill a small and a 200 mm volume [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
  - It notes the ISO draft conditions: longest length at least 85 % of the volume diagonal, shortest at most 20 %, object at least a third of the volume diameter.
- A single plate cannot represent the whole volume, so one group arranged three plates in a triangle [Su et al. 2019](../../sources/l/lattice-dimension-traceable-holeplate_su_2019.md).
- Which positions and lengths see which geometry errors is on [Test positions and sensitivity to geometry errors](../ct-standards-and-verification/ct-test-positions-and-geometry-errors.md).

## Material-neutral or material-specific

- PTB groups length artefacts into those with [material influence](../../glossary/m.md#material-influence) (hole plates, calotte standards, internal features) and those with almost none (sphere forests, stylus stars) [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md).
- Japanese tests found the hole plate blind to material in one set-up [Matsuzaki et al. 2015](../../sources/m/material-dependent-xct-errors_matsuzaki_2015.md), but sensitive through hole [form errors](../../glossary/f.md#form-error) in another [Matsuzaki et al. 2017](../../sources/b/bidirectional-measurement-material-xct_matsuzaki_2017.md).
- Two other studies saw hole-plate results change with pose [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md) [Corcoran et al. 2016](../../sources/x/xct-performance-observations-holeplate_corcoran_2016.md).
- A Nanjing group notes that commercial ruby or alumina spheres differ in material from real parts, and builds titanium plates instead [Su et al. 2019](../../sources/l/lattice-dimension-traceable-holeplate_su_2019.md).
- A modular AlSi10Mg artefact likewise matches the alloy of the parts it serves [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md).
- The artefacts are described on [Artefacts for material influence and multi-material parts](material-influence-artefacts.md).

## The standardisation debate

- An Italian meeting report on ISO/TC 213 WG 10 states that ISO/DIS 10360-11 was abandoned after twelve years for lack of consensus, mainly over the test artefacts [Balsamo 2023](../../sources/i/iso-tc213-wg10-ct-artefact-debate_balsamo_2023.md).
  - Two reasons are given: CT error sources were not settled enough to agree which tests reveal them, and countries pushed their own approaches.
  - A new ISO technical specification on CT was started, led by NMIJ and PTB.
- The group then rated proposed artefact types in a [Pugh matrix](../../glossary/p.md#pugh-matrix), among them a sphere forest, a ball plate and a cylinder with spheres [Balsamo 2023](../../sources/i/iso-tc213-wg10-ct-artefact-debate_balsamo_2023.md).
  - Open: prescribe one type for comparability, or set design criteria and leave the choice free.
  - An experimental comparison of artefacts on the same CT was proposed; it needs shared artefacts and many systems.
- Japanese provisional tests and their gauges [Fujimoto et al. 2016](../../sources/x/xct-accuracy-evaluation-standardization_fujimoto_2016.md):
  - probing with a silicon nitride sphere; material-independent length with a multi-ruby-sphere gauge;
  - material influence with an aluminium step cylinder; length with material on an aluminium hole plate.
  - The authors expected the standard to take several more years.
- The draft's history is worded differently across sources ([overviews/P0.md](../../../overviews/P0.md) § 7); it is told on [History and status of CT standardisation](../ct-standards-and-verification/ct-standardisation-history-and-status.md).
- How the published documents differ in artefacts and test lengths is on [How the CT acceptance test designs differ](../ct-standards-and-verification/ct-acceptance-test-designs-compared.md).

## Gaps and open questions

- Whether artefacts with low and with high material influence test the same error sources is not settled.
- Whether step cylinders, hole plates or [rotationally asymmetric gauges](../../glossary/r.md#rotationally-asymmetric-gauge) best serve the material-influence test is open; findings conflict.
- Whether same-material or material-neutral artefacts better support [traceability](../../glossary/t.md#traceability) for real parts is open.
- Whether a standard should prescribe one artefact type or design criteria remained undecided in 2023.

## See also

- [Families of reference objects](reference-object-families.md) — the families being chosen between.
- [Acceptance and reverification test documents for CT](../ct-standards-and-verification/ct-acceptance-test-documents.md) — the documents that set the tests.
- [Materials and stability of reference objects](artefact-materials-and-stability.md) — properties behind the material rules.
- [Operator choices in CT performance tests](../ct-standards-and-verification/operator-choices-in-ct-verification.md) — choices in running a test.

## Sources

- [Albajez et al. 2021](../../sources/r/reference-standard-xct-macro-micro_albajez_2021.md) — Reference standard for the uncertainty estimation of X-ray computed tomography measurements of complex macro- and micro-geometries
- [Balsamo 2023](../../sources/i/iso-tc213-wg10-ct-artefact-debate_balsamo_2023.md) — Riunione della ISO/TC213 Dimensional and Geometrical Product Specification and Verification, Londra (GB), 2023-02-27/03-10 [Report on the ISO/TC 213 meeting, London …
- [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md) — Coordinate metrology using computed tomography systems — an overview of PTB's activities with a focus to standardization
- [Corcoran et al. 2016](../../sources/x/xct-performance-observations-holeplate_corcoran_2016.md) — Observations on the performance of X-ray computed tomography for dimensional metrology
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Fujimoto et al. 2015](../../sources/d/dimensional-xct-development_fujimoto_2015.md) — Development of dimensional X-ray computed tomography
- [Fujimoto et al. 2016](../../sources/x/xct-accuracy-evaluation-standardization_fujimoto_2016.md) — X線CT装置の精度評価法標準化と高度化 [Development of X-ray CT system for dimensional metrology and standardization of accuracy evaluation method]
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md) — Metrological evaluation and classification of porosity in metal additive manufacturing using X-ray computed tomography
- [Horvatić Novak 2018](../../sources/c/ct-traceability-dimensional-metrology-thesis_horvaticnovak_2018.md) — Uspostavljanje sljedivosti kod računalne tomografije u dimenzionalnom mjeriteljstvu [Establishing traceability of computed tomography in dimensional metrology]
- [Jaganmohan et al. 2021](../../sources/x/xct-performance-magnifications_jaganmohan_2021.md) — X-ray computed tomography instrument performance evaluation, Part III: Sensitivity to detector geometry and rotation stage errors at different magnifications
- [Matsuzaki et al. 2015](../../sources/m/material-dependent-xct-errors_matsuzaki_2015.md) — 幾何形状計測用X線CTにおける試料材質由来の寸法測定誤差に関する研究 [Detecting measurement error caused by object material for dimensional X-ray CT]
- [Matsuzaki et al. 2017](../../sources/b/bidirectional-measurement-material-xct_matsuzaki_2017.md) — A study of mechanism of bi-directional measurement influenced by material on dimensional measurement using X-ray CT. International Journal of Automation Technology …
- [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md) — ASME B89.4.23 performance evaluation tests and geometry errors in X-ray computed tomography systems
- [Neukamm et al. 2010](../../sources/c/ct-geometry-test-body-photogrammetry_neukamm_2010.md) — Untersuchung der geometrischen Eigenschaften industrieller CT mit Hilfe eines neuartigen Prüfkörpers und den Methoden der Photogrammetrie [Investigation of the geometric …
- [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md) — Simple interim check of measuring performance for X-ray computed tomography used as coordinate measuring system
- [Su et al. 2019](../../sources/l/lattice-dimension-traceable-holeplate_su_2019.md) — 基于轮廓特征的点阵尺寸可溯源测量 [Traceable dimensional measurement of lattice structures based on contour features]
- [Tan et al. 2025](../../sources/s/step-ball-plate-xray-3d-measuring-machine_tan_2025.md) — X射线三维尺寸测量机台阶球板标准器的研制及应用 [Development and application of a step ball-plate standard for X-ray three-dimensional size measuring machines]
- [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md) — X-ray computed tomography for coordinate metrology and industrial applications
- [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md) — Performance testing of dimensional X-ray computed tomography systems

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 open questions and language-sweep open questions; L2 "Standardisation status", "Material-influence gauges"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-09 (open questions); § 5.1 track T01 items attributed to P0-09; § 7 (ISO 10360-11 wording)

<!-- referenced-by:start -->
## Referenced by

- [Artefacts for material influence and multi-material parts](material-influence-artefacts.md)
- [Families of reference objects](reference-object-families.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: P](../../glossary/p.md)
- [History and status of CT standardisation](../ct-standards-and-verification/ct-standardisation-history-and-status.md)
- [Materials and stability of reference objects](artefact-materials-and-stability.md)
- [Reference objects and calibration artefacts](README.md)
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](sphere-based-length-standards.md)
- [Workpiece-like reference objects and master samples](workpiece-like-reference-objects.md)
<!-- referenced-by:end -->
