[Home](../README.md) › [Stages](README.md) › [D — Reconstruction](D-reconstruction.md) › Reconstruction uncertainty and reproducibility

# Reconstruction uncertainty and reproducibility

A reconstruction usually returns one [grey value](../glossary/g.md#grey-value) per [voxel](../glossary/v.md#voxel), but a few methods also say how uncertain each value is, given the noise and the geometry.
A second question is whether the same data and software give the same volume on another computer; this page collects what the research holds on both.

## In brief

- [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction) repeats the reconstruction with sampled geometry parameters and keeps a grey-value interval per voxel.
- A cheaper model predicts how geometry errors move edges without reconstructing again.
- [Bayesian reconstruction](../glossary/b.md#bayesian-reconstruction), [Gaussian process](../glossary/g.md#gaussian-process) regression and [Markov chain Monte Carlo](../glossary/m.md#markov-chain-monte-carlo) sampling return a mean and a spread per voxel.
- Storage and memory limit all of these; no source exports the spread with the volume.
- Results of several reconstruction tools depend on the GPU and library version; no tomography source on [bitwise reproducibility](../glossary/b.md#bitwise-reproducibility) was found.

## Methods that return a spread per voxel

### Monte Carlo over geometry parameters

- For each trial, the geometry parameters (source, axis, detector position and tilt) are drawn from their uncertainty and the same [projections](../glossary/p.md#projection) are reconstructed again
  [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md).
  - The trials are reduced to three volumes: central value, lower and upper limit per voxel.
  - [Surface determination](../glossary/s.md#surface-determination) and a length measurement on the three volumes give an interval for the length.
  - In simulation, intervals for a tilted 10 mm cube agreed with full [Monte Carlo simulation](../glossary/m.md#monte-carlo-simulation) to about 0.01 mm (for example about 9.98 to 10.02 mm).
  - Conditions: simulation only ([monochromatic](../glossary/m.md#monochromatic), no [scatter](../glossary/s.md#scatter), no noise, 2000² detector, 0.2 mm pixels); 50 trials, limited by storage.
  - Only geometry uncertainty was used; dark/flat and scatter uncertainty are sketched as extensions.
- A cheap surrogate forward-projects CAD surface points with the nominal geometry and back-projects them with a misaligned one [Ametova et al. 2018](../sources/g/geometry-misalignment-uncertainty-model-ct_ametova_2018.md).
  - It predicts the edge shift each geometry error causes, about 1 s per run; it can be sampled in a Monte Carlo loop.
  - Tested on a sphere object for some geometry parameters only.

### Variational Bayes

- An industrial CT reconstruction is posed as a Bayesian problem; a variational algorithm returns the posterior mean and the variance per voxel [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md).
  - It also treats [joint reconstruction](../glossary/j.md#joint-reconstruction) and [segmentation](../glossary/s.md#segmentation) of piecewise constant parts, and [polychromatic](../glossary/p.md#polychromatic) effects as an extra error term.
  - The variance needs a matched pair of projector and back-projector; memory limits it to a small region of interest.
  - The author states that the estimate needs improvement and that application to real data remains to be done.

### Gaussian-process regression

- Reconstruction is treated as Gaussian-process regression; the posterior mean is the image and the posterior variance the per-pixel uncertainty
  [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md).
  - Hyperparameters are fitted by likelihood instead of tuning a [regularisation](../glossary/r.md#regularisation) weight.
  - Only 2D test images; not specific to CT metrology; inference is costly.

### Markov chain sampling

- Regularised sampling gives a distribution per voxel, reduced to central, upper and lower grey-value volumes [Khoeiniha et al. 2025](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md).
  - Lengths measured on each volume give a [task-specific uncertainty](../glossary/t.md#task-specific-uncertainty) on real scans of a [step gauge](../glossary/s.md#step-gauge) and a manifold part.
  - Gauge-block lengths from the three volumes agreed within a few µm (tables); only reconstruction noise was included, not geometry.

### Where the chain stops

- These representations do not reach the next stages: no exported [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) or [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md) volume in any source carries per-voxel variance.
- Turning a per-voxel spread into a [standard uncertainty](../glossary/s.md#standard-uncertainty) per surface point is open; see [Uncertainty of the surface position](surface-position-uncertainty.md).

## Reproducibility of the computation

- The research found nothing tomography-specific on reproducible [iterative reconstruction](../glossary/i.md#iterative-reconstruction) (two searches).
- In conjugate-gradient solvers, rounding and reduction order change both result and iteration count between platforms [Mukunoki et al. 2021](../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md).
  - Correctly rounded inner products gave bit-identical results on two CPU and two GPU platforms.
  - The cost was about 8–41 times the run time on CPUs in the reported tests.
- A results stability test accepts a new result if it lies within the numerical variability of a reference version [Chatelain et al. 2024](../sources/n/numerical-variability-stability-tests_chatelain_2024.md).
  - Variability is sampled by random rounding and [random seeds](../glossary/r.md#random-seed); each voxel is tested. The application was brain imaging, the test is generic.
- GPU-dependent results are noted in [ASTRA Toolbox](../software/astra-toolbox.md), [TIGRE](../software/tigre.md), [RTK](../software/rtk.md), [LEAP](../software/leap.md) and [noise2inverse](../software/noise2inverse.md); the [noise2inverse](../glossary/n.md#noise2inverse) README warns that a different ASTRA version changes pixel intensities.
- GPU determinism at the hardware level was not read.

## Open-source tools

- No open code was found for the variance-producing reconstructions.
- The Monte Carlo reconstruction source used the [ASTRA Toolbox](../software/astra-toolbox.md) (GPL-3.0) FDK with non-standard geometry, plus in-house code.

## Gaps and open questions

- One representation of uncertainty carried through the whole chain does not exist in the record.
- Bitwise-reproducible tomographic reconstruction has no source.

## See also

- [Reconstruction (stage D)](D-reconstruction.md) — the parent stage page.
- [Geometry calibration (stage C)](C-geometry-calibration.md) — where the geometry parameters and their uncertainty come from.
- [Uncertainty of the surface position](surface-position-uncertainty.md) — what happens to per-voxel spreads at the surface.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — the uncertainty thread across all stages.
- [Floating-point results across platforms](../topics/reproducibility-and-archival/floating-point-reproducibility.md) — why the same code gives different numbers on other platforms.
- [Non-determinism in GPUs and learned components](../topics/reproducibility-and-archival/gpu-and-machine-learning-non-determinism.md) — non-determinism on GPUs and in learned components, and GPU-dependent CT tools.
- [Accepting a re-run](../topics/reproducibility-and-archival/accepting-a-re-run.md) — criteria for accepting a re-run, including voxel-wise stability tests.

## Sources

- [Ametova et al. 2018](../sources/g/geometry-misalignment-uncertainty-model-ct_ametova_2018.md) — A computationally inexpensive model for estimating dimensional measurement uncertainty due to X-ray computed tomography instrument misalignments
- [ASTRA Toolbox](../software/astra-toolbox.md)
- [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) — Bayesian iterative reconstruction methods for 3D X-ray computed tomography
- [Chatelain et al. 2024](../sources/n/numerical-variability-stability-tests_chatelain_2024.md) — A Numerical Variability Approach to Results Stability Tests and Its Application to Neuroimaging
- [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md) — Simultaneous Reconstruction and Uncertainty Quantification for Tomography
- [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) — Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography
- [Khoeiniha et al. 2025](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md) — Bayesian Uncertainty Quantification and Regularized Reconstruction for CT-Based Dimensional Metrology
- [LEAP](../software/leap.md)
- [Mukunoki et al. 2021](../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md) — Conjugate Gradient Solvers with High Accuracy and Bit-wise Reproducibility between CPU and GPU using Ozaki scheme
- [noise2inverse](../software/noise2inverse.md)
- [RTK](../software/rtk.md)
- [TIGRE](../software/tigre.md)

## Built from

- [areas/T08/digest.md](../../areas/T08/digest.md) — topic 6 (reconstruction uncertainty, reproducibility)
- [overviews/T12.md](../../overviews/T12.md) — § 2.1 "D:" source list (variance-producing; reproducibility); § 4.1 row "C, D" and reproducibility bullet; § 5.2
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T08 (D); § 5.1 block T08 (P0-11)
- [areas/T10/digest.md](../../areas/T10/digest.md) — reproducibility constraints

<!-- referenced-by:start -->
## Referenced by

- [Accepting a re-run](../topics/reproducibility-and-archival/accepting-a-re-run.md)
- [Data quality and limits (stage P)](P-data-quality.md)
- [Floating-point results across platforms](../topics/reproducibility-and-archival/floating-point-reproducibility.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Geometry calibration (stage C)](C-geometry-calibration.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: V](../glossary/v.md)
- [Non-determinism in GPUs and learned components](../topics/reproducibility-and-archival/gpu-and-machine-learning-non-determinism.md)
- [Processing stages](README.md)
- [Provenance, identifiers and signatures](../threads/provenance-and-identifiers.md)
- [Reconstruction (stage D)](D-reconstruction.md)
- [Reproducibility and archival](../topics/reproducibility-and-archival/README.md)
- [Simulation, virtual instruments and software validation](../topics/uncertainty-and-conformity/simulation-and-virtual-experiments.md)
- [Simulation-based uncertainty](simulation-based-uncertainty.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
