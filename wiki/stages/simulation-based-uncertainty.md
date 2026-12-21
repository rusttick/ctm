[Home](../README.md) › [Stages](README.md) › [Q — Uncertainty](Q-uncertainty.md) › Simulation-based uncertainty

# Simulation-based uncertainty

A simulation route evaluates [measurement uncertainty](../glossary/m.md#measurement-uncertainty) by repeating the measurement in a computer many times, each time with the scanner's uncertain inputs drawn from their distributions, and looking at the spread of the results.
For CT this needs a model of the scan and the uncertainties of its inputs, so most of these methods start from [projections](../glossary/p.md#projection) and a described scanner geometry.

## In brief

- The [Monte Carlo method](../glossary/m.md#monte-carlo-method) of GUM Supplement 1 is the framework; a [virtual experiment](../glossary/v.md#virtual-experiment) agrees with it only under conditions that two papers set out.
- [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction) varies only the reconstruction geometry on one set of projections; a cheaper model moves CAD surface points instead of reconstructing.
- [Bayesian reconstruction](../glossary/b.md#bayesian-reconstruction) gives a spread per [voxel](../glossary/v.md#voxel) directly, at a high memory cost.
- German guideline drafts set tests for simulation software and for the [digital replica](../glossary/d.md#digital-twin) of a specific scanner before simulation may be used for [uncertainty](../glossary/u.md#uncertainty).
- Simulation also isolates single physical effects: on one hole plate, gain correction and focal-spot blur caused the largest deviations.
- No open program for [task-specific uncertainty](../glossary/t.md#task-specific-uncertainty) by virtual CT was found.

## Framework

- GUM Supplement 1 (JCGM 101) propagates whole distributions by Monte Carlo [GUM Supplement 1 (JCGM 101)](../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md).
  - It gives rules for assigning input distributions, the number of trials, an adaptive stopping rule and [coverage intervals](../glossary/c.md#coverage-interval).
  - It also validates the [law of propagation of uncertainty](../glossary/l.md#law-of-propagation-of-uncertainty) against the Monte Carlo result. It handles one output; Supplement 2 handles several [GUM Supplement 2 (JCGM 102)](../sources/g/gum-supplement2-multivariate_jcgm_2011.md).
- ISO/TS 15530-4 sets requirements for simulation software that evaluates task-specific uncertainty on [coordinate measuring machines](../glossary/c.md#coordinate-measuring-machine), and ways to test it [ISO/TS 15530-4:2008](../sources/i/iso-ts-15530-4-simulation_iso_2008.md).
  The record notes that this [virtual CMM](../glossary/v.md#virtual-cmm) idea is transferred to virtual CT.
- A virtual experiment plus Monte Carlo is consistent with Supplement 1 only under specific assumptions on model structure and data variance; in general it is not [Wübbeler et al. 2022](../sources/g/gum-compliant-virtual-experiments_wubbeler_2022.md).
  Only the abstract of this paper was read.
- A follow-up shows that real data, the virtual experiment's forward model and Monte Carlo give results equivalent to JCGM 101 for a wide class of non-linear models [Hughes et al. 2025](../sources/j/jcgm101-compliant-virtual-experiments_hughes_2025.md).
  - It assumes Gaussian added noise; other noise models are future work.

## Propagation at the reconstruction

All three methods take the uncertainty of the [geometry calibration](../glossary/g.md#geometry-calibration) as input, so they need projections ([D0 (raw projections)](../data-levels/D0-raw-projections.md)) or a geometry description with uncertainties.
Details on what they output per voxel are on [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md).

- Monte Carlo reconstruction draws the geometry parameters (source, axis, detector position and tilt) for each trial and reconstructs the same projections again [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md).
  - The grey-value distribution per voxel is reduced to a central, a lower and an upper volume; [surface determination](../glossary/s.md#surface-determination) and a length measurement on each give an interval.
  - Simulated only: a 10 mm cube and a 50 mm impeller, [monochromatic](../glossary/m.md#monochromatic), without scatter or noise; 50 trials, limited by storage.
  - For the tilted cube the intervals agreed with full scan simulation to about 0.01 mm (for example about 9.98 to 10.02 mm).
  - Only geometry is varied; scatter and detector-correction uncertainty are sketched as an extension.
- A surrogate model projects CAD surface points with the nominal geometry and back-projects them with a misaligned one, giving the edge shift caused by each geometry error [Ametova et al. 2018](../sources/g/geometry-misalignment-uncertainty-model-ct_ametova_2018.md).
  - One run took about 1 s, against tens of minutes to hours for a full simulated scan; it can therefore sit inside a Monte Carlo loop.
  - Predicted errors agreed with simulated and real scans of a sphere object (as attributed); other parameters and objects are future work.
- [Variational Bayesian](../glossary/v.md#variational-bayes) reconstruction returns the posterior mean and a variance per voxel together with the volume [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md).
  - Memory limits the variance to a small region of interest; the author states the estimate needs improvement and real-data use remains to be done.
- [Markov chain Monte Carlo](../glossary/m.md#markov-chain-monte-carlo) reconstruction gave length intervals on real scans of a step [gauge block](../glossary/g.md#gauge-block) and a manifold part; it includes reconstruction noise only [Khoeiniha et al. 2025](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md).

### How many trials

- The Monte Carlo reconstruction paper cites more than 200 trials from one study and, from another, 100 trials within 20 % of a 2500-trial result [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md).
  Neither cited study was read.

## Qualifying the simulation

- The draft VDI/VDE 2630-2.2 sets a "[basic qualification](../glossary/b.md#basic-qualification)" for radiographic simulation software [VDI/VDE 2630-2.2 (draft)](../sources/v/vdi-vde-2630-2-2-simulation-software-draft_vdi_2026.md).
  - Its tests include a free beam, a hole foil, an edge, a double-wire bridge, a [step wedge](../glossary/s.md#step-wedge) and one 3D test.
  - Passing it is stated as a precondition for simulation-based task-specific uncertainty.
- A planned part 2.3 is to test whether a digital replica of a specific CT measurement gives results compatible with the real one [VDI/VDE 2630-2.3 (project)](../sources/v/vdi-vde-2630-2-3-digital-twin-project_vdi.md).
- A research project builds a toolbox to characterise a real scanner (geometry, detector unsharpness, [focal spot](../glossary/f.md#focal-spot)) and to build and test its digital replica [Reuter et al. 2023](../sources/c/ctsimu2-realistic-simulation_reuter_2023.md).
  - Earlier comparisons are stated to show that realistic simulation needs low-uncertainty parameters, a standard way to characterise them and a replica test. No numbers are given.

## Single contributors isolated by simulation

- Real and simulated scans of a calibrated aluminium [hole plate](../glossary/h.md#hole-plate) with 56 holes were compared, switching one physical effect on at a time [Yosifov et al. 2026](../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md).
  - Largest deviations: gain correction about 0.018 mm, focal-spot blur about 0.016 mm, detector [transfer function](../glossary/m.md#modulation-transfer-function) about 0.010 mm, noise about 0.008 mm.
  - Conditions: 110 kV, 20.5 µm voxels; [beam hardening](../glossary/b.md#beam-hardening) and [scatter](../glossary/s.md#scatter) were not in the set.
- Image noise alone was varied on a simulated test body with 52 [measurands](../glossary/m.md#measurand), 20 repeat simulations per level [Reuter et al. 2021](../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md).
  - As the [signal-to-noise ratio](../glossary/s.md#signal-to-noise-ratio) fell, form deviations grew in mean, while sizes and distances mainly grew in spread.
  - The simulation was idealised: monochromatic, without scatter or blur.
- Treating an image as pixels or voxels adds its own uncertainty; one example gives boundary pixels a rectangular ±1/2-pixel uncertainty and computes the area uncertainty from a fitted boundary [Caebergs & Cox 2021](../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md).
  - Finer pixels improve the estimate but cost time and may not lower the total uncertainty.

## Open-source tools

- Simulation back ends recorded: [gVXR](../software/gvxr.md) (BSD-3-Clause, from package [metadata](../glossary/m.md#metadata); no photon scatter), [GATE / OpenGATE](../software/gate-opengate.md) (LGPL-3.0) on [Geant4](../software/geant4.md) (Geant4 Software License 1.0, a custom licence).
- [CTSimU toolbox](../software/ctsimu-toolbox.md) (Apache-2.0) holds evaluation scripts for the [qualification tests](../glossary/q.md#qualification-test) and a twin test.
- Not found as open code: a virtual CT or virtual coordinate-measuring-machine program for task-specific uncertainty (one known program sits behind a login), and the variance-producing reconstructions.

## Gaps and open questions

- When a virtual experiment may replace an experimental budget, and under what conditions virtual CT complies with JCGM 101: only sparse leads.
- Storage limits Monte Carlo reconstruction: 50 trials of 2000³ volumes was the proof-of-concept limit.
- Most virtual-CT and simulation papers from the CT conference series and one physics publisher sit behind walls and were not read; so was a convergence study of trial numbers.

## See also

- [Uncertainty (stage Q)](Q-uncertainty.md) — the parent stage page.
- [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md) — the per-voxel outputs in detail.
- [Scan planning (stage A)](A-scan-planning.md) — the same simulators used to plan scans.
- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md) — virtual reference objects.
- [Simulation, virtual instruments and software validation](../topics/uncertainty-and-conformity/simulation-and-virtual-experiments.md) — simulation software requirements, virtual CMMs and virtual experiments under the GUM.
- [Simulation tools for X-ray physics](../topics/xray-physics-and-material-limits/xray-simulation-tools.md) — Monte Carlo and deterministic X-ray simulators and their licences.
- [Monte Carlo, multivariate and Bayesian evaluation](../topics/uncertainty-and-conformity/monte-carlo-and-bayesian-evaluation.md) — the Monte Carlo method of propagation.
- [Task-specific uncertainty and test-process suitability for CT](../topics/ct-standards-and-verification/ct-task-specific-uncertainty-standards.md) — German guidelines that qualify simulation before it is used for CT.

## Sources

- [Ametova et al. 2018](../sources/g/geometry-misalignment-uncertainty-model-ct_ametova_2018.md) — A computationally inexpensive model for estimating dimensional measurement uncertainty due to X-ray computed tomography instrument misalignments
- [Caebergs & Cox 2021](../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md) — Effect of considering a 2D or 3D image as a set of pixels or voxels on a computed quantity (EMUE-D5-1-PixelVoxelUncertainty, EMUE activity A2.3.1)
- [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) — Bayesian iterative reconstruction methods for 3D X-ray computed tomography
- [CTSimU toolbox](../software/ctsimu-toolbox.md)
- [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) — Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography
- [GATE / OpenGATE](../software/gate-opengate.md)
- [Geant4](../software/geant4.md)
- [gVXR](../software/gvxr.md)
- [Hughes et al. 2025](../sources/j/jcgm101-compliant-virtual-experiments_hughes_2025.md) — JCGM 101-compliant uncertainty evaluation using virtual experiments
- [ISO/TS 15530-4:2008](../sources/i/iso-ts-15530-4-simulation_iso_2008.md) — ISO/TS 15530-4:2008 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 4: Evaluating task-specific measurement uncertainty using simulation
- [JCGM 2008b](../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md) — Evaluation of measurement data — Supplement 1 to the GUM — Propagation of distributions using a Monte Carlo method
- [JCGM 2011](../sources/g/gum-supplement2-multivariate_jcgm_2011.md) — Evaluation of measurement data — Supplement 2 to the GUM — Extension to any number of output quantities
- [Khoeiniha et al. 2025](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md) — Bayesian Uncertainty Quantification and Regularized Reconstruction for CT-Based Dimensional Metrology
- [Reuter et al. 2021](../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md) — Simulative Untersuchung des Einflusses von Bildrauschen auf dimensionelle Messungen mit industriellen Computertomografen
- [Reuter et al. 2023](../sources/c/ctsimu2-realistic-simulation_reuter_2023.md) — Introduction to "Realistic Simulation of real CT systems with a basic-qualified Simulation Software — CTSimU2"
- [VDI/VDE 2630 Blatt 2.2](../sources/v/vdi-vde-2630-2-2-simulation-software-draft_vdi_2026.md) — VDI/VDE 2630 Blatt 2.2 — Entwurf:2026-01 Bestimmung der Messunsicherheit durch Simulation — Basisqualifizierung von Software zur Durchstrahlungssimulation / …
- [VDI/VDE 2630 Blatt 2.3](../sources/v/vdi-vde-2630-2-3-digital-twin-project_vdi.md) — VDI/VDE 2630 Blatt 2.3 — Bestimmung der Messunsicherheit durch Simulation — Qualifizierung von digitalen Nachbildungen von CT-Simulationen / Qualification of digital …
- [Wübbeler et al. 2022](../sources/g/gum-compliant-virtual-experiments_wubbeler_2022.md) — GUM-Compliant Uncertainty Evaluation Using Virtual Experiments
- [Yosifov et al. 2026](../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md) — Investigating the influence of individual physical effects on dimensional measurement deviations using XCT simulations

## Built from

- [areas/T01/digest.md](../../areas/T01/digest.md) — topic 1; topic notes "Reconstruction-level uncertainty approaches"; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 2.5 row Q; § 3.1 step 10 (Q item); § 4.1 frameworks, row "C, D", physical contributors, tools
- [overviews/P0.md](../../overviews/P0.md) — § 3.1; § 5.1 block T01 (P0-06 item on virtual experiments)
- [areas/T11/digest.md](../../areas/T11/digest.md) — topic "Uncertainty Q"; not found as open code
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table (gVXR, GATE / OpenGATE, Geant4, CTSimU toolbox)

<!-- referenced-by:start -->
## Referenced by

- [Glossary: D](../glossary/d.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: V](../glossary/v.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Monte Carlo, multivariate and Bayesian evaluation](../topics/uncertainty-and-conformity/monte-carlo-and-bayesian-evaluation.md)
- [Processing stages](README.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Scan planning (stage A)](A-scan-planning.md)
- [Simulation tools for X-ray physics](../topics/xray-physics-and-material-limits/xray-simulation-tools.md)
- [Simulation, virtual instruments and software validation](../topics/uncertainty-and-conformity/simulation-and-virtual-experiments.md)
- [Task-specific uncertainty and test-process suitability for CT](../topics/ct-standards-and-verification/ct-task-specific-uncertainty-standards.md)
- [Task-specific uncertainty in coordinate measurement](../topics/uncertainty-and-conformity/task-specific-dimensional-uncertainty.md)
- [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md)
- [The VDI/VDE 2630 guideline series](../topics/ct-standards-and-verification/vdi-vde-2630-series.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Virtual reference objects and digital records](../topics/reference-objects/virtual-reference-objects.md)
<!-- referenced-by:end -->
