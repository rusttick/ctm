[Home](../../README.md) › [Topics](../README.md) › [Defects by material and process](README.md) › Defect, imperfection, flaw and discontinuity

# Defect, imperfection, flaw and discontinuity

The documents that describe what is wrong inside a part use several words for it: defect, imperfection, flaw, discontinuity and indication.
They do not mean the same thing in every standard or language, and the difference decides whether a CT finding is a neutral description or a reason to reject the part.

## In brief

- In the ISO weld classification, an [imperfection](../../glossary/i.md#imperfection) is any deviation and a [defect](../../glossary/d.md#defect) is an imperfection that is not acceptable.
- NDT terminology separates what the data show (an [indication](../../glossary/i.md#indication)) from what is in the part (an imperfection or [discontinuity](../../glossary/d.md#discontinuity)) and from what is rejectable (a defect).
- The NIST fractography guide prefers "[flaw](../../glossary/f.md#flaw)" to "defect", because almost every brittle material holds flaws that do not make it defective.
- Casting and moulding sources call any deviation from the documents a defect, then sort defects by consequence, visibility and whether they can be repaired.
- Chinese, German, Russian and Czech each have two or more words that follow these distinctions.
- A NASA standard sorts flaws by origin: naturally occurring, simulated fabricated and simulated induced.

## The ISO sense: imperfection and defect

- ISO 6520-1 is the basis for classifying and describing imperfections in fusion welds of metals [ISO 6520-1:2007](../../sources/i/iso-6520-1-fusion-weld-imperfections_iso_2007.md).
  - The weld acceptance standard ISO 5817 uses its designations and its numbering, some imperfections directly and others grouped [ISO 5817:2023](../../sources/i/iso-5817-weld-quality-levels_iso_2023.md).
- In the German edition of ISO 6520-1, "Fehler" (defect) means an unacceptable imperfection ("unzulässige Unregelmäßigkeit").
  - A German additive-manufacturing defect catalogue states this sense and departs from it on purpose: it uses "Fehler" without judging acceptability [VDI 3405 Blatt 2.8](../../sources/v/vdi-3405-2-8-pbf-lb-defect-catalogue_vdi_2022.md).
- The standard on hot-rolled steel surfaces splits discontinuities into imperfections and defects by their depth and the area they affect [EN 10163](../../sources/e/en-10163-hot-rolled-surface-discontinuities_cen_2004.md).
- Chinese welding standards that adopt ISO write 缺欠 for the ISO "imperfection", distinct from 缺陷 (defect) [GB/T weld imperfection standards](../../sources/g/gbt-weld-imperfection-standards_sac.md).
  - The withdrawn 1986 predecessor of GB/T 6417 used 缺陷.
- The Japanese welding vocabulary uses 溶接不完全部 (weld imperfection) [JIS Z 3001-4:2013](../../sources/j/jis-z-3001-4-welding-imperfections_jsa_2013.md).

## NDT terms: indication, discontinuity, defect

- EN 1330-2 defines the terms common to two or more NDT methods [EN 1330-2:1998](../../sources/e/en-1330-2-ndt-common-terms_cen_1998.md).
  - With ASTM E1316, Standard Terminology for Nondestructive Examinations, it is where [non-destructive testing](../../glossary/n.md#non-destructive-testing) fixes the difference between indication, imperfection or discontinuity, flaw and defect.
  - Neither definition text was visible; ASTM E1316 is recorded by designation and title only.
- As the record reads them, the three layers are:
  - indication: what is seen in the data;
  - imperfection or discontinuity: what is in the part;
  - defect: what is rejectable.
- The German NDT word for a discontinuity, Ungänze, appears beside "Fehlerbild" (defect pattern) in a battery-electrode thesis [Günther 2023](../../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md).
- NDT acceptance standards record indications above a [registration level](../../glossary/r.md#registration-level) and reject those above an [acceptance level](../../glossary/r.md#registration-level).
- NASA-STD-5009C distinguishes three kinds of flaw by origin [NASA-STD-5009C](../../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md):
  - naturally occurring flaws;
  - simulated fabricated flaws, such as spark-eroded notches, flat-bottom holes and flaws built into additive parts;
  - simulated induced flaws, such as fatigue cracks, [delaminations](../../glossary/d.md#delamination) and disbonds.
- The same standard defines the [reliably detectable flaw size](../../glossary/r.md#reliably-detectable-flaw-size) a90/95.

## Flaw in brittle materials

- The NIST guide to fractography of ceramics and glasses treats an origin as both a location and an object [Quinn 2026](../../sources/f/fractography-ceramics-glasses_quinn_2026.md).
  - It prefers "flaw" to "defect", since flaws exist in virtually all brittle materials and do not in themselves mean the material is defective.
  - It uses "[fracture origin](../../glossary/f.md#fracture-origin)" as the neutral term and defines the Griffith flaw.
- It classes flaws as volume-, surface- or edge-distributed.
  - A volume-distributed flaw can sit at the surface without becoming a surface-type flaw; the type, not the place, decides how strength scales with size.
- Its fourth edition names a flaw by a primary identity plus a descriptor, for example "pore – spherical bubble".

## Defect as any deviation

- A Czech thesis defines a casting defect as any deviation of dimensions, mass, appearance, structure, soundness, chemistry or properties from the applicable documents [Jakubec 2015](../../sources/s/steel-casting-defects-classification_jakubec_2015.md).
- A Belarusian die-casting paper calls any single nonconformity to the normative documents a defect [Chechukha & Sadokha 2023](../../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md).
- The battery thesis defines a defect pattern against the required quality characteristics of the product [Günther 2023](../../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md).
- A review of extruded fibre composites separates defects from "design features" [Ashebir et al. 2024](../../sources/m/mex-frtp-multiscale-defects-detection_ashebir_2024.md).
  - Design features are unavoidable structures that come from the geometry, such as tow distortion at sharp corners.
  - Its test: whether the flaw can be removed by changing process parameters.

## Classes by consequence, visibility and repair

- The die-casting paper classes defects three ways [Chechukha & Sadokha 2023](../../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md):
  - by consequence: [critical, major or minor](../../glossary/c.md#critical-defect);
  - by visibility: explicit or [hidden](../../glossary/h.md#hidden-defect), the latter needing special means to find;
  - by correctability: correctable or not.
- The Czech thesis divides casting defects into apparent and hidden, and into permissible, impermissible, repairable and removable by agreement [Jakubec 2015](../../sources/s/steel-casting-defects-classification_jakubec_2015.md).
- A Polish defect knowledge base for cast iron assigns acceptance classes C-I (reject) to C-III and cites a three-way disposition: accept, repair, reject [Sika et al. 2020](../../sources/o/open-atlas-defects-cast-iron_sika_2020.md).
- NASA's [material review board](../../glossary/m.md#material-review-board) disposes of a nonconforming item as return, rework, use-as-is or scrap [NASA-STD-5009C](../../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md).
- How these classes link to the use of the part is on [Defect criticality and fitness for purpose](defect-criticality-and-fitness-for-purpose.md).

## The words in other languages

The record collects these pairs; a full list by language is on the [topic hub](README.md).

| language | imperfection or discontinuity | defect |
|----------|-------------------------------|--------|
| German | Unregelmäßigkeit; Ungänze | Fehler |
| Chinese | 缺欠 | 缺陷 |
| Russian | несплошность | дефект |
| Polish | nieciągłość | wada |
| Czech, Slovak | porušení souvislosti; necelistvosti; nedokonalosti | vada; chyba |
| Japanese | 溶接不完全部 (welds) | 不良; 欠陥 |
| French | — | défaut |

- The Russian GOST terminology standards mark deprecated synonyms with "Ндп" [GOST 19200-80](../../sources/g/gost-19200-iron-steel-casting-defect-terms_gost_1980.md).
- Slovak catalogue titles pair "chyby zvarových spojov" (weld imperfections) with "stupne kvality" ([quality levels](../../glossary/q.md#quality-level)).

## Gaps and open questions

- The definition texts of EN 1330-2 and ASTM E1316 were not visible, so the record holds no wording for indication, discontinuity and flaw from them.
- ISO 25901, the welding vocabulary that ISO 5817 takes its terms from, is named but was not recorded as a source.
- Whether the Japanese terms for defect (不良, 欠陥) carry the ISO split between imperfection and defect is not stated by any source.

## See also

- [Taxonomy and acceptance layers](taxonomy-and-acceptance-layers.md) — how documents classify defects and how acceptance documents build on that.
- [National defect schemes and crosswalks](national-defect-schemes-and-crosswalks.md) — the national schemes behind the words in other languages.
- [CT vocabulary standards](../ct-standards-and-verification/ct-vocabulary-standards.md) — the CT vocabulary standards.
- [Metrology vocabulary and basic concepts](../uncertainty-and-conformity/metrology-vocabulary.md) — measurement terms, as distinct from defect terms.
- [Defects, voids and fill (stage O)](../../stages/O-defects-voids-fill.md) — finding and measuring defects in a CT volume.

## Sources

- [Ashebir et al. 2024](../../sources/m/mex-frtp-multiscale-defects-detection_ashebir_2024.md) — Detecting Multi-Scale Defects in Material Extrusion Additive Manufacturing of Fiber-Reinforced Thermoplastic Composites: A Review of Challenges and Advanced …
- [Chechukha & Sadokha 2023](../../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md) — Defects in high-pressure die casting and measures to prevent gas defects
- [Chinese weld imperfection standards (series)](../../sources/g/gbt-weld-imperfection-standards_sac.md) — SAC. Series entry (TC55 welding): GB/T 6417.1-2005 金属熔化焊接头缺欠分类及说明 and its successor GB/T 6417.1-2026 焊接及相关工艺 金属材料几何缺欠的分类 第1部分：熔化焊 (Welding and allied processes 
- [EN 10163-1/-2/-3:2004](../../sources/e/en-10163-hot-rolled-surface-discontinuities_cen_2004.md) — EN 10163-1/-2/-3:2004 — Delivery requirements for surface condition of hot-rolled steel plates, wide flats and sections — Part 1: General requirements
- [EN 1330-2:1998](../../sources/e/en-1330-2-ndt-common-terms_cen_1998.md) — EN 1330-2:1998 — Non-destructive testing — Terminology — Part 2: Terms common to the non-destructive testing methods
- [GOST 19200-80](../../sources/g/gost-19200-iron-steel-casting-defect-terms_gost_1980.md) — ГОСТ 19200-80 — Отливки из чугуна и стали. Термины и определения дефектов (Iron and steel castings — Terms and definitions of defects); interstate standard, in force …
- [Günther 2023](../../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md) — Untersuchungen zu Fehlern beim Kalandrieren von Lithium-Ionen-Elektroden (Investigations into defects occurring during the calendering of lithium-ion electrodes)
- [ISO 5817:2023](../../sources/i/iso-5817-weld-quality-levels_iso_2023.md) — ISO 5817:2023 — Welding — Fusion-welded joints in steel, nickel, titanium and their alloys (beam welding excluded) — Quality levels for imperfections
- [ISO 6520-1:2007](../../sources/i/iso-6520-1-fusion-weld-imperfections_iso_2007.md) — ISO 6520-1:2007 — Welding and allied processes — Classification of geometric imperfections in metallic materials — Part 1: Fusion welding
- [Jakubec 2015](../../sources/s/steel-casting-defects-classification_jakubec_2015.md) — Vady ocelových odlitků (Defects in steel castings)
- [JIS Z 3001-4:2013](../../sources/j/jis-z-3001-4-welding-imperfections_jsa_2013.md) — JIS Z 3001-4:2013 — 溶接用語－第4部：溶接不完全部 (Welding and allied processes — Vocabulary — Part 4: Imperfections in welding); drafted by JWES; revised 2013-07-22
- [NASA 2023](../../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md) — NASA-STD-5009C Nondestructive Evaluation Requirements for Fracture Critical Metallic Components
- [Quinn 2026](../../sources/f/fractography-ceramics-glasses_quinn_2026.md) — NIST Recommended Practice Guide: Fractography of Ceramics and Glasses, 4th edition
- [Sika et al. 2020](../../sources/o/open-atlas-defects-cast-iron_sika_2020.md) — Open Atlas of Defects as a Supporting Knowledge Base for Cast Iron Defects Analysis
- [VDI 3405 Blatt 2.8:2022-12](../../sources/v/vdi-3405-2-8-pbf-lb-defect-catalogue_vdi_2022.md) — VDI 3405 Blatt 2.8:2022-12 — Additive Fertigungsverfahren — Pulverbettbasiertes Schmelzen von Metall mittels Laserstrahl (PBF-LB/M) — Fehlerkatalog — Fehlerbilder beim …

## Built from

- [areas/P0-10/digest.md](../../../areas/P0-10/digest.md) — L3 overview (cross-cutting observations); Terminology section; L2 topic "Taxonomy (classification) documents by process" (terminology entries)
- [overviews/P0.md](../../../overviews/P0.md) — § 6.2 entry "Defect / imperfection / flaw / discontinuity"; § 3.10

<!-- referenced-by:start -->
## Referenced by

- [Defect criticality and fitness for purpose](defect-criticality-and-fitness-for-purpose.md)
- [Defect type coverage](../../threads/defect-type-coverage.md)
- [Defects by material and process](README.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: H](../../glossary/h.md)
- [Glossary: I](../../glossary/i.md)
- [National defect schemes and crosswalks](national-defect-schemes-and-crosswalks.md)
- [Taxonomy and acceptance layers](taxonomy-and-acceptance-layers.md)
<!-- referenced-by:end -->
