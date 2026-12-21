[Home](../README.md) › [About](README.md) › Known inconsistencies in the research record

# Known inconsistencies in the research record

While the wiki was written, its writers and the Phase 0 overview noted places where the research record disagrees with itself: a digest says something its entry does not, two sources give different values, a key carries a different year from its citation.
This page and [Disagreements between sources, and key years](source-disagreements-and-key-years.md) list them by kind, one line each, with the wiki page they concern. Nothing in the record was changed: the cases are recorded here, not resolved.

## In brief

- Most cases are a digest or overview that says more than, or something other than, the source entry it cites.
- Others are disagreements between sources, listed on [Disagreements between sources, and key years](source-disagreements-and-key-years.md) with the keys whose year differs from their citation.
- A few entries and status lines were overtaken by later decisions and not updated.
- They matter when a wiki page is checked against the record files it was built from.

## A digest or overview says what its entry does not

- The synthesis lists scikit-image for interpolation kernels; its tool entry tags other stages only. [Interpolation and sampling (stage H)](../stages/H-interpolation.md)
- The synthesis credits Dewulf 2022 with penetration limits by material and voltage, [heel effect](../glossary/h.md#heel-effect) and drift; the P0-09 entry holds none of these, which are in the P0-08 digest and the Phase 0 overview only. [Material limits and measurement confidence](../topics/xray-physics-and-material-limits/material-limits-and-confidence.md)
- Zhao 2018: the digest and synthesis say a ±10 % attenuation mismatch was tolerated in simulation; the entry says 90 % and 110 % values were tested with measured data in the set-up. [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)
- The T07 digest says Cao 2019 touches dual-energy fusion; the entry is about segmentation-based multi-material [beam-hardening correction](../glossary/b.md#beam-hardening-correction). [Segmentation (stage J)](../stages/J-segmentation.md)
- The synthesis lists PCL, trimesh, libigl, MeshLab and CloudCompare as stage-K tools at D4; their entries tag stages L and N only. [Surface representation (stage K)](../stages/K-surface-representation.md)
- Malik 2008: the T04 digest places it at D4; its entry compares in the volume without meshing (D2 plus CAD). [Registration (stage L)](../stages/L-registration.md)
- Panas 2020: its entry is tagged stages I and Q at D0–D1; the synthesis lists it in the stage N, D0 cell. [Dimensional evaluation (stage N)](../stages/N-dimensional-evaluation.md)
- The synthesis gives the IEC 61191-6 void criteria as area percentages; the entry says the limit values were not visible. [Defect type coverage](../threads/defect-type-coverage.md)
- NASA-STD-6030's volumetric examples belong to a requirement checked on cross-sections, not on CT volumes. [Additive manufacturing defects](../topics/defects-by-material-and-process/additive-manufacturing-defects.md)
- Wübbeler 2022 is tagged open licence but was blocked and read from its abstract only; the synthesis cites it as a framework source without that caveat. [Simulation-based uncertainty](../stages/simulation-based-uncertainty.md)
- The P0-01 digest says Chinese HB and GJB first-article standards were not found; P0-05 holds entries for HB 9102-2008 and GJB 908. [National first article regimes](../topics/first-article-inspection/fai-national-regimes.md)
- The P0-01 digest and the Phase 0 overview give master-sample retention as "[master sample](../glossary/m.md#master-sample) + 3 years"; the entry says programme life plus three years. [Results data model and records](../threads/results-and-records.md)
- The P0-01 digest calls layout inspection "annual", citing an automotive FAQ whose entry has no such word. [Production part approval and initial-sample approval](../topics/first-article-inspection/production-part-approval.md)
- The P0-01 digest attributes points to NASA-STD-6030 and an aerospace guidebook that their entries do not hold. [What first article inspection is](../topics/first-article-inspection/fai-definition-and-scope.md)
- The RTK detector origin and the CTSimU image origin appear only in the P0-04 digest's open questions, not in entries. [Describing projection geometry in files](../topics/ct-data-formats/projection-geometry-conventions.md)
- The P0-05 digest attributes value, [coverage factor](../glossary/c.md#coverage-factor) and a two-digit rule to ILAC-P14; the entry does not record them, and the two-digit rule is in a Brazilian document. [Uncertainty in reports and result formats](../topics/report-formats/uncertainty-in-report-formats.md)
- The P0-05 digest attributes the [DICOM](../glossary/d.md#dicom) measurement-report content to the P0-04 DICOM entry; the T09 highdicom paper entry records it. [Formats for result records](../stages/result-record-formats.md)
- The P0-05 digest places requirements and report clauses in ECSS-Q-ST-20C annexes and in ISO 17636-2, ISO 17635 and EN 12681 that their entries do not record. [CT and NDT report clauses](../topics/report-formats/ct-and-ndt-report-clauses.md)
- The P0-12 digest names two 2026 papers (Volinsky, Melzer) that have no entry. [The digital SI: values, units and uncertainty for machines](../topics/digital-quality-infrastructure/digital-si-and-units.md)
- Blocked multi-orientation studies: the T04 digest names a 2023 CIRP-JMST study, the synthesis a 2021 Precision Engineering paper. [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)
- One track digest names a source that its own exclusion log excludes; the wiki leaves it out.

## An entry or status is stale

- The P0-10 entry for BDG P 201–P 203 says paywalled with no free text; T06 and STATUS record free texts of P 202 and P 203. [Casting defects](../topics/defects-by-material-and-process/casting-defects.md)
- The P0-04 digest still says the [DEFLATE](../glossary/d.md#deflate) specification was excluded; a later user decision and the entry include it. [Compression codecs inside CT formats](../topics/ct-data-formats/compression-codecs.md)
- The T07 digest still calls two papers (Boykov and Kolmogorov 2004, a 1995 smoothing paper) excluded; STATUS and the exclusion log mark both reinstated. [Segmentation (stage J)](../stages/J-segmentation.md)
- The T01 digest says the EUCoM spreadsheets were not fetched; T11 later recorded them as a tool entry, workbooks unopened. [Propagating uncertainty through point clouds and fitted features](../stages/point-cloud-uncertainty-propagation.md)
- Access notes in the P0-08 and P0-11 digests list services as usable that the guidelines later disallowed; several P0-08 entries were read through them. [How the research was done](research-method.md)
- The P0-12 digest header says its English [snowball](../glossary/s.md#snowballing) is the next pass, while AREAS lists the area as past its [language sweep](../glossary/l.md#language-sweep). [Coverage and saturation of the research](coverage-and-saturation.md)
- AREAS.md and the P0-11 digest header still point tools to a superseded area id; the tools are in T10 and T11. [Licence landscape of the open-source tools](../threads/licence-landscape.md)
- The ISO/IEC 17020:2026 update sits inside the entry for the 2012 edition. [Reports of laboratories and inspection bodies](../topics/report-formats/laboratory-and-inspection-body-reports.md)
- [AP203](../glossary/a.md#application-protocol) and AP214 are in the P0-03 scope but have no entries of their own. [STEP application protocols](../topics/cad-and-pmi-inputs/step-application-protocols.md)
- The entry for the Ferrucci 2018 experimental paper carries its own note to check the author list. [Scale correction (stage G)](../stages/G-scale-correction.md)

## Labelling, keys and counts

- Two different "Jiménez 2017" papers: a walled conference paper in the T02 digest and an open journal paper in T01. [Experimental uncertainty routes](../stages/experimental-uncertainty-routes.md)
- The T08 digest cites a key, rossides_2022, that no sources file holds; the T03 digest shortens two keys so that they cannot be resolved. [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)
- The Phase 0 overview uses short keys, one of which (lipman_2015) matches two entries. [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- Two phase-contrast leads ("VUT 2016", "KIT 2016") could not be identified. [Phase-contrast edge effects](../stages/phase-contrast-edge-effects.md)
- Feng and Hopp 1991 is recorded twice, in P0-02 and T05, under two keys. [Fitting geometric elements](../stages/fitting-geometric-elements.md)
- The ITK entry lists stage H under stages but not under pipeline stages. [Interpolation and sampling (stage H)](../stages/H-interpolation.md)
- The synthesis lists Tsamos 2023 under both stage E and stage F. [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)
- Stage H at D4: one section of the synthesis gives a cell, another calls H not applicable at D4. [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- Stage G: AREAS tags D2–D4; the synthesis lists options at D0 and D1. The "Works on" lines of stages G, M and P follow the synthesis. [Scale correction (stage G)](../stages/G-scale-correction.md)
- The synthesis step list for D0 refers to steps "4–14" of the D2 list, in which stage H is step 6. [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- P0-10 entry count: 93 in its digest and the Phase 0 overview, 94 in its sources file. [Coverage and saturation of the research](coverage-and-saturation.md)
- Tool cross-references: 2 in the synthesis, 3 in STATUS. [Licence landscape of the open-source tools](../threads/licence-landscape.md)
- A DAkkS FAQ answer prints its [object identifier](../glossary/o.md#object-identifier) without the leading "1.". [Accreditation in the trust chain](../topics/digital-quality-infrastructure/accreditation-in-the-trust-chain.md)
- Sato 2015 states the expansion coefficient of a low-expansion ceramic in mixed units. [Materials and stability of reference objects](../topics/reference-objects/artefact-materials-and-stability.md)
- Formatting: two Phase 0 digests lack a top title and one numbers topic 10 before topic 9; ISO 22514 "not found" in P0-05 and recorded in P0-06 come from different portals and do not conflict.

## See also

- [Disagreements between sources, and key years](source-disagreements-and-key-years.md) — the second half of the list: sources that disagree, and keys whose year differs from the citation.

- [How the research was done](research-method.md) — how the record was made and checked.
- [Reading the research record](reading-the-research-record.md) — entries, digests and logs.
- [Writing rules for wiki pages](writing-rules.md) — why the wiki states what the entries say.

## Sources

No source is cited on this page.

## Built from

- [plan_readable.md](../../plan_readable.md) — § 11 (inconsistencies reported by the wiki writers, runs 2 to 23)
- [overviews/P0.md](../../overviews/P0.md) — § 7 (observations on the digests)
- [STATUS.md](../../STATUS.md) — "Open items"

<!-- referenced-by:start -->
## Referenced by

- [About this wiki and the research record](README.md)
- [Coverage and saturation of the research](coverage-and-saturation.md)
- [Disagreements between sources, and key years](source-disagreements-and-key-years.md)
- [How the research was done](research-method.md)
- [Reading the research record](reading-the-research-record.md)
<!-- referenced-by:end -->
