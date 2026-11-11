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


### xct-sensitivity-geometry-errors-nistir8393_muralikrishnan_2021
- cite: Muralikrishnan, B.; Jaganmohan, P.; Shilling, M.; Morse, E. (2021). Sensitivity to X-ray computed tomography instrument geometry errors as a function of rotation stage position, detector position, and detector size. NISTIR 8393, NIST, Gaithersburg (31 pp.). doi:10.6028/NIST.IR.8393
- lang: en
- type: report
- tier: T1
- copyright: PD (US federal government work)
- read-copy: https://nvlpubs.nist.gov/nistpubs/ir/2021/NIST.IR.8393.pdf (publisher version)
- found: 2026-11-09 OpenAlex forward citations of doi:10.6028/jres.124.014 (NIST Part I)
- areas: P0-07, P0-08
- summary: Data addendum to NIST JRES Part III (xct-performance-magnifications_jaganmohan_2021): full distance-error and form-error sensitivity charts, from single-point ray-tracing simulations
  of a sphere reference object, for detector geometry errors, rotation-stage Z location error and rotation-stage error motions (axial, radial along X and Z, wobble about X and Z,
  angular indexing scale error), over combinations of rotation-stage distance, detector distance and detector size; meant to guide choice of test positions for B89.4.23-type tests.
- concepts: geometry error sources; sensitivity chart; "near" and "far" test positions; distance error vs form error sensitivity; single-point ray tracing; detector size effect.
- reported-results (as stated): near and far positions give the highest sensitivities; some error sources cause no distance error and some no form error, so both must be tested;
  the most sensitive position can differ between distance and form error; larger detectors give larger sensitivities because they accommodate a larger reference object.
- follow-up: NIST JRES Parts I–III (this area); B89.4.23 application paper (P0-09).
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
- cite: JIS B 7440-11:2024 製品の幾何特性仕様（GPS）－座標測定システム（CMS）の受入検査及び定期検査－第11部：X線CTの原理を用いた座標測定システム / Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the principle of X-ray computed tomography (CT) (established 2024-03-21 (Reiwa 6); competent minister: METI, Industrial Science and Technology Policy and Environment Bureau, International Standardization Division; drafted and deliberated by JSA as accredited standards developing organisation (基本分野産業標準作成委員会); published by JSA; status: current)
- title-orig: 製品の幾何特性仕様（GPS）－座標測定システム（CMS）の受入検査及び定期検査－第11部：X線CTの原理を用いた座標測定システム
- lang: ja
- copyright: PW (full text); the free JSA preview (cover, committee page, contents, foreword, introduction and clause 1) is FR, with the usual notice forbidding unauthorised reproduction and reprinting
- scope: (from the 2026-11-11 preview, paraphrased) The introduction states that ISO/DIS 10360-11 was issued as a DIS but the ISO project was withdrawn without publication,
  and that this JIS was established as an independent Japanese standard (日本独自に制定) using ISO/DIS 10360-11 as reference. It is treated as a GPS general standard (JIS B 0661),
  affects chain link F for size, distance, form, orientation, location and run-out, applies JIS B 0024 principles and the default decision rule of JIS B 0641-1 (ISO 14253-1 counterpart).
  Two technical aims: (a) test of form and size errors measured on spheres; (b) test of the indication error of calibrated test lengths; the stated benefit is direct traceability of
  results to the metre. Clause 1: acceptance tests verify that a CT-based CMS meets the manufacturer's specification; reverification tests let the user check it periodically.
  Contents (from the table of contents): 5 requirements for metrological characteristics — 5.1 environmental conditions, 5.2 operating conditions, 5.3 probing form error (100 %),
  5.4 probing form error (95 %), 5.5 probing size error, 5.6 volumetric length measurement error (空間長さ測定誤差); 6 acceptance and reverification tests (6.2 probing error, 6.3 length
  measurement error); 7 conformity with specification (7.1 acceptance, 7.2 reverification); 8 application examples (8.1 acceptance test, 8.2 reverification test, 8.3 interim check 中間点検);
  9 indication in product documentation and data sheets; Annex A (informative) test standards (reference artefacts) for evaluating the volumetric length measurement error;
  Annex B (informative) GPS matrix model; explanatory commentary (解説) from p. 17. The full text is about 20 pages plus commentary.
  Differences from the ISO DIS layout visible in the contents: both 100 % and 95 % probing form errors are named as separate characteristics; no separate clause titles for material classes,
  obstructive bodies or pre-knowledge qualifiers appear in the contents (whether they are inside clauses 5–6 is not visible in the preview).
- governs: CT-CMS acceptance tests, reverification tests and interim checks in Japan; referenced by the JCSS calibration programme for coordinate measuring machines (jcss-technical-guidance-cmm-jct20113_nite_2026).
- related: iso-dis-10360-11-preview_iso_2021 (reference document); JIS B 7440 series (= ISO 10360 series); JIS B 0641-1; JIS B 0024; JIS B 0661; JIS B 7440-13:2024 (optical 3D CMS, established the same day); JIS B 7442:2013 (CT vocabulary).
- source-of-info: https://webdesk.jsa.or.jp/preview/pre_jis_b_07440_011_000_2024_j_ed10_ch.pdf (free preview, 5 pages, read 2026-11-11; robots.txt disallows only /pdf/preview/); library/jis-b-7440-11-ct-cms-acceptance_jsa_2024.txt
- purchase: JSA webdesk; price not checked.

### jis-b-7442-industrial-xct-vocabulary_jsa_2013
- cite: JIS B 7442:2013 産業用X線CT装置－用語 / Industrial X-ray CT systems — Vocabulary (established 2013-11-20 (Heisei 25); draft by AIST; deliberated by JISC Standards Board, machine elements technical committee; published by JSA; status: current per listing)
- title-orig: 産業用X線CT装置－用語
- lang: ja
- copyright: PW (full text); free JSA preview (5 pages) FR with the usual reproduction notice
- scope: (from the 2026-11-11 preview) Main terms and definitions for industrial X-ray CT equipment and its applications, with English equivalents given for reference.
  Terms are classified and numbered in four digits: a) common and general terms — 1) radiation and CT general terms (0001–), 2) CT performance terms (0101–);
  b) source terms (1001–); c) detector terms (2001–); d) scanning terms (3001–); e) reconstruction terms (4001–); f) display and analysis terms (5001–); g) artefact terms (6001–).
  The full text has the terms on pp. 1–22, a commentary (解説) on p. 23 and an index on p. 26. The individual terms are not in the preview.
- governs: Japanese terminology for industrial CT (counterpart of ISO 15708-1 and VDI/VDE 2630-1.1).
- source-of-info: https://webdesk.jsa.or.jp/preview/pre_jis_b_07442_000_000_2013_j_ed10_ch.pdf (free preview, read 2026-11-11); library/jis-b-7442-industrial-xct-vocabulary_jsa_2013.txt
- purchase: JSA; price not checked.

### xct-measurement-performance_matsuzaki_2022
- cite: Matsuzaki, K. (2022). X線CTの計測性能 [Introduction of the measurement performance of X-ray CT]. 精密工学会誌 (Journal of the Japan Society for Precision Engineering) 88(12):879-882. doi:10.2493/jjspe.88.879
- title-orig: X線CTの計測性能
- lang: ja
- type: journal (tutorial article)
- tier: T2
- copyright: FR (free on J-STAGE; no licence statement on the article page)
- read-copy: https://www.jstage.jst.go.jp/article/jjspe/88/12/88_879/_pdf (publisher version)
- found: 2026-11-09 J-STAGE API "X線CT 受入検査"
- areas: P0-07, P0-09
- summary: Tutorial by an AIST (NMIJ) author on which CT performance indicators matter for which application (visualisation, NDT, geometry measurement): penetration ability (tube voltage,
  e.g. ~130 kV resins, ~225 kV aluminium and small steel parts, up to MV for large steel), measurement time, spatial resolution, contrast (density) resolution, structural resolution,
  and length-measurement capability. Shows AIST artefacts: a contrast-resolution artefact (cylinders of six materials 1.00–3.00 g/cm³ in solutions of varied density), a comb-like
  structural-resolution artefact of metal plates at varied gaps, and length and probing-error test objects.
  Standards status as stated in 2022: no valid international standard for CT length-measurement performance; ISO/TC 213/WG 10 discussing it and having just started on structural
  resolution; national documents JIS B 7442 (terms), ASME B89.4.23 (performance), VDI/VDE 2617-13 (followed by some manufacturers).
- concepts: 透過能力 penetration ability; 測定時間; 空間分解能 spatial resolution (JIS B 7442 definition: smallest separable distance of two points); コントラスト分解能 / 濃度分解能
  contrast (density) resolution (JIS B 7442: limit difference of industrial CT values distinguishable from background given noise); 構造分解能 structural resolution (smallest measurable
  dimension); 長さ測定能力 length-measurement capability; bidirectional, unidirectional and centre-to-centre length errors vs P_Size and P_Form (scale error affects all three lengths;
  local distortion affects bidirectional length and probing errors only); binning; sub-voxel interpolation (1/5–1/10 voxel stated as common).
- reported-results: aluminium (2.7 g/cm³) cylinder hard to distinguish in a 2.5 g/cm³ solution (example given).
- follow-up: JIS B 7442:2013 (this area); JIS B 7440-11:2024 (published after this article); 大竹 2020 "はじめてのX線CTスキャン" (JSPE 86(5):328); AIST artefact papers.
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

## CT interlaboratory comparisons (snowball pass)

