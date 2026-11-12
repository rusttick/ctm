# T04 sources (stages L, M)

### icp-covariance-estimation-3d_brossard_2019
- cite: Brossard, M.; Bonnabel, S.; Barrau, A. (2020). A New Approach to 3D ICP Covariance Estimation. IEEE Robotics and Automation Letters 5(2):744-751. doi:10.1109/LRA.2020.2965391 (arXiv:1909.05722)
- lang: en
- type: journal
- tier: T1
- copyright: FR (arXiv version)
- read-copy: https://arxiv.org/pdf/1909.05722v2 (preprint v2; local library/icp-covariance-estimation-3d_brossard_2019.pdf/.txt)
- found: 2026-11-12 WebSearch "ICP registration uncertainty covariance estimation of the rigid transformation point cloud"
- areas: T04
- stages: L, Q
- data-levels: D4 (point clouds or surfaces of any origin; developed on LiDAR scans)
- summary: Covariance of the rigid transformation returned by ICP, on SE(3). Starts from the error sources of Censi (wrong convergence, underconstrained geometry, sensor noise) and adds sensor bias. Main point: the dispersion of the ICP result depends on the uncertainty of the initial pose, so "the covariance of ICP" is meaningful only together with an initialisation distribution. Gives a closed-form expression combining initialisation uncertainty, noise and bias contributions, plus a sampling-based assessment of the local-minimum part.
- concepts: ICP covariance; concentrated Gaussian on SE(3); initialisation-dependent uncertainty; attraction basin; unobservable (underconstrained) directions; sensor bias vs white noise; Censi covariance formula
- inputs/outputs: two point clouds (reading, reference), initial transformation with covariance, sensor noise/bias parameters -> covariance matrix (6 x 6) of the registered pose.
- materials/conditions: robotics LiDAR datasets (point-to-plane ICP); no CT or part data.
- reported-results: consistent covariance versus Monte-Carlo error on the LiDAR datasets used (attributed; numerical figures not extracted).
- stated-limitations: Gaussian (small-error) assumptions; behaviour with large initial errors handled by sampling; evaluated on LiDAR only.
- implementations-mentioned: code made public by the authors (GitHub link in paper); licence not checked.
- follow-up: Censi 2007 (ICRA, "An accurate closed-form estimate of ICP's covariance"); Landry 2019 CELLO-3D; Prakhya 2015 closed-form 3D ICP covariance (MVA proceedings)

### deep-bayesian-icp-covariance_demaio_2022
- cite: De Maio, A.; Lacroix, S. (2022). Deep Bayesian ICP Covariance Estimation. arXiv:2202.11607 (ICRA 2022)
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2202.11607 (preprint v1; local library/deep-bayesian-icp-covariance_demaio_2022.pdf/.txt)
- found: 2026-11-12 WebSearch "ICP registration uncertainty covariance estimation of the rigid transformation point cloud"
- areas: T04
- stages: L, Q
- data-levels: D4 (point clouds)
- summary: Learns a data-dependent error model for ICP: a point-cloud network predicts the covariance of the ICP pose error, with heteroscedastic aleatoric uncertainty from the input data (sensor noise and scene geometry, e.g. corridor-like underconstrained scenes) and epistemic uncertainty from a variational Bayesian approximation. Argues the dominant ICP error source is the input data itself.
- concepts: ICP covariance learning; heteroscedastic aleatoric / epistemic uncertainty; Bayesian deep learning on point clouds; LiDAR odometry
- inputs/outputs: pair of point clouds (+ ICP result) -> covariance matrix of the error vector.
- materials/conditions: LiDAR odometry datasets; no part or CT data.
- reported-results: predicted covariance correlates with the real ICP error and compares favourably with earlier covariance estimators on the datasets used (attributed; numbers not extracted).
- stated-limitations: trained per sensor/domain; geometry-dependent.
- training-data: LiDAR datasets with ground-truth poses; ICP runs on scan pairs provide labels (error to ground truth).
- implementations-mentioned: none checked.
- follow-up: arXiv:2412.20612 (explaining registration uncertainty estimates)

### go-icp-global-optimal-registration_yang_2016
- cite: Yang, J.; Li, H.; Campbell, D.; Jia, Y. (2016). Go-ICP: A Globally Optimal Solution to 3D ICP Point-Set Registration. IEEE Trans. Pattern Analysis and Machine Intelligence 38(11):2241-2254. doi:10.1109/TPAMI.2015.2513405 (arXiv:1605.03344)
- lang: en
- type: journal
- tier: T1
- copyright: FR (arXiv version)
- read-copy: https://arxiv.org/pdf/1605.03344v1 (preprint; local library/go-icp-global-optimal-registration_yang_2016.pdf/.txt)
- found: 2026-11-12 WebSearch/knowledge lead "ICP global registration"
- areas: T04
- stages: L
- data-levels: D4 (point sets, surface vs point cloud); also usable on D2-derived surfaces
- summary: Global optimum of the ICP L2 objective over rigid motions SE(3) by branch-and-bound over rotation and translation cubes, with bounds derived from the ICP error; local ICP is run inside the search to tighten bounds. Distance transforms accelerate nearest-neighbour evaluation. Handles partial overlap/outliers by trimming (a user-set inlier ratio).
- concepts: globally optimal ICP; branch-and-bound over SE(3); Lipschitz bounds; distance transform; trimmed ICP
- inputs/outputs: two 3D point sets (model, data), optional trimming ratio -> globally optimal rigid transform under the L2 point-to-point metric.
- materials/conditions: scanned objects and laser-scan range data (standard graphics datasets); no CT.
- reported-results: running times from seconds to minutes depending on distance-transform resolution and data size (a cap localised in 42 s with a distance transform, as stated); sensitivity to registration error threshold analysed.
- stated-limitations: slower than local ICP; guarantees apply to the L2 point-to-point objective; trimming needs an inlier-ratio setting.
- implementations-mentioned: authors' C++ implementation (link in paper); licence not checked.
- follow-up: Rusinkiewicz & Levoy 2001 (ICP variants); Zhou, Park, Koltun 2016 (fast global registration)

