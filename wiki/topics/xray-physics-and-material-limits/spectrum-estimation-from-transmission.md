[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › Estimating the effective spectrum

# Estimating the effective spectrum from tube data and transmission measurements

What a CT system records depends on the tube's spectrum and on how well the detector absorbs each energy, and the product of the two is called the effective spectrum.
It can be computed from tube and filter settings, fitted to transmission measurements through known materials, or both, and how accurately it is known limits what [beam hardening](../../glossary/b.md#beam-hardening) correction and quantitative values can achieve.

## In brief

- The effective spectrum is the tube spectrum times the detector's energy response ([quantum detection efficiency](../../glossary/q.md#quantum-detection-efficiency)).
- Recovering it directly from transmission data is an ill-conditioned inverse problem: small errors in the data give large errors in the spectrum.
- The sources reduce the unknowns: a smooth curve with eight parameters, a mix of a few model spectra, or a physical model with a handful of unknowns.
- Known settings such as voltage and filter can enter directly, so one calibration covers later setting changes.
- Stated accuracies: within 5 % on a held-out material; mean energy within 0.5 keV; filter and [scintillator](../../glossary/s.md#scintillator) materials identified in over 93 % of simulated cases.
- One simulation sets the accuracy needed: transmission known to about ±0.8×10⁻³ and sheet thickness to about ±1 µm for a ±2.5 % corrected reconstruction.

## Why the effective spectrum matters

- [Polychromatic](../../glossary/p.md#polychromatic) transmission is −ln(I/I0) = −ln ∫ W(E) exp(−μ(E)t) dE, where W(E) is the tube spectrum S(E) times the detector's quantum detection efficiency η(E) [Lifton & Malcolm 2021](../../sources/x/xray-spectrum-qde-bezier-estimation_lifton_2021.md).
- For a scintillator of thickness t_d a simple model is η(E) = 1 − exp(−μ_d(E)·t_d) [Lifton & Malcolm 2021](../../sources/x/xray-spectrum-qde-bezier-estimation_lifton_2021.md).
- The effective spectrum of source, filters and detector is needed for quantitative reconstruction [Li et al. 2025](../../sources/x/xcal-model-based-spectral-calibration_li_2025.md).
- Measuring the spectrum directly with an energy-resolving detector at CT flux is limited by [pile-up](../../glossary/p.md#pile-up) [Zhao et al. 2015b](../../sources/s/spectrum-estimation-indirect-transmission_zhao_2015.md).
- The same spectrum is used to predict [relative transmission](../../glossary/r.md#relative-transmission) before a scan [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md); see [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md).

## From tube and filter settings

- Spectrum models compute S(E) from target, anode angle, voltage and a filter stack; see [X-ray tubes and spectrum models](xray-tubes-and-spectrum-models.md).
- spektr 3.0 tunes a model to one tube by fitting added filtration so that computed output matches measured [air kerma](../../glossary/a.md#air-kerma) per mAs; matching by [half-value layer](../../glossary/h.md#half-value-layer) is named as an alternative [Punnoose et al. 2016](../../sources/s/spektr3-tasmics-toolkit_punnoose_2016.md).
- The inputs are the same tube and filter data that an industrial system reports [Vorbau & Poludniowski 2024](../../sources/s/spekpy-web-spectrum-calculations_vorbau_2024.md).
- These models do not include the detector response, so they give S(E), not W(E).

## From transmission measurements

### A smooth curve with few parameters

- W(E) is written as a rational Bézier curve with 6 control points and 8 free parameters, fitted to attenuation through known thicknesses of two materials [Lifton & Malcolm 2021](../../sources/x/xray-spectrum-qde-bezier-estimation_lifton_2021.md).
- Measured and predicted attenuation agreed within 5 % for aluminium, steel and a held-out titanium.
- Used for [beam-hardening correction](../../glossary/b.md#beam-hardening-correction) of an aluminium part, it removed [cupping](../../glossary/c.md#cupping) and raised the [contrast-to-noise ratio](../../glossary/c.md#contrast-to-noise-ratio) from 6.8 to 9.6.
- The object's composition must be known.

### A mixture of model spectra

- The spectrum is a weighted sum of a few simulated tungsten spectra with different aluminium filtration; the weights are fitted to ordinary [projections](../../glossary/p.md#projection) of a [phantom](../../glossary/p.md#phantom) of known materials [Zhao et al. 2015b](../../sources/s/spectrum-estimation-indirect-transmission_zhao_2015.md).
- Path lengths come from a segmented first reconstruction, so no dedicated [step wedge](../../glossary/s.md#step-wedge) is needed.
- Mean energy differed by under 0.5 keV from the reference in simulation and experiment, in a medical cone-beam setting at 70 kV.
- The detector response is folded into the estimate; no measured ground-truth spectrum was available.

### A physical model with few unknowns

- XCal models the source, filters and scintillator separately [Li et al. 2025](../../sources/x/xcal-model-based-spectral-calibration_li_2025.md):
  - the source from a pre-computed table over one unknown (target thickness for transmission tubes, take-off angle for reflection tubes);
  - each filter by Beer–Lambert with unknown material and thickness;
  - the scintillator by its absorbed-energy efficiency with unknown material and thickness.
- Known settings (voltage, chosen filter) enter directly; calibration scans at several voltages improve conditioning.
- In simulation, filter and scintillator materials were identified in over 93 % of 100 cases.
- On measured data with one material held out, the transmission deviation was 0.0303 (normalised RMS), the lowest of the methods compared.
- It depends on source tables from [Geant4](../../software/geant4.md) and [SpekPy](../../software/spekpy.md) and on lists of candidate materials; ill-posedness is reduced, not removed.
- [XCal](../../software/xcal.md) is open Python code (BSD-3-Clause).

## Required accuracy

- A simulation followed a step-wedge spectrum estimation with titanium sheets to a beam-hardening correction of an acrylic cylinder [Deshmukh 2025](../../sources/b/beam-hardening-correction-accuracies_deshmukh_2025.md).
- To keep the corrected reconstruction within ±2.5 %, the spectrum error had to stay below about 5 %. That required, one error source at a time:
  - transmission-fraction [uncertainty](../../glossary/u.md#uncertainty) better than about ±0.8×10⁻³;
  - sheet-thickness uncertainty better than about ±1 µm.
- Combined errors would tighten these limits; [scatter](../../glossary/s.md#scatter) was left out.
- The step-wedge procedure follows earlier work by Lifton and co-authors, whose thesis on scatter and beam hardening could not be read [Lifton 2015](../../sources/s/scatter-beam-hardening-ct-metrology_lifton_2015.md).

## Spectrum and filter metadata

- Formats that carry spectrum and filter fields are few; see [Acquisition metadata for CT metrology](../ct-data-formats/ct-acquisition-metadata.md).
- Correction methods that consume the spectrum are on [Beam-hardening correction and material data](../../stages/beam-hardening-reprojection-and-material-data.md).

## Gaps and open questions

- A per-system library of effective spectra at several voltages is proposed as future work by one source; none exists in the research.
- No source validates an estimated spectrum against a measured spectrum of an industrial tube.
- Scatter is ignored in all estimates; how it biases them is not quantified.

## See also

- [X-ray tubes and spectrum models](xray-tubes-and-spectrum-models.md) — computing the tube spectrum from settings.
- [X-ray detector physics](xray-detector-physics.md) — the detector's energy response.
- [Beam hardening: physics and artefacts](beam-hardening-physics.md) — the nonlinearity the spectrum explains.
- [Projection correction (stage B)](../../stages/B-projection-correction.md) — where an estimated spectrum enters projection processing.

## Sources

- [Deshmukh 2025](../../sources/b/beam-hardening-correction-accuracies_deshmukh_2025.md) — Beam hardening correction of Bremsstrahlung X-ray computed tomography measurements and required measurement accuracies
- [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [Geant4](../../software/geant4.md)
- [Li et al. 2025](../../sources/x/xcal-model-based-spectral-calibration_li_2025.md) — XCal: model-based approach to X-ray CT spectral calibration
- [Lifton & Malcolm 2021](../../sources/x/xray-spectrum-qde-bezier-estimation_lifton_2021.md) — Estimating the Product of the X-ray Spectrum and Quantum Detection Efficiency of a CT System and Its Application to Beam Hardening Correction
- [Lifton 2015](../../sources/s/scatter-beam-hardening-ct-metrology_lifton_2015.md) — The influence of scatter and beam hardening in X-ray computed tomography for dimensional metrology
- [Punnoose et al. 2016](../../sources/s/spektr3-tasmics-toolkit_punnoose_2016.md) — Technical Note: spektr 3.0—A computational tool for x-ray spectrum modeling and analysis
- [SpekPy](../../software/spekpy.md)
- [Vorbau & Poludniowski 2024](../../sources/s/spekpy-web-spectrum-calculations_vorbau_2024.md) — Technical note: SpekPy Web—online x-ray spectrum calculations using an interface to the SpekPy toolkit
- [XCal](../../software/xcal.md)
- [Zhao et al. 2015b](../../sources/s/spectrum-estimation-indirect-transmission_zhao_2015.md) — An indirect transmission measurement-based spectrum estimation method for computed tomography

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topic "Spectrum estimation from data" (scope addition); L2 "Spectrum models"; snowball additions "Spectrum from metadata or data"
- [overviews/P0.md](../../../overviews/P0.md) — § 3.4 (spectrum and filter metadata used for modelling)
- [AREAS.md](../../../AREAS.md) — P0-08 scope additions (spectrum from tube and filter metadata)

<!-- referenced-by:start -->
## Referenced by

- [Acquisition metadata for CT metrology](../ct-data-formats/ct-acquisition-metadata.md)
- [Beam hardening: physics and artefacts](beam-hardening-physics.md)
- [Beam-hardening correction and material data](../../stages/beam-hardening-reprojection-and-material-data.md)
- [Projection correction (stage B)](../../stages/B-projection-correction.md)
- [X-ray physics and material limits](README.md)
- [X-ray tubes and spectrum models](xray-tubes-and-spectrum-models.md)
<!-- referenced-by:end -->
