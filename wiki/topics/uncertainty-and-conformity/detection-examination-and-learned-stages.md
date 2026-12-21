[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › Detection, examination and learned stages

# Uncertainty beyond measured values: detection, examination and learned stages

Not every result of a CT inspection is a measured quantity: a [defect](../../glossary/d.md#defect) may be found or missed, sorted into a class, or produced by a trained network.
The general metrology record holds the beginnings of a vocabulary and a practice for such results, and names the [uncertainty](../../glossary/u.md#uncertainty) of learned stages as a gap.

## In brief

- The draft fourth edition of the VIM adds [nominal properties](../../glossary/n.md#nominal-property) and their "examination", and [ordinal quantities](../../glossary/o.md#ordinal-quantity).
- Japanese [accreditation](../../glossary/a.md#accreditation) practice requires an uncertainty only for quantitative results; ordinal and nominal results need controlled conditions instead.
- A metrology review extends [conformity](../../glossary/c.md#conformity) risks to ordinal and categorical outcomes.
- A Polish review argues that NDT indications call for [detection uncertainty](../../glossary/d.md#detection-uncertainty), not [measurement uncertainty](../../glossary/m.md#measurement-uncertainty), expressed through [probability of detection](../../glossary/p.md#probability-of-detection) and false calls.
- For learned measurement stages, this area found one paywalled review and no open source; the work found later is on [Uncertainty of learned stages](../../stages/uncertainty-of-learned-stages.md).

## Nominal properties and examination

- The VIM draft of 2023 adds a chapter on nominal properties and their examination [VIM4 draft (2023)](../../sources/v/vim4-2cd-vocabulary-metrology_jcgm_2023.md).
  - New terms include examinand, examined value, examination procedure, result, reliability and [traceability](../../glossary/t.md#traceability), nominal scale and reference nominal property.
  - It adds ratio and interval quantities and the value of an ordinal quantity.
- The record notes that categorical CT outputs, such as defect present or absent, or a defect class, might be treated as examinations of nominal properties; the draft does not say so.
- The draft is not a published edition and may change. See [Metrology vocabulary and basic concepts](metrology-vocabulary.md).

## When a test needs an uncertainty

- The Japanese accreditation board's guideline (2022) splits tests into two categories under ISO/IEC 17025 clause 7.6 [JAB RL340](../../sources/m/measurement-uncertainty-testing-jab-rl340_jab_2022.md).
  - Category I: a quantitative result (interval or ratio scale) is needed to reach the test result, including pass or fail from a measured value; an uncertainty procedure is required.
  - Category II: semi-quantitative (ordinal) or qualitative (nominal) results; no uncertainty calculation, but influential test conditions must be identified, controlled and, where possible, quantified.
  - An ordinal quantity with an established scale, such as Rockwell hardness, is treated as quantitative.
  - It defines the result types with the VIM and Stevens' scale types, and gives a flowchart for whether an uncertainty must be evaluated.
  - A method standard's own uncertainty example may be cited when conditions match; otherwise the GUM or GUM-based guides apply.
  - The expanded uncertainty is reported with at most two significant digits, stating when contributions such as sampling are left out.
- NIST TN 1900 includes qualitative [measurands](../../glossary/m.md#measurand) among its concepts [NIST TN 1900](../../sources/s/simple-guide-uncertainty-nist_possolo_2015.md).

## Categorical outcomes in conformity assessment

- A review of uncertainty in [conformity assessment](../../glossary/c.md#conformity-assessment) extends the probability of wrong decisions from quantity values to comparative, ordinal and categorical outcomes, dichotomous and multinomial [Pendrill 2014](../../sources/u/uncertainty-decision-making-conformity_pendrill_2014.md).
- A CT method that decides conformity from [grey values](../../glossary/g.md#grey-value) without a measured value is on [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md).

## Detection rather than measurement

- A review by an engineer of the Polish technical inspection office argues that for finding discontinuities NDT gives indications, not measured values [Grześkowiak 2024](../../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md).
  - The relevant quantity is then "test uncertainty" or "detection uncertainty": whether a [discontinuity](../../glossary/d.md#discontinuity) was detected.
- It reviews:
  - probability of detection and [probability of false indication](../../glossary/p.md#probability-of-false-call) from hit/miss counts;
  - the [a90/95](../../glossary/r.md#reliably-detectable-flaw-size) criterion, POD 90 % at 95 % confidence, which needs 45 of 46 discontinuities found;
  - the trade-off between detection and false calls as a reliability operating characteristic;
  - confidence bounds on POD curves;
  - model-based POD, including image classification on simulated radiographs and a human-factor correction.
- Round-robin results cited in the review (as cited): manual ultrasonic POD 52.3 % and mechanised 83.6 % on 30–50 mm butt welds; typical NDT POD 60–70 % from large programmes.
- [Validation](../../glossary/v.md#validation) examples include radiography of 25 mm steel and ultrasonic C-scans of CFRP [delamination](../../glossary/d.md#delamination); radiography is the nearest analogue to CT discussed.
- A second part on ISO/IEC 17025 practice for NDT is announced but was not located.
- POD for CT, with its statistics and CT studies, is on [Probability of detection](../../stages/probability-of-detection.md).

## Learned measurement stages

- This area found one 2026 review on the uncertainty and traceability of machine-learning measurement stages; it is paywalled, and no open source was found.
- The research overview folds this into the track that covers uncertainty, with the related question of how to make such stages traceable.
- A national metrology report later found by that track sets metrology requirements for uncertainty-aware machine learning [Thompson et al. 2021](../../sources/u/uncertainty-evaluation-machine-learning_thompson_2022.md).
  - It lists model bias and generalisability, random effects, insufficient data, propagation of input uncertainties, and principled and scalable evaluation.
  - It found that none of the methods tried propagates input-quantity uncertainties.
- The methods themselves ([Monte Carlo dropout](../../glossary/m.md#monte-carlo-dropout), ensembles, [conformal prediction](../../glossary/c.md#conformal-prediction)) are on [Uncertainty of learned stages](../../stages/uncertainty-of-learned-stages.md).
- A reference book on validating measurement software notes that Monte Carlo propagation cannot reveal a systematic bias of the software, which must be found by testing against reference data [Slaev & Chunovkina 2009](../../sources/s/software-validation-metrology-algorithms_slaev_2009.md). See [Simulation, virtual instruments and software validation](simulation-and-virtual-experiments.md).

## Gaps and open questions

- The VIM4 examination terms are a draft; no source applies them to CT outputs.
- Detection uncertainty is held only as one Polish review plus its citations.
- How the uncertainty of a learned stage is made traceable has no open source in this area.
- Part 2 of the Polish review, on uncertainty sources and budgets in NDT practice, was not located; defect measures in CT are on [Defects, voids and fill (stage O)](../../stages/O-defects-voids-fill.md).

## See also

- [Probability of detection](../../stages/probability-of-detection.md) — POD as applied to CT.
- [Uncertainty of learned stages](../../stages/uncertainty-of-learned-stages.md) — methods for learned stages.
- [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md) — acceptance of detected defects.
- [Defects by material and process](../defects-by-material-and-process/README.md) — what CT must detect.

## Sources

- [Grześkowiak 2024](../../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md) — Niepewność i wiarygodność badań nieniszczących, Część 1
- [JAB 2022](../../sources/m/measurement-uncertainty-testing-jab-rl340_jab_2022.md) — JAB RL340:2022 試験における測定不確かさの評価及び表明に関する指針（試験所）
- [JCGM-WG2](../../sources/v/vim4-2cd-vocabulary-metrology_jcgm_2023.md) — JCGM-WG2 — . International Vocabulary of Metrology — Fundamental and general concepts and associated terms (VIM), fourth edition — Second Committee Draft (VIM4 2CD), …
- [Pendrill 2014](../../sources/u/uncertainty-decision-making-conformity_pendrill_2014.md) — Using measurement uncertainty in decision-making and conformity assessment
- [Possolo 2015](../../sources/s/simple-guide-uncertainty-nist_possolo_2015.md) — Simple Guide for Evaluating and Expressing the Uncertainty of NIST Measurement Results
- [Slaev 2009](../../sources/s/software-validation-metrology-algorithms_slaev_2009.md) — Аттестация программного обеспечения, используемого в метрологии: справочная книга
- [Thompson et al. 2021](../../sources/u/uncertainty-evaluation-machine-learning_thompson_2022.md) — Uncertainty evaluation for machine learning

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 vocabulary revision (VIM4) and the language-sweep items (JAB RL340, NDT detection reliability); L3 gaps (machine-learning measurement stages)
- [overviews/P0.md](../../../overviews/P0.md) — § 3.1 (learned stages, detection-type uncertainty); § 4 track T01 and disposition of merged proposal P0-20
- [AREAS.md](../../../AREAS.md) — proposed areas list (P0-20)

<!-- referenced-by:start -->
## Referenced by

- [Defect detection and segmentation](../../stages/defect-detection-and-segmentation.md)
- [Defects, voids and fill (stage O)](../../stages/O-defects-voids-fill.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: N](../../glossary/n.md)
- [Glossary: O](../../glossary/o.md)
- [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md)
- [Learned segmentation](../../stages/learned-segmentation.md)
- [Measurement uncertainty and conformity](README.md)
- [Metrology vocabulary and basic concepts](metrology-vocabulary.md)
- [National adoptions and guidance on uncertainty and conformity](national-uncertainty-and-conformity-guidance.md)
- [Probability of detection](../../stages/probability-of-detection.md)
- [Segmentation uncertainty and probabilistic labels](../../stages/segmentation-uncertainty.md)
- [Traceability and the calibration hierarchy](traceability-and-calibration-hierarchy.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
- [Uncertainty of learned stages](../../stages/uncertainty-of-learned-stages.md)
<!-- referenced-by:end -->
