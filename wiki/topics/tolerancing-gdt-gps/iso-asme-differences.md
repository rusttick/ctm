[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › Differences between ISO GPS and ASME Y14.5

# Differences between ISO GPS and ASME Y14.5

ISO [geometrical product specifications](../../glossary/g.md#geometrical-product-specifications) and ASME Y14.5 share most symbols but differ in their defaults, in some definitions and in the words they use.
The same-looking callout can therefore ask for a different measured quantity, so a CT evaluation must know which system a drawing follows before it computes anything.

## In brief

- The first step in reading a drawing is to decide whether it follows ISO GPS or ASME Y14.5, since many identical indications are read differently.
- The main contrast is in defaults: ISO's [independency principle](../../glossary/i.md#independency-principle) against ASME's [Rule #1](../../glossary/e.md#envelope-requirement) and default [simultaneous requirement](../../glossary/c.md#combined-zone).
- Definitions also differ: the toleranced feature (extracted line or perfect-form envelope), profile zones at sharp edges, roundness filter and probe defaults.
- Term pairs map one to one in most cases, such as [theoretically exact dimension](../../glossary/t.md#theoretically-exact-dimension) and basic dimension.
- One case study finds that most ASME indications can be written in ISO with the tools added in ISO 1101:2017; it was read from its abstract only.

## Which system a drawing follows

- A Polish worked example makes deciding the system the first step, because many identical indications are interpreted differently [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md).
- An earlier Polish paper notes that ASME Y14.5M-1994 used identical symbols with different meanings for several of them [Humienny 2007](../../sources/g/geometrical-tolerances-measure-new-iso_humienny_2007.md).
- A 2014 paper cites an estimate of about 90 % similarity in symbols and concepts [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md).
  It states that ASME rests on the envelope principle, ISO on both envelope and independency.

## Defaults

- ISO applies independency by default; ASME applies the [envelope requirement](../../glossary/e.md#envelope-requirement) by default (Rule #1) and checks features with the same datums as one pattern [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md).
  - The authors trace a general tendency in the differences to these defaults; many arrangements are similar.
- Exceptions are marked in opposite ways: ISO adds Ⓔ where the envelope applies, ASME adds (I) where independency applies [Tornincasa 2019](../../sources/t/tech-product-documentation-iso-gps-asme_tornincasa_2019.md).

## Term pairs

| ISO | ASME |
|-----|------|
| theoretically exact dimension (TED) | basic dimension |
| tolerance frame, now [tolerance indicator](../../glossary/t.md#tolerance-indicator) | feature control frame |
| theoretically exact position | true position |
| roundness | circularity |
| auxiliary dimension | reference dimension |
| deviation | variation |
| CZ, SZ, SIM | composite and simultaneous requirements |
| UZ | unequally disposed profile |

- Sources: [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md), [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md), [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md) (the renaming to "tolerance indicator").
- ASME's inner and outer boundary have no ISO term [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md).

## Differences in meaning

A CIRP review tabulates differences between Y14.5-2009 and the ISO standards of 2018 [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md):

- [flatness](../../glossary/f.md#flatness): on one surface (ASME) or on one or two surfaces (ISO);
- orientation of an axis or median plane: applied to the perfect-form mating envelope (ASME) or to the extracted feature (ISO);
- maximum or least material [modifiers](../../glossary/m.md#modifier) on concentricity and symmetry: not allowed (ASME), allowed (ISO);
- symmetry and concentricity: on median points (ASME) or on the extracted median line or surface (ISO);
- position: only on features of size (ASME), also on planes (ISO);
- run-out zone: always normal to the profile (ASME), normal or not (ISO);
- profile zone ends: at intersection points (ASME), by a swept sphere or circle (ISO);
- composite tolerancing (ASME) against "two independent tolerances" (ISO).

A full-text comparison against Y14.5-2018 adds case-by-case differences [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md):

- Patterns: ASME checks repeated features together unless "SEP REQT" is added; ISO treats them separately unless CZ or SIM is added.
- Common datum: written A-A in ISO, a single letter in ASME.
- Coplanar surfaces: an ASME profile on surfaces drawn in one plane treats them as one plane; ISO needs CZ.
- Surface profile zone: ISO uses the envelope of spheres centred on the exact surface, rounded at sharp edges; ASME offsets the true profile and keeps sharp edges.
- Envelope: ISO needs GN (minimum circumscribed) with LS (spherical local size) to reproduce Rule #1; a plain ± size means [two-point size](../../glossary/t.md#two-point-size) in ISO.
  In ASME a [straightness](../../glossary/s.md#straightness) tolerance on the axis cancels Rule #1.
- [Roundness](../../glossary/r.md#roundness): ASME B89.3.1 sets defaults (minimum radial separation, a filter given as 50 UPR, a 0.25 mm tip). ISO has a minimum-zone reference and no default filter or tip; the designer may state them.
- Perpendicularity of a pin: ISO tolerances the extracted median line by default, ASME the axis of the circumscribed cylinder; ISO needs a minimum-circumscribed modifier to match.
- Composite position frames were used in an older ISO 5458 but are no longer defined in ISO GPS; combined zones and stacked indications give equivalent control.

## Mapping one system onto the other

- One study asks whether a specification in one system can be turned into an equivalent one in the other [Humienny 2021](../../sources/i/iso-gps-asme-same-functional-requirements_humienny_2021.md):
  - twelve cases: two size, three form, one orientation, four position (one with MMR on a five-hole pattern) and two surface profile;
  - the obstacles are not only different symbols and defaults but identical symbols with different meanings;
  - per its abstract, most ASME indications can be expressed in ISO with the ISO 1101:2017 tools. The paper was not read.
- A Chinese paper compares local size in both systems on a feeding mechanism [Xu et al. 2017](../../sources/l/local-size-functional-tolerancing-asme-iso_xu_2017.md):
  - definitions, tolerancing principle and extra symbols differ;
  - where two-point measurement is impossible, as on a shaft with sector-shaped surfaces, it replaces size callouts by geometrical tolerances. Only search summaries were read.
- A textbook presents ISO rules with a running ASME comparison: envelope checked by a two-point measurement plus a perfect-form gauge, and Ⓔ against (I) [Tornincasa 2019](../../sources/t/tech-product-documentation-iso-gps-asme_tornincasa_2019.md).
- A Spanish study dimensions one aluminium bracket twice: to ASME on three 2D views, then to ISO 1101:2017 mostly on the 3D model [Iglesias & Cazzola Duarte 2026](../../sources/g/gdt-gpsv-paradigmas-comparado_iglesias_2026.md).
  - It contrasts ASME's leaning to [functional gauges](../../glossary/f.md#functional-gauge) with ISO's leaning to variables inspection on [coordinate measuring machines](../../glossary/c.md#coordinate-measuring-machine) with explicit [uncertainty](../../glossary/u.md#uncertainty).
  - It notes a higher total purchase cost for the many ISO standards.

## Gaps and open questions

- Residual cases that cannot be mapped between the systems are named as an open question; no list exists in the record.
- The interpretation table of the CIRP review reflects Y14.5-2009.
- How datum fitting under ISO 5459 compares with ASME's constrained least squares is open; the comparison paper is blocked (see [Datums and datum systems](datums-and-datum-systems.md)).
- A survey of the standards used on drawings in US, multinational and Polish companies is cited by one paper but was not followed.

## See also

- [ASME Y14.5 and the American standards line](asme-y14-5-system.md) — the American system on its own.
- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md) — envelope against independency in detail.
- [Geometrical tolerances and their modifiers](geometrical-tolerances-and-modifiers.md) — ISO modifiers such as CZ, SZ and UZ.
- [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md) — where these differences change the computed value.

## Sources

- [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md) — ISO GPS and ASME GD&T standards – differences and similarities in definitions of measurands
- [Humienny 2007](../../sources/g/geometrical-tolerances-measure-new-iso_humienny_2007.md) — Tolerancje geometryczne – jak mierzyć zgodnie z nowymi normami ISO. Pomiary Automatyka Kontrola (PAK) 53(9 bis):497–498
- [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md) — Język specyfikacji geometrii wyrobów – tajemniczy i nieznany czy drugi język ojczysty każdego inżyniera? Mechanik 93(7):18–23
- [Humienny 2021](../../sources/i/iso-gps-asme-same-functional-requirements_humienny_2021.md) — Can ISO GPS and ASME Tolerancing Systems Define the Same Functional Requirements? Applied Sciences 11(17):8269
- [Iglesias & Cazzola Duarte 2026](../../sources/g/gdt-gpsv-paradigmas-comparado_iglesias_2026.md) — Estudio comparado de los paradigmas de GD&T y GPS&V [Comparative study of the GD&T and GPS&V paradigms]
- [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md) — Current status and challenges of using geometric tolerance information in intelligent manufacturing systems
- [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md) — Tolerancing: Managing uncertainty from conceptual design to final product
- [Tornincasa 2019](../../sources/t/tech-product-documentation-iso-gps-asme_tornincasa_2019.md) — Technical product documentation using ISO GPS – ASME GD&T standards
- [Xu et al. 2017](../../sources/l/local-size-functional-tolerancing-asme-iso_xu_2017.md) — 局部尺寸在功能公差设计中的应用和替代标注研究

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L2 "ISO ↔ ASME mapping and dialect differences"; L3 coverage (dialect comparison); seed terminology (ISO ↔ ASME pairs); open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02 (ISO ↔ ASME cluster); § 5.1 T05 items

<!-- referenced-by:start -->
## Referenced by

- [ASME Y14.5 and the American standards line](asme-y14-5-system.md)
- [Datum and best-fit alignment](../../stages/datum-and-best-fit-alignment.md)
- [Geometrical tolerances and their modifiers](geometrical-tolerances-and-modifiers.md)
- [National dialects: Europe and the Americas](national-dialects-europe-and-americas.md)
- [National dialects: Japan, China and Korea](national-dialects-asia.md)
- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md)
- [The ISO GPS system and its concepts](gps-system-and-concepts.md)
- [The measurand and verification of tolerances](tolerance-measurand-and-verification.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing: GD&T and GPS](README.md)
<!-- referenced-by:end -->
