# P0-07 — CT metrology standards and performance verification — digest

pass-state: seed complete 2026-11-08
progress: seed pass finished with 36 entries (several are series entries), 1 exclusion (ASTM store pages, use restriction), 0 supplanted;
PW standards recorded from public previews; key comparison reports blocked (PW/BW). Next pass: snowball.

## L3 area overview

Scope: documentary standards and guidelines that govern how an industrial CT system is specified, tested (acceptance, reverification, interim check),
qualified for a task, and how laboratories prove CT competence through interlaboratory comparisons and proficiency testing.
General uncertainty, decision rules and ISO 15530 are in P0-06; artefact designs and materials are in P0-09; ISO 15708-3 is in P0-05.

Topics and coverage after the seed pass:
- Dimensional CT acceptance/reverification tests (CMS view):
  ISO/DIS 10360-11 (2021 preview read; project deleted 2022, earlier WD deleted 2013; ISO/TC 213 WG 10 says CT parts are still being developed) [iso-dis-10360-11-preview_iso_2021];
  ISO 10360-102:2026 symbol grammar [iso-10360-102-symbol-grammar_iso_2026];
  VDI/VDE 2630-1.3 = VDI/VDE 2617-13 (2011) [vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011];
  ASME B89.4.23-2020 [asme-b89-4-23-xct-performance-evaluation_asme_2020];
  JIS B 7440-11:2024, a published national CT-CMS acceptance standard [jis-b-7440-11-ct-cms-acceptance_jsa_2024].
- Design of test positions (sensitivity to geometry errors): NIST JRES Parts I–III [xct-performance-detector-geometry-errors_muralikrishnan_2019,
  xct-performance-rotation-stage-errors_muralikrishnan_2019, xct-performance-magnifications_jaganmohan_2021]; the B89.4.23 application paper is in P0-09
  (b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021), as are Moroni & Petrò 2018 and the Ferrucci 2015 geometric calibration review.
- Task-specific uncertainty and test-process suitability for CT: VDI/VDE 2630-2.1 (calibrated workpieces; worked example in the free 2023 corrigendum)
  [vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015]; simulation-based route: VDI/VDE 2630-2.2 draft 2026 (basic qualification of radiographic simulation software)
  and 2.3 project (qualification of digital replicas) [vdi-vde-2630-2-2-simulation-software-draft_vdi_2026, vdi-vde-2630-2-3-digital-twin-project_vdi]; cross-ref ISO 15530-3, ISO/TS 15530-4 (P0-06).
- Influence factors and good practice: VDI/VDE 2630-1.2 (revision project to 2028) [vdi-vde-2630-1-2-influencing-variables_vdi_2018].
- Vocabulary: ISO 15708-1:2024, VDI/VDE 2630-1.1:2016 (German/English pairs), JIS B 7442:2013 [iso-15708-1-vocabulary-preview_iso_2024, vdi-vde-2630-1-1-fundamentals_vdi_2016, jis-b-7442-industrial-xct-vocabulary_jsa_2013].
- NDT-side CT performance and qualification (image quality, density): ISO 15708-2 and -4 (2025) [iso-15708-2-principles-preview_iso_2025, iso-15708-4-qualification-preview_iso_2025];
  EN 16016 (withdrawn predecessor) [en-16016-ct-series_cen_2011]; ASTM E1441, E1570, E1672, E1695, E1935, E1814 (bibliographic only) [astm-*];
  GB/T 29034/29067/29068/29069/29070, GB/T 35386/35391/35839 [gb-t-industrial-ct-series_sac_2012]; comparison of ISO/ASTM/GB [industrial-ct-standards-comparison_xiao_2023].
- Accreditation and proficiency testing: ISO/IEC 17025:2017, ISO/IEC 17043:2023, ISO 13528:2022 (PW) [iso-iec-17025-laboratory-competence_iso_2017,
  iso-iec-17043-proficiency-testing-providers_iso_2023, iso-13528-statistics-proficiency-testing_iso_2022];
  ILAC P9:01/2024, EA-4/18 G:2021, EA-4/21 INF:2026, Eurachem PT guide 2021 (free, read) [policy-proficiency-testing_ilac_2024, level-frequency-pt-participation_ea_2021,
  small-interlaboratory-comparisons_ea_2026, selection-use-interpretation-pt-schemes_brookman_2021];
  NMI key comparisons in dimensional metrology (KCRV, DoE, E_n and χ² test for many measurands) [ccl-key-comparison-guidelines-gd3_bipm_2024];
  Japan's JCSS accreditation guidance for CMM calibration, which lists JIS B 7440-11 [jcss-technical-guidance-cmm-jct20113_nite_2026].
