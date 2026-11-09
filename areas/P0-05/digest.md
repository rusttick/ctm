# P0-05 — Output and report formats — digest

pass-state: snowball complete 2026-11-09
progress: snowball pass finished: 22 new entries (12 read, 10 blocked stubs), 1 update (ISO 15708-3), 1 supplanted (NIST AMS 500-1), 0 excluded.

## L3 area overview

Passes: seed complete 2026-11-08 (38 entries); snowball complete 2026-11-09 (22 new entries, 1 update, 1 supplanted; 60 entries in total).
Scope covered: human-readable FAI/approval report forms, sector report and record clauses (space, rail, nuclear, oil and gas, NDT, additive),
machine-readable inspection-results and statistics formats and their lineage, calibration/test/inspection report content rules,
record and e-signature rules, adjacent-industry results formats.
Digital certificates (DCC, D-SI, DRMD, D-CoC, AAS quality submodels, XML signing) moved to P0-12 on 2026-11-09; the seed entries stay here, new leads are listed below.

Topics and coverage (slugs in sources.md unless another area is named):
- Aerospace FAI report content: IAQG 9102 Forms 1–3 (as9102-forms_iaqg_2020); AS9102C/EN 9102 in P0-01;
  Chinese counterparts gjb-908-first-article-qualification_cmc_1990, hb-9102-aviation-fai_cac_2008 (PW).
- Automotive approval reports: vda2-ppf_vda_2026; PPAP in P0-01 (ppap-4th-edition_aiag_2006).
- Space document requirements definitions (free texts): verification/test/inspection report DRDs (ecss-e-st-10-02c-rev1-verification_ecss_2018),
  NDT report DRD (ecss-q-st-70-15c-non-destructive-testing_ecss_2021), AM production and verification report DRDs (ecss-q-st-70-80c-metallic-pbf-space_ecss_2021);
  EIDP and CoC DRDs sit in ECSS-Q-ST-20C (P0-01 entry ecss-q-st-20c-rev2-quality-assurance_ecss_2018, Annexes B, D, F, G).
- Rail: FAI and FAI-documentation clauses for welded components (en-15085-5-railway-welding-inspection-documentation_cen_2023, PW); ISO 22163 in P0-01.
- Nuclear: minimum content of inspection and test records (cfr10-part50-appb-qa-criteria_nrc_2026, PD); asme-nqa-1-nuclear-qa_asme_2024 (PW).
- Oil and gas: iogp-jip33-quality-requirements-specifications_iogp_2022 (RW: ITP and information requirements), api-spec-q1-oil-gas-qms_api_2023 (PW).
- Electronics: ipc-electronics-data-exchange-traceability-standards_ipc (designation only, human-read only); ieee-1636-1-simica-test-results_ieee_2018.
- NDT report clauses: ISO 15708-3 clause 5.4 "Records and reports" located (iso-15708-3_iso_2025, PW); ISO 3452-1 clause 9 and Annex C test-report example
  (iso-3452-1-penetrant-testing-general_iso_2021, PW); weld/casting RT report clauses sit in P0-08/P0-10 standards (ISO 17636-2 clause 8, ISO 17635, EN 12681).
- Additive manufacturing records: AM common data dictionary and model with a test-inspection-characterization class (am-common-data-dictionary-model_kuan_2024),
  AM data architecture (am-standard-data-architecture_li_2024); ISO/ASTM 52901/52904/52920/52951 and ASTM F3490 by designation only
  (iso-astm-am-part-qualification-data-standards_iso); NASA-STD-6030 in P0-10.
