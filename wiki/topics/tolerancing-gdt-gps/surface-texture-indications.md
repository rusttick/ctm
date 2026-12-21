[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › Surface texture indications

# Surface texture indications

Surface texture callouts state how rough or wavy a surface may be, by naming a [surface texture parameter](../../glossary/s.md#surface-texture-parameter), its limit and the filters and lengths used to compute it.
The ISO standards for profile texture were replaced in 2021, and areal (3D) texture has its own series; both decide what a texture value measured on CT or other data must mean.

## In brief

- ISO 21920-1 sets how profile texture is indicated on drawings; it replaced ISO 1302 in 2021.
- It has three [tolerance acceptance rules](../../glossary/t.md#tolerance-acceptance-rule); the maximum-tolerance rule is now the default, with the 16 % rule and the median rule as options.
- ISO 21920-3 fills in the defaults (filters, nesting indices, lengths) that an incomplete callout leaves out.
- ISO 25178-1 does the same job of indication for areal parameters.
- Areal parameters have not displaced the older profile parameters in industry; functional texture specification is an open research direction.

## Profile texture: ISO 21920

- ISO 21920-1:2021 sets rules for indicating profile texture requirements with graphical symbols [ISO 21920-1:2021](../../sources/i/iso-21920-1-surface-texture-indication_iso_2021.md):
  - three acceptance rules: the maximum-tolerance rule (the default), the 16 % rule with a normative checking procedure, and the median rule;
  - mandatory and optional specification elements, and minimal or complete indications of R-, P- and W-parameters;
  - control elements in the symbol: tolerance type, S-filter and L-filter types with their nesting indices, evaluation and section lengths, number of sections, F-operator association, extraction method, manufacturing process, lay, profile direction and set-up class;
  - general (default) texture tolerances, restrictive and bilateral specifications, and several process stages;
  - population (batch) specifications are left to ISO 18391.
- Its foreword states that it cancels and replaces ISO 1302:2002, with new specification elements and the maximum-tolerance rule as the new default.
  - ISO 1302:2002 replaced the 1992 edition, which followed national rules such as STN 01 3144:1980.
- Companion parts: ISO 21920-2:2021 (terms and parameters) replaces ISO 4287, ISO 13565-2/-3 and ISO 12085; ISO 21920-3:2021 replaces ISO 4288.
- ISO 21920-3 gives the complete [specification operator](../../glossary/s.md#specification-operator) for profile texture [ISO 21920-3:2021](../../sources/i/iso-21920-3-profile-specification-operators_iso_2021.md):
  - general defaults, and defaults keyed to the indicated nesting index or set-up class;
  - defaults for Ra, Rq, Rz, Rp, Rv, Rzx and Rt depending on whether an upper, a lower or both limits are given;
  - defaults for Pt, default attribute values for the parameter families of part 2, and default units.
  - It is how an incomplete [roughness](../../glossary/r.md#roughness) callout becomes an unambiguous [measurand](../../glossary/m.md#measurand).

## Areal texture: ISO 25178

- ISO 25178-1:2016 sets how areal texture requirements are indicated [ISO 25178-1:2016](../../sources/i/iso-25178-1-areal-surface-texture-indication_iso_2016.md):
  - the areal symbol and the positions of requirements in it;
  - tolerance and parameter definition, manufacturing method, lay and machining allowance;
  - orientation of the evaluation area, coordinate system, and [digital product definition](../../glossary/d.md#digital-product-definition) data;
  - annexes on unambiguous specifications, intersection planes and special specification elements.
- Its foreword lists the other parts, among them part 72 (the x3p file format) and parts on instruments and [measurement standards](../../glossary/m.md#measurement-standard).
- ISO 25178-2:2021 holds the terms and areal parameters; ISO 25178-3 the specification operators, which the research did not record.

## Functional specification and uptake

- A 2020 review notes that ISO 25178 areal parameters have not gained the uptake expected over the profile parameters; Ra and Sa still dominate [Berglund et al. 2020](../../sources/f/functional-tolerancing-surface-texture-review_berglund_2020.md).
- It reviews ways to derive texture specifications from function:
  - statistical "black box" [correlation](../../glossary/c.md#correlation) of parameters with function;
  - feature parameters;
  - simulation of surface function;
  - specifying designed textures by the dimensions of their features (widths, heights) rather than by parameters.
- It names combining function simulation with unambiguous ISO 25178 specifications as an open direction.
- A tutorial review of current ISO rules covers both the ISO 21920 profile and ISO 25178 areal series [Zupan & Kunc 2024](../../sources/i/iso-gps-principles-rules-overview_zupan_2024.md).

## National status

- In 2023 the Korean standards handbook still listed the older national adoptions of ISO 1302 and ISO 4287, not yet the ISO 21920 generation [KS A ISO 1101](../../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md).
- A 2017 Japanese status report lists surface texture in [3D annotated models](../../glossary/0-9.md#3d-annotated-model) among planned parts of the national 3D-drawing standard [Kanada 2017](../../sources/d/dtpd-3d-drawing-standard_kanada_2017.md).

## Gaps and open questions

- ISO 25178-3 (areal operators) and the ISO 16610 filter standards were not recorded in this research area; filters are on [ISO 16610 profile and surface filters](../../stages/iso-16610-filters.md).
- The interplay of texture with population specifications is named as a gap.
- The annex of ISO 21920-1 on changes from earlier documents is behind the paywall.
- The research holds no texture-indication source written for CT data.

## See also

- [ISO 16610 profile and surface filters](../../stages/iso-16610-filters.md) — the filters that separate roughness, waviness and form.
- [Statistical and population tolerancing](statistical-tolerancing.md) — population specifications.
- [Legacy editions on old drawings](legacy-tolerancing-editions.md) — older standards found on drawings.

## Sources

- [Berglund et al. 2020](../../sources/f/functional-tolerancing-surface-texture-review_berglund_2020.md) — Functional tolerancing of surface texture – a review of existing methods
- [ISO 21920-1:2021](../../sources/i/iso-21920-1-surface-texture-indication_iso_2021.md) — ISO 21920-1:2021 — Geometrical product specifications (GPS) — Surface texture: Profile — Part 1: Indication of surface texture
- [ISO 21920-3:2021](../../sources/i/iso-21920-3-profile-specification-operators_iso_2021.md) — ISO 21920-3:2021 — Geometrical product specifications (GPS) — Surface texture: Profile — Part 3: Specification operators
- [ISO 25178-1:2016](../../sources/i/iso-25178-1-areal-surface-texture-indication_iso_2016.md) — ISO 25178-1:2016 — Geometrical product specifications (GPS) — Surface texture: Areal — Part 1: Indication of surface texture
- [Kanada 2017](../../sources/d/dtpd-3d-drawing-standard_kanada_2017.md) — DTPD（3D製図）規格（その現状と今後）
- [KS A ISO 1101](../../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md) — KS A ISO 1101 — 제품의 형상 명세(GPS) — 기하 공차 — 형상, 자세, 위치 및 흔들림 공차 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, …
- [Zupan & Kunc 2024](../../sources/i/iso-gps-principles-rules-overview_zupan_2024.md) — Overview of Principles and Rules of Geometrical Product Specifications According to the Current ISO Standards

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L2 "Surface texture indications"; L3 coverage (B1 addition) and gaps (ISO 25178-3, ISO 16610, ISO 18391 interplay); terminology (English, German, French, Slovak)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02 (surface texture cluster); § 6.2 "Filtering"

<!-- referenced-by:start -->
## Referenced by

- [Engineering drawings as an input](../cad-and-pmi-inputs/engineering-drawings-as-input.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: T](../../glossary/t.md)
- [ISO 16610 profile and surface filters](../../stages/iso-16610-filters.md)
- [Sheet forming and machining defects](../defects-by-material-and-process/sheet-forming-and-machining-defects.md)
- [Tolerancing: GD&T and GPS](README.md)
<!-- referenced-by:end -->
