# P0-05 — Output and report formats — digest

pass-state: language sweep complete 2026-11-10
progress: language sweep finished: 25 new entries (12 read in full or in the relevant clause, 13 catalogue/abstract stubs), 1 update (ISO/IEC 17020:2026), 0 excluded, 0 supplanted; 1 robots correction logged (HAL API /search/).

## L3 area overview

Passes: seed complete 2026-11-08 (38 entries); snowball complete 2026-11-09 (22 new entries, 1 update, 1 supplanted; 60 entries in total);
language sweep complete 2026-11-10 (25 new entries, 1 update; 85 entries in total).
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

- Language sweep 2026-11-10 (national report forms and conventions; section "Language sweep" in sources.md):
  - Test/inspection report content rules: ru gost-r-58973-test-report-rules_rosstandart_2020 (PW; form and attributes, paper and electronic);
    it test-report-requirements-findings_accredia_2024 (17025 7.8 reading with finding statistics, end-of-report by page numbering or digital signature, mark matrix);
    pt nit-dicla-021-uncertainty-expression-calibration_cgcre (two significant digits, rounding of result to uncertainty);
    fr nf-x07-011-verification-report-measuring-means_afnor_1994 and fd-x07-012-calibration-certificate-measuring-means_afnor_1995 (verification report vs calibration certificate, PW);
    ru verification-procedure-certificate-content-order-2510_minpromtorg_2020 (PD; registry record first, certificate field list, qualified e-signature);
    ISO/IEC 17020:2026 published (update appended to iso-iec-17020_iso_2012; new data/information-control clause incl. digital systems, AI, remote inspection).
  - Record vs report vs certificate document classes: zh inspection-process-control-procedure_nuaa_2018 (检验规程/检验记录/检验报告/产品合格证明);
    fr rg-aero-00016-dossier-de-controle_bnae_1977 (PW); ru gost-3-1502-technical-control-documents_gosstandart_1985 (inspection operation card with numbered dimensions, PW);
    cs aqap-2131-final-inspection-test-cos-051673_uos_2021 (NATO final-inspection records and CoC, free bilingual).
  - Material/product inspection documents: de din-55350-18-quality-inspection-certificates_din_1987 (withdrawn); iso-16228-fastener-inspection-documents_iso_2017;
    ja jis-g-0415-steel-inspection-documents_jsa_2024 (all PW).
  - Record retention and data integrity: de vda1-documented-information-retention_vda_2026 (PW); es data-integrity-guide-g-enac-24_enac_2022 (dynamic data, audit trail,
    report-vs-original validation, e-signature for inspection bodies).
  - Digital and tamper-evident reports: de digital-test-report-additive-parts-dcc_laquai_2026 (DCC schema as AM test report, PW abstract);
    zh electronic-test-report-basic-information_cas_2020 (information model draft, host unreachable); ko test-report-anti-forgery-architecture-defence_lee_2016,
    digital-test-report-distribution-utradehub_motie_2025; ja blockchain-quality-records-asphalt-plant_yokoyama_2024.
  - Standardised test-report formats: oiml-r49-3-water-meter-test-report-format_oiml_2024 (OIML part-3 pattern, mandatory in OIML-CS; = ISO 4064-3).
  - Sector forms (B1/B3 additions): construction zh construction-unified-record-forms-ningbo_nbjs_2022 (GB 50300 inspection-lot records: main control/general items,
    sample sizes, allowable deviation and measured points); medical devices zh medical-device-self-test-report-framework_nmpa_2021 (per-clause measured result and verdict,
    software versions, equipment uncertainty table); power generation ja jec-4003-hydro-turbine-dimensional-inspection_ieej_2025 (PW);
    defence test report cs aectp-100-environmental-guidelines-cos-999937_uos_2021 (ETR content).

Gaps (not yet covered or only as PW/RW stubs):
- Free text of any FAI-specific report clause outside aerospace (EN 15085-5 4.8.3, IRIS Guideline 2) — all PW or unofficial copies only.
- PPAP dimensional-results/PSW field list and VDA 2 forms from a free official source.
- QIF 3.0 specification PDF (RW); DMIS 5.3 (RW); QIF 4.0 not yet published.
- Text of CT report clauses (ISO 15708-3 5.4, VDI/VDE 2630, ASTM E1570 by designation only).
- ECSS-Q-ST-10-09 NCR DRD and ECSS-E-ST-10-03 test DRDs not yet read; EN ISO 3834-5 welding documents.
- Construction-sector and medical-device inspection report forms not searched.
- Language sweep done; still open: Polish report conventions (all searches no-new), Spanish and Portuguese CMM/inspection-report practice (only accreditation-body items),
  Korean KOLAS-R report rules (knab.go.kr not fetched), Chinese T/CAS e-report model and T/CABC 10-2024 (ttbz.org.cn unreachable), RB/T 214 and GJB 1442A (PW),
  JIS texts (JSA/JISC maintenance), final NMPA Announcement 126 annex, Russian FIF record fields under 102-FZ, ČOS 235002 Annex C.
