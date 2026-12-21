[Home](../../README.md) › [Topics](../README.md) › First article inspection

# First article inspection

[First article](../../glossary/f.md#first-article) inspection checks the first parts made by a new or changed production process against every requirement of the design, and records the result, to show that the process can make conforming parts.
It is the gate this project's CT pipeline is meant to serve, so its rules on records, results and measuring methods shape what the pipeline must deliver.

## In brief

- In aerospace, [first article inspection](../../glossary/f.md#first-article-inspection) (FAI) is a planned, complete, independent and documented check that production processes made a conforming item; it verifies the process, not product acceptance.
- It is due for a new part and again after changes to design, source, process, tooling, material, location or after a production break.
- Its aerospace report has three forms; every characteristic gets a number and a result in drawing units.
- Automotive [production part approval](../../glossary/p.md#production-part-approval-process) adds process evidence and capability at production rate, checked per [cavity](../../glossary/c.md#cavity), tool and line.
- Medical, packaging, additive and nuclear practice validate processes or dedicate items instead of inspecting a first article.
- Civil-aviation authorities run [conformity inspections](../../glossary/c.md#conformity-inspection); US procurement makes first article approval a contract gate.
- Several countries gate series production by commission tests of the first lot; many national texts were not readable.
- The rules say little about [measurement uncertainty](../../glossary/m.md#measurement-uncertainty), and nothing settles whether volumetric reports such as CT are accepted.

## Pages

- [What first article inspection is](fai-definition-and-scope.md) — what FAI is and is not, across sectors, and where it sits in quality-management standards.
- [When first article inspection is required](fai-triggers-and-repeats.md) — first manufacture, change triggers, full or partial repeats, exemptions and waivers.
- [Steps of a first article inspection](fai-process-steps.md) — planning, readiness reviews, making and evaluating the first article, [nonconformances](../../glossary/n.md#nonconformance), approval.
- [First article records and reports](fai-records-and-reports.md) — the aerospace forms, automotive packages, government reports, national records, retention.
- [Measuring and recording results in first article inspection](fai-measurement-and-results.md) — values or pass/fail, repeated features, automated results, method capability, fixtures, CT and scanning.
- [Per-cavity, per-tool and per-site practice](fai-per-cavity-tool-and-site.md) — per part number, cavity, tool, machine and site, with the sample sizes stated.
- [Production part approval and initial-sample approval](production-part-approval.md) — PPAP and German initial-sample approval, and their use outside automotive.
- [Process validation and qualification](process-validation-and-qualification.md) — [installation, operational and performance qualification](../../glossary/i.md#installation-operational-and-performance-qualification), revalidation, frozen processes.
- [First article equivalents across sectors](fai-sector-equivalents.md) — nuclear, space, rail, marine, energy, electronics, castings and defence quality systems.
- [Authority conformity inspection and government first article testing](authority-and-government-first-article.md) — civil-aviation [conformity](../../glossary/c.md#conformity) inspection and US government first article testing.
- [Digital and model-based first article inspection](model-based-fai.md) — characteristics in digital models and the US defence pilot for model-based FAI data.
- [National first article regimes](fai-national-regimes.md) — Russia, Ukraine, China, Japan, Korea, Poland and others.

## How this bears on the pipeline

- [stage S (results data model)](../../stages/S-results-data-model.md) — the record a CT result feeds: the forms, their required fields, characteristic numbering, attachments and [retention periods](../../glossary/r.md#retention-period).
- [stage N (dimensional evaluation)](../../stages/N-dimensional-evaluation.md) — each numbered characteristic needs its own result, as a value in drawing units to the tolerance's decimals, with repeated features handled by stated rules.
- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — the first-article forms have no field for [uncertainty](../../glossary/u.md#uncertainty), while method rules speak of [accuracy ratios](../../glossary/a.md#accuracy-ratio) or uncertainty against the tolerance.
- [stage O (defects, voids and fill)](../../stages/O-defects-voids-fill.md) — additive-manufacturing guidance names CT among acceptance methods, and castings approval includes internal soundness.
- [stage R (calibration and verification workflows)](../../stages/R-calibration-and-verification.md) — measuring equipment must be calibrated and capable for each characteristic; [master samples](../../glossary/m.md#master-sample) validate checking fixtures.
- [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md) — an FAI decides on every characteristic of a part at once.

## Open questions across the subject

- Whether the published Rev C of the aerospace standard differs from the draft that was read.
- How many first articles an FAI needs.
- Whether reports from automated or volumetric measurement, such as CT, are accepted as FAI evidence.
- How measurement uncertainty is stated in FAI records, and how an uncertainty rule (at most 10 % of the smallest tolerance) relates to accuracy-ratio wording.
- Whether product-specific fixtures may serve as the FAI medium: the aerospace standard and one prime contractor disagree.
- Why production-break thresholds differ: two years, 24 months, 90 days, or set by contract.
- How frozen processes and validated parameter windows map onto partial-FAI rules.
- How national commission gates for the first lot relate to per-part FAI records.
- The status of the US defence data item for model-based FAI.
- The legal status of an FAI or production part approval.

<details>
<summary>Terms in other languages</summary>

- Russian:
  - контроль первого изделия (КПИ) — first article inspection; Акт КПИ — FAI act; План по КПИ — FAI plan; Ведомость исполнения — compliance matrix
  - КПИ в полном / неполном объеме — full / partial FAI; опытная партия — pilot lot; заключение о готовности к серийному производству — statement of readiness for series production
  - установочная серия — installation series; первая промышленная партия — first industrial lot; квалификационные испытания — qualification tests
  - приемо-сдаточные / периодические / типовые испытания — acceptance / periodic / type tests
  - постановка продукции на производство; освоение производства — launch into production; литера О1 — design-document literal O1; технологический контроль первой детали
  - процедура одобрения производственных деталей — production part approval; гарантия отгрузки продукции — part submission warrant; одобрение производства автомобильных компонентов
- Ukrainian:
  - перевірка першого виробу — first-article check; FAI-партія — FAI batch
  - типові випробування — type tests after a change; серійний зразок ОВТ — serial weapons item; програма та методика випробувань — test programme and methods
- Chinese:
  - 首件检验 — first-piece inspection; 首件鉴定 — first article qualification (military); 首件鉴定目录 — FAI list
  - 首件鉴定检验报告 — FAI inspection report; 首件鉴定审查报告 — FAI review report
  - 关键件 / 重要件 — critical / important parts; 关键工序 — key process; 人机料法环测 — the "6M" conditions
  - 生产技术基线清单 — production technical baseline list; 配套产品 — supporting products; 有效性 — effectiveness
- Japanese:
  - 初回製品検査 — first article inspection; 初回製品検査報告書 — FAI report; 設計特性 — design characteristic; バルーン文書 — ballooned document
  - 部分的 FAI / 全体的 FAI — partial / full FAI; ベースラインとなる部品番号 — baseline part number
  - 変数データ / 属性データ — variables / attribute data; 測定の不確かさ — measurement uncertainty; 精度比 — accuracy ratio
  - 初期流動管理 — early-stage control; 定常流動 — steady-state flow; 変化点管理 — change-point management; 量産試作 — mass-production trial
  - 品質保証会議 — quality-assurance meeting; 初品検査 — first-article inspection of purchased parts; 初品検査標準 — plant FAI standard; 初回納入部品 — first-delivery parts; 源流管理
- Korean:
  - 최초양산 — initial production; 최초양산품 품질보증 — quality assurance of the initial-production item
  - 초도생산품 / 초도품검사 — first-production item / first article inspection; 형상확인 (PCA) — physical configuration audit
  - 정부품질보증 — government quality assurance; 국방기술품질원 — the defence quality agency
- German:
  - Erstbemusterung — initial-sample approval; Erstmuster — initial sample; Erstmusterprüfung, Erstabmusterung — initial-sample inspection
  - Erstmusterprüfbericht (EMPB) — initial-sample report; Deckblatt — cover sheet; Neubemusterung — new sample submission; Erstmusterfreigabe — initial-sample release
  - Anzeigepflicht — duty to notify changes; Freigabe mit Auflagen — release with conditions; Bemusterung; Vorlagestufen — submission levels
  - Produktionsprozess- und Produktfreigabe (PPF), PPF-Bericht — production process and product approval and its report
  - Formnest — cavity; Kurzzeitfähigkeit (cmk) — short-term capability; Prüfmerkmal — inspection characteristic
- French:
  - revue de premier article / contrôle de premier article — first article inspection; dossier premier article — first-article file
  - gamme figée — frozen routing; qualification technique et industrielle — technical and industrial qualification
  - productibilité — producibility; interruption de fabrication — production break; IPSN — items important to nuclear safety
- Italian:
  - campionatura — initial-sample submission; primo pezzo — first piece; ispezione del primo articolo — first article inspection; PPAP interno — internal PPAP
- Portuguese:
  - aprovação de primeira amostra — first-sample approval; peça modelo — master sample; gabarito de controle — checking fixture
- Spanish:
  - inspección de primer artículo — first article inspection; primeros artículos estructurales — first structural articles
  - control y validación dimensional — dimensional control and validation; piezas de preproducción — pre-production parts
  - Estándar de Inspección de Producto (EIP) — product inspection standard; calibrador GO/NO GO — go/no-go gauge
- Polish:
  - pierwsze egzemplarze produkcyjne — first production units; badania zdawczo-odbiorcze (BZO) — acceptance tests; badania kwalifikacyjne (BK) — qualification tests
  - DTPS — series-production technical documentation; RPW — military representative office; orzeczenie — ruling
  - kontrola pierwszego artykułu / pierwszej sztuki — first article / first piece inspection
- Czech:
  - vzorování — initial sampling; krycí list — cover sheet; měrový protokol — dimensional report; životopis dílu — part history
  - opravné vzorování — corrective resubmission; úroveň předložení — submission level; kontrola prvního kusu — first-piece inspection
  - zástupce státního ověřování jakosti (ZSOJ) — government quality assurance representative

</details>

## See also

- [Formats for result records](../../stages/result-record-formats.md) — the first-article forms beside machine-readable result formats.
- [Report and output formats](../report-formats/README.md) — report and output formats in full.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — uncertainty, capability and decision rules.
- [CAD and PMI inputs](../cad-and-pmi-inputs/README.md) — where characteristics are defined.
- [Defects by material and process](../defects-by-material-and-process/README.md) — defects that first-article and acceptance checks look for.

## Sources

## Built from

- [areas/P0-01/digest.md](../../../areas/P0-01/digest.md) — L3 overview (scope, topics, coverage and gaps, open questions, terminology)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-01; § 3.1, 3.2, 3.3, 3.6, 3.7, 3.8, 3.10; § 4 track T09 and the stage table (row S); § 5.1 track T09 item; § 6.2
- [AREAS.md](../../../AREAS.md) — scope notes and scope additions for P0-01
- [PROJECT.md](../../../PROJECT.md) — "Goal" (FAI as the purpose of the pipeline)
