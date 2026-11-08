# P0-06 — sources (L1)

Entries follow RESEARCH_GUIDELINES.md § 8.1 (literature) and § 8.2 (standards).

## JCGM documents (the GUM suite and the VIM)

Common copyright note for all JCGM entries:
free download from BIPM; copyright is shared by the JCGM member organisations (BIPM, IEC, IFCC, ILAC, ISO, IUPAC, IUPAP, OIML).
The stated terms forbid rewriting, re-branding, selling, broadcasting or putting the document online,
and require permission for reproduction and translation.
These terms govern the text, not the methods; tagged `FR`.
No translation file is to be written for these documents (translation needs JCGM permission).

### gum-jcgm100_jcgm_2008
- cite: JCGM (2008). Evaluation of measurement data — Guide to the expression of uncertainty in measurement. JCGM 100:2008 (GUM 1995 with minor corrections). doi:10.59161/JCGM100-2008E
- type: standard
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.bipm.org/documents/20126/2071204/JCGM_100_2008_E.pdf (publisher version)
- found: 2026-11-08 BIPM JCGM publications page
- areas: P0-06, P1-17
- summary: The base document of uncertainty evaluation ("legacy GUM").
  Defines the measurand, input quantities and a measurement model Y = f(X1..XN);
  Type A (statistical) and Type B (other means) evaluation of standard uncertainties;
  combination by the law of propagation of uncertainty (first-order Taylor series, with covariances);
  expanded uncertainty U = k·u_c and the coverage factor from the Welch–Satterthwaite effective degrees of freedom.
  Annexes give worked examples (gauge-block calibration, among others) and the rationale.
  A French version (JCGM 100:2008(F)) exists, doi:10.59161/JCGM100-2008F.
- concepts: measurand; input/output quantity; Type A / Type B evaluation; standard uncertainty; combined standard uncertainty;
  sensitivity coefficient; correlation; law of propagation of uncertainty (LPU); expanded uncertainty; coverage factor k;
  coverage probability; effective degrees of freedom (Welch–Satterthwaite); uncertainty budget;
  correction for known systematic effects; rectangular, triangular, trapezoidal and U-shaped Type B distributions.
- inputs/outputs: model, input estimates and their standard uncertainties/covariances → estimate y, u_c(y), U, k.
- stated-limitations: LPU relies on linearisation; the GUM itself notes higher-order terms for significant nonlinearity (see Amd. 1)
  and that the coverage factor approach assumes an approximately normal (or scaled t) output distribution.
- follow-up: gum-supplement1-monte-carlo_jcgm_2008; gum-amendment1-nonlinearity_jcgm_2026; gum-part6-measurement-models_jcgm_2020.

### gum-amendment1-nonlinearity_jcgm_2026
- cite: JCGM (2026). Evaluation of measurement data — Guide to the expression of uncertainty in measurement. Amendment 1: Nonlinearity in measurement models. JCGM 100:2008/Amd.1:2026. doi:10.59161/PPDI3267
- type: standard
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.bipm.org/documents/20126/2071204/JCGM_100_Amd1_2026.pdf (publisher version)
- found: 2026-11-08 BIPM JCGM publications page
- areas: P0-06, P1-17
- summary: Five-page amendment to JCGM 100.
  Adds a note to GUM 4.1.4: when the model is significantly nonlinear, apply the Monte Carlo method of JCGM 101
  or include higher-order Taylor terms in the estimate;
  for independent normal inputs it gives the second-order bias term (half the sum of second derivatives times variances),
  and points to the general case in GUM H.10.
  Revises example H.1.7 (gauge block) to show that two second-order terms are non-negligible there.
- concepts: second-order Taylor terms; nonlinearity bias of the estimate; higher-order uncertainty terms.
- note: the DOI printed in the GUM suite list (10.59161/PPDI3267) differs from the path used on the BIPM page (JCGM100-Amd-2026).

### gum-part1-introduction_jcgm_2023
- cite: JCGM (2023). Guide to the expression of uncertainty in measurement — Part 1: Introduction. JCGM GUM-1:2023. doi:10.59161/JCGMGUM-1-2023
- type: standard
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.bipm.org/documents/20126/2071204/JCGM_GUM-1.pdf (publisher version)
- found: 2026-11-08 BIPM JCGM publications page
- areas: P0-06
- summary: Introduction to the whole GUM suite; replaces JCGM 104:2009 ("An introduction to the GUM and related documents").
  Explains why uncertainty is evaluated, the stages of evaluation (formulation: measurand, model, input knowledge;
  propagation; reporting), and maps each later part (JCGM 100, 101, 102, 106, GUM-6) to the step it governs.
  States that since 2017 the whole JCGM WG1 portfolio is called "the GUM".
  A one-page list "GUM — The suite" (JCGM, dated 2026-08-12) names the current members:
  JCGM 100:2008 (E, F) + Amd.1:2026, JCGM 101:2008, JCGM 102:2011, JCGM 106:2012, GUM-1:2023, GUM-5:2026, GUM-6:2020.
- concepts: GUM suite; JCGM WG1 (uncertainty) and WG2 (VIM); formulation / propagation / reporting stages.
- related: JCGM 104:2009 (replaced); JCGM 103 (Supplement 3, modelling) and JCGM 105 (concepts and basic principles)
  were announced in JCGM 104:2009; their status was not checked in this pass.

### gum-part5-examples_jcgm_2026
- cite: JCGM (2026). Guide to the expression of uncertainty in measurement — Part 5: Examples. JCGM GUM-5:2026. doi:10.59161/YNLY8209
- type: standard
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.bipm.org/documents/20126/2071204/JCGM_GUM_5_2026.pdf (publisher version)
- found: 2026-11-08 BIPM JCGM publications page
- areas: P0-06, P1-17
- summary: 145-page compendium of worked examples across fields, each with measurand, model, propagation and interpretation.
  Examples include linear interpolation, simple linear models with normal and rectangular inputs,
  second-order effects in a nonlinear model (mass calibration), gauge-block calibration,
  least-squares versus Bayesian evaluation for a torque calibration, conformity assessment with a decision rule,
  homogeneity of reference materials, and multivariate temperature measurement.
  Example 11 treats the effect of representing a 2D object as pixels on a computed area:
  boundary pixel centres are given rectangular uncertainty ±1/2 pixel (u ≈ 0.29 pixel),
  the boundary is fitted with parametric Fourier series of increasing degree, the degree is chosen by stated criteria,
  and area uncertainty is propagated; it compares this with the mean of inner and outer pixel-union areas.
  The application in example 11 is medical (tumour section area); the method is purely geometric and transfers to
  any pixel/voxel boundary measurement (recorded here for that reason).
- concepts: worked uncertainty budgets; pixelisation uncertainty; parametric Fourier boundary model; model (degree) selection;
  least squares vs Bayesian inference; decision rule; second-order terms.
- follow-up: the example-11 references (compendium of examples, NPL guidance on polynomial calibration functions).

