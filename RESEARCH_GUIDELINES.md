# RESEARCH_GUIDELINES

Rules for every research session and every research subagent.
This file is self-contained: a new session or agent should be able to start from this file plus `PROJECT.md`.
Read `PROJECT.md` first for the goal and scope.
Read `AREAS.md` for the area list and `STATUS.md` for where work stands.

## 1. Purpose of the research phase

Gather and document as broadly as possible.
Do not draw conclusions, rank, recommend or decide.
Do not write code or design anything.
Do not bake in system assumptions (OS, language, scanner, materials, architecture).
Analysis comes after the research phase.
The output is a corpus that a later design process can start from.
That process might start from an algorithm pipeline and only later pick libraries.

## 2. Phases

- Phase 0 — domain, standards, physics: FAI processes, GD&T dialects, input and output formats,
  metrology and uncertainty frameworks, CT standards, X-ray physics and material limits,
  reference artefacts, defect taxonomies, reproducibility and archival concepts.
- Phase 1 — theoretical algorithm research.
  Algorithms are documented through the papers that describe them.
  Include algorithms that have never been implemented.
  Do not limit the search to software that already exists.
- Phase 2 — search for open-source apps and libraries.
  Record facts and stated constraints only; evaluation comes later.

Each phase runs in stages (passes) so the user can budget tokens between them.
A session works on one phase, or on a stated subset of areas.

Restructure (user decision 2026-11-11): Phase 0 is frozen after batch B6.
Phase 1 and Phase 2 are replaced by focused tracks T00–T12 in `AREAS.md`, organised around a data-level ladder (D0–D5:
what a CT system may output) and a stage map (A–S: every processing stage between that data and the results).
A track mixes algorithm research and, in T10–T11, open-source tool survey; each track is a single bounded pass.
Track folders use the same layout as area folders: `areas/<TRACK>/` (e.g. `areas/T01/`).

## 3. Scope

In scope:
- Industrial X-ray CT of inanimate engineered objects:
  metals (light to very heavy), polymers (filled and unfilled), elastomers, thermosets, ceramics, glass,
  composites, foams, multi-material parts, inserts and overmoulding, assemblies, electronics and similar.
- Any manufacturing process whose parts can be scanned.
- Lab-based cone-beam and fan-beam X-ray CT, including helical scanning and laminography.
- Methods from adjacent fields where they transfer:
  CMM metrology, optical 3D scanning and point-cloud GD&T (the point cloud may come from any source),
  general computer vision, materials-science tomography, NDT.
- Sources in every language.
  Cite the original, and translate into English in our notes.

Out of scope:
- Medical, dental, veterinary, living tissue, plant and biological research
  (unless a method is purely mathematical and transfers; record why it transfers).
- Synchrotron-only methods.
  A method first shown on synchrotron data is in scope if it applies to polychromatic lab sources;
  note that.
- Commercial software documentation of any kind (see § 4).

## 4. IP rules

The project works from public-domain and freely available knowledge and respects IP law.
When in doubt, exclude, and log the exclusion (§ 9.4).

### 4.1 Copyright categories (tag every source with one)

- `PD` — public domain.
  Examples: US federal government works (NIST, NASA, DOE/OSTI, DTIC public release), works whose copyright expired,
  works the author dedicated to the public domain (CC0).
- `OL:<licence>` — open licence, e.g. `OL:CC-BY-4.0` or `OL:CC-BY-NC-ND-4.0`.
  Still copyrighted; reuse is granted under the stated terms.
- `FR` — free to read, all rights reserved.
  Examples: most arXiv papers, theses, university repository copies, author manuscripts.
- `PW` — paywalled (purchase or subscription).
- `RW` — registration wall (login, account, API key or email required).
- `BW` — bot wall (blocks automated access but a human with a browser can read it).

How we use each category:
- Copyright protects expression, not ideas, methods or facts.
- We read a source and write notes about its ideas in our own words.
- Never copy long verbatim passages.
  A short quotation (one sentence) is allowed only if it is essential, and must be marked and cited.
- Paraphrase abstracts; do not paste them.
- Downloaded copies are for local research only.
  They are never committed, never redistributed, and are deleted when research ends.
- `PW`, `RW` and `BW` sources are not read by agents.
  Record them by citation and add them to the access lists (§ 9.5, § 9.6).

### 4.2 Patents (excluded completely)

- Do not search patent databases, and do not use any patent document as a source.
- Do not mention or reference patents anywhere in the research files.
- If a source states that a method is patented or otherwise restricted,
  leave out that source and that method entirely.
  Do not describe, name or summarise the method anywhere.
- Log the excluded source in the exclusion log (§ 9.4) by identifier only, with reason `ip-restricted`.
  Do not name the method or the patent.
- A statement that a method is not restricted, or can be implemented and used freely, is not a restriction statement.
  Widely implemented open formats and methods (e.g. DEFLATE, RFC 1951, and the formats built on it) are included (user decision 2026-11-10).
  Non-local means denoising is included on the same basis (user decision 2026-11-12); the source that itself carries the restriction notice stays excluded.
