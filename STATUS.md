# STATUS

## Current state (2026-11-08)

- Phase 0: in progress; B1 done, B2 launched.
- Phase 1: not started.
- Phase 2: not started.

## Run plan

Serial batches of 5–6 subagents (`RESEARCH_GUIDELINES.md` § 13.0).
Each line is marked `[ ]` todo, `[>]` launched, `[x]` done.
Research continues until tokens run out; a new session resumes from here (§ 13.0.1).
Pass bound: about 40 sources per area per pass (seed); later passes are bounded by their leads.

Phase 0:
- [x] B1 seed: P0-01 FAI, P0-02 GD&T/GPS, P0-03 inputs, P0-05 outputs, P0-06 metrology fundamentals
- [>] B2 seed: P0-04 data formats, P0-07 CT standards, P0-08 X-ray physics, P0-09 artefacts, P0-10 defects, P0-11 reproducibility
- [ ] B3 snowball: B1 areas, plus P0-12 seed
- [ ] B4 snowball: B2 areas
- [ ] B5 language sweeps: B1 areas
- [ ] B6 language sweeps: B2 areas and P0-12
- [ ] B7 gap fill: areas not yet saturated, plus the B1 scope additions in `AREAS.md` and any `proposed` areas
- [ ] P0 wrap-up: `overviews/P0.md`, `PAYWALLED.md`, `MANUAL_DOWNLOADS.md`; user checkpoint

Phase 1 and Phase 2 batches are planned after Phase 0 (the area lists in `AREAS.md` are refined first).

## Batch results

| batch | area  | entries | excluded | saturated |
|-------|-------|---------|----------|-----------|
| B1    | P0-01 | 31      | 1        | no        |
| B1    | P0-02 | 41      | 4        | no        |
| B1    | P0-03 | 37      | 2        | no        |
| B1    | P0-05 | 38      | 6        | no (≈40 % of seed space) |
| B1    | P0-06 | 41      | 2        | no        |

B1 end-of-batch check: no duplicate entries across areas, no patent mentions, no half-written downloads;
library 187 MB, clones 106 MB.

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

## Next steps

1. Finish B2, then run the end-of-batch steps (§ 13).
2. Continue with B3.

## Open items

- Confirm whether the scanner data is a reconstructed volume or projections (user, later).
- User: optionally fetch the items in `MANUAL_DOWNLOADS.md` and decide on `PAYWALLED.md` purchases or registrations.
- `uv` shim is broken (not needed for research).
