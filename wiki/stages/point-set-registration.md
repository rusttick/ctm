[Home](../README.md) › [Stages](README.md) › [L — Registration](L-registration.md) › Point-set registration: ICP and global methods

# Point-set registration: ICP and global methods

Point-set [registration](../glossary/r.md#registration) aligns two [point clouds](../glossary/p.md#point-cloud) or meshes, for example a CT surface and a [CAD model](../glossary/c.md#cad-model), by finding the [rigid transformation](../glossary/r.md#rigid-transformation) between them.
These methods come from robotics and computer graphics; none of the sources on this page uses CT data, but they apply to any surface points, including those extracted from a CT volume.

## In brief

- [Iterative closest point](../glossary/i.md#iterative-closest-point) (ICP) alternates pairing points and computing the best rigid transformation; it needs a rough start.
- Variants differ in how points are chosen, paired, weighted and rejected, and in the error metric, such as the [point-to-plane distance](../glossary/p.md#point-to-plane-distance).
- Probabilistic forms give each point a [covariance](../glossary/c.md#covariance) or replace hard pairs with a [Gaussian mixture model](../glossary/g.md#gaussian-mixture-model).
- [Global methods](../glossary/g.md#global-registration) find the alignment without a start, by exhaustive search or from [feature](../glossary/f.md#feature-descriptor) [correspondences](../glossary/c.md#correspondence), many of them wrong.
- All of them work at [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md), or on surfaces extracted at [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md).

## Local methods

- A taxonomy splits ICP into six steps: select points, match them, weight the pairs, reject bad pairs, choose an error metric, minimise [Rusinkiewicz & Levoy 2001](../sources/i/icp-variants-efficient_rusinkiewicz_2001.md).
  - Variants of each step were compared on how fast they converge from a rough initial pose, on synthetic and scanned test scenes.
  - [Normal-space sampling](../glossary/n.md#normal-space-sampling) is introduced for nearly flat meshes with small features.
  - A combination with projection-based matching and the point-to-plane metric aligned two meshes in a few tens of milliseconds (as stated).
  - A rough initial alignment is needed; effects of noise and distortion were left to future work.
- [Generalized ICP](../glossary/g.md#generalized-icp) gives every point a covariance that models the locally flat surface around it, from its neighbours in both scans [Segal et al. 2009](../sources/g/generalized-icp_segal_2009.md).
  - The cost becomes a plane-to-plane distance weighted by both covariances; point-to-point and point-to-plane ICP are special cases.
  - It was more tolerant of wrong pairs and of the maximum match distance than standard and point-to-plane ICP on robotics laser scans (authors).
  - The planar model is a heuristic; partial overlap is handled by a distance cut-off.
- [Coherent point drift](../glossary/c.md#coherent-point-drift) needs no hard pairs [Myronenko & Song 2010](../sources/c/coherent-point-drift-registration_myronenko_2010.md).
  - The points of one set are centres of a Gaussian mixture fitted to the other set by [expectation-maximisation](../glossary/e.md#expectation-maximisation); a uniform term absorbs [outliers](../glossary/o.md#outlier).
  - Rigid, affine and [non-rigid](../glossary/n.md#non-rigid-registration) forms exist; a fast variant scales linearly with the number of points.
  - It was more accurate than the compared methods under noise, outliers and missing points (authors); the initial alignment still matters for large rotations.
- The original ICP papers (Besl and McKay 1992; Chen and Medioni 1992) and the closed-form rigid fits (Horn 1987; Arun et al. 1987) were paywalled and not read.

## Global and robust methods

- Go-ICP finds the global optimum of the point-to-point ICP cost by [branch and bound](../glossary/b.md#branch-and-bound) over rotations and translations [Yang et al. 2016](../sources/g/go-icp-global-optimal-registration_yang_2016.md).
  - Local ICP runs inside the search to tighten the bounds; a distance transform speeds up the nearest-point look-ups.
  - Run times went from seconds to minutes; one cap was located in 42 s with a distance transform.
  - Partial overlap is handled by trimming, with an inlier ratio set by the user. It is slower than local ICP.
- Fast global registration optimises a [robust cost](../glossary/r.md#robust-estimator) over a fixed set of correspondences from feature descriptors, without re-pairing [Zhou et al. 2016](../sources/f/fast-global-registration_zhou_2016.md).
  - The cost is made stricter step by step; each iteration is a small linear solve.
  - It took 0.2 s per pair on average, against tens of seconds for the [RANSAC](../glossary/r.md#ransac)-based and branch-and-bound baselines (as stated).
  - It relies on the quality of the feature correspondences.
- TEASER separates scale, rotation and translation, prunes wrong pairs, and estimates with [truncated least squares](../glossary/t.md#truncated-least-squares) [Yang et al. 2021](../sources/t/teaser-certifiable-point-cloud-registration_yang_2020.md).
  - It tolerated more than 99 % wrong correspondences in synthetic tests and ran in milliseconds on a scan-matching benchmark.
  - It is [certifiable](../glossary/c.md#certifiable-registration): it can check its own optimality, given a bound on the noise of the correct pairs; the check may fail when noise is large.

## Surveys

- A survey sorts rigid point-cloud registration into local, global and probabilistic optimisation, learned end-to-end methods, and registration across sensors [Huang et al. 2021](../sources/p/point-cloud-registration-survey_huang_2021.md).
  - Registration across sensors deals with clouds that differ in density and scale.
  - It states that learned methods depend on their training domain and that benchmarks across sensors are few.
- A 2015 review by Pomerleau et al. was paywalled and not read.

## Open-source tools

- [PCL](../software/pcl.md) (BSD-3-Clause): many ICP variants, pair estimation and rejection, normal distributions transform, feature-based initial alignment.
- [Open3D](../software/open3d.md) (MIT): ICP, generalized and coloured ICP, global registration from features, pose graphs.
- [TEASER++](../software/teaser.md) (MIT; asks for a citation), [probreg](../software/probreg.md) (MIT; coherent point drift and related methods), [KISS-ICP](../software/kiss-icp.md) (MIT).
- Author code named in papers, licence not checked: Go-ICP.
- The full tool list, with volume registration tools, is on [Registration (stage L)](L-registration.md).

## Gaps and open questions

- Not covered by the research: robust variants such as sparse or trimmed ICP from author pages, and normal distributions transform registration.
- The research holds no source that tests these methods on CT surfaces with their [edge offsets](../glossary/e.md#edge-offset) and artefacts.

## See also

- [Registration (stage L)](L-registration.md) — the parent stage page, with CT-specific registration.
- [Uncertainty of a registration](registration-uncertainty.md) — covariance of an ICP result.
- [Mesh and point-cloud processing](mesh-and-point-cloud-processing.md) — preparing point clouds and meshes before registration.

## Sources

- [Huang et al. 2021](../sources/p/point-cloud-registration-survey_huang_2021.md) — A comprehensive survey on point cloud registration
- [KISS-ICP](../software/kiss-icp.md)
- [Myronenko & Song 2010](../sources/c/coherent-point-drift-registration_myronenko_2010.md) — Point Set Registration: Coherent Point Drift
- [Open3D](../software/open3d.md)
- [PCL](../software/pcl.md)
- [probreg](../software/probreg.md)
- [Rusinkiewicz & Levoy 2001](../sources/i/icp-variants-efficient_rusinkiewicz_2001.md) — Efficient Variants of the ICP Algorithm
- [Segal et al. 2009](../sources/g/generalized-icp_segal_2009.md) — Generalized-ICP. Robotics: Science and Systems V (proceedings)
- [TEASER++](../software/teaser.md)
- [Yang et al. 2016](../sources/g/go-icp-global-optimal-registration_yang_2016.md) — Go-ICP: A Globally Optimal Solution to 3D ICP Point-Set Registration
- [Yang et al. 2021](../sources/t/teaser-certifiable-point-cloud-registration_yang_2020.md) — TEASER: Fast and Certifiable Point Cloud Registration
- [Zhou et al. 2016](../sources/f/fast-global-registration_zhou_2016.md) — Fast Global Registration

## Built from

- [areas/T04/digest.md](../../areas/T04/digest.md) — topics 1 and 2; saturation
- [overviews/T12.md](../../overviews/T12.md) — § 2.4 row L; § 3.5 step 4
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table; topic "Registration L (point/mesh)"

<!-- referenced-by:start -->
## Referenced by

- [Glossary: B](../glossary/b.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: I](../glossary/i.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: T](../glossary/t.md)
- [Processing stages](README.md)
- [Registration (stage L)](L-registration.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Uncertainty of a registration](registration-uncertainty.md)
<!-- referenced-by:end -->