### gum-part6-measurement-models_jcgm_2020
- cite: JCGM (2020). Guide to the expression of uncertainty in measurement — Part 6: Developing and using measurement models. JCGM GUM-6:2020. doi:10.59161/JCGMGUM-6-2020
- type: standard
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.bipm.org/documents/20126/2071204/JCGM_GUM_6_2020.pdf (publisher version)
- found: 2026-11-08 BIPM JCGM publications page
- areas: P0-06, P1-17
- summary: Guidance on building the measurement model that every uncertainty evaluation needs.
  Covers specifying the measurand, theoretical / empirical / hybrid models, differential-equation models,
  fitness for purpose and approximations, multi-stage models (outputs of one stage feed the next),
  uncertainty from the choice of model, loss of numerical accuracy,
  identifying effects, adding well- and poorly-understood effects, shared effects (correlation), drift,
  statistical models (observation equations, calibration, homogeneity, adjustment, time series, Bayesian),
  model selection and model uncertainty, adequacy checks, and use of explicit/implicit, univariate/multivariate and complex models,
  including use beyond the validated range.
- concepts: measurement model; observation equation; multi-stage model; model uncertainty; model adequacy; shared effects; drift;
  Bayesian statistical model; implicit model; validated range.
- inputs/outputs: knowledge of the measurement principle and effects → a model fit for LPU or Monte Carlo propagation.

### gum-supplement1-monte-carlo_jcgm_2008
- cite: JCGM (2008). Evaluation of measurement data — Supplement 1 to the GUM — Propagation of distributions using a Monte Carlo method. JCGM 101:2008. doi:10.59161/JCGM101-2008
- type: standard
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.bipm.org/documents/20126/2071204/JCGM_101_2008_E.pdf (publisher version)
- found: 2026-11-08 BIPM JCGM publications page
- areas: P0-06, P1-17
- summary: Propagates probability distributions (not just standard uncertainties) through a model with one scalar output by Monte Carlo.
  Gives rules for assigning PDFs to inputs from available information (maximum entropy principle, Bayes),
  sampling procedures, number of trials, an adaptive procedure that stops when results are numerically stable to a set tolerance,
  probabilistically symmetric and shortest coverage intervals,
  and a procedure to validate the GUM uncertainty framework (LPU) against the Monte Carlo result.
  Examples include additive models, mass calibration, microwave power, gauge-block calibration.
- concepts: propagation of distributions; Monte Carlo method (MCM); assignment of PDFs; maximum entropy; adaptive MCM;
  numerical tolerance; shortest coverage interval; validation of GUF by MCM; pseudo-random number generator requirements.
- inputs/outputs: model + input PDFs → discrete representation of output distribution, estimate, u, coverage interval.
- stated-limitations: scalar output only (multivariate in JCGM 102); requires a model that can be evaluated many times.

### gum-supplement2-multivariate_jcgm_2011
- cite: JCGM (2011). Evaluation of measurement data — Supplement 2 to the GUM — Extension to any number of output quantities. JCGM 102:2011. doi:10.59161/JCGM102-2011
- type: standard
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.bipm.org/documents/20126/2071204/JCGM_102_2011_E.pdf (publisher version)
- found: 2026-11-08 BIPM JCGM publications page
- areas: P0-06, P1-17
- summary: Extends LPU and Monte Carlo propagation to models with several output quantities, explicit or implicit
  (real or complex), producing output covariance matrices.
  Defines multivariate coverage regions (hyper-ellipsoidal, hyper-rectangular, smallest regions from MCM),
  sensitivity matrices, and validation of the multivariate GUF by MCM.
- concepts: multivariate measurement model; uncertainty (covariance) matrix; sensitivity matrix; coverage region;
  implicit model; complex-valued quantities; correlation of outputs.
- inputs/outputs: vector model + input joint PDF or covariance → output vector estimate, covariance matrix, coverage region.
- note: relevant where one measurement produces several correlated outputs (e.g. fitted feature parameters).

### uncertainty-conformity-assessment_jcgm_2012
- cite: JCGM (2012). Evaluation of measurement data — The role of measurement uncertainty in conformity assessment. JCGM 106:2012. doi:10.59161/JCGM106-2012
- type: standard
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.bipm.org/documents/20126/2071204/JCGM_106_2012_E.pdf (publisher version)
- found: 2026-11-08 BIPM JCGM publications page
- areas: P0-06, P0-01, P0-05
- summary: How to decide whether an item conforms to a tolerance given a measurement with uncertainty.
  Treats knowledge of the measurand as a PDF (Bayes), computes the conformance probability for one- and two-sided tolerance intervals,
  defines the measurement capability index C_m, acceptance limits and intervals,
  decision rules by simple acceptance and by guard bands (guarded acceptance / guarded rejection),
  and specific versus global consumer's and producer's risks from the joint PDF of process and measuring system.
  Annexes give normal-PDF formulas and examples (SPC, random item from a sample, positive quantity near a physical limit).
- concepts: tolerance limit / interval; acceptance limit / interval; decision rule; simple acceptance; guard band (w);
  conformance probability; specific risk; global consumer's risk; global producer's risk; measurement capability index C_m;
  prior (process) PDF; binary decision rule.
- inputs/outputs: measured value, its PDF or (y, u), tolerance limits, optional process prior → accept/reject decision and risks.
- follow-up: ISO 14253-1 (GPS decision rules); ILAC G8; EURACHEM/CITAC guide on conformity; ASME B89.7.3.1.

