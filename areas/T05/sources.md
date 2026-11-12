### ls-fitting-nist-ats_shakarji_1998
- cite: Shakarji, C.M. (1998). Least-Squares Fitting Algorithms of the NIST Algorithm Testing System. J. Res. Natl. Inst. Stand. Technol. 103(6):633-641. doi:10.6028/jres.103.043
- lang: en
- type: journal
- tier: T1
- copyright: PD (NIST author, US government work)
- read-copy: https://nvlpubs.nist.gov/nistpubs/jres/103/6/j36sha.pdf (publisher/NIST version; library/ls-fitting-nist-ats_shakarji_1998.pdf/.txt)
- found: 2026-11-12 WebSearch "Shakarji Least-squares fitting algorithms NIST algorithm testing system"
- areas: T05 (also P0-07 reference-software theme, T04, T01)
- stages: N
- data-levels: D4 (point sets from any source; also D2-D3 after surface extraction)
- summary: Reference algorithms for orthogonal-distance (geometric) least-squares fitting of planes, lines, circles, spheres, cylinders, cones and tori to 3D points.
  Planes and lines reduce to eigen/SVD problems on the centred data (Lagrange multipliers, SVD without forming the normal matrix);
  nonlinear geometries use Levenberg-Marquardt with normalised parameters and closed-form distance functions and derivatives.
  Written as the reference software of the NIST Algorithm Testing System (data generator, reference algorithms, comparator) used by the ASME B89.4.10 committee.
- concepts: orthogonal distance regression; Levenberg-Marquardt; SVD plane/line fit; direction cosines; parameter normalisation; derivative check for local minimum; reference algorithm; Algorithm Testing System (ATS)
- inputs/outputs: in: N points (centred); out: geometry parameters minimising sum of squared orthogonal distances
- materials/conditions: generic CMM-style coordinate data; no CT
- reported-results: none numeric; derivative appendix provides a check that a solution is a local minimum
- stated-limitations: nonlinear fits need an initial guess (appendix describes range of guesses tried); least-squares only (no minimum zone)
- implementations-mentioned: NIST ATS reference algorithms (code not given in the paper)
- follow-up: Shakarji ASME B89.4.10 test-data approach; Forbes NPL fitting reports; Nieto & Shakarji "On the enduring appeal of least-squares fitting" (ResearchGate lead only)

### enduring-appeal-ls-fitting_srinivasan_2012
- cite: Srinivasan, V.; Shakarji, C.M.; Morse, E.P. (2012). On the Enduring Appeal of Least-Squares Fitting in Computational Coordinate Metrology. J. Comput. Inf. Sci. Eng. 12(1):011005. doi:10.1115/1.3647877
- lang: en
- type: journal
- tier: T1
- copyright: PD (NIST-hosted submitted manuscript; NIST authors; one co-author university-affiliated, so treat as FR if in doubt)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=907559 (author submission version; library/enduring-appeal-ls-fitting_srinivasan_2012.pdf/.txt)
- found: 2026-11-12 WebSearch "Forbes NPL least squares best-fit geometric elements ... Chebyshev"
- areas: T05 (also P0-02 ISO 1101 / 14405 least-squares semantics)
- stages: N
- data-levels: D4 (point or continuous-surface data)
- summary: Survey of why least-squares (Gaussian) association dominates in coordinate metrology: ten reasons (history, total least squares via SVD/inertia ellipsoid, tractable nonlinear fits,
  formal software testing at NIST and PTB, easier objective, usually unique solution, speed, outlier behaviour, tests for correctness, and the 2010s ISO amendments naming RMS / least-squares associations).
  Reviews free-form fitting (filtering of dense data, partitioning, registration, resampling) and current zone-based practice (minimum-zone, inscribed, circumscribed) including a 2D minimum-zone line via convex hull and antipodal pairs (code listing) and the "methods divergence" with open-setup gauging (GIDEP alert 1988).
  Section 5 defines the continuous least-squares problem for curves and surface patches (integral objectives) and shows that sampling a continuum with unequal density makes discrete fits converge to the wrong result unless weighted least-squares (area-weighted) is used.
- concepts: total least squares; Gaussian association; inertia ellipsoid; Plucker coordinates for starting values; continuous least squares; weighted LS; RMS parameter (ISO 1101 amendment); methods divergence; ASME B89.4.10 test data; antipodal edge-vertex pairs
- inputs/outputs: in: points or patches; out: fitted line/plane/pair of parallel planes, RMS parameter
- reported-results: sampling-density bias demonstrated on examples (qualitative and numeric examples in paper)
- stated-limitations: does not recommend a fit; Plucker-based starting values for cylinders/cones/tori described as unproven
- implementations-mentioned: MATLAB listings in the paper (total LS line, 2D width / minimum-zone line)
- follow-up: GIDEP alert X1-A-88-01 (1988); Jiang et al. free-form filtering; ISO 1101 / 14405-1 amendments (see P0-02); T01 forbes sensitivity entry

### least-squares-best-fit-geometric-elements_forbes_1989
- cite: Forbes, A.B. (1991, revised ed. of the April 1989 report). Least-squares best-fit geometric elements. NPL Report DITC 140/89 (Crown copyright; ISSN 0262-5369).
- lang: en
- type: report
- tier: T1
- copyright: FR (Crown copyright 1991; the report states that extracts may be reproduced provided the source is acknowledged)
- read-copy: https://eprintspublications.npl.co.uk/5050/1/DITC140.pdf (NPL repository; scan, OCR'd locally: library/least-squares-best-fit-geometric-elements_forbes_1989.ocr.pdf/.txt)
- found: 2026-11-12 WebSearch "Forbes NPL least squares best-fit geometric elements"
- areas: T05 (also T01 Forbes uncertainty work)
- stages: N
- data-levels: D4 (point sets)
- summary: Step-by-step algorithms for orthogonal-distance least-squares fits of lines in a plane, lines in 3D, planes, circles (planar and in 3D), spheres, cylinders and cones, written to follow the then-current British guide for assessment of geometric features.
  Each geometry gets a stable parametrisation (avoiding singular representations), the point-to-element distance and its derivatives, and a Gauss-Newton iteration;
  linear least-squares circles and spheres are given as starting estimates, and eigenvector / SVD routes are given for linear elements. A shared Gauss-Newton strategy covers 3D circles, cylinders and cones.
- concepts: stable parametrisation; Gauss-Newton; orthogonal distance regression; linear least-squares circle/sphere start values; SVD; BS 7172 notation
- inputs/outputs: in: points; out: best-fit element parameters and residuals
- reported-results: none numeric (algorithm description with notes per geometry)
- stated-limitations: not stated beyond notes per section; least-squares only (a companion Chebyshev report exists)
- follow-up: Forbes NPL DITC 221/93 "Chebyshev best-fit geometric elements" (look on same repository); Forbes CFM 2013 "Least squares best-fit geometric elements taking into account uncertainty" (EDP; likely BW)

