# STATUS

## Current state (2026-11-16)

- Phase 0: frozen after B6 (2026-11-11).
- Tracks T00–T12 (replacing Phase 1 and Phase 2): T00–T11 done 2026-11-11 to 2026-11-16 (`overviews/P0.md`; 221 literature entries in T01–T09; 38 tools in T10; 43 in T11);
  access lists updated after T06 and after T11; T12 synthesis done 2026-11-16 (`overviews/T12.md`).
- 2026-12-21: a reading layer for GitHub was added in `wiki/` (about 300 written pages, a glossary, one generated page per source and tool);
  it restates this record by subject and changes nothing in it. Plan and run log: `plan_readable.md`; rules: `wiki/about/writing-rules.md`.
- The research phase is complete. The next phase (analysis, then design; `PROJECT.md` § Phases) is out of scope for these research sessions.

## Run plan

Restructured 2026-11-11 (user decision): Phase 0 frozen after B6; B7 and B8 cancelled; the broad Phase 1 and Phase 2 plans are replaced
by tracks T00–T12 in `AREAS.md` (data levels D0–D5, stage map A–S).
Strictly serial: one subagent at a time (guidelines § 13.0); model per task (§ 13.0.2).
Each line is marked `[ ]` todo, `[>]` launched, `[x]` done.

Phase 0 (frozen):
- [x] B1–B6: seed, snowball and language sweeps for P0-01 to P0-12 (see batch results)
- [-] B7 gap fill and B8 seed of proposed areas: cancelled 2026-11-11; topics folded into the tracks

Tracks (one at a time, in this order):
- [x] T00 Phase 0 wrap-up, `overviews/P0.md` (sonnet)
- [x] T01 data quality, uncertainty, calibration workflows — stages P, Q, R (sonnet)
- [x] T02 interpolation and edge/surface determination — H, I (sonnet)
- [x] T03 volume artefact correction, noise, resolution, denoising, deconvolution — E, F (sonnet)
- [x] T04 registration and multi-scan fusion — L, M (sonnet)
- [x] T05 dimensional evaluation, GD&T/GPS, ISO 16610 filters — N (sonnet)
- [x] T06 defects, voids, fill, fibres, probability of detection — O (sonnet)
- [x] T07 segmentation and surface representation — J, K (sonnet)
- [x] T08 projection correction, geometry calibration, reconstruction — B, C, D (sonnet)
- [x] T09 scan planning, scale correction, results data model — A, G, S (sonnet)
- [x] T10 open-source tool survey, imaging side (sonnet)
- [x] T11 open-source tool survey, geometry side (sonnet)
- [x] T12 synthesis: stage × data-level matrix, one pipeline outline per entry level D0–D4 (opus)
After each track: orchestrator checks (own greps; a `haiku` agent only if the check is long), commits; access lists are compiled after T06 and after T11.

## Batch results

| batch | area  | entries | excluded | saturated |
|-------|-------|---------|----------|-----------|
| B1    | P0-01 | 31      | 1        | no        |
| B1    | P0-02 | 41      | 4        | no        |
| B1    | P0-03 | 37      | 2        | no        |
| B1    | P0-05 | 38      | 6        | no (≈40 % of seed space) |
| B1    | P0-06 | 41      | 2        | no        |

| B2    | P0-04 | 35      | 5        | no        |
| B2    | P0-07 | 36      | 1        | no        |
| B2    | P0-08 | 38      | 4        | no        |
| B2    | P0-09 | 26      | 3        | no (stopped early: walls, not lack of sources) |
| B2    | P0-10 | 39      | 2        | no        |
| B2    | P0-11 | 41      | 2        | no        |
| B3    | P0-01 | +24 → 55 | 1       | no (English snowball near: 5–10 %) |
| B3    | P0-02 | +35 → 75 | 5 (+1 orchestrator) | literature near; standards no |
| B3    | P0-03 | +36 → 73 | 6       | no (≈60 % new) |
| B3    | P0-05 | +22 → 60 | 0       | no (QIF lineage near) |
| B3    | P0-06 | +33 → 74 | 0       | no (15–20 %) |
| B3    | P0-12 | 36 (seed) | 8      | no (≈7 % on last checks) |
| B4    | P0-07 | +23 → 59 | 0       | no (≈35 % new; national sources and 2025–26 standards work) |
| B4    | P0-09 | +19 → 42 (1 supplanted seed entry) | 4 | free sources near (15–20 %); literature no (walls) |
| B4    | P0-04 | +25 → 60 | 4       | snowball directions near (<10 %); area no (language sweep, gap fill) |
| B4    | P0-08 | +28 → 66 | 5       | no (30–40 %) |
| B4    | P0-10 | +28 → 67 | 2       | no; diminishing (≈30 % of last 10 steps new) |
| B4    | P0-11 | +38 → 79 | 8       | snowball directions near (≈5 %); area no |
| B5    | P0-01 | +20 → 75 | 7       | sweep done as far as access allows; area no (gap fill pending) |
| B5    | P0-02 | +31 → 106 | 2      | literature near per language (3–4 %); national catalogues still add |
| B5    | P0-03 | +26 → 99 | 4       | no (≈60 % of non-English; ja and zh still yield) |
| B5    | P0-05 | +25 → 85 | 0       | near for national forms at current access (≈70 %) |
| B5    | P0-06 | +31 → 105 | 4      | national guidance near (≈3 %); area no (gap-fill topics) |
| B6    | P0-07 | +7 → 66 (2 JIS entries rewritten) | 7 | national-language near (≈10 %); remaining gaps blocked |
| B6    | P0-09 | +19 → 61 | 5 (+1 dup removed) | no (de DGZfP and zh still yield; ko, cs, fr, pl, pt, ja near) |
| B6    | P0-04 | +13 → 73 | 2       | language sweep near (5–10 %); area no (gap fill) |
| B6    | P0-11 | +20 → 99 (8 preview/catalogue only) | 1 | language sweep ≈30 % (national standards and archives still add); area no |
| B6    | P0-08 | +18 → 84 | 7 (6 lines) | no (≈50 % of last 10 queries, one item each; walls) |
| B6    | P0-10 | +26 → 93 | 0       | no (≈50 %; national catalogues keep adding process standards) |
| B6    | P0-12 | +20 → 56 | 1       | no (≈30 % and falling; English snowball not yet done) |
| T00   | —     | `overviews/P0.md`, 663 lines (from digests; no new entries) | — | — |
| T01   | T01   | 22 (≈18 blocked leads, metadata only) | 2 hosts | no (≈70 % open web; walled NDT.net/IOP/CIRP clusters not) |
| T02   | T02   | 15 (≈14 blocked or metadata-only leads) | 2 | no (≈50 % open; core CT surface-determination cluster walled; de/zh not swept) |
| T03   | T03   | 27 (≈20 blocked or metadata-only leads) | 6 lines | no (≈40–50 % new in last ten steps; industrial core walled; one zh query only) |
| T04   | T04   | 26 (≈25 blocked or metadata-only leads) | 2 | no (≈40–50 % of last queries new; de/zh not swept) |
| T05   | T05   | 29 (2 standard previews; ≈40 blocked or metadata-only leads) | 3 | open CMM fitting and reference software near (≈9 %); CT-specific and ISO 16610 family no (walled) |
| T06   | T06   | 27 (≈35 blocked or metadata-only leads) | 4 | no (5–6 of last 10 queries new) |
| T07   | T07   | 29 (≈12 blocked or metadata-only leads) | 8 lines | no (>30 % new at the end) |
| T08   | T08   | 25 (≈9 blocked or metadata-only leads) | 4 lines | no (14 of last 16 queries new) |
| T09   | T09   | 21 (23 less 2 duplicates; ≈12 blocked leads) | 3 | A, G no (walled); S near (<10 %; mostly Phase 0) |
| T10   | T10   | 38 software entries (3 blocked) | 1 | no (seeded by named candidates; ≈6 of last 10 lookups new) |
| T11   | T11   | 43 software entries (3 cross-references to T10/ITK) | 1 | no (≈5 of last 10 lookups new; seeded by named candidates) |

