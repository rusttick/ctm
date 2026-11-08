# STATUS

## Current state (2026-11-08)

- Phase: research guidelines written; waiting for the user's approval to start Phase 0.
- Phase 0: not started.
- Phase 1: not started.
- Phase 2: not started.

## Run plan

Serial batches of 5–6 subagents (`RESEARCH_GUIDELINES.md` § 13.0).
Each line is marked `[ ]` todo, `[>]` launched, `[x]` done.
Research continues until tokens run out; a new session resumes from here (§ 13.0.1).
Pass bound: about 40 sources per area per pass (seed); later passes are bounded by their leads.

Phase 0:
- [ ] B1 seed: P0-01 FAI, P0-02 GD&T/GPS, P0-03 inputs, P0-05 outputs, P0-06 metrology fundamentals
- [ ] B2 seed: P0-04 data formats, P0-07 CT standards, P0-08 X-ray physics, P0-09 artefacts, P0-10 defects, P0-11 reproducibility
- [ ] B3 snowball: B1 areas
- [ ] B4 snowball: B2 areas
- [ ] B5 language sweeps: B1 areas
- [ ] B6 language sweeps: B2 areas
- [ ] B7 gap fill: areas not yet saturated, plus any `proposed` areas
- [ ] P0 wrap-up: `P0_overview.md`, `PAYWALLED.md`, `MANUAL_DOWNLOADS.md`; user checkpoint

Phase 1 and Phase 2 batches are planned after Phase 0 (the area lists in `AREAS.md` are refined first).

## Session log

### 2026-11-08 — planning session

- Six rounds of clarifying questions; the answers are folded into `PROJECT.md` and `RESEARCH_GUIDELINES.md`.
- Wrote `PROJECT.md`, `RESEARCH_GUIDELINES.md`, `AREAS.md`, `README.md`, `PAYWALLED.md`, `MANUAL_DOWNLOADS.md`,
  `.gitignore` and the permission rules (now in `.claude/settings.json`, installed by the user).
- Decided: GitHub is read-only, with anonymous reads allowed; patents are excluded completely.
- Decided: serial batches of 5–6 agents on the session model; run until tokens run out, with checkpointing and recovery.
- Permissions verified 2026-11-08: gh is clone only; `git push`, `git -C` and `git -c` are denied;
  anonymous GitHub reads work; `.claude/` is git-ignored.
- Tested tools and services (results are in `RESEARCH_GUIDELINES.md` § 5.1 and § 12).
- `instruction.md` is superseded by `PROJECT.md`; the user will delete it.

## Next steps

1. The user reviews all the docs.
2. After approval, launch B1.

## Open items

- Confirm whether the scanner data is a reconstructed volume or projections (user, later).
- The `--git-dir=` and `--work-tree=` deny rules do not match the `=` form (see the planning session).
- `uv` shim is broken (not needed for research).
