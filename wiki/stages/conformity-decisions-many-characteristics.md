[Home](../README.md) › [Stages](README.md) › [Q — Uncertainty](Q-uncertainty.md) › Conformity decisions across many characteristics

# Conformity decisions across many characteristics

A first-article inspection ends in a decision for each characteristic: inside or outside its tolerance, given the [measurement uncertainty](../glossary/m.md#measurement-uncertainty).
With hundreds of characteristics on one part, the chance that at least one decision is wrong grows; this page gathers the decision rules as applied to CT, the joint risk over correlated characteristics, and a CT method that decides without a measured value.

## In brief

- [Decision rules](../glossary/d.md#decision-rule) for one characteristic come from ISO 14253-1 and JCGM 106; a [guard band](../glossary/g.md#guard-band) moves the [acceptance limit](../glossary/a.md#acceptance-limit) inside the tolerance.
- A CT guideline relates the [uncertainty](../glossary/u.md#uncertainty) to the tolerance through a [test-process suitability](../glossary/t.md#test-process-suitability) ratio.
- The [total risk](../glossary/t.md#total-risk) of a wrong decision over several correlated characteristics has a Bayesian treatment, worked out on chemical composition.
- One national [accreditation](../glossary/a.md#accreditation) rule forbids an overall [conformity](../glossary/c.md#conformity-assessment) statement built from partial ones.
- A CT method judges [conformity](../glossary/c.md#conformity) from [grey values](../glossary/g.md#grey-value) without a [measurand](../glossary/m.md#measurand) and estimates [consumer's](../glossary/c.md#consumers-risk) and [producer's risk](../glossary/p.md#producers-risk) by simulation.
- No source treats the combination of hundreds of geometric characteristics.

## One characteristic

- ISO 14253-1 gives rules for deciding conformity near a limit while taking the uncertainty into account, for workpieces and for measuring equipment [ISO 14253-1:2017](../sources/i/iso-14253-1-decision-rules_iso_2017.md).
  - Its default rule has separate rules for proving conformity and proving nonconformity.
  - It applies only to characteristics expressed as quantity values. The record holds its scope and public contents.
- JCGM 106 treats what is known about the measurand as a probability distribution and computes the probability that the item conforms [JCGM 106](../sources/u/uncertainty-conformity-assessment_jcgm_2012.md).
  - It defines acceptance limits, [simple acceptance](../glossary/s.md#simple-acceptance) and guarded acceptance or rejection.
  - It separates [specific risk](../glossary/s.md#specific-risk) for one item from [global risk](../glossary/g.md#global-risk) over a population, and defines a [measurement capability index](../glossary/m.md#measurement-capability-index).
- The accreditation guidance ILAC-G8 asks that the rule be agreed with the customer, documented with its risk and named in the report [ILAC-G8](../sources/d/decision-rules-statements-conformity_ilac_2019.md).
  - Simple acceptance uses no guard band; a guard band is often set equal to the expanded uncertainty.
- The CT guideline VDI/VDE 2630-2.1 compares a suitability ratio with a limit [VDI/VDE 2630-2.1](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md).
  - In its corrected example a diameter had an expanded process uncertainty of about 0.058 mm and a ratio of 0.29, and was judged suitable.
- Capability ratios sit beside uncertainty in production: VDA 5 [VDA 5](../sources/v/vda5-measurement-test-processes_vda_2021.md) and ISO 22514-7 [ISO 22514-7:2026](../sources/i/iso-22514-7-capability-measurement-processes_iso_2026.md).
  - The public description of ISO 22514-7 says it is not suited to complex geometric characteristics such as position.

## Several correlated characteristics

- One study computed the total probability of a wrong accept or reject decision for an item whose measured characteristics are correlated [Kuselman et al. 2018](../sources/t/total-risk-false-decision-alloy-correlation_kuselman_2018.md).
  - The true values get a multivariate normal prior from batch data, including their [correlation](../glossary/c.md#correlation); the measurements get a multivariate normal likelihood.
  - The risk is integrated over the acceptance region, as specific risk (this item) and global risk (the population).
  - On a platinum–rhodium alloy with four components and 100 batches, using all four correlated components instead of two nearly independent ones changed the global risk significantly (as attributed).
  - The R code for the calculation is printed in the paper.
- An IUPAC/CITAC guide sets out the general case [Kuselman et al. 2021](../sources/f/false-decision-risks-multicomponent-iupac-citac_kuselman_2020.md).
  - Even when each property passes with a small risk, the total risk for the item can be large, and it grows with the number of properties.
  - For n properties it names 4(n+1) kinds of risk: consumer's and producer's, specific and global, per property and total.
  - Independent properties combine by the law of total probability; correlated ones need multivariate prior, likelihood and posterior.
  - The prior comes from production history or, failing that, a vague prior; the effect of correlation is not easy to predict.
- The Czech accreditation body does not allow a results report to state overall conformity derived from a set of partial conformities [Český institut pro akreditaci ČIA 2023](../sources/a/application-iso-17025-mpa-10-01_cia_2023.md).
  Its example: 20 conforming partial tests do not show that a toy is safe.

## Deciding without a measured value

- One method compares the grey values directly with a voxelised nominal, built from the maximum and minimum material limits of the tolerance, by [mutual information](../glossary/m.md#mutual-information) [Petrò et al. 2021](../sources/s/segmentation-free-ct-geometric-inspection_petro_2021.md).
  - Its output is a statement of conformance, not a measured value, so GUM uncertainty and the usual decision rules do not apply.
  - Consumer's and producer's risks are estimated instead by simulating size deviations from [kernel density estimates](../glossary/k.md#kernel-density-estimation) of the grey values in inner and outer shells.
  - On its case studies it was more conservative in declaring conformance than segmenting and comparing (as attributed); a detailed comparison is still needed.

## Gaps and open questions

- How the decisions for hundreds of characteristics of one [first article](../glossary/f.md#first-article) combine: no source for geometric characteristics.
- How JCGM 106 and ISO 14253-1 relate in one contract, and how [traceability](../glossary/t.md#traceability) works when an upstream result is only a conformity statement, are open.
- How capability ratios map to GUM budgets for complex geometry is open.
- A 2023 follow-up guide on multicomponent risk, ISO 14253-3 and ISO/TS 14253-4 were not read.

## See also

- [Uncertainty (stage Q)](Q-uncertainty.md) — the parent stage page.
- [Decision rules and the risk of wrong decisions](../topics/uncertainty-and-conformity/decision-rules-and-conformity-risk.md) — decision rules and risks, including many characteristics on one item.
- [Measurement system analysis and capability](../topics/uncertainty-and-conformity/measurement-capability-and-msa.md) — capability, and ratios between uncertainty and tolerance.
- [Machine-readable statements of conformity](../topics/digital-quality-infrastructure/machine-readable-conformity-statements.md) — how a decision is written into a certificate.
- [Characteristic lists and DMIS](../topics/cad-and-pmi-inputs/characteristic-lists-and-dmis.md) — where the list of characteristics comes from.
- [Deviation to CAD and tolerance assessment](deviation-to-cad-and-tolerance-assessment.md) — the grey-value conformity method in the context of tolerance assessment.
- [Results data model (stage S)](S-results-data-model.md) — how a decision and its risk are recorded.

## Sources

- [ILAC 2019a](../sources/d/decision-rules-statements-conformity_ilac_2019.md) — ILAC-G8:09/2019 Guidelines on Decision Rules and Statements of Conformity
- [ISO 14253-1:2017](../sources/i/iso-14253-1-decision-rules_iso_2017.md) — ISO 14253-1:2017 — Geometrical product specifications (GPS) — Inspection by measurement of workpieces and measuring equipment — Part 1: Decision rules for verifying …
- [ISO 22514-7:2026](../sources/i/iso-22514-7-capability-measurement-processes_iso_2026.md) — ISO 22514-7:2026 — Statistical methods in process management — Capability and performance — Part 7: Capability of measurement processes
- [JCGM 2012a](../sources/u/uncertainty-conformity-assessment_jcgm_2012.md) — Evaluation of measurement data — The role of measurement uncertainty in conformity assessment
- [Kuselman et al. 2018](../sources/t/total-risk-false-decision-alloy-correlation_kuselman_2018.md) — Total risk of a false decision on conformity of an alloy due to measurement uncertainty and correlation of test results
- [Kuselman et al. 2021](../sources/f/false-decision-risks-multicomponent-iupac-citac_kuselman_2020.md) — IUPAC/CITAC Guide: Evaluation of risks of false decisions in conformity assessment of a multicomponent material or object due to measurement uncertainty (IUPAC Technical …
- [Petrò et al. 2021](../sources/s/segmentation-free-ct-geometric-inspection_petro_2021.md) — Conformance and nonconformance in segmentation-free X-ray computed tomography geometric inspection
- [VDA QMC 2021](../sources/v/vda5-measurement-test-processes_vda_2021.md) — VDA Band 5: Mess- und Prüfprozesse — Eignung, Planung und Management (Measurement and inspection processes — capability, planning and management)
- [VDI/VDE 2630 Blatt 2.1:2015-06](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md) — VDI/VDE 2630 Blatt 2.1:2015-06 — Bestimmung der Messunsicherheit und der Prüfprozesseignung von Koordinatenmessgeräten mit CT-Sensoren / Determination of the uncertainty …
- [Český institut pro akreditaci ČIA 2023](../sources/a/application-iso-17025-mpa-10-01_cia_2023.md) — MPA 10-01-23 K aplikaci ČSN EN ISO/IEC 17025:2018 (zkušební a kalibrační laboratoře), file 02_03-MPA-10-01-23-20231016, 19 pp

## Built from

- [areas/T01/digest.md](../../areas/T01/digest.md) — topic 4; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 3.3 step 14; § 4.1 row "decision (S)"; § 5.2 item on Q
- [overviews/P0.md](../../overviews/P0.md) — § 3.2; § 5.1 block T01 (P0-06 items)
- [AREAS.md](../../AREAS.md) — scope note for the proposed area on conformity across many characteristics

<!-- referenced-by:start -->
## Referenced by

- [Characteristic lists and DMIS](../topics/cad-and-pmi-inputs/characteristic-lists-and-dmis.md)
- [Decision rules and the risk of wrong decisions](../topics/uncertainty-and-conformity/decision-rules-and-conformity-risk.md)
- [Digital quality infrastructure](../topics/digital-quality-infrastructure/README.md)
- [First article inspection](../topics/first-article-inspection/README.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: K](../glossary/k.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: T](../glossary/t.md)
- [Machine-readable statements of conformity](../topics/digital-quality-infrastructure/machine-readable-conformity-statements.md)
- [Measurement system analysis and capability](../topics/uncertainty-and-conformity/measurement-capability-and-msa.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Measuring and recording results in first article inspection](../topics/first-article-inspection/fai-measurement-and-results.md)
- [National standards families that parallel ISO](../threads/national-standards-families.md)
- [Processing stages](README.md)
- [Report and output formats](../topics/report-formats/README.md)
- [Results data model (stage S)](S-results-data-model.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
