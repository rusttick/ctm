[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › Statements of conformity in practice

# Statements of conformity and guard bands in practice

[Accreditation](../../glossary/a.md#accreditation) guidance turns the decision-rule framework into rules that a laboratory agrees with its customer and names in its report, with [guard bands](../../glossary/g.md#guard-band) set from the expanded [uncertainty](../../glossary/u.md#uncertainty) or from a target risk.
[Legal metrology](../../glossary/l.md#legal-metrology) and the GPS equipment standards apply the same ideas to a related question: does a measuring instrument meet its [maximum permissible error](../../glossary/m.md#maximum-permissible-error)?

## In brief

- ILAC-G8 (2019) requires the [decision rule](../../glossary/d.md#decision-rule) to be agreed with the customer, documented with its risk and named in the report; it was reissued unchanged in 2026 as Global ACI-TECH-1-002.
- It describes [simple acceptance](../../glossary/s.md#simple-acceptance), binary statements with a guard band, and [non-binary statements](../../glossary/n.md#non-binary-statement-of-conformity) (pass, conditional pass, conditional fail, fail).
- Simple acceptance carries up to 50 % [probability of false accept](../../glossary/p.md#probability-of-false-accept) at the limit; a guard band equal to U lowers it to about 2.5 % in the normal case.
- The Eurachem/CITAC guide lists what a rule must contain and gives guard bands as multiples of the [standard uncertainty](../../glossary/s.md#standard-uncertainty).
- A EUROLAB report writes the rules as closed-form Gaussian tests from consumer's and supplier's risk.
- OIML G 19 sets a [maximum permissible uncertainty](../../glossary/m.md#maximum-permissible-uncertainty) for testing instruments, usually one third or one fifth of the MPE.
- ISO 14253-5 and ISO/TS 23165 set the [test value uncertainty](../../glossary/t.md#test-value-uncertainty) for verifying instruments; ISO 14978 sets how their characteristics and MPEs are specified.

## ILAC-G8 and its successor

- ILAC-G8:09/2019 guides laboratories in choosing and documenting decision rules for statements of [conformity](../../glossary/c.md#conformity) under ISO/IEC 17025:2017 [ILAC-G8](../../sources/d/decision-rules-statements-conformity_ilac_2019.md).
  - The rule must be agreed with the customer, documented with its level of risk, and named in the report.
  - It uses JCGM 106 for definitions and mathematics and replaces a 2009 guideline on reporting compliance.
- Rules it describes:
  - simple acceptance (guard band w = 0, "shared risk");
  - binary statements with a guard band, often w = U;
  - non-binary statements with pass, conditional pass, conditional fail and fail;
  - guard bands as multiples of U or from a target probability of false accept;
  - the [test uncertainty ratio](../../glossary/t.md#test-uncertainty-ratio) TUR = TL/U;
  - specific against [global risk](../../glossary/g.md#global-risk), and guard bands fixed by a regulator.
- The expanded uncertainty is taken with k = 2, about 95 %.
- In 2026 the role of ILAC passed to the Global Accreditation Cooperation (Global ACI), which reissued the text without substantive change as Global ACI-TECH-1-002 (G) [Global ACI-TECH-1-002](../../sources/d/decision-rules-global-aci-tech-1-002-czech_cia_2026.md).
  - The record read the Czech translation, whose notes correct two cross-references of the original.
- National adaptations and translations are on [National adoptions and guidance on uncertainty and conformity](national-uncertainty-and-conformity-guidance.md).

## What a report states

- A technical note restates the reporting duties: the report names the specification and the decision rule, and the statement says which results it covers and which specifications are met [Čop 2023](../../sources/s/statements-conformity-laboratories_cop_2023.md).
  - Citing ILAC-G8 and a normal distribution, it gives up to 50 % probability of false accept at the limit under simple acceptance, and up to 2.5 % with a guard band w = U.
- These duties come from ISO/IEC 17025:2017 clause 7.8 [ISO/IEC 17025:2017](../../sources/i/iso-iec-17025_iso_2017.md); report content in full is on [Reports of laboratories and inspection bodies](../report-formats/laboratory-and-inspection-body-reports.md).
- A German expert report shows a [machine-readable](../../glossary/m.md#machine-readable) form for a [calibration certificate](../../glossary/c.md#calibration-certificate): tolerance limits and acceptance limits carried separately, a text decision rule, and pass or fail per point [DKD-E 6-1](../../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md). See [Uncertainty in reports and result formats](../report-formats/uncertainty-in-report-formats.md).

## The Eurachem/CITAC compliance guide

- The second edition (2021) explains how to write and apply decision rules for compliance with specification limits [Eurachem/CITAC compliance guide](../../sources/u/uncertainty-compliance-assessment_williams_2021.md).
- A decision rule should state:
  - the acceptable probability of a wrong decision and the maximum uncertainty at the limit;
  - the assumed distribution, rounding, replicates and averaging, and outliers;
  - conditional results and the wording of the report.
- Simple acceptance ("shared risk") gives up to 50 % risk at the limit.
- Guard bands as multiples of u, for a relative u under about 15–20 % (as stated):
  - 1.64u gives about 5 % probability of a wrong decision at the limit;
  - 2u gives about 2.5 %;
  - 2.33u gives about 1 %.
- It also covers non-binary rules, setting a target standard uncertainty, lognormal cases and producer and consumer risk.
- It was written for analytical chemistry; the record notes that the decision-rule concepts are general.

## The EUROLAB technical report

- EUROLAB TR 1/2017 frames a conformity decision as a hypothesis test, with supplier's risk α (type I) and [consumer's risk](../../glossary/c.md#consumers-risk) β (type II), and a cost view [EUROLAB TR 1/2017](../../sources/d/decision-rules-conformity-eurolab-tr1_eurolab_2017.md).
- Its steps: [measurand](../../glossary/m.md#measurand), estimate, u(y) and U, tolerance limits, [acceptance and rejection zones](../../glossary/a.md#acceptance-limit) with guard band, decision rule.
- Closed-form Gaussian rules:
  - one limit, no guard band: accept if the [conformance probability](../../glossary/c.md#conformance-probability) is at least 1 − α;
  - one limit with guard band G = T ∓ u(y)·Φ⁻¹(1 − α), and the common shortcut G = T ∓ U95;
  - two-sided [tolerance intervals](../../glossary/t.md#tolerance-interval) with and without guard bands.
- It recommends guard bands when the uncertainty is fixed, and a per-result probability test when it varies between results.
- Stated limits: Gaussian distribution of the measurand, and [specific risk](../../glossary/s.md#specific-risk) only, without a prior from the process.
- The record notes that some worked examples have numbers that differ between text and formula, for example a lower limit stated as 20 kN but 22 used in the calculation.

## Conformity of measuring instruments

- OIML G 19:2017 guides legal-metrology committees on bringing uncertainty into decisions on instruments in [type evaluation](../../glossary/t.md#type-evaluation) and verification [OIML G 19](../../sources/m/measurement-uncertainty-conformity-legal-metrology_oiml_2017.md).
  - The question is whether an instrument's error of indication lies within its MPE.
  - It covers error against uncertainty, probability of conformity, specific risks, guarded acceptance and shared risk, and decisions that do not use uncertainty explicitly.
  - It defines MPU = f·MPE, with f usually 1/3 or 1/5; 1/f is the test uncertainty ratio.
  - The uncertainty covers the whole test set-up and environment, not only the standard.
  - A worked example: MPE 600 Pa, u 105 Pa at 1 MPa, 5 % consumer's risk (as stated).
  - Annexes cover the [measurement capability index](../../glossary/m.md#measurement-capability-index) and the coexistence of error and uncertainty in calibration and verification.
- ISO 14253-5:2015 sets how to evaluate the uncertainty of test values when indicating instruments are verified against their MPEs, for use with a decision rule [ISO 14253-5:2015](../../sources/i/iso-14253-5-uncertainty-verification-testing_iso_2015.md).
  - The record notes its relevance to CMM and CT performance tests of the ISO 10360 type.
- ISO/TS 23165:2006 sets the test uncertainty of the CMM acceptance and [reverification test](../../glossary/r.md#reverification-test) [ISO/TS 23165:2006](../../sources/i/iso-ts-23165-cmm-test-uncertainty_iso_2006.md).
  - Only contributors of the test itself enter; the CMM errors being tested ([probing error](../../glossary/p.md#probing-error), error of indication) do not.
  - The tester carries the test uncertainty, following the ISO 14253-1 principle.
  - CT verification standards follow it; see [How the CT acceptance test designs differ](../ct-standards-and-verification/ct-acceptance-test-designs-compared.md).
- ISO 14978:2018 sets the concepts for GPS measuring equipment [ISO 14978:2018](../../sources/i/iso-14978-gps-measuring-equipment_iso_2018.md).
  - Metrological characteristics include [resolution](../../glossary/r.md#resolution), digital step, error of indication, and temperature-related and geometric characteristics.
  - MPEs are specified as functions: constant, proportional, or proportional with a maximum.
  - It sets calibration responsibilities of supplier and user, and has an annex on test uncertainty.
- A planned German guideline notes that some GPS equipment standards (for example DIN EN ISO 13385-1:2020) state rules on test-value uncertainty rather than GUM uncertainty, which can change the conformity statement [Czaske 2023](../../sources/p/planned-dkd-guideline-decision-rules_czaske_2023.md).

## Gaps and open questions

- UKAS LAB 48 and a EUROLAB leaflet for laboratories' customers were not read.
- The content of the successor documents of other ILAC policies under Global ACI was not checked.
- How non-binary statements map onto [first article](../../glossary/f.md#first-article) forms, which record only accept or reject, is not addressed; see [First article records and reports](../first-article-inspection/fai-records-and-reports.md).

## See also

- [Decision rules and the risk of wrong decisions](decision-rules-and-conformity-risk.md) — the framework behind these rules.
- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md) — acceptance and reverification of CT systems.
- [Measurement system analysis and capability](measurement-capability-and-msa.md) — ratios of uncertainty to tolerance.
- [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md) — the uncertainty guides with conformity annexes.

## Sources

- [Bernien et al. 2026](../../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md) — Anleitung zur Nutzung des DCC Schemas für die Erstellung eines digitalen Kalibrierscheins für Druck- und Vakuummessgeräte
- [Czaske 2023](../../sources/p/planned-dkd-guideline-decision-rules_czaske_2023.md) — Inhalt des geplanten DKD-Leitfadens Entscheidungsregeln und Konformitätsaussagen
- [Global Accreditation Cooperation Inc 2026](../../sources/d/decision-rules-global-aci-tech-1-002-czech_cia_2026.md) — Global ACI-TECH-1-002 (G) Guidelines on Decision Rules and Statements of Conformity, issued and effective 2026-06-26
- [ILAC 2019a](../../sources/d/decision-rules-statements-conformity_ilac_2019.md) — ILAC-G8:09/2019 Guidelines on Decision Rules and Statements of Conformity
- [ISO 14253-5:2015](../../sources/i/iso-14253-5-uncertainty-verification-testing_iso_2015.md) — ISO 14253-5:2015 — GPS — Inspection by measurement of workpieces and measuring equipment — Part 5: Uncertainty in verification testing of indicating measuring …
- [ISO 14978:2018](../../sources/i/iso-14978-gps-measuring-equipment_iso_2018.md) — ISO 14978:2018 — GPS — General concepts and requirements for GPS measuring equipment
- [ISO/IEC 17025:2017b](../../sources/i/iso-iec-17025_iso_2017.md) — ISO/IEC 17025:2017 — General requirements for the competence of testing and calibration laboratories
- [ISO/TS 23165:2006](../../sources/i/iso-ts-23165-cmm-test-uncertainty_iso_2006.md) — ISO/TS 23165:2006 — GPS — Guidelines for the evaluation of coordinate measuring machine (CMM) test uncertainty
- [OIML 2017](../../sources/m/measurement-uncertainty-conformity-legal-metrology_oiml_2017.md) — OIML G 19:2017 (E) The role of measurement uncertainty in conformity assessment decisions in legal metrology
- [Silva Ribeiro et al. 2017](../../sources/d/decision-rules-conformity-eurolab-tr1_eurolab_2017.md) — Decision rules applied to conformity assessment
- [Williams & Magnusson 2021](../../sources/u/uncertainty-compliance-assessment_williams_2021.md) — Eurachem/CITAC Guide: Use of uncertainty information in compliance assessment
- [Čop 2023](../../sources/s/statements-conformity-laboratories_cop_2023.md) — Statements of conformity provided by laboratories

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 "Decision rules and conformity assessment" (accreditation practice) and the snowball additions (laboratory-association guidance, test uncertainty); language-sweep note on Global ACI
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06 (stated reissue of ILAC-G8); § 3.2 (decision rules and conformity)

<!-- referenced-by:start -->
## Referenced by

- [Acceptance and reverification test documents for CT](../ct-standards-and-verification/ct-acceptance-test-documents.md)
- [Accreditation of CT laboratories](../ct-standards-and-verification/accreditation-of-ct-laboratories.md)
- [Decision rules and the risk of wrong decisions](decision-rules-and-conformity-risk.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: N](../../glossary/n.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: T](../../glossary/t.md)
- [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md)
- [Machine-readable statements of conformity](../digital-quality-infrastructure/machine-readable-conformity-statements.md)
- [Measurement uncertainty and conformity](README.md)
- [National adoptions and guidance on uncertainty and conformity](national-uncertainty-and-conformity-guidance.md)
- [Results from the system software (data level D5)](../../data-levels/D5-system-results.md)
<!-- referenced-by:end -->
