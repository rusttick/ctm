[Home](../README.md) › [Stages](README.md) › [L — Registration](L-registration.md) › Datum and best-fit alignment

# Datum and best-fit alignment

A drawing usually states where features may lie relative to [datums](../glossary/d.md#datum): reference planes, axes or points set up from real features of the part.
Aligning CT data through these datums, instead of by a [best-fit alignment](../glossary/b.md#best-fit-alignment) to the whole [CAD model](../glossary/c.md#cad-model), changes the measured deviations, and the fitting rule chosen for each datum matters too.

## In brief

- A [datum reference frame](../glossary/d.md#datum-reference-frame) (DRF) is built from up to three datums in order of precedence.
- How a datum is fitted to measured points differs between the ISO and ASME dialects of [geometric dimensioning and tolerancing](../glossary/g.md#geometric-dimensioning-and-tolerancing).
- The record holds algorithm sources only for planar datums: [constrained least-squares](../glossary/c.md#constrained-least-squares-datum-fit) fits from one [national metrology institute](../glossary/n.md#national-metrology-institute).
- No open source compares datum-based with best-fit alignment on CT data, or ISO association with the ASME default.
- No source and no open code were found for [reference point system](../glossary/r.md#reference-point-system) (RPS) or "3-2-1" alignment.
- All methods here work on points at [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md), whatever their origin, including CT surfaces.

## Datums in the standards

- ISO 5459:2024 sets out how datums and datum systems are specified; how they are verified, physically or mathematically, is outside its scope [ISO 5459:2024](../sources/i/iso-5459-datums-datum-systems_iso_2024.md).
  - Per the preview, the 2024 edition extends datums from planes, cylinders and spheres to all classes of surfaces.
  - It adds a normative annex on association for datums and one on building a datum coordinate system. Only the preview was read.
- ASME Y14.5.1-2019 gives the mathematical definitions behind ASME Y14.5 [ASME Y14.5.1-2019](../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md).
  - Public catalogue summaries say it adopts a constrained least-squares datum as the default for Y14.5-2018. The text was not read.
- The two dialects as a whole are on [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md).

## Planar datum fits

- A constrained least-squares (L₂) datum plane minimises the squared distances to the points while staying entirely outside the material [Shakarji & Srinivasan 2015](../sources/c/constrained-l2-planar-datum-establishment_shakarji_2015.md).
  - It makes contact like a physical surface plate, as the constrained L₁ definition does.
  - When the surface has a central high point or edge and would rock, it balances itself like an ordinary [least-squares fit](../glossary/l.md#least-squares-fit).
  - The cost splits into a mix of the constrained L₁ and ordinary least-squares costs; the paper gives 2D MATLAB code.
  - Planar case only; the sampling density affects the weights.
- A second paper fits the same kind of plane over the [convex hull](../glossary/c.md#convex-hull) of the sampled points [Shakarji & Srinivasan 2016](../sources/c/constrained-total-least-squares-planar-datum_shakarji_2016.md).
  - Using Gauss maps, it shows the global minimum lies near the minimising facet of the hull, so the search can be confined there.
  - It argues for full contact in stable cases and automatic balancing in rocking cases.
- A third paper treats systems of planar datums and pairs of parallel planes [Shakarji & Srinivasan 2017](../sources/c/constrained-least-squares-planes-parallel-planes-datums_shakarji_2017.md).
  - It shows the cost is convex under stated conditions and characterises the optimum.
  - Even for points in general position, a primary planar datum can touch 1, 2 or 3 points, and a secondary planar datum 1 or 2.
  - It was written at the request of the ISO and ASME committees that define digital fitting criteria. Cylinders, spheres and free-form datums are not covered.
- Median lines and planes, defined by rank order rather than by mean, are proposed as a standard way to treat outliers [Shakarji et al. 2025](../sources/m/median-lines-planes-coordinate-metrology_shakarji_2025.md).
  - The motivating cases include spurious points from CT artefacts and from optical scanning. Lines and planes only.

## Building the datum reference frame

- One paper builds a DRF from three elements: a point, a line through it, and a plane containing the line [Wu & Gu 2016](../sources/d/drf-composition-principle_wu_2016.md).
  - Rules derive these elements from the datum features and check whether a datum system is valid and complete.
  - It was not read; its summary comes from abstract [metadata](../glossary/m.md#metadata).
- One paper compares fitting rules for a DRF made of three nearly orthogonal planar datums [Berez 2026](../sources/d/drf-computational-methods-comparison_berez_2026.md).
  - Each datum was fitted by unconstrained least squares, constrained least squares (L₂) and constrained L₁.
  - Per its abstract, the choice shifted feature positions by amounts of the order of the datum features' [form error](../glossary/f.md#form-error). It was not read.

## Best fit, RPS and pose

- One CT source contrasts aligning matched point sets with best-fit alignment, and registers by ICP [Malik et al. 2008](../sources/v/variance-comparison-volumetric-industrial-ct_malik_2008.md).
- The research found no open source on RPS alignment and none comparing best-fit with datum alignment on CT data.
  Search results on this topic were mostly vendor and forum pages, which were not used.
- Pose dependence of CT results is recorded for a [hole plate](../glossary/h.md#hole-plate) ([Multi-scan fusion (stage M)](M-multi-scan-fusion.md)); no method source follows up on how pose affects DRF construction.
- A datum-constrained fine [registration](../glossary/r.md#registration) that keeps datum features fixed was found only as a blocked lead.

## Open-source tools

- No open code was found for a datum reference frame solver, ISO 5459 association or RPS alignment.
- The only code in the record is the 2D MATLAB listing in the 2015 constrained least-squares paper.

## Gaps and open questions

- ISO 5459 association against the ASME constrained least-squares default for CT-derived points: no open method source.
- Cylinders, spheres and mixed datum systems: no algorithm source in the record.
- How much datum-based and best-fit alignment differ on CT data: no source.

## See also

- [Registration (stage L)](L-registration.md) — the parent stage page.
- [Datums and datum systems](../topics/tolerancing-gdt-gps/datums-and-datum-systems.md) — datum systems in ISO and ASME, and how the fit changes the frame.
- [Differences between ISO GPS and ASME Y14.5](../topics/tolerancing-gdt-gps/iso-asme-differences.md) — where the ISO and ASME dialects differ.
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md) — datums and alignment across the pipeline.
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md) — evaluating tolerances in the datum frame.

## Sources

- [ASME Y14.5.1-2019](../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md) — ASME Y14.5.1-2019 — Mathematical Definition of Dimensioning and Tolerancing Principles
- [Berez 2026](../sources/d/drf-computational-methods-comparison_berez_2026.md) — Comparison of computational methods for establishing datum reference frames
- [ISO 5459:2024](../sources/i/iso-5459-datums-datum-systems_iso_2024.md) — ISO 5459:2024 — Geometrical product specifications (GPS) — Geometrical tolerancing — Datums and datum systems
- [Malik et al. 2008](../sources/v/variance-comparison-volumetric-industrial-ct_malik_2008.md) — Variance Comparison for Volumetric Industrial CT Data
- [Shakarji & Srinivasan 2015](../sources/c/constrained-l2-planar-datum-establishment_shakarji_2015.md) — A Constrained L2 Based Algorithm for Standardized Planar Datum Establishment
- [Shakarji & Srinivasan 2016](../sources/c/constrained-total-least-squares-planar-datum_shakarji_2016.md) — Theory and algorithm for planar datum establishment using constrained total least-squares
- [Shakarji & Srinivasan 2017](../sources/c/constrained-least-squares-planes-parallel-planes-datums_shakarji_2017.md) — Convexity and Optimality Conditions for Constrained Least-Squares Fitting of Planes and Parallel Planes to Establish Datums
- [Shakarji et al. 2025](../sources/m/median-lines-planes-coordinate-metrology_shakarji_2025.md) — Theory and Computation of Median Straight Lines and Planes in Coordinate Metrology
- [Wu & Gu 2016](../sources/d/drf-composition-principle_wu_2016.md) — The Composition Principle of the Datum Reference Frame

## Built from

- [areas/T04/digest.md](../../areas/T04/digest.md) — topic 5; gaps; cross-references (P0-02)
- [overviews/T12.md](../../overviews/T12.md) — § 2.4 row L ("Phase 0" sources); § 3.3 step 10; § 4.4 row "datums and DRF"; § 5.2
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T04; § 5.1 block T04
- [areas/T11/digest.md](../../areas/T11/digest.md) — not found as open code

<!-- referenced-by:start -->
## Referenced by

- [ASME Y14.5 and the American standards line](../topics/tolerancing-gdt-gps/asme-y14-5-system.md)
- [Datums and datum systems](../topics/tolerancing-gdt-gps/datums-and-datum-systems.md)
- [Deviation to CAD and tolerance assessment](deviation-to-cad-and-tolerance-assessment.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Fitting geometric elements](fitting-geometric-elements.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: R](../glossary/r.md)
- [Processing stages](README.md)
- [Registration (stage L)](L-registration.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md)
<!-- referenced-by:end -->
