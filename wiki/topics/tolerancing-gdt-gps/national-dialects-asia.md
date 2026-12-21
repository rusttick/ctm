[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › National dialects: Japan, China and Korea

# National dialects: Japan, China and Korea

Japan, China and Korea publish their own national editions of the ISO GPS standards, often years apart from the ISO edition and sometimes with changes, and their industries also use ASME.
A drawing from these countries must be read against the national edition it cites; this page sets out what the record holds on each.

## In brief

- Japan's geometrical-tolerancing standard still rests on a 1990s ISO 1101 basis, while its size standard follows ISO 14405-1 of the 2010s.
- Japanese authors record slow uptake of GPS, a 1980s legacy in which size limited form, and disputes over translated terms.
- Japan has a national 3D-drawing standard series and a Japan-only drawing standard with no ISO counterpart.
- China's standard has moved from a 1980 national text through editions based on ISO 1101:2004 and ISO 1101:2017, as modified adoptions.
- China also has a national verification standard with no ISO counterpart.
- Korea adopts the ISO GPS set as KS standards; Korean industry also uses ASME, by one paper weakly.
- The Japanese standards themselves could not be checked: the national portals were down during the research.

## Japan

### Standards and editions

- JIS B 0021:1998 is the Japanese counterpart of ISO 1101 [JIS B 0021:1998](../../sources/j/jis-b-0021-geometrical-tolerancing_jisc_1998.md):
  - per a search summary, it is identical to an ISO 1101 draft of 1996, so its content predates ISO 1101:2004;
  - a review of about 2018 confirmed it rather than revising it, and planned to fold the non-rigid-parts standard into a future revision;
  - JIS B 0420-1:2016 introduced the term サイズ公差, "size tolerance", from ISO 14405-1;
  - the Japanese dialect therefore mixes a 1990s ISO 1101 basis with a 2010s ISO 14405-1 basis; edition-level mapping was not verified.
- Related standards named: JIS B 0022 (datums), B 0023 (MMR), B 0024 (fundamental principles), B 0419 (general geometrical tolerances), B 0420-1 to -3 (sizes) and B 0621 (former definitions of geometrical deviations).

### History of uptake

- In 1984 a member of the drafting committee described the standards then being issued [Yoshimoto 1984](../../sources/g/geometrical-tolerances-verification_yoshimoto_1984.md):
  - 最大実体原理 ("maximum material principle") was renamed 最大実体公差方式, and the name of the indication method was shortened;
  - the envelope principle was explained but not yet introduced into JIS; size was judged by two-point measurement;
  - JIS had a clause on "datum setting" and no standard on verification.
- A 2007 essay states that geometrical tolerances entered JIS in 1982 and were still little understood in industry and education [Yamamoto 2007](../../sources/d/drawing-indication-standardisation-gps_yamamoto_2007.md):
  - a government-commissioned society programme of 2006 ran seminars and teaching material on GPS;
  - the author argues that GPS is mathematically framed and detached from national traditions, in which Japanese practice relied on close designer–manufacturer communication;
  - it notes reports of products rejected in international trade for not being specified in GPS form.
- A 2010 overview by a Japanese committee participant [Takamasu 2010](../../sources/g/gps-international-standardisation-trends_takamasu_2010.md):
  - contrasts "old JIS", in which the size tolerance also limited geometrical deviations, with the [independency principle](../../glossary/i.md#independency-principle);
  - remarks that the automotive sector led GPS adoption in Japan, and that the US spread similar ideas early through ASME.
- A 2018 tutorial states that Japanese drawings in industry and education are still mostly size-tolerance based [Suzuki & Koike 2018](../../sources/m/mmr-explanation_suzuki_2018.md).
  - It records that Japanese books teach MMR with the [dynamic tolerance diagram](../../glossary/d.md#dynamic-tolerance-diagram), American books with a size-against-bonus table.

### Terminology disputes and a Japan-only standard

- Drafting educators criticise the Japanese adoptions of the ISO size standards for hard-to-read wording and mistranslation, above all サイズ replacing 寸法 [Hirano et al. 2019](../../sources/s/size-tolerance-teaching-errors_hirano_2019.md); see [Size tolerances and the envelope question](size-tolerancing-and-envelope.md).
- JIS B 0001:2019, "technical drawings for mechanical engineering", is a Japan-specific umbrella standard with no ISO counterpart [Hirano et al. 2020](../../sources/r/revised-jis-b0001-2019-review_hirano_2020.md):
  - the reviewers find terminology errors and B 0001-specific interpretations;
  - it carries over サイズ in the sense of 寸法;
  - it shows [theoretically exact dimensions](../../glossary/t.md#theoretically-exact-dimension) used alone, though a TED has meaning only with a geometrical tolerance.

### The national 3D-drawing dialect

- JIS B 0060, "digital technical product documentation", had its parts 1 and 2 published in June 2015 [Kanada 2017](../../sources/d/dtpd-3d-drawing-standard_kanada_2017.md):
  - developed from about 2013 with automotive and electronics industry associations, whose own "3D-only drawing" standards came first;
  - based on ASME Y14.41 and ISO 16792 [ASME Y14.41-2019](../../sources/a/asme-y14-41_asme_2019.md) [ISO 16792:2021](../../sources/i/iso-16792_iso_2021.md);
  - vocabulary: the 3DA model, displayed and non-displayed requirements, and the [annotation plane](../../glossary/a.md#annotation-plane); TEDs are held in the model but not displayed;
  - later parts (dimensions, geometrical tolerances, welding, surface texture) were planned as of 2017.
- A 1994 Japanese proposal for tolerancing features made of several faces is on [Formal semantics and proposed tolerancing languages](tolerance-semantics-and-languages.md) [Inui et al. 1994](../../sources/t/tolerancing-multi-face-features_inui_1994.md).

## China

- GB/T 1182 edition chain [GB/T 1182-2018](../../sources/g/gbt-1182-geometrical-tolerancing_sac_2018.md):
  - GB 1182-1980 and GB 1183-1980, on symbols and definitions of form and [position tolerances](../../glossary/p.md#position-tolerance);
  - GB/T 1182-1996, in force 1997-07-01, under the short name 形位公差 ("form-and-position tolerance");
  - GB/T 1182-2008, in force 2008-08-01: the term changed to 几何公差 ("geometrical tolerance") and the contents followed ISO 1101:2004, with annexes on former practices and on assessing geometrical tolerances;
  - GB/T 1182-2018, effective 2019-04-01, adopting ISO 1101:2017; third-party catalogues give the degree as modified (MOD).
- The official list shows the rest of the Chinese set, all flagged as adopted: datums (2022), MMR/LMR/RPR (2018), profile (2018), patterns (2020), general specifications (2025), symbol proportions (2020), [digital product definition](../../glossary/d.md#digital-product-definition) (2009) and moulded parts.
  - The official disclosure system withholds texts of adopted standards.
- GB/T 4249-2018 is the counterpart of ISO 8015:2011, adopted as modified [GB/T 4249-2018](../../sources/g/gbt-4249-gps-fundamentals_sac_2018.md):
  - its 2009 edition was titled "tolerancing principle" (公差原则) and grouped independency, the [envelope requirement](../../glossary/e.md#envelope-requirement) and MMR/LMR in one standard;
  - the 2018 edition moves independency into the fundamental principles and adds default and special operator rules; MMR, LMR and RPR now sit in a separate standard.
- GB/T 1958-2017 is a national verification standard with no ISO counterpart; see [The measurand and verification of tolerances](tolerance-measurand-and-verification.md) [GB/T 1958-2017](../../sources/g/gbt-1958-geometrical-tolerance-verification_sac_2017.md).
- A 2026 paper uses the auxiliary indicators of GB/T 1182-2018 to show how a zone's direction is fixed [Li et al. 2026](../../sources/t/tolerance-zone-direction-feature-gbt1182_li_2026.md).
- A 2017 paper compares ASME and ISO local size [Xu et al. 2017](../../sources/l/local-size-functional-tolerancing-asme-iso_xu_2017.md); see [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md).
- Chinese journal databases were mostly behind registration; only one Chinese ISO–ASME comparison was found.

## Korea

- KS A ISO 1101 is the Korean adoption of ISO 1101, revised 2021-12-15 after a 2016 revision; which ISO edition it follows is not shown [KS A ISO 1101](../../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md):
  - the 2023 handbook lists the Korean GPS set: MMR/LMR/RPR (revised 2020), [non-rigid parts](../../glossary/n.md#non-rigid-part), cones and ISO 2768-1 (2019), ISO 286 (2020–2021), and indication of dimensions (2020);
  - for texture it still lists the adoptions of ISO 1302 and ISO 4287;
  - an older national standard on geometrical tolerance indication was named in a search, but its status was not found.
- Korean national product standards with their own tolerances are on [Tolerancing specific to manufacturing processes](process-specific-tolerancing.md).
- A Korean study of ASME profile callouts reports that many Korean firms use GD&T symbols weakly or incorrectly [Kim et al. 2016](../../sources/c/composite-multiple-segment-profile_kim_2016.md); see [ASME Y14.5 and the American standards line](asme-y14-5-system.md).

## Gaps and open questions

- JIS B 0021, B 0022, B 0024, B 0420-1 and B 0060 were not verified: the Japanese standards portals were in maintenance or returned errors.
- How the Japan-only rules of JIS B 0001:2019 map to ISO GPS is undocumented.
- Which ISO 1101 edition KS A ISO 1101:2021 corresponds to is not stated.
- The Chinese 1996→2008 change list was not visible.

## See also

- [National dialects: Europe and the Americas](national-dialects-europe-and-americas.md) — the other national dialects.
- [National first article regimes](../first-article-inspection/fai-national-regimes.md) — first article practice in the same countries.
- [Standards for authoring and delivering model-based definitions](../cad-and-pmi-inputs/mbd-practice-standards.md) — 3D annotation standards such as ISO 16792.

## Sources

- [ASME Y14.41-2019](../../sources/a/asme-y14-41_asme_2019.md) — ASME Y14.41-2019 — Digital Product Definition Data Practices
- [GB/T 1182-2018](../../sources/g/gbt-1182-geometrical-tolerancing_sac_2018.md) — GB/T 1182-2018 — 产品几何技术规范（GPS） 几何公差 形状、方向、位置和跳动公差标注 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and …
- [GB/T 1958-2017](../../sources/g/gbt-1958-geometrical-tolerance-verification_sac_2017.md) — GB/T 1958-2017 — 产品几何技术规范（GPS） 几何公差 检测与验证 / Geometrical product specifications (GPS) — Geometrical tolerances — Detection and verification
- [GB/T 4249-2018](../../sources/g/gbt-4249-gps-fundamentals_sac_2018.md) — GB/T 4249-2018 — 产品几何技术规范（GPS） 基础 概念、原则和规则 / Geometrical product specifications (GPS) — Fundamentals — Concepts, principles and rules
- [Hirano et al. 2019](../../sources/s/size-tolerance-teaching-errors_hirano_2019.md) — 間違いが多数散見されるサイズ公差の教育方法を考える
- [Hirano et al. 2020](../../sources/r/revised-jis-b0001-2019-review_hirano_2020.md) — 設計・製図教育に及ぼす改正JIS B 0001:2019を俯瞰する
- [Inui et al. 1994](../../sources/t/tolerancing-multi-face-features_inui_1994.md) — 複数の面分からなる形体へ適用可能な幾何公差方式の提案
- [ISO 16792:2021](../../sources/i/iso-16792_iso_2021.md) — ISO 16792:2021 — Technical product documentation — Digital product definition data practices
- [JIS B 0021:1998](../../sources/j/jis-b-0021-geometrical-tolerancing_jisc_1998.md) — JIS B 0021:1998 — 製品の幾何特性仕様（GPS）—幾何公差表示方式—形状，姿勢，位置及び振れの公差表示方式 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerancing of form, orientation, …
- [Kanada 2017](../../sources/d/dtpd-3d-drawing-standard_kanada_2017.md) — DTPD（3D製図）規格（その現状と今後）
- [Kim et al. 2016](../../sources/c/composite-multiple-segment-profile_kim_2016.md) — Profile의 Composite와 Multiple Single-Segment Control의 비교 연구
- [KS A ISO 1101](../../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md) — KS A ISO 1101 — 제품의 형상 명세(GPS) — 기하 공차 — 형상, 자세, 위치 및 흔들림 공차 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, …
- [Li et al. 2026](../../sources/t/tolerance-zone-direction-feature-gbt1182_li_2026.md) — 从GB/T 1182-2018辅助要素框格探究几何公差带的方向特征
- [Suzuki & Koike 2018](../../sources/m/mmr-explanation_suzuki_2018.md) — 最大実体公差方式 解説（前編）―機械製図のⓂとは何か？―
- [Takamasu 2010](../../sources/g/gps-international-standardisation-trends_takamasu_2010.md) — 製品の幾何特性仕様（GPS）の国際標準化の動向
- [Xu et al. 2017](../../sources/l/local-size-functional-tolerancing-asme-iso_xu_2017.md) — 局部尺寸在功能公差设计中的应用和替代标注研究
- [Yamamoto 2007](../../sources/d/drawing-indication-standardisation-gps_yamamoto_2007.md) — 世界標準と今後の動向：図面指示法の標準化―GPS規格―
- [Yoshimoto 1984](../../sources/g/geometrical-tolerances-verification_yoshimoto_1984.md) — 幾何公差とその検証. 精密機械 (J. Japan Soc. Precision Eng.) 50(2):430–434. doi:10.2493/jjspe1933.50.430

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L3 language-sweep additions (Japan, China, Korea), gaps and open questions; L2 "National and regional dialects", language-sweep topic map; terminology (Japanese, Chinese, Korean)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02 (national dialects); § 3.10; § 6.2 "Size", "Datum"

<!-- referenced-by:start -->
## Referenced by

- [Legacy editions on old drawings](legacy-tolerancing-editions.md)
- [National adoptions and guidance on uncertainty and conformity](../uncertainty-and-conformity/national-uncertainty-and-conformity-guidance.md)
- [National dialects: Europe and the Americas](national-dialects-europe-and-americas.md)
- [National practice for model-based definition](../cad-and-pmi-inputs/national-mbd-practice.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing: GD&T and GPS](README.md)
<!-- referenced-by:end -->
