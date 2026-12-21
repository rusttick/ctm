[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › Comparing and combining results

# Comparing and combining measurement results

When several laboratories, instruments or scans measure the same quantity, their results have to be checked for agreement and may be combined into one reference value.
Metrology has formal rules for this from international [key comparisons](../../glossary/k.md#key-comparison), with statistics that also handle results that do not agree.

## In brief

- Two results with expanded uncertainties are compared by the [normalised error](../../glossary/n.md#normalised-error) E_n; a magnitude up to 1 counts as agreement.
- Under the [CIPM MRA](../../glossary/c.md#cipm-mra) only key comparisons of the international committees produce a [key comparison reference value](../../glossary/k.md#key-comparison-reference-value) (KCRV).
- Each participant's [degree of equivalence](../../glossary/d.md#degree-of-equivalence) is its deviation from the KCRV with an expanded [uncertainty](../../glossary/u.md#uncertainty) at 95 %.
- Statisticians advising the comparisons ask that the statistical model be chosen after the data are in, and that [dark uncertainty](../../glossary/d.md#dark-uncertainty) be accounted for.
- A NIST [decision tree](../../glossary/d.md#decision-tree) picks among weighted averages, a weighted median and Bayesian hierarchical models.
- Inconsistent data need extra assumptions: largest consistent subset, laboratory-effect models, model averaging or enlarged uncertainties.
- Redundant measurements can also be reconciled under process constraints into one value with smaller uncertainty.
- In CT, combining scans is the subject of [Multi-scan fusion (stage M)](../../stages/M-multi-scan-fusion.md); interlaboratory CT practice is in [CT interlaboratory comparisons](../ct-standards-and-verification/ct-interlaboratory-comparisons.md).

## Comparing two results

- UKAS M3003 compares independent results by the E_n ratio [UKAS M3003](../../sources/e/expression-uncertainty-confidence-m3003_ukas_2024.md).
- A virtual-CMM [validation](../../glossary/v.md#validation) used the same form, |y − y_cal| / √(U_cal² + U²) ≤ 1 [Hu et al. 2012](../../sources/v/virtual-cmm-design-testing_hu_2012.md).
- A VNIIM paper reads equivalence of standards as the VIM's metrological compatibility of results [Chunovkina et al. 2013](../../sources/i/inconsistent-key-comparison-data_chunovkina_2013.md).
  - Two results agree when |x_i − x_j| ≤ 2u(x_i − x_j), and each result agrees with the reference value in the same way, a test akin to E_n.
- A Bayesian treatment of comparing two results was published by Weise and Wöger in 1994; it was not read [Weise & Wöger 1992](../../sources/b/bayesian-theory-measurement-uncertainty_weise_1992.md).
- The revision of the German simulation guideline plans to evaluate results by the E_n factor [VDI/VDE 2617-7](../../sources/v/vdi-vde-2617-7-cmm-uncertainty-simulation_vdi_2008.md).

## Key comparisons under the CIPM MRA

- CIPM MRA-G-11 (version 1.2, 2025) sets the rules for international comparisons [CIPM MRA-G-11](../../sources/m/measurement-comparisons-cipm-mra-g-11_bipm_2025.md).
  - Types: CIPM key and supplementary comparisons, regional key and supplementary comparisons, and pilot studies.
  - It covers organisation, technical protocol, registration in the KCDB, participation, outcomes, reports (Draft A, Draft B, Final Report), disagreements and monitoring.
- Outcomes:
  - only CIPM key comparisons generate a KCRV with its [standard uncertainty](../../glossary/s.md#standard-uncertainty), by a method fixed in the protocol;
  - regional comparisons link to it through participants common to both;
  - a degree of equivalence is the deviation from the KCRV with its expanded uncertainty at 95 % (often k = 2), shown in a graph of equivalence.
- Rules:
  - a result counts only with an uncertainty backed by a complete budget;
  - an anomalous result triggers a check for numerical errors without revealing its size or sign;
  - discrepant results cannot be withdrawn except for reasons not attributable to the participant;
  - results inconsistent with a laboratory's CMCs lead to a review of the CMCs.
- The European guide on comparisons repeats these rules and adds hybrid comparisons; it is held as a note on the same record.
- The length committee's guide for dimensional key-comparison reports gives a test for comparisons with many [measurands](../../glossary/m.md#measurand) per participant [CCL-GD-3](../../sources/c/ccl-key-comparison-guidelines-gd3_bipm_2024.md).
  - Accept if every |E_n,i| ≤ 1; otherwise compare the sum of squared normalised deviations with the 95th percentile of χ² with M [degrees of freedom](../../glossary/d.md#degrees-of-freedom); otherwise investigate.

## Choosing a statistical model

- A note from the task group of statisticians of all regional organisations gives the rationale for version 1.2 [Possolo 2021](../../sources/c/cipm-mra-g-11-explanations_possolo_2021.md).
  - The protocol fixes how the data-reduction method will be chosen; the model itself is chosen once the data are in.
  - Significant dark uncertainty found when testing mutual consistency must be accounted for.
  - Whether a result enters the KCRV is decided on substantive grounds; outlier statistics only draw attention.
  - Leave-one-out degrees of equivalence are suggested as diagnostics: uncorrelated with their KCRV, cross-validated, and allowing a jackknife uncertainty, at the cost of larger U95.
  - When a KCRV is judged inappropriate, results are expressed as pairwise degrees of equivalence.
- A NIST decision tree chooses the model and data reduction for key comparisons and other interlaboratory studies [Possolo et al. 2021](../../sources/d/decision-tree-key-comparisons_possolo_2021.md).
  - Node tests: Cochran's Q for mutual consistency (noted to have low power), a symmetry test, and tests of Gaussian shape (Anderson–Darling, Shapiro–Wilk).
  - Leaves: an adaptive weighted average (the DerSimonian–Laird [random-effects model](../../glossary/r.md#random-effects-model)), a weighted median, and three Bayesian hierarchical random-effects models.
  - Hierarchical models carry dark uncertainty into the KCRV and the degrees of equivalence.
  - R and Stan code is given; R packages named include metafor and rstan.
  - It is a guide, not an autonomous decision device, and not meant to change approved results or CMCs.

## Inconsistent data

- The VNIIM paper classifies methods by whether the data are consistent [Chunovkina et al. 2013](../../sources/i/inconsistent-key-comparison-data_chunovkina_2013.md):
  - consistent data: a weighted-mean KCRV and degrees of equivalence;
  - inconsistent data: a largest consistent subset, random- or fixed-effects laboratory-bias models, Bayesian model averaging with an assumed number of unbiased laboratories, or enlarged uncertainties.
  - It proposes an algorithm that enlarges only the uncertainties of incompatible results until the set is compatible, illustrated on a chemistry comparison.
  - Stated limits: the travelling standard is assumed stable, and enlarging uncertainties is "always a questionable point"; the key-comparison rules do not let participants change their uncertainties.
- An NPL paper of 2002 set out a weighted-mean KCRV with a chi-squared consistency check, and a median with Monte Carlo; it was not read [Cox 2002](../../sources/k/key-comparison-data-evaluation_cox_2002.md).

## Reconciling redundant measurements

- A Brazilian thesis reconciles redundant measurements from several laboratories under process constraints, which gives a value with smaller uncertainty, and then sets guard-banded [acceptance limits](../../glossary/a.md#acceptance-limit) [Matos 2023](../../sources/d/data-reconciliation-guard-bands-sulfur_matos_2023.md). See [Decision rules and the risk of wrong decisions](decision-rules-and-conformity-risk.md).
- A Bayesian regression links measurements from several stages of a manufacturing line to predict the final-inspection result with its uncertainty [Papananias et al. 2019](../../sources/b/bayesian-part-quality-multistage_papananias_2019.md). See [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md).

## Precision experiments and proficiency testing

- Interlaboratory experiments that estimate [repeatability](../../glossary/r.md#repeatability) and [reproducibility](../../glossary/r.md#reproducibility) follow ISO 5725-2 [ISO 5725 series](../../sources/i/iso-5725-accuracy-trueness-precision_iso.md).
- [Accreditation](../../glossary/a.md#accreditation) uses [proficiency testing](../../glossary/p.md#proficiency-testing) and other [interlaboratory comparisons](../../glossary/i.md#interlaboratory-comparison) to monitor the validity of results [ILAC-P9](../../sources/p/policy-proficiency-testing_ilac_2024.md); scoring statistics, E_n among them, are set in ISO 13528 [ISO 13528:2022](../../sources/i/iso-13528-statistics-proficiency-testing_iso_2022.md).
- CT interlaboratory comparisons are described on [a page of their own](../ct-standards-and-verification/ct-interlaboratory-comparisons.md).

## Gaps and open questions

- The paper on the largest consistent subset, the paper on dark uncertainty, and the regional (COOMET) recommendation on comparison data were not readable.
- No source in this area applies these statistics to combining CT scans or CT with other sensors; see [Multi-scan fusion (stage M)](../../stages/M-multi-scan-fusion.md).

## See also

- [Traceability and the calibration hierarchy](traceability-and-calibration-hierarchy.md) — how comparisons support CMCs.
- [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md) — Bayesian methods in general.
- [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md) — uncertainty from interlaboratory data.
- [Uncertainty of a registration](../../stages/registration-uncertainty.md) — uncertainty when scans are aligned before combining.

## Sources

- [CCL WG-MRA 2024](../../sources/c/ccl-key-comparison-guidelines-gd3_bipm_2024.md) — CCL-GD-3 Guide to preparation of key comparison reports in dimensional metrology, v1.7 (July 2024; earlier versions 2012–2020)
- [Chunovkina et al. 2013](../../sources/i/inconsistent-key-comparison-data_chunovkina_2013.md) — Evaluation of inconsistent data of key comparisons of measurement standards
- [CIPM / JCRB 2025](../../sources/m/measurement-comparisons-cipm-mra-g-11_bipm_2025.md) — CIPM MRA-G-11 Measurement comparisons in the CIPM MRA: Guidelines for organizing, participating and reporting
- [Cox 2002](../../sources/k/key-comparison-data-evaluation_cox_2002.md) — The evaluation of key comparison data
- [Hu et al. 2012](../../sources/v/virtual-cmm-design-testing_hu_2012.md) — Design, Implementation, and Testing of Advanced Virtual Coordinate-Measuring Machines
- [ILAC 2024](../../sources/p/policy-proficiency-testing_ilac_2024.md) — ILAC-P9:01/2024 ILAC Policy for Proficiency Testing and/or Interlaboratory Comparisons other than Proficiency Testing
- [ISO 13528:2022](../../sources/i/iso-13528-statistics-proficiency-testing_iso_2022.md) — ISO 13528:2022 — Statistical methods for use in proficiency testing by interlaboratory comparison
- [ISO 5725](../../sources/i/iso-5725-accuracy-trueness-precision_iso.md) — ISO 5725 — series — Accuracy (trueness and precision) of measurement methods and results: Part 1 general principles and definitions; Part 2 basic method for …
- [Matos 2023](../../sources/d/data-reconciliation-guard-bands-sulfur_matos_2023.md) — Reconciliação de dados e bandas de guarda aplicadas ao estabelecimento de limites de enxofre em combustíveis com foco no atendimento às especificações
- [Papananias et al. 2019](../../sources/b/bayesian-part-quality-multistage_papananias_2019.md) — A Bayesian framework to estimate part quality and associated uncertainties in multistage manufacturing
- [Possolo 2021](../../sources/c/cipm-mra-g-11-explanations_possolo_2021.md) — CIPM MRA-G-11 v1.2 — explanations
- [Possolo et al. 2021a](../../sources/d/decision-tree-key-comparisons_possolo_2021.md) — Decision Tree for Key Comparisons
- [UKAS 2024](../../sources/e/expression-uncertainty-confidence-m3003_ukas_2024.md) — M3003 The Expression of Uncertainty and Confidence in Measurement
- [VDI/VDE 2617 Blatt 7:2008-09](../../sources/v/vdi-vde-2617-7-cmm-uncertainty-simulation_vdi_2008.md) — VDI/VDE 2617 Blatt 7:2008-09 — Genauigkeit von Koordinatenmessgeräten — Kenngrößen und deren Prüfung — Ermittlung der Unsicherheit von Messungen auf …
- [Weise & Wöger 1992](../../sources/b/bayesian-theory-measurement-uncertainty_weise_1992.md) — Eine Bayessche Theorie der Messunsicherheit

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 snowball additions (comparison data) and the language-sweep item on data reconciliation; L3 coverage (comparison data), gaps
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06 (comparison data); § 4 track T04 and the stage table (row M)

<!-- referenced-by:start -->
## Referenced by

- [CT interlaboratory comparisons](../ct-standards-and-verification/ct-interlaboratory-comparisons.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: K](../../glossary/k.md)
- [Glossary: R](../../glossary/r.md)
- [Key comparisons of plate and step-gauge artefacts](../reference-objects/artefact-key-comparisons.md)
- [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md)
- [Measurement uncertainty and conformity](README.md)
- [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md)
- [Multi-scan fusion (stage M)](../../stages/M-multi-scan-fusion.md)
- [Proficiency testing and the scoring of comparisons](../ct-standards-and-verification/proficiency-testing-and-scoring.md)
- [Results from the system software (data level D5)](../../data-levels/D5-system-results.md)
- [Traceability and the calibration hierarchy](traceability-and-calibration-hierarchy.md)
- [Uncertainty of a registration](../../stages/registration-uncertainty.md)
<!-- referenced-by:end -->
