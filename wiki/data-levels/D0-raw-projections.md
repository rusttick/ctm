[Home](../README.md) › [Data levels](README.md) › D0 — Raw projections

# Raw projections (data level D0)

At this level the scanner delivers the X-ray images straight from the detector, one for each angle, with the [dark](../glossary/d.md#dark-field) and [flat](../glossary/f.md#flat-field-correction) images used to correct them and the settings of the scan.
Nothing has been lost yet, so every [processing stage](../glossary/p.md#processing-stage) is open to the user, who makes their own volume.

Previous: none (top of the ladder) · Next: [D1 (corrected projections)](D1-corrected-projections.md)

## In brief

- D0 holds the raw [projections](../glossary/p.md#projection), the dark and flat fields, and the scan parameters.
- Every stage from planning to the result record can be reached, because the user corrects the projections and reconstructs the volume.
- The projection stages add options that no later level has: per-pixel corrections, [geometry calibration](../glossary/g.md#geometry-calibration), choice of reconstruction, [artefact](../glossary/a.md#artefact) correction in the projections.
- After reconstruction, the stages run as on a delivered volume ([D2 (reconstructed volume)](D2-reconstructed-volume.md)), with a few extra options that need projections.
- [Uncertainty](../glossary/m.md#measurement-uncertainty) routes that simulate the scan or vary the geometry need this level.
- Open code is missing for phantom-based geometry calibration, scale correction and reconstructions that report a variance.

## What this level contains

- One projection for each angle of the scan, as raw detector counts.
- Dark fields (images without X-rays) and flat fields (images without the part), which [stage B (projection correction)](../stages/B-projection-correction.md) uses to correct the detector's response.
- The scan parameters: [tube voltage](../glossary/t.md#tube-voltage) and current, filter, the distances of source and detector, the angles and the detector settings.
- [Side data](../glossary/s.md#side-data) may come with it: scans of calibration and [reference objects](../glossary/r.md#reference-object), and logs.

## What it has lost

Nothing: D0 is the top of the ladder of [data levels](../glossary/d.md#data-level).
Every lower level has lost something that D0 still holds.

## Pipeline from D0

The stages are listed in the order of the research's outline for this level, with the options side by side.
Methods, tools with their licences, and sources are on each stage page.

1. [stage A (scan planning)](../stages/A-scan-planning.md)
   - Options: [design of experiments](../glossary/d.md#design-of-experiments) on projection contrast; voltage chosen from material density; filter and voltage by simulation; simulated optimisation of the set-up; [trajectories](../glossary/t.md#trajectory) chosen for completeness; reach of robot systems.
   - Missing: open code for optimising orientation or trajectory; the planning literature on dimensional accuracy is behind paywalls.
2. [stage R (calibration and verification workflows)](../stages/R-calibration-and-verification.md), at system level, before or beside the scan
   - Options: [acceptance](../glossary/a.md#acceptance-test) and [reverification tests](../glossary/r.md#reverification-test) to [VDI/VDE 2630-1.3](../sources/v/vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011.md), [ASME B89.4.23](../sources/a/asme-b89-4-23-xct-performance-evaluation_asme_2020.md) or [JIS B 7440-11](../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md).
     The ISO part was only a draft [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md) in the research.
   - Options: [calibration](../glossary/c.md#calibration) of reference objects; geometry calibration inside the workflow (step 4).
   - Missing: which document a test should cite is an open question; no open code evaluates the tests beyond generic fitting.
3. [stage B (projection correction)](../stages/B-projection-correction.md)
   - Options: two-point, per-pixel or spectral flat fields; carrying the flat-field [uncertainty](../glossary/u.md#uncertainty) into reconstruction; [sinogram](../glossary/s.md#sinogram) filters against [rings](../glossary/r.md#ring-artefact) and stripes.
   - Options: a [Poisson-Gaussian noise model](../glossary/p.md#poisson-gaussian-noise-model) on raw counts; [scatter](../glossary/s.md#scatter) by kernels, learned estimation or inside reconstruction; [beam-hardening linearisation](../glossary/b.md#beam-hardening-linearisation); [detector lag](../glossary/d.md#detector-lag) only as a hardware mode.
   - Missing: lag, afterglow and burn-in correction for industrial panels; [bad pixel](../glossary/b.md#bad-pixel) detection; drift and [focal-spot](../glossary/f.md#focal-spot) movement from projections.
4. [stage C (geometry calibration)](../stages/C-geometry-calibration.md)
   - Options: bead [phantoms](../glossary/p.md#phantom) with [bundle adjustment](../glossary/b.md#bundle-adjustment); a single-position ball phantom; fitting a known object; per-view poses by differentiable projection; view-dependent detector offsets.
   - An uncertainty model of geometry errors exists.
   - Missing: open code for phantom-based [cone-beam](../glossary/c.md#cone-beam) calibration; no [container](../glossary/c.md#container-format) requires the geometry of each projection.
5. [stage D (reconstruction)](../stages/D-reconstruction.md)
   - Options: [FDK](../glossary/f.md#fdk-algorithm) and [filtered back-projection](../glossary/f.md#filtered-back-projection); [algebraic reconstruction](../glossary/a.md#algebraic-reconstruction); [total-variation](../glossary/t.md#total-variation) constraints; statistical and [polyenergetic reconstruction](../glossary/p.md#polyenergetic-reconstruction); blind [spectrum](../glossary/x.md#x-ray-spectrum) estimation.
   - Options: learned reconstruction; a CAD prior for sparse views; reconstructions that also give a variance per [voxel](../glossary/v.md#voxel).
   - [stage M (multi-scan fusion)](../stages/M-multi-scan-fusion.md) can sit here: [joint reconstruction](../glossary/j.md#joint-reconstruction) of several poses or energies.
   - Missing: [bitwise-reproducible](../glossary/b.md#bitwise-reproducibility) reconstruction; open code for variance-producing reconstruction; [helical](../glossary/h.md#helical-scan) and [laminography](../glossary/l.md#laminography) reconstruction.
6. [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md), in the projections or by reprojection
   - Options: multi-material [beam-hardening correction](../glossary/b.md#beam-hardening-correction) by reprojection; linearisation; [metal artefact reduction](../glossary/m.md#metal-artefact-reduction) in the projections; [cone-beam artefact](../glossary/c.md#cone-beam-artefact) correction; sinogram rings; scatter deconvolution; learned correction.
   - Missing: industrial metal-artefact methods are behind paywalls; attenuation data for real alloys and filled polymers.
7. [stage F (noise and resolution)](../stages/F-noise-and-resolution.md)
   - Options in the projections: [deconvolution](../glossary/d.md#deconvolution) with a measured pinhole [point spread function](../glossary/p.md#point-spread-function); deblurring of source and detector inside model-based reconstruction; [Noise2Inverse](../glossary/n.md#noise2inverse) on split projections.
   - Then every option of [the D2 outline](D2-reconstructed-volume.md).
8. [stage G (scale correction)](../stages/G-scale-correction.md)
   - Options: adjust the geometry from projections of a sphere framework, then reconstruct again; scale from radiographs of a calibrated hole grid; [voxel size](../glossary/v.md#voxel-size) against table position from sphere projections.
   - Or rescaling as at [D2 (reconstructed volume)](D2-reconstructed-volume.md). No open code was found at any level.
9. [stage P (data quality and limits)](../stages/P-data-quality.md)
   - Options: contrast in the projections; a [transmission threshold](../glossary/r.md#relative-transmission); [photon starvation](../glossary/p.md#photon-starvation); then the indicators of [D2 (reconstructed volume)](D2-reconstructed-volume.md).
   - One study of metal–polymer assemblies used a relative transmission of about 0.16 as the threshold [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md).
10. [stage H (interpolation and sampling)](../stages/H-interpolation.md) to [stage S (results data model)](../stages/S-results-data-model.md)
    - As on the D2 page and [its continuation](pipeline-from-d2-steps-8-to-14.md), applied to the user's own volume.
    - Extra at D0: per-voxel distributions from probabilistic reconstruction feed the [level-crossing probability](../glossary/l.md#level-crossing-probability); a model of edge position in the radiographs.
    - Extra at D0: [dual-energy](../glossary/d.md#dual-energy-ct) [fusion](../glossary/d.md#data-fusion) of two scans for surfaces; [phase retrieval](../glossary/p.md#phase-retrieval) on the projections.
    - Extra at D0: [registration](../glossary/r.md#registration) of the [CAD model](../glossary/c.md#cad-model) to radiographs or projections (no open code); learned reconstruction from sparse projections feeding [defect](../glossary/d.md#defect) [segmentation](../glossary/s.md#segmentation).
    - [stage Q (uncertainty)](../stages/Q-uncertainty.md): [simulation-based uncertainty](../stages/simulation-based-uncertainty.md) and [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction) need D0 geometry and its uncertainty; open virtual-CT codes are behind a login or absent.

## What cannot be done from this level

- Nothing is ruled out by the data themselves.
- What is missing is method and code: the gaps below hold at D0 and at every lower level.

## Gaps specific to this level

- Correction of detector lag, afterglow and burn-in for industrial panels; only a hardware-mode source exists.
- Detection of bad pixels, and estimation of drift and focal-spot movement from the projections.
- Estimation of the detector's photon-transfer parameters.
- Helical and laminography reconstruction.
- Bitwise-reproducible tomographic reconstruction; several tools note results that depend on GPU or library version.
- Open code for phantom-based cone-beam geometry calibration, for scale correction and for reconstructions that report a variance.

## Formats that carry this level

- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md) shows what "raw" means in different sources and which formats carry projections.
- [HDF5 layouts](../topics/ct-data-formats/hdf5-nexus-and-data-exchange.md) ([NXtomo](../glossary/n.md#nxtomo), [Data Exchange](../glossary/d.md#data-exchange)) keep projections with their dark and flat fields; [TIFF stacks](../topics/ct-data-formats/tiff-stacks.md) hold raw projections and [sinograms](../glossary/s.md#sinogram).
- [DICOM and DICONDE](../topics/ct-data-formats/diconde-and-dicom.md) hold single radiographs, without saying whether they are corrected.
- [Describing projection geometry in files](../topics/ct-data-formats/projection-geometry-conventions.md) and [Acquisition metadata for CT metrology](../topics/ct-data-formats/ct-acquisition-metadata.md) cover how the geometry and the scan settings are recorded.

## See also

- [Corrected projections (data level D1)](D1-corrected-projections.md) — the next level, after the system's own detector corrections.
- [Reconstructed volume (data level D2)](D2-reconstructed-volume.md) — the full outline of the volume stages.
- [Projection correction](../stages/B-projection-correction.md), [Geometry calibration](../stages/C-geometry-calibration.md) and [Reconstruction](../stages/D-reconstruction.md) — the three stages that only projections allow.

## Sources

- [ASME B89.4.23-2020](../sources/a/asme-b89-4-23-xct-performance-evaluation_asme_2020.md) — ASME B89.4.23-2020 — X-Ray Computed Tomography (CT) Performance Evaluation
- [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [ISO/DIS 10360-11:2021](../sources/i/iso-dis-10360-11-preview_iso_2021.md) — ISO/DIS 10360-11:2021 — Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the …
- [JIS B 7440-11:2024](../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md) — JIS B 7440-11:2024 — 製品の幾何特性仕様（GPS）－座標測定システム（CMS）の受入検査及び定期検査－第11部：X線CTの原理を用いた座標測定システム / Geometrical product specifications (GPS) — Acceptance and reverification tests …
- [VDI/VDE 2630 Blatt 1.3:2011-12](../sources/v/vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011.md) — VDI/VDE 2630 Blatt 1.3:2011-12 — = VDI/VDE 2617 Blatt 13:2011-12 Leitfaden zur Anwendung von DIN EN ISO 10360 für Koordinatenmessgeräte mit CT-Sensoren / Guideline for …

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table
- [overviews/T12.md](../../overviews/T12.md) — § 2 (column D0 of each table); § 2.5 sources for stage R; § 3.1; § 5.1; § 5.2 (projection side)

<!-- referenced-by:start -->
## Referenced by

- [Calibration and verification workflows (stage R)](../stages/R-calibration-and-verification.md)
- [Corrected projections (data level D1)](D1-corrected-projections.md)
- [Data levels](README.md)
- [Data quality and limits (stage P)](../stages/P-data-quality.md)
- [Defects, voids and fill (stage O)](../stages/O-defects-voids-fill.md)
- [DICONDE and DICOM](../topics/ct-data-formats/diconde-and-dicom.md)
- [Dimensional evaluation (stage N)](../stages/N-dimensional-evaluation.md)
- [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md)
- [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: R](../glossary/r.md)
- [HDF5, NeXus and Data Exchange](../topics/ct-data-formats/hdf5-nexus-and-data-exchange.md)
- [Interpolation and sampling (stage H)](../stages/H-interpolation.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)
- [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)
- [Overview](../start/overview.md)
- [Pipeline from D2, steps 8 to 14](pipeline-from-d2-steps-8-to-14.md)
- [Processing stages](../stages/README.md)
- [Projection correction (stage B)](../stages/B-projection-correction.md)
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md)
- [Reconstructed volume (data level D2)](D2-reconstructed-volume.md)
- [Reconstruction (stage D)](../stages/D-reconstruction.md)
- [Registration (stage L)](../stages/L-registration.md)
- [Results data model (stage S)](../stages/S-results-data-model.md)
- [Scale correction (stage G)](../stages/G-scale-correction.md)
- [Scan planning (stage A)](../stages/A-scan-planning.md)
- [Segmentation (stage J)](../stages/J-segmentation.md)
- [Simulation-based uncertainty](../stages/simulation-based-uncertainty.md)
- [Surface determination (stage I)](../stages/I-surface-determination.md)
- [Surface mesh or point cloud (data level D4)](D4-surface-mesh.md)
- [Surface representation (stage K)](../stages/K-surface-representation.md)
- [The processing pipeline](../start/pipeline.md)
- [TIFF stacks, BigTIFF and OME-TIFF](../topics/ct-data-formats/tiff-stacks.md)
- [Uncertainty (stage Q)](../stages/Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)
- [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)
<!-- referenced-by:end -->
