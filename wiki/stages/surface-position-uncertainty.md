[Home](../README.md) › [Stages](README.md) › [I — Surface determination](I-surface-determination.md) › Uncertainty of the surface position

# Uncertainty of the surface position

Every surface point found in a CT volume carries some doubt about where the true surface lies.
This page gathers what the research found on describing that doubt point by point, from blur in the [projections](../glossary/p.md#projection) to probabilities computed from the volume.

## In brief

- Some reconstructions give a distribution of [grey values](../glossary/g.md#grey-value) per [voxel](../glossary/v.md#voxel) instead of a single value; these are the raw material for per-point [uncertainty](../glossary/m.md#measurement-uncertainty).
- [Probabilistic marching cubes](../glossary/p.md#probabilistic-marching-cubes) turn per-voxel means and [covariances](../glossary/c.md#covariance) into a [level-crossing probability](../glossary/l.md#level-crossing-probability) per cell.
- A [local quality value](../glossary/l.md#local-quality-value) flags unreliable surface points but is not a calibrated [uncertainty](../glossary/u.md#uncertainty).
- The choice of [interpolation](../glossary/i.md#interpolation) order moves the surface and can be read as a model uncertainty.
- No source turns any of these into a [standard uncertainty](../glossary/s.md#standard-uncertainty) per surface point with [metrological traceability](../glossary/m.md#metrological-traceability).

## Distributions per voxel

These methods start from projections ([D0 (raw projections)](../data-levels/D0-raw-projections.md) or [D1 (corrected projections)](../data-levels/D1-corrected-projections.md)) and output a volume with a distribution per voxel.

- [Markov chain Monte Carlo](../glossary/m.md#markov-chain-monte-carlo) reconstruction gives a posterior per voxel [Khoeiniha et al. (about 2025)](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md).
  - The distribution is reduced to three volumes: central value, upper bound and lower bound.
  - Lengths measured on each volume give an uncertainty for the length; real scans of a step [gauge block](../glossary/g.md#gauge-block) and a manifold part, lengths 3.5 to 26.5 mm.
  - On the gauge block the three volumes agreed within a few µm; for the manifold the bounds bracketed the reference.
  - It is stated to need far fewer simulations than classic Monte Carlo; only reconstruction noise is included, not geometry.
- [Gaussian process](../glossary/g.md#gaussian-process) reconstruction gives a posterior variance per pixel, in 2D only [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md).
- Variational [Bayesian reconstruction](../glossary/b.md#bayesian-reconstruction) gives a posterior variance per voxel, only in a small region because of memory
  [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md).
- [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction) samples the scanner geometry from its uncertainty and reconstructs again for each trial
  [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md).
  - The result is reduced to central, lower and upper volumes; length intervals follow from surfaces on each.
  - On simulated data the intervals agreed with full [Monte Carlo simulation](../glossary/m.md#monte-carlo-simulation) to about 0.01 mm; 50 trials, limited by storage.

## From voxel distributions to surface position

- Probabilistic [marching cubes](../glossary/m.md#marching-cubes) treat the eight corner values of a cell as one multivariate Gaussian [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md).
  - The output is the probability that the iso-level passes through the cell.
  - Correlated and independent noise models give different probabilities.
  - The integral needs Monte Carlo sampling; the paper cites 194 min on one core for a 432 × 219 × 68 grid with eight samples per cell.
  - Its own method cuts sampling, with speed-ups of up to 3.38 times on synthetic and 2.30 times on real data and negligible differences.
  - The data were general scalar fields, not CT; a Gaussian noise model is assumed.
- Linear, cubic and [WENO interpolation](../glossary/w.md#weno-interpolation) place the [iso-surface](../glossary/i.md#iso-surface) differently; the difference per vertex is an approximate error map
  [Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md).
- A [Poisson surface reconstruction](../glossary/p.md#poisson-surface-reconstruction) recast as a Gaussian process gives a variance field for a surface fitted to points
  [Sellán & Jacobson 2022](../sources/s/stochastic-poisson-surface-reconstruction_sellan_2022.md); see [Interpolation and sampling (stage H)](H-interpolation.md).

## Quality value per surface point

- The local quality value rates each point from the volume near it [Fleßner et al. 2014a](../sources/l/local-quality-value-surface-points-ct_flessner_2014.md).
  - Variants: sharpness and symmetry of the grey-value transition along the normal; homogeneity of grey values in a patch tangent to the surface.
  - A colour-coded 3D view marks low-quality points.
- Tests used two touching steel spheres (5 and 6 mm) at 130 kV, a hollow acrylic [step cylinder](../glossary/s.md#step-cylinder) and an aluminium cylinder with tape layers.
- Low values flagged wrongly placed surface at streaks, near edges, at longer [penetration lengths](../glossary/p.md#penetration-length) and at the tape (qualitative).
- It is an indicator only; its relation to dimensional error is not quantified in the paper. A later journal version was not used by the research.

## Edge position in the projections

- A signal-variation model propagates variation in radiographs through five basis models: energy, intensity, length, blur and position
  [Panas et al. 2020](../sources/u/uncertainty-limits-xray-radiographic-metrology_panas_2020.md).
- Blur is a convolution with a [point spread function](../glossary/p.md#point-spread-function) whose width combines source size, object [scatter](../glossary/s.md#scatter), [detector cross-talk](../glossary/d.md#detector-cross-talk) and motion.
- It was measured with edge profiles on a micro- and nano-scale set-up (motion blur about 200 nm wide at half maximum).
- It covers radiography only; the authors present it as a first step toward the uncertainty of reconstructions.

## Whole-chain experimental routes

- A route based on the [maximum permissible error](../glossary/m.md#maximum-permissible-error) treats the surface method as one contributor [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md).
  - Two strategies compared: [ISO50](../glossary/i.md#iso50-threshold) and a local method with a bias-compensated offset.
  - For a polymer dog-bone, the [expanded uncertainty](../glossary/s.md#standard-uncertainty) was about 7.5 to 9.9 µm, against about 5 to 6 µm with the VDI/VDE 2630-2.1 budget.
- Repeated scans separate scan [repeatability](../glossary/r.md#repeatability) from the threshold strategy: spread at most 1.3 µm in 25 repeated scans
  [Kraemer & Lanza 2016](../sources/m/measurement-procedure-dimensional-ct_kraemer_2016.md).
- Such routes need calibrated parts or artefacts; they bypass the stage-by-stage chain.

## Where the chain breaks

- No source turns per-voxel variance into a standard uncertainty per surface point with [traceability](../glossary/t.md#traceability) for CT.
- Level-crossing probabilities are probabilities of position within a cell, not length uncertainties.
- No reconstructed-volume export in any source carries per-voxel variance.
- At [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md), [filtering](../glossary/f.md#filtering) has changed the noise that these models assume; no source quantifies the effect.
- The link to the covariance of a CT [point cloud](../glossary/p.md#point-cloud), used in [stage N (dimensional evaluation)](N-dimensional-evaluation.md), is open.

## Gaps and open questions

- Not read (paywalled or blocked): Lifton, Malcolm and McBride 2015 on the uncertainty of [surface determination](../glossary/s.md#surface-determination); Müller and Hausotte 2019 on per-point uncertainty.
- Not read: the original probabilistic marching cubes papers (2011, 2012) and the possibilistic variant (2015).

## See also

- [Surface determination (stage I)](I-surface-determination.md) — the stage that produces the surface points.
- [Interpolation and sampling (stage H)](H-interpolation.md) — interpolation order and probabilistic interpolation.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — the whole chain of uncertainty from scan to result.
- [Uncertainty (stage Q)](Q-uncertainty.md) — uncertainty evaluation as a stage.
- [Data quality and limits (stage P)](P-data-quality.md) — quality indicators, including the local quality value.
- [Uncertainty from pixels, voxels and quantisation](../topics/uncertainty-and-conformity/discretisation-and-quantisation-uncertainty.md) — uncertainty from pixel and voxel grids.
- [Operator choices in CT performance tests](../topics/ct-standards-and-verification/operator-choices-in-ct-verification.md) — the threshold as an operator choice in performance tests.

## Sources

- [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md) — Data-Driven Computation of Probabilistic Marching Cubes for Efficient Visualization of Level-Set Uncertainty
- [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) — Bayesian iterative reconstruction methods for 3D X-ray computed tomography
- [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md) — Simultaneous Reconstruction and Uncertainty Quantification for Tomography
- [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) — Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography
- [Fleßner et al. 2014a](../sources/l/local-quality-value-surface-points-ct_flessner_2014.md) — Evaluating and visualizing the quality of surface points determined from computed tomography volume data
- [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md) — Experimental approach for the uncertainty assessment of 3D complex geometry dimensional measurements using computed tomography at the mm and sub-mm scales
- [Khoeiniha et al. 2025](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md) — Bayesian Uncertainty Quantification and Regularized Reconstruction for CT-Based Dimensional Metrology
- [Kraemer & Lanza 2016](../sources/m/measurement-procedure-dimensional-ct_kraemer_2016.md) — Assessment of the Measurement Procedure for Dimensional Metrology with X-ray Computed Tomography
- [Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md) — Estimation and Visualization of Isosurface Uncertainty from Linear and High-Order Interpolation Methods
- [Panas et al. 2020](../sources/u/uncertainty-limits-xray-radiographic-metrology_panas_2020.md) — A Systems Approach to Estimating the Uncertainty Limits of X-Ray Radiographic Metrology
- [Sellán & Jacobson 2022](../sources/s/stochastic-poisson-surface-reconstruction_sellan_2022.md) — Stochastic Poisson Surface Reconstruction

## Built from

- [areas/T02/digest.md](../../areas/T02/digest.md) — topics 3 and 4; gaps carried on
- [overviews/T12.md](../../overviews/T12.md) — § 4.1 table rows "C, D", "H, I" and "Q, R"; § 3.4 step 6; § 3.5 step 8; § 5.2; § 5.3
- [overviews/P0.md](../../overviews/P0.md) — § 5.1 block T02

<!-- referenced-by:start -->
## Referenced by

- [Data quality and limits (stage P)](P-data-quality.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: L](../glossary/l.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: P](../glossary/p.md)
- [Interpolation and sampling (stage H)](H-interpolation.md)
- [Mesh and point-cloud processing](mesh-and-point-cloud-processing.md)
- [Operator choices in CT performance tests](../topics/ct-standards-and-verification/operator-choices-in-ct-verification.md)
- [Processing stages](README.md)
- [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md)
- [Registration (stage L)](L-registration.md)
- [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md)
- [Surface determination (stage I)](I-surface-determination.md)
- [Surface representation (stage K)](K-surface-representation.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty from pixels, voxels and quantisation](../topics/uncertainty-and-conformity/discretisation-and-quantisation-uncertainty.md)
- [Uncertainty of a registration](registration-uncertainty.md)
<!-- referenced-by:end -->
