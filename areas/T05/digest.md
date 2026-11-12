# T05 — Dimensional evaluation and GD&T / GPS algorithms, ISO 16610 filters, wall thickness — digest

pass-state: track complete 2026-11-12 (t05-agent)
progress: pass finished with 29 entries in sources.md (27 literature entries, 2 standard-preview entries), 3 exclusions (excluded.md), about 40 blocked or metadata-only leads in log.md, 0 supplanted.
OpenAlex was not used; discovery ran through WebSearch, Crossref, NPL / NIST repositories, arXiv, J-STAGE (landing pages only) and publisher or conference sites that answered without a wall.

## L3 area overview

Scope: stage N (dimensional evaluation) at data levels D2-D4: signed deviation to CAD and point-to-face assignment, feature fitting (least squares, minimum zone / Chebyshev, maximum inscribed / minimum circumscribed),
GD&T characteristic evaluation, ISO 16610 profile and areal filters, wall thickness, warpage, sampling, reference data for fitting software.
Keys are entries in `sources.md` of this folder unless marked P0-xx / T0x.

Central observations (descriptive):
- Nearly all fitting and tolerance-assessment literature found is written for CMM-type point sets; only a thin layer states a CT link (data are points from any source, D4).
  Methods need D4 (points or a mesh); the CT-specific consequences (point density from a surface mesh, non-uniform sampling, voxel noise) enter only through the sampling and weighting papers.
  Wall thickness is the one topic with methods that also run on D2-D3 grids (distance-field local thickness) as well as on D4 meshes (ray, sphere, shrinking-sphere).
- The reference-software and testing thread is well documented by NIST and NPL in free, public-domain or Crown-copyright reports (ATS, ATEP-CMS, null-space data generation, Chebyshev reference software);
  the ISO 10360-6 test (Gaussian only) is recorded as a standard entry. The same sources state that no standard test covers minimum-zone, maximum-inscribed and minimum-circumscribed fits, and that an industrial intercomparison found failures there.
- Least-squares is covered by exact reference algorithms (SVD for planes and lines, Levenberg-Marquardt / Gauss-Newton for the rest, stable parametrisations, starting values); minimum-zone and related fits are documented as hard (non-differentiable, hidden minima) with several algorithm families:
  mathematical programming and combinatorial / convex-hull methods (NPL), derivative-free annealing (NIST), Voronoi-diagram search for constrained least-squares circles and spheres (NIST), exhaustive enumeration (IMEKO paper), and a chronology of cylindricity methods (GA, simplex, Hough-like control planes, algebraic).
- Phase 0 open questions touched: the "operative measurand" gap (P0-02 frizza_2024) meets the continuous-least-squares definitions and sampling-weight results in srinivasan_2012 and the specification-as-constraint formulation in forbes_1999;
  ISO 1101 partitioning is touched only by the partitioning remarks in srinivasan_2012 and by cylinder detection (rabbani_2005); the default roundness filter and probe-tip gap is not answered (only the sampling-vs-uncertainty sources below).
- ISO 16610 filters: one standard preview (ISO/TS 16610-31:2010) and one open comparison paper (SSA vs Gaussian) are held; the other family members (spline, morphological, wavelet, areal) are metadata leads behind walls.

## Topics and coverage (L2)

1. Least-squares (Gaussian) feature fitting: algorithms and numerics (N; D4)
   - NIST reference algorithms for planes, lines, circles, spheres, cylinders, cones, tori: SVD / eigen for linear elements, Levenberg-Marquardt with normalised parameters and derivative checks [ls-fitting-nist-ats_shakarji_1998].
   - NPL step-by-step Gauss-Newton algorithms with stable parametrisations, linear start values for circles and spheres [least-squares-best-fit-geometric-elements_forbes_1989].
   - Circle fit with a full-Newton Levenberg-Marquardt variant avoiding divergence and large-radius cancellation [circle-fit-numerically-stable_abdul-rahman_2015].
   - Survey of why least squares prevails, total least squares, inertia-ellipsoid view, continuous (integral) formulation and weighting for non-uniform sampling [enduring-appeal-ls-fitting_srinivasan_2012].
   - Related held elsewhere: T01 sensitivity matrices for Gaussian-associated features (forbes 2022); T04 constrained least-squares planar datum fits.