B1 end-of-batch check: no duplicate entries across areas, no patent mentions, no half-written downloads;
library 187 MB, clones 106 MB.

B2 end-of-batch check: no duplicate entries across areas (shared DOIs are follow-up references only);
two P0-08 log lines named an excluded document class and were reworded by the orchestrator (correction line appended);
no half-written downloads, every PDF has a `.txt`; library 591 MB, clones 106 MB, data 0.4 MB.
B3 end-of-batch check: no duplicate entries across areas, no patent mentions, no half-written downloads;
the orchestrator excluded three earlier entries after B3 findings (P0-02 lu_2011: Huddersfield terms; P0-09 borgesdeoliveira_2021
and jusko_2007: PTB OAR personal-use rights), removing entries, digest mentions and local copies, with correction lines in the logs;
library 791 MB, clones 163 MB.
B2 is mostly blocked by access: many entries are citation- or abstract-only (P0-08 21 of 38, P0-10 22 of 39).

## Session log

### 2026-11-08 — planning session

- Six rounds of clarifying questions; the answers are folded into `PROJECT.md` and `RESEARCH_GUIDELINES.md`.
- Wrote `PROJECT.md`, `RESEARCH_GUIDELINES.md`, `AREAS.md`, `README.md`, `PAYWALLED.md`, `MANUAL_DOWNLOADS.md`,
  `.gitignore` and the permission rules (now in `.claude/settings.json`, installed by the user).
- Decided: GitHub is read-only, with anonymous reads allowed; patents are excluded completely.
- Decided: serial batches of 5–6 agents on the session model; run until tokens run out, with checkpointing and recovery.
- Permissions verified 2026-11-08: gh is clone only; `git push`, `git -C`, `git -c`,
  `git --git-dir[=]` and `git --work-tree[=]` are denied;
  anonymous GitHub reads work; `.claude/` is git-ignored.
- Tested tools and services (results are in `RESEARCH_GUIDELINES.md` § 5.1 and § 12).

### 2026-11-08 — research session 1

- B1 seed pass done for five areas (188 entries).
- Guidelines updated from B1 lessons: grep exclusions before downloading; append-only logs with `correction` lines;
  JCGM-style terms → `FR`; DRM documents that forbid electronic processing are excluded and listed as human-read only;
  only lawful copies; helper scripts go to the scratchpad; new services in § 5.1.
- Added P0-12 (digital quality infrastructure) and scope additions for the B1 areas in `AREAS.md`.
- Compiled `PAYWALLED.md` and `MANUAL_DOWNLOADS.md` (17 items for the user to fetch).

- Session ended by the user before B2 started; nothing is in progress (no `in-progress` digests, no `.part` files).

### 2026-11-08 — research session 2

- Recovery check clean (no `in-progress` digests, no `.part` files, every PDF has a `.txt`).
- B2 launched: six background subagents (P0-04, P0-07, P0-08, P0-09, P0-10, P0-11), seed pass.
- B2 interrupted shortly after launch; nothing was written (no area folders, no `.part` files).

### 2026-11-08 — research session 3

- Recovery check clean (no `in-progress` digests, no `.part` files, every PDF has a `.txt`, no B2 folders).
- B2 relaunched from scratch: six background subagents, seed pass, same briefing as the launch details below.
- Session stopped by the account spend limit mid-batch; every B2 pass is `in-progress` (entries so far:
  P0-04 35, P0-07 35, P0-08 30, P0-09 23, P0-10 38, P0-11 41 at bound, overview not yet written).
  No `.part` files. Resume each area per § 13.0.1 (progress note plus log tail), then run the § 13 end-of-batch steps.

### 2026-11-09 — research session 3 (continued)

