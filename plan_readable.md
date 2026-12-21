# Plan: make the research readable on GitHub as a linked wiki

Written 2026-12-21 from a review of the whole repository.
Nothing has been changed yet; this file is the only new file.

## 1. Outcome

- A `wiki/` folder of short, subject-named pages that link to each other, read in the browser on GitHub.
- You start on the front page, follow a reading path, and click any unfamiliar term to get its definition and its main article.
- Every page shows where you are (breadcrumb), what it relates to (see also), and what links to it (referenced by).
- Every claim still leads to its source entry, and every page states which research files it was built from.
- The existing research files stay as they are, as the research record and audit trail.

## 2. Why it is hard to read today

Findings from the review, with counts taken by script.

1. The files are organised by how the research ran, not by subject.
   The folders are 12 areas (`P0-01` … `P0-12`) and 11 tracks (`T01` … `T11`), and the digests are layered by pass:
   seed, then "snowball additions", then "language-sweep additions".
   One subject therefore appears two or three times inside one file (CT interlaboratory comparisons appear three times in `areas/P0-07/digest.md`).
2. One subject is spread over many files.
   Surface determination is in `areas/T02`, `areas/T07`, `areas/P0-07`, `areas/P0-09`, the tool tables in `areas/T10`,
   and three sections of `overviews/T12.md`.
3. There are no links.
   The reading files contain about 2,800 citations by slug (1,654 in brackets, 1,123 bare) and not one hyperlink.
   Another 230 citations use a short `author_year` key; of the 995 such keys the entries allow, 100 match more than one entry.
4. Terms are never defined in one place.
   The source entries name about 4,200 distinct concepts; the digests' terminology sections are lists of terms without definitions.
   Codes are defined in one file each and used everywhere: stages A–S, data levels D0–D5, layers L1–L4, batches B1–B6,
   access tags PW/RW/BW, NOC. `T1`–`T4` (source quality tiers) collide with `T01`–`T12` (tracks).
5. The text is dense.
   Bullets run to several hundred characters of semicolon-separated items.
   The stage × data-level tables in `overviews/T12.md` have cells of 500 characters and more, which GitHub renders badly.
6. Process notes are mixed into subject matter: pass state, saturation evidence, blocked items, access notes.
7. Source entries sit in 23 files of up to 238 KB and 1,962 lines; the two overviews are about 90 KB and 99 KB.

The content itself is sound and well keyed: 1,304 entries, each under a unique slug or tool name.
The problem is presentation, so the plan adds a reading layer and does not redo any research.

## 3. Proposed structure

### 3.1 Two layers

- Reading layer: `wiki/`, new, organised by subject, written for GitHub.
- Research record: everything that exists now (`areas/`, `overviews/`, `AREAS.md`, `STATUS.md`, the access lists), left in place and unchanged.
  The logs stay append-only, and slugs stay the permanent source ids.

Each wiki page ends with a "Built from" line that links to the record sections it came from.
After the wiki is accepted, reading and any new writing happen in the wiki; the record is frozen.

### 3.2 Layout

```
README.md              front page: what this is, where to start, map of the wiki
wiki/
  start/               read first: overview.md, pipeline.md, reading-guide.md
  stages/              19 pages, one per processing stage A–S
  data-levels/         6 pages, D0–D5, each with the pipeline outline for data entering at that level
  topics/              12 subject folders (table below), about 100 topic pages
  threads/             cross-cutting pages: uncertainty end to end, results and records, material and defect coverage,
                       tolerancing inputs, licences, gaps and open questions
  glossary/            a.md … z.md: short definitions, original-language terms, link to the main article
  software/            one page per open-source tool (about 80), plus a table by stage, data level and licence
  sources/             one page per source (about 1,220), in folders a/ … z/
  standards.md         every standard by body and number
  index.md             A–Z list of all articles
  about/               how the research was done, its rules, and how to read the record
scripts/wiki.py        generator and link checker (Python standard library only)
```

