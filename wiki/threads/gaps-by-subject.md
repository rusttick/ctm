[Home](../README.md) › [Threads](README.md) › [Gaps and open questions](gaps-and-open-questions.md) › By subject

# Gaps by subject

This page lists the open questions and missing sources of the background research, subject by subject, in the order of the topic folders.
Each group names the topic pages whose "Gaps and open questions" section gives the detail; the gaps by [processing stage](../glossary/p.md#processing-stage) are on [Gaps by processing stage](gaps-by-stage.md).

## In brief

- Many questions are about how documents relate: two decision-rule documents in one contract, ISO and ASME [datums](../glossary/d.md#datum), overlapping report forms, national [defect](../glossary/d.md#defect) schemes.
- Several basic definitions are left open by the standards themselves: the ISO default filter, the [operative measurand](../glossary/m.md#measurand) of zone tolerances, which spacing is "the [calibrated voxel size](../glossary/v.md#voxel-size)".
- No source archives or signs CT data, and none says which certificate carries a [first article](../glossary/f.md#first-article-inspection) report.
- Composition data for several common engineering materials, and dimensional data for heavy metals and MeV CT, are missing.
- Many of the key texts are paywalled standards or walled papers, listed in the [access lists](../glossary/a.md#access-list).

## First article inspection

- How many [first articles](../glossary/f.md#first-article) are inspected; whether volumetric reports are accepted; how [uncertainty](../glossary/u.md#uncertainty) is stated in first article records.
- Product-specific fixtures; thresholds for a lapse in production; mapping a frozen process.
- Detail: [First article inspection](../topics/first-article-inspection/README.md), [Measuring and recording results in first article inspection](../topics/first-article-inspection/fai-measurement-and-results.md), [National first article regimes](../topics/first-article-inspection/fai-national-regimes.md).

## Tolerancing

- ISO 1101 partitioning and default filter; optional zone [modifiers](../glossary/m.md#modifier); no default [roundness](../glossary/r.md#roundness) filter or probe tip; no operative measurand for zone tolerances.
- ISO statistical size against the ASME [statistical tolerance](../glossary/s.md#statistical-tolerancing); ISO 16610 filters and related standards not recorded; edition change lists paywalled.
- Product-standard dialects for extrusions, forgings and gears not read; Japanese texts unverified.
- Detail: [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md), [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md), [Statistical and population tolerancing](../topics/tolerancing-gdt-gps/statistical-tolerancing.md), [Tolerancing specific to manufacturing processes](../topics/tolerancing-gdt-gps/process-specific-tolerancing.md), [Tolerancing dialects and CAD inputs across the pipeline](tolerancing-and-cad-inputs.md).

## CAD and PMI inputs

- How [general tolerances](../glossary/g.md#general-tolerance) and "unless otherwise specified" notes are represented; rounding rules in ASME and ISO; tolerances on tessellated-only nominals.
- How a file declares its governing standard and edition; stable identifiers from CAD to results; marking authoritative against reference data.
- Point-cloud nominals from reverse engineering are not covered.
- Detail: [CAD and PMI inputs](../topics/cad-and-pmi-inputs/README.md), [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md), [Linking the definition to inspection data](../topics/cad-and-pmi-inputs/definition-to-inspection-links.md).

## CT data formats

- No container requires [cone-beam](../glossary/c.md#cone-beam) distances or per-projection vectors; conversions between geometry conventions exist only pairwise.
- Voxel centre or corner is not stated in several formats; which spacing is "the calibrated voxel size".
- [DICONDE files](../glossary/d.md#diconde) reuse patient-module tags; access copies may rescale [grey values](../glossary/g.md#grey-value); no source on archiving CT data in any language.
- Detail: [CT data formats and metadata](../topics/ct-data-formats/README.md), [Describing projection geometry in files](../topics/ct-data-formats/projection-geometry-conventions.md), [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md), [Archiving CT data](../topics/ct-data-formats/ct-data-archival.md).

## Report formats

- How the aerospace form, the American reporting standard, QIF results, space-sector document definitions and the DICOM report overlap or conflict.
- No free first article report clause outside aerospace; field lists of the automotive warrant and the German report not read.
- Detail: [Report and output formats](../topics/report-formats/README.md), [First article and approval report forms](../topics/report-formats/fai-and-approval-report-forms.md), [Uncertainty in reports and result formats](../topics/report-formats/uncertainty-in-report-formats.md).

## Measurement uncertainty and conformity

- How JCGM 106 and ISO 14253-1 relate in one contract; combining decisions over hundreds of characteristics.
- How capability ratios map onto GUM budgets for complex geometry; when a [virtual experiment](../glossary/v.md#virtual-experiment) may stand in for a GUM evaluation.
- [Traceability](../glossary/m.md#metrological-traceability) when an upstream result is only a [conformity](../glossary/c.md#conformity) statement.
- Detail: [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md), [Decision rules and the risk of wrong decisions](../topics/uncertainty-and-conformity/decision-rules-and-conformity-risk.md), [Measurement system analysis and capability](../topics/uncertainty-and-conformity/measurement-capability-and-msa.md).

## CT standards and verification

- Which document an [acceptance test](../glossary/a.md#acceptance-test) should cite while no ISO part is published; scoring of comparisons with poorly known task uncertainties and few participants.
- Separating operator choices (threshold, fit, filter) from system performance; CAD-based [surface determination](../glossary/s.md#surface-determination) in tests.
- The reports of the CT [interlaboratory comparisons](../glossary/i.md#interlaboratory-comparison) are walled.
- Detail: [CT standards and performance verification](../topics/ct-standards-and-verification/README.md), [Operator choices in CT performance tests](../topics/ct-standards-and-verification/operator-choices-in-ct-verification.md), [CT interlaboratory comparisons](../topics/ct-standards-and-verification/ct-interlaboratory-comparisons.md).

## X-ray physics and material limits

- How radiographic voltage rules carry over to CT; whether a transmission threshold is the same for all materials.
- Detector [scatter](../glossary/s.md#scatter) and [glare](../glossary/v.md#veiling-glare) against object scatter at 200–450 kV; no tabulated [scatter-to-primary ratios](../glossary/s.md#scatter-to-primary-ratio); lag at high voltage; [heel effect](../glossary/h.md#heel-effect); target wear.
- Uncertainty of attenuation data; composition data for real engineering materials; material discrimination at MeV.
- Detail: [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md), [Material limits and measurement confidence](../topics/xray-physics-and-material-limits/material-limits-and-confidence.md), [Material and defect coverage](material-and-defect-coverage.md).

## Reference objects

- Propagating artefact calibration uncertainty to parts of other material and size; long-term stability beyond [glass ceramics](../glossary/g.md#glass-ceramic) and two polymers.
- Whether low- and high-material-influence artefacts test the same errors; conflicting findings on [step cylinders](../glossary/s.md#step-cylinder), [hole plates](../glossary/h.md#hole-plate) and asymmetric gauges.
- Calibrating internal features without [tactile](../glossary/t.md#tactile-measurement) access; heavy-metal and MeV artefacts; [porosity](../glossary/p.md#porosity) artefacts with real process pores; no fibre-orientation artefact.
- Detail: [Reference objects](../topics/reference-objects/README.md), [Design criteria and the choice of artefact](../topics/reference-objects/artefact-design-and-choice.md), [Reference objects for high-energy CT and dense parts](../topics/reference-objects/high-energy-and-dense-part-artefacts.md).

## Defects by material and process

- Mechanical-assembly defects, foams, machining subsurface damage, [thermal spray](../glossary/t.md#thermal-spraying), polymer powder-bed fusion, adhesive-bond acceptance.
- No crosswalk between national casting schemes; whether optical-glass grades map onto a quantity CT can measure.
- [Acceptance limits](../glossary/a.md#acceptance-limit) mostly 2D or visual; [detection uncertainty](../glossary/d.md#detection-uncertainty) held only as one review and its citations.
- Detail: [Defects by material and process](../topics/defects-by-material-and-process/README.md), [Two-dimensional and volumetric acceptance](../topics/defects-by-material-and-process/two-dimensional-and-volumetric-acceptance.md), [Defect type coverage](defect-type-coverage.md).

## Reproducibility and archival

- The acceptance criterion for a re-run; whether to pin, emulate, remove or bound hardware variation.
- Combining PROV, [preservation metadata](../glossary/p.md#preservation-metadata), workflow packages, build [attestations](../glossary/s.md#supply-chain-attestation) and experimental [provenance](../glossary/p.md#provenance); intrinsic against registry-assigned identifiers.
- What a "[dynamic record](../glossary/d.md#dynamic-record)" that can be re-processed means for CT volumes.
- Detail: [Reproducibility and archival](../topics/reproducibility-and-archival/README.md), [Accepting a re-run](../topics/reproducibility-and-archival/accepting-a-re-run.md), [Provenance, identifiers and signatures](provenance-and-identifiers.md).

## Digital quality infrastructure

- Which certificate type, if any, carries a first article or [inspection report](../glossary/i.md#inspection-report); no link from certificates to CT objects or results.
- Numeric [resolution](../glossary/r.md#resolution) lost in [D-SI](../glossary/d.md#d-si); the conformity-certificate specification not read; no mapping of QIF uncertainty to D-SI or STEP.
- Detail: [Digital quality infrastructure](../topics/digital-quality-infrastructure/README.md), [Digital certificates and reports as outputs](../topics/report-formats/digital-certificates-and-reports.md), [Results data model and records](results-and-records.md).

## Tools

- Deferred tool leads were not surveyed, and no open-ended search by stage was run.
- Fitting and datum code, signing and time-stamping tools, and virtual-CMM or virtual-CT uncertainty code were named as follow-up searches.
- Detail: [Licence landscape of the open-source tools](licence-landscape.md) and [Gaps and open questions](gaps-and-open-questions.md).

## See also

- [Gaps and open questions](gaps-and-open-questions.md) — open-code gaps, walled sources and the access lists.
- [Gaps by processing stage](gaps-by-stage.md) — gaps in the processing stages.
- [Coverage and saturation of the research](../about/coverage-and-saturation.md) — how far each research area got.

## Sources

No source is cited on this page.

## Built from

- [overviews/P0.md](../../overviews/P0.md) — § 5.1 (gaps by track, with their Phase 0 origin); § 5.2
- [overviews/T12.md](../../overviews/T12.md) — § 5.2 "Materials", "Results (S)"; § 5.5

<!-- referenced-by:start -->
## Referenced by

- [Cross-cutting threads](README.md)
- [Gaps and open questions](gaps-and-open-questions.md)
- [Gaps by processing stage](gaps-by-stage.md)
<!-- referenced-by:end -->
