pass-state: track complete 2026-11-13 (t08-agent)
progress: pass finished with 25 entries, 4 exclusion lines (3 use-restriction/out-of-scope items plus 1 host-level), 9 blocked or metadata-only leads, 0 supplanted.

# T08 — Projection correction, geometry calibration, reconstruction — digest

## L3 area overview

Scope: stage B (projection correction), stage C (geometry calibration), stage D (reconstruction); all need D0 (raw projections, flat/dark fields, geometry, spectrum) or D1 (corrected projections).
Volume-domain artefact methods (beam-hardening reprojection, volume ring removal, metal artefact reduction) are T03; this track cross-references them.
Reconstruction variance and uncertainty are in T01 / T02 (Chapdelaine, Ferrucci, Dasgupta, Ametova); toolbox surveys are T10.
Keys are slugs in `sources.md` of this folder unless marked "xref" (entry held in another area).
This pass is a seed plus targeted snowball: one to three sources per family, mostly arXiv, university and PMC copies. Many method papers have a medical origin; each entry says what transfers.

Topics and coverage:

1. Flat-field, detector response and ring artefacts (B; D0-D1)
   - Per-pixel energy-dependent response as the cause of residual rings: [ring-artifact-removal-scintillator-variations_vagberg_2017] (scintillator thickness map from a filter-series).
   - Generalising the two-point flat field: pixel-wise response fitted from a detector sweep [pixelwise-response-correction-ring-artifact_croton_2018]; flat-field uncertainty modelled inside reconstruction [convex-reconstruction-uncertain-flat-fields_aggrawal_2017]; low-rank spectral flat fields [low-rank-flat-field-correction-spectral-ct_bangsgaard_2022] (neutron data).
   - Sinogram-domain stripe removal: implicit neural representation [ring-artifacts-implicit-neural-representation-sinogram_shi_2024]; median / polyphase filters [ring-artifacts-stripe-classification-median-sinogram_zou_2025] (synchrotron test data).
   - xref T03: ring-artifact-correction-feature-sensitive_wedekind_2022, sparsity-ring-artifact-elimination-ct_selim_2022, dual-domain-regularization-ring-artifact-ct_zhu_2024.
   - Blocked: Lifton & Liu 2019 multi-point flat field (industrial XCT), Vo et al. 2018, Van Nieuwenhove 2015 dynamic (eigen) flat fields.
2. Detector lag, noise model, drift (B; D0)
   - Lag: only a medical a-Si hardware method, abstract level [detector-lag-forward-bias-a-si-flat-panel_starman_2012]; linear and nonlinear deconvolution lag models are named in search snippets only (no readable source).
   - Noise: mixed Poisson-Gaussian for raw counts including non-positive values [poisson-gaussian-statistical-ct-reconstruction_ding_2018]; Poisson with blank scan and background in [polyenergetic-statistical-reconstruction_elbakri_2002].
   - Focal-spot / thermal drift: no readable source in this pass (xref P0-09 thermal-drift-geometric-errors-ct_deoliveira_2014; xref P0-08 flat-panel-crosstalk-spatial-resolution_karimi_2022 for spot-size effect); a TV-prior / drift lead (Zhao 2015) lists drift as future work [geometric-parameters-two-piece-ball-micro-ct_zhao_2015].
3. Scatter estimation and correction (B, D; D0)
   - Kernel superposition with ambient scatter measured on a dual-source micro-focus system [scatter-correction-microfocus-dual-source_sun_2025].
   - Learned: physics-inspired network using an initial reconstruction [scatter-correction-physics-inspired-deep-learning_iskender_2021] (Monte Carlo training).
   - Scatter inside iterative polyenergetic reconstruction, with a beam-stop-array comparison [polyenergetic-scatter-model-fusion-cbct_mason_2018].
   - xref (physics and measurement): P0-08 anti-scatter-grid-industrial-xct_lifton_2025, xray-scatter-defect-detection-pod_andriiashen_2024, scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016, scatter-correction-high-energy-tomography_tisseur_2018; T03 scatter-correction-regularized-deconvolution-cbct_xie_2016.
   - Blocked: Ruhrnschopf & Klingenbeck 2011 (two-part review), Shiroma et al. (industrial CBCT, Boltzmann solver), Zhang 2009 Chinese review (earlier wall), Lifton 2015 thesis (earlier wall).
