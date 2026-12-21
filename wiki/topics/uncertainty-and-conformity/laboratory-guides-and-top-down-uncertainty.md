[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › Laboratory guides and top-down evaluation

# Laboratory uncertainty guides and top-down evaluation

[Accreditation bodies](../../glossary/a.md#accreditation) and laboratory associations turn the GUM into step-by-step procedures, worked budgets and binding policies for calibration and testing laboratories.
They also accept [top-down routes](../../glossary/t.md#top-down-uncertainty-evaluation), which take the [uncertainty](../../glossary/u.md#uncertainty) from method-validation, precision and interlaboratory data instead of modelling every effect.

## In brief

- EA-4/02 harmonises uncertainty in calibration across European accreditation: a step-by-step procedure, k = 2 at about 95 %, and annexes on capability, correlation and [conformity](../../glossary/c.md#conformity).
- UKAS M3003 is a 106-page practical guide that adds [coverage factors](../../glossary/c.md#coverage-factor) for a dominant contributor, uncertainty over a range of values, and the E_n comparison.
- ILAC-G17 lists the accepted approaches for testing: modelling after the GUM, and top-down routes; it has been renamed under the new global accreditation body.
- German calibration-service guides cover practical budgets, a checklist to validate budgets, and rounding of reported results.
- Top-down evaluation rests on ISO 5725 (precision and trueness experiments), ISO 21748 (using them for uncertainty) and the Eurachem/CITAC guide QUAM.
- The CT routes that use calibrated objects are a form of experimental evaluation; see [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md).

## Guides for calibration

- EA-4/02 (2022) is mandatory for the accreditation bodies of the European co-operation for Accreditation [EA-4/02](../../sources/u/uncertainty-measurement-calibration_ea_2022.md).
  - It is consistent with the GUM and with the ILAC policy on uncertainty in calibration.
  - It covers [Type A](../../glossary/t.md#type-a-evaluation) and [Type B](../../glossary/t.md#type-b-evaluation) inputs, combined and expanded uncertainty with k = 2 at about 95 %, and a step-by-step procedure.
  - Annexes treat [calibration and measurement capability](../../glossary/c.md#calibration-and-measurement-capability), sources of uncertainty, [correlated inputs](../../glossary/c.md#correlation), k from the [effective degrees of freedom](../../glossary/e.md#effective-degrees-of-freedom), and conformity with a specification (added in 2022).
  - Dimensional worked examples include 50 mm [gauge blocks](../../glossary/g.md#gauge-block), a vernier caliper and a 90 mm setting ring gauge.
  - The record read the authorised Czech translation; the English text is the authoritative one.
- UKAS M3003 (edition 6, 2024) is a practical guide for calibration and testing laboratories [UKAS M3003](../../sources/e/expression-uncertainty-confidence-m3003_ukas_2024.md).
  - Appendices give coverage factors when one Type A or one rectangular Type B input dominates, and measurement equations.
  - They list typical error sources by field, including dimensional calibration.
  - Others cover uncertainty over a range of values, conformity with a specification, test results, and comparing independent results by the [E_n ratio](../../glossary/n.md#normalised-error).
- The ILAC policy on uncertainty in calibration sets how capability and certificate uncertainties are stated; see [Traceability and the calibration hierarchy](traceability-and-calibration-hierarchy.md) [ILAC-P14](../../sources/p/policy-uncertainty-calibration_ilac_2020.md).

## German calibration-service guides (DKD)

- The guides of the German Calibration Service are published by PTB under an open licence that allows laboratories to use the content commercially.
- DKD-L 13-1 simplifies GUM budgets for calibration laboratories without leaving the GUM [DKD-L 13-1](../../sources/p/praxisgerechte-messunsicherheit-dkd-l-13-1_dkd_2012.md).
  - Steps: building the model from sub-models, sum and product models, knowledge of the inputs, identifying [influence quantities](../../glossary/i.md#influence-quantity), single- and multi-point calibration budgets, expanded uncertainty.
  - It also covers self-defined specifications and stating one uncertainty for a whole range.
  - It states that the expanded uncertainty is needed for conformity decisions under ISO 14253 and for [test-process suitability](../../glossary/t.md#test-process-suitability) under VDA 5.
  - Annexes give analytical and numerical [sensitivity coefficients](../../glossary/s.md#sensitivity-matrix) and ways to simplify a difficult model.
- DKD-L 13-2 is a checklist for validating an uncertainty evaluation and documenting the [validation](../../glossary/v.md#validation) [DKD-L 13-2](../../sources/v/validation-uncertainty-budgets-dkd-l-13-2_dkd_2020.md).
  - It checks the [measurand](../../glossary/m.md#measurand), process, equipment, model, sensitivity coefficients, correlations, budget, effective [degrees of freedom](../../glossary/d.md#degrees-of-freedom) and presentation, with one checklist per measurand.
  - It treats budgets as quality-management documents that need validation before release, like software.
- DKD-L 13-3 sets rounding rules for certificates [DKD-L 13-3](../../sources/r/rounding-results-uncertainties-dkd-l-13-3_dkd_2021.md).
  - Round the uncertainty to two significant digits, then the value to the digit fixed by the rounded uncertainty, using rule B of ISO 80000-1 Annex B.
- The DKD expert report on quantisation is on [Uncertainty from pixels, voxels and quantisation](discretisation-and-quantisation-uncertainty.md); the DKD guideline for [coordinate measuring machines](../../glossary/c.md#coordinate-measuring-machine) is on [Task-specific uncertainty in coordinate measurement](task-specific-dimensional-uncertainty.md).

## Uncertainty in testing

- ILAC-G17 (2021) is accreditation guidance on evaluating and reporting the uncertainty of test results under ISO/IEC 17025 [ILAC-G17](../../sources/m/measurement-uncertainty-testing_ilac_2021.md).
  - Accepted approaches: modelling after the GUM, and top-down evaluation from validation, precision and interlaboratory data (ISO 21748, ISO 5725, Nordtest, Eurachem/CITAC).
  - It sets reporting expectations and lists sector guidance documents.
  - A Czech change list of 2026 renames it Global ACI-TECH-1-003 (G); the successor's content was not checked.
- The Japanese accreditation board's rule on when a test needs an uncertainty at all is on [Uncertainty beyond measured values: detection, examination and learned stages](detection-examination-and-learned-stages.md).

## Top-down evaluation

- In a top-down evaluation the uncertainty comes from data on how the whole method performs, rather than from a [measurement model](../../glossary/m.md#measurement-model) of each effect.
- The ISO 5725 series defines trueness, precision, [repeatability](../../glossary/r.md#repeatability) and [reproducibility](../../glossary/r.md#reproducibility) conditions, and sets the experiments that estimate them [ISO 5725 series](../../sources/i/iso-5725-accuracy-trueness-precision_iso.md).
  - Part 2 (2025 edition) gives the basic method for repeatability and reproducibility from a balanced interlaboratory experiment, for methods giving one result on a continuous scale.
  - Other parts cover intermediate precision, trueness, alternative methods and use in practice; their current editions were not verified.
  - It yields the repeatability and reproducibility standard deviations s_r and s_R and bias estimates.
- ISO 21748:2017 evaluates uncertainty from such collaborative-study data and compares it with uncertainty from propagation [ISO 21748:2017](../../sources/i/iso-21748-reproducibility-uncertainty_iso_2017.md).
  - It applies to all fields, excludes repeatability data without reproducibility data, and assumes significant systematic effects are corrected.
  - Its recommendations are guidance; other approaches remain acceptable.
- The Eurachem/CITAC guide QUAM (third edition, 2012) adds rules beyond the GUM for using method-validation data [Eurachem/CITAC QUAM](../../sources/q/quantifying-uncertainty-analytical-measurement_ellison_2012.md).
  - Four steps: specify the measurand, identify sources with a cause-and-effect diagram, quantify, combine.
  - Inputs can be in-house precision and recovery, matched certified reference materials, collaborative studies and proficiency tests.
  - It treats bias significance, method-defined measurands and judgement-based estimates, and gives a spreadsheet method and Monte Carlo use.
  - It targets analytical chemistry; the record notes that its top-down concepts are general.
- NIST TN 1900 also allows top-down evaluation, for example from proficiency-test or interlaboratory data [NIST TN 1900](../../sources/s/simple-guide-uncertainty-nist_possolo_2015.md).
- Japanese counterparts of ISO 5725 and ISO 21748 (JIS Z 8402 and JIS Z 8404-1/-2) are named by the Japanese accreditation board as accepted routes [Japanese national standards](../../sources/j/japanese-national-metrology-standards_jsa.md).
- For CT, interlaboratory and comparison data are on [interlaboratory comparison](../../glossary/i.md#interlaboratory-comparison) and [Comparing and combining measurement results](comparing-and-combining-results.md).

## Gaps and open questions

- The English original of EA-4/02 was not reached; a Czech translation was read.
- UKAS LAB 12 (uncertainty in testing) and LAB 48 ([decision rules](../../glossary/d.md#decision-rule)) were not read; Nordtest TR 537 is named but not recorded.
- The content of the renamed ILAC-G17 successor was not checked.
- The current editions of ISO 5725 parts other than Part 2 were not verified; ISO 3534 (statistics vocabulary) was not recorded.

## See also

- [The GUM and measurement models](gum-and-measurement-models.md) — the method these guides apply.
- [Statements of conformity and guard bands in practice](statements-of-conformity-in-practice.md) — the decision-rule annexes of the same guides.
- [National adoptions and guidance on uncertainty and conformity](national-uncertainty-and-conformity-guidance.md) — translations and national guides.
- [Reports of laboratories and inspection bodies](../report-formats/laboratory-and-inspection-body-reports.md) — what an accredited report must contain.

## Sources

- [DKD Fachausschuss Messunsicherheit 2012](../../sources/p/praxisgerechte-messunsicherheit-dkd-l-13-1_dkd_2012.md) — Leitfaden DKD-L 13-1 Praxisgerechte Ermittlung der Messunsicherheit
- [DKD Technical Committee Measurement Uncertainty 2020](../../sources/v/validation-uncertainty-budgets-dkd-l-13-2_dkd_2020.md) — Guide DKD-L 13-2 Validation of measurement uncertainty budgets
- [DKD Technical Committee Measurement Uncertainty 2021](../../sources/r/rounding-results-uncertainties-dkd-l-13-3_dkd_2021.md) — Guide DKD-L 13-3 Rounding of Results and Measurement Uncertainties in Calibration Certificates
- [Ellison & Williams 2012](../../sources/q/quantifying-uncertainty-analytical-measurement_ellison_2012.md) — Eurachem/CITAC Guide CG 4: Quantifying Uncertainty in Analytical Measurement (QUAM)
- [European co-operation for Accreditation 2022](../../sources/u/uncertainty-measurement-calibration_ea_2022.md) — EA-4/02 M:2022 Evaluation of the Uncertainty of Measurement in Calibration
- [ILAC 2020c](../../sources/p/policy-uncertainty-calibration_ilac_2020.md) — ILAC-P14:09/2020 ILAC Policy for Measurement Uncertainty in Calibration
- [ILAC 2021](../../sources/m/measurement-uncertainty-testing_ilac_2021.md) — ILAC-G17:01/2021 ILAC Guidelines for Measurement Uncertainty in Testing
- [ISO 21748:2017](../../sources/i/iso-21748-reproducibility-uncertainty_iso_2017.md) — ISO 21748:2017 — Guidance for the use of repeatability, reproducibility and trueness estimates in measurement uncertainty evaluation
- [ISO 5725](../../sources/i/iso-5725-accuracy-trueness-precision_iso.md) — ISO 5725 — series — Accuracy (trueness and precision) of measurement methods and results: Part 1 general principles and definitions; Part 2 basic method for …
- [Japanese metrology standards (series)](../../sources/j/japanese-national-metrology-standards_jsa.md) — Japanese national standards for metrology terms, uncertainty and GPS decision rules (series entry; status from JSA bibliographic records seen through search res
- [Possolo 2015](../../sources/s/simple-guide-uncertainty-nist_possolo_2015.md) — Simple Guide for Evaluating and Expressing the Uncertainty of NIST Measurement Results
- [UKAS 2024](../../sources/e/expression-uncertainty-confidence-m3003_ukas_2024.md) — M3003 The Expression of Uncertainty and Confidence in Measurement

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 "Uncertainty evaluation frameworks" (laboratory implementation guides, top-down) and the snowball DKD guides; L3 coverage (accreditation and laboratory guidance), gaps
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06 (lab implementation)

<!-- referenced-by:start -->
## Referenced by

- [Comparing and combining measurement results](comparing-and-combining-results.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: T](../../glossary/t.md)
- [Glossary: V](../../glossary/v.md)
- [Measurement uncertainty and conformity](README.md)
- [Metrology vocabulary and basic concepts](metrology-vocabulary.md)
- [National adoptions and guidance on uncertainty and conformity](national-uncertainty-and-conformity-guidance.md)
- [Statements of conformity and guard bands in practice](statements-of-conformity-in-practice.md)
- [The GUM and measurement models](gum-and-measurement-models.md)
<!-- referenced-by:end -->
