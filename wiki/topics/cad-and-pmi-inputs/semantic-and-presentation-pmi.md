[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Semantic and presentation PMI

# Semantic and presentation PMI

Product and manufacturing information (PMI) is the set of dimensions, tolerances, datums and notes attached to a 3D model; it can be stored as pictures for people, as data for machines, or both.
Only the [machine-readable](../../glossary/m.md#machine-readable) form lets inspection software find a characteristic and its tolerance without a person reading it, so the difference decides what an automated pipeline can use.

## In brief

- Presentation (graphic) [PMI](../../glossary/p.md#pmi) is drawn for people: polylines, tessellated text or characters placed in 3D.
- Semantic (representation) PMI is machine-readable: tolerance type, value, [modifiers](../../glossary/m.md#modifier), datum system and the faces it applies to.
- A model may hold one or both, linked; an annotation that looks right can still lack its semantics.
- An annotated model also holds coordinate systems, [supplemental geometry](../../glossary/s.md#supplemental-geometry), [saved views](../../glossary/s.md#saved-view) and [annotation planes](../../glossary/a.md#annotation-plane).
- Three standards bodies share the work: tolerance meaning, how it is shown, and how it is exchanged; implementers then test in forums.
- Structured text strings are a third route, between plain graphics and semantic entities.
- Semantic PMI is easily lost in exchange; one group works on rebuilding it from the graphics.

## Syntax and semantics

- A NIST paper separates the syntax of a GD&T symbol (its symbolic presentation) from its semantics (the meaning of the [tolerance zone](../../glossary/t.md#tolerance-zone)) [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md).
  - A CAD system may store GD&T as plain graphic text, or as a semantic object holding type, zone magnitude, modifiers, datum system and associated faces, from which the graphic is generated.
- The NIST pilot defines presentation PMI as human-readable, on a drawing or in 3D, and representation PMI as semantic and machine-readable [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md).
  - At the time, ASME Y14.41-2012 and MIL-STD-31000A Appendix B governed presentation and model organisation, but no standard governed how CAD systems structure representation PMI.
- A NIST overview places presentation PMI in viewing formats such as [3D PDF](../../glossary/0-9.md#3d-pdf) and JT, and representation PMI where CAM and CMM planning query it [Barnard Feeney et al. 2015](../../sources/s/step-tolerancing-portrait_feeney_2015.md).
- The AP242 practice allows presentation as polylines, as tessellated graphics, or as characters, and defines how a presentation is linked to its representation [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md).
- In CAD, GD&T is stored as attributes on [B-rep](../../glossary/b.md#b-rep) faces that designate datums and toleranced features [Hoffmann et al. 2014](../../sources/g/geometric-interoperability-queries_hoffmann_2014.md).
- A NIST strategy paper notes that GD&T standards still rely heavily on presentation to convey meaning [Frechette et al. 2013](../../sources/g/gdt-conformance-testing-strategy_frechette_2013.md).
- Japanese standards separate displayed requirements ([annotations](../../glossary/a.md#annotation)) from non-displayed requirements ([attributes](../../glossary/m.md#model-attribute)) that are held in the model without being shown [Kanada 2017](../../sources/d/dtpd-3d-drawing-standard_kanada_2017.md) [JAMA/JAPIA 2026](../../sources/c/cad-requirements-guideline-v4_jama_2026.md).
- What the tolerance symbols mean is on [Tolerancing: GD&T and GPS](../tolerancing-gdt-gps/README.md); this page is about how they are carried.

## The parts of an annotated model

- A NIST contractor report describes each part of an MBD and what good representation and presentation look like [Cheney & Fischer 2015c](../../sources/p/pmi-modeling-capability-ctc-verification_cheney_2015.md):
  - product geometry: a solid or shell with defect-free topology and [metadata](../../glossary/m.md#metadata);
  - annotations: typed, with named parameters, associated with exactly the affected faces;
  - coordinate systems: named, and associated with the [datum reference frames](../../glossary/d.md#datum-reference-frame) they realise;
  - supplemental geometry, such as datum-target areas and hole centrelines;
  - saved views: subsets of annotations with a view orientation, possibly with cross-sections.
- The same report names [cross-highlighting](../../glossary/c.md#cross-highlighting): selecting an annotation shows its faces, and the other way round.
- It states that matching annotations between dissimilar models must go through matched geometry, not through presentation attributes.
- It found several PMI constructs modelled differently by different CAD systems while each was valid under the ASME standards, which complicates automated checking.
- An implementer practice marks geometry that is not part of the manufactured shape so that PMI can reference it [CAx Implementor Forum 2025b](../../sources/r/rp-supplemental-geometry_caxif_2025.md):
  - planes, axes, points, coordinate systems, shells, wireframes and tessellated elements;
  - uses include datum reference planes, centre lines, tool targets and named axis placements for NC programming and coordinate measuring;
  - it adopts the term "supplemental geometry" from ASME Y14.41 and ISO 16792.
- A Japanese automotive guideline asks CAD systems to support "virtual elements" as annotation targets, such as the line where two planes meet or the point where three planes meet [JAMA/JAPIA 2026](../../sources/c/cad-requirements-guideline-v4_jama_2026.md).
  - Their links to the source geometry must be readable by external systems such as measurement software.

## The standards chain

- A NIST overview describes three committees in a chain [Barnard Feeney et al. 2015](../../sources/s/step-tolerancing-portrait_feeney_2015.md):
  - ISO TC 213 and ASME Y14.5 define the syntax and semantics of tolerances;
  - ISO TC 10 (ISO 16792) defines their 2D and 3D presentation;
  - ISO TC 184/SC 4 defines computable exchange models, and vendor implementations are then tested in the [CAx Implementor Forum](../../glossary/c.md#cax-implementor-forum).
- There is a time lag at each step; newer ISO GPS standards reach later AP242 editions with a delay.
- A 2008 review of the standards for specifying, verifying and exchanging product geometry was recorded but not read (paywalled) [Srinivasan 2008](../../sources/s/standardizing-specification-verification-exchange_srinivasan_2008.md).
- How AP242 writes semantic PMI is on [STEP application protocols](step-application-protocols.md); QIF holds both forms, and a NIST tool reports only the semantic one [Lipman 2019](../../sources/q/qif-pmi-report-software_lipman_2019.md).

## Structured strings

- An implementer practice writes GD&T, surface-texture and weld annotations as structured [Unicode strings](../../glossary/p.md#pmi-unicode-string) in STEP [CAx Implementor Forum 2023b](../../sources/r/rp-pmi-unicode-strings_caxif_2023.md):
  - keywords name the annotation type, for example DIM, FCF, DTM, TGT, all-around and all-over;
  - Unicode code points stand for characteristic symbols, and delimiters mark compartments, groups, stacked text and fractions;
  - it references ASME Y14.5-2018, Y14.36-2018, ISO 1101:2017, ISO 14405-3:2016 and ISO 2553:2019;
  - it was first developed at the request of the LOTAR project in 2009 (Revision J, 2011); version 1.0 dates from 2023;
  - it states that it is a structured text form, not semantic representation.
- A robotics paper puts semantic GD&T into AP242 Edition 2 files in two ways [Mohammed et al. 2024](../../sources/s/semantic-gdt-step-ap242-robotic_mohammed_2023.md):
  - one structured Unicode string per annotation, splitting every value, as an extension of the practice above;
  - the standard AP242 tolerance entities, which need more steps to parse;
  - it lists seven combinations in which dimensions, [feature control frames](../../glossary/t.md#tolerance-indicator) and datum callouts occur on a model.

## From graphic back to semantic

- A Japanese group notes that semantic PMI is easily lost during exchange, leaving only graphic PMI [Murakami et al. 2026](../../sources/g/graphic-to-semantic-pmi-generation_murakami_2026.md).
  - It is building a system that recognises standard-conformant graphic PMI and generates semantic PMI from it; only the abstract was read, and the method is not described there.
- Measured losses of semantic PMI in translation are on [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md).

## Gaps and open questions

- How default and [general tolerances](../../glossary/g.md#general-tolerance), all-over profile notes and "unless otherwise specified" notes are represented semantically.
  - The AP242 practice covers all-over and default tolerances [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md); in the NIST pilot a default profile note covered an omitted callout [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md).
- The MIL-STD-31000A annotation-quality criteria do not cover an annotation that is presented correctly but lacks its semantics [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md).
- How reliable recovery of semantics from graphics can be; the research holds abstracts only.

## See also

- [STEP application protocols](step-application-protocols.md) — how AP242 carries semantic and presentation PMI.
- [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md) — how CAD systems and exchange files are tested for PMI.
- [Formal semantics and proposed tolerancing languages](../tolerancing-gdt-gps/tolerance-semantics-and-languages.md) — formal models of tolerance meaning.
- [QIF on the input side](qif-product-definition-and-plans.md) — QIF as a carrier of semantic PMI.

## Sources

- [Barnard Feeney et al. 2015](../../sources/s/step-tolerancing-portrait_feeney_2015.md) — A Portrait of an ISO STEP Tolerancing Standard as an Enabler of Smart Manufacturing Systems
- [CAx Implementor Forum 2023b](../../sources/r/rp-pmi-unicode-strings_caxif_2023.md) — Recommended Practices for PMI Unicode String Specifications
- [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md) — Recommended Practices for the Representation and Presentation of Product Manufacturing Information (PMI) (AP242)
- [CAx Implementor Forum 2025b](../../sources/r/rp-supplemental-geometry_caxif_2025.md) — Recommended Practices for Supplemental Geometry
- [Cheney & Fischer 2015c](../../sources/p/pmi-modeling-capability-ctc-verification_cheney_2015.md) — Measuring the PMI Modeling Capability in CAD Systems: Report 1 - Combined Test Case Verification
- [Frechette et al. 2013](../../sources/g/gdt-conformance-testing-strategy_frechette_2013.md) — Strategy for Testing Conformance to Geometric Dimensioning & Tolerancing Standards
- [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md) — Testing the Digital Thread in Support of Model-Based Manufacturing and Inspection
- [Hoffmann et al. 2014](../../sources/g/geometric-interoperability-queries_hoffmann_2014.md) — Geometric interoperability via queries
- [JAMA/JAPIA 2026](../../sources/c/cad-requirements-guideline-v4_jama_2026.md) — JAMA/JAPIA CAD機能要求ガイドライン for 3D Annotated Model, JAMAEIC061 V4.0 (January 2026; V1.0 2009, V2.0 2021, V3.0 2024)
- [Kanada 2017](../../sources/d/dtpd-3d-drawing-standard_kanada_2017.md) — DTPD（3D製図）規格（その現状と今後）
- [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md) — Testing Implementations of Geometric Dimensioning and Tolerancing in CAD Software
- [Lipman 2019](../../sources/q/qif-pmi-report-software_lipman_2019.md) — Software to Report Product and Manufacturing Information in QIF Files
- [Mohammed et al. 2024](../../sources/s/semantic-gdt-step-ap242-robotic_mohammed_2023.md) — Using semantic Geometric Dimensioning and Tolerancing (GD&T) information from STEP AP242 neutral exchange files for robotic applications
- [Murakami et al. 2026](../../sources/g/graphic-to-semantic-pmi-generation_murakami_2026.md) — モデルベース定義のためのグラフィックPMI国際標準データからセマンティックPMI情報の生成
- [Srinivasan 2008](../../sources/s/standardizing-specification-verification-exchange_srinivasan_2008.md) — Standardizing the specification, verification, and exchange of product geometry: Research, status and trends

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L3 overview (terminology, open questions); L2 "Semantic vs presentation PMI"; "Translation validation and archiving" (supporting AP242 practices); language-sweep notes (Japan)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (semantic vs presentation cluster); § 3.7; § 6.2

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Checking the quality of a supplied definition](definition-quality-checking.md)
- [Digital and model-based first article inspection](../first-article-inspection/model-based-fai.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: S](../../glossary/s.md)
- [Model-based definition: concept and evidence](mbd-concept-and-adoption.md)
- [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md)
- [STEP application protocols](step-application-protocols.md)
- [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
<!-- referenced-by:end -->
