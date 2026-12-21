[Home](../../README.md) › [Topics](../README.md) › [CT standards and performance verification](README.md) › CT interlaboratory comparisons

# CT interlaboratory comparisons

In an [interlaboratory comparison](../../glossary/i.md#interlaboratory-comparison) several laboratories measure the same objects so that their results, and the uncertainties they state, can be checked against each other and against reference values.
For dimensional CT a handful have been run since 2009; most primary reports could not be read, so the record holds the precursor papers, later comparisons and summaries.

## In brief

- The first international CT comparison (CT Audit, 2010–2011) circulated four calibrated items to 16 CT systems; most sphere distances were within 10 µm, but stated uncertainties often did not match the deviations.
- [Form error](../../glossary/f.md#form-error) was harder to measure than size, and inner and outer diameters deviated with opposite signs, attributed to the surface threshold.
- A French comparison on an aluminium part needed three successive protocols; measurement strategy moved most results, and most z′ scores were within ±2.
- A round robin of ten micro-CT laboratories on three additively made titanium parts found every flaw, but quantitative values differed widely.
- A uniform test of four systems with one protocol found that none met its maker's own sphere-distance limit.
- No national CT comparison was found in Chinese, Japanese, Russian, Korean, Czech, Polish, Spanish or Portuguese sources.

## Early comparisons

- In 2009 four European metrology institutes compared [micro-CMM](../../glossary/m.md#micro-cmm) and micro-CT measurements, piloted by METAS [Sun et al. 2012](../../sources/o/overview-industrial-xct-npl-eng32_sun_2012.md).
  - Items: a [ball plate](../../glossary/b.md#ball-plate), sapphire and silicon nitride spheres, a tungsten carbide ring and a tetrahedral group of 0.5 mm spheres.
  - The ball plate and the ring were not measured by CT because of size and [beam hardening](../../glossary/b.md#beam-hardening); results were unpublished at the time.
- CT Audit, coordinated by the University of Padova, ran from March 2010 to February 2011 [Carmignato et al. 2011](../../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md):
  - four calibrated items went to 16 CT systems of metrology institutes, makers, research institutes and industrial users in Europe, America and Asia;
  - items were sealed in thin plastic boxes, for protection and to prevent measurement with other sensors;
  - the items: a CT tetrahedron (four ruby spheres on a carbon-fibre frame), a "pan flute" gauge of five glass tubes, a titanium [calotte cube](../../glossary/c.md#calotte-cube) with 75 calottes, and a titanium cylinder with a plate of five sapphire balls;
  - detailed procedures were prescribed, and participants stated expanded uncertainties and how they evaluated them;
  - item stability was checked by tactile CMM calibration before, after and, for two items, during circulation.
- Preliminary results for the first eight participants:
  - most measured the item-1 sphere distances within 10 µm of the reference, but the stated uncertainties were often not consistent with the deviations;
  - form error was harder to measure than dimensions for all participants;
  - outer and inner tube diameters deviated with opposite signs for all, attributed to threshold errors.
- The authors state that no international standard or guideline for CT [uncertainty](../../glossary/u.md#uncertainty) existed then. The full 2012 journal report is behind a paywall and was not read.
- A review adds that participants received procedures, reporting sheets, [CAD models](../../glossary/c.md#cad-model) and nominal values, and that results were anonymous [Sun et al. 2012](../../sources/o/overview-industrial-xct-npl-eng32_sun_2012.md).
- Later comparisons (CIA-CT and the InteraqCT assembly comparisons) are known only through a thesis summary [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).

## A French comparison on an aluminium part

- Run by the CT working group of the French NDT confederation (Cofrend), led by the French metrology institute LNE [Obaton et al. 2023](../../sources/x/xct-comparison-campaign-aluminium_obaton_2023.md):
  - one machined aluminium part (92 × 78 × 63 mm, large for 225 kV) with seven internal [measurands](../../glossary/m.md#measurand): [cylindricity](../../glossary/c.md#cylindricity), three diameters, coaxiality, a true position and a distance;
  - seven French CT users and suppliers took part, giving eight data sets from six system brands;
  - each scanned three times, at 215–450 kV with 55–85 µm voxels, and evaluated with its own software.
- Three successive protocols:
  - 1: each participant's own strategy, with maximum-inscribed fits;
  - 2: Gaussian [least-squares fits](../../glossary/l.md#least-squares-fit) and wider local search and safety distances;
  - 3: as 2, plus a volumetric [Gaussian filter](../../glossary/g.md#gaussian-filter) before [segmentation](../../glossary/s.md#segmentation).
- Two software suppliers also re-evaluated all raw scans centrally, to separate operator and software effects.
- Reference values came from a tactile CMM, with the CMM's MPE used as uncertainty because no calibration uncertainty was supplied.
- Statistics follow ISO 5725-2 and -4 and ISO 13528:
  - [repeatability](../../glossary/r.md#repeatability) s_r and [reproducibility](../../glossary/r.md#reproducibility) s_R, and a laboratory effect from [analysis of variance](../../glossary/a.md#analysis-of-variance);
  - a [z′ score](../../glossary/z.md#z-score), (x_lab − x_ass)/√(s_R² + u_ass²);
  - a "subvoxel factor", [voxel size](../../glossary/v.md#voxel-size) divided by s_R.
- Results with protocol 3, as stated:
  - diameters: trueness better than 22 µm, s_R below 29 µm (factor above 2.5);
  - distance: trueness 8 µm, s_R 15 µm (4.9); position: trueness 1 µm, s_R 67 µm;
  - cylindricity: trueness 97 µm, s_R 56 µm; coaxiality: trueness 92 µm, s_R 143 µm;
  - most z′ scores within [−2, 2].
- Strategy had a medium-to-high influence on all measurands except distance; operators mattered for cylindricity and coaxiality, software for coaxiality and position.
- Stated limits: eight participants, all in France; reference uncertainty taken from an MPE; form and coaxiality affected by image noise.

## A metal additive-manufacturing round robin

- Ten micro-CT laboratories (research, metrology-related, CT and software makers) measured the same three Ti6Al4V [laser powder bed fusion](../../glossary/l.md#laser-powder-bed-fusion) parts, each with a flaw [du Plessis et al. 2019](../../sources/l/lab-xct-metal-am-round-robin_duplessis_2019.md):
  - a 10 mm cube with subsurface pores, a 60 mm × 40 mm bracket with contour pores and [warpage](../../glossary/w.md#warpage), and a 15 mm rod with a layered stop–start flaw;
  - participants had published standard scan and analysis protocols but no information on the parts, and answered a fixed questionnaire;
  - one laboratory served as reference, not a calibrated value.
- All laboratories found the subsurface pores, contour pores, warping and layer flaw.
- Quantitative values ([porosity](../../glossary/p.md#porosity), largest pore, [roughness](../../glossary/r.md#roughness), warping) differed, from no value to under- and overestimates; cube porosity ranged from 0.004 % to 0.030 % against a reference of 0.017 %.
- The authors sort deviations into scanning errors and image-analysis errors and propose protocol changes. A raw reference data set was shared for re-analysis.
- Stated limits: no accepted way to compare image quality between systems; some protocol steps under-specified. The protocols are on [CT standards for additive manufacturing](additive-manufacturing-ct-standards.md).

## A uniform test of four systems

- Not a comparison of laboratories, but one test object and one protocol applied to four metrology CT systems of different makers [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
- None met its maker's own sphere-distance limit with these objects; details are on [Operator choices in CT performance tests](operator-choices-in-ct-verification.md).

## What was not read

- The full CT Audit report (2012), the CIA-CT and InteraqCT reports, and papers of 2017–2026 on additive part dimensions, on performance metrics for CT comparisons and on [maximum permissible errors](../../glossary/m.md#maximum-permissible-error) were behind paywalls or bot walls.
- Two French comparison papers on reference standards representing additive parts were not readable.
- A virtual round robin on simulated detail-sensitivity data is on [Image quality and resolution verification](ct-image-quality-verification.md).

## Gaps and open questions

- How to score CT comparisons with z, ζ or E_n when participants' task-specific uncertainties are poorly known.
- How to separate operator choices (threshold, fit, filter, protocol) from system performance.
- Whether a laboratory without a proficiency-testing scheme can rely on small comparisons; see [Proficiency testing and the scoring of comparisons](proficiency-testing-and-scoring.md).

## See also

- [Proficiency testing and the scoring of comparisons](proficiency-testing-and-scoring.md) — scores and assigned values.
- [Comparing and combining measurement results](../uncertainty-and-conformity/comparing-and-combining-results.md) — key comparisons and the statistics of comparing results.
- [Reference objects and calibration artefacts](../reference-objects/README.md) — the circulated artefacts.
- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md) — verification as a workflow.

## Sources

- [Carmignato et al. 2011](../../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md) — First international intercomparison of computed tomography systems for dimensional metrology
- [du Plessis et al. 2019](../../sources/l/lab-xct-metal-am-round-robin_duplessis_2019.md) — Laboratory X-ray tomography for metal additive manufacturing: round robin test
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Obaton et al. 2023](../../sources/x/xct-comparison-campaign-aluminium_obaton_2023.md) — Dimensional XCT comparison campaign on an aluminium object
- [Sun et al. 2012](../../sources/o/overview-industrial-xct-npl-eng32_sun_2012.md) — An overview of industrial X-ray computed tomography
- [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md) — Performance testing of dimensional X-ray computed tomography systems

## Built from

- [areas/P0-07/digest.md](../../../areas/P0-07/digest.md) — L3 overview (CT interlaboratory comparisons; still blocked; gaps); L2 topic "Accreditation, proficiency testing and interlaboratory comparisons"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-07; § 5.1 items for P0-07; § 5.2 (blocked items for track T01)

<!-- referenced-by:start -->
## Referenced by

- [Comparing and combining measurement results](../uncertainty-and-conformity/comparing-and-combining-results.md)
- [CT standards and performance verification](README.md)
- [CT standards for additive manufacturing](additive-manufacturing-ct-standards.md)
- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: R](../../glossary/r.md)
- [Key comparisons of plate and step-gauge artefacts](../reference-objects/artefact-key-comparisons.md)
- [National CT standards and practice](national-ct-standards.md)
- [Operator choices in CT performance tests](operator-choices-in-ct-verification.md)
- [Proficiency testing and the scoring of comparisons](proficiency-testing-and-scoring.md)
- [Results from the system software (data level D5)](../../data-levels/D5-system-results.md)
<!-- referenced-by:end -->
