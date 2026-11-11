pass-state: language-sweep complete 2026-11-11
progress: language sweep finished: 13 new entries (73 in total), 2 entries extended (iso-12052, din-ts-25498 cross-reference), 2 exclusions, 5 blocked. Next pass: gap fill.

# P0-04 digest — CT volume and projection data formats and metadata

## L3 overview

Scope: containers and headers for reconstructed CT volumes and projection stacks (DICOM/DICONDE, HDF5 with NeXus or Data Exchange, netCDF-4,
Zarr v2/v3, OME-Zarr, N5, TIFF/BigTIFF/OME-TIFF and the ImageJ TIFF convention, RAW plus header (NRRD, MetaImage), VTK, NIfTI-1/2, MRC, FITS),
the codecs used inside them, projection-geometry description conventions, archival suitability, and the metadata a metrology pipeline needs
(voxel size and its definition, origin/orientation, value scaling, geometry, source and spectrum, filtration, detector, corrections, provenance).

Topics and where they stand after seed + snowball + language sweep (details in L2):
1. NDT imaging data standard (DICONDE/DICOM): ASTM texts designation-only; DICOM itself read in depth (CT, Enhanced CT functional groups, DX detector, X-ray 3D, file meta, filter-material codes, codec list). Two DICONDE practice papers blocked.
2. HDF5-based containers: HDF5 spec, filter-id registry, NeXus (paper, NXtomo, base classes, no lab cone-beam definition exists), Data Exchange (paper + online reference), netCDF-4 (LoC), NXtomo conversion practice (ESRF).
3. Chunked cloud-native arrays: Zarr v2 and v3, OME-NGFF 0.5, N5, Blosc2 framing.
4. TIFF stacks: BigTIFF, OME-TIFF, ImageJ user guide and the ImageJ ImageDescription/XResolution convention from source code.
5. RAW plus header and other volume headers: NRRD, MetaImage, VTK, NIfTI-1 and NIfTI-2, MRC2014, FITS 4.0.
6. Metadata content for lab CT: lab_CT JSON schema, CT ontology (and its PMDco base), CTSimU scenario/metadata JSON (geometry with uncertainties and drifts, detector, source spectrum, filters), data-descriptor examples (walnut, 2DeteCT, photon-counting), community statements (NoCTURN, natural-history micro-CT handbook).
7. Projection geometry conventions (B2 addition): five-parameter circular (Data Exchange/NXtomo minimum), named per-projection parameter sets (RTK 9 parameters with IEC 61217 frames; TIGRE v3 with per-projection Euler angles, CoR shift, detector rotation), free vector geometry (ASTRA, tomosipo simple vs vector, CTSimU centre + basis vectors + deviations/drifts), and 3×4 projection matrices (RTK XML, Graetz 2021 with exact matrix ↔ vector conversion and its scale ambiguity).
8. Codecs inside formats and their IP status (B2 addition, shared with P0-11): open format descriptions with no restriction statement were recorded (Zstandard RFC 8878, LZ4 frame/block, Blosc2); the DEFLATE RFC, the ITK guide and a LoC GeoTIFF page were excluded by identifier (§ 4.2); JPEG 2000 family texts were not opened (grey); HDF5 registry shows codec licences vary from BSD/MIT/GPL to proprietary end-user licences.
10. National and regional counterparts of DICONDE (language sweep 2026-11-11): China has GB/T 30821-2014 (base) and GB/T 43613-2023 (digital radiography), no CT-specific part; Germany has the DIN/TS 25498 project (title modelled on ISO 12052, planned as an EN) and a DGZfP Merkblatt ZfP 4.0-01 (excluded, DRM); CEN CR 13935:2000 is an older withdrawn European NDE data model; no JIS, KS, GOST or French counterpart found; Japan has a voxel-format JIS (B 9442, FAV); Korea lists only ASTM DICONDE documents and KS X ISO 12052 (DICOM).
9. Archival suitability (B2 addition, shared with P0-11): FITS permanence rule; LoC assessments for BigTIFF, FITS, netCDF-4; LoC Recommended Formats Statement 2025–26 has no category for volumetric/tomographic data; TomoBank and 2DeteCT show "original format + normalised copy + per-dataset DOI" practice.