### first-intercomparison-ct-dimensional_carmignato_2011
- cite: Carmignato, S.; Pierobon, A.; Savio, E. (2011). First international intercomparison of computed tomography systems for dimensional metrology. Proceedings of the 11th euspen International Conference, Como, May 2011 (euspen knowledge base paper ICE11114).
- lang: en
- type: conference
- tier: T2
- copyright: FR (euspen knowledge base free download; no terms beyond standard copyright seen on the knowledge-base page, checked 2026-11-09; tagged as P0-09's euspen entries)
- read-copy: https://www.euspen.eu/knowledge-base/ICE11114.pdf (publisher, free download; downloaded by P0-09 as library/first-intercomparison-ct-dimensional_carmignato_2011.pdf)
- found: 2026-11-08 P0-09 WebSearch (euspen knowledge base), handed to P0-07
- areas: P0-07, P0-09
- summary: Preliminary results of "CT Audit", the first international interlaboratory comparison of CT systems for dimensional metrology, coordinated by the University of Padova.
  Four calibrated items circulated in sealed thin plastic boxes (protection, contamination, preventing measurement with other sensors) to 16 CT systems of NMIs, manufacturers,
  research institutes and industrial users in Europe, America and Asia, March 2010 to February 2011; detailed measurement procedures were prescribed and participants had to state
  expanded uncertainties and the uncertainty evaluation method. Item stability was checked by tactile CMM calibration before, after and (items 1 and 2) during circulation.
  This free conference paper is the precursor of the CIRP Annals 2012 journal paper (doi:10.1016/j.cirp.2012.03.021, PW, logged in the seed pass).
- concepts: CT Audit; interlaboratory comparison (intercomparison); circulated calibrated items: CT tetrahedron (four ruby spheres on a carbon-fibre frame), "pan flute gauge"
  (five glass tubes of different lengths), PTB calotte cube (75 calottes on three faces of a titanium hollow cube), QFM cylinder (titanium cylinder with a five-sapphire-ball plate);
  sphere-centre distance; sphere diameter; form error (range of radial deviations from a Gaussian-fitted sphere); outer/inner diameter; tube length; threshold error.
- inputs/outputs: circulated artefacts + prescribed procedures → participants' values and declared expanded uncertainties vs CMM reference values.
- reported-results: first eight participants analysed: most measured item-1 sphere distances within 10 µm of reference, but the declared uncertainties were often not consistent with
  the deviations; form error was harder to measure than dimensions for all participants; outer and inner tube diameters deviated with opposite sign for all participants,
  attributed to threshold (surface determination) errors. Authors state that no international standard or guideline for CT uncertainty existed at the time.
- stated-limitations: preliminary, eight of 16 participants; full report announced for mid-2011.
- follow-up: Carmignato 2012 CIRP Annals (PW); project website www.gest.unipd.it/ct-audit (not checked); Kruth et al. 2011 CIRP keynote.

### performance-testing-dimensional-xct-systems_zwanenburg_2022
- cite: Zwanenburg, E. A.; Williams, M. A.; Warnett, J. M. (2022). Performance testing of dimensional X-ray computed tomography systems. Precision Engineering 77:179-193. doi:10.1016/j.precisioneng.2022.05.005
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://wrap.warwick.ac.uk/166130/1/WRAP-performance-testing-dimensional-X-ray-computed-tomography-systems-2022.pdf (Warwick repository; publisher CC BY version)
- found: 2026-11-09 OpenAlex forward citations of doi:10.1016/j.cirp.2012.03.021 (CT Audit) and doi:10.1016/j.addma.2018.08.013
- areas: P0-07, P0-09
- summary: Applies VDI/VDE 2630-1.3:2011 uniformly to four (a fifth disregarded) metrology-grade CT systems of different manufacturers with the same test object,
  to check the manufacturers' sphere-distance MPE statements (SD_MPE; E_MPE not evaluated). A multi-sphere standard (22 ruby spheres on ceramic rods of four lengths,
  aluminium base, two concentric circles round a centre sphere, seven spatial directions × five test lengths) was made at two scales (2 mm spheres for a small volume,
  15 mm spheres for a 200 mm volume) to cover the whole measurement volume without repositioning; CMM-calibrated.
  Test 1 used a prescribed protocol (same alignment, axial scans only, no binning, fixed voxel sizes 14 µm and 100 µm, three repeats); test 2 let manufacturers choose settings.
- concepts: maximum permissible error E_MPE = A + L/B; length measurement error E = L_ka − L_kr + P_S + P_F; sphere distance error SD and SD_MPE (unidirectional, after VDI/VDE 2634-2);
  test value uncertainty (Student t, 2 degrees of freedom, thermal term); relative error in voxels; voxel-size-dependent MPE; operator influence on acceptance tests;
  coverage of the measurement volume by the test object; comparison of VDI/VDE 2630-1.3, ISO/DIS 10360-11 and ASME B89.4.23 test-length requirements.
- inputs/outputs: calibrated multi-sphere object scanned per protocol → sphere-distance errors vs test length, compared with stated SD_MPE.
- materials/conditions: ruby spheres, ceramic rods, aluminium base; 20 °C ± 1 °C rooms, ≥ 24 h soak; voxel sizes 14 µm and 100 µm.
- reported-results: no system complied with its own SD_MPE with these objects; all reached sub-voxel errors; maximum error 0.16–0.43 voxel (low magnification, 100 µm voxel)
  and 0.49–0.82 voxel (high magnification, 14 µm voxel); higher magnification always gave worse error relative to voxel size; best fixed-gradient fit 11.1 + (L/mm)/50 µm;
  manufacturer-chosen settings (test 2) did not improve on the prescribed protocol. Notes the ISO DIS conditions (longest test length ≥ 85 % of the volume diagonal, shortest ≤ 20 %,
  object ≥ 1/3 of the volume diameter) and that B89.4.23 is not compatible with the VDI/ISO approach (8 coplanar spheres, 28 lengths, six lines, three planes, three materials).
- stated-limitations: the guideline leaves test object design and scan protocol free, which can itself cause failure; ASME B89.4.23 not considered in the design; E_MPE not tested.
- follow-up: Thompson et al. 2021 MPE determination (doi:10.1088/1361-6501/ac0c49); du Plessis et al. 2019 metal AM round robin (doi:10.1016/j.addma.2019.100837);
  Stolfi & De Chiffre 2018 (doi:10.1016/j.precisioneng.2017.08.018); Villarraga-Gómez & Smith 2022 magnification (doi:10.1016/j.precisioneng.2021.10.015); ISO 10360-13:2021.

### xct-comparison-campaign-aluminium_obaton_2023
- cite: Obaton, A.-F.; Tanich, A.; Fischer, N.; Antona, S.; Montagner, F.; Genot, S.; Brzuchacz, S.; De Soete, P.; Duboeuf, K.; Beuvier, T.; Nanjareddy, R.; Coutant, N.; Cochennec, N.; Gay, L. (2023). Dimensional XCT comparison campaign on an aluminium object. Measurement Science and Technology 34(9):094004. doi:10.1088/1361-6501/acd8dd
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://iopscience.iop.org/article/10.1088/1361-6501/acd8dd/pdf (publisher version)
- found: 2026-11-09 OpenAlex forward citations of doi:10.1016/j.cirp.2012.03.021 (CT Audit)
- areas: P0-07, P0-06
- summary: Interlaboratory comparison run by the XCT working group of the French NDT confederation (Cofrend), led by LNE: an aluminium machined part (92 × 78 × 63 mm, large for 225 kV)
  with seven internal measurands (one cylindricity, three diameters, one coaxiality, one true position, one distance) circulated to seven French XCT users and system suppliers
  (eight participant data sets, six system brands). Each participant scanned three times and evaluated with its own software under three successive protocols
  (protocol 1 participant strategy with maximum-inscribed fits; protocol 2 Gaussian least-squares fits and wider local search/safety distances; protocol 3 = 2 plus a volumetric
  Gaussian filter before segmentation); raw scans were also re-evaluated centrally by two software suppliers to separate operator and software effects.
  Reference values: tactile CMM, with the CMM MPE used as uncertainty because no calibration uncertainty was supplied. Statistics follow ISO 5725-2/-4 and ISO 13528.
- concepts: interlaboratory comparison; trueness and precision (ISO 5725); repeatability s_r (pooled, weighted by degrees of freedom); reproducibility s_R; laboratory effect s_L² = s_d² − s_r²
  (ANOVA); outlier tests; z′ score = (x_lab − x_ass)/√(s_R² + u_ass²); "subvoxel factor" voxel/s_R; influence of measurement strategy, operator, software and filtering; part tilt to avoid
  reconstruction artefacts.
- inputs/outputs: circulated part + protocols → participants' values per measurand; trueness, s_r, s_R, z′ scores and a table of influence factors.
- materials/conditions: machined aluminium; 215–450 kV, 55–85 µm voxels (per-participant scan parameters in an annex); internal features only.
- reported-results: with protocol 3: diameters trueness < 22 µm, s_R < 29 µm (voxel/s_R > 2.5); distance trueness 8 µm, s_R 15 µm (4.9); position trueness 1 µm, s_R 67 µm;
  cylindricity trueness 97 µm, s_R 56 µm; coaxiality trueness 92 µm, s_R 143 µm. Measurement strategy had medium-to-high influence on all measurands except distance;
  operator influence only on cylindricity and coaxiality; software influence only on coaxiality and position; most z′ within [−2, 2].
  Authors stress that three successive protocols were needed and that dimensional CT needs both CT and dimensional-metrology skills.
- stated-limitations: eight participants, all from France; CMM reference uncertainty taken from MPE; form and coaxiality measurements affected by image noise; protocol to be revised.
- follow-up: Obaton et al. 2020 and 2022 iCT papers (reference standards and comparison campaign on machined standards representing AM parts; NDT.net, BW);
  Dewulf et al. 2022 CIRP keynote (doi:10.1016/j.cirp.2022.05.001; ILC section); ISO 5725-2/-4.

### lab-xct-metal-am-round-robin_duplessis_2019
- cite: du Plessis, A.; le Roux, S. G.; Waller, J.; Sperling, P.; Achilles, N.; Beerlink, A.; Métayer, J.-F.; Sinico, M.; Probst, G.; Dewulf, W.; Bittner, F.; Endres, H.-J.; Willner, M.; Drégelyi-Kiss, Á.; Zikmund, T.; Laznovsky, J.; Kaiser, J.; Pinter, P.; Dietrich, S.; Lopez, E.; Fitzek, O.; Konrad, P. (2019). Laboratory X-ray tomography for metal additive manufacturing: round robin test. Additive Manufacturing 30:100837. doi:10.1016/j.addma.2019.100837
- lang: en
- type: journal
- tier: T1
- copyright: FR (journal pre-proof, © Elsevier, deposited in the KU Leuven repository Lirias; no extra terms seen on the record, which is a script-rendered page)
- read-copy: https://lirias.kuleuven.be/retrieve/ba88bc1b-d70a-4609-8e2f-76d434c4e229 (journal pre-proof, institutional repository)
- found: 2026-11-09 reference [15] of performance-testing-dimensional-xct-systems_zwanenburg_2022; OpenAlex OA locations
- areas: P0-07, P0-04
- summary: Round robin among ten micro-CT laboratories (research, NMI-adjacent, CT and software makers) on the same three Ti6Al4V L-PBF parts, each with a characteristic flaw:
  a 10 mm cube with subsurface pores, a 60 mm × 40 mm bracket with contour pores and warping, and a 15 mm rod with a layered stop/start flaw. Participants received previously
  published standard micro-CT scan and analysis protocols (suggested settings and image-analysis steps) but no information about the parts, and answered a fixed questionnaire
  (flaw identification, porosity %, maximum pore size, surface roughness, warping vs CAD).
  One laboratory served as reference (participant 1). The authors classify deviations into scanning errors and image-analysis errors and propose protocol changes.
