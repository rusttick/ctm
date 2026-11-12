# T02 — Interpolation and edge / surface determination — digest

pass-state: track complete 2026-11-12 (t02-agent)
progress: pass finished with 15 entries, 2 exclusions, 6 blocked/failed items logged (plus about 8 metadata-only leads), 0 supplanted.

## L3 area overview

Scope: stages H (interpolation and sampling, incl. probabilistic) and I (edge and surface determination, multi-material interfaces, per-point uncertainty); absorbed proposal P0-16 (phase-contrast edge effects).
Phase 0 supplied the threshold-sensitivity and probing-test side (P0-07 Moroni 2016, P0-09 probing artefacts, P0-06 voxel discretisation, P0-08 Glinz 2022).
This pass collected method papers; keys are entries in `sources.md` of this folder unless marked.

Topics and coverage:

1. Surface determination families in CT metrology (I; D2-D3)
   - Taxonomy (threshold global/local, region, boundary; extraction by marching cubes, gravity centre, gradient-maximum along the normal): [surface-determination-technique-industrial-ct_pirillo_2024].
   - Global ISO50 vs adapted local thresholds, user influence, repeatability: [measurement-procedure-dimensional-ct_kraemer_2016]; ISO50 offset up to about 18.5 um on diameters there.
   - Edge-based starts: 3D Prewitt initial contour for multi-material joints [edge-detection-surface-determination-ct_busch_2022]; Canny + third-order Taylor sub-voxeling [pirillo]; watershed on gradient magnitude + elastic surface nets, and DECT fusion with local normal-direction gradient-maximum step [analysis-visualization-industrial-ct_heinzl_2008].
   - Iterative local thresholding for thin gaps with partial volume (geoscience origin, transferable) [iterative-local-thresholding-fracture_deng_2016].
   - Residual edge offset even in ideal monochromatic simulation with a local adaptive threshold; internal vs external feature offsets differ and flip with beam-hardening correction [beam-hardening-errors-ct-dimensional-simulation_tan_2014].
   - Not read (walls): gradient-operator comparisons (Ontiveros 2018, Jimenez 2017/2020, Torralba 2018, Yague-Fabra 2018), Lifton 2015 uncertainty of surface determination, Stopp 2020 sub-voxel multi-material points, Hiller 2012.
2. Multi-material interfaces (I; D2-D3)
   - Prewitt interface detection [busch]; LE/HE dual-energy fusion and fuzzy probability volumes per material [heinzl]; representation vocabulary (fractions vs labels) [multi-material-volumes-modeling_fayolle_2021]; Staude 2014 and Malecek 2025 phase-retrieval leads (below).
   - Gap: no open source gives a sub-voxel interface model between two solid materials of different attenuation with quantified error; the gradient-based multi-material gap paper (Jimenez 2020) is bot-walled.
3. Per-point and per-cell surface uncertainty (I, Q; D2-D4)
   - Heuristic per-point quality flag from sharpness / symmetry / homogeneity of the grey-value transition [local-quality-value-surface-points-ct_flessner_2014] (the 2020 journal version is host-excluded in T01).
   - Probabilistic level-crossing from per-voxel Gaussian uncertainty with spatial correlation: probabilistic marching cubes [probabilistic-marching-cubes-data-driven_athawale_2024] (original Poethkow/Hege 2011-2012 papers and possibilistic variant are leads).
   - Interpolation-order model uncertainty of the iso-surface: linear vs cubic vs WENO, hidden features [isosurface-uncertainty-interpolation-methods_ouermi_2024].
   - Source of per-voxel distributions: Bayesian MCMC reconstruction with confidence-bound volumes [bayesian-ct-dimensional-uncertainty_khoeiniha_2025], GP reconstruction with posterior variance [gp-tomography-reconstruction-uncertainty_dasgupta_2023]; see also T01 [bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019], [monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021].
   - Projection-domain edge blur / position variation model [uncertainty-limits-xray-radiographic-metrology_panas_2020].
   - Gap: no source turns per-voxel variance into per-surface-point standard uncertainty with traceability for CT; PMC-type probabilities are position-in-cell probabilities, not length uncertainties.
