[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › Accreditation in the trust chain

# Accreditation in the trust chain

On paper, an [accreditation](../../glossary/a.md#accreditation) mark printed on a certificate tells the reader that the issuer is an accredited body; a [machine-readable](../../glossary/m.md#machine-readable) certificate needs a mark that software can check.
Germany's accreditation body has issued such a mark since 2024, inside the seal certificate itself, and this page describes it, how receivers check it and what it cannot show.

## In brief

- The German [digital accreditation symbol](../../glossary/d.md#digital-accreditation-symbol) is an [electronic seal](../../glossary/e.md#electronic-seal) under the EU eIDAS regulation, issued per accredited body and per accreditation.
- Its certificate carries the accreditation number in a fixed pattern and an [object identifier](../../glossary/o.md#object-identifier) that marks it as the symbol.
- Any accredited body may seal reports and certificates in any format, PDF or XML, as [eAttestations](../../glossary/e.md#eattestation).
- A five-step check covers the signature, validity period, revocation, path to a trusted root, and the accreditation entry.
- The seal shows accreditation at the time of sealing, but not the scope of accreditation.
- A signature cannot mark a single certificate as superseded; one project added a revision database.
- Italy's accreditation body presents an eAttestation as certificate plus digital mark; no equivalent specification from other bodies was found.

## The German digital accreditation symbol

The accreditation body DAkkS describes the symbol on two web pages [Deutsche Akkreditierungsstelle 2024](../../sources/d/digital-accreditation-symbol_dakks_2026.md):

- It is an eIDAS electronic seal, issued by a qualified [trust service provider](../../glossary/t.md#trust-service-provider) after DAkkS authorises it, per accredited body and per accreditation.
- The seal certificate carries:
  - the accreditation number in a fixed machine-readable pattern, AAAAAAA-CC-XX-YYYYY-ZZ-NN, for example DAkkS00-DE-PL-12345-01-00;
  - a statement that the holder is an accredited [conformity assessment](../../glossary/c.md#conformity-assessment) body, with the ISO/IEC 17000:2020 definition of attestation;
  - a restriction of the seal to such attestations, and an object identifier that marks the seal as the digital accreditation symbol.
- The identifier is given as 1.3.6.1.4.1.59749.1; one answer in the FAQ prints it as 3.6.1.4.1.59749.1.
- Testing and calibration laboratories, inspection bodies and certification bodies may seal reports, [calibration certificates](../../glossary/c.md#calibration-certificate), [inspection reports](../../glossary/i.md#inspection-report) and certificates.
  - Formats may be PDF or XML; the only stated technical requirement is the matching signature standard, such as XAdES for XML.
  - Flexible-scope lists can be sealed too.
- A sealed eAttestation can replace a paper original; a grace period for non-critical findings ran to the end of 2025.
- DAkkS does not object to machine-readable reports but requires standardised semantic structures, such as those of professional associations, that it has assessed.
  - That assessment process is pending.
- Browsers cannot verify the seal, and readers may need trusted-list updates.

## The five-step check

The trust service practice statement defines the policy for these seals and a five-step validity check in its section 8 [DAkkS TSPS](../../sources/d/dakks-trust-service-practice-statement_dakks_2026.md):

1. Cryptographic signature check.
2. Validity period of the certificate.
3. Revocation status at the reference time, by OCSP or a revocation list ([certificate revocation](../../glossary/c.md#certificate-revocation)).
4. Certification path to the named root as [trust anchor](../../glossary/t.md#trust-anchor); the issuing authority is also on the machine-readable EU Trusted List.
5. Presence of DAkkS as admission authority and of the profession identifier with the text "DAkkS accredited [conformity](../../glossary/c.md#conformity) assessment body".

- For sealed eAttestations the reference time is the moment of sealing.
- Section 10 shows how the accreditation number is encoded in the certificate's subject serial number:
  - body short name, country code, an activity code, customer number, procedure number and digits specific to the accreditation body;
  - activity codes include K0 for a calibration laboratory, PL for a testing laboratory, IS for an [inspection body](../../glossary/i.md#inspection-body), RM for a reference-material producer and ZE for product certification.
- The scope itself is looked up in the public database of accredited bodies; it is not in the seal.

## What the seal shows and what it does not

- A valid seal at signing time implies valid accreditation at that time [Deutsche Akkreditierungsstelle 2024](../../sources/d/digital-accreditation-symbol_dakks_2026.md).
- Withdrawal of accreditation, misuse or a request leads to revocation of the seal certificate.
  - Documents sealed before revocation keep their valid verification result.
- A restriction of scope does not affect the seal, so the scope cannot be checked through it.
- A process-monitoring demonstrator uses the same identifier check and treats revocation by the accreditation body as the signal of suspended or withdrawn accreditation [Brunner et al. 2026](../../sources/a/automated-traceability-process-monitoring-dcc_brunner_2026.md).
- A German project's receiving software verified the symbol when reading a certificate [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md).
  - A pilot of the national digital quality-infrastructure initiative had tested the symbol on generic certificates.

## Superseded certificates

- A signature can be revoked only as a whole and only for the future, so it cannot mark one certificate as superseded [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md).
- The project therefore added a revision database hosted by the laboratory, described on [Generating, validating and revising certificates](certificate-generation-validation-and-revision.md).
- A Mexican laboratory's online validator checks the issuer against a list of signatories and checks the signing certificate [Medrano Montoya & González de la Cruz 2022](../../sources/d/digitalizacion-certificados-calibracion_medrano_2022.md).

## Italy and other accreditation bodies

- Italy's accreditation body presents three kinds of certificate: paper, "electronic" (a digitised paper document) and "digital" (born digital) [Manta 2024](../../sources/c/certificato-taratura-digitale_manta_2024.md).
  - Yearly volumes in Italy are shown as about 2 thousand certificates from the national institute and about 200 thousand from accredited laboratories, possibly over a million in all.
  - Problems named: manual transcription, format, long-term storage and falsification.
  - It states that an eAttestation is a certificate plus a digital accreditation mark, dated 30 March 2024.
  - The slides give no technical detail of the Italian digital mark.
- Equivalent specifications from other accreditation bodies, from the European co-operation for accreditation or from ILAC were not found.
- Accreditation of CT laboratories in general is on [Accreditation of CT laboratories](../ct-standards-and-verification/accreditation-of-ct-laboratories.md).

## Gaps and open questions

- Scope of accreditation is not machine-verifiable through the seal.
- Whether a CT measurement is within a laboratory's accredited scope cannot be read from a sealed certificate.
- No digital mark specification outside Germany was read.

## See also

- [Signatures, seals and time stamps for quality documents](signatures-seals-and-time-stamps.md) — the seal and signature formats underneath.
- [Using certificates automatically](automated-use-of-certificates.md) — a receiver that runs the five-step check.
- [Traceability and the calibration hierarchy](../uncertainty-and-conformity/traceability-and-calibration-hierarchy.md) — the role of accredited laboratories in the traceability chain.
- [Electronic records, signatures and data integrity](../report-formats/electronic-records-and-data-integrity.md) — seals and signatures in report rules.

## Sources

- [Brunner et al. 2026](../../sources/a/automated-traceability-process-monitoring-dcc_brunner_2026.md) — Towards fully automated metrological traceability in process monitoring: a demonstrator approach highlighting the benefits of Digital Calibration Certificates (DCCs)
- [Deutsche Akkreditierungsstelle 2024](../../sources/d/digital-accreditation-symbol_dakks_2026.md) — The digital accreditation symbol — Machine-readable and technically verifiable; and FAQ on the digital accreditation symbol
- [Kuch et al. 2026](../../sources/d/dakks-trust-service-practice-statement_dakks_2026.md) — Trust Service Practice Statement (TSPS) of DAkkS — Policy for attribute confirmations in seal certificates entailing the digital accreditation symbol
- [Manta 2024](../../sources/c/certificato-taratura-digitale_manta_2024.md) — Il Certificato di Taratura Digitale
- [Medrano Montoya & González de la Cruz 2022](../../sources/d/digitalizacion-certificados-calibracion_medrano_2022.md) — Digitalización de certificados de calibración en los laboratorios de metrología ante la norma NMX-EC-17025-IMNC-2018
- [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md) — DCC Use Case: Vollständig digitale Rückführungskette vom nationalen Metrologieinstitut über Kalibrierlabor in die Industrie (DCC2Ind)

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topics 4 and 9 (accreditation in the trust chain); language-sweep additions; gap list
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (accreditation in the trust chain)

<!-- referenced-by:start -->
## Referenced by

- [Digital quality infrastructure](README.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: O](../../glossary/o.md)
- [Glossary: T](../../glossary/t.md)
- [Identifiers for instruments, artefacts and documents](identifiers-for-instruments-and-documents.md)
- [Known inconsistencies in the research record](../../about/record-inconsistencies.md)
- [National programmes for digital certificates](national-digital-certificate-programmes.md)
- [Signatures, seals and time stamps for quality documents](signatures-seals-and-time-stamps.md)
- [The digital calibration certificate: concept and structure](dcc-concept-and-structure.md)
- [Using certificates automatically](automated-use-of-certificates.md)
<!-- referenced-by:end -->
