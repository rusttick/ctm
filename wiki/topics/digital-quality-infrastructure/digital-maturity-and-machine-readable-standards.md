[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › Digital maturity and machine-readable standards

# Digital maturity of the quality infrastructure and machine-readable standards

The [quality infrastructure](../../glossary/q.md#quality-infrastructure) is the system of metrology, standards, [accreditation](../../glossary/a.md#accreditation), [conformity assessment](../../glossary/c.md#conformity-assessment) and market surveillance that makes measurements and products trusted, and each of these pillars is moving its documents from paper towards content that machines can apply.
Standards bodies describe this as a scale of [digital maturity levels](../../glossary/d.md#digital-maturity-levels); this page describes the scale, where certificates sit on it, and work on making the text of standards itself [machine-readable](../../glossary/m.md#machine-readable).

## In brief

- A six-level scale runs from paper (level 0) through PDF and XML to tagged, machine-executable and machine-interpretable content, and a visionary machine-controllable level 5.
- PTB authors place the digital [calibration certificate](../../glossary/c.md#calibration-certificate) and D-SI at level 3; level 4 needs shared context [metadata](../../glossary/m.md#metadata).
- They argue that context metadata must work across all pillars and over a product's life; tolerances in standards must fit digital measurement data.
- [SMART standards](../../glossary/s.md#smart-standards) are the standards bodies' programme for machine-applicable, readable and transferable standards.
- One case study extracted requirements from a single standard and found vague wording and implicit knowledge blocking automatic use.
- An NDE standard family exists only as PDF tables, so implementers transcribe its definitions by hand.

## The maturity scale

A German white paper of DIN and DKE extends an IEC utility model to six levels [Czarny et al. 2021](../../sources/d/digitizing-standardization-scenarios-idis_din-dke_2021.md):

- 0: not machine-processable (paper);
- 1: machine-visualisable digital document (PDF, word processor);
- 2: machine-readable document with content and structure separated (XML, for example the NISO standards tag suite);
- 3: machine-readable and executable content: granular units tagged so that requirements and recommendations can be found and exported;
- 4: machine-interpretable content: information models link standard content with implementation, for example for [conformity](../../glossary/c.md#conformity) checks;
- 5: machine-controllable, self-optimising content (visionary).

For each level the paper gives scenarios for creating, managing, delivering and using content. It names building blocks such as XML authoring, content as a service, property repositories (IEC common data dictionary, ECLASS), ReqIF for requirements and RDF. Levels 4 and 5 were largely prospective when it was written.

## Where certificates sit

PTB authors map these levels onto all pillars of the quality infrastructure [Eichstädt et al. 2022](../../sources/q/quality-infrastructure-digital-age_eichstaedt_2022.md):

- D-SI quantities and the [digital calibration certificate](../../glossary/d.md#digital-calibration-certificate) are at level 3, granular tagged content.
- Level 4 needs [refType](../../glossary/r.md#reftype)-style context metadata from shared terminologies or ontologies, and good-practice forms per [measurand](../../glossary/m.md#measurand).
- Context metadata must be interoperable between pillars and over the product life; tolerances taken from standards must be compatible with digital measurement data.
- Automated and remote calibration may shift accreditation towards software; level 5 could mean automated compliance checks in market surveillance.
- The paper is a conceptual outlook, without implementation.

Italy's accreditation body repeats a PTB version of the levels: paper, digital, machine-readable, readable and executable (validated against a [schema](../../glossary/s.md#schema)), readable and interpretable, and machine-controllable [Manta 2024](../../sources/c/certificato-taratura-digitale_manta_2024.md).

## Machine-readable standards

- The white paper's level 3 makes requirements, recommendations and permissions in a standard identifiable and exportable to requirements-management systems [Czarny et al. 2021](../../sources/d/digitizing-standardization-scenarios-idis_din-dke_2021.md).
- A case study funded by a grid operator turned the requirements of one standard, IEC 60376 on technical-grade SF6, into machine-processable form [de Ribaupierre et al. 2021](../../sources/r/requirements-extraction-industrial-standards_deribaupierre_2021.md):
  - it analysed sentence structure and the vocabulary of provisions, and built a concept dictionary and [ontology](../../glossary/o.md#ontology) by hand and semi-automatically;
  - requirement sentences were extracted and indexed separately from requirements held in tables;
  - vague qualifiers ("carefully", "certain") and implicit professional knowledge blocked automatic interpretation;
  - the authors conclude that drafting rules for requirements would need aligning with the ISO/IEC Directives for machine use.
  - It treats a single standard and leaves references to other standards aside.
- The [DICONDE](../../glossary/d.md#diconde) standards for NDE data exist only as static PDF documents, with no official schema, JSON model or ontology [Leinenbach et al. 2026](../../sources/d/diconde-asset-administration-shell_leinenbach_2026.md).
  - A German group extracted their tag tables from the PDFs into [asset administration shell](../../glossary/a.md#asset-administration-shell) [submodels](../../glossary/s.md#submodel); see [Asset administration shell and digital product passports](asset-administration-shell-and-product-passports.md).
- Tolerance standards in machine-readable form and their link to measurement data are discussed on [Formal semantics and proposed tolerancing languages](../tolerancing-gdt-gps/tolerance-semantics-and-languages.md).

## International commitments

- The General Conference [resolution](../../glossary/r.md#resolution) of 2022 invites standardisation, accreditation, conformity-assessment and market-surveillance bodies to join the digital SI work [CGPM 2022 Resolution 2](../../sources/c/cgpm-2022-resolution2-digital-transformation_bipm_2022.md).
- A joint statement of intent of ten international bodies, including ISO, IEC, ILAC and OIML, supports it [JSI poster (2025)](../../sources/j/joint-statement-intent-digital-transformation_bipm_2025.md).
- Details are on [The digital SI: values, units and uncertainty for machines](digital-si-and-units.md).

## Gaps and open questions

- The research found no source on machine-readable versions of CT or dimensional-metrology standards.
- The ISO/IEC SMART programme pages and the later white papers of the German initiative were not read.
- How a measurement result could be checked automatically against a tolerance taken from a machine-readable standard is described only as a prospect.

## See also

- [Ontologies and semantic approaches for certificates](ontologies-for-certificates.md) — the context metadata level 4 needs.
- [CT standards and performance verification](../ct-standards-and-verification/README.md) — the CT standards that remain documents.
- [Extracting requirements from drawings](../cad-and-pmi-inputs/drawing-requirement-extraction.md) — extracting requirements from drawings, a related problem.
- [Checking the quality of a supplied definition](../cad-and-pmi-inputs/definition-quality-checking.md) — automated checks of product definitions.

## Sources

- [CGPM 2022](../../sources/c/cgpm-2022-resolution2-digital-transformation_bipm_2022.md) — Resolution 2 of the 27th meeting of the General Conference on Weights and Measures: On the global digital transformation and the International System of Units
- [Czarny et al. 2021](../../sources/d/digitizing-standardization-scenarios-idis_din-dke_2021.md) — Scenarios for Digitizing Standardization and Standards
- [de Ribaupierre et al. 2021](../../sources/r/requirements-extraction-industrial-standards_deribaupierre_2021.md) — Automatic extraction of requirements expressed in industrial standards: a way towards machine readable standards? arXiv:2112.13091
- [Eichstädt et al. 2022](../../sources/q/quality-infrastructure-digital-age_eichstaedt_2022.md) — The quality infrastructure in the digital age: beyond machine-readable documents
- [Knaak 2025](../../sources/j/joint-statement-intent-digital-transformation_bipm_2025.md) — Joint Statement of Intent on the Digital Transformation in the International Scientific and Quality Infrastructure
- [Leinenbach et al. 2026](../../sources/d/diconde-asset-administration-shell_leinenbach_2026.md) — DICONDE in the Asset Administration Shell: Concepts and Data Workflows for Semantic Interoperability in NDE. Research and Review Journal of Nondestructive Testing …
- [Manta 2024](../../sources/c/certificato-taratura-digitale_manta_2024.md) — Il Certificato di Taratura Digitale

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topic 8 (machine-readable standards); L2 "Machine-readable standards"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (machine-readable standards)

<!-- referenced-by:start -->
## Referenced by

- [Digital quality infrastructure](README.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: S](../../glossary/s.md)
- [Ontologies and semantic approaches for certificates](ontologies-for-certificates.md)
<!-- referenced-by:end -->
