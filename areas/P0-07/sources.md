# P0-07 — sources (L1)

Entries follow RESEARCH_GUIDELINES.md § 8.1 (literature) and § 8.2 (standards).
Cross-references: ISO 15708-3 is recorded in P0-05 (iso-15708-3_iso_2025); general uncertainty (GUM, ISO 14253, ISO 15530) is in P0-06.

## Dimensional CT performance verification (acceptance and reverification tests)

### iso-dis-10360-11-preview_iso_2021
- cite: ISO/DIS 10360-11:2021 Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the principle of X-ray computed tomography (CT) (draft international standard, ISO/TC 213 WG 10, ISO/CEN parallel processing as prEN ISO 10360-11; DIS ballot 2021-03-30 to 2021-06-22; status: project deleted at stage 40.98 in 2022; no published edition found on 2026-11-08)
- copyright: PW (draft); the free iTeh preview (first 15 pages: cover, contents, foreword, introduction, scope, normative references, clauses 3–5.1) was read
- read-copy: https://cdn.standards.iteh.ai/samples/73732/ba2dd407ec2b47aa93d1ab92880ceaae/ISO-DIS-10360-11.pdf (official sample preview)
- scope: Defines metrological characteristics and test methods for CMSs that use attenuation-contrast X-ray CT as a single sensor
  for dimensional measurement of technical workpieces; medical uses and native NDT uses (e.g. defect analysis) are excluded.
  Aims, where possible, at comparability with tactile and optical CMS characteristics (closely follows ISO 10360-2, -5 and -8).
  Covers several hardware configurations (Annex A) and scanning modes (Annex B: axial fan- and cone-beam, helical).
  MPEs apply to non-gradient homogeneous mono-material reference standards; surface roughness effects are not covered.
  Other sensors are covered only if used to set up CT measurements; multi-sensor measurements go to ISO 10360-9.
- governs: specification of CT-CMS accuracy by the manufacturer and the acceptance test, reverification test and interim check by the user.
- concepts (from the preview, paraphrased):
  - mandatory metrological characteristics per material class j (Pl plastic, Al aluminium, Fe steel):
    probing form dispersion error P_Form.Sph.D95%.j::CT (width of the spherical shell holding 95 % of the points on a test sphere),
    probing form error All P_Form.Sph.All.j::CT, probing size error All P_Size.Sph.All.j::CT (least-squares diameter minus calibrated diameter),
    volumetric length measurement error E_Vol.j::CT (two-point distance from fitted elements, e.g. sphere centres), each with an MPE;
    bidirectional length error E_Bi is referred to as an option (Annex D) and stated to be larger in magnitude than E_Vol in nearly all cases.
  - obstructive body: an uncalibrated piece of the same material class placed beside the reference standard to raise the penetration length.
  - maximum penetration length L_p (sum of path lengths through standard, obstructive body and auxiliary material) and the
    manufacturer-rated L_p,max(j), stated together with tube voltage, power, prefilter, exposure time and measurement parameters.
  - MPEs may be stated as a function of measured length L and penetrated length L_p (an example form A + B·L + C·L_p is given),
    and if needed of source-to-detector distance, measurement volume and temperature;
    minimum and maximum measurement volumes V1/V2 tied to magnifications M1/M2; single-scan projection time τ_min/τ_max.
  - pre-knowledge: characteristics assessed with prior knowledge (nominal composition, CAD geometry, nominal normals) carry a
    'PreK' or 'CAD' test qualifier; a full set of mandatory characteristics must be stated either with or without pre-knowledge.
  - specification is for reference standards in air; software version should be stated.
- contents seen in the table of contents (not read): material class concept and homogeneity (5.6), CTE of reference standards (5.6.4),
  roughness and form errors of reference standards (5.7), probing and length error test procedures (6.2, 6.3),
  conformity for acceptance, reverification and interim checks (7), data-sheet indication (9);
  Annex C reference standards for length errors; Annex D optional characteristics; Annex E resolution statements;
  Annex F (normative) adjustment for non-normal-CTE reference standards; Annex G (normative) test value uncertainty;
  Annex H reporting template; Annex I GPS matrix.
- related: ISO 10360-1, -2, -5, -8, -9 (CMM and optical-sensor parts); ISO 14253-1 and -5 (decision rule and test uncertainty, P0-06);
  ISO 10360-102:2026 (grammar of the metrological-characteristic symbols, see iso-10360-102-symbol-grammar_iso_2026);
  an earlier ISO/WD 10360-11 "Computed tomography" was deleted at stage 20.98 on 2013-02-18;
  VDI/VDE 2630-1.3 is the German guideline applying ISO 10360 to CT; ASME B89.4.23 is the US counterpart.
  ISO/TC 213 states that WG 10 continues to develop new ISO 10360 parts addressing CT (no project number given).
- source-of-info: https://cdn.standards.iteh.ai/samples/73732/ba2dd407ec2b47aa93d1ab92880ceaae/ISO-DIS-10360-11.pdf ;
  https://iss.rs/en/project/show/iss:proj:101831 (deletion of the EN adoption project) ; https://genorma.com/en/standards/iso-wd-10360-11 (2013 WD deleted) ;
  https://committee.iso.org/sites/tc213/home/projects/ongoing/ongoing-1.html (WG 10 statement)
- purchase: not purchasable as a published standard (no edition found); DIN EN ISO 10360-11:2021-04 draft listed as withdrawn by DIN Media.

### iso-10360-102-symbol-grammar_iso_2026
- cite: ISO 10360-102:2026 GPS — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 102: Grammar of symbols for metrological characteristics and their specifications (1st edition, status: current; EN ISO 10360-102:2026, STN EN ISO 10360-102 2026-05)
- copyright: PW
- scope: Specifies the grammar (structure) of the symbols used across the ISO 10360 series to identify CMS metrological characteristics
  and their specifications; does not define the meaning of the symbols or their components, which stay in the parts that introduce them.
- governs: how characteristic symbols such as P_Form.Sph.D95%.j::CT or E_Vol.j:PreK:CT,MPE are composed (qualifiers, test conditions, MPE suffix).
- related: all ISO 10360 parts, including the CT draft (iso-dis-10360-11-preview_iso_2021).
- source-of-info: https://normy.normoff.gov.sk/norma/142457/ (Slovak portal API record)
- purchase: national bodies; price not checked 2026-11-08.

## NDT CT standards (ISO 15708 series, EN 16016)

Common note: the ISO 15708 series (ISO/TC 135/SC 5, with CEN/TC 138 under the Vienna Agreement) replaced EN 16016-1..4:2011.
Part 3 (operation and interpretation) is recorded in P0-05 as iso-15708-3_iso_2025 and is not duplicated here.
Free previews (cover, contents, foreword, scope, normative references) were read from the Slovak portal.

### iso-15708-1-vocabulary-preview_iso_2024
- cite: ISO 15708-1:2024 Non-destructive testing — Radiation methods for computed tomography — Part 1: Vocabulary (3rd edition, 2024-10, status: current; EN ISO 15708-1:2024; STN EN ISO 15708-1 2025-01, 16 pp.)
- copyright: PW
- read-copy: https://normy.normoff.gov.sk/norma/139756/nahlad/ (official preview)
- scope: Terms used in CT, including generic imaging and radiography terms; some definitions are framed as discussion points
  to refocus general terms on the CT context. No normative references.
- governs: shared vocabulary for CT inspection and measurement (NDT side; the dimensional side uses ISO 10360-1 / VIM terms).
- related: replaces ISO 15708-1:2017 (2nd ed.; 2024 change: corrected terms 3.8, 3.9, 3.20, 3.27); EN 16016-1:2011 (withdrawn); ASTM E1316 (NDT terminology, section on CT; not checked in this pass).
- source-of-info: https://normy.normoff.gov.sk/norma/139756/ ; https://committee.iso.org/standard/87453.html
- purchase: ISO and national bodies; price not checked 2026-11-08.