- GD&T measurement data reporting: asme-y14-45-measurement-data-reporting_asme_2021 (PW).
- Machine-readable dimensional results: QIF 3.0 Results/Statistics (qif3-results-statistics-schema_dmsc_2018); QIF 4.0 draft status (qif-4-0-draft_dmsc_2024);
  lineage roadmap -> DML -> QIF 0.92 -> 3.0 (metrology-interoperability-roadmap_nist_2006, metrology-interoperability-demo_rippey_2005, dml-d23_aiag_2009,
  qif-092-design-usage-guide_zhao_2012, qif-integrating-metrology_zhao_2012); STEP AP219 and AP235 (iso-10303-219_iso_2007, iso-10303-235-engineering-properties_iso_2019);
  DMIS output (dmis-5-3_dmsc_2016); downstream use (qif-technology-survey_michaloski_2016, knowledge-graph-as-inspected_kwon_2020, qif-3d-measurement-metadata_geiger_2026,
  qif-interoperability-variation-simulation_roth_2025, qif-digital-thread-geometry-assurance_roth_2025 (BW), qif-iso23952-elementary-geometries_pereira_2024 (pt),
  step-compliant-inspection-metrology-data_riano_2019 (BW)).
- Uncertainty in exchange formats: uncertainty-representation-data-transfer-standards_rios_2020 (STEP qualified measures vs optional QIF combinedUncertainty).
- Imaging-measurement reports (adjacent): DICOM SR TID 1500 Measurement Report (PS3.16; entry dicom-ps3_nema_2026 in P0-04) — measurement groups with tracking UID,
  planar/volumetric ROI measurements referenced to segmentations, algorithm identification; DICONDE family in P0-04.
- Lab/inspection report content: iso-iec-17025_iso_2017, iso17025-78-crosswalk_nist_2018, iso-iec-17020_iso_2012, ilac-p15-iso17020-application_ilac_2020,
  statements-conformity-laboratories_cop_2023; ILAC P14/G8, EUROLAB TR1, OIML G 19 in P0-06.
- Records and e-signatures: cfr21-part11-electronic-records_fda_2026, iso-10012_iso_2026, cfr10-part50-appb-qa-criteria_nrc_2026; QMSR in P0-01.
- Defence: test-inspection-report-did_dod_1997; legacy FAI report DID DI-T-4902 and DI-QCIC-81068 named in search results (not verified; ASSIST not automatable).
- Material certificates: en-10204_cen_2004, en-10168_cen_2004 (PW).
- SPC exchange: AQDEF excluded (vendor spec); QIF Statistics is the open alternative; ISO 22514 not found in the Slovak portal (P0-06 to cover).

Gaps (not yet covered or only as PW/RW stubs):
- Free text of any FAI-specific report clause outside aerospace (EN 15085-5 4.8.3, IRIS Guideline 2) — all PW or unofficial copies only.
- PPAP dimensional-results/PSW field list and VDA 2 forms from a free official source.
- QIF 3.0 specification PDF (RW); DMIS 5.3 (RW); QIF 4.0 not yet published.
- Text of CT report clauses (ISO 15708-3 5.4, VDI/VDE 2630, ASTM E1570 by designation only).
- ECSS-Q-ST-10-09 NCR DRD and ECSS-E-ST-10-03 test DRDs not yet read; EN ISO 3834-5 welding documents.
- Construction-sector and medical-device inspection report forms not searched.
- Language sweeps not started (de, zh, ja, fr, it, ru, ko, pl, cs, es, pt beyond one MSc thesis).

Open questions (documented, not answered):
- QIF combinedUncertainty: rios 2020 confirms it is optional and carries no coverage factor in the type; D-SI and STEP qualified measures are explicit — how to map (analysis).
- Overlap and conflicts between AS9102 Form 3, ASME Y14.45, QIF Results, ECSS inspection-report DRD, NDT report DRD and DICOM SR TID 1500 fields.
- Whether DI-NDTI-80809B has a later revision and the status of DI-T-4902.

Leads handed to P0-12 (digital certificates; not entered here): 10.3390/app13106344 (CMM hole-plate calibration archived in DCC format, MDPI BW);
dcc-end-to-end-quality-infrastructure_hackel_2023 and pdfa3-dcc_boschung_2021 (both BW, seed entries); Mustapää thesis; GEMIMEG-II; CIRCABC D-CoC specification;
IDTA DQD later parts; XAdES/PDF-A-3 embedding of certificates.

