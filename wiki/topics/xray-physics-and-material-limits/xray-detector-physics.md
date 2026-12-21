[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › X-ray detector physics

# X-ray detector physics

Most industrial CT systems record [projections](../../glossary/p.md#projection) with a [flat-panel detector](../../glossary/f.md#flat-panel-detector), in which a [scintillator](../../glossary/s.md#scintillator) turns X-rays into light that an array of photodiodes reads out.
How efficiently it absorbs each energy, how far signal spreads between pixels, how it lags and how much noise it adds all set limits on contrast, sharpness and the validity of the attenuation law.

## In brief

- A flat panel absorbs only part of the X-rays; its [quantum detection efficiency](../../glossary/q.md#quantum-detection-efficiency) falls with energy, and panels become increasingly transparent above about 200 kV.
- Light and X-rays spread inside the detector: a short-range blur sets [resolution](../../glossary/r.md#resolution), a long-range component ([veiling glare](../../glossary/v.md#veiling-glare)) adds a smooth background.
- Glare violates the [Beer-Lambert law](../../glossary/b.md#beer-lambert-law) in the data; in one study it caused errors of up to 14 % in projected mass.
- Pixel-to-pixel [detector cross-talk](../../glossary/d.md#detector-cross-talk) dominated the measured resolution of a 450 kV system, more than the [focal spot](../../glossary/f.md#focal-spot).
- Detector quality is described by a chain of measures: signal transfer, [modulation transfer function](../../glossary/m.md#modulation-transfer-function), [noise power spectrum](../../glossary/n.md#noise-power-spectrum) and [detective quantum efficiency](../../glossary/d.md#detective-quantum-efficiency).
- [Detector lag](../../glossary/d.md#detector-lag) of a few percent causes ghosting; lag, afterglow and burn-in at high voltage are not covered by readable industrial sources.
- Radiography standards rate detectors by [basic spatial resolution](../../glossary/b.md#basic-spatial-resolution) and [normalised signal-to-noise ratio](../../glossary/n.md#normalised-signal-to-noise-ratio).

## Detector types

- Radiography distinguishes [computed radiography](../../glossary/c.md#computed-radiography) with imaging plates and digital detector arrays, the flat panels used in CT [Ewert & Zscherpel 2014](../../sources/d/digital-radiography-minimum-requirements_ewert_2014.md).
- Scintillators in the sources include caesium iodide (CsI) and gadolinium oxysulfide (Gd2O2S) screens [Lifton & Malcolm 2021](../../sources/x/xray-spectrum-qde-bezier-estimation_lifton_2021.md) [Karimi et al. 2022](../../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md).
- A CMOS sensor with 20 µm pitch and an 85 µm Gd2O2S screen was characterised for industrial inspection [Linardatos et al. 2021](../../sources/c/cmos-ndt-detector-dqe-mtf-nnps_linardatos_2021.md).
- Lens-coupled detectors view a scintillator screen through a mirror and camera; they appear in high-energy systems [Maulin 2022](../../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md) and in a glare study [Lange et al. 2011](../../sources/d/detector-glare-correction-ct-projections_lange_2011.md).
- [Photon-counting detectors](../../glossary/p.md#photon-counting-detector) sort single photons by energy; see [Material discrimination, dual energy and photon counting](material-discrimination-and-spectral-detection.md).

## Absorption efficiency and energy response

- A simple model of quantum detection efficiency for a scintillator of thickness t_d is η(E) = 1 − exp(−μ_d(E)·t_d) [Lifton & Malcolm 2021](../../sources/x/xray-spectrum-qde-bezier-estimation_lifton_2021.md).
- Flat panels become increasingly transparent above about 200 kV, so detection efficiency drops [Illerhaus & Onel 2014](../../sources/t/tube-current-voltage-ct-comparison_illerhaus_2014.md).
- Detector efficiency of a gadolinium-based panel suppressed energies below about 40 keV; the scintillator's protective cover also changes efficiency [Chyba 2009](../../sources/m/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.md).
- K-fluorescence in a CsI layer and in a lead back plate adds signal; the back-plate part is low-frequency and small [Wils 2011](../../sources/x/xray-ct-acquisition-chain-artefact-correction_wils_2011.md).
- The detector's point spread depends on the spectrum and hence on the object thickness in front of it [Bhatia 2016](../../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md).
- At MeV energies, efficiency is low and thick or dense scintillators are needed; see [High-energy (MeV) CT](high-energy-mev-ct.md).

## Blur, glare and cross-talk

- Edge responses of imaging plates and flat panels show two components: a short-range one that sets line-pair and duplex-wire resolution, and a long-range one that lowers the MTF at low frequencies [Zscherpel et al. 2003](../../sources/d/detector-unsharpness-two-component_zscherpel_2003.md).
  - The long-range component is stated to be a major cause of distortion in 3D CT. Only the abstract was read.
- In a scintillator screen viewed by a camera, a diffuse background ("Hinterleuchten", distinct from afterglow) broke the Beer–Lambert law [Lange et al. 2011](../../sources/d/detector-glare-correction-ct-projections_lange_2011.md):
  - the projected mass of a zirconia bar varied by up to 14 % with angle in a [monochromatic](../../glossary/m.md#monochromatic) beam;
  - [attenuation coefficients](../../glossary/a.md#attenuation-coefficient) were off by several tens of percent; a uniform glare fraction of 10.5 % corrected errors of up to 20 %;
  - the effect grew with smaller shadowed area and stronger attenuation.
- Behind a 30 mm tungsten grid frame the signal was not zero; it was attributed to glare and found linear in the unblocked signal [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md).
- In a 450 kV system with a Gd2O2S panel, a resolution model matched measurements only after adding cross-talk between pixels [Karimi et al. 2022](../../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md):
  - the model with cross-talk matched within 5 %;
  - changing the focal spot from 0.4 to 1.0 mm changed the MTF by only about 5 %;
  - cross-talk has an X-ray part that depends on energy and an optical part that does not.
- How resolution and noise are measured is on [Measuring resolution and noise](../../stages/resolution-and-noise-measurement.md).

## Detector metrics

- An IEC-based chain was applied to an industrial sensor: signal transfer (linearity, gain), MTF by the edge method, normalised noise power spectrum and DQE = MTF²/(q·NNPS) [Linardatos et al. 2021](../../sources/c/cmos-ndt-detector-dqe-mtf-nnps_linardatos_2021.md):
  - linearity R² = 0.9978, DQE peak 33 %, at a medical beam quality of 70 kV; not high-voltage industrial conditions.
- Radiography rates detectors by basic [spatial resolution](../../glossary/s.md#spatial-resolution) (effective pixel size), [signal-to-noise ratio](../../glossary/s.md#signal-to-noise-ratio) normalised to that resolution, and efficiency [Ewert & Zscherpel 2014](../../sources/d/digital-radiography-minimum-requirements_ewert_2014.md):
  - only three parameters are stated as essential for contrast sensitivity: basic spatial resolution, signal-to-noise ratio and specific contrast;
  - basic spatial resolution of imaging plates 40–160 µm, of flat panels 80–400 µm (as of about 2014).
- Total unsharpness and basic spatial resolution are measured with [duplex-wire indicators](../../glossary/d.md#duplex-wire-iqi); up to 13 wire pairs work to 600 kV, and results may be unsatisfactory at megavolt energies [ISO 19232-5:2018](../../sources/i/iso-19232-5-duplex-wire-unsharpness_iso_2018.md). The standard was not read.
- [ASTM E2597/E2597M-22](../../sources/a/astm-e2597-dda-characterization_astm_2022.md) is the "Standard Practice for Manufacturing Characterization of Digital Detector Arrays"; the research holds its designation, title and edition only.
- A 150 kV micro-CT detector was linear up to about 2000 counts, with basic resolution of 99 and 103 µm horizontally and vertically [Batranin 2016](../../sources/m/micro-ct-parameters-characteristics-autoabstract_batranin_2016.md). Only the author's abstract was read.

## Lag, afterglow and burn-in

- Lag is residual signal of several percent after exposure in an amorphous-silicon panel, mainly from trapped charge; it causes ghosting and a shading "radar" artefact [Starman et al. 2012](../../sources/d/detector-lag-forward-bias-a-si-flat-panel_starman_2012.md). The source is medical and only its abstract was read.
- Glare (constant in time) differs from afterglow, which decays after exposure [Lange et al. 2011](../../sources/d/detector-glare-correction-ct-projections_lange_2011.md).
- The research found no readable source on lag, afterglow or burn-in of industrial panels at high voltage.

## Digitisation

- "Resolution" sometimes means this bit depth in detector sources, not spatial resolution.
- The [bit depth](../../glossary/b.md#bit-depth) of the analogue-to-digital converter sets the dynamic range; it appears as a limit in [metal artefacts](../../glossary/m.md#metal-artefact) [Osipov et al. 2023](../../sources/m/metal-artifacts-transparency-adc-depth_osipov_2023.md) and as a quantisation term in a signal model [Trinh 2019](../../sources/c/ct-fuel-element-inspection-autoabstract_trinh_2019.md).
- Raw-count corrections (dark and flat fields) are on [Flat fields and ring correction](../../stages/flat-field-and-ring-correction.md).

## Gaps and open questions

- Noise models of industrial flat panels (electronic noise floor, lag, afterglow, burn-in at high voltage).
- How large detector [scatter](../../glossary/s.md#scatter) and glare are beside object scatter at 200–450 kV for typical panels.
- Efficiency data for high-energy detectors beyond simulation.

## See also

- [Scatter physics](scatter-physics.md) — scatter from inside the detector.
- [Photon statistics, noise and photon starvation](photon-statistics-and-noise.md) — noise that the detector passes on or adds.
- [Focal spot, geometric unsharpness and source stability](focal-spot-and-source-stability.md) — the other contributor to projection blur.
- [Projection correction (stage B)](../../stages/B-projection-correction.md) — correcting detector effects in projections.

## Sources

- [ASTM E2597/E2597M-22](../../sources/a/astm-e2597-dda-characterization_astm_2022.md) — ASTM E2597/E2597M-22 — Standard Practice for Manufacturing Characterization of Digital Detector Arrays
- [Batranin 2016](../../sources/m/micro-ct-parameters-characteristics-autoabstract_batranin_2016.md) — Методы и средства контроля основных параметров и характеристик рентгеновских томографов высокого разрешения
- [Bhatia 2016](../../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md) — Scattering correction in cone beam tomography using continuously thickness-adapted kernels
- [Chyba 2009](../../sources/m/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.md) — Monte-Carlo Methoden zur Beschreibung der physikalischen Wechselwirkungen von Röntgenstrahlung mit Probe und Detektor in der Computertomographie
- [Ewert & Zscherpel 2014](../../sources/d/digital-radiography-minimum-requirements_ewert_2014.md) — Minimum Requirements for Digital Radiography Equipment and Measurement Procedures by Different Industries and Standard Organizations
- [Illerhaus & Onel 2014](../../sources/t/tube-current-voltage-ct-comparison_illerhaus_2014.md) — Mehr Strom oder mehr Spannung, ein Vergleich dreier Röntgenröhren in der CT. DGZfP-Jahrestagung 2014, Potsdam, Di.1.A.1
- [ISO 19232-5:2018](../../sources/i/iso-19232-5-duplex-wire-unsharpness_iso_2018.md) — ISO 19232-5:2018 — EN ISO 19232-5:2018 Non-destructive testing — Image quality of radiographs — Part 5: Determination of the image unsharpness and basic spatial …
- [Karimi et al. 2022](../../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md) — Spatial Resolution and Cross-Talk with a Flat Panel
- [Lange et al. 2011](../../sources/d/detector-glare-correction-ct-projections_lange_2011.md) — Korrektur des Hinterleuchtens an CT-Synchrotrondaten
- [Lifton & Malcolm 2021](../../sources/x/xray-spectrum-qde-bezier-estimation_lifton_2021.md) — Estimating the Product of the X-ray Spectrum and Quantum Detection Efficiency of a CT System and Its Application to Beam Hardening Correction
- [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) — Performance of a focused 2D anti-scatter grid for industrial X-ray computed tomography
- [Linardatos et al. 2021](../../sources/c/cmos-ndt-detector-dqe-mtf-nnps_linardatos_2021.md) — On the Response of a Micro Non-Destructive Testing X-ray Detector
- [Maulin 2022](../../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md) — Développement d'un système d'imagerie haute énergie et haute résolution
- [Osipov et al. 2023](../../sources/m/metal-artifacts-transparency-adc-depth_osipov_2023.md) — The Nature of Metal Artifacts in X-ray Computed Tomography and Their Reduction by Optimization of Tomography Systems Parameters
- [Starman et al. 2012](../../sources/d/detector-lag-forward-bias-a-si-flat-panel_starman_2012.md) — A forward bias method for lag correction of an a-Si flat panel detector
- [Trinh 2019](../../sources/c/ct-fuel-element-inspection-autoabstract_trinh_2019.md) — Разработка системы комплексного контроля параметров тепловыделяющих элементов для ядерных реакторов методом компьютерной томографии
- [Wils 2011](../../sources/x/xray-ct-acquisition-chain-artefact-correction_wils_2011.md) — Tomographie par rayons X : correction des artefacts liés à la chaîne d'acquisition
- [Zscherpel et al. 2003](../../sources/d/detector-unsharpness-two-component_zscherpel_2003.md) — Unsharpness characteristics of digital detectors for industrial radiographic imaging

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topic "Detector physics"; L2 "Detectors, focal spot and unsharpness"; snowball and language-sweep additions on detectors and glare; gaps; terminology
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08; § 4 tracks T01 and T08 and the stage table (row B); § 5.1 tracks T01 and T08 items; § 6.2 (senses of "resolution")

<!-- referenced-by:start -->
## Referenced by

- [Estimating the effective spectrum from tube data and transmission measurements](spectrum-estimation-from-transmission.md)
- [Flat fields and ring correction](../../stages/flat-field-and-ring-correction.md)
- [Focal spot, geometric unsharpness and source stability](focal-spot-and-source-stability.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: N](../../glossary/n.md)
- [Glossary: Q](../../glossary/q.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: S](../../glossary/s.md)
- [Material discrimination, dual energy and photon counting](material-discrimination-and-spectral-detection.md)
- [Photon statistics, noise and photon starvation](photon-statistics-and-noise.md)
- [Projection correction (stage B)](../../stages/B-projection-correction.md)
- [Scatter physics](scatter-physics.md)
- [Simulation tools for X-ray physics](xray-simulation-tools.md)
- [X-ray physics and material limits](README.md)
<!-- referenced-by:end -->
