[Home](../../README.md) › [Topics](../README.md) › [Defects by material and process](README.md) › Taxonomy and acceptance layers

# Taxonomy and acceptance layers

Documents about [defects](../../glossary/d.md#defect) do two different jobs: a taxonomy names and classifies the kinds of defect a process produces, and an acceptance document sets how much of each a part may contain.
The research finds this split in every manufacturing process, sometimes inside one document and sometimes across several, and a CT result has to speak to both.

## In brief

- Every process in the research has a taxonomy layer and an acceptance layer; some documents hold both.
- Acceptance takes three recurring forms: [quality levels](../../glossary/q.md#quality-level) B, C and D by [imperfection](../../glossary/i.md#imperfection) size; graded reference images; per-feature tables that name an inspection method.
- Some taxonomies name defects by appearance and place; others by mechanism, cause, process stage or failure zone.
- Several schemes split defects by visibility: explicit or hidden, visual or morphological, surface only.
- Size words such as macro, meso and micro are often defined by what the eye or a microscope can see.
- Several sources state that acceptance thresholds are company know-how or are not published.

## Two layers

Taxonomy only:

- ISO 6520-1 and ISO 6520-2 classify geometric imperfections of fusion and pressure welds [ISO 6520-1:2007](../../sources/i/iso-6520-1-fusion-weld-imperfections_iso_2007.md) [ISO 6520-2:2013](../../sources/i/iso-6520-2-pressure-weld-imperfections_iso_2013.md).
- ISO/TR 16078 names and defines casting imperfections in cast iron and states no acceptance levels [ISO/TR 16078:2013](../../sources/i/iso-tr-16078-cast-iron-casting-imperfections_iso_2013.md).
- The German catalogue for laser powder-bed fusion of metals explicitly does not judge acceptability [VDI 3405 Blatt 2.8](../../sources/v/vdi-3405-2-8-pbf-lb-defect-catalogue_vdi_2022.md).
- The Japanese weld-imperfection standard is a definitions standard [JIS Z 3001-4:2013](../../sources/j/jis-z-3001-4-welding-imperfections_jsa_2013.md).
- Vocabularies for [surface imperfections](../../glossary/s.md#surface-imperfection), powder metallurgy and [thermal spraying](../../glossary/t.md#thermal-spraying) [ISO 8785:1998](../../sources/i/iso-8785-surface-imperfections_iso_1998.md) [ISO 3252:2023](../../sources/i/iso-3252-pm-vocabulary_iso_2023.md) [ISO 14917:2017](../../sources/i/iso-14917-thermal-spray-terminology_iso_2017.md).

Acceptance built on a separate taxonomy:

- ISO 5817, ISO 10042 and ISO 13919 set limits per imperfection from the ISO 6520-1 list [ISO 5817:2023](../../sources/i/iso-5817-weld-quality-levels_iso_2023.md) [ISO 10042:2018](../../sources/i/iso-10042-aluminium-weld-quality-levels_iso_2018.md) [ISO 13919-1 and -2](../../sources/i/iso-13919-beam-weld-quality-levels_iso_2019.md).
- ISO 17635 links those quality levels to [acceptance levels](../../glossary/r.md#registration-level) of NDT indications [ISO 17635:2025](../../sources/i/iso-17635-ndt-welds-general-rules_iso_2025.md).
  - It states that the NDT levels are not a direct interpretation of the quality levels; they relate to the overall quality of a batch.
- Chinese standards grade defects on radiographs of aluminium and titanium castings [GB/T casting defect-level standards](../../sources/g/gbt-casting-radiographic-visual-defect-levels_sac.md).

Both layers in one document:

- Brazed joints, welded thermoplastics, rolled steel surfaces and fastener surfaces [ISO 18279:2023](../../sources/i/iso-18279-brazed-joint-imperfections_iso_2023.md) [EN 16296:2021](../../sources/e/en-16296-thermoplastic-weld-imperfections_cen_2021.md) [EN 10163](../../sources/e/en-10163-hot-rolled-surface-discontinuities_cen_2004.md) [ISO 6157](../../sources/i/iso-6157-fastener-surface-discontinuities_iso_1988.md).
- Steel castings for piping, by graded photographs [MSS SP-55-2011](../../sources/m/mss-sp-55-steel-castings-visual-surface-irregularities_mss_2011.md).
- Printed boards: definitions in one clause, acceptance tables in another [ECSS-Q-ST-70-60C](../../sources/e/ecss-q-st-70-60c-pcb-qualification-procurement_ecss_2025.md).

## Three forms of acceptance

### Quality levels by imperfection size

- ISO 5817 sets levels B (most stringent), C and D, with limits given as actual dimensions of imperfections [ISO 5817:2023](../../sources/i/iso-5817-weld-quality-levels_iso_2023.md).
- The same pattern recurs for aluminium welds, beam welds, brazed joints and welded thermoplastics.
- Chinese standards apply it to laser-cladding repairs and laser-arc hybrid welds [GB/T 42401-2023](../../sources/g/gbt-42401-laser-cladding-imperfection-quality-levels_sac.md) [GB/T 33214-2016](../../sources/g/gbt-weld-imperfection-standards_sac.md).
- These levels describe production quality and good workmanship, not fitness for purpose; see [Defect criticality and fitness for purpose](defect-criticality-and-fitness-for-purpose.md).

### Graded reference images

- [Reference radiographs](../../glossary/r.md#reference-radiograph) for castings are published by ASTM in families by alloy, [wall thickness](../../glossary/w.md#wall-thickness) and energy; the research holds their designations and titles only [ASTM casting reference radiographs](../../sources/a/astm-casting-reference-radiograph-family_astm_2020.md).
- Steel-casting surfaces are judged against five photographs for each of twelve irregularity types [Triolo 2022](../../sources/c/casting-defects-classification-pumps_triolo_2022.md).
- Coating degradation is rated for quantity and size of defects against pictorial reference scales [ISO 4628 series](../../sources/i/iso-4628-coating-defect-designation_iso_2016.md).

### Per-feature tables with an inspection method

- Each acceptance table for printed boards gives a feature, a criterion, an inspection sample and a measurement method [ECSS-Q-ST-70-60C](../../sources/e/ecss-q-st-70-60c-pcb-qualification-procurement_ecss_2025.md).
- Space soldering has lists of visual and X-ray rejection criteria [ECSS-Q-ST-70-61C](../../sources/e/ecss-q-st-70-61c-high-reliability-assembly_ecss_2022.md).
- NASA workmanship standards give accept and reject conditions per application [NASA-STD-8739.1B](../../sources/n/nasa-std-87391b-polymeric-application-electronics_nasa_2016.md) [NASA-STD-8739.4A](../../sources/n/nasa-std-87394a-crimping-cables-harnesses_nasa_2016.md).

## How taxonomies classify

- By appearance and place:
  - the six main groups of ISO 6520-1: cracks, cavities, solid inclusions, [lack of fusion](../../glossary/l.md#lack-of-fusion) and penetration, shape and dimension, miscellaneous [Meißner 2011](../../sources/s/sichtpruefung-schweissverbindungen-bewertung_meissner_2011.md);
  - five groups in the Russian casting terminology standard [GOST 19200-80](../../sources/g/gost-19200-iron-steel-casting-defect-terms_gost_1980.md).
- By mechanism:
  - forging folds by the material flow that closes them [Wang et al. 2026](../../sources/a/al-forging-flow-line-defects-review_wang_2026.md);
  - burr cross-sections by how the material deformed or fractured [Hashimura & Dornfeld 1999](../../sources/b/burr-classification-face-milling_hashimura_1999.md);
  - [blow holes](../../glossary/b.md#blow-hole) against [shrinkage porosity](../../glossary/s.md#shrinkage-cavity) by the shape of the pore outline [Hangai et al. 2006](../../sources/p/pore-defects-die-casting-fractal_hangai_2006.md);
  - [central bursts](../../glossary/c.md#central-burst) as a bifurcation of plastic flow [Moritoki 1990](../../sources/c/central-bursting-drawing-extrusion_moritoki_1990.md);
  - voids inside or between extruded beads [Ashebir et al. 2024](../../sources/m/mex-frtp-multiscale-defects-detection_ashebir_2024.md).
- By cause:
  - English and German casting schemes put the defect name on top and cause groups beneath [Sika et al. 2020](../../sources/o/open-atlas-defects-cast-iron_sika_2020.md);
  - a German failure-analysis series separates faulty design, faulty processing and material choice from damage in service [VDI 3822 Blatt 2.1.2](../../sources/v/vdi-3822-2-1-2-thermoplastic-processing-damage_vdi_2024.md);
  - die-casting defects are cross-tabulated against four cause families [Chechukha & Sadokha 2024](../../sources/h/hpdc-casting-defects-prevention_chechukha_2024.md).
- By process stage:
  - injection moulding from melting to ejection [Kato 2024](../../sources/i/injection-molding-defects-introduction_kato_2024.md);
  - [powder injection moulding](../../glossary/p.md#powder-injection-moulding) from feedstock to [sintering](../../glossary/s.md#sintering) [González-Gutiérrez et al. 2012](../../sources/p/pim-metal-ceramic-parts_gonzalez-gutierrez_2012.md);
  - heavy steel parts from ingot through forging to heat treatment [Shimoda 1972](../../sources/d/defects-cast-forged-steel-products_shimoda_1972.md);
  - composites, where a cited taxonomy shows defects arising at every stage [Belnoue et al. 2018](../../sources/c/consolidation-defect-generation-thick-composites_belnoue_2018.md).
- By failure zone: adhesive layer, interface or adherend [Dachev et al. 2025](../../sources/a/adhesive-bonding-mechanisms-defects-review_dachev_2025.md).
- By cause and the observer's perception, with residual-stress deformations classed by their resulting shape [Günther 2023](../../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md).

## Visibility and size scales

- Explicit against [hidden defects](../../glossary/h.md#hidden-defect) in Russian and Czech casting practice [Chechukha & Sadokha 2023](../../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md) [Jakubec 2015](../../sources/s/steel-casting-defects-classification_jakubec_2015.md).
- Visually observable against morphological phenomena in injection-moulded parts [VDI 3822 Blatt 2.1.2](../../sources/v/vdi-3822-2-1-2-thermoplastic-processing-damage_vdi_2024.md).
- Surface irregularities only, with internal defects left to NDT [MSS SP-55-2011](../../sources/m/mss-sp-55-steel-castings-visual-surface-irregularities_mss_2011.md).
- Size words tied to detection:
  - macro-, meso- and micro-scale voids in composites: seen by naked eye, microscope, high magnification [Ashebir et al. 2024](../../sources/m/mex-frtp-multiscale-defects-detection_ashebir_2024.md);
  - [macro porosity](../../glossary/m.md#macro-porosity) in die casting defined by the limit of visual detectability [Blondheim & Monroe 2021](../../sources/m/macro-porosity-formation-hpdc_blondheim_2021.md);
  - macrovoids from 10 µm to several hundred micrometres, against smaller planar microvoids, in solder joints [IEC 61191-6:2010](../../sources/i/iec-61191-6-bga-lga-void-criteria_iec_2010.md);
  - macroscopic against mesoscopic defects in textile preforming [Allaoui et al. 2014](../../sources/d/defauts-mesoscopiques-mise-en-forme_allaoui_2014.md).

## Published thresholds are scarce

- Die-casting [porosity](../../glossary/p.md#porosity) standards of original equipment makers are reported to be confidential, so typical thresholds are not published [Blondheim & Monroe 2021](../../sources/m/macro-porosity-formation-hpdc_blondheim_2021.md).
- Acceptance values for battery-electrode defects are cell makers' know-how [Günther 2023](../../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md).
- Void-content limits for aerospace composites sit in non-public material and process specifications [ISO 7822 and EN 2564](../../sources/c/composite-void-content-test-standards_iso_1990.md).
- Special tests for die castings, such as radiography, are set on the drawing for each duty group [Chechukha & Sadokha 2023](../../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md).
- For laser powder-bed fusion, NDE methods and acceptance criteria may stay part-specific until an accepted defect catalogue with detection limits exists [MSFC-STD-3716](../../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md).

## Gaps and open questions

- No document was found that links a taxonomy to a CT-based acceptance layer outside light-alloy castings; see [Two-dimensional and volumetric acceptance](two-dimensional-and-volumetric-acceptance.md).
- Mechanism-based schemes rest on single studies; whether they are used in acceptance is not stated.
- Whether the ISO number-based and the Japanese definitions-based weld schemes lead to different acceptance is open; see [National defect schemes and crosswalks](national-defect-schemes-and-crosswalks.md).

## See also

- [Defect, imperfection, flaw and discontinuity](defect-imperfection-flaw-vocabulary.md) — the words for defect and imperfection.
- [Two-dimensional and volumetric acceptance](two-dimensional-and-volumetric-acceptance.md) — which acceptance limits are 2D and which are volumetric.
- [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md) — acceptance of defects measured by CT.

## Sources

- [Allaoui et al. 2014](../../sources/d/defauts-mesoscopiques-mise-en-forme_allaoui_2014.md) — Procédé de mise en forme : défauts mésoscopiques et propriétés induites sur le composite
- [Ashebir et al. 2024](../../sources/m/mex-frtp-multiscale-defects-detection_ashebir_2024.md) — Detecting Multi-Scale Defects in Material Extrusion Additive Manufacturing of Fiber-Reinforced Thermoplastic Composites: A Review of Challenges and Advanced …
- [ASTM casting reference radiographs (series)](../../sources/a/astm-casting-reference-radiograph-family_astm_2020.md) — ASTM reference-radiograph and digital-reference-image family for castings other than light-alloy die castings: E446-20(2026) steel castings up to 50.8 mm; E186-
- [Belnoue et al. 2018](../../sources/c/consolidation-defect-generation-thick-composites_belnoue_2018.md) — Consolidation-driven defect generation in thick composite parts
- [Blondheim & Monroe 2021](../../sources/m/macro-porosity-formation-hpdc_blondheim_2021.md) — Macro Porosity Formation: A Study in High Pressure Die Casting
- [Chechukha & Sadokha 2023](../../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md) — Defects in high-pressure die casting and measures to prevent gas defects
- [Chechukha & Sadokha 2024](../../sources/h/hpdc-casting-defects-prevention_chechukha_2024.md) — Defects in castings during high-pressure casting and measures to prevent their formation
- [Chinese casting defect level standards (series)](../../sources/g/gbt-casting-radiographic-visual-defect-levels_sac.md) — SAC. Series entry: GB/T 11346-2018 铝合金铸件射线照相检测 缺陷分级 (Radiographic testing for aluminium alloy castings — Defect levels; in force 2018-08-01); GB/T 46654-2025 钛合
- [Chinese weld imperfection standards (series)](../../sources/g/gbt-weld-imperfection-standards_sac.md) — SAC. Series entry (TC55 welding): GB/T 6417.1-2005 金属熔化焊接头缺欠分类及说明 and its successor GB/T 6417.1-2026 焊接及相关工艺 金属材料几何缺欠的分类 第1部分：熔化焊 (Welding and allied processes 
- [Dachev et al. 2025](../../sources/a/adhesive-bonding-mechanisms-defects-review_dachev_2025.md) — Towards Reliable Adhesive Bonding: A Comprehensive Review of Mechanisms, Defects, and Design Considerations
- [ECSS 2022](../../sources/e/ecss-q-st-70-61c-high-reliability-assembly_ecss_2022.md) — ECSS-Q-ST-70-61C Space product assurance — High reliability assembly for surface mount and through hole connections
- [ECSS-Q-ST-70-60C](../../sources/e/ecss-q-st-70-60c-pcb-qualification-procurement_ecss_2025.md) — ECSS-Q-ST-70-60C — . Space product assurance — Qualification and procurement of printed circuit boards. ESA Requirements and Standards Section for ECSS.
- [EN 10163-1/-2/-3:2004](../../sources/e/en-10163-hot-rolled-surface-discontinuities_cen_2004.md) — EN 10163-1/-2/-3:2004 — Delivery requirements for surface condition of hot-rolled steel plates, wide flats and sections — Part 1: General requirements
- [EN 16296:2021](../../sources/e/en-16296-thermoplastic-weld-imperfections_cen_2021.md) — EN 16296:2021 — Imperfections in thermoplastics welded joints — Quality levels
- [González-Gutiérrez et al. 2012](../../sources/p/pim-metal-ceramic-parts_gonzalez-gutierrez_2012.md) — Powder Injection Molding of Metal and Ceramic Parts
- [GOST 19200-80](../../sources/g/gost-19200-iron-steel-casting-defect-terms_gost_1980.md) — ГОСТ 19200-80 — Отливки из чугуна и стали. Термины и определения дефектов (Iron and steel castings — Terms and definitions of defects); interstate standard, in force …
- [Günther 2023](../../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md) — Untersuchungen zu Fehlern beim Kalandrieren von Lithium-Ionen-Elektroden (Investigations into defects occurring during the calendering of lithium-ion electrodes)
- [Hangai et al. 2006](../../sources/p/pore-defects-die-casting-fractal_hangai_2006.md) — Evaluation of Pore Defects in Die Casting Using Fractal Dimensions
- [Hashimura & Dornfeld 1999](../../sources/b/burr-classification-face-milling_hashimura_1999.md) — Proposal of a Burr Classification Method Based on the Formation Mechanisms in Face Milling
- [IEC 61191-6:2010](../../sources/i/iec-61191-6-bga-lga-void-criteria_iec_2010.md) — IEC 61191-6:2010 — Printed board assemblies — Part 6: Evaluation criteria for voids in soldered joints of BGA and LGA and measurement method
- [ISO 10042:2018](../../sources/i/iso-10042-aluminium-weld-quality-levels_iso_2018.md) — ISO 10042:2018 — Welding — Arc-welded joints in aluminium and its alloys — Quality levels for imperfections
- [ISO 13919-1:2019](../../sources/i/iso-13919-beam-weld-quality-levels_iso_2019.md) — ISO 13919-1:2019 — Electron and laser-beam welded joints — Requirements and recommendations on quality levels for imperfections — Part 1: Steel, nickel, titanium and …
- [ISO 14917:2017](../../sources/i/iso-14917-thermal-spray-terminology_iso_2017.md) — ISO 14917:2017 — Thermal spraying — Terminology, classification
- [ISO 17635:2025](../../sources/i/iso-17635-ndt-welds-general-rules_iso_2025.md) — ISO 17635:2025 — Non-destructive testing of welds — General rules for metallic materials
- [ISO 18279:2023](../../sources/i/iso-18279-brazed-joint-imperfections_iso_2023.md) — ISO 18279:2023 — Brazing — Imperfections in brazed joints
- [ISO 3252:2023](../../sources/i/iso-3252-pm-vocabulary_iso_2023.md) — ISO 3252:2023 — Powder metallurgy — Vocabulary
- [ISO 4628](../../sources/i/iso-4628-coating-defect-designation_iso_2016.md) — ISO 4628 — series, Paints and varnishes — Evaluation of degradation of coatings — Designation of quantity and size of defects, and of intensity of uniform changes in …
- [ISO 5817:2023](../../sources/i/iso-5817-weld-quality-levels_iso_2023.md) — ISO 5817:2023 — Welding — Fusion-welded joints in steel, nickel, titanium and their alloys (beam welding excluded) — Quality levels for imperfections
- [ISO 6157-1:1988](../../sources/i/iso-6157-fastener-surface-discontinuities_iso_1988.md) — ISO 6157-1:1988 — Fasteners — Surface discontinuities — Part 1: Bolts, screws and studs for general requirements; ISO 6157-2:1995 Part 2: Nuts; ISO 6157-3:1988 Part 3: …
- [ISO 6520-1:2007](../../sources/i/iso-6520-1-fusion-weld-imperfections_iso_2007.md) — ISO 6520-1:2007 — Welding and allied processes — Classification of geometric imperfections in metallic materials — Part 1: Fusion welding
- [ISO 6520-2:2013](../../sources/i/iso-6520-2-pressure-weld-imperfections_iso_2013.md) — ISO 6520-2:2013 — Welding and allied processes — Classification of geometric imperfections in metallic materials — Part 2: Welding with pressure
- [ISO 7822:1990](../../sources/c/composite-void-content-test-standards_iso_1990.md) — ISO 7822:1990 — Textile glass reinforced plastics — Determination of void content — Loss on ignition, mechanical disintegration and statistical counting methods
- [ISO 8785:1998](../../sources/i/iso-8785-surface-imperfections_iso_1998.md) — ISO 8785:1998 — Geometrical Product Specifications (GPS) — Surface imperfections — Terms, definitions and parameters
- [ISO/TR 16078:2013](../../sources/i/iso-tr-16078-cast-iron-casting-imperfections_iso_2013.md) — ISO/TR 16078:2013 — Cast irons — Classification and designation of casting imperfections
- [Jakubec 2015](../../sources/s/steel-casting-defects-classification_jakubec_2015.md) — Vady ocelových odlitků (Defects in steel castings)
- [JIS Z 3001-4:2013](../../sources/j/jis-z-3001-4-welding-imperfections_jsa_2013.md) — JIS Z 3001-4:2013 — 溶接用語－第4部：溶接不完全部 (Welding and allied processes — Vocabulary — Part 4: Imperfections in welding); drafted by JWES; revised 2013-07-22
- [Kato 2024](../../sources/i/injection-molding-defects-introduction_kato_2024.md) — プラスチック射出成形における成形不良／総論 (Molding Defects in Plastic Injection Molding / Introduction)
- [Meißner 2011](../../sources/s/sichtpruefung-schweissverbindungen-bewertung_meissner_2011.md) — Sichtprüfung von Schweißverbindungen und deren fachgerechte Bewertung (Visual testing of welded joints and their proper assessment). 2
- [Moritoki 1990](../../sources/c/central-bursting-drawing-extrusion_moritoki_1990.md) — Central bursting in drawing and extrusion under plane strain
- [MSFC-STD-3716](../../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md) — MSFC-STD-3716 — . Standard for Additively Manufactured Spaceflight Hardware by Laser Powder Bed Fusion in Metals. NASA Marshall Space Flight Center.
- [MSS SP-55-2011](../../sources/m/mss-sp-55-steel-castings-visual-surface-irregularities_mss_2011.md) — MSS SP-55-2011 — Quality Standard for Steel Castings for Valves, Flanges, Fittings, and Other Piping Components — Visual Method for Evaluation of Surface Irregularities
- [NASA-STD-8739.1B](../../sources/n/nasa-std-87391b-polymeric-application-electronics_nasa_2016.md) — NASA-STD-8739.1B — Change 2
- [NASA-STD-8739.4A](../../sources/n/nasa-std-87394a-crimping-cables-harnesses_nasa_2016.md) — NASA-STD-8739.4A — Change 4
- [SAC. GB/T 42401-2023](../../sources/g/gbt-42401-laser-cladding-imperfection-quality-levels_sac.md) — SAC. GB/T 42401-2023 — 激光熔覆修复 缺陷质量分级 (Laser cladding repairing — Quality levels for imperfections), published and in force 2023-03-17, CCS J39, current.
- [Shimoda 1972](../../sources/d/defects-cast-forged-steel-products_shimoda_1972.md) — 鋳鍛鋼製品の欠陥について (On defects in cast and forged steel products)
- [Sika et al. 2020](../../sources/o/open-atlas-defects-cast-iron_sika_2020.md) — Open Atlas of Defects as a Supporting Knowledge Base for Cast Iron Defects Analysis
- [Triolo 2022](../../sources/c/casting-defects-classification-pumps_triolo_2022.md) — Studio e classificazione dei difetti nei getti di fusione di un'azienda produttrice di pompe per il settore navale ed industriale (Study and classification of defects in …
- [VDI 3405 Blatt 2.8:2022-12](../../sources/v/vdi-3405-2-8-pbf-lb-defect-catalogue_vdi_2022.md) — VDI 3405 Blatt 2.8:2022-12 — Additive Fertigungsverfahren — Pulverbettbasiertes Schmelzen von Metall mittels Laserstrahl (PBF-LB/M) — Fehlerkatalog — Fehlerbilder beim …
- [VDI 3822 Blatt 2.1.2:2024-06](../../sources/v/vdi-3822-2-1-2-thermoplastic-processing-damage_vdi_2024.md) — VDI 3822 Blatt 2.1.2:2024-06 — Schadensanalyse — Schäden an thermoplastischen Kunststoffprodukten durch fehlerhafte Verarbeitung (Failure analysis — Defects of …
- [Wang et al. 2026](../../sources/a/al-forging-flow-line-defects-review_wang_2026.md) — Flow-Line Evolution, Defect Formation, and Structure–Property Relationships in Aluminum Alloy Forging: A Review

## Built from

- [areas/P0-10/digest.md](../../../areas/P0-10/digest.md) — L3 overview (cross-cutting observations; open questions); L2 topics "Taxonomy (classification) documents by process", "Acceptance criteria and quality classes" and the recurring patterns of the language sweep
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-10 (cross-cutting observations); § 3.6

<!-- referenced-by:start -->
## Referenced by

- [Defect type coverage](../../threads/defect-type-coverage.md)
- [Defect, imperfection, flaw and discontinuity](defect-imperfection-flaw-vocabulary.md)
- [Defects by material and process](README.md)
- [Welding and brazing imperfections](welding-and-brazing-imperfections.md)
<!-- referenced-by:end -->
