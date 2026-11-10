# P0-01 — FAI processes across industries — digest

pass-state: language sweep complete 2026-11-10 (P0-01-lang)
progress: language sweep finished with 20 new entries (75 total), 7 new exclusions, 0 supplanted; next pass: gap fill (see L3 gaps).

## L3 overview

### Scope covered (seed 2026-11-08 + snowball 2026-11-09 + language sweep 2026-11-10)
- Seed: aerospace (IAQG 9102 family, 9100, 9145), defence procurement (FAR 9.3, prime guidance, DoD model-based FAI), automotive (PPAP, IATF 16949), medical (QMSR, ISO 13485),
  nuclear (NRC CGD), energy (wind), rail (ISO 22163), space (ECSS-Q-ST-20C), ISO 9001, electronics/PCBA, composites, injection moulding, plus Japan, China, Russia, Ukraine.
- Snowball added 24 entries: civil-aviation authority conformity (FAA 8110.42D, 8110.119, 8120.22B); US space PRR/GMIP (NPR 8735.2C); defence spares FAT (DLAD 9.3); NATO AQAP-2110 (no FAI clause);
  a second prime-contractor FAI instruction (Textron QA-SP52); IAQG 9103 key characteristics and 9162 operator self-verification; nuclear RG 1.164 (citation level, text BW);
  medical/packaging IQ/OQ/PQ (Guerra thesis, ISO 11607-2, FDA AM guidance); AM qualification (FDA AM, Serbian defence AM framework; NASA-STD-6030 cross-referenced to P0-10);
  shipbuilding (NAVSEA S9074 robotic-weld first article test, snippets only); castings (trade column; SFSA white paper BW); semiconductor (copy-exactly, abstract only);
  US transit rolling stock (1976 UMTA/JPL QA guideline); model-based FAI (NISTIR 7749); APQP/PPAP (Pop 2018, Rudolf 2022, Alvarado 2026, Rosa 2025 PhD with PPAP-E);
  change management and revalidation (Bergs 2020).
- Totals after snowball: 55 entries (31 seed + 24 snowball).
- Language sweep (2026-11-10) added 20 entries: ru (Russian aerospace FAI standard GOST R 56173-2014, GOST 15.309-98 test categories, a civil-aviation КПИ procedure, Russian PPAP analogue GOST R 51814.4 via a 2025 review);
  zh (aviation electromechanical 首件鉴定, abstract); ja (初期流動管理 early-stage control; rail 初品検査 of purchased parts); ko (최초양산품 품질보증, defence initial-production QA); de (legal thesis on Erstbemusterung;
  process-instrumentation Erstbemusterung guideline with uncertainty and sample-size rules); fr (aerospace "revue de premier article" supplier clause; ISO 19443 nuclear supply-chain QMS via a French lead);
  pt (master sample for checking-fixture validation; QS-9000 first-sample approval case); it (internal PPAP for in-house gears, PoliTO); pl (defence first production units and acceptance tests, Decision 116/MON);
  cs (buyer-side PPAP rejection and trigger statistics); uk (MoD type tests after changes to serial items); B3 scope additions: DFARS Part 209 (209.3 reserved; CSI qualification), classification-society product approval (BV NR266).
- Totals after language sweep: 75 entries (31 seed + 24 snowball + 20 language sweep).

### Topics (details in L2 below)
1. What FAI is and is not (definitions across sectors).
2. When FAI is triggered and when it is repeated (full vs partial/delta).
3. Process steps (planning, production of the first article, evaluation, nonconformance loop, approval).
4. Required records and report content.
5. How results are recorded and measurement-method requirements.
6. Per-cavity, per-tool, per-line and per-site practice.
7. Sector analogues where the term "FAI" is not used.
8. Digital / model-based FAI.
9. (snowball) Authority conformity inspection vs supplier FAI, risk-based substitution and waivers.
10. (snowball) Process qualification (IQ/OQ/PQ, preproduction article, frozen process) as the FAI analogue for processes whose output cannot be fully inspected.
11. (language sweep) National FAI regimes outside the IAQG/AIAG families: post-Soviet test categories (qualification, acceptance, periodic, type tests), Korean and Polish defence initial-production gates, Japanese early-stage control.

### Coverage and gaps
- Free primary texts read in this pass: FAA 8110.42D, 8110.119, 8120.22B; NPR 8735.2C; DLAD 9.3; AQAP-2110 (Czech parallel text); FDA AM guidance; UMTA/JPL 1976 guideline; NASA-STD-6030 (via P0-10 text);
  free previews of EN 9103:2023 and ISO 11607-2:2019.