### teaser-certifiable-point-cloud-registration_yang_2020
- cite: Yang, H.; Shi, J.; Carlone, L. (2021). TEASER: Fast and Certifiable Point Cloud Registration. IEEE Transactions on Robotics 37(2):314-333. doi:10.1109/TRO.2020.3033695 (arXiv:2001.07715)
- lang: en
- type: journal
- tier: T1
- copyright: FR (arXiv version)
- read-copy: https://arxiv.org/pdf/2001.07715 (preprint; local library/teaser-certifiable-point-cloud-registration_yang_2020.pdf/.txt)
- found: 2026-11-12 WebSearch/knowledge lead "robust global registration"
- areas: T04
- stages: L
- data-levels: D4 (point clouds with putative correspondences from feature descriptors; correspondence-free variant also given)
- summary: Registration with feature correspondences of which most may be wrong. Decouples scale, rotation and translation by translation- and rotation-invariant measurements, solves scale/translation with truncated-least-squares (adaptive voting), prunes outliers by a maximum-clique search on a pairwise-consistency graph, and estimates rotation by a TLS relaxation (semidefinite) or a graduated non-convexity solver (TEASER++). Provides conditions to certify optimality / bound the error.
- concepts: certifiable algorithm; truncated least squares; maximum clique; graduated non-convexity; semidefinite relaxation; FPFH correspondences; outlier rates above 99 %
- inputs/outputs: putative 3D-3D correspondences (or all-to-all) -> scale, rotation, translation with optimality certificate.
- materials/conditions: 3DMatch scan matching, synthetic bunny, object-pose benchmarks; not CT.
- reported-results: robust to more than 99 % outlier correspondences in synthetic tests and fast (milliseconds) on 3DMatch; more accurate than ICP-based and several robust baselines in the authors' tests (attributed).
- stated-limitations: requires noise-bounded inliers (a bound parameter); certification may fail for large noise.
- implementations-mentioned: TEASER++ C++ library with Python bindings (MIT-SPARK/TEASER-plusplus); licence not checked.
- follow-up: Zhou, Park, Koltun 2016; Bustos & Chin 2018 (guaranteed outlier removal)

### generalized-icp_segal_2009
- cite: Segal, A.V.; Haehnel, D.; Thrun, S. (2009). Generalized-ICP. Robotics: Science and Systems V (proceedings). Paper 21.
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://www.roboticsproceedings.org/rss05/p21.pdf (publisher/proceedings version; local library/generalized-icp_segal_2009.pdf/.txt)
- found: 2026-11-12 knowledge lead (ICP variants), verified by download
- areas: T04
- stages: L
- data-levels: D4 (two point clouds or surface samples; local covariance of each point from neighbours)
- summary: Puts point-to-point and point-to-plane ICP into one probabilistic framework. Each point is given a covariance modelling locally planar structure (from neighbours) in both scans, so the cost becomes a "plane-to-plane" Mahalanobis distance between corresponding points. Reported as more tolerant of wrong correspondences and of the maximum-match-distance setting. Allows extra probabilistic terms (outliers, noise models).
- concepts: plane-to-plane ICP; per-point covariance from k neighbours; Mahalanobis residual; maximum match distance; maximum-likelihood rigid transform
- inputs/outputs: two point clouds -> rigid transform (iterative, nonlinear optimisation of the covariance-weighted cost).
- materials/conditions: simulated and real laser range scans (robotics).
- reported-results: outperformed standard and point-to-plane ICP on the simulated and real data used (attributed; figures not extracted).
- stated-limitations: per-point surface covariance is a heuristic planar model; full overlap assumed in the base formulation, handled by a distance cut-off.
- implementations-mentioned: none in paper (later open implementations exist; not checked).
- follow-up: Rusinkiewicz & Levoy 2001; Chen & Medioni 1991; Besl & McKay 1992 (PW)

### fast-global-registration_zhou_2016
- cite: Zhou, Q.-Y.; Park, J.; Koltun, V. (2016). Fast Global Registration. Computer Vision - ECCV 2016, LNCS 9906:766-782. doi:10.1007/978-3-319-46475-6_47
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://vladlen.info/papers/fast-global-registration.pdf (author copy; local library/fast-global-registration_zhou_2016.pdf/.txt)
- found: 2026-11-12 knowledge lead (global registration), verified by download
- areas: T04
- stages: L
- data-levels: D4 (partially overlapping surfaces/point clouds with feature correspondences)
- summary: Global registration without initialisation and without re-estimating correspondences each iteration. A robust objective (scaled-Geman-McClure penalty with a line-process variable, graduated by decreasing the scale) is optimised over a fixed set of feature-based (FPFH) putative correspondences; each iteration is a small linear solve. Intended for partial overlap.
- concepts: robust estimator (Geman-McClure); line process; graduated optimisation; FPFH correspondences; no correspondence update
- inputs/outputs: point clouds with FPFH features -> rigid transform.
- materials/conditions: synthetic range data with noise, and real multiway registration data (scanned scenes).
- reported-results: average running time 0.2 s per pair versus tens of seconds for RANSAC-based and branch-and-bound baselines (as stated); lower RMSE than the compared global methods on synthetic data (attributed).
- stated-limitations: relies on quality of feature correspondences; compared methods run with defaults.
- implementations-mentioned: implementation available in the authors' Open3D project (licence not checked).
- follow-up: Bouaziz 2013 Sparse ICP; Go-ICP (go-icp-global-optimal-registration_yang_2016); TEASER

### gas-turbine-blade-3d2d-registration-ct_valtchanov_2025
- cite: Valtchanov, H.; Piche, N.; Brailovski, V.; Byers, J.; Desrosiers, C.; Guibault, F. (2025). Accurate Reconstruction of Gas Turbine Blade Geometry Using 3D/2D Rigid Registration and CT View Optimization. 14th Conference on Industrial Computed Tomography (iCT 2025), Antwerp. arXiv:2609.01368
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: https://arxiv.org/pdf/2609.01368 (conference paper as posted; local library/gas-turbine-blade-3d2d-registration-ct_valtchanov_2025.pdf/.txt)
- found: 2026-11-12 WebSearch "industrial CT dimensional measurement alignment CAD best-fit ..."
- areas: T04
- stages: L (also N)
- data-levels: D0/D1 (registers CAD mesh components directly to projections / radiograms; no reconstruction needed)
- summary: 3D-2D rigid registration of a multi-part CAD model (outer shell first, then internal components) to X-ray projections by maximising normalised mutual information between simulated and acquired radiograms. Simulation uses depth maps (path length through solid minus voids) and an exponential attenuation law. Powell conjugate-direction optimisation with modifications (PCA/Hessian-based direction grouping). A greedy search selects the view angles that minimise dimensional deviation.
- concepts: 3D/2D registration; pose estimation; mutual information; greedy multipart registration; depth-map radiogram simulation; view-angle optimisation; Powell method; sub-pixel accuracy
- inputs/outputs: CAD triangle mesh split into components + several calibrated radiograms -> rigid pose per component (then dimensions measured on the registered CAD).
- materials/conditions: aero-engine turbine blades with cooling channels; two radiographic systems (a linear diode array and a flat-panel system, as named); projections as the data; comparison against CT-derived reference measurements.
- reported-results: noise-free simulation error 0.05-0.1 pixel; against CT-derived measurements RMS 0.36-0.42 pixel (pixel = magnified detector pitch); noisy simulation about one order of magnitude worse; oblique view separations (near 90 degrees) most accurate, little mean-accuracy gain after the second or third view, redundant views can bias; registration succeeded in some cases where CT reconstruction failed.
- stated-limitations: rigid model cannot capture elastic deformation; objective is multimodal, convergence to the global optimum not guaranteed; noise and defects degrade precision; coarse meshes.
- implementations-mentioned: ray casting in Open3D or rasterisation in PyTorch3D (as stated).
- follow-up: Tomazevic et al. 2003 (3D/2D registration view geometry); Uneri et al. (view separation); Bussy et al. (CAD-to-projection for sparse-view CT); Tan et al. (contour matching)

