[Home](../README.md) › [Data levels](README.md) › D2 — Reconstructed volume

# Reconstructed volume (data level D2)

At this level the scanner delivers the 3D volume of [grey values](../glossary/g.md#grey-value) that its own reconstruction computed, unfiltered, together with the [voxel size](../glossary/v.md#voxel-size).
It is the project's working assumption about its scanners, so this page carries the full [pipeline outline](../glossary/p.md#processing-pipeline) that the other [data level](../glossary/d.md#data-level) pages refer to.

Previous: [D1 (corrected projections)](D1-corrected-projections.md) · Next: [D3 (post-processed volume)](D3-post-processed-volume.md)

## In brief

- A D2 volume holds one grey value per [voxel](../glossary/v.md#voxel), stored as [floating point](../glossary/f.md#floating-point-arithmetic) or 16-bit, plus the voxel size.
- The [projections](../glossary/p.md#projection) are gone, so geometry recalibration, scatter correction and polychromatic correction can no longer be made.
- Very few [artefact](../glossary/a.md#artefact) corrections work from the volume alone, and the research found no open code that is confirmed for that use.
- Every stage from noise and [resolution](../glossary/r.md#resolution) to the result record can run on D2; the projection stages are done by the system.
- Scale correction has to rely on objects of known size scanned with or beside the part.
- Experimental [uncertainty](../glossary/m.md#measurement-uncertainty) routes remain; routes that need the projection geometry are lost.

## What this level contains

- A [reconstructed volume](../glossary/r.md#reconstructed-volume) of grey values that have not been filtered after reconstruction, as floating point or 16-bit numbers.
- The voxel size, which ties the grid to real lengths.
- Whatever the system's reconstruction did is fixed in the data: its algorithm, its corrections and its settings.
- [Side data](../glossary/s.md#side-data) may come with it: scans of [reference objects](../glossary/r.md#reference-object), and the scan settings and logs.
- The project assumes for now that its scanners deliver a volume like this, with a calibrated voxel size, which opens in Fiji (ImageJ) as [slices](../glossary/s.md#slice) and a 3D view.

## What it has lost

Compared with corrected projections ([D1 (corrected projections)](D1-corrected-projections.md)), a D2 volume has lost:

- the fixes that work in the projections: geometry recalibration, [scatter](../glossary/s.md#scatter) correction and [polychromatic](../glossary/p.md#polychromatic) (beam-hardening) correction;
- the choice of reconstruction algorithm and settings;
- what [D1 (corrected projections)](D1-corrected-projections.md) had already lost: the raw noise statistics and the choice of detector corrections.

## Pipeline from D2

The stages are listed in the order of the research's outline for this level, with the options side by side.
Methods, tools with their licences, and sources are on each stage page.

1. [stage A (scan planning)](../stages/A-scan-planning.md) and [stage R (calibration and verification workflows)](../stages/R-calibration-and-verification.md)
   - Planning and system verification as at [D0 (raw projections)](D0-raw-projections.md).
   - [stage C (geometry calibration)](../stages/C-geometry-calibration.md) is no longer open to the user; verification relies on scans of reference objects and on [stage G (scale correction)](../stages/G-scale-correction.md).
2. [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md)
   - Options: [beam-hardening correction](../glossary/b.md#beam-hardening-correction) by reprojecting the volume, which needs a [spectrum](../glossary/x.md#x-ray-spectrum) model and the attenuation of each material.
     One study reported tolerance to a ±10 % attenuation mismatch in simulation [Zhao et al. 2018](../sources/m/multi-material-beam-hardening-correction-ct_zhao_2018.md).
   - Options: learned [metal artefact reduction](../glossary/m.md#metal-artefact-reduction) in the volume; [ring artefact](../glossary/r.md#ring-artefact) removal in polar coordinates, which risks a loss of resolution [Zhu et al. 2024](../sources/d/dual-domain-regularization-ring-artifact-ct_zhu_2024.md);
     learned artefact removal combined with denoising and deblurring [Tsamos et al. 2023](../sources/n/noise-blur-removal-xct-synthcond_tsamos_2023.md).
   - Lost: every correction that works in the projections or by reprojection. No tool is confirmed for use on a volume alone.
3. [stage F (noise and resolution)](../stages/F-noise-and-resolution.md)
   - Measuring: [MTF](../glossary/m.md#modulation-transfer-function) and [edge spread function](../glossary/e.md#edge-spread-function) from edges in slices, which vary with position; MTF from the image alone; [noise power spectrum](../glossary/n.md#noise-power-spectrum) from two repeat scans; [structural resolution](../glossary/s.md#structural-resolution).
   - Reducing: [denoising](../glossary/d.md#denoising) ([total variation](../glossary/t.md#total-variation), [non-local means](../glossary/n.md#non-local-means), [bilateral](../glossary/b.md#bilateral-filter), median, learned); deblurring and [super-resolution](../glossary/s.md#super-resolution) networks, which can invent texture; [deconvolution](../glossary/d.md#deconvolution) with a measured [point spread function](../glossary/p.md#point-spread-function).
   - Missing: how denoising and deconvolution move the surface position or the dimensions; the studies on it are behind paywalls.
4. [stage G (scale correction)](../stages/G-scale-correction.md)
   - Options: rescaling from calibrated lengths scanned with or inside the part; a multiple-measurement route with a sphere standard; [drift](../glossary/t.md#thermal-drift) regression across a series of scans; temperature correction.
   - Lost: geometry adjustment followed by a new reconstruction, which needs [D0 (raw projections)](D0-raw-projections.md). No open code was found.
5. [stage P (data quality and limits)](../stages/P-data-quality.md)
   - Options: a [local quality value](../glossary/l.md#local-quality-value) per surface point; local [contrast-to-noise ratio](../glossary/c.md#contrast-to-noise-ratio); [detectability limits](../glossary/d.md#detectability-limit).
   - A guideline for castings states a contrast-to-noise ratio of at least 3 and a smallest detail of 2–3 voxels, or 8–27 voxels for a 3D feature [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md).
   - Missing: maps of reconstruction [uncertainty](../glossary/u.md#uncertainty), because no source's D2 export carries a variance; open code for flagging unreliable regions.
6. [stage H (interpolation and sampling)](../stages/H-interpolation.md)
   - Options: classical kernels; the spread between [interpolation](../glossary/i.md#interpolation) orders as model uncertainty; a blurred-interface mixture model for the [partial-volume effect](../glossary/p.md#partial-volume-effect);
     voxel [discretisation uncertainty](../glossary/d.md#discretisation-uncertainty) [Caebergs & Cox 2021](../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md).
   - Missing: the effect of the resampling kernel on CT dimensions; whether voxel values sit at centres or corners is unstated in several formats.
7. [stage I (surface determination)](../stages/I-surface-determination.md)
   - Options side by side: global [ISO50 threshold](../glossary/i.md#iso50-threshold); [local adaptive](../glossary/l.md#local-adaptive-threshold) and [iterative local](../glossary/i.md#iterative-local-thresholding) thresholds; gradient maxima with sub-voxel steps;
     [watershed](../glossary/w.md#watershed) with [surface nets](../glossary/s.md#surface-nets); CAD-guided start contours.
   - Per-point uncertainty: a local quality value; a [level-crossing probability](../glossary/l.md#level-crossing-probability) from the mean and [covariance](../glossary/c.md#covariance) of each voxel.
   - Missing: open code for [sub-voxel](../glossary/s.md#sub-voxel) surfaces with per-point uncertainty, and for fitting point-spread or edge-spread models.

Steps 8 to 14, from [stage J (segmentation)](../stages/J-segmentation.md) to [stage S (results data model)](../stages/S-results-data-model.md), are on [Pipeline from D2, steps 8 to 14](pipeline-from-d2-steps-8-to-14.md).

## What cannot be done from this level

- Correct the projections ([stage B (projection correction)](../stages/B-projection-correction.md)), recalibrate the geometry ([stage C (geometry calibration)](../stages/C-geometry-calibration.md)) or reconstruct again ([stage D (reconstruction)](../stages/D-reconstruction.md)).
- Correct [beam hardening](../glossary/b.md#beam-hardening), scatter or [metal artefacts](../glossary/m.md#metal-artefact) in the projections, or by a full reprojection loop from the [raw data](../glossary/r.md#raw-data).
- Reconstruct several scans of one part jointly, or register the [CAD model](../glossary/c.md#cad-model) to the projections.
- Derive the scale from [radiographs](../glossary/p.md#projection), or adjust the geometry and reconstruct again.
- Propagate the uncertainty of the geometry through a [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction).

## Gaps specific to this level

- Corrections that work on the volume alone have not been validated on industrial parts against dimensional reference values.
- No source quantifies how denoising, deconvolution or resampling moves the surface position or the dimensions.
- No source maps a 3D position-dependent point spread function for industrial [cone-beam](../glossary/c.md#cone-beam) CT, or the noise power spectrum of polychromatic systems with metal.
- No open paper compares scale-correction strategies when only a volume and a calibrated voxel size are delivered.
- No open code was found for artefact correction, scale correction or [fusion](../glossary/d.md#data-fusion) of several volumes at this level.

## Formats that carry this level

- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md) lists which format families carry volumes.
- Volumes travel as [raw files with a header](../topics/ct-data-formats/raw-and-volume-headers.md) ([NRRD](../glossary/n.md#nrrd), [MetaImage](../glossary/m.md#metaimage), [NIfTI](../glossary/n.md#nifti) and others), [TIFF stacks](../topics/ct-data-formats/tiff-stacks.md) of slices, [chunked array stores](../topics/ct-data-formats/chunked-array-stores.md),
  [HDF5 layouts](../topics/ct-data-formats/hdf5-nexus-and-data-exchange.md) and [DICOM and DICONDE](../topics/ct-data-formats/diconde-and-dicom.md).
- How the voxel size and the coordinate frame are stored is on [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md).

## See also

- [Pipeline from D2, steps 8 to 14](pipeline-from-d2-steps-8-to-14.md) — the second half of this outline.
- [Post-processed volume (data level D3)](D3-post-processed-volume.md) — the same volume after the system's own filtering.
- [Processing stages](../stages/README.md) — the grid of every stage against every data level.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — how uncertainty travels through the chain.

## Sources

- [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) — BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deut
- [Caebergs & Cox 2021](../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md) — Effect of considering a 2D or 3D image as a set of pixels or voxels on a computed quantity (EMUE-D5-1-PixelVoxelUncertainty, EMUE activity A2.3.1)
- [Tsamos et al. 2023](../sources/n/noise-blur-removal-xct-synthcond_tsamos_2023.md) — Noise and blur removal from corrupted X-ray computed tomography scans: A multilevel and multiscale deep convolutional framework approach with synthetic training data …
- [Zhao et al. 2018](../sources/m/multi-material-beam-hardening-correction-ct_zhao_2018.md) — Multi-materials beam hardening artifacts correction for computed tomography (CT) based on X-ray spectrum estimation
- [Zhu et al. 2024](../sources/d/dual-domain-regularization-ring-artifact-ct_zhu_2024.md) — A Dual-domain Regularization Method for Ring Artifact Removal of X-ray CT. arXiv:2403.08247

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; "Stage map"
- [PROJECT.md](../../PROJECT.md) — "Context"; "Inputs"
- [overviews/T12.md](../../overviews/T12.md) — § 1; § 2 (column D2 of each table); § 3 (reading note); § 3.3 steps 1–7; § 5.1; § 5.2 (volume side, scale)

<!-- referenced-by:start -->
## Referenced by

- [Calibration and verification workflows (stage R)](../stages/R-calibration-and-verification.md)
- [Chunked array stores: Zarr, OME-Zarr and N5](../topics/ct-data-formats/chunked-array-stores.md)
- [Corrected projections (data level D1)](D1-corrected-projections.md)
- [Data levels](README.md)
- [Data quality and limits (stage P)](../stages/P-data-quality.md)
- [Defect detection and segmentation](../stages/defect-detection-and-segmentation.md)
- [Defect type coverage](../threads/defect-type-coverage.md)
- [Defects, voids and fill (stage O)](../stages/O-defects-voids-fill.md)
- [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md)
- [DICONDE and DICOM](../topics/ct-data-formats/diconde-and-dicom.md)
- [Dimensional evaluation (stage N)](../stages/N-dimensional-evaluation.md)
- [Experimental uncertainty routes](../stages/experimental-uncertainty-routes.md)
- [Gaps and open questions](../threads/gaps-and-open-questions.md)
- [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [HDF5, NeXus and Data Exchange](../topics/ct-data-formats/hdf5-nexus-and-data-exchange.md)
- [Interpolation and sampling (stage H)](../stages/H-interpolation.md)
- [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)
- [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)
- [Overview](../start/overview.md)
- [Pipeline from D2, steps 8 to 14](pipeline-from-d2-steps-8-to-14.md)
- [Point-set registration: ICP and global methods](../stages/point-set-registration.md)
- [Post-processed volume (data level D3)](D3-post-processed-volume.md)
- [Processing stages](../stages/README.md)
- [Projection correction (stage B)](../stages/B-projection-correction.md)
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md)
- [Raw projections (data level D0)](D0-raw-projections.md)
- [RAW volumes and volume headers](../topics/ct-data-formats/raw-and-volume-headers.md)
- [Reconstruction (stage D)](../stages/D-reconstruction.md)
- [Reconstruction uncertainty and reproducibility](../stages/reconstruction-uncertainty-and-reproducibility.md)
- [Registration (stage L)](../stages/L-registration.md)
- [Results data model (stage S)](../stages/S-results-data-model.md)
- [Scale correction (stage G)](../stages/G-scale-correction.md)
- [Scan planning (stage A)](../stages/A-scan-planning.md)
- [Scatter estimation and correction](../stages/scatter-estimation-and-correction.md)
- [Segmentation (stage J)](../stages/J-segmentation.md)
- [Surface determination (stage I)](../stages/I-surface-determination.md)
- [Surface mesh or point cloud (data level D4)](D4-surface-mesh.md)
- [Surface representation (stage K)](../stages/K-surface-representation.md)
- [The processing pipeline](../start/pipeline.md)
- [TIFF stacks, BigTIFF and OME-TIFF](../topics/ct-data-formats/tiff-stacks.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- [Uncertainty (stage Q)](../stages/Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)
- [Wall thickness and warpage](../stages/wall-thickness-and-warpage.md)
<!-- referenced-by:end -->
