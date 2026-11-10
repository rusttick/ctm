pass-state: snowball in-progress since 2026-11-09 (P0-04-snowball)
progress: snowball — 23 included (adds ESRF NXtomo, ImageJ TIFF convention, LoC FITS/NetCDF-4, LoC RFS); 2 excluded (RFC 1951, LoC GeoTIFF page); blocked: TIGRE 2016 (BW), DICONDE dent paper (BW), DLR DICONDE information model (RW). Remaining: dxfile reference, ITK orientation, EMVA 1288 check, saturation queries.

# P0-04 digest — CT volume and projection data formats and metadata

## L3 overview

Scope: containers and headers for reconstructed CT volumes and for projection (radiograph) stacks —
DICOM/DICONDE, HDF5 with NeXus or Data Exchange, Zarr and OME-Zarr, TIFF/BigTIFF/OME-TIFF stacks, RAW plus text header
(NRRD, MetaImage, ImageJ raw import), VTK, NIfTI, MRC — and the metadata a metrology pipeline needs:
voxel size and its definition, origin and orientation, sample-position convention, value scaling,
scan geometry, source settings and spectrum, filtration, detector properties, corrections applied, provenance.

Topics covered in the seed pass (details in L2 below):
- NDT imaging data standard: the ASTM DICONDE family (base practice, CT, DR, CR, interoperability, guide) and the older E1475 data-field guide; papers on using DICONDE and on making it machine-readable.
- DICOM itself (free NEMA text) as the base of DICONDE: CT, X-ray filtration, image-plane and X-ray 3D acquisition modules; ISO 12052 adoption.
- HDF5-based scientific formats: HDF5 file format specification; NeXus (paper, NXtomo/NXtomoproc, base classes); Data Exchange.
- Chunked cloud-native arrays: Zarr v3 core spec; OME-NGFF specification 0.5 and two community papers.
- TIFF family: BigTIFF (Library of Congress description); OME-TIFF; ImageJ conventions. The TIFF 6.0 base specification itself is excluded (see "IP notes").
- RAW plus header and other volume headers: NRRD, MetaImage, VTK (legacy, XML, VTKHDF), NIfTI-1, MRC2014.
- Metadata content for lab CT: a CC0 JSON Schema for laboratory CT measurements (lab_CT); an ontology/SHACL approach to CT metadata in an ELN; a public lab cone-beam data set with per-projection geometry; a non-medical CT-in-DICOM pipeline.
- Projection geometry description: per-projection 12-number vector geometry (ASTRA paper, walnut data set) vs circular-parameter geometry; acquisition vs image geometry objects (CIL paper).

Coverage:
- Good: open specifications that are free to read (DICOM, NeXus, HDF5, Zarr, OME-NGFF, OME-TIFF, NRRD, MetaImage, VTK, MRC2014, NIfTI-1).
- Partial: DICONDE (all ASTM texts paywalled and carrying an AI-use prohibition; only catalogue facts and two open papers read);
  lab-CT metadata lists (one schema, one ontology paper, one data descriptor).
- Not yet covered: DICOM Enhanced CT and DX detector modules in detail; DICOM PS3.10 file meta information; N5 specification; Zarr v2;
  NIfTI-2; FITS and netCDF/CF (generic scientific formats); GeoTIFF; JPEG 2000 / JP3D and other codecs used inside containers;
  ImageJ TIFF ImageDescription conventions; EMVA 1288 detector characterisation data (overlap P0-08);
  how CT standards (ISO 15708, EN 16016, VDI/VDE 2630, ASTM E1441/E1570) prescribe reporting of scan parameters (held by P0-07);
  non-English sources (Chinese GB/T or Japanese JIS counterparts of DICONDE not searched);
  vendor formats are out of reach by rule (§ 4.3) and are documented only as named facts in open papers.

Cross-area holdings (not duplicated here):
- P0-07: ISO 15708 series, ASTM E1441/E1570, VDI/VDE 2630 (scan parameter reporting in CT standards).
- P0-05: iso-15708-3_iso_2025 (CT operation and interpretation, report content).
- P0-11: reproducibility and archival concepts; several entries here are tagged P0-11 because they address long-term readability and provenance.
- P0-12: machine-readable certificates and AAS; diconde-asset-administration-shell_leinenbach_2026 and lab-ct-metadata-schema_kit_2024 are tagged P0-12.

