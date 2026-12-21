[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Product definition for additive manufacturing

# Product definition for additive manufacturing

Additively made parts bring features that ordinary drawings and models do not describe well: lattices, internal regions, graded materials and a build direction.
A dedicated ASME standard and several studies describe how such parts are defined, and where the definition and the printed geometry drift apart.

## In brief

- ASME Y14.46-2022 defines terms and features unique to [additive manufacturing](../../glossary/a.md#additive-manufacturing) (AM) and how to specify them in product definition data.
- It adds AM supplemental geometry (build and gravity direction), region indicators tied to [profile tolerances](../../glossary/p.md#profile-tolerance), lattices, material transitions, and support exclusion areas.
- It defines four data-set types (design, build, processed and end-product) and uses ASME Y14.47 codes for their content level.
- A NIST paper describes two geometry representations in AM: exact CAD with tolerances, used for inspection, and the tessellations and slices that are printed.
- One paper proposes a voxel-based nominal with tolerance voxel sets, compared directly with a CT volume.
- The standard text was not read; its content in the record comes from a free table of contents and catalogue summaries.

## ASME Y14.46

- ASME Y14.46-2022 (issued June 2022, replacing a 2017 draft for trial use) defines terms and features unique to AM and recommends how to specify them uniformly in product definition data and related documents [ASME Y14.46-2022](../../sources/a/asme-y14-46_asme_2022.md).
- Per its free table of contents, it covers:
  - [supplemental geometry](../../glossary/s.md#supplemental-geometry) for AM: coordinate systems, unit vectors for build and gravity direction, build surfaces;
  - geometry, design and process characteristics: bounded surface and volume [region indicators](../../glossary/r.md#region-indicator) coupled with feature control frames and profile tolerances;
  - lattice unit cells, material gradients, build direction, nesting in the build volume, free zones, layer thickness, track paths and infill;
  - support-structure exclusion, limiting and required areas, and test coupons;
  - product definition data-set types (AM design, build, processed and end-product) with required and optional elements, using ASME Y14.47 codes and MBD [metadata](../../glossary/m.md#metadata);
  - non-mandatory appendices on AM notes, material transition regions with void and material-fraction tolerances, conformance test references and complex geometry.
- A NIST paper records that the Y14.46 committee was formed in 2015 [Lipman & McFarlane 2015](../../sources/m/mbe-concepts-additive-manufacturing_lipman_2015.md).
- ASME Y14.47 on model organisation is on [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md) [ASME Y14.47-2023](../../sources/a/asme-y14-47_asme_2023.md).
- The supplemental surfaces that bound a lattice region and carry a profile tolerance are on [Tolerancing specific to manufacturing processes](../tolerancing-gdt-gps/process-specific-tolerancing.md); a study measured them with CT, a CMM and [focus-variation microscopy](../../glossary/f.md#focus-variation-microscopy) and found the result depends on sampling and registration [Praniewicz et al. 2020](../../sources/s/supplemental-surfaces-registration-optical-cmm-xct_praniewicz_2020.md).

## Two geometries for one part

- The NIST paper identifies a disconnection in AM [Lipman & McFarlane 2015](../../sources/m/mbe-concepts-additive-manufacturing_lipman_2015.md):
  - the process-independent CAD geometry with tolerances is used for inspection;
  - the [tessellated geometry](../../glossary/t.md#tessellated-geometry) and the slices are what is actually printed;
  - so two parallel geometry representations exist.
- It lists eight phases of AM information: design, raw tessellation, final tessellation, build file, machine data, printed part, finished part and validated part.
- It compares STL, AMF, 3MF and STEP AP242 for these phases; the format details are on [Tessellated nominals and tolerances on meshes](tessellated-nominals.md).
- It names AM-specific tolerancing needs, such as build orientation, layer thickness and scan direction, by analogy with ASME Y14.37 ply tables and Y14.8 grain direction.
- It also covers [validation](../../glossary/v.md#validation) properties, long-term archiving and STEP-NC (AP238); the AM content of AP242 Edition 2 was then proposed but not published.
- The AP242 catalogue summary now lists additive manufacturing among the protocol's contents [ISO 10303-242:2025](../../sources/i/iso-10303-242_iso_2025.md).
- A workshop survey compares STL, AMF and STEP on whether they can carry tolerancing and PMI, and proposes a combined "STEP-AM" exchange concept [Xiao et al. 2016](../../sources/g/geometric-models-standards-am-survey_xiao_2016.md).

## Voxel-based nominals

- A CIRP paper reviews why ASME GD&T and ISO GPS fall short for AM parts: freeform and topology-optimised shapes, lattices and internal features, graded or multiple materials, build direction and layer effects [Moroni et al. 2017](../../sources/g/gps-verification-additive-manufacturing_moroni_2017.md).
- It proposes a hybrid PMI:
  - standard 3D annotations on the B-rep for mating features;
  - an enriched [voxel](../../glossary/v.md#voxel) model in which each voxel carries a layer, material and mating-surface identifier;
  - two voxel sets for the minimum- and maximum-material continua, forming a voxel [tolerance zone](../../glossary/t.md#tolerance-zone) close in meaning to a non-centred surface profile zone.
- Verification compares a CT volume directly with the volumetric nominal by normalised [mutual information](../../glossary/m.md#mutual-information), without extracting a surface.
  - On a simplified AM bracket scanned at 40.71 µm voxels it reports a similarity of 0.715 after registration; whether such a value can state [conformity](../../glossary/c.md#conformity) needs further study.
- A Japanese standard, JIS B 9442:2019, defines the FAV voxel format with per-voxel shape, material, colour and bonding strength, and lets analysis and inspection results be attached to the design model [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md).
  - Voxel shapes are not limited to cubes; only a preview of the standard was read.

## In the data package

- US defence [technical data packages](../../glossary/t.md#technical-data-package) list additive manufacturing data files among their elements [US Army DEVCOM Armaments Center 2024](../../sources/m/mil-std-31000-tdps-acquisition_windham_2024.md).
- 3MF extensions add beam lattices, slices and volumetric data to the mesh core [3MF Consortium 2025](../../sources/0-9/3mf-core-specification_3mfc_2025.md).

## Gaps and open questions

- How the region, lattice and transition tolerances of Y14.46 are carried in exchange files; no source in the record shows them in STEP or QIF.
- How a voxel tolerance zone would be verified and reported as a conformity decision.
- The status of the AM content in later AP242 editions.

## See also

- [Tessellated nominals and tolerances on meshes](tessellated-nominals.md) — mesh formats and tolerances on meshes.
- [Tolerancing specific to manufacturing processes](../tolerancing-gdt-gps/process-specific-tolerancing.md) — additive lattices and supplemental surfaces in tolerancing.
- [Additive manufacturing defects](../defects-by-material-and-process/additive-manufacturing-defects.md) — AM defects that CT looks for.
- [Defects, voids and fill (stage O)](../../stages/O-defects-voids-fill.md) — porosity and fill evaluation in the pipeline.

## Sources

- [3MF Consortium 2025](../../sources/0-9/3mf-core-specification_3mfc_2025.md) — 3D Manufacturing Format — Core Specification & Reference Guide
- [ASME Y14.46-2022](../../sources/a/asme-y14-46_asme_2022.md) — ASME Y14.46-2022 — Product Definition for Additive Manufacturing
- [ASME Y14.47-2023](../../sources/a/asme-y14-47_asme_2023.md) — ASME Y14.47-2023 — Model Organization Practices
- [ISO 10303-242:2025](../../sources/i/iso-10303-242_iso_2025.md) — ISO 10303-242:2025 — Industrial automation systems and integration — Product data representation and exchange — Part 242: Application protocol: Managed model-based 3D …
- [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md) — JIS B 9442:2019 — 3Dモデル用FAVフォーマットの仕様 (Specification of FAV format for 3D models)
- [Lipman & McFarlane 2015](../../sources/m/mbe-concepts-additive-manufacturing_lipman_2015.md) — Exploring Model-Based Engineering Concepts for Additive Manufacturing
- [Moroni et al. 2017](../../sources/g/gps-verification-additive-manufacturing_moroni_2017.md) — Geometrical product specification and verification in additive manufacturing
- [Praniewicz et al. 2020](../../sources/s/supplemental-surfaces-registration-optical-cmm-xct_praniewicz_2020.md) — Exploring Registration of Optical, CMM and XCT for Verification of Supplemental Surfaces to Define AM Lattices: Application to Cylindrical and Spherical Surfaces
- [US Army DEVCOM Armaments Center 2024](../../sources/m/mil-std-31000-tdps-acquisition_windham_2024.md) — MIL-STD-31000 Technical Data Packages in Acquisition
- [Xiao et al. 2016](../../sources/g/geometric-models-standards-am-survey_xiao_2016.md) — Geometric Models and Standards for Additive Manufacturing: A Preliminary Survey

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L2 "Tessellated-only nominals and tolerances on meshes" (AM-specific characteristics); L3 terminology (AM definition)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (tessellated-only nominals cluster); § 3.4 "Nominal side"; § 3.7 "Voxel and mesh nominals"; § 4 block T05 ("D4-only paths")
- [AREAS.md](../../../AREAS.md) — scope additions for P0-03 (additive-manufacturing product definition)

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing data and build records](../report-formats/additive-manufacturing-data-records.md)
- [Additive manufacturing defects](../defects-by-material-and-process/additive-manufacturing-defects.md)
- [CAD and PMI inputs](README.md)
- [CT standards for additive manufacturing](../ct-standards-and-verification/additive-manufacturing-ct-standards.md)
- [Glossary: R](../../glossary/r.md)
- [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md)
- [Tessellated nominals and tolerances on meshes](tessellated-nominals.md)
<!-- referenced-by:end -->
