# T11 — software entries (geometry side, stages L, N, Q, S)

Entries follow § 8.3 plus `stages:` and `data-levels:` (track rule).
Facts come from shallow partial clones (README, licence file, build files, source listings) read on 2026-11-16; `version-checked` gives the HEAD commit and the newest tag seen with `git ls-remote` (tag order is not guaranteed to be release order).
Entries already in `areas/T10/sources.md` are cross-referenced, not repeated (Open3D, ITK, SimpleITK, BoneJ, VTK, CGAL, highdicom, NXtomomill, CTSimU toolbox, GATE, Geant4, gVXR).
Algorithm slugs refer to entries in areas/T04, T05, T09, P0-xx where known; "no corpus slug" means that no source entry documents the algorithm yet.

### Open3D (registration and distance side; surface side in T10)
- url: https://www.open3d.org; repo: https://github.com/isl-org/Open3D; clone: clones/github.com__isl-org__Open3D (T10 clone; full entry in areas/T10/sources.md)
- what: the registration pipeline of the library recorded in T10 (stage K there): ICP variants, global registration, pose-graph optimisation, point-to-mesh distances.
- licence: MIT (see T10 entry); extra-terms: see T10 entry
- version-checked: see T10 entry (2026-11-13); first-release: see T10 entry; last-activity: see T10 entry
- interfaces: C++ and Python library
- io-formats: point clouds (PLY, PCD, XYZ and others), triangle meshes (OBJ, STL, PLY, OFF and others); no STEP reader (not checked beyond the T10 listing)
- algorithms (files in cpp/open3d/pipelines/registration of the clone): point-to-point and point-to-plane ICP, colored ICP, generalized ICP, symmetric ICP, normal distributions transform, fast global registration, RANSAC-based global registration from FPFH features (Feature.cpp), robust kernels (RobustKernel), correspondence checkers, pose-graph global optimisation. Corpus: generalized-icp_segal_2009, icp-variants-efficient_rusinkiewicz_2001 (cited in T10 entry); TEASER++ paper is a T04 entry.
- pipeline-stages: L (scan-to-CAD on meshes and point clouds, scan-to-scan); N-side distance queries (ray casting and signed distance are present in the T10 clone listing; not read in detail)
- stated-constraints: none added beyond T10
- stages: L, N (distance)
- data-levels: D3–D4 (D2 only after surface extraction)
- found: 2026-11-16 T10 cross-reference

### PCL (Point Cloud Library)
- url: https://pointclouds.org; repo: https://github.com/PointCloudLibrary/PCL; clone: clones/github.com__PointCloudLibrary__pcl
- what: C++ library for 2D/3D point-cloud processing; the registration module holds many ICP variants, correspondence estimation and rejection classes, feature-based initial alignment, NDT and graph-based global alignment.
- licence: BSD-3-Clause per file header "Software License Agreement (BSD License)" (file: LICENSE.txt, Willow Garage, Open Perception and contributors); extra-terms: none found
- version-checked: HEAD fd39f32 (2026-11-14), newest tag seen pcl-1.15.1-rc1, on 2026-11-16; first-release: 2009 (copyright line); last-activity: 2026-11-14
- language/runtime: C++; build: CMake; dependencies Eigen, FLANN, Boost (as in build files; not read in detail)
- interfaces: C++ library; third-party Python bindings exist (not examined)
- os: Linux, Windows, macOS (README badges, not read in detail); hardware: optional GPU module
- packaging: conda-forge and Linux distributions (stated in README, not checked)
- io-formats: PCD, PLY, OBJ, STL, VTK (not checked in the source tree)
- algorithms (files in registration/include/pcl/registration): icp, icp_nl, gicp, gicp6d, joint_icp, ndt, ndt_2d, ppf_registration, fricp (fast ICP), SVD-based transformation estimation with and without scale, ia_ransac, ia_fpcs, ia_kfpcs (4PCS-family initial alignment), sample_consensus_prerejective, correspondence rejection by distance, median distance, one-to-one, normal, trimmed ICP (correspondence_rejection_trimmed), sample consensus; ELCH and graph-based multi-scan alignment; Anderson acceleration. Corpus: icp-variants-efficient_rusinkiewicz_2001, generalized-icp_segal_2009.
- pipeline-stages: L (scan-to-CAD point cloud against sampled CAD, scan-to-scan); K (surface and normal estimation, not recorded here)
- stated-constraints: none read
- stages: L
- data-levels: D3–D4
- found: 2026-11-16 github clone, named in T04/T10 leads

### TEASER++
- url: https://teaser.readthedocs.io; repo: https://github.com/MIT-SPARK/TEASER-plusplus; clone: clones/github.com__MIT-SPARK__TEASER-plusplus
- what: C++ library with Python and MATLAB bindings for rigid registration from putative correspondences with a very high outlier fraction; scale estimation is stated as supported by the paper (README names the TRO paper, arXiv:2001.07715).
- licence: MIT (file: LICENSE, MIT copyright 2020); extra-terms: README asks that the TRO paper be cited
- version-checked: HEAD 52a9c52 (2025-12-09), newest tag seen v2.0, on 2026-11-16; first-release: 2020; last-activity: 2025-12-09
- language/runtime: C++ with pybind11 and MATLAB bindings (README); build: CMake
- interfaces: C++ library, Python bindings, MATLAB
- dependencies-of-note: Eigen; Python examples use Open3D and 3DSmoothNet correspondences (README)
- algorithms: truncated least squares with graph-theoretic outlier pruning, certifiable rotation estimation (README paper); correspondences are an input, features must come from another library. Corpus: TEASER paper is in T04 (slug not looked up here; grep T04 for "teaser").
- pipeline-stages: L (global initial alignment before local ICP; scan-to-CAD, scan-to-scan)
- stated-constraints: needs correspondences from a feature extractor
- stages: L
- data-levels: D3–D4
- found: 2026-11-16 github clone, named in T04 implementations-mentioned

