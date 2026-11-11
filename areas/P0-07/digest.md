# P0-07 — CT metrology standards and performance verification — digest

pass-state: language-sweep complete 2026-11-11
progress: language sweep (sa-P0-07-lang, 2026-11-11; zh, ja, de, ru, ko, fr, cs, pl, it, es, pt): 7 new entries, 2 entries updated (JIS previews), 7 exclusions, 0 supplanted, ~8 blocked items logged. Next pass: gap fill.
previous: snowball complete 2026-11-09; snowball pass (sa-P0-07-snowball, interrupted once by a spend limit and resumed): 23 new entries (one series entry of four papers, one citation-only GJB entry, four ASTM designation-only entries), 0 excluded,
0 supplanted; about 20 items blocked (14 log lines); 5 cross-area duplicates logged. Next pass: language sweep (zh, ja, de, ru, ko, fr) and gap fill.
seed pass (complete 2026-11-08): 36 entries, 1 exclusion, 0 supplanted.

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
- CT interlaboratory comparisons (snowball, free texts read): CT Audit preliminary results [first-intercomparison-ct-dimensional_carmignato_2011];
  uniform VDI/VDE 2630-1.3 testing of four CT systems [performance-testing-dimensional-xct-systems_zwanenburg_2022]; Cofrend/LNE ILC with ISO 5725 and z′ analysis
  [xct-comparison-campaign-aluminium_obaton_2023]; metal AM micro-CT round robin [lab-xct-metal-am-round-robin_duplessis_2019].
- AM-specific: ASTM E3166 designation [astm-e3166-nde-metal-am-parts_astm_2020]; ISO/ASTM TR 52905 in P0-10.
- Still blocked: CT Audit (Carmignato 2012), CIA-CT (Angel & De Chiffre 2013/2014), InteraqCT assemblies, Townsend 2018 (AM texture and dimensions),
  Villarraga-Gómez 2026 (performance metrics for CT ILCs): all blocked (PW or bot wall), recorded in log.md only.
  P0-09's Heřmánek 2017 thesis summarises CT Audit, CIA-CT and InteraqCT as reported.

Added in the snowball pass (2026-11-09):
- Standardisation status: ISO 10360-11 formal project (2018–2020) abandoned for lack of agreement, WG 10 work since ~2008 (as reported in
  image-quality-ct-standardisation_obaton_2025); German draft E DIN EN ISO 10360-11:2021-04 cited [acceptance-reverification-ct-simulative-misalignments_wohlgemuth_2022];
  planned EN ISO 15708-5 "Performance evaluation and long-term stability" (ISO/TC 135/SC 5 resolution 10/2023) [sensmonct2-publishable-summary_euramet_2026];
  ISO/ASTM PWI 52971 (AM, dimensional measurements on XCT images); ASTM E3375-23 (cone beam), E3505-25 (detail detection sensitivity), drafts WK84977 (RQIs for CT dimensional
  quality) and WK71550 (CT of AM parts) [astm-e3375-cone-beam-ct-examination_astm_2023, astm-e3505-ct-detail-detection-sensitivity_astm_2025]; 2012 and 2022 status reviews
  [overview-industrial-xct-npl-eng32_sun_2012, xct-measurement-performance_matsuzaki_2022].
- Applying acceptance tests: threshold choice flips VDI/VDE 2617-13 pass/fail [threshold-performance-verification-ct_moroni_2016]; uniform test of four systems, none met own SD_MPE
  [performance-testing-dimensional-xct-systems_zwanenburg_2022]; 66 % vs 85 % test-length rule by simulation [acceptance-reverification-ct-simulative-misalignments_wohlgemuth_2022];
  NIST sensitivity-chart addendum [xct-sensitivity-geometry-errors-nistir8393_muralikrishnan_2021].
- NDT image quality and resolution verification: MTF/CDF/CDD/DDS and disk IQIs [image-quality-ct-standardisation_obaton_2025, sensmonct2-publishable-summary_euramet_2026];
  3D line-pair objects vs JIMA chart [xct-spatial-resolution-verification-objects_zwanenburg_2026]; literature account of the E1695-type method (Russia) [xct-information-value-metallic-products_krupnina_2023].
- CT interlaboratory comparisons (free texts): CT Audit preliminary [first-intercomparison-ct-dimensional_carmignato_2011]; Cofrend/LNE ILC with ISO 5725 and z′ [xct-comparison-campaign-aluminium_obaton_2023];
  metal AM micro-CT round robin [lab-xct-metal-am-round-robin_duplessis_2019] and its coupon protocols [microct-am-qc-standard-methods-series_duplessis_2018].
