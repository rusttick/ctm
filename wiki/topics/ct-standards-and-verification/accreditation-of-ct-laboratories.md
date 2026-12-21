[Home](../../README.md) › [Topics](../README.md) › [CT standards and performance verification](README.md) › Accreditation of CT laboratories

# Accreditation of CT laboratories

[Accreditation](../../glossary/a.md#accreditation) is formal recognition that a laboratory is competent for stated tasks; for a CT laboratory it rests on ISO/IEC 17025 and on policies that say how often it must take part in comparisons.
Only Japanese and Chinese sources in the record describe CT within accreditation; for other countries no CT-specific document was found.

## In brief

- ISO/IEC 17025:2017 sets the competence requirements; clause 7.7 asks a laboratory to monitor the validity of its results, including through proficiency tests or other comparisons.
- The ILAC policy P9 (2024) makes participation part of that monitoring, to be planned by risk; comparisons other than proficiency tests are for when no suitable test exists.
- A European guidance document sets how much and how often to participate, by "area of technical competence".
- An ILAC guidance document says when measurements inside an inspection under ISO/IEC 17020 must meet ISO/IEC 17025.
- Japan's calibration scheme puts CT measuring systems into its coordinate-measuring-machine category and asks for participation at least once every four years.
- In China about 11 laboratories were accredited for industrial CT around 2021, mostly to a military standard; no accredited CT proficiency-testing provider existed anywhere, the authors state.

## ISO/IEC 17025 and the validity of results

- ISO/IEC 17025:2017 sets general requirements for competence, impartiality and consistent operation of testing and calibration laboratories [ISO/IEC 17025:2017](../../sources/i/iso-iec-17025-laboratory-competence_iso_2017.md).
  - Clause 7.7.1 covers monitoring the validity of results; 7.7.2 covers taking part in [proficiency testing](../../glossary/p.md#proficiency-testing) or other [interlaboratory comparisons](../../glossary/i.md#interlaboratory-comparison).
  - Accreditation bodies themselves work under ISO/IEC 17011:2017.
- Report content under ISO/IEC 17025 is on [Reports of laboratories and inspection bodies](../report-formats/laboratory-and-inspection-body-reports.md); [decision rules](../../glossary/d.md#decision-rule) and [uncertainty](../../glossary/u.md#uncertainty) under accreditation are on [Statements of conformity and guard bands in practice](../uncertainty-and-conformity/statements-of-conformity-in-practice.md).

## ILAC and European policy

- ILAC P9:01/2024 sets how accreditation bodies use proficiency testing and other comparisons for any body that tests or calibrates [ILAC-P9:01/2024](../../sources/p/policy-proficiency-testing_ilac_2024.md):
  - participation is an integral part of monitoring the validity of results;
  - comparisons other than proficiency tests should be used only when proficiency testing is unavailable or inappropriate;
  - bodies plan their level and frequency of participation by risk; accreditation bodies assess justified alternatives where nothing exists.
- Its Appendix A lists acceptable routes: a provider accredited to ISO/IEC 17043:2023 by a signatory of the arrangement or not, comparisons organised for other purposes, and self-organised comparisons following ISO/IEC 17043.
  - For the last two it points to EA-4/21; see [Proficiency testing and the scoring of comparisons](proficiency-testing-and-scoring.md).
- Appendix B gives availability criteria (competent provider, language, no development needed, timely) and appropriateness criteria.
  - For specialised techniques a scheme covering an important partial aspect may suffice; the [EPTIS](../../glossary/e.md#eptis) database is mentioned.
- Appendix C summarises risk factors: number of measurements, staff turnover and experience, [traceability](../../glossary/t.md#traceability) source, stability of the technique, use of the data, [conformity](../../glossary/c.md#conformity) statements, method complexity and [validation](../../glossary/v.md#validation).
- EA-4/18 G:2021 helps accreditation bodies judge participation and laboratories set their own level and frequency [EA-4/18 G:2021](../../sources/l/level-frequency-pt-participation_ea_2021.md):
  - level means which activities; frequency means rounds per unit of time;
  - both depend on the laboratory's other quality measures (reference materials, independent techniques, internal control, blind samples, a robust traceability chain) and on risk;
  - it defines an [area of technical competence](../../glossary/a.md#area-of-technical-competence): at least one measurement process, characteristic and product that belong together;
  - six case studies include a mechanical testing laboratory and a calibration laboratory.
- No public document of the global body that succeeds ILAC for this policy was found.

## Measurements inside inspections

- ILAC G27:07/2019 guides accreditation bodies and [inspection bodies](../../glossary/i.md#inspection-body) on measurements that are part of an inspection under ISO/IEC 17020 [ILAC-G27:07/2019](../../sources/m/measurements-inspection-process-ilac-g27_ilac_2019.md).
  - Inspection is examination plus a conformity decision; the guide asks three questions.
  - Does an element include measurement?
  - Should it be done under ISO/IEC 17025 accreditation (scheme owner's demand, subcontracting, offering the measurement separately, showing capability)?
  - Which 17025 requirements apply, through the "bridging" clauses of 17020, depending on how critical the measurement is to the outcome?
- Annexes compare the two standards on independence, traceability, method validation and quality assurance; nine case studies cover NDT and pressure tests.
- It lists the 17025 quality-assurance options: proficiency testing, other comparisons, reference materials, replicate tests, retesting retained items, intralaboratory comparisons and blind samples.
- It repeats the ILAC P9 statement that proficiency testing is not a usual element of accreditation for most kinds of inspection.
- It interprets ISO/IEC 17020:2012 only [ISO/IEC 17020:2012](../../sources/i/iso-iec-17020_iso_2012.md).

## Japan

- The Japanese accreditation body's guidance for calibrating [coordinate measuring machines](../../glossary/c.md#coordinate-measuring-machine) under the [JCSS](../../glossary/j.md#jcss) scheme lists JIS B 7440-11 among its standards [JCSS guidance JCT20113](../../sources/j/jcss-technical-guidance-cmm-jct20113_nite_2026.md):
  - CT measuring systems thus fall within the "length / form measuring instrument / CMM" calibration category;
  - three measurement types define the calibration scope (size, spacing, volumetric length; see [How the CT acceptance test designs differ](ct-acceptance-test-designs-compared.md));
  - the calibration range is normally up to 1000 mm; reference standards include lasers, [gauge blocks](../../glossary/g.md#gauge-block), [line scales](../../glossary/l.md#line-scale), CMMs and CMM gauges, with maximum intervals (CMM 1 year; gauge blocks and CMM gauges 2 years);
  - an artefact not based on size measurement needs a short gauge block added to capture [probing error](../../glossary/p.md#probing-error), and the same strategy as in the standard's calibration;
  - the [CMC](../../glossary/c.md#calibration-and-measurement-capability) uncertainty excludes the device under calibration, whose contributors are combined afterwards; ISO/TS 23165 is referenced, with U at about 95 % and k = 2.
- Certificate contents: results in length units, the standard's identity, room and standard temperature, position and mounting of the standard, probing system, settings such as temperature compensation.
- For proficiency of Cartesian tactile CMMs: three orientations (one of X or Y, Z, one space diagonal), at least three levels over the registered range, the largest at least 80 % of the upper limit, points varied between rounds.
- The policy URP33 (third edition, July 2026) covers participation for all accredited bodies [IAJapan URP33](../../sources/p/pt-ilc-participation-policy-urp33_iajapan_2026.md):
  - each body keeps a participation plan with a documented justification that it represents its scope;
  - minimum: once every four years per calibration-method or test-method class, or an alternative approach with records;
  - order of preference: an ISO/IEC 17043-accredited provider; other providers; a comparison to determine performance, including a bilateral one with a metrology institute or an accredited laboratory of equal or smaller CMC uncertainty; comparisons organised for other purposes;
  - results outside the body's own action criteria are reported with root-cause actions.

## China

- An accreditation study, funded by the national accreditation service, reports on industrial CT testing laboratories under CNAS-CL01:2018, the Chinese text of ISO/IEC 17025 [Ni et al. 2021](../../sources/i/industrial-ct-laboratory-accreditation-cnas_ni_2021.md):
  - more than 400 organisations held more than 600 industrial CT systems;
  - only 11 laboratories were accredited for CT, mostly to GJB 5312-2004 (9) and GB/T 29070-2012 (3), some to an ASTM practice, GJB 5311-2004 or HB 20118-2012;
  - the NDT application note had no CT-specific rules, and the accreditation field list had no CT sub-category.
- It compares inspection intervals across GJB 5312, GB/T 29070, an ASTM practice and ISO 15708-4, for example spatial and [density resolution](../../glossary/d.md#density-resolution) yearly or weekly.
- It covers personnel [qualification](../../glossary/q.md#qualification), equipment checks (see [Image quality and resolution verification](ct-image-quality-verification.md)), process control, a "black-box" combined uncertainty evaluation and assurance of validity.
- As stated, no ISO/IEC 17043-accredited proficiency-testing provider for industrial CT existed in China or abroad; external checks were bilateral or multilateral comparisons among systems of similar energy and performance.
- Its recommendations:
  - yearly calibration of [resolution](../../glossary/r.md#resolution) gauges and dimensional reference pieces;
  - checks of at least steel-equivalent thickness, best [spatial resolution](../../glossary/s.md#spatial-resolution), best density resolution, smallest detectable flaw and dimensional accuracy;
  - authorised signatories with radiography level III plus CT level II, or CT level III.
- The military standards are on [NDT standards for CT systems](ndt-ct-standards.md).

## Other countries

- No accreditation document specific to CT was found for Germany (DAkkS, DKD), the United Kingdom (UKAS), Spain (ENAC), Brazil (Inmetro), France or Russia; see [National CT standards and practice](national-ct-standards.md).
- The French accreditation guide for dimensional calibration, which is not specific to CT, is described on [National adoptions and guidance on uncertainty and conformity](../uncertainty-and-conformity/national-uncertainty-and-conformity-guidance.md).

## Gaps and open questions

- The policy document of the global accreditation body that succeeds ILAC P9 was not found.
- Whether CT laboratories without a scheme can rely on small comparisons.
- The full texts of ISO/IEC 17025, 17043 and 13528 were not read.

## See also

- [Proficiency testing and the scoring of comparisons](proficiency-testing-and-scoring.md) — scores, assigned values and small comparisons.
- [Reports of laboratories and inspection bodies](../report-formats/laboratory-and-inspection-body-reports.md) — what accredited reports contain.
- [Traceability and the calibration hierarchy](../uncertainty-and-conformity/traceability-and-calibration-hierarchy.md) — calibration chains and CMCs.

## Sources

- [EA 2021](../../sources/l/level-frequency-pt-participation_ea_2021.md) — EA-4/18 G:2021 Guidance on the level and frequency of proficiency testing participation
- [ILAC 2019b](../../sources/m/measurements-inspection-process-ilac-g27_ilac_2019.md) — ILAC-G27:07/2019 Guidance on measurements performed as part of an inspection process (2nd edition; 1st endorsed 2017)
- [ILAC 2024](../../sources/p/policy-proficiency-testing_ilac_2024.md) — ILAC-P9:01/2024 ILAC Policy for Proficiency Testing and/or Interlaboratory Comparisons other than Proficiency Testing
- [ISO/IEC 17020:2012](../../sources/i/iso-iec-17020_iso_2012.md) — ISO/IEC 17020:2012 — Conformity assessment — Requirements for the operation of various types of bodies performing inspection
- [ISO/IEC 17025:2017a](../../sources/i/iso-iec-17025-laboratory-competence_iso_2017.md) — ISO/IEC 17025:2017 — General requirements for the competence of testing and calibration laboratories
- [Ni et al. 2021](../../sources/i/industrial-ct-laboratory-accreditation-cnas_ni_2021.md) — 工业CT检测的实验室能力认可 [Laboratory accreditation of industrial computed tomography testing competence]
- [NITE IAJapan 2026a](../../sources/j/jcss-technical-guidance-cmm-jct20113_nite_2026.md) — JCSS技術的要求事項適用指針 登録に係る区分：長さ 校正手法の区分の呼称：形状測定器 計量器等の種類：座標測定機 (JCT20113-09), 9th edition, revised 2026-04-01
- [NITE IAJapan 2026b](../../sources/p/pt-ilc-participation-policy-urp33_iajapan_2026.md) — URP33-03 IAJapan 技能試験及び/又は技能試験以外の試験所間比較への参加に関する方針（第3版）[IAJapan policy on participation in proficiency testing and/or interlaboratory comparisons other than proficiency …

## Built from

- [areas/P0-07/digest.md](../../../areas/P0-07/digest.md) — L3 overview (accreditation and PT; snowball additions; language-sweep "not found" list); L2 topic "Accreditation, proficiency testing and interlaboratory comparisons"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-07; § 3.10

<!-- referenced-by:start -->
## Referenced by

- [Acceptance and reverification test documents for CT](ct-acceptance-test-documents.md)
- [Accreditation in the trust chain](../digital-quality-infrastructure/accreditation-in-the-trust-chain.md)
- [CT standards and performance verification](README.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: J](../../glossary/j.md)
- [History and status of CT standardisation](ct-standardisation-history-and-status.md)
- [National CT standards and practice](national-ct-standards.md)
- [National programmes for digital certificates](../digital-quality-infrastructure/national-digital-certificate-programmes.md)
- [NDT standards for CT systems](ndt-ct-standards.md)
- [Proficiency testing and the scoring of comparisons](proficiency-testing-and-scoring.md)
- [Trustworthy repositories and their certification](../reproducibility-and-archival/trustworthy-repositories.md)
<!-- referenced-by:end -->
