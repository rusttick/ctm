[Home](../README.md) › [About](README.md) › Reading the research record

# Reading the research record

Every page of this wiki is built from files of the research record, and every citation leads to a source page generated from one entry in it.
This page explains how the record is laid out, how to read a source entry and a provenance log line, and what it means when a source is marked "not read".

## In brief

- The record is plain markdown: a few root files, one folder per research area or track, two overviews and two access lists.
- Each area folder has a sources file (one entry per source), a digest (topics, gaps, [saturation](../glossary/s.md#saturation), terminology) and a permanent provenance log.
- Entries follow fixed templates for papers, standards and software; every field is in the researchers' own words.
- A source marked paywalled, registration-walled or bot-walled was recorded by citation and not read.
- Summary layers run from the single entry, through topic digests and area overviews, to the two phase overviews.

## Layout

| place | what it holds |
|-------|---------------|
| `PROJECT.md` | the project requirements |
| `RESEARCH_GUIDELINES.md` | the research rules |
| `AREAS.md` | the areas and tracks, data levels, stage map, status and saturation |
| `STATUS.md` | phase status, run plan, batch results, session log, open items |
| `PAYWALLED.md`, `MANUAL_DOWNLOADS.md` | the two [access lists](../glossary/a.md#access-list) |
| `areas/<id>/` | one folder per area or track |
| `overviews/P0.md`, `overviews/T12.md` | the Phase 0 overview and the synthesis |
| `wiki/`, `scripts/wiki.py` | this wiki and the script that builds and checks it |

Downloads, extracted text, cloned repositories and data sets were kept in folders that are not part of the repository; they are deleted when research ends.
Paths in entries that begin with `library/` or `clones/` point there.

### An area folder

- `sources.md`: one entry per source, under a heading that is its key (short title, first author, year).
- `digest.md`: the area overview at the top (topics, coverage, gaps, open questions, saturation, terminology), then topic digests that group the sources.
- `log.md`: the [provenance log](../glossary/p.md#provenance-log), kept permanently as the [audit trail](../glossary/a.md#audit-trail).
- `excluded.md`: the exclusion log, temporary; it is deleted when research ends and nothing from it is used anywhere.

## Reading a source entry

A literature entry has these fields; a field is left out when it does not apply, and "unknown" means it applies but is not known.

- `cite`: the full citation, with DOI where there is one. `title-orig` and `lang` give the original title and language.
- `type`, `tier` and `copyright`: the kind of source, its [quality tier](../glossary/q.md#quality-tier) and its [access category](../glossary/a.md#access-category).
- `read-copy`: which copy was read (publisher version, author manuscript, preprint, thesis repository).
- `found`: date, service and query or citation step.
- `areas`, `stages`, `data-levels`: where the source belongs in the record.
- `summary`, `concepts`, `inputs/outputs`, `materials/conditions`: what the source does, in own words.
- `reported-results` and `stated-limitations`: numbers and limits as the authors state them, attributed and not checked.
- `training-data`, `implementations-mentioned`, `follow-up`: for learned methods, code named in the source, and leads to chase.

A standard entry gives the citation with edition and status, a scope from the public abstract or preview, what it governs, related and national equivalents, where the information came from and the price seen.
A software entry gives the project and repository, the licence by [SPDX identifier](../glossary/s.md#spdx-identifier) with the licence-file path and extra terms, the version checked, platforms, dependencies, packaging, reproducibility notes, formats, algorithms and stated constraints.
The wiki's source and tool pages show these fields as recorded.

## Reading a provenance log

- One line per event, appended in time order: date, agent, service, query or citation step or URL, number of hits, and the action with the keys concerned.
- Actions are: included, excluded, supplanted by a better source, blocked (paywall, registration, bot wall, rate limit, refusal), no new items, duplicate, and correction.
- The log is append-only: an earlier line is never edited; a correction line refers back to it.
- Each session's block starts with a line naming the pass and the agent.
- Excluded items appear in the log by identifier and reason code only.

## What "not read" means

- Paywalled, registration-walled and bot-walled sources were not read by the agents. They are recorded by citation and listed in the access lists for a person to fetch or buy.
- Most standards are paywalled; for them the record holds what public abstracts, previews, catalogue records and secondary papers say, and the entry says which.
- Some entries are abstract-only or metadata-only; their summaries say so.
- "As stated" marks a number or limit reported by the source and not checked by the research.
- A gap that reads "walled only" means the source that would close it exists but was not read; see [Gaps and open questions](../threads/gaps-and-open-questions.md).

## Summary layers

| layer | where | what it does |
|-------|-------|--------------|
| L1 | `areas/<id>/sources.md` | one entry per source |
| L2 | lower part of `digest.md` | topic digests: group sources by topic and cross-reference them |
| L3 | top of `digest.md` | area overview: topics, coverage, gaps, open questions, saturation, terminology |
| L4 | `overviews/` | phase overviews written by the orchestrating session |

Every layer above L1 may group and list gaps, but may not rank or recommend.
Known cases where a digest or overview and an entry disagree are listed on [Known inconsistencies in the research record](record-inconsistencies.md).

## See also

- [How the research was done](research-method.md) — how the research was done and the meaning of its codes.
- [Coverage and saturation of the research](coverage-and-saturation.md) — the entry counts and saturation of each area.
- [Reading guide](../start/reading-guide.md) — how the wiki pages are organised.

## Sources

No source is cited on this page.

## Built from

- [RESEARCH_GUIDELINES.md](../../RESEARCH_GUIDELINES.md) — § 4.1; § 7 (files and naming); § 8 (entry templates); § 9.1 (provenance log); § 9.4; § 10 (summary layers)
- [PROJECT.md](../../PROJECT.md) — "Working rules"

<!-- referenced-by:start -->
## Referenced by

- [About this wiki and the research record](README.md)
- [Disagreements between sources, and key years](source-disagreements-and-key-years.md)
- [How the research was done](research-method.md)
- [Known inconsistencies in the research record](record-inconsistencies.md)
<!-- referenced-by:end -->