Coverage:
- Good: open container and header specifications; geometry conventions in open reconstruction tools; lab-CT metadata field lists.
- Partial: DICONDE (designation-only by rule; papers mostly behind ndt.net bot wall or login); codec specifications (several excluded or grey by IP rule); archival assessments (LoC has no DICOM, NIfTI, NRRD or Zarr pages).
- Language sweep done (zh, ja, de, ko first; fr, ru, it, es, pl, cs, pt checks): national standards found by catalogue facts; DICONDE practice literature in zh/de/ru; raw-data definition (Sun 2014); lossless sinogram compression (pt thesis).
- Not covered: EMVA 1288 detector characterisation (excluded on its rights notice; human-read decision for the orchestrator); netCDF/CF (fetched, judged off-domain, kept as gap-fill lead); vendor formats (out of reach by § 4.3; recorded only as "loaders exist").

Cross-area holdings (not duplicated): P0-07 (CT standards and scan-parameter reporting), P0-05 (ISO 15708-3), P0-08 (CTSimU2 simulation paper; detector physics), P0-09 (AdvanCT report naming openCTJSON), P0-11 (OAIS, PREMIS, BagIt, LoC sustainability factors), P0-12 (AAS, DCC).

Open questions raised by the sources (recorded, not answered):
- Voxel coordinate reference (centre vs corner): explicit in NRRD (centring), MRC2014 (corner), MetaImage (spacing vs size), VTK (point vs cell), FITS (WCS reference pixel); not stated in OME-NGFF 0.5, N5 README or the ImageJ convention.
- Which spacing is "the calibrated voxel size": DICOM separates Imager Pixel Spacing (at detector) from reconstruction pixel spacing; lab_CT and CTSimU carry scaling or uncertainty fields; Graetz 2021 states that projection matrices cannot fix absolute scale without prior knowledge.
- Grey-value scaling: DICOM rescale (HU default), NIfTI scl_*, FITS BSCALE/BZERO, ImageJ cf/c0…/vunit; industrial CT is not on a water/air scale (heritage-ct-dicom-pipeline_song_2026).
- Geometry: no container standard requires cone-beam distances or per-projection vectors; CTSimU, RTK XML and TIGRE/ASTRA conventions differ in frames, angle orders and origins (RTK detector origin at (0,0) of its frame, TIGRE uv origin at the bottom-left, CTSimU image origin top-left); conversion rules exist only pairwise.
- Spectrum and filters: explicit spectrum only in lab_CT and CTSimU (photons per s·sr·mA per bin, window included, filters excluded); DICOM filter-material codes lack typical industrial filter alloys.
- Lossy compression: several HDF5/Zarr filters are lossy or quantising; no metrology-specific guidance on acceptable error bounds was found (Mancini 2018 blocked).