Each folder's `README.md` is its hub page; GitHub shows it automatically when you open the folder.
File names are plain words (`stages/I-surface-determination.md`), so GitHub's file finder (press `t`) works as a page search.
Sources are split by first letter because GitHub lists at most 1,000 files per folder.

The 12 subject folders replace the opaque area ids:

| folder under `wiki/topics/` | built from |
|-----------------------------|------------|
| `first-article-inspection/` | P0-01 |
| `tolerancing-gdt-gps/` | P0-02 |
| `cad-and-pmi-inputs/` | P0-03 |
| `ct-data-formats/` | P0-04 |
| `report-formats/` | P0-05 |
| `uncertainty-and-conformity/` | P0-06 |
| `ct-standards-and-verification/` | P0-07 |
| `xray-physics-and-material-limits/` | P0-08 |
| `reference-objects/` | P0-09 |
| `defects-by-material-and-process/` | P0-10 |
| `reproducibility-and-archival/` | P0-11 |
| `digital-quality-infrastructure/` | P0-12 |

The tracks T01–T11 do not get folders: their content goes into the stage pages (T01–T09) and the software pages (T10, T11).
`overviews/T12.md` and `overviews/P0.md` become the data-level pages, the threads and the hubs.

### 3.3 Page types

| type | count | made by |
|------|-------|---------|
| stage | 19 | written from track digests and T12 |
| data level | 6 | written from T12 § 3 and `AREAS.md` |
| topic | about 100 | written from the P0 digests, with their topic sections merged by subject |
| thread | about 8 | written from T12 § 4–6 and P0 § 3, § 5 |
| glossary entry | 400–600 | written alongside the articles, then consolidated |
| software | about 80 | generated from T10 and T11 entries |
| source | about 1,220 | generated from `areas/*/sources.md` |
| index, standards, hubs | about 20 | generated |

### 3.4 Page template

Every written page has the same parts in the same order.
A sketch (wording illustrative, links shortened):

```markdown
[Home](../../README.md) › [Stages](README.md) › I — Surface determination

# Surface determination (stage I)

Surface determination finds where material ends and air, or another material, begins in a CT volume.
Every dimension measured later depends on where this surface is placed.

Previous: [H Interpolation](H-interpolation.md) · Next: [J Segmentation](J-segmentation.md) ·
Works on: [D2](../data-levels/D2-reconstructed-volume.md), [D3](../data-levels/D3-post-processed-volume.md)

## In brief
- The simplest method, the [ISO50 threshold](../glossary/i.md#iso50-threshold), uses one grey value for the whole part.
- One study reports an offset of up to about 18.5 µm on diameters with it ([Krämer 2016](../sources/m/…kraemer_2016.md)).

## Method families        one short subsection per family, each term linked on first use
## Open-source tools      links to software pages, with licence
## Gaps and open questions
## See also
## Sources                cited source pages, by readable label
## Built from             areas/T02/digest.md § 1–3; overviews/T12.md § 2.3, § 3.3 step 7
## Referenced by          generated list of pages that link here
```

A source page shows the full title, the citation with a clickable DOI or URL, a one-line facts row
(type, quality tier in words, access, stages, data levels), the notes from the entry, and "Referenced by".
Local `library/` paths are dropped from source pages, because `library/` is not in git.

### 3.5 Linking rules

- Every citation is a link to a source page, labelled in readable form (`Krämer 2016`, `ISO/DIS 10360-11`), never a bare slug.
- The first use of a glossary term in each section links to its glossary entry.
- Every stage letter and data level is written with its name and linked: "stage I (surface determination)".
- Area, track, batch and layer codes appear only in "Built from" lines and in `wiki/about/`.
- Terms with several meanings get a glossary entry that lists each sense and links onward.
  `overviews/P0.md` § 6.2 already lists 20 of these (filtering, resolution, calibration, traceability, and others).
- Links are relative paths, which GitHub resolves in the file view; `[[wiki links]]` are not used because GitHub does not render them in a repository.

### 3.6 Writing rules

