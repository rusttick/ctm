pass-state: language-sweep complete 2026-11-11 (sa-P0-12-lang)
progress: language sweep finished: 20 new entries (56 in sources.md; 4 Japanese entries are landing-page-only), 1 excluded (ip-restricted), several blocked (see log). Languages covered: ja, zh, de, es, pt, it, cs, tr (paper in English), ru/ko/fr/pl/uk searched with no new sources. Earlier: seed complete 2026-11-09. Next pass: snowball (English), gap fill.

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
9. Added by the language sweep (2026-11-11):
   - DKD good-practice DCCs beyond gauge blocks (resistors, temperature/humidity, pressure/vacuum) and the live refType vocabulary; the pressure report and the vocabulary show
     machine-readable conformity statements (decision rule, tolerance vs acceptance limits, per-point pass/fail, probability of false accept/reject, TUR).
   - Accreditation in the trust chain: the DAkkS digital accreditation symbol (eIDAS seal with an OID and an accreditation-number pattern; TSPS five-step check); Italian "eAttestation = DCC + digital mark";
     revision/recall checking via a laboratory-hosted database because signatures cannot mark a certificate as superseded (DCC2Ind).
   - National DCC programmes: China NIM (three-layer SI-core / service / application architecture; DTR, DVC, DRMC types; DCC on RFID tags; OMT ontology), Japan AIST (2023 special issue; not read),
     Brazil Inmetro (XAdES under ICP-Brasil, quantity ontology), Colombia INM (R/Shiny MIMS, DCRM), Czech ÚNMZ pilot (DCR/DCA ordering, MPE/MPL catalogues, instrument identifier with ISO/IEC 7064 check),
     Mexico (signed-PDF report workflow), Türkiye (blockchain sharing concept).

### Terminology (with original-language terms)

- DCC = Digital Calibration Certificate (de: digitaler Kalibrierschein); DRMD = Digital Reference Material Document; DRMC (NIST) = digital reference material certificate;
  D-CoC = Digital Certificate of Conformity; DQD = digital quality document (IDTA).
- D-SI = Digital System of Units (si:real, si:expandedMU, si:measurementUncertaintyUnivariate); SIS = Semantic SI ontology; SIRP = SI Reference Point; FORUM-MD = CIPM Forum on Metrology and Digitalization.
- refType = semantic tag attribute from the DKD thesaurus (e.g. length_centralLength, basic_metrologicallyTraceableToSI); GP DCC = good-practice DCC (de: Expertenbericht DKD-E).
- XAdES, PAdES, CAdES = AdES formats; B-B/B-T/B-LT/B-LTA = baseline levels; LTV = long-term validation; electronic seal (eIDAS, organisation) vs electronic signature (person);
  TSA = time-stamping authority; digital accreditation symbol (de: digitales Akkreditierungssymbol).
- AAS = Asset Administration Shell (de: Verwaltungsschale); SMT = submodel template; globalAssetId; IL = Identification Link (IEC 61406); DPP = digital product passport (de: digitaler Produktpass).
- SMART standards = Standards Machine Applicable, Readable and Transferable; IDiS = Initiative Digitale Standards; NISO-STS.
- Language-sweep terms (2026-11-11):
  de: Expertenbericht DKD-E; Messgröße / Measurand-basiertes Strukturkonzept; Taxonomie-Pfad; "lokal vor global"; Konformitätsaussage; Entscheidungsregel; Toleranzgrenze / Akzeptanzgrenze;
      digitales Akkreditierungssymbol; elektronisches Siegel; eAttestation; Revisionsvalidierung; Rückführungskette; Skala vs Einheit (ITS-90, T90).
  ja: デジタル校正証明書 (digital calibration certificate); 遠隔校正 (remote calibration); 国際単位系のデジタル表現 (digital SI); 量・単位・尺度; 独立可用性 (independence availability);
      計測データのパスポート (measurement-data passport); データ認証 (data certification).
  zh: 数字国际单位制 (D-SI); 数字校准证书 (DCC); 元数据模型; 奖牌系统 (medal system); 测量不确定度; 非SI单位量（混合量）; 计量数字证书 (metrological digital certificate, used in searches).
  ru: цифровой сертификат калибровки; машиночитаемый; регулируемые административные данные; расширенная неопределенность; коэффициент охвата.
  es: certificado de calibración digital; informe digital; firma digital; validación de certificados; cadena de emisión; informes apócrifos.
  pt: certificado digital de calibração; legível / interpretável por máquina; assinatura digital ICP-Brasil; ontologia.
  it: certificato di taratura digitale; marchio di accreditamento digitale; cartaceo / elettronico / digitale.
  cs: digitální kalibrační list; DCR / DCA; digitální zkušební protokol (DTR); číselník měřidel; identifikátor měřidla; pravidlo prohlášení o shodě.
  ko: 디지털 교정성적서; 시험성적서. tr: dijital kalibrasyon sertifikası. pl: cyfrowe świadectwo wzorcowania. fr: certificat d'étalonnage numérique.
- New acronyms: DTR (digital test report), DVC (digital verification certificate), DRMC / DCRM (digital reference-material certificate), DCR / DCA (digital calibration request / answer),
  OMT (Ontology for Measurement Terminology), MIMS (metrological information management system), TSPS (trust service practice statement), FAIR+T.

### Gaps and open questions (for later passes)