- Still paywalled or walled (new in this pass): EN 9103, EN 9162, ISO 11607-2 (PW); RG 1.164 full text (nrc.gov BW); SFSA casting first-article white paper (BW); FTA procurement manual 2026 (BW);
  Polyte 2026 SSRN practitioner study on FAIR/PPAP documentation failures (BW); MATEC Pop 2018 PDF (BW); NAVSEA S9074 navy-hosted copy (navsea.navy.mil BW).
- Free primary texts read in the language sweep: Polish Decision 116/MON; DFARS Part 209; BV NR266; ISO 19443 national preview; Russian, Japanese, Korean, Czech, Portuguese and Italian articles and theses (see sources).
- Walled in the language sweep: GOST R 56173-2014 and GOST 15.309-98 texts (Russian official sites unreachable); Gaiser 1997 thesis (PW); Zhang & Xin 2024 full text (PW); CETYS FAI project (BW); Rheinmetall FAI guidelines (BW);
  theses.cz (BW); SciELO search (BW); prs.pl (BW); koreascience.kr and camet.org.cn / ttbz.org.cn (no connection); OpenAlex (429) and Crossref (429 late in the pass).
- Gaps remaining after snowball (status after language sweep 2026-11-10 in brackets):
  - Russian GOST 15.309 / qualification tests [recorded at catalogue level (gost-15-309-testing-acceptance-produced-goods_mgs_1998); Russian national FAI standard GOST R 56173-2014 found (PW);
    official Russian reading rooms rst.gov.ru, protect.gost.ru, docs.cntd.ru gave no connection; texts not read].
  - GJB 908A [no public confirmation of a 2024 edition; university-hosted GJB full texts are reposts and were excluded; Chinese industry (HB/QJ) or national (GB/T) FAI standards not found].
  - DoD FAI data item [DFARS 209.3 is reserved; DI-NDTI-80809B is in P0-05; no public DID number for the model-based FAI data item found; MBQ status after 2024 still open].
  - Shipbuilding / classification [one society's product-approval rule note read (BV NR266); IACS UR Z26 and other societies' type-approval rules not read; PRS publication blocked].
  - Semiconductor equipment: unchanged (no first-article source).
  - Electronics: unchanged (IPC designation-only in P0-10).
  - Oil and gas [API Q1 is in P0-05 (dup); API Q2, ISO 29001, API 20-series, IOGP JIP33 first-article clauses not checked]; ASME NQA-1 [in P0-05, PW]; EPRI dedication guides not searched.
  - Nuclear supply chain [ISO 19443 recorded from preview; whether it has a first-article clause unknown].
  - Construction products (EU CPR type determination / factory production control) and pressure equipment (PED) analogues: not searched (new gap seen in this pass).
  - Language-sweep gaps: Chinese journal full texts (CNKI/Wanfang/cqvip) closed; Korean KoreaScience and law.go.kr unreachable or identity-bound; SciELO and theses.cz bot-walled; Spanish FAI thesis (CETYS) blocked;
    Rheinmetall German defence FAI guidelines blocked (403); Turkish, Swedish, Dutch, Hungarian, Romanian not swept (no leads pointed to them beyond the seed-pass sl/hr/sv theses).

### Open questions (for later passes, not answered here)
- Seed questions remain open (published 9102C vs draft; number of first articles; acceptance of automated/volumetric reports; how uncertainty is stated in FAI records; MBQ DID status).
- Sources disagree on whether product-specific inspection fixtures may be used for FAI: EN 9102 lists designed tooling (check fixtures, CMM programs) as something FAI validates,
  while one prime instruction forbids special inspection tooling as the FAI medium (supplier-fai-instruction-qa-sp52_textron_2018) — recorded, not resolved.
- Production-lapse thresholds differ by source: 2 years (9102, Textron), 90 days for an additional first-article sample (DLAD), contract-defined (FAR).
- How a frozen-process concept (NASA QPP, copy-exactly, validated parameter window) maps onto 9102 partial-FAI rules is not stated by any source read.
- (language sweep) Several national regimes gate series production with a commission or customer ruling on the first production lot (Poland BZO/KBZO, Russia qualification tests, Korea 최초양산품 QA);
  how these relate to per-part FAI records (forms, characteristic accountability) is not stated by the sources read.
- (language sweep) Measurement-uncertainty rule of thumb in one buyer guideline (uncertainty ≤ 10 % of the smallest tolerance) vs accuracy-ratio wording in 9102C draft: no source reconciles them.

### Saturation state
- After the language sweep (2026-11-10): language sweep complete at the bound set by access; the area is not saturated overall (gap fill pending), but the per-language yield is falling.
- Evidence (last ten distinct steps of this pass, from the log): zh national/industry standards search 0 new; uk MoD search 1; J-STAGE "量産試作 品質保証" 0 of 20; CyberLeninka "освоение производства" 0 of 20;
  Dialnet 0; class-society search 1; DFARS 1; DID search 0; API Q1 0 (dup); NQA-1 0 (dup) -> 3 new in 10 steps; across the whole pass 20 new entries from about 55 queries/steps.
