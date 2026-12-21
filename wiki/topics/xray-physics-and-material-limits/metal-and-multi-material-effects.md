[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › Metal and multi-material effects

# Metal and multi-material effects

When a part combines a dense metal with a light material, the metal hardens and scatters the beam and almost blocks it along some paths, so the light material next to it is imaged badly.
The sources describe the physics behind these [metal artefacts](../../glossary/m.md#metal-artefact) and how strongly they degrade measurements of polymer or aluminium features near steel, titanium or tungsten.

## In brief

- Metal artefacts come from [beam hardening](../../glossary/b.md#beam-hardening), [scatter](../../glossary/s.md#scatter) and [photon starvation](../../glossary/p.md#photon-starvation) together, not from beam hardening alone.
- Streaks form between metal inserts; their pattern follows the boundary shape of the metal.
- Steel near polymer degraded polymer features more than aluminium did; low-density polymers suffered most.
- At equal [relative transmission](../../glossary/r.md#relative-transmission), steel gave more noise than aluminium, which the authors attribute to scatter.
- [Form error](../../glossary/f.md#form-error) and areal texture parameter Sz were the most sensitive [measurands](../../glossary/m.md#measurand); diameters and distances were more robust.
- A copper [prefilter](../../glossary/p.md#prefilter) removed most streaks around titanium pins in polymer but clearly lowered [contrast-to-noise ratio](../../glossary/c.md#contrast-to-noise-ratio).
- [Phase contrast](../../glossary/p.md#phase-contrast) imaging showed the least streaking in one comparison, at lower [resolution](../../glossary/r.md#resolution).

## Where metal artefacts come from

- With a [polychromatic](../../glossary/p.md#polychromatic) beam the mean energy rises along the path through metal; reconstruction turns the resulting inconsistency into bright and dark streaks and cupping [Glinz et al. 2022](../../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md).
- When a metal's attenuation varies with energy over a narrow spectrum, the data are no longer the Radon transform of any image; the streaks are fixed by the geometry of the metal's boundary [Park et al. 2014](../../sources/m/metal-artifacts-characterization_park_2014.md).
  - Streaks appear only for some shapes; a sufficient condition for their absence is given.
  - The analysis ignores noise, scatter and starvation.
- Metal artefacts are also a consequence of transmission close to zero ("radioscopic transparency"), not only of beam hardening [Osipov et al. 2023](../../sources/m/metal-artifacts-transparency-adc-depth_osipov_2023.md). Only the abstract was read.
  - In a parallel-beam simulation, raising the detector's [ADC bit depth](../../glossary/b.md#bit-depth) alone at 160 keV did not reduce artefacts much; 225 keV together with 24- or 32-bit conversion did.
- At 450 kV Compton scatter in cobalt–chromium and nickel-alloy parts caused [cupping](../../glossary/c.md#cupping), streaks and edge blur; removing scatter made the remaining cupping more visible [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md).
- Correction by [metal artefact reduction](../../glossary/m.md#metal-artefact-reduction) belongs to [Volume artefact correction (stage E)](../../stages/E-volume-artefact-correction.md).

## Metal next to polymer: measured effects

### Material density and amount

- One PETG base was scanned without metal, with steel screws, with 3.85 mm aluminium plates, or with 2 mm steel plates, on two CT systems [Gallardo et al. 2024](../../sources/m/metal-polymer-material-density-xct_gallardo_2024.md).
  - Measurands were four precision spheres of polymers from 0.87 to 2.16 g/cm³, plus printed ramps.
  - Steel plates caused strong noise and artefacts, and the ramps could not be extracted; aluminium had less influence.
  - Lower-density polymers were more affected; the density difference to the metal is the stated reason.
  - Form error and Sz were most affected; diameters, distances, Sa and Sq were more stable.
  - CT expanded [uncertainty](../../glossary/u.md#uncertainty) was 12–13 µm for diameters and distances and 6–7 µm for form error.

### Relative transmission as an indicator

- A follow-on study used relative transmission I/I0, computed from attenuation tables, a spectrum model and the [penetration length](../../glossary/p.md#penetration-length), to predict CT quality [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md).
  - Hollow aluminium or steel cylinders around polyamide features were sized to give I/I0 of 0.08, 0.16, 0.24 and 0.48.
  - Higher I/I0 gave better contrast-to-noise ratio and smaller deviations, in simulation and experiment.
  - Near the threshold I/I0 ≈ 0.16, taken from an earlier study, deviations were up to about 3 times larger than at about 33 % more transmission.
  - Steel produced more noise than aluminium at the same I/I0, attributed to scatter; equal transmission did not mean equal quality.
- The threshold and its material dependence are discussed on [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md).

### Titanium pins in polyamide

- Four 1 mm Ti6Al4V pins in a PA12 block were scanned at 100 kV without a filter and at 150 kV with 0.5 mm copper [Glinz et al. 2022](../../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md):
  - without the filter, severe streaks appeared between the pins;
  - with copper, a streak index came close to that of the reference without pins, but contrast-to-noise ratio fell clearly;
  - artefacts close to the metal surface were not removed by a software correction.

## Steel in aluminium: riveted joints

- Steel self-piercing rivets in 1.5 mm aluminium sheet were scanned 12 times at a constant 43.5 W, from 70 to 290 kV, with filters from 0.5 mm copper to 1 mm copper plus 0.5 mm tin [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md).
  - 250–290 kV with heavier filtration gave the fewest artefacts; the gap between the sheets became visible only at higher voltage.
  - A [photon-counting detector](../../glossary/p.md#photon-counting-detector) scan at 160 kV gave better quality than the whole series.
  - The authors conclude that laboratory CT does not yet meet in-line testing needs for such joints.
- Power and spot size are linked in these tubes; see [Focal spot, geometric unsharpness and source stability](focal-spot-and-source-stability.md).

## Dense particles in a light matrix

- In fuel-element simulants, lead particles below 100 µm in aluminium-alloy tubes were visible, and artefacts from lead did not prevent separating the particles [Trinh 2019](../../sources/c/ct-fuel-element-inspection-autoabstract_trinh_2019.md). Only the author's abstract of the thesis was read.

## A reference object for multi-material errors

- A calibrated aluminium–titanium hole cube serves as a benchmark for [beam-hardening corrections](../../glossary/b.md#beam-hardening-correction) on dimensional measurands [Reiter et al. 2019](../../sources/b/beam-hardening-multi-material-reference_reiter_2018.md).
  - An [empirical cupping correction](../../glossary/e.md#empirical-cupping-correction) cut extreme multi-material length errors by more than a factor of 4.
  - Aluminium and titanium are a moderate pair; steel–plastic and tungsten–plastic were not covered.
- More [reference objects](../../glossary/r.md#reference-object) are on [Artefacts for material influence and multi-material parts](../reference-objects/material-influence-artefacts.md).

## Phase contrast in laboratory sources

- Edge enhancement from propagation-based [phase contrast](../../glossary/p.md#phase-contrast) is visible in ordinary attenuation micro-CT [Glinz et al. 2022](../../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md).
- The same study compared [grating interferometry](../../glossary/g.md#grating-interferometry) (Talbot–Lau) phase-contrast CT at 50 kV: it had the least streaking without correction, at lower resolution from a larger source; minimum transmission through titanium was about 7.5 %.
- A methods primer covers absorption and phase contrast modes; it was not read [Withers et al. 2021](../../sources/x/xray-computed-tomography-primer_withers_2021.md).
- Further leads (work from VUT and KIT, both 2016, and a study of beam hardening in grating interferometry) are named but were not recorded as sources.
- What the edge fringes do to [surface determination](../../glossary/s.md#surface-determination) is on [Phase-contrast edge effects](../../stages/phase-contrast-edge-effects.md).

## Gaps and open questions

- Each study covers one assembly design and one or two metals; heavy metals with plastics are not covered.
- Whether the I/I0 threshold holds across metals is open; one study shows that it does not give equal quality.
- How large scatter is beside beam hardening in these assemblies is not separated in measured data.

## See also

- [Beam hardening: physics and artefacts](beam-hardening-physics.md) — the physics behind the streaks.
- [Multi-material interfaces](../../stages/multi-material-interfaces.md) — finding surfaces where two materials meet.
- [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md) — choosing voltage and filter for dense parts.
- [Defects by material and process](../defects-by-material-and-process/README.md) — which defects must be seen in which materials.

## Sources

- [Gallardo et al. 2024](../../sources/m/metal-polymer-material-density-xct_gallardo_2024.md) — On the effect of material density in dimensional evaluations by X-ray computed tomography of metal-polymer multi-material parts
- [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [Glinz et al. 2022](../../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md) — Metal Artifacts in Attenuation and Phase Contrast X-Ray Microcomputed Tomography: A Comparative Study
- [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) — Performance of a focused 2D anti-scatter grid for industrial X-ray computed tomography
- [Osipov et al. 2023](../../sources/m/metal-artifacts-transparency-adc-depth_osipov_2023.md) — The Nature of Metal Artifacts in X-ray Computed Tomography and Their Reduction by Optimization of Tomography Systems Parameters
- [Park et al. 2014](../../sources/m/metal-artifacts-characterization_park_2014.md) — Characterization of Metal Artifacts in X-ray Computed Tomography
- [Reiter et al. 2019](../../sources/b/beam-hardening-multi-material-reference_reiter_2018.md) — Case study of empirical beam hardening correction methods for dimensional X-ray computed tomography using a dedicated multi-material reference standard
- [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md) — Challenges in non-destructive X-ray CT testing of riveted joints in the automotive industry
- [Trinh 2019](../../sources/c/ct-fuel-element-inspection-autoabstract_trinh_2019.md) — Разработка системы комплексного контроля параметров тепловыделяющих элементов для ядерных реакторов методом компьютерной томографии
- [Withers et al. 2021](../../sources/x/xray-computed-tomography-primer_withers_2021.md) — X-ray computed tomography

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topic "Beam hardening, metal and multi-material effects"; snowball additions "Metal / multi-material"; proposed new areas (phase-contrast leads); open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08; § 4 tracks T02 (phase-contrast leads) and T03; § 5.1 track T02 item

<!-- referenced-by:start -->
## Referenced by

- [Artefacts for material influence and multi-material parts](../reference-objects/material-influence-artefacts.md)
- [Beam hardening: physics and artefacts](beam-hardening-physics.md)
- [Glass, ceramic and coating defects](../defects-by-material-and-process/glass-ceramic-and-coating-defects.md)
- [Glossary: G](../../glossary/g.md)
- [Material and defect coverage](../../threads/material-and-defect-coverage.md)
- [Multi-material interfaces](../../stages/multi-material-interfaces.md)
- [Phase-contrast edge effects](../../stages/phase-contrast-edge-effects.md)
- [Powder metallurgy and sintering defects](../defects-by-material-and-process/powder-metallurgy-and-sintering-defects.md)
- [Reference objects for high-energy CT and dense parts](../reference-objects/high-energy-and-dense-part-artefacts.md)
- [Surface determination (stage I)](../../stages/I-surface-determination.md)
- [Volume artefact correction (stage E)](../../stages/E-volume-artefact-correction.md)
- [X-ray physics and material limits](README.md)
<!-- referenced-by:end -->