- CT interlaboratory comparisons: CT Audit (Carmignato 2012), CIA-CT (Angel & De Chiffre 2013/2014), InteraqCT assemblies, Townsend 2018 (AM texture and dimensions),
  Villarraga-Gómez 2026 (performance metrics for CT ILCs): all blocked (PW or bot wall), recorded in log.md only.
  P0-09's Heřmánek 2017 thesis summarises CT Audit, CIA-CT and InteraqCT as reported.

Gaps (for the snowball and gap-fill passes):
- No free text of any CT interlaboratory comparison was obtained; MANUAL_DOWNLOADS candidates are listed in log.md (CIA-CT, InteraqCT, Townsend 2018, Villarraga-Gómez 2026).
- ISO 10360-11: current status after the 2022 deletion (new project number, CD, or relaunch) not established; JIS B 7440-11 relation to the ISO DIS unknown.
- ASTM scopes not recorded because of the ASTM AI-use notice; need literature that describes E1695/E1935 test methods, or human reading.
- Not yet searched: ISO/ASTM 52900-series AM NDT documents (e.g. ISO/ASTM TS 52905), ASTM E1316 CT terminology section, ASTM E2737/E2698 (DDA), ISO 19232 / ISO 17636 (radiography IQIs),
  DIN/DAkkS accreditation guidance for CT laboratories, DKD guidelines, UKAS / NPL good practice guides on dimensional CT, Korean KS, Russian GOST (e.g. GOST R ISO 15708 adoptions),
  GJB military CT standards (China), EURAMET guide on comparisons and CIPM MRA-G-11 (CCL-GD-3 read instead), IUPAC harmonised PT protocol, IAJapan URP33.
- Literature on standardisation itself: Bartscher et al. 2014 (MST, closed), Shakarji et al. 2020 (IMECE, closed), Takatsuji et al. 2014 (iCT, NDT.net bot wall), Lettenbauer 2007 (DIR).
- Material-influence surveys for standards: Bartscher, Illemann, Neuschaefer-Rube 2016 ISO test survey (CC BY-NC-ND, ScienceDirect bot wall; P0-09 log).

Open questions (documented, not resolved):
- Which document a CT acceptance test should cite while no ISO part is published: VDI/VDE 2630-1.3, ASME B89.4.23 and JIS B 7440-11 coexist with different test layouts
  (e.g. B89.4.23: 112 lengths in four planes at two magnifications; ISO DIS: E_Vol, P_Form, P_Size per material class with obstructive bodies and L_p,max).
- How "pre-knowledge" (CAD/PreK qualifiers in the ISO DIS) interacts with CAD-based surface determination in a measurement pipeline.
- How ILC scoring (z, ζ, E_n) behaves for CT when participants' task-specific uncertainties are poorly known; EA-4/21 and Eurachem flag that ζ rises with under-stated uncertainty.
- Whether a CT laboratory without an available PT scheme can rely on small ILCs (≤ 7 participants) under EA-4/21 with an NMI or CMM reference value as assigned value.

Saturation: not saturated (seed pass). Most queries in this pass still returned new relevant items (well over 10 % new);
the national-standards side (JIS, GB/T, ASTM) and the ILC literature are only partly covered.

Terminology (original-language terms included):
- acceptance test / reverification test / interim check (Annahmeprüfung / Bestätigungsprüfung / Zwischenprüfung, Überwachung; 受入検査 / 定期検査);
  maximum permissible error MPE; probing form (dispersion) error P_Form.Sph.D95%.j::CT; probing size error P_Size.Sph.All.j::CT; volumetric length measurement error E_Vol.j::CT
  (空間長さ測定); bidirectional length error E_Bi; material class j (Pl, Al, Fe); obstructive body (Störkörper / obstructing body); maximum penetration length L_p,max(j);
  pre-knowledge qualifiers PreK / CAD; measurement volumes V1/V2 and magnifications M1/M2; structural resolution (Strukturauflösung).
