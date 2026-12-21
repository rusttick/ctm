[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › DICONDE and DICOM

# DICONDE and DICOM

[DICONDE](../../glossary/d.md#diconde) is the [non-destructive testing](../../glossary/n.md#non-destructive-testing) version of [DICOM](../../glossary/d.md#dicom), the medical imaging standard: the same tagged file structure, with the patient replaced by the inspected component.
It is the data standard the NDT community built for radiographs and CT, and the DICOM acquisition fields show what a mature format writes down about a scan.

## In brief

- DICONDE is a family of ASTM practices built on DICOM. The record holds their designations, titles and editions only; the texts were not read.
- DICOM itself is free to read. Its CT and X-ray modules carry tube settings, filters, distances, pixel spacings and a link from a volume to its [projections](../../glossary/p.md#projection).
- A file is a header of tagged attributes followed by pixel data; each attribute has a tag, a [value representation](../../glossary/v.md#value-representation) and a requiredness type.
- Projection objects hold single radiographs ([D0 (raw projections)](../../data-levels/D0-raw-projections.md) or [D1 (corrected projections)](../../data-levels/D1-corrected-projections.md)); CT and X-ray 3D objects hold volumes ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../../data-levels/D3-post-processed-volume.md)); a [DICOM structured report](../../glossary/d.md#dicom-structured-report) holds results.
- In practice, DICONDE files reuse patient fields for the component, and few open tools read the NDT-specific attributes.
- DICONDE exists only as PDF tables; one group transcribed them into [asset administration shell](../../glossary/a.md#asset-administration-shell) [submodels](../../glossary/s.md#submodel).

## The DICONDE family

The publisher prohibits the use of AI on ASTM standards, so the record lists these documents by designation, title and edition only:

- [ASTM E2339-21](../../sources/a/astm-e2339-diconde_astm_2021.md): Standard Practice for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE); the base practice.
- [ASTM E2767-24e1](../../sources/a/astm-e2767-diconde-ct_astm_2024.md): DICONDE for X-ray [Computed Tomography](../../glossary/c.md#computed-tomography) (CT) Test Methods.
- [ASTM E2699-23](../../sources/a/astm-e2699-diconde-dr_astm_2023.md): DICONDE for Digital Radiographic (DR) Test Methods.
- [ASTM E2738](../../sources/a/astm-e2738-diconde-cr_astm.md): DICONDE for [Computed Radiography](../../glossary/c.md#computed-radiography) (CR) Test Methods (current edition year not confirmed).
- [ASTM E3147-25](../../sources/a/astm-e3147-diconde-interoperability_astm_2025.md): Standard Practice for Evaluating DICONDE Interoperability of Nondestructive Testing and Inspection Systems.
- [ASTM E3169](../../sources/a/astm-e3169-diconde-guide_astm.md): Standard Guide for DICONDE (E3169-18; a 2026 edition is listed).
- [ASTM E3267-21](../../sources/a/astm-e3267-diconde-bim-archiving-guide_astm_2021.md): Standard Guide for Building Information Models and Archiving for DICONDE.
- [ASTM E1475-13(2023)](../../sources/a/astm-e1475-radiological-data-fields_astm_2023.md): Standard Guide for Data Fields for Computerized Transfer of Digital Radiological Examination Data.
- Other members are named in the sources: E2663 (ultrasonic), E2934 (eddy current), E3440 (thermography) and E3463-25 (interoperability for image and presentation-state display)
  [Leinenbach et al. 2026](../../sources/d/diconde-asset-administration-shell_leinenbach_2026.md) [ASTM E3267-21](../../sources/a/astm-e3267-diconde-bim-archiving-guide_astm_2021.md).
- A handbook chapter on DICONDE and [FAIR data](../../glossary/f.md#fair-data-principles) was recorded from its title only (paywalled) [Casperson et al. 2025](../../sources/d/diconde-fair-data-nde40_casperson_2025.md).

DICOM has a formal international status: [ISO 12052:2026](../../sources/i/iso-12052-dicom_iso_2026.md) is the ISO adoption, recorded from catalogue titles.
It refers to the NEMA standard, which is free to read, so the technical content is available without purchase.
National adoptions and counterparts are on [National standards for NDT image data](national-nde-data-standards.md).

## How a file is built

- DICOM describes each kind of object by an [information object definition](../../glossary/i.md#information-object-definition) (IOD), made of modules and macros of attributes [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).
- Each attribute has a 32-bit tag (group, element), a value representation, a value multiplicity and a type: 1, 1C, 2, 2C or 3, from always required to optional [Leinenbach et al. 2026](../../sources/d/diconde-asset-administration-shell_leinenbach_2026.md).
- The file layout of PS3.10 [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md):
  - a 128-byte preamble (zeros if unused), the four bytes "DICM", then group 0002, the file meta information;
  - the meta group names the object's class and instance [UIDs](../../glossary/u.md#unique-identifier) and the [transfer syntax](../../glossary/t.md#transfer-syntax), which sets byte order and compression of what follows.
- A Chinese paper walks through the same layout and the data element: tag, VR (left out in implicit-VR syntaxes), an even length, and the value [Li et al. 2017](../../sources/d/diconde-file-construction-dcmtk_li_2017.md).
  - The meta group is always written in explicit-VR little-endian; the pixel data follow as one element of the data set.
- DICONDE keeps DICOM's hierarchy but renames the patient level: component, study (one per NDT method), series (one scan), instance [Jacob et al. 2023](../../sources/d/diconde-ndt-data-exchange_jacob_2023.md).
  - Unique identifiers make each inspection traceable.
- Uncompressed pixel data are limited by a 32-bit length field; float and double-float pixel data elements exist [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).
  The compressed transfer syntaxes are listed on [Compression codecs inside CT formats](compression-codecs.md).

## What the DICOM modules record about a scan

DICOM's modules are medical, but DICONDE reuses them, and they show which acquisition facts a mature format carries [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).

- CT Image module: [tube voltage](../../glossary/t.md#tube-voltage), [tube current](../../glossary/t.md#tube-current), [exposure time](../../glossary/e.md#exposure-time), generator power, [focal spots](../../glossary/f.md#focal-spot), filter type, [source-to-detector](../../glossary/s.md#source-to-detector-distance) and source-to-isocentre distances, rotation direction, reconstruction kernel, and [rescale slope and intercept](../../glossary/r.md#rescale-slope-and-intercept).
- Enhanced CT puts these values into functional groups that are either shared or per frame, so each frame of one multi-frame object can carry its own acquisition, geometry, reconstruction, exposure and scaling values.
- X-ray filtration macro: filter material as a coded term, minimum and maximum filter thickness in mm, and beam path length in the filter.
  - The coded list holds molybdenum, aluminium, copper, rhodium, niobium, europium, lead, tantalum, silver and tin; industrial filters such as brass or stainless steel are not in it.
- DX detector module: detector type, [binning](../../glossary/b.md#binning), temperature, active area, and date of last calibration.
  It separates three spacings, compared on [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md); it states that tiled multi-panel detectors cannot be described accurately.
- Image plane module: pixel spacing, image position and [image orientation](../../glossary/i.md#image-orientation) as direction cosines, in a patient-based frame that replaced an earlier, ambiguous equipment-based one.
  The standard leaves industrial adaptation of this patient-based model to DICONDE.
- X-ray 3D acquisition module: links a cone-beam reconstruction to the projection series that produced it, with scan arc, start angle, angle increment and the detector field-of-view offset.
- Multi-energy CT has its own acquisition sequence and detector macros (energy windows, monoenergetic equivalents).

## DICONDE in practice

- A German Aerospace Center (DLR) group converted ultrasonic and thermography data from mixed proprietary sources into DICONDE files; CT is named as a modality but was not converted [Jacob et al. 2023](../../sources/d/diconde-ndt-data-exchange_jacob_2023.md).
  - It used the open DCMTK and pydicom toolkits, with pydicom's dictionary extended for DICONDE tags.
  - Generic DICOM viewers display the files but label the component "patient".
  - Inspections are aligned through the NDE geometry module and a coordinate-system transform sequence.
  - [Private tags](../../glossary/p.md#private-tag) can extend the content, but heavy use defeats a common structure; the authors prefer extending the standard.
  - Stated limits: few open tools read DICONDE-specific attributes, and public example data are scarce.
- The Chinese paper built a DICONDE digital radiograph with DCMTK; two viewers recognised and read it [Li et al. 2017](../../sources/d/diconde-file-construction-dcmtk_li_2017.md).
  - The Patient Name attribute becomes Component Name, and another patient-module attribute holds the material name.
  - The DICONDE version is the first value of Software Versions (0018,1020), which tells DICONDE files from DICOM files; Chinese text uses the GB18030 character set.
  - It covers DX storage only: no CT object, geometry or acquisition fields.
- A heritage-science pipeline stored non-medical CT slices as standard DICOM CT objects [Song 2026](../../sources/h/heritage-ct-dicom-pipeline_song_2026.md).
  - Context it could not place in DICOM or DICONDE fields went into a private group with a published dictionary.
  - Files had to pass the dciodvfy validator with zero errors; its treatment of [grey values](../../glossary/g.md#grey-value) is on [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md).
- A national-laboratory library found that radiographers had repurposed medical fields in a DICONDE-like way: weapon system in Patient ID, part serial number in Patient Name [McGuiness 2026](../../sources/d/dicom-to-tiff-archival-nuclear-stockpile_mcguiness_2026.md).
- A German NDT committee paper proposes [OPC UA](../../glossary/o.md#opc-ua) for orders, status and results, and DICONDE for large [raw data](../../glossary/r.md#raw-data), with a translator between them [Vrana & DGZfP Subcommittee Interfaces 2020](../../sources/n/nde-4-0-digital-twin-interfaces_vrana_2020.md).
  - It states that DICONDE fits radiography well and is established in CT, while device makers did not then support its ultrasonic and eddy-current parts.
  - It names [HDF5](../../glossary/h.md#hdf5) as an open alternative with less standardised information models.
- A 2026 paper states that DICONDE exists only as static PDF documents, with no official XML [schema](../../glossary/s.md#schema), JSON model or [ontology](../../glossary/o.md#ontology) [Leinenbach et al. 2026](../../sources/d/diconde-asset-administration-shell_leinenbach_2026.md).
  - Its authors extracted the tag tables from the PDFs into asset administration shell submodels, one per method document.
  - It notes that ISO and EN NDT standards demand digital documentation and [traceability](../../glossary/t.md#traceability) but define no modality-independent exchange format.

## Open-source tools

- [highdicom](../../software/highdicom.md) (MIT) writes DICOM images, [segmentations](../../glossary/s.md#segmentation) and structured reports.
- DCMTK and pydicom are named as the open toolkits used in the practice papers; the dciodvfy validator is named in one.

## Gaps and open questions

- The ASTM texts were not read, so whether the CT practice carries scan geometry, reconstruction parameters, spectrum and filtration is not known.
- Two further DICONDE practice papers could not be fetched; the literature is limited by access, not exhausted.
- DICONDE files reuse patient-module tags for component data; no source discusses what this means for quantitative use.
- The DICOM filter-material codes lack typical industrial filter alloys.
- No profile of DICOM for industrial CT measurement results was found; see [Formats for result records](../../stages/result-record-formats.md).

## See also

- [National standards for NDT image data](national-nde-data-standards.md) — Chinese, German, European, Japanese and Korean counterparts.
- [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md) — DICOM spacings, rescaling and Hounsfield units.
- [Compression codecs inside CT formats](compression-codecs.md) — the compressed transfer syntaxes.
- [Formats for result records](../../stages/result-record-formats.md) — DICOM structured reports for results.
- [Archiving CT data](ct-data-archival.md) — DICOM preservation copies with TIFF access copies.

## Sources

- [ASTM E1475-13(2023)](../../sources/a/astm-e1475-radiological-data-fields_astm_2023.md) — ASTM E1475-13(2023) — Standard Guide for Data Fields for Computerized Transfer of Digital Radiological Examination Data
- [ASTM E2339-21](../../sources/a/astm-e2339-diconde_astm_2021.md) — ASTM E2339-21 — Standard Practice for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE)
- [ASTM E2699-23](../../sources/a/astm-e2699-diconde-dr_astm_2023.md) — ASTM E2699-23 — Standard Practice for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE) for Digital Radiographic (DR) Test Methods
- [ASTM E2738](../../sources/a/astm-e2738-diconde-cr_astm.md) — ASTM E2738 — Standard Practice for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE) for Computed Radiography (CR) Test Methods
- [ASTM E2767-24e1](../../sources/a/astm-e2767-diconde-ct_astm_2024.md) — ASTM E2767-24e1 — Standard Practice for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE) for X-ray Computed Tomography (CT) Test Methods
- [ASTM E3147-25](../../sources/a/astm-e3147-diconde-interoperability_astm_2025.md) — ASTM E3147-25 — Standard Practice for Evaluating DICONDE Interoperability of Nondestructive Testing and Inspection Systems
- [ASTM E3169](../../sources/a/astm-e3169-diconde-guide_astm.md) — ASTM E3169 — Standard Guide for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE)
- [ASTM E3267-21](../../sources/a/astm-e3267-diconde-bim-archiving-guide_astm_2021.md) — ASTM E3267-21 — Standard Guide for Building Information Models and Archiving for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE)
- [Casperson et al. 2025](../../sources/d/diconde-fair-data-nde40_casperson_2025.md) — DICONDE: Enabling FAIR Data and Communication in NDE 4.0
- [highdicom](../../software/highdicom.md)
- [ISO 12052:2026](../../sources/i/iso-12052-dicom_iso_2026.md) — ISO 12052:2026 — Health informatics — Digital imaging and communication in medicine (DICOM) including workflow and data management
- [Jacob et al. 2023](../../sources/d/diconde-ndt-data-exchange_jacob_2023.md) — Using DICONDE for NDT Data Exchange
- [Leinenbach et al. 2026](../../sources/d/diconde-asset-administration-shell_leinenbach_2026.md) — DICONDE in the Asset Administration Shell: Concepts and Data Workflows for Semantic Interoperability in NDE. Research and Review Journal of Nondestructive Testing …
- [Li et al. 2017](../../sources/d/diconde-file-construction-dcmtk_li_2017.md) — 基于DCMTK的DICONDE文件构造生成 [Construction and generation of DICONDE files based on DCMTK]
- [McGuiness 2026](../../sources/d/dicom-to-tiff-archival-nuclear-stockpile_mcguiness_2026.md) — DICOMs, Missiles, and Metadata: The U.S. Nuclear Weapons Program Leverages a Medical Standard
- [NEMA 2026](../../sources/d/dicom-ps3_nema_2026.md) — DICOM PS3 2026d — Digital Imaging and Communications in Medicine, Parts 1–22 (notably PS3.3 Information Object Definitions, PS3.5 Data Structures and Encoding, PS3.6 …
- [Song 2026](../../sources/h/heritage-ct-dicom-pipeline_song_2026.md) — Pipeline integrating cultural heritage X-ray computed radiography and computed tomography data using DICOM. npj Heritage Science
- [Vrana & DGZfP Subcommittee Interfaces 2020](../../sources/n/nde-4-0-digital-twin-interfaces_vrana_2020.md) — NDE 4.0: The Fourth Revolution in Non-Destructive Evaluation: Digital Twin, Semantics, Interfaces, Networking, Feedback, New Markets and Integration into the Industrial …

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 topic 1 and 10, open questions; L2 topics 1 and 9 (DICONDE practice), IP notes
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-04; § 3.4; § 5.1 track T08 and T09 items; § 5.2

<!-- referenced-by:start -->
## Referenced by

- [Acquisition metadata for CT metrology](ct-acquisition-metadata.md)
- [Asset administration shell and digital product passports](../digital-quality-infrastructure/asset-administration-shell-and-product-passports.md)
- [Compression codecs inside CT formats](compression-codecs.md)
- [Corrected projections (data level D1)](../../data-levels/D1-corrected-projections.md)
- [CT and NDT report clauses](../report-formats/ct-and-ndt-report-clauses.md)
- [CT data formats and metadata](README.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: O](../../glossary/o.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: T](../../glossary/t.md)
- [Glossary: U](../../glossary/u.md)
- [Glossary: V](../../glossary/v.md)
- [National standards for NDT image data](national-nde-data-standards.md)
- [Post-processed volume (data level D3)](../../data-levels/D3-post-processed-volume.md)
- [Raw projections (data level D0)](../../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../../data-levels/D2-reconstructed-volume.md)
<!-- referenced-by:end -->
