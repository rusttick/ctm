[Home](../README.md) › [Stages](README.md) › [K — Surface representation](K-surface-representation.md) › Mesh and point-cloud processing

# Mesh and point-cloud processing

Once a CT surface exists as a [triangle mesh](../glossary/t.md#triangle-mesh) or a [point cloud](../glossary/p.md#point-cloud), it is often cleaned before measurement: stray points removed, noise smoothed, triangles thinned out, holes closed.
Each of these steps moves the surface, and the research found no source that states by how much for a CT-derived part.

## In brief

- These operations work at [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): on a surface exported by the CT system or on a mesh made from a volume.
- Surfaces can be rebuilt from points with their [normals](../glossary/n.md#normal-vector), for example by [screened Poisson reconstruction](../glossary/p.md#poisson-surface-reconstruction).
- [Mesh smoothing](../glossary/m.md#mesh-smoothing) removes noise but tends to shrink the model and blur features.
- [Mesh decimation](../glossary/m.md#mesh-decimation) by [quadric error](../glossary/q.md#quadric-error-metric) keeps an error estimate per vertex, not a guaranteed bound.
- [Mesh repair](../glossary/m.md#mesh-repair) makes a mesh [watertight](../glossary/w.md#watertight) and [manifold](../glossary/m.md#manifold-mesh), usually trading closeness to the input against guarantees.
- All sources are from graphics or laser scanning; none reports a dimensional error on CT data.

## Surfaces from points

- A survey sorts reconstruction methods by the flaws they tolerate in the data, by the prior they assume, and by the output they give [Berger et al. 2017](../sources/s/survey-surface-reconstruction-point-clouds_berger_2017.md).
  - Flaws: uneven sampling, noise, [outliers](../glossary/o.md#outlier), misalignment and missing data.
  - Priors: smooth surfaces, smooth volumes, geometric primitives, global regularities, learned priors.
  - It states which families need oriented normals, which tolerate outliers, and which pass through the points or only approximate them.
  - It addresses geometry, not metrological error.
- A benchmark scans known shapes synthetically and measures geometric and topological error [Sulzer et al. 2023](../sources/s/survey-benchmark-surface-reconstruction-point-clouds_sulzer_2023.md).
  - Learned methods gave better surfaces when trained and tested on points of matching character.
  - Classical methods were more robust to the varied flaws of real scans; learned methods were sensitive to a change of data.
- Screened Poisson reconstruction builds a watertight surface from oriented points by solving a Poisson equation on an adaptive [octree](../glossary/o.md#octree)
  [Kazhdan & Hoppe 2013](../sources/s/screened-poisson-surface-reconstruction_kazhdan_2013.md).
  - The screening term pulls the surface through the input points, sharpening it without amplifying noise. The solver is linear in the number of points.
  - On a laser scan of a statue (11.4M points, octree depth 10), it made 6.8–6.9M triangles in 230–272 s, with a better fit than without screening.
  - It needs oriented normals; noise and outliers affect the result.
- A probabilistic variant that adds a variance field is on [Uncertainty of the surface position](surface-position-uncertainty.md) [Sellán & Jacobson 2022](../sources/s/stochastic-poisson-surface-reconstruction_sellan_2022.md).

## Normals

- The classical estimate fits a plane to each neighbourhood by [PCA plane fitting](../glossary/p.md#pca-plane-fitting); a fixed neighbourhood size trades noise robustness against rounding off sharp features
  [Ben-Shabat & Gould 2020](../sources/d/deepfit-surface-fitting-weighted-least-squares_ben-shabat_2020.md).
- DeepFit instead fits a polynomial surface ([jet fitting](../glossary/j.md#jet-fitting)) by weighted least squares, with per-point weights learned by a network.
  - On a graphics shape set with added noise, it had the lowest normal error for no, low and medium noise and for uneven density.
  - It came a close second at high noise and with striped occlusion; classical methods stayed competitive at the higher noise levels.
  - Training data: the shape set's training shapes with added noise; ground-truth normals are needed. No CT data.

## Outliers and point denoising

- A survey of learned point-cloud [denoising](../glossary/d.md#denoising) sorts methods by supervision and by principle: moving points, following a score field, removing outliers then refining, or rebuilding
  [Wang et al. 2025](../sources/d/deep-learning-point-cloud-denoising-survey_wang_2025.md).
  - It notes classical statistical outlier removal as one step inside some pipelines.
  - Known failure modes are over-smoothing and outliers left after denoising.
  - Supervised methods need pairs of clean and noisy clouds; unsupervised ones do not. Benchmarks use synthetic noise; no CT or metrology evaluation.
- Measures such as the [Chamfer distance](../glossary/c.md#chamfer-distance) and point-to-mesh distance score the results.

## Smoothing

- A survey of mesh denoising names four recurring problems: loss of shallow features, over-sharpening, [volume shrinkage](../glossary/v.md#volume-shrinkage), and normals that disagree with vertex updates
  [Chen et al. 2022](../sources/m/mesh-denoising-geometric-learning-survey_chen_2022.md).
  - It covers optimisation-based, filter-based and learned methods, with a benchmark.
  - It shows that smoothing the same in all directions shrinks the model and blurs features, and which families aim to keep volume or features.
  - Graphics models with synthetic or scanner noise; no CT noise and no dimensional evaluation. Learned methods need pairs of noisy and clean meshes.
- Open item: a widely cited 1995 paper on smoothing without shrinkage was reinstated after an exclusion and still waits to be recorded as an entry.

## Decimation

- Quadric decimation repeatedly merges pairs of vertices [Garland & Heckbert 1997](../sources/s/surface-simplification-quadric-error-metrics_garland_1997.md).
  - Each vertex carries a 4 × 4 matrix that sums squared distances to the planes of its faces; the merged vertex goes where the summed error is smallest.
  - Merging unconnected pairs can join separate parts, and non-manifold models are accepted.
  - The error is an estimate per vertex, not a guaranteed [Hausdorff distance](../glossary/h.md#hausdorff-distance) bound. Topology is not kept by default; boundaries need extra planes.
  - On 1997 hardware it reduced 70,000 faces to 100 in 15 s. No statement on dimensional accuracy.
- [Dual contouring](../glossary/d.md#dual-contouring) includes an octree simplification with a test that keeps topology [Ju et al. 2002](../sources/d/dual-contouring-hermite-data_ju_2002.md); see [Surface representation (stage K)](K-surface-representation.md).

## Repair

- A survey classifies mesh [defects](../glossary/d.md#defect) by the process that made the mesh and by what the next step needs [Attene et al. 2013](../sources/p/polygon-mesh-repairing-application-perspective_attene_2013.md).
  - Defects: holes, gaps, [self-intersections](../glossary/s.md#self-intersection), degenerate and non-manifold elements, and wrong topology.
  - Repairs are local (on the surface) or global (through a volume); guarantees are often traded against fidelity to the input.
  - Meshes from iso-surfacing are among the inputs considered. Guaranteed minimally invasive repair is listed as open.
- ManifoldPlus turns any [triangle soup](../glossary/t.md#triangle-soup) into a watertight, orientable manifold mesh [Huang et al. 2020](../sources/m/manifoldplus-watertight-manifold-triangle-soups_huang_2020.md).
  - Faces between occupied and empty cells of an octree are extracted at a chosen [resolution](../glossary/r.md#resolution); vertices are then projected back onto the input mesh.
  - It handles double surfaces, open boundaries, self-intersections and parts of zero volume; an optional step keeps sharp features.
  - The voxel step limits fidelity below its resolution unless the [projection](../glossary/p.md#projection) recovers it. Tests used graphics models, not scans.
- Open item: MeshFix, a repair tool, was excluded and later re-admitted in principle; its licence has not been verified.

## Open-source tools

- [Open3D](../software/open3d.md) (MIT): Poisson reconstruction, ball pivoting, alpha shapes, quadric decimation, smoothing, normal estimation, statistical and radius outlier removal.
- [VTK](../software/vtk.md) (BSD-3-Clause): quadric and other decimation, windowed-sinc smoothing, mesh cleaning, hole filling.
- [CGAL](../software/cgal.md) (GPL-3.0-or-later or LGPL-3.0-or-later per file): Poisson and other reconstruction, mesh repair, hole filling, remeshing, edge-collapse simplification, outlier removal, normals.
- Also listed for D4 surfaces: [PCL](../software/pcl.md) (BSD-3-Clause), [trimesh](../software/trimesh.md) (MIT), [libigl](../software/libigl.md) (MPL-2.0, with a GPL-3.0 part),
  [VCGlib and MeshLab](../software/vcglib-and-meshlab.md) and [PyMeshLab](../software/pymeshlab.md) (GPL-3.0), [CloudCompare](../software/cloudcompare.md) (GPL version 2 or later). Their survey entries record mainly [registration](../glossary/r.md#registration) and evaluation functions.
- Author code with unread licences: ManifoldPlus and the reconstruction benchmark.

## Gaps and open questions

- No source states how smoothing, decimation, repair, normal estimation or point sampling change diameters, [wall thicknesses](../glossary/w.md#wall-thickness) or [form errors](../glossary/f.md#form-error) of CT-derived surfaces.
- Not collected: decimation with true error bounds, mesh-to-mesh error tools of the Metro type, and the statistical outlier-removal papers themselves.
- No source quantifies CT [uncertainty](../glossary/u.md#uncertainty) from a mesh alone.

## See also

- [Surface representation (stage K)](K-surface-representation.md) — the parent stage page with mesh extraction from volumes.
- [Uncertainty of the surface position](surface-position-uncertainty.md) — the stochastic Poisson variant and other surface uncertainty.
- [Registration (stage L)](L-registration.md) — aligning meshes and point clouds with CAD.
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md) — measuring on the processed surface.
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md) — the data level these operations work on.
- [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md) — meshes as nominals, and tolerances on meshes.

## Sources

- [Attene et al. 2013](../sources/p/polygon-mesh-repairing-application-perspective_attene_2013.md) — Polygon mesh repairing: an application perspective
- [Ben-Shabat & Gould 2020](../sources/d/deepfit-surface-fitting-weighted-least-squares_ben-shabat_2020.md) — DeepFit: 3D surface fitting via neural network weighted least squares
- [Berger et al. 2017](../sources/s/survey-surface-reconstruction-point-clouds_berger_2017.md) — A survey of surface reconstruction from point clouds
- [CGAL](../software/cgal.md)
- [Chen et al. 2022](../sources/m/mesh-denoising-geometric-learning-survey_chen_2022.md) — Geometric and learning-based mesh denoising: a comprehensive survey
- [CloudCompare](../software/cloudcompare.md)
- [Garland & Heckbert 1997](../sources/s/surface-simplification-quadric-error-metrics_garland_1997.md) — Surface simplification using quadric error metrics
- [Huang et al. 2020](../sources/m/manifoldplus-watertight-manifold-triangle-soups_huang_2020.md) — ManifoldPlus: a robust and scalable watertight manifold surface generation method for triangle soups
- [Ju et al. 2002](../sources/d/dual-contouring-hermite-data_ju_2002.md) — Dual contouring of Hermite data
- [Kazhdan & Hoppe 2013](../sources/s/screened-poisson-surface-reconstruction_kazhdan_2013.md) — Screened Poisson surface reconstruction
- [libigl](../software/libigl.md)
- [Open3D](../software/open3d.md)
- [PCL](../software/pcl.md)
- [PyMeshLab](../software/pymeshlab.md)
- [Sellán & Jacobson 2022](../sources/s/stochastic-poisson-surface-reconstruction_sellan_2022.md) — Stochastic Poisson Surface Reconstruction
- [Sulzer et al. 2023](../sources/s/survey-benchmark-surface-reconstruction-point-clouds_sulzer_2023.md) — A survey and benchmark of automatic surface reconstruction from point clouds
- [trimesh](../software/trimesh.md)
- [VCGlib and MeshLab](../software/vcglib-and-meshlab.md)
- [VTK](../software/vtk.md)
- [Wang et al. 2025](../sources/d/deep-learning-point-cloud-denoising-survey_wang_2025.md) — A survey of deep learning-based point cloud denoising

## Built from

- [areas/T07/digest.md](../../areas/T07/digest.md) — topics 7–8; cross-stage data-level needs; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 2.3 row K; § 3.5 step 2 and the "Loses" line; § 3.5 step 8 (mesh alone); § 4.1 row K; § 5.4; § 6.3; § 6.4
- [areas/T10/digest.md](../../areas/T10/digest.md) — topic "Surface extraction (K)"
- [STATUS.md](../../STATUS.md) — "Open items" (MeshFix; reinstated T07 items)

<!-- referenced-by:start -->
## Referenced by

- [Glossary: C](../glossary/c.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: J](../glossary/j.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: O](../glossary/o.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: Q](../glossary/q.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: T](../glossary/t.md)
- [Glossary: V](../glossary/v.md)
- [Glossary: W](../glossary/w.md)
- [ISO 16610 profile and surface filters](iso-16610-filters.md)
- [Point-set registration: ICP and global methods](point-set-registration.md)
- [Processing stages](README.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Surface representation (stage K)](K-surface-representation.md)
- [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md)
<!-- referenced-by:end -->