### chebyshev-best-fit-geometric-elements_anthony_1993
- cite: Anthony, G.T.; Anthony, H.M.; Bittner, B.; Butler, B.P.; Cox, M.G.; Drieschner, R.; Elligsen, R.; Forbes, A.B.; Gross, H.; Hannaby, S.A.; Harris, P.M.; Kok, J. (1993). Chebyshev best-fit geometric elements. NPL Report DITC 221/93 (Crown copyright; ISSN 0262-5369).
- lang: en
- type: report
- tier: T1
- copyright: FR (Crown copyright; extracts may be reproduced with acknowledgement)
- read-copy: https://eprintspublications.npl.co.uk/415/1/DITC221.pdf (NPL repository; library/chebyshev-best-fit-geometric-elements_anthony_1993.*)
- found: 2026-11-12 NPL repository author listing (Forbes, A B)
- areas: T05
- stages: N
- data-levels: D4
- summary: Summary of a European reference-software project (BCR contract; NPL, PTB, CWI) producing algorithms and software for Chebyshev (minimax) best fits of lines, planes, circles, spheres, cylinders and cones;
  the Chebyshev notion is extended to maximum-inscribed and minimum-circumscribed circle, sphere and cylinder. Problems are specified and solutions characterised (optimality conditions),
  then algorithmic families are described: mathematical programming (linearly and nonlinearly constrained algorithms, a projection method, a "linear" method) and combinatorial methods (essential-subset, convex hull);
  Section 7 documents independent testing of the software (test data design per element, PTB testing, improvements after test feedback).
- concepts: Chebyshev (minimax) fit; minimum zone; maximum inscribed (MI); minimum circumscribed (MC); essential subset; convex hull; sequential linear / constrained optimisation; independent testing
- inputs/outputs: in: coordinate points nominally on an element; out: element parameters and minimax residual (zone width, MI / MC size)
- materials/conditions: coordinate-metrology data, no CT
- reported-results: testing section reports pass/fail style outcomes per element after revisions (details in report)
- stated-limitations: see report; reference software for 2D and 3D elements of the listed set only (no torus, free-form)
- implementations-mentioned: reference software developed in the project (not reproduced)
- follow-up: Chebyshev reference software (NPL, 1993, repository id 1702); Forbes 2013 primal-dual interior point for sphere/cylinder/cone form errors (repository id 5835)

### geometric-tolerance-assessment_forbes_1999
- cite: Forbes, A.B. (1999 reissue of DITC 210/92). Geometric tolerance assessment. NPL Report DITC 210/92 (Crown copyright; ISSN 0262-5369).
- lang: en
- type: report
- tier: T1
- copyright: FR (Crown copyright; extracts may be reproduced with acknowledgement)
- read-copy: https://eprintspublications.npl.co.uk/5051/1/DITC210.pdf (NPL repository; library/geometric-tolerance-assessment_forbes_1999.*)
- found: 2026-11-12 NPL repository author listing
- areas: T05 (also P0-02 formal semantics of tolerance specifications)
- stages: N
- data-levels: D4
- summary: Formulates a class of tolerance specifications as parametrised curves and surfaces plus parameter constraints and form constraints on measured points,
  so that tolerance assessment becomes a constrained optimisation (feasibility) problem. Discusses over- and under-tolerancing, ambiguity of specifications, measurement strategy and accuracy,
  decomposition of multi-component problems, geometric elements, template matching, part mating by matching, and approximate methods.
- concepts: tolerance assessment as matching / optimisation; parameter and form constraints; feasibility; over- and under-tolerancing; template matching; mating by matching
- inputs/outputs: in: nominal parametrised geometry, tolerance constraints, measured points; out: parameters satisfying (or violating) constraints
- stated-limitations: formulation level; algorithms for the optimisation side are in the companion report (see algorithms-geometric-tolerance-assessment_butler_1994)
- follow-up: DITC 228/94 (entry below); Forbes 1999 "Geometric tolerance assessment problems" (NPL repository id 312)

### algorithms-geometric-tolerance-assessment_butler_1994
- cite: Butler, B.P.; Forbes, A.B.; Harris, P.M. (1994). Algorithms for geometric tolerance assessment. NPL Report DITC 228/94 (Crown copyright; ISSN 0262-5369).
- lang: en
- type: report
- tier: T1
- copyright: FR (Crown copyright; extracts may be reproduced with acknowledgement)
- read-copy: https://eprintspublications.npl.co.uk/80/1/DITC228.pdf (NPL repository; library/algorithms-geometric-tolerance-assessment_butler_1994.*)
- found: 2026-11-12 NPL repository author listing
- areas: T05
- stages: N
- data-levels: D4 (explicit and implicit surfaces and curves; free-form via parametrised surfaces)
- summary: Describes generic harnesses (objective-function module and constraint-evaluation module) that connect tolerance-assessment problems (least squares, minimax / Chebyshev, constrained) to standard optimisation software.
  Contents include constrained optimisation, minimax and Chebyshev approximation formulations, point-to-surface distance functions with gradients for explicit, implicit and parametric surfaces, multi-component problems, and worked examples.
- concepts: minimax problem; Chebyshev approximation; objective and constraint modules; distance functions and gradients; implicit / parametric / explicit surface distance; multi-component (assembly) problems
- inputs/outputs: in: nominal geometry, measured points, tolerance constraints; out: optimised placement/parameters and constraint margins
- implementations-mentioned: Matlab specifications of the harnesses (in the report)
- follow-up: DITC 210/92 (formulation); distance-function parts relevant to signed deviation to CAD

### strategies-testing-form-assessment-software_cox_1999
- cite: Cox, M.G.; Forbes, A.B. (1999 reissue of DITC 211/92). Strategies for testing form assessment software. NPL Report DITC 211/92 (Crown copyright; ISSN 0262-5369).
- lang: en
- type: report
- tier: T1
- copyright: FR (Crown copyright; extracts may be reproduced with acknowledgement)
- read-copy: https://eprintspublications.npl.co.uk/5052/1/DITC211.pdf (NPL repository; library/strategies-testing-form-assessment-software_cox_1999.*)
- found: 2026-11-12 NPL repository author listing
- areas: T05 (also P0-07 software verification theme)
- stages: N (verification of fitting software)
- data-levels: D4
- summary: Methods to generate test data sets with known reference results for least-squares element-fitting software without needing independent reference software:
  the data are built from a chosen element by perturbations normal to it that satisfy the optimality conditions (null-space methods), so the best-fit parameters are known by construction.
  Also covers invariance testing (translation, rotation), comparison of results by parameters or by residuals, design of test data sets, conformance-testing procedure, and a circle-fitting case study.
- concepts: reference pairs (data set, reference result); null-space perturbation; optimality conditions at a local minimum; invariance testing; residual-error comparison
- inputs/outputs: in: element and perturbation design; out: test data with exact reference fit
- reported-results: case study on circle algorithms with data sets X1-X4, translation invariance and parameter recovery results
- follow-up: Forbes 2016 Metrologia "Reference data sets for testing metrology software" (repository id 7148); Shakarji 1998 ATS entry

### process-aware-thickness-analysis-cad_baltadouros_2026
- cite: Baltadouros, S.; Duflou, J.R. (2026). Process-Aware Thickness Analysis in CAD Models using Hybrid Geometric Methods. arXiv:2609.15245v1 [cs.CE], 14 Sep 2026.
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv non-exclusive distribution licence)
- read-copy: https://arxiv.org/pdf/2609.15245 (preprint; library/process-aware-thickness-analysis-cad_baltadouros_2026.pdf/.txt)
- found: 2026-11-12 WebSearch "wall thickness analysis industrial CT mesh ray casting sphere fitting medial axis algorithm comparison"
- areas: T05
- stages: N
- data-levels: D4 (tessellated STL, STEP; CAD-side method, applicable to a surface mesh from CT)
- summary: Describes the two dominant thickness definitions on tessellated models and their failure modes, in a literature section that serves as a map of the field:
  ray method (cast inward along the normal to the first opposing intersection; ambiguous when opposing walls are not parallel, spuriously large where nothing opposes);
  sphere method (diameter of the largest inscribed sphere touching the surface point; tied to the medial axis transform; shrinking-sphere iteration; underestimates near convex edges and corners);
  voxel / distance-field methods (memory heavy, discretisation error in thin regions). The paper's own system picks sphere-based thickness for moulding rules (maximum thickness, non-uniformity, zones) and ray casting for milling rules (minimum thickness, thin features), operating on STL and STEP.
