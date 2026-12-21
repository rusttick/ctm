[Home](../README.md) › [Start here](README.md) › The processing pipeline

# The processing pipeline

The research splits the work between a CT scanner's data and an inspection result into 19 [processing stages](../glossary/p.md#processing-stage), lettered A to S, and this page walks through them in order as one chain.
Which stages a part's data actually pass through depends on the form in which the scanner delivers them, its [data level](../glossary/d.md#data-level), so the chain is a map of everything that can happen rather than a fixed recipe.

## In brief

- Three stages work on the X-ray images ([projections](../glossary/p.md#projection)) and end in a 3D volume.
- Seven work on the volume: correcting it, placing the part's surface, dividing it into materials and finding defects.
- Four turn the surface into a mesh, align it with the [CAD model](../glossary/c.md#cad-model), combine scans and compute dimensions.
- Five run alongside the whole chain: scan planning, data quality, [uncertainty](../glossary/u.md#uncertainty), [calibration](../glossary/c.md#calibration) and verification, and the result record.
- The later a scanner hands over its data, the fewer stages are left to the user; the research describes one [pipeline outline](../glossary/p.md#processing-pipeline) for each [entry level](../glossary/e.md#entry-level).
- "[Filtering](../glossary/f.md#filtering)" means four different things in four stages.

## The chain at a glance

```mermaid
flowchart LR
    subgraph alongside["Alongside all stages"]
        direction TB
        A["A · Scan planning"] ~~~ P["P · Data quality and limits"] ~~~ Q["Q · Uncertainty"] ~~~ R["R · Calibration and verification"] ~~~ S["S · Results data model"]
    end
    subgraph projection["Projection side (D0, D1)"]
        direction TB
        B["B · Projection correction"] --> C["C · Geometry calibration"] --> D["D · Reconstruction"]
    end
    subgraph volume["Volume side (D2, D3)"]
        direction TB
        E["E · Volume artefact correction"] --> F["F · Noise and resolution"] --> G["G · Scale correction"] --> H["H · Interpolation and sampling"] --> I["I · Surface determination"] --> J["J · Segmentation"] --> O["O · Defects, voids and fill"]
    end
    subgraph surface["Surface side (D2 to D4)"]
        direction TB
        K["K · Surface representation"] --> L["L · Registration"] --> M["M · Multi-scan fusion"] --> N["N · Dimensional evaluation"]
    end
    alongside -.-> projection
    projection --> volume
    volume --> surface
```

The diagram follows the data, so [defect](../glossary/d.md#defect) analysis ([stage O (defects, voids and fill)](../stages/O-defects-voids-fill.md)) sits with the volume stages that it works on, and the stages that run alongside are drawn as one column.
The research notes that some stages can sit at more than one point: [fusion](../glossary/d.md#data-fusion) of several scans, for example, can happen during reconstruction, on volumes or on surface points.

## The stages in order

### Alongside: before the scan

- [stage A (scan planning)](../stages/A-scan-planning.md): chooses the [tube voltage](../glossary/t.md#tube-voltage), filter, exposure, orientation and path of the scan before any X-rays are taken, from the CAD model, a [prescan](../glossary/p.md#prescan) or a simulation.
  Every later stage inherits the quality of the data that these choices produce.

### Projection side

- [stage B (projection correction)](../stages/B-projection-correction.md): cleans each X-ray image of the detector's own pattern, [scattered radiation](../glossary/s.md#scatter) and effects of the [polychromatic](../glossary/p.md#polychromatic) beam.
  It hands corrected projections to the next stages; errors left here turn into rings, [streaks](../glossary/s.md#streak-artefact) and shifted edges in the volume.
- [stage C (geometry calibration)](../stages/C-geometry-calibration.md): finds where the X-ray source, the [rotation axis](../glossary/c.md#centre-of-rotation) and the detector really were for every image.
  Reconstruction assumes this geometry, so an error in it distorts or scales the whole volume.
- [stage D (reconstruction)](../stages/D-reconstruction.md): computes the 3D volume of [grey values](../glossary/g.md#grey-value) from the corrected projections and the geometry.
  It hands on a [reconstructed volume](../glossary/r.md#reconstructed-volume); some algorithms also report how uncertain each value is.

### Volume side

- [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md): removes errors that come from the physics of the scan, such as [beam hardening](../glossary/b.md#beam-hardening), metal streaks, rings and [cone-beam artefacts](../glossary/c.md#cone-beam-artefact).
  Most corrections the research found need the projections, not only the finished volume.
- [stage F (noise and resolution)](../stages/F-noise-and-resolution.md): measures how blurred and noisy the volume is, and reduces both by [denoising](../glossary/d.md#denoising) and [deconvolution](../glossary/d.md#deconvolution).
  This changes the grey values that the surface is later placed on.
- [stage G (scale correction)](../stages/G-scale-correction.md): finds the factor by which the [voxel size](../glossary/v.md#voxel-size) is wrong, from objects of known size scanned with or near the part, and removes it.
  Every length measured afterwards depends on this factor.
- [stage H (interpolation and sampling)](../stages/H-interpolation.md): estimates grey values between the voxel centres, where surfaces and measuring points actually fall.
  The choice of method can move a measured surface.
- [stage I (surface determination)](../stages/I-surface-determination.md): finds where the part's surface lies in the volume, usually to a fraction of a [voxel](../glossary/v.md#voxel), and turns it into surface points.
  Almost every dimension is computed from these points.
- [stage J (segmentation)](../stages/J-segmentation.md): divides the volume into regions, one for each material or phase, such as metal, plastic, fibre and air.
  Multi-material parts and many later measurements need these labels.
- [stage O (defects, voids and fill)](../stages/O-defects-voids-fill.md): finds [flaws](../glossary/f.md#flaw) inside the part, such as [pores](../glossary/p.md#pore), [voids](../glossary/v.md#void), [cracks](../glossary/c.md#crack) and [inclusions](../glossary/i.md#inclusion), and measures their size, shape and position.
  Its results decide whether the inside of a part is acceptable.

### Surface side

- [stage K (surface representation)](../stages/K-surface-representation.md): turns a volume, a label volume or surface points into a [triangle mesh](../glossary/t.md#triangle-mesh) or a [point cloud](../glossary/p.md#point-cloud).
  How the mesh is built, smoothed, thinned and repaired changes the dimensions taken from it.
- [stage L (registration)](../stages/L-registration.md): brings the scan into the coordinate system of the [CAD model](../glossary/c.md#cad-model), of another scan or of the part's [datums](../glossary/d.md#datum).
  Every deviation to CAD depends on this alignment.
- [stage M (multi-scan fusion)](../stages/M-multi-scan-fusion.md): combines several measurements of one part, such as scans in different orientations or at different energies, or CT with [tactile](../glossary/t.md#tactile-measurement) or optical data.
  It aims to take each region from the data that see it best.
- [stage N (dimensional evaluation)](../stages/N-dimensional-evaluation.md): turns the aligned data into the numbers of an [inspection report](../glossary/i.md#inspection-report): [deviations from CAD](../glossary/n.md#nominalactual-comparison), sizes, [form errors](../glossary/f.md#form-error), [wall thickness](../glossary/w.md#wall-thickness) and a verdict for each tolerance.
  Each number depends on the fitting rule, filter and sampling used.

### Alongside: checks, uncertainty and the record

- [stage P (data quality and limits)](../stages/P-data-quality.md): judges how good the data are for a measurement: contrast, noise, edge sharpness, [artefacts](../glossary/a.md#artefact) and the smallest detail that can be seen.
  Results from regions the data cannot support should carry low confidence or be flagged.
- [stage Q (uncertainty)](../stages/Q-uncertainty.md): evaluates the [measurement uncertainty](../glossary/m.md#measurement-uncertainty) of each result, by scanning calibrated parts, by simulation, or by propagating known errors.
  Without it a result cannot be traced to the metre or used for a [conformity decision](../glossary/c.md#conformity-assessment).
- [stage R (calibration and verification workflows)](../stages/R-calibration-and-verification.md): tests the CT system when installed and at intervals, calibrates [reference objects](../glossary/r.md#reference-object) and scans them beside real work.
  It supplies the references that the experimental uncertainty routes need.
- [stage S (results data model)](../stages/S-results-data-model.md): defines what the result record holds: each value with its unit and uncertainty, the [conformity](../glossary/c.md#conformity) decision, and how the value was made.
  It is the last stage; the record is the same at every data level, but the level decides what it can point back to.

## Which stages are open at which data level

- With raw projections ([D0 (raw projections)](../data-levels/D0-raw-projections.md)), every stage is open, because the user makes their own volume.
- With corrected projections ([D1 (corrected projections)](../data-levels/D1-corrected-projections.md)), the corrections the system has already applied cannot be redone, and methods that need the raw counts drop out.
  [stage C (geometry calibration)](../stages/C-geometry-calibration.md) is possible only if projections of a calibration object are delivered.
- With a volume ([D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md)), the projection stages ([stage B (projection correction)](../stages/B-projection-correction.md) to [stage D (reconstruction)](../stages/D-reconstruction.md)) are done by the system and cannot be repeated; the volume, surface and evaluation stages are all open.
- With a post-processed volume ([D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md)), the same stages are open, but the system's filters have changed the noise that several methods assume.
- With a surface mesh or point cloud ([D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md)), the grey values are gone: only mesh operations, [registration](../glossary/r.md#registration), fusion of points, dimensional evaluation and uncertainty from points remain.
  No interior or defect analysis is possible.
- Results from the system's own software ([D5 (results from the system software)](../data-levels/D5-system-results.md)) feed no stage; they serve only as a comparison during [validation](../glossary/v.md#validation).
- The stages that run alongside (planning, uncertainty, calibration and verification, and the result record) apply at every level, with fewer routes the lower the level.
- The [stage hub](../stages/README.md) has a grid of every stage against every data level.

## Four senses of "filtering"

- In [stage D (reconstruction)](../stages/D-reconstruction.md), the reconstruction filter is part of [filtered back-projection](../glossary/f.md#filtered-back-projection): each projection is filtered before it is projected back through the volume.
- In [stage F (noise and resolution)](../stages/F-noise-and-resolution.md), filtering means volume [denoising](../glossary/d.md#denoising), such as [median](../glossary/m.md#median-filter), [bilateral](../glossary/b.md#bilateral-filter) or [non-local means](../glossary/n.md#non-local-means) filters.
- In [stage K (surface representation)](../stages/K-surface-representation.md), filtering means removing [outliers](../glossary/o.md#outlier) from a point cloud or smoothing a mesh.
- In [stage N (dimensional evaluation)](../stages/N-dimensional-evaluation.md), filtering means the [profile and surface filters of ISO 16610](../stages/iso-16610-filters.md), which separate form, waviness and [roughness](../glossary/r.md#roughness) before a [characteristic](../glossary/c.md#characteristic) is evaluated.

## See also

- [Processing stages](../stages/README.md) — the stage pages, with the grid of stages against data levels.
- [Data levels](../data-levels/README.md) — the forms of scanner data and the pipeline outline that starts from each.
- [Overview](overview.md) — the project and the measurement on one page.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — how uncertainty is meant to travel through the chain.

## Sources

No source is cited on this page.

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; "Stage map" and the note on "filtering"
- [overviews/T12.md](../../overviews/T12.md) — § 1; § 2 (matrix and legend); § 2.6; § 3 (reading note and the "Loses" line of each outline)

<!-- referenced-by:start -->
## Referenced by

- [CT metrology research wiki](../README.md)
- [Data levels](../data-levels/README.md)
- [Glossary: P](../glossary/p.md)
- [Overview](overview.md)
- [Processing stages](../stages/README.md)
- [Reading guide](reading-guide.md)
- [Start here](README.md)
- [Topics](../topics/README.md)
<!-- referenced-by:end -->
