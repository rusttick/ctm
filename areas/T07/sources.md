### comparison-isosurface-extraction-methods_patera_2005
- cite: Patera, J.; Skala, V. (2004). A comparison of fundamental methods for iso-surface extraction. Machine Graphics and Vision 13(4):329-344. (arXiv:2301.01715, later upload)
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://arxiv.org/pdf/2301.01715 (preprint upload of the journal paper; library/comparison-isosurface-extraction-methods_patera_2005.pdf/.txt)
- found: 2026-11-13 WebSearch "arXiv marching cubes topological ambiguity sub-voxel accuracy isosurface extraction"
- areas: T07
- stages: K
- data-levels: D2-D3
- summary: Compares marching cubes with three tetrahedra-based extractors (5-tetrahedra, 6-tetrahedra, 24-tetrahedra "CCL" decomposition) on analytic test objects (sphere, torus, cube and others) and one real volume.
  Error measures are enclosed-volume error, area error, symmetric Hausdorff and RMS distance (computed with a mesh-comparison tool), and triangle counts.
- concepts: marching cubes (MC), marching tetrahedra MT5/MT6, body-centred decomposition, Hausdorff distance, RMS surface distance, volume approximation error, triangle count
- inputs/outputs: in: scalar volume plus iso-value; out: triangle mesh; error metrics against analytic geometry
- materials/conditions: synthetic scalar fields; one real volume data set (not an industrial part)
- reported-results: MT5 slightly better than MT6 for volume; MT variants approach the true volume from below, the 24-tetrahedra method from above and oscillates about zero (sphere volume error within about +-0.05 % for r = 10-100 cells); triangle count depends mainly on the cell decomposition (attributed)
- stated-limitations: MC volume error not computed (256 cases); linear interpolation along edges only; no noise or partial-volume model beyond one noised sphere
- implementations-mentioned: Metro (mesh error tool, Cignoni et al. 1998)
- follow-up: Lewiner 2003 (MC33 implementation); Cignoni 1998 Metro (surface error between meshes); Lopez & Brodlie 2003 (MC robustness and accuracy)

### uncertainty-visualization-mc-topology-cases_athawale_2021
- cite: Athawale, T.M.; Sane, S.; Johnson, C.R. (2021). Uncertainty visualization of the marching squares and marching cubes topology cases. IEEE VIS 2021. arXiv:2108.03066
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://arxiv.org/pdf/2108.03066 (preprint; library/uncertainty-visualization-mc-topology-cases_athawale_2021.pdf/.txt)
- found: 2026-11-13 WebSearch "arXiv marching cubes topological ambiguity sub-voxel accuracy isosurface extraction"
- areas: T07 (cross-ref T02 probabilistic marching cubes)
- stages: K, J
- data-levels: D2-D3
- summary: For a scalar field with per-vertex uncertainty, quantifies how many of the 16 (2D) or 256 (3D) marching-cases can occur in each cell and their probabilities.
  Two measures: count of cases above a probability threshold and Shannon entropy of the case distribution; independent (vertex sign probabilities) and spatially correlated (multivariate Gaussian sampling, as in probabilistic marching cubes) cases.
  Extends T02 level-crossing probability to uncertainty of the topology (ambiguous-case) decision itself.
- concepts: marching-cases topology uncertainty, case entropy, level-crossing probability, vertex-based classification, ensemble noise model
- inputs/outputs: in: per-vertex distributions (from ensemble or noise model), iso-value; out: per-cell topology-case count and entropy fields
- materials/conditions: synthetic, simulation and hixel data; no CT part data
- reported-results: qualitative; entropy highlights cells and iso-values with unstable topology that level-crossing probability does not show (attributed)
- stated-limitations: 3D shown mainly by entropy iso-surfaces; exponential case count; Gaussian assumption for correlated case
- implementations-mentioned: none stated
- follow-up: Poethkow & Hege 2011-2013 probabilistic marching cubes (T02 lead); Athawale 2024 (T02 entry)

### dual-contouring-hermite-data_ju_2002
- cite: Ju, T.; Losasso, F.; Schaefer, S.; Warren, J. (2002). Dual contouring of Hermite data. ACM Trans. Graph. 21(3):339-346 (SIGGRAPH 2002). doi:10.1145/566654.566586
- lang: en
- type: journal
- tier: T1
- copyright: FR (ACM copyright line on author copy; no use restriction stamp)
- read-copy: https://www.cs.wustl.edu/~taoju/research/dualContour.pdf (author copy on university page; library/dual-contouring-hermite-data_ju_2002.pdf/.txt)
- found: 2026-11-13 WebSearch "dual contouring of hermite data manifold dual contouring sharp features"
- areas: T07
- stages: K, I
- data-levels: D2-D3 (needs per-edge intersection points and normals, i.e. a sub-voxel edge model from stage I; or D4-to-volume conversion)
- summary: Dual method that places one vertex per grid cell by minimising a quadratic error function over the Hermite data (edge intersection points and normals) of the cell, so sharp edges and corners are reproduced without explicit feature detection.
  Adds an octree simplification driven by the quadratic error function with a numerically stable representation, crack-free adaptive contouring, and a three-check test that guarantees the simplification does not change the topology.
  Describes the multi-material case (quasi-manifold test with look-up tables) in the same framework.
- concepts: Hermite data, quadratic error function (QEF), dual contouring, SurfaceNets (as the prior dual method), octree simplification, crack prevention, topology-safe collapse, quasi-manifold multi-material contours
- inputs/outputs: in: signed grid with exact edge intersections and normals (from an implicit function or scan-converted mesh); out: (adaptive) polygonal contour with sharp features
- materials/conditions: CAD-like and scanned graphics models (a mechanical part, a statue); no CT noise treatment
- reported-results: qualitative and polygon-count comparisons; no dimensional error analysis (attributed)
- stated-limitations: uniform grid contours may be non-manifold at ambiguous sign configurations; non-manifold results arise mainly after unsafe simplification (the safety test restricts collapses)
- implementations-mentioned: authors' game-engine implementation (not released as far as stated)
- follow-up: Schaefer, Ju, Warren 2007 (manifold DC, entry in this folder); Gibson 1998 surface nets; Carrera et al. dual contouring of signed distance data (lead)

### manifold-dual-contouring_schaefer_2007
- cite: Schaefer, S.; Ju, T.; Warren, J. (2007). Manifold dual contouring. IEEE Trans. Vis. Comput. Graph. 13(3):610-619. doi:10.1109/TVCG.2007.1012
- lang: en
- type: journal
- tier: T1
- copyright: FR (author copy, no use-restriction stamp found)
- read-copy: https://www.cs.wustl.edu/~taoju/research/dualsimp_tvcg.pdf (author copy on university page; library/manifold-dual-contouring_schaefer_2007.pdf/.txt)
- found: 2026-11-13 WebSearch "dual contouring of hermite data manifold dual contouring sharp features"
- areas: T07
- stages: K
- data-levels: D2-D3
- summary: Extends dual contouring so the output is a closed 2-manifold even under adaptive simplification, by allowing several representative vertices per grid cell (one per connected surface component in the cell) and an octree vertex-clustering with a topology constraint.
  Keeps sharp-feature reproduction; compares adaptivity with other isosurfacing methods under topologically safe simplification.
