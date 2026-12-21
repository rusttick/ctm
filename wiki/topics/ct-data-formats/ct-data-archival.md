[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › Archiving CT data

# Archiving CT data

A [first article](../../glossary/f.md#first-article) record may have to be kept for decades, and the CT data behind it may be needed again, so the format must still be readable and the data unchanged long after the scan.
The record holds archival assessments of some of the formats CT data use and several examples of practice, but no source on archiving CT volumes or [projections](../../glossary/p.md#projection) as such.

## In brief

- The research found no source, in any language, on archiving CT volume or projection data, or on error bounds for [lossy compression](../../glossary/l.md#lossy-compression) of archived measurement data.
- The Library of Congress has assessed [BigTIFF](../../glossary/b.md#bigtiff), FITS and netCDF-4, but its recommended-formats list has no category for volumetric or tomographic data.
- FITS has a permanence rule: a valid FITS file stays valid at all future times.
- Repositories and libraries keep the original file and add a normalised or access copy, a [metadata](../../glossary/m.md#metadata) dump and a persistent identifier.
- Practice papers ask that the first corrected image be kept at full depth, with processing recorded as parameters rather than as new images.
- Integrity checks are built into some codecs and containers but not into [DEFLATE](../../glossary/d.md#deflate).

## Archival assessments

- The Library of Congress judges formats by sustainability factors: disclosure, adoption, transparency, self-documentation, external dependencies and technical protection [Library of Congress 2025a](../../sources/f/format-sustainability-factors_loc_2026.md).
- BigTIFF: its description lists those factors and the format's relation to TIFF 6.0 and GeoTIFF [Library of Congress: BigTIFF](../../sources/b/bigtiff-format-description_loc_2024.md).
- FITS: assessed as an archival format for regularly spaced n-dimensional arrays and tables, primarily as a dataset format [Library of Congress: FITS](../../sources/l/loc-fits-format-description_loc_2023.md).
  - It is openly documented, non-proprietary and maintained by an international scientific union; licensing raises no issue; the header is readable ASCII.
  - It carries spatial and photometric calibration and origin metadata.
- netCDF-4: assessed for middle- and final-state archiving, with community conventions layered on top [Library of Congress: netCDF-4](../../sources/l/loc-netcdf-4-format-description_loc_2012.md).
- The Recommended Formats Statement 2025–26 lists preferred and acceptable formats per content type [LoC Recommended Formats Statement 2025–26](../../sources/r/recommended-formats-statement_loc_2025.md):
  - datasets: character-based formats preferred when complete and lossless; acceptable are open formats endorsed by a community or agency, such as HDF;
  - dataset metadata should include the software that produced or compressed the data, checksums, version specifiers, identifiers and a key to each field;
  - still images: highest [resolution](../../glossary/r.md#resolution) and [bit depth](../../glossary/b.md#bit-depth), uncompressed or [lossless](../../glossary/l.md#lossless-compression); TIFF, JPEG 2000 and PNG preferred; metadata embedded or in a [sidecar file](../../glossary/s.md#sidecar-file);
  - no category or format for volumetric or tomographic data appears in this edition.
- The record found no Library of Congress assessment for DICOM, NIfTI, NRRD or Zarr.

## The FITS permanence rule

- The FITS standard states that any valid FITS structure shall remain valid at all future times; deprecation is allowed, invalidation is not [FITS 4.0](../../sources/f/fits-standard-4-0_iau_2018.md).
- It also defines a [checksum](../../glossary/c.md#checksum) convention for the integrity of each header–data unit.
- The Library of Congress records this backwards-compatibility maxim ("once FITS, always FITS") as the governing rule of the working group [Library of Congress: FITS](../../sources/l/loc-fits-format-description_loc_2023.md).

## Practice

- A public tomography repository keeps each data set in its original form and, for equally spaced angular scans, also as one [Data Exchange](../../glossary/d.md#data-exchange) file with raw, dark and flat arrays [De Carlo et al. 2018](../../sources/t/tomobank-tomographic-data-repository_decarlo_2018.md).
  - Each data set gets a DOI ([persistent identifier](../../glossary/p.md#persistent-identifier)) with a permanent landing page; contributors must give authors, title, description, licence and a link to the [raw data](../../glossary/r.md#raw-data).
  - It holds mostly [synchrotron](../../glossary/s.md#synchrotron) data, with a few laboratory cone-beam sets.
- A 2D CT data set put raw and derived data into separate deposits with their own DOIs [Kiss et al. 2023](../../sources/0-9/2detect-ct-dataset-machine-learning_kiss_2023.md).
- A national-laboratory library made about 1,243 DICOM files of industrial radiographs and CT findable in its repository [McGuiness 2026](../../sources/d/dicom-to-tiff-archival-nuclear-stockpile_mcguiness_2026.md):
  - each record keeps the original DICOM as the preservation copy, a TIFF access copy and a plain-text dump of all metadata, nested sequences flattened;
  - the conversion chose 8- or 16-bit TIFF from the bits allocated, and rescaled values to the full 16-bit range after some sources had been saved as 8-bit;
  - experts compared copies visually; some non-standard files defaulted to 8-bit.
- A natural-history CT handbook discusses which products a laboratory keeps (projections only, or reconstructions and derivatives too) [Keklikoglou et al. 2019](../../sources/m/micro-ct-natural-history-best-practice_keklikoglou_2019.md).
  - It covers consistent file naming, storage media from portable disks to tape and cloud, and compression where storage is short.
- A Russian scanner project stores every experiment directory with a head [XML](../../glossary/x.md#xml) file that is checked and loaded into a relational database [Chasovnikov & Popov 2018](../../sources/c/ct-data-storage-algorithmisation_chasovnikov_2018.md).
  - The database hierarchy runs scanner, research, detector, algorithm, data; local and remote stores allow search, copying and selective replication.
  - As reported, a single-attribute search took about 1 s on a 40 GB database (conditions not given).
- A Chinese radiography paper asks that the original image be kept at full resolution and bit depth, with evaluation processing recorded as parameters [Sun 2014](../../sources/r/raw-image-data-digital-radiography_sun_2014.md).
  - It cites retention rules of at least 7 years (JB/T 4730-2005) and the plant lifetime for nuclear in-service inspection.
  - It proposes database management and [DICONDE](../../glossary/d.md#diconde)'s study–series–instance structure for archiving.
- A German NDT committee paper stresses revision-safe storage, retrievability, integrity and data sovereignty for NDT raw data [Vrana & DGZfP Subcommittee Interfaces 2020](../../sources/n/nde-4-0-digital-twin-interfaces_vrana_2020.md).
- One ASTM DICONDE guide names archiving in its title; only its designation, title and edition are recorded [ASTM E3267-21](../../sources/a/astm-e3267-diconde-bim-archiving-guide_astm_2021.md).
- A network of non-clinical CT users reports that files written during 3D rendering are fully or partly proprietary [Gignac et al. 2024](../../sources/t/tomography-users-research-network_gignac_2024.md).
  - Only derived products (meshes, JSON, image stacks) are portable.
  - Its working groups address persistent identifiers for tomography data, repository minimum standards and archiving of data and metadata.

## Integrity inside the formats

- HDF5 checksums all its metadata with Jenkins' lookup3 [HDF5 format specification](../../sources/h/hdf5-file-format-specification-4_hdfgroup_2026.md).
- [Zstandard](../../glossary/z.md#zstandard) and LZ4 frames can carry content checksums [RFC 8878](../../sources/z/zstandard-compression-rfc8878_collet_2021.md) [LZ4 format description](../../sources/l/lz4-frame-format_collet_2020.md).
- DEFLATE has none; its RFC recommends an integrity check in the carrying format [RFC 1951](../../sources/d/deflate-compressed-data-format_deutsch_1996.md).
- Hashes, signatures and [provenance](../../glossary/p.md#provenance) of result records are on [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md).

## Gaps and open questions

- No source on archiving CT volume or projection data, in any language searched.
- No archival assessment of DICOM, NIfTI, NRRD or Zarr, and no volumetric category in the recommended-formats list.
- No guidance on acceptable error bounds for lossy compression of archived measurement data.
- Whether access copies that rescale [grey values](../../glossary/g.md#grey-value) can serve quantitative use is not discussed.

## See also

- [Reproducibility and archival](../reproducibility-and-archival/README.md) — archival concepts, packaging and provenance in general.
- [Compression codecs inside CT formats](compression-codecs.md) — codecs and their open status.
- [Raw data and data levels in CT files](raw-data-and-data-levels.md) — which data levels to keep.
- [First article records and reports](../first-article-inspection/fai-records-and-reports.md) — retention periods of first article records.

## Sources

- [ASTM E3267-21](../../sources/a/astm-e3267-diconde-bim-archiving-guide_astm_2021.md) — ASTM E3267-21 — Standard Guide for Building Information Models and Archiving for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE)
- [Chasovnikov & Popov 2018](../../sources/c/ct-data-storage-algorithmisation_chasovnikov_2018.md) — Алгоритмизация системы хранения данных для компьютерного томографа [Algorithmisation of the data storage system for a computed tomograph]
- [Collet & Kucherawy 2021](../../sources/z/zstandard-compression-rfc8878_collet_2021.md) — Zstandard Compression and the 'application/zstd' Media Type
- [Collet 2013](../../sources/l/lz4-frame-format_collet_2020.md) — LZ4 Frame Format Description (version 1.6.5) and LZ4 Block Format Description (revised 2026-10-26)
- [De Carlo et al. 2018](../../sources/t/tomobank-tomographic-data-repository_decarlo_2018.md) — TomoBank: a tomographic data repository for computational x-ray science
- [Deutsch 1996](../../sources/d/deflate-compressed-data-format_deutsch_1996.md) — DEFLATE Compressed Data Format Specification version 1.3
- [Gignac et al. 2024](../../sources/t/tomography-users-research-network_gignac_2024.md) — The role of networks to overcome large-scale challenges in tomography: The non-clinical tomography users research network
- [IAU FITS Working Group 2016](../../sources/f/fits-standard-4-0_iau_2018.md) — Definition of the Flexible Image Transport System (FITS), The FITS Standard, Version 4.0 (updated 2016-07-22; language-edited 2018-08-13)
- [Keklikoglou et al. 2019](../../sources/m/micro-ct-natural-history-best-practice_keklikoglou_2019.md) — Micro-computed tomography for natural history specimens: a handbook of best practice protocols
- [Kiss et al. 2023](../../sources/0-9/2detect-ct-dataset-machine-learning_kiss_2023.md) — 2DeteCT — A large 2D expandable, trainable, experimental Computed Tomography dataset for machine learning
- [Library of Congress 2012](../../sources/l/loc-netcdf-4-format-description_loc_2012.md) — NetCDF-4 (Network Common Data Form, version 4)
- [Library of Congress 2023b](../../sources/l/loc-fits-format-description_loc_2023.md) — Flexible Image Transport System (FITS), Version 3.0
- [Library of Congress 2024a](../../sources/b/bigtiff-format-description_loc_2024.md) — BigTIFF (format description fdd000328, last significant update 2024-04-15, draft status partial)
- [Library of Congress 2025a](../../sources/f/format-sustainability-factors_loc_2026.md) — Sustainability of Digital Formats: Planning for Library of Congress Collections — Sustainability Factors (web page, last updated 2025-02-14)
- [Library of Congress 2025d](../../sources/r/recommended-formats-statement_loc_2025.md) — Recommended Formats Statement 2025–2026
- [McGuiness 2026](../../sources/d/dicom-to-tiff-archival-nuclear-stockpile_mcguiness_2026.md) — DICOMs, Missiles, and Metadata: The U.S. Nuclear Weapons Program Leverages a Medical Standard
- [Sun 2014](../../sources/r/raw-image-data-digital-radiography_sun_2014.md) — 数字射线成像中原始图像数据的定义与保存 [Definition and preservation of original digital image data in digital radiography]
- [The HDF Group 2026a](../../sources/h/hdf5-file-format-specification-4_hdfgroup_2026.md) — HDF5 File Format Specification Version 4.0 (for HDF5 library 2.0; earlier versions 1.0–3.0 cover library 1.x)
- [Vrana & DGZfP Subcommittee Interfaces 2020](../../sources/n/nde-4-0-digital-twin-interfaces_vrana_2020.md) — NDE 4.0: The Fourth Revolution in Non-Destructive Evaluation: Digital Twin, Semantics, Interfaces, Networking, Feedback, New Markets and Integration into the Industrial …

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 topic 9 (archival suitability), coverage; L2 topics 8 and 9 (archival, raw data and its preservation)
- [overviews/P0.md](../../../overviews/P0.md) — § 3.4 (archival side); § 5.1 track T09 items; § 5.2
- [AREAS.md](../../../AREAS.md) — scope additions from B4 (archival of CT data) and the gap list for P0-04 / P0-11

<!-- referenced-by:start -->
## Referenced by

- [Assessing file formats for archiving](../reproducibility-and-archival/archival-format-assessment.md)
- [Compression codecs inside CT formats](compression-codecs.md)
- [CT data formats and metadata](README.md)
- [DICONDE and DICOM](diconde-and-dicom.md)
- [Electronic records, signatures and data integrity](../report-formats/electronic-records-and-data-integrity.md)
- [FAIR principles for data, software and measurements](../reproducibility-and-archival/fair-for-data-and-software.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: C](../../glossary/c.md)
- [HDF5, NeXus and Data Exchange](hdf5-nexus-and-data-exchange.md)
- [National standards for NDT image data](national-nde-data-standards.md)
- [Preservation metadata, packaging and fixity](../reproducibility-and-archival/preservation-metadata-packaging-and-fixity.md)
- [Raw data and data levels in CT files](raw-data-and-data-levels.md)
- [RAW volumes and volume headers](raw-and-volume-headers.md)
- [Reproducibility and archival](../reproducibility-and-archival/README.md)
- [Results data model and records](../../threads/results-and-records.md)
- [The OAIS reference model](../reproducibility-and-archival/oais-reference-model.md)
- [TIFF stacks, BigTIFF and OME-TIFF](tiff-stacks.md)
<!-- referenced-by:end -->