- Per language: most productive open sources were CyberLeninka (ru), J-STAGE (ja), issuer-hosted supplier guidelines (de, fr), thesis repositories (pt BDTD, it PoliTO, cs UTB) and official acts (pl, uk);
  Chinese, Korean and Spanish yields were limited by closed or walled databases rather than by absence of literature.
- Earlier evidence (snowball pass): English OpenAlex query pages fell to about 2-4 % new per page.

### Terminology (original-language terms collected)
- (language sweep 2026-11-10)
  - ru: контроль первого изделия (КПИ) = FAI; Акт КПИ; План по КПИ; Ведомость исполнения; КПИ в полном / неполном объеме; опытная партия; заключение о готовности к серийному производству;
    приемо-сдаточные / периодические / типовые / квалификационные испытания; процедура одобрения производственных деталей; гарантия отгрузки продукции (PSW); одобрение производства автомобильных компонентов.
  - zh: 首件鉴定 (GJB term), 配套产品, 有效性; 首件鉴定审查报告.
  - ja: 初期流動管理 (early-stage / initial-flow control), 定常流動, 変化点管理, 量産試作, 品質保証会議, 初品検査, 初品検査標準, 初回納入部品, 源流管理.
  - ko: 최초양산 (initial production), 최초양산품 품질보증, 초도생산품, 초도품검사, 형상확인 / PCA, 정부품질보증, 국방기술품질원.
  - de: Erstbemusterung, Erstmuster, Erstmusterprüfbericht (EMPB), Deckblatt, Neubemusterung, Anzeigepflicht, Freigabe mit Auflagen, Formnest, Kurzzeitfähigkeit (cmk), Prüfmerkmal, Erstmusterfreigabe.
  - fr: revue de premier article / contrôle de premier article (FAI), dossier premier article, gamme figée, qualification technique et industrielle, productibilité, interruption de fabrication; IPSN (= ITNS, ISO 19443).
  - it: campionatura, primo pezzo, ispezione del primo articolo, PPAP interno.
  - pt: aprovação de primeira amostra (PPAP), peça modelo (master sample), gabarito de controle.
  - es: inspección de primer artículo, primeros artículos estructurales.
  - pl: pierwsze egzemplarze produkcyjne, badania zdawczo-odbiorcze (BZO), badania kwalifikacyjne (BK), DTPS, RPW, orzeczenie; kontrola pierwszego artykułu / pierwszej sztuki.
  - cs: vzorování, krycí list, měrový protokol, životopis dílu, opravné vzorování, úroveň předložení; kontrola prvního kusu.
  - uk: типові випробування (type tests after changes), серійний зразок ОВТ, програма та методика випробувань.
  - en (marine, defence): type approval (TA), design assessment (DA), product certificate vs works certificate, HBV scheme, prototype testing; critical safety item (CSI), design control activity.
- en (additions this pass): conformity inspection, request for conformity, first article conformity, first article test (FAT), FAT waiver, proven source, first article exhibit,
  manufacturing standard, production readiness review (PRR), government mandatory inspection point (GMIP), insight vs oversight, acceptance data package (ADP),
  preproduction article, AM readiness review (AMRR), qualified part process (QPP), qualified material process (QMP), part production plan (PPP), installation/operational/performance qualification (IQ/OQ/PQ),
  revalidation, worst-case (OQ) runs, key characteristic (KC), substitute KC, operator self-verification, quality readiness level (QRL), PPAP-E, copy exactly, process freeze,
  first-sample approval (castings), full layout, scribed casting, soundness level, robotic-weld first article test, buyer vs producer FAI, first end item.
- es: control y validación dimensional, piezas de preproducción, Estándar de Inspección de Producto (EIP), calibrador GO/NO GO, inspección de primer artículo.
- cs: Požadavky NATO na ověřování kvality při návrhu, vývoji a výrobě (AQAP-2110), zástupce státního ověřování jakosti (ZSOJ = GQAR).
- de, fr, ja, zh, ru, uk, ko: see seed terms below (unchanged): Erstmusterprüfung, Erstbemusterung, Erstabmusterung, 首件检验, 首件鉴定, 初回製品検査, установочная серия, квалификационные испытания, перевірка першого виробу, 초도품검사.
- (seed list) en: first article inspection (FAI), FAI report (FAIR), first article test (FAT), first article approval, partial/delta FAI, full FAI, baseline part number,
  ballooned drawing / ballooning, design characteristic, key characteristic, critical characteristic, multiple characteristics, variables data, attribute data,
  designed tooling, digital product definition (DPD), first production run, layout inspection, first-off/last-off validation, production part approval (PPAP), part submission warrant (PSW),
  master sample, significant production run, run-at-rate, production process verification, mandatory inspection point (MIP), end item data package (EIDP),
  manufacturing readiness review (MRR), commercial-grade dedication, source inspection/verification, first mounting inspection (rail).