- concepts: manifold vertices and edges, vertex clustering, multiple vertices per cell, topology-preserving simplification, Hermite data, QEF
- inputs/outputs: in: signed (Hermite) grid or octree; out: manifold, feature-preserving, adaptively simplified surface mesh
- materials/conditions: graphics test models; no CT data
- reported-results: theoretical proof that only manifold vertices and edges are produced; better adaptivity than other methods at equal topological safety (attributed)
- stated-limitations: non-manifold edges and vertices can still appear in earlier DC variants in adaptive settings (reason for the method)
- implementations-mentioned: authors' implementation (not stated as released)
- follow-up: Rashid, Sultana, Audette 2016 (DC with tetrahedral decomposition of grid cubes, Procedia Eng., ScienceDirect, not read)

### surface-simplification-quadric-error-metrics_garland_1997
- cite: Garland, M.; Heckbert, P.S. (1997). Surface simplification using quadric error metrics. Proc. SIGGRAPH 97, pp. 209-216. doi:10.1145/258734.258849
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://mgarland.org/files/papers/quadrics.pdf (author copy; library/surface-simplification-quadric-error-metrics_garland_1997.pdf/.txt)
- found: 2026-11-13 WebSearch (decimation seed, from smoothing/decimation query results)
- areas: T07
- stages: K
- data-levels: D4 (also D2-derived meshes)
- summary: Mesh decimation by iterative contraction of vertex pairs; each vertex carries a symmetric 4x4 quadric accumulating squared distances to the planes of its adjacent faces, and the optimal contraction position minimises the summed quadric of the two vertices.
  Pair contraction (not just edges) can join unconnected regions (aggregation) and the system handles non-manifold models; error is an approximation per vertex, not a guaranteed Hausdorff bound.
- concepts: quadric error metric, pair contraction, edge collapse, aggregation, non-manifold models, level of detail
- inputs/outputs: in: triangle mesh; out: simplified mesh with an accumulated error estimate per vertex
- materials/conditions: graphics models; simplification of 70,000 faces to 100 faces in 15 s on 1997 hardware
- reported-results: qualitative fidelity and run-time; no dimensional-accuracy statements (attributed)
- stated-limitations: topology is not preserved by default; boundary handling needs extra constraint planes
- implementations-mentioned: authors' implementation (not stated as released)
- follow-up: Cignoni 1998 Metro (error measurement of simplified surfaces); Hoppe 1996 progressive meshes; Lindstrom-Turk 1998 memoryless simplification

### screened-poisson-surface-reconstruction_kazhdan_2013
- cite: Kazhdan, M.; Hoppe, H. (2013). Screened Poisson surface reconstruction. ACM Trans. Graph. 32(3):29. doi:10.1145/2487228.2487237
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://www.cs.jhu.edu/~misha/MyPapers/ToG13.pdf (author copy; library/screened-poisson-surface-reconstruction_kazhdan_2013.pdf/.txt)
- found: 2026-11-13 WebSearch (point-cloud to surface seed)
- areas: T07
- stages: K
- data-levels: D4 (point cloud with normals); also D2-derived points
- summary: Watertight surface from an oriented point set by solving a Poisson equation on an adaptive octree; the 2013 extension adds sparse screening constraints so the surface interpolates the input points, sharpening the result without amplifying noise.
  Solver is multigrid, linear time in the number of points; supports Dirichlet and Neumann boundary conditions.
- concepts: Poisson surface reconstruction, screening term, indicator function, oriented point samples, octree, multigrid, normal field
- inputs/outputs: in: oriented points (positions plus normals; may be noisy with outliers); out: watertight triangle mesh (iso-surface of the reconstructed indicator function)
- materials/conditions: laser-scan benchmark models (scan of a statue, 11.4M points); octree depth 10
- reported-results: 6.8-6.9M triangles at similar run-time (230-272 s) with better fit with screening on the benchmark (attributed)
- stated-limitations: requires oriented normals; sampling noise and outliers affect result; boundary of the integration domain needs a chosen condition
- implementations-mentioned: authors' reference implementation (licence not read here)
- follow-up: Kazhdan, Bolitho, Hoppe 2006 (original Poisson reconstruction); Sellan 2022 stochastic Poisson (T02 entry)

### unsupervised-multiphase-segmentation-workflow_west_2017
- cite: West, B.A.; Hodgdon, T.S.; Parno, M.D.; Song, A.J. (2017). Improved workflow for unsupervised multiphase image segmentation. arXiv:1710.09671 (preprint)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1710.09671 (preprint; library/unsupervised-multiphase-segmentation-workflow_west_2017.pdf/.txt)
- found: 2026-11-13 WebSearch "image segmentation X-ray microtomography review thresholding multiphase porous materials"
- areas: T07
- stages: J, F
- data-levels: D2-D3
- summary: Workflow for three-or-more-phase images where the blurred transition band between phases overlaps the intensity range of a third phase.
  Transition pixels are first identified (three options, including a local-deconvolution test along the gradient direction with steerable filters and a mixture model with non-Gaussian components for transition intensities) and removed; single-class regions are globally thresholded or segmented with a Gaussian mixture; transition pixels are then classified by a distance function; the results are merged.
  Demonstrated on synthetic images with known composition and on micro-CT slices of moist sand.
- concepts: partial volume effect, transition pixels, Gaussian mixture / EM, non-Gaussian mixture, steerable filters, local deconvolution, distance-function classification, misclassification error
- inputs/outputs: in: grey-value image (2D slices demonstrated); out: class label image with transition pixels classified separately
- materials/conditions: gas / solid / fluid granular media at micro-CT resolution; synthetic images with Gaussian blur and noise (geoscience data, method transfers to multi-material parts)
- reported-results: for typical noise, misclassification 0.69-1.48 % and area differences 0.01-0.74 % per class on synthetic images (attributed)
- stated-limitations: demonstrated on 2D images; needs enough single-class pixels for the global step; geoscience material contrasts
- implementations-mentioned: none stated
- follow-up: Schluter et al. 2014 (WRR review, blocked); Iassonov et al. 2009 (blocked); Oh & Lindquist 1999 indicator kriging thresholding

### noise-model-aware-random-walker-segmentation_drees_2022
- cite: Drees, D.; Eilers, F.; Bian, A.; Jiang, X. (2022). A Bhattacharyya coefficient-based framework for noise model-aware random walker image segmentation. arXiv:2206.00947 (preprint)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2206.00947 (preprint; library/noise-model-aware-random-walker-segmentation_drees_2022.pdf/.txt)
- found: 2026-11-13 WebSearch "random walker image segmentation Grady probabilistic labels"
- areas: T07
- stages: J
- data-levels: D2-D3 (any grey-value volume with a known noise model; seeds needed)
- summary: Seeded random walker segmentation gives per-pixel class probabilities; this paper replaces the usual Gaussian edge-weight function (with its critical scale parameter) by weights derived from a probabilistic noise model through the Bhattacharyya coefficient.
  Weight functions derived for Poisson noise, multivariate Gaussian noise with constant covariance and Gaussian noise with signal-dependent variance; claimed to apply also to graph cuts.
  Evaluated on synthetic images and biomedical images (MRI, microscopy); the method itself is purely mathematical and transfers to CT grey-value images, whose noise is approximately Poisson / signal-dependent Gaussian.