### probreg
- url: https://probreg.readthedocs.io; repo: https://github.com/neka-nat/probreg; clone: clones/github.com__neka-nat__probreg
- what: Python library of probabilistic point-set registration algorithms with an Open3D interface; rigid and non-rigid.
- licence: MIT (file: LICENSE, copyright 2019 neka-nat); extra-terms: none found
- version-checked: HEAD 6ffd596 (2026-07-22) on 2026-11-16; no release tag shown by ls-remote; last-activity: 2026-07-22
- language/runtime: Python (C++ extensions are not stated in the README read); packaging: PyPI (README badge)
- algorithms (README list): coherent point drift (rigid, non-rigid), extended CPD, colour CPD, FilterReg, Bayesian CPD (variational), GMMReg, SVR, GMMTree (README lists more; only the first items were read). Corpus: no corpus slug for CPD.
- pipeline-stages: L (probabilistic, outlier-robust alignment; Bayesian methods that return a posterior over transformation are named in the README only for BCPD)
- stated-constraints: Open3D required for the point-cloud container
- stages: L
- data-levels: D3–D4
- found: 2026-11-16 github clone, named in task seeds

### KISS-ICP
- url: https://github.com/PRBonn/kiss-icp; clone: clones/github.com__PRBonn__kiss-icp
- what: LiDAR odometry pipeline built on point-to-point ICP with adaptive thresholds and a motion model; the ICP core is usable on other point sets. Authors: Vizzo, Guadagnino, Mersch, Stachniss (Bonn).
- licence: MIT (file: LICENSE, 2022); extra-terms: none found
- version-checked: HEAD 1ffa7d7 (2026-05-04), newest tag seen v1.3.0, on 2026-11-16; first-release: 2022; last-activity: 2026-05-04
- language/runtime: C++ core, Python wheels, ROS 2 wrapper (README); os: Linux, Windows, macOS (README badges)
- algorithms: point-to-point ICP with voxel-hashing local map, adaptive correspondence threshold, constant-velocity motion compensation (README summary, paper vizzo2023ral named, not in corpus)
- pipeline-stages: L (sequential scan-to-map alignment; designed for moving-sensor LiDAR, not for object metrology)
- stated-constraints: designed for LiDAR odometry
- stages: L
- data-levels: D4 (point sets)
- found: 2026-11-16 github clone, named in task seeds

### small_gicp
- url: https://github.com/koide3/small_gicp; clone: clones/github.com__koide3__small_gicp
- what: header-only C++17 library with Python bindings: parallel ICP, point-to-plane ICP, GICP, VGICP, with preprocessing (downsampling, kd-tree, normal and covariance estimation); no GPU implementation (README). JOSS paper badge in README.
- licence: MIT (file: LICENSE, copyright 2024 Kenji Koide); extra-terms: bundles nanoflann and Sophus (own licences, not read)
- version-checked: HEAD fa0cfc9 (2026-09-30), newest tag seen v1.0.1, on 2026-11-16; first-release: 2024; last-activity: 2026-09-30
- dependencies-of-note: Eigen mandatory; OpenMP, TBB, PCL optional
- algorithms: ICP, point-to-plane ICP, GICP (Segal 2009 in corpus: generalized-icp_segal_2009), VGICP
- pipeline-stages: L
- stages: L
- data-levels: D3–D4
- found: 2026-11-16 github clone, named in task seeds (KISS-ICP-style ICP libs)

### libigl
- url: https://libigl.github.io; repo: https://github.com/libigl/libigl; clone: clones/github.com__libigl__libigl
- what: header-based C++ geometry-processing library (meshes, Eigen matrices); includes point-to-mesh squared distance, signed distance, Hausdorff distance, Procrustes alignment, winding numbers, marching cubes, mesh booleans (CGAL-based, in the copyleft part).
- licence: MPL-2.0 for the main tree and GPL-3.0 for the `copyleft` part (files: LICENSE.MPL2, LICENSE.GPL; README not read for the exact split); extra-terms: the copyleft directory pulls CGAL/tetgen/other GPL code
- version-checked: HEAD b41f194 (2026-10-29), newest tag seen v2.6.4, on 2026-11-16; last-activity: 2026-10-29
- interfaces: C++ library (header-only mode), Python bindings exist (not examined); packaging: conda-forge (README badge)
- algorithms present in include/igl: point_mesh_squared_distance, signed_distance, hausdorff, procrustes, fast_winding_number, shape_diameter_function (a local-thickness-like measure), marching_cubes, copyleft/cgal mesh_boolean and intersection. Corpus: T05 names a libigl implementation of a thickness method (see T05 entry; slug not looked up).
- pipeline-stages: L (rigid alignment on corresponding points), N (point-to-mesh distance, signed distance, local thickness-like measures), K
- stated-constraints: none read
- stages: L, N
- data-levels: D4
- found: 2026-11-16 github clone, named in T05 implementations-mentioned

### trimesh
- url: https://trimesh.org; repo: https://github.com/mikedh/trimesh; clone: clones/github.com__mikedh__trimesh
- what: pure-Python triangle-mesh library on NumPy; loading, repair, queries, sections, voxelisation, proximity and registration helpers.
- licence: MIT (file: LICENSE.md, Michael Dawson-Haggerty 2023); extra-terms: none found
- version-checked: HEAD 7fe4ac4 (2026-11-12), newest tag seen 5.2.1, on 2026-11-16; last-activity: 2026-11-12
- language/runtime: Python; minimal install needs only NumPy; soft dependencies listed in README (scipy, networkx, embreex, shapely, rtree, lxml, manifold3d)
- io-formats: STL, OBJ, OFF, PLY, GLTF/GLB, 3MF, 3DXML, XAML (README); DXF/SVG paths
- algorithms (modules in the clone): registration.py (ICP, mesh and point-set procrustes), proximity.py (closest point on mesh, signed distance), sample.py (surface sampling), curvature.py, intersections/section.py (cross sections), voxel, repair, boolean via Manifold3D.
- pipeline-stages: L, N (closest-point and signed-distance queries, sampling, sections), K (repair, simplification)
- stages: L, N
- data-levels: D4
- found: 2026-11-16 github clone, named in task seeds