### iso-15708-2-principles-preview_iso_2025
- cite: ISO 15708-2:2025 Non-destructive testing — Radiation methods for computed tomography — Part 2: Principles, equipment and samples (3rd edition, 2025-01, status: current; EN ISO 15708-2:2025; STN 2025-05, 28 pp.)
- copyright: PW
- read-copy: https://normy.normoff.gov.sk/norma/140300/nahlad/ (official preview)
- scope: General principles of industrial X-ray CT, the equipment and basic considerations on sample, materials and geometry;
  definitions of CT performance parameters and how they relate to system specifications; translational tomography and tomosynthesis excluded.
- governs: description of the CT chain and system stability/alignment prerequisites; sample suitability by material and size.
- contents seen (not read): advantages and limitations of CT; process steps (acquisition, reconstruction, visualisation and analysis);
  artefacts in CT images; sources, detectors, manipulation, storage; CT system stability (X-ray, manipulator); geometric alignment;
  sample size/shape; materials, including a table of X-ray voltage versus 10 % transmission; Annex A system components
  (2025 change adds photon counting detectors as an example of semiconductor detectors).
- related: normative references ISO 15708-1, -3, -4 and ISO 9712 (NDT personnel qualification); replaces ISO 15708-2:2017; EN 16016-2:2011 (withdrawn); ASTM E1441.
- source-of-info: https://normy.normoff.gov.sk/norma/140300/
- purchase: ISO and national bodies; price not checked 2026-11-08.

### iso-15708-4-qualification-preview_iso_2025
- cite: ISO 15708-4:2025 Non-destructive testing — Radiation methods for computed tomography — Part 4: Qualification (2nd edition, 2025-06, status: current; EN ISO 15708-4:2025 supersedes EN ISO 15708-4:2019; STN 2025-09, 20 pp.)
- copyright: PW
- read-copy: https://normy.normoff.gov.sk/norma/141041/nahlad/ (official preview)
- scope: Guidance on qualifying the performance of a CT system for given testing tasks; definitions of CT performance parameters
  and their relation to system specifications; industrial CT only.
- governs: qualification of a CT test procedure (defect testing and dimensional testing) and of the CT system itself.
- contents seen (not read):
  qualification of defect testing (objects and features, feature detectability, system parameterisation, verification of suitability,
  consistency check, documentation); qualification of dimensional testing (test and measurement task, parameterisation, degree of accuracy,
  consistency check, documentation); qualification of the CT system (integral overall system verification; component checks:
  manipulation system, image scale, beam axis perpendicularity, tube focal spot, tube stability, detector, reconstruction, visualisation;
  documentation); an example CT system resolution evaluation with recommendations for reference objects and a density resolution
  measurement method with high- and low-energy reference objects (2025 edition corrects insert density values and grey values in 6.4.4).
- related: replaces ISO 15708-4:2017; EN 16016-4:2011 (withdrawn 2019); normative references ISO 15708-1 and ISO 15708-3:2025;
  ASTM E1695 (CT system performance) and VDI/VDE 2630-1.3 / ISO 10360-11 draft for the dimensional counterpart.
- source-of-info: https://normy.normoff.gov.sk/norma/141041/
- purchase: ISO and national bodies; price not checked 2026-11-08.

### en-16016-ct-series_cen_2011
- cite: EN 16016-1/-2/-3/-4:2011 Non destructive testing — Radiation methods — Computed tomography — Part 1: Terminology; Part 2: Principle, equipment and samples; Part 3: Operation and interpretation; Part 4: Qualification (CEN/TC 138; status: withdrawn, replaced by EN ISO 15708-1..4; STN adoptions withdrawn 2019-09)
- copyright: PW
- scope: European predecessor of ISO 15708 (ISO 15708 parts 1–4 were developed from it); same four-part split.
- governs: historical reference for papers before 2017 that cite EN 16016.
- related: ISO 15708-1..4 (current); DIN EN 16016 series (German adoption).
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=16016 (records 2012, isValid 0; part 4 withdrawn 2019-09-01)
- purchase: withdrawn; not checked.

## VDI/VDE 2630 series (Germany): computed tomography in dimensional measurement

Common note: published by VDI/VDE-GMA (Fachbereich Fertigungsmesstechnik; newer parts by Fachbereich Anwendung der Mess- und Sensortechnik),
sold through DIN Media (formerly Beuth); German text authoritative, most parts bilingual German/English.
Public sources read: the series page https://www.vdi.de/2630, each detail page (Kurzreferat = abstract), and the free table-of-contents
preview PDFs that VDI posts (www.vdi.de/fileadmin/pages/vdi_de/redakteure/richtlinien/inhaltsverzeichnisse/<id>.pdf).
The documents carry "reproduction – even for internal use – not permitted" and state that use is "subject to the licensing conditions
in the VDI Notices"; these terms were not read and are flagged for the orchestrator (they apply to the purchased texts; only public previews were read).
Series plan as printed in Blatt 1.3 (2011): 1.1 fundamentals, 1.2 influencing variables, 1.3 ISO 10360 application, 1.4 measurement procedures
and comparability; 2.1 uncertainty, 2.2 test-process suitability, 2.3 parameter determination with test specimens; 3.1 software test —
later parts were renumbered (2.1 now covers uncertainty and suitability together; 2.2/2.3 now cover simulation).

### vdi-vde-2630-1-1-fundamentals_vdi_2016
- cite: VDI/VDE 2630 Blatt 1.1:2016-11 Computertomografie in der dimensionellen Messtechnik — Grundlagen und Definitionen / Computed tomography in dimensional measurement — Fundamentals and definitions (32 pp., German/English; status: reviewed and confirmed)
- lang: de, en
- copyright: PW
- read-copy: https://www.vdi.de/fileadmin/pages/vdi_de/redakteure/richtlinien/inhaltsverzeichnisse/2480233.pdf (TOC preview) and the vdi.de detail page
- scope: Defines terms of industrial CT with the focus on dimensional measurement (lengths, angles), transferable to other CT uses;
  grouped into general terms, radiation sources, radiation detectors, scan (acquisition) parameters, image reconstruction, artefacts,
  dimensional measuring; with symbols where needed, an annex describing a CT measurement procedure, an annex on resolution terms,
  and German and English term indexes.
- governs: vocabulary for dimensional CT (German/English term pairs).
- related: supersedes the earlier 1.1 edition and, per one catalogue listing, absorbs VDI/VDE 2630 Blatt 1.4:2010-06 (measurement procedure and comparability, now inactive);
  ISO 15708-1 (NDT vocabulary).
- source-of-info: https://www.vdi.de/mitgliedschaft/vdi-richtlinien/details/vdivde-2630-blatt-11-computertomografie-in-der-dimensionellen-messtechnik-grundlagen-und-definitionen
- purchase: VDI/DIN Media, from 104.00 EUR incl. VAT, checked 2026-11-08.

### vdi-vde-2630-1-2-influencing-variables_vdi_2018
- cite: VDI/VDE 2630 Blatt 1.2:2018-06 Computertomografie in der dimensionellen Messtechnik — Einflussgrößen auf das Messergebnis und Empfehlungen für dimensionelle Computertomografie-Messungen / Influencing variables on measurement results and recommendations for computed tomography dimensional measurements (27 pp.; replaces 2010-11; draft 2016-12; status: current; a revision project is listed with a planned date 2028-04)
- lang: de, en
- copyright: PW
- read-copy: https://www.vdi.de/fileadmin/pages/vdi_de/redakteure/richtlinien/inhaltsverzeichnisse/2810320.pdf (TOC preview) and the vdi.de detail page
- scope: Describes typical influencing variables on dimensional CT results and classifies the dimensional measurement tasks CT can address;
  applies to axial CT (workpiece rotating about a fixed axis orthogonal to the beam), with X-ray tubes or linear accelerators as sources,
  fan-beam and cone-beam alike; describes a typical industrial CT set-up; annex gives a good practice guide for quality assurance of dimensional CT.
  The revision project states it is the basis for determining CT measurement uncertainty and will update the 2018 edition to the state of the art.
- governs: identification of uncertainty contributors (influence factors) and good practice for dimensional CT.
- contents seen: scope; symbols; classification of dimensional measurement tasks with CT; influencing variables and typical effects; annex good practice guide.
- source-of-info: https://www.vdi.de/mitgliedschaft/vdi-richtlinien/details/vdivde-2630-blatt-12-computertomografie-in-der-dimensionellen-messtechnik-einflussgroessen-auf-das-messergebnis-und-empfehlungen-fuer-dimensionelle-computertomografie-messungen-1
- purchase: VDI/DIN Media, from 96.60 EUR incl. VAT, checked 2026-11-08.

### vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011
- cite: VDI/VDE 2630 Blatt 1.3:2011-12 = VDI/VDE 2617 Blatt 13:2011-12 Leitfaden zur Anwendung von DIN EN ISO 10360 für Koordinatenmessgeräte mit CT-Sensoren / Guideline for the application of DIN EN ISO 10360 for coordinate measuring machines with CT sensors (draft 2009-08; status: current per DIN Media)
- lang: de, en
- copyright: PW
- read-copy: https://www.vdi.de/fileadmin/pages/vdi_de/redakteure/richtlinien/inhaltsverzeichnisse/1804694.pdf (5-page preview: contents, preliminary note, introduction with series overview)
- scope: Specifies characteristics describing the accuracy of CMMs with X-ray CT sensors and procedures for testing them,
  following DIN EN ISO 10360 (the German predecessor of the CT-specific ISO 10360 part).
- governs: acceptance test and monitoring (reverification / interim check) of CT measuring systems in German practice.
- contents seen: fundamentals; sensor types; acceptance test with probing error and length measurement error;
  monitoring (test specimens, implementation, analysis); material- and geometry-dependent influence (measuring calibrated workpieces,
  calibrated test specimens); Annex A structural resolution for dimensional measurements (structural standard, definition, test, statement);
  Annex B old and new symbol notation.
- related: ISO/DIS 10360-11 (iso-dis-10360-11-preview_iso_2021); VDI/VDE 2617 series (CMM; Blatt 6.x optical, Blatt 7 simulation, Blatt 8 task-specific uncertainty / test-process suitability).
- source-of-info: https://vdi.de/richtlinien/details/vdivde-2617-blatt-13-vdivde-2630-blatt-13-vdivde-2617-blatt-13-accuracy-of-coordinate-measuring-machines-characteristics-and-their-testing-guideline-for-the-application-of-din-en-iso-10360-for-coordinate-measuring-machines-with-ct-sensors-vdivde-2630-blatt-13-computed-tomography-in-dimensional-measurement-guideline-for-the-application-of-din-en-iso-10360-for-coordinate-measuring-machines-with-ct-sensors ;
  https://www.dinmedia.de/en/technical-rule/vdi-vde-2617-blatt-13-vdi-vde-2630-blatt-1-3/143044428
- purchase: DIN Media; price not recorded 2026-11-08.

### vdi-vde-2630-1-4-procedure-comparability_vdi_2010
- cite: VDI/VDE 2630 Blatt 1.4:2010-06 Computertomografie in der dimensionellen Messtechnik — Messverfahren und Vergleichbarkeit / Measurement procedure and comparability (status: inactive/withdrawn; one catalogue lists it as superseded by Blatt 1.1:2016-11)
- lang: de
- copyright: PW
- scope: Measurement procedures of dimensional CT and the comparability of CT results with other coordinate measurement methods (from title only; no abstract seen).
- governs: historical; cited by earlier CT metrology papers.
- source-of-info: https://standards.globalspec.com/std/9914170/vdi-vde-2630-blatt-1-4 (via search snippet; page not opened)
- purchase: withdrawn.

### vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015
- cite: VDI/VDE 2630 Blatt 2.1:2015-06 Bestimmung der Messunsicherheit und der Prüfprozesseignung von Koordinatenmessgeräten mit CT-Sensoren / Determination of the uncertainty of measurement and the test process suitability of coordinate measurement systems with CT sensors (47 pp.; draft 2013-04; reviewed and confirmed) + Berichtigung (corrigendum) 2023-04 (19 pp., free)
- lang: de, en
- copyright: PW (guideline); the corrigendum is free of charge from VDI (FR, with the same reproduction notice)
- read-copy: TOC preview https://www.vdi.de/fileadmin/pages/vdi_de/redakteure/richtlinien/inhaltsverzeichnisse/2283256.pdf ;
  corrigendum full text https://www.vdi.de/fileadmin/pages/vdi_de/redakteure/richtlinien/inhaltsverzeichnisse/3419728.pdf
- scope: Procedure to determine the task-specific measurement uncertainty of CMMs with CT sensors and, with the tolerance, the test-process
  suitability ratio, so that measurement and manufacturing processes can be matched.
  Uses calibrated workpieces (the experimental approach of ISO 15530-3, P0-06).
- governs: uncertainty statement per characteristic and the suitability decision of a CT inspection process.
- contents seen: uncertainty and its relation to test-process suitability; factors influencing the uncertainty of the test process;
  determination with calibrated workpieces; verification of test-process suitability; interim check;
  Annex A worked example with calibrated workpieces; Annex B special cases (inaccessible features, free-form surfaces).
- reported-results (corrigendum, replacement tables of the Annex A example, paraphrased): repeated measurements (20 repeats over three days,
  three operators) of one calibrated and three uncalibrated workpieces per characteristic; budget terms u_cal (from calibration certificate),
  u_drift (from recalibration), u_P (measurement process, including uncalibrated parts, number of workpieces m = 4),
  u_W (workpiece: form/roughness included in u_P when Annex A conditions hold; CTE term from temperature range and steel α),
  systematic deviation b not corrected but added to U (k = 2); suitability ratio g_PP compared with a limit G_PP
  (e.g. a position characteristic with tolerance 0.2 mm and G_PP 0.3; a diameter example gives U_MP ≈ 0.058 mm and g_PP 0.29 → suitable);
  one- or two-sided tolerance handling refers to VDI/VDE 2617 Blatt 8. The corrigendum also replaces the data files on the guideline's CD-ROM.
- related: ISO 15530-3 and ISO 14253-1 (P0-06); VDI/VDE 2617 Blatt 8 (test-process suitability for CMMs); VDA 5 (P0-06).
- source-of-info: https://www.vdi.de/mitgliedschaft/vdi-richtlinien/details/vdivde-2630-blatt-21-computertomografie-in-der-dimensionellen-messtechnik-bestimmung-der-messunsicherheit-und-der-pruefprozesseignung-von-koordinatenmessgeraeten-mit-ct-sensoren
- purchase: VDI/DIN Media, from 138.30 EUR incl. VAT; corrigendum free; checked 2026-11-08.

### vdi-vde-2630-2-2-simulation-software-draft_vdi_2026
- cite: VDI/VDE 2630 Blatt 2.2 Entwurf:2026-01 Bestimmung der Messunsicherheit durch Simulation — Basisqualifizierung von Software zur Durchstrahlungssimulation / Determination of measurement uncertainty by simulation — Basic qualification of software for radiation simulation (draft, 24 pp., German only; comments until 2026-06-30)
- lang: de
- copyright: PW
- read-copy: https://www.vdi.de/fileadmin/pages/vdi_de/redakteure/richtlinien/inhaltsverzeichnisse/3621434.pdf (TOC preview) and the detail page
- scope: Requirements on X-ray transmission (radiographic) simulation software and a test framework for its "basic qualification":
  checks of basic functions and sufficient physical correctness for dimensional CT of industrial parts; a successful basic qualification is
  stated as a precondition for using such simulation to determine task-specific uncertainty (GUM Supplement 1 / JCGM 101, VDI/VDE 2617 Blatt 7).
- governs: qualification of simulation software used for virtual-CT uncertainty evaluation.
- contents seen: requirements on simulation software; test framework with 2D tests named free beam (2D-FB-1), hole foil (2D-HS-1),
  half-space edge (2D-WE-1, -2), double-wire bridge (2D-DW-1), step wedge (2D-SW-3) and a 3D test; evaluation and report of test results;
  annexes on an evaluation software (image processing toolbox), a JSON file interface for scenario description, and a list of provided files.
- related: ISO/TS 15530-4 (P0-06); vdi-vde-2630-2-3-digital-twin-project_vdi; gum-supplement1-monte-carlo_jcgm_2008 (P0-06).
- source-of-info: https://www.vdi.de/mitgliedschaft/vdi-richtlinien/details/vdivde-2630-blatt-22-computertomografie-in-der-dimensionellen-messtechnik-bestimmung-der-messunsicherheit-durch-simulation-basisqualifizierung-von-software-zur-durchstrahlungssimulation-1
- purchase: VDI/DIN Media draft, from 104.00 EUR incl. VAT, checked 2026-11-08.

