[Home](../README.md) › [Threads](README.md) › Gaps and open questions

# Gaps and open questions

The research recorded not only what it found but also what it looked for and did not find, and what exists only behind a paywall or a block.
This page gathers those gaps in one place: the cells of the pipeline with no open code, the gaps that only walled sources would close, the follow-up searches that were never run, and how to read the two access lists that the gap lists point into.

## In brief

- Of the 80 stage and data-level combinations that can run, 11 have no open code at all; many more methods have sources but no open implementation.
- Many gaps could be closed only by sources the research could not read; each is listed, with its rank, in one of two [access lists](../glossary/a.md#access-list).
- Follow-up searches proposed by the research tracks were recorded but not run, because the research ended with the synthesis.
- The gaps themselves are split into two pages: [Gaps by processing stage](gaps-by-stage.md) for the [processing stages](../glossary/p.md#processing-stage) and [Gaps by subject](gaps-by-subject.md) for the background topics.
- A gap here means "not found in the research", not "does not exist".

## How the gaps were recorded

- Each research area and track ended its digest with a list of gaps and open questions; the overviews collected them, stated as the digests state them.
- "Walled" means the source exists but was not read: it is paywalled, behind a registration wall, blocks automated access, or its host reserves text and data mining.
- Every article in this wiki has a "Gaps and open questions" section; the pages below point to those sections.

## Where the gaps are

- [Gaps by processing stage](gaps-by-stage.md): from [projection](../glossary/p.md#projection) correction to the result record, each group linked to the stage pages.
- [Gaps by subject](gaps-by-subject.md): [first article inspection](../glossary/f.md#first-article-inspection), tolerancing, CAD inputs, formats, [uncertainty](../glossary/u.md#uncertainty), standards, physics, [reference objects](../glossary/r.md#reference-object), [defects](../glossary/d.md#defect), [reproducibility](../glossary/r.md#reproducibility) and certificates.
- Thread pages hold the gaps that run across stages: [Uncertainty from end to end](uncertainty-end-to-end.md), [Results data model and records](results-and-records.md), [Material and defect coverage](material-and-defect-coverage.md), [Tolerancing dialects and CAD inputs across the pipeline](tolerancing-and-cad-inputs.md), [Provenance, identifiers and signatures](provenance-and-identifiers.md).

## Pipeline cells with no open code

[The stage grid](../stages/README.md) marks with † the cells where no open code was found for any method.

- [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md) at [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) and [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): correction of artefacts from the volume alone.
- [stage G (scale correction)](../stages/G-scale-correction.md) at every level: code that derives a [scale factor](../glossary/s.md#scale-factor) from reference measurements.
- [stage H (interpolation and sampling)](../stages/H-interpolation.md) at [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): implicit surfaces with a variance.
- [stage M (multi-scan fusion)](../stages/M-multi-scan-fusion.md) at D2, D3 and D4: fusion of registered volumes or points; no source at D3.

## Methods with sources but no open code

- Phantom-based cone-beam [geometry calibration](../glossary/g.md#geometry-calibration); [drift](../glossary/t.md#thermal-drift) and [focal-spot](../glossary/f.md#focal-spot) estimation; [resolution](../glossary/r.md#resolution) and noise [phantom](../glossary/p.md#phantom) evaluation beyond one routine.
- Probabilistic [interpolation](../glossary/i.md#interpolation); [sub-voxel](../glossary/s.md#sub-voxel) [surface determination](../glossary/s.md#surface-determination) with per-point uncertainty; edge fitting with a [point spread function](../glossary/p.md#point-spread-function).
- Image-domain dual-energy decomposition; several mesh-extraction variants as surveyed tools.
- Registration to CAD in the projections or to a CAD-derived volume; a [datum](../glossary/d.md#datum) or reference-point-system solver; a GD&T zone evaluator on points or meshes.
- [Minimum-zone](../glossary/m.md#minimum-zone) and [one-sided fitting](../glossary/o.md#one-sided-fit); ISO 16610 profile filters; assigning points to STEP faces; [warpage](../glossary/w.md#warpage) tools; [conformity](../glossary/c.md#conformity) from voxels.
- [Probability of detection](../glossary/p.md#probability-of-detection) and defect-size uncertainty for CT; tracking single fibres; per-region reliability flags.
- Virtual-CMM and virtual-CT uncertainty; Bayesian tools for dimensional metrology.
- A QIF results writer for CT; a [DICOM](../glossary/d.md#dicom) report profile for industrial CT; converters between QIF, certificate and shell identifiers.
- Author code named in papers was not surveyed; see [Licence landscape of the open-source tools](licence-landscape.md).

## Gaps that only walled sources cover

Ranks refer to the two access lists: "paywalled" with a date names the section of the paywalled list compiled on that date; "manual" is the manual-download list.

| gap | where listed |
|-----|--------------|
| uncertainty of surface determination | paywalled (2026-11-13), rank 1 |
| Gaussian-process fusion of CT and CMM data | paywalled (2026-11-13), rank 2 |
| reference data for fitting software | paywalled (2026-11-13), rank 3 |
| CT probability of detection from experiment and simulation | paywalled (2026-11-13), rank 4; manual, rank 124 |
| uncertainty and [traceability](../glossary/t.md#traceability) of learned stages | paywalled (2026-11-13), ranks 5, 6 |
| multi-orientation fusion | paywalled (2026-11-13), rank 7; manual, ranks 121, 135 |
| minimum zone for spheres, cylinders, cones; free-form profile; ISO 16610 | paywalled (2026-11-13), ranks 9, 16 |
| 3D point spread function and MTF | paywalled (2026-11-13), rank 10 |
| scan set-up performance map | paywalled (2026-11-16), rank 1 |
| [scatter](../glossary/s.md#scatter) correction review | paywalled (2026-11-16), rank 2; manual, rank 155 |
| uncertainty in the results data model | paywalled (2026-11-16), rank 3; manual, rank 153 |
| threshold selection, sub-voxel edges, multi-material boundaries | paywalled (2026-11-16), ranks 5–7 |
| geometry [self-calibration](../glossary/s.md#self-calibration) from projections | paywalled (2026-11-16), rank 8; manual, rank 151 |
| multi-point flat fields; stripe removal | manual, ranks 143–145 |
| gradient-based and multi-material surface determination | manual, ranks 122, 123, 133 |
| per-point and simulation-based uncertainty | manual, ranks 125–127, 132 |
| areal [filtering](../glossary/f.md#filtering) of CT surfaces | manual, rank 128 |
| learned scatter and [beam-hardening correction](../glossary/b.md#beam-hardening-correction); filter effects | manual, rank 134 |
| voxel-size calibration; scale uncertainty | manual, ranks 148, 160 |
| scan planning and trajectories | manual, ranks 149, 150, 154 |
| industrial multi-material segmentation; dual energy | manual, ranks 152, 156 |
| ISO 14405 size types | manual, rank 136 |
| CT-specific GD&T; [porosity](../glossary/p.md#porosity) in fibre composites | manual, rank 142 |
| CT [interlaboratory comparison](../glossary/i.md#interlaboratory-comparison) reports | Phase 0 sections of both lists |
| CT-specific ASTM and ISO/ASTM standards | paywalled, "AI-use prohibited (human-read only)" |
| virtual-CT uncertainty code | manual, "Software behind access walls" |

## How to read the access lists

- [PAYWALLED.md](../../PAYWALLED.md) lists resources and services that need payment, registration or an identity.
  It opens with free registrations, then standards and publications by research batch, then documents whose publishers forbid AI use, documents for human reading only, and services that block automated access.
- [MANUAL_DOWNLOADS.md](../../MANUAL_DOWNLOADS.md) lists free-to-read items that blocked automated access, for a person to fetch in a browser. It is one numbered list, in sections by batch, with "check terms first" and "human-read only" subsections.
- Both rank items by benefit per cost. Benefit counts how often the research cites an item, how many areas it touches, whether it is a primary standard and whether a free alternative exists; cost is price and registration burden.
- This ranking is the only judgement the research made; it is about access, not technical merit.
- Ranks in the paywalled list restart in each section, so a pointer names the section; the manual list is numbered straight through.
- Items are not read until a person fetches or buys them; each source page shows its access status.

## Follow-up searches that were not run

- Fitting and datum code; signing and time-stamping tools; virtual-CMM and virtual-CT uncertainty code.
- The dimensional effect of surface-representation operations; two reinstated [segmentation](../glossary/s.md#segmentation) references.
- CT probability of detection; defect criticality; fill, potting, impregnation and foams.
- Material attenuation and composition data; learned correction stages.
- Reliability flags for data quality; ISO 5459 against the ASME datum fit; CT combined with tactile or optical data.
- [Language sweeps](../glossary/l.md#language-sweep) in most tracks; a dimensional-evaluation sweep once walled sources are opened by hand.
- Deferred tool leads; the two gap-fill batches of the domain research were cancelled and their topics passed to the tracks.
- See [Coverage and saturation of the research](../about/coverage-and-saturation.md) for how far each area got.

## See also

- [Gaps by processing stage](gaps-by-stage.md) and [Gaps by subject](gaps-by-subject.md) — the gaps themselves.
- [Coverage and saturation of the research](../about/coverage-and-saturation.md) — the state of each research area when it stopped.
- [How the research was done](../about/research-method.md) — the access categories and why walled sources were not read.

## Sources

No source is cited on this page.

## Built from

- [overviews/T12.md](../../overviews/T12.md) — § 5.1; § 5.3; § 5.4; § 5.5
- [overviews/P0.md](../../overviews/P0.md) — § 5.2 (blocked and paywalled items); § 5.3
- [PAYWALLED.md](../../PAYWALLED.md) — header and section structure
- [MANUAL_DOWNLOADS.md](../../MANUAL_DOWNLOADS.md) — header and section structure
- [RESEARCH_GUIDELINES.md](../../RESEARCH_GUIDELINES.md) — § 9.5, § 9.6

<!-- referenced-by:start -->
## Referenced by

- [Coverage and saturation of the research](../about/coverage-and-saturation.md)
- [Cross-cutting threads](README.md)
- [Defect type coverage](defect-type-coverage.md)
- [Gaps by processing stage](gaps-by-stage.md)
- [Gaps by subject](gaps-by-subject.md)
- [Glossary: A](../glossary/a.md)
- [Licence landscape of the open-source tools](licence-landscape.md)
- [Material and defect coverage](material-and-defect-coverage.md)
- [National standards families that parallel ISO](national-standards-families.md)
- [Overview](../start/overview.md)
- [Provenance, identifiers and signatures](provenance-and-identifiers.md)
- [Reading the research record](../about/reading-the-research-record.md)
- [Uncertainty from end to end](uncertainty-end-to-end.md)
<!-- referenced-by:end -->
