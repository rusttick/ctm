# PAYWALLED

Resources and services that need payment, registration or identity.
Ranked by benefit per unit of cost (`RESEARCH_GUIDELINES.md` § 9.6).
Benefit inputs: primary standard or definition, no free alternative, number of areas, citations in the corpus.
Cost inputs: price as shown on the date checked, registration burden.
Prices are as recorded by agents on 2026-11-08 and may differ between national stores.
Full per-item details (scope, related standards, sellers) are in the standard entries in `areas/*/sources.md`.

Updated after Phase 0 batches B1–B5 (2026-11-10); B6; tracks T01–T06 (2026-11-13); tracks T07–T11 (2026-11-16).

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
| 8 | OpenAlex API key | free registration | anonymous search budget ran out or was paused in every B2 area; DOI lookups still worked |
| — | University of Padova repository (research.unipd.it) files | university login (SSO); not obtainable by registration | author copies of Carmignato/Zanini CT artefact papers; P0-09 |
| — | AdvanCT (EMPIR 17IND08) scan datasets on Zenodo | access request | CT scans of reference objects; P0-09, P2-13 |
| 9 | IOGP JIP33 specifications and Report 795 (idms.iogp.org/Documents/1147) | name, company, email | oil and gas quality and information requirements; P0-05, P0-01 |
| 10 | Science Data Bank deposit of Janzen & Heißelmann 2024 (scidb.cn) | registration | PTB DCC for coordinate metrology; P0-12 |
| 11 | CIRCABC D-CoC specifications (circabc.europa.eu group 5eaf2706-...) | EU login likely (API 401) | only specification for digital certificates of conformity; P0-12 |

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

## Standards and publications (PW), batch B2

Ranked within this batch; cost is per item. Slovak portal = normy.normoff.gov.sk/norma/<id>/.

| rank | item | price seen | areas | why |
|------|------|------------|-------|-----|
| 1  | ISO 17636-2:2022 digital radiography of welds (Slovak portal 137977) | EUR 26–37 | P0-08 | tube voltage against penetrated thickness by material (fig. 20); no free alternative |
| 2  | ISO 32543-1/-2/-3 focal-spot measurement (Slovak portal 141515, 142229, 142225) | EUR 13–22 each | P0-08 | current focal-spot standards, replace EN 12543-2/-4/-5 |
| 3  | ISO 6520-1:2007, ISO 5817:2023, ISO 10675-1/-2:2021 (Slovak portal 105111, 136834, 134441) | see portal | P0-10 | weld imperfection taxonomy, quality levels, RT acceptance levels |
| 4  | ISO/ASTM TR 52905:2023 AM defect classification and XCT trials, 170 pp (Slovak portal 137351) | see portal | P0-10, P0-07 | only AM defect standard with CT trials |
| 5  | VDI/VDE 2630-1.3, -2.1, -1.2, draft -2.2 (vdi.de/2630) | EUR 96–138 each | P0-07 | primary German CT acceptance and uncertainty guidelines; VDI licensing conditions apply, check before agent use |
| 6  | Kruth et al. 2011 CIRP keynote, doi:10.1016/j.cirp.2011.05.006 | publisher | P0-09, P0-07 | CT dimensional metrology review cited by nearly every CT source |
| 7  | ASME B89.4.23-2020 CT performance evaluation | price on request | P0-07, P0-09 | US CT acceptance test; NIST papers describe parts of it |
| 8  | EN 9300 LOTAR parts 003, 005, 100, 121 (Slovak portal 143261, 126292) | see portal | P0-11, P0-03 | aerospace long-term archiving of CAD/PMI; no free alternative |
| 9  | IEEE 754-2019 (standards.ieee.org/ieee/754/6210/) | see IEEE | P0-11 | floating-point arithmetic; ISO/IEC 60559 equivalent also PW |
| 10 | ISO/IEC 17043:2023, ISO 13528:2022 | see stores | P0-07 | proficiency testing; free EA and Eurachem guides were read |
| 11 | Carmignato 2012 CT Audit, CIRP Annals 61(1):491, doi:10.1016/j.cirp.2012.03.021 | publisher | P0-07 | first CT interlaboratory comparison, 164 citations |
| 12 | Casperson, Leinenbach, Martin 2025, DICONDE chapter, doi:10.1007/978-3-030-48200-8_6-1 | publisher | P0-04 | only review-type text on DICONDE |
| 13 | Withers et al. 2021 X-ray CT primer, doi:10.1038/s43586-021-00015-4 | publisher | P0-08 | broad CT physics primer |
| 14 | Herschel et al. 2017 provenance survey doi:10.1007/s00778-017-0486-1; Moreau et al. 2011 OPM doi:10.1016/j.future.2010.07.005 | publisher | P0-11 | main provenance survey and predecessor of W3C PROV; the only free copies have restrictive terms |
| 15 | Stolfi & De Chiffre 2016, CT tube for scale calibration, doi:10.1016/j.cirp.2016.04.069 | publisher | P0-09 | concurrent scale-calibration artefact |
| 16 | BDG-Richtlinie P 203 (CT porosity of Al/Mg/Zn castings) | no catalogue page found | P0-10 | only CT-native casting acceptance criterion found |
| 17 | ISO 15489-1:2016 records management; ISO 19005-4 PDF/A | SEK 1 250; SEK 1 958 | P0-11 | record management; archival PDF |
| 18 | EN 12681-1/-2:2017 founding RT (portal 126522); ISO 8785 (portal 80313) | see portal | P0-10 | casting RT; surface imperfections |
| —  | Other recorded PW items (ISO 12052:2026, ISO 14721:2025, ISO 16363:2025, ISO/IEC 18670:2025 — free equivalents exist; ISO 17636-1, ISO 5579, EN 12543-1/-3, ISO 19232-5, ISO 10042, ISO 13919, ISO 17635, ISO 18279, ISO 6157, ISO/ASTM TR 52906, ISO/ASTM 52900, AFS International Atlas of Casting Defects 1974, TASMIP, SpekCalc, Demmel & Nguyen 2013) | | | see area logs |

