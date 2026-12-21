[Home](../README.md) › [Start here](README.md) › Overview

# Overview

This wiki presents research towards measuring manufactured parts with industrial X-ray [computed tomography](../glossary/c.md#computed-tomography) (CT) for [first article inspection](../glossary/f.md#first-article-inspection), using only open sources and [open-source software](../glossary/o.md#open-source-software).
This page explains in plain words what such a measurement involves, what the research collected, and how the wiki is organised around two ideas: [data levels](../glossary/d.md#data-level) and [processing stages](../glossary/p.md#processing-stage).

## In brief

- The project aims at a CT measurement process for [first article](../glossary/f.md#first-article) inspection that is built entirely from open-source parts.
- So far only research has been done: sources and tools were collected and described; nothing was chosen, ranked or designed.
- A CT scan takes X-ray images of a part from many angles and computes from them a 3D volume, in which the part's surface is found and measured.
- What goes in is a [CAD model](../glossary/c.md#cad-model) with its requirements and the CT data; what comes out is dimensions with [uncertainty](../glossary/u.md#uncertainty), a comparison to the CAD model, and [defects](../glossary/d.md#defect).
- The research is organised by six data levels (the form in which the scanner delivers its data) and 19 processing stages (the steps from data to result).

## What the project is for

- In a first article inspection, the first part made by a new or changed process is checked against every requirement of its design, and the results are recorded in a report.
- The goal is a process that does this with industrial X-ray CT, for any object that fits the scanner and produces data, from any manufacturing process.
- The intended user runs one or more industrial CT scanners whose models are not disclosed to the project.
  Their data open in Fiji (ImageJ) as [slices](../glossary/s.md#slice) and a 3D view.
- For now the data are assumed to be a [reconstructed volume](../glossary/r.md#reconstructed-volume) with a calibrated [voxel size](../glossary/v.md#voxel-size); they may turn out to be [projections](../glossary/p.md#projection), which is still to be checked.
- Any data the scanner maker's software can produce is assumed to be available, including scans of [calibration](../glossary/c.md#calibration) objects.

### Scope

- Materials: any inanimate engineered object, including metals, plastics, ceramics, composites, glass, multi-material parts and assemblies.
  Living tissue, plant material and [synchrotron](../glossary/s.md#synchrotron) sources are out of scope.
- Defects: every type of defect that can appear in every material combination CT can image.
- Tolerancing: every dialect of [geometric dimensioning and tolerancing](../glossary/g.md#geometric-dimensioning-and-tolerancing) (GD&T) and every input source.
- Outputs: every first-article and measurement report format counts as a design input.
- The project does not seek certification, licensing or legal review.

### Accuracy and confidence

- The aim is the most accurate dimensions that the [resolution](../glossary/r.md#resolution) of the scanner data allows.
- Every measurement should carry a confidence that is tracked through the whole process, with [traceable](../glossary/m.md#metrological-traceability) [measurement uncertainty](../glossary/m.md#measurement-uncertainty) as the aim.
- Recognising the limits of the data is part of the process.
  Confidence should scale with the data: near 1 for the easiest material, near 0 for something like a block of uranium.

## What a CT scan is

An X-ray source sends X-rays through the part onto a detector.
The part turns step by step, and at each angle the detector records one image, a projection (also called a radiograph), which shows how much the material along each ray weakened the beam.

[Reconstruction](../stages/D-reconstruction.md) computes from all the projections a 3D volume: a regular grid of [voxels](../glossary/v.md#voxel), each holding a [grey value](../glossary/g.md#grey-value) that rises with the [attenuation](../glossary/a.md#attenuation-coefficient) of the material there.
The voxel size ties the grid to real lengths.

[Surface determination](../glossary/s.md#surface-determination) then finds where the surface of the part lies between air and material, usually to a fraction of a voxel.
The surface points are [aligned](../glossary/r.md#registration) with the CAD model and measured, and the inside of the volume is searched for [pores](../glossary/p.md#pore), [voids](../glossary/v.md#void) and other [flaws](../glossary/f.md#flaw).

Physical effects such as [beam hardening](../glossary/b.md#beam-hardening) and [scatter](../glossary/s.md#scatter), noise and blur, and errors in the scanner's geometry make every step imperfect.
This is why the research tracks the uncertainty of each step, and asks what each form of data still allows.

## What goes in and what comes out

- Inputs: a CAD [STEP](../glossary/s.md#step) file with the nominal geometry and, where present, its [product and manufacturing information](../glossary/p.md#pmi) (PMI), such as tolerances.
- Inputs: the CT data with a calibrated voxel size, plus [side data](../glossary/s.md#side-data): scans of [reference objects](../glossary/r.md#reference-object), and the scan settings and logs.
- No standard has yet been used to state the GD&T [characteristics](../glossary/c.md#characteristic) of the parts; how they are to be entered is a question for the later design.
- The input specification should let anyone write a conversion layer for the data of any industrial CT scanner.
- Outputs: dimensions with traceable uncertainty; a comparison to the CAD model; characterisation of voids, fill and defects with uncertainty or confidence.
- The materials of main interest are plastics, metals and composites.

## Data levels

Which form of data the scanners can export is not yet known, so the research defines six [data levels](../data-levels/README.md) and supports each.
They run from [D0 (raw projections)](../data-levels/D0-raw-projections.md), the images straight from the detector with their calibration images and scan settings, through [D1 (corrected projections)](../data-levels/D1-corrected-projections.md), [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md) and [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md), to [D5 (results from the system software)](../data-levels/D5-system-results.md), the results computed by the scanner's own software.
Each level has lost something that the level above still holds: once only a volume is delivered, for example, the scanner geometry can no longer be recalibrated.
The level at which data enter the processing is its [entry level](../glossary/e.md#entry-level), and each entry level has its own [pipeline outline](../glossary/p.md#processing-pipeline).

## Processing stages

The research splits everything between the scanner's data and the reported result into 19 [processing stages](../stages/README.md), from [stage A (scan planning)](../stages/A-scan-planning.md) to [stage S (results data model)](../stages/S-results-data-model.md).
Three work on the projections, from [stage B (projection correction)](../stages/B-projection-correction.md) to [stage D (reconstruction)](../stages/D-reconstruction.md); the volume stages run from [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md) to [stage J (segmentation)](../stages/J-segmentation.md), with defect analysis in [stage O (defects, voids and fill)](../stages/O-defects-voids-fill.md); the surface stages run from [stage K (surface representation)](../stages/K-surface-representation.md) to [stage N (dimensional evaluation)](../stages/N-dimensional-evaluation.md).
Scan planning and the stages for data quality, uncertainty, calibration and results ([stage P (data quality and limits)](../stages/P-data-quality.md) to [stage S (results data model)](../stages/S-results-data-model.md)) run alongside all the others.
A matrix of stages against data levels records which stage can run at which level; [The processing pipeline](pipeline.md) walks through the stages in order.

## What the research did and did not do

- It collected standards, papers, theses, data sets and open-source tools from openly available sources, and described each in its own words.
- It ordered what it found by processing stage and data level, and recorded the gaps: what was not found, and what exists only behind paywalls.
- It lists options side by side. It does not rank, recommend, choose or design; analysis and design come later.
- It worked only from public, freely available sources, used no commercial software documentation, and records nothing about the inner workings of commercial products.
  For that reason the scanner makers' own formats and processing are unknown to it.
- No research track reached saturation; much of the core CT-metrology literature is behind paywalls (see [Coverage and saturation of the research](../about/coverage-and-saturation.md)).

## How big it is

| part | count |
|------|-------|
| processing stages, each with its own page | 19 |
| data levels | 6 |
| topic folders | 12 |
| cross-cutting threads | 8 |
| sources, each with its own page | 1223 |
| open-source tools, each with its own page | 79 |
| glossary entries | about a thousand |

## Where to go next

- [The processing pipeline](pipeline.md) — the 19 stages in order, with a diagram.
- [Reading guide](reading-guide.md) — how the pages are built and how to move around.
- [Data levels](../data-levels/README.md) — the six forms of scanner data and the pipeline that starts from each.
- [Processing stages](../stages/README.md) — the stage pages, with a grid of stages against data levels.
- [Topics](../topics/README.md) — background: first article inspection, tolerancing, formats, standards, physics, reference objects, defects, records.
- [Cross-cutting threads](../threads/README.md) — subjects that run across the stages, such as [uncertainty](../threads/uncertainty-end-to-end.md) and the [gaps](../threads/gaps-and-open-questions.md).

## See also

- [First article inspection](../topics/first-article-inspection/README.md) — what the inspection is and how industries run it.
- [How the research was done](../about/research-method.md) — how the sources were found and recorded.
- [Glossary](../glossary/README.md) — short definitions of every term.

## Sources

No source is cited on this page.

## Built from

- [PROJECT.md](../../PROJECT.md) — "Goal", "Context", "Scope", "Accuracy and confidence", "Inputs", "Phases"
- [AREAS.md](../../AREAS.md) — "Data levels" table; "Stage map"
- [RESEARCH_GUIDELINES.md](../../RESEARCH_GUIDELINES.md) — § 1 (purpose), § 4 (IP rules)
- [overviews/T12.md](../../overviews/T12.md) — § 1; § 3 (inputs common to all outlines); § 7 (coverage and saturation)
- [Sources](../sources/README.md) — the count of source pages, which the build generates from the record

<!-- referenced-by:start -->
## Referenced by

- [CT metrology research wiki](../README.md)
- [Glossary: C](../glossary/c.md)
- [Reading guide](reading-guide.md)
- [Start here](README.md)
- [The processing pipeline](pipeline.md)
- [Topics](../topics/README.md)
<!-- referenced-by:end -->