- concepts: random walker, Dirichlet problem on a graph, seeds, edge weight function, Bhattacharyya coefficient, noise model, per-class probability map
- inputs/outputs: in: image (or vector image), seed labels, noise model; out: per-pixel class probabilities and label map
- materials/conditions: synthetic data, MRI (fastMRI), larvae fluorescence images (not CT, not industrial)
- reported-results: on-par or better segmentation than the Gaussian-weight baseline on the tested noise types, without the parameter search (attributed; scores in the paper)
- stated-limitations: noise model must be well defined; interactive (seeds) method
- implementations-mentioned: none read
- follow-up: Grady 2006 (TPAMI; only unofficial mirrors found, not used); Adaptable precomputation for random walker (arXiv:1607.04174); Hierarchical random walker for large volumes (arXiv:2103.09564)

### mixed-scale-dense-cnn-image-analysis_pelt_2018
- cite: Pelt, D.M.; Sethian, J.A. (2018). A mixed-scale dense convolutional neural network for image analysis. Proc. Natl. Acad. Sci. USA 115(2):254-259 (published online 2017-12-26). doi:10.1073/pnas.1715832114
- lang: en
- type: journal
- tier: T1
- copyright: FR (preprint copy on repository; no use-restriction stamp seen)
- read-copy: https://ir.cwi.nl/pub/27380/27380.pdf (CWI repository copy, 11 pp.; library/mixed-scale-dense-cnn-image-analysis_pelt_2018.pdf/.txt)
- found: 2026-11-13 WebSearch "Pelt Sethian mixed-scale dense convolutional neural network ... tomography few training images"
- areas: T07 (cross-ref T06 learned defect segmenters)
- stages: J
- data-levels: D2-D3
- summary: Segmentation network with a single repeated operation: dilated convolutions at many scales inside each layer and dense connections between all feature maps, giving small parameter counts and no architecture tuning.
  Compared with U-Net and SegNet on simulated shapes/textures, a road-scene benchmark and tomographic slices of cells.
- concepts: dilated convolution, dense connectivity, mixed-scale dense (MS-D) network, parameter efficiency, overfitting with small training sets
- inputs/outputs: in: image or tomogram slices with labelled training masks; out: per-pixel class probabilities
- materials/conditions: simulated images (512x512, Gaussian noise), CamVid road scenes, tomographic reconstructions of cells (training on six cells, one validation, one test); biological images, but the architecture is data-agnostic
- reported-results: CamVid global / class accuracy 85.1 / 56.8 % with 0.048 M parameters (100 layers) vs 83.2-85.5 / 48.4-50.4 % for U-Net with 1.9 M parameters; cell segmentation test accuracy 94.1 / 93.1 % (attributed)
- stated-limitations: GPU implementation used; accuracy depends on the labelled data
- training-data: tens to a few hundred labelled images or slices; manual labels
- implementations-mentioned: MSDNet Python implementation (github dmpelt/msdnet; licence not read here)
- follow-up: Pelt, Batenburg, Sethian 2018 J. Imaging 4:128 (limited-data tomographic reconstruction, T08 lead); Ronneberger 2015 U-Net

### survey-surface-reconstruction-point-clouds_berger_2017
- cite: Berger, M.; Tagliasacchi, A.; Seversky, L.M.; Alliez, P.; Guennebaud, G.; Levine, J.A.; Sharf, A.; Silva, C.T. (2017). A survey of surface reconstruction from point clouds. Computer Graphics Forum 36(1):301-329. doi:10.1111/cgf.12802
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://hal.science/hal-01348404v2/document (HAL author version; library/survey-surface-reconstruction-point-clouds_berger_2017.pdf/.txt)
- found: 2026-11-13 WebSearch "Berger A Survey of Surface Reconstruction from Point Clouds HAL"
- areas: T07
- stages: K
- data-levels: D4 (point clouds); also points derived from D2
- summary: Survey organised by data imperfections (sampling density, noise, outliers, misalignment, missing data), by priors (surface smoothness, volumetric smoothness, geometric primitives, global regularities, data-driven) and by output representation (implicit function, mesh, primitives).
  Sets out which families (Poisson-type, moving least squares, radial basis, Delaunay-based, primitive fitting) assume oriented normals, tolerate outliers or interpolate versus approximate the points.
- concepts: surface reconstruction fundamentals, noise, outliers, misalignment, oriented normals, smoothness priors, MLS, Poisson, primitives and regularities, interpolation vs approximation
- inputs/outputs: in: point cloud (with or without normals, optionally scanner positions); out: implicit surface or mesh
- materials/conditions: graphics and laser-scanning perspective; no CT-specific treatment
- reported-results: qualitative categorisation tables; no accuracy numbers in the dimensional-metrology sense
- stated-limitations: survey focuses on geometry reconstruction, not on metrological error
- implementations-mentioned: several (listed in survey); not read here
- follow-up: Sulzer et al. 2023 survey and benchmark (entry in this folder); Kazhdan 2013 (entry here)

### survey-benchmark-surface-reconstruction-point-clouds_sulzer_2023
- cite: Sulzer, R.; Marlet, R.; Vallet, B.; Landrieu, L. (2023, v4 2024). A survey and benchmark of automatic surface reconstruction from point clouds. arXiv:2301.13656 (preprint; journal status not verified)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2301.13656 (arXiv v4; library/survey-benchmark-surface-reconstruction-point-clouds_sulzer_2023.pdf/.txt)
- found: 2026-11-13 WebSearch (follow-up from Berger survey results)
- areas: T07
- stages: K
- data-levels: D4 (point clouds)
- summary: Survey and standardised benchmark of classical (priors on points or surface) and learning-based surface reconstruction from point clouds, using synthetic scans of known shapes to measure geometric and topological error.
  Compares robustness against typical acquisition anomalies (non-uniform sampling, noise, outliers, missing data).
- concepts: surface reconstruction benchmark, neural surface reconstruction, handcrafted priors, geometric and topological metrics, synthetic scanning
- inputs/outputs: in: point clouds with controlled defects; out: reconstructed surfaces and quality metrics
- materials/conditions: synthetic scans of graphics shape sets (not CT or industrial parts)
- reported-results: when trained and tested on matching point-cloud characteristics, learning-based models give higher-quality surfaces; classical methods are more resilient to the varied anomalies of real acquisitions (attributed)
- stated-limitations: benchmark data synthetic; learned methods sensitive to distribution shift
- implementations-mentioned: authors' benchmark code (github raphaelsulzer/dsr-benchmark; licence not read)
- follow-up: Berger et al. 2017 survey (entry in this folder)

### manifoldplus-watertight-manifold-triangle-soups_huang_2020
- cite: Huang, J.; Zhou, Y.; Guibas, L. (2020). ManifoldPlus: a robust and scalable watertight manifold surface generation method for triangle soups. arXiv:2005.11621 (preprint)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2005.11621 (preprint; library/manifoldplus-watertight-manifold-triangle-soups_huang_2020.pdf/.txt)
- found: 2026-11-13 WebSearch "mesh repair self-intersections holes non-manifold robust watertight manifold surface generation"
- areas: T07
- stages: K
- data-levels: D4 (also meshes extracted from D2)
- summary: Mesh repair by voxel/octree occupancy: exterior faces between occupied and empty cells are extracted at a user-chosen resolution, then vertices are optimised by projection onto the reference mesh so the output resembles the input.
  Does not rely on input face orientations and handles double surfaces, open boundaries, self-intersections and zero-volume structures; optional step re-detects and keeps sharp features.
  Predecessor (same first author, arXiv:1802.01698) addressed ShapeNet models with the same occupancy idea.
