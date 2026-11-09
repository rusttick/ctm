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


## Snowball pass (2026-11-09)

### Task-specific uncertainty for coordinate measurement (forward citations of Wilhelm 2001 and related)

### uncertainty-complex-surfaces-cmm_vrba_2015
- cite: Vrba, I.; Palenčár, R.; Hadžistević, M.; Štrbac, B.; Spasić-Jokić, V.; Hodolič, J. (2015). Different Approaches in Uncertainty Evaluation for Measurement of Complex Surfaces Using Coordinate Measuring Machine. Measurement Science Review 15(3):111–118. doi:10.1515/msr-2015-0017
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND (per OpenAlex)
- read-copy: https://sciendo.com/pdf/10.1515/msr-2015-0017 (publisher version; library/uncertainty-complex-surfaces-cmm_vrba_2015.pdf)
- found: 2026-11-09 OpenAlex forward citations of task-specific-uncertainty-coordinate-measurement_wilhelm_2001 (cites:W2034456101)
- areas: P0-06
- summary: Compares two ways to estimate the uncertainty of CMM scanning measurements of a complex (freeform-like) industrial workpiece.
  Approach 1 decomposes the complex surface into primitives (sphere, torus) and estimates uncertainty on those;
  approach 2 treats the complex surface as one unknown quantity.
  Type A from a Taguchi-designed experiment (five factors: scanning speed, point density, probe configuration, scanning direction, part position);
  Type B from machine specification (MPE) and temperature effects. Reviews the ISO 15530 routes and calibrated-workpiece / modular freeform gauge ideas.
- concepts: task-specific uncertainty; complex / freeform surfaces; decomposition into primitives; Taguchi design of experiments; Type A / Type B; MPE-based Type B.
- inputs/outputs: repeated CMM scans under designed factor variation + machine specification + temperatures → combined and expanded uncertainty per characteristic.
- materials/conditions: industrial workpiece measured on a CMM in scanning mode.
- reported-results: Type A standard uncertainties from 0.65 µm to 6.47 µm across tasks; total Type B about 0.4 µm (as stated).
- stated-limitations: experimental approach only; authors state future work on simulation methods.
- follow-up: Savio & De Chiffre calibrated freeform workpieces / modular freeform gauge (cited); ISO 15530 series (in this area).

### bayesian-part-quality-multistage_papananias_2019
- cite: Papananias, M.; McLeay, T. E.; Mahfouf, M.; Kadirkamanathan, V. (2019). A Bayesian framework to estimate part quality and associated uncertainties in multistage manufacturing. Computers in Industry 105:35–47. doi:10.1016/j.compind.2018.10.008
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (stated on the article)
- read-copy: http://bura.brunel.ac.uk/bitstream/2438/29790/1/FullText.pdf (Brunel repository copy of the CC-BY published version; library/bayesian-part-quality-multistage_papananias_2019.pdf)
- found: 2026-11-09 OpenAlex forward citations of task-specific-uncertainty-coordinate-measurement_wilhelm_2001
- areas: P0-06, P1-17
- summary: Builds a Bayesian linear regression model that predicts final-inspection results (comparative coordinate measurement) and their uncertainty
  from in-process measured coordinates in a multistage manufacturing line; compared with an ANOVA-based analysis and a neural-network model.
  Two case studies on flatness evaluation; the posterior predictive distribution supplies the uncertainty of the predicted characteristic.
- concepts: Bayesian linear regression; posterior predictive distribution; multistage manufacturing process (MMP); metrology informatics; comparative coordinate measurement; flatness.
- inputs/outputs: in-process probe coordinates + calibration set of final inspections → predicted characteristic value with uncertainty.
- materials/conditions: machined metallic parts; flatness tolerance evaluation; comparator (gauging) system as reference.
- reported-results: predictions "compared well" with comparator measurements; Bayesian and neural-network models gave similar results (as stated).
- stated-limitations: case studies on flatness only; part of a larger system still to be developed.
- follow-up: Forbes 2006 "Measurement uncertainty and optimized conformance assessment" (Measurement 39:808); Forbes 2013 "Uncertainty associated with form assessment in coordinate metrology" (IJMQE 4:17); Papananias et al. 2017 Precision Engineering 49:440.

### task-oriented-uncertainty-cmm-gps_cheng_2018
- cite: Cheng, Y.; Wang, Z.; Chen, X.; Li, Y.; et al. (2018). Evaluation and Optimization of Task-oriented Measurement Uncertainty for Coordinate Measuring Machines Based on Geometrical Product Specifications. Applied Sciences 9(1):6. doi:10.3390/app9010006
- type: journal
- tier: T1
- copyright: OL:CC-BY (per OpenAlex); access from this agent: BW (mdpi.com)
- read-copy: none; summary from the OpenAlex abstract only
- found: 2026-11-09 OpenAlex forward citations of task-specific-uncertainty-coordinate-measurement_wilhelm_2001 (also a seed-digest lead)
- areas: P0-06
- summary: (from the abstract) GPS-based model for the task-oriented uncertainty of CMM evaluation of size and geometrical deviations;
  proposes a systematic optimisation step for when the initial evaluation overestimates the uncertainty;
  demonstrated on diameter, flatness and perpendicularity examples.
- concepts: task-oriented uncertainty; GPS; overestimation and optimisation of uncertainty budgets; size and geometrical deviations.
- follow-up: manual download for full reading.

### statistical-point-cloud-uncertainty_senin_2021
- cite: Senin, N.; Catalucci, S.; Moretti, M.; Leach, R. K. (2021). Statistical point cloud model to investigate measurement uncertainty in coordinate metrology. Precision Engineering 70:44–62. doi:10.1016/j.precisioneng.2021.01.008
- type: journal
- tier: T1
- copyright: OL (open access per OpenAlex; AAM CC-BY-NC-ND in the Nottingham repository); access from this agent: BW
- read-copy: none (Nottingham worktribe returned a challenge page, HTTP 403; ScienceDirect is a known bot wall)
- found: 2026-11-09 OpenAlex search "uncertainty associated with form assessment in coordinate metrology" (snowball from Papananias 2019 references)
- areas: P0-06, P1-17
- summary: (from title and bibliographic metadata only; not read) a statistical model of measured point clouds used to study measurement uncertainty in coordinate metrology;
  point-cloud-based, so it may transfer to CT surface point clouds (to be checked on reading).
- follow-up: manual download (Nottingham repository AAM); a Padova copy exists but Padova files need a university login (RW).

### optimized-conformance-assessment_forbes_2006
- cite: Forbes, A. B. (2006). Measurement uncertainty and optimized conformance assessment. Measurement 39(9):808–814. doi:10.1016/j.measurement.2006.04.007
- type: journal
- tier: T1
- copyright: PW
- read-copy: none
- found: 2026-11-09 Crossref/OpenAlex, backward reference of bayesian-part-quality-multistage_papananias_2019
- areas: P0-06
- summary: (from bibliographic metadata only) NPL paper on choosing acceptance limits to optimise conformance decisions given measurement uncertainty and costs;
  56 citations in OpenAlex; cited in the conformity-assessment literature alongside JCGM 106.

### virtual-cmm-design-testing_hu_2012
- cite: Hu, Y.; Yang, Q.; Sun, X. (2012). Design, Implementation, and Testing of Advanced Virtual Coordinate-Measuring Machines. IEEE Transactions on Instrumentation and Measurement 61(5):1368–1376. doi:10.1109/TIM.2011.2175828
- type: journal
- tier: T1
- copyright: FR (repository copy; "Copyright 2011 IEEE", made available through the Brunel open-access fund; BURA: all rights reserved unless otherwise indicated)
- read-copy: http://bura.brunel.ac.uk/bitstream/2438/6340/6/Fulltext.pdf (repository copy; library/virtual-cmm-design-testing_hu_2012.pdf)
- found: 2026-11-09 OpenAlex "virtual coordinate measuring machine uncertainty" (is_oa); seed-digest lead "Hu 2011 (Brunel)"
- areas: P0-06, P1-17
- summary: Academic virtual CMM (AVCMM): modular software that models the machine and workpiece, simulates machine errors and probing,
  computes features, and evaluates task-specific uncertainty by Monte Carlo before or after a real measurement.
  Error data for the simulation come from experiments and from FEA. Validated against a calibrated ring gauge measured at 20 set-ups on a physical CMM,
  using the ISO/TS 15530-4 style plausibility test |y − y_cal| / sqrt(U_cal² + U²) ≤ 1 on set-up means and on individual results.
