[Home](../README.md) › [Stages](README.md) › Q — Uncertainty

# Uncertainty (stage Q)

[Measurement uncertainty](../glossary/m.md#measurement-uncertainty) states how far the true value of a measured dimension may lie from the reported one; without it a CT result cannot be traced to the metre or used to decide whether a part conforms.
This stage collects the ways to evaluate it for CT: by scanning calibrated parts, by simulating the scan, by propagating known errors through the calculation, and for stages that use machine learning.

Previous: [stage P (data quality and limits)](P-data-quality.md) · Next: [stage R (calibration and verification workflows)](R-calibration-and-verification.md) · Works on: every data level, [D0 (raw projections)](../data-levels/D0-raw-projections.md) to [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md); which routes are open depends on the level

## In brief

- Experimental routes scan calibrated parts or artefacts; they cover the whole chain at once but need real references and data from a [reconstructed volume](../glossary/r.md#reconstructed-volume) onward.
- Simulation routes sample the scanner's uncertain inputs and repeat the scan or the reconstruction; they need [projections](../glossary/p.md#projection) and the [uncertainty](../glossary/u.md#uncertainty) of the geometry.
- Analytical propagation carries a point-cloud [covariance](../glossary/c.md#covariance) into fitted features; its models were built for [coordinate measuring machines](../glossary/c.md#coordinate-measuring-machine).
- Learned stages have their own methods: ensembles, [Monte Carlo dropout](../glossary/m.md#monte-carlo-dropout), [conformal prediction](../glossary/c.md#conformal-prediction); none carries input uncertainty through the network.
- For decisions over many correlated characteristics the record holds one Bayesian treatment from chemistry and one CT method that estimates risks instead of an uncertainty.
- No source carries one uncertainty representation through the whole CT chain.

## Frameworks as applied to CT

- The [GUM](../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement) sets the [measurement model](../glossary/m.md#measurement-model), [Type A](../glossary/t.md#type-a-evaluation) and [Type B](../glossary/t.md#type-b-evaluation) evaluation, the [law of propagation of uncertainty](../glossary/l.md#law-of-propagation-of-uncertainty) and the [expanded uncertainty](../glossary/s.md#standard-uncertainty) [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md).
- Its supplements propagate whole distributions by the [Monte Carlo method](../glossary/m.md#monte-carlo-method) [GUM Supplement 1 (JCGM 101)](../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md) and handle several outputs [GUM Supplement 2 (JCGM 102)](../sources/g/gum-supplement2-multivariate_jcgm_2011.md).
- [Task-specific uncertainty](../glossary/t.md#task-specific-uncertainty) routes written for coordinate measuring machines are carried over to CT:
  - calibrated workpieces [ISO 15530-3:2011](../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md), and its CT version [VDI/VDE 2630-2.1](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md);
  - simulation [ISO/TS 15530-4:2008](../sources/i/iso-ts-15530-4-simulation_iso_2008.md), with CT drafts for qualifying the simulation [VDI/VDE 2630-2.2 (draft)](../sources/v/vdi-vde-2630-2-2-simulation-software-draft_vdi_2026.md);
  - multiple orientations [ISO/TS 15530-2:2026](../sources/i/iso-ts-15530-2-multiple-orientations_iso_2026.md).
- A [virtual experiment](../glossary/v.md#virtual-experiment) matches the GUM Monte Carlo result only under stated conditions [Wübbeler et al. 2022](../sources/g/gum-compliant-virtual-experiments_wubbeler_2022.md) [Hughes et al. 2025](../sources/j/jcgm101-compliant-virtual-experiments_hughes_2025.md).
- The frameworks themselves are on [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md).

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction), a geometry-error surrogate, [Bayesian reconstruction](../glossary/b.md#bayesian-reconstruction) with a variance per voxel, and simulation of the whole scan; plus every route listed for D2.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D0 with corrected projections; the simulation routes need the geometry uncertainty, which D1 may not carry.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): substitution; a budget from the [maximum permissible error](../glossary/m.md#maximum-permissible-error); multiple orientations; per-point quality and [level-crossing probability](../glossary/l.md#level-crossing-probability); uncertainty of learned stages; joint [conformity](../glossary/c.md#conformity) risk; grey-value conformity with simulated risks.
  Lost: Monte Carlo reconstruction and geometry-error propagation, which need projections and geometry.
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2; the unknown post-processing adds a contributor that no source treats.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): point-cloud covariance and [sensitivity matrices](../glossary/s.md#sensitivity-matrix) of fitted features; covariance of the alignment.
  Every grey-value contributor is lost, and no source quantifies CT uncertainty from a mesh alone.

## Uncertainty stage by stage

Each stage page or sub-page holds the detail; here is only what each stage can hand on and where the chain breaks.
The whole story is on [Uncertainty from end to end](../threads/uncertainty-end-to-end.md).

- Geometry and reconstruction ([stage C (geometry calibration)](C-geometry-calibration.md), [stage D (reconstruction)](D-reconstruction.md)): grey-value limits or variances per voxel [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md).
  No exported volume in any source carries them; see [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md).
- Artefact correction and noise ([stage E (volume artefact correction)](E-volume-artefact-correction.md), [stage F (noise and resolution)](F-noise-and-resolution.md)): no source attaches an uncertainty to a correction or [denoising](../glossary/d.md#denoising) step.
- [Interpolation](../glossary/i.md#interpolation) and surface ([stage H (interpolation and sampling)](H-interpolation.md), [stage I (surface determination)](I-surface-determination.md)): level-crossing probability from per-voxel mean and covariance [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md); [quality values](../glossary/l.md#local-quality-value) per point.
  None becomes a traceable [standard uncertainty](../glossary/s.md#standard-uncertainty) per point; see [Uncertainty of the surface position](surface-position-uncertainty.md).
- [Segmentation](../glossary/s.md#segmentation) ([stage J (segmentation)](J-segmentation.md)): class probabilities per voxel, their calibration and conformal sets; not carried into dimensions. See [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md).
- Surface representation ([stage K (surface representation)](K-surface-representation.md)): no source gives the dimensional effect of smoothing, decimation or repair.
- [Registration](../glossary/r.md#registration) ([stage L (registration)](L-registration.md)): a 6 × 6 covariance of the [iterative closest point](../glossary/i.md#iterative-closest-point) result [Brossard et al. 2020](../sources/i/icp-covariance-estimation-3d_brossard_2019.md); not linked to CT dimensions. See [Uncertainty of a registration](registration-uncertainty.md).
- Dimensional evaluation ([stage N (dimensional evaluation)](N-dimensional-evaluation.md)): point-cloud covariance and sensitivity matrices; no source gives the covariance of CT points. See [Propagating uncertainty through point clouds and fitted features](point-cloud-uncertainty-propagation.md).
- [Defects](../glossary/d.md#defect) ([stage O (defects, voids and fill)](O-defects-voids-fill.md)): [probability of detection](../glossary/p.md#probability-of-detection) curves with [bootstrap](../glossary/b.md#bootstrap) bands; no source gives the size uncertainty of pores. See [Probability of detection](probability-of-detection.md).

## Method families

### Experimental routes

Details are on [Experimental uncertainty routes](experimental-uncertainty-routes.md).

- The [substitution method](../glossary/s.md#substitution-method) scans a [calibrated workpiece](../glossary/c.md#calibrated-workpiece) like the part; it needs a reference that resembles the part.
- Where no such part can be calibrated, a budget built from the maximum permissible error of several artefacts gave an expanded uncertainty of about 7.5–9.9 µm on one micro part, against about 5–6 µm from the VDI/VDE 2630-2.1 budget [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md).
- Scanning a lattice part in five orientations, with scale from a simple sphere standard, gave [E_n](../glossary/n.md#normalised-error) below 1 for all pins and an uncertainty close to substitution [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md).
- A European project's orientation method (method A) was validated on tactile machines; a CT trial is reported as encouraging [EUCoM consortium 2022](../sources/e/eucom-final-publishable-report_euramet_2022.md) [Sato & Balsamo 2021](../sources/e/eucom-d1-report_euramet_2022.md) [Frese et al. 2022](../sources/e/eucom-d3-d4-report_euramet_2022.md).

### Simulation-based routes

Details are on [Simulation-based uncertainty](simulation-based-uncertainty.md).

- Monte Carlo reconstruction repeats the reconstruction with sampled geometry; in simulation its intervals agreed with full scan simulation to about 0.01 mm [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md).
- A surrogate predicts edge shifts from geometry errors in about 1 s per run instead of a full simulated scan [Ametova et al. 2018](../sources/g/geometry-misalignment-uncertainty-model-ct_ametova_2018.md).
- German drafts set tests for simulation software and for digital replicas of a scanner before simulation may be used for uncertainty [VDI/VDE 2630-2.3 (project)](../sources/v/vdi-vde-2630-2-3-digital-twin-project_vdi.md).

### Analytical propagation

Details are on [Propagating uncertainty through point clouds and fitted features](point-cloud-uncertainty-propagation.md).

- A spatially correlated error model gives the covariance of a [point cloud](../glossary/p.md#point-cloud) from a few parameters [Forbes et al. 2022](../sources/e/eucom-d2-report_euramet_2022.md) [Forbes 2024](../sources/c/cmm-influence-factors-length-uncertainty_forbes_2024.md).
- Sensitivity matrices carry it into the parameters of least-squares features [Forbes 2022](../sources/s/sensitivity-gaussian-associated-features_forbes_2022.md).

### Bayesian and bootstrap approaches

- Bayesian reconstruction gives a posterior spread per voxel by variational methods or by [Markov chain Monte Carlo](../glossary/m.md#markov-chain-monte-carlo) sampling [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) [Khoeiniha et al. 2025](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md).
- Bayesian linear regression predicted final-inspection [flatness](../glossary/f.md#flatness) from in-process coordinates, with a predictive uncertainty [Papananias et al. 2019](../sources/b/bayesian-part-quality-multistage_papananias_2019.md).
- Conformity can be assessed with Bayesian priors over correlated characteristics; see [Conformity decisions across many characteristics](conformity-decisions-many-characteristics.md).
- The bootstrap appears in the record only as confidence bands on detection curves [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md).
  A paper on bootstrap uncertainty for CT dimensions was found as a lead but not read.

### Uncertainty of learned stages

Details are on [Uncertainty of learned stages](uncertainty-of-learned-stages.md).

- A metrology institute report sets requirements and tests [Gaussian processes](../glossary/g.md#gaussian-process), Monte Carlo dropout and [deep ensembles](../glossary/d.md#deep-ensemble) [NPL MS 34](../sources/u/uncertainty-evaluation-machine-learning_thompson_2022.md).
- Calibration and conformal coverage check per-voxel probabilities; one scheme carries uncertainty through two learned stages.

### Conformity over many characteristics

Details are on [Conformity decisions across many characteristics](conformity-decisions-many-characteristics.md).

- The [total risk](../glossary/t.md#total-risk) of a wrong decision over correlated characteristics was computed with multivariate normal priors [Kuselman et al. 2018](../sources/t/total-risk-false-decision-alloy-correlation_kuselman_2018.md).
- A grey-value method decides conformity without a measured value and simulates the risks instead [Petrò et al. 2021](../sources/s/segmentation-free-ct-geometric-inspection_petro_2021.md).

## Open-source tools

- Propagation: [GTC](../software/gum-tree-calculator.md) (MIT), [uncertainties](../software/uncertainties.md) (BSD-3-Clause), [PyDynamic](../software/pydynamic.md) (LGPL-3.0; made for dynamic measurements, no CT use claimed).
- Point-cloud methods: [EUCoM open software](../software/eucom-open-software.md) (CC-BY-NC-3.0, non-commercial).
- Simulation back ends: [gVXR](../software/gvxr.md) (BSD-3-Clause), [GATE / OpenGATE](../software/gate-opengate.md) (LGPL-3.0) on [Geant4](../software/geant4.md) (custom Geant4 licence), [CTSimU toolbox](../software/ctsimu-toolbox.md) (Apache-2.0).
- Code printed in papers: R code for joint risk; Python samples in a conformal-prediction tutorial.
- Not found as open code: virtual CT or virtual coordinate-measuring-machine uncertainty programs, the source of a widely used web uncertainty calculator, Bayesian tools for dimensional metrology, and the variance-producing reconstructions.
- The computation itself varies: several reconstruction and learning tools give results that depend on the GPU; see [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md).

## Gaps and open questions

- No source turns the reconstruction-level uncertainty into one representation that also covers [surface determination](../glossary/s.md#surface-determination), registration and fitting.
- When a virtual experiment may replace an experimental budget, and how virtual CT complies with JCGM 101, has only sparse leads.
- No source quantifies CT uncertainty at [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md) when only a mesh is available.
- No open source gives traceable [validation](../glossary/v.md#validation) of learned measurement stages in dimensional CT.
- Conformity over very many characteristics remains thin; how capability ratios map to GUM budgets for complex geometry is open.
- No source maps material and thickness to a confidence value carried to the result.
- Not read: the virtual-CT and simulation papers behind conference and publisher walls; a statistical point-cloud model; three recent papers on machine-learning uncertainty; a bootstrap paper. They are listed in the [access lists](../glossary/a.md#access-list).
- The open literature is about 70 % saturated by the record's estimate; the walled clusters are not.

## See also

- [Data quality and limits (stage P)](P-data-quality.md) — the indicators and limits that come before an uncertainty.
- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md) — the references that experimental routes need.
- [Results data model (stage S)](S-results-data-model.md) — how value, uncertainty and decision are recorded.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — the chain from projections to the report.
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md) — the general frameworks.
- [The GUM](../topics/uncertainty-and-conformity/gum-and-measurement-models.md) and [Monte Carlo and Bayesian evaluation](../topics/uncertainty-and-conformity/monte-carlo-and-bayesian-evaluation.md) — the core methods.
- [Task-specific uncertainty](../topics/uncertainty-and-conformity/task-specific-dimensional-uncertainty.md) — the coordinate-metrology routes CT inherited.
- [CT uncertainty guidelines](../topics/ct-standards-and-verification/ct-task-specific-uncertainty-standards.md) — those routes applied to CT.
- [Decision rules](../topics/uncertainty-and-conformity/decision-rules-and-conformity-risk.md) — conformity decisions and their risks.

## Sources

- [Ametova et al. 2018](../sources/g/geometry-misalignment-uncertainty-model-ct_ametova_2018.md) — A computationally inexpensive model for estimating dimensional measurement uncertainty due to X-ray computed tomography instrument misalignments
- [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md) — Data-Driven Computation of Probabilistic Marching Cubes for Efficient Visualization of Level-Set Uncertainty
- [Brossard et al. 2020](../sources/i/icp-covariance-estimation-3d_brossard_2019.md) — A New Approach to 3D ICP Covariance Estimation
- [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) — Bayesian iterative reconstruction methods for 3D X-ray computed tomography
- [CTSimU toolbox](../software/ctsimu-toolbox.md)
- [EUCoM consortium 2022](../sources/e/eucom-final-publishable-report_euramet_2022.md) — Final publishable report, EMPIR 17NRM03 EUCoM "Standards for the evaluation of the uncertainty of coordinate measurements in industry"
- [EUCoM open software](../software/eucom-open-software.md)
- [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) — Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography
- [Forbes 2022](../sources/s/sensitivity-gaussian-associated-features_forbes_2022.md) — Sensitivity analysis for Gaussian-associated features
- [Forbes 2024](../sources/c/cmm-influence-factors-length-uncertainty_forbes_2024.md) — CMM influence factors and uncertainty associated with length measurement
- [Forbes et al. 2022](../sources/e/eucom-d2-report_euramet_2022.md) — EUCoM Deliverable D2: guidelines on uncertainty of coordinate measurements a priori using type B evaluation
- [Frese et al. 2022](../sources/e/eucom-d3-d4-report_euramet_2022.md) — EUCoM Deliverables D3 and D4: validation report describing results of uncertainty evaluations (against the GUM) of the developed methods, prismatic and freeform
- [GATE / OpenGATE](../software/gate-opengate.md)
- [Geant4](../software/geant4.md)
- [GUM Tree Calculator](../software/gum-tree-calculator.md)
- [gVXR](../software/gvxr.md)
- [Hughes et al. 2025](../sources/j/jcgm101-compliant-virtual-experiments_hughes_2025.md) — JCGM 101-compliant uncertainty evaluation using virtual experiments
- [ISO 15530-3:2011](../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md) — ISO 15530-3:2011 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 3: Use of calibrated workpieces or measurement standards
- [ISO/TS 15530-2:2026](../sources/i/iso-ts-15530-2-multiple-orientations_iso_2026.md) — ISO/TS 15530-2:2026 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 2: Use of multiple workpiece orientations and calibrated simple …
- [ISO/TS 15530-4:2008](../sources/i/iso-ts-15530-4-simulation_iso_2008.md) — ISO/TS 15530-4:2008 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 4: Evaluating task-specific measurement uncertainty using simulation
- [JCGM 2008a](../sources/g/gum-jcgm100_jcgm_2008.md) — Evaluation of measurement data — Guide to the expression of uncertainty in measurement
- [JCGM 2008b](../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md) — Evaluation of measurement data — Supplement 1 to the GUM — Propagation of distributions using a Monte Carlo method
- [JCGM 2011](../sources/g/gum-supplement2-multivariate_jcgm_2011.md) — Evaluation of measurement data — Supplement 2 to the GUM — Extension to any number of output quantities
- [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md) — Experimental approach for the uncertainty assessment of 3D complex geometry dimensional measurements using computed tomography at the mm and sub-mm scales
- [Khoeiniha et al. 2025](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md) — Bayesian Uncertainty Quantification and Regularized Reconstruction for CT-Based Dimensional Metrology
- [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md) — Probability of detection of X-ray computed tomography of additive manufacturing defects
- [Kuselman et al. 2018](../sources/t/total-risk-false-decision-alloy-correlation_kuselman_2018.md) — Total risk of a false decision on conformity of an alloy due to measurement uncertainty and correlation of test results
- [Papananias et al. 2019](../sources/b/bayesian-part-quality-multistage_papananias_2019.md) — A Bayesian framework to estimate part quality and associated uncertainties in multistage manufacturing
- [Petrò et al. 2021](../sources/s/segmentation-free-ct-geometric-inspection_petro_2021.md) — Conformance and nonconformance in segmentation-free X-ray computed tomography geometric inspection
- [PyDynamic](../software/pydynamic.md)
- [Sato & Balsamo 2021](../sources/e/eucom-d1-report_euramet_2022.md) — EUCoM Deliverable D1: report describing the procedure for a posteriori (type A) evaluation of measurement uncertainty
- [Thompson et al. 2021](../sources/u/uncertainty-evaluation-machine-learning_thompson_2022.md) — Uncertainty evaluation for machine learning
- [uncertainties](../software/uncertainties.md)
- [VDI/VDE 2630 Blatt 2.1:2015-06](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md) — VDI/VDE 2630 Blatt 2.1:2015-06 — Bestimmung der Messunsicherheit und der Prüfprozesseignung von Koordinatenmessgeräten mit CT-Sensoren / Determination of the uncertainty …
- [VDI/VDE 2630 Blatt 2.2](../sources/v/vdi-vde-2630-2-2-simulation-software-draft_vdi_2026.md) — VDI/VDE 2630 Blatt 2.2 — Entwurf:2026-01 Bestimmung der Messunsicherheit durch Simulation — Basisqualifizierung von Software zur Durchstrahlungssimulation / …
- [VDI/VDE 2630 Blatt 2.3](../sources/v/vdi-vde-2630-2-3-digital-twin-project_vdi.md) — VDI/VDE 2630 Blatt 2.3 — Bestimmung der Messunsicherheit durch Simulation — Qualifizierung von digitalen Nachbildungen von CT-Simulationen / Qualification of digital …
- [Wübbeler et al. 2022](../sources/g/gum-compliant-virtual-experiments_wubbeler_2022.md) — GUM-Compliant Uncertainty Evaluation Using Virtual Experiments
- [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md) — Uncertainty determination of X-ray computed tomography dimensional measurements of additively manufactured metal lattice structures. euspen's 21st International …

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row Q; scope notes for the proposed areas on conformity and on learned stages
- [areas/T01/digest.md](../../areas/T01/digest.md) — all topics, topic notes, gaps, saturation and terminology
- [overviews/T12.md](../../overviews/T12.md) — § 1; § 2.5 row Q and its source list; § 3.1 step 10 (Q item); § 3.3 step 14; § 3.4 step 10; § 3.5 step 8; § 4.1; § 5.2–5.5 items on Q; § 6
- [overviews/P0.md](../../overviews/P0.md) — § 3.1–3.2; § 4 block T01; § 5.1 block T01; disposition of merged proposals
- [STATUS.md](../../STATUS.md) — "Open items": the track's leads for the access lists
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table; topic "Uncertainty Q"; not found as open code
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table (gVXR, GATE / OpenGATE, Geant4, CTSimU toolbox)

<!-- referenced-by:start -->
## Referenced by

- [Accepting a re-run](../topics/reproducibility-and-archival/accepting-a-re-run.md)
- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md)
- [Conformity decisions across many characteristics](conformity-decisions-many-characteristics.md)
- [CT standards and performance verification](../topics/ct-standards-and-verification/README.md)
- [Data quality and limits (stage P)](P-data-quality.md)
- [Digital quality infrastructure](../topics/digital-quality-infrastructure/README.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Disagreements between sources, and key years](../about/source-disagreements-and-key-years.md)
- [Experimental uncertainty routes](experimental-uncertainty-routes.md)
- [First article inspection](../topics/first-article-inspection/README.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [How reference objects are calibrated](../topics/reference-objects/calibrating-reference-objects.md)
- [Material limits and measurement confidence](../topics/xray-physics-and-material-limits/material-limits-and-confidence.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Monte Carlo, multivariate and Bayesian evaluation](../topics/uncertainty-and-conformity/monte-carlo-and-bayesian-evaluation.md)
- [Multi-scan fusion (stage M)](M-multi-scan-fusion.md)
- [Pipeline from D2, steps 8 to 14](../data-levels/pipeline-from-d2-steps-8-to-14.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Propagating uncertainty through point clouds and fitted features](point-cloud-uncertainty-propagation.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reference data and testing of fitting software](fitting-software-reference-data.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Report and output formats](../topics/report-formats/README.md)
- [Reproducibility and archival](../topics/reproducibility-and-archival/README.md)
- [Results data model (stage S)](S-results-data-model.md)
- [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md)
- [Simulation-based uncertainty](simulation-based-uncertainty.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Task-specific uncertainty and test-process suitability for CT](../topics/ct-standards-and-verification/ct-task-specific-uncertainty-standards.md)
- [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md)
- [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md)
- [The processing pipeline](../start/pipeline.md)
- [The VDI/VDE 2630 guideline series](../topics/ct-standards-and-verification/vdi-vde-2630-series.md)
- [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty in reports and result formats](../topics/report-formats/uncertainty-in-report-formats.md)
- [Uncertainty of a registration](registration-uncertainty.md)
- [Uncertainty of learned stages](uncertainty-of-learned-stages.md)
- [Uncertainty of the surface position](surface-position-uncertainty.md)
- [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md)
<!-- referenced-by:end -->
