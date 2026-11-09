pass-state: seed complete 2026-11-09
progress: seed pass finished (resumed once after an API-limit pause). 36 entries in sources.md (3 of them not-read because blocked), 8 items excluded (use-restriction), 0 supplanted.
Next pass (snowball) leads are listed under "Gaps and open questions".

# P0-12 Digital quality infrastructure

## L3 area overview

Scope: machine-readable certificates and quality documents (DCC, DRMD, D-CoC), the digital SI (D-SI, SI Reference Point, units), how these documents are signed, sealed and time-stamped,
Asset Administration Shell (AAS) quality submodels and digital product passports, persistent identifiers that link parts, instruments and results, and machine-readable standards (SMART).
Entries held by other areas are cross-referenced, not repeated (see the header of sources.md).

### Topics and coverage

1. DCC structure and practice.
   Covered: the founding four-layer concept, NMI case studies, versioning and diffs, XSD + Schematron validation, an automated end-user demonstrator, and DKD good-practice reports
   (including the first dimensional one, for gauge blocks).
   Schema and D-SI details stay in P0-05 (dcc-xsd_ptb_2024, dsi-guide_hutzschenreuter_2020).
2. Harmonisation of certificate content across the ISO/IEC 17000 family: DKD-E 0-2 lists administrative fields and their cardinality; refType thesaurus; IDTA 02065 (P0-05).
3. Digital SI and units: CGPM 2022 Res. 2 and 2026 Res. 3 (P0-11), SI Reference Point v1.0.0 (knowledge graphs, URIs, API/SPARQL), Semantic SI ontology (OWL counterpart of D-SI),
   M-Layer (aspects / quantity kinds), non-SI units in a digital SI, governance (JSI).
4. Signing, sealing, time-stamping and trust: XML-DSig 1.1, XAdES baseline levels B-B/B-T/B-LT/B-LTA, AdES validation procedures (TOTAL-PASSED / TOTAL-FAILED / INDETERMINATE), PAdES with a DSS store
   (PDF/A-3 DCC containers), RFC 3161 time-stamps, VC 2.0 and DIDs as an alternative trust model.
   In practice: XAdES seals on DCCs (P0-05 Nummiluikki; Mustapää 2022), validating the accreditation status through an OID in the seal certificate (Brunner 2026).
5. Reference-material and conformity documents: NIST digital RM certificates; DRMD (P0-05); D-CoC (P0-05 project page; specification blocked on CIRCABC).
6. AAS and DPP: AAS metamodel v3.2 (identifiers, type and instance assets, submodel elements, a DPP annex), IDTA 02099-1 DPP metadata, EN 18219 and EN 18223 (scope only),
   the StandICT DPP standards landscape. The quality submodels themselves are in P0-05 (IDTA 02049, 02032, 02065); only Part 1 of IDTA 02065 exists so far.
7. Persistent identifiers: IEC 61406-1 identification link (scope only), PIDINST for instrument instances, AAS globalAssetId and specificAssetId, EN 18219 granularity (model / batch / item),
   M-Layer aspect PIDs, SIRP unit URIs, DIDs; STEP/QIF UUID practice is in P0-03.
8. Machine-readable standards: SMART / IDiS utility model levels 0–5, extracting requirements from standard text, and the QI-wide maturity view (Eichstädt 2022).

### Terminology (with original-language terms)

- DCC = Digital Calibration Certificate (de: digitaler Kalibrierschein); DRMD = Digital Reference Material Document; DRMC (NIST) = digital reference material certificate;
  D-CoC = Digital Certificate of Conformity; DQD = digital quality document (IDTA).
- D-SI = Digital System of Units (si:real, si:expandedMU, si:measurementUncertaintyUnivariate); SIS = Semantic SI ontology; SIRP = SI Reference Point; FORUM-MD = CIPM Forum on Metrology and Digitalization.
- refType = semantic tag attribute from the DKD thesaurus (e.g. length_centralLength, basic_metrologicallyTraceableToSI); GP DCC = good-practice DCC (de: Expertenbericht DKD-E).
- XAdES, PAdES, CAdES = AdES formats; B-B/B-T/B-LT/B-LTA = baseline levels; LTV = long-term validation; electronic seal (eIDAS, organisation) vs electronic signature (person);
  TSA = time-stamping authority; digital accreditation symbol (de: digitales Akkreditierungssymbol).
- AAS = Asset Administration Shell (de: Verwaltungsschale); SMT = submodel template; globalAssetId; IL = Identification Link (IEC 61406); DPP = digital product passport (de: digitaler Produktpass).
- SMART standards = Standards Machine Applicable, Readable and Transferable; IDiS = Initiative Digitale Standards; NISO-STS.

### Gaps and open questions (for later passes)

- No source connects DCCs, or any machine-readable certificate, to CT reference objects or to CT measurement results.
  Dimensional DCCs found: gauge blocks (DKD-E 4-3); two blocked (Janzen 2024 for CMM applications; Lin 2023 for a CMM hole plate).
