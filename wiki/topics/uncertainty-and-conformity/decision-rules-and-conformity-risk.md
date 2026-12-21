[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › Decision rules and conformity risk

# Decision rules and the risk of wrong decisions

A measured value close to a tolerance limit cannot show for certain whether the part conforms, because the measurement has an [uncertainty](../../glossary/u.md#uncertainty).
A [decision rule](../../glossary/d.md#decision-rule) fixes how the uncertainty is taken into account, and the probability framework behind the rules counts the risks of accepting a nonconforming part or rejecting a conforming one.

## In brief

- JCGM 106 treats what is known about the [measurand](../../glossary/m.md#measurand) as a probability distribution and computes the [conformance probability](../../glossary/c.md#conformance-probability) of an item.
- It defines [acceptance limits](../../glossary/a.md#acceptance-limit), [simple acceptance](../../glossary/s.md#simple-acceptance) and [guard bands](../../glossary/g.md#guard-band), [specific](../../glossary/s.md#specific-risk) and [global risk](../../glossary/g.md#global-risk), and the [measurement capability index](../../glossary/m.md#measurement-capability-index).
- ISO 14253-1 sets the default rule for GPS: separate rules for proving [conformity](../../glossary/c.md#conformity) and nonconformity, with the uncertainty counting against whoever makes the claim.
- Other GPS parts explain that default (ISO/TS 14253-4), give other rules by agreement (ISO/TR 14253-6), and help settle disputes over budgets (ISO 14253-3).
- The US guideline ASME B89.7.3.1 defines the terms and zones that later [accreditation](../../glossary/a.md#accreditation) guidance uses.
- Costs of measuring and of wrong decisions can set the uncertainty and the acceptance limits.
- Risk over many characteristics of one item grows with their number; see [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md).
- How JCGM 106 and ISO 14253-1 relate in one contract is an open question.

## The probabilistic framework (JCGM 106)

- JCGM 106:2012 decides conformity to a tolerance from a measurement with uncertainty [JCGM 106](../../sources/u/uncertainty-conformity-assessment_jcgm_2012.md).
- Knowledge of the measurand is a [probability density function](../../glossary/p.md#probability-density-function), updated by [Bayes' theorem](../../glossary/b.md#bayesian-inference).
- From it the guide computes the conformance probability for one- and two-sided [tolerance intervals](../../glossary/t.md#tolerance-interval).
- It defines:
  - acceptance limits and acceptance intervals, which may differ from the tolerance limits;
  - binary decision rules by simple acceptance and by guard bands, as guarded acceptance or guarded rejection;
  - the measurement capability index C_m, which relates the tolerance to the [measurement uncertainty](../../glossary/m.md#measurement-uncertainty);
  - specific risk (for one measured item) and global [consumer's](../../glossary/c.md#consumers-risk) and [producer's risk](../../glossary/p.md#producers-risk) (over the population), from the joint distribution of production process and measuring system.
- Annexes give formulas for normal distributions and examples: [statistical process control](../../glossary/s.md#statistical-process-control), a random item from a sample, and a positive quantity near a physical limit.
- GUM-5 includes a worked conformity example with a decision rule [GUM-5](../../sources/g/gum-part5-examples_jcgm_2026.md).

## The GPS rules (ISO 14253)

- ISO 14253-1:2017 gives rules for deciding conformity or nonconformity of a workpiece characteristic, or of measuring equipment against its [maximum permissible errors](../../glossary/m.md#maximum-permissible-error), near a limit [ISO 14253-1:2017](../../sources/i/iso-14253-1-decision-rules_iso_2017.md).
  - It applies to specifications in general GPS standards and only to characteristics expressed as quantity values.
  - The public contents show a default rule with separate rules for proving conformity and proving nonconformity.
  - The uncertainty burden lies with the party proving conformity or nonconformity.
  - Adoptions include SS-EN ISO 14253-1:2017 and IS 15371 (Part 1):2023; Chinese and Japanese adoptions are on [National adoptions and guidance on uncertainty and conformity](national-uncertainty-and-conformity-guidance.md).
- ISO/TS 14253-4:2010 sets out the assumptions behind the theoretically ideal default rules, why they must be the defaults, and what to weigh before using others [ISO/TS 14253-4:2010](../../sources/i/iso-ts-14253-4-functional-specification-limits_iso_2010.md).
  - It relates functional limits to specification limits for workpieces and to maximum permissible errors for equipment.
- ISO/TR 14253-6:2012 extends part 1 to cases where its default rule may not be economically optimal [ISO/TR 14253-6:2012](../../sources/i/iso-tr-14253-6-generalised-decision-rules_iso_2012.md).
  - It gives terms and implementation for other rules for one characteristic, relaxed or stringent and guard-banded, which need agreement between the parties.
  - It does not determine the cost of decisions.
- ISO 14253-3:2011 helps customer and supplier agree on a disputed uncertainty statement [ISO 14253-3:2011](../../sources/i/iso-14253-3-agreement-uncertainty-statements_iso_2011.md).
  - The common case is a customer questioning a supplier's budget; the rarer one a supplier questioning the customer's budget after a rejection.
  - It starts from early agreement on the stated expanded uncertainty; the party that prepared a budget must justify its parts.
- All four are paywalled; the record holds their scopes, previews and contents.

## US guidelines (ASME B89.7)

- ASME B89.7.3.1-2001 (reaffirmed 2024) defines terms and what a stated decision rule must address, so that supplier and customer can agree how uncertainty enters [ASME B89.7.3.1-2001](../../sources/a/asme-b89-7-3-1-decision-rules_asme_2001.md).
  - Later literature and ILAC-G8 name its suggested rules: acceptance and rejection zones, guard bands, simple acceptance, and stringent or relaxed acceptance or rejection.
  - It is the source of the "zone" terms used in accreditation guidance.
- B89.7.4.1 is a technical report on risk analysis of conformance tests, with consumer and producer risk from process distributions [ASME B89.7 series](../../sources/a/asme-b89-7-series-other_asme.md).
- The texts are paywalled; the record holds catalogue descriptions.

## Risks, costs and the process prior

- A review in Metrologia sets out how uncertainty enters [conformity assessment](../../glossary/c.md#conformity-assessment) [Pendrill 2014](../../sources/u/uncertainty-decision-making-conformity_pendrill_2014.md).
  - It separates production variation from measurement variation, and treats limits on measurement capability: [maximum permissible uncertainty](../../glossary/m.md#maximum-permissible-uncertainty), minimum capability, and ratios of the gauge-study kind.
  - It computes specific and global risks of wrong decisions, and extends them to comparative, ordinal and categorical outcomes.
  - It adds costs to find an optimised, fit-for-purpose uncertainty: the trade-off between the cost of measuring and the cost of wrong decisions.
  - It uses process data as the Bayesian prior.
- An NPL paper chooses acceptance limits that optimise conformance decisions given uncertainty and costs; only its bibliographic data were seen [Forbes 2006](../../sources/o/optimized-conformance-assessment_forbes_2006.md).
- A Brazilian thesis combines data reconciliation of redundant measurements from several laboratories with Eurachem/CITAC guard bands [Matos 2023](../../sources/d/data-reconciliation-guard-bands-sulfur_matos_2023.md).
  - Reconciliation under process constraints gives a value with smaller uncertainty.
  - From it new acceptance limits are set, to avoid disputes between a producer and a receiving terminal (sulphur in fuels).
  - The author does not state a transfer to dimensional data.
- The French documents that report the probability of a wrong decision instead of using zones are on [National adoptions and guidance on uncertainty and conformity](national-uncertainty-and-conformity-guidance.md).

## Many characteristics on one item

- An IUPAC/CITAC guide shows that even when each property passes with small risk, the [total risk](../../glossary/t.md#total-risk) for the item can be large and grows with the number of properties [Kuselman et al. 2021](../../sources/f/false-decision-risks-multicomponent-iupac-citac_kuselman_2020.md).
  - It names 4(n+1) kinds of risk for n properties, and treats correlated properties with a multivariate prior, likelihood and posterior.
- The Czech accreditation body forbids a results report from stating overall conformity built from a set of partial conformities [ČIA MPA 10-01](../../sources/a/application-iso-17025-mpa-10-01_cia_2023.md).
- The record found no source on this for geometrical characteristics. The full treatment, with the CT side, is on [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md).

## Gaps and open questions

- How JCGM 106 (probabilistic, using a prior) and ISO 14253-1 (default rule with the uncertainty burden on the prover) relate in a given contract; ISO/TR 14253-6, ISO/TS 14253-4 and ILAC-G8 describe alternatives.
- How decisions on hundreds of characteristics of one [first article](../../glossary/f.md#first-article) combine; no GPS source.
- The cost-based papers were not read; ISO 14253-3 and ISO/TS 14253-4 were read only in preview.
- How [specification uncertainty](../../glossary/s.md#specification-uncertainty) from the GPS standards enters a decision rule; see [The measurand and verification of tolerances](../tolerancing-gdt-gps/tolerance-measurand-and-verification.md).

## See also

- [Statements of conformity and guard bands in practice](statements-of-conformity-in-practice.md) — how laboratories apply and report the rules.
- [Measurement system analysis and capability](measurement-capability-and-msa.md) — capability ratios that sit beside decision rules.
- [Measuring and recording results in first article inspection](../first-article-inspection/fai-measurement-and-results.md) — accuracy ratios and uncertainty in first article inspection.
- [Uncertainty in reports and result formats](../report-formats/uncertainty-in-report-formats.md) — how decisions and uncertainties are written in formats.

## Sources

- [ASME B89.7](../../sources/a/asme-b89-7-series-other_asme.md) — ASME B89.7 — series, other documents: B89.7.1 (guidelines for addressing measurement uncertainty in the development and application of ASME B89 standards); B89.7.2 …
- [ASME B89.7.3.1-2001](../../sources/a/asme-b89-7-3-1-decision-rules_asme_2001.md) — ASME B89.7.3.1-2001 — Guidelines for Decision Rules: Considering Measurement Uncertainty in Determining Conformance to Specifications
- [Forbes 2006](../../sources/o/optimized-conformance-assessment_forbes_2006.md) — Measurement uncertainty and optimized conformance assessment
- [ISO 14253-1:2017](../../sources/i/iso-14253-1-decision-rules_iso_2017.md) — ISO 14253-1:2017 — Geometrical product specifications (GPS) — Inspection by measurement of workpieces and measuring equipment — Part 1: Decision rules for verifying …
- [ISO 14253-3:2011](../../sources/i/iso-14253-3-agreement-uncertainty-statements_iso_2011.md) — ISO 14253-3:2011 — GPS — Inspection by measurement of workpieces and measuring equipment — Part 3: Guidelines for achieving agreements on measurement uncertainty …
- [ISO/TR 14253-6:2012](../../sources/i/iso-tr-14253-6-generalised-decision-rules_iso_2012.md) — ISO/TR 14253-6:2012 — GPS — Inspection by measurement of workpieces and measuring equipment — Part 6: Generalized decision rules for the acceptance and rejection of …
- [ISO/TS 14253-4:2010](../../sources/i/iso-ts-14253-4-functional-specification-limits_iso_2010.md) — ISO/TS 14253-4:2010 — GPS — Inspection by measurement of workpieces and measuring equipment — Part 4: Background on functional limits and specification limits in …
- [JCGM 2012a](../../sources/u/uncertainty-conformity-assessment_jcgm_2012.md) — Evaluation of measurement data — The role of measurement uncertainty in conformity assessment
- [JCGM 2026b](../../sources/g/gum-part5-examples_jcgm_2026.md) — Guide to the expression of uncertainty in measurement — Part 5: Examples
- [Kuselman et al. 2021](../../sources/f/false-decision-risks-multicomponent-iupac-citac_kuselman_2020.md) — IUPAC/CITAC Guide: Evaluation of risks of false decisions in conformity assessment of a multicomponent material or object due to measurement uncertainty (IUPAC Technical …
- [Matos 2023](../../sources/d/data-reconciliation-guard-bands-sulfur_matos_2023.md) — Reconciliação de dados e bandas de guarda aplicadas ao estabelecimento de limites de enxofre em combustíveis com foco no atendimento às especificações
- [Pendrill 2014](../../sources/u/uncertainty-decision-making-conformity_pendrill_2014.md) — Using measurement uncertainty in decision-making and conformity assessment
- [Český institut pro akreditaci ČIA 2023](../../sources/a/application-iso-17025-mpa-10-01_cia_2023.md) — MPA 10-01-23 K aplikaci ČSN EN ISO/IEC 17025:2018 (zkušební a kalibrační laboratoře), file 02_03-MPA-10-01-23-20231016, 19 pp

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 "Decision rules and conformity assessment" with the snowball additions and the language-sweep item on data reconciliation; L3 open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06 (decision rules and conformity); § 3.2; § 5.1 track T01 items; disposition of merged proposal P0-19

<!-- referenced-by:start -->
## Referenced by

- [Comparing and combining measurement results](comparing-and-combining-results.md)
- [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md)
- [Defect criticality and fitness for purpose](../defects-by-material-and-process/defect-criticality-and-fitness-for-purpose.md)
- [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: T](../../glossary/t.md)
- [Machine-readable statements of conformity](../digital-quality-infrastructure/machine-readable-conformity-statements.md)
- [Measurement system analysis and capability](measurement-capability-and-msa.md)
- [Measurement uncertainty and conformity](README.md)
- [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md)
- [Reports of laboratories and inspection bodies](../report-formats/laboratory-and-inspection-body-reports.md)
- [Statements of conformity and guard bands in practice](statements-of-conformity-in-practice.md)
- [Statistical and population tolerancing](../tolerancing-gdt-gps/statistical-tolerancing.md)
- [The GUM and measurement models](gum-and-measurement-models.md)
- [The measurand and verification of tolerances](../tolerancing-gdt-gps/tolerance-measurand-and-verification.md)
- [Topics](../README.md)
- [Uncertainty (stage Q)](../../stages/Q-uncertainty.md)
<!-- referenced-by:end -->
