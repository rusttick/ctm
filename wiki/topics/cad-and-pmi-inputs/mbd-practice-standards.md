[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Standards for authoring and delivering model-based definitions

# Standards for authoring and delivering model-based definitions

Practice standards say how dimensions and tolerances are placed on a 3D model, how the model is organised, and which files make up the definition handed to a supplier.
For an inspector they decide where the characteristics are found in a model and which delivered file is the one to inspect against.

## In brief

- ISO 16792 and ASME Y14.41 are the international and US standards for digital product definition data: how a model is annotated and organised.
- They say how to annotate, not what minimum information a model must hold.
- ASME Y14.47 gives a model organisation framework; ASME Y14.46 does the same job for [additive manufacturing](../../glossary/a.md#additive-manufacturing).
- MIL-STD-31000B defines the US defence technical data package, including model-based packages.
- It sorts files into native, neutral and viewable, master and derivative, and authoritative or reference; only authoritative data may be inspected to.
- German automotive guidance (VDA 4953) describes simplified drawings and drawing-free documentation.
- The standard texts are paywalled or bot-walled; what the record holds comes from catalogue pages and secondary sources.

## ISO 16792 and ASME Y14.41

- ISO 16792:2021 (edition 3) sets requirements for preparing and revising [digital product definition](../../glossary/d.md#digital-product-definition) data [ISO 16792:2021](../../sources/i/iso-16792_iso_2021.md):
  - it supports two methods: 3D model only, and 3D model with a 2D drawing in digital form;
  - it aims to improve modelling and annotation practice and to guide CAD software developers;
  - it applies ISO technical documentation and GPS rules, such as ISO 129-1 and ISO 1101, to 3D annotation;
  - it replaced the 2006 and 2015 editions; a revision is reported in development.
- A NIST overview places ISO 16792 mainly as a presentation standard: how PMI is shown on a model for a human reader [Barnard Feeney et al. 2015](../../sources/s/step-tolerancing-portrait_feeney_2015.md).
- ASME Y14.41-2019 sets requirements for preparing and revising digital product definition data, with exceptions and additions to other ASME standards for data sets and digital drawings [ASME Y14.41-2019](../../sources/a/asme-y14-41_asme_2019.md).
  - Where it is silent, the other ASME Y14 standards apply; whether 2019 is still the current edition was unclear at the check.
- The NIST pilot states that Y14.41 defines the basic structure of an MBD but not a computer-readable model organisation [schema](../../glossary/s.md#schema) [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md).
  - ASME Y14.41.1, a 3D model organisation schema derived from MIL-STD-31000A Appendix B, was then in development; its later status was not found.
- A survey paper notes that both standards say how to annotate but not what minimum content a model needs [Ruemler et al. 2017](../../sources/p/promoting-mbd-complete-definition_ruemler_2016.md).

## Model organisation

- ASME Y14.47-2023 gives a model organisation framework for MBD, with requirements and guidelines for CAD users so that consumers get consistent content and structure [ASME Y14.47-2023](../../sources/a/asme-y14-47_asme_2023.md).
  - It is compliant with the annotated model of Y14.41, starts with mechanical items and is meant as a base for any discipline; it replaced the 2019 edition.
  - ASME Y14.46-2022 uses Y14.47 codes to state the level of content in a data-set type [ASME Y14.46-2022](../../sources/a/asme-y14-46_asme_2022.md); see [Product definition for additive manufacturing](additive-manufacturing-product-definition.md).
- A NIST experiment used Y14.41, Y14.47 and ISO 16792 with AP242, [MTConnect](../../glossary/m.md#mtconnect) and QIF [Hedberg et al. 2022](../../sources/r/requirements-design-manufacturing-inspection_hedberg_2022.md).
- [Saved views](../../glossary/s.md#saved-view), [annotation planes](../../glossary/a.md#annotation-plane) and [supplemental geometry](../../glossary/s.md#supplemental-geometry), the organising parts of a model, are on [Semantic and presentation PMI](semantic-and-presentation-pmi.md).

## US defence technical data packages

- MIL-STD-31000B (2018) defines the [technical data package](../../glossary/t.md#technical-data-package) (TDP); the standard itself was behind a bot wall and is known through a 2024 presentation and other citations [US Department of Defense 2018](../../sources/m/mil-std-31000b_dod_2018.md) [US Army DEVCOM Armaments Center 2024](../../sources/m/mil-std-31000-tdps-acquisition_windham_2024.md).
- The presentation describes the TDP as the authoritative engineering definition of an item, used for manufacture, inspection, logistics and configuration management, not as a manufacturing document [US Army DEVCOM Armaments Center 2024](../../sources/m/mil-std-31000-tdps-acquisition_windham_2024.md):
  - three product-definition approaches: fully defined, performance based, commercial item;
  - three TDP levels: conceptual, developmental, product;
  - two TDP types: 2D drawing based, and 3D model based (native CAD, 3D-intelligent PDF viewables, neutral files and derived 2D drawings);
  - elements include engineering design data, specifications, special inspection equipment and tooling, software documentation, quality assurance provisions, critical process descriptions and additive manufacturing data files.
- Its format taxonomy:
  - native (authoring, high fidelity), [neutral](../../glossary/n.md#neutral-format) (for example STEP, IGES, STL; machine to machine), viewable (for example 3D-intelligent PDF, JT, X3D; for people);
  - each file is master or [derivative](../../glossary/d.md#derivative-model);
  - each is [authoritative](../../glossary/a.md#authoritative-data) (one can build to it and inspect to it) or reference (it cannot be inspected to).
- Revision A had an appendix with a model organisation schema and an appendix with [product data quality](../../glossary/p.md#product-data-quality) criteria: 66 geometry criteria and 10 annotation-quality categories [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md) [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md).
- Revision B adds 3D-intelligent PDF viewables [US Department of Defense 2018](../../sources/m/mil-std-31000b_dod_2018.md).
- A US defence pilot for model-based [first article](../../glossary/f.md#first-article) data is on [Digital and model-based first article inspection](../first-article-inspection/model-based-fai.md).

## Drawing and documentation practice in the US line

- ASME Y14.100-2017, renamed in 2017 from "[Engineering Drawing](../../glossary/e.md#engineering-drawing) Practices" to "Engineering Product Definition and Related Documentation Practices", gives the essential requirements for drawings and associated lists, and from 2017 for product definition more broadly [ASME Y14.100-2017](../../sources/a/asme-y14-100_asme_2017.md).
  - It is used with ASME Y14.24 (types of drawings), Y14.34 (associated lists) and Y14.35 (revisions); drawings as an input are on [Engineering drawings as an input](engineering-drawings-as-input.md).

## German automotive practice

- VDA 4953 has two parts [VDA 4953-1](../../sources/v/vda-4953_vda_2014.md):
  - part 1, the simplified drawing, combines a drawing with the 3D model and a master data sheet;
  - part 2 (2014-11), [drawingless product documentation](../../glossary/d.md#drawingless-product-documentation), lets the 3D master carry the definition, with a data-management concept of drawing-free process containers.
- A case study summarises the path: simplified drawings show only identifying text, the rest sits in a master data list; drawing-free containers hold non-geometric [metadata](../../glossary/m.md#metadata) and 3D data with PMI, without capturing anything twice across CAx and PDM systems [Agovic et al. 2022](../../sources/d/drawingless-manufacturing-implementation_agovic_2022.md).
- VDA 4955 on CAD data quality is on [Checking the quality of a supplied definition](definition-quality-checking.md); other national standards are on [National practice for model-based definition](national-mbd-practice.md).

## Gaps and open questions

- The status of ASME Y14.41.1 and of the ISO 16792 revision.
- How "authoritative" and "reference" data are marked in a delivered data set, and which one may be inspected to [US Army DEVCOM Armaments Center 2024](../../sources/m/mil-std-31000-tdps-acquisition_windham_2024.md).
- What minimum information set a model needs to replace a drawing; none of these standards states one.

## See also

- [Model-based definition: concept and evidence](mbd-concept-and-adoption.md) — what MBD is and what studies report.
- [National practice for model-based definition](national-mbd-practice.md) — Japanese, Chinese, Russian and other national practice.
- [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md) — viewable formats named in the taxonomy.
- [First article records and reports](../first-article-inspection/fai-records-and-reports.md) — where the delivered definition meets the first-article record.

## Sources

- [Agovic et al. 2022](../../sources/d/drawingless-manufacturing-implementation_agovic_2022.md) — Digital Transformation – Implementation of Drawingless Manufacturing: A Case Study
- [ASME Y14.100-2017](../../sources/a/asme-y14-100_asme_2017.md) — ASME Y14.100-2017 — Engineering Product Definition and Related Documentation Practices
- [ASME Y14.41-2019](../../sources/a/asme-y14-41_asme_2019.md) — ASME Y14.41-2019 — Digital Product Definition Data Practices
- [ASME Y14.46-2022](../../sources/a/asme-y14-46_asme_2022.md) — ASME Y14.46-2022 — Product Definition for Additive Manufacturing
- [ASME Y14.47-2023](../../sources/a/asme-y14-47_asme_2023.md) — ASME Y14.47-2023 — Model Organization Practices
- [Barnard Feeney et al. 2015](../../sources/s/step-tolerancing-portrait_feeney_2015.md) — A Portrait of an ISO STEP Tolerancing Standard as an Enabler of Smart Manufacturing Systems
- [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md) — Testing the Digital Thread in Support of Model-Based Manufacturing and Inspection
- [Hedberg et al. 2022](../../sources/r/requirements-design-manufacturing-inspection_hedberg_2022.md) — Defining requirements for integrating information between design, manufacturing, and inspection
- [ISO 16792:2021](../../sources/i/iso-16792_iso_2021.md) — ISO 16792:2021 — Technical product documentation — Digital product definition data practices
- [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md) — Testing Implementations of Geometric Dimensioning and Tolerancing in CAD Software
- [Ruemler et al. 2017](../../sources/p/promoting-mbd-complete-definition_ruemler_2016.md) — Promoting Model-Based Definition to Establish a Complete Product Definition
- [US Army DEVCOM Armaments Center 2024](../../sources/m/mil-std-31000-tdps-acquisition_windham_2024.md) — MIL-STD-31000 Technical Data Packages in Acquisition
- [US Department of Defense 2018](../../sources/m/mil-std-31000b_dod_2018.md) — MIL-STD-31000B Department of Defense Standard Practice: Technical Data Packages
- [VDA 4953-1](../../sources/v/vda-4953_vda_2014.md) — VDA 4953-1 — Vereinfachte Zeichnung (simplified drawing) and VDA 4953-2:2014-11 Zeichnungslose Produktdokumentation (ZPD) / Drawing-free Product Documentation, Verband …

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L2 "MBD authoring and delivery practice standards"; "Drawing practice"; L3 overview (coverage gaps, open questions, terminology)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (practice standards); § 5.1 track T09 item for P0-03

<!-- referenced-by:start -->
## Referenced by

- [ASME Y14.5 and the American standards line](../tolerancing-gdt-gps/asme-y14-5-system.md)
- [CAD and PMI inputs](README.md)
- [Engineering drawings as an input](engineering-drawings-as-input.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: D](../../glossary/d.md)
- [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md)
- [Linking the definition to inspection data](definition-to-inspection-links.md)
- [Model-based definition: concept and evidence](mbd-concept-and-adoption.md)
- [National dialects: Japan, China and Korea](../tolerancing-gdt-gps/national-dialects-asia.md)
- [National practice for model-based definition](national-mbd-practice.md)
- [Product definition for additive manufacturing](additive-manufacturing-product-definition.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
<!-- referenced-by:end -->