### VCGlib and MeshLab
- url: https://www.meshlab.net; repo: https://github.com/cnr-isti-vclab/vcglib and https://github.com/cnr-isti-vclab/meshlab; clone: clones/github.com__cnr-isti-vclab__vcglib, clones/github.com__cnr-isti-vclab__meshlab
- what: VCGlib is the C++ template library for triangle-mesh processing that MeshLab builds on; MeshLab is the GUI application (filters for registration, sampling, distance measurement, remeshing and others; filter list not read).
- licence: GPL-3.0 (files: LICENSE.txt in both clones); extra-terms: none found
- version-checked: vcglib HEAD 5cae2ab (2026-07-04), tag v1.0.1; meshlab HEAD 71e7b0b (2026-07-24), newest tag seen v2016.12 (tag order unreliable); last-activity: 2026-07-24
- language/runtime: C++/Qt; build: CMake; os: Linux, Windows, macOS (not read in detail)
- interfaces: GUI, library (VCGlib); PyMeshLab for Python (own entry)
- algorithms: not read in detail; feature level only (see PyMeshLab entry for the filter names read from its README).
- pipeline-stages: L, N (mesh-to-mesh distance sampling), K
- stages: L, N
- data-levels: D4
- found: 2026-11-16 github clone, named in T10 deferred leads

### PyMeshLab
- url: https://pymeshlab.readthedocs.io; repo: https://github.com/cnr-isti-vclab/PyMeshLab; clone: clones/github.com__cnr-isti-vclab__PyMeshLab
- what: Python bindings to MeshLab's filter set, so filters run without the GUI.
- licence: GPL-3.0 (file: LICENSE); extra-terms: none found
- version-checked: HEAD 9c30334 (2026-02-03), newest tag seen v2025.7.post1, on 2026-11-16; last-activity: 2026-02-03
- interfaces: Python library; packaging: PyPI (README, not checked)
- pipeline-stages: L, N, K (via MeshLab filters)
- stages: L, N
- data-levels: D4
- found: 2026-11-16 github clone, named in T10 deferred leads

### CloudCompare
- url: https://cloudcompare.org; repo: https://github.com/CloudCompare/CloudCompare; clone: clones/github.com__CloudCompare__CloudCompare
- what: GUI and command-line application for 3D point clouds and triangle meshes; originally written to compare two clouds or a cloud and a mesh, using an octree; plugin architecture.
- licence: GPL (file: license.txt, header states GPL version 2 or later, EDF R&D / Telecom ParisTech copyright; README links GPL-3.0 and says code linked with it must be public); extra-terms: plugins carry their own licences (not read)
- version-checked: HEAD d8e098f (2026-11-15), newest tag seen v2.14.beta3, on 2026-11-16; last-activity: 2026-11-15
- language/runtime: C++/Qt; build: CMake; interfaces: GUI, command line (README not read for the full list), plugins
- algorithms: cloud-to-cloud and cloud-to-mesh distances (README statement); source tree has dialogs and classes for sphere fitting (ccFitSphereDlg), distance to a primitive (ccPrimitiveDistanceDlg), plane fitting (qCompass plugin) and primitive objects (ccGenericPrimitive); registration (ICP) code was not located in the quick tree search and is not claimed here
- pipeline-stages: L, N (signed distance to CAD mesh; deviation maps)
- stated-constraints: README: the code cannot be used in closed-source distribution
- stages: L, N
- data-levels: D4
- found: 2026-11-16 github clone, discovery by task

### ANTs (Advanced Normalization Tools)
- url: https://github.com/ANTsX/ANTs; clone: clones/github.com__ANTsX__ANTs
- what: C++ command-line toolkit on ITK for rigid, affine and deformable (symmetric diffeomorphic) image registration and segmentation; wrappers ANTsPy and ANTsR; developed for biomedical images (out-of-scope domain; the registration mathematics transfers to volume-to-volume alignment).
- licence: Apache-2.0 (file: COPYING.txt); extra-terms: none found
- version-checked: HEAD 31ab815 (2026-11-16), newest tag seen v2.6.5, on 2026-11-16; last-activity: 2026-11-16
- language/runtime: C++ (ITK); packaging: binaries on releases page, docker, conda-forge (README)
- algorithms: antsRegistration (multi-stage, multi-metric: mutual information, cross-correlation, mean squares), SyN; corpus: itk-image-registration-framework_avants_2014 (as cited in T10 ITK entry)
- pipeline-stages: L (volume-to-volume; scan-to-scan; the CAD-as-volume case needs a voxelised CAD)
- stages: L
- data-levels: D2
- found: 2026-11-16 github clone, named in T04 / T10 leads

### elastix (and SimpleElastix, ITKElastix)
- url: https://elastix.dev; repo: https://github.com/SuperElastix/elastix; clone: clones/github.com__SuperElastix__elastix, clones/github.com__SuperElastix__SimpleElastix
- what: ITK-based toolbox for rigid and non-rigid intensity-based registration of images (medical origin; out-of-scope domain, mathematics transfers). Python access through ITKElastix (PyPI itk-elastix) and, since the SimpleElastix repository is unmaintained, through SimpleITK (README note: SimpleElastix integrated into SimpleITK).
- licence: Apache-2.0 (files: LICENSE, NOTICE in both clones); extra-terms: NOTICE not read in detail; README asks for citation of Klein et al. 2010 and others
- version-checked: elastix HEAD 3e239ae (2026-11-16); SimpleElastix HEAD 1eec022 (2023-06-15, unmaintained per README); last-activity: 2026-11-16
- language/runtime: C++ on ITK; packaging: PyPI (itk-elastix, per README), release archives
- algorithms (component directories in the clone): metrics (advanced Mattes mutual information, normalised mutual information, mean squares, normalised correlation, NCC gradient, kappa statistic, corresponding-points Euclidean distance, rigidity and bending-energy penalties, statistical-shape penalty); transforms (Euler, similarity, affine, B-spline, deformation field, spline kernel, stack transforms); optimisers not listed here. Corpus: itk-image-registration-framework_avants_2014.
- pipeline-stages: L (volume-to-volume, scan-to-scan; corresponding-points metric for landmark constraints)
- stages: L
- data-levels: D2
- found: 2026-11-16 github clone, named in task seeds

