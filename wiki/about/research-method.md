[Home](../README.md) › [About](README.md) › How the research was done

# How the research was done

This page explains how the research behind the wiki was carried out, under which rules, and who checked what, so that a reader can judge how far to trust it.
It is also the one page that explains the codes the research used for its areas, tracks, batches, passes and layers; how the record is laid out and how to read its entries is on [Reading the research record](reading-the-research-record.md).

## In brief

- The research collected and described sources and [open-source tools](../glossary/o.md#open-source-software); it drew no conclusions, ranked nothing and designed nothing.
- It ran in two phases: domain research in twelve areas, then thirteen focused tracks organised by processing stage and data level, ending in a synthesis.
- It worked only from free, lawful sources, in its own words, and left out patents, commercial software documentation and anything with use restrictions.
- Sources behind paywalls, registration walls or blocks were recorded by citation but not read; they are listed for a person to fetch or buy.
- AI agents did the work under the user's direction, one at a time, with the model chosen per task; an orchestrating session checked each batch.
- No research area or track reached [saturation](../glossary/s.md#saturation) by its own rule.

## Phases and what each produced

1. **Planning (2026-11-08).** The project requirements and the research guidelines were written before any search, from several rounds of questions to the user.
2. **Phase 0, domain research (2026-11-08 to 2026-11-11).** Twelve areas (first article inspection, tolerancing, CAD inputs, data formats, report formats, [uncertainty](../glossary/m.md#measurement-uncertainty), CT standards, physics, [reference objects](../glossary/r.md#reference-object), [defects](../glossary/d.md#defect), reproducibility, digital quality infrastructure) ran in six batches.
   Each area went through seed, snowball and language-sweep passes. Phase 0 was frozen after the sixth batch; the planned gap-fill batches were cancelled and their topics passed to the tracks.
3. **Tracks (2026-11-11 to 2026-11-16).** The broad algorithm and tool phases first planned were replaced by focused tracks, organised around six [data levels](../glossary/d.md#data-level) and nineteen [processing stages](../glossary/p.md#processing-stage).
   One track wrapped up Phase 0 into an overview; nine tracks searched the literature for groups of stages; two surveyed open-source tools; the last wrote the synthesis.
4. **Synthesis (2026-11-16).** A stage × data-level matrix, one candidate pipeline outline for each entry level, the cross-cutting threads, a consolidated gap list, the licence landscape and the coverage table.
5. **Later.** Analysis and design are out of scope for the research; the wiki was built afterwards as a reading layer.

What the phases left behind: about 1,070 headings in the twelve Phase 0 source files (some are language sections, not entries), 221 literature entries in the stage tracks, 38 and 43 tool entries in the two tool surveys, and two overviews.
The wiki has 1,223 source pages and 79 tool pages generated from these entries.

## The rules it worked under

### Describe, do not decide

- The research gathers and documents as broadly as possible; it does not rank, recommend, decide, write code or assume a system design.
- Digests may group, cross-reference and list gaps; numbers are reported as the sources state them, with their conditions.
- The one judgement allowed was the ranking of inaccessible items by benefit per cost, which concerns access, not technical merit.

### Intellectual property

- Notes are paraphrases in the researchers' own words; long verbatim passages were not copied, and abstracts were paraphrased.
- Every source got an [access category](../glossary/a.md#access-category): public domain, open licence, free to read, paywalled, registration wall or bot wall. The last three were not read.
- Downloaded copies were for local reading only; they are not in the repository and are deleted when research ends.
- Open-source code could be read to see what it implements; its licence and any extra terms were recorded. A repository without a licence counts as not open source, and its code was not read beyond the README.

### What was excluded as a class, and why

- Patents and any method a source says is patented or restricted: left out entirely, so that the later design can show it did not draw on them.
- Commercial software documentation (manuals, help pages, white papers, application notes, marketing): the project competes with commercial products. Papers by company employees are allowed, but nothing about the inner workings of a commercial product is recorded.
- Sources whose terms go beyond copyright: personal-use stamps, text-and-data-mining or AI-use reservations, copy-protected documents. Standards from publishers that forbid AI use are recorded by designation, title and edition only.
- Unauthorised copies of paywalled texts, even when public.
- Out of scope: medical, dental, biological and synchrotron-only work, unless a method is purely mathematical and transfers.
- Excluded items were logged by identifier only, in temporary exclusion logs, so that no other agent would include them; nothing from them appears in the record or the wiki.

### Access

- No service that needs an account, key or email address was used; such services are listed for the user.
- No paywall, bot wall, rate limit or login was bypassed; `robots.txt` files and [text and data mining reservations](../glossary/t.md#text-and-data-mining-reservation) were respected, host by host.
- Legitimate free copies (author manuscripts, repositories, theses) were used where they existed.

### Quality tiers

- Each source has a [quality tier](../glossary/q.md#quality-tier): tier 1 for standards, peer-reviewed journal papers and [national metrology institute](../glossary/n.md#national-metrology-institute) reports; tier 2 for conference papers, doctoral theses, government reports and books; tier 3 for preprints, master's theses and course material; tier 4 for web pages, blogs and forums.
- Lower tiers were used to discover leads; a lower-tier entry was replaced when a higher-tier source covered the same content.

## How the searches ran

- **Seed:** reviews, surveys, standards, doctoral theses, textbooks and glossaries.
- **[Snowball](../glossary/s.md#snowballing):** backward through reference lists and forward through citing works.
- **[Language sweeps](../glossary/l.md#language-sweep):** German, Chinese, Japanese, Korean, French, Italian, Russian, Polish, Czech, Spanish, Portuguese and other languages the leads pointed to.
- **Gap fill:** topics named in sources but not yet covered (planned, not run for Phase 0).
- An area counts as saturated when the last ten distinct queries or citation steps gave under about 10 % new relevant items; see [Coverage and saturation of the research](coverage-and-saturation.md).
- Every query, citation step and download went into the area's [provenance log](../glossary/p.md#provenance-log).

## Who did the work and who checked it

- The research was carried out by AI agents under the user's direction. The user set the requirements and the rules, and decided rule questions as they arose; each decision is dated in the guidelines.
- An orchestrating session planned each batch, briefed one agent per area or track, and after each batch checked the area folders: rule violations, duplicates across areas, patent mentions, half-written downloads.
  It compiled the access lists and overviews, and corrected the record where a check found a problem, with a correction line in the log.
- Agents ran in parallel batches at first. From 2026-11-11 they ran strictly one at a time, because parallel agents used up the token budget and stopped mid-pass.
- From the same date the model was chosen per task: haiku for mechanical checks, sonnet for the research tracks and the Phase 0 wrap-up, opus for the synthesis; the orchestrating session kept judgement calls and synthesis.
- The wiki pages were written afterwards by opus agents, one run at a time, to [Writing rules for wiki pages](writing-rules.md); a script checks links, citations and numbers, and the orchestrating session audits the result once.
- Each claim rests on a source entry, and each entry names the copy that was read and how it was found.

## Codes used in the record

| code | meaning |
|------|---------|
| P0-01 … P0-12 | the twelve Phase 0 areas, in the order listed above |
| P0-13 … P0-21 | areas proposed during Phase 0, not run; their topics were merged into the tracks |
| P1-…, P2-… | the algorithm and tool areas first planned, superseded by the tracks |
| T00 | Phase 0 wrap-up into the Phase 0 overview |
| T01 … T09 | literature tracks by stage group (see [Coverage and saturation of the research](coverage-and-saturation.md)) |
| T10, T11 | open-source tool surveys, imaging side and geometry side |
| T12 | synthesis |
| B1 … B6 | the six Phase 0 batches (B7, B8 cancelled) |
| seed, snowball, lang, gap fill | the passes of an area; "pass:lang" means the language sweep was the last pass run |
| L1 … L4 | summary layers: source entry, topic digest, area overview, phase overview |
| A … S | the processing stages |
| D0 … D5 | the data levels |
| T1 … T4 | quality tiers (not to be confused with track ids) |
| PD, OL, FR, PW, RW, BW | access categories: public domain, open licence, free to read, paywalled, registration wall, bot wall |

## See also

- [Reading the research record](reading-the-research-record.md) — the layout of the record, entries, logs and access lists.
- [Coverage and saturation of the research](coverage-and-saturation.md) — how far each area got.
- [Known inconsistencies in the research record](record-inconsistencies.md) — where the record disagrees with itself.
- [Reading guide](../start/reading-guide.md) — how the wiki itself is organised.

## Sources

No source is cited on this page.

## Built from

- [PROJECT.md](../../PROJECT.md) — "Phases"; "Intellectual property policy"; "Working rules"
- [STATUS.md](../../STATUS.md) — "Current state"; "Run plan"; "Batch results"; session log 2026-11-08 to 2026-11-11
- [RESEARCH_GUIDELINES.md](../../RESEARCH_GUIDELINES.md) — § 1; § 2; § 3; § 4; § 5; § 6; § 9.3; § 10; § 13.0; § 13.0.2
- [AREAS.md](../../AREAS.md) — area and track tables
- [overviews/T12.md](../../overviews/T12.md) — § 7 (entry counts)

<!-- referenced-by:start -->
## Referenced by

- [About this wiki and the research record](README.md)
- [Coverage and saturation of the research](coverage-and-saturation.md)
- [Disagreements between sources, and key years](source-disagreements-and-key-years.md)
- [Gaps and open questions](../threads/gaps-and-open-questions.md)
- [Glossary: A](../glossary/a.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: L](../glossary/l.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: Q](../glossary/q.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: T](../glossary/t.md)
- [Known inconsistencies in the research record](record-inconsistencies.md)
- [Licence landscape of the open-source tools](../threads/licence-landscape.md)
- [National standards families that parallel ISO](../threads/national-standards-families.md)
- [Overview](../start/overview.md)
- [Reading guide](../start/reading-guide.md)
- [Reading the research record](reading-the-research-record.md)
<!-- referenced-by:end -->
