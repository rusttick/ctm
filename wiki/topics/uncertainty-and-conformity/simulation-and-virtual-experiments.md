[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › Simulation and virtual experiments

# Simulation, virtual instruments and software validation

Instead of writing a formula for every effect, the [uncertainty](../../glossary/u.md#uncertainty) of a measurement can be found by simulating it many times with sampled errors, in a [virtual CMM](../../glossary/v.md#virtual-cmm) or a more general [virtual experiment](../../glossary/v.md#virtual-experiment).
Standards set requirements for such software, recent work states when its result agrees with the GUM, and older work treats the software itself as part of the uncertainty problem.

## In brief

- ISO/TS 15530-4 sets requirements for makers and users of simulation software for CMM uncertainty, and ways to test it.
- VDI/VDE 2617-7 frames simulation-based CMM uncertainty; a revision plans evaluation by E_n and output in digital-certificate formats.
- An academic virtual CMM was validated on a calibrated ring gauge; 18 of 20 set-ups met the plausibility criterion.
- A virtual experiment combined with Monte Carlo agrees with GUM Supplement 1 only under stated conditions, shown first for linear models, then for a class of non-linear ones.
- A nano-CMM thesis tuned and checked a Monte Carlo program against a substitution result.
- A reference book on validating metrology software splits the task into model [validation](../../glossary/v.md#validation), propagation and testing against reference data.
- The CT application is on [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md).

## Requirements for simulation software (ISO/TS 15530-4)

- ISO/TS 15530-4:2008 sets requirements for makers and users of software that evaluates CMM uncertainty by simulation [ISO/TS 15530-4:2008](../../sources/i/iso-ts-15530-4-simulation_iso_2008.md).
  - It describes simulation techniques and methods of testing such software, with their advantages and drawbacks, and verification.
  - It considers device, environment, measurement strategy and workpiece, and defines no new CMM accuracy parameters.
- The record notes that it is carried over to virtual CT approaches.
- One paper uses its plausibility test: |y − y_cal| / √(U_cal² + U²) ≤ 1, a criterion of the [normalised error](../../glossary/n.md#normalised-error) kind [Hu et al. 2012](../../sources/v/virtual-cmm-design-testing_hu_2012.md).

## The German simulation guideline (VDI/VDE 2617-7)

- VDI/VDE 2617-7 (2008) sets framework conditions for CMM uncertainty by simulation: instrument, workpiece, task, strategy and environment [VDI/VDE 2617-7](../../sources/v/vdi-vde-2617-7-cmm-uncertainty-simulation_vdi_2008.md).
  - It harmonises the basic procedure without restricting how it is realised, and recommends measures that make the procedure transparent and checkable by the user.
  - Its preview states that a classical budget is very laborious or impossible for most CMM tasks, and that [conformity](../../glossary/c.md#conformity) decisions under ISO 14253-1 need [task-specific uncertainty](../../glossary/t.md#task-specific-uncertainty).
- A revision is listed by VDI with a possible publication date of 2027-08. Planned changes:
  - updated influence quantities and evaluation of results by the E_n factor;
  - uncertainty in formats compatible with the [digital calibration certificate](../../glossary/d.md#digital-calibration-certificate);
  - terms aligned with the VIM and GUM;
  - restriction to Monte Carlo, or a delimitation from other methods.
- The text is paywalled; the record holds VDI's preview and project page.

## Virtual coordinate measuring machines

- An academic virtual CMM models machine and workpiece, simulates machine errors and probing, computes features and evaluates task-specific uncertainty by Monte Carlo [Hu et al. 2012](../../sources/v/virtual-cmm-design-testing_hu_2012.md).
  - Error data come from experiments and from finite-element analysis.
  - It can be used before a real measurement, for planning, or after it, for the uncertainty statement.
  - It was validated on a calibrated ring gauge (38.13735 mm, U_cal = 0.09 µm, k = 2) measured at 20 set-ups.
  - The plausibility criterion was met for 18 of 20 set-ups (90 %, against a nominal 95 %); the simulated spread was 1.6 µm against 1.1 µm measured (as stated).
  - Stated limits: the prototype omits some sources; one set-up deviated, possibly from form deviation or unmodelled contributors.
- The thesis behind it adds a layered architecture, a collision-detection engine, error parameters from finite-element analysis, several Monte Carlo options and use for operator training [Hu 2010](../../sources/v/virtual-cmm-advanced_hu_2010.md).
- A Japanese conference pair on uncertainty by a virtual CMM is named in the record by its abstracts only [Abe 2008](../../sources/c/coordinate-metrology-uncertainty-estimation_abe_2008.md).

## Virtual experiments and the GUM

- A virtual experiment is a numerical model that produces simulated data mimicking a real measurement.
- A PTB paper asks when a simulation's results can serve as the GUM uncertainty evaluation of the real experiment [Wübbeler et al. 2022](../../sources/g/gum-compliant-virtual-experiments_wubbeler_2022.md).
  - Under specific assumptions on model structure and data variance, a virtual experiment plus Monte Carlo is consistent with GUM Supplement 1.
  - In general it is not, though virtual experiments still make an uncertainty analysis more reliable.
  - It uses simple examples and a virtual-CMM case study. Only the abstract was read.
- A PTB and VSL follow-up extends the equivalence to a wide class of non-linear models [Hughes et al. 2025](../../sources/j/jcgm101-compliant-virtual-experiments_hughes_2025.md).
  - It separates the Supplement 1 [measurement model](../../glossary/m.md#measurement-model) (data to [measurand](../../glossary/m.md#measurand)) from the forward model of a virtual experiment (measurand and influences to data).
  - The procedure combines the forward model with real data and Monte Carlo sampling.
  - It gives a reference procedure when a virtual experiment exists but the explicit measurement model needed by Supplement 1 does not.
  - Stated limits: equivalence shown for the class considered, with Gaussian added noise.
- The record lists, as an open question, when a virtual experiment may stand in for a GUM evaluation.
- Virtual experiments are close to the [digital twin](../../glossary/d.md#digital-twin) of a measurement; virtual [reference objects](../../glossary/r.md#reference-object) are on [Virtual reference objects and digital records](../reference-objects/virtual-reference-objects.md).

## Simulation checked against experiment

- A Czech thesis evaluated a nano-CMM at the Czech Metrology Institute by substitution (ISO 15530-3 type) and by Monte Carlo (ISO/TS 15530-4 type) [Brlica 2017](../../sources/n/nano-cmm-uncertainty-substitution-mcm_brlica_2017.md).
  - The record of the defence states that the Monte Carlo program was tuned and checked against the substitution result.
- The German [accreditation](../../glossary/a.md#accreditation) guideline for CMMs accepts simulation after JCGM 101, ISO/TS 15530-4 and VDI/VDE 2617-7 as one route [DKD-R 4-5](../../sources/c/cmm-application-guideline-dkd-r-4-5_dkd_2023.md).
- The Czech accreditation body requires results of computational methods to be checked against test results, preferably reported separately and marked as calculated [ČIA MPA 10-01](../../sources/a/application-iso-17025-mpa-10-01_cia_2023.md).

## Validating measurement software

- A VNIIM reference book treats validation of measurement-data software [Slaev & Chunovkina 2009](../../sources/s/software-validation-metrology-algorithms_slaev_2009.md).
- Its chapter on uncertainty sets three stages:
  1. validate the measurement model and quantify the uncertainty that any simplification adds;
  2. propagate the input uncertainties (Monte Carlo cannot reveal a systematic bias of the software);
  3. test the software against reference data sets with [reference software](../../glossary/r.md#reference-software), mainly as a fitness check rather than as an uncertainty term.
- It notes that the GUM equation is not always the computing algorithm, and that Supplement 1 gives slightly different numbers.
- Embedded software can be checked end to end by testing the whole instrument with reference standards.
- Other parts set requirements for software-controlled instruments and methods: documentation review, functional tests, data-flow analysis, code walkthrough and module tests.
- Reference data for fitting software are on [Reference data and testing of fitting software](../../stages/fitting-software-reference-data.md).

## Gaps and open questions

- A cluster of papers on virtual experiments and digital twins of measurements was blocked, as was a German paper on the virtual CMM as a digital twin.
- The record does not say whether the planned revision of VDI/VDE 2617-7 has been published.
- When a virtual experiment may replace a GUM evaluation in practice remains open beyond the model classes shown.

## See also

- [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md) — simulation applied to CT scans.
- [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md) — the Monte Carlo method itself.
- [Task-specific uncertainty in coordinate measurement](task-specific-dimensional-uncertainty.md) — the other routes for coordinate measurement.
- [Reconstruction uncertainty and reproducibility](../../stages/reconstruction-uncertainty-and-reproducibility.md) — numerical effects in CT software.

## Sources

- [Abe 2008](../../sources/c/coordinate-metrology-uncertainty-estimation_abe_2008.md) — 三次元座標計測の不確かさ推定
- [Brlica 2017](../../sources/n/nano-cmm-uncertainty-substitution-mcm_brlica_2017.md) — Stanovení nejistoty měření nano-CMM. Diplomová práce, Vysoké učení technické v Brně, Fakulta strojního inženýrství (advisor Šrámek, J.)
- [DKD Technical Committee Length 2023](../../sources/c/cmm-application-guideline-dkd-r-4-5_dkd_2023.md) — Guideline DKD-R 4-5 Application of Coordinate Measuring Machines (CMMs)
- [Hu 2010](../../sources/v/virtual-cmm-advanced_hu_2010.md) — Investigation and development of an advanced virtual coordinate measuring machine
- [Hu et al. 2012](../../sources/v/virtual-cmm-design-testing_hu_2012.md) — Design, Implementation, and Testing of Advanced Virtual Coordinate-Measuring Machines
- [Hughes et al. 2025](../../sources/j/jcgm101-compliant-virtual-experiments_hughes_2025.md) — JCGM 101-compliant uncertainty evaluation using virtual experiments
- [ISO/TS 15530-4:2008](../../sources/i/iso-ts-15530-4-simulation_iso_2008.md) — ISO/TS 15530-4:2008 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 4: Evaluating task-specific measurement uncertainty using simulation
- [Slaev 2009](../../sources/s/software-validation-metrology-algorithms_slaev_2009.md) — Аттестация программного обеспечения, используемого в метрологии: справочная книга
- [VDI/VDE 2617 Blatt 7:2008-09](../../sources/v/vdi-vde-2617-7-cmm-uncertainty-simulation_vdi_2008.md) — VDI/VDE 2617 Blatt 7:2008-09 — Genauigkeit von Koordinatenmessgeräten — Kenngrößen und deren Prüfung — Ermittlung der Unsicherheit von Messungen auf …
- [Wübbeler et al. 2022](../../sources/g/gum-compliant-virtual-experiments_wubbeler_2022.md) — GUM-Compliant Uncertainty Evaluation Using Virtual Experiments
- [Český institut pro akreditaci ČIA 2023](../../sources/a/application-iso-17025-mpa-10-01_cia_2023.md) — MPA 10-01-23 K aplikaci ČSN EN ISO/IEC 17025:2018 (zkušební a kalibrační laboratoře), file 02_03-MPA-10-01-23-20231016, 19 pp

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 "Simulation-based / virtual experiments" and the snowball additions; language-sweep items (nano-CMM thesis, software validation); L3 open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06 (simulation / virtual experiments); § 3.1 (task-specific routes); § 5.1 track T01 items

<!-- referenced-by:start -->
## Referenced by

- [Glossary: V](../../glossary/v.md)
- [Measurement uncertainty and conformity](README.md)
- [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md)
- [Reference data and testing of fitting software](../../stages/fitting-software-reference-data.md)
- [Simulation tools for X-ray physics](../xray-physics-and-material-limits/xray-simulation-tools.md)
- [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md)
- [Task-specific uncertainty and test-process suitability for CT](../ct-standards-and-verification/ct-task-specific-uncertainty-standards.md)
- [Task-specific uncertainty in coordinate measurement](task-specific-dimensional-uncertainty.md)
- [Uncertainty beyond measured values: detection, examination and learned stages](detection-examination-and-learned-stages.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
- [Virtual reference objects and digital records](../reference-objects/virtual-reference-objects.md)
<!-- referenced-by:end -->