2. Chebyshev / minimum-zone / maximum-inscribed / minimum-circumscribed fitting (N; D4)
   - NPL / PTB / CWI Chebyshev reference software: constrained optimisation, projection and "linear" methods, essential-subset and convex-hull methods, independent testing [chebyshev-best-fit-geometric-elements_anthony_1993].
   - NIST derivative-free (annealing) reference algorithms and an industrial intercomparison with failures for inscribed / circumscribed spheres and cylinders [one-two-sided-fitting-algorithms-industrial-software_shakarji_2000].
   - Constrained least-squares inscribed / circumscribed circles and spheres via nearest / furthest-neighbour Voronoi diagrams [constrained-ls-circles-spheres-algorithms_shakarji_2018].
   - Review of fitting criteria and minimum-tolerance-zone algorithms (medial axis transform for straightness / flatness) [review-geometric-tolerancing-theories-algorithms_feng_1991].
   - Cylindricity: exhaustive-triple method plus a 1978-2003 chronology [minimum-zone-cylindricity-cmm-data_ravindra_2007]; Japanese minimum-zone papers (abstract level) [minimum-zone-form-errors-method_shimokawabe_1984].
   - Cylinder detection by sequential Hough transform on the Gaussian sphere [hough-transform-cylinders-point-clouds_rabbani_2005].
   - 2D minimum-zone line by convex hull and antipodal pairs (listing inside [enduring-appeal-ls-fitting_srinivasan_2012]).
3. Tolerance assessment as optimisation; free-form and signed deviation to a nominal (N; D4)
   - Specifications as parametrised curves / surfaces with parameter and form constraints, over- and under-tolerancing, template matching, part mating [geometric-tolerance-assessment_forbes_1999]; harness modules for optimisation software and distance functions with gradients for explicit, implicit and parametric surfaces [algorithms-geometric-tolerance-assessment_butler_1994].
   - Point-to-NURBS distance by iteration [geometrical-operations-nurbs-surfaces_beer_2022]; sign of the deviation for defective meshes: generalised winding numbers with hierarchical evaluation [fast-winding-numbers-soups-clouds_barill_2018], offset-surface signed fields [signed-distance-fields-polygon-soup_xu_2014].
   - Warpage as per-vertex deviation to CAD after ICP, with five scalar metrics and the normal-direction failure mode [warpage-metrics-composite-components_martin_2021].
   - Blocked leads (log): free-form minimum-zone profile (interior point, SQP, PCA zone fitting, medial axis), NURBS point inversion (Ma & Hewitt 2003), Baerentzen & Aanaes pseudonormals.
4. Sampling, point density and uncertainty of form errors (N; D4)
   - Weighted fitting for non-uniform sampling and convergence from discrete to continuous definitions [enduring-appeal-ls-fitting_srinivasan_2012].
   - Roundness uncertainty versus number of points and phase: N = 2.2 M / sqrt(G) for a single highest-order harmonic M (abstract-level) [roundness-uncertainty-number-of-points_kusojin_1984].
   - Software as an uncertainty contributor (ISO/TS 14253-2 list, ISO/IEC 17025) [cmm-software-geometry-uncertainties_shakarji_2004].
   - Blocked leads: Mian 2019, statistical sampling strategies for geometric tolerance inspection, flatness point-selection papers, MDPI roundness-density study.
5. Reference data and testing of fitting software (N, R; D4)
   - NIST ATS / ATEP-CMS [ls-fitting-nist-ats_shakarji_1998, atep-cms-algorithm-testing-program_diaz_1995]; NPL null-space reference-data generation [strategies-testing-form-assessment-software_cox_1999, validation-cmm-form-assessment-software_cox_2001];
     ISO 10360-6 (Gaussian features, normative data generation, performance values) [iso-10360-6-gaussian-associated-features-software-test_iso_2001].
   - Forbes et al. 2016 Metrologia on reference pairs with numerical sensitivity and uncertainty: blocked lead.
6. ISO 16610 profile and areal filters (N; D4, with CT surfaces as a stated application area in blocked leads)
   - Robust Gaussian regression filter, ISO/TS 16610-31:2010 preview (M-estimator, local quadratic regression, biweight) [iso-ts-16610-31-robust-gaussian-regression-filter_iso_2010].
   - Alternative to the Gaussian profile filter: singular spectrum analysis, with a map of the filter family (2RC, Gaussian, spline, robust, Fourier / wavelet, EMD, morphological) [ssa-roughness-profile-separation_pang_2025].
   - Blocked leads: Townsend et al. 2017 (areal texture from CT of AM parts; ISO 25178-3 filtering), Seewig / Brinkmann Gaussian regression filters, spline-filter and morphological-filter papers, ISO 16610-71 areal robust filter, ISO 25178-3.
7. Wall thickness (N; D2-D4)
   - Definitions and failure modes: ray, sphere (maximum inscribed sphere), medial axis, voxel / distance field [process-aware-thickness-analysis-cad_baltadouros_2026, epsilon-shapes-thin-features_cabiddu_2017].
   - Algorithms: shrinking sphere with AABB tree and GPU, iterations and timings on meshes up to two million polygons [shrinking-sphere-thickness-3d-objects_inui_2016]; distance-field local thickness on voxel volumes with a faster dilation scheme [fast-local-thickness_dahl_2023].
   - Not found: any open benchmark of ray vs sphere vs medial-axis thickness on CT-derived data, or an uncertainty model for CT wall thickness (blocked: Springer 2025 AM hollow-lattice paper; DGZfP / NDT.net items).