- Accreditation and PT: ILAC G27 (measurements inside inspection, 17020 vs 17025) [measurements-inspection-process-ilac-g27_ilac_2019]; IAJapan URP33 (PT/ILC participation,
  4-year minimum, preference order a–d) [pt-ilc-participation-policy-urp33_iajapan_2026]; Eurachem leaflet on ILCs other than PT [ilcs-other-than-pt-leaflet_eurachem_2024];
  China: CT laboratory accreditation under CNAS-CL01, no 17043-accredited CT PT provider (~2021) [industrial-ct-laboratory-accreditation-cnas_ni_2021]; GJB 5311/5312 [gjb-industrial-ct-standards_gjb_2004];
  ISO/TS 15530-3 applied to an NDT CT system [industrial-ct-dimensional-uncertainty-evaluation_li_2021].
- AM-specific: ASTM E3166 (designation) [astm-e3166-nde-metal-am-parts_astm_2020]; ISO/ASTM TR 52905 is in P0-10; other ISO/ASTM AM designations noted in sources.md.
- Still blocked (log.md): CT Audit CIRP 2012; CIA-CT and InteraqCT reports; Stolfi & De Chiffre 2018; Townsend 2017/2018; Villarraga-Gómez 2026; Thompson 2021 (MPE);
  Ferrucci & Ametova 2021 (traceability roadmap); Ewert et al. 2025 (SensMonCT, CC BY, NDT.net copy); Obaton et al. iCT 2020/2022; Wilbig et al. 2025; du Plessis 2018 and 2019 (image quality);
  Pierobon 2012 thesis (RW); IUPAC 2006 harmonised protocol.


Added in the language sweep (2026-11-11):
- JIS B 7440-11:2024 preview read: an independent Japanese standard that uses the withdrawn ISO/DIS 10360-11 as reference; characteristics probing form error (100 % and 95 %),
  probing size error, volumetric length measurement error; clauses on acceptance, reverification and interim check (中間点検); Annex A test standards for length error [jis-b-7440-11-ct-cms-acceptance_jsa_2024].
  JIS B 7442:2013 classifies CT terms into seven numbered groups [jis-b-7442-industrial-xct-vocabulary_jsa_2013].
- Pre-DIS ISO 10360-11 draft content as reported in Polish (stationary "in-image" St vs translational "on-image" Tr modes, E_Bi/E_Uni, P_Form.Sph.1x25, G_S/G_F/G_G, 7 directions × 5 lengths × 3 repeats,
  longest ≥ 66 % of the diagonal, CTE rule for the reference standard) [ct-accuracy-verification-methods_ratajczyk_2016]; VDI/VDE 2630-1.3 E, GS, GF, GG applied with in-house gauges [ct-accuracy-test-gauges_kowaluk_2015].
- China: GB/T 41123.1–.3-2021 and GB/T 12604.12-2021 (adoptions of the 2017 ISO 15708 parts), GB/T 26593-2011 (instrument performance test), GB/T 37158/37122-2018 (maximum detectable steel thickness)
  [gb-t-ct-standards-iso-adoptions-supplement_sac_2021]; line-pair vs disc (edge MTF) spatial-resolution tests on three systems [ct-spatial-resolution-two-methods_guo_2015];
  GUM budget for defect size with resolution figures as contributors [ct-defect-size-uncertainty_song_2023]; a municipal institute's calibration-method study noting no calibration specification exists
  (abstract only) [industrial-ct-dimensional-calibration-method_zhan_2024]. Still no JJF (national or local) calibration specification for dimensional CT.
- Laboratory "instrument uncertainty" calibration of a micro-CT with three ball bars and ČSN ISO 5725 bias/precision, Czech terminology [xray-microtomography-metrology-comparison_budis_2013].
- No national CT standard or accreditation document found for Russia (GOST R), Korea (KS beyond ISO 15708 adoptions), France (beyond NF EN ISO 15708), Germany (DAkkS/DKD), Spain (ENAC), Brazil (Inmetro);
  no national CT ILC found in zh, ja, ru, ko, cs, pl, es or pt.
- Blocked or excluded in this pass (log.md, excluded.md): Abe et al. 2013 (JSNDI journal, Japanese CT accuracy guideline, PW); Takatsuji et al. 2015 (SICE, PDF robots-disallowed);
  Wohlgemuth 2022 dissertation (FAU repository names AI crawlers in robots.txt); Porto MSc dissertation (repository disallows anthropic-ai); Ragazzo 2013 (Polimi, reserved); Kowaluk et al. 2013 (BazTech captcha);
  CTU theses (personal-use rights); VUT 2020 thesis and euspen AM21117 (§ 4.3 commercial-product internals).