- concepts: watertight 2-manifold, triangle soup, occupancy voxels / octree, Gauss-Seidel projection optimisation, zero-volume structures, sharp-feature preservation
- inputs/outputs: in: arbitrary triangle soup; out: watertight orientable 2-manifold mesh at chosen resolution
- materials/conditions: ModelNet10 and large artist-made models (building to city scale); no scan or CT data
- reported-results: scales to large meshes; more robust and faster than the state-of-the-art tested (attributed; timings in paper)
- stated-limitations: the voxel stage limits sub-voxel fidelity unless the projection and sharp-feature steps recover it (paper notes difficulty with sharp features and sub-voxel structure at the voxel stage)
- implementations-mentioned: github hjwdzh/ManifoldPlus (licence not read)
- follow-up: Huang, Su, Guibas 2018 (arXiv:1802.01698); Attene 2010 lightweight repair; Nooruddin & Turk 2003

### polygon-mesh-repairing-application-perspective_attene_2013
- cite: Attene, M.; Campen, M.; Kobbelt, L. (2013). Polygon mesh repairing: an application perspective. ACM Computing Surveys 45(2):15. doi:10.1145/2431211.2431214
- lang: en
- type: journal
- tier: T1
- copyright: FR (author copy, pre-publication layout)
- read-copy: http://pers.ge.imati.cnr.it/attene/PersonalPage/pdf/survey_meshrepair.pdf (author page, CNR-IMATI; no robots.txt published, 404; library/polygon-mesh-repairing-application-perspective_attene_2013.pdf/.txt)
- found: 2026-11-13 WebSearch "Attene lightweight approach to repairing digitized polygon meshes MeshFix"
- areas: T07
- stages: K
- data-levels: D2-derived and D4
- summary: Survey that classifies mesh defects (local connectivity, global topology, geometric issues such as holes, gaps, self-intersections, degenerate and non-manifold elements) by the upstream process that produced the mesh and by the quality needed downstream.
  Reviews local and global repair approaches by capability, properties and guarantees, and lists open problems (guaranteed minimally invasive repair, high-level interaction, repair workflows) and available tools.
- concepts: manifoldness, watertightness, self-intersection removal, hole filling, topological noise, minimally invasive repair, volumetric (global) repair vs surface-based (local) repair, mesh quality requirements per application
- inputs/outputs: in: defective polygon mesh; out: repaired mesh with stated guarantees (survey of methods)
- materials/conditions: general polygon meshes (CAD, scanned, iso-surfaced); not CT-specific
- reported-results: qualitative classification tables
- stated-limitations: treatment of some defect classes is mostly unsurveyed in current literature (authors, 2013); guarantees often traded against fidelity to the input
- implementations-mentioned: repair tools listed in Section 7 of the survey (not read in detail); MeshFix (Attene 2010) code asks for written permission for commercial use, i.e. not an open licence
- follow-up: Attene 2010 Visual Computer 26(11) lightweight repair (Springer, not fetched); Nooruddin & Turk 2003 volumetric repair; Huang 2020 ManifoldPlus (entry here)

### deepfit-surface-fitting-weighted-least-squares_ben-shabat_2020
- cite: Ben-Shabat, Y.; Gould, S. (2020). DeepFit: 3D surface fitting via neural network weighted least squares. ECCV 2020. arXiv:2003.10826
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://arxiv.org/pdf/2003.10826 (preprint; library/deepfit-surface-fitting-weighted-least-squares_ben-shabat_2020.pdf/.txt)
- found: 2026-11-13 WebSearch "normal estimation point clouds survey PCA local plane fitting ... PCPNet"
- areas: T07
- stages: K
- data-levels: D4
- summary: Normal and curvature estimation for unstructured point clouds by weighted least-squares fitting of an n-th order polynomial (jet) to each neighbourhood, where a network learns per-point weights that act as a soft neighbourhood selection, removing the manual scale choice.
  Reviews the classical local-plane (PCA) approach, whose fixed neighbourhood scale trades noise robustness against smoothing of sharp features.
  Also shown for noise removal by projecting points onto the fitted surfaces.
- concepts: normal estimation, principal curvature, PCA plane fitting, jet fitting, weighted least squares, neighbourhood scale selection, surface consistency loss, PCPNet benchmark
- inputs/outputs: in: point patch around each point; out: per-point unoriented normal, curvatures and point weights
- materials/conditions: PCPNet shape dataset (graphics shapes) with added Gaussian noise, density gradients and striped occlusion; no CT data
- reported-results: lowest unoriented-normal RMSE for no/low/medium noise and gradient density, close second for high noise and striped occlusion versus PCA, Jet and learned baselines (attributed; values in paper Table 1)
- stated-limitations: for noise at the higher levels classical methods remain competitive; learned weights need training data
- training-data: PCPNet training shapes with noise augmentation; normals as ground truth (curvature not supplied)
- implementations-mentioned: authors' code (link in paper; licence not read)
- follow-up: PCPNet (Guerrero 2018, arXiv:1710.04954); Nesti-Net (arXiv:1812.00709); survey of deep point-cloud denoising (arXiv:2508.17011)

### deep-learning-point-cloud-denoising-survey_wang_2025
- cite: Wang, J.; Fei, B.; de Silva Edirimuni, D.; Liu, Z.; He, Y.; Lu, X. (2025). A survey of deep learning-based point cloud denoising. arXiv:2508.17011 (preprint)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2508.17011 (arXiv v1; library/deep-learning-point-cloud-denoising-survey_wang_2025.pdf/.txt)
- found: 2026-11-13 WebSearch "normal estimation point clouds survey ... PCPNet" (result list)
- areas: T07
- stages: K
- data-levels: D4
- summary: Survey of learned point-cloud denoising up to August 2025, organised by supervision level (supervised, unsupervised) and by modelling principle (displacement prediction, score or gradient-field, outlier-then-refine, reconstruction-based).
  Distinguishes synthetic perturbations, outliers and real-scan artefacts; provides a unified retraining benchmark scored on denoising quality, surface fidelity, point distribution and run time.
  Notes classical statistical outlier removal as a stage inside some pipelines, and over-smoothing and post-denoising outliers as known failure modes.
- concepts: point cloud denoising, outlier removal, displacement/score-based denoising, Chamfer distance, point-to-mesh distance, over-smoothing, surface fidelity
- inputs/outputs: in: noisy or outlier-contaminated point cloud; out: denoised point cloud (taxonomy and benchmark)
- materials/conditions: graphics and scanning benchmark sets with synthetic noise; no CT or metrology evaluation
- reported-results: benchmark tables in paper (not transcribed)
- stated-limitations: open challenges listed by authors (generalisation to real scans, large-scale clouds, efficiency)
- training-data: supervised methods need clean/noisy pairs; unsupervised ones do not
- implementations-mentioned: many method codes cited; not read
- follow-up: Luo & Hu score-based point cloud denoising (arXiv, lead); DeepFit (entry here)

### ultrametric-watersheds-hierarchical-segmentations_najman_2011
- cite: Najman, L. (2011). On the equivalence between hierarchical segmentations and ultrametric watersheds. J. Math. Imaging Vis. 40(3):231-247. arXiv:1002.1887 (v2, 2010)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1002.1887 (preprint v2; library/ultrametric-watersheds-hierarchical-segmentations_najman_2011.pdf/.txt)
- found: 2026-11-13 WebSearch "watershed cuts thinnings and shortest path forests Cousty Bertrand Najman Couprie"
- areas: T07
- stages: J
- data-levels: D2-D3
- summary: Graph-theoretic framework for watershed segmentation on edge-weighted graphs (watershed cuts, topological watersheds); proves a bijection between hierarchical segmentations and "ultrametric watersheds", so a whole hierarchy of segmentations (over-segmentation merged by a criterion) can be computed by a watershed.
  Illustrated with constrained connectivity; relevant to the over-segmentation problem of marker-free watershed on noisy grey-value volumes.
