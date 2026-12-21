[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › The measurand and verification of tolerances

# The measurand and verification of tolerances

A tolerance defines a zone in space, but an [inspection report](../../glossary/i.md#inspection-report) needs a number and a verdict; the [measurand](../../glossary/m.md#measurand) is the quantity that number is meant to be.
The standards define it fully for some tolerances and leave it to the metrologist for others, and the choices left open (fit, filter, sampling) change the result.

## In brief

- ISO GPS splits a tolerance's meaning (the [specification operator](../../glossary/s.md#specification-operator)) from what a measurement does (the [verification operator](../../glossary/v.md#verification-operator)); the [duality principle](../../glossary/d.md#duality-principle) ties them.
- For most zone tolerances ISO gives no operative definition of the measured value; ASME Y14.5.1 defines "actual values".
- Identical callouts in ISO and ASME can define different measurands.
- GPS names several kinds of [uncertainty](../../glossary/u.md#uncertainty) beyond [measurement uncertainty](../../glossary/m.md#measurement-uncertainty), among them [specification uncertainty](../../glossary/s.md#specification-uncertainty) and [method uncertainty](../../glossary/m.md#method-uncertainty).
- ISO 1101 invokes the default [decision rules](../../glossary/d.md#decision-rule) of ISO 14253-1.
- Gauge-based and point-based checks of the same part usually give different values; CMM software disagreed as early as the 1980s.

## Specification and verification operators

- ISO 17450-2 defines both operators and the related uncertainty and ambiguity terms [ISO 17450-2:2012](../../sources/i/iso-17450-2-tenets-operators-uncertainties_iso_2012.md).
- ISO 17450-4 turns a field of local deviations into one value through a quantifying function, such as peak-to-valley [ISO 17450-4:2017](../../sources/i/iso-17450-4-geometrical-characteristics_iso_2017.md).
- A conference paper starts from duality (verification mirrors specification) and proposes a separate "geometrical verification specification" [Maltauro & Morse 2023](../../sources/g/geometric-verification-specifications_maltauro_2023.md):
  - it sits below the functional and manufacturing specifications and may change as process and inspection knowledge grows;
  - a well-formed one should let any qualified operator inspect with comparable results across instruments and sites. Only the abstract was read.

## Deriving one value from a zone

- A 2024 paper argues that ISO leaves the step from a zone to a scalar measurand to the metrologist, which adds [definitional uncertainty](../../glossary/d.md#definitional-uncertainty) [Frizza & Balsamo 2024](../../sources/m/measurand-iso-gps-verification_frizza_2024.md):
  - ISO 17450-1 gives only two lines on the deviation for specifications by zone, while ASME Y14.5.1 defines an actual value for many tolerances;
  - specifications by dimension (size, texture parameters) have a clear measurand; of the zone tolerances, only [straightness](../../glossary/s.md#straightness), [flatness](../../glossary/f.md#flatness), [roundness](../../glossary/r.md#roundness) and [cylindricity](../../glossary/c.md#cylindricity) have dedicated standards;
  - its proposal, a [gauging zone](../../glossary/g.md#gauging-zone) inflated until it holds the feature, is described on [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md).
- Identical-looking callouts in the two systems define different measurands, case by case [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md); the cases are on [Differences between ISO GPS and ASME Y14.5](iso-asme-differences.md).
- ASME Y14.45-2021 sets how actual values are reported, in three methods, without covering uncertainty [ASME Y14.45-2021](../../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md).

## Defaults the standards leave open

- ISO 1101 states that detailed partitioning rules and the default filter are not yet defined in GPS standards [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md).
- For roundness ISO has no default filter or probe tip, unlike ASME B89.3.1; ISO lets the designer state them in the callout [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md).
- A callout without a filter is incomplete by one reading of ISO 1101:2017 [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md).
- [Filtering](../../glossary/f.md#filtering) methods are on [ISO 16610 profile and surface filters](../../stages/iso-16610-filters.md).

## Uncertainty beyond the measurement

- ISO GPS names [correlation uncertainty](../../glossary/c.md#correlation-uncertainty) (between function and specification), specification, method, implementation and measurement uncertainty [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md).
- A Polish paper restates this breakdown and asks that specification uncertainty be taken into account in [conformity](../../glossary/c.md#conformity) decisions [Humienny 2007](../../sources/g/geometrical-tolerances-measure-new-iso_humienny_2007.md).
  - It notes that classical gauge-based metrology and point-based computational metrology usually give different values for the same part.
- ISO 1101 states that the default decision rules of ISO 14253-1 apply [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md); ISO 14253-1 sets a default rule with separate rules for proving conformity and nonconformity [ISO 14253-1:2017](../../sources/i/iso-14253-1-decision-rules_iso_2017.md).
- A Japanese overview explains conformity decisions that shrink the conformance zone by the expanded uncertainty [Takamasu 2010](../../sources/g/gps-international-standardisation-trends_takamasu_2010.md).
- Decision rules in full are on [Decision rules and the risk of wrong decisions](../uncertainty-and-conformity/decision-rules-and-conformity-risk.md).

## Methods diverging: a history

- A 1991 NIST survey was written after a "CMM crisis": different CMM software packages, and inspectors reading ANSI Y14.5, gave different results [Feng & Hopp 1991b](../../sources/r/review-tolerancing-theories-inspection-algorithms_feng_1991.md).
- A French thesis of 1995 found that CMM software could not build datum systems as the standard defined them, nor reproduce gauge checks, and developed a "virtual gauge" approach on the CMM [Pairel 1995b](../../sources/v/virtual-gauge-functional-metrology_pairel_1995.md).
  - It also records the French verification standards of that period (see [National dialects: Europe and the Americas](national-dialects-europe-and-americas.md)).
- A 2014 paper says that reading CMM results still depends on the inspector's competence [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md).
- A Spanish comparison contrasts ASME's leaning to [functional gauge](../../glossary/f.md#functional-gauge) inspection with ISO's to variables inspection on [coordinate measuring machines](../../glossary/c.md#coordinate-measuring-machine) [Iglesias & Cazzola Duarte 2026](../../sources/g/gdt-gpsv-paradigmas-comparado_iglesias_2026.md).
- In datum fitting, the choice of criterion shifts feature positions by about the datum features' [form error](../../glossary/f.md#form-error) [Berez 2026](../../sources/d/drf-computational-methods-comparison_berez_2026.md); see [Datums and datum systems](datums-and-datum-systems.md).

## National verification standards

- China has a national standard on detection and verification of geometrical tolerances with no ISO counterpart [GB/T 1958-2017](../../sources/g/gbt-1958-geometrical-tolerance-verification_sac_2017.md):
  - it covers inspection conditions and methods, error evaluation, uncertainty estimation, how to set up the verification operator, conformity rules and worked plans;
  - its 2017 edition replaced a 2004 standard on inspection of form and [position tolerances](../../glossary/p.md#position-tolerance). The text was not opened.
- In 1984 JIS had no standard on verification of geometrical tolerances, and an ISO technical report on verification principles was in preparation [Yoshimoto 1984](../../sources/g/geometrical-tolerances-verification_yoshimoto_1984.md).
- A German thesis of 2009 proposes a unified rule set for tolerancing and verifying size, form and location deviations; only its catalogue record was seen [Schmidt 2009](../../sources/u/unified-rules-tolerancing-verification_schmidt_2009.md).

## Point clouds, voxels and CT

- A tutorial review says point-cloud measurement is pushing verification standards forward [Zupan & Kunc 2024](../../sources/i/iso-gps-principles-rules-overview_zupan_2024.md).
- Rank-order [tolerance zones](../../glossary/t.md#tolerance-zone) are proposed partly because of spurious points from CT artefacts [Shakarji et al. 2025](../../sources/m/median-lines-planes-coordinate-metrology_shakarji_2025.md); see [Statistical and population tolerancing](statistical-tolerancing.md).
- For additive parts, one study compares a CT volume directly with a voxel nominal, and another shows lattice measurands changing with sampling and registration [Moroni et al. 2017](../../sources/g/gps-verification-additive-manufacturing_moroni_2017.md) [Praniewicz et al. 2020](../../sources/s/supplemental-surfaces-registration-optical-cmm-xct_praniewicz_2020.md); see [Tolerancing specific to manufacturing processes](process-specific-tolerancing.md).

## Gaps and open questions

- No operative ISO measurand exists for most zone specifications; the proposed gauging zone lacks a uniqueness proof, and its statistic for variable-width zones is not standardised.
- Whether a voxel comparison can state conformity directly is open.
- The research holds no GPS verification standard written for CT.

## See also

- [The ISO GPS system and its concepts](gps-system-and-concepts.md) — the operator model.
- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — uncertainty of CT measurements, where specification uncertainty joins the budget.
- [stage N (dimensional evaluation)](../../stages/N-dimensional-evaluation.md) — computing the values.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — decision rules and uncertainty frameworks.

## Sources

- [ASME Y14.45-2021](../../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md) — ASME Y14.45-2021 — Measurement Data Reporting
- [Berez 2026](../../sources/d/drf-computational-methods-comparison_berez_2026.md) — Comparison of computational methods for establishing datum reference frames
- [Feng & Hopp 1991b](../../sources/r/review-tolerancing-theories-inspection-algorithms_feng_1991.md) — A Review of Current Geometric Tolerancing Theories and Inspection Data Analysis Algorithms
- [Frizza & Balsamo 2024](../../sources/m/measurand-iso-gps-verification_frizza_2024.md) — The measurand in ISO GPS verification
- [GB/T 1958-2017](../../sources/g/gbt-1958-geometrical-tolerance-verification_sac_2017.md) — GB/T 1958-2017 — 产品几何技术规范（GPS） 几何公差 检测与验证 / Geometrical product specifications (GPS) — Geometrical tolerances — Detection and verification
- [Humienny & Zdrojewski 2023](../../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md) — ISO GPS and ASME GD&T standards – differences and similarities in definitions of measurands
- [Humienny 2007](../../sources/g/geometrical-tolerances-measure-new-iso_humienny_2007.md) — Tolerancje geometryczne – jak mierzyć zgodnie z nowymi normami ISO. Pomiary Automatyka Kontrola (PAK) 53(9 bis):497–498
- [Humienny 2020](../../sources/g/gps-language-second-native-language_humienny_2020.md) — Język specyfikacji geometrii wyrobów – tajemniczy i nieznany czy drugi język ojczysty każdego inżyniera? Mechanik 93(7):18–23
- [Iglesias & Cazzola Duarte 2026](../../sources/g/gdt-gpsv-paradigmas-comparado_iglesias_2026.md) — Estudio comparado de los paradigmas de GD&T y GPS&V [Comparative study of the GD&T and GPS&V paradigms]
- [ISO 1101:2017](../../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md) — ISO 1101:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and run-out
- [ISO 14253-1:2017](../../sources/i/iso-14253-1-decision-rules_iso_2017.md) — ISO 14253-1:2017 — Geometrical product specifications (GPS) — Inspection by measurement of workpieces and measuring equipment — Part 1: Decision rules for verifying …
- [ISO 17450-2:2012](../../sources/i/iso-17450-2-tenets-operators-uncertainties_iso_2012.md) — ISO 17450-2:2012 — Geometrical product specifications (GPS) — General concepts — Part 2: Basic tenets, specifications, operators, uncertainties and ambiguities
- [ISO 17450-4:2017](../../sources/i/iso-17450-4-geometrical-characteristics_iso_2017.md) — ISO 17450-4:2017 — Geometrical product specifications (GPS) — Basic concepts — Part 4: Geometrical characteristics for quantifying GPS deviations
- [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md) — Current status and challenges of using geometric tolerance information in intelligent manufacturing systems
- [Maltauro & Morse 2023](../../sources/g/geometric-verification-specifications_maltauro_2023.md) — Towards a Definition of "Geometric Verification Specifications" Within the ISO GPS System
- [Moroni et al. 2017](../../sources/g/gps-verification-additive-manufacturing_moroni_2017.md) — Geometrical product specification and verification in additive manufacturing
- [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md) — Tolerancing: Managing uncertainty from conceptual design to final product
- [Pairel 1995b](../../sources/v/virtual-gauge-functional-metrology_pairel_1995.md) — Métrologie fonctionnelle par calibre virtuel sur machine à mesurer tridimensionnelle
- [Praniewicz et al. 2020](../../sources/s/supplemental-surfaces-registration-optical-cmm-xct_praniewicz_2020.md) — Exploring Registration of Optical, CMM and XCT for Verification of Supplemental Surfaces to Define AM Lattices: Application to Cylindrical and Spherical Surfaces
- [Schmidt 2009](../../sources/u/unified-rules-tolerancing-verification_schmidt_2009.md) — Einheitliches Regelwerk zur Tolerierung und Prüfung von Maß-, Form- und Lageabweichungen
- [Shakarji et al. 2025](../../sources/m/median-lines-planes-coordinate-metrology_shakarji_2025.md) — Theory and Computation of Median Straight Lines and Planes in Coordinate Metrology
- [Takamasu 2010](../../sources/g/gps-international-standardisation-trends_takamasu_2010.md) — 製品の幾何特性仕様（GPS）の国際標準化の動向
- [Yoshimoto 1984](../../sources/g/geometrical-tolerances-verification_yoshimoto_1984.md) — 幾何公差とその検証. 精密機械 (J. Japan Soc. Precision Eng.) 50(2):430–434. doi:10.2493/jjspe1933.50.430
- [Zupan & Kunc 2024](../../sources/i/iso-gps-principles-rules-overview_zupan_2024.md) — Overview of Principles and Rules of Geometrical Product Specifications According to the Current ISO Standards

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L2 "Measurand and verification semantics", "Fundamental model" (uncertainty terms); L3 open questions (measurand, filters, voxel conformity)
- [overviews/P0.md](../../../overviews/P0.md) — § 3.1; § 3.2; § 3.7; § 5.1 T02 and T05 items; § 6.2 "Uncertainty"

<!-- referenced-by:start -->
## Referenced by

- [ASME Y14.5 and the American standards line](asme-y14-5-system.md)
- [Decision rules and the risk of wrong decisions](../uncertainty-and-conformity/decision-rules-and-conformity-risk.md)
- [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md)
- [Dimensional evaluation (stage N)](../../stages/N-dimensional-evaluation.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: U](../../glossary/u.md)
- [Glossary: V](../../glossary/v.md)
- [ISO 16610 profile and surface filters](../../stages/iso-16610-filters.md)
- [Metrology vocabulary and basic concepts](../uncertainty-and-conformity/metrology-vocabulary.md)
- [National dialects: Japan, China and Korea](national-dialects-asia.md)
- [Statistical and population tolerancing](statistical-tolerancing.md)
- [Task-specific uncertainty in coordinate measurement](../uncertainty-and-conformity/task-specific-dimensional-uncertainty.md)
- [The ISO GPS system and its concepts](gps-system-and-concepts.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing: GD&T and GPS](README.md)
- [Topics](../README.md)
<!-- referenced-by:end -->