Saturation: not saturated. Last ten distinct steps: Čop forward/backward (no-new), Kwon full forward set (no-new), CT/NDE/FAI OpenAlex searches (no-new),
ISO 22514 portal (no-new), ECSS 10-09 lookup (not found), Y14.45/GD&T searches (1 BW stub), QIF title search (1 new), interoperability-review search (1 new),
QIF 4.0 search (1 new), ISO 3452-1 portal (1 new): about 4 of 10 returned something new, each a single item.
The QIF/results-format lineage is close to saturation (forward sets of the four QIF seed papers now return only handled items);
sector report clauses are not (each new sector search still yielded 1–3 items). Estimate: roughly 55 % of the area covered.

Terminology (original-language terms collected):
- de: Produktionsprozess- und Produktfreigabe (PPF), Erstmusterprüfbericht, Deckblatt, Messprotokoll, Prüfbericht, Prüfprozesseignung.
- zh: 首件鉴定, 首件检验, 首件鉴定检验报告, 首件鉴定目录, 首件生产过程原始记录, 审查报告.
- pt: processo metrológico; análise e relatórios de informação metrológica; relatório de inspeção.
- sk: Protokol o skúške (test report clause title in STN previews); Vzor skúšobného protokolu (example test report).
- en: FAIR, PSW, ballooned drawing, DPD, CMC, DCC, D-SI, DRMD, D-CoC, AAS, DML, AP219, AP235, DID, CDRL, statement of conformity, guarded acceptance,
  DRD, VCD, EIDP, HPR, AMVR, PVR, NCR, RFD/RFW, registration level, hold point, QA records, ITP, MRB, IRS/QRS, AM-CDD/AM-CDM, TIC, TID 1500.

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

### Sector document requirements and record clauses (snowball 2026-11-09)
- Space: ecss-e-st-10-02c-rev1-verification_ecss_2018 (inspection report: configuration data, per-requirement VCD link, location/date, expected finding,
  conformance with signature/date, close-out); ecss-q-st-70-15c-non-destructive-testing_ecss_2021 (19-item NDT report incl. software version and data storage);
  ecss-q-st-70-80c-metallic-pbf-space_ecss_2021 (HPR: witness results, NDT results, traveller, NCR/RFW references; CT voxel-size note).
- Rail: en-15085-5-railway-welding-inspection-documentation_cen_2023. Nuclear: cfr10-part50-appb-qa-criteria_nrc_2026, asme-nqa-1-nuclear-qa_asme_2024.
- Oil and gas: iogp-jip33-quality-requirements-specifications_iogp_2022, api-spec-q1-oil-gas-qms_api_2023. Electronics: ipc-electronics-data-exchange-traceability-standards_ipc.
- NDT layout example: iso-3452-1-penetrant-testing-general_iso_2021 (Annex C). CT: iso-15708-3_iso_2025 (5.4 Records and reports).

### Additive manufacturing data and build records
- Free: ecss-q-st-70-80c-metallic-pbf-space_ecss_2021; am-common-data-dictionary-model_kuan_2024 (TIC class: facility hardware model, software version,
  calibration schedule, conditions, operator, environment); am-standard-data-architecture_li_2024.
- Designation only: iso-astm-am-part-qualification-data-standards_iso (52951 data packages; F3490 data pedigree).

### Results-format lineage and uncertainty representation (snowball additions)
- metrology-interoperability-roadmap_nist_2006 (2006 multiplicity of results formats; data types 1–4) -> qif-092-design-usage-guide_zhao_2012 (results must carry AS9102a content;
  inspection status pass/fail/rework; assemblies) -> qif3-results-statistics-schema_dmsc_2018 -> qif-4-0-draft_dmsc_2024.
- STEP side: iso-10303-219_iso_2007 (results only, per pereira 2024), iso-10303-235-engineering-properties_iso_2019 (measured properties with approval).
- Uncertainty: uncertainty-representation-data-transfer-standards_rios_2020; QIF id-linked measurements: qif-interoperability-variation-simulation_roth_2025.
