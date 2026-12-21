# PROJECT — Open-source industrial CT metrology process

This file holds the project requirements.
Research rules live in `RESEARCH_GUIDELINES.md`.
Research areas live in `AREAS.md`.
Current state lives in `STATUS.md`.

## Goal

Form an industrial X-ray CT metrology process for First Article Inspection (FAI)[^fai].
The process must handle any object that fits in the scanner and produces data,
from any manufacturing process; all manufacturing processes have equal priority.
The deliverable is a greenfield pipeline built entirely from open source.

## Context

The intended user operates one or more industrial X-ray CT scanners.
The scanner models will not be disclosed to this project.
The data opens in Fiji (ImageJ) and shows slices and a 3D view.
For now, assume the data is a reconstructed density volume with a calibrated voxel size.
It may turn out to be projections (radiographs); this will be checked later.
Assume any data the scanner vendor can produce is available, including from calibration scans.
Calibration objects may be bought, and calibration scans may be ordered.
Part details are confidential and must never be written here.

## Scope

- FAI standards: as general as possible, covering as many industries as possible.
  Exclude only what needs third-party certification of the software.
- The project will not seek certification, licensing, or legal review of any kind.
- Materials: any inanimate engineered object a CT scanner can produce data about.
  This includes metals, plastics, ceramics, composites, glass, multi-material parts and assemblies.
  Living tissue and plant material are out of scope.
  Synchrotron sources are out of scope.
- If different material combinations need separate processes, the project must make all of them.
- Defects: the project must cover characterisation of every type of defect that can appear
  in every material combination CT can image.
  If that takes several pipelines, all of them must be made.
- GD&T: every dialect and every input source, regardless of who writes the input.
- Outputs: every FAI and measurement report format is a design input.

## Accuracy and confidence

- Extract the most accurate dimensional assessments the scanner data's resolution allows.
- Track probabilistic confidence through the entire process,
  so that every measurement carries an accurate confidence.
- Aim for traceable measurement uncertainty.
- Recognising the limits of the data provided is a core part of the process.
- Confidence must scale with the data.
  It should be near 1 for the easiest material and near 0 for something like a block of uranium (hyperbole).

## Inputs

- Process inputs: a CAD STEP file, plus CT voxel data with a calibrated voxel size.
- Which data forms the scanner can export is not yet known (raw projections, corrected projections, raw or post-processed volumes, surfaces).
  The research must support a plan for each possible data level (D0–D4 in `AREAS.md`) and for each post-processing step that would then have to be added.
- Primary outputs (user, 2026-11-11): dimensions with traceable uncertainty; comparison to the CAD model;
  void, fill and defect characterisation with uncertainty or confidence. Materials of main interest: plastics, metals, composites.
- So far no standard has been used to specify GD&T characteristics.
  The project must recommend an optimised way to input them.
- The project must precisely specify every input a fully automated analysis needs.
- The input specification must let anyone write a conversion layer for data from any industrial CT scanner.

## Software, licensing, reproducibility

- Use only open-source components.
  Anything created here inherits the licence requirements of the components it is built on.
- Any use of OSS code in locally developed code must credit its authors and respect its licence.
- Strive for version locking and repeatable builds of every component,
  so that years later any inspection can be reproduced exactly as it happened.
  Where that is impossible for some app or library, note it; it is not a blocker.
- The process must be portable and widely compatible.
  Each candidate component must list its constraints so they can be weighed during design.

## Intellectual property policy

- Work from the public domain and freely available sources, and respect intellectual property law.
- Credit every source used.
- Commercial software documentation is forbidden as a source:
  no manuals, help pages, white papers, application notes, product pages or marketing.
  The project competes with commercial offerings and must be able to make a strong case
  against claims of patent infringement or unauthorised use of IP.
- Patents are excluded completely: they are not searched, used, referenced or mentioned.
  Methods a source says are restricted are left out without being described.
- Later design phases work only from the research collected locally in this folder.
- When something is legally grey, leave it out.
- The details are in `RESEARCH_GUIDELINES.md` § IP rules.

## Phases

1. Research guidelines (`RESEARCH_GUIDELINES.md`) — written before research starts.
2. Phase 0 — domain, standards and physics research (done through batch B6; frozen 2026-11-11).
3. Focused tracks T00–T12 (`AREAS.md`), replacing the broad Phase 1 (algorithms) and Phase 2 (open-source tools) lists:
   algorithms and tools organised by processing stage (A–S) and by the data level they need (D0–D4).
4. Later: analysis, then design (out of scope for now).

The current work is research only.
No code is written.
No development strategy is discussed.
No system assumptions are baked in.
Research collects and documents; it does not draw conclusions or make decisions.
Analysis, evaluation matrices and design come after the research phase.

## Working rules

- Do not use external memory, note-taking or project-tracking applications.
  All notes, guidelines and status live in this folder as markdown that every contributor can read.
- Audience: engineers and software developers.
- Write for plain-text reading in an IDE, about 120 characters wide.
  Put one point or sentence per line.
  Keep tables small and use footnotes as needed.
  Do not spend effort auditing line width or formatting.
- Exception (user decision 2026-12-21): pages under `wiki/` are written for reading on GitHub and follow `wiki/about/writing-rules.md`.
  The wiki restates the research record by subject; the record itself (`areas/`, `overviews/`, the root files) stays as it is.
  `scripts/wiki.py` generates and checks the wiki and is kept in the repository, as an exception to the rule on helper scripts.
  Glossary entries may give a one-line general definition of common vocabulary that no source defines, marked "general definition".
- Files live in the project folder, with one subfolder per research area and others as needed
  (the layout is in `RESEARCH_GUIDELINES.md` § 7).
  `README.md` is a very terse index.
- Downloaded PDFs stay in the project folder (`library/`), not in temporary storage.
  There is no size limit.
  Downloads, extracted text and translations are temporary and will be deleted when research ends.
  Citations and the provenance logs are permanent.
- Git: the working directory is a git repository and may be used freely.
  Its history may be discarded or rebased before publication, so nothing may depend on it.
  Large and temporary files stay out of git (see `.gitignore`).
- GitHub is read-only: never write to GitHub in any way, and never act on the user's account, repositories or projects.
  `gh` is used only to clone.
  Exception (user decision 2026-12-21): commits may be pushed to this project's own repository (`origin`) and to no other.
  Anonymous reads (web pages, unauthenticated API calls, clones, release assets and large binaries) are allowed.
  The research-phase permission rules are in `.claude/settings.json`.
  The user will restore their default permissions when research ends.
- Do not use services that require an identity (account, API key, email address).
  List them in `PAYWALLED.md` so the user can decide whether to register or buy.

[^fai]: https://en.wikipedia.org/wiki/First_article_inspection
