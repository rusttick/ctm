[Home](../../README.md) › [Topics](../README.md) › Report and output formats

# Report and output formats

An inspection ends in documents and files: forms signed by people, [machine-readable](../../glossary/m.md#machine-readable) results, certificates, and the records kept behind them.
Every [first article](../../glossary/f.md#first-article) and measurement report format is a design input for this project, so this folder describes what each format and rule asks an inspection to hand over, and in what form.

## In brief

- First article and approval reports are forms for people: the aerospace three-form report, the automotive warrant and dimensional results, the German approval report, defence report outlines.
- [QIF](../../glossary/q.md#qif) results and statistics are the open machine-readable format for dimensional results; DML, STEP AP219 and DMIS output came before or beside it.
- [Uncertainty](../../glossary/u.md#uncertainty) is required on [calibration certificates](../../glossary/c.md#calibration-certificate), optional in QIF, modelled fully in STEP and D-SI, and absent from first-article forms.
- Accredited laboratories and inspection bodies must give reports a set content, including a [decision rule](../../glossary/d.md#decision-rule) for any [statement of conformity](../../glossary/c.md#conformity-assessment).
- Calibration certificates, [conformity](../../glossary/c.md#conformity) certificates and [test reports](../../glossary/t.md#test-report) are becoming signed XML files; [material certificates](../../glossary/m.md#material-certificate) have typed levels of [validation](../../glossary/v.md#validation).
- Rules for [electronic records](../../glossary/e.md#electronic-record) ask for [audit trails](../../glossary/a.md#audit-trail), kept original data, bound signatures and defined retention.
- Space, nuclear, defence, medical-device and construction rules fix record contents; the CT report clause itself was not readable.

## Pages

- [First article and approval report forms](fai-and-approval-report-forms.md) — the aerospace forms, automotive and German approval reports, GD&T reporting, the defence report outline, national inspection files.
- [Records, reports and certificates](inspection-records-reports-and-certificates.md) — how records, reports and certificates differ across sectors and countries.
- [QIF results and statistics](qif-results-and-statistics.md) — the QIF results and statistics documents, their uses, version 4.0, and SPC [data exchange](../../glossary/d.md#data-exchange).
- [Lineage of results formats](results-format-lineage.md) — the 2006 roadmap, DML, the first QIF [schemas](../../glossary/s.md#schema), STEP AP219 and AP235, DMIS output, neighbouring formats.
- [Uncertainty in reports and result formats](uncertainty-in-report-formats.md) — how certificates, forms, QIF, STEP and D-SI state uncertainty and digits.
- [Reports of laboratories and inspection bodies](laboratory-and-inspection-body-reports.md) — ISO/IEC 17025 and 17020 report content, conformity statements, national rules, a fixed OIML layout.
- [Digital certificates and reports as outputs](digital-certificates-and-reports.md) — the [digital calibration certificate](../../glossary/d.md#digital-calibration-certificate) in use, related certificate types, [digital test reports](../../glossary/d.md#digital-test-report).
- [Material certificates and product inspection documents](material-inspection-documents.md) — material certificate types and contents, machine-readable steel certificates.
- [Electronic records, signatures and data integrity](electronic-records-and-data-integrity.md) — electronic records and signatures, [data integrity](../../glossary/d.md#data-integrity), seals, anti-forgery, retention.
- [CT and NDT report clauses](ct-and-ndt-report-clauses.md) — the CT report clause, the space NDT report, example layouts, image-based measurement reports.
- [Record and document requirements by sector](sector-record-requirements.md) — space, defence, nuclear, oil and gas, rail, electronics, medical devices, construction, power generation.
- [Additive manufacturing data and build records](additive-manufacturing-data-records.md) — space build and verification reports, AM data dictionaries and models, data-package standards.
- [National report conventions](national-report-conventions.md) — what was found country by country, and where it is described.

## How this bears on the pipeline

- [stage S (results data model)](../../stages/S-results-data-model.md) — the result record: which format carries values, uncertainty, decisions and identity, and how records are signed and kept.
- [stage N (dimensional evaluation)](../../stages/N-dimensional-evaluation.md) — each numbered characteristic needs its own reported value, with rules for repeated features and positional values.
- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — the uncertainty a report must state, its coverage and its number of digits.
- [stage O (defects, voids and fill)](../../stages/O-defects-voids-fill.md) — NDT report items: registration and acceptance levels, appraisal of indications, CT on additively made parts.
- [stage R (calibration and verification workflows)](../../stages/R-calibration-and-verification.md) — equipment calibration status, metrological confirmation and calibration certificates behind each result.
- [stage A (scan planning)](../../stages/A-scan-planning.md) — a space rule on [voxel size](../../glossary/v.md#voxel-size) for [defect](../../glossary/d.md#defect) detection in additively made parts.
- [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md) — conformity statements across all characteristics of a first article.
- [Formats for result records](../../stages/result-record-formats.md) and [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — the formats and integrity methods as carriers of a CT result.

## Open questions across the subject

- How the aerospace Form 3, the American measurement-reporting standard, QIF results, the space inspection-report definition, the NDT report definition and DICOM measurement reports overlap or conflict.
- How QIF's optional combined uncertainty, without a stated [coverage factor](../../glossary/c.md#coverage-factor), maps to D-SI and to STEP [qualified measures](../../glossary/q.md#qualified-measure).
- Which certificate or report type, if any, carries a first article or CT inspection result.
- The text of the CT report clause in ISO 15708-3 and of CT report requirements elsewhere.
- A freely readable first-article report clause outside aerospace; free field lists for the automotive warrant and the German approval report.
- Whether the 1997 defence report outline has a later revision.
- What "dynamic data" for reproducing a result means when the primary data are CT projections and volumes.

<details>
<summary>Terms in other languages</summary>

- German:
  - Produktionsprozess- und Produktfreigabe (PPF) — production process and product approval; Erstmusterprüfbericht; Deckblatt — cover sheet
  - Messprotokoll; Prüfbericht; digitaler Prüfbericht — digital test report; Prüfprozesseignung; Format des Prüfberichtes — test report format
  - Qualitätsprüf-Zertifikat — quality inspection certificate; Prüfbescheinigung; Werksbescheinigung; Werkszeugnis; Abnahmeprüfzeugnis
  - Dokumentierte Information und Aufbewahrung — documented information and retention
- Chinese:
  - 首件鉴定 — first article qualification; 首件检验; 首件鉴定检验报告 — FAI inspection report; 首件鉴定目录 — FAI item list; 首件生产过程原始记录 — first-piece production original records; 审查报告 — review report
  - 检验规程 — inspection specification; 检验记录 — inspection record; 检验报告 — inspection report; 产品合格证明 — proof of product conformity; 产品履历本 — product logbook; 关键过程实测记录 — measured-data records of critical processes
  - 电子检验检测报告 — electronic inspection and testing report; 电子签章 — electronic seal
  - 检验批质量验收记录 — inspection-lot acceptance record; 主控项目 — main control items; 一般项目 — general items; 允许偏差 — allowable deviation; 实测数据 — measured points; 抽样数量 — sample size
  - 自检报告 — self-test report; 单项判定结论 — single-item verdict; 产品技术要求 — product technical requirements
- Russian:
  - протокол испытаний — test report; реквизиты — mandatory elements of the form; ГОСТ Р 58973
  - операционная карта технического контроля (КТК) — inspection operation card; контролируемые параметры — controlled parameters
  - поверка — verification; свидетельство о поверке — verification certificate; извещение о непригодности — notice of unfitness
  - ФГИС «Аршин» — the federal information fund for verification results; усиленная квалифицированная электронная подпись — enhanced qualified electronic signature
- Japanese:
  - 検査成績書; 試験成績書; ミルシート — mill sheet; 検査文書 — inspection documents (JIS G 0415); 寸法検査 — dimensional inspection
  - 検査データ改ざん; 品質不正
- Korean:
  - 시험성적서 — test report; 성적서 위·변조 방지 — prevention of forged or altered reports; 디지털시험성적서 — digital test report; 전자문서지갑 — electronic document wallet
  - 초도품검사 — first article inspection; KOLAS 공인성적서
- French:
  - constat de vérification — verification report; certificat d'étalonnage — calibration certificate
  - dossier de contrôle — inspection file; dossier de définition — definition file; revue premier article
- Italian:
  - rapporto di prova (RdP) — test report; rapporto di taratura (RdT); presentazione semplificata — simplified presentation; regola decisionale — decision rule; marchio ACCREDIA — accreditation mark
- Spanish:
  - informe de ensayo; informe de inspección; integridad de datos — data integrity; datos dinámicos — dynamic data; audit trail
- Czech:
  - protokol o zkoušce; výstupní kontrola a zkoušení — final inspection and test; Osvědčení o jakosti a kompletnosti — the Czech name of the certificate of conformity
- Polish (searched; no usable sources):
  - protokół z badań; sprawozdanie z badań; świadectwo wzorcowania
- Portuguese:
  - processo metrológico; análise e relatórios de informação metrológica — analysis and reporting of metrological information; relatório de inspeção; certificado de calibração; expressão da incerteza — expression of uncertainty
- Slovak:
  - Protokol o skúške — the title of the test report clause in Slovak previews; Vzor skúšobného protokolu — example test report

</details>

## See also

- [First article inspection](../first-article-inspection/README.md) — what a first article inspection requires of its records.
- [Digital quality infrastructure](../digital-quality-infrastructure/README.md) — machine-readable certificates, units, identifiers and signing.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — uncertainty frameworks and decision rules.
- [CAD and PMI inputs](../cad-and-pmi-inputs/README.md) — the input side of QIF and DMIS, where characteristics are defined.
- [CT data formats and metadata](../ct-data-formats/README.md) — CT data and metadata formats, including DICONDE.
- [Reproducibility and archival](../reproducibility-and-archival/README.md) — provenance and long-term archival of records.

## Sources

## Built from

- [areas/P0-05/digest.md](../../../areas/P0-05/digest.md) — L3 overview (scope, topics, gaps, open questions, terminology); L2 topic digests
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-05; § 3.1, 3.2, 3.4, 3.6, 3.7, 3.8, 3.10; § 4 block T09, the disposition of merged proposals (P0-21) and the stage table (row S); § 5.1 items of P0-05; § 5.2; § 6.2
- [AREAS.md](../../../AREAS.md) — P0-05 scope notes and scope additions; proposed area P0-21
- [PROJECT.md](../../../PROJECT.md) — "Scope" (every FAI and measurement report format is a design input)
