# T10 — software entries (imaging side, stages B–K, O)

Entries follow § 8.3 plus `stages:` and `data-levels:` (track rule). Facts are taken from the local clone (README, licence file, build files, source headers) read on the date in `version-checked`.
Algorithm slugs refer to entries in areas/T0*/sources.md and areas/P0-*/sources.md; "no corpus slug" means the algorithm is implemented but no source entry documents it yet.

### ASTRA Toolbox
- url: https://www.astra-toolbox.com/; repo: https://github.com/astra-toolbox/astra-toolbox; clone: clones/github.com__astra-toolbox__astra-toolbox
- what: GPU primitives (forward and back projection) for 2D parallel/fan and 3D parallel/cone-beam tomography with flexible (vector) source/detector positioning, plus a set of reconstruction algorithms, called from Python or MATLAB. Authors: imec Vision Lab (University of Antwerp) and CWI Amsterdam.
- licence: GPL-3.0 (file: COPYING; source headers state "Open Source under GPLv3" and imec Vision Lab / CWI copyright); extra-terms: none found; third-party licence files under matlab/algorithms/plot_geom (parseargs, stlTools)
- version-checked: v2.5.0 (NEWS dated 2026-06-17), HEAD 20d1cfa on 2026-11-13; first-release: first commit 2013; last-activity: 2026-11-11
- language/runtime: C++/CUDA core, Cython Python bindings, MATLAB/Octave MEX; build: autotools (build/linux), Visual Studio on Windows, pip/conda packages; needs automake, libtool, g++ 7+, CUDA 11+ for source build
- interfaces: library (Python 3.9–3.13, MATLAB R2012a+, Octave); plugin mechanism for Python algorithms; DLPack interop
- os: Linux, Windows (conda and zip), macOS and Linux-ARM via conda-forge (CPU-only builds); hardware: NVIDIA CUDA for GPU and for all 3D algorithms; CPU-only builds do 2D only; ROCm/HIP stated experimental in 2.5.0
- dependencies-of-note: CUDA toolkit; Cython, scipy for the Python build
- packaging: conda (channel astra-toolbox, conda-forge), PyPI (`astra-toolbox`; Linux and Windows wheels, one CUDA version), source zip
- reproducibility: tagged releases; no lock file in repo; GPU floating-point results depend on CUDA/GPU (no statement of bitwise reproducibility)
- io-formats: in-memory arrays (NumPy, DLPack); no file I/O of CT formats
- algorithms: 2D FBP and 3D FDK; SIRT, SART, ART, CGLS, EM; DART mask/smoothing helpers (discrete tomography); projectors: line, strip, linear, distance-driven, blob kernels (2D), ray-driven 3D cone/parallel; vector geometries and cone-cylindrical geometry. Corpus: astra-toolbox-fast-flexible_vanaarle_2016 (P0-04); no corpus slug for FDK, SIRT, CGLS themselves.
- training-data: none
- pipeline-stages: D (reconstruction primitives); C only as geometry input (no calibration routines in the toolbox); used as backend by tomosipo, CIL (plugin), tomopy, noise2inverse (see their entries)
- stated-constraints: README states 2D parallel and fan, 3D parallel and cone beam; 2D algorithms only in CPU-only builds
- stages: D
- data-levels: D0–D1
- found: 2026-11-13 clone of github repo (named in P0-04 / P0-08 digests)

### TIGRE
- url: https://cern.github.io/TIGRE/; repo: https://github.com/CERN/TIGRE; clone: clones/github.com__CERN__TIGRE
- what: Tomographic Iterative GPU-based Reconstruction toolbox: MATLAB and Python libraries with CUDA projectors and a large set of FDK and iterative algorithms for arbitrary geometries (geometry parameters per projection). Authors: Biguri, Dosanjh, Hancock, Soleimani and contributors (University of Bath, CERN).
- licence: BSD-3-Clause (file: LICENSE.txt, "University of Bath and CERN" copyright 2015); extra-terms: README states the authors must be cited; third-party files carry their own licence files (e.g. MATLAB/Algorithms/license_FDK.txt, BSD, Dirk-Jan Kroon; readMHD, arrow3d, Inpaint_nans, ReadXim)
- version-checked: v3.2.0 (tag), HEAD f93189f on 2026-11-13; first-release: first commit 2015; last-activity: 2026-11-13
- language/runtime: C++/CUDA with MATLAB MEX and Python (Cython) bindings; build: compiled on the user's machine (CUDA toolkit and C++ compiler); prebuilt Linux wheels attached to GitHub releases
- interfaces: library (Python, MATLAB); demos folders
- os: Linux, Windows, macOS stated in install pages (not read); hardware: NVIDIA CUDA, multi-GPU supported
- dependencies-of-note: CUDA toolkit; README warns `pip install tigre` from PyPI installs an unrelated package
- packaging: not on PyPI (README); install from GitHub source or release wheels (Linux)
- reproducibility: release tags and wheels; no lock file seen; GPU results depend on hardware and CUDA version
- io-formats: loaders for Nikon, Varian (XIM) and Philips (DICOM) scanner data, MHD; in-memory arrays otherwise
- algorithms: FDK/FBP with filters and Parker weights; SART, OS-SART, SIRT; ASD-POCS family (ASD-POCS, OS-ASD-POCS, B-ASD-POCS-beta, PCSD, AwPCSD, Aw-ASD-POCS); Krylov (CGLS, LSQR, hybrid LSQR, LSMR, IRN-TV-CGLS, AB/BA-GMRES); MLEM; FISTA, SART-TV; TV denoising (GD TV, AwTV, proximal); PICCS; Siddon and interpolated ray projectors, voxel-driven backprojector. Corpus: tigre-v3-iterative-toolbox_biguri_2025 (P0-04), asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008 (T03/T07 area), gradient-trajectory-optimisation-sparse-view-cbct_schneider_2026.
- training-data: none
- pipeline-stages: D; F (3D TV denoising); image-quality metrics provided
- stated-constraints: README states cone beam, parallel beam, tomosynthesis, C-arm geometries; "still under development"
- stages: D, F
- data-levels: D0–D1 (TV denoising also D2)
- found: 2026-11-13 clone of github repo (named in P0-04 digest)

### RTK (Reconstruction Toolkit)
- url: https://www.openrtk.org; repo: https://github.com/SimonRit/RTK (README links RTKConsortium/RTK); clone: clones/github.com__SimonRit__RTK
- what: ITK-based C++ library and about 60 command-line applications for circular cone-beam CT: geometry files, projection-domain filters, FDK, iterative and 4D reconstruction, spectral reconstruction and phantom drawing. RTK Consortium (CREATIS and partners).
- licence: Apache-2.0 (file: LICENSE.TXT; COPYRIGHT.TXT, ORGANIZATION.TXT present); extra-terms: none found
- version-checked: v2.7.0 (pyproject 2.7.0.post1), HEAD fbcc7d10 on 2026-11-13; first-release: first commit 2010; last-activity: 2026-10-09
- language/runtime: C++ (ITK module), CUDA optional, Python wrapping via ITK; build: CMake 3.16.3+, as ITK remote module or standalone with ITK_DIR
- interfaces: library (C++, Python `itk-rtk`), CLI applications (rtkfdk, rtksart, rtkconjugategradient, rtkadmmtotalvariation, ...), geometry tools (rtkshowgeometry, rtksimulatedgeometry, scanner-specific geometry converters)
- os: Windows, Linux, macOS (classifiers); hardware: CUDA optional (RTK_USE_CUDA; prebuilt CUDA 12.4 wheels for Windows and Linux)
- dependencies-of-note: ITK; ITKCudaCommon for CUDA builds
- packaging: PyPI (`itk-rtk`, `itk-rtk-cuda124`), build from source; CI artefacts
- reproducibility: tagged releases; wheels per release; no lock file in repo
- io-formats: ITK image formats (MHA, MHD, NIfTI, TIFF etc. through ITK), scanner geometry readers for several radiotherapy/imaging systems (Elekta, Varian, IBA, Xrad, Digisens, Imagx, Bioscan); RTK geometry XML
- algorithms: FDK (Feldkamp-David-Kress) with Parker short-scan weights, ramp filter windows; SART, OSEM, conjugate gradient, ADMM with TV or wavelets, iterative FDK, 4D FDK/ROOSTER; spectral decomposition; projection-side filters: gain (flat/dark) correction, lag correction, scatter-glare correction, Boellaard scatter correction, I0 estimation, collimation masking. Corpus: rtk-3d-circular-geometry_rtk_2026 (P0-04, geometry convention); detector-lag-forward-bias-a-si-flat-panel_starman_2012 (T08, lag topic); asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008 (TV regularisation topic).
- training-data: none
- pipeline-stages: B (gain, lag, scatter/glare, I0 filters); D; C only as geometry description (no estimator listed among applications)
- stated-constraints: README/pyproject describe circular cone-beam CT
- stages: B, D
- data-levels: D0–D1
- found: 2026-11-13 clone of github repo (named in P0-04 / P0-08 digests)

