[Home](../../README.md) › [Topics](../README.md) › [CT standards and performance verification](README.md) › Image quality and resolution verification

# Image quality and resolution verification

Beside dimensional accuracy, a CT system is checked for how sharp, how noisy and how sensitive to small details its images are, with test objects such as discs, line-pair gauges and plates with holes.
These checks belong to the NDT side and are being standardised now; how [resolution](../../glossary/r.md#resolution) and noise are computed from data is on [Measuring resolution and noise](../../stages/resolution-and-noise-measurement.md).

## In brief

- Which performance indicator matters depends on the task: penetration, time, spatial resolution, contrast resolution, structural resolution or length capability.
- The image-quality measures being standardised are the [modulation transfer function](../../glossary/m.md#modulation-transfer-function) (MTF), the [contrast discrimination function](../../glossary/c.md#contrast-detail-diagram) (CDF), the [contrast-detail diagram](../../glossary/c.md#contrast-detail-diagram) (CDD) and the [detail detection sensitivity](../../glossary/d.md#detail-detectability) (DDS).
- A European metrology project works towards traceable multi-scale gauges, automated evaluation and a draft ISO 15708-5.
- Line-pair gauges and disc (edge) methods give different resolution values; part of the gap is the square-wave versus sine-wave response.
- The usual resolution chart is a 2D object; 3D line-pair objects have been made by micro-manufacturing.
- Chinese standards add density-resolution [phantoms](../../glossary/p.md#phantom) and a maximum detectable steel thickness.

## Which indicator for which task

- A Japanese tutorial matches indicators to applications (visualisation, NDT, geometry measurement) [Matsuzaki 2022](../../sources/x/xct-measurement-performance_matsuzaki_2022.md):
  - penetration ability, set by [tube voltage](../../glossary/t.md#tube-voltage): about 130 kV for resins, about 225 kV for aluminium and small steel parts, up to megavolts for large steel;
  - measurement time, [spatial resolution](../../glossary/s.md#spatial-resolution), contrast ([density](../../glossary/d.md#density-resolution)) resolution, [structural resolution](../../glossary/s.md#structural-resolution) and length-measurement capability.
- It shows test objects from the Japanese [national metrology institute](../../glossary/n.md#national-metrology-institute) (AIST): cylinders of six materials (1.00–3.00 g/cm³) in solutions of varied density for contrast, and a comb of metal plates at varied gaps for structural resolution.
  - Example: an aluminium cylinder (2.7 g/cm³) was hard to tell apart in a 2.5 g/cm³ solution.
- A 2012 review lists system capabilities as spatial resolution, noise and artefacts, and contrasts detectability with resolution after ISO 15708-1 [Sun et al. 2012](../../sources/o/overview-industrial-xct-npl-eng32_sun_2012.md).
  - It describes the MTF from an edge (edge response, line spread, Fourier transform) and a sphere-based method.

## MTF, CDF, CDD and DDS

- A 2025 paper defines image quality through three measures taken on slices of a reconstructed cylinder or disc [Obaton et al. 2025](../../sources/i/image-quality-ct-standardisation_obaton_2025.md):
  - the MTF from the edge;
  - the CDF from contrast and noise in the centre;
  - the CDD, CDD(D*) = c · CDF(D*)/MTF(1/(2D*)), with a [physiological factor](../../glossary/p.md#physiological-factor) c.
- The numerical DDS_limit is the CDD at 100 % contrast; the visual DDS is the smallest visible hole in a disc [image quality indicator](../../glossary/i.md#image-quality-indicator) with holes on star-shaped spokes.
  - The paper reports that a 2022 round robin confirmed c = 3 for circular holes.
- First ceramic disc indicators were made of alumina by vat photopolymerisation (32 mm and 50 mm discs, holes of 32–200 µm) and scanned:
  - 50 mm disc, 44.6 µm voxels: MTF10 % 8.24 and 7.85 lp/mm, image resolution 60.7 and 63.7 µm, DDS_limit 80.3 and 84.7 µm, for two [beam hardening](../../glossary/b.md#beam-hardening) corrections;
  - 32 mm disc, 8.6 µm voxels: MTF10 % 26.89 lp/mm, image resolution 18.6 µm, DDS_limit 24.9 µm.
- Image quality depended slightly on the correction, and DDS scaled with [voxel size](../../glossary/v.md#voxel-size). The printed holes were rectangular, so the visual DDS was not yet representative.
- Stated limits: preliminary; the [uncertainty](../../glossary/u.md#uncertainty) of the measures was not evaluated; dimensional accuracy was not addressed.
- ISO 15708 lacks CDF, CDD and DDS, the paper states; ASTM E3505-25 covers detail detection sensitivity by its title ([NDT standards for CT systems](ndt-ct-standards.md)).
- A Russian review states that Russia has no normative base for choosing CT parameters or assessing result quality, and reviews a US disc-based method from the literature [Krupnina et al. 2023](../../sources/x/xct-information-value-metallic-products_krupnina_2023.md):
  - the test object should match the inspected object's attenuation (preferably the same alloy), fill much of the slice, be thick enough and smooth, with its axis normal to the slice;
  - it groups influences on the [information value](../../glossary/i.md#information-value) of CT into equipment, environment, data processing, object properties and inspection technique.

## Towards traceable detail-sensitivity gauges

- A European metrology project (2024–2027, coordinated in Croatia, with seven metrology institutes) aims to replace operator-judged checks with traceable gauges and automated evaluation [SensMonCT II consortium 2026](../../sources/s/sensmonct2-publishable-summary_euramet_2026.md).
  - Today's checks use [representative quality indicators](../../glossary/i.md#image-quality-indicator) (RQIs), inspected before and after each shift; the project cites ASTM E1817 for them, held by designation only.
  - Multi-scale gauges carry structures of 2–200 µm on bodies of 1.44–50 mm, made by machining, [additive manufacturing](../../glossary/a.md#additive-manufacturing), laser drilling and X-ray lithography.
  - Holes of at least 63 µm are calibrated by tactile CMM; optical, atomic-force and electron microscopy are being evaluated for smaller ones.
  - Evaluation combines spatial-frequency analysis of contrast and MTF with [detective quantum efficiency](../../glossary/d.md#detective-quantum-efficiency) theory; free [reference software](../../glossary/r.md#reference-software) and an image data bank are planned.
- In a virtual round robin on simulated data, the automated software reliably found the minimum detectable flaw size, as stated; the physical round robin and [uncertainty budgets](../../glossary/u.md#uncertainty-budget) are pending.
- The project links to earlier European projects on dimensional CT and on [focal-spot](../../glossary/f.md#focal-spot) size.

## Line pairs and discs

- Two [acceptance tests](../../glossary/a.md#acceptance-test) of spatial resolution are used in China [Guo et al. 2015](../../sources/c/ct-spatial-resolution-two-methods_guo_2015.md):
  - a [line-pair gauge](../../glossary/l.md#line-pair-structure) method (GJB 5312, GB/T 29069), giving the modulation of each line-pair group;
  - a disc (edge) method, edge response to [point spread function](../../glossary/p.md#point-spread-function) to MTF, which the authors relate to ASTM E1695 and implemented in their own software.
- Both were applied with the same settings on a 450 kV system and two 6 MV [linear accelerator](../../glossary/l.md#linear-accelerator) systems.
  - The line-pair gauge was made of checked feeler-gauge leaves in groups of 1.0–5.0 lp/mm; the disc phantom was aluminium.
- Line-pair results were higher than the disc MTF. At higher frequencies the ratio was close to the square-wave factor 4/π ≈ 1.27 (a few % off); at the lowest frequency it deviated by 30 % to 451 %, by system.
- The authors state that results depend on the software and method design.

## Resolution charts and 3D objects

- The common check is the [JIMA chart](../../glossary/j.md#jima-chart) (JIMA-C006-R:2006), a plate with line-pair sets of 0.4–15 µm [Zwanenburg et al. 2026](../../sources/x/xct-spatial-resolution-verification-objects_zwanenburg_2026.md):
  - it is a 2D radiographic method that does not carry over directly to the [reconstructed volume](../../glossary/r.md#reconstructed-volume);
  - the "three voxels" rule of thumb for resolution depends on scan quality.
- 3D line-pair objects were made as plasma-etched intrusions (pore-like) and as printed walls on a disc:
  - stable metal and polymer walls down to 5 µm (50 µm high); polymer walls stable up to aspect ratios of about 1:5 to 1:10, as stated;
  - hole designs were limited to about 50 µm and affected by beam hardening.
- The paper draws on wire-pair indicators (ISO 19232-1 type) and the unsharpness formula of ISO 17636-2; neither standard is recorded in this subject.
- Line-pattern gauges with 3–7 µm structures have been characterised only at the surface [SensMonCT II consortium 2026](../../sources/s/sensmonct2-publishable-summary_euramet_2026.md).

## Density resolution and penetration

- ISO 15708-4 includes a density-resolution method with high- and low-energy [reference objects](../../glossary/r.md#reference-object) [ISO 15708-4:2025](../../sources/i/iso-15708-4-qualification-preview_iso_2025.md).
- Chinese phantoms exist for spatial resolution (GB/T 35391) and density resolution (GB/T 35386), with a density measurement method (GB/T 35839) [GB/T industrial CT series (2012–2018)](../../sources/g/gb-t-industrial-ct-series_sac_2012.md).
- GB/T 37158 takes the outer diameter of a phantom disc at a defined threshold as the [maximum detectable steel thickness](../../glossary/m.md#maximum-detectable-steel-thickness); GB/T 37122 gives the phantom [GB/T CT standards (2011–2021)](../../sources/g/gb-t-ct-standards-iso-adoptions-supplement_sac_2021.md).
- A Chinese [accreditation](../../glossary/a.md#accreditation) paper lists check methods per parameter [Ni et al. 2021](../../sources/i/industrial-ct-laboratory-accreditation-cnas_ni_2021.md):
  - disc MTF and line-pair gauges for resolution; density difference; steel-equivalent thickness;
  - slice thickness; image scale with calibrated sphere dumbbells; and focal spot.

## Gaps and open questions

- No method to compare image quality across systems is accepted; a metal additive round robin named this as a limit.
- Uncertainty of the image-quality measures is not yet evaluated.
- The ASTM documents behind several of these methods are held by designation only.
- How image-quality measures relate to dimensional accuracy is not addressed by these sources.

## See also

- [Measuring resolution and noise](../../stages/resolution-and-noise-measurement.md) — computing MTF and noise from data.
- [Data quality and limits (stage P)](../../stages/P-data-quality.md) — image-quality indicators as a pipeline stage.
- [Probability of detection](../../stages/probability-of-detection.md) — detection reliability for defects.
- [Objects for resolution, image quality and the focal spot](../reference-objects/resolution-and-image-quality-objects.md) — resolution and detail test objects in depth.

## Sources

- [Chinese CT standards, supplement (series)](../../sources/g/gb-t-ct-standards-iso-adoptions-supplement_sac_2021.md) — Chinese national CT standards not in gb-t-industrial-ct-series_sac_2012: GB/T 41123.1-2021, GB/T 41123.2-2021, GB/T 41123.3-2021 无损检测 工业射线计算机层析成像检测 第1部分：原理、设备和样
- [Guo et al. 2015](../../sources/c/ct-spatial-resolution-two-methods_guo_2015.md) — 工业CT系统空间分辨率两种测试方法分析与评价 [Analysis and evaluation of two assessment techniques for ICT scanner spatial resolution measurement]
- [ISO 15708-4:2025](../../sources/i/iso-15708-4-qualification-preview_iso_2025.md) — ISO 15708-4:2025 — Non-destructive testing — Radiation methods for computed tomography — Part 4: Qualification
- [Krupnina et al. 2023](../../sources/x/xct-information-value-metallic-products_krupnina_2023.md) — Информативность результатов контроля изделий из металлических материалов методом рентгеновской компьютерной томографии [Information value of the results of examining …
- [Matsuzaki 2022](../../sources/x/xct-measurement-performance_matsuzaki_2022.md) — X線CTの計測性能 [Introduction of the measurement performance of X-ray CT]
- [Ni et al. 2021](../../sources/i/industrial-ct-laboratory-accreditation-cnas_ni_2021.md) — 工业CT检测的实验室能力认可 [Laboratory accreditation of industrial computed tomography testing competence]
- [Obaton et al. 2025](../../sources/i/image-quality-ct-standardisation_obaton_2025.md) — Determination of the image quality in computed tomography and its standardisation
- [SAC/TC 56](../../sources/g/gb-t-industrial-ct-series_sac_2012.md) — SAC/TC 56 — industrial CT national standards: GB/T 29034-2012 无损检测 工业计算机层析成像（CT）指南 (guide for industrial CT imaging); GB/T 29067-2012 工业CT图像测量方法 (CT image measurement …
- [SensMonCT II consortium 2026](../../sources/s/sensmonct2-publishable-summary_euramet_2026.md) — Publishable summary for 23NRM05 SensMonCT II — Advanced detail sensitivity monitoring by new concepts to improve the reliability of safety relevant products using …
- [Sun et al. 2012](../../sources/o/overview-industrial-xct-npl-eng32_sun_2012.md) — An overview of industrial X-ray computed tomography
- [Zwanenburg et al. 2026](../../sources/x/xct-spatial-resolution-verification-objects_zwanenburg_2026.md) — Micro-manufacturing for XCT spatial resolution verification objects

## Built from

- [areas/P0-07/digest.md](../../../areas/P0-07/digest.md) — L3 snowball additions (NDT image quality and resolution verification); L3 language-sweep additions (China); terminology
- [overviews/P0.md](../../../overviews/P0.md) — § 3.5; § 4 tracks T01 and T03 and stage table (rows F, P)

<!-- referenced-by:start -->
## Referenced by

- [Accreditation of CT laboratories](accreditation-of-ct-laboratories.md)
- [CT interlaboratory comparisons](ct-interlaboratory-comparisons.md)
- [CT standards and performance verification](README.md)
- [CT standards for additive manufacturing](additive-manufacturing-ct-standards.md)
- [CT vocabulary standards](ct-vocabulary-standards.md)
- [Data quality and limits (stage P)](../../stages/P-data-quality.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: J](../../glossary/j.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: R](../../glossary/r.md)
- [Measuring resolution and noise](../../stages/resolution-and-noise-measurement.md)
- [Measuring the focal spot](../xray-physics-and-material-limits/focal-spot-measurement.md)
- [National CT standards and practice](national-ct-standards.md)
- [NDT standards for CT systems](ndt-ct-standards.md)
- [Noise and resolution (stage F)](../../stages/F-noise-and-resolution.md)
- [Objects for resolution, image quality and the focal spot](../reference-objects/resolution-and-image-quality-objects.md)
- [Penetration limits and voltage selection](../xray-physics-and-material-limits/penetration-limits-and-voltage-selection.md)
- [Probability of detection](../../stages/probability-of-detection.md)
<!-- referenced-by:end -->
