[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › Machine-readable conformity statements

# Machine-readable statements of conformity

A [statement of conformity](../../glossary/c.md#conformity-assessment) says whether a measured item meets a specification, and it is only meaningful together with the [decision rule](../../glossary/d.md#decision-rule) that produced it.
This page describes how digital certificates write such statements so that software can read the rule, the limits and the result for each point; the rules themselves are explained on [Decision rules and the risk of wrong decisions](../uncertainty-and-conformity/decision-rules-and-conformity-risk.md).

## In brief

- The certificate [schema](../../glossary/s.md#schema) has a statement element whose [conformity](../../glossary/c.md#conformity) value can be pass, fail or one of four conditional states.
- A German pressure guide gives a detailed form: decision rule in text, a declaration, pass or fail per point, and [tolerance limits](../../glossary/t.md#tolerance-interval) and [acceptance limits](../../glossary/a.md#acceptance-limit) as separate value lists.
- The shared vocabulary has terms for conformity, decision rule, both kinds of limit, [probability of false accept](../../glossary/p.md#probability-of-false-accept), probability of false reject and [test uncertainty ratio](../../glossary/t.md#test-uncertainty-ratio).
- One demonstrator judges live process values with a three-state indicator built from acceptance and hard limits.
- A Czech pilot found that laboratories avoid conformity statements, and that the order format offers no choice of decision rule.
- No source writes a conformity statement for a geometrical tolerance or a CT result in a certificate.

## Conformity in the schema

- Statements in the schema carry a norm or reference, a [traceability](../../glossary/t.md#traceability) flag, validity, the responsible authority and a conformity value [DCC schema (PTB)](../../sources/d/dcc-xsd_ptb_2024.md).
  - The value is one of pass, fail, conditionalPass, conditionalFail, noPass or noFail; see [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md).
- The gauge-block guide writes the accuracy class as a result with a pass or fail [metadata](../../glossary/m.md#metadata) element and the governing standard [DKD-E 4-3](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md).
- The temperature guide puts conformity statements in a metadata element and defers details to a general-conventions report; its temperature example is still planned [DKD-E 5-3](../../sources/d/dcc-temperature-humidity-dkd-e-5-3_bunger_2026.md).
- The resistor guide's reading rule decides which statement applies: one attached to a result overrides a certificate-wide one [DKD-E 1-1](../../sources/d/dcc-standard-resistors-dkd-e-1-1_schuur_2026.md).

## The detailed form in the pressure guide

The pressure and vacuum guide allows a simple or a detailed statement [DKD-E 6-1](../../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md). The detailed form is a metadata element tagged as conformity and decision rule, which holds:

- a text description of the decision rule and a declaration;
- a per-point list of conformity values (pass and so on), one for each calibration point;
- four [D-SI](../../glossary/d.md#d-si) value lists: lower and upper tolerance limits, and lower and upper acceptance limits.

Specification limits and the guard-banded decision limits are thus carried separately, so a reader can see both. A further metadata element marks results as accredited.

## Terms in the shared vocabulary

The basic namespace of the [refType](../../glossary/r.md#reftype) vocabulary holds the conformity and decision terms [DKD refType vocabulary](../../sources/d/dkd-reftype-vocabulary-tematres_dkd_2026.md):

- conformity and decisionRule;
- toleranceLimitLower and toleranceLimitUpper; acceptanceLimitLower and acceptanceLimitUpper;
- probabilityFalseAccept, probabilityFalseReject and testUncertaintyRatio;
- flags such as metrologicallyTraceableToSI, isInCMC, opinionOrInterpretation and simplifiedReport.

A usage rule states where a decision-rule statement may appear in a certificate.

## Reading statements automatically

A demonstrator for process monitoring reads sensor certificates and judges live readings [Brunner et al. 2026](../../sources/a/automated-traceability-process-monitoring-dcc_brunner_2026.md):

- reference and measured values are found by their refTypes, a correction function is fitted and the [uncertainty](../../glossary/u.md#uncertainty) is determined;
- each corrected reading is shown in one of three states: within the acceptance limit, in the uncertainty zone between acceptance and hard limit, or out of limits;
- without a calibration, a larger uncertainty is applied.

The full demonstrator is described on [Using certificates automatically](automated-use-of-certificates.md).

## Practice

- In the Czech pilot, laboratories avoided conformity statements [ÚNMZ pilot (Korčák 2025)](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md).
  - No decision rule was offered when ordering, and the order format of the German tool does not allow choosing one.
  - Simple [MPE](../../glossary/m.md#maximum-permissible-error) and limit functions were kept as constants or relative values; complex ones were shared as separately versioned code.
- A technical note sets out what a report must say with a statement of conformity [Čop 2023](../../sources/s/statements-conformity-laboratories_cop_2023.md):
  - the specification and the decision rule applied, and which results the statement covers;
  - [simple acceptance](../../glossary/s.md#simple-acceptance) gives up to 50 % probability of false accept at the limit, and a [guard band](../../glossary/g.md#guard-band) equal to U gives up to 2.5 %, under a normal distribution.
- The [accreditation](../../glossary/a.md#accreditation) guidance on decision rules is on [Statements of conformity and guard bands in practice](../uncertainty-and-conformity/statements-of-conformity-in-practice.md).

## Gaps and open questions

- The general-conventions report that defines conformity statements for all fields was not found.
- No vocabulary terms or examples exist for conformity to a geometrical tolerance, a form tolerance or a CT [measurand](../../glossary/m.md#measurand).
- How the certificate's conditional states map onto the characteristic statuses of QIF results is open; see [Formats for result records](../../stages/result-record-formats.md).
- A [first article](../../glossary/f.md#first-article) report decides on many characteristics at once; no certificate source treats joint decisions. See [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md).

## See also

- [Decision rules and the risk of wrong decisions](../uncertainty-and-conformity/decision-rules-and-conformity-risk.md) — the framework behind decision rules and guard bands.
- [Statements of conformity and guard bands in practice](../uncertainty-and-conformity/statements-of-conformity-in-practice.md) — accreditation rules for stating conformity.
- [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md) — the guides and vocabulary these terms come from.
- [Results data model (stage S)](../../stages/S-results-data-model.md) — where a CT result's conformity decision is recorded.

## Sources

- [Bartl et al. 2024](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md) — Instructions on how to use the DCC schema to create a digital calibration certificate for gauge blocks
- [Bernien et al. 2026](../../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md) — Anleitung zur Nutzung des DCC Schemas für die Erstellung eines digitalen Kalibrierscheins für Druck- und Vakuummessgeräte
- [Brunner et al. 2026](../../sources/a/automated-traceability-process-monitoring-dcc_brunner_2026.md) — Towards fully automated metrological traceability in process monitoring: a demonstrator approach highlighting the benefits of Digital Calibration Certificates (DCCs)
- [Bünger et al. 2026](../../sources/d/dcc-temperature-humidity-dkd-e-5-3_bunger_2026.md) — Anleitung zur Nutzung des DCC-Schemas für die Erstellung eines digitalen Kalibrierscheins für Temperatur- und Feuchtemessgrößen
- [Deutscher Kalibrierdienst 2023](../../sources/d/dkd-reftype-vocabulary-tematres_dkd_2026.md) — Metrology Database — DKD refType vocabulary (TemaTres 3.6)
- [Korčák 2025](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md) — Závěrečná zpráva k úkolu Programu rozvoje metrologie 2025: VII/9/25 Tvorba číselníků měřidel s jejich specifikacemi MPE a MPL pro DCC a jejich zpracování na straně …
- [Physikalisch-Technische Bundesanstalt 2019](../../sources/d/dcc-xsd_ptb_2024.md) — DCC — Digital Calibration Certificate XML Schema Definition, version 3.3.0 (dcc.xsd), importing the D-SI schema (https://ptb.de/si/v2.2.1/SI_Format.xsd) and W3C XML …
- [Schüür et al. 2026](../../sources/d/dcc-standard-resistors-dkd-e-1-1_schuur_2026.md) — Anleitung zur Nutzung des DCC-Schemas für die Erstellung eines digitalen Kalibrierscheins für Normalwiderstände
- [Čop 2023](../../sources/s/statements-conformity-laboratories_cop_2023.md) — Statements of conformity provided by laboratories

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topic 9 (conformity statements in the pressure report and vocabulary); gap list
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (open question); § 3.2 (decision rules and conformity)

<!-- referenced-by:start -->
## Referenced by

- [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md)
- [Digital quality infrastructure](README.md)
- [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
- [Results data model (stage S)](../../stages/S-results-data-model.md)
- [Results data model and records](../../threads/results-and-records.md)
- [Using certificates automatically](automated-use-of-certificates.md)
<!-- referenced-by:end -->