## Standards and publications (PW), batch B3

| rank | item | price seen | areas | why |
|------|------|------------|-------|-----|
| 1  | ISO 21920-1/-3:2021 surface texture indication and defaults (Slovak portal 137941) | see portal | P0-02 | replace ISO 1302 and ISO 4288; no free alternative |
| 2  | Cox 2002 key comparison data, Metrologia 39:589, doi:10.1088/0026-1394/39/6/10 | publisher | P0-06, P0-07 | standard KCRV/χ² procedure, 436 citations |
| 3  | VDI/VDE 2617 Blatt 8, 11, 7 | EUR 138.30, 109.80, 71.70 | P0-06 | Blatt 8 is the CMM basis of VDI/VDE 2630-2.1 for CT |
| 4  | ISO/TS 23165:2006 test uncertainty | see stores | P0-06, P0-07 | cited by the CT acceptance-test standards |
| 5  | EN 15085-5:2023 rail welding FAI documentation (Slovak portal 136964) | see portal | P0-05, P0-01 | only rail standard with explicit FAI-documentation clauses |
| 6  | ASME Y14.46-2022 product definition for AM; ASME Y14.8-2022 castings, forgings, moulded parts | see ASME | P0-03, P0-02 | no free alternatives |
| 7  | Hallmann, Goetz, Schleich 2019, CAD 115:293, doi:10.1016/j.cad.2019.06.006 | publisher | P0-03 | only method paper on tolerances on STL nominals |
| 8  | ASME Y14.5-2009, Y14.5M-1994 (appendix A change lists) | see ASME | P0-02 | edition-to-edition mapping for legacy drawings |
| 9  | ISO 8062-3:2023 castings (portal 138046); ISO 20457:2018 moulded plastics | see stores | P0-02 | process-specific tolerancing |
| 10 | EN 9103:2023 key characteristics; EN 9162:2018 operator self-verification (previews read) | see portal | P0-01 | feed 9102 FAI planning |
| 11 | ISO 128 series (portal 131606), ISO 129-1 (portal 132821), ASME Y14.100-2017, Y14.47-2023 | see stores | P0-03 | drawing practice and model organisation |
| 12 | EN 9300 LOTAR parts 110/120/121 (portal 138307) | see portal | P0-03, P0-11 | archived CAD with PMI (adds to the B2 EN 9300 row) |
| 13 | ISO 10303-235:2019 (STEP measured properties with uncertainty) | see ISO | P0-05 | — |
| 14 | ASME NQA-1-2024; API Spec Q1 10th ed. | see ASME, API | P0-05, P0-01 | nuclear QA records; oil and gas quality |
| 15 | EN 18219, EN 18223, IEC 61406-1 (product passports, identification link) | see stores | P0-12 | primary identifier and passport standards |
| 16 | Thompson & Ellison 2011 dark uncertainty doi:10.1007/s00769-011-0803-0; Forbes 2006 doi:10.1016/j.measurement.2006.04.007 | publisher | P0-06 | — |
| 17 | Humienny 2021 CIRP JMST doi:10.1016/j.cirpj.2021.02.009; Zhao 2011 CSI doi:10.1016/j.csi.2011.02.009; Engel 2025 NDE 4.0 handbook doi:10.1007/978-3-030-48200-8_86-1 | publisher | P0-02, P0-05, P0-12 | reviews |
| —  | Other recorded PW items (DIN 7167:1987, ISO 11607-2:2019, ISO 3452-1, CSA B78.2-M91 (store BW), Rudolf 2022, Terwiesch 2004, B3 language-sweep leads) | | | see area logs |

