[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › ASME Y14.5 and the American standards line

# ASME Y14.5 and the American standards line

ASME Y14.5 is the American standard for [geometric dimensioning and tolerancing](../../glossary/g.md#geometric-dimensioning-and-tolerancing) (GD&T), used on US drawings and across many international supply chains; ASME Y14.5.1 gives its mathematical definitions.
A CT result for a part drawn to ASME must be read against these rules and defaults, which differ from ISO even where the symbols look the same.

## In brief

- The current edition is Y14.5-2018, reaffirmed in 2024 and on stabilized maintenance; earlier editions are still on many drawings.
- Its defaults include [Rule #1](../../glossary/e.md#envelope-requirement) (size limits form through a perfect-form envelope) and the [simultaneous requirement](../../glossary/c.md#combined-zone).
- Y14.5.1-2019 defines computable "actual values" and makes a constrained least-squares datum the default.
- The American line is built around functional gauging; ISO leans to coordinate measurement and stated [uncertainty](../../glossary/u.md#uncertainty), per one comparison.
- [Composite frames](../../glossary/c.md#composite-tolerance), a two-tier callout for position and profile, are a feature of ASME practice.
- Neither standard was read in full; the record holds catalogue pages, public front matter and secondary papers.

## The standard and its 2018 edition

- ASME Y14.5-2018 sets symbols, rules, definitions, requirements, defaults and recommended practices for GD&T on drawings, digital model files and related documents [ASME Y14.5-2018](../../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2018.md).
- Changes from the 2009 edition named by the publisher:
  - model views in many figures, and more weight on [profile](../../glossary/p.md#profile-tolerance) for locating surfaces;
  - a reworked [feature of size](../../glossary/f.md#feature-of-size) concept, datum references and [degrees of freedom](../../glossary/d.md#degrees-of-freedom), and composite position;
  - surface boundary versus axis interpretation, profile, symbols and [modifiers](../../glossary/m.md#modifier);
  - separate sections for form, orientation and profile.
- Companion standards named with it: Y14.41 ([digital product definition](../../glossary/d.md#digital-product-definition)), Y14.43 (gauging) and Y14.8 (castings, forgings and moulded parts).
  The process-specific ones are on [Tolerancing specific to manufacturing processes](process-specific-tolerancing.md); digital product definition is on [Standards for authoring and delivering model-based definitions](../cad-and-pmi-inputs/mbd-practice-standards.md).
- The editions before 2018, back to a 1949 military standard, are on [Legacy editions on old drawings](legacy-tolerancing-editions.md).

## Defaults that set the dialect

- Papers comparing the two systems name the ASME defaults that matter most [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md) [Tornincasa 2019](../../sources/t/tech-product-documentation-iso-gps-asme_tornincasa_2019.md):
  - Rule #1: the [envelope requirement](../../glossary/e.md#envelope-requirement) holds by default for features of size;
  - the independency symbol (I) marks the exception where size does not limit form;
  - repeated features with the same datums and modifiers are checked as one pattern at the same time, unless "SEP REQT" releases them.
- A 1991 NIST survey states that ANSI Y14.5 rests on the maximum-material (envelope, Taylor) principle [Feng & Hopp 1991b](../../sources/r/review-tolerancing-theories-inspection-algorithms_feng_1991.md).
- A 2014 paper lists symbols then found only in ASME: all around, all over, AVG, CR, between, tangent plane and the [statistical tolerance](../../glossary/s.md#statistical-tolerancing) symbol [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md).
  ISO 1101:2017 clarified its all-around and all-over rules and replaced its from–to symbol with a between symbol [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md).

## The mathematical definition: Y14.5.1

- ASME Y14.5.1-2019 gives mathematical definitions consistent with Y14.5, so that actual values can be computed from drawings, exchange formats and databases alike [ASME Y14.5.1-2019](../../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md).
- Changes reported in public catalogue summaries; the text was not read:
  - the actual value of profile changed from a two-value, deviation-based definition to a single-value, zone-based one;
  - a constrained least-squares datum (least squares with a material-side constraint) became the default datum for Y14.5-2018;
  - two non-mandatory local-size definitions were added; the size definitions, based on a sweeping ball, are unchanged.
- Which Y14.5 edition it formally supports could not be confirmed from free material.
- A paper on the [measurand](../../glossary/m.md#measurand) notes that Y14.5.1 defines an "actual value" for many tolerances, where ISO gives little [Frizza & Balsamo 2024](../../sources/m/measurand-iso-gps-verification_frizza_2024.md); see [The measurand and verification of tolerances](tolerance-measurand-and-verification.md).
- ASME Y14.45-2021 sets how such actual values are reported, in three reporting methods; per summaries it covers neither uncertainty nor the number of digits [ASME Y14.45-2021](../../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md).

## Gauging philosophy and history

- A Spanish comparison describes ASME as leaning to attribute inspection with [functional gauges](../../glossary/f.md#functional-gauge), and its zones as perfect geometry that gauges embody [Iglesias & Cazzola Duarte 2026](../../sources/g/gdt-gpsv-paradigmas-comparado_iglesias_2026.md).
  - It counts about 17 Y14 documents for GD&T, against more than 100 ISO GPS standards.
  - It retells the origin story: Parker's circular position zone at the Royal Torpedo Factory, with 57 % more area than the square zone it replaced.
- A CIRP review dates Parker's positional zones to 1938 and the maximum-material principle to 1940 [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md).
- The NIST survey of 1991 was written after a "CMM crisis" of the late 1980s [Feng & Hopp 1991b](../../sources/r/review-tolerancing-theories-inspection-algorithms_feng_1991.md):
  - CMM software packages, and inspectors reading ANSI Y14.5, reached different results for the same part;
  - it covers the early mathematical theories of [tolerance zones](../../glossary/t.md#tolerance-zone) and the fitting algorithms of the time.

## Composite tolerances

- A composite position frame on a pattern of holes has two tiers [Qin et al. 2017](../../sources/c/composite-positional-tolerance-semantics-ontology_qin_2016.md):
  - the upper tier is located to the datums;
  - the lower tier controls only orientation and spacing within the pattern;
  - each hole's axis must lie in both zones; the paper writes this meaning in an [ontology](../../glossary/o.md#ontology) (see [Formal semantics and proposed tolerancing languages](tolerance-semantics-and-languages.md)).
- A Korean study compares composite profile with multiple single-segment profile on three drawings [Kim et al. 2016](../../sources/c/composite-multiple-segment-profile_kim_2016.md):
  - composite profile is one symbol with two rows: the upper row controls location and orientation to datums, the lower refines form, size and relations between features without location;
  - multiple single-segment profile uses separate frames, each with its own datum references;
  - Y14.5M-1994, its reference edition, names the second form but does not explain its use; the paper proposes rules.
  - It reports that many Korean firms use GD&T symbols weakly or wrongly, and that ± coordinate tolerancing accumulates tolerances and leaves zones undefined.
- ISO has no composite frame; its counterparts are combined zones and stacked indications (see [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md)).

## Gaps and open questions

- The edition change lists sit in non-mandatory appendices of each edition, all paywalled.
- Y14.5.1's coupling to a Y14.5 edition is not confirmed; its mathematics beyond catalogue text was not read.
- How ASME statistical tolerancing compares with ISO statistical size is an open gap; see [Statistical and population tolerancing](statistical-tolerancing.md).

## See also

- [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md) — the two systems side by side.
- [Datums and datum systems](datums-and-datum-systems.md) — ASME datum reference frames and the constrained least-squares default.
- [Legacy editions on old drawings](legacy-tolerancing-editions.md) — MIL-STD-8 to Y14.5-2009.
- [Datum and best-fit alignment](../../stages/datum-and-best-fit-alignment.md) — the datum fits as computed.

## Sources

- [ASME Y14.45-2021](../../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md) — ASME Y14.45-2021 — Measurement Data Reporting
- [ASME Y14.5-2018](../../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2018.md) — ASME Y14.5-2018 — Dimensioning and Tolerancing
- [ASME Y14.5.1-2019](../../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md) — ASME Y14.5.1-2019 — Mathematical Definition of Dimensioning and Tolerancing Principles
- [Feng & Hopp 1991b](../../sources/r/review-tolerancing-theories-inspection-algorithms_feng_1991.md) — A Review of Current Geometric Tolerancing Theories and Inspection Data Analysis Algorithms
- [Frizza & Balsamo 2024](../../sources/m/measurand-iso-gps-verification_frizza_2024.md) — The measurand in ISO GPS verification
- [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md) — ISO GPS and ASME GD&T standards – differences and similarities in definitions of measurands
- [Iglesias & Cazzola Duarte 2026](../../sources/g/gdt-gpsv-paradigmas-comparado_iglesias_2026.md) — Estudio comparado de los paradigmas de GD&T y GPS&V [Comparative study of the GD&T and GPS&V paradigms]
- [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md) — ISO 1101:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and run-out
- [Kim et al. 2016](../../sources/c/composite-multiple-segment-profile_kim_2016.md) — Profile의 Composite와 Multiple Single-Segment Control의 비교 연구
- [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md) — Current status and challenges of using geometric tolerance information in intelligent manufacturing systems
- [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md) — Tolerancing: Managing uncertainty from conceptual design to final product
- [Qin et al. 2017](../../sources/c/composite-positional-tolerance-semantics-ontology_qin_2016.md) — Explicitly representing the semantics of composite positional tolerance for patterns of holes
- [Tornincasa 2019](../../sources/t/tech-product-documentation-iso-gps-asme_tornincasa_2019.md) — Technical product documentation using ISO GPS – ASME GD&T standards

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L3 coverage (ASME dialect, dialect comparison); L2 "Geometrical tolerancing callouts", "ISO ↔ ASME mapping", "Mathematical / formal semantics"; language-sweep topic map (Korean ASME practice)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02; § 3.7

<!-- referenced-by:start -->
## Referenced by

- [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md)
- [Glossary: C](../../glossary/c.md)
- [Legacy editions on old drawings](legacy-tolerancing-editions.md)
- [National dialects: Japan, China and Korea](national-dialects-asia.md)
- [Tolerancing: GD&T and GPS](README.md)
<!-- referenced-by:end -->