- de: Erstmusterprüfung, Erstmuster, Erstmusterprüfbericht, Bemusterung, Vorlagestufen, Produktionsprozess- und Produktfreigabe (PPF), PPF-Bericht, Deckblatt.
- ja: 初回製品検査 (FAI), 初回製品検査報告書 (FAIR), 設計特性, バルーン文書, 部分的 FAI / 全体的 FAI, ベースラインとなる部品番号, 変数データ / 属性データ, 測定の不確かさ.
- zh: 首件检验, 首件鉴定, 首件鉴定目录, 首件鉴定检验报告, 首件鉴定审查报告, 关键件/重要件, 关键工序, 人机料法环测, 生产技术基线清单.
- ru: установочная серия, первая промышленная партия, квалификационные испытания, постановка продукции на производство, освоение производства, литера О1, технологический контроль первой детали.
- uk: перевірка першого виробу, FAI-партія.
- ko: 초도품검사, 초도생산품.

## L2 topic digests

### 1. Definitions — what FAI is and is not
- Aerospace: planned, complete, independent, documented inspection/verification that prescribed production processes produced a conforming item
  [en-9102-2024-first-article-inspection_asdstan_2024, sjac-9102c-public-comment-draft_sjac_2023, as9102c-first-article-inspection_sae_2023];
  explicitly not a product-acceptance record [en-9102-2024-first-article-inspection_asdstan_2024];
  "independent" means verifier ≠ producer and verification equipment ≠ production equipment, to mitigate measurement error [en-9102-2024-first-article-inspection_asdstan_2024].
- Rail: set of inspection and verification activities to validate a production process [iso-22163-railway-qms_iso_2023].
- US government procurement: first article testing and approval as a contractual gate, approval / conditional approval / disapproval [far-subpart-9-3-first-article_gsa_2026].
- Automotive: production part approval proves understanding of design-record requirements and capability at quoted rate
  [ppap-4th-edition_aiag_2006, new-product-development-ppap-approach_hermans_2013]; layout inspection is only the complete dimensional measurement against the design record [iatf-16949-faqs_iatf_2026].
- China military: complete process and finished-part inspection of the first part to establish process and equipment capability [first-article-qualification-procedure_nuaa_2018];
  civil supplier practice frames it as verifying 6M conditions [supplier-quality-fai-management_chen_2026].
- Russia: qualification tests of the installation series / first industrial lot assess production readiness [gost-r-15-301-product-development-production_rosstandart_2016].
- Encyclopaedic overview and FAT vs FAI distinction [first-article-inspection_wikipedia_2026].

### 2. Triggers and re-accomplishment
- New part / first production run: aerospace [sjac-9102c-public-comment-draft_sjac_2023], automotive new parts [ppap-4th-edition_aiag_2006], China [first-article-qualification-procedure_nuaa_2018].
- Change triggers listed in 9102C draft: engineering change; change of source, process, inspection method, tooling, material or location; NC program change or media translation;
  natural/man-made event; corrective action from a previous FAI; two-year production break [sjac-9102c-public-comment-draft_sjac_2023];
  prime-contractor additions (design incl. firmware, component sourcing, facilities) and contractual break-in-production limits [mfc-quality-fai-guidebook_lockheed_2024].
- Government procurement triggers: not previously supplied, process/spec changes, long discontinuation, in-service problem, performance specification, need for manufacturing standard [far-subpart-9-3-first-article_gsa_2026].
- China military: major design change, major process-plan change, transfer to another factory, non-continuous batches [first-article-qualification-procedure_nuaa_2018];
  civil: equipment adjustment, material change, mould repair, restart after long stop [supplier-quality-fai-management_chen_2026].
- Exclusions: prototypes outside first production run, unmodified COTS/catalogue items, deliverable software (aerospace) [en-9102-2024-first-article-inspection_asdstan_2024];
  one-off items unless contracted [9102-faq-japanese_jaqg_2015]; R&D, QPL items, commercial items (FAR) [far-subpart-9-3-first-article_gsa_2026]; standard and carry-over parts (China) [first-article-qualification-procedure_nuaa_2018].
- Partial FAI against a baseline; similar parts by identical means may share FAI [sjac-9102c-public-comment-draft_sjac_2023, 9102-faq-japanese_jaqg_2015].
- Ongoing requalification: annual/periodic layout inspection and product requalification in automotive [iatf-16949-faqs_iatf_2026]; post-maintenance FAI checklists in wind energy [wind-turbine-fai-quality-assurance_zhang_2025].