- A two-sentence lead in plain words opens every page.
- One idea per bullet; a bullet stays under about 200 characters.
- A page stays under about 1,500 words; a longer subject is split into sub-pages.
- Table cells stay short; the big stage × data-level matrix becomes a compact grid of links, with the detail on the stage pages.
- The research rules still hold: describe, attribute numbers to their source, do not rank or recommend.
- The IP rules still hold: own words only, nothing from `excluded.md`, and the excluded classes of material stay unmentioned.
- Content comes from the local corpus only; no web access is needed or used.

### 3.7 How you would read it

1. Start at `README.md`, then `wiki/start/overview.md` (the project and the measurement chain on one page).
2. Follow `wiki/start/pipeline.md` through the stages in order (each stage page links to the previous and the next),
   or pick a subject hub under `wiki/topics/`.
3. Click an unfamiliar term: the glossary gives two lines and a link to the main article; go as deep as you like.
4. Find your place again with the breadcrumb at the top of every page, the browser's back button,
   the outline button GitHub puts on every markdown file, or `wiki/index.md`.

## 4. Implementation

Runs are strictly serial, one agent at a time, with the model chosen per task as in the research phase.
The orchestrating session checks and commits after every run, so an interruption loses at most one run.

| step | work | who | size |
|------|------|-----|------|
| 0 | Record your decisions (§ 6); amend the working rules (§ 5) | orchestrator | small |
| 1 | `scripts/wiki.py`: parse all entries, resolve short keys, generate source and software pages, `standards.md`, and the link checker | orchestrator | small |
| 2 | Pilot: front page, `start/` pages, stages H and I, their glossary entries; stage I also written by haiku for comparison | sonnet, 1 run; haiku, 1 run | small |
| — | **Gate: you push and read the pilot on GitHub; the template is adjusted and the model for step 5 is chosen** | you | — |
| 3 | Skeleton: all hubs and a stub for every planned page, so every link has a target | orchestrator | small |
| 4 | Stage pages, grouped as the tracks were: B-C-D, E-F, J-K, L-M, N, O, P-Q-R, A-G-S | sonnet, 8 runs | medium |
| 5 | Topic pages, one subject folder per run | haiku or sonnet (per the pilot), 12 runs | large |
| 6 | Data-level pages, threads, gaps page, final `start/` pages | sonnet, 2 runs | medium |
| 7 | Glossary: merge duplicates, add multi-sense entries, add missing term links | haiku, 1–2 runs | medium |
| 8 | Final check, coverage table, update `README.md`, `PROJECT.md`, `RESEARCH_GUIDELINES.md` § 7, `STATUS.md` | orchestrator | small |

Notes on the steps:

- Step 1 resolves the 230 short keys by looking in the citing file's own area first; what stays ambiguous is listed for a manual decision.
  75 entries are not named in any digest or overview (43 of them in P0-02, which uses short keys); each must end up cited or listed on a hub.
- Steps 4 and 5 merge each digest's seed, snowball and language-sweep layers into one account per subject.
  This is the main rewriting risk and the only part that is not purely systematic.
  Two script checks (§ 5) catch dropped sources and altered numbers, and every run ends with a spot check of sampled claims against the source entries.
- Models: no step needs the most capable model.
  The script produces about 1,320 of the roughly 1,450 pages with no model at all.
  A stronger model is worth using only for the pilot session, because every later run copies its template and briefing.
- The original-language terminology lists move into the glossary entries and into a collapsed block on each hub.
- `PAYWALLED.md` and `MANUAL_DOWNLOADS.md` stay where they are; source pages of unread items link to them.

## 5. Checks: when it is done

`scripts/wiki.py check` must pass with:

- no broken link or anchor anywhere in `wiki/` or `README.md`;
- no orphan page: everything is reachable from the front page;
- every source page cited by at least one article or listed on a hub;
- every topic heading of every digest, and every section of the two overviews, named in at least one "Built from" line (coverage table);
- every source cited in the record sections a page was built from also cited on that page, or on a named sub-page;
- every number on a page found in those record sections or in a cited source entry;
- every glossary entry carrying a definition and a source link, or the "general" mark (§ 6, decision 1);
- no bare slug and no unexplained code left in article text.

