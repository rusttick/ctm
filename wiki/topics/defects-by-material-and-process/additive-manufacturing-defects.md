[Home](../../README.md) › [Topics](../README.md) › [Defects by material and process](README.md) › Additive manufacturing defects

# Additive manufacturing defects

Parts built layer by layer, from metal powder, wire or polymer filament, have [defects](../../glossary/d.md#defect) that welding and casting schemes do not describe well, and the documents that classify them are young.
This page covers metal powder-bed fusion, deposition and cladding, polymer material extrusion and feedstock, with what NASA, German, Russian and Chinese documents state.

## In brief

- Joint ISO/ASTM documents on defect detection, seeded flaws and vocabulary of [additive manufacturing](../../glossary/a.md#additive-manufacturing) are recorded by designation, title and edition only.
- A German catalogue for [laser powder bed fusion](../../glossary/l.md#laser-powder-bed-fusion) of metals names about 21 defect and process-event types in three classes, without acceptance.
- NASA standards state that weld and casting defect classes do not generally apply to laser powder-bed fusion.
- Their concern is planar defects along the build plane, with little contained volume and height.
- NASA-STD-6030 lists examples of [detrimental defects](../../glossary/d.md#detrimental-defect) with numbers, stated as examples only.
- [Material extrusion](../../glossary/m.md#material-extrusion) of polymers has review-level taxonomies of voids within and between beads; polymer powder-bed fusion has only leads.
- Russian standards classify defects of metal powders and wires used as feedstock.

## Metal powder-bed fusion

- VDI 3405 Blatt 2.8:2022-12 is a bilingual defect catalogue of 64 pages; only its contents preview was read [VDI 3405 Blatt 2.8](../../sources/v/vdi-3405-2-8-pbf-lb-defect-catalogue_vdi_2022.md). It has:
  - structural defects: single pore, clustered [porosity](../../glossary/p.md#porosity), surface or edge porosity, [lack of fusion](../../glossary/l.md#lack-of-fusion), [delamination](../../glossary/d.md#delamination), [crack](../../glossary/c.md#crack), ceramic, particle and other [inclusions](../../glossary/i.md#inclusion), [segregation](../../glossary/s.md#segregation);
  - geometry defects: distortion, stair-step effect, deviating [wall thickness](../../glossary/w.md#wall-thickness), rough surface, discolouration, layer shift;
  - process events: balling, non-uniform recoating, raised contour edges, traces of the part contour on the laser window, unstable melt pool and process glow;
  - other process irregularities: interruptions, protective gas flow, oxygen content.
- Each entry has example images, causes and reduction measures where known, a preferred term and other common German and English terms.
- The catalogue does not judge acceptability, does not claim completeness, and leaves out data errors.
- MSFC-STD-3716 (2017) for laser powder-bed fusion of spaceflight hardware asks for [build anomalies](../../glossary/b.md#build-anomaly) to be recorded by visual inspection before blasting [MSFC-STD-3716](../../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md):
  - witness lines, unusual discolouration, laminar defects (cracks, tears), separation from supports, geometric distortion, recoater blade damage.
- Its appendix states that the layered process tends to prevent volumetric defects with a large height in the build direction.
  - The concern is planar defects along the build plane, such as aligned or chained porosity and laminar cracks, with very low contained volume.
  - These are demanding for radiography and CT; weld and casting defect classes are said generally not to apply.
  - It also discusses near-surface and surface-connected porosity against wall thickness.
- NASA-STD-6030 (2021), its agency-level successor, lists examples for laser powder-bed fusion in its commentary [NASA-STD-6030](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md):
  - [unmelted powder](../../glossary/u.md#unfused-powder), lack of fusion, microcracking, porosity organised by scan strategy, [keyhole](../../glossary/k.md#keyhole-pore) defects;
  - overall porosity above 0.25 % by volume, single pores above 100 µm, epitaxial grain growth over more than five layer thicknesses.
  - These are examples, not universal limits; they are checked on cross-sections at 50× or more.
- Build failure modes it lists: short feeds, cracks or tears, separation from supports and geometric distortion.
- Its rules on part classes, fracture control and NDE are on [Defect criticality and fitness for purpose](defect-criticality-and-fitness-for-purpose.md).
- A NASA survey of 2014 states the gaps of the time [Waller et al. 2014](../../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md):
  - no defined [critical defect](../../glossary/c.md#critical-defect) types and sizes, no physical reference standards, no written procedures specific to additive parts, no POD data;
  - additive parts show wider ranges of porosity and lack of fusion through the part than wrought or cast ones.
  - Its CT examples include simulated internal flaws, closure of porosity by hot isostatic pressing, and high-density inclusions in [electron-beam-melted](../../glossary/e.md#electron-beam-melting) Ti-6Al-4V.
  - Rough as-built surfaces make penetrant testing unreliable without machining.
- Additively made alumina shows five pore types: spherical bubble, disk bubble (gas in one layer), linear-elongated, fibrous void and irregular [Quinn 2026](../../sources/f/fractography-ceramics-glasses_quinn_2026.md).

## Directed energy deposition and cladding

- GB/T 42401-2023 sets [quality levels](../../glossary/q.md#quality-level) for [imperfections](../../glossary/i.md#imperfection) in laser-cladding repairs, a deposition process close to directed energy deposition [GB/T 42401-2023](../../sources/g/gbt-42401-laser-cladding-imperfection-quality-levels_sac.md).
  - Its content was not visible; an ultrasonic test standard for deposited metal parts (GB/T 43615-2023) appeared in the same search.
- NASA-STD-6030 also covers directed energy deposition, but its defect examples are for powder-bed fusion [NASA-STD-6030](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md).

## Joint ISO/ASTM documents

Recorded by designation, title and edition only:

- ISO/ASTM TR 52905:2023, Additive manufacturing of metals — [Non-destructive testing](../../glossary/n.md#non-destructive-testing) and evaluation — Defect detection in parts [ISO/ASTM TR 52905:2023](../../sources/i/iso-astm-tr-52905-am-defect-detection_iso_2023.md).
- ISO/ASTM TR 52906:2022, Additive manufacturing — Non-destructive testing — Intentionally seeding flaws in metallic parts [ISO/ASTM TR 52906:2022](../../sources/i/iso-astm-tr-52906-seeded-flaws_iso_2022.md).
- ISO/ASTM 52900:2021, Additive manufacturing — General principles — Fundamentals and vocabulary [ISO/ASTM 52900:2021](../../sources/i/iso-astm-52900-am-vocabulary_iso_2021.md).
- CT standards for additive parts, such as ASTM E3166, are on [CT standards for additive manufacturing](../ct-standards-and-verification/additive-manufacturing-ct-standards.md).

## Polymer material extrusion

- A review of filament-based printing groups its inherent defects [Wickramasinghe et al. 2020](../../sources/f/fdm-polymer-composite-defects-review_wickramasinghe_2020.md):
  - shape distortion from residual stress due to uneven temperature;
  - voids in the matrix and in the filament;
  - gaps between beads and between layers, leading to delamination;
  - uneven fibre distribution and poor fibre–matrix bonding;
  - surface [roughness](../../glossary/r.md#roughness) from the staircase effect.
- It splits void origins into voids already in the filament and voids created in printing (trapped air, gaps, uneven diameter).
  - Cited experiments saw voids inside filaments smaller than 16.4 µm; layer thickness is typically 0.05–0.4 mm.
- A review of extruded fibre-reinforced thermoplastics separates [intra-bead and inter-bead voids](../../glossary/i.md#inter-bead-void) and macro-, meso- and micro-scale voids by visibility [Ashebir et al. 2024](../../sources/m/mex-frtp-multiscale-defects-detection_ashebir_2024.md).
  - It states that micro-CT can find voids under 10 µm and that machine learning improves detection by 25–30 %; both are review-level claims.
  - Its fibre, matrix and interface classes are on [Composite defects](composite-defects.md).
- A Russian classification of defects in material extrusion could not be read.
- Polymer powder-bed fusion: only leads were found.

## Feedstock and NDT mapping

- ГОСТ Р 58418-2019 classifies and defines defect types of metal powders and wires for additive manufacturing [GOST defect terminology standards](../../sources/g/gost-defect-terminology-series_gost.md).
- ГОСТ Р 58598-2019 holds a table of NDT methods against the defects of additive parts by material.
- ГОСТ Р 57558-2017 is identical to the 2015 edition of ISO/ASTM 52900.

## CT porosity method

- GB/T 44524-2024 is a Chinese national CT test method for porosity of metal additive parts; its content was not visible [GB/T 44524-2024](../../sources/g/gbt-44524-am-metal-porosity-ct_sac.md).
- How CT porosity is measured and checked is on [Pore and void measures](../../stages/pore-and-void-measures.md) and [Defect detection and segmentation](../../stages/defect-detection-and-segmentation.md).

## Gaps and open questions

- No accepted defect catalogue for laser powder-bed fusion with detection limits existed when MSFC-STD-3716 was written.
- Defect types of polymer powder-bed fusion have no readable source.
- The research found no source on defects of other additive process categories, such as binder jetting.
- The ISO/ASTM documents and the VDI catalogue were not read in full.

## See also

- [CT standards for additive manufacturing](../ct-standards-and-verification/additive-manufacturing-ct-standards.md) — CT standards and protocols for additive parts.
- [Additive manufacturing data and build records](../report-formats/additive-manufacturing-data-records.md) — build records in which CT results sit.
- [Product definition for additive manufacturing](../cad-and-pmi-inputs/additive-manufacturing-product-definition.md) — how additive parts are specified.
- [Defect, porosity and fibre reference objects](../reference-objects/defect-and-porosity-artefacts.md) — reference objects that imitate process pores.
- [Process validation and qualification](../first-article-inspection/process-validation-and-qualification.md) — qualification of additive processes.

## Sources

- [Ashebir et al. 2024](../../sources/m/mex-frtp-multiscale-defects-detection_ashebir_2024.md) — Detecting Multi-Scale Defects in Material Extrusion Additive Manufacturing of Fiber-Reinforced Thermoplastic Composites: A Review of Challenges and Advanced …
- [GOST defect terminology standards (series)](../../sources/g/gost-defect-terminology-series_gost.md) — Series entry of Russian/interstate defect standards (from search snippets; texts not read): ГОСТ 21014-2022 Металлопродукция из стали и сплавов. Дефекты поверхн
- [ISO/ASTM 52900:2021](../../sources/i/iso-astm-52900-am-vocabulary_iso_2021.md) — ISO/ASTM 52900:2021 — Additive manufacturing — General principles — Fundamentals and vocabulary
- [ISO/ASTM TR 52905:2023](../../sources/i/iso-astm-tr-52905-am-defect-detection_iso_2023.md) — ISO/ASTM TR 52905:2023 — Additive manufacturing of metals — Non-destructive testing and evaluation — Defect detection in parts
- [ISO/ASTM TR 52906:2022](../../sources/i/iso-astm-tr-52906-seeded-flaws_iso_2022.md) — ISO/ASTM TR 52906:2022 — Additive manufacturing — Non-destructive testing — Intentionally seeding flaws in metallic parts
- [MSFC-STD-3716](../../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md) — MSFC-STD-3716 — . Standard for Additively Manufactured Spaceflight Hardware by Laser Powder Bed Fusion in Metals. NASA Marshall Space Flight Center.
- [NASA 2021b](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md) — NASA-STD-6030 Additive Manufacturing Requirements for Spaceflight Systems
- [Quinn 2026](../../sources/f/fractography-ceramics-glasses_quinn_2026.md) — NIST Recommended Practice Guide: Fractography of Ceramics and Glasses, 4th edition
- [SAC. GB/T 42401-2023](../../sources/g/gbt-42401-laser-cladding-imperfection-quality-levels_sac.md) — SAC. GB/T 42401-2023 — 激光熔覆修复 缺陷质量分级 (Laser cladding repairing — Quality levels for imperfections), published and in force 2023-03-17, CCS J39, current.
- [SAC. GB/T 44524-2024](../../sources/g/gbt-44524-am-metal-porosity-ct_sac.md) — SAC. GB/T 44524-2024 — 增材制造 金属制件孔隙率 工业计算机层析成像（CT）检测方法 (Additive manufacturing — Porosity of metal parts — Industrial computed tomography (CT) testing method), published …
- [VDI 3405 Blatt 2.8:2022-12](../../sources/v/vdi-3405-2-8-pbf-lb-defect-catalogue_vdi_2022.md) — VDI 3405 Blatt 2.8:2022-12 — Additive Fertigungsverfahren — Pulverbettbasiertes Schmelzen von Metall mittels Laserstrahl (PBF-LB/M) — Fehlerkatalog — Fehlerbilder beim …
- [Waller et al. 2014](../../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md) — Nondestructive Evaluation of Additive Manufacturing: State-of-the-Discipline Report
- [Wickramasinghe et al. 2020](../../sources/f/fdm-polymer-composite-defects-review_wickramasinghe_2020.md) — FDM-Based 3D Printing of Polymer and Associated Composite: A Review on Mechanical Properties, Defects and Treatments

## Built from

- [areas/P0-10/digest.md](../../../areas/P0-10/digest.md) — L3 overview (additive manufacturing, metal and polymer; cross-cutting observations); L2 topics on taxonomy, acceptance and CT-specific items; language-sweep AM items
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-10; § 3.6; § 4 block T06

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing data and build records](../report-formats/additive-manufacturing-data-records.md)
- [Composite defects](composite-defects.md)
- [CT standards for additive manufacturing](../ct-standards-and-verification/additive-manufacturing-ct-standards.md)
- [Defect criticality and fitness for purpose](defect-criticality-and-fitness-for-purpose.md)
- [Defect detection and segmentation](../../stages/defect-detection-and-segmentation.md)
- [Defects by material and process](README.md)
- [Defects, voids and fill (stage O)](../../stages/O-defects-voids-fill.md)
- [Glass, ceramic and coating defects](glass-ceramic-and-coating-defects.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: M](../../glossary/m.md)
- [Known inconsistencies in the research record](../../about/record-inconsistencies.md)
- [Powder metallurgy and sintering defects](powder-metallurgy-and-sintering-defects.md)
- [Process validation and qualification](../first-article-inspection/process-validation-and-qualification.md)
- [Product definition for additive manufacturing](../cad-and-pmi-inputs/additive-manufacturing-product-definition.md)
<!-- referenced-by:end -->
