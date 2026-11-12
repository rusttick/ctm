# T04 — Registration and multi-scan fusion — digest

pass-state: track complete 2026-11-12 (t04-agent)
progress: pass finished with 26 entries (sources.md), 2 exclusion lines (excluded.md: 1 ip-restricted, 1 use-restriction), about 25 blocked or metadata-only leads logged, 0 supplanted.
OpenAlex was not used (daily budget reported used up); discovery ran through WebSearch, Crossref, arXiv, NIST, university and publisher pages.

## L3 area overview

Scope: stage L (registration: scan-to-CAD, scan-to-scan, volume-to-volume, uncertainty of the registration itself, datum / RPS alignment) and stage M (multi-scan fusion: different orientations, energies, resolutions; CT with tactile or optical data; Bayesian / GP / weighted fusion; joint reconstruction).
Keys are entries in `sources.md` of this folder unless marked P0-xx / T0x.

Central observations (descriptive):
- Registration is a family of mostly D4 (point / surface) methods, taken from robotics and graphics (ICP and variants, global and robust methods, probabilistic methods).
  Almost none of the algorithm papers were written for CT; the CT-specific papers register either surfaces extracted from a volume (D4), a CAD model against the grey-value volume (D2), or a CAD mesh against raw projections (D0/D1).
- The datum side of registration (GD&T datum reference frames) is covered here only by the NIST datum-plane fitting papers (constrained L1 / L2 / total least squares).
  No open source was found that compares ISO 5459 association with the ASME constrained-L2 default or that quantifies datum-based versus best-fit alignment for CT data (the gap named in the Phase 0 overview remains open; the Phase 0 sources on it are blocked).
- Fusion papers fall into three groups: (a) multi-pose / multi-orientation scans of one object combined in the volume or projection domain (artefact reduction), (b) multi-sensor point-cloud fusion with a probabilistic model (GP residual models, covariance-weighted), documented for optical + CMM data but not for CT in the sources that could be read, (c) dual-energy fusion (edge-based weighted arithmetic fusion after multi-resolution mutual-information registration; read in the Heinzl thesis, T02).
- Registration uncertainty is treated by ICP covariance papers (robotics), a point-based TRE/FLE framework (bio-imaging origin), and by one CT paper reporting registration error in pixels. No CT-specific registration uncertainty budget was found.

## Topics and coverage (L2)

1. Local ICP: variants, probabilistic forms, taxonomy (L; D4)
   - Stage-by-stage taxonomy (selection, matching, weighting, rejection, metric, minimisation), normal-space sampling [icp-variants-efficient_rusinkiewicz_2001].
   - Probabilistic plane-to-plane form with per-point covariance from neighbours [generalized-icp_segal_2009].
   - Soft-correspondence GMM / EM registration, rigid and non-rigid [coherent-point-drift-registration_myronenko_2010].
   - Survey of optimisation-based, learned and cross-source registration [point-cloud-registration-survey_huang_2021].
   - Original ICP papers (Besl & McKay 1992, Chen & Medioni 1992) and closed-form rigid fits (Horn 1987, Arun et al. 1987) are paywalled; the review by Pomerleau et al. 2015 is paywalled (all logged as blocked).
2. Global and robust registration (L; D4)
   - Branch-and-bound global optimum of the ICP metric [go-icp-global-optimal-registration_yang_2016].
   - Robust graduated objective on fixed feature correspondences, 0.2 s per pair as stated [fast-global-registration_zhou_2016].
   - Certifiable truncated-least-squares registration robust to over 99 % outlier correspondences [teaser-certifiable-point-cloud-registration_yang_2020].
3. Uncertainty of the registration itself (L, Q; D4 and point-based)
   - ICP covariance depends on the initialisation distribution; closed form on SE(3) with noise and bias terms [icp-covariance-estimation-3d_brossard_2019].
   - Sampling the pose posterior by SGLD (data-association errors, symmetries) [bayesian-icp-motion-uncertainty_maken_2020]; learned heteroscedastic / epistemic covariance [deep-bayesian-icp-covariance_demaio_2022].
   - Point-based (fiducial) registration: analytic error ellipse with anisotropic noise via multivariate regression; leave-one-out underestimates [registration-error-estimation-framework-correlative_potier_2021] (bio-imaging origin, mathematics transferable).
   - Registration error reported as a quantity in CT: 0.05-0.1 pixel (simulated) and 0.36-0.42 pixel against CT-derived values [gas-turbine-blade-3d2d-registration-ct_valtchanov_2025]; ICP error versus part deviation on test parts [variance-comparison-volumetric-industrial-ct_malik_2008].
   - Cross-reference: T01 covariance propagation for point clouds and Forbes methods (areas/T01/digest.md); registration covariance is a missing link between the two.
