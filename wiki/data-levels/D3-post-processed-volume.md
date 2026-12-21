[Home](../README.md) › [Data levels](README.md) › D3 — Post-processed volume

# Post-processed volume (data level D3)

At this level the scanner delivers a reconstructed volume that its own software has already processed further: filtered, corrected for artefacts, perhaps reduced to 8-bit, cropped or resampled.
The same stages are open as for an unprocessed volume, but several methods assume the original noise of the volume, and the filters have changed it.

Previous: [D2 (reconstructed volume)](D2-reconstructed-volume.md) · Next: [D4 (surface mesh or point cloud)](D4-surface-mesh.md)

## In brief

- D3 is a [reconstructed volume](../glossary/r.md#reconstructed-volume) after post-processing chosen by the system, which no source says how to record.
- Compared with [D2 (reconstructed volume)](D2-reconstructed-volume.md), it has lost the original noise behaviour, because [filtering](../glossary/f.md#filtering) correlates the noise; it may also have lost [bit depth](../glossary/b.md#bit-depth), field of view or the original grid.
- Every stage open at D2 is open here; the outline differs only where methods assume unfiltered noise.
- Quality measures such as the [resolution](../glossary/r.md#resolution) and the noise spectrum then describe the filtered data, not the scanner.
- No source quantifies how the system's filters move the surface position.

## What this level contains

- A reconstructed volume of [grey values](../glossary/g.md#grey-value) after the system's post-processing: filters, [artefact](../glossary/a.md#artefact) reduction, perhaps 8-bit, cropped or rescaled.
- A [voxel size](../glossary/v.md#voxel-size), which after rescaling must be the spacing of the new grid.
- [Side data](../glossary/s.md#side-data) may come with it: scans of [reference objects](../glossary/r.md#reference-object), and the scan settings and logs.

## What it has lost

Compared with an unprocessed volume ([D2 (reconstructed volume)](D2-reconstructed-volume.md)), a post-processed volume has lost:

- the original noise behaviour, because filtering correlates the noise between neighbouring [voxels](../glossary/v.md#voxel);
- possibly bit depth (if reduced to 8-bit), field of view (if cropped) and the original grid (if rescaled);
- everything [D2 (reconstructed volume)](D2-reconstructed-volume.md) had already lost, such as the fixes that need [projections](../glossary/p.md#projection).

## Pipeline from D3

The outline follows [the D2 page](D2-reconstructed-volume.md) and lists only the differences.
Methods, tools with their licences, and sources are on each stage page.

1. [stage A (scan planning)](../stages/A-scan-planning.md) and [stage R (calibration and verification workflows)](../stages/R-calibration-and-verification.md) — as at [D2 (reconstructed volume)](D2-reconstructed-volume.md).
2. [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md)
   - The same volume-only methods as at [D2 (reconstructed volume)](D2-reconstructed-volume.md).
   - No source evaluates them on post-processed volumes, and no open code was found.
3. [stage F (noise and resolution)](../stages/F-noise-and-resolution.md)
   - [Denoising](../glossary/d.md#denoising) can be applied again.
   - [MTF](../glossary/m.md#modulation-transfer-function) and [noise power spectrum](../glossary/n.md#noise-power-spectrum) measured here describe the filtered data, not the scanner.
   - A noise power spectrum from two repeat scans needs both scans processed alike; no source discusses this.
4. [stage G (scale correction)](../stages/G-scale-correction.md)
   - Rescaling as at [D2 (reconstructed volume)](D2-reconstructed-volume.md).
   - If the system resampled the grid, the calibrated voxel size has to be the spacing after resampling; which spacing counts as "the calibrated voxel size" is an open question.
5. [stage P (data quality and limits)](../stages/P-data-quality.md)
   - The indicators can be computed, but describe the processed data.
   - [Detectability limits](../glossary/d.md#detectability-limit) stated for unprocessed volumes, such as those of a casting guideline [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md), are not re-derived for this level by any source.
6. [stage H (interpolation and sampling)](../stages/H-interpolation.md) and [stage I (surface determination)](../stages/I-surface-determination.md)
   - The same methods as at [D2 (reconstructed volume)](D2-reconstructed-volume.md).
   - [Uncertainty](../glossary/m.md#measurement-uncertainty) that rests on a noise model, such as the [level-crossing probability](../glossary/l.md#level-crossing-probability) from per-voxel [covariance](../glossary/c.md#covariance), assumes a noise the filters have changed.
   - No source quantifies how the filters shift the surface position.
7. [stage J (segmentation)](../stages/J-segmentation.md)
   - The same methods as at [D2 (reconstructed volume)](D2-reconstructed-volume.md).
   - [Random-walker](../glossary/r.md#random-walker) weights from a noise model, and mixture models, assume unfiltered noise statistics [Drees et al. 2022](../sources/n/noise-model-aware-random-walker-segmentation_drees_2022.md).
8. [stage K (surface representation)](../stages/K-surface-representation.md), [stage L (registration)](../stages/L-registration.md), [stage M (multi-scan fusion)](../stages/M-multi-scan-fusion.md) and [stage N (dimensional evaluation)](../stages/N-dimensional-evaluation.md)
   - As at [D2 (reconstructed volume)](D2-reconstructed-volume.md).
   - [Registration](../glossary/r.md#registration) on grey values assumes consistent grey values across scans; no source covers registration on post-processed volumes.
   - No source covers the effect of 8-bit [quantisation](../glossary/l.md#lossy-compression) on registration or [fusion](../glossary/d.md#data-fusion).
9. [stage O (defects, voids and fill)](../stages/O-defects-voids-fill.md)
   - The same methods as at [D2 (reconstructed volume)](D2-reconstructed-volume.md).
   - The casting guideline states that [sphericity](../glossary/s.md#sphericity) and [compactness](../glossary/c.md#compactness) of [pores](../glossary/p.md#pore) depend strongly on resolution [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md).
   - Pore counts depend on voxel size: about 1400 pores at high and about 8100 at low resolution in one [additively made](../glossary/a.md#additive-manufacturing) sample [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md).
10. [stage Q (uncertainty)](../stages/Q-uncertainty.md) and [stage S (results data model)](../stages/S-results-data-model.md)
    - As at [D2 (reconstructed volume)](D2-reconstructed-volume.md).
    - The unknown post-processing is a further [uncertainty](../glossary/u.md#uncertainty) contributor, for which there is no source.

## What cannot be done from this level

- Recover the original noise, bit depth, field of view or grid.
- Use, without new evidence, the methods and limits that assume unfiltered noise: noise-model [segmentation](../glossary/s.md#segmentation), noise-based surface uncertainty, detectability limits set for unprocessed data.
- Everything that cannot be done from [D2 (reconstructed volume)](D2-reconstructed-volume.md), such as recalibrating the geometry.

## Gaps specific to this level

- No source describes how the system's post-processing is recorded with the export.
- No source quantifies the effect of post-processing on the surface position or on dimensions.
- No source covers registration or fusion of post-processed volumes, or the effect of 8-bit quantisation on them.
- [stage M (multi-scan fusion)](../stages/M-multi-scan-fusion.md) has no source at this level, and [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md), [stage G (scale correction)](../stages/G-scale-correction.md) and [stage M (multi-scan fusion)](../stages/M-multi-scan-fusion.md) have no open code.

## Formats that carry this level

- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md) lists which formats carry processed volumes.
- The same volume formats as at [D2 (reconstructed volume)](D2-reconstructed-volume.md) apply: [raw files with a header](../topics/ct-data-formats/raw-and-volume-headers.md), [chunked array stores](../topics/ct-data-formats/chunked-array-stores.md) and [DICOM](../topics/ct-data-formats/diconde-and-dicom.md);
  [TIFF stacks](../topics/ct-data-formats/tiff-stacks.md) are also used for 8-bit copies.
- [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md) covers which spacing a file records.

## See also

- [Reconstructed volume (data level D2)](D2-reconstructed-volume.md) — the full volume outline that this page shortens.
- [Measuring resolution and noise](../stages/resolution-and-noise-measurement.md) — what the noise and resolution measures describe.
- [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md) — the kinds of filtering a system may have applied.

## Sources

- [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) — BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deut
- [Drees et al. 2022](../sources/n/noise-model-aware-random-walker-segmentation_drees_2022.md) — A Bhattacharyya coefficient-based framework for noise model-aware random walker image segmentation
- [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md) — Porosity Measurements and Analysis for Metal Additive Manufacturing Process Control

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table
- [overviews/T12.md](../../overviews/T12.md) — § 2 (column D3 of each table); § 3.4; § 5.1; § 5.2 (volume side; registration and fusion)

<!-- referenced-by:start -->
## Referenced by

- [Calibration and verification workflows (stage R)](../stages/R-calibration-and-verification.md)
- [Chunked array stores: Zarr, OME-Zarr and N5](../topics/ct-data-formats/chunked-array-stores.md)
- [Data levels](README.md)
- [Data quality and limits (stage P)](../stages/P-data-quality.md)
- [Defect detection and segmentation](../stages/defect-detection-and-segmentation.md)
- [Defect type coverage](../threads/defect-type-coverage.md)
- [Defects, voids and fill (stage O)](../stages/O-defects-voids-fill.md)
- [DICONDE and DICOM](../topics/ct-data-formats/diconde-and-dicom.md)
- [Dimensional evaluation (stage N)](../stages/N-dimensional-evaluation.md)
- [Experimental uncertainty routes](../stages/experimental-uncertainty-routes.md)
- [Gaps and open questions](../threads/gaps-and-open-questions.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)
- [Glossary: R](../glossary/r.md)
- [Interpolation and sampling (stage H)](../stages/H-interpolation.md)
- [Measuring resolution and noise](../stages/resolution-and-noise-measurement.md)
- [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)
- [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)
- [Overview](../start/overview.md)
- [Processing stages](../stages/README.md)
- [Projection correction (stage B)](../stages/B-projection-correction.md)
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md)
- [RAW volumes and volume headers](../topics/ct-data-formats/raw-and-volume-headers.md)
- [Reconstructed volume (data level D2)](D2-reconstructed-volume.md)
- [Reconstruction (stage D)](../stages/D-reconstruction.md)
- [Reconstruction uncertainty and reproducibility](../stages/reconstruction-uncertainty-and-reproducibility.md)
- [Registration (stage L)](../stages/L-registration.md)
- [Results data model (stage S)](../stages/S-results-data-model.md)
- [Scale correction (stage G)](../stages/G-scale-correction.md)
- [Scan planning (stage A)](../stages/A-scan-planning.md)
- [Segmentation (stage J)](../stages/J-segmentation.md)
- [Surface determination (stage I)](../stages/I-surface-determination.md)
- [Surface mesh or point cloud (data level D4)](D4-surface-mesh.md)
- [Surface representation (stage K)](../stages/K-surface-representation.md)
- [The processing pipeline](../start/pipeline.md)
- [TIFF stacks, BigTIFF and OME-TIFF](../topics/ct-data-formats/tiff-stacks.md)
- [Uncertainty (stage Q)](../stages/Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)
- [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)
- [Wall thickness and warpage](../stages/wall-thickness-and-warpage.md)
<!-- referenced-by:end -->