### 3. Process steps
- Planning: documented FAI planning, responsible functions, sequencing of characteristics not measurable on the final product, DPD extraction, evidence per characteristic,
  approved special processes and sources, key characteristics, measuring equipment of suitable resolution/accuracy, customer review points
  [sjac-9102c-public-comment-draft_sjac_2023, fai-in-production-activity_rusu_2019, mfc-quality-fai-guidebook_lockheed_2024].
- Readiness reviews before first production: MRR before qualification model and first flight-standard product of each batch [ecss-q-st-20c-rev2-quality-assurance_ecss_2018];
  production readiness reviews and MRLs in US defence [alternative-ppap-weapon-systems-readiness_ireland_2017].
- Execution: first article from first production run under series conditions [sjac-9102c-public-comment-draft_sjac_2023]; significant production run (1 h to 1 shift, ≥ 300 parts) [supplier-development-manual-section-02_astemo_2026];
  government witnessing and notice periods [far-subpart-9-3-first-article_gsa_2026, mfc-quality-fai-guidebook_lockheed_2024]; MIPs with customer [ecss-q-st-20c-rev2-quality-assurance_ecss_2018];
  FAI team and qualification meeting [first-article-qualification-procedure_nuaa_2018].
- Evaluation and nonconformance loop: check documents, certificates, sources, tooling, characteristic coverage, marking; record NC on Form 3, corrective action, partial/full re-FAI
  [sjac-9102c-public-comment-draft_sjac_2023]; "not complete" status until closed [mfc-quality-fai-guidebook_lockheed_2024]; FAI PASS / FAIL flow in PCBA [improving-fai-electronics-production_liakh_2025].
- Customer verification: re-measurement by the customer's layout department [supplier-development-manual-section-02_astemo_2026]; source inspection reproduces FAI measurements, sometimes by an alternate method [model-authorized-product-realization_snl_2018].
- Sector analogues: process validation under ISO 13485 / QMSR [qmsr-21cfr820_fda_2026, iso-13485-medical-devices-qms_iso_2016]; dedication acceptance methods 1–4 [ip-43004-commercial-grade-dedication_nrc_2023];
  first-off/last-off validation of job set-ups [iatf-16949-faqs_iatf_2026].

### 4. Required records and report content
- 9102 Forms 1–3 (part number accountability; materials, special processes, functional testing; characteristic accountability) with R / CR / O fields
  [sjac-9102c-public-comment-draft_sjac_2023, fai-in-production-activity_rusu_2019, en-9102-2024-first-article-inspection_asdstan_2024]; equivalent forms allowed with same field numbers [9102-faq-japanese_jaqg_2015].
- PPAP 18 elements incl. dimensional results, MSA, initial process studies, PSW [new-product-development-ppap-approach_hermans_2013, ppap-4th-edition_aiag_2006].
- First article test report contents set by contract [far-subpart-9-3-first-article_gsa_2026]; DoD model-based FAI data via DID/CDRL [model-based-first-article-inspection_ndia_2024].
- China: FAI list, inspection report (characteristic, drawing requirement, class, result, inspector), review report, production-condition records [first-article-qualification-procedure_nuaa_2018].
- Space: EIDP and DRB [ecss-q-st-20c-rev2-quality-assurance_ecss_2018].
- Retention: FAIR kept during production and at least as long as customer/regulatory requirements [sjac-9102c-public-comment-draft_sjac_2023];
  PPAP records part-active life + 1 year (+50 years for one end customer), master sample + 3 years [supplier-development-manual-section-02_astemo_2026]; medical record control [qmsr-21cfr820_fda_2026].

### 5. Recording results and measurement-method requirements
- Variables data to the tolerance's decimal places in the drawing's primary units; attributes only when no variables method or untoleranced [sjac-9102c-public-comment-draft_sjac_2023].
- Multiple characteristics: individual values or min/max, nonconforming instances separately [fai-in-production-activity_rusu_2019]; "multiple actuals" for "n places" [mfc-quality-fai-guidebook_lockheed_2024].
- Automated inspection outputs may be referenced as pass/fail with attached report if traceable to characteristic numbers and directly comparable [fai-in-production-activity_rusu_2019].
- Measuring method recorded per characteristic [supplier-development-manual-section-02_astemo_2026, mfc-quality-fai-guidebook_lockheed_2024]; gauge R&R expected for close tolerances [mfc-quality-fai-guidebook_lockheed_2024];
  method choice to consider accuracy ratio and measurement uncertainty [sjac-9102c-public-comment-draft_sjac_2023]; MSA as PPAP element [new-product-development-ppap-approach_hermans_2013].
- Characteristics not measurable on the final product verified in process or destructively [sjac-9102c-public-comment-draft_sjac_2023]; hold points / MIPs where later inaccessible
  [ecss-q-st-20c-rev2-quality-assurance_ecss_2018, ip-43004-commercial-grade-dedication_nrc_2023].
