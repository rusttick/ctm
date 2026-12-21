[Home](../README.md) › [Glossary](README.md) › N

# Glossary: N

### N5

*Also: N5 format*

A chunked N-dimensional array container in which groups are directories with JSON attributes and each chunk is a file with a small big-endian header. [N5 specification](../sources/n/n5-specification_saalfeld_2026.md)

Main article: [Chunked array stores: Zarr, OME-Zarr and N5](../topics/ct-data-formats/chunked-array-stores.md)

### National metrology institute

*Also: national metrology institutes; national measurement institute*

A country's institute that keeps the national measurement standards and passes traceability to calibration laboratories. (general definition)
One such institute's report sets requirements for uncertainty from machine learning. [NPL MS 34](../sources/u/uncertainty-evaluation-machine-learning_thompson_2022.md)

Main article: [Traceability and the calibration hierarchy](../topics/uncertainty-and-conformity/traceability-and-calibration-hierarchy.md)

### Nelder-Mead method

*Also: Nelder-Mead; Nelder-Mead simplex; downhill simplex*

A search method that finds a minimum or maximum by moving a set of trial points without using derivatives. (general definition)
One CT planning framework used it over the part's rotations, translations and distance from the source. [Vidal et al. 2024](../sources/x/xray-simulation-gvxr-ct-setup_vidal_2024.md)

Main article: [Scan planning (stage A)](../stages/A-scan-planning.md)

### Neutral format

*Also: neutral formats; neutral file; neutral files; native format; native CAD; viewable format; viewable; viewables*

In US defence practice, a format for exchange between machines, such as STEP, IGES or STL; native formats are those of the authoring system, viewable formats are for people. [US Army DEVCOM Armaments Center 2024](../sources/m/mil-std-31000-tdps-acquisition_windham_2024.md)

Main article: [JT, IGES and 3D PDF](../topics/cad-and-pmi-inputs/lightweight-and-legacy-cad-formats.md)

### NeXus

*Also: NeXus format; NeXus base class; base class; base classes; application definition; application definitions; NXDL*

A data format for neutron, X-ray and muon experiments built on HDF5: a group hierarchy, optional named fields (base classes) and per-technique required content (application definitions). [Könnecke et al. 2015](../sources/n/nexus-data-format_koennecke_2015.md)

Main article: [HDF5, NeXus and Data Exchange](../topics/ct-data-formats/hdf5-nexus-and-data-exchange.md)

### NIfTI

*Also: NIfTI-1; NIfTI-2; .nii*

A neuroimaging volume format with two affine voxel-to-world mappings and a value slope and intercept; NIfTI-2 widens the header to 64-bit sizes. [Cox 2004](../sources/n/nifti-1-data-format_cox_2004.md) [NIfTI-2 definition](../sources/n/nifti-2-format_nifti_2011.md)

Main article: [RAW volumes and volume headers](../topics/ct-data-formats/raw-and-volume-headers.md)

### NN-FDK

*Also: neural-network FDK*

