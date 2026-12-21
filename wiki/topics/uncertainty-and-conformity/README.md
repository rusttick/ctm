[Home](../../README.md) › [Topics](../README.md) › Measurement uncertainty and conformity

# Measurement uncertainty and conformity

Every measured value from a CT pipeline has to fit a general metrology framework: a stated [measurement uncertainty](../../glossary/m.md#measurement-uncertainty), a [traceable](../../glossary/m.md#metrological-traceability) link to the metre, and a [decision rule](../../glossary/d.md#decision-rule) for accepting or rejecting the part.
This folder describes those frameworks themselves, the international guides, standards and national versions; how they are applied to CT is on the stage pages, chiefly [stage Q (uncertainty)](../../stages/Q-uncertainty.md).

## In brief

- The [VIM](../../glossary/i.md#international-vocabulary-of-metrology) fixes the words; the [GUM](../../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement) suite fixes how [uncertainty](../../glossary/u.md#uncertainty) is evaluated, from a first-order formula to Monte Carlo, several outputs and model building.
- Laboratory guides and [accreditation](../../glossary/a.md#accreditation) policies turn the GUM into procedures; top-down routes take uncertainty from [validation](../../glossary/v.md#validation) and interlaboratory data.
- For coordinate measurement the uncertainty is [task-specific](../../glossary/t.md#task-specific-uncertainty): ISO 14253-2, the ISO 15530 series and VDI/VDE 2617 give the routes that CT inherited.
- [Virtual experiments](../../glossary/v.md#virtual-experiment) agree with the GUM [Monte Carlo method](../../glossary/m.md#monte-carlo-method) only under stated conditions.
- JCGM 106 and ISO 14253-1 set the decision rules; accreditation guidance adds [guard bands](../../glossary/g.md#guard-band), risk levels and the wording of reports.
- Gauge studies and capability ratios sit beside [uncertainty budgets](../../glossary/u.md#uncertainty-budget); how they map onto each other for complex geometry is open.
- [Traceability](../../glossary/t.md#traceability) runs from the definition of the metre through national institutes and accredited laboratories; comparison statistics check that the links agree.
- Detection results and learned stages have the thinnest record: one review on [detection uncertainty](../../glossary/d.md#detection-uncertainty), no open source on learned stages.

## Pages

- [Metrology vocabulary and basic concepts](metrology-vocabulary.md) — the VIM, its draft fourth edition, German and national vocabularies, and words with several senses.
- [The GUM and measurement models](gum-and-measurement-models.md) — the GUM suite, the core method, its 2026 amendment, building [measurement models](../../glossary/m.md#measurement-model), NIST guides and worked examples.
- [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md) — Monte Carlo and multivariate propagation, Bayesian methods, and what a [coverage interval](../../glossary/c.md#coverage-interval) means.
- [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md) — EA-4/02, UKAS M3003, ILAC-G17, the German DKD guides, and top-down evaluation from ISO 5725, ISO 21748 and QUAM.
- [Task-specific uncertainty in coordinate measurement](task-specific-dimensional-uncertainty.md) — ISO 14253-2 and PUMA, the ISO 15530 series, VDI/VDE 2617, ASME B89.7, DKD-R 4-5 and research on CMM uncertainty.
- [Simulation, virtual instruments and software validation](simulation-and-virtual-experiments.md) — simulation software requirements, [virtual CMMs](../../glossary/v.md#virtual-cmm), virtual experiments and the GUM, and validating measurement software.
- [Uncertainty from pixels, voxels and quantisation](discretisation-and-quantisation-uncertainty.md) — two worked examples on pixel grids, quantised digital readings, and what they mean for CT voxels.
- [Decision rules and the risk of wrong decisions](decision-rules-and-conformity-risk.md) — JCGM 106, the ISO 14253 parts, ASME B89.7.3.1, risks and costs, and many characteristics on one item.
- [Statements of conformity and guard bands in practice](statements-of-conformity-in-practice.md) — ILAC-G8 and its successor, Eurachem/CITAC and EUROLAB guidance, report wording, and [conformity](../../glossary/c.md#conformity) of measuring instruments.
- [Measurement system analysis and capability](measurement-capability-and-msa.md) — MSA, VDA 5, ISO 22514, VDI/VDE 2617-8, and ratios between uncertainty and tolerance.
- [Traceability and the calibration hierarchy](traceability-and-calibration-hierarchy.md) — the ILAC policies, [calibration and measurement capability](../../glossary/c.md#calibration-and-measurement-capability), the metre, and dimensional traceability in practice.
- [Comparing and combining measurement results](comparing-and-combining-results.md) — E_n, [key comparisons](../../glossary/k.md#key-comparison) under the [CIPM MRA](../../glossary/c.md#cipm-mra), model choice, inconsistent data and reconciliation.
- [Uncertainty beyond measured values: detection, examination and learned stages](detection-examination-and-learned-stages.md) — nominal properties, when a test needs an uncertainty, detection uncertainty, and learned stages.
- [National adoptions and guidance on uncertainty and conformity](national-uncertainty-and-conformity-guidance.md) — national adoptions and guidance in China, Japan, Korea, Russia, Germany, France, Italy and other countries.

## How this bears on the pipeline

- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — every framework here; the CT routes are on [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md), [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md), [Propagating uncertainty through point clouds and fitted features](../../stages/point-cloud-uncertainty-propagation.md) and [Uncertainty of learned stages](../../stages/uncertainty-of-learned-stages.md).
- [stage R (calibration and verification workflows)](../../stages/R-calibration-and-verification.md) — traceability, calibration and measurement capability, test uncertainty in acceptance and reverification.
- [stage N (dimensional evaluation)](../../stages/N-dimensional-evaluation.md) — task-specific uncertainty of each evaluated characteristic, and the decision rule that turns it into accept or reject.
- [stage H (interpolation and sampling)](../../stages/H-interpolation.md) — voxel discretisation of boundaries.
- [stage M (multi-scan fusion)](../../stages/M-multi-scan-fusion.md) — statistics for comparing and combining results, and Bayesian prediction across stages.
- [stage O (defects, voids and fill)](../../stages/O-defects-voids-fill.md) — detection uncertainty and [probability of detection](../../glossary/p.md#probability-of-detection) for [defects](../../glossary/d.md#defect).
- [stage S (results data model)](../../stages/S-results-data-model.md) — statements of conformity, decision rules and uncertainties in the result record.
- [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md) — the joint decision over all characteristics of a [first article](../../glossary/f.md#first-article).

## Open questions across the subject

- How JCGM 106 (probabilistic, with a prior) and ISO 14253-1 (default rule, uncertainty burden on the prover) relate in one contract.
- How decisions on hundreds of characteristics of one first article combine; the only joint treatment found is from chemistry.
- How capability ratios (VDA 5, VDI/VDE 2617-8, ISO 22514-7, MSA) map onto expanded uncertainty from a GUM budget for complex geometric characteristics.
- When a virtual experiment may stand in for a GUM evaluation.
- How a GUM Supplement 1 coverage interval should be read.
- How traceability is carried when an upstream result is only a conformity statement.
- How the uncertainty of a learned measurement stage is evaluated and made traceable.

<details>
<summary>Terms in other languages</summary>

- German:
  - Messunsicherheit; Messunsicherheitsbilanz — uncertainty budget; Einflussgröße — influence quantity; Empfindlichkeitskoeffizient — sensitivity coefficient; Überdeckungswahrscheinlichkeit — coverage probability
  - Prüfprozesseignung — test process suitability; Messsystemanalyse; Messprozesseignung; Rückführung / Rückführbarkeit
  - Entscheidungsregel — decision rule; Konformitätsaussage — conformity statement; Schutzabstand g = h·U — guard band; Messfähigkeitsindex — C_m; Prüfunsicherheitsverhältnis — TUR
  - Messabweichung — error of measurement; Grenzwert der Längenmessabweichung — MPE; Prüfwertunsicherheit — test value uncertainty (ISO 14253-5)
  - Zwischenprüfung — intermediate check; Kalibrierschein; Quantisierung
- French:
  - incertitude de mesure; Vocabulaire international de métrologie; mise en pratique; traçabilité métrologique; règle de décision
  - zone de conformité / zone d'incertitude / zone de non-conformité; erreur maximale tolérée (EMT) — MPE; bilan d'incertitude
  - raccordement — traceability link; défauts équivalents — equivalent defects; méthode de permutation (multiretournement) — permutation (multi-reversal) method
- Czech:
  - nejistota měření; kalibrační a měřicí schopnost (CMC); rozhodovací pravidlo — decision rule
  - výrok o shodě — statement of conformity; prohlášení o shodě — product declaration of conformity; mez přijetí — acceptance limit; ochranné pásmo — guard band; jednoduché přijetí — simple acceptance
  - celková shoda / dílčí shody — overall / partial conformity; substituční metoda — substitution method
- Russian:
  - ключевые сличения — key comparisons; опорное значение — reference value; неопределенность измерений; целевая неопределенность — target uncertainty
  - правило принятия решения — decision rule; вероятность соответствия — conformance probability; защитная полоса — guard band; приемочная граница — acceptance limit; правило простого принятия — simple acceptance
  - интервал охвата — coverage interval; коэффициент охвата — coverage factor; аттестация ПО — software validation; ГСИ
- Chinese:
  - 测量不确定度; 判定规则 — decision rule; 符合性声明 — statement of conformity; 容许限/规范限 — tolerance (specification) limit; 接受限 — acceptance limit; 保护带 — guard band
  - 简单接受 (风险共担) — simple acceptance (shared risk); 特定风险 / 全局风险 — specific / global risk; 合格概率 — conformance probability; 测量能力指数 C_m — measurement capability index
  - 准确度法 — accuracy method; 检定 — legal verification; 修改采用 / 等同采用 — modified / identical adoption
- Japanese:
  - 測定不確かさ / 測定の不確かさ; 不確かさのバジェット — uncertainty budget; 包含係数 — coverage factor; 校正測定能力 — CMC
  - 適合性の表明 — statement of conformity; 判定ルール — decision rule; 定量結果 / 半定量結果 / 定性結果 — quantitative / semi-quantitative / qualitative result
  - 形体計測 — feature-based metrology; タスク固有の不確かさ — task-specific uncertainty; アーティファクト校正 — artifact calibration; 計測用語 (JIS Z 8103)
- Korean:
  - 측정불확도; 의사결정 규칙 — decision rule; 적합성 진술 — statement of conformity; 허용한계 — tolerance limit; 채택한계 — acceptance limit; 보호대역 — guard band
  - 단순채택 (공유 리스크) — simple acceptance (shared risk); 특정 리스크 / 글로벌 리스크 — specific / global risk; 시험 불확도비 — TUR
- Italian:
  - dichiarazione di conformità; regola decisionale; accettazione semplice; banda di guardia — guard band; probabilità di conformità
  - rischio di falsa accettazione (PFA) — probability of false acceptance; indice di capacità di misura — measurement capability index
- Polish:
  - zasada podejmowania decyzji — decision rule; stwierdzenie zgodności — statement of conformity; granica akceptacji; pasmo ochronne — guard band; prosta akceptacja — simple acceptance
  - ryzyko specyficzne / ogólne — specific / global risk; niepewność wykrywania — detection uncertainty; prawdopodobieństwo wykrycia (POD)
- Spanish:
  - incertidumbre de medida; regla de decisión; límite de aceptación; zona de seguridad — guard band; riesgo del consumidor / del fabricante; índice de capacidad de medición; trazabilidad metrológica
- Portuguese:
  - incerteza-padrão — standard uncertainty; incerteza expandida; fator de abrangência — coverage factor; probabilidade de abrangência; bandas de guarda — guard bands
  - limite de aceitação — acceptance limit; reconciliação de dados — data reconciliation; máquina de medir a três coordenadas; erro volumétrico — volumetric error

</details>

## See also

- [CT standards and performance verification](../ct-standards-and-verification/README.md) — CT-specific standards, acceptance tests and guidelines that apply these frameworks.
- [Reference objects and calibration artefacts](../reference-objects/README.md) — the calibrated objects that experimental routes and traceability need.
- [Tolerancing: GD&T and GPS](../tolerancing-gdt-gps/README.md) — the tolerances that conformity is judged against, and the measurand.
- [Report and output formats](../report-formats/README.md) — how uncertainty and conformity are written in reports and formats.
- [First article inspection](../first-article-inspection/README.md) — the inspection these decisions serve.
- [Digital quality infrastructure](../digital-quality-infrastructure/README.md) — machine-readable certificates and conformity statements.

## Sources

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L3 area overview (scope, coverage, additions, gaps, open questions, terminology) and all L2 topic digests
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06; § 3.1, 3.2, 3.3, 3.7, 3.10; § 4 tracks T01, T04, T05 and the stage table; § 5.1 items of P0-06; § 5.2; § 6.2; disposition of merged proposals P0-19 and P0-20
- [AREAS.md](../../../AREAS.md) — scope note and scope additions for P0-06; proposed areas P0-19 and P0-20