- concepts: virtual CMM; Monte Carlo task-specific uncertainty; error simulation; validation of uncertainty-evaluating software; plausibility criterion (E_n-like ratio); ISO/TS 15530-4.
- inputs/outputs: machine error model + workpiece model + inspection plan → simulated measurement results and coverage interval per task.
- materials/conditions: ring gauge bore (calibrated 38.13735 mm, U_cal = 0.09 µm, k = 2); temperature-controlled lab, results corrected to 20 °C.
- reported-results: plausibility criterion met for 18 of 20 set-ups (90 %, against a nominal 95 %); simulated spread 1.6 µm vs measured 1.1 µm standard deviation (as stated).
- stated-limitations: prototype omits some uncertainty sources; one set-up deviated (possible form deviation, probing-direction mismatch, unmodelled contributors).
- follow-up: ISO/TS 15530-4 (in this area); Trenk et al. / PTB virtual CMM literature (cited as [16]).

### virtual-cmm-advanced_hu_2010
- cite: Hu, Y. (2010). Investigation and development of an advanced virtual coordinate measuring machine. PhD thesis, Brunel University, School of Engineering and Design.
- type: thesis-phd
- tier: T2
- copyright: FR (BURA: all rights reserved unless otherwise indicated)
- read-copy: https://bura.brunel.ac.uk/bitstream/2438/7507/1/FulltextThesis.pdf (thesis repository; library/virtual-cmm-advanced_hu_2010.pdf)
- found: 2026-11-09 OpenAlex "virtual coordinate measuring machine uncertainty" (is_oa)
- areas: P0-06, P1-17
- summary: Thesis behind virtual-cmm-design-testing_hu_2012, kept because it adds detail the paper lacks:
  multitier architecture (CMM and workpiece modelling, error simulation, inspection simulation, feature calculation, uncertainty evaluation, 3D view),
  a collision/contact detection engine, deriving error parameters from FEA as well as experiments, several Monte Carlo options,
  and principles for using a virtual instrument for planning and for post-hoc uncertainty statements.
- concepts: AVCMM; Monte Carlo method options; FEA-derived error maps; inspection planning by simulated uncertainty; operator training.
- stated-limitations: prototype; validation on a limited set of artefacts.

### Decision rules: laboratory-association guidance (snowball from ILAC G8 and Eurachem compliance guide)

### decision-rules-conformity-eurolab-tr1_eurolab_2017
- cite: Silva Ribeiro, Á.; Gölze, M.; EUROLAB TCQA (2017). Decision rules applied to conformity assessment. EUROLAB Technical Report No. 1/2017 (dated January / November 2017), 14 pp. EUROLAB aisbl, Brussels.
- type: report
- tier: T3
- copyright: FR (free download; no licence stated)
- read-copy: https://eurolab-d.de/files/eurolab_technical_report_no.1-decision_rules_applied_to_conformity_assessment-2017_final.pdf (copy hosted by EUROLAB-Deutschland, the German EUROLAB member; the eurolab.org page lists the report but its download is a script button); also read: EUROLAB "Cook Book" Doc No. 8 rev. 2018 "Determination of conformance with specifications using measurement uncertainties – possible strategies" (https://www.eurolab.org/_files/ugd/4ce1e3_eca8a6aae4fd4f579181eb537670070b.pdf), a 4-page condensed version of the same content, not entered separately
- found: 2026-11-09 WebSearch, backward reference of uncertainty-compliance-assessment_williams_2021 and decision-rules-statements-conformity_ilac_2019 (both cite it as other decision-rule guidance)
- areas: P0-06, P0-05
- summary: Short report that frames conformity decisions as hypothesis tests with supplier's risk α (type I) and consumer's risk β (type II) and the cost view of Pendrill 2007.
  Lists the steps of a conformity procedure (measurand, estimate, u(y) and U, tolerance limit(s), acceptance/rejection zones and guard band, decision rule).
  Gives closed-form Gaussian decision rules for: a single upper or lower limit without guard band (accept if conformance probability Pc ≥ 1 − α);
  single limit with a guard band G_U = T_U ∓ u(y)·Φ⁻¹(1 − α) for guarded acceptance / rejection (and the common shortcut G = T ∓ U95);
  a two-sided tolerance interval with and without guard bands. Recommends guard bands when the uncertainty is fixed and a per-result probability test when uncertainty varies between results.
- concepts: decision rule; acceptance zone; rejection zone; guard band; guarded acceptance; guarded rejection; conformance probability Pc; type I / type II error; supplier's / consumer's risk; in dubio pro reo (99.9 % example from JCGM 106).
- inputs/outputs: y, u(y), tolerance limit(s), chosen α → accept / reject and Pc, or acceptance limits.
- stated-limitations: assumes the measurand's PDF is Gaussian (central-limit argument); per-item (specific) risk only, no prior process distribution.
- notes: some worked examples contain inconsistent numbers between text and formula (e.g. a lower limit stated as 20 kN but 22 used in the calculation; a "lower limit" used as an upper limit in the guard-band example) — observed while reading, recorded as a fact about the document.
- follow-up: Pendrill 2007 (NCSLI Measure; cost model); EUROLAB leaflet "Decision rules for laboratories' customers"; EUROLAB TR 1/2007 "Measurement uncertainty revisited: alternative approaches to uncertainty evaluation".

### measurement-uncertainty-conformity-legal-metrology_oiml_2017
- cite: OIML (2017). OIML G 19:2017 (E) The role of measurement uncertainty in conformity assessment decisions in legal metrology. International Organization of Legal Metrology (TC 3/SC 5 Project Group 2), 72 pp.
- title-orig: (French title) Le rôle de l'incertitude de mesure dans les décisions pour l'évaluation de la conformité en métrologie légale
- type: standard (international guide, informative)
- tier: T1
- copyright: FR (free download from OIML; no licence stated)
- read-copy: https://www.oiml.org/en/files/pdf_g/g019-e17.pdf (publisher version; library/measurement-uncertainty-conformity-legal-metrology_oiml_2017.pdf)
- found: 2026-11-09 WebSearch, follow-up lead from P0-05 (iso-iec-17025 decision-rule notes) and citations in ILAC G17
- areas: P0-06, P0-07
- summary: Guidance to OIML committees on bringing measurement uncertainty into conformity decisions for measuring instruments (type evaluation and verification),
  i.e. deciding whether an instrument's error of indication is within its maximum permissible error (MPE).
  Covers error versus uncertainty, PDFs and probability of conformity, specific risks and decision rules (guarded acceptance, shared risk),
  decisions that do not explicitly use uncertainty, how to set MPEs and accuracy classes with uncertainty in mind, and suggested text for OIML Recommendations.
  Defines a maximum permissible uncertainty of the error of indication MPU_EI = f_EI·MPE with f_EI usually 1/3 or 1/5 (1/f_EI = test uncertainty ratio);
  stresses that U_EI covers the whole test set-up and environment, not only the standard.
  Annexes: coexistence of error and uncertainty (calibration vs verification), Z-table use, worked uncertainty and risk examples (pressure instrument), measurement capability index C_m, uncertainty for conformity-tested instruments in later use.
- concepts: error of indication (EI); MPE; maximum permissible uncertainty (MPU); test uncertainty ratio (TUR); shared risk; guard band; probability of conformance / false acceptance; C_m; type evaluation; verification.
- inputs/outputs: measured error of indication with U_EI, MPE, risk level → pass/fail and conformance probability; guard-banded MPE limits when u_EI is constant.
- reported-results: worked example: MPE 600 Pa, u_EI 105 Pa at 1 MPa, 5 % consumer's risk (as stated in the guide).
- stated-limitations: informative guide aimed at OIML documents; expected to become an OIML Document later.
- follow-up: OIML D 30 (refers to G 19); JCGM 106; reference [20] (MPU usage) and [17] (1/3–1/5 ratio origin) in the guide's list.

### VDI/VDE 2617 — task-specific CMM uncertainty parts (PW; recorded from VDI's public detail pages and contents previews, § 4.4)

