[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › National standards for NDT image data

# National standards for NDT image data

Besides the ASTM [DICONDE](../../glossary/d.md#diconde) family, China, Germany, Europe, Japan and Korea have, or plan, their own standards for storing and exchanging [non-destructive testing](../../glossary/n.md#non-destructive-testing) image data.
Most were recorded from catalogue data, so the record knows their titles and dates better than their content.

## In brief

- China has a base standard modelled on the DICONDE base practice and a digital-radiography part; no CT-specific part was found.
- Germany has a draft technical specification for NDT data formats, worded like the ISO adoption of [DICOM](../../glossary/d.md#dicom) and planned as a European standard.
- An older European report proposed a generic NDT data format model; it is withdrawn.
- Japan has a national standard for a voxel format that carries material per voxel and attached inspection results.
- Korea lists the ASTM DICONDE documents and has adopted DICOM; no Japanese, Korean, Russian or French counterpart of DICONDE was found.

## China

- [GB/T 30821-2014](../../sources/g/gbt-30821-ndt-digital-imaging-communication_sac_2014.md) is titled "Non-destructive testing — Practice for digital imaging and communication".
  - Issued 2014-05-06, in force 2014-12-31; a review on 2022-01-14 concluded that it should be revised.
  - Its English title matches the DICONDE base practice; the degree of adoption is not shown.
  - Per a 2017 paper and search summaries, it defines a DICOM-aligned file format with a component–study–series–instance hierarchy and a modality code per file.
  - Images from CT, [computed radiography](../../glossary/c.md#computed-radiography), ultrasonic, infrared and eddy-current testing can then be shown on one workstation. The text was not read.
- [GB/T 43613-2023](../../sources/g/gbt-43613-dr-image-processing-communication_sac_2023.md) covers image processing and communication for digital radiographic testing (in force 2023-12-28).
  - It follows the base standard as the ASTM digital-radiography practice follows the ASTM base practice; this correspondence is inferred from titles.
  - Single radiographs, and so CT [projections](../../glossary/p.md#projection) stored as radiographs, fall under it. Its content was not visible.
- Eddy-current and ultrasonic counterparts exist; no CT-specific national standard of this kind was found [GB/T 30821-2014](../../sources/g/gbt-30821-ndt-digital-imaging-communication_sac_2014.md).
- Two practice papers in a Chinese NDT journal belong here:
  - one builds a DICONDE file with an open toolkit and uses the GB18030 character set for Chinese text [Li et al. 2017](../../sources/d/diconde-file-construction-dcmtk_li_2017.md) (details on [DICONDE and DICOM](diconde-and-dicom.md));
  - one comes from a debate, while the digital-radiography standards were drafted, on what "original image data" means [Sun 2014](../../sources/r/raw-image-data-digital-radiography_sun_2014.md) (see [Raw data and data levels in CT files](raw-data-and-data-levels.md)).

## Germany and Europe

- [DIN/TS 25498](../../sources/d/din-ts-25498-diconde-workflow-data-management_din_draft.md) is a draft DIN technical specification titled "Digital Imaging and Communication in non destructive testing (DICONDE) including workflow and data management".
  - The project started on 2025-07-01 and was not published when recorded.
  - Per its abstract, it applies to every NDT procedure that produces digital test data.
  - It would specify network protocols between conforming devices, the syntax and meaning of commands, a file format and directory structure for exchange media, and what a [conformity](../../glossary/c.md#conformity) claim must state.
  - Testing in which indications are judged by eye or by a threshold, without recording digital data, is excluded.
  - A 2026 poster states that it is meant to become a harmonised European standard.
  - Its title and the structure of its abstract follow [ISO 12052:2026](../../sources/i/iso-12052-dicom_iso_2026.md) almost word for word; whether it takes over the ASTM base practice is not stated.
- [CEN CR 13935:2000](../../sources/c/cen-cr-13935-generic-nde-data-format_cen_2000.md) is a European report, "Generic NDE data format model", published in German as DIN-Fachbericht 89.
  - It predates the first DICONDE base practice (2004) and is withdrawn. Only the catalogue entry was read (80 pages, English text).

## Japan

- [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md) specifies the FAV ("fabricatable voxel") format for 3D models; only its five-page free preview was read.
  - A [voxel](../../glossary/v.md#voxel) is the smallest element to which shape, material, colour and bonding strength can be assigned; voxel shapes are not limited to cubes.
  - Analysis results and inspection result data can be attached to the design model, so design, analysis and inspection can exchange one model.
  - The format is described in [XML](../../glossary/x.md#xml): [metadata](../../glossary/m.md#metadata) (id, title, author, licence), a palette of geometries and materials, voxel definitions, and objects with a grid and a structure.
  - A university press release states that the 2019 version extends the format to structural-analysis results and 3D measurement data for checking dimensions and shape.
  - The record calls it one of the few national standards for a voxel data container. No ISO counterpart is named in the preview.

## Korea and others

- Korea has adopted DICOM as KS X ISO 12052; its catalogue lists the ASTM DICONDE documents [ISO 12052:2026](../../sources/i/iso-12052-dicom_iso_2026.md) [ASTM E3267-21](../../sources/a/astm-e3267-diconde-bim-archiving-guide_astm_2021.md).
- Slovakia publishes the ISO adoption as STN EN ISO 12052:2026-06 [ISO 12052:2026](../../sources/i/iso-12052-dicom_iso_2026.md).
- A Russian conference paper describes a data-storage system built into a laboratory CT scanner; it is on [Archiving CT data](ct-data-archival.md) [Chasovnikov & Popov 2018](../../sources/c/ct-data-storage-algorithmisation_chasovnikov_2018.md).
- The research found no Japanese, Korean, Russian (GOST) or French counterpart of DICONDE.

## Gaps and open questions

- None of the national texts was read in full; the Chinese standards and the European report are paywalled, and the German specification is unpublished.
- Whether the Chinese and German documents adopt the ASTM content, and which edition, is not stated.
- No national standard specific to CT data was found.

## See also

- [DICONDE and DICOM](diconde-and-dicom.md) — the ASTM family and the DICOM structure these documents follow.
- [Raw data and data levels in CT files](raw-data-and-data-levels.md) — the Chinese debate on what "original image data" means.
- [Archiving CT data](ct-data-archival.md) — storage and retention practice.
- [Segmentation (stage J)](../../stages/J-segmentation.md) — the FAV format as one way to store material labels per voxel.

## Sources

- [ASTM E3267-21](../../sources/a/astm-e3267-diconde-bim-archiving-guide_astm_2021.md) — ASTM E3267-21 — Standard Guide for Building Information Models and Archiving for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE)
- [CEN CR 13935:2000](../../sources/c/cen-cr-13935-generic-nde-data-format_cen_2000.md) — CEN Report CR 13935:2000 Non-destructive testing — Generic NDE data format model; German edition DIN-Fachbericht 89:2000 Zerstörungsfreie Prüfung — Modell für e
- [Chasovnikov & Popov 2018](../../sources/c/ct-data-storage-algorithmisation_chasovnikov_2018.md) — Алгоритмизация системы хранения данных для компьютерного томографа [Algorithmisation of the data storage system for a computed tomograph]
- [DIN/TS 25498](../../sources/d/din-ts-25498-diconde-workflow-data-management_din_draft.md) — DIN/TS 25498 — Non destructive testing — Digital Imaging and Communication in non destructive testing (DICONDE) including workflow and data management (German project …
- [GB/T 30821-2014](../../sources/g/gbt-30821-ndt-digital-imaging-communication_sac_2014.md) — GB/T 30821-2014 — 无损检测 数字图像处理与通信 (Non-destructive testing — Practice for digital imaging and communication)
- [GB/T 43613-2023](../../sources/g/gbt-43613-dr-image-processing-communication_sac_2023.md) — GB/T 43613-2023 — 无损检测 数字射线检测图像处理与通信 (Non-destructive testing — Image processing and communication of digital radiographic testing)
- [ISO 12052:2026](../../sources/i/iso-12052-dicom_iso_2026.md) — ISO 12052:2026 — Health informatics — Digital imaging and communication in medicine (DICOM) including workflow and data management
- [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md) — JIS B 9442:2019 — 3Dモデル用FAVフォーマットの仕様 (Specification of FAV format for 3D models)
- [Li et al. 2017](../../sources/d/diconde-file-construction-dcmtk_li_2017.md) — 基于DCMTK的DICONDE文件构造生成 [Construction and generation of DICONDE files based on DCMTK]
- [Sun 2014](../../sources/r/raw-image-data-digital-radiography_sun_2014.md) — 数字射线成像中原始图像数据的定义与保存 [Definition and preservation of original digital image data in digital radiography]

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 topic 10 and terminology; L2 topic 9 (national DICONDE counterparts)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-04 (national counterparts); § 3.10

<!-- referenced-by:start -->
## Referenced by

- [CT data formats and metadata](README.md)
- [DICONDE and DICOM](diconde-and-dicom.md)
- [National CT standards and practice](../ct-standards-and-verification/national-ct-standards.md)
- [National report conventions](../report-formats/national-report-conventions.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
- [NDT standards for CT systems](../ct-standards-and-verification/ndt-ct-standards.md)
- [RAW volumes and volume headers](raw-and-volume-headers.md)
- [Segmentation (stage J)](../../stages/J-segmentation.md)
<!-- referenced-by:end -->