- concepts: ray-based thickness; inscribed-sphere thickness; shrinking-sphere algorithm; medial axis transform; maximum inscribed cube; voxel / distance-field thickness; thickness zones by merge tolerance
- inputs/outputs: in: STL or STEP geometry, process rules; out: per-triangle thickness, zone segmentation, rule flags
- materials/conditions: CAD part examples (moulded and milled parts); no CT data
- reported-results: case-study tables of rule evaluation on a moulded part and a milled part (50,000-triangle mesh for the milling case); no accuracy benchmark against a reference
- stated-limitations: sphere method underestimates near convex edges; ray method ambiguous on non-parallel walls; volumetric methods out of scope
- implementations-mentioned: author's GitHub repository "Process-Aware-Thickness-Analyzer" (licence not checked here; for T11); NVIDIA Warp, Gmsh, Open CASCADE used
- follow-up: Inui et al. shrinking-sphere algorithm for tessellated models (GPU); Lambourne et al. inscribed-sphere thickness on trimmed NURBS; Patil & Ravi voxel thickness; Subburaj et al. voxel thickness metrics; Beiter & Ishii 1991 (ray-based sink-mark index)

### epsilon-shapes-thin-features_cabiddu_2017
- cite: Cabiddu, D.; Attene, M. (2017, v2 2018). Epsilon-shapes: characterizing, detecting and thickening thin features in geometric models. arXiv:1704.08049v2 [cs.CG].
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/1704.08049 (preprint; library/epsilon-shapes-thin-features_cabiddu_2017.pdf/.txt)
- found: 2026-11-12 WebSearch "wall thickness analysis ... medial axis algorithm comparison"
- areas: T05
- stages: N
- data-levels: D4 (triangle meshes; planar shapes and solids)
- summary: Proposes a thickness model (epsilon-shape / epsilon-map) on triangle meshes and a detection algorithm that finds parts thinner than a threshold in the object and in its complement (thin cavities, narrow gaps between parts), plus an algorithm to thicken them.
  The related-work section compares thickness families: medial axis transform (reference but expensive and noise-sensitive on meshes), inscribed spheres touching a point, the Shape Diameter Function (inward ray, then average over a cone of rays; sensitive to ray count and unexpected near extremities), voxel/morphological approaches.
- concepts: epsilon-shape / epsilon-map; medial axis transform; shape diameter function (SDF); inscribed sphere; thin-feature detection in object and complement; morphological thickening
- inputs/outputs: in: triangle mesh; out: per-element thickness classes relative to epsilon, thickened mesh
- materials/conditions: mesh models for additive-manufacturing contexts; no CT
- reported-results: execution times table for bi-directional maps on test models (Linux machine, 1.9 GHz i7, 16 GB RAM); comparison with SDF discussed qualitatively
- stated-limitations: see text; positive and negative maps cost grows with mesh size (complexity discussion of the characterization step)
- follow-up: Shapira, Shamir, Cohen-Or 2008 Visual Computer 24(4) "Consistent mesh partitioning and skeletonisation using the shape diameter function" (doi:10.1007/s00371-007-0197-5)
### constrained-ls-circles-spheres-algorithms_shakarji_2018
- cite: Shakarji, C.M.; Srinivasan, V. (2018). On Algorithms and Heuristics for Constrained Least-Squares Fitting of Circles and Spheres to Support Standards. Proc. ASME IDETC/CIE 2018, paper DETC2018-85109.
- lang: en
- type: conference
- tier: T1
- copyright: PD (page footer: declared a work of the U.S. Government, not subject to copyright in the United States)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=926634 (NIST-hosted; library/constrained-ls-circles-spheres-algorithms_shakarji_2018.pdf/.txt)
- found: 2026-11-12 WebSearch "NIST Shakarji Srinivasan form tolerance evaluation algorithm sphere cylinder cone ... constrained"
- areas: T05 (also T04 datum-fitting thread)
- stages: N, L (datum establishment)
- data-levels: D4 (point clouds, 2D circle and 3D sphere cases)
- summary: Gives a global algorithm for constrained least-squares inscribed and circumscribed circles and spheres (CL2IC, CL2CC, CL2ISp, CL2CSp: minimise the RMS of radial distances measured from the minimum or maximum radius).
  Key fact used: the optimum centre lies on the nearest-neighbour Voronoi diagram (inscribed) or furthest-neighbour Voronoi diagram (circumscribed) of the points, so the search is reduced by one dimension
  (finite line segments in 2D, convex polygonal faces in 3D) where the objective is smooth. Complexity: Voronoi construction O(n log n) on average (qhull cited); 2D has O(n) edges, 3D can have O(n^2) faces.
  Also gives heuristics (not guaranteed) and MATLAB code listings for both.
- concepts: constrained least squares; inscribed / circumscribed circle and sphere; Voronoi nearest / furthest neighbour diagram; global vs heuristic; datum establishment by constrained fit
- inputs/outputs: in: n points in plane or space; out: centre, radius, objective value (all global minima returned if several)
- materials/conditions: mathematical, with illustrative point sets; no CT
- reported-results: complexity statements; example point sets (E1 etc.) illustrating objective along Voronoi edges
- stated-limitations: cylinders and cones not covered (optimality conditions for them are in a companion paper, listed as lead); heuristics lack guarantees; 3D face count can grow quadratically
- implementations-mentioned: MATLAB codes (A_CL2IC and others) in the paper; qhull
- follow-up: Shakarji & Srinivasan "Optimality conditions for constrained least squares fitting of circles, cylinders, and spheres to establish datums" (lead, not found as a free copy); T04 entries on planar datum fits
### ssa-roughness-profile-separation_pang_2025
- cite: Pang, Z.; Gan, X.; Kong, M. (2025). Surface roughness profile separation using singular spectrum analysis. PLoS ONE 20(11):e0336936. doi:10.1371/journal.pone.0336936
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC12646398/ (PMC HTML; library/ssa-roughness-profile-separation_unknown_2025.html/.txt)
- found: 2026-11-12 WebSearch "arxiv Gaussian process regression filter surface roughness separation robust filtering profile"
- areas: T05
- stages: N (profile filtering)
- data-levels: D4 (profiles from any source; tested on NIST contact-profile data, not CT)
- summary: Proposes singular spectrum analysis (Hankel embedding, SVD, grouping of components, diagonal averaging) to separate a roughness profile from waviness and form, and compares it with the ISO Gaussian profile filter (ISO 16610-21 successor of ISO 11562) using NIST roughness data.
  The introduction is a compact map of the filter family: 2RC analog filter (phase distortion), Gaussian, spline and their robust variants as the ISO contour filters, Fourier / wavelet, empirical mode decomposition, morphological filters.
  Roughness parameters Ra, Rq, Rku agree with Gaussian-filter values for a suitable window length.
