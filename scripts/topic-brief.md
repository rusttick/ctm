# Brief for a topic-folder writing run

This brief is given to the agent that writes one folder under `wiki/topics/`.
The launching prompt names the folder, its title, its subject, the research area it is built from, and the cross-area parts to read.

## Read first (binding)

1. `wiki/about/writing-rules.md` in full: page template, link shorthand, glossary format, style, checks.
2. `PROJECT.md`: sections "Goal", "Scope", "Intellectual property policy" and "Phases".
3. `RESEARCH_GUIDELINES.md`: § 4 (IP rules) and § 10 (describe, never rank or recommend).
4. As the model to follow: the finished folder `wiki/topics/first-article-inspection/` (read its `README.md` and two of its pages),
   and `wiki/glossary/d.md` for glossary style. Match their structure, tone and level of detail.

## What to write

- `README.md` of your folder, the hub (replace the stub).
  Breadcrumb `[[home|Home]] › [[topics|Topics]] › <Title>`; title; two-sentence plain lead; "In brief" (five to eight bullets that give a newcomer the whole picture);
  "Pages" (every topic page with one line on what it holds); "How this bears on the pipeline" (the processing stages this subject feeds, each as a shorthand stage link
  with a few words; see `overviews/P0.md` § 4, the track blocks and the "Stage x Phase 0 cluster quick table"); "Open questions across the subject";
  a collapsed block of terms in other languages; "See also"; an empty `## Sources`; "Built from".
- Topic pages in the same folder, one subject each, usually 8 to 13 pages, named by subject.
  File names must be unique across the whole wiki: check with `python3 scripts/wiki.py key <name>` and `ls wiki/stages wiki/topics/*`.
  Each follows the article template: breadcrumb `[[home|Home]] › [[topics|Topics]] › [[<folder>|<Title>]] › <page title>`; title; two-sentence lead; "In brief"; body sections;
  "Gaps and open questions"; "See also"; empty `## Sources`; "Built from". Keep each under about 1,500 words (the check warns at 1,650).

How to form the topic pages:

- The digest's topic sections give the subjects, but the digest is layered by research pass ("snowball additions", "language-sweep additions").
  Merge all layers into one account per subject. Do not keep the layering and do not mention the passes.
- National and sector material that the digest lists by language or country belongs on the page of the subject it concerns,
  or on one page for national practice.
- Where a subject is already covered by a stage page or one of its sub-pages (`ls wiki/stages`), link to it and do not repeat it;
  the topic page gives the background (the standard, the physics, the practice), the stage page gives the methods.
- Link the hubs of other topic folders with `[[folder-name]]`; pages inside folders that are not written yet cannot be linked.

Terms in other languages:

- Put original-language terms on the `Also:` line of the matching glossary entry where an entry exists or is added.
- Put the digest's full list, grouped by language, on the hub inside a collapsed block:

```
<details>
<summary>Terms in other languages</summary>

- German: …
- Japanese: …

</details>
```

- A term the record gives without an English gloss stays unglossed; do not translate it yourself.

## Glossary

- Add an entry for every term on your pages that a newcomer would stumble on and that has no entry yet.
- Before adding, run `python3 scripts/wiki.py key <text>`: the term may exist as an entry or as an alias of another entry.
- Edit only your own entries. If an existing entry needs more, add an alias or a bullet and keep its text. Use exact, unique strings when editing a glossary file.
- New entries can be appended in the plain form of the writing rules; the build sorts and formats them.

## Inputs (the research record; read-only)

- `areas/<AREA>/digest.md`: all of it; the main input.
- `areas/<AREA>/sources.md`: read every entry you cite; the entries hold the facts, numbers and stated limits. Where the digest and an entry disagree, follow the entry and report it.
- `overviews/P0.md`: § 2 block of your area; every part of § 3 that names your area; § 4 (for "How this bears on the pipeline"); § 5.1 items attributed to your area;
  § 5.2 for items not read; § 6.2 for terms with several meanings.
- `AREAS.md`: the scope notes for your area, including the later "scope additions".
- Other areas: the digest's cross-area notes miss things. Search all entry headings for your subject's key terms
  (`grep -n '^### ' areas/*/sources.md | grep -i <term>`), find keys with `python3 scripts/wiki.py key <text>`, and read an entry before citing it.
- Some digests cite entries by a short key (`author_year`, or a standard number). Resolve each to its full key with `scripts/wiki.py key`.

## Rules that matter most

- Many sources are standards that were not read in full: paywalled ones are recorded from catalogue data, previews or abstracts.
  Say what the record holds, and say when the text was not read. Each source page shows the access status.
- For ASTM, IPC and joint ISO/ASTM standards the record holds designation, title and edition only. State only that; do not describe their content.
- Company documents are cited as the record cites them, as published examples of practice. Describe; do not judge.
- Nothing from any `excluded.md`; nothing the digest marks as excluded. No patents, named or implied. Nothing about the internals of a commercial product.
- Numbers as the source states them, with their conditions, cited.
- Do not rank or recommend.
- Give a citation readable link text when its default label reads badly, for example `[@far-subpart-9-3-first-article_gsa_2026|FAR Subpart 9.3]`.

## Coverage requirement

Every entry in `areas/<AREA>/sources.md` must be cited on at least one of your pages, and so must every source key the digest cites.
`python3 scripts/wiki.py check areas/<AREA>` lists what is missing ("source dropped" and "entry not cited by any written page").

## Working rules

- Write only inside your folder and in glossary files. Do not edit any other file, any generated page, or anything outside `wiki/`.
- Do not run git at all. Do not import `scripts/wiki.py` from your own Python.
- No web access.
- Use shorthand for every link (`[@key]`, `[[page]]`, `[[stage N]]`, `[[D2]]`, `[[term]]`, `[[rec:path]]`); never hand-write relative paths.
- When finished: `python3 scripts/wiki.py build`, then `python3 scripts/wiki.py check wiki/topics/<folder> wiki/glossary areas/<AREA>`.
  Fix every `ERROR` and work through every `warn` as the writing rules say.
  Stub messages about other pages are not yours, and neither are "source dropped" lines under `overviews/` or "entry not cited" lines of other areas.

## Report back (short)

Pages written with word counts; glossary entries added; entries of your area left uncited and why; warns left standing and why;
anything in the record that looked inconsistent.
