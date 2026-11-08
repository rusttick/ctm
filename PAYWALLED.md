# PAYWALLED

Resources and services that need payment, registration or identity.
Ranked by benefit per unit of cost (`RESEARCH_GUIDELINES.md` § 9.6).
Benefit inputs: primary standard or definition, no free alternative, number of areas, citations in the corpus.
Cost inputs: price as shown on the date checked, registration burden.
Prices are as recorded by agents on 2026-11-08 and may differ between national stores.
Full per-item details (scope, related standards, sellers) are in the standard entries in `areas/*/sources.md`.

Updated after Phase 0 batch B1 (2026-11-08).

## Free registration (RW): low cost, high benefit

| rank | resource | cost | benefit |
|------|----------|------|---------|
| 1 | QIF 3.0 specification PDF (qifstandards.org/download) | name, org, email, newsletter consent | free counterpart of ISO 23952; the XSDs are already free (BSL-1.0); P0-03, P0-05 |
| 2 | DMIS 5.3 / ANSI/DMIS 105.3-2016 (qifstandards.org/download-dmis) | same form | primary DMIS spec; alternatives cost USD 125 or ISO 22093; P0-03, P0-05 |
| 3 | IAQG SCMH ch. 3.2, official 9102 Rev C guidance (scmh.iaqg.org) | free registration | official FAI guidance; P0-01 |
| 4 | Semantic Scholar API key | free registration | citation graph, higher rate limits |
| 5 | CORE API key | free registration | full text from institutional repositories |
| 6 | Unpaywall API | email address | finds legal open-access copies; OpenAlex partly covers this |
| 7 | IRIS portal (rail FAI guideline) | registration, probably | rail FAI practice; P0-01 |
| — | CNKI (China), CiNii API (Japan) | account or app id; CNKI often paid | regional literature; value known after language sweeps |

## Standards and publications (PW)

Ranked within this batch; cost is per item.

| rank | item | price seen | areas | why |
|------|------|------------|-------|-----|
| 1  | ASME B89.7.3.1-2001 (R2024) decision rules | USD 37 | P0-06 | cheapest primary decision-rule guide |
| 2  | ISO 14253-1:2017 GPS decision rules | SEK 1 250 | P0-06 | primary conformity rule for GPS |
| 3  | ISO 15530-3:2011 calibrated-workpiece uncertainty | SEK 1 097 | P0-06 | basis of CT uncertainty practice |
| 4  | ASME Y14.5.1-2019 mathematical definition of GD&T | USD 160–175 | P0-02 | only standardised math definition of GD&T |
| 5  | ISO 10303-242:2025 (STEP AP242 ed. 4) | about CHF 204 | P0-03 | primary semantic-PMI standard; CAx-IF practices are a partial free alternative |
| 6  | ASME Y14.45-2021 measurement data reporting | see ASME | P0-05 | only dedicated GD&T measurement-report standard |
| 7  | SAE AS9102C:2023 | about EUR 203 | P0-01, P0-05 | primary aerospace FAI; a free SJAC 9102C draft was read |
| 8  | AIAG PPAP 4th ed. | USD 177 | P0-01 | primary automotive approval; no free alternative |
| 9  | ISO 1101:2017, ISO 5459:2024, ISO 14405-1:2025, ISO 8015:2011, ISO 17450-1/-2 | see stores | P0-02 | core ISO GPS grammar and semantics |
| 10 | ASME Y14.5-2018 | USD 320–380 | P0-02 | primary US dialect |
| 11 | ISO/IEC 17025:2017 | see ISO | P0-05 | content of every lab report |
| 12 | ISO 14253-2:2011 (PUMA), ISO/TS 15530-4:2008 | SEK 1 737, SEK 1 250 | P0-06 | uncertainty procedure; simulation-based uncertainty |
| 13 | ISO 23952:2020 (QIF) | about CHF 227 | P0-03, P0-05 | covered by the free QIF 3.0 after registration |
| 14 | AIAG MSA-4, VDA 5 3rd ed. 2021 | USD 177; see VDA | P0-06, P0-01 | measurement-system capability |
| 15 | ISO 2692:2021, ISO 1660:2017, ISO 5458:2018 | see stores | P0-02 | MMR/LMR, profile, patterns |
| 16 | ISO 16792:2021, ASME Y14.41-2019 | see stores | P0-03 | model-based definition authoring |
| 17 | ISO 22514-7:2026, ISO 10012:2026, ISO/IEC 17020:2012 | see ISO | P0-06, P0-05 | process capability, measurement management, inspection bodies |
| 18 | Wilhelm, Hocken & Schwenke 2001 (CIRP keynote) doi:10.1016/S0007-8506(07)62995-3 | publisher | P0-06 | task-specific CMM uncertainty, about 200 citations |
| 19 | Requicha 1983 doi:10.1177/027836498300200403 | publisher | P0-02 | foundational tolerancing theory, about 390 citations |
| 20 | Lipman & Lubell 2015 doi:10.1016/j.cad.2015.04.002 | publisher | P0-03 | PMI conformance checking |
| —  | Other recorded PW items (ISO/TS 15530-1/-2, ISO 14253-5/-6, ISO 21748, ISO 5725, GB/T 1182, GOST R 53442, JIS B 0021, DIN 2769, ISO 10303-21, JT, PRC, IGES 5.3, GB/T 24734, VDA 4953, EN 10204, EN 10168, AP219, IATF 16949, ISO 13485, EN 9100, EN 9145, ISO 9001, ISO 22163, Srinivasan 2008, Quintana 2010) | | | see area logs |

## Human-read only

Free to read, but the terms forbid electronic processing, so agents cannot use them even if downloaded.

- VDA Band 2, 7th edition (2026), PPF/PPAP for the German automotive industry:
  https://vda-qmc.de/wp-content/uploads/2026/01/VDA-2_Gelbband_7.-Auflage-2025.pdf (P0-01, P0-05).

## Services that block automated access (BW)

iso.org, webstore.ansi.org, sciencedirect.com, mdpi.com, iopscience (partly), EDP Sciences, journals.pan.pl,
journals.sagepub.com, europepmc.org PDFs, iaqg.org, everyspec.com, NDT.net (iCT, DIR, WCNDT, ECNDT proceedings).
Their free-to-read items go to `MANUAL_DOWNLOADS.md`.
