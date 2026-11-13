pass-state: track complete 2026-11-13 (t07-agent)
progress: pass finished with 29 entries, 7 exclusion lines, about 12 blocked or metadata-only leads, 0 supplanted.

# T07 — Segmentation and surface representation — digest

## L3 area overview

Scope: stage J (material / phase segmentation, D2-D3) and stage K (surface representation, D2 to D4).
Edge / surface determination by thresholds and gradients is T02, defect segmentation T06; this track cross-references them.
Phase 0 supplied only format and material-limit context, so almost everything here is new method literature.
Coverage is a seed pass: one to three sources per method family, mostly arXiv and author copies (graphics, medical-image and materials-science origin).
Almost no source evaluates a stage against dimensional (metrological) error; that gap runs through both stages.
Keys are slugs in `sources.md` of this folder unless marked.

Topics and coverage:

1. Segmentation by intensity statistics (J; D2-D3)
   - Mixture models with blurred interface components that read volume fractions, blur width and noise from the unsegmented histogram plus gradient-magnitude statistics: [blurred-interface-mixture-model-tomography_brenne_2021] (nano-resolution ptychography data).
   - Transition-band handling for three or more phases (transition pixels removed, global threshold on pure regions, distance-function classification, non-Gaussian mixture): [unsupervised-multiphase-segmentation-workflow_west_2017].
   - Global-threshold comparisons for porous media (Iassonov 2009, Schluter 2014) and the Sezgin and Sankur threshold survey were not readable (walls); Otsu successors and minimum-error thresholding appear only as open-source ITK implementation leads.
   - T02 holds threshold-based surface determination (ISO50, local thresholds); T03 holds the noise and blur sources that widen these distributions.
2. Segmentation by graphs, seeds and regions (J; D2-D3)
   - Random walker with per-class probabilities and a noise-model-derived weight function (Poisson, Gaussian): [noise-model-aware-random-walker-segmentation_drees_2022]; Grady 2006 only on unofficial mirrors.
   - Graph cuts: solver benchmark with 3D voxel segmentation instances, multi-label and non-submodular formulations: [min-cut-max-flow-algorithms-review-vision_jensen_2022]; the classic Boykov-Kolmogorov comparison was excluded for a code-use statement (see excluded.md).
   - Watershed and hierarchies: [ultrametric-watersheds-hierarchical-segmentations_najman_2011]; watershed on gradient magnitude in an industrial CT workflow is in T02 [analysis-visualization-industrial-ct_heinzl_2008]; watershed vs k-means vs Otsu for defects in T01 / T06.
   - Markov random fields: HMRF energy as an unsupervised network loss: [hmrf-unet-polyurethane-microct-unsupervised_grolig_2025].
   - Level sets / active contours: not collected as sources; an industrial-CT 3D level-set paper (Measurement 2024) is a blocked lead; Cambridge Core multiphase digital-material paper is TDM-reserved.
3. Learned segmentation (J; D2-D3)
   - Architectures and configuration: [mixed-scale-dense-cnn-image-analysis_pelt_2018], [nnunet-self-adapting-framework_isensee_2018].
   - Materials-science volumes: modular U-Net for glass-fibre PA66 with 10 annotated layers (synchrotron data) [modular-unet-xct-composites-pa66gf_bertoldo_2023]; HMRF-UNet and digital-twin pre-training for PU foam [hmrf-unet-polyurethane-microct-unsupervised_grolig_2025].
   - Foundation models: slice-wise promptable zero-shot with 3D recomposition [sam3d-zero-shot-3d-segmentation_chan_2024]; SAM on CT slices for defects is in T06 [promptable-defect-segmentation-sam-lam-xct_era_2023].
   - Industrial multi-material and CAD-guided learned segmentation (PhysX-ResUNet dataset, Weiss 2024 NDT, ECNDT / CTC 2023 papers) is entirely behind walls (RW / 403 / BW).
   - Training-data note: label needs range from none (unsupervised HMRF loss) through 10 slices to about 1000 images without pre-training; data are mostly non-industrial.
4. Segmentation uncertainty and probabilistic labels (J, Q; D2-D3)
   - Ensemble of plausible segmentations (conditional VAE) [probabilistic-unet-ambiguous-segmentation_kohl_2018]; random-walker class probabilities; fuzzy confidence maps in the HMRF-UNet; mixture-model per-voxel probabilities (BIMM).
   - Topology-level uncertainty of the extraction step for uncertain fields: [uncertainty-visualization-mc-topology-cases_athawale_2021]; level-crossing probability itself is in T02 [probabilistic-marching-cubes-data-driven_athawale_2024].
   - Gap: no source found that propagates segmentation uncertainty into surface position or into a dimensional result with traceability; the closest finds (analytic ISO50 threshold propagation, sampled-threshold studies) are T02 / metadata-only leads.
5. Spectral and dual-energy material decomposition in the volume domain (J; D2)
   - Image-domain decomposition into volume fractions for more than two materials (sparsity, shared edges): [image-domain-multi-material-decomposition-dect_ding_2017]; medical and phantom data.
   - Industrial data-driven (U-Net, simulated training) decomposition: Weiss 2024, blocked:403. P0-08 holds the discrimination limits (CRLB, photon counting); T03 [multi-material-beam-hardening-segmentation_cao_2019] and T02 [analysis-visualization-industrial-ct_heinzl_2008] touch dual-energy fusion.