### vdi-vde-2617-7-cmm-uncertainty-simulation_vdi_2008
- cite: VDI/VDE 2617 Blatt 7:2008-09 Genauigkeit von Koordinatenmessgeräten — Kenngrößen und deren Prüfung — Ermittlung der Unsicherheit von Messungen auf Koordinatenmessgeräten durch Simulation / Accuracy of coordinate measuring machines — Characteristics and their checking — Estimation of measurement uncertainty of coordinate measuring machines by means of simulation (status: current; 15 pp.; de/en). A revision project is listed by VDI with a possible publication date of 2027-08.
- copyright: PW
- scope: Framework conditions for determining CMM measurement uncertainty by simulation, covering instrument, workpiece, measurement task, measurement strategy and environment.
  Aims to harmonise the basic procedure without restricting technical realisation; recommends measures that make the procedure transparent to the user
  and describes methods by which the user can check the simulation. The preview's introduction states that a classical uncertainty budget is very laborious or impossible for most CMM tasks,
  and that task-specific uncertainty must be considered for conformity decisions per DIN EN ISO 14253-1.
  The VDI revision project lists planned changes: updated influence quantities, evaluation of results via the E_n factor, presenting uncertainty in DCC-compatible formats,
  aligning terms with VIM and GUM, restricting the guideline to Monte Carlo or delimiting it from other methods, updated references.
- governs: simulation-based (virtual CMM) task-specific uncertainty and its verification by the user.
- related: ISO/TS 15530-4 (iso-ts-15530-4-simulation_iso_2008); VDI/VDE 2617 Blatt 8 and Blatt 11; JCGM 101; gum-compliant-virtual-experiments_wubbeler_2022; DCC (P0-12).
- source-of-info: https://www.vdi.de/mitgliedschaft/vdi-richtlinien/details/vdivde-2617-blatt-7-genauigkeit-von-koordinatenmessgeraeten-kenngroessen-und-deren-pruefung-ermittlung-der-unsicherheit-von-messungen-auf-koordinatenmessgeraeten-durch-simulation-1 ; contents preview https://www.vdi.de/fileadmin/pages/vdi_de/redakteure/richtlinien/inhaltsverzeichnisse/1468557.pdf ; revision project page …/details/vdivde-2617-blatt-7-…-durch-simulation
- purchase: VDI / DIN Media, from EUR 71.70 incl. VAT, checked 2026-11-09

### vdi-vde-2617-8-test-process-suitability-cmm_vdi_2018
- cite: VDI/VDE 2617 Blatt 8:2018-10 Genauigkeit von Koordinatenmessgeräten — Kenngrößen und deren Prüfung — Prüfprozesseignung von Messungen mit Koordinatenmessgeräten / Test process suitability of measurements with coordinate measuring machines (status: current; 47 pp.; de/en; corrigendum Berichtigung 2019-08; earlier edition 2006)
- copyright: PW
- scope: Procedure to demonstrate test process suitability (Prüfprozesseignung) of CMM measurements (tactile and optical sensors) by comparing the determined measurement uncertainty with the feature tolerance.
  Individual uncertainties and their suitability indices are tabulated and combined into one overall suitability index; the tables come as a spreadsheet with examples on CD-ROM.
  Considers ISO/IEC Guide 98-3, ISO 14253-1, ISO 14253-2 and ISO 15530-3. Applies to time-stable measurement processes and parts from stable, controlled production (repeat measurements possible);
  transferable to other measuring systems. Explicitly not a basis for accept/reject decisions (those follow decision rules such as ISO 14253-1) and not for CMM acceptance/reverification tests.
  The preview explains that measurement uncertainty reduces the usable manufacturing tolerance (drawing tolerance minus uncertainty), and that VDA Volume 5 is the related ratio-based approach.
- governs: uncertainty-to-tolerance ratio (suitability) for a CMM measurement task; matching measurement and manufacturing processes.
- related: VDI/VDE 2630 Blatt 2.1 (same approach for CT; P0-07); vda5-measurement-test-processes_vda_2021; iso-22514-7-capability-measurement-processes_iso_2026; ISO 15530-3.
- source-of-info: https://www.vdi.de/mitgliedschaft/vdi-richtlinien/details/vdivde-2617-blatt-8-genauigkeit-von-koordinatenmessgeraeten-kenngroessen-und-deren-pruefung-pruefprozesseignung-von-messungen-mit-koordinatenmessgeraeten ; contents preview https://www.vdi.de/fileadmin/pages/vdi_de/redakteure/richtlinien/inhaltsverzeichnisse/2858037.pdf ; https://www.dinmedia.de/en/technical-rule/vdi-vde-2617-blatt-8/290801485
- purchase: VDI / DIN Media, from EUR 138.30 incl. VAT, checked 2026-11-09

### vdi-vde-2617-11-cmm-uncertainty-budgets_vdi_2011
- cite: VDI/VDE 2617 Blatt 11:2011-03 Genauigkeit von Koordinatenmessgeräten — Kenngrößen und deren Prüfung — Ermittlung der Unsicherheit von Messungen auf Koordinatenmessgeräten durch Messunsicherheitsbilanzen / Determination of the uncertainty of measurement for coordinate measuring machines using uncertainty budgets (status: current; 36 pp.; de/en; former edition: draft 2009-07, German only)
- copyright: PW
- scope: Simplified analytical (GUM Type B) procedure for task-specific CMM uncertainty using a mathematical model of each measurement task and uncertainty budgets, based on DIN V ENV 13005 (GUM) and DIN 1319-4.
  Intended where Blatt 7 (simulation software) or Blatt 8 / ISO 15530-3 (calibrated workpiece) cannot be applied, and to identify the contribution of each influence quantity (e.g. to optimise the number and arrangement of points).
  Applies to measurands whose best estimate is a mean, i.e. Gaussian least-squares results (diameters, distances, angles, position, symmetry, coaxiality per ISO 1101);
  for extreme-value measurands (form, orientation, run-out) only when local form deviations are captured by a high point density.
  As a rule, the simplified procedure overestimates the uncertainty; refining it costs more effort; whether that is needed can be judged by the uncertainty-to-tolerance ratio of Blatt 8.
  Symbols in the preview include the MPE E_MPE = A + L/K, distribution factors b_i, sensitivity coefficients c_i.
- governs: analytical uncertainty budgets for CMM tasks; results usable for ISO 14253-1 decisions and test process suitability.
- related: DIN 1319-4 (din-1319-series_din); VDI/VDE 2617 Blatt 7 and 8; ISO 14253-2 (PUMA); ISO 10360-2.
- source-of-info: https://www.vdi.de/mitgliedschaft/vdi-richtlinien/details/vdivde-2617-blatt-11-genauigkeit-von-koordinatenmessgeraeten-kenngroessen-und-deren-pruefung-ermittlung-der-unsicherheit-von-messungen-auf-koordinatenmessgeraeten-durch-messunsicherheitsbilanzen ; contents preview https://www.vdi.de/fileadmin/pages/vdi_de/redakteure/richtlinien/inhaltsverzeichnisse/1725012.pdf
- purchase: VDI / DIN Media, from EUR 109.80 incl. VAT, checked 2026-11-09

### cmm-application-guideline-dkd-r-4-5_dkd_2023
- cite: DKD Technical Committee Length (Grimm, V.; Hageney, J.; Heißelmann, D.; et al.) (2023). Guideline DKD-R 4-5 Application of Coordinate Measuring Machines (CMMs). Edition 12/2023, Revision 0. Physikalisch-Technische Bundesanstalt, Braunschweig and Berlin. doi:10.7795/550.20240123
- type: report (accreditation application guideline of the German Calibration Service, published by PTB)
- tier: T1
- copyright: OL:CC-BY-NC-ND-3.0-DE (stated; commercial use of the contents in calibration laboratories explicitly allowed)
- read-copy: https://oar.ptb.de/files/download/681c53d853218de84f08e8f6 (PTB OAR, publisher version; library/cmm-application-guideline-dkd-r-4-5_dkd_2023.pdf)
- found: 2026-11-09 WebSearch "VDI/VDE 2617 Blatt 11 Messunsicherheitsbilanzen" (DKD-R 4-5 cites Blatt 11)
- areas: P0-06, P0-07, P0-05
- summary: Implements ISO/IEC 17025 for coordinate measuring systems (tactile, optical, laser tracker, photogrammetry and CT) in measuring rooms and on site.
  Lists accepted routes to measurement uncertainty: GUM / EA-4/02 / DKD-L 13-1 budgets; calibrated workpiece (ISO 15530-3, VDI/VDE 2617 Blatt 8); VDI/VDE 2617 Blatt 11 budgets;
  simulation per JCGM 101 and ISO/TS 15530-4 / VDI/VDE 2617 Blatt 7 (e.g. VCMM).
  Traceability: acceptance test per current standards; ILAC P10 allows internal calibration; calibration by a non-accredited provider only when no NMI or accredited lab offers it.
  Validity of results: alternative systems, repeats, known similar objects, correlation between characteristics, proficiency testing; intermediate checks with intervals adjusted by risk and after relocation or software release changes.
  Report minimum content, with test reports adding temperature and, where needed, conformity statement with specification and decision rule.
  Gives a scope-of-service table with MPE specifications and example expanded uncertainties per instrument type, including a CT example (E(TS),MPE = 5 µm + 20·10⁻⁶·l per VDI/VDE 2617-13; U = 4.5 µm at 10 mm, 6.5 µm at 85 mm, CFRP ball bar).
