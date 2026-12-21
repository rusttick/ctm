[Home](../../README.md) › [Topics](../README.md) › [First article inspection](README.md) › Process validation and qualification

# Process validation and qualification

Where the output of a process cannot be fully checked afterwards, as with sterile packaging or additively built metal, sectors validate the process itself rather than inspect a [first article](../../glossary/f.md#first-article).
Medical devices, packaging, additive manufacturing and semiconductor fabs describe this with staged [qualification](../../glossary/q.md#qualification) runs, frozen processes and rules for revalidation after a change.

## In brief

- ISO 9001 and ISO 13485 require [validation](../../glossary/p.md#process-validation) of processes whose output cannot be verified by later monitoring or measurement.
- The US medical-device rule has no "first article" term; production-start evidence lies in design transfer, process [validation](../../glossary/v.md#validation) and release records.
- Validation runs in three stages: [installation, operational and performance qualification](../../glossary/i.md#installation-operational-and-performance-qualification) (IQ, OQ, PQ), with worst-case runs in OQ and repeated lots in PQ.
- A change triggers revalidation, whose extent depends on the kind of change.
- Additive-manufacturing guidance extends validation to placement in the build and to differences between machines, and names CT among acceptance methods.
- Freezing a validated process is another way to keep series production equal to what was approved.
- No source states how these concepts map onto partial [first article inspection](../../glossary/f.md#first-article-inspection).

## Medical devices

- The US [Quality Management System](../../glossary/q.md#quality-management-system) Regulation incorporates ISO 13485 by reference [21 CFR 820 (QMSR)](../../sources/q/qmsr-21cfr820_fda_2026.md).
  - Its text contains no "first article" term.
  - Production-start evidence is carried by design transfer, validation of processes whose output cannot be fully verified, and product monitoring and release records.
- ISO 13485 requires validation of such production processes, including software used in production, and records of who released product [ISO 13485:2016](../../sources/i/iso-13485-medical-devices-qms_iso_2016.md). Only its public contents were read.
- ISO 9001 holds the same validation and periodic revalidation duty for any sector [ISO 9001:2015](../../sources/i/iso-9001-qms-requirements_iso_2015.md).
- A process-validation guidance cited by several sources could not be read (access blocked).

## Installation, operational and performance qualification

- A thesis gives a worked example: revalidating a moulding process for heart-valve packaging after the supplier replaced a hydraulic press with an electric one [Guerra 2020](../../sources/i/injection-moulding-validation-heart-valve-packaging_guerra_2020.md).
  - A protocol states equipment, people, duration, methods, acceptance criteria and the statistical basis of sample sizes, with a process FMEA.
  - Only factors affected by the change were reassessed; material, moulds, operators and environment were held unchanged.
  - IQ checked the installation documents against the supplier's protocol.
  - OQ ran 2³ combinations of the extremes of melt temperature, holding time and holding pressure, a worst-case challenge.
  - Parts were checked for appearance, dimensions, residual stress (by solvent crazing) and function (leak, opening).
  - PQ ran three lots at nominal settings, with the melt temperature stepped by 5 °C between lots, then sampling inspection and a capability study.
  - Its sample sizes are listed on [Per-cavity, per-tool and per-site practice](fai-per-cavity-tool-and-site.md).
- The packaging-process standard ISO 11607-2 has clauses on IQ, OQ, PQ, formal approval, process control, and changes and revalidation [ISO 11607-2:2019](../../sources/i/iso-11607-2-packaging-process-validation_iso_2019.md).
  - Only its preview (front matter, contents, introduction, scope) was read.
- A defence framework for metal [additive manufacturing](../../glossary/a.md#additive-manufacturing) spare parts proposes [Živković et al. 2026](../../sources/a/am-quality-assurance-framework-defence_zivkovic_2026.md):
  - IQ of machine, software, infrastructure and environment;
  - OQ of critical parameters such as laser power, scan speed, layer thickness and hatch spacing, on qualification specimens;
  - PQ by repeated full-chain runs with dimensional inspection, NDT, destructive and mechanical tests;
  - then part qualification, functional testing, a certificate of [conformity](../../glossary/c.md#conformity) and approval for serial production by the ministry.
  - It lists FAI among the aerospace quality-system elements relevant to AM suppliers, and cites ISO/ASTM 52920:2023.

## Additive manufacturing

- US guidance for additively made medical devices applies process validation where output cannot be fully verified by later inspection and test [FDA AM guidance (2017)](../../sources/a/am-medical-devices-technical-considerations_fda_2017.md):
  - validation covers all parts within a build, between builds and between machines;
  - revalidation triggers include changed build-preparation software, material (supplier, specification, powder reuse), spacing or orientation, software workflow, post-processing, and moving the machine;
  - acceptance may use NDE including CT and micro-CT; the chosen technique should be documented;
  - test coupons must be shown to represent the device and their region of the build.
  - The guidance is nonbinding and its lists are examples.
- NASA's standard for AM flight hardware works through an AM [control plan](../../glossary/c.md#control-plan), qualified material processes and part production plans [NASA-STD-6030](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md).
  - Its preproduction article follows the intent of the aerospace FAI standard and extends it to the internal quality of the material.
  - Its [defect](../../glossary/d.md#defect) and NDE rules are on [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md).

## Revalidation after a change

- A method for safety-critical medical and aerospace parts models which process steps create which characteristic, to find alternative manufacturing changes and their revalidation needs [Bergs et al. 2020](../../sources/a/alternative-manufacturing-changes-safety-critical_bergs_2020.md).
  - Changes inside a validated parameter window may need only documentation updates; structural changes usually need full revalidation.
  - The levels are listed on [When first article inspection is required](fai-triggers-and-repeats.md).
- Automotive practice revalidates when a primary process control is restored after an alternative one was used [IATF 16949 FAQs](../../sources/i/iatf-16949-faqs_iatf_2026.md).

## Frozen processes

- Semiconductor "[copy exactly](../../glossary/c.md#copy-exactly)" freezes the process recipe for a period during ramp-up [Terwiesch & Xu 2004](../../sources/c/copy-exactly-ramp-up-strategy_terwiesch_2004.md).
  - A model shows it to be optimal when initial knowledge is low, life cycles are short, demand grows steeply and learning is hard. Only the abstract was read.
- A French aerospace supplier clause freezes the routing during technical and industrial qualification, so that series production matches what the customer validated [Aviatec Global Aviation 2021](../../sources/s/supplier-quality-requirements-iav011_aviatec_2021.md).
- Japanese [early-stage control](../../glossary/e.md#early-stage-control) sets up the conditions for making good products; after release, routine production manages deviations from them [Takanashi 2016](../../sources/i/initial-flow-control-overseas-subsidiary_takanashi_2016.md).
- A Chinese supplier study proposes a production technical baseline list of inputs and conditions whose change requires re-verification [Chen & Zhang 2026](../../sources/s/supplier-quality-fai-management_chen_2026.md).
- A defence prime asks suppliers to keep the baseline process under change control [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md).

## Gaps and open questions

- How a frozen process or a validated parameter window maps onto partial-FAI rules is not stated by any source read.
- The process-validation guidance most often cited was blocked, and ISO 11607-2 was read only in preview.
- No first-article source was found for semiconductor equipment.

## See also

- [When first article inspection is required](fai-triggers-and-repeats.md) — change triggers and the extent of repeats.
- [First article equivalents across sectors](fai-sector-equivalents.md) — other sectors that gate production without the term.
- [Additive manufacturing defects](../defects-by-material-and-process/additive-manufacturing-defects.md) and [Polymer and elastomer moulding defects](../defects-by-material-and-process/polymer-and-elastomer-moulding-defects.md) — defects of additive and moulded parts.
- [Per-cavity, per-tool and per-site practice](fai-per-cavity-tool-and-site.md) — machine-to-machine differences and sample sizes.

## Sources

- [21 CFR Part 820 (QMSR)](../../sources/q/qmsr-21cfr820_fda_2026.md) — US Food and Drug Administration. 21 CFR Part 820 Quality Management System Regulation (QMSR), as amended by the final rule of 2024 (effective 2026-02-02); eCFR 
- [Aviatec Global Aviation 2021](../../sources/s/supplier-quality-requirements-iav011_aviatec_2021.md) — IAV 011 indice F — Exigences qualité applicables aux fournisseurs d'Aviatec Global Aviation / Quality requirements applicable to Aviatec Global Aviation suppliers (work …
- [Bergs et al. 2020](../../sources/a/alternative-manufacturing-changes-safety-critical_bergs_2020.md) — Methodology for the identification of alternative manufacturing changes for safety–critical components
- [Chen & Zhang 2026](../../sources/s/supplier-quality-fai-management_chen_2026.md) — Jiyu FAI guanli de gongyingshang zhiliang youhua celüe yanjiu [Research on Supplier Quality Optimization Strategy Based on FAI Management]
- [Guerra 2020](../../sources/i/injection-moulding-validation-heart-valve-packaging_guerra_2020.md) — Validation of the injection molding process to produce the primary packaging of tissue heart valves
- [International Automotive Task Force 2026](../../sources/i/iatf-16949-faqs_iatf_2026.md) — IATF 16949:2016 — Frequently Asked Questions (FAQs 1–31, FAQ 31 revised June 2026)
- [ISO 11607-2:2019](../../sources/i/iso-11607-2-packaging-process-validation_iso_2019.md) — ISO 11607-2:2019 — Packaging for terminally sterilized medical devices — Part 2: Validation requirements for forming, sealing and assembly processes
- [ISO 13485:2016](../../sources/i/iso-13485-medical-devices-qms_iso_2016.md) — ISO 13485:2016 — Medical devices — Quality management systems — Requirements for regulatory purposes
- [ISO 9001:2015](../../sources/i/iso-9001-qms-requirements_iso_2015.md) — ISO 9001:2015 — Quality management systems — Requirements
- [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md) — MFC Supplier First Article Inspection Guidebook
- [NASA 2021b](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md) — NASA-STD-6030 Additive Manufacturing Requirements for Spaceflight Systems
- [Takanashi 2016](../../sources/i/initial-flow-control-overseas-subsidiary_takanashi_2016.md) — 海外グループ企業における初期流動管理の導入事例 ―海外での日本的生産マネジメントの展開―. 赤門マネジメント・レビュー 15(6):309–330
- [Terwiesch & Xu 2004](../../sources/c/copy-exactly-ramp-up-strategy_terwiesch_2004.md) — The Copy-Exactly Ramp-Up Strategy: Trading-Off Learning With Process Change
- [US Food and Drug Administration 2017](../../sources/a/am-medical-devices-technical-considerations_fda_2017.md) — Technical Considerations for Additive Manufactured Medical Devices — Guidance for Industry and FDA Staff
- [Živković et al. 2026](../../sources/a/am-quality-assurance-framework-defence_zivkovic_2026.md) — A quality assurance framework for metal additive manufacturing

## Built from

- [areas/P0-01/digest.md](../../../areas/P0-01/digest.md) — L3 topic 10; L2 topic 7 and additions (medical, AM, semiconductor, change management); L3 open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-01; § 3.6 (NDE for AM); § 6.2 "Validation"
- [AREAS.md](../../../AREAS.md) — scope additions for P0-01 (medical IQ/OQ/PQ, additive build qualification, packaging, semiconductor)

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing data and build records](../report-formats/additive-manufacturing-data-records.md)
- [Additive manufacturing defects](../defects-by-material-and-process/additive-manufacturing-defects.md)
- [First article equivalents across sectors](fai-sector-equivalents.md)
- [First article inspection](README.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: Q](../../glossary/q.md)
- [Per-cavity, per-tool and per-site practice](fai-per-cavity-tool-and-site.md)
- [What first article inspection is](fai-definition-and-scope.md)
- [When first article inspection is required](fai-triggers-and-repeats.md)
<!-- referenced-by:end -->
