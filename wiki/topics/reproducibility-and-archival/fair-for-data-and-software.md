[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › FAIR principles for data, software and measurements

# FAIR principles for data, software and measurements

The [FAIR data principles](../../glossary/f.md#fair-data-principles) ask that data be findable, accessible, interoperable and reusable, by machines as well as people.
This page covers the original principles, their version for research software, and what metrologists add so that measurement data stay traceable.

## In brief

- Fifteen principles, from a globally unique [persistent identifier](../../glossary/p.md#persistent-identifier) (F1) to detailed [provenance](../../glossary/p.md#provenance) (R1.2) and community standards (R1.3).
- They stress machine-actionability and are steps along a path, not a standard or a technology.
- Metadata should stay accessible even when the data are gone.
- The [FAIR principles for research software](../../glossary/f.md#fair-principles-for-research-software) add identifiers for each version, a licence, provenance and references to dependencies.
- A metrology case study argues that measurement data also need units, [quantity kinds](../../glossary/q.md#quantity-kind), [uncertainty](../../glossary/u.md#uncertainty) and [traceability](../../glossary/t.md#traceability) in [machine-readable](../../glossary/m.md#machine-readable) form.
- The 2026 General Conference on Weights and Measures recognises data as a key asset and encourages FAIR, machine-actionable metrology.

## The FAIR guiding principles

- The 2016 paper sets out fifteen principles for data, [metadata](../../glossary/m.md#metadata) and other digital objects [Wilkinson et al. 2016](../../sources/f/fair-guiding-principles_wilkinson_2016.md):
  - findable: F1 a globally unique persistent identifier; F2 rich metadata; F3 metadata include the data identifier; F4 registered or indexed;
  - accessible: A1 retrievable by identifier over a standard protocol, open and universal, with authentication where needed; A2 metadata stay accessible when the data are gone;
  - interoperable: I1 a formal shared language for knowledge; I2 FAIR vocabularies; I3 qualified references to other data;
  - reusable: R1 richly described, with R1.1 a clear licence, R1.2 detailed provenance and R1.3 domain community standards.
- The principles stress that machines, not only people, must be able to act on the data.
- They are not a standard or a technology; the degree of FAIRness is a continuum.
- Provenance, asked for by R1.2, is on [Provenance models](provenance-models.md).

## FAIR for research software

- A working group of research-data and software organisations adapted FAIR to software (FAIR4RS) [Barker et al. 2022](../../sources/f/fair-principles-research-software_barker_2022.md):
  - F1.1 identifiers for each level of granularity and F1.2 for each version;
  - A2 metadata accessible after the software itself is gone;
  - I1 reading, writing and exchanging data by community standards, I2 qualified references to other objects;
  - R1.1 a clear licence, R1.2 detailed provenance, R2 qualified references to other software (dependencies), R3 community standards.
- It discusses how software differs from data: it executes, has chains of dependencies, frequent versions and fast obsolescence.
- The principles are aspirational; adoption guidelines and metrics were left to later work.
- Identifiers for versions of source code are on [Archiving and identifying source code](software-source-archival.md).

## FAIR and traceable measurement data

- Authors from a [national metrology institute](../../glossary/n.md#national-metrology-institute) and a university restructured an industrial test-bench data set (a lifetime test of an electromechanical cylinder with 24 sensors) to make it FAIR and metrologically traceable [Dorst et al. 2023](../../sources/f/fair-traceable-data-sets-case-study_dorst_2023.md):
  - a hierarchical [HDF5](../../glossary/h.md#hdf5) container with metadata on every group and data set;
  - units and quantities in a machine-readable SI representation ([D-SI](../../glossary/d.md#d-si));
  - semantic descriptors for quantity kinds and sensors from ontologies;
  - calibration-derived uncertainty as the link to [metrological traceability](../../glossary/m.md#metrological-traceability);
  - top-level metadata in JSON with Dublin Core terms and a DOI from a public repository.
- They argue that measurement data need metrological metadata (unit, quantity type, uncertainty, traceability) beyond plain FAIR.
- It is a single case; no single metadata scheme covered all needed concepts, so several were combined.
- A NIST view adds that persistent identifiers for instruments would trace data to an instrument and its calibration [Plant & Hanisch 2018](../../sources/r/reproducibility-metrology-perspective_plant_2018.md).

## Policy

- [Resolution](../../glossary/r.md#resolution) 3 of the 28th General Conference on Weights and Measures (2026) concerns further digital transformation of the global metrology system [CGPM 2026 Resolution 3](../../sources/c/cgpm-2026-resolution3-digital-transformation_bipm_2026.md).
  - It recognises data as a key asset and notes the growing use of the FAIR principles in government and industry.
  - It encourages a digital framework for machine-actionable unit conversion, harmonised digital metrological frameworks, and digital metrology for AI and sensor networks.
  - It invites institutes to implement machine-actionable digital information and digital certificates; those are on [Digital quality infrastructure](../digital-quality-infrastructure/README.md).

## In CT data practice

- A network of CT users works on persistent identifiers and metadata standards; a public tomography repository gives each data set a DOI. These are on [Archiving CT data](../ct-data-formats/ct-data-archival.md).
- RO-Crate packages carry persistent identifiers and are described as FAIR [Soiland-Reyes et al. 2022](../../sources/r/ro-crate-research-artefacts_soilandreyes_2022.md); see [Workflow provenance and research objects](workflow-provenance-and-research-objects.md).

## Gaps and open questions

- FAIR maturity indicators and a 2025 paper on FAIR computational workflows were not read.
- FAIR practice for metrology is named as a gap; one case study is the only metrology source.
- No source makes a CT inspection data set FAIR and traceable in the sense of the case study.

## See also

- [Archiving CT data](../ct-data-formats/ct-data-archival.md) — identifiers and repositories for CT data.
- [Digital quality infrastructure](../digital-quality-infrastructure/README.md) — machine-readable certificates and units.
- [Archiving and identifying source code](software-source-archival.md) — version identifiers for source code.
- [Traceability and the calibration hierarchy](../uncertainty-and-conformity/traceability-and-calibration-hierarchy.md) — metrological traceability.

## Sources

- [Barker et al. 2022](../../sources/f/fair-principles-research-software_barker_2022.md) — Introducing the FAIR Principles for research software
- [CGPM 2026](../../sources/c/cgpm-2026-resolution3-digital-transformation_bipm_2026.md) — Resolution 3 of the 28th meeting of the General Conference on Weights and Measures: On the further digital transformation of the global metrology system
- [Dorst et al. 2023](../../sources/f/fair-traceable-data-sets-case-study_dorst_2023.md) — A case study on providing FAIR and metrologically traceable data sets
- [Plant & Hanisch 2018](../../sources/r/reproducibility-metrology-perspective_plant_2018.md) — Reproducibility and Replicability in Science, A Metrology Perspective
- [Soiland-Reyes et al. 2022](../../sources/r/ro-crate-research-artefacts_soilandreyes_2022.md) — Packaging research artefacts with RO-Crate
- [Wilkinson et al. 2016](../../sources/f/fair-guiding-principles_wilkinson_2016.md) — The FAIR Guiding Principles for scientific data management and stewardship

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "FAIR"); L2 "FAIR and measurement data", "Provenance models" (FAIR R1.2), "Software source archival and identifiers" (FAIR4RS)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.8

<!-- referenced-by:start -->
## Referenced by

- [Archiving and identifying source code](software-source-archival.md)
- [Glossary: F](../../glossary/f.md)
- [Identifiers for instruments, artefacts and documents](../digital-quality-infrastructure/identifiers-for-instruments-and-documents.md)
- [Provenance models](provenance-models.md)
- [Reproducibility and archival](README.md)
- [Workflow provenance and research objects](workflow-provenance-and-research-objects.md)
<!-- referenced-by:end -->