## Standards and publications (PW), batch B4

| rank | item | price seen | areas | why |
|------|------|------------|-------|-----|
| 1  | Carmignato et al. 2020, Dimensional artefacts to achieve metrological traceability in advanced manufacturing, CIRP Annals 69(2), doi:10.1016/j.cirp.2020.05.009 | publisher | P0-09, P0-07 | central artefact review (99 citations); Padova copy restricted, DTU copy BW |
| 2  | Review of high-energy XCT for dimensional metrology of large metallic parts, Rep. Prog. Phys. 85:016102 (2022), doi:10.1088/1361-6633/ac43f6 | publisher | P0-09, P0-08 | key source for heavy-metal / high-energy scope |
| 3  | Lifton & Carmignato 2017, MST 28:104001, doi:10.1088/1361-6501/aa80b2 | publisher | P0-08 | scatter versus beam hardening simulation for dimensional CT |
| 4  | ISO 10110-18:2018 (bulk imperfections), IEC 61191-6 (BGA/LGA voids, X-ray method), EN 16296 (thermoplastic welds), EN 10163 (rolled surfaces) | see stores | P0-10 | volumetric or X-ray acceptance schemes; no free alternative |
| 5  | ISO 14641:2018 electronic archiving (contents list read) | see ISO | P0-11 | no free alternative (CCSDS 652.1-M-3 covers ISO 16919) |
| 6  | Mancini et al. 2018, compressing micro-CT data, MST 29:044002, doi:10.1088/1361-6501/aaa0fa | publisher | P0-04, P0-11 | only compression overview for micro-CT data |
| 7  | du Plessis & le Roux 2018 AM round robin, doi:10.1016/j.addma.2018.09.014 | publisher | P0-07, P0-09 | — |
| 8  | Simmhan 2005 doi:10.1145/1084805.1084812; Freire 2008 doi:10.1109/MCSE.2008.79; Bajaj 2024 doi:10.1007/s10664-023-10399-4 | publisher | P0-11 | classic provenance surveys; taxonomy of unreproducible builds |
| 9  | Potter et al. 2008 Compos. A doi:10.1016/j.compositesa.2008.04.016 | publisher | P0-10 | composites defect taxonomy |
| 10 | NADCA Product Specification Standards and Porosity Guidebook; Blondheim 2021 doi:10.1007/s40962-021-00602-x | see NADCA | P0-10 | die-casting porosity acceptance |
| 11 | EN 572-2, ISO 12543-6, EN 10228 series, EN 843-6, ISO 4628 series, ISO 14917, ISO 14923, ISO 3252, MPIF 35 (store login) | see stores | P0-10 | process-specific defect terms and acceptance |
| —  | Other recorded PW items (Avitzur 1968, Valberg 2002, Le Saux 2010, GJB 5311/5312-2004 (not public), Jacob et al. 2024 DLR elib 206798 (login), xraylib paper (UGent login)) | | | see area logs |

## Standards and publications (PW), batch B5 (national standards from the language sweeps)

