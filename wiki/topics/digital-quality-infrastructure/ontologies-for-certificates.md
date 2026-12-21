[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › Ontologies and semantic approaches

# Ontologies and semantic approaches for certificates

An XML certificate can be read by a program, but the program still has to be told what each element means; several groups therefore describe certificate content with an [ontology](../../glossary/o.md#ontology) so that software can link, query and reason over it.
This page sets out the difference between [machine-readable](../../glossary/m.md#machine-readable) and machine-interpretable content and the semantic models the research recorded.

## In brief

- Sources separate machine-readable files (a program can parse them) from machine-interpretable or machine-understandable ones (a program knows what the content means).
- A PTB view puts certificates and D-SI at the readable level; the next level needs context [metadata](../../glossary/m.md#metadata) from shared terminologies or ontologies.
- The [refType](../../glossary/r.md#reftype) vocabulary is the light-weight route; ontologies in OWL are the heavier one.
- The Semantic SI ontology mirrors D-SI; a Chinese ontology covers measurement terms in certificates; Brazil plans an ontology of its certificate quantities.
- The Chinese ontology covered 90.6–95.6 % of the concepts in certificates from ten fields; [administrative data](../../glossary/a.md#administrative-data) were mostly missed.
- None of these models covers geometrical tolerances or CT [measurands](../../glossary/m.md#measurand).

## Readable is not interpretable

- A PTB paper places D-SI quantities and the certificate at level 3 of a digital maturity scale: granular, tagged content [Eichstädt et al. 2022](../../sources/q/quality-infrastructure-digital-age_eichstaedt_2022.md).
  - Level 4 needs context metadata drawn from shared terminologies or ontologies, and agreed good-practice forms per measurand.
  - It notes that the VIM in its current form is not machine-readable, and mentions RDF-based structures under an open-world approach.
  - The scale itself is on [Digital maturity of the quality infrastructure and machine-readable standards](digital-maturity-and-machine-readable-standards.md).
- A Chinese group argues that XML certificates are machine-readable but not machine-understandable [Wang et al. 2024b](../../sources/d/dcc-measurement-terminology-ontology_wang_2024.md).
  - Unit ontologies (QUDT, the OM ontology, a VIM ontology and the SI Reference Point among them) do not cover results, [uncertainty](../../glossary/u.md#uncertainty), conditions or instruments.
- Brazil's national institute separates "machine readable" from "machine interpretable" in the same way [Saboia L. Souza 2025](../../sources/d/dcc-ontologies-ai-agents-inmetro_saboia_2025.md).

## The Semantic SI ontology

A PTB and TIB ontology is the OWL counterpart of the D-SI [schema](../../glossary/s.md#schema) [Jordan et al. 2025](../../sources/s/semantic-si-ontology_jordan_2025.md):

- An abstract quantity-value class, close to the VIM's "quantity value", has subclasses for real, complex and constant values.
- Uncertainty is split into univariate (for example expanded uncertainty with [coverage factor](../../glossary/c.md#coverage-factor) and probability, or a [coverage interval](../../glossary/c.md#coverage-interval)), multivariate (covariance-based) and lists of univariate uncertainties.
- Units and [quantity kinds](../../glossary/q.md#quantity-kind) align with the [SI Reference Point](../../glossary/s.md#si-reference-point) and QUDT.
- Turning the XML schema into OWL loses order, because OWL has no native ordered sequence; order must be modelled explicitly.
- [Validation](../../glossary/v.md#validation) runs in three steps: a Python tool generates OWL individuals from D-SI XML, [SHACL](../../glossary/s.md#shacl) shapes are checked with pySHACL, and OWL reasoners test consistency.
- Applications named: the certificate ontology, and an engineering-data ontology whose numerical variables are to reuse its uncertainty model.
- Behaviour on large data sets and in distributed systems is left for future work.

An OWL ontology derived from the certificate schema, in Turtle with generated documentation, is recorded as [DCC ontology and SI Digital Framework data](../../software/dcc-ontology-and-si-digital-framework-data.md) (CC-BY-4.0 for the certificate ontology).

## An ontology for measurement terms

The Chinese ontology for measurement terminology, OMT, is an OWL domain ontology [Wang et al. 2024b](../../sources/d/dcc-measurement-terminology-ontology_wang_2024.md):

- It was built with the Stanford seven-step method from the VIM, the GUM, the Chinese terminology specification JJF 1001-2011 and the SI Brochure.
- It reuses SKOS, Dublin Core terms and SI Reference Point identifiers.
- Top classes include measuring instrument, measurement parameter (kinds of uncertainty, precision and error), measured object, measurement method and operating condition.
- A cylinder-volume example traces a combined uncertainty back to its components with [SPARQL](../../glossary/s.md#sparql).
- A Python pipeline reads a certificate and writes a semantically enriched one.
- Concept coverage on certificates from ten fields was 90.6–95.6 %; for length it was 95.6 % (549 of 574 concepts).
  - The missed concepts were mainly administrative data.
- There is no public SPARQL endpoint or interface yet; the authors suggest adding SI Reference Point identifiers to the D-SI model.

## Ontologies and agents in Brazil

- Inmetro, Brazil's national institute, plans to publish an ontology of the quantities in its certificates under permanent links, with the SI Reference Point as model [Saboia L. Souza 2025](../../sources/d/dcc-ontologies-ai-agents-inmetro_saboia_2025.md).
- A proof-of-concept language-model agent with tools (database access, web look-up, actions) is meant to query certificate XML together with the ontology.
- Two certificate types were ready for internal customers when the slides were given.

## Lighter semantic layers

- refTypes attach agreed terms to elements without a full ontology; the vocabulary has a SPARQL endpoint [DKD refType vocabulary](../../sources/d/dkd-reftype-vocabulary-tematres_dkd_2026.md). See [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md).
- A dot-separated [measurand taxonomy](../../glossary/m.md#measurand-taxonomy) path names the measured quantity in newer certificates [DKD-E 1-1](../../sources/d/dcc-standard-resistors-dkd-e-1-1_schuur_2026.md).
- The metrology-information-layer proposal argues that measurand taxonomies are still needed to match results to specifications and capabilities [Kuster 2023](../../sources/m/metrology-information-layer_kuster_2023.md).
- The China architecture names digital VIM and GUM ontologies as terminology services [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md).
- The two ontologies, Semantic SI and OMT, address the same gap from the unit side and the result side.

## Related semantic work in other subjects

- A materials-science mid-level ontology aligned with W3C PROV-O carries a specimen's history as a chain of processes and objects [Bayerlein et al. 2024](../../sources/p/pmd-core-ontology-interoperability_bayerlein_2024.md); see [Acquisition metadata for CT metrology](../ct-data-formats/ct-acquisition-metadata.md).
- A pipeline that joins STEP design data and QIF results in one [knowledge graph](../../glossary/k.md#knowledge-graph) is on [Formats for result records](../../stages/result-record-formats.md).
- The [asset administration shell](../../glossary/a.md#asset-administration-shell) attaches dictionary identifiers to each data element; see [Asset administration shell and digital product passports](asset-administration-shell-and-product-passports.md).

## Gaps and open questions

- No ontology or vocabulary for dimensional, geometrical-tolerance or CT measurands in certificates was found.
- Administrative data are not covered by the measurement-term ontology.
- Loss of order when XML lists become OWL must be handled by each implementation.

## See also

- [The digital SI: values, units and uncertainty for machines](digital-si-and-units.md) — the unit and value layer these ontologies build on.
- [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md) — the refType vocabulary.
- [Provenance models](../reproducibility-and-archival/provenance-models.md) — PROV-O, another ontology used for records.
- [Metrology vocabulary and basic concepts](../uncertainty-and-conformity/metrology-vocabulary.md) — the VIM terms these ontologies encode.

## Sources

- [Bayerlein et al. 2024](../../sources/p/pmd-core-ontology-interoperability_bayerlein_2024.md) — PMD Core Ontology: Achieving semantic interoperability in materials science
- [DCC ontology and SI Digital Framework data](../../software/dcc-ontology-and-si-digital-framework-data.md)
- [Deutscher Kalibrierdienst 2023](../../sources/d/dkd-reftype-vocabulary-tematres_dkd_2026.md) — Metrology Database — DKD refType vocabulary (TemaTres 3.6)
- [Eichstädt et al. 2022](../../sources/q/quality-infrastructure-digital-age_eichstaedt_2022.md) — The quality infrastructure in the digital age: beyond machine-readable documents
- [Jordan et al. 2025](../../sources/s/semantic-si-ontology_jordan_2025.md) — The Semantic SI Ontology: Engineering, Alignment, and Validation of a Semantic SI Model
- [Kuster 2023](../../sources/m/metrology-information-layer_kuster_2023.md) — Toward a metrology-information layer for digital systems
- [Saboia L. Souza 2025](../../sources/d/dcc-ontologies-ai-agents-inmetro_saboia_2025.md) — DCC, Ontologias e Agentes de IA. Presentation slides, Inmetro (Dimci, Metrologia para Transformação Digital), August 2025
- [Schüür et al. 2026](../../sources/d/dcc-standard-resistors-dkd-e-1-1_schuur_2026.md) — Anleitung zur Nutzung des DCC-Schemas für die Erstellung eines digitalen Kalibrierscheins für Normalwiderstände
- [Wang et al. 2024b](../../sources/d/dcc-measurement-terminology-ontology_wang_2024.md) — Design and Implementation of an Ontology for Measurement Terminology in Digital Calibration Certificates
- [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md) — The architecture of the metrological digital certificate system based on the SI Digital Framework

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topic 3; language-sweep additions ("Semantics"; Inmetro, NIM); L2 "Digital SI and units"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (digital SI and units; national programmes)

<!-- referenced-by:start -->
## Referenced by

- [Digital maturity of the quality infrastructure and machine-readable standards](digital-maturity-and-machine-readable-standards.md)
- [Digital quality infrastructure](README.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: S](../../glossary/s.md)
- [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md)
- [National programmes for digital certificates](national-digital-certificate-programmes.md)
- [The digital SI: values, units and uncertainty for machines](digital-si-and-units.md)
<!-- referenced-by:end -->
