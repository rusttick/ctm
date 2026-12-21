[Home](../README.md) › Data levels

# Data levels

A CT system can hand over its data at several points between the detector and the finished result; this research calls these points [data levels](../glossary/d.md#data-level) and numbers them from D0 to D5.
Each level has lost some information that the level above still holds, so the level at which data arrive decides which [processing stages](../glossary/p.md#processing-stage) are still open to the user.

## The six levels

| level | what it contains | what it has lost compared with the level above |
|-------|------------------|-----------------------------------------------|
| [D0 (raw projections)](D0-raw-projections.md) | [projections](../glossary/p.md#projection) at each angle, [dark](../glossary/d.md#dark-field) and [flat](../glossary/f.md#flat-field-correction) fields, scan parameters (voltage, current, filter, distances, angles, detector) | nothing: this is the top of the ladder |
| [D1 (corrected projections)](D1-corrected-projections.md) | corrected projections (flat-field, [bad pixels](../glossary/b.md#bad-pixel), perhaps [beam-hardening linearisation](../glossary/b.md#beam-hardening-linearisation)) | raw noise statistics; the choice of corrections |
| [D2 (reconstructed volume)](D2-reconstructed-volume.md) | [reconstructed volume](../glossary/r.md#reconstructed-volume) with unfiltered [grey values](../glossary/g.md#grey-value) (floating point or 16-bit) and the [voxel size](../glossary/v.md#voxel-size) | the fixes that need projections: geometry recalibration, [scatter](../glossary/s.md#scatter) and [polychromatic](../glossary/p.md#polychromatic) correction |
| [D3 (post-processed volume)](D3-post-processed-volume.md) | the volume after post-processing: filters, artefact reduction, perhaps 8-bit, cropped or rescaled | the original noise behaviour, because [filtering](../glossary/f.md#filtering) correlates noise |
| [D4 (surface mesh or point cloud)](D4-surface-mesh.md) | a surface [mesh](../glossary/t.md#triangle-mesh) (for example [STL](../glossary/s.md#stl)) or a [point cloud](../glossary/p.md#point-cloud) from a [surface determination](../glossary/s.md#surface-determination) | grey values; no interior or [defect](../glossary/d.md#defect) analysis is possible |
| [D5 (results from the system software)](D5-system-results.md) | measurement or defect results from the system's own software | usable only as a comparison during [validation](../glossary/v.md#validation) |

[Side data](../glossary/s.md#side-data) can come with any level: scans of calibration and [reference objects](../glossary/r.md#reference-object), and the scan settings and logs.

## Why the levels matter

The project does not yet know which levels its scanners can export: raw or corrected projections, a raw or post-processed volume, or surfaces.
Its working assumption is a reconstructed volume with a calibrated voxel size ([D2 (reconstructed volume)](D2-reconstructed-volume.md)), but the research supports a plan for each possible level, and for each processing step that would then have to be added.
The research therefore outlines one pipeline for each [entry level](../glossary/e.md#entry-level) from D0 to D4; each level's page below gives that outline.
[The D2 page](D2-reconstructed-volume.md) carries the full detail, and the other pages state how they differ from it.

## Pages

1. [Raw projections (data level D0)](D0-raw-projections.md) — every stage is open, because the user makes their own volume.
2. [Corrected projections (data level D1)](D1-corrected-projections.md) — as D0, without the corrections the system has already made.
3. [Reconstructed volume (data level D2)](D2-reconstructed-volume.md) — the volume as the system reconstructed it; the full pipeline outline.
   Its second half is on [Pipeline from D2, steps 8 to 14](pipeline-from-d2-steps-8-to-14.md).
4. [Post-processed volume (data level D3)](D3-post-processed-volume.md) — as D2, but with noise changed by the system's filters.
5. [Surface mesh or point cloud (data level D4)](D4-surface-mesh.md) — only mesh, alignment, evaluation and point-based [uncertainty](../glossary/u.md#uncertainty) remain.
6. [Results from the system software (data level D5)](D5-system-results.md) — the system's own results, for comparison only.

## See also

- [The processing pipeline](../start/pipeline.md) — the stages in order, and which are open at which level.
- [Processing stages](../stages/README.md) — the grid of every stage against every data level.
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md) — which file formats carry which level, and what "raw" means.
