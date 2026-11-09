# P0-05 — Output and report formats — digest

pass-state: snowball in-progress since 2026-11-09 (p0-05-snowball-agent)
progress: 2026-11-09 19 new entries so far (ECSS x3, EN 15085-5, 10 CFR 50 App B, NQA-1, IOGP, API Q1, IPC + ISO/ASTM designation stubs, AM-CDM x2, QIF 0.92 guide, Rios 2020, ISO 10303-235, Roth x2, Riano, ISO 3452-1) + ISO 15708-3 update. Remaining: QIF repo versions, IAQG/SCMH, JIS Q 9102, VDA 5/AQDEF alternatives, SPC (ISO 22514), DCC leads to P0-12, forward cites of DSI/17025 crosswalk.

## L3 area overview

Scope covered in the seed pass: human-readable FAI/approval report forms, machine-readable inspection-results and
statistics formats, calibration/test/inspection report content rules, digital certificates, record and e-signature rules,
and adjacent-industry results formats.

Topics and coverage (slugs in sources.md unless another area is named):
- Aerospace FAI report content: IAQG 9102 Forms 1–3 with field rules (as9102-forms_iaqg_2020);
  the AS9102C and EN 9102 standards themselves are in P0-01; Chinese defence/aviation counterparts
  (gjb-908-first-article-qualification_cmc_1990, hb-9102-aviation-fai_cac_2008), both PW and unread.
- Automotive approval reports: VDA 2 PPF (vda2-ppf_vda_2026); AIAG PPAP with PSW and dimensional results is in P0-01
  (ppap-4th-edition_aiag_2006).
- GD&T measurement data reporting: ASME Y14.45-2021 (asme-y14-45-measurement-data-reporting_asme_2021), PW.
- Machine-readable dimensional results: QIF 3.0 Results/Statistics schemas (qif3-results-statistics-schema_dmsc_2018, BSL-1.0);
  QIF history and predecessors (qif-integrating-metrology_zhao_2012, metrology-interoperability-demo_rippey_2005,
  dml-d23_aiag_2009); STEP AP219 (iso-10303-219_iso_2007); DMIS output (dmis-5-3_dmsc_2016);
  QIF in digital-thread and data-management research (qif-technology-survey_michaloski_2016,
  knowledge-graph-as-inspected_kwon_2020, qif-3d-measurement-metadata_geiger_2026).
- Lab/inspection report content: ISO/IEC 17025 clause 7.8 (iso-iec-17025_iso_2017, iso17025-78-crosswalk_nist_2018);
  ISO/IEC 17020 and ILAC P15 (iso-iec-17020_iso_2012, ilac-p15-iso17020-application_ilac_2020);
  statements of conformity (statements-conformity-laboratories_cop_2023); ILAC P14 and G8 are in P0-06.
- Digital certificates: PTB DCC schema (dcc-xsd_ptb_2024, LGPL-3.0), D-SI (dsi-guide_hutzschenreuter_2020, CC-BY-4.0),
  DCC field trial (dcc-industrial-application_nummiluikki_2023), digital reference-material document
  (digital-reference-material-document_prellwitz_2025), digital certificate of conformity (digital-certificate-of-conformity_ptb_2026);
  two DCC papers blocked (BW).
- Asset Administration Shell submodels: quality control for machining, steel inspection documents, digital quality documents
  (idta-02049-..., idta-02032-..., idta-02065-..., all CC-BY-4.0).
- Material certificates: EN 10204 types, EN 10168 content (both PW).
- Records and e-signatures: ISO 10012:2026 (PW); 21 CFR Part 11 (cfr21-part11-electronic-records_fda_2026, PD);
  21 CFR 820 QMSR is in P0-01.