| rank | item | price seen | areas | why |
|------|------|------------|-------|-----|
| 1  | JIS B 0060-1…-10 (digital product technical documentation, Japanese MBD) | see JSA (in maintenance until 2026-11-11) | P0-03, P0-02 | primary Japanese MBD series; no free alternative |
| 2  | GB/T 46849.1~.9-2025 (Chinese MBD; part 5 inspection data, part 8 data check) | see SAC | P0-03 | new national MBD series |
| 3  | ISO 10303-59 (STEP product-data-quality criteria and inspection results) | see ISO | P0-03 | no free alternative |
| 4  | ГОСТ Р 56173-2014 (Russian aerospace FAI); ГОСТ 15.309-98 | see Rosstandart | P0-01 | primary Russian FAI standards; only unauthorised mirrors online |
| 5  | ГОСТ 2.052-2021 / ГОСТ Р 2.052-2024 (electronic product model) | see Rosstandart | P0-03 | primary Russian/CIS MBD standard |
| 6  | ГОСТ Р 58973-2020 (test-report rules); ГОСТ 3.1502-85 | see Rosstandart | P0-05 | — |
| 7  | Laquai & Krasniqi 2026, tm – Technisches Messen, doi:10.1515/teme-2026-0008 | publisher | P0-05, P0-12 | DCC schema used as a machine-readable AM test report |
| 8  | Weise & Wöger 1993, MST 4:1 | publisher | P0-06 | primary Bayesian basis of DIN 1319-4 and GUM-S1 (119 citations) |
| 9  | VDA 4955 (CAD data quality); VDA Band 1 (2026, EUR 35) | see VDA | P0-03, P0-05 | — |
| 10 | GOST R 2.308-2023, GOST 24642-81, GB/T 4249-2018, ČSN 01 4401/4405, UNI 7226, ABNT NBR 6409, PN-78/M-02137, KS A ISO 1101 | see stores | P0-02 | national and legacy tolerancing dialects |
| 11 | JIS G 0415:2024, JEC-4003:2025, NF X07-011, FD X07-012, RG.Aéro 000 16, DIN 55350-18, ISO 16228 | see stores | P0-05 | national inspection-document conventions |
| 12 | API Spec Q1 10th ed. (already B3 row 14); GJB 1442A, RB/T 214-2017 | see stores | P0-05 | — |
| —  | Other recorded PW items (Gaiser 1997, Schmidt 2009 TU Dresden thesis, Zhang & Xin 2024 (Wanfang), Hinrichs 2009 (DNB reading room, RW)) | | | see area logs |

## Standards and publications (PW), batch B6 (language sweeps of P0-04, P0-07 to P0-12)

| rank | item | price seen | areas | why |
|------|------|------------|-------|-----|
| 1  | JIS B 7440-11:2024 (CT CMS acceptance and reverification; preview read) | see JSA | P0-07 | independent Japanese CT verification standard based on the withdrawn ISO/DIS 10360-11; no free alternative |
| 2  | Abe, Fujimoto, Takatsuji et al. 2013, 非破壊検査 62(4):170-176 | publisher | P0-07 | Japanese CT dimensional-accuracy guideline behind JIS B 7440-11 |
| 3  | DIN 31644, DIN 31645 (trustworthy digital archives; transfer into archives); NF Z42-013:2020; ISO/TR 18492:2005 | see stores | P0-11 | national archival standards; no free alternative |
| 4  | GB/T 18894-2016, GB/T 17678-2025 (CAD records), GB/T 23283-2026; JIS Z 6017:2013; UNI 11386:2020 (SInCRO) | see SAC, JSA, UNI | P0-11 | — |
| 5  | GB/T 30821-2014 (Chinese DICONDE base), GB/T 43613-2023; DIN/TS 25498 (draft) | see SAC, DIN | P0-04 | national DICONDE counterparts |
| 6  | GOST 19200-80; ISO/TR 16078:2013 (cast-iron imperfections); VDI 3405 Blatt 2.8:2022 (PBF-LB defect catalogue); VDI 3822 Blatt 2.1.2:2024; DVS 2960 | see stores | P0-10 | defect classifications; previews only |
| 7  | GB/T 45164-2024 (investment-casting defects), GB/T 44524-2024 (AM porosity by CT), GB/T 26492.1–.5, GB/T 11346, GB/T 46654, GB/T 42401 | see SAC | P0-10 | — |
| 8  | GB/T 26593-2011 (industrial CT performance test), GB/T 41123.1–.3-2021, GB/T 48559-2026 (CT dimensional measurement of PBF parts) | see SAC | P0-07 | — |
| 9  | Schumacher et al. 2018, MST 29:075101 (photon-counting scatter and beam-hardening reduction) | publisher | P0-08 | — |
| 10 | Takatsuji et al. 2019, Precision Engineering (blockchain traceability) | publisher | P0-12 | — |
| —  | Other recorded PW items: JIS Z 3001-4, JIS B 9442, ČSN/STN 42 1240, MSS SP-55-2011, ГОСТ Р 54989-2012, ГОСТ Р 54471-2011 | | | see area logs |

## Standards and publications (PW), tracks T01–T06 (2026-11-13)

Ranked by benefit (§ 9.6): central to a track's stage, no free alternative, tracks touched. Prices not recorded (publisher article prices).