### local-fibre-orientation-roi-ct_baranowski_2020
- cite: Baranowski, T.; Dobrovolskij, D.; Dremel, K.; Hoelzing, A.; Lohfink, G.; Schladitz, K.; Zabler, S. (2020). Local Fiber Orientation from X-ray Region-of-Interest Computed Tomography of large Fiber Reinforced Composite Components. arXiv:2005.06431 (published in Composites Science and Technology, 2019, check)
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2005.06431v1 (preprint; local library/local-fibre-orientation-roi-ct_baranowski_2020.pdf/.txt)
- found: 2026-11-12 WebSearch "fusion of region-of-interest high resolution CT scan with low resolution full scan ..."
- areas: T04 (context for resolution mixing); T06 (fibre)
- stages: M (context), D
- data-levels: D2 (volumes of several regions of interest at different voxel sizes)
- summary: Several regions of a large injection-moulded glass-fibre part are scanned by region-of-interest CT at different voxel sizes and, in one case, with higher-resolution local tomography; fibre orientation tensors are derived per region by a structure-tensor method that tolerates coarse resolution (about 3 voxels per fibre diameter). Regions are analysed separately and compared; no registration or fusion of the multi-resolution volumes is performed in the paper.
- concepts: region-of-interest CT; local tomography; structure tensor orientation analysis; resolution trade-off for large components
- inputs/outputs: ROI volumes (different voxel sizes) -> local fibre orientation distribution per region.
- materials/conditions: glass-fibre reinforced polyamide/ABS-type parts as stated; voxel sizes down to about 10 micrometre per voxel in ROI and coarser for large regions.
- reported-results: orientation estimates consistent between resolutions down to coarse sampling (details not extracted).
- stated-limitations: ROI truncation artefacts handled by padding; not a fusion study.
- follow-up: none in T04 (cross-reference T06 fibre entries)

### gp-multisensor-fusion-complex-surfaces_ding_2020
- cite: Ding, J.; Liu, Q.; Bai, M.; Sun, P. (2020). A Multisensor Data Fusion Method Based on Gaussian Process Model for Precision Measurement of Complex Surfaces. Sensors 20(1):278. doi:10.3390/s20010278
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC6982780/ (publisher version via PMC; local library/gp-multisensor-fusion-complex-surfaces_ding_2020.html/.txt)
- found: 2026-11-12 WebSearch "multi-sensor data fusion computed tomography coordinate measuring machine Gaussian process Bayesian dimensional metrology"
- areas: T04
- stages: L, M
- data-levels: D4 (point clouds from different sensors; here structured-light scanner plus CMM-type data; no CT in the paper)
- summary: Two-stage method. Registration: robust surface registration using an adaptive distance function (ADF) as error metric with M-estimation to limit noise points. Fusion: an adjustment model treats the residuals between a dense low-accuracy dataset and a sparse high-accuracy dataset as a Gaussian-process field, then corrects the dense dataset's local bias; the aim is to improve local trueness, not density.
- concepts: multisensor fusion; adaptive distance function registration; M-estimator; Gaussian process on residuals (bias model); high-density low-accuracy plus low-density high-accuracy datasets
- inputs/outputs: two point-cloud datasets in different frames (dense/low-accuracy, sparse/high-accuracy) -> common frame, fused surface dataset with GP-corrected bias.
- materials/conditions: simulated freeform surfaces and measured complex parts (as stated: structured-light scanning plus CMM-like data).
- reported-results: better fusion accuracy and shorter computing time than the compared earlier GP-fusion method, in simulation and experiments (attributed).
- stated-limitations: only two datasets can be fused; sensor uncertainty priors not used; speed-up (parallel hardware) left open.
- follow-up: Colosimo, Pacella, Senin 2015 (multisensor fusion via GP models, Precision Engineering); Xia et al. 2008; Wang et al. (Sensors 2018, doi:10.3390/s18114069 GP Bayesian inference for surface measurement, PMC6263421)

### multi-pose-fusion-sparse-view-consensus-equilibrium_yang_2022
- cite: Yang, D.; Kemp, C.A.J.; Buzzard, G.T.; Bouman, C.A. (2022). Multi-Pose Fusion for Sparse-View CT Reconstruction Using Consensus Equilibrium. arXiv:2209.07561
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2209.07561v1 (preprint; local library/multi-pose-fusion-sparse-view-consensus-equilibrium_yang_2022.pdf/.txt)
- found: 2026-11-12 WebSearch "arXiv joint reconstruction multiple tomography scans different sample orientations ..."
- areas: T04
- stages: M, D, L
- data-levels: D0-D1 (needs projections of each pose and the rigid pose transform between poses)
- summary: Joint model-based reconstruction from scans of one object taken at several poses (each pose with its own rotation axis). Each pose is an agent in multi-agent consensus equilibrium (an extension of plug-and-play); each agent applies a data-fidelity proximal map written in the common frame through the pose transform (a "conjugate proximal map", exact for rigid transforms), and a denoiser agent supplies the prior. Avoids writing a joint system matrix; standard single-pose reconstruction code plus an off-the-shelf registration tool suffice.
- concepts: multi-pose CT; MACE; plug-and-play prior; conjugate proximal map; rigid pose transformation with B-spline resampling; sparse-view reconstruction
- inputs/outputs: projection sets per pose + rigid transformations (obtained e.g. by registering first reconstructions) -> one joint reconstruction.
- materials/conditions: simulated 3D data, two poses (second pose rotated 30 degrees); sparse-view setting.
- reported-results: normalised RMSE 0.1288 for the fusion against 0.1454 / 0.1690 for single-pose MBIR and 0.1687 / 0.1853 for single-pose plug-and-play (simulated, as stated).
- stated-limitations: only simulation; interpolation makes the inverse transform inexact, which affects the second pose; MBIR beating plug-and-play single-pose results left unexplained.
- implementations-mentioned: mbircone / svmbir libraries (GitHub cabouman) named in the follow-up paper.
- follow-up: pixel-weighted-multi-pose-fusion-metal-artifact_yang_2024; Kostenko, Andriiashen, Batenburg (registration-based multi-orientation tomography); Herl et al. 2020 (joint multi-pose reconstruction)

