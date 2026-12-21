[Home](../README.md) › [Data levels](README.md) › D1 — Corrected projections

# Corrected projections (data level D1)

At this level the scanner delivers the X-ray images of the scan after its own detector corrections, such as [flat-field correction](../glossary/f.md#flat-field-correction) and the replacement of [bad pixels](../glossary/b.md#bad-pixel).
The user can still reconstruct the volume, but cannot redo or choose the corrections, and methods that need the raw detector counts no longer apply.

Previous: [D0 (raw projections)](D0-raw-projections.md) · Next: [D2 (reconstructed volume)](D2-reconstructed-volume.md)

## In brief

- D1 holds corrected [projections](../glossary/p.md#projection): flat-field and bad-pixel corrected, and perhaps [linearised for beam hardening](../glossary/b.md#beam-hardening-linearisation).
- It has lost the raw noise statistics and the choice of corrections; which corrections were applied, and whether that is recorded, is an open question.
- The pipeline is the one from [D0 (raw projections)](D0-raw-projections.md), minus the per-pixel and raw-count methods.
- [Geometry calibration](../glossary/g.md#geometry-calibration) is possible only if projections of a [calibration](../glossary/c.md#calibration) object are delivered as well.
- After reconstruction, the stages run as on a delivered volume ([D2 (reconstructed volume)](D2-reconstructed-volume.md)).

## What this level contains

- One corrected projection for each angle of the scan.
- Corrections the system has applied: flat-field, bad pixels, and perhaps beam-hardening linearisation.
- One radiography paper defines the "[original image](../glossary/r.md#raw-data)" as the first image after offset, gain and bad-pixel correction, which is this level [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md).
- [Side data](../glossary/s.md#side-data) may come with it: scans of calibration and [reference objects](../glossary/r.md#reference-object), and the scan settings and logs.

## What it has lost

Compared with raw projections ([D0 (raw projections)](D0-raw-projections.md)), corrected projections have lost:

- the raw noise statistics, which statistical models of the detector counts need;
- the choice of corrections: the system has decided which to apply and how, and the user cannot apply per-pixel methods to the [dark](../glossary/d.md#dark-field) and flat images.

## Pipeline from D1

The outline follows [the D0 page](D0-raw-projections.md) and lists only the differences.
Methods, tools with their licences, and sources are on each stage page.

1. [stage A (scan planning)](../stages/A-scan-planning.md) — as at [D0 (raw projections)](D0-raw-projections.md).
2. [stage R (calibration and verification workflows)](../stages/R-calibration-and-verification.md) — as at [D0 (raw projections)](D0-raw-projections.md).
3. [stage B (projection correction)](../stages/B-projection-correction.md), for what the system left undone
   - Options: only steps the system did not apply: [sinogram](../glossary/s.md#sinogram) filters against [rings](../glossary/r.md#ring-artefact) and stripes, [scatter](../glossary/s.md#scatter) estimation, beam-hardening linearisation.
   - Lost: per-pixel and spectral flat fields; flat-field [uncertainty](../glossary/m.md#measurement-uncertainty) carried into reconstruction; [Poisson-Gaussian models](../glossary/p.md#poisson-gaussian-noise-model) of raw counts.
4. [stage C (geometry calibration)](../stages/C-geometry-calibration.md)
   - Possible if projections of a calibration object are delivered at this level; the stage map tags geometry calibration as D0 only.
   - Methods and gaps as at [D0 (raw projections)](D0-raw-projections.md).
5. [stage D (reconstruction)](../stages/D-reconstruction.md)
   - As at [D0 (raw projections)](D0-raw-projections.md), except statistical models of the raw counts.
   - [Algebraic](../glossary/a.md#algebraic-reconstruction), [total-variation](../glossary/t.md#total-variation), learned and CAD-prior reconstruction remain.
6. [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md), [stage F (noise and resolution)](../stages/F-noise-and-resolution.md), [stage G (scale correction)](../stages/G-scale-correction.md) and [stage P (data quality and limits)](../stages/P-data-quality.md)
   - As at [D0 (raw projections)](D0-raw-projections.md), without the options based on raw noise.
   - [Phase retrieval](../glossary/p.md#phase-retrieval) acts on the corrected projections [Boone et al. 2012](../sources/s/single-image-phase-retrieval-comparison_boone_2012.md).
7. [stage H (interpolation and sampling)](../stages/H-interpolation.md) to [stage S (results data model)](../stages/S-results-data-model.md)
   - As on [the D2 page](D2-reconstructed-volume.md) and [its continuation](pipeline-from-d2-steps-8-to-14.md), applied to the user's own volume.
   - Extra at D1: [defect](../glossary/d.md#defect) detection on the projections, by sim-to-real [domain adaptation](../glossary/d.md#domain-adaptation) or 2D [void](../glossary/v.md#void) [segmentation](../glossary/s.md#segmentation).
   - Extra at D1: [registration](../glossary/r.md#registration) of the [CAD model](../glossary/c.md#cad-model) to radiographs; [joint reconstruction](../glossary/j.md#joint-reconstruction) of several poses.

## What cannot be done from this level

- Redo or change the corrections the system applied, or apply per-pixel and spectral flat fields of one's own.
- Use statistical models of the raw detector counts, in correction, reconstruction or noise estimation.
- Carry the [uncertainty](../glossary/u.md#uncertainty) of the flat fields into the reconstruction.

## Gaps specific to this level

- No source states how the corrections a system applied are recorded with its export.
- [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction) uncertainty needs the uncertainty of the geometry, which D1 data may not carry.
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md) notes that no source states whether the [DICOM](../glossary/d.md#dicom) radiographs a system delivers are corrected.

## Formats that carry this level

- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md) discusses what counts as corrected and which formats can say so.
- Some scan descriptions and [NeXus](../topics/ct-data-formats/hdf5-nexus-and-data-exchange.md) files have a flag for corrections already applied.
- [DICOM and DICONDE](../topics/ct-data-formats/diconde-and-dicom.md) radiographs may hold this level or [D0 (raw projections)](D0-raw-projections.md); the record does not say which.

## See also

- [Raw projections (data level D0)](D0-raw-projections.md) — the full projection-side outline that this page shortens.
- [Reconstructed volume (data level D2)](D2-reconstructed-volume.md) — the volume stages after one's own reconstruction.
- [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md) — the corrections a system may have applied.

## Sources

- [Boone et al. 2012](../sources/s/single-image-phase-retrieval-comparison_boone_2012.md) — Comparison of two single-image phase-retrieval algorithms for in-line x-ray phase-contrast imaging
- [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md) — 数字射线成像中原始图像数据的定义与保存 [Definition and preservation of original digital image data in digital radiography]

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row C
- [overviews/T12.md](../../overviews/T12.md) — § 2 (column D1 of each table, and stage B sources); § 3.2; § 5.2 (D1)

<!-- referenced-by:start -->
## Referenced by

- [Calibration and verification workflows (stage R)](../stages/R-calibration-and-verification.md)
- [Data levels](README.md)
- [Data quality and limits (stage P)](../stages/P-data-quality.md)
- [Defect detection and segmentation](../stages/defect-detection-and-segmentation.md)
- [Defects, voids and fill (stage O)](../stages/O-defects-voids-fill.md)
- [DICONDE and DICOM](../topics/ct-data-formats/diconde-and-dicom.md)
- [Dimensional evaluation (stage N)](../stages/N-dimensional-evaluation.md)
- [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)
- [Glossary: R](../glossary/r.md)
- [Interpolation and sampling (stage H)](../stages/H-interpolation.md)
- [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)
- [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)
- [Overview](../start/overview.md)
- [Phase-contrast edge effects](../stages/phase-contrast-edge-effects.md)
- [Processing stages](../stages/README.md)
- [Projection correction (stage B)](../stages/B-projection-correction.md)
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md)
- [Raw projections (data level D0)](D0-raw-projections.md)
- [Reconstructed volume (data level D2)](D2-reconstructed-volume.md)
- [Reconstruction (stage D)](../stages/D-reconstruction.md)
- [Registration (stage L)](../stages/L-registration.md)
- [Results data model (stage S)](../stages/S-results-data-model.md)
- [Scale correction (stage G)](../stages/G-scale-correction.md)
- [Scan planning (stage A)](../stages/A-scan-planning.md)
- [Segmentation (stage J)](../stages/J-segmentation.md)
- [Surface determination (stage I)](../stages/I-surface-determination.md)
- [Surface representation (stage K)](../stages/K-surface-representation.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty (stage Q)](../stages/Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)
- [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)
<!-- referenced-by:end -->
