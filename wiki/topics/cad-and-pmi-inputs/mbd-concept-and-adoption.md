[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Model-based definition: concept and evidence

# Model-based definition: concept and evidence

Model-based definition puts the dimensions, tolerances and notes of a part into its 3D CAD model, so that the model rather than a drawing defines the product.
For automated inspection this matters because software can read a model; this page gives what the concept covers and what studies report about its use.

## In brief

- In [model-based definition](../../glossary/m.md#model-based-definition) (MBD) an annotated 3D [CAD model](../../glossary/c.md#cad-model) carries geometry plus [product and manufacturing information](../../glossary/p.md#pmi) (PMI), readable by people and by machines.
- Three scenarios are described: the model as master with drawings derived from it, drawings suppressed, and an enterprise model that also holds process and life-cycle data.
- No standard says what minimum information a model must carry to replace a drawing; one survey tried and could not establish a common information model.
- A NIST pilot on three parts reports a 74.8 % shorter total cycle time for model-based than for drawing-based processes.
- A case study reports about 30 % less authoring time for PMI than for drawings; two theses report 96 % to 99.7 % of drawing content transposable to models.
- Drawings remain common: 74 % of respondents in one survey still received a drawing in some form, and drawings often stay the contractual reference.

## What a model-based definition holds

- A thesis on Finnish firms defines the MBD dataset as a 3D model with geometry plus PMI: surface qualities, tolerances, materials, additional instructions and identification [Uski 2024](../../sources/m/mbd-manufacturing-ecosystems_uski_2024.md).
- A survey paper lists the content an MBD must carry [Ruemler et al. 2017](../../sources/p/promoting-mbd-complete-definition_ruemler_2016.md):
  - geometry, GD&T and functional tolerances and annotations (FT&A), base coordinate systems, flag notes;
  - material, surface finish, weight, general notes;
  - product [metadata](../../glossary/m.md#metadata): part number, bill of materials, version, change history.
- The same paper notes that ASME Y14.41 and ISO 16792 say how to annotate a model, but not what minimum information it must contain.
- A NIST contractor report breaks an MBD into product geometry, annotations, coordinate systems, [supplemental geometry](../../glossary/s.md#supplemental-geometry) and [saved views](../../glossary/s.md#saved-view) [Cheney & Fischer 2015c](../../sources/p/pmi-modeling-capability-ctc-verification_cheney_2015.md); the parts are described on [Semantic and presentation PMI](semantic-and-presentation-pmi.md).
- The NIST pilot uses the wider term [model-based enterprise](../../glossary/m.md#model-based-enterprise) (MBE) and links it to the [digital thread](../../glossary/d.md#digital-thread) that carries model data from design to inspection [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md).

## Three scenarios

- An aerospace study describes three MBD scenarios [Alemanni et al. 2011](../../sources/m/mbd-design-plm_alemanni_2011.md):
  - the 3D model is master for geometry, and drawings are generated from it;
  - drawings are suppressed, with 3D FT&A and shop-floor viewers;
  - enterprise MBD, where material, process and life-cycle data are also embedded in the model.
- With an industry group the study derived requirements for an MBD data structure, among them accessibility, centralisation, consistency and standardisation.
- It noted that at the time the only standards for MBD content were those for FT&A (ASME Y14.5-2009, ISO 1101:2004).
- German automotive practice moves in two stages, simplified drawings and then [drawingless product documentation](../../glossary/d.md#drawingless-product-documentation) [Agovic et al. 2022](../../sources/d/drawingless-manufacturing-implementation_agovic_2022.md); the guideline behind it is on [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md).

## Why drawings are still used

- Interviews in two aerospace companies identified seven processes that still depend on drawings [Quintana et al. 2010](../../sources/m/mbd-replace-drawings_quintana_2010.md) [Quintana 2011](../../sources/e/elimination-dessins-modification-ingenierie_quintana_2011.md):
  - bidding, [validation](../../glossary/v.md#validation) and release, manufacturing, inspection, certification, engineering change management, and long-term storage;
  - the article reports 34 interviews; the thesis reports 34 to 41 across engineering, configuration management, airworthiness, certification, manufacturing, inspection and knowledge management;
  - the paywalled article was read through its full reprint in the thesis.
- The thesis classes drawing content into core, peripheral and management elements, and states for each whether it stays required, becomes optional, must be adapted or is no longer needed in an annotated model.
- It sets requirements for annotated models on access and visualisation, content, presentation, management, security and long-term storage, and notes aerospace life cycles beyond 50 years.
- Representatives of the civil-aviation authority indicated that annotated models can replace drawings in certification if the data stay accessible over the life cycle.
- A survey with 37 responses, mostly from the US Midwest, found that 74 % still received a drawing in some form [Ruemler et al. 2017](../../sources/p/promoting-mbd-complete-definition_ruemler_2016.md):
  - native CAD (14 of 18) and STEP (11 of 18) were the formats most often received;
  - CMM and inspection programs were the most frequent use of the model;
  - 60 % could make a part from the model alone but would have to interrogate it by hand for dimensions.
- A drawing-extraction paper states that drawings, not CAD models, usually remain the contractual and quality-control reference, because tolerances and applicable standards are added there [Scheibel et al. 2021](../../sources/d/dimension-requirements-drawings-qc_scheibel_2021.md).
- A NIST demonstration report also notes that 2D drawings still dominate as contract documents [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md).

## Reported effects

- The NIST pilot compared drawing-based and model-based flows through design annotation, machining and CMM inspection of three prismatic parts [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md):
  - total cycle time fell by 74.8 % on average (60.3 h against 15.2 h);
  - the drawing-based supplier raised 12 interpretation questions, the model-based supplier none;
  - a depth callout left out of both definitions gave a nonconforming through-hole only in the drawing-based path, because the model path had the modelled geometry plus a default [profile tolerance](../../glossary/p.md#profile-tolerance) note;
  - stated limits: AP242 was not yet published, only three parts, possible observation bias, and drawing-based inspection reused the supplier's rebuilt model.
- An Austrian case study with about fifty 3D masters reports that PMI took about 30 % less time than drawing creation, and that all drawing information could be carried as PMI [Agovic et al. 2022](../../sources/d/drawingless-manufacturing-implementation_agovic_2022.md).
  - It raises authoring questions: which dimensions to show when viewers can measure the model, how to place PMI in a structured way, and whether to remove design history before data go to suppliers.
- The aerospace thesis reports 96 % feasibility for transposing drawing annotations over eleven sample drawings, and about 11 % lower average processing time and cost in a simulated model-based change process [Quintana 2011](../../sources/e/elimination-dessins-modification-ingenierie_quintana_2011.md).
- A companion master's thesis re-created the unit cases of ASME Y14.5M-1994 as 3D annotations under ASME Y14.41-2003 [Venne 2009](../../sources/t/transposition-annotations-maquette-aeronautique_venne_2009.md):
  - 97 % of the unit cases were transposable;
  - industrial drawing samples agreed with the standards in 81 % of cases;
  - 99.7 % of the industrial sample content was transposable; the study covers technical feasibility only.
- The Finnish thesis compared four ways of programming a CMM on three parts, from manual to fully automatic from semantic PMI [Uski 2024](../../sources/m/mbd-manufacturing-ecosystems_uski_2024.md):
  - automatic programming from PMI saved programming time for small series;
  - a skilled programmer's code ran faster per part in large series;
  - the main barrier reported was staff skills, and tool compatibility between systems limited automation.
- A state-of-the-art review of MBD and model-based enterprise was recorded but not read, because of a bot wall [Goher et al. 2021](../../sources/m/mbd-enterprise-state-of-art_goher_2021.md).
- A study of [first article](../../glossary/f.md#first-article) effort in drawing-based and model-based flows is on [Digital and model-based first article inspection](../first-article-inspection/model-based-fai.md).

## Gaps and open questions

- What minimum information set a model must carry to replace a drawing for inspection; the survey could not establish a common information model [Ruemler et al. 2017](../../sources/p/promoting-mbd-complete-definition_ruemler_2016.md).
- The reported effects come from few parts and single companies; the research found no larger comparison.
- How a model becomes the contractual reference where the drawing still holds that role.

## See also

- [Semantic and presentation PMI](semantic-and-presentation-pmi.md) — what semantic and presentation PMI are.
- [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md) — the standards for authoring and delivering annotated models.
- [National practice for model-based definition](national-mbd-practice.md) — national standards and practice reports, including the French-language aerospace theses.
- [Digital and model-based first article inspection](../first-article-inspection/model-based-fai.md) — first article inspection when the model holds the requirements.

## Sources

- [Agovic et al. 2022](../../sources/d/drawingless-manufacturing-implementation_agovic_2022.md) — Digital Transformation – Implementation of Drawingless Manufacturing: A Case Study
- [Alemanni et al. 2011](../../sources/m/mbd-design-plm_alemanni_2011.md) — Model-based definition design in the product lifecycle management scenario
- [Cheney & Fischer 2015c](../../sources/p/pmi-modeling-capability-ctc-verification_cheney_2015.md) — Measuring the PMI Modeling Capability in CAD Systems: Report 1 - Combined Test Case Verification
- [Goher et al. 2021](../../sources/m/mbd-enterprise-state-of-art_goher_2021.md) — Model-Based Definition and Enterprise: State-of-the-art and future trends
- [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md) — Testing the Digital Thread in Support of Model-Based Manufacturing and Inspection
- [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md) — End-to-end Demonstration of the Quality Information Framework (QIF) Standard at the International Manufacturing Technology Show (IMTS) 2014
- [Quintana 2011](../../sources/e/elimination-dessins-modification-ingenierie_quintana_2011.md) — Vers l'élimination des dessins d'ingénierie des processus de modification d'ingénierie en aéronautique
- [Quintana et al. 2010](../../sources/m/mbd-replace-drawings_quintana_2010.md) — Will Model-based Definition replace engineering drawings throughout the product lifecycle? A global perspective from aerospace industry
- [Ruemler et al. 2017](../../sources/p/promoting-mbd-complete-definition_ruemler_2016.md) — Promoting Model-Based Definition to Establish a Complete Product Definition
- [Scheibel et al. 2021](../../sources/d/dimension-requirements-drawings-qc_scheibel_2021.md) — Extraction of dimension requirements from engineering drawings for supporting quality control in production processes
- [Uski 2024](../../sources/m/mbd-manufacturing-ecosystems_uski_2024.md) — Model-Based Definition in Manufacturing Ecosystems: A Case of Finnish Mechanical Engineering Industry
- [Venne 2009](../../sources/t/transposition-annotations-maquette-aeronautique_venne_2009.md) — Capture des annotations au sein de la maquette numérique en développement de produits aéronautiques

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L3 overview (scope, open questions, terminology); L2 "MBD concept, adoption and evidence"; language-sweep notes (France/Québec)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (MBD cluster, stated numbers)

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Engineering drawings as an input](engineering-drawings-as-input.md)
- [Glossary: M](../../glossary/m.md)
- [Linking the definition to inspection data](definition-to-inspection-links.md)
- [National practice for model-based definition](national-mbd-practice.md)
- [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md)
<!-- referenced-by:end -->
