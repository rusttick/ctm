[Home](../README.md) › [Threads](README.md) › Uncertainty from end to end

# Uncertainty from end to end

The project asks that every CT result carry a [measurement uncertainty](../glossary/m.md#measurement-uncertainty) that has been tracked through the whole process, from the X-ray images to the report.
This page follows that request through the stages and the background topics: what each one holds on [uncertainty](../glossary/u.md#uncertainty), what it can hand on to the next stage, and where the chain breaks.

## In brief

- The general frameworks are held: the [GUM](../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement), its Monte Carlo and multi-output supplements, and the [task-specific uncertainty](../glossary/t.md#task-specific-uncertainty) routes of coordinate metrology with their CT versions.
- Several stages can produce an uncertainty of their own: a spread per [voxel](../glossary/v.md#voxel) from reconstruction, probabilities at the surface and in [segmentation](../glossary/s.md#segmentation), a [covariance](../glossary/c.md#covariance) from registration and from [point clouds](../glossary/p.md#point-cloud).
- Each of these ends at the next stage; no source carries one representation from the [projections](../glossary/p.md#projection) to the result.
- Experimental routes with calibrated parts skip the chain and evaluate the whole measurement at once.
- No source maps material and thickness to a confidence value that travels with the result.
- The computation itself varies with the [GPU](../glossary/g.md#graphics-processing-unit) and library versions, which adds a contributor of its own.

## Frameworks

[Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md) holds the general frameworks: the evaluation model and its propagation [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md), the [Monte Carlo method](../glossary/m.md#monte-carlo-method) [GUM Supplement 1 (JCGM 101)](../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md), several outputs [GUM Supplement 2 (JCGM 102)](../sources/g/gum-supplement2-multivariate_jcgm_2011.md) and model building [GUM-6](../sources/g/gum-part6-measurement-models_jcgm_2020.md); see [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md) and [Monte Carlo, multivariate and Bayesian evaluation](../topics/uncertainty-and-conformity/monte-carlo-and-bayesian-evaluation.md).
Its pages [Task-specific uncertainty in coordinate measurement](../topics/uncertainty-and-conformity/task-specific-dimensional-uncertainty.md) and [Simulation, virtual instruments and software validation](../topics/uncertainty-and-conformity/simulation-and-virtual-experiments.md) give the coordinate-metrology routes that CT inherited; a [virtual experiment](../glossary/v.md#virtual-experiment) agrees with the Monte Carlo method only under stated conditions [Hughes et al. 2025](../sources/j/jcgm101-compliant-virtual-experiments_hughes_2025.md).

[Task-specific uncertainty and test-process suitability for CT](../topics/ct-standards-and-verification/ct-task-specific-uncertainty-standards.md) shows how German guidelines apply the routes to CT: [calibrated workpieces](../glossary/c.md#calibrated-workpiece) [VDI/VDE 2630-2.1](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md), and simulation only after the software and the digital replica are qualified [VDI/VDE 2630-2.2 (draft)](../sources/v/vdi-vde-2630-2-2-simulation-software-draft_vdi_2026.md).
Capability figures from industry sit beside uncertainty [VDA 5](../sources/v/vda5-measurement-test-processes_vda_2021.md) [ISO 22514-7](../sources/i/iso-22514-7-capability-measurement-processes_iso_2026.md); how they map onto GUM budgets is open ([Measurement system analysis and capability](../topics/uncertainty-and-conformity/measurement-capability-and-msa.md)).

## Stage by stage

Each entry names what the sources carry out of a stage and where that stops.

### Projections and geometry

- [stage B (projection correction)](../stages/B-projection-correction.md): [flat-field](../glossary/f.md#flat-field-correction) uncertainty can be carried into the reconstruction; see [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md).
- [stage C (geometry calibration)](../stages/C-geometry-calibration.md) and [stage D (reconstruction)](../stages/D-reconstruction.md): geometry uncertainty becomes grey-value limits per voxel by [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction) [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md); Bayesian and [Gaussian process](../glossary/g.md#gaussian-process) reconstructions give a spread per voxel [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md).
- Break: no exported volume in any source carries that spread, and storage is a stated limit. See [Reconstruction uncertainty and reproducibility](../stages/reconstruction-uncertainty-and-reproducibility.md) and [Simulation-based uncertainty](../stages/simulation-based-uncertainty.md).

### Volume corrections, noise and scale

- [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md) and [stage F (noise and resolution)](../stages/F-noise-and-resolution.md): no source attaches an uncertainty to a correction or a [denoising](../glossary/d.md#denoising) step; the studies of filter effects on the surface position were not readable.
- [stage G (scale correction)](../stages/G-scale-correction.md): the scale drifts with warm-up and over months; the sources on scale uncertainty are in the [access lists](../glossary/a.md#access-list).

### Surface and segmentation

- [stage H (interpolation and sampling)](../stages/H-interpolation.md) and [stage I (surface determination)](../stages/I-surface-determination.md): per-voxel mean and covariance give a [level-crossing probability](../glossary/l.md#level-crossing-probability) per cell [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md); the [interpolation](../glossary/i.md#interpolation) order acts as a model uncertainty [Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md).
- A [local quality value](../glossary/l.md#local-quality-value) flags doubtful points [Fleßner et al. 2014a](../sources/l/local-quality-value-surface-points-ct_flessner_2014.md). Break: none of these becomes a [traceable](../glossary/m.md#metrological-traceability) [standard uncertainty](../glossary/s.md#standard-uncertainty) per point; see [Uncertainty of the surface position](../stages/surface-position-uncertainty.md).
- [stage J (segmentation)](../stages/J-segmentation.md): class probabilities per voxel, their calibration and conformal label sets [Mossina et al. 2024](../sources/c/conformal-semantic-segmentation-posthoc_mossina_2024.md). Break: not carried into surface position or dimensions; see [Segmentation uncertainty and probabilistic labels](../stages/segmentation-uncertainty.md).
- [stage K (surface representation)](../stages/K-surface-representation.md): the uncertainty of the mesh topology can be shown [Athawale et al. 2021](../sources/u/uncertainty-visualization-mc-topology-cases_athawale_2021.md); no source gives the dimensional effect of smoothing, [decimation](../glossary/m.md#mesh-decimation) or [repair](../glossary/m.md#mesh-repair).

### Alignment, fusion and evaluation

- [stage L (registration)](../stages/L-registration.md): a 6 × 6 covariance of the [iterative closest point](../glossary/i.md#iterative-closest-point) result [Brossard et al. 2020](../sources/i/icp-covariance-estimation-3d_brossard_2019.md). Break: not linked to CT dimensions; see [Uncertainty of a registration](../stages/registration-uncertainty.md).
- [stage M (multi-scan fusion)](../stages/M-multi-scan-fusion.md): no source states a smaller uncertainty after fusing scans.
- [stage N (dimensional evaluation)](../stages/N-dimensional-evaluation.md): a spatially correlated point-cloud covariance [Forbes et al. 2022](../sources/e/eucom-d2-report_euramet_2022.md) carried into fitted features by [sensitivity matrices](../glossary/s.md#sensitivity-matrix) [Forbes 2022](../sources/s/sensitivity-gaussian-associated-features_forbes_2022.md); software is a contributor too [Shakarji & Raffaldi 2004](../sources/c/cmm-software-geometry-uncertainties_shakarji_2004.md).
- Break: no open source gives the covariance of CT points. See [Propagating uncertainty through point clouds and fitted features](../stages/point-cloud-uncertainty-propagation.md) and [Reference data and testing of fitting software](../stages/fitting-software-reference-data.md).

### Defects and data quality

- [stage O (defects, voids and fill)](../stages/O-defects-voids-fill.md): [probability of detection](../glossary/p.md#probability-of-detection) curves with [bootstrap](../glossary/b.md#bootstrap) bands [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md); [detection uncertainty](../glossary/d.md#detection-uncertainty) as its own kind [Grześkowiak 2024](../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md). Break: no source gives the size uncertainty of a pore; see [Probability of detection](../stages/probability-of-detection.md).
- [stage P (data quality and limits)](../stages/P-data-quality.md): indicators such as [contrast-to-noise ratio](../glossary/c.md#contrast-to-noise-ratio) and per-voxel spread maps; none becomes a confidence carried to the result.

### Whole chain and decisions

- [stage Q (uncertainty)](../stages/Q-uncertainty.md) and [stage R (calibration and verification workflows)](../stages/R-calibration-and-verification.md): the [substitution method](../glossary/s.md#substitution-method), a budget from the [maximum permissible error](../glossary/m.md#maximum-permissible-error) [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md) and multiple orientations [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md) evaluate everything at once.
- They need calibrated parts or artefacts and data from [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) onward; see [Experimental uncertainty routes](../stages/experimental-uncertainty-routes.md).
- [stage S (results data model)](../stages/S-results-data-model.md): [decision rules](../glossary/d.md#decision-rule) for one characteristic [ISO 14253-1](../sources/i/iso-14253-1-decision-rules_iso_2017.md) [JCGM 106](../sources/u/uncertainty-conformity-assessment_jcgm_2012.md), and joint risk over correlated ones [Kuselman et al. 2021](../sources/f/false-decision-risks-multicomponent-iupac-citac_kuselman_2020.md).
- Break: no source on dimensional characteristics combines hundreds of decisions; see [Conformity decisions across many characteristics](../stages/conformity-decisions-many-characteristics.md).

## What each data level allows

- [D0 (raw projections)](../data-levels/D0-raw-projections.md) and [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): the simulation routes and Monte Carlo reconstruction need projections and the geometry uncertainty.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): experimental routes, surface probabilities, segmentation uncertainty and [conformity](../glossary/c.md#conformity) risks remain; the geometry routes are lost.
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2, plus an unknown post-processing that no source treats as a contributor.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): only point-cloud and alignment covariances remain; no source quantifies CT uncertainty from a mesh alone.

## Learned stages

[Uncertainty of learned stages](../stages/uncertainty-of-learned-stages.md) holds the methods: a metrology institute's requirements and tests [NPL MS 34](../sources/u/uncertainty-evaluation-machine-learning_thompson_2022.md), [deep ensembles](../glossary/d.md#deep-ensemble), [Monte Carlo dropout](../glossary/m.md#monte-carlo-dropout) and [conformal prediction](../glossary/c.md#conformal-prediction), and attribution across a cascade of learned stages [Feiner et al. 2023](../sources/u/uncertainty-attribution-medical-imaging-pipelines_feiner_2023.md).
All need labelled data from the measurement domain, and none carries the uncertainty of the input through the network.
[Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md) adds the framework view; the papers on [traceability](../glossary/t.md#traceability) of learned CT measurement are paywalled.

## Physical contributors and material

Simulation has put numbers on single effects: gain correction, [focal-spot](../glossary/f.md#focal-spot) blur, detector blur and noise on one [hole plate](../glossary/h.md#hole-plate) [Yosifov et al. 2026](../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md), and image noise [Reuter et al. 2021](../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md).
Voxel discretisation [Caebergs & Cox 2021](../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md) and [defect](../glossary/d.md#defect) size [Song & Zhang 2023](../sources/c/ct-defect-size-uncertainty_song_2023.md) are named contributors; GPS adds specification and [method uncertainty](../glossary/m.md#method-uncertainty) [Morse et al. 2018b](../sources/t/tolerancing-managing-uncertainty_morse_2018.md).
[Uncertainty from pixels, voxels and quantisation](../topics/uncertainty-and-conformity/discretisation-and-quantisation-uncertainty.md) has the pixel and voxel examples.

[Material limits and measurement confidence](../topics/xray-physics-and-material-limits/material-limits-and-confidence.md) collects what bears on the project's request that confidence scale with material: penetration limits, a [transmission threshold](../glossary/r.md#relative-transmission) [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) and material-dependent errors [Matsuzaki et al. 2015](../sources/m/material-dependent-xct-errors_matsuzaki_2015.md).
No source turns them into a confidence value.
[Reference objects](../topics/reference-objects/README.md) adds that the propagation of artefact calibration uncertainty to real parts of other material and size is an open question.

## Reporting the uncertainty

QIF results allow a combined uncertainty but do not require one and give no [coverage factor](../glossary/c.md#coverage-factor) [Dimensional Metrology Standards Consortium 2018b](../sources/q/qif3-results-statistics-schema_dmsc_2018.md); [D-SI](../glossary/d.md#d-si) carries an expanded uncertainty and a covariance [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md).
Formats are compared in [Ríos et al. 2020](../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md); see [Uncertainty in reports and result formats](../topics/report-formats/uncertainty-in-report-formats.md) and the thread [Results data model and records](results-and-records.md).

## Reproducibility as a contributor

Several reconstruction and learning tools state GPU- or version-dependent results; see [Non-determinism in GPUs and learned components](../topics/reproducibility-and-archival/gpu-and-machine-learning-non-determinism.md).
[Floating-point results across platforms](../topics/reproducibility-and-archival/floating-point-reproducibility.md) and [Accepting a re-run](../topics/reproducibility-and-archival/accepting-a-re-run.md) hold a voxel-wise stability test [Chatelain et al. 2024](../sources/n/numerical-variability-stability-tests_chatelain_2024.md) and a bitwise-reproducible solver [Mukunoki et al. 2021](../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md); no tomography source on [bitwise reproducibility](../glossary/b.md#bitwise-reproducibility) was found.

## Tools

- Propagation: [GUM Tree Calculator](../software/gum-tree-calculator.md) (MIT), [uncertainties](../software/uncertainties.md) (BSD-3-Clause), [PyDynamic](../software/pydynamic.md) (LGPL-3.0), [EUCoM open software](../software/eucom-open-software.md) (CC-BY-NC-3.0).
- Simulation back ends: [gVXR](../software/gvxr.md), [GATE / OpenGATE](../software/gate-opengate.md) on [Geant4](../software/geant4.md), [CTSimU toolbox](../software/ctsimu-toolbox.md).
- Not found as open code: virtual-CT or virtual-CMM uncertainty programs (one sits behind a login), the source of a web uncertainty calculator, and Bayesian tools for dimensional metrology.

## Gaps and open questions

- One uncertainty representation through the whole chain; CT uncertainty from a mesh alone; the covariance of a CT point cloud.
- Traceable [validation](../glossary/v.md#validation) of learned measurement stages; combining hundreds of decisions on dimensional characteristics.
- A mapping from material and thickness to a confidence carried to the result.
- The full list, with access pointers, is on [Gaps and open questions](gaps-and-open-questions.md).

## See also

- [Uncertainty (stage Q)](../stages/Q-uncertainty.md) — the stage page, with the method families.
- [Data quality and limits (stage P)](../stages/P-data-quality.md) — indicators that come before an uncertainty.
- [Results data model and records](results-and-records.md) — how value, uncertainty and decision are recorded.
- [Material and defect coverage](material-and-defect-coverage.md) — which materials the uncertainty sources used.

## Sources

- [Athawale et al. 2021](../sources/u/uncertainty-visualization-mc-topology-cases_athawale_2021.md) — Uncertainty visualization of the marching squares and marching cubes topology cases
- [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md) — Data-Driven Computation of Probabilistic Marching Cubes for Efficient Visualization of Level-Set Uncertainty
- [Brossard et al. 2020](../sources/i/icp-covariance-estimation-3d_brossard_2019.md) — A New Approach to 3D ICP Covariance Estimation
- [Caebergs & Cox 2021](../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md) — Effect of considering a 2D or 3D image as a set of pixels or voxels on a computed quantity (EMUE-D5-1-PixelVoxelUncertainty, EMUE activity A2.3.1)
- [Chatelain et al. 2024](../sources/n/numerical-variability-stability-tests_chatelain_2024.md) — A Numerical Variability Approach to Results Stability Tests and Its Application to Neuroimaging
- [CTSimU toolbox](../software/ctsimu-toolbox.md)
- [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md) — Simultaneous Reconstruction and Uncertainty Quantification for Tomography
- [Dimensional Metrology Standards Consortium 2018b](../sources/q/qif3-results-statistics-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas QIFResults.xsd, QIFStatistics.xsd, Statistics.xsd, Traceability.xsd, Characteristics.xsd, Units.xsd, with sample …
- [EUCoM open software](../software/eucom-open-software.md)
- [Feiner et al. 2023](../sources/u/uncertainty-attribution-medical-imaging-pipelines_feiner_2023.md) — Propagation and attribution of uncertainty in medical imaging pipelines
- [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) — Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography
- [Fleßner et al. 2014a](../sources/l/local-quality-value-surface-points-ct_flessner_2014.md) — Evaluating and visualizing the quality of surface points determined from computed tomography volume data
- [Forbes 2022](../sources/s/sensitivity-gaussian-associated-features_forbes_2022.md) — Sensitivity analysis for Gaussian-associated features
- [Forbes et al. 2022](../sources/e/eucom-d2-report_euramet_2022.md) — EUCoM Deliverable D2: guidelines on uncertainty of coordinate measurements a priori using type B evaluation
- [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [GATE / OpenGATE](../software/gate-opengate.md)
- [Geant4](../software/geant4.md)
- [Grześkowiak 2024](../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md) — Niepewność i wiarygodność badań nieniszczących, Część 1
- [GUM Tree Calculator](../software/gum-tree-calculator.md)
- [gVXR](../software/gvxr.md)
- [Hughes et al. 2025](../sources/j/jcgm101-compliant-virtual-experiments_hughes_2025.md) — JCGM 101-compliant uncertainty evaluation using virtual experiments
- [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md) — SmartCom Digital System of Units (D-SI) Guide for the use of the metadata-format used in metrology for the easy-to-use, safe, harmonised and unambiguous digital transfer …
- [ISO 14253-1:2017](../sources/i/iso-14253-1-decision-rules_iso_2017.md) — ISO 14253-1:2017 — Geometrical product specifications (GPS) — Inspection by measurement of workpieces and measuring equipment — Part 1: Decision rules for verifying …
- [ISO 22514-7:2026](../sources/i/iso-22514-7-capability-measurement-processes_iso_2026.md) — ISO 22514-7:2026 — Statistical methods in process management — Capability and performance — Part 7: Capability of measurement processes
- [JCGM 2008a](../sources/g/gum-jcgm100_jcgm_2008.md) — Evaluation of measurement data — Guide to the expression of uncertainty in measurement
- [JCGM 2008b](../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md) — Evaluation of measurement data — Supplement 1 to the GUM — Propagation of distributions using a Monte Carlo method
- [JCGM 2011](../sources/g/gum-supplement2-multivariate_jcgm_2011.md) — Evaluation of measurement data — Supplement 2 to the GUM — Extension to any number of output quantities
- [JCGM 2012a](../sources/u/uncertainty-conformity-assessment_jcgm_2012.md) — Evaluation of measurement data — The role of measurement uncertainty in conformity assessment
- [JCGM 2020](../sources/g/gum-part6-measurement-models_jcgm_2020.md) — Guide to the expression of uncertainty in measurement — Part 6: Developing and using measurement models
- [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md) — Experimental approach for the uncertainty assessment of 3D complex geometry dimensional measurements using computed tomography at the mm and sub-mm scales
- [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md) — Probability of detection of X-ray computed tomography of additive manufacturing defects
- [Kuselman et al. 2021](../sources/f/false-decision-risks-multicomponent-iupac-citac_kuselman_2020.md) — IUPAC/CITAC Guide: Evaluation of risks of false decisions in conformity assessment of a multicomponent material or object due to measurement uncertainty (IUPAC Technical …
- [Matsuzaki et al. 2015](../sources/m/material-dependent-xct-errors_matsuzaki_2015.md) — 幾何形状計測用X線CTにおける試料材質由来の寸法測定誤差に関する研究 [Detecting measurement error caused by object material for dimensional X-ray CT]
- [Morse et al. 2018b](../sources/t/tolerancing-managing-uncertainty_morse_2018.md) — Tolerancing: Managing uncertainty from conceptual design to final product
- [Mossina et al. 2024](../sources/c/conformal-semantic-segmentation-posthoc_mossina_2024.md) — Conformal semantic image segmentation: post-hoc quantification of predictive uncertainty
- [Mukunoki et al. 2021](../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md) — Conjugate Gradient Solvers with High Accuracy and Bit-wise Reproducibility between CPU and GPU using Ozaki scheme
- [Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md) — Estimation and Visualization of Isosurface Uncertainty from Linear and High-Order Interpolation Methods
- [PyDynamic](../software/pydynamic.md)
- [Reuter et al. 2021](../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md) — Simulative Untersuchung des Einflusses von Bildrauschen auf dimensionelle Messungen mit industriellen Computertomografen
- [Ríos et al. 2020](../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md) — A Review, Focused on Data Transfer Standards, of the Uncertainty Representation in the Digital Twin Context
- [Shakarji & Raffaldi 2004](../sources/c/cmm-software-geometry-uncertainties_shakarji_2004.md) — Evaluating Coordinate Measuring Machine Software Geometry Uncertainties Using National and International Standards
- [Song & Zhang 2023](../sources/c/ct-defect-size-uncertainty_song_2023.md) — 工业CT系统检测过程中缺欠尺寸的测量不确定度 [Measurement uncertainty of defect (missing) dimensions in the detection process of industrial CT systems]
- [Thompson et al. 2021](../sources/u/uncertainty-evaluation-machine-learning_thompson_2022.md) — Uncertainty evaluation for machine learning
- [uncertainties](../software/uncertainties.md)
- [VDA QMC 2021](../sources/v/vda5-measurement-test-processes_vda_2021.md) — VDA Band 5: Mess- und Prüfprozesse — Eignung, Planung und Management (Measurement and inspection processes — capability, planning and management)
- [VDI/VDE 2630 Blatt 2.1:2015-06](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md) — VDI/VDE 2630 Blatt 2.1:2015-06 — Bestimmung der Messunsicherheit und der Prüfprozesseignung von Koordinatenmessgeräten mit CT-Sensoren / Determination of the uncertainty …
- [VDI/VDE 2630 Blatt 2.2](../sources/v/vdi-vde-2630-2-2-simulation-software-draft_vdi_2026.md) — VDI/VDE 2630 Blatt 2.2 — Entwurf:2026-01 Bestimmung der Messunsicherheit durch Simulation — Basisqualifizierung von Software zur Durchstrahlungssimulation / …
- [Yosifov et al. 2026](../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md) — Investigating the influence of individual physical effects on dimensional measurement deviations using XCT simulations
- [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md) — Uncertainty determination of X-ray computed tomography dimensional measurements of additively manufactured metal lattice structures. euspen's 21st International …

## Built from

- [overviews/T12.md](../../overviews/T12.md) — § 4.1; § 5.2 items on uncertainty; § 5.3 rows on uncertainty
- [overviews/P0.md](../../overviews/P0.md) — § 3.1 (uncertainty frameworks); § 3.2 (decision rules)
- [PROJECT.md](../../PROJECT.md) — "Accuracy and confidence"

<!-- referenced-by:start -->
## Referenced by

- [Cross-cutting threads](README.md)
- [Defect type coverage](defect-type-coverage.md)
- [Defects, voids and fill (stage O)](../stages/O-defects-voids-fill.md)
- [Dimensional evaluation (stage N)](../stages/N-dimensional-evaluation.md)
- [Gaps and open questions](gaps-and-open-questions.md)
- [Interpolation and sampling (stage H)](../stages/H-interpolation.md)
- [Learned segmentation](../stages/learned-segmentation.md)
- [Licence landscape of the open-source tools](licence-landscape.md)
- [Material and defect coverage](material-and-defect-coverage.md)
- [Material limits and measurement confidence](../topics/xray-physics-and-material-limits/material-limits-and-confidence.md)
- [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)
- [Overview](../start/overview.md)
- [Pipeline from D2, steps 8 to 14](../data-levels/pipeline-from-d2-steps-8-to-14.md)
- [Propagating uncertainty through point clouds and fitted features](../stages/point-cloud-uncertainty-propagation.md)
- [Provenance, identifiers and signatures](provenance-and-identifiers.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reconstruction (stage D)](../stages/D-reconstruction.md)
- [Reconstruction uncertainty and reproducibility](../stages/reconstruction-uncertainty-and-reproducibility.md)
- [Registration (stage L)](../stages/L-registration.md)
- [Results data model and records](results-and-records.md)
- [Segmentation uncertainty and probabilistic labels](../stages/segmentation-uncertainty.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty (stage Q)](../stages/Q-uncertainty.md)
- [Uncertainty of a registration](../stages/registration-uncertainty.md)
- [Uncertainty of learned stages](../stages/uncertainty-of-learned-stages.md)
- [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)
- [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)
<!-- referenced-by:end -->