- concepts: round robin test; standardised micro-CT protocols for AM coupons (porosity, density, surface roughness, powder); qualitative flaw identification vs quantitative measures;
  subsurface and contour porosity; layer (stop/start) flaw; warping by nominal–actual comparison; threshold/human segmentation error; image quality comparability;
  shared raw reference data set (supplementary material) for re-analysis.
- inputs/outputs: three AM coupons + protocols → per-laboratory flaw identification, porosity, maximum pore size, roughness and warping, compared with the reference laboratory.
- materials/conditions: Ti6Al4V L-PBF; reference scans e.g. 15 µm voxel with 0.5 mm Cu filtration (as stated for the reference protocol).
- reported-results: all laboratories identified the subsurface pores, contour pores, warping and the layer flaw; quantitative values (porosity %, maximum pore size, roughness,
  warping) differed among participants, from no value to under- and overestimation; cube porosity values ranged 0.004 % to 0.030 % (reference 0.017 %).
- stated-limitations: no accepted method to compare image quality among systems; some protocol steps (roughness, CAD alignment) under-specified; reference is one laboratory, not a calibrated value.
- follow-up: du Plessis et al. 2018 MethodsX "Standard method for microCT-based additive manufacturing quality control" 1–4 (CC BY; doi:10.1016/j.mex.2018.09.006 and siblings);
  du Plessis & le Roux 2018 round robin (doi:10.1016/j.addma.2018.09.014); ISO/ASTM DTR 52905 and ASTM WK47031 (cited as under development in 2019).

## AM-specific CT and NDT standards (cross-references)

ISO/ASTM TR 52905:2023 (AM metals, NDT, defect detection) is recorded in P0-10 (iso-astm-tr-52905-am-defect-detection_iso_2023); not duplicated here.
Other joint ISO/ASTM AM documents seen by designation on the Slovak portal (2026-11-09), designation/title/edition only, not recorded as entries:
ISO/ASTM 52902:2023 (test artefacts, geometric capability of AM systems), ISO/ASTM 52908:2023 (post-processing, inspection and testing of PBF parts),
ISO/ASTM TS 52930:2021 (IQ/OQ/PQ of PBF-LB equipment), ISO/ASTM 52941:2020 (acceptance tests for laser metal PBF machines, aerospace).

### astm-e3166-nde-metal-am-parts_astm_2020
- cite: ASTM E3166 Standard Guide for Nondestructive Examination of Metal Additively Manufactured Aerospace Parts After Build (edition 2020 as cited in the corpus leads; developed as work item WK47031; status: current edition not verified)
- copyright: PW
- scope: not recorded (ASTM AI-use notice, § 4.4; designation and title only).
- governs: NDT (including CT) of metal AM aerospace parts after build.
- related: ISO/ASTM TR 52905 (P0-10); ASTM E1570, E1441 (this area).
- source-of-info: designation and work-item number from reference [13] of lab-xct-metal-am-round-robin_duplessis_2019 and P0-10 follow-up fields; no ASTM page read.
- purchase: ASTM (not checked; store pages excluded).

## Applying the acceptance tests (snowball pass)

### threshold-performance-verification-ct_moroni_2016
- cite: Moroni, G.; Petrò, S. (2016). Impact of the threshold on the performance verification of computerized tomography scanners. Procedia CIRP 43:345-350 (14th CIRP Conference on Computer Aided Tolerancing). doi:10.1016/j.procir.2016.02.082
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://re.public.polimi.it/bitstream/11311/988867/1/Impact%20of%20the%20Threshold%20on%20the%20Performance%20Verification%20of%20Computerized%20Tomography%20Scanners.pdf (Politecnico di Milano repository; publisher layout)
- found: 2026-11-09 OpenAlex forward citations of doi:10.1016/j.cirp.2012.03.021 (CT Audit)
- areas: P0-07, P1 (surface determination)
- summary: Applies the VDI/VDE 2617-13 (= 2630-1.3) probing-error and length-measurement-error tests to a 225 kV NDT-oriented CT system and to a 160 kV µCT system,
  and shows that the surface-determination threshold alone can turn a pass into a fail. Because the guideline defines |E| = |L_ka − L_kr + P_S| + P_F, E depends on P_S and P_F,
  unlike the independent ISO 10360 CMM tests, so a threshold bias in sphere size propagates into the length error.
  Proposes a two-sphere probing artefact: set the threshold so one calibrated sphere's diameter matches, then evaluate P_S and P_F on the other.
- concepts: VDI/VDE 2617-13 probing error (25 points, Gaussian sphere, P_F, P_S) and length measurement error (five lengths, seven positions, three repeats);
  ISO 50 % threshold ("50 % method" between histogram peaks); threshold bias as systematic size error; ball plate covering seven positions with one move; test uncertainty.
- inputs/outputs: calibrated sphere(s) and ball plate scans → P_F, P_S, E(L) vs MPE.
- materials/conditions: ceramic spheres ø25 mm and ø5 mm; ball plates; 225 kV large system, 160 kV µCT with stated E_MPE = (0.02 L + 20) µm.
- reported-results: large system: P_F = 68.1 µm, P_S = −104.9 µm; E results consistent with E_MPE = L/10 + 200 µm, or L/5 + 90 µm if P_S is set to zero; attributed to threshold choice.
  µCT: with the two-sphere threshold, P_F = 3.0 µm, P_S = 2.2 µm (U = 0.8 µm) and the length test passed; with the 50 % threshold P_S = 9.9 µm and the length test failed.
- stated-limitations: two systems only; the large-system cause was not investigated further.
- follow-up: Léonard et al. tetrahedron artefact; Welkenhuyzen high-voltage verification ("forest of styli"); Müller ball plate (P0-09); Moroni & Petrò 2018 (in P0-09).

## AM coupon CT protocols proposed as "standard methods" (snowball pass)

### microct-am-qc-standard-methods-series_duplessis_2018
- cite: du Plessis, A.; Sperling, P.; Beerlink, A.; Tshabalala, L.; Hoosain, S.; Mathe, N.; le Roux, S. G. (2018). Standard method for microCT-based additive manufacturing quality control 1: Porosity analysis. MethodsX 5:1102-1110. doi:10.1016/j.mex.2018.09.005;
  du Plessis, A. et al. (2018). … 2: Density measurement. MethodsX 5:1117-1123. doi:10.1016/j.mex.2018.09.006;
  du Plessis, A.; Sperling, P.; Beerlink, A.; Kruger, O.; Tshabalala, L.; Hoosain, S.; le Roux, S. G. (2018). … 3: Surface roughness. MethodsX 5:1111-1116. doi:10.1016/j.mex.2018.09.004;
  du Plessis, A.; Sperling, P.; Beerlink, A.; du Preez, W.; le Roux, S. G. (2018). … 4: Metal powder analysis. MethodsX 5:1336-1345. doi:10.1016/j.mex.2018.10.021.
  (Protocol versions also on protocols.io, CC BY, e.g. doi:10.17504/protocols.io.sbueanw; part 5 "witness specimen analysis" exists only there, doi:10.17504/protocols.io.4njgvcn.)
- lang: en
- type: journal (method papers; series entry, four papers)
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: PMC full text via NCBI efetch, PMC6159003, PMC6168933, PMC6168927, PMC6215023 (publisher versions; local library/microct-am-qc-standard-method-{porosity,density,surface-roughness,metal-powder}_duplessis_2018.txt)
- found: 2026-11-09 references [19]–[22] of lab-xct-metal-am-round-robin_duplessis_2019; Crossref query
- areas: P0-07, P0-04, P0-10
- summary: Proposes laboratory-level "standard" micro-CT workflows for metal AM quality control on a fixed 10 mm cube coupon (Ti6Al4V), written so that results from different
  AM systems and CT laboratories are directly comparable; these protocols were the basis of the 2019 round robin (lab-xct-metal-am-round-robin_duplessis_2019).
  Part 1: porosity (scan settings, tilt of 10–45° in foam to avoid edge artefacts, no de-noising, strong beam-hardening correction, segmentation with minimal user choice, pore
  morphology classification e.g. subsurface lack of fusion vs build-direction pores). Part 2: mean density from CT total volume (sub-voxel edge, pores included) and balance mass,
  compared with Archimedes. Part 3: surface roughness of as-built faces from the same scan, compared with a tactile profile. Part 4: powder feedstock analysis (sample preparation,
  scan, particle and internal-pore/impurity analysis).
- concepts: standard coupon (10 mm cube); resolution scaling with part size (about 1 µm voxel per mm of part); 15 µm voxel; 200 kV, 0.5 mm filter, 2400 projections, frame averaging;
  CT density (volume × mass); Archimedes density; CT roughness vs tactile; powder porosity and inclusions; minimal-operator-influence workflow.
- inputs/outputs: coupon or powder sample → porosity %, pore distribution and morphology, mean density, roughness parameters, particle statistics.
- materials/conditions: Ti6Al4V L-PBF/laser-built coupons and gas-atomised powder; heavier metals need higher voltage and stronger beam-hardening correction (as stated).
- reported-results: part 2: nine coupons, CT density agreed well with Archimedes except one outlier, attributed to water infiltration of surface-connected pores in the Archimedes test.
- stated-limitations: workflows written around one commercial analysis package (named as used; steps described as transferable to other software); single material; no uncertainty statement.
- follow-up: protocols.io versions; du Plessis 2018 review "X-ray microcomputed tomography in additive manufacturing" (doi:10.1089/3dp.2018.0060); scan-parameter guideline cited as [10].

## Reviews of CT standardisation status (snowball pass)

