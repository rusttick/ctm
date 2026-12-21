[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › Formal semantics and proposed tolerancing languages

# Formal semantics and proposed tolerancing languages

Software can only evaluate a tolerance if its meaning is written down exactly, as mathematics or as a data model, and not just as a drawing convention.
Since the 1980s researchers have proposed such formal meanings, data structures for carrying them, and whole new tolerancing languages; this page lists what the record holds.

## In brief

- Two layers are kept apart: an interpretation model gives the mathematical meaning of a callout, a representation model the data structure that carries it.
- The first formal theory (1983) defines [tolerance zones](../../glossary/t.md#tolerance-zone) as offsets of the nominal boundary.
- [GeoSpelling](../../glossary/g.md#geospelling), adopted into ISO, has a proposed syntax for writing [specification operators](../../glossary/s.md#specification-operator) without ambiguity.
- Ontologies and description logic have been used to write the meaning of a composite [position tolerance](../../glossary/p.md#position-tolerance).
- French, Japanese and Russian groups have proposed alternative semantics; their authors state that drawings using them are not ISO.
- In 2013, no uniform set of requirements existed to test software against ISO 1101 or ASME Y14.5.

## Interpretation and representation

- A 2018 review separates interpretation models from representation models [Qin et al. 2018](../../sources/r/review-tolerance-information-representation-models_qin_2017.md):
  - interpretation models listed: [offset zone](../../glossary/o.md#offset-zone), parametric, vector-equation, variational surface, kinematic, generalised interval, degree-of-freedom and T-map;
  - representation models reviewed: [EXPRESS](../../glossary/e.md#express) (STEP), surface graph, representational primitives, TTRS, UML, XML, category theory, GeoSpelling, relationship model and [ontology](../../glossary/o.md#ontology);
  - it rates them against desired capabilities in three levels, from unambiguous syntax up to reasoning and conformance checking;
  - only EXPRESS is standardised, and the STEP AP203/AP214 models carry tolerance syntax but not explicit semantics.
- The American line has its own standardised mathematics in ASME Y14.5.1 [ASME Y14.5.1-2019](../../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md); ISO's counterparts are the operator definitions (see [The ISO GPS system and its concepts](gps-system-and-concepts.md)).
- A strategy paper on testing CAD software against GD&T standards found that no uniform requirement set existed for ISO 1101 or ASME Y14.5 [Frechette et al. 2013](../../sources/g/gdt-conformance-testing-strategy_frechette_2013.md).
  - It states that the standards still rely heavily on presentation to convey meaning, and that engineering software contributes to the [uncertainty](../../glossary/u.md#uncertainty) of measured characteristics.

## Early theories

- Requicha's 1983 theory, written for solid modellers [Requicha 1983](../../sources/t/theory-geometric-tolerancing_requicha_1983.md):
  - a tolerance specification is a set of geometric constraints on surface features, subsets of the object boundary;
  - an object is in tolerance if each feature lies in its zone, a region built by offsetting the nominal boundary outwards and inwards;
  - it formalised the drafting practice of its time. The paper was read only through its abstract and a later review.
- A 1991 NIST review summarises the early theories: Requicha's offset zones, error models by Etesami and Hoffmann, and Jayaraman and Srinivasan's virtual boundaries [Feng & Hopp 1991b](../../sources/r/review-tolerancing-theories-inspection-algorithms_feng_1991.md).
  - It contrasts plus/minus tolerancing, which it calls ambiguous, with geometrical tolerancing.
- A 1998 paper defines form zones for planar faces by algebraic constraints on the parameters of varied faces, turning allowed variation into a parameter domain [Roy & Li 1998](../../sources/p/polyhedral-form-tolerances-representation_roy_1998.md).
  - The review lists it as a parametric or degree-of-freedom model; only the abstract was read.

## GeoSpelling's syntax

- GeoSpelling's concepts were adopted into ISO 17450 (see [The ISO GPS system and its concepts](gps-system-and-concepts.md)); a 2015 paper gives it a procedural syntax [Ballu et al. 2015](../../sources/f/formal-language-geospelling_ballu_2015.md):
  - function calls, conditions and loops write a specification operator unambiguously;
  - [association](../../glossary/s.md#substitute-feature) is written with constraints (such as staying outside the material) and objective functions;
  - it is illustrated on perpendicularity and other tolerances of a workpiece holder, by examples rather than a full grammar of ISO indications.
- Its input is a [skin model](../../glossary/s.md#skin-model), which can be any non-ideal surface such as a measured point set; its output is a characteristic value compared with a condition.

## Data models and ontologies

- A NIST EXPRESS-G model of datum systems is described on [Datums and datum systems](datums-and-datum-systems.md) [McCaleb 1999](../../sources/c/conceptual-data-model-datum-systems_mccaleb_1999.md).
- A 2017 paper writes the meaning of an ASME composite position tolerance on a pattern of holes in description logic [Qin et al. 2017](../../sources/c/composite-positional-tolerance-semantics-ontology_qin_2016.md):
  - structure as terminological axioms, constraints as SWRL rules, individuals as assertions, in OWL;
  - a reasoner checks consistency and infers implied relations;
  - SWRL reasoning is not decidable in general, so the authors restrict themselves to DL-safe rules.
- A 2021 paper proposes "tolerancing informatics" for automatic gathering, processing and sharing of tolerance information across the product life cycle [Schleich & Anwer 2021](../../sources/t/tolerancing-informatics_schleich_2020.md). Only the abstract was read.

## Proposed alternative languages

- Minimal-volume semantics (France, 1995): one association rule for every feature, the envelope surface outside the material and tangent to the real surface that encloses the least volume [Pairel 1995a](../../sources/n/new-semantics-standardized-tolerancing_pairel_1995.md).
  - The paper compares it numerically with least-squares and minimax fits; the values were not extracted.
  - Its starting point, that standard semantics inherit hand-gauge practice, is on [Size tolerances and the envelope question](size-tolerancing-and-envelope.md).
- A simpler formal model (France, 2013) redefines size, form, orientation and location tolerances [Leonard et al. 2013](../../sources/s/simpler-formal-tolerancing-model_leonard_2013.md):
  - the whole part is toleranced even where nothing is indicated;
  - deviations limited by different tolerances are independent;
  - every indication the language allows has a meaning on any surface. Only the abstract was read.
- EASY GPS (France, 2016), a 285-page working document, is a complete proposed language that keeps most ISO graphics but redefines them for model-based use [Anselmetti 2016](../../sources/e/easy-gps-new-tolerancing-standard_anselmetti_2016.md):
  - every geometric element of a specification (datums, zones, [annotation plane](../../glossary/a.md#annotation-plane), measurement points) is defined in the nominal [CAD model](../../glossary/c.md#cad-model), which is associated to the real part through the datum system;
  - each specification must be readable on its own, a strict [independency principle](../../glossary/i.md#independency-principle);
  - a count indicator replaces most uses of UF and CZ, and an inclination specification serves complex lines and surfaces;
  - new symbol families: association criteria, situation features named after kinematic joints, contact features, variable-distance datums, partial zones;
  - material requirements on complex surfaces are left open. The author states that drawings using its new functions are not ISO-conformant and recommends standard symbols until it is standardised.
- Multi-face features (Japan, 1994): JIS tolerances only primitives, so a feature made of several faces is represented as a parameterised form feature whose correct geometry varies with its size [Inui et al. 1994](../../sources/t/tolerancing-multi-face-features_inui_1994.md).
  - Position and orientation are a zone in which a correct-form instance must fit, measured from the datum; the method keeps independency and is aimed at tolerance models inside CAD.
- Coordinate-system semantics (Russia, 2023): every characteristic is stated in a part coordinate system made concrete by datums [Glukhov & Varepo 2023](../../sources/u/unified-reference-system-size-features-part1_glukhov_2023.md); see [Datums and datum systems](datums-and-datum-systems.md).
- Rank-order tolerance zones (USA, 2025) are on [Statistical and population tolerancing](statistical-tolerancing.md) [Shakarji et al. 2025](../../sources/m/median-lines-planes-coordinate-metrology_shakarji_2025.md).

## Gaps and open questions

- None of the proposed semantics is standardised.
- Several key papers (Requicha, Roy and Li, the 2013 model, tolerancing informatics) were read only through abstracts.
- The mathematics of Y14.5.1 was not read beyond catalogue text.

## See also

- [The ISO GPS system and its concepts](gps-system-and-concepts.md) — the operator model the ISO system adopted.
- [STEP application protocols](../cad-and-pmi-inputs/step-application-protocols.md) — how tolerances travel in STEP model files.
- [Fitting geometric elements](../../stages/fitting-geometric-elements.md) — the fitting criteria that association rules name.
- [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md) — tolerance assessment as optimisation.

## Sources

- [Anselmetti 2016](../../sources/e/easy-gps-new-tolerancing-standard_anselmetti_2016.md) — EASY GPS : nouvelle génération de norme de cotation adaptée à l'ère numérique
- [ASME Y14.5.1-2019](../../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md) — ASME Y14.5.1-2019 — Mathematical Definition of Dimensioning and Tolerancing Principles
- [Ballu et al. 2015](../../sources/f/formal-language-geospelling_ballu_2015.md) — Formal Language for GeoSpelling
- [Feng & Hopp 1991b](../../sources/r/review-tolerancing-theories-inspection-algorithms_feng_1991.md) — A Review of Current Geometric Tolerancing Theories and Inspection Data Analysis Algorithms
- [Frechette et al. 2013](../../sources/g/gdt-conformance-testing-strategy_frechette_2013.md) — Strategy for Testing Conformance to Geometric Dimensioning & Tolerancing Standards
- [Glukhov & Varepo 2023](../../sources/u/unified-reference-system-size-features-part1_glukhov_2023.md) — Единая система отсчета геометрических характеристик размерных элементов деталей
- [Inui et al. 1994](../../sources/t/tolerancing-multi-face-features_inui_1994.md) — 複数の面分からなる形体へ適用可能な幾何公差方式の提案
- [Leonard et al. 2013](../../sources/s/simpler-formal-tolerancing-model_leonard_2013.md) — A Simpler and More Formal Geometric Tolerancing Model
- [McCaleb 1999](../../sources/c/conceptual-data-model-datum-systems_mccaleb_1999.md) — A Conceptual Data Model of Datum Systems
- [Pairel 1995a](../../sources/n/new-semantics-standardized-tolerancing_pairel_1995.md) — Proposition d'une nouvelle sémantique pour le tolérancement normalisé — principe de son contrôle sur machine à mesurer tridimensionnelle / Proposition of a new semantics …
- [Qin et al. 2017](../../sources/c/composite-positional-tolerance-semantics-ontology_qin_2016.md) — Explicitly representing the semantics of composite positional tolerance for patterns of holes
- [Qin et al. 2018](../../sources/r/review-tolerance-information-representation-models_qin_2017.md) — A review of representation models of tolerance information
- [Requicha 1983](../../sources/t/theory-geometric-tolerancing_requicha_1983.md) — Toward a Theory of Geometric Tolerancing
- [Roy & Li 1998](../../sources/p/polyhedral-form-tolerances-representation_roy_1998.md) — Representation and interpretation of geometric tolerances for polyhedral objects — I. Form tolerances
- [Schleich & Anwer 2021](../../sources/t/tolerancing-informatics_schleich_2020.md) — Tolerancing Informatics: Towards Automatic Tolerancing Information Processing in Geometrical Variations Management
- [Shakarji et al. 2025](../../sources/m/median-lines-planes-coordinate-metrology_shakarji_2025.md) — Theory and Computation of Median Straight Lines and Planes in Coordinate Metrology

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L2 "Mathematical / formal semantics", "Representation of tolerance semantics"; language-sweep topic map (alternative semantics); open questions (proposed semantics)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02 (formal semantics cluster); § 3.7

<!-- referenced-by:start -->
## Referenced by

- [ASME Y14.5 and the American standards line](asme-y14-5-system.md)
- [Datums and datum systems](datums-and-datum-systems.md)
- [Digital maturity of the quality infrastructure and machine-readable standards](../digital-quality-infrastructure/digital-maturity-and-machine-readable-standards.md)
- [General tolerances](general-tolerances.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: O](../../glossary/o.md)
- [National dialects: Europe and the Americas](national-dialects-europe-and-americas.md)
- [National dialects: Japan, China and Korea](national-dialects-asia.md)
- [Semantic and presentation PMI](../cad-and-pmi-inputs/semantic-and-presentation-pmi.md)
- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md)
- [The ISO GPS system and its concepts](gps-system-and-concepts.md)
- [Tolerancing: GD&T and GPS](README.md)
<!-- referenced-by:end -->
