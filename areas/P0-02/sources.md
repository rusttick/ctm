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
- cite: Humienny, Z.; Zdrojewski, P. (2023). ISO GPS and ASME GD&T standards – differences and similarities in definitions of measurands. Metrology and Measurement Systems 30(4):791–808. doi:10.24425/mms.2023.147954
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND-4.0 (licence printed on the article; correction 2026-11-09 of the seed's BW/CC-BY-SA note)
- read-copy: https://www.czasopisma.pan.pl//Content/130314/art12_int_popr.pdf (publisher version via the czasopisma.pan.pl host, which served the PDF to curl on 2026-11-09)
- found: 2026-11-08 OpenAlex "ASME Y14.5 ISO GPS comparison"
- areas: P0-02, P0-06
- summary: Treats geometrical tolerances as measurands and compares how ISO GPS and ASME Y14.5 define them.
  Shows that the two systems often have different default rules and that some identical graphical indications are interpreted differently, while many arrangements are similar.
  Attributes a general tendency to the defaults: ISO's default independency principle versus ASME's Rule #1 (envelope) and default simultaneous requirement.
- concepts: measurand definition; default rules; independency principle (ISO 8015); Rule #1; simultaneous requirement (ASME) vs separate requirement (ISO default, SIM modifier)
- details-read 2026-11-09 (full text): case-by-case differences, ISO 1101/5458/14405/2692 vs ASME Y14.5-2018:
  position — ASME treats repeated features with the same datums and modifiers as a pattern checked simultaneously (SEP REQT to release), ISO treats them independently unless CZ or SIM is added; ISO 5458:2018 requires SZ/CZ/CZR whenever position applies to several features with an unlocked degree of freedom, while ISO 1101:2017 makes SZ optional (an inconsistency the authors note); common datum written A-A in ISO vs a single letter in ASME;
  coplanar surfaces — ASME profile on surfaces drawn in one plane treats them as one plane, ISO needs CZ;
  surface profile — ISO zone is the envelope of spheres centred on the theoretically exact surface (rounded at sharp edges), ASME zone is an offset of the true profile (sharp edges kept); ISO UZ with signed offset vs ASME unequally disposed modifier;
  envelope — ISO applies (E) only when indicated; reproducing ASME Rule #1 in ISO needs GN (minimum circumscribed) plus LS (spherical local size) per ISO 14405-1; identical-looking ± size callouts mean two-point size in ISO; a straightness tolerance on the axis cancels Rule #1 in ASME;
  roundness — ASME B89.3.1 defaults (minimum radial separation, 50 UPR filter, 0.25 mm tip) vs ISO default minimum-zone reference with no default filter or tip, which ISO 1101 lets the designer state (e.g. CB 0,25-, G50-);
  perpendicularity of a pin — ISO default toleranced feature is the extracted median line (ISO 17450-3), ASME the axis of the circumscribed cylinder; ISO needs the minimum-circumscribed modifier to match;
  composite position frames — used in ISO 5458:1988 but no longer defined in ISO GPS; equivalent control via CZ/SZ and stacked indications.
  Cites a survey (ref 18) of standards used on drawings in US, multinational and Polish companies.
- concepts (added): CZ, SZ, CZR, SIM, SEP REQT, A-A common datum, GN, LS, CB, G50-, MRS, UPR, extracted median line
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

- update 2026-11-09 (snowball, edition mapping): edition chain per the STN catalogue: ISO 1101:1983 (national predecessors here STN 01 4401:1981, STN 01 3137:1981) → ISO 1101:2004 (EN ISO 1101:2005) → ISO 1101:2012 + Cor 1:2013 → ISO 1101:2017. The 2017 foreword lists as main changes vs 2012: filtering of the toleranced feature (with a line type for its illustration); tolerancing of associated features; form characteristics specified via reference-feature association and parameter; constraints on the tolerance zone; clarified all-around / all-over rules; zone direction must now be indicated for roundness on revolute surfaces other than cylinders and spheres (e.g. cones); the from–to symbol retired in favour of the between symbol. Previews of withdrawn editions (/norma/118116, /norma/101571) returned 404.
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
- update 2026-11-09 (snowball): the ASME product page lists the edition as Y14.5-2018 (R2024), reaffirmed and on stabilized maintenance, replacing Y14.5-2009; it names as 2018 changes model views in many figures, more emphasis on profile for locating surfaces, revised feature-of-size concept, datum references and degrees of freedom, composite position, surface boundary vs axis interpretation, profile, symbols and modifiers, and separate sections for profile, orientation and form (source: https://www.asme.org/products/codes-standards/y145-1994-dimensioning-and-tolerancing via WebFetch).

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
- update 2026-11-10 (language sweep): edition chain per third-party catalogues (codeofchina.com, chinesestandard.net): GB 1182-1980 and GB 1183-1980 (形状和位置公差 symbols and indication on drawings; definitions) → GB/T 1182-1996 形状和位置公差 通则、定义、符号和图样表示法 (in force 1997-07-01; short form 形位公差 "form-and-position tolerance") → GB/T 1182-2008 产品几何技术规范（GPS） 几何公差 形状、方向、位置和跳动公差标注 (issued 2008-03-05, in force 2008-08-01; Chinese term changed to 几何公差 "geometrical tolerance"; contents follow the ISO 1101:2004 structure incl. annex A former practices, normative annex B assessment of geometrical tolerances, annex C GPS matrix) → GB/T 1182-2018 (replaced 2008 edition 2019-04-01). The 1996→2008 change list itself was not visible.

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

### iso-21920-1-surface-texture-indication_iso_2021
- cite: ISO 21920-1:2021 Geometrical product specifications (GPS) — Surface texture: Profile — Part 1: Indication of surface texture (1st edition, status: current; EN ISO 21920-1:2022; STN EN ISO 21920-1:2024 Slovak translation replacing the 2022 English adoption)
- copyright: PW
- scope: Rules for indicating profile surface texture requirements in technical product documentation with graphical symbols; population (batch) specifications are left to ISO 18391.
  Per the preview's contents: three tolerance acceptance rules (maximum-tolerance rule, now the default; 16 % rule; median rule) with a normative checking procedure for the 16 % rule; mandatory vs optional specification elements; minimal vs complete indications (R-, P-, W-parameters referred to evaluation length or section length); control elements in the symbol: tolerance type, S-filter type and nesting index, L-filter type and nesting index, evaluation length, section length and number of sections, F-operator association method and nesting index, extraction method, OR(n) further requirements, manufacturing process, lay and its direction, profile direction, set-up class Scn; placement on drawings; simplified indications, general (default) texture tolerances, restrictive specification, bilateral tolerances, several process stages; annexes on filter symbols, association symbols, unambiguous-specification indications, and changes from earlier documents.
  The foreword states it cancels and replaces ISO 1302:2002 (technically revised: new specification elements; maximum-tolerance rule becomes the default).
- governs: meaning of profile roughness/waviness/primary-profile callouts on drawings and models
- related: replaces ISO 1302:2002 (which replaced ISO 1302:1992, itself following national rules such as STN 01 3144:1980); companions ISO 21920-2:2021 (terms and parameters; replaces ISO 4287, ISO 13565-2/-3, ISO 12085) and ISO 21920-3:2021 (specification operators; replaces ISO 4288); areal counterpart ISO 25178-1; population specs ISO 18391
- source-of-info: https://normy.normoff.gov.sk/norma/137941/nahlad (STN preview, Slovak, 9 pp.); API records for ISO 21920 and ISO 1302
- purchase: normy.normoff.gov.sk shop or ISO / any national body; price not shown; checked 2026-11-09

### iso-21920-3-profile-specification-operators_iso_2021
- cite: ISO 21920-3:2021 Geometrical product specifications (GPS) — Surface texture: Profile — Part 3: Specification operators (1st edition, status: current; EN ISO 21920-3:2022, STN EN ISO 21920-3:2022)
- copyright: PW
- scope: The complete specification operator for profile surface texture: which default settings (filters, nesting indices, lengths, number of sections) apply when the callout does not state them.
  Per the preview's contents: general defaults; defaults keyed to the Nic or Scn indication; defaults for Ra, Rq, Rz, Rp, Rv, Rzx, Rt depending on whether an upper, a lower or bilateral limits are given; defaults for Pt; default attribute values for height, spatial, material-ratio, volume and feature parameters of ISO 21920-2; default units.
- governs: how an incomplete roughness callout is completed into an unambiguous measurand
- related: supersedes ISO 4288:1996 (EN ISO 4288:1997); companions ISO 21920-1/-2
- source-of-info: https://normy.normoff.gov.sk/norma/134735/nahlad (STN preview, English text, 11 pp.)
- purchase: as above; checked 2026-11-09

### iso-25178-1-areal-surface-texture-indication_iso_2016
- cite: ISO 25178-1:2016 Geometrical product specifications (GPS) — Surface texture: Areal — Part 1: Indication of surface texture (1st edition, status: current per STN; EN ISO 25178-1:2016)
- copyright: PW
- scope: Rules for indicating areal (3D) surface texture requirements in technical product documentation (drawings, specifications, contracts, reports) with graphical symbols.
  Per the preview's contents: the areal graphical symbol and positions of requirements; tolerance and parameter definition; manufacturing method, lay, machining allowance; orientation of the evaluation area; coordinate system; digital product definition data (ISO 16792); annexes on unambiguous specifications, examples, intersection planes, ISO special specification elements, GPS matrix.
  Normative references are ISO 1101:2012, ISO 1302:2002, ISO 14406, ISO 16792, ISO 25178-2:2012, ISO 25178-3:2012.
  The foreword lists the other parts of the series, including part 72 (XML file format x3p) and parts 6, 70, 71, 601 (instruments and measurement standards).
- governs: meaning of areal texture callouts (S- and V-parameters, S-F and S-L surfaces)
- related: ISO 25178-2:2021 (terms and areal parameters; replaces the 2012 edition); ISO 25178-3 (specification operators); profile counterpart ISO 21920-1; ISO 25178-72 x3p format overlaps P0-04
- source-of-info: https://normy.normoff.gov.sk/norma/123559/nahlad (STN preview, English text, 11 pp.)
- purchase: as above; checked 2026-11-09

### iso-8062-3-castings-general-tolerances_iso_2023
- cite: ISO 8062-3:2023 Geometrical product specifications (GPS) — Dimensional and geometrical tolerances for moulded parts — Part 3: General dimensional and geometrical tolerances and machining allowances for castings using ± tolerances for indicated dimensions (2nd edition, status: current; EN ISO 8062-3:2023; STN EN ISO 8062-3:2024 Slovak translation)
- copyright: PW
- scope: General dimensional and geometrical tolerances and machining-allowance grades for castings of all cast metals and alloys, by any casting process, as delivered to the purchaser per ISO/TS 8062-2; covers general tolerances called up in or near the title block and individual indications; does not apply to 3D CAD models used without indicated dimensions.
  The introduction calls it a complementary process-specific tolerance standard (ISO 14638 category), touching chain links A and B for size and A–C for distance, and states it is not fully consistent with ISO GPS rules.
  Changes listed for the 2023 edition: title and scope now say "± tolerances for indicated dimensions"; definitions of draft and external/internal draft values added; new clauses 4–5 with tables 2–6; casting tolerance grade DCTG 16 replaced by DCTG 15wt to clarify the wall-thickness concept; nominal size used in the straightness, flatness, roundness, parallelism, perpendicularity, symmetry and coaxiality tables (8–11) changed; clause on rejection clarified; Cor 1:2009 note added to table A.3; annex E examples revised.
  Normative references: ISO 129-1, ISO 1101, ISO 1302, ISO 5459, ISO 8062-1, ISO 10135, ISO 10579.
- governs: default (general) tolerances and machining allowances on cast parts; relevant to FAI of castings where the drawing invokes ISO 8062-3 grades (DCTG, GCTG, RMAG)
- related: replaces ISO 8062-3:2007 + Cor 1:2009 (which replaced national rules such as STN 01 4470:1972); ISO 8062-1:2007 (vocabulary for moulded parts); ISO/TS 8062-2 (rules); ISO 10135 (drawing indications for moulded parts); prepared with CEN/TC 190 Foundry technology
- source-of-info: https://normy.normoff.gov.sk/norma/138046/nahlad (STN preview, Slovak, 10 pp.); API record ISO 8062
- purchase: normy.normoff.gov.sk shop or ISO / any national body; price not shown; checked 2026-11-09

### iso-10135-moulded-parts-drawing-indications_iso_2007
- cite: ISO 10135:2007 Geometrical product specifications (GPS) — Drawing indications for moulded parts in technical product documentation (TPD) (2nd edition, status: current per STN; EN ISO 10135:2009; STN EN ISO 10135:2009)
- copyright: PW
- scope: Rules and conventions for indicating requirements specific to moulded parts (cast, forged, injection-moulded and similar) in technical product documentation, and the shapes and proportions of the graphical symbols used (per the API scope text).
- governs: callouts for parting lines, draft, mould-side features, ejector marks and similar moulded-part requirements (topic list from the title and scope; the full contents were not seen)
- related: replaces ISO 10135:1994 "Technical drawings — Simplified representation of moulded, cast and forged parts" (which replaced national STN 01 3230:1985); referenced by ISO 8062-3:2023; vocabulary in ISO 8062-1:2007
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2010135 (catalogue record; preview /norma/109035/nahlad returned 404)
- purchase: as above; checked 2026-11-09

### asme-y14-8-castings-forgings-molded-parts_asme_2022
- cite: ASME Y14.8-2022 Castings, Forgings, and Molded Parts — Engineering Product Definition and Related Documentation Practices (revision of ASME Y14.8-2009 (R2014); status: current; issued 2022-05-20)
- copyright: PW
- scope: US practice for defining cast, forged and molded parts on drawings and in product definition data, used together with ASME Y14.5 for dimensioning and tolerancing.
  Per the public table of contents: separate-requirements vs combined-requirements drawing methods (casting/forging/molding drawing vs machining drawing); as-cast/as-forged/as-molded surfaces; corner and fillet radii; draft (DFT INCL, +DFT, −DFT, match draft, size at specific locations on a drafted feature); flash extension; ejector pin marks; mold line dimensions and circular mold lines; full feature modifier; die closure; mismatch; parting lines and parting-line symbols (all around / all over this side of parting line); forging plane; grain direction; wall thickness as a refinement of profile of a surface; datum targets, equalizing datums, movable datum target simulators, machined datum features located from cast datum features, machine centres as datum axis, effect of draft and parting line on datums; sample notes and drawings; former practices (movable target symbol, end-item method).
- governs: interpretation of process-specific callouts and datum schemes on cast, forged and molded parts (raw-part FAI)
- related: earlier editions ASME Y14.8-2009 (R2014) and ASME Y14.8M-1996 (historical); ISO counterparts ISO 10135 (indications) and ISO 8062 series (tolerances); asme-y14-5 entry
- source-of-info: https://www.asme.org/getmedia/66e78541-4fb5-48b2-a75b-0d4dfb81eefc/Table-of-Contents_Y14-8_2022.pdf (ASME public front matter and contents, 6 pp.); edition history from retailer listings found by WebSearch
- purchase: ASME / national retailers; price not checked; checked 2026-11-09

### asme-y14-5-dimensioning-tolerancing_asme_2009
- cite: ASME Y14.5-2009 Dimensioning and Tolerancing — Engineering Drawing and Related Documentation Practices (revision of ASME Y14.5M-1994 (R2004); status: superseded by ASME Y14.5-2018)
- copyright: PW
- scope: The previous US dialect edition, still found on many drawings in circulation.
  Per the public front matter: sections on scope, definitions and fundamental rules; general tolerancing (direct tolerancing, interpretation of limits, single limits, tolerance accumulation, limits of size, applicability of modifiers on tolerance values and datum references, boundary conditions, angular surfaces, conical and flat tapers, radius, tangent plane, statistical tolerancing); symbology; datum reference frames; form, orientation, location, profile and runout tolerances.
  Nonmandatory appendices: A "Principal Changes and Improvements" (the edition-to-edition change list vs 1994), B formulas for positional tolerancing, C form, proportion and comparison of symbols (ASME vs ISO symbols), D former practices, E decision diagrams for geometric control.
  The cover calls it "an international standard".
- governs: interpretation of drawings made to the 2009 edition; edition mapping 1994 → 2009 (appendix A) and to 2018
- related: replaces ASME Y14.5M-1994 (R2004), which replaced ANSI Y14.5M-1982, ANSI Y14.5-1973 and USASI Y14.5-1966; lineage begins with the US military standard MIL-STD-8 (1949) and MIL-STD-8A (1953), and a notice to MIL-STD-8C records supersession by ANSI Y14.5 (ANSI webstore listing title, via WebSearch); superseded by asme-y14-5-dimensioning-tolerancing_asme_2018; math companion ASME Y14.5.1M-1994
- source-of-info: https://asme.org/getmedia/da2ff89e-067b-4160-8e2e-53e6c7da1d3b/17707.pdf (ASME public front matter, 4 pp.); a retailer table of contents at images.techstreet.com was not used
- purchase: ASME (historical edition) / retailers; price not checked; checked 2026-11-09

### gdt-standards-evolution-1946-1982_arccb_1994
- cite: US Army Armament Research, Development and Engineering Center, Benét Laboratories (1994). [Comparison of dimensioning and tolerancing standards 1946–1982]. Memorandum report ARCCB-MR-94040, DTIC accession ADA290909. https://apps.dtic.mil/sti/tr/pdf/ADA290909.pdf (exact title and authors not seen)
- lang: en
- type: report
- tier: T2
- copyright: BW (US government work, PD by origin; apps.dtic.mil returned 403 to curl)
- read-copy: not read; facts from a WebSearch result summary only
- found: 2026-11-09 WebSearch "MIL-STD-8C dimensioning tolerancing military standard full text"
- areas: P0-02
- summary: Per the search summary, compares symbols and meanings across US dimensioning and tolerancing standards from 1946 to ANSI Y14.5M-1982, including MIL-STD-8B (1959) and MIL-STD-8C (1963), and notes cases where the MIL-STD-8C symbol and meaning equal those of Y14.5M-1982.
  Directly relevant to reading legacy US drawings (edition mapping), which the B1 scope addition asks for.
- concepts: legacy dialect editions; MIL-STD-8 series; ASA Y14.5-1957 / USASI Y14.5-1966 / ANSI Y14.5-1973 / ANSI Y14.5M-1982 (lineage as commonly listed)
- stated-limitations: unknown (not read)

### din-7167-envelope-requirement-without-indication_din_1987
- cite: DIN 7167:1987-01 Zusammenhang zwischen Maß-, Form- und Parallelitätstoleranzen; Hüllbedingung ohne Zeichnungseintragung (Relationship between tolerances of size, form and parallelism; envelope requirement without individual indication on the drawing) (status: withdrawn)
- lang: de
- copyright: PW
- scope: German legacy rule that made the envelope requirement (Hüllbedingung, Taylor principle) the default for size features on drawings, without any drawing mark; per a search summary of the text, it applies to drawings that do not refer to ISO 8015 (or its German predecessor DIN 2300) in or near the title block.
  This is the German counterpart of the ASME Rule #1 default, and the opposite of the ISO 8015 independency default; it decides how size and form interact on legacy German drawings.
- governs: default size–form relation on legacy German drawings (envelope vs independency)
- related: replaced DIN 7184-1:1972-05; withdrawn with no direct replacement, DIN Media recommends DIN EN ISO 14405-1:2011-04 (modifier (E) for envelope); counterpart principle in iso-8015-gps-fundamentals_iso_2011 (independency default); DIN ISO 8015:1986-06 also withdrawn
- source-of-info: https://dinmedia.de/en/standard/din-7167/1333468 (WebFetch: titles, status, replaced document, 2 pp.); applicability rule from a WebSearch summary (not verified against the text)
- purchase: DIN Media, German PDF 36.70 EUR, English 46.10 EUR, checked 2026-11-09

### din-7168-general-tolerances-legacy_din_1991
- cite: DIN 7168:1991-04 Allgemeintoleranzen; Längen- und Winkelmaße, Form und Lage; Nicht für Neukonstruktionen (General tolerances for linear and angular dimensions and geometrical tolerances; not to be used for new designs) (status: withdrawn)
- lang: de
- copyright: PW
- scope: German national general-tolerance table for linear, angular, form and location tolerances, kept in 1991 only for existing drawings ("not for new designs") after ISO 2768 was adopted as DIN ISO 2768; title-level information only (no abstract on the public page).
- governs: values of untoleranced dimensions and geometry on legacy German drawings that cite DIN 7168
- related: replaced DIN 7168-1:1981-05 and DIN 7168-2:1986-07; successor practice DIN ISO 2768-1/-2 (1991), later DIN 2769 and ISO 22081; DIN Media lists 150 citing documents
- source-of-info: https://www.dinmedia.de/en/standard/din-7168/1676514 (WebFetch)
- purchase: DIN Media, German PDF 60.10 EUR, English 75.00 EUR, checked 2026-11-09

### din-iso-2768-2-general-geometrical-tolerances_din_1991
- cite: DIN ISO 2768-2:1991-04 Allgemeintoleranzen; Toleranzen für Form und Lage ohne einzelne Toleranzeintragung; identisch mit ISO 2768-2:1989 (General tolerances; geometrical tolerances for features without individual tolerance indications) (status: withdrawn; DIN Media names DIN EN ISO 22081:2022-10 as replacement)
- lang: de
- copyright: PW
- scope: German adoption of ISO 2768-2:1989. Per the public table of contents: general tolerances for single features (straightness and flatness, roundness, cylindricity) and related features (parallelism, perpendicularity, symmetry, coaxiality, run-out); drawing indications; rejection; annex A on the concept of general geometrical tolerances; annex B further information.
- governs: default geometrical tolerances (classes H, K, L per ISO 2768-2, class names not seen in the TOC) on drawings that call up ISO 2768 / DIN ISO 2768
- related: ISO 2768-2:1989 / EN 22768-2:1993 (STN records it as replaced by EN ISO 22081:2021); DIN ISO 2768-1 (linear and angular, also listed withdrawn, edition 1991-06 per a DIN draft); DIN 2769 (seed entry din-2769-general-tolerances_din_2023; a new draft DIN 2769:2026-09 is listed for pre-order, per a WebSearch summary); din-7168-general-tolerances-legacy_din_1991
- source-of-info: https://www.din.de/de/mitwirken/normenausschuesse/natg/veroeffentlichungen/wdc-beuth:din21:1677248/toc-2398156/download (DIN public table of contents, 1 p.); https://dinmedia.de/en/standard/din-iso-2768-2/1677248 (status via WebSearch summary)
- purchase: DIN Media; price not checked; 2026-11-09

### asme-y14-5m-dimensioning-tolerancing_asme_1994
- cite: ASME Y14.5M-1994 (R2004) Dimensioning and Tolerancing (revision of ANSI Y14.5M-1982; status: superseded by ASME Y14.5-2009); math companion ASME Y14.5.1M-1994 Mathematical Definition of Dimensioning and Tolerancing Principles (superseded by Y14.5.1-2019)
- copyright: PW
- scope: The US dialect edition behind a large share of legacy drawings and of the first standardised mathematical definition (Y14.5.1M-1994).
  Front matter (as reported in search results) says the principal changes from 1982 are listed in nonmandatory appendix A; the 2009 edition's appendix A lists the changes from 1994 (asme-y14-5-dimensioning-tolerancing_asme_2009).
  Edition differences reported only by a practitioner forum (not verified, T4): RFS made the default for tolerances and datum references (RFS symbol no longer required), symmetry tolerance reinstated after its removal in 1982, concentricity defined for axes of coincident surfaces of revolution (RFS only).
- governs: interpretation of drawings made to the 1994 edition; 1982 → 1994 → 2009 mapping
- related: lineage MIL-STD-8 (1949) → ASA Y14.5-1957 → USASI Y14.5-1966 → ANSI Y14.5-1973 → ANSI Y14.5M-1982 → ASME Y14.5M-1994 → Y14.5-2009 → Y14.5-2018 (as commonly listed; gdt-standards-evolution-1946-1982_arccb_1994 covers the early part)
- source-of-info: WebSearch result summaries (ANSI webstore preview title, eng-tips forum thread https://www.eng-tips.com/threads/14-5m-1982-vs-14-m-1994.222236); the ANSI preview PDF returned a bot wall in the seed pass
- purchase: ASME / retailers (historical edition); price not checked; 2026-11-09

### measurand-iso-gps-verification_frizza_2024
- cite: Frizza, R.; Balsamo, A. (2024). The measurand in ISO GPS verification. CIRP Annals 73(1):385–388. doi:10.1016/j.cirp.2024.04.063
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (article licence; the INRiM repository cover sheet names the Elsevier user licence, but the item carries its own CC BY licence, which governs per § 4.4)
- read-copy: https://iris.inrim.it/bitstream/11696/81419/1/2024-07%20CIRP%20Annals%20-%20Measurand%20in%20ISO%20GPS.pdf (INRiM repository; publisher layout)
- found: 2026-11-09 snowball, forward from iso-gps-asme-definitions-measurands_humienny_2023 (OpenAlex cites:W4392115094)
- areas: P0-02, P0-06
- summary: Argues that ISO GPS leaves the derivation of the measurand (a scalar) from a tolerance zone (a portion of space) to the metrologist, which adds definitional uncertainty; ISO 17450-1 gives only two lines on "deviation" for specifications by zone, while ASME Y14.5.1 defines an "actual value" for many tolerances.
  Classifies ISO GPS tolerances: specification by dimension (size, texture parameters: measurand = deviation of the characteristic from nominal) vs specification by zone (form tolerances with dedicated part standards for roundness, straightness, flatness, cylindricity; all other zone tolerances with no ISO guidance).
  Proposes a unified measurand: a "gauging zone" identical to the tolerance zone and its datum constraints but of variable width, inflated from zero until it contains the toleranced feature; its final width is the measurand (for profile tolerances, the diameter of the smallest gauging sphere sliding on the reference feature).
  Extends this to stacked (multiple) tolerances (one measurand each, by independency), patterns per ISO 5458 (gauging zone pattern floating within internal constraints, external constraints to datums applied first) and variable-width zones (an inflation factor times a conventional statistic of the width function, which the authors say should be standardised).
- concepts: measurand; definitional uncertainty; specification by dimension vs by zone; gauging zone; inflation; actual value (ASME Y14.5.1); specification operator / verification operator / method uncertainty; variable-width tolerance zone
- inputs/outputs: input is an ISO 1101 / 1660 / 5458 specification and the measured feature; output is a scalar measured value comparable with the tolerance value, or a percentage of tolerance
- stated-limitations: no proof that the minimum-width solution is unique; conventional statistic for variable-width zones not yet standardised
- follow-up: Maltauro & Morse 2023, Towards a definition of "Geometric Verification Specifications" within the ISO GPS system, Procedia CIRP 119:339–344; Srinivasan 2001 integrated view of GPS and verification (CAT seminar); Scott 2006 RSm measurand (Meas. Sci. Technol.)

### iso-gps-principles-rules-overview_zupan_2024
- cite: Zupan, S.; Kunc, R. (2024). Overview of Principles and Rules of Geometrical Product Specifications According to the Current ISO Standards. Strojniški vestnik – Journal of Mechanical Engineering 70(1-2):3–19. doi:10.5545/sv-jme.2023.753
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.sv-jme.eu?ns_articles_pdf=/ns_articles/files/ojs30/753/65ba43b273b06.pdf&id=7012 (publisher version)
- found: 2026-11-09 snowball, forward from iso-gps-asme-same-functional-requirements_humienny_2021 (OpenAlex cites:W3197954186)
- areas: P0-02
- summary: Tutorial-style review of the current ISO GPS specification side (verification deliberately left out): organisation of ISO/TC 213 and the matrix model, ISO 8015 principles (invocation, independency, duality, operators, partition), linear and angular size per ISO 14405-1/-2/-3 with modifiers and the envelope requirement (E) needed explicitly because envelope is not implicit in ISO, geometrical tolerances (form, orientation, location, material requirements, runout, profile), datums and degrees of freedom, and other GPS standards (general tolerances, surface texture ISO 21920 profile and ISO 25178 areal, edges ISO 13715:2017).
  States that frequent revisions over the past 10–15 years and the cost and number of standards make it hard for engineers to stay current, and that point-cloud measurement (optical and laser scanning) is pushing verification standards forward.
- concepts: ISO GPS matrix; duality principle; independency principle; envelope requirement (E); size modifiers; datum degrees of freedom; general tolerances; edges (ISO 13715)
- stated-limitations: specification side only; reflects standards current to 2023
- follow-up: its 26 references (OpenAlex W4391439045)

### gps-verification-additive-manufacturing_moroni_2017
- cite: Moroni, G.; Petrò, S.; Polini, W. (2017). Geometrical product specification and verification in additive manufacturing. CIRP Annals 66(1):157–160. doi:10.1016/j.cirp.2017.04.043
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND-4.0 (accepted manuscript in the Politecnico di Milano repository, licence stated on its cover page)
- read-copy: https://re.public.polimi.it/bitstream/11311/1029401/9/CIRP%20GA%202017%20GPSVAM.pdf (AAM)
- found: 2026-11-09 OpenAlex search "Towards a definition of Geometric Verification Specifications ISO GPS" (side hit; snowball step)
- areas: P0-02, P0-03, P1-12
- summary: Reviews why ASME GD&T and ISO GPS fall short for additive parts (freeform and topology-optimised shapes, lattices and internal features, graded or multiple materials, build direction and layer effects, machine-readable tolerances through the life cycle), citing Ameta et al. 2015 and Witherell et al. 2016.
  Proposes a hybrid PMI: standard 3D annotations on the B-rep for mating features plus an enriched voxel model that tags each voxel (layer ID, material ID, mating-surface ID) and holds two voxel sets for the minimum- and maximum-material continua, i.e. a voxel tolerance zone close in meaning to a non-centred surface profile zone.
  Verification compares a volumetric measurement directly with the volumetric nominal by maximising normalised mutual information (NMI), avoiding surface extraction from the volume.
- concepts: hybrid PMI; enriched voxel representation; minimum/maximum material continuum; variable tolerance zone; normalised mutual information; volumetric verification
- inputs/outputs: inputs are a voxelised nominal with tolerance voxel sets and a CT volume; output is an NMI similarity value after registration
- materials/conditions: simplified bracket made by AM; CT scan at 40 kV, 200 µA, 0.075 s integration, 40.71 µm voxels (a commercial CT system was used, fact only)
- reported-results: NMI 0.715 between CT and nominal after registration; stiffening branches overlap well, overhanging hinges less (as stated)
- stated-limitations: data volume of the enriched voxel representation (needs coding); build location and scan direction not addressed; using NMI to state conformity needs further study
- follow-up: Ameta, Lipman, Moylan, Witherell 2015 J. Mech. Des. 137(11):111401 (role of GD&T in AM, NIST); Witherell, Herron, Ameta 2016 Procedia CIRP 43:339–344; Anselmetti & Pierre 2016 Procedia CIRP 43:220–225 (complementary MMR/LMR writing for complex surfaces)

### geometric-verification-specifications_maltauro_2023
- cite: Maltauro, M.; Morse, E.P. (2023). Towards a Definition of "Geometric Verification Specifications" Within the ISO GPS System. Procedia CIRP 119:339–344. doi:10.1016/j.procir.2023.03.101
- lang: en
- type: conference
- tier: T2
- copyright: BW (published under OL:CC-BY-NC-ND; ScienceDirect blocks curl)
- read-copy: not read; summary from the OpenAlex abstract metadata
- found: 2026-11-09 snowball, backward from measurand-iso-gps-verification_frizza_2024 (ref 17)
- areas: P0-02, P0-06
- summary: Takes the ISO duality principle (verification mirrors specification) and proposes a separate "geometrical verification specification", subordinate to functional and manufacturing specifications, which may evolve as process and inspection knowledge grows; a well-formed one should let any qualified operator perform an appropriate inspection with comparable results across instruments and facilities (per abstract).
- concepts: duality principle; geometrical verification specification; functional vs manufacturing vs verification specification
- follow-up: its 11 references (OpenAlex W4383648069); citing works (9)

### gdt-am-pbf-lattices-review_pei_2022
- cite: Pei, E.; Kabir, I.; Breški, T.; Godec, D.; Nordin, A. (2022). A review of geometric dimensioning and tolerancing (GD&T) of additive manufacturing and powder bed fusion lattices. Progress in Additive Manufacturing 7(6):1297–1305. doi:10.1007/s40964-022-00304-8
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s40964-022-00304-8.pdf (publisher version)
- found: 2026-11-09 OpenAlex search "Investigating the role of geometric dimensioning and tolerancing in additive manufacturing" (snowball from moroni_2017 ref 4)
- areas: P0-02, P0-07
- summary: Short review of GD&T for additive parts with a focus on powder-bed-fusion lattices.
  Tabulates which standards address GD&T in general (ASME Y14.5-2018, ISO 1101:2017, ISO 5459, ISO 14405-3, ISO 2692, ISO 5458, ISO 8062, ISO/TS 17863 moveable assemblies, ISO 7083 symbols) vs digital product definition and AM (ASME Y14.41-2019, ASME Y14.46-2017, ISO 16792, ISO 17296-3, ISO/ASTM 52902 test artefacts).
  Splits lattice tolerancing into size (strut thickness, cell size), form (strut and cell shape), orientation (struts, cells) and position (cells, lattice as a pattern); reports the Total Supplemental Surface (TSS) concept proposed for ASME Y14.46 (a transition surface bounding a lattice region whose allowable variation is specified and verified by CMM, XCT or focus-variation microscopy), and states it does not cover all lattice classes (structured, stochastic, TPMS).
  Concludes that standardised GD&T artefacts and measurement approaches for lattices and freeform internal features are missing.
- concepts: lattice GD&T; strut / unit cell tolerances; total supplemental surface (TSS); ASME Y14.46; consolidated parts; internal channels
- stated-limitations: literature review; limited number of lattice tolerancing studies available
- follow-up: Ameta, Fox, Witherell 2018 Procedia CIRP 75:69–74 doi:10.1016/j.procir.2018.02.023 (TSS); Praniewicz et al. 2020 Procedia CIRP 92:181–186 doi:10.1016/j.procir.2020.05.182 (registration of optical, CMM and XCT data for supplemental surfaces); Ameta & Witherell 2019 JCISE doi:10.1115/1.4042327 (graded materials); ASME Y14.46 (recorded in P0-03)

### supplemental-surfaces-registration-optical-cmm-xct_praniewicz_2020
- cite: Praniewicz, M.; Fox, J.; Ameta, G.; Kim, F.; Witherell, P.; Saldana, C. (2020). Exploring Registration of Optical, CMM and XCT for Verification of Supplemental Surfaces to Define AM Lattices: Application to Cylindrical and Spherical Surfaces. Procedia CIRP 92:181–186 (16th CIRP Conference on Computer Aided Tolerancing). doi:10.1016/j.procir.2020.05.182
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=929475 (NIST-hosted copy of the published paper; text layer has overlaid duplicate text, read in part)
- found: 2026-11-09 WebSearch "nist.gov publications supplemental surfaces lattice tolerancing verification XCT" (backward from gdt-am-pbf-lattices-review_pei_2022 ref 44)
- areas: P0-02, P0-07, P1-12
- summary: Applies the ASME Y14.46 theoretical supplemental surface (TSS) idea — an imaginary bounding surface over a lattice region carrying a profile tolerance — to cylindrical and spherical TSS on a laser-PBF lattice, and checks it with focus-variation microscopy (FVM), X-ray CT and a CMM.
  Compares two registration strategies of the dense FVM/XCT data to CAD (whole-part vs a refined region registration driven by CMM points planned from FVM data) and shows that the reported sphere/cylinder measurand (diameter, centre position) and conformity to the TSS profile tolerance change with point sampling and registration, because the lattice surface topology fluctuates within the region a TSS bounds.
- concepts: theoretical supplemental surface (TSS); derived supplemental surface; lattice tolerancing; multi-method registration; measurand dependence on sampling
- inputs/outputs: inputs are CAD with TSS, FVM, XCT and CMM data; outputs are fitted sphere/cylinder parameters and deviation maps
- materials/conditions: L-PBF metal lattice; XCT at 220 kV, 127 µm detector pitch, 19.94 µm effective voxel size; FVM point spacing 1.76 µm (as stated)
- reported-results: part measured oversize; refined registration reduces deviations from CAD compared with whole-part registration; spherical measurand did not conform to the TSS profile tolerance (as stated)
- stated-limitations: results depend on CMM path planning and sampling; only cylindrical and spherical TSS studied
- follow-up: Ameta, Fox, Witherell 2018 Procedia CIRP 75:69–74 (TSS, BW); Praniewicz et al. 2023 Additive Manufacturing 68 (bearing-area-curve partitioning for TSS verification); Praniewicz et al. 2021 (data registration for multi-method qualification)

### bs-8888-tpd-specification_bsi_2020
- cite: BS 8888:2020 Technical product documentation and specification (BSI; published 2019-12-31; status: withdrawn 2025-10-30; superseded by BS 8888:2025 per a reseller listing, not confirmed on BSI's page)
- copyright: PW
- scope: The UK framework for conveying all or part of a product's design definition or specification by 2D drawings or 3D CAD models, aimed at manufacturing and engineering sectors (electrical, nuclear, automotive, aerospace, medical devices).
  It works as an index to the ISO system of interlinked standards (ISO GPS and technical product documentation) grouped by application area, adding British and European documents where they give extra guidance; per reseller contents, clause 1 defines "ISO GPS system" and "TPD", clause 2 the underpinning standards, and normative annex A lists the referenced (mostly ISO / BS EN ISO) standards.
- governs: which ISO GPS / TPD rule set a UK drawing invokes when it cites BS 8888 (the UK dialect is an invocation wrapper around ISO GPS rather than a separate symbol set)
- related: replaces BS 8888:2017 (and earlier editions back to BS 8888:2000, which replaced BS 308 — lineage commonly cited, not verified here); BS 8888:2025 successor; iso-8015-gps-fundamentals_iso_2011
- source-of-info: https://knowledge.bsigroup.com/products/technical-product-documentation-and-specification-2 (WebFetch); reseller contents via WebSearch
- purchase: BSI Knowledge; price not shown; checked 2026-11-09
- update 2026-11-09: BS 8888:2025 (10th edition, effective about 2025-10-30/31 per resellers and IHS) supersedes the 2020 edition; BSI's own article names as changes general-tolerance guidance aligned with ISO 22081, updated references to ISO 22768-1 [sic, as written by BSI], and newer standards such as ISO 5459:2024; BSI states BS 8888 was built on BS 308 and aligned to ISO GPS/TPD (sources: https://knowledge.bsigroup.com/articles/why-bs-8888-2025-matters-more-than-ever-for-next-gen-engineering, https://knowledge.bsigroup.com/products/technical-product-specification-and-documentation, via WebSearch summary).


### csa-b78-2-dimensioning-tolerancing_csa_1991
- cite: CAN/CSA-B78.2-M91 (R2002) Dimensioning and Tolerancing of Technical Drawings (CSA Group; 1991 edition reaffirmed 2002; replaced the 1986 edition; status: withdrawn per the CSA store listing seen in search results, listed as current by one reseller)
- copyright: PW
- scope: Canadian national dialect for dimensioning and geometrical tolerancing on technical drawings; no scope text was reachable (CSA store 403, SCC database 404). Secondary listings place its symbols alongside ISO 1101 and ANSI Y14.5.
- governs: interpretation of legacy Canadian drawings citing CSA B78.2
- related: CSA B78.2-1986 (withdrawn); CSA Group distributes ISO GPS standards (e.g. ISO 14405-3) for Canada; asme-y14-5 and iso-1101 entries
- source-of-info: WebSearch result summaries (csagroup.org store listing, shop.standards.ie); https://store.csastandards.org/store/product/2410216/ returned 403
- purchase: CSA Group store; price not seen; checked 2026-11-09

### functional-tolerancing-surface-texture-review_berglund_2020
- cite: Berglund, J.; Söderberg, R.; Wärmefjord, K.; Leach, R.; Morse, E. (2020). Functional tolerancing of surface texture – a review of existing methods. Procedia CIRP 92:230–235. doi:10.1016/j.procir.2020.05.193
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://research.chalmers.se/publication/519809/file/519809_Fulltext.pdf (Chalmers repository; submitted version per OpenAlex, publisher layout)
- found: 2026-11-09 snowball, forward from tolerancing-managing-uncertainty_morse_2018 (OpenAlex cites:W2883829010)
- areas: P0-02
- summary: Notes that the ISO 25178 areal parameters have not gained the industrial uptake expected over ISO 4287 profile parameters (Ra/Sa still dominate), and reviews methods for deriving functionally relevant texture specifications: statistical "black box" correlation of parameters to function, feature parameters, simulation-based approaches, and an approach that specifies texture by discrete dimensions (widths, heights) of designed texture features rather than texture parameters.
  Concludes that combining simulation of surface function with unambiguous ISO 25178 specifications is an open direction.
- concepts: functional surface texture specification; ISO 25178 areal parameters; feature parameters; ISO 4287 / ISO 21920 profile parameters; deterministic textures
- stated-limitations: review; few industrial validations reported
- follow-up: survey of ISO surface texture parameter use (CIRP J., cited in the paper); iso-21920-1 and iso-25178-1 entries

### recent-iso-tolerancing-standards-digitization_morse_2018
- cite: Morse, E.; Shakarji, C.M.; Srinivasan, V. (2018). A Brief Analysis of Recent ISO Tolerancing Standards and Their Potential Impact on Digitization of Manufacturing. Procedia CIRP 75:11–18 (15th CIRP Conference on Computer Aided Tolerancing, Milan). doi:10.1016/j.procir.2018.04.080
- lang: en
- type: conference
- tier: T2
- copyright: BW (published under OL:CC-BY-NC-ND; ScienceDirect blocks curl; NIST publication page has no PDF)
- read-copy: not read; summary from the NIST publication page abstract (WebFetch)
- found: 2026-11-09 snowball, backward from iso-gps-principles-rules-overview_zupan_2024 (OpenAlex referenced_works)
- areas: P0-02, P0-03
- summary: Calls ISO 1101:2017 a milestone of ISO tolerancing and reviews the newer set of "customer-facing" ISO tolerancing standards, discussing what they promise and what challenges they pose for digitised manufacturing (smart manufacturing / Industrie 4.0), by authors involved in ISO/TC 213 and ASME Y14 (per abstract).
- concepts: ISO 1101:2017; customer-facing vs supporting GPS standards; digitisation of tolerancing
- follow-up: Morse, Peng, Srinivasan, Shakarji 2014, Metrological challenges introduced by new tolerancing standards, Meas. Sci. Technol. 25(6):064001 doi:10.1088/0957-0233/25/6/064001 (closed; sampling effects on ISO 14405-1 order-statistics size evaluation)
- note: volume/pages 75:11–18 verified against OpenAlex biblio

### iso-13920-welding-general-tolerances_iso_2023
- cite: ISO 13920:2023 Welding — General tolerances for welded constructions — Dimensions for lengths and angles — Shape and position (2nd edition, status: current; EN ISO 13920:2023; STN EN ISO 13920:2024 Slovak translation)
- copyright: PW
- scope: General tolerances for linear and angular dimensions and for shape and position of welded structures in four tolerance classes based on customary workshop accuracy; the class is chosen from functional requirements; drawing-stated tolerances always prevail, and the classes can be called up instead of individual tolerances (per the STN API scope text).
- governs: default tolerances on welded assemblies and weldments whose drawings invoke ISO 13920 classes (process-specific general tolerances, parallel to ISO 2768 / ISO 22081 for machined parts and ISO 8062-3 for castings)
- related: replaces ISO 13920:1996 (which replaced national STN 05 0235:1977); din-iso-2768-2-general-geometrical-tolerances_din_1991; iso-22081-general-geometrical-size-specifications_iso_2021
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2013920 (catalogue and scope text); preview not fetched
- purchase: normy.normoff.gov.sk or ISO / any national body; price not shown; checked 2026-11-09

### iso-3040-cones-dimensioning-tolerancing_iso_2016
- cite: ISO 3040:2016 Geometrical product specifications (GPS) — Dimensioning and tolerancing — Cones (status: current; EN ISO 3040:2016; STN EN ISO 3040:2016)
- copyright: PW
- scope: Definitions of cones (right circular cone, axis perpendicular to the base) and the graphical symbols and methods for dimensioning and tolerancing them on drawings (per the scope text of the 2009 edition in the STN API; the 2016 record has no scope text).
- governs: how cone angle, taper rate and cone diameter at a gauge plane are specified and toleranced
- related: edition chain ISO 3040:1990 (Technical drawings) → ISO 3040:2009 → ISO 3040:2016; companion ISO 1119 (series of conical tapers and taper angles); roundness on cones needs an explicit direction indication since ISO 1101:2017 (iso-1101 entry)
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%203040
- purchase: as above; checked 2026-11-09

### iso-13715-edges-undefined-shape_iso_2017
- cite: ISO 13715:2017 Technical product documentation — Edges of undefined shape — Indication and dimensioning (status: current; EN ISO 13715:2019; STN EN ISO 13715:2020)
- copyright: PW
- scope: Rules for indicating and dimensioning edges whose shape is not geometrically defined (burr, undercut, passing; external and internal edges), with the proportions of the graphical symbols; where a geometrically defined edge shape (e.g. 1 × 45°) is needed, ISO 129-1 applies (per the STN API scope text).
- governs: acceptance ranges for edge conditions (burr height, chamfer/undercut size) on drawings — an edge callout an inspection must evaluate
- related: replaces ISO 13715:2000 (edges of undefined shape — vocabulary and indications) and ISO 13715:1994 (corners — vocabulary and indication); cited by iso-gps-principles-rules-overview_zupan_2024
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2013715
- purchase: as above; checked 2026-11-09

### iso-20457-plastics-moulded-parts-tolerances_iso_2018
- cite: ISO 20457:2018 Plastics moulded parts — Tolerances and acceptance conditions (1st edition; status: current per SIS and ISO-based listings; German adoption DIN ISO 20457, which replaced DIN 16742:2013-10, is itself listed by DIN Media as replaced by DIN ISO 20457:2021-06)
- copyright: PW
- scope: Feasible manufacturing tolerances for plastic moulded parts, including general tolerances for integral features within a defined datum system, for injection, injection-compression, transfer, compression and rotational moulding of non-porous thermoplastics, thermoplastic elastomers and thermosets; surface imperfections (sink marks, flow structures, roughness, joint lines) are excluded and product-standard tolerances take precedence (per retailer and DIN summaries).
  Per the public table of contents: general vs direct tolerancing; tolerancing of draft angles; dimensioning and measuring radii; freeform surface specification; moulding shrinkage and anisotropy; stiffness; tolerance grades for features of size determined from process and compound properties (P1–P4) and production expense (P5); geometrical tolerancing; parting line / tool offset; angular dimensions; acceptance conditions for moulded-part production (ABF); annexes on dimensional reference levels and moulding-induced dimensional shift ΔLV, shrinkage causes, process capability validation, causes of dimension/form/location deviations.
- governs: default and attainable tolerances and acceptance conditions for injection-moulded and other plastic parts (process-specific general tolerances; relevant to FAI per cavity for moulded parts)
- related: replaces DIN 16742:2013 in Germany (DIN 16901 as earlier predecessor: unverified); ISO 8062 series (castings and moulded-part vocabulary); iso-10135-moulded-parts-drawing-indications_iso_2007; asme-y14-8 (US molded-part drawing practice)
- source-of-info: https://www.din.de/de/mitwirken/normenausschuesse/fnk/veroeffentlichungen/wdc-beuth:din21:295648340/toc-2889883/download (DIN public contents, 2 pp.); https://www.dinmedia.de/en/standard/din-iso-20457/314652216 and SIS listing via WebSearch summary
- purchase: ISO / national bodies; price not checked; 2026-11-09

### asme-y14-37-composite-parts_asme_2019
- cite: ASME Y14.37-2019 Product Definition for Composite Parts (earlier title "Composite Part Drawings"; supersedes ASME Y14.37-2012, now historical; published 2019-06; status: current per BSI Knowledge listing)
- copyright: PW
- scope: US process-specific product definition practice for composite parts, giving exceptions and additional requirements to the other ASME Y14 standards (including Y14.5) for defining composite parts on drawings and models; topic headings seen in a retailer preview summary: part identification, composite part definition requirements, composite part process, ply tables (typical ply table, multiple orientation symbol).
- governs: ply definition, ply orientation and ply tables on composite part definitions — characteristics an FAI of a composite part may need to verify
- related: asme-y14-8-castings-forgings-molded-parts_asme_2022 (the other US process-specific Y14 standard); P0-03 lead: NIST publication "Analysis of recent standards on composite product models to enable digital transformation" (https://www.nist.gov/publications/analysis-recent-standards-composite-product-models-enable-digital-transformation, not read)
- source-of-info: WebSearch result summaries (ASME product page https://www.asme.org/codes-standards/find-codes-standards/y14-37-composite-part-drawings, BSI Knowledge listing, ANSI preview listing); ANSI preview not fetched (known bot wall)
- purchase: ASME / retailers; price not checked; 2026-11-09

### aluminium-extruded-profiles-tolerances-iso-gps_humienny_2021
- cite: Humienny, Z.; Błaszczyk, M. (2021). Tolerances for aluminium alloy-extruded profiles according to EN 755-9 and EN 12020-2 versus definitions of tolerances according to the ISO GPS system. Journal of Machine Engineering 21(1):121–132. doi:10.36897/jme/133728
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC (per OpenAlex; no licence line found in the extracted text)
- read-copy: http://jmacheng.not.pl/pdf-133728-63325?filename=Tolerances%20for%20aluminium.pdf (publisher version)
- found: 2026-11-09 OpenAlex search "ISO 1101 2017 new tolerancing tools changes" (gap query)
- areas: P0-02
- summary: Shows that the product standards for extruded aluminium profiles (EN 755-9:2016, EN 12020-2:2016) form a separate, process-specific tolerancing dialect written without regard to ISO GPS, although they cite ISO 1101 normatively.
  Maps their terms to GPS concepts: "theoretical exact line" ≈ theoretically exact feature; "contour" ≈ line profile tolerance; "convexity–concavity" ≈ straightness/flatness on a restricted area (scope per section or full length unclear); "twist" has several possible interpretations without a datum system; "angularity" means something different from ISO angularity; parallelism examples rely on supports with no datum targets called out.
  States that broad ± tolerancing of step dimensions does not give a unique CMM verification, and gives two alternative GPS-conformant tolerancing schemes for an example profile (LP two-point size, line profile in the cross-section of lowest circumscribed diameter, OZ/UF modifiers).
- concepts: product-standard dialects vs ISO GPS; EN 755-9; EN 12020-2; contour, twist, convexity–concavity; LP, OZ, UF modifiers; datum targets on flexible profiles
- stated-limitations: two proposals only; other GPS alternatives possible
- follow-up: Oezden, Popa, Danho 2019 IOP Conf. Ser. Mater. Sci. Eng. 564:012047 (ambiguities in industrial technical drawings)

### pattern-specification-rules-iso-gps_petr_2020
- cite: Petr, K. (2020). Application of new rules for pattern specification according ISO GPS. MM Science Journal 2020(4):4170–4178. doi:10.17973/mmsj.2020_11_2020010
- lang: en
- type: journal
- tier: T2
- copyright: BW (diamond OA; mmscience.eu returned a Cloudflare challenge to curl)
- read-copy: not read; summary from the OpenAlex abstract metadata
- found: 2026-11-09 OpenAlex search "ISO 1101 2017 new tolerancing tools changes" (gap query)
- areas: P0-02
- summary: Explains the 2017-era ISO GPS rules for tolerance zone patterns (zones constrained to each other, with or without a datum system that leaves degrees of freedom unlocked), simultaneous requirement and combined zone, all under the ISO 8015 independency principle, with worked component examples (per abstract).
- concepts: tolerance zone pattern; CZ; SIM; independency principle; ISO 5458:2018
- follow-up: iso-5458-pattern-combined-specification_iso_2018

### gps-international-standardisation-trends_takamasu_2010
- cite: 高増潔 Takamasu, K. (2010). 製品の幾何特性仕様（GPS）の国際標準化の動向. 日本機械学会誌 113(1103):777–780. doi:10.1299/jsmemag.113.1103_777
- title-orig: 製品の幾何特性仕様（GPS）の国際標準化の動向
- title-en: Activities of international standard development for Geometrical Product Specifications (GPS)
- lang: ja
- type: journal (society magazine, review article)
- tier: T3
- copyright: FR (J-STAGE free access item; © JSME)
- read-copy: https://www.jstage.jst.go.jp/article/jsmemag/113/1103/113_KJ00006628168/_pdf/-char/ja (publisher version; scanned text layer, read through pdftotext)
- found: 2026-11-10 J-STAGE API "幾何公差"
- areas: P0-02, P0-06
- summary: Japanese overview of ISO GPS for mechanical engineers by a Japanese TC 213 participant.
  States that ISO/TC 213 was formed in 1996 by merging ISO/TC 3 (limits and fits), ISO/TC 10/SC 5 (drawing, geometrical tolerancing) and ISO/TC 57 (surface texture).
  Contrasts the "old JIS" (and old ISO) practice, in which the size tolerance range also limited geometrical deviations, with the independency principle (独立の原則) of current GPS; says the old rule made large parts unmanufacturable or costly and could not be measured with one instrument.
  Explains that size is by default a two-point measurement giving a set of values, while a geometrical tolerance is a zone; explains MMR with a dynamic tolerance diagram (動的公差線図) and conformity decisions that shrink the conformance zone by the expanded uncertainty (ISO 14253-1 style).
  Remarks that GPS adoption in Japan was led by the automotive sector and that the US had spread similar ideas early through ASME standards.
- concepts: 独立の原則 (independency principle); 最大実体公差方式 (MMR); 動的公差線図 (dynamic tolerance diagram); 2点測定 (two-point measurement); 適合の領域 (conformance zone); 測定の不確かさ
- stated-limitations: magazine-level overview; GPS standards described as theory-led with practical problems remaining
- follow-up: drawing-indication-standardisation-gps_yamamoto_2007; mmr-explanation_suzuki_2018; jis-b-0021-geometrical-tolerancing_jisc_1998

### drawing-indication-standardisation-gps_yamamoto_2007
- cite: 山本隆司 Yamamoto, T. (2007). 世界標準と今後の動向：図面指示法の標準化―GPS規格―. 日本機械学会誌 110(1063):420–421. doi:10.1299/jsmemag.110.1063_420
- title-orig: 世界標準と今後の動向 〜図面指示法の標準化―GPS規格―〜
- title-en: Global standards and future trends — standardisation of drawing indication methods: the GPS standards
- lang: ja
- type: journal (society magazine, essay in a special issue on national differences in standards)
- tier: T3
- copyright: FR (J-STAGE free access item; © JSME)
- read-copy: https://www.jstage.jst.go.jp/article/jsmemag/110/1063/110_KJ00004597285/_pdf/-char/ja (publisher version; scanned text layer)
- found: 2026-11-10 J-STAGE API "データム 幾何公差"
- areas: P0-02
- summary: Short essay on why the ISO GPS approach was slow to take hold in Japan.
  States that the concept of geometrical tolerances entered JIS in 1982 and that understanding in industry and education was still limited in 2007.
  Describes a JSME dissemination programme (2006, commissioned by the Ministry of Economy, Trade and Industry) with seminars and DVD teaching material on GPS.
  Argues that GPS is a mathematically and theoretically framed system detached from national manufacturing traditions, in which Japanese practice relied on close designer–manufacturer communication rather than unambiguous drawings; notes reports of products being rejected in international trade for not being specified in GPS form.
- concepts: 図面指示法 (drawing indication method); GPS 普及 (dissemination); JIS 幾何公差 1982 introduction; national manufacturing culture vs international standard
- stated-limitations: opinion essay; no technical detail beyond a symbol chart
- follow-up: gps-international-standardisation-trends_takamasu_2010

### mmr-explanation_suzuki_2018
- cite: 鈴木伸哉 Suzuki, S.; 小池忠男 Koike, T. (監修) (2018). 最大実体公差方式 解説（前編）―機械製図のⓂとは何か？―. 精密工学会誌 84(7):620–623. doi:10.2493/jjspe.84.620 ; 後編 84(8):706–. doi:10.2493/jjspe.84.706
- title-orig: 最大実体公差方式 解説（前編・後編）―機械製図のⓂとは何か？―
- title-en: An explanation of the maximum material requirement — what is the Ⓜ in mechanical drawing? (parts 1 and 2)
- lang: ja
- type: journal (tutorial article)
- tier: T3
- copyright: FR (J-STAGE free access item; © JSPE)
- read-copy: https://www.jstage.jst.go.jp/article/jjspe/84/7/84_620/_pdf/-char/ja (part 1, publisher version; part 2 not read)
- found: 2026-11-10 J-STAGE API "幾何公差"
- areas: P0-02
- summary: Tutorial on MMR in the Japanese (JIS = ISO) dialect, written after a research stay with a US GD&T/metrology group.
  States that Japanese drawings in industry and education are still mostly size-tolerance based and that Japanese drafting practice lags behind Europe and the US.
  Notes the terminology shift from 寸法公差 (dimensional tolerance) to サイズ公差 (size tolerance, applied only to features of size), and that ± should not locate hole centres or virtual points; restates the independency principle as adopted by ISO/JIS.
  Records a teaching-dialect difference: Japanese books explain MMR with the dynamic tolerance diagram, US books with a size-versus-bonus table.
  Explains the nesting rule form ≤ orientation ≤ location and the three ways to apply Ⓜ (to the tolerance value, to the datum, or both), and that Ⓜ on a tolerance changes the controlled object from the derived axis to the surface (virtual condition view).
- concepts: サイズ公差 / 寸法公差; サイズ形体 (feature of size); 形体 (feature); 最大実体状態 MMC; 最大実体実効状態 MMVC / MMVS; 独立の原則; 動的公差線図
- stated-limitations: deliberately simplified explanation; refers to textbooks for completeness
- follow-up: part 2 (doi:10.2493/jjspe.84.706)

### size-tolerance-teaching-errors_hirano_2019
- cite: 平野重雄 Hirano, S.; 喜瀬晋 Kise, S.; 関口相三 Sekiguchi, S.; 奥坂一也 Okusaka, K. (2019). 間違いが多数散見されるサイズ公差の教育方法を考える. 日本機械学会 技術と社会部門 講演会論文集 2019, G190314. doi:10.1299/jsmetsd.2019.G190314
- title-orig: 間違いが多数散見されるサイズ公差の教育方法を考える
- title-en: Thinking about the teaching method of size tolerance, where many mistakes are seen
- lang: ja
- type: conference
- tier: T3
- copyright: FR (J-STAGE free access; © JSME)
- read-copy: https://www.jstage.jst.go.jp/article/jsmetsd/2019/0/2019_G190314/_pdf/-char/ja (publisher version)
- found: 2026-11-10 J-STAGE API "データム 幾何公差"
- areas: P0-02
- summary: Critique, from a drafting-education viewpoint, of the Japanese adoptions of the ISO size standards: the revised JIS B 0401-1/-2 (ISO 286 based) and the new JIS B 0420-1 (ISO 14405-1 based).
  Argues that the translation introduced hard-to-read Japanese, unexplained term changes and mistranslations, notably replacing 寸法 (dimension) by サイズ (size), which conflicts with the JIS Z 8114 drafting vocabulary where サイズ is a set of dimensions, and renaming 公差域 to サイズ許容区間 (size tolerance interval).
  States that the ISO source text mixes up the independency principle, Taylor's principle (ISO/R 1938:1971) and the envelope requirement, and restates each: default two-point size not controlling form; Taylor's rule for go/no-go gauging; Ⓔ as equivalent to zero straightness of the axis at MMC.
  Observes that industry absorbs the basic size standards into company standards, so terminology defects matter mostly in education, where teachers mechanically replace 寸法 with サイズ.
- concepts: サイズ公差 vs 寸法公差; サイズ許容区間; 公差域; 独立の原則; テーラーの原理 (Taylor's principle); 包絡の条件 (envelope requirement, Ⓔ); JIS Z 8114 製図用語; JIS B 0401-1; JIS B 0420-1
- stated-limitations: position paper by drafting educators; proposes a teaching approach rather than evidence
- follow-up: jis-b-0021-geometrical-tolerancing_jisc_1998 (JIS B 0420-1 facts)

### dtpd-3d-drawing-standard_kanada_2017
- cite: 金田徹 Kanada, T. (2017). DTPD（3D製図）規格（その現状と今後）. 精密工学会誌 83(8):717–721. doi:10.2493/jjspe.83.717
- title-orig: DTPD（3D製図）規格（その現状と今後）
- title-en: Standard for digital technical product documentation (DTPD, 3D drawing) — its current situation and future
- lang: ja
- type: journal (review article in a special issue)
- tier: T3
- copyright: FR (J-STAGE free access; © JSPE)
- read-copy: https://www.jstage.jst.go.jp/article/jjspe/83/8/83_717/_pdf/-char/ja (publisher version)
- found: 2026-11-10 J-STAGE API "データム 幾何公差"
- areas: P0-02, P0-03
- summary: Describes the Japanese national 3D-drawing (model-based) dialect: JIS B 0060 "digital technical product documentation" series, parts 1 (general) and 2 (vocabulary) published June 2015, developed from about 2013 with the automotive (JAMA/JAPIA) and electronics (JEITA) associations, whose own association standards for "3D-only drawings" (3D単独図) preceded it.
  Base documents named: ASME Y14.41 (2003, 2012) and ISO 16792 (2006, 2015); says ISO 16792:2006 contained indications that 3D CAD could not reproduce, improved but not fully fixed in 2015.
  Vocabulary: 3DA model (三次元製品情報付加モデル), displayed requirements / annotations (表示要求事項), non-displayed requirements / attributes (非表示要求事項), annotation plane (要求事項配置面); TEDs are intentionally not displayed but held in the model.
  Planned later parts (as of 2017): design-model representation and saved views, dimensions and tolerances, geometrical tolerances (frames, leaders, datums, projected zones, definitions), welding, surface texture in 3DA models; also mentions an ISO/TC 184/SC 4 identity-verification (machine-readable) standard in preparation.
- concepts: DTPD; 3D製図; 3DAモデル; 表示要求事項 / 非表示要求事項; 要求事項配置面; 3D単独図 (JAMA/JAPIA, JEITA guidelines); JIS B 0060-1/-2:2015; JIS Z 8310
- stated-limitations: status report; later parts not yet published at the time
- follow-up: JIS B 0060 parts 3–8 (later editions, catalogue check when JSA webdesk is back); JEITA/JAMA 3D drawing guidelines (association documents, access not checked)

### gbt-4249-gps-fundamentals_sac_2018
- cite: GB/T 4249-2018 产品几何技术规范（GPS） 基础 概念、原则和规则 / Geometrical product specifications (GPS) — Fundamentals — Concepts, principles and rules (SAMR/SAC; issued 2018-09-17, effective 2019-04-01; status: current; replaces GB/T 4249-2009 产品几何技术规范（GPS） 公差原则 "Tolerancing principle")
- title-orig: 产品几何技术规范（GPS） 基础 概念、原则和规则
- lang: zh
- copyright: PW (adopted standard; official disclosure system withholds adopted texts)
- scope: Chinese counterpart of ISO 8015:2011, adopted as MOD (re-drafted with technical deviations marked in the margin, per a third-party catalogue).
  Change list against the 2009 edition (per the catalogue): the independency principle is moved into the fundamental principles (5.5); the former "tolerances" clause, its related-requirements clause and the clause on designating the tolerancing principle are deleted; fundamental assumptions for reading drawings, fundamental principles, default and special specification operator rules and the rule for statements in parentheses are added.
  The 2009 edition was titled "tolerancing principle" (公差原则) and, as the Chinese teaching literature uses the term, grouped independency, envelope requirement (包容要求) and MMR/LMR in one standard; current editions split MMR/LMR/RPR into GB/T 16671-2018.
- governs: default interpretation rules (invocation, independency, defaults) for Chinese drawings
- related: ISO 8015:2011; GB/T 4249-2009; GB/T 16671-2018; GB/T 1182-2018; iso-8015-gps-fundamentals_iso_2011
- source-of-info: https://codeofchina.com/standard/GBT4249-2018.html (third-party catalogue with change list; WebFetch summary); search summaries 2026-11-10
- purchase: Standards Press of China; English translations sold by third parties; price not checked

### tolerance-zone-direction-feature-gbt1182_li_2026
- cite: 李瑜 Li, Y.; 卞平艳 Bian, P.; 赵明利 Zhao, M.; 张昌娟 Zhang, C.; 魏绍亮 Wei, S. (2026). 从GB/T 1182-2018辅助要素框格探究几何公差带的方向特征. 中国标准化 (China Standardization) 2026(1):155–159. doi:10.3969/j.issn.1002-5944.2026.01.022
- title-orig: 从GB/T 1182-2018辅助要素框格探究几何公差带的方向特征
- title-en: Exploring the directional characteristics of geometric tolerance zones from the auxiliary feature frames in GB/T 1182-2018
- lang: zh
- type: journal
- tier: T2
- copyright: unknown (abstract page free on the National Sci-Tech Journal Platform; full-text download not attempted, platform offers registration)
- read-copy: https://opaj.napstic.cn/periodicalArticle/0120260300309916 (abstract page only)
- found: 2026-11-10 WebSearch "GB/T 1182-2018 与 GB/T 1182-2008 新旧标准 对比 几何公差"
- areas: P0-02
- summary: Per the abstract: separates two notions that Chinese practitioners confuse because of similar wording, the directional characteristic of a tolerance zone (公差带的方向特征) and the orientation tolerance zone (方向公差带).
  Uses the orientation-plane and direction-feature auxiliary frames (方向平面框格, 方向要素框格) introduced with the ISO 1101:2017 based GB/T 1182-2018 to show how zone direction is fixed, with two conical-seal examples.
- concepts: 辅助要素框格 (auxiliary feature indicators); 方向要素 (direction feature); 方向平面 (orientation plane); 相交平面 (intersection plane); 几何公差带 方向特征
- stated-limitations: not read in full
- follow-up: gbt-1182-geometrical-tolerancing_sac_2018

### local-size-functional-tolerancing-asme-iso_xu_2017
- cite: 徐旭松 Xu, X.; 吴德辉 Wu, D.; 范真 Fan, Z. (2017). 局部尺寸在功能公差设计中的应用和替代标注研究. 图学学报 (Journal of Graphics) 38(6). doi: unknown
- title-orig: 局部尺寸在功能公差设计中的应用和替代标注研究
- title-en: Application of local size in functional tolerance design and research on alternative indications
- lang: zh
- type: journal
- tier: T2
- copyright: BW (journal site txxb.com.cn returned HTTP 403 to curl; sciengine PDF link returned an error record)
- read-copy: not read; summary from search-engine abstract summaries
- found: 2026-11-10 WebSearch "site:search.napstic.cn 几何公差 ASME ISO 对比" (side hit) and "图学学报 2017 ASME Y14.5 ISO GPS 局部尺寸"
- areas: P0-02
- summary: Compares the concept of local size in ASME Y14.5 and ISO GPS on an automatic feeding mechanism; states that the two systems differ in how local size is defined, which tolerancing principle applies, and which additional symbols achieve geometric function.
  Notes ambiguity of the ISO two-point local size on some features and, for a motor shaft with sector-shaped cylindrical surfaces where two-point measurement is not possible, replaces size callouts with geometrical tolerances (per abstract summaries).
- concepts: 局部尺寸 (local size); 两点尺寸 (two-point size); 公差原则; 替代标注 (alternative indication); ASME actual local size vs ISO LP
- stated-limitations: not read; details unverified

### geometric-accuracy-harmonisation-gost_zimina_2023
- cite: Зимина Е.В. Zimina, E.V.; Кутяйкин В.Г. Kutyaykin, V.G. (2023). Гармонизация требований к геометрической точности. Компетентность / Competency (Russia) 2023(7):28–33. doi:10.24412/1993-8780-2023-7-28-33
- title-orig: Гармонизация требований к геометрической точности
- title-en: Harmonization of geometric accuracy requirements
- lang: ru
- type: journal
- tier: T2
- copyright: OL:CC-BY (licence label on the CyberLeninka record)
- read-copy: https://cyberleninka.ru/article/n/garmonizatsiya-trebovaniy-k-geometricheskoy-tochnosti (HTML full text on CyberLeninka)
- found: 2026-11-10 CyberLeninka search "геометрические допуски ГОСТ ISO 1101"
- areas: P0-02
- summary: Compares the Russian GPS-derived standard GOST R 53442-2015 (MOD of ISO 1101:2012, replacing the Soviet GOST 24642-81 terms) with the ESKD drawing standard GOST 2.308-2011, aimed at designers used to ESKD.
  Differences listed: the old group "location tolerances" (допуск расположения) is split into orientation and location; the old group of "total form and location tolerances" (суммарные допуски) is gone, run-out becomes its own group, and profile-of-line/surface without datum moves into form; the axis-intersection tolerance (допуск пересечения осей) is not in GOST R 53442; the "longitudinal section profile" tolerance and named partial form deviations (ovality, faceting, taper, barrel, saddle shape) are no longer used; GOST 24642-81 allowed coaxiality, symmetry, position and profile tolerances in radial (R, T/2) or diametral (T) expression with a 2:1 ratio, GOST R 53442 allows only the diametral (ISO) expression.
  Introduces the GOST 31254 (ISO 14660) feature vocabulary (integral/derived, nominal/real/extracted) and a table of which characteristics may apply to which toleranced and datum features (section line, face, median line/axis, median plane, surface).
  Says the many new modifiers and indications are unfamiliar to ESKD users and cause manufacturing and measurement ambiguity.
- concepts: допуск ориентации / месторасположения / биения; суммарный допуск формы и расположения (legacy); допуск пересечения осей (legacy); радиусное vs диаметральное выражение (R, T/2 vs T); допуск профиля продольного сечения; овальность, огранка, конусообразность, бочкообразность, седлообразность; полный / производный элемент; теоретически точный размер (TED); ГОСТ 24642-81, ГОСТ 24643-81, ГОСТ 31254-2004
- stated-limitations: practical recommendations only; based on the 2015 standard and 2011 ESKD edition (before GOST R 2.308-2023)
- follow-up: gost-r-2-308-explanatory-note_tk482_2022; gost-r-53442-geometrical-tolerances_rst_2015

### unified-reference-system-size-features-part1_glukhov_2023
- cite: Глухов В.И. Glukhov, V.I.; Варепо Л.Г. Varepo, L.G. (2023). Единая система отсчета геометрических характеристик размерных элементов деталей. Часть I. Теория двух размеров максимума и минимума материала. Омский научный вестник 2023(3(187)):116–124. doi:10.25206/1813-8225-2023-187-116-124 ; Часть II (2024), same journal (not read)
- title-orig: Единая система отсчета геометрических характеристик размерных элементов деталей. Часть I. Теория двух размеров максимума и минимума материала
- title-en: A unified reference system for the geometrical characteristics of size features of parts. Part I. Theory of the two sizes, maximum and minimum material
- lang: ru
- type: journal
- tier: T2
- copyright: OL:CC-BY (licence label on the CyberLeninka record)
- read-copy: https://cyberleninka.ru/article/n/edinaya-sistema-otscheta-geometricheskih-harakteristik-razmernyh-elementov-detaley-chast-i-teoriya-dvuh-razmerov-maksimuma-i (HTML full text)
- found: 2026-11-10 CyberLeninka search "геометрические допуски ГОСТ ISO 1101"
- areas: P0-02
- summary: Presents the Omsk "accuracy of geometrical quantities" school's alternative to ISO/TC 213 semantics: every geometrical characteristic should be stated in a part coordinate system materialised by datums, following the Russian datum standard on "locating and datums in mechanical engineering" (ГОСТ 21495-76, cited as the national basis).
  Criticises ISO GPS (and the VIM) for working without coordinate systems and notes that ASME Y14.5 admits coordinate systems; introduces "informativeness" (информативность) of a feature = number of linear and angular degrees of freedom it constrains (joint classes 0–VI), giving coordinate axes informativeness 4, 2 or 0 and design planes 3, 2 or 1.
  Following Taylor's gauging principles, defines two sizes for every feature: the maximum-material size (the mating ideal feature outside the material) and the minimum-material size (extreme two-point distance), argues form deviations take 20–60 % of the size tolerance, and proposes that coordinating dimensions carry symmetric linear and angular tolerances.
- concepts: информативность (informativeness, constrained DOF count); комплект баз (datum set); конструкторская / вспомогательная база; исполнительный элемент (working feature); размер максимума / минимума материала; принципы Тейлора; координирующие размеры (coordinating dimensions); ГОСТ 21495-76 базирование и базы
- stated-limitations: proposes an alternative framework, not a standard; part II covers geometrical characteristics
- follow-up: part II (Омский научный вестник 2024); the school's publications in Вестник машиностроения and Измерительная техника (translated as Measurement Techniques)

### gost-r-2-308-form-location-tolerances_rst_2023
- cite: ГОСТ Р 2.308-2023 Единая система конструкторской документации. Допуски формы и расположения поверхностей. Правила выполнения / GOST R 2.308-2023 Unified system for design documentation. Tolerances of form and location of surfaces. Rules of indication (Rosstandart order of 2023-11-10 No. 1373-ст; in force 2024-03-01; status: current; first national edition; in Russia replaces interstate GOST 2.308-2011, which had replaced GOST 2.308-79)
- title-orig: ГОСТ Р 2.308-2023 ЕСКД. Допуски формы и расположения поверхностей. Правила выполнения
- lang: ru
- copyright: PW
- scope: ESKD drawing-indication rules for geometrical tolerances, consolidating the ESKD track with the GPS-derived GOST R 53442 (see gost-r-2-308-explanatory-note_tk482_2022 for the drafting rationale).
  Changes against GOST 2.308-2011 reported by a 2025 conference paper: tolerance groups change from three (form; location; total form-and-location) to four (form, orientation, location, run-out); the longitudinal-section profile tolerance and the axis-intersection tolerance are removed; run-out and total run-out are kept without the former sub-kinds (radial, axial, in a given direction); CZ is introduced after the tolerance value for a zone common to several features; Ø precedes the value for circular/cylindrical zones and SØ for spherical zones.
  An expert answer on a standards-information site says axis-intersection requirements are now expressed through linear dimensions (not verified in the text).
- governs: GD&T indication on Russian drawings (ESKD track), from 2024
- related: GOST 2.308-2011 (interstate; still the edition in other CIS states, not verified); GOST 2.308-79; GOST R 53442-2015; ISO 1101
- source-of-info: Arapova, M.E.; Vasilyeva, V.A.; Kutenkova, E.Yu. (2025). Анализ изменений в стандартах ЕСКД (Analysis of changes in ESKD standards). Интерэкспо ГЕО-Сибирь 7(3):96–100, https://geosib.sgugit.ru/upload/geosibir/sborniki/2025/tom-7-3/096-100.pdf (read; library/eskd-standards-changes_arapova_2025.pdf); WebSearch summaries of the Rosstandart order (pravo.ppt.ru) and of normacs.info
- purchase: Rosstandart / Russian standards publishers; price not checked

### unified-rules-tolerancing-verification_schmidt_2009
- cite: Schmidt, K. (2009). Einheitliches Regelwerk zur Tolerierung und Prüfung von Maß-, Form- und Lageabweichungen. Dissertation, Technische Universität Dresden. Aachen: Shaker. ISBN 978-3-8322-8356-8. urn:nbn:de:101:1-20180520998
- title-orig: Einheitliches Regelwerk zur Tolerierung und Prüfung von Maß-, Form- und Lageabweichungen
- title-en: A unified set of rules for tolerancing and verifying size, form and location deviations
- lang: de
- type: thesis-phd
- tier: T2
- copyright: PW (Shaker book; the DNB online copy returned HTTP 403, deposit copies are reading-room only)
- read-copy: not read; DNB catalogue record only
- found: 2026-11-10 DNB SRU "tit=Tolerierung and hss=Dissertation"
- areas: P0-02
- summary: German doctoral thesis whose title states a unified rule set covering both the specification (tolerancing) and the verification of size, form and location deviations; content not seen.
  Recorded because it is the only German dissertation found in the national catalogue on a rule system for GD&T semantics and verification together.
- concepts: Tolerierung; Prüfung; Maß-, Form- und Lageabweichungen; Regelwerk
- stated-limitations: not read

### iso-dis-2768-general-size-tolerance-limits_iso_2025
- cite: ISO/DIS 2768:2025 Geometrical product specifications (GPS) — Dimensional tolerancing — Tolerance limits for general specification of linear and angular sizes (draft; German draft E DIN EN ISO 2768:2025, DIN Media; status: draft as of the DNB record)
- title-orig: DIN EN ISO 2768 (Entwurf) Geometrische Produktspezifikation (GPS) — Dimensionelle Tolerierung — Toleranzgrenzen für die allgemeine Spezifikation von linearen Größenmaßen und Winkelgrößenmaßen
- lang: en/de
- copyright: PW
- scope: Draft single-part successor to ISO 2768-1:1989 (general tolerances for linear and angular dimensions), re-titled in ISO 14405/ISO 22081 vocabulary as "tolerance limits for the general specification of linear and angular sizes"; title-level information only (German draft: 16 + 9 pages).
  Together with ISO 22081:2021 (which replaced ISO 2768-2) it moves the last part of the legacy ISO 2768 general-tolerance dialect into the GPS general-specification framework; content and table values not seen.
- governs: general (default) size tolerances on drawings that invoke ISO 2768 or its successor
- related: ISO 2768-1:1989; ISO 2768-2:1989 → ISO 22081:2021; din-2769-general-tolerances_din_2023; din-iso-2768-2-general-geometrical-tolerances_din_1991; iso-22081-general-geometrical-size-specifications_iso_2021
- source-of-info: DNB SRU record IDN 1374542326 (https://d-nb.info/1374542326)
- purchase: DIN Media (German draft); ISO; price not checked

### iso-ts-17863-moveable-assemblies_iso_2013
- cite: ISO/TS 17863:2013 Geometrical product specification (GPS) — Geometrical tolerancing of moveable assemblies (status: current per the 2025 German adoption); German adoption DIN ISO/TS 17863:2025 (DIN Media, 27 pages)
- title-orig: DIN ISO/TS 17863 Geometrische Produktspezifikation (GPS) — Geometrische Tolerierung für bewegliche Baugruppen
- lang: en/de
- copyright: PW
- scope: Technical specification for geometrical tolerancing of assemblies with moving parts (specifying assemblies in more than one position/configuration); title-level information only.
  Named in the digest gaps list; also cited as a GD&T standard in pei_2022's table.
- governs: specifications on assemblies in defined positions (beyond single-part GPS)
- related: ISO 1101; ISO 5459; gdt-am-pbf-lattices-review_pei_2022
- source-of-info: DNB SRU record IDN 136270752X (https://d-nb.info/136270752X)
- purchase: DIN Media; ISO; price not checked

### easy-gps-new-tolerancing-standard_anselmetti_2016
- cite: Anselmetti, B. (2016). EASY GPS : nouvelle génération de norme de cotation adaptée à l'ère numérique. Working document, Université Paris-Sud (version of 2016-02-11). HAL hal-01245498v3
- title-orig: EASY GPS : nouvelle génération de norme de cotation adaptée à l'ère numérique
- title-en: EASY GPS: a new generation of functional tolerancing standard for the digital environment
- lang: fr
- type: report (working document, ~120 pages of rules + ~150 pages of annexed examples; 285 pages)
- tier: T3
- copyright: FR (HAL deposit, "hal-authorisation-v1" distribution licence, no open licence)
- read-copy: https://hal.science/hal-01245498/file/EASY%20GPS%20ANSELMETTI%2011%20f%C3%A9v%202016.pdf (author deposit; preamble, symbol tables and part 1 contents read)
- found: 2026-11-10 HAL API title_t:(cotation AND (fonctionnelle OR ISO OR GPS)), language fr
- areas: P0-02, P0-03
- summary: A complete proposed tolerancing language by a French GPS author, written as a single self-contained "standard" that keeps almost all ISO graphical language but redefines and extends it for model-based use; the author warns that drawings using its new functions are not ISO-conformant.
  Core idea: every geometric element of a specification (nominal part, datums, partial zones, tolerance zone, annotation plane, measurement points, offset direction) is defined in the nominal CAD model, which is associated to the real part through the specification's datum system; every specification must be readable independently of others (strict independency principle).
  Marks definitions that differ from ISO without changing function (yellow) and new concepts beyond 2015 ISO standards (blue/"New"); listed significant differences: identical construction rules for datum systems and zones of collections with or without MMR/LMR; a count indicator nc for compound surfaces replacing UF over the frame and most CZ uses (with ordered collection types nr, kx, pc); an inclination specification for complex lines/surfaces replacing the double UF/CZ symbols; MMR/LMR on complex surfaces left pending.
  Adds symbol families: association criteria ([G] least squares, [CE] minimax outside material, [GA] least squares with variable angle), situation features ([PL], [SL], [RV], [GL], [PT]) named after kinematic joints, contact features ([CF], synchronous [CF1]) with mobility indicators, variable-distance datums [DV], partial-zone indicators and annotation-plane orientation indicators. Annex D gives metrology approaches for each concept.
- concepts: cotation fonctionnelle; modèle nominal; système de références; zone partielle; plan d'annotation; principe d'indépendance; élément de situation; élément de contact; compteur nc; [DV] distance variable; critères d'association [G]/[CE]/[GA]; exigence au maximum / minimum de matière
- stated-limitations: proposal; not conformant to ISO; author recommends using only standardised symbols until normalised; MMR/LMR on complex surfaces not settled
- follow-up: Anselmetti & Pierre 2016 Procedia CIRP 43:220–225 (already a lead in pei_2022 entry); Anselmetti CLIC method papers (HAL hal-03362459, ISO chains of dimensions)

### virtual-gauge-functional-metrology_pairel_1995
- cite: Pairel, É. (1995). Métrologie fonctionnelle par calibre virtuel sur machine à mesurer tridimensionnelle. Thèse de doctorat, Université de Savoie (LMecA, Annecy). HAL tel-00778258
- title-orig: Métrologie fonctionnelle par calibre virtuel sur machine à mesurer tridimensionnelle
- title-en: Functional metrology by virtual gauge on a coordinate measuring machine
- lang: fr
- type: thesis-phd
- tier: T2
- copyright: FR (HAL deposit, distribution authorisation only)
- read-copy: https://theses.hal.science/tel-00778258/file/metroparcalibvirtuel.pdf (author deposit; chapters on standardised tolerancing and references read)
- found: 2026-11-10 HAL API text_fulltext:"NF E 04-552"
- areas: P0-02, P1
- summary: Structured study of the geometrical tolerancing defined by the French (AFNOR) and ISO standards in force in the early 1990s, followed by a CMM "virtual gauge" verification approach (the latter belongs to Phase 1).
  Documents the French legacy dialect of that period and its ISO correspondences: NF E 04-552 (Nov 1983, general geometrical tolerancing, corresponds to ISO 1101:1983), NF E 04-554 (Dec 1988, datums and datum systems, a French standard preceding ISO 5459 equivalents), E 04-555 (ISO 2692 published by AFNOR, 1992), NF E 04-557 (cones, = ISO 3040:1990; tolerances only a form deviation, not the angle), NF E 04-558 (projected tolerance zone, 1983), E 04-559 (experimental, location tolerancing, 1991), E 04-561 (experimental, full reproduction of ISO 8015:1985), plus verification standards NF E 02-200 (1974) and NF E 10-105…E 10-108 (dimensional measurement methods: establishing specified datums, location deviations).
  Points out gaps in those texts: no precise criterion to associate a datum plane in the current NF E 04-554 (the previous edition had one), inconsistent symbolism for common datums, local size undefined by the standards; argues that composite theoretical surfaces (datum systems, MMR) are central and that CMM software of the time could not build datum systems conformant to the standard nor reproduce gauge checks.
- concepts: tolérancement normalisé; surface théorique composée; système de références; référence commune; exigence de l'enveloppe; exigence du maximum / minimum de matière; calibre virtuel; contrôle au marbre; NF E 04-552/-554/-557/-558, E 04-559, E 04-561, NF E 10-105…-108
- stated-limitations: standards as of 1995
- follow-up: new-semantics-standardized-tolerancing_pairel_1995; simpler-formal-tolerancing-model_leonard_2013 (later work of the same group)

### new-semantics-standardized-tolerancing_pairel_1995
- cite: Pairel, É. (1995). Proposition d'une nouvelle sémantique pour le tolérancement normalisé — principe de son contrôle sur machine à mesurer tridimensionnelle / Proposition of a new semantics for standardized tolerancing — principle of its verification on coordinate measuring machine. 7e Congrès International de Métrologie, Nîmes, Oct. 1995, pp. 76–81. HAL hal-00778262
- title-orig: Proposition d'une nouvelle sémantique pour le tolérancement normalisé — principe de son contrôle sur machine à mesurer tridimensionnelle
- lang: fr
- type: conference
- tier: T2
- copyright: FR (HAL deposit, distribution authorisation only)
- read-copy: https://hal.science/hal-00778262/file/Pairel_metro95_NouvelleSemantique_fr.pdf (French version, author deposit)
- found: 2026-11-10 HAL API text_fulltext:"NF E 04-552"
- areas: P0-02, P1
- summary: Argues that standardised tolerancing semantics derive from traditional gauging tools (calliper two-point size, surface plate, gauges), so that local size is ambiguous, undefined in the standards, possibly unmeasurable (shaft with a flat), infinite in number and incompatible with CMMs; and that French verification standards check position via a fitted pin (envelope) rather than the "real axis" of ISO.
  Proposes replacing these semantics with one association criterion for every feature: the envelope surface, outside the material and tangent to the real surface, minimising the enclosed volume ("minimal volume criterion"), and compares it numerically with least squares and minimax (Chebyshev).
- concepts: sémantique du tolérancement; dimension locale; surface enveloppe; critère du volume minimal; moindres carrés; minimax / Tschebyscheff; axe réel vs pige
- reported-results: numerical comparison with least-squares and minimax fits (as stated; values not extracted)
- follow-up: virtual-gauge-functional-metrology_pairel_1995

### geometrical-tolerances-measure-new-iso_humienny_2007
- cite: Humienny, Z. (2007). Tolerancje geometryczne – jak mierzyć zgodnie z nowymi normami ISO. Pomiary Automatyka Kontrola (PAK) 53(9 bis):497–498
- title-orig: Tolerancje geometryczne – jak mierzyć zgodnie z nowymi normami ISO
- title-en: Geometrical tolerances — how to measure according to the latest ISO standards
- lang: pl
- type: journal (short paper)
- tier: T2
- copyright: OL:CC-BY-3.0 (rights field of the Biblioteka Nauki OAI record)
- read-copy: https://bibliotekanauki.pl/articles/155937.pdf (Biblioteka Nauki repository copy)
- found: 2026-11-10 WebSearch "tolerancje geometryczne ISO GPS ASME różnice artykuł pdf Mechanik Humienny"
- areas: P0-02, P0-06
- summary: Short paper by the deputy chair of the Polish committee PKN/KT 48 and ISO/TC 213 expert on what changes for Polish users when national standards are replaced by ISO GPS.
  Key legacy-dialect difference: PN-EN ISO 1101:2006 replaced the Polish standard PN-78/M-02137 with the same set of symbols, but under PN-78/M-02137 the toleranced feature for parallelism, perpendicularity, angularity, coaxiality, position and symmetry was always the substitute (ideal-form associated) feature, so these tolerances did not limit form; under PN-EN ISO 1101 orientation tolerances limit orientation and form, and location tolerances limit location, orientation and form of the real feature.
  Notes that ASME Y14.5M-1994 uses identical symbols with different interpretations for several of them; that classical gauge-based metrology and point-based computational metrology usually give different values for the same part; and presents the ISO/TS 17450-2 uncertainty breakdown (correlation, specification, method, implementation, measurement uncertainty) and the need to account for specification uncertainty in conformity decisions.
- concepts: element zastępczy (substitute / associated feature); tolerancja kierunku / położenia / kształtu / bicia; niepewność specyfikacji; niepewność korelacji; operator specyfikacji; PN-78/M-02137; PN-EN ISO 1101:2006
- follow-up: Humienny, Specyfikacje geometrii wyrobów (GPS) — podręcznik europejski, WNT 2004 (textbook, Polish edition of the European GPS handbook); Mechanik 2007 nr 3–4 articles on new Polish standards

### gps-language-second-native-language_humienny_2020
- cite: Humienny, Z. (2020). Język specyfikacji geometrii wyrobów – tajemniczy i nieznany czy drugi język ojczysty każdego inżyniera? Mechanik 93(7):18–23. doi:10.17814/mechanik.2020.7.14
- title-orig: Język specyfikacji geometrii wyrobów – tajemniczy i nieznany czy drugi język ojczysty każdego inżyniera?
- title-en: Language of geometrical product specifications — mysterious and unknown, or the second native language of every engineer?
- lang: pl
- type: journal
- tier: T2
- copyright: FR (publisher PDF free on mechanik.media.pl; no licence statement found in the text)
- read-copy: https://www.mechanik.media.pl/pliki/do_pobrania/artykuly/22/2020_07_s0018.pdf (publisher version)
- found: 2026-11-10 WebSearch "tolerancje geometryczne ISO GPS ASME różnice artykuł pdf Mechanik Humienny"
- areas: P0-02
- summary: Worked example (disc with cylindrical and rectangular holes) of the 2017-era ISO GPS graphical language in its Polish adoptions (PN-EN ISO 1101:2017, 1660:2017, 2692:2014, 5458:2018, 5459:2011, 8015:2012), by the chair of PKN/KT 48.
  States that the first step in reading a drawing is to decide whether it follows ISO GPS or ASME Y14.5-2018, since many identical indications are interpreted differently; under the ISO 8015 invocation principle, citing any ISO GPS standard invokes the whole system unless a regional, national or company standard is named.
  Points out that ± tolerancing is unambiguous only for internal/external linear and angular sizes; that datum indication implies no form or orientation requirement on the datum feature (ISO 5459:2011), so flatness is added; that ISO 1101:2017 lists 17 filter symbols but defines no default filter, so a callout without a filter is incomplete; five associated-toleranced-feature modifiers (Ⓒ, Ⓖ, Ⓣ, Ⓧ, Ⓝ); that CZ in ISO 5458:2018 removed the conflict between ISO 5458:2000 (pattern implicitly equally spaced) and ISO 8015:2012 (each zone constrained only to datums), and SZ or CZ must be given when a degree of freedom is not locked by the datums; CZR and SIM; UF with all-around; terminology change "tolerance frame" → "tolerance indicator" in the 2017 edition.
- concepts: język specyfikacji geometrii; oznaczenie tolerancji (tolerance indicator; formerly ramka tolerancji); zasada powołania (invocation principle); filtr zamykania kulą CB; modyfikatory Ⓒ Ⓖ Ⓣ Ⓧ Ⓝ; CZ, SZ, CZR, SIM, UF; PKN/KT 48
- stated-limitations: single worked example
- follow-up: iso-gps-asme-definitions-measurands_humienny_2023; iso-5458-pattern-combined-specification_iso_2018

### pn-78-m-02137-form-location-tolerances_pkn_1978
- cite: PN-78/M-02137 Tolerancje kształtu i położenia. Nazwy i określenia / Tolerances of form and location — names and definitions (Polish standard, 1978; status: withdrawn, replaced by PN-EN ISO 1101:2006); companion PN-80/M-02138 Tolerancje kształtu i położenia. Wartości liczbowe (numerical values); predecessor PN-68/M-02137 Odchyłki kształtu i położenia. Nazwy i określenia
- title-orig: PN-78/M-02137 Tolerancje kształtu i położenia. Nazwy i określenia
- lang: pl
- copyright: PW (withdrawn standard; no free text seen)
- scope: Legacy Polish geometrical-tolerancing dialect (titles per industry documents that cite it; exact title wording of the 1978 edition from secondary citations).
  Interpretation difference recorded by geometrical-tolerances-measure-new-iso_humienny_2007: same symbols as ISO 1101, but for parallelism, perpendicularity, angularity, coaxiality, position and symmetry the toleranced feature was the substitute (ideal-form) feature, so these tolerances did not limit form deviations; a drawing re-read under PN-EN ISO 1101 therefore becomes more restrictive.
  Numerical values were in the separate standard PN-80/M-02138 (cited by a 1970s–80s Polish industry standard BN-70/1601-01).
- governs: form and location tolerances on legacy Polish drawings
- related: PN-EN ISO 1101:2006, PN-EN ISO 1101:2017; GOST 24642-81 (Soviet counterpart of the same era); geometrical-tolerances-measure-new-iso_humienny_2007
- source-of-info: geometrical-tolerances-measure-new-iso_humienny_2007; WebSearch summary of citations in Polish industry standards (bc.pollub.pl BN-70 1601-01-03, not opened)
- purchase: PKN (withdrawn editions on request); not checked

### csn-01-4401-form-position-tolerances_unm_1981
- cite: ČSN 01 4401 Základní ustanovení zaměnitelnosti. Tolerance tvaru a polohy. Základní pojmy a definice / Basic principles of exchangeability. Tolerances of form and position. Basic terms and definitions (Czechoslovak standard, approved 1981-03-17, effective 1981-06-01, 115 pages, Czech; in Slovakia as STN 01 4401, withdrawn 2006-08-01 and replaced by STN EN ISO 1101:2006); companion ČSN/STN 01 4405 … Tolerance tvaru a polohy. Číselné hodnoty / Numerical values (approved 1979-12-11, effective 1981-06-01, amendment a 03/1990; still listed as valid in the Slovak catalogue)
- title-orig: ČSN 01 4401 Základní ustanovení zaměnitelnosti. Tolerance tvaru a polohy. Základní pojmy a definice (Czech title reconstructed from the Slovak catalogue's Slovak/English titles; Czech wording not verified)
- lang: cs
- copyright: PW (withdrawn; catalogue data only)
- scope: Legacy Czechoslovak geometrical-tolerancing dialect: a 115-page terms-and-definitions standard in the "basic principles of exchangeability" series (the same series name as the Soviet/Russian "basic norms of interchangeability", ОНВ), with numerical tolerance values in a separate standard 01 4405, mirroring the Soviet GOST 24642-81 / 24643-81 and Polish PN-78/M-02137 / PN-80/M-02138 split into definitions and values.
  Related legacy drawing standard ČSN/STN 01 3136 (1982, prescribing limit deviations of dimensions on drawings) was replaced by STN ISO 406 in 1995.
  The Slovak catalogue shows the classification number 01 4401 carried over to STN EN ISO 1101.
  Content-level differences from ISO 1101 not seen in any source in this pass.
- governs: form and position tolerances on legacy Czechoslovak drawings
- related: STN/ČSN EN ISO 1101 (2006 →); STN 01 4405 (values, still valid in SK); GOST 24642-81; PN-78/M-02137 (pn-78-m-02137-form-location-tolerances_pkn_1978)
- source-of-info: ÚNMS SR API https://normy.normoff.gov.sk/api/standard/?name=STN%2001%204401 and ...4405, ...3136 (records 50513, 50516, 50517, 76425)
- purchase: ÚNMS SR (canBuyOnline=1 for 01 4401/4405); ČSN Online (Czech) not checked

### geometric-tolerances-course_fadon_2015
- cite: Fadón Salazar, F. (2015). Tema 2.4: Tolerancias geométricas (course "Expresión Gráfica / Dibujo Industrial", OpenCourseWare). Universidad de Cantabria. https://ocw.unican.es/pluginfile.php/2182/course/section/2028/tema_2.4.pdf
- title-orig: Tolerancias geométricas (Tema 2.4)
- title-en: Geometrical tolerances (lecture unit 2.4)
- lang: es
- type: course
- tier: T3
- copyright: OL:CC-BY-NC-SA-4.0 (OCW Unican course licence shown on the course page)
- read-copy: https://ocw.unican.es/pluginfile.php/2182/course/section/2028/tema_2.4.pdf (41 pages; symbol tables, principles and datum sections read)
- found: 2026-11-10 WebSearch "\"UNE 1-121\" tolerancias geométricas dibujos técnicos norma anterior UNE-EN ISO 1101"
- areas: P0-02
- summary: Spanish university lecture on geometrical tolerancing that cites, alongside the ISO/UNE-EN ISO standards, the legacy Spanish UNE series in which several GPS concepts were first published in Spain: UNE 1149:1990 (principle of independence and envelope Ⓔ; Spanish counterpart of ISO 8015:1985), UNE 1121-1:1991 (geometrical tolerances) and UNE 1121-2:1995 (maximum material requirement), UNE 1157:1995 (projected tolerance zone), UNE 1128:1995 (datums, datum targets: 3/2/1 targets for primary/secondary/tertiary), UNE 1122:1996 (cones; with EN ISO 3040:2012), UNE-EN 22768-2:1994 (ISO 2768-2:1989), UNE-CR-ISO 14638:2005 (GPS matrix).
  Its modifier table lists, per symbol, the standard defining it (e.g. Ⓟ UNE 1157, Ⓜ UNE 1121-2, Ⓛ UNE-EN ISO 2692, Ⓕ ISO 10579, Ⓔ UNE 1149, UZ, CZ, NC, ACS in ISO 1101), i.e. a 2015 Spanish teaching view that mixes legacy UNE and current ISO references.
- concepts: principio de independencia; requisito de máximo / mínimo material; condición de envolvente; reciprocidad; zona de tolerancia proyectada; estado libre; referencias parciales (datum targets); zona común CZ; UNE 1149, UNE 1121-1/-2, UNE 1157, UNE 1128, UNE 1122
- stated-limitations: teaching material; standard editions as cited in 2015, not verified against the AENOR catalogue
- follow-up: AENOR catalogue status of UNE 1121-1:1991 and UNE 1149:1990 (not checked)

### abnt-nbr-6409-geometrical-tolerancing_abnt_1997
- cite: ABNT NBR 6409:1997 Tolerâncias geométricas — Tolerâncias de forma, orientação, posição e batimento — Generalidades, símbolos, definições e indicações em desenho / Geometrical tolerancing — Tolerances of form, orientation, location and run-out — Generalities, symbols, definitions and indications on drawings (ABNT, committee CB-004; 19 pages; editions 1976, 12/1980, 05/1997; confirmed 08/2013, 10/2017, 05/2022; status: shown as "in force" on the catalogue page, which also carries a notice that the 05/1997 edition was cancelled — conflicting)
- title-orig: ABNT NBR 6409 Tolerâncias geométricas — Tolerâncias de forma, orientação, posição e batimento — Generalidades, símbolos, definições e indicações em desenho
- lang: pt
- copyright: PW
- scope: Brazilian national geometrical-tolerancing standard: general principles for indicating form, orientation, location and run-out tolerances, with their geometric definitions.
  No ABNT NBR ISO 1101 adoption was found in this pass; the 1997 edition was confirmed rather than revised in 2013, 2017 and 2022; the catalogue page states no ISO equivalence, so which ISO 1101 edition it corresponds to is open.
  Brazilian teaching material quoting it still groups form, position and "composite form-and-position" deviations (desvios compostos de forma e posição), mirroring the older ISO/Soviet grouping.
- governs: GD&T meaning on Brazilian drawings that cite ABNT
- related: ISO 1101 (edition counterpart not verified); ASME Y14.5 (used by Brazilian automotive/aerospace suppliers, per search summaries — not verified)
- source-of-info: https://normas.com.br/visualizar/abnt-nbr-nm/5373/... (ABNT catalogue partner page; WebFetch summary); WebSearch summaries of USP and COBENGE teaching documents (not opened)
- purchase: ABNT Coleção / normas.com.br, R$ 145,80 (shown 2026-11-10)

### uni-7226-geometrical-tolerances-legacy_uni_1986
- cite: UNI 7226-1:1986 (part 1, geometrical tolerancing: symbols, indications and definitions) and UNI 7226-2 (maximum material principle) — legacy Italian national standards (UNI; status: withdrawn/superseded; exact titles not verified)
- title-orig: UNI 7226-1 / UNI 7226-2 (Italian titles not retrieved)
- lang: it
- copyright: PW (withdrawn; catalogue facts only)
- scope: Italian national geometrical-tolerancing dialect before ISO adoption: retailer records of the Italian adoption UNI EN ISO 1101 (2013 edition record) state that it supersedes UNI 7226-1, and the UNI EN ISO 2692:2007 record states that it supersedes UNI 7226-2; current edition is UNI EN ISO 1101:2017 (published 2017-03-23).
  Italian university lecture notes still cite UNI 7226-1:1986 for geometrical-tolerance symbols alongside ISO 1101:2004 (search summary; not opened).
  Content-level differences from ISO 1101 not found in this pass.
- governs: geometrical tolerances on legacy Italian drawings
- related: UNI EN ISO 1101:2017; UNI EN ISO 2692:2007; UNI EN ISO 1660:1997; tech-product-documentation-iso-gps-asme_tornincasa_2019
- source-of-info: shop.standards.ie records for UNI EN ISO 1101:2013, UNI EN ISO 1101:2017 and UNI EN ISO 2692:2007 (WebSearch summaries, 2026-11-10)
- purchase: UNI store; not checked

### composite-multiple-segment-profile_kim_2016
- cite: 김준호 Kim, J.-H.; 장성호 Chang, S.-H.; 라두완 Ra, D.-W. (2016). Profile의 Composite와 Multiple Single-Segment Control의 비교 연구. 한국산업경영시스템학회지 (J. Soc. Korea Ind. Syst. Eng.) 39(4):1–6. doi:10.11627/jkise.2016.39.4.001
- title-orig: Profile의 Composite와 Multiple Single-Segment Control의 비교 연구
- title-en: A comparison study between composite and multiple single-segment profile control
- lang: ko
- type: journal
- tier: T2
- copyright: FR (free PDF on KoreaScience (KISTI); no licence statement found in the text)
- read-copy: https://koreascience.kr/article/JAKO201610235349601.pdf (publisher PDF via KoreaScience; fetched with WebFetch because curl did not get a response)
- found: 2026-11-10 WebSearch "기하공차 KS B 0608 KS B ISO 1101 ASME Y14.5 비교 논문"
- areas: P0-02
- summary: Korean study of two ASME profile-callout forms, composite profile (one symbol, two tolerance rows: upper row controls location and orientation to datums, lower row refines form/size, inter-feature relation and orientation without location) and multiple single-segment profile (separate single-segment frames each with its own datum references), on three drawing cases, comparing tolerance zones, datum use and order, and tolerance minimisation.
  States that ASME Y14.5M-1994 (its reference edition) names the multiple single-segment indication but does not explain its use, so the paper proposes usage rules; reports that many Korean firms use GD&T symbols weakly or incorrectly, and contrasts profile tolerancing with coordinate (± "좌표공차계") tolerancing, which accumulates tolerances and leaves zones undefined.
- concepts: 윤곽공차 (profile tolerance); 복합윤곽공차 (composite profile); 복수단 윤곽공차 (multiple single-segment profile); 기하공차 기입 틀 (feature control frame); 데이텀 순서 (datum precedence); 좌표공차계 (coordinate ± tolerancing); 이론적으로 정확한 치수 (basic dimension)
- stated-limitations: surface-profile cases with two-segment frames only; other 14 symbols left to future work
- follow-up: Kumoh National Institute of Technology dissertations on GD&T (ref. list); KS B 0608 / KS B ISO 1101 records (not found in this pass)

### ks-a-iso-1101-geometrical-tolerancing_kats_2021
- cite: KS A ISO 1101 제품의 형상 명세(GPS) — 기하 공차 — 형상, 자세, 위치 및 흔들림 공차 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and run-out (Korean Standard; revision notified 2021-12-15; previous revision 2016-11-30; status: current; adoption degree not shown)
- title-orig: KS A ISO 1101 제품의 형상 명세(GPS) — 기하 공차 — 형상, 자세, 위치 및 흔들림 공차
- lang: ko
- copyright: PW
- scope: Korean adoption of ISO 1101 (ISO edition counterpart not shown on the list).
  The KS handbook for machine elements (2023) lists the Korean GPS set with notification dates and status: KS B ISO 2692 (MMR/LMR/RPR, 최대 실체 요구사항 / 최소 실체 요구사항 / 상호 요구사항, revised 2020-12-31), KS B ISO 10579 (non-rigid parts, 2019-12-31), KS B ISO 3040 (cones, 2019-12-31), KS B ISO 2768-1 (general tolerances, 2019-12-31), KS B ISO 286-1/-2 (2021/2020), KS B ISO 129-1 (indication of dimensions and tolerances, 2020), and for texture the older KS B ISO 1302 (confirmed 2021-08-31) and KS B ISO 4287 (confirmed 2019-12-24), i.e. not yet the ISO 21920 generation at that date.
  The same list carries national product-standard tolerance dialects (P0-18 leads): KS B 0250 castings dimensional tolerances and machining allowances; KS B 0426 / 0427 hot die forgings (hammer/press; upset); KS B 0413 general dimensional tolerances for sheet-metal press work; KS B 0416 shearing; KS B 0428 general tolerances for gas-cut steel plate; KS B 0435 free forgings.
  An older national standard KS B 0608 (geometrical tolerance indication) was named in a search query only; its status was not found.
- governs: GD&T meaning on Korean drawings citing KS
- related: ISO 1101; JIS B 0021 (jis-b-0021-geometrical-tolerancing_jisc_1998); composite-multiple-segment-profile_kim_2016 (Korean ASME practice)
- source-of-info: https://www.kssn.net/handbook/ksdetail.do?itemNo=K001070000261 (2023 KS handbook — machine elements, contents list with notification dates; curl, no identity)
- purchase: KSA (kssn.net); price not checked

### geometrical-tolerances-verification_yoshimoto_1984
- cite: 吉本勇 Yoshimoto, I. (1984). 幾何公差とその検証. 精密機械 (J. Japan Soc. Precision Eng.) 50(2):430–434. doi:10.2493/jjspe1933.50.430
- title-orig: 幾何公差とその検証
- title-en: Geometrical tolerances and their verification
- lang: ja
- type: journal (explanatory article)
- tier: T3
- copyright: FR (J-STAGE free access; © JSPE)
- read-copy: https://www.jstage.jst.go.jp/article/jjspe1933/50/2/50_2_430/_pdf/-char/ja (scanned publisher version, text layer)
- found: 2026-11-10 J-STAGE API "幾何公差"
- areas: P0-02
- summary: Third of a series by a member of the JIS drafting committee, written as the main JIS geometrical-tolerancing standards were being issued (1982 enactments and a 1984 revision, per its table 1, whose list is an image not read).
  Records terminology changes of that time: 最大実体原理 (maximum material principle) renamed 最大実体公差方式, and 幾何学的公差表示方式 renamed 幾何公差表示方式; geometrical tolerances defined as permissible values of 14 kinds of geometrical deviation, grouped into form, orientation (姿勢), location and run-out tolerances.
  Dialect facts as of 1984: the envelope principle (包絡の原理, Ⓔ after the size tolerance) is explained but stated as not yet introduced into JIS; size is normally judged by two-point measurement; JIS has a clause on "datum setting" with the terms datum feature (データム形体) and simulated/practical datum feature (実用データム形体, e.g. a mandrel fitted to the bore); JIS had no standard on verification, and an ISO technical report on verification principles and methods for geometrical tolerances was in preparation.
  Explains position tolerance with datum precedence, MMR with the dynamic tolerance diagram, and run-out verification on a surface plate.
- concepts: 幾何偏差 14種; 形状公差 / 姿勢公差 / 位置公差 / 振れ公差; 包絡の原理; 最大実体公差方式 (formerly 最大実体原理); データム形体 / 実用データム形体; データムの設定; 動的公差線図; 2点測定
- stated-limitations: explanatory; based on the JIS texts of 1982–1984
- follow-up: jis-b-0021-geometrical-tolerancing_jisc_1998 (later revision); ISO/TR 5460 (verification principles, named by title only)

### tolerancing-multi-face-features_inui_1994
- cite: 乾正知 Inui, M.; 松木則夫 Matsuki, N.; 木村文彦 Kimura, F. (1994). 複数の面分からなる形体へ適用可能な幾何公差方式の提案. 精密工学会誌 60(6):837–841. doi:10.2493/jjspe.60.837
- title-orig: 複数の面分からなる形体へ適用可能な幾何公差方式の提案
- title-en: A geometric tolerancing method applicable to a feature with multiple faces
- lang: ja
- type: journal
- tier: T2
- copyright: FR (J-STAGE free access; © JSPE)
- read-copy: https://www.jstage.jst.go.jp/article/jjspe1986/60/6/60_6_837/_pdf/-char/ja (publisher version; abstract and introduction read)
- found: 2026-11-10 J-STAGE API "幾何公差"
- areas: P0-02, P1
- summary: Notes that JIS geometrical tolerancing defines tolerances only for geometric primitives (plane, cylinder, slot centre plane, etc.), which makes features of complex shape made of several faces hard to tolerance.
  Proposes an extension: a composite feature is represented by a parameterised form feature whose correct geometry varies with its size; position and orientation tolerances are defined as a spatial zone in which a correct-form instance of the feature must fit, measured relative to the datum, so that the method keeps the principle of independency and stays compatible with JIS; aimed at tolerance models inside CAD systems.
- concepts: 形体 (feature); 複合形体 (composite feature of several faces); パラメータ化された形状特徴; 独立の原則; 公差域; 公差モデル (tolerance model for CAD)
- stated-limitations: proposal; formalised for position and orientation of composite features
- follow-up: theory-geometric-tolerancing_requicha_1983 (contemporary formal models)

### gost-24642-form-location-tolerances-terms_gosstandart_1981
- cite: ГОСТ 24642-81 Основные нормы взаимозаменяемости. Допуски формы и расположения поверхностей. Основные термины и определения / Basic norms of interchangeability. Tolerances of form and location of surfaces. Basic terms and definitions (USSR state standard, 1981; interstate GOST; status: cancelled in the Russian Federation per two catalogues, replaced there by GOST R 53442 per zimina_2023; status in other CIS states not verified); companion ГОСТ 24643-81 … Числовые значения (numerical values; status not found)
- title-orig: ГОСТ 24642-81 Основные нормы взаимозаменяемости. Допуски формы и расположения поверхностей. Основные термины и определения
- lang: ru
- copyright: PW
- scope: Soviet terms-and-definitions standard for form and location tolerances, used together with the ESKD drawing standard GOST 2.308-79/2011 and the values standard GOST 24643-81; the basis of the legacy Russian dialect.
  Features recorded by geometric-accuracy-harmonisation-gost_zimina_2023: three groups — form, location (расположение, incl. orientation and run-out), and total form-and-location (суммарные) tolerances; an axis-intersection tolerance; a longitudinal-section profile tolerance and named partial form deviations (ovality, faceting, taper, barrel, saddle); coaxiality, symmetry, position and profile tolerances expressible in radial (R, T/2) or diametral (T) terms with a 2:1 relation; an informative appendix explaining orientation vs location deviations.
  The same split into a definitions standard and a numerical-values standard appears in the Polish (PN-78/M-02137, PN-80/M-02138) and Czechoslovak (ČSN 01 4401, 01 4405) standards of the same period.
- governs: form and location tolerances on legacy Soviet/Russian drawings (still met on legacy drawings)
- related: GOST 24643-81; GOST 2.308-79, GOST 2.308-2011, GOST R 2.308-2023; GOST R 53442-2015; pn-78-m-02137-form-location-tolerances_pkn_1978; csn-01-4401-form-position-tolerances_unm_1981
- source-of-info: geometric-accuracy-harmonisation-gost_zimina_2023; WebSearch summaries of meganorm.ru and files.stroyinf.ru catalogue entries (status "cancelled in RF")
- purchase: Russian standards distributors; not checked

### revised-jis-b0001-2019-review_hirano_2020
- cite: 平野重雄 Hirano, S.; 喜瀬晋 Kise, S.; 関口相三 Sekiguchi, S.; 奥坂一也 Okusaka, K.; 荒木勉 Araki, T. (2020). 設計・製図教育に及ぼす改正JIS B 0001:2019を俯瞰する. 図学研究 (Journal of Graphic Science of Japan) 54(2):39–45. doi:10.5989/jsgs.54.2_39
- title-orig: 設計・製図教育に及ぼす改正JIS B 0001:2019を俯瞰する
- title-en: Review of revised JIS B 0001:2019 that affects design and drawing education
- lang: ja
- type: journal (educational material)
- tier: T3
- copyright: FR (J-STAGE free access; © Japan Society for Graphic Science)
- read-copy: https://www.jstage.jst.go.jp/article/jsgs/54/2/54_39/_pdf/-char/ja (publisher version)
- found: 2026-11-10 J-STAGE API "サイズ公差"
- areas: P0-02
- summary: Review of JIS B 0001:2019 "technical drawings for mechanical engineering" (revised 2019-05-20), a Japan-specific umbrella standard with no ISO counterpart that compiles the JIS drawing rules for part and assembly drawings under JIS Z 8310.
  Argues that it still contains terminology errors, misused drawing rules and B 0001-specific interpretations; on tolerancing: carries over サイズ ("size") in the sense of 寸法 ("dimension") from JIS B 0401:2016 (least-squares size, size tolerance), and shows TEDs used alone (e.g. for tool sizes) although a TED is meaningful only with a geometrical tolerance (position, profile, angularity).
  Lists four ways to locate a hole centre: general tolerance, ± on the location dimension, ± plus position (a double specification the authors call contradictory), and TED plus position (zone from position only).
- concepts: JIS B 0001 機械製図 (national-only standard); JIS Z 8310 製図総則; 理論的に正確な寸法 (TED); 位置度公差; 普通公差; サイズ vs 寸法
- stated-limitations: educational viewpoint; same author group as size-tolerance-teaching-errors_hirano_2019
- follow-up: Hirano et al. 2022 図学研究 56(1):25 doi:10.5989/jsgs.56.1_25 (effect of JIS B 0401/0420-1:2016 size terminology on individual product standards; read, not entered: same argument); Hirano et al. 2019 図学研究 53(2-3):15 doi:10.5989/jsgs.53.2-3_15 (trends in JIS mechanical drawing standards; skimmed)

### pkn-kt48-business-plan_pkn_2022
- cite: Polski Komitet Normalizacyjny, KT 48 ds. Podstaw Budowy Maszyn (2022). Plan działania KT 48 (wersja 3, 2022-02-16). https://www.pkn.pl/sites/default/files/plan_dzialania_kt_48.pdf
- title-orig: Plan działania KT 48
- title-en: Business plan of technical committee KT 48 (fundamentals of machine design), Polish Committee for Standardization
- lang: pl
- type: report (standards-committee business plan)
- tier: T3
- copyright: FR (public PKN document; no licence stated)
- read-copy: https://www.pkn.pl/sites/default/files/plan_dzialania_kt_48.pdf (8 pages; PDF has a damaged xref, text extracted)
- found: 2026-11-10 WebSearch "\"PN-78/M-02137\" tolerancje kształtu i położenia" (side hit)
- areas: P0-02
- summary: Describes how the Polish national dialect is maintained: KT 48 mirrors ISO/TC 213, ISO/TC 1, ISO/TC 5/SC 5 and CEN/TC 290 (Vienna Agreement, ISO leads GPS work), votes on drafts and asks for international standards to receive PN status as soon as possible after publication, with only standards of particular importance for the machine industry prepared in a Polish-language version (others adopted in the original language).
  Background as stated: national GPS practices of the late 1980s (Germany, France, UK, Japan, USA) created trade barriers, leading to ISO/TC 213 in 1996; over 150 TC 213 documents in about 20 years and more than 20 in preparation; ISO 1101 revised three times since its 1983 roots; 26 participating and 27 observer members; Polish automotive suppliers receive customer drawings and must read ISO GPS; cites the ISO/TC 213 business plan (2008) estimate of 10–20 % cost reduction from complete specifications.
- concepts: PKN/KT 48; nadanie statusu PN (granting PN status to an international standard) vs polska wersja językowa (Polish-language version); CEN/TC 290; Vienna Agreement; Specyfikacje Geometrii Wyrobów (GPS) vs GDT (US term)
- stated-limitations: planning document; figures are the committee's own estimates
