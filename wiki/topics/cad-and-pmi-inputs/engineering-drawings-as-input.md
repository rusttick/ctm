[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Engineering drawings as an input

# Engineering drawings as an input

Many parts are still defined by 2D [engineering drawings](../../glossary/e.md#engineering-drawing), which arrive as CAD-exported vector files, as raster images, or as scans of old paper.
The form of the drawing decides whether its dimensions and tolerances can be read directly as data or must first be recognised from an image.

## In brief

- Drawings often remain the contractual and quality-control reference, even where a 3D model exists.
- ISO 128 sets how drawings show geometry; ISO 129-1 how they present dimensions and tolerances; ASME Y14.100 is the US practice for the drawing package.
- ISO 129-1 covers presentation only; the meaning of a tolerance is set by the GPS standards.
- A [vector drawing](../../glossary/v.md#vector-drawing) (PDF, DXF, SVG) holds text and lines that can be read without character recognition.
- A [raster drawing](../../glossary/r.md#raster-drawing) is an image: high-quality output of digital tools, or low-quality scans and photographs of paper.
- In one industrial set of 217 drawings, 19 % were hand-drawn and 52 % were scanned documents.
- DXF is openly documented but maintained by one CAD vendor, and some of its objects are undocumented.

## Why drawings stay in use

- A drawing-extraction paper states that drawings, not [CAD models](../../glossary/c.md#cad-model), usually remain the contractual and quality-control reference, because tolerances and applicable standards are added there [Scheibel et al. 2021](../../sources/d/dimension-requirements-drawings-qc_scheibel_2021.md).
  - It cites an estimate of 250 million drawings made a year (Henderson 2014), as the paper reports it.
- A NIST report notes that 2D drawings still dominate as contract documents [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md); survey and interview evidence is on [Model-based definition: concept and evidence](mbd-concept-and-adoption.md).
- [First article](../../glossary/f.md#first-article) practice numbers each characteristic on the drawing with a balloon; see [ballooned drawing](../../glossary/b.md#ballooned-drawing) and [First article records and reports](../first-article-inspection/fai-records-and-reports.md).

## Drawing practice standards

- The ISO 128 series sets the general principles of representation [ISO 128](../../sources/i/iso-128-series_iso_2022.md):
  - part 1 (2020): general rules for technical drawings, 2D and 3D, manual or computer-made, across mechanical engineering, construction, architecture and shipbuilding;
  - part 2 (2022): line types and their configurations, leader and reference lines;
  - part 3 (2022): views, sections and cuts in orthographic projection, pointing to ISO 16792 for views and sections of 3D models;
  - part 1 reads "technical drawing" as the whole documentation package that specifies the product; the parts were consolidated in 2020–2022 from older ones.
- ISO 129-1:2018 with its 2020 amendment sets rules for presenting dimensions and tolerances on any kind of drawing [ISO 129-1:2018](../../sources/i/iso-129-1_iso_2018.md):
  - it does not cover the meaning of dimensional tolerances, which ISO 14405-1 does;
  - it describes only the nominal model on the drawing, not tolerancing of the non-ideal [skin model](../../glossary/s.md#skin-model), which the GPS standards cover;
  - it notes that, per ISO 14405, a tolerance indication is unambiguous for the linear or angular size of a [feature of size](../../glossary/f.md#feature-of-size) and ambiguous otherwise;
  - it introduces terms such as property indicator, surface indicator, specific note and textual instruction.
- ASME Y14.100-2017 gives the US requirements for engineering drawings and associated lists, with Y14.24, Y14.34 and Y14.35 [ASME Y14.100-2017](../../sources/a/asme-y14-100_asme_2017.md); more on [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md).
- The meaning of the tolerances a drawing shows is on [Tolerancing: GD&T and GPS](../tolerancing-gdt-gps/README.md), including old editions on [Legacy editions on old drawings](../tolerancing-gdt-gps/legacy-tolerancing-editions.md).
- The record holds all three standards from catalogue pages only.

## Forms in which drawings arrive

- One paper lists the forms drawings come in: raster images (TIFF, PNG, JPEG), CAD formats (DXF, DWG, IGES, STEP) and vector formats (PDF, SVG) [Scheibel et al. 2021](../../sources/d/dimension-requirements-drawings-qc_scheibel_2021.md).
- Another classes drawing inputs by condition [Villena Toro et al. 2023](../../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md):
  - vector drawings (PDF, DXF, SVG), whose text and lines can be read without [optical character recognition](../../glossary/o.md#optical-character-recognition) and linked heuristically to a CAD model;
  - high-quality raster drawings from digital tools;
  - low-quality raster scans or photographs of old paper drawings, with possible loss of content.
- A study of legacy parts states that their drawings are often exchanged as raster images or raster PDFs, unlike current CAD-exported vector drawings [Maupou et al. 2024](../../sources/r/raster-drawing-digitisation-legacy-parts_maupou_2024.md).
  - Its industrial set of 217 drawings was 81 % CAD-produced and 19 % hand-drawn, and 52 % were scanned documents.
- A paper on scanned drawings lists their difficulties: thin lines of many lengths, line crossings, background noise, a wide brightness range, hand lettering, repeated copies and blueprints [Molchanova 2015](../../sources/a/adaptive-binarisation-technical-drawings_molchanova_2015.md).
  - It recommends scanning drawings in colour or greyscale rather than black and white.
- The research found no public data set of scanned mechanical drawings; a review notes that no well-defined public data set existed for complex drawings [Moreno-García et al. 2019](../../sources/d/digitisation-complex-engineering-drawings_morenogarcia_2019.md).

## Vector formats

- [DXF](../../glossary/d.md#dxf) is a plain-text sequence of group codes and values in sections (header, classes, tables, blocks, entities, objects, thumbnail) [Library of Congress 2026a](../../sources/d/dxf-format-description_loc_2024.md):
  - it carries mainly 2D drawings and limited 3D, with more than 60 object types, layers, blocks and viewports;
  - its specification is maintained by one CAD vendor and published since 1982; the Library of Congress calls it proprietary but openly documented;
  - some object types are undocumented or partly documented; descriptive [metadata](../../glossary/m.md#metadata) is minimal; conversion from the vendor's native drawing format may lose data;
  - the vendor's own reference is commercial documentation and was not used.
- A preservation report states that DXF has no defined conformance levels, so tools support it partly, and that its specifications were insufficient for full implementation from release 13 on [Ball 2013](../../sources/p/preserving-cad_ball_2013.md).
- 2D PDF drawings and the engineering profile PDF/E-1 are on [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md).
- IGES drafting entities hold dimensions as graphics placed near the geometry, not as semantic tolerances [Nagel et al. 1980](../../sources/i/iges-v1_nagel_1980.md).
- SVG and other vector drawing formats have no entry in the record.

## What a drawing carries

- A parsing study sorts the characteristic-bearing content of a drawing into nine classes: GD&T frames, [general tolerances](../../glossary/g.md#general-tolerance), dimensions, materials, notes, radii, surface [roughness](../../glossary/r.md#roughness), threads and title blocks [Khan et al. 2025](../../sources/p/parsing-engineering-drawings-donut_khan_2025.md).
- A drawing reader for quality control separates the [title block](../../glossary/t.md#title-block) and tables, the [feature control frames](../../glossary/t.md#tolerance-indicator), and the views with their dimensions [Villena Toro et al. 2023](../../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md).
  - It must also tell assembly drawings from production drawings and ignore reference information.
- Drawing references to standards (for example the general-tolerance standard) sit in the title block and notes [Scheibel et al. 2021](../../sources/d/dimension-requirements-drawings-qc_scheibel_2021.md).
- How these are read automatically is on [Extracting requirements from drawings](drawing-requirement-extraction.md); how the result becomes a characteristic list is on [Characteristic lists and DMIS](characteristic-lists-and-dmis.md).

## Gaps and open questions

- No source in the record covers ballooned drawings as a machine input; the first-article forms are on [First article records and reports](../first-article-inspection/fai-records-and-reports.md).
- Ambiguities met when turning drawings into CAD models were classified in a 2024 paper that was not read (bot wall) [Company et al. 2024](../../sources/d/drawing-ambiguities-reverse-engineering_company_2024.md).
- How surface-texture indications on drawings are read as input; the indications themselves are on [Surface texture indications](../tolerancing-gdt-gps/surface-texture-indications.md).

## See also

- [Extracting requirements from drawings](drawing-requirement-extraction.md) — methods that read dimensions and tolerances from drawings.
- [Model-based definition: concept and evidence](mbd-concept-and-adoption.md) — why drawings persist beside models.
- [General tolerances](../tolerancing-gdt-gps/general-tolerances.md) — the tables a title-block note refers to.
- [First article records and reports](../first-article-inspection/fai-records-and-reports.md) — characteristic numbering on drawings.

## Sources

- [ASME Y14.100-2017](../../sources/a/asme-y14-100_asme_2017.md) — ASME Y14.100-2017 — Engineering Product Definition and Related Documentation Practices
- [Ball 2013](../../sources/p/preserving-cad_ball_2013.md) — Preserving Computer-Aided Design (CAD)
- [Company et al. 2024](../../sources/d/drawing-ambiguities-reverse-engineering_company_2024.md) — A strategy to classify and resolve ambiguities when reverse engineering drawings to CAD models
- [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md) — End-to-end Demonstration of the Quality Information Framework (QIF) Standard at the International Manufacturing Technology Show (IMTS) 2014
- [ISO 128](../../sources/i/iso-128-series_iso_2022.md) — ISO 128 — series, Technical product documentation (TPD) — General principles of representation: Part 1:2020 Introduction and fundamental requirements; Part 2:2022 Basic …
- [ISO 129-1:2018](../../sources/i/iso-129-1_iso_2018.md) — ISO 129-1:2018 — Technical product documentation (TPD) — Presentation of dimensions and tolerances — Part 1: General principles, with Amd 1:2020
- [Khan et al. 2025](../../sources/p/parsing-engineering-drawings-donut_khan_2025.md) — Automated Parsing of Engineering Drawings for Structured Information Extraction Using a Fine-tuned Document Understanding Transformer
- [Library of Congress 2026a](../../sources/d/dxf-format-description_loc_2024.md) — DXF (AutoCAD Drawing Interchange Format), ASCII family
- [Maupou et al. 2024](../../sources/r/raster-drawing-digitisation-legacy-parts_maupou_2024.md) — Automatic raster engineering drawing digitisation for legacy parts towards advanced manufacturing
- [Molchanova 2015](../../sources/a/adaptive-binarisation-technical-drawings_molchanova_2015.md) — Адаптивный пороговый метод бинаризации растровых изображений технических чертежей
- [Moreno-García et al. 2019](../../sources/d/digitisation-complex-engineering-drawings_morenogarcia_2019.md) — New trends on digitisation of complex engineering drawings
- [Nagel et al. 1980](../../sources/i/iges-v1_nagel_1980.md) — Initial Graphics Exchange Specification IGES Version 1.0
- [Scheibel et al. 2021](../../sources/d/dimension-requirements-drawings-qc_scheibel_2021.md) — Extraction of dimension requirements from engineering drawings for supporting quality control in production processes
- [Villena Toro et al. 2023](../../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md) — Optical character recognition on engineering drawings to achieve automation in production quality control

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L2 "2D drawings (vector and raster)"; "Drawing practice, vector drawings and extraction"; L3 coverage gaps
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (2D drawings, gaps)
- [AREAS.md](../../../AREAS.md) — scope additions for P0-03 (drawing-practice standards and vector formats)

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Extracting requirements from drawings](drawing-requirement-extraction.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: T](../../glossary/t.md)
- [Glossary: V](../../glossary/v.md)
- [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md)
- [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
<!-- referenced-by:end -->