| rank | item | id | tracks | why |
|------|------|----|--------|-----|
| 1  | Lifton, Malcolm, McBride 2015, Meas Sci Technol 26:035003 | doi:10.1088/0957-0233/26/3/035003 | T01, T02 | uncertainty of surface determination; no free alternative |
| 2  | Colosimo, Pacella, Senin 2015, Precision Eng (GP multisensor fusion) | S0141635914002104 | T04 | key GP fusion paper for CT/CMM-type fusion |
| 3  | Forbes et al. 2016, Metrologia 53(4):1091 (reference data sets) | doi:10.1088/0026-1394/53/4/1091 | T05 | reference-data theory for fitting software |
| 4  | Merging experiments and simulations in XCT POD of AM flaws, NDT&E Int 2021 | S0963869521000153 | T06, T01 | CT POD from experiment plus simulation |
| 5  | Bilson, Cox, Pustogvar 2025, Metrologia (ML classification uncertainty) | doi:10.1088/1681-7575/ae1bae | T01 | metrological framework for ML stages (P0-20) |
| 6  | Maculotti et al. 2025, CIRP Annals (CNN defect measurement traceability) | doi:10.1016/j.cirp.2025.03.023 | T01, T06 | traceability of learned CT measurements |
| 7  | Multi-orientation fusion: Precision Eng 2021 (S0141635921001896); J Manuf Process 2025 (S1526612525005717) | — | T04 | scan-angle selection and volume fusion |
| 8  | Krumm, Kasperl, Franz 2008 NDT&E Int 41:242; Brabant 2012 NDT&E Int | doi:10.1016/j.ndteint.2007.12.001; 10.1016/j.ndteint.2012.07.002 | T03 | multi-material beam-hardening correction |
| 9  | Forbes 2013, Proc IMechE B (form of spheres, cylinders, cones) | doi:10.1177/0954405413476494 | T05 | minimum-zone by primal-dual interior point |
| 10 | Chen & Ning 2004 PMB 49:1865; Lee 2020 Med Phys (3D MTF from sphere) | doi:10.1002/mp.14147 | T03 | 3D PSF / MTF measurement |
| 11 | Bellens 2021, 2022, 2024 (Procedia CIRP, Polymer Testing, CIRP JMST) | doi:10.1016/j.procir.2021.01.157, …polymertesting.2022.107540, …cirpj.2024.05.004 | T06 | porosity segmentation and ML in industrial CT |
| 12 | Pinter 2018 NDT&E Int; Composites Part B 275 (2024) | — | T06 | fibre-orientation algorithm comparison; FODF at low resolution |
| 13 | Pomerleau, Colas, Siegwart 2015, Found Trends Robotics 4(1) | doi:10.1561/2300000035 | T04 | ICP variants review |
| 14 | Besl & McKay 1992 IEEE PAMI; Chen & Medioni 1992 IVC; Horn 1987 JOSA A; Arun 1987 | doi:10.1109/34.121791; 10.1016/0262-8856(92)90066-C | T04 | original ICP and closed-form rigid fits; cited by several included entries |
| 15 | Fitzpatrick, West, Maurer 1998; Wiles 2008; Danilchenko 2011 | — | T04 | registration-error (TRE/FLE) prediction |
| 16 | Free-form profile and filters: Measurement 2013 (SQP); Procedia CIRP S2212827113005726; Precision Eng S0141635909001718; S0890695505001446 | — | T05 | free-form profile tolerance; ISO 16610 filter families |
| 17 | Hildebrand & Rüegsegger 1997; Dougherty & Kunzelmann 2007 | — | T05 | local thickness |
| 18 | Pirillo 2026 Procedia CIRP; Jiménez 2017 Procedia Manuf; Yagüe-Fabra 2018 Procedia CIRP | doi:10.1016/j.procir.2026.02.110; 10.1016/j.promfg.2017.09.068; 10.1016/j.procir.2018.04.036 | T02 | surface determination (few-view; gradient operators) |
| 19 | Cao 2018 J Microscopy; Cao 2018 Meas Sci Technol | — | T03 | beam-hardening correction comparison; spectrum influence |
| 20 | Fatigue from CT defects: Reppel 2019 ZAMM; Gebhardt 2022 GAMM; FFEMS ffe.70067; IJF S014211232200247X; MSEA S0921509324005896 | doi:10.1002/zamm.201800287; 10.1111/ffe.70067 | T06 | stereological unfolding; sqrt-area sensitivity; fatigue from pores |
| 21 | Other leads: Neurocomputing S0925231221006524; Gobert 2020 Addit Manuf; Kim 2017 Addit Manuf; Mian 2019; Ma & Hewitt 2003; Fotouhi 2018; neutron/X-ray fusion NDT&E Int 2025; dual-energy gap Precision Eng S0141635918301909; Measurement S014381661400325X; ICP L-PBF fusion S0278612522002266; scaling-error compensation S1755581715000279; TMS 2017 serial sectioning | — | T02–T06 | see track logs |
| 22 | MIL-HDBK-1823A (sold via Accuris; no free official copy found) | — | T06 | POD analysis handbook; NASA guides (included) reproduce its method |

