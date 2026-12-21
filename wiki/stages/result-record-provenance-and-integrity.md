[Home](../README.md) › [Stages](README.md) › [S — Results data model](S-results-data-model.md) › Provenance and integrity of result records

# Provenance and integrity of result records

A measurement result is only as credible as the account of how it was made and the assurance that nobody changed it afterwards.
This page gathers what the research recorded on the [provenance](../glossary/p.md#provenance) of results and on keeping result records intact: rules for records, signatures inside files, time stamps, append-only logs and ledgers.

## In brief

- A [traceability](../glossary/m.md#metrological-traceability) chain is already a provenance record; a scoping study found that provenance techniques are little used in industrial metrology.
- W3C PROV, workflow-run profiles and a preservation dictionary describe who did what to which data.
- Rules for accredited and regulated bodies ask for [audit trails](../glossary/a.md#audit-trail), kept original data, and signatures that cannot be copied off a record.
- A record can be signed inside a [STEP](../glossary/s.md#step) or QIF file, time-stamped by a third party, or entered in an append-only log or ledger.
- Every integrity source read states [tamper evidence](../glossary/t.md#tamper-evidence), not tamper resistance; several need an outside anchor or trust root.
- None of these sources is about CT, and none ties a signature to a CT volume or [projection](../glossary/p.md#projection) set.

## Provenance

- A scoping study with a [national metrology institute](../glossary/n.md#national-metrology-institute) and industry surveyed needs for provenance, curation and data quality [Cheney et al. 2021](../sources/p/provenance-curation-quality-metrology_cheney_2021.md).
  - [Traceability](../glossary/t.md#traceability) chains already state a result's provenance as an unbroken chain of calibrations with uncertainties.
  - Provenance-research techniques had little uptake in industrial metrology; only the life-science participants knew the W3C formats.
  - It is a scoping study with no implementation.
- W3C PROV models entities, activities and agents, derivations between entities, and bundles that allow provenance of provenance [PROV-DM](../sources/p/prov-data-model_w3c_2013.md).
- Three nested RO-Crate profiles record the run of one tool, a workflow run, and a workflow run with its internal steps and parameter values [Leo et al. 2024](../sources/w/workflow-run-provenance-ro-crate_leo_2024.md).
  - Several workflow systems export them, so runs from different systems can be compared; a mapping to PROV is given.
- A materials-science [ontology](../glossary/o.md#ontology) aligned with PROV links process, device, object and measured value, so a specimen's history becomes a provenance chain [Bayerlein et al. 2024](../sources/p/pmd-core-ontology-interoperability_bayerlein_2024.md). Its examples are not CT.
- The PREMIS dictionary lists [preservation metadata](../glossary/p.md#preservation-metadata): objects with [fixity](../glossary/f.md#fixity) and format, events such as ingest or migration, agents including software versions, and rights [PREMIS 3.0](../sources/p/premis-data-dictionary-v3_premis_2015.md).
- Software can be identified by a [hash](../glossary/h.md#hash) computed from its own content, by anyone who holds a copy [SWHID](../sources/s/swhid-specification-v12_swhid_2025.md).
- in-toto treats a supply chain as steps, each signing which hashed inputs it consumed and which outputs it produced [Torres-Arias et al. 2019](../sources/i/in-toto-supply-chain-integrity_torresarias_2019.md).
  - A verifier checks signatures, thresholds and the chaining of outputs to inputs. It cannot protect against a compromised owner key.
- What a traceability claim must carry per link is on [Results data model (stage S)](S-results-data-model.md) [Possolo et al. 2021b](../sources/m/metrological-traceability-faq-nist-policy_possolo_2021.md).

## Rules for records

- A Spanish [accreditation](../glossary/a.md#accreditation) guide asks bodies to show data are attributable, traceable, accurate and retrievable over their life [G-ENAC-24](../sources/d/data-integrity-guide-g-enac-24_enac_2022.md).
  - For inspection bodies it asks to keep the "dynamic data" that let a result be reproduced, an automatic user and time trace, and changes traceable to originals.
  - System-generated reports need validated consistency with the original electronic data; approval is by a legally valid [electronic signature](../glossary/d.md#digital-signature).
- A pharmaceutical inspectorate guide asks that archives keep the entire original data with [metadata](../glossary/m.md#metadata) and audit trails, readable for the whole [retention period](../glossary/r.md#retention-period) [PIC/S PI 041](../sources/d/data-management-integrity-pi041_pics_2021.md).
- US rules for [electronic records](../glossary/e.md#electronic-record) require secure, computer-generated, time-stamped audit trails, and signatures linked so they cannot be cut out or copied [21 CFR Part 11](../sources/c/cfr21-part11-electronic-records_fda_2026.md).
- The 2026 edition of the inspection-body standard adds a clause on data control, including digital systems and AI, as reported by an accreditation body [ISO/IEC 17020](../sources/i/iso-iec-17020_iso_2012.md).
- A Korean defence study proposes one system from test request to report issue, with signatures and receipt time stamps, against forged [test reports](../glossary/t.md#test-report) [Lee et al. 2016](../sources/t/test-report-anti-forgery-architecture-defence_lee_2016.md). Only the abstract was seen.
- In Russian [legal metrology](../glossary/l.md#legal-metrology) the primary record of a verification is an entry in a federal information fund; electronic certificates carry a [qualified electronic signature](../glossary/q.md#qualified-electronic-signature) [Order No. 2510](../sources/v/verification-procedure-certificate-content-order-2510_minpromtorg_2020.md).
- One supplier manual keeps approval records for the part's active life plus one year (plus 50 years for one customer) [Astemo Americas 2026](../sources/s/supplier-development-manual-section-02_astemo_2026.md).

## Signatures and time stamps

- One method embeds [X.509 certificate](../glossary/x.md#x509-certificate)-based signatures inside STEP, QIF, PDF and JT files [Hedberg et al. 2016a](../sources/e/embedding-x509-certificates-3d-models_hedberg_2016.md).
  - A signature block (a "trace") holds the signature with free metadata, and signatures can vouch for earlier signed files along a hierarchy.
  - The authors built this because the STEP signature then covered all bytes before it and had no place for metadata. It was shown in QIF 2.1.
  - Key and certificate management were left to future work.
- European signature profiles for XML and PDF define levels up to long-term archive time stamps, so [validation](../glossary/v.md#validation) stays possible after certificates expire [ETSI EN 319 132-1](../sources/x/xades-baseline-signatures-en-319-132-1_etsi_2024.md) [ETSI EN 319 142-1](../sources/p/pades-baseline-signatures-en-319-142-1_etsi_2024.md).
- A [time stamp](../glossary/t.md#time-stamp) authority proves that data existed before a time; it receives only a hash of the data and returns a signed token [RFC 3161](../sources/t/time-stamp-protocol-rfc3161_adams_2001.md).
- A German guideline keeps the [evidential value](../glossary/e.md#evidential-value) of records by re-time-stamping hash trees ([evidence records](../glossary/e.md#evidence-record)) before algorithms weaken [BSI TR-ESOR](../sources/t/tr-esor-preservation-evidence_bsi_2024.md).
  - Only the evidential value present at the start can be preserved.
- An aerospace archiving series has a part on authentication and verifying integrity during archiving and retrieval [EN 9300 (LOTAR)](../sources/l/lotar-en9300-series_asd_2026.md). The research holds its preview only.

## Append-only logs

- A [hash chain](../glossary/h.md#hash-chain) links each event to the one before; any change, reordering, insertion or deletion inside a sealed chain shows on verification [Nakrani 2026](../sources/a/auditweave-tamper-evident-evidence-layer_nakrani_2026.md).
  - Someone who can recompute the whole chain defeats it, so the head of the chain must be anchored outside.
  - Every injected change was flagged in 2,000 randomised trials (author's figures).
- A tree-based log gives proofs of membership and of consistency whose size grows with the logarithm of the log length [Crosby & Wallach 2009](../sources/t/tamper-evident-logging-data-structures_crosby_2009.md).
  - At 80 million events a proof took 3 KB, against about 800 MB for a hash chain.
  - Old events can be deleted in an agreed way while proving that nothing else was removed. Auditors must exchange views to detect forks.
- Certificate Transparency specifies a public log on a [Merkle tree](../glossary/m.md#merkle-tree) with signed tree heads, [inclusion proofs](../glossary/i.md#inclusion-proof) and [consistency proofs](../glossary/c.md#consistency-proof), checked by independent auditors [RFC 9162](../sources/m/merkle-log-certificate-transparency-v2_laurie_2021.md).
  - The tree and proof algorithms are generic; the document has experimental status.
- An architecture for [transparency services](../glossary/t.md#transparency-service) lets an issuer register a signed statement, or its hash, and receive a receipt proving inclusion [RFC 9943](../sources/s/scitt-architecture-transparent-supply-chains_birkholz_2026.md).
  - It does not stop false statements; it makes issuers accountable. A signed result record would fit the model, though the document mentions no inspection use.

## Ledgers

- A permissioned [ledger](../glossary/b.md#blockchain) shares [inspection records](../glossary/i.md#inspection-record) of serial-numbered parts among maker, operator, repair shop and regulator [Hafez et al. 2026](../sources/b/bladechain-engine-blade-inspection-traceability_hafez_2026.md).
  - Images stay off the ledger, bound to the record by a SHA-256 hash; tampering was detected in about 17 ms in a prototype of up to 100 blades.
  - The inspections were not CT. The design assumes an honest majority among the organisations that endorse records.
- Another design keeps calibration status on a public ledger, so that withdrawing a parent device's calibration reaches all dependents at once [Shah et al. 2020](../sources/s/secure-calibration-traceability-iot_shah_2020.md).
  - Paper datasheets cannot do this before the next calibration cycle. Cost and latency are open; it was not tested in production.

## Gaps and open questions

- No source signs or archives CT volumes or projection sets.
- How to combine PROV, PREMIS, RO-Crate, [supply-chain attestations](../glossary/s.md#supply-chain-attestation) and experimental provenance in one record.
- What "[dynamic record](../glossary/d.md#dynamic-record)" rules expect for CT volumes; how a re-run is accepted as the same result.
- Signing and time-stamping tools were not searched in depth.
- Not read (walled): a 2025 paper on provenance and metrological traceability.

## See also

- [Results data model (stage S)](S-results-data-model.md) — the parent page: what a record holds.
- [Formats for result records](result-record-formats.md) — formats that carry the record.
- [Provenance models](../topics/reproducibility-and-archival/provenance-models.md) — the W3C PROV family, and why- and where-provenance.
- [Archiving quality and measurement records](../topics/reproducibility-and-archival/quality-and-measurement-record-archiving.md) — data-integrity rules, archive and true copies for measurement records.
- [Keeping the evidential value of archived records](../topics/reproducibility-and-archival/evidential-value-over-time.md) — re-time-stamping and evidence records for archived records.
- [Signatures, seals and time stamps for quality documents](../topics/digital-quality-infrastructure/signatures-seals-and-time-stamps.md) — signatures, seals and time stamps for quality documents.
- [Identifiers for instruments, artefacts and documents](../topics/digital-quality-infrastructure/identifiers-for-instruments-and-documents.md) — identifiers of instruments, artefacts and documents.
- [Electronic records, signatures and data integrity](../topics/report-formats/electronic-records-and-data-integrity.md) — electronic records, signatures and data integrity in reporting.

## Sources

- [21 CFR Part 11](../sources/c/cfr21-part11-electronic-records_fda_2026.md) — US FDA. 21 — CFR Part 11 Electronic Records; Electronic Signatures
- [Adams et al. 2001](../sources/t/time-stamp-protocol-rfc3161_adams_2001.md) — Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP)
- [Astemo Americas 2026](../sources/s/supplier-development-manual-section-02_astemo_2026.md) — Quality Assurance Supplier Manual, Section 2 — Supplier Development (Issue 27, 2026-01-11)
- [Bayerlein et al. 2024](../sources/p/pmd-core-ontology-interoperability_bayerlein_2024.md) — PMD Core Ontology: Achieving semantic interoperability in materials science
- [Birkholz et al. 2026](../sources/s/scitt-architecture-transparent-supply-chains_birkholz_2026.md) — An Architecture for Trustworthy and Transparent Digital Supply Chains (SCITT)
- [Bundesamt für Sicherheit in der… 2024](../sources/t/tr-esor-preservation-evidence_bsi_2024.md) — BSI Technische Richtlinie 03125: Beweiswerterhaltung kryptographisch signierter Dokumente (TR-ESOR), Hauptdokument, Version 1.3 (2022-03-31), update 1.3-1 (2024-10-21)
- [Cheney et al. 2021](../sources/p/provenance-curation-quality-metrology_cheney_2021.md) — Data provenance, curation and quality in metrology
- [Crosby & Wallach 2009](../sources/t/tamper-evident-logging-data-structures_crosby_2009.md) — Efficient Data Structures for Tamper-Evident Logging
- [EN 9300b](../sources/l/lotar-en9300-series_asd_2026.md) — EN 9300 — series, Aerospace series — LOTAR — LOng Term Archiving and Retrieval of digital technical product documentation such as 3D, CAD and PDM data (ASD-STAN / CEN; …
- [ENAC 2022](../sources/d/data-integrity-guide-g-enac-24_enac_2022.md) — G-ENAC-24 Guía para el aseguramiento de la integridad de datos, Rev. 4, marzo 2022, Serie 0 (English: Guide to assuring data integrity)
- [ETSI EN 319a](../sources/p/pades-baseline-signatures-en-319-142-1_etsi_2024.md) — ETSI EN 319 — 142-1 V1.2.1
- [ETSI EN 319c](../sources/x/xades-baseline-signatures-en-319-132-1_etsi_2024.md) — ETSI EN 319 — 132-1 V1.3.1
- [Hafez et al. 2026](../sources/b/bladechain-engine-blade-inspection-traceability_hafez_2026.md) — A Blockchain-based Traceability System for AI-Driven Engine Blade Inspection ("BladeChain")
- [Hedberg et al. 2016a](../sources/e/embedding-x509-certificates-3d-models_hedberg_2016.md) — Embedding X.509 Digital Certificates in Three-Dimensional Models for Authentication, Authorization, and Traceability of Product Data
- [ISO/IEC 17020:2012](../sources/i/iso-iec-17020_iso_2012.md) — ISO/IEC 17020:2012 — Conformity assessment — Requirements for the operation of various types of bodies performing inspection
- [Laurie et al. 2021](../sources/m/merkle-log-certificate-transparency-v2_laurie_2021.md) — Certificate Transparency Version 2.0
- [Lee et al. 2016](../sources/t/test-report-anti-forgery-architecture-defence_lee_2016.md) — 군수품 시험성적서 위·변조 방지 시스템 아키텍처에 대한 연구 (A study on test report information service architecture for preventing forgery and alteration in defense industry)
- [Leo et al. 2024](../sources/w/workflow-run-provenance-ro-crate_leo_2024.md) — Recording provenance of workflow runs with RO-Crate
- [Minpromtorg 2020](../sources/v/verification-procedure-certificate-content-order-2510_minpromtorg_2020.md) — Приказ от 31.07.2020 № 2510 «Об утверждении порядка проведения поверки средств измерений, требований к знаку поверки и содержанию свидетельства о поверке» (English: …
- [Moreau et al. 2013](../sources/p/prov-data-model_w3c_2013.md) — PROV-DM: The PROV Data Model
- [Nakrani 2026](../sources/a/auditweave-tamper-evident-evidence-layer_nakrani_2026.md) — AuditWeave: A Tamper-Evident, Auditor-Navigable Evidence Layer for AI-Assisted and Data-Transformation Workflows
- [PIC/S 2021](../sources/d/data-management-integrity-pi041_pics_2021.md) — Good Practices for Data Management and Integrity in Regulated GMP/GDP Environments
- [Possolo et al. 2021b](../sources/m/metrological-traceability-faq-nist-policy_possolo_2021.md) — Metrological Traceability: Frequently Asked Questions and NIST Policy
- [PREMIS Editorial Committee 2015](../sources/p/premis-data-dictionary-v3_premis_2015.md) — PREMIS Data Dictionary for Preservation Metadata, version 3.0 (June 2015, revised November 2015)
- [Shah et al. 2020](../sources/s/secure-calibration-traceability-iot_shah_2020.md) — Secure Calibration for Safety-Critical IoT: Traceability for Safety Resilience
- [SWHID.org 2025](../sources/s/swhid-specification-v12_swhid_2025.md) — SoftWare Hash IDentifier (SWHID) Specification, version 1.2 (Publicly Available Specification used as the starting point of ISO/IEC 18670:2025)
- [Torres-Arias et al. 2019](../sources/i/in-toto-supply-chain-integrity_torresarias_2019.md) — in-toto: Providing farm-to-table guarantees for bits and bytes

## Built from

- [areas/T09/digest.md](../../areas/T09/digest.md) — topics 5 and 6; gaps
- [AREAS.md](../../AREAS.md) — scope note for the proposed area on record integrity
- [overviews/T12.md](../../overviews/T12.md) — § 4.2 "Provenance" and "Integrity"; § 5.2 "Results (S)"; § 5.4; § 5.5
- [overviews/P0.md](../../overviews/P0.md) — § 3.8; § 4 block T09 ("Absorbed"); § 5.1 block T09 (P0-11 items); disposition of P0-21

<!-- referenced-by:start -->
## Referenced by

- [Archiving CT data](../topics/ct-data-formats/ct-data-archival.md)
- [Archiving quality and measurement records](../topics/reproducibility-and-archival/quality-and-measurement-record-archiving.md)
- [Digital quality infrastructure](../topics/digital-quality-infrastructure/README.md)
- [Electronic records, signatures and data integrity](../topics/report-formats/electronic-records-and-data-integrity.md)
- [Formats for result records](result-record-formats.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Generating, validating and revising certificates](../topics/digital-quality-infrastructure/certificate-generation-validation-and-revision.md)
- [Glossary: A](../glossary/a.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: H](../glossary/h.md)
- [Glossary: I](../glossary/i.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: T](../glossary/t.md)
- [Glossary: X](../glossary/x.md)
- [Identifiers for instruments, artefacts and documents](../topics/digital-quality-infrastructure/identifiers-for-instruments-and-documents.md)
- [Keeping the evidential value of archived records](../topics/reproducibility-and-archival/evidential-value-over-time.md)
- [Linking the definition to inspection data](../topics/cad-and-pmi-inputs/definition-to-inspection-links.md)
- [Processing stages](README.md)
- [Provenance models](../topics/reproducibility-and-archival/provenance-models.md)
- [Provenance, identifiers and signatures](../threads/provenance-and-identifiers.md)
- [Report and output formats](../topics/report-formats/README.md)
- [Reproducibility and archival](../topics/reproducibility-and-archival/README.md)
- [Results data model (stage S)](S-results-data-model.md)
- [Results data model and records](../threads/results-and-records.md)
- [Signatures, seals and time stamps for quality documents](../topics/digital-quality-infrastructure/signatures-seals-and-time-stamps.md)
- [Software supply-chain attestation](../topics/reproducibility-and-archival/supply-chain-attestation.md)
- [Using certificates automatically](../topics/digital-quality-infrastructure/automated-use-of-certificates.md)
- [Validating translations and archiving CAD](../topics/cad-and-pmi-inputs/cad-translation-validation-and-archiving.md)
<!-- referenced-by:end -->