### SPAM (Software for Practical Analysis of Materials)
- url: https://pypi.org/project/spam/; repo: Grenoble university GitLab (ttk/spam; not read: that host's robots.txt names AI agents, so no request was made beyond robots.txt); clone: none
- what: Python package (C++ accelerated) for digital image and volume correlation of 3D images of deforming materials, plus labelled-image analysis tools; JOSS paper Stamati et al. 2020 (doi:10.21105/joss.02286, named by search result; not yet chased).
- licence: GPL-3.0-or-later (PyPI metadata license field, read via pypi.org JSON); Zenodo archive record 3940302 states CC-BY-4.0 for the archived release; extra-terms: source repository not read
- version-checked: PyPI 0.9.1 (upload 2026-08-13) on 2026-11-16; first-release: 2018 or earlier (earliest PyPI releases not checked); last-activity: 2026-08-13 (PyPI)
- language/runtime: Python with NumPy/SciPy, C++ extensions; packaging: PyPI
- algorithms (search summary, not verified in code): local and global (image) correlation for rigid and affine registration of sub-volumes, displacement fields, strain, particle orientation and labelled-image tools. Corpus: T04 names SPAM as a baseline in a VoxelMorph-comparison entry.
- pipeline-stages: L (volume-to-volume registration; scan-to-scan of the same object under different orientation or load)
- stated-constraints: none read
- stages: L
- data-levels: D2
- found: 2026-11-16 WebSearch "SPAM software for practical analysis of materials"; PyPI JSON; Zenodo API

### VoxelMorph
- url: https://github.com/voxelmorph/voxelmorph; clone: clones/github.com__voxelmorph__voxelmorph
- what: library for learning-based deformable image registration (neural networks that predict a deformation field); PyTorch version is in development and the stable TensorFlow version lives on a separate branch (README). Medical origin.
- licence: Apache-2.0 (file: LICENSE.md); extra-terms: pretrained-model licence not read
- version-checked: HEAD c4155e1 (2026-09-11), newest tag seen v0.3, on 2026-11-16; last-activity: 2026-09-11
- language/runtime: Python (PyTorch; TensorFlow on branch); packaging: PyPI (README)
- training-data: requires training on image pairs (unsupervised loss or segmentation labels); pretrained weights not examined
- pipeline-stages: L (volume-to-volume, non-rigid)
- stated-constraints: README warning that PyTorch interfaces may change
- stages: L
- data-levels: D2
- found: 2026-11-16 github clone, named in T04 implementations-mentioned

### ITK registration framework, SimpleITK registration (cross-reference)
- see areas/T10/sources.md entries "ITK (Insight Toolkit)" and "SimpleITK" (Apache-2.0). Registration modules (ITK v4/v5 registration framework, metrics, optimisers, transforms) are stage L, data level D2.
- stages: L; data-levels: D2; found: 2026-11-16 T10 cross-reference

### ITK Thickness3D (module now in ITK main)
- url: https://github.com/InsightSoftwareConsortium/ITK (Modules/Filtering/Thickness3D); archived remote module repo: https://github.com/InsightSoftwareConsortium/ITKThickness3D; clone: clones/github.com__InsightSoftwareConsortium__ITKThickness3D (README only; the module is in the ITK clone from T10)
- what: ITK filters for binary thinning in 3D (skeleton) and medial thickness estimation on binary volumes; the standalone remote-module repository is archived and its README states the module was ingested into ITK main.
- licence: Apache-2.0 (file: LICENSE in the remote-module clone; ITK tree is Apache-2.0 per T10); extra-terms: none found
- version-checked: remote repo HEAD 7dac1eb (2026-05-27), tag v6.0.0; ITK clone listing shows itkBinaryThinningImageFilter3D and itkMedialThicknessImageFilter3D on 2026-11-16
- language/runtime: C++ (ITK); interfaces: C++, Python through ITK wrappers
- algorithms: skeleton-based medial thickness (file names only; algorithm text not read). Corpus: T05 thickness entries (grep T05 for "thickness").
- pipeline-stages: N (wall thickness on a segmented volume); O-adjacent
- stages: N
- data-levels: D2–D3
- found: 2026-11-16 github clone, named in T10 leads

### localthickness
- url: https://pypi.org/project/localthickness/; repo: https://github.com/vedranaa/local-thickness; clone: clones/github.com__vedranaa__local-thickness
- what: Python implementation of a fast local-thickness algorithm in 2D and 3D (CVPR-W 2023 paper named in README); computes thickness and separation maps from a binary volume.
- licence: GPL-3.0 (file: LICENSE); extra-terms: none found
- version-checked: HEAD e00d654 (2023-06-15) on 2026-11-16; last-activity: 2023-06-15 (clone HEAD); PyPI package exists (README)
- language/runtime: Python (NumPy, edt per T05 entry); single module localthickness.py with demo notebooks
- algorithms: fast local thickness with optional downscaling (`scale` argument in README example); corpus: T05 entry that names the pip package.
- pipeline-stages: N (wall/feature thickness), O (porosity separation)
- stages: N, O
- data-levels: D2–D3
- found: 2026-11-16 github clone, named in T05 implementations-mentioned and T10 leads

### Open CASCADE Technology (OCCT)
- url: https://dev.opencascade.org; repo: https://github.com/Open-Cascade-SAS/OCCT; clone: clones/github.com__Open-Cascade-SAS__OCCT
- what: C++ B-rep modelling kernel with data exchange (STEP, IGES and others) and an XDE document layer that holds assembly structure, colours, and dimensions and tolerances.
- licence: LGPL-2.1 with the OCCT exception (files: LICENSE_LGPL_21.txt, OCCT_LGPL_EXCEPTION.txt); extra-terms: the exception text was not read
- version-checked: HEAD 4dbfdcc4 (2026-11-11), newest tag seen V8_0_1, on 2026-11-16; last-activity: 2026-11-11
- language/runtime: C++; build: CMake; os: Linux, Windows, macOS (not read)
- io-formats: STEP via TKDESTEP (STEPCAFControl), IGES, STL, and others (module listing only)
- algorithms/features in tree: STEPCAFControl_GDTProperty and the XCAFDimTolObjects package (dimension, geometric tolerance and datum objects read from STEP AP242 semantic PMI); projection and distance classes (BRepExtrema, GeomAPI_ProjectPointOnSurf; names not confirmed in listing), mass properties.
- pipeline-stages: N (CAD nominal geometry, point-to-face distance, PMI import); S (carrying nominal identifiers); T04 datum definitions come from PMI
- stages: N, L (CAD side)
- data-levels: D2–D4 (CAD input)
- found: 2026-11-16 github clone, named in task seeds; mayo issue about STEP PMI named in search result

