[Home](../README.md) › [Data levels](README.md) › D5 — Results from the system software

# Results from the system software (data level D5)

At this level the scanner delivers finished results, such as dimensions or [defect](../glossary/d.md#defect) lists, computed by the system's own software.
No processing stage runs on them; they serve only as a comparison when a pipeline built from other data is validated.

Previous: [D4 (surface mesh or point cloud)](D4-surface-mesh.md) · Next: none (bottom of the ladder)

## In brief

- D5 holds measurement or defect results from the system's own software.
- How they were computed is unknown to the project, because the research does not read commercial software documentation.
- No stage from planning to the result record runs on D5.
- The research holds material on comparing results between laboratories, and on records that look like D5 results.
- No source describes how to compare a pipeline's results with a system's own results when the system's processing is unknown.

## What this level contains

- Measured values or defect results, as the system's software reports them.
- Possibly a result record that refers back to the volume or [segmentation](../glossary/s.md#segmentation) it came from, as [DICOM structured reports](../glossary/d.md#dicom-structured-report) can do [Bridge et al. 2022](../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md).

## What it has lost

Compared with a surface [mesh](../glossary/t.md#triangle-mesh) or [point cloud](../glossary/p.md#point-cloud) ([D4 (surface mesh or point cloud)](D4-surface-mesh.md)), D5 has lost the measured geometry itself: only the numbers the system chose to report remain.
The stage map therefore treats D5 as usable only for comparison during [validation](../glossary/v.md#validation).

## Pipeline from D5

- None: no [processing stage](../glossary/p.md#processing-stage) runs on D5.
- [stage S (results data model)](../stages/S-results-data-model.md) can record D5 results beside a pipeline's own results.

## What the research holds for comparison

- [Interlaboratory comparisons](../glossary/i.md#interlaboratory-comparison) of CT dimensional measurement, with their ways of scoring results [Carmignato et al. 2011](../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md) [Obaton et al. 2023](../sources/x/xct-comparison-campaign-aluminium_obaton_2023.md).
- [Statements of conformity](../glossary/c.md#conformity-assessment) and how to make them, on [Statements of conformity and guard bands in practice](../topics/uncertainty-and-conformity/statements-of-conformity-in-practice.md).
- Result records that resemble D5: [DICOM](../glossary/d.md#dicom) measurement reports [Bridge et al. 2022](../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md) and a [ledger](../glossary/b.md#blockchain) of [inspection records](../glossary/i.md#inspection-record) [Hafez et al. 2026](../sources/b/bladechain-engine-blade-inspection-traceability_hafez_2026.md).

## What cannot be done from this level

- Run any processing stage, re-evaluate a [characteristic](../glossary/c.md#characteristic), or check how a result was made.
- Assign an [uncertainty](../glossary/m.md#measurement-uncertainty) that rests on knowledge of the processing.

## Gaps specific to this level

- No source describes a method for comparing a pipeline's results with a system's own results when the system's processing is unknown.

## Formats that carry this level

- Among CT data formats, the research finds system results only in DICOM structured reports; see [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md).
- [Formats for result records](../stages/result-record-formats.md) covers the formats a result record can take.

## See also

- [Results data model (stage S)](../stages/S-results-data-model.md) — what a result record holds.
- [Comparing and combining results](../topics/uncertainty-and-conformity/comparing-and-combining-results.md) — how results from different sources are compared.
- [CT interlaboratory comparisons](../topics/ct-standards-and-verification/ct-interlaboratory-comparisons.md) and [Acceptance and reverification test documents for CT](../topics/ct-standards-and-verification/ct-acceptance-test-documents.md) — interlaboratory comparisons and [acceptance tests](../glossary/a.md#acceptance-test).

## Sources

- [Bridge et al. 2022](../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md) — Highdicom: A Python library for standardized encoding of image annotations and machine learning model outputs in pathology and radiology
- [Carmignato et al. 2011](../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md) — First international intercomparison of computed tomography systems for dimensional metrology
- [Hafez et al. 2026](../sources/b/bladechain-engine-blade-inspection-traceability_hafez_2026.md) — A Blockchain-based Traceability System for AI-Driven Engine Blade Inspection ("BladeChain")
- [Obaton et al. 2023](../sources/x/xct-comparison-campaign-aluminium_obaton_2023.md) — Dimensional XCT comparison campaign on an aluminium object

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table
- [overviews/T12.md](../../overviews/T12.md) — § 2.5 row S; § 2.6; § 5.2 (results)

<!-- referenced-by:start -->
## Referenced by

- [Data levels](README.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: D](../glossary/d.md)
- [Overview](../start/overview.md)
- [Processing stages](../stages/README.md)
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md)
- [Results data model (stage S)](../stages/S-results-data-model.md)
- [Surface mesh or point cloud (data level D4)](D4-surface-mesh.md)
- [The processing pipeline](../start/pipeline.md)
<!-- referenced-by:end -->