### overview-industrial-xct-npl-eng32_sun_2012
- cite: Sun, W.; Brown, S. B.; Leach, R. K. (2012). An overview of industrial X-ray computed tomography. NPL Report ENG 32. National Physical Laboratory, Teddington (63 pp.).
- lang: en
- type: report
- tier: T1
- copyright: FR (© NPL; "extracts may be reproduced provided the source is acknowledged"; no extra terms on the eprints record)
- read-copy: https://eprintspublications.npl.co.uk/5385/1/ENG32.pdf (publisher version)
- found: 2026-11-09 WebSearch "NPL good practice guide X-ray computed tomography dimensional measurement pdf"
- areas: P0-07, P0-08, P0-09
- summary: NMI review of industrial CT for traceable dimensional metrology as of 2012; only section 6 (calibration, verification, standards, system capabilities, reference objects,
  comparisons) was used here; section 7 (summaries of commercial systems) was not used (§ 4.3).
  States that no international standard then covered CT system calibration or verification; lists ISO 15708-1/-2, the ISO/TC 213 WG 10 working document (based on VDI/VDE 2630,
  to become part of ISO 10360, not public), ASTM E1695, E1441 and E1570 (as cited); contrasts CT with the ISO 10360-2/-5/-7 CMM verification principle.
  Describes two early comparisons: a 2009 micro-CMM and micro-CT comparison among VSL, NPL, PTB and METAS (pilot METAS; ball plate, sapphire and silicon nitride spheres,
  tungsten carbide ring, tetrahedral group of 0.5 mm spheres; ball plate and ring not measured by CT because of size and beam hardening; results unpublished at the time),
  and CT Audit (fifteen participants; items in polyethylene boxes; detailed procedures, reporting sheets, CAD models and nominal values supplied; anonymous results).
- concepts: acceptance test, reverification test (ISO 10360-1); system capabilities (spatial resolution, statistical noise, artefacts); MTF via edge response → line spread → Fourier transform;
  sphere-based PSF/MTF (Grimmer et al.); detectability vs resolution (ISO 15708-1); artefact classes (physics-, scanner-, computer-based); PTB reference objects; NMI comparison.
- reported-results: CT Audit as summarised: diameters and sphere distances closer to reference than form error; inner and outer tube diameters deviated in a "mirror distribution"
  (inner mostly negative, outer mostly positive).
- stated-limitations: snapshot of 2012; standards then in draft.
- follow-up: METAS-piloted micro-CMM/micro-CT comparison 2009 (results publication not identified); Grimmer et al. sphere MTF method; NPL GPG80 dimensional metrology guide (general, not CT).

## Accreditation and proficiency testing — snowball additions

### measurements-inspection-process-ilac-g27_ilac_2019
- cite: ILAC (2019). ILAC-G27:07/2019 Guidance on measurements performed as part of an inspection process (2nd edition; 1st endorsed 2017). ILAC Inspection Committee / Accreditation Committee. 31 pp.
- type: report (accreditation guidance)
- tier: T2
- copyright: FR (© ILAC; authorised reproduction encouraged for education, standardisation and accreditation purposes with acknowledgement)
- read-copy: https://ilac.org/?ddownload=122667 (publisher version)
- found: 2026-11-09 follow-up field of policy-proficiency-testing_ilac_2024; ILAC guidance-series page
- areas: P0-07, P0-01, P0-06
- summary: Guidance for accreditation bodies and inspection bodies on measurements that form part of an inspection under ISO/IEC 17020 (inspection = examination plus conformity
  determination), and when ISO/IEC 17025 requirements should be applied to them. A three-question sequence: does an element include measurement (Q1); should it be done under
  17025 accreditation (Q2: scheme owner requires it, subcontracting, offering the measurement separately, showing capability); which individual 17025 requirements are relevant (Q3,
  through the "bridging" clauses 6.3.1 and 7.1.1–7.1.3 of 17020, depending on how critical the measurement is to the inspection outcome).
  Annexes compare 17020 and 17025 on independence, metrological traceability, method validation and quality assurance; nine case studies (e.g. magnetic particle and ultrasonic
  inspection of welds and pressure structures, leak and pressure testing).
- concepts: inspection vs testing vs examination vs measurement (ISO/IEC 17000, 17020, VIM definitions); conformity assessment body (CAB); bridging clauses; criticality of a measurement to an
  inspection outcome; 17025 7.7.1 quality-assurance options (PT, other ILCs, reference materials, replicate tests, retesting retained items, intralaboratory comparisons, blind samples);
  ILAC P9 statement that PT is not a usual element of accreditation for most inspection types.
- inputs/outputs: an inspection procedure with embedded measurements → applicable accreditation requirements for those measurements.
- stated-limitations: interprets ISO/IEC 17020:2012 only; adds no new requirements.
- follow-up: ISO/IEC 17020:2012; ILAC P8:03/2019 (accreditation symbols/claims); ILAC P9 (in this area).

### pt-ilc-participation-policy-urp33_iajapan_2026
- cite: NITE IAJapan (2026). URP33-03 IAJapan 技能試験及び/又は技能試験以外の試験所間比較への参加に関する方針（第3版）[IAJapan policy on participation in proficiency testing and/or interlaboratory comparisons other than proficiency testing, 3rd edition], 2026-07-13 (1st edition 2025-01-16; replaces the withdrawn URP24 PT policy). National Institute of Technology and Evaluation, Accreditation Center. 16 pp.
- title-orig: IAJapan 技能試験及び/又は技能試験以外の試験所間比較への参加に関する方針
- lang: ja
- type: report (accreditation-body policy)
- tier: T2
- copyright: FR (Japanese government agency document; only an "uncontrolled copy when copied or printed" notice, no use restriction)
- read-copy: https://www.nite.go.jp/data/000156328.pdf (publisher version; 1st edition also seen at https://www.nite.go.jp/data/000155794.pdf)
- found: 2026-11-09 follow-up field of jcss-technical-guidance-cmm-jct20113_nite_2026; WebSearch "IAJapan URP33 技能試験 試験所間比較 参加 方針 pdf nite.go.jp"
- areas: P0-07
- summary: Policy of the Japanese accreditation body for calibration laboratories (JCSS, which includes CT-based CMM calibration under JIS B 7440-11), testing laboratories (JNLA)
  and reference-material producers (ASNITE). Every registered/accredited body must keep a PT/ILC participation plan with a documented justification that the participation is
  representative of its scope: decide level (technically equivalent areas and items) and frequency, select schemes, or define an alternative approach when none is available.
  Minimum: participation at least once every four years per calibration-method class (JCSS) or test-method class; otherwise demonstrate competence by an alternative approach and
  keep records. Results outside the laboratory's own predefined action criteria must be reported to IAJapan with root-cause actions (Annex D).
- concepts: 技能試験 PT; 技能試験以外の試験所間比較 ILC other than PT; 参加の正当性評価 justification of participation; 参加のレベル level (技術的に同一とみなされる領域, technically
  equivalent area; 対象品目 items); 代替アプローチ alternative approach; 処置基準 action criteria; order of preference: (a) PT from an ISO/IEC 17043-accredited provider, (b) other PT
  (e.g. by learned societies or industry associations), (c) ILC to determine performance, incl. bilateral comparison with an NMI or an accredited laboratory (reference laboratory's
  CMC expanded uncertainty equal or smaller), (d) ILCs organised for other purposes (NMI key comparisons, RM value assignment, method validation);
  reasons a PT may be unavailable (no matching scheme, not run within 4 years, full, assigned value too costly, documents not in an understood language);
  risk factors for level and frequency (internal QC, workload, staff turnover, traceability source, method stability, criticality of data, staff experience), after EA-4/18 and Global ACI-TECH-1-008.
- inputs/outputs: a laboratory's scope → PT/ILC participation plan, justification record, alternative-approach record.
- follow-up: Global ACI-TECH-1-008 (M) Policy for proficiency testing and/or interlaboratory comparisons other than PT (cited; successor body document to ILAC P9, not yet checked);
  Global ACI-MRA-001; Annex C record examples.

### ilcs-other-than-pt-leaflet_eurachem_2024
- cite: Eurachem EEE-PT working group (2024). Interlaboratory comparisons other than proficiency testing. Eurachem leaflet, 1st English edition (Ed. 1a), March 2024. 2 pp.
- type: report (leaflet)
- tier: T3
- copyright: FR (Eurachem publication; no terms beyond standard copyright seen)
- read-copy: https://www.eurachem.org/images/stories/leaflets/pt/ILCs/PT_ILC_V1_EN_a.pdf (publisher version)
- found: 2026-11-09 WebSearch "\"Global ACI-TECH-1-008\" policy proficiency testing interlaboratory comparisons pdf"
- areas: P0-07
- summary: Explains what ISO/IEC 17025 7.7.2 "ILCs other than PT" can be and their limits as a substitute for PT. Three ILC types after IUPAC nomenclature: PT (designed to evaluate
  participants, ISO/IEC 17043), method performance (collaborative) studies, and reference-material certification studies; plus small ILCs (EA-4/21) and split-sample ILCs.
  Limits of non-PT ILCs: all participants use the procedure under validation, which may not be their routine one; equal-variability statistical models give no per-laboratory performance;
  extra replication and reporting formats unlike routine work; certification reports may list results without performance evaluation; the laboratory must evaluate the organiser's
  competence as an external provider (17025 6.6).
- concepts: PT vs ILC; method performance study / collaborative study; material certification study; small ILC; split-sample ILC; EPTIS.
- follow-up: Horwitz (1994) Nomenclature of interlaboratory studies, IUPAC Recommendations (Pure Appl. Chem. 66(9):1903-1911); Eurachem leaflet "Let's call a PT scheme a PT scheme!".