- After the limit reset, all six agents resumed from their logs and finished their seed passes (215 entries).
- End-of-batch steps done: rule and duplicate checks, `PAYWALLED.md` (B2 table, new section for AI-use-prohibited
  ASTM and IPC standards, new walls), `MANUAL_DOWNLOADS.md` (25 items, plus 4 to check terms first and 1 to screen first),
  `AREAS.md` (statuses, proposed P0-13 to P0-17, B2 scope additions), guidelines § 4.4 and § 5.1.
- Guideline changes from B2: ASTM and IPC AI-use bans → designation-only entries; Springer Nature accepted-manuscript
  terms and repository TDM/AI reservations → `use-restriction` unless the item has its own open licence; VDI previews only;
  new working services and walls in § 5.1.
- User confirmed (2026-11-09) the ASTM/IPC rule, the DTU check-terms handling and B3.
- B3 launched: snowball P0-01/02/03/05/06, seed P0-12.
- All six B3 agents stopped almost at once on the account spend limit (resets 11:40 New York time); little was written.
  Resume each area per § 13.0.1: in-progress digests resume from their log tail; areas without a pass-state line restart the pass.
- User decision (2026-11-09): spawn at most 2 subagents at a time. Resume B3 in three waves of 2 (e.g. P0-01 + P0-02, P0-03 + P0-05, P0-06 + P0-12).
- B3 completed in three waves of 2 agents after the limit reset; end-of-batch steps done (access lists, AREAS with proposed
  P0-18 to P0-20 and B3 scope additions, guidelines § 4.4 PTB OAR rights check and § 5.1 services).
- User decisions (2026-11-09): joint ISO/ASTM standards stay designation-only; open-source IPC/ASTM data-standard code may be read
  under § 4.5; "Check terms first" review deferred. Session ended with B4 prepared, not launched.
- P0-09 left `library/first-intercomparison-ct-dimensional_carmignato_2011` (CT Audit, euspen 2011) for P0-07; pick it up in B4.

### 2026-11-09 — research session 4

- Recovery check clean. B4 wave 1 (P0-07 + P0-09) launched; both stopped on the account spend limit, resumed after the reset and finished.
- Wave 1 check: no duplicate entries (shared DOIs are follow-up references only), no patent mentions, no `.part` files,
  P0-09's three ip-restricted copies deleted; library 893 MB, clones 163 MB.
- Leads for later passes: P0-07 found an NPL euspen 2025 abstract (PRE25116) on a modular artefact framework for AM XCT, for P0-09;
  P0-07 notes ISO 10360-11 project abandoned (2018–2020), EN ISO 15708-5 planned, ISO/ASTM PWI 52971, ASTM E3505-25.
- Blocked items from wave 1 go into `PAYWALLED.md` / `MANUAL_DOWNLOADS.md` at the end of B4 (CIRP 2020 artefact keynote,
  Rep. Prog. Phys. 2022 high-energy XCT review, Thompson 2021 MPE, Ferrucci & Ametova 2021, Ewert 2025, Villarraga-Gómez 2026, ...).
- Wave 2 (P0-04 + P0-08) launched; both stopped on the account spend limit (resets 1:50 New York time). Both passes are
  `snowball in-progress`; resume each from its progress note and log tail (§ 13.0.1), then run wave 3 (P0-10 + P0-11).
- Orchestrator deleted two `.part` files left by wave 2; both agents resumed after the reset and finished.
- Wave 2 check: no duplicate entries, no `.part` files; one P0-08 log line and one digest note named an excluded document
  class and were reworded (correction line appended). Lifton 2025 (P0-08) only cites a 1915 item of that class in its reference
  list, with no restriction statement on the method studied; kept under § 4.2 (orchestrator judgement, flagged to the user).
- For the user: EMVA 1288 excluded by P0-04 as use-restriction (rights, trademark and licence notice); human reading is a user decision.
  JPEG 2000 texts (ITU-T T.800) logged grey: IP front matter not checked.
- Wave 3 (P0-10 + P0-11) launched and finished.
- B4 end-of-batch check: no duplicate entries across areas (shared DOIs are follow-up references only), no restricted-term mentions,
  no `.part` files, every PDF has a `.txt` (three `.ocr.pdf` derivatives have originals with text); library 1.1 GB, clones 280 MB.
  `PAYWALLED.md` (B4 table, AI-use and human-read additions, new walls), `MANUAL_DOWNLOADS.md` (ranks 67–96, 2 check-terms items),
  `AREAS.md` (statuses, B4 scope additions, no new areas), guidelines § 5.1 updated.
- P0-11 excluded 7 Library of Congress codec pages as ip-restricted; two of them state no restriction themselves but depend on a method
  whose specification P0-04 excluded (agent judgement, flagged to the user). JPEG XL kept (no stated restriction; reference code Apache-2.0).
- P0-11 recorded two items under their own CC BY deposit licence although the PDFs also carry ACM's personal-use notice (§ 4.4).

- B5 wave 1 (P0-01 + P0-02) done. Check: no duplicates (P0-01 withdrew one duplicate API Q1 entry itself), no restricted terms,
  no `.part` files. Both agents called the CyberLeninka `/api/` search, which its `robots.txt` disallows (P0-02: 2 calls, then stopped;
  P0-01: about 9 calls); results were used only as leads; correction line in the P0-01 log, guidelines § 5 now require a `robots.txt` check
  before the first scripted call. Flagged to the user.
- P0-01 gap-fill topics: EU CPR type determination and FPC, PED, classification-society type approval (IACS UR Z26 etc.), API Q2 / ISO 29001 /
  IOGP JIP33, ГОСТ РВ 15 / ДСТУ В 15 test categories, legal status of FAI/PPAP approval. P0-02: ST SEV / RGW legacy standards; JIS retry after 2026-11-11.
