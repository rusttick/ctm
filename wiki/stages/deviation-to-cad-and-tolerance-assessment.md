[Home](../README.md) › [Stages](README.md) › [N — Dimensional evaluation](N-dimensional-evaluation.md) › Deviation to CAD and tolerance assessment

# Deviation to CAD and tolerance assessment

After alignment, each measured point is compared with the nominal surface of the [CAD model](../glossary/c.md#cad-model), and each tolerance is checked against the points of its feature.
This needs a distance and a sign to the nominal, a way to assign points to faces, and a rule that turns a [tolerance zone](../glossary/t.md#tolerance-zone) into a measured value or a verdict.

## In brief

- The closest point on a [NURBS](../glossary/n.md#nurbs) face is found by iteration; the result depends on where the iteration starts.
- Defective meshes make the inside-or-outside sign hard; [winding numbers](../glossary/w.md#winding-number) and offset surfaces are two answers.
- NPL reports write tolerance assessment as constrained optimisation with general distance functions.
- ISO GPS gives no rule for a single value from most zone tolerances; one paper proposes a "[gauging zone](../glossary/g.md#gauging-zone)".
- At [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), conformity can be judged from [grey values](../glossary/g.md#grey-value) without a surface.
- No source defines how points are assigned to CAD faces, and no open code does it for STEP faces.

## Distance and sign to the nominal

- A [nominal–actual comparison](../glossary/n.md#nominalactual-comparison) needs the distance from each point to the nominal surface.
- For NURBS faces, one paper starts from a surface point and updates its local coordinates from the tangent vectors until the distance stops falling [Beer 2022](../sources/g/geometrical-operations-nurbs-surfaces_beer_2022.md).
  - It also covers line-surface and surface-surface intersections; it was written for analysis models, not metrology.
  - It is a local method with no robustness analysis.
- NPL reports give point-to-surface distance functions with gradients for explicit, implicit and parametric surfaces [Butler et al. 1994](../sources/a/algorithms-geometric-tolerance-assessment_butler_1994.md).
- The generalised winding number decides inside or outside even for meshes with holes, [self-intersections](../glossary/s.md#self-intersection) or duplicate parts, and for oriented [point clouds](../glossary/p.md#point-cloud) [Barill et al. 2018](../sources/f/fast-winding-numbers-soups-clouds_barill_2018.md).
  - A tree groups distant triangles into approximations, with an accuracy parameter.
  - Speed-ups up to a thousandfold were stated; on one model, 0.578 s of set-up and 3.01 µs per query against 4,080 µs for direct evaluation.
  - It needs consistently oriented normals; one stated use is giving a sign to an [unsigned distance field](../glossary/u.md#unsigned-distance-field).
- Another method builds a [signed distance](../glossary/s.md#signed-distance) field for any [triangle soup](../glossary/t.md#triangle-soup) from an offset surface around it [Xu & Barbic 2014](../sources/s/signed-distance-fields-polygon-soup_xu_2014.md).
  - [Pseudonormal](../glossary/p.md#pseudonormal) tests are needed only in a few places; the result depends on the chosen offset.
- In one CT study, deviations were measured along CAD normals inside the volume, without meshing the CT data [Malik et al. 2008](../sources/v/variance-comparison-volumetric-industrial-ct_malik_2008.md).
- When the nominal is [tessellated geometry](../glossary/t.md#tessellated-geometry), one recommended practice keeps a link from each facet to its exact CAD face, so measurement stays exact [CAx Implementor Forum 2019](../sources/r/rp-tessellated-3d-geometry_caxif_2024.md).
- Not read: NURBS point inversion (Ma & Hewitt 2003) and the angle-weighted pseudonormal sign test (Bærentzen & Aanæs).

## Assigning points to faces

- No source in the record defines how points are assigned to CAD faces, or a sign convention for point-to-face deviation.
- Open libraries compute distances to meshes only; no open code assigns points to the faces of a [STEP](../glossary/s.md#step) model.
- Detecting a feature before fitting, for example by a [Hough transform](../glossary/h.md#hough-transform), is on [Fitting geometric elements](fitting-geometric-elements.md).

## Tolerance assessment as optimisation

- An NPL report writes a tolerance specification as a parametrised curve or surface with constraints on its parameters and on the measured points [Forbes 1999](../sources/g/geometric-tolerance-assessment_forbes_1999.md).
  - Assessment becomes a feasibility problem: is there an allowed placement for which all points meet the constraints?
  - It discusses over- and under-tolerancing, ambiguous specifications, template matching and part mating by matching.
- A companion report connects such problems to standard optimisation software through objective and constraint modules [Butler et al. 1994](../sources/a/algorithms-geometric-tolerance-assessment_butler_1994.md).
  - It covers least-squares, minimax and constrained problems, multi-part assemblies and worked examples, with Matlab specifications.
- Datum alignment, which comes first, is on [Datum and best-fit alignment](datum-and-best-fit-alignment.md).

## From tolerance zone to a value

- ISO GPS specifies sizes by a dimension and most geometrical tolerances by a zone [Frizza & Balsamo 2024](../sources/m/measurand-iso-gps-verification_frizza_2024.md).
  - Dedicated standards say how to get a value only for form; for other zones ISO gives none, while ASME Y14.5.1 defines an "actual value" for many.
  - The authors propose a gauging zone with the zone's shape and datum constraints, inflated from zero width until it holds the feature; its width is the [measurand](../glossary/m.md#measurand).
  - They extend it to stacked tolerances, patterns and variable-width zones; uniqueness of the result is not proven.
- ISO 1101 states that partitioning rules and the default filter are not yet defined in GPS standards [ISO 1101:2017](../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md).
- ISO 14405-1 lets a drawing call for several kinds of size of a [feature of size](../glossary/f.md#feature-of-size), from [two-point](../glossary/t.md#two-point-size) to statistical [ISO 14405-1:2025](../sources/i/iso-14405-1-linear-sizes_iso_2025.md).
  - ASME uses Rule #1 (the [envelope requirement](../glossary/e.md#envelope-requirement)) and the actual mating envelope instead.
- The [maximum material requirement](../glossary/m.md#maximum-material-requirement) and its relatives apply only to cylinders and pairs of parallel planes [ISO 2692:2021](../sources/i/iso-2692-mmr-lmr-rpr_iso_2021.md).
- [Profile tolerances](../glossary/p.md#profile-tolerance) follow ISO 1660 [ISO 1660:2017](../sources/i/iso-1660-profile-tolerancing_iso_2017.md); patterns and [combined zones](../glossary/c.md#combined-zone) follow ISO 5458 [ISO 5458:2018](../sources/i/iso-5458-pattern-combined-specification_iso_2018.md).
- The standards themselves are described on [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md).

### Characteristics against algorithm sources and open code

| characteristic | algorithm sources | open code |
|----------------|-------------------|-----------|
| size, least squares | NIST and NPL reference algorithms | generic fits |
| size, two-point or statistical | none (leads walled) | none |
| form, [minimum zone](../glossary/m.md#minimum-zone); inscribed or circumscribed size | Chebyshev families | none |
| datums | constrained planar fits | none |
| orientation, location, [position tolerance](../glossary/p.md#position-tolerance) | optimisation formulation | none |
| profile, free form | point-to-NURBS, signed distance | signed distances |
| [runout](../glossary/r.md#runout) | none | none |
| [general tolerances](../glossary/g.md#general-tolerance) | none | none |

- For general tolerances, the record holds a project report on implicit general tolerances in 3D models, with no algorithm [Steger et al. 2025](../sources/0-9/3d-implicit-general-tolerances-din2769_steger_2025.md).

## Conformity without a surface

- One proposal stores tolerance zones as voxel sets for the minimum and maximum material in an enriched voxel model [Moroni et al. 2017](../sources/g/gps-verification-additive-manufacturing_moroni_2017.md).
  - The CT volume is compared with this nominal by normalised [mutual information](../glossary/m.md#mutual-information) after [registration](../glossary/r.md#registration).
  - On an additively made bracket (40.71 µm voxels), the value was 0.715; using it to state conformity needs further study (authors).
- A later method judges conformity from grey values against voxelised maximum- and minimum-material continua [Petrò et al. 2021](../sources/s/segmentation-free-ct-geometric-inspection_petro_2021.md).
  - It outputs a conformance statement, not a measured value; risks come from simulation on grey-value statistics of inner and outer shells.
  - It was more conservative than segment-and-compare on the case studies (as attributed).

## Nominal and characteristic inputs

- [Machine-readable](../glossary/m.md#machine-readable) [PMI](../glossary/p.md#pmi) travels only in STEP AP242 and only with exact [B-rep](../glossary/b.md#b-rep) geometry, not tessellated geometry [CAx Implementor Forum 2024](../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md) [ISO 10303-242:2025](../sources/i/iso-10303-242_iso_2025.md).
- NIST tests of GD&T in CAD systems found datum targets and hole dimensions to be frequent error sources for some systems [Lipman & Filliben 2020](../sources/t/testing-gdt-implementations-cad_lipman_2020.md).
- In a test with one part and one receiving program, 47 % of the PMI transferred and could be evaluated, 13 % transferred but could not, and 40 % only partly [Ronďoš 2023](../sources/d/drawingless-documentation-engineering_rondos_2023.md).
- [QIF](../glossary/q.md#qif) gives each characteristic a definition, a nominal, an item on the part and a measured value [Dimensional Metrology Standards Consortium 2018a](../sources/q/qif3-mbd-plan-schema_dmsc_2018.md).
- More on inputs: [CAD and PMI inputs](../topics/cad-and-pmi-inputs/README.md).

## Open-source tools

- Point-to-mesh and signed distances: [libigl](../software/libigl.md) (MPL-2.0, [copyleft](../glossary/c.md#copyleft) part GPL-3.0; also fast winding numbers), [trimesh](../software/trimesh.md) (MIT), [Open3D](../software/open3d.md) (MIT), [CloudCompare](../software/cloudcompare.md) (GPL version 2 or later), [VCGlib and MeshLab](../software/vcglib-and-meshlab.md) (GPL-3.0).
- Reading nominals and PMI: [Open CASCADE Technology](../software/open-cascade-technology.md) (LGPL-2.1 with an exception) and [pythonocc-core](../software/pythonocc-core.md) (LGPL-3.0), which wraps it.
  Also [NIST STEP File Analyzer](../software/nist-step-file-analyzer-and-viewer.md) (no licence stated), [STEPcode](../software/stepcode.md) (BSD-3-Clause) and [StepParser](../software/stepparser.md) (GPL-3.0).
- Tessellated and QIF nominals: [lib3mf](../software/lib3mf.md) (BSD-2-Clause), [qif-brep2mesh](../software/qif-brep2mesh.md) (MIT), [QIF bindings](../software/qif-bindings-and-samples.md) (BSL-1.0).
- [FreeCAD-GDT](../software/freecad-and-the-freecad-gdt-workbench.md) (LGPL-2.1) adds GD&T labels to models; it does not evaluate measurements.
- [scan2cad-deviation](../software/scan2cad-deviation.md) aligns a point cloud to a CAD mesh and computes per-point distances, but has no licence.
- Not found as open code: a GD&T zone evaluator on points or meshes, point assignment to STEP faces, and grey-value conformity.

## Gaps and open questions

- Sign conventions for point-to-face deviation and ISO 5459 association for tessellated datums: no free source found.
- Free-form minimum zone and profile tolerance on tessellated nominals at CT point density: only walled leads (interior-point, sequential quadratic programming, zone fitting, [medial axis](../glossary/m.md#medial-axis)).
- Tolerances on tessellated-only nominals: two papers were not read [Leirmo et al. 2020](../sources/t/tolerancing-from-stl-data_leirmo_2020.md) [Hallmann et al. 2019](../sources/g/gdt-pmi-mapping-step-stl_hallmann_2019.md).
- Open in the standards: SZ, CZ and CZR optionality; the measurand of zone specifications; general tolerances and rounding rules.
- ISO 14405 statistical size against ASME, and runout: no algorithm source.

## See also

- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md) — the parent stage page.
- [Fitting geometric elements](fitting-geometric-elements.md) — the fits behind size and form values.
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md) — tolerancing dialects and CAD inputs across the pipeline.
- [Decision rules and the risk of wrong decisions](../topics/uncertainty-and-conformity/decision-rules-and-conformity-risk.md) — decision rules for conformity.
- [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md) — deriving one value from a tolerance zone, and the defaults left open.
- [Geometrical tolerances and their modifiers](../topics/tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md) — profiles, patterns, combined zones and material requirements.
- [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md) — tolerances when only a mesh of the nominal exists.

## Sources

- [Barill et al. 2018](../sources/f/fast-winding-numbers-soups-clouds_barill_2018.md) — Fast Winding Numbers for Soups and Clouds
- [Beer 2022](../sources/g/geometrical-operations-nurbs-surfaces_beer_2022.md) — Algorithms for geometrical operations with NURBS surfaces
- [Butler et al. 1994](../sources/a/algorithms-geometric-tolerance-assessment_butler_1994.md) — Algorithms for geometric tolerance assessment
- [CAx Implementor Forum 2019](../sources/r/rp-tessellated-3d-geometry_caxif_2024.md) — Recommended Practices for 3D Tessellated Geometry
- [CAx Implementor Forum 2024](../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md) — Recommended Practices for the Representation and Presentation of Product Manufacturing Information (PMI) (AP242)
- [CloudCompare](../software/cloudcompare.md)
- [Dimensional Metrology Standards Consortium 2018a](../sources/q/qif3-mbd-plan-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas for the input side: QIFDocument.xsd, QIFProduct.xsd (MBD), Features.xsd, Characteristics.xsd, IntermediatesPMI.xsd, …
- [Forbes 1999](../sources/g/geometric-tolerance-assessment_forbes_1999.md) — Geometric tolerance assessment
- [FreeCAD and the FreeCAD-GDT workbench](../software/freecad-and-the-freecad-gdt-workbench.md)
- [Frizza & Balsamo 2024](../sources/m/measurand-iso-gps-verification_frizza_2024.md) — The measurand in ISO GPS verification
- [Hallmann et al. 2019](../sources/g/gdt-pmi-mapping-step-stl_hallmann_2019.md) — Mapping of GD&T information and PMI between 3D product models in the STEP and STL format
- [ISO 10303-242:2025](../sources/i/iso-10303-242_iso_2025.md) — ISO 10303-242:2025 — Industrial automation systems and integration — Product data representation and exchange — Part 242: Application protocol: Managed model-based 3D …
- [ISO 1101:2017](../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md) — ISO 1101:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and run-out
- [ISO 14405-1:2025](../sources/i/iso-14405-1-linear-sizes_iso_2025.md) — ISO 14405-1:2025 — Geometrical product specifications (GPS) — Dimensional tolerancing — Part 1: Linear sizes
- [ISO 1660:2017](../sources/i/iso-1660-profile-tolerancing_iso_2017.md) — ISO 1660:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Profile tolerancing
- [ISO 2692:2021](../sources/i/iso-2692-mmr-lmr-rpr_iso_2021.md) — ISO 2692:2021 — Geometrical product specifications (GPS) — Geometrical tolerancing — Maximum material requirement (MMR), least material requirement (LMR) and reciprocity …
- [ISO 5458:2018](../sources/i/iso-5458-pattern-combined-specification_iso_2018.md) — ISO 5458:2018 — Geometrical product specifications (GPS) — Geometrical tolerancing — Pattern and combined geometrical specification
- [Leirmo et al. 2020](../sources/t/tolerancing-from-stl-data_leirmo_2020.md) — Tolerancing from STL data: A Legacy Challenge
- [lib3mf](../software/lib3mf.md)
- [libigl](../software/libigl.md)
- [Lipman & Filliben 2020](../sources/t/testing-gdt-implementations-cad_lipman_2020.md) — Testing Implementations of Geometric Dimensioning and Tolerancing in CAD Software
- [Malik et al. 2008](../sources/v/variance-comparison-volumetric-industrial-ct_malik_2008.md) — Variance Comparison for Volumetric Industrial CT Data
- [Moroni et al. 2017](../sources/g/gps-verification-additive-manufacturing_moroni_2017.md) — Geometrical product specification and verification in additive manufacturing
- [NIST STEP File Analyzer and Viewer](../software/nist-step-file-analyzer-and-viewer.md)
- [Open CASCADE Technology](../software/open-cascade-technology.md)
- [Open3D](../software/open3d.md)
- [Petrò et al. 2021](../sources/s/segmentation-free-ct-geometric-inspection_petro_2021.md) — Conformance and nonconformance in segmentation-free X-ray computed tomography geometric inspection
- [pythonocc-core](../software/pythonocc-core.md)
- [QIF bindings and samples](../software/qif-bindings-and-samples.md)
- [qif-brep2mesh](../software/qif-brep2mesh.md)
- [Ronďoš 2023](../sources/d/drawingless-documentation-engineering_rondos_2023.md) — Bezvýkresová dokumentace ve strojírenství
- [scan2cad-deviation](../software/scan2cad-deviation.md)
- [Steger et al. 2025](../sources/0-9/3d-implicit-general-tolerances-din2769_steger_2025.md) — 3D-i-Allgemeintoleranzen: 3D-Modellierung mit impliziten Allgemeintoleranzen in Anlehnung an DIN ISO 2768-1/2 bzw
- [STEPcode](../software/stepcode.md)
- [StepParser](../software/stepparser.md)
- [trimesh](../software/trimesh.md)
- [VCGlib and MeshLab](../software/vcglib-and-meshlab.md)
- [Xu & Barbic 2014](../sources/s/signed-distance-fields-polygon-soup_xu_2014.md) — Signed Distance Fields for Polygon Soup Meshes

## Built from

- [areas/T05/digest.md](../../areas/T05/digest.md) — overview; topic 3; topic 8; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 2.4 row N (D2 cell); § 3.5 step 6; § 4.4 characteristic table and input table; § 5.2; § 5.4
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T05; § 5.1 block T05; § 5.2 line T05 / T09
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table; topics "CAD input and PMI" and "Dimensional evaluation N"; not found as open code

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](../topics/cad-and-pmi-inputs/README.md)
- [Conformity decisions across many characteristics](conformity-decisions-many-characteristics.md)
- [Differences between ISO GPS and ASME Y14.5](../topics/tolerancing-gdt-gps/iso-asme-differences.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Fitting geometric elements](fitting-geometric-elements.md)
- [Formal semantics and proposed tolerancing languages](../topics/tolerancing-gdt-gps/tolerance-semantics-and-languages.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [General tolerances](../topics/tolerancing-gdt-gps/general-tolerances.md)
- [Geometrical tolerances and their modifiers](../topics/tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: T](../glossary/t.md)
- [Glossary: W](../glossary/w.md)
- [Processing stages](README.md)
- [Sheet forming and machining defects](../topics/defects-by-material-and-process/sheet-forming-and-machining-defects.md)
- [Size tolerances and the envelope question](../topics/tolerancing-gdt-gps/size-tolerancing-and-envelope.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md)
- [Testing PMI in CAD software and exchange files](../topics/cad-and-pmi-inputs/pmi-conformance-testing.md)
- [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md)
- [Wall thickness and warpage](wall-thickness-and-warpage.md)
- [Workpiece-like reference objects and master samples](../topics/reference-objects/workpiece-like-reference-objects.md)
<!-- referenced-by:end -->