Working-rule changes needed:

- `PROJECT.md` says to write for plain-text reading in an IDE; add that `wiki/` is written for GitHub rendering.
- `PROJECT.md` and the guidelines keep helper scripts out of the project; `scripts/wiki.py` is an exception (decision 3).
- `RESEARCH_GUIDELINES.md` § 7 and `README.md` gain the new layout.

## 6. Decisions for you

1. Terms the corpus never defines (for example "voxel").
   Recommended: a one-line definition in plain words, marked "general definition, not from the corpus", for glossary entries only and never for methods.
   The strict alternative is to leave such terms undefined, which keeps the clean-room trail pure but leaves holes for the reader.
2. Where the record lives.
   Recommended: leave `areas/`, `overviews/` and the root files where they are, because the guidelines and the overviews refer to those paths.
   The alternative is to move them under `record/` for a cleaner root, at the cost of editing frozen files.
3. Keep `scripts/wiki.py` in the repository.
   Recommended: yes, so the link check and the "Referenced by" lists can be refreshed whenever a page changes.
4. One page per source.
   Recommended: yes; it gives fast pages, clickable DOIs and "Referenced by" lists.
   The alternative is to link into the existing `sources.md` files, which works but lands the reader in pages of up to 238 KB.

## 7. Scale

- About 1,320 pages are generated by script.
- About 135 pages are written, plus 400–600 glossary entries, in about 25 serial agent runs.
- No run searches or downloads anything, so each should be shorter than a research track was.
- Rough estimate: the pilot in one session; the rest in about three days at the pace of tracks T01–T12, which ran 2026-11-11 to 2026-11-16.
  This is an estimate, not a measurement; the pilot will give a real per-page figure.

## 8. What I need from you

- Answers to the four decisions in § 6.
- A push to `origin` after the pilot and at the end; agents may not write to GitHub under the project rules.
- A read of the pilot on GitHub, with whatever you would change about the page template.

## 9. Not in this plan

- No new research, no gap passes, no analysis or design.
- No change to any `log.md`, `excluded.md` or source entry.
- No static-site generator; the same `wiki/` folder could later be served by GitHub Pages if you want search and a sidebar.

## 10. Decisions and progress

Decisions (user, 2026-12-21):

- § 6: all four as recommended (marked general definitions; record stays in place; `scripts/wiki.py` kept in the repository; one page per source).
- Models: no haiku. Written pages are delegated to opus; sonnet only for simple, verifiable tasks. Runs stay serial.
- No pilot gate: the whole wiki is built, then the orchestrator audits once and delegates repairs.
- `README.md` keeps its index form; the first bullet links to `wiki/README.md`, which is the front page.
- Commits may be pushed to `origin` (this repository only).

Changes to the plan that follow from these:

- The front page is `wiki/README.md`, not the root `README.md`.
- Writers use link shorthand (`[@key]`, `[[page]]`) that `scripts/wiki.py build` expands; the build also fills each page's "Sources" and "Referenced by".
- The coverage check works per record file: every source a record file cites must be cited by the pages built from that file.

Run list (one at a time; `[x]` done, `[>]` running, `[ ]` to do):