6. Iso-surface extraction (K; D2-D3)
   - Topology: 256 cases to 33 with face and interior tests for manifold output [marching-cubes-cases-topological-guarantees_lewiner_2003]; tetrahedral decompositions compared by volume, area and Hausdorff / RMS error [comparison-isosurface-extraction-methods_patera_2005]; case-level uncertainty [uncertainty-visualization-mc-topology-cases_athawale_2021].
   - Sharp features and manifoldness: dual contouring from Hermite data (edge intersections and normals) and its manifold-guaranteed adaptive variant [dual-contouring-hermite-data_ju_2002], [manifold-dual-contouring_schaefer_2007]; surface nets (Gibson, MERL) excluded by a use stamp, so SurfaceNets appear only as described inside the dual-contouring paper.
   - Below-grid features: integer edge-intersection counts for arbitrarily many patches per cell [subgrid-marching-tetrahedra_baktash_2026]; needs edge intersections, which a sampled CT volume gives only through a stage-I sub-voxel model.
   - Multi-label / multi-material: quasi-manifold contours and look-up tables inside [dual-contouring-hermite-data_ju_2002]; multi-label marching cubes with non-manifold junctions [material-interface-generation-udf-non-manifold_chen_2025]; fill-fraction weighting from voxelised structures [consistent-interface-reconstruction-fill-fractions_huff_2026] (2D, simulation-coupling origin); representation vocabulary in T02 [multi-material-volumes-modeling_fayolle_2021]; Wu and Sullivan 2003 multiple-material marching cubes is a Wiley lead.
7. Surfaces from points, normals and outliers (K; D4)
   - Surveys: [survey-surface-reconstruction-point-clouds_berger_2017], [survey-benchmark-surface-reconstruction-point-clouds_sulzer_2023]; implicit reconstruction with screening [screened-poisson-surface-reconstruction_kazhdan_2013]; probabilistic variant in T02 [stochastic-poisson-surface-reconstruction_sellan_2022].
   - Normal estimation (PCA plane fitting versus learned weighted jet fitting) [deepfit-surface-fitting-weighted-least-squares_ben-shabat_2020]; denoising and outlier removal [deep-learning-point-cloud-denoising-survey_wang_2025].
8. Mesh smoothing, decimation and repair (K; D4 and D2-derived)
   - Smoothing families and the shrinkage / feature-loss problem: [mesh-denoising-geometric-learning-survey_chen_2022]. One named shrinkage-free smoothing method (a widely cited 1995 paper) is not documented here because of the exclusion rule; see excluded.md.
   - Decimation by quadric error (per-vertex error estimate, no guaranteed bound; topology not kept by default): [surface-simplification-quadric-error-metrics_garland_1997]; topology-safe octree simplification inside the dual-contouring entries.
   - Repair: defect taxonomy and repair families [polygon-mesh-repairing-application-perspective_attene_2013]; occupancy-based watertight manifold generation [manifoldplus-watertight-manifold-triangle-soups_huang_2020] (voxel resolution limits fidelity unless a projection step recovers it).
   - Gap: no source states how smoothing, decimation or repair change dimensional results (diameters, wall thickness, form errors) for CT-derived meshes; metadata-only leads exist for sub-voxel surface refinement of marching-cubes output (ULiege thesis excluded by stamp; ResearchGate surface-tracking paper blocked).

Cross-stage data-level needs (as stated in the entries): J methods in 1-5 need D2 or D3 grey values (D2 where noise statistics matter: mixture, random walker noise weights); dual-energy needs two D2 volumes and known attenuation pairs; K extraction needs D2-D3 plus, for dual contouring and subgrid methods, edge-intersection data from stage I; K mesh operations (smoothing, decimation, repair, normals, outliers) run at D4 and so apply to scanner-exported surfaces and to any D2-derived mesh; none of them can recover information lost between D2 and D4.

Gaps and open questions:
- Dimensional-error effects of each K stage (extraction method, smoothing, decimation, repair, point sampling) are not quantified in any collected source.
- Surface extraction that uses partial-volume fractions or probabilistic labels at sub-voxel level with a stated error: only simulation-field and graphics sources found.
- Multi-material industrial segmentation (metal / plastic / ceramic assemblies) and CAD-guided segmentation: all candidate papers walled.
- Level sets / active contours for phases, Gaussian-process or Bayesian segmentation of CT, and segmentation-aware beam hardening were not sourced.
- Mesh decimation with true error bounds (Hausdorff-bounded schemes), Metro-type mesh comparison, and point-cloud statistical outlier removal papers themselves were not collected.
- Surface nets: no readable source (use stamps).

Saturation: not saturated. Seed pass of about 30 queries and snowball steps; the last ten queries after the first dozen entries still yielded mostly new, relevant items (more than 30 % new), apart from the walled industrial-CT items, which returned only blocked leads.

Terminology: Otsu, minimum error thresholding, Gaussian mixture / EM, hidden Markov random field, random walker, graph cut / min-cut max-flow, alpha-expansion, QPBO, watershed (watershed cuts, ultrametric watershed), level set, active contour, fuzzy confidence map, partial volume effect (PVE), mixel, volume fraction, marching cubes (MC33, asymptotic decider), marching tetrahedra, dual contouring, Hermite data, QEF, SurfaceNets, manifold / quasi-manifold, watertight, non-manifold junction, quadric error metric, Poisson reconstruction, jet fitting, Hausdorff / Chamfer distance, Segmentierung, Schwellwert, Oberflaechenextraktion, Netzreparatur, Netzglaettung.

Proposed new area: "dimensional bias of surface-representation operations" (smoothing, decimation, repair, resampling, sub-voxel extraction versus a reference), because no source quantifies it; it could be folded into T09 / T12 or run as a gap-fill pass.

---

## L2 topic digests

Pointers: each topic list above is the L2 digest for this pass (sources grouped by topic with cross-references); entry-level detail is in `sources.md`.
