[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › Datums and datum systems

# Datums and datum systems

A [datum](../../glossary/d.md#datum) is a reference set up from a real feature of the part, and a [datum reference frame](../../glossary/d.md#datum-reference-frame) (datum system) orders up to three of them to fix a coordinate system; orientation and location tolerances are read relative to it.
The standards say how a datum is specified, the literature shows that the fitting rule used to set it up changes the result, and older national standards differ in how datums were indicated.

## In brief

- ISO 5459:2024 sets how datums and datum systems are specified; how they are verified is outside its scope.
- Its 2024 edition extends datums to all classes of surfaces and adds an annex on association and one on building a datum coordinate system.
- ASME Y14.5-2018 frames datums by [degrees of freedom](../../glossary/d.md#degrees-of-freedom); Y14.5.1 makes a constrained [least-squares fit](../../glossary/l.md#least-squares-fit) the default datum.
- One comparison reports that the fitting criterion moves feature positions by about the form error of the datum features.
- Data models of datum systems exist ([EXPRESS](../../glossary/e.md#express), point–line–plane construction); a Russian school argues for coordinate systems as the base of all characteristics.
- Older national practice differs: implicit datums, common datums on a shared axis and missing association criteria.

## The standards

- ISO 5459:2024 (third edition) gives terms, rules and method for indicating and understanding datums and datum systems [ISO 5459:2024](../../sources/i/iso-5459-datums-datum-systems_iso_2024.md):
  - it defines the [specification operator](../../glossary/s.md#specification-operator) for establishing a datum; the [verification operator](../../glossary/v.md#verification-operator), physical or mathematical, is out of scope;
  - maximum and least material requirements on datums are left to ISO 2692;
  - the 2024 edition extends datums beyond planes, cylinders and spheres to all classes of surfaces, with an annex of surface and invariance classes;
  - new symbols: single and moveable [datum target](../../glossary/d.md#datum) indicators, restricted datum feature, situation-feature indication, datum coordinate system indicator;
  - new [modifiers](../../glossary/m.md#modifier) [SV], [SF] and [SFxx], and a clause on default, special and drawing-default operators for datums;
  - new annexes on association for datums (normative), on building a datum coordinate system (normative), on filter symbols and nesting index, and on filtration of nominally planar datum features (normative).
  - Only the preview was read.
- ASME Y14.5-2018 reworked datum references and degrees of freedom [ASME Y14.5-2018](../../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2018.md).
- ASME Y14.5.1-2019 adopts a [constrained least-squares datum fit](../../glossary/c.md#constrained-least-squares-datum-fit) as the default datum, per catalogue summaries [ASME Y14.5.1-2019](../../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md).
- A Spanish comparison illustrates datums A, B and C fixing the six degrees of freedom [Iglesias & Cazzola Duarte 2026](../../sources/g/gdt-gpsv-paradigmas-comparado_iglesias_2026.md).
- A textbook's contents list datum features, datum targets, size datums at MMR or LMR, customised datum reference frames and the contacting feature [Tornincasa 2019](../../sources/t/tech-product-documentation-iso-gps-asme_tornincasa_2019.md).

## Indication rules that changed

- In ISO, indicating a datum places no form or orientation requirement on the datum feature, so a [flatness](../../glossary/f.md#flatness) tolerance is added where needed [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md).
- ISO writes a common datum as A-A; ASME uses a single letter [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md).
- ISO 1101:1983 practices dropped in 2004 include a datum triangle placed on a common axis [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md).
- The new Russian drawing standard dropped as obsolete [TK 482 2022](../../sources/g/gost-r-2-308-explanatory-note_tk482_2022.md):
  - implicit datum indication;
  - orientation and location tolerances without a datum;
  - a common datum placed directly on a shared axis.
- A 1984 Japanese article describes a JIS clause on "datum setting" with the datum feature and the simulated (practical) datum feature, such as a mandrel fitted to a bore [Yoshimoto 1984](../../sources/g/geometrical-tolerances-verification_yoshimoto_1984.md).
  The NIST data model below names a [datum feature simulator](../../glossary/d.md#datum-feature-simulator) among its datum concepts [McCaleb 1999](../../sources/c/conceptual-data-model-datum-systems_mccaleb_1999.md).
- A Spanish course cites the legacy Spanish datum standard, with three, two and one targets for the primary, secondary and tertiary datums [Fadón Salazar 2015](../../sources/g/geometric-tolerances-course_fadon_2015.md).
- A French thesis of 1995 reports that the then-current French datum standard gave no precise criterion for associating a datum plane (its previous edition had one), and that common datums were drawn inconsistently [Pairel 1995b](../../sources/v/virtual-gauge-functional-metrology_pairel_1995.md).
  - It adds that the CMM software of the time could not build datum systems as the standard defined them.

## How the fit changes the frame

- A 2026 study notes that ASME and ISO describe datum reference frames differently, and that computing methods can drift from the intent of the specification [Berez 2026](../../sources/d/drf-computational-methods-comparison_berez_2026.md):
  - case: three nominally orthogonal planar datum features, each fitted by unconstrained least squares, constrained least squares and constrained L1;
  - per the abstract, the choice shifts feature positions by amounts of the order of the datum features' [form error](../../glossary/f.md#form-error);
  - the paper is behind a bot wall and was not read.
- The fitting algorithms themselves are on [Datum and best-fit alignment](../../stages/datum-and-best-fit-alignment.md).

## Data models of datum systems

- A NIST conceptual data model (EXPRESS-G) covers datum systems, datums, datum features and datum targets [McCaleb 1999](../../sources/c/conceptual-data-model-datum-systems_mccaleb_1999.md):
  - its requirements come from Y14.5M, ISO 1101 and ISO 5459 of the 1990s;
  - it compares itself with the datum part of STEP Part 47 using standard drawing examples;
  - it started as a GD&T model for electronic assemblies, so it covers printed circuit boards as well as mechanical parts.
- A conference paper breaks a datum reference frame into a point, a line through it and a plane containing the line [Wu & Gu 2016](../../sources/d/drf-composition-principle_wu_2016.md):
  - it gives rules to derive these automatically from datum features and to compose the frame;
  - the same elements check that a datum system is valid and complete. Only the abstract was read.
- The French EASY GPS proposal sets identical construction rules for datum systems with or without material modifiers, and adds variable-distance datums [Anselmetti 2016](../../sources/e/easy-gps-new-tolerancing-standard_anselmetti_2016.md); see [Formal semantics and proposed tolerancing languages](tolerance-semantics-and-languages.md).

## A coordinate-system view

- A Russian school argues that every geometrical characteristic should be stated in a part coordinate system made concrete by datums [Glukhov & Varepo 2023](../../sources/u/unified-reference-system-size-features-part1_glukhov_2023.md):
  - it builds on a Soviet standard on locating and datums in mechanical engineering;
  - it criticises ISO GPS, and the international metrology vocabulary, for working without coordinate systems, and notes that ASME admits them;
  - it defines the "informativeness" of a feature as the number of degrees of freedom it constrains: 4, 2 or 0 for coordinate axes and 3, 2 or 1 for design planes.
- This is a proposal, not a standard.

## Gaps and open questions

- How ISO 5459's association annex compares with ASME's constrained least-squares default is open; the comparison paper is blocked.
- The Chinese and Japanese datum standards were recorded only by number; their editions were not verified.
- The research holds no datum standard text; all statements come from previews, catalogue pages or secondary sources.

## See also

- [Datum and best-fit alignment](../../stages/datum-and-best-fit-alignment.md) — planar datum fits and building the frame in CT data.
- [stage L (registration)](../../stages/L-registration.md) — registration, where datum alignment is carried out.
- [Geometrical tolerances and their modifiers](geometrical-tolerances-and-modifiers.md) — the tolerances that refer to datums.
- [National dialects: Europe and the Americas](national-dialects-europe-and-americas.md) — the Russian and French datum rules in context.

## Sources

- [Anselmetti 2016](../../sources/e/easy-gps-new-tolerancing-standard_anselmetti_2016.md) — EASY GPS : nouvelle génération de norme de cotation adaptée à l'ère numérique
- [ASME Y14.5-2018](../../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2018.md) — ASME Y14.5-2018 — Dimensioning and Tolerancing
- [ASME Y14.5.1-2019](../../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md) — ASME Y14.5.1-2019 — Mathematical Definition of Dimensioning and Tolerancing Principles
- [Berez 2026](../../sources/d/drf-computational-methods-comparison_berez_2026.md) — Comparison of computational methods for establishing datum reference frames
- [Fadón Salazar 2015](../../sources/g/geometric-tolerances-course_fadon_2015.md) — Tema 2.4: Tolerancias geométricas (course "Expresión Gráfica / Dibujo Industrial", OpenCourseWare)
- [Glukhov & Varepo 2023](../../sources/u/unified-reference-system-size-features-part1_glukhov_2023.md) — Единая система отсчета геометрических характеристик размерных элементов деталей
- [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md) — ISO GPS and ASME GD&T standards – differences and similarities in definitions of measurands
- [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md) — Język specyfikacji geometrii wyrobów – tajemniczy i nieznany czy drugi język ojczysty każdego inżyniera? Mechanik 93(7):18–23
- [Iglesias & Cazzola Duarte 2026](../../sources/g/gdt-gpsv-paradigmas-comparado_iglesias_2026.md) — Estudio comparado de los paradigmas de GD&T y GPS&V [Comparative study of the GD&T and GPS&V paradigms]
- [ISO 5459:2024](../../sources/i/iso-5459-datums-datum-systems_iso_2024.md) — ISO 5459:2024 — Geometrical product specifications (GPS) — Geometrical tolerancing — Datums and datum systems
- [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md) — Current status and challenges of using geometric tolerance information in intelligent manufacturing systems
- [McCaleb 1999](../../sources/c/conceptual-data-model-datum-systems_mccaleb_1999.md) — A Conceptual Data Model of Datum Systems
- [Pairel 1995b](../../sources/v/virtual-gauge-functional-metrology_pairel_1995.md) — Métrologie fonctionnelle par calibre virtuel sur machine à mesurer tridimensionnelle
- [TK 482 2022](../../sources/g/gost-r-2-308-explanatory-note_tk482_2022.md) — Пояснительная записка к окончательной редакции национального стандарта ГОСТ Р «ЕСКД
- [Tornincasa 2019](../../sources/t/tech-product-documentation-iso-gps-asme_tornincasa_2019.md) — Technical product documentation using ISO GPS – ASME GD&T standards
- [Wu & Gu 2016](../../sources/d/drf-composition-principle_wu_2016.md) — The Composition Principle of the Datum Reference Frame
- [Yoshimoto 1984](../../sources/g/geometrical-tolerances-verification_yoshimoto_1984.md) — 幾何公差とその検証. 精密機械 (J. Japan Soc. Precision Eng.) 50(2):430–434. doi:10.2493/jjspe1933.50.430

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L2 "Datums and datum reference frames"; L3 gaps (ISO 5459 annex against ASME constrained L2); language-sweep topic map (datum terms)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02 (datum cluster); § 4 block T04; § 5.1 T04 item

<!-- referenced-by:start -->
## Referenced by

- [ASME Y14.5 and the American standards line](asme-y14-5-system.md)
- [Datum and best-fit alignment](../../stages/datum-and-best-fit-alignment.md)
- [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md)
- [Formal semantics and proposed tolerancing languages](tolerance-semantics-and-languages.md)
- [Geometrical tolerances and their modifiers](geometrical-tolerances-and-modifiers.md)
- [Glossary: D](../../glossary/d.md)
- [National dialects: Europe and the Americas](national-dialects-europe-and-americas.md)
- [Registration (stage L)](../../stages/L-registration.md)
- [The measurand and verification of tolerances](tolerance-measurand-and-verification.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing: GD&T and GPS](README.md)
<!-- referenced-by:end -->