4. Beam hardening and polychromatic modelling (B, D; D0)
   - Statistical polyenergetic model with material basis [polyenergetic-statistical-reconstruction_elbakri_2002]; blind single-material mass-attenuation-spectrum estimation [polychromatic-reconstruction-mass-attenuation-spectrum_gu_2015].
   - xref T03 for linearisation and reprojection: beam-hardening-correction-methods-review_ahmed_2018, iterative-beam-hardening-correction-ct_vangompel_2011, multi-material-beam-hardening-correction-ct_zhao_2018, beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019; xref P0-08 xcal-model-based-spectral-calibration_li_2025.
5. Geometry calibration (C; D0)
   - Phantom-based: bundle adjustment with imprecise bead positions and per-view geometry [geometric-calibration-bundle-adjustment-cbct_ladikos_2012]; single-position two-piece ruby-ball phantom [geometric-parameters-two-piece-ball-micro-ct_zhao_2015]; known-size object plus cross-correlation objective, with non-unique parameters [geometry-parameter-estimation-sparse-xray-log-imaging_senchukova_2022].
   - Differentiable optimisation of per-view poses with analytic projector gradients [differentiable-projector-rigid-motion-geometry_jiang_2025].
   - View-dependent detector displacement entering the forward model (detector shifting for rings) [mbir-view-dependent-detector-displacements-cbct_topcicek_2026].
   - xref: cone-beam-autocalibration-vector-geometry_graetz_2021, geometrical-calibration-xct-review_ferrucci_2015, mesofocus-450kv-ct-geometric-calibration_zscherpel_2022, detector-distortion-reference-xct_kajima_2014 (P0-04 / P0-09), xct-sensitivity-geometry-errors-nistir8393_muralikrishnan_2021, geometry-misalignment-uncertainty-model-ct_ametova_2018 (T01).
   - Blocked or no readable copy: Patel 2009 and Meng 2012 projection-only self-calibration, Wein 2011 self-calibration of geometric and radiometric parameters, Lesaint 2017 (consistency conditions; excluded for an IEEE personal-use stamp), Cai 2017 sinogram symmetry.
6. Reconstruction algorithms (D; D0-D1)
   - Analytical: FDK-induced position-dependent deviation on spheres and hole plates [fdk-geometric-deviation-cone-beam-measurement_xue_2014].
   - Algebraic / few views: OS-SART settings (subsets, initial volume, iterations) vs number of projections, against CMM values [os-sart-limited-projections-xct-geometric-measurement_yue_2025]; xref P0-08 rossides_2022 (Metrologia 59:044003: fast scans, CGLS and TV vs FDK, bias and variance).
   - Constrained TV (ASD-POCS) for limited angle and cone-angle artefacts [asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008].
   - Statistical / model-based: [polyenergetic-statistical-reconstruction_elbakri_2002], [poisson-gaussian-statistical-ct-reconstruction_ding_2018], [convex-reconstruction-uncertain-flat-fields_aggrawal_2017].
   - Learned: NN-FDK [nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020]; CNN prior in iterative reconstruction for dense metal [learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025].
   - CAD prior: projection selection, CAD-to-projection registration, mask and tetrahedral reconstruction, dictionary denoising [cad-prior-sparse-view-xray-tomography-thesis_bussy_2024]; xref T04 registration entries.
   - Toolbox papers with algorithm content: [core-imaging-library-python-framework-tomography_jorgensen_2021]; xref astra-toolbox-fast-flexible_vanaarle_2016, tigre-v3-iterative-toolbox_biguri_2025, rtk-3d-circular-geometry_rtk_2026.
   - Reconstruction uncertainty: xref monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021, bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019, gp-tomography-reconstruction-uncertainty_dasgupta_2023.
   - Reproducibility of iterative reconstruction: nothing tomography-specific found (two queries).