### vdi-vde-2630-2-3-digital-twin-project_vdi
- cite: VDI/VDE 2630 Blatt 2.3 (project) Bestimmung der Messunsicherheit durch Simulation — Qualifizierung von digitalen Nachbildungen von CT-Simulationen / Qualification of digital replicas (digital models) of CT simulations (project; planned issue 2027-08)
- lang: de
- copyright: PW (not yet published)
- scope: Planned guideline for a standardised test of whether the dimensional results of a digital model of a specific CT measurement
  are compatible with the results of the real measurement, under additionally defined boundary conditions;
  stated as the second precondition (besides 2.2 basic software qualification) for simulation-based task-specific uncertainty.
- governs: validation of a CT "digital twin" of a measurement for uncertainty purposes.
- source-of-info: https://www.vdi.de/mitgliedschaft/vdi-richtlinien/details/vdivde-2630-blatt-23-computertomografie-in-der-dimensionellen-messtechnik-bestimmung-der-messunsicherheit-durch-simulation-qualifizierung-von-digitalen-nachbildungen-von-ct-simulationen
- purchase: not published.

## ASTM E07.01 computed tomography standards (USA)

Common note: ASTM Subcommittee E07.01 (Radiography, X and gamma method).
ASTM web pages refuse automated access (403) and the ASTM store pages carry a notice prohibiting AI use of ASTM standards and related IP;
that page content is excluded (excluded.md) and not used.
The entries below record only designation, title, edition and status (bibliographic facts from search-result listings and retailer catalogues),
plus how other corpus sources use them. Scope wording must come from the purchased texts read by a human, or from third-party literature.

### astm-e1441-ct-guide_astm_2019
- cite: ASTM E1441-19 Standard Guide for Computed Tomography (CT) (status: current; a retailer lists a 2026 reapproval E1441-19(2026); earlier editions 2000, 2011 replaced)
- copyright: PW
- scope: not recorded (see common note); the title identifies it as the general CT guide of ASTM, referred to by ASTM E1570 for CT fundamentals.
- governs: CT fundamentals and terminology background (NDT side).
- related: ISO 15708-2 (principles); ASTM E1316 (NDT terminology, section on CT; not checked).
- source-of-info: https://shop.standards.ie/en-ie/standards/astm-e-1441-2019-r2026-139822_saig_astm_astm_4018584/ (title/edition only)
- purchase: ASTM, ANSI, national resellers; price not checked.

### astm-e1570-ct-examination_astm_2019
- cite: ASTM E1570-19 Standard Practice for Fan Beam Computed Tomographic (CT) Examination (status: current; ANSI lists E1570-19(2026) reaffirmation; a revision is in progress per search listings; some catalogues give the title without "Fan Beam")
- copyright: PW
- scope: not recorded (see common note); title identifies an examination practice for fan-beam CT.
- governs: performing and documenting CT examinations (NDT side).
- related: ISO 15708-3 (P0-05); ASTM E1441, E1672.
- source-of-info: https://webstore.ansi.org/standards/astm/astme1570192026 (title/edition only)
- purchase: ASTM, ANSI; price not checked.

### astm-e1672-ct-system-selection_astm_2012
- cite: ASTM E1672-12(2020) Standard Guide for Computed Tomography (CT) System Selection (status: current per the E07.01 listing; one retailer marks the 2012 edition superseded)
- copyright: PW
- scope: not recorded (see common note); the title identifies a guide for translating application needs into CT system requirements.
- governs: specification of CT system capability against inspection tasks.
- source-of-info: https://shop.standards.ie/en-ie/standards/astm-e-1672-2012-140067_saig_astm_astm_303006 (title/edition only)
- purchase: ASTM, ANSI; price not checked.

### astm-e1695-ct-system-performance_astm_2020
- cite: ASTM E1695-20e1 Standard Test Method for Measurement of Computed Tomography (CT) System Performance (status: current; a revision is in progress per search listings)
- copyright: PW
- scope: not recorded from ASTM pages (see common note). Corpus literature describes it as the ASTM method for spatial resolution (MTF) and
  contrast sensitivity (contrast discrimination function) from a scan of a uniform cylinder; to be confirmed from literature entries in later passes.
- governs: image-quality performance (resolution, contrast sensitivity) of CT systems, not dimensional accuracy.
- related: ISO 15708-4 (resolution evaluation example and density resolution); ASTM E1935.
- source-of-info: https://www.astm.org/jurisdiction-e0701 (designation via search listing; page itself 403)
- purchase: ASTM, ANSI; price not checked.

### astm-e1935-ct-density_astm_1997
- cite: ASTM E1935-97(2019) Standard Test Method for Calibrating and Measuring CT Density (status: current)
- copyright: PW
- scope: not recorded (see common note); title identifies a density calibration method for X- and gamma-ray CT.
- governs: CT grey value to density calibration (relevant to material identification and porosity/density measurement).
- source-of-info: https://store.astm.org/e1935-97r19.html (designation via search listing only)
- purchase: ASTM; price not checked.

### astm-e1814-ct-castings_astm_2025
- cite: ASTM E1814-25 Standard Practice for Computed Tomographic (CT) Examination of Castings (status: current; replaces E1814-14(2022))
- copyright: PW
- scope: not recorded (see common note); title identifies a product-specific CT examination practice for castings.
- governs: CT examination of castings (defect side; cross-reference P0-10).
- source-of-info: https://standards.iteh.ai/catalog/standards/astm/c502d28c-4ab3-4049-a0b5-aedfa3b136d3/astm-e1814-14-2022 (title only; ASTM preview PDFs not downloaded because of the AI-use notice)
- purchase: ASTM; price not checked.

## ASME B89.4.23 (USA) and the NIST studies behind its test positions

### asme-b89-4-23-xct-performance-evaluation_asme_2020
- cite: ASME B89.4.23-2020 X-Ray Computed Tomography (CT) Performance Evaluation (ASME B89.4 Coordinate Metrology committee; dated 2020-11-30 per the Chinese national standards library record, released early 2021 per NIST authors; 40 pp.; status: current)
- copyright: PW
- scope: Specifies the dimensional measurement accuracy of industrial X-ray CT systems for length (sphere centre-to-centre), size and form
  measurands on sphere-based test objects of homogeneous material, with an obstructing body; three material classes (plastic polymers,
  aluminium alloys, steel alloys); other materials, multi-material workpieces, density gradients and medical CT are out of scope;
  applies to measurements at the material–air interface including internal cavities; the test object combines spheres with an uncalibrated obstructing body
  of arbitrary shape to imitate the material influence of complex workpieces; systems with several sources, detectors or scan modes may be specified per scan mode; does not mandate testing (extent and cost are
  negotiated between manufacturer and user); gives no MPEs for detecting high spatial-frequency form errors (contrast sensitivity limits under heavy penetration).
- governs: acceptance and reverification testing of dimensional CT in US practice.
- details as reported by Muralikrishnan et al. 2021 (P0-09: b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021):
  three test types (sphere centre-to-centre distance error, sphere form error, sphere size error); test requirements for one, two or three rated material classes;
  for one rated material, 112 test lengths in four planes (28 per plane, at least eight spheres per plane): horizontal, vertical, diagonal (~45° to the rotation axis)
  and one user-chosen plane, six mandatory line orientations in the first three planes; planes split between two magnifications M1, M2;
  at least one line per plane ≥ 66 % of the longest possible length in that plane; 32 form values from unconstrained least-squares spheres;
  2D or 3D reference objects allowed, multiple scans permitted.
- related: ISO/DIS 10360-11 (iso-dis-10360-11-preview_iso_2021; similar material classes and obstructive bodies); VDI/VDE 2630-1.3; ASME B89.7.5 (traceability via performance tests, P0-06 asme-b89-7-series-other_asme);
  ASME B89.4.10360.2 (US adoption of ISO 10360-2; not checked).
