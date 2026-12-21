[Home](../README.md) › [Data levels](README.md) › D4 — Surface mesh or point cloud

# Surface mesh or point cloud (data level D4)

At this level the scanner delivers only the surface of the part, as a [triangle mesh](../glossary/t.md#triangle-mesh) (for example an [STL](../glossary/s.md#stl) file) or a [point cloud](../glossary/p.md#point-cloud), made by the system's own [surface determination](../glossary/s.md#surface-determination).
The grey values are gone, so nothing inside the part can be examined, and every [step](../glossary/s.md#step) before the surface was decided by the system.

Previous: [D3 (post-processed volume)](D3-post-processed-volume.md) · Next: [D5 (results from the system software)](D5-system-results.md)

## In brief

- D4 holds a surface mesh or point cloud; how the surface was found, and with which settings, is the system's.
- It has lost the grey values: no interior, [defect](../glossary/d.md#defect) or material analysis is possible, and the stages from [stage B (projection correction)](../stages/B-projection-correction.md) to [stage J (segmentation)](../stages/J-segmentation.md) are closed.
- Open stages: mesh and point operations, [registration](../glossary/r.md#registration), [fusion](../glossary/d.md#data-fusion) of points, dimensional evaluation, and [uncertainty](../glossary/m.md#measurement-uncertainty) from points.
- Dimensional evaluation has the richest set of methods here, but key algorithms such as minimum-zone fitting have no open code.
- Every [uncertainty](../glossary/u.md#uncertainty) contributor that rests on grey values is lost, and no source quantifies CT uncertainty from a mesh alone.

## What this level contains

- A surface mesh or point cloud computed by the system from its volume.
- Nothing about the grey values, the noise or the interior of the part.
- [Side data](../glossary/s.md#side-data) may come with it: meshes of scanned [reference objects](../glossary/r.md#reference-object), and the scan settings and logs.

## What it has lost

Compared with a volume ([D2 (reconstructed volume)](D2-reconstructed-volume.md) or [D3 (post-processed volume)](D3-post-processed-volume.md)), a surface mesh or point cloud has lost:

- the [grey values](../glossary/g.md#grey-value), and with them any interior or defect analysis;
- access to every stage from [projection correction](../stages/B-projection-correction.md) to [segmentation](../glossary/s.md#segmentation);
- the choice of surface determination: its method and parameters are the system's.

## Pipeline from D4

The stages are listed in the order of the research's outline for this level.
Closed here: [stage B (projection correction)](../stages/B-projection-correction.md), [stage C (geometry calibration)](../stages/C-geometry-calibration.md), [stage D (reconstruction)](../stages/D-reconstruction.md), [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md), [stage F (noise and resolution)](../stages/F-noise-and-resolution.md), [stage H (interpolation and sampling)](../stages/H-interpolation.md) (as far as it works on a [voxel](../glossary/v.md#voxel) grid), [stage I (surface determination)](../stages/I-surface-determination.md), [stage J (segmentation)](../stages/J-segmentation.md), [stage O (defects, voids and fill)](../stages/O-defects-voids-fill.md) (interior) and [stage P (data quality and limits)](../stages/P-data-quality.md).
Methods, tools with their licences, and sources are on each stage page.

1. [stage A (scan planning)](../stages/A-scan-planning.md) and [stage R (calibration and verification workflows)](../stages/R-calibration-and-verification.md)
   - Planning as at [D0 (raw projections)](D0-raw-projections.md).
   - Verification can test only the whole chain, including the system's surface determination; meshes of reference objects can be compared with their calibrated values.
2. [stage K (surface representation)](../stages/K-surface-representation.md), mesh and point operations
   - Options: [outlier](../glossary/o.md#outlier) removal and [denoising](../glossary/d.md#denoising); [normal](../glossary/n.md#normal-vector) estimation by [plane fitting](../glossary/p.md#pca-plane-fitting) or [jet fitting](../glossary/j.md#jet-fitting); [Poisson surface reconstruction](../glossary/p.md#poisson-surface-reconstruction); smoothing.
   - Options: [decimation](../glossary/m.md#mesh-decimation); [repair](../glossary/m.md#mesh-repair) and [watertight](../glossary/w.md#watertight) remeshing.
   - Missing: no source gives the dimensional effect of any of these operations.
3. [stage G (scale correction)](../stages/G-scale-correction.md)
   - Rescaling a mesh has no source and no open code.
   - The factor would have to come from meshes of reference objects measured in the same set-up, a case no source describes.
4. [stage L (registration)](../stages/L-registration.md)
   - Options: [iterative closest point](../glossary/i.md#iterative-closest-point) (ICP) in its point-to-point, [point-to-plane](../glossary/p.md#point-to-plane-distance) and generalized forms; [coherent point drift](../glossary/c.md#coherent-point-drift); [global methods](../glossary/g.md#global-registration); ICP that also gives a [covariance](../glossary/c.md#covariance).
   - Options: [datum](../glossary/d.md#datum) planes by constrained least-squares fits; [fiducial](../glossary/f.md#fiducial) registration errors.
   - Missing: open code for datum or reference-point-system alignment; a comparison of the ISO and ASME datum rules on CT points; registration uncertainty carried into dimensions.
5. [stage M (multi-scan fusion)](../stages/M-multi-scan-fusion.md)
   - Options: a Gaussian-process model of the residuals between dense CT points and sparse [tactile](../glossary/t.md#tactile-measurement) or optical points; covariance weighting.
   - No tool was found; CT-specific fusion sources are behind paywalls.
6. [stage N (dimensional evaluation)](../stages/N-dimensional-evaluation.md)
   - [Deviation to CAD](../glossary/n.md#nominalactual-comparison): [signed distances](../glossary/s.md#signed-distance) to [NURBS](../glossary/n.md#nurbs) surfaces; [winding numbers](../glossary/w.md#winding-number) and signed distance fields for defective meshes.
   - Fitting: [least squares](../glossary/l.md#least-squares-fit); [Chebyshev](../glossary/c.md#chebyshev-fit), [minimum zone](../glossary/m.md#minimum-zone), inscribed and circumscribed fits; tolerance assessment as constrained optimisation; cylinder detection.
   - Other measures: sampling and point-density weighting; [wall thickness](../glossary/w.md#wall-thickness) by rays, spheres or the [medial axis](../glossary/m.md#medial-axis); [warpage](../glossary/w.md#warpage) after alignment.
   - Filters and tests: the [robust Gaussian regression filter](../glossary/r.md#robust-gaussian-regression-filter) and [singular spectrum analysis](../glossary/s.md#singular-spectrum-analysis) for profiles; testing software against reference data.
   - Missing: open code for minimum zone, [datum reference frames](../glossary/d.md#datum-reference-frame), [ISO 16610 profile filters](../stages/iso-16610-filters.md), assigning points to STEP faces, and warpage.
7. [stage O (defects, voids and fill)](../stages/O-defects-voids-fill.md)
   - Interior defects cannot be analysed.
   - Surface-breaking [flaws](../glossary/f.md#flaw) show up only as deviations in [stage N (dimensional evaluation)](../stages/N-dimensional-evaluation.md); no source treats defect characterisation from a mesh.
8. [stage Q (uncertainty)](../stages/Q-uncertainty.md)
   - Options: point-cloud covariance models with spatially correlated errors or [essential point sets](../glossary/e.md#essential-point-set); [sensitivity matrices](../glossary/s.md#sensitivity-matrix) of fitted features; ICP covariance; multivariate GUM.
   - Lost: every contributor based on grey values (surface determination, segmentation, noise).
   - Missing: the covariance of a CT-derived point cloud (one paper is behind a wall [Senin et al. 2021](../sources/s/statistical-point-cloud-uncertainty_senin_2021.md)); CT uncertainty from a mesh alone.
9. [stage S (results data model)](../stages/S-results-data-model.md)
   - The result record can point back only to the system's export, not to grey values.

## What cannot be done from this level

- Examine the interior: [pores](../glossary/p.md#pore), [voids](../glossary/v.md#void), [inclusions](../glossary/i.md#inclusion), fibres, fill and material phases.
- Choose or check the surface determination, or estimate its uncertainty from grey values.
- Measure data quality ([stage P (data quality and limits)](../stages/P-data-quality.md)); the research found no quality indicator for meshes.
- Apply any correction to the [projections](../glossary/p.md#projection) or the volume.

## Gaps specific to this level

- No source quantifies CT measurement uncertainty from a mesh or point cloud alone.
- No source gives the covariance of a CT-derived point cloud in open form.
- No source gives the dimensional effect of [mesh smoothing](../glossary/m.md#mesh-smoothing), decimation or repair.
- Scale correction of meshes, and fusion of point sets with uncertainty, have no source and no open code.
- [stage H (interpolation and sampling)](../stages/H-interpolation.md) at this level (implicit surfaces with a variance, fitted to points) has no open code.

## Formats that carry this level

- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md) names VTK as the family among CT formats that carries meshes and points.
- STL is the example the data-level table names; [tessellated nominals](../topics/cad-and-pmi-inputs/tessellated-nominals.md) covers mesh formats on the CAD side.

## See also

- [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md) — the operations of step 2 in detail.
- [Point-set registration: ICP and global methods](../stages/point-set-registration.md) — the methods of step 4.
- [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md) — the methods of step 6.
- [Propagating uncertainty through point clouds](../stages/point-cloud-uncertainty-propagation.md) — the methods of step 8.

## Sources

- [Senin et al. 2021](../sources/s/statistical-point-cloud-uncertainty_senin_2021.md) — Statistical point cloud model to investigate measurement uncertainty in coordinate metrology

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table
- [overviews/T12.md](../../overviews/T12.md) — § 2 (column D4 of each table); § 3.5; § 5.1; § 5.2

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](../topics/cad-and-pmi-inputs/README.md)
- [Calibration and verification workflows (stage R)](../stages/R-calibration-and-verification.md)
- [Data levels](README.md)
- [Data quality and limits (stage P)](../stages/P-data-quality.md)
- [Datum and best-fit alignment](../stages/datum-and-best-fit-alignment.md)
- [Defect type coverage](../threads/defect-type-coverage.md)
- [Defects, voids and fill (stage O)](../stages/O-defects-voids-fill.md)
- [Dimensional evaluation (stage N)](../stages/N-dimensional-evaluation.md)
- [Experimental uncertainty routes](../stages/experimental-uncertainty-routes.md)
- [Fitting geometric elements](../stages/fitting-geometric-elements.md)
- [Gaps and open questions](../threads/gaps-and-open-questions.md)
- [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: P](../glossary/p.md)
- [Interpolation and sampling (stage H)](../stages/H-interpolation.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md)
- [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)
- [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)
- [Overview](../start/overview.md)
- [Pipeline from D2, steps 8 to 14](pipeline-from-d2-steps-8-to-14.md)
- [Point-set registration: ICP and global methods](../stages/point-set-registration.md)
- [Post-processed volume (data level D3)](D3-post-processed-volume.md)
- [Processing stages](../stages/README.md)
- [Projection correction (stage B)](../stages/B-projection-correction.md)
- [Propagating uncertainty through point clouds and fitted features](../stages/point-cloud-uncertainty-propagation.md)
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md)
- [RAW volumes and volume headers](../topics/ct-data-formats/raw-and-volume-headers.md)
- [Reconstruction (stage D)](../stages/D-reconstruction.md)
- [Registration (stage L)](../stages/L-registration.md)
- [Reproducibility and archival](../topics/reproducibility-and-archival/README.md)
- [Results data model (stage S)](../stages/S-results-data-model.md)
- [Results from the system software (data level D5)](D5-system-results.md)
- [Scale correction (stage G)](../stages/G-scale-correction.md)
- [Scan planning (stage A)](../stages/A-scan-planning.md)
- [Segmentation (stage J)](../stages/J-segmentation.md)
- [Surface determination (stage I)](../stages/I-surface-determination.md)
- [Surface representation (stage K)](../stages/K-surface-representation.md)
- [The processing pipeline](../start/pipeline.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- [Uncertainty (stage Q)](../stages/Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)
- [Wall thickness and warpage](../stages/wall-thickness-and-warpage.md)
<!-- referenced-by:end -->