### pixel-weighted-multi-pose-fusion-metal-artifact_yang_2024
- cite: Yang, D.; Kemp, C.A.J.; Majee, S.; Buzzard, G.T.; Bouman, C.A. (2024). Pixel-weighted Multi-pose Fusion for Metal Artifact Reduction in X-ray Computed Tomography. arXiv:2406.17897
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2406.17897 (preprint; local library/pixel-weighted-multi-pose-fusion-metal-artifact_yang_2024.pdf/.txt)
- found: 2026-11-12 WebSearch "arXiv joint reconstruction multiple tomography scans different sample orientations ..."
- areas: T04
- stages: M, D, L
- data-levels: D0-D1 (projections of each pose; pose transforms known)
- summary: Extends the multi-pose consensus-equilibrium reconstruction with pixel-wise (voxel-wise) weights on the agents' outputs, so regions corrupted by metal in one pose take their value mainly from the other pose. Compared with plain averaging and pixel-weighted averaging of separate single-pose reconstructions (image-domain fusion), and with joint reconstruction after changing the system geometry (Kostenko et al.; Herl et al., cited).
- concepts: multi-pose fusion; MACE; pixel-weighted consensus; metal artefacts depend on pose; BM4D denoiser as prior; image-domain fusion (mean, min/max, weighted sum) versus projection-domain joint reconstruction
- inputs/outputs: projection data from two poses + pose transform -> single reconstruction with reduced metal artefacts.
- materials/conditions: real cone-beam data of a plastic component with four removable metal disks, two poses (vertical and horizontal; 900 and 1150 views, 960 x 768 detector, 0.254 mm pixel pitch, magnification 3.87 / 3.47).
- reported-results: qualitative figures; the proposed method gave the strongest artefact reduction of the compared variants (no quantitative table extracted).
- stated-limitations: single real part; weights depend on a metal mask/derived indicator; pose registration assumed.
- implementations-mentioned: mbircone, svmbir (GitHub cabouman; licence not checked).
- follow-up: multi-pose-fusion-sparse-view-consensus-equilibrium_yang_2022

### cad-to-ct-registration-cylinders-ellipse-axis_ogonowski_2026
- cite: Ogonowski, A.; Mrozowski, M.; Wiecek, D.; Cwiek, A.; Klimaszewski, K.; et al. (2026). CAD-to-CT Registration of Cylindrical Objects via Ellipse-Based Axis Estimation. arXiv:2606.02935
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2606.02935 (preprint v1; local library/cad-to-ct-registration-cylinders-ellipse-axis_ogonowski_2026.pdf/.txt)
- found: 2026-11-12 WebSearch "CAD model to CT volume registration mutual information OR ICP ..."
- areas: T04
- stages: L
- data-levels: D2 (registers directly on grey values; no surface determination, no calibrated attenuation)
- summary: Two-stage geometric CAD-to-volume registration for rotationally symmetric parts. Stage one finds the rotation axis from elliptical cross-sections detected per axial slice (ellipse fit to edge contours, RANSAC outlier removal, PCA on ellipse centres). Stage two voxelises the CAD model, aligns it to the axis and maximises overlap (sum of CT intensities inside the voxelised CAD) over translation. Motivated by the argument that intensity-based metrics fail on uncalibrated grey values and that ICP needs thresholded surfaces, which reintroduces threshold-dependent edge shifts.
- concepts: axis estimation; ellipse fitting; RANSAC; PCA; voxelised CAD overlap; ground-truth masks from registered CAD; threshold-induced boundary shift of several voxels (cited)
- inputs/outputs: CT volume (isotropic voxel size) + CAD (STEP/mesh, voxelised) -> pose (tilt, orientation, translation) and voxel masks.
- materials/conditions: ionisation chambers (small turned parts, mixed materials), simulated scans (with NIST attenuation tables) and real scans at about 0.1 mm voxel; CMM-validated interior volume.
- reported-results: tilt and orientation errors below 0.1 degree and sub-voxel translation on simulated data; relative interior-volume error of +0.04 % (std 0.17 %) on the training chambers against CMM (as stated; a lower mean-accuracy CMM value 0.027 % cited for the reference).
- stated-limitations: restricted to cylindrical/rotationally symmetric objects; translation search only after orientation fixed.
- follow-up: Springer Visual Computer 2007 doi:10.1007/s00371-007-0171-2 (CAD mesh to CT volume of machine-part assembly, ICP-based, metadata lead)

### dl-3d-volume-correlation-am-xct_chand_2025
- cite: Chand, K.; Fritsch, T.; Hejazi, B.; Poka, K.; Bruno, G. (2025). Deep Learning based 3D Volume Correlation for Additive Manufacturing Using High-Resolution Industrial X-ray Computed Tomography. arXiv:2507.07757
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2507.07757v1 (preprint; local library/dl-3d-volume-correlation-am-xct_chand_2025.pdf/.txt)
- found: 2026-11-12 WebSearch "CAD model to CT volume registration mutual information OR ICP ..."
- areas: T04
- stages: L
- data-levels: D2 (binarised/voxelised CAD vs binarised CT volume; non-rigid)
- summary: Non-rigid (voxel-wise displacement) registration between a voxelised CAD model and the XCT volume of an additively manufactured lattice-like structure, to quantify shrinkage and warping. Unsupervised VoxelMorph-type network on binarised volumes, trained patch-wise with a dynamic patch strategy and HDF5 storage for micrometre-scale volumes; evaluated by Dice score and a proposed binary difference map. Contrasted with classical digital volume correlation (SPAM), which loses accuracy on CAD/XCT pairs because of low intensity correlation.
- concepts: digital volume correlation; deformable registration; VoxelMorph; Dice score; binary difference map; compensation meshes; CAD-to-XCT
- inputs/outputs: CAD voxel volume + CT volume (manually pre-registered rigidly) -> displacement field and registered volume.
- materials/conditions: laser powder-bed-fusion metal structures with level-set-varied porosity; high-resolution XCT (about 10 micrometre voxels or finer).
- reported-results: Dice score +9.2 % and voxel match rate +9.9 % over classical DVC; interaction time from days to minutes (as stated).
- stated-limitations: needs rigid pre-registration (done manually in the paper); registration fails where CT contrast is poor (per abstract-level statements).
- training-data: unsupervised (no ground-truth deformation); trained on pairs from the same structure family.
- implementations-mentioned: VoxelMorph and Neurite libraries (TensorFlow); SPAM for the baseline.
- follow-up: Balakrishnan et al. 2019 VoxelMorph (medical-origin but method transfers: image-to-image deformable registration)