### CIL (Core Imaging Library)
- url: https://tomographicimaging.github.io/CIL; repo: https://github.com/TomographicImaging/CIL; clone: clones/github.com__tomographicimaging__CIL
- what: Python framework (CCPi collaboration, UKRI-STFC, University of Manchester and many institutions) for tomographic reconstruction with data containers carrying acquisition geometry, pre-processors, operators, functions and optimisation algorithms for variational reconstruction; backends are plugins.
- licence: Apache-2.0 (file: LICENSE; NOTICE.txt lists copyright holders); extra-terms: NOTICE.txt only; plugin files carry Apache headers, but the ASTRA plugin imports ASTRA (GPL-3.0, see its entry), as the corpus entry for the CIL paper also notes
- version-checked: v26.0.0 (tag), HEAD b39f9579 on 2026-11-13; first-release: first commit 2018; last-activity: 2026-10-23
- language/runtime: Python with a C/C++ acceleration library (cilacc); build: CMake plus conda recipes
- interfaces: library (Python); GUI/Jupyter demos in separate repository CIL-Demos
- os: stated via conda packages (Linux, Windows; macOS CPU-only per README, not re-checked); hardware: GPU through ASTRA/TIGRE plugins (CUDA), CPU otherwise
- dependencies-of-note: ASTRA and/or TIGRE for projectors; ccpi-regularisation toolkit plugin
- packaging: conda (channels conda-forge, ccpi); environment YAML files for demos
- reproducibility: versioned releases and conda environment files; no lock files seen
- io-formats: NeXus (read, write), Nikon (.xtekct), ZEISS, TIFF, raw writer
- algorithms: FBP (via ASTRA or TIGRE); algorithms CGLS, SIRT, LSQR, GD, FISTA, APGD, PDHG, SPDHG, PD3O, ADMM; functions TV, L1, L2, Huber, KL, indicator box; processors: Normaliser, FluxNormaliser, TransmissionAbsorptionConverter, centre-of-rotation correctors (image-sharpness, cross-correlation), laminography geometry corrector, RingRemover, Paganin phase processor, Binner, Slicer, Padder, Masker. Corpus: core-imaging-library-python-framework-tomography_jorgensen_2021 (T07/T08 area); asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008 (TV minimisation topic).
- training-data: none
- pipeline-stages: B (normalisation, log transform, ring remover); C (centre-of-rotation and laminography-geometry correctors only); D
- stated-constraints: README describes emphasis on challenging datasets (non-standard geometry, limited data, noise)
- stages: B, C, D
- data-levels: D0–D1
- found: 2026-11-13 clone (named in T-track entry implementations-mentioned)

