# P0-01 — FAI processes across industries — digest

pass-state: snowball in-progress since 2026-11-09 (P0-01-snowball)
progress: 16 new entries so far (APQP/PPAP, FAA PMA/PC orders, medical IQ/OQ/PQ thesis, ISO 11607-2, EN 9103, EN 9162, NPR 8735.2C, Textron QA-SP52, RG 1.164, NISTIR 7749, NAVSEA S9074 welding first article, castings sampling column); remaining: semiconductor, IPC designations, AM (FDA AM guidance, ISO/ASTM 52920 designation), DLAD/DFARS, FTA rail, DoD FAI DID, NATO AQAP, OpenAlex forward cites of remaining seed items.

## L3 overview

### Scope covered in the seed pass
- Aerospace (IAQG 9102 family, 9100, 9145), defence procurement (US FAR first article approval, prime-contractor guidance, DoD model-based FAI),
  automotive (AIAG PPAP, IATF 16949 and FAQ; VDA Band 2 is recorded by P0-05), medical devices (US QMSR, ISO 13485),
  nuclear (NRC commercial-grade dedication), energy (wind-turbine installation FAI), nuclear-security product realisation (model-based vs drawing-based FAI),
  rail (ISO 22163), space (ECSS-Q-ST-20C), generic QMS (ISO 9001), electronics/PCBA, composites, injection moulding (per cavity),
  plus regional systems: Japan (SJAC 9102), China (首件鉴定 / 首件检验), Russia (qualification tests of the first industrial lot), Ukraine (electronics FAI).
- 31 entries: 15 standards/regulations (9 PW, 6 free), 3 free regulator/standard-owner interpretations, 4 company/institution guidance documents,
  7 journal/conference papers (4 read in full, 3 abstract only), 1 thesis, 1 encyclopaedia page.

### Topics (details in L2 below)
1. What FAI is and is not (definitions across sectors).
2. When FAI is triggered and when it is repeated (full vs partial/delta).
3. Process steps (planning, production of the first article, evaluation, nonconformance loop, approval).
4. Required records and report content (forms, fields, characteristic accountability, retention).
5. How results are recorded (variables vs attributes, multiple characteristics, automated-inspection reports, measurement method and uncertainty).
6. Per-cavity, per-tool, per-line and per-site practice.
7. Sector analogues where the term "FAI" is not used (medical process validation, nuclear dedication, space MIPs/MRR, Russian qualification tests, IATF layout inspection).
8. Digital / model-based FAI (DPD characteristics, QIF, SysML, model-based data sets).

### Coverage and gaps
- Primary texts read in full or near-full for free: SJAC 9102C draft (Rev C requirements), EN 9102:2024 preview (scope, definitions), FAR 9.3, QMSR, ECSS-Q-ST-20C,
  IATF FAQ, NRC IP 43004, JAQG 9102 FAQ.
- Paywalled primary texts not read: AS9102C, EN 9102 body, AIAG PPAP, IATF 16949, ISO 13485, ISO 22163, EN 9145, EN 9100, ISO 9001.
- Gaps for later passes:
  - IAQG SCMH 3.2 Rev C guidance (registration wall) and IAQG public pages (bot wall).
  - AS9103 / EN 9103 key characteristics; AS9145 detail; NADCAP / special-process links.
  - Medical: GHTF/SG3/N99-10 process validation (bot wall); IQ/OQ/PQ literature; injection-moulding per-cavity validation in medical devices.
  - Defence: DLA ASSIST DIDs for FAI (legacy DI-T-4901/4902; new MBQ FAI DID), DFARS/DLAD first article provisions, AFMCI 23-110 (bot wall), NATO AQAP-2110 and related.
  - Energy: API Spec Q1/Q2 and oil-and-gas product qualification; ASME NQA-1; EPRI dedication guidance (likely RW/PW); power-generation and turbine-part FAI.
  - Rail: IRIS FAI guideline (likely RW via IRIS portal); EN 15085; US transit FTA/APTA first article practice.
  - Other sectors not yet searched: shipbuilding/marine, electronics IPC (IPC-A-610 / J-STD first article), castings and forgings (first-article layout for castings),
    additive manufacturing qualification (first article for AM builds), consumer goods, semiconductor equipment, pharmaceutical packaging, firearms.
  - Languages: German (Erstmusterprüfung, Erstmusterprüfbericht, EMPB, Bemusterung), French (inspection premier article, échantillons initiaux),
    Chinese (首件检验 GB/T and HB standards, GJB 908A), Japanese (初回製品検査, 初品検査), Korean (초도품검사, 초도생산품), Russian (установочная серия, квалификационные испытания),
    Polish, Czech, Spanish (inspección de primer artículo), Portuguese (inspeção do primeiro artigo; PPAP theses), Italian.
  - Doctoral theses on FAI are absent from the seed results; only master-level theses were found (several in Nordic, Slavic and Portuguese repositories).