- The D-SI loses numeric resolution (trailing zeros); the paper on this (Volinsky 2026, Metrologia) is blocked.
- The D-CoC specification is unread (CIRCABC needs login or JavaScript). Later IDTA 02065 parts (testing, verification, conformity assessment) are not published.
- Not read in this pass: the eIDAS consolidated text and the ESPR (EUR-Lex bot wall); ETSI TS 119 312 (cryptographic suites), EN 319 422 (time-stamp profile), TS 119 511/512 (preservation).
- Not yet searched: GS1 Digital Link (skipped because its IP-policy terms need checking before reading), ISO/IEC 15459, IEC 61406-2, IDTA 02004 Handover Documentation, AASX package (IDTA-01005),
  DCC ontology repository, DKD refType vocabulary, DAkkS digital accreditation symbol specification, ILAC position on digital certificates, OIML-CS digital certificates,
  NIST digital calibration reports (TC6-2022-039, TC8-2023-02), QI-Digital outputs.
- Open question: which certificate type, if any, would carry an FAI or inspection report (DCC = calibration; D-CoC = product certification; IDTA 02049 / QIF = results).
  This is recorded as a question, not a conclusion.
- Not yet covered: language sweep in German (DKD reports, tm – Technisches Messen, PTB-Mitteilungen; note that most PTB-Mitteilungen and DCC-conference items carry personal-use terms),
  Chinese (NIM SI digital framework poster) and Spanish (INM Colombia SI digital framework use case).

### Saturation

Not saturated (seed pass only).
Evidence: the last saturation-check queries (3 queries, 45 hits) gave about 3 new relevant items (~7 %), but snowballing has not started and several primary documents are blocked.
Estimate: DCC and digital SI sub-topics are near saturation for seed-level sources; signing, PIDs and DPP are covered only at specification level.

## L2 topic digests

- DCC concept and structure: dcc-universal-structure_wiedenhoefer_2019; P0-05 dcc-xsd_ptb_2024, dcc-end-to-end-quality-infrastructure_hackel_2023 (blocked in P0-05).
- DCC practice and case studies: dcc-generation-use-case-study_smith_2024 (NPL, spreadsheets to template, asset management); automated-traceability-process-monitoring-dcc_brunner_2026 (automated receipt);
  metrology-digitalisation-iiot-thesis_mustapaa_2022 and secure-exchange-metrological-data-crane_mustapaa_2022 (IIoT, signatures, ledger); P0-05 dcc-industrial-application_nummiluikki_2023;
  gemimeg-ii-metrology-digital_engel_2023 (blocked).
- DCC harmonisation and good practice: machine-readable-certificates-iso17000_krah_2024 (administrative core); dcc-gauge-blocks-dkd-e-4-3_bartl_2024 (dimensional GP, refTypes, id/refId);
  dcc-coordinate-metrology_janzen_2024 and cmm-hole-plate-dcc_lin_2023 (both blocked).
- DCC lifecycle, validation and provenance: dcc-xml-validation-methods_soylevoktem_2023 (XSD + Schematron); dcc-modifications-tracking-viewing_galpin_2023 (temporal versioning);
  Brunner 2026 (schema discovery, seal and accreditation checks).
- Digital SI and units: cgpm-2022-resolution2-digital-transformation_bipm_2022 -> P0-11 cgpm-2026-resolution3; si-reference-point_bipm_2026; semantic-si-ontology_jordan_2025;
  metrology-information-layer_kuster_2023; non-si-units-digital-system_valdes_2024; joint-statement-intent-digital-transformation_bipm_2025; P0-05 dsi-guide_hutzschenreuter_2020.
- Signature formats: xml-signature-syntax-processing-1-1_w3c_2013 -> xades-baseline-signatures-en-319-132-1_etsi_2024; pades-baseline-signatures-en-319-142-1_etsi_2024 (PDF containers; see P0-05 pdfa3-dcc_boschung_2021).
- Validation and long-term trust: signature-validation-procedures-en-319-102-1_etsi_2024; time-stamp-protocol-rfc3161_adams_2001; Brunner 2026 (revocation as accreditation signal);
  P0-11 oais/archival entries; P0-05 cfr21-part11.
- Credential and identity models: verifiable-credentials-data-model-2-0_w3c_2025; decentralized-identifiers-did-core_w3c_2022; P0-05 DRMD paper (discusses VCs).
- Reference-material and conformity certificates: digital-nist-reference-materials_diniscamara_2023; P0-05 digital-reference-material-document_prellwitz_2025, digital-certificate-of-conformity_ptb_2026.
- AAS and DPP: aas-metamodel-idta-01001_idta_2026; idta-02099-1-digital-product-passport_idta_2026; en-18219-dpp-unique-identifiers_cen_2026; en-18223-dpp-system-interoperability_cen_2026;
  dpp-standards-landscape_walshe_2023; P0-05 idta-02049, idta-02032, idta-02065; P0-04 diconde-asset-administration-shell_leinenbach_2026.
- Persistent identifiers: iec-61406-1-identification-link_iec_2022; persistent-identification-instruments_stocker_2020; AAS identifiers (aas-metamodel); EN 18219; SIRP URIs; M-Layer aspect PIDs;
  P0-03 rp-cross-domain-exchange-downstream_caxif_2026 (STEP/QIF UUIDs); P0-11 swhid / FAIR entries.
- Machine-readable standards: digitizing-standardization-scenarios-idis_din-dke_2021; requirements-extraction-industrial-standards_deribaupierre_2021; quality-infrastructure-digital-age_eichstaedt_2022.
