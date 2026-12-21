[Home](../README.md) › [Threads](README.md) › [Gaps and open questions](gaps-and-open-questions.md) › By stage

# Gaps by processing stage

This page lists, stage by stage, what the research looked for and did not find, or found only behind a paywall.
Each group names the stage pages whose "Gaps and open questions" section gives the detail; the gaps by subject are on [Gaps by subject](gaps-by-subject.md).

## In brief

- On the [projection](../glossary/p.md#projection) side, [detector lag](../glossary/d.md#detector-lag), [bad pixels](../glossary/b.md#bad-pixel), [drift](../glossary/t.md#thermal-drift) and [focal-spot](../glossary/f.md#focal-spot) movement are thinly covered, and no tomography source on [bitwise-reproducible](../glossary/b.md#bitwise-reproducibility) reconstruction was found.
- On the volume side, almost no correction works from the volume alone with dimensional [validation](../glossary/v.md#validation), and no source relates filters or [resampling](../glossary/i.md#interpolation) to the surface position.
- No source turns a per-voxel spread into a [traceable](../glossary/m.md#metrological-traceability) [uncertainty](../glossary/u.md#uncertainty) per surface point, or carries [segmentation](../glossary/s.md#segmentation) or registration uncertainty into dimensions.
- Key evaluation algorithms (two-point and [statistical size](../glossary/t.md#two-point-size), [runout](../glossary/r.md#runout), the ISO default filter) have no source; [minimum zone](../glossary/m.md#minimum-zone) and free-form profile have sources but no open code.
- Most [defect](../glossary/d.md#defect) types other than [porosity](../glossary/p.md#porosity) have no CT method source, and no source gives the size uncertainty of a pore.
- No source carries one uncertainty from the projections to the result, or maps results between record formats.

## Projections, geometry and reconstruction

- [stage B (projection correction)](../stages/B-projection-correction.md): lag, afterglow and burn-in correction for industrial panels (only a hardware-mode source); bad-pixel detection; drift and focal-spot movement estimated from projections; estimation of detector noise parameters.
- [stage C (geometry calibration)](../stages/C-geometry-calibration.md): no open code for phantom-based [cone-beam](../glossary/c.md#cone-beam) calibration; [self-calibration](../glossary/s.md#self-calibration) from projections is held only in walled papers.
- [stage D (reconstruction)](../stages/D-reconstruction.md): [helical](../glossary/h.md#helical-scan) and [laminography](../glossary/l.md#laminography) reconstruction; bitwise-reproducible tomographic reconstruction.
- At [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): how corrections the system already applied are recorded with the export.
- Detail: [Projection correction (stage B)](../stages/B-projection-correction.md), [Geometry calibration (stage C)](../stages/C-geometry-calibration.md), [Reconstruction (stage D)](../stages/D-reconstruction.md), [Reconstruction uncertainty and reproducibility](../stages/reconstruction-uncertainty-and-reproducibility.md).

## Volume corrections, noise, scale and interpolation

- [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md): beam-hardening, [scatter](../glossary/s.md#scatter) or metal-artefact correction from the volume alone, validated against dimensional reference values; no open code confirmed for volume-only use.
- [stage F (noise and resolution)](../stages/F-noise-and-resolution.md): the effect of [denoising](../glossary/d.md#denoising), [deconvolution](../glossary/d.md#deconvolution) and system post-processing at [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md) on surface position; a 3D position-dependent PSF for industrial cone beam; noise spectra for [polychromatic](../glossary/p.md#polychromatic) systems with metal.
- [stage G (scale correction)](../stages/G-scale-correction.md): no comparison of strategies when only a volume and a calibrated [voxel size](../glossary/v.md#voxel-size) are delivered; no scale correction of meshes; no open code at any level.
- [stage H (interpolation and sampling)](../stages/H-interpolation.md): the effect of the resampling kernel on dimensional results; whether a voxel coordinate means the centre or the corner.
- Detail: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md), [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md), [Scale correction (stage G)](../stages/G-scale-correction.md), [Interpolation and sampling (stage H)](../stages/H-interpolation.md).

## Surface, segmentation and surface representation

- [stage I (surface determination)](../stages/I-surface-determination.md): per-voxel variance to a traceable [standard uncertainty](../glossary/s.md#standard-uncertainty) per surface point; a [sub-voxel](../glossary/s.md#sub-voxel) model of the interface between two materials with error bounds (walled only); phase-contrast edge bias for laboratory sources.
- [stage J (segmentation)](../stages/J-segmentation.md): propagation of segmentation uncertainty into dimensions; industrial multi-material and CAD-guided learned segmentation (walled only).
- [stage K (surface representation)](../stages/K-surface-representation.md): the dimensional effect of extraction, smoothing, [decimation](../glossary/m.md#mesh-decimation) and [repair](../glossary/m.md#mesh-repair) on CT-derived meshes.
- Detail: [Surface determination (stage I)](../stages/I-surface-determination.md), [Uncertainty of the surface position](../stages/surface-position-uncertainty.md), [Multi-material interfaces](../stages/multi-material-interfaces.md), [Phase-contrast edge effects](../stages/phase-contrast-edge-effects.md), [Segmentation (stage J)](../stages/J-segmentation.md), [Segmentation uncertainty and probabilistic labels](../stages/segmentation-uncertainty.md), [Surface representation (stage K)](../stages/K-surface-representation.md).

## Registration and fusion

- [stage L (registration)](../stages/L-registration.md): ISO 5459 association against the ASME constrained fit on CT data; [datum](../glossary/d.md#datum) and reference-point-system alignment for CT; registration uncertainty propagated into dimensions; registration on [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md) volumes.
- [stage M (multi-scan fusion)](../stages/M-multi-scan-fusion.md): fusion of CT with [tactile data](../glossary/t.md#tactile-measurement) under an uncertainty model (walled only); [non-rigid](../glossary/n.md#non-rigid-registration) or thermal changes between scans; no packaged open fusion tool.
- Detail: [Registration (stage L)](../stages/L-registration.md), [Datum and best-fit alignment](../stages/datum-and-best-fit-alignment.md), [Uncertainty of a registration](../stages/registration-uncertainty.md), [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md).

## Dimensional evaluation

- [stage N (dimensional evaluation)](../stages/N-dimensional-evaluation.md): ISO 14405 two-point and statistical size algorithms; runout; ISO 1101 partitioning and default filter.
- Free-form minimum zone on [tessellated nominals](../glossary/t.md#tessellated-geometry) (walled only); an open benchmark of [thickness](../glossary/w.md#wall-thickness) definitions on CT data; a CT wall-thickness uncertainty model.
- No open code for minimum-zone fitting, ISO 16610 profile filters, assigning points to STEP faces or [warpage](../glossary/w.md#warpage).
- Detail: [Dimensional evaluation (stage N)](../stages/N-dimensional-evaluation.md), [Fitting geometric elements](../stages/fitting-geometric-elements.md), [ISO 16610 profile and surface filters](../stages/iso-16610-filters.md), [Wall thickness and warpage](../stages/wall-thickness-and-warpage.md), [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md).

## Defects, voids and fill

- [stage O (defects, voids and fill)](../stages/O-defects-voids-fill.md): uncertainty of pore volume, diameter, [sphericity](../glossary/s.md#sphericity) and wall distance against threshold and voxel size; [crack](../glossary/c.md#crack) and planar-defect detectability.
- [Inclusions](../glossary/i.md#inclusion); weld [imperfections](../glossary/i.md#imperfection) by CT; fill, potting, impregnation, underfill and [encapsulation](../glossary/e.md#encapsulation); foam cells; assembly defects; density variation by CT.
- [Fracture-mechanics](../glossary/f.md#fracture-mechanics) translation; mapping 2D acceptance onto volumetric measures beyond one casting guideline.
- No open code for [probability of detection](../glossary/p.md#probability-of-detection) or [individual-fibre tracking](../glossary/i.md#individual-fibre-tracking).
- Detail: [Defects, voids and fill (stage O)](../stages/O-defects-voids-fill.md), [Pore and void measures](../stages/pore-and-void-measures.md), [Probability of detection](../stages/probability-of-detection.md), [Defect criticality and acceptance](../stages/defect-criticality-and-acceptance.md), [Defect type coverage](defect-type-coverage.md).

## Planning, data quality, uncertainty and calibration

- [stage A (scan planning)](../stages/A-scan-planning.md): orientation and [trajectory](../glossary/t.md#trajectory) optimisation for dimensional accuracy; most planning literature is walled.
- [stage P (data quality and limits)](../stages/P-data-quality.md): per-region reliability flags with an open source (the main lead sits on a host the research did not fetch from); quality indicators for data that arrive as a mesh.
- [stage Q (uncertainty)](../stages/Q-uncertainty.md): one representation through the whole chain; CT uncertainty from a mesh alone; the [covariance](../glossary/c.md#covariance) of a CT [point cloud](../glossary/p.md#point-cloud) (walled); traceable validation of learned measurement stages (walled).
- [stage Q (uncertainty)](../stages/Q-uncertainty.md), continued: combining hundreds of decisions on dimensional characteristics; mapping material and thickness to a confidence carried to the result.
- [stage R (calibration and verification workflows)](../stages/R-calibration-and-verification.md): which document an [acceptance test](../glossary/a.md#acceptance-test) should cite while no ISO part is published; separating operator choices from system performance.
- Detail: [Scan planning (stage A)](../stages/A-scan-planning.md), [Data quality and limits (stage P)](../stages/P-data-quality.md), [Uncertainty (stage Q)](../stages/Q-uncertainty.md), [Conformity decisions across many characteristics](../stages/conformity-decisions-many-characteristics.md), [Calibration and verification workflows (stage R)](../stages/R-calibration-and-verification.md).

## Results data model

- [stage S (results data model)](../stages/S-results-data-model.md): mapping between QIF results, certificate and [D-SI](../glossary/d.md#d-si) values, and [DICOM](../glossary/d.md#dicom) reports; signing and archiving CT volumes or projections; lossy-compression error bounds for measurement data.
- Which certificate type carries a [first article](../glossary/f.md#first-article) report; how to compare pipeline results with the system's own results ([D5 (results from the system software)](../data-levels/D5-system-results.md)) when the system's processing is unknown.
- Detail: [Results data model (stage S)](../stages/S-results-data-model.md), [Formats for result records](../stages/result-record-formats.md), [Provenance and integrity of result records](../stages/result-record-provenance-and-integrity.md), [Results data model and records](results-and-records.md).

## See also

- [Gaps and open questions](gaps-and-open-questions.md) — open-code gaps, walled sources and the access lists.
- [Gaps by subject](gaps-by-subject.md) — gaps in the background topics.
- [Processing stages](../stages/README.md) — the stage × data-level grid, with the cells that have no open code.

## Sources

No source is cited on this page.

## Built from

- [overviews/T12.md](../../overviews/T12.md) — § 5.1; § 5.2; § 5.4
- [overviews/P0.md](../../overviews/P0.md) — § 5.1 blocks T01 to T09

<!-- referenced-by:start -->
## Referenced by

- [Cross-cutting threads](README.md)
- [Gaps and open questions](gaps-and-open-questions.md)
- [Gaps by subject](gaps-by-subject.md)
<!-- referenced-by:end -->