- source-of-info: https://eshop.normservis.sk/norma/asme-b89-4-23-2020-30.11.2020.html ; https://ndls.org.cn/standard/detail/499568c640e7f618eeb70da71ac077e3 ; library/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.txt (P0-09 copy) ;
  https://online.standard.no/nb/asme-b89423 (listing)
- purchase: ASME, ANSI (webstore 403 to automated access), resellers; normservis.sk shows "price on request, sold out" 2026-11-08.

### xct-performance-detector-geometry-errors_muralikrishnan_2019
- cite: Muralikrishnan, B.; Shilling, M.; Phillips, S.; Ren, W.; Lee, V.; Kim, F. (2019). X-ray computed tomography instrument performance evaluation, Part I: Sensitivity to detector geometry errors. Journal of Research of NIST 124:124014. doi:10.6028/jres.124.014
- lang: en
- type: journal
- tier: T1
- copyright: PD (US federal government work, NIST)
- read-copy: https://nvlpubs.nist.gov/nistpubs/jres/124/jres.124.014.pdf (publisher version)
- found: 2026-11-08 Crossref "X-ray computed tomography instrument performance evaluation ASME B89.4.23" (JRES filter)
- areas: P0-07, P0-09, P1-03
- summary: Simulation study supporting the ASME and ISO CT performance-test drafts: how detector location and orientation errors in cone-beam CT
  change sphere centre-to-centre distance errors and sphere form errors across the measurement volume, to find test positions that are
  most sensitive to each error. Introduces a "single-point ray tracing" method (forward-project sphere centres with the erroneous geometry,
  back-project assuming ideal geometry, least-squares intersection) and validates it against full radiograph-simulation + reconstruction + surface determination.
  States that, at the time, VDI/VDE 2617-13 was the only published guideline and its tests were not exhaustive.
- concepts: performance evaluation; documentary standards as a traceability route (ASME B89.7.5); detector geometry errors (position X/Y/Z, tilt, slant/in-plane rotation);
  sphere centre-to-centre distance error; form error (max minus min residual of a least-squares sphere); face and body diagonals; single-point ray tracing; radiograph-based method.
- inputs/outputs: nominal geometry (source–axis 400 mm, source–detector 1177 mm) and individual geometry error magnitudes → distance and form error sensitivity maps; recommended sphere positions.
- reported-results: recommends eight spheres at index angles 0°, 90°, 180°, 270°, as far from the axis as possible, at the lowest and highest positions,
  giving four face diagonals and four body diagonals sensitive to detector errors; sphere form error far from the central ray is a quick check for some detector errors;
  single-point ray tracing ran in under 5 min versus hours for the radiograph-based method with comparable results.
- stated-limitations: cone-beam, stationary detector, non-helical scanning only; one geometry; other error sources (beam hardening, scatter etc.) not studied.
- follow-up: Ferrucci 2015 review (doi:10.1088/0957-0233/26/9/092003); Kumar 2011 (doi:10.1088/0957-0233/22/3/035105); Ametova 2018; Aloisi 2017.

### xct-performance-rotation-stage-errors_muralikrishnan_2019
- cite: Muralikrishnan, B.; Shilling, M.; Phillips, S.; Ren, W.; Lee, V.; Kim, F. (2019). X-ray computed tomography instrument performance evaluation, Part II: Sensitivity to rotation stage errors. Journal of Research of NIST 124:124015. doi:10.6028/jres.124.015
- lang: en
- type: journal
- tier: T1
- copyright: PD (US federal government work, NIST)
- read-copy: https://nvlpubs.nist.gov/nistpubs/jres/124/jres.124.015.pdf (publisher version)
- found: 2026-11-08 Crossref (same query)
- areas: P0-07, P0-09, P1-03
- summary: Companion to Part I for rotation stage errors: rotation axis location error and error motions (axial, radial, wobble, encoder scale),
  each studied in isolation, with recommended sphere centre locations that are most sensitive for use by standards committees.
  Parameterisation follows Ferrucci et al.; a fixed axis tilt relative to the detector is treated as a detector angular error by the coordinate convention.
- concepts: rotation axis location; axial, radial, wobble error motions; encoder scale error; sensitivity analysis; test position design.
- inputs/outputs: same geometry as Part I → distance and form error sensitivities per stage error.
- stated-limitations: single geometry (400 mm / 1177 mm); simulated error magnitudes intentionally large for visibility.

### xct-performance-magnifications_jaganmohan_2021
- cite: Jaganmohan, P.; Muralikrishnan, B.; Shilling, M.; Morse, E. (2021). X-ray computed tomography instrument performance evaluation, Part III: Sensitivity to detector geometry and rotation stage errors at different magnifications. Journal of Research of NIST 126:126029. doi:10.6028/jres.126.029
- lang: en
- type: journal
- tier: T1
- copyright: PD (US federal government work, NIST; co-author at UNC Charlotte)
- read-copy: https://nvlpubs.nist.gov/nistpubs/jres/126/jres.126.029.pdf (publisher version)
- found: 2026-11-08 Crossref (same query)
- areas: P0-07, P0-09, P1-03
- summary: Extends Parts I and II from one fixed measurement volume to varying source–stage (d) and source–detector (D) distances,
  tracking the most sensitive sphere and sphere pair for each geometry error across combinations of d and D.
- reported-results: two stage/detector combinations give the largest sensitivities, a "near" position (stage closest to source, detector closest to stage; d = 200 mm, D = 300 mm in the simulation)
  and a "far" position (detector farthest from source, stage closest to detector; d = 1100 mm, D = 1200 mm), both low-magnification;
  states that specifying magnification alone is not sufficient for performance testing — d and D must be stated explicitly.
- stated-limitations: simulation only; geometry errors only.
- follow-up: Villarraga-Gómez 2020 empirical uncertainty review (doi:10.1016/j.precisioneng.2020.03.004); Takatsuji 2014 (iCT, Japan standardisation; NDT.net);
  Bartscher 2014 (doi:10.1088/0957-0233/25/6/064013); Shakarji 2020 IMECE (doi:10.1115/IMECE2020-24651).

## Accreditation and proficiency testing (interlaboratory comparisons in general)

Cross-reference: decision rules (ILAC G8), uncertainty (ILAC G17, P14, EA-4/02) and traceability (ILAC P10) are in P0-06.
ILAC copyright note as in P0-06 (authorised reproduction encouraged with acknowledgement; tagged FR).
EA copyright note: copyright held by EA; "may not be copied for resale"; translation allowed; tagged FR.

### iso-iec-17043-proficiency-testing-providers_iso_2023
- cite: ISO/IEC 17043:2023 Conformity assessment — General requirements for the competence of proficiency testing providers (2nd edition; EN ISO/IEC 17043:2023 + A11:2024; STN 2024-06, 68 pp.; replaces ISO/IEC 17043:2010 "General requirements for proficiency testing", which ILAC P9 states remains valid until May 2026)
- copyright: PW
- scope (Slovak portal abstract, translated and paraphrased): general requirements for the competence and impartiality of proficiency testing (PT) providers
  and for consistent operation of all PT schemes; can be the basis of sector-specific technical requirements; usable by PT users, regulators,
  peer-assessment schemes and accreditation bodies to confirm or recognise PT provider competence.
- governs: how an interlaboratory comparison or PT scheme for CT measurements must be designed, operated and evaluated by its provider.
- details from public secondary documents (ILAC P9, EA-4/21): defines ILC (3.4: design, performance and evaluation of measurements or tests on the same or similar items
  by two or more laboratories under predetermined conditions), PT (3.7: evaluation of participant performance against pre-established criteria by means of ILCs),
  PT item (3.8), PT provider (3.9), assigned value (3.1), standard deviation for proficiency assessment (3.12);
  the Introduction lists three ILC types that are not PT (they presume competence); Annex A (informative) describes PT scheme designs, including split-sample design (A.2.5);
  clause structure: 4 general, 5 structural, 6 resource, 7 process, 8 management system requirements.
- related: ISO 13528 (statistics); ISO/IEC 17025:2017 7.7.2; ILAC P9; EA-4/21; EA-4/18.
- source-of-info: https://normy.normoff.gov.sk/norma/138533/ ; library/policy-proficiency-testing_ilac_2024.txt ; library/small-interlaboratory-comparisons_ea_2026.txt
- purchase: ISO, national bodies; price not checked 2026-11-08.