- A source whose reference list cites items of the excluded class, but which itself states no restriction, is not excluded on that ground (user decision 2026-11-12).
- Only the source's own statement triggers exclusion. A search result that shows a restricted item on a similar topic does not exclude a source; ignore such results (user decision 2026-11-13).
- A licence that limits the authors' code (e.g. "research use only") does not exclude the paper that publishes the algorithm; record the paper and note that the code is not usable (user decision 2026-11-13).
- Later design phases work only from the research collected here.

### 4.3 Commercial-origin material

- Forbidden: commercial software manuals, help pages, white papers, application notes, product pages,
  webinars, marketing, vendor blogs, vendor forum answers about their products, feature lists.
- Allowed: publications by people employed by companies (peer-reviewed papers, conference papers, theses, standards work),
  if they were made public without conditions beyond standard copyright.
- If a paper only mentions that a commercial product was used, record that as a fact.
  Do not record or infer how that product works internally.
- Exclude any source that describes the internal workings of a specific commercial product.

### 4.4 Use restrictions

- Exclude and log any source whose terms go beyond standard copyright and could restrict our use:
  "personal use only", "internal use", "confidential", "proprietary", "not for commercial use of the information",
  a trademark or proprietary-information notice restricting use, or a "do not use for AI or text mining" notice.
- NC (non-commercial) and ND (no derivatives) licences restrict reuse of the text, not of the ideas.
  Include such sources with the `OL:` tag.
  Our paraphrased notes are not redistribution of the text.
- Terms that only forbid reproducing, translating or republishing the text (e.g. the JCGM documents) are tagged `FR`;
  reading the text and paraphrasing the methods is allowed.
- A copy-protected (DRM) document whose notice forbids electronic processing is excluded (`use-restriction`),
  even when it is free to read; the orchestrator lists it in `PAYWALLED.md` under "Human-read only".
- Publishers' AI-use bans: ASTM (store and astm.org) and IPC (2024 AI statement) prohibit using AI on their standards
  and related material. Record ASTM and IPC standards by designation, title and edition only; do not read their store
  pages, previews or texts (`use-restriction`). The orchestrator lists them in `PAYWALLED.md` as human-read only.
- A plain copyright line on a copy (e.g. "(c) 2019 by ASME") is standard copyright; a terms-of-use or personal-use stamp is a use restriction (orchestrator ruling 2026-11-13).
- Accepted-manuscript and repository terms count too: Springer Nature accepted-manuscript terms (academic research only,
  no commercial use) and repository notices such as "private study or research" trigger `use-restriction`.
  Repository footers that reserve text and data mining or AI use (seen on DTU Orbit and Huddersfield Pure) apply to items
  that lack their own open licence; an item's own open licence (e.g. CC BY) governs that item.
- PTB Open Access Repository (`oar.ptb.de`): check each record's rights field (`DC.rights` meta tag) before downloading.
  Items marked "personal/private use only" or "nur zum eigenen persönlichen Gebrauch" (most PTB-Mitteilungen, PTB-Berichte and
  DCC-Conference proceedings) are excluded (`use-restriction`); DKD documents there are CC BY-NC-ND and usable.
  Apply the same check to any repository that shows a per-item rights statement.
- Joint ISO/ASTM standards are treated like ASTM standards (designation, title and edition only); user decision 2026-11-09.
- Open-source code repositories that implement an IPC or ASTM data standard (e.g. an IPC-2591 CFX SDK) may be read under § 4.5,
  following their own licence; the standard's text itself stays designation-only (user decision 2026-11-09).
- VDI guidelines are subject to the licensing conditions in the VDI notices: read only VDI's public contents previews
  and documents VDI publishes free of charge.
- Use only lawful copies.
  Full texts of paywalled standards or papers found on document-sharing sites, unofficial reposts
  or servers not authorised by the publisher are excluded (`grey:unauthorised copy`), even when public.

### 4.5 Open-source code

- Agents are encouraged to read OSS source code to find out what algorithm is actually implemented.
- Record the licence (SPDX id and the path of the licence file) and any extra terms (CLAs, notices, additional conditions).
- If a repository has no licence, it is not open source.
  Record it as `licence: none (all rights reserved)`.
  Do not read its code beyond the README.
- Credit authors in every note that describes their code.

## 5. Access rules

- Do not use any service that requires an identity: no accounts, no API keys, no email address
  (not even an email address for a "polite pool").
  Add such services to `PAYWALLED.md`.