- CMM report practice in national languages: hits describe named commercial software outputs (not usable, § 4.3) — no neutral national-language source found.

Open questions (documented, not answered):
- QIF combinedUncertainty: rios 2020 confirms it is optional and carries no coverage factor in the type; D-SI and STEP qualified measures are explicit — how to map (analysis).
- Overlap and conflicts between AS9102 Form 3, ASME Y14.45, QIF Results, ECSS inspection-report DRD, NDT report DRD and DICOM SR TID 1500 fields.
- Whether DI-NDTI-80809B has a later revision and the status of DI-T-4902.

Leads handed to P0-12 (digital certificates; not entered here): 10.3390/app13106344 (CMM hole-plate calibration archived in DCC format, MDPI BW);
dcc-end-to-end-quality-infrastructure_hackel_2023 and pdfa3-dcc_boschung_2021 (both BW, seed entries); Mustapää thesis; GEMIMEG-II; CIRCABC D-CoC specification;
IDTA DQD later parts; XAdES/PDF-A-3 embedding of certificates.

Saturation (after language sweep): not saturated, approaching for national report forms at current access. Last twelve sweep steps: Polish 3 queries no-new, BDTD no-new,
KOLAS no-new, Czech CT theses no-new (leads to P0-07), Russian e-protocol no-new (leads to P0-12); new: NMPA, OIML R 49-3, J-STAGE fraud query (1), Order 2510, NIT-DICLA-021 —
about 5 of 12 steps new, one item each; most remaining items are behind walls or unreachable hosts. Estimate: roughly 70 % of the area covered.
Earlier (snowball) saturation note: last ten distinct steps: Čop forward/backward (no-new), Kwon full forward set (no-new), CT/NDE/FAI OpenAlex searches (no-new),
ISO 22514 portal (no-new), ECSS 10-09 lookup (not found), Y14.45/GD&T searches (1 BW stub), QIF title search (1 new), interoperability-review search (1 new),
QIF 4.0 search (1 new), ISO 3452-1 portal (1 new): about 4 of 10 returned something new, each a single item.
The QIF/results-format lineage is close to saturation (forward sets of the four QIF seed papers now return only handled items);
sector report clauses are not (each new sector search still yielded 1–3 items). Estimate: roughly 55 % of the area covered.

Terminology (original-language terms collected):
- de: Produktionsprozess- und Produktfreigabe (PPF), Erstmusterprüfbericht, Deckblatt, Messprotokoll, Prüfbericht, Prüfprozesseignung, digitaler Prüfbericht,
  Qualitätsprüf-Zertifikat, Prüfbescheinigung, Werksbescheinigung, Werkszeugnis, Abnahmeprüfzeugnis, Dokumentierte Information und Aufbewahrung, Format des Prüfberichtes.
- zh: 首件鉴定, 首件检验, 首件鉴定检验报告, 首件鉴定目录, 首件生产过程原始记录, 审查报告, 检验规程, 检验记录, 检验报告, 产品合格证明, 产品履历本, 关键过程实测记录,
  电子检验检测报告, 电子签章, 检验批质量验收记录, 主控项目, 一般项目, 允许偏差, 实测数据, 抽样数量, 自检报告, 单项判定结论, 产品技术要求.
- ru: протокол испытаний, реквизиты, ГОСТ Р 58973, операционная карта технического контроля (КТК), контролируемые параметры, поверка, свидетельство о поверке,
  извещение о непригодности, ФГИС «Аршин», усиленная квалифицированная электронная подпись.
- ja: 検査成績書, 試験成績書, ミルシート, 検査文書 (JIS G 0415), 寸法検査, 検査データ改ざん, 品質不正.
- ko: 시험성적서, 성적서 위·변조 방지, 디지털시험성적서, 전자문서지갑, 초도품검사, KOLAS 공인성적서.
- fr: constat de vérification, certificat d'étalonnage, dossier de contrôle, dossier de définition, revue premier article.
- it: rapporto di prova (RdP), rapporto di taratura, presentazione semplificata, regola decisionale, marchio ACCREDIA.
- es: informe de ensayo, informe de inspección, integridad de datos, datos dinámicos, audit trail.
- cs: protokol o zkoušce, výstupní kontrola a zkoušení, Osvědčení o jakosti a kompletnosti.
- pl: protokół z badań, sprawozdanie z badań, świadectwo wzorcowania (searched, no usable sources).
- pt: processo metrológico; análise e relatórios de informação metrológica; relatório de inspeção; certificado de calibração; expressão da incerteza (NIT-DICLA-021).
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