- concepts: watershed cut, topological watershed, ultrametric watershed, hierarchical segmentation, dendrogram, constrained connectivity, minimum spanning forest
- inputs/outputs: in: edge-weighted graph (e.g. gradient-magnitude graph of an image/volume); out: hierarchy of segmentations indexed by a scale parameter
- materials/conditions: theory plus 2D natural-image illustrations; no CT data
- reported-results: theorem (bijection) and an efficient algorithm for the constrained-connectivity hierarchy; no accuracy figures
- stated-limitations: theoretical contribution; selecting the level in the hierarchy needs an external criterion
- implementations-mentioned: none read
- follow-up: Cousty, Bertrand, Najman, Couprie 2009/2010 TPAMI watershed cuts (doi:10.1109/TPAMI.2009.71, publisher copy not read); heinzl 2008 watershed on gradient magnitude (T02 entry)

### min-cut-max-flow-algorithms-review-vision_jensen_2022
- cite: Jensen, P.M.; Jeppesen, N.; Dahl, A.B.; Dahl, V.A. (2022). Review of serial and parallel min-cut/max-flow algorithms for computer vision. IEEE Trans. Pattern Anal. Mach. Intell. (journal status not verified); arXiv:2202.00418 (v2)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2202.00418 (arXiv v2; library/min-cut-max-flow-algorithms-review-vision_jensen_2022.pdf/.txt)
- found: 2026-11-13 WebSearch "graph cut min-cut max-flow segmentation 3D volume multi-label alpha-expansion Boykov Kolmogorov"
- areas: T07
- stages: J
- data-levels: D2-D3
- summary: Describes how segmentation energies (data term plus smoothness term between neighbouring voxels) become min-cut/max-flow problems, including multi-label and multi-object formulations, and benchmarks serial and parallel solvers on the largest set of vision problems so far, including 36 3D voxel-segmentation instances.
  Gives the memory and run-time behaviour of the Boykov-Kolmogorov, push-relabel and pseudoflow families and a grid-specialised implementation.
- concepts: graph cut segmentation, submodular energy, alpha-expansion, QPBO for non-submodular terms, Boykov-Kolmogorov algorithm, push-relabel, pseudoflow, parallel solvers, memory footprint
- inputs/outputs: in: unary and pairwise costs on a voxel graph, seeds; out: optimal binary or multi-label segmentation
- materials/conditions: Waterloo benchmark and other vision datasets, incl. 3D voxel segmentation problems (medical-type volumes); no industrial CT data
- reported-results: pseudoflow-type solvers best overall among generic serial methods tested; Boykov-Kolmogorov most memory efficient; grid-specialised commercial implementation best when applicable; no generic parallel method dominant (attributed)
- stated-limitations: benchmark covers solver speed and memory, not segmentation accuracy; implementations carry different licences (some restrictive, per the authors)
- implementations-mentioned: github patmjen/maxflow_algorithms (archived at Zenodo doi:10.5281/zenodo.4903945; licences mixed, not read); a commercial grid implementation tested (fact only)
- follow-up: Boykov & Jolly 2001 interactive graph cuts; Boykov, Veksler, Zabih 2001 alpha-expansion (not collected)

### sam3d-zero-shot-3d-segmentation_chan_2024
- cite: Chan, T.J.; Sahni, A.; Fang, Y.; Li, J.; Luthra, A.; Pouch, A.; Rajapakse, C.S. (2024). SAM3D: zero-shot semi-automatic segmentation in 3D medical images with the Segment Anything Model. arXiv:2405.06786 (v2)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2405.06786 (arXiv v2; library/sam3d-zero-shot-3d-segmentation_chan_2024.pdf/.txt)
- found: 2026-11-13 WebSearch "Segment Anything 3D CT volume ... foundation model zero-shot"
- areas: T07 (cross-ref T06 SAM defect segmentation)
- stages: J
- data-levels: D2-D3
- summary: Turns the 2D promptable Segment Anything model into a 3D tool without training: the user draws positive and negative 3D polylines on fewer than ten slices, the volume is sliced along several rotationally spaced axes, a frozen model infers each slice, and the 2D masks are recomposed and cleaned in 3D.
  Medical data (abdominal CT, brain MRI) only, but the procedure is modality-agnostic and gives a template for prompting a foundation model on a reconstructed volume.
- concepts: promptable segmentation, zero-shot, multi-axis slicing, polyline prompts, 3D recomposition, Dice score
- inputs/outputs: in: grey-value volume plus sparse prompts; out: 3D binary mask for one structure
- materials/conditions: BTCV abdominal CT (lung and liver, n = 16), BraTS MRI, other qualitative cases; not industrial
- reported-results: Dice scores reported per structure (values in paper); good with no training (attributed)
- stated-limitations: poor on thin and branching structures; errors accumulate with many slices; semi-automatic (needs user prompts)
- training-data: none (frozen pretrained SAM)
- implementations-mentioned: Segment Anything Model (Meta, open model; licence not checked here)
- follow-up: Segment Anything (arXiv:2304.02643, Kirillov et al.); SAM2 zero-shot volumetric segmentation (arXiv:2603.23116, 2408.06170) not read

### marching-cubes-cases-topological-guarantees_lewiner_2003
- cite: Lewiner, T.; Lopes, H.; Vieira, A.W.; Tavares, G. (2003). Efficient implementation of Marching Cubes' cases with topological guarantees. J. Graphics Tools 8(2):1-15. (PUC-Rio preprint MAT. 05/03, Dec 2002)
- lang: en
- type: journal
- tier: T1
- copyright: FR (author preprint; the author's site states its papers and code are public)
- read-copy: https://thomas.lewiner.org/pdfs/marching_cubes_jgt.pdf (author preprint; robots.txt read; library/marching-cubes-cases-topological-guarantees_lewiner_2003.pdf/.txt)
- found: 2026-11-13 WebSearch "Lewiner Efficient implementation of Marching Cubes cases with topological guarantees pdf"
- areas: T07
- stages: K
- data-levels: D2-D3
- summary: Complete implementation of Chernyaev's MC33 tiling: the 256 sign configurations are reduced to 33 cases, face ambiguities are resolved by a face test to avoid cracks, internal ambiguities by an interior test, so the output is a manifold mesh for any input.
  Three lookup tables (case/configuration, tiling, test) and a trilinear-interpolation cube model; the cube tilings can be reused by other reconstruction methods.
- concepts: marching cubes, MC33, Chernyaev, face ambiguity, interior ambiguity, cracks, asymptotic-decider-type tests, trilinear interpolation, lookup tables
- inputs/outputs: in: scalar volume on a regular grid, iso-value; out: topologically consistent manifold triangle mesh
- materials/conditions: synthetic implicit surfaces and sampled data; no CT metrology
- reported-results: no cracks and consistent topology on test surfaces (linked tori); run-time comparable to the classical lookup (attributed)
- stated-limitations: topology guarantee holds under the trilinear-interpolation hypothesis; says nothing about positional accuracy
- implementations-mentioned: authors' C++ source and tables (online at the author's site; licence not read)
- follow-up: Chernyaev 1995 MC33 report (not found online); Nielson & Hamann asymptotic decider 1991; Lopez & Brodlie 2003 accuracy and robustness; Patera & Skala 2004 (entry here)

