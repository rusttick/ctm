[Home](../README.md) › [Stages](README.md) › [Q — Uncertainty](Q-uncertainty.md) › Experimental uncertainty routes

# Experimental uncertainty routes

An experimental route finds the [measurement uncertainty](../glossary/m.md#measurement-uncertainty) of a CT measurement by scanning objects whose sizes are known, under the same conditions as the part, and treating the differences statistically.
It covers the whole chain at once, from scan to fitted value, but it needs calibrated parts or artefacts and data from a [reconstructed volume](../glossary/r.md#reconstructed-volume) onward.

## In brief

- The [substitution method](../glossary/s.md#substitution-method) scans a [calibrated workpiece](../glossary/c.md#calibrated-workpiece) like the part many times; it is the standard route for coordinate measuring machines, and a German guideline applies it to CT.
- When no similar part can be calibrated, one route builds the budget from the system's [maximum permissible error](../glossary/m.md#maximum-permissible-error), found on several artefacts.
- Another repeats the scan of the part in several orientations and corrects scale with a simple calibrated standard (the [multiple measurements approach](../glossary/m.md#multiple-measurements-approach)).
- A European project developed the orientation route for coordinate measuring machines; it reports a CT trial as encouraging.
- Reported comparisons on CT: the orientation route came close to substitution; the maximum-permissible-error route gave a larger [uncertainty](../glossary/u.md#uncertainty) on one part.
- All of these bypass the stage-by-stage chain. They need calibrated references and data at [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md) or [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md).

## Substitution with calibrated workpieces

- ISO 15530-3 evaluates the uncertainty of one measuring task from repeated measurements of a calibrated workpiece of similar size and geometry; it also sets [reverification tests](../glossary/r.md#reverification-test) and [interim checks](../glossary/i.md#interim-check)
  [ISO 15530-3:2011](../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md). The record holds its scope only.
- The German guideline VDI/VDE 2630-2.1 applies this to CT and adds [test-process suitability](../glossary/t.md#test-process-suitability) [VDI/VDE 2630-2.1](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md).
  - Its worked example (corrigendum tables) repeats each measurement 20 times over three days with three operators, on one calibrated and three uncalibrated workpieces.
  - [Uncertainty budget](../glossary/u.md#uncertainty-budget) terms: calibration of the workpiece, its drift between recalibrations, the measurement process, and the workpiece itself (form, [roughness](../glossary/r.md#roughness), thermal expansion).
  - A [systematic deviation](../glossary/b.md#bias) is not corrected but added to the [expanded uncertainty](../glossary/s.md#standard-uncertainty), with [coverage factor](../glossary/c.md#coverage-factor) k = 2.
  - An annex covers inaccessible features and free-form surfaces.
- The limit of the route: the reference must resemble the part, and internal or very small features often cannot be calibrated on a more accurate instrument
  [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md) [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md).
- One group notes that substitution should also account for texture and form effects in which the reference differs from the part [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md).

## Budget from the maximum permissible error

- This route determines the system's maximum permissible error on several calibrated artefacts and uses it as one global error term in an adapted ISO 14253-2 budget [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md).
  - The artefacts varied in feature type (spheres, internal and external features), material, size and orientation.
  - Budget terms: the reference, [repeatability](../glossary/r.md#repeatability), scale, and residual bias.
  - Tested by micro-CT on a polymer dog-bone part and a miniature dental file, with two surface strategies: the [ISO50 threshold](../glossary/i.md#iso50-threshold), and a local method with a bias-compensated offset.
  - On the dog-bone part the [expanded uncertainty](../glossary/s.md#standard-uncertainty) (95 %) was about 7.5–9.9 µm by this route against about 5–6 µm by VDI/VDE 2630-2.1 (approximate, as attributed).
  - The reference term dominated both budgets: 4 µm against 2.6 µm.
- Stated limits: the maximum permissible error is a global figure, valid only inside the calibrated range of sizes, and rests on the artefacts measured.

## Multiple orientations with simple standards

### On CT: lattice struts

- [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md) applied the multiple measurements approach to thin struts of Ti6Al4V made by [laser powder bed fusion](../glossary/l.md#laser-powder-bed-fusion), nominally 0.4 mm across.
  - Systematic errors from geometry and artefacts were turned into random ones by scanning the part in five orientations and taking the variance.
  - Scale was corrected with six 1 mm spheres on a carbon-fibre support; the standard need not resemble the part.
  - Check: a dismountable sample with 0.4 mm pins calibrated on a tactile [coordinate measuring machine](../glossary/c.md#coordinate-measuring-machine) gave a [normalised error](../glossary/n.md#normalised-error) E_n below 1 for every pin.
  - The expanded uncertainty came very close to that of substitution.
  - Conditions: 180 kV, 38 µA, 2 s exposure, 9 µm voxels. A two-page paper; other geometries are not shown.

### Method A of the European project

- The EUCoM project developed three methods for [task-specific uncertainty](../glossary/t.md#task-specific-uncertainty) of coordinate measurements [EUCoM consortium 2022](../sources/e/eucom-final-publishable-report_euramet_2022.md).
- Method A is a [Type A evaluation](../glossary/t.md#type-a-evaluation) after the measurement:
  - The workpiece is measured in four orientations (home and 90° turns about each axis), 3 to 5 times each.
  - [Analysis of variance](../glossary/a.md#analysis-of-variance) separates the effect of the machine geometry from repeatability.
  - A calibrated test sphere gives the [probing error](../glossary/p.md#probing-error); a few calibrated length standards give the [scale error](../glossary/s.md#scale-error).
  - For form [measurands](../glossary/m.md#measurand) it works per point on signed local deviations, or on a maximum-entropy assumption when raw points are hidden.
- Stated limits: turning a large, heavy part by 90° is impractical; the method does not see probe sampling combined with [form error](../glossary/f.md#form-error), nor thermal effects that are not synchronised with the turns.
- The report states that a slight adaptation was tried on CT with encouraging results, and that ISO/TC 213 took method A as input for ISO 15530-2 (as attributed).
- The procedure report sets out each step and the spreadsheet calculation [Sato & Balsamo 2021](../sources/e/eucom-d1-report_euramet_2022.md).
  - It names two uses: calibrating workpieces that later serve for substitution, and verifying [conformity](../glossary/c.md#conformity) under ISO 14253-1.
  - It is validated for tactile machines only; other systems may be covered.
- A [validation](../glossary/v.md#validation) campaign on prismatic and free-form artefacts compared the methods with reference uncertainties by E_n [Frese et al. 2022](../sources/e/eucom-d3-d4-report_euramet_2022.md).
  - Method A mostly agreed with the reference and was consistent with itself, tending to be higher than the reference.
  - In some cases it was possibly too high; comparisons of method A with itself failed more often than against the reference, which the report says may mean underestimation and calls for follow-up.
  - The machine-geometry term was the main cause of variability on free-form parts.
- ISO/TS 15530-2:2026 standardises multiple orientations with calibrated simple standards for tactile machines [ISO/TS 15530-2:2026](../sources/i/iso-ts-15530-2-multiple-orientations_iso_2026.md).
  Its uncertainty describes the single measurement, not the test uncertainty used for checking a maximum permissible error.

## A budget for defect sizes

- One study built a [GUM](../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement) budget for the size of an internal [defect](../glossary/d.md#defect), using a calibrated aluminium cylinder with a drilled hole as the "defect" [Song & Zhang 2023](../sources/c/ct-defect-size-uncertainty_song_2023.md).
  - Terms: measurement process, detector pixel size, spatial and [density resolution](../glossary/d.md#density-resolution), dynamic error, calibration of the test piece, temperature and bias.
  - The expanded uncertainty of the defect length was about 0.2 mm (k = 2); one test piece and one system.

## What each route needs

| route | reference needed |
|-------|------------------|
| substitution | a calibrated workpiece like the part |
| maximum permissible error | several calibrated artefacts; any part |
| multiple orientations, method A | the part in 4–5 orientations, plus a calibrated sphere and length standards |

## Gaps and open questions

- How the calibration uncertainty of an artefact carries over to real parts of other material and size is open.
- The project spreadsheets are recorded as a tool, but the workbooks were not opened and the data set was not downloaded.
- No source compares the three routes on the same CT parts.
- Several CT uncertainty papers behind publisher or bot walls were not read; they are listed in the [access lists](../glossary/a.md#access-list).

## See also

- [Uncertainty (stage Q)](Q-uncertainty.md) — the parent stage page.
- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md) — where calibrated workpieces, artefacts and scale standards come from.
- [Propagating uncertainty through point clouds and fitted features](point-cloud-uncertainty-propagation.md) — the project's a priori methods (B1, B2).
- [Task-specific uncertainty in coordinate measurement](../topics/uncertainty-and-conformity/task-specific-dimensional-uncertainty.md) — the coordinate-metrology frameworks behind these routes.
- [Task-specific uncertainty and test-process suitability for CT](../topics/ct-standards-and-verification/ct-task-specific-uncertainty-standards.md) — the German guidelines that apply the routes to CT.
- [Workpiece-like reference objects and master samples](../topics/reference-objects/workpiece-like-reference-objects.md) — calibrated workpieces and master samples.

## Sources

- [EUCoM consortium 2022](../sources/e/eucom-final-publishable-report_euramet_2022.md) — Final publishable report, EMPIR 17NRM03 EUCoM "Standards for the evaluation of the uncertainty of coordinate measurements in industry"
- [Frese et al. 2022](../sources/e/eucom-d3-d4-report_euramet_2022.md) — EUCoM Deliverables D3 and D4: validation report describing results of uncertainty evaluations (against the GUM) of the developed methods, prismatic and freeform
- [ISO 15530-3:2011](../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md) — ISO 15530-3:2011 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 3: Use of calibrated workpieces or measurement standards
- [ISO/TS 15530-2:2026](../sources/i/iso-ts-15530-2-multiple-orientations_iso_2026.md) — ISO/TS 15530-2:2026 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 2: Use of multiple workpiece orientations and calibrated simple …
- [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md) — Experimental approach for the uncertainty assessment of 3D complex geometry dimensional measurements using computed tomography at the mm and sub-mm scales
- [Sato & Balsamo 2021](../sources/e/eucom-d1-report_euramet_2022.md) — EUCoM Deliverable D1: report describing the procedure for a posteriori (type A) evaluation of measurement uncertainty
- [Song & Zhang 2023](../sources/c/ct-defect-size-uncertainty_song_2023.md) — 工业CT系统检测过程中缺欠尺寸的测量不确定度 [Measurement uncertainty of defect (missing) dimensions in the detection process of industrial CT systems]
- [VDI/VDE 2630 Blatt 2.1:2015-06](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md) — VDI/VDE 2630 Blatt 2.1:2015-06 — Bestimmung der Messunsicherheit und der Prüfprozesseignung von Koordinatenmessgeräten mit CT-Sensoren / Determination of the uncertainty …
- [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md) — Uncertainty determination of X-ray computed tomography dimensional measurements of additively manufactured metal lattice structures. euspen's 21st International …

## Built from

- [areas/T01/digest.md](../../areas/T01/digest.md) — topics 2 and 7; topic note "Experimental routes compared by what they need"
- [overviews/T12.md](../../overviews/T12.md) — § 2.5 rows Q and R; § 3.3 step 14; § 4.1 row "Q, R (whole chain, experimental)"
- [overviews/P0.md](../../overviews/P0.md) — § 3.1; § 5.1 block T01 (P0-09 item)
- [STATUS.md](../../STATUS.md) — "Open items": the project spreadsheets

<!-- referenced-by:start -->
## Referenced by

- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md)
- [Glossary: A](../glossary/a.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: U](../glossary/u.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Laboratory uncertainty guides and top-down evaluation](../topics/uncertainty-and-conformity/laboratory-guides-and-top-down-uncertainty.md)
- [Measurement system analysis and capability](../topics/uncertainty-and-conformity/measurement-capability-and-msa.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Processing stages](README.md)
- [Propagating uncertainty through point clouds and fitted features](point-cloud-uncertainty-propagation.md)
- [Scale correction (stage G)](G-scale-correction.md)
- [Scan planning (stage A)](A-scan-planning.md)
- [Task-specific uncertainty and test-process suitability for CT](../topics/ct-standards-and-verification/ct-task-specific-uncertainty-standards.md)
- [Task-specific uncertainty in coordinate measurement](../topics/uncertainty-and-conformity/task-specific-dimensional-uncertainty.md)
- [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md)
- [The VDI/VDE 2630 guideline series](../topics/ct-standards-and-verification/vdi-vde-2630-series.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Workpiece-like reference objects and master samples](../topics/reference-objects/workpiece-like-reference-objects.md)
<!-- referenced-by:end -->