### registration-based-multi-orientation-tomography_kostenko_2018
- cite: Kostenko, A.; Andriiashen, V.; Batenburg, K.J. (2018). Registration-based multi-orientation tomography. Optics Express 26(22):28982-28995. doi:10.1364/OE.26.028982
- lang: en
- type: journal
- tier: T1
- copyright: OL:OSA-Open-Access-Publishing-Agreement (free to read; licence terms not CC)
- read-copy: https://ir.cwi.nl/pub/28102/28102.pdf (publisher version in institutional repository; local library/registration-based-multi-orientation-tomography_kostenko_2018.pdf/.txt)
- found: 2026-11-12 WebSearch "arXiv joint reconstruction multiple tomography scans different sample orientations ..."
- areas: T04
- stages: L, M, D
- data-levels: D0-D1 for the joint reconstruction; D2 preliminary reconstructions for the registration; the fusion alternative (weighted sum of per-scan FDK volumes) works from D2 plus back-projected weights
- summary: Several scans of a strongly attenuating object, reoriented by hand between scans (no gimbal or multi-axis stage), are combined. Volume registration of preliminary FDK volumes: Otsu threshold, second-order central moments and eigenvectors of their covariance give an initial rotation; four pi/2 rotation candidates per axis resolve flips; fine registration by mutual-information gradient/Powell optimisation (ITK). The joint reconstruction then uses all projections with the per-scan transform inside the X-ray transform (ASTRA). Compared: weighted fusion of separate FDK volumes (weights back-projected), SIRT, penalised weighted least squares (weights exp(-p)), and a Student's-t robust variant.
- concepts: multi-orientation / multi-axis tomography; moments-based initial alignment; mutual-information registration; PWLS; Student's-t data term; redundant observations of over-attenuated zones; ASTRA toolbox
- inputs/outputs: projection sets per orientation (plus preliminary reconstructions) -> rigid transforms and a joint reconstruction.
- materials/conditions: simulated polychromatic phantoms with dense rods; real scans of a PCB, a light bulb and a 9 V alkaline battery in two orientations close to orthogonal; lab cone-beam setup.
- reported-results: segmentation error of the weighted-FDK fusion fell from 16 % to 5 % with more projections/orientations; PWLS reached 1 % error with complete three-axis simulated data and, at constant total projections, error decreased as more axes were used; for real data PWLS error cited as 2 % (simulated dual-axis) versus 9 % misclassified pixels for the FDK-based approach (as stated).
- stated-limitations: object assumed rigid and unchanged between mounts; registration tested on nearly orthogonal or arbitrary orientations of moderately symmetric objects, moment alignment ambiguous for symmetric shapes; FDK fusion needs full projection sets.
- implementations-mentioned: Python/numpy, ITK, ASTRA toolbox.
- follow-up: Herl et al. (multi-position joint reconstruction, iCT/NDT.net lead); multi-pose-fusion papers (yang)

### itk-image-registration-framework_avants_2014
- cite: Avants, B.B.; Tustison, N.J.; Stauffer, M.; Song, G.; Wu, B.; Gee, J.C. (2014). The Insight ToolKit image registration framework. Frontiers in Neuroinformatics 8:44. doi:10.3389/fninf.2014.00044
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (as stated "CC BY")
- read-copy: https://www.frontiersin.org/journals/neuroinformatics/articles/10.3389/fninf.2014.00044/pdf (publisher version; local library/itk-image-registration-framework_avants_2014.pdf/.txt)
- found: 2026-11-12 WebSearch "The Insight ToolKit image registration framework ..."
- areas: T04
- stages: L
- data-levels: D2-D3 (volume-to-volume, intensity based), also D4 when surfaces are rasterised
- summary: Describes the generic structure of the open ITK version 4 registration framework: composition of a similarity metric (sum of squared differences, correlation, Mattes mutual information, Demons-type), a transform (rigid, affine, B-spline, dense displacement fields, composite chains), an optimiser (gradient descent, quasi-Newton, multi-start global, multi-objective), automatic parameter scaling between rotations and translations, multi-resolution (pyramid) strategy and multi-threading. Includes a reference evaluation on brain labelling.
- concepts: registration method = metric + transform + optimiser; Mattes mutual information; multi-resolution pyramid; composite transform; parameter scaling heuristics; SyN-type diffeomorphic registration
- inputs/outputs: fixed and moving images (any dimension; multivariate) -> transform (rigid/affine/deformable) and resampled image.
- materials/conditions: brain MRI evaluation; included for transfer: the same ITK components are named in industrial-CT papers (dual-energy volume registration in the Heinzl thesis; multi-orientation registration in Kostenko 2018). Medical origin, method is generic image-to-image registration.
- reported-results: framework description; evaluation on a brain-labelling task (not CT).
- stated-limitations: tuning of step lengths still needed in some cases; evaluated on brain images only.
- implementations-mentioned: ITK4 (RegistrationMethodsv4 classes); ANTs built on it (licence of ITK not checked here).
- follow-up: Klein et al. 2010 elastix (IEEE TMI, doi:10.1109/TMI.2009.2035616); Mattes et al. 2003 (mutual information, IEEE TMI)