- [x] 1. Script, skeleton of stub pages, generated source and software pages, writing rules
- [x] 2. Stages H, I (pilot; 5 pages, 48 glossary entries; script and rules adjusted from its feedback)
- [x] 3. Stages B, C, D (6 pages, 61 glossary entries)
- [x] 4. Stages E, F (4 pages, 48 glossary entries)
- [x] 5. Stages J, K (5 pages, 49 glossary entries)
- [x] 6. Stages L, M (5 pages, 49 glossary entries)
- [x] 7. Stage N (6 pages, 55 glossary entries)
- [x] 8. Stage O (6 pages, 52 glossary entries)
- [x] 9. Stages P, Q, R (8 pages, 54 glossary entries)
- [x] 10. Stages A, G, S (5 pages, 47 glossary entries)
- [x] 11. Topic: first article inspection (13 pages, 53 glossary entries)
- [x] 12. Topic: tolerancing, GD&T and GPS (16 pages, 39 glossary entries)
- [x] 13. Topic: CAD and PMI inputs (17 pages, 52 glossary entries)
- [x] 14. Topic: CT data formats and metadata (13 pages, 52 glossary entries)
- [x] 15. Topic: report and output formats (14 pages, 42 glossary entries)
- [x] 16. Topic: measurement uncertainty and conformity (15 pages, 43 glossary entries)
- [x] 17. Topic: CT standards and performance verification (16 pages, 33 glossary entries)
- [x] 18. Topic: X-ray physics and material limits (16 pages, 39 glossary entries)
- [x] 19. Topic: reference objects and calibration artefacts (15 pages, 35 glossary entries)
- [x] 20. Topic: defects by material and process (18 pages, 57 glossary entries)
- [x] 21. Topic: reproducibility and archival (19 pages, 55 glossary entries)
- [x] 22. Topic: digital quality infrastructure (15 pages, 38 glossary entries)
- [x] 23. Data-level pages, stages hub, start pages (12 pages, 10 glossary entries)
- [x] 24. Threads, gaps pages, about pages, topics hub (19 pages, 12 glossary entries); the front page was written after run 5
- [x] 25. Glossary links: done by script (1,948 first-use links added on 255 pages); consolidation moved into the repair runs
- [x] 26. Audit by the orchestrator (§ 12), then two repair runs (hub links; glossary senses and main articles)

## 11. Inconsistencies in the record reported by writers

Collected for the audit and for the "about" pages; nothing in the record is changed.

- Run 2 (stages H, I):
  - scikit-image: `overviews/T12.md` § 2.2 row H and § 3.3 step 6 list it for interpolation kernels; its entry in `areas/T10/sources.md` tags stages F, I, J, K, O only.
  - ITK entry: `stages` includes H, `pipeline-stages` does not.
  - Two different "Jiménez 2017" papers: a walled Procedia Manufacturing paper named in `areas/T02/digest.md`, and an open Sensors paper that is a T01 entry.
  - Stage H at D4: `overviews/T12.md` § 2.2 gives a D4 cell for H; § 3.5 lists H (grid) as not applicable at D4.
  - `areas/T02/digest.md`: the Phase 0 leads "VUT 2016" and "KIT 2016" could not be identified.
- Run 3 (stages B, C, D):
  - `areas/T08/digest.md` cites "rossides_2022" as a P0-08 cross-reference, but no `sources.md` holds that key.
  - The karimi_2022 entry defines magnification as source-to-centre over source-to-detector (0.7857), the inverse of the usual ratio.
  - The elbakri_2002 entry describes the penalised weighted least-squares variant as "for pre-log data".
  - `areas/T08/digest.md` names Lesaint 2017 although it is excluded; the wiki leaves it out.
  - Wedekind: key says 2022, citation says 2023. de Oliveira 2014: abstract only.
- Run 4 (stages E, F):
  - `areas/T03/digest.md` shortens two cross-area keys to "[spekpy..., xcal...]", which cannot be resolved.
  - Keys whose year differs from the citation: wedekind_2022 (2023), tilley_2017 (2016), saiga_2017 (2018), reiter_2018 (2019).
  - Zhao 2018: the overview and digest say ±10 % attenuation mismatch was tolerated "in simulation"; the entry says values scaled to 90 % and 110 % were tested and the set-up included measured data.
  - `overviews/T12.md` § 2.2 lists Tsamos 2023 under both E and F.