4. Probabilistic surface from points (H, I; D4 or D2-derived points)
   - Gaussian-process / Poisson implicit surface with variance field [stochastic-poisson-surface-reconstruction_sellan_2022]. Classical GP implicit surfaces (robotics) appeared in searches but were not read.
5. Interpolation (H)
   - Only model-level treatment found: interpolation order as uncertainty [ouermi]; GP regression as interpolant with variance in reconstruction [dasgupta]; local Taylor/third-order derivatives for sub-voxel location [pirillo].
   - Gap: no open source quantifying the effect of resampling kernel (nearest, linear, cubic, B-spline, Lanczos) on CT dimensional results; search for it returned only medical/radiomics items.
   - P0-04 voxel coordinate reference (centre vs corner) remains unaddressed here: none of the papers read states it; this is carried forward.
6. Phase-contrast / refraction edge effects in lab micro-CT (P0-16; D0-D2)
   - Edge-enhancement fringes in attenuation CT noted in [P0-08 metal-artifacts-attenuation-phase-microct_glinz_2022]; single-distance retrieval methods compared (modified Bronnikov vs SPAR, 50-120 kVp lab data) [single-image-phase-retrieval-comparison_boone_2012].
   - Blocked: Zaprazny 2013 (lab projection processing), Malecek 2025 (localized retrieval for multi-material samples; NDT.net), Staude et al. 2014 BAM record (abstract only; stated that single-distance retrieval reduces the edge enhancement and raises SNR enough for dimensional measurement of small, low-absorbing parts), Lioliou 2026 arXiv preprint (not read).
   - The Phase 0 leads "VUT 2016" and "KIT 2016" could not be identified in the P0-08 files; Malecek (VUT / CEITEC-type group) 2025 and Kraemer & Lanza 2016 (KIT) are the nearest found.
   - Gap: no source quantifying the surface-position shift caused by propagation-based phase effects for a given source size, magnification and material; no source on how threshold or gradient surface methods respond to the fringes.

Data levels: nearly all of the surface methods start from D2 or D3; Heinzl's DECT and the Bayesian / GP reconstruction routes need D0-D1 or two D2 volumes; phase retrieval acts on D1 projections; the point-cloud methods work from D4.
Cross-area: T01 holds the voxel-variance and surface-point-quality (Mueller 2020, excluded host) items; T03 holds PSF / resolution mapping (euspen 2026 lead); T07 holds segmentation proper (Heinzl ch. 2, Fayolle).

Saturation estimate: about 50 % for openly readable items. Open queries (kernels, partial volume, multi-material, local thresholds, GP) returned mostly medical, geoscience or already known items in the last five rounds (under 10 % new relevant open items), but the core CT-metrology surface-determination literature sits behind Elsevier, IOP, MDPI/PMC and NDT.net walls, so the walled cluster is largely uncovered. German theses and Chinese papers were not swept (OpenAlex language filter queries returned nothing; one Chinese NDT paper in a search result is on a host with a known connection problem).

Terminology: surface determination (Oberflaechenbestimmung); surface extraction; ISO50 threshold ("50 % method"); local adaptive threshold; edge offset; sub-voxeling (Subvoxelierung); Canny, Prewitt, Sobel; gradient-maximum along the normal; gravity-centre algorithm; marching cubes; elastic surface nets; watershed; level-crossing probability (LCP); probabilistic / possibilistic marching cubes; Gaussian-process implicit surface; Poisson surface reconstruction; local quality value (LQV); partial-volume effect; mixed voxel; propagation-based phase contrast; single-distance phase retrieval (Bronnikov, Paganin-type, SPAR); dual-energy CT (DECT).

Gaps and open questions carried on:
- Kernel / resampling effect on CT dimensional results; centre vs corner voxel coordinate convention in interpolation (P0-04).
- Quantitative per-surface-point standard uncertainty from voxel variance; link to T01 and to point-cloud covariance (T05).
- Multi-material interface models with sub-voxel accuracy and error bounds; gradient-based multi-material papers are walled.
- Phase-contrast edge-position bias for lab sources; behaviour of surface methods under fringes.
- PSF/ESF-model (sigmoid / error-function) edge fitting appeared only in vendor-neutral slide material (not used); no peer-reviewed open paper read.
- Level-set methods for CT metrology: Chan-Vese named in [pirillo] only.

## L2 topic notes

(See the topic list above; entries are in sources.md.)