### bayesian-icp-motion-uncertainty_maken_2020
- cite: Maken, F.A.; Ramos, F.; Ott, L. (2020). Estimating Motion Uncertainty with Bayesian ICP. arXiv:2004.07973 (ICRA 2020)
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2004.07973v1 (preprint; local library/bayesian-icp-motion-uncertainty_maken_2020.pdf/.txt)
- found: 2026-11-12 WebSearch "Bayesian data fusion CMM and optical scanner ..." (side result)
- areas: T04
- stages: L, Q
- data-levels: D4 (point clouds)
- summary: Treats ICP as a probabilistic model and samples the posterior over the rigid pose with MCMC (stochastic gradient Langevin dynamics with an RMSProp-style preconditioner), so data-association errors, symmetries and noise appear in the pose distribution rather than a local Gaussian approximation. Aims at the overconfident covariances of analytic ICP covariance formulas. Evaluated by KL divergence against a baseline pose distribution built from many ICP runs from perturbed starts.
- concepts: Bayesian ICP; SGLD; MCMC posterior over SE(3); data association uncertainty; KL divergence to a sampled baseline; symmetric objects (bowls, bottles) and featureless corridors
- inputs/outputs: two point clouds -> samples (posterior) of the rigid transformation.
- materials/conditions: household-object and LiDAR point clouds; no CT.
- reported-results: posterior closer (smaller KL divergence) to the sampled baseline than the compared analytic estimators; 2000-3000 samples near-optimal, 6000 used (as stated).
- stated-limitations: sampling cost higher than closed-form estimates; baseline itself derived from ICP runs with perturbed initialisation.
- follow-up: icp-covariance-estimation-3d_brossard_2019; deep-bayesian-icp-covariance_demaio_2022

### variance-comparison-volumetric-industrial-ct_malik_2008
- cite: Malik, M.M.; Heinzl, C.; Groeller, M.E. (2008). Variance Comparison for Volumetric Industrial CT Data. Technical Report TR-186-2-08-06, Institute of Computer Graphics and Algorithms, TU Wien.
- lang: en
- type: report
- tier: T3
- copyright: FR
- read-copy: https://www.cg.tuwien.ac.at/research/publications/2008/TR-186-2-08-06/TR-186-2-08-06-paper.pdf (technical report as posted; local library/variance-comparison-volumetric-industrial-ct_malik_2008.pdf/.txt)
- found: 2026-11-12 WebSearch "CAD model to CT volume registration mutual information OR ICP ..."
- areas: T04 (also T05)
- stages: L, N
- data-levels: D2 (volume) + CAD surface model; compares directly in the volume without meshing the CT data
- summary: Nominal-actual comparison of a CAD surface model against the raw CT volume. Rigid registration by point-set ICP (user-selected control points initialise it), then distance and normal analysis along the model normals inside the volume plus glyph-based visual analysis. Notes that the registration error is part of what the comparison shows and measures it on test parts.
- concepts: ICP registration of surface model to CT volume; point-set to point-set versus best-fit alignment; direct volume comparison; distance and normal analysis; registration error versus fabrication deviation
- inputs/outputs: surface model + CT volume -> transformation matrix and per-point deviation metrics.
- materials/conditions: industrial mechanical test parts (e.g. 60 x 100 x 30 mm part) and a synthetic cube dataset 256^3 with known deformations.
- reported-results: over 20 repeat registrations on one test part, mean ICP registration error stated as considerably lower than the mean (0.27 mm) and maximum (1.93 mm) deviation of the part; one run with bad control points showed a large error (as stated).
- stated-limitations: registration needs user interaction (control points); automatic registration out of scope.
- implementations-mentioned: a commercial inspection package is named only as a comparison tool (fact only); not described.
- follow-up: Heinzl et al. feature-preserving mesh generation (T02 analysis-visualization-industrial-ct_heinzl_2008)

### constrained-l2-planar-datum-establishment_shakarji_2015
- cite: Shakarji, C.M.; Srinivasan, V. (2015). A Constrained L2 Based Algorithm for Standardized Planar Datum Establishment. Proc. ASME IMECE 2015, paper IMECE2015-50654.
- lang: en
- type: conference
- tier: T1 (NMI authors)
- copyright: PD (marked "work of the U.S. Government, not subject to copyright protection in the United States")
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=921833 (NIST-hosted author version; local library/constrained-l2-planar-datum-establishment_shakarji_2015.pdf/.txt)
- found: 2026-11-12 WebSearch "Shakarji Srinivasan planar datum establishment constrained least squares L1 NIST publication pdf"
- areas: T04 (also P0-02 theme, T05)
- stages: L, N
- data-levels: D4 (points sampled on a datum feature; any source of surface points, including CT-derived surfaces)
- summary: Defines a planar datum from a set of surface points or a surface patch as the plane that minimises the integral of squared distances subject to lying entirely on one side of the material (a "constrained L2" fit). It combines contact like physical surface-plate mating (as in the constrained L1 definition) with the rock-balancing behaviour of least squares when the datum feature has a central high point or edge. The objective decomposes into a combination of the constrained-L1 and ordinary least-squares objectives; evaluated by Simpson-rule integration with SVD and standard optimisers. 2D code included in the paper's appendix.
- concepts: datum plane; constrained L2 / L1 fit; one-sided (material-side) constraint; rocker (unstable) datum features; self-balancing; area-weighted sampling; Simpson's rule
- inputs/outputs: points (or surface patch) on the datum feature + material direction -> datum plane.
- materials/conditions: mathematical development with illustrative 2D/3D examples; no CT.
- reported-results: shows the definition gives contact like L1 and stable balanced solutions in rock cases; no measurement-uncertainty numbers.
- stated-limitations: planar case; sampling density affects the weights; code for 2D only in the appendix.
- implementations-mentioned: MATLAB code (2D) in appendix.
- follow-up: Shakarji & Srinivasan 2013 (L1, doi:10.1115/detc2013-12372) and 2014 (improved L1, doi:10.1115/detc2014-35461); P0-02 median-lines-planes-coordinate-metrology_shakarji_2025; ASME Y14.5.1 (constrained L2 default, designation only)

### constrained-total-least-squares-planar-datum_shakarji_2016
- cite: Shakarji, C.M.; Srinivasan, V. (2016). Theory and algorithm for planar datum establishment using constrained total least-squares. Procedia CIRP 43 (14th CIRP Conference on Computer Aided Tolerancing). doi:10.1016/j.procir.2016.02.104
- lang: en
- type: conference
- tier: T1 (NMI authors)
- copyright: PD (NIST-hosted author version; US Government authors) / publisher open-access terms not verified
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=921834 (NIST-hosted copy; local library/constrained-total-least-squares-planar-datum_shakarji_2016.pdf/.txt)
- found: 2026-11-12 same query
- areas: T04 (also T05)
- stages: L, N
- data-levels: D4
- summary: Efficient algorithm for planar datum establishment by a constrained minimisation of the L2 norm over a convex surface formed from sampled points. Using Gauss maps, shows the problem reduces to a minimisation search whose global minimum is localised near the minimising facet of the convex hull. Argues full mechanical contact in stable cases and automatic balancing in rock cases.
- concepts: constrained total least squares; convex hull; Gauss map; facet search; planar datum; rock condition
- inputs/outputs: sampled datum-feature points -> datum plane (via convex hull and facet search).
- materials/conditions: mathematical; examples only.
- reported-results: proof of localisation of the global minimum; qualitative advantages for standardisation.
- stated-limitations: planar datums; combined datum systems treated in the 2017 paper.
- follow-up: constrained-l2-planar-datum-establishment_shakarji_2015; constrained-least-squares-planes-parallel-planes-datums_shakarji_2017

