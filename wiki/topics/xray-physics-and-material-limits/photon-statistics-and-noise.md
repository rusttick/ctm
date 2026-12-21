[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › Photon statistics and noise

# Photon statistics, noise and photon starvation

X-ray photons arrive at random, so every detector reading carries noise that grows, relative to the signal, as fewer photons get through the part.
Behind long paths through dense material so few photons remain that readings become unreliable, and this [photon starvation](../../glossary/p.md#photon-starvation) is one of the hard limits on what CT can measure.

## In brief

- Photon counts follow Poisson statistics: the spread is the square root of the count ([quantum noise](../../glossary/q.md#quantum-noise)).
- Detectors add electronic noise; a [Poisson-Gaussian noise model](../../glossary/p.md#poisson-gaussian-noise-model) combines the two.
- For a single path, the relative error of an attenuation measurement is smallest at a transmission of about 13.5 %.
- Too few photons ("starvation") and a too-coarse [analogue-to-digital conversion](../../glossary/b.md#bit-depth) both contribute to [metal artefacts](../../glossary/m.md#metal-artefact).
- In simulation, [projection](../../glossary/p.md#projection) noise moved hole-plate dimensions by about 8 µm, less than gain correction or focal-spot blur.
- Falling [signal-to-noise ratio](../../glossary/s.md#signal-to-noise-ratio) mainly raised form deviations; sizes and distances mainly gained spread.
- Detector noise models for industrial flat panels are covered only through medical sources.

## Counting statistics

- The statistical error of a count N is √N; for a fixed path the fractional error of the attenuation measurement is smallest when μx = 2, a transmission of e⁻² ≈ 13.5 % [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md).
- The same report treats current-mode detectors, where electronic [filtering](../../glossary/f.md#filtering) sets an effective averaging time [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md).
- It lists further error sources: [dead time](../../glossary/d.md#dead-time) (paralysable and non-paralysable), [pile-up](../../glossary/p.md#pile-up), small-angle [scatter](../../glossary/s.md#scatter) and build-up, detector gain instability and fatigue.
- Energy-integrating detectors follow compound Poisson statistics, because each photon adds a signal proportional to its energy [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md).
- Projection noise in composite CT was measured and shown to be quantum (Poisson) noise, then added to simulations [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md).

## Detector noise models

- Poisson–Gaussian model: σ = √(σ_G² + I/K), photon noise plus electronic and dark noise, with K depending on gain, integration time and spectrum [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md).
  - The model does not capture the spatial [correlation](../../glossary/c.md#correlation) of real detector noise.
- A simulation study set the signal-to-noise ratio at free beam and scaled it with the square root of local intensity, without an intensity-independent term [Reuter et al. 2021](../../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md).
- [Detector cross-talk](../../glossary/d.md#detector-cross-talk) correlates noise between pixels; a follow-on paper reports that cross-talk reduced noise by about a factor of two and [resolution](../../glossary/r.md#resolution) by over 30 % [Karimi et al. 2022](../../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md).
- One 150 kV micro-CT detector was linear up to about 2000 counts; its maximum signal-to-noise ratio fell from 180 at 50 kV to 134 at 150 kV for the integration times used [Batranin 2016](../../sources/m/micro-ct-parameters-characteristics-autoabstract_batranin_2016.md). Only the author's abstract was read.
- A signal model for an energy-integrating detector includes spectrum, mass attenuation, absorbed energy, efficiency, noise and the quantisation interval of the converter [Trinh 2019](../../sources/c/ct-fuel-element-inspection-autoabstract_trinh_2019.md).
- Detector physics in general is on [X-ray detector physics](xray-detector-physics.md).

## Photon starvation

- Metal artefacts follow from transmission close to zero as well as from [beam hardening](../../glossary/b.md#beam-hardening) [Osipov et al. 2023](../../sources/m/metal-artifacts-transparency-adc-depth_osipov_2023.md). Only the abstract was read.
  - At 160 keV a deeper ADC alone did not help much; at 225 keV with a 24- or 32-bit converter, artefacts fell.
- A CIRP review covers photon starvation under the name "extinction artefacts" [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- Steel gave more noise than aluminium at the same transmission in metal–polymer assemblies, attributed to scatter [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md).
- Removing scatter raised the noise of material [grey values](../../glossary/g.md#grey-value), because the scatter had added signal [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md).
- Transmission thresholds and voltage choice are on [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md).

## Effect of noise on dimensional results

### Single effects on a hole plate

- Real and simulated scans of an aluminium [hole plate](../../glossary/h.md#hole-plate) were compared, with single effects switched on and off [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md):
  - gain (flat-field) correction about 18 µm, focal-spot blur about 16 µm, detector MTF about 10 µm, Poisson–Gaussian noise about 8 µm;
  - at 110 kV with 20.5 µm voxels; beam hardening and scatter were not in the set.

### Noise alone on 52 measurands

- A simulated titanium and aluminium test body with 30 geometry elements and 52 [measurands](../../glossary/m.md#measurand) was reconstructed at eight noise levels, 20 repeats each [Reuter et al. 2021](../../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md):
  - signal-to-noise ratio at free beam from about 1413 down to about 177;
  - form deviations ([cylindricity](../../glossary/c.md#cylindricity), [flatness](../../glossary/f.md#flatness), [roundness](../../glossary/r.md#roundness), [sphericity](../../glossary/s.md#sphericity)) grew in mean as signal-to-noise ratio fell;
  - sizes and distances mainly grew in spread;
  - titanium gave a better [contrast-to-noise ratio](../../glossary/c.md#contrast-to-noise-ratio) than aluminium at equal signal-to-noise ratio, because of its higher contrast.
- The simulation was idealised: one energy, no scatter, no blur.

### Reviews not read

- A review of the influence of noise on CT [measurement uncertainty](../../glossary/m.md#measurement-uncertainty) could not be read [Rodríguez-Sánchez et al. 2020](../../sources/n/noise-influence-xct-uncertainty-review_rodriguezsanchez_2020.md).
- How noise is measured is on [Measuring resolution and noise](../../stages/resolution-and-noise-measurement.md); [denoising](../../glossary/d.md#denoising) methods are on [Noise and resolution (stage F)](../../stages/F-noise-and-resolution.md).

## Gaps and open questions

- Noise models for industrial flat panels (electronic noise floor, lag, burn-in at high voltage) come only from medical sources and one standard's title.
- [Photon-counting detectors](../../glossary/p.md#photon-counting-detector) at high flux (pile-up, [charge sharing](../../glossary/c.md#charge-sharing)) are not covered in readable industrial sources.
- The simulated noise studies leave out spatially correlated detector noise and interactions between effects.

## See also

- [X-ray detector physics](xray-detector-physics.md) — where electronic noise and cross-talk come from.
- [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md) — transmission thresholds.
- [Material limits and measurement confidence](material-limits-and-confidence.md) — how these numbers bear on confidence.
- [Projection correction (stage B)](../../stages/B-projection-correction.md) — methods that use the noise model on raw counts.

## Sources

- [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) — Quantifying the effect of X-ray scattering for data generation in real-time defect detection
- [Batranin 2016](../../sources/m/micro-ct-parameters-characteristics-autoabstract_batranin_2016.md) — Методы и средства контроля основных параметров и характеристик рентгеновских томографов высокого разрешения
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [Karimi et al. 2022](../../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md) — Spatial Resolution and Cross-Talk with a Flat Panel
- [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md) — X-ray and gamma ray transmission densitometry
- [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) — Performance of a focused 2D anti-scatter grid for industrial X-ray computed tomography
- [Osipov et al. 2023](../../sources/m/metal-artifacts-transparency-adc-depth_osipov_2023.md) — The Nature of Metal Artifacts in X-ray Computed Tomography and Their Reduction by Optimization of Tomography Systems Parameters
- [Reuter et al. 2021](../../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md) — Simulative Untersuchung des Einflusses von Bildrauschen auf dimensionelle Messungen mit industriellen Computertomografen
- [Rodríguez-Sánchez et al. 2020](../../sources/n/noise-influence-xct-uncertainty-review_rodriguezsanchez_2020.md) — Review of the influence of noise in X-ray computed tomography measurement uncertainty
- [Trinh 2019](../../sources/c/ct-fuel-element-inspection-autoabstract_trinh_2019.md) — Разработка системы комплексного контроля параметров тепловыделяющих элементов для ядерных реакторов методом компьютерной томографии
- [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md) — Optimisation du procédé de tomographie X appliqué à la détection des défauts dans les matériaux composites
- [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md) — Investigating the influence of individual physical effects on dimensional measurement deviations using XCT simulations

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topic "Photon starvation and noise statistics"; language-sweep addition "Noise"; gaps; terminology
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08 (stated numbers); § 3.1 (noise and physical effects as contributors); § 4 tracks T01, T03, T08; § 5.1 track T08 item

<!-- referenced-by:start -->
## Referenced by

- [Data quality and limits (stage P)](../../stages/P-data-quality.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: Q](../../glossary/q.md)
- [Glossary: S](../../glossary/s.md)
- [Material limits and measurement confidence](material-limits-and-confidence.md)
- [Measuring resolution and noise](../../stages/resolution-and-noise-measurement.md)
- [Noise and resolution (stage F)](../../stages/F-noise-and-resolution.md)
- [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md)
- [Projection correction (stage B)](../../stages/B-projection-correction.md)
- [Simulation tools for X-ray physics](xray-simulation-tools.md)
- [Topics](../README.md)
- [X-ray detector physics](xray-detector-physics.md)
- [X-ray physics and material limits](README.md)
<!-- referenced-by:end -->
