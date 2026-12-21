[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › Raw data and data levels in CT files

# Raw data and data levels in CT files

A CT system can hand over its data at several stages, from the raw [projections](../../glossary/p.md#projection) to finished results; this wiki calls them the [data levels](../../glossary/d.md#data-level) [D0 (raw projections)](../../data-levels/D0-raw-projections.md) to [D5 (results from the system software)](../../data-levels/D5-system-results.md).
The word "raw" is used for more than one of them, and each format family can carry only some, so knowing which level a file holds comes before choosing a pipeline.

## In brief

- In this wiki, raw data ([D0 (raw projections)](../../data-levels/D0-raw-projections.md)) are the projections at each angle with their [dark](../../glossary/d.md#dark-field) and [flat](../../glossary/f.md#flat-field-correction) fields and the scan parameters.
- A Chinese radiography paper defines the "original image" as the first image after offset, gain and [bad pixel](../../glossary/b.md#bad-pixel) correction, which this wiki calls corrected projections ([D1 (corrected projections)](../../data-levels/D1-corrected-projections.md)).
- In DICOM, "raw" can also mean the stored pixel values as against values after rescaling.
- Published laboratory data sets keep raw counts, darks, flats taken before and after the scan, and the geometry, as separate files.
- Formats differ in the levels they carry: HDF5 tomography layouts hold [D0 (raw projections)](../../data-levels/D0-raw-projections.md); header formats and chunked stores hold volumes ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../../data-levels/D3-post-processed-volume.md)); DICOM spans projections, volumes and results.
- Vendor formats were out of reach; the record notes only that open tools have loaders for some of them.

## What "raw" means

- The data-level scheme of this research counts as [D0 (raw projections)](../../data-levels/D0-raw-projections.md) the projections at each angle, the dark and flat fields, and the scan parameters (voltage, current, filter, distances, angles, detector); see [Data levels](../../data-levels/README.md).
- A Chinese paper, written from a debate while national radiography standards were drafted, argues differently [Sun 2014](../../sources/r/raw-image-data-digital-radiography_sun_2014.md):
  - the original image is the first image after detector calibration (offset or dark, gain or flat, and bad-pixel correction);
  - it is neither the uncorrected converter output nor the offset or gain images themselves;
  - it should be stored at full [resolution](../../glossary/r.md#resolution) and [bit depth](../../glossary/b.md#bit-depth), with only detector calibration before storage;
  - display processing (windowing, contrast, [filtering](../../glossary/f.md#filtering), magnification) must not overwrite it; the methods and parameters used in evaluation are recorded instead of processed images.
- In DICOM, stored pixel values and values after [rescaling](../../glossary/r.md#rescale-slope-and-intercept) differ; one pipeline keeps the stored values and labels the rescaled ones "nominal" [Song 2026](../../sources/h/heritage-ct-dicom-pipeline_song_2026.md).
- The CTSimU scan description has a flag for whether the projections were already corrected, and counts of dark and flat images [CTSimU scenario format](../../sources/c/ctsimu-scenario-file-format_bam_2023.md).
- The NeXus detector class can state whether flat-field, pixel-mask and other corrections were already applied [NeXus base classes](../../sources/n/nexus-base-classes_niac_2026.md).

## What raw packages hold

- Walnut cone-beam data set, per sample and orbit [Der Sarkissian et al. 2019](../../sources/c/cone-beam-ct-walnut-data-collection_dersarkissian_2019.md):
  - one 16-bit TIFF per projection with raw counts, a dark field, flat fields before and after the orbit, the scanner script, and geometry files from motor positions and after correction;
  - an acquisition table: 40 kV, 12 W, 80 ms exposure, 2×2 [binning](../../glossary/b.md#binning) (effective pixel 149.6 µm), source–object distance 66 mm, source–detector distance 199 mm, magnification 3.016, 1201 projections per orbit at 0.3°;
  - preprocessing to line integrals with the dark and flat images by the [Beer-Lambert law](../../glossary/b.md#beer-lambert-law).
- 2D fan-beam data set [Kiss et al. 2023](../../sources/0-9/2detect-ct-dataset-machine-learning_kiss_2023.md):
  - per slice and mode a 16-bit [sinogram](../../glossary/s.md#sinogram) of 3,601 projections over 360°, a dark image and flats before and after each batch;
  - filter stack Sn 0.1, Cu 0.2, Al 0.5 mm; effective pixel 74.8 µm; source–object and source–detector distances 431.020 and 529.000 mm, derived from motor readings;
  - the scanner keeps a log file of every scan; raw and derived data sit in separate deposits with their own DOIs.
- Photon-counting data set: raw projections per [energy threshold](../../glossary/e.md#energy-threshold), detector calibration tables, calibration-phantom projections and reconstruction code [Zhou et al. 2025](../../sources/p/photon-counting-cone-beam-dataset_zhou_2025.md).
  - Geometry as two distances named SID and SDD in the source (140 and 325 mm), continuous scan, 1,440 views per orbit, four circular orbits.
- [NXtomo](../../glossary/n.md#nxtomo) marks each frame as projection, flat, dark or invalid in one stack [NXtomo definition](../../sources/n/nxtomo-application-definition_niac_2026.md); [Data Exchange](../../glossary/d.md#data-exchange) keeps darks and flats with their own angle arrays [De Carlo et al. 2014](../../sources/s/scientific-data-exchange-hdf5_decarlo_2014.md).
- A Russian scanner project keeps DICOM images, scanner settings, computed parameters, experiment [metadata](../../glossary/m.md#metadata) and reconstruction-algorithm records per experiment [Chasovnikov & Popov 2018](../../sources/c/ct-data-storage-algorithmisation_chasovnikov_2018.md).

## Data levels by format family

| format family | data levels the record names |
|---------------|------------------------------|
| DICOM, [DICONDE](../../glossary/d.md#diconde) | single radiographs ([D0 (raw projections)](../../data-levels/D0-raw-projections.md) or [D1 (corrected projections)](../../data-levels/D1-corrected-projections.md), not stated which); volumes ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../../data-levels/D3-post-processed-volume.md)); results in structured reports |
| NXtomo, Data Exchange (HDF5) | projections with darks and flats ([D0 (raw projections)](../../data-levels/D0-raw-projections.md)); NXtomoproc volumes ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md)) |
| Zarr, [OME-Zarr](../../glossary/o.md#ome-zarr), N5 | image volumes and label images ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../../data-levels/D3-post-processed-volume.md)) |
| TIFF stacks | raw projections and sinograms ([D0 (raw projections)](../../data-levels/D0-raw-projections.md)); slices ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md)); 8-bit copies ([D3 (post-processed volume)](../../data-levels/D3-post-processed-volume.md)) |
| RAW with NRRD, [MetaImage](../../glossary/m.md#metaimage), NIfTI, MRC, FITS | volumes ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../../data-levels/D3-post-processed-volume.md)) |
| VTK | volumes ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md)); meshes and points ([D4 (surface mesh or point cloud)](../../data-levels/D4-surface-mesh.md)) |
| FAV voxel format | voxel model with material and attached inspection results |

- DICOM projection objects (DX, XA) and volume objects (CT, Enhanced CT, X-ray 3D) are listed in the standard; X-ray 3D links a volume to its projections [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).
- The Chinese digital-radiography standard covers single radiographs, and so CT projections stored as radiographs [GB/T 43613-2023](../../sources/g/gbt-43613-dr-image-processing-communication_sac_2023.md); a German committee paper proposes DICONDE for large raw data [Vrana & DGZfP Subcommittee Interfaces 2020](../../sources/n/nde-4-0-digital-twin-interfaces_vrana_2020.md).
- OME-Zarr stores raw, processed and segmented data together [Moore et al. 2023](../../sources/o/ome-zarr-cloud-optimized_moore_2023.md).
- VTK documents image, mesh and point data in its formats [VTK file formats](../../sources/v/vtk-file-formats_vtk_2026.md).
- The FAV format attaches inspection results to a voxel model [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md).
- Results computed by a system's own software ([D5 (results from the system software)](../../data-levels/D5-system-results.md)) appear in the record only through [DICOM structured reports](../../glossary/d.md#dicom-structured-report); see [Formats for result records](../../stages/result-record-formats.md).

## Vendor formats

- Formats of individual scanner makers were out of reach under the project's rules on commercial documents; the record notes only that loaders exist.
- TIGRE ships loaders for several medical and micro-CT vendors plus Data Exchange, and states that no standard file format for sinograms exists [Biguri et al. 2025](../../sources/t/tigre-v3-iterative-toolbox_biguri_2025.md).
  Each maker stores measurements and scan parameters its own way, changing between software versions.
- An open reconstruction library reads two named vendor formats, NeXus and TIFF stacks, and other formats through a Data Exchange reader [Jørgensen et al. 2021a](../../sources/c/core-imaging-library-part1_jorgensen_2021.md).
- Users report that raw and metadata files are usually incompatible across scanners [Gignac et al. 2024](../../sources/t/tomography-users-research-network_gignac_2024.md).

## Gaps and open questions

- Whether "raw" means [D0 (raw projections)](../../data-levels/D0-raw-projections.md) or the detector-corrected image of the Chinese definition differs between sources; see [raw data](../../glossary/r.md#raw-data).
- Which data levels the project's scanners can deliver is not yet known.
- Whether DICOM radiographs delivered by a system are corrected is not stated in any source.

## See also

- [Data levels](../../data-levels/README.md) — the data levels [D0 (raw projections)](../../data-levels/D0-raw-projections.md) to [D5 (results from the system software)](../../data-levels/D5-system-results.md) and what each has lost.
- [Projection correction (stage B)](../../stages/B-projection-correction.md) — the corrections that turn [D0 (raw projections)](../../data-levels/D0-raw-projections.md) into [D1 (corrected projections)](../../data-levels/D1-corrected-projections.md).
- [Flat fields and ring correction](../../stages/flat-field-and-ring-correction.md) — dark and flat fields in use.
- [Archiving CT data](ct-data-archival.md) — what to keep for the long term.

## Sources

- [Biguri et al. 2025](../../sources/t/tigre-v3-iterative-toolbox_biguri_2025.md) — TIGRE v3: Efficient and easy to use iterative computed tomographic reconstruction toolbox for real datasets
- [Chasovnikov & Popov 2018](../../sources/c/ct-data-storage-algorithmisation_chasovnikov_2018.md) — Алгоритмизация системы хранения данных для компьютерного томографа [Algorithmisation of the data storage system for a computed tomograph]
- [De Carlo et al. 2014](../../sources/s/scientific-data-exchange-hdf5_decarlo_2014.md) — Scientific data exchange: a schema for HDF5-based storage of raw and analyzed data
- [Der Sarkissian et al. 2019](../../sources/c/cone-beam-ct-walnut-data-collection_dersarkissian_2019.md) — A cone-beam X-ray computed tomography data collection designed for machine learning
- [GB/T 43613-2023](../../sources/g/gbt-43613-dr-image-processing-communication_sac_2023.md) — GB/T 43613-2023 — 无损检测 数字射线检测图像处理与通信 (Non-destructive testing — Image processing and communication of digital radiographic testing)
- [Gignac et al. 2024](../../sources/t/tomography-users-research-network_gignac_2024.md) — The role of networks to overcome large-scale challenges in tomography: The non-clinical tomography users research network
- [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md) — JIS B 9442:2019 — 3Dモデル用FAVフォーマットの仕様 (Specification of FAV format for 3D models)
- [Jørgensen et al. 2021a](../../sources/c/core-imaging-library-part1_jorgensen_2021.md) — Core Imaging Library — Part I: a versatile Python framework for tomographic imaging
- [Kiss et al. 2023](../../sources/0-9/2detect-ct-dataset-machine-learning_kiss_2023.md) — 2DeteCT — A large 2D expandable, trainable, experimental Computed Tomography dataset for machine learning
- [Moore et al. 2023](../../sources/o/ome-zarr-cloud-optimized_moore_2023.md) — OME-Zarr: a cloud-optimized bioimaging file format with international community support
- [NEMA 2026](../../sources/d/dicom-ps3_nema_2026.md) — DICOM PS3 2026d — Digital Imaging and Communications in Medicine, Parts 1–22 (notably PS3.3 Information Object Definitions, PS3.5 Data Structures and Encoding, PS3.6 …
- [NeXus International Advisory Committee 2026a](../../sources/n/nexus-base-classes_niac_2026.md) — NeXus base classes NXsource, NXattenuator, NXfilter, NXdetector, NXtransformations
- [NeXus International Advisory Committee 2026b](../../sources/n/nxtomo-application-definition_niac_2026.md) — NXtomo (X-ray or neutron tomography raw data) and NXtomoproc (tomography reconstruction result) application definitions
- [Song 2026](../../sources/h/heritage-ct-dicom-pipeline_song_2026.md) — Pipeline integrating cultural heritage X-ray computed radiography and computed tomography data using DICOM. npj Heritage Science
- [Sun 2014](../../sources/r/raw-image-data-digital-radiography_sun_2014.md) — 数字射线成像中原始图像数据的定义与保存 [Definition and preservation of original digital image data in digital radiography]
- [Vrana & DGZfP Subcommittee Interfaces 2020](../../sources/n/nde-4-0-digital-twin-interfaces_vrana_2020.md) — NDE 4.0: The Fourth Revolution in Non-Destructive Evaluation: Digital Twin, Semantics, Interfaces, Networking, Feedback, New Markets and Integration into the Industrial …
- [VTK Developers 2026](../../sources/v/vtk-file-formats_vtk_2026.md) — VTK File Formats: Simple Legacy Formats; XML File Formats; VTKHDF File Format specification
- [WIPANO CTSimU Project 2023](../../sources/c/ctsimu-scenario-file-format_bam_2023.md) — CTSimU Scenario Descriptions — a data format specification in JSON, version 1.2 (2023-09-05)
- [Zhou et al. 2025](../../sources/p/photon-counting-cone-beam-dataset_zhou_2025.md) — A cone-beam photon-counting CT dataset for spectral image reconstruction and deep learning

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L2 topics 1, 2, 4, 8 and 9 (raw data and its preservation, data sets); L3 coverage (vendor formats)
- [overviews/P0.md](../../../overviews/P0.md) — § 3.4 (raw data defined); § 4 track T08 and the stage table (row B); § 6.2 (raw data)
- [AREAS.md](../../../AREAS.md) — "Data levels" table

<!-- referenced-by:start -->
## Referenced by

- [Acquisition metadata for CT metrology](ct-acquisition-metadata.md)
- [Archiving CT data](ct-data-archival.md)
- [Corrected projections (data level D1)](../../data-levels/D1-corrected-projections.md)
- [CT data formats and metadata](README.md)
- [Data levels](../../data-levels/README.md)
- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Flat fields and ring correction](../../stages/flat-field-and-ring-correction.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: R](../../glossary/r.md)
- [HDF5, NeXus and Data Exchange](hdf5-nexus-and-data-exchange.md)
- [National standards for NDT image data](national-nde-data-standards.md)
- [Post-processed volume (data level D3)](../../data-levels/D3-post-processed-volume.md)
- [Raw projections (data level D0)](../../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../../data-levels/D2-reconstructed-volume.md)
- [Results from the system software (data level D5)](../../data-levels/D5-system-results.md)
- [Surface mesh or point cloud (data level D4)](../../data-levels/D4-surface-mesh.md)
- [TIFF stacks, BigTIFF and OME-TIFF](tiff-stacks.md)
<!-- referenced-by:end -->
