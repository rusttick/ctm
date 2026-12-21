[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Archiving quality and measurement records

# Archiving quality and measurement records

Regulated industries already require that electronic quality records stay complete, readable and unaltered for years, and that the processing behind a result can be reconstructed.
This page gathers those requirements from pharmaceutical data-integrity guidance, records-management standards and [legal metrology](../../glossary/l.md#legal-metrology), because their concepts carry over to the records of any measuring process.

## In brief

- Data include the original records, [true copies](../../glossary/t.md#true-copy), metadata and every later transformation, enough to reconstruct and evaluate the activity.
- A [dynamic record](../../glossary/d.md#dynamic-record), one that can be re-processed, should stay available in that state; a printout of it is not the [raw data](../../glossary/r.md#raw-data).
- Audit trails and retained records must allow reconstruction of all processing, including repeated processing with modified parameters.
- An archive protects records for the whole retention period; a [backup](../../glossary/b.md#backup) is a copy for disaster recovery, and the two are kept apart.
- Archived data must be checked for readability, and retrieval tested whenever the system changes.
- Measurement software must carry a [software identification](../../glossary/s.md#software-identification) (name, version, [checksum](../../glossary/c.md#checksum)) and leave [evidence of intervention](../../glossary/e.md#evidence-of-intervention) when changed.
- [Records management](../../glossary/r.md#records-management) treats authenticity, reliability, integrity and usability as what makes a record authoritative evidence.

## Data-integrity concepts

- UK guidance defines data as original records and true copies, including source data, [metadata](../../glossary/m.md#metadata) and all later transformations and reports [MHRA 2018](../../sources/g/gxp-data-integrity-guidance_mhra_2018.md).
  - Data should be attributable, legible and permanent, contemporaneous, original or a certified true copy, and accurate (ALCOA), and complete, consistent, enduring and available.
  - Raw data that are dynamic, electronic and re-processable, should stay available in that state; paper printouts of dynamic records are not raw data.
  - User-defined processing parameters must stay traceable to the raw data, with attribution.
  - [Audit trails](../../glossary/a.md#audit-trail) and retained records must allow reconstruction of all processing, including repeated processing with progressively modified parameters.
- WHO guidance asks that records, processing-method versions and audit trails allow reconstruction of all data processing over the life cycle [WHO TRS 1033 Annex 4](../../sources/w/who-data-integrity-guideline_who_2021.md).
  - It gives the example that a unit is metadata needed to interpret a value.
  - Signature metadata must be kept.
- An inspectorate guide adds governance by data criticality and data risk, and lists for each expectation the risks inspectors check [PIC/S PI 041-1](../../sources/d/data-management-integrity-pi041_pics_2021.md).
- How [data integrity](../../glossary/d.md#data-integrity) rules apply to accredited bodies and to signatures is on [Electronic records, signatures and data integrity](../report-formats/electronic-records-and-data-integrity.md).

## Archive and backup

- An archive is protected long-term storage for verification; a backup is a periodic copy of live data for restoring after disaster [MHRA 2018](../../sources/g/gxp-data-integrity-guidance_mhra_2018.md) [WHO TRS 1033 Annex 4](../../sources/w/who-data-integrity-guideline_who_2021.md).
- WHO guidance asks that archives protect records from deterioration, alteration or deletion for the whole retention period, with metadata, audit trails and signatures.
  - In laboratory practice, independent personnel control the archive.
- Archive copies are kept in a separate, remote place, and restore procedures are tested regularly [PIC/S PI 041-1](../../sources/d/data-management-integrity-pi041_pics_2021.md).

## Keeping archives readable

- The EU annex on computerised systems (2011) includes [EU GMP Annex 11](../../sources/g/gmp-annex11-computerised-systems_ec_2011.md):
  - checks that data keep their value and meaning when migrated to another format or system (clause 4.8);
  - storage checked for accessibility, readability and accuracy, with access ensured throughout the [retention period](../../glossary/r.md#retention-period) and verified backups (clause 7);
  - archived data checked for accessibility, readability and integrity, with retrieval tested whenever the system changes (clause 17);
  - [electronic](../../glossary/e.md#electronic-record) signatures permanently linked to their records with time and date (clause 14).
- Revision drafts of the annex were published for consultation in 2025; whether they were adopted was not confirmed when recorded.
- Stored data must include the entire original data and all relevant metadata, including audit trails, through a validated process [PIC/S PI 041-1](../../sources/d/data-management-integrity-pi041_pics_2021.md).
  - Data must stay readable for the whole retention period even after software is updated or replaced, which may require keeping suitable software and hardware.
  - Retiring a system must keep its data readable, for example by transfer to another system.
- Migration must be justified and validated, considering the format and the risk of losing the meaning of records [WHO TRS 1033 Annex 4](../../sources/w/who-data-integrity-guideline_who_2021.md).
- Keeping legacy software in a virtual environment is on [Migration, emulation and virtualisation](migration-and-emulation.md).

## True copies

- A certified true copy is one verified to keep the content, context and structure of the original [WHO TRS 1033 Annex 4](../../sources/w/who-data-integrity-guideline_who_2021.md).
- A true copy of a dynamic electronic record must keep its full content and meaning [PIC/S PI 041-1](../../sources/d/data-management-integrity-pi041_pics_2021.md).
- Migrating to a format that drops dynamic functions trades long-term access against the ability to re-process [MHRA 2018](../../sources/g/gxp-data-integrity-guidance_mhra_2018.md).

## Records management

- ISO 15489-1:2016 sets concepts and principles for creating, capturing and managing records of any form over time [ISO 15489-1:2016](../../sources/i/iso-15489-1-records-management_iso_2016.md).
  - A record is authoritative evidence when it has [authenticity](../../glossary/a.md#authenticity), reliability, integrity and useability.
  - A record is content plus metadata describing its context, content, structure and management through time.
  - Decisions rest on risk assessment of business activities in their legal context. The record holds the free preview only.
- A Spanish interoperability norm sets the minimum content of an organisation's electronic-records policy [Spanish NTI on records policy](../../sources/n/nti-politica-gestion-documentos_boe_2012.md).
  - Processes: capture with minimum metadata, registration, classification, description, access with [traceability](../../glossary/t.md#traceability), appraisal and retention calendars, preservation, transfer, and destruction.
  - Metadata stay permanently linked to each document.
- The Chinese general standard for archiving electronic documents and managing electronic records was not read; the record holds its catalogue entry [GB/T 18894-2016](../../sources/g/gb-t-18894-electronic-records-archiving_sac_2016.md).
  - Sector standards specialise it, among them one for CAD records drafted with aircraft and space manufacturers [GB/T 17678-2025](../../sources/g/gb-t-17678-cad-files-archiving_sac_2025.md); see [Validating translations and archiving CAD](../cad-and-pmi-inputs/cad-translation-validation-and-archiving.md).
- Quality-management, laboratory and US electronic-records rules are on [Electronic records, signatures and data integrity](../report-formats/electronic-records-and-data-integrity.md); first-article retention periods are on [First article records and reports](../first-article-inspection/fai-records-and-reports.md).

## Software in measuring instruments

- OIML D 31 (2023) guides requirements for software-controlled measuring instruments under legal control [OIML D 31](../../sources/s/software-controlled-instruments-d31_oiml_2023.md).
  - Legally relevant software must be uniquely identified, for example by name, version and checksum, and the identification must be checkable in service.
  - It asks for an audit trail of events and parameter changes, consistent timestamps, and protected, complete, automatically stored measurement data.
  - It separates legally relevant from other software, and distinguishes traced from verified software updates.
- WELMEC Guide 7.2 (2026 recast) protects all assets of an instrument for integrity, authenticity and availability [WELMEC Guide 7.2](../../sources/s/software-guide-7-2_welmec_2026.md).
  - Assets are software, parameters, measurement data, results, evidence of intervention and inscriptions, in every component and in transmission.
  - A permitted change must leave time-stamped evidence and, for software, the identifiers before and after and the source of the new software.
  - An attack vector covers ambiguous, missing or reused identifiers, including those for operating system, drivers and their configuration.
  - Its checklist asks whether long-term storage of measurement data is foreseen, local or remote, fixed or removable.
- Both are legal-metrology documents; the record applies their concepts to identifying measurement software in general.

## Gaps and open questions

- How "dynamic record" and "reconstruction of all processing" map onto CT volumes, analysis parameters and software identifiers.
- OECD guidance on computerised systems in laboratories was blocked; ISO 16175, ISO 23081, ISO 30300 and VDA 4958 were not recorded.
- The Spanish norm on authentic copies and conversion was not read.

## See also

- [Electronic records, signatures and data integrity](../report-formats/electronic-records-and-data-integrity.md) — rules for electronic records and signatures.
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — integrity of a CT result record.
- [Keeping the evidential value of archived records](evidential-value-over-time.md) — keeping signed records verifiable for decades.
- [Migration, emulation and virtualisation](migration-and-emulation.md) — keeping legacy software usable.

## Sources

- [European Commission 2011](../../sources/g/gmp-annex11-computerised-systems_ec_2011.md) — EudraLex Volume 4, Good Manufacturing Practice, Annex 11: Computerised Systems (revision 1, in force since 30 June 2011)
- [GB/T 17678-2025](../../sources/g/gb-t-17678-cad-files-archiving_sac_2025.md) — GB/T 17678-2025 — CAD电子文件归档与管理规范 / Specification for filing and management of CAD electronic records
- [GB/T 18894-2016](../../sources/g/gb-t-18894-electronic-records-archiving_sac_2016.md) — GB/T 18894-2016 — 电子文件归档与电子档案管理规范 / Specification on electronic documents archiving and electronic records management
- [ISO 15489-1:2016](../../sources/i/iso-15489-1-records-management_iso_2016.md) — ISO 15489-1:2016 — Information and documentation — Records management — Part 1: Concepts and principles
- [Medicines and Healthcare products Regulatory… 2018](../../sources/g/gxp-data-integrity-guidance_mhra_2018.md) — 'GXP' Data Integrity Guidance and Definitions, Revision 1, March 2018
- [OIML 2023](../../sources/s/software-controlled-instruments-d31_oiml_2023.md) — General requirements for software controlled measuring instruments
- [PIC/S 2021](../../sources/d/data-management-integrity-pi041_pics_2021.md) — Good Practices for Data Management and Integrity in Regulated GMP/GDP Environments
- [Secretaría de Estado de Administraciones… 2012](../../sources/n/nti-politica-gestion-documentos_boe_2012.md) — Resolución de 28 de junio de 2012, por la que se aprueba la Norma Técnica de Interoperabilidad de Política de gestión de documentos electrónicos
- [WELMEC e.V 2026](../../sources/s/software-guide-7-2_welmec_2026.md) — WELMEC Guide 7.2 Software Guide, Version 2026 (first issue of the recast, June 2026; Guide 7.2:2025 usable for an 18-month transition)
- [World Health Organization 2021](../../sources/w/who-data-integrity-guideline_who_2021.md) — Guideline on data integrity

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Integrity, retention and archiving of quality and measurement records", language-sweep additions, open questions, gaps); L2 "Integrity, retention and archiving…" and snowball "Records integrity and legal metrology"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.8; § 4 block T09; § 5.1 block T09

<!-- referenced-by:start -->
## Referenced by

- [Electronic records, signatures and data integrity](../report-formats/electronic-records-and-data-integrity.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: T](../../glossary/t.md)
- [Keeping the evidential value of archived records](evidential-value-over-time.md)
- [Migration, emulation and virtualisation](migration-and-emulation.md)
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md)
- [Reproducibility and archival](README.md)
- [Results data model (stage S)](../../stages/S-results-data-model.md)
- [Results data model and records](../../threads/results-and-records.md)
- [Trustworthy repositories and their certification](trustworthy-repositories.md)
- [Validating translations and archiving CAD](../cad-and-pmi-inputs/cad-translation-validation-and-archiving.md)
<!-- referenced-by:end -->