- Run 5 (stages J, K):
  - `areas/T07/digest.md` says Cao 2019 "touches dual-energy fusion"; its entry is about segmentation-based multi-material beam-hardening correction.
  - `areas/T07/digest.md` still calls Boykov & Kolmogorov 2004 and a 1995 smoothing paper excluded; `STATUS.md` and `areas/T07/excluded.md` mark both reinstated.
  - `overviews/T12.md` § 3.5 lists PCL, trimesh, libigl, MeshLab and CloudCompare as stage-K tools at D4; their T11 entries are tagged L and N only.
- Run 6 (stages L, M):
  - Malik 2008: `areas/T04/digest.md` topic 4 places it at D4; its entry says it compares in the volume without meshing (D2 plus CAD).
  - Kostenko 2018 entry: "for real data PWLS error cited as 2 % (simulated dual-axis) versus 9 %" mixes real and simulated.
  - Blocked multi-orientation studies: the digest names a 2023 CIRP-JMST study, `overviews/T12.md` § 5.3 a 2021 Precision Engineering paper.
- Run 7 (stage N):
  - Forbes least-squares entry: key says 1989, the citation is the 1991 revised edition. `rp-tessellated-3d-geometry_caxif_2024` is cited as Release 1.1, 2019.
  - Panas 2020: its entry is tagged stages I and Q at D0–D1; `overviews/T12.md` lists it in the stage N, D0 cell.
  - Local thickness: the T05 entry defines it as a radius; the other thickness sources use a diameter.
- Run 8 (stage O):
  - The P0-10 entry for BDG P 201/P 202/P 203 says paywalled with no free text; T06 and `STATUS.md` record free texts of P 202 and P 203.
  - `overviews/T12.md` § 4.3 gives IEC 61191-6 criteria as "(area %)"; the entry says its limit values were not visible.
- Run 9 (stages P, Q, R):
  - `overviews/T12.md` § 4.1 credits Dewulf 2022 with penetration limits by material and kV; the entry read does not contain them.
  - Wübbeler 2022: tagged as open licence but blocked for agents, abstract only; `overviews/T12.md` cites it as a framework source without that caveat.
  - EUCoM spreadsheets: `areas/T01/digest.md` says "not fetched"; T11 later recorded them as a tool entry (workbooks not opened).
  - Key year differs from citation year: Thompson (NPL MS 34) key 2022, cite 2021; Kuselman key 2020, cite 2021.
- Run 10 (stages A, G, S):
  - Stage G: the stage map in `AREAS.md` tags it D2–D4; `overviews/T12.md` lists options at D0 and D1 as well.
  - Key year differs from citation year: qif-4-0-draft (2024 vs 2023), dcc-xsd_ptb_2024 (2019), highdicom Bridge (2021 vs 2022), lab CT metadata schema (2024 vs 2025).
  - The entry for the Ferrucci 2018 experimental paper carries its own note "author list … check".
- Run 11 (first article inspection):
  - `areas/P0-01/digest.md` says Chinese HB and GJB FAI standards were not found; P0-05 records HB 9102-2008 and GJB 908 entries.
  - Master-sample retention: digest and `overviews/P0.md` § 3.8 say "master sample + 3 years"; the Astemo entry says programme life plus three years.
  - Digest says "annual" layout inspection citing the IATF FAQ; the entry has no "annual".
  - Digest attributes several points to NASA-STD-6030 and to the Lockheed guidebook that their entries do not hold.
  - Key year differs from citation: Lockheed guidebook (2024 vs 2026 edition), Wikipedia FAI entry (2026 vs 2025).
- Run 12 (tolerancing):
  - Feng & Hopp 1991 is recorded twice: in P0-02 and in T05, under two keys.
  - Earlier ISO 5458 edition: the ISO 5458 entry says 1998, humienny_2020 says 2000, humienny_2023 says 1988.
  - GOST R 53442-2015 adoption degree: its entry says "not verified"; zimina_2023 calls it a modified adoption of ISO 1101:2012.