- task-specific measurement uncertainty (aufgabenspezifische Messunsicherheit); test-process suitability (Prüfprozesseignung, g_PP vs G_PP); calibrated workpiece (kalibriertes Werkstück);
  u_cal, u_drift, u_P, u_W, systematic deviation b; simulation-based uncertainty (Bestimmung der Messunsicherheit durch Simulation), basic qualification (Basisqualifizierung)
  of radiographic simulation software (Durchstrahlungssimulation), digital replica (digitale Nachbildung).
- NDT CT performance: spatial resolution (空间分辨力), contrast/density resolution (密度分辨力), MTF, contrast discrimination function CDF, contrast-detail diagram CDD,
  test phantom (测试卡), CT density calibration, qualification (Qualifizierung) of a CT system and of a test procedure.
- PT/ILC: interlaboratory comparison ILC (Ringvergleich, 試験所間比較, 实验室间比对); proficiency testing PT (Eignungsprüfung, 技能試験, 能力验证); EQA; assigned value; SDPA;
  z, z′, ζ (zeta), E_n scores; small ILC (≤ 7 participants); PT participation level and frequency; area of technical competence; EPTIS; JCSS / IAJapan; CMC (校正測定能力).

## L2 topic digests

### Acceptance and reverification tests for CT as a coordinate measuring system
- ISO/DIS 10360-11 [iso-dis-10360-11-preview_iso_2021]: four mandatory characteristics per material class, MPEs as functions of L and L_p, obstructive bodies, PreK/CAD qualifiers,
  annexes on hardware configurations, scan modes, reference standards, optional characteristics, resolution statements, CTE adjustment, test value uncertainty, report template.
- VDI/VDE 2630-1.3 [vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011]: probing error and length measurement error tests, monitoring, material/geometry influence, structural resolution annex.
- ASME B89.4.23 [asme-b89-4-23-xct-performance-evaluation_asme_2020]: sphere-based length, size and form tests, three material classes, obstructing body, test plane layout (via P0-09 paper).
- JIS B 7440-11 [jis-b-7440-11-ct-cms-acceptance_jsa_2024]: content not seen.
- Test position sensitivity: NIST Parts I–III [xct-performance-*]; B89.4.23 configurations (P0-09).
- Test uncertainty and decision rules: ISO 14253-5, ISO/TS 23165 (named in the NITE guidance), ISO DIS Annex G (P0-06 for the general documents).

### Task-specific uncertainty and process suitability for CT measurements
- Experimental (calibrated workpiece): VDI/VDE 2630-2.1 [vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015]; ISO 15530-3 (P0-06).
- Simulation: VDI/VDE 2630-2.2 draft and 2.3 project [vdi-vde-2630-2-2-simulation-software-draft_vdi_2026, vdi-vde-2630-2-3-digital-twin-project_vdi]; ISO/TS 15530-4, JCGM 101 (P0-06).
- Influence factors: VDI/VDE 2630-1.2 [vdi-vde-2630-1-2-influencing-variables_vdi_2018].

### NDT CT system performance, qualification and image quality
- ISO 15708-2/-4 (and -3 in P0-05); EN 16016 (withdrawn); ASTM E1441/E1570/E1672/E1695/E1935/E1814; GB/T 29034/29067–29070, 35386, 35391, 35839;
  comparison article [industrial-ct-standards-comparison_xiao_2023].

### Accreditation, proficiency testing and interlaboratory comparisons
- Requirements: ISO/IEC 17025 7.7.2; ISO/IEC 17043 (providers); ISO 13528 (statistics).
- Accreditation-body policy and guidance: ILAC P9; EA-4/18; EA-4/21 (small ILCs); NITE JCSS JCT20113 (Japan, CMM incl. CT).
- Laboratory-side interpretation and scores: Eurachem PT guide [selection-use-interpretation-pt-schemes_brookman_2021].
- NMI key comparisons (length): CCL-GD-3 [ccl-key-comparison-guidelines-gd3_bipm_2024].
- CT-specific comparisons (blocked, log only): CT Audit 2012; CIA-CT 2012/2013/2014; InteraqCT assemblies; Townsend 2018; Villarraga-Gómez 2026.
