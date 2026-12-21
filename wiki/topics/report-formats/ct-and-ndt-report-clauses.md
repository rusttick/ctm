[Home](../../README.md) › [Topics](../README.md) › [Report and output formats](README.md) › CT and NDT report clauses

# CT and NDT report clauses

Standards for [non-destructive testing](../../glossary/n.md#non-destructive-testing) end with a clause on what the [test report](../../glossary/t.md#test-report) must contain, and a CT inspection for [defects](../../glossary/d.md#defect) or dimensions would be reported under such a clause.
This page collects the report clauses the research located, from the CT standard whose clause was not readable to a space NDT report definition read in full.

## In brief

- The CT operation standard ISO 15708-3 has a clause "Records and reports"; its text was beyond the free preview.
- A space NDT standard defines an NDT report of about 19 general items, including the software used, its version and data storage.
- A penetrant-testing standard holds an example test report that the space standard names as a possible layout for any NDT report.
- Weld and casting radiography report clauses sit in standards recorded elsewhere in the research, without their report content.
- A medical imaging template ties each measurement to the region and [segmentation](../../glossary/s.md#segmentation) it came from.
- Rules for inspection bodies ask whether a new technology that replaces an inspection method is named in the report.

## The CT standard

- ISO 15708-3:2025 outlines operating a CT system and interpreting results, so the operator can choose parameters for computed axial tomography [ISO 15708-3:2025](../../sources/i/iso-15708-3_iso_2025.md).
  - The procedure starts from a defined test or measurement task: the size and type of features or defects to verify.
  - The contents list a clause 5.4 "Records and reports" next to 5.2 suitability of testing and 5.3 interpretation and acceptance criteria.
  - Clause 4.5 splits analysis into feature and defect testing (4.5.2) and dimensional testing (4.5.3).
  - Only front matter and contents were read; the report clause text is paywalled.
- The CT examination standard ASTM E1570 is recorded by designation, title and edition only [ASTM E1570-19](../../sources/a/astm-e1570-ct-examination_astm_2019.md).
- CT report clauses of the VDI/VDE 2630 series were not read; that series is on [The VDI/VDE 2630 guideline series](../ct-standards-and-verification/vdi-vde-2630-series.md).

## The space NDT report

The European space NDT standard defines an NDT report in a normative annex [ECSS-Q-ST-70-15C](../../sources/e/ecss-q-st-70-15c-non-destructive-testing_ecss_2021.md).
Its general items:

- the procedure or plan referred to;
- environment: date, place, facility, temperature, humidity, illumination;
- the object: part identity, classification, dimensions, material, quantity, batch, surface condition, manufacturing stage;
- instruments with maker and model, calibration status, consumables;
- critical zones, and whether the NDT is standard or special under fracture control;
- the [registration level](../../glossary/r.md#registration-level) and the acceptance criteria, with indications above each level, and an appraisal of indications;
- any crack-like [discontinuity](../../glossary/d.md#discontinuity), whatever its size;
- details of rejected objects: description, location and size of discontinuities;
- the inspector's name, [qualification](../../glossary/q.md#qualification) level and signature;
- the software applied and its version, data storage, and anomalies.

Method-specific items follow; for radiography the standard defers to the documentation clauses of ASTM E1742 or EN ISO 17636-1 and -2.

- When nothing is found, a stamped chart may replace the report; a simplified procedure, such as a certificate with a digital stamp, is allowed.
- The layout may follow the example in the penetrant-testing standard.
- Restrictions on documenting proprietary processes are agreed between supplier and customer.
- CT is named for castings (ASTM E1814 or EN ISO 15708-2 and -4) and composites, and EN 13068-3 is cited for CT in general radiography.

## Example layout and weld and casting clauses

- ISO 3452-1:2021, on penetrant testing, has a clause 9 "Test report" and an informative Annex C "Example of a test report" [ISO 3452-1:2021](../../sources/i/iso-3452-1-penetrant-testing-general_iso_2021.md).
  - Only its contents were read.
- The digest places report clauses for weld and casting radiography in three standards recorded under other subjects [ISO 17636-2:2022](../../sources/i/iso-17636-2-digital-radiography-welds_iso_2022.md) [ISO 17635:2025](../../sources/i/iso-17635-ndt-welds-general-rules_iso_2025.md) [EN 12681-1:2017](../../sources/e/en-12681-founding-radiographic-testing_cen_2017.md).
  - Their entries record technique and acceptance content, not report fields.
- The railway welding standard lists NDT type and extent beside [first article](../../glossary/f.md#first-article) and documentation clauses; see [Record and document requirements by sector](sector-record-requirements.md).

## CT in additive manufacturing reports

- Space rules for metal powder-bed fusion require X-ray CT on prototypes and, by safety class, on flight parts, and ask for NDT results in the hardware production report [ECSS-Q-ST-70-80C](../../sources/e/ecss-q-st-70-80c-metallic-pbf-space_ecss_2021.md).
  - A note asks for a [voxel size](../../glossary/v.md#voxel-size) at which the smallest acceptable defect spans at least two voxels.
  - Details are on [Additive manufacturing data and build records](additive-manufacturing-data-records.md).

## Image-based measurement reports

- The DICOM measurement report template (TID 1500) groups measurements with a tracking identifier, refers planar and volumetric regions to segmentations and identifies the algorithm, per the digest [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).
  - The research's entry for the standard records its CT modules, not the template; a library paper describes the template [Bridge et al. 2022](../../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md).
- Its industrial counterpart [DICONDE](../../glossary/d.md#diconde) and the DICOM data model are on [DICONDE and DICOM](../ct-data-formats/diconde-and-dicom.md); the report as a result carrier is on [Formats for result records](../../stages/result-record-formats.md).

## New technology in inspection reports

- When a new technology replaces part of an inspection method, an [inspection body](../../glossary/i.md#inspection-body) validates it, considers its limits and decides whether the report states its use [ILAC-P15](../../sources/i/ilac-p15-iso17020-application_ilac_2020.md).
- Records should identify each item of equipment with significant influence on the result.

## Gaps and open questions

- The text of the CT report clause (ISO 15708-3, 5.4) and of the CT examination standard's report requirements.
- Report clauses of the CT metrology guidelines (VDI/VDE 2630).
- How NDT report items (registration level, appraisal of indications) and dimensional report items fit one CT report.
- Whether any DICOM measurement-report profile exists for industrial CT.

## See also

- [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md) — acceptance criteria that NDT reports apply.
- [stage O (defects, voids and fill)](../../stages/O-defects-voids-fill.md) — the CT stage that produces defect results.
- [DICONDE and DICOM](../ct-data-formats/diconde-and-dicom.md) — the industrial imaging standard family.
- [Defects by material and process](../defects-by-material-and-process/README.md) — defect taxonomies by process.

## Sources

- [ASTM E1570-19](../../sources/a/astm-e1570-ct-examination_astm_2019.md) — ASTM E1570-19 — Standard Practice for Fan Beam Computed Tomographic (CT) Examination
- [Bridge et al. 2022](../../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md) — Highdicom: A Python library for standardized encoding of image annotations and machine learning model outputs in pathology and radiology
- [ECSS-Q-ST-70-15C](../../sources/e/ecss-q-st-70-15c-non-destructive-testing_ecss_2021.md) — ECSS-Q-ST-70-15C — Space product assurance — Non-destructive testing. Noordwijk: ESA Requirements and Standards Division for ECSS. 124 pp.
- [ECSS-Q-ST-70-80C](../../sources/e/ecss-q-st-70-80c-metallic-pbf-space_ecss_2021.md) — ECSS-Q-ST-70-80C — Space product assurance — Processing and quality assurance requirements for metallic powder bed fusion technologies for space applications. Noordwijk: …
- [EN 12681-1:2017](../../sources/e/en-12681-founding-radiographic-testing_cen_2017.md) — EN 12681-1:2017 — Founding — Radiographic testing — Part 1: Film techniques (49 pages); EN 12681-2:2017 Part 2: Techniques with digital detectors (66 pages)
- [ILAC 2020a](../../sources/i/ilac-p15-iso17020-application_ilac_2020.md) — ILAC-P15:05/2020 Application of ISO/IEC 17020:2012 for the Accreditation of Inspection Bodies
- [ISO 15708-3:2025](../../sources/i/iso-15708-3_iso_2025.md) — ISO 15708-3:2025 — Non-destructive testing — Radiation methods for computed tomography — Part 3: Operation and interpretation
- [ISO 17635:2025](../../sources/i/iso-17635-ndt-welds-general-rules_iso_2025.md) — ISO 17635:2025 — Non-destructive testing of welds — General rules for metallic materials
- [ISO 17636-2:2022](../../sources/i/iso-17636-2-digital-radiography-welds_iso_2022.md) — ISO 17636-2:2022 — EN ISO 17636-2:2022 Non-destructive testing of welds — Radiographic testing — Part 2: X- and gamma-ray techniques with digital detectors
- [ISO 3452-1:2021](../../sources/i/iso-3452-1-penetrant-testing-general_iso_2021.md) — ISO 3452-1:2021 — EN ISO 3452-1:2021 Non-destructive testing — Penetrant testing — Part 1: General principles
- [NEMA 2026](../../sources/d/dicom-ps3_nema_2026.md) — DICOM PS3 2026d — Digital Imaging and Communications in Medicine, Parts 1–22 (notably PS3.3 Information Object Definitions, PS3.5 Data Structures and Encoding, PS3.6 …

## Built from

- [areas/P0-05/digest.md](../../../areas/P0-05/digest.md) — L2 "CT and NDT", "Sector document requirements" (NDT report DRD, NDT layout example); L3 topics (NDT report clauses, imaging-measurement reports); gaps
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-05 (CT/NDT report clauses); § 3.6

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing data and build records](additive-manufacturing-data-records.md)
- [Glossary: R](../../glossary/r.md)
- [Known inconsistencies in the research record](../../about/record-inconsistencies.md)
- [Lineage of results formats](results-format-lineage.md)
- [NDT standards for CT systems](../ct-standards-and-verification/ndt-ct-standards.md)
- [Record and document requirements by sector](sector-record-requirements.md)
- [Report and output formats](README.md)
- [Welding and brazing imperfections](../defects-by-material-and-process/welding-and-brazing-imperfections.md)
<!-- referenced-by:end -->