- concepts: good laboratory practice for CMMs; routes to task-specific uncertainty; intermediate check; metrological traceability of CMMs; validity of results; report minimum content; decision rule statement.
- inputs/outputs: (organisational) — requirements on procedures and records.
- stated-limitations: deviations allowed with accreditation-body agreement where technically justified.
- follow-up: DKD-L 13-1 (DKD uncertainty guide); ISO/TS 17865 (cited); ISO/TS 23165 (cited); VDI/VDE 2627 (measuring rooms).

### DKD uncertainty guides (German Calibration Service, published by PTB; all OL:CC-BY-NC-ND-3.0-DE with commercial use of contents in laboratories explicitly allowed)

### praxisgerechte-messunsicherheit-dkd-l-13-1_dkd_2012
- cite: DKD Fachausschuss Messunsicherheit (2012/2019). Leitfaden DKD-L 13-1 Praxisgerechte Ermittlung der Messunsicherheit. Ausgabe 02/2012, Revision 1 (2019). PTB, Braunschweig und Berlin. doi:10.7795/550.20191105
- title-orig: Praxisgerechte Ermittlung der Messunsicherheit (English: Practical determination of measurement uncertainty)
- lang: de
- type: report (accreditation guide)
- tier: T1
- copyright: OL:CC-BY-NC-ND-3.0-DE
- read-copy: https://oar.ptb.de/files/download/681c524b53218de84f08e7af (PTB OAR; library/praxisgerechte-messunsicherheit-dkd-l-13-1_dkd_2012.pdf)
- found: 2026-11-09 WebSearch "DKD-L 13-1 Leitfaden Messunsicherheit" (cited by cmm-application-guideline-dkd-r-4-5_dkd_2023 as an accepted uncertainty route)
- areas: P0-06
- summary: German practical guide to GUM uncertainty budgets for calibration laboratories, aimed at simplifying the work without leaving the GUM.
  Steps: model building with sub-models, sum/difference and product/quotient models, knowledge about input quantities, identifying and quantifying influence quantities,
  single-point and multi-point calibration budgets, visualising the budget, expanded uncertainty, self-defined specifications, visualising the calibration result,
  stating a single value or one uncertainty for a range. States that the expanded uncertainty is needed for conformity decisions (DIN EN ISO 14253) and test-process suitability (VDA 5).
  Annexes: moments of distributions, analytical and numerical sensitivity coefficients, simplification by fixing environmental conditions or by correction factors,
  decomposition of a difficult model into sub-models, deviations from calibration conditions, self-defined specifications for uncorrected estimates.
- concepts: Messunsicherheitsbilanz (uncertainty budget); Untermodell (sub-model); Empfindlichkeitskoeffizient (sensitivity coefficient); Einflussgröße (influence quantity);
  erweiterte Messunsicherheit; Überdeckungswahrscheinlichkeit (coverage probability); eigendefinierte Spezifikation (self-defined specification); Einwertangabe.
- follow-up: DKD-L 13-2 and DKD-L 13-3 (below); DAkkS-DKD-5 / DAkkS 71 SD 0 025 (certificate wording).

### validation-uncertainty-budgets-dkd-l-13-2_dkd_2020
- cite: DKD Technical Committee Measurement Uncertainty (2020). Guide DKD-L 13-2 Validation of measurement uncertainty budgets. Edition 10/2020. PTB, Braunschweig and Berlin. doi:10.7795/550.20211118
- type: report (accreditation guide)
- tier: T1
- copyright: OL:CC-BY-NC-ND-3.0-DE
- read-copy: https://oar.ptb.de/files/download/681c535e53218de84f08e870 (PTB OAR, English edition; library/validation-uncertainty-budgets-dkd-l-13-2_dkd_2020.pdf)
- found: 2026-11-09 PTB DKD Technical Committee 13 page (link list)
- areas: P0-06, P0-11
- summary: Checklist for validating (and documenting the validation of) an uncertainty evaluation, both for the best measurement uncertainty within a CMC and for the uncertainty stated for an actual measurement.
  Check areas: formal items, measurand, measuring process, equipment, modelling, sensitivity coefficients, uncertainty analysis, correlations, budget, effective degrees of freedom, presentation of results,
  and, for actual measurements, verification of the stated uncertainty. One checklist per measurand. Frames uncertainty budgets as QM documents that need validation before release, like software.
- concepts: validation of uncertainty budgets; CMC / best measurement uncertainty; effective degrees of freedom (Welch–Satterthwaite); correlation check; checklist-based validation record.
- inputs/outputs: an uncertainty budget and its documentation → validation record.

### rounding-results-uncertainties-dkd-l-13-3_dkd_2021
- cite: DKD Technical Committee Measurement Uncertainty (2021). Guide DKD-L 13-3 Rounding of Results and Measurement Uncertainties in Calibration Certificates. Edition 11/2021. PTB, Braunschweig and Berlin. doi:10.7795/550.20220114
- type: report (accreditation guide)
- tier: T1
- copyright: OL:CC-BY-NC-ND-3.0-DE
- read-copy: https://oar.ptb.de/files/download/681c537153218de84f08e87b (PTB OAR, English edition; also German and Spanish editions; library/rounding-results-uncertainties-dkd-l-13-3_dkd_2021.pdf)
- found: 2026-11-09 PTB DKD Technical Committee 13 page
- areas: P0-06, P0-05
- summary: Rules for stating results: compute unrounded value and uncertainty, round the uncertainty to two significant digits, round the result value to the digit fixed by the rounded uncertainty,
  then state both; rounding per DIN EN ISO 80000-1:2013 Annex B rule B; examples for absolute and relative indications. Does not cover display readings, nominal values or intermediate values.
- concepts: rounding digit; significant digits of uncertainty; ISO 80000-1 rounding rule B; result value; digit accuracy.
- inputs/outputs: unrounded y and U → reported y ± U.

