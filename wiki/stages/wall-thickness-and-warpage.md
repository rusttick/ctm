[Home](../README.md) › [Stages](README.md) › [N — Dimensional evaluation](N-dimensional-evaluation.md) › Wall thickness and warpage

# Wall thickness and warpage

[Wall thickness](../glossary/w.md#wall-thickness) is the distance across the material at each point of a part, and [warpage](../glossary/w.md#warpage) is how far a part has bent away from its nominal shape.
CT can measure both over the whole part, but each has several definitions, and they give different numbers for the same data.

## In brief

- On meshes, thickness is defined by an inward ray or by the [maximum inscribed sphere](../glossary/m.md#maximum-inscribed-sphere); each fails in known places.
- [Medial axis](../glossary/m.md#medial-axis), [shape diameter function](../glossary/s.md#shape-diameter-function) and voxel or distance-field methods are further definitions.
- Thickness is the one evaluation topic with methods on voxel grids ([D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md)) as well as on meshes ([D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md)).
- No read source compares the definitions on CT data, and none gives an [uncertainty](../glossary/u.md#uncertainty) model for CT wall thickness.
- Warpage has been reduced to single-number metrics of the deviation from CAD; deviations along the normal fail for large distortions.

## Definitions of thickness

- A literature review in a 2026 preprint maps the definitions on tessellated models and their failure modes [Baltadouros & Duflou 2026](../sources/p/process-aware-thickness-analysis-cad_baltadouros_2026.md).
  - Ray method: cast a ray inward along the normal to the first opposite surface. It is ambiguous when walls are not parallel and spuriously large where nothing lies opposite.
  - Sphere method: the diameter of the largest sphere inside the material that touches the point. It is tied to the medial axis and underestimates near convex edges and corners.
  - Voxel and distance-field methods: memory-heavy, with discretisation error in thin regions.
- The same paper uses sphere thickness for moulding rules and ray casting for milling rules, on STL and [STEP](../glossary/s.md#step) models.
  - Case studies on a moulded and a milled part (a 50,000-triangle mesh for milling); no accuracy benchmark and no CT data.
- A second paper compares thickness families on [triangle meshes](../glossary/t.md#triangle-mesh) [Cabiddu & Attene 2017](../sources/e/epsilon-shapes-thin-features_cabiddu_2017.md).
  - The medial axis transform is the reference, but costly and sensitive to noise on meshes.
  - The shape diameter function averages rays cast in a cone; it depends on the number of rays and behaves unexpectedly near extremities.
  - The paper's own [epsilon-shapes](../glossary/e.md#epsilon-shape) find parts thinner than a threshold, both in the object and in the space around it, such as narrow gaps.
  - It can also thicken those parts; execution times grow with mesh size.
- One paper contrasts the sphere method with the drawing definition: the distance between opposite parallel faces [Inui et al. 2016](../sources/s/shrinking-sphere-thickness-3d-objects_inui_2016.md).

## Shrinking sphere on meshes

- The [shrinking sphere](../glossary/s.md#shrinking-sphere) algorithm starts from a large enough sphere at a surface point [Inui et al. 2016](../sources/s/shrinking-sphere-thickness-3d-objects_inui_2016.md).
  - It repeatedly replaces the sphere by the one set by the most constraining polygon, until the radius barely changes.
  - An axis-aligned bounding-box tree picks the candidate polygons; a GPU tests them in parallel.
- Results on five meshes of 17,970 to 1,972,196 polygons (Core i7, 32 GB, GTX-980):
  - 2.78 to 4.90 iterations per point on average; bisection needed 4.2 times more on the largest model.
  - CPU 1.57–1542 s against GPU 0.93–339 s, so the GPU was 1.7 to 4.9 times faster.
- The authors' GPU code was not released.

## Local thickness on voxel volumes

- [Local thickness](../glossary/l.md#local-thickness) at a point is the radius of the largest sphere that fits inside the object and contains the point [Dahl & Dahl 2023](../sources/f/fast-local-thickness_dahl_2023.md).
- The usual algorithm dilates a distance field with spheres of growing radius, and scales badly (as stated):
  - a 512³ volume that takes 1 s would take 4.5 h at 2048³ and 24 days at 4096³.
- The fast algorithm dilates repeatedly with a radius-one element, only where needed, with optional down- and up-scaling.
  - Its dilation is polygonal, not exactly spherical.
  - It was checked against exact 2D ground truth, and in 3D against [BoneJ](../software/bonej.md) and [PoreSpy](../software/porespy.md); it was equal or better in accuracy and much faster.
  - In one example run it took tenths of a second against 186 s for the usual algorithm. No 3D ground truth was available.
- It comes from bone micro-CT, but the definition is purely geometric.
- It needs a binary volume, so [segmentation](../glossary/s.md#segmentation) comes first.

## Warpage

- Warpage is usually reported as the largest deviation between nominal and scan; one paper proposes single-number metrics so that statistics can be applied [Martin et al. 2021](../sources/w/warpage-metrics-composite-components_martin_2021.md).
  - Four metrics take the mean absolute deviation over the whole part or regions of interest, using all vertices or a subset.
  - A fifth, the "vector resultant", uses feature point pairs picked by hand; it is slow.
- Scans were aligned to CAD by [iterative closest point](../glossary/i.md#iterative-closest-point) [best-fit alignment](../glossary/b.md#best-fit-alignment) restricted to the least-warped central region.
- Deviation was computed at each mesh vertex along the surface normal.
  - This fails (null distances) or loses detail when distortions are large or not along the normal.
- Test parts were long-fibre thermoplastic composite seat backs of 540 × 480 × 98 mm and about 3 mm wall, scanned by a laser line probe, not CT.
  - Mould temperatures of 100 and 150 °C (ten parts each) showed no detectable warpage difference (t-test).
- How alignment choices move deviations is covered on [Registration (stage L)](L-registration.md).

## Open-source tools

- Voxel volumes: [localthickness](../software/localthickness.md) (GPL-3.0), [ITK Thickness3D](../software/itk-thickness3d.md) (Apache-2.0; skeleton-based medial thickness, algorithm text not read), [BoneJ](../software/bonej.md) (BSD-2-Clause), [PoreSpy](../software/porespy.md) (MIT).
- Meshes: the shape diameter function in [libigl](../software/libigl.md) (MPL-2.0, [copyleft](../glossary/c.md#copyleft) part GPL-3.0).
- Author code named in a paper, licence not checked: Process-Aware-Thickness-Analyzer.
- No open warpage or flatness-deviation tool for CT meshes was found.

## Gaps and open questions

- An open benchmark of ray, sphere and medial-axis thickness on CT-derived data: none found.
- An uncertainty model for CT wall thickness: none found; candidate papers (a 2025 paper on additively made hollow lattices; DGZfP and NDT.net items) were blocked.
- The original local-thickness papers (Hildebrand & Rüegsegger 1997; Dougherty & Kunzelmann 2007) were not read.
- Warpage on the [defect](../glossary/d.md#defect) side is covered under [stage O (defects, voids and fill)](O-defects-voids-fill.md).

## See also

- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md) — the parent stage page.
- [Deviation to CAD and tolerance assessment](deviation-to-cad-and-tolerance-assessment.md) — the deviations that warpage metrics summarise.
- [Segmentation (stage J)](J-segmentation.md) — the binary volumes that local thickness needs.
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md) — porosity and other interior measures from the same tools.
- [Tolerancing specific to manufacturing processes](../topics/tolerancing-gdt-gps/process-specific-tolerancing.md) — tolerancing for castings, mouldings and other processes, where wall thickness recurs.
- [Polymer and elastomer moulding defects](../topics/defects-by-material-and-process/polymer-and-elastomer-moulding-defects.md) — warpage and other moulding defects.
- [Sheet forming and machining defects](../topics/defects-by-material-and-process/sheet-forming-and-machining-defects.md) — springback modes of formed sheet parts.

## Sources

- [Baltadouros & Duflou 2026](../sources/p/process-aware-thickness-analysis-cad_baltadouros_2026.md) — Process-Aware Thickness Analysis in CAD Models using Hybrid Geometric Methods
- [BoneJ](../software/bonej.md)
- [Cabiddu & Attene 2017](../sources/e/epsilon-shapes-thin-features_cabiddu_2017.md) — Epsilon-shapes: characterizing, detecting and thickening thin features in geometric models
- [Dahl & Dahl 2023](../sources/f/fast-local-thickness_dahl_2023.md) — Fast Local Thickness
- [Inui et al. 2016](../sources/s/shrinking-sphere-thickness-3d-objects_inui_2016.md) — Shrinking sphere: A parallel algorithm for computing the thickness of 3D objects
- [ITK Thickness3D](../software/itk-thickness3d.md)
- [libigl](../software/libigl.md)
- [localthickness](../software/localthickness.md)
- [Martin et al. 2021](../sources/w/warpage-metrics-composite-components_martin_2021.md) — Quantitative Characterization of Warpage for Composite Components
- [PoreSpy](../software/porespy.md)

## Built from

- [areas/T05/digest.md](../../areas/T05/digest.md) — overview; topics 3 and 7; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 2.4 row N (D2 cell); § 3.3 step 13; § 4.4 row on wall thickness; § 5.2; § 5.4
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T05 (warpage)
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table; not found as open code
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table (BoneJ, PoreSpy)

<!-- referenced-by:start -->
## Referenced by

- [Composite defects](../topics/defects-by-material-and-process/composite-defects.md)
- [Defect type coverage](../threads/defect-type-coverage.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Disagreements between sources, and key years](../about/source-disagreements-and-key-years.md)
- [Fibre orientation and length](fibre-orientation-and-length.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: L](../glossary/l.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: W](../glossary/w.md)
- [Per-cavity, per-tool and per-site practice](../topics/first-article-inspection/fai-per-cavity-tool-and-site.md)
- [Polymer and elastomer moulding defects](../topics/defects-by-material-and-process/polymer-and-elastomer-moulding-defects.md)
- [Pore and void measures](pore-and-void-measures.md)
- [Processing stages](README.md)
- [Sheet forming and machining defects](../topics/defects-by-material-and-process/sheet-forming-and-machining-defects.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing specific to manufacturing processes](../topics/tolerancing-gdt-gps/process-specific-tolerancing.md)
<!-- referenced-by:end -->
