[Home](../README.md) › [Stages](README.md) › [I — Surface determination](I-surface-determination.md) › Multi-material interfaces

# Multi-material interfaces

Many parts join two materials, such as a metal insert in a plastic housing, and the CT volume then holds surfaces between materials as well as against air.
A single [grey value](../glossary/g.md#grey-value) threshold may not fit all of these surfaces, and the research collected methods built for interfaces between materials.

## In brief

- An edge detector can find the start contour where no single [threshold](../glossary/g.md#global-threshold) fits.
- Two scans at different energies can be fused so that each contributes where its edges are reliable.
- Local histograms can give a probability per material for each [voxel](../glossary/v.md#voxel) instead of a hard label.
- A survey supplies vocabulary for describing mixed voxels and interfaces.
- No open source gives a [sub-voxel](../glossary/s.md#sub-voxel) model of the interface between two solid materials with a quantified error.

## Methods found

### Edge-based start contour

- A 3D [Prewitt operator](../glossary/p.md#prewitt-operator), after pre-filtering, replaces the single grey value that usually starts the contour [Busch & Hausotte 2022](../sources/e/edge-detection-surface-determination-ct_busch_2022.md).
- The aim is to find surfaces where [metal artefacts](../glossary/m.md#metal-artefact), joints of several materials or orientation-dependent grey values defeat a global value.
- Test specimens for joining connections: gauge-block gaps (50 µm), an hourglass-type [structural resolution](../glossary/s.md#structural-resolution) specimen, a bore specimen and a [calotte cube](../glossary/c.md#calotte-cube).
- [Voxel sizes](../glossary/v.md#voxel-size) went down to about 20 µm; calotte-cube centre distances were 1.6 to 9.0 mm.
- The edge start gave higher structural and interface [resolution](../glossary/r.md#resolution) than a global-threshold start; gaps down to 30 µm were found in the bore specimen.
- It supplies the start contour only; the host software's own surface step refines it.

### Dual-energy fusion

- A [dual-energy CT](../glossary/d.md#dual-energy-ct) workflow registers a low-energy and a high-energy scan of the same part and fuses them [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md).
- The low-energy scan contributes where its gradient edges are valid; the high-energy scan contributes near artefacts.
- A local surface step then moves each point along the normal to the maximum of the gradient magnitude.
- For a terminal block of metal and plastic, the mean deviation per inspection feature fell by about a third against the low-energy scan
  and by nearly half against the high-energy scan.
- It needs two [reconstructed volumes](../glossary/r.md#reconstructed-volume), or the [projections](../glossary/p.md#projection) of two scans.

### Probability volumes per material

- Local histogram analysis gives [probability density functions](../glossary/p.md#probability-density-function) and posteriors for each material [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md).
- The result is a fuzzy probability volume per material, shown with a visualisation of the [uncertainty](../glossary/u.md#uncertainty).
- The [Gaussian mixture model](../glossary/g.md#gaussian-mixture-model) with blurred interfaces works in a similar direction; see [Interpolation and sampling (stage H)](H-interpolation.md)
  [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md).

### Representation vocabulary

- A survey classifies multi-material volumes by spatial partition, by the domain of the material distribution, by scalar field and by model type
  [Fayolle et al. 2021](../sources/m/multi-material-volumes-modeling_fayolle_2021.md).
- Scalar fields can hold a density, a [fraction](../glossary/m.md#material-fraction-field) of each material per voxel, or a label naming one material per voxel.
- Model types: voxel grid, mesh, function representation and field-based composition.
- The context is design, [additive manufacturing](../glossary/a.md#additive-manufacturing) and visualisation, not CT; the survey lists challenges rather than solving them.

## Open-source tools

- The tool survey found no tool built for multi-material interfaces; generic thresholds and gradient filters are on [Surface determination (stage I)](I-surface-determination.md).
- Image-domain multi-material decomposition from dual-energy data has no open code (see [Segmentation (stage J)](J-segmentation.md)).

## Gaps and open questions

- No open source gives a sub-voxel interface model between two solid materials of different attenuation, with a quantified error.
- Not read (paywalled or blocked): Jiménez 2020 on gradient-based multi-material gap measurement; Stopp 2020 on sub-voxel multi-material surface points;
  a 2010 paper on multi-material boundaries.
- Phase-retrieval leads for multi-material samples are on [Phase-contrast edge effects](phase-contrast-edge-effects.md).

## See also

- [Surface determination (stage I)](I-surface-determination.md) — the parent stage.
- [Segmentation (stage J)](J-segmentation.md) — assigning materials to voxels, including dual-energy decomposition.
- [Interpolation and sampling (stage H)](H-interpolation.md) — partial-volume and mixture models.
- [Metal and multi-material effects](../topics/xray-physics-and-material-limits/metal-and-multi-material-effects.md) — why metal next to polymer or aluminium behaves differently, with measured effects.
- [Artefacts for material influence and multi-material parts](../topics/reference-objects/material-influence-artefacts.md) — the multi-material hole cube and other artefacts for parts of several materials.
- [Material discrimination, dual energy and photon counting](../topics/xray-physics-and-material-limits/material-discrimination-and-spectral-detection.md) — dual energy and the limits of telling materials apart.

## Sources

- [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md) — A physical model for microstructural characterization and segmentation of 3D tomography data
- [Busch & Hausotte 2022](../sources/e/edge-detection-surface-determination-ct_busch_2022.md) — Application of an edge detection algorithm for surface determination in industrial X-ray computed tomography
- [Fayolle et al. 2021](../sources/m/multi-material-volumes-modeling_fayolle_2021.md) — Modeling and Visualization of Multi-material Volumes
- [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md) — Analysis and Visualization of Industrial CT Data

## Built from

- [areas/T02/digest.md](../../areas/T02/digest.md) — topic 2; data levels; gaps carried on
- [overviews/T12.md](../../overviews/T12.md) — § 2.3 row I; § 3.3 step 7; § 5.2; § 5.3 (multi-material rows)

<!-- referenced-by:start -->
## Referenced by

- [Adhesive bonding and joining of plastics](../topics/defects-by-material-and-process/adhesive-bonding-and-plastics-joining.md)
- [Artefacts for material influence and multi-material parts](../topics/reference-objects/material-influence-artefacts.md)
- [Batteries, mechanical assemblies and foams](../topics/defects-by-material-and-process/batteries-assemblies-and-foams.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: P](../glossary/p.md)
- [Material and defect coverage](../threads/material-and-defect-coverage.md)
- [Material discrimination, dual energy and photon counting](../topics/xray-physics-and-material-limits/material-discrimination-and-spectral-detection.md)
- [Metal and multi-material effects](../topics/xray-physics-and-material-limits/metal-and-multi-material-effects.md)
- [Multi-scan fusion (stage M)](M-multi-scan-fusion.md)
- [Phase-contrast edge effects](phase-contrast-edge-effects.md)
- [Processing stages](README.md)
- [Segmentation (stage J)](J-segmentation.md)
- [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md)
- [Surface determination (stage I)](I-surface-determination.md)
- [Surface representation (stage K)](K-surface-representation.md)
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md)
<!-- referenced-by:end -->
