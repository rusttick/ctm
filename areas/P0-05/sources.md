# P0-05 — sources (L1)

## Aerospace FAI forms

### as9102-forms_iaqg_2020
- cite: IAQG (2020). 9102 Form 1 (Part Number Accountability), Form 2 (Product Accountability — Materials, Special Processes, and Functional Testing), Form 3 (Characteristic Accountability, Verification, and Compatibility Evaluation), with form instructions. Revision date February 2020. Derived from SAE/EN/JISQ 9102 (Rev B era).
- lang: en
- type: standard (form templates with field instructions)
- tier: T1
- copyright: FR (each form states it is derived from SAE 9102, copyrighted by SAE International; no further use restriction stated)
- read-copy: https://iaqg.org/wp-content/uploads/2020/02/9102_form_1.doc, ..._form_2.doc, ..._form_3.doc (local: library/as9102-form{1,2,3}_iaqg_2020.doc and .txt)
- found: 2026-11-08 WebSearch "SAE AS9102C first article inspection requirement 2023 forms" (link to iaqg.org form 3; forms 1 and 2 at the sibling URLs)
- areas: P0-05, P0-01
- summary: The three public 9102 form templates that make up a First Article Inspection Report (FAIR).
  Form 1 identifies the part (part number, name, serial, FAIR number, part/drawing revision, additional changes,
  manufacturing process reference, organisation, supplier code, PO, detail vs assembly, full vs partial FAI with baseline
  and reason, index of sub-assembly FAIRs, signature, customer approval).
  Form 2 lists materials, special processes and functional tests (spec number, code, supplier, customer approval
  verification, certificate of conformance number, functional test procedure number, acceptance report number).
  Form 3 is the characteristic table: char. no., reference location, characteristic designator, requirement, results,
  designed/qualified tooling, nonconformance number, optional additional columns, signature and date.
  Each field is marked required (R), conditionally required (CR) or optional (O).
- concepts: FAIR; balloon/characteristic number; reference location (drawing zone, DPD model location); characteristic
  designator (critical item, key characteristic, flight safety); attribute result (pass/fail); qualified tooling;
  nonconformance reference; partial FAI; baseline part number; digital product definition (DPD).
- inputs/outputs: Output report content and field semantics for an aerospace FAIR.
- reported-results: Form 3 instructions as stated: results in the units of the drawing/DPD unless the customer approves
  otherwise; multiple identical characteristics may be listed individually or as min/max of measured values, but a
  nonconforming one is listed separately with its value; automated inspection results may be referenced as pass/fail and
  attached only when characteristic numbers are clearly linked, results are traceable to characteristic numbers and directly
  comparable to the design characteristic; the instructions note that CMM data alone is not acceptable for a positional
  tolerance and the actual positional value must be shown; lab reports or test certificates may be recorded as pass/fail
  with a reference if they show specific values; electronic identification and signature are accepted.
- stated-limitations: Forms carry a February 2020 revision date (Rev B era); AS9102 Rev C (2023) may change fields —
  not verified (standard is PW).
- follow-up: as9102c-first-article-inspection_sae_2023 (in P0-01); IAQG SCMH section on 9102; EN 9102 / JISQ 9102 equivalents.

### gjb-908-first-article-qualification_cmc_1990
- cite: GJB 908—1990 首件鉴定 (English: First article qualification), Chinese national military standard; a revision GJB 908A-2008 is believed current (not verified on an official page).
- title-orig: 首件鉴定
- lang: zh
- copyright: PW (not freely published)
- scope: Military first-article qualification: full process and finished-product inspection of the first piece of a part,
  component or assembly in trial and batch production against design drawings and technical documents, to confirm that
  process and equipment can produce conforming product. A university quality procedure citing it lists the record set:
  FAI item list (首件鉴定目录), first-piece production-process original records (首件生产过程原始记录), FAI inspection
  report (首件鉴定检验报告) prepared by the quality department, and a review report (审查报告).
- governs: FAI report and record set in the Chinese defence sector.
- related: hb-9102-aviation-fai_cac_2008; AS9102 / EN 9102 / JIS Q 9102 (P0-01).
- source-of-info: https://aero.nuaa.edu.cn/_upload/article/files/ff/9c/982d8e9441afa3318ba8934d858b/35865813-a462-46f9-9bc4-30b48333b6d7.pdf (university FAI control procedure citing the standard)
- purchase: Chinese military standard distribution channels; not checked.

### hb-9102-aviation-fai_cac_2008
- cite: HB 9102-2008 航空产品首件检验要求 (English: Requirements for first article inspection of aviation products), Chinese aviation industry standard (status not verified).
- title-orig: 航空产品首件检验要求
- lang: zh
- copyright: PW
- scope: Chinese aviation-industry counterpart listed alongside AS9102 and EN 9102 in a standards catalogue; content and forms not seen.
- governs: FAI report requirements for Chinese civil/aviation-industry suppliers.
- related: gjb-908-first-article-qualification_cmc_1990; AS9102 family.
- source-of-info: https://ndls.org.cn/standard/detail/ca8c2c8729b5720894fedfa6c74e7b6e (catalogue page, as summarised by search)
- purchase: Chinese aviation standards publishers; not checked.

## Automotive PPAP / PPA

### vda2-ppf_vda_2026
- cite: VDA Band 2 Sicherung der Qualität von Lieferungen — Produktionsprozess- und Produktfreigabe (PPF) (7th revised edition, January 2026, current; 6th edition April 2020 superseded). English title: VDA Volume 2 Securing the Quality of Supplies — Production Process and Product Approval (PPA).
- lang: de (English edition also sold)
- copyright: PW for the sold editions; a 7th-edition "Online-Download-Dokument" PDF is posted on the VDA QMC site but is copy-protected (DRM print:no copy:no) and carries a notice forbidding storage and processing in electronic systems without VDA consent — not read beyond title and imprint (see excluded.md).
- scope: German automotive equivalent of PPAP: triggers, planning, scope and evidence for internal and external
  production-process and product approval, including the PPF report cover sheet (Deckblatt), self-assessment, and
  test/inspection results; 6th edition (2020) removed submission levels and conditional approval, added software approval,
  and aligned evidence with AIAG PPAP (per VDA QMC white paper 2024); 7th edition scales PPF scope by part risk level (per public summaries).
- governs: Content of the automotive first-sample / approval report (Erstmusterprüfbericht, PPF-Bericht) in the VDA world.
- related: ppap-4th-edition_aiag_2006 (P0-01); VDA 5 (measurement capability, P0-06); VDA 4 (core tools); IATF 16949.
- source-of-info: https://vda-qmc.de/wp-content/uploads/2024/03/VDA-QMC-White-Paper-VDA-2-24.pdf ; https://www.en-standard.eu/vda-2-quality-assurance-of-supplies ; https://eshop.normservis.sk/publikace/vda_volume_02_-_ppa_04_2020_vda-volume-2-securing-the-quality-of-supplies-production-process-and-product-approval-_ppa-6th-revised-edition-april-2020-1.4.2020.html
- purchase: VDA QMC webshop and resellers (6th ed. 88 pages); price not checked on 2026-11-08.

## QIF Results and Statistics

### qif3-results-statistics-schema_dmsc_2018
- cite: Dimensional Metrology Standards Consortium (2018). Quality Information Framework (QIF) 3.0 — XML schemas QIFResults.xsd, QIFStatistics.xsd, Statistics.xsd, Traceability.xsd, Characteristics.xsd, Units.xsd, with sample instance files. ANSI/DMSC QIF 3.0-2018; adopted as ISO 23952:2020. Distributed in the qif-community repository (commit 64268c1, 2026-03-20).
- lang: en
- type: standard (machine-readable schema)
- tier: T1
- copyright: OL:BSL-1.0 (repository LICENSE.md; schema header: part of QIF 3.0, "an open, industry-wide standard", and must not be used to claim proprietary rights; C++ CodeSynthesis bindings under a separate licence)
- read-copy: https://github.com/QualityInformationFramework/qif-community (clone: clones/github.com__QualityInformationFramework__qif-community; schemas under bindings/CPP-Kramer/schema/)
- found: 2026-11-08 WebSearch "QIF Results QIF Statistics information model measurement results NIST paper" -> qif3-browser -> GitHub org listing
- areas: P0-05, P0-03
- summary: QIF 3.0 defines an XML results document (MeasurementResults / MeasurementResultsSet) that records, per actual
  component (serial number, status, traceability), measured features, measured point sets, measured characteristics,
  actual coordinate-system transforms and an overall inspection status, all linked by ids (and QPIds/UUIDs across files)
  to characteristic definitions in the QIF product/plan.
  Inspection traceability fields include inspecting and customer organisation, supplier code, PO and order number, report
  number, inspection scope and mode, partial inspection, notable events, start/end times, inspection software items and
  program, operator, report preparer and date, report type, security classification, plant location, referenced plan.
  Numeric measured values (MeasuredDecimalType) carry optional combinedUncertainty and meanError attributes;
  measured points carry group or per-axis combined uncertainty and mean error.
  Characteristic status enumeration: PASS, FAIL, REWORK, SYSERROR, INDETERMINATE, NOT_ANALYZED, BASIC_OR_TED, UNDEFINED.
  QIF Statistics references one or more results sets and holds study plans and results for simple, first-article,
  capability (Cp/Cpk/Pp/Ppk thresholds, subgroups, assignable causes), production, stability, linearity, bias,
  gauge R&R and process-difference studies, plus stats summaries per characteristic and subgroup and corrective-action plans.
- concepts: MeasurementResults; ActualComponent; MeasuredCharacteristics; InspectionTraceability; InspectionStatus;
  combinedUncertainty; meanError; QPId (persistent id); FirstArticleStudyPlan/Results; CapabilityStudyResults; GageRandRStudyResults.
- inputs/outputs: Output: XML results and statistics instance documents; Input: QIF product/plan definitions (P0-03).
- implementations-mentioned: C++, C#, Python bindings in the same repository; validation tools repository; samples
  include results, statistics (FAI, capability, linearity, bias, GR&R) and a NIST CTC test-case results file.
- stated-limitations: meanError and combinedUncertainty should be used together or both omitted (schema note); coverage
  factor or confidence level of combinedUncertainty is not stated in the type documentation read.
- follow-up: ISO 23952:2020 entry (check P0-03); NIST QIF papers; qifstandards.org QIF 3.0 PDF (part 7 Results, part 8 Statistics).

### qif-integrating-metrology_zhao_2012
- cite: Zhao, Y.F.; Kramer, T.; Horst, J.A.; Rippey, W.G.; Brown, R. (2012). Quality Information Framework – Integrating Metrology Processes. 14th IFAC Symposium on Information Control Problems in Manufacturing (INCOM 2012), IFAC Proc. Vol. 45(6):1301-1308. doi:10.3182/20120523-3-ro-2023.00113
- lang: en
- type: conference
- tier: T2
- copyright: FR (NIST-hosted copy; several authors US federal employees)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=910396 (author copy; library/qif-integrating-metrology_zhao_2012.pdf)
- found: 2026-11-08 OpenAlex "quality information framework metrology"; NIST publication page
- areas: P0-05, P0-03
- summary: Early description of QIF as XML application schemas (plans, results, statistics, rules, resources) on a
  shared library, derived from use cases with coverage of ASME Y14.5-2009 and DMIS 5.2.
  Surveys prior results-reporting formats: DML (Dimensional Markup Language, moderate use mainly in North America),
  the DMIS output format for CMM results, STEP AP 219 (whose ISO version then defined only measurement results),
  and QMD (Quality Measurement Data, an export-only XML schema for variable, attribute and binary measurements from non-CMM devices).
  Notes that traceability data are defined in DMIS, DML and ISO 10303 AP 238 but the link between traceability and
  measurement data was weak; the QMResults schema (single-part results) v0.9 was released in 2011 and tested with sample files.
- concepts: QMResults.xsd (predecessor of QIFResults); QMStatistics (multi-part processed data); venetian-blind schema style;
  DML; DMIS output; AP 219; QMD; I++ DME; ASME B5.59.
- inputs/outputs: Results from CMMs, manual instruments, on-machine inspection -> XML results documents.
- stated-limitations: Plans schema incomplete as of February 2012; pilot tests still to come.
- follow-up: DML specification (AIAG); QMD 2009 specification; ISO 10303-219; DMIS Part 2.

### qif-technology-survey_michaloski_2016
- cite: Michaloski, J.L.; Hedberg, T.D.; Huang, H.-M.; Kramer, T.R. (2016). End-to-End Quality Information Framework (QIF) Technology Survey. NIST IR 8127. doi:10.6028/NIST.IR.8127
- lang: en
- type: report
- tier: T2 (government technical report)
- copyright: PD (NIST)
- read-copy: https://nvlpubs.nist.gov/nistpubs/ir/2016/NIST.IR.8127.pdf (library/qif-technology-survey_michaloski_2016.pdf)
- found: 2026-11-08 OpenAlex title/abstract search "quality information framework"
- areas: P0-05, P0-03
- summary: Survey of how quality information about manufactured parts can be reported in standard XML (QIF) across the
  digital thread, from design through inspection planning, execution, analysis and reporting.
  Describes "quality results" as a record of one or more inspections for all GD&T elements — assembly and part
  information, features, characteristics, nominal and actual data — plus traceability collected during inspection
  (operator id, environment, date/time, product instance, machinery) for regulatory traceability reporting; and "quality
  analysis" across parts, chiefly SPC (control limits, run rules), feeding cause/remedy, engineering change requests and
  problem reports back upstream. Notes that GD&T planning, programming and reporting of measuring data were still largely
  vendor-specific, limiting results portability, and that complete standardisation of the feedback loop was not yet available.
- concepts: quality results; quality analysis; SPC run rules; FAIR; digital thread feedback; ECR; problem report.
- inputs/outputs: Measurement results + PMI -> results/statistics documents -> feedback to design and manufacturing.
- stated-limitations: Survey; mixed manual and automated feedback assumed because of incomplete standardisation.
- follow-up: NIST IR 8102 (in P0-03); doi:10.1016/j.aei.2020.101102 (knowledge-graph fusion of as-designed and as-inspected data); NIST TN 1777.

### qif-3d-measurement-metadata_geiger_2026
- cite: Geiger, K.; Großeheide, J.; Wolfschläger, D.; Schmitt, R.H. (2026). Enabling metadata enrichment of 3D measurement data by database-centered storage and exchange through the QIF data format. Procedia CIRP 138:1151-1156 (18th CIRP ICME 2024). doi:10.1016/j.procir.2026.01.198 (repository DOI 10.24406/publica-7684)
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://publica.fraunhofer.de/bitstreams/76588d0c-1d80-467a-99b0-48f91a3a35a4/download (Fraunhofer repository, publisher version; library/qif-3d-measurement-metadata_geiger_2026.pdf)
- found: 2026-11-08 OpenAlex title/abstract search "quality information framework"
- areas: P0-05, P0-11, P0-04
- summary: Notes that 3D measurement data formats (point clouds PLY, OBJ, E57; meshes STL) carry raw data but not metadata
  about the metrology system and process parameters, which usually sit in vendor-specific files, TXT or PDF reports.
  Proposes a product-data-management database for metadata-enriched 3D measurement data, structured on QIF, inside a
  "geometrical digital shadow" framework guided by FAIR principles: document store plus object file storage, REST API for
  read/write, schema access, file transfer and extraction of database fragments as assembled QIF files.
- concepts: geometrical digital shadow (GDS); FAIR data; metadata enrichment; QIF export; knowledge graph/ontology on QIF.
- inputs/outputs: 3D measurement data + metadata -> database -> QIF files.
- stated-limitations: QIF exchange one-directional (export only); access control and full FAIR compliance still to do.
- implementations-mentioned: open-source web framework and document database named as building blocks; no code link given.
- follow-up: GDS framework papers (Geiger et al. 2022, NDE 4.0 proceedings); QIF-based ontology works cited [refs 16-18].

### knowledge-graph-as-inspected_kwon_2020
- cite: Kwon, S.; Monnier, L.V.; Barbau, R.; Bernstein, W.Z. (2020). Enriching standards-based digital thread by fusing as-designed and as-inspected data using knowledge graphs. Advanced Engineering Informatics 46:101102. doi:10.1016/j.aei.2020.101102
- lang: en
- type: journal
- tier: T1
- copyright: FR (NIST author manuscript in PMC; publisher version PW)
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC13189002/ (author manuscript; library/knowledge-graph-as-inspected_kwon_2020.html and .txt)
- found: 2026-11-08 OpenAlex title/abstract search "quality information framework"
- areas: P0-05, P0-03
- summary: Pipeline that translates STEP AP242 (as-designed, via OntoSTEP) and QIF (as-inspected results) into OWL
  knowledge graphs, links them using the published STEP–QIF PMI mapping specification with SWRL rules, and queries the
  merged base (SQWRL) to reach QIF CharacteristicActual results from STEP tolerances, flag tolerance-value mismatches
  between design and inspection data (a hypothetical "AbnormalCharacteristic" class), and find GD&T items present in one
  representation but missing in the other.
- concepts: digital thread; OntoSTEP; QIF CharacteristicDefinition / CharacteristicNominal / CharacteristicActual; STEP–QIF PMI mapping; SWRL; owl:sameAs linking.
- inputs/outputs: STEP AP242 + QIF results -> integrated knowledge graph -> consistency and results queries.
- reported-results: On a NIST test-case technical data package the queries found real GD&T discrepancies (more than two items
  missing in the QIF graph of a plate part); each rule/query ran in under a second (small knowledge base).
- stated-limitations: QIF stores some nominals in ToleranceValue and others in TargetValue, so queries must handle both;
  STEP model may need changes to match QIF GD&T detail; manufacturing data out of scope; larger graphs may be slower.
- implementations-mentioned: Protégé 5.5.0 with Pellet and Drools; a commercial graph database for visualisation (named).
- follow-up: Trainer et al. STEP–QIF PMI mapping specification (ref [12]); OntoSTEP (Barbau et al., Krima et al.).

## GD&T measurement data reporting

### asme-y14-45-measurement-data-reporting_asme_2021
- cite: ASME Y14.45-2021 Measurement Data Reporting (published 2021-12-31; current, reaffirmed per ASME page)
- copyright: PW (ASME sells DRM-protected PDF; a free table-of-contents PDF is copy-protected and was not text-extracted)
- scope: Common practices for reporting attribute and variable measurement data against tolerances specified per
  ASME Y14.5-2018, using the actual-value definitions of ASME Y14.5.1-2019, for product acceptance, process evaluation,
  design development and other uses; reporting requirements are independent of the measuring equipment. It defines
  three reporting methods (A, B, C). Per secondary summaries it does not give measurement-method guidance (left to the
  ASME B89 series) and does not address measurement uncertainty or the number of significant digits to report.
