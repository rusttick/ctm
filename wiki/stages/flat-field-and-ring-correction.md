[Home](../README.md) › [Stages](README.md) › [B — Projection correction](B-projection-correction.md) › Flat fields and ring correction

# Flat fields and ring correction

Every detector pixel answers X-rays a little differently, and the usual fix divides each [projection](../glossary/p.md#projection) by an image taken with no object in the beam.
Whatever this fix leaves behind turns into [ring artefacts](../glossary/r.md#ring-artefact) around the rotation axis, so sources model the detector response more fully or remove the stripes the faulty pixels leave in the [sinogram](../glossary/s.md#sinogram).

## In brief

- The two-point [flat-field correction](../glossary/f.md#flat-field-correction) uses one [dark field](../glossary/d.md#dark-field) and one flat field per pixel and assumes a straight-line response.
- Extensions fit a response curve per pixel, map the [scintillator](../glossary/s.md#scintillator) thickness, carry the flat-field [uncertainty](../glossary/u.md#uncertainty) into reconstruction, or model flat fields per energy bin.
- Most of these need extra calibration frames or the individual flat frames, which exist only at [D0 (raw projections)](../data-levels/D0-raw-projections.md).
- Sinogram filters and fits remove stripes and also work on [D1 (corrected projections)](../data-levels/D1-corrected-projections.md) data.
- Many tests use [synchrotron](../glossary/s.md#synchrotron), neutron or medical data; laboratory industrial tests are few.

## Methods found

### Response per pixel and detector sweep

- A response function per pixel replaces the two-point correction [Croton et al. 2018](../sources/p/pixelwise-response-correction-ring-artifact_croton_2018.md).
  - The detector is swept through the non-uniform empty beam, so each pixel sees hundreds of intensity values.
  - The method makes no assumption about the cause of the non-uniformity; one sweep sequence is needed per set-up.
  - It defines a ring-specific quality measure: the variance of the azimuthally averaged radial profile in a region without sample.
  - The [signal-to-noise ratio](../glossary/s.md#signal-to-noise-ratio) rose by up to 55 % after correction (authors); absorption and [phase contrast](../glossary/p.md#phase-contrast) data were tested.

### Scintillator thickness map

- Rings left after flat-field correction are attributed to fine thickness variation of a powder scintillator combined with [beam hardening](../glossary/b.md#beam-hardening) [Vågberg et al. 2017](../sources/r/ring-artifact-removal-scintillator-variations_vagberg_2017.md).
  - The pixel response then depends on the spectrum, which a single flat field cannot capture.
  - A series of filter thicknesses is imaged, and a physical response model is fitted per pixel for [local thickness](../glossary/l.md#local-thickness) and gain.
  - Set-up: 60 kV liquid-metal-jet microfocus source and a 15 µm Gd2O2S screen; calibration exposure 5.6 h.
  - Measured thickness: mean 15.2 µm, standard deviation 1.2 µm (7.6 %). Rings were strongly reduced compared with flat-field correction alone (authors).
  - Limits: precise for variation, not for absolute thickness; long calibration; shown for thin high-resolution screens.

### Flat-field uncertainty in the reconstruction

- The flat field can be treated as a measured, uncertain quantity instead of a known one [Aggrawal et al. 2017](../sources/c/convex-reconstruction-uncertain-flat-fields_aggrawal_2017.md).
  - Its variance falls with intensity and with the number of flat frames; a convex cost with [total variation](../glossary/t.md#total-variation) is minimised jointly.
  - The source shows that flat-field error at low intensity or with few frames gives systematic rings that strong image priors alone do not remove.
  - Under normal exposure the effect is stated to be small. Dead or miscalibrated pixels are not modelled.
  - It needs the individual flat frames, not one averaged image.

### Spectral flat fields

- For energy-resolved data, the flat fields of all channels are modelled as a low-rank set and estimated inside the reconstruction [Bangsgaard et al. 2022](../sources/l/low-rank-flat-field-correction-spectral-ct_bangsgaard_2022.md).
  - One spectral flat-field image sufficed where earlier methods needed several (authors).
  - It was validated on one neutron data set; transfer to [energy-resolving X-ray detectors](../glossary/p.md#photon-counting-detector) is by analogy only.

### Stripe removal by filters

- Stripes are classified as one pixel wide or several pixels wide [Zou et al. 2025](../sources/r/ring-artifacts-stripe-classification-median-sinogram_zou_2025.md).
  - Single stripes are removed by a [median filter](../glossary/m.md#median-filter); wide ones by polyphase decomposition plus median; a three-step combination handles both.
  - Tests: simulated data and one synchrotron tomogram (600 projections). No laboratory industrial test; data on request only.

### Stripe removal by fitting

- An unsupervised fit splits each sinogram into an ideal part and a stripe part, each a coordinate network fitted per scan [Shi et al. 2024](../sources/r/ring-artifacts-implicit-neural-representation-sinogram_shi_2024.md).
  - Defective pixel responses are fitted together with the stripes; no labelled data are needed.
  - Tests were mostly on simulated stripes, with some real data. The per-scan fitting is costly (as stated).
- Per-pixel gain and offset are estimated by regression against the median of the eight neighbours, using only projections with little local variation [Wedekind et al. 2023](../sources/r/ring-artifact-correction-feature-sensitive_wedekind_2022.md).
  - It can run during acquisition. On synthetic data the error was 24.3 % of the uncorrected value, against 75.3 % and 178 % for two compared methods.
  - Added computation was about 6 % of an [FDK](../glossary/f.md#fdk-algorithm) run (1.3 s against 21 s on one GPU). The code is not public.
- A sparse error term on the projection data is solved during reconstruction [Selim et al. 2022](../sources/s/sparsity-ring-artifact-elimination-ct_selim_2022.md).
  - A variant constrains the error to be constant over angle, which fits non-uniform detector sensitivity. Tested on simulations and one synchrotron data set.
- Compensation coefficients per detector unit, allowed to vary with view, are estimated with a sparsity constraint on the image [Zhu et al. 2024](../sources/d/dual-domain-regularization-ring-artifact-ct_zhu_2024.md).
  - Tested on one [photon-counting detector](../glossary/p.md#photon-counting-detector) (100 kV, 720 views, two energy bins).
  - Its review notes that ring removal on the volume in polar coordinates risks loss of [resolution](../glossary/r.md#resolution); that route belongs to [stage E (volume artefact correction)](E-volume-artefact-correction.md).

## Open-source tools

- [tomopy](../software/tomopy.md) (BSD-style Argonne licence with a marking clause): flat and dark normalisation and many stripe-removal filters.
- [CIL](../software/cil.md) (Apache-2.0): normaliser and ring remover. [LEAP](../software/leap.md) (MIT): ring removal. [RTK](../software/rtk.md) (Apache-2.0): gain correction.
- None of the papers above states public code, except that one is built within the CIL context by its authors (unverified).

## Gaps and open questions

- Not read (paywalled or blocked): multi-point (piecewise linear) flat field for industrial CT (Lifton & Liu 2019); dynamic (eigen) flat fields (Van Nieuwenhove 2015); a stripe-removal paper (Vo 2018).
- How stable a per-pixel response stays over time is not part of what was read.
- No source judges these corrections by their effect on measured dimensions.

## See also

- [Projection correction (stage B)](B-projection-correction.md) — the parent stage page.
- [Scatter estimation and correction](scatter-estimation-and-correction.md) — the other projection-side correction with its own sub-page.
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md) — ring removal on the reconstructed volume.
- [X-ray detector physics](../topics/xray-physics-and-material-limits/xray-detector-physics.md) — flat panels, efficiency, glare, cross-talk and lag.
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md) — what raw packages hold, and which data levels each format family carries.
- [Material discrimination, dual energy and photon counting](../topics/xray-physics-and-material-limits/material-discrimination-and-spectral-detection.md) — photon-counting detectors and their energy bins.

## Sources

- [Aggrawal et al. 2017](../sources/c/convex-reconstruction-uncertain-flat-fields_aggrawal_2017.md) — A convex reconstruction model for X-ray tomographic imaging with uncertain flat-fields
- [Bangsgaard et al. 2022](../sources/l/low-rank-flat-field-correction-spectral-ct_bangsgaard_2022.md) — Low-rank flat-field correction for artifact reduction in spectral computed tomography
- [CIL](../software/cil.md)
- [Croton et al. 2018](../sources/p/pixelwise-response-correction-ring-artifact_croton_2018.md) — A simple, pixel-wise response correction for ring artifact removal in both absorption and phase contrast X-ray computed tomography
- [LEAP](../software/leap.md)
- [RTK](../software/rtk.md)
- [Selim et al. 2022](../sources/s/sparsity-ring-artifact-elimination-ct_selim_2022.md) — Sparsity-based method for ring artifact elimination in computed tomography
- [Shi et al. 2024](../sources/r/ring-artifacts-implicit-neural-representation-sinogram_shi_2024.md) — Ring artifacts removal based on implicit neural representation of sinogram data
- [tomopy](../software/tomopy.md)
- [Vågberg et al. 2017](../sources/r/ring-artifact-removal-scintillator-variations_vagberg_2017.md) — Removal of ring artifacts in microtomography by characterization of scintillator variations
- [Wedekind et al. 2023](../sources/r/ring-artifact-correction-feature-sensitive_wedekind_2022.md) — Feature-Sensitive Ring Artifact Correction for Computed Tomography
- [Zhu et al. 2024](../sources/d/dual-domain-regularization-ring-artifact-ct_zhu_2024.md) — A Dual-domain Regularization Method for Ring Artifact Removal of X-ray CT. arXiv:2403.08247
- [Zou et al. 2025](../sources/r/ring-artifacts-stripe-classification-median-sinogram_zou_2025.md) — Ring artifacts correction method in X-ray computed tomography based on stripe classification and removal in sinogram images

## Built from

- [areas/T08/digest.md](../../areas/T08/digest.md) — topic 1; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 2.1 row B; § 3.1 step 3; § 5.3 row on flat fields and stripe removal
- [areas/T10/digest.md](../../areas/T10/digest.md) — topic "Projection-side correction (B)"

<!-- referenced-by:start -->
## Referenced by

- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: W](../glossary/w.md)
- [Material discrimination, dual energy and photon counting](../topics/xray-physics-and-material-limits/material-discrimination-and-spectral-detection.md)
- [Processing stages](README.md)
- [Projection correction (stage B)](B-projection-correction.md)
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md)
- [Scatter estimation and correction](scatter-estimation-and-correction.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md)
- [X-ray detector physics](../topics/xray-physics-and-material-limits/xray-detector-physics.md)
<!-- referenced-by:end -->