Saturation (language sweep, 2026-11-11): the last 12 distinct queries or steps gave 2 new included items (about 5–10 % of relevant hits); national-language axes near saturation; remaining gaps are access-blocked (DGZfP Merkblatt human-read only, Kontrol' Diagnostika 2025, J-STAGE PDF).
Earlier saturation: snowball axes close to saturation — the last 10 queries/snowball steps (5 Crossref, 5 OpenAlex saturation queries plus 3 forward-citation steps) gave 3 new relevant items out of about 110 hits (< 10 %).
Area overall not saturated: gap fill not done; DICONDE literature is access-limited rather than exhausted.

Terminology (with original-language terms where met):
- DICONDE/DICOM: IOD, module, macro, functional group (shared/per-frame), tag, VR, VM, type 1/1C/2/2C/3, UID, transfer syntax, file meta information, preamble, "DICM" prefix, Imager Pixel Spacing, Detector Element Spacing, context group (CID).
- NeXus/Data Exchange: NXentry, NXinstrument, NXdetector, NXsource, NXsample, NXdata, NXprocess, NXtransformations, application definition, NXDL, image_key; exchange/data, data_dark, data_white, theta; dxfile; VDS (virtual dataset).
- Chunked arrays: group, array, chunk, shard, codec, filter pipeline, filter id, store, .zarray/.zattrs, zarr.json, attributes.json, multiscales, coordinateTransformations, fill_value, dimension_separator, meta-compressor, shuffle/bitshuffle, frame, skippable frame, checksum.
- Headers: detached header, space directions/origin, centring, ElementSpacing vs ElementSize, qform/sform, pixdim, BITPIX, BSCALE/BZERO, WCS (CRPIX, CRVAL, CDELT, PC/CD), ImageDescription, XResolution/ResolutionUnit, spacing= (ImageJ).
- Geometry: SOD/DSO, ODD, SDD/DSD, SAD/SID (IEC 61217 naming), magnification, CoR offset, gantry/out-of-plane/in-plane angle, Euler ZYZ, detector tilt/shift, vector geometry (s, d, u/v or H/V), projection matrix (3×4), deviation, drift, known_to_reconstruction, laminography.
- Archival: sustainability factors, preferred/acceptable format, permanence rule ("once FITS, always FITS").
- German terms met: Zerstörungsfreie Prüfung (ZfP); DGZfP; Lehrstuhl für Röntgenmikroskopie (source affiliation); ZfP 4.0; Verwaltungsschale (AAS); revisionssicher (revision-safe archiving); Merkblatt; Datenformate; Modell für ein universelles Datenformat in der ZfP (CR 13935); Übergreifende Themen der ZfP (DIN NA 062-11-01 AA).
- Chinese: 无损检测 数字图像处理与通信 (NDT digital imaging and communication, = DICONDE); 数字射线检测图像处理与通信 (DR image processing and communication); 原始图像数据 (original image data); 偏移/增益/坏像素校正 (offset/gain/bad-pixel correction); 文件元信息, 导言, 前缀, 数据元素, 传输语法, 隐式/显式VR; 组件名称, 材料名称; 工业计算机层析成像 (industrial CT).
- Japanese: 3Dモデル用FAVフォーマット (FAV voxel format, JIS B 9442); ボクセル; 検査結果データ; 非破壊試験 / 非破壊検査; デジタル化動向; ディジタルラジオグラフィ.
- Korean: 비파괴검사 (NDT); 의료영상 전송 표준 (DICOM, KS X ISO 12052); 컴퓨터 단층촬영을 위한 방사선 투과법 (KS B ISO 15708).
- Russian: система хранения данных (СХД); метаданные эксперимента; формат DCM; неразрушающий контроль; цифровая радиография.
- Portuguese: senograma; compressão sem perdas; transformada wavelet de inteiros; bits por pixel.

## L2 topic digests

### 1. NDT imaging data standard: DICONDE and DICOM
- Base and method practices (all blocked:PW, catalogue facts only): astm-e2339-diconde_astm_2021 (base), astm-e2767-diconde-ct_astm_2024 (CT),
  astm-e2699-diconde-dr_astm_2023 (DR, i.e. projections), astm-e2738-diconde-cr_astm (CR), astm-e3147-diconde-interoperability_astm_2025,
  astm-e3169-diconde-guide_astm (guide); older field list astm-e1475-radiological-data-fields_astm_2023.
  Further family members named in sources: E2663 (UT), E2934 (ET), E3440 (thermography), E3463-25 (interoperability for image and presentation-state display).
- The ASTM store states that use of AI on ASTM standards is prohibited; any bought copy is human-read only (see excluded.md and the log).
- Free base: dicom-ps3_nema_2026 (CT Image module acquisition fields, X-ray filtration macro, image-plane geometry, X-ray 3D acquisition linking volumes to projections); iso-12052-dicom_iso_2026 is the ISO adoption.
- Use in practice: diconde-ndt-data-exchange_jacob_2023 (conversion with DCMTK/pydicom; component/study/series/instance; coordinate-system transforms; few DICONDE-aware open tools);
  diconde-asset-administration-shell_leinenbach_2026 (DICONDE only as PDF tables; mapping to AAS submodels; list of method documents in 2026);
  heritage-ct-dicom-pipeline_song_2026 (non-medical CT stored as standard DICOM CT objects with a private group, validator-checked; raw stored values vs nominal HU);
  diconde-fair-data-nde40_casperson_2025 (blocked:PW handbook chapter).

### 2. HDF5-based containers
- Physical layer: hdf5-file-format-specification-4_hdfgroup_2026 (superblock, object headers, chunked and virtual layouts, filter pipeline, checksums).
- Schemas on top: nexus-data-format_koennecke_2015 (hierarchy, base classes, application definitions, transformation chains, processing provenance);
  nxtomo-application-definition_niac_2026 (minimum raw and reconstructed tomography content); nexus-base-classes_niac_2026 (source voltage/current/target, filters, detector sensor and corrections);
  scientific-data-exchange-hdf5_decarlo_2014 (technique-centred schema, mandatory units, provenance table).
- VTKHDF maps VTK image data onto HDF5 (vtk-file-formats_vtk_2026).

### 3. Chunked, cloud-native arrays
- zarr-v3-core-specification_zarr_2023 (arrays, groups, codecs, sharding, stores);
  ome-ngff-specification-0-5_ngff_2025 (axes with units, per-level scale and translation, labels);
  ome-ngff-next-generation_moore_2021 (translation vs conversion; TIFF vs HDF5 vs Zarr access benchmark, as reported);
  ome-zarr-cloud-optimized_moore_2023 (ecosystem, multiple metadata standards side by side, planned transformations and versioning).

### 4. TIFF stacks
- bigtiff-format-description_loc_2024 (64-bit offsets beyond 4 GB); ome-tiff-specification_ome_2025 (OME-XML in ImageDescription; physical sizes; multi-file UUID sets);
  imagej-user-guide_ferreira_2012 (stack, hyperstack, virtual stack; pixel width/height, voxel depth, unit; raw import parameters).
- Data sets delivered as one TIFF per projection or slice: cone-beam-ct-walnut-data-collection_dersarkissian_2019; TIFF stacks as reader input in core-imaging-library-part1_jorgensen_2021; TIFF size limits and sidecar files noted in scientific-data-exchange-hdf5_decarlo_2014.

### 5. RAW plus text header, and other volume headers
- nrrd-format-definition_kindlmann_2005 (detached header over raw files, byte/line skip, space directions and origin, cell/node centring);
  metaio-metaimage-documentation_itk_2012 (HeaderSize, byte order, spacing vs size, slice lists, offset and rotation);
  imagej-user-guide_ferreira_2012 (raw import dialog parameters);
  vtk-file-formats_vtk_2026 (legacy STRUCTURED_POINTS, XML ImageData, VTKHDF with Direction);
  nifti-1-data-format_cox_2004 (qform/sform affines with frame codes, units, value scaling);
  mrc2014-format-extensions_cheng_2015 (fixed binary header, voxel size = cell length / intervals, origin at corner of first pixel, statistics sentinels).

### 6. Metadata content needed for lab CT metrology
- Field lists: lab-ct-metadata-schema_kit_2024 (source, target, filters, geometry, scaling factors, detector, acquisition, reconstruction, environment, uncertainty fields);
  dicom-ps3_nema_2026 (CT acquisition and filtration); nexus-base-classes_niac_2026 (source and detector fields); NXtomo minimum set.
- Semantic approach: nano-ct-ontology-eln_kirchner_2026 (NeXus-aligned hierarchy as OWL/SHACL with QUDT units; split into synchrotron and lab-CT schemas).
- Worked package example with full acquisition table: cone-beam-ct-walnut-data-collection_dersarkissian_2019.
- Provenance of processing: NXprocess (nexus-data-format_koennecke_2015, NXtomoproc), Data Exchange provenance table, OME-Zarr labels kept with raw data, DICOM UIDs and frame of reference.

### 7. Projection geometry description
- Circular-parameter vs per-projection vector geometry: astra-toolbox-fast-flexible_vanaarle_2016; cone-beam-ct-walnut-data-collection_dersarkissian_2019 (geometry files as motor-derived and as corrected);
  core-imaging-library-part1_jorgensen_2021 (acquisition vs image geometry; centre-of-rotation offset);
  dicom-ps3_nema_2026 (positioner arc, start angle, increment); nxtomo-application-definition_niac_2026 (angles, rotation-axis pixel position only);
  NeXus transformation chains (nexus-base-classes_niac_2026).

### 8. Snowball additions (2026-11-10)
- Geometry conventions: ctsimu-scenario-file-format_bam_2023 (centre + basis vectors, deviations, drifts with "known_to_reconstruction", uncertainties); rtk-3d-circular-geometry_rtk_2026 (9 parameters per projection, IEC 61217 frames, XML with matrices);
  tigre-v3-iterative-toolbox_biguri_2025 (per-projection parameters, CoR shift, detector rotations, curved detector); tomosipo-3d-tomography-python_hendriksen_2021 (simple vs vector geometries, moving volume, composition of transforms);
  cone-beam-autocalibration-vector-geometry_graetz_2021 (matrix ↔ vector conversion and ambiguities); core-imaging-library-part2_papoutsellis_2021 (channel axis in acquisition geometry).
- Data sets as packaging examples: 2detect-ct-dataset-machine-learning_kiss_2023 (TIFF sinograms, motor-derived SOD/SDD, raw vs derived deposits); photon-counting-cone-beam-dataset_zhou_2025 (energy thresholds, per-bin flat fields); tomobank-tomographic-data-repository_decarlo_2018 (original + Data Exchange copy, DOI per data set).
- Containers and headers: zarr-v2-storage-specification_zarr_2016; n5-specification_saalfeld_2026; nifti-2-format_nifti_2011; fits-standard-4-0_iau_2018; imagej-tiff-description-convention_rasband_2026; nxtomo-esrf-tomography-processing_payno_2022 (why NeXus alone did not unify files; conversion to NXtomo with VDS).
- Codecs: zstandard-compression-rfc8878_collet_2021; lz4-frame-format_collet_2020; blosc2-chunk-format_blosc_2026; hdf5-registered-filter-plugins_hdfgroup_2026 (ids, lossy filters, licence variety); DICOM codec list (dicom-ps3_nema_2026 addendum).
- Archival: loc-fits-format-description_loc_2023; loc-netcdf-4-format-description_loc_2012; recommended-formats-statement_loc_2025 (no volumetric category); micro-ct-natural-history-best-practice_keklikoglou_2019 (16-bit TIFF, minimum metadata list, storage tiers).
- Semantics and community: pmd-core-ontology-interoperability_bayerlein_2024 (PROV-aligned process–node–object–value pattern); tomography-users-research-network_gignac_2024 (cross-scanner metadata incompatibility, proprietary rendering formats).

### 9. Language sweep additions (2026-11-11)
- National DICONDE counterparts: gbt-30821-ndt-digital-imaging-communication_sac_2014, gbt-43613-dr-image-processing-communication_sac_2023 (both PW, platform facts); din-ts-25498-diconde-workflow-data-management_din_draft (draft project); cen-cr-13935-generic-nde-data-format_cen_2000 (withdrawn); astm-e3267-diconde-bim-archiving-guide_astm_2021 (designation only, archiving); KS X ISO 12052 noted in iso-12052-dicom_iso_2026.
- DICONDE practice and policy: diconde-file-construction-dcmtk_li_2017 (file anatomy, NDE use of patient-module tags, GB18030 character set); nde-4-0-digital-twin-interfaces_vrana_2020 (OPC UA for orders/results, DICONDE for raw data, HDF5 named as alternative); dicom-to-tiff-archival-nuclear-stockpile_mcguiness_2026 (preservation DICOM + TIFF access copy + TXT metadata; repurposed patient fields; rescaling of grey values).
- Raw data and its preservation: raw-image-data-digital-radiography_sun_2014 (original = first image after offset, gain and bad-pixel correction; keep processing parameters, not processed images); ct-data-storage-algorithmisation_chasovnikov_2018 (experiment metadata DB with head XML file, DCM images, settings and reconstruction algorithm records).
- Codecs and compression: deflate-compressed-data-format_deutsch_1996 (RFC 1951, required entry); lossless-compression-ct-projections-wavelet_sanches_2001 (lossless integer-wavelet coding of 16-bit sinograms vs gzip, as reported).
- Other voxel containers: jis-b-9442-fav-format_jsa_2019 (XML-described voxel format with per-voxel material and attached inspection data).
- Open question added: DICONDE files in practice reuse patient-module tags for component data (Li 2017; McGuiness 2026), and access-copy conversions may rescale stored grey values; neither source discusses effects on quantitative use.

### IP notes for this area
- The TIFF 6.0 specification and two Library of Congress format pages (TIFF 6.0 and HDF5) were excluded as `ip-restricted` (excluded.md).
  Later agents should check any TIFF or HDF5 compression documentation the same way before use.
- Full texts of ASTM standards found on a university server were not opened (`grey:unauthorised copy`).
- Language sweep: RFC 1951 is now included (user decision 2026-11-10); DGZfP Merkblatt ZfP 4.0-01 excluded (copy-protected, notice reserves electronic processing; human-read only); a 2015 DGZfP conference slide deck excluded as vendor material (§ 4.3); JIS B 9442 carries only the generic JIS rights boilerplate (treated as no restriction statement).
- Snowball pass: RFC 1951, a LoC GeoTIFF page and the ITK Software Guide excluded (`ip-restricted`, identifiers only); EMVA 1288 excluded (`use-restriction`, rights/trademark/licence notice); JPEG 2000 family (ITU-T T.800 / ISO/IEC 15444) not opened because its IP front matter could not be checked; GeoTIFF OGC standard not pursued.

### Leads for the next passes (snowball leads above were worked; see log 2026-11-09/10)
- Language sweep (done 2026-11-11). Blocked from it: DGZfP Merkblatt ZfP 4.0-01/01E (human-read or purchase); Sudarev et al. 2025 Kontrol' Diagnostika (host appears compromised); Furukawa 2020 J. Japan Welding Society (J-STAGE PDF, manual download); Chasovnikov companion paper (CORE). Gap-fill leads: DIN/TS 25498 when published; Martins 2002 UFPR thesis; FAV paper doi:10.11370/isj.58.389; ASTM E3463-25 (designation only).
- Blocked, worth a manual download: Biguri et al. 2016 TIGRE (CC-BY, Bath/CERN copies not scriptable); Jacob et al. 2026 DICONDE for dent digital twins (ndt.net, CC-BY); Jacob et al. 2024 DICONDE information model (DLR elib, login); Mancini et al. 2018 compression of micro-CT data (IOP).
- Gap fill: netCDF/CF conventions; NASA ESDS-RFC-022 (netCDF-4/HDF5 endorsement, PD); FITS registry of conventions; openCTJSON (no open specification found); NoCTURN metadata outputs; Processing Neutron Imaging Data – Quo Vadis? (format discussion, other modality); WZL-XCore (Phase 2).
- Phase 2 hand-offs: NXtomomill, tomosipo, TIGRE, RTK, CTSimU toolbox, hdf5plugin, numcodecs, Bio-Formats readers of ImageJ TIFF.
