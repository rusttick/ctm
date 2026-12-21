[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › Material limits and confidence

# Material limits and measurement confidence

The project asks that the confidence attached to every result scale with the data: near certainty for an easy material, near zero for something like a block of uranium.
This page collects what the research holds that bears on that request, from penetration and transmission limits to measured and simulated error by material, without drawing a conclusion from it.

## In brief

- The project's goals include tracking confidence through the whole process and recognising the limits of the data as a core task.
- Limits are stated as voltage per thickness, penetrable thickness per voltage, minimum voltage per density, and transmission thresholds.
- Measured studies show errors that grow with material density and with dense metal near light material; one abstract states the trend without numbers.
- Simulation attributes micrometre-level deviations to single physical effects on one simple part.
- Information bounds exist for counting statistics and for MeV material discrimination.
- No source maps material and thickness to a confidence value that travels with a result.

## What the project asks

- Extract the most accurate dimensional results the data allow, track probabilistic confidence through the entire process, and aim for traceable [uncertainty](../../glossary/u.md#uncertainty) [PROJECT.md](../../../PROJECT.md).
- Recognising the limits of the data is a core part of the process; confidence should be near 1 for the easiest material and near 0 for a block of uranium (stated as hyperbole).
- Materials of main interest are plastics, metals and composites.

## Limits stated as penetration and transmission

- Radiographic charts give the highest recommended voltage per thickness for four metal groups [International Atomic Energy Agency 2015](../../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md); one CT review table gives penetrable steel thickness under 8, 40 and 70 mm at 150, 225 and 450 kV [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- On one micro-CT, materials above about 8.0 g/cm³ of the thickness tested could not be scanned [Ostrowska et al. 2024](../../sources/c/ct-voltage-selection-material-density_ostrowska_2024.md).
- The draft ISO [acceptance test](../../glossary/a.md#acceptance-test) rates a maximum [penetration length](../../glossary/p.md#penetration-length) per [material class](../../glossary/m.md#material-class) (plastic, aluminium, steel), with error limits that depend on it [ISO/DIS 10360-11](../../sources/i/iso-dis-10360-11-preview_iso_2021.md).
- Transmission thresholds: deviations grew markedly near I/I0 ≈ 0.16 in metal–polymer assemblies [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md); for a single counted path the relative error is smallest near 13.5 % transmission [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md).
- Equal transmission did not give equal quality: steel was noisier than aluminium at the same I/I0 [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md).
- Details: [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md).

## Error by material, measured

- In metal–polymer assemblies, steel coverings degraded polymer features strongly and aluminium less; lower-density polymers were more affected [Gallardo et al. 2024](../../sources/m/metal-polymer-material-density-xct_gallardo_2024.md).
  - [Form error](../../glossary/f.md#form-error) and Sz were sensitive; diameters, distances, Sa and Sq were robust.
  - CT expanded uncertainty: 12–13 µm for diameters and distances, 6–7 µm for form error.
- On an aluminium [step cylinder](../../glossary/s.md#step-cylinder), [material influence](../../glossary/m.md#material-influence) showed as a difference between inner- and outer-diameter errors; on a [hole plate](../../glossary/h.md#hole-plate) it did not, because penetration length did not vary [Matsuzaki et al. 2015](../../sources/m/material-dependent-xct-errors_matsuzaki_2015.md).
  - The paper cites an error model with terms in measured length and penetration length.
- A metrology institute's abstract states that CT dimensional error grows with material density across several metals and non-metals; no numbers were seen [Guo et al. 2024](../../sources/m/material-influence-ct-accuracy-experiment_guo_2024.md).
- Planar flaws in 9 MeV CT of steel were detected at a stated 75 % confidence, volumetric flaws above 99 % [House et al. 1996](../../sources/h/high-energy-ct-heavy-section-blocks_house_1996.md).

## Error by effect, simulated

- One hole plate in aluminium: gain correction about 18 µm, focal-spot blur about 16 µm, detector MTF about 10 µm, noise about 8 µm; [beam hardening](../../glossary/b.md#beam-hardening) and [scatter](../../glossary/s.md#scatter) not included [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md).
- Noise alone, titanium and aluminium: form deviations grew in mean, sizes and distances in spread, as [signal-to-noise ratio](../../glossary/s.md#signal-to-noise-ratio) fell [Reuter et al. 2021](../../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md).
- Beam hardening alone, steel: a diameter jump of about 2.5 µm without correction [Tan et al. 2014](../../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md).
- Scatter alone: [defect](../../glossary/d.md#defect) detectability changed by about 15 % where the [scatter-to-primary ratio](../../glossary/s.md#scatter-to-primary-ratio) lay between 1 and 5 [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md).

## Bounds from statistics and data

- The counting error of an attenuation measurement follows from Poisson statistics and grows quickly away from the optimum transmission [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md).
- A [Cramér–Rao lower bound](../../glossary/c.md#cramérrao-lower-bound) gives the best achievable uncertainty of material estimates in MeV dual-energy radiography; measured results tracked it [Gilbert et al. 2025](../../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md).
- [Beam-hardening correction](../../glossary/b.md#beam-hardening-correction) within ±2.5 % needs a spectrum known to about 5 % [Deshmukh 2025](../../sources/b/beam-hardening-correction-accuracies_deshmukh_2025.md).
- Attenuation data carry their own uncertainty: about 2 % at 5–100 keV and 1–2 % at 0.1–10 MeV for EPDL97 [Cullen et al. 1997](../../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md), 2–3 % above 200 keV for FFAST [Chantler 2026](../../sources/x/xray-form-factor-attenuation-ffast_chantler_2026.md).

## Indicators that could carry confidence

- Data-quality indicators found are [contrast-to-noise ratio](../../glossary/c.md#contrast-to-noise-ratio), transmitted fraction, [noise power spectrum](../../glossary/n.md#noise-power-spectrum), MTF and detectability; see [Data quality and limits (stage P)](../../stages/P-data-quality.md).
- Contributors to uncertainty and how they combine are on [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md) and [Uncertainty (stage Q)](../../stages/Q-uncertainty.md).

## Gaps and open questions

- No source maps material, thickness and voltage to a confidence value that travels with each result.
- Whether a transmission threshold is independent of material.
- No tabulated scatter-to-primary ratios; [detector lag](../../glossary/d.md#detector-lag) and glare at high voltage unquantified.
- Dimensional uncertainty for heavy metals and MeV CT is not reported in readable sources.

## See also

- [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md) — the limits in detail.
- [Photon statistics, noise and photon starvation](photon-statistics-and-noise.md) — noise and starvation.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — uncertainty frameworks.
- [Material and defect coverage](../../threads/material-and-defect-coverage.md) — the thread on materials across the wiki.

## Sources

- [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) — Quantifying the effect of X-ray scattering for data generation in real-time defect detection
- [Chantler 2026](../../sources/x/xray-form-factor-attenuation-ffast_chantler_2026.md) — X-Ray Form Factor, Attenuation and Scattering Tables (FFAST), version 2.2, NIST Standard Reference Database 66
- [Cullen et al. 1997](../../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md) — EPDL97: the Evaluated Photon Data Library, '97 Version
- [Deshmukh 2025](../../sources/b/beam-hardening-correction-accuracies_deshmukh_2025.md) — Beam hardening correction of Bremsstrahlung X-ray computed tomography measurements and required measurement accuracies
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Gallardo et al. 2024](../../sources/m/metal-polymer-material-density-xct_gallardo_2024.md) — On the effect of material density in dimensional evaluations by X-ray computed tomography of metal-polymer multi-material parts
- [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [Gilbert et al. 2025](../../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md) — Advanced Methods for High Energy Radiography: Multi-energy radiography for materials discrimination feasibility report
- [Guo et al. 2024](../../sources/m/material-influence-ct-accuracy-experiment_guo_2024.md) — 材料对工业CT测量精度影响的实验研究 [Experimental research on the influence of materials on the measurement accuracy of industrial CT]
- [House et al. 1996](../../sources/h/high-energy-ct-heavy-section-blocks_house_1996.md) — Visualization of flaws within heavy section ultrasonic test blocks using high energy computed tomography
- [International Atomic Energy Agency 2015](../../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md) — Guidelines on Training, Examination and Certification in Digital Industrial Radiology Testing (RT-D)
- [ISO/DIS 10360-11:2021](../../sources/i/iso-dis-10360-11-preview_iso_2021.md) — ISO/DIS 10360-11:2021 — Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the …
- [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md) — X-ray and gamma ray transmission densitometry
- [Matsuzaki et al. 2015](../../sources/m/material-dependent-xct-errors_matsuzaki_2015.md) — 幾何形状計測用X線CTにおける試料材質由来の寸法測定誤差に関する研究 [Detecting measurement error caused by object material for dimensional X-ray CT]
- [Ostrowska et al. 2024](../../sources/c/ct-voltage-selection-material-density_ostrowska_2024.md) — A New Methodology for Selecting CT Scanning Parameters Depending on the Density of Materials
- [Reuter et al. 2021](../../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md) — Simulative Untersuchung des Einflusses von Bildrauschen auf dimensionelle Messungen mit industriellen Computertomografen
- [Tan et al. 2014](../../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md) — Simulation-aided investigation of beam hardening induced errors in CT dimensional metrology
- [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md) — Investigating the influence of individual physical effects on dimensional measurement deviations using XCT simulations

## Built from

- [PROJECT.md](../../../PROJECT.md) — "Accuracy and confidence"; "Inputs" (materials of main interest)
- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topics "Penetration limits", "Photon starvation and noise statistics", "Material discrimination limits"; open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08 (stated numbers); § 3.1 (physical contributors); § 3.5 (material limits, material-class tests, detectability); § 5.1 track T01 items

<!-- referenced-by:start -->
## Referenced by

- [Data quality and limits (stage P)](../../stages/P-data-quality.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Known inconsistencies in the research record](../../about/record-inconsistencies.md)
- [Material and defect coverage](../../threads/material-and-defect-coverage.md)
- [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md)
- [Photon statistics, noise and photon starvation](photon-statistics-and-noise.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
- [X-ray physics and material limits](README.md)
<!-- referenced-by:end -->