### uncertainty-quantisation-dkd-e-13-1_dkd_2020
- cite: Frieling, R.; Klonz, M.; Funck, T.; Fleischmann, P. M. (2020). Expert report DKD-E 13-1 Measurement uncertainty contribution in the quantisation of measurement values. Edition 10/2020 (approved 12/2019). PTB, Braunschweig and Berlin. doi:10.7795/550.20220715
- type: report (expert report; authors' views)
- tier: T1
- copyright: OL:CC-BY-NC-ND-3.0-DE
- read-copy: https://oar.ptb.de/files/download/681c538a53218de84f08e89d (PTB OAR, English edition; library/uncertainty-quantisation-dkd-e-13-1_dkd_2020.pdf)
- found: 2026-11-09 PTB DKD Technical Committee 13 page
- areas: P0-06, P1-17
- summary: Analyses the uncertainty contribution of quantisation in digitally indicating instruments, separating "scale uncertainty" (unknown position of the code transitions)
  from "rounding uncertainty", under ideal-quantiser assumptions (no missing codes, monotonic, negligible hysteresis, equal step width, calibrated offsets corrected).
  Convolving the two rectangular contributions gives a triangular distribution of width two quantisation steps, combined standard uncertainty about 0.41·(2a);
  a normal approximation (0.5·(2a)) slightly overestimates. Offered as an alternative view, not a binding replacement for the usual ±0.5 digit rectangular contribution.
- concepts: quantisation; code jump; scale uncertainty; rounding uncertainty; convolution of rectangular distributions; triangular distribution.
- inputs/outputs: quantisation step of a digital indication → standard uncertainty contribution.
- materials/conditions: worked on a digital voltmeter example; the reasoning concerns any quantised reading (relevance to grey-value and voxel quantisation is a transfer, not stated by the source).

### German national basics (DIN; PW)

### din-1319-series_din
- cite: DIN 1319 Grundlagen der Meßtechnik / Fundamentals of metrology — Teil 1:1995-01 Grundbegriffe (basic terms; 35 pp.); Teil 2:2005-10 Begriffe für Messmittel (terms for measuring equipment; 13 pp.);
  Teil 3:1996-05 Auswertung von Messungen einer einzelnen Meßgröße, Meßunsicherheit (evaluation of measurements of a single measurand, measurement uncertainty; 24 pp.; doi:10.31030/7204542);
  Teil 4:1999-02 Auswertung von Messungen; Meßunsicherheit (evaluation of measurements; uncertainty of measurement; 36 pp.; doi:10.31030/8036548). All listed as current by DIN Media on 2026-11-09.
- lang: de (Part 3 also as English translation)
- copyright: PW
- scope: Part 1 defines the basic terms of measurement (measurand, measured value, measurement deviation, etc.); Part 2 the terms for measuring instruments and their use.
  Part 3: determining the value and uncertainty of a single measurand from measurement data, directly measured or computed from other quantities by a known function; stated (secondary source) to apply also to computer-simulated measurements.
  Part 4: more general cases than Part 3, e.g. least-squares adjustment and joint evaluation of several measurands that are functions of other quantities.
  Part 4 is the basis (with the GUM) of VDI/VDE 2617 Blatt 11 (vdi-vde-2617-11-cmm-uncertainty-budgets_vdi_2011).
- governs: German terminology and evaluation rules for measurement results and uncertainty, pre-dating and alongside the German GUM adoption (DIN V ENV 13005, later DIN EN ISO/IEC Guide 98-3 / DIN SPEC 1333 not checked).
- related: Part 3 replaces DIN 1319-3:1983-08; Part 4 replaces DIN 1319-4:1985-12 (first issued as "Behandlung von Unsicherheiten bei der Auswertung von Messungen"); Part 1 earlier editions 1968, 1971, 1985; Part 2 earlier 1968, 1980.
- source-of-info: https://www.dinmedia.de/en/standard/din-1319-4/11195355 ; https://www.dinmedia.de/en/standard/din-1319-3/2742975 ; https://www.dinmedia.de/en/standard/din-1319-1/2440447 ; https://www.dinmedia.de/en/standard/din-1319-2/81716151 ; https://de.wikipedia.org/wiki/DIN_1319 (part contents, T4)
- purchase: DIN Media; Part 3 PDF EUR 97.40 (English translation EUR 122.10); Part 4 PDF EUR 119.20; checked 2026-11-09

### GPS uncertainty-related standards not covered in the seed pass (PW; recorded from free publisher previews and national portals)

### iso-14253-3-agreement-uncertainty-statements_iso_2011
- cite: ISO 14253-3:2011 GPS — Inspection by measurement of workpieces and measuring equipment — Part 3: Guidelines for achieving agreements on measurement uncertainty statements (1st edition as IS, 2011-04-15; confirmed 2021; status: current; 12 pp.; EN ISO adoption, STN EN ISO 14253-3:2011)
- copyright: PW
- scope: Guidelines and procedures to help customer and supplier reach agreement on a disputed measurement uncertainty statement under ISO 14253-1, avoiding costly disputes.
  The introduction explains that the common case is a customer questioning a supplier's uncertainty budget (or the measured value), the rarer case a supplier questioning the customer's budget after a rejection.
  Clause 4 starts with early agreement on the stated expanded uncertainty; the party that prepared the budget must justify its components.
- governs: resolution of disagreements about uncertainty budgets behind conformity decisions (who justifies what, in what order).
- related: replaces ISO/TS 14253-3:2002; ISO 14253-1, 14253-2, 14978, 17450-1/-2 (normative references).
- source-of-info: https://cdn.standards.iteh.ai/samples/53626/c9961fc668344f85bc0903ba0d6bb0ba/ISO-14253-3-2011.pdf (publisher preview via iTeh); https://normy.normoff.gov.sk/api/standard/?name=14253-3
- purchase: ISO and national bodies; price not recorded, checked 2026-11-09

### iso-ts-14253-4-functional-specification-limits_iso_2010
- cite: ISO/TS 14253-4:2010 GPS — Inspection by measurement of workpieces and measuring equipment — Part 4: Background on functional limits and specification limits in decision rules (1st edition; status: current per Slovak portal; 19 pp.; CEN ISO/TS 14253-4:2010)
- copyright: PW
- scope: Sets out the main assumptions behind the theoretically ideal decision rules of ISO 14253-1, why those rules must be the defaults,
  and what to consider before applying different decision rules. Applies to specifications in general GPS standards of ISO/TC 213: workpiece specifications (usually specification limits)
  and measuring-equipment specifications (usually maximum permissible errors).
- governs: rationale for the default GPS decision rule; relation between functional limits and specification limits.
- related: ISO 14253-1; ISO/TR 14253-6 (generalised rules); JCGM 106.
- source-of-info: https://www.evs.ee/en/cen-iso-ts-14253-4-2010 ; https://standards.iteh.ai/catalog/standards/cen/6884cfdc-5c7e-4190-9e2a-2712bbd8afd7/cen-iso-ts-14253-4-2010 ; https://normy.normoff.gov.sk/api/standard/?name=14253-4
- purchase: ISO and national bodies; price not recorded, checked 2026-11-09

### iso-ts-23165-cmm-test-uncertainty_iso_2006
- cite: ISO/TS 23165:2006 GPS — Guidelines for the evaluation of coordinate measuring machine (CMM) test uncertainty (1st edition; status: current per AFNOR listing)
- copyright: PW
- scope: Guidance on evaluating the test uncertainty of the ISO 10360-2 CMM acceptance / reverification test, as required by the ISO 14253-1 decision rule.
  Only contributors that pertain to the test itself enter the budget; the CMM's instrumental errors are what the test measures (probing error P, error of indication E) and are not test-uncertainty contributors.
  The tester is responsible for the test uncertainty (ISO 14253-1 principle that the party performing the measurement carries the uncertainty).
  Contents: test probing error; test of size (uncertainty contributors, graphical presentation of results); normative background annex; use of an alternative material standard of size; informative uncertainty-budget examples.
- governs: test uncertainty for CMM performance verification; the template that later "test value uncertainty" concepts (ISO 14253-5) and CT verification (ISO 10360-11, VDI/VDE 2630-1.3) follow.
- related: ISO 10360-2; ISO 14253-1; ISO 14253-5 (test value uncertainty); P0-07 (CT acceptance tests cite ISO/TS 23165 for test uncertainty).
- source-of-info: https://cdn.standards.iteh.ai/samples/24236/a05044682e10410d8f7810cc3a6209ae/ISO-TS-23165-2006.pdf (publisher preview via iTeh); https://www.boutique.afnor.org/en-gb/standard/iso-ts-231652006/geometrical-product-specifications-gps-guidelines-for-the-evaluation-of-coo/xs018110/112799
- purchase: ISO / AFNOR; price not recorded, checked 2026-11-09

### iso-14978-gps-measuring-equipment_iso_2018
- cite: ISO 14978:2018 GPS — General concepts and requirements for GPS measuring equipment (2nd edition; status: current; 54 pp. in STN EN ISO 14978:2019)
- copyright: PW
- scope: General requirements, calibration, and terms and definitions of characteristics of GPS measuring equipment (e.g. micrometers, callipers, gauge blocks, form-measuring instruments);
  the basis for standards on specific equipment and a tool for companies selecting relevant characteristics. Contents: design characteristics; metrological characteristics (resolution, digital step, error of indication,
  temperature-related and geometric characteristics); specification of metrological characteristics through MPE functions (constant, proportional, proportional-with-maximum);
  characteristic curves; calibration responsibilities of supplier and user and measurement uncertainty; data-sheet annex; informative annex on test uncertainty.
  Terms adopted from ISO/IEC Guide 99 (VIM), ISO/IEC Guide 98-4 (conformity) and ISO 14253-5.
- governs: how metrological characteristics and MPEs of measuring equipment are defined, specified and calibrated.
- related: replaces ISO 14978:2006 and Cor.1:2008; ISO 14253-1, -5, ISO/TR 14253-6; ISO/IEC Guide 98-3, 98-4, 99.
- source-of-info: https://normy.normoff.gov.sk/norma/128831/nahlad/ (free preview, 11 pp.)
- purchase: ISO and national bodies; price not recorded, checked 2026-11-09

### Evaluation of comparison data (KCRV, degrees of equivalence, consistency) — statistics side; CT/length comparison practice is in P0-07 and P0-09

### inconsistent-key-comparison-data_chunovkina_2013
- cite: Chunovkina, A. G.; Zviagin, N.; Burmistrova, N. (2013). Evaluation of inconsistent data of key comparisons of measurement standards. ACTA IMEKO 2(2):28–33. doi:10.21014/acta_imeko.v2i2.85
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0
- read-copy: https://acta.imeko.org/index.php/acta-imeko/article/download/IMEKO-ACTA-02%20%282013%29-02-06/174 (publisher version; library/inconsistent-key-comparison-data_chunovkina_2013.pdf)
- found: 2026-11-09 OpenAlex search "evaluation of key comparison data" (lead from P0-07 follow-up: Cox 2002, NMI comparison methodology)
- areas: P0-06, P0-07
- summary: VNIIM paper on key comparisons with inconsistent data. Classifies methods: consistent data → weighted-mean KCRV and degrees of equivalence (Cox 2002/2007);
  inconsistent data → additional assumptions needed: largest consistent subset (Cox 2007), random- or fixed-effects laboratory-bias models (X_i = X + B_i),
  Bayesian model averaging with an assumed number of unbiased labs, or enlarging uncertainties. Interprets equivalence of standards as VIM metrological compatibility of all results and the KCRV
  (|x_i − x_j| ≤ 2u(x_i − x_j), |x_i − x_ref| ≤ 2u(x_i − x_ref), akin to E_n), and proposes an explicit algorithm that enlarges the uncertainties of only the incompatible results until the set is compatible; illustrated on CCQM-K5.
- concepts: key comparison reference value (KCRV); degree of equivalence (DoE); weighted mean; consistency (chi-squared) test; largest consistent subset; metrological compatibility; laboratory effect; random-effects model; fixed-effects model; Bayesian model averaging; uncertainty enlargement; travelling-standard drift.
- inputs/outputs: participants' (x_i, u_i) → KCRV, u(KCRV), DoEs, adjusted uncertainties.
- stated-limitations: assumes a stable travelling standard (drift excluded); uncertainty enlargement "always a questionable point" needing a sound foundation; CIPM KC rules do not allow participants to change uncertainties.
- follow-up: Cox 2002 Metrologia 39:589 (doi:10.1088/0026-1394/39/6/10; closed); Cox 2007 Metrologia 44:187 (largest consistent subset; free to read, IOP BW); Decker et al. 2006 CCL recommendations (Metrologia 43 N06; OA, IOP BW); Elster & Toman 2010 Bayesian model averaging (cited [10]).

### key-comparison-data-evaluation_cox_2002
- cite: Cox, M. G. (2002). The evaluation of key comparison data. Metrologia 39(6):589–595. doi:10.1088/0026-1394/39/6/10
- type: journal
- tier: T1
- copyright: PW
- read-copy: none
- found: 2026-11-09 OpenAlex search "evaluation of key comparison data" (lead from P0-07 follow-up)
- areas: P0-06, P0-07
- summary: (from bibliographic metadata and citing works only; not read) NPL procedures for evaluating key comparison data with independent results:
  weighted-mean KCRV with a chi-squared consistency check (procedure A) and the median with Monte Carlo (procedure B); degrees of equivalence. 436 citations in OpenAlex.

### measurement-comparisons-cipm-mra-g-11_bipm_2025
- cite: CIPM / JCRB (2025). CIPM MRA-G-11 Measurement comparisons in the CIPM MRA: Guidelines for organizing, participating and reporting. Version 1.2, 2025-11-05, 26 pp. BIPM. (Supersedes CIPM MRA-D-05 and CIPM MRA-G-04.)
- type: standard (CIPM MRA guidance document)
- tier: T1
- copyright: OL:CC-BY-4.0 (BIPM site terms, no other statement in the document)
- read-copy: https://www.bipm.org/documents/20126/43742162/CIPM-MRA-G-11.pdf/ (publisher version; library/measurement-comparisons-cipm-mra-g-11_bipm_2025.pdf); also read: EURAMET Guide No. 4 "EURAMET Guide on Comparisons" v2.0 (04/2021), https://www.euramet.org/Media/docs/Publications/euramet_guides/G-GNP-GUI-004_Guide_on_Comparisons_web.pdf (FR; organisational rules for EURAMET comparisons that repeat G-11 and add hybrid comparisons; not entered separately; library/guide-on-comparisons-euramet-guide-4_euramet_2021.pdf)
- found: 2026-11-09 WebSearch "CIPM MRA-G-11 Measurement comparisons in the CIPM MRA" (successor of CIPM MRA-D-05 cited in P0-07 source; B2 scope addition)
- areas: P0-06, P0-07
- summary: Rules for international comparisons under the CIPM MRA: types (CIPM key and supplementary, RMO key and supplementary, pilot studies; flowcharts), organisation, technical protocol,
  KCDB registration, participation, outcomes, reporting (Draft A / Draft B / Final Report), disagreements, publication and monitoring.
  Outcomes: only CIPM key comparisons generate a KCRV (with its standard uncertainty), its method fixed in the protocol; RMO comparisons link through participants common to both;
  a degree of equivalence (DoE) is the deviation from the KCRV plus its expanded uncertainty at 95 % (often k = 2), shown in a graph of equivalence; relative DoEs allowed.
  A result counts only with an uncertainty backed by a complete budget; anomalous results trigger a check for numerical errors without revealing size or sign;
  discrepant results cannot be withdrawn except for reasons not attributable to the participant; results inconsistent with CMCs lead to CMC review.
- concepts: key comparison; supplementary comparison; pilot study; KCRV; degree of equivalence; graph of equivalence; linking comparisons; Draft A/B; KCDB; CMC support; hybrid comparison (EURAMET).
- inputs/outputs: participants' results with uncertainty budgets → KCRV, DoEs, report.
- follow-up: cipm-mra-g-11-explanations_possolo_2021 (statistical rationale for v1.2); CCQM quick reference guide to comparisons (2024-01).

### cipm-mra-g-11-explanations_possolo_2021
- cite: Possolo, A. (2021). CIPM MRA-G-11 v1.2 — explanations. Document of the JCRB Task Group on Statistical Methods for Key Comparisons, dated 2021-04-29 (circulated as CCT/2022-49), 6 pp. plus tracked-change appendix. BIPM.
- type: report (committee working document)
- tier: T1
- copyright: OL:CC-BY-4.0 (BIPM site terms); the author is a NIST employee
- read-copy: https://www.bipm.org/documents/20126/64259497/CIPM+MRA+G-11+Draft+proposal/05b1c949-3a9e-f834-0010-c0fbe34ff215 (BIPM; library/cipm-mra-g-11-explanations_possolo_2021.pdf)
- found: 2026-11-09 WebSearch "CIPM MRA-G-11 Measurement comparisons in the CIPM MRA" (same result list)
- areas: P0-06, P0-07
- summary: Rationale from a task group of statisticians from all RMOs for the statistical changes in G-11 v1.2:
  agree in the protocol how the data-reduction method will be chosen, but choose the actual model only once the data are in, because model choice should depend on the data;
  account for statistically and substantively significant "dark uncertainty" found when testing mutual consistency;
  decide inclusion or exclusion of results from the KCRV on substantive grounds, with statistical outlier diagnostics only drawing attention, not deciding;
  suggests (does not mandate) leave-one-out DoEs as diagnostics: they are uncorrelated with the leave-one-out KCRV (simpler U95), are cross-validated estimates, and enable jackknife uncertainty for the KCRV,
  at the cost of larger U95 and more complex linking; notes that when a CC finds a KCRV inappropriate, results are expressed as pairwise (bilateral) DoEs.
- concepts: dark uncertainty; mutual consistency; random-effects model (implied); leave-one-out (cross-validated) degrees of equivalence; statistical jackknife; bilateral DoE; outlier diagnostics vs decision.
- follow-up: Thompson & Ellison 2011 (dark uncertainty, Accred. Qual. Assur.); Koepke et al. 2017 (Metrologia, consensus building); Possolo et al. 2021; Duewer et al. 2014.

### decision-tree-key-comparisons_possolo_2021
- cite: Possolo, A.; Koepke, A.; Newton, D.; Winchester, M. R. (2021). Decision Tree for Key Comparisons. Journal of Research of the National Institute of Standards and Technology 126:126007. doi:10.6028/jres.126.007
- type: journal
- tier: T1
- copyright: PD (US federal government work, NIST)
- read-copy: https://nvlpubs.nist.gov/nistpubs/jres/126/jres.126.007.pdf (publisher version; also PMC10898848; library/decision-tree-key-comparisons_possolo_2021.pdf)
- found: 2026-11-09 NCBI esearch db=pmc "Possolo[author] uncertainty" (lead from cipm-mra-g-11-explanations_possolo_2021)
- areas: P0-06, P0-07, P1-17
- summary: A decision tree (four branching nodes, five leaves) to choose the statistical model and data-reduction procedure for key comparisons and other interlaboratory studies,
  used after the substantive choice of which results enter the KCRV and which receive DoEs; does not require mutually consistent results.
  Tests at the nodes: Cochran's Q (mutual consistency; noted to have low power), a symmetry test, and Gaussian-shape tests (Anderson–Darling, Shapiro–Wilk).
  Leaves: adaptive weighted average (DerSimonian–Laird random effects), weighted median, and three Bayesian hierarchical random-effects models (Gaussian+Gaussian, with Laplace or skew-t/Student tails).
  Hierarchical models propagate "dark uncertainty" to the KCRV and DoEs. Reanalyses historical CCQM-IAWG comparisons plus radionuclide and thermistor power-sensor examples; R and Stan code given.
  Positioned as a guide, not an autonomous decision device; not intended to change approved results or CMCs.
- concepts: KCRV; DoE; Cochran's Q test; heterogeneity; dark uncertainty; random-effects model; DerSimonian–Laird; weighted median; Bayesian hierarchical model; Laplace and skew-t random effects; symmetry test; Shapiro–Wilk; meta-analysis.
- inputs/outputs: (x_i, u_i, ν_i) from participants → model choice, KCRV with uncertainty, DoEs.
- implementations-mentioned: R code in the paper; R packages metafor, nortest, symmetry, rstan (Stan); NIST Consensus Builder (cited).
- stated-limitations: guide only; scientists keep responsibility for model choice.
- follow-up: Koepke et al. 2017 (Metrologia 54:S34, consensus building); DerSimonian & Laird; NIST Consensus Builder.

### coverage-intervals_stoudt_2021
- cite: Stoudt, S.; Pintar, A. L.; Possolo, A. (2021). Coverage Intervals. Journal of Research of the National Institute of Standards and Technology 126:126004. doi:10.6028/jres.126.004
- type: journal
- tier: T1
- copyright: PD (US federal government work, NIST; first author at Smith College at publication — tagged PD as published by NIST with the NIST co-authors; treat text as FR if in doubt)
- read-copy: https://nvlpubs.nist.gov/nistpubs/jres/126/jres.126.004.pdf (publisher version; also PMC10898794; library/coverage-intervals_stoudt_2021.pdf)
- found: 2026-11-09 NCBI esearch db=pmc "Possolo[author] uncertainty"
- areas: P0-06, P1-17
- summary: Reviews GUM coverage intervals against confidence, credible, prediction, tolerance and non-parametric intervals (incl. Hodges–Lehmann, order-statistics slots).
  GUM coverage intervals are built like confidence intervals but interpreted more like Bayesian credible or tolerance intervals.
  Shows that intervals from GUM-S1 Monte Carlo samples can have actual coverage of, e.g., the mean very different from nominal; interprets them as covering a stated proportion of the distribution of the output quantity
  (a "typical" value), not a parameter such as the mean — except special cases such as the average of a Gaussian sample. Includes a Pareto example where no non-trivial interval covers the true mean with stated probability.
- concepts: coverage interval; confidence interval; credible interval; tolerance interval; prediction interval; Monte Carlo method (GUM-S1); nominal vs actual coverage; Type A evaluation; non-parametric intervals; Weibull example.
- inputs/outputs: samples or distributions of the output quantity → interval and its interpretation.
- implementations-mentioned: NIST Uncertainty Machine (https://uncertainty.nist.gov) returns both GUM and Monte Carlo results.
- follow-up: Possolo & Iyer 2017 RSI "Concepts and tools for the evaluation of measurement uncertainty" (doi:10.1063/1.4974274; PubMed 28147677, no PMC copy found); NIST Uncertainty Machine paper (Lafarge & Possolo 2015, NCSLI Measure).

### Conformity of items with many characteristics (total risk)

### false-decision-risks-multicomponent-iupac-citac_kuselman_2020
- cite: Kuselman, I.; Pennecchi, F. R.; da Silva, R. J. N. B.; Hibbert, D. B. (2021). IUPAC/CITAC Guide: Evaluation of risks of false decisions in conformity assessment of a multicomponent material or object due to measurement uncertainty (IUPAC Technical Report). Pure and Applied Chemistry 93(1):113–154. doi:10.1515/pac-2019-0906 (online 2020)
- type: report (IUPAC technical report / guide, peer reviewed)
- tier: T1
- copyright: OL:CC-BY-NC-ND-4.0 (stated on the article)
- read-copy: https://iris.inrim.it/bitstream/11696/66170/1/IUPAC_CITAC%20Guide_Pure%20Appl.%20Chem.%202021.pdf (INRiM IRIS copy of the published version; library/false-decision-risks-multicomponent-iupac-citac_kuselman_2020.pdf)
- found: 2026-11-09 OpenAlex search "how many shades of grey are in conformity assessment due to measurement uncertainty" (seed follow-up from uncertainty-decision-making-conformity_pendrill_2014)
- areas: P0-06, P0-01
- summary: Bayesian treatment of conformity assessment when one item has several controlled properties. Even when each property passes with small particular risk,
  the total probability of a wrong decision about the item as a whole can be significant and grows with the number of properties.
  Defines specific (one item) and global (population) consumer's and producer's risks, particular (per property) and total (whole item) — 4(n+1) kinds of risk for n properties.
  For independent properties the total risk follows from the particular risks via the law of total probability; for correlated true values or measurement results it uses multivariate prior,
  likelihood and posterior and integrates the joint pdf over the multivariate tolerance domain (total global risk) or evaluates the posterior probability of lying outside the domain given measured values inside it (total specific risk).
  Implementation remarks: tolerance domain and feasible sub-domain under constraints (e.g. mass balance), prior from production history (normal, lognormal or vague uniform), likelihood from method-validation data, conjugate normal posterior formulas.
  Worked examples: denatured alcohols, suspended particulate matter, a cold/flu medication, a PtRh alloy.
- concepts: total consumer's / producer's risk; particular risk; specific vs global risk; multivariate tolerance domain; prior pdf from production data; likelihood; posterior; correlation effects; law of total probability; multivariate acceptance limits (inverse problem, cited).
- inputs/outputs: per-property tolerance limits, measured values, measurement covariance, prior (process) distribution → specific and global, particular and total risks.
- materials/conditions: chemical composition examples; the method is stated for any multicomponent "material or object".
- stated-limitations: the effect of correlation on the risk is not easily predictable; prior requires adequate production data or falls back to a vague prior.
- implementations-mentioned: R code and Excel spreadsheets in cited companion papers (da Silva et al. 2018, Chemometr. Intell. Lab. Syst. 182:109; and a global-risk spreadsheet paper).
- follow-up: Kuselman et al. 2018 Talanta 189:666 (alloy; multivariate acceptance limits from total specific risk; INRiM accepted copy); da Silva et al. 2018 tutorial and spreadsheets (INRiM accepted copy); Carobbi & Pennecchi 2016 Metrologia 53:S74 "Bayesian conformity assessment in presence of systematic measurement errors" (IOP, OA).

### iso-22514-capability-series-other-parts_iso
- cite: ISO 22514 series Statistical methods in process management — Capability and performance (parts other than Part 7, which has its own entry): Part 1:2014 General principles and concepts;
  Part 2 Process capability and performance of time-dependent process models (2:2017, superseded by ISO 22514-2:2026 per EVS, valid from 2026-02-06); Part 4:2016 Process capability estimates and performance measures (replaces ISO/TR 22514-4:2007);
  further parts (e.g. Part 3 machine performance studies, Part 5 attributive characteristics, Part 6 multivariate, Part 8 machine performance of multi-state production processes) not checked in this pass.
- copyright: PW
- scope: Part 1: fundamental principles of capability and performance of manufacturing processes — when a capability study is required or useful (production acceptance, supplier confidence, audit, diagnosis);
  its contents include pre-conditions (specifications, distribution and sample size, materials), data collection with traceability of data and measurement uncertainty (clause 6.2), and terms for performance and capability indices.
  Part 2: procedure to estimate capability or performance statistics for continuous characteristics, with process results classified into eight time-dependent distribution models, formulae per model,
  location and dispersion estimation, 0.135 % / 99.865 % quantile methods, one-sided limits; any sector, mainly for large series, possible for small series.
  Part 4: commonly used capability and performance measures (indices) and how they are estimated and reported.
- governs: process capability / performance indices (Cp, Cpk, Pp, Ppk and quantile-based variants) that PPAP / FAI capability evidence and SPC reports use (P0-01, P0-05); measurement uncertainty enters as a precondition (Part 1) and via Part 7 (measurement process capability).
- related: iso-22514-7-capability-measurement-processes_iso_2026; vda5-measurement-test-processes_vda_2021; msa-reference-manual_aiag_2010; ISO 21747 (withdrawn predecessor of Part 2, not checked).
- source-of-info: https://cdn.standards.iteh.ai/samples/64135/dbf61853327948a6a0c292b5f57cc6f5/ISO-22514-1-2014.pdf ; https://cdn.standards.iteh.ai/samples/71617/8152123015e24ae0bf029028cbb8d796/ISO-22514-2-2017.pdf (publisher previews via iTeh) ; https://www.evs.ee/en/iso-22514-2-2017 ; https://standards.iteh.ai/catalog/standards/iso/6b9ef5e6-01d6-45bf-b980-a339a2ad5839/iso-22514-4-2016
- purchase: ISO and national bodies; prices not recorded, checked 2026-11-09

### vim4-2cd-vocabulary-metrology_jcgm_2023
- cite: JCGM-WG2 (2023). International Vocabulary of Metrology — Fundamental and general concepts and associated terms (VIM), fourth edition — Second Committee Draft (VIM4 2CD), document JCGM-WG2:VIM-2023-01, clean version dated 2023-07-31, 77 pp. BIPM.
- type: standard (committee draft, not a published edition)
- tier: T1
- copyright: FR (BIPM-hosted JCGM working document; no licence statement in the draft; the published JCGM terms on reproduction and translation are assumed to apply)
- read-copy: https://www.bipm.org/documents/20126/115700832/VIM4_2CD_clean/c6d0dfb2-ddbf-059e-1f74-9b025c9c59d8 (BIPM; library/vim4-2cd-vocabulary-metrology_jcgm_2023.pdf); track-changes version and chapter comment/reply files listed on https://www.bipm.org/en/committees/jc/jcgm/wg/jcgm-wg2-vim
- found: 2026-11-09 WebFetch BIPM JCGM publications page and JCGM-WG2 page (seed follow-up "VIM4 draft status")
- areas: P0-06, P0-12
- summary: Status: first committee draft circulated to the eight JCGM organisations in 2021, second draft in 2023; comment replies published; no publication date stated on the WG2 page (next WG2 meeting listed for December 2026); VIM3 (JCGM 200:2012) remains the published edition.
  The draft broadens the scope to nominal properties and their "examination" (a new chapter 6), alongside quantities, measurement, measurement quality (a merged chapter 3), measuring devices and their properties, and measurement standards (etalons).
  Each entry is cross-referenced to VIM3/VIM2/VIM1 numbers. New entries include quantities of the same kind, ratio and interval quantities, reference quantity, value of an ordinal quantity, operating condition, primary measurement method, certified value of a CRM,
  and a family of examination terms (examinand, examined value, examination procedure / result / reliability / traceability, nominal scale, reference nominal property).
- concepts: VIM4; nominal property; examination (of a nominal property); examinand; ordinal quantity and ordinal scale; ratio vs interval quantity; reference quantity; measurement quality; etalon.
- stated-limitations: draft, subject to change; foreword placeholder "to be completed" with the final review and publication information.
- notes: relevant to categorical CT inspection outputs (e.g. defect present / absent, defect class) if those are treated as nominal-property examinations — a transfer noted here, not stated by the source.

### Snowball round 2: forward citations of Wübbeler 2022, Pendrill 2014 and the NIST decision tree

### brief-guide-measurement-uncertainty-iupac_possolo_2024
- cite: Possolo, A.; Hibbert, D. B.; Stohner, J.; Bodnar, O.; Meija, J. (2024). A brief guide to measurement uncertainty (IUPAC Technical Report). Pure and Applied Chemistry 96(1):113–134. doi:10.1515/pac-2022-1203
- type: report (IUPAC technical report, peer reviewed)
- tier: T1
- copyright: OL:CC-BY-NC-ND-4.0 (stated)
- read-copy: https://nrc-publications.canada.ca/eng/view/ft/?id=429a2906-bcdb-42af-bf19-b40e3fb49ab0 (NRC Canada repository copy; library/brief-guide-measurement-uncertainty-iupac_possolo_2024.pdf); De Gruyter returned HTTP 202 HTML to the automated client
- found: 2026-11-09 OpenAlex forward citations of decision-tree-key-comparisons_possolo_2021
- areas: P0-06, P1-17
- summary: Compact tutorial on evaluating and expressing uncertainty with classical and Bayesian methods, following the GUM view of uncertain quantities as random variables.
  Covers measurement and measurement models; Gauss's formula (first-order propagation); probability distributions; maximum likelihood; Monte Carlo methods; nonparametric methods; Bayesian methods; reporting.
  Examples from chemistry and related sciences (historic analytical chemistry to isotopic compositions and clinical trials); supplementary annotated code reproduces all calculations.
- concepts: measurement model; Gauss's formula; maximum likelihood estimation; Monte Carlo propagation; bootstrap / nonparametric methods; Bayesian prior and posterior; coverage interval; reporting.
- implementations-mentioned: annotated computer code in the supplementary material (language not checked).
- follow-up: Meija 2023 "Ode to Bayesian methods in metrology" (Metrologia; BW, seed log).

### jcgm101-compliant-virtual-experiments_hughes_2025
- cite: Hughes, F.; Marschall, M.; Wübbeler, G.; Kok, G.; van Dijk, M.; Elster, C. (2025). JCGM 101-compliant uncertainty evaluation using virtual experiments. Measurement: Sensors 38:101731 (XXIV IMEKO World Congress, Hamburg 2024). doi:10.1016/j.measen.2024.101731
- type: conference (IMEKO World Congress, published in Measurement: Sensors)
- tier: T2
- copyright: OL:CC-BY (arXiv version, per OpenAlex)
- read-copy: https://arxiv.org/pdf/2404.10530 (preprint; library/jcgm101-compliant-virtual-experiments_hughes_2025.pdf)
- found: 2026-11-09 OpenAlex forward citations of gum-compliant-virtual-experiments_wubbeler_2022
- areas: P0-06, P1-17, P1-01
- summary: PTB/VSL extension of Wübbeler et al. 2022: shows how a virtual experiment (forward simulator producing virtual data) combined with real measurement data and Monte Carlo sampling
  yields results equivalent to a JCGM 101 (GUM-S1) evaluation for a wide class of non-linear measurement models, not only linear ones, giving a reference procedure when a VE exists but the explicit measurement model needed by JCGM 101 does not.
  Distinguishes the JCGM 101 measurement model (data → measurand) from the forward model of a VE (measurand and influences → data). Numerical generic and metrological examples.
- concepts: virtual experiment (VE); forward model vs measurement model; JCGM 101 compliance; non-linear models; Monte Carlo; digital twin of a measurement.
- inputs/outputs: real data + VE forward model + input distributions → JCGM-101-equivalent distribution of the measurand.
- stated-limitations: equivalence shown for the considered class of non-linear models; Gaussian added noise assumed; other noise models left for future work.
- follow-up: Hughes et al. 2025 tm – Technisches Messen "bridging JCGM 101 and a Bayesian framework" (doi:10.1515/teme-2024-0110, closed); Kok et al. 2022 Metrology 2:311 (MDPI, BW); "A shared metrological framework for trustworthy virtual experiments and digital twins" (Metrology 2024, MDPI, BW); "Das Virtuelle Koordinatenmessgerät – ein digitaler metrologischer Zwilling" (tm 2023, closed).