- B5 wave 2 (P0-03 + P0-05) launched; both stopped on the spend limit, resumed after the reset and finished.
- robots.txt findings: J-STAGE disallows `/*_pdf`, the HAL API disallows `/search/`, NUSL disallows `/*export*`; sciengine.com disallows AI agents
  by name. Agents in B1–B5 fetched about 30 J-STAGE PDFs by script (P0-01/02/03/05/09/10) and used HAL `/search/` in several areas (leads only).
  Guidelines § 5 and § 5.1 corrected. Handling of the existing J-STAGE-derived entries is a pending user decision (orchestrator
  recommends keeping them with a correction line in each affected log).
- P0-05 proposes an area: integrity and tamper-evidence of inspection and test records (spans P0-05, P0-11, P0-12).
  P0-03 notes a possible split: product data quality and definition-quality checking.
- P0-03: the JAMA exemplar 3D annotated dataset sits behind an anonymous questionnaire (user decision).
- B5 wave 3 (P0-06) launched and finished.
- B5 end-of-batch check: no duplicate entries across areas (repeated `###` headings are language sections), no restricted terms, no `.part` files,
  every PDF has a `.txt`; library 1.3 GB, clones 280 MB. `PAYWALLED.md` (B5 national-standards table, new walls and AI-disallow hosts),
  `MANUAL_DOWNLOADS.md` (ranks 97–106, human-read-only B5 table), `AREAS.md` (statuses, proposed P0-21, B5 scope additions), guidelines § 5 / § 5.1.
- ILAC G8 reissued unchanged as Global ACI-TECH-1-002 (G) on 2026-06-26 (P0-06 update line); ILAC P9 successor still not public (P0-07).

- User decisions (2026-11-11): the J-STAGE-derived entries are kept, with a correction line in each affected log
  (P0-01, P0-02, P0-03, P0-07, P0-09, P0-10); the JAMA exemplar 3DA dataset goes to `MANUAL_DOWNLOADS.md` (rank 107).
  Proposed P0-21 accepted as `proposed`. Session ended with B6 prepared, not launched.

### 2026-11-11 — research session 5

- Recovery check clean (no `in-progress` digests, no `.part` files, every PDF has a `.txt`).
- B6 wave 1 (P0-07 + P0-09) launched and finished. JSA webdesk is back: JIS B 7440-11:2024 and JIS B 7442 previews read (`/preview/pre_jis_*.pdf` allowed).
- Wave 1 check: no duplicate entries (P0-09 removed its own Kowaluk 2015 duplicate), no `.part` files, every PDF has a `.txt`.
  Orchestrator corrections: three P0-07 log lines named an excluded document class (reworded); P0-07 log/digest, one P0-09 log line and
  `PAYWALLED.md` rank 7 named items of an artefact family P0-09 had excluded as ip-restricted (names removed, correction lines; scratchpad copy deleted).
- New robots.txt findings: open.fau.de and repositorio-aberto.up.pt name AI crawlers (treated as AI-use reservations; P0-07 downloaded one
  open.fau.de PDF via a redirect before seeing this and deleted it unread); CUNI and CTU DSpace name AI crawlers only for crawl delay or load (not treated as reservations);
  sciencejournals.ru PDFs redirect to a disallowed `/cgi/` path; koreascience.kr disallows `*.pdf`. DGZfP annual-meeting hosts (`jt20xx.dgzfp.de/Portals/`) serve CC BY-ND papers.
- Judgement calls for the user: P0-09 read the Horvatić Novak thesis from the faculty's public-defence copy (the repository returns a 418 robot check);
  P0-09 treated "Dozwolony użytek" (Polish statutory permitted use) as personal-use only (excluded); Balsamo 2023 newsletter "members only" read as distribution, CC licence governs.
- Manual-download candidates: Takatsuji et al. 2015 (計測と制御 54(10), J-STAGE PDF disallowed), Wohlgemuth 2022 FAU dissertation (human-read only),
  wsjc.mat-test.com CC BY papers (timed out), AIST NMIJ monograph no. 8 (connection refused).
- B6 wave 2 (P0-04 + P0-11) launched; both stopped on the account spend limit, resumed after the reset and finished.
  Required entries added: RFC 1951 (P0-04), LoC GZIP fdd000599 and PNG fdd000153 (P0-11; stale lines removed from P0-11 `excluded.md`).
- Wave 2 check: no duplicate entries, no restricted-term mentions (one P0-11 line states the absence of a restriction, allowed by § 4.2), no `.part` files, every PDF has a `.txt`.
- New access findings: std.samr.gov.cn search, detail pages and catalogue JSON work with curl (better than openstd for GB/T facts); kssn.net search list works;
  journals.library.ualberta.ca names AI crawlers (not fetched); td-j.ru robots.txt shows defacement text (host looks compromised; not fetched);
  vufind.lib.tpu.ru and francearchives.gouv.fr serve challenge pages; files.dnb.de does not resolve from the shell (robots.txt read via WebFetch, one nestor PDF fetched just before the check, logged).
- Pending user decision: ndls.org.cn robots.txt blocks only Bytespider and YisouSpider; P0-04 did not fetch it (Bytespider is an AI-training crawler), P0-07 used it in B1.
  Orchestrator reading: a block aimed at named third-party crawlers is not an AI-use reservation against all agents; to confirm.
- Human-read only (for `PAYWALLED.md`): DGZfP Merkblatt ZfP 4.0-01 "DICONDE in der ZfP" (copy-protected, electronic processing reserved).
  Manual-download candidates: Furukawa 2020 J. JWS 89(4):258 (J-STAGE PDF disallowed); Czech national library LTP book 2023 (server returns HTML).
