[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › Tolerancing specific to manufacturing processes

# Tolerancing specific to manufacturing processes

Castings, mouldings, weldments, composites, extrusions and additive parts are often specified with tolerances and symbols from standards written for that process, beside or instead of the general GPS rules.
A [first article](../../glossary/f.md#first-article) of such a part must be checked against those standards, and some of them are not consistent with ISO GPS.

## In brief

- Castings: ISO 8062-3 gives [general tolerances](../../glossary/g.md#general-tolerance) and machining-allowance grades; it calls itself not fully consistent with ISO GPS.
- Moulded parts: ISO 10135 sets drawing indications; ISO 20457 sets tolerances and acceptance conditions for plastic mouldings.
- ASME Y14.8 covers cast, forged and moulded parts in the US, with draft, parting lines and special datum schemes.
- Welded structures use the general-tolerance classes of ISO 13920; composite parts use ASME Y14.37.
- Product standards for aluminium extrusions form a separate dialect whose terms do not match GPS meanings.
- For additive parts, lattices and freeform internal features have no standardised tolerancing; a supplemental-surface concept and voxel-based specification are proposed.

## Castings and moulded parts

- ISO 8062-3:2023 gives general dimensional and geometrical tolerances and machining-allowance grades for castings of all metals and processes [ISO 8062-3:2023](../../sources/i/iso-8062-3-castings-general-tolerances_iso_2023.md):
  - grades named in the record are DCTG, GCTG and RMAG ([casting tolerance grades](../../glossary/c.md#casting-tolerance-grade));
  - its introduction calls it a complementary process-specific standard and states it is not fully consistent with ISO GPS rules;
  - it does not apply to 3D [CAD models](../../glossary/c.md#cad-model) used without indicated dimensions;
  - 2023 changes: "± tolerances for indicated dimensions" in title and scope, definitions of draft, DCTG 16 replaced by DCTG 15wt to clarify [wall thickness](../../glossary/w.md#wall-thickness), revised nominal sizes in the form and orientation tables, clarified rejection.
  - It replaced the 2007 edition, which had replaced national rules such as STN 01 4470:1972.
- ISO 10135:2007 sets rules for indicating requirements specific to moulded parts (cast, forged, injection-moulded and similar) and the shapes of their symbols [ISO 10135:2007](../../sources/i/iso-10135-moulded-parts-drawing-indications_iso_2007.md).
  - The record infers parting lines, draft and similar topics from the title and scope; the contents were not seen.
- ISO 20457:2018 sets feasible tolerances and acceptance conditions for plastic moulded parts [ISO 20457:2018](../../sources/i/iso-20457-plastics-moulded-parts-tolerances_iso_2018.md):
  - processes: injection, injection-compression, transfer, compression and rotational moulding of thermoplastics, thermoplastic elastomers and thermosets;
  - contents include general against direct tolerancing, draft angles, radii, freeform surfaces, shrinkage and anisotropy, and parting line and tool offset;
  - tolerance grades for features of size come from process and compound properties and from production expense;
  - acceptance conditions for moulded-part production, and annexes on moulding-induced dimensional shift and process capability;
  - [surface imperfections](../../glossary/s.md#surface-imperfection) are excluded, and product standards take precedence.
  - In Germany it replaced DIN 16742:2013.
- ASME Y14.8-2022 defines cast, forged and moulded parts on drawings and models, used with Y14.5 [ASME Y14.8-2022](../../sources/a/asme-y14-8-castings-forgings-molded-parts_asme_2022.md):
  - separate or combined drawings for the raw part and the machined part, and as-cast, as-forged or as-moulded surfaces;
  - draft notation (DFT INCL, +DFT, −DFT, match draft), flash, ejector marks, mould lines, die closure and mismatch;
  - parting lines and their symbols, forging plane, grain direction, and wall thickness as a refinement of [profile](../../glossary/p.md#profile-tolerance);
  - datum targets, equalizing datums, movable datum target simulators, and machined datums located from cast datums.

## Welded structures and composites

- ISO 13920:2023 gives general tolerances for lengths, angles, shape and position of welded structures in four classes [ISO 13920:2023](../../sources/i/iso-13920-welding-general-tolerances_iso_2023.md):
  - the classes rest on customary workshop accuracy and are chosen from functional needs;
  - tolerances stated on the drawing always prevail. It replaced a 1996 edition.
- ASME Y14.37-2019 gives exceptions and additions to the other Y14 standards for defining composite parts [ASME Y14.37-2019](../../sources/a/asme-y14-37-composite-parts_asme_2019.md).
  - Topics seen in a preview summary: part identification, definition requirements, the composite process and ply tables with a multiple-orientation symbol.

## Product-standard dialects

- The product standards for extruded aluminium profiles form a separate tolerancing dialect, written without regard to ISO GPS though they cite ISO 1101 [Humienny & Błaszczyk 2021](../../sources/a/aluminium-extruded-profiles-tolerances-iso-gps_humienny_2021.md):
  - "contour" corresponds roughly to a line profile tolerance;
  - "convexity–concavity" to [straightness](../../glossary/s.md#straightness) or [flatness](../../glossary/f.md#flatness) on a restricted area, with its extent unclear;
  - "twist" can be read several ways without a datum system, and "angularity" means something other than ISO angularity;
  - parallelism examples rely on supports with no datum targets called out;
  - broad ± tolerancing of steps gives no unique CMM verification; the authors show two GPS-conformant alternatives.
- Korea's standards list includes national product standards with their own tolerances [KS A ISO 1101](../../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md):
  - castings dimensional tolerances and machining allowances;
  - hot die forgings, upset forgings and free forgings;
  - sheet-metal press work, shearing, and gas-cut steel plate.
- Forgings to EN 10243, gears to ISO 1328, sheet metal and springs are named as further product dialects that were not read.

## Additive manufacturing and lattices

- A CIRP paper reviews why GD&T and GPS fall short for additive parts: freeform and topology-optimised shapes, lattices and internal features, graded materials, build direction, and [machine-readable](../../glossary/m.md#machine-readable) tolerances [Moroni et al. 2017](../../sources/g/gps-verification-additive-manufacturing_moroni_2017.md):
  - it proposes a hybrid: standard 3D annotations for mating features plus a voxel model that tags each voxel with layer, material and mating-surface identifiers;
  - two voxel sets for the minimum- and maximum-material continua form a voxel [tolerance zone](../../glossary/t.md#tolerance-zone), close in meaning to a non-centred surface profile zone;
  - verification compares a CT volume directly with the voxel nominal by normalised [mutual information](../../glossary/m.md#mutual-information), without surface extraction;
  - on one bracket (CT at 40 kV, 200 µA, 0.075 s integration, 40.71 µm voxels) it reports a value of 0.715 after registration;
  - whether this value can state [conformity](../../glossary/c.md#conformity) needs further study.
- A 2022 review of lattice tolerancing splits lattice tolerances into size (strut thickness, cell size), form, orientation and position [Pei et al. 2022](../../sources/g/gdt-am-pbf-lattices-review_pei_2022.md):
  - it reports the [total supplemental surface](../../glossary/t.md#total-supplemental-surface) concept proposed for ASME Y14.46: a surface bounding a lattice region, carrying a tolerance, verified by CMM, CT or [focus-variation microscopy](../../glossary/f.md#focus-variation-microscopy);
  - it states the concept does not cover all lattice classes, and that standardised artefacts and measurement approaches for lattices are missing.
- ASME Y14.46-2022 covers product definition for [additive manufacturing](../../glossary/a.md#additive-manufacturing), including [region indicators](../../glossary/r.md#region-indicator) coupled with profile tolerances, lattice unit cells and material transitions [ASME Y14.46-2022](../../sources/a/asme-y14-46_asme_2022.md).
- A 2020 study applied cylindrical and spherical supplemental surfaces to a metal lattice and measured it by focus variation, CT and CMM [Praniewicz et al. 2020](../../sources/s/supplemental-surfaces-registration-optical-cmm-xct_praniewicz_2020.md):
  - CT at 220 kV with 19.94 µm voxels; focus-variation point spacing 1.76 µm;
  - the reported diameter and centre, and conformity to the profile tolerance, changed with point sampling and registration, because the lattice surface varies inside the bounded region;
  - the part measured oversize, and the spherical [measurand](../../glossary/m.md#measurand) did not conform.

## Gaps and open questions

- The extrusion, forging and gear product standards were not read; the research holds one paper on extrusions.
- Lattice and supplemental-surface measurands depend on sampling and registration, with no standard rule.
- Whether a voxel comparison can state conformity directly is open.

## See also

- [General tolerances](general-tolerances.md) — process-specific general tolerances beside ISO 22081.
- [Defects by material and process](../defects-by-material-and-process/README.md) — what these processes produce besides geometry.
- [stage O (defects, voids and fill)](../../stages/O-defects-voids-fill.md) — internal soundness checked alongside geometry.
- [Wall thickness and warpage](../../stages/wall-thickness-and-warpage.md) — wall thickness, a recurring characteristic of castings and mouldings.

## Sources

- [ASME Y14.37-2019](../../sources/a/asme-y14-37-composite-parts_asme_2019.md) — ASME Y14.37-2019 — Product Definition for Composite Parts
- [ASME Y14.46-2022](../../sources/a/asme-y14-46_asme_2022.md) — ASME Y14.46-2022 — Product Definition for Additive Manufacturing
- [ASME Y14.8-2022](../../sources/a/asme-y14-8-castings-forgings-molded-parts_asme_2022.md) — ASME Y14.8-2022 — Castings, Forgings, and Molded Parts — Engineering Product Definition and Related Documentation Practices
- [Humienny & Błaszczyk 2021](../../sources/a/aluminium-extruded-profiles-tolerances-iso-gps_humienny_2021.md) — Tolerances for aluminium alloy-extruded profiles according to EN 755-9 and EN 12020-2 versus definitions of tolerances according to the ISO GPS system
- [ISO 10135:2007](../../sources/i/iso-10135-moulded-parts-drawing-indications_iso_2007.md) — ISO 10135:2007 — Geometrical product specifications (GPS) — Drawing indications for moulded parts in technical product documentation (TPD)
- [ISO 13920:2023](../../sources/i/iso-13920-welding-general-tolerances_iso_2023.md) — ISO 13920:2023 — Welding — General tolerances for welded constructions — Dimensions for lengths and angles — Shape and position
- [ISO 20457:2018](../../sources/i/iso-20457-plastics-moulded-parts-tolerances_iso_2018.md) — ISO 20457:2018 — Plastics moulded parts — Tolerances and acceptance conditions
- [ISO 8062-3:2023](../../sources/i/iso-8062-3-castings-general-tolerances_iso_2023.md) — ISO 8062-3:2023 — Geometrical product specifications (GPS) — Dimensional and geometrical tolerances for moulded parts — Part 3: General dimensional and geometrical …
- [KS A ISO 1101](../../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md) — KS A ISO 1101 — 제품의 형상 명세(GPS) — 기하 공차 — 형상, 자세, 위치 및 흔들림 공차 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, …
- [Moroni et al. 2017](../../sources/g/gps-verification-additive-manufacturing_moroni_2017.md) — Geometrical product specification and verification in additive manufacturing
- [Pei et al. 2022](../../sources/g/gdt-am-pbf-lattices-review_pei_2022.md) — A review of geometric dimensioning and tolerancing (GD&T) of additive manufacturing and powder bed fusion lattices
- [Praniewicz et al. 2020](../../sources/s/supplemental-surfaces-registration-optical-cmm-xct_praniewicz_2020.md) — Exploring Registration of Optical, CMM and XCT for Verification of Supplemental Surfaces to Define AM Lattices: Application to Cylindrical and Spherical Surfaces

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L2 "Process-specific tolerancing dialects"; L3 coverage (B1 addition) and gaps (product standards); language sweep (Korean product standards); terminology (English product-standard terms)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02; § 4 block T05 (absorbed product-standard dialects); § 5.1 T05 items; § 3.7
- [AREAS.md](../../../AREAS.md) — scope notes for the product-standard dialects

<!-- referenced-by:start -->
## Referenced by

- [ASME Y14.5 and the American standards line](asme-y14-5-system.md)
- [Casting defects](../defects-by-material-and-process/casting-defects.md)
- [Forging, rolling and extrusion defects](../defects-by-material-and-process/forging-rolling-and-extrusion-defects.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [General tolerances](general-tolerances.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: T](../../glossary/t.md)
- [National dialects: Japan, China and Korea](national-dialects-asia.md)
- [Polymer and elastomer moulding defects](../defects-by-material-and-process/polymer-and-elastomer-moulding-defects.md)
- [Product definition for additive manufacturing](../cad-and-pmi-inputs/additive-manufacturing-product-definition.md)
- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md)
- [The measurand and verification of tolerances](tolerance-measurand-and-verification.md)
- [Tolerancing: GD&T and GPS](README.md)
- [Wall thickness and warpage](../../stages/wall-thickness-and-warpage.md)
- [Welding and brazing imperfections](../defects-by-material-and-process/welding-and-brazing-imperfections.md)
<!-- referenced-by:end -->
