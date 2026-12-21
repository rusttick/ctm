[Home](../README.md) › Stages

# Processing stages

The research splits everything between a CT scanner's data and an inspection result into 19 [processing stages](../glossary/p.md#processing-stage), lettered A to S, each with its own page of methods, [open-source tools](../glossary/o.md#open-source-software) and gaps.
Which stages can run depends on the [data level](../glossary/d.md#data-level) the scanner delivers, from raw [projections](../glossary/p.md#projection) ([D0 (raw projections)](../data-levels/D0-raw-projections.md)) to a surface [mesh](../glossary/t.md#triangle-mesh) or [point cloud](../glossary/p.md#point-cloud) ([D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md)); the grid below shows this for every stage.
For the stages as one chain, with a diagram, read [The processing pipeline](../start/pipeline.md) first.

## The stages

| stage | what it does | data levels |
|-------|--------------|-------------|
| [stage A (scan planning)](A-scan-planning.md) | chooses voltage, filter, exposure, orientation and path before the scan | any; works from CAD, a [prescan](../glossary/p.md#prescan) or a simulation |
| [stage B (projection correction)](B-projection-correction.md) | cleans the X-ray images of detector patterns, [scatter](../glossary/s.md#scatter) and beam effects | D0; partly D1 |
| [stage C (geometry calibration)](C-geometry-calibration.md) | finds the real positions of source, [rotation axis](../glossary/c.md#centre-of-rotation) and detector | D0; D1 if a calibration object's projections are delivered |
| [stage D (reconstruction)](D-reconstruction.md) | computes the 3D volume from the projections | D0, D1 |
| [stage E (volume artefact correction)](E-volume-artefact-correction.md) | removes beam-hardening, metal, ring and [cone-beam](../glossary/c.md#cone-beam) artefacts | D2, D3; most methods also need D0 or D1 |
| [stage F (noise and resolution)](F-noise-and-resolution.md) | measures and reduces blur and noise | D0 to D3 |
| [stage G (scale correction)](G-scale-correction.md) | corrects the [voxel size](../glossary/v.md#voxel-size) from objects of known size | D0 to D4 |
| [stage H (interpolation and sampling)](H-interpolation.md) | estimates [grey values](../glossary/g.md#grey-value) between voxel centres | D2, D3; D0, D1 through one's own volume; partly D4 |
| [stage I (surface determination)](I-surface-determination.md) | places the part's surface in the volume | D2, D3; D0, D1 through one's own volume |
| [stage J (segmentation)](J-segmentation.md) | divides the volume into materials or phases | D2, D3; D0, D1 through one's own volume |
| [stage K (surface representation)](K-surface-representation.md) | turns the volume or points into a mesh or point cloud, and processes it | D2, D3 (extraction); D4 (mesh operations) |
| [stage L (registration)](L-registration.md) | aligns the scan with CAD, [datums](../glossary/d.md#datum) or another scan | D0 to D4 |
| [stage M (multi-scan fusion)](M-multi-scan-fusion.md) | combines several scans, or CT with other measurements | D0, D1, D2, D4 |
| [stage N (dimensional evaluation)](N-dimensional-evaluation.md) | computes deviations, sizes, form, thickness and tolerance verdicts | D0 to D4 |
| [stage O (defects, voids and fill)](O-defects-voids-fill.md) | finds and measures [pores](../glossary/p.md#pore), [voids](../glossary/v.md#void), [cracks](../glossary/c.md#crack), [inclusions](../glossary/i.md#inclusion) and fibres | D2, D3; D0, D1 through one's own volume |
| [stage P (data quality and limits)](P-data-quality.md) | judges contrast, noise, sharpness and [detectability limits](../glossary/d.md#detectability-limit) | D0 to D3 |
| [stage Q (uncertainty)](Q-uncertainty.md) | evaluates the [measurement uncertainty](../glossary/m.md#measurement-uncertainty) of each result | all |
| [stage R (calibration and verification workflows)](R-calibration-and-verification.md) | tests the system and calibrates [reference objects](../glossary/r.md#reference-object) | all |
| [stage S (results data model)](S-results-data-model.md) | defines the result record: value, [uncertainty](../glossary/u.md#uncertainty), decision, [provenance](../glossary/p.md#provenance) | all, and the system's own results ([D5 (results from the system software)](../data-levels/D5-system-results.md)) |

## Stage × data-level grid

Each cell says whether a stage can run when the data enter at that level.
The words mean:

- **yes** — the stage applies, and the research found methods for this level.
- **partly** — only some methods apply, or only when extra data are delivered.
- **own volume** — the stage is reached through one's own reconstruction, so the methods for [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) apply, plus some that need this level's extra data.
- **upstream** — the system did this stage before export; it cannot be redone at this level.
- **lost** — the information the stage needs is no longer in the data.
- **no source** — the stage could apply, but the research found no source for it at this level.
- **†** — no open code was found for any method in the cell.

| stage | [D0](../data-levels/D0-raw-projections.md) | [D1](../data-levels/D1-corrected-projections.md) | [D2](../data-levels/D2-reconstructed-volume.md) | [D3](../data-levels/D3-post-processed-volume.md) | [D4](../data-levels/D4-surface-mesh.md) |
|-------|----|----|----|----|----|
| [A Scan planning](A-scan-planning.md) | yes | yes | yes | yes | yes |
| [B Projection correction](B-projection-correction.md) | yes | partly | upstream | upstream | upstream |
| [C Geometry calibration](C-geometry-calibration.md) | yes | partly | lost | lost | lost |
| [D Reconstruction](D-reconstruction.md) | yes | yes | upstream | upstream | upstream |
| [E Volume artefact correction](E-volume-artefact-correction.md) | yes | yes | yes † | yes † | lost |
| [F Noise and resolution](F-noise-and-resolution.md) | yes | yes | yes | yes | lost |
| [G Scale correction](G-scale-correction.md) | yes † | partly † | yes † | yes † | no source † |
| [H Interpolation and sampling](H-interpolation.md) | own volume | own volume | yes | yes | partly † |
| [I Surface determination](I-surface-determination.md) | own volume | own volume | yes | yes | upstream |
| [J Segmentation](J-segmentation.md) | own volume | own volume | yes | yes | lost |
| [K Surface representation](K-surface-representation.md) | own volume | own volume | yes | yes | yes |
| [L Registration](L-registration.md) | own volume | own volume | yes | yes | yes |
| [M Multi-scan fusion](M-multi-scan-fusion.md) | yes | yes | yes † | no source † | yes † |
| [N Dimensional evaluation](N-dimensional-evaluation.md) | own volume | own volume | yes | yes | yes |
| [O Defects, voids and fill](O-defects-voids-fill.md) | own volume | own volume | yes | yes | lost |
| [P Data quality and limits](P-data-quality.md) | yes | yes | yes | yes | no source |
| [Q Uncertainty](Q-uncertainty.md) | yes | yes | yes | yes | yes |
| [R Calibration and verification](R-calibration-and-verification.md) | yes | yes | yes | yes | partly |
| [S Results data model](S-results-data-model.md) | yes | yes | yes | yes | yes |

- Of the 95 cells, 15 cannot run (upstream, lost, or no source for [stage P (data quality and limits)](P-data-quality.md) at D4); 11 of the remaining 80 have no open code at all.
- At [D1 (corrected projections)](../data-levels/D1-corrected-projections.md), methods that need the raw detector counts drop out of every stage that has them.
- At [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md), methods that assume the original noise of the volume may no longer hold, because the system's filters changed it.
- At D4, [stage R (calibration and verification workflows)](R-calibration-and-verification.md) can test only the whole chain, including the system's own [surface determination](../glossary/s.md#surface-determination).
- No stage runs on results from the system's own software ([D5 (results from the system software)](../data-levels/D5-system-results.md)); they serve only as a comparison during [validation](../glossary/v.md#validation).
- Each stage page has a section on what is possible at each data level, and each [data-level page](../data-levels/README.md) lists the stages in order for data entering there.

## Sub-pages

- [stage B (projection correction)](B-projection-correction.md): [Flat fields and ring correction](flat-field-and-ring-correction.md); [Scatter estimation and correction](scatter-estimation-and-correction.md)
- [stage D (reconstruction)](D-reconstruction.md): [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md)
- [stage E (volume artefact correction)](E-volume-artefact-correction.md): [Beam-hardening correction and material data](beam-hardening-reprojection-and-material-data.md)
- [stage F (noise and resolution)](F-noise-and-resolution.md): [Measuring resolution and noise](resolution-and-noise-measurement.md)
- [stage I (surface determination)](I-surface-determination.md): [Multi-material interfaces](multi-material-interfaces.md); [Phase-contrast edge effects](phase-contrast-edge-effects.md); [Uncertainty of the surface position](surface-position-uncertainty.md)
- [stage J (segmentation)](J-segmentation.md): [Learned segmentation](learned-segmentation.md); [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md)
- [stage K (surface representation)](K-surface-representation.md): [Mesh and point-cloud processing](mesh-and-point-cloud-processing.md)
- [stage L (registration)](L-registration.md): [Point-set registration: ICP and global methods](point-set-registration.md); [Datum and best-fit alignment](datum-and-best-fit-alignment.md); [Uncertainty of a registration](registration-uncertainty.md)
- [stage N (dimensional evaluation)](N-dimensional-evaluation.md): [Deviation to CAD and tolerance assessment](deviation-to-cad-and-tolerance-assessment.md); [Fitting geometric elements](fitting-geometric-elements.md); [Reference data and testing of fitting software](fitting-software-reference-data.md); [ISO 16610 profile and surface filters](iso-16610-filters.md); [Wall thickness and warpage](wall-thickness-and-warpage.md)
- [stage O (defects, voids and fill)](O-defects-voids-fill.md): [Defect detection and segmentation](defect-detection-and-segmentation.md); [Pore and void measures](pore-and-void-measures.md); [Fibre orientation and length](fibre-orientation-and-length.md); [Probability of detection](probability-of-detection.md); [Defect criticality and acceptance](defect-criticality-and-acceptance.md)
- [stage Q (uncertainty)](Q-uncertainty.md): [Experimental uncertainty routes](experimental-uncertainty-routes.md); [Simulation-based uncertainty](simulation-based-uncertainty.md); [Propagating uncertainty through point clouds and fitted features](point-cloud-uncertainty-propagation.md); [Uncertainty of learned stages](uncertainty-of-learned-stages.md); [Conformity decisions across many characteristics](conformity-decisions-many-characteristics.md)
- [stage S (results data model)](S-results-data-model.md): [Formats for result records](result-record-formats.md); [Provenance and integrity of result records](result-record-provenance-and-integrity.md)