- P0-11 excluded the AgID file-formats annex (ip-restricted, whole source); NAK 37 (Korea) tagged FR (no for-profit copying of the text).
- Cross-area leads from P0-04: GB/T 48559-2026 and JIS Z 3110:2017 → P0-07; GB/T 39591-2020 → P0-05.
- B6 wave 3 (P0-08 + P0-10) launched and finished.
- Wave 3 check: no duplicate entries, no `.part` files, every PDF has a `.txt`; two P0-08 log lines named an excluded document class (reworded, correction line).
- Zaguan (zaguan.unizar.es) robots.txt now disallows ClaudeBot, anthropic-ai and Claude-User by name (orchestrator confirmed 2026-11-11). Entries read from Zaguan copies:
  P0-08 gallardo_2024 and P0-09 albajez_2021 (fetched 2026-11-09; block date unknown), P0-09 holgado_2025 (fetched 2026-11-11, CC BY, no robots check logged).
  Pending user decision; orchestrator recommends the J-STAGE handling (keep with correction lines).
- P0-08: robots.txt and a page request were sent in one command twice (journals.rcsi.science PDF body discarded unread; Zaguan record metadata seen); logged.
  New AI-reservation hosts: journals.rcsi.science (ClaudeBot), pure.unileoben.ac.at footer (TDM and AI training reserved).
- Human-read candidate: Wenzl 2008 (Leoben; transmissible thickness of Al and grey iron step wedges). Bot walls now: czasopisma.pan.pl (load check, open in B3), mrforum (Cloudflare),
  katalog.lib.cas.cz (Anubis), cttacn.org.cn, yznkxjs.xml-journal.net (captcha). gostinfo.ru record pages load dynamically (empty static HTML).
- P0-10 suggests adding battery electrode and cell manufacture to the P0-10 scope (Günther 2023, TUM). Leads for P0-16 from P0-08: VUT 2016, KIT 2016 (Talbot–Lau).
- B6 wave 4 (P0-12) launched and finished.
- NCBI E-utilities `robots.txt` is `User-agent: * Disallow: /` (orchestrator confirmed 2026-11-11), although § 5.1 listed efetch as working since B1.
  P0-12 sent its robots.txt request together with two efetch downloads and deleted both files unread (logged). About 31 entries in P0-03/04/07/08/09/10/11
  name efetch in their `read-copy` or log. Guidelines § 5 and § 5.1 corrected (PMC article HTML pages under `/articles/` are allowed).
  Pending user decision; orchestrator recommends the J-STAGE handling (keep with a correction line in each affected log).
