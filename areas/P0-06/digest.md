# P0-06 — Metrology fundamentals: uncertainty, traceability, decision rules — digest

pass-state: snowball in-progress since 2026-11-09 (sa-P0-06-snowball)
progress: 29 new entries so far (Wilhelm forward cites, virtual CMM, Eurolab TR1, OIML G19, VDI/VDE 2617-7/-8/-11, DKD-R 4-5, DKD-L 13-1/-2/-3, DKD-E 13-1, DIN 1319, ISO 14253-3, ISO/TS 14253-4, ISO/TS 23165, ISO 14978, Chunovkina 2013, Cox 2002, CIPM MRA-G-11 + explanations, NIST decision tree, coverage intervals, IUPAC/CITAC multicomponent risk). Remaining leads: theses (task-specific, Bayesian), ISO/IEC Guide 98/99, VIM4 draft, ISO/TS 17865, NIST Uncertainty Machine.
(seed pass finished 2026-11-08 with 41 entries, 2 exclusions, 17 PW and 4 BW items.)

## L3 area overview

Scope: general metrology frameworks that every measurement result of the pipeline has to satisfy:
the vocabulary, evaluating and propagating uncertainty, measurement models, traceability to the SI,
measurement-system / measurement-process capability, and decision rules for conformity.
CT-specific standards belong to P0-07; uncertainty algorithms in depth belong to P1-17.

Topics and coverage after the seed pass:
- Vocabulary: VIM3 (JCGM 200:2012) read. VIM4 status not checked.
- GUM suite (JCGM WG1), all free from BIPM and read: JCGM 100 + Amd.1:2026, GUM-1:2023 (replaces JCGM 104), GUM-5:2026 (examples),
  GUM-6:2020 (models), JCGM 101 (Monte Carlo), JCGM 102 (multivariate), JCGM 106 (conformity).
  The planned JCGM 103 / 105 / GUM-2 to GUM-4 parts were not found as published documents (status not checked).
- NMI guides: NIST TN 1297 and TN 1900 (PD) read. NPL Best Practice Guide 6 seen in metadata only.
- Accreditation guidance (free): ILAC G8, G17, P10, P14; EA-4/02 M:2022 (read in the authorised Czech translation); UKAS M3003 ed. 6;
  Eurachem/CITAC QUAM and compliance guide.
- GPS decision rules and task-specific uncertainty (all PW, recorded from public pages): ISO 14253-1/-2/-5, ISO/TR 14253-6,
  ISO/TS 15530-1, ISO/TS 15530-2:2026, ISO 15530-3, ISO/TS 15530-4; ASME B89.7 series.
- Measurement system / process capability (PW): AIAG MSA-4, VDA 5 (3rd ed. 2021), ISO 22514-7:2026.
- Precision and top-down uncertainty (PW): ISO 5725 series, ISO 21748.
- Traceability: ILAC P10, the CCL mise en pratique of the metre (CC BY 4.0), EMUE example on traceability from conformity statements.
- Bayesian metrology and conformity risk: Pendrill 2014 (CC-BY) read; GUM-5 example 9 (LSQ vs Bayes) and EMUE D6-2;
  several Metrologia reviews are free to read but bot-walled for this agent (Meija 2023, Bich 2014, Possolo 2018, O'Hagan 2023).
- Image/voxel discretisation uncertainty: GUM-5 example 11 and EMUE D5-1 (pixel/voxel effects), recorded because they transfer to CT.
- Simulation-based uncertainty: ISO/TS 15530-4 (PW) and Wübbeler et al. 2022 (abstract only, BW).

Gaps (for snowball and gap-fill passes):
- Primary task-specific CMM literature is mostly closed access (Wilhelm 2001 CIRP keynote, Sładek 2012, Beaman 2009, Balsamo 1999);
  open alternatives: Hu 2011 (Brunel repository AAM), Jalid 2016 (IJMQE), Cheng 2018 (Applied Sciences, CC-BY) — not yet read.
- Bayesian metrology reviews (Elster 2014 PW; Demeyer 2020 PW; Meija 2023 BW); Possolo & Iyer 2017 (RSI, closed; NIST authors — check for a NIST copy).
- Textbooks not covered (all PW): e.g. measurement-uncertainty and coordinate-metrology textbooks.
- Doctoral theses on task-specific uncertainty, virtual CMM, and uncertainty-based conformity: none included yet
  (one thesis excluded as ip-restricted).
- VDI/VDE 2617 series (CMM, incl. task-specific uncertainty parts), DIN 1319 series, DIN EN ISO 14978, ISO 10012, ISO/IEC 17043, ISO/TS 23165,
  ISO 14253-3/-4, ISO/IEC Guide 98-x and 99 (ISO editions of GUM/VIM), JCGM VIM4 draft, ISO 3534 (statistics vocabulary): not yet recorded.
- Specification and method uncertainty (ISO 17450-2) is recorded in P0-02 and not duplicated here.
- Digital calibration certificates (DCC) and machine-readable SI units/uncertainty (D-SI): not searched; relevant to outputs and traceability records.
- Language sweep pending: German (DIN 1319, VDI/VDE, VDA 5 is German-original), Chinese (JJF 1059.1/.2, GB/T 27418), Japanese (JIS Z 8103, TS Z 0033),
  Russian (GOST R 54500 = GUM adoption, RMG 29), French (LNE/AFNOR NF ENV 13005, FD X07-022), Polish, Czech, Spanish, Italian.

Open questions (documented, not resolved):
- How JCGM 106 (probabilistic, prior-based) and ISO 14253-1 (default rule: proof of conformity with uncertainty) relate in a given contract;
  ISO/TR 14253-6 and ILAC G8 describe agreed alternatives.
- How measurement-process capability ratios (VDA 5, ISO 22514-7, MSA) map onto expanded uncertainty from a GUM budget for complex geometric
  characteristics, which ISO 22514-7 states it does not primarily target.
- When a simulation ("virtual experiment") can stand in for a GUM evaluation (Wübbeler 2022 states conditions; not read in full).
- How traceability is carried when an upstream result is only a conformity statement (EMUE D2-5 addresses this).

Saturation: not saturated (seed pass). The last ten queries still returned mostly new and relevant items (well over 10 % new).

Terminology (with original-language terms collected so far):
- measurand; measurement model; Type A / Type B evaluation; law of propagation of uncertainty (LPU); GUM uncertainty framework (GUF);
  propagation of distributions; Monte Carlo method (MCM); coverage interval / region; coverage factor k; effective degrees of freedom.
- definitional uncertainty; target uncertainty; metrological traceability; traceability chain; CMC (calibration and measurement capability); best existing device.
- tolerance interval / limit; acceptance interval / limit (acceptance zone); guard band (w, g); simple acceptance ("shared risk");
  guarded acceptance / rejection; specific vs global risk; consumer's / producer's risk; conformance probability; C_m measurement capability index; TUR.
- PUMA (procedure for uncertainty management, ISO 14253-2); task-specific uncertainty; substitution measurement (calibrated workpiece); virtual CMM.
- C_MS, C_MP, Q_MS, Q_MP (ISO 22514-7, VDA 5); %GRR, ndc (MSA).
- de: Messunsicherheit; Prüfprozesseignung; Messsystemanalyse; Mess- und Prüfprozesse; Messprozesseignung; Rückführung (traceability); Rückführbarkeit;
  Entscheidungsregel; Schutzband (guard band, to be verified in German sources).
- fr: incertitude de mesure; Vocabulaire international de métrologie; mise en pratique; traçabilité métrologique; règle de décision.
- cs: nejistota měření; kalibrační a měřicí schopnost (CMC).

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
