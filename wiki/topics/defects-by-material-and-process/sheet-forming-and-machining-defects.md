[Home](../../README.md) › [Topics](../README.md) › [Defects by material and process](README.md) › Sheet forming and machining defects

# Sheet forming and machining defects

Sheet-metal stamping and machining leave [defects](../../glossary/d.md#defect) mainly at the surface and edges: shape deviations after forming, [burrs](../../glossary/b.md#burr) at cut edges, and altered layers under a machined surface.
The research holds few sources here; this page covers what they classify and the general vocabulary for surface [imperfections](../../glossary/i.md#imperfection) that applies to any process.

## In brief

- Sheet-forming defects in the research are [springback](../../glossary/s.md#springback) and other shape modes, wrinkling, splits and burrs; only one readable source exists, at abstract level.
- A Korean study defines six springback modes of a stamped rail, each with its own measured quantity.
- A Chinese standard sets burr height for stampings.
- Machining burrs are classified by place relative to the tool's motion and by cross-section, which reflects whether the material deformed or fractured.
- The founding US report on the surface integrity of machined parts is public domain but could not be fetched.
- ISO 8785 gives the drawing vocabulary for [surface imperfections](../../glossary/s.md#surface-imperfection) of any process.

## Sheet forming

- A study of a thin-walled S-rail defines six shape-defect modes, each with its own quantity [Jung et al. 2013](../../sources/s/s-rail-springback-mode-classification_jung_2013.md):
  - angle change at the punch shoulder (θ1) and at the die shoulder or flange (θ2);
  - side-wall curl (ρ) and ridge curl (δ);
  - section twist (θs) and axial twist (θa).
- It measured them on 1 mm steel sheets of 340 to 780 MPa tensile strength, with and without draw beads.
  - All modes except the twists rose roughly linearly with strength; the twists depended mainly on part geometry.
  - Only the landing page and abstract were read.
- A companion paper, seen as a snippet, groups the common shape defects of stamped sheet into five: section opening by springback, side-wall curl, ridge curl, section twist and axial twist.
- The Korean terms for split (파단) and wrinkle (주름) appear in the same source; no further source on splits, wrinkling or surface lows was found.
- GB/T 33217-2016 sets burr height for stampings; its text was not read [GB/T 33217-2016](../../sources/g/gbt-other-process-defect-standards_sac.md).
- Each springback mode is a geometric deviation; comparing a CT surface with CAD is on [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md).

## Machining

- A 1999 paper proposes a burr classification for face milling based on how burrs form [Hashimura & Dornfeld 1999](../../sources/b/burr-classification-face-milling_hashimura_1999.md):
  - earlier schemes classed burrs by place relative to tool motion, by shape, or named feed-dependent burrs, but none was systematic;
  - burr places are entrance, entrance side, top, side and exit;
  - exit burrs are classed by cross-section and by in-plane shape.
- The cross-section reflects four mechanisms, from complete deformation to complete fracture:
  - curved; straight; breakout with a projecting deformed part; complete breakout.
- The in-plane shape follows the feed per tooth; ductile materials favour the deformation types, brittle ones the fracture types.
- Burr sizes in its figures are of the order of 0.1–0.5 mm.
- A CIRP keynote on burrs was behind a bot wall.
- The 1970 US Air Force report on surface integrity of machined structural components could not be fetched [Koster et al. 1970](../../sources/s/surface-integrity-machined-structural-components_koster_1970.md).
  - It is known as a founding report of the surface-integrity concept, cataloguing surface and subsurface changes from metal removal.
  - The categories usually cited in later literature (laps, tears, cracks, plastic deformation, recast and heat-affected layers, residual stress) were not checked in it.
- Machining-induced subsurface defects have no readable source.
- Edges of undefined shape, such as burrs and sharp edges, are specified by ISO 13715, which belongs to the tolerancing side; see [Geometrical tolerances and their modifiers](../tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md).

## Surface imperfections across processes

- ISO 8785:1998 defines terms for surface imperfections, as a shared vocabulary for documents, drawings and publications [ISO 8785:1998](../../sources/i/iso-8785-surface-imperfections_iso_1998.md).
  - It belongs to the [geometrical product specifications](../../glossary/g.md#geometrical-product-specifications) system.
  - Its parameters, such as size and number of imperfections in an evaluation area, are kept apart from [roughness](../../glossary/r.md#roughness) and waviness.
  - It applies to machined, cast, moulded and other surfaces; China adopts it as GB/T 15757-2002 [GB/T 15757-2002](../../sources/g/gbt-other-process-defect-standards_sac.md).
- Grinding and machining cracks are surface-distributed flaws in ceramics; see [Glass, ceramic and coating defects](glass-ceramic-and-coating-defects.md).

## What CT would have to see

- Shape modes of formed sheet, as deviations from nominal.
- Burr height and shape at cut and machined edges.
- Cracks or laps just under a machined surface, if any source described them.

## Gaps and open questions

- No readable source on splits, wrinkling or surface lows in sheet forming.
- No readable taxonomy of machining-induced subsurface damage.
- Whether burr classes by mechanism map onto edge measurements in CT.

## See also

- [Forging, rolling and extrusion defects](forging-rolling-and-extrusion-defects.md) — bulk forming.
- [Welding and brazing imperfections](welding-and-brazing-imperfections.md) — resistance spot welds of sheet assemblies.
- [Surface texture indications](../tolerancing-gdt-gps/surface-texture-indications.md) — how surface requirements are written on drawings.
- [Wall thickness and warpage](../../stages/wall-thickness-and-warpage.md) — shape deviation measured by CT.

## Sources

- [Chinese defect standards for other processes (series)](../../sources/g/gbt-other-process-defect-standards_sac.md) — SAC. Series entry of defect standards for thin processes (all current; catalogue facts only): GB/T 33217-2016 冲压件毛刺高度 (Burr height for stampings; national); GB/
- [Hashimura & Dornfeld 1999](../../sources/b/burr-classification-face-milling_hashimura_1999.md) — Proposal of a Burr Classification Method Based on the Formation Mechanisms in Face Milling
- [ISO 8785:1998](../../sources/i/iso-8785-surface-imperfections_iso_1998.md) — ISO 8785:1998 — Geometrical Product Specifications (GPS) — Surface imperfections — Terms, definitions and parameters
- [Jung et al. 2013](../../sources/s/s-rail-springback-mode-classification_jung_2013.md) — Investigation of shape accuracy in the forming of a thin-walled S-rail with classification of springback modes
- [Koster et al. 1970](../../sources/s/surface-integrity-machined-structural-components_koster_1970.md) — Surface Integrity of Machined Structural Components

## Built from

- [areas/P0-10/digest.md](../../../areas/P0-10/digest.md) — L3 overview (bulk forming: sheet forming; machining; thin processes); L2 topics on taxonomy; language-sweep sheet-forming items; Terminology section (Korean terms)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-10

<!-- referenced-by:start -->
## Referenced by

- [Defects by material and process](README.md)
- [Forging, rolling and extrusion defects](forging-rolling-and-extrusion-defects.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: S](../../glossary/s.md)
- [Wall thickness and warpage](../../stages/wall-thickness-and-warpage.md)
<!-- referenced-by:end -->
