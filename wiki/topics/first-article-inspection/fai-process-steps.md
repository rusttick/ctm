[Home](../../README.md) › [Topics](../README.md) › [First article inspection](README.md) › Steps of a first article inspection

# Steps of a first article inspection

A [first article inspection](../../glossary/f.md#first-article-inspection) runs from a plan, through making the [first article](../../glossary/f.md#first-article) under series conditions and evaluating it, to closing any nonconformances and an approval decision.
The sequence is much the same across sectors; who reviews, who witnesses and what gate follows differ.

## In brief

- Planning names the responsible functions, the evidence for each characteristic, the measuring equipment and the customer's review points.
- Several sectors hold a readiness review before the first production article is made.
- The first article comes from the [first production run](../../glossary/f.md#first-production-run) under series conditions, not from a prototype or [qualification](../../glossary/q.md#qualification) unit.
- Evaluation checks documents, certificates, sources, tooling, coverage of every characteristic, and part marking.
- [Nonconformances](../../glossary/n.md#nonconformance) are recorded and corrected, then followed by a partial or full re-inspection; the FAI stays open until they are closed.
- The customer may re-measure or try to reproduce the measurements before approving.
- Outcomes are approval, conditional or interim approval, or rejection.

## Planning

- The aerospace Rev C draft requires a documented planning process that names responsible functions and runs before first production [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md). It asks the planner to consider:
  - versions of embedded or deliverable software;
  - the order of inspection for characteristics that cannot be measured on the final product;
  - characteristics of the [digital product definition](../../glossary/d.md#digital-product-definition) that the 2D drawing does not show, including tolerances on nominal dimensions;
  - the objective evidence for each characteristic (ballooned documents, certificates, reports, plans);
  - approved [special processes](../../glossary/s.md#special-process), laboratories and sources;
  - [key characteristics](../../glossary/c.md#characteristic) and critical items;
  - measuring equipment of suitable [resolution](../../glossary/r.md#resolution) and accuracy, with part-specific gauges and tooling identified and traceable;
  - the customer's FAI review points and the events that call for a new FAI.
- A paper on the Rev B forms gives the same planning points [Rusu et al. 2019](../../sources/f/fai-in-production-activity_rusu_2019.md).
- A defence prime's pre-planning checklist adds [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md):
  - a repeatable process and tooling, and engineering released at the purchase-order revision;
  - an FAI part from the first production run, not a qualification unit;
  - certificates for every parts-list item, 100 % of drawing characteristics, notes and embedded specifications;
  - approved special processors, flow-down to sub-tiers, and change control of the baseline process.
- The aerospace standard for variation management of key characteristics has seven stages, including trial parts and [measurement system analysis](../../glossary/m.md#measurement-system-analysis); only its contents and scope were read [EN 9103:2023](../../sources/e/en-9103-key-characteristics-variation_asdstan_2023.md).
- An automotive case structures dimensional [validation](../../glossary/v.md#validation) in eight steps, from picking critical dimensions on the drawing to gauges, fixtures, an inspection standard and a gauge study [Alvarado Retana et al. 2026](../../sources/a/apqp-dimensional-validation-busbar_alvarado_2026.md).
- A space thesis selects the part numbers that need an expanded approval package, including FAI, by a quality readiness level per part number [Rosa 2025](../../sources/q/qradle-quality-readiness-ppap-e_rosa_2025.md).
- Chinese military practice draws up an FAI list covering at least critical parts, important parts and parts made with key processes [NUAA 2018](../../sources/f/first-article-qualification-procedure_nuaa_2018.md).
  - Process plans, tracking cards and the part itself carry a "first piece" stamp.

## Readiness reviews

- European space rules require a [manufacturing readiness review](../../glossary/p.md#production-readiness-review) before the qualification model and before the first flight-standard product of each batch [ECSS-Q-ST-20C](../../sources/e/ecss-q-st-20c-rev2-quality-assurance_ecss_2018.md).
  - It reviews differences from the qualification model, documentation, process verification, risks, calibrated measuring equipment, cleanliness, temperature and humidity.
- NASA's production readiness review criteria include critical process controls, [government mandatory inspection points](../../glossary/m.md#mandatory-inspection-point) with schedules, and an agreed [acceptance data package](../../glossary/e.md#end-item-data-package) [NPR 8735.2C](../../sources/h/hardware-qa-program-requirements-npr-8735-2c_nasa_2021.md).
  - Success means sufficient controls against latent [defects](../../glossary/d.md#defect), data systems that capture the conditions of the run, and [traceability](../../glossary/t.md#traceability) to material lots and process conditions.
- NASA's additive-manufacturing standard has a readiness review before the first deliverable part [NASA-STD-6030](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md).
- A thesis compares US defence readiness reviews and readiness levels with automotive approval [Ireland 2017](../../sources/a/alternative-ppap-weapon-systems-readiness_ireland_2017.md).
  - It states that the defence customer accepts supply-chain parts mainly through functional qualification, adding FAI case by case through contract terms.
- Russian civil aviation runs four stages: agree the FAI plan, review supplier readiness, make a pilot [lot](../../glossary/l.md#lot), carry out the inspection [Blagikh 2017](../../sources/f/fai-procedure-civil-aviation_blagikh_2017.md).
- A Japanese supplier model holds quality-assurance meetings 0 to 3, from concept to release from [early-stage control](../../glossary/e.md#early-stage-control) [Takanashi 2016](../../sources/i/initial-flow-control-overseas-subsidiary_takanashi_2016.md).

## Making the first article

- The first article comes from the first production run, made under series conditions [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md).
- One automotive customer asks for a [significant production run](../../glossary/s.md#significant-production-run) of one hour to one shift, at least 300 parts unless agreed, with production tooling, gauges, settings and operators [Astemo Americas 2026](../../sources/s/supplier-development-manual-section-02_astemo_2026.md).
- Castings: a sample run under normal daily conditions, not hand-picked samples [Charbauski 2020](../../sources/c/casting-sampling-process_charbauski_2020.md).
- A German buyer asks for parts drawn at random from a representative production quantity, shipped in series packaging [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md).
- Electronics: an "FAI batch" on a set-up assembly line is checked by solder-paste inspection, automated optical inspection and X-ray [Liakh et al. 2025](../../sources/i/improving-fai-electronics-production_liakh_2025.md).
- Witnessing:
  - US procurement: the contractor notifies the government in advance so that tests can be witnessed [FAR Subpart 9.3](../../sources/f/far-subpart-9-3-first-article_gsa_2026.md);
  - defence spare parts: 14 days' notice before shipment [DLAD Subpart 9.3](../../sources/d/dlad-subpart-9-3-first-article_dla_2024.md);
  - space: inspection points agreed with the customer, and points the acquirer must complete before production continues [ECSS-Q-ST-20C](../../sources/e/ecss-q-st-20c-rev2-quality-assurance_ecss_2018.md) [NPR 8735.2C](../../sources/h/hardware-qa-program-requirements-npr-8735-2c_nasa_2021.md);
  - Chinese military: an FAI team, with a customer representative where contracted, supervises manufacture [NUAA 2018](../../sources/f/first-article-qualification-procedure_nuaa_2018.md);
  - US transit: purchaser representatives perform or witness supplier FAI [Witkin 1976](../../sources/t/transit-vehicle-qa-program-guidelines_witkin_1976.md).

## Evaluation

- The Rev C draft lists what the evaluation checks [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md):
  - routing and plans, documents, material and special-process certificates, approved sources, dispositions of nonconformances, and use of [designed tooling](../../glossary/d.md#designed-tooling);
  - that every characteristic, including those from the digital definition, is identified and its result traceable to its balloon number;
  - that results come from measurement, inspection, test or verification, and that part marking is correct.
- Chinese military practice ends with a qualification meeting [NUAA 2018](../../sources/f/first-article-qualification-procedure_nuaa_2018.md).
  - It judges documents, design conformance, materials, equipment, tooling and gauges, environment, the truthfulness of records, and staff qualification.
- A defence prime reviews build documentation against the drawing [Textron Systems 2018](../../sources/s/supplier-fai-instruction-qa-sp52_textron_2018.md).
- How results must be recorded is on [Measuring and recording results in first article inspection](fai-measurement-and-results.md).

## Nonconformances

- A nonconformance is recorded on the characteristic form with its reference and flagged on the part form [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md).
  - After corrective action a partial or full FAI follows on the corrected and affected characteristics.
- A prime marks the FAI "not complete" until the corrective action is closed [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md).
- Another prime requires rework or repair of the whole lot when the FAI finds a nonconformance [Textron Systems 2018](../../sources/s/supplier-fai-instruction-qa-sp52_textron_2018.md).
- Electronics: FAI FAIL sends the job back to the stage concerned and the FAI is repeated [Liakh et al. 2025](../../sources/i/improving-fai-electronics-production_liakh_2025.md).
- A Chinese supplier study proposes a closed loop: application, inspection, review, judgement, rectification, re-inspection, archiving [Chen & Zhang 2026](../../sources/s/supplier-quality-fai-management_chen_2026.md).
- At two US suppliers, FAI findings led to changed manufacturing procedures and re-runs [Sandia 2018](../../sources/m/model-authorized-product-realization_snl_2018.md).

## Customer verification and approval

- One automotive customer's own layout department re-measures submitted parts, with a two-week lead time, before approval [Astemo Americas 2026](../../sources/s/supplier-development-manual-section-02_astemo_2026.md).
- In [source inspection](../../glossary/s.md#source-inspection), the customer's inspector picks some FAI measurements, reviews how they were made, tries to reproduce them and sometimes measures another way [Sandia 2018](../../sources/m/model-authorized-product-realization_snl_2018.md).
- A defence prime requires its approval of the FAI report before shipment [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md).
- US procurement decides by approval, conditional approval with required actions, or disapproval with reasons [FAR Subpart 9.3](../../sources/f/far-subpart-9-3-first-article_gsa_2026.md).
  - Production before approval is at the contractor's risk.
- Russian civil aviation ends with an FAI act approved by the customer and a statement of readiness for series production [Blagikh 2017](../../sources/f/fai-procedure-civil-aviation_blagikh_2017.md).
- Automotive approval states are full, interim with a corrective-action plan, and rejected [Ibragimov et al. 2025](../../sources/p/ppap-russian-practice_ibragimov_2025.md); one buyer colours them green and yellow [Bartík 2021](../../sources/p/ppap-process-improvement-automotive_bartik_2021.md).
- A German buyer releases, releases with conditions, or rejects; release does not relieve the supplier of responsibility [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md).
- A Japanese rail plant evaluates first-delivered parts with all relevant departments present and makes a final pass or fail decision [Hasunuma 2004](../../sources/r/rolling-stock-manufacturing-reliability_hasunuma_2004.md).
- Commission rulings on first production units are on [National first article regimes](fai-national-regimes.md).

## Gaps and open questions

- How national gates for the first production lot relate to per-part FAI records is not stated by the sources read.
- Whether reports from automated or volumetric measurement are accepted as FAI evidence is open.

## See also

- [First article records and reports](fai-records-and-reports.md) — what the evaluation produces.
- [When first article inspection is required](fai-triggers-and-repeats.md) — when a step is repeated.
- [Authority conformity inspection and government first article testing](authority-and-government-first-article.md) — government witnessing and approval.
- [First article equivalents across sectors](fai-sector-equivalents.md) — readiness reviews and inspection points in space and nuclear.

## Sources

- [Alvarado Retana et al. 2026](../../sources/a/apqp-dimensional-validation-busbar_alvarado_2026.md) — Implementación de APQP para el control y validación dimensional de componentes tipo BUSBAR en la industria automotriz
- [Astemo Americas 2026](../../sources/s/supplier-development-manual-section-02_astemo_2026.md) — Quality Assurance Supplier Manual, Section 2 — Supplier Development (Issue 27, 2026-01-11)
- [Bartík 2021](../../sources/p/ppap-process-improvement-automotive_bartik_2021.md) — Zefektivnění procesu PPAP v automotive společnosti
- [Blagikh 2017](../../sources/f/fai-procedure-civil-aviation_blagikh_2017.md) — Порядок проведения контроля первого изделия
- [Charbauski 2020](../../sources/c/casting-sampling-process_charbauski_2020.md) — The Sampling Process
- [Chen & Zhang 2026](../../sources/s/supplier-quality-fai-management_chen_2026.md) — Jiyu FAI guanli de gongyingshang zhiliang youhua celüe yanjiu [Research on Supplier Quality Optimization Strategy Based on FAI Management]
- [Defense Logistics Agency 2024](../../sources/d/dlad-subpart-9-3-first-article_dla_2024.md) — Defense Logistics Acquisition Directive (DLAD), Subpart 9.3 — First Article Testing and Approval (change 2024-0906, effective 2024-09-06), incl
- [ECSS-Q-ST-20C](../../sources/e/ecss-q-st-20c-rev2-quality-assurance_ecss_2018.md) — ECSS-Q-ST-20C — Space product assurance — Quality assurance. Noordwijk: ESA Requirements and Standards Division for ECSS. 68 pp.
- [EN 9103:2023](../../sources/e/en-9103-key-characteristics-variation_asdstan_2023.md) — EN 9103:2023 — Aerospace series — Quality management systems — Variation management of key characteristics
- [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md) — Leitfaden für Erstbemusterungen EHS (supplier guideline, 3 pp., PDF created 2016-01-13)
- [FAR Subpart 9.3](../../sources/f/far-subpart-9-3-first-article_gsa_2026.md) — US Federal Acquisition Regulation (48 CFR) Subpart 9.3 First Article Testing and Approval (9.301–9.308), with clauses 52.209-3 First Article Approval — Contract
- [Hasunuma 2004](../../sources/r/rolling-stock-manufacturing-reliability_hasunuma_2004.md) — JR東日本新津車両製作所の車両製造と信頼性の取組み (特集 製造現場における信頼性)
- [Ibragimov et al. 2025](../../sources/p/ppap-russian-practice_ibragimov_2025.md) — Процедура одобрения производственных деталей (PPAP) в автомобильной промышленности
- [Ireland 2017](../../sources/a/alternative-ppap-weapon-systems-readiness_ireland_2017.md) — Selection of an Alternative Production Part Approval Process to Improve Weapon Systems Production Readiness
- [Liakh et al. 2025](../../sources/i/improving-fai-electronics-production_liakh_2025.md) — Analitychni pidkhody do vdoskonalennia First Article Inspection u vyrobnytstvi [Analytical approaches to improving First Article Inspection in production]
- [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md) — MFC Supplier First Article Inspection Guidebook
- [Nanjing University of Aeronautics and… 2018a](../../sources/f/first-article-qualification-procedure_nuaa_2018.md) — Shoujian jianding kongzhi chengxu [First article qualification control procedure]
- [NASA 2021a](../../sources/h/hardware-qa-program-requirements-npr-8735-2c_nasa_2021.md) — NPR 8735.2C — Hardware Quality Assurance Program Requirements for Programs and Projects
- [NASA 2021b](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md) — NASA-STD-6030 Additive Manufacturing Requirements for Spaceflight Systems
- [Rosa 2025](../../sources/q/qradle-quality-readiness-ppap-e_rosa_2025.md) — QRADLE: Quality Readiness and Advanced Level — a method for quality resources prioritization and allocation using QRL and PPAP-E as part of high-reliability product …
- [Rusu et al. 2019](../../sources/f/fai-in-production-activity_rusu_2019.md) — FAI First Article Inspection in production activity
- [Sandia National Laboratories & Kansas City… 2018](../../sources/m/model-authorized-product-realization_snl_2018.md) — Model Authorized Product Realization (MAP-R) Analysis
- [Society of Japanese Aerospace Companies (SJAC) 2023](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md) — SJAC 9102C Kōkū uchū — shokai seihin kensa yōkyū jikō [Aerospace — First article inspection requirements], public-comment draft V3.1
- [Takanashi 2016](../../sources/i/initial-flow-control-overseas-subsidiary_takanashi_2016.md) — 海外グループ企業における初期流動管理の導入事例 ―海外での日本的生産マネジメントの展開―. 赤門マネジメント・レビュー 15(6):309–330
- [Textron Systems 2018](../../sources/s/supplier-fai-instruction-qa-sp52_textron_2018.md) — Supplier First Article Inspection Instruction, QA-SP52 Rev
- [Witkin 1976](../../sources/t/transit-vehicle-qa-program-guidelines_witkin_1976.md) — Quality Assurance Program Guidelines for Application to and Use by Manufacturers of Rail/Guideway Vehicles, Buses, Automatic Train Control Systems, and Their Major …

## Built from

- [areas/P0-01/digest.md](../../../areas/P0-01/digest.md) — L2 topic 3 and its additions (process steps and gates)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-01 ("Process steps and gates")

<!-- referenced-by:start -->
## Referenced by

- [First article inspection](README.md)
- [Glossary: N](../../glossary/n.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: T](../../glossary/t.md)
- [National first article regimes](fai-national-regimes.md)
- [What first article inspection is](fai-definition-and-scope.md)
<!-- referenced-by:end -->
