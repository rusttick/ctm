[Home](../README.md) › [Stages](README.md) › B — Projection correction

# Projection correction (stage B)

Projection correction cleans each X-ray image of the scan before the 3D volume is computed: it removes the detector's own pattern, unwanted signal such as scattered radiation, and effects of the [polychromatic](../glossary/p.md#polychromatic) beam.
Errors left in at this point turn into rings, streaks and shifted edges in the volume, and only [raw data](../glossary/r.md#raw-data) still allow them to be fixed at their source.

Previous: [stage A (scan planning)](A-scan-planning.md) · Next: [stage C (geometry calibration)](C-geometry-calibration.md) · Works on: [D0 (raw projections)](../data-levels/D0-raw-projections.md); partly [D1 (corrected projections)](../data-levels/D1-corrected-projections.md)

## In brief

- The basic step divides each [projection](../glossary/p.md#projection) by a [flat field](../glossary/f.md#flat-field-correction) after subtracting a [dark field](../glossary/d.md#dark-field); sources extend this to a response curve per pixel or per energy bin.
- Errors in the flat field show up as [ring artefacts](../glossary/r.md#ring-artefact); they can also be removed as stripes in the [sinogram](../glossary/s.md#sinogram).
- [Scatter](../glossary/s.md#scatter) can be estimated by kernels, by learned networks or inside the reconstruction; it is large for dense parts and high voltages.
- Raw-count noise follows a [Poisson-Gaussian noise model](../glossary/p.md#poisson-gaussian-noise-model); methods that use it need the uncorrected counts.
- [Detector lag](../glossary/d.md#detector-lag), [bad pixels](../glossary/b.md#bad-pixel), [thermal drift](../glossary/t.md#thermal-drift) and [focal spot](../glossary/f.md#focal-spot) movement are thinly covered; no open code was found for drift or focal-spot estimation.
- Almost every method needs [raw projections](../data-levels/D0-raw-projections.md); at [D1 (corrected projections)](../data-levels/D1-corrected-projections.md) only the steps the system did not already apply remain possible.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): all families on this page: per-pixel and spectral flat fields, flat-field [uncertainty](../glossary/u.md#uncertainty), ring and stripe filters, noise models on raw counts, scatter estimation, [beam-hardening linearisation](../glossary/b.md#beam-hardening-linearisation); lag only as a detector operating mode.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): only the steps the system did not apply: sinogram ring and stripe filters, scatter estimation, linearisation. Flat-field and raw-count methods are lost.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md), [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): not applicable. The system applied this stage before export; it cannot be redone. Volume-side corrections are [stage E (volume artefact correction)](E-volume-artefact-correction.md).

What counts as "raw" varies: one practice paper defines the original radiographic image as the first image after dark (offset), gain (flat) and bad-pixel correction, not the bare detector output
[Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md).

## Method families

### Flat fields and rings

- The two-point correction uses one dark and one flat image per pixel. Extensions:
  a response curve per pixel [Croton et al. 2018](../sources/p/pixelwise-response-correction-ring-artifact_croton_2018.md); a [scintillator](../glossary/s.md#scintillator) thickness map [Vågberg et al. 2017](../sources/r/ring-artifact-removal-scintillator-variations_vagberg_2017.md).
- Flat-field uncertainty can be modelled inside the reconstruction [Aggrawal et al. 2017](../sources/c/convex-reconstruction-uncertain-flat-fields_aggrawal_2017.md), and flat fields per energy bin as a low-rank set [Bangsgaard et al. 2022](../sources/l/low-rank-flat-field-correction-spectral-ct_bangsgaard_2022.md).
- A faulty pixel draws a straight stripe in the sinogram and a ring in the volume. Stripes are removed by filters [Zou et al. 2025](../sources/r/ring-artifacts-stripe-classification-median-sinogram_zou_2025.md)
  or by fits [Shi et al. 2024](../sources/r/ring-artifacts-implicit-neural-representation-sinogram_shi_2024.md) [Wedekind et al. 2023](../sources/r/ring-artifact-correction-feature-sensitive_wedekind_2022.md) [Selim et al. 2022](../sources/s/sparsity-ring-artifact-elimination-ct_selim_2022.md) [Zhu et al. 2024](../sources/d/dual-domain-regularization-ring-artifact-ct_zhu_2024.md).
- Conditions and results are on [Flat fields and ring correction](flat-field-and-ring-correction.md).

### Bad pixels

- Bad-pixel correction is part of the detector calibration that precedes storage of the "original" image in one practice paper [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md).
- One stripe-removal method fits defective pixel responses together with the stripes [Shi et al. 2024](../sources/r/ring-artifacts-implicit-neural-representation-sinogram_shi_2024.md).
- The research found no readable source on detecting bad pixels; only a paywalled lead and an aggregator lead were seen.

### Detector lag

- Lag is a residual signal of several percent left in the frames after an exposure, caused largely by trapped charge in amorphous-silicon panels
  [Starman et al. 2012](../sources/d/detector-lag-forward-bias-a-si-flat-panel_starman_2012.md).
  - It causes ghosting in projections and a shading ("radar") artefact in [cone beam](../glossary/c.md#cone-beam) reconstructions.
  - The source adds a hardware step (forward bias) that fills the traps; residual lag at frames 2 and 100 fell by 70–88 % and the radar artefact by 48–81 %.
  - Only the abstract was read; the work is medical; it changes how the panel runs, so it cannot correct data already delivered.
- Software lag models by linear or nonlinear [deconvolution](../glossary/d.md#deconvolution) appear only in search snippets; no readable source describes them.

### Noise models for raw counts

- Raw counts can be modelled as Poisson (photon) noise plus Gaussian (electronic) noise [Ding et al. 2018b](../sources/p/poisson-gaussian-statistical-ct-reconstruction_ding_2018.md).
  - The model also handles zero and negative readings, which break the usual log step ([log transform](../glossary/b.md#beer-lambert-law)).
  - The level of electronic noise is an input. Tests used 50–100 photons per ray; the origin is ultra-low-dose medical CT.
  - Scatter and beam hardening are not part of the model.
- A Poisson model with a [blank scan](../glossary/f.md#flat-field-correction) and a known background (scatter) term is the basis of one [polyenergetic reconstruction](../glossary/p.md#polyenergetic-reconstruction) [Elbakri & Fessler 2002](../sources/p/polyenergetic-statistical-reconstruction_elbakri_2002.md).

### Drift and focal spot

- Thermal drift moves the focal spot and distorts the manipulator during a scan, so projections shift against each other [de Oliveira et al. 2014](../sources/t/thermal-drift-geometric-errors-ct_deoliveira_2014.md).
  - A re-taken first projection at the end gives the shift, spread over all projections in proportion; sphere [roundness](../glossary/r.md#roundness) error fell (abstract only, no numbers).
- On one 450 kV system, changing the focal spot from 0.4 to 1.0 mm changed the [resolution](../glossary/r.md#resolution) (MTF) by only about 5 %; [detector cross-talk](../glossary/d.md#detector-cross-talk) was the larger blur [Karimi et al. 2022](../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md).
- A ball-phantom calibration names focal-spot drift as future work [Zhao et al. 2015a](../sources/g/geometric-parameters-two-piece-ball-micro-ct_zhao_2015.md).

### Scatter

- [Scattered photons](../glossary/s.md#scatter) add a smooth background that causes [cupping](../glossary/c.md#cupping) and streaks and blurs edges; the full account is on [Scatter estimation and correction](scatter-estimation-and-correction.md).
- Method families found: [scatter kernel superposition](../glossary/s.md#scatter-kernel-superposition) [Sun et al. 2025](../sources/s/scatter-correction-microfocus-dual-source_sun_2025.md); a learned estimate from projections plus a first reconstruction [Iskender & Bresler 2021](../sources/s/scatter-correction-physics-inspired-deep-learning_iskender_2021.md);
  a scatter model inside polyenergetic reconstruction [Mason et al. 2018](../sources/p/polyenergetic-scatter-model-fusion-cbct_mason_2018.md); [blind deconvolution](../glossary/b.md#blind-deconvolution) [Xie & Yan 2016](../sources/s/scatter-correction-regularized-deconvolution-cbct_xie_2016.md).
- Physics and hardware measurements for industrial energies are in four further sources, also on the sub-page
  [Lifton et al. 2025](../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) [Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) [Bhatia 2016](../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md) [Tisseur et al. 2018](../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md).

### Beam hardening and the X-ray spectrum

- [Beam hardening](../glossary/b.md#beam-hardening) makes attenuation grow less than linearly with thickness; [beam-hardening linearisation](../glossary/b.md#beam-hardening-linearisation) maps measured values back onto a straight line.
- A review of industrial correction families states that multi-material correction without knowledge of spectrum or materials remains open [Ahmed & Song 2018](../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md).
- A thesis compared linearisation, segmentation-based linearisation, dual energy and iterative correction on industrial [phantoms](../glossary/p.md#phantom) [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md).
  - As stated there, linearisation reduced artefacts only near the dense material; dual energy was the most sensitive to a wrong spectrum.
- Reprojection methods that estimate the spectrum from the data belong to [stage E (volume artefact correction)](E-volume-artefact-correction.md) [Van Gompel et al. 2011](../sources/i/iterative-beam-hardening-correction-ct_vangompel_2011.md) [Zhao et al. 2018](../sources/m/multi-material-beam-hardening-correction-ct_zhao_2018.md).
- XCal estimates the effective [X-ray spectrum](../glossary/x.md#x-ray-spectrum) (source, filters and detector) from scans of known objects at several voltages [Li et al. 2025](../sources/x/xcal-model-based-spectral-calibration_li_2025.md).
  - In simulation, the mean [normalised error](../glossary/n.md#normalised-error) of the spectrum was 0.00083–0.00168, against 0.0165–0.0324 for a baseline method.
- Models that put the spectrum into the reconstruction itself are on [Reconstruction (stage D)](D-reconstruction.md) [Elbakri & Fessler 2002](../sources/p/polyenergetic-statistical-reconstruction_elbakri_2002.md) [Gu & Dogandžić 2015](../sources/p/polychromatic-reconstruction-mass-attenuation-spectrum_gu_2015.md).

## Open-source tools

- [RTK](../software/rtk.md) (Apache-2.0): gain (flat and dark), lag, scatter-glare and incident-intensity corrections.
- [tomopy](../software/tomopy.md) (BSD-style Argonne licence; modified versions must be marked): flat and dark normalisation, many stripe-removal filters, detector-distortion correction.
- [CIL](../software/cil.md) (Apache-2.0): normaliser and ring remover.
- [LEAP](../software/leap.md) (MIT): outlier correction, detector deblur, ring removal, scatter correction.
- [mbircone](../software/mbircone.md) (BSD-3-Clause; distribution statement and citation request): handling of defective pixels.
- [CTSimU toolbox](../software/ctsimu-toolbox.md) (Apache-2.0): flat-field correction; [XCal](../software/xcal.md) (BSD-3-Clause): spectral estimate.
- No open code was found for drift or focal-spot estimation, or for bad-pixel detection beyond outlier filters.
  Beyond LEAP's multi-material correction and XCal's spectral estimate, the tool survey found no general beam-hardening linearisation with phantom fitting.

## Uncertainty

- One reconstruction model carries the uncertainty of the flat field into the volume; under normal exposure its effect is stated to be small [Aggrawal et al. 2017](../sources/c/convex-reconstruction-uncertain-flat-fields_aggrawal_2017.md).
- The [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction) concept sketches dark/flat and scatter-estimate uncertainty as perturbed projections; only geometry was carried out [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md).
- In a hole-plate simulation, gain-correction residuals gave the largest single deviation, about 0.018 mm, and focal-spot blur about 0.016 mm
  [Yosifov et al. 2026](../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md).
- Where the chain breaks: [D1 (corrected projections)](../data-levels/D1-corrected-projections.md) loses the raw noise statistics and the record of which corrections were applied. No source states how a system records them.

## Gaps and open questions

- No readable source on lag, afterglow or burn-in of industrial panels, or on bad-pixel detection.
- No readable source estimates drift or focal-spot movement from projections, or the noise parameters (photon transfer) of industrial panels.
- [Photon-counting detector](../glossary/p.md#photon-counting-detector) corrections are covered by one neutron data set only.
- Monte Carlo scatter workflows (gVXR, Geant4) were not studied as correction tools.
- Many sources use medical phantoms or [synchrotron](../glossary/s.md#synchrotron) data; transfer to laboratory industrial scanners is stated by the authors only for some.
- Only a few sources judge a correction by its effect on measured dimensions.
- Which corrections a system applies before exporting [D1 (corrected projections)](../data-levels/D1-corrected-projections.md), and whether it records them, is open.
- Not read (paywalled or blocked): a multi-point flat field for industrial CT (Lifton & Liu 2019); dynamic (eigen) flat fields (Van Nieuwenhove 2015); a stripe-removal paper (Vo 2018).
- Also not read: a two-part scatter correction review (Rührnschopf & Klingenbeck 2011); an industrial cone-beam scatter solver (Shiroma); a Chinese review (Zhang 2009); Lifton's 2015 thesis.

## See also

- [Flat fields and ring correction](flat-field-and-ring-correction.md) and [Scatter estimation and correction](scatter-estimation-and-correction.md) — sub-pages of this stage.
- [Geometry calibration (stage C)](C-geometry-calibration.md) — the other projection-side stage, also needing raw data.
- [Reconstruction (stage D)](D-reconstruction.md) — where several corrections are built into the reconstruction model.
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md) — beam hardening, rings, scatter and metal artefacts corrected on or via the volume.
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md) and [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md) — the data levels this stage works on.
- [X-ray detector physics](../topics/xray-physics-and-material-limits/xray-detector-physics.md) — detector effects behind these corrections.
- [Scatter physics](../topics/xray-physics-and-material-limits/scatter-physics.md) and [spectrum estimation](../topics/xray-physics-and-material-limits/spectrum-estimation-from-transmission.md) — scatter, and the spectrum that linearisation needs.
- [Photon statistics, noise and photon starvation](../topics/xray-physics-and-material-limits/photon-statistics-and-noise.md) — counting statistics behind the noise models.

## Sources

- [Aggrawal et al. 2017](../sources/c/convex-reconstruction-uncertain-flat-fields_aggrawal_2017.md) — A convex reconstruction model for X-ray tomographic imaging with uncertain flat-fields
- [Ahmed & Song 2018](../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md) — A Review of Common Beam Hardening Correction Methods for Industrial X-ray Computed Tomography
- [Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) — Quantifying the effect of X-ray scattering for data generation in real-time defect detection
- [Bangsgaard et al. 2022](../sources/l/low-rank-flat-field-correction-spectral-ct_bangsgaard_2022.md) — Low-rank flat-field correction for artifact reduction in spectral computed tomography
- [Bhatia 2016](../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md) — Scattering correction in cone beam tomography using continuously thickness-adapted kernels
- [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md) — Development of Beam Hardening Correction Algorithms for Industrial Computed Tomography
- [CIL](../software/cil.md)
- [Croton et al. 2018](../sources/p/pixelwise-response-correction-ring-artifact_croton_2018.md) — A simple, pixel-wise response correction for ring artifact removal in both absorption and phase contrast X-ray computed tomography
- [CTSimU toolbox](../software/ctsimu-toolbox.md)
- [de Oliveira et al. 2014](../sources/t/thermal-drift-geometric-errors-ct_deoliveira_2014.md) — Characterization and Correction of Geometric Errors Induced by Thermal Drift in CT Measurements
- [Ding et al. 2018b](../sources/p/poisson-gaussian-statistical-ct-reconstruction_ding_2018.md) — Statistical image reconstruction using mixed Poisson-Gaussian noise model for X-ray CT. arXiv:1801.09533
- [Elbakri & Fessler 2002](../sources/p/polyenergetic-statistical-reconstruction_elbakri_2002.md) — Statistical image reconstruction for polyenergetic X-ray computed tomography
- [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) — Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography
- [Gu & Dogandžić 2015](../sources/p/polychromatic-reconstruction-mass-attenuation-spectrum_gu_2015.md) — Polychromatic X-ray CT image reconstruction and mass-attenuation spectrum estimation
- [Iskender & Bresler 2021](../sources/s/scatter-correction-physics-inspired-deep-learning_iskender_2021.md) — Scatter correction in X-ray CT by physics-inspired deep learning
- [Karimi et al. 2022](../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md) — Spatial Resolution and Cross-Talk with a Flat Panel
- [LEAP](../software/leap.md)
- [Li et al. 2025](../sources/x/xcal-model-based-spectral-calibration_li_2025.md) — XCal: model-based approach to X-ray CT spectral calibration
- [Lifton et al. 2025](../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) — Performance of a focused 2D anti-scatter grid for industrial X-ray computed tomography
- [Mason et al. 2018](../sources/p/polyenergetic-scatter-model-fusion-cbct_mason_2018.md) — Quantitative cone-beam CT reconstruction with polyenergetic scatter model fusion
- [mbircone](../software/mbircone.md)
- [RTK](../software/rtk.md)
- [Selim et al. 2022](../sources/s/sparsity-ring-artifact-elimination-ct_selim_2022.md) — Sparsity-based method for ring artifact elimination in computed tomography
- [Shi et al. 2024](../sources/r/ring-artifacts-implicit-neural-representation-sinogram_shi_2024.md) — Ring artifacts removal based on implicit neural representation of sinogram data
- [Starman et al. 2012](../sources/d/detector-lag-forward-bias-a-si-flat-panel_starman_2012.md) — A forward bias method for lag correction of an a-Si flat panel detector
- [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md) — 数字射线成像中原始图像数据的定义与保存 [Definition and preservation of original digital image data in digital radiography]
- [Sun et al. 2025](../sources/s/scatter-correction-microfocus-dual-source_sun_2025.md) — A comprehensive scatter correction model for micro-focus dual-source imaging systems: combining ambient, cross, and forward scatter
- [Tisseur et al. 2018](../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md) — Evaluation of a scattering correction method for high energy tomography
- [tomopy](../software/tomopy.md)
- [Van Gompel et al. 2011](../sources/i/iterative-beam-hardening-correction-ct_vangompel_2011.md) — Iterative correction of beam hardening artifacts in CT. Medical Physics 38(S1):S36-S49
- [Vågberg et al. 2017](../sources/r/ring-artifact-removal-scintillator-variations_vagberg_2017.md) — Removal of ring artifacts in microtomography by characterization of scintillator variations
- [Wedekind et al. 2023](../sources/r/ring-artifact-correction-feature-sensitive_wedekind_2022.md) — Feature-Sensitive Ring Artifact Correction for Computed Tomography
- [XCal](../software/xcal.md)
- [Xie & Yan 2016](../sources/s/scatter-correction-regularized-deconvolution-cbct_xie_2016.md) — Scattering correction based on regularization de-convolution for Cone-Beam CT. arXiv:1604.01581
- [Yosifov et al. 2026](../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md) — Investigating the influence of individual physical effects on dimensional measurement deviations using XCT simulations
- [Zhao et al. 2015a](../sources/g/geometric-parameters-two-piece-ball-micro-ct_zhao_2015.md) — Geometric parameters estimation and calibration in cone-beam micro-CT. Sensors 15(9):22811-22825
- [Zhao et al. 2018](../sources/m/multi-material-beam-hardening-correction-ct_zhao_2018.md) — Multi-materials beam hardening artifacts correction for computed tomography (CT) based on X-ray spectrum estimation
- [Zhu et al. 2024](../sources/d/dual-domain-regularization-ring-artifact-ct_zhu_2024.md) — A Dual-domain Regularization Method for Ring Artifact Removal of X-ray CT. arXiv:2403.08247
- [Zou et al. 2025](../sources/r/ring-artifacts-stripe-classification-median-sinogram_zou_2025.md) — Ring artifacts correction method in X-ray computed tomography based on stripe classification and removal in sinogram images

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row B
- [areas/T08/digest.md](../../areas/T08/digest.md) — topics 1–4; data levels needed; coverage and gaps; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 2.1 row B and the "B:" source list; § 3.1 step 3; § 3.2 step 3; § 4.1 bullet on physical contributors (gain correction and focal-spot blur only); § 5.2 projection side and D1; § 5.3 flat-field and scatter rows; § 5.4; § 6
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T08 (B); § 5.1 block T08 (P0-08)
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; topic "Projection-side correction (B)"

<!-- referenced-by:start -->
## Referenced by

- [Acquisition metadata for CT metrology](../topics/ct-data-formats/ct-acquisition-metadata.md)
- [Beam-hardening correction and material data](beam-hardening-reprojection-and-material-data.md)
- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [CT data formats and metadata](../topics/ct-data-formats/README.md)
- [Disagreements between sources, and key years](../about/source-disagreements-and-key-years.md)
- [Estimating the effective spectrum from tube data and transmission measurements](../topics/xray-physics-and-material-limits/spectrum-estimation-from-transmission.md)
- [Flat fields and ring correction](flat-field-and-ring-correction.md)
- [Focal spot, geometric unsharpness and source stability](../topics/xray-physics-and-material-limits/focal-spot-and-source-stability.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Geometry calibration (stage C)](C-geometry-calibration.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: T](../glossary/t.md)
- [Measuring resolution and noise](resolution-and-noise-measurement.md)
- [Overview](../start/overview.md)
- [Phase-contrast edge effects](phase-contrast-edge-effects.md)
- [Photon statistics, noise and photon starvation](../topics/xray-physics-and-material-limits/photon-statistics-and-noise.md)
- [Processing stages](README.md)
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reconstruction (stage D)](D-reconstruction.md)
- [Scale correction (stage G)](G-scale-correction.md)
- [Scan planning (stage A)](A-scan-planning.md)
- [Scatter estimation and correction](scatter-estimation-and-correction.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md)
- [X-ray detector physics](../topics/xray-physics-and-material-limits/xray-detector-physics.md)
- [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md)
<!-- referenced-by:end -->
