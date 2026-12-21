[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › JT, IGES and 3D PDF

# JT, IGES and 3D PDF

Besides STEP, a nominal part may arrive in a lightweight viewing format (JT, 3D PDF) or in an older exchange format (IGES).
These formats differ in whether they carry exact geometry and whether their annotations are data or only pictures, which sets what an inspection can take from them.

## In brief

- [JT](../../glossary/j.md#jt) (ISO 14306) is a binary format for 3D visualisation; JT files can carry semantic and graphic PMI derived from CAD.
- [IGES](../../glossary/i.md#iges) is the original neutral exchange format (1980); its dimensions are drafting graphics placed near the geometry, not semantic tolerances.
- [3D PDF](../../glossary/0-9.md#3d-pdf) embeds a 3D stream in a PDF document, either [PRC](../../glossary/p.md#prc) (exact and [tessellated geometry](../../glossary/t.md#tessellated-geometry) with PMI) or [U3D](../../glossary/u.md#u3d) (meshes, no PMI entities).
- PDF/E-1 is an engineering profile of PDF; its practical use was reported as almost none, and PDF/A-4e is described as its functional successor.
- In a NIST translation test, JT and 3D PDF kept fewer annotations semantically unchanged than STEP did.
- US defence practice calls such files "viewables" and separates them from native and neutral formats.

## Where these formats sit

- US defence practice sorts formats into native (authoring, high fidelity), [neutral](../../glossary/n.md#neutral-format) (for example STEP, IGES, STL; machine to machine) and viewable (for example 3D-intelligent PDF, JT, X3D; for people, typically fully annotated) [US Army DEVCOM Armaments Center 2024](../../sources/m/mil-std-31000-tdps-acquisition_windham_2024.md).
  - Each file is either master or [derivative](../../glossary/d.md#derivative-model), and either [authoritative](../../glossary/a.md#authoritative-data) or reference; see [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md).
- A survey of formats received by suppliers lists native CAD, STEP, 3D PDF, JT, IGES, 2D PDF and DXF [Ruemler et al. 2017](../../sources/p/promoting-mbd-complete-definition_ruemler_2016.md).
- A preservation report surveys IGES, STEP, VRML and X3D, U3D, PRC and 3D PDF, JT and the DWG and DXF family [Ball 2013](../../sources/p/preserving-cad_ball_2013.md):
  - PRC and JT can carry B-rep, meshes, levels of detail and PMI; U3D is mesh-only until NURBS in its fourth edition;
  - DXF and IGES have no defined conformance levels, so tools tend to support them partly and drop unrecognised data silently.

## JT

- The ISO 14306 series defines a binary file format for the product information needed for 3D visualisation across systems over the product life cycle [ISO 14306-1:2024](../../sources/i/iso-14306-1_iso_2024.md).
  - Part 1 (2024) gives purpose, principles, part structure and file conformance; parts 2 (2024) and 3 (2025) are published and part 4 is in development.
  - It replaced ISO 14306:2012 and :2017; vendor-published JT references are commercial documentation and were not used.
- JT files can carry semantic and graphic PMI derived from CAD, and were validated in the NIST PMI project [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md) [Lipman & Filliben 2017](../../sources/p/pmi-cad-models-verification-guide_lipman_2017.md).
- A NIST overview counts JT among the lightweight PMI viewing formats [Barnard Feeney et al. 2015](../../sources/s/step-tolerancing-portrait_feeney_2015.md).
- A report on an automated machine–inspect cell notes [White et al. 2020](../../sources/o/open-standards-flexible-manufacturing-mbe_white_2020.md):
  - JT has a PMI measurement-point entity that stores measurement locations and normals;
  - at the time, JT signalled the governing tolerancing standard (ASME Y14.5 or ISO 1101) only through general notes, so the standard had to be sent separately or parsed from notes;
  - a JT industrial application package was specified as DIN SPEC 91383 for royalty-free neutral implementation, and many JT readers used the vendor format rather than the ISO edition.

## IGES

- IGES 1.0 (1980) is a file of directory entries and parameter data for geometric, drafting and structural entities [Nagel et al. 1980](../../sources/i/iges-v1_nagel_1980.md):
  - geometric entities: points, lines, arcs, conics, splines and surfaces;
  - drafting entities: linear, angular, diameter and radius dimensions, leaders, witness lines, general notes, centrelines, drawings and views;
  - drafting entities are defined in a 2D space with a transformation into model space, so dimensions are graphics linked to geometry only by placement;
  - version 1.0 states its own limits: not a national standard, not a database structure, not complete.
- The last version, IGES 5.3 (1996), covers geometric, topological (including B-rep solids) and non-geometric data with drafting annotation [US Product Data Association / IGES/PDES… 1996](../../sources/i/iges-5-3_uspro_1996.md).
  - Its ANSI approval lapsed in 2006, no later versions followed, and in practice STEP succeeded it; IGES 5.2 was adopted by a US federal standard in 1996.
  - No lawful free copy of 5.3 was found.

## 3D PDF and its parts

- PRC (ISO 14739-1:2014) is the format for 3D product representation embedded in PDF documents: exact and tessellated geometry, structure and PMI [ISO 14739-1:2014](../../sources/i/iso-14739-1_iso_2014.md).
  - With the PDF 3D-annotation mechanism it carries 3D models and PMI for viewing; 3D PDF derivatives with PMI were validated against native CAD in the NIST project.
  - A second edition is in development; the text was not read.
- U3D (ECMA-363, fourth edition 2007) is a binary, extensible 3D format for downstream reuse and visualisation of CAD data, and the other 3D stream type embeddable in PDF [Ecma International 2007](../../sources/u/u3d-universal-3d-file-format_ecma_2007.md):
  - meshes, point sets and line sets with continuous [level of detail](../../glossary/l.md#level-of-detail), progressive streaming and compression; the fourth edition adds NURBS curves and surfaces;
  - an optional scaling factor converts file units to metres (for example 0.001 for millimetres);
  - it defines no dimensions, tolerances or other PMI entities.
- PDF 2.0 (ISO 32000-2:2020) carries 3D annotations whose streams are U3D or PRC, with views [ISO 32000-2:2020](../../sources/i/iso-32000-2_iso_2020.md).
  - It is offered at no charge through a sponsored programme, but the access route could not be checked and the text was not read.
- PDF/E-1 (ISO 24517-1:2008) is a constrained profile of PDF 1.6 for engineering documents [ISO 24517-1:2008](../../sources/i/iso-24517-1_iso_2008.md):
  - it allows 3D artwork only as U3D, plus review comments, layers, XMP [metadata](../../glossary/m.md#metadata), encryption and signatures;
  - it forbids external content, most active code and XFA forms, and requires embedded fonts and device-independent colour;
  - per the Library of Congress, a PDF 2.0-based PDF/E-2 stalled, PDF/A-4e functionally supersedes PDF/E-1, and practical use of PDF/E-1 was reported as almost none in 2018.
- PDF/A-4 (ISO 19005-4:2020) adds a conformance level for engineering documents with interactive 3D content, per search summaries [ISO 19005](../../sources/i/iso-19005-pdfa_iso_2020.md); archiving is on [Assessing file formats for archiving](../reproducibility-and-archival/archival-format-assessment.md).
- US defence [technical data packages](../../glossary/t.md#technical-data-package) from MIL-STD-31000B on include 3D-intelligent PDF viewables [US Army DEVCOM Armaments Center 2024](../../sources/m/mil-std-31000-tdps-acquisition_windham_2024.md).

## What survives in these formats

- In the NIST translation test, the share of annotations unchanged in representation was 76 % for STEP, 52 % for JT and 48 % for PDF [Cheney & Fischer 2015a](../../sources/p/pmi-ctc-validation-report2_cheney_2015.md).
  - For [saved views](../../glossary/s.md#saved-view) in presentation the order reversed: PDF 92 %, JT 58 %, STEP 18 %; details are on [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md).
- An aerospace archiving thesis found exact geometry kept in direct conversion to PDF with PRC, but 3D annotation display degraded; converting through STEP first resolved it [Kheddouci 2010](../../sources/a/archivage-maquette-annotee-pdf3d_kheddouci_2010.md).

## Gaps and open questions

- DIN SPEC 91383 and the JT standard texts were not read.
- No source in the record measures characteristic extraction from JT or 3D PDF into an inspection program.
- How a viewable that is marked as reference may be used when it is the only file a supplier receives.

## See also

- [STEP application protocols](step-application-protocols.md) — STEP, the neutral exchange route with semantic PMI.
- [Validating translations and archiving CAD](cad-translation-validation-and-archiving.md) — archiving annotated models.
- [Engineering drawings as an input](engineering-drawings-as-input.md) — 2D PDF and DXF drawings.
- [Surface representation (stage K)](../../stages/K-surface-representation.md) — mesh formats as outputs of the CT pipeline.

## Sources

- [Ball 2013](../../sources/p/preserving-cad_ball_2013.md) — Preserving Computer-Aided Design (CAD)
- [Barnard Feeney et al. 2015](../../sources/s/step-tolerancing-portrait_feeney_2015.md) — A Portrait of an ISO STEP Tolerancing Standard as an Enabler of Smart Manufacturing Systems
- [Cheney & Fischer 2015a](../../sources/p/pmi-ctc-validation-report2_cheney_2015.md) — Measuring the PMI Modeling Capability in CAD Systems: Report 2 - Combined Test Case Validation
- [Ecma International 2007](../../sources/u/u3d-universal-3d-file-format_ecma_2007.md) — ECMA-363 Universal 3D File Format
- [ISO 14306-1:2024](../../sources/i/iso-14306-1_iso_2024.md) — ISO 14306-1:2024 — Industrial automation systems and integration — JT file format specification for 3D visualization — Part 1: Overview and fundamental principles
- [ISO 14739-1:2014](../../sources/i/iso-14739-1_iso_2014.md) — ISO 14739-1:2014 — Document management — 3D use of Product Representation Compact (PRC) format — Part 1: PRC 10001
- [ISO 19005](../../sources/i/iso-19005-pdfa_iso_2020.md) — ISO 19005 — series, Document management — Electronic document file format for long-term preservation (PDF/A): Part 1
- [ISO 24517-1:2008](../../sources/i/iso-24517-1_iso_2008.md) — ISO 24517-1:2008 — Document management — Engineering document format using PDF — Part 1: Use of PDF 1.6 (PDF/E-1)
- [ISO 32000-2:2020](../../sources/i/iso-32000-2_iso_2020.md) — ISO 32000-2:2020 — Document management — Portable document format — Part 2: PDF 2.0
- [Kheddouci 2010](../../sources/a/archivage-maquette-annotee-pdf3d_kheddouci_2010.md) — L'archivage à long terme de la maquette numérique 3D annotée
- [Lipman & Filliben 2017](../../sources/p/pmi-cad-models-verification-guide_lipman_2017.md) — Guide to the NIST PMI CAD Models and CAD System PMI Modeling Capability Verification Testing Results
- [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md) — Testing Implementations of Geometric Dimensioning and Tolerancing in CAD Software
- [Nagel et al. 1980](../../sources/i/iges-v1_nagel_1980.md) — Initial Graphics Exchange Specification IGES Version 1.0
- [Ruemler et al. 2017](../../sources/p/promoting-mbd-complete-definition_ruemler_2016.md) — Promoting Model-Based Definition to Establish a Complete Product Definition
- [US Army DEVCOM Armaments Center 2024](../../sources/m/mil-std-31000-tdps-acquisition_windham_2024.md) — MIL-STD-31000 Technical Data Packages in Acquisition
- [US Product Data Association / IGES/PDES… 1996](../../sources/i/iges-5-3_uspro_1996.md) — Initial Graphics Exchange Specification IGES 5.3 (ANSI/US PRO/IPO-100-1996), 23 September 1996 (status: ANSI approval lapsed 2006; no further versions)
- [White et al. 2020](../../sources/o/open-standards-flexible-manufacturing-mbe_white_2020.md) — Open Standards for Flexible Discrete Manufacturing in the Model-Based Enterprise

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L2 "Lightweight and legacy formats"; "3D PDF stack"; L3 overview (coverage, terminology)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (lightweight and legacy formats)

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Engineering drawings as an input](engineering-drawings-as-input.md)
- [Glossary: 0-9](../../glossary/0-9.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: J](../../glossary/j.md)
- [Glossary: N](../../glossary/n.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: U](../../glossary/u.md)
- [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md)
- [STEP application protocols](step-application-protocols.md)
- [Tessellated nominals and tolerances on meshes](tessellated-nominals.md)
- [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
- [Validating translations and archiving CAD](cad-translation-validation-and-archiving.md)
<!-- referenced-by:end -->
