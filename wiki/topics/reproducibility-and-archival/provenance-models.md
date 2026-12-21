[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Provenance models

# Provenance models

[Provenance](../../glossary/p.md#provenance) is the record of where a piece of data came from: what was done, to which inputs, by whom or by which program.
This page describes the W3C PROV family and the database notion of why- and where-provenance; workflow runs and software builds have their own pages.

## In brief

- PROV defines provenance as information about the entities, activities and people involved in producing data, used to judge its quality, reliability or trustworthiness.
- Its data model has entities, activities and agents, linked by generation, use, derivation, attribution and association with a plan.
- Bundles make provenance itself an entity, so provenance can have provenance.
- PROV-O encodes the model as an [ontology](../../glossary/o.md#ontology) for linked data; PROV-CONSTRAINTS defines when a set of statements is valid.
- Database research separates why an output exists from where its values were copied from.
- How PROV, preservation events, workflow runs, build attestations and laboratory records combine for one inspection is an open question.

## The PROV family

- The W3C Provenance Working Group published 12 documents in 2013 [PROV-Overview](../../sources/p/prov-overview_w3c_2013.md).
  - Recommendations: PROV-DM (the conceptual data model), PROV-O (an OWL2 ontology), PROV-N (a human-readable notation) and PROV-CONSTRAINTS (validity).
  - Notes: a primer, an XML [schema](../../glossary/s.md#schema), access and query over the Web, dictionaries, a Dublin Core mapping, formal semantics and links across bundles.
- The design follows eight recommendations of an earlier incubator group, which include [reproducibility](../../glossary/r.md#reproducibility), versioning, representing procedures, derivation and provenance of provenance.

## The data model

- PROV-DM is domain-neutral and has six components [PROV-DM](../../sources/p/prov-data-model_w3c_2013.md):
  - entities and activities: an entity is a thing with fixed aspects; an activity occurs over time and acts on entities, with generation, use, start, end and invalidation, all optionally timed;
  - derivations: one entity transformed into another, optionally through an activity, with revision, quotation and primary source as special cases;
  - agents and responsibility: people, organisations and software agents, with attribution, association with an activity (optionally following a plan) and delegation;
  - bundles: a named set of provenance statements that is itself an entity;
  - alternate entities: specialisation and alternates, for different views or versions of one thing;
  - collections and membership.
- A plan is an entity describing intended steps; the model sets no rules on what a plan contains or how it is written.
- In use, the input is a description of what was produced, by which process from which inputs, under whose responsibility and following which plan; the output is a provenance graph.

## Ontology and validity

- PROV-O [expresses](../../glossary/e.md#express) the model in OWL2 for RDF and linked data [PROV-O](../../sources/p/prov-ontology_w3c_2013.md).
  - Starting-point terms cover entity, activity, agent and their direct relations; expanded terms add software agents, plans, bundles and times.
  - Qualified terms turn a relation into an object, so that a role, a time or a plan can be attached to it.
  - Domain models extend it by subclassing; workflow extensions are on [Workflow provenance and research objects](workflow-provenance-and-research-objects.md).
- PROV-CONSTRAINTS defines when a set of PROV statements is valid [PROV-CONSTRAINTS](../../sources/p/prov-constraints_w3c_2013.md).
  - Statements are expanded to a normal form by inference rules.
  - Uniqueness, event-ordering and impossibility constraints are checked on that form; for example, generation precedes use.
  - Two documents are equivalent if their normal forms coincide.

## Why- and where-provenance

- A database paper of 2001 defines provenance for data derived by queries [Buneman et al. 2001](../../sources/w/why-where-data-provenance_buneman_2001.md):
  - why-provenance: the source records whose presence caused an output to exist;
  - where-provenance: the location in the source from which an output value was copied, needed to trace errors back and carry annotations through.
- It shows that where-provenance can depend on how a query is written, not only on what it computes.
- It covers data derived by queries, not arbitrary programs.
- The later workflow literature takes up a related split between "black-box" and "white-box" provenance [Khan et al. 2019](../../sources/w/workflow-provenance-cwlprov_khan_2019.md).

## Provenance in other models

- The OAIS archive model carries provenance as part of the preservation description information of each package [OAIS (CCSDS 650.0-M-3)](../../sources/o/oais-reference-model_ccsds_2024.md); see [The OAIS reference model](oais-reference-model.md).
- The PREMIS dictionary records events and agents, including software versions [PREMIS 3.0](../../sources/p/premis-data-dictionary-v3_premis_2015.md); see [Preservation metadata, packaging and fixity](preservation-metadata-packaging-and-fixity.md).
- The FAIR principles ask for detailed provenance as a condition of reuse [Wilkinson et al. 2016](../../sources/f/fair-guiding-principles_wilkinson_2016.md); see [FAIR principles for data, software and measurements](fair-for-data-and-software.md).
- [Build provenance](../../glossary/b.md#build-provenance) for software, in SLSA and in-toto, is on [Software supply-chain attestation](supply-chain-attestation.md).
- "Provenance" has further senses in the record: processing provenance in CT data containers (see [HDF5, NeXus and Data Exchange](../ct-data-formats/hdf5-nexus-and-data-exchange.md)) and the provenance of material in certificates [overviews/P0.md](../../../overviews/P0.md).
- Provenance of measurement results, including a metrology scoping study, is on [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md).

## Open-source tools

- [prov](../../software/prov.md) (MIT) implements the PROV data model in Python, with import and export in PROV-N, PROV-JSON, PROV-JSON-LD, PROV-XML and PROV-O.

## Gaps and open questions

- The Open Provenance Model v1.1 and its formal account are blocked; several provenance surveys (2005, 2008, 2017) are paywalled.
- The PROV-XML note and the ProvONE workflow model were not read.
- A mapping between PREMIS and PROV is listed as a gap.
- How PROV, PREMIS events, workflow-run packages, build attestations and experimental provenance combine for one inspection run, as one graph or as layered records.

## See also

- [Workflow provenance and research objects](workflow-provenance-and-research-objects.md) — provenance of workflow runs and research packages.
- [Software supply-chain attestation](supply-chain-attestation.md) — provenance of software builds.
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — provenance of a measurement result.
- [Digital quality infrastructure](../digital-quality-infrastructure/README.md) — identifiers and certificates in quality infrastructure.

## Sources

- [Buneman et al. 2001](../../sources/w/why-where-data-provenance_buneman_2001.md) — Why and Where: A Characterization of Data Provenance
- [CCSDS 2024b](../../sources/o/oais-reference-model_ccsds_2024.md) — Reference Model for an Open Archival Information System (OAIS)
- [Cheney et al. 2013](../../sources/p/prov-constraints_w3c_2013.md) — Constraints of the PROV Data Model
- [Groth & Moreau 2013](../../sources/p/prov-overview_w3c_2013.md) — PROV-Overview: An Overview of the PROV Family of Documents
- [Khan et al. 2019](../../sources/w/workflow-provenance-cwlprov_khan_2019.md) — Sharing interoperable workflow provenance: A review of best practices and their practical application in CWLProv
- [Lebo et al. 2013](../../sources/p/prov-ontology_w3c_2013.md) — PROV-O: The PROV Ontology
- [Moreau et al. 2013](../../sources/p/prov-data-model_w3c_2013.md) — PROV-DM: The PROV Data Model
- [PREMIS Editorial Committee 2015](../../sources/p/premis-data-dictionary-v3_premis_2015.md) — PREMIS Data Dictionary for Preservation Metadata, version 3.0 (June 2015, revised November 2015)
- [prov](../../software/prov.md)
- [Wilkinson et al. 2016](../../sources/f/fair-guiding-principles_wilkinson_2016.md) — The FAIR Guiding Principles for scientific data management and stewardship

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Provenance", gaps, open questions, terminology); L2 "Provenance models" and the snowball additions on provenance
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.8; § 4 block T09; § 6.2 "Provenance"

<!-- referenced-by:start -->
## Referenced by

- [FAIR principles for data, software and measurements](fair-for-data-and-software.md)
- [Generating, validating and revising certificates](../digital-quality-infrastructure/certificate-generation-validation-and-revision.md)
- [Glossary: P](../../glossary/p.md)
- [Ontologies and semantic approaches for certificates](../digital-quality-infrastructure/ontologies-for-certificates.md)
- [Preservation metadata, packaging and fixity](preservation-metadata-packaging-and-fixity.md)
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Reproducibility and archival](README.md)
- [Software supply-chain attestation](supply-chain-attestation.md)
- [Topics](../README.md)
- [Workflow provenance and research objects](workflow-provenance-and-research-objects.md)
<!-- referenced-by:end -->