4. Scan-to-CAD registration for CT data (L; D0-D4)
   - D4: ICP of a CAD surface to a surface extracted from the volume, with user control points for initialisation [variance-comparison-volumetric-industrial-ct_malik_2008].
   - D2: CAD voxelised and aligned to the grey-value volume by axis estimation (ellipse fits, RANSAC, PCA) and overlap maximisation, argued as free of threshold dependence, for turned (rotationally symmetric) parts [cad-to-ct-registration-cylinders-ellipse-axis_ogonowski_2026].
   - D2 non-rigid: CAD-to-XCT deformation by a VoxelMorph-type unsupervised network for AM structures, Dice-based evaluation [dl-3d-volume-correlation-am-xct_chand_2025].
   - D0/D1: CAD mesh components registered directly to radiographs by mutual information with sequential multipart registration and view selection [gas-turbine-blade-3d2d-registration-ct_valtchanov_2025].
   - Leads (blocked): CAD mesh to CT volume of an assembly via ICP with feature extraction (Springer Visual Computer 2007); fully automated CT-to-CAD registration (PubMed 31594280 lead); datum-constrained fine registration that keeps datum features fixed (MDPI Eng 2025); CMM data integrated into a CAD-based mesh (T&F, AI-reserving host).
5. Datum, RPS and best-fit alignment (L, N; D4)
   - Constrained L2 datum plane (contact like L1, self-balancing like least squares) [constrained-l2-planar-datum-establishment_shakarji_2015]; convex-hull / Gauss-map algorithm [constrained-total-least-squares-planar-datum_shakarji_2016]; contact-point counts for primary, secondary planes and parallel planes, convexity [constrained-least-squares-planes-parallel-planes-datums_shakarji_2017].
   - Cross-reference: P0-02 [median-lines-planes-coordinate-metrology_shakarji_2025], iso-5459, [asme-y14-5-1], [drf-composition-principle_wu_2016]; berez_2026 (blocked there).
   - Not found open: RPS (reference point system) alignment papers, best-fit versus datum alignment comparisons on CT data, pose-dependence of DRF construction (the P0-09 pose-dependence finding is not followed by a method source here). Search results on this topic were mostly vendor and forum pages (commercial-doc / T4, not used).
6. Volume-to-volume (intensity-based) registration (L; D2-D3)
   - Generic framework of metric + transform + optimiser, Mattes mutual information, multi-resolution pyramids, parameter scaling [itk-image-registration-framework_avants_2014] (medical origin).
   - In CT use: mutual-information multi-resolution registration of low- and high-energy volumes (Heinzl thesis, T02 analysis-visualization-industrial-ct_heinzl_2008, section 3.3.2; high-energy volume as fixed image); moment-based initial alignment plus mutual-information refinement for rotated rescans [registration-based-multi-orientation-tomography_kostenko_2018]; normalised-mutual-information registration of 6 and 2 micrometre scans [multi-resolution-micro-ct-deep-learning-multiscale_jackson_2022].
7. Fusion of scans at different orientations (M; D0-D2)
   - Projection-domain joint reconstruction with per-scan transform: PWLS / Student's-t algebraic methods with intensity weights, compared with weighted FDK-volume fusion [registration-based-multi-orientation-tomography_kostenko_2018].
   - Consensus-equilibrium (MACE) joint reconstruction with rigid pose transforms in the proximal maps [multi-pose-fusion-sparse-view-consensus-equilibrium_yang_2022]; pixel-weighted agent fusion for metal artefacts, tested on a plastic part with metal discs [pixel-weighted-multi-pose-fusion-metal-artifact_yang_2024].
   - Image-domain fusion (mean, min/max, weighted sum of registered per-pose volumes) is named in these papers as the simpler alternative.
   - Orientation selection by simulated projections and a multi-material fusion paper (J. Manuf. Processes 2025), CIRP-JMST 2023 multiple-orientation uncertainty study, KIT 14-orientation study: all blocked (PW / BW / RW), metadata only.
8. Fusion across energies (M; D0-D2)
   - Edge-region weighted arithmetic fusion of low- and high-energy volumes after registration, with difference-limited weights (Heinzl thesis; T02).
   - Joint multi-energy reconstruction with coupled-channel regularisation [multi-energy-ct-nonlocal-total-nuclear-generalized-variation_cheng_2019] (medical framing).
   - Leads blocked: non-linear fusion of dual-energy projections for industrial components (ResearchGate listing, no full text); multi-material gap measurements with dual-energy (PW).
9. Fusion across resolutions and fields of view (M; D2)
   - Region-of-interest scans at several voxel sizes analysed separately, no fusion [local-fibre-orientation-roi-ct_baranowski_2020].
   - Registered HR / LR pairs for super-resolution [multi-resolution-micro-ct-deep-learning-multiscale_jackson_2022]; see also T03 super-resolution entries.
   - Cascade registration of micro-CT volumes in multiple resolutions (Springer chapter, PW) is the one dedicated fusion lead; industrial CT stitching of overlapping scans: no dedicated source found (medical Fotouhi 2018 and synchrotron stitching surfaced only).