### pythonocc-core
- url: https://github.com/tpaviot/pythonocc-core; clone: clones/github.com__tpaviot__pythonocc-core
- what: Python bindings (SWIG) to OCCT for modelling and data exchange.
- licence: LGPL-3.0 (file: LICENSE); extra-terms: OCCT dependency under its own licence
- version-checked: HEAD fad0406 (2026-11-03) on 2026-11-16; last-activity: 2026-11-03
- interfaces: Python library; packaging: conda-forge (project documentation, not checked here)
- pipeline-stages: N (STEP and XDE access from Python), L (CAD sampling)
- stages: N, L
- data-levels: D2–D4 (CAD input)
- found: 2026-11-16 github clone, named in task seeds

### CadQuery
- url: https://github.com/CadQuery/cadquery; clone: clones/github.com__CadQuery__cadquery
- what: Python library for scripting parametric B-rep models on OCCT (via OCP bindings), usable headless; exports STEP and other formats.
- licence: Apache-2.0 (file: LICENSE); extra-terms: none found
- version-checked: HEAD aa9f0d7 (2026-11-16), newest tag seen v2.8.0, on 2026-11-16; last-activity: 2026-11-16
- interfaces: Python library; packaging: PyPI and conda (not checked here)
- pipeline-stages: N, L (CAD construction and manipulation; no PMI reading was found in the README)
- stated-constraints: README states it is designed to be used without a GUI
- stages: N, L
- data-levels: D4 (CAD input)
- found: 2026-11-16 github clone, named in task seeds

### NIST STEP File Analyzer and Viewer (SFA)
- url: https://www.nist.gov/services-resources/software/step-file-analyzer-and-viewer; repo: https://github.com/usnistgov/SFA; clone: clones/github.com__usnistgov__SFA
- what: Tcl application that reads an ISO 10303-21 STEP file (AP242, AP203, AP214, AP209, AP238 and others), writes a spreadsheet of all entities, reports semantic and graphic PMI and validation properties against CAx-IF recommended practices, and shows a viewer of parts, assemblies, PMI, tessellated geometry and point clouds. Corpus: step-file-analyzer_lipman_2017 and qif-pmi-report-software_lipman_2019 (P0-03).
- licence: none stated in the repository (no licence file; README links the NIST disclaimer page and the sources are a US government work: copyright status not stated in the repo; not recorded as PD here); extra-terms: bundled third-party tools (IFCsvr, stp2x3d) per source/README.md, not read further
- version-checked: HEAD 1236017 (2026-11-02), release file SFA-5.54 in Release/ on 2026-11-16; last-activity: 2026-11-02
- language/runtime: Tcl built with freewrap (source/README.md); spreadsheets written through Excel automation (CAWT) according to the source description; user-built version needs the NIST binary installed first
- os: Windows executable; other platforms not stated in the files read
- io-formats: reads STEP Part 21, AP242 XML (.stpx), STL; writes spreadsheets, CSV, HTML viewer files
- pipeline-stages: S (reading PMI and validation properties from the nominal model), N (PMI semantic content as a checklist of characteristics)
- stated-constraints: version-locked freewrap 6.51 for building (source/README.md)
- stages: N, S
- data-levels: D4 (CAD input)
- found: 2026-11-16 github clone, named in P0-03 digest

### STEPcode
- url: https://github.com/stepcode/stepcode; clone: clones/github.com__stepcode__stepcode
- what: reads ISO 10303-11 EXPRESS schemas and generates C++ (experimental Python) code that reads and writes Part 21 files for that schema (README).
- licence: BSD-3-Clause (file: COPYING, "collective work"; some portions not copyrightable in some jurisdictions per file); extra-terms: see COPYING
- version-checked: HEAD 24783b4 (2026-09-28), newest tag seen v0.8.2, on 2026-11-16; last-activity: 2026-09-28
- interfaces: code generator and C++ library
- pipeline-stages: S/N (building a STEP AP242 reader/writer from the EXPRESS schema)
- stages: N, S
- data-levels: D4 (CAD input)
- found: 2026-11-16 github clone, named in task seeds

### lib3mf
- url: https://github.com/3MFConsortium/lib3mf; clone: clones/github.com__3MFConsortium__lib3mf
- what: C++ reference implementation of the 3D Manufacturing Format with reading, writing, conversion and validation; language bindings via an API generator (README states a multi-language API).
- licence: BSD-2-Clause (file: LICENSE; binary and source redistribution clauses; copyright 3MF Consortium 2019); extra-terms: none found
- version-checked: HEAD bfb5df0 (2026-03-02), newest tag seen v2.5.0-alpha, on 2026-11-16; last-activity: 2026-03-02
- os: Windows, Linux, macOS (README)
- pipeline-stages: S/N (3MF as a tessellated nominal and result container; P0-03 names 3MF as an input)
- stages: N, S
- data-levels: D4
- found: 2026-11-16 github clone, named in P0-03 implementations-mentioned

