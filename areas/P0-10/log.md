# P0-10 — provenance log

2026-11-08 | p0-10-seed-agent | - | pass: seed start | - | -
2026-11-08 | p0-10-seed-agent | grep | areas/*/sources.md, areas/*/excluded.md for defect/porosity/void/ISO 6520/5817/ASTM E505/E446/E186/E192/52900/IPC-A-610/7095/VDG/12681/10675 | 3 | no-new (no overlapping entries)
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | name=6520, 5817, 10042, 13919 | 45+7+3+6 | records cached in data/P0-10-stn-api/
2026-11-08 | p0-10-seed-agent | ÚNMS SR preview | https://normy.normoff.gov.sk/norma/105111/nahlad | 1 | returned HTML, not PDF (no preview for ISO 6520-1)
2026-11-08 | p0-10-seed-agent | ÚNMS SR preview | https://normy.normoff.gov.sk/norma/136834/nahlad | 1 | downloaded library/iso-5817-preview_iso_2023.pdf (front matter, intro, scope)
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | name=17635, 10675, 12681, 8785, 6157, 10365, 18279 | 7 queries | records cached
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | (above) | - | included iso-6520-1-fusion-weld-imperfections_iso_2007; blocked:PW — primary weld-imperfection taxonomy, numbering reused by all weld acceptance standards, no free alternative
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | (above) | - | included iso-6520-2-pressure-weld-imperfections_iso_2013; blocked:PW — primary pressure-weld taxonomy
2026-11-08 | p0-10-seed-agent | ÚNMS SR API + preview | (above) | - | included iso-5817-weld-quality-levels_iso_2023; blocked:PW — primary weld acceptance standard (preview read)
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | (above) | - | included iso-10042-aluminium-weld-quality-levels_iso_2018; blocked:PW — Al weld acceptance
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | (above) | - | included iso-13919-beam-weld-quality-levels_iso_2019; blocked:PW — EB/laser weld acceptance
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | (above) | - | included iso-10675-rt-weld-acceptance-levels_iso_2021; blocked:PW — radiographic acceptance levels, closest NDT analogue to CT
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | (above) | - | included iso-17635-ndt-welds-general-rules_iso_2025; blocked:PW — links quality levels to NDT acceptance levels
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | (above) | - | included iso-18279-brazed-joint-imperfections_iso_2023; blocked:PW — only brazing imperfection standard found
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | name=10365 | 1 | not included: ISO 10365 designates failure patterns of bonded assemblies after mechanical testing (post-test fracture), not manufacturing defects; noted as lead only
2026-11-08 | p0-10-seed-agent | WebFetch | https://www.astm.org/e0505-22.html | - | blocked:403 (BW)
2026-11-08 | p0-10-seed-agent | WebSearch | "ASTM E505 reference radiographs aluminum magnesium die castings scope discontinuity categories severity levels" | 10 | leads (store.astm.org, ANSI, DIN Media, AFNOR)
2026-11-08 | p0-10-seed-agent | WebFetch | https://store.astm.org/e0505-22.html | 1 | excluded (use-restriction: AI-use prohibition notice on ASTM pages); content not used
2026-11-08 | p0-10-seed-agent | WebFetch | AFNOR boutique page ASTM E505-22; DIN Media page ASTM E505 | 2 | used as source-of-info
2026-11-08 | p0-10-seed-agent | WebSearch | "ASTM E446 E186 E280 E192 E802 E689 E1320 E2422 E2660 E2869 reference radiographs digital reference images castings list" | 10 | leads; wermac.org listing used for titles
2026-11-08 | p0-10-seed-agent | WebSearch | "E446 steel castings reference radiographs categories gas porosity ..." | 10 | leads (AFNOR, standards.ie, ANSI snippets)
2026-11-08 | p0-10-seed-agent | (above) | - | - | included astm-e505-e155-light-alloy-casting-radiographs_astm_2022; blocked:PW — primary US light-alloy casting acceptance references; DRM; ASTM AI-use notice
2026-11-08 | p0-10-seed-agent | (above) | - | - | included astm-casting-reference-radiograph-family_astm_2020; blocked:PW — primary casting defect category/severity scheme (E446 etc.), no free alternative
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | name=12681 | 2 | included en-12681-founding-radiographic-testing_cen_2017; blocked:PW — European casting RT standard
2026-11-08 | p0-10-seed-agent | WebSearch | "BDG Richtlinie P 201 Volumendefizite Gussstücke Nichteisenmetall P 202 Porosität Computertomographie" | 10 | leads; vendor software pages ignored (§ 4.3)
2026-11-08 | p0-10-seed-agent | WebFetch | https://www.dinmedia.de/en/technical-rule/bdg-richtlinie-p-202/139554516 | 1 | source-of-info
2026-11-08 | p0-10-seed-agent | WebSearch | "BDG-Richtlinie P 203 Volumendefizite Computertomographie ..." / "dinmedia P 203 ..." | 20 | no catalogue page for P 203; snippets only
2026-11-08 | p0-10-seed-agent | curl | https://projekte.ffg.at/projekt/4967348/pdf | 1 | blocked:BW (Cloudflare challenge page); FFG project on digital application of P 203; file deleted
2026-11-08 | p0-10-seed-agent | (above) | - | - | included bdg-vdg-p201-p202-p203-casting-porosity_bdg_2010; blocked:PW — P 203 is the only CT-specific casting porosity guideline found; P 202 not orderable at DIN Media
2026-11-08 | p0-10-seed-agent | OpenAlex | search "casting defects classification" | - | blocked: anonymous search paused ("Search temporarily unavailable"); switched to Crossref
2026-11-08 | p0-10-seed-agent | Crossref | query "casting defects classification review" | 12 | leads; most hits are image-classification ML papers (P1-14 leads)
2026-11-08 | p0-10-seed-agent | WebFetch | https://www.mrforum.com/product/9781644901038-9 (doi:10.21741/9781644901038-9, traditional casting defect classification applied to metal matrix composites, Mater. Res. Proc. 17:57-64, 2020) | - | blocked:BW (403); free-to-read candidate for MANUAL_DOWNLOADS (only source found applying the casting classification to MMCs)
2026-11-08 | p0-10-seed-agent | WebSearch | "International Atlas of Casting Defects CIATF seven groups ..." | 10 | leads (AFS product page = publisher catalogue, AFE paper)
2026-11-08 | p0-10-seed-agent | curl | https://journals.pan.pl//Content/114678/PDF/AFE%201_2020_10.pdf | 1 | HTTP 200 PDF; included open-atlas-defects-cast-iron_sika_2020
2026-11-08 | p0-10-seed-agent | (above) | AFS catalogue snippet | - | included international-atlas-casting-defects_rowley_1974; blocked:PW — the international casting defect atlas (111 defects); no free copy
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | name=52900, 52905, 52906, 52941, 52904, 52920 | 6 queries | records cached; 52941/52904/52920 noted as leads (machine acceptance, process control, qualification)
2026-11-08 | p0-10-seed-agent | ÚNMS SR preview | /norma/137351/nahlad, /norma/134515/nahlad | 2 | downloaded; no AI/text-mining notice in previews (standard ISO/ASTM copyright only)
2026-11-08 | p0-10-seed-agent | (above) | - | - | included iso-astm-tr-52905-am-defect-detection_iso_2023; blocked:PW — only international AM defect classification found, links defect types to CT
2026-11-08 | p0-10-seed-agent | (above) | - | - | included iso-astm-tr-52906-seeded-flaws_iso_2022; blocked:PW — seeded reference flaws for AM
2026-11-08 | p0-10-seed-agent | (above) | - | - | included iso-astm-52900-am-vocabulary_iso_2021; blocked:PW — AM vocabulary/process categories
2026-11-08 | p0-10-seed-agent | NASA NTRS API | q="nondestructive evaluation additive manufacturing state-of-the-discipline" | 2 | included nde-additive-manufacturing-state-discipline_waller_2014 (PD); 20140009937 summary slides not included (same content, lower tier)
2026-11-08 | p0-10-seed-agent | NASA NTRS API + WebSearch | "NASA-STD-6030 ..." | 6+10 | included nasa-std-6030-am-requirements-spaceflight_nasa_2021 (PD, standards.nasa.gov); NTRS slide decks on 6030 not included (lower tier, same content)
2026-11-08 | p0-10-seed-agent | standards.nasa.gov | snowball nasa-std-6030 → NASA-STD-5009 record page and PDF | 1 | included nasa-std-5009c-nde-fracture-critical_nasa_2023 (PD); leads MIL-HDBK-1823A, NASA/TM-20220003648 → P1-14
2026-11-08 | p0-10-seed-agent | Crossref | "Voids in fiber-reinforced polymer composites review ..." | 4 | lead doi:10.1177/0021998318772152
2026-11-08 | p0-10-seed-agent | curl | https://journals.sagepub.com/doi/pdf/10.1177/0021998318772152 | - | blocked:BW (403); Lirias API 401; included voids-frp-composites-review_mehdikhani_2019 as citation-only — most-cited composites void review (~1000 citations), OA at publisher, candidate for MANUAL_DOWNLOADS
2026-11-08 | p0-10-seed-agent | NASA NTRS API | "composite manufacturing defects classification ...", "effects of defects composite structures", "fiber waviness wrinkle ..." | 0+7+0 | no-new (1983 conference paper and 2023 SAMPE paper from a software company not included; the latter risks § 4.3)
2026-11-08 | p0-10-seed-agent | WebSearch | "Potter Understanding the origins of defects and variability in composites manufacture ICCM-17" | 10 | leads; core.ac.uk/download/218562206.pdf blocked:BW (403); dspace.lib.cranfield.ac.uk/handle/1826/9447 blocked:BW (403) — Mesogitis et al. review of uncertainty in thermoset composites manufacture
2026-11-08 | p0-10-seed-agent | curl | https://research-information.bris.ac.uk/ws/files/159704132/manu_140_07_071006.pdf | 1 | included consolidation-defect-generation-thick-composites_belnoue_2018 (CC BY)
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | name=7822, 14127, EN 2564, 1330-2, 18352 | 5 queries | included composite-void-content-test-standards_iso_1990; blocked:PW — void-content reference methods
2026-11-08 | p0-10-seed-agent | HAL API | "classification défauts matériaux composites fabrication porosité délaminage" | 0 | no-new (too many AND terms)
2026-11-08 | p0-10-seed-agent | HAL API | "manufacturing defects composites" / "défauts de fabrication composites" / "porosity composites review" | 8+8+8 | leads; included defauts-mesoscopiques-mise-en-forme_allaoui_2014 and defauts-placement-robot-composites_mechin_2019; hal-04695282 (preforming defects classification chapter, no file) and hal-04200580 (porosity in yacht composites review, no file) noted as leads
2026-11-08 | p0-10-seed-agent | WebSearch | "IPC-7095D BGA void classification acceptance criteria ..." + "nepp.nasa.gov Ghaffarian voids BGA ..." | 20 | most hits are PCB vendor/contractor blogs (not used, § 4.3); included 3d-xray-ct-bga-cga-workmanship-defects_ghaffarian_2012 (nepp.nasa.gov, FR)
2026-11-08 | p0-10-seed-agent | NASA NTRS API | "BGA solder joint voids X-ray inspection reliability", "solder void classification macrovoid microvoid" | 1+0 | no-new (AE for flip-chip, P1-14 lead)
2026-11-08 | p0-10-seed-agent | WebFetch | https://shop.ipc.org/ipc-7095/... | - | blocked:403 (BW)
2026-11-08 | p0-10-seed-agent | WebSearch | "IPC-7095E Design and Assembly Process Guidance for Ball Grid Arrays revision 2024 void classification" | 10 | leads; vendor blogs not used (§ 4.3)
2026-11-08 | p0-10-seed-agent | curl | https://www.ipc.org/TOC/IPC-7095E_toc.pdf → electronics.org | 1 | excluded (use-restriction: IPC 2024 AI statement prohibits AI/text-mining of IPC standards and metadata); local copy deleted, content not used; IPC-A-610J TOC URL did not return a PDF
2026-11-08 | p0-10-seed-agent | (above) | - | - | included ipc-electronics-acceptability-standards_ipc_2024 citation-only; blocked:PW + use-restriction — primary electronics defect acceptance standards; human-read only
2026-11-08 | p0-10-seed-agent | WebSearch + WebFetch | ECSS-Q-ST-70-38C Rev.1 pages on ecss.nl | 10 | superseded by ECSS-Q-ST-70-61C; not included
2026-11-08 | p0-10-seed-agent | WebSearch + curl | "ecss.nl ECSS-Q-ST-70-61C ..." → ecss.nl PDF | 1 | included ecss-q-st-70-61c-high-reliability-assembly_ecss_2022 (FR; explicit X-ray void rejection criteria)
2026-11-08 | p0-10-seed-agent | ÚNMS SR preview | /norma/80313, 80998, 90156 /nahlad | 3 | not PDF (no previews for these older standards)
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | (cached 8785, 6157, 1330-2) | - | included iso-8785-surface-imperfections_iso_1998; blocked:PW — GPS surface imperfection vocabulary, no free alternative
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | (cached) | - | included iso-6157-fastener-surface-discontinuities_iso_1988; blocked:PW — forming/heading defect types with limits
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | (cached) | - | included en-1330-2-ndt-common-terms_cen_1998; blocked:PW — NDT common terms (defect/imperfection/indication)
2026-11-08 | p0-10-seed-agent | Crossref | "injection moulding defects review sink marks weld lines voids warpage" | 10 | no-new (optimisation case studies; ceramic injection moulding items noted as CIM leads: 10.1179/096797899680408, 10.1023/a:1018501718959, 10.1007/bf00576519)
2026-11-08 | p0-10-seed-agent | J-STAGE API | "射出成形 成形不良 ボイド ヒケ" | 10 | included injection-molding-defects-introduction_kato_2024, void-generation-injection-molded-pom_hamano_2023, rubber-forming-troubles-mold-pollution_yamaguchi_2017 (free PDFs)
2026-11-08 | p0-10-seed-agent | J-STAGE API | "injection molding defects void sink mark X-ray CT" | 0 | no-new
2026-11-08 | p0-10-seed-agent | - | slug note | - | correction: library files for the three J-STAGE items use venue-based names (…_seikeikakou_2024, …_seikeikakou_2023, …_gomu_2017); the source ids in sources.md use first-author names per § 7.3
2026-11-08 | p0-10-seed-agent | - | library rename | - | correction: the three J-STAGE library files were renamed to the first-author slugs; the previous correction line about venue-based names no longer applies
2026-11-08 | p0-10-seed-agent | Crossref | "defects metal injection moulding debinding sintering review" / "powder metallurgy compact defects cracks density gradients green parts" | 8+8 | leads only (mostly paywalled trade-journal items; 10.1007/bf01152138 debinding/sintering defects from particle orientation in CIM, 10.1016/s0026-0657(99)80685-7 detection of cracks in green PM parts)
2026-11-08 | p0-10-seed-agent | J-STAGE API | "金属粉末射出成形 欠陥 脱脂 焼結" / "粉末冶金 欠陥 X線CT" | 10+10 | included density-distribution-powder-compacts-xct_ohashi_1995, debinding-powder-compacts-xct_arakawa_1997, metal-powder-injection-molding-advance_nishiyabu_2009 (library files keep venue-based names *_jjspm_1995, *_jjspm_1997, *_jsms_2009)
2026-11-08 | p0-10-seed-agent | ÚNMS SR API | name=10110-7, 843-6, 10228-3, ISO 10110 | 4 queries | ISO 10110-7 not in catalogue; EN 843-6:2009 and EN 10228-3:2016 recorded as leads (PW)
2026-11-08 | p0-10-seed-agent | Crossref | "Quinn Fractography of Ceramics and Glasses NIST Special Publication 960-16" | 4 | included fractography-ceramics-glasses_quinn_2026 (PD, nvlpubs.nist.gov, 4th ed.)
2026-11-08 | p0-10-seed-agent | OSTI API | "forging defects laps folds classification" / "sheet metal forming defects classification" | 8+8 | no-new (unrelated hits)
2026-11-08 | p0-10-seed-agent | J-STAGE API | "鍛造 欠陥 かぶり 割れ 分類" / "鍛造品 欠陥 種類" | 10+10 | included defects-cast-forged-steel-products_shimoda_1972 (library file *_safety_1972); 10.11181/hpi1972.10.2923 (acceptance standards of NDT for pressure vessels, 1972) noted as lead
2026-11-08 | p0-10-seed-agent | Crossref | "assembly inspection computed tomography missing components misalignment defects" | 8 | no-new (medical CT and unrelated hits; assembly recorded as a gap)
2026-11-08 | p0-10-seed-agent | - | pass: seed complete | 39 entries | digest L3/L2 written; pass-state set to complete; resumed after API reset, nothing redone
