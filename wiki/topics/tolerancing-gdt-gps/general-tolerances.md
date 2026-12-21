[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › General tolerances

# General tolerances

A [general tolerance](../../glossary/g.md#general-tolerance) is the default that applies to every dimension or feature that carries no tolerance of its own, usually called up by a note in or near the [title block](../../glossary/t.md#title-block).
Because a CT scan measures every surface of a part, general tolerances decide what most of the measured surface is checked against, and their standards are in the middle of a change.

## In brief

- ISO 8015 sets the principle: a general specification applies wherever no individual specification of the same type exists.
- ISO 22081:2021 defines two kinds, a general geometrical specification (a surface profile on every surface) and a general size specification, but gives no values.
- The older ISO 2768 tables are being replaced: part 2 by ISO 22081, part 1 by a draft ISO 2768 of 2025.
- Germany supplies the missing values in DIN 2769; a funded project drafted its revision for 3D models.
- Whether ISO 22081 truly replaces ISO 2768-2 is disputed, and legacy national tables still appear on old drawings.
- Castings, welded structures and plastic mouldings have their own general-tolerance standards.

## The ISO principle and ISO 22081

- ISO 22081:2021 sets rules for defining and reading general geometrical and general size specifications as defined in ISO 8015:2011 [ISO 22081:2021](../../sources/i/iso-22081-general-geometrical-size-specifications_iso_2021.md):
  - it applies only to integral features, features of size included, not to [derived features](../../glossary/d.md#derived-feature) or integral lines;
  - other kinds of dimension (those of ISO 14405-2) and general specifications defined in other standards are excluded.
- A German project report explains the state of general tolerancing [Steger et al. 2025](../../sources/0-9/3d-implicit-general-tolerances-din2769_steger_2025.md):
  - under ISO 8015, a general specification applies where no individual one of the same type exists;
  - the general geometrical specification is a [surface profile](../../glossary/p.md#profile-tolerance) on every surface, replacing the [straightness](../../glossary/s.md#straightness), perpendicularity, run-out and other tables of ISO 2768-2;
  - the general size specification applies to linear and angular sizes of [features of size](../../glossary/f.md#feature-of-size), replacing ISO 2768-1's dependence on drawn dimensions;
  - ISO 22081 gives no numerical values.

## ISO 2768 and its successors

- ISO 2768-2:1989 set general tolerances for single features (straightness, [flatness](../../glossary/f.md#flatness), [roundness](../../glossary/r.md#roundness), [cylindricity](../../glossary/c.md#cylindricity)) and related features (parallelism, perpendicularity, symmetry, coaxiality, run-out), with drawing indications and rejection rules [DIN ISO 2768-2:1991-04](../../sources/d/din-iso-2768-2-general-geometrical-tolerances_din_1991.md).
  - Its German adoption is withdrawn; the German standards body names DIN EN ISO 22081:2022-10 as its replacement.
- The status of ISO 2768-2 is disputed [DIN 2769:2023](../../sources/d/din-2769-general-tolerances_din_2023.md):
  - the front matter of ISO 22081:2021 says it replaces ISO 2768-2:1989, and the European committee adopted that note;
  - a German notice disputes that the replacement was intended or technically possible, so undated references to ISO 2768-2 may be read as references to ISO 22081;
  - the Slovak catalogue lists the European ISO 2768-2 as no longer valid, while ISO 2768-1:1989 remains valid.
- ISO/DIS 2768:2025 is a draft single-part successor to ISO 2768-1, retitled "tolerance limits for general specification of linear and angular sizes" [ISO/DIS 2768:2025](../../sources/i/iso-dis-2768-general-size-tolerance-limits_iso_2025.md).
  - Its German draft has 16 + 9 pages; its contents and values were not seen.
  - With ISO 22081 it moves the last part of the ISO 2768 dialect into the GPS framework.
- A UK framework standard's 2025 edition names general-tolerance guidance aligned with ISO 22081 among its changes [BS 8888:2020](../../sources/b/bs-8888-tpd-specification_bsi_2020.md).

## German values and the 3D-model project

- DIN 2769:2023 is a national supplement that supplies the tolerance classes and values ISO 22081 leaves open [DIN 2769:2023](../../sources/d/din-2769-general-tolerances_din_2023.md):
  - ISO 22081 allows reference to values in other documents;
  - DIN states that DIN 2769 is independent of technology and material, unlike DIN ISO 2768;
  - a draft revision dated 2025-06 is listed, and a further draft dated 2026-09 per a search summary [DIN ISO 2768-2:1991-04](../../sources/d/din-iso-2768-2-general-geometrical-tolerances_din_1991.md).
- A publicly funded project of industry and TU Dresden drafted that revision for model-based specification and handed it to the German committee [Steger et al. 2025](../../sources/0-9/3d-implicit-general-tolerances-din2769_steger_2025.md):
  - the authors judge that ISO 22081 with DIN 2769 does not yet fully replace the ISO 2768 series, which explains industry's reluctance;
  - the draft adds value tables, a procedure for setting the general surface-profile tolerance, a general [position tolerance](../../glossary/p.md#position-tolerance) for derived features, and rules for combining individual and general specifications.
- The project's subject, tolerances implied in a 3D model without drawn dimensions, is where [model-based definition](../../glossary/m.md#model-based-definition) meets general tolerancing.

## Legacy and national tables

- DIN 7168:1991 was a German general-tolerance table for linear, angular, form and location tolerances, kept "not for new designs" once ISO 2768 was adopted [DIN 7168:1991-04](../../sources/d/din-7168-general-tolerances-legacy_din_1991.md).
  - It replaced two parts of 1981 and 1986; the German standards body lists 150 documents that cite it.
- Russian general form and location tolerances are in an interstate standard of 2002 named in a committee note [TK 482 2022](../../sources/g/gost-r-2-308-explanatory-note_tk482_2022.md).
- China lists a 2025 standard on general geometrical and size specifications among its adopted GPS set [GB/T 1182-2018](../../sources/g/gbt-1182-geometrical-tolerancing_sac_2018.md).
- Korea lists its adoption of ISO 2768-1, notified 2019-12-31 [KS A ISO 1101](../../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md).
- Japanese counterparts are named only from background knowledge and were not verified [DIN 2769:2023](../../sources/d/din-2769-general-tolerances_din_2023.md); JIS B 0419 is listed as the ISO 2768-2 counterpart [JIS B 0021:1998](../../sources/j/jis-b-0021-geometrical-tolerancing_jisc_1998.md).
- A Japanese review lists a general tolerance (普通公差) as one of four ways a drawing locates a hole centre [Hirano et al. 2020](../../sources/r/revised-jis-b0001-2019-review_hirano_2020.md).

## Process-specific general tolerances

- Castings: ISO 8062-3:2023 sets general dimensional and geometrical tolerances and machining-allowance grades, called up in or near the title block [ISO 8062-3:2023](../../sources/i/iso-8062-3-castings-general-tolerances_iso_2023.md).
  It does not apply to 3D [CAD models](../../glossary/c.md#cad-model) used without indicated dimensions.
- Welded structures: ISO 13920:2023 gives four tolerance classes based on customary workshop accuracy; tolerances stated on the drawing always prevail [ISO 13920:2023](../../sources/i/iso-13920-welding-general-tolerances_iso_2023.md).
- Plastic mouldings: ISO 20457:2018 includes general tolerances for integral features within a defined datum system [ISO 20457:2018](../../sources/i/iso-20457-plastics-moulded-parts-tolerances_iso_2018.md).
- Details are on [Tolerancing specific to manufacturing processes](process-specific-tolerancing.md).

## A model with built-in general tolerances

- A French group proposes a tolerancing language in which the whole part is toleranced even where nothing is indicated [Leonard et al. 2013](../../sources/s/simpler-formal-tolerancing-model_leonard_2013.md). See [Formal semantics and proposed tolerancing languages](tolerance-semantics-and-languages.md).

## Gaps and open questions

- Whether ISO 22081 replaces ISO 2768-2 is disputed, and the final DIN 2769 revision depends on the German process.
- The values of ISO/DIS 2768 were not seen.
- How general tolerances and "unless otherwise specified" notes are carried in digital models is open on the model-input side; see [CAD and PMI inputs](../cad-and-pmi-inputs/README.md).

## See also

- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md) — the size side of general specifications.
- [Legacy editions on old drawings](legacy-tolerancing-editions.md) — DIN 7168 and other tables on old drawings.
- [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md) — checking every surface against the nominal.

## Sources

- [BS 8888:2020](../../sources/b/bs-8888-tpd-specification_bsi_2020.md) — BS 8888:2020 — Technical product documentation and specification
- [DIN 2769:2023](../../sources/d/din-2769-general-tolerances_din_2023.md) — DIN 2769:2023 — Geometrische Produktspezifikation (GPS) — Allgemeintoleranzen
- [DIN 7168:1991-04](../../sources/d/din-7168-general-tolerances-legacy_din_1991.md) — DIN 7168:1991-04 — Allgemeintoleranzen; Längen- und Winkelmaße, Form und Lage; Nicht für Neukonstruktionen (General tolerances for linear and angular dimensions and …
- [DIN ISO 2768-2:1991-04](../../sources/d/din-iso-2768-2-general-geometrical-tolerances_din_1991.md) — DIN ISO 2768-2:1991-04 — Allgemeintoleranzen; Toleranzen für Form und Lage ohne einzelne Toleranzeintragung; identisch mit ISO 2768-2:1989 (General tolerances; …
- [GB/T 1182-2018](../../sources/g/gbt-1182-geometrical-tolerancing_sac_2018.md) — GB/T 1182-2018 — 产品几何技术规范（GPS） 几何公差 形状、方向、位置和跳动公差标注 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and …
- [Hirano et al. 2020](../../sources/r/revised-jis-b0001-2019-review_hirano_2020.md) — 設計・製図教育に及ぼす改正JIS B 0001:2019を俯瞰する
- [ISO 13920:2023](../../sources/i/iso-13920-welding-general-tolerances_iso_2023.md) — ISO 13920:2023 — Welding — General tolerances for welded constructions — Dimensions for lengths and angles — Shape and position
- [ISO 20457:2018](../../sources/i/iso-20457-plastics-moulded-parts-tolerances_iso_2018.md) — ISO 20457:2018 — Plastics moulded parts — Tolerances and acceptance conditions
- [ISO 22081:2021](../../sources/i/iso-22081-general-geometrical-size-specifications_iso_2021.md) — ISO 22081:2021 — Geometrical product specifications (GPS) — Geometrical tolerancing — General geometrical specifications and general size specifications
- [ISO 8062-3:2023](../../sources/i/iso-8062-3-castings-general-tolerances_iso_2023.md) — ISO 8062-3:2023 — Geometrical product specifications (GPS) — Dimensional and geometrical tolerances for moulded parts — Part 3: General dimensional and geometrical …
- [ISO/DIS 2768:2025](../../sources/i/iso-dis-2768-general-size-tolerance-limits_iso_2025.md) — ISO/DIS 2768:2025 — Geometrical product specifications (GPS) — Dimensional tolerancing — Tolerance limits for general specification of linear and angular sizes
- [JIS B 0021:1998](../../sources/j/jis-b-0021-geometrical-tolerancing_jisc_1998.md) — JIS B 0021:1998 — 製品の幾何特性仕様（GPS）—幾何公差表示方式—形状，姿勢，位置及び振れの公差表示方式 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerancing of form, orientation, …
- [KS A ISO 1101](../../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md) — KS A ISO 1101 — 제품의 형상 명세(GPS) — 기하 공차 — 형상, 자세, 위치 및 흔들림 공차 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, …
- [Leonard et al. 2013](../../sources/s/simpler-formal-tolerancing-model_leonard_2013.md) — A Simpler and More Formal Geometric Tolerancing Model
- [Steger et al. 2025](../../sources/0-9/3d-implicit-general-tolerances-din2769_steger_2025.md) — 3D-i-Allgemeintoleranzen: 3D-Modellierung mit impliziten Allgemeintoleranzen in Anlehnung an DIN ISO 2768-1/2 bzw
- [TK 482 2022](../../sources/g/gost-r-2-308-explanatory-note_tk482_2022.md) — Пояснительная записка к окончательной редакции национального стандарта ГОСТ Р «ЕСКД

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L2 "General (default) tolerances"; L3 legacy editions; language-sweep topic map (edition changes in ISO general tolerances)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02 (general tolerances cluster); § 5.1 T05 items (representation of default tolerances)

<!-- referenced-by:start -->
## Referenced by

- [Engineering drawings as an input](../cad-and-pmi-inputs/engineering-drawings-as-input.md)
- [Glossary: G](../../glossary/g.md)
- [Legacy editions on old drawings](legacy-tolerancing-editions.md)
- [National dialects: Europe and the Americas](national-dialects-europe-and-americas.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md)
- [Tolerancing specific to manufacturing processes](process-specific-tolerancing.md)
- [Tolerancing: GD&T and GPS](README.md)
<!-- referenced-by:end -->
