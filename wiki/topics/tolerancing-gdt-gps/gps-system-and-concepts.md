[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › The ISO GPS system and its concepts

# The ISO GPS system and its concepts

[Geometrical product specifications](../../glossary/g.md#geometrical-product-specifications) (GPS) is the ISO system of standards that says how a drawing or model states the permitted size, shape, orientation, position and surface texture of a part, and how such a statement is checked.
Its concepts (features, operations, operators, characteristics) are the vocabulary in which the meaning of every callout a CT measurement evaluates is written.

## In brief

- The GPS standards come from one ISO committee, formed in 1996 by merging the committees for limits and fits, technical drawing and surface texture.
- A matrix model sorts the standards by geometrical property and by chain link, and splits them into fundamental, general and complementary standards.
- ISO 8015 sets the fundamental principles; the ones named in the record are invocation, independency, default, duality, operators and partition.
- Every specification is read on a [skin model](../../glossary/s.md#skin-model) of the real part through [feature operations](../../glossary/f.md#feature-operation): partition, extraction, filtration, association, collection, construction.
- A [specification operator](../../glossary/s.md#specification-operator) states what a callout means; a [verification operator](../../glossary/v.md#verification-operator) is what a measurement actually does. The gap between them is a source of [uncertainty](../../glossary/u.md#uncertainty).
- Nearly all ISO GPS standards are paywalled; the research holds them from previews, catalogue records and secondary papers.

## The committee and the size of the system

- ISO/TC 213 was formed in 1996 by merging ISO/TC 3 (limits and fits), ISO/TC 10/SC 5 (drawing and geometrical tolerancing) and ISO/TC 57 (surface texture) [Takamasu 2010](../../sources/g/gps-international-standardisation-trends_takamasu_2010.md).
- The Polish standards committee gives the background: national practices of the late 1980s in Germany, France, the UK, Japan and the USA had become trade barriers [Polski Komitet Normalizacyjny 2022](../../sources/p/pkn-kt48-business-plan_pkn_2022.md).
  - It counts over 150 committee documents in about 20 years, more than 20 in preparation, and 26 participating and 27 observer members.
- A Spanish comparison states that the committee was set up to bring specification and verification together, and that ISO GPS has more than 100 standards, each narrow [Iglesias & Cazzola Duarte 2026](../../sources/g/gdt-gpsv-paradigmas-comparado_iglesias_2026.md).
- The ISO line before the committee runs from ISO/R 286 (1962) and ISO/R 1101 (1969) [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md).
- A tutorial review says frequent revisions over 10–15 years, and the cost and number of standards, make it hard for engineers to stay current [Zupan & Kunc 2024](../../sources/i/iso-gps-principles-rules-overview_zupan_2024.md).
- A short abstract by committee members calls ISO 1101:2017 a milestone and discusses the newer "customer-facing" tolerancing standards and their challenges for digital manufacturing [Morse et al. 2018a](../../sources/r/recent-iso-tolerancing-standards-digitization_morse_2018.md).

## The matrix model

- ISO 14638 explains the GPS concept and gives a matrix of geometrical properties against chain links A to G, the [GPS matrix](../../glossary/g.md#gps-matrix) [ISO 14638:2015](../../sources/i/iso-14638-gps-matrix-model_iso_2015.md).
  - The matrix shows the scope of each standard and how standards relate; each GPS standard has an annex on its place in it.
  - It classes standards as fundamental, general or complementary. A process-specific standard such as the castings standard calls itself complementary [ISO 8062-3:2023](../../sources/i/iso-8062-3-castings-general-tolerances_iso_2023.md).
  - GPS (ISO/TC 213) and technical product documentation (ISO/TC 10) together form "technical product specifications".
  - It replaced the 1995 technical report known as the GPS Masterplan.
- A CIRP review lists the nine geometrical properties of the matrix: size, distance, form, orientation, location, run-out, profile texture, areal texture and [surface imperfections](../../glossary/s.md#surface-imperfection) [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md).

## Fundamental principles

- ISO 8015:2011 holds the concepts, principles and rules that govern how every other GPS standard is written, read and verified [ISO 8015:2011](../../sources/i/iso-8015-gps-fundamentals_iso_2011.md).
  - Its full list of principles was not visible in any free preview.
  - The record names its scope as including the reference temperature and the assumption that the part is rigid.
- Secondary sources name the principles:
  - invocation, [independency](../../glossary/i.md#independency-principle) and default [Tornincasa 2019](../../sources/t/tech-product-documentation-iso-gps-asme_tornincasa_2019.md);
  - invocation, independency, duality, operators and partition [Zupan & Kunc 2024](../../sources/i/iso-gps-principles-rules-overview_zupan_2024.md).
- [Invocation principle](../../glossary/i.md#invocation-principle): citing any ISO GPS standard on a drawing invokes the whole system, unless a regional, national or company standard is named [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md).
- Independency: by default a size tolerance, checked as a [two-point size](../../glossary/t.md#two-point-size), does not limit form [Hirano et al. 2019](../../sources/s/size-tolerance-teaching-errors_hirano_2019.md) [Takamasu 2010](../../sources/g/gps-international-standardisation-trends_takamasu_2010.md).
  Its contrast with the American default is on [Size tolerances and the envelope question](size-tolerancing-and-envelope.md).
- [Duality principle](../../glossary/d.md#duality-principle): verification mirrors specification [Maltauro & Morse 2023](../../sources/g/geometric-verification-specifications_maltauro_2023.md).

## The operator model

- ISO 17450-1 is the base model of specification and verification [ISO 17450-1:2011](../../sources/i/iso-17450-1-model-specification-verification_iso_2011.md).
  - Per a paper by its originators, it carries the skin model, ideal and non-ideal features, the feature operations and an annex of characteristics. The record's statements on it are second-hand.
- The concepts came from [GeoSpelling](../../glossary/g.md#geospelling), a French-origin model [Ballu et al. 2015](../../sources/f/formal-language-geospelling_ballu_2015.md):
  - a tolerance is a condition on a characteristic, evaluated on features obtained by operations applied to the skin model;
  - six operation classes: partition, extraction, filtration, collection, association, construction;
  - ideal features have an invariance class and a type; non-ideal features are portions of the skin model, or median lines.
- The CIRP review traces the ISO system to this operator idea [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md).
- ISO 17450-2 defines the two operators and the related uncertainty and ambiguity terms [ISO 17450-2:2012](../../sources/i/iso-17450-2-tenets-operators-uncertainties_iso_2012.md):
  - the specification operator is the ordered set of operations that states the meaning of a specification;
  - the verification operator is the set of operations actually performed.
- How the operators lead to a measured value is on [The measurand and verification of tolerances](tolerance-measurand-and-verification.md).

## Features and characteristics

- ISO 22432 gives the vocabulary of features: nominal, real, extracted, filtered, associated; integral or derived; ideal or non-ideal [ISO 22432:2011](../../sources/i/iso-22432-features-specification-verification_iso_2011.md).
  - This is inferred from its title and from the line-type scheme of ISO 1101:2017; no scope text was available.
- ISO 17450-3 defines, by default, the extracted features that are toleranced: integral or [derived](../../glossary/d.md#derived-feature) [ISO 17450-3:2016](../../sources/i/iso-17450-3-toleranced-features_iso_2016.md).
  - It replaced ISO 14660-2:1999, which held the extracted median line and local size definitions.
- In ISO 1101, "axis" and "median plane" name derived features of perfect form; "median line" and "median surface" name derived features of imperfect form [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md).
- ISO 17450-4 sets rules for turning deviations into one number [ISO 17450-4:2017](../../sources/i/iso-17450-4-geometrical-characteristics_iso_2017.md).
  - It separates local and global deviations; a quantifying function turns a set of local deviations into one value.
- ISO 25378 defines characteristics and conditions; only its title was seen [ISO 25378:2011](../../sources/i/iso-25378-characteristics-conditions_iso_2011.md).
- GeoSpelling sorts characteristics into five families [Ballu et al. 2015](../../sources/f/formal-language-geospelling_ballu_2015.md):
  - intrinsic characteristics of one feature;
  - situation characteristics between ideal and ideal, ideal and limited, ideal and non-ideal, and non-ideal and non-ideal features;
  - they use minimum, maximum, mean or quadratic [signed distances](../../glossary/s.md#signed-distance), with a sign convention by material side.

## Gaps and open questions

- None of the fundamental standards (ISO 8015, 14638, 17450-1 to -4, 22432, 25378) was read in full; several previews did not download.
- ISO 1101 states that detailed partitioning rules and a default filter are not yet defined in GPS standards [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md).
- A tutorial notes that point-cloud measurement (optical and laser scanning) is pushing verification standards forward [Zupan & Kunc 2024](../../sources/i/iso-gps-principles-rules-overview_zupan_2024.md); the research holds no GPS standard written for CT [point clouds](../../glossary/p.md#point-cloud).

## See also

- [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md) — how the ISO system differs from the American one.
- [Formal semantics and proposed tolerancing languages](tolerance-semantics-and-languages.md) — formal models of tolerance meaning, GeoSpelling's syntax among them.
- [The measurand and verification of tolerances](tolerance-measurand-and-verification.md) — from operators to a measured value.
- [stage N (dimensional evaluation)](../../stages/N-dimensional-evaluation.md) — where the operations are carried out on CT data.
- [Fitting geometric elements](../../stages/fitting-geometric-elements.md) — association in practice: the fitting criteria.

## Sources

- [Ballu et al. 2015](../../sources/f/formal-language-geospelling_ballu_2015.md) — Formal Language for GeoSpelling
- [Hirano et al. 2019](../../sources/s/size-tolerance-teaching-errors_hirano_2019.md) — 間違いが多数散見されるサイズ公差の教育方法を考える
- [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md) — Język specyfikacji geometrii wyrobów – tajemniczy i nieznany czy drugi język ojczysty każdego inżyniera? Mechanik 93(7):18–23
- [Iglesias & Cazzola Duarte 2026](../../sources/g/gdt-gpsv-paradigmas-comparado_iglesias_2026.md) — Estudio comparado de los paradigmas de GD&T y GPS&V [Comparative study of the GD&T and GPS&V paradigms]
- [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md) — ISO 1101:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and run-out
- [ISO 14638:2015](../../sources/i/iso-14638-gps-matrix-model_iso_2015.md) — ISO 14638:2015 — Geometrical product specifications (GPS) — Matrix model
- [ISO 17450-1:2011](../../sources/i/iso-17450-1-model-specification-verification_iso_2011.md) — ISO 17450-1:2011 — Geometrical product specifications (GPS) — General concepts — Part 1: Model for geometrical specification and verification
- [ISO 17450-2:2012](../../sources/i/iso-17450-2-tenets-operators-uncertainties_iso_2012.md) — ISO 17450-2:2012 — Geometrical product specifications (GPS) — General concepts — Part 2: Basic tenets, specifications, operators, uncertainties and ambiguities
- [ISO 17450-3:2016](../../sources/i/iso-17450-3-toleranced-features_iso_2016.md) — ISO 17450-3:2016 — Geometrical product specifications (GPS) — General concepts — Part 3: Toleranced features
- [ISO 17450-4:2017](../../sources/i/iso-17450-4-geometrical-characteristics_iso_2017.md) — ISO 17450-4:2017 — Geometrical product specifications (GPS) — Basic concepts — Part 4: Geometrical characteristics for quantifying GPS deviations
- [ISO 22432:2011](../../sources/i/iso-22432-features-specification-verification_iso_2011.md) — ISO 22432:2011 — Geometrical product specifications (GPS) — Features utilized in specification and verification
- [ISO 25378:2011](../../sources/i/iso-25378-characteristics-conditions_iso_2011.md) — ISO 25378:2011 — Geometrical product specifications (GPS) — Characteristics and conditions — Definitions
- [ISO 8015:2011](../../sources/i/iso-8015-gps-fundamentals_iso_2011.md) — ISO 8015:2011 — Geometrical product specifications (GPS) — Fundamentals — Concepts, principles and rules
- [ISO 8062-3:2023](../../sources/i/iso-8062-3-castings-general-tolerances_iso_2023.md) — ISO 8062-3:2023 — Geometrical product specifications (GPS) — Dimensional and geometrical tolerances for moulded parts — Part 3: General dimensional and geometrical …
- [Maltauro & Morse 2023](../../sources/g/geometric-verification-specifications_maltauro_2023.md) — Towards a Definition of "Geometric Verification Specifications" Within the ISO GPS System
- [Morse et al. 2018a](../../sources/r/recent-iso-tolerancing-standards-digitization_morse_2018.md) — A Brief Analysis of Recent ISO Tolerancing Standards and Their Potential Impact on Digitization of Manufacturing
- [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md) — Tolerancing: Managing uncertainty from conceptual design to final product
- [Polski Komitet Normalizacyjny 2022](../../sources/p/pkn-kt48-business-plan_pkn_2022.md) — Plan działania KT 48 (wersja 3, 2022-02-16)
- [Takamasu 2010](../../sources/g/gps-international-standardisation-trends_takamasu_2010.md) — 製品の幾何特性仕様（GPS）の国際標準化の動向
- [Tornincasa 2019](../../sources/t/tech-product-documentation-iso-gps-asme_tornincasa_2019.md) — Technical product documentation using ISO GPS – ASME GD&T standards
- [Zupan & Kunc 2024](../../sources/i/iso-gps-principles-rules-overview_zupan_2024.md) — Overview of Principles and Rules of Geometrical Product Specifications According to the Current ISO Standards

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L3 topics and coverage (ISO GPS conceptual layer); L2 "Fundamental model and vocabulary of ISO GPS"; terminology
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02 (conceptual layer cluster)

<!-- referenced-by:start -->
## Referenced by

- [Dimensional evaluation (stage N)](../../stages/N-dimensional-evaluation.md)
- [Fitting geometric elements](../../stages/fitting-geometric-elements.md)
- [Formal semantics and proposed tolerancing languages](tolerance-semantics-and-languages.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: S](../../glossary/s.md)
- [The measurand and verification of tolerances](tolerance-measurand-and-verification.md)
- [Tolerancing: GD&T and GPS](README.md)
- [Topics](../README.md)
<!-- referenced-by:end -->