Already listed: Hiller 2012 (MANUAL_DOWNLOADS), Schumacher 2018 (B6 PW table), Kruth 2011 CIRP keynote (PW table, probable match).
Free-registration items: Padova repository (Zanini 2017 thesis; CIRP JMST 2023 S1755581723001529), covered by the generic Padova line above.

## Standards and publications (PW), tracks T07–T11 (2026-11-16)

Ranked by benefit (§ 9.6): central to a track's stage, no free alternative, tracks touched. Prices not recorded.

| rank | item | id | tracks | why |
|------|------|----|--------|-----|
| 1  | Brierley et al. 2019, NDT&E Int 107:102127 (inspection performance map) | doi:10.1016/j.ndteint.2019.102127 | T09 | only paper defining the performance map for CT set-up |
| 2  | Rührnschopf & Klingenbeck 2011, Med Phys 38(7):4296 (scatter review, parts 1 and 2) | doi:10.1118/1.3599033; 10.1118/1.3589140 | T08 | standard scatter-correction review; cited by several entries |
| 3  | Hall & White 2021, Measurement: Sensors (digital representation of uncertainty) | doi:10.1016/j.measen.2021.100074 | T09 | uncertainty in the results data model (stage S) |
| 4  | Sezgin & Sankur 2004, J Electron Imaging 13(1):146 | — | T07 | survey of 40 thresholding methods |
| 5  | Multi-material CT segmentation for boundary surfaces, Computer-Aided Design 2010 | S0010448509002152 | T07 | multi-material surface extraction of mechanical parts |
| 6  | Threshold selection for dimensional XCT, Precision Eng 2017 | S0141635917301721 | T07, T02 | threshold choice for dimensional metrology |
| 7  | Sub-voxel edge location from partial volume, J Vis Commun Image Represent 2023 | S1047320323001785 | T07 | sub-voxel edges |
| 8  | Geometry self-calibration: Meng et al. 2012 IEEE TMI; Xiao 2018 IEEE Access; Cai 2017 J X-ray Sci Technol | — | T08 | calibration from projection symmetry |
| 9  | De Man et al. 2001, IEEE TMI 20:999 | — | T08 | polychromatic iterative reconstruction |
| 10 | Linde et al. 2025, Tomography of Materials and Structures 7:100058 | — | T09 | few-view robot CT |
| 11 | Nelms et al. 2009, Med Phys | doi:10.1118/1.3222730 | T08 | bad-pixel correction |
| 12 | Other leads: Rashid 2016 (DC tetra decomposition); Measurement 2024 level-set paper | — | T07 | see track log |

Free registration: IEEE DataPort, PhysX-ResUNet multi-material industrial micro-CT benchmark with CAD meshes (T07).

Human-read only from T07–T11 (AI-use or TDM reservation, or a copy restricted to non-commercial research): Cambridge Data-Centric Engineering multiphase segmentation;
Springer IJAMT 2018 surface-extraction comparison (doi:10.1007/s00170-018-1950-9); Gibson 1998 surface nets (MERL TR99-24 and the MICCAI version);
Boykov & Kolmogorov comparison PDF (ISTA host; the paper itself is a reinstated lead, see STATUS); Douhard MSc thesis (MatheO); Lesaint 2017 and Lin 2025 TPAMI (IEEE personal-use copies);
Springer robot-CT trajectory paper (doi:10.1007/s10921-022-00888-9); Precision Eng 2025 stopping rules (S0141635925000315; WRAP copy); PTB EMRP CT good practice guide 2016 (www.ptb.de);
SPAM source repository (gricad-gitlab robots). Items excluded as `ip-restricted` are not listed.

## AI-use prohibited (human-read only, even if bought)