### iso-13528-statistics-proficiency-testing_iso_2022
- cite: ISO 13528:2022 Statistical methods for use in proficiency testing by interlaboratory comparison (3rd edition; STN ISO 13528 2023-11, 102 pp.; replaces ISO 13528:2015)
- copyright: PW
- scope (Slovak portal abstract, translated and paraphrased): detailed statistical methods for PT providers to design PT schemes and analyse their data;
  recommendations on interpreting PT data for participants and accreditation bodies; the procedures can demonstrate that results of laboratories,
  inspection bodies and individuals meet specified performance criteria; applies to quantitative results and qualitative observations.
- governs: assigned value, standard deviation for proficiency assessment, and performance scores (z, z′, zeta, E_n) of an interlaboratory comparison.
- details from EA-4/21 (secondary): ISO 13528 recommends that organisers of small ILCs do not score from statistics derived from participants' own results
  (mean and standard deviation), a recommendation traced to an IUPAC technical report for N < 20.
- related: ISO/IEC 17043; ISO 5725 series and ISO 21748 (P0-06).
- source-of-info: https://normy.normoff.gov.sk/norma/137513/
- purchase: ISO, national bodies; price not checked 2026-11-08.

### iso-iec-17025-laboratory-competence_iso_2017
- cite: ISO/IEC 17025:2017 General requirements for the competence of testing and calibration laboratories (3rd edition; EN ISO/IEC 17025:2017; STN 2018-12, 48 pp.)
- copyright: PW
- scope (Slovak portal abstract, translated and paraphrased): general requirements for competence, impartiality and consistent operation of laboratories,
  for any organisation performing laboratory activities regardless of size; used by customers, regulators and accreditation bodies to confirm competence.
- governs: accreditation of a CT measurement laboratory; clause 7.7.1 monitoring the validity of results, 7.7.2 participation in PT and/or ILCs other than PT
  (as quoted in ILAC P9 and EA-4/21); decision rules and uncertainty clauses are covered in P0-06 guidance (ILAC G8, G17).
- related: ISO/IEC 17011:2017 (accreditation bodies; PT review as an assessment technique); ISO 15189:2022 (medical, out of scope).
- source-of-info: https://normy.normoff.gov.sk/norma/127538/
- purchase: ISO, national bodies; price not checked 2026-11-08.

### policy-proficiency-testing_ilac_2024
- cite: ILAC (2024). ILAC-P9:01/2024 ILAC Policy for Proficiency Testing and/or Interlaboratory Comparisons other than Proficiency Testing. International Laboratory Accreditation Cooperation (14 pp.; implementation one year after publication).
- type: report (policy document)
- tier: T2
- copyright: FR (ILAC note)
- read-copy: https://ilac.org/?ddownload=3259 (publisher version)
- found: 2026-11-08 ilac.org ILAC policy series page
- areas: P0-07, P0-06
- summary: Requirements and guidance for accreditation bodies on using PT and ILCs other than PT in accrediting any body that performs testing or calibration
  (laboratories, inspection bodies, PT providers, reference material producers). Aligns with ISO/IEC 17025:2017, ISO 15189:2022 and ISO/IEC 17011:2017.
  Participation is an integral part of monitoring the validity of results; ILCs other than PT should be used only when PT is unavailable or inappropriate.
  CABs must plan their participation by risk (level and frequency, per EA-4/18); accreditation bodies must assess justified alternatives when no PT/ILC exists.
  Appendix A lists acceptable routes (PT provider accredited to ISO/IEC 17043:2023 by an MRA signatory or not; ILCs organised for other purposes; self-organised ILCs following 17043),
  pointing to EA-4/21 for assessing the last two. Appendix B gives availability (competent provider, language, no development needed, timely)
  and appropriateness criteria (scope similar to current practice; for specialised techniques a scheme covering an important partial aspect may suffice); EPTIS database mentioned.
  Appendix C summarises EA-4/18 risk factors (number of measurements, staff turnover and experience, traceability source, stability of the technique, use of data,
  conformity statements, complexity and robustness of the method, extent of validation).
- concepts: proficiency testing (PT); interlaboratory comparison (ILC) other than PT; external quality assessment (EQA); PT participation plan; level and frequency of participation;
  availability and appropriateness of PT; ILAC MRA for PT providers; EPTIS.
- follow-up: ILAC G27:07/2019 (measurements in inspection); ISO/IEC 17011:2017.

### level-frequency-pt-participation_ea_2021
- cite: EA (2021). EA-4/18 G:2021 Guidance on the level and frequency of proficiency testing participation. European co-operation for Accreditation (EEE-PT working group of EA, Eurolab and Eurachem; approved 2021-11-05; 22 pp.; replaces the 2010 rev00 edition).
- type: report (guidance document)
- tier: T2
- copyright: FR (EA note)
- read-copy: https://european-accreditation.org/wp-content/uploads/2018/10/EA-4-18.pdf (publisher version; file name kept from 2018 upload, content is G:2021)
- found: 2026-11-08 WebSearch "EA-4/18 Guidance on the level and frequency of proficiency testing participation"
- areas: P0-07
- summary: Helps accreditation bodies harmonise how a laboratory's PT participation is judged and helps laboratories set their own level (which activities)
  and frequency (PT rounds per time unit). Participation should depend on the laboratory's other QA measures that can disclose and follow bias
  (reference materials, independent techniques, ILCs for validation, IQC, blind samples, robustness of the traceability chain) and on risk factors.
  Defines "area of technical competence" as at least one measurement process, characteristic and product that belong together.
  Six case studies, including a mechanical testing laboratory and a calibration laboratory.
- concepts: level of participation; frequency of participation; area of technical competence; measurement process; characteristic; product; small ILC (≤ 7 laboratories, per EA-4/21).
- inputs/outputs: a laboratory's scope of accreditation and risk profile → a PT participation plan.

### small-interlaboratory-comparisons_ea_2026
- cite: EA (2026). EA-4/21 INF:2026 Guidelines for the assessment of the appropriateness of small interlaboratory comparisons within the process of accreditation. European co-operation for Accreditation (EA/Eurolab/Eurachem WG Proficiency Testing in Accreditation; rev01, endorsed 2026-03-26, dated 2026-04-21; 13 pp.; replaces EA-4/21 INF:2018 rev00).
- type: report (guidance document)
- tier: T2
- copyright: FR (EA note)
- read-copy: https://european-accreditation.org/wp-content/uploads/2025/10/EA-4-21.pdf (publisher version)
- found: 2026-11-08 WebSearch "european-accreditation.org EA-4/21 INF:2018 small interlaboratory comparisons pdf"
- areas: P0-07
- summary: Guidance for assessors (and for organisers and participants) on whether an ILC organised by and among a few laboratories (at most seven participants including organisers)
  can serve accreditation under ISO/IEC 17025 or ISO 15189 — the typical situation in advanced or fast-moving fields where no PT scheme exists.
  Explains why small datasets give uncertain means and standard deviations and unreliable outlier detection, and that ISO 13528 advises not scoring from participant statistics.
  The organiser performs a risk assessment (traceable assigned value independent of the data? external evaluation criterion / SDPA? experience with the measurement?).
  Three scenarios: (1) metrologically traceable assigned value (CRM, reference laboratory or reference method), with zeta or E_n scores when uncertainties are reported,
  or z scores with an external SDPA; (2) other assigned value (informative RM value, earlier ILC, split-sample with a higher-level participant), scores only after a risk assessment;
  (3) no reliable assigned value — qualitative, educational evaluation only. Section 5 lists the ISO/IEC 17043 clauses (4–8) an assessor should check for such ILCs.
- concepts: small ILC; ILC organiser; ILC item; assigned value; standard deviation for proficiency assessment (SDPA); z, z′, zeta (ζ), E_n scores; reference value from a reference laboratory;
  split-sample design; risk assessment of the ILC.