- concepts: ISO 16610-21 Gaussian filter; robust Gaussian / spline filters (ISO 16610-31/-32 named); 2RC filter; SSA (singular spectrum analysis); window length L; component grouping; Ra, Rq, Rku
- inputs/outputs: in: 1D profile; out: roughness profile and parameters
- materials/conditions: NIST roughness measurement data (profiles); no CT
- reported-results: Ra, Rq, Rku comparable to the Gaussian-filter values with appropriate window length (numbers in paper)
- stated-limitations: grouping is manual and experience based; 1D only, areal extension not done
- follow-up: Grigoriev et al. morphological filtering of texture parameters; Markova et al. empirical mode decomposition for roughness extraction (references of the paper)
### fast-winding-numbers-soups-clouds_barill_2018
- cite: Barill, G.; Dickson, N.G.; Schmidt, R.; Levin, D.I.W.; Jacobson, A. (2018). Fast Winding Numbers for Soups and Clouds. ACM Trans. Graph. 37(4):43. doi:10.1145/3197517.3201337
- lang: en
- type: journal
- tier: T1
- copyright: FR (ACM copyright; read the authors' own hosted PDF, ACM notice allows personal/classroom copies)
- read-copy: https://www.dgp.toronto.edu/projects/fast-winding-numbers/fast-winding-numbers-for-soups-and-clouds-siggraph-2018-compressed-barill-et-al.pdf (author-hosted; library/fast-winding-numbers-soups-clouds_barill_2018.pdf/.txt)
- found: 2026-11-12 WebSearch "fast signed distance to triangle mesh pseudonormal OR generalized winding number"
- areas: T05 (also T07 surface repair, K)
- stages: N (signed deviation: inside/outside sign), K
- data-levels: D4 (oriented triangle meshes with defects, triangle soups, oriented point clouds)
- summary: Generalised winding number gives a robust inside/outside answer for meshes with holes, self-intersections or duplicate geometry; the paper extends it to point clouds and accelerates evaluation
  with a hierarchical (tree) scheme that groups distant triangles/points into higher-order dipole approximations with an accuracy parameter beta, giving O(log m) amortised cost per query and controlled error.
  One stated application is signing an unsigned distance field (a replacement for the pseudonormal test or ray parity), i.e. the sign of the deviation between a mesh and a nominal.
- concepts: generalised winding number; solid angle sum; dipole / multipole expansion; accuracy parameter beta; signing distances; inside-outside segmentation; point-set surfaces
- inputs/outputs: in: oriented triangle soup or oriented point cloud + query points; out: winding number (approximately 1 inside, 0 outside, fractional for open geometry)
- materials/conditions: graphics datasets (Thingi10k, hotdog etc.); no CT
- reported-results: up to 1000x speedup stated; on a test model 0.578 s precomputation and 3.01 microseconds per query versus 4,080 microseconds direct; error controlled by beta (beta = 2 for triangles, 2.3 for points in the reported setup)
- stated-limitations: needs orientation (consistent normals); point-set surfaces interpolate points (not for noisy surface reconstruction); partial surfaces need isovalue adjustment
- implementations-mentioned: libigl implementation referenced in related sources (licence not checked here; T11)
- follow-up: Jacobson et al. 2013 generalised winding numbers; Baerentzen & Aanaes angle-weighted pseudonormal sign test (DTU; TDM-reserved host, lead only); Xu & Barbic 2014 signed distance fields for polygon soup meshes
### signed-distance-fields-polygon-soup_xu_2014
- cite: Xu, H.; Barbic, J. (2014). Signed Distance Fields for Polygon Soup Meshes. Proc. Graphics Interface 2014 (venue as indicated by the paper's reference style; exact proceedings data not printed in the PDF).
- lang: en
- type: conference
- tier: T2
- copyright: FR (author-hosted PDF; no licence statement)
- read-copy: https://viterbi-web.usc.edu/~jbarbic/signedDistanceField/XuBarbicSignedDistanceField2014.pdf (author page; library/signed-distance-fields-polygon-soup_xu_2014.pdf/.txt)
- found: 2026-11-12 WebSearch "fast signed distance to triangle mesh pseudonormal OR generalized winding number"
- areas: T05 (also T07)
- stages: N, K
- data-levels: D4 (arbitrary triangle geometry: non-manifold, unoriented, self-intersecting meshes)
- summary: Defines and computes a signed distance field for defective triangle meshes: build an offset manifold surface from the unsigned distance field (an "engineering tolerance" offset), remove interior components, detect interior grid points using the manifoldness of the offset surface,
  then reuse a shifted unsigned field outside and compute the signed field inside from the offset geometry. Works with exact octree distance queries or approximate fast marching; pseudonormal tests are needed only at a minimal number of places.
- concepts: signed distance field; polygon soup; offset surface; unsigned-to-signed conversion; pseudonormal test; octree; fast marching; engineering tolerance sigma
- inputs/outputs: in: arbitrary triangle geometry; out: signed distance grid
- reported-results: performance table (octree vs fast marching, naive vs proposed signed field) and scalability table on complex meshes with self-intersections
- stated-limitations: depends on the offset ("engineering tolerance") parameter; winding number is mentioned as an orthogonal alternative for the sign
- follow-up: Barill 2018 (entry above); Baerentzen & Aanaes 2005 angle-weighted pseudonormal; Feng & Crane signed heat method for generalised signed distance
### validation-cmm-form-assessment-software_cox_2001
- cite: Cox, M.G.; Dainton, M.P.; Forbes, A.B.; Harris, P.M. (2001). Validation of CMM form and tolerance assessment software. In: Laser Metrology and Machine Performance V (LAMDAMAP 2001), WIT Transactions on Engineering Sciences 34, pp. 367-376. WIT Press, ISSN 1743-3533.
- lang: en
- type: conference
- tier: T2
- copyright: FR (WIT Press copyright notice on every page; served without login from the publisher's elibrary path)
- read-copy: https://www.witpress.com/Secure/elibrary/papers/LAMDAMAP01/LAMDAMAP01033FU.pdf (publisher; library/validation-cmm-form-assessment-software_cox_2001.pdf/.txt)
- found: 2026-11-12 WebSearch "ISO 10360-6 software testing Gaussian associated features test data ..."
- areas: T05 (also P0-07)
- stages: N (verification of fitting software)
- data-levels: D4
- summary: Explains how to generate reference data sets with known reference results, without reference software, for testing Gaussian (least-squares, as in ISO 10360-6:2001) and Chebyshev (minimum-zone) associated-feature software.
  Uses sufficiency (optimality) conditions: for least squares the residual vector must lie in the null space of the transposed Jacobian and the Hessian must be positive definite, which is under-determined in the data, so many data sets with the same known solution are generated (a circle example with a three-lobed residual pattern);
  for Chebyshev, feasibility plus Kuhn-Tucker conditions with active constraints. Notes that many existing and proposed minimum-zone algorithms fail on simple data sets and indicates data sets (circles, cylinders) built to expose weak software.
- concepts: reference pair; null-space data generation; Kuhn-Tucker / sufficiency conditions; Gaussian vs Chebyshev criteria; ISO 10360-6 performance values (location, orientation, size, angle); probe-tip offset surface caveat
- inputs/outputs: in: chosen solution parameters and design of residuals; out: data set with exact reference fit
- reported-results: illustrative reference sets for circle and cylinder; no numerical benchmark
- stated-limitations: min-circumscribed and max-inscribed problems stated as formulable but not treated; probe radius compensation not considered
- follow-up: NPL DITC 211/92 (strategies entry); ISO 10360-6:2001 (standard, held in P0-07 if at all)
### iso-10360-6-gaussian-associated-features-software-test_iso_2001
- cite: ISO 10360-6:2001 (+ Cor. 1:2007) Geometrical product specifications (GPS) - Acceptance and reverification tests for coordinate measuring machines (CMM) - Part 6: Estimation of errors in computing Gaussian associated features (edition 2001; status: current as far as the catalogue pages seen state; not re-checked for a later edition)
- copyright: PW (only the publicly offered preview was read)
- scope: A test method for software that computes least-squares (Gaussian) associated features from coordinate data: line (2D, 3D), plane, circle (2D, 3D), sphere, cylinder, cone and torus. Each claimed feature needs its own test; the software is tested alone, independent of the CMM.
  Reference data sets are generated by a normative procedure (annex A) to simulate a range of sizes, shapes, locations, orientations, sampling, probing errors and form deviations; each set is used only once per software under test.
  Test and reference parameter values (location, orientation, size, angle classes) are compared after a conversion to a common parametrisation; maximum permissible errors per parameter class; numerical-uncertainty clause; test certificate; handling of software that needs a start-up subset of points for initial estimates.
- governs: verification of fitting software for Gaussian associated features (stage N algorithms); the data generator side is mirrored in NPL null-space data generation (see strategies-testing-form-assessment-software_cox_1999, validation-cmm-form-assessment-software_cox_2001) and the NIST ATS (ls-fitting-nist-ats_shakarji_1998)
- related: ASME B89.4.10 (US counterpart, designation only, ASTM/ASME-style restrictions not checked); DIN EN ISO 10360-6:2009 (German adoption); Chebyshev (minimum zone) software has no equivalent ISO test part in the sources seen
- source-of-info: https://cdn.standards.iteh.ai/samples/28095/74bc3cb4367e4306a97f736c06f4dad9/ISO-10360-6-2001.pdf (iTeh preview, read 2026-11-12; library/iso-10360-6-preview_iso_2001.pdf/.txt)
- purchase: not checked
- stages: N
- data-levels: D4

### iso-ts-16610-31-robust-gaussian-regression-filter_iso_2010
- cite: ISO/TS 16610-31:2010 Geometrical product specifications (GPS) - Filtration - Part 31: Robust profile filters: Gaussian regression filters (technical specification 2010; superseded by ISO 16610-31:2016 and a 2025 edition per catalogue pages seen via search; those later editions not read)
- copyright: PW (only the publicly offered preview was read)
- scope: Specifies the discrete robust Gaussian regression filter for evaluating surface profiles that contain spike discontinuities such as deep valleys and high peaks.
  The filter is an M-estimator based on local polynomial (second-degree) regression with Gaussian weighting (ISO 16610-21 weight function) and a biweight influence function with a scale parameter, iterated so that outliers get zero weight;
  for open profiles the filter equation is a weighted local regression at each position; the document also gives nesting-index (cutoff) recommendations, filter designation, annexes with examples and the relation to the filtration and GPS matrix models.
- governs: separation of roughness / waviness / form in profiles in a way that is insensitive to spikes; the profile-filter family of stage N (areal counterpart is ISO 16610-71 per the standards named in sources; not read)
- related: ISO 16610-21 (linear Gaussian profile filter, replaces ISO 11562), ISO 16610-32 (robust spline filter, status disputed in sources seen), ISO 16610-1 / -20 / -30 (basic concepts), ISO 16610-71 (robust areal Gaussian regression), ISO 25178-3 (areal operators); named in ssa-roughness-profile-separation_pang_2025
- source-of-info: https://cdn.standards.iteh.ai/samples/42972/95b400b27fe24c6e802ff6c6d1d207c0/ISO-TS-16610-31-2010.pdf (iTeh preview, read 2026-11-12; library/iso-ts-16610-31-preview_iso_2010.pdf/.txt)
- purchase: not checked
- stages: N
- data-levels: D4 (profiles from any source; CT-derived profile or surface extractions)
### minimum-zone-cylindricity-cmm-data_ravindra_2007
- cite: Ravindra, K.; Das, C.V.; Valli, M.P.; Rao, D.N. (2007). Evaluation of form errors in cylindrical features using coordinate measurement data. 9th International Symposium on Measurement and Quality Control (ISMQC), IIT Madras, 21-24 Nov 2007; IMEKO TC14 paper 29.
- lang: en
- type: conference
- tier: T2
- copyright: FR (IMEKO conference PDF, no licence statement)
- read-copy: https://www.imeko.org/publications/tc14-2007/IMEKO-TC14-2007-29.pdf (library/minimum-zone-cylindricity-cmm-data_ravindra_2007.pdf/.txt)
- found: 2026-11-12 WebSearch "computed tomography form error roundness cylindricity measurement CT versus CMM filtering Gaussian ..."
- areas: T05
- stages: N
- data-levels: D4 (coordinate points on cylinder cross-sections; not CT)
- summary: Proposes an exhaustive-combination minimum-zone circularity per section (centres of circles through all point triples, keep the centre with minimal farthest-minus-nearest radial separation), then combines section centres the same way in 3D for cylindricity,
  and converts straightness of the median line to a 2D minimum-circumscribed-circle problem. The literature section is a compact chronology (1978-2003) of cylindricity methods:
  orthogonal polynomials / Fourier, multi-stylus, simplex minimum average deviation, optimal search, simulated annealing, genetic algorithms, control-plane rotation, hyperboloid / algebraic zone-cylinder construction, computational-geometry concentric cylinders, and four reference-cylinder types (minimum zone, MC, MI, least squares) with their application areas.
- concepts: minimum zone cylindricity; minimum circumscribed / maximum inscribed / least-squares cylinder; intrinsic vs extrinsic datum methods; three-point circle enumeration; median-line straightness
- inputs/outputs: in: CMM points per cross-section; out: circularity per plane, cylindricity, straightness of median line
- materials/conditions: test data from Cheraghi et al. (2003) (24 points, two planes)
- reported-results: cylindricity at par with other published techniques on that data set (as stated by authors); the paper notes least squares overestimates form error and can reject good parts
- stated-limitations: exhaustive enumeration cost grows combinatorially (inferred from method; authors call the method simple); small data set
- follow-up: Cheraghi, Lim, Motavalli 2003 (cylindricity and straightness procedures; Precision Eng., ScienceDirect wall); Devillers et al. 2003 (zone cylinder through six points); Lai, Jywe, Chen, Liu 2000 (GA cylindricity)
### shrinking-sphere-thickness-3d-objects_inui_2016
- cite: Inui, M.; Umezu, N.; Shimane, R. (2016). Shrinking sphere: A parallel algorithm for computing the thickness of 3D objects. Computer-Aided Design & Applications 13(2):199-207. doi:10.1080/16864360.2015.1084186
- lang: en
- type: journal
- tier: T1
- copyright: FR (publisher site posts the PDF freely; (c) CAD Solutions LLC)
- read-copy: https://www.cad-journal.net/files/vol_13/CAD_13(2)_2016_199-207.pdf (publisher; library/shrinking-sphere-thickness-3d-objects_inui_2016.pdf/.txt)
- found: 2026-11-12 WebSearch "Inui Umezu thickness shrinking sphere algorithm tessellated GPU"
- areas: T05
- stages: N (wall thickness)
- data-levels: D4 (finely tessellated polyhedral surface; a CT surface mesh qualifies)
- summary: Thickness at a surface point is the diameter of the maximum inscribed sphere (MIS) touching that point (the "sphere method", contrasted with the drawing definition of distance between opposite parallel faces).
  The shrinking-sphere algorithm starts from a sphere that is large enough and repeatedly replaces it with the sphere determined by the surface polygon that most constrains it, until the radius change is small; no more than about five iterations are usually needed.
  Speed-ups: a good initial sphere, AABB-tree selection of polygons intersecting the sphere, and parallel evaluation of candidate polygons on a GPU (CUDA).
- concepts: maximum inscribed sphere (MIS); sphere method thickness; shrinking sphere; bisection baseline; AABB tree; GPU parallelisation
- inputs/outputs: in: tessellated solid and surface points (one per polygon); out: thickness per polygon (coloured visualisation)
- materials/conditions: five mesh models A-E from 17,970 to 1,972,196 polygons; PC with Core i7, 32 GB, GTX-980
- reported-results: average iterations 2.78-4.90 per point; bisection needed 4.2 times more iterations on sample E (16.40); CPU 1.57-1542 s vs GPU 0.93-339 s (GPU 1.7-4.9 times faster); about two million polygons in several minutes
- stated-limitations: thickness defined by MIS touching the point; behaviour near sharp corners treated in the paper through the same definition (see also the underestimation near convex edges recorded in process-aware-thickness-analysis-cad_baltadouros_2026)
- implementations-mentioned: authors' CUDA system (not released in the paper)
- follow-up: Inui, Umezu, Okamoto 2018 J. Comput. Des. Eng. 5(4):409 "Visualization of potential sink marks using thickness analysis of finely tessellated solid model" (OUP; check access)

### warpage-metrics-composite-components_martin_2021
- cite: Martin, E.J.; Tutunea-Fatan, O.R.; Gergely, R.; Okonski, D.A. (2021). Quantitative Characterization of Warpage for Composite Components. Proc. CAD'21, Barcelona, 5-7 July 2021, pp. 192-197. doi:10.14733/cadconfP.2021.192-197
- lang: en
- type: conference
- tier: T2
- copyright: FR ((c) 2021 General Motors and CAD Solutions LLC; PDF posted freely by the conference site)
- read-copy: https://www.cad-conference.net/files/CAD21/CAD21_192-197.pdf (library/warpage-metrics-composite-components_martin_2021.pdf/.txt)
- found: 2026-11-12 WebSearch "warpage measurement algorithm CT scanned injection molded part deviation analysis ..."
- areas: T05 (also T06 warpage on the defect side, P0-10)
- stages: N, L
- data-levels: D4 (scan mesh registered to CAD; laser line probe scans in the paper, same data type as a CT surface)
- summary: Argues that warpage is usually reported as the maximum nominal-to-scan deviation and proposes single-number metrics so statistical tools can be applied.
  Five metrics: mean absolute deviation over the whole part with all vertices ("global global"), over regions of interest with all vertices ("local global"), over the whole part with a vertex subset ("global local"), regions of interest with a subset ("local local"), and a "vector resultant" from manually identified feature point pairs.
  Scan meshes are aligned to CAD by ICP best fit restricted to the least-warped central region; deviation is computed per mesh vertex along the surface normal, which fails (null distances) or loses detail when distortions are large or not normal to the nominal, motivating the vector-resultant metric.
- concepts: warpage metric; nominal-to-scan deviation; ICP best fit on a sub-region; global/local metrics; vector resultant; t-test and ANOVA on metrics
- inputs/outputs: in: scan mesh, CAD model; out: scalar warpage metrics per part
- materials/conditions: long-fibre thermoplastic direct (LFT-D) composite seatback outer, 540 x 480 x 98 mm, about 3 mm thick; scanned free-state on a granite table with talc coating
- reported-results: mould temperature (100 vs 150 deg C, ten parts each) showed no detectable warpage difference with global-global and local-local metrics (t-test); charge placement (left, right, centre; nine parts each) analysed by ANOVA (result reading in the paper)
- stated-limitations: normal-direction deviations fail for large distortions; vector-resultant metric is manual and slow
- follow-up: registration choices (T04); P0-10 warpage defect entries
### roundness-uncertainty-number-of-points_kusojin_1984
- cite: Kusojin, K. (久曽神煌); Narusawa, Y.; Mori, T.; Kobayashi, F.; Toyoyama, A. (1984). Relation between the number of measured points and the uncertainty of the estimated roundness. J. Japan Soc. Precision Engineering (精密機械) 50(12):1881-1884. doi:10.2493/jjspe1933.50.1881
- title-orig: 真円度測定における精度と測定点数の関係
- lang: ja (English abstract on the landing page)
- type: journal
- tier: T1
- copyright: FR (J-STAGE landing page; (c) Japan Society for Precision Engineering; only the abstract was read, PDFs are disallowed by the host's robots.txt)
- read-copy: https://www.jstage.jst.go.jp/article/jjspe1933/50/12/50_12_1881/_article (abstract only)
- found: 2026-11-12 J-STAGE API "最小領域法 真円度"
- areas: T05
- stages: N
- data-levels: D4 (CMM points on a circular section; applicable to any sampled section)
- summary: Numerical study of the uncertainty of roundness estimated by a minimum-zone (min-max) program when a measured chain of points replaces the true shape: roundness is computed while varying the phase of the starting point and the sampling interval (number of points).
  States that the uncertainty falls as the number of points grows, and for shapes made only of one highest-order frequency component M, a relation N = 2.2 M / sqrt(G) gives the number of points N needed for a target uncertainty G (as stated in the abstract).
- concepts: minimum zone roundness (min-max method); sampling phase and interval; highest-order frequency component; uncertainty of estimated roundness
- inputs/outputs: in: shape model with harmonic content, sampling design; out: roundness uncertainty vs number of points
- materials/conditions: simulated shapes, three-coordinate measuring machine context
- reported-results: relation N = 2.2 M / sqrt(G), as quoted from the abstract (conditions: single highest-order component)
- stated-limitations: full text unread (abstract only)
- follow-up: full text via JSPE members / J-STAGE manual download

### minimum-zone-form-errors-method_shimokawabe_1984
- cite: Shimokawabe, A. (下河辺明); Toyoyama, A.; Fukuda, M. (1984). Evaluation of form errors by minimum zone method. J. Japan Soc. Precision Engineering (精密機械) 50(4):697-703. doi:10.2493/jjspe1933.50.697
- title-orig: 最小領域法による形状精度の評価
- lang: ja (English abstract on the landing page)
- type: journal
- tier: T1
- copyright: FR (J-STAGE landing page; abstract only)
- read-copy: https://www.jstage.jst.go.jp/article/jjspe1933/50/4/50_4_697/_article (abstract only)
- found: 2026-11-12 J-STAGE API "最小領域法 真円度"
- areas: T05
- stages: N
- data-levels: D4
- summary: A generalised method for the minimum zone containing a measured feature, applied to straightness in a plane, flatness, roundness and cylindricity; useful when the form error is close to the tolerance.
  The abstract states a theoretical background, fundamental formulas and assumptions, numerical examples for straightness, flatness and roundness, experimental cylindricity of three workpieces, and a comparison of form errors and evaluation times against least squares.
- concepts: minimum zone; generalised form-error evaluation; comparison with least squares (value and time)
- stated-limitations: full text unread
- follow-up: other JSPE minimum-zone papers found by the same query: Minimum Zone Evaluation of Cylindricity by Optimization Techniques (1984, 50(4):652), An Evaluation Technique for Minimum Zone Roundness by Means of an Optimization Method (1983, 49(10):1351), An Evaluation of Spherical Form Errors (1994, 60(2):215), Data Analysis and Form Evaluation for CMM (1995, 61(8):1069), Assessment of Form Errors and Data Processing by Some Optimization Techniques (1995, 61(8):1064), JSME Trans C geometrical-condition series for roundness (1992, 58(546):597 and 58(547):958)
### circle-fit-numerically-stable_abdul-rahman_2015
- cite: Abdul-Rahman, H.; Chernov, N. (2015). Fast and numerically stable circle fit. arXiv:1505.03795 [cs.CV].
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/1505.03795 (preprint; library/circle-fit-numerically-stable_abdul-rahman_2015.pdf/.txt)
- found: 2026-11-12 WebSearch "Shakarji ... Least-squares fitting algorithms" (result list)
- areas: T05
- stages: N
- data-levels: D4 (2D points; mathematical, source-agnostic)
- summary: Geometric (orthogonal-distance) least-squares circle fit by a full-Newton variant of Levenberg-Marquardt in geometric parameters (centre, radius) with an acceptance rule based on the gradient norm instead of the objective, designed to avoid divergence into the known valley that runs to infinity, remain stable for very large circles and reach machine precision.
  The introduction reviews the options: circle-specific iterations (linear convergence, hundreds of iterations), plain Gauss-Newton / Levenberg-Marquardt (5-10 iterations, occasional divergence; random starts diverge in up to about half of cases per the cited study), algebraic-parameter formulation (converges from any start but is about ten times slower),
  and algebraic start values (Kasa fit) that make divergence rare but not impossible.
- concepts: geometric circle fit; Levenberg-Marquardt; Gauss-Newton; full Newton; algebraic circle parameters; Kasa fit; divergence valley; large-radius stability
- inputs/outputs: in: planar points; out: centre and radius to machine precision
- reported-results: fewer than 10 iterations on average (7-8 in tests as stated); ultimate accuracy (machine precision)
- stated-limitations: circle (2D) only; cylinders and spheres not treated
- follow-up: Chernov's book "Circular and Linear Regression" (cited as [4]); Shakarji 1998 (ATS) for 3D elements
### hough-transform-cylinders-point-clouds_rabbani_2005
- cite: Rabbani, T.; van den Heuvel, F. (2005). Efficient Hough transform for automatic detection of cylinders in point clouds. ISPRS WG III/3, III/4, V/3 Workshop "Laser scanning 2005", Enschede, 12-14 Sept 2005 (ISPRS Archives XXXVI-3/W19, paper 060).
- lang: en
- type: conference
- tier: T2
- copyright: FR (ISPRS proceedings PDF, no licence statement read)
- read-copy: https://www.isprs.org/PROCEEDINGS/XXXVI/3-W19/papers/060.pdf (library/hough-transform-cylinders-point-clouds_rabbani_2005.pdf/.txt)
- found: 2026-11-12 WebSearch "arxiv cylinder fitting point cloud least squares orthogonal distance ... RANSAC"
- areas: T05
- stages: N, K (feature detection / partitioning before fitting)
- data-levels: D4 (unstructured point clouds with estimated normals; laser-scan origin, source-agnostic)
- summary: Splits the 5-parameter cylinder Hough transform into two low-dimensional steps. Step 1 (orientation): each point's estimated normal votes for a great circle on the Gaussian sphere (the axis is perpendicular to all normals of a cylinder), a 2D Hough accumulation finds candidate axis directions.
  Step 2 (position and radius): points are projected along the axis, and a 3D Hough transform over circle centre and radius finds the cylinder; points of the found cylinder are removed and the process repeats for further cylinders.
  Keeps robustness to outliers and multiple instances; positioned against segmentation-then-least-squares pipelines (Lukacs et al. 1998; Marshall et al. 2001) and RANSAC with initial values (Chaperon & Goulette 2001).
- concepts: Hough transform; Gaussian sphere; orientation estimation; position and radius estimation; sequential Hough; cylinder detection; segmentation-then-fit vs robust detection
- inputs/outputs: in: point cloud with normals; out: cylinders (axis, position, radius) and their point sets
- materials/conditions: laser-scan data from two industrial sites (pipework); not CT
- reported-results: detects cylinders of small and large radii in two real data sets (qualitative; figures)
- stated-limitations: depends on normal estimation quality (normal ambiguity noted); fitting refinement by least squares not the topic
- follow-up: Lukacs, Martin, Marshall 1998 "Faithful least-squares fitting of spheres, cylinders, cones and tori for reliable segmentation" (ECCV; Springer, TDM-reserved host, lead only); Chaperon & Goulette 2001 (RANSAC on Gaussian sphere)
### fast-local-thickness_dahl_2023
- cite: Dahl, V.A.; Dahl, A.B. (2023). Fast Local Thickness. Proc. IEEE/CVF CVPR Workshops 2023 (CVMI), pp. 4335-4343.
- lang: en
- type: conference
- tier: T2
- copyright: FR (CVF open-access version of an IEEE-published paper)
- read-copy: https://openaccess.thecvf.com/content/CVPR2023W/CVMI/papers/Dahl_Fast_Local_Thickness_CVPRW_2023_paper.pdf (library/fast-local-thickness_dahl_2023.pdf/.txt)
- found: 2026-11-12 WebSearch "local thickness computation distance transform ridge maximal inscribed spheres 3D volume algorithm"
- areas: T05
- stages: N (wall thickness on voxel data), F
- data-levels: D2-D3 (binary segmentation of a volume; works on voxel grids, 2D and 3D)
- summary: Local thickness at a point is the radius of the largest sphere that fits inside the object and contains the point (Hildebrand-Ruegsegger definition). The conventional algorithm computes the Euclidean distance field and dilates it with spheres of increasing radius, which scales so badly that a 512^3 volume taking 1 s means 4.5 h for 2048^3 and 24 days for 4096^3 (as stated).
  The fast algorithm replaces large-sphere dilation by repeated dilation with a radius-one element (a polygonal, not exactly spherical, dilation) applied only to selected parts of the distance field, with an optional down-scale / up-scale and correction step.
  Tested against exact 2D ground truth and, in 3D, against BoneJ (the "golden standard" implementation, Fiji plugin) and PoreSpy; the method is reported as equal or better in accuracy and significantly faster.
- concepts: local thickness; distance field; sphere dilation; structuring element of radius one; scaled computation; BoneJ; PoreSpy; maximal inscribed sphere
- inputs/outputs: in: binary volume (or image); out: local thickness map (value per voxel)
- materials/conditions: transfer note: bone-microstructure uX-ray CT origin (medical field, but the thickness definition and the algorithm are purely geometric and apply to any binary voxel object, such as lattice or wall structures)
- reported-results: run times of tenths of a second for test volumes versus 186 s for conventional (example run in figure); scaled variants (0.5, 0.25) faster still; accuracy compared with 2D ground truth
- stated-limitations: polygonal dilation approximates spheres; no 3D ground truth (too costly)
- implementations-mentioned: pip-installable Python module "localthickness" (depends on NumPy and edt); BoneJ and PoreSpy as comparisons (licences not checked here; T11)
- follow-up: Hildebrand & Ruegsegger 1997 J. Microsc. 185:67-75 (Wiley, not read); Dougherty & Kunzelmann 2007 "Computing local thickness of 3D structures with ImageJ" (Microsc. Microanal.; Cambridge, not read); ORMIR_XCT arXiv:2309.04602 (ridge optimisation, bone-related)
### geometrical-operations-nurbs-surfaces_beer_2022
- cite: Beer, G. (2022). Algorithms for geometrical operations with NURBS surfaces. arXiv:2210.13160v1 [math.NA], 24 Oct 2022.
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2210.13160 (library/geometrical-operations-nurbs-surfaces_beer_2022.pdf/.txt)
- found: 2026-11-12 WebSearch "closest point projection B-spline OR NURBS surface Bezier clipping ..."
- areas: T05
- stages: N (point-to-CAD-face assignment and signed distance to trimmed or untrimmed NURBS faces)
- data-levels: D4 (points or mesh vertices against a CAD surface)
- summary: Short algorithm paper from the isogeometric-analysis community: constructing NURBS surfaces through given points, and iterative computation of the minimum distance from a point to a NURBS surface
  (start from a surface point, estimate increments of the local coordinates from tangent vectors, iterate until the distance stops decreasing), plus line-surface and surface-surface intersections. Written for analysis-suitable geometry, not for metrology.
- concepts: closest point on NURBS surface; local-coordinate increment iteration; line-surface and surface-surface intersection; B-spline knot vector
- inputs/outputs: in: NURBS surface and query point; out: minimum distance, local and global coordinates of the closest point
- stated-limitations: iterative local method (outcome depends on the starting point, as for any Newton-type projection; paper gives illustrative iterations in figures); no robustness analysis
- follow-up: the search that found it also listed Ma & Hewitt, CAGD 20 (2003) 79-99 "Point inversion and projection for NURBS curve and surface: control polygon approach" and an improved-exclusion-criteria projection paper (ResearchGate mirrors; publisher walls) and an algebraic point projection paper (MDPI, wall)
### review-geometric-tolerancing-theories-algorithms_feng_1991
- cite: Feng, S.C.; Hopp, T.H. (1991). A Review of Current Geometric Tolerancing Theories and Inspection Data Analysis Algorithms. NISTIR 4509 (report numbered 1990, published February 1991). NIST Factory Automation Systems Division.
- lang: en
- type: report
- tier: T1
- copyright: PD (NIST report)
- read-copy: https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir4509.pdf (NIST; library/review-geometric-tolerancing-theories-algorithms_feng_1991.pdf/.txt)
- found: 2026-11-12 WebSearch "NISTIR ... algorithm testing coordinate metrology software form tolerance reference algorithms minimum zone"
- areas: T05 (also P0-02 formal tolerancing theory)
- stages: N
- data-levels: D4
- summary: Review of dimensioning-and-tolerancing theories (requirements for a theory, traditional and modern theories) and of algorithms for analysing inspection data. The fitting chapter formulates the criteria as optimisation problems on a substitute feature:
  least sum of distances, total least squares, two-sided minimax, one-sided minimax (material side matters), smallest circumscribed and largest inscribed features (circles, spheres, cylinders). Then algorithms for minimum tolerance zones: straightness and flatness via the medial axis transformation, circularity, cylindricity etc., and soft functional gauging as a way to verify against the function rather than the substitute geometry.
- concepts: substitute feature; Lp-norm fitting; two-sided / one-sided minimax; smallest circumscribed; largest inscribed; medial axis transformation for straightness / flatness; soft functional gauge; minimum tolerance zone
- inputs/outputs: in: inspection points; out: substitute feature and tolerance zone
- stated-limitations: 1990 state of the art; no CT
- follow-up: Shakarji 1998 ATS entry; NPL Chebyshev reports (entries above)

### one-two-sided-fitting-algorithms-industrial-software_shakarji_2000
- cite: Shakarji, C.M. (c. 2000; year not printed, latest reference 1998). Evaluation of one- and two-sided geometric fitting algorithms in industrial software. NIST short paper (tsapps.nist.gov pub_id=822081).
- lang: en
- type: report
- tier: T1
- copyright: PD (NIST author)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=822081 (NIST-hosted; library/one-two-sided-fitting-algorithms-industrial-software_shakarji_2000.pdf/.txt)
- found: 2026-11-12 WebSearch "NISTIR ... algorithm testing coordinate metrology ..."
- areas: T05
- stages: N (verification of fitting software)
- data-levels: D4
- summary: Extends the NIST least-squares reference-algorithm programme (response to a 1988 alert about fitting software) to minimum-zone (Chebyshev), maximum-inscribed and minimum-circumscribed fits. Objective functions of these fits are non-differentiable with the global minimum hidden among local minima,
  so downhill methods such as Levenberg-Marquardt are unsuitable; the reference algorithms use a derivative-free simulated-annealing minimiser, with correctness prioritised over speed. Reference coverage: minimum zone for lines, planes, circles, spheres, cylinders, cones; MI / MC for circles, spheres, cylinders.
  A comparison on two industrial packages (anonymous A and B; data sets under 200 points, simulated measurement and form errors of 0.1-1.0 percent of feature size, ten data sets per geometry) classes results as acceptable (<10 percent of the introduced error), bad (10-50 percent) or failure (>50 percent or no result).
- concepts: minimum zone / MI / MC reference algorithms; simulated annealing; non-differentiable objective; comparison of objective values to decide which fit is better; acceptable / bad / failure classes
- reported-results: both packages showed failures, e.g. for maximum-inscribed spheres and cylinders and minimum-circumscribed spheres; one package had many sphere failures; circles were handled well (counts in the paper's tables); the author calls the results alarming
- stated-limitations: only two packages compared; authors acknowledge five would be preferable
- implementations-mentioned: NIST reference algorithms (not published in this paper)

### atep-cms-algorithm-testing-program_diaz_1995
- cite: Diaz, C. (1995). Algorithm Testing and Evaluation Program for Coordinate Measuring Systems: Long Range Plan. NISTIR 5651, NIST Manufacturing Systems Integration Division, May 1995.
- lang: en
- type: report
- tier: T1
- copyright: PD (NIST notice: employee work, not subject to copyright)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=821104 (NIST-hosted; library/atep-cms-algorithm-testing-program_diaz_1995.pdf/.txt)
- found: 2026-11-12 WebSearch "NISTIR ... algorithm testing coordinate metrology ..."
- areas: T05 (also P0-07)
- stages: N, R (verification of software)
- data-levels: D4
- summary: Describes the NIST special test service for fitting software in coordinate measuring systems: customers receive NIST-generated data sets, return their fit results, NIST computes results with the Algorithm Testing System reference algorithms and compares;
  based on the ASME B89.4.10 draft standard. The plan sets out the planned evolution (other fit objectives such as minimum zone and datum fits, further features), as a long-range plan for a calibration advisory group.
- concepts: ATEP-CMS; ATS (data generator, reference algorithms, comparator); special test service; ASME B89.4.10 working group
- stated-limitations: planning document; least-squares coverage at that date
- follow-up: Shakarji 1998 (entry above); Shakarji c.2000 (entry above)
### cmm-software-geometry-uncertainties_shakarji_2004
- cite: Shakarji, C.M.; Raffaldi, J. (2004). Evaluating Coordinate Measuring Machine Software Geometry Uncertainties Using National and International Standards. Measurement Science Conference, Anaheim, 12-16 Jan 2004. (A companion paper, Shakarji & Raffaldi 2003, "Should You Be Concerned With Software Measurement Uncertainty?", International Dimensional Workshop, Nashville, May 2003, was read and overlaps; it is not a separate entry.)
- lang: en
- type: conference
- tier: T2
- copyright: PD for the NIST author's part; co-author from a company (treated as FR if in doubt); hosted by NIST
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=822115 (library/cmm-software-geometry-uncertainties_shakarji_2004.pdf/.txt; companion 2003 paper pub_id=822070 in library/software-measurement-uncertainty-concern_shakarji_2003.*)
- found: 2026-11-12 WebSearch "NISTIR ... algorithm testing coordinate metrology ..."
- areas: T05 (also P0-06 task-specific uncertainty, software contribution)
- stages: N, Q
- data-levels: D4
- summary: Software and calculations are a recognised contributor in the ISO/TS 14253-2 uncertainty list and are usually ignored in budgets. The paper gives the history of software as an error source in coordinate metrology (the 1988 alert and "methods divergence", errors up to 50 percent relative in accepting bad or rejecting good parts, one-sided and two-sided fitting software problems),
  classifies types of errors and causes of software uncertainty, and lists practical steps for users: use other parties' testing (national laboratories such as NIST's ATEP-CMS and the PTB), calibrated artefacts, cross-checks with other software, simple cases with known answers, and intuition and pictures.
- concepts: software uncertainty contribution; methods divergence; ISO/TS 14253-2 uncertainty contributors; ISO/IEC 17025 software validation clause (5.4.7); testing by national laboratories; calibrated artefacts as software checks
- inputs/outputs: guidance for validating fitting and statistical software
- reported-results: relative errors up to 50 percent attributed to least-squares fitting differences (as stated, citing earlier work)
- stated-limitations: guidance paper; no new quantitative uncertainty model
- follow-up: Shakarji c.2000 and 1998 entries; EUCoM / T01 uncertainty entries (software contribution)
