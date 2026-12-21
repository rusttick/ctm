[Home](../README.md) › Topics

# Topics

The topic folders hold the background to the [processing stages](../glossary/p.md#processing-stage): what [first article inspection](../glossary/f.md#first-article-inspection) asks for, how tolerances are written and read, how [uncertainty](../glossary/m.md#measurement-uncertainty) is evaluated, which standards test a CT system, the physics that limits it, the [defects](../glossary/d.md#defect) it looks for, and the formats and records it produces.
Each folder has an overview page and articles on single subjects; the methods themselves are on the [stage pages](../stages/README.md), and the [Cross-cutting threads](../threads/README.md) follow subjects across both.

## The twelve folders

The order runs from what the inspection must deliver, through the measurement and its physics, to the data and records it leaves.

1. [First article inspection](first-article-inspection/README.md) — what the inspection gate is, when it is due, how industries and countries run it, and what its records hold.
   12 articles.
2. [Tolerancing: GD&T and GPS](tolerancing-gdt-gps/README.md) — the ISO and ASME systems, national and legacy dialects, and what a tolerance asks to be measured.
   15 articles.
3. [CAD and PMI inputs](cad-and-pmi-inputs/README.md) — how the nominal part and its requirements arrive: STEP, QIF, meshes, drawings, characteristic lists.
   16 articles.
4. [Measurement uncertainty and conformity](uncertainty-and-conformity/README.md) — the GUM suite, [task-specific uncertainty](../glossary/t.md#task-specific-uncertainty), [traceability](../glossary/t.md#traceability) and the rules for accepting a part.
   14 articles.
5. [CT standards and performance verification](ct-standards-and-verification/README.md) — [acceptance tests](../glossary/a.md#acceptance-test), task-specific [uncertainty](../glossary/u.md#uncertainty) for CT, comparisons between laboratories and NDT standards.
   15 articles.
6. [Reference objects and calibration artefacts](reference-objects/README.md) — the calibrated objects scanned to test, calibrate or correct a CT system, and their materials and stability.
   14 articles.
7. [X-ray physics and material limits](xray-physics-and-material-limits/README.md) — attenuation, [beam hardening](../glossary/b.md#beam-hardening), [scatter](../glossary/s.md#scatter), noise, [focal spot](../glossary/f.md#focal-spot) and detectors, and where measurement stops.
   15 articles.
8. [Defects by material and process](defects-by-material-and-process/README.md) — defect taxonomies and acceptance documents, process by process.
   17 articles.
9. [CT data formats and metadata](ct-data-formats/README.md) — how projections and volumes are stored, with geometry, [voxel size](../glossary/v.md#voxel-size) and grey-value scaling.
   12 articles.
10. [Report and output formats](report-formats/README.md) — [first article](../glossary/f.md#first-article) forms, QIF results, laboratory reports, certificates and record rules.
    13 articles.
11. [Digital quality infrastructure](digital-quality-infrastructure/README.md) — [digital calibration certificates](../glossary/d.md#digital-calibration-certificate), units for machines, identifiers, [conformity](../glossary/c.md#conformity) statements and signatures.
    14 articles.
12. [Reproducibility and archival](reproducibility-and-archival/README.md) — what "reproducible" means, why results drift between machines, [provenance](../glossary/p.md#provenance), and keeping records readable and credible.
    18 articles.

## Where to start

- **New to metrology.** Start with [Metrology vocabulary and basic concepts](uncertainty-and-conformity/metrology-vocabulary.md) and [The GUM and measurement models](uncertainty-and-conformity/gum-and-measurement-models.md), then [Traceability and the calibration hierarchy](uncertainty-and-conformity/traceability-and-calibration-hierarchy.md) and [Decision rules and the risk of wrong decisions](uncertainty-and-conformity/decision-rules-and-conformity-risk.md).
  Continue with [The ISO GPS system and its concepts](tolerancing-gdt-gps/gps-system-and-concepts.md) and [The measurand and verification of tolerances](tolerancing-gdt-gps/tolerance-measurand-and-verification.md) to see what a tolerance asks to be measured, and with [What first article inspection is](first-article-inspection/fai-definition-and-scope.md).
- **New to CT.** Start with the [Overview](../start/overview.md) and [The processing pipeline](../start/pipeline.md), then [X-ray attenuation and interaction data](xray-physics-and-material-limits/xray-attenuation-and-interactions.md), [Beam hardening: physics and artefacts](xray-physics-and-material-limits/beam-hardening-physics.md) and [Photon statistics, noise and photon starvation](xray-physics-and-material-limits/photon-statistics-and-noise.md).
  Continue with [Acceptance and reverification test documents for CT](ct-standards-and-verification/ct-acceptance-test-documents.md) for how a CT system is tested, and [Families of reference objects](reference-objects/reference-object-families.md) for the objects used.
- **Knows both; wants the records and formats side.** Start with [First article records and reports](first-article-inspection/fai-records-and-reports.md) and [QIF results and statistics](report-formats/qif-results-and-statistics.md), then [The digital calibration certificate: concept and structure](digital-quality-infrastructure/dcc-concept-and-structure.md) and [Signatures, seals and time stamps for quality documents](digital-quality-infrastructure/signatures-seals-and-time-stamps.md).
  Continue with [Acquisition metadata for CT metrology](ct-data-formats/ct-acquisition-metadata.md), [Provenance models](reproducibility-and-archival/provenance-models.md) and [Accepting a re-run](reproducibility-and-archival/accepting-a-re-run.md), and the threads [Results data model and records](../threads/results-and-records.md) and [Provenance, identifiers and signatures](../threads/provenance-and-identifiers.md).
