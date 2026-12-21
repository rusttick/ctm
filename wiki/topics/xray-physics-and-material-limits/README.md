[Home](../../README.md) › [Topics](../README.md) › X-ray physics and material limits

# X-ray physics and material limits

The physics of how X-rays are made, weakened in matter, scattered and detected decides what a CT scan can and cannot measure in a given material and thickness.
These pages explain that physics for newcomers and collect what the research holds on its limits; the correction and measurement methods sit on the stage pages.

## In brief

- X-rays are weakened by absorption and [scatter](../../glossary/s.md#scatter); how much depends on energy, the elements present and density, and public tables give the values.
- A tube beam holds many energies, so the low ones are absorbed first; this [beam hardening](../../glossary/b.md#beam-hardening) causes [cupping](../../glossary/c.md#cupping) and streaks, worst with metal next to light material.
- Scatter from the part and from inside the detector adds a smooth false signal that can exceed the direct one in dense parts.
- Behind long paths through dense material few photons remain; noise rises and [photon starvation](../../glossary/p.md#photon-starvation) sets a hard limit.
- The [focal spot](../../glossary/f.md#focal-spot) and the detector blur every edge; the spot grows with power and drifts as the tube warms.
- Stated limits include voltage per thickness, penetrable thickness per voltage and transmission thresholds; for thick steel, MeV accelerators take over.
- Measuring at two or more energies can tell materials apart; at MeV energies the elements look alike and only coarse separation is possible.
- No source turns material and thickness into a confidence value for each result.

## Pages

- [X-ray attenuation and interaction data](xray-attenuation-and-interactions.md) — absorption and scatter processes, the public attenuation tables and their accuracy.
- [X-ray tubes and spectrum models](xray-tubes-and-spectrum-models.md) — how tubes make their spectrum, target ageing, and the spectrum models and tools.
- [Estimating the effective spectrum from tube data and transmission measurements](spectrum-estimation-from-transmission.md) — fitting the effective spectrum of tube and detector to measured data, and the accuracy needed.
- [Beam hardening: physics and artefacts](beam-hardening-physics.md) — why [polychromatic](../../glossary/p.md#polychromatic) data are nonlinear, the artefacts, and where streaks form.
- [Metal and multi-material effects](metal-and-multi-material-effects.md) — metal next to polymer or aluminium, measured effects, and [phase contrast](../../glossary/p.md#phase-contrast) in laboratory sources.
- [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md) — voltage charts, penetrable thickness, density rules, filter examples and transmission thresholds.
- [Photon statistics, noise and photon starvation](photon-statistics-and-noise.md) — counting statistics, detector noise, starvation and the effect of noise on dimensions.
- [Scatter physics](scatter-physics.md) — where scatter comes from, how large it is, and what geometry and hardware change.
- [X-ray detector physics](xray-detector-physics.md) — flat panels, efficiency, glare, cross-talk, detector metrics, lag and digitisation.
- [Focal spot, geometric unsharpness and source stability](focal-spot-and-source-stability.md) — spot size and power, [geometric unsharpness](../../glossary/g.md#geometric-unsharpness), [off-focal radiation](../../glossary/o.md#off-focal-radiation), drift and target wear.
- [Measuring the focal spot](focal-spot-measurement.md) — standards and methods for measuring spots, from nanometres to [linear accelerators](../../glossary/l.md#linear-accelerator).
- [High-energy (MeV) CT](high-energy-mev-ct.md) — linear-accelerator CT of thick steel: physics, scatter, detectors and spots.
- [Material discrimination, dual energy and photon counting](material-discrimination-and-spectral-detection.md) — dual energy, [photon-counting detectors](../../glossary/p.md#photon-counting-detector) and the limits of telling materials apart.
- [Simulation tools for X-ray physics](xray-simulation-tools.md) — Monte Carlo and deterministic simulators, replicas of real systems, and their licences.
- [Material limits and measurement confidence](material-limits-and-confidence.md) — what the research holds on making confidence scale with material and thickness.

## How this bears on the pipeline

- [stage A (scan planning)](../../stages/A-scan-planning.md) — voltage, filter and pose are chosen from penetration limits, transmission thresholds and spectrum tools.
- [stage B (projection correction)](../../stages/B-projection-correction.md) — detector noise, glare, lag, scatter and the effective spectrum enter [projection](../../glossary/p.md#projection) correction.
- [stage C (geometry calibration)](../../stages/C-geometry-calibration.md) — focal-spot drift and [thermal drift](../../glossary/t.md#thermal-drift) move the geometry during a scan.
- [stage E (volume artefact correction)](../../stages/E-volume-artefact-correction.md) — beam hardening, scatter and metal effects are what volume artefact correction removes.
- [stage F (noise and resolution)](../../stages/F-noise-and-resolution.md) — noise statistics, focal-spot blur and detector blur set noise and [resolution](../../glossary/r.md#resolution).
- [stage I (surface determination)](../../stages/I-surface-determination.md) — beam hardening and phase-contrast fringes shift the edges that [surface determination](../../glossary/s.md#surface-determination) finds.
- [stage J (segmentation)](../../stages/J-segmentation.md) — material discrimination by energy limits what [segmentation](../../glossary/s.md#segmentation) by material can do.
- [stage O (defects, voids and fill)](../../stages/O-defects-voids-fill.md) — scatter and starvation change the detectability of [defects](../../glossary/d.md#defect).
- [stage P (data quality and limits)](../../stages/P-data-quality.md) — starvation, scatter and glare are the physical limits that data-quality indicators must flag.
- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — the physical effects are contributors to [uncertainty](../../glossary/u.md#uncertainty), isolated in simulation.

## Open questions across the subject

- How far radiographic voltage-versus-thickness rules carry over to CT, where each projection angle has a different chord length.
- Whether a transmission threshold such as I/I0 ≈ 0.16 is independent of material; one study shows equal transmission gives unequal quality.
- How large detector scatter and glare are beside object scatter at 200–450 kV.
- Which uncertainty to attach to attenuation data in the 20–600 keV range.
- Missing data: tabulated [scatter-to-primary ratios](../../glossary/s.md#scatter-to-primary-ratio), [detector lag](../../glossary/d.md#detector-lag) and burn-in at high voltage, [heel effect](../../glossary/h.md#heel-effect) of industrial targets, target wear, composition and density of real materials.
- Photon-counting detector limits at high flux, and high-energy detector efficiency beyond simulation.

<details>
<summary>Terms in other languages</summary>

- German:
  - Strahlaufhärtung — beam hardening; Vorfilter — prefilter; Röhrenspannung — tube voltage
  - Durchstrahlung — penetration; durchstrahlbare Wandstärke — penetrable wall thickness; Aufnahmegrenzen
  - Streustrahlung — scatter; Luftstreuung — air scatter; detektorinhärente Streuung — detector-inherent scatter
  - Hinterleuchten — detector glare (back-illumination); Nachleuchten — afterglow
  - kohärente / inkohärente Streuung — coherent / incoherent scattering; Detektoreffizienz — detector efficiency
  - Brennfleck — focal spot; Brennfleckrekonstruktion — focal-spot reconstruction; Lochkantenmethode — hole-edge method
  - Lochkamera — pinhole camera; Kantenmethode — edge method; Kantenunschärfe — edge unsharpness; Siemensstern — Siemens star
  - Strichgruppen- / Liniengruppen-Testkörper — line-group gauge; Doppeldraht-Bildgüteprüfkörper — duplex-wire IQI; Basisortsauflösung — basic spatial resolution
  - Bildrauschen — image noise; Schrotrauschen — shot noise; Signalverlust — signal loss
- French:
  - durcissement de faisceau — beam hardening
  - rayonnement diffusé, rayonnement secondaire — scattered (secondary) radiation; rétrodiffusion — backscatter
  - tache focale — focal spot; détecteur à reprise d'image — lens-coupled detector
  - fond de diffusion interne, voile — internal scatter background, veil
- Russian:
  - ужесточение спектра / пучка — beam hardening; рассеянное излучение — scattered radiation; фокусное пятно — focal spot
  - разрядность АЦП — ADC bit depth; диапазон линейности детектора — detector linearity range
  - разделение заряда — charge sharing; счёт фотонов — photon counting; наложение событий — pile-up
  - массовая толщина — mass thickness; псевдомонохроматическое излучение — pseudo-monochromatic beam
  - метод дуальных энергий — dual-energy method; эффективный атомный номер — effective atomic number
  - нерезкость — unsharpness; базовое пространственное разрешение — basic spatial resolution
- Chinese:
  - 射线硬化, 射束硬化 — beam hardening; 散射, 散射校正 — scatter, scatter correction
  - 焦点尺寸, 焦斑 — focal-spot size, focal spot; 电子直线加速器 — electron linear accelerator
  - 三明治法, 叠片法 — sandwich (laminated-sheet) method; 狭缝平移扫描法 — slit translation scanning
  - 透射靶 — transmission target; 横向扩散 — lateral diffusion; 电子穿透深度 — electron penetration depth
- Japanese:
  - 線質硬化 — beam hardening; 散乱線 — scattered radiation; 焦点寸法 — focal-spot size
  - 空間分解能 — spatial resolution; コントラスト — contrast; 鋳造欠陥 — casting defects
- Korean:
  - 산란 보정 — scatter correction; 초점 크기 — focal-spot size
  - 섬광체 두께 — scintillator thickness; 반사체 반사율 — reflector reflectance
- Spanish: endurecimiento del haz — beam hardening
- Italian: indurimento del fascio — beam hardening
- Malay: pengerasan alang — beam hardening

</details>

## See also

- [CT standards and performance verification](../ct-standards-and-verification/README.md) — image-quality tests and acceptance tests that rest on this physics.
- [Reference objects and calibration artefacts](../reference-objects/README.md) — test bodies for focal spot, penetration and multi-material errors.
- [Defects by material and process](../defects-by-material-and-process/README.md) — which defects in which materials CT must find.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — the uncertainty frameworks the physical contributors feed.
- [CT data formats and metadata](../ct-data-formats/README.md) — where spectrum, filter and detector settings are recorded.

## Sources

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 overview (scope, topics, gaps, open questions, terminology)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08; § 3.1, 3.4, 3.5, 3.6, 3.9; § 4 tracks T01, T02, T03, T07, T08, T09 and the stage table; § 5.1 items of P0-08; § 5.2; § 6.2 (filter, resolution)
- [AREAS.md](../../../AREAS.md) — P0-08 scope note and scope additions; proposed areas P0-15 and P0-16
- [PROJECT.md](../../../PROJECT.md) — "Accuracy and confidence"
