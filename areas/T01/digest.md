# T01 — Data quality, uncertainty, calibration workflows — digest

pass-state: track complete 2026-11-11 (t01-agent)
progress: pass finished with 22 entries, 2 host exclusions, about 17 metadata-only leads blocked (NDT.net, IOP, De Gruyter, metrology-journal.org), 0 supplanted.

## L3 area overview

Scope: stages P (data quality and limits), Q (uncertainty), R (calibration and verification workflows), plus absorbed proposals
P0-17 (virtual / digital reference objects), P0-19 (conformity over many characteristics), P0-20 (uncertainty of learned stages).
Phase 0 already holds the standards side (GUM suite, ISO 15530, VDI/VDE 2630, acceptance tests, artefact families); this pass collected method papers.

Topics and coverage (keys are entries in `sources.md` of this folder unless marked P0-xx):

1. Simulation- and model-based uncertainty for CT (Q; D0 -> D2/D3)
   - Reconstruction-level propagation: Monte Carlo reconstruction with voxel-wise grey-value limits [monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021];
     CAD-surface-point geometry-error surrogate that avoids re-simulating scans [geometry-misalignment-uncertainty-model-ct_ametova_2018];
     variational Bayesian reconstruction with per-voxel posterior variance (region of interest only) [bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019].
   - Convergence of simulation-based evaluation: trial counts of 100 to more than 200 are cited inside [monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021] (from Hiller and Wohlgemuth, both not read).
   - Virtual-CT / simulation cluster (Wohlgemuth, Müller, Hausotte, Orgeldinger, Baldo, Binder, Reuter, Kasperl): all behind NDT.net or IOP walls, see blocked list; P0-06 / P0-07 hold the VDI/VDE 2630-2.2 and 2630-2.3 drafts and Wübbeler 2022.
2. Experimental uncertainty routes (Q, R; D2-D4)
   - Substitution (ISO 15530-3, VDI/VDE 2630-2.1) in P0-06 / P0-07; alternatives here: MPE-derived budget when no calibrated part exists [experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017];
     orientation-randomised "multiple measurements" with a simple calibrated standard [uncertainty-xct-am-dimensional_zanini_2021];
     EUCoM method A (four orientations, ANOVA, sphere and length standards) with D1 procedure and D3/D4 validation [eucom-final-publishable-report_euramet_2022], [eucom-d1-report_euramet_2022], [eucom-d3-d4-report_euramet_2022].
   - EUCoM was not in Phase 0; it is tactile-CMM based and states a CT adaptation of method A "encouraging". ISO 15530-2 (P0-06 entry) is the standardisation target.
3. Point-cloud covariance and feature propagation (Q, N; D4)
   - A priori methods B1 (Gaussian-process-like spatially correlated geometry errors, 3m x 3m covariance, sensitivity matrices) and B2 (essential point sets, closed forms) [eucom-d2-report_euramet_2022], [cmm-influence-factors-length-uncertainty_forbes_2024], [sensitivity-gaussian-associated-features_forbes_2022].
   - These are source-agnostic once a point cloud (from CT surface determination) and its covariance exist; no source here gives the CT point-cloud covariance itself (Senin 2021 in P0-06 is blocked).
4. Conformity decisions (Q, S; P0-19)
   - Joint total risk for several correlated characteristics: multivariate normal prior and likelihood, specific vs global risk [total-risk-false-decision-alloy-correlation_kuselman_2018]; P0-06 [false-decision-risks-multicomponent-iupac-citac_kuselman_2020] covers the guide version; P0-06 [application-iso-17025-mpa-10-01_cia_2023] forbids an overall statement from partial conformities.
   - Decision without a measurand: voxel-based conformance by mutual information with simulated consumer's / producer's risk [segmentation-free-ct-geometric-inspection_petro_2021].
   - Open: how per-characteristic decisions of a first article with hundreds of characteristics combine; no GPS-specific source found in this pass.
5. Uncertainty and calibration of machine-learning stages (Q; P0-20)
   - NMI view: requirements and test of GP, MC dropout and deep ensembles for metrology regression [uncertainty-evaluation-machine-learning_thompson_2022];
     methods: deep ensembles [deep-ensembles-predictive-uncertainty_lakshminarayanan_2016], MC dropout [dropout-bayesian-approximation_gal_2015], review [uncertainty-quantification-deep-learning-review_abdar_2020].
   - Segmentation: calibration of per-voxel probabilities (ECE, reliability diagrams, ensembling) [confidence-calibration-segmentation_mehrtash_2020]; conformal coverage guarantees [conformal-semantic-segmentation-posthoc_mossina_2024], [conformal-prediction-gentle-introduction_angelopoulos_2021].
   - Pipelines: propagation through two learned stages with per-stage contribution [uncertainty-attribution-medical-imaging-pipelines_feiner_2023].
   - Medical-domain sources (Mehrtash, Feiner) are included only because the mathematics transfers to any image or volume.
   - Leads without open copies: Bilson, Cox, Pustogvar 2025 (Metrologia framework for classification models), Maculotti et al. 2025 (CNN defect measurement traceability), Lanza et al. 2026 CIRP Annals review (P0-06 gap).