A reconstruction that keeps the FDK structure but replaces its fixed filter by a small neural network fed with several filtered back-projections per voxel.
It is trained on pairs of low- and high-quality reconstructions of similar objects. [Lagerwerf et al. 2020](../sources/n/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Noise power spectrum

*Also: NPS; noise power; noise power spectra*

How the noise in an image is spread over spatial frequencies.
One micro-CT study measured it in one, two and three dimensions from the difference of two identical scans. [Ghani et al. 2017](../sources/n/noise-power-micro-ct-system_ghani_2017.md)

Main article: [Measuring resolution and noise](../stages/resolution-and-noise-measurement.md)

### Noise2Inverse

A self-supervised denoising method for tomography: the projections are split into subsets, each is reconstructed, and a network learns to predict one sub-reconstruction from the others. [Hendriksen et al. 2020](../sources/n/noise2inverse-denoising-tomography_hendriksen_2020.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Nominal property

*Also: nominal properties; examination; examinand; examined value; nominal scale; 名義的性質*

A property that has no magnitude, such as a class or a yes-or-no state; the draft fourth edition of the VIM calls its evaluation an examination. [VIM4 draft (2023)](../sources/v/vim4-2cd-vocabulary-metrology_jcgm_2023.md)
Japanese accreditation practice treats such results as qualitative and asks for controlled conditions instead of an uncertainty. [JAB RL340](../sources/m/measurement-uncertainty-testing-jab-rl340_jab_2022.md)

Main article: [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md)

### Nominal–actual comparison

*Also: nominal-actual comparison; nominal-to-scan deviation; deviation to CAD; deviation map; CAD comparison*

Comparing measured surface points with the CAD model after alignment, usually as a colour map of the deviation at each point. (general definition)
One warpage study computes the deviation at each mesh vertex along the surface normal, which fails for large distortions. [Martin et al. 2021](../sources/w/warpage-metrics-composite-components_martin_2021.md)

Main article: [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md)

### Non-binary statement of conformity

*Also: non-binary statements; non-binary decision rule; conditional pass; conditional fail; binary statement; binary decision rule*

A statement of conformity with more than two outcomes, such as pass, conditional pass, conditional fail and fail, set by guard bands around the tolerance limit. [ILAC-G8](../sources/d/decision-rules-statements-conformity_ilac_2019.md)

Main article: [Statements of conformity and guard bands in practice](../topics/uncertainty-and-conformity/statements-of-conformity-in-practice.md)

### Non-destructive testing

*Also: NDT; NDE; non-destructive evaluation; nondestructive testing; nondestructive evaluation; non-destructive inspection; Zerstörungsfreie Prüfung; ZfP; 无损检测; 비파괴검사*

Inspecting a part for flaws without damaging it, by X-ray, ultrasound, eddy currents and similar methods. (general definition)
One review argues that its result is an indication rather than a measured value, so detection uncertainty is the relevant quantity. [Grześkowiak 2024](../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md)

Main article: [Probability of detection](../stages/probability-of-detection.md)

### Non-determinism

*Also: nondeterminism; non-deterministic; build non-determinism; implementation noise; algorithmic noise; deterministic training*

Variation between runs of the same program on the same inputs; in builds it comes from hash-table iteration order, file-system ordering, randomness, uninitialised memory and parallelism. [Lamb & Zacchiroli 2022](../sources/r/reproducible-builds-supply-chains_lamb_2022.md)
In neural-network training, noise from libraries and hardware ("implementation noise") was found substantial on its own. [Zhuang et al. 2022](../sources/r/randomness-neural-network-training-tooling_zhuang_2022.md)

Main article: [Non-determinism in GPUs and learned components](../topics/reproducibility-and-archival/gpu-and-machine-learning-non-determinism.md)

### Non-local means

*Also: NLM; non-local-means; NLM filter; non-local means filter*

A patch-based denoising filter that compares small blocks of voxels within a search window and uses a noise estimate and a smoothing parameter. [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Non-rigid part

*Also: non-rigid parts; free state; free-state condition; restrained condition; NR; estado libre*

A part that must be held in a stated restraint during inspection because it deforms under its own weight or handling; ISO 10579 marks such requirements NR. [ISO 10579:2010](../sources/i/iso-10579-non-rigid-parts_iso_2010.md)

Main article: [Geometrical tolerances and their modifiers](../topics/tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md)

### Non-rigid registration

*Also: deformable registration; non-rigid; displacement field; displacement fields*

Registration that lets the shape deform, giving a displacement for every point or voxel instead of one rigid transformation. [Chand et al. 2025](../sources/d/dl-3d-volume-correlation-am-xct_chand_2025.md) [Myronenko & Song 2010](../sources/c/coherent-point-drift-registration_myronenko_2010.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Nonconformance

*Also: nonconformances; nonconformity; nonconformities; nonconforming*

A failure of a product or process to meet a requirement. (general definition)
In aerospace FAI it is recorded on the characteristic form and followed by corrective action and a partial or full new FAI. [SJAC 9102C draft](../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md)

Main article: [Steps of a first article inspection](../topics/first-article-inspection/fai-process-steps.md)

### Nonconformance report

*Also: NCR; NCRs; nonconformance reports*

A document that records a nonconformance and its disposition. (general definition)
Space AM production reports refer to nonconformance reports and requests for waiver. [ECSS-Q-ST-70-80C](../sources/e/ecss-q-st-70-80c-metallic-pbf-space_ecss_2021.md)

Main article: [Record and document requirements by sector](../topics/report-formats/sector-record-requirements.md)

### Normal vector

*Also: normal; normals; surface normal; oriented normals; normal estimation*

The direction perpendicular to a surface at a point. (general definition)
Poisson reconstruction needs normals with a consistent orientation; one source estimates them by weighted fitting. [Kazhdan & Hoppe 2013](../sources/s/screened-poisson-surface-reconstruction_kazhdan_2013.md) [Ben-Shabat & Gould 2020](../sources/d/deepfit-surface-fitting-weighted-least-squares_ben-shabat_2020.md)

Main article: [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md)

### Normal-space sampling

*Also: normal-space-directed sampling*

Choosing the points used by iterative closest point so that their surface normals are spread evenly over all directions; it helps on nearly flat surfaces with small features. [Rusinkiewicz & Levoy 2001](../sources/i/icp-variants-efficient_rusinkiewicz_2001.md)

Main article: [Point-set registration: ICP and global methods](../stages/point-set-registration.md)

### Normalised error

*Also: E_n; E_n value; normalized error*

A score that divides the difference between two results by their combined expanded uncertainty; a magnitude up to 1 counts as agreement. (general definition)
It was used to check CT uncertainties against calibrated values and, in a European project, to compare uncertainty methods. [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md) [Frese et al. 2022](../sources/e/eucom-d3-d4-report_euramet_2022.md)

Main article: [Experimental uncertainty routes](../stages/experimental-uncertainty-routes.md)

### Normalised root-mean-square error

*Also: NRMSE; RMSE; root-mean-square error*

The square root of the mean squared difference between a result and a reference, divided by a normalising value; lower means closer. (general definition)

### Normalised signal-to-noise ratio

*Also: SNRN; normalized SNR; normalised SNR*

Signal-to-noise ratio scaled by the basic spatial resolution, so that detectors with different pixel sizes can be compared; radiography standards set minimum values. [Ewert & Zscherpel 2014](../sources/d/digital-radiography-minimum-requirements_ewert_2014.md) [ISO 17636-2](../sources/i/iso-17636-2-digital-radiography-welds_iso_2022.md)

Main article: [X-ray detector physics](../topics/xray-physics-and-material-limits/xray-detector-physics.md)

### NRRD

*Also: nearly raw raster data; .nrrd; .nhdr*

A plain-text header format for N-dimensional rasters, with fields for spacing, origin, directions and per-axis cell or node centring. [NRRD definition (Kindlmann)](../sources/n/nrrd-format-definition_kindlmann_2005.md)

Main article: [RAW volumes and volume headers](../topics/ct-data-formats/raw-and-volume-headers.md)

### Nuisance parameter

*Also: nuisance parameters*

A quantity that must be estimated along with the wanted ones but is not of interest itself. (general definition)
In one geometry calibration the unknown pose of the reference object enters as nuisance parameters, so it need not be aligned. [Ferrucci et al. 2018b](../sources/g/geometry-calibration-reprojection-simulated_ferrucci_2018.md)

Main article: [Scale correction (stage G)](../stages/G-scale-correction.md)

### Null-space data generation

*Also: null-space method; null-space perturbation; reference pair; reference pairs*

A way to make test data for fitting software with a known best fit: points are moved off a chosen element so that the optimality conditions still hold for it. [Cox & Forbes 1999](../sources/s/strategies-testing-form-assessment-software_cox_1999.md)
A data set together with its known result is called a reference pair. [Cox et al. 2001](../sources/v/validation-cmm-form-assessment-software_cox_2001.md)

Main article: [Reference data and testing of fitting software](../stages/fitting-software-reference-data.md)

### NURBS

*Also: non-uniform rational B-spline; B-spline; B-spline surface; NURBS surface; NURBS surfaces*

A smooth curve or surface defined by control points, weights and knot vectors; most CAD systems describe free-form faces this way. (general definition)
The closest point on a NURBS surface is found by iteration from a start point. [Beer 2022](../sources/g/geometrical-operations-nurbs-surfaces_beer_2022.md)

Main article: [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md)

### NXtomo

*Also: NXtomoproc; image_key*

The NeXus application definition for raw tomography data: a frame stack whose frames are marked as projection, flat, dark or invalid, with a rotation angle each. [NXtomo definition](../sources/n/nxtomo-application-definition_niac_2026.md)
NXtomoproc is its counterpart for a reconstructed volume.

Main article: [HDF5, NeXus and Data Exchange](../topics/ct-data-formats/hdf5-nexus-and-data-exchange.md)
