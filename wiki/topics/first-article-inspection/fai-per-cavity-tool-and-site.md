[Home](../../README.md) › [Topics](../README.md) › [First article inspection](README.md) › Per-cavity, per-tool and per-site practice

# Per-cavity, per-tool and per-site practice

A part made in a multi-cavity mould, on several lines, on several machines or at several sites is in effect made by several processes, and [first article](../../glossary/f.md#first-article) rules say how many of each must be checked.
This page collects those rules and the sample sizes the sources state.

## In brief

- Aerospace [first article inspection](../../glossary/f.md#first-article-inspection) (FAI) is per part number, on one or more representative items; assemblies and sub-assemblies have FAIs of their own.
- Automotive rules ask for one piece from every [cavity](../../glossary/c.md#cavity), mould, pattern, die, cell and line, each identified.
- Moving production to another site triggers a new FAI or inspection in most regimes; one procurement clause ties the first article and production to the same facility.
- New tools, rebuilt tools and NC programs are proven by FAI before production use.
- Additive-manufacturing [validation](../../glossary/v.md#validation) covers placement in the build volume and differences between machines.
- Stated sample sizes range from one piece per cavity to 300-part runs and 50-part capability studies.

## Per part number and assembly level

- Aerospace FAI is made per part number, on one or more representative items from the [first production run](../../glossary/f.md#first-production-run) [EN 9102:2024](../../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md) [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md).
  - Characteristics defined at assembly level are covered by the assembly's FAI.
  - Characteristics of a sub-part that assembly creates or alters may be covered there; all others need the sub-part's own FAI.
- Similar parts made by identical means may share one FAI [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md).
- One space thesis organises the reports as a tree from the top assembly across [supplier](../../glossary/s.md#supplier) tiers [Rosa 2025](../../sources/q/qradle-quality-readiness-ppap-e_rosa_2025.md).
- US transit buyers may run their own FAI at higher assembly levels, and usually on the first end item [Witkin 1976](../../sources/t/transit-vehicle-qa-program-guidelines_witkin_1976.md).
- Rail adds an optional first mounting inspection on the installed product for interfaces that the FAI could not check [ISO 22163:2023](../../sources/i/iso-22163-railway-qms_iso_2023.md). This comes from secondary descriptions; the standard was not read.
- US procurement has the contractor test "a stated number of units" set in the contract [FAR Subpart 9.3](../../sources/f/far-subpart-9-3-first-article_gsa_2026.md).

## Per cavity, mould and line

- One automotive customer's rules [Astemo Americas 2026](../../sources/s/supplier-development-manual-section-02_astemo_2026.md):
  - parts from every position of a multi-cavity die, mould, tool or pattern are measured, each cavity identified;
  - a first submission needs a 100 % [layout](../../glossary/l.md#layout-inspection) of one piece per cavity, numbered to match the results and a numbered drawing;
  - dimensional results are given for each unique process: cells, lines, cavities, moulds, patterns, dies;
  - samples and [master samples](../../glossary/m.md#master-sample) are kept per cavity, tool and line.
- A German buyer asks for at least one part from every cavity of a multi-cavity tool, with the cavity count on the report [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md).
- An in-house approval study keeps a master sample per tool or cavity, marked with its approval date [Cappello 2023](../../sources/i/internal-ppap-e-axle-gears_cappello_2023.md).
- A review states that dimensional results usually report at least six pieces per product and process combination (a secondary statement) [Hermans & Liu 2013](../../sources/n/new-product-development-ppap-approach_hermans_2013.md).
- A conference paper measured moulded parts from each cavity separately with optical 3D scanning [Braga et al. 2017](../../sources/r/risk-reduction-dimension-inspection-injection-molded_braga_2017.md):
  - at first validation of the tool and while setting the machine, to find shrinkage and [warpage](../../glossary/w.md#warpage);
  - comparing each cavity with CAD in colour maps, overlaying cavities, and checking combinations of parts from different cavities in assemblies;
  - only the abstract was read.
- A medical validation did not repeat performance runs for product variants that share a mould and settings [Guerra 2020](../../sources/i/injection-moulding-validation-heart-valve-packaging_guerra_2020.md).

## Per tool and program

- The 1976 US transit guideline requires FAI on the first item from tooling, jigs and fixtures [Witkin 1976](../../sources/t/transit-vehicle-qa-program-guidelines_witkin_1976.md).
  - Contour-defining tooling and NC programs or tapes must be proven by FAI before production use.
- The aerospace trigger list includes tooling changes, and NC program changes or translation to other media [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md).
- A German buyer requires notice of new, changed or replacement tools, tool rebuilds and major maintenance, and restart after tool failure [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md).
- A Chinese supplier study counts mould repair among the triggers [Chen & Zhang 2026](../../sources/s/supplier-quality-fai-management_chen_2026.md).
- Naval shipbuilding applies a [first article test](../../glossary/f.md#first-article-test) to an automatic welding procedure rather than to a part number [NAVSEA S9074-AQ-GIB-010/248](../../sources/w/welding-brazing-qualification-s9074-aq-gib-010-248_navsea_1995.md).
  - Per search snippets, each weld pass is examined visually, and butt welds also by radiography or ultrasound; the text was not read.

## Per machine and build

- US guidance for additively made medical devices asks for validation across all parts within a build, between builds and between machines [FDA AM guidance (2017)](../../sources/a/am-medical-devices-technical-considerations_fda_2017.md):
  - machines of the same model with identical parameters can still differ;
  - operational [qualification](../../glossary/q.md#qualification) should challenge placement in the build volume (orientation, spacing, packing density, edge or centre) to set placement limits;
  - the rules for rejecting one part or the whole build are set before testing;
  - moving a machine is a revalidation trigger.
- A defence framework notes part-to-part variation between machines with identical parameters and feedstock [Živković et al. 2026](../../sources/a/am-quality-assurance-framework-defence_zivkovic_2026.md).

## Per site

- US procurement can require the first article and production at the same facility [FAR Subpart 9.3](../../sources/f/far-subpart-9-3-first-article_gsa_2026.md).
- Defence spare parts: the report confirms that production will use the same process and facilities; approved units stay at the production facility until all production is accepted [DLAD Subpart 9.3](../../sources/d/dlad-subpart-9-3-first-article_dla_2024.md).
- Change of location is a trigger in aerospace [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md), a new site in Russian civil aviation [Blagikh 2017](../../sources/f/fai-procedure-civil-aviation_blagikh_2017.md), and transfer to another factory in Chinese military practice [NUAA 2018](../../sources/f/first-article-qualification-procedure_nuaa_2018.md).
- The civil-aviation authority may inspect [conformity](../../glossary/c.md#conformity) again when a manufacturer relocates [FAA Order 8120.22B](../../sources/p/production-approval-procedures-8120-22b_faa_2025.md).
- Relocation made up 0.33 % of submissions at one automotive buyer in the period observed [Bartík 2021](../../sources/p/ppap-process-improvement-automotive_bartik_2021.md).
- In semiconductor fabs, [copy exactly](../../glossary/c.md#copy-exactly) freezes the process when it is transferred and ramped up, as a policy that delays changes [Terwiesch & Xu 2004](../../sources/c/copy-exactly-ramp-up-strategy_terwiesch_2004.md). Only the abstract was read.

## Sample sizes as stated

- A [significant production run](../../glossary/s.md#significant-production-run) of one hour to one shift and at least 300 parts unless agreed [Astemo Americas 2026](../../sources/s/supplier-development-manual-section-02_astemo_2026.md).
- At least one part per cavity; at least 3 parts for parts not made in a tool; short-term [capability](../../glossary/p.md#process-capability-index) on at least 50 parts with cmk or cpk above 1.67 for marked characteristics [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md).
- If fewer than 30 samples can be made before production, an interim approval with a dimensional report (a secondary statement) [Cappello 2023](../../sources/i/internal-ppap-e-axle-gears_cappello_2023.md).
- A medical [process validation](../../glossary/p.md#process-validation) [Guerra 2020](../../sources/i/injection-moulding-validation-heart-valve-packaging_guerra_2020.md):
  - at least 59 parts per component type under a company procedure at 5 % significance, and 8 parts per operational run;
  - three performance lots of 163 parts with 13 sampled per lot (AQL 1 %, lot size 151–280; one reject rejects the lot);
  - acceptance at Cpk and Ppk above 1.33.
- A defence thesis proposes Ppk at least 1.33 for low-rate initial production and Cpk at least 1.67 for full-rate production [Ireland 2017](../../sources/a/alternative-ppap-weapon-systems-readiness_ireland_2017.md).
- Nuclear dedication samples per recognised standards, with a documented basis such as homogeneity, complexity, [lot](../../glossary/l.md#lot) or batch, and heat [traceability](../../glossary/t.md#traceability) [NRC IP 43004](../../sources/i/ip-43004-commercial-grade-dedication_nrc_2023.md).
- The castings column does not specify a number of samples [Charbauski 2020](../../sources/c/casting-sampling-process_charbauski_2020.md).

## Gaps and open questions

- How many first articles are needed is open: the aerospace rules say "one or more".
- No aerospace source read sets a per-cavity rule.
- How machine-to-machine differences in [additive manufacturing](../../glossary/a.md#additive-manufacturing) map onto per-part-number FAI is not stated.

## See also

- [When first article inspection is required](fai-triggers-and-repeats.md) — tool, machine and site changes among other triggers.
- [Production part approval and initial-sample approval](production-part-approval.md) — the automotive scheme behind most per-cavity rules.
- [Process validation and qualification](process-validation-and-qualification.md) — validation where output cannot be fully inspected.
- [Wall thickness and warpage](../../stages/wall-thickness-and-warpage.md) — measuring warpage from CT data.

## Sources

- [Astemo Americas 2026](../../sources/s/supplier-development-manual-section-02_astemo_2026.md) — Quality Assurance Supplier Manual, Section 2 — Supplier Development (Issue 27, 2026-01-11)
- [Bartík 2021](../../sources/p/ppap-process-improvement-automotive_bartik_2021.md) — Zefektivnění procesu PPAP v automotive společnosti
- [Blagikh 2017](../../sources/f/fai-procedure-civil-aviation_blagikh_2017.md) — Порядок проведения контроля первого изделия
- [Braga et al. 2017](../../sources/r/risk-reduction-dimension-inspection-injection-molded_braga_2017.md) — Risk reduction in dimension inspection of the plastic injection-molded parts from mechatronic devices by using optical 3D measuring techniques
- [Cappello 2023](../../sources/i/internal-ppap-e-axle-gears_cappello_2023.md) — Internal PPAP Analysis for E-axle Gears
- [Charbauski 2020](../../sources/c/casting-sampling-process_charbauski_2020.md) — The Sampling Process
- [Chen & Zhang 2026](../../sources/s/supplier-quality-fai-management_chen_2026.md) — Jiyu FAI guanli de gongyingshang zhiliang youhua celüe yanjiu [Research on Supplier Quality Optimization Strategy Based on FAI Management]
- [Defense Logistics Agency 2024](../../sources/d/dlad-subpart-9-3-first-article_dla_2024.md) — Defense Logistics Acquisition Directive (DLAD), Subpart 9.3 — First Article Testing and Approval (change 2024-0906, effective 2024-09-06), incl
- [EN 9102:2024](../../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md) — EN 9102:2024 — Aerospace series — First article inspection requirements
- [Endress+Hauser Sicherheitstechnik 2016](../../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md) — Leitfaden für Erstbemusterungen EHS (supplier guideline, 3 pp., PDF created 2016-01-13)
- [FAR Subpart 9.3](../../sources/f/far-subpart-9-3-first-article_gsa_2026.md) — US Federal Acquisition Regulation (48 CFR) Subpart 9.3 First Article Testing and Approval (9.301–9.308), with clauses 52.209-3 First Article Approval — Contract
- [Guerra 2020](../../sources/i/injection-moulding-validation-heart-valve-packaging_guerra_2020.md) — Validation of the injection molding process to produce the primary packaging of tissue heart valves
- [Hermans & Liu 2013](../../sources/n/new-product-development-ppap-approach_hermans_2013.md) — Quality Management in the New Product Development: a PPAP Approach
- [Ireland 2017](../../sources/a/alternative-ppap-weapon-systems-readiness_ireland_2017.md) — Selection of an Alternative Production Part Approval Process to Improve Weapon Systems Production Readiness
- [ISO 22163:2023](../../sources/i/iso-22163-railway-qms_iso_2023.md) — ISO 22163:2023 — Railway applications — Railway quality management system — ISO 9001:2015 and specific requirements for application in the railway sector
- [Nanjing University of Aeronautics and… 2018a](../../sources/f/first-article-qualification-procedure_nuaa_2018.md) — Shoujian jianding kongzhi chengxu [First article qualification control procedure]
- [NAVSEA S9074-AQ-GIB-010/248](../../sources/w/welding-brazing-qualification-s9074-aq-gib-010-248_navsea_1995.md) — NAVSEA S9074-AQ-GIB-010/248 — Requirements for Welding and Brazing Procedure and Performance Qualification
- [Rosa 2025](../../sources/q/qradle-quality-readiness-ppap-e_rosa_2025.md) — QRADLE: Quality Readiness and Advanced Level — a method for quality resources prioritization and allocation using QRL and PPAP-E as part of high-reliability product …
- [Society of Japanese Aerospace Companies (SJAC) 2023](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md) — SJAC 9102C Kōkū uchū — shokai seihin kensa yōkyū jikō [Aerospace — First article inspection requirements], public-comment draft V3.1
- [Terwiesch & Xu 2004](../../sources/c/copy-exactly-ramp-up-strategy_terwiesch_2004.md) — The Copy-Exactly Ramp-Up Strategy: Trading-Off Learning With Process Change
- [US Federal Aviation Administration 2025](../../sources/p/production-approval-procedures-8120-22b_faa_2025.md) — Order 8120.22B — Production Approval Procedures. 2025-09-25 (cancels 8120.22A)
- [US Food and Drug Administration 2017](../../sources/a/am-medical-devices-technical-considerations_fda_2017.md) — Technical Considerations for Additive Manufactured Medical Devices — Guidance for Industry and FDA Staff
- [US Nuclear Regulatory Commission 2023](../../sources/i/ip-43004-commercial-grade-dedication_nrc_2023.md) — NRC Inspection Manual, Inspection Procedure 43004 — Inspection of Commercial-Grade Dedication Programs (change notice 2023)
- [Witkin 1976](../../sources/t/transit-vehicle-qa-program-guidelines_witkin_1976.md) — Quality Assurance Program Guidelines for Application to and Use by Manufacturers of Rail/Guideway Vehicles, Buses, Automatic Train Control Systems, and Their Major …
- [Živković et al. 2026](../../sources/a/am-quality-assurance-framework-defence_zivkovic_2026.md) — A quality assurance framework for metal additive manufacturing

## Built from

- [areas/P0-01/digest.md](../../../areas/P0-01/digest.md) — L2 topic 6 and its additions (per-tool, per-site); measurement additions (sample sizes)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-01 ("Per-cavity / per-tool / per-site practice", stated numbers)

<!-- referenced-by:start -->
## Referenced by

- [First article inspection](README.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: S](../../glossary/s.md)
- [Measurement system analysis and capability](../uncertainty-and-conformity/measurement-capability-and-msa.md)
- [Polymer and elastomer moulding defects](../defects-by-material-and-process/polymer-and-elastomer-moulding-defects.md)
- [Process validation and qualification](process-validation-and-qualification.md)
- [Production part approval and initial-sample approval](production-part-approval.md)
- [When first article inspection is required](fai-triggers-and-repeats.md)
<!-- referenced-by:end -->