- Volumetric/X-ray methods appear as FAI evidence in electronics (X-ray of hidden joints) [improving-fai-electronics-production_liakh_2025]; optical 3D nominal–actual per cavity [risk-reduction-dimension-inspection-injection-molded_braga_2017].

### 6. Per-cavity, per-tool, per-line, per-site practice
- One piece per cavity, 100 % layout, cavity identification, dimensional results for every cavity, mould, pattern, die, cell and line; master sample per cavity [supplier-development-manual-section-02_astemo_2026].
- "Usually a minimum of six pieces" per product/process combination in PPAP dimensional results (secondary statement) [new-product-development-ppap-approach_hermans_2013].
- Cavity-to-cavity variation and cross-cavity assembly combinations analysed at first validation [risk-reduction-dimension-inspection-injection-molded_braga_2017].
- Same-facility clause for first article and production [far-subpart-9-3-first-article_gsa_2026];
  factory transfer as trigger [first-article-qualification-procedure_nuaa_2018]; change of location as trigger [sjac-9102c-public-comment-draft_sjac_2023].
- Aerospace FAI is per part number with one or more representative items; assemblies and sub-assemblies have separate FAIs [en-9102-2024-first-article-inspection_asdstan_2024, sjac-9102c-public-comment-draft_sjac_2023].

### 7. Sector analogues without the term "FAI"
- Medical: QMSR + ISO 13485 design transfer and process validation [qmsr-21cfr820_fda_2026, iso-13485-medical-devices-qms_iso_2016].
- Nuclear: commercial-grade dedication, critical characteristics [ip-43004-commercial-grade-dedication_nrc_2023].
- Space: MRR, MIPs, EIDP, DRB [ecss-q-st-20c-rev2-quality-assurance_ecss_2018].
- Russia: qualification tests of first industrial lot [gost-r-15-301-product-development-production_rosstandart_2016].
- Automotive in-series: layout inspection, product audit, first-off/last-off [iatf-16949-faqs_iatf_2026, iatf-16949-automotive-qms_iatf_2016].
- Generic: ISO 9001 production and release clauses [iso-9001-qms-requirements_iso_2015]; aerospace QMS hook [en-9100-aerospace-qms_iaqg_2018].

### 8. Digital and model-based FAI
- DPD characteristics must be extracted when 2D drawings are incomplete [sjac-9102c-public-comment-draft_sjac_2023, en-9102-2024-first-article-inspection_asdstan_2024].
- DoD MBQ pilot: FAI data as SysML profile/QIF/AS9102C-compliant outputs via a DID [model-based-first-article-inspection_ndia_2024].
- Drawing-based vs model-based FAI effort compared [model-authorized-product-realization_snl_2018].
- Characteristic identification by sheet zone or 3D coordinates [first-article-inspection_wikipedia_2026, mfc-quality-fai-guidebook_lockheed_2024].
- Cross-reference: QIF and AS9102 form schemas are recorded in P0-03 / P0-05.

### Snowball additions to topics 1-8 (2026-11-09)
- Definitions: FAI verifies a production process is set up to produce conforming hardware and its controlling documents are adequate [transit-vehicle-qa-program-guidelines_witkin_1976];
  FAI defined via AS9102 for prime flow-down [supplier-fai-instruction-qa-sp52_textron_2018]; authority "conformity inspection" as the civil-aviation analogue
  [pma-procedures-order-8110-42d_faa_2014, production-approval-procedures-8120-22b_faa_2025]; "first article test" for a robotic welding programme [welding-brazing-qualification-s9074-aq-gib-010-248_navsea_1995];
  preproduction article that "follows the intent of AS9102" but extends to material internal quality (NASA-STD-6030 AMR-31, recorded in P0-10 as nasa-std-6030-am-requirements-spaceflight_nasa_2021).
- Triggers: 9102 list repeated by a prime [supplier-fai-instruction-qa-sp52_textron_2018]; DLAD: major data change, lapse > 90 days, change of facility, process, material, drawing, specification or source
  [dlad-subpart-9-3-first-article_dla_2024]; authority re-inspection on new articles or relocation [production-approval-procedures-8120-22b_faa_2025]; AM revalidation triggers incl. build-prep software,
  powder reuse, build layout, machine move [am-medical-devices-technical-considerations_fda_2017]; QPP change rules, added machines [nasa-std-6030 in P0-10]; equipment change revalidation (press swap)
  [injection-moulding-validation-heart-valve-packaging_guerra_2020]; packaging process changes and revalidation clause [iso-11607-2-packaging-process-validation_iso_2019];
  extent of revalidation by change level [alternative-manufacturing-changes-safety-critical_bergs_2020]; process freeze in fab ramp-up [copy-exactly-ramp-up-strategy_terwiesch_2004].