ASTM's store and IPC's 2024 AI statement prohibit using AI on their standards (IPC also forbids text and data mining of metadata).
Agents record these by designation, title and edition only. A purchased copy can be read only by a person.
- ASTM data formats: E2339-21 DICONDE (USD 76), E2767-24e1 DICONDE for CT (USD 96), E2699-23, E2738, E3147-25, E3169, E1475-13(2023). P0-04.
- ASTM CT and radiology: E1441, E1570, E1672, E1695-20e1, E1935-97(2019), E1814, E2597/E2597M-22, E1165/E2903. P0-07, P0-08.
- ASTM casting reference radiographs: E446, E186, E280, E192, E505 (EUR 68.50 at DIN Media), E155, digital E2422, E2868, E2973 (also DRM). P0-10.
- IPC-A-610, IPC-7095E, J-STD-001 (shop.ipc.org returns 403). P0-10.
- B3: IPC-2591 (CFX), IPC-1782, IPC-2547, IPC-2581 (P0-05); ISO/ASTM 52901, 52904, 52920, 52951, 52915 (AMF), ASTM F3490 (P0-05, P0-03).
  Joint ISO/ASTM standards are treated like ASTM standards here (user decision 2026-11-09).
- B4: ASTM E3166, E3375-23, E3505-25 (first CT detail-detection-sensitivity standard), ISO/ASTM 52902, 52908, TS 52930, 52941 (P0-07, P0-09);
  ASTM E2807 (E57 point-cloud format; P0-11).

## Human-read only

Free to read, but the terms forbid electronic processing, so agents cannot use them even if downloaded.

- VDA Band 2, 7th edition (2026), PPF/PPAP for the German automotive industry:
  https://vda-qmc.de/wp-content/uploads/2026/01/VDA-2_Gelbband_7.-Auflage-2025.pdf (P0-01, P0-05).
- ASTM and IPC standards: see § AI-use prohibited above.
- PTB Open Access Repository items whose rights field says personal/private use only (most PTB-Mitteilungen, PTB-Berichte and
  DCC-Conference proceedings): PTB-Bericht F-66 (2021, multi-material CT acceptance testing; P0-09), PTB-Mitteilungen 117(4) 2007
  and 127(4) 2017/2018 (P0-09, P0-12), DCC-Conference proceedings 2022–2026 and Hackel 2024 (P0-12). DKD documents on OAR are CC BY-NC-ND and usable.
- DTU Orbit and Huddersfield Pure items without their own open licence: the repository terms reserve text and data mining and AI use.
  Affected so far: CIA-CT Final Report 01 and InteraqCT final report (DTU, P0-07), Müller 2013 DTU PhD (P0-09),
  Cantatore & Müller 2011 DTU CT introduction (P0-08), Stolfi & De Chiffre 2018 (P0-07, B4). They are listed in `MANUAL_DOWNLOADS.md` under "Check terms first".
  The University of Manchester repository makes the same reservation (B4: Ferrucci & Ametova 2021, saved only if the item has its own licence).
- EMVA 1288 (camera and sensor characterisation; P0-04, P0-08): excluded as use-restriction (rights, trademark and licence notice).
  User decision 2026-11-10: not to be read; noted only.
- B6: DGZfP Merkblatt ZfP 4.0-01 "DICONDE in der ZfP" (2023; English 01E sold in the DGZfP shop): copy-protected, electronic processing reserved (P0-04).
- B6: hosts whose `robots.txt` names AI agents: open.fau.de (Wohlgemuth 2022 dissertation with an ISO 10360-11 acceptance-test case study, P0-07; three FAU dissertations, P0-08),
  repositorio-aberto.up.pt (Porto MSc, P0-07), journals.rcsi.science (P0-08), zaguan.unizar.es (TFM 170583, P0-08), journals.library.ualberta.ca (P0-04), science.lpnu.ua (P0-12).
- B6: Wenzl 2008, Montanuniversität Leoben, "Bestimmung der Aufnahmegrenzen bei Computertomographieuntersuchungen" (P0-08): repository footer reserves TDM and AI training;
  best free match for the kV-versus-thickness gap.
- B6: CTU theses whose rights field says personal use only (3, P0-07); Ryniewicz 2025 (Polish "Dozwolony użytek", P0-09).

