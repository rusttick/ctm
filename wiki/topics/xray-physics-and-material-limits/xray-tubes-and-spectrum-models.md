[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › X-ray tubes and spectrum models

# X-ray tubes and spectrum models

An X-ray tube makes X-rays by firing electrons into a metal target, and the result is a spread of photon energies, not a single energy.
Knowing that spread, the [X-ray spectrum](../../glossary/x.md#x-ray-spectrum), is needed to predict penetration, [beam hardening](../../glossary/b.md#beam-hardening) and noise, and several models compute it from the tube settings and filters.

## In brief

- Electrons braking in the [target](../../glossary/a.md#anode) give a continuous [bremsstrahlung](../../glossary/b.md#bremsstrahlung) spectrum up to the [tube voltage](../../glossary/t.md#tube-voltage); the target element adds sharp [characteristic lines](../../glossary/c.md#characteristic-radiation).
- The window and any [prefilter](../../glossary/p.md#prefilter) remove low energies; the result is described by its [half-value layer](../../glossary/h.md#half-value-layer) and [effective energy](../../glossary/e.md#effective-energy).
- Targets are reflection targets, described by their take-off angle, or thin transmission targets, described by their thickness.
- Damage to a reflection target by thermal cycling reduces output and hardens the beam.
- Spectrum models range from interpolated measurements (TASMIP) through Monte Carlo basis spectra (TASMICS) to deterministic physics models (SpekCalc, SpekPy).
- Most models were built and validated for medical tubes; only TASMICS covers potentials up to 640 kV.
- SpekPy (MIT licence), xpecgen (GPL-3.0) and XCal (BSD-3-Clause) are open; spektr 3.0 has no licence file.

## How a tube makes its spectrum

- The spectrum has two parts: bremsstrahlung from electrons slowing in the target, and characteristic lines of the target element [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md) [Lifton & Malcolm 2021](../../sources/x/xray-spectrum-qde-bezier-estimation_lifton_2021.md).
- Line energies such as Kα and Kβ of tungsten are tabulated [Deslattes et al. 2005](../../sources/x/xray-transition-energies_deslattes_2005.md).
- The spectrum is computed for a given tube voltage and then shaped by inherent filtration in the target and window and by added filters [Hernandez & Boone 2014](../../sources/t/tasmics-tungsten-spectra-20-640kv_hernandez_2014.md).
- [Inherent filtration](../../glossary/i.md#inherent-filtration) of the radiology TASMIP spectra equals 1.68 mm Al relative to its mammography model [Sisniega et al. 2014](../../sources/t/tasmip-microfocus-spectra_sisniega_2014.md); spektr 3.0 gives 1.6 mm Al equivalent for TASMIP [Punnoose et al. 2016](../../sources/s/spektr3-tasmics-toolkit_punnoose_2016.md).
- Here "filter" means a metal plate in the beam (copper, aluminium, tin); elsewhere in the wiki the word also names reconstruction filters, [denoising](../../glossary/d.md#denoising) and profile filters.
- Generator voltage ripple ("kV ripple") changes the spectrum and is an input to TASMIP and spektr [Boone & Seibert 1997](../../sources/t/tasmip-tungsten-spectra-30-140kv_boone_1997.md) [Punnoose et al. 2016](../../sources/s/spektr3-tasmics-toolkit_punnoose_2016.md).
- The [heel effect](../../glossary/h.md#heel-effect) makes spectrum and intensity depend on the direction of emission; SpekPy v2 models it and gives on- and off-axis spectra [Poludniowski et al. 2021](../../sources/s/spekpy-v2-toolkit-spectra_poludniowski_2021.md).
- A Monte Carlo thesis used an analytical tube model with angular dependence; the model was secured only up to about 50 kV and deviated at 200 kV [Chyba 2009](../../sources/m/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.md).
- With 2.5 mm Al added, TASMICS spectra have effective energies from 17 keV at 20 kV to 138 keV at 640 kV (abstract only) [Hernandez & Boone 2014](../../sources/t/tasmics-tungsten-spectra-20-640kv_hernandez_2014.md).

## Targets and their ageing

- Reflection targets are characterised by their take-off angle, transmission targets by their thickness [Li et al. 2025](../../sources/x/xcal-model-based-spectral-calibration_li_2025.md).
- Thermal cycling roughens a tungsten–rhenium reflection anode with cracks, pits and melting; X-rays then cross extra tungsten in the surface, which lowers output and hardens the beam [Siller et al. 2021](../../sources/a/anode-surface-morphology-xray-output_siller_2021.md).
  - A geometric model on measured surfaces predicted the air-kerma loss within under 10 % average error on 12 samples at 100 kV.
  - Surface change from thermal cycling was the main contributor to tube ageing; the study used medical-type stationary anodes.
- Too high a power density damages the anode, adding spectral [filtering](../../glossary/f.md#filtering) and distorting the spot [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md).
- In a transmission target, X-ray output peaks at the thickness where about 60 % of the electron energy is deposited; thicker targets enlarge the spot [Niu et al. 2019](../../sources/e/electron-beam-transmission-target-microfocus_niu_2019.md). See [Focal spot, geometric unsharpness and source stability](focal-spot-and-source-stability.md).

## Beam quality: half-value layer and effective energy

- The [half-value layer](../../glossary/h.md#half-value-layer) (HVL) describes beam quality in one number; spectrum tools report the first and second HVL [Poludniowski et al. 2021](../../sources/s/spekpy-v2-toolkit-spectra_poludniowski_2021.md).
- Medical reference beam qualities are defined by HVL, for example RQA-5 at 70 kV with HVL 6.8 mm Al [Linardatos et al. 2021](../../sources/c/cmos-ndt-detector-dqe-mtf-nnps_linardatos_2021.md).
- One [scatter](../../glossary/s.md#scatter) study uses HVL as a descriptor of each material and voltage: 4.28 mm at 90 kV and 17.9 mm at 300 kV for aluminium, 3.85 mm at 300 kV for iron [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md).
- [Effective energy](../../glossary/e.md#effective-energy) and mean energy summarise a spectrum by one energy; SpekPy Web reports both [Vorbau & Poludniowski 2024](../../sources/s/spekpy-web-spectrum-calculations_vorbau_2024.md), and a relative-intensity study used an average energy [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md).

## Spectrum models

### Interpolated measurements: TASMIP and its microfocus variant

- TASMIP interpolates measured tungsten spectra with one polynomial in kV per 1 keV energy bin, 30–140 kV [Boone & Seibert 1997](../../sources/t/tasmip-tungsten-spectra-30-140kv_boone_1997.md).
  - Mean difference to the reference spectra under 0.20 % for 80–140 kV, larger at 50 kV; it has no physical model of X-ray production. Only the abstract was read.
- A modified TASMIP for [microfocus](../../glossary/m.md#microfocus-tube) sources removes the radiology inherent filtration and calibrates against measured exposure [Sisniega et al. 2014](../../sources/t/tasmip-microfocus-spectra_sisniega_2014.md).
  - Matching needed about −0.21 mm Al and a 0.003 mm tungsten anode [roughness](../../glossary/r.md#roughness). Only the abstract was read.

### Monte Carlo basis spectra: TASMICS

- 35 lightly filtered tungsten spectra from 20 to 640 kV were computed by Monte Carlo and interpolated to 621 spectra at 1 kV steps [Hernandez & Boone 2014](../../sources/t/tasmics-tungsten-spectra-20-640kv_hernandez_2014.md).
- Its range covers industrial tube potentials. Only the abstract was read; the tabulated spectra are available from the author on request.

### Deterministic models: SpekCalc and SpekPy

- SpekCalc computes tungsten spectra for 40–300 kV and anode angles of about 6–30°, with filtration by several materials [Poludniowski et al. 2009](../../sources/s/spekcalc-tungsten-spectra_poludniowski_2009.md). Its abstract names industrial users; only the abstract was read.
- SpekPy v2 adds target materials, a better heel-effect model and selectable physics models [Poludniowski et al. 2021](../../sources/s/spekpy-v2-toolkit-spectra_poludniowski_2021.md).
  - Against measured diagnostic spectra, first and second HVL agreed within 2 %. Only the abstract was read.
- SpekPy Web is a web interface and public API: target, anode angle, voltage and a filter stack from 445 materials give the spectrum, HVL and mean and effective energy [Vorbau & Poludniowski 2024](../../sources/s/spekpy-web-spectrum-calculations_vorbau_2024.md).
  - Against 15 international reference tungsten qualities (25–250 kV), the first HVL was within 1.1–3.5 %, all estimates below the reference.
  - SpekPy models only the primary beam leaving the anode, without scatter or fluorescence from filters.
- [SpekPy](../../software/spekpy.md) is recorded with an MIT licence.

### Toolkits built on the models

- spektr 3.0 (MATLAB) uses TASMICS by default and NIST attenuation data for filters; a tuning function fits filtration so the computed output matches measured [air kerma](../../glossary/a.md#air-kerma) per mAs [Punnoose et al. 2016](../../sources/s/spektr3-tasmics-toolkit_punnoose_2016.md).
  - The released code is capped at 150 kV although TASMICS reaches 640 kV.
  - [spektr 3.0](../../software/spektr-3.0.md) has no licence file in its repository and is recorded as not open source.
- [xpecgen](../../software/xpecgen.md) computes tungsten spectra from a published bremsstrahlung model, with attenuation and HVL; licence GPL-3.0. A scatter simulation study used it [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md).
- A composite-CT thesis took its spectra from a published 1979 catalogue [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md); a scatter thesis used TASMIP [Wils 2011](../../sources/x/xray-ct-acquisition-chain-artefact-correction_wils_2011.md).

## What the models leave out

- The [validations](../../glossary/v.md#validation) read are for diagnostic potentials; no model in the research is validated against measured industrial spectra at 225–450 kV.
- Spectrum models describe the tube; the spectrum a detector "sees" also folds in its energy response. Estimating that effective spectrum from data is on [Estimating the effective spectrum from tube data and transmission measurements](spectrum-estimation-from-transmission.md).
- [Off-focal radiation](../../glossary/o.md#off-focal-radiation) and target wear change the real beam; see [Focal spot, geometric unsharpness and source stability](focal-spot-and-source-stability.md).

## Gaps and open questions

- The heel effect of industrial reflection targets is barely quantified; transmission-target wear is only noted.
- Several model papers were read only as abstracts because their copies were walled.
- Measured spectra of industrial tubes above 300 kV are not in the research.

## See also

- [Estimating the effective spectrum from tube data and transmission measurements](spectrum-estimation-from-transmission.md) — fitting the effective spectrum to measured data.
- [Beam hardening: physics and artefacts](beam-hardening-physics.md) — why the spread of energies matters.
- [Scan planning (stage A)](../../stages/A-scan-planning.md) — where spectrum tools are used to choose voltage and filter.
- [Simulation tools for X-ray physics](xray-simulation-tools.md) — simulators that take these spectra as input.

## Sources

- [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md) — A Review of Common Beam Hardening Correction Methods for Industrial X-ray Computed Tomography
- [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) — Quantifying the effect of X-ray scattering for data generation in real-time defect detection
- [Boone & Seibert 1997](../../sources/t/tasmip-tungsten-spectra-30-140kv_boone_1997.md) — An accurate method for computer-generating tungsten anode x-ray spectra from 30 to 140 kV. Medical Physics 24(11):1661–1670
- [Chyba 2009](../../sources/m/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.md) — Monte-Carlo Methoden zur Beschreibung der physikalischen Wechselwirkungen von Röntgenstrahlung mit Probe und Detektor in der Computertomographie
- [Deslattes et al. 2005](../../sources/x/xray-transition-energies_deslattes_2005.md) — X-ray Transition Energies Database, NIST Standard Reference Database 128 (data last updated September 2005)
- [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [Hernandez & Boone 2014](../../sources/t/tasmics-tungsten-spectra-20-640kv_hernandez_2014.md) — Tungsten anode spectral model using interpolating cubic splines: Unfiltered x-ray spectra from 20 kV to 640 kV. Medical Physics 41(4):042101
- [Li et al. 2025](../../sources/x/xcal-model-based-spectral-calibration_li_2025.md) — XCal: model-based approach to X-ray CT spectral calibration
- [Lifton & Malcolm 2021](../../sources/x/xray-spectrum-qde-bezier-estimation_lifton_2021.md) — Estimating the Product of the X-ray Spectrum and Quantum Detection Efficiency of a CT System and Its Application to Beam Hardening Correction
- [Linardatos et al. 2021](../../sources/c/cmos-ndt-detector-dqe-mtf-nnps_linardatos_2021.md) — On the Response of a Micro Non-Destructive Testing X-ray Detector
- [Niu et al. 2019](../../sources/e/electron-beam-transmission-target-microfocus_niu_2019.md) — 聚焦电子束对透射式微焦点X射线源的影响
- [Poludniowski et al. 2009](../../sources/s/spekcalc-tungsten-spectra_poludniowski_2009.md) — SpekCalc: a program to calculate photon spectra from tungsten anode x-ray tubes
- [Poludniowski et al. 2021](../../sources/s/spekpy-v2-toolkit-spectra_poludniowski_2021.md) — Technical Note: SpekPy v2.0 — a software toolkit for modeling x-ray tube spectra
- [Punnoose et al. 2016](../../sources/s/spektr3-tasmics-toolkit_punnoose_2016.md) — Technical Note: spektr 3.0—A computational tool for x-ray spectrum modeling and analysis
- [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md) — Challenges in non-destructive X-ray CT testing of riveted joints in the automotive industry
- [Siller et al. 2021](../../sources/a/anode-surface-morphology-xray-output_siller_2021.md) — Geometrical model for calculating the effect of surface morphology on total x-ray output of medical x-ray tubes
- [Sisniega et al. 2014](../../sources/t/tasmip-microfocus-spectra_sisniega_2014.md) — Modification of the TASMIP x-ray spectral model for the simulation of microfocus x-ray sources
- [SpekPy](../../software/spekpy.md)
- [spektr 3.0](../../software/spektr-3.0.md)
- [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md) — Optimisation du procédé de tomographie X appliqué à la détection des défauts dans les matériaux composites
- [Vorbau & Poludniowski 2024](../../sources/s/spekpy-web-spectrum-calculations_vorbau_2024.md) — Technical note: SpekPy Web—online x-ray spectrum calculations using an interface to the SpekPy toolkit
- [Wils 2011](../../sources/x/xray-ct-acquisition-chain-artefact-correction_wils_2011.md) — Tomographie par rayons X : correction des artefacts liés à la chaîne d'acquisition
- [xpecgen](../../software/xpecgen.md)

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topics "Spectrum models", "Focal spot, drift, off-focal radiation, target ageing"; L2 "Spectrum models"; snowball and language-sweep additions; terminology; gaps (heel effect, target wear)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08; § 3.9 (tools as Phase 2 leads); § 5.1 tool list; § 6.2 (senses of "filter")

<!-- referenced-by:start -->
## Referenced by

- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Estimating the effective spectrum from tube data and transmission measurements](spectrum-estimation-from-transmission.md)
- [Focal spot, geometric unsharpness and source stability](focal-spot-and-source-stability.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: H](../../glossary/h.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: X](../../glossary/x.md)
- [Scan planning (stage A)](../../stages/A-scan-planning.md)
- [Simulation tools for X-ray physics](xray-simulation-tools.md)
- [X-ray attenuation and interaction data](xray-attenuation-and-interactions.md)
- [X-ray physics and material limits](README.md)
<!-- referenced-by:end -->