### vim3-vocabulary-metrology_jcgm_2012
- cite: JCGM (2012). International vocabulary of metrology — Basic and general concepts and associated terms (VIM). 3rd edition, 2008 version with minor corrections. JCGM 200:2012. doi:10.59161/JCGM200-2012
- type: standard
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.bipm.org/documents/20126/2071204/JCGM_200_2012.pdf (publisher version, bilingual English/French)
- found: 2026-11-08 BIPM JCGM publications page
- areas: P0-06, and all areas as the reference terminology
- summary: The reference vocabulary of metrology (VIM3).
  Chapters: quantities and units; measurement; devices for measurement; properties of measuring devices; measurement standards (etalons).
  Defines terms such as measurand, measurement uncertainty, definitional uncertainty, target uncertainty,
  metrological traceability and traceability chain, calibration, verification, validation, measurement precision
  (repeatability, intermediate precision, reproducibility), trueness, accuracy, bias, resolution, discrimination threshold,
  instrumental drift, maximum permissible measurement error (MPE), measurement standard and reference material.
  An annotated online VIM3 is maintained by JCGM WG2 (https://jcgm.bipm.org/vim/en/index.html).
- concepts: VIM; metrological traceability (2.41); traceability chain; definitional uncertainty; target uncertainty;
  repeatability / intermediate precision / reproducibility conditions; MPE; verification vs validation; calibration hierarchy.
- title-orig (French part): Vocabulaire international de métrologie — Concepts fondamentaux et généraux et termes associés (VIM).
- follow-up: VIM4 draft status (JCGM WG2) — not checked in this pass.

## NMI guides on uncertainty

### guidelines-expressing-uncertainty-nist_taylor_1994
- cite: Taylor, B. N.; Kuyatt, C. E. (1994). Guidelines for Evaluating and Expressing the Uncertainty of NIST Measurement Results. NIST Technical Note 1297, 1994 edition. doi:10.6028/NIST.TN.1297
- type: report
- tier: T1
- copyright: PD (US federal government work)
- read-copy: https://nvlpubs.nist.gov/nistpubs/Legacy/TN/nbstechnicalnote1297.pdf (publisher version)
- found: 2026-11-08 known lead (scope note)
- areas: P0-06
- summary: 25-page NIST policy adoption of the GUM approach.
  Restates Type A / Type B evaluation, combined standard uncertainty, expanded uncertainty with k = 2 as the NIST default,
  how to report results, and a NIST policy appendix; an appendix clarifies terms (e.g. not using "accuracy" as a quantity,
  treatment of "random" and "systematic" components).
- concepts: Type A / Type B; combined standard uncertainty; expanded uncertainty U = k u_c; k = 2 convention; uncertainty statement.
- related: supplemented by simple-guide-uncertainty-nist_possolo_2015 (TN 1900), which keeps TN 1297 valid ("grandfathering").

### simple-guide-uncertainty-nist_possolo_2015
- cite: Possolo, A. (2015). Simple Guide for Evaluating and Expressing the Uncertainty of NIST Measurement Results. NIST Technical Note 1900. doi:10.6028/NIST.TN.1900
- type: report
- tier: T1
- copyright: PD (US federal government work)
- read-copy: https://nvlpubs.nist.gov/nistpubs/TechnicalNotes/NIST.TN.1900.pdf (publisher version)
- found: 2026-11-08 known lead (NIST technical notes)
- areas: P0-06, P1-17
- summary: Four-step procedure (measurand and model; inputs; uncertainty evaluation; result) complementing TN 1297 and the GUM.
  Distinguishes measurement equations (output as a function of inputs; GUM/Monte Carlo propagation)
  from observation equations (statistical models for the data; estimated by maximum likelihood, Bayesian or other statistical methods).
  Allows bottom-up (uncertainty budget) and top-down (e.g. proficiency-test or interlaboratory) evaluations.
  Results may be reported as standard uncertainty, coverage region, or full distribution (analytic or a large sample).
  35 worked examples, among them gauge blocks, thermistor calibration, thermal expansion coefficient,
  characteristic strength of a ceramic (Weibull), load-cell calibration, errors-in-variables regression,
  random-effects consensus values, and model selection with AIC/BIC.
- concepts: measurement equation; observation equation; bottom-up vs top-down uncertainty; NIST Uncertainty Machine (NUM);
  Monte Carlo; MCMC; Bayesian estimation; random-effects model; errors-in-variables; AIC/BIC; coverage region;
  qualitative measurands.
- implementations-mentioned: NIST Uncertainty Machine, uncertainty.nist.gov (a web application; PD status of its code not checked here → Phase 2, P2-07).
- follow-up: NIST Uncertainty Machine paper (Lafarge & Possolo, 2015, NCSLI Measure).

## ISO GPS standards on inspection, decision rules and CMM task-specific uncertainty (all PW; recorded from public pages)

### iso-14253-1-decision-rules_iso_2017
- cite: ISO 14253-1:2017 Geometrical product specifications (GPS) — Inspection by measurement of workpieces and measuring equipment — Part 1: Decision rules for verifying conformity or nonconformity with specifications (3rd edition, status: current; EN ISO adoption)
- copyright: PW
- scope: Rules for deciding whether a workpiece characteristic (or a population of workpieces) conforms to its tolerance,
  or whether measuring equipment conforms to its maximum permissible errors (MPE), when the measured value lies near a limit,
  taking measurement uncertainty into account.
  Applies to specifications in general GPS standards (ISO 14638) and only to characteristics expressed as quantity values.
  The public table of contents shows a default decision rule with separate rules for proving conformity and proving nonconformity.
- governs: accept/reject decision for each measured characteristic; the uncertainty burden on the party proving (non)conformity.
- related: replaces ISO 14253-1:2013 (2nd ed.) and 1998 (1st ed.); national adoptions SS-EN ISO 14253-1:2017, IS 15371 (Part 1):2023, GSO ISO 14253-1;
  generalised rules in ISO/TR 14253-6; probability-based treatment in uncertainty-conformity-assessment_jcgm_2012.
- source-of-info: https://www.sis.se/en/produkter/metrology-and-measurement-physical-phenomena/linear-and-angular-measurements/geometrical-product-specification-gps/ss-en-iso-14253-12017/
- purchase: SIS, PDF 1 250 SEK, checked 2026-11-08 (also ISO, national bodies)

### iso-14253-2-gps-uncertainty-puma_iso_2011
- cite: ISO 14253-2:2011 GPS — Inspection by measurement of workpieces and measuring equipment — Part 2: Guidance for the estimation of uncertainty in GPS measurement, in calibration of measuring equipment and in product verification (1st edition as IS, with corrigendum AC:2013; status: current)
- copyright: PW
- scope: Guidance for applying the GUM to calibration of GPS measurement standards and equipment and to measurement of workpiece GPS characteristics.
  Introduces PUMA (Procedure for Uncertainty MAnagement), an iterative procedure that starts with an upper-bound budget and refines
  only the dominant contributors until the uncertainty is fit for the task.
  Covers single results, comparison of results, and comparison with specifications for conformity.
- governs: construction of uncertainty budgets for dimensional measurements; target uncertainty management.
- related: replaces ISO/TS 14253-2:1999 (ENV); corrigendum 2013.
- source-of-info: https://www.sis.se/en/produkter/metrology-and-measurement-physical-phenomena/linear-and-angular-measurements/geometrical-product-specification-gps/sseniso1425322011/
- purchase: SIS, PDF 1 737 SEK (88 pages), checked 2026-11-08

### iso-14253-5-uncertainty-verification-testing_iso_2015
- cite: ISO 14253-5:2015 GPS — Inspection by measurement of workpieces and measuring equipment — Part 5: Uncertainty in verification testing of indicating measuring instruments (1st edition, status: current)
- copyright: PW
- scope: How to evaluate the uncertainty of the test values obtained when verifying indicating measuring instruments against their specifications
  (e.g. MPEs in acceptance and reverification tests), for use with a decision rule.
- governs: test uncertainty in instrument acceptance / reverification (relevant to CMM and CT performance tests of the ISO 10360 type).
- related: ISO 14253-1 (decision rules); ISO/TS 23165 (CMM test uncertainty) — not checked in this pass.
- source-of-info: https://www.sis.se/en/produkter/metrology-and-measurement-physical-phenomena/linear-and-angular-measurements/geometrical-product-specification-gps/sseniso1425352015/
- purchase: SIS, PDF 1 097 SEK (32 pages), checked 2026-11-08

### iso-tr-14253-6-generalised-decision-rules_iso_2012
- cite: ISO/TR 14253-6:2012 GPS — Inspection by measurement of workpieces and measuring equipment — Part 6: Generalized decision rules for the acceptance and rejection of instruments and workpieces (1st edition, technical report, status: current)
- copyright: PW
- scope: Extends ISO 14253-1 to cases where its default rule may not be economically optimal;
  gives terminology and implementation of other (task-specific, e.g. relaxed or stringent guard-banded) acceptance and rejection rules
  for a single metrological characteristic, which require agreement between the parties; does not determine the cost of decisions.
- governs: choice of acceptance/rejection zones other than the default rule.
- related: ISO 14253-1; ASME B89.7.3.1; JCGM 106.
- source-of-info: https://www.sis.se/en/produkter/metrology-and-measurement-physical-phenomena/linear-and-angular-measurements/general/sis-isotr-14253-62021/
- purchase: SIS, PDF 1 097 SEK (28 pages), checked 2026-11-08

### iso-ts-15530-1-cmm-uncertainty-overview_iso_2013
- cite: ISO/TS 15530-1:2013 GPS — Coordinate measuring machines (CMM): Technique for determining the uncertainty of measurement — Part 1: Overview and metrological characteristics (1st edition, status: current; CEN ISO/TS adoption 2015)
- copyright: PW
- scope: Overview of the ISO 15530 family; the metrological characteristics of CMMs; the sources that contribute to task-specific uncertainty
  (machine, environment, strategy, workpiece, operator); how the ISO 10360 (performance verification) and ISO 15530 (task-specific uncertainty) series relate.
- governs: framework for task-specific uncertainty of coordinate measurements.
- source-of-info: https://www.sis.se/en/produkter/metrology-and-measurement-physical-phenomena/linear-and-angular-measurements/measuring-instruments/siscenisots1553012015/
- purchase: SIS, PDF 943 SEK (28 pages), checked 2026-11-08

### iso-ts-15530-2-multiple-orientations_iso_2026
- cite: ISO/TS 15530-2:2026 GPS — CMM: Technique for determining the uncertainty of measurement — Part 2: Use of multiple workpiece orientations and calibrated simple standards (1st edition, published 2026-03, status: current)
- copyright: PW
- scope: Procedure to estimate the uncertainty of an individual measurement on a tactile Cartesian CMM from repeated measurements
  in several workpiece orientations, combined with calibrated simple standards; an earlier committee description mentions analysis of variance (ANOVA).
  The resulting uncertainty describes the individual measurement operation and differs from the test uncertainty used for MPE verification.
- governs: task-specific uncertainty without a calibrated replica of the workpiece.
- source-of-info: https://committee.iso.org/es/sites/isoorg/contents/data/standard/08/61/86108.html
- purchase: ISO, price not seen (page in Spanish committee view), checked 2026-11-08

### iso-15530-3-calibrated-workpieces_iso_2011
- cite: ISO 15530-3:2011 GPS — CMM: Technique for determining the uncertainty of measurement — Part 3: Use of calibrated workpieces or measurement standards (1st edition as IS, status: current)
- copyright: PW
- scope: Uncertainty evaluation for CMM results obtained with calibrated workpieces or standards of similar size and geometry
  (substitution measurement), also covering non-substitution use; gives the procedure, required equipment, and reverification and interim checks.
  Uncertainty is evaluated for a specific measuring task from repeated measurements of the calibrated workpiece.
- governs: experimental task-specific uncertainty; widely transferred to CT (calibrated-workpiece approach; see P0-07).
- related: replaces ISO/TS 15530-3:2007; VDI/VDE 2630-2.1 applies a similar approach to CT (P0-07).
- source-of-info: https://sis.se/en/produkter/metrology-and-measurement-physical-phenomena/linear-and-angular-measurements/measuring-instruments/sseniso1553032011
- purchase: SIS, PDF 1 097 SEK (32 pages), checked 2026-11-08

### iso-ts-15530-4-simulation_iso_2008
- cite: ISO/TS 15530-4:2008 GPS — CMM: Technique for determining the uncertainty of measurement — Part 4: Evaluating task-specific measurement uncertainty using simulation (1st edition, status: current)
- copyright: PW
- scope: Requirements for makers and users of simulation-based uncertainty evaluation software for CMM measurements;
  describes simulation techniques, methods of testing such software (with their pros and cons), and verification;
  considers device, environment, measurement strategy and workpiece; defines no new CMM accuracy parameters.
- governs: validation of simulation-based ("virtual CMM"-type) uncertainty evaluation; transferred to virtual CT approaches.
- source-of-info: https://www.sis.se/en/produkter/metrology-and-measurement-physical-phenomena/linear-and-angular-measurements/measuring-instruments/sisisots1553042008/
- purchase: SIS, PDF 1 250 SEK (40 pages), checked 2026-11-08

## Accreditation-body guidance (ILAC)

Common copyright note for ILAC entries: © ILAC; free download from ilac.org;
ILAC encourages authorised reproduction for education, standardisation and accreditation with acknowledgement.
No terms beyond standard copyright restricting use of the ideas; tagged `FR`.

### decision-rules-statements-conformity_ilac_2019
- cite: ILAC (2019). ILAC-G8:09/2019 Guidelines on Decision Rules and Statements of Conformity. International Laboratory Accreditation Cooperation.
- type: report (guidance document)
- tier: T2
- copyright: FR (see ILAC note)
- read-copy: https://ilac.org/?ddownload=122722 (publisher version)
- found: 2026-11-08 WebSearch "ILAC-G8:09/2019 ... pdf"; ilac.org guidance series page
- areas: P0-06, P0-05, P0-01
- summary: Guidance for laboratories on choosing and documenting decision rules for statements of conformity, as required by ISO/IEC 17025:2017
  (clauses 3.7, 7.1.3, 7.8.6 quoted: the rule must be agreed with the customer, documented with its risk level, and named in the report).
  Uses JCGM 106 as the primary reference for definitions and mathematics.
  Describes simple acceptance (w = 0, "shared risk"), binary statements with a guard band,
  non-binary statements (pass / conditional pass / conditional fail / fail) with guard band w (often w = U),
  guard bands set as multiples of U or from a target probability of false accept, test uncertainty ratio (TUR = TL/U),
  specific versus global risk, and regulator-fixed guard bands.
  Replaces ILAC-G8:03/2009 "Guidelines on the reporting of compliance with specification".
- concepts: decision rule; simple acceptance; shared risk; guard band w; acceptance limit AL; tolerance limit TL;
  binary vs non-binary statement of conformity; conditional pass/fail; TUR; specific risk; global risk; probability of false accept (PFA).
- inputs/outputs: measured value, U (k = 2, about 95 %), tolerance limits, agreed rule → statement of conformity.
- follow-up: ASME B89.7.3.1; JCGM 106; EURACHEM/CITAC compliance guide; UKAS LAB 48.

### measurement-uncertainty-testing_ilac_2021
- cite: ILAC (2021). ILAC-G17:01/2021 ILAC Guidelines for Measurement Uncertainty in Testing. International Laboratory Accreditation Cooperation.
- type: report (guidance document)
- tier: T2
- copyright: FR (see ILAC note)
- read-copy: https://ilac.org/?ddownload=123528 (publisher version)
- found: 2026-11-08 ilac.org guidance series page
- areas: P0-06
- summary: Accreditation-body guidance on evaluating and reporting uncertainty of test results under ISO/IEC 17025:2017.
  Notes that VIM3 treats a measurement result as value plus uncertainty;
  lists acceptable evaluation approaches (GUM modelling, and top-down approaches using validation, precision and
  interlaboratory data, e.g. ISO 21748, ISO 5725, Nordtest, EURACHEM/CITAC) and reporting expectations; includes a list of sector guidance documents.
- concepts: uncertainty in testing; bottom-up (modelling) vs top-down (validation / interlaboratory) evaluation; reporting of U.
- follow-up: ISO 21748; ISO 5725-2; EURACHEM/CITAC QUAM; Nordtest TR 537.

### policy-metrological-traceability_ilac_2020
- cite: ILAC (2020). ILAC-P10:07/2020 ILAC Policy on Metrological Traceability of Measurement Results. International Laboratory Accreditation Cooperation.
- type: report (policy document)
- tier: T2
- copyright: FR (see ILAC note)
- read-copy: https://ilac.org/?ddownload=123220 (publisher version)
- found: 2026-11-08 ilac.org policy series page
- areas: P0-06, P0-09
- summary: Defines the accepted routes to metrological traceability for accredited organisations:
  calibration by an NMI with services under the CIPM MRA (listed with CMCs in the BIPM KCDB),
  or by an accredited calibration laboratory under the ILAC Arrangement; other NMIs or laboratories only when those are not possible,
  with the accreditation body checking the evidence.
  Also gives routes for certified reference materials (NMI, accredited RMP under ISO 17034, JCTLM) and for cases where
  traceability to the SI is not technically possible (certified values, reference procedures, consensus standards).
  Stresses that traceability is a property of a result (unbroken chain of calibrations, each with stated uncertainty, VIM 2.41),
  not of the organisation providing it.
- concepts: metrological traceability; traceability chain; CIPM MRA; BIPM KCDB; CMC; ILAC Arrangement (MRA); CRM; ISO 17034; in-house calibration;
  traceability to non-SI references.
- inputs/outputs: calibration certificates with uncertainty → evidence of traceability of a measurement result.

### policy-uncertainty-calibration_ilac_2020
- cite: ILAC (2020). ILAC-P14:09/2020 ILAC Policy for Measurement Uncertainty in Calibration. International Laboratory Accreditation Cooperation.
- type: report (policy document)
- tier: T2
- copyright: FR (see ILAC note)
- read-copy: https://ilac.org/?ddownload=123348 (publisher version)
- found: 2026-11-08 ilac.org policy series page
- areas: P0-06
- summary: Requirements for stating Calibration and Measurement Capability (CMC) on accreditation scopes and uncertainty on calibration certificates.
  CMC is the smallest uncertainty available to customers under normal conditions, expressed as expanded uncertainty at about 95 %,
  and must include the contribution of a "best existing device" so that it is realisable;
  certificate uncertainties follow the GUM, must not be smaller than the CMC, and include contributions of the actual item calibrated.
- concepts: CMC; best existing device; expanded uncertainty at about 95 % coverage; uncertainty on calibration certificates.

### uncertainty-measurement-calibration_ea_2022
- cite: European co-operation for Accreditation (2022). EA-4/02 M:2022 Evaluation of the Uncertainty of Measurement in Calibration. EA, 2022-04-04 (mandatory document for EA member accreditation bodies).
- title-orig (copy read): Vyhodnocení nejistoty měření při kalibraci (Czech translation by the Czech Accreditation Institute, 2022-04-25)
- lang: en (original); cs (copy read)
- type: report (guidance document)
- tier: T2
- copyright: FR (© EA; the text may not be copied for resale)
- read-copy: https://www.cai.cz/wp-content/uploads/2025/11/01_08-P001-EA-04_02-M_2022_20220425o.pdf (authorised Czech translation hosted by the Czech accreditation body; the English original is authoritative)
- found: 2026-11-08 WebSearch "EA-4/02 M:2022 ... pdf"; the EA site page has no direct link; an ENAC-hosted English link returned HTML
- areas: P0-06
- summary: Harmonises uncertainty evaluation in calibration within European accreditation, consistent with the GUM and ILAC P14.
  Covers standard uncertainty of input estimates (Type A, Type B), combined uncertainty, expanded uncertainty (k = 2 at about 95 %),
  a step-by-step procedure, CMC (annex A), sources of uncertainty (annex C), correlated inputs (annex D),
  coverage factor from effective degrees of freedom (annex E), and conformity with a specification (annex F, added in 2022 with a reference to decision rules).
  Worked examples: 10 kg weight, 10 kΩ resistor, 50 mm gauge blocks, type N thermocouple, power sensor, step attenuator,
  hand-held multimeter, vernier caliper, temperature calibrator, water meter, 90 mm setting ring gauge.
- concepts: uncertainty budget; Type A/B; correlated inputs; effective degrees of freedom; k = 2; CMC; conformity with specification.
- related: replaces EA-4/02 M:2013 (rev01) and EA-4/02 (1999); German translation by DAkkS (2022-08-31) exists.
- follow-up: English original from the EA site (not reachable automatically in this pass).

## Eurachem / CITAC guides

Copyright note: copyright is held by the contributing authors / Eurachem; free download from eurachem.org;
reproduction and translation need Eurachem permission. No restriction on use of the ideas; tagged `FR`.
These guides target analytical chemistry; the decision-rule and top-down concepts are general.

### uncertainty-compliance-assessment_williams_2021
- cite: Williams, A.; Magnusson, B. (eds.) (2021). Eurachem/CITAC Guide: Use of uncertainty information in compliance assessment. 2nd edition. Eurachem. ISBN 978-0-948926-38-9
- type: report (guide)
- tier: T2
- copyright: FR (see Eurachem note)
- read-copy: https://www.eurachem.org/images/stories/Guides/pdf/MUC2021_P1_EN.pdf (publisher version)
- found: 2026-11-08 eurachem.org guides page
- areas: P0-06
- summary: How to write and apply decision rules for compliance with specification limits.
  Lists what a decision rule should contain (acceptable probability of wrong decision, maximum uncertainty at the limit,
  assumed distribution, rounding, replicates and averaging, outliers, conditional results, reporting wording).
  Simple acceptance ("shared risk", up to 50 % risk at the limit), guard bands as multiples of u
  (as stated: 1.64u → about 5 %, 2.33u → about 1 %, 2u → about 2.5 % probability of wrong decision at the limit, for relative u under about 15–20 %),
  non-binary rules, specifying an acceptable (target) standard uncertainty, and annexes on lognormal cases and producer/consumer risk.
- concepts: decision rule; acceptance zone / rejection zone; guard band g; simple acceptance; producer's and consumer's risk; target uncertainty;
  non-binary decision rule.
- follow-up: Eurolab Technical Report 1/2017 "Decision rules applied to conformity assessment"; Eurachem "Setting target measurement uncertainty" (2015).

### quantifying-uncertainty-analytical-measurement_ellison_2012
- cite: Ellison, S. L. R.; Williams, A. (eds.) (2012). Eurachem/CITAC Guide CG 4: Quantifying Uncertainty in Analytical Measurement (QUAM). 3rd edition. Eurachem. ISBN 978-0-948926-30-3
- type: report (guide)
- tier: T2
- copyright: FR (see Eurachem note)
- read-copy: https://www.eurachem.org/images/stories/Guides/pdf/QUAM2012_P1.pdf (publisher version)
- found: 2026-11-08 eurachem.org guides page
- areas: P0-06
- summary: Four-step uncertainty procedure: specify the measurand, identify sources (cause-and-effect diagram), quantify, combine.
  Main contribution beyond the GUM: rules for using method-validation, in-house precision and recovery, closely matched certified reference materials,
  collaborative-study and proficiency-testing data (top-down evaluation), plus treatment of bias significance,
  empirical (method-defined) measurands, and judgement-based estimates.
  Appendices give a spreadsheet (finite-difference, Kragten-type) calculation and Monte Carlo use, and worked chemical examples.
- concepts: cause-and-effect (Ishikawa) diagram for uncertainty sources; top-down vs bottom-up; validation data; bias and recovery;
  empirical (operationally defined) method; spreadsheet method; reconciliation of sources with validation data.

## Measurement system / measurement process capability (automotive and statistical standards; PW)

### vda5-measurement-test-processes_vda_2021
- cite: VDA QMC (2021). VDA Band 5: Mess- und Prüfprozesse — Eignung, Planung und Management (Measurement and inspection processes — capability, planning and management). 3rd revised and expanded edition, 2021-07, 234 pages (status: current)
- title-orig: VDA 5 Mess- und Prüfprozesse. Eignung, Planung und Management
- copyright: PW
- scope: Automotive guideline for inspection planning, management of test equipment and proof of measurement / test process capability
  (Prüfprozesseignung, the German counterpart of MSA), based on the expanded measurement uncertainty (GUM).
  Per the publisher's 2024 overview: 3rd edition adds a risk-based approach (risk classes), early planning of measurement processes
  for special characteristics in development, transferability of capability proofs, harmonisation strategies with AIAG MSA,
  procurement specifications for measuring systems, handling of unsuitable systems, fine tolerances, small lots,
  ongoing capability via stability measurements, and attributive (go/no-go) inspection.
  (Known from the earlier editions and ISO 22514-7: capability ratios Q_MS and Q_MP compare expanded uncertainty of the measuring system
  and of the measurement process with the tolerance; to be checked against the text.)
- governs: acceptance of a measuring system and measurement process for a given characteristic and tolerance in automotive supply chains.
- related: aligned with ISO 22514-7; companion VDA 5.1 (traceable inline measurement, 2nd ed. 2023); practice handbook with examples (2022); AIAG MSA.
- source-of-info: https://vda-qmc.de/wp-content/uploads/2024/03/White-Paper-Standard-VDA-5-24.pdf (publisher overview, 2024); DIN Media listing
- purchase: VDA QMC / DIN Media; price not recorded, checked 2026-11-08

### msa-reference-manual_aiag_2010
- cite: AIAG (2010). Measurement Systems Analysis (MSA) Reference Manual, 4th edition (MSA-4), June 2010 (status: current; errata issued)
- copyright: PW
- scope: Automotive core-tool manual on evaluating measurement systems: bias, linearity, stability, repeatability and reproducibility (gauge R&R by
  average-and-range and ANOVA methods), number of distinct categories (ndc), and attribute measurement systems.
  Widely quoted guidance (as reported in secondary sources, not read): %GRR under 10 % acceptable, 10–30 % conditional, over 30 % unacceptable; ndc ≥ 5.
- governs: measurement system acceptance in PPAP (IATF 16949 supply chains).
- related: VDA 5; ISO 22514-7; PPAP manual (P0-01); translations in several languages listed by AIAG.
- source-of-info: https://www.aiag.org/training-and-resources/manuals/details/MSA-4
- purchase: AIAG, USD 177 non-member / 60 member (single-user e-document or print), as reported by search 2026-11-08
- note: copies on document-sharing sites and a measuring-machine vendor's forum were seen in search results and not used (§ 4.3, § 5).

### iso-22514-7-capability-measurement-processes_iso_2026
- cite: ISO 22514-7:2026 Statistical methods in process management — Capability and performance — Part 7: Capability of measurement processes (3rd edition, published 2026-09-15, status: current)
- copyright: PW
- scope: Procedure to validate measuring systems and measurement processes, deciding whether a process meets the requirements of a specific task;
  acceptance criteria as capability figures (C_MS, C_MP) or capability ratios (Q_MS, Q_MP).
  Uses the GUM (ISO/IEC Guide 98-3) with a simplified way of stating and combining uncertainty components.
  Intended mainly for simple one-dimensional measurement processes in which implementation uncertainty dominates method and specification uncertainty;
  the 2021 public description states it is not suited to complex geometric characteristics (e.g. surface texture, position).
- governs: measurement process capability for production characteristics.
- related: replaces ISO 22514-7:2021 and its Amd 1:2024 (2nd ed.) and ISO 22514-7:2012 (1st ed.); VDA 5; ISO 14253-2.
- source-of-info: https://committee.iso.org/standard/89276.html ; https://evs.ee/en/iso-22514-7-2021
- purchase: ISO and national bodies; price not recorded, checked 2026-11-08

## ASME B89.7 measurement-uncertainty series (dimensional metrology; PW)

### asme-b89-7-3-1-decision-rules_asme_2001
- cite: ASME B89.7.3.1-2001 (R2024) Guidelines for Decision Rules: Considering Measurement Uncertainty in Determining Conformance to Specifications (status: current, stabilized maintenance)
- copyright: PW
- scope: Defines terminology and what a stated decision rule must address when accepting or rejecting product against a specification,
  so supplier and customer can agree on how uncertainty enters the decision; offers suggested rules
  (named in later literature and ILAC G8: acceptance / rejection zones, guard bands, simple acceptance, stringent and relaxed acceptance or rejection).
- governs: decision rules for dimensional (and other) conformance in the US practice; source of "zone" terminology used by ILAC G8.
- related: ISO 14253-1; JCGM 106; ILAC G8.
- source-of-info: https://www.asme.org/codes-standards/find-codes-standards/guideline-for-decision-rules-considering-measurement-uncertainty-in-determining-conformance-to-specifications
- purchase: ASME, PDF USD 37, checked 2026-11-08

### asme-b89-7-3-2-dimensional-uncertainty_asme_2007
- cite: ASME B89.7.3.2-2007 (R2021) Guidelines for the Evaluation of Dimensional Measurement Uncertainty (technical report, status: current)
- copyright: PW
- scope: Simplified guidance for evaluating dimensional measurement uncertainty consistent with the GUM, as a companion to B89.7.3.1 (from ASME catalogue text).
- governs: uncertainty budgets for dimensional measurements.
- source-of-info: https://cstools.asme.org/csconnect/CommitteePages.cfm?Committee=C36150000 (B89 Division 7 committee page; via search)
- purchase: ASME; price not recorded, checked 2026-11-08

### asme-b89-7-series-other_asme
- cite: ASME B89.7 series, other documents: B89.7.1 (guidelines for addressing measurement uncertainty in the development and application of ASME B89 standards);
  B89.7.2 (dimensional measurement planning); B89.7.3.3 (guidelines for assessing the reliability of dimensional measurement uncertainty statements);
  B89.7.4.1 (measurement uncertainty and conformance testing: risk analysis, technical report);
  B89.7.5-2006 (metrological traceability of dimensional measurements to the SI unit of length; same scope as ANSI/NCSL N509-2002).
  Editions and status as listed by ASME catalogue pages (not verified individually in this pass).
- copyright: PW
- scope: Together these cover how B89 standards treat uncertainty, measurement planning, how to check whether a stated uncertainty is credible,
  risk analysis of conformance tests (consumer/producer risk with process distributions), and the requirements for claiming SI traceability of dimensional results.
- governs: dimensional traceability claims (B89.7.5); reliability checks of uncertainty statements (B89.7.3.3); risk analysis (B89.7.4.1).
- source-of-info: WebSearch 2026-11-08 (asme.org catalogue PDFs, B89 Division 7 committee page)
- purchase: ASME; prices not recorded

## Reviews and research papers on uncertainty, conformity assessment and Bayesian metrology

### uncertainty-decision-making-conformity_pendrill_2014
- cite: Pendrill, L. R. (2014). Using measurement uncertainty in decision-making and conformity assessment. Metrologia 51(4):S206–S218. doi:10.1088/0026-1394/51/4/S206
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0
- read-copy: https://iopscience.iop.org/article/10.1088/0026-1394/51/4/S206/pdf (publisher version)
- found: 2026-11-08 OpenAlex "conformity assessment measurement uncertainty decision rule risk"
- areas: P0-06
- summary: Review (Metrologia focus issue on the GUM) of how uncertainty enters conformity decisions.
  Steps of conformity assessment; separating production (process) variation from measurement variation;
  limits on measurement capability (maximum permissible uncertainty, minimum capability, MSA-type ratios);
  probability-based risks of incorrect decisions (specific and global, percentage risk);
  extension to comparative, ordinal and categorical (dichotomous, multinomial) outcomes;
  and introducing costs to set an optimised, fit-for-purpose measurement uncertainty (decision-theoretic trade-off between measurement cost and cost of wrong decisions).
- concepts: conformity assessment; consumer/producer risk; maximum permissible uncertainty; capability ratio; optimised uncertainty;
  cost-based decision; categorical / ordinal measurement; Bayesian prior from process data.
- follow-up: Kuselman et al. "How many shades of grey are in conformity assessment due to measurement uncertainty?" (Metrologia); Pendrill 2007 NCSLI Measure.

## Traceability of length to the SI

### mise-en-pratique-metre_bipm_2026
- cite: CCL (Consultative Committee for Length) (2026). Mise en pratique for the definition of the metre in the SI. SI Brochure 9th edition (2019), Appendix 2, v1.2, 2026-06-19. BIPM.
- type: standard (CIPM/BIPM guidance)
- tier: T1
- copyright: OL:CC-BY-4.0 (BIPM site terms state CC BY 4.0 unless otherwise stated; no other statement in the document)
- read-copy: https://www.bipm.org/documents/20126/41489670/SI-App2-metre.pdf (publisher version)
- found: 2026-11-08 BIPM mises en pratique page
- areas: P0-06, P0-09
- summary: Top of the length traceability chain.
  States the 2018 definition of the metre (fixed c) and how it is realised: primary methods by direct (time of flight) and indirect (optical interferometry)
  measurement of light travel time, including the effect of the refractive index of air (phase vs group index, Edlén-type corrections, sensitivities at 20 °C),
  and secondary methods for dimensional nanometrology (silicon lattice parameter with x-ray interferometry or TEM, monoatomic silicon steps).
  Annex 2 lists typical uncertainty contributions in practical length realisation.
- concepts: realisation of the metre; primary method; secondary realisation; refractive index of air; group refractive index; standard frequencies;
  silicon lattice parameter; traceability to the SI.
- related: CCL-GD-MeP-1/-2/-3 (nanometrology guidance), BIPM "recommended values of standard frequencies" list.

## EMPIR EMUE project examples (Zenodo, CC-BY-4.0)

The EMPIR project 17NRM05 "Examples of Measurement Uncertainty Evaluation" (EMUE) published its compendium examples on Zenodo,
each with data and code; several were adopted into JCGM GUM-5:2026.
About 30 records were listed by a Zenodo query "EMUE" on 2026-11-08 (mass, gauge-block key comparison, conformity, traceability,
calibration GUM vs Bayesian, optical measurement, pixel/voxel effects and others); only the two below were read in this pass.

### pixel-voxel-uncertainty-emue_caebergs_2021
- cite: Caebergs, T.; Cox, M. (2021). Effect of considering a 2D or 3D image as a set of pixels or voxels on a computed quantity (EMUE-D5-1-PixelVoxelUncertainty, EMUE activity A2.3.1). Zenodo. doi:10.5281/zenodo.5027868
- type: report (project deliverable example, with data)
- tier: T1 (EMPIR project output)
- copyright: OL:CC-BY-4.0
- read-copy: https://zenodo.org/api/records/5027868/files/EMUE%20A2.3.1%20Pixellization.pdf/content (publisher version)
- found: 2026-11-08 OpenAlex "EMUE compendium examples measurement uncertainty evaluation"; Zenodo API q=EMUE
- areas: P0-06, P1-17, P1-07
- summary: Two examples of uncertainty arising from representing an object as a raster of pixels/voxels.
  (1) Area of a section outlined on a pixelised (CT-derived, medical) image: boundary pixel centres with rectangular ±1/2-pixel uncertainty,
  boundary fitted by parametric Fourier series, degree chosen with AICc/BIC, area and its uncertainty computed from the coefficients
  (this is the source of GUM-5:2026 example 11).
  (2) Nanoparticle height by AFM taken as the highest pixel: a probabilistic model of the pixel-size effect gives GUM-style uncertainty,
  a correction for individual particles and for the population (including missed particles), and a Bayesian-inversion alternative that corrects and evaluates together.
  Notes the trade-off: finer pixels improve the estimate but cost time and expose other instrument effects, and may not reduce total uncertainty.
  The applications are medical and nanometrology; the pixel/voxel discretisation model is geometric and transfers to industrial CT surface and size measurement.
- concepts: pixelisation / voxelisation uncertainty; rectangular distribution of boundary location; parametric Fourier boundary; AICc/BIC model selection;
  maximum-pixel bias; Bayesian inversion; resolution vs uncertainty trade-off.
- implementations-mentioned: data and LaTeX source on the Zenodo record (CSV, RData).
- follow-up: EMUE-D2-4-NanoparticleHeightMeasurements (doi:10.5281/zenodo.5027539).

### traceability-from-conformity-emue_greenwood_2021
- cite: Greenwood, J.; Bošnjaković, A.; Karahodžić, V.; Pedone, P.; Manta, F.; Cox, M. (2021). GUM-LPU uncertainty evaluation — importing measurement traceability from a conformity statement (EMUE-D2-5-TraceabilityFromConformity, activity A1.2.5). Zenodo. doi:10.5281/zenodo.4793471
- type: report (project deliverable example)
- tier: T1 (EMPIR project output; authors from an accreditation body, an NMI and accreditation bodies)
- copyright: OL:CC-BY-4.0
- read-copy: https://zenodo.org/api/records/4793471/files/EMUE_1_2_5.pdf/content (publisher version)
- found: 2026-11-08 Zenodo API q=EMUE
- areas: P0-06
- summary: How to carry traceability forward when an upstream result is only a conformity statement (an acceptance interval and a stated u or u_max)
  rather than a value with uncertainty, as ISO/IEC 17025:2017 annex A.2.3 allows.
  The imported information is modelled as a rectangular distribution over the acceptance interval combined with a normal dispersion,
  then propagated by LPU; worked examples compare statement forms (simple acceptance with u_max, guard-banded acceptance, conformance probability)
  and show which allow traceable propagation.
- concepts: traceability via conformity statements; acceptance interval; simple acceptance with u_max; rectangular + normal combination;
  imported uncertainty; target uncertainty.
- inputs/outputs: tolerance interval C, acceptance interval A, u or u_max, conformance probability → input PDF for a downstream budget.
- implementations-mentioned: MATLAB scripts for figures on the Zenodo record.

### expression-uncertainty-confidence-m3003_ukas_2024
- cite: UKAS (2024). M3003 The Expression of Uncertainty and Confidence in Measurement. Edition 6, March 2024. United Kingdom Accreditation Service.
- type: report (guidance document)
- tier: T2
- copyright: FR (© UKAS; free download from ukas.com; no further terms stated in the document)
- read-copy: https://www.ukas.com/wp-content/uploads/2023/05/M3003-The-expression-of-uncertainty-and-confidence-in-measurement.pdf (publisher version)
- found: 2026-11-08 WebSearch "UKAS M3003 ..."
- areas: P0-06
- summary: Practical GUM implementation guide for calibration and testing laboratories (106 pages).
  Type A and Type B evaluation, reporting, a step-by-step procedure, and appendices on CMC, coverage factor with a single dominant Type A input
  or a single dominant Type B (e.g. rectangular) input, measurement equations, typical error sources by field (including dimensional calibration, appendix H),
  worked examples, uncertainty over a range of values, conformity with specification (appendix M), uncertainty of test results,
  comparison of independent results by the E_n ratio, and relative input quantities.
- concepts: dominant-contributor coverage factors; E_n ratio; uncertainty over a range; conformity assessment; dimensional error sources;
  measurement equation; CMC.
- related: UKAS LAB 12 (uncertainty in testing), UKAS LAB 48 (decision rules and statements of conformity) — not read.

### gum-compliant-virtual-experiments_wubbeler_2022
- cite: Wübbeler, G.; Marschall, M.; Kniel, K.; Heißelmann, D.; Härtig, F.; Elster, C. (2022). GUM-Compliant Uncertainty Evaluation Using Virtual Experiments. Metrology 2(1):114–127 (article 8). doi:10.3390/metrology2010008
- type: journal
- tier: T1
- copyright: OL:CC-BY (as listed by OpenAlex); access from this agent: BW (HTTP 403)
- read-copy: none; summary from the abstract in OpenAlex metadata only
- found: 2026-11-08 OpenAlex "Bayesian uncertainty evaluation GUM measurement models guidance" (filter open_access)
- areas: P0-06, P1-17, P1-01
- summary: (from the abstract) A virtual experiment is a numerical model that produces simulated data mimicking a real measurement.
  The paper asks when results of such a simulation can serve as the uncertainty evaluation of the real experiment under the GUM.
  It shows that under specific assumptions on model structure and data variance, a virtual experiment plus Monte Carlo yields an evaluation consistent with GUM Supplement 1;
  in general it does not, though virtual experiments still help make an uncertainty analysis more reliable.
  Illustrated with simple generic examples and a virtual-CMM case study.
- concepts: virtual experiment; digital twin of a measurement; GUM-S1 compliance; Monte Carlo; simulation-based uncertainty.
- follow-up: manual download for full reading; relevant to simulation-based CT uncertainty (P0-07, P1-01, P1-17).

### task-specific-uncertainty-coordinate-measurement_wilhelm_2001
- cite: Wilhelm, R. G.; Hocken, R.; Schwenke, H. (2001). Task Specific Uncertainty in Coordinate Measurement. CIRP Annals 50(2):553–563. doi:10.1016/S0007-8506(07)62995-3
- type: journal (CIRP keynote review)
- tier: T1
- copyright: PW
- read-copy: none (closed access per OpenAlex)
- found: 2026-11-08 OpenAlex "task-specific measurement uncertainty coordinate measuring machine"
- areas: P0-06, P0-07
- summary: (from bibliographic metadata only; not read) CIRP keynote reviewing methods to determine task-specific uncertainty of CMM measurements;
  about 200 citations in OpenAlex, the most-cited source found for this topic.
- follow-up: forward citations (OpenAlex cites:W2034456101) in the snowball pass.

## Precision, trueness and top-down uncertainty (ISO; PW)

### iso-5725-accuracy-trueness-precision_iso
- cite: ISO 5725 series — Accuracy (trueness and precision) of measurement methods and results: Part 1 general principles and definitions; Part 2 basic method for repeatability and reproducibility (ISO 5725-2:2025, current; replaces ISO 5725-2:2019, withdrawn 2025-12-18); Part 3 intermediate precision and alternative designs; Part 4 trueness; Part 5 alternative methods for precision; Part 6 use in practice. Current editions of parts 1, 3–6 not verified in this pass.
- copyright: PW
- scope: Part 2 (per the public description): detailed practical basic method for estimating repeatability and reproducibility of a standardised method
  from a balanced uniform-level interlaboratory (collaborative) experiment, for methods giving a single result on a continuous scale;
  can also give preliminary precision for non-standardised methods. The series defines trueness, precision, repeatability and reproducibility conditions.
- governs: precision data (s_r, s_R) and bias estimates used for top-down uncertainty and for interlaboratory comparisons.
- related: ISO 21748; VIM precision terms; ASTM E691 (US counterpart, not checked).
- source-of-info: https://genorma.com/en/standards/iso-5725-2-2019 ; https://committee.iso.org/es/sites/isoorg/contents/data/standard/07/16/71615.html
- purchase: ISO and national bodies; price not recorded, checked 2026-11-08

### iso-21748-reproducibility-uncertainty_iso_2017
- cite: ISO 21748:2017 Guidance for the use of repeatability, reproducibility and trueness estimates in measurement uncertainty evaluation (2nd edition, status: current)
- copyright: PW
- scope: How to evaluate measurement uncertainty from ISO 5725-2 collaborative-study data and compare it with uncertainty from formal propagation.
  Applies to all fields; excludes using repeatability data without reproducibility data; assumes significant systematic effects are corrected;
  does not cover ISO 5725-3 intermediate-precision models; recommendations are guidance and other approaches remain acceptable.
- governs: top-down uncertainty from method-performance data.
- related: replaces ISO 21748:2010 (and ISO/TS 21748:2004); ILAC G17; Eurachem QUAM.
- source-of-info: https://www.sis.se/en/produkter/metrology-and-measurement-physical-phenomena/general/iso217482017
- purchase: SIS, PDF 2 235 SEK (38 pages), checked 2026-11-08