- Exemptions and waivers: FAT not applied to reverse-engineered, qualified-product, commercial or data-less items; waiver after delivery within 5 years (3 for critical safety items) with no changes
  [dlad-subpart-9-3-first-article_dla_2024]; catalogue hardware, COTS, raw stock and FAI within two years exempt [supplier-fai-instruction-qa-sp52_textron_2018];
  supplier FAI report replaces authority conformity inspection for non-safety-significant parts [pma-streamlined-process_faa_2012]; spot-check conformity once quality system provisionally approved
  [production-approval-procedures-8120-22b_faa_2025].
- Process steps: PRR entrance/success criteria incl. GMIPs and agreed acceptance data package [hardware-qa-program-requirements-npr-8735-2c_nasa_2021]; AMRR before first deliverable part [nasa-std-6030 in P0-10];
  validation protocol, IQ/OQ (2³ worst-case runs)/PQ (3 lots) [injection-moulding-validation-heart-valve-packaging_guerra_2020]; IQ/OQ/PQ for metal AM then part qualification and functional test
  [am-quality-assurance-framework-defence_zivkovic_2026]; KC seven-stage model incl. trial parts and MSA [en-9103-key-characteristics-variation_asdstan_2023];
  APQP dimensional validation steps (critical dimensions, fixtures, inspection standard, GRR) [apqp-dimensional-validation-busbar_alvarado_2026];
  QRL-based selection of part numbers needing expanded PPAP incl. FAI [qradle-quality-readiness-ppap-e_rosa_2025]; castings sample run under normal conditions [casting-sampling-process_charbauski_2020].
- Records: FAT report in DID DI-NDTI-80809B format with confirmation that production uses the same process and facility; exhibits shipped with drawings used and certs; retention of approved units
  as manufacturing standard [dlad-subpart-9-3-first-article_dla_2024]; conformity inspection record Form 8100-1 [production-approval-procedures-8120-22b_faa_2025]; FAIR tree across tiers
  [qradle-quality-readiness-ppap-e_rosa_2025]; FAIR not part of DoD TDPs (2010 workshop finding) [mbe-tdp-requirements_frechette_2011]; material certs to specification, MRB records in FAI package
  [supplier-fai-instruction-qa-sp52_textron_2018].
- Measurement: CMM reports for model-defined parts must show points, tolerances and actuals; special inspection tooling not to be the FAI medium [supplier-fai-instruction-qa-sp52_textron_2018];
  casting dimensional evidence as scribed castings, CMM reports or 3D scans; radiographic soundness levels [casting-sampling-process_charbauski_2020]; CT/micro-CT named as acceptance NDE for AM devices,
  choice to be documented [am-medical-devices-technical-considerations_fda_2017]; sample sizes 59 / AQL 13-of-163, Cpk/Ppk > 1.33 [injection-moulding-validation-heart-valve-packaging_guerra_2020];
  %GRR < 10 %, ndc ≥ 5 criteria applied [apqp-dimensional-validation-busbar_alvarado_2026]; MSA within KC management [en-9103-key-characteristics-variation_asdstan_2023].
- Per-tool / per-site: first item from tooling, jigs and fixtures; NC tapes proven by FAI [transit-vehicle-qa-program-guidelines_witkin_1976]; build-volume placement limits per machine, machine-to-machine
  differences [am-medical-devices-technical-considerations_fda_2017, am-quality-assurance-framework-defence_zivkovic_2026]; facility relocation [production-approval-procedures-8120-22b_faa_2025, dlad-subpart-9-3-first-article_dla_2024].
- Independence: operator self-verification programmes (EN 9162) vs 9102 independence [en-9162-operator-self-verification_asdstan_2018]; producer vs buyer FAI [transit-vehicle-qa-program-guidelines_witkin_1976];
  first-/second-party and government surveillance [hardware-qa-program-requirements-npr-8735-2c_nasa_2021].
- Sector analogues: nuclear dedication guide [rg-1-164-dedication-commercial-grade-items_nrc_2024]; NATO contract QMS without FAI clause [aqap-2110-quality-design-development-production_nato_2016];
  APQP in aerospace [apqp-concept-aerospace-industry_pop_2018]; APQP core-tool mapping [ppap-quality-planning-tools_rudolf_2022].

