[Home](../../README.md) › [Topics](../README.md) › [Defects by material and process](README.md) › Electronics assembly defects

# Electronics assembly defects

Electronic assemblies — printed boards, solder joints, grid-array packages, coatings and wiring — have detailed workmanship criteria, and X-ray inspection of hidden solder joints is routine there.
This page covers the space and NASA standards that the research read in full, the IEC solder-void standard, and the IPC standards held by designation only.

## In brief

- Space standards hold the most complete free criteria: 43 visual and a set of X-ray rejection criteria for solder joints, and per-feature microsection criteria for printed boards.
- [Solder voids](../../glossary/s.md#solder-void) are rejected above 25 % of a joint's area in total, judged on 2D X-ray images.
- An IEC standard sets void criteria for [BGA and LGA](../../glossary/b.md#ball-grid-array) joints on a scale of thermal-cycle life, with an X-ray method; its limit values were not visible.
- The IPC acceptability standards are recorded by designation and title only.
- A NASA report compares optical, 2D X-ray and CT inspection of grid-array joints by [defect](../../glossary/d.md#defect) type.
- NASA workmanship standards set bubble and void limits for staking and potting, and visual criteria for crimps and harnesses.

## Solder joints

- ECSS-Q-ST-70-61C (2022) sets requirements for high-reliability space assemblies with surface-mount, through-hole and solderless connections [ECSS-Q-ST-70-61C](../../sources/e/ecss-q-st-70-61c-high-reliability-assembly_ecss_2022.md).
  - It merges and replaces three earlier ECSS standards and does not cover lead-free soldering.
- Its 43 visual rejection criteria include, among others:
  - excess solder and bridging, solder balls, insufficient solder, dewetting and other [wetting](../../glossary/w.md#wetting) faults;
  - pits, holes and voids, granular or disturbed joints, fractured joints, cold and open joints;
  - contamination and flux residue, measling, [delamination](../../glossary/d.md#delamination), exposed base metal, cracked ceramic or glass;
  - bubbles or voids in [conformal coating](../../glossary/c.md#conformal-coating) or potting that bridge conductors, and [foreign object debris](../../glossary/f.md#foreign-object-debris) under coating.
- Its X-ray rejection criteria:
  - bridges and other unintended metal, such as solder balls; poor or no wetting;
  - cumulative voids over 25 % of the solder-joint area, or over an application-specific maximum for RF, thermal or grounding joints;
  - a single void that crosses the terminal's length or width and exceeds 10 % of the total area.
- Notes state that the void amount may be estimated by hand from an X-ray image, and that voiding depends strongly on footprint, surface finish, paste and process.
- IEC 61191-6:2010 sets void criteria for BGA and LGA joints on a board, on the scale of thermal-cycle life, and an X-ray measurement method [IEC 61191-6:2010](../../sources/i/iec-61191-6-bga-lga-void-criteria_iec_2010.md).
  - It also applies to flip-chip and multi-chip-module joints, but not to packages before assembly, underfilled joints or joints inside the package.
  - It covers macrovoids from 10 µm to several hundred micrometres, not smaller planar microvoids.
  - It is meant for research, off-line process control and reliability assessment.
- A NASA-funded report compares optical microscopy, 2D X-ray, oblique X-ray and CT on ball and column grid arrays [Ghaffarian 2012](../../sources/0-9/3d-xray-ct-bga-cga-workmanship-defects_ghaffarian_2012.md):
  - X-ray is rated excellent for [porosity](../../glossary/p.md#porosity) and voids, solder thickness and volume, fillets, solder balls and bridges;
  - X-ray is rated poor for stress marks, cracks, open contacts, cold joints, dull solder and flux residue, where visual inspection is good;
  - misalignment, missing elements, wire-bond anomalies and column damage are also found by X-ray;
  - CT separates stacked layers that 2D X-ray cannot, but dense ceramic column grid arrays limit penetration and [resolution](../../glossary/r.md#resolution);
  - optical microscopy remains the reference for many workmanship criteria.
- IPC standards, recorded by designation and title only [IPC standards](../../sources/i/ipc-electronics-acceptability-standards_ipc_2024.md):
  - IPC-A-610, Acceptability of Electronic Assemblies;
  - IPC-7095E (2024), Design and Assembly Process Guidance for Ball Grid Arrays (BGAs);
  - IPC J-STD-001, Requirements for Soldered Electrical and Electronic Assemblies;
  - IPC-A-600, Acceptability of Printed Boards;
  - IPC-6012, [Qualification](../../glossary/q.md#qualification) and Performance Specification for Rigid Printed Boards.

## Printed boards

- ECSS-Q-ST-70-60C Rev.1 (2025) covers qualification and procurement of rigid, flex, rigid-flex, HDI and RF boards for space [ECSS-Q-ST-70-60C](../../sources/e/ecss-q-st-70-60c-pcb-qualification-procurement_ecss_2025.md).
  - Its definitions include blister, crazing, delamination, interconnect defect, measling, smear and wicking.
- Each acceptance table gives a feature, a criterion, an inspection sample and a method, mostly microsection at 200× or more and visual inspection.
- Features with tables include:
  - plating voids and inclusions, microvia plating voids, wedge voids, resin voids;
  - delamination, [blistering](../../glossary/b.md#blistering), crazing and measling; pad lift and laminate cracks; dielectric cracks; cracks and separation in copper;
  - smear, hole-wall pull-away and resin recession, nail heading, wicking, adhesive and solder-mask voids, conductor defects.
- Stated criteria include:
  - resin voids: target none; incidental voids up to 80 µm acceptable if the remaining insulation meets the board's definition dossier;
  - delamination, blistering, crazing, measling: not acceptable;
  - pad lift: acceptable only after thermal stress, at most 40 µm high, with cracks not touching the hole wall.
- It defines [first article inspection](../../glossary/f.md#first-article-inspection) of boards by microsectioning; the text has no X-ray or CT method.
- Registration and analysis of defects on board assemblies is the subject of GB/T 33772.1-2017, modified from IEC 61193-1:2001 [GB/T 33772.1-2017](../../sources/g/gbt-other-process-defect-standards_sac.md).

## Polymers on assemblies

- NASA-STD-8739.1B sets workmanship for staking, bonding, conformal coating and [encapsulation](../../glossary/e.md#encapsulation) of electronic assemblies [NASA-STD-8739.1B](../../sources/n/nasa-std-87391b-polymeric-application-electronics_nasa_2016.md):
  - fastener staking: no separation from the fastener, no voids or bubbles over 0.635 mm (0.025 in) diameter;
  - encapsulation: complete fill, bubbles or pinholes under 0.635 mm, no chain of bubbles between non-common conductors;
  - high-voltage encapsulation: no bubble or pinhole above 0.0254 mm (0.001 in), before and after cure;
  - conformal coating: figures of acceptable and rejectable bubbles and coverage defects; coating in keep-out areas is a defect.
- Inspection is mostly visual with magnification.

## Crimps, cables and harnesses

- NASA-STD-8739.4A sets accept and reject conditions for crimped and soldered terminations and harnesses [NASA-STD-8739.4A](../../sources/n/nasa-std-87394a-crimping-cables-harnesses_nasa_2016.md):
  - nicked shield strands at most 10 % of strands and none severed; no protruding strands;
  - conductor insulation gaps roughly equal and within limits; crimp tensile values by conductor size;
  - birdcaging, the radial spreading of strands, among the named defects.
- It notes that withstanding-voltage tests can excite latent defects, and names X-ray as one example measure where solder joints cannot be seen.

## Gaps and open questions

- The IPC standards could not be read; their void classes and product classes are not in the record.
- IEC 61191-6 limit values, and whether they use area per cent or diameter.
- Lead-free soldering and head-in-pillow defects have no readable criteria in the research.
- The space board standard evaluates internal features only destructively, so no criterion speaks to CT.

## See also

- [Defect detection and segmentation](../../stages/defect-detection-and-segmentation.md) — void segmentation in X-ray images of solder joints.
- [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md) — solder voids among volumetric schemes.
- [First article equivalents across sectors](../first-article-inspection/fai-sector-equivalents.md) — first article inspection in electronics production.
- [Batteries, mechanical assemblies and foams](batteries-assemblies-and-foams.md) — other assemblies.

## Sources

- [Chinese defect standards for other processes (series)](../../sources/g/gbt-other-process-defect-standards_sac.md) — SAC. Series entry of defect standards for thin processes (all current; catalogue facts only): GB/T 33217-2016 冲压件毛刺高度 (Burr height for stampings; national); GB/
- [ECSS 2022](../../sources/e/ecss-q-st-70-61c-high-reliability-assembly_ecss_2022.md) — ECSS-Q-ST-70-61C Space product assurance — High reliability assembly for surface mount and through hole connections
- [ECSS-Q-ST-70-60C](../../sources/e/ecss-q-st-70-60c-pcb-qualification-procurement_ecss_2025.md) — ECSS-Q-ST-70-60C — . Space product assurance — Qualification and procurement of printed circuit boards. ESA Requirements and Standards Section for ECSS.
- [Ghaffarian 2012](../../sources/0-9/3d-xray-ct-bga-cga-workmanship-defects_ghaffarian_2012.md) — 3D X-ray CT for BGA/CGA Workmanship Defect Detection
- [IEC 61191-6:2010](../../sources/i/iec-61191-6-bga-lga-void-criteria_iec_2010.md) — IEC 61191-6:2010 — Printed board assemblies — Part 6: Evaluation criteria for voids in soldered joints of BGA and LGA and measurement method
- [IPC acceptability standards (series)](../../sources/i/ipc-electronics-acceptability-standards_ipc_2024.md) — IPC (Association Connecting Electronics Industries) standards on electronics workmanship defects and acceptance, recorded by citation only: IPC-A-610 Acceptabil
- [NASA-STD-8739.1B](../../sources/n/nasa-std-87391b-polymeric-application-electronics_nasa_2016.md) — NASA-STD-8739.1B — Change 2
- [NASA-STD-8739.4A](../../sources/n/nasa-std-87394a-crimping-cables-harnesses_nasa_2016.md) — NASA-STD-8739.4A — Change 4

## Built from

- [areas/P0-10/digest.md](../../../areas/P0-10/digest.md) — L3 overview (electronics; assembly); L2 topics on taxonomy, acceptance ("Rejection lists with % void area") and CT-specific items
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-10; § 4 block T06 (IEC 61191-6 and ECSS-Q-ST-70-60C under absorbed proposal P0-14)

<!-- referenced-by:start -->
## Referenced by

- [Adhesive bonding and joining of plastics](adhesive-bonding-and-plastics-joining.md)
- [Batteries, mechanical assemblies and foams](batteries-assemblies-and-foams.md)
- [Defect type coverage](../../threads/defect-type-coverage.md)
- [Defects by material and process](README.md)
- [Glass, ceramic and coating defects](glass-ceramic-and-coating-defects.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: W](../../glossary/w.md)
- [Material and defect coverage](../../threads/material-and-defect-coverage.md)
- [Welding and brazing imperfections](welding-and-brazing-imperfections.md)
<!-- referenced-by:end -->