- Defence report outline: DI-NDTI-80809B test/inspection report DID (test-inspection-report-did_dod_1997, PD).
- CT/NDT report clause: ISO 15708-3:2025 (PW; report clause not seen).
- SPC exchange: the AQDEF specification is vendor-issued and excluded (§ 4.3); two related papers recorded as blocked.
- Electronics test results: IEEE 1636.1 / IEC 61636-1 (PW).

Gaps (not yet covered or only as PW stubs):
- Text of AS9102C changes vs the 2020 forms; JIS Q 9102 forms; IAQG SCMH FAI guidance (iaqg.org is BW).
- PPAP dimensional-results and PSW form field list from a free source; VDA 2 forms (copy-protected download excluded).
- QIF 3.0 specification PDF parts for Results/Statistics (free after registration: RW); QIF 4.0 status.
- DMIS output-file syntax (DMIS 5.3 is RW).
- CT-specific reporting requirements (VDI/VDE 2630 series, ASTM E1570 report section, ISO 15708 report clauses) — overlap with P0-07.
- CMM report conventions: no standard or open literature found beyond ASME Y14.45; VDI/VDE 2617 only tables of contents.
- SPC exchange formats other than AQDEF; ISO 22514 reporting of capability indices (likely P0-06).
- Other industries with equal weight not yet searched: rail (ISO/TS 22163 FAI forms), nuclear (records under quality codes),
  oil and gas (API Q1 / inspection reports), space (ECSS, NASA), electronics assembly (IPC), castings/forgings NDT reports
  (ISO 17636, ISO 10675 report clauses), additive manufacturing build reports (ISO/ASTM 52900 family).
- Digital signatures and long-term archival formats for reports (PDF/A, XAdES) — partly P0-11.
- EA-4/02 M:2022 reporting of uncertainty (check P0-06 first).

Open questions (documented, not answered):
- How the QIF combinedUncertainty attribute relates to a coverage factor or probability (not stated in the schema text read);
  D-SI carries coverage factor/probability explicitly.
- Which fields of AS9102 Form 3, ASME Y14.45 methods A/B/C, QIF Results and DCC overlap or conflict (to be mapped in analysis).
- Whether DI-NDTI-80809B has a later revision and whether a first-article DID exists (ASSIST not queried).

Saturation: not saturated. Of the last ten distinct queries/steps, about four returned nothing new
(VDI/VDE 2617, FAI report automation, CMM report generation, Q-DAS format search) and six returned new relevant items
(QIF OpenAlex sweep, ASME Y14.45, IDTA submodels, digital material certificates, IEEE 1636.1, conformity statements).
Estimate: roughly 40 % of the seed-level space covered.

Terminology (original-language terms collected):
- de: Produktionsprozess- und Produktfreigabe (PPF), Erstmusterprüfbericht, Deckblatt, Messprotokoll, Prüfbericht,
  Prüfprozesseignung, Einspeicherung und Verarbeitung in elektronischen Systemen (copyright notice phrase).
- zh: 首件鉴定 (first article qualification), 首件检验 (first article inspection), 首件鉴定检验报告 (FAI inspection report),
  首件鉴定目录 (FAI item list), 首件生产过程原始记录 (first-piece production process original records), 审查报告 (review report).
- en: FAIR, PSW, ballooned drawing, characteristic designator, DPD, CMC, DCC, D-SI, DRMD, D-CoC, DQD, AAS, SMC, QPId, DML, AP219,
  DID, CDRL, statement of conformity, guarded acceptance, digital seal.

## L2 topic digests

### Human-readable FAI and approval reports
- Aerospace FAIR structure (part accountability / materials-processes-tests / characteristic accountability): as9102-forms_iaqg_2020;
  standards in P0-01 (as9102c-first-article-inspection_sae_2023, en-9102-2024-first-article-inspection_asdstan_2024).
  Form 3 instructions cover units, grouping of repeated characteristics, attaching automated-inspection reports,
  showing actual positional values, and electronic signatures.
