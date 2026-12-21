[Home](../../README.md) › [Topics](../README.md) › Tolerancing: GD&T and GPS

# Tolerancing: GD&T and GPS

Drawings and 3D models state how far each feature of a part may depart from its nominal size, shape, orientation and position, using the symbols and rules of ISO [geometrical product specifications](../../glossary/g.md#geometrical-product-specifications) (GPS), ASME Y14.5 [geometric dimensioning and tolerancing](../../glossary/g.md#geometric-dimensioning-and-tolerancing) (GD&T), or a national or legacy dialect of either.
A CT measurement can only be judged against such a specification once it is clear exactly what the specification asks to be measured, and that differs between systems, editions and countries.

## In brief

- Two international systems dominate: ISO GPS, more than 100 narrow standards built on an operator model, and ASME Y14.5 with its mathematical companion Y14.5.1.
- They share most symbols but differ in defaults: ISO's [independency principle](../../glossary/i.md#independency-principle) against ASME's [Rule #1](../../glossary/e.md#envelope-requirement); identical callouts can define different [measurands](../../glossary/m.md#measurand).
- Datums, sizes, [general tolerances](../../glossary/g.md#general-tolerance), patterns and surface texture each have their own standards, most of them revised in the last decade and nearly all paywalled.
- ISO GPS leaves several things open: the default filter, partitioning, and for most zone tolerances how one measured value is derived.
- Castings, mouldings, weldments, composites, extrusions and additive parts often follow process-specific standards, some not consistent with GPS.
- Old drawings follow superseded editions: earlier ASME editions, older ISO 1101, and German, Soviet, Polish, Czechoslovak and French standards with other defaults.
- National editions in Japan, China, Korea and Russia lag or modify ISO; several of their texts could not be read.

## Pages

- [The ISO GPS system and its concepts](gps-system-and-concepts.md) — the GPS committee and matrix, the fundamental principles, the operator model, features and characteristics.
- [ASME Y14.5 and the American standards line](asme-y14-5-system.md) — ASME Y14.5-2018, its defaults, the mathematical definition Y14.5.1, gauging philosophy and [composite tolerances](../../glossary/c.md#composite-tolerance).
- [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md) — term pairs, default rules, differences in meaning, and mapping one system onto the other.
- [Geometrical tolerances and their modifiers](geometrical-tolerances-and-modifiers.md) — ISO 1101, profiles, patterns and [combined zones](../../glossary/c.md#combined-zone), material requirements, [non-rigid parts](../../glossary/n.md#non-rigid-part), cones and edges.
- [Datums and datum systems](datums-and-datum-systems.md) — ISO 5459, ASME datum frames, how the fit changes the frame, data models and national indication rules.
- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md) — kinds of size, envelope against independency, ± on non-sizes, size terminology, local size questioned.
- [General tolerances](general-tolerances.md) — ISO 22081, the ISO 2768 succession, German values and 3D models, legacy and process-specific tables.
- [Statistical and population tolerancing](statistical-tolerancing.md) — population specifications, ASME [statistical tolerancing](../../glossary/s.md#statistical-tolerancing), statistical size and rank-order zones.
- [Formal semantics and proposed tolerancing languages](tolerance-semantics-and-languages.md) — interpretation and representation models, early theories, [GeoSpelling](../../glossary/g.md#geospelling), ontologies and proposed alternative languages.
- [The measurand and verification of tolerances](tolerance-measurand-and-verification.md) — operators, deriving one value from a zone, open defaults, GPS [uncertainty](../../glossary/u.md#uncertainty) terms, verification standards.
- [Surface texture indications](surface-texture-indications.md) — ISO 21920 profile and ISO 25178 areal indications, acceptance rules, functional specification.
- [Tolerancing specific to manufacturing processes](process-specific-tolerancing.md) — castings, mouldings, welded structures, composites, extrusion product standards and additive lattices.
- [Legacy editions on old drawings](legacy-tolerancing-editions.md) — the American and ISO edition chains, German legacy rules, the UK and Canadian standards.
- [National dialects: Japan, China and Korea](national-dialects-asia.md) — Japan, China and Korea.
- [National dialects: Europe and the Americas](national-dialects-europe-and-americas.md) — Russia, Poland, Czechoslovakia, Germany, France, Spain, Italy and Brazil.

## How this bears on the pipeline

- [stage N (dimensional evaluation)](../../stages/N-dimensional-evaluation.md) — the main consumer: every callout evaluated on CT data needs its measurand, defaults, filter and fitting rule fixed by the governing standard and edition.
  - [Fitting geometric elements](../../stages/fitting-geometric-elements.md) — the association criteria the standards name.
  - [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md) — [tolerance zones](../../glossary/t.md#tolerance-zone) turned into values and verdicts.
  - [ISO 16610 profile and surface filters](../../stages/iso-16610-filters.md) — the filters ISO GPS does not set by default.
- [stage L (registration)](../../stages/L-registration.md) — datums and [datum reference frames](../../glossary/d.md#datum-reference-frame); the ASME constrained least-squares default and other fitting choices ([Datum and best-fit alignment](../../stages/datum-and-best-fit-alignment.md)).
- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — specification and [method uncertainty](../../glossary/m.md#method-uncertainty), and the [definitional uncertainty](../../glossary/d.md#definitional-uncertainty) of an ill-defined measurand, join the [measurement uncertainty](../../glossary/m.md#measurement-uncertainty).
- [stage I (surface determination)](../../stages/I-surface-determination.md) — one proposal checks [conformity](../../glossary/c.md#conformity) on the voxel volume directly, without a surface; whether that can state conformity is open.
- [stage S (results data model)](../../stages/S-results-data-model.md) — results are reported per tolerance; ASME has a reporting standard built on its actual values.

## Open questions across the subject

- How a single measured value is derived from most ISO zone tolerances, and how ISO filters and partitioning default.
- Whether SZ, CZ or CZR are mandatory for patterns: ISO 5458:2018 and ISO 1101:2017 disagree.
- Which ISO 1101 cases cannot be mapped to ASME, and how ISO 5459 datum association compares with ASME's constrained least squares.
- How ISO statistical size relates to ASME statistical tolerancing.
- Whether ISO 22081 replaces ISO 2768-2, and what values the draft successor of ISO 2768-1 holds.
- Which edition of Y14.5 the 2019 Y14.5.1 supports.
- Whether a voxel comparison can state conformity, and how lattice measurands should be sampled and registered.
- Whether the substitute-feature meaning of the Polish legacy standard also held for the Soviet and Czechoslovak ones.
- Which ISO 1101 editions the Brazilian and Korean standards follow; how Japan-only drawing rules map to ISO.
- None of the proposed alternative semantics is standardised.

<details>
<summary>Terms in other languages</summary>

- Japanese:
  - 製品の幾何特性仕様 — GPS; 幾何公差 — geometrical tolerance; 幾何公差表示方式 (formerly 幾何学的公差表示方式) — geometrical tolerancing indication
  - 形状・姿勢・位置・振れ — form, orientation, location, run-out; 姿勢公差 — orientation tolerance; 振れ公差 — run-out tolerance
  - データム — datum; データム形体 / 実用データム形体 — datum feature / simulated datum feature
  - サイズ公差 — size tolerance, against 寸法公差 — dimensional tolerance; サイズ形体 — feature of size; サイズ許容区間 — size tolerance interval
  - 独立の原則 — independency principle; 包絡の条件 / 包絡の原理 — envelope requirement / principle
  - 最大実体公差方式 (formerly 最大実体原理) — maximum material requirement; 動的公差線図 — dynamic tolerance diagram
  - 理論的に正確な寸法 — theoretically exact dimension
  - 3DAモデル — 3DA model; 表示要求事項 / 非表示要求事項 — displayed / non-displayed requirements; 要求事項配置面 — annotation plane; 3D単独図 — 3D-only drawing; DTPD
- Chinese:
  - 产品几何技术规范 — GPS; 几何公差 — geometrical tolerance; 形位公差 — form-and-position tolerance (legacy)
  - 形状、方向、位置和跳动 — form, orientation, location and run-out; 基准和基准体系 — datum and datum system
  - 最大实体要求 / 最小实体要求 / 可逆要求 — MMR / LMR / RPR; 轮廓度 — profile; 成组（要素）与组合几何规范 — pattern and combined specification
  - 公差原则 — tolerancing principle; 独立原则 — independency principle; 包容要求 — envelope requirement
  - 辅助要素框格 — auxiliary feature indicators; 方向要素 — direction feature; 方向平面 — orientation plane; 相交平面 — intersection plane
  - 局部尺寸 — local size; 两点尺寸 — two-point size; 替代标注 — alternative indication
  - 检测与验证 — detection and verification; 采标 — adopted standard
- Russian:
  - допуски формы и расположения поверхностей — tolerances of form and location of surfaces; допуск ориентации / месторасположения / биения — orientation / location / run-out tolerance
  - суммарный допуск формы и расположения — total form-and-location tolerance (legacy); допуск пересечения осей — axis-intersection tolerance (legacy)
  - радиусное / диаметральное выражение — radial / diametral expression; допуск профиля продольного сечения — longitudinal-section profile tolerance
  - овальность / огранка / конусообразность / бочкообразность / седлообразность — ovality / faceting / taper / barrel / saddle shape
  - полный / производный элемент — integral / derived feature; база, комплект баз — datum, datum system
  - информативность — informativeness; размер максимума / минимума материала — maximum- / minimum-material size; ГОСТ 21495-76 базирование и базы — locating and datums
  - Основные нормы взаимозаменяемости — basic norms of interchangeability; ЕСКД — ESKD; правило Тейлора — Taylor rule
- Polish:
  - tolerancja kształtu / kierunku / położenia / bicia — form / orientation / location / run-out tolerance
  - element zastępczy — substitute feature; oznaczenie tolerancji (formerly ramka tolerancji) — tolerance indicator
  - zasada powołania — invocation principle; niepewność specyfikacji — specification uncertainty; filtr zamykania kulą
- Czech and Slovak:
  - Základní ustanovení zaměnitelnosti — Tolerance tvaru a polohy (title of the ČSN 01 4401 series, reconstructed); Základné pravidlá zameniteľnosti
  - Geometrické špecifikácie výrobkov — GPS; geometrické tolerovanie — geometrical tolerancing; základne a sústavy základní — datums and datum systems
  - Charakter povrchu: Profil; Označovanie charakteru povrchu; Pravidlo akceptácie maximálnej / 16-percentnej / mediánovej tolerancie
  - Rozmerové a geometrické tolerancie pre tvarované diely, prídavky na obrábanie
- French:
  - tolérancement normalisé — standardised tolerancing; cotation fonctionnelle — functional dimensioning; modèle de peau — skin model
  - opérateur de spécification / de vérification — specification / verification operator; GeoSpelling; TTRS (surfaces technologiquement et topologiquement associées)
  - surface enveloppe — envelope surface; critère du volume minimal — minimal-volume criterion; calibre virtuel — virtual gauge
  - système de références — datum system; référence commune — common datum; élément de situation — situation feature; élément de contact — contact feature
  - zone partielle — partial zone; plan d'annotation — annotation plane; compteur nc — count indicator nc
  - État de surface: Méthode du profil (ISO 21920); Tolérances dimensionnelles et géométriques des pièces moulées (ISO 8062)
- German:
  - Allgemeintoleranzen — general tolerances; allgemeine geometrische Spezifikation — general geometrical specification; allgemeine Größenmaßspezifikation — general size specification
  - Flächenprofiltoleranz — surface profile tolerance; Größenmaßelement — feature of size
  - Hüllbedingung — envelope requirement; Hüllbedingung ohne Zeichnungseintragung — envelope requirement without drawing indication (DIN 7167); Unabhängigkeitsprinzip — independency principle
  - Allgemeintoleranzen; Längen- und Winkelmaße, Form und Lage; nicht für Neukonstruktionen (DIN 7168); Toleranzen für Form und Lage ohne einzelne Toleranzeintragung (DIN ISO 2768-2)
  - Einheitliches Regelwerk zur Tolerierung und Prüfung — unified rule set for tolerancing and verification
  - Toleranzgrenzen für die allgemeine Spezifikation von linearen Größenmaßen und Winkelgrößenmaßen (ISO/DIS 2768); geometrische Tolerierung für bewegliche Baugruppen (ISO/TS 17863)
  - Oberflächenbeschaffenheit: Profile (ISO 21920); Maß-, Form- und Lagetoleranzen für Formteile (ISO 8062)
- Spanish:
  - GPS&V — Especificación Geométrica de Producto y Verificación; dimensión teóricamente exacta / dimensión básica — TED / basic dimension
  - indicador de plano de intersección — intersection plane indicator; calibre funcional — functional gauge
  - principio de independencia — independency principle; requisito de máximo / mínimo material — maximum / least material requirement; condición de envolvente — envelope requirement; reciprocidad — reciprocity
  - zona de tolerancia proyectada — projected tolerance zone; estado libre — free state; referencias parciales — datum targets
- Portuguese:
  - tolerâncias de forma, orientação, posição e batimento — form, orientation, location and run-out tolerances; desvios compostos de forma e posição — composite form-and-position deviations
- Italian:
  - tolleranze geometriche — geometrical tolerances
- Korean:
  - 제품의 형상 명세 — GPS; 기하 공차 — geometrical tolerance; 형상 / 자세 / 위치 / 흔들림 공차 — form / orientation / location / run-out tolerance
  - 최대 실체 요구사항 — maximum material requirement; 윤곽공차 — profile tolerance; 복합윤곽공차 — composite profile; 복수단 윤곽공차 — multiple single-segment profile
  - 기하공차 기입 틀 — feature control frame; 좌표공차계 — ± coordinate tolerancing

</details>

## See also

- [CAD and PMI inputs](../cad-and-pmi-inputs/README.md) — how tolerances reach the pipeline in drawings and annotated models.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — decision rules and uncertainty that turn measured values into verdicts.
- [First article inspection](../first-article-inspection/README.md) — the inspection whose characteristics these specifications define.
- [Reference objects and calibration artefacts](../reference-objects/README.md) — artefacts used to check the measuring side.

## Sources

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L3 overview (coverage, gaps, open questions, saturation notes, terminology); L2 topic digests
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02; § 3.1, 3.2, 3.7, 3.10; § 4 blocks T04 and T05 and the stage quick table; § 5.1 items of P0-02 (with the product-standard dialects); § 5.2 T05 items; § 6.2
- [AREAS.md](../../../AREAS.md) — scope notes for P0-02, the product-standard dialects, and scope additions from B1 and B5