Data levels needed (summary of `data-levels:` fields):
- D0 only: per-pixel response / sweep calibration, filter-series scintillator mapping, raw-count noise models, polyenergetic and blind-spectrum models, flat-field-uncertainty reconstruction, scatter models that use geometry and spectrum, bead / ball phantom calibration, detector lag hardware modes.
- D0-D1: sinogram ring filters, algebraic and TV reconstruction, FDK and learned FDK, CAD-prior reconstruction (also needs the CAD).
- A D2-like intermediate (initial reconstruction) is an input to the physics-inspired scatter network.
- Nothing in this pass works from D2 or later alone; the entries mark where D1 loses information (flat-field frames, raw statistics, spectrum).

Coverage assessment and gaps:
- Thin or absent: detector lag and afterglow for industrial panels, burn-in; bad-pixel detection and interpolation (only the PW Nelms lead, and a CNN lead via aggregators); drift / focal-spot movement estimation from projections; Poisson-Gaussian parameter estimation (photon-transfer) for industrial panels; bitwise reproducibility of GPU reconstruction; helical and laminography reconstruction; photon-counting detector corrections beyond one neutron paper; Monte Carlo scatter workflows (gVXR, Geant4) as correction tools.
- No source here evaluates a correction stage by its effect on dimensional (metrological) error, except yue_2025, xue_2014 and the xref Rossides 2022 paper.
- Several entries use medical phantoms or synchrotron data; transfer to lab industrial scanners is stated by authors only for some.
- Open question for later tracks: which of these corrections vendors apply before exporting D1, and whether the applied steps are recorded.

Saturation: not saturated (seed pass). Evidence: 14 of the last 16 distinct queries returned at least one new includable item; the lag, drift, bad-pixel and reproducibility queries returned almost nothing readable.

Terminology (including original-language leads):
- flat-field / gain-offset correction (Hellfeld- und Dunkelbildkorrektur, correction de champ plat); dynamic / eigen flat field; multi-point (piecewise linear) flat field; pixel-wise response; bad / dead / defective pixel; lag, afterglow, ghosting, radar artefact, burn-in; ring artefact (Ringartefakt, artefact en anneaux), stripe artefact; Beer-Lambert, log transform, beam-hardening linearisation.
- scatter-to-primary ratio, scatter kernel superposition (SKS), beam stop array (BSA), beam hole array, primary modulation, ambient scatter, cross-scatter, deep scatter estimation (DSE).
- geometry: vector geometry, projection matrix, bundle adjustment, DLT, data consistency conditions (DCC), self- / on-line / auto-calibration, detector tilt / slant / skew, centre-of-rotation offset, detector shifting.
- reconstruction: FDK, FBP, SART, OS-SART, SIRT, CGLS, ASD-POCS, MBIR, PWLS, penalised likelihood, ordered subsets, plug-and-play prior, NN-FDK, sparse-view, limited-angle, mask reconstruction, distance-driven projector.

## L2 topic digests

(Grouped lists are in L3 above, one line per family; details live in each source entry.)

Cross-area notes:
- P0-04: geometry conventions (CTSimU, RTK, TIGRE, ASTRA) are described for the toolboxes; [mbir-view-dependent-detector-displacements-cbct_topcicek_2026] and [geometric-calibration-bundle-adjustment-cbct_ladikos_2012] both treat per-view geometry that a circular-orbit container cannot record.
- P0-08: scatter and detector-physics measurements feed stage B models; Mason 2018 and Iskender 2021 consume spectrum and reconstruction estimates.
- T03: ring and beam-hardening methods in the volume domain; this track adds projection-domain variants and detector-side calibration.
- T04: CAD-to-projection registration in Bussy 2024 relates to scan-to-CAD registration (D2-D4).
