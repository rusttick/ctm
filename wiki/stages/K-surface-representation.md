[Home](../README.md) › [Stages](README.md) › K — Surface representation

# Surface representation (stage K)

Surface representation turns a CT volume, a label volume or a set of surface points into a [triangle mesh](../glossary/t.md#triangle-mesh) or a [point cloud](../glossary/p.md#point-cloud) that later steps can measure or compare with CAD.
How the mesh is built, smoothed, thinned out and repaired changes its shape, and therefore the dimensions taken from it.

Previous: [stage J (segmentation)](J-segmentation.md) · Next: [stage L (registration)](L-registration.md) · Works on: [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md) (extraction); [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md) (mesh and point operations)

## In brief

- [Marching cubes](../glossary/m.md#marching-cubes) and [marching tetrahedra](../glossary/m.md#marching-tetrahedra) build a mesh cell by cell; extended case tables guarantee a closed, [manifold mesh](../glossary/m.md#manifold-mesh).
- [Dual contouring](../glossary/d.md#dual-contouring) keeps sharp edges and corners, but needs edge crossings and [normals](../glossary/n.md#normal-vector) that a sampled volume does not give directly.
- Newer methods handle features thinner than the grid and junctions where three or more materials meet.
- At [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md), meshes and point clouds are smoothed, thinned out, repaired or rebuilt; these steps are on [Mesh and point-cloud processing](mesh-and-point-cloud-processing.md).
- No source states how extraction, smoothing, decimation or repair change diameters, [wall thicknesses](../glossary/w.md#wall-thickness) or [form errors](../glossary/f.md#form-error) of CT-derived meshes.
- Most sources come from computer graphics; none uses CT data of an industrial part.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): all D2 options on one's own reconstruction.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): all D2 options on one's own reconstruction.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): marching cubes with topology cases ([MC33](../glossary/m.md#mc33)); marching tetrahedra; dual contouring and its manifold variant; subgrid marching tetrahedra; multi-label and non-manifold interfaces; interfaces from fill fractions.
  Then the D4 operations on the resulting mesh.
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): mesh and point operations only: [Poisson surface reconstruction](../glossary/p.md#poisson-surface-reconstruction), normal estimation, [outlier](../glossary/o.md#outlier) removal and [denoising](../glossary/d.md#denoising), [smoothing](../glossary/m.md#mesh-smoothing), [decimation](../glossary/m.md#mesh-decimation), [repair](../glossary/m.md#mesh-repair).
  These apply to a mesh exported by the CT system and to any mesh made from D2. None can recover information lost between D2 and D4.

## Method families

### Marching cubes and its topology

- Marching cubes places each vertex on a cell edge where the [iso-surface](../glossary/i.md#iso-surface) crosses it.
- MC33 reduces the 256 sign patterns of a cell to 33 cases and resolves each [topological ambiguity](../glossary/t.md#topological-ambiguity) by a face test and an interior test
  [Lewiner et al. 2003](../sources/m/marching-cubes-cases-topological-guarantees_lewiner_2003.md).
  - The output is a manifold mesh without cracks for any input; run time was comparable with the classic table.
  - The guarantee holds under a [trilinear interpolation](../glossary/t.md#trilinear-interpolation) model of the cell. It says nothing about positional accuracy.
- When the corner values are uncertain, the number of possible cases in a cell and their entropy can be computed
  [Athawale et al. 2021](../sources/u/uncertainty-visualization-mc-topology-cases_athawale_2021.md).
  - Entropy marks cells and iso-values whose topology is unstable, which the [level-crossing probability](../glossary/l.md#level-crossing-probability) alone does not show (qualitative).
  - Synthetic and simulation data; Gaussian assumption for [correlated noise](../glossary/c.md#correlated-noise); no CT data.
- Marching cubes run directly on voxels is known to give spurious surface features [Huff & Poovathingal 2026](../sources/c/consistent-interface-reconstruction-fill-fractions_huff_2026.md).
  A fitted mixture model gave interface areas free of the surface-area bias that marching cubes showed on artificial data [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md).

### Marching tetrahedra

- One comparison splits each cell into 5, 6 or 24 tetrahedra and compares them with marching cubes on analytic objects and one real volume
  [Patera & Skala 2004](../sources/c/comparison-isosurface-extraction-methods_patera_2005.md).
  - Measures: error of enclosed volume and of area, symmetric [Hausdorff distance](../glossary/h.md#hausdorff-distance), RMS distance and triangle count.
  - The 5-tetrahedra split was slightly better than the 6 for volume; triangle count depended mainly on the split.
  - Tetrahedra splits approached the true volume from below, the 24-tetrahedra method from above; sphere volume error stayed within about ±0.05 % for radii of 10–100 cells.
  - The volume error of marching cubes was not computed. Only linear [interpolation](../glossary/i.md#interpolation) along edges; no noise or [partial-volume](../glossary/p.md#partial-volume-effect) model beyond one noisy sphere.

### Dual contouring and sharp features

- Dual contouring places one vertex per cell where a [quadratic error function](../glossary/q.md#quadratic-error-function) over the cell's [Hermite data](../glossary/h.md#hermite-data) is smallest [Ju et al. 2002](../sources/d/dual-contouring-hermite-data_ju_2002.md).
  - Sharp edges and corners come out without a separate feature detector.
  - An [octree](../glossary/o.md#octree) simplification with a three-part test keeps the topology, and adaptive meshes have no cracks.
  - Uniform-grid output can be non-manifold at ambiguous sign patterns. Tests used graphics models; no dimensional error analysis.
- Manifold dual contouring allows several vertices per cell, one per surface piece, so the output is always a closed 2-manifold [Schaefer et al. 2007](../sources/m/manifold-dual-contouring_schaefer_2007.md).
  - The paper proves that only manifold vertices and edges are produced, even under adaptive simplification. Graphics models only.
- A sampled CT volume gives values, not edge crossings and normals; these must come from a [sub-voxel](../glossary/s.md#sub-voxel) model of [stage I (surface determination)](I-surface-determination.md).
- [Surface nets](../glossary/s.md#surface-nets) appear only as the earlier dual method described inside the dual-contouring paper; the research holds no readable source of their own.
  [Elastic surface nets](../glossary/e.md#elastic-surface-nets) in one CT workflow are on [Surface determination (stage I)](I-surface-determination.md).

### Features below the grid spacing

- Subgrid marching tetrahedra allow any number of surface patches inside one tetrahedron, driven by integer counts of crossings along each edge
  [Baktash et al. 2026](../sources/s/subgrid-marching-tetrahedra_baktash_2026.md).
  - Thin sheets and features finer than the grid keep the right connectivity; the mesh is manifold and free of [self-intersections](../glossary/s.md#self-intersection).
  - No inside or outside is needed, so open surfaces are allowed; dual variants keep sharp features.
  - On graphics shapes at 100³ and 400³ grids, meshes were more accurate for fine features than classic marching tetrahedra at equal [resolution](../glossary/r.md#resolution) or triangle count.
  - It needs crossing data that a sampled volume does not give; the paper describes marching along edges when exact crossings are missing.

### Interfaces between several materials

- Dual contouring covers several materials with a quasi-manifold test and look-up tables [Ju et al. 2002](../sources/d/dual-contouring-hermite-data_ju_2002.md).
- One method treats a non-manifold surface as the interface between labelled regions [Chen et al. 2025](../sources/m/material-interface-generation-udf-non-manifold_chen_2025.md).
  - Regions come from an [unsigned distance field](../glossary/u.md#unsigned-distance-field); a [multi-label marching cubes](../glossary/m.md#multi-label-marching-cubes) pass extracts the interfaces; vertices are then refined.
  - It shows why marching cubes on a signed field fails at junctions and open sheets. Synthetic and learned shapes; it relies on a good distance field.
- Another builds a smooth boundary from a voxelised label structure through [fill fractions](../glossary/f.md#fill-fraction) [Huff & Poovathingal 2026](../sources/c/consistent-interface-reconstruction-fill-fractions_huff_2026.md).
  - Voxel volumes, weighted by position, give a fill fraction at each node of a coarser grid; the boundary is drawn at 50 %.
  - Surface containment errors were below 2.5 % and volume loss within 1 % of analytic solutions; 2D only, from simulation coupling.
- A survey separates fraction fields (a share of each material per voxel) from label fields (one material per voxel) [Fayolle et al. 2021](../sources/m/multi-material-volumes-modeling_fayolle_2021.md);
  more on [Multi-material interfaces](multi-material-interfaces.md).

### Output formats

- STL stores triangles with a normal but no unit and no [metadata](../glossary/m.md#metadata) [Library of Congress 2025e](../sources/s/stl-format-description_loc_2025.md); 3MF adds materials and metadata [3MF Consortium 2025](../sources/0-9/3mf-core-specification_3mfc_2025.md).
- STEP AP242 can carry [tessellated geometry](../glossary/t.md#tessellated-geometry) [CAx Implementor Forum 2019](../sources/r/rp-tessellated-3d-geometry_caxif_2024.md); PLY and E57 have archival assessments [Library of Congress 2025b](../sources/l/loc-ply-format-description_loc.md) [Library of Congress 2023a](../sources/l/loc-e57-format-description_loc.md).
  More on [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md) and [Assessing file formats for archiving](../topics/reproducibility-and-archival/archival-format-assessment.md); volume formats are on [CT data formats and metadata](../topics/ct-data-formats/README.md).

## Open-source tools

- [scikit-image](../software/scikit-image.md) (BSD-3-Clause): marching cubes in the MC33-based variant.
- [VTK](../software/vtk.md) (BSD-3-Clause): marching cubes, [flying edges](../glossary/f.md#flying-edges) (also for label volumes) and surface nets.
- [ITK](../software/itk.md) (Apache-2.0): a mesh from a binary mask. [CGAL](../software/cgal.md) (GPL-3.0-or-later or LGPL-3.0-or-later per file): meshes from labelled images.
- [libigl](../software/libigl.md) (MPL-2.0, with a GPL-3.0 part): marching cubes. [Open3D](../software/open3d.md) (MIT) has no marching cubes on volumes among its recorded functions.
- No surveyed open code for dual contouring, subgrid extraction or non-manifold multi-label extraction. Author code exists for some; licences were not read.
- Tools for D4 operations are on [Mesh and point-cloud processing](mesh-and-point-cloud-processing.md).

## Uncertainty

- What this stage can produce: the [uncertainty](../glossary/u.md#uncertainty) of the case decision per cell [Athawale et al. 2021](../sources/u/uncertainty-visualization-mc-topology-cases_athawale_2021.md).
  Level-crossing probabilities belong to [Uncertainty of the surface position](surface-position-uncertainty.md).
- Where the chain breaks: no source states the dimensional effect of extraction, smoothing, decimation or repair.
- At [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md), every contributor based on [grey values](../glossary/g.md#grey-value) is lost; only the mesh remains.

## Gaps and open questions

- The dimensional bias of each step (extraction method, smoothing, decimation, repair, point sampling) against a reference is not quantified by any source.
  The research proposes it as a follow-up area.
- Extraction that uses partial-volume fractions or probabilistic labels below [voxel size](../glossary/v.md#voxel-size) with a stated error: only simulation and graphics sources.
- Not collected or not read: multiple-material marching cubes (Wu and Sullivan 2003); the original MC33 report (Chernyaev 1995); a 2003 study of marching-cubes accuracy;
  a 2016 dual-contouring variant on tetrahedra; leads on refining marching-cubes output below voxel size.
- No readable source on surface nets.

## See also

- [Mesh and point-cloud processing](mesh-and-point-cloud-processing.md) — smoothing, decimation, repair and surfaces from points (sub-page of this stage).
- [Surface determination (stage I)](I-surface-determination.md) — where the surface points and edge crossings come from.
- [Segmentation (stage J)](J-segmentation.md) — label volumes that multi-label extraction turns into meshes.
- [Interpolation and sampling (stage H)](H-interpolation.md) — the interpolation model that decides where the iso-surface lies.
- [Uncertainty of the surface position](surface-position-uncertainty.md) — uncertainty of surface points and level-crossing probabilities.
- [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md) — STL, 3MF, AMF and AP242 tessellation, and tolerances when only a mesh exists.
- [Assessing file formats for archiving](../topics/reproducibility-and-archival/archival-format-assessment.md) — archival assessments of PLY, E57 and other point-cloud and mesh formats.
- [RAW volumes and volume headers](../topics/ct-data-formats/raw-and-volume-headers.md) — volume formats, among them VTK, which also holds meshes and points.

## Sources

- [3MF Consortium 2025](../sources/0-9/3mf-core-specification_3mfc_2025.md) — 3D Manufacturing Format — Core Specification & Reference Guide
- [Athawale et al. 2021](../sources/u/uncertainty-visualization-mc-topology-cases_athawale_2021.md) — Uncertainty visualization of the marching squares and marching cubes topology cases
- [Baktash et al. 2026](../sources/s/subgrid-marching-tetrahedra_baktash_2026.md) — Subgrid marching tetrahedra
- [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md) — A physical model for microstructural characterization and segmentation of 3D tomography data
- [CAx Implementor Forum 2019](../sources/r/rp-tessellated-3d-geometry_caxif_2024.md) — Recommended Practices for 3D Tessellated Geometry
- [CGAL](../software/cgal.md)
- [Chen et al. 2025](../sources/m/material-interface-generation-udf-non-manifold_chen_2025.md) — MIND: material interface generation from UDFs for non-manifold surface reconstruction
- [Fayolle et al. 2021](../sources/m/multi-material-volumes-modeling_fayolle_2021.md) — Modeling and Visualization of Multi-material Volumes
- [Huff & Poovathingal 2026](../sources/c/consistent-interface-reconstruction-fill-fractions_huff_2026.md) — A consistent interface reconstruction and coupling method for multiphysics simulations
- [ITK](../software/itk.md)
- [Ju et al. 2002](../sources/d/dual-contouring-hermite-data_ju_2002.md) — Dual contouring of Hermite data
- [Lewiner et al. 2003](../sources/m/marching-cubes-cases-topological-guarantees_lewiner_2003.md) — Efficient implementation of Marching Cubes' cases with topological guarantees
- [libigl](../software/libigl.md)
- [Library of Congress 2023a](../sources/l/loc-e57-format-description_loc.md) — ASTM E57 3D file format (E57) (format description fdd000563, last significant update 2023-02-06, draft status preliminary)
- [Library of Congress 2025b](../sources/l/loc-ply-format-description_loc.md) — Polygon File Format (PLY) Family (format description fdd000501, last significant update 2025-02-20, draft status preliminary)
- [Library of Congress 2025e](../sources/s/stl-format-description_loc_2025.md) — STL (STereoLithography) File Format Family
- [Open3D](../software/open3d.md)
- [Patera & Skala 2004](../sources/c/comparison-isosurface-extraction-methods_patera_2005.md) — A comparison of fundamental methods for iso-surface extraction
- [Schaefer et al. 2007](../sources/m/manifold-dual-contouring_schaefer_2007.md) — Manifold dual contouring
- [scikit-image](../software/scikit-image.md)
- [VTK](../software/vtk.md)

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row K
- [areas/T07/digest.md](../../areas/T07/digest.md) — topics 6–8; cross-stage data-level needs; gaps; proposed new area; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 2.3 row K and the "K:" source list; § 3.3 step 9; § 3.5 step 2; § 4.1 row K; § 5.2; § 5.4; § 5.5; § 6.3; § 6.4
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T07 (formats); § 5.1 block T07
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; topic "Surface extraction (K)"

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](../topics/cad-and-pmi-inputs/README.md)
- [CT data formats and metadata](../topics/ct-data-formats/README.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: H](../glossary/h.md)
- [Glossary: I](../glossary/i.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: O](../glossary/o.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: Q](../glossary/q.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: T](../glossary/t.md)
- [Glossary: U](../glossary/u.md)
- [Interpolation and sampling (stage H)](H-interpolation.md)
- [ISO 16610 profile and surface filters](iso-16610-filters.md)
- [JT, IGES and 3D PDF](../topics/cad-and-pmi-inputs/lightweight-and-legacy-cad-formats.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Mesh and point-cloud processing](mesh-and-point-cloud-processing.md)
- [Noise and resolution (stage F)](F-noise-and-resolution.md)
- [Overview](../start/overview.md)
- [Pipeline from D2, steps 8 to 14](../data-levels/pipeline-from-d2-steps-8-to-14.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [RAW volumes and volume headers](../topics/ct-data-formats/raw-and-volume-headers.md)
- [Registration (stage L)](L-registration.md)
- [Reproducibility and archival](../topics/reproducibility-and-archival/README.md)
- [Segmentation (stage J)](J-segmentation.md)
- [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md)
- [Surface determination (stage I)](I-surface-determination.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