8. Product-standard tolerancing dialects (P0-18 absorbed; EN 755-9, EN 12020-2, ISO 8062, ISO 13920)
   - No algorithm-level literature found beyond what P0-02 already holds (humienny_2021 on extruded profiles); search for evaluation algorithms returned only supplier pages and a paper already in P0-02.

## Gaps and open questions (not answered here)

- ISO 1101 partitioning, default filter and probe tip; SZ / CZ / CZR optionality: no new algorithmic source.
- Statistical size and other ISO 14405 sizes versus ASME: leads only (Peng 2015 thesis; ASME DETC 2018 algorithmic-error paper; both blocked).
- Minimum-zone of free-form surfaces and profile tolerance on tessellated nominals at CT point density: only blocked leads; Chebyshev fits of cones and tori not found.
- Areal and spline / morphological / wavelet filter behaviour on CT-derived surfaces: leads blocked (ScienceDirect, Wiley, IOP, NDT.net).
- Minimum-zone, maximum-inscribed and minimum-circumscribed software testing has no standard counterpart in ISO 10360-6 (per Cox 2001 and Shakarji c.2000); status of later reference-data work (Forbes 2016, blocked).
- The sources that define point-to-face deviation sign conventions, ISO 5459 association for tessellated datums, and Y14.5.1 mathematical definitions were not found as free text in this pass (T04 holds the NIST datum fits).

## Saturation state (track pass, 2026-11-12)

Open, non-walled English sources for this area appear close to saturation for CMM-style fitting and reference-software testing (NIST and NPL repositories mined; remaining items are blocked).
Evidence (last ten distinct queries or steps, new included entries / items screened): ISO 14405 size 0/5 (all walled); NURBS point projection 1/9; wall-thickness CT accuracy 0/9; DGZfP wall-thickness query 0/9;
NIST ATEP-CMS query 4/10; Japanese J-STAGE minimum-zone query 2/15 (abstract level); local thickness query 1/9; cylinder fitting query 1/9; free-form profile 0/9; sampling strategies 0/9.
About 8 new of about 90 screened (roughly 9 percent); the area is not saturated for CT-specific evaluation papers (NDT.net, IOP, Elsevier walls) and for filter papers.

## Terminology (original-language terms collected)

- German: Ausgleichselement (substitute / associated element), Ausgleichsgerade, Ausgleichskreis, Gauß-Ausgleich / Tschebyscheff-Ausgleich (least-squares / Chebyshev fit), Hüllbedingung (envelope), Formabweichung, Messpunktanzahl, Wanddickenmessung, Kugelmethode (sphere method), Filterung (ISO 16610).
- Japanese: 最小領域法 (minimum zone method), 真円度 (roundness), 円筒度 (cylindricity), 球形状誤差 (spherical form error), 測定点数 (number of measured points), 三次元測定機 (CMM), 最適化技法 (optimisation techniques), 肉厚 (wall thickness; not searched successfully).
- English: substitute feature, associated feature, Gaussian association, Chebyshev / minimax fit, minimum circumscribed (MC), maximum inscribed (MI), minimum-zone (MZ), antipodal pair, essential subset, methods divergence, null-space data generation, reference pair, nesting index, biweight, shape diameter function, maximum inscribed sphere (MIS), local thickness, winding number, pseudonormal.

## Access notes for later passes

- Worked without a wall: nvlpubs.nist.gov and tsapps.nist.gov (NIST PDFs; some NIST-hosted ASME items carry an ASME terms stamp and are excluded), eprintspublications.npl.co.uk (NPL report scans; Crown copyright, extracts reproducible with acknowledgement; OCR needed), arxiv.org (15 s crawl delay), www.witpress.com elibrary path (LAMDAMAP papers), www.imeko.org, www.isprs.org, www.cad-journal.net and www.cad-conference.net, openaccess.thecvf.com, www.dgp.toronto.edu, viterbi-web.usc.edu, PMC first article page only, iTeh standard previews (cdn.standards.iteh.ai sample PDFs), J-STAGE landing pages (abstracts).
- Blocked: hindawi download host (403), ninercommons.charlotte.edu (empty / 403), PMC after the second article (reCAPTCHA), ScienceDirect / ResearchGate / Wiley / MDPI / NDT.net / IOP (not retried), link.springer.com (TDM reservation in tdmrep.json), J-STAGE API (maintenance page late in the pass), oar.ptb.de (robots.txt allows only /files/download/ and /resources/show/10.7795/; no record found).
