# P0-01 — FAI processes across industries — sources (L1)

## Aerospace

### as9102c-first-article-inspection_sae_2023
- cite: SAE AS9102C:2023 Aerospace Series — First Article Inspection Requirements (Rev C, issued 2023-06-28, status: current; 22 pp.)
- copyright: PW
- scope: Sets requirements for performing and documenting First Article Inspection (FAI) of aerospace parts and assemblies.
  The requirements add to, and do not replace, customer, statutory and regulatory requirements; statutory/regulatory requirements take precedence on conflict.
  Public descriptions (reseller pages, encyclopaedia) state it defines FAI as a complete, independent, documented physical and functional inspection
  verifying that prescribed production methods produce an acceptable item, and that it supplies the report forms:
  Form 1 (part number accountability), Form 2 (product accountability: raw material, special processes, functional testing),
  Form 3 (characteristic accountability, verification and compatibility evaluation), with characteristics uniquely identified on a ballooned drawing or 3D model.
- governs: when FAI is required (new part, change in design, process, location, tooling, after lapse of production), full vs partial (delta) FAI,
  required evidence, FAI report (FAIR) content and forms.
- related: IAQG 9102 (international family); EN 9102:2024 (Europe, ASD-STAN/CEN); SJAC 9102 (Japan; see sjac-9102c-public-comment-draft_sjac_2023); earlier AS9102 (2000), AS9102A (2004), AS9102B (2014);
  AS9100/EN 9100 (QMS clause 8.5.1.3 production process verification); AS9145 (APQP/PPAP, FAI is a Phase 4 deliverable).
- source-of-info: https://www.dinmedia.de/en/standard/sae-as-9102c/370387133 ; https://knowledge.bsigroup.com/products/aerospace-series-first-article-inspection-requirements
- purchase: DIN Media EUR 203.30 incl. VAT (EUR 190.00 excl.), checked 2026-11-08; SAE store page did not render; ANSI webstore HTTP 403.
- found: 2026-11-08 WebSearch "SAE AS9102C first article inspection requirement standard"
- areas: P0-01, P0-05

