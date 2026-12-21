[Home](../../README.md) › [Topics](../README.md) › [First article inspection](README.md) › Measuring and recording results

# Measuring and recording results in first article inspection

[First article](../../glossary/f.md#first-article) rules say how each result is written down, as a measured value or as a pass or fail, and what the measuring method must be able to do.
This is where [first article inspection](../../glossary/f.md#first-article-inspection) meets [measurement uncertainty](../../glossary/m.md#measurement-uncertainty) and automated or volumetric inspection such as CT.

## In brief

- A toleranced characteristic is recorded as a measured value to the tolerance's number of decimals; pass or fail only where no measuring method gives a value.
- Identical features in several places may be listed one by one or as a minimum and maximum; nonconforming ones are always listed separately.
- Output of automated inspection may be referenced as pass or fail with the report attached, if each result traces to its characteristic number.
- The measuring method is recorded for each characteristic; gauge studies are expected for close tolerances.
- Capability rules differ: "accuracy ratio and measurement [uncertainty](../../glossary/u.md#uncertainty)", uncertainty at most 10 % of the smallest tolerance, or a gauge study below 10 %.
- Sources disagree on whether product-specific fixtures may serve as the inspection medium.
- X-ray, CT and optical 3D scanning appear as first-article or acceptance evidence in electronics, castings, moulding and additive manufacturing.

## Values or pass and fail

- The aerospace Rev C draft sets the rule for [variables data](../../glossary/v.md#variables-data) and attribute data [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md):
  - results are given in the drawing's primary units;
  - toleranced characteristics are recorded as values to the number of decimals of the tolerance;
  - attribute data only where no variables method exists, or for requirements without a tolerance;
  - where [designed tooling](../../glossary/d.md#designed-tooling) serves as a go/no-go gauge, the tool's value or range is recorded.
- The form instructions allow other units only with customer approval [9102 forms (IAQG 2020)](../../sources/a/as9102-forms_iaqg_2020.md).
- A defence prime asks for values in drawing units from calibrated devices, and attributes only where no variables method is feasible or no numeric limits exist [Textron Systems 2018](../../sources/s/supplier-fai-instruction-qa-sp52_textron_2018.md).
- Further rules from the form guidance, as restated in a paper [Rusu et al. 2019](../../sources/f/fai-in-production-activity_rusu_2019.md):
  - qualified go/no-go tooling is recorded as an attribute;
  - laboratory reports must show specific values;
  - a visual check against standard photographs cites the photograph number;
  - tooling or NC programs used as the inspection medium are identified by tool number.
- One prime rejects reports with "OK" in place of values, or with a visual check used for a dimension [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md).
- An automotive case classifies each [critical characteristic](../../glossary/c.md#critical-characteristic) by control type (variables or attributes), inspection method and instrument [Alvarado Retana et al. 2026](../../sources/a/apqp-dimensional-validation-busbar_alvarado_2026.md).

## Repeated features

- [Multiple characteristics](../../glossary/m.md#multiple-characteristics) are identical features at several places, defined once, for example "4 places" [EN 9102:2024](../../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md).
- They may be listed one by one, or once with the minimum and maximum measured values; any nonconforming one is listed separately with its value [9102 forms (IAQG 2020)](../../sources/a/as9102-forms_iaqg_2020.md) [Rusu et al. 2019](../../sources/f/fai-in-production-activity_rusu_2019.md).
- A prime requires one value per place ("multiple actuals") for features marked "n places" [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md).

## Automated and coordinate measurement

- Results of automated inspection may be referenced as pass or fail and attached, only if [9102 forms (IAQG 2020)](../../sources/a/as9102-forms_iaqg_2020.md) [Rusu et al. 2019](../../sources/f/fai-in-production-activity_rusu_2019.md):
  - characteristic numbers are clearly linked and results traceable to them;
  - results are directly comparable to the [design characteristic](../../glossary/d.md#design-characteristic).
- The form instructions state that [CMM](../../glossary/c.md#coordinate-measuring-machine) data alone is not acceptable for a [position tolerance](../../glossary/p.md#position-tolerance); the actual positional value must be shown [9102 forms (IAQG 2020)](../../sources/a/as9102-forms_iaqg_2020.md).
- One prime requires CMM reports for model-defined parts to show the points inspected, the tolerances and the actual values [Textron Systems 2018](../../sources/s/supplier-fai-instruction-qa-sp52_textron_2018.md).

## The measuring method and its capability

- The method is recorded for each characteristic:
  - an automotive customer's results form notes the measuring tool or method against each measurement [Astemo Americas 2026](../../sources/s/supplier-development-manual-section-02_astemo_2026.md);
  - a defence prime asks for calibrated equipment of sufficient accuracy for each characteristic [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md);
  - a German buyer names measuring equipment or test conditions per dimension [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md);
  - Chinese military records name the inspection equipment and gauges [NUAA 2018](../../sources/f/first-article-qualification-procedure_nuaa_2018.md).
- The same prime advises a gauge study for close tolerances; its reviewer may reject an FAI if not confident that a valid, repeatable measurement can be made [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md).
- The Rev C draft notes that the choice of method should consider metrological principles such as [accuracy ratio](../../glossary/a.md#accuracy-ratio) and measurement uncertainty [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md).
- A German buyer requires capable measuring equipment, with a guide value: measurement or test uncertainty at most 10 % of the smallest tolerance [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md).
  - No source reconciles this rule with the accuracy-ratio wording.
- [Measurement system analysis](../../glossary/m.md#measurement-system-analysis) (MSA) is a production part approval element [Hermans & Liu 2013](../../sources/n/new-product-development-ppap-approach_hermans_2013.md) and part of managing [key characteristics](../../glossary/c.md#characteristic) [EN 9103:2023](../../sources/e/en-9103-key-characteristics-variation_asdstan_2023.md).
- An automotive case reports a gauge study on stamped busbars [Alvarado Retana et al. 2026](../../sources/a/apqp-dimensional-validation-busbar_alvarado_2026.md):
  - %GRR 8.5 % ([repeatability](../../glossary/r.md#repeatability) 5.1 %, [reproducibility](../../glossary/r.md#reproducibility) 3.4 %) and 6 distinct categories;
  - judged against the criteria below 10 % and at least 5 categories.
- An in-house approval study ran MSA on hand gauges with 1/20 mm [resolution](../../glossary/r.md#resolution) and on automated in-line measuring machines, plus annual gauge checks [Cappello 2023](../../sources/i/internal-ppap-e-axle-gears_cappello_2023.md).
- A medical [validation](../../glossary/v.md#validation) measured with a calibrated 150 mm digital caliper of 0.02 mm accuracy and 0.01 mm resolution [Guerra 2020](../../sources/i/injection-moulding-validation-heart-valve-packaging_guerra_2020.md).
- Independence also covers the equipment: verification equipment should differ from production equipment [EN 9102:2024](../../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md).
- European space rules define inspectability, including unambiguous quantified acceptance criteria and tolerancing methods for dimensional inspection [ECSS-Q-ST-20C](../../sources/e/ecss-q-st-20c-rev2-quality-assurance_ecss_2018.md).

## Fixtures and gauges as the inspection medium

- The aerospace standard defines designed tooling as product-specific tooling made to validate characteristics, citing check fixtures and CMM programs [EN 9102:2024](../../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md).
  - Its use is one of the things the FAI evaluation checks; Form 3 has a column for it.
- A defence prime states that special tools made as an inspection medium (jigs, templates, fixtures) shall not be used for FAI [Textron Systems 2018](../../sources/s/supplier-fai-instruction-qa-sp52_textron_2018.md).
  - Part-specific gauges must be qualified and traceable.
- The research records this disagreement and does not resolve it.
- In automotive approval, checking aids come with their calibration and their own dimensional report [Hermans & Liu 2013](../../sources/n/new-product-development-ppap-approach_hermans_2013.md), and must be certified and maintained [Cappello 2023](../../sources/i/internal-ppap-e-axle-gears_cappello_2023.md).
- A [master sample](../../glossary/m.md#master-sample) serves as the reference to validate checking fixtures; one thesis proposes making master samples by [additive manufacturing](../../glossary/a.md#additive-manufacturing) [Fischer 2021](../../sources/m/master-sample-additive-manufacturing-ppap_fischer_2021.md). Only its abstract was read.

## Characteristics that cannot be measured on the finished part

- They are verified during the process or destructively [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md); the order of inspection is planned for them [Rusu et al. 2019](../../sources/f/fai-in-production-activity_rusu_2019.md).
- Space: [mandatory inspection points](../../glossary/m.md#mandatory-inspection-point) are set where a feature becomes inaccessible or the next step is irreversible [ECSS-Q-ST-20C](../../sources/e/ecss-q-st-20c-rev2-quality-assurance_ecss_2018.md).
- Nuclear: source verification with hold points where characteristics cannot be checked on the finished item [NRC IP 43004](../../sources/i/ip-43004-commercial-grade-dedication_nrc_2023.md).
- US transit: [source inspection](../../glossary/s.md#source-inspection) at the highest assembly level where essential characteristics can still be reached [Witkin 1976](../../sources/t/transit-vehicle-qa-program-guidelines_witkin_1976.md).

## Volumetric and scanning methods

- Electronics: the FAI batch is checked by X-ray for hidden solder joints [Liakh et al. 2025](../../sources/i/improving-fai-electronics-production_liakh_2025.md).
- Moulding: optical 3D scans compared with CAD, cavity by cavity, with colour deviation maps [Braga et al. 2017](../../sources/r/risk-reduction-dimension-inspection-injection-molded_braga_2017.md). Only the abstract was read.
- Castings: dimensional evidence as scribed castings, full CMM reports or 3D scans [Charbauski 2020](../../sources/c/casting-sampling-process_charbauski_2020.md).
  - Internal soundness is graded against radiographic reference levels; radiography is preferred because it leaves a permanent record.
- Additive medical devices: acceptance may use [NDE](../../glossary/n.md#non-destructive-testing), including CT and micro-CT, for geometry, morphology and some performance characteristics [FDA AM guidance (2017)](../../sources/a/am-medical-devices-technical-considerations_fda_2017.md).
  - The choice of technique should be discussed and documented.
- Additive defence parts: performance [qualification](../../glossary/q.md#qualification) includes dimensional inspection, NDT, destructive and mechanical tests [Živković et al. 2026](../../sources/a/am-quality-assurance-framework-defence_zivkovic_2026.md).
- NASA's AM standard requires quantitative NDE with full surface and volume coverage for its highest part class [NASA-STD-6030](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md); see [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md).

## Gaps and open questions

- How uncertainty is stated in FAI records.
- Whether reports from automated or volumetric measurement, such as CT, are accepted as FAI evidence.
- Whether product-specific fixtures may be the FAI medium.
- How the 10 % uncertainty rule and the accuracy-ratio wording relate.

## See also

- [First article records and reports](fai-records-and-reports.md) — the forms the values go into.
- [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md) — deciding on hundreds of characteristics at once.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — uncertainty, capability and decision rules in full.
- [Dimensional evaluation (stage N)](../../stages/N-dimensional-evaluation.md) — how CT turns data into dimensional results.

## Sources

- [Alvarado Retana et al. 2026](../../sources/a/apqp-dimensional-validation-busbar_alvarado_2026.md) — Implementación de APQP para el control y validación dimensional de componentes tipo BUSBAR en la industria automotriz
- [Astemo Americas 2026](../../sources/s/supplier-development-manual-section-02_astemo_2026.md) — Quality Assurance Supplier Manual, Section 2 — Supplier Development (Issue 27, 2026-01-11)
- [Braga et al. 2017](../../sources/r/risk-reduction-dimension-inspection-injection-molded_braga_2017.md) — Risk reduction in dimension inspection of the plastic injection-molded parts from mechatronic devices by using optical 3D measuring techniques
- [Cappello 2023](../../sources/i/internal-ppap-e-axle-gears_cappello_2023.md) — Internal PPAP Analysis for E-axle Gears
- [Charbauski 2020](../../sources/c/casting-sampling-process_charbauski_2020.md) — The Sampling Process
- [ECSS-Q-ST-20C](../../sources/e/ecss-q-st-20c-rev2-quality-assurance_ecss_2018.md) — ECSS-Q-ST-20C — Space product assurance — Quality assurance. Noordwijk: ESA Requirements and Standards Division for ECSS. 68 pp.
- [EN 9102:2024](../../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md) — EN 9102:2024 — Aerospace series — First article inspection requirements
- [EN 9103:2023](../../sources/e/en-9103-key-characteristics-variation_asdstan_2023.md) — EN 9103:2023 — Aerospace series — Quality management systems — Variation management of key characteristics
- [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md) — Leitfaden für Erstbemusterungen EHS (supplier guideline, 3 pp., PDF created 2016-01-13)
- [Fischer 2021](../../sources/m/master-sample-additive-manufacturing-ppap_fischer_2021.md) — Projeto para manufatura aditiva (DFAM) aplicado na fabricação de "peça modelo" utilizada na validação de gabaritos de controle e dispositivos de produção
- [Guerra 2020](../../sources/i/injection-moulding-validation-heart-valve-packaging_guerra_2020.md) — Validation of the injection molding process to produce the primary packaging of tissue heart valves
- [Hermans & Liu 2013](../../sources/n/new-product-development-ppap-approach_hermans_2013.md) — Quality Management in the New Product Development: a PPAP Approach
- [IAQG 2020](../../sources/a/as9102-forms_iaqg_2020.md) — 9102 Form 1 (Part Number Accountability), Form 2 (Product Accountability — Materials, Special Processes, and Functional Testing), Form 3 (Characteristic Accountability, …
- [Liakh et al. 2025](../../sources/i/improving-fai-electronics-production_liakh_2025.md) — Analitychni pidkhody do vdoskonalennia First Article Inspection u vyrobnytstvi [Analytical approaches to improving First Article Inspection in production]
- [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md) — MFC Supplier First Article Inspection Guidebook
- [Nanjing University of Aeronautics and… 2018a](../../sources/f/first-article-qualification-procedure_nuaa_2018.md) — Shoujian jianding kongzhi chengxu [First article qualification control procedure]
- [NASA 2021b](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md) — NASA-STD-6030 Additive Manufacturing Requirements for Spaceflight Systems
- [Rusu et al. 2019](../../sources/f/fai-in-production-activity_rusu_2019.md) — FAI First Article Inspection in production activity
- [Society of Japanese Aerospace Companies (SJAC) 2023](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md) — SJAC 9102C Kōkū uchū — shokai seihin kensa yōkyū jikō [Aerospace — First article inspection requirements], public-comment draft V3.1
- [Textron Systems 2018](../../sources/s/supplier-fai-instruction-qa-sp52_textron_2018.md) — Supplier First Article Inspection Instruction, QA-SP52 Rev
- [US Food and Drug Administration 2017](../../sources/a/am-medical-devices-technical-considerations_fda_2017.md) — Technical Considerations for Additive Manufactured Medical Devices — Guidance for Industry and FDA Staff
- [US Nuclear Regulatory Commission 2023](../../sources/i/ip-43004-commercial-grade-dedication_nrc_2023.md) — NRC Inspection Manual, Inspection Procedure 43004 — Inspection of Commercial-Grade Dedication Programs (change notice 2023)
- [Witkin 1976](../../sources/t/transit-vehicle-qa-program-guidelines_witkin_1976.md) — Quality Assurance Program Guidelines for Application to and Use by Manufacturers of Rail/Guideway Vehicles, Buses, Automatic Train Control Systems, and Their Major …
- [Živković et al. 2026](../../sources/a/am-quality-assurance-framework-defence_zivkovic_2026.md) — A quality assurance framework for metal additive manufacturing

## Built from

- [areas/P0-01/digest.md](../../../areas/P0-01/digest.md) — L2 topic 5 and its additions (measurement); L3 open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 3.1 (uncertainty in FAI records); § 3.2 (wording differences); § 3.3 (master samples); § 3.6 (NDE for AM)

<!-- referenced-by:start -->
## Referenced by

- [Batteries, mechanical assemblies and foams](../defects-by-material-and-process/batteries-assemblies-and-foams.md)
- [Characteristic lists and DMIS](../cad-and-pmi-inputs/characteristic-lists-and-dmis.md)
- [Decision rules and the risk of wrong decisions](../uncertainty-and-conformity/decision-rules-and-conformity-risk.md)
- [Digital and model-based first article inspection](model-based-fai.md)
- [Dimensional evaluation (stage N)](../../stages/N-dimensional-evaluation.md)
- [First article and approval report forms](../report-formats/fai-and-approval-report-forms.md)
- [First article inspection](README.md)
- [First article records and reports](fai-records-and-reports.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: V](../../glossary/v.md)
- [Measurement system analysis and capability](../uncertainty-and-conformity/measurement-capability-and-msa.md)
- [Results data model and records](../../threads/results-and-records.md)
- [Steps of a first article inspection](fai-process-steps.md)
- [Uncertainty in reports and result formats](../report-formats/uncertainty-in-report-formats.md)
- [Workpiece-like reference objects and master samples](../reference-objects/workpiece-like-reference-objects.md)
<!-- referenced-by:end -->