### Open questions (for later passes, not answered here)
- Whether the published SJAC 9102C and AS9102C differ from the 2023 SJAC public-comment draft read here.
- How sectors define the number of first articles (one representative item vs "usually six pieces" in PPAP vs one per cavity) — sources state different conventions.
- How automated inspection outputs (e.g. CMM or volumetric reports) are accepted as FAI evidence beyond the 9102 rule that attached reports must be traceable
  to characteristic numbers and directly comparable to the design characteristic.
- How measurement uncertainty is expected to be stated in an FAI record (9102C draft only advises considering accuracy ratio and uncertainty when choosing a method).
- Status of the DoD model-based FAI DID after 2024.

### Saturation state
- Not saturated. Seed pass only; most of the last ten queries still returned new and relevant material (new sectors or new regional systems),
  so the new-item rate is well above 10 %.

### Terminology (original-language terms collected)
- en: first article inspection (FAI), FAI report (FAIR), first article test (FAT), first article approval, partial/delta FAI, full FAI, baseline part number,
  ballooned drawing / ballooning, design characteristic, key characteristic, critical characteristic, multiple characteristics, variables data, attribute data,
  designed tooling, digital product definition (DPD), first production run, layout inspection, first-off/last-off validation, production part approval (PPAP), part submission warrant (PSW),
  master sample, significant production run, run-at-rate, production process verification, mandatory inspection point (MIP), end item data package (EIDP),
  manufacturing readiness review (MRR), commercial-grade dedication, source inspection/verification, first mounting inspection (rail).
- de: Erstmusterprüfung, Erstmuster, Erstmusterprüfbericht, Bemusterung, Vorlagestufen, Produktionsprozess- und Produktfreigabe (PPF), PPF-Bericht, Deckblatt (from search-result snippets and the P0-05 record).
- ja: 初回製品検査 (FAI), 初回製品検査報告書 (FAIR), 設計特性, バルーン文書, 部分的 FAI / 全体的 FAI, ベースラインとなる部品番号, 変数データ / 属性データ, 測定の不確かさ.
- zh: 首件检验 (first-article inspection, civil), 首件鉴定 (first-article qualification, military), 首件鉴定目录, 首件鉴定检验报告, 首件鉴定审查报告, 关键件/重要件, 关键工序, 人机料法环测, 生产技术基线清单.
- ru: установочная серия, первая промышленная партия, квалификационные испытания, постановка продукции на производство, освоение производства, литера О1.
- uk: перевірка першого виробу, FAI-партія.
- ko: 초도품검사 (first article inspection, defence), 초도생산품.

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

### Cross-area notes
- VDA Band 2 (PPF) is recorded in P0-05 as vda2-ppf_vda_2026; its free online PDF is excluded as grey (DRM) in P0-05 and P0-01.
- Report formats (9102 forms, PSW, QIF Results) overlap with P0-05; measurement uncertainty and MSA overlap with P0-06; DPD/MBD overlap with P0-03.
