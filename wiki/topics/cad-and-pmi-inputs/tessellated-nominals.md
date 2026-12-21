[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Tessellated nominals and tolerances on meshes

# Tessellated nominals and tolerances on meshes

Sometimes the nominal part exists only as a [triangle mesh](../../glossary/t.md#triangle-mesh), for example an STL or 3MF file for [additive manufacturing](../../glossary/a.md#additive-manufacturing), with no exact CAD surfaces.
Mesh formats carry few or no tolerances, and the AP242 practice attaches [machine-readable](../../glossary/m.md#machine-readable) tolerances only to exact geometry, so how tolerances reach a mesh-only nominal is an open question.

## In brief

- [STL](../../glossary/s.md#stl) stores triangles and their normals only: no units, no colour standard, no [metadata](../../glossary/m.md#metadata), no tolerances.
- [3MF](../../glossary/0-9.md#3mf) adds an explicit unit, manifold meshes, components, materials and named triangle sets, but its core carries no PMI.
- [AMF](../../glossary/a.md#amf) is described as carrying curved triangles and a single tolerance value for the whole part.
- AP242 can carry [tessellated geometry](../../glossary/t.md#tessellated-geometry); "structured" tessellation keeps a link from each facet to its exact face.
- The AP242 PMI practice uses semantic PMI only with exact geometry; tolerances on tessellated geometry are out of its scope.
- Two papers on tolerances for STL data were recorded but not read.
- A query-based view holds that a mesh can stand in for exact geometry when the needed queries are answered within a stated accuracy.

## STL

- The Library of Congress describes STL as a triangle-mesh surface format from late-1980s stereolithography, in ASCII and binary variants [Library of Congress 2025e](../../sources/s/stl-format-description_loc_2025.md):
  - each facet has three vertices and an outward unit normal;
  - there is no formal governance, and the original specification could not be located;
  - it does not carry units, colour (two incompatible binary conventions exist), other appearance, more than one object, or metadata;
  - tessellation commonly produces gaps and holes.
- A survey of AM formats rates STL as carrying neither tolerancing nor PMI, and lists its redundancy, lack of exact geometry and undefined approximation [Xiao et al. 2016](../../sources/g/geometric-models-standards-am-survey_xiao_2016.md).
- A NIST paper notes that STL facets are unstructured and need repairs [Lipman & McFarlane 2015](../../sources/m/mbe-concepts-additive-manufacturing_lipman_2015.md).

## 3MF

- 3MF is an XML-in-ZIP package (on the Open Packaging Conventions) describing 3D objects for manufacturing as triangle meshes [3MF Consortium 2025](../../sources/0-9/3mf-core-specification_3mfc_2025.md):
  - meshes of type "model" must be [manifold](../../glossary/m.md#manifold-mesh) and consistently oriented with outward normals;
  - a positive fill rule defines what is inside for overlapping or self-intersecting meshes;
  - the model has an explicit unit, from micron to metre, millimetre by default;
  - version 1.3 added triangle sets: named groups of triangles in a mesh that can be referenced from outside;
  - the core carries no dimensions, tolerances, datums or other PMI; extensions add materials, beam lattices, slices, production data, volumetric data, booleans and others.
- The core specification (version 1.4.0, 2025) is free under the BSD-2-Clause licence; the open reference library is [lib3mf](../../software/lib3mf.md).
- ISO/IEC 25422:2025 describes the 3MF specification suite, the core and its extensions [ISO/IEC 25422:2025](../../sources/i/iso-iec-25422_iso_2025.md).

## AMF

- ISO/ASTM 52915:2020 is the "Specification for additive manufacturing file format (AMF) Version 1.2" [ISO/ASTM 52915:2020](../../sources/i/iso-astm-52915_iso_2020.md).
  - As a joint ISO/ASTM standard, the record holds only its designation, title and edition.
- A NIST paper describes AMF as having curved triangles with recursive subdivision, materials and metadata, including a single tolerance value for the whole part tied to the subdivision accuracy [Lipman & McFarlane 2015](../../sources/m/mbe-concepts-additive-manufacturing_lipman_2015.md).
  - It lists dimensional and geometric tolerances only as possible future content.
- The AM format survey rates AMF as partial for tolerancing and not compatible with PMI [Xiao et al. 2016](../../sources/g/geometric-models-standards-am-survey_xiao_2016.md).

## Tessellation in STEP

- The AP242 practice for 3D tessellated geometry covers point sets, polylines, triangulated surface sets and tessellated solids and shells, with units set by a global unit context [CAx Implementor Forum 2019](../../sources/r/rp-tessellated-3d-geometry_caxif_2024.md):
  - it separates unstructured triangulated surface sets from [structured tessellation](../../glossary/s.md#structured-tessellation), which keeps one tessellated face, edge or vertex per exact B-rep entity;
  - structured tessellation can hold a geometric link back to the exact surface or curve; the practice recommends keeping it, so that measurement and positioning stay exact;
  - accuracy parameters (angular and chordal deviation, edge-length ratios, maximum edge length) are defined but were not yet tested;
  - tessellated [validation properties](../../glossary/v.md#validation-property) (bounding box, number of facets, area, centre point, curve length) let a receiver check the data.
- Scan results, polygon and curved-triangle tessellations, and textures are outside that practice.
- The AP242 PMI practice states that semantic PMI shall only be used when exchanging exact geometry; applying it to tessellated geometry is out of scope [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md).
- The NIST AM paper argues that because AP242 triangulated faces can reference exact surfaces, and tolerances attach to exact geometry, tessellated faces can be inspected against the tolerances associated with them [Lipman & McFarlane 2015](../../sources/m/mbe-concepts-additive-manufacturing_lipman_2015.md).
- One AP242 file may carry a precise B-rep plus tessellated [levels of detail](../../glossary/l.md#level-of-detail) of the same part [CAx Implementor Forum 2025a](../../sources/r/rp-alternative-shapes_caxif_2025.md).
- U3D, a mesh stream for [3D PDF](../../glossary/0-9.md#3d-pdf), defines no PMI entities; see [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md) [Ecma International 2007](../../sources/u/u3d-universal-3d-file-format_ecma_2007.md).

## Tolerances when only a mesh exists

- A 2019 paper maps PMI and GD&T from STEP models onto STL models of the same part, including [feature recognition](../../glossary/f.md#feature-recognition) on tessellated surface models; it was not read (paywalled) [Hallmann et al. 2019](../../sources/g/gdt-pmi-mapping-step-stl_hallmann_2019.md).
- A 2020 paper on tolerancing from STL data as a legacy problem was not read (bot wall) [Leirmo et al. 2020](../../sources/t/tolerancing-from-stl-data_leirmo_2020.md).
- ASME Y14.46 adds [region indicators](../../glossary/r.md#region-indicator) that carry tolerances on regions of an AM part; see [Product definition for additive manufacturing](additive-manufacturing-product-definition.md) [ASME Y14.46-2022](../../sources/a/asme-y14-46_asme_2022.md).
- The AM survey links the subject to [skin-model](../../glossary/s.md#skin-model) shapes for representing deviations on mesh or point-cloud geometry, and proposes a combined STEP-AM exchange concept [Xiao et al. 2016](../../sources/g/geometric-models-standards-am-survey_xiao_2016.md).
- A query-based paper argues that two models are interchangeable for a task if they answer the needed geometric queries within a stated accuracy [Hoffmann et al. 2014](../../sources/g/geometric-interoperability-queries_hoffmann_2014.md):
  - for example a polyhedral model can stand in for a NURBS model if the query tolerance is coarse enough;
  - it phrases conformance of a measured part to GD&T as queries against [tolerance zones](../../glossary/t.md#tolerance-zone), and sketches "virtual metrology";
  - it is a conceptual framework; implementing the query semantics across systems is left open.
- Voxel-based nominals go further; see [Product definition for additive manufacturing](additive-manufacturing-product-definition.md) and [Linking the definition to inspection data](definition-to-inspection-links.md):
  - one paper proposes a voxel model with tolerance voxel sets [Moroni et al. 2017](../../sources/g/gps-verification-additive-manufacturing_moroni_2017.md);
  - a Japanese standard defines a voxel format that can carry inspection results [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md).

## Where this meets the CT pipeline

- A mesh nominal can be registered and compared directly with CT surfaces; see [Registration (stage L)](../../stages/L-registration.md) and [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md).
- Mesh formats as outputs of the pipeline are on [Surface representation (stage K)](../../stages/K-surface-representation.md).

## Gaps and open questions

- How tolerances are attached when only tessellated nominal geometry exists; the two dedicated papers are blocked.
- Whether structured tessellation with links to exact faces is available in practice when a supplier sends a mesh.
- Point-cloud or reverse-engineered nominals as input are not covered by the record.

## See also

- [Product definition for additive manufacturing](additive-manufacturing-product-definition.md) — AM-specific characteristics, regions and lattices.
- [STEP application protocols](step-application-protocols.md) — exact geometry and semantic PMI in AP242.
- [Mesh and point-cloud processing](../../stages/mesh-and-point-cloud-processing.md) — mesh repair and processing in the pipeline.
- [RAW volumes and volume headers](../ct-data-formats/raw-and-volume-headers.md) — volume formats on the data side, among them VTK, which also holds meshes.

## Sources

- [3MF Consortium 2025](../../sources/0-9/3mf-core-specification_3mfc_2025.md) — 3D Manufacturing Format — Core Specification & Reference Guide
- [ASME Y14.46-2022](../../sources/a/asme-y14-46_asme_2022.md) — ASME Y14.46-2022 — Product Definition for Additive Manufacturing
- [CAx Implementor Forum 2019](../../sources/r/rp-tessellated-3d-geometry_caxif_2024.md) — Recommended Practices for 3D Tessellated Geometry
- [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md) — Recommended Practices for the Representation and Presentation of Product Manufacturing Information (PMI) (AP242)
- [CAx Implementor Forum 2025a](../../sources/r/rp-alternative-shapes_caxif_2025.md) — Recommended Practices for Alternative Shapes
- [Ecma International 2007](../../sources/u/u3d-universal-3d-file-format_ecma_2007.md) — ECMA-363 Universal 3D File Format
- [Hallmann et al. 2019](../../sources/g/gdt-pmi-mapping-step-stl_hallmann_2019.md) — Mapping of GD&T information and PMI between 3D product models in the STEP and STL format
- [Hoffmann et al. 2014](../../sources/g/geometric-interoperability-queries_hoffmann_2014.md) — Geometric interoperability via queries
- [ISO/ASTM 52915:2020](../../sources/i/iso-astm-52915_iso_2020.md) — ISO/ASTM 52915:2020 — Specification for additive manufacturing file format (AMF) Version 1.2
- [ISO/IEC 25422:2025](../../sources/i/iso-iec-25422_iso_2025.md) — ISO/IEC 25422:2025 — Information technology — 3D Manufacturing Format (3MF) specification suite
- [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md) — JIS B 9442:2019 — 3Dモデル用FAVフォーマットの仕様 (Specification of FAV format for 3D models)
- [Leirmo et al. 2020](../../sources/t/tolerancing-from-stl-data_leirmo_2020.md) — Tolerancing from STL data: A Legacy Challenge
- [lib3mf](../../software/lib3mf.md)
- [Library of Congress 2025e](../../sources/s/stl-format-description_loc_2025.md) — STL (STereoLithography) File Format Family
- [Lipman & McFarlane 2015](../../sources/m/mbe-concepts-additive-manufacturing_lipman_2015.md) — Exploring Model-Based Engineering Concepts for Additive Manufacturing
- [Moroni et al. 2017](../../sources/g/gps-verification-additive-manufacturing_moroni_2017.md) — Geometrical product specification and verification in additive manufacturing
- [Xiao et al. 2016](../../sources/g/geometric-models-standards-am-survey_xiao_2016.md) — Geometric Models and Standards for Additive Manufacturing: A Preliminary Survey

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L2 "Tessellated-only nominals and tolerances on meshes"; L3 open questions (tessellated nominals), coverage gaps, terminology (tessellation)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (tessellated-only nominals); § 3.4 "Nominal side"; § 3.7 "Voxel and mesh nominals"; § 4 blocks T05 and T07; § 5.1 tracks T05 and T07 items for P0-03; § 5.2 (T05 / T09 blocked items)
- [AREAS.md](../../../AREAS.md) — scope additions for P0-03 (tessellated-only nominals)

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: 0-9](../../glossary/0-9.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: T](../../glossary/t.md)
- [Mesh and point-cloud processing](../../stages/mesh-and-point-cloud-processing.md)
- [Product definition for additive manufacturing](additive-manufacturing-product-definition.md)
- [Registration (stage L)](../../stages/L-registration.md)
- [STEP application protocols](step-application-protocols.md)
- [Surface mesh or point cloud (data level D4)](../../data-levels/D4-surface-mesh.md)
- [Surface representation (stage K)](../../stages/K-surface-representation.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
<!-- referenced-by:end -->
