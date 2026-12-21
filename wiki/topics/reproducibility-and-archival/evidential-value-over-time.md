[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Keeping the evidential value of archived records

# Keeping the evidential value of archived records

A signature or [time stamp](../../glossary/t.md#time-stamp) proves a record unchanged only while its algorithms stay secure, so a record kept for decades must be protected again before they weaken.
This page covers the German guideline on preserving [evidential value](../../glossary/e.md#evidential-value), electronic-archiving systems with an evidential aim, and how national archival packages carry signatures and evidence.

## In brief

- Signatures and time stamps lose their proof value when algorithms or parameters stop being secure, so preserved data must be re-protected in time.
- A new qualified time stamp over a [hash tree](../../glossary/m.md#merkle-tree) of the records, an [evidence record](../../glossary/e.md#evidence-record), keeps the proof alive.
- [Validation](../../glossary/v.md#validation) data (certificates, revocation data) should be collected at signing or validation and stored with the record.
- Only the evidential value present from the start can be preserved.
- Self-contained archival packages carry their own evidence; national archives do this with signatures inside packages or ingest reports.
- Records standards define [authenticity](../../glossary/a.md#authenticity) as identity plus integrity, supported by a documented [chain of custody](../../glossary/c.md#chain-of-custody).

## Why evidence decays

- The German technical guideline TR-ESOR keeps the evidential value of signed and unsigned [electronic records](../../glossary/e.md#electronic-record) over legal [retention periods](../../glossary/r.md#retention-period) [BSI TR-ESOR](../../sources/t/tr-esor-preservation-evidence_bsi_2024.md).
  - It rests on the EU trust-services regulation (eIDAS), the German trust-services act and the ETSI preservation standards, and profiles existing formats rather than defining new ones.
  - Integrity evidence is the technical ability to prove that information is unchanged; authenticity is the ability to identify the issuer even after a long time.
- Signatures and time stamps lose their proof value when algorithms or parameters stop being secure.
- A new qualified time stamp over hash representations (hash trees, evidence records per RFC 4998 and RFC 6283) is legally sufficient to re-protect them.
- Validation data such as certificates and revocation data should be collected when signing or validating and stored with the record.
- For unsigned data, an ingest hash or time stamp starts the chain.

## The preservation middleware

- TR-ESOR specifies use cases of a preservation service: store signed and unsigned data, modify by versioning, retrieve, retrieve technical evidence, delete, and retrieve preservation profiles and logs.
- Self-contained [archival information packages](../../glossary/a.md#archival-information-package) carry content, [metadata](../../glossary/m.md#metadata) and evidence together: XAIP, a logical LXAIP, and ASiC-AIP.
- A reference architecture runs application, middleware, crypto module and long-term storage, with interface requirements and a conformity-certification scheme.
- Only the evidential value present from the start can be preserved; the organisational advice is not a full security concept.
- The guideline notes that some regimes, such as scientific studies and approval documentation, require results to stay reproducible and evaluable over the retention period.
- Signature formats and certificates themselves are on [Signatures, seals and time stamps for quality documents](../digital-quality-infrastructure/signatures-seals-and-time-stamps.md); re-time-stamping for result records is on [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md).

## Archiving systems with an evidential aim

- ISO 14641:2018 specifies archiving systems that keep documents legible, intact and traceable [ISO 14641:2018](../../sources/i/iso-14641-electronic-archiving_iso_2018.md).
  - Its contents list includes date and time stamping, secure preservation of the [audit trail](../../glossary/a.md#audit-trail), an archive life-cycle log, and logical write-once media.
  - Systems in which captured documents can be replaced or modified are excluded.
- The French NF Z42-013:2020 sets requirements for electronic archiving systems that keep and demonstrate a record's integrity, so that records can serve as evidence [NF Z42-013:2020](../../sources/n/nf-z42-013-archivage-electronique_afnor_2020.md).
- Both are paywalled; their certification and trust aspects are on [Trustworthy repositories and their certification](trustworthy-repositories.md).

## Signatures inside national packages

- The Korean national archives wrapped records older than 30 years into NEO, an XML package with original and converted files, records metadata, management history and administrative [digital signatures](../../glossary/d.md#digital-signature) [Oh et al. 2016](../../sources/p/preservation-formats-open-formats_oh_2016.md).
  - Reported problems: conversion errors, re-wrapping after any metadata change or certificate renewal, and visual checks that needed a dedicated viewer.
  - The paper proposes a [BagIt](../../glossary/b.md#bagit) package zipped to ISO/IEC 21320-1, with signatures and metadata as separate files.
  - Later Korean package standards (directory-based and XML) are listed but were not read [NAK 37:2025](../../sources/p/preservation-format-selection-criteria_nak_2025.md).

## Preservation evidence in Italian packages

- Italian rules make a common XML index (UNI 11386, "SInCRO") mandatory for the archival package [AgID 2022](../../sources/i/interoperabilita-aip-sincro_agid_2022.md).
- A working group proposed how to carry preservation evidence inside the package:
  - the submission-package index, the ingest report required by regulation (signed or not), and other evidence;
  - as one file group per submission, one for all evidence, or one per item, linked by relations.
- Evidence handling varied strongly between systems; the models are proposals for further analysis.

## Authenticity and custody

- The Brazilian guideline defines authenticity as identity plus integrity [CONARQ RDC-Arq v2](../../sources/d/diretrizes-rdc-arq-v2_conarq_2023.md).
  - The repository's processes and per-document metadata support a presumption of authenticity.
  - The change of custody at transfer to permanent keeping is a break in the chain of custody that the repository must bridge.
- [Records management](../../glossary/r.md#records-management) names authenticity, reliability, integrity and useability as what makes a record authoritative [ISO 15489-1:2016](../../sources/i/iso-15489-1-records-management_iso_2016.md).
- Chinese archival industry standards describe a "four properties" test: authenticity, integrity, usability and security (真实性、完整性、可用性、安全性).
  - The record lists them beside the general Chinese records standard; neither text was read [GB/T 18894-2016](../../sources/g/gb-t-18894-electronic-records-archiving_sac_2016.md).
- The aerospace archiving series has a part on authenticating and verifying the integrity of archived documents; see [Validating translations and archiving CAD](../cad-and-pmi-inputs/cad-translation-validation-and-archiving.md).

## Gaps and open questions

- The TR-ESOR annexes (evidence-record profile, formats) and the German counterpart standard on evidence of signed documents were not read.
- The Italian index standard UNI 11386:2020 and the Korean package specifications are not in the record.
- No source applies evidence preservation to measurement or [inspection records](../../glossary/i.md#inspection-record).

## See also

- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — signatures, time stamps and logs for result records.
- [Signatures, seals and time stamps for quality documents](../digital-quality-infrastructure/signatures-seals-and-time-stamps.md) — signature formats, their validation and time stamps.
- [Archiving quality and measurement records](quality-and-measurement-record-archiving.md) — integrity rules for regulated records.
- [The OAIS reference model](oais-reference-model.md) — the archival packages these schemes extend.

## Sources

- [AFNOR NF Z42-013:2020-10](../../sources/n/nf-z42-013-archivage-electronique_afnor_2020.md) — AFNOR NF Z42-013:2020-10 — Archivage électronique – Recommandations et exigences / Electronic archiving – Guidance and requirements
- [Agenzia per l'Italia Digitale (AgID) 2022](../../sources/i/interoperabilita-aip-sincro_agid_2022.md) — Modelli di interoperabilità tra sistemi di conservazione (Interoperabilità AIP)
- [Bundesamt für Sicherheit in der… 2024](../../sources/t/tr-esor-preservation-evidence_bsi_2024.md) — BSI Technische Richtlinie 03125: Beweiswerterhaltung kryptographisch signierter Dokumente (TR-ESOR), Hauptdokument, Version 1.3 (2022-03-31), update 1.3-1 (2024-10-21)
- [Conselho Nacional de Arquivos (CONARQ) 2023](../../sources/d/diretrizes-rdc-arq-v2_conarq_2023.md) — Diretrizes para implementação de repositórios arquivísticos digitais confiáveis (RDC-Arq), versão 2
- [GB/T 18894-2016](../../sources/g/gb-t-18894-electronic-records-archiving_sac_2016.md) — GB/T 18894-2016 — 电子文件归档与电子档案管理规范 / Specification on electronic documents archiving and electronic records management
- [ISO 14641:2018](../../sources/i/iso-14641-electronic-archiving_iso_2018.md) — ISO 14641:2018 — Electronic document management — Design and operation of an information system for the preservation of electronic documents — Specifications
- [ISO 15489-1:2016](../../sources/i/iso-15489-1-records-management_iso_2016.md) — ISO 15489-1:2016 — Information and documentation — Records management — Part 1: Concepts and principles
- [NAK 2025](../../sources/p/preservation-format-selection-criteria_nak_2025.md) — NAK 37:2025(v2.0) 전자기록물 보존포맷 선정기준 / Selection criteria for preservation format of digital records, version 2.0 (first issued 2022-10-17 as v1.0, NAK notice 2022-5; …
- [Oh et al. 2016](../../sources/p/preservation-formats-open-formats_oh_2016.md) — 공개포맷에 기반한 전자기록 보존 포맷 재설계 방향 연구

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (language-sweep additions "Evidential value over time", terminology); L2 language-sweep "Evidential value, signatures and packages"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.8; § 4 block T09 ("Absorbed") and the disposition of P0-21
- [AREAS.md](../../../AREAS.md) — proposed area P0-21; scope addition from B6 for P0-11

<!-- referenced-by:start -->
## Referenced by

- [Archiving quality and measurement records](quality-and-measurement-record-archiving.md)
- [Generating, validating and revising certificates](../digital-quality-infrastructure/certificate-generation-validation-and-revision.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: E](../../glossary/e.md)
- [Preservation metadata, packaging and fixity](preservation-metadata-packaging-and-fixity.md)
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Reproducibility and archival](README.md)
- [Results data model and records](../../threads/results-and-records.md)
- [Signatures, seals and time stamps for quality documents](../digital-quality-infrastructure/signatures-seals-and-time-stamps.md)
- [The OAIS reference model](oais-reference-model.md)
- [Trustworthy repositories and their certification](trustworthy-repositories.md)
<!-- referenced-by:end -->