### Language-sweep additions to topics 1-11 (2026-11-10)
- Definitions: Russian civil aviation renders FAI as контроль первого изделия with an Акт КПИ approved by the customer and a statement of readiness for series production [fai-procedure-civil-aviation_blagikh_2017];
  Russian national aerospace FAI standard scope mirrors 9102 (assemblies, parts incl. castings and forgings; excludes catalogue items and delivered software) [gost-r-56173-first-article-inspection-aerospace_rosstandart_2014];
  French supplier clause: FAI validates conformity and producibility [supplier-quality-requirements-iav011_aviatec_2021]; Korean defence: initial-production QA assesses mass-production feasibility and conformity to the
  post-development specification [initial-product-software-qa-weapon-system_yu_2021]; Japanese automotive: early-stage control is a designated special-management period until stable production [initial-flow-control-overseas-subsidiary_takanashi_2016].
- Triggers: 9102-style full/partial lists in Russian practice (break > 2 years, new site, sub-supplier change, NC program change for critical operations, special-process parameter change) [fai-procedure-civil-aviation_blagikh_2017];
  French clause uses 24 months [supplier-quality-requirements-iav011_aviatec_2021]; rail purchased parts: new supplier, new design or design change [rolling-stock-manufacturing-reliability_hasunuma_2004];
  process-instrumentation buyer: relocation, process change, new/modified/replacement tools, tool rebuild or major maintenance, restart after tool failure, sub-component or material change [initial-sample-guideline-process-instrumentation_endress_2016];
  measured trigger shares at one automotive buyer: new part 78 %, new supplier 20 %, others < 1 % each [ppap-process-improvement-automotive_bartik_2021]; Ukrainian type tests after any design or technology change of serial items [type-tests-serial-weapons-changes_mou_2024].
- Process steps and gates: 4-stage КПИ (planning, readiness, pilot lot, execution) [fai-procedure-civil-aviation_blagikh_2017]; commission-led acceptance tests of first production units with a ruling on series production [military-equipment-acquisition-decision-116-mon_mon_2021];
  test categories qualification / acceptance / periodic / type [gost-15-309-testing-acceptance-produced-goods_mgs_1998]; design reviews and QA meetings 0-3 ending the initial-flow period [initial-flow-control-overseas-subsidiary_takanashi_2016];
  marine type approval vs per-unit design assessment, product vs works certificates [survey-materials-equipment-classification-nr266_bureau-veritas_2026]; DoD: no FAT supplement (DFARS 209.3 reserved), CSI source approval by the design control activity [dfars-part-209-contractor-qualifications_dod_2026].
- Records: Erstmusterprüfbericht with ballooned drawings, flagged nonconforming dimensions, measuring equipment per dimension, material evidence, process flow and control plan [initial-sample-guideline-process-instrumentation_endress_2016];
  most PPAP rejections at one buyer are document errors (wrong/outdated drawing revision, material-data entries, part number, part history) rather than measured nonconformities [ppap-process-improvement-automotive_bartik_2021];
  Russian PPAP analogue GOST R 51814.4-2004 and three approval statuses [ppap-russian-practice_ibragimov_2025]; 14-element QS-9000-era PPAP case [first-sample-approval-qs9000-case_souza_1998].
- Measurement: guide value measurement uncertainty ≤ 10 % of the smallest tolerance; every cavity; ≥ 3 parts for non-tool-bound parts; cmk/cpk > 1.67 on ≥ 50 parts for marked characteristics
  [initial-sample-guideline-process-instrumentation_endress_2016]; MSA of hand gauges and in-line measuring machines inside an internal PPAP [internal-ppap-e-axle-gears_cappello_2023];
  master samples to validate checking fixtures, possibly made by AM [master-sample-additive-manufacturing-ppap_fischer_2021].
- Sector analogues: nuclear supply-chain QMS with graded approach and ITNS determination [iso-19443-nuclear-supply-chain-qms_iso_2018]; marine class product approval [survey-materials-equipment-classification-nr266_bureau-veritas_2026];
  legal status of initial-sample approval in OEM–supplier contracts [erstbemusterung-legal-problems-automotive_gaiser_1997]; aviation electromechanical 首件鉴定 practice [fai-aviation-electromechanical-equipment_zhang_2024].

### Cross-area notes
- VDA Band 2 (PPF) is recorded in P0-05 as vda2-ppf_vda_2026; its free online PDF is excluded as grey (DRM) in P0-05 and P0-01.
- NASA-STD-6030 (P0-10), ISO/ASTM AM qualification standards (P0-05, designation only) and IPC standards (P0-10, designation only) are cross-referenced, not duplicated.
- Report formats (9102 forms, PSW, QIF Results) overlap with P0-05; measurement uncertainty and MSA overlap with P0-06; DPD/MBD overlap with P0-03.
- (language sweep) API Q1 and ASME NQA-1 are recorded in P0-05 (api-spec-q1-oil-gas-qms_api_2023, asme-nqa-1-nuclear-qa_asme_2024); DI-NDTI-80809B in P0-05; master-sample entry also tagged P0-09; Endress and Cappello entries tagged P0-06 (uncertainty/MSA rules).