### image-quality-ct-standardisation_obaton_2025
- cite: Obaton, A.-F.; Ewert, U.; Roth, H.; Wilbig, J.; Brouczek, D.; Schwentenwein, M.; Burkhard, S.; Küng, A.; Remacha, C.; Cochennec, N.; Gay, L.; Katić, M. (2025). Determination of the image quality in computed tomography and its standardisation. Journal of Nondestructive Evaluation 44:128. doi:10.1007/s10921-025-01266-x
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND-4.0 (the article's own licence; Springer open-access publisher version)
- read-copy: https://link.springer.com/content/pdf/10.1007/s10921-025-01266-x.pdf (publisher version); the annex (step-by-step use of one commercial analysis package) was not used (§ 4.3)
- found: 2026-11-09 OpenAlex forward citations of doi:10.1088/1361-6501/acd8dd
- areas: P0-07, P0-05, P0-04
- summary: Inventory of industrial CT standards as of 2025 plus the image-quality methodology being standardised in the EMPIR/EMP project SensMonCTII (2024–2027, coordinated by FSB Croatia;
  LNE, METAS, Kowotest, Safran partners), whose aim is a draft EN ISO 15708-5 on detail detection sensitivity. Defines image quality via MTF (edge of reconstructed cylinder/disk slices),
  CDF (contrast and noise in the centre), the contrast-detail diagram CDD(D*) = c · CDF(D*)/MTF(1/(2D*)), and the numerical detail detection sensitivity DDS_limit = CDD at 100 % contrast;
  visual DDS = smallest visible hole in a star-pattern disk IQI. First ceramic disk IQIs (Al2O3, vat photopolymerisation, 32 mm and 50 mm, holes 32–200 µm) were made and scanned.
- standards-status reported (attributed to the authors):
  ISO 10360-11: WG 10 work began about 2008; the formal project (2018–2020) was never completed for lack of agreement and was abandoned.
  ISO/TC 135/SC 5: ISO 15708-1:2024, -2:2025, -3:2017, -4:2017 (minor revisions in 2024); ISO lacks CDF/CDD/DDS.
  ASTM E07.01 (designations and titles only here): E1441-19, E1672-12(2020), E1570-19 (fan beam), E3375-23 (cone-beam CT examination), E1935-97(2019), E1814-14(2022), E1695-20,
  E3505-25 (direct determination of CT detail detection sensitivity and numerical detection limit, July 2025), drafts WK71550 (CT examination of AM components) and WK84977
  (controlling quality of CT dimensional measurements with representative quality indicators, RQIs); the physiological factor c = 3 was in E1695-95(2011), removed in E1695-20
  and now a user-defined value in E1441-19; a 2022 round robin confirmed c = 3 for circular holes.
  ISO/TC 261–ASTM F42 JG 59: PWI 52971 "Additive manufacturing — NDT and evaluation — Dimensional measurements on XCT images" (registration ballot agreed March 2025).
  Also lists ASME B89.4.23-2020, VDI/VDE 2630 parts 1.1, 1.2, 1.3, 1.4, 2.1 and JIS B 7440-11:2024.
- concepts: image quality; unsharpness, contrast, noise (after ASTM E1695); MTF, MTF10 %, image spatial resolution SR_image; CDF; CDD; physiological factor c; detail detection sensitivity DDS
  (numerical DDS_limit, visual DDS); disk image quality indicator (IQI) with holes on star spokes; beam-hardening correction influence; penetration length.
- reported-results: 50 mm disk (44.6 µm voxel): MTF10 % 8.24/7.85 lp/mm, SR_image 60.7/63.7 µm, DDS_limit 80.3/84.7 µm for two beam-hardening corrections;
  32 mm disk (8.6 µm voxel): MTF10 % 26.89 lp/mm, SR_image 18.6 µm, DDS_limit 24.9 µm. Image quality depended slightly on the BHC and DDS scaled with voxel size;
  printed holes were rectangular, so the visual DDS was not yet representative.
- stated-limitations: preliminary; uncertainty of the image-quality metrics not yet evaluated; IQI manufacturing conformity to be improved; dimensional accuracy not addressed.
- follow-up: ASTM E3505-25, E3375-23, WK84977, WK71550 (designation only); SensMonCTII project outputs (EURAMET); PWI/ISO 52971; ISO 15708-5 draft; Ewert et al. on DDS (ref [9]).

## ASTM E07.01 computed tomography standards — snowball additions (designation only, § 4.4)

### astm-e3375-cone-beam-ct-examination_astm_2023
- cite: ASTM E3375-23 Standard Practice for Cone Beam Computed Tomographic (CT) Examination (current as listed in 2025)
- copyright: PW
- scope: not recorded (ASTM AI-use notice); title indicates the cone-beam counterpart of E1570 (fan beam).
- related: ASTM E1570-19 (retitled "fan beam" per the 2025 listing), E1441-19, E1695-20.
- source-of-info: Table 1 of image-quality-ct-standardisation_obaton_2025; no ASTM page read.
- purchase: ASTM (not checked).

### astm-e3505-ct-detail-detection-sensitivity_astm_2025
- cite: ASTM E3505-25 Standard Practice for Direct Determination of Computed Tomography (CT) Detail Detection Sensitivity and Calculation of Numerical Detection Limit (published July 2025)
- copyright: PW
- scope: not recorded (ASTM AI-use notice); per the citing paper it uses a disk IQI with holes to give a visual DDS and a numerical DDS_limit from the CDD at 100 % contrast.
- related: ASTM E1695-20, E1441-19; planned EN ISO 15708-5 (SensMonCTII); ASTM drafts WK84977 (RQIs for CT dimensional measurement quality) and WK71550 (CT of AM components), not yet published.
- source-of-info: image-quality-ct-standardisation_obaton_2025; no ASTM page read.
- purchase: ASTM (not checked).

### acceptance-reverification-ct-simulative-misalignments_wohlgemuth_2022
- cite: Wohlgemuth, F.; Hausotte, T.; Schmidt, I.; Kimmig, W.; Imkamp, K. D. (2022). Acceptance and reverification testing for industrial computed tomography – a simulative study on geometrical misalignments. Journal of Sensors and Sensor Systems 11:171-186. doi:10.5194/jsss-11-171-2022
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://jsss.copernicus.org/articles/11/171/2022/jsss-11-171-2022.pdf (publisher version)
- found: 2026-11-09 OpenAlex forward citations of doi:10.6028/jres.124.014 (NIST Part I)
- areas: P0-07, P0-08
- summary: Radiographic simulation study (BAM's aRTist 2 simulator, then reconstruction and surface determination as for real data) of how geometrical misalignments, single and combined,
  affect the two sphere-based acceptance-test measurands: sphere centre-to-centre distance (SD) errors and probing form errors. Addresses a difference between the draft
  ISO 10360-11 (German draft E DIN EN ISO 10360-11:2021-04: SD lengths up to 85 % of the maximum distance in the measurement volume) and VDI/VDE 2630-1.3 and ASME B89.4.23 (up to 66 %),
  in relation to an MPE specified as a linear function of length (ISO 10360-1 definition 9.2).
  Proposes an automatic worst-case criterion (convex hulls of error vs nominal length using points up to 66 % and all points, with derived MPE lines) to flag "more than linear" growth.
  Study funded by two CT system manufacturers (stated by the authors).
- concepts: acceptance and reverification test; sphere distance error; probing form error; MPE linearity (four error patterns: linear, roughly linear, less than linear, more than linear);
  Pearson correlation as linearity gauge and its insufficiency; convex-hull criterion; scaling misalignments (translations of rotary table, source, detector along the beam) vs
  detector tilts and dynamic rotary-table errors; 66 % rule from ISO 10360-2/-7/-8; virtual artefact with 132 spheres of 4 mm.
- inputs/outputs: simulated misalignment sets → SD errors vs nominal length, probing form errors, flagged cases.
- materials/conditions: simulated aluminium artefact, idealised linear detector; misalignment amplitudes scaled to give SD errors in a 10–20 µm range.
- reported-results: of 182 simulations, 10 were flagged by the criterion; two were in fact linear, eight involved dynamic rotary-table misalignments that also produced pronounced probing
  form errors. Scaling misalignments give the smallest form errors but SD errors linear in length; all other misalignments are detectable to some extent by form error.
  Conclusion (authors): probing form error plus SD lengths up to 66 % suffice to detect each geometrical misalignment studied; no need for 85 %.
- stated-limitations: simulation only; misalignment magnitudes estimated and reduced; idealised detector and material.
- follow-up: E DIN EN ISO 10360-11:2021-04 (German publication of the DIS); NIST JRES Parts I–III (in this area); aRTist simulator (BAM; Bellon et al. 2012).

## China — snowball additions

### industrial-ct-dimensional-uncertainty-evaluation_li_2021
- cite: Li, J.; Li, S.; Cheng, Y.; Liu, Q.; Chen, Y. (2021). 工业计算机断层成像几何尺寸测量不确定度评定 [Uncertainty determination for dimensional measurements with industrial computed tomography]. 无损检测 (Nondestructive Testing) 43(1):24-28. doi:10.11973/wsjc202101007
- title-orig: 工业计算机断层成像几何尺寸测量不确定度评定
- lang: zh
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0 (dc.rights on the article page)
- read-copy: https://wsjc.mat-test.com/cn/article/pdf/preview/10.11973/wsjc202101007.pdf (publisher version; text extracted with mutool)
- found: 2026-11-09 WebSearch "JJF 工业计算机断层成像 CT 尺寸测量 校准规范 发布"
- areas: P0-07, P0-06
- summary: Applies the ISO/TS 15530-3 calibrated-workpiece method (U = k·√(u_cal² + u_p² + u_w² + u_b²), with u_b = b for an uncorrected system) to a conventional 450 kV NDT CT system
  (institute-built), using a two-sphere artefact of G10 silicon nitride balls (19.05 mm diameter, 38.10 mm centre distance). Nine repeats instead of the ≥ 20 the standard asks,
  justified by measurement time. Surface by 50 % iso-value threshold and least-squares sphere fit in a commercial analysis package (named as used).
  States that China had no recognised specification for industrial CT measurement uncertainty and that CT dimensional results are generally not traceable.
- concepts: 已校准工件 calibrated workpiece; 测量不确定度评定 uncertainty evaluation; u_cal (from GB/T 31703-2015 G10 ball tolerance ±0.25 µm), u_p (repeatability, type A), u_w (CTE uncertainty
  × temperature offset × length), u_b (systematic error b = ȳ − x_cal); 等值面阈值分割 iso-surface threshold segmentation (50 %); 刻度误差 scale error from magnification/axis positions;
  空间分辨率 spatial resolution; 抗阈值涨落 threshold-robust (sphere-centre distance).
- inputs/outputs: calibrated sphere pair, nine CT scans → uncertainty budget and expanded U for two diameters and the centre distance.
- materials/conditions: 280 kV, 1.5 mA, 0.4 mm focal spot, 2.5× magnification, 2 mm Fe filter, 1000 projections, 2048² detector of 0.2 mm pixels, FDK with Shepp-Logan filter; 24 °C.
- reported-results (as stated): b ≈ −29 to −30 µm, about 90 % of the budget; U(k = 2) = 65.6 µm and 64.7 µm (diameters) and 60.7 µm (centre distance); attributed to threshold segmentation,
  scale error from ordinary-grade axes and limited spatial resolution (~0.125 mm system limit) of an NDT-oriented system.
- stated-limitations: no prior system calibration/correction; fewer repeats than ISO/TS 15530-3 requires; one artefact.
- follow-up: 付康 et al. 2018 强激光与粒子束 30(5) (GUM-based CT linear-size uncertainty); 苏宇航 et al. 2016 无损检测 38(2):28-31 (CT uncertainty with calibrated gauge blocks);
  Shenzhen 2024 工业计量 34(1):20-21,67 (states lack of a CT calibration specification); JJF 2102-2024 (security-screening CT calibration, out of scope).

## Russia (snowball pass)

### xct-information-value-metallic-products_krupnina_2023
- cite: Krupnina, O. A.; Kosarina, E. I.; Mikhailova, N. A.; Demidov, A. A. (2023). Информативность результатов контроля изделий из металлических материалов методом рентгеновской компьютерной томографии [Information value of the results of examining metallic products by X-ray computed tomography]. Вестник МЭИ (Vestnik MEI) 2023(1):155-165. doi:10.24160/1993-6982-2023-1-155-165
- title-orig: Информативность результатов контроля изделий из металлических материалов методом рентгеновской компьютерной томографии
- lang: ru
- type: journal
- tier: T1
- copyright: FR (free download from the journal site; no licence statement found)
- read-copy: https://vestnik.mpei.ru/index.php/vestnik/article/download/915/812/1719 (publisher version)
- found: 2026-11-09 WebSearch "ГОСТ Р ИСО 15708 компьютерная томография неразрушающий контроль радиационные методы стандарт"
- areas: P0-07, P0-05
- summary: The authors state that Russia has no normative-technical base regulating the choice of CT inspection parameters
  or methods for assessing CT result quality, and therefore review the US test method for CT system performance (cylindrical/disk test object; MTF, CDF, CDD) as described in the
  literature, plus artefact types and their mitigation. Recommendations attributed to that method for the test object: material and diameter chosen so attenuation matches the
  inspected object (preferably the same alloy), diameter filling a large part of the reconstructed slice, sufficient thickness, smooth surface, axis perpendicular to the slice.
  Groups influences on CT "information value" into five groups: equipment, environment, data processing, object properties, and inspection technique.
- concepts: информативность (information value) РКТ; пространственное разрешение (spatial resolution); ФПМ/MTF; функция распознавания контраста CDF; диаграмма контраст-детализация CDD;
  артефакт (any discrepancy between reconstructed and true attenuation coefficients); шум (mean and standard deviation of grey levels); cone-beam artefact.
- inputs/outputs: CT scans of a cylindrical test object → MTF, CDF, CDD as quality indicators for objects of similar attenuation scanned under the same conditions.
- stated-limitations: review-type; no new measurement data on dimensional accuracy.
- follow-up: no GOST R adoption of ISO 15708 found in this query (not established either way; Russian standards catalogues not checked).

### industrial-ct-laboratory-accreditation-cnas_ni_2021
- cite: Ni, P.; Zhang, W.; Guo, M.; Fu, K.; Pan, F. (2021). 工业CT检测的实验室能力认可 [Laboratory accreditation of industrial computed tomography testing competence]. 无损检测 (Nondestructive Testing) 43(9):58-63. doi:10.11973/wsjc202109013
- title-orig: 工业CT检测的实验室能力认可
- lang: zh
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0 (dc.rights on the article page)
- read-copy: https://wsjc.mat-test.com/cn/article/pdf/preview/10.11973/wsjc202109013.pdf (publisher version; text extracted with mutool)
- found: 2026-11-09 WebSearch "GJB 工业CT 国家军用标准 ... GJB 5312 OR GJB 6219" (the seed-pass download of this item had stalled)
- areas: P0-07, P0-06
- summary: CNAS-funded study (authors from an ordnance research institute and the China National Accreditation Service) of accrediting industrial-CT testing laboratories under
  CNAS-CL01:2018 (= ISO/IEC 17025:2017). Status around 2021: >400 organisations with >600 industrial CT systems in China; >40 CT-related standards (ISO 4, ASTM 8, GB 20, GJB 3, sector
  standards HB/QJ/WJ 12); only 11 laboratories CNAS-accredited for CT, mostly to GJB 5312-2004 (9 labs) and GB/T 29070-2012 (3), some to ASTM E1570-19, GJB 5311-2004, HB 20118-2012;
  CNAS-CL01-A006 (NDT application note) has no CT-specific rules and CNAS-AL06 has no CT sub-category.
  Covers personnel qualification (ISO 9712 revision to add CT as a radiography sector; GJB 9712A-2008 CT certification; certificate counts), equipment verification (table comparing check
  intervals in GJB 5312, GB/T 29070, ASTM E1570-19 and ISO 15708-4: e.g. spatial and density resolution yearly vs weekly; dimensional capability verified before testing in E1570 and 15708-4),
  check methods per parameter (disk/MTF, line-pair gauges, density-difference, steel-equivalent thickness per GB/T 37158-2018, slice thickness, image scale with calibrated sphere
  dumbbells, focal spot per GB/T 25758), process control, uncertainty evaluation, and assurance of validity.
- concepts: 实验室认可 laboratory accreditation; CNAS-CL01; 技术能力 technical competence; 核查 intermediate check vs 校准 calibration; 空间分辨率, 密度分辨率, 缺陷检测能力, 尺寸测量精度;
  最大可检测钢厚度 maximum detectable steel thickness; 哑铃球 sphere dumbbell (image-scale reference); 综合评定法 "black-box" combined uncertainty evaluation (repeat tests plus reference-piece
  and scale terms); 能力验证 PT; 实验室间比对 ILC; 期间核查; 留样再测; 盲样测试.
- reported-results (as stated): no ISO/IEC 17043-accredited PT provider for industrial CT existed in China or abroad; external QC is by bilateral/multilateral ILCs among systems of similar
  energy and performance; recommends yearly calibration of resolution test gauges and dimensional reference pieces, and checks covering at least steel-equivalent thickness, best spatial
  resolution, best density resolution, smallest detectable flaw and dimensional accuracy; authorised signatories to hold RT level III plus CT level II, or CT level III.
- stated-limitations: national accreditation perspective; no uniform CT calibration specification existed.
- follow-up: GJB 5312-2004 工业射线层析成像(CT)检测; GJB 5311-2004 工业CT系统性能测试方法; GB/T 37158-2018; HB 20118-2012; GB/T 36232-2018; CNAS-CL01-A006:2018; ISO 9712 revision;
  郭智敏 et al. 2011 无损检测 33(11) and 2015 CT理论与应用研究 24(3) (comparison of spatial-resolution test methods).

### gjb-industrial-ct-standards_gjb_2004
- cite: GJB 5312-2004 工业射线层析成像(CT)检测 [Industrial radiographic computed tomography (CT) testing]; GJB 5311-2004 工业CT系统性能测试方法 [Performance test methods for industrial CT systems] (Chinese national military standards; current status not verified; a third CT-related GJB exists per the citing paper, number not given)
- copyright: PW (military standards; not publicly available)
- scope: from the citing paper: GJB 5312 is the testing standard most used for CNAS accreditation of CT laboratories (9 of 11 labs ~2021); it requires yearly spatial- and density-resolution
  checks (and after installation, repair or part replacement), defect-detection verification before testing and CT personnel certification; GJB 5311 gives CT system performance test methods.
- governs: NDT CT testing and system performance checks in the Chinese defence sector.
- related: GB/T 29069-2012 and GB/T 29070-2012 (civil counterparts, this area); GJB 9712A-2008 (NDT personnel incl. CT).
- source-of-info: industrial-ct-laboratory-accreditation-cnas_ni_2021.
- purchase: not offered publicly.

## European metrology projects feeding CT standards (snowball pass)

### sensmonct2-publishable-summary_euramet_2026
- cite: SensMonCT II consortium (2026). Publishable summary for 23NRM05 SensMonCT II — Advanced detail sensitivity monitoring by new concepts to improve the reliability of safety relevant products using industrial computed tomography. European Partnership on Metrology (EURAMET), issued January 2026. 6 pp.
- type: report (project summary)
- tier: T1
- copyright: FR (EURAMET download marked "PU – Public, fully open"; no further terms)
- read-copy: https://www.euramet.org/research-innovation/search-research-projects/details/project/advanced-detail-sensitivity-monitoring-by-new-concepts-to-improve-the-reliability-of-safety-relevant-products-using-industrial-computed-tomography (project page; publishable summary PDF 23NRM05_Publishable_Summary.pdf)
- found: 2026-11-09 WebSearch "SensMonCT EURAMET project detail detection sensitivity industrial CT 15708-5 draft"
- areas: P0-07, P0-04, P0-09
- summary: Normative EURAMET project (coordinator FSB Croatia; NMIs/DIs CMI, DTU, LNE, METAS, MIKES, PTB, RISE; plus industry and universities) to replace operator-judged detail
  sensitivity checks of industrial CT (representative quality indicators, RQIs per ASTM E1817, inspected before and after each shift) with traceable multi-scale gauges and automated
  evaluation, and to prepare an NWIP for EN ISO 15708-5 "Radiation methods for CT — Performance evaluation and long-term stability" (need recorded in ISO/TC 135/SC 5 resolution 10/2023,
  N508, with CEN/TC 138/WG 1 and the CEN/CENELEC STAIR consultation). Results already fed ASTM E3505-25; revisions of ASTM E1695 and E3375 are being worked on.
- concepts: detail sensitivity / detail detection sensitivity; RQI (ASTM E1817); multi-scale gauges (structures 2–200 µm, outer diameters 1.44–50 mm, by subtractive and additive
  manufacturing, laser ablation drilling and X-ray lithography); traceable gauge calibration (holes ≥ 63 µm by tactile CMM; smaller by optical, AFM, SEM under evaluation);
  sine-wave vs square-wave MTF; existing line-pattern gauges (e.g. JIMA-RT CT-01, 3–7 µm) characterised only at the surface by SEM; evaluation combining spatial-frequency analysis of contrast
  and MTF with detective quantum efficiency theory; virtual round robin on simulated data; free reference software and reference image data bank planned; links to EMPIR 17IND08 AdvanCT
  (dimensional) and 18NRM07 NanoXSpot (focal spot).
- reported-results: the automated evaluation software reliably determined the minimum detectable flaw size in a virtual round robin (as stated); physical round robin and uncertainty budgets pending.
- stated-limitations: interim summary; standard draft not yet produced.
- follow-up: ASTM E1817 (RQIs; designation only); JIMA-RT CT-01 resolution gauge (Japan); 18NRM07 NanoXSpot outputs; project website; Ewert et al. 2025 DIR paper (blocked, log).

## Spatial-resolution verification objects (snowball pass)

### xct-spatial-resolution-verification-objects_zwanenburg_2026
- cite: Zwanenburg, E. A.; Navarro-Cía, M.; Williams, M. A.; Warnett, J. M. (2026). Micro-manufacturing for XCT spatial resolution verification objects. NDT & E International 160:103681. doi:10.1016/j.ndteint.2026.103681
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://wrap.warwick.ac.uk/id/eprint/197569/3/1-s2.0-S0963869526000526-main.pdf (Warwick repository; publisher CC BY version)
- found: 2026-11-09 OpenAlex forward citations of doi:10.1007/s10921-025-01266-x
- areas: P0-07, P0-09
- summary: Notes that the common spatial-resolution check is the JIMA chart (JIMA-C006-R:2006, a plate with line-pair sets of 0.4–15 µm), a 2D radiographic method that does not translate
  directly to the reconstructed 3D volume, and that the "three voxels" rule of thumb depends on scan quality. Makes 3D line-pair verification objects by micro-manufacturing:
  intrusions etched by plasma FIB (internal, pore-like features) and extrusions (walls on a disk) by two-photon polymerisation (2PP) and an electrochemical printing method.
- concepts: spatial resolution vs voxel size; line-pair verification object; JIMA chart; wire pairs (ISO 19232-1 duplex-wire type); image unsharpness formula from ISO 17636-2; intrusions vs extrusions;
  aspect ratio limits; position dependence of resolution in the scan volume.
- reported-results: stable metal and polymer walls down to 5 µm (50 µm high) were made; 2PP walls stable at aspect ratios up to about 1:5–1:10 (as stated); hole designs limited to about 50 µm and affected by beam hardening.
- stated-limitations: manufacturing small features in a usable volume remains hard; metal printing at these scales immature.
- follow-up: JIMA-C006-R:2006 (Japan Inspection Instruments Manufacturers' Association; designation only); ISO 19232-1; ISO 17636-2.

## Language-sweep additions (2026-11-11)

### ct-defect-size-uncertainty_song_2023
- cite: Song, F.; Zhang, Y. (2023). 工业CT系统检测过程中缺欠尺寸的测量不确定度 [Measurement uncertainty of defect (missing) dimensions in the detection process of industrial CT systems]. 无损检测 (Nondestructive Testing) 45(2):44-47. doi:10.11973/wsjc202302009
- title-orig: 工业CT系统检测过程中缺欠尺寸的测量不确定度
- lang: zh
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0 (dc.rights on the article page)
- read-copy: https://wsjc.mat-test.com/cn/article/pdf/preview/10.11973/wsjc202302009.pdf (publisher version; text layer partly garbled)
- found: 2026-11-11 WebSearch "GB/T 37158 工业CT 尺寸测量 标准" (also a P0-09 lead)
- areas: P0-07, P0-06, P0-10
- summary (translated, paraphrased): Authors from a Shanghai materials institute working on proficiency testing and standardisation build a GUM (JJF 1059.1-2012) budget
  for measuring internal-defect size with an NDT CT system, using a calibrated aluminium cylinder with a drilled long transverse hole as a calibrated "defect".
  Model: measured size = nominal + corrections for measurement process, detector pixel size, system spatial resolution, density resolution, dynamic error, calibration of the test piece,
  temperature and systematic error (bias = mean minus calibrated value); all sensitivity coefficients 1. Notes that no international standard for CT metrological characteristics
  was formally published and cites VDI/VDE 2630 as the German reference; MCM (JJF 1059.2) named as the alternative.
- inputs/outputs: 10 repeated measurements of one defect (diameter and length, ISO-50 % threshold surface), calibration certificate of the test piece, manufacturer's resolution figures → expanded uncertainty.
- materials/conditions: aluminium alloy cylinder Ø80 mm × 30 mm with a Ø1.5 mm × 8 mm hole; 300 kV microfocus source; 3072 × 3072 flat panel, 139 µm pixels; temperature ±2 °C uniform.
- reported-results: largest contributors stated as measurement process, detector pixel size, spatial resolution and systematic error; expanded uncertainty for the defect length about 0.2 mm (k = 2) as stated.
- stated-limitations: one test piece, one system, one defect geometry; pixel-size and resolution contributions taken as uniform distributions from manufacturer specifications.
- concepts: 缺欠 (imperfection, defect); 测量不确定度; 空间分辨率 / 密度分辨率 as uncertainty contributors; 已校准试件 (calibrated test piece); 系统误差; 合成标准不确定度; 扩展不确定度.
- follow-up: GB/T 37158-2018 (maximum detectable steel thickness, see gb-t-industrial-ct-series_sac_2012); P0-06 for GUM-based CT budgets.

### gb-t-ct-standards-iso-adoptions-supplement_sac_2021
- cite: Chinese national CT standards not in gb-t-industrial-ct-series_sac_2012: GB/T 41123.1-2021, GB/T 41123.2-2021, GB/T 41123.3-2021 无损检测 工业射线计算机层析成像检测 第1部分：原理、设备和样品 / 第2部分：操作和解释 / 第3部分：验证
  (Non-destructive testing — Radiation methods for industrial computed tomography — Parts 1–3; issued 2021-12-31, in force 2022-07-01);
  GB/T 12604.12-2021 无损检测 术语 第12部分：工业射线计算机层析成像检测 (NDT terminology, Part 12: industrial CT; issued 2021-12-31), which replaced GB/T 34365-2017 无损检测 术语 工业计算机层析成像(CT)检测 (issued 2017-09-29, abolished 2022-07-01);
  GB/T 26593-2011 无损检测仪器 工业用X射线CT装置性能测试方法 (NDT instruments — Test method for performance of industrial X-ray CT equipment; issued 2011-06-16, in force 2011-11-01);
  GB/T 37158-2018 无损检测 工业计算机层析成像(CT)检测最大可检测钢厚度测试方法 (test method for the maximum detectable steel thickness; issued 2018-12-28);
  GB/T 37122-2018 CT检测用最大可检测钢厚度测试卡 (test phantom for maximum detectable steel thickness; issued 2018-12-28, in force 2019-07-01). Status: current per listings except GB/T 34365.
- title-orig: as given in the cite line
- lang: zh
- copyright: PW
- scope: GB/T 41123 is the Chinese adoption of the 2017 ISO 15708 parts 2–4 (part 1 = ISO 15708-2, part 2 = ISO 15708-3 IDT, part 3 = ISO 15708-4 "qualification", given the Chinese title 验证 "verification");
  GB/T 12604.12 is a modified adoption (MOD) of ISO 15708-1:2017. The adoption relations come from search-result snippets of listing pages and are not confirmed from the standards' forewords.
  GB/T 26593 (instrument-side, from the ndls.org.cn record): terms, definitions and abbreviations plus test methods for spatial resolution, density resolution, positioning-cursor accuracy,
  slice-thickness accuracy and CT-value standard deviation; applies to factory inspection and type testing of industrial X-ray CT equipment.
  GB/T 37158 (from a search snippet of the national catalogue): with a phantom under set spatial-resolution conditions, the outer diameter of the phantom disc at a defined threshold is taken as the
  maximum detectable steel thickness; GB/T 37122 specifies the matching phantom. The 2018/2021 ISO-based editions postdate the 2012 GB/T series and the 2017 ISO editions have since been revised (ISO 15708-1:2024, -2/-3/-4:2025).
- governs: NDT-side CT terminology, procedure, qualification and equipment performance tests in China.
- related: gb-t-industrial-ct-series_sac_2012; iso-15708-1-vocabulary-preview_iso_2024, iso-15708-2-principles-preview_iso_2025, iso-15708-4-qualification-preview_iso_2025, ISO 15708-3 (P0-05);
  KS B ISO 15708-1 (2018, confirmed 2023, revised 2024-12-27), KS B ISO 15708-3 and -4 (2025-06-26) are the Korean adoptions listed on the same ndls.org.cn ISO 15708-1 page (the -3/-4 dates coincide with the ISO 2025 publication dates and another ndls listing shows only KS B ISO 15708-1 and -2 (2018, confirmed 2023); Korean editions not confirmed from KSSN).
- source-of-info: https://ndls.org.cn/standard/detail/c3609acfe0b60cd4ffb149b26c5bebcd (GB/T 26593); https://ndls.org.cn/standard/detail/6c3eba8a72df891f66ccee229a81c5eb (GB/T 34365);
  https://ndls.org.cn/standard/detail/2aee67756c46dd1fb1e65662ada86a2c (ISO 15708-1 page with related GB/T and KS adoptions); search snippets for GB/T 41123 adoption relations (reseller pages not opened)
- purchase: SAC / China Standards Press; prices not checked.

### ct-spatial-resolution-two-methods_guo_2015
- cite: Guo, Z.; Ni, P.; Cao, Y.; Qi, Z.; Qiao, R. (2015). 工业CT系统空间分辨率两种测试方法分析与评价 [Analysis and evaluation of two assessment techniques for ICT scanner spatial resolution measurement]. CT理论与应用研究 (CT Theory and Applications) 24(3):393-399. doi:10.15953/j.1004-4140.2015.24.03.08
- title-orig: 工业CT系统空间分辨率两种测试方法分析与评价
- lang: zh
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0 (dc.rights on the article page)
- read-copy: https://www.cttacn.org.cn/cn/article/pdf/preview/10.15953/j.1004-4140.2015.24.03.08.pdf (publisher version)
- found: 2026-11-11 WebSearch "郭智敏 工业CT 空间分辨力 测试方法 比较" (lead from the snowball gap list)
- areas: P0-07, P0-09
- summary (translated, paraphrased): Compares the two spatial-resolution tests used for acceptance of industrial CT systems in China: the line-pair gauge method of GJB 5312-2004 and GB/T 29069-2012
  (modulation per line-pair group from actual vs effective contrast) and the disc (edge) method in the style of ASTM E1695 as described in the literature (edge response → PSF → MTF),
  implemented by the authors in their own software. Both were applied with the same settings on three systems (a 450 kV X-ray CT and two 6 MV linac CTs).
  The line-pair results are higher than the disc MTF, strongly at low frequency; the authors explain part of the gap by square-wave versus sine-wave modulation (fundamental 4/π ≈ 1.27).
- concepts: 空间分辨率 (spatial resolution); 圆盘法 (disc method, edge-response MTF); 线对卡法 (line-pair gauge method); 调制度 (modulation); 有效对比度; 边界响应函数 ERF; 点扩展函数 PSF; 调制传递函数 MTF; 塞规片 (feeler-gauge leaves as line-pair gauge).
- materials/conditions: aluminium disc phantom; line-pair gauge made of metrologically checked feeler gauges (1.0–5.0 lp/mm groups); 400 kV, 2 mA, 0.25 mm slice; 6 MV, 1–2 mm slices; 512–4096 matrices.
- reported-results: ratio of line-pair to disc modulation close to the 1.27 square-wave factor at higher frequencies (deviation a few %), far above it at the lowest frequency (deviation 30 % to 451 % depending on system), as stated in Table 2.
- stated-limitations: three systems only; results depend on software implementation and method design, as the authors state.
- follow-up: GJB 5312-2004 (gjb-industrial-ct-standards_gjb_2004); GB/T 29069-2012; Zhang Chaozong 2007 (技术参数对性能指标的影响, 无损检测 29(1):48-52).

### xray-microtomography-metrology-comparison_budis_2013
- cite: Budiš, M. (2013). Srovnání možností uplatnění rentgenové mikrotomografie v metrologii s konvenčními přístupy [Comparison of X-ray microtomography possibilities of application in metrology with conventional approaches]. Master's thesis, Brno University of Technology (VUT), Faculty of Mechanical Engineering. hdl:11012/24726 (NUSL: nusl-230768)
- title-orig: Srovnání možností uplatnění rentgenové mikrotomografie v metrologii s konvenčními přístupy
- lang: cs
- type: thesis-msc
- tier: T3
- copyright: FR (dc.rights: standard licence agreement, full-text access without restriction)
- read-copy: https://dspace.vut.cz/server/api/core/bitstreams/3e65de23-76ca-4fe0-b3e3-f1ebefae53ce/content (thesis repository, 81 pages)
- found: 2026-11-11 NUSL record page invenio.nusl.cz/record/230768 (lead from P0-05 language sweep)
- areas: P0-07, P0-06, P0-09
- summary (translated, paraphrased): A laboratory-level "calibration" of a micro-CT station for length measurement, framed with Czech metrology terminology (TNI 01 0115:2009, the Czech VIM-based vocabulary)
  and ČSN ISO 5725-1/-4 trueness (bias) and precision. Three CFRP-rod ball bars with two ruby spheres each (nominal 100, 40 and 4 mm, CMM-calibrated, U = 1–2 µm, k = 2)
  are scanned at magnifications scaled to their size (2.88, 7.2, 72; pixel 71.4, 27.8 and 2.8 µm), five repeats each. Bias and standard deviation of the mean are fitted as functions
  of pixel size to give an instrument uncertainty (přístrojová nejistota) usable for any resolution setting in the calibrated range, combined with type B contributions in a spreadsheet;
  the thesis also compares micro-CT with CMM measurement capabilities and measures two industrial parts. No CT-specific standard (VDI/VDE 2630, ISO 10360) is applied.
- concepts: přístrojová nejistota (instrument uncertainty); strannost (bias); správnost/pravdivost (trueness); shodnost/preciznost (precision); etalon / pracovní etalon (measurement standard / working standard);
  konvenční hodnota (conventional value); kalibrační list (calibration certificate); bezpečnostní faktor for few repeats; TNI 01 0115; ČSN ISO 5725.
- materials/conditions: ball bars of CFRP and ruby; temperature 21.8–22.5 °C; the calibration certificates state a zero CTE for the bars, which the author treats as "expansion neglected".
- reported-results: bias and dispersion both grow as magnification falls (larger pixels), as stated; n = 5 repeats only.
- stated-limitations: only five repeats per standard because of laboratory load; one instrument; sphere-distance only.
- follow-up: TNI 01 0115:2009; ČSN ISO 5725-1/-4.

### ct-accuracy-test-gauges_kowaluk_2015
- cite: Kowaluk, T.; Ratajczyk, E. (2015). Wzorce do badania dokładności przemysłowych tomografów komputerowych i przykłady ich zastosowania [Gauges for accuracy tests of industrial CT scanners and examples of their application]. Mechanik 88(4):291-296. doi:10.17814/mechanik.2015.4.156
- title-orig: Wzorce do badania dokładności przemysłowych tomografów komputerowych i przykłady ich zastosowania
- lang: pl
- type: journal
- tier: T1
- copyright: FR (publisher PDF free on mechanik.media.pl; no licence statement seen)
- read-copy: https://www.mechanik.media.pl/pliki/do_pobrania/artykuly/18/k25-30.pdf (publisher version)
- found: 2026-11-11 WebSearch "tomografia komputerowa metrologia współrzędnościowa sprawdzanie dokładności tomografu wzorzec błąd pomiaru długości artykuł"
- areas: P0-07, P0-09
- summary (translated, paraphrased): Warsaw University of Technology authors apply the VDI/VDE 2630-1.3 parameter set to a laboratory metrology CT: length measurement error E with ball-stylus gauges
  (in-house 13- and 16-sphere gauges giving 78 and 120 reference distances, grouped in six distance series; and a vendor 22-stylus check gauge used for the test), and the material/geometry-dependent
  parameters GS (diameter error), GF (form error of a circular section) and GG (straightness of a bore axis) with an in-house aluminium stepped cylinder (seven steps 40 to 10 mm, 5 mm through-bore,
  CMM-calibrated). Notes that gauge blocks are limited to ~30 mm because the beam crosses the whole block, while sphere-based gauges avoid that penetration limit.
- concepts: błąd pomiaru długości E (length measurement error); błąd skanowania PF, PS (probing form/size error); parametry wymiarowo-materiałowe GS, GF, GG (material/geometry-dependent errors); rozdzielczość Dg;
  pomiar „w obrazie” (TS, fan beam / 2D) vs „na obrazie” (TT, cone beam / 3D); MPE_E = ±(A + L/K); wzorzec kulowy / stopniowy stożek cylindryczny (stepped cylinder cone).
- materials/conditions: 130 kV / 39 W microfocus system, 1536 × 1920 detector (127 µm pixels); magnification 2.86; three repeats; stepped cone measured ten times per diameter.
- reported-results: all length-error series within the manufacturer's MPE (4.5 + L/100) µm, deviations ≤ 1.8 µm, as stated; GS from −11 to −22 µm for outer diameters and about −1 µm to > 0.1 mm for inner diameters
  (the largest attributed to a damaged bore); GG = 0.057 mm, as stated.
- stated-limitations: one system; one damaged reference bore; uncertainty formulas given for GS and GG only.
- follow-up: Kowaluk, Ratajczyk, Rak (2013) PAK 59(5) repeatability on a training cube (BazTech, captcha); ct-accuracy-verification-methods_ratajczyk_2016.

### ct-accuracy-verification-methods_ratajczyk_2016
- cite: Ratajczyk, E.; Kowaluk, T. (2016). Metody sprawdzania dokładności przemysłowych tomografów komputerowych [Methods of accuracy verification of industrial CT scanners]. Mechanik 89(11):1654-1659. doi:10.17814/mechanik.2016.11.478
- title-orig: Metody sprawdzania dokładności przemysłowych tomografów komputerowych
- lang: pl
- type: journal
- tier: T1
- copyright: FR (publisher PDF free on mechanik.media.pl; no licence statement seen)
- read-copy: https://www.mechanik.media.pl/pliki/do_pobrania/artykuly/22/478.pdf (publisher version)
- found: 2026-11-11 WebSearch "bibliotekanauki.pl Kowaluk tomograf komputerowy sprawdzanie dokładności METROTOM wzorzec"
- areas: P0-07
- summary (translated, paraphrased): Polish-language account of the CT acceptance-test parameters in VDI/VDE 2630-1.3 and of an ISO 10360-11 project draft as it stood around 2016 (cited as "ISO CT 10360-11").
  The draft described differs from the 2021 DIS (iso-dis-10360-11-preview_iso_2021): it names two measuring modes — stationary "in-image" (St, no stitching/registration of partial images) and
  translational "on-image" (Tr) — with symbols such as P_Form.Sph.1x25::CT, P_Form.Sph.D95%::CT, P_Size.Sph.1x25::CT, P_Size.Sph.All::CT, E_Bi:Tr:CT, E_Bi:St:CT, E_Uni::CT, and material/geometry-dependent
  G_S, G_F, G_G (with Tr/St variants) from a stepped cylinder. Length test per the draft as reported: seven spatial directions (four required, position 1 default), five test lengths each measured three times,
  shortest ≥ 30 mm, longest ≥ 66 % of the volume diagonal, typically 210 length measurements across two measuring-volume sizes; reference-standard form and roughness < 20 % of any P MPE;
  reference standard CTE > 2 × 10⁻⁶ K⁻¹, otherwise substitute calculation for 8–13 × 10⁻⁶ K⁻¹ or an extra test length (~50 % of the largest) on a standard with such a CTE; material of the standard must be stated;
  Annex B multi-sphere reference standard usable for both probing and length tests.
- concepts: tryb stacjonarny „w obrazie” (St) / tryb postępowy „na obrazie” (Tr); błąd próbkowania (probing error); dwukierunkowy / jednokierunkowy błąd pomiaru długości (bidirectional / unidirectional);
  wzorce referencyjne (reference standards: ball bars, gauge blocks, step gauges, ball plates, hole plates, plates with spherical caps, cubes).
- stated-limitations: a summary of guideline and draft texts; the draft was later replaced by the 2021 DIS and the ISO project was then abandoned (see digest).
- follow-up: ISO 10360-11 committee drafts (not public); iso-dis-10360-11-preview_iso_2021; vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011.

### industrial-ct-dimensional-calibration-method_zhan_2024
- cite: Zhan, G.; Yao, Z. (2024). 尺寸测量型工业CT的校准方法研究 [Research on calibration method of industrial CT for dimensional measurement]. 工业计量 (Industrial Metrology) 34(1):20-21, 67. doi:10.13228/j.boyuan.issn1002-1183.2022.0350
- title-orig: 尺寸测量型工业CT的校准方法研究
- lang: zh
- type: journal
- tier: T1
- copyright: PW (full text via Wanfang/CNKI; abstract page free)
- read-copy: https://search.napstic.cn/literature/periodical/010gyjl202401007 (abstract page only)
- found: 2026-11-11 lead handed over by P0-09 (log line 112); WebSearch "JJF 工业CT 校准规范 地方计量技术规范 尺寸测量 ..."
- areas: P0-07, P0-09
- summary (translated, paraphrased, from the abstract only): A municipal metrology institute (Shenzhen) states that the lack of a calibration specification for dimensional industrial CT makes CT results hard to trace,
  analyses the metrological characteristics of industrial CT for dimensional measurement, and verifies them by experiment with an uncertainty analysis. Funded by the national key R&D programme (2021YFF0600104,
  a quality-infrastructure project). Characteristics, artefacts and numbers not visible in the abstract.
- concepts: 尺寸测量型工业CT (dimensional-measurement industrial CT); 校准方法 (calibration method); 计量特性 (metrological characteristics); 溯源 (traceability); 不确定度.
- stated-limitations: abstract only read.
- follow-up: full text (Wanfang); a Chinese JJF calibration specification for dimensional CT was still not found in this pass.
