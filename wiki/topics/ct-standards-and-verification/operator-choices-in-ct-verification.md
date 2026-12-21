[Home](../../README.md) › [Topics](../README.md) › [CT standards and performance verification](README.md) › Operator choices

# Operator choices in CT performance tests

A CT [acceptance test](../../glossary/a.md#acceptance-test) is meant to check the system, but its result also depends on choices the operator makes: the surface threshold, the scan settings, the fitting method and filters, and the design of the test object.
Several studies show these choices can decide whether a system passes, and how to separate them from system performance is an open question in the record.

## In brief

- On a micro-CT system the threshold alone turned a failed length test into a passed one.
- Setting the threshold on one calibrated sphere and evaluating a second one has been proposed for verification; its authors state it does not apply to normal measurement.
- In a uniform test of four systems, none met its maker's own sphere-distance limit, and the maker's own settings did no better than a fixed protocol.
- [Interlaboratory comparisons](../../glossary/i.md#interlaboratory-comparison) show the same pattern: inner and outer diameters deviate with opposite signs, and the measurement strategy moved most results.
- The ISO draft marks results found with prior knowledge, such as CAD geometry, with a qualifier.

## The surface threshold

The threshold step itself is on [Surface determination (stage I)](../../stages/I-surface-determination.md).

- A study applied the German guideline's tests to a 225 kV NDT-oriented system and a 160 kV micro-CT [Moroni & Petrò 2016](../../sources/t/threshold-performance-verification-ct_moroni_2016.md).
  - Test objects: ceramic spheres of 25 mm and 5 mm diameter, and [ball plates](../../glossary/b.md#ball-plate).
  - With the usual 50 % threshold between histogram peaks ([ISO50 threshold](../../glossary/i.md#iso50-threshold)), the micro-CT's probing size error P_S was 9.9 µm and the length test failed.
  - With the threshold set so that one calibrated sphere had its calibrated diameter, a second sphere gave P_F = 3.0 µm and P_S = 2.2 µm (U = 0.8 µm), and the length test passed.
  - The large system gave P_F = 68.1 µm and P_S = −104.9 µm; its length results fitted an MPE of L/10 + 200 µm, or L/5 + 90 µm with P_S set to zero.
- The cause: in the guideline the length error contains P_S, so a size bias from the threshold passes into it.
- A follow-up paper by the same authors repeated the argument with purpose-built artefacts [Moroni & Petrò 2018](../../sources/p/performance-verification-3d-xct-discussion_moroni_2018.md):
  - with the two-sphere procedure, single-sphere values of P_F 68.1 / P_S −104.9 µm (large system) and P_F 2.2 / P_S 9.0 µm (micro system) became 29.4 / −30.5 µm and 3.0 / 2.2 µm;
  - [structural resolution](../../glossary/s.md#structural-resolution) estimates changed from 31 and 21 µm to 43 and 2 µm when the iso-value was set from the calibrated sphere, as stated;
  - the micro system conformed or not to the customer's MPE depending on how P_S was estimated.
- The authors state that the workaround is for verification only and that the best threshold choice remains open.
- The two papers give different single-sphere P_S values for the micro system (9.9 µm and 9.0 µm).

## Test object and protocol

- A study applied the German guideline uniformly to four metrology-grade CT systems of different makers with one test object [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
  - The object: 22 ruby spheres on ceramic rods of four lengths on an aluminium base, made at two scales (2 mm and 15 mm spheres) to cover the whole volume without repositioning.
  - Test 1 fixed the protocol: same alignment, axial scans, no [binning](../../glossary/b.md#binning), voxel sizes 14 µm and 100 µm, three repeats. Test 2 let makers choose their settings.
  - Rooms were held at 20 °C ± 1 °C, with at least 24 h for the object to settle.
- Results as stated:
  - no system met its own sphere-distance limit SD_MPE with these objects, although all reached [sub-voxel](../../glossary/s.md#sub-voxel) errors;
  - largest errors were 0.16–0.43 voxel at 100 µm voxels and 0.49–0.82 voxel at 14 µm voxels; higher magnification always gave a worse error relative to voxel size;
  - the makers' own settings did not improve on the fixed protocol.
- The authors note that the guideline leaves test object design and scan protocol free, which can itself cause failure, and suggest limits that depend on [voxel size](../../glossary/v.md#voxel-size).
- Stated limits: the length-error limit E_MPE was not tested, and the American standard was not considered in the design.

## Evidence from interlaboratory comparisons

The comparisons are described on [CT interlaboratory comparisons](ct-interlaboratory-comparisons.md).

- In the first international CT comparison, outer and inner tube diameters deviated with opposite signs for all participants, attributed to threshold errors [Carmignato et al. 2011](../../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md).
  - A review called it a "mirror distribution": inner diameters mostly too small, outer mostly too large [Sun et al. 2012](../../sources/o/overview-industrial-xct-npl-eng32_sun_2012.md).
- In a French comparison, three successive protocols were needed [Obaton et al. 2023](../../sources/x/xct-comparison-campaign-aluminium_obaton_2023.md):
  - measurement strategy had a medium-to-high influence on every [measurand](../../glossary/m.md#measurand) except distance;
  - the operator mattered only for [cylindricity](../../glossary/c.md#cylindricity) and coaxiality, the software only for coaxiality and position;
  - the authors stress that dimensional CT needs both CT and dimensional-metrology skills.
- In a metal additive-manufacturing round robin, the authors split deviations into scanning errors and image-analysis errors, including threshold and [segmentation](../../glossary/s.md#segmentation) choices [du Plessis et al. 2019](../../sources/l/lab-xct-metal-am-round-robin_duplessis_2019.md).

## Effects in uncertainty budgets

- A Chinese study on an NDT-oriented CT found a systematic deviation of about −29 to −30 µm, about 90 % of its budget [Li et al. 2021](../../sources/i/industrial-ct-dimensional-uncertainty-evaluation_li_2021.md).
  - It was attributed to threshold segmentation, [scale error](../../glossary/s.md#scale-error) from ordinary-grade axes and limited [spatial resolution](../../glossary/s.md#spatial-resolution). See [Task-specific uncertainty and test-process suitability for CT](ct-task-specific-uncertainty-standards.md).

## Prior knowledge as a qualifier

- The ISO draft lets a maker state characteristics found with prior knowledge (nominal composition, CAD geometry, nominal normals). Such results carry a [pre-knowledge qualifier](../../glossary/p.md#pre-knowledge-qualifier), PreK or CAD [ISO/DIS 10360-11](../../sources/i/iso-dis-10360-11-preview_iso_2021.md).
- A full set of mandatory characteristics must be stated either with or without prior knowledge, so test results with and without it are kept apart.
- How these qualifiers relate to CAD-based [surface determination](../../glossary/s.md#surface-determination) in a measuring pipeline is an open question.

## Gaps and open questions

- How operator choices (threshold, fit method, [filtering](../../glossary/f.md#filtering), protocol) can be separated from system performance in acceptance tests and comparisons.
- Which threshold choice to use; the authors of the two-sphere procedure leave it open.
- Whether limits should depend on voxel size.
- How CAD and PreK qualifiers interact with CAD-based surface determination.

## See also

- [Surface determination (stage I)](../../stages/I-surface-determination.md) — threshold methods and their effect on measured size.
- [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md) — why the German length error includes the probing errors.
- [CT interlaboratory comparisons](ct-interlaboratory-comparisons.md) — operator and software effects across laboratories.
- [Uncertainty of the surface position](../../stages/surface-position-uncertainty.md) — uncertainty of the surface position itself.

## Sources

- [Carmignato et al. 2011](../../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md) — First international intercomparison of computed tomography systems for dimensional metrology
- [du Plessis et al. 2019](../../sources/l/lab-xct-metal-am-round-robin_duplessis_2019.md) — Laboratory X-ray tomography for metal additive manufacturing: round robin test
- [ISO/DIS 10360-11:2021](../../sources/i/iso-dis-10360-11-preview_iso_2021.md) — ISO/DIS 10360-11:2021 — Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the …
- [Li et al. 2021](../../sources/i/industrial-ct-dimensional-uncertainty-evaluation_li_2021.md) — 工业计算机断层成像几何尺寸测量不确定度评定 [Uncertainty determination for dimensional measurements with industrial computed tomography]
- [Moroni & Petrò 2016](../../sources/t/threshold-performance-verification-ct_moroni_2016.md) — Impact of the threshold on the performance verification of computerized tomography scanners
- [Moroni & Petrò 2018](../../sources/p/performance-verification-3d-xct-discussion_moroni_2018.md) — A discussion on performance verification of 3D X-ray computed tomography systems
- [Obaton et al. 2023](../../sources/x/xct-comparison-campaign-aluminium_obaton_2023.md) — Dimensional XCT comparison campaign on an aluminium object
- [Sun et al. 2012](../../sources/o/overview-industrial-xct-npl-eng32_sun_2012.md) — An overview of industrial X-ray computed tomography
- [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md) — Performance testing of dimensional X-ray computed tomography systems

## Built from

- [areas/P0-07/digest.md](../../../areas/P0-07/digest.md) — L3 snowball additions (applying acceptance tests); open questions on operator choices and pre-knowledge
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-07; § 4 track T02 and stage table (row I); § 5.1 items for P0-07

<!-- referenced-by:start -->
## Referenced by

- [CT interlaboratory comparisons](ct-interlaboratory-comparisons.md)
- [CT standards and performance verification](README.md)
- [Design criteria and the choice of artefact](../reference-objects/artefact-design-and-choice.md)
- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: P](../../glossary/p.md)
- [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md)
- [Surface determination (stage I)](../../stages/I-surface-determination.md)
- [Uncertainty of the surface position](../../stages/surface-position-uncertainty.md)
<!-- referenced-by:end -->
