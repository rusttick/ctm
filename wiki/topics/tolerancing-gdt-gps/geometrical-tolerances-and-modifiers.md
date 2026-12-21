[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › Geometrical tolerances and their modifiers

# Geometrical tolerances and their modifiers

Geometrical tolerances limit the form, orientation, location and run-out of features, and profile tolerances do the same for surfaces of any shape; [modifiers](../../glossary/m.md#modifier) in the callout change what is toleranced or how zones relate.
ISO 1101 is the base grammar, with companion standards for profiles, patterns, material requirements, non-rigid parts and cones; this page says what the record holds on each.

## In brief

- ISO 1101:2017 defines the symbol language: the [tolerance indicator](../../glossary/t.md#tolerance-indicator), its sections, auxiliary indicators and the meaning of each characteristic.
- Tolerances fall into four groups: form, [orientation](../../glossary/o.md#orientation-tolerance), location and [run-out](../../glossary/r.md#runout); a nesting rule puts form within orientation within location.
- The 2017 edition added [filtering](../../glossary/f.md#filtering) of the toleranced feature, tolerancing of associated features and zone constraints.
- ISO 1101 lists filter symbols but defines no default filter, so a callout without one is, by one reading, incomplete.
- ISO 5458 sets how zones of a [pattern](../../glossary/p.md#pattern-specification) are tied together (CZ, CZR, SIM); ISO 2692 sets the [maximum material requirement](../../glossary/m.md#maximum-material-requirement) and its relatives.
- All the standards here are paywalled and were read from previews or catalogue text.

## ISO 1101: the base grammar

- ISO 1101:2017 (fourth edition) defines the symbols for geometrical specifications and the rules for reading them [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md).
- Its contents, per the preview, cover:
  - tolerance-zone defaults, variable-width zones, the orientation of zones for [derived features](../../glossary/d.md#derived-feature), cylindrical and spherical zones;
  - the tolerance indicator with its symbol, zone, feature, characteristic and datum sections;
  - plane and feature indicators: intersection planes, orientation planes, direction features, collection planes;
  - adjacent and stacked indications, drawing defaults, all-around and all-over, restricted features and moveable assemblies;
  - [theoretically exact dimensions](../../glossary/t.md#theoretically-exact-dimension), restrictive specifications and the [projected tolerance zone](../../glossary/p.md#projected-tolerance-zone);
  - a definition for each characteristic from [straightness](../../glossary/s.md#straightness) to total run-out, for integral and derived features;
  - annexes on deprecated practices, explicit and implicit zone rules, and filters.
- Its introduction states that the ISO 8015 rules and the default [decision rules](../../glossary/d.md#decision-rule) of ISO 14253-1 apply, and that ISO 16792 covers attachment to 3D models.
- Changes from the 2012 edition, per its foreword:
  - filtering of the toleranced feature, with a line type to show it;
  - tolerancing of associated features;
  - form characteristics stated by the association of a reference feature and a parameter;
  - constraints on the [tolerance zone](../../glossary/t.md#tolerance-zone);
  - clearer all-around and all-over rules;
  - [roundness](../../glossary/r.md#roundness) on surfaces of revolution other than cylinders and spheres, such as cones, now needs a zone direction;
  - the between symbol replaces the from–to symbol.
- A short abstract calls the 2017 edition a milestone of ISO tolerancing [Morse et al. 2018a](../../sources/r/recent-iso-tolerancing-standards-digitization_morse_2018.md).

## Groups, nesting and indicators

- A 1984 Japanese article defines geometrical tolerances as permitted values of 14 kinds of geometrical deviation, grouped into form, orientation, location and run-out [Yoshimoto 1984](../../sources/g/geometrical-tolerances-verification_yoshimoto_1984.md).
- A Japanese tutorial states the nesting rule: form ≤ orientation ≤ location [Suzuki & Koike 2018](../../sources/m/mmr-explanation_suzuki_2018.md).
- A Polish worked example of the 2017-era language notes [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md):
  - ISO 1101:2017 lists 17 filter symbols but defines no default filter, so a callout without a filter is incomplete;
  - five modifiers for an associated toleranced feature (Ⓒ, Ⓖ, Ⓣ, Ⓧ, Ⓝ);
  - the UF modifier used with all-around;
  - "tolerance frame" was renamed "tolerance indicator" in 2017.
- A Chinese paper uses the orientation-plane and direction-feature indicators of the 2017-based national standard to show how the direction of a zone is fixed [Li et al. 2026](../../sources/t/tolerance-zone-direction-feature-gbt1182_li_2026.md).
  - It separates the direction of a zone from an orientation tolerance zone, terms that read alike in Chinese; only the abstract was read.
- The Chinese standard groups these plane and feature indicators as [auxiliary feature indicators](../../glossary/a.md#auxiliary-feature-indicator).

## Profile tolerances

- ISO 1660:2017 sets rules for line and surface [profile tolerancing](../../glossary/p.md#profile-tolerance), with [offset zones](../../glossary/o.md#offset-zone) and the unequal zone UZ [ISO 1660:2017](../../sources/i/iso-1660-profile-tolerancing_iso_2017.md).
  - Its scope text was not exposed; it replaced a 1987 drawing standard.
- How ISO and ASME profile zones differ at sharp edges, and UZ against the [unequally disposed](../../glossary/u.md#unequally-disposed-zone) modifier, is on [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md).

## Patterns and combined zones

- ISO 5458:2018 adds rules for sets of features and for combining specifications [ISO 5458:2018](../../sources/i/iso-5458-pattern-combined-specification_iso_2018.md):
  - it applies to position, symmetry, line and surface profile, and to straightness or [flatness](../../glossary/f.md#flatness) of nominally coaxial or coplanar features;
  - zones are grouped with location or orientation constraints through the [combined zone](../../glossary/c.md#combined-zone) modifiers CZ and CZR, or the [simultaneous requirement](../../glossary/c.md#combined-zone) SIM;
  - patterns under MMR or LMR, and common datums built from patterns, are left to other standards.
- A paper explains the zone patterns: zones constrained to each other, with or without a datum system that leaves [degrees of freedom](../../glossary/d.md#degrees-of-freedom) unlocked, all under independency [Petr 2020](../../sources/p/pattern-specification-rules-iso-gps_petr_2020.md). Only its abstract was read.
- The Polish example states that CZ in the 2018 edition removed a conflict between an earlier ISO 5458 (pattern implicitly equally spaced) and ISO 8015 (each zone tied only to datums) [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md).
  SZ or CZ must be given when the datums leave a degree of freedom free.
- ISO 5458:2018 makes SZ, CZ or CZR mandatory for position on several features with an unlocked degree of freedom, while ISO 1101:2017 keeps SZ optional, an inconsistency one paper notes [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md).

## Material requirements

- ISO 2692:2021 defines the maximum material, least material and reciprocity requirements (MMR, LMR, RPR) [ISO 2692:2021](../../sources/i/iso-2692-mmr-lmr-rpr_iso_2021.md):
  - they apply only to linear features of size of the cylinder or two-parallel-planes type;
  - typical functions are assembly (MMR) and a minimum wall (LMR);
  - the 2021 edition allows direct indication of the maximum or least material [virtual size](../../glossary/v.md#virtual-condition), and the use of SZ, CZ and SIM.
- A Japanese tutorial explains MMR [Suzuki & Koike 2018](../../sources/m/mmr-explanation_suzuki_2018.md):
  - Ⓜ can apply to the tolerance value, to the datum, or both;
  - Ⓜ on a tolerance changes the controlled object from the derived axis to the surface, the virtual-condition view;
  - Japanese books explain it with a [dynamic tolerance diagram](../../glossary/d.md#dynamic-tolerance-diagram), American books with a table of size against bonus.

## Non-rigid parts, cones, edges and assemblies

- ISO 10579 sets rules for [non-rigid parts](../../glossary/n.md#non-rigid-part) that must be restrained during inspection, with the NR indication; it is an exception to the rigid-part default [ISO 10579:2010](../../sources/i/iso-10579-non-rigid-parts_iso_2010.md).
  ASME uses a free-state symbol and restraint notes.
- ISO 3040:2016 defines cones and the symbols and methods for dimensioning and tolerancing them; the scope text is from the 2009 edition [ISO 3040:2016](../../sources/i/iso-3040-cones-dimensioning-tolerancing_iso_2016.md).
- ISO 13715:2017 sets how edges of undefined shape (burr, [undercut](../../glossary/u.md#undercut), passing) are indicated and dimensioned; a geometrically defined edge, such as 1 × 45°, falls under ISO 129-1 [ISO 13715:2017](../../sources/i/iso-13715-edges-undefined-shape_iso_2017.md).
- ISO/TS 17863:2013 covers geometrical tolerancing of assemblies with moving parts; only its title was seen [ISO/TS 17863:2013](../../sources/i/iso-ts-17863-moveable-assemblies_iso_2013.md).

## Gaps and open questions

- ISO 1101 does not define partitioning rules or a default filter [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md); see [ISO 16610 profile and surface filters](../../stages/iso-16610-filters.md) for the filters themselves.
- The SZ optionality conflict between ISO 1101 and ISO 5458 is unresolved in the record.
- The contents of ISO 1660, ISO 3040 and ISO/TS 17863 beyond their titles and scopes were not seen.

## See also

- [Datums and datum systems](datums-and-datum-systems.md) — the datum section of the indicator.
- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md) — size and its relation to form.
- [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md) — how the ASME callouts differ.
- [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md) — how these tolerances are evaluated on CT data.

## Sources

- [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md) — ISO GPS and ASME GD&T standards – differences and similarities in definitions of measurands
- [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md) — Język specyfikacji geometrii wyrobów – tajemniczy i nieznany czy drugi język ojczysty każdego inżyniera? Mechanik 93(7):18–23
- [ISO 10579:2010](../../sources/i/iso-10579-non-rigid-parts_iso_2010.md) — ISO 10579:2010 — Geometrical product specifications (GPS) — Dimensioning and tolerancing — Non-rigid parts
- [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md) — ISO 1101:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and run-out
- [ISO 13715:2017](../../sources/i/iso-13715-edges-undefined-shape_iso_2017.md) — ISO 13715:2017 — Technical product documentation — Edges of undefined shape — Indication and dimensioning
- [ISO 1660:2017](../../sources/i/iso-1660-profile-tolerancing_iso_2017.md) — ISO 1660:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Profile tolerancing
- [ISO 2692:2021](../../sources/i/iso-2692-mmr-lmr-rpr_iso_2021.md) — ISO 2692:2021 — Geometrical product specifications (GPS) — Geometrical tolerancing — Maximum material requirement (MMR), least material requirement (LMR) and reciprocity …
- [ISO 3040:2016](../../sources/i/iso-3040-cones-dimensioning-tolerancing_iso_2016.md) — ISO 3040:2016 — Geometrical product specifications (GPS) — Dimensioning and tolerancing — Cones
- [ISO 5458:2018](../../sources/i/iso-5458-pattern-combined-specification_iso_2018.md) — ISO 5458:2018 — Geometrical product specifications (GPS) — Geometrical tolerancing — Pattern and combined geometrical specification
- [ISO/TS 17863:2013](../../sources/i/iso-ts-17863-moveable-assemblies_iso_2013.md) — ISO/TS 17863:2013 — Geometrical product specification (GPS) — Geometrical tolerancing of moveable assemblies
- [Li et al. 2026](../../sources/t/tolerance-zone-direction-feature-gbt1182_li_2026.md) — 从GB/T 1182-2018辅助要素框格探究几何公差带的方向特征
- [Morse et al. 2018a](../../sources/r/recent-iso-tolerancing-standards-digitization_morse_2018.md) — A Brief Analysis of Recent ISO Tolerancing Standards and Their Potential Impact on Digitization of Manufacturing
- [Petr 2020](../../sources/p/pattern-specification-rules-iso-gps_petr_2020.md) — Application of new rules for pattern specification according ISO GPS. MM Science Journal 2020(4):4170–4178
- [Suzuki & Koike 2018](../../sources/m/mmr-explanation_suzuki_2018.md) — 最大実体公差方式 解説（前編）―機械製図のⓂとは何か？―
- [Yoshimoto 1984](../../sources/g/geometrical-tolerances-verification_yoshimoto_1984.md) — 幾何公差とその検証. 精密機械 (J. Japan Soc. Precision Eng.) 50(2):430–434. doi:10.2493/jjspe1933.50.430

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L2 "Geometrical tolerancing callouts"; L3 coverage (ISO GPS core standards, ISO 1101 edition chain, other GPS indications); language-sweep topic map (current-ISO teaching); open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02; § 5.1 T05 items

<!-- referenced-by:start -->
## Referenced by

- [Datums and datum systems](datums-and-datum-systems.md)
- [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md)
- [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md)
- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: N](../../glossary/n.md)
- [Glossary: O](../../glossary/o.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: T](../../glossary/t.md)
- [Glossary: U](../../glossary/u.md)
- [Glossary: V](../../glossary/v.md)
- [Legacy editions on old drawings](legacy-tolerancing-editions.md)
- [Sheet forming and machining defects](../defects-by-material-and-process/sheet-forming-and-machining-defects.md)
- [Tolerancing: GD&T and GPS](README.md)
<!-- referenced-by:end -->