### tomopy
- url: https://tomopy.readthedocs.io; repo: https://github.com/tomopy/tomopy; clone: clones/github.com__tomopy__tomopy
- what: Python toolbox from Argonne National Laboratory (Gürsoy et al.) for parallel-beam (synchrotron-oriented) tomography: normalisation, stripe/ring removal, centre finding, phase retrieval, and reconstruction with native C algorithms and an ASTRA wrapper.
- licence: BSD-style custom licence (file: LICENSE.txt; UChicago Argonne, LLC; three-clause BSD terms plus a notice that modified derivative works should be clearly marked to distinguish them from the ANL version); SPDX not stated in the file (closest BSD-3-Clause with added notice); extra-terms: that marking clause
- version-checked: 1.15.3 (tag), HEAD 3377fed on 2026-11-13; first-release: first commit 2013; last-activity: 2025-10-03
- language/runtime: Python with C/C++ extensions (OpenMP, FFT libs); build: CMake/scikit-build style (pyproject, cmake dir), conda recipe
- interfaces: library (Python)
- os: not read in detail; hardware: CPU multi-core primarily; GPU through ASTRA wrapper
- dependencies-of-note: NumPy, SciPy, scikit-image, pywavelets, optional ASTRA
- packaging: conda-forge, PyPI (not re-checked here)
- reproducibility: tagged releases; no lock files; environments under envs/
- io-formats: arrays in memory; reads through dxchange (separate package, not checked)
- algorithms: recon: art, bart, fbp, gridrec, mlem, osem-type (ospml_hybrid, ospml_quad), pml_hybrid, pml_quad, sirt, tv, grad, tikh, plus ASTRA algorithms; centre finding (find_center, Vo, phase correlation); stripe removal (Fourier-wavelet, Titarenko, smoothing filter, sorting, filtering, fitting, large/dead stripe, "remove_all_stripe" combination, interpolation, stripe detection 3D); normalisation (flat/dark, ROI, background, normalise_nf), minus_log; alignment (sequential, joint), detector-distortion correction; Paganin phase retrieval. Corpus: ring-artifact-removal-scintillator-variations_vagberg_2017, ring-artifacts-stripe-classification-median-sinogram_zou_2025, sparsity-ring-artifact-elimination-ct_selim_2022 (ring topic; no corpus slug names tomopy's specific stripe methods); scientific-data-exchange-hdf5_decarlo_2014 (P0-04, data exchange).
- training-data: none
- pipeline-stages: B, C (centre of rotation, projection alignment), D
- stated-constraints: geometry in the standard API is parallel beam (cone-beam only through ASTRA wrapper); sinogram-order conventions
- stages: B, C, D
- data-levels: D0–D1
- found: 2026-11-13 clone (listed in CIL paper entry)

### tomosipo
- url: -; repo: https://github.com/ahendriksen/tomosipo; clone: clones/github.com__ahendriksen__tomosipo
- what: Python layer over ASTRA that represents acquisition and volume geometries as composable objects and exposes projection operators on NumPy, PyTorch, CuPy and ODL arrays. Authors: Hendriksen et al. (CWI).
- licence: GPL-3.0-only (file: LICENSE; pyproject license-files); extra-terms: none found
- version-checked: v0.7.0 (tag), HEAD 9a286da on 2026-11-13; first-release: first commit 2018; last-activity: 2026-07-27
- language/runtime: Python >= 3.10; build: setuptools
- interfaces: library (Python); Qt viewer module, SVG rendering of geometries
- os: as ASTRA; hardware: CUDA via ASTRA
- dependencies-of-note: ASTRA (GPL-3.0); optional PyTorch, CuPy, ODL
- packaging: PyPI and conda (as in project metadata; not re-checked)
- reproducibility: tagged releases; no lock files
- io-formats: arrays only
- algorithms: forward/back projection operators; geometry composition (parallel, cone, vector geometries, volume vectors); FDK and iterative algorithms live in the companion ts_algorithms package (not surveyed). Corpus: tomosipo-3d-tomography-python_hendriksen_2021 (P0-04).
- training-data: none
- pipeline-stages: D (operators and geometry description); C (geometry input)
- stated-constraints: depends on ASTRA's geometry model (moving volume converted to projection vectors)
- stages: C, D
- data-levels: D0–D1
- found: 2026-11-13 clone (P0-04 hand-off)

### CTSimU toolbox (ctsimu, Python)
- url: https://bamresearch.github.io/ctsimu-toolbox; repo: https://github.com/BAMresearch/ctsimu-toolbox; clone: clones/github.com__BAMresearch__ctsimu-toolbox; companion: https://github.com/BAMresearch/ctsimu-scenarios (clone: clones/github.com__BAMresearch__ctsimu-scenarios)
- what: Python modules from BAM for the CTSimU simulation intercomparison: reading CTSimU scenario/metadata files, geometry handling, an image processing pipeline (flat-field, binning, noise, smoothing, transforms) and evaluation routines (MTF, noise, test-specific evaluation scripts 2D_DW/FB/HS/SW/WE and a twin test); creates reconstruction configuration files from metadata.
- licence: Apache-2.0 (file: LICENSE); extra-terms: none found; the iSRb routine is credited in-source to a named co-author's tool
- version-checked: v1.7.0 (pyproject 1.7.0), HEAD d90ccb7 on 2026-11-13; first-release: first commit 2021; last-activity: 2025-06-11
- language/runtime: Python >= 3.9; build: setuptools
- interfaces: library (Python), CLI toolbox commands driven by metadata JSON
- os: platform independent (pure Python; NumPy/SciPy); hardware: CPU
- dependencies-of-note: NumPy, SciPy
- packaging: PyPI (`ctsimu`)
- reproducibility: tagged releases; scenario files are the versioned reproducible input description
- io-formats: TIFF (own tiffy reader/writer), RAW, JSON scenario and metadata files, CSV for MTF; reconstruction configuration output for two third-party reconstruction packages (named as targets only)
- algorithms: MTF from edge or line spread function (Gaussian-weighted 4th-order polynomial smoothing of the ESF, frequency at given modulation); flat-field and dark correction; noise measurement; sharpness-related interpolation routine (iSRb). Corpus: ctsimu2-realistic-simulation_reuter_2023, ctsimu-scenario-file-format_bam_2023, image-noise-dimensional-ct-simulation_reuter_2021, mtf-estimation-sample-images_saiga_2017 (MTF topic).
- training-data: none
- pipeline-stages: B (flat-field/dark correction), F (MTF, noise); A (simulation test scenarios, via companion repository)
- stated-constraints: tests defined for specific CTSimU scenarios (keyword-matched metadata files)
- stages: A, B, F
- data-levels: D0–D2
- found: 2026-11-13 clone; web search "CTSimU toolbox" locating the repository

### gVXR (gVirtualXRay / SimpleGVXR)
- url: https://gvirtualxray.sourceforge.io/; repo: SourceForge project gvirtualxray (source browsing under /p/*/code/ is disallowed by sourceforge.net robots.txt checked 2026-11-13; not read); clone: none
- what: GPU (OpenGL/GLSL) library that simulates X-ray attenuation images of triangle-mesh objects using the Beer-Lambert law (no photon scattering), with polychromatic or monochromatic sources, detector response options, CT trajectories, and wrappers (Python, R, Ruby, Tcl, C#, Java, Octave). Authors: Vidal et al. (Bangor University and collaborators).
- licence: BSD-3-Clause (stated on the project's PyPI page and in PyPI licence metadata; licence file in the repository not inspected)
- version-checked: PyPI 2.1.1 (uploaded 2026-11-06) on 2026-11-13; first-release: first PyPI wheel 2.0.0 on 2022-08-02 (library older, 2009 paper per project page); last-activity: 2026-11-06 (PyPI)
- language/runtime: C++ core, Python >= 3.10 bindings; build: CMake (per PyPI page)
- interfaces: library (C++, Python, R, Ruby, Tcl, C#, Java, GNU Octave); JSON simulation description (Python); WebCT web application named on the page
- os: wheels for Linux x86-64 and aarch64, Windows x86-64 (PyPI); project page lists macOS Intel; hardware: any OpenGL-capable GPU, CPU fallback much slower (project page)
- dependencies-of-note: numpy, json5 (Python wheel); OpenGL driver
- packaging: PyPI (`gvxr`), source on SourceForge
- reproducibility: versioned wheels on PyPI; no statement on bitwise GPU reproducibility
- io-formats: meshes STL, PLY, 3DS, OBJ, DXF, X3D, DAE; tetrahedral INP (experimental); JSON setup
- algorithms: ray/mesh absorption by Beer-Lambert with spectra (polychromatic), Poisson noise option, scintillator/PSF detector models; marching cubes iso-surface in Python (2.1.0 announcement). Corpus: xray-simulation-gvxr-ct-setup_vidal_2024 (T01/T08 area), ctsimu2-realistic-simulation_reuter_2023.
- training-data: none
- pipeline-stages: A (simulation-based planning), Q-side simulation (leads to T11); generates D0 test data
- stated-constraints: for use "when photon scattering is negligible" (PyPI page)
- stages: A, B (synthetic projections for testing)
- data-levels: D0
- found: 2026-11-13 WebSearch "gVirtualXray gVXR github"; PyPI JSON; project page

### NXtomomill
- url: https://tomotools.gitlab-pages.esrf.fr/nxtomomill/; repo: https://gitlab.esrf.fr/tomotools/nxtomomill; clone: clones/gitlab.esrf.fr__tomotools__nxtomomill
- what: Python tools and API to convert ESRF beamline acquisition files (BLISS HDF5, SPEC EDF, fscan, DX-file) to NXtomo HDF5 and to create, edit, split, concatenate and patch NXtomo files. Authors: ESRF tomotools group.
- licence: MIT (file: LICENSE; PyPI metadata and classifier agree); extra-terms: none found
- version-checked: v2.1.8 (PyPI 2.1.8; tags v2.2.0.dev2 at HEAD d0661c2) on 2026-11-13; first-release: first commit 2020; last-activity: 2026-11-04
- language/runtime: Python >= 3.10; build: pyproject
- interfaces: CLI (h52nx, edf2nx, fscan2nx, nxcopy, patch-nx, split-nxfile, z-concatenate-scans, ...) and library
- os: not stated in files read; hardware: CPU
- dependencies-of-note: h5py, silx, nxtomo, tomoscan, tomobase, pint
- packaging: PyPI (`nxtomomill`); install from GitLab source
- reproducibility: tagged releases; no lock file seen
- io-formats: reads BLISS HDF5, EDF, fscan and DX files; writes NXtomo HDF5
- algorithms: none (format conversion); implements the NXtomo application definition. Corpus: nxtomo-application-definition_niac_2026, nxtomo-esrf-tomography-processing_payno_2022, nexus-data-format_koennecke_2015 (P0-04).
- training-data: none
- pipeline-stages: I/O at D0–D1 (acquisition-to-NXtomo); input conversion layer; scope is synchrotron beamline files (out-of-scope source type, format tooling transferable)
- stated-constraints: converters target ESRF-produced acquisition layouts (as described in README)
- stages: B (input conversion, data layer)
- data-levels: D0–D1
- found: 2026-11-13 gitlab.esrf.fr clone (robots.txt allows the repo paths); P0-04 hand-off

### SpekPy
- url: https://bitbucket.org/spekpy/spekpy_release/wiki/Home; repo: https://bitbucket.org/spekpy/spekpy_release; clone: clones/bitbucket.org__spekpy__spekpy_release
- what: Python toolkit for estimating X-ray tube spectra (tungsten and other anodes) from tube potential, anode angle and filtration, with HVL, kerma and fluence outputs, material definitions and spectrum import/export. Authors: Bujila and Poludniowski.
- licence: MIT (file: license.txt, "Copyright (c) 2019 Robert Bujila and Gavin Poludniowski"); extra-terms: none found
- version-checked: 2.5.4 (setup.py; PyPI 2.5.4), HEAD 4d4bfb5 on 2026-11-13; first-release: first commit 2019; last-activity: 2026-01-28
- language/runtime: Python (scipy, matplotlib); build: setuptools
- interfaces: library (Python), example scripts, notebook; SpekPy Web is a separate service (not surveyed)
- os: pure Python; hardware: CPU
- dependencies-of-note: scipy, matplotlib
- packaging: PyPI (`spekpy`)
- reproducibility: data tables shipped with the package (data/tables); tagged versions only through PyPI
- io-formats: spectrum export with delimiter text; saved state files; import of external spectra; user material composition files (.comp)
- algorithms: physics models selectable ('casim' default for reflection-target, 'spekcalc' / 'spekpy-v1' tungsten-only); attenuation data source selectable; anisotropic emission (SpekAniso); filtration, HVL matching, kerma computation. Corpus: spekpy-v2-toolkit-spectra_poludniowski_2021, spekcalc-tungsten-spectra_poludniowski_2009, spekpy-web-spectrum-calculations_vorbau_2024 (P0-08).
- training-data: none
- pipeline-stages: A (planning, spectrum input to simulators); B (polychromatic/beam-hardening models need spectrum); also used inside XCal
- stated-constraints: tungsten-only for the older physics models (code check); default kVp 100 for W and 30 for other targets
- stages: A, B
- data-levels: D0
- found: 2026-11-13 bitbucket anonymous clone; PyPI JSON; P0-08 digest

### xpecgen
- url: https://github.com/Dih5/xpecgen; repo: https://github.com/Dih5/xpecgen; clone: clones/github.com__Dih5__xpecgen
- what: Python package (with a GUI) calculating X-ray spectra from tungsten anodes using a published bremsstrahlung model (README cites Med. Phys. 43, 4655), with attenuation, HVL and export to CSV/XLSX.
- licence: GPL-3.0 (file: LICENSE.txt); extra-terms: none found
- version-checked: v1.3.1 (tag), HEAD 3810e9b on 2026-11-13; first-release: first commit 2016; last-activity: 2026-06-21
- language/runtime: Python (setup.py with require list); build: setuptools
- interfaces: library, GUI (xpecgenGUI.py)
- os: not read; hardware: CPU
- dependencies-of-note: scipy, numpy, matplotlib (GUI), openpyxl-type export libs (not checked in detail)
- packaging: PyPI (not re-checked)
- reproducibility: tagged releases; data tables shipped in the package
- io-formats: CSV, XLSX export; plots
- algorithms: fluence, cross-section, CSDA range and attenuation tables; numerical integration of the source function over depth and angle; characteristic-line addition (add_char_radiation); spectrum arithmetic and HVL. Corpus: no xpecgen paper entry (model paper Med. Phys. 43:4655 not in corpus); compare spekcalc-tungsten-spectra_poludniowski_2009.
- training-data: none
- pipeline-stages: A (spectrum generation)
- stated-constraints: tungsten anodes
- stages: A, B
- data-levels: D0
- found: 2026-11-13 clone; P0-08 hand-off

### XCal
- url: https://xcal.readthedocs.io; repo: https://github.com/cabouman/xcal; clone: clones/github.com__cabouman__xcal
- what: Estimates the spectral response of a CT system (source spectrum, filters, detector) as physical parameters from calibration scans of known metal rods at two or three instrument settings; built on mbirtorch.
- licence: BSD-3-Clause (file: LICENSE; "Copyright (c) 2022, Charles A Bouman"); extra-terms: none found
- version-checked: v0.2.1 (CHANGELOG 2026-09-23), HEAD 7b21ded on 2026-11-13; first-release: first commit 2022; last-activity: 2026-09-23
- language/runtime: Python >= 3.11; build: pyproject, pip install from source
- interfaces: library (Python)
- os: not stated beyond Python; hardware: PyTorch (CPU/GPU)
- dependencies-of-note: torch, mbirtorch (required), scipy, h5py, chemparse; optional spekpy for reflection-tube sources
- packaging: source install (pip install .); v0.1.0 tag matches the paper release
- reproducibility: tagged releases (v0.1.0 matches paper); CI tests on Python 3.11 and 3.12
- io-formats: sinogram plus tomography model from mbirtorch preprocessing (a scanner-file loader for one vendor's .txrm is named in the README example, as a fact)
- algorithms: model-based joint estimation of source, filter and detector parameters from rod scans; material catalogue; simulation of spectra. Corpus: XCal paper listed as lead in P0-08 (software paper not an entry); spekpy-v2-toolkit-spectra_poludniowski_2021 for spectra.
- training-data: none
- pipeline-stages: B (beam-hardening linearisation inputs, spectral calibration); A
- stated-constraints: needs scans of known metal rods at two or three settings; Python 3.11+
- stages: B, C
- data-levels: D0–D1
- found: 2026-11-13 clone; P0-08 hand-off

### mbircone (MBIR Cone)
- url: https://mbircone.readthedocs.io; repo: https://github.com/cabouman/mbircone; clone: clones/github.com__cabouman__mbircone
- what: Python package for model-based iterative reconstruction (MBIR) of cone-beam CT data, with preprocessing from scans (transmission, dead pixel interpolation, tilt correction, background offset, weights) and MACE multi-agent consensus reconstruction. Authors: Bouman group (Purdue) and collaborators.
- licence: BSD-3-Clause (file: LICENSE; "Copyright (c) 2020, Charles A Bouman"); extra-terms: README carries a distribution statement ("approved for public release") and a request to cite the separable-models paper; README says pre-release, under development
- version-checked: HEAD 0309390 on 2026-11-13 (no tags); first-release: first commit 2020; last-activity: 2024-04-04
- language/runtime: Python with C/Cython extension (OpenMP); build: setup.py, conda environment.yml
- interfaces: library (Python)
- os: Linux, macOS stated for the sibling package; not read for this one; hardware: CPU multi-core
- dependencies-of-note: Cython, NumPy
- packaging: PyPI/conda (see docs; not re-checked)
- reproducibility: environment.yml and requirements.txt; no tags
- io-formats: scan image directories, one scanner-vendor config loader (NSI) named as a fact; arrays
- algorithms: model-based iterative reconstruction with qGGMRF prior and separable (supervoxel) cone-beam model; laminography; MACE. Corpus: mbir-cone-beam-focal-spot-detector-blur_tilley_2017, bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019 (T07/T08 area).
- training-data: none for MBIR; MACE can use denoisers (CNN denoiser not shipped here as far as read)
- pipeline-stages: B (sinogram computation, defective pixels, weights); D
- stated-constraints: pre-release warning in README
- stages: B, D
- data-levels: D0–D1
- found: 2026-11-13 clone (implementations-mentioned in T08 entries)

### svmbir
- url: https://svmbir.readthedocs.io; repo: https://github.com/cabouman/svmbir; clone: clones/github.com__cabouman__svmbir
- what: Python wrapper for the supervoxel MBIR C code sv-mbirct (High Performance Imaging; a copy is in the repository) for parallel-beam and fan-beam model-based iterative reconstruction, projection and back-projection.
- licence: BSD-3-Clause (files: LICENSE; svmbir/sv-mbirct/LICENSE, "Copyright (c) 2020, High Performance Imaging, LLC"); extra-terms: none found
- version-checked: v0.5.0 (tag), HEAD 95f12e9 on 2026-11-13; first-release: first commit 2020; last-activity: 2026-09-27
- language/runtime: Python >= 3.10 with C; build: setup via pip/conda
- interfaces: library (Python): recon, project, backproject
- os: macOS and Linux (Windows possible but not actively maintained, README); hardware: CPU (OpenMP)
- dependencies-of-note: NumPy, Cython
- packaging: conda-forge, PyPI
- reproducibility: tagged releases
- io-formats: arrays
- algorithms: supervoxel-coordinate-descent MBIR with prior; 2D/parallel/fan geometries. Corpus: bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019 (topic).
- training-data: none
- pipeline-stages: D (parallel-beam, fan-beam only)
- stated-constraints: README lists parallel and fan-beam; cone-beam is in mbircone
- stages: D
- data-levels: D0–D1
- found: 2026-11-13 clone (implementations-mentioned in T08 entries)

### scikit-image
- url: https://scikit-image.org; repo: https://github.com/scikit-image/scikit-image; clone: clones/github.com__scikit-image__scikit-image
- what: General Python image-processing library (scikit-image team); relevant here for thresholding, denoising/deconvolution, segmentation, morphology, region measurement and marching-cubes mesh extraction on 3D arrays.
- licence: BSD-3-Clause (file: LICENSE.txt, a Debian-style copyright file naming "the scikit-image team"; further notices in doc/tools/LICENSE.txt and bundled third-party code listed there); extra-terms: none found
- version-checked: v0.27.0rc1 (tag; stable v0.26.0 also tagged), HEAD 8dd4c6392 on 2026-11-13; first-release: first commit 2009; last-activity: 2026-11-10
- language/runtime: Python >= 3.12 with Cython/C extensions; build: meson
- interfaces: library (Python)
- os: Linux, macOS, Windows (project-stated wheels, not re-read); hardware: CPU
- dependencies-of-note: NumPy, SciPy, networkx, pillow, imageio, tifffile
- packaging: PyPI, conda-forge, Linux distribution packages
- reproducibility: tagged releases, deprecation policy; no lock file
- io-formats: through imageio/tifffile (TIFF etc.)
- algorithms: thresholds (filters: Otsu, Li, triangle, local, etc.); restoration: Chambolle TV, bilateral, non-local means, wavelet denoising, Richardson-Lucy, unsupervised Wiener, rolling-ball background; segmentation: watershed, random walker, SLIC, Felzenszwalb, Chan-Vese, active contours, morphological snakes; measure: marching cubes (Lewiner variant, `_marching_cubes_lewiner.py`), regionprops, mesh surface area; morphology (3D); registration (phase correlation). Corpus: marching-cubes-cases-topological-guarantees_lewiner_2003, total-variation-denoising-chambolle-projection_duran_2013, noise-model-aware-random-walker-segmentation_drees_2022 (random-walker topic), ultrametric-watersheds-hierarchical-segmentations_najman_2011 (watershed topic).
- training-data: none
- pipeline-stages: F, I (thresholds, edges), J, K (marching cubes), O (labelling, region properties)
- stated-constraints: Python >= 3.12 for the version checked
- stages: F, I, J, K, O
- data-levels: D2–D3
- found: 2026-11-13 clone (named in the task candidate list)

### PoreSpy
- url: https://porespy.org; repo: https://github.com/PMEAL/porespy; clone: clones/github.com__PMEAL__porespy
- what: Python collection of image-analysis tools for 3D images of porous materials from tomography: pore-size distributions, porosity profiles, correlation functions, watershed-based pore partitioning (SNOW), region properties, generators of synthetic media, and pore-network extraction. PMEAL group.
- licence: MIT (file: LICENSE, "Copyright 2019 The PMEAL Group"); extra-terms: none found
- version-checked: v3.3.0 tag (pyproject 3.3.0-dev4), HEAD b796a25d on 2026-11-13; first-release: first commit 2015; last-activity: 2026-11-12
- language/runtime: Python >= 3.11, < 3.16; build: hatch (hatch_build.py), uv.lock present
- interfaces: library (Python)
- os: not stated in files read; hardware: CPU (numba, dask for chunked processing)
- dependencies-of-note: numba, dask, edt, connected-components-3d; optional openpnm, trimesh, nanomesh, scikit-learn
- packaging: PyPI (badge in README)
- reproducibility: uv.lock committed in the repository; version policy file (VERSIONING.md)
- io-formats: arrays; optional VTK (pyevtk), STL, imageio
- algorithms: filters: SNOW partitioning (snow_partitioning, parallel and n-phase variants), local thickness (`_lt_methods.py`), porosimetry/invasion, non-local-means layered, FFT morphology, chords; metrics: porosity, porosity profile, phase fraction, pore-size distribution, chord and lineal-path distributions, two-point correlation, radial density, boxcount, percolation tests, representative-elementary-volume helpers (`_rev.py`), regionprops_3D. Corpus: fast-local-thickness_dahl_2023 and shrinking-sphere-thickness-3d-objects_inui_2016 (thickness topic), closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023 (porosity/NLM), porosity-measurements-am-process-control_slotwinski_2014 (porosity quantity).
- training-data: none
- pipeline-stages: O (pore size, porosity, connectivity); J (watershed partitioning); F (NLM)
- stated-constraints: README states the target: 3D images of porous materials, typically from X-ray tomography; not a segmentation package for general defects
- stages: F, J, O
- data-levels: D2–D3
- found: 2026-11-13 clone (named in task list and T06/T05 implementations-mentioned)

### BoneJ (BoneJ2)
- url: https://imagej.net/plugins/bonej; repo: https://github.com/bonej-org/BoneJ2; clone: clones/github.com__bonej-org__BoneJ2
- what: Fiji/ImageJ plug-ins for trabecular-bone and bone-shape analysis (originally medical/biological); the generic 3D routines (thickness, element/surface fraction, anisotropy via mean intercept length, skeletonisation and skeleton analysis, ellipsoid factor, fractal dimension, surface area, intertrabecular angles) operate on binary 3D images. Michael Doube and BoneJ developers.
- licence: BSD-2-Clause (file: LICENSE.txt, "Copyright (c) 2016 - 2026, Michael Doube, BoneJ developers"; further per-module copies under Legacy/ and Modern/); extra-terms: none found
- version-checked: bonej-7.2.2 (latest tag by date; tag bonej-7.0.1 reported by describe), HEAD 88ff460b on 2026-11-13; first-release: first commit 2016 (BoneJ1 older); last-activity: 2026-06-28
- language/runtime: Java (Maven, ImageJ2/SciJava); build: Maven (pom.xml)
- interfaces: Fiji plugin (GUI, SciJava commands, scriptable); Legacy (ImageJ1) and Modern modules
- os: wherever Fiji runs; hardware: CPU
- dependencies-of-note: ImageJ2/Fiji, ImgLib2, ImageJ Ops
- packaging: Fiji update site (imagej.net page; not re-checked), Maven artefacts
- reproducibility: tagged releases; Maven dependency versions in pom
- io-formats: whatever Fiji reads (TIFF, via Bio-Formats, etc.)
- algorithms: local thickness (Hildebrand-Rüegsegger type, in Legacy), anisotropy (MIL), skeletonisation and skeleton graph analysis, ellipsoid factor, fractal dimension (box counting). Corpus: fast-local-thickness_dahl_2023 and shrinking-sphere-thickness-3d-objects_inui_2016 (thickness topic); no corpus slug for MIL anisotropy or ellipsoid factor.
- training-data: none
- pipeline-stages: O (void/solid geometry measures after binarisation); N-adjacent thickness (T11 lead)
- stated-constraints: README: designed for skeletal biology; operates on binary images
- stages: O
- data-levels: D3
- found: 2026-11-13 clone (named in the task list; "BoneJ and PoreSpy as comparisons" in a T05 entry)

### msdnet (Mixed-Scale Dense network)
- url: https://dmpelt.github.io/msdnet/; repo: https://github.com/dmpelt/msdnet; clone: clones/github.com__dmpelt__msdnet
- what: Python implementation of the Mixed-Scale Dense convolutional neural network (Pelt and Sethian) for image analysis (segmentation, denoising, tomographic reconstruction improvement) with few parameters; GPU operations through numba CUDA, plus a C CPU path.
- licence: MIT (file: LICENSE, "Copyright (c) 2019 Centrum Wiskunde & Informatica, Amsterdam"); extra-terms: README asks for citation of the PNAS paper (and the Journal of Imaging paper for reconstruction use)
- version-checked: v2.0.0 (tag), HEAD 2e120c3 on 2026-11-13; first-release: first commit 2019 (v1.0.0 earlier); last-activity: 2021-07-13
- language/runtime: Python with C and numba CUDA; build: setup.py, conda package
- interfaces: library (Python), training/validation scripts
- os: via conda-forge (platform list not read); hardware: NVIDIA GPU via numba CUDA optional; CPU supported
- dependencies-of-note: numba, NumPy
- packaging: conda-forge (`msdnet`)
- reproducibility: v1.0.0 and v2.0.0 tags; last commit 2021
- io-formats: image files (TIFF-based loaders in data.py, not read in detail)
- algorithms: MS-D network with dilated convolutions and dense connectivity. Corpus: mixed-scale-dense-cnn-image-analysis_pelt_2018; noise2inverse-denoising-tomography_hendriksen_2020 (uses msd_pytorch, a different package, not surveyed).
- training-data: trains from user data; no pretrained weights shipped (none seen in the repository)
- pipeline-stages: J (segmentation), F (denoising), D (post-processing of limited-data reconstructions)
- stated-constraints: none beyond README
- stages: D, F, J
- data-levels: D2–D3
- found: 2026-11-13 clone (implementations-mentioned in T06/T07 entries)

### nnU-Net
- url: https://github.com/MIC-DKFZ/nnUNet; repo: https://github.com/MIC-DKFZ/nnUNet; clone: clones/github.com__MIC-DKFZ__nnUNet
- what: Self-configuring framework for supervised semantic segmentation of 2D/3D images: derives preprocessing, network topology and training settings from the dataset fingerprint. DKFZ / Helmholtz Imaging (Isensee et al.). Medical origin; the method is domain-agnostic.
- licence: Apache-2.0 (file: LICENSE); extra-terms: none found for the code; licences of any downloadable pretrained weights not checked
- version-checked: v2.8.1 (tag), HEAD 90cc65a on 2026-11-13; first-release: first commit 2019; last-activity: 2026-11-12
- language/runtime: Python >= 3.10 (PyTorch); build: setup.py/pyproject
- interfaces: CLI (plan-and-preprocess, train, predict) and library
- os: not read in detail; hardware: PyTorch GPU (multi-GPU documented); CPU possible but slow (documentation not read)
- dependencies-of-note: torch (>=2.1.2, not 2.9.*), SimpleITK, batchgenerators, scikit-image, acvl-utils, dynamic-network-architectures
- packaging: PyPI (not re-checked)
- reproducibility: pinned lower/upper bounds for some dependencies (comment warns about acvl-utils breaking changes); GPU nondeterminism not addressed in files read
- io-formats: NIfTI, TIFF, NRRD, MHA and other SimpleITK-readable formats (documentation lists dataset formats; not re-read)
- algorithms: U-Net family with automatic configuration, deep supervision, region-based training, residual encoder presets. Corpus: nnunet-self-adapting-framework_isensee_2018; defect segmentation applications: volumetric-segmentation-am-defects-3d-unet_wong_2021.
- training-data: trains from labelled user data; fine-tuning from pretrained checkpoints supported; pretrained models are separate downloads
- pipeline-stages: J; O (defect segmentation)
- stated-constraints: README scope: supervised semantic segmentation; "particularly well in training-from-scratch settings"
- stages: J, O
- data-levels: D2–D3
- found: 2026-11-13 clone (named in task list)

### ITK (Insight Toolkit)
- url: https://itk.org; repo: https://github.com/InsightSoftwareConsortium/ITK; clone: clones/github.com__InsightSoftwareConsortium__ITK
- what: Large C++ image-analysis toolkit (Insight Software Consortium, now NumFOCUS) with filtering, segmentation, registration, I/O and mesh modules; base of RTK, SimpleITK and many Fiji/Slicer components. Medical origin; generic N-D imaging.
- licence: Apache-2.0 (file: LICENSE; Documentation/docs/licenses.md states "Copyright 1999-2019 Insight Software Consortium, 2020-present NumFOCUS"); extra-terms: remote modules and ThirdParty libraries carry their own LICENSE files (e.g. Modules/Filtering/Cuberille/LICENSE)
- version-checked: tags v5.4.8 (stable) and v6.0b02 (pre-release), HEAD 302886dcaa on 2026-11-13; first-release: first commit 2000; last-activity: 2026-11-13
- language/runtime: C++ with Python wrapping (itk package); build: CMake; modular build with remote modules
- interfaces: library (C++, Python), wrapped by SimpleITK (Java, C#, R, Lua, Ruby, Tcl)
- os: Windows, Linux, macOS (wheels for Python); hardware: CPU multi-thread; GPU filter modules exist (GPUSmoothing, GPUAnisotropicSmoothing, GPUThresholding listed)
- dependencies-of-note: bundled third-party libraries (HDF5, TIFF, PNG, VNL etc.) under Modules/ThirdParty
- packaging: PyPI (`itk`), conda-forge, distribution packages, source
- reproducibility: tagged releases, bundled third-party libraries pinned in-tree
- io-formats: MetaImage, NRRD, NIfTI, TIFF, HDF5, DICOM (GDCM), VTK, PNG/JPEG and others
- algorithms (modules present in the clone): Filtering: anisotropic diffusion, bilateral and fast-bilateral, curvature flow, total variation, adaptive denoising, patch-based denoising, deconvolution (Richardson-Lucy, Wiener, Tikhonov), distance maps, mathematical morphology, thresholding, Thickness3D and BoneMorphometry (remote), Cuberille; Segmentation: level sets (v3, v4), watersheds, region growing, connected components, Markov random field classifiers, GrowCut, KLM region growing, super-pixels, Voronoi; Core/Mesh: BinaryMask3DMeshSource (surface mesh from binary mask), QuadEdge mesh filters. Corpus: itk-image-registration-framework_avants_2014 (registration, T11 lead).
- training-data: none
- pipeline-stages: F, I, J, K; registration modules for T11
- stated-constraints: module list varies by build options; remote modules are separate repositories
- stages: F, H (resampling/interpolators), I, J, K
- data-levels: D2–D3
- found: 2026-11-13 clone (named in task list and T04/T06 entries)

### SimpleITK
- url: https://simpleitk.org; repo: https://github.com/SimpleITK/SimpleITK; clone: clones/github.com__SimpleITK__SimpleITK
- what: Simplified, procedural/object interface to ITK for image filtering, segmentation and registration with bindings for many languages.
- licence: Apache-2.0 (file: LICENSE; NOTICE: "Copyright 2010-2019 Insight Software Consortium"); extra-terms: NOTICE file only
- version-checked: v2.5.7 (tag), HEAD a7fed55e on 2026-11-13; first-release: first commit 2010; last-activity: 2026-11-10
- language/runtime: C++ generated wrappers (SWIG) over ITK; build: CMake superbuild
- interfaces: library (Python, R, Java, C#, Lua, Ruby, Tcl, C++)
- os: Windows, Linux, macOS (wheels; not re-read); hardware: CPU
- dependencies-of-note: ITK (built in)
- packaging: PyPI (`SimpleITK`), conda-forge, R packages
- reproducibility: tagged releases
- io-formats: those of ITK (MetaImage, NRRD, NIfTI, TIFF, DICOM, etc.)
- algorithms: wraps ITK filters, segmentation (level sets, watershed, region growing, connected thresholds), registration framework, resampling and interpolators.
- training-data: none
- pipeline-stages: F, H, I, J (through ITK)
- stated-constraints: README: image analysis toolkit built on ITK
- stages: F, H, I, J
- data-levels: D2–D3
- found: 2026-11-13 clone (task list)

### hdf5plugin
- url: http://www.silx.org/doc/hdf5plugin/latest/; repo: https://github.com/silx-kit/hdf5plugin; clone: clones/github.com__silx-kit__hdf5plugin
- what: Python package that bundles HDF5 compression filter plugins and makes them available to h5py (`import hdf5plugin`); used so that compressed HDF5/NeXus volumes can be read and written.
- licence: MIT for hdf5plugin code (file: LICENSE); the bundled filters carry their own licences (lib/H5Z-SPERR, lib/H5Z-ZFP, lib/HDF5-Blosc2, lib/PyTables, lib/SPERR, lib/SZ/copyright-and-BSD-license.txt, bundled zstd, and others); extra-terms: README states the embedded filters are under different open-source licences (see its licence documentation)
- version-checked: v7.1.0 (tag), HEAD 00a289d on 2026-11-13; first-release: first commit 2016; last-activity: 2026-09-01
- language/runtime: Python with C extensions; build: setuptools, compiles bundled filter sources
- interfaces: library (Python, with h5py)
- os: Linux, macOS, Windows (wheels; not re-read); hardware: CPU (SIMD options in some filters)
- dependencies-of-note: h5py
- packaging: PyPI, conda-forge (not re-checked)
- reproducibility: filter library sources vendored in lib/; tagged releases; compressed files need the filter at read time (reader dependency)
- io-formats: HDF5 filters registered with the HDF Group: Bitshuffle, Blosc, Blosc2, BZip2, FCIDECOMP, LZ4, ZFP, HTJ2K, SPERR, SZ, SZ3, Zstd
- algorithms: lossless and lossy compression filters (lossy: ZFP, SZ, SZ3, SPERR). Corpus: hdf5-registered-filter-plugins_hdfgroup_2026, blosc2-chunk-format_blosc_2026, zstandard-compression-rfc8878_collet_2021 (P0-04), hdf5-file-format-specification-4_hdfgroup_2026.
- training-data: none
- pipeline-stages: I/O for D0–D3 volumes (storage layer)
- stated-constraints: lossy filters change voxel values (a property of the codecs, not of this package)
- stages: I/O (stage-map extension: data storage for B–K)
- data-levels: D0–D3
- found: 2026-11-13 clone (P0-04 hand-off)

### numcodecs
- url: https://numcodecs.readthedocs.io; repo: https://github.com/zarr-developers/numcodecs; clone: clones/github.com__zarr-developers__numcodecs
- what: Python buffer-compression and transformation codecs used by Zarr (v2 and v3) chunked arrays, including Blosc, Zstd, LZ4, zlib, gzip, bz2, LZMA, shuffle/delta/bit-round/quantize filters and ZFP.
- licence: MIT (file: LICENSE.txt, "Copyright (c) 2015-2018 Zarr Developers"); extra-terms: bundled c-blosc sources have their own licence (directory c-blosc)
- version-checked: v0.17.1 (tag), HEAD 4afa628 on 2026-11-13; first-release: first commit 2016; last-activity: 2026-11-04
- language/runtime: Python >= 3.12 with Cython extensions; build: meson (meson.build)
- interfaces: library (Python)
- os: not read; hardware: CPU
- dependencies-of-note: numpy >= 2.0; optional msgpack, zfpy, pcodec
- packaging: PyPI, conda-forge (not re-checked)
- reproducibility: tagged releases; codec identifiers registered in a registry; lossy codecs (bitround, quantize, zfpy) alter data
- io-formats: codec identifiers and chunk encodings for Zarr arrays
- algorithms: Blosc (blocking + shuffle + codec), Zstd, LZ4, Delta, BitRound, FixedScaleOffset, Quantize, ZFP, Fletcher32 and checksum codecs. Corpus: zarr-v3-core-specification_zarr_2023, zarr-v2-storage-specification_zarr_2016, ome-zarr-cloud-optimized_moore_2023 (P0-04).
- training-data: none
- pipeline-stages: I/O for D0–D3 volumes (chunked storage)
- stated-constraints: Python >= 3.12 for the version checked
- stages: I/O (stage-map extension)
- data-levels: D0–D3
- found: 2026-11-13 clone (P0-04 hand-off)

### Bio-Formats
- url: https://www.openmicroscopy.org/bio-formats/; repo: https://github.com/ome/bioformats; clone: clones/github.com__ome__bioformats
- what: Java library (Open Microscopy Environment) that reads and writes many microscopy and scientific image file formats, including ImageJ TIFF and OME-TIFF, and exposes them in Fiji/ImageJ. Biological origin; used here for its general TIFF and stack readers.
- licence: GPL-2.0 for the main distribution (files: LICENSE.txt, components/formats-gpl/LICENSE.txt, components/bio-formats-plugins/LICENSE.txt); BSD-2-Clause-style licence for the formats-api and formats-bsd components (files: components/formats-api/LICENSE.txt, components/formats-bsd/LICENSE.txt; text read: OME copyright 2005–2017, redistribution conditions); extra-terms: none stated in the repository files read (the GPL and BSD components are separate directories; no statement about other licences found)
- version-checked: v9.0.0-rc2 (tag), HEAD 0a1635e4e on 2026-11-13; first-release: first commit 2004; last-activity: 2026-11-11
- language/runtime: Java (Maven); build: Maven
- interfaces: library (Java; Python via python-bioformats/bioformats wrappers, not surveyed), Fiji/ImageJ plugin, command-line tools (bftools)
- os: Java platforms; hardware: CPU
- dependencies-of-note: Java runtime; some readers use native or optional libraries
- packaging: Maven Central, Fiji, conda packages (not re-checked)
- reproducibility: tagged releases; format coverage changes between versions
- io-formats: hundreds of formats; for CT: TIFF stacks, ImageJ TIFF, OME-TIFF, DICOM, NRRD, MetaImage and others (list not enumerated here)
- algorithms: none (format I/O). Corpus: ome-tiff-specification_ome_2025, imagej-tiff-description-convention_rasband_2026, imagej-user-guide_ferreira_2012 (P0-04).
- training-data: none
- pipeline-stages: I/O for D2–D3 volumes opened in Fiji
- stated-constraints: licence differs by component (GPL-2.0 vs BSD-style) as recorded above
- stages: I/O (stage-map extension)
- data-levels: D2–D3
- found: 2026-11-13 clone (P0-04 hand-off)

### Open3D (surface and mesh side only)
- url: http://www.open3d.org; repo: https://github.com/isl-org/Open3D; clone: clones/github.com__isl-org__Open3D
- what: C++/Python library for 3D data processing: point clouds, triangle meshes, voxel grids, registration, surface reconstruction, mesh simplification and smoothing. Intel Intelligent Systems Lab origin. Here only stage K (surface extraction and mesh processing) is recorded; registration is a T11 lead.
- licence: MIT (file: LICENSE); extra-terms: 3rdparty/ carries many bundled library licences (assimp, civetweb, cub, cutlass, curl, boringssl, and others)
- version-checked: v0.20.0 (tag), HEAD b6c5e196 on 2026-11-13; first-release: first commit 2015; last-activity: 2026-09-16
- language/runtime: C++17/CUDA with Python bindings (3.10–3.14 per README); build: CMake
- interfaces: library (C++, Python), viewer GUI
- os: Linux, macOS, Windows; hardware: optional CUDA for tensor-API operations (t/ namespace), CPU otherwise
- dependencies-of-note: many vendored third-party libraries; Qhull in-tree
- packaging: PyPI (`open3d`), conda, source
- reproducibility: tagged releases; vendored dependencies
- io-formats: PLY, STL, OBJ, OFF, GLTF/GLB, PCD, XYZ and others (listing not read in full)
- algorithms: Poisson surface reconstruction (SurfaceReconstructionPoisson.cpp), ball pivoting, alpha shapes, quadric-error mesh decimation (TriangleMeshSimplification.cpp), mesh subdivision, Laplacian/Taubin smoothing, normal estimation, statistical/radius outlier removal on point clouds, voxel grid, point-cloud clustering and plane segmentation; ICP and colored ICP in pipelines/registration (T11). Corpus: screened-poisson-surface-reconstruction_kazhdan_2013, surface-simplification-quadric-error-metrics_garland_1997, generalized-icp_segal_2009 (registration), icp-variants-efficient_rusinkiewicz_2001.
- training-data: none for geometry processing (an ML module with pretrained models exists separately, not surveyed)
- pipeline-stages: K (point-cloud outlier removal, surface reconstruction, simplification, smoothing); input for L (T11)
- stated-constraints: no marching cubes on scalar volumes among the geometry sources listed (marching cubes appears in scikit-image, ITK mesh sources, VTK)
- stages: K
- data-levels: D2→D4
- found: 2026-11-13 clone (named in task list)

### VTK (Visualization Toolkit)
- url: https://vtk.org; repo: https://github.com/Kitware/VTK (also on gitlab.kitware.com); clone: clones/github.com__Kitware__VTK
- what: C++ toolkit (Kitware) for 3D graphics, volume rendering, image processing and geometry filters; its surface-extraction, decimation, smoothing and mesh-cleaning filters are the stage K parts surveyed here.
- licence: BSD-3-Clause (file: Copyright.txt, "Copyright (c) 1993-2015 Ken Martin, Will Schroeder, Bill Lorensen"; no separate LICENSE file; ThirdParty/ carries bundled libraries' licences); extra-terms: repository has an AI_POLICY.md that governs contributions to the project (disclosure of generative-AI use), not use of the software
- version-checked: v9.7.2 (tag), HEAD 03b591fa9a on 2026-11-13; first-release: first commit 1994; last-activity: 2026-11-13
- language/runtime: C++ with Python wrappings; build: CMake
- interfaces: library (C++, Python, Java wrapping, JavaScript/WASM per project docs not read), ParaView and 3D Slicer build on it
- os: Linux, macOS, Windows; hardware: OpenGL rendering; CPU SMP filters (SMP module), optional MPI
- dependencies-of-note: vendored third-party libraries in ThirdParty/
- packaging: PyPI (`vtk`), conda-forge, distribution packages
- reproducibility: tagged releases; vendored third parties
- io-formats: VTK legacy/XML formats, STL, PLY, OBJ, many image formats (TIFF, MetaImage, NRRD, DICOM) per IO modules
- algorithms: Filters/Core: vtkMarchingCubes, vtkFlyingEdges3D, vtkDiscreteFlyingEdges3D (label volumes), vtkSurfaceNets3D, vtkDecimatePro, vtkQuadricDecimation, vtkWindowedSincPolyDataFilter, vtkCleanPolyData; Filters/Modeling: vtkFillHolesFilter; Imaging modules: Fourier, Morphological, Statistics, Stencil. Corpus: marching-cubes-cases-topological-guarantees_lewiner_2003, surface-simplification-quadric-error-metrics_garland_1997, comparison-isosurface-extraction-methods_patera_2005 (isosurface topic).
- training-data: none
- pipeline-stages: K (isosurface extraction, decimation, smoothing, cleaning, hole filling); visualisation of D2-D4 data
- stated-constraints: none beyond documentation not read
- stages: K
- data-levels: D2→D4
- found: 2026-11-13 clone (named in task list)

### spektr 3.0 (SPEKTR)
- url: https://github.com/I-STAR/SPEKTR; repo: https://github.com/I-STAR/SPEKTR; clone: clones/github.com__I-STAR__SPEKTR (README only read)
- what: MATLAB toolkit (I-STAR lab, Johns Hopkins University) for X-ray spectrum calculation (1 to 150 keV in 1 keV bins per README), filter selection and beam-quality quantities (HVL, exposure per mAs, fluence per exposure), with GUI, CLI and a tuner.
- licence: none (all rights reserved) — no licence file in the repository (checked 2026-11-13); not open source; code not read beyond the README
- version-checked: tag v3.0, HEAD 5b62488 on 2026-11-13; first-release: repository created 2022 (tool from 2016 paper); last-activity: 2022-05-05
- language/runtime: MATLAB; build: none
- interfaces: GUI, CLI (MATLAB functions)
- os: MATLAB platforms; hardware: CPU
- dependencies-of-note: MATLAB (proprietary runtime)
- packaging: none
- reproducibility: tagged versions v2.1, v2.2, v3.0
- io-formats: .mat tables, text spectra
- algorithms: per README: spectrum calculation, filters, beam quality; the corpus entry says TASMICS-based default and tuning to measured output. Corpus: spektr3-tasmics-toolkit_punnoose_2016 (P0-08).
- training-data: none
- pipeline-stages: A (spectrum input)
- stated-constraints: README states 1 to 150 keV range with an energy-range extension document
- stages: A
- data-levels: D0
- found: 2026-11-13 clone; P0-08 hand-off; GitHub search API (1 request)

### DIRECTT reconstruction GUI (BAM)
- url: https://github.com/BAMresearch/DIRECTT; repo: same; clone: clones/github.com__BAMresearch__DIRECTT
- what: Python/Tk GUI (BAM) for CT reconstruction on top of ASTRA, including the DIRECTT algorithm (direct iterative reconstruction of computed tomography trajectories, Magkos, Kupsch, Bruno et al.).
- licence: GPL-2.0 (file: LICENSE; README states GPLv2; whether GPL-2.0-only or -or-later is not stated in the files read); extra-terms: CITATION.cff present
- version-checked: HEAD d2faef0 (no tags) on 2026-11-13; first-release: first commit 2020; last-activity: 2023-10-30
- language/runtime: Python (tkinter, numpy, scipy, imageio, astra); about 750 lines in four modules; build: none
- interfaces: GUI (Main.py)
- os: not stated; hardware: ASTRA CUDA (the DIRECTT option maps to "BP3D_CUDA")
- dependencies-of-note: ASTRA toolbox (GPL-3.0)
- packaging: none
- reproducibility: no tags, no lock file; documentation "to be added"
- io-formats: volumes and stacks via imageio volread
- algorithms: DIRECTT (iterative pixel-wise reconstruction using back-projection, cone-beam variant); other algorithms of ASTRA offered in the GUI. Corpus: cone-beam-artefacts-directt_magkos_2021 (T03). README cites the DIRECTT papers by DOI.
- training-data: none
- pipeline-stages: D (limited-data and cone-beam-artefact-suppressing reconstruction); E (cone-beam artefact reduction)
- stated-constraints: README: documentation to follow
- stages: D, E
- data-levels: D0–D1
- found: 2026-11-13 WebSearch "DIRECTT github", GitHub search API; clone

### LEAP (LivermorE AI Projector for CT; leapct)
- url: https://leapct.readthedocs.io; repo: https://github.com/LLNL/LEAP; clone: clones/github.com__LLNL__LEAP
- what: C++/CUDA library with Python interface (and PyTorch modules) for 3D tomography: matched projector pairs, FBP variants (helical, truncated, offset detector), iterative algorithms, pre-processing (outlier, detector deblur, ring, scatter, metal-artefact reduction, multi-material beam hardening, dual-energy decomposition) and 3D denoising. Lawrence Livermore National Laboratory (Champley, Kim and contributors).
- licence: MIT (file: LICENSE, "Copyright (c) 2013-2023 LLNS, LLC and other LEAP Project Developers"); extra-terms: NOTICE file with US-government sponsorship disclaimer; third_party/hipify_torch bundled
- version-checked: v1.26 (tag), HEAD 63c9544 on 2026-11-13; first-release: first commit 2023; last-activity: 2026-11-06
- language/runtime: C++/CUDA with Python (>= 3.10); build: scikit-build-core, CMake; wheels via pip
- interfaces: library (Python `leapctype`, optional PyTorch), CLI-free; separate PyQt GUI repository
- os: Linux, Windows, macOS (macOS without GPU support and with missing features, README); hardware: CUDA multi-GPU and multi-core CPU; ROCm via hipify (BACKEND.md not read)
- dependencies-of-note: numpy, scipy, imageio, matplotlib; torch optional; XrayPhysics package (separate, not surveyed) for physics-based modelling and corrections
- packaging: PyPI (`leapct`), wheels, Dockerfile
- reproducibility: tagged releases; requirements.txt; GPU results hardware-dependent
- io-formats: arrays; imageio-based helpers
- algorithms: per LEAP_features.md: separable-footprint-like matched projectors; FBP (helical, truncated, offset detector, attenuated Radon transform); OSEM, OS-SART, ASD-POCS, RWLS, RDLS, ML-TR, IFBP; outlier correction, detector deblur, ring removal, scatter correction, MAR, multi-material BHC, dual-energy decomposition; multi-GPU 3D denoising. Corpus: no LEAP paper entry; related topics: asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008, ring-artifact slugs listed under tomopy.
- training-data: none for the classical algorithms; PyTorch modules (demo_leaptorch) train on user data
- pipeline-stages: B (outlier, deblur, ring, scatter), D, E (MAR, BHC), F (denoise)
- stated-constraints: README: macOS build has no GPU and lacks some features
- stages: B, D, E, F
- data-levels: D0–D3
- found: 2026-11-13 clone; search for further CT reconstruction packages

### noise2inverse (code)
- url: https://github.com/ahendriksen/noise2inverse; repo: same; clone: clones/github.com__ahendriksen__noise2inverse
- what: Reference code of the Noise2Inverse self-supervised denoising method for tomographic reconstructions (Hendriksen, Pelt, Batenburg): split projections, reconstruct sub-volumes, train a network to predict one from the others.
- licence: GPL-3.0 (file: LICENSE.md); extra-terms: none found
- version-checked: HEAD 3841c47 (no tags) on 2026-11-13; first-release: first commit 2020; last-activity: 2021-10-06
- language/runtime: Python (conda environment.yaml); build: pip install -e
- interfaces: library/scripts
- os: Linux and Windows install notes in README; hardware: GPU for ASTRA and training
- dependencies-of-note: ASTRA (README insists on the exact ASTRA version because newer versions can change pixel intensities), msd_pytorch / networks
- packaging: none
- reproducibility: conda environment file; README warns about an exact ASTRA version; no tags
- io-formats: arrays/TIFF stacks (not read in detail)
- algorithms: Noise2Inverse. Corpus: noise2inverse-denoising-tomography_hendriksen_2020 (T03), mixed-scale-dense-cnn-image-analysis_pelt_2018.
- training-data: self-supervised on the scan's own projections (no external labels)
- pipeline-stages: F (reconstruction-domain denoising)
- stated-constraints: ASTRA version pinning for intensity consistency (README)
- stages: F
- data-levels: D0–D2
- found: 2026-11-13 clone (implementations-mentioned in T03 entry)

### MorphoLibJ
- url: https://imagej.net/plugins/morpholibj; repo: https://github.com/ijpb/MorphoLibJ; clone: clones/github.com__ijpb__MorphoLibJ
- what: ImageJ/Fiji library and plug-ins (INRAE IJPB lab) for 2D/3D mathematical morphology: filtering, morphological reconstruction, distance transforms, marker-controlled watershed with GUI, label-image utilities and morphometric measurements.
- licence: LGPL-3.0 (file: LICENSE.txt); extra-terms: none found
- version-checked: tags MorphoLibJ_-1.6.5 (latest by date) and v1.3.5, HEAD b9da065 on 2026-11-13; first-release: first commit 2014; last-activity: 2026-10-20
- language/runtime: Java (Maven); build: Maven
- interfaces: Fiji plugin (GUI, macro-recordable), Java library
- os: wherever Fiji runs; hardware: CPU
- dependencies-of-note: ImageJ/Fiji
- packaging: Fiji update site; Maven
- reproducibility: tagged releases; DOI via Zenodo
- io-formats: those of ImageJ
- algorithms: morphological filters 2D/3D, reconstruction-based operators, watershed segmentation, distance transform, geodesic distances, region adjacency graphs, measurements (volume, surface area, inertia ellipsoid, Feret diameters). Corpus: ultrametric-watersheds-hierarchical-segmentations_najman_2011 (watershed topic).
- training-data: none
- pipeline-stages: J (watershed, label cleanup), O (shape measurements of labelled regions), F (morphological filtering)
- stated-constraints: none beyond README
- stages: F, J, O
- data-levels: D2–D3
- found: 2026-11-13 clone (Fiji plugin candidate)

### Trainable Weka Segmentation
- url: https://imagej.net/plugins/tws; repo: https://github.com/fiji/Trainable_Segmentation; clone: clones/github.com__fiji__Trainable_Segmentation
- what: Fiji plugin and library (Arganda-Carreras et al.) combining Weka machine-learning classifiers with selected image features for pixel-based 2D/3D segmentation trained interactively from user labels.
- licence: GPL-3.0 (file: LICENSE.txt); GPL-2.0 for the bundled FastRandomForest (file: src/main/resources/LICENSE-FastRandomForest.txt); extra-terms: none found
- version-checked: Trainable_Segmentation-4.0.0 (latest tag by date), HEAD 9be7d6b on 2026-11-13; first-release: first commit 2010; last-activity: 2026-11-07
- language/runtime: Java (Maven), Weka library; build: Maven
- interfaces: Fiji plugin (GUI), Java library, scriptable
- os: wherever Fiji runs; hardware: CPU multithread
- dependencies-of-note: Weka, Fiji/ImageJ
- packaging: Fiji (core update site); Maven
- reproducibility: tagged releases; classifier model files saved by the plugin depend on plugin and Weka versions (not tested here)
- io-formats: ImageJ images; Weka ARFF and model files
- algorithms: feature stacks (Gaussian, Hessian, structure tensor, membrane projections and others) with random forest or other Weka classifiers. Corpus: no tool-specific paper entry; arganda-carreras trainable-segmentation is cited in a T07 entry ("open-source interactive trainable segmentation plug-in (Arganda-Carreras et al. 2017)").
- training-data: user-drawn labels on the data at hand; no shipped weights
- pipeline-stages: J (multi-phase segmentation), O (defect labelling)
- stated-constraints: README lists GPL and Java portability
- stages: J, O
- data-levels: D2–D3
- found: 2026-11-13 clone (T07 implementations-mentioned)

### GATE / OpenGATE (GATE 10)
- url: https://opengate-python.readthedocs.io; repo: https://github.com/OpenGATE/opengate; clone: clones/github.com__OpenGATE__opengate
- what: Python-scripted Monte Carlo simulation platform built on Geant4, designed for medical imaging, radiotherapy and dosimetry; usable for X-ray transmission, scatter and detector simulation (stated here as capability of the Geant4 physics, not as a CT-metrology claim by the project).
- licence: LGPL-3.0 (file: LICENSE.md); extra-terms: depends on Geant4 (its own licence, distributed by CERN; not read here)
- version-checked: 10.1.2 (tag), HEAD cbf22279 on 2026-11-13; first-release: first commit 2020 (GATE 9 older); last-activity: 2026-11-13
- language/runtime: Python (>= 3.9, wheels for 3.10–3.14) with C++ core (opengate_core); build: pip wheels, CMake for the core
- interfaces: library (Python scripting); CLI helpers (opengate_tests, opengate_info)
- os: Linux, macOS; Windows without multithreading and Qt visualisation (README); hardware: CPU multithread
- dependencies-of-note: Geant4 11.4.3 (per README), ITK, Qt (optional visualisation), CLHEP
- packaging: PyPI (`opengate`, `opengate-core`, `opengate-core-novis`)
- reproducibility: Geant4 version stated per release; random seeds under user control (not checked in code)
- io-formats: ROOT/NumPy outputs, MHD/ITK images, DICOM CT for voxel phantoms (documentation not read in detail)
- algorithms: Geant4 particle transport (physics lists), actors for dose, phase space, detector digitisers
- training-data: none
- pipeline-stages: A (simulation-based planning); Q-side simulation input (T11 lead for simulation-based uncertainty)
- stated-constraints: README states medical imaging and radiotherapy as the design target
- stages: A
- data-levels: D0
- found: 2026-11-13 clone; P0-08 hand-off (GATE named)

### structure-tensor (Python)
- url: https://github.com/Skielex/structure-tensor; repo: same; clone: clones/github.com__Skielex__structure-tensor
- what: Python package for 2D and 3D structure tensor analysis (derivative scale sigma, integration scale rho; eigenvalues and eigenvectors per voxel), with NumPy, multiprocessing and CuPy (CUDA) back ends; the structure tensor is a method used for local orientation such as fibre orientation. Authors: Vedrana Andersen Dahl and Niels Jeppesen (DTU).
- licence: MIT (file: LICENSE, "Copyright (c) 2020-2022 Vedrana Andersen Dahl and Niels Jeppesen"); extra-terms: none found
- version-checked: v0.3.1 (tag), HEAD 75506b5 on 2026-11-13; first-release: first commit 2020; last-activity: 2025-12-08
- language/runtime: Python; build: pip package
- interfaces: library (Python)
- os: platform independent (Python); hardware: CPU (NumPy, multiprocessing), optional NVIDIA GPU via CuPy
- dependencies-of-note: numpy, scipy; optional cupy
- packaging: PyPI (`structure-tensor`)
- reproducibility: tagged releases
- io-formats: arrays
- algorithms: gradient-based structure tensor with Gaussian smoothing, closed-form 2D/3D eigen-decompositions (eig_special_2d / eig_special_3d). Corpus: fibre-orientation-accuracy-xct_salaberger_2015, local-fibre-orientation-roi-ct_baranowski_2020, fibre-length-orientation-automated-microct-sfrp_martulli_2025 (fibre orientation topic; none of these names this package).
- training-data: none
- pipeline-stages: O (fibre orientation fields); F-adjacent gradient filtering
- stated-constraints: parameters sigma and rho are user-chosen scalars (README)
- stages: O
- data-levels: D2–D3
- found: 2026-11-13 search "structure tensor fibre orientation python" lead from T06 fibre entries; clone

### highdicom
- url: https://highdicom.readthedocs.io; repo: https://github.com/ImagingDataCommons/highdicom; clone: clones/github.com__ImagingDataCommons__highdicom
- what: Pure-Python package on top of pydicom for reading DICOM images (frames, spatial arrays) and writing derived DICOM objects (segmentations, parametric maps, structured reports, annotations, secondary captures, legacy-converted enhanced CT). Medical origin; relevant here as a DICOM encode/decode route, as named in a P0 entry about DICONDE-style data.
- licence: MIT (file: LICENSE, "Copyright 2020 MGH Computational Pathology"); extra-terms: none found
- version-checked: v0.29.0 (tag), HEAD a04ad77 on 2026-11-13; first-release: first commit 2019; last-activity: 2026-11-13
- language/runtime: Python; build: pyproject
- interfaces: library (Python)
- os: platform independent; hardware: CPU
- dependencies-of-note: pydicom >= 3.0.1, numpy, pillow, pyjpegls; optional libjpeg codecs
- packaging: PyPI (`highdicom`)
- reproducibility: tagged releases; DICOM UID generation functions in uid.py
- io-formats: DICOM (pixel data with several transfer syntaxes), DICOM SEG, SR, parametric maps, annotations
- algorithms: none (data model and encoding). Corpus: highdicom-python-library-dicom-annotations_bridge_2021, dicom-ps3_nema_2026, iso-12052-dicom_iso_2026 (P0-04).
- training-data: none
- pipeline-stages: I/O for D1–D3 and for segmentation results (J outputs)
- stated-constraints: DICOM-centric; no industrial (DICONDE-specific) modules listed among the source directories
- stages: I/O (stage-map extension), J (segmentation storage)
- data-levels: D1–D3
- found: 2026-11-13 clone (P0-04 / T-track implementations-mentioned)

### Geant4
- url: https://geant4.web.cern.ch; repo: https://gitlab.cern.ch/geant4/geant4 and https://github.com/Geant4/geant4 (mirror); clone: none (recorded from the licence page and tag list; source tree not cloned)
- what: C++ toolkit (Geant4 Collaboration, CERN-hosted) for Monte Carlo transport of particles through matter, including photon interactions relevant to X-ray transmission, scatter and detector simulation; basis of GATE.
- licence: Geant4 Software License, Version 1.0 (28 June 2006), a custom licence (no SPDX id assigned by the page read; OSI status not stated on the page); permits use, modification and redistribution in source and binary form, non-exclusive; extra-terms: copyright notice and licence text must be reproduced; acknowledgement sentence required in user documentation; project names may not be used to endorse products without permission; modified redistributions must be distinguished from the original; modifications that are published or distributed are licensed to the Collaboration; automatic termination for non-compliance; one further clause concerns the § 4.2 excluded class and is not described here
- version-checked: tags v11.4.3 (latest stable tag) and v11.5.0.beta on 2026-11-13 (git ls-remote); first-release: not checked (licence page: established for release 8.1, 2006); last-activity: not checked
- language/runtime: C++; build: CMake
- interfaces: library (C++); Python bindings exist in other projects (GATE 10 wraps it)
- os: Linux, macOS, Windows (not checked on this pass); hardware: CPU, MPI/multithreaded
- dependencies-of-note: CLHEP (bundled option), data sets of cross sections downloaded separately (not checked)
- packaging: source tarballs, conda-forge, container images (not checked)
- reproducibility: tagged releases; physics-list and dataset versions affect results
- io-formats: user-defined; ROOT/CSV through analysis managers
- algorithms: photon and electron physics models (Livermore, Penelope, standard EM options named in the corpus P0-08 lead); not read in code on this pass. Corpus: monte-carlo-xray-interactions-sample-detector-ct_chyba_2009 (P0-08, Monte Carlo simulation topic).
- training-data: none
- pipeline-stages: A (simulation-based planning); simulation for uncertainty (T11 lead)
- stated-constraints: licence conditions above
- stages: A
- data-levels: D0
- found: 2026-11-13 WebFetch of geant4.web.cern.ch licence page (robots.txt has no disallow; no tdmrep reservation); git ls-remote; P0-08 hand-off

### xraylib
- url: https://github.com/tschoonj/xraylib (documentation on the project wiki); repo: same; clone: clones/github.com__tschoonj__xraylib
- what: C library with bindings for X-ray interaction data: cross sections (photoelectric, Rayleigh, Compton, total), fluorescence yields, line energies, edge energies and attenuation coefficients for elements and compounds. Used by spectrum and simulation tools as a data source. Authors: Golosio, Brunetti, Sanchez del Rio, Schoonjans, Ikonen.
- licence: BSD-3-Clause-style (file: license_all.txt, "Copyright (c) 2009, Bruno Golosio, Antonio Brunetti, Manuel Sanchez del Rio, Tom Schoonjans and Teemu Ikonen"; license_teemu.txt and license_tom.txt are per-author copyright notices; windows/License.rtf); extra-terms: contributors' names may not be used to endorse derived products
- version-checked: xraylib-4.3.0 (tag), HEAD 17c3e72 on 2026-11-13; first-release: first commit 2009; last-activity: 2026-10-06
- language/runtime: C core (meson and autotools builds) with bindings for Python, Fortran, Java, Lua, Perl, PHP, Ruby, IDL, Pascal, C++; build: meson / autotools
- interfaces: library (C, Python, many others)
- os: Linux, macOS, Windows (windows/ directory; not re-read); hardware: CPU
- dependencies-of-note: none heavy (Cython-free Python wrapper per pyproject not examined)
- packaging: PyPI (`xraylib`, badge in README), conda-forge, distribution packages (not re-checked)
- reproducibility: tagged releases; data tables in the source tree; data version changes between releases are recorded in Changelog
- io-formats: compiled-in or shipped tables
- algorithms: tabulated cross-section data with interpolation; compound and mixture helpers. Corpus: material-composition-compendium-radiation-transport_detwiler_2021 (T03, material data), spektr3-tasmics-toolkit_punnoose_2016 (uses NIST XCOM values; a different data route).
- training-data: none
- pipeline-stages: A, B (attenuation coefficients for beam-hardening models and simulators)
- stated-constraints: none beyond README
- stages: A, B
- data-levels: D0
- found: 2026-11-13 clone (data library behind simulation and spectrum tools; found while checking spectrum generators)

### CGAL (meshing and surface-processing packages)
- url: https://www.cgal.org; repo: https://github.com/CGAL/cgal; clone: none (a partial clone did not finish; licence files and package list read through raw.githubusercontent.com and one REST request)
- what: C++ computational-geometry library, header-only since version 5.0. Here only the surface and mesh side is recorded: surface reconstruction from points, mesh generation from labelled 3D images, polygon mesh processing, simplification and segmentation. Geometry-fitting and other packages are T11 leads.
- licence: per-file GPL-3.0-or-later or LGPL-3.0-or-later (file: Installation/LICENSE names both; Installation/LICENSE.GPL and LICENSE.LGPL hold the texts; the licence of each package is stated in its files, not read per package here); BSL-1.0 for a few files taken from Boost (Installation/LICENSE.BSL); CORE and ImageIO under LGPL; ETH random-forest code under an MIT-like licence (LICENSE.RFL); examples and non-distributed files without notice under CC0-1.0; extra-terms: Installation/LICENSE states commercial licences for all or parts of CGAL are obtainable from the vendor GeometryFactory (a statement of availability, not read further)
- version-checked: releases v6.2 and v6.2.1 (git ls-remote tags) on 2026-11-13; first-release: not checked; last-activity: not checked
- language/runtime: C++ templates (header-only); build: CMake
- interfaces: library (C++; Python bindings exist as a separate project, not surveyed)
- os: Linux, macOS, Windows; hardware: CPU (TBB parallel options)
- dependencies-of-note: Boost, GMP, MPFR (exact arithmetic); Eigen for some packages
- packaging: source tarballs (twice-yearly releases, per README), conda-forge, distribution packages
- reproducibility: release tarballs are the primary distribution vehicle (README); exact-arithmetic kernels are part of the design (stated in manual, not read)
- io-formats: OFF, PLY, OBJ, STL, VTK, point-set formats; labelled 3D images through ImageIO (INR and others)
- algorithms (packages listed in repository root): Poisson_surface_reconstruction_3, Advancing_front_surface_reconstruction, Scale_space_reconstruction_3, Alpha_wrap_3, Mesh_3 (meshes from labelled images and implicit domains), Surface_mesher, Polygon_mesh_processing (repair, hole filling, remeshing, self-intersection handling), Surface_mesh_simplification (edge collapse), Surface_mesh_segmentation, Surface_mesh_approximation, Point_set_processing_3 (outlier removal, smoothing, normal estimation), Optimal_transportation_reconstruction_2. Corpus: screened-poisson-surface-reconstruction_kazhdan_2013, surface-simplification-quadric-error-metrics_garland_1997, polygon-mesh-repairing-application-perspective_attene_2013, manifoldplus-watertight-manifold-triangle-soups_huang_2020, survey-surface-reconstruction-point-clouds_berger_2017 (surface and repair topics; mapping of package to paper not read in code).
- training-data: none
- pipeline-stages: K (surface reconstruction, repair, simplification, outlier removal, meshing of segmented volumes)
- stated-constraints: licence is per file and package; commercial alternative exists (above)
- stages: K
- data-levels: D2→D4
- found: 2026-11-13 raw.githubusercontent.com and GitHub contents API (1 request); named in the task list
