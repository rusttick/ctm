[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › Traceability and the calibration hierarchy

# Traceability and the calibration hierarchy

A measurement result is traceable when it can be related to a reference, for length the SI metre, through an unbroken chain of calibrations, each with a stated [uncertainty](../../glossary/u.md#uncertainty).
For dimensional measurement the chain runs from the definition of the metre through [national metrology institutes](../../glossary/n.md#national-metrology-institute) and accredited laboratories to the instrument, and international arrangements make each link recognised across borders.

## In brief

- [Traceability](../../glossary/m.md#metrological-traceability) is a property of a result, not of the organisation that produced it.
- [Accreditation](../../glossary/a.md#accreditation) accepts calibration by a national metrology institute under the [CIPM MRA](../../glossary/c.md#cipm-mra), or by an accredited laboratory under the ILAC arrangement; other routes only when these are not possible.
- A [calibration and measurement capability](../../glossary/c.md#calibration-and-measurement-capability) (CMC) is the smallest uncertainty a laboratory offers under normal conditions; a certificate may not state less.
- The top of the length chain is the mise en pratique of the metre: realisation by light travel time, interferometry and, at the nanoscale, the silicon lattice.
- US dimensional practice has its own [traceability](../../glossary/t.md#traceability) document, ASME B89.7.5.
- For CMMs, [acceptance tests](../../glossary/a.md#acceptance-test) and internal calibration are part of the chain; calibration intervals and drift charts keep it in force.
- When an upstream result is only a [conformity](../../glossary/c.md#conformity) statement, a worked example shows how to carry traceability forward.

## What traceability means

- The VIM defines metrological traceability (entry 2.41) and the [traceability chain](../../glossary/c.md#calibration-hierarchy) [VIM (JCGM 200)](../../sources/v/vim3-vocabulary-metrology_jcgm_2012.md).
- The ILAC policy stresses that it is a property of a result: an unbroken chain of calibrations, each with stated uncertainty, not a property of the organisation [ILAC-P10](../../sources/p/policy-metrological-traceability_ilac_2020.md).
- Each link adds its uncertainty, so the uncertainty of the [calibration](../../glossary/c.md#calibration) at every step enters the final budget.

## Routes accepted in accreditation

- ILAC-P10 (2020) lists the accepted routes [ILAC-P10](../../sources/p/policy-metrological-traceability_ilac_2020.md):
  - calibration by a national metrology institute whose service is covered by the CIPM MRA and listed with its CMCs in the BIPM key comparison database (KCDB);
  - calibration by a laboratory accredited under the ILAC Arrangement;
  - other institutes or laboratories only when those are not possible, with the accreditation body checking the evidence.
- It also gives routes for certified reference materials and for cases where traceability to the SI is not technically possible (certified values, reference procedures, consensus standards).
- How a national metrology institute supports its CMCs through [key comparisons](../../glossary/k.md#key-comparison) is on [Comparing and combining measurement results](comparing-and-combining-results.md).

## Calibration and measurement capability

- ILAC-P14 (2020) sets how CMCs appear on accreditation scopes and how uncertainty appears on [calibration certificates](../../glossary/c.md#calibration-certificate) [ILAC-P14](../../sources/p/policy-uncertainty-calibration_ilac_2020.md).
  - The CMC is the smallest uncertainty available to customers under normal conditions, as an expanded uncertainty at about 95 %.
  - It must include the contribution of a "best existing device", so that it can be realised.
  - A certificate uncertainty follows the GUM, may not be smaller than the CMC, and includes the contribution of the actual item.
- EA-4/02 has an annex on CMC [EA-4/02](../../sources/u/uncertainty-measurement-calibration_ea_2022.md), and UKAS M3003 an appendix [UKAS M3003](../../sources/e/expression-uncertainty-confidence-m3003_ukas_2024.md).
- The French dimensional guide asks for a best uncertainty for an object of optimal metrological quality, and forbids a certificate uncertainty below the scope value [COFRAC LAB GTA 18](../../sources/d/dimensional-metrology-accreditation-lab-gta-18_cofrac.md).

## The top of the length chain

- The mise en pratique of the metre (version 1.2, 2026) is an appendix to the SI Brochure [mise en pratique of the metre](../../sources/m/mise-en-pratique-metre_bipm_2026.md).
  - It states the 2018 definition of the metre, which fixes the speed of light.
  - Primary realisation measures the travel time of light, directly (time of flight) or indirectly (optical interferometry).
  - The refractive index of air enters, with phase and group index, Edlén-type corrections and sensitivities at 20 °C.
  - Secondary methods for nanometrology use the silicon lattice parameter (x-ray interferometry, electron microscopy) and monoatomic silicon steps.
  - An annex lists typical uncertainty contributions in practical length realisation.
- See [mise en pratique](../../glossary/m.md#mise-en-pratique).

## Dimensional traceability in practice

- ASME B89.7.5-2006 sets requirements for claiming SI traceability of dimensional results; its scope matches ANSI/NCSL N509-2002 [ASME B89.7 series](../../sources/a/asme-b89-7-series-other_asme.md). The text was not read.
- The German CMM guideline sets the chain for [coordinate measuring systems](../../glossary/c.md#coordinate-measuring-system), CT included [DKD-R 4-5](../../sources/c/cmm-application-guideline-dkd-r-4-5_dkd_2023.md):
  - an acceptance test under current standards;
  - internal calibration, which ILAC-P10 allows;
  - calibration by a non-accredited provider only when no institute or accredited laboratory offers it;
  - intermediate checks with intervals set by risk.
- The French dimensional guide covers the practical side [COFRAC LAB GTA 18](../../sources/d/dimensional-metrology-accreditation-lab-gta-18_cofrac.md):
  - calibration intervals of at most one year advised for new equipment without history, and drift charts;
  - confirmation before return to service;
  - references of the same material and form as the object, or extra budget terms.
- ISO 14978 sets the calibration responsibilities of supplier and user of GPS measuring equipment [ISO 14978:2018](../../sources/i/iso-14978-gps-measuring-equipment_iso_2018.md).
- Japanese work calibrates a 3D mechanism with artefacts such as a [ball bar](../../glossary/b.md#ball-bar), to make the mechanism traceable, and carries the parameter [covariance](../../glossary/c.md#covariance) to the uncertainty of measured dimensions [Takamasu et al. 2003–2005](../../sources/a/artifact-calibration-cmm-uncertainty_takamasu_2003.md).
- The CT side, with [reference objects](../../glossary/r.md#reference-object) and their calibration, is on [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md) and [How reference objects are calibrated](../reference-objects/calibrating-reference-objects.md).

## Traceability through a conformity statement

- ISO/IEC 17025 allows an upstream result to be reported only as a conformity statement, without a value and uncertainty.
- A worked example from the EMUE project shows how to carry traceability forward in that case [Greenwood et al. 2021](../../sources/t/traceability-from-conformity-emue_greenwood_2021.md).
  - The imported information is modelled as a [rectangular distribution](../../glossary/r.md#rectangular-distribution) over the [acceptance interval](../../glossary/a.md#acceptance-limit) combined with a normal dispersion, then propagated by the law of propagation.
  - The worked examples compare statement forms: [simple acceptance](../../glossary/s.md#simple-acceptance) with a maximum uncertainty, guarded acceptance, and a stated [conformance probability](../../glossary/c.md#conformance-probability).
  - They show which forms allow traceable propagation.
- An Italian guideline argues that a simple-acceptance statement that ignores uncertainty leaves the false-accept risk undefined and is not metrologically traceable [ACCREDIA DT-10-DT](../../sources/d/decision-rules-calibration-dt-10-dt_accredia_2021.md).

## Gaps and open questions

- How traceability is carried when an upstream result is only a conformity statement remains open beyond the worked examples.
- Successor documents of ILAC-P10 and ILAC-P14 under Global ACI were not checked.
- The German certificate-wording guidance (DAkkS-DKD-5) was not recorded.
- How a learned measurement stage would be made traceable has no open source; see [Uncertainty beyond measured values: detection, examination and learned stages](detection-examination-and-learned-stages.md).

## See also

- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md) — calibration and verification of CT systems.
- [Comparing and combining measurement results](comparing-and-combining-results.md) — key comparisons that support CMCs.
- [The digital calibration certificate: concept and structure](../digital-quality-infrastructure/dcc-concept-and-structure.md) — digital calibration certificates that carry the chain.
- [Metrology vocabulary and basic concepts](metrology-vocabulary.md) — calibration, verification and traceability in their several senses.

## Sources

- [ACCREDIA Dipartimento Laboratori di Taratura 2021](../../sources/d/decision-rules-calibration-dt-10-dt_accredia_2021.md) — DT-10-DT rev
- [ASME B89.7](../../sources/a/asme-b89-7-series-other_asme.md) — ASME B89.7 — series, other documents: B89.7.1 (guidelines for addressing measurement uncertainty in the development and application of ASME B89 standards); B89.7.2 …
- [CCL 2026](../../sources/m/mise-en-pratique-metre_bipm_2026.md) — Mise en pratique for the definition of the metre in the SI. SI Brochure 9th edition (2019), Appendix 2, v1.2, 2026-06-19
- [Comité français d'accréditation COFRAC 2023](../../sources/d/dimensional-metrology-accreditation-lab-gta-18_cofrac.md) — LAB GTA 18 Métrologie dimensionnelle, révision 03 (applicable from 2024-02-01), 23 pp
- [DKD Technical Committee Length 2023](../../sources/c/cmm-application-guideline-dkd-r-4-5_dkd_2023.md) — Guideline DKD-R 4-5 Application of Coordinate Measuring Machines (CMMs)
- [European co-operation for Accreditation 2022](../../sources/u/uncertainty-measurement-calibration_ea_2022.md) — EA-4/02 M:2022 Evaluation of the Uncertainty of Measurement in Calibration
- [Greenwood et al. 2021](../../sources/t/traceability-from-conformity-emue_greenwood_2021.md) — GUM-LPU uncertainty evaluation — importing measurement traceability from a conformity statement (EMUE-D2-5-TraceabilityFromConformity, activity A1.2.5)
- [ILAC 2020b](../../sources/p/policy-metrological-traceability_ilac_2020.md) — ILAC-P10:07/2020 ILAC Policy on Metrological Traceability of Measurement Results
- [ILAC 2020c](../../sources/p/policy-uncertainty-calibration_ilac_2020.md) — ILAC-P14:09/2020 ILAC Policy for Measurement Uncertainty in Calibration
- [ISO 14978:2018](../../sources/i/iso-14978-gps-measuring-equipment_iso_2018.md) — ISO 14978:2018 — GPS — General concepts and requirements for GPS measuring equipment
- [JCGM 2012b](../../sources/v/vim3-vocabulary-metrology_jcgm_2012.md) — International vocabulary of metrology — Basic and general concepts and associated terms (VIM)
- [Takamasu et al. 2003a](../../sources/a/artifact-calibration-cmm-uncertainty_takamasu_2003.md) — 高増潔 Takamasu, K.; 古谷涼秋 Furutani, R.; 下嶋賢 Shimojima, K.; 佐藤理 Sato, O. — 座標測定機のアーティファクト校正 (Artifact calibration of coordinate measuring machines), series in 精密工学会
- [UKAS 2024](../../sources/e/expression-uncertainty-confidence-m3003_ukas_2024.md) — M3003 The Expression of Uncertainty and Confidence in Measurement

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 "Traceability"; L3 coverage (traceability) and open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06 (traceability); § 4 track T01 (row R)

<!-- referenced-by:start -->
## Referenced by

- [Accreditation in the trust chain](../digital-quality-infrastructure/accreditation-in-the-trust-chain.md)
- [Accreditation of CT laboratories](../ct-standards-and-verification/accreditation-of-ct-laboratories.md)
- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md)
- [Comparing and combining measurement results](comparing-and-combining-results.md)
- [FAIR principles for data, software and measurements](../reproducibility-and-archival/fair-for-data-and-software.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: N](../../glossary/n.md)
- [How reference objects are calibrated](../reference-objects/calibrating-reference-objects.md)
- [Key comparisons of plate and step-gauge artefacts](../reference-objects/artefact-key-comparisons.md)
- [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md)
- [Measurement uncertainty and conformity](README.md)
- [Metrology vocabulary and basic concepts](metrology-vocabulary.md)
- [National adoptions and guidance on uncertainty and conformity](national-uncertainty-and-conformity-guidance.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Task-specific uncertainty in coordinate measurement](task-specific-dimensional-uncertainty.md)
- [The digital calibration certificate: concept and structure](../digital-quality-infrastructure/dcc-concept-and-structure.md)
- [Topics](../README.md)
<!-- referenced-by:end -->
