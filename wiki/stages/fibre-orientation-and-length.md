[Home](../README.md) › [Stages](README.md) › [O — Defects, voids and fill](O-defects-voids-fill.md) › Fibre orientation and length

# Fibre orientation and length

In a [fibre-reinforced polymer](../glossary/f.md#fibre-reinforced-polymer) the direction and length of the fibres set stiffness and strength, so CT is used to measure them inside moulded parts.
Two kinds of method exist: texture methods that read an average direction from the [grey values](../glossary/g.md#grey-value), and tracking methods that find each fibre and so also give its length.

## In brief

- Texture-based methods, such as the [structure tensor](../glossary/s.md#structure-tensor), give a [fibre orientation tensor](../glossary/f.md#fibre-orientation-tensor) and work when single fibres are not resolved.
- [Individual-fibre tracking](../glossary/i.md#individual-fibre-tracking) gives position, direction and length of each fibre but needs finer voxels.
- Stated [resolution](../glossary/r.md#resolution) needs range from about 2–3 voxels per fibre diameter to 5 or more.
- Length results are more sensitive to resolution than orientation results.
- Every source builds its ground truth by hand or from another measurement; synthetic ground truth is named as future work.
- Open code exists for structure-tensor orientation; none was found for individual-fibre tracking.

## Two families of method

- A 2026 review groups CT methods for short-fibre composites into two families [Utu & Utu 2026](../sources/f/fibre-architecture-digital-twins-sfrp-review_utu_2026.md).
  - Texture-based: local structure tensors from image gradients, averaged into orientation tensors; fast and robust, and usable when fibres are not resolved one by one.
  - Individual-fibre: segment, separate touching fibres and trace centre lines; this gives length, curvature and position.
- The review notes that about 1 µm voxels are typical for single glass fibres, and that carbon fibres are harder (thinner, lower contrast).
- It also notes that different algorithms give different orientations on the same data, and that a small scanned region may not represent the part.
- It names as obstacles the scarcity of paired process, microstructure and property data, and the lack of [uncertainty](../glossary/u.md#uncertainty) propagation across scales.

## Accuracy of single-fibre extraction and of orientation

- Polypropylene with 30 wt % glass fibre (12.5 µm diameter) was scanned at 1, 2 and 3 µm voxels [Salaberger et al. 2015](../sources/f/fibre-orientation-accuracy-xct_salaberger_2015.md).
  - Ground truth: cylinders fitted by hand to every fibre in small cut-outs.
  - The share of correctly extracted fibres was 97.2, 93.7 and 76.9 %.
  - Error types: one fibre split in two, two fibres wrongly joined, short fibres lost.
  - The diagonal values of the orientation tensor barely changed across these [voxel sizes](../glossary/v.md#voxel-size).
- Through a 2 mm moulded sheet, tensors at 21 depths were compared with polishing, plasma etching and optical ellipse fitting.
  - Mean tensor values from CT and sectioning differed by less than 0.007.
- Stated limits: the length distribution is more sensitive to resolution than orientation; at 3 µm touching fibres blur; one material only.

## Tracking at low resolution

- A tracking method for short-fibre composites works at about 2.8 voxels per fibre diameter (3.62 µm voxels) and up to 30 vol % fibre [Martulli et al. 2025](../sources/f/fibre-length-orientation-automated-microct-sfrp_martulli_2025.md).
  - Brightness is rescaled per sub-volume; the smallest eigenvalue of the [Hessian matrix](../glossary/h.md#hessian-matrix) separates fibre from matrix voxels.
  - Start points are centred on the fibre; the direction is refined by cone searches of shrinking angle, and a cylinder check rejects false fibres.
  - Tracking is repeated from different start points, and fibres found often enough are kept; detected fibres are not erased, to spare crossing neighbours.
- The detection rate relative to the nominal fibre content was 94–111 % over five glass-fibre polyamide specimens.
  - Orientation differed from a commercial analysis by about 6 %; the [fibre length distribution](../glossary/f.md#fibre-length-distribution) agreed with an earlier count of about 1000 fibres per specimen.
- Stated limits: straight fibres only (below about 1 mm); the fibre diameter is an input; [validation](../glossary/v.md#validation) against other measurements only.
- The code's availability is not stated.

## Orientation over large parts

- Regions of a large glass-fibre part were scanned as [region-of-interest CT](../glossary/r.md#region-of-interest-ct) at several voxel sizes [Baranowski et al. 2020](../sources/l/local-fibre-orientation-roi-ct_baranowski_2020.md).
  - A structure-tensor method gave orientation tensors per region at about 3 voxels per fibre diameter.
  - The regions were analysed separately; the volumes were not fused.
- In carbon-fibre composites, ply misalignment was seen at 0.75 µm voxels; fibre-scale imaging first needed a [synchrotron](../glossary/s.md#synchrotron) and was later confirmed on lab systems [Sietins et al. 2022](../sources/m/material-evaluation-xct-book-chapter_sietins_2022.md).

## Segmentation of fibre beds

- Four networks (2D and 3D U-Net, 2D and 3D Tiramisu) segmented fibres in unidirectional ceramic-composite fibre beds [de Siqueira et al. 2021](../sources/f/fibre-segmentation-unidirectional-beds-fcn_siqueira_2021.md).
  - Training data: slices of two samples with reference labels made by a semi-supervised method published with the data; the scans came from a synchrotron.
  - [Dice](../glossary/d.md#dice-score) and Matthews coefficients were above 92.28 ± 9.65 % and up to 98.42 ± 0.03 %, measured against that reference.
  - The networks sometimes separated fibres that the reference missed; separating single fibres afterwards is not covered.
  - The authors released their pipeline under a stated [permissive licence](../glossary/p.md#permissive-licence); the repository was not read.

## Reference data and reference objects

- A public multimodal data set shows one region of a unidirectional glass-fibre bundle in optical and electron microscopy and in four CT scans [Emerson et al. 2018](../sources/m/multimodal-ud-gfrp-dataset_emerson_2018.md).
  - Pixel sizes run from 0.18 to 2.81 µm, so a fibre-detection method can be checked against finer modalities.
- A dismountable [reference object](../glossary/r.md#reference-defect) holds 41 single glass fibres of 0.076–4.2 mm, calibrated optically, between layers cut from a real part [Zanini & Carmignato 2019](../sources/f/fibre-length-measurement-xct-composites_zanini_2019.md).
  - CT at 3 µm voxels measured them with an expanded uncertainty of 8.7 µm; most deviations were below 7 µm.
  - Evaluation was manual; automatic length tools had not yet been checked with the object.

## Open-source tools

- [structure-tensor](../software/structure-tensor.md) (MIT): 2D and 3D structure tensors with eigenvalues and eigenvectors per voxel; the user sets the two smoothing scales.
  None of the fibre papers names this package.
- Not found as open code: individual-fibre tracking.

## Gaps and open questions

- Ground truth for single short fibres is built by hand or from other measurements in every source; synthetic ground truth is named as future work.
- Not read: a comparison of orientation algorithms (Pinter et al. 2018), single-fibre [segmentation](../glossary/s.md#segmentation) for unidirectional composites (Emerson et al. 2017) and fibre length from CT (Teszmann et al. 2010).
- No source propagates the uncertainty of measured orientation or length into property predictions.

## See also

- [Defects, voids and fill (stage O)](O-defects-voids-fill.md) — the parent stage page.
- [Wall thickness and warpage](wall-thickness-and-warpage.md) — warpage of fibre-composite parts.
- [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md) — reference objects for fibres and pores.
- [Composite defects](../topics/defects-by-material-and-process/composite-defects.md) — fibre-path defects and voids in composites.
- [Polymer and elastomer moulding defects](../topics/defects-by-material-and-process/polymer-and-elastomer-moulding-defects.md) — defects of injection-moulded thermoplastics.

## Sources

- [Baranowski et al. 2020](../sources/l/local-fibre-orientation-roi-ct_baranowski_2020.md) — Local Fiber Orientation from X-ray Region-of-Interest Computed Tomography of large Fiber Reinforced Composite Components
- [de Siqueira et al. 2021](../sources/f/fibre-segmentation-unidirectional-beds-fcn_siqueira_2021.md) — A reusable pipeline for large-scale fiber segmentation on unidirectional fiber beds using fully convolutional neural networks
- [Emerson et al. 2018](../sources/m/multimodal-ud-gfrp-dataset_emerson_2018.md) — A multimodal data-set of a unidirectional glass fibre reinforced polymer composite
- [Martulli et al. 2025](../sources/f/fibre-length-orientation-automated-microct-sfrp_martulli_2025.md) — Fully automated measurement of the spatial distribution of both fibre length and orientation from micro-CT images of short fibre reinforced polymers
- [Salaberger et al. 2015](../sources/f/fibre-orientation-accuracy-xct_salaberger_2015.md) — Assessment of accuracy of fibre orientation measurement using X-ray computed tomography
- [Sietins et al. 2022](../sources/m/material-evaluation-xct-book-chapter_sietins_2022.md) — Material Evaluation Using X-ray Computed Tomography (book chapter manuscript; DEVCOM Army Research Laboratory and NASA Goddard)
- [structure-tensor](../software/structure-tensor.md)
- [Utu & Utu 2026](../sources/f/fibre-architecture-digital-twins-sfrp-review_utu_2026.md) — From Fiber Architecture to Digital Twins: Characterization, Orientation Modeling, and Artificial Intelligence in Short Fiber-Reinforced Polymer Composites
- [Zanini & Carmignato 2019](../sources/f/fibre-length-measurement-xct-composites_zanini_2019.md) — Enhancing fiber length measurements performed by X-ray computed tomography for improving the production quality of composite materials

## Built from

- [areas/T06/digest.md](../../areas/T06/digest.md) — overview; topic 4; gaps; cross-references
- [overviews/T12.md](../../overviews/T12.md) — § 2.5 row O; § 3.3 step 12; § 4.3 (fibre rows); § 6.4
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T06 (fibre length)
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table (structure-tensor)

<!-- referenced-by:start -->
## Referenced by

- [Composite defects](../topics/defects-by-material-and-process/composite-defects.md)
- [Defect type coverage](../threads/defect-type-coverage.md)
- [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md)
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: H](../glossary/h.md)
- [Glossary: I](../glossary/i.md)
- [Glossary: S](../glossary/s.md)
- [Material and defect coverage](../threads/material-and-defect-coverage.md)
- [Polymer and elastomer moulding defects](../topics/defects-by-material-and-process/polymer-and-elastomer-moulding-defects.md)
- [Processing stages](README.md)
<!-- referenced-by:end -->