Open questions raised by the sources (recorded, not answered):
- Where does a voxel coordinate refer to — sample centre or cell corner?
  NRRD makes it explicit per axis (cell vs node centring; space origin = centre of first sample); MRC2014 recommends origin = outer corner of first pixel;
  MetaImage separates ElementSpacing (centre-to-centre) from ElementSize (extent); VTK distinguishes point data from cell data;
  OME-NGFF 0.5 states scale and translation but no centring convention was found.
- Which spacing/scale quantity is "the calibrated voxel size" of a vendor volume, and is a scaling correction (lab_CT "systemScaling", "measuredScalingFactor") already applied?
- How are grey values scaled? DICOM Rescale Slope/Intercept with Rescale Type (HU by default for CT); NIfTI scl_slope/scl_inter; heritage-ct-dicom-pipeline_song_2026 states industrial CT is not on the water/air HU scale and keeps raw stored values separate from "nominal HU".
- Which geometry description must accompany projections: five circular parameters, or per-projection vectors that carry tilt and shift (astra-toolbox-fast-flexible_vanaarle_2016, cone-beam-ct-walnut-data-collection_dersarkissian_2019)? NXtomo carries neither cone-beam distances nor vectors as required fields.
- No machine-readable form of the DICONDE data dictionary is published (diconde-asset-administration-shell_leinenbach_2026); how complete is E2767 for lab cone-beam CT metrology metadata? Unknown without the text.
- Spectrum: only lab_CT has an explicit energy-spectrum field; DICOM and NeXus carry tube voltage, current, target and filter fields from which a spectrum must be modelled (P0-08).

Saturation: not saturated (seed pass; almost every query returned new relevant items).

Terminology (with original-language terms where met):
- DICONDE (Digital Imaging and Communication in Nondestructive Evaluation); IOD (information object definition); module; macro; tag (group, element); VR (value representation); VM (value multiplicity); attribute type 1/1C/2/2C/3; UID; private group/private dictionary; component (DICONDE) vs patient (DICOM).
- NeXus: NXentry, NXinstrument, NXdetector, NXsource, NXsample, NXdata, NXprocess, NXtransformations, base class, application definition, NXDL, image_key (0 projection, 1 flat, 2 dark, 3 invalid).
- Data Exchange: exchange group, data/data_white/data_dark/theta, provenance process table.
- Zarr/OME-Zarr: group, array, chunk, shard, codec, store, multiscales, axes, coordinateTransformations (scale, translation).
- Header formats: detached header (.nhdr, .mhd), space directions, space origin, centers (cell/node), ElementSpacing vs ElementSize, qform/sform, pixdim, CELLA/MX, ORIGIN.
- Geometry: SOD (source–object distance), ODD (object–detector distance), SDD (source–detector distance), magnification, centre of rotation (CoR) offset, detector tilt/shift, vector geometry (S, D, U, V), laminography.
- German terms met in sources: Zerstörungsfreie Prüfung (ZfP, NDT); DGZfP.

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

### IP notes for this area
- The TIFF 6.0 specification and two Library of Congress format pages (TIFF 6.0 and HDF5) were excluded as `ip-restricted` (excluded.md).
  Later agents should check any TIFF or HDF5 compression documentation the same way before use.
- Full texts of ASTM standards found on a university server were not opened (`grey:unauthorised copy`).

### Leads for the snowball pass
- DICOM PS3.3 C.8.15 (Enhanced CT), C.8.11 (DX detector), PS3.10, PS3.16 Annex P; DCMTK and pydicom DICONDE dictionaries (Phase 2).
- NeXus contributed definitions for laboratory cone-beam CT, if any; NXxbase; NXtransformations examples.
- Sibling schemas in the KIT Metadata-Schemas-for-Materials-Science repository; Joseph et al. 2021 SEM metadata schema (doi:10.5445/IR/1000141604); PMDco.
- Forward citations of nexus-data-format_koennecke_2015, scientific-data-exchange-hdf5_decarlo_2014 and ome-zarr-cloud-optimized_moore_2023 for tomography-specific use.
- N5 specification; Zarr v2; NIfTI-2; FITS standard 4.0 (NASA); netCDF/CF conventions; GeoTIFF (OGC) — each checked for restriction statements first.
- DICONDE papers on ndt.net (BW): "DICONDE for dent digital twins" (doi:10.58286/33237), "Implementation of DICONDE for the storage of ultrasonic waveform data" (doi:10.58286/33306) — author copies to be sought.
- 2DeteCT data descriptor (doi:10.1038/s41597-023-02484-6) and other open lab-CT data sets with geometry files; CIL Part II.
- Language sweep: Chinese and Japanese NDT data-format standards (GB/T, JIS) corresponding to DICONDE; German DGZfP guidance on CT data exchange.
