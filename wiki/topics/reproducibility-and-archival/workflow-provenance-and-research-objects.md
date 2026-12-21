[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Workflow provenance and research objects

# Workflow provenance and research objects

A [workflow](../../glossary/w.md#workflow) run can be packaged with its inputs, outputs, parameters, software versions and a trace of what happened, so that someone else can check it or run it again.
This page covers levels of [workflow provenance](../../glossary/w.md#workflow-provenance), packaging with [research objects](../../glossary/r.md#research-object) and RO-Crate, and a profile that joins laboratory measurement and computation in one record.

## In brief

- Prospective [provenance](../../glossary/p.md#provenance) is the plan (a workflow definition or protocol); retrospective provenance is the record of what actually ran.
- A review condensed 19 recommendations for sharing workflows and defined four provenance levels, 0 to 3.
- RO-Crate packages artefacts with a single JSON-LD [metadata](../../glossary/m.md#metadata) file, independently of the archive format that stores them.
- Three nested RO-Crate profiles record a tool run, a workflow run, and a workflow run with its steps and parameter values.
- One profile treats a workflow as a laboratory protocol, so samples, measurements and analysis sit in one queryable graph.
- Capturing provenance with performance data let a climate run be regenerated bit for bit on the same machine.

## Prospective and retrospective provenance

- Workflow provenance distinguishes the plan from the trace of the run [Leo et al. 2024](../../sources/w/workflow-run-provenance-ro-crate_leo_2024.md):
  - prospective provenance: the workflow definition, with formal parameters;
  - retrospective provenance: the execution trace, with the actual values, times, software and data used.
- "Black-box" provenance records a run as a whole; "white-box" provenance records each step inside it [Khan et al. 2019](../../sources/w/workflow-provenance-cwlprov_khan_2019.md).

## Recommendations and levels

- A review condensed published advice on sharing computational workflows into 19 recommendations [Khan et al. 2019](../../sources/w/workflow-provenance-cwlprov_khan_2019.md). Among them:
  - all parameters including defaults, no manual steps, intermediate results kept;
  - exact versions of software and reference data, stable identifiers, details of the environment;
  - the workflow specification, packaged software, [raw data](../../glossary/r.md#raw-data), attribution and a provenance trace;
  - open licensing, system-neutral formats, easy re-execution, resource usage, and example input and output.
- It defines four levels of provenance:
  - level 0: the specification, parameters, raw logs and outputs (prospective only);
  - level 1: structured retrospective provenance of the whole run, a re-executable environment, [content-addressed](../../glossary/c.md#content-addressing) inputs, outputs and intermediates, and resource usage;
  - level 2: per-step and per-sub-workflow provenance, which allows partial re-execution;
  - level 3: domain-specific annotations.
- The implementation combines a workflow language, [BagIt](../../glossary/b.md#bagit) packaging, W3C PROV in several serialisations and research-object manifests.
- The authors note that hardware and infrastructure descriptions go out of date quickly, and that level 3 needs community vocabularies.

## Research objects and RO-Crate

- RO-Crate packages research artefacts (data, software, workflows) with [machine-readable](../../glossary/m.md#machine-readable) metadata in one JSON-LD file using [Schema](../../glossary/s.md#schema).org terms [Soiland-Reyes et al. 2022](../../sources/r/ro-crate-research-artefacts_soilandreyes_2022.md).
  - It realises the earlier "research object" idea with a small technology stack.
  - A crate describes everything that contributed to a result, with identifiers, provenance, relations and annotations.
  - The crate does not depend on the archive format that stores it: BagIt, OCFL, git or ZIP.
  - It is referenced by a [persistent identifier](../../glossary/p.md#persistent-identifier).
- Profiles specialise crates for particular uses; the paper surveys uses in several domains, including regulatory sciences.
- The authors keep formal semantics light on purpose; [validation](../../glossary/v.md#validation) depends on community profiles.

## Recording workflow runs

- Three nested RO-Crate profiles record execution provenance [Leo et al. 2024](../../sources/w/workflow-run-provenance-ro-crate_leo_2024.md):
  - Process Run Crate: one or more tool executions, each with instrument, agent, inputs, outputs and start and end times;
  - Workflow Run Crate: a run orchestrated by a predefined workflow, the workflow being the instrument;
  - Provenance Run Crate: adds the internal steps of the run, tool-level executions and parameter values.
- The paper reviews earlier PROV-based workflow models (ProvONE, OPMW, D-PROV, wfprov and wfdesc).
  - Their extensions were not mutually interoperable and saw little adoption across systems.
  - The new profiles come with a mapping to W3C PROV; see [Provenance models](provenance-models.md).
- Several workflow management systems export the format, so runs from different systems can be compared.
- The detail recorded depends on what each system can capture.

## Joining measurement and computation

- A life-science paper joins experimental and computational provenance in one RO-Crate profile [Ott et al. 2026](../../sources/r/ro-crate-computational-experimental-provenance_ott_2026.md).
  - Experimental provenance follows an investigation–study–assay model, with parameterised laboratory protocols and the lab processes that ran them.
  - A workflow is also typed as a laboratory protocol, and a workflow run as a laboratory process.
  - One graph then connects samples, measurement assays, parameters, workflow runs and outputs.
- Granularity is chosen by profile: a single end-to-end run with declared inputs and outputs is valid, and step-level traces can be added later.
- The authors contrast this packaging-first approach with PROV extensions, each a modelling "dialect" tied to one granularity or one workflow system.
- The record notes that the model is domain-neutral and transfers to records of a physical measurement followed by computational analysis.

## Provenance with performance

- One paper captures provenance and performance metrics for every run of large scientific workflows in a queryable store [Pouchard et al. 2019](../../sources/w/workflow-reproducibility-extreme-scales_pouchard_2019.md).
  - In a climate case, a set-up script recorded parameters, machine configuration, the code revision, a diff of uncommitted local changes, and compiler flags.
  - A stored low-resolution run was regenerated from the provenance alone and reproduced bit for bit on the same machine.
  - A higher-resolution case showed that directory-structure information had been missed.

## Open-source tools

- [ro-crate-py](../../software/ro-crate-py.md) (Apache-2.0) creates and reads RO-Crates in Python; the recorded use is packaging volume, CAD, configuration and results with metadata for [stage S (results data model)](../../stages/S-results-data-model.md).
- [prov](../../software/prov.md) (MIT) handles the W3C PROV model; see [Provenance models](provenance-models.md).

## Gaps and open questions

- The Research Object model paper (2013), the ProvONE model and a 2025 paper on FAIR computational workflows were not read.
- No source records a CT or dimensional-metrology workflow in these formats.
- Whether one graph for laboratory and computation, or layered records, would hold an inspection run is open.

## See also

- [Provenance models](provenance-models.md) — the W3C PROV model these profiles map to.
- [Preservation metadata, packaging and fixity](preservation-metadata-packaging-and-fixity.md) — BagIt and OCFL, the storage layers under a crate.
- [Results data model (stage S)](../../stages/S-results-data-model.md) — what a result record holds.
- [FAIR principles for data, software and measurements](fair-for-data-and-software.md) — the principles that call for provenance and identifiers.

## Sources

- [Khan et al. 2019](../../sources/w/workflow-provenance-cwlprov_khan_2019.md) — Sharing interoperable workflow provenance: A review of best practices and their practical application in CWLProv
- [Leo et al. 2024](../../sources/w/workflow-run-provenance-ro-crate_leo_2024.md) — Recording provenance of workflow runs with RO-Crate
- [Ott et al. 2026](../../sources/r/ro-crate-computational-experimental-provenance_ott_2026.md) — Fusion of computational and experimental provenance in RO-Crate
- [Pouchard et al. 2019](../../sources/w/workflow-reproducibility-extreme-scales_pouchard_2019.md) — Computational reproducibility of scientific workflows at extreme scales
- [prov](../../software/prov.md)
- [ro-crate-py](../../software/ro-crate-py.md)
- [Soiland-Reyes et al. 2022](../../sources/r/ro-crate-research-artefacts_soilandreyes_2022.md) — Packaging research artefacts with RO-Crate

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Provenance", gaps, open questions, terminology); L2 "Provenance models" and the snowball additions on provenance
- [areas/T11/digest.md](../../../areas/T11/digest.md) — tool table (prov, ro-crate-py) and records summary
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.8; § 4 block T09 (row S)

<!-- referenced-by:start -->
## Referenced by

- [FAIR principles for data, software and measurements](fair-for-data-and-software.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: W](../../glossary/w.md)
- [Preservation metadata, packaging and fixity](preservation-metadata-packaging-and-fixity.md)
- [Provenance models](provenance-models.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Reproducibility and archival](README.md)
<!-- referenced-by:end -->
