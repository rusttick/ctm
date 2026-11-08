# STATUS

## Current state (2026-11-08)

- Phase: research guidelines written; no research done yet.
- Phase 0: not started.
- Phase 1: not started.
- Phase 2: not started.

## Session log

### 2026-11-08 — planning session

- Five rounds of clarifying questions; the answers are folded into `PROJECT.md` and `RESEARCH_GUIDELINES.md`.
- Wrote `PROJECT.md`, `RESEARCH_GUIDELINES.md`, `AREAS.md`, `README.md`, `PAYWALLED.md`, `MANUAL_DOWNLOADS.md`,
  `.gitignore` and `claude-permissions.json`.
- Tested tools and services (results are in `RESEARCH_GUIDELINES.md` § 5.1 and § 12).
- `instruction.md` is superseded by `PROJECT.md`; the user will delete it.

## Next steps

1. The user reviews `PROJECT.md`, `RESEARCH_GUIDELINES.md` and `AREAS.md`.
2. The user adds the rules from `claude-permissions.json` to the Claude Code permissions.
3. Start Phase 0, pass `seed`: one subagent per P0 area, using the briefing template in `RESEARCH_GUIDELINES.md` § 13.1.
4. After the pass, the orchestrator does the § 13 end-of-pass steps, and the user checks the token budget.

## Open items

- Confirm whether the scanner data is a reconstructed volume or projections (user, later).
- `uv` shim is broken (not needed for research).
