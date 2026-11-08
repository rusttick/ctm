# PAYWALLED

Resources and services that need payment, registration or identity, or that block automated access.
Ranked by benefit per unit of cost (`RESEARCH_GUIDELINES.md` § 9.6).
The ranking is provisional until Phase 0 shows which resources the corpus actually depends on.
Standards will be added during Phase 0 (P0-01 … P0-11).

## Services

| rank | resource                 | wall | cost                    | benefit                                                          |
|------|--------------------------|------|-------------------------|------------------------------------------------------------------|
| 1    | NDT.net                  | BW   | free, read by hand      | hosts iCT/DIR/WCNDT/ECNDT proceedings, the core CT-metrology venues[^1] |
| 2    | Semantic Scholar API key | RW   | free registration       | citation graph, higher rate limit (429 without a key)            |
| 3    | Unpaywall API            | RW   | email address           | finds legal open-access copies; OpenAlex partly covers this      |
| 4    | CORE API key             | RW   | free registration       | full text from institutional repositories                        |
| —    | CNKI (China)             | RW/PW| account, often paid     | Chinese CT literature; value unknown until P0/P1 language sweeps |
| —    | CiNii (Japan) API        | RW   | app id registration     | Japanese theses and papers; J-STAGE already works without one    |

[^1]: Tested 2026-11-08: HTTP 403 to curl and WebFetch. Many papers have author copies elsewhere (e.g. DTU Orbit).

## Standards and publications

None recorded yet.
