[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › Task-specific uncertainty in coordinate measurement

# Task-specific uncertainty in coordinate measurement

On a [coordinate measuring machine](../../glossary/c.md#coordinate-measuring-machine) (CMM) the [uncertainty](../../glossary/u.md#uncertainty) of a result depends on the feature measured, the measuring strategy, the workpiece and the environment, not only on the machine, so it has to be found for each measuring task.
The geometrical product specification (GPS) standards, German and US guidelines and a body of research describe how; CT inherited these routes, and the CT versions are on the stage pages.

## In brief

- ISO 14253-2 applies the GUM to GPS measurement and calibration and introduces PUMA, an iterative budget refined only where it matters.
- The ISO 15530 series gives the routes to [task-specific uncertainty](../../glossary/t.md#task-specific-uncertainty): an overview, multiple orientations, [calibrated workpieces](../../glossary/c.md#calibrated-workpiece) and simulation.
- German guidelines VDI/VDE 2617 add simplified analytical budgets (part 11), simulation (part 7) and [test-process suitability](../../glossary/t.md#test-process-suitability) (part 8).
- ASME B89.7.3.2 gives simplified dimensional guidance in the US series, which also covers planning, credibility of uncertainty statements and SI [traceability](../../glossary/t.md#traceability).
- A German [accreditation](../../glossary/a.md#accreditation) guideline lists the accepted routes for CMM laboratories, CT included, with a CT example.
- Research adds designed experiments, freeform surfaces, form-deviation models, artefact calibration and volumetric error models.
- How these routes are applied to CT is on [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md), [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md) and [Propagating uncertainty through point clouds and fitted features](../../stages/point-cloud-uncertainty-propagation.md).

## Uncertainty management in GPS (ISO 14253-2)

- ISO 14253-2:2011 guides the use of the GUM in calibrating GPS standards and equipment and in measuring workpiece characteristics [ISO 14253-2:2011](../../sources/i/iso-14253-2-gps-uncertainty-puma_iso_2011.md).
- It introduces the [procedure for uncertainty management](../../glossary/p.md#procedure-for-uncertainty-management) (PUMA):
  - start with an upper-bound budget;
  - refine only the dominant contributors;
  - stop when the uncertainty is fit for the task.
- It covers single results, comparisons of results, and comparison with specifications for [conformity](../../glossary/c.md#conformity).
- The standard is paywalled; the record holds its public description.

## The ISO 15530 series

- Part 1 (2013) is the overview [ISO/TS 15530-1:2013](../../sources/i/iso-ts-15530-1-cmm-uncertainty-overview_iso_2013.md).
  - It names the contributors to task-specific uncertainty: machine, environment, strategy, workpiece and operator.
  - It explains how the performance-verification series ISO 10360 relates to the task-specific series ISO 15530.
- Part 2 (2026) estimates the uncertainty of one measurement on a tactile Cartesian CMM from repeats in several workpiece orientations, with calibrated simple standards [ISO/TS 15530-2:2026](../../sources/i/iso-ts-15530-2-multiple-orientations_iso_2026.md).
  - An earlier committee description mentions [analysis of variance](../../glossary/a.md#analysis-of-variance).
  - The result describes the individual measurement and differs from the test uncertainty used for MPE verification.
- Part 3 (2011) uses a calibrated workpiece of similar size and geometry, the [substitution method](../../glossary/s.md#substitution-method) [ISO 15530-3:2011](../../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md).
  - The uncertainty is found for one task from repeated measurements of the calibrated workpiece.
  - It also gives reverification and [interim checks](../../glossary/i.md#interim-check), and covers use without substitution.
  - It has been carried over to CT; see [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md).
- Part 4 (2008) covers simulation software; see [Simulation, virtual instruments and software validation](simulation-and-virtual-experiments.md).
- All parts are paywalled; the record holds catalogue descriptions.

## German guidelines (VDI/VDE 2617)

- Part 11 (2011) gives a simplified analytical procedure with a mathematical model of each task and [uncertainty budgets](../../glossary/u.md#uncertainty-budget) [VDI/VDE 2617-11](../../sources/v/vdi-vde-2617-11-cmm-uncertainty-budgets_vdi_2011.md).
  - It rests on the German GUM adoption and DIN 1319-4 [DIN 1319](../../sources/d/din-1319-series_din.md).
  - It is meant for cases where simulation or a calibrated workpiece cannot be used, and to show each influence's share, for example to plan the number and placing of points.
  - It applies to [measurands](../../glossary/m.md#measurand) whose estimate is a mean, as for [least-squares](../../glossary/l.md#least-squares-fit) diameters, distances, angles, position, symmetry and coaxiality.
  - For extreme-value measurands such as form, orientation and run-out it applies only when a high point density captures local form deviations.
  - As a rule the simplified procedure overestimates the uncertainty; refining it costs effort.
  - Its symbols include the length MPE in the form A + L/K and [sensitivity coefficients](../../glossary/s.md#sensitivity-matrix).
- Part 7 (simulation) is on [Simulation, virtual instruments and software validation](simulation-and-virtual-experiments.md); part 8 (test-process suitability) is on [Measurement system analysis and capability](measurement-capability-and-msa.md).
- The record holds VDI's public contents previews; the texts are paywalled.

## US guidance (ASME B89.7)

- ASME B89.7.3.2-2007 is a technical report with simplified guidance on dimensional uncertainty consistent with the GUM [ASME B89.7.3.2-2007](../../sources/a/asme-b89-7-3-2-dimensional-uncertainty_asme_2007.md).
- The other documents of the series cover [ASME B89.7 series](../../sources/a/asme-b89-7-series-other_asme.md):
  - how B89 standards treat uncertainty (B89.7.1);
  - dimensional measurement planning (B89.7.2);
  - checking whether a stated uncertainty is credible (B89.7.3.3);
  - risk analysis of conformance tests (B89.7.4.1);
  - SI traceability of dimensional results (B89.7.5); see [Traceability and the calibration hierarchy](traceability-and-calibration-hierarchy.md).
- Editions and status are as listed in the publisher's catalogue; the texts were not read.

## Accredited CMM practice (DKD-R 4-5)

- DKD-R 4-5 (2023) applies ISO/IEC 17025 to [coordinate measuring systems](../../glossary/c.md#coordinate-measuring-system): tactile, optical, laser trackers, photogrammetry and CT [DKD-R 4-5](../../sources/c/cmm-application-guideline-dkd-r-4-5_dkd_2023.md).
- Accepted uncertainty routes:
  - GUM budgets following EA-4/02 and DKD-L 13-1;
  - a calibrated workpiece (ISO 15530-3, VDI/VDE 2617-8);
  - simplified budgets (VDI/VDE 2617-11);
  - simulation following JCGM 101, ISO/TS 15530-4 and VDI/VDE 2617-7.
- Validity of results is shown by other systems, repeats, known similar objects, [correlation](../../glossary/c.md#correlation) between characteristics and [proficiency testing](../../glossary/p.md#proficiency-testing).
- Intermediate checks are set by risk and repeated after relocation or a software release change.
- Its scope table gives example uncertainties per instrument type, including a CT example (as stated):
  - MPE 5 µm + 20·10⁻⁶·l under VDI/VDE 2617-13;
  - U = 4.5 µm at 10 mm and 6.5 µm at 85 mm, on a CFRP [ball bar](../../glossary/b.md#ball-bar).
- Its traceability and report rules are on [Traceability and the calibration hierarchy](traceability-and-calibration-hierarchy.md).

## Research on task-specific uncertainty

- A CIRP keynote of 2001 reviews methods for task-specific CMM uncertainty; it is the most-cited source found on the topic, and was not read [Wilhelm et al. 2001](../../sources/t/task-specific-uncertainty-coordinate-measurement_wilhelm_2001.md).
- Freeform surfaces: one study compares two routes for CMM scanning of a complex part [Vrba et al. 2015](../../sources/u/uncertainty-complex-surfaces-cmm_vrba_2015.md).
  - Route 1 splits the surface into primitives (sphere, torus); route 2 treats it as one unknown quantity.
  - Type A comes from a Taguchi [design of experiments](../../glossary/d.md#design-of-experiments) with five factors; Type B from the MPE and temperature.
  - Type A standard uncertainties ranged from 0.65 µm to 6.47 µm across tasks; total Type B was about 0.4 µm (as stated).
- A GPS-based model of task-oriented uncertainty for size and geometrical deviations adds an optimisation step when the first estimate is too large; only the abstract was read [Cheng et al. 2018](../../sources/t/task-oriented-uncertainty-cmm-gps_cheng_2018.md).
- A statistical point-cloud model for studying uncertainty in coordinate metrology was found but not read [Senin et al. 2021](../../sources/s/statistical-point-cloud-uncertainty_senin_2021.md).
- Japanese work on feature-based metrology (abstracts read):
  - [Form deviation](../../glossary/f.md#form-error) of a measured circle is modelled by an autocorrelation function and acts as an unknown systematic error; a [covariance](../../glossary/c.md#covariance) matrix gives the uncertainty of the fitted parameters [Takamasu et al. 2003](../../sources/f/form-deviation-uncertainty-feature-metrology_takamasu_2003.md).
  - Calibrating a 3D mechanism with artefacts gives kinematic parameters with covariance, from which the uncertainty of measured points and dimensions follows [Takamasu et al. 2003–2005](../../sources/a/artifact-calibration-cmm-uncertainty_takamasu_2003.md).
  - Two review articles on CMM uncertainty were found; their text was not read [Abe 2004 and 2008](../../sources/c/coordinate-metrology-uncertainty-estimation_abe_2008.md).
- A French thesis on gear measurement uses Monte Carlo and permutation (multi-reversal) methods to separate machine and part errors [Hennebelle 2007](../../sources/c/cmm-uncertainty-gears-equivalent-defects_hennebelle_2007.md).
  - It shows that a nominally perfect circle cannot characterise the machine geometry, and defines "equivalent [defects](../../glossary/d.md#defect)": the machine errors that affect a given part.
  - It compares three routes for a spur gear and reports a lower uncertainty with its approach.
- A French conference paper estimates fitted-surface parameters and their uncertainties from per-point coordinate uncertainties, by non-linear optimisation [Jalid et al. 2009](../../sources/s/surface-parameter-uncertainty-cmm_jalid_2009.md).
- A Brazilian thesis propagates the uncertainty of the 21 calibrated geometric errors of a CMM through volumetric-error equations to the uncertainty of a point [Camargo 2000](../../sources/c/cmm-uncertainty-volumetric-error-methodology_camargo_2000.md).
- A Czech thesis comparing substitution and Monte Carlo on a nano-CMM is on [Simulation, virtual instruments and software validation](simulation-and-virtual-experiments.md).

## Gaps and open questions

- ISO/TS 17865, cited by DKD-R 4-5, was not found.
- Several theses on task-specific and multi-sensor uncertainty were blocked, as was a paper on form-assessment uncertainty in coordinate metrology.
- The Japanese review articles and the point-cloud model were not read.
- No source in this area treats task-specific uncertainty of CT surface points directly; see [Propagating uncertainty through point clouds and fitted features](../../stages/point-cloud-uncertainty-propagation.md).

## See also

- [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md) — calibrated workpieces and orientations applied to CT.
- [Task-specific uncertainty and test-process suitability for CT](../ct-standards-and-verification/ct-task-specific-uncertainty-standards.md) — CT guidelines and national studies on task-specific uncertainty.
- [Reference objects and calibration artefacts](../reference-objects/README.md) — the calibrated objects these routes need.
- [The measurand and verification of tolerances](../tolerancing-gdt-gps/tolerance-measurand-and-verification.md) — what is being measured for a tolerance.

## Sources

- [Abe 2008](../../sources/c/coordinate-metrology-uncertainty-estimation_abe_2008.md) — 三次元座標計測の不確かさ推定
- [ASME B89.7](../../sources/a/asme-b89-7-series-other_asme.md) — ASME B89.7 — series, other documents: B89.7.1 (guidelines for addressing measurement uncertainty in the development and application of ASME B89 standards); B89.7.2 …
- [ASME B89.7.3.2-2007](../../sources/a/asme-b89-7-3-2-dimensional-uncertainty_asme_2007.md) — ASME B89.7.3.2-2007 — Guidelines for the Evaluation of Dimensional Measurement Uncertainty
- [Camargo 2000](../../sources/c/cmm-uncertainty-volumetric-error-methodology_camargo_2000.md) — Uma metodologia para o cálculo da incerteza das medições a três coordenadas
- [Cheng et al. 2018](../../sources/t/task-oriented-uncertainty-cmm-gps_cheng_2018.md) — Evaluation and Optimization of Task-oriented Measurement Uncertainty for Coordinate Measuring Machines Based on Geometrical Product Specifications
- [DIN 1319](../../sources/d/din-1319-series_din.md) — DIN 1319 — Grundlagen der Meßtechnik / Fundamentals of metrology — Teil 1:1995-01 Grundbegriffe (basic terms; 35 pp.); Teil 2:2005-10 Begriffe für Messmittel (terms for …
- [DKD Technical Committee Length 2023](../../sources/c/cmm-application-guideline-dkd-r-4-5_dkd_2023.md) — Guideline DKD-R 4-5 Application of Coordinate Measuring Machines (CMMs)
- [Hennebelle 2007](../../sources/c/cmm-uncertainty-gears-equivalent-defects_hennebelle_2007.md) — Détermination des incertitudes de mesures sur machines à mesurer tridimensionnelles : application aux engrenages
- [ISO 14253-2:2011](../../sources/i/iso-14253-2-gps-uncertainty-puma_iso_2011.md) — ISO 14253-2:2011 — GPS — Inspection by measurement of workpieces and measuring equipment — Part 2: Guidance for the estimation of uncertainty in GPS measurement, in …
- [ISO 15530-3:2011](../../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md) — ISO 15530-3:2011 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 3: Use of calibrated workpieces or measurement standards
- [ISO/TS 15530-1:2013](../../sources/i/iso-ts-15530-1-cmm-uncertainty-overview_iso_2013.md) — ISO/TS 15530-1:2013 — GPS — Coordinate measuring machines (CMM): Technique for determining the uncertainty of measurement — Part 1: Overview and metrological …
- [ISO/TS 15530-2:2026](../../sources/i/iso-ts-15530-2-multiple-orientations_iso_2026.md) — ISO/TS 15530-2:2026 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 2: Use of multiple workpiece orientations and calibrated simple …
- [Jalid et al. 2009](../../sources/s/surface-parameter-uncertainty-cmm_jalid_2009.md) — Evaluation des incertitudes de mesure sur une machine à mesurer tridimensionnelle : nouvelle méthode d'estimation des paramètres de surface et incertitudes associées
- [Senin et al. 2021](../../sources/s/statistical-point-cloud-uncertainty_senin_2021.md) — Statistical point cloud model to investigate measurement uncertainty in coordinate metrology
- [Takamasu et al. 2003a](../../sources/a/artifact-calibration-cmm-uncertainty_takamasu_2003.md) — 高増潔 Takamasu, K.; 古谷涼秋 Furutani, R.; 下嶋賢 Shimojima, K.; 佐藤理 Sato, O. — 座標測定機のアーティファクト校正 (Artifact calibration of coordinate measuring machines), series in 精密工学会
- [Takamasu et al. 2003b](../../sources/f/form-deviation-uncertainty-feature-metrology_takamasu_2003.md) — 形体計測における不確かさの見積り（第2報）円形体の計測における形状偏差の寄与
- [VDI/VDE 2617 Blatt 11:2011-03](../../sources/v/vdi-vde-2617-11-cmm-uncertainty-budgets_vdi_2011.md) — VDI/VDE 2617 Blatt 11:2011-03 — Genauigkeit von Koordinatenmessgeräten — Kenngrößen und deren Prüfung — Ermittlung der Unsicherheit von Messungen auf …
- [Vrba et al. 2015](../../sources/u/uncertainty-complex-surfaces-cmm_vrba_2015.md) — Different Approaches in Uncertainty Evaluation for Measurement of Complex Surfaces Using Coordinate Measuring Machine
- [Wilhelm et al. 2001](../../sources/t/task-specific-uncertainty-coordinate-measurement_wilhelm_2001.md) — Task Specific Uncertainty in Coordinate Measurement

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 "Dimensional (GPS) uncertainty and task-specific uncertainty" with the snowball and language-sweep additions; L3 coverage and gaps
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06 (dimensional / task-specific); § 3.3 (calibrated workpieces); § 4 track T05

<!-- referenced-by:start -->
## Referenced by

- [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: T](../../glossary/t.md)
- [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md)
- [Measurement uncertainty and conformity](README.md)
- [Metrology vocabulary and basic concepts](metrology-vocabulary.md)
- [Propagating uncertainty through point clouds and fitted features](../../stages/point-cloud-uncertainty-propagation.md)
- [Simulation, virtual instruments and software validation](simulation-and-virtual-experiments.md)
- [Task-specific uncertainty and test-process suitability for CT](../ct-standards-and-verification/ct-task-specific-uncertainty-standards.md)
- [The GUM and measurement models](gum-and-measurement-models.md)
- [The VDI/VDE 2630 guideline series](../ct-standards-and-verification/vdi-vde-2630-series.md)
- [Uncertainty (stage Q)](../../stages/Q-uncertainty.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