- P0-12 excluded sicejl.62.411 as ip-restricted (its reference list cites the first author's own item of an excluded document class) and did not pursue a related
  M4Dconf 2022 paper; agent judgement, flagged to the user. science.lpnu.ua names AI agents (not fetched).
- B6 end-of-batch check: no duplicate entries across areas (repeated `###` headings are language sections), no restricted-term mentions after the orchestrator rewordings,
  no `.part` files, every PDF has a `.txt`; library 1.7 GB, clones 280 MB. `PAYWALLED.md` (B6 table, human-read additions, new walls and AI-disallow hosts),
  `MANUAL_DOWNLOADS.md` (ranks 108–120), `AREAS.md` (statuses, B6 scope additions, no new areas), guidelines § 5 / § 5.1 (efetch withdrawn, new disallowed hosts,
  robots.txt request on its own first, B6 services).
- User decisions (2026-11-11): efetch-derived entries kept (correction line in P0-03/04/07/08/09/10/11 logs; route withdrawn);
  Zaguan-derived entries kept (correction lines in P0-08 and P0-09 logs; no further fetches); ndls.org.cn allowed (guidelines § 5).
  B7 to be planned only, not launched.
- User decision (2026-11-11): restructure. Phase 0 frozen; B7/B8 cancelled; research reorganised around data levels D0–D5 (scanner output not yet known)
  and stage map A–S, as tracks T00–T12, one subagent at a time, model per task (haiku / sonnet / opus). Outputs and materials of interest added to `PROJECT.md`.
  Session ended with T00 ready to launch.
- T00 (sonnet, 2026-11-11): `overviews/P0.md` written from the twelve digests: per-area blocks, ten cross-area threads, Phase 0 → track map
  (with P0-13 to P0-21 disposition and a stage × cluster table), gaps carried into each track, terminology index with 19 cross-area term clashes,
  and a § 7 of digest inconsistencies. Orchestrator check: no ranking or recommending language, no private details, sections complete.
  Digest inconsistencies recorded, not fixed (Phase 0 frozen): P0-08 and P0-11 access notes still call efetch and Zaguan usable
  (superseded by guidelines § 5 and the user decisions above); ISO 10360-11 history worded three ways (P0-07, P0-09, AREAS.md);
  P0-12 header says "Next pass: snowball (English)" though the area is frozen.
- T01 (sonnet, 2026-11-11): 22 entries in `areas/T01/`: CT uncertainty propagation (Monte Carlo reconstruction, geometry-error surrogate,
  variational Bayesian per-voxel variance), experimental routes, EUCoM (EMPIR) reports, point-cloud covariance propagation, multi-characteristic and
  voxel-based conformity, ML-stage uncertainty (NPL, ensembles, dropout, conformal, calibration), simulated POD. Orchestrator check: every entry has
  stages and data levels; no DOI duplicates with Phase 0; no ranking language beyond attributed author findings; no private details; every new PDF has a `.txt`.
  Rule slips logged by the agent: on deepblue.lib.umich.edu, degruyter.com and theses.hal.science one request went out before `robots.txt` was read
  (first two hosts excluded, nothing kept; the HAL path is allowed, thesis kept). Guidelines § 5 updated: deepblue (names AI agents),
  degruyter (express § 44b TDM reservation; agent's reason corrected in `areas/T01/excluded.md`), export.arxiv.org.
  Agent proposals (not added as areas): stage-P reliability flags (no open source; main lead on the excluded De Gruyter host);
  one end-to-end uncertainty representation (input for T12); EUCoM open data on Zenodo (record pages allowed, `/api` disallowed; not fetched).
- T02 (sonnet, 2026-11-12): 15 entries in `areas/T02/`: surface determination (Canny sub-voxel, Prewitt start contour, ISO50 vs local adaptive,
  watershed, iterative local thresholds), per-point uncertainty (local quality value, probabilistic marching cubes, interpolation-order isosurface
  uncertainty), Gaussian-process surface and tomography with variance, multi-material survey, lab phase retrieval. Ended below 30: open material thin.
  Orchestrator check: stages and data levels in every entry; no DOI duplicates; one restricted-term mention removed from the digest (correction line in log).
  Agent: robots.txt read first on every host; one thesis downloaded before its use-restriction notice was seen, then deleted and excluded.
  researchsquare.com added to § 5 (names AI agents). Gaps carried: voxel centre/corner convention; resampling-kernel effect on dimensional results;
  PSF/ESF edge-model fitting (handed to T03). Main walls: Ontiveros 2018 and Jiménez 2020 (MDPI/PMC reCAPTCHA), Lifton 2015 (IOP).
- T03 (sonnet, 2026-11-12): 27 entries in `areas/T03/`: beam hardening (incl. Cao 2019 KU Leuven thesis comparing linearisation, multi-material,
  dual-energy and iterative correction), cone-beam artefacts (BAM DIRECTT), rings, metal, learned artefact extraction and denoise/deblur, TV denoising,
  MTF from slices, noise power from repeat scans, PSF deconvolution, edge-profile fitting (Tilley 2017), material composition compendium (PNNL-15870; P0-15).
  Finding recorded by the agent: few artefact methods work from the volume alone (D2/D3); most need projections.
  Orchestrator check: stages and data levels in every entry; no DOI duplicates; no private details; DTU Orbit (TDM reservation) added to § 5.
  Agent slips: OpenAlex daily budget used up (429); one throwaway file written to /tmp, deleted, logged.
  Agent proposals (not added): engineering-material attenuation and composition data; learned correction stages (overlaps T01 / P0-20).
  User decisions (2026-11-12, § 4.2): non-local means kept like DEFLATE (three T03 entries unchanged; the IPOL source stays excluded);
  Zhao 2018 kept (a reference list alone is not a restriction statement).
- T04 (sonnet, 2026-11-12): 26 entries in `areas/T04/`: local, global, robust and probabilistic registration; ICP covariance and Bayesian ICP;
  point-based registration error; NIST datum-plane fitting; CAD-to-CT registration; multi-pose fusion (Kostenko 2018, Yang 2022, 2024);
  Gaussian-process multi-sensor fusion; multi-resolution / ROI scans; multi-energy joint reconstruction.
  Orchestrator check: stages and data levels in every entry; one shared DOI is a follow-up reference only; no private details.
  Agent slips (logged): one source read before its restriction statement was reached (files deleted, identifier only, `ip-restricted`);
  one repository copy downloaded before its reuse notice was seen (deleted, `use-restriction`); one log line reworded (§ 4.2).
  tandfonline.com: TDM reservation in tdmrep.json confirmed by the orchestrator; § 5 now asks for a tdmrep.json check per publisher host.
  Gaps: ISO 5459 vs ASME constrained L2 comparison; link from registration uncertainty to dimensional results; open datum / RPS alignment
  sources for CT; CT + tactile/optical fusion with an uncertainty model (candidates for a second T04 pass).
- T05 (sonnet, 2026-11-12): 29 entries in `areas/T05/`: least-squares fitting (NIST, NPL), Chebyshev / minimum-zone reference algorithms and
  intercomparison, tolerance assessment as optimisation, point-to-NURBS distance, winding numbers and signed distance fields for tessellated nominals,
  wall thickness (ray, sphere, medial axis, local thickness), warpage metrics, reference data generation and software testing (ISO 10360-6 preview,
  ISO/TS 16610-31 preview). Not answered: ISO 1101 default filter and partitioning, SZ/CZ/CZR, roundness filter default, ISO 14405 vs ASME statistical size,
  product-standard evaluation algorithms. Orchestrator check: stages and data levels in every entry; no duplicates; no private details.
  Agent slips (logged): one ASME-stamped copy read on page 1 before the stamp was seen (deleted, excluded); one tdmrep request shared a command.
  Agent found link.springer.com declares a TDM reservation (tdmrep.json); orchestrator confirmed (Springer Nature policy: consent required for all
  TDM purposes). Springer withdrawn as a fetch route; earlier Springer-derived entries pending user decision (Open items).
  Agent proposals: CT-specific evaluation sweep once walls are opened by hand; minimum-zone / free-form profile area; thickness tools for T11.
- User decision (2026-11-13): Springer-derived entries kept; correction line added to the logs of P0-01/02/03/05/07/08/09, T02, T03; route withdrawn.
- T06 (sonnet, 2026-11-12/13): 27 entries in `areas/T06/`: BDG P 203 (CT porosity, German) and P 202 (2D) found free on guss.de
  (corrects the P0-10 note that no free text exists; P0-10 is frozen, so the correction lives in the T06 digest); CT signal-response POD (NIST, Kim 2019),
  model-assisted and limited-sample POD statistics (NASA guides, Le Gratiet 2016); learned and classical defect detection, segmentation and classification;
  fibre tracking and orientation accuracy; void content by digestion vs CT; pore-based fatigue models.
  Orchestrator check: stages and data levels in every entry; no duplicates; ranking-term hits are attributed source statements.
  Ruling: a plain publisher copyright line on a copy is standard copyright (Kim 2019 kept); a terms stamp is a use restriction (T05 exclusion stands).
  Agent slips (logged): slugs renamed after logging (correction lines); arXiv pacing possibly under 15 s for a few requests.
  Agent proposals: CT POD and detectability; defect criticality methods; fill / potting / impregnation / foam (nothing found).
- Access lists after T06 (2026-11-13): haiku draft of 141 blocked rows from T01–T06 logs, reviewed and ranked by the orchestrator.
  `MANUAL_DOWNLOADS.md` ranks 121–142 (grouped NDT.net, MDPI, PMC, captcha items); `PAYWALLED.md` T01–T06 PW table (22 ranks) and a human-read line
  for TDM-reserving hosts. Two `ip-restricted` items left out (§ 4.2); ResearchGate-only listings left out.
- T07 (sonnet, 2026-11-13): 29 entries in `areas/T07/`: mixture-model and transition-band segmentation, random walker, graph-cut solver comparison,
  watershed hierarchies, hidden MRF, MS-D network, nnU-Net, fibre-composite U-Net, SAM3D, probabilistic U-Net, dual-energy volume decomposition;
  MC33 topology, marching tetrahedra, dual contouring, multi-label interfaces, fill-fraction surfaces, screened Poisson, normal estimation,
  point-cloud and mesh denoising surveys, quadric decimation, mesh repair. Orchestrator check: stages and data levels in every entry; no duplicates;
  no restricted-term mentions. cambridge.org (tdmrep reservation) and ULiège MatheO (stamp) added to § 5.
  Agent slips (logged): MatheO PDF downloaded before its in-PDF stamp was read (deleted); two arXiv ids guessed from memory (wrong pages, deleted).
  Exclusions beyond the § 4.2 trigger (see Open items): one smoothing paper excluded `ip-restricted` because a web search surfaced a related
  restricted item, not because the source states it; Boykov & Kolmogorov 2004 excluded because its code is offered for research use only.
  Agent proposal: dimensional bias of surface-representation operations (smoothing, decimation, repair, resampling); no source quantifies it.
- User decisions (2026-11-13, § 4.2): both T07 items reinstated (correction lines in `areas/T07/excluded.md`); rules added to § 4.2
  (only the source's own statement triggers exclusion; a code licence does not exclude the paper). Entries to be written in a later pass.
- T08 (sonnet, 2026-11-13): 25 entries in `areas/T08/`: flat-field and detector response, sinogram rings, scatter, noise, lag (B, 9);
  geometry calibration (C, 4); algebraic, TV, statistical, polychromatic, learned and CAD-prior reconstruction and toolboxes (D, 10); all need D0/D1.
  Orchestrator check: stages and data levels in every entry; one shared DOI is a cross-reference (Rossides 2022, P0-08); restricted-term mentions
  in the T07 and T08 rule-slip notes reworded (correction lines). IEEE personal-use stamps excluded as before; publishup.uni-potsdam.de added to § 5.
  Gaps: detector lag / burn-in / bad-pixel maps, drift and focal-spot estimation, projection-only self-calibration, GPU reproducibility, helical and
  laminography, photon-counting corrections. Main walls: Lifton & Liu 2019 and Vo 2018 (Opt Express), Rührnschopf 2011 scatter review, Van Nieuwenhove 2015.
- T09 (sonnet, 2026-11-13): 21 entries in `areas/T09/`: voxel-scale and geometry correction (incl. Ferrucci 2018 geometry-calibration papers),
  planning and trajectory, parameter selection, results model and uncertainty representation, provenance and traceability, record integrity
  (X.509 signing in STEP/QIF, hash-chain ledgers, tamper-evident logs, RFC 9162, SCITT). Orchestrator check: two entries duplicated Phase 0
  (Ríos 2020 in P0-05, Neuschaefer-Rube 2022 in P0-09) and were removed with a correction line; stages and data levels in every entry.
  www.ptb.de and wrap.warwick.ac.uk now name AI agents (orchestrator confirmed; oar.ptb.de does not); WRAP withdrawn; two P0-07 WRAP-derived entries
  kept following the Zaguan and Springer precedent, with a correction line (pending user confirmation). d-nb.info noted as an open route.
  Agent slips (logged): combined robots/download commands refused before sending; one download landed in the project root (moved); one guessed DOI withdrawn.
  Gaps: no source maps QIF Results to DCC / D-SI or DICOM SR; none on signing CT volumes or projections.
- T10 (sonnet, 2026-11-13): 38 software entries in `areas/T10/` (reconstruction toolboxes, projection and volume processing, segmentation,
  meshing, simulators and spectrum generators, CT data I/O), with a tool × stage × data level × licence table in the digest.
  Licences as recorded: 27 permissive, 10 copyleft (ASTRA and tomosipo GPL-3.0 are projector back ends called by several others), 1 without licence
  (spektr 3.0, README only). Not found as open code: phantom-based cone-beam geometry calibration, sub-voxel surface determination with uncertainty,
  probabilistic interpolation, scale correction, defect POD. MeshFix excluded on a commercial-permission clause recorded in T07 (not re-verified).
  Orchestrator check: stages and data levels in every entry; no restricted-term mentions (the Geant4 licence clause is pointed to as § 4.2 only).
  Clones now 2.6 GB (not committed). Agent slip (logged): one unverified statement in the Bio-Formats entry, corrected.
- T11 first launch 2026-11-13 (sonnet); the agent stopped at once on the account's monthly spend limit (HTTP 429; weekly limit resets 2026-11-16 19:00 New York time).
  It wrote nothing (no `areas/T11/`, no new clones). T11 reset to todo. Session ended 2026-11-14 with cleanup; T11 is next.

- T11 (sonnet, 2026-11-16): 43 software entries in `areas/T11/` (point/mesh and volume registration, CAD/STEP/PMI and QIF tooling, 3MF,
  thickness, uncertainty calculators incl. EUCoM spreadsheets (non-commercial licence recorded in `licence:` (data set CC-BY-NC-ND-3.0)), DCC/D-SI/AAS/provenance/integrity tooling), with the
  tool × stage × data level × licence table. Excluded: METAS UncLib (proprietary licence). NIST SFA: no licence file (recorded as none stated);
  scan2cad-deviation: no licence file. Not found as open code: minimum-zone/Chebyshev fitting, datum reference frame solver, ISO 16610 profile filters,
  point-to-CAD-face assignment from STEP, virtual CMM/CT uncertainty simulation, NIST Uncertainty Machine source, QIF Results writer for CT, DICOM SR for industrial CT.
  Blocked: SPAM source (gricad-gitlab robots.txt names AI agents; entry from PyPI and Zenodo only; host added to § 5 list); PTB pafix (gitlab1.ptb.de login).
  One GitHub REST search call was refused by the permission classifier; the agent used WebSearch instead.
  Orchestrator check: stages and data levels in every entry; overlaps with P0-03/05/12 are standard entries that pointed ahead to the software (not duplicates);
  no restricted terms, private details or credentials in the area files (the GEMIMEG desktop clone's `.gitmodules` has an internal-host credential URL; clones are not committed).
  Clones now 7.1 GB (SFA 1.8 GB, FreeCAD, VTK, surfalize, MeshLab). Proposed follow-ups: fitting/datum code; signing and time-stamping tools; virtual CMM/CT uncertainty codes.

- Access lists for T07–T11 (2026-11-16): haiku draft from the logs, ranked by the orchestrator. `MANUAL_DOWNLOADS.md` ranks 143–160;
  `PAYWALLED.md` T07–T11 table (12 rows), one registration item and a human-read-only paragraph. The T07 log names doi:10.3390/ma11081461 under the wrong
  first author (the T02 log and row 122 are right). T11 follow-up proposals (fitting/datum code; signing and time-stamping; virtual CMM/CT uncertainty)
  recorded as proposed gap passes, not run: research ends with T12 (user instruction 2026-11-16 to finish the project).

- T12 (opus, 2026-11-16): `overviews/T12.md` (717 lines): stage × data-level matrix (95 cells, 15 n/a; 11 of the remaining 80 have no open code:
  E at D2–D3, G at D0–D4, H at D4, M at D2–D4), one pipeline outline per entry level D0–D4, cross-cutting threads (uncertainty chain, results
  data model, materials and defects, GD&T and CAD/PMI), consolidated gap list with access-list pointers, licence landscape, coverage table.
  Main gaps as stated there: no end-to-end uncertainty chain; GD&T evaluation beyond least squares (minimum zone, DRF, ISO 16610, ISO 14405) has no
  open code; scale correction and fusion have no open code; few volume-only artefact corrections, none validated dimensionally; defect-measurement
  uncertainty, POD code and several defect and material classes have no source; no QIF ↔ DCC / D-SI ↔ DICOM SR mapping.
  Orchestrator check: all 363 cited keys resolve to entries; no restricted terms or private details; descriptive only.
  Inconsistencies found by T12 and corrected 2026-11-16 (correction lines): T11 blocked count and licence counts, T11 data-level tags and SPAM licence
  conflict (noted, unresolved), T09 entry count, MeshFix exclusion line in T10. Left as is because Phase 0 is frozen (noted for the analysis phase):
  short-form keys in `overviews/P0.md` (e.g. frizza_2024 for measurand-iso-gps-verification_frizza_2024); unidentified "VUT 2016" / "KIT 2016"
  phase-contrast leads in P0.md; P0-10 BDG P 201–203 entry still says not free (T06 holds the free entries).

## Next steps

Research phase complete (T00–T12). Optional work, only if the user reopens research:
1. Gap passes proposed by the tracks: fitting/datum code; signing and time-stamping tools; virtual CMM/CT uncertainty codes;
   MeshFix entry (licence read); reinstated T07 items; T01 EUCoM follow-up; P0-05 IPC CFX SDK; JIS previews.
2. Items the user may fetch or buy: `MANUAL_DOWNLOADS.md` (ranks up to 160) and `PAYWALLED.md`; several close gaps listed in `overviews/T12.md` § 5.
3. Recovery and briefing rules for any further pass: § 13.0.1 and § 13.1 of the guidelines.

## Open items

- Decided 2026-11-16 (orchestrator, on the user's delegation): WRAP handling confirmed. The two P0-07 entries stay with their correction line
  (copies fetched before the reservation was seen; same as the Zaguan and Springer decisions). No new WRAP fetches.
- Decided 2026-11-16 (orchestrator, on the user's delegation): MeshFix is re-admitted in principle. The T10 exclusion was a rule mismatch, not a source statement,
  so it should become a software entry with the clause in `extra-terms:`. A licence read of the repository was refused by the session permission classifier
  on 2026-11-16 and was not retried; the entry is left for a gap pass. T12 treats MeshFix as a known candidate with an unverified licence.

- Reinstated T07 items to add as entries in a later pass: doi:10.1109/ICCV.1995.466848; Boykov & Kolmogorov 2004 (TPAMI 26(9):1124).



- T01 leads for the access lists (compiled after T06): NDT.net/iCT virtual-CT and simulation cluster, Bilson 2025 (Metrologia), Maculotti 2025 (CIRP),
  Hiller 2014 bootstrap, Binder 2022 (IOP), Müller 2012 (metrology-journal.org bot wall); see `areas/T01/log.md`.
- EUCoM spreadsheets on Zenodo (doi:10.5281/zenodo.6563175, 6563144): candidate for T01 follow-up or T11.

- Confirm whether the scanner data is a reconstructed volume or projections (user, later).
- User: optionally fetch the items in `MANUAL_DOWNLOADS.md` and decide on `PAYWALLED.md` purchases or registrations.
- `uv` shim is broken (not needed for research).
- User: review the "Check terms first" items in `MANUAL_DOWNLOADS.md` (deferred by the user on 2026-11-09).
- P0-05 gap fill or P2-08: the open-source IPC CFX SDK repository may now be read (user decision 2026-11-09).
- JSA webdesk is back (2026-11-11; JIS B 7440-11 preview read in B6). B7 gap fill: P0-02 JIS B 0021/0022/0024/0420-1 and P0-03 JIS B 0060 previews.
- User decisions 2026-11-10: EMVA 1288 is not read (noted only); Lifton 2025 stays in P0-08.
- User decision 2026-11-10: DEFLATE is included. RFC 1951 (P0-04) and the LoC GZIP and PNG pages (P0-11) are removed from the
  exclusion logs (correction lines in both logs); § 4.2 clarified. Entries are to be added in the next pass for P0-04 and P0-11 (B6).