- Never get around a paywall, bot wall, CAPTCHA, rate limit or login.
  Do not change the user agent or headers, use proxies or mirrors meant to dodge blocks,
  or use shadow libraries (Sci-Hub, LibGen, Anna's Archive and similar).
  If a site blocks access (HTTP 401/403/429, CAPTCHA, a login page), stop, log it,
  and add free-to-read items to `MANUAL_DOWNLOADS.md`.
- Legitimate alternative copies are fine and encouraged:
  an author's accepted manuscript in an institutional repository, arXiv, HAL, Zenodo, or the author's university page.
  Cite the published version and note which copy was read (`read-copy:`).
- Respect `robots.txt` and published rate limits.
  Read a service's `robots.txt` before the first scripted call to it, and log the check.
  Known disallowed paths (checked 2026-11-10): CyberLeninka `/api/`, `/search`, and article PDF paths (article HTML pages are allowed);
  J-STAGE `/*_pdf` (article landing pages are allowed; PDFs are not fetched by script); HAL API `/search/`, `/*/search/`, `/ref/`, `/oai/`.
  NUSL `/*export*`, `/*files*`. A `robots.txt` that disallows AI agents by name (e.g. sciengine.com) is treated as an AI-use reservation: do not fetch.
  Checked 2026-11-11: NCBI E-utilities (`eutils.ncbi.nlm.nih.gov`) disallows everything (`User-agent: * Disallow: /`); do not use efetch or esearch.
  PMC article HTML pages (`pmc.ncbi.nlm.nih.gov/articles/`) are allowed. koreascience.kr disallows `*.pdf`; sciencejournals.ru PDFs redirect to a disallowed `/cgi/` path;
  JSA webdesk disallows `/pdf/preview/` (`/preview/pre_jis_*.pdf` is allowed). AI agents named in `robots.txt` (do not fetch): open.fau.de, repositorio-aberto.up.pt,
  journals.library.ualberta.ca, journals.rcsi.science, zaguan.unizar.es, science.lpnu.ua, deepblue.lib.umich.edu (checked 2026-11-11), researchsquare.com (checked 2026-11-12), publishup.uni-potsdam.de, www.ptb.de (oar.ptb.de has no such rule), wrap.warwick.ac.uk (all checked 2026-11-13), gricad-gitlab.univ-grenoble-alpes.fr (checked 2026-11-16).
  German National Library deposits (d-nb.info; robots.txt allows all) can carry open-access copies of papers from walled publishers (found by T09, 2026-11-13).
  Express text-and-data-mining reservation in `robots.txt` (do not fetch): degruyter.com (§ 44b UrhG; checked 2026-11-11).
  Machine-readable TDM reservation (`/.well-known/tdmrep.json` with `"tdm-reservation": 1`; do not fetch): tandfonline.com, cambridge.org (checked 2026-11-13), link.springer.com
  (Springer Nature policy requires consent for all TDM purposes; checked 2026-11-12). Earlier Springer-derived entries kept with a correction line in each affected log (user decision 2026-11-13).
  After `robots.txt`, also request `/.well-known/tdmrep.json` on its own for each new publisher host; a reservation there means do not fetch.
  Repository-level TDM reservation or commercial-use stamp (do not fetch): DTU Orbit (orbit.dtu.dk; checked 2026-11-12); ULiège MatheO (stamp inside each PDF; 2026-11-13). Captcha walls: opg.optica.org; PMC after a few article pages.
  OpenAlex has a daily request budget (HTTP 429 when used up); fall back to Crossref and repository searches.
  export.arxiv.org disallows all paths (use arxiv.org/pdf at its crawl delay of 15 s). A block aimed only at other named crawlers, or a crawl delay, is not a reservation (e.g. ndls.org.cn blocks only Bytespider and YisouSpider: allowed; user decision 2026-11-11).
  Send the `robots.txt` request on its own and read it before any other request to that host; after a redirect to a new host, check that host too.
  Make requests one at a time, not in large parallel bursts.
- GitHub is read-only.
  - Never write to GitHub in any way:
    no push, fork, star, watch, issues, PRs, comments, releases, gists, or changes to the user's account,
    repositories or projects.
  - `gh` is used only for `gh repo clone`; every other `gh` subcommand is denied in `.claude/settings.json`.
  - Anonymous reads are allowed: github.com pages through WebFetch, unauthenticated `curl` to the REST API
    (`https://api.github.com/...`, limited to 60 requests an hour), `raw.githubusercontent.com`,
    and release assets.
  - Clone whatever is needed into `clones/<host>__<owner>__<repo>/`.
    A partial clone keeps the full history but downloads only the files you check out:
    `gh repo clone <owner>/<repo> clones/github.com__<owner>__<repo> -- --filter=blob:none`
    A full clone is fine when needed.
  - Download large binaries, datasets or release assets when the research needs them, into `data/` (git-ignored).
  - Get activity, tags and licence from the local clone (`git log`, `git tag`, licence file)
    to save the API rate limit.
  - `git -C` is denied; run git inside a clone with `cd`, e.g. `cd clones/<dir> && git log --since=...`.
  - `git push` is denied, and so is every other write.
- Other forges (GitLab, Codeberg, SourceForge, Bitbucket, Gitee and others): read-only.
  Anonymous `git clone` into `clones/` and reading their public web pages with WebFetch are allowed.
- WebFetch returns a model summary, not the raw page.
  When exact text matters, save the page with `curl` to `library/<slug>.html` and extract the text locally.

### 5.1 Search services known to work without an identity (tested 2026-11-08)

- OpenAlex API (`api.openalex.org`) — metadata, citation graph (`cites:`, `cited_by`), open-access locations.
- Crossref API (`api.crossref.org`) — metadata, references where deposited.
- arXiv API (`export.arxiv.org/api/query`).
- Zenodo (`zenodo.org/api/records`), HAL (`api.archives-ouvertes.fr`), DOAJ (`doaj.org/api`).
- OSTI.gov (`www.osti.gov/api/v1/records`) — US DOE reports, `PD`.
- J-STAGE (`api.jstage.jst.go.jp/searchapi/do`) — Japanese journals; landing pages only, its `robots.txt` disallows `/*_pdf`.
- PyPI JSON API, conda-forge (`api.anaconda.org`).
- GitHub anonymous REST API and web pages; `gh repo clone`.
- WebSearch and WebFetch tools (general discovery; WebFetch returns a model summary, not raw text).

Found by agents in Phase 0 batch B1 (2026-11-08):
- Slovak government standards portal API (`normy.normoff.gov.sk/api/standard/?name=...`; `robots.txt` allows it):
  scope text, edition, adoption and replaced editions for EN/ISO standards; free preview PDFs at `/norma/<id>/nahlad`.
- NCBI efetch: withdrawn 2026-11-11; its `robots.txt` disallows all paths (see § 5). Use PMC article HTML pages instead.
- UNT End-of-Term web archive: raw archived files through `id_` URLs.
- eCFR API: needs an `Accept-Encoding` compression header.
- PTB GitLab: `gitlab1.ptb.de` redirects to a login page; the `gitlab.com/ptb` mirror is open.
- `openstd.samr.gov.cn` lists GB/T standards, but its detail pages return an empty body to curl.
- JSA webdesk and JISC (Japan) were down for maintenance on 2026-11-08 (JSA said it would reopen on 2026-11-11).

Found by agents in Phase 0 batch B2 (2026-11-08):
- Work without walls: euspen knowledge base (open PDFs), BIPM KCDB final reports, PTB OAR (`oar.ptb.de`),
  BAM OPUS (`opus4.kobv.de/opus4-bam`), Fuji Press IJAT open-access PDFs, EURAMET project-page downloads,
  CCSDS, OIML, PIC/S, gov.uk, loc.gov, W3C, rfc-editor.org, swhid.org, Copernicus, OSF, Springer open-access PDFs (withdrawn 2026-11-12: TDM reservation, see § 5).
- OpenAlex anonymous search was paused or out of its shared daily budget for most of B2 (HTTP 429; the notice asks for a key,
  which needs an identity). Lookups by DOI kept working; use Crossref, HAL, Zenodo and OSF as fallbacks.
- JSA webdesk (JIS previews) was still in maintenance; retry after 2026-11-11.

Found by agents in Phase 0 batch B3 (2026-11-09):
- Work without walls: czasopisma.pan.pl (Metrology and Measurement Systems), iris.inrim.it, re.public.polimi.it,
  research.chalmers.se, sv-jme.eu, tsapps.nist.gov, asme.org `getmedia` front-matter PDFs (tables of contents),
  din.de table-of-contents downloads, iTeh and EVS standard previews, ECSS document downloads, ETSI and W3C specifications,
  BIPM SI Digital Framework and admin-shell-io repositories on GitHub.
- OpenAlex anonymous search worked for some agents and was paused for others; keep Crossref as the fallback.

Found by agents in Phase 0 batch B4 (2026-11-10):
- Work without walls: PMC (efetch withdrawn 2026-11-11, see § 5; use PMC article HTML pages), J-STAGE landing pages (PDF paths are disallowed by `robots.txt`),
  HAL theses, OSTI reports, Library of Congress format-description pages, CCSDS documents, WRAP (Warwick) CC BY items (withdrawn 2026-11-13: robots.txt names AI agents).
- OpenAlex anonymous use has a daily budget (HTTP 429 after many forward-citation steps); continue with Crossref.
- WebSearch can fail on the account spend limit; agents continued with OpenAlex and Crossref.

Found by agents in Phase 0 batch B5 (2026-11-10):
- Work without walls: DNB SRU catalogue, Biblioteka Nauki OAI endpoint (returns the rights field), CTU DSpace REST API, NUSL record pages (not `/*export*` or `/*files*`, disallowed by `robots.txt`),
  BDTD VuFind API (Brazilian theses), search.napstic.cn (Chinese abstracts only), digilib.k.utb.cz, webthesis.biblio.polito.it,
  kais99.org, Dialnet search pages, KSSN handbook pages, Bureau Veritas rule notes; koreascience.kr via WebFetch only (curl gets no answer).
- Blocked or failing: JSA webdesk and JISC search (maintenance / 502 on 2026-11-10), theses.cz (proof-of-work), SciELO search (403), prs.pl (403),
  rheinmetall.com (403), Zagreb FSB repository (418 robot check), CNKI/Wanfang full texts, Russian standards portals (no connection),
  law.go.kr API (key needed); OpenAlex and late in the day Crossref returned 429.

Found by agents in Phase 0 batch B6 (2026-11-11):
- Work without walls: std.samr.gov.cn (GB/T search, detail pages and catalogue JSON; better than openstd), JSA webdesk `/preview/pre_jis_*.pdf`,
  kssn.net search list, DGZfP annual-meeting and seminar hosts (`jt20xx.dgzfp.de/Portals/`, `seminare.dgzfp.de`; CC BY-ND papers that NDT.net blocks),
  theses.hal.science and cea.hal.science record pages, repositum.tuwien.at, earchive.tpu.ru bitstreams, mediatum.ub.tum.de, dspace.vut.cz REST API,
  lim.bntu.by, oa.tib.eu, dakks.de, gov.br (`/@@download/file`), BOE, archives.go.kr, bsi.bund.de, cines.fr, AFNOR product pages, digilab.ptb.de TemaTres API,
  dergipark.org.tr, mechanik.media.pl, iris.inrim.it.
- Blocked or failing: wsjc.mat-test.com (timeouts), unit.aist.go.jp and vm.vniiftri.ru (no connection), cttacn.org.cn, researching.cn and yznkxjs.xml-journal.net (JS or captcha),
  czasopisma.pan.pl (load check), katalog.lib.cas.cz (Anubis), vufind.lib.tpu.ru and francearchives.gouv.fr (challenge pages), files.dnb.de (no DNS from the shell),
  gostinfo.ru (dynamic pages), td-j.ru (robots.txt shows defacement text; host looks compromised, do not fetch).
- Repository footer reserving TDM and AI training: pure.unileoben.ac.at.

Known problems:
- Bot walls (403 or challenge pages) seen in B1: iso.org, webstore.ansi.org, sciencedirect.com, mdpi.com,
  iopscience (serves some PDFs, then HTML), EDP Sciences, journals.pan.pl, journals.sagepub.com, europepmc.org PDFs,
  iaqg.org, everyspec.com.
  For ISO standards, use national store pages, ISO committee pages and the Slovak portal instead.
- Semantic Scholar API: rate-limited (HTTP 429) without a key; a key needs registration → `PAYWALLED.md`.
- NDT.net (iCT, DIR, WCNDT, ECNDT proceedings): returns 403 to automated clients → `BW`.
- More bot walls seen in B2: journals.iucr.org PDFs, Wiley, IOS Press, nature.com, iopscience (captcha), eScholarship,
  Southampton eprints, Nottingham worktribe, Heidelberg archive (Anubis), DTU Orbit files, CORE downloads, Hrčak,
  Cranfield DSpace, Huddersfield Pure, kclpure.kcl.ac.uk, peerj.com, mrforum.com, projekte.ffg.at, shop.ipc.org.
- University of Padova repository files need a university login → `RW`.
- More bot walls seen in B3 and B4 are listed in `PAYWALLED.md` § Services that block automated access.
  Look for author copies elsewhere; otherwise add to `MANUAL_DOWNLOADS.md`.
- Unpaywall needs an email → not used.
- Agents should try other services (national libraries, thesis portals, regional databases)
  and record what works in their area log.

## 6. Source quality tiers

- `T1` — standards, peer-reviewed journal articles, reports from national metrology institutes
  (NIST, PTB, NPL, METAS, LNE, INRiM, NMIJ, KRISS, NIM and others), EURAMET/EMPIR project outputs.
- `T2` — peer-reviewed conference papers, doctoral theses, government technical reports, books.
- `T3` — preprints, master's theses, lecture notes and course material, workshop slides, non-peer-reviewed reports.
- `T4` — Wikipedia, blogs, forums, Q&A sites, personal pages.

Rules:
- Start broad: lower-tier sources are good for discovering terms and leads.
- When a higher-tier source covers the same content, replace the lower-tier entry:
  delete it from the sources file and log `supplanted-by <slug>` in the area log.
- Keep a lower-tier source only if it adds something the higher-tier sources do not.

## 7. Files and naming

Layout (paths relative to the project root):
```
README.md  PROJECT.md  RESEARCH_GUIDELINES.md  AREAS.md  STATUS.md      shared docs (§ 7.1)
PAYWALLED.md  MANUAL_DOWNLOADS.md                                       access lists (§ 9.5, § 9.6)
areas/<AREA>/                                                           one folder per research area (§ 7.2)
overviews/P<n>.md                                                       phase overviews, layer L4 (§ 10)
wiki/                                                                   reading layer for GitHub, built from the record (wiki/about/writing-rules.md)
scripts/wiki.py                                                         generator and link checker for wiki/
library/                                                                downloads and text caches (§ 7.3), git-ignored
data/                                                                   large binaries, datasets, release assets, git-ignored
clones/                                                                 cloned repositories, git-ignored
```
New subdirectories may be added when they help; record them here and in `README.md`.

### 7.1 Shared files (owned by the orchestrating session; subagents do not edit them)

- `README.md` — terse index of the folder.
- `PROJECT.md` — requirements.
- `RESEARCH_GUIDELINES.md` — this file.
- `AREAS.md` — the living list of areas, with status and saturation.
- `STATUS.md` — phase status, run plan, session log, next steps.
- `PAYWALLED.md` — paywalled, registration-walled and bot-walled resources, ranked by cost/benefit.
- `MANUAL_DOWNLOADS.md` — free-to-read items the user should fetch by hand, ranked.
- `overviews/P<n>.md` — phase-level summary (summary layer L4).

### 7.2 Per-area folder `areas/<AREA>/` (owned by the agent working on that area)

`<AREA>` is the area id from `AREAS.md`, e.g. `P0-07`.

- `sources.md` — one entry per source (layer L1, § 8.1, § 8.2 or § 8.3).
- `digest.md` — pass state and area overview (L3) at the top, topic digests (L2) below.
- `log.md` — permanent provenance log (§ 9.1).
- `excluded.md` — temporary exclusion log (§ 9.4); deleted when research ends.

Cross-area searches use globs such as `areas/*/sources.md` and `areas/*/excluded.md`.

### 7.3 Downloads and caches in `library/` (temporary, git-ignored, deleted when research ends)

- Slug: `shorttitle_firstauthor_year`.
  - `shorttitle`: 2–6 meaningful words, lowercase, ASCII, joined with hyphens.
  - `firstauthor`: family name, lowercase ASCII (transliterate).
  - Examples: `ct-dimensional-metrology_kruth_2011`, `beam-hardening-correction_herman_1979`.
  - On a collision, append `-b`, `-c` and so on.
- The slug is also the source id used in every file.
- `library/<slug>.pdf` — downloaded document.
- `library/<slug>.txt` — extracted text (`pdftotext -layout`, or `mutool draw -F txt` as a fallback).
- `library/<slug>.ocr.pdf` — OCR'd copy when the PDF has no text layer (`ocrmypdf -l <langs>`).
- `library/<slug>.html` — saved web page when there is no PDF.
- `library/<slug>.en.md` — full English translation, only when needed to avoid repeated work.
- `data/` — large binaries, datasets and release assets; name subfolders by slug or project name.
- `clones/` — cloned repositories (§ 5).

Download procedure:
1. Before downloading (not just before including), check that `library/<slug>.pdf` does not already exist,
   and grep `areas/*/sources.md` and `areas/*/excluded.md` for the DOI, title and URL.
   Never download or read an item another area has excluded.
2. Download to `library/<slug>.pdf.part`, check it with `pdfinfo` (it may really be an HTML paywall page),
   then rename it to `library/<slug>.pdf`.
3. Extract the text once to `library/<slug>.txt`, so other agents can read the text instead of the PDF.
4. Record the source of the download in the entry (`read-copy:`) and the log.

## 8. Entry templates

The values shown are placeholders.
Leave a field out if it does not apply; write `unknown` if it applies but is not known.

### 8.1 Literature source entry (Phases 0 and 1)

```
### <slug>
- cite: Family, G.; Family2, G. (Year). Title. Venue Vol(Issue):pages. doi:10.xxxx/yyyy
- title-orig: <original-language title, if not English>
- lang: <ISO 639-1 code>
- type: journal | conference | thesis-phd | thesis-msc | report | standard | book | chapter | preprint | web | course | forum
- tier: T1 | T2 | T3 | T4
- copyright: PD | OL:<licence> | FR | PW | RW | BW
- read-copy: <URL actually read> (<publisher version | AAM | preprint | thesis repository>)
- found: <YYYY-MM-DD> <service> "<query or snowball step>"
- areas: <AREA>, <AREA>
- stages: <stage ids from AREAS.md, e.g. I, Q>  (track entries)
- data-levels: <D0–D4 levels the method needs or applies to, e.g. D2–D3>  (track entries)
- summary: <2–5 lines, own words: the problem addressed and the contribution>
- concepts: <terms, algorithm names, model names; include original-language terms>
- inputs/outputs: <what the method or concept consumes and produces>
- materials/conditions: <materials, voxel sizes, energies, part types, as stated>
- reported-results: <accuracies, uncertainties, limits, as stated, with conditions; attributed, not judged>
- stated-limitations: <limitations as stated by the authors>
- training-data: <only for learned methods: what data, how much, labels needed>
- implementations-mentioned: <code links or names given in the source>
- follow-up: <DOIs or slugs of references or citing works worth chasing>
```

### 8.2 Standard entry (Phase 0; most are `PW`)

```
### <slug>
- cite: <Body> <Number>:<Year> <Title> (edition, status: current | withdrawn | draft)
- copyright: PW | FR | PD
- scope: <own-words scope, from the publicly visible abstract or preview>
- governs: <which process step or quantity it governs>
- related: <superseded or superseding standards, national equivalents>
- source-of-info: <URL of the public abstract or preview page>
- purchase: <seller, price as shown, date checked>
```

### 8.3 Software entry (Phase 2)

```
### <name>
- url: <project URL>; repo: <repository URL>; clone: clones/<dir> (if cloned)
- what: <1–2 lines, own words>
- licence: <SPDX> (file: <path>); extra-terms: <CLA, notices, additional conditions, none>
- version-checked: <version or commit> on <YYYY-MM-DD>; first-release: <year>; last-activity: <YYYY-MM-DD>
- language/runtime: <...>; build: <...>
- interfaces: CLI | library (<language bindings>) | GUI | service | Fiji plugin | ...
- os: <stated platforms>; hardware: <GPU API (CUDA, OpenCL, Vulkan, Metal, SYCL), RAM/VRAM notes, as stated>
- dependencies-of-note: <heavy or constraining dependencies>
- packaging: <PyPI, conda-forge, Nix, Guix, Spack, Debian, Homebrew, container image, none>
- reproducibility: <lock files, pinned dependencies, reproducible-build notes, known obstacles>
- io-formats: <formats read and written>
- algorithms: <algorithms implemented, linked to Phase 1 slugs where known; from code or docs>
- training-data: <whether it needs training or pretrained weights; weight licence>
- pipeline-stages: <stages it could contribute to; descriptive, not evaluative>
- stated-constraints: <limits stated by the project>
- found: <YYYY-MM-DD> <service> "<query>"
```

## 9. Logs and lists

### 9.1 Provenance log (`areas/<AREA>/log.md`, permanent)

One line per event, appended in time order:
```
<YYYY-MM-DD> | <agent-id> | <service> | <query, snowball step or URL> | <hits> | <action and slugs>
```
Actions: `included`, `excluded`, `supplanted-by`, `blocked:<PW|RW|BW|429|403>`, `no-new`, `dup`, `correction`.
Start each session's block with a line naming the pass and the agent.
The log is append-only: never delete or edit earlier lines.
To correct or withdraw an earlier line, append a `correction` line that refers to it.
This log is the clean-room audit trail and must be kept even after the temporary files are deleted.

### 9.2 Snowballing

- Backward: the references of included sources (Crossref `reference`, OpenAlex `referenced_works`).
- Forward: works citing included sources (OpenAlex `filter=cites:<id>`).
- Log every snowball step.

### 9.3 Saturation

- Each area runs in passes:
  1. seed — reviews, surveys, standards, doctoral theses, textbooks, glossaries;
  2. snowball — backward and forward citations;
  3. language sweeps — German, Chinese, Japanese, Korean, French, Italian, Russian, Polish, Czech, Spanish, Portuguese,
     and any other language the leads point to;
  4. gap fill — topics named in sources but not yet covered.
- An area is saturated when the last ten distinct queries or snowball steps returned almost nothing new and relevant
  (under about 10 % new).
- Record the saturation state and the evidence for it in the area digest and in `AREAS.md`.

### 9.4 Exclusion log (`areas/<AREA>/excluded.md`, temporary)

One line per excluded item, so that no other agent tries to include it again:
```
<slug or DOI or URL> | <reason: ip-restricted | commercial-doc | use-restriction:<text> | out-of-scope:<why> | grey:<why>> | <date>
```
Do not record any content from an excluded item.
For `ip-restricted`, record only the identifier and the reason code; do not name the method or the restriction.
Grep every `areas/*/excluded.md` before including a new source.

### 9.5 Access-blocked items

In the area log, mark them `blocked:PW`, `blocked:RW` or `blocked:BW`, with the citation and a one-line reason why the item matters.
Also give an importance hint: how many corpus sources cite it, whether it is a primary standard,
whether there is no free alternative.
The orchestrator compiles these into `PAYWALLED.md` (resources and services) and `MANUAL_DOWNLOADS.md` (free-to-read items).

### 9.6 Ranking in `PAYWALLED.md` and `MANUAL_DOWNLOADS.md`

Rank by benefit per unit of cost, and state the inputs to the ranking.
Benefit considers how often the corpus cites it, how many areas it touches, whether it is a primary standard
or definition, whether there is no free alternative, and its tier.
Cost considers price, registration burden and access restrictions.
This ranking is the only judgement allowed during research; it concerns access, not technical merit.

## 10. Summary layers

- L1 — source entry (§ 8).
- L2 — topic digest: groups sources by topic and cross-references them.
  Example: "beam hardening correction: linearisation [a, b], iterative polychromatic [c, d], dual-energy [e]".
- L3 — area overview at the top of `areas/<AREA>/digest.md`: the topics, coverage, gaps, open questions,
  saturation state and terminology (including original-language terms).
- L4 — phase overview (`overviews/P<n>.md`), written by the orchestrator.

Digests may group, cluster, cross-reference, list gaps and list open questions.
Digests must not rank, recommend, judge fitness or pick winners.
Report numbers as the sources state them, attributed and with their conditions.

## 11. Translation

- Keep the original-language citation and title; add an English title.
- Write notes in English.
- Write a full translation (`library/<slug>.en.md`) only when several agents or areas will need the details.
  Mark it as a machine translation by the model, with the date.
- Collect original-language technical terms in the digest's terminology section to help later searches.

## 12. Tools available locally (checked 2026-11-08)

`pdftotext`/`pdfinfo` (poppler 26.11), `mutool` 1.28, `qpdf` 12.4, `ocrmypdf` 17.13,
`tesseract` 5.5 with all language packs, `exiftool` 13.55, `pandoc` 3.13, `python3` 3.13, `curl`, `jq`, `git`, `gh`.
`uv` is not working (broken pyenv shim) and is not needed for research.
The Bash tool cannot run a foreground `sleep`; pace requests by working through results between calls.
Throwaway helper scripts (download loops, JSON filters) are research tools, not project code.
Keep them outside the project, in a per-area subfolder of the session scratchpad (e.g. `<scratchpad>/<AREA>/`),
so parallel agents do not overwrite each other's scripts.

## 13. Orchestration

- Subagents run on the model chosen per task in § 13.0.2 (user decision 2026-11-11), not by default on the session model.
- The orchestrating session reads `STATUS.md` and `AREAS.md`, picks areas for the pass, and launches subagents.
- One subagent per area per pass; areas can run in parallel.
- Subagents write only to their own `areas/<AREA>/` folder and to `library/`, `data/` and `clones/`.
- At the end of a pass the orchestrator:
  - checks the area folders for rule violations (§ 4) and duplicates across areas;
  - compiles `PAYWALLED.md` and `MANUAL_DOWNLOADS.md`;
  - updates `AREAS.md` (status, saturation, new areas proposed by agents);
  - writes or updates `overviews/P<n>.md`;
  - updates `README.md` and `STATUS.md`;
  - may commit the markdown files to git as a checkpoint (never relied on).
- New areas proposed by agents go into `AREAS.md` as `proposed`, with the reason.

### 13.0 Running until tokens run out

Research continues until the session's token budget runs out, then resumes in a later session.
Work is arranged so an interruption at any moment loses very little:
- Strictly serial: one subagent at a time (user decision 2026-11-11, replacing the limit of 2 from 2026-11-09).
  Parallel agents used the token budget up fast and then stopped mid-pass, losing context; they did not save time.
  Start the next track only after the previous one has finished and been checked.
- Each pass is bounded: a subagent finishes its pass and reports, rather than running open-ended.
  Thoroughness comes from many passes, not from long ones.
- Before launching a batch, the orchestrator marks its areas `active` in `AREAS.md`
  and records the batch in the run plan in `STATUS.md`.
- Checkpointing by subagents:
  - At the start of a pass, create `areas/<AREA>/` if needed and write a `pass-state:` line at the top of `digest.md`:
    `pass-state: <pass> in-progress since <YYYY-MM-DD> (<agent-id>)`.
  - Append the log line and the source entry as soon as each source is processed, not in a batch at the end.
  - Every ~10 sources, refresh a short `progress:` note under the pass-state line
    (what is done, what queries or leads remain).
  - At the end of the pass, set `pass-state: <pass> complete <YYYY-MM-DD>` and update the L3 overview.
- After each batch, the orchestrator does the § 13 end-of-pass steps and commits the markdown files.

### 13.0.1 Recovery in a new session

1. Read `PROJECT.md`, this file, `AREAS.md` and `STATUS.md`.
2. `grep -l 'in-progress' areas/*/digest.md` lists interrupted passes.
3. For each one, read the `progress:` note and the tail of `areas/<AREA>/log.md`,
   then relaunch that area with the same pass and the instruction to resume from the log.
4. Check `library/` for half-written downloads (`*.part`) and PDFs without a `.txt`; delete or finish them.
5. Update `STATUS.md`, then continue the run plan.

### 13.0.2 Model per task (user decision 2026-11-11)

Use the cheapest model that can do the task well; the orchestrator keeps judgement calls and synthesis.
- `haiku`: mechanical work with clear rules: rule and duplicate greps, checking for `.part` files and missing `.txt`,
  extracting blocked items from logs into draft access-list rows, metadata lookups by DOI, licence-file reading in clones.
- `sonnet`: research tracks T01–T11 (search, read, write entries, apply § 4 rules), and T00 (Phase 0 wrap-up from digests).
- `opus`: synthesis that weighs many sources at once (T12), and any § 4 judgement the orchestrator wants a second view on.
- The orchestrating session itself does short checks with its own tools (grep, git) instead of spawning an agent for them.
Pass `model` explicitly on every Agent call. Track briefings stay the same whatever the model.

### 13.1 Subagent briefing template

Paste this into the subagent prompt and fill in the angle brackets:

```
You are a research subagent for the project in the current working directory (the project root).
Read PROJECT.md and RESEARCH_GUIDELINES.md in full before doing anything; they are binding.
Write about the subject matter only: no names, accounts or local paths of the people running this project
in notes or search queries (authors' names in citations and literature queries are fine).
Your area: <AREA or TRACK> — <title>. Scope note: <scope line from AREAS.md; for a track: its stages and their algorithm families from the stage map>.
Pass: <seed | snowball | language sweep: <languages> | gap fill | track (one pass: seed plus targeted snowball, English first)>.
For a track: first read the Phase 0 digests named in the track row; record `stages:` and `data-levels:` in every entry (§ 8.1).
Your folder: areas/<AREA>/ (sources.md, digest.md, log.md, excluded.md).
Existing files for this area: <list or "none">. Read them first and do not duplicate entries.
<If resuming: "This pass was interrupted. Resume from the progress note and the tail of areas/<AREA>/log.md.">
Checkpoint as you go (§ 13.0): set pass-state first, write each entry and log line immediately,
refresh the progress note every ~10 sources. The session may end at any moment.
Before including any source, grep areas/*/sources.md and areas/*/excluded.md for its DOI or title.
Write only to areas/<AREA>/, and to library/, data/ and clones/ using the naming rules (§ 7.3).
Collect and document; do not rank, recommend or design. No code.
Stop when the pass is complete, or the area is saturated (§ 9.3), or after about <N> sources in this pass.
Finish by updating the L3 overview in areas/<AREA>/digest.md, then reply with:
counts (included / excluded / blocked / supplanted), saturation estimate, proposed new areas,
and the most important blocked items.
```
