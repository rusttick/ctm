[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Validating translations and archiving CAD

# Validating translations and archiving CAD

Every time a model is translated, archived or opened in a new CAD release, its geometry and annotations can change without anyone noticing.
Exchange files can carry check values that let the receiver confirm nothing changed, and aerospace archiving standards build on them for definitions kept for decades.

## In brief

- [Validation properties](../../glossary/v.md#validation-property) are values such as volume, surface area and centroid, written into a STEP file so a receiver can recompute and compare them.
- A cloud of sample points on each face (COPS) lets the receiver check that every translated face stays within an accepted deviation.
- [Tessellated geometry](../../glossary/t.md#tessellated-geometry) and PMI have their own validation properties.
- When the 3D model is the authority, its geometry can deform in translation, archiving or CAD upgrade; a Japanese paper reports that the US aviation regulator asks industry to define a check against this.
- [LOTAR](../../glossary/l.md#lotar) (EN 9300) is the aerospace series for long-term archiving and retrieval of CAD and PMI, typically in STEP AP242 with validation properties.
- An aerospace thesis kept exact geometry in [3D PDF](../../glossary/0-9.md#3d-pdf) with PRC, but annotations and assemblies needed other routes.
- Aerospace life cycles beyond 50 and 70 years are cited as the reason for archiving rules.

## Validation properties

- The geometric and assembly validation practice (release 4.6, 2023) defines what is written into STEP files [CAx Implementor Forum 2023a](../../sources/r/rp-geometric-validation-properties_caxif_2024.md):
  - for solids, centroid, volume and surface area; for surfaces, centroid and area; values for independent curves and points;
  - for assemblies, centroids for instance positioning, instance counts and placements;
  - the [cloud of points check](../../glossary/c.md#cloud-of-points-check) (COPS): sample points on each face, so the receiver can verify the translated face stays within an accepted deviation of the original;
  - COPS is stated as required for long-term archiving and certified STEP data delivery.
- Tessellated validation properties cover bounding box, number of facets, surface area, centre point and curve length, at part and geometry level [CAx Implementor Forum 2019](../../sources/r/rp-tessellated-3d-geometry_caxif_2024.md).
- PMI validation properties give counts and checks for semantic and graphic PMI so a receiver can verify completeness [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md).
- A NIST tool reports validation properties found in a STEP file [Lipman 2017](../../sources/s/step-file-analyzer_lipman_2017.md).
- A NIST paper on [additive manufacturing](../../glossary/a.md#additive-manufacturing) also names validation properties and archiving among the STEP features relevant there [Lipman & McFarlane 2015](../../sources/m/mbe-concepts-additive-manufacturing_lipman_2015.md).
- How much PMI the translators of 2013 kept is on [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md) [Cheney & Fischer 2015a](../../sources/p/pmi-ctc-validation-report2_cheney_2015.md).

## When the authority model changes

- A Japanese paper states that when the 3D model is the authority in product data management, its geometry can deform during translation, archiving and CAD-system upgrades [Fujitani et al. 2010](../../sources/m/mbd-3d-model-deformation-validation_fujitani_2010.md).
  - It reports that the US aviation regulator asks industry to define a check process, and gives examples from the USA and Japan with an analysis of causes; only the abstract was read.
- The NIST pilot validated translated models against native ones before use [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md).
- Japanese automotive work names identity-verification tools for translated data as a task [Sarakai 2020](../../sources/j/jis-b0060-dtpd-development_jama_2020.md).

## Long-term archiving and retrieval

- The EN 9300 series (LOTAR) sets requirements for archiving digital product documentation such as 3D, CAD and PDM data [EN 9300a](../../sources/e/en-9300-lotar_asd_2024.md) [EN 9300b](../../sources/l/lotar-en9300-series_asd_2026.md):
  - part 110: preserving 3D explicit geometry of single parts without loss against the originating CAD system, in an open format;
  - part 120: preserving PMI presentation and its links to the 3D shape; part 121: preserving semantic PMI representation and its links;
  - part 100 holds common concepts, including the presentation and representation definitions; parts 115 and 125 cover assemblies; parts 200 and 210 product data management;
  - part 003 sets fundamentals and refers to the OAIS reference model; part 005 covers authentication and verifying integrity during archiving and retrieval;
  - the reference-process parts follow the OAIS functions: ingest, archival storage, retrieval and removal.
- The parts are known from catalogue abstracts and free previews of two parts; NAS 9300 is the US designation.
- The [PMI Unicode string](../../glossary/p.md#pmi-unicode-string) practice was first developed at the request of the LOTAR project [CAx Implementor Forum 2023b](../../sources/r/rp-pmi-unicode-strings_caxif_2023.md).
- A preservation report on CAD [Ball 2013](../../sources/p/preserving-cad_ball_2013.md):
  - surveys exchange and viewing formats and which of them carry exact geometry, meshes and PMI; see [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md);
  - describes VDA 4958, which applies the OAIS model to industrial archives with a "requirements model" of the information needed to specify a product or prove compliance;
  - names other approaches: lightweight formats from the KIM project, the FACADE and SHAMAN projects, and [emulation](../../glossary/e.md#emulation).
- The Library of Congress lists STEP as acceptable for 2D and 3D CAD and assesses its Part 21 file for archiving; see [STEP application protocols](step-application-protocols.md) [Library of Congress 2026b](../../sources/l/loc-step-file-format-description_loc.md).
- China has a 2025 standard on filing and managing CAD records, drafted with aircraft, space and power-construction groups; it was not read [GB/T 17678-2025](../../sources/g/gb-t-17678-cad-files-archiving_sac_2025.md).
- An archive format for 3D PDF engineering documents, PDF/A-4e, is on [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md).

## Archiving annotated models in practice

- A Québec thesis collected the archiving requirements for annotated aerospace models, with product lives beyond 70 years [Kheddouci 2010](../../sources/a/archivage-maquette-annotee-pdf3d_kheddouci_2010.md):
  - it lists criteria for an archive format: open, self-describing, independent of systems, widely used;
  - it evaluated 3D PDF with PRC on 185 native models from industrial partners;
  - exact geometry was kept in direct conversion, but the display of 3D annotations degraded; converting native to STEP and then to PDF resolved it;
  - assemblies were not satisfactory, so 2D drawings were kept for assemblies in the short term.
- A related thesis names long-term storage among the seven processes that still depend on drawings, and notes aerospace life cycles beyond 50 years [Quintana 2011](../../sources/e/elimination-dessins-modification-ingenierie_quintana_2011.md).
- Archiving of measurement records and [provenance](../../glossary/p.md#provenance) is on [Archiving quality and measurement records](../reproducibility-and-archival/quality-and-measurement-record-archiving.md).

## Gaps and open questions

- Whether validation properties are present in models as suppliers deliver them; the record holds the practices, not survey data.
- The LOTAR part texts were not read beyond previews.
- Japanese work on checking model deformation and identity after translation is known from abstracts and slides only.

## See also

- [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md) — measured PMI loss in translation.
- [Checking the quality of a supplied definition](definition-quality-checking.md) — PDQ and semantic-error checks.
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — integrity of the result side.
- [Reproducibility and archival](../reproducibility-and-archival/README.md) — archiving and reproducibility in general.

## Sources

- [Ball 2013](../../sources/p/preserving-cad_ball_2013.md) — Preserving Computer-Aided Design (CAD)
- [CAx Implementor Forum 2019](../../sources/r/rp-tessellated-3d-geometry_caxif_2024.md) — Recommended Practices for 3D Tessellated Geometry
- [CAx Implementor Forum 2023a](../../sources/r/rp-geometric-validation-properties_caxif_2024.md) — Recommended Practices for Geometric and Assembly Validation Properties
- [CAx Implementor Forum 2023b](../../sources/r/rp-pmi-unicode-strings_caxif_2023.md) — Recommended Practices for PMI Unicode String Specifications
- [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md) — Recommended Practices for the Representation and Presentation of Product Manufacturing Information (PMI) (AP242)
- [Cheney & Fischer 2015a](../../sources/p/pmi-ctc-validation-report2_cheney_2015.md) — Measuring the PMI Modeling Capability in CAD Systems: Report 2 - Combined Test Case Validation
- [EN 9300a](../../sources/e/en-9300-lotar_asd_2024.md) — EN 9300 — series, Aerospace series — LOTAR — LOng Term Archiving and Retrieval of digital technical product documentation such as 3D, CAD and PDM data (ASD-STAN / CEN; …
- [EN 9300b](../../sources/l/lotar-en9300-series_asd_2026.md) — EN 9300 — series, Aerospace series — LOTAR — LOng Term Archiving and Retrieval of digital technical product documentation such as 3D, CAD and PDM data (ASD-STAN / CEN; …
- [Fujitani et al. 2010](../../sources/m/mbd-3d-model-deformation-validation_fujitani_2010.md) — 三次元図面(MBD)による設計情報の伝達・管理における3Dモデルデータ変形問題と変形・無変形の検証技術
- [GB/T 17678-2025](../../sources/g/gb-t-17678-cad-files-archiving_sac_2025.md) — GB/T 17678-2025 — CAD电子文件归档与管理规范 / Specification for filing and management of CAD electronic records
- [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md) — Testing the Digital Thread in Support of Model-Based Manufacturing and Inspection
- [Kheddouci 2010](../../sources/a/archivage-maquette-annotee-pdf3d_kheddouci_2010.md) — L'archivage à long terme de la maquette numérique 3D annotée
- [Library of Congress 2026b](../../sources/l/loc-step-file-format-description_loc.md) — STEP-file, ISO 10303-21 (format description fdd000448, last significant update 2026-07-30, draft status preliminary)
- [Lipman & McFarlane 2015](../../sources/m/mbe-concepts-additive-manufacturing_lipman_2015.md) — Exploring Model-Based Engineering Concepts for Additive Manufacturing
- [Lipman 2017](../../sources/s/step-file-analyzer_lipman_2017.md) — STEP File Analyzer Software
- [Quintana 2011](../../sources/e/elimination-dessins-modification-ingenierie_quintana_2011.md) — Vers l'élimination des dessins d'ingénierie des processus de modification d'ingénierie en aéronautique
- [Sarakai 2020](../../sources/j/jis-b0060-dtpd-development_jama_2020.md) — JIS DTPDに準じたJAMA 組立3DAモデル CAD/PDM機能ガイドラインの紹介

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L2 "Translation validation and archiving"; language-sweep notes (Japan, France/Québec); L3 terminology (validation)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (translation validation and archiving); § 3.8; § 6.2 ("Validation")

<!-- referenced-by:start -->
## Referenced by

- [Archiving quality and measurement records](../reproducibility-and-archival/quality-and-measurement-record-archiving.md)
- [Assessing file formats for archiving](../reproducibility-and-archival/archival-format-assessment.md)
- [CAD and PMI inputs](README.md)
- [Checking the quality of a supplied definition](definition-quality-checking.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: O](../../glossary/o.md)
- [Glossary: V](../../glossary/v.md)
- [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md)
- [Keeping the evidential value of archived records](../reproducibility-and-archival/evidential-value-over-time.md)
- [National practice for model-based definition](national-mbd-practice.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Reproducibility and archival](../reproducibility-and-archival/README.md)
- [STEP application protocols](step-application-protocols.md)
- [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md)
- [The OAIS reference model](../reproducibility-and-archival/oais-reference-model.md)
<!-- referenced-by:end -->