- governs: Content and layout of GD&T measurement results in reports (what actual values to report per tolerance type).
- related: ASME Y14.5-2018; ASME Y14.5.1-2019 (mathematical definition, P0-02); ASME B89 series; as9102-forms_iaqg_2020 (Form 3 note on positional values).
- source-of-info: https://www.asme.org/codes-standards/find-codes-standards/measurement-data-reporting ; https://online.standard.no/nb/asme-y1445-2021 ; https://standards.globalspec.com/std/14644481/y14-45 ; https://qualitymag.com/articles/97905-better-measurement-data-reporting-to-improve-gd-and-t-effectiveness
- purchase: ASME, ANSI webstore, BSI; price not checked on 2026-11-08.

## STEP and legacy results formats

### iso-10303-219_iso_2007
- cite: ISO 10303-219:2007 Industrial automation systems and integration — Product data representation and exchange — Part 219: Application protocol: Dimensional inspection information exchange (1st edition, 2007-12; current, confirmed 2024)
- copyright: PW
- scope: Defines the entities and relationships needed to hold, preserve and exchange dimensional inspection results
  together with their associated product data. Units of functionality listed in the public table of contents include
  dimensional measurement analysis, documentation, execution, features and parameters.
- governs: Archival/exchange format for dimensional inspection results in the STEP family.
- related: ISO 10303-242 (AP242, P0-03); QIF/ISO 23952; ISO 10303-238 (STEP-NC, traceability); qif-integrating-metrology_zhao_2012 notes the ISO version of AP219 covered only measurement results.
- source-of-info: https://www.iso.org/standard/38722.html (403 to automated client); https://iteh.es/catalog/standards/iso/722d8fe6-5894-4945-b4eb-d4cc86ec3665/iso-10303-219-2007 ; https://www.din.de/de/mitwirken/normenausschuesse/nam/veroeffentlichungen/wdc-beuth:din21:105834776/toc-1411306/download (table of contents)
- purchase: ISO and national bodies; price not checked on 2026-11-08.

### metrology-interoperability-demo_rippey_2005
- cite: Rippey, W. (2005). AIAG Demonstrates Metrology Interoperability: To Save You Time and Money. International Dimensional Workshop (IDW 2005), Nashville, May 2005. NIST Manufacturing Engineering Laboratory.
- lang: en
- type: conference
- tier: T3 (workshop paper)
- copyright: PD (US federal employee work)
- read-copy: https://webarchive.library.unt.edu/eot2008/20080916055550id_/http://www.isd.mel.nist.gov/projects/metrology_interoperability/NIST-AIAGDemonstratesMI.pdf (End-of-Term web archive copy; library/metrology-interoperability-demo_nist_2005.pdf)
- found: 2026-11-08 WebSearch "\"Dimensional Markup Language\" DML AIAG XML measurement results specification"
- areas: P0-05
- summary: Describes the AIAG Metrology Interoperability Project Team landscape of four interfaces: STEP (CAD with GD&T),
  DMIS (inspection programs), I++DME (execution software to CMM) and DML (XML format for CMM inspection result files).
  Reports multi-vendor demonstrations (IMTS 2004, Quality Expo 2005, Control 2005) in which several CMMs exported
  results in DML to database/analysis servers from different companies, and NIST conformance-test utilities for I++DME and DML.
  Lists as future work a formal DML specification document and expanded test suites.
- concepts: DML (Dimensional Markup Language); AIAG MIPT; conformance testing; results exchange to SPC/database applications.
- inputs/outputs: CMM inspection results -> DML XML -> analysis, reporting and SPC databases.
- stated-limitations: DML had received moderate attention; specification still informal at the time.
- implementations-mentioned: NIST DML test utilities (archived project page); dmlspec.org (historic).

### dml-d23_aiag_2009
- cite: AIAG D-23 Dimensional Markup Language (DML) specification, version 3.0 (later joint AIAG/DMSC work toward ANSI ballot announced for 2009; current status unknown)
- copyright: PW
- scope: Data model and XML encoding for dimensional inspection results of discrete parts, carrying results and the data
  used to compute them from CMMs to analysis, reporting and database applications; stated to apply across industries.
- governs: Results exchange format (legacy predecessor in function to QIF Results).
- related: qif3-results-statistics-schema_dmsc_2018; metrology-interoperability-demo_rippey_2005; qif-integrating-metrology_zhao_2012.
- source-of-info: https://qualitymag.com/articles/86508-dimensional-mark-up-language-updated ; https://webarchive.library.unt.edu/eot2008/20080916225117/http://www.isd.mel.nist.gov/projects/metrology_interoperability/index.htm
- purchase: AIAG (document D-23); price not checked on 2026-11-08.

## DMIS output

### dmis-5-3_dmsc_2016
- cite: ANSI/DMIS 105.3-2016 Dimensional Measuring Interface Standard (DMIS) 5.3, Dimensional Metrology Standards Consortium; international counterpart ISO 22093:2011 Industrial automation systems and integration — Physical device control — Dimensional Measuring Interface Standard (DMIS) (current; confirmed 2022 per DMSC page)
- copyright: RW (DMSC offers a free DMIS 5.3 download only after a form with name, organisation and email, plus consent to newsletters); PW (DMSC "buy now" USD 125; ISO 22093 sold by ISO)
- scope: Neutral, human-readable language for dimensional measurement programs with an input language (features, tolerances,
  sensors, operations) and an output language; per qif-integrating-metrology_zhao_2012, the output serves both as a log of
  commands and settings and as a results report with actual and nominal point data, features and tolerances, but does not
  define complete measuring-equipment resources. Version 5.3 adds QIF persistent ids (QPIds) to 5.2 content.
- governs: DMIS output (results) files from CMM-type measurement execution; links to QIF via QPIds.
- related: ISO 22093:2011; DMIS 5.2 (ANSI/DMIS 105.2); qif3-results-statistics-schema_dmsc_2018; I++ DME (execution interface).
- source-of-info: https://qifstandards.org/download-dmis/ ; https://qifstandards.org/dmis-buy-now/ ; https://qifstandards.org/about-dmis/ ; https://www.qualitymag.com/articles/93577-dmis-53-standard-now-available
- purchase: DMSC USD 125 (email delivery) or free download after registration form; checked 2026-11-08.

## Calibration and test report requirements

### iso-iec-17025_iso_2017
- cite: ISO/IEC 17025:2017 General requirements for the competence of testing and calibration laboratories (3rd edition, current; EN ISO/IEC 17025:2017)
- copyright: PW (free publisher preview of front matter at iteh)
- scope: Competence, impartiality and consistent operation of testing and calibration laboratories; clause 7.8
  "Reporting of results" sets the content of test reports and calibration certificates (common items, extra items for test
  reports, extra items for calibration certificates, sampling, statements of conformity with decision rules, opinions and
  interpretations, amendments). Item-level paraphrase in iso17025-78-crosswalk_nist_2018.
- governs: Minimum content of any measurement report or calibration certificate issued by an accredited (or 17025-aligned) lab;
  statement of uncertainty, traceability evidence, conformity statements with decision rule.
- related: ISO/IEC 17025:2005 (superseded, clause 5.10); ISO/IEC 17020 (inspection bodies); ILAC P14 (policy-uncertainty-calibration_ilac_2020, P0-06); ILAC G8 (decision-rules-statements-conformity_ilac_2019, P0-06); EA-4/02;
  iso-14253-1-decision-rules_iso_2017 and uncertainty-conformity-assessment_jcgm_2012 (P0-06).
- source-of-info: https://standards.iteh.ai/catalog/standards/iso/30679ef7-3744-4e68-8a8d-07e8c2af1c1e/iso-iec-17025-2017 ; https://cdn.standards.iteh.ai/samples/66912/47063b25710044d7a9523b36b0258047/ISO-IEC-17025-2017.pdf ; https://www.vde-verlag.de/iec-normen/preview-pdf/info_isoiec17025{ed3.0}en.pdf
- purchase: ISO, IEC, national bodies; price not checked on 2026-11-08.

### iso17025-78-crosswalk_nist_2018
- cite: NIST Office of Weights and Measures (2018). ISO/IEC 17025 Crosswalk — Reporting the Results (2005 vs 2017). 1 p., 2018-02-01.
- lang: en
- type: report
- tier: T3
- copyright: PD (US federal government work)
- read-copy: https://www.nist.gov/document/7-8-17025-crosswalk-reporting-results-20180201pdf (library/iso17025-78-crosswalk_nist_2018.pdf)
- found: 2026-11-08 WebSearch "ISO/IEC 17025:2017 sample preview pdf ... 7.8 reporting of results calibration certificates"
- areas: P0-05, P0-06
- summary: One-page mapping of clause 5.10 (2005) to 7.8 (2017) with the focus of each reporting item.
  Common report content: title; lab name and address; location of measurement if not at the lab; unique identification on
  every page and a clear end of document (page x of y kept as best practice); customer; method; item description,
  unambiguous identification and condition; receipt and sampling dates; calibration date(s); issue date; sampling plan
  reference; results with units; authoriser identification; statement that results relate only to the items measured;
  identification of results from external providers; identification of customer-supplied data and disclaimers.
  Calibration certificates additionally always carry: measurement uncertainty in the same unit as the measurand, conditions
  influencing results (e.g. environment), evidence of metrological traceability, a conformity statement where requested
  (with documented decision rule and risk level), before/after adjustment results where available, and no recommended
  recalibration interval unless agreed. Opinions/interpretations only by authorised staff; amendments clearly marked and
  referencing the original.
- concepts: test report vs calibration certificate; decision rule; statement of conformity; amendment; traceability evidence.
- inputs/outputs: Checklist of report fields.
- follow-up: policy-uncertainty-calibration_ilac_2020 and decision-rules-statements-conformity_ilac_2019 (both P0-06); EA-4/02 M.

### statements-conformity-laboratories_cop_2023
- cite: Čop, A. (2023). Statements of conformity provided by laboratories. Acta IMEKO 12(2):1-3 (technical note). doi:10.21014/actaimeko.v12i2.1468
- lang: en
- type: journal
- tier: T1 (technical note)
- copyright: OL:CC-BY-3.0
- read-copy: https://acta.imeko.org/index.php/acta-imeko/article/download/1468/2813 (publisher version; library/statements-conformity-laboratories_cop_2023.pdf)
- found: 2026-11-08 OpenAlex "statement of conformity measurement report decision rule reporting"
- areas: P0-05, P0-06
- summary: Short note on what a report must say when a lab issues a statement of conformity, drawing on ILAC G8:09/2019,
  JCGM 106 and ISO/IEC 17025. Statements may be binary (pass/fail) or non-binary (pass, fail, inconclusive, conditional
  pass/fail); simple acceptance vs guarded acceptance/rejection with guard band w = r·U; per ISO/IEC 17025 the report
  must state the specification and the decision rule applied, and the statement must identify which results it applies to,
  which specifications are met or not, and the decision rule (unless inherent in the specification); decision rules are
  agreed with the customer at request review.
- concepts: statement of conformity; decision rule; simple acceptance; guarded acceptance; guarded rejection; guard band;
  tolerance limit vs acceptance limit; probability of false accept.
- reported-results: As stated (citing ILAC G8, normal distribution assumed): simple acceptance gives up to 50 % probability
  of false accept at the limit; guarded acceptance with w = U gives up to 2.5 %.
- follow-up: decision-rules-statements-conformity_ilac_2019 (P0-06); Eurachem/CITAC compliance guide 2021; EUROLAB Cook Book 8; OIML G 19:2017 (P0-06 likely).

### iso-iec-17020_iso_2012
- cite: ISO/IEC 17020:2012 Conformity assessment — Requirements for the operation of various types of bodies performing inspection (2nd edition, current; EN ISO/IEC 17020:2012)
- copyright: PW (free publisher preview at iteh)
- scope: Competence, impartiality and consistency requirements for inspection bodies; clause 7.3 inspection records and
  clause 7.4 inspection reports and inspection certificates (with an informative annex of optional report elements).
  Per an accreditation-body checklist, 7.4 content includes identification of the report/certificate, date of issue,
  applicable measurement methodology, inspection method, description of the work ordered, and clear identification of
  subcontractor results.
- governs: Content of inspection reports/certificates where FAI is done by or as an inspection body (judgement of conformity
  of a product against requirements, as opposed to a 17025 test/calibration result).