### constrained-least-squares-planes-parallel-planes-datums_shakarji_2017
- cite: Shakarji, C.M.; Srinivasan, V. (2017). Convexity and Optimality Conditions for Constrained Least-Squares Fitting of Planes and Parallel Planes to Establish Datums. Proc. ASME IMECE 2017, paper IMECE2017-70899.
- lang: en
- type: conference
- tier: T1 (NMI authors)
- copyright: PD (marked "work of the U.S. Government")
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=924372 (NIST-hosted author version; local library/constrained-least-squares-planes-parallel-planes-datums_shakarji_2017.pdf/.txt)
- found: 2026-11-12 same query
- areas: T04 (also T05)
- stages: L, N
- data-levels: D4
- summary: Theory for constrained least-squares fitting used to set planar datums and systems of planar datums: convexity of the objective and combinatorial characterisation of optimality. Shows that even for points in general position a primary planar datum can touch 1, 2 or 3 input points, a secondary planar datum 1 or 2, and two parallel planes (e.g. a width feature) each can touch different numbers; written at the request of ISO/TC 213 and ASME Y14 committees defining digital fitting criteria.
- concepts: datum system (primary, secondary); constrained least squares; contact-point counts; parallel planes; convexity of objective
- inputs/outputs: point sets -> optimality conditions / fitted datum planes in a datum system.
- materials/conditions: mathematical; examples.
- reported-results: contact-count results as listed; convex-optimisation guarantees under stated conditions.
- stated-limitations: planes and parallel planes only (not cylinders, spheres or free-form datum features).
- follow-up: Shakarji 2020 IMECE (doi:10.1115/IMECE2020-24651, also listed in P0-07)

### icp-variants-efficient_rusinkiewicz_2001
- cite: Rusinkiewicz, S.; Levoy, M. (2001). Efficient Variants of the ICP Algorithm. Proc. Third International Conference on 3-D Digital Imaging and Modeling (3DIM 2001), pp. 145-152.
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://www.cs.princeton.edu/~smr/papers/fasticp/fasticp_paper.pdf (author copy; local library/icp-variants-efficient_rusinkiewicz_2001.pdf/.txt)
- found: 2026-11-12 knowledge lead (follow-up of generalized-icp_segal_2009)
- areas: T04
- stages: L
- data-levels: D4 (meshes / range images / point sets); also applicable to point sets from D2-derived surfaces
- summary: Taxonomy of ICP into six stages (point selection, matching, weighting, rejection of pairs, error metric, minimisation) and a controlled comparison of variants of each stage on convergence speed from a rough initial pose. Introduces normal-space-directed (uniform sampling in the space of normals) point selection to help meshes that are nearly flat with small features. Concludes with a combination (projection-based matching, point-to-plane metric) aligning two meshes in a few tens of milliseconds.
- concepts: select-match-weight-reject-metric-minimise; normal-space sampling; point-to-plane vs point-to-point; closest-point vs projection matching; pair rejection by distance percentile or edge vertices; initial alignment assumed
- inputs/outputs: two meshes/range images + rough initial alignment -> rigid transform.
- materials/conditions: synthetic and scanned test scenes (incised plane, Gaussian-noise variants, etc.); speed of convergence the criterion.
- reported-results: convergence-speed comparisons per stage; optimised combination at tens of ms per pair (as stated).
- stated-limitations: surveys stability/robustness only partly; effects of noise and distortion left to future work; needs a rough initial alignment.
- follow-up: Chen & Medioni 1991 and Besl & McKay 1992 (original ICP, PW); Pulli 1999 (multiview registration); Segal 2009

### registration-error-estimation-framework-correlative_potier_2021
- cite: Potier, G.; Lavancier, F.; Kunne, S.; Paul-Gilloteaux, P. (2021). A Registration Error Estimation Framework for Correlative Imaging. arXiv:2103.06256 (ISBI 2021 context)
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2103.06256v1 (preprint; local library/registration-error-estimation-framework-correlative_potier_2021.pdf/.txt)
- found: 2026-11-12 WebSearch "target registration error rigid point-based registration fiducial localization error anisotropic covariance ..."
- areas: T04
- stages: L, Q
- data-levels: D2-D4 (any point-based registration between fiducial/landmark coordinates in two images or point sets)
- summary: Point-based registration (rigid or affine) cast as multivariate linear regression, which yields an analytic registration-error estimate (covariance of the predicted position of any target point) with anisotropic, possibly heteroscedastic fiducial localisation noise. Shows by simulation that leave-one-out cross-validation underestimates the registration error. Origin is correlative bio-imaging; included because the mathematics (fiducial registration, target registration error, anisotropic noise) is independent of the modality and applies to sphere/fiducial-based registration of scans.
- concepts: target registration error (TRE); fiducial localisation error (FLE); multivariate linear regression; anisotropic noise; 95 % error ellipse for a predicted point; leave-one-out bias
- inputs/outputs: matched fiducial coordinates in source and target + noise covariance -> transformation (rigid/affine) and error covariance at any target location.
- materials/conditions: simulations and correlative light-electron microscopy examples; not CT.
- reported-results: ellipse coverage near 95 % in simulations; leave-one-out error estimate lower than the analytic one (as stated).
- stated-limitations: fiducial noise model must be known or estimated; rigid and affine only.
- implementations-mentioned: ec-clem (GitHub anrcrocoval/ec-clem; licence not checked).
- follow-up: Fitzpatrick, West & Maurer 1998 (TRE prediction, IEEE TMI, PW); Wiles, Likholyot, Frantz, Peters 2008 (anisotropic FLE); Danilchenko & Fitzpatrick 2011 (error prediction); Moghari & Abolmaesumi

