[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Extracting requirements from drawings

# Extracting requirements from drawings

When a part is defined only by a 2D drawing, its dimensions, tolerances and notes must be turned into data before software can check them.
Research has done this since the early 1990s, from cleaning up scans to recognising feature control frames, and reports how often it succeeds.

## In brief

- From [vector drawings](../../glossary/v.md#vector-drawing), text can be read directly; from [raster drawings](../../glossary/r.md#raster-drawing) it must be found and recognised in an image first.
- The steps are cleaning up the image, finding regions, recognising text and symbols, and grouping them into dimension sets.
- One quality-control reader reports 90 % precision and recall in detection and 94 % F1 in recognition on high-quality raster images.
- A vector-PDF method reports recall of 0.82–0.93 per drawing on seven drawings.
- A transformer parser reports 97.3 % F1 on cropped annotations; a legacy-drawing pipeline found complete dimension sets in 67 % of cases.
- No method in the record links extracted dimensions to the features of a [CAD model](../../glossary/c.md#cad-model).
- Algorithm details are outside this page; it gives what the methods take in and give out, with their stated results.

## The steps

- A review of raster drawing digitisation frames the work as preprocessing, shape detection, feature extraction, recognition of symbols, text and connectors, and contextualisation by domain rules [Moreno-García et al. 2019](../../sources/d/digitisation-complex-engineering-drawings_morenogarcia_2019.md).
  - Its worked case is piping and instrumentation diagrams, not part drawings with GD&T.
  - It names data problems for learned methods: many symbol standards, few labelled data sets, text overlapping graphics, arbitrary text sizes, and tying text to the right symbol.
  - It suggests [synthetic training data](../../glossary/s.md#synthetic-training-data) and augmentation.
- A drawing reader for quality control sets five requirements [Villena Toro et al. 2023](../../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md):
  - raster and PDF input; assembly and production drawings; grouping and ignoring reference information; tolerance recognition; GD&T symbols in feature control frames.

## Preparing scanned images

- [Binarisation](../../glossary/b.md#binarisation) turns a grey or colour scan into black and white before recognition [Molchanova 2015](../../sources/a/adaptive-binarisation-technical-drawings_molchanova_2015.md).
  - One paper analyses why general-purpose methods fail on drawings and proposes an adaptive local threshold with automatic correction of the [global threshold](../../glossary/g.md#global-threshold), so that white paper and blueprint originals are both handled.
  - On 20 test fragments the author reports the best recall and F-measure among the methods compared, at a higher run time in difficult fragments.
- A legacy-drawing pipeline starts with preprocessing and detection of the views [Maupou et al. 2024](../../sources/r/raster-drawing-digitisation-legacy-parts_maupou_2024.md).

## Recognising text, dimensions and frames

- A 1994 system converted scanned mechanical drawings to CAD data with separate recognisers combined on a blackboard, working bottom-up on components and top-down on valid structures [Ota et al. 1994](../../sources/m/mechanical-drawing-recognition-blackboard_ota_1994.md).
  - The authors report it works where text touches dimension lines; only the abstract was read.
- The eDOCr reader splits a drawing into the information block, feature control frames and the views [Villena Toro et al. 2023](../../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md):
  - separate [optical character recognition](../../glossary/o.md#optical-character-recognition) pipelines read the [title block](../../glossary/t.md#title-block), the frame contents (with a second recogniser for GD&T symbols) and the dimensions (patch by patch, with a tolerance checker);
  - it outputs a table and a colour mask over the drawing for a person to check;
  - reported results: 90 % precision and recall in detection, 94 % F1 in recognition and 8 % character error rate, on high-quality raster images only;
  - recognisers were trained on synthetic samples of drawing fonts and GD&T symbols; linking dimensions to a CAD model was not done.
- A transformer-based parser first finds oriented boxes for nine annotation classes in raster drawings, then parses each crop into structured JSON without separate character recognition [Khan et al. 2025](../../sources/p/parsing-engineering-drawings-donut_khan_2025.md):
  - the classes are GD&T frames, [general tolerances](../../glossary/g.md#general-tolerance), dimensions, materials, notes, radii, surface [roughness](../../glossary/r.md#roughness), threads and title blocks;
  - data: 1,367 drawings from public sources, 1,000 of 11,469 patches labelled by hand and augmented to 6,000;
  - reported: precision 94.77 % for GD&T, recall 100 % for most classes, F1 97.3 %, hallucination rate 5.23 %;
  - the data set is in-house and not stated as released.
- A Japanese study on scanned civil-infrastructure drawings located numerals with a text-detection model and read each crop with a large multimodal model [Fukui et al. 2025](../../sources/s/scanned-drawing-digit-recognition-lmm_fukui_2025.md).
  - Per the authors, giving the model single crops with background and stray lines removed gave more stable recognition than letting it find positions itself; only the abstract was read.

## Grouping dimensions

- DigiEDraw reads digital (vector) PDF drawings [Scheibel et al. 2021](../../sources/d/dimension-requirements-drawings-qc_scheibel_2021.md):
  - it converts the PDF into positioned text elements and groups them into dimension sets (nominal and tolerances) by density-based clustering;
  - references to standards are pulled from the text by regular expressions;
  - a user interface lets measured values be entered against each extracted dimension;
  - on seven production drawings: recall 0.82–0.93 and precision 0.58–0.88 per drawing, overall recall over 88 %;
  - it works best with ISO spacing, horizontal or vertical text and standard fonts; diagonal text and overlaps degrade results.
- The legacy-drawing pipeline recognises blocks, views, dimensions and GD&T callouts, builds dimension sets from a line pool found by a [Hough transform](../../glossary/h.md#hough-transform), and classifies GD&T symbols [Maupou et al. 2024](../../sources/r/raster-drawing-digitisation-legacy-parts_maupou_2024.md).
  - On 217 industrial drawings, complete dimension sets were identified in 67 % of cases; the line pool is sensitive to differences between drawings.

## Checking drawings

- A 1991 system checked CAD-drawn mechanical drawings for dimensioning errors [Li et al. 1991](../../sources/d/drawing-dimension-check-cad-drawings_li_1991.md).
  - It splits drawing elements into local ones (chamfers, rounds, fillets, holes, arcs) and global ones, and checks the local ones for missing dimensions and wrong values or symbols; only the abstract was read.
- Checks of 3D models for missing or redundant dimensions are on [Checking the quality of a supplied definition](definition-quality-checking.md).

## Software recorded

- eDOCr is shared on GitHub and built on the open-source keras-ocr library, per its paper [Villena Toro et al. 2023](../../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md).
- DigiEDraw's extraction and interface code are on GitHub; their licence was not checked [Scheibel et al. 2021](../../sources/d/dimension-requirements-drawings-qc_scheibel_2021.md).

## Gaps and open questions

- How reliable extraction from raster drawings is on real inspection drawings, and how extracted dimensions are tied to the features of a model; no method in the record does the second step.
- The research found no public data set of scanned mechanical drawings with labels.
- A classification of ambiguities in turning drawings into CAD models was not read [Company et al. 2024](../../sources/d/drawing-ambiguities-reverse-engineering_company_2024.md).
- A review of deep learning for 2D drawings was blocked.

## See also

- [Engineering drawings as an input](engineering-drawings-as-input.md) — drawing standards, formats and what a drawing carries.
- [Characteristic lists and DMIS](characteristic-lists-and-dmis.md) — where extracted characteristics go.
- [Learned segmentation](../../stages/learned-segmentation.md) — learned methods on the CT side, with their data needs.

## Sources

- [Company et al. 2024](../../sources/d/drawing-ambiguities-reverse-engineering_company_2024.md) — A strategy to classify and resolve ambiguities when reverse engineering drawings to CAD models
- [Fukui et al. 2025](../../sources/s/scanned-drawing-digit-recognition-lmm_fukui_2025.md) — 文字領域検出および LMM によるスキャン図面の数値識別
- [Khan et al. 2025](../../sources/p/parsing-engineering-drawings-donut_khan_2025.md) — Automated Parsing of Engineering Drawings for Structured Information Extraction Using a Fine-tuned Document Understanding Transformer
- [Li et al. 1991](../../sources/d/drawing-dimension-check-cad-drawings_li_1991.md) — CAD作図された機械図面に対するコンピュータ支援寸法検図システム (第1報) 一面図の局所寸法検図について
- [Maupou et al. 2024](../../sources/r/raster-drawing-digitisation-legacy-parts_maupou_2024.md) — Automatic raster engineering drawing digitisation for legacy parts towards advanced manufacturing
- [Molchanova 2015](../../sources/a/adaptive-binarisation-technical-drawings_molchanova_2015.md) — Адаптивный пороговый метод бинаризации растровых изображений технических чертежей
- [Moreno-García et al. 2019](../../sources/d/digitisation-complex-engineering-drawings_morenogarcia_2019.md) — New trends on digitisation of complex engineering drawings
- [Ota et al. 1994](../../sources/m/mechanical-drawing-recognition-blackboard_ota_1994.md) — 機械図面自動認識システム
- [Scheibel et al. 2021](../../sources/d/dimension-requirements-drawings-qc_scheibel_2021.md) — Extraction of dimension requirements from engineering drawings for supporting quality control in production processes
- [Villena Toro et al. 2023](../../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md) — Optical character recognition on engineering drawings to achieve automation in production quality control

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L2 "2D drawings (vector and raster)"; "Drawing practice, vector drawings and extraction"; language-sweep notes (2D drawings); L3 open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (2D drawings, stated numbers, open questions)

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Characteristic lists and DMIS](characteristic-lists-and-dmis.md)
- [Checking the quality of a supplied definition](definition-quality-checking.md)
- [Digital maturity of the quality infrastructure and machine-readable standards](../digital-quality-infrastructure/digital-maturity-and-machine-readable-standards.md)
- [Engineering drawings as an input](engineering-drawings-as-input.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: O](../../glossary/o.md)
- [National practice for model-based definition](national-mbd-practice.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
<!-- referenced-by:end -->