- Run 13 (CAD and PMI inputs):
  - qif-validation-tools licence: the P0-03 schema entry says "no licence"; the T11 software entry records BSL-1.0.
  - JIS B 0060 parts 1–2: the series entry says established October 2015; kanada_2017 says published June 2015.
  - AP203 and AP214 are in the P0-03 scope but have no entries of their own.
  - `overviews/P0.md` § 2 cites the short key "lipman_2015", which matches two P0-03 entries.
- Run 14 (CT data formats):
  - `areas/P0-04/digest.md` topic 8 still says the DEFLATE RFC was excluded; the user decision of 2026-11-10 and the entry have it included.
  - Two facts appear only in the digest's open questions, not in the entries: the RTK detector origin and the CTSimU image origin.
  - Sun 2014: cited as volume 36(2); the page footers print 2013, vol. 35, no. 2.
  - Licence mismatches noted in entries: Zarr v3 (CC-BY-3.0 vs 4.0), the PMDco paper, McGuiness 2026.
- Run 15 (report formats):
  - `areas/P0-05/digest.md` attributes "y ± U, k, coverage probability, at most two significant digits" to ILAC-P14; the entry does not record it (the two-digit rule is under NIT-DICLA-021).
  - Digest attributes the DICOM TID 1500 report content to the DICOM entry of P0-04, which does not record it; the T09 Bridge entry does.
  - Digest places requirement definitions in ECSS-Q-ST-20C annexes, and report clauses in ISO 17636-2, ISO 17635 and EN 12681, that their entries do not record.
  - The ISO/IEC 17020:2026 update sits inside the 2012 entry.
- Run 16 (uncertainty and conformity): the inconsistencies found are ones the entries themselves already flag
  (GUM Amendment 1 DOI, EUROLAB TR 1/2017 example numbers, VDA 5 ratios from earlier editions, MSA thresholds from secondary sources, Stoudt 2021 copyright tag).
- Run 17 (CT standards and verification):
  - ISO 10360-11 history is worded four ways across the Obaton 2025, Balsamo 2023, Dewulf 2022 entries and the DIS preview record.
  - Micro-CT probing size error with the 50 % threshold: 9.9 µm in Moroni 2016, 9.0 µm in Moroni 2018.
  - The German length-error formula differs between Moroni 2016 (with absolute values) and Zwanenburg 2022.
  - Polish mode names are read as fan-beam versus cone-beam by Kowaluk 2015 and as stationary versus translational by Ratajczyk 2016.
  - Obaton 2025 gives older editions for ISO 15708 parts 3 and 4 and for ASTM E1814 than the entries record, and lists VDI/VDE 2630-1.4 as current.
  - Counts of CT standards differ between Xiao 2023 and Ni 2021; CT Audit size is 16 systems in Carmignato 2011, fifteen participants in Sun 2012.
- Run 18 (X-ray physics):
  - Dewulf 2022: the penetration table by voltage, and its coverage of heel effect and drift, are in `areas/P0-08/digest.md` and `overviews/P0.md` only; the entry in P0-09 holds none of it.
  - Stritt 2017 thesis: two different DOIs, one in its own entry and one in the follow-up line of the von Deschwanden 2021 entry.
  - Photonuclear share and TASMIP inherent filtration are stated differently by different entries.
  - Several P0-08 entries were read through routes that `RESEARCH_GUIDELINES.md` § 5 later disallowed (already noted in `overviews/P0.md` § 7).
- Run 19 (reference objects):
  - Ruby expansion coefficient: 5.4e-6 /K in the Heřmánek 2017 thesis, 8.7–9.1e-6 /K in the Horvatić Novak 2018 thesis.
  - APMP.L-K6 transit humidity: the digest gives "30–90 %RH"; the Takatsuji entry gives "< 30 % to > 90 %".
  - Sato 2015: the expansion coefficient of the low-expansion ceramic is stated with mixed units.