- related: ilac-p15-iso17020-application_ilac_2020; ISO/IEC 17025:2017; ILAC P8 (accreditation symbols).
- source-of-info: https://cdn.standards.iteh.ai/samples/52994/81e9873c7a1a4363add93733694c6b6c/ISO-IEC-17020-2012.pdf ; https://sadcas.org/sites/default/files/pdf-documents/SADCAS%20F%2061f-%20Vertical%20Assessment-%20Inspection%20ISO-IEC%2017020-2012%20[Issue%204].pdf
- purchase: ISO and national bodies; price not checked on 2026-11-08.
- update 2026-11-10 (language sweep, es): ISO/IEC 17020:2026 was published on 2026-04-01 and replaces the 2012 edition (3-year transition per GLOBAL ACI).
  Per the Spanish accreditation body ENAC (press release 2026-04-16, es; https://www.enac.es/documents/7020/0/np-nueva-iso-iec-17020/c7809e84-b431-46b1-9268-cbd63d801101):
  independence types reduced to Type A and non-A; terminology aligned with ISO/IEC 17000 ("item", "client" defined); risk-based thinking; reorganised technical
  requirements; strengthened data and information control with a new clause on digital systems, artificial intelligence, augmented reality and remote inspection;
  wider validation concept including software used in inspection; nonconforming-inspection handling with impact analysis on result validity.
  Report-clause numbering of the 2026 edition not seen. ENAC also publishes G-ENAC-24 (data integrity guide) with an Annex III for ISO/IEC 17020 (not read).

### ilac-p15-iso17020-application_ilac_2020
- cite: ILAC (2020). ILAC-P15:05/2020 Application of ISO/IEC 17020:2012 for the Accreditation of Inspection Bodies. 17 pp.
- lang: en
- type: standard (accreditation policy, mandatory for ILAC MRA)
- tier: T1
- copyright: FR (© ILAC; reproduction for related purposes encouraged with acknowledgement)
- read-copy: https://www.jsm.gov.my/images/3-accreditation/resources/mibas/document/ILAC_P15_05_2020.pdf (accreditation-body mirror; library/ilac-p15-iso17020-application_ilac_2020.pdf)
- found: 2026-11-08 WebSearch "ISO/IEC 17020:2012 inspection reports and inspection certificates clause 7.4 required content ILAC P15"
- areas: P0-05, P0-01
- summary: Normative notes on applying ISO/IEC 17020. Notes relevant to reports and records: when new technology replaces
  (part of) an existing inspection method (e.g. the human eye), the method must be validated, legal limits and method
  limitations considered, and the body must decide whether the use of the new technology is stated in the inspection
  report and on the scope (7.1.3 n2); records should identify each item of equipment with significant influence on the
  result for each inspection activity (7.3.1 n1); accreditation symbols on reports follow ILAC P8 (7.4.2 n1); electronic
  seals/authorisations require secure, controlled access (8.4.1 n2); verbal work orders must be recorded.
- concepts: inspection report vs inspection certificate; new-technology validation; equipment traceability in records; electronic seal.
- inputs/outputs: Policy notes on report/record content.

## Digital calibration certificates and machine-readable SI

### dcc-xsd_ptb_2024
- cite: Physikalisch-Technische Bundesanstalt (2019–2024). DCC — Digital Calibration Certificate XML Schema Definition, version 3.3.0 (dcc.xsd), importing the D-SI schema (https://ptb.de/si/v2.2.1/SI_Format.xsd) and W3C XML Signature. Repository commit 0e095d2, 2026-09-09.
- lang: en
- type: standard (machine-readable schema by a national metrology institute)
- tier: T1
- copyright: OL:LGPL-3.0-only (README and schema header; file COPYING.LESSER)
- read-copy: https://gitlab.com/ptb/dcc/xsd-dcc (clone: clones/gitlab.com__ptb__dcc__xsd-dcc); documentation https://ptb.de/dcc/v3.3.0/
- found: 2026-11-08 OpenAlex "digital calibration certificate" -> ptb.de/dcc -> gitlab.com/ptb/dcc group listing
- areas: P0-05, P0-06
- summary: XML schema for a machine-readable calibration certificate with four "rings": administrativeData
  (software used to make the DCC, coreData with unique identifier, issue/receipt/performance dates, country and
  language codes, previous-report and amendment/substitution links, calibration laboratory, responsible persons and
  main signer, customer, items with identifications, manufacturer, model, owner, statements), measurementResults
  (used methods, used software, measuring equipment, influence conditions, results as D-SI quantities with optional
  relative uncertainty, measurement metadata), an optional free comment ring and an optional document ring (e.g. an
  embedded human-readable PDF), plus optional XML digital signature.
  Statements carry norm/reference/convention, traceability flag, validity, responsible authority and a conformity value
  from the enumeration pass, fail, conditionalPass, conditionalFail, noPass, noFail.
  The schema notes development funding from EMPIR 17IND02 SmartCom and the GEMIMEG-II project.
- concepts: DCC; D-SI (Digital System of Units); administrativeData; measurementResults; influenceConditions;
  statement of conformity; conditional pass/fail; reportAmendedSubstituted; cryptElectronicSeal/Signature/TimeStamp;
  refType (semantic tags).
- inputs/outputs: Output: XML calibration certificate (DCC), optionally with embedded PDF.
- implementations-mentioned: PTB gitlab group ptb/dcc (ontology-dcc, ontology-d-si, GEMIMEG tool); gitlab1.ptb.de
  projects (dcc-validator, example-dccs, dcclib, dccviewer-js) — not inspected.
- stated-limitations: Schema distributed without warranty; versions are pinned by URL (semantic versioning).
- follow-up: dcc-end-to-end-quality-infrastructure_hackel_2023 (BW); D-SI guide (SmartCom); PDF/A-3 DCC paper (doi:10.1016/j.measen.2021.100282).

### dcc-end-to-end-quality-infrastructure_hackel_2023
- cite: Hackel, S.; Schönhals, S.; Doering, L.; Engel, T.; Baumfalk, R. (2023). The Digital Calibration Certificate (DCC) for an End-to-End Digital Quality Infrastructure for Industry 4.0. Sci 5(1):11. doi:10.3390/sci5010011
- lang: en
- type: journal
- tier: T1
- copyright: BW (publisher licence OL:CC-BY; MDPI returned HTTP 403 to the automated client; not read)
- read-copy: none (blocked)
- found: 2026-11-08 OpenAlex "digital calibration certificate" (55 citations, the most cited DCC overview in the result set)
- areas: P0-05
- summary: Not read. Title and metadata indicate an overview of the DCC concept from PTB and industry partners within the digital quality infrastructure.

### pdfa3-dcc_boschung_2021
- cite: Boschung, G.; Wollensack, M.; Zeier, M.; Blaser, C.; Hof, C.; Stathis, M.; Blattner, P.; Stuker, F.; Basic, N.; Grasso Toro, F. (2021). PDF/A-3 solution for digital calibration certificates. Measurement: Sensors 18:100282. doi:10.1016/j.measen.2021.100282
- lang: en
- type: conference (IMEKO XXIII World Congress proceedings in Measurement: Sensors)
- tier: T2
- copyright: BW (open-access publisher version; ScienceDirect returned HTTP 403 to the automated client; not read)
- read-copy: none (blocked)
- found: 2026-11-08 OpenAlex "digital calibration certificate"
- areas: P0-05, P0-11
- summary: Not read. Title and author list (national metrology institute authors) indicate a DCC approach that embeds
  machine-readable data in an archival PDF/A-3 container alongside the human-readable certificate.

### dcc-industrial-application_nummiluikki_2023
- cite: Nummiluikki, J.; Saxholm, S.; Kärkkäinen, A.; Koskinen, S. (2023). Digital Calibration Certificate in an industrial application. Acta IMEKO 12(1):1-6. doi:10.21014/actaimeko.v12i1.1402
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0
- read-copy: https://acta.imeko.org/index.php/acta-imeko/article/download/1402/2777 (publisher version; library/dcc-industrial-application_nummiluikki_2023.pdf)
- found: 2026-11-08 OpenAlex "digital calibration certificate"
- areas: P0-05
- summary: Proof of concept (NMI, instrument maker/accredited lab, pharmaceutical end user, university, calibration-software
  company) of a fully digital two-link temperature traceability chain using DCC schema v2.4.0: DCC creation by web form
  and by automatic export from a lab database, schema validation, XAdES organisation-level digital seals (eIDAS-compliant),
  cloud transfer platform, signature validation, human-readable rendering via XSLT, and automated import into a
  calibration management system.
  Key finding: two DCCs that were both valid against the universal schema still failed automated import because their
  structures differed, so use-case-specific "good practice" sub-schemas are needed.
- concepts: DCC good-practice subschema; XAdES; digital seal; human-readable view; traceability chain; D-SI.
- reported-results: The PoC worked end to end; stated technical gaps: D-SI did not keep numeric resolution (1.00 stored as 1),
  which affects uncertainty handling; no dedicated DCC field for the calibration/due date of the reference instrument
  (both judged critical by the consortium).
- stated-limitations: Demo PKI only; long-term storage out of scope; chain did not include the end user's process measurements.
- implementations-mentioned: A commercial calibration management system was used at the end user (named in the paper); no internal workings recorded.
- follow-up: D-SI (doi:10.5281/zenodo.3522631); Mustapää doctoral thesis (metrology digitalisation in industrial IoT); GEMIMEG-II.

### dsi-guide_hutzschenreuter_2020
- cite: Hutzschenreuter, D.; Härtig, F.; Heeren, W.; Wiedenhöfer, T.; Forbes, A.; Brown, C.; Smith, I.; Rhodes, S.; Linkeová, I.; Sýkora, J.; et al. (2020). SmartCom Digital System of Units (D-SI) Guide for the use of the metadata-format used in metrology for the easy-to-use, safe, harmonised and unambiguous digital transfer of metrological data, Version 1.3, Second Edition. EMPIR 17IND02 SmartCom deliverable D1. Zenodo. doi:10.5281/zenodo.3816686
- lang: en (Chinese translation: zenodo 4003413)
- type: report
- tier: T1 (EMPIR project output; editors from PTB, NPL, CMI and others)
- copyright: OL:CC-BY-4.0
- read-copy: https://zenodo.org/api/records/3816686/files/2020_07-01_SmartCom_Deliverable_D1_Zenodo-2.pdf/content (library/dsi-guide_hutzschenreuter_2020.pdf, 96 pp.)
- found: 2026-11-08 snowball from dcc-industrial-application_nummiluikki_2023 ref [9]; Zenodo API "Digital System of Units"
- areas: P0-05, P0-06
- summary: Defines the D-SI XML metadata model used by the DCC for any numeric quantity: real quantity with label, value,
  SI unit expressed in a machine-readable unit syntax (e.g. \degreecelsius), optional date-time, and uncertainty as either
  expandedUnc (uncertainty = half-width, coverageFactor, coverageProbability, distribution) or a probabilistic-symmetric
  coverageInterval (standard uncertainty, interval bounds, coverage probability).
  Also models constants (exact or with uncertainty, CODATA), complex quantities (Cartesian/polar), lists and nested lists
  (vectors, matrices) with hyper-ellipsoidal coverage regions and covariance matrices for dependent components,
  and "hybrid" non-SI unit quantities alongside an SI equivalent.
- concepts: D-SI; si:real; si:expandedUnc; si:coverageInterval; si:list; hyper-ellipsoidal coverage region; covariance matrix;
  machine-readable unit identifiers; SI prefixes; non-SI hybrid.
- inputs/outputs: Measured value + uncertainty -> XML quantity element.
- stated-limitations: Per dcc-industrial-application_nummiluikki_2023, D-SI (as used then) did not preserve numeric resolution/trailing zeros.
- follow-up: newer D-SI schema versions (https://ptb.de/si/v2.2.1/SI_Format.xsd); SmartCom constants XSD (zenodo 3690495, licence "other-at").

### digital-reference-material-document_prellwitz_2025
- cite: Prellwitz, M.; Koch, C.; Richter, S.; van de Kreeke, J.; Melzer, M.; Monavari, M. (2025). The Digital Reference Material Document: From Paper Certificates to Interoperable Data Objects in Digital Quality Infrastructure. IMEKO TC-6 International Conference on Metrology and Digital Transformation (M4DConf 2025), Benevento, pp. 360-365.
- lang: en
- type: conference
- tier: T2
- copyright: FR (IMEKO proceedings, free to read; no licence stated in the text extracted)
- read-copy: https://imeko.org/publications/tc6-2025/IMEKO-TC6-2025-067.pdf (publisher version; library/digital-reference-material-document_prellwitz_2025.pdf)
- found: 2026-11-08 WebSearch "digital material certificate standard machine-readable inspection certificate EN 10168 ..."
- areas: P0-05, P0-09
- summary: BAM project turning reference-material certificates/documents (ISO 33401 content) into XML "DRMD" objects
  built on the DCC approach and D-SI. Schema containers: administrativeData (identifiers, validity period, producer),
  materials (description, minimum sample size, materialClass tags to external taxonomies), materialsPropertiesList
  (property values with D-SI units and uncertainties), statements (intended use, storage, commutability and other
  ISO 33401 clauses), comment, document (embedded binaries) and multiple XML-DSig signatures for integrity and accreditation.
  Toolkit: XSD v0.2.0, XSLT to human-readable HTML, validated examples, prototype online authoring tool; planned modular
  "D-X" schema family and Asset Administration Shell submodel templates (IDTA working group "Digital Quality Documents");
  discusses W3C verifiable credentials, eIDAS and data spaces for trust.
- concepts: DRMD; ISO 33401; digital quality infrastructure (DQI); D-X modular schema; AAS submodel; verifiable credentials.
- inputs/outputs: RM certificate content -> XML document with human-readable rendering.
- stated-limitations: Data modelling ongoing (v0.2.0); integrity, issuer identity and sovereign sharing still open.
- follow-up: PTB Digital Certificate of Conformity (D-CoC, https://www.dmet.ptb.de/d-coc); IDTA digital quality documents submodels; NIST digital RM certificate paper (TC6 2022).

### digital-certificate-of-conformity_ptb_2026
- cite: Physikalisch-Technische Bundesanstalt (accessed 2026-11-08). Digital Certificate of Conformity (D-CoC). Web page, https://www.dmet.ptb.de/d-coc ; specification documents hosted on the EU CIRCABC NoBoMet information page (not opened).
- lang: en
- type: web
- tier: T3 (national metrology institute project page)
- copyright: FR
- read-copy: https://www.dmet.ptb.de/d-coc (via WebFetch summary)
- found: 2026-11-08 WebSearch "digital material certificate standard machine-readable inspection certificate ..."
- areas: P0-05
- summary: Modular, machine-readable XML schema for conformity-assessment results under ISO/IEC 17065, combining
  administrative data with test-confirmed data for downstream use (declarations of conformity, market surveillance);
  first profiles for legal metrology (D-CoC M) and explosion protection (D-CoC Ex); developed since 2021 in a NoBoMet
  project group, focused so far on EU-type examination certificates; piloted in the QI-Digital hydrogen refuelling
  station project; intended to be submitted as a draft standard. Schema version, hosting and licence not stated on the page.
- concepts: D-CoC; ISO/IEC 17065; EU-type examination certificate; QI-Digital; NoBoMet.
- follow-up: CIRCABC D-CoC specification (check access); QI-Digital publications.

## Measurement management records

### iso-10012_iso_2026
- cite: ISO 10012:2026 Quality management — Requirements for measurement management systems (2nd edition, 2026-02; current; cancels and replaces ISO 10012:2003 "Measurement management systems — Requirements for measurement processes and measuring equipment"); EN ISO 10012:2026
- copyright: PW
- scope: Requirements for a measurement management system that gives confidence in the validity and reliability of
  measurement results, covering measurement processes and metrological confirmation of measuring equipment; the 2026
  edition is described by BSI as an auditable type-A management-system standard, with annexes (per secondary summaries) on
  calibration-interval optimisation, measurement uncertainty, and decision rules / measurement decision risk.
  Specific record clauses not visible in public pages.
- governs: Records of metrological confirmation (calibration status, intervals, uncertainty, decision rules) that back each
  reported measurement result; equipment-level traceability records.
- related: ISO 10012:2003 (withdrawn); ISO/IEC 17025:2017; ISO 9001:2015 clause 7.1.5; policy-uncertainty-calibration_ilac_2020 (P0-06); ISO 14253-1 (P0-06).
- source-of-info: https://www.iso.org/standard/85864.html (403 to automated client) ; https://www.evs.ee/en/evs-en-iso-10012-2026 ; https://knowledge.bsigroup.com/products/quality-management-requirements-for-measurement-management-systems ; https://blog.ansi.org/ansi/iso-10012-2026-measurement-management-systems/
- purchase: ISO, ANSI, BSI, EVS; price not checked on 2026-11-08.

## SPC data exchange

### measurement-devices-same-language_radeck_2017
- cite: Radeck, M. (2017). Do our measurement devices speak the same language? 18th International Congress of Metrology (CIM 2017), paper 09004. doi:10.1051/metrology/201709004
- lang: en
- type: conference
- tier: T2
- copyright: BW (open-access conference proceedings; publisher site returned HTTP 403 to the automated client; not read)
- read-copy: none (blocked)
- found: 2026-11-08 OpenAlex search "AQDEF"
- areas: P0-05
- summary: Not read. Returned by an "AQDEF" search; title indicates a discussion of data-format interoperability between
  measuring devices and quality-data systems. Author affiliation not given in OpenAlex; check § 4.3 on reading
  (must be a standards/format discussion, not a product description).

### suitable-measurement-processes-valid-information_dietrich_2019
- cite: Dietrich, E. (2019). Geeignete Messprozesse – Valide Informationen. tm – Technisches Messen 86(s1). doi:10.1515/teme-2019-0104
- title-orig: Geeignete Messprozesse – Valide Informationen (English: Suitable measurement processes – valid information)
- lang: de
- type: journal
- tier: T1
- copyright: PW (closed access per OpenAlex)
- found: 2026-11-08 OpenAlex search "AQDEF"
- areas: P0-05, P0-06
- summary: Not read. Returned by an "AQDEF" search; title indicates measurement-process capability and the validity of
  quality data. Same § 4.3 caveat as above.

## Defence and government report formats

### test-inspection-report-did_dod_1997
- cite: US Department of Defense (1997). DI-NDTI-80809B Data Item Description: Test/Inspection Report. Approval 1997-01-24, OPR F/AFMC-DCJP, AMSC F7231; supersedes DI-NDTI-80809A and DI-MISC-80653. Distribution Statement A (public release). Current status not checked in ASSIST.
- lang: en
- type: standard (government data item description)
- tier: T1
- copyright: PD (US government work; Distribution A)
- read-copy: https://webarchive.library.unt.edu/web/20130213222940id_/http://www.landandmaritime.dla.mil/downloads/small_business/DI_NDTI_80809B.pdf (web-archive copy of DLA Land and Maritime download; library/test-inspection-report-did_dod_1997.pdf, scanned with OCR errors)
- found: 2026-11-08 WebSearch "Data Item Description DI-QCIC first article inspection report DID content format"
- areas: P0-05, P0-01
- summary: Content and format instructions for a contractor test/inspection report used for developmental, qualification and
  acceptance testing, explicitly including first article acceptance tests. Contractor format is acceptable.
  Required content: cover/title data (date, report number, contractor and entity code, contract/CLIN, type of
  test/inspection, item identification, period, requiring activity, security classification); table of contents;
  objectives; full item identification (nomenclature, NSN, model/part/serial, item type, lot, engineering changes,
  specification, manufacture date); requirements correlated to contract with acceptance limits and environmental criteria;
  summary with deviations and corrective actions; referenced documents (prior reports, plans, prior certifications,
  record location, input parameters); test equipment list (nomenclature, model, serial, maker, calibration status,
  accuracy data); setup (orientation of item, equipment, sensors); procedure; raw recorded data; results matrices against
  requirements with calculation examples and anomaly discussion; conclusions separating objective and subjective;
  recommendations (pass/fail, disposition); signed certifications (performed per plan and results true; requirements not
  tested but previously validated, with method; pass/fail statement) with government witnesses.
- concepts: data item description (DID); CDRL; first article acceptance test; certification of results; contractor format.
- inputs/outputs: Report outline for government-contract inspection results.
- stated-limitations: Scanned 1997 form; whether a later revision (C) exists was not checked (ASSIST not queried).
- follow-up: ASSIST quick search for current DI-NDTI-80809 revision and any first-article DID (DI-T-5329 cited in MIL-C-21049F).

## Medical-device and electronic-record requirements

### cfr21-part11-electronic-records_fda_2026
- cite: US FDA. 21 CFR Part 11 Electronic Records; Electronic Signatures (eCFR text retrieved for 2026-11-01).
- lang: en
- type: standard (federal regulation)
- tier: T1
- copyright: PD
- read-copy: https://www.ecfr.gov/api/versioner/v1/full/2026-11-01/title-21.xml?part=11 (library/cfr21-part11-electronic-records_fda_2026.xml and .txt)
- found: 2026-11-08 eCFR versioner API (part=11)
- areas: P0-05, P0-11, P0-01
- summary: Requirements for electronic records and signatures accepted by FDA in place of paper.
  Closed-system controls (§ 11.10): system validation and ability to detect altered records; accurate, complete human-readable
  and electronic copies; protected retrieval through the retention period; access limits; secure computer-generated
  time-stamped audit trails that do not obscure earlier entries; operational sequencing checks; authority and device checks;
  trained personnel; accountability policies; documentation change control.
  Open systems add encryption and digital signature standards (§ 11.30).
  Signed records must show printed signer name, date/time and meaning of the signature (review, approval, responsibility,
  authorship), also in any human-readable rendering (§ 11.50); signatures must be linked so they cannot be excised or copied (§ 11.70).
- concepts: electronic record; electronic signature; audit trail; closed vs open system; signature manifestation; record/signature linking.
- inputs/outputs: Requirements on the electronic form of inspection reports and their signatures.

## CT and NDT report clauses

### iso-15708-3_iso_2025
- cite: ISO 15708-3:2025 Non-destructive testing — Radiation methods for computed tomography — Part 3: Operation and interpretation (2nd edition 2025, current; replaces ISO 15708-3:2017, withdrawn 2025-06-25 per a reseller; EN ISO 15708-3)
- copyright: PW
- scope: Outline of CT system operation and interpretation of results so the operator can choose suitable parameters for
  computed axial tomography (translational tomography and tomosynthesis excluded); the operational procedure starts from a
  target-oriented definition of the test and measurement tasks (size and type of features/defects to verify).
  The 2025 revision corrects and reorders clause 5. Content of any test-report/documentation clause not visible in public pages.
- governs: CT inspection/measurement procedure and (presumably) its documentation; report clause to be confirmed by reading the standard.
- related: ISO 15708-1 (terminology), -2 (principles, equipment, samples), -4 (qualification); ASTM E1570; VDI/VDE 2630 series (P0-07).
- source-of-info: https://standards.iteh.ai/catalog/standards/iso/a970eac7-18fd-4082-b5bb-5ff3a193779c/iso-15708-3-2025 ; https://www.evs.ee/en/iso-15708-3-2017 ; https://committee.iso.org/standard/72257.html
  ; Slovak portal STN EN ISO 15708-3:2025 (https://normy.normoff.gov.sk/norma/141107/, preview /nahlad read 2026-11-09:
  library/iso-15708-3-operation-interpretation-preview_iso_2025.pdf, front matter and contents only).
- update 2026-11-09 (snowball): the contents list shows a clause 5.4 "Records and reports" (p. 13) next to 5.2 suitability of testing
  and 5.3 interpretation and acceptance criteria; clause 4.5 splits analysis into feature/defect testing (4.5.2) and dimensional testing (4.5.3).
  The report clause text itself is beyond the preview (PW). 32 pp.; STN publication 2025-10-01.
- purchase: ISO and national bodies; price not checked on 2026-11-08.

## Material and product inspection documents

### en-10204_cen_2004
- cite: EN 10204:2004 Metallic products — Types of inspection documents (current; national adoptions e.g. BS EN 10204:2004, DIN EN 10204:2005-01, SN EN 10204:2004)
- copyright: PW
- scope: Defines the types of inspection document supplied to the purchaser with deliveries of metallic products (plates,
  sheets, bars, forgings, castings and others), to be used with product specifications: type 2.1 declaration of compliance
  with the order (no test results), type 2.2 test report with results of non-specific inspection, type 3.1 inspection
  certificate with specific-inspection results validated by the manufacturer's inspection representative independent of
  production, type 3.2 additionally validated by the purchaser's representative or an inspector named in official regulations.
  The 2004 edition merged the 1991 types 3.1.A/B/C and 3.2 into 3.1 and 3.2 and dropped type 2.3.
  Public summaries disagree on applicability to non-metallic products.
- governs: Certificate type and validation level of material/product inspection documents that accompany FAI materials
  evidence (cf. AS9102 Form 2 certificate of conformance numbers).
- related: EN 10168 (content of steel inspection documents); ISO 10474 (withdrawn international counterpart); as9102-forms_iaqg_2020 (Form 2).
- source-of-info: https://standards.iteh.ai/catalog/standards/cen/541961b2-83a5-4190-a21e-97d523a891e0/en-10204-2004 ; https://insights.snv.ch/en/page/metallic-products-types-of-inspection-documents-sn-en
- purchase: CEN national members; price not checked on 2026-11-08.

### en-10168_cen_2004
- cite: EN 10168:2004 Steel products — Inspection documents — List of information and description (current, confirmed 2019 per a reseller; a revision prEN 10168 rev is listed as in preparation)
- copyright: PW
- scope: Lists and describes the information that may be given in inspection documents for iron and steel products
  supplied per EN 10021 and EN 10204, grouped by information type (commercial transaction and parties, product
  description, inspection, tests, validation); it lists content and does not define an electronic format (machine-readable
  representation provided separately by idta-02032-inspection-documents-steel_idta_2025).
- governs: Field content of steel material certificates accompanying parts (materials evidence in FAI).
- related: en-10204_cen_2004; EN 10021; idta-02032-inspection-documents-steel_idta_2025.
- source-of-info: https://standards.iteh.ai/catalog/standards/cen/c26d851f-da68-4838-97bb-c27e3d46edb1/en-10168-2004 ; https://genorma.com/en/standards/pren-10168-rev ; https://www.boutique.afnor.org/en-gb/standard/nf-en-10168/steel-products-inspection-documents-list-of-information-and-description/fa103084/24334
- purchase: CEN national members (AFNOR, DIN Media, BSI); price not checked on 2026-11-08.

## Electronics / automatic test results

### ieee-1636-1-simica-test-results_ieee_2018
- cite: IEEE Std 1636.1-2018 Software Interface for Maintenance Information Collection and Analysis (SIMICA): Exchanging Test Results and Session Information via XML and OWL (2013 edition adopted as IEC 61636-1:2016; 2018 edition adopted as IEC 61636-1:2021; current). Part of the ATML family (IEEE 1671 and 1671.x, IEEE 1641).
- copyright: PW (free publisher previews of IEC 61636-1 front matter at iteh)
- scope: Exchange format (XML schemas such as TestResults and TestResultsCollection, plus an OWL ontology in 2018) for data
  produced when a unit under test is run through a test program in an automatic test environment, aimed at analysing the
  effectiveness of test and diagnostic processes.
- governs: Results/report format for automated test of electronics and systems (adjacent industry pattern for per-item results with session traceability).
- related: IEEE 1671 ATML; IEC 61636-1:2016 and :2021; qif3-results-statistics-schema_dmsc_2018 (dimensional counterpart).
- source-of-info: https://cdn.standards.iteh.ai/samples/105237/07c57b9136fb489c8e8089725a6d2837/IEC-61636-1-2021.pdf ; https://standards.iteh.ai/catalog/standards/iec/5cda51fd-15cf-4755-9a3c-b834acaf72ae/iec-61636-1-2021 ; https://arxiv.org/abs/2404.03769
- purchase: IEEE / IEC; price not checked on 2026-11-08.

## Asset Administration Shell (AAS) submodels for quality data

### idta-02049-quality-control-machining_idta_2025
- cite: Industrial Digital Twin Association (2025). IDTA 02049 Quality Control for Machining, Version 1.0 (2025-12-02). Submodel Template of the Asset Administration Shell. 46 pp.
- lang: en
- type: standard (consortium specification)
- tier: T2
- copyright: OL:CC-BY-4.0 (repository admin-shell-io/submodel-templates licence)
- read-copy: https://raw.githubusercontent.com/admin-shell-io/submodel-templates/main/published/Quality%20Control%20for%20Machining/1/0/IDTA%2002049_Submodel_QualityControlForMachining.pdf (library/idta-02049-quality-control-machining_idta_2025.pdf; template also as .aasx and .json)
- found: 2026-11-08 snowball from digital-reference-material-document_prellwitz_2025 (IDTA digital quality documents) -> GitHub API listing of published submodel templates
- areas: P0-05, P0-03
- summary: AAS submodel for part-specific quality-control data in cyclic production, focused on turning, milling and
  drilling but with a process-independent section. Defines quality-feature definitions (linear features with nominal,
  upper/lower tolerance and tolerance norm; attributive features with OK/NOK attribute lists; geometric features with a
  GPS tolerance-zone description; inspection-relevant flags), production job/machine/tool context, and metrology job
  results: per measurement, references to the feature definition, the testing device and the part, actual value or
  attribute and in/out-of-spec result, optional deviation, min/max and standard deviation (with a flag when data are
  aggregated over a lot/series), an optional list of raw measured values, or a link to an external file of original
  measurements. Properties are meant to be identified via ECLASS/IEC CDD dictionaries and aligned with the OPC UA
  machinery companion specification (VDMA 40001-3) job order and response data.
- concepts: AAS; submodel template; SubmodelElementCollection; ECLASS; IEC CDD; quality feature; MetrologyJobResults;
  MetrologyData; DataAggregatedFromSeries; GPS_ToleranceZone; OPC UA machinery.
- inputs/outputs: Feature definitions + measurement results + production context -> AAS submodel (JSON/AASX).
- stated-limitations: Focus on machining; measurement uncertainty is mentioned only for measuring-device range
  (no per-result uncertainty element was found in the text extracted).
- follow-up: IDTA "Digital Quality Documents Part 1 Core Elements" (folder present, content not yet listed); VDMA 40001-3.

### idta-02032-inspection-documents-steel_idta_2025
- cite: Industrial Digital Twin Association (2025). IDTA 02032 Inspection Documents of Steel Products, Version 1.0 (May 2025). Submodel Template of the Asset Administration Shell. 28 pp.
- lang: en
- type: standard (consortium specification)
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: https://raw.githubusercontent.com/admin-shell-io/submodel-templates/main/published/Inspection%20Documents%20of%20Steel%20Products/1/0/IDTA%2002032-1-0_Submodel%20Inspection%20Documents%20of%20Steel%20Products.pdf (library/idta-02032-inspection-documents-steel_idta_2025.pdf)
- found: 2026-11-08 GitHub API listing of admin-shell-io/submodel-templates/published
- areas: P0-05
- summary: Machine-readable representation of steel inspection documents (material certificates) following EN 10204:2004
  (document types) and EN 10168:2004 (content): manufacturer and customer, order data, product specification,
  mechanical test results, chemical analysis and validation information, exchanged as an AAS submodel from supplier to
  OEM for direct ingestion into quality and production systems.
- concepts: digital material certificate; EN 10168 information groups; AAS submodel.
- inputs/outputs: Material certificate data -> AAS submodel.
- follow-up: en-10204_cen_2004; EN 10168:2004 (PW).

### idta-02065-digital-quality-documents_idta_2026
- cite: Industrial Digital Twin Association (2026). IDTA 02065-1 Submodel Digital Quality Documents — Part 1: Core elements, Version 1.0 (March 2026). Submodel Template of the Asset Administration Shell. 27 pp.
- lang: en
- type: standard (consortium specification)
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: https://raw.githubusercontent.com/admin-shell-io/submodel-templates/main/published/Digital%20Quality%20Documents/Part%201%20Core%20Elements/1/0/IDTA%2002065-1_Submodel_DigitalQualityDocuments-part-1.pdf (library/idta-02065-digital-quality-documents_idta_2026.pdf)
- found: 2026-11-08 GitHub API listing (snowball from DRMD paper's IDTA working group)
- areas: P0-05
- summary: AAS submodel for "quality documents" — machine-readable certificates and reports stating conformity of an asset
  (calibration per ISO/IEC 17025, type approval per ISO/IEC 17065, explosion protection and similar), one submodel instance
  per document/statement, possibly several per asset, some relating to the product type rather than the instance.
  Inspired by and semantically linked to the DCC namespace, plus ECLASS/IEC CDD; inherits document identification and
  classification from IDTA 02004 Handover Documentation. Part 1 covers core elements common to the ISO/IEC 170xx family;
  later parts are planned for conformity assessment, reference materials, testing and verification.
- concepts: digital quality document (DQD); conformity statement; ISO/IEC 170xx; handover documentation; DCC namespace reuse.
- inputs/outputs: Certificate/report metadata and conformity statements -> AAS submodel.
- follow-up: later DQD parts (testing, verification); dcc-xsd_ptb_2024.


### ecss-e-st-10-02c-rev1-verification_ecss_2018
- cite: ECSS-E-ST-10-02C Rev.1 (2018-02-01) Space engineering — Verification. Noordwijk: ESA Requirements and Standards Division for ECSS. 51 pp. (current at download)
- lang: en
- type: standard
- tier: T1
- copyright: FR (© ESA for the members of ECSS; free download from ecss.nl without login; PDF permits print and copy)
- read-copy: https://ecss.nl/wp-content/uploads/2018/02/ECSS-E-ST-10-02C-Rev.1(1February2018).pdf (issuer; library/ecss-e-st-10-02c-rev1-verification_ecss_2018.pdf)
- found: 2026-11-09 snowball from ecss-q-st-20c-rev2-quality-assurance_ecss_2018 (P0-01; EIDP DRD refers to verification documents) and B1 scope addition "space ECSS"
- areas: P0-05, P0-01
- summary: Space verification standard whose normative annexes are document requirements definitions (DRDs) for the verification plan,
  verification control document (VCD), test report, review-of-design report, inspection report and verification report.
  The inspection-report DRD asks for: product configuration data of the inspected item; per requirement the link to the VCD,
  traceability to documents used, inspection event location and date, expected finding, conformance or deviation with references,
  signature and date; comparison with requirements; and a verification close-out judgement.
  The inspection report may be embedded in the test report when inspection is combined with testing.
- concepts: DRD (document requirements definition), VCD, verification matrix, verification close-out, status of compliance (yes/no/partial),
  close-out status (open/closed), as-run procedure, inspection as a verification method, NCR, RFD (request for deviation), NRB.
- inputs/outputs: requirements list with methods/levels/stages -> per-requirement evidence references and compliance/close-out status.
- stated-limitations: DRDs define content, not layout or file format; VCD is a living document phased with the life-cycle.
- follow-up: ECSS-E-ST-10-03 (testing: test specification/procedure DRDs); ECSS-Q-ST-20C Annex B EIDP and Annex D CoC DRDs (entry in P0-01);
  ECSS-Q-ST-10-09 (nonconformance control; NCR DRD); ECSS-E-ST-10 Annex S.

### ecss-q-st-70-15c-non-destructive-testing_ecss_2021
- cite: ECSS-Q-ST-70-15C (2021-05-01) Space product assurance — Non-destructive testing. Noordwijk: ESA Requirements and Standards Division for ECSS. 124 pp. (current at download)
- lang: en
- type: standard
- tier: T1
- copyright: FR (© ESA for the members of ECSS; free download from ecss.nl without login; PDF permits print and copy)
- read-copy: https://ecss.nl/wp-content/uploads/2021/03/ECSS-Q-ST-70-15C(1May2021).pdf (issuer; library/ecss-q-st-70-15c-non-destructive-testing_ecss_2021.pdf)
- found: 2026-11-09 ecss.nl product-assurance active-standards list (B1 scope additions "space ECSS" and "NDT report clauses")
- areas: P0-05, P0-10, P0-07
- summary: Space NDT standard with normative DRDs for the NDT plan, NDT report (Annex B), NDT procedure and eddy-current instruction.
  The NDT report DRD lists about 19 general items: procedure/plan reference; environment (date, place, facility, temperature, humidity, illumination);
  object description (part ID, classification, dimensions, material, quantity, batch, surface condition, manufacturing stage);
  instruments (maker, model), calibration status, consumables, critical zones, standard vs special fracture-control NDT classification,
  registration level, acceptance criteria (indications above registration level and above acceptance level), appraisal of indications,
  any crack-like discontinuities regardless of size, rejected-object details (description, location, size of discontinuities),
  inspector name, qualification level and signature, applied software and its version, data storage, anomalies.
  Method-specific items follow; for radiography it defers to ASTM E1742 or EN ISO 17636-1/-2 documentation clauses.
  It permits a stamped chart instead of a report when nothing is found, and a simplified procedure such as a certificate with a digital stamp.
  CT is named for castings (to ASTM E1814 or EN ISO 15708-2/-4) and composites (ASTM E1814 or EN ISO 15708-2); EN 13068-3 is cited for CT in general RT.
- concepts: NDT report DRD, registration level vs acceptance level, appraisal of indications, standard/special fracture-control NDT,
  Level 3 approval of release with indication, POD demonstration in qualification reports, digital stamp, software version recording.
- inputs/outputs: inspection data plus object/equipment/personnel metadata -> NDT report with indications appraised against criteria.
- stated-limitations: layout may follow the EN ISO 3452-1 Annex C example; restrictions on documenting proprietary processes are agreed between supplier and customer.
- follow-up: EN ISO 3452-1:2013 Annex C (report layout example); EN ISO 17636-1/-2 and ISO 17635 report clauses (P0-10 holds 17635);
  ECSS-Q-ST-10-09 (NCR DRD); EN 13068-3 (CT, older); ASTM E1742, E1814 (designation only).

### ecss-q-st-70-80c-metallic-pbf-space_ecss_2021
- cite: ECSS-Q-ST-70-80C (2021-07-30) Space product assurance — Processing and quality assurance requirements for metallic powder bed fusion technologies for space applications. Noordwijk: ESA-ESTEC for ECSS. 88 pp. (current at download)
- lang: en
- type: standard
- tier: T1
- copyright: FR (© ESA for the members of ECSS; free download from ecss.nl without login)
- read-copy: https://ecss.nl/wp-content/uploads/2021/08/ECSS-Q-ST-70-80C(30July2021).pdf (issuer; library/ecss-q-st-70-80c-metallic-pbf-space_ecss_2021.pdf)
- found: 2026-11-09 ecss.nl product-assurance active-standards list (B1 scope additions "space ECSS" and "additive build reports")
- areas: P0-05, P0-10, P0-01
- summary: Space requirements for metal powder-bed-fusion parts with normative DRDs for the documents of an AM programme:
  preliminary manufacturing concept review, AM procedure (AMP), AM verification plan and report (AMVR), hardware fabrication procedure (HFP),
  hardware production report (HPR), prototype verification plan and report (PVR) and powder management plan.
  The HPR lists: reference to the HFP, witness-specimen test results, NDT results, reference to the shop traveller, NCR and request-for-waiver references.
  The AMVR and PVR list: AMP reference, quantity and shape of samples, test description, results, analysis, acceptance criteria and a PASS/FAIL conclusion.
  X-ray CT is required (100 % on prototypes and, depending on safety class, on flight parts) to detect internal defects per ASTM E1570 and E1441;
  a note states CT can also give porosity level and defect size, shape and location, and that voxel size should let the smallest acceptable defect span at least two voxels.
- concepts: AMP, HFP, HPR, AMVR, PVR, PMCR, build job configuration, witness specimens, shop traveller, safety class (1.1, 1.2, 2, 3), RFW.
- inputs/outputs: build job and witness/NDT results -> production report per hardware item; verification report with PASS/FAIL.
- materials/conditions: metallic laser/electron-beam powder bed fusion for space hardware.
- stated-limitations: X-ray CT may be replaced by 2D X-ray if agreed; customised or destructive tests where CT is not technically feasible.
- follow-up: ISO/ASTM 52901, 52904, 52920, 52930 (AM part and process qualification reporting); NASA-STD-6030 (in P0-10); ASTM E1570/E1441 (designation only; P0-07).

## Sector forms and report clauses (snowball 2026-11-09)

### en-15085-5-railway-welding-inspection-documentation_cen_2023
- cite: EN 15085-5:2023 Railway applications — Welding of railway vehicles and components — Part 5: Inspection, testing and documentation (current; supersedes EN 15085-5:2007; STN EN 15085-5 published 2023-07-01, 20 pp.)
- copyright: PW
- scope: Inspection and testing of welds in railway vehicle manufacture (destructive and NDT), personnel for visual and other NDT,
  and the documentation issued to declare conformity of welded products. The contents list a first article inspection clause (4.8)
  with 4.8.2 FAI requirements and 4.8.3 FAI documentation requirements, a documentation clause (6), non-conformance management (7) and traceability (8).
  The 2023 edition removed the former declaration-of-conformity clause and Annex A and revised the documentation clause.
- governs: FAI and conformity documentation for welded railway components; NDT type and extent.
- related: EN 15085-1 to -6; EN ISO 3834-5 (welding quality documents, normative reference); ISO 22163 (P0-01); IRIS Guideline 2 on FAI (2012, not used: only seen on document-sharing sites).
- source-of-info: https://normy.normoff.gov.sk/norma/136964/ ; preview read 2026-11-09 (front matter, contents, foreword, scope): library/en-15085-5-railway-welding-inspection-documentation-preview_cen_2023.pdf
- purchase: national standards bodies (STN, DIN Media, BSI); price not checked.

### cfr10-part50-appb-qa-criteria_nrc_2026
- cite: US NRC. 10 CFR Part 50 Appendix B — Quality Assurance Criteria for Nuclear Power Plants and Fuel Reprocessing Plants (eCFR text retrieved for 2026-11-01).
- lang: en
- type: standard (federal regulation)
- tier: T1
- copyright: PD
- read-copy: https://www.ecfr.gov/api/versioner/v1/full/2026-11-01/title-10.xml?part=50&appendix=Appendix%20B%20to%20Part%2050 (library/cfr10-part50-appb-qa-criteria_nrc_2026.xml, .txt)
- found: 2026-11-09 snowball from ip-43004-commercial-grade-dedication_nrc_2023 (P0-01; cites 10 CFR 50 App. B) and B1 scope addition "nuclear"
- areas: P0-05, P0-01, P0-11
- summary: Eighteen QA criteria for US nuclear plants. Criterion X (inspection) requires inspection by people other than those who did the work,
  inspection or process monitoring per work operation, and hold points marked in documents. Criterion XII covers calibration of measuring equipment;
  criterion XIV covers indicating inspection status on items (stamps, tags, labels, routing cards).
  Criterion XVII (QA records) sets the minimum content of inspection and test records: identification of the inspector or data recorder,
  type of observation, results, acceptability, and action taken on deficiencies; records must be identifiable and retrievable, with retention
  duration, location and responsibility defined by the applicant.
- concepts: QA records, inspection and test records, hold points, inspection status, independent inspection, record retention.
- inputs/outputs: inspection activity -> record with inspector id, observation type, result, acceptability, deficiency action.
- stated-limitations: criteria are requirements on a QA programme, not report layouts; implementing detail sits in ASME NQA-1 (endorsed via NRC RG 1.28).
- follow-up: ASME NQA-1 Requirement 17 (QA records) and Requirement 10 (inspection) (PW); NRC RG 1.28; ASME BPVC Section III data report forms (PW).

### asme-nqa-1-nuclear-qa_asme_2024
- cite: ASME NQA-1-2024 Quality Assurance Requirements for Nuclear Facility Applications (published 2024-07-24; current)
- copyright: PW
- scope: QA programme requirements and guidance for siting, design, construction, operation and decommissioning of nuclear facilities.
  Part I has 18 requirements derived from the 18 criteria of 10 CFR 50 Appendix B; Requirement 17 is "Quality Assurance Records" and Requirement 10 "Inspection".
  An ANSI summary says the 2024 edition revised Requirement 2 including its records subpart (content not seen).
- governs: nuclear inspection and test records, record retention and retrievability.
- related: cfr10-part50-appb-qa-criteria_nrc_2026; NRC RG 1.28 (endorsement); ip-43004-commercial-grade-dedication_nrc_2023 (P0-01).
- source-of-info: https://www.asme.org/codes-standards/find-codes-standards/quality-assurance-requirements-for-nuclear-facility-applications ; https://blog.ansi.org/ansi/asme-nqa-1-2024-nuclear-facility-applications/ (search-result summaries only)
- purchase: ASME and resellers; price not checked.

### iogp-jip33-quality-requirements-specifications_iogp_2022
- cite: IOGP JIP33 (2019–2026). Quality Requirements Specifications (QRS, IOGP S-6xxQ / S-7xxQ series, e.g. S-616Q line pipe v2022-08, S-619Q unfired fusion-welded pressure vessels v2022-04, S-708Q subsea pipeline valves v2026-03, S-729Q control valves v2022-05), with companion supplementary specifications (S-xxx), information requirements specifications (IRS, S-xxxL) and data sheets; plus IOGP Report 795 JIP33 Quality Requirements Specification Implementation Guide (v1.00, 2022-12-05).
- copyright: RW
- scope: Oil-and-gas procurement specifications per equipment type. Search summaries state that each QRS sets manufacturer quality-system, purchaser inspection
  and traceability requirements, requires quality plans and inspection and test plans (ITPs) with stated content, and is used together
  with an IRS that lists the documents and records to be delivered (the expected home of manufacturing record book / final documentation requirements). Not read.
- governs: inspection and test plans, inspection points, delivered documentation in oil-and-gas equipment supply.
- related: API Spec Q1 (oil-and-gas QMS, PW; not yet entered); EN 10204 / ISO 10474 inspection documents (en-10204_cen_2004).
- source-of-info: https://idms.iogp.org/Documents/1147 (download form asks for name, company, email, country); search-result listings of iogp.org/bookstore QRS PDF links.
- purchase: free of charge after entering personal details (identity required -> RW); direct QRS PDF links redirected to the portal home page on 2026-11-09.

### api-spec-q1-oil-gas-qms_api_2023
- cite: API Specification Q1, Specification for Quality Management System Requirements for Manufacturing Organizations for the Petroleum and Natural Gas Industry, 10th edition (2023-09; Errata 1 2023-10; later errata and addenda listed by a reseller, not verified)
- copyright: PW
- scope: Sector QMS for manufacturers supplying the petroleum and natural gas industry, aligned with ISO 9001:2015 in the 10th edition.
  Secondary sources state that procedures must define inspection and test methods, frequency and responsible parties,
  and that the record retention period rose from 5 years (9th edition) to 10 years.
- governs: inspection/test records and retention in oil-and-gas manufacturing; API Monogram licensing (Annex A).
- related: iogp-jip33-quality-requirements-specifications_iogp_2022; iso-9001-qms-requirements_iso_2015 (P0-01); ISO 29001 (oil and gas QMS, not checked).
- source-of-info: https://www.api.org/news-policy-and-issues/news/2023/09/18/api-releases-10th-edition-of-api-spec-q1 ; https://worldoil.com/news/2024/2/1/api-specification-q1-the-significance-of-the-new-10th-edition (trade press summary)
- purchase: API and resellers; price not checked.

### ipc-electronics-data-exchange-traceability-standards_ipc
- cite: IPC (Association Connecting Electronics Industries) data-exchange and traceability standards relevant to inspection-result output, recorded by designation and title only (editions not verified; no IPC page, preview or text read, § 4.4):
  IPC-2591 Connected Factory Exchange (CFX); IPC-1782 Standard for Manufacturing and Supply Chain Traceability of Electronic Assemblies;
  IPC-2547 Sectional Requirements for Shop-Floor Equipment Communication Messages (CAMX) for Printed Circuit Board Test, Inspection and Rework;
  IPC-2581 Generic Requirements for Printed Board Assembly Products Manufacturing Description Data and Transfer Methodology.
- copyright: PW; use-restriction (IPC 2024 AI statement; see P0-10 excluded.md line for IPC standards generally) — human-read only
- scope: Not recorded (IPC pages and texts not read). Designations come from general knowledge of the electronics domain and are listed so the orchestrator can place them in PAYWALLED.md "Human-read only".
- governs: machine-to-machine messages carrying test/inspection results (IPC-2591, IPC-2547) and traceability records (IPC-1782) in electronics assembly.
- related: ieee-1636-1-simica-test-results_ieee_2018 (IEEE/IEC test-results XML); ipc-electronics-acceptability-standards_ipc_2024 (P0-10); ecss-q-st-70-61c-high-reliability-assembly_ecss_2022 (P0-10).
- source-of-info: none read (designation only).
- purchase: IPC and resellers; not checked.

### am-common-data-dictionary-model_kuan_2024
- cite: Kuan, A.; Aggour, K.S.; Li, S.; Lu, Y.; Mohr, L.; Kitt, A.; Macdonald, H. (2024). A Common Data Dictionary and Common Data Model for Additive Manufacturing. Integrating Materials and Manufacturing Innovation 13(1):105-119. doi:10.1007/s40192-024-00341-x
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (also marked as a US Government work)
- read-copy: https://link.springer.com/content/pdf/10.1007/s40192-024-00341-x.pdf (publisher version; library/am-common-data-dictionary-model_kuan_2024.pdf)
- found: 2026-11-09 OpenAlex search "additive manufacturing common data dictionary" (B1 scope addition "additive build reports")
- areas: P0-05, P0-11, P0-04
- summary: Describes a community AM common data dictionary (AM-CDD, about 830 data items in 15 concept buckets such as AM system, build, material,
  process control, process data, part design; each with definition, data type, preferred unit, value set and related standards),
  whose process-agnostic part became ASTM F3490-21 (data pedigree), and a common data model (AM-CDM) built on it with six modules:
  base, material, system, process, build and test-inspection-characterization (TIC).
  The TIC class records testing facility (hardware model, software version, calibration schedule), testing conditions, operator and environment,
  and links to material and processing history. Implemented in SADL/OWL and XML; two use cases curate NIST AMMD and AM Bench 2022 data.
- concepts: AM-CDD, AM-CDM, data pedigree, TestInspectionCharacterization, ProcessStep, Build, Person/Qualification classes, SADL, OWL, FAIR, data federation.
- inputs/outputs: build, process and inspection data from heterogeneous stores -> CDM-conformant XML or OWL records for exchange and query.
- materials/conditions: metal AM (laser powder bed fusion use cases).
- stated-limitations: TIC is kept high-level because each material system, measurement method and application has its own domain knowledge; CDM still under development at writing.
- implementations-mentioned: https://github.com/kaggour/AM-CDM (SADL and OWL versions; licence not checked — Phase 2 lead).
- follow-up: ASTM F3490-21 (designation only); NIST AMS 500-1 (same group, supplanted here); li 2024 JOM data architecture (below); AM Bench data.

### am-standard-data-architecture_li_2024
- cite: Li, S.; Feng, S.C.; Kuan, A.; Lu, Y. (2024). Toward a Standard Data Architecture for Additive Manufacturing. JOM 76(4):1905-1912. doi:10.1007/s11837-023-06367-4
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (also marked as a US Government work)
- read-copy: https://link.springer.com/content/pdf/10.1007/s11837-023-06367-4.pdf (publisher version; library/am-standard-data-architecture_li_2024.pdf)
- found: 2026-11-09 OpenAlex search "additive manufacturing common data dictionary"
- areas: P0-05, P0-11
- summary: Proposes a layered data architecture for AM R&D projects to capture material pedigree: project, feedstock material, building and post-processing,
  microstructure and property measurements, and simulations, implemented in XML and tested on America Makes project data (laser powder bed fusion).
  Positions measurement records as linked to the material and process history that produced the specimen.
- concepts: data pedigree, project model, material life cycle, measurement sub-model, XML schema, extensible sub-models.
- inputs/outputs: AM project records -> hierarchical XML dataset linking measurements to feedstock and process history.
- stated-limitations: proof of concept covers the material and process models for L-PBF; further sub-models to be integrated.
- follow-up: am-common-data-dictionary-model_kuan_2024; MTConnect and other cited manufacturing data standards.

### iso-astm-am-part-qualification-data-standards_iso
- cite: ISO/ASTM joint additive-manufacturing standards that govern part, build and qualification documentation, recorded by designation and title only (ASTM co-publication, § 4.4; editions not verified, no store page read):
  ISO/ASTM 52901 Additive manufacturing — General principles — Requirements for purchased AM parts;
  ISO/ASTM 52904 Additive manufacturing — Process characteristics and performance — Practice for metal powder bed fusion process to meet critical applications;
  ISO/ASTM 52920 Additive manufacturing — Qualification principles — Requirements for industrial additive manufacturing processes and production sites;
  ISO/ASTM 52951 Additive manufacturing — Data — Data packages for AM parts;
  ASTM F3490 Standard Practice for Additive Manufacturing — General Principles — Overview of Data Pedigree (F3490-21 per am-common-data-dictionary-model_kuan_2024).
- copyright: PW; use-restriction for the ASTM-published editions (human-read only)
- scope: Not recorded from the standards themselves. Designations and the F3490 edition come from corpus sources (P0-10 iso-astm-52900-am-vocabulary_iso_2021 related-list; am-common-data-dictionary-model_kuan_2024).
- governs: documentation delivered with purchased AM parts, build/production records for critical metal PBF parts, AM data packages and data pedigree.
- related: ecss-q-st-70-80c-metallic-pbf-space_ecss_2021 (free text covering HPR/AMVR content); nasa-std-6030-am-requirements-spaceflight_nasa_2021 (P0-10).
- source-of-info: corpus citations only.
- purchase: ISO, ASTM and national bodies; not checked.

### qif-092-design-usage-guide_zhao_2012
- cite: Zhao, Y.F.; Kramer, T.; Rippey, W.G.; Stone, R.; Hoffman, M.; Hoffman, S. (2012). Design and Usage Guide for Version 0.92 of the Quality Information Framework Data Model and XML (Extensible Markup Language) Schemas. NIST Technical Note 1777. doi:10.6028/NIST.TN.1777
- lang: en
- type: report
- tier: T1
- copyright: PD
- read-copy: https://nvlpubs.nist.gov/nistpubs/TechnicalNotes/NIST.TN.1777.pdf (publisher version; library/qif-092-design-usage-guide_zhao_2012.pdf)
- found: 2026-11-09 snowball: follow-up of qif-technology-survey_michaloski_2016; also forward citation of qif-integrating-metrology_zhao_2012 (OpenAlex cites:W2019201967)
- areas: P0-05, P0-03
- summary: Design guide for the first public QIF release (library, QMPlans.xsd, QMResults.xsd), the predecessor of the QIF 3.0 Results schema.
  States design requirements for results: carry all information defined for AS9102a first-article reports; trace results to devices, operators,
  software and CAD models; allow re-analysis of measured points after a results file is written; support both CAD-based and reverse-engineering
  (no nominal) results. Introduces the definition/nominal/instance/actual aspects for features and characteristics, PartInstance with an inspection status
  (pass, fail, rework), and recursive assembly types that map to AS9102a Form 1 blocks for assemblies. QMResults was validated on several test parts.
  Future requirements listed: AS9103 key characteristics, Z540.3 measuring-equipment management, attribute data (scratches, dents, burrs) per AIAG QMD,
  and references to point clouds for re-analysis.
- concepts: QMResults, QMPlans, QMStatistics, characteristic actual, feature actual, PartInstance, AssemblyInstanceType, SequencedPartsInstances,
  inspection status, primary/alternate units, AS9102a mapping, QMD (Quality Measurement Data, AIAG D-25).
- inputs/outputs: measured features and characteristics plus part/assembly identity -> QMResults XML file.
- stated-limitations: v0.92 limited to dimensional characteristics per ASME Y14.5-1994; statistics requirements deferred to a later working group.
- follow-up: AIAG QMD 1.0 D-25 (attribute/binary data); AS9103 (variation management of key characteristics); ANSI/NCSLI Z540.3-2006; QIF 3.0 (qif3-results-statistics-schema_dmsc_2018).

### uncertainty-representation-data-transfer-standards_rios_2020
- cite: Ríos, J.; Staudter, G.; Weber, M.; Anderl, R. (2020). A Review, Focused on Data Transfer Standards, of the Uncertainty Representation in the Digital Twin Context. In: Product Lifecycle Management in the Digital Twin Era (PLM 2019), IFIP AICT 565:24-33. Springer. doi:10.1007/978-3-030-42250-9_3
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0 (HAL deposit of the author manuscript carries its own CC BY 4.0 licence)
- read-copy: https://inria.hal.science/hal-04444734/document (author manuscript; library/uncertainty-representation-data-transfer-standards_rios_2020.pdf)
- found: 2026-11-09 OpenAlex forward cites of qif-technology-survey_michaloski_2016
- areas: P0-05, P0-06, P0-03
- summary: Reviews how measurement uncertainty can be represented in product-data exchange standards.
  STEP: ISO 10303-41 measure schema and ISO 10303-45 qualified_measure_schema (value_qualifier, uncertainty_qualifier, standard_uncertainty, qualitative_uncertainty)
  are GUM-based; AP235 (engineering properties, testing and approval) uses all of them; AP242 is limited to design and manufacturing planning.
  QIF: adopts GUM definitions but uncertainty is optional; MeasuredDecimalType adds optional combinedUncertainty and meanError to SpecifiedDecimalType
  (decimalPlaces, significantFigures); units can be set file-wide (FileUnits). The authors note that this flexibility allows divergent implementations.
  Also discusses MTConnect/OPC UA and the URREF uncertainty ontology for data fusion; concludes harmonised uncertainty semantics across STEP, QIF, MTConnect and OPC UA are needed.
- concepts: qualified_measure_schema, standard_uncertainty, uncertainty_qualifier, AP235, MeasuredDecimalType, combinedUncertainty, meanError, URREF, digital twin.
- inputs/outputs: measured quantities -> representation with value, unit and uncertainty in exchange formats.
- stated-limitations: position/review paper; no implementation; deeper analysis of the standards' modelling capabilities left to future work.
- follow-up: ISO 10303-45 and ISO 10303-235 (PW, not yet entered); MTConnect specifications; SFB 805 uncertainty model papers.

### iso-10303-235-engineering-properties_iso_2019
- cite: ISO 10303-235:2019 Industrial automation systems and integration — Product data representation and exchange — Part 235: Application protocol: Engineering properties and materials information (2nd edition, current; replaces ISO 10303-235:2009 "Engineering properties for product design and verification", withdrawn 2019-05-27)
- copyright: PW
- scope: Per public catalogue summaries: integrated resources for representing engineering property data for product design, validation and other purposes,
  including description of the manufactured product and its testable sample, location and effectivity of measurement results, and the approval that
  establishes the validity of measurements; the 2019 edition extends approval to other product characteristics such as structural integrity.
  Names of properties and test methods, measurement scheduling and evaluation algorithms are out of scope (2009 wording).
  Per uncertainty-representation-data-transfer-standards_rios_2020 its model includes all STEP uncertainty concepts (ISO 10303-45 qualified measures).
- governs: exchange of measured property values with uncertainty and approval status in STEP.
- related: iso-10303-219_iso_2007 (dimensional inspection AP); ISO 10303-45 (material and engineering properties; qualified_measure_schema); ISO 10303-242.
- source-of-info: https://www.iso.org/es/contents/data/standard/04/41/44144.html (search snippet); https://genorma.com/en/standards/iso-10303-235-2019 (reseller summary, via search snippet)
- purchase: ISO and resellers; not checked.

### qif-digital-thread-geometry-assurance_roth_2025
- cite: Roth, M.; Rezaei Aderiani, A.; Morse, E.P.; Wärmefjord, K.; Söderberg, R. (2025). Closing gaps in the digital thread with the Quality Information Framework (QIF) standard for a seamless geometry assurance process. Computer-Aided Design 182:103860. doi:10.1016/j.cad.2025.103860
- lang: en
- type: journal
- tier: T1
- copyright: BW (publisher licence OL:CC-BY per OpenAlex; publisher site blocks automated access)
- read-copy: none (abstract from OpenAlex metadata only)
- found: 2026-11-09 OpenAlex forward cites of qif-integrating-metrology_zhao_2012 (lead queued in seed pass)
- areas: P0-05, P0-03
- summary: Per the abstract: uses QIF 3.0 as model-based definition to link product specification and inspection results feature by feature,
  maps as-designed and as-inspected QIF data onto surface meshes (segmented with QIF B-rep information) for variation simulation,
  and uses QIF 3.0 results for statistical prediction and digital-twin feeds in geometry assurance.
- concepts: QIF 3.0, as-inspected data, variation simulation, mesh segmentation, geometry assurance, digital twin.
- inputs/outputs: QIF MBD + QIF Results -> meshes with per-feature deviations for variation simulation.
- follow-up: full text needed (MANUAL_DOWNLOADS candidate).

### qif-interoperability-variation-simulation_roth_2025
- cite: Roth, M.; Goetz, S.; Dharmaraj, M.R.R.; Wärmefjord, K.; Söderberg, R. (2025). On the potential of the Quality Information Framework (QIF) standard driving the interoperability in variation simulation. Proceedings of the Design Society 5 (ICED25):2541-2550. doi:10.1017/pds.2025.10268
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: Cambridge Core publisher PDF (library/qif-interoperability-variation-simulation_roth_2025.pdf)
- found: 2026-11-09 OpenAlex forward cites of knowledge-graph-as-inspected_kwon_2020
- areas: P0-05, P0-03, P0-02
- summary: Studies QIF as a neutral carrier between variation-simulation tools. Notes that QIF links as-designed and as-inspected states of several part instances
  through Features and Characteristics, so deviations can be held as CharacteristicMeasurement, FeatureMeasurement or MeasuredPointSet elements,
  connected by integer id references (e.g. from a feature measurement to its point list). Uses this to carry virtual (simulated) as-inspected parts.
  Limitations stated: QIF is part-oriented, so assembly relations (constraints) cannot be mapped; file size grows strongly with feature count and sample size.
- concepts: CharacteristicMeasurement, FeatureMeasurement, MeasuredPointSet, QIF id references, virtual as-inspected parts, geometry assurance, MBD.
- inputs/outputs: QIF MBD + simulated or real deviations -> QIF file usable by another variation-simulation tool.
- stated-limitations: no assembly-level relations in QIF; large files; tolerance-accumulation methods without variation data gain less.
- follow-up: qif-digital-thread-geometry-assurance_roth_2025 (CAD journal version, BW).

### step-compliant-inspection-metrology-data_riano_2019
- cite: Riaño, C.; Álvares, A.J. (2019). Integrated Inspection System STEP-Compliant for the Exchange of Dimensional Metrology Data. Procedia Manufacturing 38:1205-1212 (FAIM 2019). doi:10.1016/j.promfg.2020.01.211
- lang: en
- type: conference
- tier: T2
- copyright: BW (publisher licence OL:CC-BY-NC-ND per OpenAlex; Elsevier site walls automated access)
- read-copy: none (abstract from OpenAlex metadata only)
- found: 2026-11-09 OpenAlex search "inspection report format dimensional measurement results"
- areas: P0-05, P0-03
- summary: Per the abstract: a closed-loop CAD/CAM/CNC-inspection architecture in which measurement results are homogenised semantically and syntactically
  in a neutral ISO 10303 (STEP) data model, so inspection results can drive compensation of manufacturing errors; includes a case study.
- concepts: STEP-compliant inspection, closed-loop manufacturing, neutral results data model, compensation strategy (likely AP219/AP238 family; not confirmed).
- follow-up: full text (which STEP parts are used for results).

### iso-3452-1-penetrant-testing-general_iso_2021
- cite: ISO 3452-1:2021 / EN ISO 3452-1:2021 Non-destructive testing — Penetrant testing — Part 1: General principles (current; STN EN ISO 3452-1 published 2023-10-01, 28 pp.)
- copyright: PW
- scope: Penetrant testing method for surface-breaking discontinuities, with process and control testing requirements (not acceptance criteria).
  Relevant here only for its reporting parts: the contents list clause 9 "Test report" (p. 17) and an informative Annex C "Example of a test report" (p. 27),
  which ecss-q-st-70-15c-non-destructive-testing_ecss_2021 names as a possible layout for any NDT report.
- governs: NDT test report layout example used across methods (by reference from ECSS).
- related: ecss-q-st-70-15c-non-destructive-testing_ecss_2021; ISO 3452-2/-3; ISO 17635 (P0-10).
- source-of-info: https://normy.normoff.gov.sk/norma/137399/ ; Slovak-language preview (contents only) read 2026-11-09: library/iso-3452-1-penetrant-general-preview_iso_2021.pdf
- purchase: national standards bodies; not checked.

### qif-4-0-draft_dmsc_2024
- cite: Dimensional Metrology Standards Consortium (2023–2024). QIF 4.0 (draft revision of ANSI/DMSC QIF 3.0-2018 / ISO 23952:2020), status: draft in working group; ANSI submission intended. Sources: "QIF 4.0 FAQ's" (2023-06-13) and "QIF 4.0 Working Group – Next Steps Outlined" (2024-06-24), qifstandards.org.
- copyright: FR (standards-consortium web pages; the standard itself, when published, is expected to follow the QIF 3.0 free-with-registration model — not verified)
- scope: Per the FAQ: adds optical digitizers (point-cloud devices) as measurement resources; allows any combination of SI units;
  a hierarchy of standard assignments where finer-level assignments override coarser ones; UUID references that can carry their source,
  replacing the QIF-specific QPId term; more constraints in XSD and duplicated in XSLT conformance checks; most of DMSC Model-Based Characteristics (MBC 1.0) merged in;
  Plans model to be upgraded. Neither page mentions Results, Statistics or uncertainty changes. The 2024 note targets a completed draft, an internal vote,
  45-day ANSI public review and ANSI submission; no ISO timeline given. The DMSC download page still listed QIF 3.0 (2018) as latest (search summary, 2026-11-09).
- governs: next version of the machine-readable dimensional results and statistics format.
- related: qif3-results-statistics-schema_dmsc_2018; ISO 23952:2020 (P0-03); DMSC MBC 1.0.
- source-of-info: https://qifstandards.org/?p=5916 ; https://qifstandards.org/?p=7109 (read through WebFetch summaries)
- purchase: n/a (draft)

### qif-iso23952-elementary-geometries_pereira_2024
- cite: Pereira, G.C. (2024). Estudo de modelos de informação normalizados da metrologia de geometrias elementares segundo a ISO 23952: Quality Information Framework (QIF). MSc dissertation (Mestrado Integrado em Engenharia Mecânica), Universidade do Minho. hdl:1822/101353
- title-orig: Estudo de modelos de informação normalizados da metrologia de geometrias elementares segundo a ISO 23952: Quality Information Framework (QIF)
- lang: pt
- type: thesis-msc
- tier: T3
- copyright: OL:CC-BY-NC-ND-4.0 (licence stated in the dissertation)
- read-copy: https://repositorium.uminho.pt/bitstreams/16092e1a-ef4e-4981-8503-192a550849ea/download (thesis repository; library/qif-iso23952-elementary-geometries_pereira_2024.pdf)
- found: 2026-11-09 OpenAlex title search "ISO 23952" (lead queued in the seed pass)
- areas: P0-05, P0-03
- summary: (English title: Study of standardised information models for the metrology of elementary geometries according to ISO 23952 QIF.)
  Describes the four-step metrology process (product definition, inspection planning, execution, analysis and reporting) and the exchange problems between steps,
  then compares STEP and QIF: it states that AP219 ended up covering only measurement results (the equivalent of QIF Results) and depends on AP242,
  which lacks some GD&T (e.g. conicity, sphericity), surface finish, thread and weld information; an annex maps PMI between AP242 and QIF.
  A case study validates one diameter on a circle through QIF MBD -> Results (FeatureMeasurement linked to CharacteristicItem by id) using only neutral formats,
  with a commercial CAD add-on used as reference (recorded as a fact only); the author notes remaining gaps to reach parity with proprietary software.
- concepts: processo metrológico, análise e relatórios de informação metrológica (analysis and reporting of metrological information), QIF Results,
  QIF Statistics, FeatureMeasurement, CharacteristicItem, STEP AP219, AP242, MBE/MBD.
- inputs/outputs: QIF MBD + measurements -> QIF Results file for a diameter characteristic.
- stated-limitations: one geometry (circle/diameter) only; future work on other tolerance types and STEP-NC.
- follow-up: Zhao, Xu, Kramer, Proctor, Horst (2011) "Dimensional metrology interoperability and standardization in manufacturing systems" (CAD); Proctor et al. (2007) interoperability testing for shop-floor measurement (NIST).

### metrology-interoperability-roadmap_nist_2006
- cite: IMTI, Inc. (2006). A Roadmap for Metrology Interoperability. NISTIR 7381 (document provided to NIST, 2006-08-21; based on the International Metrology Interoperability Summit, NIST, 2006-03-28/30). doi:10.6028/NIST.IR.7381
- lang: en
- type: report
- tier: T2
- copyright: PD (NIST-distributed report; contractor-prepared, no restriction notice found)
- read-copy: https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir7381.pdf (library/metrology-interoperability-roadmap_nist_2006.pdf)
- found: 2026-11-09 OpenAlex search "Dimensional metrology interoperability and standardization in manufacturing systems"
- areas: P0-05, P0-03
- summary: Workshop roadmap for dimensional-metrology interoperability in four areas: product definition, inspection process definition, execution,
  and analysis and reporting of quality data. For analysis and reporting it lists deficiencies (no attribute data, large data sets, non-uniform implementation
  of standards, weak links between traceability and inspection data, lack of statistical standardisation, no link of quality data to ERP)
  and the multiplicity of results formats at the time (AIMS, a vendor SPC ASCII format, AP219, DMIS, DML, I++).
  Workshop notes call for complete quality data (which machine produced a feature; "birth certificate"), four data types
  (characteristics, feature data, raw data, data streams), data reduction without losing critical information, and planning analysis before inspection design.
- concepts: analysis and reporting of quality data, SPC report, traceability data, attribute data, data types 1-4, DML, AP219, DMIS output, OAGIS/UBL for business systems.
- stated-limitations: work in progress; actions, readiness levels, timeframes and costs not completed; many issues described as controversial.
- follow-up: Zhao et al. (2011) Computer Standards & Interfaces doi:10.1016/j.csi.2011.02.009 (repository hdl:2292/6927, page JS-rendered, not read).

## Language sweep 2026-11-10 (national report forms and conventions)

### Russian

### gost-r-58973-test-report-rules_rosstandart_2020
- cite: ГОСТ Р 58973-2020 Оценка соответствия. Правила к оформлению протоколов испытаний (English: Conformity assessment. Rules for drawing up test reports). Rosstandart order 563-st of 2020-08-27; in force 2021-07-01 per secondary sources (status: current, not verified on an official page).
- title-orig: Оценка соответствия. Правила к оформлению протоколов испытаний
- lang: ru
- copyright: PW (official text not reached: protect.gost.ru and docs.cntd.ru refuse this client; full-text copies on mirror sites not used, § 4.4)
- scope: From the draft notice (TC 079 "Оценка соответствия", developer RSTCISMOS, OKS 03.120.20, public comment 2019-12-11 to 2020-02-07):
  procedures for testing laboratories and centres drawing up test reports (протоколы испытаний) for products tested for conformity confirmation;
  the information a test report must contain; rules for preparing reports, including with information technology;
  mandatory elements (реквизиты) of the report form; applies to paper and electronic documents.
  Secondary sources state that clause 4.1 points to GOST ISO/IEC 17025 (report content per 7.8) and that this standard details form, attributes and electronic form.
- governs: form and mandatory attributes of test reports in the Russian conformity-assessment system (paper and electronic).
- related: iso-iec-17025_iso_2017 (GOST ISO/IEC 17025-2019 is the Russian adoption); gost-15-309-testing-acceptance-produced-goods_mgs_1998 (P0-01).
- source-of-info: https://www.normacs.info/projects/7827 (draft notice, catalogue page)
- purchase: Russian standards distribution (Rosstandart/RST); price not checked.
- found: 2026-11-10 WebSearch "ГОСТ Р 58973-2020 правила к оформлению протоколов испытаний содержание протокола"
- areas: P0-05

### gost-3-1502-technical-control-documents_gosstandart_1985
- cite: ГОСТ 3.1502-85 Единая система технологической документации. Формы и правила оформления документов на технический контроль (English: Unified system for technological documentation (ESTD). Forms and rules of making documents on technical control). In force since 1987-01-01, replaces ГОСТ 3.1502-74 (status: current per catalogue listings; not verified on an official page).
- title-orig: ЕСТД. Формы и правила оформления документов на технический контроль
- lang: ru
- copyright: PW (no official free copy reached; mirror copies not used, § 4.4)
- scope: Forms and filling rules for documents describing technical-control (inspection) processes and operations in manufacture or repair:
  operations list (ВОП) and the operation card of technical control (КТК, forms 2 and 2a), used together with an operation sketch card (ГОСТ 3.1105-84 form 7a).
  Per the ZNTU 2017 course guide (Ukrainian; read-copy below), the inspection operation sketch shows the dimensions to be checked, optionally each
  with a sequence number; the КТК rows then list each controlled parameter (e.g. "Ø47+0,03") as its own transition, the code and name of the
  inspection means (with its standard designation), the inspection volume (pieces or %) and frequency, base/auxiliary times, operation name,
  part mass from the design documentation, equipment and safety-instruction references.
- governs: planning-side inspection document format in the ESTD system (what is inspected, with which means, how often); not the results record.
- related: ГОСТ 3.1105-84 (sketch cards), ГОСТ 3.1104-81 and ГОСТ 3.1118-82 (general form rules); gost-r-58973-test-report-rules_rosstandart_2020.
- source-of-info: https://eir.zp.edu.ua/bitstreams/f4f88e61-3746-4d79-a31b-d988bbcf22b7/download (Логомінов В.О. (2017). Методичні вказівки з оформлення технологічної документації в курсових проектах та магістерських роботах. ЗНТУ, 70 pp.; uk; T3 course material; FR, no licence or restriction notice seen; local library/technological-documentation-guide_logominov_2017.pdf/.txt, section 7, table 7.1)
- concepts: операционная карта технического контроля (КТК); карта эскизов; контролируемые параметры; средства технического оснащения (ТО); объём и периодичность контроля; порядковый номер размера на эскизе (numbered dimensions, cf. ballooning).
- found: 2026-11-10 WebSearch "ГОСТ 3.1502 ЕСТД формы и правила оформления документов на технический контроль карта контроля"
- areas: P0-05, P0-01

### Chinese

### electronic-test-report-basic-information_cas_2020
- cite: 中国标准化协会 (CAS) (2020). T/CAS XXXX—2020 电子检验检测报告基础信息规范 (征求意见稿) (English: Specification of basic information for electronic inspection and testing reports, public-comment draft). Group standard draft; final designation and status not found.
- title-orig: 电子检验检测报告基础信息规范
- lang: zh
- copyright: unknown (group-standard drafts on ttbz.org.cn are public downloads; the host did not answer this client, so the text and any notice are unseen)
- scope: Per search-engine extracts of the draft and its explanatory note (编制说明): terms, descriptive attributes, description method, information model,
  information summary, extension method, business process and test methods for electronic test reports.
  The information summary is organised as basic common information, commissioning party (委托单位), testing body (检验机构), sample (样品),
  test items (检验项目), security information (安全信息), attachments (附件) and platform information (平台信息); legal basis cited is the Product Quality Law.
  The note says an electronic seal (电子签章) is embedded when the report is generated, to prevent tampering.
- governs: machine-readable information model for test/inspection reports issued by Chinese testing bodies.
- related: T/CABC 10—2024 检验检测报告编码与符号表示 (coding and barcode representation of test reports, for identification, sharing and information exchange; same host, not read);
  RB/T 214—2017 检验检测机构资质认定能力评价 检验检测机构通用要求 (CMA accreditation general requirements, report clauses; PW); iso-iec-17025_iso_2017.
- source-of-info: https://www.ttbz.org.cn/upload/file/20200710/6372996976743583732127464.pdf and .../6372996976740883573884127.pdf (draft and note; no connection, curl status 000 and WebFetch 504 on 2026-11-10); content from search-result extracts only.
- found: 2026-11-10 WebSearch "检验检测报告 编制 要求 标准 RB/T 报告内容 格式 检验检测机构"; "\"电子版检验检测报告\" 基础信息规范 团体标准 T/CAS 信息模型"
- areas: P0-05, P0-12

### inspection-process-control-procedure_nuaa_2018
- cite: Nanjing University of Aeronautics and Astronautics (2018). 检验过程控制程序 (English: Inspection process control procedure). Q/NUAA(CX2.8.1)-2018, institutional procedure under the GJB 9001C-2017 military QMS; cites GJB 1442A 检验工作要求. 11 pp.
- title-orig: 检验过程控制程序
- lang: zh
- type: report (institutional quality procedure)
- tier: T3
- copyright: FR (public download, no licence or restriction notice seen)
- read-copy: https://aero.nuaa.edu.cn/_upload/article/files/ff/9c/982d8e9441afa3318ba8934d858b/31842db0-f04a-44eb-b042-bda4e73dfc02.pdf (local library/inspection-process-control-procedure_nuaa_2018.pdf/.txt)
- found: 2026-11-10 WebSearch "航天 产品数据包 GJB 实测数据 记录 表格 标准 \"数据包\" 检验记录 要求"
- areas: P0-05, P0-01
- summary: Sibling of P0-01's first-article-qualification-procedure_nuaa_2018 (same procedure set). Defines the document classes of inspection in the Chinese
  military-QMS convention: inspection specification (检验规程: data-collection items, procedure, methods, acceptance criteria, key/important characteristics,
  gauges, sampling plan, recording requirements), inspection record (检验记录: the documented measured data, objective, complete, signed, retained per customer
  and legal retention periods, confidentiality rules), inspection report (检验报告: summary, analysis and judgement of conformity against the specification
  and product specification: product, method, quantity, quality problems), and product conformity proof (产品合格证明: product logbook 产品履历本 plus
  certificate of conformity 产品合格证 issued by the inspector after final inspection). Lists retained records incl. critical-process measured-data records
  (关键过程实测记录), nonconformance review sheets, material-substitution approvals, exception-release approvals and military-representative inspection records.
  Includes an inspector-stamp application form (inspection stamps as signature means).
- concepts: 检验规程; 检验记录; 检验报告; 产品合格证明; 产品履历本; 产品合格证; 质量跟踪卡; 测试表; 关键过程实测记录; 不合格品审理单; 例外放行; 军检; 检验印章.
- inputs/outputs: Defines which inspection outputs exist and what each must contain (record vs report vs certificate).
- stated-limitations: Institutional procedure for a university's military-QMS projects; record format left to the inspection department ("根据实际需要规定").
- follow-up: GJB 1442A 检验工作要求 (PW, not seen); GJB 9001C-2017.

### German

### digital-test-report-additive-parts-dcc_laquai_2026
- cite: Laquai, R.; Krasniqi, M. (2026). Entwicklung eines digitalen Prüfberichts für additiv gefertigte Bauteile. tm - Technisches Messen 93(5-6):221–229. doi:10.1515/teme-2026-0008
- title-orig: Entwicklung eines digitalen Prüfberichts für additiv gefertigte Bauteile
- title-en: Development of a digital test report for additively manufactured components
- lang: de
- type: journal
- tier: T1
- copyright: PW (no licence in Crossref; De Gruyter page answers 202 to curl, not read; ZLB deposit copy is reading-room only, rights reserved)
- read-copy: none; abstract from the Digitale Landesbibliothek Berlin record https://digital.zlb.de/viewer/resolver?urn=urn:nbn:de:101:1-2605281531268.648083776219
- found: 2026-11-10 DNB SRU tit=Prüfbericht* (949 hits, newest first)
- areas: P0-05, P0-12
- summary: (from the abstract) PTB project QI-Digital built a machine-readable and machine-interpretable test report for AM parts, based on the
  qualification requirements of ISO/ASTM 52908 and ISO/ASTM 52902. A test platform (CAD model) holding the part plus specimens for mechanical and
  geometric tests is built repeatedly with different process parameters; the test results to be documented define the report structure.
  The DCC XML schema was chosen as the container for the test report because it offers a general, independent structure for documenting results.
- concepts: digitaler Prüfbericht; maschinenlesbar und -interpretierbar; Prüfplattform; Prüfkörper; Qualifizierung AF-Bauteile; DCC als Prüfberichtsformat; QI-Digital.
- inputs/outputs: AM qualification test results (mechanical, geometric) -> DCC-schema XML test report.
- stated-limitations: not read beyond the abstract.
- follow-up: dcc-xsd_ptb_2024; ISO/ASTM 52908, 52902 (designation only, § 4.4); Krasniqi PTB dissertation 2025 on AM dimensional accuracy (oar.ptb.de, check rights field).

### din-55350-18-quality-inspection-certificates_din_1987
- cite: DIN 55350-18:1987-07 Begriffe der Qualitätssicherung und Statistik; Begriffe zu Bescheinigungen über die Ergebnisse von Qualitätsprüfungen; Qualitätsprüf-Zertifikate (English: Concepts in quality and statistics; concepts relating to certificates on results of quality inspections; quality inspection certificates). Withdrawn (draft 1986-03 also listed). Committee NA 147-00-01 AA (NQSZ).
- title-orig: Begriffe zu Bescheinigungen über die Ergebnisse von Qualitätsprüfungen; Qualitätsprüf-Zertifikate
- lang: de
- copyright: PW (DIN Media, from 52.20 EUR)
- scope: Legacy German terminology standard defining the kinds of certificates that document quality-inspection results (Qualitätsprüf-Zertifikate);
  the DIN page shows no abstract. The material-product counterpart in force is EN 10204 (en-10204_cen_2004) with types 2.1/2.2/3.1/3.2.
- governs: names and distinctions of inspection-result certificates (German legacy vocabulary).
- related: en-10204_cen_2004; iso-16228-fastener-inspection-documents_iso_2017; DIN 55350 series (quality vocabulary, largely replaced by DIN EN ISO 9000).
- source-of-info: https://din.de/en/getting-involved/standards-committees/nqsz/publications/wdc-beuth:din21:1352671
- purchase: DIN Media, from 52.20 EUR (checked 2026-11-10).
- found: 2026-11-10 WebSearch "DIN 55350-18 Begriffe zu Bescheinigungen über die Ergebnisse von Qualitätsprüfungen ..."
- areas: P0-05

### iso-16228-fastener-inspection-documents_iso_2017
- cite: ISO 16228:2017 Fasteners — Types of inspection documents (EN ISO 16228:2018; STN EN ISO 16228:2018-08). Current.
- copyright: PW
- scope: Specifies the types of fastener inspection documents issued by the manufacturer or distributor and/or an external authorised representative,
  on the purchaser's request at order time (38 pp. in the Slovak edition). Fastener-sector analogue of EN 10204 for products with dimensional and
  mechanical characteristics. Clause content not seen (the Slovak preview link returned HTML, not a PDF).
- governs: classes of inspection documents (certificates/reports) for fasteners, incl. who issues and signs them.
- related: en-10204_cen_2004; din-55350-18-quality-inspection-certificates_din_1987.
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=16228 (record 126987, standardSubject field)
- purchase: national standards bodies; not checked.
- found: 2026-11-10 lead from DIN search result list (related to DIN EN 10204); Slovak portal API
- areas: P0-05

### vda1-documented-information-retention_vda_2026
- cite: VDA QMC (2026). VDA Band 1 — Dokumentierte Information und Aufbewahrung / Volume 1 — Documented Information and Retention. 5th revised edition, August 2026 (4th edition August 2018; series since 1973). Current.
- title-orig: Dokumentierte Information und Aufbewahrung
- lang: de (also en)
- copyright: PW (VDA QMC webshop, 35.00 EUR excl. VAT for the English 2026 edition)
- scope: German automotive guideline on control and retention of documented information over the product lifecycle, in particular its classification.
  Earlier editions addressed mandatory documentation, proof and archiving for critical characteristics; the 2018 edition widened the scope to all documented
  information; the 2026 edition updates the legal framework (data protection, product liability, software aspects) without changing the approach;
  archiving is limited to what legal requirements demand; special characteristics are handled by reference to the VDA product-development volume.
  A contract clause seen in search results cites a 15-year retention duty for proof documents referring to VDA 1 (not verified).
- governs: classification and retention periods of inspection and test records (incl. first-sample and PPF records) in the German automotive supply chain.
- related: vda2-ppf_vda_2026 (VDA 2 has its own chapter on retention periods, not read); ppap-4th-edition_aiag_2006 (P0-01); cfr21-part11-electronic-records_fda_2026.
- source-of-info: https://webshop.vda.de/QMC/en/volume-01-docinfo-and-retention_2026 ; https://webshop.vda.de/QMC/en/volume-1-docinfo-and-retention (2018)
- purchase: VDA QMC webshop, 35.00 EUR excl. VAT (checked 2026-11-10).
- found: 2026-11-10 WebSearch "VDA Band 1 \"Dokumentierte Information und Aufbewahrung\" 4. Auflage Aufbewahrungsfristen ..."
- areas: P0-05, P0-11

### Japanese

### jec-4003-hydro-turbine-dimensional-inspection_ieej_2025
- cite: 電気学会 電気規格調査会 (2025). JEC-4003:2025 水車及びポンプ水車の寸法検査標準 (English: Standard for dimensional inspection of hydraulic turbines and pump-turbines), revised edition; first issued 1983 as JEC-215. Current.
- title-orig: 水車及びポンプ水車の寸法検査標準
- lang: ja
- copyright: PW (JEC standards are sold by IEEJ; announcement article is FR)
- scope: Japanese electrotechnical-committee standard that is the basic standard for dimensional inspection of hydro turbines and pump-turbines:
  inspection points (検査箇所) and tolerances, plus items that govern transactions between manufacturer and user (i.e., agreed inspection scope
  and acceptance). A sector example of a national standard that fixes which dimensions are inspected and reported at acceptance for large machined
  and fabricated parts. Revision points of 2025 not seen (announcement PDF not fetched: J-STAGE robots.txt disallows *_pdf paths).
- governs: dimensional acceptance inspection content for a large-component sector (power generation).
- related: none in corpus.
- source-of-info: https://www.jstage.jst.go.jp/article/ieejjournal/145/12/145_738/_article/-char/ja/ (IEEJ Journal 145(12):738, 2025, doi:10.1541/ieejjournal.145.738; free-access announcement, landing page only)
- purchase: IEEJ / Ohmsha; not checked.
- found: 2026-11-10 J-STAGE API text="検査成績書" (174 hits)
- areas: P0-05, P0-01

### jis-g-0415-steel-inspection-documents_jsa_2024
- cite: JIS G 0415:2024 鋼及び鋼製品—検査文書 (English: Steel and steel products — Inspection documents). Editions 1999, 2014 (2014-05-20), 2024 (2024-06-20) per a catalogue listing; 2024 assumed current (not verified on JISC, which was in maintenance).
- title-orig: 鋼及び鋼製品—検査文書
- lang: ja
- copyright: PW (JSA)
- scope: Japanese standard for the types of inspection documents (検査文書) supplied with steel products — the Japanese counterpart of EN 10204 and
  the withdrawn ISO 10474 (types such as inspection certificate 3.1/3.2; colloquially ミルシート, mill sheet). Clause text not seen.
- governs: kinds of material inspection documents and who validates them, Japanese supply chain.
- related: en-10204_cen_2004; en-10168_cen_2004; iso-16228-fastener-inspection-documents_iso_2017; idta-02032-inspection-documents-steel_idta_2025.
- source-of-info: https://www.kssn.net/for/detail.do?itemNo=F017010011500 (title only); search-result extract of a Korean KSSN foreign-standard listing (edition list); JSA English handbook indexes (webdesk.jsa.or.jp, listing only)
- purchase: JSA webdesk (in maintenance 2026-11-10); national resellers.
- found: 2026-11-10 WebSearch "JIS G 0415 鋼及び鋼製品 検査文書 2014 改正 検査証明書 3.1 3.2 ミルシート"
- areas: P0-05

### Korean

### test-report-anti-forgery-architecture-defence_lee_2016
- cite: Lee, D.; Jeon, S.; Bae, M. (2016). 군수품 시험성적서 위·변조 방지 시스템 아키텍처에 대한 연구 (A study on test report information service architecture for preventing forgery and alteration in defense industry). Journal of the Korea Academia-Industrial cooperation Society 17(4):43–51. doi:10.5762/KAIS.2016.17.4.43
- title-orig: 군수품 시험성적서 위·변조 방지 시스템 아키텍처에 대한 연구
- lang: ko
- type: journal
- tier: T1
- copyright: FR (free on KoreaScience; no article licence stated; KISTI site notice "All rights reserved" — standard copyright)
- read-copy: https://koreascience.kr/article/JAKO201616553237672.page (abstract page via WebFetch; full PDF not read)
- found: 2026-11-10 WebSearch "시험성적서 위조 진위 확인 전자 성적서 블록체인 국방 부품 논문"
- areas: P0-05, P0-11
- summary: Authors from the Korean Defense Agency for Technology and Quality (DTaQ) address forged or altered test reports (시험성적서) for military supplies.
  From a survey of testing bodies, public-sector electronic-document systems, the defence QA workflow and laws, they propose a single system in which
  testing bodies and suppliers handle everything from test request to report issue: receipt time-stamping applied through electronic signatures so that
  reports carry legal force as official/private documents, a server synchronised with the testing body, and exchange between the defence network and the internet.
  Reports are linked to contract numbers for process tracking; the agency can verify authenticity and collect statistics.
- concepts: 시험성적서 (test report); 위·변조 방지 (anti-forgery/alteration); 타임스탬프; 전자서명; 진위 확인 (authenticity verification); 국방기술품질원.
- inputs/outputs: test request -> issued signed and time-stamped test report, verifiable by the customer agency.
- stated-limitations: abstract only seen; no field-level data model in the abstract.
- follow-up: companion 2016 KAIS paper on statistical detection of forged test data (doi via JAKO201613360957133); MOTIE 2025 digital test-report distribution agreement (KTNET).

### digital-test-report-distribution-utradehub_motie_2025
- cite: 산업통상자원부 (Ministry of Trade, Industry and Energy, Korea) (2025-01-14). 시험인증서도 디지털 유통 개시한다 — 디지털시험성적서 유통 업무협약식 개최 (English: Digital distribution of test certificates begins — MOU on distribution of digital test reports). Press release, 3 pp.
- title-orig: 시험인증서도 디지털 유통 개시한다
- lang: ko
- type: report (government press release)
- tier: T3
- copyright: FR (government press release; no licence mark in the PDF)
- read-copy: https://www.motir.go.kr/attach/down/095a2dda9c864e1d90d751f7668a1117/4627077709b2bba9fbde2acd63f50e20 (local library/digital-test-report-distribution-utradehub_motie_2025.pdf/.txt; robots.txt allows /attach/down)
- found: 2026-11-10 WebSearch "시험성적서 위조 진위 확인 전자 성적서 블록체인 국방 부품 논문"
- areas: P0-05, P0-12
- summary: Korea moved test reports (시험성적서) issued by seven accredited testing and certification bodies (KCL, KTC, FITI, KOTITI, KATRI, KTL, KTR)
  from paper to electronic-document files distributed through the national e-trade platform uTradeHub (operated by KTNET) to receiving bodies
  (KEPCO, five generation companies, Korea Energy Agency). The release contrasts paper reports (postal delivery, manual scan storage, after-the-fact checks)
  with digital reports (registered to and withdrawn from an electronic document wallet, real-time authenticity checks, automatic storage),
  states security by encryption, blockchain and electronic signatures, and states that report data can be extracted electronically.
  Stated volume: about 2 million reports a year from the seven bodies.
- concepts: 디지털시험성적서 (digital test report); 전자문서지갑 (electronic document wallet); 발급기관/운영기관/수취기관 (issuer/operator/receiver); 위변조 방지; uTradeHub.
- inputs/outputs: issued test report -> encrypted electronic document -> receiver system verification.
- stated-limitations: press release; no data format or schema named.

### French

### nf-x07-011-verification-report-measuring-means_afnor_1994
- cite: NF X07-011:1994-12 Métrologie — Essais — Métrologie dans l'entreprise — Constat de vérification des moyens de mesure (English: Metrology — Tests — Company metrology — Verification report of measuring means). Current; replaces the 1990-10 edition.
- title-orig: Métrologie — Essais — Métrologie dans l'entreprise — Constat de vérification des moyens de mesure
- lang: fr
- copyright: PW (AFNOR)
- scope: Supplements NF X07-010 (the metrology function in the company) on the context in which a verification is applied and on the content of a
  verification report (constat de vérification), i.e. the document stating whether a measuring instrument conforms to its maximum permissible errors,
  as distinct from the calibration certificate (FD X07-012). Cited together with FD X07-012 in a 2008 French ministerial decision on bodies approved
  for initial verification. Field list not seen.
- governs: French convention for in-company verification records of measuring equipment (conformity statement vs calibration results).
- related: fd-x07-012-calibration-certificate-measuring-means_afnor_1995; NF X07-010; iso-10012_iso_2026 (NF EN 30012-1 was its predecessor in France).
- source-of-info: https://www.boutique.afnor.org/en-gb/standard/x07011/metrology-tests-company-metrology-checking-report-of-means-of-measurement/fa039281/336 ;
  https://metrologie.entreprises.gouv.fr/files_metrologie/files/reglemen/textes/deci-08001100071.pdf (decision citing both; not read)
- purchase: AFNOR boutique; price not shown.
- found: 2026-11-10 WebSearch "NF X07-011 constat de vérification des moyens de mesure contenu certificat d'étalonnage FD X07-012 norme"
- areas: P0-05, P0-06

### fd-x07-012-calibration-certificate-measuring-means_afnor_1995
- cite: FD X07-012:1995-11 Métrologie — Métrologie dans l'entreprise — Certificat d'étalonnage des moyens de mesure (English: Metrology — Company metrology — Calibration certificate of measuring means). Documentation booklet (fascicule de documentation), 21 pp.; current.
- title-orig: Métrologie dans l'entreprise — Certificat d'étalonnage des moyens de mesure
- lang: fr
- copyright: PW (AFNOR)
- scope: French guidance on the content and issue of calibration certificates for measuring equipment in company metrology (generalities of
  calibration and its modalities per the visible contents heading). Paired with NF X07-011 (verification report). ICS 17.020.
- governs: French convention for calibration certificate content (pre-dating ISO/IEC 17025 7.8 and DCC).
- related: nf-x07-011-verification-report-measuring-means_afnor_1994; iso-iec-17025_iso_2017; dcc-xsd_ptb_2024.
- source-of-info: https://www.boutique.afnor.org/standard/fd-x07-012/metrology-company-metrology-calibration-certificate-of-the-measuring-means/article/622329/fa041611
- purchase: AFNOR boutique; price not shown.
- found: 2026-11-10 same query as above
- areas: P0-05, P0-06

### rg-aero-00016-dossier-de-controle_bnae_1977
- cite: BNAE (1977). RG.Aéro 000 16 — Dossier de contrôle (English: Quality control record / inspection file). Recommandation générale, 1977-01-01; listed as current by a reseller.
- title-orig: Dossier de contrôle
- lang: fr
- copyright: PW (BNAE; reseller shows "not available in your region")
- scope: French aerospace general recommendation on how the inspection file (Dossier de Contrôle) for a supplied item is built and organised and which documents
  make it up: general definitions, composition (general documents and supply-specific documents, non-conformity handling instructions, supply follow-up
  documents), changes to the file, distribution, application procedures. Base documents come from the definition file (RG.Aéro 000 05, Dossier de Définition).
  Whether a first-article record is part of it is not stated in the abstract.
- governs: composition of the per-item inspection record set in French aerospace practice (pre-EN 9100/9102 lineage).
- related: RG.Aéro 000 05 (dossier de définition); RG.Aéro 000 17 (industrial record evolution); as9102-forms_iaqg_2020; en-9102 (P0-01).
- source-of-info: https://shop.standards.ie/en-ie/standards/rg-aero-00016-1977-191585_saig_bnae_bnae_458417
- purchase: BNAE / AFNOR; not checked.
- found: 2026-11-10 WebSearch "BNAE \"RG.Aéro\" recommandation générale rapport de contrôle premier article dossier qualité procès-verbal"
- areas: P0-05, P0-01

### Italian

### test-report-requirements-findings_accredia_2024
- cite: Scognamiglio, M. (2024). Rapporto di prova: requisiti e criticità (English: Test report: requirements and critical points). ACCREDIA (Italian national accreditation body), Testing Laboratories Department, seminar slides, November 2024.
- title-orig: Rapporto di prova: requisiti e criticità
- lang: it
- type: course (accreditation-body seminar slides)
- tier: T3
- copyright: FR (public download from accredia.it; no licence or restriction notice seen)
- read-copy: https://accredia.it/wp-content/uploads/2024/11/Rapporti-di-prova-requisiti-e-criticita-Maria-Scognamiglio.pdf (local library/test-report-requirements-findings_accredia_2024.pdf/.txt)
- found: 2026-11-10 WebSearch "ACCREDIA regolamento tecnico rapporti di prova contenuto marchio \"rapporto di prova\" requisiti emissione RT documento pdf"
- areas: P0-05, P0-06
- summary: Accreditation-body reading of ISO/IEC 17025 clause 7.8 (reporting of results) with anonymised assessment findings (rilievi).
  Reporting findings were 2,235 in January–August 2024, about 14 % of all findings, mostly under 7.8.2 (common report requirements) and 7.8.3 (test-report specifics).
  Points made: results are reviewed and approved before issue, all issued reports are kept as technical records; simplified presentation allowed by agreement
  if the approver is identified and omitted information stays available; ACCREDIA harmonises the title "Rapporto di prova" to distinguish it from certification;
  location categories 0–III for tests at permanent, temporary, mobile or customer sites must be identifiable; the end of the report may be shown by
  page numbering "n of N" or a digital signature of the whole document; method, deviations, uncertainty in the measurand's unit, decision rule for conformity
  statements, subcontracted results; a matrix of when the accreditation mark may appear and when non-accredited tests are flagged with an asterisk (RG-09).
- concepts: rapporto di prova (RdP); rapporto di taratura (RdT); presentazione semplificata; rilievo; regola decisionale; dichiarazione di conformità; marchio ACCREDIA; RT-08; RG-09; firma digitale; fine del rapporto.
- inputs/outputs: rules for test-report content and marking under accreditation.
- reported-results: finding counts per 17025 sub-clause (Jan–Aug 2024), as stated.
- follow-up: ACCREDIA RT-08 (accreditation prescriptions for testing labs), RG-09 rev.12 (use of the mark), both free on accredia.it.

### Czech

### aqap-2131-final-inspection-test-cos-051673_uos_2021
- cite: Úřad pro obrannou standardizaci, katalogizaci a státní ověřování jakosti (2021). ČOS 051673, 1. vydání, Změna 1: Požadavky NATO na ověřování kvality při výstupní kontrole a zkoušení (implements NATO AQAP-2131(C) NATO Quality Assurance Requirements for Final Inspection and Test). Praha, 16 pp., bilingual Czech/English.
- title-orig: Požadavky NATO na ověřování kvality při výstupní kontrole a zkoušení
- lang: cs (with parallel English text)
- type: standard
- tier: T1
- copyright: FR (Czech defence standard distributed free, marked "NEPRODEJNÉ" (not for sale); no use restriction beyond copyright)
- read-copy: https://oos-data.army.cz/cos/cos/051673.pdf (local library/aqap-2131-final-inspection-test-cos-051673_uos_2021.pdf/.txt; host has no robots.txt (404))
- found: 2026-11-10 WebSearch "ČOS český obranný standard protokol o zkoušce náležitosti obsah vojenský materiál kvalifikační zkoušky pdf"
- areas: P0-05, P0-01
- summary: NATO contractual QA requirements for suppliers whose products need only final inspection and test (companion to AQAP-2110 in P0-01).
  Record-relevant clauses: retain documented information of inspection and test sufficient to demonstrate conformity; documented inspection procedures
  with acceptance criteria; recognisable inspection/test status at every stage; metrologically confirmed inspection devices, with notification of the
  Government QA Representative (GQAR) and details of affected (incl. delivered) product when equipment fails recalibration; documented competence of
  inspection personnel; records of verification of purchased product; traceability through production, inspection and delivery; Certificate of Conformity
  at release (OEM or authorised-manufacturer CoC if the supplier is not the maker); 10 working days' notice for witnessed final inspection;
  records of rework/repair/use-as-is dispositions. National note: in the Czech Republic the CoC is termed "Osvědčení o jakosti a kompletnosti" (Act 309/2000 Coll.).
- concepts: výstupní kontrola a zkoušení (final inspection and test); dokumentované informace; GQAR; Certificate of Conformity / Osvědčení o jakosti a kompletnosti; metrologická konfirmace; stav zkoušky.
- inputs/outputs: requirements on inspection records, CoC and notifications accompanying delivered product.
- follow-up: aqap-2110-quality-design-development-production_nato_2016 (P0-01); ISO 10012 (iso-10012_iso_2026).

### aectp-100-environmental-guidelines-cos-999937_uos_2021
- cite: Úřad pro obrannou standardizaci, katalogizaci a státní ověřování jakosti (2021). ČOS 999937, 1. vydání: Směrnice ke vlivu prostředí na vojenský materiál (implements NATO AECTP-100 Ed. E Environmental Guidelines for Defence Materiel; based also on STANAG 4370). Praha, 112 pp.
- title-orig: Směrnice ke vlivu prostředí na vojenský materiál
- lang: cs
- type: standard
- tier: T1
- copyright: FR (free Czech defence standard)
- read-copy: https://oos-data.army.cz/cos/cos/999937.pdf (local library/aectp-100-environmental-guidelines-cos-999937_uos_2021.pdf/.txt), section 9.7 read
- found: 2026-11-10 same query as above
- areas: P0-05
- summary: Section 9.7 defines the Environmental Test Report (ETR, protokol o zkoušce vlivu prostředí): an objective record of all environmental testing
  relevant to quality, reliability and safety; states pass/fail against specified performance requirements; includes a detailed record of each test,
  the list of equipment used, description of the test facility and of the instrumentation system, the procedure used, anomalies and deviations from the
  test plan; technically reviewed while keeping objectivity; checked for coverage of all requirements and plans defined in the environmental management plan (GEMP);
  often drafted progressively during multi-year programmes and closed at completion so that details are not lost when staff leave.
- concepts: ETR; GEMP; zkušební protokol; anomálie; odchylky od plánu zkoušek.
- inputs/outputs: test programme results -> environmental test report supporting production and in-service decisions.
- stated-limitations: environmental testing, not dimensional inspection; included as a defence test-report content example.

### construction-unified-record-forms-ningbo_nbjs_2022
- cite: 宁波市住房和城乡建设局 (Ningbo Municipal Housing and Urban-Rural Development Bureau) (2022). 宁波市工程建设项目统一用表 通用分册 (English: Unified forms for construction projects in Ningbo — general volume). April 2022, 141 pp. Compiled per GB 50300-2013, GB/T 50328-2014 (2019 ed.), GB/T 50319-2013 and Zhejiang DB33/T 1192-2020.
- title-orig: 宁波市工程建设项目统一用表（通用分册）
- lang: zh
- type: report (government form set)
- tier: T3
- copyright: FR (government publication on a Zhejiang provincial government file host; no licence or restriction notice seen)
- read-copy: https://zjjcmspublic.oss-cn-hangzhou-zwynet-d01-a.internet.cloud.zj.gov.cn/jcms_files/jcms1/web3516/site/attach/0/3743824c99284102bdce92083c238a0e.pdf (local library/construction-unified-record-forms-ningbo_nbjs_2022.pdf/.txt)
- found: 2026-11-10 WebSearch "GB 50300-2013 建筑工程施工质量验收统一标准 检验批质量验收记录 附录 表格 主控项目 一般项目 实测"
- areas: P0-05
- summary: Construction-sector example of nationally anchored, numbered inspection-record forms (B3 scope addition: construction inspection report forms).
  The Chinese acceptance scheme of GB 50300-2013 (建筑工程施工质量验收统一标准; mandatory clauses 5.0.8 and 6.0.6; replaces GB 50300-2001) organises
  acceptance as inspection lot (检验批) -> sub-item -> sub-part -> unit project. The form set implements it with numbered forms (甬统表-C1-nn) per party
  (owner A, supervisor B, contractor C1...). The inspection-lot acceptance record (检验批质量验收记录) has header fields (project, sub-part, sub-item, lot location,
  lot capacity 检验批容量, contractor/subcontractor and quality staff, construction basis and acceptance basis) and a table split into main control items
  (主控项目) and general items (一般项目), each with design/code requirement, minimum/actual sample size (最小/实际抽样数量), inspection record and result,
  followed by contractor and supervising-engineer conclusions and signatures. The process quality check form (工序质量检查表) lists items with standard
  allowable deviation (mm) and up to 10 measured points (实测数据). Other forms: original on-site acceptance record, hidden-work acceptance with photo sheet,
  parallel-inspection records by the supervisor, witness sampling records, archive transfer forms, lifelong quality-responsibility commitments.
- concepts: 检验批; 主控项目; 一般项目; 允许偏差; 实测数据; 最小/实际抽样数量; 隐蔽工程验收记录; 平行检验; 见证取样; 统一用表; 工程资料归档 (GB/T 50328).
- inputs/outputs: inspection plan and measured deviations -> signed acceptance records forming the project archive.
- stated-limitations: municipal implementation; national appendix forms of GB 50300 not read (standard text only seen as unofficial copies, not used).
- follow-up: GB 50300-2013 (national standard, MOHURD); GB/T 50328-2014 archiving; DB33/T 1192-2020.

### Spanish

### data-integrity-guide-g-enac-24_enac_2022
- cite: ENAC (Entidad Nacional de Acreditación) (2022). G-ENAC-24 Guía para el aseguramiento de la integridad de datos, Rev. 4, marzo 2022, Serie 0 (English: Guide to assuring data integrity). 23 pp.; annexes for UNE-EN ISO/IEC 17025 (I), UNE-EN ISO 15189 (II, clinical, out of scope) and UNE-EN ISO/IEC 17020 (III, added in Rev. 4).
- title-orig: Guía para el aseguramiento de la integridad de datos
- lang: es
- type: report (accreditation-body guidance)
- tier: T2
- copyright: FR (free download from enac.es; no licence or restriction notice seen; robots.txt allows /documents/)
- read-copy: https://www.enac.es/documents/7020/c53724a1-ddd7-45cb-b542-4c01ece63ad3 (local library/data-integrity-guide-g-enac-24_enac_2022.pdf/.txt)
- found: 2026-11-10 WebSearch "G-ENAC-24 guía integridad de datos laboratorios entidades de inspección anexo" (lead from the ENAC 17020 search)
- areas: P0-05, P0-11
- summary: Guidance for accredited bodies on showing that data are attributable, traceable, accurate and retrievable over their life cycle (ALCOA/ALCOA+ named),
  with general and computer-system recommendations, then per-standard annexes. Annex III (inspection bodies, ISO/IEC 17020:2012 clauses) asks for: an inventory of
  computer systems and data-generating equipment; validation or verification records for automated systems and revalidation after relevant hardware or
  software changes; integrity of data from equipment the body does not own; controlled item identification; inspection records whose "dynamic data"
  (data that let the result be reproduced from the primary data) are also kept; automatic user and date-time trace of electronic records; modifications
  traceable to originals (audit trail); report integrity checked against originals or, for system-generated reports, validation of consistency between report
  and original electronic data; risk-proportionate security for electronic transmission; approval by legally valid electronic signature; traced reissues
  and corrections; general-purpose non-customised commercial software considered validated, customised software validated.
- concepts: integridad de datos; ALCOA/ALCOA+; datos primarios; datos dinámicos; metadatos; audit trail; firma electrónica; validación de software; registros de inspección; informes y certificados de inspección.
- inputs/outputs: requirements on records, raw and reproduction data, and report generation/signature in inspection and testing bodies.
- follow-up: iso-iec-17020_iso_2012 (2026 edition note); cfr21-part11-electronic-records_fda_2026.

### Portuguese

### nit-dicla-021-uncertainty-expression-calibration_cgcre
- cite: Inmetro/Cgcre. NIT-DICLA-021 Expressão da incerteza de medição por laboratórios de calibração (English: Expression of measurement uncertainty by calibration laboratories). Brazilian accreditation rule; rev. 02 cited in a PUC-Rio dissertation; current revision not verified.
- title-orig: Expressão da incerteza de medição por laboratórios de calibração
- lang: pt
- copyright: FR (Cgcre documents are free on gov.br; the current text was not located)
- scope: Brazilian accreditation body's rule for presenting measurement uncertainty on calibration certificates, complementing ABNT NBR ISO/IEC 17025 clause 7.8
  (per DOQ-CGCRE-057 as summarised in search results). Clause 6.3 as quoted in Inmetro technical-committee CT-11 minutes (April 2012): the expanded
  uncertainty is stated with at most two significant digits; the result in final form is rounded to the last significant digit of the expanded uncertainty,
  using the usual rounding rules per GUM section 7 (note pointing to ISO 80000-1:2009). The committee raised, for clarification, whether a result may be stated
  with more decimals than the instrument resolution (example 50,1 °C ± 0,05 °C versus 50,10 °C ± 0,05 °C). Use of the accreditation symbol on certificates is
  governed separately by NIE-Cgcre-009.
- governs: numeric presentation of result and uncertainty on accredited Brazilian certificates.
- related: rounding-results-uncertainties-dkd-l-13-3_dkd_2021 (P0-06, German DKD rule on rounding); policy-uncertainty-calibration_ilac_2020 (P0-06); iso-iec-17025_iso_2017.
- source-of-info: https://www.gov.br/inmetro/pt-br/centrais-de-conteudo/publicacoes/ata-reuniao-ct11-abr2012.pdf (local library/inmetro-ct11-minutes-nit-dicla-021_inmetro_2012.pdf/.txt; gov.br robots.txt allows the path)
- purchase: free (Inmetro); not checked.
- found: 2026-11-10 WebSearch "NIT-DICLA-021 expressão da incerteza de medição por laboratórios de calibração pdf gov.br inmetro revisão"
- areas: P0-05, P0-06

### Russian (continued)

### verification-procedure-certificate-content-order-2510_minpromtorg_2020
- cite: Минпромторг России (2020). Приказ от 31.07.2020 № 2510 «Об утверждении порядка проведения поверки средств измерений, требований к знаку поверки и содержанию свидетельства о поверке» (English: Order No. 2510 approving the procedure for verification of measuring instruments, requirements for the verification mark and the content of the verification certificate). Registered by the Ministry of Justice 2020-11-20 No. 61033; in force 2021-01-01 to 2027-01-01 (successor not checked); replaced Order No. 1815 of 2015.
- title-orig: Об утверждении порядка проведения поверки средств измерений, требований к знаку поверки и содержанию свидетельства о поверке
- lang: ru
- type: report (legal act)
- tier: T1
- copyright: PD (official legal act; Russian Civil Code art. 1259(6) excludes official documents from copyright)
- read-copy: https://legalacts.ru/doc/prikaz-minpromtorga-rossii-ot-31072020-n-2510-ob-utverzhdenii/ (legal-text portal; WebFetch summary)
- found: 2026-11-10 WebSearch "приказ Минпромторга 2510 порядок поверки свидетельство о поверке сведения о результатах поверки ФГИС Аршин ..."
- areas: P0-05, P0-06, P0-12
- summary: In the Russian legal-metrology system the primary record of a verification result is an entry in the Federal Information Fund for ensuring
  the uniformity of measurements (FGIS "Arshin"); a mark, a certificate on the owner's request and/or a passport entry may be added; a negative result gives
  a notice of unfitness; verification protocols are issued where the method requires. Results go to the Fund within 20 working days (reference standards)
  or 40 working days (other instruments). Annex 3 fixes certificate content: number; validity date or "indefinite"; accredited body and its accreditation
  number; instrument type name and designation, modification, type-registry number, composition, serial number; quantities and sub-ranges verified or
  excluded; verification method document; reference standards with registry and serial numbers; influence quantities and values; conformity conclusion and
  fitness for use; verification mark; Fund record number; signatory, verifier, date. Electronic certificates, notices and standalone protocols are signed with an
  enhanced qualified electronic signature.
- concepts: поверка (verification); свидетельство о поверке; извещение о непригодности; протокол поверки; ФГИС «Аршин»; Федеральный информационный фонд по обеспечению единства измерений; усиленная квалифицированная электронная подпись; влияющие факторы.
- inputs/outputs: verification results -> registry record (primary) + optional certificate; field list as above.
- stated-limitations: legal-metrology verification (pass/fail against metrological requirements), not calibration or product inspection; data fields of the Fund record are set by a separate procedure under Federal Law 102-FZ (not read).

### Japanese (continued)

### blockchain-quality-records-asphalt-plant_yokoyama_2024
- cite: Yokoyama, T.; Sato, M.; Ozawa, K. (2024). アスファルト混合所の品質管理のためのブロックチェーン技術を活用した情報システムのプロトタイプ開発と実証 (English: Prototype development and demonstration of an information system using blockchain technology for quality control at asphalt mixing plants). 土木学会論文集 (Journal of JSCE) 80(12), article 24-00071. doi:10.2208/jscejj.24-00071
- title-orig: アスファルト混合所の品質管理のためのブロックチェーン技術を活用した情報システムのプロトタイプ開発と実証
- lang: ja
- type: journal
- tier: T1
- copyright: FR (free access on J-STAGE, © 2024 JSCE, no CC licence stated)
- read-copy: https://www.jstage.jst.go.jp/article/jscejj/80/12/80_24-00071/_article/-char/ja/ (abstract page; PDF not fetched, J-STAGE robots.txt disallows *_pdf)
- found: 2026-11-10 J-STAGE API text="検査データ 改ざん" (102 hits)
- areas: P0-05, P0-11
- summary: Construction-materials quality-control records (Marshall stability test data at asphalt mixing plants) are written to a blockchain-based
  information system to raise the reliability (tamper evidence) of test data and to rationalise testing work; a linked smartphone app reduces data entry and
  organisation effort; the abstract states the effect was confirmed in a demonstration. Authors from a road contractor's research institute and the University of Tokyo.
- concepts: 品質管理; 試験データの信頼性; ブロックチェーン; マーシャル安定度試験; 改ざん防止 (tamper prevention); 情報システム.
- inputs/outputs: material test results at the plant -> tamper-evident shared QC record.
- stated-limitations: abstract only; blockchain design not described in the abstract.

### Chinese (continued)

### medical-device-self-test-report-framework_nmpa_2021
- cite: 国家药品监督管理局 (NMPA) (2021). 医疗器械注册自检管理规定 (English: Provisions on self-testing for medical device registration), Announcement 2021 No. 126 of 2021-10-21; read copy: public-comment draft 医疗器械注册自检工作规定（征求意见稿）, June 2021, with Annex 1 自检报告内容框架要求 (content framework of the self-test report), Annex 2 (test equipment table) and Annex 3 (test personnel table).
- title-orig: 医疗器械注册自检管理规定
- lang: zh
- type: report (regulatory provision)
- tier: T1
- copyright: PD (government regulatory document; Chinese Copyright Law art. 5 excludes official documents)
- read-copy: https://www.nmpa.gov.cn/directory/web/nmpa/images/1622594203429067071.doc (draft; local library/medical-device-self-test-report-framework_nmpa_2021.doc/.txt; nmpa.gov.cn robots.txt returns 404 = none)
- found: 2026-11-10 WebSearch "医疗器械注册自检管理规定 2021年第126号 附件1 检验报告模板 nmpa.gov.cn"
- areas: P0-05
- summary: Medical-device sector national form (B3 scope addition). A manufacturer's own full-item test report against the product technical requirements may
  support registration. The report must be accurate, clear, without alterations, and cover the other models of the registration unit with a typicality and
  difference analysis. Annex 1 framework: cover (applicant, report number, sample name, test category "self-test", manufacturer and address); first page
  (sample name, model, batch/serial number, manufacturer, production date, sample quantity, sampling date/base/location if applicable, test items, test basis,
  test dates, conclusion, main tester, reviewer and approver each with date, remarks naming subcontracted labs and items); body pages each with report number
  and page number, a table of item number, clause of the technical requirement, test item, requirement text, measured result (实测结果), single-item verdict
  (单项判定结论), test set-up drawing, sample photos (packaging, label, item, internal structure), remarks; full version of software in test equipment and of
  test software; sample description; subcontracted reports attached; non-applicable entries explained. Annex 2 equipment table: name, ID/lot, model, range,
  expanded uncertainty with k, MPE, accuracy class, traceability route. Applicants also submit a declaration of capability and a declaration of authenticity.
- concepts: 自检报告; 产品技术要求; 全项检验; 实测结果; 单项判定结论; 主检/审核/批准; 分包; 典型性/型号覆盖; 检验用软件版本; 扩展不确定度; 溯源方式; 真实性自我保证声明.
- inputs/outputs: technical-requirement clauses + measurements -> structured self-test report with per-clause verdicts.
- stated-limitations: draft text read; final Announcement 126 annex not compared.

### Other (lead from German catalogue: standardised test-report formats)

### oiml-r49-3-water-meter-test-report-format_oiml_2024
- cite: OIML (2024). OIML R 49-3:2024 (E) Water meters for cold potable water and hot water — Part 3: Test report format. 133 pp. Equivalent to ISO 4064-3:2024 (EN ISO 4064-3:2025; DIN EN ISO 4064-3; STN EN ISO 4064-3:2025-04, 80 pp.). Supersedes R 49-3:2013.
- lang: en (OIML publishes in English and French; found via the German DIN catalogue record "Format des Prüfberichtes")
- type: standard
- tier: T1
- copyright: FR (free download from OIML, as for other OIML entries in P0-06; no licence or restriction notice seen; robots.txt allows all)
- read-copy: https://www.oiml.org/en/files/pdf_r/r049-3-e24.pdf (local library/oiml-r49-3-water-meter-test-report-format_oiml_2024.pdf/.txt)
- found: 2026-11-10 DNB SRU tit=Prüfbericht* (DIN EN ISO 4064-3 record) -> Slovak portal -> WebSearch "OIML R 49-3 2024 test report format water meters pdf oiml.org publications"
- areas: P0-05, P0-06
- summary: Example of a normative, test-by-test report format attached to a measuring-instrument recommendation (each OIML instrument Recommendation follows the
  pattern part 1 requirements, part 2 test procedures, part 3 test report format). The report records the results of every type-evaluation test and examination;
  forms derive one-to-one from the test procedures in R 49-2. Mandatory in the OIML Certification System (OIML-CS); recommended in English and/or French for
  cross-border acceptance. Structure: explanatory notes (pass "+", fail "−", n/a; unit names stated in each form; P/F ticks in a summary of type evaluation
  and a checklist), clause 4 type-evaluation report (model submitted, test-equipment information with name, type and reference number for traceability, test
  forms for all meters and for electronic meters), clause 5 initial-verification report, mandatory Annex A list of type documents.
- concepts: test report format; type evaluation report; initial verification report; summary of type evaluation; checklist; EUT; MPE; OIML-CS.
- inputs/outputs: test results per procedure clause -> fixed-layout report forms with pass/fail per test.
- stated-limitations: legal-metrology instrument testing, not product dimensional inspection; included as the pattern of a standardised report format.
- follow-up: other OIML "-3" test report formats (e.g. R 76-2 for weighing instruments); OIML-CS rules.
