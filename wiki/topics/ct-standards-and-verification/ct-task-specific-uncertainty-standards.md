[Home](../../README.md) › [Topics](../README.md) › [CT standards and performance verification](README.md) › Task-specific uncertainty for CT

# Task-specific uncertainty and test-process suitability for CT

An [acceptance test](../../glossary/a.md#acceptance-test) says how well a CT system measures spheres and lengths; the [uncertainty](../../glossary/u.md#uncertainty) of one feature on one real part needs a separate evaluation, and the documents for that are German guidelines and the general ISO 15530 series.
This page describes those documents and the national studies that built CT budgets without them; the methods are on the stage pages.

## In brief

- VDI/VDE 2630-2.1 (2015) finds the [task-specific uncertainty](../../glossary/t.md#task-specific-uncertainty) of a CT measurement with [calibrated workpieces](../../glossary/c.md#calibrated-workpiece) and compares it with the tolerance as a [test-process suitability](../../glossary/t.md#test-process-suitability) ratio.
- A free 2023 corrigendum replaces its worked example: 20 repeats over three days by three operators, a budget of five terms, and a suitability ratio checked against a limit.
- Simulation may replace calibrated workpieces only after two [qualifications](../../glossary/q.md#qualification): of the simulation software (draft part 2.2) and of the digital replica of the measurement (planned part 2.3).
- VDI/VDE 2630-1.2 lists the influencing variables and is described as the basis for CT uncertainty.
- Chinese, Czech and other national studies built CT budgets from ISO/TS 15530-3, the GUM or ISO 5725; no Chinese [calibration specification](../../glossary/c.md#calibration-specification) for dimensional CT was found.
- The [test value uncertainty](../../glossary/t.md#test-value-uncertainty) of an acceptance test is a different quantity: see [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md).

## VDI/VDE 2630-2.1: calibrated workpieces

- Scope: a procedure for the task-specific uncertainty of [coordinate measuring machines](../../glossary/c.md#coordinate-measuring-machine) with CT sensors and, with the tolerance, the test-process suitability ratio, so that measuring and manufacturing processes can be matched [VDI/VDE 2630-2.1](../../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md).
- It uses the experimental approach of ISO 15530-3 [ISO 15530-3:2011](../../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md).
- Contents: uncertainty and suitability, influences on the uncertainty of the test process, determination with calibrated workpieces, verification of suitability, and an [interim check](../../glossary/i.md#interim-check).
- Annex A is a worked example; Annex B treats special cases such as inaccessible features and free-form surfaces.
- The 2023 corrigendum, read in full, replaces the Annex A tables and the data files of the guideline's CD-ROM. Its example:
  - 20 repeated measurements over three days by three operators, of one calibrated and three uncalibrated workpieces per characteristic;
  - u_cal from the [calibration certificate](../../glossary/c.md#calibration-certificate), u_drift from recalibration, u_P for the measurement process (including the uncalibrated parts, m = 4 workpieces);
  - u_W for the workpiece: form and [roughness](../../glossary/r.md#roughness) are included in u_P when the Annex A conditions hold; a thermal term comes from the temperature range and the expansion coefficient of steel;
  - the systematic deviation b is not corrected but added to U (k = 2).
- Suitability: a ratio g_PP is compared with a limit G_PP.
  - A position characteristic with tolerance 0.2 mm is checked against G_PP 0.3.
  - A diameter example gives U_MP ≈ 0.058 mm and g_PP 0.29, so the process is suitable.
- One- and two-sided tolerances are handled as in VDI/VDE 2617 Blatt 8 for coordinate measuring machines [VDI/VDE 2617-8](../../sources/v/vdi-vde-2617-8-test-process-suitability-cmm_vdi_2018.md).
- The automotive handbook VDA 5 is the related German capability document [VDA Volume 5](../../sources/v/vda5-measurement-test-processes_vda_2021.md); see [Measurement system analysis and capability](../uncertainty-and-conformity/measurement-capability-and-msa.md).
- How the route is applied to CT is on [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md).

## VDI/VDE 2630-2.2 and 2.3: simulation

- The draft part 2.2 (January 2026, German only, 24 pages) sets requirements for X-ray transmission simulation software and a test framework for its [basic qualification](../../glossary/b.md#basic-qualification) [VDI/VDE 2630-2.2 (draft)](../../sources/v/vdi-vde-2630-2-2-simulation-software-draft_vdi_2026.md).
  - The tests check basic functions and sufficient physical correctness for dimensional CT of industrial parts.
  - Named 2D tests: free beam, hole foil, half-space edge (two tests), double-wire bridge and [step wedge](../../glossary/s.md#step-wedge); plus one 3D test.
  - Annexes cover an evaluation software, a JSON file interface for describing scenarios, and a list of provided files.
  - A passed basic qualification is stated as a precondition for using simulation to find task-specific uncertainty under GUM Supplement 1 and VDI/VDE 2617 Blatt 7 [GUM Supplement 1 (JCGM 101)](../../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md) [VDI/VDE 2617-7](../../sources/v/vdi-vde-2617-7-cmm-uncertainty-simulation_vdi_2008.md).
- The planned part 2.3 (August 2027) will test whether the dimensional results of a digital model of a specific CT measurement agree with the real measurement under defined boundary conditions [VDI/VDE 2630-2.3 (project)](../../sources/v/vdi-vde-2630-2-3-digital-twin-project_vdi.md).
  - It is stated as the second precondition, beside the basic software qualification. See [digital twin](../../glossary/d.md#digital-twin).
- The general simulation route for coordinate measuring machines is ISO/TS 15530-4 [ISO/TS 15530-4:2008](../../sources/i/iso-ts-15530-4-simulation_iso_2008.md).
- How simulation is used for CT uncertainty is on [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md) and [Simulation, virtual instruments and software validation](../uncertainty-and-conformity/simulation-and-virtual-experiments.md).

## Influencing variables: VDI/VDE 2630-1.2

- The guideline identifies the typical influences on dimensional CT results and gives a good practice guide [VDI/VDE 2630-1.2](../../sources/v/vdi-vde-2630-1-2-influencing-variables_vdi_2018.md).
- Its planned revision is described as the basis for determining CT [measurement uncertainty](../../glossary/m.md#measurement-uncertainty). See [The VDI/VDE 2630 guideline series](vdi-vde-2630-series.md).

## National studies of CT uncertainty

- China, ISO/TS 15530-3 on an NDT CT [Li et al. 2021](../../sources/i/industrial-ct-dimensional-uncertainty-evaluation_li_2021.md):
  - a 450 kV system built by the institute, a two-sphere artefact of silicon nitride balls (19.05 mm diameter, 38.10 mm apart), U = k·√(u_cal² + u_p² + u_w² + u_b²);
  - nine repeats instead of the at least 20 the method asks, because of scan time; 50 % iso-value threshold and least-squares sphere fit;
  - b about −29 to −30 µm, about 90 % of the budget; U (k = 2) 65.6 and 64.7 µm for the diameters and 60.7 µm for the centre distance;
  - the authors state that China had no recognised specification for CT uncertainty and that CT dimensional results were generally not traceable.
- China, size of an internal [defect](../../glossary/d.md#defect), after the Chinese GUM (JJF 1059.1-2012) [Song & Zhang 2023](../../sources/c/ct-defect-size-uncertainty_song_2023.md):
  - a calibrated aluminium cylinder (80 mm × 30 mm) with a drilled hole of 1.5 mm × 8 mm stands in for a defect; ten repeats; a 300 kV microfocus source;
  - corrections for process, detector pixel size, [spatial resolution](../../glossary/s.md#spatial-resolution), [density resolution](../../glossary/d.md#density-resolution), dynamic error, test-piece calibration, temperature and bias, all with sensitivity coefficient 1;
  - largest contributors: process, pixel size, spatial [resolution](../../glossary/r.md#resolution) and systematic error; expanded uncertainty of the defect length about 0.2 mm (k = 2), as stated;
  - pixel-size and resolution terms were taken as uniform distributions from the maker's specifications.
- China, calibration method for dimensional CT, from the abstract only: a municipal metrology institute states that the lack of a calibration specification makes CT results hard to trace [Zhan & Yao 2024](../../sources/i/industrial-ct-dimensional-calibration-method_zhan_2024.md).
- Czech Republic, an [instrument uncertainty](../../glossary/i.md#instrument-uncertainty) for a micro-CT [Budiš 2013](../../sources/x/xray-microtomography-metrology-comparison_budis_2013.md):
  - three carbon-fibre [ball bars](../../glossary/b.md#ball-bar) with ruby spheres (100, 40 and 4 mm, calibrated on a CMM with U = 1–2 µm), scanned at magnifications 2.88, 7.2 and 72, five repeats each;
  - bias and dispersion, after ČSN ISO 5725, fitted as functions of pixel size, so that one uncertainty serves any resolution in the calibrated range;
  - both grow as magnification falls, as stated; no CT-specific standard was applied.
- The general ISO 5725 accuracy series is recorded elsewhere [ISO 5725 series](../../sources/i/iso-5725-accuracy-trueness-precision_iso.md); see [Metrology vocabulary and basic concepts](../uncertainty-and-conformity/metrology-vocabulary.md).
- No Chinese national or local calibration specification (JJF) for dimensional CT was found.

## Gaps and open questions

- Only the part 2.1 corrigendum was read in full; the rest of the guideline text is behind a paywall.
- Part 2.3 is not yet published, so the test for a digital replica is not in the record.
- Chinese papers on CT linear-size uncertainty (2016, 2018) remain unread.
- The national studies use one system and one artefact each; none applies the German guideline.

## See also

- [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md) — how calibrated workpieces become an uncertainty.
- [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md) — the simulation route for CT.
- [Task-specific uncertainty in coordinate measurement](../uncertainty-and-conformity/task-specific-dimensional-uncertainty.md) — the ISO 15530 series and VDI/VDE 2617.
- [Uncertainty (stage Q)](../../stages/Q-uncertainty.md) — the uncertainty stage of the pipeline.

## Sources

- [Budiš 2013](../../sources/x/xray-microtomography-metrology-comparison_budis_2013.md) — Srovnání možností uplatnění rentgenové mikrotomografie v metrologii s konvenčními přístupy [Comparison of X-ray microtomography possibilities of application in metrology …
- [ISO 15530-3:2011](../../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md) — ISO 15530-3:2011 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 3: Use of calibrated workpieces or measurement standards
- [ISO 5725](../../sources/i/iso-5725-accuracy-trueness-precision_iso.md) — ISO 5725 — series — Accuracy (trueness and precision) of measurement methods and results: Part 1 general principles and definitions; Part 2 basic method for …
- [ISO/TS 15530-4:2008](../../sources/i/iso-ts-15530-4-simulation_iso_2008.md) — ISO/TS 15530-4:2008 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 4: Evaluating task-specific measurement uncertainty using simulation
- [JCGM 2008b](../../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md) — Evaluation of measurement data — Supplement 1 to the GUM — Propagation of distributions using a Monte Carlo method
- [Li et al. 2021](../../sources/i/industrial-ct-dimensional-uncertainty-evaluation_li_2021.md) — 工业计算机断层成像几何尺寸测量不确定度评定 [Uncertainty determination for dimensional measurements with industrial computed tomography]
- [Song & Zhang 2023](../../sources/c/ct-defect-size-uncertainty_song_2023.md) — 工业CT系统检测过程中缺欠尺寸的测量不确定度 [Measurement uncertainty of defect (missing) dimensions in the detection process of industrial CT systems]
- [VDA QMC 2021](../../sources/v/vda5-measurement-test-processes_vda_2021.md) — VDA Band 5: Mess- und Prüfprozesse — Eignung, Planung und Management (Measurement and inspection processes — capability, planning and management)
- [VDI/VDE 2617 Blatt 7:2008-09](../../sources/v/vdi-vde-2617-7-cmm-uncertainty-simulation_vdi_2008.md) — VDI/VDE 2617 Blatt 7:2008-09 — Genauigkeit von Koordinatenmessgeräten — Kenngrößen und deren Prüfung — Ermittlung der Unsicherheit von Messungen auf …
- [VDI/VDE 2617 Blatt 8:2018-10](../../sources/v/vdi-vde-2617-8-test-process-suitability-cmm_vdi_2018.md) — VDI/VDE 2617 Blatt 8:2018-10 — Genauigkeit von Koordinatenmessgeräten — Kenngrößen und deren Prüfung — Prüfprozesseignung von Messungen mit Koordinatenmessgeräten / Test …
- [VDI/VDE 2630 Blatt 1.2:2018-06](../../sources/v/vdi-vde-2630-1-2-influencing-variables_vdi_2018.md) — VDI/VDE 2630 Blatt 1.2:2018-06 — Computertomografie in der dimensionellen Messtechnik — Einflussgrößen auf das Messergebnis und Empfehlungen für dimensionelle …
- [VDI/VDE 2630 Blatt 2.1:2015-06](../../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md) — VDI/VDE 2630 Blatt 2.1:2015-06 — Bestimmung der Messunsicherheit und der Prüfprozesseignung von Koordinatenmessgeräten mit CT-Sensoren / Determination of the uncertainty …
- [VDI/VDE 2630 Blatt 2.2](../../sources/v/vdi-vde-2630-2-2-simulation-software-draft_vdi_2026.md) — VDI/VDE 2630 Blatt 2.2 — Entwurf:2026-01 Bestimmung der Messunsicherheit durch Simulation — Basisqualifizierung von Software zur Durchstrahlungssimulation / …
- [VDI/VDE 2630 Blatt 2.3](../../sources/v/vdi-vde-2630-2-3-digital-twin-project_vdi.md) — VDI/VDE 2630 Blatt 2.3 — Bestimmung der Messunsicherheit durch Simulation — Qualifizierung von digitalen Nachbildungen von CT-Simulationen / Qualification of digital …
- [Zhan & Yao 2024](../../sources/i/industrial-ct-dimensional-calibration-method_zhan_2024.md) — 尺寸测量型工业CT的校准方法研究 [Research on calibration method of industrial CT for dimensional measurement]

## Built from

- [areas/P0-07/digest.md](../../../areas/P0-07/digest.md) — L2 topic "Task-specific uncertainty and process suitability"; L3 language-sweep additions (China, Czech)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-07; § 3.1; § 4 track T01 and stage table (row Q)

<!-- referenced-by:start -->
## Referenced by

- [Acceptance and reverification test documents for CT](ct-acceptance-test-documents.md)
- [CT standards and performance verification](README.md)
- [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: T](../../glossary/t.md)
- [National CT standards and practice](national-ct-standards.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
- [Operator choices in CT performance tests](operator-choices-in-ct-verification.md)
- [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md)
- [Task-specific uncertainty in coordinate measurement](../uncertainty-and-conformity/task-specific-dimensional-uncertainty.md)
- [The VDI/VDE 2630 guideline series](vdi-vde-2630-series.md)
- [Uncertainty (stage Q)](../../stages/Q-uncertainty.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
