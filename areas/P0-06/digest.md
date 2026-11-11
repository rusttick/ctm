# P0-06 — Metrology fundamentals: uncertainty, traceability, decision rules — digest

pass-state: language sweep complete 2026-11-10
progress: language sweep finished: 31 new entries (zh 4, ja 6, ru 4, ko 1, fr 4, de 2, it 1, pl 2, cs 3, es 1, pt 3; 105 entries in total incl. series entries), 2 update lines (ILAC G8 → Global ACI-TECH-1-002; ILAC G17 → Global ACI-TECH-1-003), 4 grey exclusions (3 lines), 0 supplanted, 7 blocked items logged; next pass: gap fill.
(snowball pass complete 2026-11-09: finished with 33 new entries (74 in total, some are series entries), 0 new exclusions, 1 supplanted, 13 PW and 10 BW items logged; next pass: language sweep, then gap fill.)
(seed pass finished 2026-11-08 with 41 entries, 2 exclusions, 17 PW and 4 BW items.)

## L3 area overview

Scope: general metrology frameworks that every measurement result of the pipeline has to satisfy:
the vocabulary, evaluating and propagating uncertainty, measurement models, traceability to the SI,
measurement-system / measurement-process capability, decision rules for conformity, and evaluation of comparison data.
CT-specific standards belong to P0-07; uncertainty algorithms in depth belong to P1-17; digital certificates to P0-12.

Topics and coverage after the seed and snowball passes:
- Vocabulary: VIM3 (JCGM 200:2012) read; VIM4 second committee draft (2023) read — adds nominal properties / "examination" and ordinal, ratio and interval quantities; not yet published.
  German basic terms: DIN 1319-1/-2 (PW).
- GUM suite (JCGM WG1), all read (see seed); the BIPM publication list shows no further published parts. Tutorials: NIST TN 1297 and TN 1900; IUPAC brief guide 2024 (classical and Bayesian).
- Interpretation of intervals: coverage vs confidence / credible / tolerance intervals and the meaning of GUM-S1 Monte Carlo intervals (Stoudt et al. 2021).
- Accreditation and laboratory guidance (free): ILAC G8, G17, P10, P14; EA-4/02; UKAS M3003; Eurachem/CITAC; DKD-L 13-1 (budgets, German), DKD-L 13-2 (validating budgets),
  DKD-L 13-3 (rounding), DKD-E 13-1 (quantisation contribution); DKD-R 4-5 (17025 for CMMs incl. CT, with uncertainty routes, intermediate checks, report content).
- Task-specific (dimensional) uncertainty: ISO 14253-2, ISO 15530 series, ASME B89.7 (PW, seed); VDI/VDE 2617 Blatt 7 (simulation; revision project to add E_n evaluation and DCC output),
  Blatt 8 (test process suitability), Blatt 11 (analytical budgets based on DIN 1319-4) (all PW, previews read); virtual CMM (Hu 2012 paper and 2010 thesis);
  experimental DoE approach for complex surfaces (Vrba 2015); GPS-based task-oriented model (Cheng 2018, abstract only); point-cloud statistical model (Senin 2021, BW).
- Simulation / virtual experiments: ISO/TS 15530-4 (PW), Wübbeler 2022 (BW), Hughes et al. 2025 (JCGM 101 compliance extended to non-linear models, read); further cluster blocked (MDPI/IOP).
- Instrument verification and test uncertainty: ISO 14253-5 (seed), ISO/TS 23165 (CMM test uncertainty, PW), ISO 14978 (metrological characteristics and MPE functions, PW), OIML G 19 (MPE, MPU, TUR, C_m, read).
- Decision rules and conformity: JCGM 106, ISO 14253-1, ISO/TR 14253-6, ILAC G8, Eurachem/CITAC, ASME B89.7.3.1 (seed); ISO 14253-3 (agreeing uncertainty statements) and ISO/TS 14253-4 (rationale of default rules) (PW);
  EUROLAB TR 1/2017 (Gaussian closed-form rules, read); OIML G 19 (legal metrology, read); Forbes 2006 (cost-optimised, PW);
  multi-characteristic total risk (IUPAC/CITAC guide 2020, read) — the only source found that treats conformity of an item with many characteristics jointly.
