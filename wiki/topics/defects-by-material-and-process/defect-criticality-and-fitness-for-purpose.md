[Home](../../README.md) › [Topics](../README.md) › [Defects by material and process](README.md) › Defect criticality and fitness for purpose

# Defect criticality and fitness for purpose

Whether a [defect](../../glossary/d.md#defect) matters depends on what it does to the part in service, yet most acceptance documents judge how well the part was made instead.
This page describes how the sources separate the two, and the classes, duty groups and [fracture mechanics](../../glossary/f.md#fracture-mechanics) rules that tie a defect to its consequence.

## In brief

- The ISO weld [quality levels](../../glossary/q.md#quality-level) and their counterpart for welded plastics state that they describe production quality, not fitness for purpose.
- ISO 5817 adds criteria for welds loaded in [fatigue](../../glossary/f.md#fatigue) in an annex.
- NASA ties acceptance to fracture mechanics: an assumed initial flaw must be one that inspection finds reliably.
- NASA's additive-manufacturing standard calls a defect [detrimental](../../glossary/d.md#detrimental-defect) when it shows poor process control, even with no measurable effect on properties.
- Casting sources grade parts by duty and defects by consequence: [critical, major, minor](../../glossary/c.md#critical-defect).
- Solder-void criteria of one IEC standard are stated on a scale of thermal-cycle life.
- Sources on adhesive bonds and additive parts state that no agreed framework for critical defect size exists.

## Production quality, not fitness for purpose

- ISO 5817 states that its quality levels refer to production and good workmanship [ISO 5817:2023](../../sources/i/iso-5817-weld-quality-levels_iso_2023.md).
  - Annex B gives additional criteria for welds in steel loaded in fatigue.
- The same statement is in the standards for aluminium welds, beam welds and welded thermoplastics [ISO 10042:2018](../../sources/i/iso-10042-aluminium-weld-quality-levels_iso_2018.md) [ISO 13919-1 and -2](../../sources/i/iso-13919-beam-weld-quality-levels_iso_2019.md) [EN 16296:2021](../../sources/e/en-16296-thermoplastic-weld-imperfections_cen_2021.md).
  - For welded thermoplastics the level is fixed by the application standard or by the parties before production.
- NDT acceptance levels for welds relate to the overall quality of a batch [ISO 17635:2025](../../sources/i/iso-17635-ndt-welds-general-rules_iso_2025.md).
- An IEC standard [expresses](../../glossary/e.md#express) void criteria for grid-array solder joints on the scale of thermal-cycle life [IEC 61191-6:2010](../../sources/i/iec-61191-6-bga-lga-void-criteria_iec_2010.md).
  - Its annex tables give fatigue-life reduction by voids; the values were not visible.

## The fracture-mechanics framing

- NASA-STD-5009C sets minimum NDE for fracture-critical metal parts around crack-like flaws rather than a defect catalogue [NASA-STD-5009C](../../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md).
  - "Standard NDE" methods have tabulated [reliably detectable crack sizes](../../glossary/r.md#reliably-detectable-flaw-size), which damage-tolerance analysis assumes as initial flaws.
  - "Special NDE" must demonstrate its detectable size by a [probability of detection](../../glossary/p.md#probability-of-detection) study; CT, digital and [computed radiography](../../glossary/c.md#computed-radiography) need one.
  - The standard sizes come from 1970s Space Shuttle studies on etched fatigue cracks in flat 2219-T87 aluminium panels.
  - They are stated not to fit thick sections, threads, weldments and similar cases.
- NASA-STD-6030 applies this to additive parts [NASA-STD-6030](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md):
  - Class A parts need quantitative NDE of the full surface and volume, treated as Special NDE, because additive defects differ from the flaw types of NASA-STD-5009;
  - the minimum detectable sizes of NASA-STD-5009 are a guide only and must be demonstrated before use as acceptance criteria;
  - Class B parts need process-control NDE without a quantitative POD study;
  - Class A indications of cracks, crack-like or volumetric defects go to senior review.
- Its predecessor for laser powder-bed fusion does not accept crack-like indications in Class A parts without fracture-mechanics treatment [MSFC-STD-3716](../../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md).
  - It doubts that NASA-STD-5009 flaw sizes apply to this process and names a demonstration part for the [critical initial flaw size](../../glossary/c.md#critical-initial-flaw-size).
- A 2014 NASA survey expects critical flaw sizes from fracture analysis, and prefers validating NDE at a stated POD and confidence to defining a critical crack for additive parts [Waller et al. 2014](../../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md).
  - It states that [porosity](../../glossary/p.md#porosity) and [lack of fusion](../../glossary/l.md#lack-of-fusion) spread through additive parts break the single "rogue flaw" assumption of conventional NDE sizing.
- Fitness-for-service procedures and fatigue models in CT terms are on [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md).

## Detrimental defects and process control

- NASA-STD-6030 requires as-built material to be shown free of detrimental defects in cross-sections [NASA-STD-6030](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md).
  - A defect may be detrimental because it shows poor process control, even when its effect on properties cannot be measured.
  - Randomly dispersed porosity below 0.25 % is not necessarily rejectable.
- The examples it lists are on [Additive manufacturing defects](additive-manufacturing-defects.md).

## Classes by consequence and by duty

- A Belarusian die-casting paper classes defects as critical, major or minor by consequence [Chechukha & Sadokha 2023](../../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md).
- It takes three [casting groups](../../glossary/c.md#casting-duty-group) from a Belarusian standard for aluminium castings:
  - 1Г, non-critical;
  - 2Г, critical under static load;
  - 3Г, especially critical under cyclic load.
- Each group has its own inspection set: visual, chemistry, dimensions, mechanical properties, and special tests on the drawing such as macrostructure, leak tightness or radiography.
- A Czech thesis sorts casting defects into permissible, impermissible, repairable and removable by agreement [Jakubec 2015](../../sources/s/steel-casting-defects-classification_jakubec_2015.md).
- A Polish defect knowledge base for cast iron assigns acceptance classes C-I (reject) to C-III [Sika et al. 2020](../../sources/o/open-atlas-defects-cast-iron_sika_2020.md).
- NASA's [material review board](../../glossary/m.md#material-review-board) disposes of a part as return, rework, use-as-is or scrap [NASA-STD-5009C](../../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md).
- How [critical characteristics](../../glossary/c.md#critical-characteristic) are chosen in [first article](../../glossary/f.md#first-article) practice is on [First article equivalents across sectors](../first-article-inspection/fai-sector-equivalents.md).

## Evidence on the effect of defects

- [Fibre-path defects](../../glossary/f.md#fibre-path-defect) only a few millimetres in size can sharply reduce laminate properties [Belnoue et al. 2018](../../sources/c/consolidation-defect-generation-thick-composites_belnoue_2018.md).
- Gaps and overlaps from [automated fibre placement](../../glossary/a.md#automated-fibre-placement) were tested in four-point bending to measure strength loss for acceptance decisions [Méchin & Clarke 2019](../../sources/d/defauts-placement-robot-composites_mechin_2019.md).
  - The authors state that mass production needs the distribution of defect effects and their probability of occurrence to set margins.
- Flow-line shape in forged aluminium bears on anisotropy, notch sensitivity, corrosion and fatigue [Wang et al. 2026](../../sources/a/al-forging-flow-line-defects-review_wang_2026.md).
- Tensile strength of aluminium die castings is said to fall as the area fraction of [fractured chill layer](../../glossary/f.md#fractured-chill-layer) rises [Takemura & Matsumuro 2011](../../sources/d/die-casting-defect-cases_takemura_2011.md).
- In brittle materials the flaw type decides whether strength scales with area or with volume [Quinn 2026](../../sources/f/fractography-ceramics-glasses_quinn_2026.md).
- [Macro porosity](../../glossary/m.md#macro-porosity) in die casting appears at random within a controlled process and should be treated statistically, according to one abstract [Blondheim & Monroe 2021](../../sources/m/macro-porosity-formation-hpdc_blondheim_2021.md).
- For adhesive bonds there is no agreed framework for defect interaction or critical defect size [Dachev et al. 2025](../../sources/a/adhesive-bonding-mechanisms-defects-review_dachev_2025.md).

## Gaps and open questions

- No open source bridges workmanship quality levels and fitness-for-purpose criteria for CT data.
- The flaw-size tables of NASA-STD-5009C rest on one flaw type; equivalents for pores, inclusions or lack of fusion were not found.
- Critical sizes for [kissing bonds](../../glossary/k.md#kissing-bond) and for battery-electrode defects are stated to be unknown.

## See also

- [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md) — fatigue models, extreme values and acceptance of CT-measured defects.
- [Probability of detection](../../stages/probability-of-detection.md) — the detectability that NASA's rules depend on.
- [Decision rules and the risk of wrong decisions](../uncertainty-and-conformity/decision-rules-and-conformity-risk.md) — how a measured value turns into a pass or fail.
- [Defect, imperfection, flaw and discontinuity](defect-imperfection-flaw-vocabulary.md) — defect classes by consequence and visibility.

## Sources

- [Belnoue et al. 2018](../../sources/c/consolidation-defect-generation-thick-composites_belnoue_2018.md) — Consolidation-driven defect generation in thick composite parts
- [Blondheim & Monroe 2021](../../sources/m/macro-porosity-formation-hpdc_blondheim_2021.md) — Macro Porosity Formation: A Study in High Pressure Die Casting
- [Chechukha & Sadokha 2023](../../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md) — Defects in high-pressure die casting and measures to prevent gas defects
- [Dachev et al. 2025](../../sources/a/adhesive-bonding-mechanisms-defects-review_dachev_2025.md) — Towards Reliable Adhesive Bonding: A Comprehensive Review of Mechanisms, Defects, and Design Considerations
- [EN 16296:2021](../../sources/e/en-16296-thermoplastic-weld-imperfections_cen_2021.md) — EN 16296:2021 — Imperfections in thermoplastics welded joints — Quality levels
- [IEC 61191-6:2010](../../sources/i/iec-61191-6-bga-lga-void-criteria_iec_2010.md) — IEC 61191-6:2010 — Printed board assemblies — Part 6: Evaluation criteria for voids in soldered joints of BGA and LGA and measurement method
- [ISO 10042:2018](../../sources/i/iso-10042-aluminium-weld-quality-levels_iso_2018.md) — ISO 10042:2018 — Welding — Arc-welded joints in aluminium and its alloys — Quality levels for imperfections
- [ISO 13919-1:2019](../../sources/i/iso-13919-beam-weld-quality-levels_iso_2019.md) — ISO 13919-1:2019 — Electron and laser-beam welded joints — Requirements and recommendations on quality levels for imperfections — Part 1: Steel, nickel, titanium and …
- [ISO 17635:2025](../../sources/i/iso-17635-ndt-welds-general-rules_iso_2025.md) — ISO 17635:2025 — Non-destructive testing of welds — General rules for metallic materials
- [ISO 5817:2023](../../sources/i/iso-5817-weld-quality-levels_iso_2023.md) — ISO 5817:2023 — Welding — Fusion-welded joints in steel, nickel, titanium and their alloys (beam welding excluded) — Quality levels for imperfections
- [Jakubec 2015](../../sources/s/steel-casting-defects-classification_jakubec_2015.md) — Vady ocelových odlitků (Defects in steel castings)
- [MSFC-STD-3716](../../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md) — MSFC-STD-3716 — . Standard for Additively Manufactured Spaceflight Hardware by Laser Powder Bed Fusion in Metals. NASA Marshall Space Flight Center.
- [Méchin & Clarke 2019](../../sources/d/defauts-placement-robot-composites_mechin_2019.md) — Caractérisation de l'incidence des défauts de manufacturing robot sur la résistance des composites Carbone-Epoxy haute performance dans l'aéronautique
- [NASA 2021b](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md) — NASA-STD-6030 Additive Manufacturing Requirements for Spaceflight Systems
- [NASA 2023](../../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md) — NASA-STD-5009C Nondestructive Evaluation Requirements for Fracture Critical Metallic Components
- [Quinn 2026](../../sources/f/fractography-ceramics-glasses_quinn_2026.md) — NIST Recommended Practice Guide: Fractography of Ceramics and Glasses, 4th edition
- [Sika et al. 2020](../../sources/o/open-atlas-defects-cast-iron_sika_2020.md) — Open Atlas of Defects as a Supporting Knowledge Base for Cast Iron Defects Analysis
- [Takemura & Matsumuro 2011](../../sources/d/die-casting-defect-cases_takemura_2011.md) — ダイカストの不良事例 (Defect cases in die castings)
- [Waller et al. 2014](../../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md) — Nondestructive Evaluation of Additive Manufacturing: State-of-the-Discipline Report
- [Wang et al. 2026](../../sources/a/al-forging-flow-line-defects-review_wang_2026.md) — Flow-Line Evolution, Defect Formation, and Structure–Property Relationships in Aluminum Alloy Forging: A Review

## Built from

- [areas/P0-10/digest.md](../../../areas/P0-10/digest.md) — L2 topic "Acceptance criteria and quality classes" (fracture-mechanics acceptance; disposition classes); leads for proposed P0-13
- [overviews/P0.md](../../../overviews/P0.md) — § 3.6; § 4 block T06 and disposition of merged proposal P0-13
- [AREAS.md](../../../AREAS.md) — scope note of proposed area P0-13

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing defects](additive-manufacturing-defects.md)
- [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md)
- [Defect type coverage](../../threads/defect-type-coverage.md)
- [Defect, imperfection, flaw and discontinuity](defect-imperfection-flaw-vocabulary.md)
- [Defects by material and process](README.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: M](../../glossary/m.md)
- [Probability of detection](../../stages/probability-of-detection.md)
- [Taxonomy and acceptance layers](taxonomy-and-acceptance-layers.md)
- [Welding and brazing imperfections](welding-and-brazing-imperfections.md)
<!-- referenced-by:end -->
