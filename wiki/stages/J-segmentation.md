[Home](../README.md) › [Stages](README.md) › J — Segmentation

# Segmentation (stage J)

[Segmentation](../glossary/s.md#segmentation) divides a CT volume into regions, one for each material or phase, such as metal, plastic, fibre, matrix and air or pores.
Multi-material parts, phase fractions and many later measurements need these labels, and a wrong label moves every quantity computed from it.

Previous: [stage I (surface determination)](I-surface-determination.md) · Next: [stage K (surface representation)](K-surface-representation.md) · Works on: [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md)

## In brief

- Methods fall into families: statistics of the [grey values](../glossary/g.md#grey-value), graphs and seeds, regions, learned networks, and dual-energy decomposition.
- Several families give a probability per [voxel](../glossary/v.md#voxel) for each class instead of a hard label.
- Mixture models with blurred interfaces read phase fractions, blur and noise straight from the unsegmented histogram.
- Learned methods range from no labels at all to about a thousand labelled images; their training data are mostly medical or from materials science.
- Almost no source measures how segmentation affects dimensional results.
- No source carries segmentation [uncertainty](../glossary/u.md#uncertainty) into surface position or into a measured dimension.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): all D2 options on one's own reconstruction.
  In addition, [joint reconstruction](../glossary/j.md#joint-reconstruction) and segmentation with a Bayesian prior, and reconstruction on a mask made from the [CAD model](../glossary/c.md#cad-model).
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): all D2 options on one's own reconstruction.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): mixture models with blurred interfaces; transition-band workflows; noise-aware [random walker](../glossary/r.md#random-walker); [graph cuts](../glossary/g.md#graph-cut); watershed hierarchies;
  [Markov random field](../glossary/m.md#markov-random-field) losses; learned networks; calibrated or conformal per-voxel probabilities; image-domain dual-energy decomposition.
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2. Families built on a noise model (random-walker weights, mixtures) assume unfiltered noise [Drees et al. 2022](../sources/n/noise-model-aware-random-walker-segmentation_drees_2022.md).
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): not applicable. Grey values are lost.

## Method families

### Grey-value statistics

- A [Gaussian mixture model](../glossary/g.md#gaussian-mixture-model) describes the histogram as one Gaussian per phase.
  The blurred interface variant adds components for voxels on blurred interfaces [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md).
  - Fitted to the unsegmented volume with its gradient magnitudes, it gives [volume fractions](../glossary/v.md#volume-fraction), interface areas, blur width and noise level.
  - Segmentation is optional: the fit supplies per-voxel probabilities, with fewer interface errors than a plain mixture model.
  - Fractions were more accurate than with a plain mixture, especially for minor phases; data and limits are on [stage H (interpolation and sampling)](H-interpolation.md).
- A workflow for three or more phases handles the [transition band](../glossary/t.md#transition-band), where blurred edges between two phases mimic the grey value of a third
  [West et al. 2017](../sources/u/unsupervised-multiphase-segmentation-workflow_west_2017.md).
  - Transition pixels are set aside; pure regions get a [global threshold](../glossary/g.md#global-threshold) or a Gaussian mixture; transition pixels are assigned last.
  - On synthetic images with typical noise, misclassification was 0.69–1.48 % and area differences 0.01–0.74 % per class.
  - It was shown on 2D slices of moist sand; it needs enough pure pixels for the global step.
- Thresholds such as the [Otsu method](../glossary/o.md#otsu-method) are on [stage I (surface determination)](I-surface-determination.md).

### Graphs and seeds

- The random walker starts from [seeds](../glossary/s.md#seed) placed by a user and gives each pixel a probability for each class
  [Drees et al. 2022](../sources/n/noise-model-aware-random-walker-segmentation_drees_2022.md).
  - This paper derives the edge weights from a noise model through the [Bhattacharyya coefficient](../glossary/b.md#bhattacharyya-coefficient), replacing a Gaussian weight with a critical scale parameter.
  - Weights are derived for Poisson noise and for Gaussian noise with constant or signal-dependent variance.
  - On synthetic, MRI and microscopy images it scored on par with or better than the Gaussian-weight baseline, without a parameter search.
  - The noise model must be well defined; the entry notes that CT noise is roughly Poisson or signal-dependent Gaussian.
- A graph cut writes segmentation as an energy (a data term per voxel plus a smoothness term between neighbours) and solves it as a minimum cut; multi-label forms exist
  [Jensen et al. 2022](../sources/m/min-cut-max-flow-algorithms-review-vision_jensen_2022.md).
  - It benchmarks serial and parallel solvers, including 36 3D voxel-segmentation instances, on speed and memory only, not accuracy.
  - Results as stated: pseudoflow-type solvers did best overall among generic serial ones; the Boykov-Kolmogorov solver used least memory.
  - A grid-specialised commercial solver did best where it applied; no generic parallel solver came out ahead.
  - The solver implementations carry mixed licences, some restrictive per the authors.

### Regions and Markov random fields

- The [watershed](../glossary/w.md#watershed) is set on an edge-weighted graph in one theoretical framework [Najman 2011](../sources/u/ultrametric-watersheds-hierarchical-segmentations_najman_2011.md).
  - It proves that every [hierarchical segmentation](../glossary/h.md#hierarchical-segmentation) corresponds to an ultrametric watershed, so a whole hierarchy can be computed by a watershed.
  - This addresses the [over-segmentation](../glossary/o.md#over-segmentation) that a watershed without markers gives on noisy volumes; choosing a level needs an outside criterion.
  - Theory with 2D natural images; no CT data.
- A watershed on the gradient-magnitude image is part of one industrial CT surface workflow [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md); see [Surface determination (stage I)](I-surface-determination.md).
- A hidden Markov random field energy, a class likelihood plus a neighbourhood term, can serve as the loss of a network trained without labels
  [Grolig et al. 2025](../sources/h/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.md). Details are on [Learned segmentation](learned-segmentation.md).
- [Level sets](../glossary/l.md#level-set) and active contours were not collected as sources for this stage.

### Learned segmentation

- Networks such as the [U-Net](../glossary/u.md#u-net) segment slices or volumes after training on labelled examples; prompted [foundation models](../glossary/f.md#foundation-model) need no training.
- Architectures, results and training data are on [Learned segmentation](learned-segmentation.md).

### Dual-energy material decomposition

- Image-domain decomposition estimates per-voxel volume fractions of more than two materials from a low- and a high-energy volume
  [Ding et al. 2018a](../sources/i/image-domain-multi-material-decomposition-dect_ding_2017.md).
  - At most three materials per voxel are assumed, through sparsity; a regulariser couples the edges of the material images; fractions sum to one.
  - The output is a soft fraction map per material, not a hard label.
  - Error fell by 84.5 %, 99.5 % and 99.6 % against one baseline on three data sets, and noise by 52 % in the [phantom](../glossary/p.md#phantom) study.
  - Data were a digital phantom, a CT quality phantom and a patient pelvis. It needs the attenuation of each candidate material at both energies.
  - [Beam hardening](../glossary/b.md#beam-hardening) and [scatter](../glossary/s.md#scatter) in the input volumes are not treated.
- How far materials can be told apart is limited by physics:
  - In MeV [dual-energy](../glossary/d.md#dual-energy-ct) radiography, [Compton scattering](../glossary/s.md#scatter) dominates; only a broad split between high and low [atomic number](../glossary/a.md#atomic-number) is feasible
    [Gilbert et al. 2025](../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md).
  - With a [photon-counting detector](../glossary/p.md#photon-counting-detector) and two [energy thresholds](../glossary/e.md#energy-threshold), the overlap of iron and copper fell by about an order of magnitude against one threshold
    [Shibuya et al. 2025](../sources/p/photon-counting-ct-element-discrimination-cdte_shibuya_2025.md).

### Segmentation inside other stages

- A Gauss-Markov-Potts prior reconstructs and segments piecewise-constant parts together from [projections](../glossary/p.md#projection) [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md).
- A voxelised CAD model can serve as a mask for [sparse-view](../glossary/s.md#sparse-view-ct) reconstruction; the CAD is only an approximate prior [Bussy 2024](../sources/c/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.md).
- Multi-material [beam-hardening correction](../glossary/b.md#beam-hardening-correction) segments an initial reconstruction, and its quality matters [Cao et al. 2019](../sources/m/multi-material-beam-hardening-segmentation_cao_2019.md); see [Volume artefact correction (stage E)](E-volume-artefact-correction.md).

### Storing labels

- Label volumes can be stored in [OME-Zarr](../glossary/o.md#ome-zarr) [Moore et al. 2023](../sources/o/ome-zarr-cloud-optimized_moore_2023.md), as DICOM segmentation objects through [highdicom](../software/highdicom.md), or in the FAV voxel format,
  which holds material per voxel [JIS B 9442](../sources/j/jis-b-9442-fav-format_jsa_2019.md). Formats are on [CT data formats and metadata](../topics/ct-data-formats/README.md).

## Open-source tools

- [scikit-image](../software/scikit-image.md) (BSD-3-Clause): thresholds, watershed, random walker, Chan-Vese and active contours.
- [ITK](../software/itk.md) and [SimpleITK](../software/simpleitk.md) (Apache-2.0): level sets, watersheds, region growing, Markov random field classifiers.
- [MorphoLibJ](../software/morpholibj.md) (LGPL-3.0): marker-controlled watershed. [PoreSpy](../software/porespy.md) (MIT): watershed-based pore partitioning.
- [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md) (GPL-3.0, with a GPL-2.0 random-forest part): classifiers trained interactively from user labels.
- [msdnet](../software/msdnet.md) (MIT) and [nnU-Net](../software/nnu-net.md) (Apache-2.0; licences of pretrained weights not checked): see [Learned segmentation](learned-segmentation.md).
- The graph-cut benchmark code has mixed, unread licences. No open code was found for image-domain multi-material dual-energy decomposition.

## Uncertainty

- What this stage can produce: per-voxel class probabilities (random walker, mixtures), ensembles of plausible segmentations, calibrated probabilities and conformal sets.
  Details are on [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md).
- Where the chain breaks: no source propagates segmentation uncertainty into surface position or into a dimensional result with [traceability](../glossary/t.md#traceability).
- At [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md), segmentation and its uncertainty are lost with the grey values.

## Gaps and open questions

- Industrial multi-material and CAD-guided learned segmentation, and data-driven industrial dual-energy decomposition, are all behind walls (Weiss 2024; ECNDT and CTC 2023 papers; one benchmark data set).
- Not read: threshold comparisons for porous media (Iassonov 2009; Schlüter 2014); a threshold survey (Sezgin and Sankur); the original random-walker paper (no authorised copy); a 2024 industrial-CT level-set paper (blocked).
- Level sets and active contours for phases, Gaussian-process or Bayesian segmentation of CT, and segmentation-aware beam-hardening correction were not sourced.
- Open item: a graph-cut solver comparison (Boykov and Kolmogorov 2004) was reinstated after an exclusion and still waits to be recorded as an entry.
  Its authors' code is research-use only.
- Coverage is a first pass with one to three sources per family; it is not saturated.

## See also

- [Surface determination (stage I)](I-surface-determination.md) — thresholds and the surface of a single material.
- [Learned segmentation](learned-segmentation.md) and [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md) — sub-pages of this stage.
- [Multi-material interfaces](multi-material-interfaces.md) — interfaces between materials, dual-energy fusion and representation vocabulary.
- [Surface representation (stage K)](K-surface-representation.md) — turning labels into meshes, including multi-label interfaces.
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md) — segmentation of pores and defects.
- [Material discrimination, dual energy and photon counting](../topics/xray-physics-and-material-limits/material-discrimination-and-spectral-detection.md) — dual energy, photon counting and the limits of telling materials apart.
- [National standards for NDT image data](../topics/ct-data-formats/national-nde-data-standards.md) — national standards for NDT image data, including the voxel format that stores a material per voxel.
- [Chunked array stores: Zarr, OME-Zarr and N5](../topics/ct-data-formats/chunked-array-stores.md) — OME-Zarr and related stores, one way to keep label volumes.

## Sources

- [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md) — A physical model for microstructural characterization and segmentation of 3D tomography data
- [Bussy 2024](../sources/c/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.md) — Integration of a priori data to optimise industrial X-ray tomographic reconstruction
- [Cao et al. 2019](../sources/m/multi-material-beam-hardening-segmentation_cao_2019.md) — An improved segmentation method for multi-material beam hardening correction in industrial X-ray computed tomography
- [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) — Bayesian iterative reconstruction methods for 3D X-ray computed tomography
- [Ding et al. 2018a](../sources/i/image-domain-multi-material-decomposition-dect_ding_2017.md) — Image-domain multi-material decomposition for dual-energy CT based on correlation and sparsity of material images
- [Drees et al. 2022](../sources/n/noise-model-aware-random-walker-segmentation_drees_2022.md) — A Bhattacharyya coefficient-based framework for noise model-aware random walker image segmentation
- [Gilbert et al. 2025](../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md) — Advanced Methods for High Energy Radiography: Multi-energy radiography for materials discrimination feasibility report
- [Grolig et al. 2025](../sources/h/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.md) — Unsupervised segmentation of micro-CT scans of polyurethane structures by combining hidden-Markov-random-fields and a U-Net
- [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md) — Analysis and Visualization of Industrial CT Data
- [highdicom](../software/highdicom.md)
- [ITK](../software/itk.md)
- [Jensen et al. 2022](../sources/m/min-cut-max-flow-algorithms-review-vision_jensen_2022.md) — Review of serial and parallel min-cut/max-flow algorithms for computer vision
- [JIS B 9442:2019](../sources/j/jis-b-9442-fav-format_jsa_2019.md) — JIS B 9442:2019 — 3Dモデル用FAVフォーマットの仕様 (Specification of FAV format for 3D models)
- [Moore et al. 2023](../sources/o/ome-zarr-cloud-optimized_moore_2023.md) — OME-Zarr: a cloud-optimized bioimaging file format with international community support
- [MorphoLibJ](../software/morpholibj.md)
- [msdnet](../software/msdnet.md)
- [Najman 2011](../sources/u/ultrametric-watersheds-hierarchical-segmentations_najman_2011.md) — On the equivalence between hierarchical segmentations and ultrametric watersheds
- [nnU-Net](../software/nnu-net.md)
- [PoreSpy](../software/porespy.md)
- [scikit-image](../software/scikit-image.md)
- [Shibuya et al. 2025](../sources/p/photon-counting-ct-element-discrimination-cdte_shibuya_2025.md) — Discriminability of selected periods III–IV elements in photon-counting computed tomography using a pixelated CdTe detector
- [SimpleITK](../software/simpleitk.md)
- [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md)
- [West et al. 2017](../sources/u/unsupervised-multiphase-segmentation-workflow_west_2017.md) — Improved workflow for unsupervised multiphase image segmentation

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row J
- [areas/T07/digest.md](../../areas/T07/digest.md) — topics 1–5; cross-stage data-level needs; gaps; saturation; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 2.3 row J and the "J:" source list; § 3.3 step 8; § 3.4 step 7; § 3.5; § 4.1 row J; § 5.2; § 5.3 row on industrial multi-material segmentation; § 5.4; § 5.5; § 6.3
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T07; § 5.1 block T07
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; topic "Segmentation (J)"
- [STATUS.md](../../STATUS.md) — "Open items" (reinstated T07 items)

<!-- referenced-by:start -->
## Referenced by

- [Chunked array stores: Zarr, OME-Zarr and N5](../topics/ct-data-formats/chunked-array-stores.md)
- [CT data formats and metadata](../topics/ct-data-formats/README.md)
- [Defect detection and segmentation](defect-detection-and-segmentation.md)
- [Defects by material and process](../topics/defects-by-material-and-process/README.md)
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: H](../glossary/h.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: O](../glossary/o.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: T](../glossary/t.md)
- [Glossary: V](../glossary/v.md)
- [Glossary: W](../glossary/w.md)
- [Interpolation and sampling (stage H)](H-interpolation.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Learned segmentation](learned-segmentation.md)
- [Material and defect coverage](../threads/material-and-defect-coverage.md)
- [Material discrimination, dual energy and photon counting](../topics/xray-physics-and-material-limits/material-discrimination-and-spectral-detection.md)
- [Multi-material interfaces](multi-material-interfaces.md)
- [National standards for NDT image data](../topics/ct-data-formats/national-nde-data-standards.md)
- [Overview](../start/overview.md)
- [Pipeline from D2, steps 8 to 14](../data-levels/pipeline-from-d2-steps-8-to-14.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Reproducibility and archival](../topics/reproducibility-and-archival/README.md)
- [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md)
- [Surface determination (stage I)](I-surface-determination.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Surface representation (stage K)](K-surface-representation.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Wall thickness and warpage](wall-thickness-and-warpage.md)
- [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md)
<!-- referenced-by:end -->