- inputs/outputs: ILC design and participant results with uncertainties → performance evaluation suitable (or not) for accreditation.
- stated-limitations: mainly quantitative ILCs; does not cover assessment of PT providers; not a substitute for ISO/IEC 17043 accreditation of a PT provider.
- follow-up: IUPAC technical report on small PT schemes (cited as the origin of the ISO 13528 recommendation); ISO 17034:2016 (RM producers).

## Japan (JIS, JCSS)

Note: the JSA webdesk preview PDFs (official free previews) were in maintenance on 2026-11-08 (HTML maintenance page returned); entries are from search listings
and from the NITE JCSS guidance, which cites the JIS titles. Retry previews after JSA reopens (announced for 2026-11-11).

### jis-b-7440-11-ct-cms-acceptance_jsa_2024
- cite: JIS B 7440-11:2024 製品の幾何特性仕様（GPS）－座標測定システム（CMS）の受入検査及び定期検査－第11部：X線CTの原理を用いた座標測定システム / Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the principle of X-ray CT (established 2024-03-21 (Reiwa 6); competent minister: METI, Industrial Science and Technology Policy and Environment Bureau, International Standardization Division; published by JSA; status: current)
- title-orig: 製品の幾何特性仕様（GPS）－座標測定システム（CMS）の受入検査及び定期検査－第11部：X線CTの原理を用いた座標測定システム
- lang: ja
- copyright: PW
- scope: National Japanese acceptance and reverification test for CT-based coordinate measuring systems, the CT part of the JIS B 7440 series
  (Japanese counterpart of ISO 10360). Whether it is a modified adoption of ISO/DIS 10360-11 (deleted at ISO in 2022) or an independent text was not determinable
  from public pages; the series is stated by AIST authors to track ISO/TC 213 WG 10 work. The NITE JCSS guidance uses its term 空間長さ測定 (volumetric length measurement).
- governs: CT-CMS acceptance tests in Japan; referenced by the JCSS calibration programme for coordinate measuring machines (jcss-technical-guidance-cmm-jct20113_nite_2026).
- related: iso-dis-10360-11-preview_iso_2021; JIS B 7440-13:2024 (optical 3D CMS, established the same day); JIS B 7442:2013 (CT vocabulary).
- source-of-info: https://webdesk.jsa.or.jp/preview/pre_jis_b_07440_011_000_2024_j_ed10_ch.pdf (preview; unreachable 2026-11-08, details via search snippet) ; library/jcss-technical-guidance-cmm-jct20113_nite_2026.txt
- purchase: JSA webdesk; price not checked (store in maintenance).

### jis-b-7442-industrial-xct-vocabulary_jsa_2013
- cite: JIS B 7442:2013 産業用X線CT装置－用語 / Industrial X-ray CT equipment — Vocabulary (established 2013-11-20; draft prepared by AIST; status: current per listing)
- title-orig: 産業用X線CT装置－用語
- lang: ja
- copyright: PW
- scope: Japanese vocabulary standard for industrial X-ray CT equipment (from title; content not seen).
- governs: Japanese terminology for industrial CT (counterpart of ISO 15708-1 and VDI/VDE 2630-1.1).
- source-of-info: https://webdesk.jsa.or.jp/preview/pre_jis_b_07442_000_000_2013_j_ed10_ch.pdf (preview; unreachable 2026-11-08)
- purchase: JSA; price not checked.

### jcss-technical-guidance-cmm-jct20113_nite_2026
- cite: NITE IAJapan (2026). JCSS技術的要求事項適用指針 登録に係る区分：長さ 校正手法の区分の呼称：形状測定器 計量器等の種類：座標測定機 (JCT20113-09), 9th edition, revised 2026-04-01. National Institute of Technology and Evaluation, Accreditation Center.
- title-orig: JCSS技術的要求事項適用指針（座標測定機）
- lang: ja
- type: report (accreditation technical guidance)
- tier: T2
- copyright: FR (Japanese government agency document, free download; only note: printed/copied files are uncontrolled documents)
- read-copy: https://www.nite.go.jp/data/000049541.pdf (publisher version)
- found: 2026-11-08 WebSearch "JIS B 7440-11 X線CT 座標測定システム 受入検査 2024 制定"
- areas: P0-07, P0-06
- summary (translated and paraphrased): Japan's accreditation guidance (interpretation of ISO/IEC 17025 for the JCSS calibration scheme) for calibrating coordinate measuring machines,
  listing JIS B 7440-1, -2, -7, -8, -11 (CT), -12, -13, ISO/TS 23165, JIS B 7506 (gauge blocks) and JIS B 7541 (line scales) as cited standards — i.e. CT-based CMSs fall
  within the JCSS "length / form measuring instrument / CMM" calibration category.
  Defines three measurement types for stating calibration scope: 寸法測定 (size measurement, opposite probing directions = bidirectional),
  間隔測定 (spacing measurement, includes unidirectional) and 空間長さ測定 (volumetric length measurement, as in JIS B 7440-11 and -13, insensitive to probing direction).
  Calibration range normally up to 1000 mm; reference standards (iodine/practical He-Ne lasers, gauge blocks, line scales, CMMs, CMM gauges) with maximum calibration intervals
  (e.g. CMM as reference standard 1 year; gauge blocks and CMM gauges 2 years); when using an artefact not based on size measurement, a short gauge block is added to capture probing error;
  use the same measurement strategy as in the reference standard's calibration; CMC uncertainty excludes the device-under-calibration contributors, which are combined afterwards;
  ISO/TS 23165 is referenced for test uncertainty; U at about 95 % with k = 2.
  Certificate contents: results in length units, standard identification, room and standard temperature, position/orientation/mounting of the reference standard,
  probing system identification, settings such as temperature compensation, separation of calibration values from other data.
  Validity of results: participation per IAJapan policy URP33 (PT and ILCs other than PT); for proficiency demonstration of Cartesian tactile CMMs, three orientations
  (one of X/Y, Z, one space diagonal), at least three levels covering the registered range, largest point ≥ 80 % of the upper range limit, varying points between rounds.
- concepts: JCSS (Japan Calibration Service System); IAJapan; CMC (校正測定能力); 常用参照標準 (reference standard in regular use); ワーキングスタンダード (working standard); 空間長さ測定; 技能試験 (proficiency testing); 試験所間比較 (interlaboratory comparison).
- follow-up: IAJapan URP33 (PT/ILC participation policy); JCSS uncertainty estimation guide for length; JCT20118 (CMM gauges).

## China (GB/T)

### gb-t-industrial-ct-series_sac_2012
- cite: SAC/TC 56 (National NDT Standardization Technical Committee) industrial CT national standards: GB/T 29034-2012 无损检测 工业计算机层析成像（CT）指南 (guide for industrial CT imaging);
  GB/T 29067-2012 工业CT图像测量方法 (CT image measurement method); GB/T 29068-2012 工业CT系统选型指南 (CT system selection guide);
  GB/T 29069-2012 无损检测 工业计算机层析成像（CT）系统性能测试方法 (test method for measurement of industrial CT system performance; published 2012-12-31, in force 2013-10-01);
  GB/T 29070-2012 工业CT检测 通用要求 (general requirements for industrial CT testing); GB/T 35391-2017 CT检测用空间分辨力测试卡 (spatial resolution phantom);
  GB/T 35386-2017 CT检测用密度分辨力测试卡 (density resolution phantom); GB/T 35839-2018 工业CT密度测量方法 (density measurement method; issued 2018-02-06, in force 2018-09-01). Status: current per listings.
- title-orig: as given in the cite line
- lang: zh
- copyright: PW (GB/T recommended standards are sometimes viewable free on openstd.samr.gov.cn; its detail pages returned empty bodies to automated access in B1)
- scope: GB/T 29069 specifies how to make test phantoms (测试卡), test requirements, test methods, records and reports for industrial CT system performance,
  applicable to spatial resolution (空间分辨力) and density resolution (密度分辨力) tests (ndls.org.cn record).
  Per Xiao & Zhang 2023 (industrial-ct-standards-comparison_xiao_2023): GB/T 29070 covers personnel, environment, equipment, process control, records, reports and archives
  for X- and gamma-ray industrial CT, relates sample parameters (maximum swing diameter, length/height, weight, equivalent steel thickness) to system performance, and tabulates
  periodic measurement and monitoring of equipment parameters (e.g. weekly checks, at least yearly and after installation, repair or part replacement);
  GB/T 29034 merges the image-quality content of ISO 15708-3 and ASTM E1695 and adds contrast-detail-diagram (CDD) requirements; GB/T 35386/35391 collect the resolution measurement methods of ISO and ASTM.
  No GB/T standard for dimensional (coordinate) measurement with CT was found in this pass.