- Run 20 (defects by material and process):
  - Entry count: the digest and `overviews/P0.md` say 93 entries; `areas/P0-10/sources.md` holds 94.
  - Rule matter for the user: the P0-10 entries for ISO/ASTM TR 52905, TR 52906 and 52900 record preview contents, the ASTM casting-radiograph entry gives
    categories from catalogue snippets, and the IPC entry states general facts about classes, although `RESEARCH_GUIDELINES.md` § 4.4 limits these publishers
    to designation, title and edition. The written wiki pages use none of it; the generated source pages mirror the entries as they are.
  - Polish casting scheme: 64 defects in 5 groups (Jakubec 2015) against four upper groups (Sika 2020).
  - NASA-STD-6030 volumetric examples belong to a requirement checked on cross-sections, not on CT volumes.
- Run 21 (reproducibility and archival):
  - Copyright tags flagged: Vila 2024 and Gundersen 2023 carry both a CC licence and a personal-copy notice; Fourné 2023 is all rights reserved on one host and CC-BY on another.
  - ISO 14641 entry says the French counterpart was not checked; the NF Z42-013 entry records ISO 14641 as its counterpart.
  - `AREAS.md` and the P0-11 digest header still point tools to "P2-12"; the tools are in T10 and T11.
- Run 22 (digital quality infrastructure):
  - DCC schema version: the P0-05 entry says 3.3.0; the T11 record of the same repository says the version attribute is "1.0".
  - A DAkkS FAQ prints its object identifier with the leading "1." missing in one answer.
  - The digest names two 2026 papers (Volinsky, Melzer) that have no entry.
- Run 23 (data levels, start pages):
  - `overviews/T12.md` § 3.1 step 10 says "H to S as in § 3.3 steps 4–14"; in § 3.3 stage H is step 6.
  - "Works on" lines of the stage pages P, G and M differ from the stage map in `AREAS.md` because they follow `overviews/T12.md`.
  - Tool cross-references: `overviews/T12.md` § 6.1 says 2, `STATUS.md` says 3.

## 12. Audit (orchestrator, 2026-12-21)

Checked:

- `scripts/wiki.py check`: 0 errors, 0 warnings, no stubs; all 1,303 source and software entries cited by a written page;
  every source cited in a digest or overview is cited by the pages built from it.
- Measured values: all 268 bullets that state a value with a unit and cite one source have that value in the cited entry.
- Exclusions: none of the 48 DOIs or 75 URLs in the exclusion logs appears in a written page; names checked by hand.
- Structure: every article has its required sections; every stage page has the data-level, tools and gaps sections; no lead is over-long.
- Reading samples of stage, topic and start pages.

Fixed directly:

- 82 citation labels that read badly (fallback labels, labels in non-Latin script); default labels already written into pages updated to match.
- First uses of glossary terms on pages written before those entries existed: 1,948 links added by script.
- Small wording and link fixes on the overview, the about hub and the data-levels hub.

Delegated as repair runs:

- R1. Links that still point to a topic hub where a specific page now exists (182 link sites; 68 of them on stage pages), and "See also" entries
  from stage pages to specific topic pages.
- R2. Glossary: entries for the terms with several meanings listed in `overviews/P0.md` § 6.2 (16 of 20 still missing or single-sense);
  25 entries without a main article; 56 whose main article is a hub; 10 entries no page links to.

For the user to decide (nothing done):

- A few record entries for ASTM, IPC and joint ISO/ASTM standards hold more than designation, title and edition (see § 11, run 20).
  The generated source pages mirror them.

Repair results (2026-12-21):

- R1: 93 of the 182 hub links now point to a specific page; "See also" on stage pages and sub-pages gained 160 links to specific topic pages.
  Verified by diff: outside "See also", only link targets and link text changed.
- R2: entries that set the senses apart now exist for all twenty terms of `overviews/P0.md` § 6.2 (12 new entries, 8 extended);
  19 main-article lines added, 44 hub main articles replaced by specific pages, 41 others re-targeted.
- After R2 the script linked first uses of the new entries (472 links on 215 pages).
- Final state: `scripts/wiki.py check` reports 0 errors and 0 warnings.

To refresh the wiki after any edit: `python3 scripts/wiki.py build`, then `python3 scripts/wiki.py check`.