### nnunet-self-adapting-framework_isensee_2018
- cite: Isensee, F.; Petersen, J.; Klein, A.; Zimmerer, D.; Jaeger, P.F.; Kohl, S.; Wasserthal, J.; Koehler, G.; Norajitra, T.; Wirkert, S.; Maier-Hein, K.H. (2018). nnU-Net: self-adapting framework for U-Net-based medical image segmentation. arXiv:1809.10486 (journal version: Nature Methods 18:203-211, 2021, not read)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1809.10486 (arXiv v1; library/nnunet-self-adapting-framework_isensee_2018.pdf/.txt)
- found: 2026-11-13 WebSearch "nnU-Net self-configuring method ... arXiv 1809.10486"
- areas: T07 (cross-ref T06 learned defect segmenters)
- stages: J
- data-levels: D2-D3
- summary: Argues that 2D and 3D plain U-Nets with automatically derived settings (patch size, number of pooling steps, batch size within a GPU memory budget, normalisation, augmentation, test-time ensembling, connected-component post-processing) beat specialised architectures across ten segmentation tasks of the Medical Segmentation Decathlon, with no manual per-dataset tuning.
  Gives a data-fingerprint to configuration recipe that transfers to any labelled 3D grey-value volume task; the evidence is medical.
- concepts: U-Net, self-configuration, patch-based 3D training, cascaded full-resolution stage, instance normalisation, ensembling, post-processing by connected components, Dice score
- inputs/outputs: in: labelled training volumes (3D or 2D); out: trained segmentation model and per-voxel labels
- materials/conditions: ten medical datasets (CT, MRI; small to mid-size sets); not industrial
- reported-results: highest mean Dice across all classes on seven phase-1 tasks (with one exception) of the challenge leaderboard at submission (attributed)
- stated-limitations: GPU memory limits patch size and batch size; results are for medical data; no uncertainty output in this version
- training-data: tens to hundreds of labelled volumes per task
- implementations-mentioned: authors' open code (nnU-Net; licence not read here)
- follow-up: Isensee et al. 2021 Nature Methods version (publisher copy not read); Ronneberger 2015 U-Net

### probabilistic-unet-ambiguous-segmentation_kohl_2018
- cite: Kohl, S.A.A.; Romera-Paredes, B.; Meyer, C.; De Fauw, J.; Ledsam, J.R.; Maier-Hein, K.H.; Eslami, S.M.A.; Rezende, D.J.; Ronneberger, O. (2018). A probabilistic U-Net for segmentation of ambiguous images. NeurIPS 2018. arXiv:1806.05034 (v4)
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://arxiv.org/pdf/1806.05034v4 (arXiv v4; library/probabilistic-unet-ambiguous-segmentation_kohl_2018.pdf/.txt)
- found: 2026-11-13 WebSearch "probabilistic U-Net segmentation of ambiguous images"
- areas: T07
- stages: J, Q
- data-levels: D2-D3
- summary: U-Net combined with a conditional variational autoencoder: a low-dimensional latent code, sampled from a prior network, is injected into the final layers so that repeated sampling yields many plausible segmentation hypotheses for one image, with calibrated frequencies of whole-segmentation modes.
  Evaluated with the generalised energy distance (1 - IoU as the distance) against sets of expert labels, on lung CT nodules (several annotators) and a road-scene dataset with rare classes.
  Gives a way to carry label ambiguity forward as an ensemble of segmentations (which a later stage could push through surface extraction and measurement).
- concepts: probabilistic segmentation, conditional VAE, latent sample, segmentation hypotheses, generalised energy distance, IoU metric, multi-annotator labels, ensemble of segmentations
- inputs/outputs: in: image and several reference segmentations per image for training; out: arbitrarily many sampled segmentation maps
- materials/conditions: LIDC-IDRI lung CT (1018 scans, 4 annotators per nodule), Cityscapes (modified); medical and street scenes, not industrial
- reported-results: lower generalised energy distance than deterministic U-Net, ensembles and M-heads baselines at equal sample counts; calibration is of whole-segmentation modes, not per-voxel probabilities (attributed)
- stated-limitations: needs multiple annotations per image to learn the ambiguity distribution; ambiguity learned is that of the annotators
- training-data: LIDC with four expert segmentations per nodule (about 15,000 2D crops); Cityscapes
- implementations-mentioned: authors' code (link in paper; licence not read)
- follow-up: PCA-enhanced probabilistic U-Net (arXiv:2603.11550, not read)

### mesh-denoising-geometric-learning-survey_chen_2022
- cite: Chen, H.; Wei, M.; Wang, J. (2022). Geometric and learning-based mesh denoising: a comprehensive survey. arXiv:2209.00841 (v1; ACM Computing Surveys version doi:10.1145/3625098, not read)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2209.00841 (arXiv v1; library/mesh-denoising-geometric-learning-survey_chen_2022.pdf/.txt)
- found: 2026-11-13 WebSearch "Laplacian smoothing volume shrinkage isosurface mesh denoising feature-preserving survey"
- areas: T07
- stages: K
- data-levels: D4 (and meshes derived from D2)
- summary: Survey of mesh denoising: four recurring issues (loss of shallow features, over-sharpening, volume shrinkage, normal / vertex-update inconsistency), two categorisations, and detailed treatment of optimisation-based, filter-based and learning-based techniques, with qualitative and quantitative comparisons and a benchmark.
  Shows that isotropic smoothing shrinks the model and blurs features, and which method families state volume preservation or feature preservation as design goals.
- concepts: mesh denoising, volume shrinkage, feature preservation, normal filtering, bilateral filtering, L0/L1 optimisation, anisotropic diffusion, implicit integration, learning-based denoising, mesh denoising benchmark
- inputs/outputs: in: noisy triangle mesh (synthetic noise and scanned); out: denoised mesh (survey and benchmark)
- materials/conditions: graphics models with synthetic and scanner noise; no CT-specific noise or dimensional evaluation
- reported-results: benchmark tables of vertex/normal error for state-of-the-art methods (not transcribed)
- stated-limitations: evaluation by visual and graphics error metrics; open problems listed by the authors
- training-data: learning-based methods need noisy/clean mesh pairs (synthetic noise is the norm)
- implementations-mentioned: benchmark code announced by authors
- follow-up: segmentation-driven feature-preserving mesh denoising (arXiv:2008.01358, not read); Fleishman et al. bilateral mesh denoising 2003; Desbrun implicit fairing 1999

### subgrid-marching-tetrahedra_baktash_2026
- cite: Baktash, H.; Gillespie, M.; Crane, K. (2026). Subgrid marching tetrahedra. ACM Trans. Graph. 45(4):57. doi:10.1145/3811358 (arXiv:2606.00454, v1 of 2026-05-30)
- lang: en
- type: journal
- tier: T2
- copyright: FR
- read-copy: https://arxiv.org/pdf/2606.00454 (arXiv v1; library/subgrid-marching-tetrahedra_baktash_2026.pdf/.txt)
- found: 2026-11-13 WebSearch "arXiv marching cubes topological ambiguity sub-voxel accuracy isosurface extraction volumetric data"
- areas: T07
- stages: K
- data-levels: D2-D3 (needs a continuous model or edge intersection data on a tetrahedral grid; a sampled CT volume gives only values, so edge crossings must come from a stage-I sub-voxel model)
- summary: Marching-tetrahedra variant that allows arbitrarily many surface patches inside one tetrahedron, driven by integer intersection counts along each grid edge (generalised "normal coordinates" from geometric topology), so features thinner than the grid spacing and thin sheets are reconstructed with correct connectivity.
  Output is a manifold, intersection-free mesh; no inside/outside definition or consistent orientation required (surfaces with boundary allowed); processing stays local and parallel per tetrahedron; dual variants for sharp features.
