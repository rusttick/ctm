# P0-02 sources (L1)

### review-tolerancing-theories-inspection-algorithms_feng_1991
- cite: Feng, S.C.; Hopp, T.H. (1991). A Review of Current Geometric Tolerancing Theories and Inspection Data Analysis Algorithms. NISTIR 4509, NIST, Gaithersburg MD. doi:10.6028/NIST.IR.4509
- lang: en
- type: report
- tier: T2
- copyright: PD
- read-copy: https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir4509.pdf (publisher version)
- found: 2026-11-08 OpenAlex "Requicha theory geometric tolerancing"
- areas: P0-02, P1-12, P1-11
- summary: Early US government survey written after the late-1980s "CMM crisis" (methods divergence between CMM software packages and between inspectors' readings of ANSI Y14.5).
  Contrasts traditional plus/minus tolerancing with "modern" geometric tolerancing built on two principles: the MMC/envelope (Taylor) principle and the independence principle.
  States that ANSI Y14.5 rests on the MMC/envelope principle, and summarises early mathematical tolerance-zone theories (Requicha offset zones, Etesami, Hoffmann error models, Jayaraman–Srinivasan virtual boundaries).
  Second half reviews fitting criteria (L1, total least squares, minimax two- and one-sided, min circumscribed / max inscribed) and minimum-zone algorithms for straightness, flatness, circularity, cylindricity, cone.
- concepts: methods divergence; plus/minus tolerancing ambiguity; Taylor principle; independence principle; envelope; virtual boundary / virtual condition; offset-zone tolerance semantics; soft functional gauging; minimum zone; Chebyshev fit
- inputs/outputs: conceptual review; inputs are tolerance specifications and CMM point data; outputs are conformance decisions
- stated-limitations: written against ANSI Y14.5M-1982 and pre-1991 literature; predates Y14.5.1M-1994 and ISO GPS matrix
- follow-up: Requicha 1983 (tolerance zones as offsets); Jayaraman & Srinivasan 1989 virtual boundary requirements (IBM J. Res. Dev.); GIDEP alert 1988 on CMM software

### iso-gps-asme-same-functional-requirements_humienny_2021
- cite: Humienny, Z. (2021). Can ISO GPS and ASME Tolerancing Systems Define the Same Functional Requirements? Applied Sciences 11(17):8269. doi:10.3390/app11178269
- lang: en
- type: journal
- tier: T1
- copyright: BW (published under OL:CC-BY-4.0; the publisher site returned 403 to curl)
- read-copy: not read; summary from the OpenAlex abstract metadata
- found: 2026-11-08 OpenAlex "ASME Y14.5 ISO GPS comparison"
- areas: P0-02, P0-03
- summary: Asks whether a geometrical specification written in one system (ISO GPS) can be transformed into an equivalent one in the other (ASME Y14.5).
  Works through twelve cases: two size, three form, one orientation, four position (including MMR on a five-hole pattern), two surface profile (unequally disposed zone, dynamic profile).
  States that the obstacles are not only different symbols and defaults but identical-looking symbols with different meanings and contexts.
  Concludes (per abstract) that most ASME Y14.5 indications can be expressed in ISO when the tools added in ISO 1101:2017 are used.
- concepts: dialect mapping ISO↔ASME; default rules; Rule #1 vs independence; MMR on patterns; unequally disposed profile (UZ / U modifier); dynamic profile; ISO 1101:2017 new modifiers
- follow-up: humienny_2023 (measurand definitions); ISO 1101:2017; ASME Y14.5-2018

### iso-gps-asme-definitions-measurands_humienny_2023
- cite: Humienny, Z.; Zdrojewski, P. (2023). ISO GPS and ASME GDT standards – differences and similarities in definitions of measurands. Metrology and Measurement Systems 30(3). doi:10.24425/mms.2023.147954
- lang: en
- type: journal
- tier: T1
- copyright: BW (published open, DOAJ lists CC-BY-SA; journals.pan.pl serves a "verifying browser" page to curl)
- read-copy: not read; summary from the OpenAlex abstract metadata
- found: 2026-11-08 OpenAlex "ASME Y14.5 ISO GPS comparison"
- areas: P0-02, P0-06
- summary: Treats geometrical tolerances as measurands and compares how ISO GPS and ASME Y14.5 define them.
  Shows that the two systems often have different default rules and that some identical graphical indications are interpreted differently, while many arrangements are similar.
  Attributes a general tendency to the defaults: ISO's default independency principle versus ASME's Rule #1 (envelope) and default simultaneous requirement.
- concepts: measurand definition; default rules; independency principle (ISO 8015); Rule #1; simultaneous requirement (ASME) vs separate requirement (ISO default, SIM modifier)
- follow-up: humienny_2021; ISO 8015:2011; ASME Y14.5-2018 §§ on Rule #1 and simultaneous requirements

### tech-product-documentation-iso-gps-asme_tornincasa_2019
- cite: Tornincasa, S. (2019). Technical product documentation using ISO GPS – ASME GD&T standards. Textbook (Politecnico di Torino); 9-page excerpt (foreword, index, sample pages) deposited in PORTO@Iris, hdl:11583/2723827
- lang: en
- type: book
- tier: T2
- copyright: FR (excerpt); full book PW
- read-copy: https://iris.polito.it/bitstream/11583/2723827/1/BookGD_T.pdf (excerpt only)
- found: 2026-11-08 OpenAlex "ASME Y14.5 ISO GPS comparison"
- areas: P0-02
- summary: University-level textbook presenting ISO GPS rules with a running comparison to ASME Y14.5.
  Table of contents shows coverage of ISO 8015 fundamental principles (invocation, independency, default), general tolerances (ISO 2768, ISO 8062-3), envelope requirement vs ASME Rule #1, MMR/LMR/virtual condition, datums (ISO 5459: datum features, datum targets, size datums at MMR/LMR, customised DRF, contacting feature), form/orientation/location/profile/run-out, and non-rigid parts (ISO 10579).
  Sample pages contrast envelope verification by two-point plus perfect-form gauge, and the ISO (E) symbol vs ASME's independency symbol (I) as exception markers.
  The appendix is a tutorial for one commercial CAD product; that part is not used here (§ 4.3).
- concepts: invocation principle; independency principle; envelope requirement (E); Rule #1; independency symbol (I) in ASME; CZ combined zone; SZ separate zone; floating-fastener formula; free-state condition; ISO 10579-NR
- follow-up: full text (PW); ISO 8015, ISO 5459, ISO 10579

### formal-language-geospelling_ballu_2015
- cite: Ballu, A.; Mathieu, L.; Dantan, J.-Y. (2015). Formal Language for GeoSpelling. Journal of Computing and Information Science in Engineering 15(2):021002. doi:10.1115/1.4029216
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://hal.science/hal-01116055v1/file/LCFC_JCISE_2015_BALLU.pdf (AAM, HAL / SAM ENSAM)
- found: 2026-11-08 OpenAlex "GeoSpelling geometrical product specification"
- areas: P0-02, P1-12, P1-20
- summary: GeoSpelling is the French-origin model whose concepts were adopted into ISO 17450-1/-2 (skin model, specification and verification operators, operations, characteristics).
  A tolerance is defined as a condition on a characteristic evaluated on features obtained by operations applied to the skin model.
  Six operation classes are named: partition, extraction, filtration, collection, association, construction; features are ideal (with an invariance class and type) or non-ideal (portions of the skin model, median lines).
  Characteristics fall in five families (intrinsic; situation between ideal–ideal, ideal–limited, ideal–non-ideal, non-ideal–non-ideal), using min/max/mean/quadratic signed distances with a material-side sign convention.
  The paper's contribution is a procedural syntax (function calls, conditions, loops) to write specification operators unambiguously; it is illustrated on perpendicularity and other tolerances of a workpiece-holder case, written as association with constraints (e.g. outside-material) and objective functions.
- concepts: GeoSpelling; skin model (modèle de peau); specification operator; verification operator; ideal / non-ideal feature; invariance class; partition, extraction, filtration, collection, association, construction; intrinsic and situation characteristics; material distance; quadratic distance
- inputs/outputs: input is a skin model (any non-ideal surface representation, e.g. a measured point set); output is a characteristic value compared with a condition
- stated-limitations: GeoSpelling previously lacked a complete syntax; this paper proposes one, illustrated by examples rather than a complete grammar of all ISO indications
- follow-up: ISO 17450-1 annex B (characteristics); Anselmetti workpiece holder case [ref 10]; Mathieu & Ballu 2007 (model for coherent tolerancing process); Dantan et al. on ambiguities in standards [refs 1, 2]

### conceptual-data-model-datum-systems_mccaleb_1999
- cite: McCaleb, M.R. (1999). A Conceptual Data Model of Datum Systems. Journal of Research of NIST 104(4):349–400. doi:10.6028/jres.104.024
- lang: en
- type: journal
- tier: T1
- copyright: PD
- read-copy: https://doi.org/10.6028/jres.104.024 (publisher version)
- found: 2026-11-08 OpenAlex "datum reference frame standard semantics"
- areas: P0-02, P0-03
- summary: Defines a conceptual data model (EXPRESS-G) for datum systems, datums, datum features and datum targets and their relationships, with requirements taken from ASME Y14.5M, ISO 1101 and ISO 5459 of the 1990s.
  Compares it with the datum part of STEP Part 47 (ISO 10303-47, shape variation tolerances) and uses standard drawing examples as test cases for both models.
  Origin is a GD&T model built for STEP AP 210 (electronic assemblies), showing datum concepts applied to PCB/PCA products as well as mechanical parts.
- concepts: datum system / datum reference frame; datum; datum feature; datum feature simulator; datum target (point, line, area); common datum; precedence; material condition on datum references (MAXIMUM_MATERIAL_PRINCIPLE etc.); STEP Part 47
- inputs/outputs: GD&T drawing semantics → computer-sensible data model
- stated-limitations: scope limited to datum concepts; intended as a foundation for broader GD&T models
- follow-up: ISO 10303-47; STEP AP 210 GD&T model; ISO 5459:1981 (then current)

### median-lines-planes-coordinate-metrology_shakarji_2025
- cite: Shakarji, C.M.; Srinivasan, V.; Yin, K.; Qi, Q.; Morse, E. (2025). Theory and Computation of Median Straight Lines and Planes in Coordinate Metrology. NIST AMS 100-70. doi:10.6028/NIST.AMS.100-70
- lang: en
- type: report
- tier: T1
- copyright: PD (official NIST contribution, not subject to US copyright)
- read-copy: https://doi.org/10.6028/NIST.AMS.100-70 (publisher version)
- found: 2026-11-08 OpenAlex "Srinivasan computational metrology product geometry"
- areas: P0-02, P1-11, P1-12, P1-18
- summary: Defines median (L1-type, rank-order) straight lines and planes for point clouds via an optimisation formulation exploiting invariance/equivariance in Euclidean space, alongside the familiar least-squares (mean) elements.
  Shows the problems are solvable with free general-purpose solvers.
  Relevance here: the authors (active in ASME and ISO committees) propose quartile and percentile tolerance zones, i.e. rank-order statistics as a new kind of tolerance semantics, and a standardised way to treat outliers.
  Motivating cases include one-sided anomalies such as spurious points from optical scanning or X-ray CT artefacts, and AM protrusions.
- concepts: median line/plane; minimum absolute deviation; rank-order statistics; quartile tolerance zone; percentile tolerance zone; outlier handling; invariance/equivariance
- inputs/outputs: 2D/3D point cloud → median line/plane
- materials/conditions: CT and optical point clouds named as motivating cases
- stated-limitations: lines and planes only; extension to circles, spheres, cylinders, cones, tori left for future work; time-complexity study pending
- follow-up: ASME Y14.5-2018, ISO 1101:2017 references; Srinivasan/Shakarji on statistical tolerancing in Y14.5.1

### iso-1101-geometrical-tolerancing_iso_2017
- cite: ISO 1101:2017 Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and run-out (4th edition, status: current; adopted as EN ISO 1101:2017, DIN EN ISO 1101:2017-09, STN EN ISO 1101:2019)
- copyright: PW
- scope: Defines the symbol language for geometrical specifications on workpieces and the rules for interpreting it; the base document of ISO geometrical tolerancing.
  The preview's contents show: tolerance-zone defaults, variable-width zones, orientation of zones for derived features, cylindrical/spherical zones; the tolerance indicator (symbol, zone/feature/characteristic, datum sections); plane and feature indicators; adjacent indications (toleranced-feature identifiers, patterns); stacked indications; drawing defaults; all-around/all-over and restricted features; moveable assemblies; TEDs; restrictive specifications; projected tolerance; intersection planes, orientation planes, direction features, collection planes; per-characteristic definitions (straightness … total run-out) for integral and derived features; annexes on deprecated practices, explicit/implicit zone rules and filters.
  The introduction states that ISO 8015 fundamental rules and ISO 14253-1 default decision rules apply, that 3D-model attachment is covered by ISO 16792, and that detailed partitioning rules and the default filter are not yet defined in GPS standards.
  Terminology note: "axis"/"median plane" denote derived features of perfect form, "median line"/"median surface" derived features of imperfect form.
- governs: meaning of every form, orientation, location and run-out callout; the tolerance indicator grammar
- related: replaces ISO 1101:2012; national equivalents GB/T 1182-2018 (MOD), JIS B 0021 (older edition), GOST R 53442-2015 (ISO 1101:2012 based); US counterpart ASME Y14.5-2018 (not equivalent)
- source-of-info: https://normy.normoff.gov.sk/norma/125188/nahlad (STN preview, 16 pp.); https://www.din.de/de/mitwirken/normenausschuesse/natg/veroeffentlichungen/wdc-beuth:din21:258479779/toc-2748285/download (DIN table of contents)
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-5459-datums-datum-systems_iso_2024
- cite: ISO 5459:2024 Geometrical product specifications (GPS) — Geometrical tolerancing — Datums and datum systems (3rd edition, status: current; EN ISO 5459:2024; STN EN ISO 5459:2025)
- copyright: PW
- scope: Terminology, rules and methodology for indicating and understanding datums and datum systems; defines the specification operator for establishing a datum (the verification operator, physical or mathematical, is out of scope); MMR/LMR on datums are left to ISO 2692.
  Per the preview, the 2024 edition extends datums beyond planes, cylinders and spheres to all classes of surfaces (exhaustive surface classes in an annex, invariance classes), and adds: new symbols (single and moveable datum target indicators, restricted datum feature, situation-feature indication, datum coordinate system indicator), new modifiers [SV], [SF], [SFxx], a new clause on ISO default / special / drawing-default specification operators for datums, and new annexes on association for datums (normative), establishing a datum coordinate system from a datum system (normative), filter symbols and nesting index, orientation/location constraints in datum systems, and filtration of nominally planar datum features (normative).
- governs: datum establishment (association criteria, precedence, common datums, datum targets) for any GD&T evaluation that references datums
- related: replaces ISO 5459:2011; national counterparts GB/T 17851-2022 (flagged as adopted; ISO edition not verified), JIS B 0022 (edition not verified); ASME counterpart is Y14.5-2018 section on datum reference frames, with Y14.5.1-2019 math (constrained L2 default)
- source-of-info: https://normy.normoff.gov.sk/norma/139692/nahlad (STN preview, 13 pp.); API record https://normy.normoff.gov.sk/api/standard/?name=ISO%205459
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-8015-gps-fundamentals_iso_2011
- cite: ISO 8015:2011 Geometrical product specifications (GPS) — Fundamentals — Concepts, principles and rules (status: current; EN ISO 8015:2011; STN EN ISO 8015:2012)
- copyright: PW
- scope: Fundamental concepts, principles and rules that govern how every other ISO GPS standard is written, interpreted and applied, and how GPS specifications are verified.
  Secondary sources in this area name the invocation, independency and default principles (tornincasa_2019 contents) and treat the default independency principle as the key contrast with ASME Rule #1 (humienny_2023); the full list of principles was not visible in any free preview.
- governs: which rules apply by default when a drawing invokes ISO GPS; size–geometry independence; reference temperature; rigid-part assumption
- related: replaced ISO 8015:1985; DIN EN ISO 8015 / STN EN ISO 8015 (IDT); Chinese and Japanese counterparts (GB/T 4249, JIS B 0024) named in background literature, editions not verified
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%208015 (scope text); preview download failed (no PDF returned)
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-2692-mmr-lmr-rpr_iso_2021
- cite: ISO 2692:2021 Geometrical product specifications (GPS) — Geometrical tolerancing — Maximum material requirement (MMR), least material requirement (LMR) and reciprocity requirement (RPR) (status: current; EN ISO 2692:2021; STN EN ISO 2692:2021)
- copyright: PW
- scope: Defines MMR, LMR and RPR, applicable only to linear features of size of the cylinder or two-parallel-opposite-planes type; typical functions are assemblability (MMR) and minimum wall thickness (LMR).
  Changes from 2014 (per preview): direct indication of maximum/least material virtual size; use of SZ/CZ; use of SIM.
- governs: bonus/virtual-condition semantics (ISO view of MMC/LMC), datum-feature MMR/LMR
- related: replaces ISO 2692:2014; ASME counterparts are MMC/LMC modifiers and bonus tolerance in Y14.5; GB/T 16671 (national)
- source-of-info: https://normy.normoff.gov.sk/norma/133593/nahlad (STN preview, 13 pp.)
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-1660-profile-tolerancing_iso_2017
- cite: ISO 1660:2017 Geometrical product specifications (GPS) — Geometrical tolerancing — Profile tolerancing (status: current; EN ISO 1660:2017; STN EN ISO 1660:2017)
- copyright: PW
- scope: Rules for line-profile and surface-profile tolerancing (scope text not exposed by the API; title and ISO 1101 cross-references only).
  ISO 1101:2017 lists it as a normative reference; humienny_2021 discusses ISO's unequal zone (UZ) and the ASME unequally-disposed and dynamic profile tolerances against it.
- governs: profile of any line / surface, offset zones, UZ (unequal zone) and related modifiers
- related: replaces ISO 1660:1987 (Technical drawings — Dimensioning and tolerancing of profiles); ASME Y14.5-2018 profile section; ASME Y14.5.1-2019 profile math (rewritten)
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%201660
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-14405-1-linear-sizes_iso_2025
- cite: ISO 14405-1:2025 Geometrical product specifications (GPS) — Dimensional tolerancing — Part 1: Linear sizes (status: current; EN ISO 14405-1:2025; STN EN ISO 14405-1:2025)
- copyright: PW
- scope: Indication of linear sizes for cylinders, spheres and two parallel opposite planes (plus defined cases for circles as sections of cones and tori, and opposite lines in tube sections); defines the default specification operator and special operators, letting a drawing call for local or global sizes of several kinds, sizes in sections and on portions.
  Changes from 2016 (per preview): new syntax with indication areas and ordered specification elements; stacking of size specifications; k×/n× indication; removal of "/0" in favour of ACS; SCS needs a section identifier; "between" symbol for fixed restricted portions; separate specifications when upper and lower limits use different operators; "rank-order size" renamed "statistical size".
- governs: what "size" means for features of size (two-point vs least-squares vs minimum/maximum inscribed/circumscribed vs statistical sizes), i.e. the measurand behind every ± size callout
- related: replaces ISO 14405-1:2016; Chinese counterpart GB/T 38762.1 (not verified in this pass); JIS B 0420-1:2016 (see jis-b-0021-geometrical-tolerancing_jisc_1998); ASME Y14.5 uses Rule #1 and actual mating envelope instead; ASME Y14.5.1-2019 adds non-mandatory local size definitions
- source-of-info: https://normy.normoff.gov.sk/norma/141381/nahlad (STN preview, 13 pp.)
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-14405-2-dimensions-other-than-size_iso_2018
- cite: ISO 14405-2:2018 Geometrical product specifications (GPS) — Dimensional tolerancing — Part 2: Dimensions other than linear or angular sizes (status: current; EN ISO 14405-2:2019)
- copyright: PW
- scope: Explains the ambiguity created when ± tolerances (individual or general, e.g. ISO 2768-1, ISO 8062-3) are used to control things other than linear or angular size (steps, distances, radii, etc.), and shows geometrical specifications as the alternative.
- governs: interpretation (and ambiguity) of ± dimensions that are not sizes — common on legacy drawings
- related: replaces ISO 14405-2:2011; ISO 14405-1, ISO 14405-3, ISO 2538, ISO 3040, ISO 1101
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2014405-2
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-14405-3-angular-sizes_iso_2016
- cite: ISO 14405-3:2016 Geometrical product specifications (GPS) — Dimensional tolerancing — Part 3: Angular sizes (status: current; EN ISO 14405-3:2017)
- copyright: PW
- scope: Indication and default/special specification operators for angular sizes (scope text not exposed by the API; title and 14405-2 cross-reference).
- governs: meaning of angular ± tolerances (e.g. between associated lines/planes)
- related: ISO 14405-1, -2; ISO 3040 (cones)
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2014405-3
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-17450-1-model-specification-verification_iso_2011
- cite: ISO 17450-1:2011 Geometrical product specifications (GPS) — General concepts — Part 1: Model for geometrical specification and verification (status: current; EN ISO 17450-1:2011; STN EN ISO 17450-1:2012)
- copyright: PW
- scope: Fundamental model of ISO GPS: per formal-language-geospelling_ballu_2015, it carries the skin model (non-ideal surface model of the workpiece interface), ideal and non-ideal features, the feature operations (partition, extraction, filtration, association, collection, construction) and an annex listing characteristics; it is the source of the GeoSpelling concepts adopted by ISO/TC 213.
  The API record gives no scope text and the preview did not download; content statements here are second-hand.
- governs: vocabulary and operation model behind all GPS specification and verification operators
- related: replaces ISO/TS 17450-1:2005; GeoSpelling; ISO 17450-2, -3, -4; ISO 22432
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2017450-1
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-17450-2-tenets-operators-uncertainties_iso_2012
- cite: ISO 17450-2:2012 Geometrical product specifications (GPS) — General concepts — Part 2: Basic tenets, specifications, operators, uncertainties and ambiguities (status: current; EN ISO 17450-2:2012)
- copyright: PW
- scope: Defines the specification operator (ordered set of operations that states the meaning of a specification) and the verification operator (the operations actually performed), and the related uncertainty and ambiguity terms; per ballu_2015 and the ISO 5459:2024 scope, these operator concepts are used across GPS standards.
  No scope text in the API; preview did not download.
- governs: the link between a written specification and a measurement procedure; terms for specification/correlation/method uncertainty and ambiguity
- related: replaces ISO/TS 17450-2:2002; ISO 17450-1; ISO 14253-1; P0-06 uncertainty sources
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2017450-2
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-17450-3-toleranced-features_iso_2016
- cite: ISO 17450-3:2016 Geometrical product specifications (GPS) — General concepts — Part 3: Toleranced features (status: current; EN ISO 17450-3:2016)
- copyright: PW
- scope: Default definitions of the extracted features (integral or derived) that are the toleranced features of dimensional, geometrical and surface-texture specifications, and the default geometrical features used to define GPS characteristics; a fundamental GPS standard affecting all chain links.
- governs: what exactly is being toleranced on the real part (e.g. extracted median line definition)
- related: replaces ISO 14660-2:1999 (extracted median line/surface, local size definitions)
- source-of-info: https://normy.normoff.gov.sk/norma/123707/nahlad (STN preview)
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-17450-4-geometrical-characteristics_iso_2017
- cite: ISO 17450-4:2017 Geometrical product specifications (GPS) — Basic concepts — Part 4: Geometrical characteristics for quantifying GPS deviations (status: current; EN ISO 17450-4:2018)
- copyright: PW
- scope: General rules for quantifying GPS deviations of individual characteristics; distinguishes local and global deviations, where a characteristic built from local deviations uses a quantifying function to turn the set into one value (table of types in clause 4).
- governs: how a deviation field becomes the reported number (e.g. peak-to-valley vs other quantifying functions); the basis for non-default form parameters
- related: ISO 1101 (form tolerance definitions); ISO 12180/12181/12780/12781 (form parameters)
- source-of-info: https://normy.normoff.gov.sk/norma/126662/nahlad (STN preview)
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-14638-gps-matrix-model_iso_2015
- cite: ISO 14638:2015 Geometrical product specifications (GPS) — Matrix model (status: current; EN ISO 14638:2015)
- copyright: PW
- scope: Fundamental GPS standard that explains the GPS concept and gives the framework (matrix of geometrical properties × chain links A–G) that shows the scope of each GPS standard and how they relate; used by ISO/TC 213 to structure standards work.
  The introduction places GPS (ISO/TC 213) alongside Technical Product Documentation (ISO/TC 10) to form Technical Product Specifications.
- governs: classification of GPS standards (fundamental, general, complementary); chain links used in every GPS standard's "relation to the matrix" annex
- related: replaces ISO/TR 14638:1995 (GPS Masterplan)
- source-of-info: https://normy.normoff.gov.sk/norma/120994/nahlad (STN preview)
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-5458-pattern-combined-specification_iso_2018
- cite: ISO 5458:2018 Geometrical product specifications (GPS) — Geometrical tolerancing — Pattern and combined geometrical specification (status: current; EN ISO 5458:2018; STN EN ISO 5458:2023)
- copyright: PW
- scope (translated from the Slovak abstract): Supplementary rules to ISO 1101 for specifying sets of features and for combining individual specifications — position, symmetry, line and surface profile, and straightness/flatness where toleranced features are nominally coaxial/coplanar — when a set of tolerance zones is grouped with location or orientation constraints through the CZ, CZR or SIM modifiers.
  Excludes pattern specifications under MMR/LMR (ISO 2692) and common datums built from pattern features (ISO 5459).
- governs: pattern tolerancing; combined zone (CZ), combined zone rotational only (CZR), simultaneous requirement (SIM) — the ISO counterpart to ASME composite and simultaneous requirements
- related: replaces ISO 5458:1998 (positional tolerancing); ASME Y14.5 composite position/profile and simultaneous requirements
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%205458
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-22081-general-geometrical-size-specifications_iso_2021
- cite: ISO 22081:2021 Geometrical product specifications (GPS) — Geometrical tolerancing — General geometrical specifications and general size specifications (status: current; EN ISO 22081:2021)
- copyright: PW
- scope (translated from the Slovak abstract): Rules for defining and interpreting general geometrical and general size specifications as defined in ISO 8015:2011 clause 5.12; applies only to integral features (including features of size), not to derived features or integral lines; other kinds of dimensions (ISO 14405-2) are excluded, as are general specifications defined in other standards.
- governs: the "general tolerance" block on drawings (title-block default) in ISO GPS; successor approach to ISO 2768-2 general geometrical tolerances
- related: ISO 2768-1/-2 (older general tolerances); ISO 8015; ISO 8062-3 (castings)
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2022081
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-10579-non-rigid-parts_iso_2010
- cite: ISO 10579:2010 (+Cor 1:2011) Geometrical product specifications (GPS) — Dimensioning and tolerancing — Non-rigid parts (status: current; EN ISO 10579:2013)
- copyright: PW
- scope (translated from the Slovak abstract): Rules for dimensioning and tolerancing non-rigid parts where their condition during inspection of the drawn dimensions and tolerances must be constrained (restraint conditions, free state).
- governs: restrained vs free-state evaluation; NR indication; exception to the ISO 8015 rigid-workpiece default
- related: ASME Y14.5 free-state symbol (F) and restraint notes; tornincasa_2019 chapter 12
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2010579
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-22432-features-specification-verification_iso_2011
- cite: ISO 22432:2011 Geometrical product specifications (GPS) — Features utilized in specification and verification (status: current; EN ISO 22432:2011)
- copyright: PW
- scope: Vocabulary and classification of geometrical features (nominal, real, extracted, filtered, associated; integral vs derived; ideal vs non-ideal) used in GPS specification and verification; inferred from the title and ISO 1101:2017 Table 1 line-type scheme, no scope text available.
- governs: feature taxonomy used by all operator definitions
- related: ISO 14660-1:1999 (earlier feature vocabulary; succession not verified); ISO 17450-1
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2022432 (preview download failed)
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-25378-characteristics-conditions_iso_2011
- cite: ISO 25378:2011 Geometrical product specifications (GPS) — Characteristics and conditions — Definitions (status: current; EN ISO 25378:2011)
- copyright: PW
- scope: Definitions of GPS characteristics and conditions (title only; no scope text, preview failed); ballu_2015 describes the GeoSpelling characteristic families that feed this vocabulary.
- governs: formal definitions of characteristics (intrinsic, situation) and conditions (limits) applied to them
- related: ISO 17450-1 annex B; GeoSpelling
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2025378
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### iso-18391-population-specification_iso_2016
- cite: ISO 18391:2016 Geometrical product specifications (GPS) — Population specification (status: current; EN ISO 18391:2016)
- copyright: PW
- scope: Rules to set up and indicate population specifications — conditions on population characteristics computed from one characteristic value per workpiece across a population — as a complement to the individual (per-workpiece) specification; it states the statistical hypotheses on the population and does not prescribe a tolerancing method.
- governs: statistical tolerancing indications in ISO (counterpart to the ASME statistical tolerance symbol)
- related: ASME Y14.5 statistical tolerancing (ST); ISO 14405-1 statistical size
- source-of-info: https://normy.normoff.gov.sk/norma/124750/nahlad (STN preview)
- purchase: normy.normoff.gov.sk shop (STN EN ISO, English text) or ISO / any national body; price not shown by the API; checked 2026-11-08

### asme-y14-5-dimensioning-tolerancing_asme_2018
- cite: ASME Y14.5-2018 (R2024) Dimensioning and Tolerancing (status: current, stabilized maintenance)
- copyright: PW
- scope: Symbols, rules, definitions, requirements, defaults and recommended practices for GD&T on engineering drawings, digital model files and related documents.
  Per the publisher page, changes from Y14.5-2009: model views in many figures; more weight on profile for locating surfaces; reworked feature of size, datum references and degrees of freedom, composite position, surface boundary vs axis interpretation, profile, symbology and modifiers; form, orientation and profile split into separate sections.
  Dialect-level contrasts with ISO GPS reported by humienny_2021/2023 and tornincasa_2019: Rule #1 (envelope by default) vs ISO independency; simultaneous requirement by default; independency symbol (I) as the exception marker; different defaults behind some identical symbols.
- governs: the US (and many supply-chain) dialect of GD&T for every callout type; datum reference frames and degrees of freedom
- related: replaces Y14.5-2009 and Y14.5M-1994; math companion ASME Y14.5.1-2019; Y14.41 (digital product definition, P0-03); Y14.43 (gauging); Y14.8 (castings, forgings, moulded parts); ISO counterpart is the ISO GPS suite (1101, 5459, 2692, 1660, 5458, 8015, 14405-1)
- source-of-info: https://www.asme.org/codes-standards/find-codes-standards/y14-5-dimensioning-tolerancing
- purchase: ASME, PDF or print US$ 320–380 (three tiers shown), checked 2026-11-08

### asme-y14-5-1-mathematical-definition_asme_2019
- cite: ASME Y14.5.1-2019 Mathematical Definition of Dimensioning and Tolerancing Principles (status: current, stabilized maintenance; revision of Y14.5.1M-1994)
- copyright: PW
- scope: Mathematical definitions of GD&T consistent with ASME Y14.5 so that actual values can be computed; definitions apply to drawings, data-exchange formats and databases alike.
  Changes reported in public catalogue summaries (found via WebSearch, see log): actual value of profile changed from a two-value deviation-based definition to a single-value zone-based definition (profile section rewritten); a constrained L2 (least-squares with material-side constraint) datum definition adopted as default datum stabilisation for Y14.5-2018; two non-mandatory local-size definitions added; size definitions unchanged (sweeping-ball concept).
  The ASME catalogue page still describes scope against Y14.5M-1994 and a search snippet against Y14.5-2009; which Y14.5 edition it formally supports could not be confirmed from free material.
- governs: computable meaning of size, datums, form, orientation, position, profile, run-out in ASME; the reference point for ASME conformance algorithms
- related: replaces ASME Y14.5.1M-1994; ISO counterparts are the operator definitions in ISO 17450-2, ISO 5459 annex A (association for datums) and ISO 14405-1
- source-of-info: https://www.asme.org/codes-standards/find-codes-standards/y14-5-1-mathematical-definition-dimensioning-tolerancing-principles ; https://standards.globalspec.com/std/14320949/asme-y14-5-1 (search snippet only)
- purchase: ASME, PDF US$ 160–175, checked 2026-11-08

### gbt-1182-geometrical-tolerancing_sac_2018
- cite: GB/T 1182-2018 产品几何技术规范（GPS） 几何公差 形状、方向、位置和跳动公差标注 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and run-out (SAMR/SAC; published 2018-09-17, effective 2019-04-01; status: current; replaces GB/T 1182-2008)
- lang: zh
- copyright: PW (adopted-standard text; the official disclosure system withholds adopted ("采标") standard texts subject to international copyright)
- scope: Chinese recommended national standard adopting ISO 1101:2017; third-party catalogue pages and a search summary give the adoption degree as MOD (re-drafted with modifications); the official list only flags it as adopted (采).
  Same subject as ISO 1101: symbol language and interpretation rules for form, orientation, location and run-out.
  The official list also shows the rest of the Chinese GPS geometrical-tolerancing set, all flagged as adopted: GB/T 17851-2022 datums and datum systems (基准和基准体系); GB/T 16671-2018 MMR/LMR/RPR (最大实体要求、最小实体要求和可逆要求); GB/T 17852-2018 profile tolerancing (轮廓度公差标注); GB/T 13319-2020 pattern and combined geometrical specification (成组（要素）与组合几何规范); GB/T 45683-2025 general geometrical and size specifications (一般几何规范和一般尺寸规范); GB/T 39645-2020 proportions and dimensions of geometrical tolerancing symbols; GB/T 24734.10-2009 digital product definition — application of geometrical tolerances; GB/T 42124.1/.3 moulded parts.
  ISO counterparts by title (adoption degree not verified): ISO 5459, 2692, 1660, 5458, 22081, 7083, 16792, 8062.
- governs: GD&T meaning on drawings under the Chinese dialect (ISO-derived)
- related: ISO 1101:2017; GB/T 1958-2017 (verification)
- source-of-info: https://openstd.samr.gov.cn/bzgk/std/std_list?p.p2=几何公差 (official list, cached in data/P0-02-stn-api/openstd-gbt-jihegongcha.html); https://www.chinesestandard.net/PDF.aspx/GBT1182-2018 (third-party catalogue, MOD statement)
- purchase: national standard publishers / SAC; English translations sold by third parties; price not checked

### gbt-1958-geometrical-tolerance-verification_sac_2017
- cite: GB/T 1958-2017 产品几何技术规范（GPS） 几何公差 检测与验证 / Geometrical product specifications (GPS) — Geometrical tolerances — Detection and verification (SAMR/SAC; published 2017-11-01, effective 2018-05-01; status: current; replaces GB/T 1958-2004 形状和位置公差 检测规定)
- lang: zh
- copyright: BW (not an adopted standard, so the official disclosure system should offer the text for online reading; its detail page returned an empty body to curl)
- scope: Chinese national standard with no ISO counterpart: per the national standards library summary, it covers inspection conditions, inspection methods, error evaluation methods and measurement-uncertainty estimation for form, orientation, location and run-out, how to set up the detection-and-verification operator set, conformity rules, and worked verification plans with examples; applies to detecting and verifying geometrical errors of workpieces.
- governs: verification practice for geometrical tolerances in the Chinese dialect (the step ISO 1101 leaves to verification operators)
- related: GB/T 1182-2018; ISO 17450-2 verification operator; ISO 14253-1; a 2023 article in 工具技术 (Tool Engineering) 57(12):115–118 discusses its use in laboratory accreditation
- source-of-info: https://ndls.org.cn/standard/detail/ef8275d989064e33ed37b3f6db60ec2b (search summary; not opened); official list entry on openstd.samr.gov.cn
- purchase: free online reading expected on openstd.samr.gov.cn (human browser); print via Standards Press of China

### gost-r-2-308-explanatory-note_tk482_2022
- cite: TK 482 (Technical Committee for Standardisation 482) (2022/2023). Пояснительная записка к окончательной редакции национального стандарта ГОСТ Р «ЕСКД. Допуски формы и расположения поверхностей. Правила выполнения» / Explanatory note to the final draft of national standard GOST R "Unified system for design documentation (ESKD). Tolerances of form and location of surfaces. Rules of presentation". 3 pp.
- title-orig: Пояснительная записка к окончательной редакции национального стандарта ГОСТ Р «Единая система конструкторской документации. Допуски формы и расположения поверхностей. Правила выполнения»
- lang: ru
- type: report
- tier: T3
- copyright: FR
- read-copy: https://test.tk482.ru/sites/default/files/downloads/pz_gost_r_2.308_v3.pdf (committee document)
- found: 2026-11-08 WebSearch "ГОСТ Р 53442-2015 ... ISO 1101"
- areas: P0-02
- summary: Committee note explaining why a new Russian national ESKD standard on indicating geometrical tolerances (published as GOST R 2.308-2023 per catalogue listings) was drafted on the basis of interstate GOST 2.308-2011.
  States that the Russian system had two conflicting rule sets: the ESKD drawing-presentation standard GOST 2.308-2011 and the ISO 1101-based GOST R 53442-2015; the draft removes the contradictions, aligns terminology and datum indication with GOST R 53442-2015, GOST R 53089-2008, GOST R 53090-2008 and ISO 1101:2017 / ISO 5459:2011, and adds rules for 3D electronic models.
  Lists practices dropped as obsolete in ISO: implicit datum indication, orientation/location tolerances without a datum, common datum placed directly on a shared axis.
  Public consultation Sept–Nov 2022 drew 295 comments (152 accepted, 30 partly, 90 noted, 23 rejected).
  Applies to page-oriented drawings and 3D electronic models in mechanical and instrument engineering; GOST 2.308-2011 to be suspended in the Russian Federation after approval.
- concepts: допуски формы и расположения (tolerances of form and location — Soviet-era umbrella term); допуски ориентации, месторасположения и биения (orientation, location, run-out); база / комплект баз (datum / datum system); ЕСКД (ESKD); электронная модель изделия (electronic product model, GOST 2.052)
- follow-up: GOST R 53442-2015; GOST R 53089-2008 (datums), GOST R 53090-2008 (MMR/LMR/RPR); GOST 24642-81, 24643-81 (numerical values), 30893.2-2002 (general tolerances), 31254-2004 (geometrical elements terms); GOST 2.052-2021

### gost-r-53442-geometrical-tolerances_rst_2015
- cite: ГОСТ Р 53442-2015 Основные нормы взаимозаменяемости. Характеристики изделий геометрические. Установление геометрических допусков. Допуски формы, ориентации, месторасположения и биения / GOST R 53442-2015 Basic norms of interchangeability. Geometrical product specifications. Geometrical tolerancing. Tolerances of form, orientation, location and run-out (Rosstandart; in force from 2017-07-01 per a catalogue; status: current per catalogue, not verified)
- lang: ru
- copyright: PW
- scope: Russian national counterpart of ISO 1101; search-result catalogues state it is based on ISO 1101:2012 (the 2009 edition was based on ISO 1101:2004); adoption degree not verified.
  Russia runs two series in parallel: "Basic norms of interchangeability" (Основные нормы взаимозаменяемости, GPS-derived: GOST R 53442, 53089, 53090, GOST 30893, 31254) and ESKD drawing rules (GOST 2.308-2011, now GOST R 2.308-2023); see gost-r-2-308-explanatory-note_tk482_2022 on the conflicts between them.
  One catalogue snippet notes the envelope requirement (Taylor rule) marked with E for bearing seats.
- governs: GD&T meaning on Russian drawings (GPS-derived track)
- related: ISO 1101:2012; GOST R 53442-2009; GOST 2.308-2011; GOST R 2.308-2023; older Soviet GOST 24642-81 (terms and definitions of form and location deviations) and GOST 24643-81 (numerical values)
- source-of-info: https://cn.gostinfo.ru/catalog/Details/?id=4566327 (2009 edition record); https://www.normacs.info/ntds/2427 (search snippets only, not opened)
- purchase: Rosstandart / gostinfo; price not checked

### jis-b-0021-geometrical-tolerancing_jisc_1998
- cite: JIS B 0021:1998 製品の幾何特性仕様（GPS）—幾何公差表示方式—形状，姿勢，位置及び振れの公差表示方式 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerancing of form, orientation, location and run-out (JISC/JSA; last revised 1998-01-20; status: current per search snippet, later "confirmed" rather than revised per a JSA review document c. 2018)
- lang: ja
- copyright: PW
- scope: Japanese counterpart of ISO 1101; bibliographic data quoted by a search summary give it as IDT with an ISO 1101 draft of 1996 (pre-2004 ISO 1101 content).
  A JSA review document (not opened) reportedly planned to fold JIS B 0026 (non-rigid parts) into a future JIS B 0021 revision.
  JIS B 0420-1:2016 introduced the term サイズ公差 ("size tolerance", ISO 14405-1 based) for use together with geometrical tolerances; the older JIS B 0621:1984 defined geometrical deviations.
  The Japanese dialect therefore mixes a 1990s ISO 1101 basis with a 2010s ISO 14405-1 basis; edition-level mapping not verified.
- governs: GD&T meaning on Japanese drawings
- related: ISO 1101; JIS B 0022 (datums), JIS B 0023 (MMR), JIS B 0024 (fundamental principle, ISO 8015 based), JIS B 0419 (general geometrical tolerances, ISO 2768-2), JIS B 0420-1/-2/-3 (sizes), JIS B 0026 (non-rigid parts), JIS B 0621 (former definitions)
- source-of-info: WebSearch summary of JSA review PDFs https://webdesk.jsa.or.jp/pdf/jisnintei/chousashingi/JSA_1001_0017_02.pdf and an engineering-magazine article (not opened); JISC database and JSA previews were down for maintenance 2026-11-08
- purchase: JSA webdesk; price not checked

### tolerancing-managing-uncertainty_morse_2018
- cite: Morse, E.; Dantan, J.-Y.; Anwer, N.; Söderberg, R.; Moroni, G.; Qureshi, A.; Jiang, X.; Mathieu, L. (2018). Tolerancing: Managing uncertainty from conceptual design to final product. CIRP Annals 67(2):695–717. doi:10.1016/j.cirp.2018.05.009
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://hal.science/hal-01940533v1/document (submitted version, HAL)
- found: 2026-11-08 OpenAlex "Srinivasan standardizing specification verification exchange product geometry"
- areas: P0-02, P0-06, P1-12, P1-17
- summary: CIRP keynote review (about 300 references) of tolerancing across the product life cycle: uncertainty taxonomy, tolerance specification, analysis, synthesis/allocation, verification, and new challenges (AM, micro-structured geometry, perceived quality).
  History: Parker's 1938 positional tolerance zones; MMC principle (1940); US line MIL-STD-8 (1949) → ASA Y14.5 (1957) → USASI Y14.5 (1966) → ANSI Y14.5 (1973) → ANSI Y14.5M (1982) → ASME Y14.5M (1994) → ASME Y14.5 (2009); ISO line ISO/R 286 (1962), ISO/R 1101 (1969) → ISO/TC 213 GPS system built on operators (Mathieu & Ballu).
  Presents the GPS uncertainty taxonomy (in ISO, correlation uncertainty between function and specification; specification, method, implementation, measurement uncertainty), the GPS matrix (nine geometrical properties: size, distance, form, orientation, location, run-out, profile texture, areal texture, surface imperfections).
  Gives an ASME↔ISO terminology table (basic dimension ↔ TED; feature control frame ↔ tolerance frame; true position ↔ theoretically exact position; circularity ↔ roundness; reference ↔ auxiliary dimension; inner/outer boundary have no ISO term) and an interpretation-differences table: flatness on one vs one-or-two surfaces; orientation of axis/median plane applied to the mating-envelope (perfect-form) feature in ASME vs the extracted feature in ISO; MMC/LMC not allowed on concentricity/symmetry in ASME vs allowed in ISO; symmetry/concentricity on median points (ASME) vs extracted median line/surface (ISO); position only on features of size (ASME) vs also on planes (ISO); run-out zone always normal to profile (ASME) vs normal or not (ISO); profile zone extent to intersection points vs swept sphere/circle; composite tolerancing in ASME vs "two independent tolerances" in ISO.
  Note: tables reflect Y14.5-2009 and ISO standards current in 2018.
- concepts: GPS matrix, chain links; specification/verification operators; duality principle; correlation, specification, method, implementation, measurement uncertainty; TTRS; skin model; Srinivasan's axioms of manufacturing imprecision and measurement uncertainty; STEP AP242 PMI
- follow-up: Srinivasan computational metrology refs [280, 281]; ISO GPS matrix redesign ref [223]; Parker 1938 [230]; Mathieu & Ballu [208]; Dantan uncertainties [169]

### gdt-gpsv-paradigmas-comparado_iglesias_2026
- cite: Iglesias, M.; Cazzola Duarte, G. (2026). Estudio comparado de los paradigmas de GD&T y GPS&V [Comparative study of the GD&T and GPS&V paradigms]. Revista Iberoamericana de Ingeniería Mecánica 30(1):19–40. doi:10.5944/ribim.30.1.45672
- title-orig: Estudio comparado de los paradigmas de GD&T y GPS&V
- lang: es
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND
- read-copy: https://revistas.uned.es/index.php/RIBIM/article/download/45672/34400 (publisher version)
- found: 2026-11-08 OpenAlex "datum reference frame standard semantics"
- areas: P0-02
- summary: Qualitative comparison of the ASME Y14.5-2018 (GD&T) and ISO GPS&V (ISO 1101:2017 and related) philosophies, plus a worked example: an aluminium bracket dimensioned first per ASME on three 2D views, then per ISO 1101:2017 mostly on the 3D model, using an intersection-plane indicator for parallelism of extracted lines.
  Points made by the authors: ASME tends to attribute (functional-gauge) inspection and specifies perfect-geometry zones that gauges embody; ISO GPS leans to variables inspection with CMMs and explicit measurement uncertainty, and is described as mathematically based (operators); ASME's GD&T content sits in about 17 Y14 documents versus more than 100 ISO GPS standards, each narrow, with higher total purchase cost for ISO.
  Also retells the origin story (Parker, Royal Torpedo Factory, circular position zone giving 57 % more area than the equivalent square zone) and the 1996 creation of ISO/TC 213 to merge specification and verification.
- concepts: GD&T vs GPS&V; attribute vs variables inspection; functional gauge; intersection plane indicator (indicador de plano de intersección); TED / basic dimension (dimensión teóricamente exacta / dimensión básica); datum A/B/C and six degrees of freedom
- stated-limitations: comparison limited to the dimensioning systems; one example part
- follow-up: ASME Y14.43 (gauges) via a Brazilian 2018 work cited for Fig. 1; ISO 14638

### theory-geometric-tolerancing_requicha_1983
- cite: Requicha, A.A.G. (1983). Toward a Theory of Geometric Tolerancing. International Journal of Robotics Research 2(4):45–60. doi:10.1177/027836498300200403
- lang: en
- type: journal
- tier: T1
- copyright: PW
- read-copy: not read; summary from the OpenAlex abstract metadata and from review-tolerancing-theories-inspection-algorithms_feng_1991
- found: 2026-11-08 OpenAlex "Toward a theory of geometric tolerancing"
- areas: P0-02, P1-12, P1-20
- summary: Foundational proposal for a mathematical theory of tolerancing suitable for solid modellers.
  A tolerance specification is a set of geometric constraints on surface features (2D subsets of the object boundary); an object is in tolerance if each feature lies in its tolerance zone, a region built by offsetting (expanding/shrinking) the nominal boundary.
  Formalises and generalises drafting practice of the time; also discusses ambiguity of plus/minus tolerancing (per feng_1991).
- concepts: offset tolerance zone; surface feature; solid modelling (CSG/B-rep); tolerance as constraint on point sets
- follow-up: cited by about 390 works (OpenAlex); Requicha & Chan 1986 (representation of tolerances in solid modelling); Srinivasan & Jayaraman virtual boundaries

### simpler-formal-tolerancing-model_leonard_2013
- cite: Leonard, P.; Pairel, É.; Giordano, M. (2013). A Simpler and More Formal Geometric Tolerancing Model. Procedia CIRP 10:30–36 (12th CIRP Conference on Computer Aided Tolerancing). doi:10.1016/j.procir.2013.08.009
- lang: en
- type: conference
- tier: T2
- copyright: BW (published OL:CC-BY-NC-ND; sciencedirect.com returns 403 to curl)
- read-copy: not read; summary from the OpenAlex abstract metadata
- found: 2026-11-08 OpenAlex "geometric tolerancing review semantics"
- areas: P0-02
- summary: Proposes an alternative tolerancing model and graphical language with new definitions of size, form, orientation and location tolerances.
  Stated contrasts with ISO tolerancing: the whole part is toleranced even where nothing is indicated (general tolerances built into the model); deviations limited by different tolerances are independent of each other; every indication the language allows has a meaning on any surface.
  Illustrated on one simple mechanism.
- concepts: alternative (non-ISO, non-ASME) tolerancing language; completeness of specification; independence of tolerances; general tolerances
- follow-up: Pairel's earlier "fitting gauge" model (Annecy group)

### drf-composition-principle_wu_2016
- cite: Wu, Y.; Gu, Q. (2016). The Composition Principle of the Datum Reference Frame. Procedia CIRP 43:226–231 (14th CIRP CAT). doi:10.1016/j.procir.2016.02.154
- lang: en
- type: conference
- tier: T2
- copyright: BW (published OL:CC-BY-NC-ND; sciencedirect.com returns 403 to curl)
- read-copy: not read; summary from the OpenAlex abstract metadata
- found: 2026-11-08 OpenAlex "datum reference frame standard semantics"
- areas: P0-02, P1-12, P1-20
- summary: Decomposes a datum reference frame into three construction elements — a point, a line through it, a plane containing the line — and gives rules and algorithms to derive these automatically from datum features, then composition rules to build the DRF.
  The same construction elements are used to check datum validity and completeness of a datum system.
- concepts: DRF construction elements; datum system completeness; invariance / degrees of freedom; automation of datum establishment

### 3d-implicit-general-tolerances-din2769_steger_2025
- cite: Steger, W.; Lipp, C.; Engelke, T.; Paetzold-Byhain, K.; Robl, P.; Wegner, B. (2025). 3D-i-Allgemeintoleranzen: 3D-Modellierung mit impliziten Allgemeintoleranzen in Anlehnung an DIN ISO 2768-1/2 bzw. DIN 2769 zur Weiterentwicklung der ISO 22081 — Sachbericht (final report, WIPANO project, German federal funding codes 03TN0057A/B/C). TIB repository.
- title-orig: 3D-Modellierung mit impliziten Allgemeintoleranzen in Anlehnung an DIN ISO 2768-1/2, bzw. DIN 2769 zur Weiterentwicklung der ISO 22081
- lang: de
- type: report
- tier: T2
- copyright: FR
- read-copy: https://oa.tib.eu/renate/server/api/core/bitstreams/b44affec-ca4f-4aef-b23c-365b79af59a6/content (TIB open-access repository)
- found: 2026-11-08 WebSearch "DIN 2769 Allgemeintoleranzen ... ISO 22081"
- areas: P0-02, P0-03
- summary: Publicly funded project (industry + TU Dresden) that drafted a revision of the German national standard DIN 2769 on general tolerances for 3D-model-based specification; handed to DIN NA 152 at project end.
  Explains the state of general tolerancing: ISO 8015 general-specification principle (a general spec applies where no individual spec of the same type exists); ISO 22081 defines two kinds — a general geometrical specification given as surface profile on every surface (replacing ISO 2768-2's straightness, perpendicularity, run-out etc.) and a general size specification for linear and angular sizes of features of size (replacing ISO 2768-1's dependence on drawn dimensions) — but gives no numeric values.
  DIN 2769 carries the 2768-style class tables forward in GPS-conformant form; the authors judge that ISO 22081 + DIN 2769 do not yet fully replace the 2768 series, explaining industry reluctance.
  The draft adds tables of values, a procedure for setting the general surface-profile tolerance, a general position tolerance for derived features, and combination of individual and general specifications.
- concepts: Allgemeintoleranzen (general tolerances); allgemeine geometrische Spezifikation (general geometrical specification); allgemeine Größenmaßspezifikation (general size specification); Flächenprofiltoleranz (surface profile tolerance); implizite Tolerierung im 3D-Modell (implicit tolerancing in the 3D model); Größenmaßelement (feature of size)
- stated-limitations: report of a standards draft; final DIN 2769 revision status depends on the DIN process (a DIN 2769:2025-06 draft is listed by the DIN shop)
- follow-up: DIN 2769:2023; DIN EN ISO 22081:2022-10; DIN ISO 16792; dispute over whether ISO 22081 replaces ISO 2768-2 (see din-2769-general-tolerances_din_2023)

### din-2769-general-tolerances_din_2023
- cite: DIN 2769:2023 Geometrische Produktspezifikation (GPS) — Allgemeintoleranzen (German national standard; replaces DIN 2769:2021-12; draft revision E DIN 2769:2025-06 listed; status: current)
- lang: de
- copyright: PW
- scope: National supplement to DIN EN ISO 22081:2022-10 that supplies the tolerance classes and values ISO 22081 leaves open (ISO 22081 clause 4.3 allows reference to values in other documents); stated by DIN to be independent of technology and material, unlike DIN ISO 2768.
  Status of ISO 2768-2: ISO 22081:2021 front matter says it replaces ISO 2768-2:1989 and CEN adopted that note; a DIN notice (via search summary) disputes that the replacement was intended or technically possible, so undated references to ISO 2768-2 may be read as references to ISO 22081. The Slovak national catalogue lists EN 22768-2 (ISO 2768-2) as no longer valid while EN 22768-1 (ISO 2768-1:1989) remains valid.
- governs: default (title-block) tolerances on German drawings and 3D models — the values that apply to every untoleranced CT-measurable surface
- related: ISO 2768-1:1989, ISO 2768-2:1989 (EN 22768-1/-2); ISO 22081:2021; ISO 8062-3:2023 (castings); GOST 30893.2-2002 (general form and location tolerances, named in gost-r-2-308-explanatory-note_tk482_2022); Chinese (GB/T 1804) and Japanese (JIS B 0405, B 0419) counterparts named from background knowledge, not verified
- source-of-info: https://www.dinmedia.de/de/norm/din-2769/364625893 ; https://www.din.de/de/mitwirken/normenausschuesse/natg/veroeffentlichungen/wdc-beuth:din21:364625893/toc-3416574/download (TOC); https://normy.normoff.gov.sk/api/standard/?name=EN%2022768
- purchase: DIN Media; price not checked

### gps-design-inspection-integration-category_lu_2011
- cite: Lu, W. (2011). Modelling the Integration between the Design and Inspection Process of Geometrical Specifications for Digital Manufacturing. Doctoral thesis, University of Huddersfield. https://eprints.hud.ac.uk/id/eprint/14054/
- lang: en
- type: thesis-phd
- tier: T2
- copyright: FR (repository terms: free access; copies may be reproduced for personal research/study, educational or not-for-profit purposes with credit — a reproduction permission, no extra restriction on use of ideas noted)
- read-copy: https://eprints.hud.ac.uk/id/eprint/14054/1/wlufinalthesis.pdf (thesis repository)
- found: 2026-11-08 OpenAlex "GeoSpelling geometrical product specification"
- areas: P0-02, P1-20
- summary: Treats GPS geometrical tolerancing (form, orientation, location) as an information-integration problem between specification and verification, since GPS operators/operations are mathematically rigorous but intricately related.
  Builds a categorical data model (category theory: objects, morphisms, pullbacks for refined relations, functors for queries and query closure) that holds all elements of a tolerance's design and inspection process.
  Adds knowledge rules for choosing geometrical requirements, tolerance types, datums and DRFs, and for refining specifications; a prototype drawing-indication host was built on a commercial CAD platform (fact only).
- concepts: next-generation GPS; category theory data model; pullback; functor; specification–verification integration; knowledge rules for tolerance type and datum selection; compliance uncertainty
- follow-up: Lu et al. 2010 Meas. Sci. Technol. 21:115107 (cylindricity, category theory); Lu et al. 2008 Meas. Sci. Technol. 19:105103 (compliance uncertainty of diameter); Qi et al. categorical models (Huddersfield group)

### review-tolerance-information-representation-models_qin_2017
- cite: Qin, Y.; Qi, Q.; Lu, W.; Liu, X.; Scott, P.J.; Jiang, X. (2018). A review of representation models of tolerance information. Int. J. Adv. Manuf. Technol. 95(5-8):2193–2206. doi:10.1007/s00170-017-1352-4
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s00170-017-1352-4.pdf (publisher version)
- found: 2026-11-09 snowball, seed "Open leads" (cited by lu_2011 group; OpenAlex DOI lookup)
- areas: P0-02, P0-03, P1-20
- summary: Separates two layers that a computer needs: interpretation models (mathematical meaning of a callout) and representation models (data structures that carry that meaning).
  Lists interpretation models (offset zone, parametric, vector-equation, variational surface, kinematic, generalised interval, degree-of-freedom, T-map) and reviews ten representation models: EXPRESS (STEP), surface graph, representational primitives, TTRS, UML, XML, category theory, GeoSpelling, relationship model and ontology (OWL/description logic).
  Compares them against a three-level list of desired capabilities (primary: geometry conforming to standards, unambiguous syntax; intermediate: human- and computer-readable, explicit semantics, reusable, computer-interpretable; advanced: design requirements, reasoning/conformance checking, self-update).
  States that only EXPRESS is standardised, and that the STEP AP203/AP214 EXPRESS models carry tolerance syntax but not explicit semantics.
- concepts: interpretation model vs representation model vs presentation model; EXPRESS; TTRS; GeoSpelling; category theory; OWL/SWRL ontology; computer-aided tolerancing (CAT)
- inputs/outputs: review; inputs are tolerance callouts per ISO 1101 / ASME Y14.5; outputs are a comparison table of model capabilities
- stated-limitations: covers models published up to 2017; comparison is qualitative
- follow-up: Roy & Li 1998/1999 polyhedral tolerances (doi:10.1016/S0010-4485(97)00088-2); Wang 2008 generalised intervals (doi:10.1115/1.2936900); Barbau et al. OntoSTEP; Sarigecili thesis (EXPRESS→OWL); Desrochers & Rivière 1997 matrix (doi:10.1007/BF01350821)

### composite-positional-tolerance-semantics-ontology_qin_2016
- cite: Qin, Y.; Lu, W.; Qi, Q.; Li, T.; Huang, M.; Scott, P.J.; Jiang, X. (2017). Explicitly representing the semantics of composite positional tolerance for patterns of holes. Int. J. Adv. Manuf. Technol. 90(5-8):2121–2137. doi:10.1007/s00170-016-9457-8
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s00170-016-9457-8.pdf (publisher version)
- found: 2026-11-09 snowball, seed "Open leads"
- areas: P0-02, P0-03
- summary: Uses the ASME Y14.5-2009 composite positional tolerance on a pattern of holes as a worked example of writing tolerance semantics in description logic.
  Spells out the two tiers of a composite frame: the pattern-locating tolerance zone framework (PLTZF, upper segment, located to the datums) and the feature-relating tolerance zone framework (FRTZF, lower segment, orientation/spacing only), with each hole's axis required to lie in the intersection of both zones; MMC on holes and on a size datum feature are included.
  Structure knowledge is written as DL terminological axioms, constraints as Horn rules (SWRL), individuals as assertional axioms; the ontology supports consistency checking and inference of implied relations.
- concepts: composite positional tolerance (CPT); pattern of holes (POH); PLTZF; FRTZF; datum precedence in the lower segment; description logic; OWL; SWRL; semantic interoperability
- inputs/outputs: input is a CPT callout and its pattern geometry; output is an OWL ontology instance whose reasoner checks consistency
- stated-limitations: reasoning with SWRL rules is not decidable in general (the authors restrict to DL-safe rules); example limited to one CPT form
- follow-up: ISO 5458:2018 CZ/SZ equivalent of composite frames (iso-5458 entry); humienny_2021 (composite vs ISO pattern mapping)

### geometric-tolerance-information-intelligent-manufacturing_lemu_2014
- cite: Lemu, H.G. (2014). Current status and challenges of using geometric tolerance information in intelligent manufacturing systems. Advances in Manufacturing 2(1):13–21. doi:10.1007/s40436-014-0056-3
- lang: en
- type: journal
- tier: T1
- copyright: FR (free on the publisher site; no licence stated in the metadata)
- read-copy: https://link.springer.com/content/pdf/10.1007/s40436-014-0056-3.pdf (publisher version)
- found: 2026-11-09 snowball, seed "Open leads"
- areas: P0-02
- summary: Position paper on how geometric tolerance information travels from drawing to shop floor and CMM.
  Gives a small terminology table ASME Y14.5M-2009 vs ISO 1101:2004 (basic dimension / TED, feature control frame / tolerance frame, variation / deviation, true position / theoretically exact position, reference / auxiliary dimension) and a table of ASME-only symbols at the time (all around, all over, AVG, CR, between, tangent plane, statistical tolerance).
  Cites an estimate of about 90 % symbol/concept similarity between the two systems, and shows former ISO 1101:1983 indication practices dropped in ISO 1101:2004 (e.g. datum triangle on a common axis).
  States that ASME rests on the envelope (MMC) principle and ISO on both envelope and independency, and that CMM result interpretation still depends on inspector competence.
- concepts: dialect terminology mapping; deprecated ISO 1101:1983 practices; tolerance zone forms; envelope vs independency
- stated-limitations: uses ISO 1101:2004 and ASME Y14.5-2009 (both superseded); qualitative
- follow-up: ref [14] (source of the 90 % similarity estimate) not chased; Zhao, Pasupathy & Wilhelm 2006 Comput. Ind. 57:319 (tolerance information in measurement processes)

### drf-computational-methods-comparison_berez_2026
- cite: Berez, J. (2026). Comparison of computational methods for establishing datum reference frames. Procedia CIRP 145:287–292. doi:10.1016/j.procir.2026.08.002
- lang: en
- type: conference
- tier: T2
- copyright: BW (published under OL:CC-BY-NC-ND; sciencedirect.com returned 403 to curl)
- read-copy: not read; summary from the OpenAlex abstract metadata
- found: 2026-11-09 snowball, seed "Open leads"
- areas: P0-02, P1-12
- summary: Notes that ASME Y14 and ISO/TC 213 describe datum reference frames differently, and that computational methods can diverge from specification intent.
  Case study: a DRF from three nominally orthogonal planar datum features, each datum fitted with unconstrained L2, constrained L2 and constrained L1 criteria.
  Reports (per abstract) that the choice of fitting approach shifts feature positions by amounts on the order of the datum features' form error.
- concepts: datum reference frame; unconstrained L2 (least squares) vs constrained L2 (tangent, material-side) vs constrained L1 datum fitting; ASME vs ISO datum establishment
- reported-results: position differences of the order of datum form error (per abstract; no numbers in the abstract)
- follow-up: its 8 references (OpenAlex W7172495358); asme-y14-5-1 (constrained L2 default); iso-5459 annex on association

### tolerancing-informatics_schleich_2020
- cite: Schleich, B.; Anwer, N. (2021). Tolerancing Informatics: Towards Automatic Tolerancing Information Processing in Geometrical Variations Management. Applied Sciences 11(1):198. doi:10.3390/app11010198
- lang: en
- type: journal
- tier: T1
- copyright: BW (published under OL:CC-BY-4.0; mdpi.com returned 403 to curl; no HAL copy found)
- read-copy: not read; summary from the OpenAlex abstract metadata
- found: 2026-11-09 snowball, seed "Open leads"
- areas: P0-02, P0-03
- summary: Proposes the term "tolerancing informatics" for automatic gathering, processing and sharing of tolerancing information across the product life cycle (industry 4.0, digital twins).
  Structures existing workflows for processing tolerance specifications and lists research challenges (per abstract).
- concepts: tolerancing informatics; geometrical variations management; automatic tolerance information processing; digital twin
- follow-up: its 36 references (OpenAlex W3117891171)

### polyhedral-form-tolerances-representation_roy_1998
- cite: Roy, U.; Li, B. (1998). Representation and interpretation of geometric tolerances for polyhedral objects — I. Form tolerances. Computer-Aided Design 30(2):151–161. doi:10.1016/S0010-4485(97)00088-2 (part II: size, orientation and position tolerances, CAD 31(4):273–285, 1999)
- lang: en
- type: journal
- tier: T1
- copyright: BW (Elsevier open archive under OL:CC-BY-NC-ND; sciencedirect.com returned 403 to curl)
- read-copy: not read; summary from the OpenAlex abstract metadata
- found: 2026-11-09 snowball, backward from review-tolerance-information-representation-models_qin_2017 (ref 16)
- areas: P0-02, P1-12
- summary: Defines form tolerance zones for planar (polyhedral) faces by algebraic constraints on the parameters of variant faces, so that allowed variations become a parameter domain; the variant boundary surfaces simulate form variation with planes for tolerance analysis (per abstract).
  Listed in qin_2017 as a "degree of freedom" / parametric interpretation model.
- concepts: variational (parametric) tolerance zone; algebraic constraints on face parameters; degrees of freedom of a planar feature
- follow-up: part II doi:10.1016/S0010-4485(98)00088-X (not looked up)
