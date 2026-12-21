[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › Measurement system analysis and capability

# Measurement system analysis and capability

Production quality systems judge a measuring system by how much of the tolerance or of the process spread its variation uses up, through gauge studies and capability ratios rather than through full [uncertainty budgets](../../glossary/u.md#uncertainty-budget).
These figures sit beside [measurement uncertainty](../../glossary/m.md#measurement-uncertainty) in [first article](../../glossary/f.md#first-article) and production part approval, and how the two map onto each other for complex geometry is an open question.

## In brief

- The automotive [measurement system analysis](../../glossary/m.md#measurement-system-analysis) (MSA) manual evaluates bias, linearity, stability, repeatability and reproducibility, and the number of distinct categories.
- Widely quoted thresholds (secondary sources): %GRR under 10 % acceptable, 10–30 % conditional, over 30 % unacceptable; at least 5 distinct categories.
- The German VDA 5 bases capability on the expanded [uncertainty](../../glossary/u.md#uncertainty); its third edition adds risk classes.
- ISO 22514-7 defines [measurement process capability](../../glossary/m.md#measurement-process-capability) figures and ratios; its public description says it does not suit complex geometric characteristics such as position.
- The CMM guideline VDI/VDE 2617-8 compares uncertainty with tolerance in a suitability index, and is explicitly not an accept-or-reject rule.
- [Process capability indices](../../glossary/p.md#process-capability-index) (Cp, Cpk, Pp, Ppk) are set in other parts of ISO 22514; measurement uncertainty is a precondition of a capability study.
- Simpler ratios appear too: [test uncertainty ratio](../../glossary/t.md#test-uncertainty-ratio), [measurement capability index](../../glossary/m.md#measurement-capability-index), [accuracy ratio](../../glossary/a.md#accuracy-ratio), and uncertainty at most 10 % of the smallest tolerance.

## Gauge studies (MSA)

- The AIAG MSA reference manual (fourth edition, 2010) is an automotive core-tool manual [AIAG MSA manual](../../sources/m/msa-reference-manual_aiag_2010.md).
  - It evaluates [bias](../../glossary/b.md#bias), linearity, stability, [repeatability](../../glossary/r.md#repeatability) and [reproducibility](../../glossary/r.md#reproducibility).
  - [Gauge R&R](../../glossary/m.md#measurement-system-analysis) is computed by the average-and-range method or by [analysis of variance](../../glossary/a.md#analysis-of-variance).
  - It reports the [number of distinct categories](../../glossary/m.md#measurement-system-analysis) (ndc) and treats attribute (go/no-go) measurement systems.
  - It governs measurement-system acceptance in production part approval under IATF 16949 supply chains.
- The thresholds quoted above come from secondary sources; the manual was not read.
- An automotive case reported %GRR 8.5 % and 6 distinct categories, judged against those criteria [Alvarado Retana et al. 2026](../../sources/a/apqp-dimensional-validation-busbar_alvarado_2026.md). See [Measuring and recording results in first article inspection](../first-article-inspection/fai-measurement-and-results.md).

## Capability based on uncertainty (VDA 5, ISO 22514-7)

- VDA 5 (third edition, 2021, 234 pages) is the German automotive guideline on proof of measurement and inspection process capability [VDA 5](../../sources/v/vda5-measurement-test-processes_vda_2021.md).
  - It is based on the expanded measurement uncertainty after the GUM; the German term is Prüfprozesseignung.
  - The publisher's 2024 overview lists a risk-based approach with risk classes, early planning for special characteristics, and harmonisation with the AIAG MSA.
  - It also lists fine tolerances, small lots, ongoing capability through stability measurements, and attribute inspection.
  - The record knows from earlier editions and ISO 22514-7 that the ratios Q_MS and Q_MP compare the expanded uncertainty of measuring system and measurement process with the tolerance; this is to be checked against the text.
  - A companion VDA 5.1 covers traceable inline measurement.
- ISO 22514-7:2026 validates measuring systems and measurement processes for a specific task [ISO 22514-7:2026](../../sources/i/iso-22514-7-capability-measurement-processes_iso_2026.md).
  - Acceptance criteria are capability figures (C_MS, C_MP) or capability ratios (Q_MS, Q_MP).
  - It uses the GUM with a simplified way of stating and combining uncertainty components.
  - It is meant mainly for simple one-dimensional processes in which implementation uncertainty outweighs method and [specification uncertainty](../../glossary/s.md#specification-uncertainty).
  - The 2021 public description states it is not suited to complex geometric characteristics such as surface texture or position.
- The German practical uncertainty guide states that the expanded uncertainty is needed for test-process suitability under VDA 5 [DKD-L 13-1](../../sources/p/praxisgerechte-messunsicherheit-dkd-l-13-1_dkd_2012.md).

## Test-process suitability for CMMs (VDI/VDE 2617-8)

- VDI/VDE 2617-8 (2018) shows [test-process suitability](../../glossary/t.md#test-process-suitability) of CMM measurements, tactile and optical, by comparing the uncertainty with the feature tolerance [VDI/VDE 2617-8](../../sources/v/vdi-vde-2617-8-test-process-suitability-cmm_vdi_2018.md).
  - Individual uncertainties and their suitability indices are tabulated and combined into one overall index.
  - It draws on the GUM, ISO 14253-1, ISO 14253-2 and ISO 15530-3, and applies to stable processes and parts from controlled production.
  - It is explicitly not a basis for accept or reject decisions, and not for CMM [acceptance tests](../../glossary/a.md#acceptance-test).
  - The preview explains that uncertainty reduces the usable manufacturing tolerance: drawing tolerance minus uncertainty.
  - It names VDA 5 as the related ratio-based approach.
- The CT guideline with the same approach, VDI/VDE 2630-2.1, is on [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md) and [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md).

## Process capability indices (ISO 22514)

- The other parts of ISO 22514 set process capability and performance [ISO 22514 series](../../sources/i/iso-22514-capability-series-other-parts_iso.md):
  - Part 1 (2014): principles; when a capability study is needed; preconditions including [traceability](../../glossary/t.md#traceability) of data and measurement uncertainty;
  - Part 2: time-dependent distribution models (eight of them), estimation formulas and quantile methods;
  - Part 4 (2016): the common indices and how they are estimated and reported.
- These indices are the capability evidence that production part approval and [statistical process control](../../glossary/s.md#statistical-process-control) reports use; see [Production part approval and initial-sample approval](../first-article-inspection/production-part-approval.md).
- Parts 3, 5, 6 and 8 were not checked.

## Ratios between uncertainty and tolerance

- The test uncertainty ratio in [accreditation](../../glossary/a.md#accreditation) guidance is TL/U [ILAC-G8](../../sources/d/decision-rules-statements-conformity_ilac_2019.md).
- In [legal metrology](../../glossary/l.md#legal-metrology) the [maximum permissible uncertainty](../../glossary/m.md#maximum-permissible-uncertainty) is usually one third or one fifth of the MPE [OIML G 19](../../sources/m/measurement-uncertainty-conformity-legal-metrology_oiml_2017.md).
- JCGM 106 defines the measurement capability index C_m [JCGM 106](../../sources/u/uncertainty-conformity-assessment_jcgm_2012.md); a Chinese technical report writes it as T/(4u) and notes that some documents call it TUR [CNAS-TRL-010](../../sources/u/uncertainty-conformity-decision-cnas-trl-010_cnas_2019.md).
- A review lists maximum permissible uncertainty, minimum capability and gauge-study ratios as limits on measurement capability [Pendrill 2014](../../sources/u/uncertainty-decision-making-conformity_pendrill_2014.md).
- First-article rules use other wording:
  - the aerospace draft names accuracy ratio and measurement uncertainty as principles for choosing a method [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md);
  - a German buyer sets a guide value of uncertainty at most 10 % of the smallest tolerance [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md).
- No source reconciles these ratio rules with one another.

## Measurement management systems

- ISO 10012:2026 sets requirements for a [measurement management system](../../glossary/m.md#measurement-management-system) covering measurement processes and metrological confirmation of equipment [ISO 10012:2026](../../sources/i/iso-10012_iso_2026.md).
  - Secondary summaries name annexes on calibration intervals, measurement uncertainty and [decision rules](../../glossary/d.md#decision-rule); the text was not read.

## How capability relates to uncertainty

- The research overview lists the mapping of capability ratios (VDA 5, VDI/VDE 2617-8, ISO 22514-7, MSA) onto expanded uncertainty from a GUM budget as an open question.
- ISO 22514-7 and VDA 5 [express](../../glossary/e.md#express) capability through the expanded uncertainty; the MSA manual uses gauge-study variation. The record holds no source that sets the two side by side for geometric characteristics.

## Gaps and open questions

- How capability ratios map onto GUM budgets for complex geometric characteristics.
- The texts of the MSA manual, VDA 5 and ISO 22514 were not read; thresholds come from secondary sources and previews.
- ISO 22514 parts 3, 5, 6 and 8 were not recorded.
- Which ratio a CT measurement of a first article must meet is not settled by any source.

## See also

- [Decision rules and the risk of wrong decisions](decision-rules-and-conformity-risk.md) — accepting or rejecting a part, as against judging the measuring process.
- [Per-cavity, per-tool and per-site practice](../first-article-inspection/fai-per-cavity-tool-and-site.md) — capability evidence in first article and approval practice.
- [Statistical and population tolerancing](../tolerancing-gdt-gps/statistical-tolerancing.md) — tolerances stated on populations.
- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md) — keeping a CT system fit between checks.

## Sources

- [AIAG 2010](../../sources/m/msa-reference-manual_aiag_2010.md) — Measurement Systems Analysis (MSA) Reference Manual, 4th edition (MSA-4), June 2010 (status: current; errata issued)
- [Alvarado Retana et al. 2026](../../sources/a/apqp-dimensional-validation-busbar_alvarado_2026.md) — Implementación de APQP para el control y validación dimensional de componentes tipo BUSBAR en la industria automotriz
- [CNAS 2019](../../sources/u/uncertainty-conformity-decision-cnas-trl-010_cnas_2019.md) — CNAS-TRL-010:2019 测量不确定度在符合性判定中的应用 (CNAS technical report)
- [DKD Fachausschuss Messunsicherheit 2012](../../sources/p/praxisgerechte-messunsicherheit-dkd-l-13-1_dkd_2012.md) — Leitfaden DKD-L 13-1 Praxisgerechte Ermittlung der Messunsicherheit
- [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md) — Leitfaden für Erstbemusterungen EHS (supplier guideline, 3 pp., PDF created 2016-01-13)
- [ILAC 2019a](../../sources/d/decision-rules-statements-conformity_ilac_2019.md) — ILAC-G8:09/2019 Guidelines on Decision Rules and Statements of Conformity
- [ISO 10012:2026](../../sources/i/iso-10012_iso_2026.md) — ISO 10012:2026 — Quality management — Requirements for measurement management systems
- [ISO 22514](../../sources/i/iso-22514-capability-series-other-parts_iso.md) — ISO 22514 — series Statistical methods in process management — Capability and performance (parts other than Part 7, which has its own entry): Part 1:2014 General …
- [ISO 22514-7:2026](../../sources/i/iso-22514-7-capability-measurement-processes_iso_2026.md) — ISO 22514-7:2026 — Statistical methods in process management — Capability and performance — Part 7: Capability of measurement processes
- [JCGM 2012a](../../sources/u/uncertainty-conformity-assessment_jcgm_2012.md) — Evaluation of measurement data — The role of measurement uncertainty in conformity assessment
- [OIML 2017](../../sources/m/measurement-uncertainty-conformity-legal-metrology_oiml_2017.md) — OIML G 19:2017 (E) The role of measurement uncertainty in conformity assessment decisions in legal metrology
- [Pendrill 2014](../../sources/u/uncertainty-decision-making-conformity_pendrill_2014.md) — Using measurement uncertainty in decision-making and conformity assessment
- [Society of Japanese Aerospace Companies (SJAC) 2023](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md) — SJAC 9102C Kōkū uchū — shokai seihin kensa yōkyū jikō [Aerospace — First article inspection requirements], public-comment draft V3.1
- [VDA QMC 2021](../../sources/v/vda5-measurement-test-processes_vda_2021.md) — VDA Band 5: Mess- und Prüfprozesse — Eignung, Planung und Management (Measurement and inspection processes — capability, planning and management)
- [VDI/VDE 2617 Blatt 8:2018-10](../../sources/v/vdi-vde-2617-8-test-process-suitability-cmm_vdi_2018.md) — VDI/VDE 2617 Blatt 8:2018-10 — Genauigkeit von Koordinatenmessgeräten — Kenngrößen und deren Prüfung — Prüfprozesseignung von Messungen mit Koordinatenmessgeräten / Test …

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 "Measurement system and process capability" and the snowball additions; L3 open questions (capability ratios)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06; § 3.1 (capability metrics beside uncertainty); § 3.2 (wording differences); § 5.1 track T01 items

<!-- referenced-by:start -->
## Referenced by

- [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md)
- [Decision rules and the risk of wrong decisions](decision-rules-and-conformity-risk.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: T](../../glossary/t.md)
- [Measurement uncertainty and conformity](README.md)
- [Production part approval and initial-sample approval](../first-article-inspection/production-part-approval.md)
- [Statements of conformity and guard bands in practice](statements-of-conformity-in-practice.md)
- [Task-specific uncertainty and test-process suitability for CT](../ct-standards-and-verification/ct-task-specific-uncertainty-standards.md)
- [Task-specific uncertainty in coordinate measurement](task-specific-dimensional-uncertainty.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
