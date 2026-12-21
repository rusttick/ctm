[Home](../../README.md) › [Topics](../README.md) › CT standards and performance verification

# CT standards and performance verification

These are the documents that say how an industrial CT system is specified, tested on site and qualified for a task, and how a CT laboratory proves its competence.
They decide what a stated CT accuracy means and what evidence a measurement result can lean on, so they frame every verification step of the pipeline.

## In brief

- A CT system that measures dimensions is tested like a [coordinate measuring machine](../../glossary/c.md#coordinate-measuring-machine): calibrated spheres for [probing errors](../../glossary/p.md#probing-error) and calibrated lengths for [length errors](../../glossary/l.md#length-measurement-error), each against a [maximum permissible error](../../glossary/m.md#maximum-permissible-error).
- No ISO part for CT measuring systems is published: the draft ISO/DIS 10360-11 was deleted in 2022, and German, American and Japanese documents with different test layouts are used side by side.
- Simulations show where test spheres must sit to reveal geometry errors; studies on real systems show that the surface threshold and the protocol can decide whether a system passes.
- German guidelines give the route to [task-specific uncertainty](../../glossary/t.md#task-specific-uncertainty) with [calibrated workpieces](../../glossary/c.md#calibrated-workpiece) and set [qualification tests](../../glossary/q.md#qualification-test) before simulation may replace them.
- On the NDT side, the ISO 15708 series, ASTM practices and Chinese standards cover CT operation, image quality and system [qualification](../../glossary/q.md#qualification); detail-detection measures are being standardised now.
- A few CT [interlaboratory comparisons](../../glossary/i.md#interlaboratory-comparison) were run; most primary reports could not be read.
- [Accreditation](../../glossary/a.md#accreditation) rests on ISO/IEC 17025 and on proficiency-testing policies; no accredited CT proficiency-testing scheme was found, and only Japanese and Chinese sources describe CT within accreditation.
- Many standards were read only as previews, and ASTM and joint ISO/ASTM documents are held by designation, title and edition only.

## Pages

- [Acceptance and reverification test documents for CT](ct-acceptance-test-documents.md) — ISO/DIS 10360-11, VDI/VDE 2630-1.3, ASME B89.4.23, JIS B 7440-11 and the symbol grammar of ISO 10360-102.
- [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md) — characteristics, test lengths, MPE forms and [test value uncertainty](../../glossary/t.md#test-value-uncertainty) side by side.
- [Test positions and sensitivity to geometry errors](ct-test-positions-and-geometry-errors.md) — the NIST sensitivity studies and the 66 % versus 85 % question.
- [Operator choices in CT performance tests](operator-choices-in-ct-verification.md) — threshold, protocol and prior knowledge in performance tests.
- [History and status of CT standardisation](ct-standardisation-history-and-status.md) — the ISO 10360-11 history, planned ISO 15708-5, ASTM and ISO/ASTM drafts.
- [The VDI/VDE 2630 guideline series](vdi-vde-2630-series.md) — the German guideline series part by part, with influencing variables and good practice.
- [Task-specific uncertainty and test-process suitability for CT](ct-task-specific-uncertainty-standards.md) — VDI/VDE 2630-2.1 to 2.3 and national CT [uncertainty](../../glossary/u.md#uncertainty) studies.
- [CT vocabulary standards](ct-vocabulary-standards.md) — ISO 15708-1, VDI/VDE 2630-1.1, JIS B 7442, and words with several meanings.
- [NDT standards for CT systems](ndt-ct-standards.md) — ISO 15708, EN 16016, the ASTM designations and the Chinese GB/T and GJB standards.
- [Image quality and resolution verification](ct-image-quality-verification.md) — MTF, CDF, CDD, detail detection sensitivity, line pairs, [density resolution](../../glossary/d.md#density-resolution).
- [CT interlaboratory comparisons](ct-interlaboratory-comparisons.md) — CT Audit, a French comparison, an additive round robin and what was not read.
- [Proficiency testing and the scoring of comparisons](proficiency-testing-and-scoring.md) — ISO/IEC 17043, ISO 13528, scores, small comparisons and [key comparisons](../../glossary/k.md#key-comparison).
- [Accreditation of CT laboratories](accreditation-of-ct-laboratories.md) — ISO/IEC 17025, ILAC and EA policy, inspection bodies, Japan and China.
- [CT standards for additive manufacturing](additive-manufacturing-ct-standards.md) — ASTM and ISO/ASTM documents and coupon protocols for additive parts.
- [National CT standards and practice](national-ct-standards.md) — country by country, including what was not found.

## How this bears on the pipeline

- [stage R (calibration and verification workflows)](../../stages/R-calibration-and-verification.md) — acceptance, reverification and interim tests, [reference objects](../../glossary/r.md#reference-object) and comparisons are the verification workflows of the pipeline.
- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — task-specific uncertainty with calibrated workpieces or qualified simulation; test value uncertainty of verification tests.
- [stage P (data quality and limits)](../../stages/P-data-quality.md) — image-quality measures (MTF, CDF, CDD, detail detection sensitivity) as indicators of data quality.
- [stage F (noise and resolution)](../../stages/F-noise-and-resolution.md) — [resolution](../../glossary/r.md#resolution) test methods: edges, discs, line pairs and 3D line-pair objects.
- [stage I (surface determination)](../../stages/I-surface-determination.md) — the threshold can turn a passed [acceptance test](../../glossary/a.md#acceptance-test) into a failed one; probing size and form tests are sensitive to it.
- [stage A (scan planning)](../../stages/A-scan-planning.md) — the ISO draft rates a maximum [penetration length](../../glossary/p.md#penetration-length) per [material class](../../glossary/m.md#material-class) together with [tube voltage](../../glossary/t.md#tube-voltage), power, [prefilter](../../glossary/p.md#prefilter) and [exposure time](../../glossary/e.md#exposure-time).
- [stage C (geometry calibration)](../../stages/C-geometry-calibration.md) — the test-position studies tie each geometry error to the test lengths that reveal it.
- [stage O (defects, voids and fill)](../../stages/O-defects-voids-fill.md) — detail-detection measures, ISO 15708-4 qualification of [defect](../../glossary/d.md#defect) testing and additive-specific CT documents.

## Open questions across the subject

- Which document a CT acceptance test should cite while no ISO part is published.
- How results with prior-knowledge qualifiers (PreK, CAD) relate to CAD-based [surface determination](../../glossary/s.md#surface-determination) in a pipeline.
- How z, ζ and E_n scores behave for CT comparisons when participants' task-specific uncertainties are poorly known.
- Whether an MPE linear in length remains valid up to 85 % of the volume diagonal.
- How operator choices (threshold, fit, filter, protocol) can be separated from system performance in acceptance tests and comparisons.
- Whether a CT laboratory without a proficiency-testing scheme can rely on small comparisons (at most seven participants) with a reference value from a metrology institute or a CMM.

<details>
<summary>Terms in other languages</summary>

- German:
  - Annahmeprüfung — acceptance test; Bestätigungsprüfung — reverification test; Zwischenprüfung, Überwachung — interim check, monitoring
  - Störkörper — obstructive body; Strukturauflösung — structural resolution; kalibriertes Werkstück — calibrated workpiece
  - aufgabenspezifische Messunsicherheit — task-specific measurement uncertainty; Prüfprozesseignung — test-process suitability
  - Bestimmung der Messunsicherheit durch Simulation — simulation-based uncertainty; Basisqualifizierung — basic qualification; Durchstrahlungssimulation — radiographic simulation; digitale Nachbildung — digital replica
  - Qualifizierung — qualification; Ringvergleich — interlaboratory comparison; Eignungsprüfung — proficiency testing
- Japanese:
  - 受入検査 / 定期検査 — acceptance test / reverification test; 中間点検 — interim check
  - 空間長さ測定誤差 — volumetric length measurement error; プロービング形状誤差 / 寸法誤差 — probing form / size error; 日本独自に制定 — established independently in Japan
  - 構造分解能 — structural resolution; コントラスト分解能 / 濃度分解能 — contrast / density resolution; 透過能力 — penetration ability
  - JIS B 7442 term groups: CT性能関連用語; 線源系; 検出系; 走査系; 再構成系; 表示解析系; アーチファクト系
  - 試験所間比較 — interlaboratory comparison; 技能試験 — proficiency testing; 校正測定能力 — CMC
  - 参加の正当性評価 — justification of participation; 代替アプローチ — alternative approach; 処置基準 — action criteria
- Chinese:
  - 空间分辨力 — spatial resolution; 密度分辨力 — contrast / density resolution; 测试卡 — test phantom
  - 圆盘法 — disc (edge MTF) method; 线对卡法 — line-pair gauge method; 调制度 — modulation; 塞规片 — feeler-gauge leaves
  - 最大可检测钢厚度 — maximum detectable steel thickness; 哑铃球 — sphere dumbbell
  - 尺寸测量型工业CT — dimensional-measurement industrial CT; 校准规范 — calibration specification (JJF); 缺欠 — imperfection
  - 实验室认可 — laboratory accreditation; 核查 — intermediate check; 实验室间比对 — interlaboratory comparison; 能力验证 — proficiency testing
- Polish:
  - błąd pomiaru długości E — length measurement error; błąd próbkowania — probing error
  - parametry wymiarowo-materiałowe GS/GF/GG — material- and geometry-dependent errors
  - pomiar „w obrazie” (St) / „na obrazie” (Tr) — in-image / on-image measurement; wzorzec kulowy; stopniowy stożek cylindryczny — stepped cylinder cone
  - porównanie międzylaboratoryjne — interlaboratory comparison
- Czech:
  - přístrojová nejistota — instrument uncertainty; strannost — bias; etalon / pracovní etalon — measurement standard / working standard
  - TNI 01 0115 — the Czech metrology vocabulary; přejímací a periodické zkoušky — acceptance and periodic tests; mezilaboratorní porovnání — interlaboratory comparison
- Russian:
  - информативность РКТ — information value of X-ray CT; метрологическое обеспечение — metrological assurance
  - ФПМ — MTF; функция распознавания контраста — contrast discrimination function; диаграмма контраст-детализация — contrast-detail diagram; пространственное разрешение — spatial resolution
- Italian: verifica delle prestazioni
- Spanish: verificación de prestaciones
- Portuguese: verificação de desempenho
- French: comparaison interlaboratoires

</details>

## See also

- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md) — the verification workflows of the pipeline.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — uncertainty, traceability, decision rules and comparison statistics.
- [Reference objects and calibration artefacts](../reference-objects/README.md) — the artefacts these tests use.
- [X-ray physics and material limits](../xray-physics-and-material-limits/README.md) — the physics behind material classes and penetration limits.
- [Defects by material and process](../defects-by-material-and-process/README.md) — what NDT CT is meant to find.
- [Report and output formats](../report-formats/README.md) — CT, NDT and laboratory report clauses.

## Sources

## Built from

- [areas/P0-07/digest.md](../../../areas/P0-07/digest.md) — L3 overview (scope, topics and coverage, snowball and language-sweep additions, gaps, open questions, terminology); L2 topics
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-07; § 3.1, 3.2, 3.3, 3.5, 3.6, 3.10; § 4 tracks T01, T02, T03 and the stage table; § 5.1 items for P0-07; § 5.2; § 6.2; § 7
- [AREAS.md](../../../AREAS.md) — scope notes and scope additions for P0-07
