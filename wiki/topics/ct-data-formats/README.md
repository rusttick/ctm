[Home](../../README.md) › [Topics](../README.md) › CT data formats and metadata

# CT data formats and metadata

CT [projections](../../glossary/p.md#projection) and volumes are stored in many file formats, from medical and NDT standards to scientific containers, image stacks and raw files with a small header, and each records a different part of what is known about the scan.
A measurement pipeline depends on that record: the geometry, the [voxel size](../../glossary/v.md#voxel-size), what a voxel coordinate means and how [grey values](../../glossary/g.md#grey-value) are scaled all decide whether a measured length is right.

## In brief

- [DICONDE](../../glossary/d.md#diconde), the NDT version of [DICOM](../../glossary/d.md#dicom), is the NDT community's image data standard; its ASTM texts were recorded by title only, while DICOM itself was read in depth.
- [HDF5](../../glossary/h.md#hdf5) with [NeXus](../../glossary/n.md#nexus) or [Data Exchange](../../glossary/d.md#data-exchange) holds projections with their dark and flat fields, but no definition requires the distances of a laboratory cone-beam scan.
- Chunked stores ([Zarr](../../glossary/z.md#zarr), [OME-Zarr](../../glossary/o.md#ome-zarr), [N5](../../glossary/n.md#n5)) and TIFF stacks hold volumes and image series; RAW files need a header such as [NRRD](../../glossary/n.md#nrrd), [MetaImage](../../glossary/m.md#metaimage) or [NIfTI](../../glossary/n.md#nifti).
- Formats disagree on whether a voxel coordinate means the centre or the corner of a voxel, and several do not say.
- "Calibrated voxel size" can mean several spacings; a projection-based geometry cannot fix the absolute scale on its own.
- Projection geometry is written as a few circular-scan parameters, as named parameters or vectors per projection, or as projection matrices; conversions exist only in pairs.
- Only two field lists carry the [X-ray spectrum](../../glossary/x.md#x-ray-spectrum) and filters of a laboratory scan; users report that scanner [metadata](../../glossary/m.md#metadata) are incompatible across makers.
- No source covers archiving CT volumes or projections, or error bounds for [lossy compression](../../glossary/l.md#lossy-compression) of measurement data.

## Pages

- [DICONDE and DICOM](diconde-and-dicom.md) — the ASTM DICONDE family, the DICOM file structure and acquisition modules, and DICONDE in practice.
- [National standards for NDT image data](national-nde-data-standards.md) — Chinese, German, European, Japanese and Korean standards for NDT image data, including a voxel format.
- [HDF5, NeXus and Data Exchange](hdf5-nexus-and-data-exchange.md) — the HDF5 container, NeXus and [NXtomo](../../glossary/n.md#nxtomo), Data Exchange and netCDF-4.
- [Chunked array stores: Zarr, OME-Zarr and N5](chunked-array-stores.md) — Zarr versions 2 and 3, OME-Zarr and N5.
- [TIFF stacks, BigTIFF and OME-TIFF](tiff-stacks.md) — [BigTIFF](../../glossary/b.md#bigtiff), [OME-TIFF](../../glossary/o.md#ome-tiff), the ImageJ convention and how CT data sets use TIFF.
- [RAW volumes and volume headers](raw-and-volume-headers.md) — [RAW volumes](../../glossary/r.md#raw-volume) with NRRD, MetaImage, VTK, NIfTI, MRC and FITS headers.
- [Compression codecs inside CT formats](compression-codecs.md) — [DEFLATE](../../glossary/d.md#deflate), [Zstandard](../../glossary/z.md#zstandard), LZ4, Blosc and the codecs each container names; lossless and lossy compression of CT data.
- [Acquisition metadata for CT metrology](ct-acquisition-metadata.md) — field lists for source, spectrum, filters, detector, acquisition and processing; ontologies; what users report.
- [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md) — which spacing is the voxel size, where a voxel coordinate points, orientation and grey-value scaling.
- [Describing projection geometry in files](projection-geometry-conventions.md) — circular parameters, per-projection parameters, vectors and matrices, and their frames.
- [Raw data and data levels in CT files](raw-data-and-data-levels.md) — what "raw" means, what raw packages hold, and which [data levels](../../glossary/d.md#data-level) each format family carries.
- [Archiving CT data](ct-data-archival.md) — archival assessments, the FITS permanence rule, repository and library practice, integrity checks.

## How this bears on the pipeline

- [stage B (projection correction)](../../stages/B-projection-correction.md) — what counts as [raw data](../../glossary/r.md#raw-data), and dark and flat fields stored with the projections and their angles.
- [stage C (geometry calibration)](../../stages/C-geometry-calibration.md) — how the measured geometry is written down and exchanged between tools.
- [stage D (reconstruction)](../../stages/D-reconstruction.md) — reconstruction tools read projections and geometry in their own conventions; vendor formats only through loaders.
- [stage G (scale correction)](../../stages/G-scale-correction.md) — which spacing a file calls the voxel size, and scaling factors with [uncertainty](../../glossary/u.md#uncertainty) in metadata [schemas](../../glossary/s.md#schema).
- [stage H (interpolation and sampling)](../../stages/H-interpolation.md) — whether voxel coordinates refer to centres or corners, and how grey values are scaled.
- [stage J (segmentation)](../../stages/J-segmentation.md) — label volumes stored with the raw data, or material per voxel.
- [stage K (surface representation)](../../stages/K-surface-representation.md) — VTK formats for meshes and points.
- [stage S (results data model)](../../stages/S-results-data-model.md) — scan and processing metadata that a result record points to; [DICOM structured reports](../../glossary/d.md#dicom-structured-report).

## Open questions across the subject

- Which spacing is "the calibrated voxel size" of the project brief: detector pitch, reconstruction spacing or a corrected value.
- Whether a voxel coordinate refers to a centre or a corner, in formats that do not state it.
- How grey values of industrial CT should be scaled, since the medical water–air scale does not apply.
- Which container should hold cone-beam distances or per-projection geometry: none requires them, and conversions between conventions are pairwise.
- How spectrum and filter data should be recorded beyond the two field lists that have them; DICOM's filter codes lack industrial alloys.
- What error bounds are acceptable for lossy compression of CT measurement data.
- How CT volumes and projections should be archived; no archival assessment covers DICOM, NIfTI, NRRD or Zarr.
- What it means for quantitative use that DICONDE files reuse patient fields and that access copies rescale grey values.

<details>
<summary>Terms in other languages</summary>

- German: Zerstörungsfreie Prüfung (ZfP) — non-destructive testing; DGZfP; ZfP 4.0; Verwaltungsschale — asset administration shell; revisionssicher — revision-safe (archiving); Merkblatt; Datenformate
  - Modell für ein universelles Datenformat in der zerstörungsfreien Prüfung — generic NDE data format model (CEN CR 13935); Übergreifende Themen der zerstörungsfreien Prüfung (DIN committee NA 062-11-01 AA); Lehrstuhl für Röntgenmikroskopie
- Chinese: 无损检测 数字图像处理与通信 — NDT digital imaging and communication (the DICONDE counterpart); 数字射线检测图像处理与通信 — image processing and communication of digital radiographic testing
  - 原始图像数据 — original image data; 偏移校正 / 增益校正 / 坏像素校正 — offset / gain / bad-pixel correction; 工业计算机层析成像 — industrial CT
  - 文件元信息 — file meta information; 导言 — preamble; 前缀 — prefix; 数据元素 — data element; 传输语法 — transfer syntax; 隐式/显式VR — implicit/explicit VR
  - 组件名称 — component name; 材料名称 — material name; 信息对象定义 — information object definition
- Japanese: 3Dモデル用FAVフォーマット — FAV format for 3D models (JIS B 9442); 検査結果データ — inspection result data; ボクセル; 非破壊試験 / 非破壊検査; デジタル化動向; ディジタルラジオグラフィ
- Korean: 비파괴검사 — NDT; 의료영상 전송 표준 — DICOM (KS X ISO 12052); 컴퓨터 단층촬영을 위한 방사선 투과법 (KS B ISO 15708)
- Russian: система хранения данных (СХД) — data storage system; метаданные эксперимента — experiment metadata; головной XML-файл — head XML file; формат DCM — DCM format; неразрушающий контроль; цифровая радиография
- Portuguese: senograma — sinogram; compressão sem perdas — lossless compression; transformada wavelet de inteiros — integer wavelet transform; bits por pixel — bits per pixel

</details>

## See also

- [Data levels](../../data-levels/README.md) — the data levels D0 to D5 that formats carry.
- [Geometry calibration (stage C)](../../stages/C-geometry-calibration.md) — measuring the geometry; its section "Describing the geometry" summarises the conventions.
- [Formats for result records](../../stages/result-record-formats.md) — result formats, DICOM structured reports and scan metadata in records.
- [CAD and PMI inputs](../cad-and-pmi-inputs/README.md) — formats of the nominal part the CT data are compared with.
- [Reproducibility and archival](../reproducibility-and-archival/README.md) — archival concepts, packaging and provenance.
- [X-ray physics and material limits](../xray-physics-and-material-limits/README.md) — the physics behind spectrum, filter and detector fields.

## Sources

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 overview (scope, topics, coverage, cross-area holdings, open questions, terminology); L2 Phase 2 hand-offs
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-04; § 3.4, 3.5, 3.8, 3.9, 3.10; § 4 tracks T02, T08, T09, T10 and the stage table; § 5.1 items of P0-04; § 5.2; § 6.2
- [AREAS.md](../../../AREAS.md) — "Data levels"; scope note and scope additions for P0-04
- [PROJECT.md](../../../PROJECT.md) — "Context" (data opened in Fiji; calibrated voxel size)