Gaps (for the gap-fill pass):
- Most primary CT ILC reports remain blocked (list above); only conference/precursor or later ILCs were read.
- JIS B 7440-11: only the preview is readable (contents and scope); MPE forms, material classes and test layout unknown; relation to the DIS stated as 'reference' only.
- ISO 10360-11 committee drafts before the 2021 DIS are known only through a Polish summary (Ratajczyk 2016).
- ASTM scopes not recorded (AI-use notice); E1695/E3505 known only through literature (Obaton 2025, Krupnina 2023, SensMonCT II).
- Chinese: 付康 2018 and 苏宇航 2016 still unread; HB 20118 not checked; no JJF for dimensional CT; wsjc.mat-test.com intermittently unreachable (2021 accreditation-series papers not read).
- No public document found for: Global ACI-TECH-1-008 (successor of ILAC P9), DAkkS or DKD guidance specific to CT, UKAS/NPL CT good practice guide, Korean KS CT standards beyond ISO 15708 adoptions, GOST R CT standards, COFREND CT guide, ENAC or Inmetro CT documents.
- ISO 10360-13:2021 (optical CMS) and ISO 19232/ISO 17636 (radiography IQIs) cited by included sources, not recorded here.
- Literature on standardisation itself: Bartscher et al. 2014, Shakarji et al. 2020, Takatsuji et al. 2014, Lettenbauer 2007 (all closed or bot-walled).

Open questions (documented, not resolved):
- Which document a CT acceptance test should cite while no ISO part is published: VDI/VDE 2630-1.3, ASME B89.4.23 and JIS B 7440-11 coexist with different test layouts
  (e.g. B89.4.23: 112 lengths in four planes at two magnifications; ISO DIS: E_Vol, P_Form, P_Size per material class with obstructive bodies and L_p,max).
- How "pre-knowledge" (CAD/PreK qualifiers in the ISO DIS) interacts with CAD-based surface determination in a measurement pipeline.
- How ILC scoring (z, ζ, E_n) behaves for CT when participants' task-specific uncertainties are poorly known; EA-4/21 and Eurachem flag that ζ rises with under-stated uncertainty.
- Whether an MPE linear in length remains valid up to 85 % of the volume diagonal (Wohlgemuth 2022 says 66 % suffices with form error; Zwanenburg 2022 suggests voxel-size-dependent MPEs).
- How operator choices (threshold, fit method, filtering, protocol) are separated from system performance in acceptance tests and ILCs (Moroni 2016, Obaton 2023, du Plessis 2019).
- Whether a CT laboratory without an available PT scheme can rely on small ILCs (≤ 7 participants) under EA-4/21 with an NMI or CMM reference value as assigned value.

Saturation (after the language sweep): close to saturated for national-language sources. In the last ten distinct queries (ru ×3, ko ×2, fr ×2, es, it, pt, ja J-STAGE) one gave a new relevant item (~10 % new);
remaining new material is mostly blocked (JSNDI journal, Japanese SICE PDF, Padova/UFSC theses, BazTech) or belongs to P0-09 (artefacts) and Phase 1 (geometry-error algorithms).
Snowball-pass note: ~35 % new in the last ten snowball steps, mainly national sources and 2025–2026 standardisation work.
Seed-pass note: Most queries in this pass still returned new relevant items (well over 10 % new);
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
- Image quality: detail detection sensitivity DDS / DDS_limit, disk IQI, representative quality indicator RQI, physiological factor c, JIMA chart, line-pair object;
  информативность РКТ (information value), ФПМ (MTF); 構造分解能 (structural resolution), コントラスト分解能/濃度分解能, 透過能力 (penetration ability); 最大可检测钢厚度, 哑铃球.
- Accreditation: 实验室认可 (zh, CNAS-CL01), 核查 (intermediate check), 参加の正当性評価 (justification of participation), 代替アプローチ (alternative approach), 処置基準 (action criteria);
  inspection body (ISO/IEC 17020), bridging clauses; method performance study, material certification study, split-sample ILC.
- Language-sweep terms: 中間点検 (interim check); 空間長さ測定誤差 (volumetric length measurement error); プロービング形状誤差 / 寸法誤差; 日本独自に制定 (established independently in Japan);
  CT性能関連用語 / 線源系 / 検出系 / 走査系 / 再構成系 / 表示解析系 / アーチファクト系 (JIS B 7442 term groups);
  圆盘法 (disc/edge MTF method), 线对卡法 (line-pair gauge method), 调制度, 塞规片, 最大可检测钢厚度, 尺寸测量型工业CT, 校准规范 (calibration specification, JJF), 缺欠 (imperfection);
  błąd pomiaru długości E, błąd próbkowania (probing error), parametry wymiarowo-materiałowe GS/GF/GG, pomiar „w obrazie” (St) / „na obrazie” (Tr), wzorzec kulowy, stopniowy stożek cylindryczny;
  přístrojová nejistota (instrument uncertainty), strannost (bias), etalon / pracovní etalon, TNI 01 0115, přejímací a periodické zkoušky (acceptance and periodic tests);
  метрологическое обеспечение (metrological assurance), информативность РКТ; verifica delle prestazioni (it); verificación de prestaciones (es); verificação de desempenho (pt); comparaison interlaboratoires (fr).