### FreeCAD and the FreeCAD-GDT workbench
- url: https://www.freecad.org; repos: https://github.com/FreeCAD/FreeCAD, https://github.com/juanvanyo/FreeCAD-GDT; clones: clones/github.com__FreeCAD__FreeCAD, clones/github.com__juanvanyo__FreeCAD-GDT
- what: FreeCAD is a parametric CAD application on OCCT with STEP import/export; the third-party GDT workbench adds GD&T labels to 3D parts following ISO 16792 (README). The workbench annotates; it does not evaluate a measurement.
- licence: FreeCAD LGPL-2.1 (file: LICENSE); FreeCAD-GDT LGPL-2.1 (file: LICENSE); extra-terms: none found
- version-checked: FreeCAD HEAD 9fc061f (2026-11-16), tag weekly-2026.11.11; GDT workbench HEAD 841518c (2024-07-23); last-activity (workbench): 2024-07-23
- language/runtime: C++/Python; GDT workbench Python
- pipeline-stages: N (authoring of GD&T on CAD; creating a nominal with annotations)
- stages: N
- data-levels: D4 (CAD input)
- found: 2026-11-16 WebSearch "open source GD&T point cloud STEP PMI" (workbench); github clone

### Mayo
- url: https://github.com/fougue/mayo; clone: clones/github.com__fougue__mayo
- what: Qt desktop 3D viewer and converter on OCCT; reads STEP (AP203, 214, 242), IGES, STL and others and exports to several formats (README table). Issue discussion about reading GD&T from STEP AP242 was named in a search result and not read.
- licence: BSD-2-Clause (file: LICENSE.txt, Fougue SAS 2016); extra-terms: none found
- version-checked: HEAD 265eb5b (2026-10-26), newest tag seen v0.10.0, on 2026-11-16; last-activity: 2026-10-26
- pipeline-stages: N (CAD viewing and conversion)
- stages: N
- data-levels: D4 (CAD input)
- found: 2026-11-16 WebSearch; github clone