6. Data quality and detectability (P; D2-D3)
   - Detectability by simulated hit/miss POD for segmentation methods [defect-detectability-pod-traditional-dl_yosifov_2023] (further POD material belongs to T06; P0-08 / P0-09 hold detail-detectability and contrast gauges).
   - Local surface-point quality indicator (Müller, Butzhammer, Wohlgemuth 2020) is host-excluded; no open source for per-voxel or per-region reliability flags was found beyond reconstruction-uncertainty maps (topic 1).
7. Calibration and verification workflows (R)
   - Beyond Phase 0: workpiece-independent scale correction with a sphere standard inside the multiple-measurements route [uncertainty-xct-am-dimensional_zanini_2021]; MPE-from-artefacts route [experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017]; EUCoM spreadsheets (Zenodo doi:10.5281/zenodo.6563175, data 6563144) not fetched.
8. Virtual reference objects (P0-17)
   - Little open material: Bircher 2021 and CTSimU are in P0-09 / P0-04; simulation-validation papers (Reuter, Braun, Binder) are blocked; EUCoM leads on numerical artefacts with correlated form errors (Forbes 2021, doi:10.1016/j.measen.2021.100302) not fetched.
   - Reference-data-set testing of mathematical software (Lines and Smith 2017) could not be reached.

Gaps and open questions carried on:
- How the reconstruction-level uncertainty (topic 1) is turned into one uncertainty representation that also covers surface determination, registration and fitting (topic 3); no source covers the full chain.
- Sparse leads: when a virtual experiment may replace an experimental budget; JCGM 101 compliance conditions for virtual CT (P0-06 Wübbeler / Hughes).
- No source quantifies uncertainty for CT at D4 (surface) when only a mesh is available.
- ML-stage traceability beyond NPL MS 34: no open source gives traceable validation procedures for segmentation networks in dimensional CT.
- Conformity with very many characteristics (P0-19) remains thin.
- Phase 0 gap "which document a CT acceptance test should cite" and ILC scoring were not re-addressed (standards, outside this pass's method focus).

Saturation estimate: not saturated for walled clusters; for openly reachable material the last seven query rounds (virtual reference, calibration, bootstrap, Bayesian MSA, guard-band) returned under 10 % new relevant open items, so open-web saturation is about 70 %.

Terminology: Monte Carlo reconstruction (MCR); Monte Carlo simulation (MCS); substitution method; multiple measurements approach; method A / B1 / B2 (EUCoM); point-cloud variance matrix; essential point set; ECE (expected calibration error); split conformal prediction; POD (probability of detection); specific vs global risk; consumer's / producer's risk; MPE-based uncertainty. German: Substitutionsverfahren, Messunsicherheitsbudget, Konformitätsaussage. French: incertitude de mesure, déclaration de conformité.

## L2 topic notes

### Reconstruction-level uncertainty approaches (cross-reference)
- MCR varies geometry only and keeps the rest of the physics ideal; the geometry-error surrogate varies the same inputs without any reconstruction; the Bayesian thesis treats the reconstruction itself as an estimator with a variance.
  Inputs of all three are geometry-calibration uncertainties (D0 level), so they need either projections or a vendor-supplied geometry description with uncertainties.
- Reported storage and trial constraints: 50 trials of 2000^3 volumes was the proof-of-concept limit of MCR; VBA posterior variances only for a region of interest.

### Experimental routes compared by what they need
- ISO 15530-3 substitution: calibrated, similar workpiece (P0-06). MPE route: several calibrated artefacts, any workpiece. Multiple-measurements / EUCoM A: the workpiece in four or five orientations plus a sphere and length standards.
- Reported agreement: Zanini 2021 expanded uncertainty close to substitution (E_n < 1); EUCoM validation found method A mostly consistent with reference but possibly high or low in some cases (attributed).

### ML uncertainty method family
- Ensembles and MC dropout give predictive spread; conformal methods give coverage on held-out calibration data; ECE and reliability diagrams measure calibration; NPL MS 34 lists requirements (bias, generalisation, random effects, missing data, input-uncertainty propagation, scalability).
- All need labelled calibration or validation data from the measurement domain; none propagates input-quantity uncertainty through the network in the sources read.
