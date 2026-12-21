[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › Signatures, seals and time stamps

# Signatures, seals and time stamps for quality documents

A [machine-readable](../../glossary/m.md#machine-readable) certificate is useful as evidence only if a receiver can check who issued it and that nobody changed it, and can still check this years later.
This page describes the signature formats, [validation](../../glossary/v.md#validation) procedures and time stamps the research recorded for quality documents, how national programmes use them, and an alternative trust model based on credentials.

## In brief

- Certificates in XML embed a W3C [XML signature](../../glossary/d.md#digital-signature); the European [XAdES](../../glossary/x.md#xades) profile adds signed properties and four baseline levels for long-term checking.
- [PAdES](../../glossary/p.md#pades) does the same for PDF files, including PDFs that carry an embedded XML certificate.
- A European standard defines how to validate such signatures, with three main results: passed, failed or indeterminate.
- An RFC 3161 [time stamp](../../glossary/t.md#time-stamp) proves that a document existed at a given time; long-term levels renew time stamps as algorithms weaken.
- Under EU rules an [electronic seal](../../glossary/e.md#electronic-seal) is applied by an organisation and an electronic signature by a person.
- Practice differs: XAdES seals in industrial trials and in Germany, signatures under Brazil's national PKI, signed PDF reports in Mexico.
- W3C verifiable credentials and decentralised identifiers are recorded as a trust model without a central certificate authority.

## The XML signature

The W3C recommendation defines the signature used inside certificate, reference-material and [conformity](../../glossary/c.md#conformity) XML [XML Signature 1.1 (W3C)](../../sources/x/xml-signature-syntax-processing-1-1_w3c_2013.md):

- A signature holds signed information (canonicalisation method, signature method, and one or more references with digests), the signature value and optional key information such as [X.509](../../glossary/x.md#x509-certificate) data.
- Each referenced object is transformed and digested; the signed information is [canonicalised](../../glossary/c.md#canonicalisation) and signed.
- Signatures can be enveloped (inside the signed document), enveloping or detached.
- SHA-256, RSA-SHA256 and ECDSA-SHA256 are required; SHA-1 is discouraged.
- The security notes stress that only what is signed is secure: transforms and canonicalisation decide what a signature covers.
- Trust in keys (certificate paths, revocation, time) is outside the specification; profiles such as XAdES add it.

## XAdES and PAdES

- XAdES adds "qualifying properties" to the XML signature [ETSI EN 319 132-1](../../sources/x/xades-baseline-signatures-en-319-132-1_etsi_2024.md):
  - signed: signing time, a digest of the signer's certificate, commitment type (such as proof of origin or approval), data format, place, signer role and policy;
  - unsigned: signature time stamp, certificate and revocation values, archive time stamps and countersignatures.
- It defines four cumulative baseline levels:
  - B-B, basic signed properties;
  - B-T, a trusted time stamp proving the signature existed at a time;
  - B-LT, all certificates and revocation data needed for validation embedded;
  - B-LTA, archive time stamps renewed over time, so validation stays possible after certificates expire or algorithms weaken.
- It warns of canonicalisation pitfalls when only part of a document tree is signed.
- PAdES profiles signatures in PDF files with the same four levels [ETSI EN 319 142-1](../../sources/p/pades-baseline-signatures-en-319-142-1_etsi_2024.md).
  - A document security store inside the PDF carries certificates and revocation data; document time stamps are added by incremental updates.
  - This fits PDF/A-3 files with an embedded XML certificate; the paper on that container was not read [Boschung et al. 2021](../../sources/p/pdfa3-dcc_boschung_2021.md).

## Validating signatures

- A European standard defines how to create and validate AdES signatures in XML, CMS or PDF form [ETSI EN 319 102-1](../../sources/s/signature-validation-procedures-en-319-102-1_etsi_2024.md):
  - signature classes run from a basic signature, valid while certificates are neither revoked nor expired, to signatures with [long-term validation](../../glossary/l.md#long-term-validation) material and archival data;
  - a validation report gives TOTAL-PASSED, TOTAL-FAILED or INDETERMINATE, with sub-indications such as revoked, expired or no proof of existence;
  - key generation, choice of algorithms and legal interpretation are out of scope.
- The German [accreditation](../../glossary/a.md#accreditation) body's five-step check of a seal is on [Accreditation in the trust chain](accreditation-in-the-trust-chain.md).

## Time stamps

- A time-stamping authority proves that a datum existed before a given time [RFC 3161](../../sources/t/time-stamp-protocol-rfc3161_adams_2001.md):
  - the requester sends only a [hash](../../glossary/h.md#hash) of the data, with an optional policy and nonce;
  - the authority returns a signed token with the same hash, a serial number, the time and optional accuracy.
  - A 2010 update lets the authority's certificate be identified with SHA-2 hashes.
- Token validity depends on the authority's certificate and algorithms over time; re-time-stamping, as in B-LTA, addresses this.
- How [evidential value](../../glossary/e.md#evidential-value) is kept over decades is on [Keeping the evidential value of archived records](../reproducibility-and-archival/evidential-value-over-time.md).

## Seals, signatures and the law

- The EU trust-services regulation, eIDAS, distinguishes the electronic seal of an organisation from the electronic signature of a person [Deutsche Akkreditierungsstelle 2024](../../sources/d/digital-accreditation-symbol_dakks_2026.md).
- The crane demonstrator notes that the legal validity of signatures depends on the jurisdiction [Mustapää et al. 2022](../../sources/s/secure-exchange-metrological-data-crane_mustapaa_2022.md).
- The thesis around it names differing national signature practice as a main obstacle and discusses a global PKI for metrology [Mustapää 2022](../../sources/m/metrology-digitalisation-iiot-thesis_mustapaa_2022.md).
- The consolidated eIDAS text and several ETSI documents (cryptographic suites, time-stamp profile, preservation services) were not read.

## Practice in certificate programmes

- Industrial trial: organisation-level XAdES seals on certificates [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md).
- Finland and Germany: XAdES signatures from an eIDAS-based signing service on measurement records in the crane demonstrator [Mustapää et al. 2022](../../sources/s/secure-exchange-metrological-data-crane_mustapaa_2022.md).
- Germany: sealed certificates carrying the [digital accreditation symbol](../../glossary/d.md#digital-accreditation-symbol) [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md).
- Brazil: Inmetro moved from paper to signed PDF during the pandemic, and now signs XML certificates in XAdES under the national PKI [Saboia L. Souza 2025](../../sources/d/dcc-ontologies-ai-agents-inmetro_saboia_2025.md).
- Mexico: a laboratory issuing about 6000 accredited reports a year built signed electronic reports, not a machine-readable format [Medrano Montoya & González de la Cruz 2022](../../sources/d/digitalizacion-certificados-calibracion_medrano_2022.md).
  - A viewer shows the signature chain, revocation status, time and place of signing and change history.
  - The risks named are forgery, duplication and fake reports.
- Czechia: two signing routes with time stamps were tried, one with PDF-tool functions and one scripted [ÚNMZ pilot (Korčák 2025)](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md).
- China: security combines DOIs, signatures with a certificate authority and registration authority, key management and an RFC 3161 time-stamp interface [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md).
- A reduced certificate on RFID tags drops the signature, leaving integrity open [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md).

## Credentials and decentralised identifiers

- The W3C data model for [verifiable credentials](../../glossary/v.md#verifiable-credential) describes tamper-evident claims in a three-party setting [VC Data Model 2.0 (W3C)](../../sources/v/verifiable-credentials-data-model-2-0_w3c_2025.md):
  - an issuer issues a credential about a subject, a holder keeps it and presents it, and a verifier checks it;
  - properties include issuer, subject, validity period, a status entry for revocation or suspension, a [schema](../../glossary/s.md#schema), and digests of linked files;
  - securing is defined in companion specifications, either embedded proofs or enveloping JOSE or COSE proofs;
  - the model does not decide whom to trust; the verifier does.
- [Decentralised identifiers](../../glossary/d.md#decentralised-identifier) let a controller prove control of an identifier without a central registry or certificate authority [DID Core (W3C)](../../sources/d/decentralized-identifiers-did-core_w3c_2022.md).
  - An identifier resolves to a document listing public keys, the purposes they may be used for (such as issuing credentials) and service endpoints.
- The reference-material document project discusses verifiable credentials for trust [Prellwitz et al. 2025](../../sources/d/digital-reference-material-document_prellwitz_2025.md).
- Ledger-based sharing of certificates is on [Using certificates automatically](automated-use-of-certificates.md).

## Gaps and open questions

- No source signs a CT volume, a CT result record or a CT reference-object certificate.
- Cryptographic suites, the time-stamp profile and preservation services were not read.
- Whether credential-based trust can carry accreditation status, as seals do, is not addressed in the record.

## See also

- [Accreditation in the trust chain](accreditation-in-the-trust-chain.md) — the accreditation symbol inside seal certificates.
- [Electronic records, signatures and data integrity](../report-formats/electronic-records-and-data-integrity.md) — rules for electronic records and signatures.
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — signatures, time stamps and ledgers for result records.
- [Keeping the evidential value of archived records](../reproducibility-and-archival/evidential-value-over-time.md) — keeping signatures verifiable for decades.

## Sources

- [Adams et al. 2001](../../sources/t/time-stamp-protocol-rfc3161_adams_2001.md) — Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP)
- [Boschung et al. 2021](../../sources/p/pdfa3-dcc_boschung_2021.md) — PDF/A-3 solution for digital calibration certificates
- [Deutsche Akkreditierungsstelle 2024](../../sources/d/digital-accreditation-symbol_dakks_2026.md) — The digital accreditation symbol — Machine-readable and technically verifiable; and FAQ on the digital accreditation symbol
- [Eastlake et al. 2013](../../sources/x/xml-signature-syntax-processing-1-1_w3c_2013.md) — XML Signature Syntax and Processing Version 1.1
- [ETSI EN 319a](../../sources/p/pades-baseline-signatures-en-319-142-1_etsi_2024.md) — ETSI EN 319 — 142-1 V1.2.1
- [ETSI EN 319b](../../sources/s/signature-validation-procedures-en-319-102-1_etsi_2024.md) — ETSI EN 319 — 102-1 V1.4.1
- [ETSI EN 319c](../../sources/x/xades-baseline-signatures-en-319-132-1_etsi_2024.md) — ETSI EN 319 — 132-1 V1.3.1
- [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md) — Design and Implementation of Digital Calibration Certificate for RFID Tag Storage
- [Korčák 2025](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md) — Závěrečná zpráva k úkolu Programu rozvoje metrologie 2025: VII/9/25 Tvorba číselníků měřidel s jejich specifikacemi MPE a MPL pro DCC a jejich zpracování na straně …
- [Medrano Montoya & González de la Cruz 2022](../../sources/d/digitalizacion-certificados-calibracion_medrano_2022.md) — Digitalización de certificados de calibración en los laboratorios de metrología ante la norma NMX-EC-17025-IMNC-2018
- [Mustapää 2022](../../sources/m/metrology-digitalisation-iiot-thesis_mustapaa_2022.md) — Digitalisation of metrology for improving trustworthiness and management of measurement data in industrial IoT systems
- [Mustapää et al. 2022](../../sources/s/secure-exchange-metrological-data-crane_mustapaa_2022.md) — Secure Exchange of Digital Metrological Data in a Smart Overhead Crane
- [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md) — Digital Calibration Certificate in an industrial application
- [Prellwitz et al. 2025](../../sources/d/digital-reference-material-document_prellwitz_2025.md) — The Digital Reference Material Document: From Paper Certificates to Interoperable Data Objects in Digital Quality Infrastructure
- [Saboia L. Souza 2025](../../sources/d/dcc-ontologies-ai-agents-inmetro_saboia_2025.md) — DCC, Ontologias e Agentes de IA. Presentation slides, Inmetro (Dimci, Metrologia para Transformação Digital), August 2025
- [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md) — DCC Use Case: Vollständig digitale Rückführungskette vom nationalen Metrologieinstitut über Kalibrierlabor in die Industrie (DCC2Ind)
- [Sporny et al. 2022](../../sources/d/decentralized-identifiers-did-core_w3c_2022.md) — Decentralized Identifiers (DIDs) v1.0: Core architecture, data model, and representations
- [Sporny et al. 2025](../../sources/v/verifiable-credentials-data-model-2-0_w3c_2025.md) — Verifiable Credentials Data Model v2.0
- [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md) — The architecture of the metrological digital certificate system based on the SI Digital Framework

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topic 4 (signing, sealing, time-stamping and trust); L2 "Signature formats", "Validation and long-term trust", "Credential and identity models"; gap list
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (signature formats; credential models); § 3.8

<!-- referenced-by:start -->
## Referenced by

- [Accreditation in the trust chain](accreditation-in-the-trust-chain.md)
- [Digital quality infrastructure](README.md)
- [Generating, validating and revising certificates](certificate-generation-validation-and-revision.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: T](../../glossary/t.md)
- [Glossary: V](../../glossary/v.md)
- [Glossary: X](../../glossary/x.md)
- [Keeping the evidential value of archived records](../reproducibility-and-archival/evidential-value-over-time.md)
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Software supply-chain attestation](../reproducibility-and-archival/supply-chain-attestation.md)
- [Topics](../README.md)
<!-- referenced-by:end -->