10. Multi-sensor fusion with tactile / optical data (M; D4)
    - Robust surface registration (adaptive distance function, M-estimator) followed by a GP model of residuals between a dense low-accuracy dataset and a sparse high-accuracy dataset [gp-multisensor-fusion-complex-surfaces_ding_2020]; limited to two datasets, no sensor uncertainty priors.
    - Leads blocked: Colosimo / Pacella / Senin GP fusion (PW), GP maximum-likelihood fusion for multi-sensor CMM (MDPI, 403), GP Bayesian inference system (PMC reCAPTCHA), proximity-weighted correction of high-density high-uncertainty clouds with low-density reference points (PW), the surface-metrology data-fusion mathematical review by Wang, Leach and Jiang 2015 (repository copy excluded for its use notice; IOP version PW).
    - No Kalman-filter formulation for CT / CMM fusion was found; only generic Kalman sensor-fusion pages that are not metrology sources.
    - Cross-reference: T02 [stochastic-poisson-surface-reconstruction_sellan_2022] and probabilistic marching cubes for per-surface-point uncertainty; T01 point-cloud covariance.

## Data-level requirements (as stated in the sources)

- D0/D1 needed: projection-domain joint multi-pose reconstruction [kostenko, yang x2], CAD-to-radiogram registration [valtchanov], multi-energy joint reconstruction [cheng].
- D2 needed: grey-value CAD registration [ogonowski, chand], volume-to-volume registration [avants, kostenko preliminary volumes, jackson], fusion of registered volumes.
- D4 sufficient: all ICP / global / probabilistic registration and covariance papers, datum-plane fitting, GP multi-sensor fusion.
- D3 (post-processed volumes): no source addressed registration or fusion on filtered or 8-bit volumes; the intensity-based methods assume consistent grey values across scans (Ogonowski argues this fails on uncalibrated volumes; Jackson normalises grey values by a linear map).

## Gaps and open questions

- ISO 5459 association versus ASME constrained L2 for CT-derived points; datum fitting choices and pose dependence: no open method source beyond the NIST planar-datum papers (cylinders, spheres, datum systems with mixed feature types are not covered by the entries held).
- RPS / reference-point alignment and "3-2-1" style alignment on CT data: no source.
- Registration uncertainty propagated into dimensional results for CT: none; ICP covariance formulas come from LiDAR odometry and assume small Gaussian errors or sampled posteriors.
- Fusion of CT with tactile data under an uncertainty model: only optical + CMM GP fusion was readable; the CT-specific reviews and papers are behind paywalls or NDT.net.
- Multi-orientation CT fusion with uncertainty statements or orientation optimisation: mostly blocked; open items are artefact-reduction studies, not uncertainty reductions.
- Non-rigid / thermal / deformation effects between scans (the entries assume rigid objects).
- Whether registration residuals should carry the surface-determination uncertainty of each scan (T02) is not addressed in any entry.

## Saturation

Not saturated. This was a single track pass: the last 10 distinct queries and snowball steps returned roughly 40-50 % new relevant, readable sources before the pass stopped at the source budget.
Not yet covered: Sparse ICP / trimmed ICP and other robust ICP variants on author pages; NDT / NDF (normal distributions transform) registration; Kalman / information-filter formulations; more arXiv registration-uncertainty work (e.g. arXiv:2412.20612, CELLO-3D); language sweeps (German FAU / PTB theses on multi-position CT, Chinese CT-to-CAD registration papers); NIST and PTB reports on alignment in CT.

## Terminology (including original-language terms)

registration / alignment (Ausrichtung, Registrierung); best-fit alignment (Best-Fit-Ausrichtung); RPS, reference point system (Referenzpunktsystem); datum reference frame (DRF); 3-2-1 alignment; ICP, iterative closest point; point-to-point, point-to-plane, plane-to-plane; global registration; correspondence; outlier; certifiable; GMM, EM; TRE (target registration error), FLE (fiducial localisation error), FRE; SE(3); mutual information (Mattes); multi-resolution pyramid; multi-pose / multi-orientation / multi-axis tomography (Mehrlagenmessung); data fusion (Datenfusion); multisensor coordinate metrology (Multisensor-Koordinatenmesstechnik); Gaussian process, kriging; PWLS; consensus equilibrium; dual-energy (DECT) fusion; region-of-interest CT; stitching; digital volume correlation (DVC); VoxelMorph.

## Cross-references

- P0-02: iso-5459, asme-y14-5-1, drf-composition-principle_wu_2016, median-lines-planes-coordinate-metrology_shakarji_2025; P0-03: rp-tessellated-3d-geometry_caxif_2024 (tessellated nominals as registration targets); P0-06: bayesian-part-quality-multistage_papananias_2019, decision-tree-key-comparisons_possolo_2021 (statistics for combining comparison data; not fusion algorithms for point clouds); P0-09: xct-performance-observations-holeplate_corcoran_2016 (pose dependence), multi-sphere standards (fiducials for registration).
- T01: point-cloud covariance, GP-like correlated geometry errors; T02: Heinzl 2008 dual-energy fusion, GP / probabilistic surfaces; T03: multi-position MAR leads (Amirkhanov 2011) and super-resolution; T05: datum fitting feeds GD&T evaluation.

## Topic digests (L2) with entry lists

See "Topics and coverage" above; entries are listed in `sources.md` in the order they were found.