### QIF bindings and samples (qif-community)
- url: https://qifstandards.org; repo: https://github.com/QualityInformationFramework/qif-community; clone: clones/github.com__QualityInformationFramework__qif-community
- what: source-code bindings (C++ via CodeSynthesis and via a second generator, C#, Python) to read and write QIF 3.0 plus sample instance files (Plans, Results, Resources, Rules, NIST models converted to QIF). Corpus: P0-03 and P0-05 QIF entries.
- licence: BSL-1.0 (file: LICENSE.md); extra-terms: bindings/CPP-CodeSynthesis has its own License.md (not read)
- version-checked: HEAD 64268c1 (2026-03-20) on 2026-11-16; last-activity: 2026-03-20
- io-formats: QIF 3.0 XML; the standard text and schema are outside this repository
- pipeline-stages: S (QIF Results/Plans writing and reading; nominal MBD with PMI), N (PMI)
- stated-constraints: QIF 3.0 only; older versions in _legacy
- stages: N, S
- data-levels: D4
- found: 2026-11-16 local clone, named in P0-03

### qif-validation-tools
- url: https://github.com/QualityInformationFramework/qif-validation-tools; clone: clones/github.com__QualityInformationFramework__qif-validation-tools
- what: XSLT checks beyond the QIF XSD, a schema-validation app and an XSLT-check app for QIF instance files.
- licence: BSL-1.0 (file: LICENSE.md); extra-terms: README: the QIF 3.0 XSLT checks are copyright DMSC 2018; the tools and new checks are copyright Capvidia, Metrosage and contributors 2018-2020
- version-checked: HEAD 39843e5 (2021-08-16), tag v1.0, on 2026-11-16; last-activity: 2021-08-16
- pipeline-stages: S (validation of result files)
- stages: S
- data-levels: all (record layer)
- found: 2026-11-16 github clone, named in P0-03

### qif-brep2mesh
- url: https://github.com/QualityInformationFramework/qif-brep2mesh; clone: clones/github.com__QualityInformationFramework__qif-brep2mesh
- what: Python command-line tool that tessellates the B-rep of a QIF MBD document and writes mesh QIF, VTK, PLY or OBJ.
- licence: MIT (file: LICENSE, Digital Manufacturing Standards Consortium 2026); extra-terms: none found
- version-checked: HEAD 6fc1df8 (2026-09-30), tag v0.1, on 2026-11-16; last-activity: 2026-09-30
- language/runtime: Python 3.10–3.13 (README; depends on the `triangle` package)
- pipeline-stages: N (tessellated nominal from B-rep)
- stages: N
- data-levels: D4
- found: 2026-11-16 github clone, named in P0-03 implementations-mentioned

### surfalize
- url: https://github.com/fredericjs/surfalize; clone: clones/github.com__fredericjs__surfalize
- what: Python library for surface-texture analysis: field parameters of ISO 25178-2 (README: aims to implement all), Gaussian low-, high- and band-pass filtering, levelling, filling of non-measured points, feature (motif) analysis with Wolf pruning per ISO 25178-3.
- licence: GPL-3.0 (file: LICENSE); extra-terms: none found
- version-checked: HEAD 565bf8e (2026-10-23), tag v0.19.2, on 2026-11-16; last-activity: 2026-10-23
- language/runtime: Python (NumPy/SciPy); interfaces: library
- algorithms: Gaussian filtering with cutoffs in micrometres (README); ISO 16610 profile filters are not named in the README lines read; areal surface input from optical/stylus instruments, not a CT surface.
- pipeline-stages: N (roughness and waviness separation filters; surface texture of a height map)
- stages: N
- data-levels: D4 (needs a height map or a surface resampled to one)
- found: 2026-11-16 github clone, discovery by task (ISO 16610 filter implementations)

### GUM Tree Calculator (GTC)
- url: https://gtc.readthedocs.io; repo: https://github.com/MSLNZ/GTC; clone: clones/github.com__MSLNZ__GTC
- what: Python package of uncertain numbers: propagation by the GUM law of propagation of uncertainty, with correlation handling, Welch-Satterthwaite degrees of freedom, type-A and type-B evaluation and an uncertainty budget (README; Measurement Standards Laboratory of New Zealand).
- licence: MIT (file: LICENSE, MSL 2024); extra-terms: none found
- version-checked: HEAD 1c165fc (2024-06-24), tag v1.5.1, on 2026-11-16; last-activity: 2024-06-24
- language/runtime: Python; packaging: PyPI (README badge)
- algorithms: first-order GUM propagation, degrees of freedom; Monte Carlo is not stated in the README lines read. Corpus: P0-06 GUM entries (JCGM 100).
- pipeline-stages: Q (analytical propagation)
- stages: Q
- data-levels: all (any scalar measurand)
- found: 2026-11-16 github clone, named in task seeds

### uncertainties (Python)
- url: https://uncertainties.readthedocs.io; repo: https://github.com/lmfit/uncertainties; clone: clones/github.com__lmfit__uncertainties
- what: Python package for first-order propagation of standard deviations through calculations with correlated variables (automatic differentiation); no GUM-specific budget.
- licence: BSD-3-Clause (file: LICENSE.txt, Eric O. Lebigot 2010-2020 and contributors); extra-terms: none found
- version-checked: HEAD 5aa9163 (2026-11-16), newest tag seen 3.2.4, on 2026-11-16; last-activity: 2026-11-16
- pipeline-stages: Q (analytical propagation, linear)
- stages: Q
- data-levels: all
- found: 2026-11-16 github clone, named in task seeds

### PyDynamic
- url: https://pydynamic.readthedocs.io; repo: https://github.com/PTB-M4D/PyDynamic; clone: clones/github.com__PTB-M4D__PyDynamic
- what: PTB Python package for uncertainty propagation in dynamic measurements (digital filters, DFT, deconvolution, Monte Carlo); fitted to time-series and calibration of sensors rather than geometry.
- licence: LGPL-3.0 (file: licence.txt; PyPI classifier LGPLv3+); extra-terms: none found
- version-checked: HEAD 8d3e241 (2026-02-09), tag v2.5.1, on 2026-11-16; last-activity: 2026-02-09
- pipeline-stages: Q (propagation through filters and linear systems; relevance to CT reconstruction filters is not claimed by the sources read)
- stages: Q
- data-levels: D0–D1 (signals)
- found: 2026-11-16 github clone, named in task seeds (PTB tools)

### EUCoM open software (spreadsheets, Zenodo)
- url: https://zenodo.org/records/6563175; clone: none; data/eucom-opens-software/open-software.zip (9.2 MB, listing read with unzip -l and two readme files; spreadsheets not opened); data set: doi:10.5281/zenodo.6563144 (97.9 MB, not downloaded)
- what: Excel workbooks from the EMPIR EUCoM project: Method A templates for workpieces (connecting rod, hyperbolic paraboloid, involute artefacts, freeform parts), Method B1 CMM-model workbooks (approximate models of scale and squareness, probe qualification, spatially correlated location, rotation and probing effects; sensitivity matrices for weighted least-squares plane and cylinder fits; hyperboloid cases), Method B2 workbooks (connecting rod, freeform part). Readme files credit A. B. Forbes (NPL), design NPL/DS/18/8838.
- licence: CC-BY-NC-3.0 (Zenodo record metadata; software workbooks) and CC-BY-NC-ND-3.0 for the data set record; extra-terms: non-commercial clause recorded, not a ground for exclusion (task rule)
- version-checked: Zenodo records dated 2021-11-30; files dated 2022-05-13 on 2026-11-16
- language/runtime: Excel workbooks (macros not examined); interfaces: spreadsheet
- algorithms: variance matrices of n^T x due to named CMM influence factors; sensitivity of fitted plane and cylinder parameters to those components (per readmes). Corpus: T01 entry that names the records; T05 entries on task-specific uncertainty for fitting.
- pipeline-stages: Q (analytical propagation through feature fitting, CMM virtual models)
- stated-constraints: CMM-specific error models; CT-specific models not present in the listing
- stages: Q, N
- data-levels: D4 (point data from a measurement system)
- found: 2026-11-16 Zenodo API, named in the task and T01

### DCC XSD (xsd-dcc)
- url: https://ptb.de/dcc; repo: https://gitlab.com/ptb/dcc/xsd-dcc; clone: clones/gitlab.com__ptb__dcc__xsd-dcc
- what: XML Schema Definition of the PTB Digital Calibration Certificate with documentation and examples; scripts folder holds version-adjustment utilities.
- licence: LGPL-3.0 (file: COPYING.LESSER; README states XSD licensed by PTB under LGPL v3); extra-terms: liability notice in README
- version-checked: HEAD 0e095d2 (2026-09-09); schema version attribute "1.0" in dcc.xsd (release number not read), on 2026-11-16; last-activity: 2026-09-23 (GitLab group listing)
- io-formats: XML (DCC)
- pipeline-stages: S (calibration certificates for the CT system, artefacts and reference standards, referenced from a result record)
- stages: S
- data-levels: all (record layer)
- found: 2026-11-16 local clone, named in P0-12

### GEMIMEG tool (desktop)
- url: https://ptb.gitlab.io/dcc/gemimeg-tool; repo: https://gitlab.com/ptb/dcc/gemimeg-tool-desktop; clone: clones/gitlab.com__ptb__dcc__gemimeg-tool-desktop
- what: Electron wrapper (v1.5.2) of the GEMIMEG tool, a GUI for creating and reading DCC documents. The wrapped web application is a git submodule on a PTB-internal host and is not part of the public clone (the .gitmodules URL embeds credentials: not recorded).
- licence: EUPL-1.2 (file: LICENSE.md; package.json states EUPL-1.2); extra-terms: submodule source not available publicly from this repository
- version-checked: HEAD c86f0e8 (2026-10-26), package version 1.5.2, on 2026-11-16; last-activity: 2026-10-26
- language/runtime: Node 24, TypeScript, Electron (README); lock file: package-lock.json, mise.toml pins tool versions
- packaging: release downloads on GitLab (README)
- pipeline-stages: S (DCC authoring)
- stages: S
- data-levels: all (record layer)
- found: 2026-11-16 gitlab clone, named in P0-12 implementations-mentioned

### DCC ontology and SI Digital Framework data (ontology-dcc, SI_Digital_Framework)
- url: https://gitlab.com/ptb/dcc/ontology-dcc; https://github.com/TheBIPM/SI_Digital_Framework; clones: clones/gitlab.com__ptb__dcc__ontology-dcc, clones/github.com__TheBIPM__SI_Digital_Framework
- what: OWL ontology (Turtle) derived from the DCC schema with generated documentation (WIDOCO) and a Dockerfile; BIPM repository of SI Reference Point documents and Turtle knowledge graphs (quantities, KCDB service categories) for machine-readable units.
- licence: ontology-dcc CC-BY-4.0 (file: LICENSE); SI_Digital_Framework CC-BY-3.0-IGO (file: LICENCE); extra-terms: none found
- version-checked: ontology-dcc HEAD 2d35006 (2026-09-23); SI_Digital_Framework HEAD 9fbe531 (2026-06-11), on 2026-11-16; last-activity: 2026-11-04 (ontology group listing); 2026-06-11
- io-formats: RDF/Turtle, OWL
- pipeline-stages: S (unit and quantity identifiers for results)
- stages: S
- data-levels: all
- found: 2026-11-16 local clones, named in P0-12

### Eclipse BaSyx Python SDK (AAS)
- url: https://github.com/eclipse-basyx/basyx-python-sdk; clone: clones/github.com__eclipse-basyx__basyx-python-sdk
- what: Python implementation of the Asset Administration Shell metamodel with JSON/XML (de)serialisation, a server and storage backends (README; the metamodel specification itself is in the cloned aas-specs-metamodel repository from Phase 0).
- licence: MIT (file: LICENSE, Eclipse BaSyx Authors 2019-2026); extra-terms: NOTICE file present (not read)
- version-checked: HEAD a846219 (2026-10-02), tag 2.2.0, on 2026-11-16; last-activity: 2026-10-02
- packaging: PyPI and conda-forge (README badges)
- pipeline-stages: S (results as AAS submodel, e.g. the machining submodel named in P0-05)
- stages: S
- data-levels: all (record layer)
- found: 2026-11-16 github clone, named in P0-05

### prov (W3C PROV for Python)
- url: https://prov.readthedocs.io; repo: https://github.com/trungdong/prov; clone: clones/github.com__trungdong__prov
- what: Python implementation of the W3C PROV data model with import and export in PROV-N, PROV-JSON, PROV-JSON-LD, PROV-XML and PROV-O (RDF).
- licence: MIT (file: LICENSE, Huynh 2018-2026, University of Southampton 2014-2017); extra-terms: none
- version-checked: HEAD 6b432ed (2026-11-14), tag v0.5.5, on 2026-11-16; last-activity: 2026-11-14
- language/runtime: Python 3.11+ (README); packaging: PyPI
- pipeline-stages: S (provenance of processing steps)
- stages: S
- data-levels: all
- found: 2026-11-16 github clone, named in P0-11/P0-12 concepts

### ro-crate-py
- url: https://github.com/ResearchObject/ro-crate-py; clone: clones/github.com__ResearchObject__ro-crate-py
- what: Python library to create and read Research Object Crates (RO-Crate 1.2 and 1.3 per README), i.e. a JSON-LD metadata file describing a directory of data files and their provenance.
- licence: Apache-2.0 (file: LICENSE); extra-terms: none found
- version-checked: HEAD e8696f5 (2026-10-14), tag 0.16.0, on 2026-11-16; last-activity: 2026-10-14
- language/runtime: Python 3.9+; packaging: PyPI (rocrate)
- pipeline-stages: S (packaging of volume, CAD, config and results with metadata)
- stages: S
- data-levels: all
- found: 2026-11-16 github clone, named in P0-11

### in-toto
- url: https://in-toto.io; repo: https://github.com/in-toto/in-toto; clone: clones/github.com__in-toto__in-toto
- what: framework for signed supply-chain metadata: a layout lists steps and authorised functionaries; each step produces signed link metadata with hashes of materials and products; verification checks the chain (README).
- licence: Apache-2.0 (file: LICENSE, New York University 2018); extra-terms: none found
- version-checked: HEAD e352b43 (2026-08-27), tag v3.1.0, on 2026-11-16; last-activity: 2026-08-27
- language/runtime: Python; packaging: PyPI
- pipeline-stages: S (tamper-evident record of pipeline steps and the files each consumed and produced); not designed for measurement records
- stages: S
- data-levels: all
- found: 2026-11-16 github clone, named in P0-11

### scan2cad-deviation
- url: https://github.com/rebcervasio/scan2cad-deviation; clone: clones/github.com__rebcervasio__scan2cad-deviation
- what: small Gradio demo that aligns an as-built point cloud to a CAD mesh by an SVD-based ICP, computes per-point distances, and simulates batch SPC across a production run; mesh and point-cloud files only (STL/OBJ, PLY/XYZ per README).
- licence: none (all rights reserved); no licence file; README only read
- version-checked: HEAD 1863654 (2026-07-04) on 2026-11-16; last-activity: 2026-07-04
- pipeline-stages: L, N (point-to-mesh deviation; demonstration scale)
- stated-constraints: not open source (no licence)
- stages: L, N
- data-levels: D4
- found: 2026-11-16 WebSearch "open source scan-to-CAD deviation"

### StepParser
- url: https://github.com/MinimalWindowsDev/StepParser; clone: clones/github.com__MinimalWindowsDev__StepParser
- what: C# command-line parser for ISO 10303-21 STEP files; lexer, recursive-descent parser, and an AP242 entity catalogue of about 600 types (README) used to classify PMI, GD&T, datums, shape aspects; JSON or text output; bulk sweep mode. The README claim of coverage was not tested.
- licence: GPL-3.0 (file: LICENSE); extra-terms: none found
- version-checked: HEAD a386350 (2026-08-01) on 2026-11-16; last-activity: 2026-08-01; the repository contains an AI-assistant instruction file (CLAUDE.md), not read
- language/runtime: C# (.NET; solution file StepParser.slnx; build via dotnet)
- io-formats: reads STEP Part 21 text; writes JSON/text
- pipeline-stages: N, S (extraction of PMI and GD&T from nominal STEP files)
- stated-constraints: clear-text STEP only
- stages: N, S
- data-levels: D4 (CAD input)
- found: 2026-11-16 WebSearch "open source library read STEP AP242 semantic PMI"
