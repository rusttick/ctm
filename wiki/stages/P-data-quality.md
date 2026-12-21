[Home](../README.md) › [Stages](README.md) › P — Data quality and limits

# Data quality and limits (stage P)

This stage judges how good the CT data are for a measurement: how much contrast and noise they hold, how sharp the edges are, where artefacts spoil them, and what is too small to be seen.
Knowing these limits is part of the measurement, because a result taken from a region the data cannot support should carry low confidence or be flagged.

Previous: [stage O (defects, voids and fill)](O-defects-voids-fill.md) · Next: [stage Q (uncertainty)](Q-uncertainty.md) · Works on: every data level, [D0 (raw projections)](../data-levels/D0-raw-projections.md) to [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md), as a check beside the main chain; the stage map tags it D0–D3, and the research found no source for quality indicators at D4

## In brief

- The indicators found are the [contrast-to-noise ratio](../glossary/c.md#contrast-to-noise-ratio), the fraction of the beam that gets through the part, the [noise power spectrum](../glossary/n.md#noise-power-spectrum), edge sharpness as a [modulation transfer function](../glossary/m.md#modulation-transfer-function), and [detail detectability](../glossary/d.md#detail-detectability).
- A [local quality value](../glossary/l.md#local-quality-value) rates each surface point from the [grey values](../glossary/g.md#grey-value) around it; it flags doubtful points but is not an [uncertainty](../glossary/u.md#uncertainty).
- One guideline states [detectability limits](../glossary/d.md#detectability-limit) in voxels and contrast: at least 2–3 voxels across and a contrast-to-noise ratio of at least 3.
- [Resolution](../glossary/r.md#resolution) is not the same everywhere in the scan volume: one study found it lower at the edge of the rotary table than on the axis.
- Reconstructions that return a spread per [voxel](../glossary/v.md#voxel) give an uncertainty map, but no exported volume in the record carries one.
- No source maps material and thickness to a confidence value that travels with the result, and no open code flags unreliable regions.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): contrast-to-noise ratio on [projections](../glossary/p.md#projection), used to choose scan settings; a threshold on [relative transmission](../glossary/r.md#relative-transmission); [photon starvation](../glossary/p.md#photon-starvation); noise-model parameters from raw counts.
  Every D2 indicator is also open, on one's own reconstruction.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D0, except indicators that need the raw counts.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): per-point local quality value; local contrast-to-noise ratio; modulation transfer function and [structural resolution](../glossary/s.md#structural-resolution); detectability limits; reconstruction-uncertainty maps, if the reconstruction gives a spread; simulated [probability of detection](../glossary/p.md#probability-of-detection).
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): the same indicators can be computed, but they then describe the post-processed data, not the scanner.
  No source re-derives for D3 the detectability limits stated for unfiltered volumes.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): no source. The grey values are gone, so none of the indicators above can be computed; only the whole chain can be tested with artefacts ([stage R (calibration and verification workflows)](R-calibration-and-verification.md)).

## Method families

### Contrast, noise and transmission

- A [designed experiment](../glossary/d.md#design-of-experiments) on a [carbon-fibre polymer](../glossary/f.md#fibre-reinforced-polymer) used the contrast-to-noise ratio on projections to choose voltage, filter, [exposure time](../glossary/e.md#exposure-time) and distance [Casaccia et al. 2024](../sources/c/ct-parameter-optimization-cnr-cfrp_casaccia_2024.md).
  - The model reached R² 97.1 %; the goal was contrast, not dimensional accuracy.
- The relative transmission I/I0 was tested as a predictor of measurement quality in metal–polymer assemblies [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md).
  - Polymer features sat inside hollow aluminium or steel cylinders sized for I/I0 of 0.08, 0.16, 0.24 and 0.48.
  - Higher transmission went with better contrast-to-noise ratio and smaller deviations, in simulation and in real scans.
  - At the threshold I/I0 ≈ 0.16, deviations were up to about 3 times larger than with about 33 % more transmission.
  - Steel gave more noise than aluminium at the same I/I0, so equal transmission does not give equal quality across materials.
- Photon starvation is covered on [Photon statistics, noise and photon starvation](../topics/xray-physics-and-material-limits/photon-statistics-and-noise.md).
- The noise power spectrum from two identical scans changed with the number of views, voltage, object diameter and slice position [Ghani et al. 2017](../sources/n/noise-power-micro-ct-system_ghani_2017.md).
  Measurement methods are on [Measuring resolution and noise](resolution-and-noise-measurement.md).

### Edge sharpness and resolution

- Two tubes scanned together, one on the rotation axis and one at the edge of the table, gave different modulation transfer functions [Shan et al. 2026](../sources/n/non-uniform-spatial-resolution-xct-mtf_shan_2026.md).
  - The wavelength at 10 % modulation was 88.5 µm at the centre and 97.3 µm at the edge, in a physical scan with 40 µm voxels.
  - The authors plan to turn this into an uncertainty contribution; one geometry only.
- The German guideline for testing CT measuring systems has an annex on structural resolution for dimensional measurement [VDI/VDE 2630-1.3](../sources/v/vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011.md).
- A European project defines image quality by the modulation transfer function, the contrast discrimination function and the [contrast-detail diagram](../glossary/c.md#contrast-detail-diagram), aiming at a draft standard on [detail detection sensitivity](../glossary/d.md#detail-detectability) [Obaton et al. 2025](../sources/i/image-quality-ct-standardisation_obaton_2025.md).
  - A 50 mm ceramic disc at 44.6 µm voxels gave detection limits of 80.3 and 84.7 µm under two [beam-hardening corrections](../glossary/b.md#beam-hardening-correction).
  - A 32 mm disc at 8.6 µm voxels gave 24.9 µm. The uncertainty of these figures was not yet evaluated.
- Detail detectability was predicted from the contrast-detail diagram and tested on aluminium discs with 50–250 µm holes [Ewert et al. 2023](../sources/d/detail-detectability-ct-hole-phantoms_ewert_2023.md).
  The limit depends on the ray path length and on the shape of the indication.

### Artefact indicators and per-point quality

- The local quality value scores each surface point from the sharpness and symmetry of the grey-value edge along its normal, or from the evenness of grey values beside it [Fleßner et al. 2014a](../sources/l/local-quality-value-surface-points-ct_flessner_2014.md).
  - Low values marked points spoiled by [streaks](../glossary/s.md#streak-artefact), rounded edges, long [penetration lengths](../glossary/p.md#penetration-length) and contact with a fixture.
  - How the value relates to dimensional error is not quantified.
  - The paper names further indicators for whole volumes: a histogram criterion, the entropy of grey values, a map of voxels changed by [metal artefact reduction](../glossary/m.md#metal-artefact-reduction), and a material-interface probability.
- Details are on [Uncertainty of the surface position](surface-position-uncertainty.md).
- The research found no open source on flags for unreliable regions or voxels, beyond the reconstruction-uncertainty maps below.

### Detectability limits

- The BDG P 203 guideline for cast parts states that the smallest detectable pore is at least 2–3 native [voxel sizes](../glossary/v.md#voxel-size), i.e. 8–27 voxels in 3D [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md).
  - It treats a contrast-to-noise ratio of at least 3 as reliable, citing ISO 15708-3, and checks resolution with a reference body placed at the part.
- Hit/miss probability of detection was computed on simulated scans with six [defect](../glossary/d.md#defect) types [Yosifov et al. 2023](../sources/d/defect-detectability-pod-traditional-dl_yosifov_2023.md).
  - Defects around 400 µm became hard to segment in noisy data; [neural networks](../glossary/c.md#convolutional-neural-network) found more defects than classical methods.
  - Faster scans with fewer projections are noisier, so limits must be set per scan setting.
- [Scatter](../glossary/s.md#scatter) changed the 90 % detectable size by under 5 % in most simulated cases, and by about 15 % (about 0.4 mm) where the [scatter-to-primary ratio](../glossary/s.md#scatter-to-primary-ratio) lay between 1 and 5 [Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md).
- All probability-of-detection material is on [Probability of detection](probability-of-detection.md).

### Uncertainty maps from the reconstruction

- [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction) keeps a lower and upper grey value per voxel [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md).
- [Variational Bayesian](../glossary/v.md#variational-bayes) reconstruction returns a posterior variance per voxel, for a region of interest only [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md).
- Both need projections and the uncertainty of the scanner geometry; details are on [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md).

### Material and penetration

- The project brief asks that confidence scale with the data: near 1 for the easiest material and near 0 for the hardest.
- The record holds pieces: the transmission threshold above, and material-dependent errors on calibrated aluminium gauges [Matsuzaki et al. 2015](../sources/m/material-dependent-xct-errors_matsuzaki_2015.md).
  - A [step cylinder](../glossary/s.md#step-cylinder) showed the [material influence](../glossary/m.md#material-influence); a [hole plate](../glossary/h.md#hole-plate) did not, because its penetration length did not vary.

## Open-source tools

- [CTSimU toolbox](../software/ctsimu-toolbox.md) (Apache-2.0): modulation transfer function from an edge or line, noise measurement, [flat-field correction](../glossary/f.md#flat-field-correction).
- [scikit-image](../software/scikit-image.md) (BSD-3-Clause) and [ITK](../software/itk.md) (Apache-2.0): generic image statistics for contrast-to-noise ratio and noise.
- Not found as open code: flags for unreliable regions, the local quality value, and estimation of probability of detection.

## Uncertainty

- The stage produces indicators and limits, not uncertainties; the local quality value is a flag.
- It can pass on per-voxel spreads from the reconstruction, which feed the [level-crossing probability](../glossary/l.md#level-crossing-probability) of [stage I (surface determination)](I-surface-determination.md).
- Where the chain breaks: no source turns an indicator into a [standard uncertainty](../glossary/s.md#standard-uncertainty) contribution; the resolution study names this as future work.

## Gaps and open questions

- Flags for unreliable regions: no open source.
- No quality indicators for data that enter as a mesh ([D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md)).
- Whether the I/I0 threshold holds for all materials, and how radiographic voltage-versus-thickness rules carry over to CT, are open.
- Detector scatter and glare relative to object scatter at 200–450 kV are not quantified.
- No mapping from material and thickness to a confidence value carried to the result.
- Much simulation and image-quality work from the CT conference series sits behind walls and was not read.

## See also

- [Probability of detection](probability-of-detection.md) — detection limits for defects, in full.
- [Measuring resolution and noise](resolution-and-noise-measurement.md) and [Noise and resolution (stage F)](F-noise-and-resolution.md) — how resolution and noise are measured and changed.
- [Uncertainty of the surface position](surface-position-uncertainty.md) — per-point quality and probabilities at the surface.
- [Uncertainty (stage Q)](Q-uncertainty.md) — what is done with these limits when an uncertainty is stated.
- [Material limits and measurement confidence](../topics/xray-physics-and-material-limits/material-limits-and-confidence.md) — what the research holds on making confidence scale with material and thickness.
- [Penetration limits and voltage selection](../topics/xray-physics-and-material-limits/penetration-limits-and-voltage-selection.md) — penetrable thickness and transmission thresholds.
- [Photon statistics, noise and photon starvation](../topics/xray-physics-and-material-limits/photon-statistics-and-noise.md) — counting statistics, noise and photon starvation.
- [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md) — image-quality and detail-detection tests in standards.
- [Objects for resolution, image quality and the focal spot](../topics/reference-objects/resolution-and-image-quality-objects.md) — test bodies for resolution and detectability.

## Sources

- [Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) — Quantifying the effect of X-ray scattering for data generation in real-time defect detection
- [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) — BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deut
- [Casaccia et al. 2024](../sources/c/ct-parameter-optimization-cnr-cfrp_casaccia_2024.md) — Design of an experimental approach based on the contrast-to-noise ratio measurement for X-ray computed tomography parameters optimization applied to a carbon …
- [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) — Bayesian iterative reconstruction methods for 3D X-ray computed tomography
- [CTSimU toolbox](../software/ctsimu-toolbox.md)
- [Ewert et al. 2023](../sources/d/detail-detectability-ct-hole-phantoms_ewert_2023.md) — Numerische Vorhersage der Detail-Erkennbarkeit durch menschliche Bewerter in der industriellen Computer-Tomographie [Numerical prediction of detail visibility by human …
- [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) — Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography
- [Fleßner et al. 2014a](../sources/l/local-quality-value-surface-points-ct_flessner_2014.md) — Evaluating and visualizing the quality of surface points determined from computed tomography volume data
- [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [Ghani et al. 2017](../sources/n/noise-power-micro-ct-system_ghani_2017.md) — Noise power characteristics of a micro computed tomography system
- [ITK](../software/itk.md)
- [Matsuzaki et al. 2015](../sources/m/material-dependent-xct-errors_matsuzaki_2015.md) — 幾何形状計測用X線CTにおける試料材質由来の寸法測定誤差に関する研究 [Detecting measurement error caused by object material for dimensional X-ray CT]
- [Obaton et al. 2025](../sources/i/image-quality-ct-standardisation_obaton_2025.md) — Determination of the image quality in computed tomography and its standardisation
- [scikit-image](../software/scikit-image.md)
- [Shan et al. 2026](../sources/n/non-uniform-spatial-resolution-xct-mtf_shan_2026.md) — Investigating non-uniformity of spatial resolution in X-ray computed tomography. euspen's 26th International Conference & Exhibition, Krakow, June 2026 (2-page paper, …
- [VDI/VDE 2630 Blatt 1.3:2011-12](../sources/v/vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011.md) — VDI/VDE 2630 Blatt 1.3:2011-12 — = VDI/VDE 2617 Blatt 13:2011-12 Leitfaden zur Anwendung von DIN EN ISO 10360 für Koordinatenmessgeräte mit CT-Sensoren / Guideline for …
- [Yosifov et al. 2023](../sources/d/defect-detectability-pod-traditional-dl_yosifov_2023.md) — Defect detectability analysis via probability of defect detection between traditional and deep learning methods in numerical simulations

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row P
- [areas/T01/digest.md](../../areas/T01/digest.md) — overview, topics 1 and 6; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 2.5 row P and its source list; § 3.1 step 9; § 3.3 step 5; § 3.4 step 5; § 3.5; § 4.1 "confidence scaling with material"; § 5.2 and § 5.4 items on P
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T01 (bearing on P); § 5.1 block T01 (P0-08 items)
- [PROJECT.md](../../PROJECT.md) — "Accuracy and confidence"
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table (CTSimU toolbox, scikit-image, ITK)

<!-- referenced-by:start -->
## Referenced by

- [Checking the quality of a supplied definition](../topics/cad-and-pmi-inputs/definition-quality-checking.md)
- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [CT standards and performance verification](../topics/ct-standards-and-verification/README.md)
- [Defects by material and process](../topics/defects-by-material-and-process/README.md)
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: R](../glossary/r.md)
- [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md)
- [Material limits and measurement confidence](../topics/xray-physics-and-material-limits/material-limits-and-confidence.md)
- [Objects for resolution, image quality and the focal spot](../topics/reference-objects/resolution-and-image-quality-objects.md)
- [Overview](../start/overview.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Probability of detection](probability-of-detection.md)
- [Processing stages](README.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Scan planning (stage A)](A-scan-planning.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty of the surface position](surface-position-uncertainty.md)
- [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md)
<!-- referenced-by:end -->
