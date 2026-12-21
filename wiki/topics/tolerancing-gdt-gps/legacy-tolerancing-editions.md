[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › Legacy editions on old drawings

# Legacy editions on old drawings

Drawings stay in use for decades, so a [first article](../../glossary/f.md#first-article) today may be checked against a drawing made to an ASME, ISO or national edition that has since been replaced.
The same symbol can mean something different in an older edition, and the default rules (such as whether size limits form) have changed; this page lists the edition chains the record holds.

## In brief

- The American line runs from a 1949 military standard through ASA, USASI and ANSI editions to ASME Y14.5-2018.
- Each ASME edition lists its changes in a non-mandatory appendix; these lists are paywalled, and no free mapping table was found.
- ISO 1101 has editions of 1983, 2004, 2012 and 2017, after an ISO recommendation of 1969; some 1983 practices were dropped in 2004.
- In Germany, DIN 7167 made the envelope the default without a drawing mark, and DIN 7168 held [general tolerances](../../glossary/g.md#general-tolerance) "not for new designs".
- The UK framework standard BS 8888 and the Canadian standard CSA B78.2 sit on top of, or beside, the ISO and ASME rules.
- Eastern-bloc and other national legacy editions are on the two national-dialect pages.

## The American line

- Lineage as commonly listed [ASME Y14.5M-1994](../../sources/a/asme-y14-5m-dimensioning-tolerancing_asme_1994.md) [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md):
  - MIL-STD-8 (1949) and MIL-STD-8A (1953) [ASME Y14.5-2009](../../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2009.md), then MIL-STD-8B (1959) and 8C (1963) [ARCCB-MR-94040](../../sources/g/gdt-standards-evolution-1946-1982_arccb_1994.md);
  - ASA Y14.5 (1957), USASI Y14.5 (1966), ANSI Y14.5 (1973), ANSI Y14.5M (1982);
  - ASME Y14.5M (1994), ASME Y14.5 (2009), ASME Y14.5 (2018).
- A notice to MIL-STD-8C records its supersession by ANSI Y14.5 [ASME Y14.5-2009](../../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2009.md).
- A US Army report of 1994 compares symbols and meanings in US standards from 1946 to Y14.5M-1982 [ARCCB-MR-94040](../../sources/g/gdt-standards-evolution-1946-1982_arccb_1994.md).
  - Per a search summary it notes cases where MIL-STD-8C symbols and meanings equal those of 1982. The report is behind a bot wall and was not read.
- ASME Y14.5M-1994 lists its changes from 1982 in appendix A [ASME Y14.5M-1994](../../sources/a/asme-y14-5m-dimensioning-tolerancing_asme_1994.md).
  - Differences reported only by a practitioner forum, not verified: regardless of feature size became the default; symmetry tolerance came back after its removal in 1982; concentricity was defined for axes of coincident surfaces of revolution.
  - Its companion Y14.5.1M-1994 was the first standardised mathematical definition.
- ASME Y14.5-2009 is still found on many drawings [ASME Y14.5-2009](../../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2009.md):
  - its appendices hold the change list against 1994 (A), positional formulas (B), a comparison of ASME and ISO symbols (C), former practices (D) and decision diagrams (E);
  - its general-tolerancing section covers limits of size, [modifiers](../../glossary/m.md#modifier), boundary conditions, tapers, radius, tangent plane and [statistical tolerancing](../../glossary/s.md#statistical-tolerancing).
- The 2018 changes are on [ASME Y14.5 and the American standards line](asme-y14-5-system.md).

## The ISO line

- ISO/R 286 (1962) and ISO/R 1101 (1969) came before the GPS committee [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md).
- ISO 1101 editions: 1983, 2004 (adopted in Europe in 2005), 2012 with a 2013 corrigendum, and 2017 [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md).
  - The 2017 change list is on [Geometrical tolerances and their modifiers](geometrical-tolerances-and-modifiers.md); previews of the withdrawn editions were not available.
  - A Polish committee notes three revisions since the 1983 roots [Polski Komitet Normalizacyjny 2022](../../sources/p/pkn-kt48-business-plan_pkn_2022.md).
- Practices of ISO 1101:1983 dropped in 2004 include a datum triangle on a common axis [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md).
- Composite position frames were used in an older ISO 5458 but are no longer defined in ISO GPS [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md).
- Other replacements the record holds:
  - ISO 8015:1985 by ISO 8015:2011 [ISO 8015:2011](../../sources/i/iso-8015-gps-fundamentals_iso_2011.md);
  - ISO 1660:1987 (a drawing standard for profiles) by ISO 1660:2017 [ISO 1660:2017](../../sources/i/iso-1660-profile-tolerancing_iso_2017.md);
  - ISO 14660-2:1999 by ISO 17450-3 [ISO 17450-3:2016](../../sources/i/iso-17450-3-toleranced-features_iso_2016.md);
  - ISO 1302 and ISO 4288 by the ISO 21920 series [ISO 21920-1:2021](../../sources/i/iso-21920-1-surface-texture-indication_iso_2021.md);
  - ISO 2768-2 by ISO 22081, disputed, and ISO 2768-1 by a draft successor (see [General tolerances](general-tolerances.md)).

## Germany

- DIN 7167:1987 made the [envelope requirement](../../glossary/e.md#envelope-requirement) the default for size features with no drawing mark [DIN 7167:1987-01](../../sources/d/din-7167-envelope-requirement-without-indication_din_1987.md):
  - per a search summary, it applies to drawings that do not cite ISO 8015 (or its German predecessor) in or near the [title block](../../glossary/t.md#title-block);
  - it replaced a 1972 standard and is withdrawn with no direct replacement; DIN recommends ISO 14405-1 with the Ⓔ modifier;
  - the German adoption of ISO 8015 of 1986 is also withdrawn.
- DIN 7168:1991 held general tolerances for linear, angular, form and location values, kept only for existing drawings [DIN 7168:1991-04](../../sources/d/din-7168-general-tolerances-legacy_din_1991.md).
- DIN ISO 2768-2:1991 was the German adoption of ISO 2768-2 and is withdrawn [DIN ISO 2768-2:1991-04](../../sources/d/din-iso-2768-2-general-geometrical-tolerances_din_1991.md).
- On a legacy German drawing, the standards cited in the title block therefore decide how size and form interact [DIN 7167:1987-01](../../sources/d/din-7167-envelope-requirement-without-indication_din_1987.md).

## United Kingdom and Canada

- BS 8888 is the UK framework for technical product documentation and specification [BS 8888:2020](../../sources/b/bs-8888-tpd-specification_bsi_2020.md):
  - it works as an index to the ISO GPS and documentation standards, so a drawing citing it invokes ISO GPS rather than a separate symbol set;
  - BSI states it was built on BS 308; the 2000 edition replacing BS 308 is a commonly cited lineage, not verified here;
  - the 2020 edition was withdrawn in 2025 and replaced by a tenth edition. Its changes include general-tolerance guidance aligned with ISO 22081 and newer standards such as ISO 5459:2024.
  - Sources disagree on the 2025 dates.
- CAN/CSA-B78.2-M91 is the Canadian standard for dimensioning and tolerancing of technical drawings, reaffirmed in 2002 [CAN/CSA-B78.2-M91](../../sources/c/csa-b78-2-dimensioning-tolerancing_csa_1991.md).
  - It replaced a 1986 edition; one listing shows it withdrawn, one reseller current. No scope text was reachable.
  - Secondary listings place its symbols beside ISO 1101 and ANSI Y14.5.

## Gaps and open questions

- The edition change lists of Y14.5M-1994, Y14.5-2009 and Y14.5-2018, and the change annex of ISO 21920-1, are paywalled.
- The US report on 1946–1982 standards is blocked.
- No free mapping table between legacy US editions was found.
- Australia's drawing standard was found only in vendor material, which the project does not use.

## See also

- [National dialects: Japan, China and Korea](national-dialects-asia.md) — Japanese, Chinese and Korean edition chains.
- [National dialects: Europe and the Americas](national-dialects-europe-and-americas.md) — Soviet, Polish, Czechoslovak, French and other legacy standards.
- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md) — why the envelope default matters.

## Sources

- [ASME Y14.5-2009](../../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2009.md) — ASME Y14.5-2009 — Dimensioning and Tolerancing — Engineering Drawing and Related Documentation Practices
- [ASME Y14.5M-1994](../../sources/a/asme-y14-5m-dimensioning-tolerancing_asme_1994.md) — ASME Y14.5M-1994 — Dimensioning and Tolerancing
- [BS 8888:2020](../../sources/b/bs-8888-tpd-specification_bsi_2020.md) — BS 8888:2020 — Technical product documentation and specification
- [CAN/CSA-B78.2-M91](../../sources/c/csa-b78-2-dimensioning-tolerancing_csa_1991.md) — CAN/CSA-B78.2-M91 — Dimensioning and Tolerancing of Technical Drawings
- [DIN 7167:1987-01](../../sources/d/din-7167-envelope-requirement-without-indication_din_1987.md) — DIN 7167:1987-01 — Zusammenhang zwischen Maß-, Form- und Parallelitätstoleranzen; Hüllbedingung ohne Zeichnungseintragung (Relationship between tolerances of size, form …
- [DIN 7168:1991-04](../../sources/d/din-7168-general-tolerances-legacy_din_1991.md) — DIN 7168:1991-04 — Allgemeintoleranzen; Längen- und Winkelmaße, Form und Lage; Nicht für Neukonstruktionen (General tolerances for linear and angular dimensions and …
- [DIN ISO 2768-2:1991-04](../../sources/d/din-iso-2768-2-general-geometrical-tolerances_din_1991.md) — DIN ISO 2768-2:1991-04 — Allgemeintoleranzen; Toleranzen für Form und Lage ohne einzelne Toleranzeintragung; identisch mit ISO 2768-2:1989 (General tolerances; …
- [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md) — ISO GPS and ASME GD&T standards – differences and similarities in definitions of measurands
- [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md) — ISO 1101:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and run-out
- [ISO 1660:2017](../../sources/i/iso-1660-profile-tolerancing_iso_2017.md) — ISO 1660:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Profile tolerancing
- [ISO 17450-3:2016](../../sources/i/iso-17450-3-toleranced-features_iso_2016.md) — ISO 17450-3:2016 — Geometrical product specifications (GPS) — General concepts — Part 3: Toleranced features
- [ISO 21920-1:2021](../../sources/i/iso-21920-1-surface-texture-indication_iso_2021.md) — ISO 21920-1:2021 — Geometrical product specifications (GPS) — Surface texture: Profile — Part 1: Indication of surface texture
- [ISO 8015:2011](../../sources/i/iso-8015-gps-fundamentals_iso_2011.md) — ISO 8015:2011 — Geometrical product specifications (GPS) — Fundamentals — Concepts, principles and rules
- [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md) — Current status and challenges of using geometric tolerance information in intelligent manufacturing systems
- [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md) — Tolerancing: Managing uncertainty from conceptual design to final product
- [Polski Komitet Normalizacyjny 2022](../../sources/p/pkn-kt48-business-plan_pkn_2022.md) — Plan działania KT 48 (wersja 3, 2022-02-16)
- [US Army Armament Research 1994](../../sources/g/gdt-standards-evolution-1946-1982_arccb_1994.md) — [Comparison of dimensioning and tolerancing standards 1946–1982]

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L2 "Legacy editions and edition mapping"; L3 coverage (B1 addition: legacy editions; national dialects UK and Canada) and gaps
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02 (legacy editions cluster); § 5.2 T05 items
- [AREAS.md](../../../AREAS.md) — scope additions from B1 for P0-02 (legacy dialect editions)

<!-- referenced-by:start -->
## Referenced by

- [ASME Y14.5 and the American standards line](asme-y14-5-system.md)
- [Engineering drawings as an input](../cad-and-pmi-inputs/engineering-drawings-as-input.md)
- [General tolerances](general-tolerances.md)
- [National dialects: Europe and the Americas](national-dialects-europe-and-americas.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md)
- [Surface texture indications](surface-texture-indications.md)
- [Tolerancing: GD&T and GPS](README.md)
<!-- referenced-by:end -->
