[Home](../README.md) › [Stages](README.md) › M — Multi-scan fusion

# Multi-scan fusion (stage M)

Multi-scan [fusion](../glossary/d.md#data-fusion) combines several measurements of one part: CT scans in different orientations, at different energies or [resolutions](../glossary/r.md#resolution), or CT together with [tactile](../glossary/t.md#tactile-measurement) or optical data.
Each scan sees some regions badly, through artefacts, limited resolution or lower accuracy, and fusion aims to take each region from the data that see it best.

Previous: [stage L (registration)](L-registration.md) · Next: [stage N (dimensional evaluation)](N-dimensional-evaluation.md) · Works on: [D0 (raw projections)](../data-levels/D0-raw-projections.md), [D1 (corrected projections)](../data-levels/D1-corrected-projections.md) (joint reconstruction); [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) (fusion of volumes); [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md) (fusion of points)

## In brief

- Fusion needs the data sets in one coordinate system first; that is [stage L (registration)](L-registration.md).
- Scans of one part in several orientations can be fused inside the reconstruction, from all [projections](../glossary/p.md#projection), or afterwards as registered volumes.
- Low- and high-energy scans have been fused by edge-weighted averaging of the two volumes, or reconstructed jointly.
- Scans at several resolutions appear in the record as separate analyses or as training pairs, not as fused results.
- A dense optical [point cloud](../glossary/p.md#point-cloud) has been corrected with sparse, more accurate points through a [Gaussian process](../glossary/g.md#gaussian-process) model; no source does this with CT.
- No source states a reduced [measurement uncertainty](../glossary/m.md#measurement-uncertainty) from fusion, and no packaged open fusion tool was found.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): [joint reconstruction](../glossary/j.md#joint-reconstruction) of several poses or energies from their projections, with the pose transform inside the forward model.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D0.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): mean, minimum, maximum or weighted fusion of registered volumes; edge-weighted fusion of two energies; pairs of volumes at two resolutions.
  The joint projection-domain reconstruction is lost.
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): no source. [Intensity-based registration](../glossary/i.md#intensity-based-registration) assumes [grey values](../glossary/g.md#grey-value) that match across scans.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): a Gaussian-process model of the residuals between a dense and a sparse data set; weighting by [covariance](../glossary/c.md#covariance).

## Method families

### Scans in several orientations

- Scanning in several orientations is [multi-orientation tomography](../glossary/m.md#multi-orientation-tomography). Its CT sources aim at fewer artefacts or fewer views, not at lower [uncertainty](../glossary/u.md#uncertainty).
- One study scanned objects reoriented by hand, without a multi-axis stage [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md).
  - First reconstructions were registered (moments, then [mutual information](../glossary/m.md#mutual-information)); all projections were then reconstructed together, each scan with its own transform.
  - Compared: weighted fusion of separate [FDK](../glossary/f.md#fdk-algorithm) volumes, [SIRT](../glossary/a.md#algebraic-reconstruction), [penalised weighted least squares](../glossary/p.md#penalised-likelihood) (PWLS) and a robust Student's t variant.
  - Weighted FDK fusion: [segmentation](../glossary/s.md#segmentation) error fell from 16 % to 5 % with more projections and orientations.
  - PWLS reached 1 % error with complete three-axis simulated data; at a fixed total of projections, more axes gave less error.
  - Real objects: a circuit board, a light bulb and a 9 V battery, in two nearly orthogonal orientations.
  - Dual-axis case: PWLS 2 % error against 9 % misclassified pixels for the FDK-based route (as stated; the record marks the 2 % as simulated).
  - The object must stay rigid and unchanged between mounts; FDK fusion needs full projection sets.
- [Consensus equilibrium](../glossary/c.md#consensus-equilibrium) reconstructs several poses jointly without one combined system matrix [Yang et al. 2022](../sources/m/multi-pose-fusion-sparse-view-consensus-equilibrium_yang_2022.md).
  - Each pose is an agent whose data term is mapped into a common frame through its rigid transform; a denoiser acts as the prior.
  - Standard single-pose reconstruction code and an off-the-shelf [registration](../glossary/r.md#registration) tool are enough.
  - Simulation, two poses 30° apart, [sparse views](../glossary/s.md#sparse-view-ct): [normalised root-mean-square error](../glossary/n.md#normalised-root-mean-square-error) 0.1288, against 0.1454 and 0.1690 for single-pose [model-based iterative reconstruction](../glossary/m.md#model-based-iterative-reconstruction).
  - Single-pose [plug-and-play](../glossary/p.md#plug-and-play-prior) gave 0.1687 and 0.1853. [Interpolation](../glossary/i.md#interpolation) makes the inverse transform inexact.
- A follow-up weights each voxel, so that regions spoiled by [metal artefacts](../glossary/m.md#metal-artefact) in one pose take their value from the other [Yang et al. 2024](../sources/p/pixel-weighted-multi-pose-fusion-metal-artifact_yang_2024.md).
  - Real cone-beam data: a plastic part with four removable metal discs, two poses with 900 and 1150 views, 0.254 mm detector pitch.
  - It gave the strongest artefact reduction of the variants compared (authors); results are pictures, not a quantitative table.
  - The weights depend on a metal mask; the pose registration is assumed known.
- Image-domain fusion of registered volumes (mean, minimum or maximum, weighted sum) is named in these papers as the simpler alternative.
- Pose dependence is documented: a [hole plate](../glossary/h.md#hole-plate) scanned at 0°, 45° and 90° showed a larger spread at 0° [Corcoran et al. 2016](../sources/x/xct-performance-observations-holeplate_corcoran_2016.md).
- For tactile [coordinate measuring machines](../glossary/c.md#coordinate-measuring-machine) (CMMs), a technical specification estimates uncertainty from measurements in several workpiece orientations [ISO/TS 15530-2:2026](../sources/i/iso-ts-15530-2-multiple-orientations_iso_2026.md).
  It was not read.
- Not read (paywalled or blocked): orientation choice by simulated projections with multi-material fusion (2025), multiple-orientation uncertainty studies (2021, 2023), a 14-orientation study, and joint multi-position reconstruction by Herl et al.

### Scans at several energies

- In one [dual-energy CT](../glossary/d.md#dual-energy-ct) workflow, low- and high-energy volumes are registered and averaged with weights in the edge regions [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md).
  - The weights are limited by the difference between the two volumes; results are on [Multi-material interfaces](multi-material-interfaces.md).
- Images at several energies can also be reconstructed jointly from sparse, noisy projections [Cheng et al. 2019](../sources/m/multi-energy-ct-nonlocal-total-nuclear-generalized-variation_cheng_2019.md).
  - A [total nuclear variation](../glossary/t.md#total-nuclear-variation) regulariser couples the energy channels, so that they share structure.
  - The channels must already be registered; tests used medical-style data.
- Not read: non-linear fusion of dual-energy projections for industrial parts; gap measurement in multi-material parts with dual energy.

### Scans at several resolutions

- Large fibre-composite parts were scanned by [region-of-interest CT](../glossary/r.md#region-of-interest-ct) at several [voxel sizes](../glossary/v.md#voxel-size), down to about 10 µm [Baranowski et al. 2020](../sources/l/local-fibre-orientation-roi-ct_baranowski_2020.md).
  - Each region was analysed separately with a [structure tensor](../glossary/s.md#structure-tensor) method; the volumes were not registered or fused.
- Scans of a rock sample at 6 and 2 µm were registered and used as pairs to train a [super-resolution](../glossary/s.md#super-resolution) network [Jackson et al. 2022](../sources/m/multi-resolution-micro-ct-deep-learning-multiscale_jackson_2022.md).
  - Training data: registered low- and high-resolution volumes of two rock cores; the network then enlarges large low-resolution volumes.
  - [Defects](../glossary/d.md#defect) of the high-resolution scans partly carry into the result. Super-resolution is covered on [Noise and resolution (stage F)](F-noise-and-resolution.md).
- A cascade registration of micro-CT volumes at several resolutions was paywalled; no dedicated source on [stitching](../glossary/s.md#stitching) industrial CT scans was found.

### CT with tactile or optical data

- One method fuses a dense, less accurate data set with a sparse, more accurate one [Ding et al. 2020](../sources/g/gp-multisensor-fusion-complex-surfaces_ding_2020.md).
  - The data sets are first registered with an adaptive distance function and a [robust M-estimator](../glossary/r.md#robust-estimator).
  - A Gaussian process then models the residuals between them and corrects the local bias of the dense set; the aim is trueness, not density.
  - Data: [structured-light scanning](../glossary/s.md#structured-light-scanning) plus CMM-type points; no CT. Only two data sets; sensor uncertainties are not used as priors.
- This is [multi-sensor coordinate metrology](../glossary/m.md#multi-sensor-coordinate-metrology). Further Gaussian-process fusion papers for CMM data were paywalled or blocked.
- The research found no [Kalman filter](../glossary/k.md#kalman-filter) formulation for fusing CT with tactile data.

### Statistics for combining results

- A [decision tree](../glossary/d.md#decision-tree) chooses the model for combining laboratory results in [key comparisons](../glossary/k.md#key-comparison): weighted average, weighted median or Bayesian hierarchical models [Possolo et al. 2021a](../sources/d/decision-tree-key-comparisons_possolo_2021.md).
- A Bayesian model predicts final-inspection results and their uncertainty from in-process measurements [Papananias et al. 2019](../sources/b/bayesian-part-quality-multistage_papananias_2019.md).
- Neither is a fusion algorithm for point clouds or volumes.

## Open-source tools

- Joint reconstruction code used by the sources: [ASTRA Toolbox](../software/astra-toolbox.md) (GPL-3.0), [mbircone](../software/mbircone.md) (BSD-3-Clause; includes multi-agent consensus reconstruction) and [svmbir](../software/svmbir.md) (BSD-3-Clause).
- Registration before fusion uses the tools listed on [Registration (stage L)](L-registration.md).
- No open code was found for fusing registered volumes or point sets, with or without uncertainty.

## Uncertainty

- The orientation studies report artefact reduction, not reduced measurement uncertainty.
- The Gaussian-process fusion gives a model of the residuals, but uses no prior sensor uncertainties.
- A fusion that weights CT points would need an uncertainty per surface point; the record holds probabilistic surfaces such as [probabilistic marching cubes](../glossary/p.md#probabilistic-marching-cubes) and a Gaussian-process surface reconstruction [Sellán & Jacobson 2022](../sources/s/stochastic-poisson-surface-reconstruction_sellan_2022.md).
  No source joins them to a fusion method.

## Gaps and open questions

- CT with tactile data under an uncertainty model: only optical plus CMM fusion was readable.
- Multi-orientation CT with uncertainty statements or orientation optimisation: mostly blocked.
- Fusion of post-processed or 8-bit volumes: no source. Non-rigid or thermal change between scans: the sources assume rigid objects.
- Not covered by the research: Kalman and information-filter formulations; German theses on multi-position CT.

## See also

- [Registration (stage L)](L-registration.md) — aligning the data sets before fusion.
- [Reconstruction (stage D)](D-reconstruction.md) — where joint reconstruction of several scans sits.
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md) — other routes against metal artefacts.
- [Multi-material interfaces](multi-material-interfaces.md) — dual-energy fusion for parts made of several materials.
- [Uncertainty (stage Q)](Q-uncertainty.md) — how fused results would enter an uncertainty statement.
- [Comparing and combining measurement results](../topics/uncertainty-and-conformity/comparing-and-combining-results.md) — statistics for comparing and combining results of several measurements.
- [Material discrimination, dual energy and photon counting](../topics/xray-physics-and-material-limits/material-discrimination-and-spectral-detection.md) — dual energy and photon counting, the physics behind scans at several energies.

## Sources

- [ASTRA Toolbox](../software/astra-toolbox.md)
- [Baranowski et al. 2020](../sources/l/local-fibre-orientation-roi-ct_baranowski_2020.md) — Local Fiber Orientation from X-ray Region-of-Interest Computed Tomography of large Fiber Reinforced Composite Components
- [Cheng et al. 2019](../sources/m/multi-energy-ct-nonlocal-total-nuclear-generalized-variation_cheng_2019.md) — Multi-energy CT reconstruction using nonlocal total nuclear generalized variation
- [Corcoran et al. 2016](../sources/x/xct-performance-observations-holeplate_corcoran_2016.md) — Observations on the performance of X-ray computed tomography for dimensional metrology
- [Ding et al. 2020](../sources/g/gp-multisensor-fusion-complex-surfaces_ding_2020.md) — A Multisensor Data Fusion Method Based on Gaussian Process Model for Precision Measurement of Complex Surfaces
- [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md) — Analysis and Visualization of Industrial CT Data
- [ISO/TS 15530-2:2026](../sources/i/iso-ts-15530-2-multiple-orientations_iso_2026.md) — ISO/TS 15530-2:2026 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 2: Use of multiple workpiece orientations and calibrated simple …
- [Jackson et al. 2022](../sources/m/multi-resolution-micro-ct-deep-learning-multiscale_jackson_2022.md) — Deep learning of multi-resolution X-Ray micro-CT images for multi-scale modelling
- [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md) — Registration-based multi-orientation tomography
- [mbircone](../software/mbircone.md)
- [Papananias et al. 2019](../sources/b/bayesian-part-quality-multistage_papananias_2019.md) — A Bayesian framework to estimate part quality and associated uncertainties in multistage manufacturing
- [Possolo et al. 2021a](../sources/d/decision-tree-key-comparisons_possolo_2021.md) — Decision Tree for Key Comparisons
- [Sellán & Jacobson 2022](../sources/s/stochastic-poisson-surface-reconstruction_sellan_2022.md) — Stochastic Poisson Surface Reconstruction
- [svmbir](../software/svmbir.md)
- [Yang et al. 2022](../sources/m/multi-pose-fusion-sparse-view-consensus-equilibrium_yang_2022.md) — Multi-Pose Fusion for Sparse-View CT Reconstruction Using Consensus Equilibrium
- [Yang et al. 2024](../sources/p/pixel-weighted-multi-pose-fusion-metal-artifact_yang_2024.md) — Pixel-weighted Multi-pose Fusion for Metal Artifact Reduction in X-ray Computed Tomography

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row M
- [areas/T04/digest.md](../../areas/T04/digest.md) — overview; topics 7–10; data-level requirements; gaps; saturation; terminology; cross-references
- [overviews/T12.md](../../overviews/T12.md) — § 2.4 row M and the "M:" source list; § 3.1 steps 5 and 10; § 3.3 step 11; § 3.4 step 8; § 3.5 step 5; § 5.1; § 5.2; § 5.3; § 5.4; § 6.2
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T04; § 5.1 block T04
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table (ASTRA Toolbox, mbircone, svmbir)

<!-- referenced-by:start -->
## Referenced by

- [Comparing and combining measurement results](../topics/uncertainty-and-conformity/comparing-and-combining-results.md)
- [Datum and best-fit alignment](datum-and-best-fit-alignment.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Disagreements between sources, and key years](../about/source-disagreements-and-key-years.md)
- [Gaps and open questions](../threads/gaps-and-open-questions.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: J](../glossary/j.md)
- [Glossary: K](../glossary/k.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: T](../glossary/t.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Pipeline from D2, steps 8 to 14](../data-levels/pipeline-from-d2-steps-8-to-14.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Registration (stage L)](L-registration.md)
- [Scan planning (stage A)](A-scan-planning.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