- T01–T06 (2026-11-13), hosts or items that reserve TDM or AI use (agents may not process even if bought; human reading only):
  Springer Nature (link.springer.com): IJAMT 2014 doi:10.1007/s00170-014-5997-y; Visual Computer 2007 CAD-to-CT registration; micro-CT cascade registration chapter;
  J Nondestr Eval 2025 doi:10.1007/s10921-025-01269-8 (CT wall thickness in lattices); Lukacs 1998; Krause 2010 (structure tensor);
  doi:10.1007/s10489-024-05647-z; doi:10.1007/s10845-026-02982-5 (digital-twin POD); 2026 segmentation vs sqrt-area study.
  De Gruyter: Müller, Butzhammer, Wohlgemuth 2020 tm (surface point quality; T01, T02); Pennecchi, Kuselman, Hibbert 2023 doi:10.1515/pac-2022-0801.
  Taylor & Francis: NDT&E 2022 doi:10.1080/10589759.2022.2091135. deepblue.lib.umich.edu: Fessler & Rogers 1996, Stayman & Fessler 2004.
  researchsquare.com: doi:10.21203/rs.3.rs-9502773/v1. sciengine.com: industrial-CT artefact-suppression review (zh). DTU Orbit: CT data-filtering study.
  HSE: RR454 (Georgiou, POD curves). Use-notice copies: Wang, Leach, Jiang 2015 (Huddersfield AAM; IOP version is PW), Zhang & Yu 2018 (IEEE AAM),
  Douhard 2025 (Liège TFE), NIST copy of doi:10.1115/1.4024854 and ASME DETC 2018 ISO 14405-1 size paper (ASME terms), PTB-Mitteilungen 2007 Heft 4.

## Services that block automated access (BW)

iso.org, webstore.ansi.org, sciencedirect.com, mdpi.com, iopscience (partly), EDP Sciences, journals.pan.pl,
journals.sagepub.com, europepmc.org PDFs, iaqg.org, everyspec.com, NDT.net (iCT, DIR, WCNDT, ECNDT proceedings).
Added in B2: journals.iucr.org PDFs, onlinelibrary.wiley.com, content.iospress.com, nature.com, iopscience (captcha),
escholarship.org, eprints.soton.ac.uk, nottingham-repository.worktribe.com, archiv.ub.uni-heidelberg.de, orbit.dtu.dk files,
core.ac.uk downloads, hrcak.srce.hr, dspace.lib.cranfield.ac.uk, pure.hud.ac.uk, kclpure.kcl.ac.uk, peerj.com, mrforum.com,
projekte.ffg.at, shop.ipc.org.
Added in B3: nrc.gov (403), navsea.navy.mil, transit.dot.gov, apps.dtic.mil, ssrn.com, cdn.sfsa.org, matec-conferences.org,
metrology-journal.org (IJMQE), mmscience.eu, yadda/BazTech (captcha), Deep Blue, store.csastandards.org, pdfa.org,
tandfonline (bot challenge), opus4-fau (script-only page), degruyterbrill.com (WAF), epj-conferences.org, EUR-Lex (JS challenge).
Added in B4: research-information.bris.ac.uk (Cloudflare), scientific.net PDFs (403), db-thueringen.de (proof-of-work page),
research.manchester.ac.uk files (403), one.oecd.org, dl.acm.org, id.loc.gov ontology pages, research-collection.ethz.ch and Empa DORA files,
publications.rwth-aachen.de (JS challenge), academic.oup.com PDFs, ChemRxiv PDFs; elib.dlr.de full texts need a login (RW).
Unreachable or transient: repozitorij.fsb.hr (timeout), opus.bibliothek.uni-augsburg.de (timeout), JAXA repository (503), iteh.es (DNS).
OpenAlex anonymous use has a daily budget (HTTP 429 after many snowball steps).
Added in B5: theses.cz (proof-of-work), SciELO search (403), prs.pl (403), rheinmetall.com (403), repositorio.cetys.mx (403),
repositorio.ufsc.br (Turnstile), UPCT repository (browser check), cims-journal.cn and txxb.com.cn (403), JSA webdesk / JISC (maintenance, 502).
AI agents disallowed by name in robots.txt (treated as an AI-use reservation): sciengine.com, Kraków University of Technology library.
Added in B6: wsjc.mat-test.com (timeouts), cttacn.org.cn, researching.cn and yznkxjs.xml-journal.net (JS or captcha), czasopisma.pan.pl (load check),
katalog.lib.cas.cz (Anubis), vufind.lib.tpu.ru and francearchives.gouv.fr (challenge pages), mrforum.com (Cloudflare), UFSC (Turnstile).
AI agents disallowed by name (B6): open.fau.de, repositorio-aberto.up.pt, journals.library.ualberta.ca, journals.rcsi.science, zaguan.unizar.es, science.lpnu.ua;
NCBI E-utilities disallows all agents. Host that looks compromised: td-j.ru (not fetched).
No connection: unit.aist.go.jp, vm.vniiftri.ru, zldm.ru, ptima.nas.gov.ua (B6); ttbz.org.cn, camet.org.cn, ndls.org.cn, jjg.spc.org.cn, Russian standards portals, knab.go.kr. CNKI/Wanfang full texts need access.
Their free-to-read items go to `MANUAL_DOWNLOADS.md`.
