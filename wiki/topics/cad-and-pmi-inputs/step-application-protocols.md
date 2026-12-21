[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › STEP application protocols

# STEP application protocols

STEP (ISO 10303) is the international family of standards for exchanging product data between computer systems; its application protocols say which data a field of use exchanges.
This project's stated input is a CAD STEP file, and only one protocol, AP242, carries [machine-readable](../../glossary/m.md#machine-readable) tolerances, so this page sets out what the family holds and what implementers have agreed.

## In brief

- [STEP](../../glossary/s.md#step) is built from parts; an [application protocol](../../glossary/a.md#application-protocol) (AP) defines the data for one field, written in the [EXPRESS](../../glossary/e.md#express) language.
- AP203 (aerospace and defence) and AP214 (automotive) were merged into AP242: decided in 2009, first edition 2014, fourth edition 2025.
- AP242 is the only STEP protocol carrying semantic PMI, and only on exact [B-rep](../../glossary/b.md#b-rep) geometry; AP203 Ed. 2 and AP214 Ed. 3 carry presentation only.
- The usual file is the Part 21 clear-text encoding; its 2016 edition adds anchors, signatures and UTF-8.
- Implementer forum practices fix the details: how PMI, [validation](../../glossary/v.md#validation) properties, tessellation, supplemental geometry, alternative shapes and identifiers are written.
- The ISO texts were not read; what the record holds comes from catalogue pages and from papers and practices that describe them.

## The family

- AP242, "Managed model-based 3D engineering", per its catalogue summaries [ISO 10303-242:2025](../../sources/i/iso-10303-242_iso_2025.md):
  - exchange and archiving of managed 3D engineering data for automotive, aerospace and mechanical products and their suppliers;
  - product data management, long-term archiving, assembly mating constraints, kinematics, composites, materials, [additive manufacturing](../../glossary/a.md#additive-manufacturing) and requirements management;
  - geometry as wireframe, surface, faceted, constructive solid, parametric and 3D [tessellated geometry](../../glossary/t.md#tessellated-geometry).
- A NIST overview adds 3D PMI, 2D draughting, presentation, form features and shape data quality to the list [Barnard Feeney et al. 2015](../../sources/s/step-tolerancing-portrait_feeney_2015.md).
  - It describes STEP's modular architecture with EXPRESS and XML [schemas](../../glossary/s.md#schema), and AP242 as formed by merging AP203 and AP214.
- Editions: 2014, 2020, 2022 and 2025 (edition 4); a revision was at committee-draft stage with comments closing April 2026 [ISO 10303-242:2025](../../sources/i/iso-10303-242_iso_2025.md).
- Edition 4 adds persistent [UUIDs](../../glossary/u.md#uuid) for [traceability](../../glossary/t.md#traceability) to downstream QIF systems; see [Linking the definition to inspection data](definition-to-inspection-links.md) [CAx Implementor Forum and Digital Metrology… 2026](../../sources/r/rp-cross-domain-exchange-downstream_caxif_2026.md).
- AP203 and AP214 have no entries of their own in the record; they are known through AP242 sources.
  - The NIST pilot used native CAD with AP203 as backup and assumed AP242 equivalent, because AP242 was not yet published [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md).
  - A survey states that AP203 and AP214 solve interoperability reasonably for explicit (B-rep and mesh) models, and expects AP242 to help with feature-based models [González-Lluch et al. 2017](../../sources/c/cad-model-quality-testing-survey_gonzalezlluch_2017.md).
- The XML encodings, ISO 10303-28 and the AP242 XML business object model ISO 10303-3001, are named in one report but not recorded [White et al. 2020](../../sources/o/open-standards-flexible-manufacturing-mbe_white_2020.md).
- AP219 holds dimensional inspection results; it is on [Formats for result records](../../stages/result-record-formats.md) [ISO 10303-219:2007](../../sources/i/iso-10303-219_iso_2007.md).
- Part 59, quality of product shape data, is on [Checking the quality of a supplied definition](definition-quality-checking.md).

## The Part 21 file

- Part 21 is the clear-text file format (.stp, .step) for product data described in EXPRESS [ISO 10303-21:2016](../../sources/i/iso-10303-21_iso_2016.md).
  - Edition 3 (2016) adds anchor, reference and signature sections, compressed exchange structures in an archive, [digital signatures](../../glossary/d.md#digital-signature) and UTF-8; it replaced the 2002 edition.
- A Library of Congress assessment of the format, for archiving [Library of Congress 2026b](../../sources/l/loc-step-file-format-description_loc.md):
  - it is maintained by ISO TC 184/SC 4 and is the usual carrier of STEP protocols; the clear-text encoding is used more than the XML one;
  - the file carries the [metadata](../../glossary/m.md#metadata) needed to load it against its EXPRESS schema, but full validation needs software that relates the file to that schema;
  - the 2016 edition allows signatures after the end of the file to verify content and signer;
  - the 1996 and 2002 editions were more widely supported than 2016 at the time of the note;
  - the Library's recommended-formats statement lists STEP as acceptable for 2D and 3D CAD.

## How PMI is written in AP242

- The [CAx Implementor Forum](../../glossary/c.md#cax-implementor-forum) practice for PMI (version 4.1, 2024, 157 pages) sets the rules for semantic representation, graphic presentation and their links [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md).
- It covers, among other things:
  - declaring the dimensioning standard, ASME or ISO, which sets the envelope or independency default (see [Size tolerances and the envelope question](../tolerancing-gdt-gps/size-tolerancing-and-envelope.md));
  - default decimal places, and the conflict between ASME round-half-even and ISO round-half-up, which it leaves out of scope;
  - a global modelling [uncertainty](../../glossary/u.md#uncertainty);
  - dimensional location and size entities, values with plus and minus bounds, ranges, limits and fits;
  - association of a tolerance to a feature, to a dimension, to several features, or to the whole part as an all-over or default tolerance;
  - datums, datum systems and datum targets; feature control frames and the supported tolerance types;
  - [saved views](../../glossary/s.md#saved-view) and [annotation planes](../../glossary/a.md#annotation-plane);
  - PMI [validation properties](../../glossary/v.md#validation-property): counts and checks that let a receiver verify completeness.
- It states that semantic PMI is supported only by AP242 and is meant only for exact B-rep geometry, not tessellated geometry.
- The name 'nominal model' on a shape marks the geometry intended to be manufactured, as opposed to simplified or offset models.
- Out of its scope: GD&T at assembly level, semantic PMI on tessellated geometry, and the rounding ambiguity; it is not a GD&T primer and is not bound to one GD&T standard.
- The meaning of semantic and presentation PMI is on [Semantic and presentation PMI](semantic-and-presentation-pmi.md).

## Other implementer practices

- [Supplemental geometry](../../glossary/s.md#supplemental-geometry): how STEP marks planes, axes, points and other non-part geometry that PMI references (release 1.3, 2025) [CAx Implementor Forum 2025b](../../sources/r/rp-supplemental-geometry_caxif_2025.md).
- Alternative shapes (release 1.0, 2025): one Part 21 file carries several shapes of the same part or assembly [CAx Implementor Forum 2025a](../../sources/r/rp-alternative-shapes_caxif_2025.md):
  - equivalent representations, such as a precise B-rep plus tessellated [levels of detail](../../glossary/l.md#level-of-detail), or a solid plus a surface model;
  - different part shapes, such as a flat blank and the formed sheet-metal part;
  - instance shapes changed in assembly, such as drilled fastener holes or a gasket before and after assembly;
  - assembly views as designed and as manufactured; the receiver chooses a shape interactively or automatically.
- Tessellated geometry: see [Tessellated nominals and tolerances on meshes](tessellated-nominals.md) [CAx Implementor Forum 2019](../../sources/r/rp-tessellated-3d-geometry_caxif_2024.md).
- Geometric validation properties: see [Validating translations and archiving CAD](cad-translation-validation-and-archiving.md) [CAx Implementor Forum 2023a](../../sources/r/rp-geometric-validation-properties_caxif_2024.md).
- PMI as Unicode strings: see [Semantic and presentation PMI](semantic-and-presentation-pmi.md) [CAx Implementor Forum 2023b](../../sources/r/rp-pmi-unicode-strings_caxif_2023.md).
- Exchange with QIF through UUIDs: see [Linking the definition to inspection data](definition-to-inspection-links.md).
- The forum's list also names practices for model styling and organisation, user-defined attributes and polyline presentation for AP203 and AP214, which were not read [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md).
- One report notes that the forum's practice for external references then required AP203 or AP214 leaf geometry, which separated semantic PMI from the geometry files [White et al. 2020](../../sources/o/open-standards-flexible-manufacturing-mbe_white_2020.md).

## Open-source readers

- The tools recorded for reading STEP are described on their own pages, with licences as recorded: [Open CASCADE Technology](../../software/open-cascade-technology.md), [STEPcode](../../software/stepcode.md), [StepParser](../../software/stepparser.md), [pythonocc-core](../../software/pythonocc-core.md) and [NIST STEP File Analyzer and Viewer](../../software/nist-step-file-analyzer-and-viewer.md).

## Gaps and open questions

- AP203 and AP214, and the XML encodings (Parts 28 and 3001), have no entries of their own.
- How [general tolerances](../../glossary/g.md#general-tolerance) and "unless otherwise specified" notes are written semantically, and how the ASME and ISO rounding rules are handled between systems.
- How the governing tolerancing standard and its edition are declared; the PMI practice has a declaration of ASME or ISO, but the record holds no rule for the edition.
- Tolerances on tessellated-only geometry are outside the practice.
- The text of the AP242 revision in progress.

## See also

- [QIF on the input side](qif-product-definition-and-plans.md) — QIF as the other carrier of the product definition into metrology.
- [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md) — JT, IGES and 3D PDF.
- [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md) — how well STEP export keeps PMI.
- [CT data formats and metadata](../ct-data-formats/README.md) — formats on the CT data side.

## Sources

- [Barnard Feeney et al. 2015](../../sources/s/step-tolerancing-portrait_feeney_2015.md) — A Portrait of an ISO STEP Tolerancing Standard as an Enabler of Smart Manufacturing Systems
- [CAx Implementor Forum 2019](../../sources/r/rp-tessellated-3d-geometry_caxif_2024.md) — Recommended Practices for 3D Tessellated Geometry
- [CAx Implementor Forum 2023a](../../sources/r/rp-geometric-validation-properties_caxif_2024.md) — Recommended Practices for Geometric and Assembly Validation Properties
- [CAx Implementor Forum 2023b](../../sources/r/rp-pmi-unicode-strings_caxif_2023.md) — Recommended Practices for PMI Unicode String Specifications
- [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md) — Recommended Practices for the Representation and Presentation of Product Manufacturing Information (PMI) (AP242)
- [CAx Implementor Forum 2025a](../../sources/r/rp-alternative-shapes_caxif_2025.md) — Recommended Practices for Alternative Shapes
- [CAx Implementor Forum 2025b](../../sources/r/rp-supplemental-geometry_caxif_2025.md) — Recommended Practices for Supplemental Geometry
- [CAx Implementor Forum and Digital Metrology… 2026](../../sources/r/rp-cross-domain-exchange-downstream_caxif_2026.md) — Recommended Practices for Cross-Domain Exchange for Downstream Uses
- [González-Lluch et al. 2017](../../sources/c/cad-model-quality-testing-survey_gonzalezlluch_2017.md) — A survey on 3D CAD model quality assurance and testing tools
- [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md) — Testing the Digital Thread in Support of Model-Based Manufacturing and Inspection
- [ISO 10303-219:2007](../../sources/i/iso-10303-219_iso_2007.md) — ISO 10303-219:2007 — Industrial automation systems and integration — Product data representation and exchange — Part 219: Application protocol: Dimensional inspection …
- [ISO 10303-21:2016](../../sources/i/iso-10303-21_iso_2016.md) — ISO 10303-21:2016 — Industrial automation systems and integration — Product data representation and exchange — Part 21: Implementation methods: Clear text encoding of …
- [ISO 10303-242:2025](../../sources/i/iso-10303-242_iso_2025.md) — ISO 10303-242:2025 — Industrial automation systems and integration — Product data representation and exchange — Part 242: Application protocol: Managed model-based 3D …
- [Library of Congress 2026b](../../sources/l/loc-step-file-format-description_loc.md) — STEP-file, ISO 10303-21 (format description fdd000448, last significant update 2026-07-30, draft status preliminary)
- [NIST STEP File Analyzer and Viewer](../../software/nist-step-file-analyzer-and-viewer.md)
- [Open CASCADE Technology](../../software/open-cascade-technology.md)
- [pythonocc-core](../../software/pythonocc-core.md)
- [STEPcode](../../software/stepcode.md)
- [StepParser](../../software/stepparser.md)
- [White et al. 2020](../../sources/o/open-standards-flexible-manufacturing-mbe_white_2020.md) — Open Standards for Flexible Discrete Manufacturing in the Model-Based Enterprise

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L3 overview (coverage gaps, open questions, terminology); L2 "STEP family"; "Translation validation and archiving" (supporting AP242 practices)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (STEP family); § 3.4 "Nominal side"; § 4 block T11; § 5.1 track T04 and T05 items for P0-03
- [PROJECT.md](../../../PROJECT.md) — "Inputs" (a CAD STEP file as process input)

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Formal semantics and proposed tolerancing languages](../tolerancing-gdt-gps/tolerance-semantics-and-languages.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: S](../../glossary/s.md)
- [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md)
- [Known inconsistencies in the research record](../../about/record-inconsistencies.md)
- [Lineage of results formats](../report-formats/results-format-lineage.md)
- [Linking the definition to inspection data](definition-to-inspection-links.md)
- [Semantic and presentation PMI](semantic-and-presentation-pmi.md)
- [Tessellated nominals and tolerances on meshes](tessellated-nominals.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
- [Validating translations and archiving CAD](cad-translation-validation-and-archiving.md)
<!-- referenced-by:end -->
