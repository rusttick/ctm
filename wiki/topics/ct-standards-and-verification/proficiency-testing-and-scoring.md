[Home](../../README.md) › [Topics](../README.md) › [CT standards and performance verification](README.md) › Proficiency testing and scoring

# Proficiency testing and the scoring of comparisons

[Proficiency testing](../../glossary/p.md#proficiency-testing) judges how well a laboratory performs by comparing its results with those of others or with a reference, under rules set by ISO/IEC 17043 and statistics set by ISO 13528.
For CT no accredited scheme was found, so the rules for small comparisons and for comparisons other than proficiency tests matter most.

## In brief

- ISO/IEC 17043:2023 sets requirements for proficiency-testing providers and defines the terms; ISO 13528:2022 gives the statistics. Both were recorded from abstracts and secondary documents.
- A result is scored against an [assigned value](../../glossary/a.md#assigned-value), with a [z score](../../glossary/z.md#z-score), a [ζ score](../../glossary/z.md#zeta-score) or an [E_n](../../glossary/n.md#normalised-error) value; the usual limits are 2 and 3 for z and ζ, and 1 for E_n.
- ζ grows with a larger error but also with an under-stated [uncertainty](../../glossary/u.md#uncertainty).
- Comparisons of at most seven laboratories should not be scored from the participants' own mean and spread; a European guideline sets three scenarios by the kind of assigned value.
- Comparisons other than proficiency tests (method studies, certification studies, split samples) presume competence and give limited evidence of it.
- [National metrology institutes](../../glossary/n.md#national-metrology-institute) compare themselves through [key comparisons](../../glossary/k.md#key-comparison), with their own consistency test for many [measurands](../../glossary/m.md#measurand).

## The two ISO documents

- ISO/IEC 17043:2023 (second edition) sets general requirements for the competence and impartiality of providers and for consistent operation of schemes [ISO/IEC 17043:2023](../../sources/i/iso-iec-17043-proficiency-testing-providers_iso_2023.md).
  - It replaces the 2010 edition, which the ILAC policy treats as valid until May 2026.
  - Definitions, as quoted in secondary documents: [interlaboratory comparison](../../glossary/i.md#interlaboratory-comparison) (3.4), proficiency testing (3.7), PT item, PT provider, assigned value (3.1), and [standard deviation for proficiency assessment](../../glossary/s.md#standard-deviation-for-proficiency-assessment) (3.12).
  - Its introduction lists three kinds of comparison that are not proficiency tests, because they presume competence; Annex A describes scheme designs, including the [split-sample design](../../glossary/s.md#split-sample-comparison).
  - Clauses: general, structural, resource, process and management-system requirements.
- ISO 13528:2022 (third edition, 102 pages) gives statistical methods for designing schemes and analysing data, and for interpreting results [ISO 13528:2022](../../sources/i/iso-13528-statistics-proficiency-testing_iso_2022.md).
  - It sets the assigned value, the standard deviation for proficiency assessment, and the scores z, z′, ζ and E_n.
  - It advises organisers of small comparisons not to score from the participants' own statistics, a rule traced to an IUPAC report for fewer than 20 participants.
- The record relates it to the ISO 5725 series on trueness and precision [ISO 5725 series](../../sources/i/iso-5725-accuracy-trueness-precision_iso.md).

## Scores and limits

A guide written for laboratories summarises the options of ISO 13528 [Eurachem PT guide (2021)](../../sources/s/selection-use-interpretation-pt-schemes_brookman_2021.md).

- z = (x_i − x_pt)/σ_pt, with x_pt the assigned value and σ_pt the standard deviation for proficiency assessment.
- z′ adds the uncertainty of the assigned value, u(x_pt), to σ_pt in quadrature.
- ζ = (x_i − x_pt)/√(u²(x_i) + u²(x_pt)), using the participant's own [standard uncertainty](../../glossary/s.md#standard-uncertainty).
- E_n = (x_i − x_pt)/√(U²(x_i) + U²(x_pt)), using expanded uncertainties.
- Usual limits: |z| or |ζ| ≤ 2 satisfactory, between 2 and 3 questionable, ≥ 3 unsatisfactory; |E_n| ≤ 1 satisfactory.
- ISO 13528 cautions that E_n is consistently interpretable only when both expanded uncertainties share [coverage factor](../../glossary/c.md#coverage-factor) and [degrees of freedom](../../glossary/d.md#degrees-of-freedom).
- ζ rises either with a larger error or with an under-stated uncertainty.
- Five ways to set the assigned value: formulation; a certified value; one laboratory with a primary method or certified material; consensus of expert laboratories; robust consensus of participants, with u(x_pt) ≈ 1.25·s*/√p.
- Five ways to set σ_pt: expert perception, previous rounds, a general model, [repeatability](../../glossary/r.md#repeatability) and [reproducibility](../../glossary/r.md#reproducibility) from a precision study, or the same round's robust standard deviation.
  - The guide reports an IUPAC recommendation to prefer fitness-for-purpose values over round-dependent ones.
- The guide also lists what proficiency testing is used for: finding measurement problems, comparing procedures, operators and systems, and checking uncertainty, precision and trueness.
- In the French CT comparison the z′ score used the reproducibility s_R in place of σ_pt; see [CT interlaboratory comparisons](ct-interlaboratory-comparisons.md).

## Small comparisons

- EA-4/21 (2026) guides assessors on whether a comparison organised by and among a few laboratories (at most seven, organisers included) can serve [accreditation](../../glossary/a.md#accreditation) [EA-4/21 INF:2026](../../sources/s/small-interlaboratory-comparisons_ea_2026.md).
  - It describes the typical case: an advanced or fast-moving field with no scheme.
  - Small data sets give uncertain means and standard deviations and unreliable outlier detection.
- The organiser assesses risk: is there a traceable assigned value independent of the data, an external criterion or σ_pt, and experience with the measurement?
- Three scenarios:
  - a metrologically traceable assigned value (certified material, reference laboratory or reference method), scored by ζ or E_n where uncertainties are reported, or by z with an external σ_pt;
  - another assigned value (an informative reference value, an earlier comparison, a split sample with a higher-level participant), scored only after a risk assessment;
  - no reliable assigned value: a qualitative, educational evaluation only.
- Section 5 lists the ISO/IEC 17043 clauses an assessor should check for such comparisons.
- It does not cover the assessment of providers and does not replace provider accreditation.
- Whether a CT laboratory can rely on small comparisons with a metrology-institute or CMM reference as assigned value is an open question in the record.

## Comparisons other than proficiency tests

- A Eurachem leaflet explains what ISO/IEC 17025 7.7.2 means by such comparisons and where they fall short [Eurachem leaflet on ILCs (2024)](../../sources/i/ilcs-other-than-pt-leaflet_eurachem_2024.md).
- Types: proficiency tests themselves, [method performance (collaborative) studies](../../glossary/m.md#method-performance-study), reference-material certification studies, small comparisons and split-sample comparisons.
- Limits as stated:
  - all participants use the procedure under [validation](../../glossary/v.md#validation), which may not be their routine one;
  - equal-variability models give no per-laboratory performance;
  - extra replication and reporting formats differ from routine work;
  - certification reports may list results without evaluating them;
  - the laboratory must judge the organiser's competence as an external provider.

## Key comparisons between metrology institutes

- The length committee's guide covers how pilots of key and supplementary comparisons in dimensional metrology prepare their reports [CCL-GD-3](../../sources/c/ccl-key-comparison-guidelines-gd3_bipm_2024.md).
  - Pilots log results as they arrive and may ask a participant once to re-check a suspected outlier, without revealing size or sign.
  - The [key comparison reference value](../../glossary/k.md#key-comparison-reference-value) is computed only after the first draft confirms the results; [degrees of equivalence](../../glossary/d.md#degree-of-equivalence) at 95 % are compared with each institute's [CMC](../../glossary/c.md#calibration-and-measurement-capability) claims.
  - For many measurands per participant (for example ball-plate sphere positions): accept if all |E_n,i| ≤ 1; otherwise accept if Q = Σ d_i²/u²(d_i) is at most the 95th percentile of χ² with M degrees of freedom; otherwise investigate.
  - A few E_n slightly above 1 among many measurands may not be significant; artefact damage in circulation is a listed scenario.
- The statistics of key comparisons are on [Comparing and combining measurement results](../uncertainty-and-conformity/comparing-and-combining-results.md).

## Gaps and open questions

- How z, ζ and E_n behave for CT when participants' task-specific uncertainties are poorly known; EA-4/21 and the Eurachem guide note that ζ rises with under-stated uncertainty.
- Whether small comparisons under EA-4/21 are enough for CT laboratories without a scheme.
- The IUPAC harmonised protocol behind several recommendations was not read.

## See also

- [Accreditation of CT laboratories](accreditation-of-ct-laboratories.md) — how accreditation bodies use these comparisons.
- [CT interlaboratory comparisons](ct-interlaboratory-comparisons.md) — the CT comparisons themselves.
- [Comparing and combining measurement results](../uncertainty-and-conformity/comparing-and-combining-results.md) — key comparisons, reference values and consistency.

## Sources

- [Brookman & Mann 2021](../../sources/s/selection-use-interpretation-pt-schemes_brookman_2021.md) — Eurachem Guide: Selection, Use and Interpretation of Proficiency Testing (PT) Schemes
- [CCL WG-MRA 2024](../../sources/c/ccl-key-comparison-guidelines-gd3_bipm_2024.md) — CCL-GD-3 Guide to preparation of key comparison reports in dimensional metrology, v1.7 (July 2024; earlier versions 2012–2020)
- [EA 2026](../../sources/s/small-interlaboratory-comparisons_ea_2026.md) — EA-4/21 INF:2026 Guidelines for the assessment of the appropriateness of small interlaboratory comparisons within the process of accreditation
- [Eurachem EEE-PT working group 2024](../../sources/i/ilcs-other-than-pt-leaflet_eurachem_2024.md) — Interlaboratory comparisons other than proficiency testing
- [ISO 13528:2022](../../sources/i/iso-13528-statistics-proficiency-testing_iso_2022.md) — ISO 13528:2022 — Statistical methods for use in proficiency testing by interlaboratory comparison
- [ISO 5725](../../sources/i/iso-5725-accuracy-trueness-precision_iso.md) — ISO 5725 — series — Accuracy (trueness and precision) of measurement methods and results: Part 1 general principles and definitions; Part 2 basic method for …
- [ISO/IEC 17043:2023](../../sources/i/iso-iec-17043-proficiency-testing-providers_iso_2023.md) — ISO/IEC 17043:2023 — Conformity assessment — General requirements for the competence of proficiency testing providers

## Built from

- [areas/P0-07/digest.md](../../../areas/P0-07/digest.md) — L2 topic "Accreditation, proficiency testing and interlaboratory comparisons"; L3 open questions; terminology (PT and ILC)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-07; § 5.1 items for P0-07
- [AREAS.md](../../../AREAS.md) — scope additions for P0-07 (accreditation and proficiency testing; NMI comparison methodology)

<!-- referenced-by:start -->
## Referenced by

- [Accreditation of CT laboratories](accreditation-of-ct-laboratories.md)
- [CT interlaboratory comparisons](ct-interlaboratory-comparisons.md)
- [CT standards and performance verification](README.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: Z](../../glossary/z.md)
- [Key comparisons of plate and step-gauge artefacts](../reference-objects/artefact-key-comparisons.md)
<!-- referenced-by:end -->
