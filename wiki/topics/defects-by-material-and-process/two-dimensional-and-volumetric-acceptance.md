[Home](../../README.md) › [Topics](../README.md) › [Defects by material and process](README.md) › Two-dimensional and volumetric acceptance

# Two-dimensional and volumetric acceptance

CT measures [defects](../../glossary/d.md#defect) in three dimensions, but almost every [acceptance limit](../../glossary/a.md#acceptance-limit) the research found is written for a cut section, a projected radiograph or the naked eye.
This page lists which criteria are 2D or visual, the few that are volumetric, and the defect quantities the sources name that a CT pipeline would have to deliver.

## In brief

- Most limits are lengths or areas: [porosity](../../glossary/p.md#porosity) as a percentage of projected area in welds, void percentage of a solder joint's area, depth and area on rolled surfaces, features on [microsections](../../glossary/s.md#serial-sectioning).
- Volumetric criteria found: a German CT porosity guideline for light-alloy castings, NASA examples for additive parts, ISO tolerances for [bubbles](../../glossary/b.md#bubble) and [inclusions](../../glossary/i.md#inclusion) in optical glass, and bubble diameters in potting.
- The ISO weld [quality levels](../../glossary/q.md#quality-level) apply directly to visual testing; their link to radiography goes through a separate standard.
- The space standard for printed boards judges internal features only on microsections and has no X-ray method.
- The quantities named by the sources are porosity fraction, pore size and shape, density distribution, planar defects, geometric defects and inclusions.
- How a 2D limit translates into a volumetric one is open in every process.

## Where limits are 2D or visual

- Welds:
  - ISO 5817 gives limits as actual dimensions and is directly applicable to visual testing; its Annex A shows how to determine percentage porosity [ISO 5817:2023](../../sources/i/iso-5817-weld-quality-levels_iso_2023.md).
  - Translating its limits into NDT criteria is called difficult and is handled through ISO 17635 [ISO 17635:2025](../../sources/i/iso-17635-ndt-welds-general-rules_iso_2025.md).
  - Beam-weld levels for aluminium apply to visual examination and give no NDT sizing method [ISO 13919-2](../../sources/i/iso-13919-beam-weld-quality-levels_iso_2019.md).
  - ISO 10675 accepts radiographic indications, which are projected sizes, from film or digital radiography [ISO 10675-1 and -2](../../sources/i/iso-10675-rt-weld-acceptance-levels_iso_2021.md) [ISO 17636-2:2022](../../sources/i/iso-17636-2-digital-radiography-welds_iso_2022.md).
- Castings:
  - two German guidelines evaluate porosity on sections and micrographs [BDG P 201 and P 202](../../sources/b/bdg-vdg-p201-p202-p203-casting-porosity_bdg_2010.md); see [area porosity](../../glossary/a.md#area-porosity);
  - radiographic defect grading and graded photographs are 2D by nature; see [Casting defects](casting-defects.md).
- Die casting: a porosity guidebook gives four porosity levels for exposed machined surfaces, Level 1 at most 0.4 mm, according to a search snippet of one paper [Blondheim & Monroe 2021](../../sources/m/macro-porosity-formation-hpdc_blondheim_2021.md).
- Solder joints [ECSS-Q-ST-70-61C](../../sources/e/ecss-q-st-70-61c-high-reliability-assembly_ecss_2022.md):
  - rejection when cumulative voids exceed 25 % of the joint area;
  - or when a single void crosses the terminal's length or width and exceeds 10 % of the total area;
  - the void amount may be estimated by hand from the X-ray image.
- Ball and land grid arrays: void criteria with an X-ray measurement method; whether they use area per cent or diameter was not visible [IEC 61191-6:2010](../../sources/i/iec-61191-6-bga-lga-void-criteria_iec_2010.md).
- Printed boards are judged by microsection at 200× or more and by visual inspection; the text holds no "X-ray" or "radiograph" [ECSS-Q-ST-70-60C](../../sources/e/ecss-q-st-70-60c-pcb-qualification-procurement_ecss_2025.md).
  - Example: resin voids up to 80 µm are acceptable if the remaining insulation meets the board's definition dossier.
- Rolled steel surfaces: permitted depth and affected area [EN 10163](../../sources/e/en-10163-hot-rolled-surface-discontinuities_cen_2004.md).
- Glass: visual faults in float glass and in the vision area of laminated glass; [surface imperfections](../../glossary/s.md#surface-imperfection) of optics by affected area or by visibility [EN 572-2:2012](../../sources/e/en-572-2-float-glass-defects_cen_2012.md) [ISO 12543-6:2021](../../sources/i/iso-12543-6-laminated-glass-appearance_iso_2021.md) [ISO 10110-7](../../sources/i/iso-10110-7-18-optical-imperfections_iso_2017.md).
- Wiring and harnesses: visual inspection and pull tests [NASA-STD-8739.4A](../../sources/n/nasa-std-87394a-crimping-cables-harnesses_nasa_2016.md).

## Volumetric criteria found

- Light-alloy castings: BDG P 203 defines CT porosity in [reference volumes](../../glossary/r.md#reference-volume) and a [porosity key](../../glossary/p.md#porosity-key) for drawings [BDG P 203](../../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md).
  - It states that area porosity and volume porosity are in general not comparable.
  - Its quantities are on [Pore and void measures](../../stages/pore-and-void-measures.md); its acceptance use is on [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md).
- Additive parts: NASA-STD-6030 names, as examples for laser powder-bed fusion, porosity above 0.25 % by volume and single pores above 100 µm [NASA-STD-6030](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md).
  - They are commentary examples, not universal limits.
  - The requirement they illustrate is checked on cross-sections, at 50× or more over at least 6 cm².
- Optical glass: ISO 10110-18 sets tolerances for four categories of bulk [imperfection](../../glossary/i.md#imperfection): stress birefringence, bubbles and inclusions, homogeneity, and [striae](../../glossary/s.md#striae) [ISO 10110-18](../../sources/i/iso-10110-7-18-optical-imperfections_iso_2017.md).
- Potting of electronics: bubbles or pinholes under 0.635 mm diameter; for high voltage none above 0.0254 mm [NASA-STD-8739.1B](../../sources/n/nasa-std-87391b-polymeric-application-electronics_nasa_2016.md).
  - Inspection is mostly visual with magnification.
- A Chinese national CT test method for porosity of metal additive parts exists; its content was not visible [GB/T 44524-2024](../../sources/g/gbt-44524-am-metal-porosity-ct_sac.md).
- Composites: void content is a [volume fraction](../../glossary/v.md#volume-fraction) by definition, measured destructively [ISO 7822 and EN 2564](../../sources/c/composite-void-content-test-standards_iso_1990.md).

## Quantities the sources name

- Porosity fraction: projected area per cent in welds and castings, volume per cent in additive parts, void content by volume in composites.
- Size of single pores, and pore type or shape:
  - five pore types in additively made alumina [Quinn 2026](../../sources/f/fractography-ceramics-glasses_quinn_2026.md);
  - outline fractal dimension of about 1.05–1.09 for [blow holes](../../glossary/b.md#blow-hole) and 1.15–1.17 for shrinkage porosity, on 2D sections of die castings [Hangai et al. 2006](../../sources/p/pore-defects-die-casting-fractal_hangai_2006.md).
- Density distribution and gradients:
  - in pressed powder compacts, where CT values correlated with density [Ohashi & Arakawa 1995](../../sources/d/density-distribution-powder-compacts-xct_ohashi_1995.md);
  - during [debinding](../../glossary/d.md#debinding) of moulded ceramic compacts [Arakawa & Ohashi 1997](../../sources/d/debinding-powder-compacts-xct_arakawa_1997.md);
  - as [local thickness](../../glossary/l.md#local-thickness) and density variation in battery electrodes [Günther 2023](../../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md).
- Planar defects: [cracks](../../glossary/c.md#crack), [lack of fusion](../../glossary/l.md#lack-of-fusion), [laps](../../glossary/l.md#lap), [cold shuts](../../glossary/c.md#cold-shut), [delaminations](../../glossary/d.md#delamination).
  - CT is poor at cracks lying unfavourably to the beam [Waller et al. 2014](../../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md).
  - Planar defects along the build plane of laser powder-bed fusion have little contained volume and height [MSFC-STD-3716](../../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md).
  - Dense ceramic column grid arrays limit penetration and [resolution](../../glossary/r.md#resolution) [Ghaffarian 2012](../../sources/0-9/3d-xray-ct-bga-cga-workmanship-defects_ghaffarian_2012.md).
- Geometric defects: [wrinkles and waviness](../../glossary/f.md#fibre-path-defect), gaps and overlaps in fibre placement, [warpage](../../glossary/w.md#warpage), six [springback](../../glossary/s.md#springback) modes of a stamped rail [Jung et al. 2013](../../sources/s/s-rail-springback-mode-classification_jung_2013.md).
- Inclusions and foreign matter: high-density inclusions in [electron-beam-melted](../../glossary/e.md#electron-beam-melting) titanium, sand and slag in castings, [foreign object debris](../../glossary/f.md#foreign-object-debris) under coatings.

## CT-specific items in the record

- NASA-STD-5009C requires a [probability of detection](../../glossary/p.md#probability-of-detection) study before CT is used on fracture-critical metal parts [NASA-STD-5009C](../../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md).
- Internal voids in thick polyacetal mouldings were measured by CT at 90 µm and 25 µm voxels [Hamano et al. 2023](../../sources/v/void-generation-injection-molded-pom_hamano_2023.md).
- In a uniform aluminium sample, the [scatter](../../glossary/s.md#scatter) of CT values corresponded to about 2.5 % of mean density [Ohashi & Arakawa 1995](../../sources/d/density-distribution-powder-compacts-xct_ohashi_1995.md).
- A CT map shows the spatial distribution of porosity in a fibre-reinforced aluminium casting [Gawdzińska et al. 2018](../../sources/m/mmc-casting-quality-material-factors_gawdzinska_2018.md).
- CT may confirm internal dimensions of additive parts [MSFC-STD-3716](../../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md).
- ASTM E1814-25, Standard Practice for Computed Tomographic (CT) Examination of Castings, is recorded by designation and title only [ASTM E1814-25](../../sources/a/astm-e1814-ct-castings_astm_2025.md).

## Gaps and open questions

- No CT-based acceptance standard for welds was found; a CT evaluation would have to relate volumetric measures to projected criteria.
- Whether the grades of ISO 10110-18 map to a quantity CT can measure.
- Whether IEC 61191-6 limits voids by area per cent or by diameter.
- How the quality classes for forgings and the depth limits for rolled surfaces relate to volumetric indications [EN 10228](../../sources/e/en-10228-steel-forgings-ndt_cen_2016.md).
- No 3D counterpart of graded [reference radiographs](../../glossary/r.md#reference-radiograph) was found.

## See also

- [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md) — 2D and volumetric acceptance in CT terms.
- [Pore and void measures](../../stages/pore-and-void-measures.md) — how pore quantities are defined on CT data.
- [Probability of detection](../../stages/probability-of-detection.md) — how reliably a flaw of a given size is found.
- [Penetration limits and voltage selection](../xray-physics-and-material-limits/penetration-limits-and-voltage-selection.md) — whether a part can be penetrated at all.
- [NDT standards for CT systems](../ct-standards-and-verification/ndt-ct-standards.md) — the NDT standards for CT systems.

## Sources

- [Arakawa & Ohashi 1997](../../sources/d/debinding-powder-compacts-xct_arakawa_1997.md) — X線CTスキャナによる粉末成形体脱バインダ挙動評価 (Characterization of Debinding Behavior for Powder Compacts using an X-ray CT Scanner)
- [ASTM E1814-25](../../sources/a/astm-e1814-ct-castings_astm_2025.md) — ASTM E1814-25 — Standard Practice for Computed Tomographic (CT) Examination of Castings
- [BDG P 201, P 202, P 203](../../sources/b/bdg-vdg-p201-p202-p203-casting-porosity_bdg_2010.md) — BDG-Richtlinie P 202:2010-09 / VDG-Merkblatt P 202 Volumendefizite von Gussstücken aus Aluminium-, Magnesium- und Zinkgusslegierungen (English: Volume deficits 
- [BDG P 203](../../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) — BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deut
- [Blondheim & Monroe 2021](../../sources/m/macro-porosity-formation-hpdc_blondheim_2021.md) — Macro Porosity Formation: A Study in High Pressure Die Casting
- [ECSS 2022](../../sources/e/ecss-q-st-70-61c-high-reliability-assembly_ecss_2022.md) — ECSS-Q-ST-70-61C Space product assurance — High reliability assembly for surface mount and through hole connections
- [ECSS-Q-ST-70-60C](../../sources/e/ecss-q-st-70-60c-pcb-qualification-procurement_ecss_2025.md) — ECSS-Q-ST-70-60C — . Space product assurance — Qualification and procurement of printed circuit boards. ESA Requirements and Standards Section for ECSS.
- [EN 10163-1/-2/-3:2004](../../sources/e/en-10163-hot-rolled-surface-discontinuities_cen_2004.md) — EN 10163-1/-2/-3:2004 — Delivery requirements for surface condition of hot-rolled steel plates, wide flats and sections — Part 1: General requirements
- [EN 10228-1:2016](../../sources/e/en-10228-steel-forgings-ndt_cen_2016.md) — EN 10228-1:2016 — Non-destructive testing of steel forgings — Part 1: Magnetic particle inspection; EN 10228-3:2016 Part 3: Ultrasonic testing of ferritic or martensitic …
- [EN 572-2:2012](../../sources/e/en-572-2-float-glass-defects_cen_2012.md) — EN 572-2:2012 — Glass in building — Basic soda lime silicate glass products — Part 2: Float glass
- [Gawdzińska et al. 2018](../../sources/m/mmc-casting-quality-material-factors_gawdzinska_2018.md) — Material factors affecting quality of castings made of metal-ceramic composites
- [Ghaffarian 2012](../../sources/0-9/3d-xray-ct-bga-cga-workmanship-defects_ghaffarian_2012.md) — 3D X-ray CT for BGA/CGA Workmanship Defect Detection
- [Günther 2023](../../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md) — Untersuchungen zu Fehlern beim Kalandrieren von Lithium-Ionen-Elektroden (Investigations into defects occurring during the calendering of lithium-ion electrodes)
- [Hamano et al. 2023](../../sources/v/void-generation-injection-molded-pom_hamano_2023.md) — 射出成形品のボイド生成メカニズムの解明 (Study of Void Generation in Injection Molded Products)
- [Hangai et al. 2006](../../sources/p/pore-defects-die-casting-fractal_hangai_2006.md) — Evaluation of Pore Defects in Die Casting Using Fractal Dimensions
- [IEC 61191-6:2010](../../sources/i/iec-61191-6-bga-lga-void-criteria_iec_2010.md) — IEC 61191-6:2010 — Printed board assemblies — Part 6: Evaluation criteria for voids in soldered joints of BGA and LGA and measurement method
- [ISO 10110-7:2017](../../sources/i/iso-10110-7-18-optical-imperfections_iso_2017.md) — ISO 10110-7:2017 — Optics and photonics — Preparation of drawings for optical elements and systems — Part 7: Surface imperfections
- [ISO 10675-1:2021](../../sources/i/iso-10675-rt-weld-acceptance-levels_iso_2021.md) — ISO 10675-1:2021 — Non-destructive testing of welds — Acceptance levels for radiographic testing — Part 1: Steel, nickel, titanium and their alloys; ISO 10675-2:2021
- [ISO 12543-6:2021](../../sources/i/iso-12543-6-laminated-glass-appearance_iso_2021.md) — ISO 12543-6:2021 — Glass in building — Laminated glass and laminated safety glass — Part 6: Appearance
- [ISO 13919-1:2019](../../sources/i/iso-13919-beam-weld-quality-levels_iso_2019.md) — ISO 13919-1:2019 — Electron and laser-beam welded joints — Requirements and recommendations on quality levels for imperfections — Part 1: Steel, nickel, titanium and …
- [ISO 17635:2025](../../sources/i/iso-17635-ndt-welds-general-rules_iso_2025.md) — ISO 17635:2025 — Non-destructive testing of welds — General rules for metallic materials
- [ISO 17636-2:2022](../../sources/i/iso-17636-2-digital-radiography-welds_iso_2022.md) — ISO 17636-2:2022 — EN ISO 17636-2:2022 Non-destructive testing of welds — Radiographic testing — Part 2: X- and gamma-ray techniques with digital detectors
- [ISO 5817:2023](../../sources/i/iso-5817-weld-quality-levels_iso_2023.md) — ISO 5817:2023 — Welding — Fusion-welded joints in steel, nickel, titanium and their alloys (beam welding excluded) — Quality levels for imperfections
- [ISO 7822:1990](../../sources/c/composite-void-content-test-standards_iso_1990.md) — ISO 7822:1990 — Textile glass reinforced plastics — Determination of void content — Loss on ignition, mechanical disintegration and statistical counting methods
- [Jung et al. 2013](../../sources/s/s-rail-springback-mode-classification_jung_2013.md) — Investigation of shape accuracy in the forming of a thin-walled S-rail with classification of springback modes
- [MSFC-STD-3716](../../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md) — MSFC-STD-3716 — . Standard for Additively Manufactured Spaceflight Hardware by Laser Powder Bed Fusion in Metals. NASA Marshall Space Flight Center.
- [NASA 2021b](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md) — NASA-STD-6030 Additive Manufacturing Requirements for Spaceflight Systems
- [NASA 2023](../../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md) — NASA-STD-5009C Nondestructive Evaluation Requirements for Fracture Critical Metallic Components
- [NASA-STD-8739.1B](../../sources/n/nasa-std-87391b-polymeric-application-electronics_nasa_2016.md) — NASA-STD-8739.1B — Change 2
- [NASA-STD-8739.4A](../../sources/n/nasa-std-87394a-crimping-cables-harnesses_nasa_2016.md) — NASA-STD-8739.4A — Change 4
- [Ohashi & Arakawa 1995](../../sources/d/density-distribution-powder-compacts-xct_ohashi_1995.md) — X線CTスキャナによる粉末成形体密度分布の測定 (Density Distribution Measurement for Powder Compacts Using an X-ray CT Scanner)
- [Quinn 2026](../../sources/f/fractography-ceramics-glasses_quinn_2026.md) — NIST Recommended Practice Guide: Fractography of Ceramics and Glasses, 4th edition
- [SAC. GB/T 44524-2024](../../sources/g/gbt-44524-am-metal-porosity-ct_sac.md) — SAC. GB/T 44524-2024 — 增材制造 金属制件孔隙率 工业计算机层析成像（CT）检测方法 (Additive manufacturing — Porosity of metal parts — Industrial computed tomography (CT) testing method), published …
- [Waller et al. 2014](../../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md) — Nondestructive Evaluation of Additive Manufacturing: State-of-the-Discipline Report

## Built from

- [areas/P0-10/digest.md](../../../areas/P0-10/digest.md) — L3 overview (cross-cutting observations; open questions; proposed P0-14); L2 topics "Defect quantities that CT would have to measure" and "CT-specific items in this area"
- [overviews/P0.md](../../../overviews/P0.md) — § 3.5, § 3.6; § 4 block T06 and disposition of merged proposal P0-14; § 5.1 block T06
- [AREAS.md](../../../AREAS.md) — scope note of proposed area P0-14

<!-- referenced-by:start -->
## Referenced by

- [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md)
- [Defect type coverage](../../threads/defect-type-coverage.md)
- [Defects by material and process](README.md)
- [Defects, voids and fill (stage O)](../../stages/O-defects-voids-fill.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glass, ceramic and coating defects](glass-ceramic-and-coating-defects.md)
- [Glossary: S](../../glossary/s.md)
- [Pore and void measures](../../stages/pore-and-void-measures.md)
- [Taxonomy and acceptance layers](taxonomy-and-acceptance-layers.md)
- [Welding and brazing imperfections](welding-and-brazing-imperfections.md)
<!-- referenced-by:end -->