- concepts: marching tetrahedra, normal coordinates, integer edge-intersection counts, sub-grid topology, Nyquist-limit sidestep, manifold output, dual contouring analogue
- inputs/outputs: in: edge-piercing points (and optionally normals, counts) on a tetrahedral grid from a continuous surface; out: manifold mesh conforming across tets
- materials/conditions: graphics test shapes (cell model, thin sheets) at 100^3 and 400^3 grids; no CT data
- reported-results: at equal grid resolution or equal triangle count the meshes are more accurate than classic marching tetrahedra for fine features (attributed; metrics in paper)
- stated-limitations: needs edge-intersection information that sampled-value volumes do not directly give (paper describes 1D marching along edges when exact intersections are unavailable)
- implementations-mentioned: none read
- follow-up: Lewiner 2003 and Ju 2002 (entries here); Ju 2002 dual contouring for sharp features

### material-interface-generation-udf-non-manifold_chen_2025
- cite: Chen, X.; Hou, F.; Wang, W.; Qin, H.; He, Y. (2025). MIND: material interface generation from UDFs for non-manifold surface reconstruction. arXiv:2506.02938 (v2, 2025-11-06; venue not verified)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2506.02938 (arXiv v2; library/material-interface-generation-udf-non-manifold_chen_2025.pdf/.txt)
- found: 2026-11-13 WebSearch "multi-material marching cubes interface mesh extraction from labelled volume non-manifold junctions"
- areas: T07
- stages: K, J
- data-levels: D2-D4 (shows extraction from a multi-label partition; input here is a learned unsigned distance field, not CT)
- summary: Treats a non-manifold surface as the interface between labelled regions of space: derives a spatial partition from an unsigned distance field (two-signed local field per manifold patch, extended to a multi-label global field), then extracts the interface with a multi-label marching-cubes pass (multi-material marching cubes, M3C, with small modifications) and refines vertices by minimising the UDF.
  Documents why signed-field marching cubes fails at non-manifold geometry (junctions, open sheets) and how multi-label extraction handles it.
- concepts: unsigned distance field, material interface, multi-label marching cubes (M3C), non-manifold edges and junctions, spatial partition, Laplacian refinement
- inputs/outputs: in: UDF (from point clouds, multi-view or medial-axis data); out: non-manifold triangle mesh of region interfaces
- materials/conditions: synthetic and learned shapes; no CT or measurement data
- reported-results: outperforms prior UDF-meshing methods on tested inputs (attributed; metrics in paper)
- stated-limitations: relies on a good UDF; Laplacian refinement is complicated by non-manifold edges
- implementations-mentioned: authors' code (link in paper; not read); a polycrystal-oriented M3C implementation (Vox2tet) surfaced in search results but was not read
- follow-up: Wu & Sullivan 2003 multiple material marching cubes (Wiley, not collected); multi-material volume modelling [multi-material-volumes-modeling_fayolle_2021] (T02)

### image-domain-multi-material-decomposition-dect_ding_2017
- cite: Ding, Q.; Niu, T.; Zhang, X.; Long, Y. (2018). Image-domain multi-material decomposition for dual-energy CT based on correlation and sparsity of material images. Phys. Med. Biol. 63 (journal data not verified); arXiv:1710.07028 (v1, 2017)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1710.07028 (arXiv v1; library/image-domain-multi-material-decomposition-dect_ding_2017.pdf/.txt)
- found: 2026-11-13 WebSearch "dual-energy CT image-domain material decomposition industrial multi-material segmentation"
- areas: T07 (cross-ref P0-08 dual-energy limits)
- stages: J
- data-levels: D2 (two reconstructed volumes at low and high energy, with their calibration); D3 if filtering is mild
- summary: Estimates volume fractions of more than two basis materials per voxel from a pair of reconstructed dual-energy images, assuming at most three materials per voxel through sparsity rather than a loop over material triplets; adds a regulariser coupling the edges of the material images (shared-edge prior) and uses volume and mass conservation (fractions sum to one, within [0,1]).
  Output is a soft material-fraction map per material, which is a probabilistic / partial-volume-aware alternative to hard labels.
  Stated application areas include security inspection and non-destructive testing, but all tests are medical or phantom data.
- concepts: image-domain material decomposition, volume fraction, sum-to-one and box constraints, sparsity, total nuclear variation, shared edges across material images, penalised weighted least squares, cross-talk, linear attenuation coefficient pairs
- inputs/outputs: in: low- and high-energy reconstructed images, known attenuation coefficients of candidate materials at both energies; out: per-voxel volume-fraction images per material
- materials/conditions: digital phantom, Catphan 600 phantom (CT quality phantom) and a patient pelvis; human tissues and phantom inserts, not engineered parts; mono-energetic effective attenuation pairs assumed
- reported-results: lower material-fraction error than two earlier image-domain methods (error reductions of 84.5 %, 99.5 % and 99.6 % relative to one baseline on the three data sets, as stated; noise std reduced by 52 % in the phantom study; electron-density RMSE reduced) (attributed)
- stated-limitations: needs attenuation coefficients of every candidate material at both energies; at most three materials per voxel assumed; beam hardening and scatter in the input images not treated here
- implementations-mentioned: none stated
- follow-up: Weiss et al. 2024 NDT (industrial data-driven decomposition, blocked:403); Gilbert 2025 and Shibuya 2025 (P0-08 entries); arXiv:1901.00106 DECT-MULTRA, 2311.10641 (not read)

### blurred-interface-mixture-model-tomography_brenne_2021
- cite: Brenne, E.O.; Dahl, V.A.; Jorgensen, P.S. (2021). A physical model for microstructural characterization and segmentation of 3D tomography data. arXiv:2009.07218 (v2, 2021-01-04; journal status not verified)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2009.07218 (arXiv v2; library/blurred-interface-mixture-model-tomography_brenne_2021.pdf/.txt)
- found: 2026-11-13 WebSearch "Gaussian mixture model expectation maximisation 3D micro-CT segmentation partial volume mixel fraction"
- areas: T07
- stages: J, F, H
- data-levels: D2-D3
- summary: Statistical model of voxel intensity and gradient-magnitude distributions that adds Gaussian-blurred interface components to a Gaussian mixture (blurred interface mixture model, BIMM), so volume fractions, interface areas, material densities, image resolution (blur width) and noise level are read off model parameters fitted to the unsegmented data.
  Segmentation is optional: the fitted model supplies probabilistic labels that can feed existing probabilistic methods, with fewer interface errors than a plain mixture model; reports that interface area from the model avoids the marching-cubes surface area bias seen on artificial data.