- PT/ILC: interlaboratory comparison ILC (Ringvergleich, 試験所間比較, 实验室间比对, porównanie międzylaboratoryjne, mezilaboratorní porovnání); proficiency testing PT (Eignungsprüfung, 技能試験, 能力验证); EQA; assigned value; SDPA;
  z, z′, ζ (zeta), E_n scores; small ILC (≤ 7 participants); PT participation level and frequency; area of technical competence; EPTIS; JCSS / IAJapan; CMC (校正測定能力).

## L2 topic digests

### Acceptance and reverification tests for CT as a coordinate measuring system
- ISO/DIS 10360-11 [iso-dis-10360-11-preview_iso_2021]: four mandatory characteristics per material class, MPEs as functions of L and L_p, obstructive bodies, PreK/CAD qualifiers,
  annexes on hardware configurations, scan modes, reference standards, optional characteristics, resolution statements, CTE adjustment, test value uncertainty, report template.
- VDI/VDE 2630-1.3 [vdi-vde-2630-1-3-iso10360-ct-sensors_vdi_2011]: probing error and length measurement error tests, monitoring, material/geometry influence, structural resolution annex.
- ASME B89.4.23 [asme-b89-4-23-xct-performance-evaluation_asme_2020]: sphere-based length, size and form tests, three material classes, obstructing body, test plane layout (via P0-09 paper).
- JIS B 7440-11 [jis-b-7440-11-ct-cms-acceptance_jsa_2024]: independent JIS based on the ISO DIS; 100 % and 95 % probing form errors, probing size error, volumetric length error; interim check; Annex A test standards (preview only).
- Pre-DIS ISO draft (St/Tr modes, 210 length measurements) as reported [ct-accuracy-verification-methods_ratajczyk_2016]; VDI/VDE 2630-1.3 parameters applied [ct-accuracy-test-gauges_kowaluk_2015].
- Test position sensitivity: NIST Parts I–III [xct-performance-*]; B89.4.23 configurations (P0-09).
- Test uncertainty and decision rules: ISO 14253-5, ISO/TS 23165 (named in the NITE guidance), ISO DIS Annex G (P0-06 for the general documents).

### Task-specific uncertainty and process suitability for CT measurements
- Experimental (calibrated workpiece): VDI/VDE 2630-2.1 [vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015]; ISO 15530-3 (P0-06).
- Simulation: VDI/VDE 2630-2.2 draft and 2.3 project [vdi-vde-2630-2-2-simulation-software-draft_vdi_2026, vdi-vde-2630-2-3-digital-twin-project_vdi]; ISO/TS 15530-4, JCGM 101 (P0-06).
- Influence factors: VDI/VDE 2630-1.2 [vdi-vde-2630-1-2-influencing-variables_vdi_2018].
- National-language budgets: defect size (GUM, JJF 1059.1) [ct-defect-size-uncertainty_song_2023]; instrument uncertainty vs pixel size (ČSN ISO 5725) [xray-microtomography-metrology-comparison_budis_2013];
  calibration-method study (abstract) [industrial-ct-dimensional-calibration-method_zhan_2024]; ISO/TS 15530-3 applied to NDT CT [industrial-ct-dimensional-uncertainty-evaluation_li_2021].

### NDT CT system performance, qualification and image quality
- ISO 15708-2/-4 (and -3 in P0-05); EN 16016 (withdrawn); ASTM E1441/E1570/E1672/E1695/E1935/E1814; GB/T 29034/29067–29070, 35386, 35391, 35839;
  GB/T 41123.1–.3, 12604.12, 26593, 37158, 37122 [gb-t-ct-standards-iso-adoptions-supplement_sac_2021]; line-pair vs disc resolution tests [ct-spatial-resolution-two-methods_guo_2015];
  comparison article [industrial-ct-standards-comparison_xiao_2023].

### Accreditation, proficiency testing and interlaboratory comparisons
- Requirements: ISO/IEC 17025 7.7.2; ISO/IEC 17043 (providers); ISO 13528 (statistics).
- Accreditation-body policy and guidance: ILAC P9; EA-4/18; EA-4/21 (small ILCs); NITE JCSS JCT20113 (Japan, CMM incl. CT).
- Laboratory-side interpretation and scores: Eurachem PT guide [selection-use-interpretation-pt-schemes_brookman_2021].
- NMI key comparisons (length): CCL-GD-3 [ccl-key-comparison-guidelines-gd3_bipm_2024].
- CT-specific comparisons (blocked, log only): CT Audit 2012; CIA-CT 2012/2013/2014; InteraqCT assemblies; Townsend 2018; Villarraga-Gómez 2026.
