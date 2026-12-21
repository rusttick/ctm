[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › Size tolerances and the envelope question

# Size tolerances and the envelope question

A size tolerance written as a nominal diameter with ± limits looks simple, but the standards define several kinds of size, and they disagree on whether a size limit also limits the form of the feature.
Which size is meant, and whether the [envelope requirement](../../glossary/e.md#envelope-requirement) applies, decides what a CT evaluation must compute for every ± callout on a drawing.

## In brief

- ISO 14405-1 defines what size means for cylinders, spheres and pairs of parallel planes: two-point, least-squares, inscribed, circumscribed and other sizes.
- In ISO a plain ± size means the [two-point size](../../glossary/t.md#two-point-size), and by the [independency principle](../../glossary/i.md#independency-principle) it does not limit form; the envelope applies only when Ⓔ is written.
- In ASME, [Rule #1](../../glossary/e.md#envelope-requirement) makes the envelope the default; older German and Japanese practice also tied form to size.
- ± tolerances on things that are not sizes (steps, distances, radii) are ambiguous, and ISO 14405-2 explains why.
- National adoptions argue over words: in Japan, サイズ ("size") against 寸法 ("dimension").
- Several authors find local size ill-defined or unmeasurable on some features and propose alternatives.

## What "size" means in ISO

- ISO 14405-1:2025 covers linear sizes of cylinders, spheres and two parallel opposite planes, plus defined cases for circles in cones and tori and opposite lines in tube sections [ISO 14405-1:2025](../../sources/i/iso-14405-1-linear-sizes_iso_2025.md).
  - It defines a default [specification operator](../../glossary/s.md#specification-operator) and special operators, so that a drawing can call for local or global sizes of several kinds, sizes in sections and sizes on portions.
- Changes from 2016, per the preview:
  - a new syntax with indication areas and ordered specification elements;
  - stacking of size specifications and a k×/n× indication;
  - "/0" removed in favour of ACS; SCS needs a section identifier;
  - a between symbol for fixed restricted portions;
  - separate specifications when the upper and lower limits use different operators;
  - "rank-order size" renamed "statistical size" (see [Statistical and population tolerancing](statistical-tolerancing.md)).
- The research lists the ISO size [modifiers](../../glossary/m.md#modifier) LP, LS, GG, GX, GN, GC, CC, CA, CV, SX, SN, SA, SM, SD, SR, SQ, ACS and SCS; only ACS, SCS and SR were visible in the preview read.
- ISO 14405-3:2016 does the same for angular sizes; its scope text was not exposed [ISO 14405-3:2016](../../sources/i/iso-14405-3-angular-sizes_iso_2016.md).
- A tutorial review stresses that ISO needs Ⓔ written explicitly, because the envelope is not implicit [Zupan & Kunc 2024](../../sources/i/iso-gps-principles-rules-overview_zupan_2024.md).
- ISO 286 (limits and fits) sits beside these standards; Korea and Japan list national adoptions of it [KS A ISO 1101](../../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md) [Hirano et al. 2019](../../sources/s/size-tolerance-teaching-errors_hirano_2019.md).

## Envelope or independency

- A 1991 NIST survey names two principles of geometrical tolerancing: the maximum-material (envelope, [Taylor](../../glossary/t.md#taylor-principle)) principle and the independence principle [Feng & Hopp 1991b](../../sources/r/review-tolerancing-theories-inspection-algorithms_feng_1991.md).
- ISO's default is independency; ASME's is Rule #1 [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md):
  - to reproduce Rule #1 in ISO needs GN (minimum circumscribed) with LS (spherical local size);
  - identical-looking ± callouts mean two-point size in ISO;
  - in ASME a [straightness](../../glossary/s.md#straightness) tolerance on the axis cancels Rule #1.
- A 2014 paper states that ASME rests on the envelope principle and ISO on both principles [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md).
- A textbook shows envelope checking by a two-point measurement plus a perfect-form gauge [Tornincasa 2019](../../sources/t/tech-product-documentation-iso-gps-asme_tornincasa_2019.md).
- Japanese drafting educators restate the three ideas, which they say the ISO source text mixes up [Hirano et al. 2019](../../sources/s/size-tolerance-teaching-errors_hirano_2019.md):
  - the default two-point size does not control form;
  - Taylor's rule (from a 1971 ISO recommendation) is for go/no-go gauging;
  - Ⓔ is equivalent to zero straightness of the axis at maximum material.
- In "old JIS" and old ISO practice the size tolerance also limited geometrical deviations [Takamasu 2010](../../sources/g/gps-international-standardisation-trends_takamasu_2010.md).
  - The author says the old rule made large parts unmanufacturable or costly, and could not be checked with one instrument.
  - The article explains size as a two-point measurement giving a set of values, and a geometrical tolerance as a zone.
- In 1984 the envelope principle was explained to Japanese readers but was not yet in JIS; size was normally judged by two-point measurement [Yoshimoto 1984](../../sources/g/geometrical-tolerances-verification_yoshimoto_1984.md).
- The German rule DIN 7167 made the envelope the default without any drawing mark, on drawings that do not cite ISO 8015 or its German predecessor [DIN 7167:1987-01](../../sources/d/din-7167-envelope-requirement-without-indication_din_1987.md).
  - It is withdrawn; its applicability rule comes from a search summary. See [Legacy editions on old drawings](legacy-tolerancing-editions.md).
- ASME's own size definitions in Y14.5.1 rest on a sweeping ball; two non-mandatory local-size definitions were added in 2019 [ASME Y14.5.1-2019](../../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md).

## ± on things that are not sizes

- ISO 14405-2:2018 explains the ambiguity when ± tolerances, individual or general, control steps, distances, radii and the like, and shows geometrical specifications instead [ISO 14405-2:2018](../../sources/i/iso-14405-2-dimensions-other-than-size_iso_2018.md).
- ± is unambiguous only for internal and external linear and angular sizes [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md).
- A Japanese tutorial says ± should not locate hole centres or virtual points [Suzuki & Koike 2018](../../sources/m/mmr-explanation_suzuki_2018.md).
- A review of a Japanese drawing standard lists four ways to locate a hole centre [Hirano et al. 2020](../../sources/r/revised-jis-b0001-2019-review_hirano_2020.md):
  - a [general tolerance](../../glossary/g.md#general-tolerance);
  - ± on the location dimension;
  - ± plus a [position tolerance](../../glossary/p.md#position-tolerance), a double specification the authors call contradictory;
  - a [theoretically exact dimension](../../glossary/t.md#theoretically-exact-dimension) plus a position tolerance, where only the position tolerance sets the zone.
- Broad ± tolerancing of step dimensions in an aluminium-profile product standard gives no unique CMM verification [Humienny & Błaszczyk 2021](../../sources/a/aluminium-extruded-profiles-tolerances-iso-gps_humienny_2021.md); see [Tolerancing specific to manufacturing processes](process-specific-tolerancing.md).

## Words: size and dimension

- The Japanese adoption of ISO 14405-1 (JIS B 0420-1:2016) introduced サイズ公差, "size tolerance", applied only to [features of size](../../glossary/f.md#feature-of-size) [Suzuki & Koike 2018](../../sources/m/mmr-explanation_suzuki_2018.md) [JIS B 0021:1998](../../sources/j/jis-b-0021-geometrical-tolerancing_jisc_1998.md).
- Educators criticise the translation [Hirano et al. 2019](../../sources/s/size-tolerance-teaching-errors_hirano_2019.md):
  - replacing 寸法 ("dimension") with サイズ conflicts with the national drafting vocabulary, where サイズ is a set of dimensions;
  - 公差域 was renamed サイズ許容区間 ("size [tolerance interval](../../glossary/t.md#tolerance-interval)");
  - industry absorbs the size standards into company standards, so the [defects](../../glossary/d.md#defect) matter mostly in teaching.

## Local size questioned

- A French paper of 1995 argues that standard tolerancing inherits the semantics of hand gauges [Pairel 1995a](../../sources/n/new-semantics-standardized-tolerancing_pairel_1995.md):
  - local size is ambiguous, undefined in the standards, possibly unmeasurable (a shaft with a flat), infinite in number and ill-suited to CMMs;
  - it proposes a single association rule for every feature instead (see [Formal semantics and proposed tolerancing languages](tolerance-semantics-and-languages.md)).
- A Chinese paper notes that ISO two-point local size is ambiguous on some features and replaces it by geometrical tolerances where two-point measurement is impossible [Xu et al. 2017](../../sources/l/local-size-functional-tolerancing-asme-iso_xu_2017.md). Only summaries were read.
- A Russian school defines two sizes for every feature [Glukhov & Varepo 2023](../../sources/u/unified-reference-system-size-features-part1_glukhov_2023.md):
  - the maximum-material size, from the mating ideal feature outside the material;
  - the minimum-material size, the extreme two-point distance;
  - it argues that form deviations take 20–60 % of the size tolerance.

## Gaps and open questions

- The full list and definitions of ISO size modifiers were not seen; the Chinese counterpart of ISO 14405-1 was not verified.
- How a CT [point cloud](../../glossary/p.md#point-cloud) should be sampled for a two-point or statistical size is not addressed by the standards read here; see [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md).

## See also

- [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md) — the default contrast in context.
- [General tolerances](general-tolerances.md) — sizes that carry no individual tolerance.
- [Fitting geometric elements](../../stages/fitting-geometric-elements.md) — inscribed, circumscribed and least-squares fits behind the global sizes.

## Sources

- [ASME Y14.5.1-2019](../../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md) — ASME Y14.5.1-2019 — Mathematical Definition of Dimensioning and Tolerancing Principles
- [DIN 7167:1987-01](../../sources/d/din-7167-envelope-requirement-without-indication_din_1987.md) — DIN 7167:1987-01 — Zusammenhang zwischen Maß-, Form- und Parallelitätstoleranzen; Hüllbedingung ohne Zeichnungseintragung (Relationship between tolerances of size, form …
- [Feng & Hopp 1991b](../../sources/r/review-tolerancing-theories-inspection-algorithms_feng_1991.md) — A Review of Current Geometric Tolerancing Theories and Inspection Data Analysis Algorithms
- [Glukhov & Varepo 2023](../../sources/u/unified-reference-system-size-features-part1_glukhov_2023.md) — Единая система отсчета геометрических характеристик размерных элементов деталей
- [Hirano et al. 2019](../../sources/s/size-tolerance-teaching-errors_hirano_2019.md) — 間違いが多数散見されるサイズ公差の教育方法を考える
- [Hirano et al. 2020](../../sources/r/revised-jis-b0001-2019-review_hirano_2020.md) — 設計・製図教育に及ぼす改正JIS B 0001:2019を俯瞰する
- [Humienny & Błaszczyk 2021](../../sources/a/aluminium-extruded-profiles-tolerances-iso-gps_humienny_2021.md) — Tolerances for aluminium alloy-extruded profiles according to EN 755-9 and EN 12020-2 versus definitions of tolerances according to the ISO GPS system
- [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md) — ISO GPS and ASME GD&T standards – differences and similarities in definitions of measurands
- [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md) — Język specyfikacji geometrii wyrobów – tajemniczy i nieznany czy drugi język ojczysty każdego inżyniera? Mechanik 93(7):18–23
- [ISO 14405-1:2025](../../sources/i/iso-14405-1-linear-sizes_iso_2025.md) — ISO 14405-1:2025 — Geometrical product specifications (GPS) — Dimensional tolerancing — Part 1: Linear sizes
- [ISO 14405-2:2018](../../sources/i/iso-14405-2-dimensions-other-than-size_iso_2018.md) — ISO 14405-2:2018 — Geometrical product specifications (GPS) — Dimensional tolerancing — Part 2: Dimensions other than linear or angular sizes
- [ISO 14405-3:2016](../../sources/i/iso-14405-3-angular-sizes_iso_2016.md) — ISO 14405-3:2016 — Geometrical product specifications (GPS) — Dimensional tolerancing — Part 3: Angular sizes
- [JIS B 0021:1998](../../sources/j/jis-b-0021-geometrical-tolerancing_jisc_1998.md) — JIS B 0021:1998 — 製品の幾何特性仕様（GPS）—幾何公差表示方式—形状，姿勢，位置及び振れの公差表示方式 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerancing of form, orientation, …
- [KS A ISO 1101](../../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md) — KS A ISO 1101 — 제품의 형상 명세(GPS) — 기하 공차 — 형상, 자세, 위치 및 흔들림 공차 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, …
- [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md) — Current status and challenges of using geometric tolerance information in intelligent manufacturing systems
- [Pairel 1995a](../../sources/n/new-semantics-standardized-tolerancing_pairel_1995.md) — Proposition d'une nouvelle sémantique pour le tolérancement normalisé — principe de son contrôle sur machine à mesurer tridimensionnelle / Proposition of a new semantics …
- [Suzuki & Koike 2018](../../sources/m/mmr-explanation_suzuki_2018.md) — 最大実体公差方式 解説（前編）―機械製図のⓂとは何か？―
- [Takamasu 2010](../../sources/g/gps-international-standardisation-trends_takamasu_2010.md) — 製品の幾何特性仕様（GPS）の国際標準化の動向
- [Tornincasa 2019](../../sources/t/tech-product-documentation-iso-gps-asme_tornincasa_2019.md) — Technical product documentation using ISO GPS – ASME GD&T standards
- [Xu et al. 2017](../../sources/l/local-size-functional-tolerancing-asme-iso_xu_2017.md) — 局部尺寸在功能公差设计中的应用和替代标注研究
- [Yoshimoto 1984](../../sources/g/geometrical-tolerances-verification_yoshimoto_1984.md) — 幾何公差とその検証. 精密機械 (J. Japan Soc. Precision Eng.) 50(2):430–434. doi:10.2493/jjspe1933.50.430
- [Zupan & Kunc 2024](../../sources/i/iso-gps-principles-rules-overview_zupan_2024.md) — Overview of Principles and Rules of Geometrical Product Specifications According to the Current ISO Standards

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L2 "Size and dimensional tolerancing"; L3 language-sweep additions (Japan); seed terminology (size modifiers); terminology (Japanese, Chinese)
- [overviews/P0.md](../../../overviews/P0.md) — § 3.2; § 6.2 "Size"

<!-- referenced-by:start -->
## Referenced by

- [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md)
- [Fitting geometric elements](../../stages/fitting-geometric-elements.md)
- [Formal semantics and proposed tolerancing languages](tolerance-semantics-and-languages.md)
- [General tolerances](general-tolerances.md)
- [Geometrical tolerances and their modifiers](geometrical-tolerances-and-modifiers.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: T](../../glossary/t.md)
- [Legacy editions on old drawings](legacy-tolerancing-editions.md)
- [National dialects: Japan, China and Korea](national-dialects-asia.md)
- [Statistical and population tolerancing](statistical-tolerancing.md)
- [STEP application protocols](../cad-and-pmi-inputs/step-application-protocols.md)
- [The ISO GPS system and its concepts](gps-system-and-concepts.md)
- [Tolerancing: GD&T and GPS](README.md)
<!-- referenced-by:end -->