- concepts: Gaussian mixture model (GMM), blurred interface mixture model (BIMM), partial volume, interface width, gradient-magnitude histogram, volume fraction, interface area, probabilistic segmentation, automated model fitting
- inputs/outputs: in: reconstructed volume (grey values, gradient magnitudes); out: phase parameters (means, fractions), blur and noise parameters, interface areas, optional per-voxel probabilities
- materials/conditions: artificial datasets with known fractions; three-phase (pore, nickel, zirconia) fuel-cell electrode imaged by X-ray ptychography (high-resolution, not a lab polychromatic cone-beam source); applicability to lab CT with beam-hardening artefacts is not shown in the paper
- reported-results: volume fractions with standard deviations of 0.5-1 % on the electrode data; more accurate fractions than a plain GMM and than a partial-volume variant, especially for minor phases (attributed)
- stated-limitations: model assumes isotropic Gaussian blur and homogeneous phases; feature size affects the best interface-width setting; shading and beam-hardening artefacts would violate the intensity model
- implementations-mentioned: not stated in the text read
- follow-up: Dahl and co-authors' probabilistic segmentation methods (referenced); De Angelis et al. SOFC ptychography data

### consistent-interface-reconstruction-fill-fractions_huff_2026
- cite: Huff, E.; Poovathingal, S.J. (2026). A consistent interface reconstruction and coupling method for multiphysics simulations. arXiv:2603.07396 (v1, 2026-03-08; preprint)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2603.07396 (arXiv v1; library/consistent-interface-reconstruction-fill-fractions_huff_2026.pdf/.txt)
- found: 2026-11-13 WebSearch "partial volume fraction voxel surface reconstruction sub-voxel position ... mesh from segmented volume smoothing preserving volume"
- areas: T07 (adjacent field: simulation coupling; method reads a voxelised structure)
- stages: K
- data-levels: D2-D3 (binary or labelled voxel structure; demonstrated in 2D)
- summary: Builds a smooth bounding surface from a voxelised (binary or labelled) structure: a coarser Cartesian grid is laid over the voxels, each voxel volume is weighted by its position relative to the structure edge, weighted volumes give a volume fill fraction at each grid node, and marching squares at the 50 % fill fraction gives the interface.
  Reports surface containment and volume-conservation errors; the paper notes that plain marching cubes on voxels is known to produce spurious surface features.
  Second part (conservative flux mapping from surface to voxels) is outside this track.
- concepts: volume fill fraction, weighted voxel volume, marching windows grid, marching squares, bounding surface from voxels, surface containment error, volume loss
- inputs/outputs: in: voxelised structure (labels); out: continuous bounding surface (polyline in 2D)
- materials/conditions: analytic and test geometries in 2D, uniform-recession transients; no CT data
- reported-results: surface containment errors below 2.5 %, flux-transfer errors below 1 %, volume loss within 1 % of analytical solutions (attributed)
- stated-limitations: current work 2D (3D version described as analogous); depends on the weighting function and grid size
- implementations-mentioned: none read
- follow-up: Accurate subvoxel location of edges from the partial volume effect (J. Vis. Commun. Image Represent. 2023, ScienceDirect, blocked metadata only)

### hmrf-unet-polyurethane-microct-unsupervised_grolig_2025
- cite: Grolig, J.; Griem, L.; Selzer, M.; Kauczor, H.-U.; Triphan, S.M.F.; Nestler, B.; Koeppe, A. (2025). Unsupervised segmentation of micro-CT scans of polyurethane structures by combining hidden-Markov-random-fields and a U-Net. arXiv:2511.11378 (v1, 2025-11-14; preprint)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2511.11378 (arXiv v1; library/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.pdf/.txt)
- found: 2026-11-13 WebSearch "arXiv deep learning segmentation micro-CT materials science few labelled slices multi-phase composite U-Net"
- areas: T07 (cross-ref T06)
- stages: J
- data-levels: D2-D3
- summary: Trains a U-Net without ground-truth labels by using a hidden-Markov-random-field energy as the loss: class-likelihood term from per-class intensity distributions plus a neighbourhood (Potts-type or Banerjee-type, fixed or locally weighted by neighbourhood standard deviation) term, and per-voxel fuzzy confidence maps.
  Adds a pre-training strategy on artificial images from a digital twin that cuts the number of labelled images needed for supervised training.
  Compares neighbourhood-term variants by Dice score on polyurethane foam micro-CT.
- concepts: Markov random field, hidden Markov random field (HMRF), Potts model, neighbourhood clique, fuzzy confidence map, unsupervised loss, Dice score, digital-twin synthetic training images, pre-training
- inputs/outputs: in: grey-value volume or slices (no labels for the unsupervised mode); out: per-voxel class label and fuzzy confidence map
- materials/conditions: polyurethane foam micro-CT, 1300x951x960 voxels at 2.75 um isotropic; plus 20,000 artificial 256x256 images with ground truth from a simulation framework
- reported-results: average Dice 0.950-0.957 for most neighbourhood-term variants (one Banerjee variant degrades to 0.77 with large weight); pre-trained models reach high Dice with as few as five labelled images, models without pre-training need at least about 1000 (attributed)
- stated-limitations: single material system (two-phase foam); synthetic images generated from the same digital-twin workflow as the real data
- training-data: none for the unsupervised mode; ground truth only for evaluation and the pre-training comparison
- implementations-mentioned: PACE3D simulation framework used for artificial structures (fact only)
- follow-up: Griem et al. (digital-twin image workflow, cited in the paper); arXiv:2104.10705 multi-class micro-CT segmentation with sparse regularised networks (not read)

### modular-unet-xct-composites-pa66gf_bertoldo_2023
- cite: Bertoldo, J.P.C.; Decenciere, E.; Ryckelynck, D.; Proudhon, H. (2021, v2 2023). A modular U-Net for automated segmentation of X-ray tomography images in composite materials. arXiv:2107.07468 (v2, 2023-12-02; submitted to a journal, status not verified)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2107.07468 (arXiv v2; library/modular-unet-xct-composites-pa66gf_bertoldo_2023.pdf/.txt)
- found: 2026-11-13 WebSearch "arXiv deep learning segmentation micro-CT materials science few labelled slices multi-phase composite U-Net"
- areas: T07 (cross-ref T06 fibre and void segmenters)
- stages: J
- data-levels: D2-D3
- summary: Modular U-Net (2D, 2.5D and 3D variants) for three-phase segmentation (matrix, glass fibre, pores) of glass-fibre-reinforced polyamide 66; compares dimensionality and depth, and the number of annotated layers needed.
  Reports human-comparable results with only 10 annotated layers and a better result from a shallow network than a deeper one; 2D slightly better than 3D.
  Data are synchrotron (pink beam, 25 keV) volumes, so the transfer to lab polychromatic cone-beam data is not shown; the network and training scheme are source-agnostic.
- concepts: U-Net, modular architecture, 2D / 2.5D / 3D comparison, class-wise IoU (Jaccard), class imbalance (82.3 % matrix, 17.2 % fibre, 0.5 % pores), few-annotation training
- inputs/outputs: in: grey-value volume plus a few annotated layers; out: three-class voxel labels
- materials/conditions: PA66 + glass fibre, 2 mm x 2 mm specimens, synchrotron pink-beam tomography at SOLEIL, a 2048^3 voxel volume used for train/validation/test
- reported-results: metric is mean class-wise Jaccard index with a baseline of 76.2 %; human-comparable results from 10 annotated layers (attributed; table in paper)
- stated-limitations: single material system and one acquisition; synchrotron data; minority class (pores, 0.5 % of voxels) most difficult
- training-data: 10 or more annotated 2D layers from one volume (human annotation)
- implementations-mentioned: authors state data and videos are published (Zenodo); code link in paper not read
- follow-up: Bertoldo et al. dataset deposit; Pelt & Sethian MS-D network (entry here)

