[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › Focal spot and source stability

# Focal spot, geometric unsharpness and source stability

X-rays come from a small area of the tube target, the [focal spot](../../glossary/f.md#focal-spot), and because it is not a point every edge in a [projection](../../glossary/p.md#projection) is blurred by a [penumbra](../../glossary/g.md#geometric-unsharpness) that grows with magnification.
The spot's size grows with tube power, it can carry a faint halo of [off-focal radiation](../../glossary/o.md#off-focal-radiation), and it moves as the tube warms up, so the source sets limits on both sharpness and geometric stability.

## In brief

- Spot size and tube power are coupled: as a rule of thumb about 1 µm of spot per watt in [microfocus tubes](../../glossary/m.md#microfocus-tube).
- The penumbra from a spot of size F is negligible only when F < P/(M − 1), with P the pixel size and M the [magnification](../../glossary/g.md#geometric-magnification).
- Total unsharpness combines geometric and detector parts; one standard model adds their squares.
- A real spot is not a simple disk: a sharp core plus a wide, faint off-focal component fitted the edges of one micro-focus system.
- In simulation, focal-spot blur moved hole-plate dimensions by about 16 µm, the second-largest single effect.
- Heating moves the spot and the manipulator during a scan ([thermal drift](../../glossary/t.md#thermal-drift)); target wear changes output and spot shape.
- How the spot is measured is on [Measuring the focal spot](focal-spot-measurement.md).

## Spot size and tube power

- Spot classes, as one project lists them: macro ≥ 1 mm, mini 0.1–1 mm, micro 1–100 µm, nano < 1 µm [Ewert et al. 2021](../../sources/f/focal-spot-structured-targets_ewert_2021.md).
- The anode's power-density limit couples spot size and power; a rule of thumb is about 1 W per µm of spot diameter [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md).
  - The paper's tube ran at 43.5 W with a nominal 43.47 µm spot.
  - Excessive power density damages the anode, adding spectral [filtering](../../glossary/f.md#filtering) and distorting the spot.
- The same rule of thumb, spot size in µm about equal to power in W, appears in a comparison of 225–320 kV tubes [Illerhaus & Onel 2014](../../sources/t/tube-current-voltage-ct-comparison_illerhaus_2014.md):
  - spot size depends on both voltage and current and was measured separately in the horizontal and vertical directions;
  - for CT with a vertical rotation axis the horizontal size matters most.
- One study assumed about 1 µm per W (14.6 W, 14.6 µm expected) [Kueh et al. 2016](../../sources/p/penumbra-focal-spot-mixture-model_kueh_2016.md).
- In a transmission target, lateral electron diffusion sets the spot once the electron beam is a few micrometres wide; thicker targets give larger spots, and higher voltage can reduce the spot somewhat [Niu et al. 2019](../../sources/e/electron-beam-transmission-target-microfocus_niu_2019.md).
- The spot is set by the electron-beam diameter and electron–target interactions [Bircher et al. 2022](../../sources/f/focal-spot-circular-edge-traceable_bircher_2022.md).

## Geometric unsharpness

- No spot-induced blur occurs when F < P/(M − 1) (F spot size, P pixel size, M magnification) [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md).
- Total unsharpness combines detector and geometric parts as u_total² = u_detector² + u_geometry² [International Atomic Energy Agency 2015](../../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md).
- Radiography standards limit total image unsharpness measured with [duplex-wire indicators](../../glossary/d.md#duplex-wire-iqi), which is why spot size matters to users [Ewert et al. 2022b](../../sources/f/focal-spot-standard-drafts-nanoxspot_ewert_2022.md).
- The focal-spot standards state that image quality depends on the size and two-dimensional intensity distribution of the spot as seen from the detector [ISO 32543](../../sources/i/iso-32543-focal-spot-series_iso_2026.md).
- Irregular spots blur anisotropically [Bircher et al. 2022](../../sources/f/focal-spot-circular-edge-traceable_bircher_2022.md).
- On a 450 kV system with a flat panel, changing the spot from 0.4 to 1.0 mm changed the MTF by only about 5 %, because [detector cross-talk](../../glossary/d.md#detector-cross-talk) dominated [Karimi et al. 2022](../../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md).
- On a 150 kV micro-CT, minimum projection unsharpness was 78 µm at magnification 2.8 [Batranin 2016](../../sources/m/micro-ct-parameters-characteristics-autoabstract_batranin_2016.md). Only the author's abstract was read.

## Off-focal radiation

- Off-focal (extra-focal) radiation is produced outside the primary spot of micro-focus tubes [Flay et al. 2020](../../sources/o/off-focal-radiation-dimensional-ct_flay_2020.md).
- Edge profiles of a micro-focus reflection-target system were fitted by a small Gaussian spot plus a larger uniform spot [Kueh et al. 2016](../../sources/p/penumbra-focal-spot-mixture-model_kueh_2016.md):
  - the uniform part did not scale with power, and a thin copper [prefilter](../../glossary/p.md#prefilter) suppressed it;
  - it was attributed to low-energy X-rays scattered inside the source housing and emitted through the window.
- That paper, on the effect of off-focal radiation on dimensional measurements, was not readable, nor was the thesis behind it [Flay 2016](../../sources/x/xray-tube-factors-dimensional-ct_flay_2016.md).

## Effect on dimensional results

- In simulation of an aluminium [hole plate](../../glossary/h.md#hole-plate), focal-spot blur (as a Gaussian kernel) caused about 16 µm of deviation, after gain correction at about 18 µm [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md).
- Knowing the spot shape allows deblurring: after [deconvolution](../../glossary/d.md#deconvolution) with an estimated spot, duplex-wire dips rose by 4 to 23 percentage points [Leblanc et al. 2026](../../sources/f/focal-spot-shape-tungsten-sphere_leblanc_2026.md).
- Combined focal-spot and detector unsharpness is one of the effects to characterise when building a simulated replica of a real system [Reuter et al. 2023](../../sources/c/ctsimu2-realistic-simulation_reuter_2023.md).

## Drift and warm-up

- Cabinet heating and changing ambient conditions move the spot and distort the manipulator, shifting projections and distorting the volume [de Oliveira et al. 2014](../../sources/t/thermal-drift-geometric-errors-ct_deoliveira_2014.md). Only the abstract was read.
- A CIRP review covers spot drift after warm-up and the [heel effect](../../glossary/h.md#heel-effect) [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- Drift also comes from target wear and electron optics [Bircher et al. 2022](../../sources/f/focal-spot-circular-edge-traceable_bircher_2022.md).
- Spot size, shape and drift depend on target current and voltage; drift is one of the radiation-class error sources in a four-class scheme (radiation, mechanical, detection, software) [Batranin 2016](../../sources/m/micro-ct-parameters-characteristics-autoabstract_batranin_2016.md).
- Spot drift between two scans can misalign projections in a two-scan [scatter](../../glossary/s.md#scatter) method [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md).
- The thesis on tube factors simulated spot drift and its effect on a reconstructed sphere; it was not read [Flay 2016](../../sources/x/xray-tube-factors-dimensional-ct_flay_2016.md).
- Correcting drift is on [Geometry calibration (stage C)](../../stages/C-geometry-calibration.md) and [Projection correction (stage B)](../../stages/B-projection-correction.md).

## Target wear

- Thermal cycling roughens reflection anodes and lowers output; see [X-ray tubes and spectrum models](xray-tubes-and-spectrum-models.md) [Siller et al. 2021](../../sources/a/anode-surface-morphology-xray-output_siller_2021.md).
- Wear of transmission targets is only noted in two sources [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md) [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).

## Gaps and open questions

- The heel effect of industrial reflection targets is barely quantified.
- Wear of transmission targets has no measured data in the research.
- The main sources on off-focal radiation and tube factors in dimensional CT were not readable.

## See also

- [Measuring the focal spot](focal-spot-measurement.md) — standards and methods for measuring the spot.
- [X-ray detector physics](xray-detector-physics.md) — the detector's share of blur.
- [Objects for resolution, image quality and the focal spot](../reference-objects/resolution-and-image-quality-objects.md) — test bodies for focal spot and drift.
- [Noise and resolution (stage F)](../../stages/F-noise-and-resolution.md) — measuring and correcting blur in the volume.

## Sources

- [Batranin 2016](../../sources/m/micro-ct-parameters-characteristics-autoabstract_batranin_2016.md) — Методы и средства контроля основных параметров и характеристик рентгеновских томографов высокого разрешения
- [Bircher et al. 2022](../../sources/f/focal-spot-circular-edge-traceable_bircher_2022.md) — Traceable x-ray focal spot reconstruction by circular edge analysis: from sub-microfocus to mesofocus
- [de Oliveira et al. 2014](../../sources/t/thermal-drift-geometric-errors-ct_deoliveira_2014.md) — Characterization and Correction of Geometric Errors Induced by Thermal Drift in CT Measurements
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Ewert et al. 2021](../../sources/f/focal-spot-structured-targets_ewert_2021.md) — Schnelle Messung und tomographische Rekonstruktion von Brennflecken < 5 µm durch Aufnahmen strukturierter Prüfkörper
- [Ewert et al. 2022b](../../sources/f/focal-spot-standard-drafts-nanoxspot_ewert_2022.md) — EMPIR-Projekt NanoXSpot: Neue Normentwürfe für die Brennfleckmessung an Röntgenröhren im Makro-, Mikro- und Nanometerbereich für Hersteller und Anwender
- [Flay 2016](../../sources/x/xray-tube-factors-dimensional-ct_flay_2016.md) — An investigation of the factors associated with the X-ray tube and their influence on dimensional measurement in micro-focus cone-beam industrial X-ray computed …
- [Flay et al. 2020](../../sources/o/off-focal-radiation-dimensional-ct_flay_2020.md) — Effects of off-focal radiation on dimensional measurements in industrial cone-beam micro-focus X-ray computed tomography systems
- [Illerhaus & Onel 2014](../../sources/t/tube-current-voltage-ct-comparison_illerhaus_2014.md) — Mehr Strom oder mehr Spannung, ein Vergleich dreier Röntgenröhren in der CT. DGZfP-Jahrestagung 2014, Potsdam, Di.1.A.1
- [International Atomic Energy Agency 2015](../../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md) — Guidelines on Training, Examination and Certification in Digital Industrial Radiology Testing (RT-D)
- [ISO 32543-1:2024](../../sources/i/iso-32543-focal-spot-series_iso_2026.md) — ISO 32543-1:2024 — EN ISO 32543-1:2025 Non-destructive testing — Characteristics of focal spots in industrial X-ray systems — Part 1: Pinhole camera radiographic method; …
- [Karimi et al. 2022](../../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md) — Spatial Resolution and Cross-Talk with a Flat Panel
- [Kueh et al. 2016](../../sources/p/penumbra-focal-spot-mixture-model_kueh_2016.md) — Modelling the penumbra in Computed Tomography
- [Leblanc et al. 2026](../../sources/f/focal-spot-shape-tungsten-sphere_leblanc_2026.md) — Focal spot shape estimation of computed X-ray radiography devices using multiple regions of interest on a single image of a tungsten sphere
- [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) — Performance of a focused 2D anti-scatter grid for industrial X-ray computed tomography
- [Niu et al. 2019](../../sources/e/electron-beam-transmission-target-microfocus_niu_2019.md) — 聚焦电子束对透射式微焦点X射线源的影响
- [Reuter et al. 2023](../../sources/c/ctsimu2-realistic-simulation_reuter_2023.md) — Introduction to "Realistic Simulation of real CT systems with a basic-qualified Simulation Software — CTSimU2"
- [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md) — Challenges in non-destructive X-ray CT testing of riveted joints in the automotive industry
- [Siller et al. 2021](../../sources/a/anode-surface-morphology-xray-output_siller_2021.md) — Geometrical model for calculating the effect of surface morphology on total x-ray output of medical x-ray tubes
- [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md) — Investigating the influence of individual physical effects on dimensional measurement deviations using XCT simulations

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topic "Focal spot, drift, off-focal radiation, target ageing" (scope addition, with the cross-area Dewulf note); L2 "Detectors, focal spot and unsharpness"; gaps; terminology
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08; § 4 tracks T01 and T03 and the stage table (row F); § 5.1 track T01 items
- [AREAS.md](../../../AREAS.md) — P0-08 scope additions (X-ray source stability)

<!-- referenced-by:start -->
## Referenced by

- [Geometry calibration (stage C)](../../stages/C-geometry-calibration.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: O](../../glossary/o.md)
- [Measuring the focal spot](focal-spot-measurement.md)
- [Metal and multi-material effects](metal-and-multi-material-effects.md)
- [Noise and resolution (stage F)](../../stages/F-noise-and-resolution.md)
- [Phase-contrast edge effects](../../stages/phase-contrast-edge-effects.md)
- [X-ray detector physics](xray-detector-physics.md)
- [X-ray physics and material limits](README.md)
- [X-ray tubes and spectrum models](xray-tubes-and-spectrum-models.md)
<!-- referenced-by:end -->