- governs: NDT-side CT performance (resolution, density) and general CT testing requirements in China.
- related: ISO 15708 series; ASTM E1441/E1570/E1672/E1695; GB/T 16857 series (Chinese adoption of ISO 10360; CT part not checked); JJF 1059.1-2012 (Chinese GUM, P0-06 language sweep).
- source-of-info: https://ndls.org.cn/standard/detail/783ded8e75d3d364c007bf08c25894ea (GB/T 29069) ; library/industrial-ct-standards-comparison_xiao_2023.txt ; search listings (chinesestandard.net titles only; that reseller's translations not used)
- purchase: SAC / China Standards Press; prices not checked.

### industrial-ct-standards-comparison_xiao_2023
- cite: Xiao, P.; Zhang, Z. (2023). 工业CT无损检测国内外标准对比 [Comparison of domestic and foreign standards for industrial CT nondestructive testing]. 无损检测 (Nondestructive Testing) 45(5):74–80. doi:10.11973/wsjc202305014
- title-orig: 工业CT无损检测国内外标准对比
- lang: zh
- type: journal
- tier: T1
- copyright: FR (free PDF on the journal site)
- read-copy: https://wsjc.mat-test.com/cn/article/pdf/preview/10.11973/wsjc202305014.pdf (publisher version)
- found: 2026-11-08 WebSearch "GB/T 29069 GB/T 29070 GB/T 29067 工业计算机层析成像 CT 系统性能测试方法 尺寸测量 国家标准"
- areas: P0-07, P0-05
- summary (translated, paraphrased): Authors from an aircraft manufacturer's composites centre compare the ISO 15708 series (2017 editions), four general ASTM CT standards
  (E1441, E1570, E1672, E1695) and seven GB/T standards across overview, equipment, samples, operation, image-quality parameters, artefacts, equipment performance verification
  and result verification. Counts more than 40 CT-related standards worldwide: 4 ISO, 7 ASTM, 20 GB, 3 GJB (military), 12 sector standards.
  Notes that ASTM E1695 and E1672 date from 1995 and that the ASTM documents are a set of focused documents (tutorial, performance test, component selection, fan-beam practice)
  rather than one end-to-end process as in ISO 15708; GB/T 29034 adds CDD requirements absent from ISO 15708-3.
- concepts: 空间分辨力 (spatial resolution); 密度分辨力 (density resolution / contrast); 测试卡 (test phantom/card); CDD 对比度细节图 (contrast-detail diagram); CDF; MTF; 伪像 (artefacts); 设备性能验证 (equipment performance verification).
- stated-limitations: NDT (image quality) standards only; dimensional metrology standards (ISO 10360-11, VDI/VDE 2630, ASME B89.4.23) are not covered.

### selection-use-interpretation-pt-schemes_brookman_2021
- cite: Brookman, B.; Mann, I. (eds.) (2021). Eurachem Guide: Selection, Use and Interpretation of Proficiency Testing (PT) Schemes. 3rd edition (EPT 2021:P3, corrected printing, with an errata file for 7.2.5). Eurachem (EEE-PT working group of EA, Eurolab and Eurachem).
- type: report (guide)
- tier: T2
- copyright: FR (copyright held by the contributing authors; reproduction and translation enquiries to the Eurachem Secretariat; as the Eurachem note in P0-06)
- read-copy: https://eurachem.org/images/stories/Guides/pdf/EPT_2021_P3_EN.pdf (publisher version)
- found: 2026-11-08 WebSearch "Eurachem guide Selection, Use and Interpretation of Proficiency Testing (PT) Schemes 2021 pdf"
- areas: P0-07, P0-06
- summary: Laboratory-side guide to PT (written for chemistry and medical laboratories but stated generally): role of PT in the management system, scheme types,
  participation strategy and fitness-for-purpose of a scheme, uses of PT (finding measurement problems, comparing procedures, operators and systems, checking uncertainty,
  precision and trueness), how providers evaluate performance and how laboratories should interpret and investigate results.
  Annex D summarises the ISO 13528 options: five ways to get the assigned value (formulation; CRM certified value; one laboratory with a primary method or CRM;
  consensus of expert laboratories, with requirements for weighting, over-dispersion and outlier handling; robust consensus of participants, u(x_pt) ≈ 1.25·s*/√p)
  and five ways to set the SDPA (expert perception; previous rounds; general model; repeatability/reproducibility from a precision ILC; same-round robust SD),
  with the IUPAC recommendation to prefer fitness-for-purpose SDPA values over round-dependent ones.
- concepts: assigned value x_pt and u(x_pt); SDPA σ_pt; z = (x_i − x_pt)/σ_pt; z′ (adds u(x_pt) to σ_pt in quadrature); ζ = (x_i − x_pt)/√(u²(x_i)+u²(x_pt));
  E_n = (x_i − x_pt)/√(U²(x_i)+U²(x_pt)); usual limits |z|,|ζ| ≤ 2 satisfactory, 2–3 questionable, ≥ 3 unsatisfactory; |E_n| ≤ 1 satisfactory;
  ISO 13528 caution that E_n is only consistently interpretable when both expanded uncertainties share coverage factor and degrees of freedom;
  ζ grows with either a larger error or an under-stated uncertainty; commutability of PT items; operationally defined measurands; EPTIS.
- inputs/outputs: participant results with uncertainties and the provider's assigned value/SDPA → performance scores and interpretation.
- follow-up: IUPAC Harmonised Protocol for PT of analytical laboratories (Thompson et al. 2006, cited as [23]); ISO 13528.

### ccl-key-comparison-guidelines-gd3_bipm_2024
- cite: CCL WG-MRA (2024). CCL-GD-3 Guide to preparation of key comparison reports in dimensional metrology, v1.7 (July 2024; earlier versions 2012–2020). BIPM, Consultative Committee for Length (with templates GD-3.1 protocol, GD-3.2 final report, GD-3.3 executive report).
- type: report (guidance document)
- tier: T1
- copyright: FR (free download from bipm.org; no terms beyond standard copyright seen)
- read-copy: https://www.bipm.org/documents/20126/2070984/CCL-GD-3-v1.7-Jul+2024.docx (publisher version; converted to text with pandoc)
- found: 2026-11-08 bipm.org CIPM MRA documents page
- areas: P0-07, P0-06
- summary: NMI-level counterpart of laboratory ILC guidance: how pilots of CIPM MRA key and supplementary comparisons in length metrology prepare Draft A, Draft B,
  final and executive reports. Pilots log results as they arrive to catch blunders and may ask a participant to re-check a suspected outlier once without revealing
  size or sign; recommends computing the key comparison reference value (KCRV) only after Draft A confirms the results; degrees of equivalence (DoE) at 95 %
  are compared with each NMI's CMC claims, with example scenarios (e.g. a few E_n slightly above 1 among many measurands such as ball-plate sphere positions
  may not be significant; artefact damage during circulation).
  For comparisons with many measurands per participant (section 5.2) it gives a test: accept if all |E_n,i| = |d_i|/(k_i·u(d_i)) ≤ 1; otherwise compute
  Q = Σ d_i²/u²(d_i) and accept if Q ≤ the 95th percentile of χ² with M degrees of freedom; otherwise investigate.
- concepts: key comparison; supplementary comparison; pilot laboratory; artefact circulation; KCRV; degree of equivalence (DoE); CMC support; KCDB; normalised error E_n; chi-squared consistency test; multiple-measurand comparison.
- inputs/outputs: participants' results and uncertainties for (possibly many) measurands on circulated artefacts → KCRV, DoEs, consistency verdicts, CMC support statements.
- follow-up: CIPM MRA-D-05 (cited, struck through in the source, i.e. superseded; successor G-document not checked); Cox (2002) Metrologia KCRV evaluation (cited).