### en-9102-2024-first-article-inspection_asdstan_2024
- cite: EN 9102:2024 Aerospace series — First article inspection requirements (prepared by ASD-STAN, CEN; supersedes EN 9102:2015; status: current; national adoption by 2024-09; e.g. SIST EN 9102:2024, DIN EN 9102:2025-01 60 pp. DE/EN)
- copyright: PW (publisher preview of front matter, scope and clauses 1–3 is free to read)
- read-copy: https://cdn.standards.iteh.ai/samples/76081/618085a7b63c49819e71ececc24f5349/SIST-EN-9102-2024.pdf (publisher preview, 11 pp.; library/en-9102-2024-preview_cen_2024.pdf)
- scope: Requirements for performing and documenting FAI; complementary to customer and statutory/regulatory requirements, which prevail on conflict.
  Revision emphasises FAI planning, evaluation and re-accomplishment and aligns with EN 9100.
  States it was written for aviation, space and defence but may be used by any sector needing a standardised FAI process.
  Purpose (own words): verify and validate that product-realisation processes can produce characteristics meeting engineering/design requirements,
  using a multi-disciplinary team; FAI is explicitly not a product-acceptance record (FAI verifies processes via the product;
  absence of FAI does not mean nonconformance).
  Applies to assemblies, sub-assemblies, detail parts including castings and forgings, and modified COTS/standard catalogue items, each with its own FAI;
  flows down to suppliers that produce design characteristics and to special-process suppliers (who may report on a FAIR or a detailed certificate of conformance).
  Not applicable (unless contracted) to development/prototype parts outside the first production run, unmodified COTS/catalogue items, or deliverable software
  (these are listed in the assembly FAIR's part-number index).
- governs: clause 4 structure (from the table of contents): 4.1 FAI planning, 4.2 part requirements, 4.3 digital product definition (DPD) requirements,
  4.4 evaluation activities, 4.5 nonconformance handling, 4.6 partial FAI or re-accomplishment, 4.7 documentation, retained documented information;
  Annex B (normative) Forms 1–3 with instructions.
- definitions noted (own words): design characteristic = dimensional, visual, functional, mechanical and material features/properties that make up the design,
  including in-process locating features (e.g. additive manufacturing, target-machined or as-cast/as-forged dimensions, weld/braze joint preparation)
  and process-output material properties (coating thickness, hardness, conductivity);
  ballooned document / ballooned design characteristic = every characteristic on drawings, purchase order or DPD given a unique sequential identifier;
  baseline part number = configuration from the previous FAI to which a partial FAI refers;
  designed tooling = product-specific tooling made to validate characteristics, the definition cites check fixtures and CMM programs as examples;
  DPD = digital files disclosing requirements, e.g. 3D model with reduced 2D sheets, or 3D model with characteristics as text;
  FAI = planned, complete, independent, documented inspection/verification that prescribed production processes produced a conforming item;
  "independent" is explained as mitigating measurement error: verifier differs from producer, operator self-verification is not independent,
  and verification equipment should differ from production equipment;
  first production run = initial group of one or more parts from the planned production process;
  multiple characteristics = identical characteristics at several locations defined once (e.g. "4 places");
  attribute data = conform/not-conform appraisal.
- related: SAE AS9102C (Americas), SJAC 9102 (Japan; see sjac-9102c-public-comment-draft_sjac_2023), IAQG 9102 family; normative reference ISO 9000; IAQG online dictionary.
- source-of-info: https://standards.iteh.ai/catalog/standards/cen/7e1ac91d-1dd8-4d8d-b376-59609c61fd75/en-9102-2024 ; https://www.dinmedia.de/de/norm/din-en-9102/377807227
- purchase: not priced in the checked pages (iTeh catalogue, DIN Media); checked 2026-11-08.
- found: 2026-11-08 WebSearch "EN 9102:2024 aerospace series first article inspection requirements ASD-STAN"
- areas: P0-01, P0-05, P0-03

### en-9100-aerospace-qms_iaqg_2018
- cite: EN 9100:2018 / SAE AS9100D (2016) / SJAC 9100 — Quality management systems — Requirements for aviation, space and defence organizations (IAQG 9100 Rev D; status: current as cited by the sources read; revision status not checked)
- copyright: PW
- scope: Aerospace sector QMS built on ISO 9001:2015. Clause 8.5.1.3 "production process verification" requires production-process verification activities
  (per fai-in-production-activity_rusu_2019) that can be met by an FAI on a representative item from the first production run; 9102 is one means of compliance, not mandatory for 9100
  (per 9102-faq-japanese_jaqg_2015, answer F2, Rev C era equivalent of former 7.5.1.1). Also covers key characteristics, special processes, configuration management and counterfeit-part prevention.
- governs: the QMS requirement that FAI implements in aerospace; EN 9102 and EN 9145 are aligned to it.
- related: ISO 9001:2015; EN 9102:2024 / AS9102C / SJAC 9102C; EN 9145; EN 9103 / AS9103 (variation management of key characteristics).
- source-of-info: secondary statements in fai-in-production-activity_rusu_2019 and 9102-faq-japanese_jaqg_2015; certification-body blog pages found by search not used (§ 4.3, grey).
- purchase: not checked.
- found: 2026-11-08 WebSearch "EN 9100:2018 AS9100D 8.5.1.3 production process verification first article inspection standard page"
- areas: P0-01

### en-9145-apqp-ppap-aerospace_asdstan_2018
- cite: EN 9145:2018 / BS EN 9145:2018 / SAE AS9145 (2016) Aerospace series — Requirements for Advanced Product Quality Planning and Production Part Approval Process (status: current per BSI 2026-11-08)
- copyright: PW
- scope: Requirements for performing and documenting APQP and PPAP in aviation, space and defence; complementary to contractual and statutory requirements, which prevail on conflict.
  APQP is described as running from initial product needs through product definition, production planning, product and process validation (PPAP),
  product use and post-delivery service. Designed to work together with EN 9100, EN 9102 (FAI), EN 9103 (variation management of key characteristics) and EN 9110.
  The encyclopaedia entry on FAI states FAI is a Phase 4 (product and process validation) deliverable of AS9145 APQP/PPAP.
- governs: phase-gated planning that leads to FAI and part approval in aerospace; PPAP package content (details not in public pages).
- related: AIAG PPAP 4th ed. and APQP (automotive origin); EN 9102 / AS9102; EN 9103 / AS9103; IAQG SCMH 9145 guidance (registration needed).
- source-of-info: https://knowledge.bsigroup.com/products/aerospace-series-requirements-for-advanced-product-quality-planning-and-production-part-approval-process ;
  https://standards.iteh.ai/catalog/standards/cen/3a130703-e988-4bf3-b37a-e1f889793361/en-9145-2018
- purchase: price not shown on BSI page; checked 2026-11-08.
- found: 2026-11-08 WebSearch "EN 9145 APQP PPAP aerospace standard preview iteh"
- areas: P0-01, P0-05

### first-article-inspection_wikipedia_2026
- cite: Wikipedia contributors (2025, last edit 2025-11-16). First article inspection. English Wikipedia. https://en.wikipedia.org/wiki/First_article_inspection (oldid 1322413755)
- type: web
- tier: T4
- copyright: OL:CC-BY-SA-4.0
- read-copy: https://en.wikipedia.org/wiki/First_article_inspection (library/first-article-inspection_wikipedia_2026.html)
- found: 2026-11-08 PROJECT.md footnote
- areas: P0-01
- summary: Short, flagged-for-quality article. Describes FAI as production-validation of a new or modified process, done by the supplier and reviewed by the purchaser,
  on the first part or a sample from the first batch, usually as a purchase-order requirement, possibly by a subcontracted metrology lab.
  Lists purposes: check drawings reflect design changes, verify every process parameter (not only critical dimensions), verify tooling, verify production capability.
  Distinguishes First Article Test (FAT, special tests often at third-party labs) from FAI.
  Names AS9102 / EN 9102 / SJAC 9102 and Forms 1–3; mentions characteristic identification by grid zone on 2D sheets or by coordinates on 3D models; links FAI to AS9145 Phase 4 and to PPAP.
- concepts: FAI, FAIR, First Article Test (FAT), ballooned drawing, Form 1/2/3, enhanced (digital) FAI, SJAC 9102.
- stated-limitations: article carries "needs more citations" and "essay-like" warnings (2017).
- follow-up: DCMA "First Article and Production Lot Testing" guidance; Pennella (2006) Managing Contract Quality Requirements (ASQ, pp. 48–49);
  Bowman (1996) TRB procurement specification guidelines for mass transit vehicle window glazing (rail transit FAI); German/French/Persian language versions.

## Defence and government procurement

### far-subpart-9-3-first-article_gsa_2026
- cite: US Federal Acquisition Regulation (48 CFR) Subpart 9.3 First Article Testing and Approval (9.301–9.308), with clauses 52.209-3 First Article Approval — Contractor Testing (Sept 1989; Alt I Jan 1997; Alt II Sept 1989) and 52.209-4 First Article Approval — Government Testing. Text as published on acquisition.gov, read 2026-11-08.
- type: standard (regulation)
- tier: T1
- copyright: PD
- read-copy: https://www.acquisition.gov/sites/default/files/current/far/compiled_html/subpart_9.3.html ; https://www.acquisition.gov/far/52.209-3 (library/far-subpart-9-3-first-article_gsa_2026.txt, library/far-52-209-3-first-article-contractor-testing_gsa_2026.txt)
- found: 2026-11-08 WebSearch "DCMA first article testing guidebook FAR 52.209-3 52.209-4 first article approval"
- areas: P0-01, P0-05
- summary: Government-procurement form of first article approval: a contractual gate showing the contractor can supply product meeting all acceptance requirements.
  Before requiring it the contracting officer weighs cost/delivery impact, risk of omitting it, and cheaper alternatives.
  Typical triggers: product not previously supplied; changes in processes or specifications since earlier supply; production discontinued for an extended period;
  in-service problem with earlier product; performance-specification products; need for an approved first article as a manufacturing standard.
  Normal exceptions: R&D, items needing qualification before award (qualified products lists), commercial-market items, fully detailed specifications (unless novel/exacting).
  Solicitation must state the characteristics the first article must meet, the tests, and the data required in the first article test report;
  outcomes are approval, conditional approval (with required actions) or disapproval (with reasons, and retest/resubmission at contractor cost).
  Clause 52.209-3: contractor tests a stated number of units of a lot/item, notifies the government in advance so tests can be witnessed, submits a marked
  "First Article Test Report"; approved first article may be delivered as part of the quantity if not consumed by tests;
  production before approval is at contractor risk (Alt II allows authorised early production); Alt I requires first article and production at the same facility;
  waiver possible when identical or similar supplies were previously accepted.
- concepts: first article testing and approval, first article test report, conditional approval, disapproval, waiver, manufacturing standard, same-facility requirement, government witness.
- inputs/outputs: contract technical requirements and tests -> first article(s) + first article test report -> approval decision.
- stated-limitations: the site notes an ongoing "FAR Overhaul"; text may change; agency supplements (DFARS, DLAD, NFS, etc.) add their own rules.
- follow-up: DFARS 209.3 / DLAD first article provisions; DCMA first article guidance; MIL-HDBK/MIL-STD documents on first article and production lot testing; NASA NFS.

### mfc-quality-fai-guidebook_lockheed_2024
- cite: Lockheed Martin Missiles and Fire Control (2026 edition, Rev G). MFC Supplier First Article Inspection Guidebook. 32 pp. Cleared for public release. https://www.f35.com/content/dam/lockheed-martin/eo/documents/suppliers/mfc/mfc-quality-fai-guidebook.pdf
- type: report (prime-contractor supplier guidance; states it is reference only, not contractually binding)
- tier: T3
- copyright: FR (all rights reserved; "cleared for public release"; no use restriction beyond standard copyright found)
- read-copy: URL above (publisher version; library/mfc-quality-fai-guidebook_lockheed_2024.pdf)
- found: 2026-11-08 WebSearch "IAQG SCMH 9102 first article inspection guidance material"
- areas: P0-01, P0-05
- summary: Defence prime's interpretation of AS9102 for its supply chain (purchase-order text notes invoke FAI; FAI report must be approved before shipment).
  Gives pre-planning checklist (repeatable process/tooling, released engineering at PO revision, FAI part from first production run and not a qualification unit,
  certificates of conformance for all parts-list items, 100 % of drawing characteristics, notes and embedded specifications verified, approved special processors,
  flow-down to sub-tiers, baseline process change control).
  Equipment: each characteristic must list calibrated measuring equipment/method with sufficient accuracy; gauge R&R advised for close tolerances; reviewer may reject
  if not confident a valid repeatable measurement is obtainable.
  Models supplied by the customer must be used at the stated revision; a "reference model" is not used for manufacture or acceptance.
  Partial FAI triggers listed: design change; change of manufacturing source, process, inspection method, location, tooling, material; change to NC programs
  or translation to other media; natural or man-made event affecting the process; implementation of a corrective action from a previous FAI; break in production
  longer than contractually specified (production = activity that changes the state of material).
  Worked example of ballooning a top-assembly and sub-assembly drawing and filling Forms 1–3; list of common rejection causes
  (unmeasured dimensions in notes, "OK" instead of actual values, wrong tolerance from title-block defaults, wrong revisions, missing multiple actuals for "n places",
  visual method used for a dimension, missing certificates, unsigned forms, special-process class mismatch).
- concepts: FAI plan, ballooning (or sheet/zone referencing), multiple actuals, partial/delta FAI, "not complete" FAI status, corrective action closure,
  source inspection, mandatory inspection points, special process, variables vs attribute data, certificate of conformance, acceptance tooling approval, gauge R&R.
- inputs/outputs: PO + released drawing/model-based data set + specifications + material certs -> ballooned drawing + Forms 1–3 + supporting evidence -> approval to ship.
- stated-limitations: business-unit specific; refers to internal PO text notes not public.
- follow-up: other prime/supplier FAI guides (aerospace engines, airframers, land systems) for comparison of trigger lists and per-feature recording rules.

## Automotive

### ppap-4th-edition_aiag_2006
- cite: AIAG (2006). Production Part Approval Process (PPAP), 4th edition (product code PPAP-4; 2nd printing incorporates the July 2006 errata and is stated to be technically equivalent; status: current per AIAG store 2026-11-08). Southfield MI: Automotive Industry Action Group.
- copyright: PW
- scope: AIAG describes PPAP as the automotive standard for showing that a supplier understands the customer's engineering design record and specification requirements
  and that the manufacturing process can consistently produce conforming product during an actual production run at the quoted production rate;
  it sets the minimum documentation a supplier submits for approval to ship production quantities. Applies to production parts, service parts,
  production and bulk materials (per secondary description in hermans 2013).
- governs: PPAP elements (18 commonly listed), submission levels 1–5 with Part Submission Warrant (PSW) at every level, dimensional results, initial process studies,
  reasons for submission, customer notification of changes; complements APQP, Control Plan, FMEA, MSA and SPC manuals (AIAG "core tools").
- related: AIAG APQP 3rd ed. (2024) and Control Plan 1st ed. (2024) (per a secondary listing, not verified on AIAG pages); AIAG Service PPAP (SVPPAP-1, supplement);
  IATF 16949:2016 (clause 8.3.4.4 product approval process); VDA Band 2 (German PPA); SAE AS9145 (aerospace adaptation).
- source-of-info: https://www.aiag.org/training-and-resources/manuals/details/PPAP-4 ; errata sheet https://www.aiag.org/docs/default-source/training-and-resources/errata-documents/ppap4erratasheet_july06.pdf
- purchase: AIAG hard copy or single-user e-document USD 60 member / 177 non-member; corporate subscription USD 1,700 / 2,800; translations in Chinese, German, Japanese, Korean, Portuguese, Spanish, Thai; checked 2026-11-08.
- found: 2026-11-08 WebSearch "aiag.org store PPAP-4 Production Part Approval Process 4th edition"
- areas: P0-01, P0-05

### new-product-development-ppap-approach_hermans_2013
- cite: Hermans, J. E.; Liu, Y. (2013). Quality Management in the New Product Development: a PPAP Approach. Quality Innovation Prosperity 17(2):37–51. doi:10.12776/qip.v17i2.150
- type: journal
- tier: T1
- copyright: OL:CC-BY (per OpenAlex best OA location)
- read-copy: https://www.qip-journal.eu/index.php/QIP/article/download/150/207 (publisher version; library/new-product-development-ppap-approach_hermans_2013.pdf)
- found: 2026-11-08 OpenAlex search "production part approval process"
- areas: P0-01
- summary: Literature review plus qualitative three-supplier case study (power electronics, mechanics, plastic moulding) of introducing AIAG-style PPAP in a non-automotive
  company's new product development. Lists and explains the 18 PPAP elements in own words from AIAG (2006).
  Notes that the dimensional results element lists every ballooned characteristic with specification, result and OK/NOK and that usually at least six pieces are reported
  per product/process combination; initial process studies show SPC for critical characteristics; checking aids include tool calibration and dimensional report of the aid.
  Case firms selected a subset of elements (process flow, PFMEA, control plan, dimensional report, material/performance tests, capability test, appearance approval,
  samples, master sample, PSW) according to supplier size and resources.
- concepts: PPAP elements (design records, authorised engineering change documents, engineering approval, DFMEA, process flow diagram, PFMEA, control plan, MSA,
  dimensional results, material/performance test records, initial process studies, qualified laboratory documentation, appearance approval report (AAR),
  sample production parts, master sample, checking aids, customer-specific requirements, PSW); PPAP level chosen per supplier.
- reported-results: qualitative; suppliers reported improved communication on critical characteristics and drawings; concerns over workload and lack of PPAP know-how.
- stated-limitations: small qualitative sample (three suppliers, one buyer).
- follow-up: tools-of-product-quality-planning-ppap 2022 (doi:10.5604/01.3001.0016.2591); MATEC 2018 APQP in aerospace (doi:10.1051/matecconf/201817808013).

## Medical devices

### qmsr-21cfr820_fda_2026
- cite: US Food and Drug Administration. 21 CFR Part 820 Quality Management System Regulation (QMSR), as amended by the final rule of 2024 (effective 2026-02-02); eCFR text as of 2026-11-01.
- type: standard (regulation)
- tier: T1
- copyright: PD
- read-copy: https://www.ecfr.gov/api/versioner/v1/full/2026-11-01/title-21.xml?part=820 (library/qmsr-21cfr820_fda_2026.xml/.txt)
- found: 2026-11-08 eCFR versioner API, part 820 (search for medical-device equivalent of FAI)
- areas: P0-01, P0-11
- summary: The US device QMS rule now incorporates ISO 13485:2016 by reference (820.7) for the core QMS, with ISO 9000:2015 clause 3 for terms (820.3).
  820.10 requires a documented QMS complying with ISO 13485 plus listed US rules (UDI under part 830, traceability under part 821, adverse-event reporting part 803);
  design and development controls (ISO 13485 clause 7.3) apply to class II/III and listed class I devices. 820.35 adds record content for complaints, servicing and UDI;
  820.45 adds labelling and packaging inspection records. The text itself contains no "first article" term:
  in this regime the production-start evidence is carried by ISO 13485 design transfer (7.3.8), process validation where output cannot be fully verified (7.5.6),
  and product monitoring/measurement and release records (8.2.6) (clause numbers per ISO 13485 table of contents; content PW).
- concepts: QMSR, incorporation by reference, medical device file, design and development, process validation, UDI, records control.
- stated-limitations: FD&C Act definitions and requirements override ISO 13485 where they conflict.
- follow-up: GHTF/SG3/N99-10:2004 process validation guidance (blocked BW); FDA QMSR inspection approach; ISO 13485 clause 7.5.6.

### iso-13485-medical-devices-qms_iso_2016
- cite: ISO 13485:2016 Medical devices — Quality management systems — Requirements for regulatory purposes (3rd edition, 2016-03; status: current per resellers 2026-11-08; adopted in EU as EN ISO 13485:2016+A11:2021)
- copyright: PW
- scope: QMS requirements for organisations that must show they consistently provide medical devices and related services meeting customer and regulatory requirements,
  across life-cycle stages (design, production, storage, distribution, installation, servicing) and for their suppliers; non-applicable clauses must be justified.
- governs: for FAI-like evidence: design transfer, validation of production processes whose output cannot be verified by later monitoring or measurement
  (incl. software used in production), monitoring and measurement of product with release authority recorded, records retention for device lifetime.
- related: 21 CFR 820 QMSR (incorporates it); ISO 9001; GHTF/SG3/N99-10 process validation guidance (IQ/OQ/PQ); ISO/TR 80002-2 (validation of software for QMS).
- source-of-info: https://iteh.es/catalog/standards/iso/7924095b-e1e7-4fdd-8a12-166c94d0662c/iso-13485-2016 ; https://evs.ee/en/iso-13485-2016 (iso.org returned 403)
- purchase: not checked (iso.org blocked); resellers list it.
- found: 2026-11-08 WebSearch "standards.iteh.ai ISO 13485:2016 medical devices quality management systems requirements for regulatory purposes"
- areas: P0-01

## Automotive (continued)

### iatf-16949-automotive-qms_iatf_2016
- cite: IATF 16949:2016 Quality management system requirements for automotive production and relevant service parts organizations (1st edition, October 2016; cancels and replaces ISO/TS 16949:2009; status: current 2026-11-08). International Automotive Task Force.
- copyright: PW
- scope: Automotive sector supplement to ISO 9001:2015 (used together with it); applies to sites making production and service parts; IATF keeps ISO liaison status for alignment with ISO 9001.
- governs (clause titles per public FAQ document): 8.3.4.4 product approval process (customer-recognised approval such as PPAP or PPA); 8.5.1.3 verification of job set-ups
  (first-off/last-off part validation where applicable, with records); 8.5.6.1.1 temporary change of process controls (revalidation when primary control restored);
  8.6.2 layout inspection and functional testing (layout inspection = complete measurement of all product dimensions on the design record); 9.2.2.4 product audit;
  7.1.5 measurement system analysis and laboratory requirements.
- related: ISO 9001:2015; AIAG PPAP; VDA Band 2 (recorded in P0-05 as vda2-ppf_vda_2026); iatf-16949-faqs_iatf_2026.
- source-of-info: https://www.iatfglobaloversight.org/iatf-169492016/about/
- purchase: sold via AIAG, VDA QMC and national bodies; price not checked 2026-11-08.
- found: 2026-11-08 WebSearch "IATF 16949 sanctioned interpretations FAQ pdf iatfglobaloversight 8.5.1.3 verification of job set-ups"
- areas: P0-01

### iatf-16949-faqs_iatf_2026
- cite: International Automotive Task Force (2026). IATF 16949:2016 — Frequently Asked Questions (FAQs 1–31, FAQ 31 revised June 2026). 29 pp. https://www.iatfglobaloversight.org/wp/wp-content/uploads/2026/06/IATF-16949-FAQs_June-2026.pdf
- type: report (standard-owner interpretation)
- tier: T1
- copyright: FR
- read-copy: URL above (issuer PDF, not encrypted; library/iatf-16949-faqs_iatf_2026.pdf)
- found: 2026-11-08 WebFetch iatfglobaloversight.org FAQ page
- areas: P0-01
- summary: Official explanations of existing IATF 16949 requirements. Relevant items:
  FAQ 21 — layout inspection is only the complete dimensional measurement against the design record (no performance or material tests);
  product requalification normally means full revalidation to product approval (PPAP or PPA) and exceeds a layout inspection; functional testing covers performance/material;
  layout-inspection frequency is set by the organisation where the customer does not define it, and ongoing layout inspection is defined in the control plan.
  FAQ 22 — product audit may cover dimensional, functional and material requirements, packaging and labelling, at risk-based frequency (e.g. VDA 6.5 approach).
  FAQ 23 — first-off/last-off part validation (8.5.1.3) is done only where applicable/appropriate; no records needed where not performed.
  FAQ 17 — alternative process controls: when used, revalidate when the primary control is restored.
- concepts: layout inspection (complete dimensional measurement of all design-record dimensions), product requalification, first-off/last-off validation, product audit, alternative process control.
- follow-up: IATF 16949 Sanctioned Interpretations (iatfglobaloversight.org SI page); customer-specific requirements of OEMs (public CSR documents).

## Energy and nuclear

### model-authorized-product-realization_snl_2018
- cite: Sandia National Laboratories; Kansas City National Security Campus (2018). Model Authorized Product Realization (MAP-R) Analysis. Report SAND2018-14160, Unlimited Release, December 2018. 104 pp. OSTI 1761370.
- type: report
- tier: T2
- copyright: FR (DOE/NNSA contractor report, unlimited release; standard DOE disclaimer)
- read-copy: https://www.osti.gov/servlets/purl/1761370 (OSTI full text; library/model-authorized-product-realization_snl_2018.pdf, text via mutool)
- found: 2026-11-08 OSTI API q="first article inspection"
- areas: P0-01, P0-03
- summary: Workload/time study comparing a drawing-based with a model-based (3D model as authority) product-realisation flow at two suppliers of the US nuclear security enterprise,
  covering design, manufacturing planning, machining, CMM, in-process inspection, first article inspection and source inspection.
  Describes FAI as done by the supplier with supplier equipment, measuring all indicated features from the measurement sheet on a sample of parts;
  the subsequent source inspection by the customer's inspector selects a subset of measurements, reviews how the FAI measurements were made, tries to reproduce them
  and sometimes measures by an alternate method; FAI findings lead to changes in manufacturing procedures and re-runs.
  Reports little difference in FAI effort between drawing-based and model-based flows apart from the reference material used (drawing vs 3D model viewer with CMM data).
- concepts: model-based definition (MBD), part-centric vs drawing-centric product realisation, first article inspection, source inspection, measurement sheet, CMM.
- reported-results: workload models per activity (figures 4-38 to 4-42); FAI workload similar for both flows.
- stated-limitations: case study at two suppliers; commercial manufacturing-execution software used (named in source; not recorded here).
- follow-up: model-based FAI / digital thread literature (NIST MBE, QIF) — likely overlaps P0-03.

### ip-43004-commercial-grade-dedication_nrc_2023
- cite: US Nuclear Regulatory Commission (2023). NRC Inspection Manual, Inspection Procedure 43004 — Inspection of Commercial-Grade Dedication Programs (change notice 2023). https://www.nrc.gov/reading-rm/doc-collections/insp-manual/changenotices/2023/ip43004.docx
- type: report (regulator inspection procedure)
- tier: T2
- copyright: PD
- read-copy: URL above (library/ip-43004-commercial-grade-dedication_nrc_2023.docx/.txt)
- found: 2026-11-08 WebSearch "\"first article\" inspection nuclear power NRC NUREG OR \"NQA-1\" OR \"commercial grade dedication\""
- areas: P0-01
- summary: Nuclear-sector analogue of first-article acceptance for safety-related use of commercial items under 10 CFR 50 Appendix B and 10 CFR 21.
  A documented technical evaluation identifies the item's critical characteristics (those whose verification gives reasonable assurance of the safety function);
  items whose critical characteristics cannot be verified cannot be dedicated. Four acceptance methods:
  (1) special tests and inspections after receipt (documented plan listing tests, methods, acceptance criteria and results; visual, dimensional, electrical, mechanical checks;
  calibrated equipment, qualified personnel; sampling per recognised standards with a documented basis — homogeneity, complexity, lot/batch and heat traceability);
  (2) commercial-grade survey of the supplier's controls of specific critical characteristics; (3) source verification by witnessing with hold points where characteristics cannot
  be verified on the finished item; (4) acceptable supplier/item performance record. Results of each method are documented.
- concepts: commercial-grade dedication (CGD), critical characteristics, technical evaluation, acceptance methods 1–4, source verification, hold points, lot/batch homogeneity, heat traceability.
- follow-up: ASME NQA-1 (PW); EPRI 3002002982 (CGD guideline; likely RW/PW); EPRI NP-5652, TR-102260; NRC Regulatory Guide 1.164 (dedication) and RG 1.28 (NQA-1 endorsement).

## Rail

### iso-22163-railway-qms_iso_2023
- cite: ISO 22163:2023 Railway applications — Railway quality management system — ISO 9001:2015 and specific requirements for application in the railway sector (1st edition as International Standard, 2023-07; amended by ISO 22163:2023/Amd 1:2024; replaces ISO/TS 22163:2017; basis of IRIS Certification Rev. 04)
- copyright: PW
- scope: Railway-sector QMS requirements on top of ISO 9001:2015 for organisations supplying rolling stock, signalling and components; certification-body pages describe it as
  including initial sampling (first article inspection) among the rail-specific requirements.
  Definition (from the EU Agency for Railways terminology collection, quoting ISO 22163:2023): FAI = set of inspection and verification activities to validate a production process.
  Secondary descriptions (IRIS guideline copies, not read) place the FAI process requirement in clause 8.9 of ISO/TS 22163 (formerly IRIS clause 7.9 / 7.5.8): a documented process to inspect
  and document a representative item from the first serial run of a new part, or after a change that invalidates a previous FAI, optionally followed by a
  "first mounting inspection" on the installed product to check interfaces not verifiable at FAI.
- governs: FAI process (railway), first mounting inspection, project management and configuration management requirements for rail suppliers.
- related: ISO 9001:2015; IRIS Certification rules Rev. 04 (UNIFE); IRIS Guideline 2 on FAI (2012; circulated on document-sharing sites only, not used); EN 15085 (welding of railway vehicles).
- source-of-info: https://www.era.europa.eu/era-railway-terminology-collection/firstarticleinspection(fai)/term/international_standard (release 2024-12-01);
  https://qualityaustria.com/en/product-groups/transport/railway-industry-iris-international-railway-industry-standard-iso-ts-22163
- purchase: not checked (iso.org 403).
- found: 2026-11-08 WebSearch "ISO/TS 22163 railway first article inspection FAI requirement clause IRIS"
- areas: P0-01

## Space

### ecss-q-st-20c-rev2-quality-assurance_ecss_2018
- cite: ECSS-Q-ST-20C Rev.2 (2018-02-01) Space product assurance — Quality assurance. Noordwijk: ESA Requirements and Standards Division for ECSS. 68 pp. (cancels and replaces Rev.1 of 2013-03-01; status: current at download)
- type: standard
- tier: T1
- copyright: FR (© ESA for the members of ECSS; free download from ecss.nl without login; PDF permits print and copy)
- read-copy: https://ecss.nl/wp-content/uploads/2018/06/ECSS-Q-ST-20C-Rev.2(1February2018).pdf (issuer; library/ecss-q-st-20c-rev2-quality-assurance_ecss_2018.pdf)
- found: 2026-11-08 WebSearch "ECSS-Q-ST-20C quality assurance \"first article inspection\" space EN 9102"
- areas: P0-01
- summary: European space QA requirements for suppliers. The term "first article inspection" does not occur in the text; the space-sector production-start and acceptance
  controls are instead: planning of inspections and tests at points of maximum assurance; inspection of all critical characteristics per the critical-item control programme;
  operator self-inspection not sufficient for critical characteristics; mandatory inspection points (MIPs) agreed with the customer, selected by criteria
  (irreversible next step, inaccessible later, critical processes, failure history, tests the supplier cannot do, destructive verification, marginal sub-tier history, final inspection),
  with notice, identifier, procedure reference and location in the flow chart; inspection/test status identification throughout; delivery review board (DRB) and
  end item data package (EIDP) for acceptance.
  Clause 5.5.2 requires a Manufacturing Readiness Review (MRR) before making the qualification model and the first flight-standard product of each batch,
  reviewing product definition differences from the qualification model, documentation status, process verification status, risk dispositions,
  availability and calibration of measuring/inspection equipment, cleanliness, temperature and humidity — the closest space-sector analogue of FAI planning.
  Defines inspectability, including unambiguous quantified acceptance criteria and tolerancing methods for dimensional inspection.
- concepts: mandatory inspection point (MIP), critical characteristic, critical-item control, key characteristics trend analysis, inspectability, DRB/ARB, EIDP, NRB, source inspection, receiving inspection.
- follow-up: ECSS-Q-ST-70 series (materials and processes, incl. manufacturing process verification); ECSS-M-ST-10 (reviews); NASA equivalents.

## Academic and secondary literature on FAI

### fai-in-production-activity_rusu_2019
- cite: Rusu, M.; Soare, I.; Boțan, M.; Dragomirescu, A.; Militaru, C. (2019). FAI First Article Inspection in production activity. INCAS Bulletin 11(3):209–222. doi:10.13111/2066-8201.2019.11.3.18
- type: journal (workshop paper NMAS 2019 published in the institute bulletin)
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://bulletin.incas.ro/files/rusu_soare_botan_dragomirescu-militaru_a_1_vol_11_.pdf (publisher version; library/fai-in-production-activity_rusu_2019.pdf)
- found: 2026-11-08 OpenAlex search "first article inspection"
- areas: P0-01, P0-05
- summary: Walks through 9102 Rev B Forms 1–3 field by field (based on IAQG SCMH section 3.2 guidance and EN 9102) and applies them to the production of test specimens
  for a quick-thermal-shock rig at an aerospace research institute. Links FAI to EN 9100 clause 8.5.1.3 (production process verification).
  Recording rules restated from the guidance: multiple characteristics may be listed individually or once with min and max measured values, but nonconforming instances separately;
  go/no-go qualified tooling recorded as attribute; results from automated inspection tooling may be referenced as pass/fail with an attached report only if
  characteristic numbers are clearly linked and traceable and results are directly comparable to the design characteristic; lab reports must show specific values;
  visual checks against standard photographs cite the photo number; designed tooling or NC programs used as inspection media are identified by tool number.
  FAI planning considerations: sequencing inspection of characteristics not measurable in the final product; extracting DPD characteristics not fully defined on 2D drawings
  (including tolerances for nominal dimensions); deciding the objective evidence for each characteristic.
- concepts: production process verification (EN 9100 8.5.1.3), FAIR, Form 1/2/3 boxes, mandatory/conditional/optional fields, multiple characteristics, attribute vs variable results,
  automated inspection reports, designed tooling.
- inputs/outputs: drawing/DPD, material certificates, special-process certificates -> Forms 1–3.
- stated-limitations: single worked example on test specimens; based on Rev B (superseded).
- follow-up: IAQG SCMH 3.2 (RW).

### risk-reduction-dimension-inspection-injection-molded_braga_2017
- cite: Braga, I. C.; Nedelcu, A.; Udroiu, R. (2017). Risk reduction in dimension inspection of the plastic injection-molded parts from mechatronic devices by using optical 3D measuring techniques. MATEC Web of Conferences 94:04001 (COSME 2017). doi:10.1051/matecconf/20179404001
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0 (per OpenAlex); full text blocked
- read-copy: abstract only, via OpenAlex API (publisher PDF returned HTTP 403 -> blocked:BW)
- found: 2026-11-08 OpenAlex search "first article inspection"
- areas: P0-01, P0-10
- summary: (from abstract) Mechatronic assemblies built from injection-moulded parts taken from different mould cavities carry a combination risk (haptics, travel to electrical contact).
  Uses optical 3D scanning at first validation of parts from the tool and while setting injection-machine parameters, to detect shrinkage and warpage, supporting FAI and later production;
  case study analyses each cavity separately and combinations of parts across cavities, comparing measured data to CAD with colour deviation maps and overlaying cavities (commercial optical inspection software used).
- concepts: per-cavity first article / first-off validation, multi-cavity tools, cavity-to-cavity variation, shrinkage, warpage, nominal–actual colour map, cavity overlay, assembly combination risk.
- inputs/outputs: CAD + 3D scan per cavity -> deviation maps, cavity comparison.
- materials/conditions: thermoplastic injection-moulded parts for mechatronic devices.
- follow-up: full text (MANUAL_DOWNLOADS candidate).

### wind-turbine-fai-quality-assurance_zhang_2025
- cite: Zhang, Y.; Gu, W.; Wang, J. (2025). Research on First Article Inspection (FAI)-Driven Quality Assurance Methods for Wind Turbine Installation and Operation & Maintenance and Their Effect on Reliability Improvement. Proc. Int. Conf. on Computer Science and Management Technology (ICCSMT), ACM, pp. 1700–1705. doi:10.1145/3795154.3795425 (SSRN preprint versions 2026)
- type: conference
- tier: T2
- copyright: OL:CC-BY (per OpenAlex)
- read-copy: abstract only, via OpenAlex API (no OA PDF URL listed)
- found: 2026-11-08 OpenAlex search "first article inspection"
- areas: P0-01
- summary: (from abstract) Transfers FAI from parts manufacturing to energy-sector installation and maintenance: an FAI inspection matrix on the first wind turbine of a site
  (tower-flange bolt torque deviation, main shaft/gearbox alignment, nacelle levelling, key electrical connections), and a standardised validation checklist after each major maintenance or upgrade.
- concepts: FAI of installation (first unit), post-maintenance FAI checklist, inspection matrix.
- reported-results: (as stated) data from 23 wind farms, >300 turbines: first-pass installation rate +8.6 to 12.4 %, unplanned outages in first 3 months −25 % or more, post-repair availability +1.5 to 2.3 points.
- stated-limitations: not read in full.

### fai-composite-parts-railway_pascu_2018
- cite: Pascu, C. I.; Gheorghe, S.; Popa, D.; Popa, O. (2018). Aspects about the Quality Control at First Article Inspection (FAI) for Parts Obtained by Materials Composites. Advanced Engineering Forum 27:262–. doi:10.4028/www.scientific.net/aef.27.262
- type: journal
- tier: T2
- copyright: PW
- read-copy: abstract only, via OpenAlex API
- found: 2026-11-08 OpenAlex search "first article inspection"
- areas: P0-01, P0-10
- summary: (from abstract) Steps for implementing FAI-based quality control for composite prototype parts in the railway sector, with a process diagram and process FMEA to remove error and defect risks in the composite manufacturing route.
- concepts: FAI for composites, railway, prototype phase, PFMEA.
- stated-limitations: full text paywalled (blocked:PW; low importance, secondary).

### improving-fai-electronics-production_liakh_2025
- cite: Liakh, I. M.; Morokhovych, V. S.; Kliap, M. M.; Petrus, V. M. (2025). Analitychni pidkhody do vdoskonalennia First Article Inspection u vyrobnytstvi [Analytical approaches to improving First Article Inspection in production]. Nauka i tekhnika sohodni 5(46):1725–1738. doi:10.52058/2786-6025-2025-5(46)-1725-1738
- title-orig: Аналітичні підходи до вдосконалення First Article Inspection у виробництві
- lang: uk (English abstract)
- type: journal
- tier: T2
- copyright: FR (open on publisher site; no licence statement found in the PDF)
- read-copy: http://perspectives.pp.ua/index.php/nts/article/download/24534/24508 (publisher version; library/improving-fai-electronics-production_liakh_2025.pdf)
- found: 2026-11-08 OpenAlex search "first article inspection"
- areas: P0-01, P0-10
- summary: FAI for electronic-module (PCBA) manufacture at a contract-manufacturing scale, described as a three-stage flow: preparation (kitting, incoming inspection,
  certificate checks, blocking of nonconforming components with a nonconformance register), SMT (line set-up and calibration, program loading, an "FAI batch" checked by
  solder-paste inspection (SPI), automated optical inspection (AOI) and X-ray inspection for hidden joints), and assembly (through-hole/DIP mounting, visual inspection to IPC criteria,
  electrical test, programming, final FAI report). Outcome is FAI PASS (release to series) or FAI FAIL (return to the relevant stage and repeat FAI).
  For bare PCBs the FAI covers board geometry, hole configuration, layer count/stack-up, track topology, dielectric and metallisation properties to IPC standards.
  Proposes Pareto and Ishikawa analysis of FAI failures and digital data collection; notes lack of unified FAI practice across companies.
- concepts: перевірка першого виробу (first-article check), FAI-партія (FAI batch), FAI PASS / FAI FAIL, SPI, AOI, X-ray inspection, IPC acceptability, root-cause analysis.
- stated-limitations: descriptive; no quantitative evaluation reported.

### supplier-quality-fai-management_chen_2026
- cite: Chen, K.; Zhang, Q. (2026). Jiyu FAI guanli de gongyingshang zhiliang youhua celüe yanjiu [Research on Supplier Quality Optimization Strategy Based on FAI Management]. Modern Management (Xiandai Guanli) 16(8):329–335. doi:10.12677/mm.2026.168191
- title-orig: 基于FAI管理的供应商质量优化策略研究
- lang: zh (English abstract)
- type: journal
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: https://pdf.hanspub.org/mm_1123980.pdf (publisher version; library/supplier-quality-fai-management_chen_2026.pdf)
- found: 2026-11-08 OpenAlex search "first article inspection"
- areas: P0-01
- summary: Chinese industrial (mining-equipment supply chain) view of FAI (首件检验) as a pre-series check of the first or first few parts after new-product launch,
  process change, equipment adjustment, material change or mould repair, verifying the supplier's process through full-coverage inspection against drawings and specifications;
  framed as confirming the "6M" conditions (人机料法环测: man, machine, material, method, environment, measurement) and "proving batch-production capability".
  Lists common problems (no unified checklists, judgement rules or sampling rules per part category; FAI skipped after process change, equipment overhaul, material substitution
  or restart after long stoppage; paper records and poor traceability). Proposes a closed loop application–inspection–review–judgement–rectification–re-inspection–archiving,
  a supplier production technical baseline list (inputs plus 6M) whose change requires re-verification, and a case of a housing part.
- concepts: 首件检验 (first-article inspection), 首件(批)确认 (first piece/lot confirmation), 生产技术基线清单 (production technical baseline list), 人机料法环测 (6M), 技术交底 (technical briefing), 样件 (sample part).
- reported-results: case-company incoming acceptance rates per supplier before FAI (2024, 52.8 % to 95.1 %, total 87.2 %) as stated; post-FAI results given in the paper.
- stated-limitations: single-company case.

## Per-cavity / per-tool practice

### supplier-development-manual-section-02_astemo_2026
- cite: Astemo Americas, Inc. (2026). Quality Assurance Supplier Manual, Section 2 — Supplier Development (Issue 27, 2026-01-11). 53 pp. https://www.am.astemo.com/sites/default/files/2026-01/Section%2002%20-%20Supplier%20Development%20-%20Issue%2027%201-11-26.pdf
- type: report (automotive tier-1 customer's public supplier manual; pages marked "CONTROLLED" as document-control status)
- tier: T3
- copyright: FR (no confidentiality or use-restriction notice found)
- read-copy: URL above (publisher version; library/supplier-development-manual-section-02_astemo_2026.pdf)
- found: 2026-11-08 WebSearch "\"each cavity\" \"first article\" OR PPAP dimensional results multi-cavity mold supplier requirements manual pdf"
- areas: P0-01, P0-05
- summary: A customer-specific PPAP implementation showing how per-cavity, per-tool and per-line rules are applied in practice:
  PPAP parts from a significant production run (one hour to one shift, minimum 300 parts unless agreed) using production tooling, gauges, process settings and operators;
  parts from each position of a multi-cavity die, mould, tool or pattern measured, with each cavity identified;
  initial submissions need 100 % layout of one piece per cavity on the dimensional results form with the measuring tool/method noted against each measurement,
  layout parts numbered to correlate with the results and a numbered (ballooned) drawing; dimensional results for each unique process (cells, lines, all cavities, moulds, patterns, dies);
  re-submissions need only critical and changed/affected dimensions; samples and master samples retained per cavity/tool/line;
  the customer's own layout department re-measures submitted parts (two-week lead time) before approval.
  Records retention: PPAP records for part-active life plus one year (plus 50 years where the end customer requires it); master sample for programme life plus three years.
- concepts: one piece per cavity, 100 % layout, dimensional test results (DTR) form, measurement method per characteristic, numbered drawing, master sample per cavity, significant production run, customer layout verification, record retention.
- stated-limitations: one company's requirements; refers to AIAG PPAP for the generic rules.
- follow-up: AIAG PPAP 4th ed. dimensional-results clause (one part per cavity/mould/tool/die/pattern/line) — PW; military specifications requiring cavity identification and per-cavity first article samples (ASSIST).

## Defence (continued)

### model-based-first-article-inspection_ndia_2024
- cite: Ismailov, A.; Lewis, J. B. (2024). Strategic Standardization: Model-Based First Article Inspection. 27th Annual NDIA Systems and Mission Engineering Conference, Norfolk VA, October 2024. Office of the Under Secretary of Defense for Research and Engineering. 10 slides. Distribution Statement A (DOPSR 24-T-2597).
- type: conference (slides)
- tier: T3
- copyright: PD (US government work, approved for public release, distribution unlimited)
- read-copy: https://ndia.dtic.mil/wp-content/uploads/2024/systems/Wed_MBSE_1818999_Ismailov.pdf (library/model-based-first-article-inspection_ndia_2024.pdf)
- found: 2026-11-08 WebSearch "data item description \"first article inspection\" DI-QCIC OR DI-MISC report DoD ASSIST"
- areas: P0-01, P0-03, P0-05
- summary: US DoD Joint Strategic Quality Council model-based quality (MBQ) working group (DoD, DCMA, NASA, primes, AIA, SAE/IAQG) chose FAI as the pilot for digitising quality data.
  Scope: use QIF methodology and AS9102 Forms 1–3 data requirements to validate as-built against as-designed in the digital model.
  Deliverables: a new Data Item Description (DID) so contractors submit FAI data through a CDRL in a standardised model format (pilot contract planned FY2025),
  a SysML "MBQ FAI profile" and ontology of FAI data elements, spreadsheet input/export templates producing AS9102C-compliant outputs, QIF XML mapping, guidebook and white paper;
  intended to align with OMG model-based acquisition domain overlays.
- concepts: model-based quality (MBQ), model-based FAI, digital thread (as-designed / as-built / as-fielded), DID, CDRL, SysML profile, QIF, AS9102C forms as data.
- inputs/outputs: digital model + inspection data -> FAI data in SysML/QIF/spreadsheet -> customer digital thread.
- stated-limitations: DID and guidebook were "in review" at the time; status not confirmed.
- follow-up: DLA ASSIST DID repository (quicksearch.dla.mil) for the FAI DID; legacy DIDs DI-T-4901 (FAI procedure) and DI-T-4902 (FAI report) cited in older military specifications; QIF (P0-03/P0-05).

## China

### first-article-qualification-procedure_nuaa_2018
- cite: Nanjing University of Aeronautics and Astronautics (2018). Shoujian jianding kongzhi chengxu [First article qualification control procedure]. Q/NUAA(CX2.3.6)-2018 (institutional procedure under the GJB 9001C military QMS). 8 pp. https://aero.nuaa.edu.cn/_upload/article/files/ff/9c/982d8e9441afa3318ba8934d858b/35865813-a462-46f9-9bc4-30b48333b6d7.pdf
- title-orig: 首件鉴定控制程序
- lang: zh
- type: report (institutional QMS procedure)
- tier: T3
- copyright: FR (posted publicly on the university site; no restriction on the document itself; the text requires FAI records to be kept under the organisation's confidentiality rules)
- read-copy: URL above (library/first-article-qualification-procedure_nuaa_2018.pdf; slow server, downloaded on second attempt)
- found: 2026-11-08 WebSearch "GJB 908A-2008 首件鉴定 标准 范围 要求"
- areas: P0-01, P0-05
- summary: Implements Chinese military first article qualification (首件鉴定), citing GJB 9001C-2017 and GJB 908-1990 (the national military FAI standard, revised as GJB 908A-2008; not public).
  Definition (own words): complete process and finished-part inspection of the first part, sub-assembly or assembly made in trial and series production, to establish whether the process and equipment can produce conforming product.
  Scope: first pieces in pre-design-finalisation trial production; in series production, the first piece after major design changes, after major process-plan changes
  (method, inspection method, tooling, equipment), after transfer to another factory, after non-continuous batch production; and items named in the contract.
  Selection: an FAI list (首件鉴定目录) covering at least critical parts, important parts and parts with key processes; standard and carry-over parts excluded; first piece made before the batch.
  Marking of first-piece process plans, tracking cards and parts with a "first piece" stamp; inspection of preceding operations accepted at the next operation where needed.
  Record minimum: drawing number, name, valid revision of drawing and documents, names and numbers of inspection equipment and gauges, results, conclusion, signatures.
  An FAI team (with customer representative where contracted) supervises manufacture and holds a qualification meeting judging documents, design conformance, materials,
  equipment/tooling/gauges status, environment, completeness and truthfulness of records, and operator/inspector qualification; failure leads to nonconformance handling, corrective action and repeat FAI.
  Records archived: first-piece process documents, quality tracking cards, production-condition control records (materials, equipment/tooling, environment, personnel, measuring instruments),
  production raw records, FAI list, FAI inspection report (columns: characteristic, drawing requirement, characteristic class, result, inspector), FAI review report.
- concepts: 首件鉴定 (first article qualification), 首件鉴定目录 (FAI list), 首件鉴定检验报告 (FAI inspection report), 首件鉴定审查报告 (FAI review report), 关键件/重要件 (critical/important parts), 关键工序 (key process), 文实相符 (records match reality), GJB 908A-2008.
- stated-limitations: university-level implementation; the GJB standard itself is not publicly available.
- follow-up: GJB 908A-2008 (restricted distribution; record only as citation); HB (aviation industry) standards on first article; GB/T civil standards using 首件检验.

## Russia

### gost-r-15-301-product-development-production_rosstandart_2016
- cite: GOST R 15.301-2016 Sistema razrabotki i postanovki produktsii na proizvodstvo. Produktsiya proizvodstvenno-tekhnicheskogo naznacheniya. Poryadok razrabotki i postanovki produktsii na proizvodstvo [System of product development and launching into manufacture. Industrial products. Procedure of development and launching into manufacture] (approved by Rosstandart order 1541-st of 2016-10-31, in force 2017-07-01; status: current per catalogue pages)
- title-orig: ГОСТ Р 15.301-2016 Система разработки и постановки продукции на производство. Продукция производственно-технического назначения. Порядок разработки и постановки продукции на производство
- lang: ru
- copyright: unknown (Russian national standard; full texts appear on third-party mirror sites, not used)
- scope: Procedure for developing industrial products and putting them into production, including acceptance of development results, production launch ("освоение производства")
  and tests of prototypes and of products made during launch; excludes civil aircraft and ships (per catalogue summaries).
  In this system the FAI-like step is the qualification test ("квалификационные испытания") of the установочная серия (pilot/installation series) or первая промышленная партия
  (first industrial lot) made to series documentation, assessing the plant's readiness to produce the product in the required volume with stable characteristics
  (term defined in GOST 16504-81, per secondary sources); design-document literal (e.g. "O1") assignment follows.
- governs: launch-into-production gate, qualification tests of first industrial lot, acceptance commission and test report (протокол квалификационных испытаний).
- related: GOST 16504-81 (test terms); GOST 15.309 (testing and acceptance of products); GOST RV 15 series (defence equivalents, restricted); ESKD GOST 2.103 (design-document stages/literals).
- source-of-info: https://www.normacs.info/ntds/4758 ; https://www.normacs.info/documents/7035 (catalogue/discussion pages; text not read)
- purchase: not checked.
- found: 2026-11-08 WebSearch "ГОСТ Р 15.301-2016 постановка продукции на производство установочная серия квалификационные испытания первой промышленной партии"
- areas: P0-01

## Japan

### sjac-9102c-public-comment-draft_sjac_2023
- cite: Society of Japanese Aerospace Companies (SJAC), Japan Aerospace Quality Group (JAQG) (2023). SJAC 9102C Kōkū uchū — shokai seihin kensa yōkyū jikō [Aerospace — First article inspection requirements], public-comment draft V3.1. 21 pp. https://jaqg.sjac.or.jp/document/2023/3e43d7caa1df024227c7cddbd9b0e7fea4bb8d09.pdf
- title-orig: 航空宇宙工業規格 航空宇宙 初回製品検査要求事項 SJAC 9102C（パブリックコメント募集用公開案 V3.1）
- lang: ja
- type: standard (draft for public comment; Japanese regional text of IAQG 9102 Rev C, stated technically equivalent to SAE AS9102 and ASD-STAN prEN 9102)
- tier: T1
- copyright: FR (issuer-posted draft, not encrypted; standard notice that unauthorised reproduction or reprinting is prohibited under copyright law)
- read-copy: URL above (issuer; library/sjac-9102c-public-comment-draft_sjac_2023.pdf)
- found: 2026-11-08 WebSearch "JIS Q 9102 初回製品検査 航空宇宙 SJAC 9102"
- areas: P0-01, P0-05, P0-06, P0-03
- summary: Full requirements text of the Rev C generation of 9102 (draft; final wording may differ). Own-words digest of clause 4:
  4.1 planning — documented FAI-planning process naming responsible functions, before first production; verify embedded/deliverable software versions;
  consider: inspection sequencing for characteristics not measurable on the final product, evaluation of DPD characteristics not fully defined on 2D drawings (incl. tolerances on nominals),
  objective evidence per characteristic (ballooned documents, certificates, reports, plans), approved special processes/labs/sources, key characteristics and critical items (9100/9103),
  monitoring and measuring equipment of suitable resolution and accuracy with part-specific gauges/tooling identified and traceable — a note advises considering
  metrological principles such as accuracy ratio and measurement uncertainty when choosing a method; customer FAI review points; events triggering re-FAI.
  4.2 parts — FAI on one or more representative items from the first production run; assembly-level FAI for assembly-defined characteristics; sub-part characteristics created or altered
  during assembly may be covered at assembly level, all others by sub-part FAIs.
  4.3 DPD — when the 2D drawing does not show all requirements, a process to extract, verify and include DPD characteristics in the FAIR (refers to ASME Y14.41 / ISO 16792).
  4.4 evaluation — check routing/plans, documents, material and special-process certificates, approved sources, nonconformance dispositions, use of designed tooling,
  that every characteristic (incl. DPD) is individually identified and results traceable to the balloon number, that results come from measurement/inspection/test/verification,
  and that part marking meets requirements.
  4.5 nonconformance — record on Form 3 with NC reference; Form 1 flag; corrective action loops; partial or full FAI afterwards on corrected and affected characteristics.
  4.6 partial/full re-FAI — requirement persists; partial FAI against a baseline part number; similar parts made by identical means may share an FAI with only unique characteristics recorded;
  evaluation triggers: engineering change affecting characteristics; change of source, process, inspection method, tooling, material/substitute or location; NC program change or media translation;
  natural or man-made event; corrective action from a previous FAI; production break of two years (last operation to restart) for characteristics that may be affected.
  4.7 documentation — Annex B Forms 1–3 or equivalents carrying all required (R) and conditionally required (CR) fields with the same numbers; electronic or indelible;
  every design characteristic has a unique number; reference characteristics may be omitted; characteristics not measurable on the final product verified in process or destructively;
  results in the drawing's primary units; toleranced characteristics recorded as variables data to the tolerance's number of decimals; attribute data only where no variables method exists
  (designed or qualified tooling as go/no-go, record the tool value or range) or for untoleranced requirements.
  4.8 retention — FAIR is a quality record kept during production and at least as long as customer or regulatory requirements, whichever is longer.
- concepts: 初回製品検査 (FAI), 初回製品検査報告書 (FAIR), 設計特性 (design characteristic), バルーン文書 (ballooned document), ベースラインとなる部品番号 (baseline part number),
  部分的 FAI (partial FAI), 全体的 FAI (full FAI), 変数データ / 属性データ (variables / attribute data), 測定の不確かさ (measurement uncertainty), 精度比 (accuracy ratio), DPD.
- stated-limitations: draft for comment; publication date placeholder ("2023-XX-XX") in the file.
- follow-up: published SJAC 9102C; JIS Q 9100; SJAC 9103 (key characteristics).

### 9102-faq-japanese_jaqg_2015
- cite: JAQG (2015). 9102 Yoku aru shitsumon to kaitō (FAQ) — 2015/01/28 [9102 Frequently Asked Questions], Japanese translation of the IAQG 9102 Rev B FAQ with explanatory additions. 11 pp. https://jaqg.sjac.or.jp/data/documents/9102_FAQ_20150128.pdf
- title-orig: よくある質問と回答(FAQ)
- lang: ja
- type: report (standard-owner interpretation)
- tier: T1
- copyright: FR
- read-copy: URL above (issuer; library/9102-faq-japanese_jaqg_2015.pdf)
- found: 2026-11-08 WebSearch "JIS Q 9102 初回製品検査 航空宇宙 SJAC 9102"
- areas: P0-01, P0-05
- summary: Interpretations for Rev B (2014–2015), sections on forms use, when to perform FAI, standard catalogue hardware, similar parts, drawing requirements and general questions.
  Points (own words): CR fields are filled whenever applicable; own forms allowed if same information and field numbers; parts lists, reports and ballooned drawings may be attached
  and referenced instead of transcribing, if traceability is kept; electronic signatures allowed if the QMS controls them; baseline for partial FAI may be a part made before 9102 applied
  if verified conforming, without numeric data; a two-year production break normally calls for a full FAI, and choosing partial needs a recorded rationale (possibly customer approval);
  a change of a drawing-specified process supplier needs a partial FAI; one-off items not intended for continued production are excluded unless contracted;
  characteristic "type" (major/minor, key, structural) is defined by the design authority, not by 9102; 9102 is one way to meet 9100's production-process verification, not mandatory for it.
- concepts: CR (conditionally required) fields, attachments in lieu of transcription, baseline part number, one-off items, characteristic type, production break.
- stated-limitations: Rev B-era; superseded by Rev C guidance in IAQG SCMH; English original prevails on conflict.

## Generic QMS

### iso-9001-qms-requirements_iso_2015
- cite: ISO 9001:2015 Quality management systems — Requirements (5th edition, 2015-09; amendment and revision status not checked on 2026-11-08 because iso.org returned 403)
- copyright: PW
- scope: Generic QMS requirements for any organisation. It contains no FAI clause; FAI-type activities are the means sector standards use to satisfy its production clauses:
  8.5.1 control of production and service provision (incl. validation and periodic revalidation of processes whose output cannot be verified by later monitoring or measurement),
  8.6 release of products and services (planned verification before release, records of conformity and of the person authorising release),
  8.3.4/8.3.5 design verification and outputs, 7.1.5 monitoring and measuring resources (clause titles per the standard's publicly listed contents).
  Sector supplements built on it: EN/AS 9100 (aerospace; 8.5.1.3 production process verification, met by 9102 FAI), IATF 16949 (automotive), ISO 22163 (rail), ISO 13485 (medical, aligned with the 2003 structure).
- governs: the generic hook for first-article verification in every ISO 9001-based sector QMS.
- related: ISO 9000:2015 (vocabulary); EN 9100:2018 / AS9100D; IATF 16949:2016; ISO 22163:2023; ISO 13485:2016.
- source-of-info: references in iatf-16949-faqs_iatf_2026 and fai-in-production-activity_rusu_2019; iso.org catalogue page not reachable (403).
- purchase: not checked.
- found: 2026-11-08 snowball from IATF FAQ and INCAS paper
- areas: P0-01

## Theses

### alternative-ppap-weapon-systems-readiness_ireland_2017
- cite: Ireland, W. C. (2017). Selection of an Alternative Production Part Approval Process to Improve Weapon Systems Production Readiness. MSc thesis (Engineering Systems), Naval Postgraduate School, Monterey CA, September 2017. 188 pp. hdl:10945/56139
- type: thesis-msc
- tier: T3
- copyright: PD (work of the US Government, 17 USC 101, per repository rights statement)
- read-copy: https://calhoun.nps.edu/server/api/core/bitstreams/78a19417-d952-4d99-b3cd-c2d6d1d16352/content (repository; library/alternative-ppap-weapon-systems-readiness_ireland_2017.pdf)
- found: 2026-11-08 OpenAlex search "production part approval process" (and dissertation filter)
- areas: P0-01
- summary: Compares US DoD weapon-system production approval (production readiness reviews, manufacturing readiness levels, part qualification) with non-DoD industrial
  production approval (automotive APQP/PPAP, aerospace AS9100/AS9102/AS9145), using an analysis of alternatives against GAO-reported causes of poor production outcomes.
  States that DoD accepts supply-network parts mainly through functional qualification, with first article inspection and acceptance test added case by case through
  non-standard contract terms, while automotive PPAP demonstrates process capability at production rate across the supply network before production commitment.
  Proposes measures of performance per readiness objective (e.g. critical characteristics defined, Ppk >= 1.33 for low-rate initial production and Cpk >= 1.67 for full-rate,
  measurement system evaluation, qualification/ATP/FAI and test, supply-network APQP/MSA/SPC/PPAP).
- concepts: production readiness review (PRR), manufacturing readiness level (MRL), low-rate initial production (LRIP), full-rate production (FRP), qualification vs process verification, prescriptive QMS.
- reported-results: qualitative analysis of alternatives; selects automotive-style approval as best fit (author's conclusion, recorded not endorsed).
- stated-limitations: literature-based; no field trial.
- follow-up: GAO reports on manufacturing knowledge at production start; DoD MRL deskbook (PD).


## Snowball pass additions (2026-11-09)

### Automotive and APQP/PPAP (snowball)

### apqp-dimensional-validation-busbar_alvarado_2026
- cite: Alvarado Retana, W. M.; Salazar Lozano, M. Á.; Salazar Butzmann, S. G.; Butzmann Álvarez, L. G. (2026). Implementación de APQP para el control y validación dimensional de componentes tipo BUSBAR en la industria automotriz. In: Amaro Rodríguez, I. et al. (eds.), Optimización e innovación. Perspectivas multidisciplinarias en la investigación aplicada, ch. 1, pp. 16–28. Editorial Transdigital. doi:10.56162/transdigitalbc18.1
- title-orig: Implementación de APQP para el control y validación dimensional de componentes tipo BUSBAR en la industria automotriz
- lang: es
- type: chapter
- tier: T2
- copyright: OL:CC-BY-NC-SA-4.0
- read-copy: https://editorial.transdigital.mx/wp-content/uploads/2026/10/C1.pdf (publisher version, whole book; library/apqp-dimensional-validation-busbar_alvarado_2026.pdf)
- found: 2026-11-09 OpenAlex snowball forward cites:W4319733978 (Rudolf & Roszak 2022)
- areas: P0-01, P0-06
- summary: Case study (automotive wire-harness maker, Mexico) structuring new-product dimensional validation of stamped busbar components under APQP/PPAP.
  Eight steps: drawing analysis to pick critical dimensions; definition of gauges and fixtures; fixture design to avoid mispositioning;
  2D drawings of the gauges; checking pre-production parts against the drawing (documented as PPAP evidence); visual aids;
  a Product Inspection Standard (acceptance criteria, measurement points, method, conditions); Gage R&R on the critical dimensions.
  Each critical characteristic is classified by control type (variables vs attributes), inspection method and instrument.
- concepts: APQP, PPAP, MSA, Gage R&R, %GRR, number of distinct categories (ndc), critical characteristic, variables vs attribute control, GO/NO-GO gauge,
  positioning fixture, Product Inspection Standard (Estándar de Inspección de Producto, EIP/PIS), pre-production parts (piezas de preproducción), NPI.
- inputs/outputs: drawing + customer tolerances -> critical-characteristic list with control type/method/instrument, inspection fixtures, inspection standard, GRR study.
- materials/conditions: copper busbars for harnesses; instruments: fixtures, digital caliper, GO/NO-GO gauges, visual aids.
- reported-results: %GRR 8.5 % (repeatability 5.1 %, reproducibility 3.4 %), ndc 6, judged against AIAG criteria (<10 %, ndc ≥ 5); inspection time 14 → 8 min, as stated.
- stated-limitations: confidentiality prevented showing real fixture designs; single-company case.
- follow-up: AIAG MSA manual (P0-06); Chaviano-Tovar et al. 2020 on dimensional control (cited).

### ppap-quality-planning-tools_rudolf_2022
- cite: Rudolf, Ł.; Roszak, M. (2022). Tools of product quality planning in the production part approval process. Archives of Materials Science and Engineering 118(1). doi:10.5604/01.3001.0016.2591
- lang: en
- type: journal
- tier: T1
- copyright: PW (OpenAlex lists no open-access copy)
- read-copy: abstract only, via OpenAlex API
- found: 2026-11-09 seed follow-up field of new-product-development-ppap-approach_hermans_2013 / log line 185 lead
- areas: P0-01
- summary: Maps the APQP core quality tools (e.g. DFMEA/PFMEA, control plan, MSA, capability studies) to the APQP phases and to the PPAP evidence required at
  submission level 3; argues the tools are interdependent and are reused several times during a project rather than produced once.
- concepts: APQP phases, PPAP submission level 3, core tools, multiple use of quality-planning tools.
- follow-up: full text (PW); 14 citing works screened in this pass (mostly FMEA/APQP, little FAI content).

### Aerospace (snowball)

### apqp-concept-aerospace-industry_pop_2018
- cite: Pop, A. B.; Ţîţu, M. A.; Oprean, C.; Ceocea, C.; Sandu, A. V.; Ţîţu, Ş. (2018). Contributions concerning the possibility of implementing the APQP concept in the aerospace industry. MATEC Web of Conferences 178:08013. doi:10.1051/matecconf/201817808013
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: abstract only, via OpenAlex API (publisher PDF returned HTTP 403 challenge page -> blocked:BW)
- found: 2026-11-09 seed follow-up field of new-product-development-ppap-approach_hermans_2013
- areas: P0-01
- summary: Argues for carrying the automotive APQP concept into aviation, space and defence product development, with PPAP as the end result
  that confirms the manufacturing process can consistently meet stated and unstated customer requirements (precursor discussion to AS9145/EN 9145).
- concepts: APQP, PPAP, aerospace APQP, integrated product development.
- follow-up: full text (MANUAL_DOWNLOADS candidate, CC-BY); en-9145-apqp-ppap-aerospace_asdstan_2018.

### pma-procedures-order-8110-42d_faa_2014
- cite: US Federal Aviation Administration (2014, chg 1; chg 2 2023). Order 8110.42D — Parts Manufacturer Approval Procedures. https://www.faa.gov/documentLibrary/media/Order/FAA_Order_8110.42D_with_chg_1.pdf
- lang: en
- type: report (regulator order)
- tier: T2
- copyright: PD
- read-copy: URL above (library/pma-procedures-order-8110-42d_faa_2014.pdf/.txt)
- found: 2026-11-09 WebSearch "FAA Order 8110.42D parts manufacturer approval \"first article inspection\" production inspection system"
- areas: P0-01
- summary: Civil-aviation regulator procedure for approving replacement/modification parts (PMA, 14 CFR 21 subpart K). Relevant to FAI:
  conformity inspections (§ 2-11) confirm that the article conforms to its approved design and that the facility can produce it; they are at the discretion of the
  certification office in coordination with the manufacturing inspection office; inspection reports from applicants with approved quality systems may be accepted
  for non-critical articles instead of FAA conformity inspection. The process flowchart places "conformity / first article inspection" after the identicality check;
  the sample certification plan lists "first article conformity" as a project milestone; reviewers are told to scrutinise original-manufacturer drawing notes
  that tie supply to engineering-approved first-article samples and source approval.
  Quality-system approval by the MIDO follows design approval (production procedures moved to Order 8120.22).
- concepts: PMA, conformity inspection, request for conformity (Form 8120-10), National Automated Conformity Inspection Process (NACIP), first article conformity,
  identicality, test and computation, source control drawing, critical item, PartSCP (part-specific certification plan).
- follow-up: FAA Order 8120.22 (Production Approval Procedures); AC 21-43 (production under 14 CFR 21); 14 CFR 21.137 quality system (PD, eCFR); MARPA Document 1100 (industry, not read).

### pma-streamlined-process_faa_2012
- cite: US Federal Aviation Administration (2012). Order 8110.119 — Streamlined Process for Parts Manufacturer Approval (PMA). Effective 2012-11-30. https://www.faa.gov/documentLibrary/media/Order/8110.119.pdf
- lang: en
- type: report (regulator order)
- tier: T2
- copyright: PD
- read-copy: URL above (library/pma-streamlined-process_faa_2012.pdf/.txt)
- found: 2026-11-09 same WebSearch as pma-procedures-order-8110-42d_faa_2014
- areas: P0-01
- summary: Low-risk path for non-safety-significant PMA articles from experienced holders (≥ 4 years, no unresolved alert bulletins, ADs or systemic findings).
  For such articles the regulator may forgo its initial conformity inspection; the applicant's own first article inspection report then documents conformity to the approved design.
  Shows risk-based substitution of a supplier FAI report for an authority inspection.
- concepts: non-safety-significant article, first article inspection report as conformity evidence, MoU, PartSCP, risk-based oversight.

### production-approval-procedures-8120-22b_faa_2025
- cite: US Federal Aviation Administration (2025). Order 8120.22B — Production Approval Procedures. 2025-09-25 (cancels 8120.22A). https://www.faa.gov/documentLibrary/media/Order/Order_8120.22B.pdf
- lang: en
- type: report (regulator order)
- tier: T2
- copyright: PD
- read-copy: URL above (library/production-approval-procedures-8120-22b_faa_2025.pdf/.txt; the faa.gov order-information page returned HTTP 403 to WebFetch, the PDF itself downloaded)
- found: 2026-11-09 WebSearch "FAA Order 8120.22 production approval procedures \"first article\" pdf" (follow-up of pma-procedures-order-8110-42d_faa_2014)
- areas: P0-01
- summary: Regulator procedure for production certificates, PMA and TSO authorisations under 14 CFR part 21; the term "first article" does not appear, the analogue is the
  authority conformity inspection. Between type certification and production-certificate issue the authority inspects incoming material, installations and finished
  products and records each on a conformity inspection record (Form 8100-1); as parts of the quality system are provisionally approved, conformity inspection is
  reduced to spot checks. For PMA the authority decides within 30 days whether to inspect conformity, based on article criticality, applicant history, complexity and
  supplier control, and verifies manufacturing critical processes needed to achieve design characteristics; an article conformity may be repeated when new articles
  are added by supplement or when the manufacturer expands or relocates (relocation as re-inspection trigger, cf. 9102).
  PMA applications must give the drawing revision level that baselines the design for later changes.
- concepts: conformity inspection record (FAA Form 8100-1), request for conformity (Form 8120-10), provisional approval, spot-check conformity, preliminary certificate management audit,
  manufacturing critical process, design characteristics, baseline drawing revision, prepositioning of prototype articles.
- follow-up: AC 21-43; 14 CFR 21.137 (quality system elements, incl. inspection and test).

### Medical devices — process validation (IQ/OQ/PQ) analogue (snowball)

### injection-moulding-validation-heart-valve-packaging_guerra_2020
- cite: Guerra, M. (2020). Validation of the injection molding process to produce the primary packaging of tissue heart valves. Master's thesis, Biomedical Engineering, Politecnico di Torino (supervisor S. Spriano). https://webthesis.biblio.polito.it/13756/
- lang: en
- type: thesis-msc
- tier: T3
- copyright: OL:CC-BY-NC-ND-3.0 (repository licence statement on the item page)
- read-copy: https://webthesis.biblio.polito.it/13756/1/tesi.pdf (thesis repository; library/injection-moulding-validation-heart-valve-packaging_guerra_2020.pdf/.txt)
- found: 2026-11-09 WebSearch "medical device manufacturing process validation IQ OQ PQ injection moulding open access journal article" (B1 scope addition: medical IQ/OQ/PQ)
- areas: P0-01
- summary: Worked example of the medical-device analogue of FAI: re-validation of an already-validated moulding process (polycarbonate jar, lid, retainer shelves of a
  sterile-barrier package) after the supplier replaced a hydraulic press with an electric one. A validation protocol states equipment, personnel, duration, methods,
  acceptance criteria, product requirements and statistical sample-size rationale, accompanied by a process FMEA. Only factors affected by the change are re-assessed
  (material, moulds, operators, environment are held unchanged). IQ = installation documents checked against the supplier's protocol; OQ = 2³ runs at the extreme
  values of melt temperature, holding time and holding pressure (worst-case challenge), parts inspected for aesthetic, dimensional, mechanical (residual stress by solvent
  crazing), and functional (leak, opening) characteristics; PQ = three lots at nominal settings (melt temperature stepped 5 °C between lots), incoming inspection by
  sampling (AQL), and capability study. Variants sharing a mould and settings were not repeated in PQ.
- concepts: process validation (ISO 13485 7.5.6), revalidation after equipment change, IQ/OQ/PQ, validation technical protocol, worst-case (OQ) runs, critical process parameters,
  CTQ, AQL sampling (general inspection level I), Cpk/Ppk, process window, aesthetic defect acceptance criteria.
- inputs/outputs: drawings/specifications and process-parameter ranges -> validated parameter window, inspection results per run, capability indices.
- materials/conditions: polycarbonate and other thermoplastic packaging parts; dimensions checked with a calibrated 150 mm digital caliper (accuracy 0.02 mm, resolution 0.01 mm).
- reported-results: sample-size rules stated: minimum 59 parts per component type (company procedure, 5 % significance), 8 parts per OQ run; PQ lots of 163 parts with
  13 sampled per lot (AQL 1 %, lot size 151–280, one reject rejects the lot); acceptance Cpk > 1.33 and Ppk > 1.33; reported indices exceeded 1.33 (as stated).
- stated-limitations: single supplier and product family; only the effect of the press change evaluated.
- follow-up: GHTF/SG3/N99-10 (blocked BW, already logged); ISO 11607-2 (packaging process validation; standard entry below if found).

### iso-11607-2-packaging-process-validation_iso_2019
- cite: ISO 11607-2:2019 Packaging for terminally sterilized medical devices — Part 2: Validation requirements for forming, sealing and assembly processes (2nd ed.; EN ISO 11607-2:2020, amendments A11:2022 and A1:2023; status: current)
- copyright: PW (free national preview read: front matter, contents, introduction, scope)
- scope: Requirements for developing and validating the packaging processes for terminally sterilised medical devices: forming, sealing and assembly of preformed sterile
  barrier systems, sterile barrier systems and packaging systems; applies to industry and health-care facilities; aseptic manufacture not fully covered.
- governs: packaging-process validation as the packaging-sector analogue of first-production qualification: clause 4 general requirements (quality system, risk management,
  sampling, test methods, documentation); clause 5 validation (5.2 installation qualification, 5.3 operational qualification, 5.4 performance qualification,
  5.5 formal approval, 5.6 process control and monitoring, 5.7 process changes and revalidation); clause 6 assembly.
- related: ISO 11607-1 (materials and systems); ISO 13485 (iso-13485-medical-devices-qms_iso_2016); supersedes ISO 11607-2:2006; national STN EN ISO 11607-2:2020.
- source-of-info: https://normy.normoff.gov.sk/norma/130502/ (scope via portal API; preview PDF /norma/130502/nahlad, library/iso-11607-2-2019-preview_iso_2019.pdf)
- purchase: not priced on the checked page; checked 2026-11-09.
- found: 2026-11-09 Slovak standards portal API name=ISO 11607-2 (follow-up of injection-moulding-validation-heart-valve-packaging_guerra_2020; B1 scope addition: packaging)
- areas: P0-01

### en-9103-key-characteristics-variation_asdstan_2023
- cite: EN 9103:2023 Aerospace series — Quality management systems — Variation management of key characteristics (ASD-STAN/CEN; supersedes EN 9103:2014; IAQG 9103 family, SAE AS9103A in the Americas, SJAC 9103 in Japan; status: current; STN EN 9103:2024, 36 pp.)
- copyright: PW (free national preview read: foreword, contents, introduction, scope)
- scope: Variation-management requirements for key characteristics (KCs), mainly for new parts entering ongoing production but also parts already in production and maintenance;
  applies to all production processes affecting KC variation and to all levels from assemblies down to basic materials including castings and forgings.
  Requires understanding of process elements affecting KCs, determination of process KCs, control and capability assessment, and a control plan for KCs and process parameters.
- governs: seven-stage model (from contents): 1 product/KC review (product KCs, process KCs, substitute KCs); 2 control plan, process flow, process risk analysis;
  3 trial operation to generate data (data-collection plan, trial parts, measurement system analysis, control charts); 4 analysis; 5 action (reaction plan, MSA for incapable process,
  containment); 6 continued monitoring; 7 process change management; clause 6 control-plan content; Annex B (normative) reaction plans.
  Link to FAI: KCs are among the items evaluated in 9102 FAI planning (sjac-9102c-public-comment-draft_sjac_2023); 9103 revised to align with EN 9100, 9102, 9138, 9145.
- related: EN 9102:2024, EN 9145:2018, EN 9100:2018, EN 9138; SAE AS9103A; supersedes EN 9103:2005 and EN 9103:2014 (+AC:2015).
- source-of-info: https://normy.normoff.gov.sk/norma/138313/ (preview /norma/138313/nahlad; library/en-9103-2023-preview_cen_2023.pdf)
- purchase: not priced on the checked page; checked 2026-11-09.
- found: 2026-11-09 Slovak standards portal API name=EN 9103 (seed digest gap: AS9103/EN 9103)
- areas: P0-01, P0-06

### en-9162-operator-self-verification_asdstan_2018
- cite: EN 9162:2018 Aerospace series — Aerospace operator self-verification programs (ASD-STAN/CEN; IAQG 9162; status: current; STN EN 9162:2019)
- copyright: PW (scope only, from the portal API)
- scope: Basic elements and a standard structure for operator self-verification programmes in aviation, space and defence production (aircraft, weapons platforms, space vehicles,
  hardware, software, electronics, engines, composites); complementary to contractual and statutory requirements.
- governs: when production operators may verify their own work; relevant to FAI because 9102 states operator self-verification is not "independent" for FAI
  (en-9102-2024-first-article-inspection_asdstan_2024).
- related: EN 9100, EN 9102.
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=EN%209162
- purchase: not checked.
- found: 2026-11-09 Slovak standards portal API name=EN 9162
- areas: P0-01

### Space (snowball)

### hardware-qa-program-requirements-npr-8735-2c_nasa_2021
- cite: NASA (2021, chg 2 2023). NPR 8735.2C — Hardware Quality Assurance Program Requirements for Programs and Projects. NASA Procedural Requirements, 2021-03-12. https://nodis3.gsfc.nasa.gov/npg_img/N_PR_8735_002C_/N_PR_8735_002C_.pdf
- lang: en
- type: report (agency procedural requirement)
- tier: T2
- copyright: PD
- read-copy: URL above (NODIS; library/hardware-qa-program-requirements-npr-8735-2c_nasa_2021.pdf/.txt)
- found: 2026-11-09 WebSearch "NPR 8735.2 Hardware Quality Assurance Program Requirements ... \"first article\" mandatory inspection points" (B1 scope addition: space MIP/MRR); NASA-STD-6030 refers to it for PRR
- areas: P0-01
- summary: US space-agency analogue of FAI gates without the term "first article". Production Readiness Reviews mitigate risk where production or documentation errors are likely
  to cause defects; recommended PRR criteria (Appendix F, adding to NPR 7123.1) include identified critical process controls and limits, identified pre-production,
  in-process and post-production government mandatory inspection points (GMIPs) with schedules, agreed acceptance data package (ADP) content, and success criteria of
  sufficient controls against latent defects, data systems that capture conditions and results unique to the production run, and traceability of the produced item to material lots
  and process conditions. Distinguishes first-party (supplier) verifications, second-party surveillance by the acquirer (QA surveillance plans, mandatory inspection points that
  must be completed before production continues) and government contract QA; "insight" (parallel surveillance) vs "oversight" (MIPs). Sampling across several attributes under one
  GMIP record needs a recorded risk assessment; skipped GMIPs go to project risk review. Complex verifications (e.g. NDE, microstructural analysis) need special procedures and training.
- concepts: production readiness review (PRR), government mandatory inspection point (GMIP), mandatory inspection point (MIP), QA surveillance plan (QASP), insight vs oversight,
  first-/second-party verification, government contract quality assurance (GCQA), acceptance data package (ADP), inherited item, critical acquisition item.
- follow-up: NPR 7123.1 (systems engineering; PRR criteria, PD); NASA FAR Supplement 1846.4; 48 CFR 46.4 (PD).

### Aerospace and defence prime-contractor FAI instructions (snowball)

### supplier-fai-instruction-qa-sp52_textron_2018
- cite: Textron Systems (2018). Supplier First Article Inspection Instruction, QA-SP52 Rev. C (2018-04-30; initial release 2009). https://www.textronsystems.com/sites/default/files/_documents/QASP52_Supplier%20FAI_RevC.pdf
- lang: en
- type: report (prime-contractor supplier instruction)
- tier: T3
- copyright: FR (publicly posted; marked "uncontrolled if printed"; no proprietary or use-restriction notice found)
- read-copy: URL above (publisher version; library/supplier-fai-instruction-qa-sp52_textron_2018.pdf/.txt)
- found: 2026-11-09 WebSearch (NPR 8735.2 query) — follow-up of mfc-quality-fai-guidebook_lockheed_2024 ("other prime/supplier FAI guides ... comparison of trigger lists and per-feature recording rules")
- areas: P0-01, P0-05
- summary: Defence prime's flow-down of AS9102 (only when invoked by purchase-order code). Triggers for full/partial FAI repeat the 9102B list (design change affecting fit/form/function;
  change of source, process, inspection method, location, tooling or material; NC program change or media translation; natural/man-made event; two-year lapse).
  FAI on product representative of the first production run, preferably the first piece; a nonconformance found at FAI requires rework/repair of the whole lot.
  Exempt unless directed: catalogue standard hardware, electronic piece parts, software, COTS, raw stock, and items with FAI evidence within the last two years.
  Every characteristic and drawing note gets a unique number on the drawing and form; variables data in drawing units with calibrated devices; attributes only when no
  variables method is feasible or no numerical limits; "CMM reports for models" must show the points inspected, tolerances and actual measurements.
  Notable stated rule: special tools fabricated as an inspection medium (jigs, templates, fixtures) shall not be used for FAI; part-specific gauges/tooling must be qualified and traceable.
  FAI package adds material certs (to the specification, a plain C of C not accepted), special-process certs (incl. NDT), component conformance evidence, functional test data,
  and MRB records; build documentation is reviewed against the drawing.
- concepts: FAI invocation by PO code, first piece of production lot, lot rework on FAI nonconformance, CMM report content for model-based parts, special inspection tooling exclusion,
  delta FAI, build documentation review, source control drawing items.
- follow-up: other prime instructions surfaced in the same search (lockheedmartin RMS FAI July 2022 returned 404; cubic S-019 .docx; cav-systems SFAR V3; boeingsuppliers FAI page) — screened next.

### Nuclear (snowball)

### rg-1-164-dedication-commercial-grade-items_nrc_2024
- cite: US Nuclear Regulatory Commission (2024). Regulatory Guide 1.164, Revision 1 — Dedication of Commercial-Grade Items for Use in Nuclear Power Plants. ADAMS ML24038A310 (Rev. 0: 2017, ML17041A206; draft DG-1415, ML23187A531). Notice: 89 FR 33183 (2024-04-29).
- lang: en
- type: report (regulatory guide)
- tier: T2
- copyright: PD (full text not read: nrc.gov returned HTTP 403 to automated access for every ADAMS PDF tried -> blocked:BW)
- read-copy: Federal Register notice only, https://www.govinfo.gov/content/pkg/FR-2024-04-29/html/2024-08963.htm (via WebFetch summary)
- found: 2026-11-09 follow-up field of ip-43004-commercial-grade-dedication_nrc_2023; WebSearch "NRC Regulatory Guide 1.164 dedication of commercial-grade items for use in nuclear power plants pdf"
- areas: P0-01
- summary: Describes methods acceptable to the regulator for dedicating commercial-grade items and services (10 CFR 21, 50, 52) — the nuclear analogue of first-article acceptance.
  Rev. 1 clarifies dedication requirements and the definition of counterfeit, fraudulent and suspect items; Rev. 0 endorsed, with exceptions, an industry (EPRI) dedication guideline
  (per search-result snippets; the FR notice does not repeat this). Use of the guide is voluntary for licensees.
- concepts: commercial-grade dedication, counterfeit/fraudulent/suspect items (CFSI), endorsement with exceptions.
- follow-up: full text (MANUAL_DOWNLOADS: https://www.nrc.gov/docs/ML2403/ML24038A310.pdf, free, BW); EPRI 3002002982 (likely PW/RW); NEI 17-06 / DG-1402 (digital I&C dedication).

### Model-based / digital FAI (snowball)

### mbe-tdp-requirements_frechette_2011
- cite: Frechette, S.; Huang, P.; Carlisle, M. et al. (2011). Model Based Enterprise Technical Data Package Requirements. NISTIR 7749, National Institute of Standards and Technology. doi:10.6028/NIST.IR.7749
- lang: en
- type: report
- tier: T1
- copyright: PD
- read-copy: https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir7749.pdf (library/mbe-tdp-requirements_frechette_2011.pdf/.txt)
- found: 2026-11-09 OpenAlex search "\"first article inspection\" model-based" (B1 scope addition: model-based FAI)
- areas: P0-01, P0-03, P0-12
- summary: Report of a 2010 government–industry workshop and summit on technical data packages (TDPs) in a model-based enterprise, listing issues and proposed solutions by
  life-cycle phase. FAI-relevant statements: lack of visibility into equipment and process characterisation inhibits producing the complete data set needed by downstream
  uses such as first article inspection and consumption of characteristics in production planning; the AS9102 first article inspection report is not required as part of a TDP
  (issue D.14 in the tabulated needs); one sustainment remark notes technical-data validation reviews done without first-article manufacturing.
- concepts: model-based enterprise (MBE), technical data package (TDP), model-based definition, LOTAR (EN/NAS 9300), CDRL, characteristics consumption in planning, FAIR as TDP element.
- follow-up: NIST TN 1753 (2012 summit) and TN 1820 (2013 summit; downloaded as library/mbe-summit-report-2013_lubell_2014 — FAI content there is in vendor talk summaries, not used); P0-03 records MIL-STD-31000.

### Shipbuilding and naval (snowball)

### welding-brazing-qualification-s9074-aq-gib-010-248_navsea_1995
- cite: NAVSEA S9074-AQ-GIB-010/248 Requirements for Welding and Brazing Procedure and Performance Qualification (US Naval Sea Systems Command technical publication; 1995-08-01 edition, a later "Rev 1" exists; status: unknown; Distribution Statement A)
- copyright: PD (US government work, approved for public release) — text not read: no navy-hosted copy found; navsea.navy.mil returned HTTP 403; copies on third-party sites (everyspec, flippingbook, an engineering-company site) not used
- scope: Qualification of welding and brazing procedures and of welders/brazers for naval ship construction and repair. Per search-result snippets (not the text): defines a first article test as
  fabricating and evaluating a production part, or a simulated configuration of one, with an automatic (robotic) welding procedure to validate bead placement and soundness;
  each weld pass of the first article test assembly is visually examined for placement, profile and fusion, and butt welds are also examined by VT plus RT or UT.
- governs: first-article validation of automated (robotic) welding programmes in shipbuilding — an example of FAI applied to a process programme rather than a part number
  (cf. 9102 NC-program-change trigger).
- related: MIL-STD-1689 / MIL-STD-2035 (NDT acceptance for naval fabrication; not checked); T9074-AS-GIB-010/271 (NDT methods; Distribution A).
- source-of-info: WebSearch result snippets 2026-11-09 (queries in log); reseller listing https://shop.standards.ie/en-ie/standards/navsea-s9074-aq-gib-010-248-0-737849_saig_navsea_navsea_1792637 (not opened)
- purchase: reseller listing only (price not checked).
- found: 2026-11-09 WebSearch "NAVSEA \"first article\" inspection shipbuilding requirements technical publication pdf distribution statement A" (B1 scope addition: shipbuilding)
- areas: P0-01, P0-10

### Castings and forgings (snowball)

### casting-sampling-process_charbauski_2020
- cite: Charbauski, D. (2020). The Sampling Process. Casting Source (American Foundry Society buyer magazine), column, 2020-11-03. https://castingsource.com/node/1192
- lang: en
- type: web (trade-magazine column)
- tier: T4
- copyright: FR (no specific terms notice seen on the page)
- read-copy: URL above (WebFetch summary)
- found: 2026-11-09 WebSearch "castings \"first article\" dimensional layout inspection foundry steel founders society research report" (B1 scope addition: castings and forgings)
- areas: P0-01, P0-10
- summary: Buyer-side description of first-sample approval for castings, run before serial production under normal daily conditions (not hand-walked samples).
  The buyer's engineering team sets which evaluations the foundry or a third-party inspector performs. Three groups of checks: metallurgical (chemistry, tensile/yield/elongation,
  hardness, microstructure, application-specific tests such as Charpy), soundness (internal porosity graded against five ASTM radiographic reference levels from essentially defect-free
  to gross; radiography preferred because it leaves a permanent record, saw-cut sections at intervals as an alternative; plus surface and visual defects), and dimensional
  (from critical dimensions only up to a full layout of every drawing dimension; reported as scribed castings with recorded dimensions, full CMM reports, or 3D scans).
  Process documentation is submitted under the AIAG PPAP framework (control plan, PFMEA, flow diagram) at a level chosen by the buyer. Number of samples not specified.
- concepts: sample run, first-sample approval, full layout, scribed casting, soundness level, radiographic reference levels, gating/risering adjustment, solidification simulation, PPAP level.
- follow-up: SFSA white paper "Product Development and First Article Qualification" (2024) — blocked:BW (Cloudflare challenge), see log; ASTM radiographic reference standards for castings (designation only, P0-10).

### Additive manufacturing build qualification (snowball)

### am-medical-devices-technical-considerations_fda_2017
- cite: US Food and Drug Administration, CDRH/CBER (2017). Technical Considerations for Additive Manufactured Medical Devices — Guidance for Industry and FDA Staff. Issued 2017-12-05 (copy carries a 2024 QMSR transition notice). https://www.fda.gov/media/97633/download
- lang: en
- type: report (regulator guidance; nonbinding)
- tier: T2
- copyright: PD
- read-copy: URL above (library/am-medical-devices-technical-considerations_fda_2017.pdf/.txt)
- found: 2026-11-09 B1 scope additions (additive build qualification; medical process validation) — targeted fetch after dup check (P0-05 holds ISO/ASTM AM qualification standards by designation only; P0-10 holds NASA-STD-6030)
- areas: P0-01, P0-10
- summary: AM-specific reading of medical-device process validation (21 CFR 820.75): where output cannot be fully verified by later inspection and test, the process must be validated
  for all parts within a build, between builds and between machines (machines of the same model with identical parameters can still differ). OQ should challenge build-volume placement
  (orientation, spacing, packing density, edge vs centre regions) to set placement control limits. Revalidation triggers listed for AM: build-preparation software changes;
  material changes (supplier, specification, powder reuse, formulation) or handling; changed spacing/orientation in the build volume; software-workflow changes; physically moving the
  machine; post-processing changes. Acceptance activities may use NDE incl. CT/micro-CT for geometry, morphology and some performance characteristics; the chosen NDE technique should
  be discussed and documented. Test coupons must be shown representative of the device and of their build-volume region; criteria for rejecting one part vs the whole build are set before testing.
  Validated test methods required for monitoring and control.
- concepts: process validation, revalidation triggers, build volume placement, worst-case build, test coupon, witness coupon representativeness, build-cycle rejection criteria,
  in-process monitoring (melt pool, beam-focus temperature, chamber environment), software workflow validation, NDE (CT, micro-CT) for acceptance.
- materials/conditions: mainly powder bed fusion metals and polymers for medical devices.
- stated-limitations: nonbinding recommendations; lists are examples, not exhaustive.
- follow-up: GHTF SG3 N99-10 (cited as process-validation reference; blocked BW); ISO/ASTM 52920 (P0-05 designation record).

### Semiconductor (snowball)

### copy-exactly-ramp-up-strategy_terwiesch_2004
- cite: Terwiesch, C.; Xu, Y. (2004). The Copy-Exactly Ramp-Up Strategy: Trading-Off Learning With Process Change. IEEE Transactions on Engineering Management 51(1):70–84. doi:10.1109/TEM.2003.822465
- lang: en
- type: journal
- tier: T1
- copyright: PW (publisher); a repository copy exists at repository.upenn.edu (not read)
- read-copy: abstract only, via OpenAlex API
- found: 2026-11-09 OpenAlex search "\"copy exactly\" semiconductor fab" (B1 scope addition: semiconductor)
- areas: P0-01
- summary: Models production ramp-up (lab-like process scaled to volume) as a trade-off between learning (closing gaps between the written process recipe and how it is actually run)
  and changing the recipe itself. Explains the semiconductor "copy-exactly" practice of freezing the process for a period (no recipe changes) as a policy that delays changes,
  shown optimal when initial knowledge is low, life cycle short, demand growth steep and learning difficult.
- concepts: copy exactly, process freeze, production ramp-up, process recipe, yield learning, technology transfer between fabs.
- stated-limitations: analytical model (abstract level only read).
- follow-up: MIT LFM theses on cross-site processing in semiconductor fabs (OpenAlex W1567681538, 1998) — not pursued.

### Defence procurement (snowball)

### dlad-subpart-9-3-first-article_dla_2024
- cite: Defense Logistics Agency (2024). Defense Logistics Acquisition Directive (DLAD), Subpart 9.3 — First Article Testing and Approval (change 2024-0906, effective 2024-09-06), incl. procurement notes E01, E02, E08, E09, E10, M04, H07, L22. https://www.acquisition.gov/index%2Ephp/dlad/subpart-9.3-%E2%80%93-first-article-testing-and-approval
- lang: en
- type: report (agency acquisition regulation supplement)
- tier: T2
- copyright: PD
- read-copy: URL above (library/dlad-subpart-9-3-first-article_dla_2024.html/.txt)
- found: 2026-11-09 WebSearch "acquisition.gov DLAD 9.3 first article testing and approval ..." (follow-up of far-subpart-9-3-first-article_gsa_2026: DFARS/DLAD provisions)
- areas: P0-01, P0-05
- summary: Agency supplement to FAR 9.3 for spare-parts procurement. A first article test (FAT) in a technical data package must be justified against cheaper assurance methods;
  no FAT for reverse-engineering items, qualified-product codes, commercial items or items lacking technical data. Additional first-article samples may be ordered after a major
  technical-data change, a production lapse over 90 days, or a change of facility, manufacturing process, material, drawing, specification or source (contractor must notify).
  Waiver requires the same or similar item delivered within 5 years (3 years for critical safety items) with no change in processes, tooling, facility or manufacturing data, and the same
  design, method and facility. Contractor-performed FAT reports use DID DI-NDTI-80809B format, are marked with contract and lot numbers, and include confirmation that the same process and
  facilities will be used for production; 14-day notice before shipment. Government-performed FAT: exhibits shipped with contract, test reports, material certs/process sheets and the drawings used.
  Approved units are either held by the contractor at the production facility until all production is accepted, or kept by the Government (destroyed in test or kept as manufacturing standard).
  Schedules split into report/exhibit delivery, government evaluation, and production delivery after approval; "proven source" = has passed FAT and meets waiver criteria.
- concepts: first article test (FAT), FAT CLIN, FAT waiver, critical safety item, proven source, first article exhibit, manufacturing standard, contractor- vs government-performed FAT,
  DI-NDTI-80809B (test/inspection report DID), source control drawing, acquisition method suffix code (AMSC).
- follow-up: DI-NDTI-80809B (ASSIST, PD; check P0-05 DID entry); DFARS 209.3; FAR 52.246-2.

### aqap-2110-quality-design-development-production_nato_2016
- cite: NATO AQAP-2110 Edition D Version 1 (2016-06) NATO Quality Assurance Requirements for Design, Development and Production (status: current per search results; replaced Edition 3); read as the bilingual Czech defence standard ČOS 051672, 1st ed. (Úřad pro obrannou standardizaci, katalogizaci a státní ověřování jakosti, Praha 2020; in force 2017-06-19; replaces ČOS 051622, 051626, 051630)
- title-orig: Požadavky NATO na ověřování kvality při návrhu, vývoji a výrobě (cs)
- copyright: FR (issuer-published Czech/English parallel text, marked "not for sale", © the Czech defence standardisation office; no use-restriction notice found)
- scope: NATO contractual quality requirements invoking ISO 9001:2015 plus NATO-specific additions, used by acquirers and government quality assurance representatives (GQAR).
  No first-article clause in the text: the FAI-relevant hooks are notification of the GQAR/acquirer about subcontracts involving critical items, significant work, design or immature technology,
  and about rejected, reworked or repaired risk items (clause mapped to ISO 9001 8.4); production-control instructions down to material/part/component/subsystem level and
  workmanship criteria via written standards, representative samples or illustrations (8.5.1); mandatory traceability where failure could cause loss of equipment, performance or life (8.5.2).
- governs: supplier QMS requirements in NATO defence contracts; first-article requirements, where used, come from the contract (cf. far-subpart-9-3-first-article_gsa_2026, dlad-subpart-9-3-first-article_dla_2024).
- related: ISO 9001:2015; AQAP-2110-SRD.1 (guidance) and SRD.3 (application within an AS9100 QMS) — Bundeswehr-hosted copies returned HTTP 404; AQAP-2210 (software); EN 9100.
- source-of-info: https://oos-data.army.cz/cos/cos/051672.pdf (library/aqap-2110-czech-defence-standard-cos-051672_uos_2020.pdf/.txt); edition data from search results (dinmedia, difesa.it, bundeswehr.de)
- purchase: free from the Czech issuer; NATO original via NSO (not checked).
- found: 2026-11-09 WebSearch "NATO AQAP-2110 edition D quality assurance requirements design development production \"first article\" nso.nato.int" (seed digest gap: NATO AQAP-2110)
- areas: P0-01

### qradle-quality-readiness-ppap-e_rosa_2025
- cite: Rosa, G. J. (2025). QRADLE: Quality Readiness and Advanced Level — a method for quality resources prioritization and allocation using QRL and PPAP-E as part of high-reliability product development in low volume production industries. Doctoral thesis, Space Engineering and Technology, Instituto Nacional de Pesquisas Espaciais (INPE), São José dos Campos. http://urlib.net/sid.inpe.br/mtc-m12e/2025/09.26.18.43
- lang: en (Portuguese abstract)
- type: thesis-phd
- tier: T2
- copyright: OL:CC-BY-NC-3.0 (licence statement in the thesis)
- read-copy: http://mtc-m12e.sid.inpe.br/col/sid.inpe.br/mtc-m12e/2025/09.26.18.43/doc/publicacao.pdf (thesis repository; library/qradle-quality-readiness-ppap-e_rosa_2025.pdf/.txt)
- found: 2026-11-09 OpenAlex search "\"first article\" \"production readiness\"" (also listed in the seed log as an INPE 2025 lead)
- areas: P0-01, P0-05
- summary: Low-volume, high-reliability (aerospace/space) adaptation of automotive/aerospace APQP–PPAP. A Quality Readiness Level (QRL) per part number combines TRL, MRL,
  product/process changes, production quality performance and field reliability, plus FAA-based safety classification and customer impact; low-QRL part numbers receive an
  expanded PPAP (PPAP-E) of 15 deliverables: design, configuration control*, engineering approval, FMEA, MSA, FAI, control plan, accelerated life test*, composite approval*,
  workforce training*, visual acceptance criteria, customer requirements, marking/packaging/labelling, special-process approval*, sub-tier management* (*added to the AS9145-type list
  of design, engineering approval, FMEA, MSA, FAIR, control plan, visual criteria, packaging). The FAIR follows AS9102 Forms 1–3 per part number and is organised as a part-number tree
  (top assembly → sub-assemblies → components across supplier tiers). A case study and a satellite project apply the method; the thesis also gives HALT/HASS temperature and vibration
  profiles and checklists for accelerated-test approval.
- concepts: QRL (quality readiness level), PPAP-E, part-number prioritisation, FAIR tree across tiers, MRL/TRL, sub-tier management, special-process approval, HALT/HASS.
- reported-results: case study states over 98 % improvement in quality-resource efficiency, a cost-of-poor-quality curve shortened by six years and field reliability improved by two years (as stated; conditions in thesis).
- stated-limitations: case-study based; mentions that commercial FAIR software exists (fact only, not recorded further, § 4.3).
- follow-up: AS9145 (en-9145-apqp-ppap-aerospace_asdstan_2018); DoD MRL deskbook (alternative-ppap-weapon-systems-readiness_ireland_2017 follow-up).

### transit-vehicle-qa-program-guidelines_witkin_1976
- cite: Witkin, S. A. (1976). Quality Assurance Program Guidelines for Application to and Use by Manufacturers of Rail/Guideway Vehicles, Buses, Automatic Train Control Systems, and Their Major Subsystems. Jet Propulsion Laboratory for the US Urban Mass Transportation Administration (UMTA-QA Task IV), JPL 5040-34, August 1976. NTRS 19770010012.
- lang: en
- type: report
- tier: T2
- copyright: PD (US government-funded report in NASA NTRS)
- read-copy: https://ntrs.nasa.gov/api/citations/19770010012/downloads/19770010012.pdf (scanned; library/transit-vehicle-qa-program-guidelines_witkin_1976.pdf/.txt; OCR text has scanning errors)
- found: 2026-11-09 OpenAlex search "\"first article inspection\"" page 3 (seed digest gap: rail/US transit first-article practice)
- areas: P0-01
- summary: Early quality-assurance guideline for US urban transit rolling stock and train-control equipment, adapted from aerospace practice. Clause 8.5.2: first article inspection verifies that a production
  process is set up to produce conforming hardware and that its controlling documents are appropriate; producer FAI is mandatory for high-value or safety-related hardware, hardware made with special,
  new or numerically controlled tooling or special fabrication processes, and the first item from tooling, jigs and fixtures. The buyer may perform FAI at higher assembly levels to confirm the
  hardware matches the contract intent and to align producer and transit buyer; buyer FAI is usually mandatory on the first end item. Purchaser representatives perform or witness supplier FAI for
  the same categories plus hardware built to the vehicle producer's designs; contour-defining tooling and NC programmes/tapes must be proven by first article inspection before production use;
  source inspection at the highest assembly level where essential characteristics are still accessible.
- concepts: producer vs buyer first article inspection, first end item, tooling proof by FAI, NC tape proving, source inspection, high-value/safety-related hardware.
- stated-limitations: guideline (not mandatory); 1976 state of practice.
- follow-up: APTA rail standards (apta.com, blocked BW in seed); FTA procurement manual (blocked BW, this pass).

### am-quality-assurance-framework-defence_zivkovic_2026
- cite: Živković, S.; Malbašić, S.; Stepanović, M. (2026). A quality assurance framework for metal additive manufacturing. Proc. 11th International Scientific Conference on Defensive Technologies (OTEH 2026), Belgrade, pp. 850–856. doi:10.5937/OTEH26145Z
- lang: en
- type: conference
- tier: T2
- copyright: FR (open on the publisher's proceedings site; no licence statement found in the text)
- read-copy: https://scindeks-clanci.ceon.rs/data/pdf/proc-0095/2026/proc-00952608850Q.pdf (publisher version; library/am-quality-assurance-framework-defence_zivkovic_2026.pdf/.txt)
- found: 2026-11-09 OpenAlex search "\"first article inspection\"" page 3 (B1 scope addition: additive build qualification)
- areas: P0-01
- summary: Defence-sector proposal (Serbia) for certifying metal AM spare parts. Lists FAI among the EN/AS 9100 elements relevant to AM suppliers (with configuration/parameter control, material traceability,
  risk management, supplier control). Proposed sequence: process qualification by IQ (machine, software, infrastructure, environment), OQ (critical parameters such as laser power, scan speed,
  layer thickness, hatch spacing, verified on qualification specimens) and PQ (repeated full-chain production runs with dimensional inspection, NDT, destructive and mechanical testing); then part
  qualification, functional testing under operational conditions per an approved test plan, and finally a certificate of conformity with approval for serial production by the defence ministry.
  Notes part-to-part variation between machines with identical parameters and feedstock, and computational qualification initiatives (NIST CM4QC) as a future route.
- concepts: process vs part qualification, IQ/OQ/PQ for AM, certificate of conformity, approval for serial production, ISO/ASTM 52920:2023 (cited), Nadcap AM audit.
- stated-limitations: short framework paper; no case data.

### Change triggers and re-validation (snowball)

### alternative-manufacturing-changes-safety-critical_bergs_2020
- cite: Bergs, T.; Hermann, L.; Rey, J.; Barth, S. (2020). Methodology for the identification of alternative manufacturing changes for safety–critical components. Production Engineering 14:297–307. doi:10.1007/s11740-020-00960-1
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s11740-020-00960-1.pdf (publisher version; library/alternative-manufacturing-changes-safety-critical_bergs_2020.pdf/.txt)
- found: 2026-11-09 OpenAlex search "\"first article inspection\"" page 4 (results 151-200)
- areas: P0-01
- summary: For safety-critical medical and aerospace components, every manufacturing change needs revalidation/recertification (one cited example: changing a cutting-tool geometry for turning an
  aero-engine part costs about €135 k in revalidation). Proposes a systematic procedure that models the component's characteristics and the process chain (which process steps generate which
  characteristic), lists process steps able to realise a required characteristic change, and generates alternative manufacturing changes classified by adaptation level (control/parameter level,
  material level, structural level). States that parameter changes inside an already validated window may need only documentation updates (aerospace generic process validation),
  material-level changes need validation of the changed process only, and structural changes are usually major and need full revalidation; in medical technology the authority decides major vs
  minor change and hence full, partial or documentation-only revalidation. Validated on a medical case study (pump housing roughness reduction).
- concepts: manufacturing change (MC), manufacturing change management (MCM), revalidation extent, validated parameter window, adaptation levels, characteristic–process mapping, recertification cost.
- reported-results: method applied to a medical pump-housing case; revalidation cost figure for aero-engine tool change cited from literature (as stated).
- stated-limitations: case study simplified; complex real process chains motivate the method.
- follow-up: EN 9102 cited as related; their ref [43] (generic manufacturing process validation in aerospace) and [8] (medical change classification).

## Language sweep (2026-11-10)

### Russian

### fai-procedure-civil-aviation_blagikh_2017
- cite: Благих, Д. К. (2017). Порядок проведения контроля первого изделия. Экономика и социум 12(43):149–153.
- title-orig: Порядок проведения контроля первого изделия
- title-en: Procedure for carrying out first article inspection
- lang: ru
- type: journal
- tier: T3 (master's-student article in a lightly reviewed journal)
- copyright: OL:CC-BY (version not stated on the CyberLeninka page)
- read-copy: https://cyberleninka.ru/article/n/poryadok-provedeniya-kontrolya-pervogo-izdeliya/pdf (repository copy; library/fai-procedure-civil-aviation_blagikh_2017.pdf/.txt)
- found: 2026-11-10 CyberLeninka API "\"first article inspection\""
- areas: P0-01
- summary: Describes a customer–supplier FAI procedure for component suppliers in Russian civil aviation, with "контроль первого изделия" (КПИ) as the Russian rendering of FAI.
  Aims: objective documented evidence that engineering, design and technical requirements were understood and verified, plus validation of production operations incl. tooling and fixtures,
  as the gate before series production. Four stages: planning and agreeing the КПИ plan; preparation (supplier-readiness review); manufacture of a pilot lot (опытная партия); execution.
  Two flow variants: suppliers who also design the item (linked to design reviews PDR/CDR/FDR) and build-to-print contracts.
- concepts: контроль первого изделия (КПИ) = FAI; План по КПИ; Ведомость исполнения (compliance matrix); Акт КПИ (FAI certificate/report approved by the customer);
  заключение о готовности к серийному производству (statement of readiness for series production); КПИ в полном / неполном объеме (full / partial FAI); опытная партия изделий.
- triggers (full): new item or major change; new production site; change of sub-supplier or layout of equipment affecting assembly, function or geometry; production break > 2 years (customer decision);
  natural or man-made events affecting the process; justified customer request.
  triggers (partial): minor change; change of routing; change or new NC programs for critical operations; change of equipment, tooling, inspection methods or special inspection means;
  change of special-process parameters; changes made to correct nonconformities from an earlier КПИ; customer request.
- outputs: Акт КПИ approved by the customer once the full package shows the pilot lot conforms and the process is capable; on failure, the customer decides on a repeat full or partial КПИ.
- stated-limitations: no measurement-method or record-format detail; triggers closely follow the IAQG 9102 list.
- follow-up: ГОСТ Р 56176-2014 (Russian aerospace key-characteristics standard, 9103 analogue); Авиационные правила часть 21 (AP-21); Руководство 21.2D.

### gost-r-56173-first-article-inspection-aerospace_rosstandart_2014
- cite: ГОСТ Р 56173-2014 Системы менеджмента качества организаций авиационной, космической и оборонных отраслей промышленности. Требования к контролю первого изделия продукции авиационно-космического назначения (approved by Rosstandart 2014-10-16; in force from 2015-01-01; introduced for the first time; status: in force per the catalogue notice of 2015; current status not re-checked)
- title-en: Quality management systems of aviation, space and defence organisations — Requirements for first article inspection of aerospace products
- lang: ru
- type: standard
- copyright: PW (text not read; Russian official catalogue sites rst.gov.ru, protect.gost.ru, docs.cntd.ru and cn.gostinfo.ru refused connections or timed out from this client)
- scope: Russian national FAI standard for aerospace products; applies to assemblies, sub-assemblies and parts including castings and forgings;
  intended for organisations responsible for aerospace products conforming to design documentation; the organisation must flow the requirements to suppliers that realise any part of the design requirements;
  does not apply to purchased standard catalogue items or to delivered software (own-words paraphrase of the catalogue scope note).
  The scope mirrors the IAQG 9102 scope; whether it is an adoption (IDT/MOD) of EN 9102 is not stated in the catalogue notice read.
- governs: performing and documenting first article inspection (контроль первого изделия) in the Russian aerospace and defence supply chain.
- related: EN 9102 / AS9102 (IAQG 9102 family; relation not confirmed); ГОСТ Р 56176-2014 (key-characteristics variation management, 9103 analogue; cited by fai-procedure-civil-aviation_blagikh_2017);
  ГОСТ Р ЕН 9100-2011 (QMS; a 2018 draft identical to EN 9100:2016 seen on a university site, not used); ГОСТ Р 15.301-2016 (gost-r-15-301-product-development-production_rosstandart_2016).
- source-of-info: https://www.normacs.info/ntds/278 (catalogue notice, 2015-03-18; read 2026-11-10); WebSearch snippet of a meganorm page (mirror, not opened)
- purchase: not checked (official sale sites unreachable)
- found: 2026-11-10 WebSearch "ГОСТ Р \"контроль первого изделия\" стандарт авиационной космической оборонной"
- areas: P0-01

### ppap-russian-practice_ibragimov_2025
- cite: Ибрагимов, О. Д.; Тимонин, И. В.; Барданов, А. В. (2025). Процедура одобрения производственных деталей (PPAP) в автомобильной промышленности. Информационно-экономические аспекты стандартизации и технического регулирования (6).
- title-orig: Процедура одобрения производственных деталей (PPAP) в автомобильной промышленности
- title-en: Production part approval process (PPAP) in the automotive industry
- lang: ru
- type: journal
- tier: T3 (short review note)
- copyright: OL:CC-BY (version not stated on the CyberLeninka page)
- read-copy: https://cyberleninka.ru/article/n/protsedura-odobreniya-proizvodstvennyh-detaley-ppap-v-avtomobilnoy-promyshlennosti/pdf (library/ppap-russian-practice_ibragimov_2025.pdf/.txt)
- found: 2026-11-10 CyberLeninka API "\"PPAP\""
- areas: P0-01
- summary: Short overview of PPAP and its Russian adaptation. Restates AIAG PPAP purpose, up-to-18 elements, five submission levels (level 3 default) and three approval statuses
  (full, interim with corrective-action plan, rejection). States that the Russian normative basis is ГОСТ Р 51814.4-2004 (approval of production of automotive components),
  on which manufacturers build company standards (example: a KAMAZ company standard СТП 37.104.44.10-2010);
  notes that the Russian standard keeps the core verification elements but is worded more generally, leaving room for interpretation, especially for process changes (secondary statement citing a 2021 conference paper).
  Mentions ERP/PLM integration as a digitalisation trend.
- concepts: процедура одобрения производственных деталей; гарантия отгрузки продукции (PSW); уровни представления; полное / временное одобрение / отклонение; одобрение производства автомобильных компонентов.
- related: ГОСТ Р 51814.4-2004 «Системы менеджмента качества в автомобилестроении. Одобрение производства автомобильных компонентов» (Russian PPAP analogue; text not read, PW); ГОСТ Р 51814 series (Russian automotive QMS standards); ppap-4th-edition_aiag_2006.
- follow-up: Подгорний, Козловский, Панюков (2025) Методология APQP в автомобильном производстве, Известия Самарского научного центра РАН 2025(2):43–54 (on CyberLeninka).

### gost-15-309-testing-acceptance-produced-goods_mgs_1998
- cite: ГОСТ 15.309-98 Система разработки и постановки продукции на производство. Испытания и приемка выпускаемой продукции. Основные положения (interstate standard, Interstate Council for Standardization; in force in Russia from 2000-01-01; adopted also in Belarus, Kazakhstan and other CIS states; status reported as in force by catalogue snippets, not verified on an official site)
- title-en: System of product development and launching into manufacture — Testing and acceptance of produced goods — Basic principles
- lang: ru
- type: standard
- copyright: PW (text not read: rst.gov.ru, protect.gost.ru, docs.cntd.ru, tnpa.by, egfntd.kz gave no connection from this client; only unauthorised mirrors found, not used, § 4.4)
- scope: Basic rules for testing and acceptance of series-produced goods (own words, from title, table-of-contents snippets and secondary citations).
  Table-of-contents snippets show annexes on rules for type tests, criteria for assigning tests to the periodic category, and typical document forms for tests and acceptance.
  Secondary sources place qualification tests of the installation series / first industrial lot within this framework (see gost-r-15-301-product-development-production_rosstandart_2016);
  test categories named across sources: qualification (квалификационные), acceptance (приемо-сдаточные), periodic (периодические), type (типовые) tests.
- governs: the Russian/CIS test categories that gate series production after the first industrial lot; the FAI-equivalent gate is the qualification test (квалификационные испытания).
- related: ГОСТ Р 15.301-2016 (product development and launch into production); ГОСТ 16504-81 (testing and quality control terms); ГОСТ Р 56173-2014 (aerospace FAI, gost-r-56173-first-article-inspection-aerospace_rosstandart_2014);
  military series ГОСТ РВ 15.xxx (not public, not searched).
- source-of-info: WebSearch result snippets (2026-11-10) and the reference list of a 2021 StudNet student note (not included); no official page reached
- found: 2026-11-10 WebSearch "ГОСТ 15.309-98 Испытания и приемка выпускаемой продукции квалификационные испытания установочной серии ..."
- areas: P0-01

### Chinese

### fai-aviation-electromechanical-equipment_zhang_2024
- cite: 张文斌; 辛明超 (2024). 谈航空机电设备的首件鉴定. 质量与可靠性 2024(3):9–11, 18.
- title-orig: 谈航空机电设备的首件鉴定
- title-en: On first article qualification of aviation electromechanical equipment
- lang: zh
- type: journal
- tier: T2 (industry quality journal; practitioner article from an aviation-industry group company)
- copyright: PW (abstract read on the NAPSTIC literature portal; full text via Wanfang/NSTL, not opened)
- read-copy: https://search.napstic.cn/literature/periodical/010zlykkx202403002 (abstract page)
- found: 2026-11-10 WebSearch "首件检验 首件鉴定 航空 制造 质量管理 论文 hanspub.org" (lead first seen in the reference list of supplier-quality-fai-management_chen_2026)
- areas: P0-01
- summary: Treats first article qualification (首件鉴定) as a key quality-control step for military/aviation equipment and its supporting products.
  Starting from common problems seen in practice for aviation electromechanical equipment, discusses the purpose, timing and implementation of an effective 首件鉴定 (abstract only).
- concepts: 首件鉴定 (first article qualification, the GJB 908A term); 有效性 (effectiveness); 配套产品 (supporting/sub-tier products).
- stated-limitations: abstract only; content of the "typical problems" not seen.

### Japanese

### initial-flow-control-overseas-subsidiary_takanashi_2016
- cite: 高梨 千賀子 (2016). 海外グループ企業における初期流動管理の導入事例 ―海外での日本的生産マネジメントの展開―. 赤門マネジメント・レビュー 15(6):309–330. doi:10.14955/amr.150601
- title-orig: 海外グループ企業における初期流動管理の導入事例 ―海外での日本的生産マネジメントの展開―
- title-en: Introduction of early stage control at a foreign group company: overseas development of Japanese production management (English title as given by the journal)
- lang: ja
- type: journal (research note)
- tier: T2
- copyright: FR (no open licence shown on J-STAGE)
- read-copy: https://www.jstage.jst.go.jp/article/amr/15/6/15_150601/_pdf (publisher version; library/initial-flow-control-overseas-subsidiary_takanashi_2016.pdf/.txt)
- found: 2026-11-10 J-STAGE API "初期流動管理"
- areas: P0-01
- summary: Case study of introducing 初期流動管理 (early-stage / initial-flow control) at a minority-owned overseas automotive-parts partner. Defines the concept (section 4.1):
  the period from new-product development until stable mass production is designated for special management separate from routine control, aimed at preventing quality problems;
  it sets up the "conditions for making good products", after which routine production (定常流動) only manages deviations from those conditions (変化点管理, change-point management).
  Reproduces a Tier-1 supplier's step model (after Sugiyama 2010): designation of the product for initial-flow control by novelty; design reviews / quality-assurance meetings 0–3
  (concept, release of mass-production drawings and move to 量産試作 production trial, shipment approval, and release from the initial-flow period once stable quality is confirmed).
  Main finding concerns organisation design (clear structural placement, information flow for decisions, evaluation and reward) rather than inspection content.
- concepts: 初期流動管理 (initial flow control / early stage control); 定常流動 (steady-state flow); 変化点管理 (change-point management); 量産試作 (mass-production trial);
  品質保証会議 (quality-assurance meeting); デザインレビュー; 出荷可否の判断 (shipment approval decision); 初期流動管理期間の解除 (release from the initial-flow period); フロントローディング.
- stated-limitations: single case; no measurement or record detail; the step model is attributed to an industry article (Sugiyama 2010, 品質 40(1):33–36, J-STAGE PDF stream empty when fetched).
- follow-up: 杉山 哲朗 (2010) (1) システム系 ⑦初期流動管理, 品質 40(1):33–36, doi:10.20684/quality.40.1_33 (PDF not retrievable 2026-11-10); JSQC-Std 22-001 (2019) new product and service development management guideline (doi:10.20684/quality.49.4_319).

### rolling-stock-manufacturing-reliability_hasunuma_2004
- cite: 蓮沼 美宣 (2004). JR東日本新津車両製作所の車両製造と信頼性の取組み (特集 製造現場における信頼性). 日本信頼性学会誌 信頼性 26(8):913–922. doi:10.11348/reajshinrai.26.8_913
- title-orig: JR東日本新津車両製作所の車両製造と信頼性の取組み
- title-en: Rolling-stock manufacturing and reliability activities at the JR East Niitsu rolling-stock plant
- lang: ja
- type: journal (special-issue feature)
- tier: T2
- copyright: FR (no open licence shown on J-STAGE)
- read-copy: https://www.jstage.jst.go.jp/article/reajshinrai/26/8/26_KJ00003386152/_pdf (publisher version, scanned with text layer; library/rolling-stock-manufacturing-reliability_hasunuma_2004.pdf/.txt)
- found: 2026-11-10 J-STAGE API "初品検査"
- areas: P0-01
- summary: Describes manufacturing and reliability practice at a railway operator's own rolling-stock plant. Section 4.2 describes 初品検査 (initial/first-article inspection of purchased items):
  applied to parts and materials first delivered by a new supplier and to parts and materials delivered for the first time after a new design or design change;
  performed under the plant's 初品検査標準 (first-article inspection standard) with all relevant departments present; inspection items and methods are specified in advance according to the quality level the part requires;
  the participants evaluate and a final pass/fail decision is made. Supplier selection and annual continuation assessment precede it; suppliers are shown how parts are fitted on the vehicle.
- concepts: 初品検査 (first-article inspection of purchased parts, rail); 初品検査標準; 初回納入部品 (first-delivery parts); 設計変更 (design change); 取引先評価登録標準 (supplier evaluation and registration standard).
- stated-limitations: no record formats or measurement-method detail; plant-specific practice.

### Korean

### initial-product-software-qa-weapon-system_yu_2021
- cite: 류지선; 송치훈; 권순모; 박병훈; 오진우 (2021). 무기체계 최초양산품 소프트웨어 품질보증 프로세스 연구. 한국산학기술학회논문지 22(1):285–293. doi:10.5762/KAIS.2021.22.1.285
- title-orig: 무기체계 최초양산품 소프트웨어 품질보증 프로세스 연구
- title-en: The process of software quality assurance about initial product in weapon system (English title as given)
- lang: ko
- type: journal
- tier: T1 (peer-reviewed; authors from the Korean defence quality agency DTaQ)
- copyright: FR (no licence statement in the PDF)
- read-copy: https://www.kais99.org/jkais/journal/Vol22No01/vol22no01p34.pdf (publisher site; library/initial-product-software-qa-weapon-system_yu_2021.pdf/.txt); koreascience.kr gave no connection to curl
- found: 2026-11-10 WebSearch "\"초도생산품\" 검사 절차 \"초도품\" 품질보증 군수품 규정 조항 정부품질보증"
- areas: P0-01
- summary: Korean defence analogue of FAI: 최초양산품 품질보증 (quality assurance of the initial-production item), done by the government quality agency when a weapon system is first contracted for series production after development and specification.
  Cites the basic military-goods QC regulation (군수품 품질관리 기본규정, art. 23(3)): initial production covers the first quantity produced after development, and its QA assesses mass-production feasibility and conformity to the specification finalised after development.
  Main check items listed: quality level of the production item vs development quality; completeness of production equipment, jigs and fixtures, facilities and test equipment; additional contract requirements;
  correction of shortfalls found in operational test; sufficiency and suitability of technical data.
  Contribution: for embedded software only the technical-data item can be checked, so the paper proposes a three-part software QA step (completeness of computer files, suitability of software technical documents,
  linkage of technical data to Korean defence specifications in the KDSIS registry) and reports its application.
- concepts: 최초양산 (initial production); 최초양산품 품질보증; 초도생산품 / 초도품검사 (other Korean terms for first article); 규격화 (specification); 형상확인 / PCA (physical configuration audit);
  제품형상식별서 (product configuration identification document); 운용시험평가 (operational test and evaluation); 국방기술품질원 (DTaQ); 정부품질보증 (government quality assurance).
- stated-limitations: software-centred; hardware FAI steps only listed.
- follow-up: 군수품 품질관리 기본규정 art. 23 (regulation text not found on an open official site; law.go.kr API needs an identity key).

### German

### erstbemusterung-legal-problems-automotive_gaiser_1997
- cite: Gaiser, A. S. (1997). Die rechtliche Problematik der Erstbemusterungspraxis in der Automobilindustrie. Berlin: Duncker & Humblot (Schriften zum Wirtschaftsrecht; doctoral thesis; ISBN 978-3-428-08927-7; e-book edition 2020).
- title-orig: Die rechtliche Problematik der Erstbemusterungspraxis in der Automobilindustrie
- title-en: The legal problems of initial-sample approval practice in the automotive industry
- lang: de
- type: thesis-phd (published as a book)
- tier: T2
- copyright: PW (publisher e-book; DNB digital copy link returned HTTP 403)
- read-copy: none (catalogue record only: DNB SRU)
- found: 2026-11-10 DNB SRU tit=Erstbemusterung*
- areas: P0-01
- summary: Doctoral thesis on the legal side of automotive initial-sample approval (Erstbemusterung): from its title and series, it treats how a customer's approval of initial samples
  relates to contract and liability law between OEM and supplier (content not read). Recorded because no other corpus source covers the legal status of an FAI/PPAP approval.
- concepts: Erstbemusterung; Erstmusterprüfung; Erstmusterfreigabe (initial-sample release); Qualitätssicherungsvereinbarung (quality assurance agreement, assumed context, not confirmed).
- related: Ensthaler, J.; Füßler, A.; Nuissl, D. (1997). Produktbeschreibung und Erstbemusterung. In: Juristische Aspekte des Qualitätsmanagements, Springer, pp. 123–130, doi:10.1007/978-3-642-59226-3_9 (PW, not read);
  VDA (1975) Sicherung der Qualität von Lieferungen in der Automobilindustrie: Lieferantenbewertung, Erstmusterprüfung (historical predecessor of VDA Band 2; catalogue record only).
- stated-limitations: not read; summary is inferred from title, series and catalogue data only.

### initial-sample-guideline-process-instrumentation_endress_2016
- cite: Endress+Hauser Sicherheitstechnik (EHS) (2016). Leitfaden für Erstbemusterungen EHS (supplier guideline, 3 pp., PDF created 2016-01-13).
- title-orig: Leitfaden für Erstbemusterungen EHS
- title-en: Guideline for initial-sample submissions (process-instrumentation / explosion-protection products)
- lang: de
- type: web (supplier quality requirement)
- tier: T3
- copyright: FR (no restriction notice; footer says only that copies are not controlled)
- read-copy: https://endress.com/_storage/asset/10212047/storage/master/file/55434730/download/EHS_Leitfaden%20Erstmuster.pdf (issuer site; library/initial-sample-guideline-process-instrumentation_endress_2016.pdf/.txt)
- found: 2026-11-10 WebSearch "\"Erstmusterprüfung\" Schienenfahrzeuge OR Bahn OR Bundeswehr OR Medizinprodukte Anforderungen Leitfaden pdf -shop"
- areas: P0-01, P0-06
- summary: Buyer's initial-sample (Erstbemusterung) rules in process instrumentation incl. explosion-protected (Ex) equipment, outside automotive and aerospace.
  Triggers: new parts; buyer-initiated changes (drawing, delivery specification, material); supplier change notifications. Mandatory notification of relocation, process change, new/modified/replacement tools,
  tool rebuild or major maintenance, restart after tool failure, change of bought-in parts or materials; changed product only after release.
  Samples made with series equipment under series conditions, drawn at random from a representative production quantity, shipped in series packaging with the report (EMPB).
  Report: ballooned drawings (Positionsnummern) and specifications; measurement report per requirement; nonconforming dimensions flagged; measuring equipment or test conditions named per dimension;
  measuring equipment must be capable, guide value: measurement/test uncertainty ≤ 10 % of the smallest tolerance; measurement points or sketch where relevant; material evidence; process flow and control plan.
  Sample sizes: every cavity of multi-cavity tools (≥ 1 part each, cavity count on the report); ≥ 3 parts for non-tool-bound parts; short-term capability on ≥ 50 parts with cmk/cpk > 1.67 for marked characteristics.
  Special characteristics: significant (SC), critical (CC), Ex-relevant (EX); declaration of conformity per ISO/IEC 17050-1 (and EN ISO/IEC 80079-34 Annex C for Ex parts) with each delivery; records for CC-linked characteristics kept 30 years.
  Outcomes: release, release with conditions, rejection; release does not relieve the supplier of responsibility.
- concepts: Erstbemusterung; Erstmuster; Erstmusterprüfbericht (EMPB); Deckblatt; Neubemusterung; Anzeigepflicht (change-notification duty); Freigabe / Freigabe mit Auflagen / Ablehnung;
  Formnest (cavity); Kurzzeitfähigkeit (short-term capability, cmk); Prüfmerkmal (inspection characteristic, marked by an elongated circle); signifikantes / kritisches / Ex-relevantes Merkmal.
- stated-limitations: company-specific; applies unless otherwise agreed.

### Nuclear supply chain (language sweep, found via French leads)

### iso-19443-nuclear-supply-chain-qms_iso_2018
- cite: ISO 19443:2018 Quality management systems — Specific requirements for the application of ISO 9001:2015 by organizations in the supply chain of the nuclear energy sector supplying products and services important to nuclear safety (ITNS) (1st ed.; Amd 1:2024 on climate action; adopted as EN ISO 19443:2022 and A1:2024, e.g. STN EN ISO 19443:2022; status: current)
- copyright: PW (free national preview read: front matter and introduction)
- scope: QMS requirements for organisations supplying products and services important to nuclear safety (ITNS); the text embeds ISO 9001:2015 and adds nuclear-specific requirements.
  The introduction adds three principles to the ISO 9001 set: nuclear safety culture, determination of ITNS items and activities, and a graded approach to applying quality requirements.
  Whether it contains a first-article clause could not be checked from the preview (clauses 4–10 not shown).
- governs: supplier QMS in the nuclear-energy supply chain (the nuclear counterpart of EN 9100 for aerospace); French nuclear-safety inspection letters cite it for equipment suppliers (search snippet).
- related: iso-9001-qms-requirements_iso_2015; ASME NQA-1 (US nuclear QA; recorded in P0-05 as asme-nqa-1-nuclear-qa_asme_2024); ip-43004-commercial-grade-dedication_nrc_2023; rg-1-164-dedication-commercial-grade-items_nrc_2024.
- source-of-info: https://normy.normoff.gov.sk/api/standard/?name=ISO%2019443 (catalogue record) and https://normy.normoff.gov.sk/norma/135815/nahlad/ (20-page preview, read 2026-11-10)
- purchase: not checked
- found: 2026-11-10 WebSearch "\"inspection du premier article\" OR \"contrôle premier article\" OR \"revue de premier article\" exigences fournisseurs ferroviaire OR défense OR nucléaire pdf" (snippet of a French nuclear-safety inspection letter), then Slovak portal API
- areas: P0-01

### French

### supplier-quality-requirements-iav011_aviatec_2021
- cite: Aviatec Global Aviation (2021). IAV 011 indice F — Exigences qualité applicables aux fournisseurs d'Aviatec Global Aviation / Quality requirements applicable to Aviatec Global Aviation suppliers (work instruction, in force from 2021-02-02; 28 pp.; French text prevails over the English translation).
- title-orig: Exigences qualité applicables aux fournisseurs d'Aviatec Global Aviation
- title-en: Quality requirements applicable to Aviatec Global Aviation suppliers
- lang: fr
- type: web (supplier quality requirement)
- tier: T3
- copyright: FR (no restriction notice found)
- read-copy: https://www.aviatec.net/images/docs/IAV011-suppliers-quality-requirements-fr.pdf (issuer site; library/supplier-quality-requirements-iav011_aviatec_2021.pdf/.txt)
- found: 2026-11-10 WebSearch "\"inspection du premier article\" OR \"contrôle premier article\" OR \"revue de premier article\" ..."
- areas: P0-01
- summary: French aerospace supplier requirements; clause 5.11 "Revue du Premier Article (FAI)". Each product made under a strict control plan; the routing (gamme) is frozen during technical and industrial qualification
  so that series production matches what the customer validated. The FAI review and the first-article file (dossier 1er article) have two aims: validate conformity to technical, quality and regulatory order requirements,
  and verify producibility. Supplier must on its own initiative make a first-article file after a production break > 24 months and after a significant process change that may affect interface, function or geometry.
  Required for: first manufacture (new definition), significant definition change, break > 24 months, customer request.
- concepts: revue de premier article / contrôle de premier article (FAI); dossier premier article (FAI file); plan de contrôle; gamme figée (frozen routing);
  qualification technique et industrielle; productibilité (producibility); interruption de fabrication (production break).
- stated-limitations: company-specific; short clause.

### Portuguese

### master-sample-additive-manufacturing-ppap_fischer_2021
- cite: Fischer, L. A. S. (2021). Projeto para manufatura aditiva (DFAM) aplicado na fabricação de "peça modelo" utilizada na validação de gabaritos de controle e dispositivos de produção. Master's thesis, Universidade Federal do Paraná. hdl:1884/74071
- title-orig: Projeto para manufatura aditiva (DFAM) aplicado na fabricação de "peça modelo" utilizada na validação de gabaritos de controle e dispositivos de produção
- title-en: Design for additive manufacturing applied to making the "master sample" used to validate checking fixtures and production devices
- lang: pt
- type: thesis-msc
- tier: T3
- copyright: FR (no licence in the record metadata)
- read-copy: https://acervodigital.ufpr.br/handle/1884/74071 (repository record with Portuguese and English abstracts; full text not downloaded)
- found: 2026-11-10 BDTD VuFind API lookfor=PPAP
- areas: P0-01, P0-09
- summary: In automotive PPAP (18 elements), producing the "peça modelo" (master sample) used as the reference to calibrate and validate checking fixtures and production devices and to train operators
  is described as a major difficulty and a time/cost bottleneck. Proposes a DFAM procedure to assess feasibility and systematise making master samples by additive manufacturing; applied to two master samples of different geometry and function (abstract level).
- concepts: peça modelo / master sample; gabarito de controle (checking fixture); dispositivo de produção; PPAP (Processo de Aprovação de Peça de Produção); DFAM.
- stated-limitations: abstract only read; accuracy of AM master samples not seen.

### first-sample-approval-qs9000-case_souza_1998
- cite: Souza, D. O. M. de (1998). Aprovação de primeira amostra no sistema da qualidade QS9000 – um estudo de caso. Master's dissertation, Universidade de São Paulo.
- title-orig: Aprovação de primeira amostra no sistema da qualidade QS9000 – um estudo de caso
- title-en: First-sample approval in the QS-9000 quality system — a case study
- lang: pt
- type: thesis-msc
- tier: T3
- copyright: unknown (no full-text URL in the BDTD record; abstract read)
- read-copy: BDTD record USP_0f4ff45bc517a4d863e63f77c76208c9 (abstract only)
- found: 2026-11-10 BDTD VuFind API lookfor=PPAP
- areas: P0-01
- summary: Case study of PPAP ("aprovação de primeira amostra", first-sample approval) under QS-9000 at a diesel-engine supplier: planning for approval, the customer audit, and the solutions adopted for each of the
  14 items the PPAP manual of that era required; identifies success factors and difficulties (abstract only).
- concepts: aprovação de primeira amostra (first-sample approval = PPAP); Processo de Aprovação de Peça de Produção; QS-9000; auditoria do cliente.
- stated-limitations: historical (pre-IATF, 14-element PPAP); abstract only.

### Italian (institution) sources

### internal-ppap-e-axle-gears_cappello_2023
- cite: Cappello, E. (2023). Internal PPAP Analysis for E-axle Gears. Master's thesis, Politecnico di Torino (webthesis 26341).
- title-orig: Internal PPAP Analysis for E-axle Gears (thesis written in English at an Italian university)
- lang: en
- type: thesis-msc
- tier: T3
- copyright: OL:CC-BY-NC-ND (repository record)
- read-copy: https://webthesis.biblio.polito.it/26341/1/tesi.pdf (thesis repository; library/internal-ppap-e-axle-gears_cappello_2023.pdf/.txt)
- found: 2026-11-10 WebSearch "tesi \"campionatura\" PPAP \"primo pezzo\" OR \"prima campionatura\" approvazione fornitore automotive pdf"
- areas: P0-01, P0-06
- summary: Applies the 18-element PPAP, normally used for purchased parts, internally to gears made in-house for a new electric-axle gearbox in a powertrain plant (internship case).
  Walks through each element (dimensional results report, MSA, short-term capability, sample production parts, master sample, checking aids, PSW) and focuses on element 8 (MSA):
  repeatability and reproducibility of hand gauges (attribute and variable, 1/20 mm resolution) and automated in-line measuring machines, plus annual gauge checks; reports difficulties and how they were handled.
  Secondary statements: sample batch sizes agreed with the customer before PPAP; if fewer than 30 samples can be made before production, interim approval with a dimensional report;
  master sample marked with approval date and kept per tool or cavity; checking aids must be certified to dimensional requirements and maintained.
- concepts: internal PPAP (PPAP applied to in-house parts); Dimensional Results Report (DRR); MSA / gauge R&R; short-term capability (Cm/Cmk; Pp/Ppk for unstable processes); master sample; checking aids; interim approval.
- materials/conditions: steel transmission gears; in-line automated measuring machines and hand gauges; component drawings withheld as confidential by the company (not a restriction on the thesis).
- stated-limitations: single plant case; drawings and some data withheld.

### Polish

### military-equipment-acquisition-decision-116-mon_mon_2021
- cite: Minister Obrony Narodowej (2021). Decyzja Nr 116/MON z dnia 1 września 2021 r. w sprawie pozyskiwania sprzętu wojskowego. Dziennik Urzędowy Ministra Obrony Narodowej 2021, poz. 188 (amended e.g. by Decyzja Nr 183/MON of 2021-12-23; whether later decisions replaced it was not checked).
- title-orig: Decyzja Nr 116/MON Ministra Obrony Narodowej w sprawie pozyskiwania sprzętu wojskowego
- title-en: Decision No. 116/MON of the Minister of National Defence on the acquisition of military equipment
- lang: pl
- type: report (official administrative act)
- tier: T2 (government regulation)
- copyright: PD (official act; excluded from copyright under Polish copyright law, art. 4)
- read-copy: https://inforlex.pl/download/akty_pdf,U23,2021,244,188.pdf (reproduction of the official-journal PDF by a legal publisher; the official gazette site gave no connection; library/military-equipment-acquisition-decision-116-mon_mon_2021.pdf/.txt)
- found: 2026-11-10 WebSearch "Dziennik Urzędowy Ministra Obrony Narodowej 2021 poz. 188 decyzja nr 116/MON ..."
- areas: P0-01
- summary: Polish defence acquisition rules; § 30 sets the gate for the first production units (pierwsze egzemplarze produkcyjne) when buying from a technical documentation package:
  draft series-production technical documentation (DTPS) built from the design documentation, taking in recommendations from qualification tests (BK); acceptance-and-handover tests (BZO) on a complete item
  against the draft DTPS, run with the contractor's resources under supervision of the military representative office (RPW) and optionally a commission (KBZO); a test programme (PBZO) with methods based on technical conditions (WT),
  approved by the head of the Armament Agency; a final protocol and a ruling (orzeczenie) recommending whether series production can start; on a negative result, supplementary tests (BU-BZO, at the contractor's cost when the contractor caused it)
  or termination; final DTPS accepted after the commission's remarks are incorporated. Development work ends in qualification tests (BK) under a qualification-test programme and commission (KBK).
- concepts: pierwsze egzemplarze produkcyjne (first production units); badania zdawczo-odbiorcze (BZO, acceptance tests of first production units); badania kwalifikacyjne (BK, qualification tests);
  dokumentacja techniczna do produkcji seryjnej (DTPS); rejonowe przedstawicielstwo wojskowe (RPW, military representative office, government QA); orzeczenie (ruling); badania uzupełniające (supplementary tests); program badań.
- stated-limitations: procurement-level; no measurement or record-format detail; current validity not verified.

### Czech

### ppap-process-improvement-automotive_bartik_2021
- cite: Bartík, P. (2021). Zefektivnění procesu PPAP v automotive společnosti. Master's thesis, Univerzita Tomáše Bati ve Zlíně, Fakulta managementu a ekonomiky. hdl:10563/48275
- title-orig: Zefektivnění procesu PPAP v automotive společnosti
- title-en: Improvement of the PPAP process in an automotive company (English title as given)
- lang: cs
- type: thesis-msc
- tier: T3
- copyright: FR (repository rights field "Bez omezení" = no restriction on access)
- read-copy: https://digilib.k.utb.cz/bitstream/handle/10563/48275/bart%c3%adk_2021_dp.pdf (repository; library/ppap-process-improvement-automotive_bartik_2021.pdf/.txt)
- found: 2026-11-10 WebSearch "\"kontrola prvního kusu\" OR \"inspekce prvního kusu\" OR \"vzorkování\" PPAP diplomová práce dspace vut OR utb OR cvut"
- areas: P0-01, P0-05
- summary: Customer-side study of PPAP/initial-sample (vzorování) review for automotive spare parts at an OEM's parts-logistics organisation, following VDA 2; aims to cut review time per submission by ≥ 15 %.
  Reports, for the observed period, the shares of submission triggers: new part 78.32 %, new supplier 19.86 %, sub-supplier change 0.63 %, product change 0.38 %, part relocation 0.33 %.
  Rejection analysis (243 rejected submissions at one level, 87 at another; about 9 % of Level-1 submissions rejected): most rejections concern the drawing (drawing number of another part or not the latest approved revision),
  followed by missing or wrong material-data-system entries, wrong part numbers, missing part history (Teilelebenslauf), incomplete or swapped documents, missing safety report.
  Describes submission levels (incl. a minimal "Level E" and Levels 1–2 with dimensional report, material sheet, safety-characteristic measurement report), approval states (full = green, interim = yellow, rejected),
  waiving of PPAP levels in exchange for a successful VDA 6.3 process audit, and introduces a checklist and automatic checks in the supplier portal.
- concepts: vzorování (initial sampling / PPAP submission); krycí list (cover sheet); měrový protokol (dimensional report); životopis dílu / historie dílu (part history); opravné vzorování (corrective resubmission);
  plné schválení / dočasné schválení / zamítnutí; úroveň předložení (submission level); audit dle VDA 6.3.
- reported-results: time per review measured before/after (values in the thesis tables); trigger and rejection percentages as above, for the observed period only.
- stated-limitations: single organisation; spare-parts PPAP (parts 3–15 years after end of series production) differs from series PPAP.

### B3 scope additions (2026-11-10)

### dfars-part-209-contractor-qualifications_dod_2026
- cite: Department of Defense (2026). Defense Federal Acquisition Regulation Supplement (DFARS) Part 209 — Contractor Qualifications (acquisition.gov edition effective 2026-05-07). 48 CFR Part 209.
- lang: en
- type: report (regulation)
- tier: T1 (primary regulation)
- copyright: PD (US federal government work)
- read-copy: https://www.acquisition.gov/dfars/part-209-contractor-qualifications (library/dfars-part-209-contractor-qualifications_dod_2026.html)
- found: 2026-11-10 curl acquisition.gov (B3 scope addition "DFARS 209.3")
- areas: P0-01
- summary: DFARS Subpart 209.3 (first article testing and approval) is "Reserved": the DoD supplement adds nothing to FAR 9.3 for first article testing (FAR 9.3 and DLAD 9.3 are in far-subpart-9-3-first-article_gsa_2026 and dlad-subpart-9-3-first-article_dla_2024).
  The related DoD-specific gate is 209.270 aviation and ship critical safety items (CSI): items whose characteristic's failure, malfunction or absence could cause catastrophic/critical failure, unacceptable risk of injury or death,
  or (aviation) an uncommanded engine shutdown; such items may be bought, modified, repaired or overhauled only from sources approved by the design control activity (the responsible systems command),
  which identifies CSIs, approves qualification requirements and qualifies suppliers and products; quality-assurance requirements are referenced to DFARS 246.407 (S-70) and 246.504; contract clause 252.209-7010.
- concepts: critical safety item (CSI), aviation CSI, ship CSI; design control activity; source approval; qualification requirements (FAR 9.2); Subpart 209.3 reserved.
- follow-up: PGI 209.270-4; DFARS 246.407 (S-70), 246.504, 252.209-7010; Joint Aeronautical Commanders Group CSI handbook (not searched).


### survey-materials-equipment-classification-nr266_bureau-veritas_2026
- cite: Bureau Veritas Marine & Offshore (2026). NR266 Requirements for Survey of Materials and Equipment for the Classification of Ships and Offshore Units (Rule Note, March 2026 with amendments July 2026, consolidated; 205 pp.).
- lang: en
- type: standard (classification-society rule note)
- tier: T1 (classification rules)
- copyright: FR (all rights reserved; no use restriction beyond copyright found)
- read-copy: https://rulesexplorer-docs.bureauveritas.com/documents/nr266/jul2026/266-NR_Consolidated_2026-07.pdf (issuer site; library/survey-materials-equipment-classification-nr266_bureau-veritas_2026.pdf/.txt)
- found: 2026-11-10 WebSearch "classification society type approval procedure IACS procedural requirement type approval product certification ..." (B3 scope addition "classification-society type approval")
- areas: P0-01
- summary: Marine analogue of first-article / product approval: a per-item table states for each material or equipment (hull materials, machinery, piping, pressure equipment, electrical items, etc.)
  the design route — TA (type approval required), TA (HBV) (type approval with works recognition under the society's certification scheme NR320), DA (design assessment for the specific unit or via type approval) —
  plus the raw-material document, required examinations and tests (incl. hydraulic and NDT indices) and the product document: "C" (society product certificate, surveyor invited to attend tests) or
  "W" (manufacturer's works document stating test results and/or compliance with the approved type, e.g. EN 10204 3.1 for materials). Prototype tests are named for mass-produced items (e.g. turbines, pumps, valves)
  under the type-approval procedure of the steel-ship rules. Recognises EU MED module certificates and EU RO mutual-recognition type approval certificates; type approval certificates need not be re-issued for new requirements until expiry.
- concepts: type approval (TA); design assessment / appraisal (DA); HBV (works recognition) scheme; product certificate (C) vs works certificate (W); prototype testing; survey at works; surveyor attendance;
  EU RO Mutual Recognition Type Approval Certificate (Regulation (EC) 391/2009 art. 10); Marine Equipment Directive 2014/90/EU modules B+D / B+F / G.
- related: IACS UR Z26 (manufacturer approval documentation; text seen only on a member-society repost, not used); NR320 (BV certification scheme) and NR596 (mutual recognition) not read; other societies' equivalents (DNV, LR, ABS, PRS, CRS, TL) not read.
- stated-limitations: rules of one society; shipboard trials outside its scope.

### Ukrainian

### type-tests-serial-weapons-changes_mou_2024
- cite: Міністерство оборони України (2024-11-12). Як працює алгоритм проведення типових випробувань серійних зразків озброєння та військової техніки: пояснення Міноборони. mod.gov.ua (news explainer).
- title-orig: Як працює алгоритм проведення типових випробувань серійних зразків озброєння та військової техніки: пояснення Міноборони
- title-en: How the procedure for type tests of serial weapons and military equipment works: Ministry of Defence explanation
- lang: uk
- type: web (government explainer)
- tier: T3
- copyright: OL:CC-BY-NC-ND-4.0 (site licence link)
- read-copy: https://mod.gov.ua/news/2024/11/12/yak-praczyuye-algoritm-provedennya-tipovih-viprobuvan-serijnih-zrazkiv-ozbroyennya-ta-vijskovoyi-tehniki-poyasnennya-minoboroni (library/type-tests-serial-weapons-changes_mou_2024.html; content read through a model summary)
- found: 2026-11-10 WebSearch "\"першого виробу\" OR \"першої партії\" перевірка FAI оборонна промисловість стандарт ДСТУ OR СОУ кваліфікаційні випробування"
- areas: P0-01
- summary: Ukrainian defence counterpart of change-triggered (delta) re-verification: type tests (типові випробування) are mandatory to judge whether a proposed change to the design or manufacturing technology
  of a serial weapons item is effective and worth adopting; they run on items that already include the change, with scope sufficient to show the change's effect on performance characteristics;
  programme and methods are written by the manufacturer per ДСТУ В 15.211; tests are done by the manufacturer, a state test-and-certification institute or another enterprise with suitable facilities;
  results go into an act and protocols; if confirmed, the change is entered in the design documentation per ДСТУ В 15.902 and registered in the technical conditions through the MoD life-cycle directorate.
- concepts: типові випробування (type tests after a change); серійний зразок ОВТ; програма та методика випробувань; акт і протоколи; технічні умови (ТУ); ДСТУ В 15.211; ДСТУ В 15.902.
- related: gost-15-309-testing-acceptance-produced-goods_mgs_1998 (same post-Soviet test-category system: qualification, acceptance, periodic, type tests); improving-fai-electronics-production_liakh_2025.
- stated-limitations: news explainer; approving body and deadlines not stated.
