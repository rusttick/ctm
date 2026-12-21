[Home](../README.md) › [Stages](README.md) › [N — Dimensional evaluation](N-dimensional-evaluation.md) › Fitting geometric elements

# Fitting geometric elements

To measure a diameter or a [flatness](../glossary/f.md#flatness), software replaces the measured points of a feature by an ideal plane, circle, cylinder or other element.
The rule used for that fit — least squares, minimum zone, inscribed or circumscribed — changes the result, and some rules are hard to compute correctly.

## In brief

- Fitting criteria include least squares, two-sided and [one-sided](../glossary/o.md#one-sided-fit) minimax, smallest circumscribed and largest inscribed.
- [Least squares](../glossary/l.md#least-squares-fit) dominates in coordinate metrology: it is tractable, usually unique and well tested.
- [Chebyshev](../glossary/c.md#chebyshev-fit) (minimax) fits have costs with corners and hidden local minima; several algorithm families exist, none as open code.
- Unequal point density biases discrete least-squares fits unless the points are weighted.
- All sources use points from a [coordinate measuring machine](../glossary/c.md#coordinate-measuring-machine) or other sensors, not CT; they apply to any point set at [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md).

## Fitting criteria

- A NIST review writes each criterion as an optimisation problem on a [substitute feature](../glossary/s.md#substitute-feature) [Feng & Hopp 1991](../sources/r/review-geometric-tolerancing-theories-algorithms_feng_1991.md).
  - Criteria: least sum of distances, total least squares, two-sided minimax, one-sided minimax (the material side matters), and smallest circumscribed and largest inscribed circles, spheres and cylinders.
  - It also describes soft functional gauging, which checks points against the part's function rather than against a substitute geometry.
- Four reference cylinders are in use: [minimum zone](../glossary/m.md#minimum-zone), [minimum circumscribed](../glossary/m.md#minimum-circumscribed-fit) (MC), [maximum inscribed](../glossary/m.md#maximum-inscribed-fit) (MI) and least squares [Ravindra et al. 2007](../sources/m/minimum-zone-cylindricity-cmm-data_ravindra_2007.md).
  - The authors state that least squares overestimates [form error](../glossary/f.md#form-error) and can reject good parts.
- Software fits and open-setup gauging can disagree ("[methods divergence](../glossary/m.md#methods-divergence)"), an issue raised by an alert in 1988 [Srinivasan et al. 2012](../sources/e/enduring-appeal-ls-fitting_srinivasan_2012.md).

## Least-squares fitting

- NIST reference algorithms fit planes, lines, circles, spheres, cylinders, cones and tori by minimising squared orthogonal distances [Shakarji 1998](../sources/l/ls-fitting-nist-ats_shakarji_1998.md).
  - Planes and lines reduce to an eigenvector or [singular value decomposition](../glossary/s.md#singular-value-decomposition) (SVD) problem on the centred points.
  - Other elements use the [Levenberg-Marquardt algorithm](../glossary/l.md#levenberg-marquardt-algorithm) with normalised parameters and need a starting guess.
  - An appendix gives derivatives to check that a solution is a local minimum.
- An NPL report gives step-by-step fits for lines, planes, circles, spheres, cylinders and cones [Forbes 1991](../sources/l/least-squares-best-fit-geometric-elements_forbes_1989.md).
  - Each element has a stable parametrisation that avoids singular cases; the iteration is the [Gauss-Newton method](../glossary/g.md#gauss-newton-method).
  - Linear least-squares circles and spheres give the starting values.
- A circle fit by a full-Newton Levenberg-Marquardt variant avoids divergence and stays stable for very large radii [Abdul-Rahman & Chernov 2015](../sources/c/circle-fit-numerically-stable_abdul-rahman_2015.md).
  - It needed fewer than 10 iterations on average (7–8 in the authors' tests) and reaches machine precision.
  - The paper notes that plain Gauss-Newton fits occasionally diverge; algebraic start values make this rare but not impossible.
  - Circles only; cylinders and spheres are not treated.
- A survey gives ten reasons why least squares prevails [Srinivasan et al. 2012](../sources/e/enduring-appeal-ls-fitting_srinivasan_2012.md).
  - Among them: total least squares by SVD, usually unique solutions, speed, formal software tests at NIST and PTB, and ISO amendments that name RMS parameters.
  - The survey recommends no fit; it calls its Plücker-coordinate start values for cylinders, cones and tori unproven.

## Chebyshev, minimum-zone, inscribed and circumscribed fits

- A Chebyshev fit minimises the largest distance; for form it gives the minimum zone, whose width is the form error.
- A European project of NPL, PTB and CWI built [reference software](../glossary/r.md#reference-software) for Chebyshev fits of lines, planes, circles, spheres, cylinders and cones [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md).
  - It extends the idea to maximum-inscribed and minimum-circumscribed circles, spheres and cylinders.
  - Algorithm families: constrained optimisation, a [projection](../glossary/p.md#projection) method, a "linear" method, and combinatorial essential-subset and [convex hull](../glossary/c.md#convex-hull) methods.
  - The software was tested independently and improved after the tests; no torus and no free form.
- NIST reference algorithms for these fits use derivative-free [simulated annealing](../glossary/s.md#simulated-annealing), putting correctness before speed [Shakarji c. 2000](../sources/o/one-two-sided-fitting-algorithms-industrial-software_shakarji_2000.md).
  - Downhill methods such as Levenberg-Marquardt can stop in a local minimum of these costs.
  - The paper's comparison of industrial software is on [Reference data and testing of fitting software](fitting-software-reference-data.md).
- [Constrained least-squares](../glossary/c.md#constrained-least-squares-datum-fit) inscribed and circumscribed circles and spheres have a global algorithm [Shakarji & Srinivasan 2018](../sources/c/constrained-ls-circles-spheres-algorithms_shakarji_2018.md).
  - The optimal centre lies on the nearest- or furthest-neighbour [Voronoi diagram](../glossary/v.md#voronoi-diagram) of the points, which removes one dimension from the search.
  - Building the diagram costs O(n log n) on average; in 3D it can have O(n²) faces. Heuristics without guarantees and MATLAB code are given.
  - Cylinders and cones are not covered.
- For [straightness](../glossary/s.md#straightness) and flatness, minimum zones can be found through the [medial axis](../glossary/m.md#medial-axis) transformation [Feng & Hopp 1991](../sources/r/review-geometric-tolerancing-theories-algorithms_feng_1991.md).
- A 2D minimum-zone line can be found from the convex hull and its antipodal point pairs; the survey lists code [Srinivasan et al. 2012](../sources/e/enduring-appeal-ls-fitting_srinivasan_2012.md).
- One paper computes minimum-zone [roundness](../glossary/r.md#roundness) per section from the circle through every point triple, then combines sections for [cylindricity](../glossary/c.md#cylindricity) [Ravindra et al. 2007](../sources/m/minimum-zone-cylindricity-cmm-data_ravindra_2007.md).
  - On a 24-point data set in two planes, cylindricity matched other published methods (authors); the cost grows combinatorially.
  - Its literature section lists cylindricity methods from 1978 to 2003, among them simplex search, annealing, genetic algorithms and algebraic zone construction.
- Japanese papers of 1984 give a general minimum-zone method for straightness, flatness, roundness and cylindricity [Shimokawabe et al. 1984](../sources/m/minimum-zone-form-errors-method_shimokawabe_1984.md).
  - They compare form errors and evaluation times with least squares; only the abstracts were read.

## Finding the feature before fitting

- Cylinders can be detected in a [point cloud](../glossary/p.md#point-cloud) by a two-step [Hough transform](../glossary/h.md#hough-transform) [Rabbani & van den Heuvel 2005](../sources/h/hough-transform-cylinders-point-clouds_rabbani_2005.md).
  - Each point's [normal](../glossary/n.md#normal-vector) votes for a great circle on the Gaussian sphere, which gives candidate axis directions.
  - Points are then projected along the axis, and a second vote finds centre and radius; found points are removed and the search repeats.
  - Tested on laser scans of pipework, not CT; results depend on the quality of the normals.
- The survey also reviews [filtering](../glossary/f.md#filtering), partitioning, [registration](../glossary/r.md#registration) and resampling of dense free-form data before fitting [Srinivasan et al. 2012](../sources/e/enduring-appeal-ls-fitting_srinivasan_2012.md).

## Sampling and point density

- The survey defines least squares for continuous curves and surface patches as an integral [Srinivasan et al. 2012](../sources/e/enduring-appeal-ls-fitting_srinivasan_2012.md).
  - Sampling with unequal density makes discrete fits converge to the wrong result unless the points are weighted by area.
- For roundness from a minimum-zone program, [uncertainty](../glossary/u.md#uncertainty) falls as the number of points grows [Kusojin et al. 1984](../sources/r/roundness-uncertainty-number-of-points_kusojin_1984.md).
  - For a shape with a single highest harmonic M, N = 2.2 M / √G points are needed for a [target uncertainty](../glossary/t.md#target-uncertainty) G (from the abstract only).
- CT-specific effects, such as dense and non-uniform points from a surface mesh, enter the record only through these general sampling papers.

## Open-source tools

- No open library for minimum-zone, Chebyshev or one-sided fitting was found; the NIST reference algorithms exist only as papers.
- Plain least-squares fits exist in general libraries, for example the sphere and plane fitting dialogs of [CloudCompare](../software/cloudcompare.md) (GPL version 2 or later).
- Code listings in papers: a total least-squares line and a minimum-zone line in MATLAB [Srinivasan et al. 2012](../sources/e/enduring-appeal-ls-fitting_srinivasan_2012.md); constrained inscribed and circumscribed circles and spheres [Shakarji & Srinivasan 2018](../sources/c/constrained-ls-circles-spheres-algorithms_shakarji_2018.md).

## Gaps and open questions

- Chebyshev fits of cones and tori: not found.
- An interior-point minimum-zone method for spheres, cylinders and cones (Forbes 2013) was walled.
- Effect of CT point density and voxel noise on any of these fits: no source.
- Lukacs et al. 1998 on least-squares fits of spheres, cylinders, cones and tori for [segmentation](../glossary/s.md#segmentation): lead only, not read.

## See also

- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md) — the parent stage page.
- [Reference data and testing of fitting software](fitting-software-reference-data.md) — how fitting software is tested, and how industrial software fared.
- [Datum and best-fit alignment](datum-and-best-fit-alignment.md) — constrained least-squares fits of datum planes.
- [Deviation to CAD and tolerance assessment](deviation-to-cad-and-tolerance-assessment.md) — using fitted features to judge tolerances.
- [Size tolerances and the envelope question](../topics/tolerancing-gdt-gps/size-tolerancing-and-envelope.md) — kinds of size, and the envelope against independency.
- [The ISO GPS system and its concepts](../topics/tolerancing-gdt-gps/gps-system-and-concepts.md) — the GPS operator model, features and characteristics.

## Sources

- [Abdul-Rahman & Chernov 2015](../sources/c/circle-fit-numerically-stable_abdul-rahman_2015.md) — Fast and numerically stable circle fit
- [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md) — Chebyshev best-fit geometric elements
- [CloudCompare](../software/cloudcompare.md)
- [Feng & Hopp 1991a](../sources/r/review-geometric-tolerancing-theories-algorithms_feng_1991.md) — A Review of Current Geometric Tolerancing Theories and Inspection Data Analysis Algorithms
- [Forbes 1991](../sources/l/least-squares-best-fit-geometric-elements_forbes_1989.md) — Forbes, A.B. (1991, revised ed. of the April 1989 report). Least-squares best-fit geometric elements. NPL Report DITC 140/89 (Crown copyright; ISSN 0262-5369).
- [Kusojin et al. 1984](../sources/r/roundness-uncertainty-number-of-points_kusojin_1984.md) — Relation between the number of measured points and the uncertainty of the estimated roundness
- [Rabbani & van den Heuvel 2005](../sources/h/hough-transform-cylinders-point-clouds_rabbani_2005.md) — Efficient Hough transform for automatic detection of cylinders in point clouds
- [Ravindra et al. 2007](../sources/m/minimum-zone-cylindricity-cmm-data_ravindra_2007.md) — Evaluation of form errors in cylindrical features using coordinate measurement data
- [Shakarji & Srinivasan 2018](../sources/c/constrained-ls-circles-spheres-algorithms_shakarji_2018.md) — On Algorithms and Heuristics for Constrained Least-Squares Fitting of Circles and Spheres to Support Standards
- [Shakarji 1998](../sources/l/ls-fitting-nist-ats_shakarji_1998.md) — Least-Squares Fitting Algorithms of the NIST Algorithm Testing System
- [Shakarji c. 2000](../sources/o/one-two-sided-fitting-algorithms-industrial-software_shakarji_2000.md) — Shakarji, C.M. (c. 2000; year not printed, latest reference 1998). Evaluation of one- and two-sided geometric fitting algorithms in industrial software. NIST sh
- [Shimokawabe et al. 1984](../sources/m/minimum-zone-form-errors-method_shimokawabe_1984.md) — Evaluation of form errors by minimum zone method
- [Srinivasan et al. 2012](../sources/e/enduring-appeal-ls-fitting_srinivasan_2012.md) — On the Enduring Appeal of Least-Squares Fitting in Computational Coordinate Metrology

## Built from

- [areas/T05/digest.md](../../areas/T05/digest.md) — overview; topics 1, 2 and 4; gaps; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 3.5 step 6; § 4.4 rows on size and form; § 5.3 row on minimum zone
- [areas/T11/digest.md](../../areas/T11/digest.md) — topic "Dimensional evaluation N"; not found as open code

<!-- referenced-by:start -->
## Referenced by

- [Deviation to CAD and tolerance assessment](deviation-to-cad-and-tolerance-assessment.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Disagreements between sources, and key years](../about/source-disagreements-and-key-years.md)
- [Formal semantics and proposed tolerancing languages](../topics/tolerancing-gdt-gps/tolerance-semantics-and-languages.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: H](../glossary/h.md)
- [Glossary: L](../glossary/l.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: O](../glossary/o.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: V](../glossary/v.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Processing stages](README.md)
- [Propagating uncertainty through point clouds and fitted features](point-cloud-uncertainty-propagation.md)
- [Reference data and testing of fitting software](fitting-software-reference-data.md)
- [Size tolerances and the envelope question](../topics/tolerancing-gdt-gps/size-tolerancing-and-envelope.md)
- [Statistical and population tolerancing](../topics/tolerancing-gdt-gps/statistical-tolerancing.md)
- [The ISO GPS system and its concepts](../topics/tolerancing-gdt-gps/gps-system-and-concepts.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md)
<!-- referenced-by:end -->