- No source connects DCCs, or any machine-readable certificate, to CT reference objects or to CT measurement results.
  Dimensional DCCs found: gauge blocks (DKD-E 4-3); two blocked (Janzen 2024 for CMM applications; Lin 2023 for a CMM hole plate).
- The D-SI loses numeric resolution (trailing zeros); the paper on this (Volinsky 2026, Metrologia) is blocked.
- The D-CoC specification is unread (CIRCABC needs login or JavaScript). Later IDTA 02065 parts (testing, verification, conformity assessment) are not published.
- Not read in this pass: the eIDAS consolidated text and the ESPR (EUR-Lex bot wall); ETSI TS 119 312 (cryptographic suites), EN 319 422 (time-stamp profile), TS 119 511/512 (preservation).
- Not yet searched: GS1 Digital Link (skipped because its IP-policy terms need checking before reading), ISO/IEC 15459, IEC 61406-2, IDTA 02004 Handover Documentation, AASX package (IDTA-01005),
  DCC ontology repository, DKD refType vocabulary, DAkkS digital accreditation symbol specification, ILAC position on digital certificates, OIML-CS digital certificates,
  NIST digital calibration reports (TC6-2022-039, TC8-2023-02), QI-Digital outputs.
- After the language sweep (2026-11-11):
  - DKD-E 0-3 (general DCC conventions, cited by all 2026 DKD-E reports) was not found on OAR, OpenAlex or the PTB list; probably unpublished.
  - The DKD length refType namespace covers gauge blocks only; no refTypes or GP DCC for form, position, coordinate or CT measurands were found in any language.
  - The DAkkS TSPS is read; equivalent specifications from other accreditation bodies (ACCREDIA mark, EA, ILAC) were not found.
  - Blocked: J-STAGE PDFs of the 2023 計測と制御 special issue (robots), NIM and INM Colombia Measurement: Sensors papers (ScienceDirect), Takatsuji 2019 (PW), Inmetro NIT-DMTIC-009/010 (404),
    Russian VNIIFTRI journal site (unreachable), a Lviv Polytechnic paper (AI reservation in robots.txt).
  - Several projects report that commercial instrument-management databases cannot yet hold DCC data (ÚNMZ pilot) and that accredited certificates differ in content (points, parameters), which limits machine use.
- Open question: which certificate type, if any, would carry an FAI or inspection report (DCC = calibration; D-CoC = product certification; IDTA 02049 / QIF = results).
  This is recorded as a question, not a conclusion.
- Language sweep done 2026-11-11 (see topic 9 and the log); tm – Technisches Messen papers stay blocked (De Gruyter WAF); teme-2026-0008 digital test report for AM parts is in P0-05.

### Saturation

Not saturated (seed and language-sweep passes done; English snowball not started).
Language sweep evidence (2026-11-11): of the last ten distinct queries (ko x2, fr, OpenAlex multi-language, pl, EA, uk, it, cs, tr follow-up) three gave one new source each and seven gave none (~30 % yield, falling);
German DKD material and Chinese NIM material are the richest non-English strands; ru, ko, fr, pl, uk gave nothing new.
Earlier seed evidence:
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
- Language-sweep additions (2026-11-11):
  GP DCC reports and vocabulary: dcc-standard-resistors-dkd-e-1-1_schuur_2026 (measurand taxonomy); dcc-temperature-humidity-dkd-e-5-3_bunger_2026 (scales, ordering, time stamps);
  dcc-pressure-vacuum-dkd-e-6-1_bernien_2026 (UUID, self-contained results, conformity block); dkd-reftype-vocabulary-tematres_dkd_2026.
  Accreditation and trust: digital-accreditation-symbol_dakks_2026 -> dakks-trust-service-practice-statement_dakks_2026; certificato-taratura-digitale_manta_2024 (it);
  dcc-traceability-chain-industry-dcc2ind_schoenhals_2026 (revision database); digitalizacion-certificados-calibracion_medrano_2022 (signed PDF reports, es).
  National programmes: metrological-digital-certificate-architecture_xiong_2025, dcc-rfid-tag-storage_kan_2024, dcc-measurement-terminology-ontology_wang_2024 (zh/NIM);
  metrology-dx-thinking_takatsuji_2023, digital-si-representation-quantities-units_hosaka_2023, dcc-in-metrology-sice_krah_2023, measurement-data-independence-availability_fujimoto_2023 (ja, not read);
  dcc-ontologies-ai-agents-inmetro_saboia_2025 (pt); metrological-information-management-system-r-shiny_paredes_2025 (es/Colombia);
  digitalni-kalibracni-list-prm-vii-9-25_unmz_2025 (cs; DCR/DCA, MPE/MPL, instrument IDs); dcc-dtr-sharing-metrology-network_danaci_2024 (tr; blockchain).
  Semantics: dcc-measurement-terminology-ontology_wang_2024 and semantic-si-ontology_jordan_2025 address the same gap from the measurement-result and the unit side.
  Persistent identifiers: UUID as DCC identifier (DKD-E 6-1); instrument identifier proposal with ISO/IEC 7064 check (ÚNMZ); accreditation-number pattern in seal certificates (DAkkS TSPS).
- Machine-readable standards: digitizing-standardization-scenarios-idis_din-dke_2021; requirements-extraction-industrial-standards_deribaupierre_2021; quality-infrastructure-digital-age_eichstaedt_2022.