### multi-resolution-micro-ct-deep-learning-multiscale_jackson_2022
- cite: Jackson, S.J.; Niu, Y.; Manoorkar, S.; Mostaghimi, P.; Armstrong, R.T. (2022). Deep learning of multi-resolution X-Ray micro-CT images for multi-scale modelling. arXiv:2111.01270 (v3)
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2111.01270v3 (preprint; local library/multi-resolution-micro-ct-deep-learning-multiscale_jackson_2022.pdf/.txt)
- found: 2026-11-12 WebSearch "arXiv fusion of two CT scans different resolution ..."
- areas: T04 (also T03 super-resolution)
- stages: L, M, F
- data-levels: D2 (reconstructed volumes of the same sample at two voxel sizes)
- summary: Scans of the same sample at two resolutions (6 and 2 micrometre) are registered to each other by normalised mutual information and cropped, grey values are matched by a linear scale/offset using reference pore and grain values; the paired low/high-resolution volumes train a 3D EDSR super-resolution network that is then applied to large low-resolution volumes (field-of-view versus resolution trade-off). The registration of the multi-resolution pair is a preparation step, not the main contribution.
- concepts: multi-resolution scan pairs; normalised mutual information registration; grey-value normalisation by linear map; field of view / resolution trade-off; EDSR
- inputs/outputs: LR and HR reconstructed volumes of the same sample -> registered training pairs; super-resolved large volume.
- materials/conditions: sandstone rock cores (geoscience; transfer: multi-resolution scan registration and grey-value matching are material-independent); two voxel sizes 6 and 2 micrometre.
- reported-results: super-resolved images comparable to HR ground truth and closer to experiments than LR (qualitative/quantitative in-paper, domain-specific).
- stated-limitations: needs registered HR/LR pairs; hardware/reconstruction defects of HR images partly propagate.
- training-data: paired registered LR/HR volumes from two rock cores.
- follow-up: Springer 2016 cascade registration of micro-CT volumes taken in multiple resolutions (doi:10.1007/978-3-319-43775-0_24, PW); T03 super-resolution entries

### coherent-point-drift-registration_myronenko_2010
- cite: Myronenko, A.; Song, X. (2010). Point Set Registration: Coherent Point Drift. IEEE Trans. Pattern Analysis and Machine Intelligence 32(12):2262-2275. doi:10.1109/TPAMI.2010.46 (arXiv:0905.2635)
- lang: en
- type: journal
- tier: T1
- copyright: FR (arXiv version)
- read-copy: https://arxiv.org/pdf/0905.2635v1 (preprint; local library/coherent-point-drift-registration_myronenko_2010.pdf/.txt)
- found: 2026-11-12 knowledge lead (probabilistic registration)
- areas: T04
- stages: L
- data-levels: D4 (point sets; no correspondences needed)
- summary: Registration as maximum-likelihood fitting of a Gaussian mixture model: points of one set are GMM centroids, the other set is the data, with a uniform component for outliers, optimised by EM. Rigid case with closed-form M-step in any dimension; non-rigid case imposes motion coherence on the displacement field (variational solution); a fast Gaussian-transform variant reduces cost to linear in the number of points. Tested under noise, outliers and missing points.
- concepts: Gaussian mixture model registration; EM; motion coherence; soft correspondence; outlier weight; rigid, affine and non-rigid; fast Gauss transform
- inputs/outputs: two point sets -> transformation (rigid/affine/non-rigid) and soft correspondences.
- materials/conditions: 2D/3D benchmark shapes, medical and computer-vision data; not CT.
- reported-results: more accurate than the compared methods (ICP-family, TPS-RPM, etc.) under noise, outliers and missing points in the authors' tests (attributed).
- stated-limitations: initial alignment still matters for large rotations; parameters (outlier weight, coherence) must be set.
- implementations-mentioned: MATLAB code by the authors; later open implementations exist (not checked).
- follow-up: Gaussian-mixture registration family (Jian & Vemuri 2011); Biber & Strasser 2003 NDT

### point-cloud-registration-survey_huang_2021
- cite: Huang, X.; Mei, G.; Zhang, J.; Abbas, R. (2021). A comprehensive survey on point cloud registration. arXiv:2103.02690 (v2)
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2103.02690v2 (preprint; local library/point-cloud-registration-survey_huang_2021.pdf/.txt)
- found: 2026-11-12 knowledge lead (registration surveys)
- areas: T04
- stages: L
- data-levels: D4
- summary: Survey of rigid point cloud registration: categories by data (same-source vs cross-source), optimisation-based methods (local ICP-family, global/branch-and-bound/RANSAC-type, probabilistic), end-to-end learning-based methods, and a dedicated section on cross-source registration (point clouds from different sensors and densities). Includes benchmark datasets, an evaluation section with a new cross-source benchmark, applications and open questions.
- concepts: same-source and cross-source registration; optimisation-based vs learned registration; FPFH features; benchmark datasets; scale/density differences between sensors
- inputs/outputs: literature overview -> taxonomy and benchmark tables.
- materials/conditions: indoor/outdoor and object point cloud benchmarks; cross-source sets (e.g. depth camera vs LiDAR/photogrammetry); no CT.
- reported-results: benchmark comparison tables (as stated in paper; not extracted).
- stated-limitations: learned methods depend on training domain; cross-source benchmarks few.
- follow-up: Pomerleau et al. 2015 review (PW); Rusinkiewicz & Levoy 2001

### multi-energy-ct-nonlocal-total-nuclear-generalized-variation_cheng_2019
- cite: Cheng, K.; Jiang, M.; Yu, J.; Sun, Y. (2019). Multi-energy CT reconstruction using nonlocal total nuclear generalized variation. arXiv:1912.01135
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/1912.01135 (preprint; local library/multi-energy-ct-nonlocal-total-nuclear-generalized-variation_cheng_2019.pdf/.txt)
- found: 2026-11-12 WebSearch "wavelet frame reconstruction fusion multi-energy industrial X-ray computed tomography datasets ..."
- areas: T04
- stages: M, D
- data-levels: D0-D1 (projections at several energy spectra; sparse-view)
- summary: Joint reconstruction of images at several energy spectra from noisy sparse-view data. The images share structure, so a regulariser couples them: total nuclear variation extended to nonlocal Jacobians and local second derivatives (low-rank constraints across energy channels), solved as a convex optimisation. Medical-dose motivation; included because the coupling of energy channels in a joint reconstruction is mathematical and independent of the application.
- concepts: multi-energy CT; total nuclear variation; nonlocal Jacobian low rank; joint reconstruction across channels; sparse-view; convex optimisation
- inputs/outputs: sparse-view projections at several energies -> a set of co-registered reconstructions (one per energy).
- materials/conditions: simulated phantoms and real data experiments (medical-style data, dose-reduction framing); no industrial parts.
- reported-results: better noise resistance and detail preservation than the TNV-based method in the authors' experiments (attributed).
- stated-limitations: needs energy-channel images to be spatially registered a priori (shared pose assumed); evaluated on medical-style data.
- follow-up: Rigie & La Riviere 2015 (TNV for spectral CT); Heinzl 2008 dual-energy edge fusion (T02 analysis-visualization-industrial-ct_heinzl_2008)