- Chinese equivalents: gjb-908-first-article-qualification_cmc_1990 (record set named), hb-9102-aviation-fai_cac_2008.
- Automotive: vda2-ppf_vda_2026; ppap-4th-edition_aiag_2006 (P0-01).
- Government contract test/inspection report outline: test-inspection-report-did_dod_1997.
- GD&T actual-value reporting methods: asme-y14-45-measurement-data-reporting_asme_2021.

### Machine-readable inspection results and statistics
- Current open schema: qif3-results-statistics-schema_dmsc_2018 (results per actual component, traceability block,
  status enum, combinedUncertainty/meanError; statistics studies incl. first-article, capability, GR&R).
- Lineage: DML (dml-d23_aiag_2009, metrology-interoperability-demo_rippey_2005) -> QMResults (qif-integrating-metrology_zhao_2012) -> QIF 3.0;
  parallel STEP AP219 (iso-10303-219_iso_2007); DMIS output (dmis-5-3_dmsc_2016).
- Use in digital thread and data management: qif-technology-survey_michaloski_2016, knowledge-graph-as-inspected_kwon_2020,
  qif-3d-measurement-metadata_geiger_2026 (notes point-cloud/mesh formats carry no process metadata).
- AAS alternative for machining QC data: idta-02049-quality-control-machining_idta_2025.
- Adjacent: electronics automatic test results ieee-1636-1-simica-test-results_ieee_2018.

### Report content rules for labs and inspection bodies
- Calibration/test reports: iso-iec-17025_iso_2017; item list in iso17025-78-crosswalk_nist_2018.
- Uncertainty statement on certificates (y ± U, k and coverage probability, at most two significant digits): policy-uncertainty-calibration_ilac_2020 (P0-06).
- Conformity statements and decision rules: statements-conformity-laboratories_cop_2023; decision-rules-statements-conformity_ilac_2019 (P0-06).
- Inspection bodies: iso-iec-17020_iso_2012; ilac-p15-iso17020-application_ilac_2020 (new-technology note: state use of new inspection technology in reports where relevant).
- Measurement management records: iso-10012_iso_2026.

### Digital certificates and quality documents
- Calibration: dcc-xsd_ptb_2024 (rings: administrative data, results, comment, document, signature; conformity enum incl. conditional pass/fail);
  quantities: dsi-guide_hutzschenreuter_2020 (expandedUnc, coverageInterval, covariance/hyper-ellipsoid for vectors).
- Field experience: dcc-industrial-application_nummiluikki_2023 (schema-valid but structurally different DCCs failed import; good-practice subschemas needed).
- Containers: pdfa3-dcc_boschung_2021 (BW, PDF/A-3 embedding).
- Other certificate types: digital-reference-material-document_prellwitz_2025, digital-certificate-of-conformity_ptb_2026,
  idta-02065-digital-quality-documents_idta_2026, idta-02032-inspection-documents-steel_idta_2025.
- Overview (blocked): dcc-end-to-end-quality-infrastructure_hackel_2023.

### Material certificates
- en-10204_cen_2004 (types 2.1/2.2/3.1/3.2), en-10168_cen_2004 (content), machine-readable form idta-02032-inspection-documents-steel_idta_2025.

### Electronic records and signatures
- cfr21-part11-electronic-records_fda_2026 (audit trails, signature manifestation and linking); XAdES digital seals in dcc-industrial-application_nummiluikki_2023;
  XML-DSig in dcc-xsd_ptb_2024 and digital-reference-material-document_prellwitz_2025.

### SPC data exchange
- AQDEF: specification excluded as vendor-issued (excluded.md); measurement-devices-same-language_radeck_2017 (BW),
  suitable-measurement-processes-valid-information_dietrich_2019 (PW); QIF Statistics is the open schema covering SPC/capability studies.

### CT and NDT
- iso-15708-3_iso_2025 (procedure standard; report clause unseen). Further CT report requirements expected in P0-07 sources.