- Measurement system / process capability: AIAG MSA, VDA 5, ISO 22514-7 (seed); VDI/VDE 2617 Blatt 8 (CMM test process suitability); ISO 22514-1/-2/-4 (process capability indices, PW). ISO 10012:2026 is recorded in P0-05 (cross-reference).
- Traceability: ILAC P10, metre MeP, EMUE (seed); DKD-R 4-5 clause 3.4 (CMM traceability routes).
- Comparison data (statistics side; practice in P0-07/P0-09): CIPM MRA-G-11 v1.2 (KCRV, DoE, reporting); task-group rationale (dark uncertainty, leave-one-out DoEs, model choice after data);
  NIST decision tree (Cochran's Q, DerSimonian–Laird, weighted median, Bayesian hierarchical models); Chunovkina 2013 (inconsistent data); Cox 2002 (PW) and Cox 2007 (BW).
- Bayesian methods: Pendrill 2014, GUM-6 and GUM-5 examples (seed); Papananias 2019 (Bayesian regression for part quality); IUPAC/CITAC multicomponent risk; NIST decision tree; IUPAC brief guide.
- Quantisation and discretisation: DKD-E 13-1 (quantisation of indications); EMUE pixel/voxel example and GUM-5 example 11 (seed).
- Economics of measurement: Forbes 2006 (PW); Dietlmaier 2012 thesis on the monetary benefit of a measurement result (BW, manual download).

Additions from the language sweep (2026-11-10):
- National adaptations of ILAC G8 decision-rule guidance: China CNAS-GL015:2022 (+ CNAS-TRL-010:2019 worked JCGM 106 statistics, C_m-based rules, "accuracy method"), Korea KOLAS-G-002, Italy ACCREDIA DT-10-DT (worked tables incl. ISO 14253-1 default k_w),
  Russia MI 3682-2024 (VNIIM/UNIIM; OIML G 19 + ILAC G8 for calibration, inverse problem: assign an accuracy limit from a required conformance probability), Germany planned DKD-L 13-4 (slides), translations pl/de/cs/es.
  ILAC G8 was reissued unchanged as Global ACI-TECH-1-002 (G) on 2026-06-26 (ILAC role transferred to Global ACI); ILAC G17 → Global ACI-TECH-1-003 (G).
- National uncertainty guides: Japan JCG200 (EA-4/02 translation + additions), JAB RL340 (when testing needs an uncertainty: quantitative vs ordinal vs nominal results), France COFRAC LAB GTA 18 (dimensional calibration: budgets, traceability, reports, ISO 14253-1 zones vs FD X07-022 risk reporting).
- National GUM/VIM adoptions (catalogue or official translations): GB/T 27418/27419 + JJF 1059.1/.2 + JJF 1001 (zh, with plans to adopt GUM-1, GUM-6, S2 and an NDT uncertainty guide); GOST 34100.x + RMG 29 (ru); JIS Z 8103 / TS Z 0033 (withdrawn) / JIS Z 8404 (ja);
  NF ENV 13005 and FD X07-022/-023/-039 (fr); CEM Spanish VIM/GUM/S1/JCGM 106 (es); Inmetro/IPQ Portuguese GUM/S1/VIM (pt); TNI 01 4109-3 (cs, cited); GPS chain GB/T 18779.x, GB/T 24635.x, JIS B 0641-1.
- Reporting limits: the Czech accreditation body forbids an overall conformity statement derived from a set of partial conformities (application-iso-17025-mpa-10-01_cia_2023) — relevant to FAI reports with many characteristics; computed (simulation) results must be checked against tests and marked.
- Task-specific CMM uncertainty, non-English: JSPE form-deviation autocorrelation model (Takamasu 2003), artefact calibration → parameter covariance → measurement uncertainty (Takamasu 2003/2005), French "equivalent defects" + permutation thesis (Hennebelle 2007),
  point-cloud parameter uncertainty (Jalid 2009), Czech nano-CMM substitution vs MCM (Brlica 2017), Brazilian 21-error volumetric model (Camargo 2000).
- Bayesian: bounded-measurand coverage intervals with four priors incl. TSP (Stepanov & Chunovkina 2024, CC BY); Weise & Wöger Bayesian theory (1992/1993, PW).
- Software as part of the uncertainty problem: model validation → propagation → reference-data testing (Slaev & Chunovkina 2009 book).
- Detection rather than measurement uncertainty for NDT indications: POD/PFI/ROC review (Grześkowiak 2024, pl; shared with P1-14).
- Decision rules combined with data reconciliation of redundant measurements (Matos 2023, pt thesis).

Gaps (for gap fill; language-sweep gaps updated 2026-11-10):
- Theses: after the language sweep three doctoral theses are held (virtual CMM, Brunel; Hennebelle 2007, ENSAM; Matos 2023, PUC-Rio) plus msc theses (Camargo 2000, Brlica 2017); German theses (FAU, PTB-affiliated) found but the FAU repository now serves script-only pages; Bayesian-metrology theses not found by OpenAlex dissertation search.
- Blocked high-value items: Cox 2007 largest consistent subset; Forbes 2013 form-assessment uncertainty; Senin 2021 point-cloud model; virtual-experiment cluster (MDPI/IOP); Dark uncertainty (Thompson & Ellison 2011).
- Not yet recorded: ISO/IEC Guide 98-x and 99 as ISO editions of GUM/VIM; ISO 3534-1/-2 (statistics vocabulary; Slovak portal has 2008/2009 editions); ISO/TS 17865 (cited by DKD-R 4-5; not found on the Slovak portal);
  ISO 22514 parts 3, 5, 6, 8; DAkkS-DKD-5 / 71 SD 0 025 (certificate wording); NIST Uncertainty Machine paper (closed); NPL BPG 6.
- Uncertainty and traceability for machine-learning measurement stages: one 2026 review found (PW); no open source yet.
- Language sweep done (2026-11-10). Remaining non-English gaps: texts of JJF 1059.1/.2 and JJF 1094 (jjg.spc.org.cn unreachable), RB/T 197-2015 (Chinese reporting of conformity), JIS texts (JSA webdesk maintenance), DKD-L 13-4 final text,
  COOMET R/GM/14 (KC data evaluation), Chinese NDT uncertainty guide (plan 20255792-T-469, draft), Grześkowiak part 2 (17025 practice for NDT), Korean KOLAS-G-001:2024 text, JJF 1064 (CMM calibration spec; not searched in this pass).
- Blocked theses with task-specific / multi-sensor uncertainty: Schmidt 2023 (RWTH, BW), UPCT CMM-verification thesis (BW), UFSC CMM uncertainty theses (BW); Sładek monograph (robots AI reservation).
- Successor documents to check: Global ACI-TECH-1-003 (G) (ex ILAC G17); other ILAC P-/G-documents renamed under Global ACI (P10, P14 in this area).

Open questions (documented, not resolved):
- How JCGM 106 (probabilistic, prior-based) and ISO 14253-1 (default rule with uncertainty burden on the prover) relate in a given contract; ISO/TR 14253-6, ISO/TS 14253-4 and ILAC G8 describe alternatives.
- How per-characteristic decisions combine for a first article with hundreds of characteristics: the IUPAC/CITAC guide shows total risk grows with the number of characteristics; no dimensional (GPS) source on this was found.
- How measurement-process capability ratios (VDA 5, VDI/VDE 2617-8, ISO 22514-7, MSA) map onto expanded uncertainty from a GUM budget for complex geometric characteristics.
- When a virtual experiment can stand in for a GUM evaluation: Wübbeler 2022 (linear) and Hughes 2025 (a class of non-linear models) state conditions.
- How a GUM-S1 coverage interval should be read (Stoudt 2021: a proportion of the output distribution, not a confidence interval for a parameter).
- How traceability is carried when an upstream result is only a conformity statement (EMUE D2-5).

Saturation (after the language sweep): not saturated overall, but national guidance is close to saturation. Evidence (last ten steps of the language sweep, new relevant items / step):
COOMET R/GM/14 search (0 of 9), German total-risk search (0 of 9), DKD guideline search (1 of 9), Russian KC/Chunovkina search (1 of 9), Inmetro GUM/VIM (1 of 9), BDTD three queries (2 of 152), Spanish thesis search (0 usable of 9; 1 blocked),
UFSC (0; blocked), CEM translations (1 of 10), Czech theses (1 of 9). About 7 new relevant items in roughly 230 hits (~3 % of hits, ~0.7 per step); most new items are national restatements of documents already held.
Earlier (snowball) evidence: 15–20 % new; gap-fill topics (multi-characteristic total risk, ML-measurement traceability, virtual-experiment cluster) remain open.

Terminology (with original-language terms collected so far):
- measurand; measurement model; Type A / Type B evaluation; law of propagation of uncertainty (LPU); GUM uncertainty framework (GUF);
  propagation of distributions; Monte Carlo method (MCM); coverage interval / region; coverage factor k; effective degrees of freedom; virtual experiment; forward model.
- definitional uncertainty; target uncertainty; metrological traceability; traceability chain; CMC (calibration and measurement capability); best existing device.
- tolerance interval / limit; acceptance interval / limit (acceptance zone); guard band (w, g); simple acceptance ("shared risk");
  guarded acceptance / rejection; specific vs global risk; particular vs total risk; consumer's / producer's risk; conformance probability; C_m; TUR; MPE; MPU.
- PUMA (ISO 14253-2); task-specific uncertainty; substitution measurement (calibrated workpiece); virtual CMM (VCMM); test uncertainty / test value uncertainty.
- C_MS, C_MP, Q_MS, Q_MP (ISO 22514-7, VDA 5); %GRR, ndc (MSA); Cp, Cpk, Pp, Ppk (ISO 22514-2/-4).
- KCRV; degree of equivalence (DoE); graph of equivalence; Cochran's Q / chi-squared consistency; largest consistent subset; dark uncertainty; random-effects model; leave-one-out DoE; E_n.
- VIM4 draft: nominal property; examination; examinand; ordinal / ratio / interval quantity.
- de: Messunsicherheit; Messunsicherheitsbilanz; Einflussgröße; Empfindlichkeitskoeffizient; Prüfprozesseignung; Messsystemanalyse; Messprozesseignung; Rückführung / Rückführbarkeit;
  Entscheidungsregel; Messabweichung (error of measurement); Grenzwert der Längenmessabweichung (MPE); Überdeckungswahrscheinlichkeit; Zwischenprüfung (intermediate check); Kalibrierschein; Quantisierung.
- fr: incertitude de mesure; Vocabulaire international de métrologie; mise en pratique; traçabilité métrologique; règle de décision.
- cs: nejistota měření; kalibrační a měřicí schopnost (CMC); rozhodovací pravidlo; výrok o shodě (statement of conformity) vs prohlášení o shodě (product declaration); mez přijetí; ochranné pásmo (guard band); jednoduché přijetí; celková shoda / dílčí shody (overall / partial conformity); substituční metoda.
- ru: ключевые сличения (key comparisons), опорное значение (reference value); неопределенность измерений; целевая неопределенность; правило принятия решения; вероятность соответствия; защитная полоса (guard band); приемочная граница; правило простого принятия; интервал охвата; коэффициент охвата; аттестация ПО (software validation); ГСИ.
- zh: 测量不确定度; 判定规则; 符合性声明; 容许限/规范限; 接受限; 保护带; 简单接受 (风险共担); 特定风险 / 全局风险; 合格概率; 测量能力指数 C_m; 准确度法; 检定 (legal verification); 修改采用 / 等同采用 (modified / identical adoption).
- ja: 測定不確かさ (JIS Q 17025 wording) / 測定の不確かさ; 不確かさのバジェット; 包含係数; 校正測定能力; 適合性の表明; 判定ルール; 定量結果 / 半定量結果 / 定性結果; 形体計測; タスク固有の不確かさ; アーティファクト校正; 計測用語 (JIS Z 8103).
- ko: 측정불확도; 의사결정 규칙; 적합성 진술; 허용한계; 채택한계; 보호대역; 단순채택 (공유 리스크); 특정 리스크 / 글로벌 리스크; 시험 불확도비.
- fr (added): zone de conformité / zone d'incertitude / zone de non-conformité; erreur maximale tolérée (EMT); bilan d'incertitude; raccordement; défauts équivalents; méthode de permutation (multiretournement).
- it: dichiarazione di conformità; regola decisionale; accettazione semplice; banda di guardia; probabilità di conformità; rischio di falsa accettazione (PFA); indice di capacità di misura.
- pl: zasada podejmowania decyzji; stwierdzenie zgodności; granica akceptacji; pasmo ochronne; prosta akceptacja; ryzyko specyficzne / ogólne; niepewność wykrywania (detection uncertainty); prawdopodobieństwo wykrycia (POD).
- es: incertidumbre de medida; regla de decisión; límite de aceptación; zona de seguridad (guard band, JCGM 106 es); riesgo del consumidor / del fabricante; índice de capacidad de medición; trazabilidad metrológica.
- pt: incerteza-padrão; incerteza expandida; fator de abrangência; probabilidade de abrangência; bandas de guarda; limite de aceitação; reconciliação de dados; máquina de medir a três coordenadas; erro volumétrico.
- de (added): Entscheidungsregel; Konformitätsaussage; Schutzabstand g = h·U; Messfähigkeitsindex; Prüfunsicherheitsverhältnis (TUR); Prüfwertunsicherheit (ISO 14253-5 test value uncertainty).

## L2 topic digests

### Vocabulary and conceptual base
- VIM3: vim3-vocabulary-metrology_jcgm_2012. Introduction to the GUM suite: gum-part1-introduction_jcgm_2023.

### Uncertainty evaluation frameworks
- LPU / "legacy GUM": gum-jcgm100_jcgm_2008, nonlinearity amendment gum-amendment1-nonlinearity_jcgm_2026.
- Monte Carlo propagation of distributions: gum-supplement1-monte-carlo_jcgm_2008; multivariate and implicit models: gum-supplement2-multivariate_jcgm_2011.
- Building measurement models (multi-stage, model uncertainty, statistical/Bayesian models): gum-part6-measurement-models_jcgm_2020.
- Measurement equations vs observation equations, bottom-up vs top-down: simple-guide-uncertainty-nist_possolo_2015; guidelines-expressing-uncertainty-nist_taylor_1994.
- Laboratory implementation guides: uncertainty-measurement-calibration_ea_2022, expression-uncertainty-confidence-m3003_ukas_2024,
  policy-uncertainty-calibration_ilac_2020 (CMC), measurement-uncertainty-testing_ilac_2021 (testing).
- Top-down (validation, precision, interlaboratory data): quantifying-uncertainty-analytical-measurement_ellison_2012,
  iso-5725-accuracy-trueness-precision_iso, iso-21748-reproducibility-uncertainty_iso_2017.
- Worked examples: gum-part5-examples_jcgm_2026 (incl. gauge blocks, second-order effects, LSQ vs Bayes), EMUE records on Zenodo.
- Simulation-based / virtual experiments: iso-ts-15530-4-simulation_iso_2008, gum-compliant-virtual-experiments_wubbeler_2022.
- Bayesian: gum-part6 (§ 11.8), GUM-5 example 9, pixel-voxel-uncertainty-emue_caebergs_2021 (Bayesian inversion), uncertainty-decision-making-conformity_pendrill_2014;
  further reviews blocked (see log).

### Dimensional (GPS) uncertainty and task-specific uncertainty
- GPS uncertainty management: iso-14253-2-gps-uncertainty-puma_iso_2011; ASME: asme-b89-7-3-2-dimensional-uncertainty_asme_2007, asme-b89-7-series-other_asme.
- CMM task-specific uncertainty: iso-ts-15530-1-cmm-uncertainty-overview_iso_2013 (framework), iso-ts-15530-2-multiple-orientations_iso_2026 (orientations + simple standards),
  iso-15530-3-calibrated-workpieces_iso_2011 (calibrated workpiece / substitution), iso-ts-15530-4-simulation_iso_2008 (simulation),
  task-specific-uncertainty-coordinate-measurement_wilhelm_2001 (review, PW).
- Test uncertainty for instrument verification: iso-14253-5-uncertainty-verification-testing_iso_2015.

### Image and voxel discretisation
- pixel-voxel-uncertainty-emue_caebergs_2021; gum-part5-examples_jcgm_2026 (example 11).

### Decision rules and conformity assessment
- Probabilistic framework: uncertainty-conformity-assessment_jcgm_2012.
- GPS rules: iso-14253-1-decision-rules_iso_2017, iso-tr-14253-6-generalised-decision-rules_iso_2012; ASME: asme-b89-7-3-1-decision-rules_asme_2001.
- Accreditation practice: decision-rules-statements-conformity_ilac_2019, uncertainty-compliance-assessment_williams_2021, annex F of EA-4/02, appendix M of M3003.
- Review incl. cost-optimised uncertainty and categorical outcomes: uncertainty-decision-making-conformity_pendrill_2014.

### Measurement system and process capability
- msa-reference-manual_aiag_2010 (%GRR, ndc), vda5-measurement-test-processes_vda_2021 (uncertainty-based capability, risk classes),
  iso-22514-7-capability-measurement-processes_iso_2026 (C_MS, C_MP, Q_MS, Q_MP).

### Traceability
- Policy: policy-metrological-traceability_ilac_2020; definitions: VIM3 2.41.
- Top of the length chain: mise-en-pratique-metre_bipm_2026; US dimensional traceability: B89.7.5 (in asme-b89-7-series-other_asme).
- Traceability via conformity statements: traceability-from-conformity-emue_greenwood_2021.

### Additions from the snowball pass (2026-11-09)
- Laboratory guides (DKD, German calibration service): praxisgerechte-messunsicherheit-dkd-l-13-1_dkd_2012, validation-uncertainty-budgets-dkd-l-13-2_dkd_2020,
  rounding-results-uncertainties-dkd-l-13-3_dkd_2021, uncertainty-quantisation-dkd-e-13-1_dkd_2020; CMM application incl. CT: cmm-application-guideline-dkd-r-4-5_dkd_2023.
- Task-specific CMM uncertainty, German guidelines: simulation vdi-vde-2617-7-cmm-uncertainty-simulation_vdi_2008; budgets vdi-vde-2617-11-cmm-uncertainty-budgets_vdi_2011 (on din-1319-series_din);
  suitability vdi-vde-2617-8-test-process-suitability-cmm_vdi_2018. Literature: virtual-cmm-design-testing_hu_2012, virtual-cmm-advanced_hu_2010, uncertainty-complex-surfaces-cmm_vrba_2015,
  task-oriented-uncertainty-cmm-gps_cheng_2018, statistical-point-cloud-uncertainty_senin_2021.
- Virtual experiments: gum-compliant-virtual-experiments_wubbeler_2022 (linear), jcgm101-compliant-virtual-experiments_hughes_2025 (non-linear class).
- Test uncertainty and equipment characteristics: iso-ts-23165-cmm-test-uncertainty_iso_2006, iso-14978-gps-measuring-equipment_iso_2018, measurement-uncertainty-conformity-legal-metrology_oiml_2017 (MPU, TUR, C_m).
- Decision rules: closed-form Gaussian rules decision-rules-conformity-eurolab-tr1_eurolab_2017; agreements iso-14253-3-agreement-uncertainty-statements_iso_2011;
  rationale iso-ts-14253-4-functional-specification-limits_iso_2010; cost optimisation optimized-conformance-assessment_forbes_2006; legal metrology measurement-uncertainty-conformity-legal-metrology_oiml_2017;
  many characteristics / total risk false-decision-risks-multicomponent-iupac-citac_kuselman_2020.
- Capability: iso-22514-capability-series-other-parts_iso (Cp/Cpk family) next to iso-22514-7 (measurement processes); ISO 10012:2026 in P0-05 (iso-10012_iso_2026).
- Comparison data: rules measurement-comparisons-cipm-mra-g-11_bipm_2025; statistical rationale cipm-mra-g-11-explanations_possolo_2021; model choice decision-tree-key-comparisons_possolo_2021;
  inconsistent data inconsistent-key-comparison-data_chunovkina_2013; weighted-mean / chi-squared procedure key-comparison-data-evaluation_cox_2002 (PW).
- Bayesian and interval interpretation: bayesian-part-quality-multistage_papananias_2019, coverage-intervals_stoudt_2021, brief-guide-measurement-uncertainty-iupac_possolo_2024.
- Vocabulary revision: vim4-2cd-vocabulary-metrology_jcgm_2023.

### Additions from the language sweep (2026-11-10)
- Decision rules, national guidance: decision-rules-conformity-cnas-gl015_cnas_2022, uncertainty-conformity-decision-cnas-trl-010_cnas_2019 (zh); decision-rules-conformity-kolas-g-002_kats_2020 (ko); decision-rules-calibration-dt-10-dt_accredia_2021 (it);
  conformity-decisions-calibration-mi-3682_uniim_2024 (ru); planned-dkd-guideline-decision-rules_czaske_2023 (de); decision-rules-global-aci-tech-1-002-czech_cia_2026 (cs; successor of ILAC G8); national-translations-ilac-g8-ea-4-02_series (pl, de);
  french-afnor-uncertainty-conformity-documents_afnor (fr, PW); dimensional-metrology-accreditation-lab-gta-18_cofrac (fr, conformity zones vs probability reporting).
- Reporting limits for many characteristics: application-iso-17025-mpa-10-01_cia_2023 (no overall conformity from partial conformities).
- Uncertainty guides and national standards: uncertainty-evaluation-calibration-jcg200_nite, measurement-uncertainty-testing-jab-rl340_jab_2022, japanese-national-metrology-standards_jsa (ja); chinese-national-gum-family_sac, chinese-gps-uncertainty-decision-standards_sac (zh);
  russian-interstate-gum-family_rst (ru); spanish-translations-jcgm-cem_series (es); portuguese-translations-gum-vim-inmetro-ipq_series (pt).
- Task-specific coordinate-measurement uncertainty: form-deviation-uncertainty-feature-metrology_takamasu_2003, artifact-calibration-cmm-uncertainty_takamasu_2003, coordinate-metrology-uncertainty-estimation_abe_2008 (ja);
  cmm-uncertainty-gears-equivalent-defects_hennebelle_2007, surface-parameter-uncertainty-cmm_jalid_2009 (fr); nano-cmm-uncertainty-substitution-mcm_brlica_2017 (cs); cmm-uncertainty-volumetric-error-methodology_camargo_2000 (pt).
- Bayesian: bayesian-coverage-interval-bounded-measurand_stepanov_2024 (ru), bayesian-theory-measurement-uncertainty_weise_1992 (de/en, PW).
- Software and uncertainty: software-validation-metrology-algorithms_slaev_2009 (ru).
- NDT detection reliability: ndt-uncertainty-reliability-pod_grzeskowiak_2024 (pl; P1-14).
- Guard bands with data reconciliation: data-reconciliation-guard-bands-sulfur_matos_2023 (pt).

