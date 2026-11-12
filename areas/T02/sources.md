# T02 sources (stages H, I)

### surface-determination-technique-industrial-ct_pirillo_2024
- cite: Pirillo, F.; Shao, H.; Petrò, S.; Moroni, G. (2024). A Surface Determination Technique for Dimensional and Geometrical Analysis in Industrial X-ray Computed Tomography. Nanomanufacturing and Metrology 7:20. doi:10.1007/s41871-024-00239-4
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s41871-024-00239-4.pdf (publisher version; local library/surface-determination-technique-industrial-ct_pirillo_2024.pdf/.txt)
- found: 2026-11-12 OpenAlex "surface determination industrial computed tomography dimensional measurement local adaptive threshold"
- areas: T02
- stages: I
- data-levels: D2-D3
- summary: Proposes a sub-voxel surface point method: Canny edge detection supplies start voxels, then each point is moved along the local gradient direction
  to the maximum of the gradient norm using a third-order Taylor expansion of the grey-value profile (root of the second directional derivative).
  Motivated by form (Chebyshev-fit) tolerances, which are more noise-sensitive than least-squares size. Also gives a literature classification of surface determination
  into threshold (global: Otsu, ISO50; local: Phansalkar), region (region growing, Chan-Vese level set, watershed, marker-controlled watershed) and boundary (Canny) methods,
  and of extraction into marching cubes, gravity-centre and gradient-normal-profile maximum methods.
- concepts: Canny + Taylor sub-voxeling; gradient maximum along normal; global vs local threshold; Otsu; ISO50; Phansalkar local threshold; marching cubes; gravity-centre algorithm; skin model; Chebyshev vs least-squares fit
- inputs/outputs: reconstructed volume -> surface point cloud with sub-voxel positions (and triangulation).
- materials/conditions: multi-stepped aluminium part calibrated on a CMM; 150 and 250 kV, several currents/exposure times/orientations; voxel size about 32 um (as stated in text).
- reported-results: compared against other published methods and a commercial package result on diameter, cylindricity, flatness; size errors comparable, form errors improved (stated); specific errors reported in tables (e.g. mean diameter error values of tens of um for some methods).
- stated-limitations: one simple geometry; future work on complex samples.
- follow-up: Yagüe-Fabra gravity-centre algorithm (see T02 torralba entry); Yang et al. marker-controlled watershed SDT

### edge-detection-surface-determination-ct_busch_2022
- cite: Busch, M.; Hausotte, T. (2022). Application of an edge detection algorithm for surface determination in industrial X-ray computed tomography. Production Engineering 16:411-422. doi:10.1007/s11740-021-01100-z
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s11740-021-01100-z.pdf (publisher version; local library/edge-detection-surface-determination-ct_busch_2022.pdf/.txt)
- found: 2026-11-12 OpenAlex "surface determination industrial computed tomography dimensional measurement local adaptive threshold"
- areas: T02
- stages: I
- data-levels: D2-D3
- summary: Replaces the single-grey-value start of initial contour determination by a 3D Prewitt edge-detection step ("3DPM") after pre-filtering,
  so that surfaces and material interfaces are found where no single global grey value fits (metal artefacts, multi-material joints, orientation-dependent grey values).
  Tested on specimens for joining connections: gauge-block gaps (50 um gap), hourglass-type structural-resolution specimen, bore specimen, PTB calotte cube.
- concepts: Prewitt 3D edge operator; initial contour; metrological structural resolution; interface structure resolution; gap detection; artefact tolerance of edge-based contour
- inputs/outputs: reconstructed volume -> initial contour/surface and interface points (then refined by the host software's surface step).
- materials/conditions: multi-material joining specimens; voxel sizes down to about 20 um as stated; calotte-cube centre distances 1.6 to 9.0 mm.
- reported-results: higher structural-resolution and interface resolution than global-threshold start (gaps down to 30 um detected with 3DPM in the bore specimen, as stated); surface artefacts reduced; deviations of calotte distances vs voxel size reported.
- stated-limitations: see paper conclusion (specimen-specific tests; start contour only).
- follow-up: Sub-project C05 of a joining-inspection collaborative research centre (SFB 285), same group.

### measurement-procedure-dimensional-ct_kraemer_2016
- cite: Kraemer, A.; Lanza, G. (2016). Assessment of the Measurement Procedure for Dimensional Metrology with X-ray Computed Tomography. Procedia CIRP 43:362-367 (14th CIRP CAT). doi:10.1016/j.procir.2016.02.018
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://publikationen.bibliothek.kit.edu/1000068277/148787214 (KIT repository; publisher version)
- found: 2026-11-12 OpenAlex "surface determination industrial computed tomography dimensional measurement local adaptive threshold"
- areas: T02, T01
- stages: I, Q
- data-levels: D2-D3
- summary: Experimental split of the CT measurement procedure into scan, reconstruction, thresholding and evaluation, with the user influence in threshold choice isolated.
  Five threshold strategies on the same data: fixed ISO50 value, automatically adapted local thresholds started from ISO50 with different search distances, and a manual user-set value (user-to-user spread).
  Compares to tactile calibration; 25 repeated and 10 reproducibility scans give scan-level repeatability separately from evaluation strategy.
- concepts: ISO50 global threshold; locally adaptive threshold with search distance; user influence; repeatability vs reproducibility of scans; uncertainty per procedure step (cf. ISO 15530-3 substitution); threshold-induced diameter offset vs distance stability
- inputs/outputs: reconstructed volume + threshold strategy -> diameters and distances of ruby spheres / carbon-fibre-rod test object vs calibrated values.
- materials/conditions: ruby spheres and carbon-fibre rods in a test object; 13 um voxel, 8 um focal spot, 127 um detector pixel; CMM reference MPE (1.2 + L/350) um.
- reported-results: fixed ISO50 threshold strategy shows offset up to about 18.5 um on diameters (as stated); adapted thresholds agree well with each other; manual choice varies by user;
  scan repeatability spread at most 1.3 um around mean diameter deviation of 12.75 um (D1); distances less affected by threshold than diameters.
- stated-limitations: single test object; not exhaustive list of influences.
- follow-up: Lifton et al. simulation of threshold influence; Mueller et al. 2012 (T01 blocked)

### iterative-local-thresholding-fracture_deng_2016
- cite: Deng, H.; Fitts, J.P.; Peters, C.A. (2016). Quantifying fracture geometry with X-ray tomography: Technique of Iterative Local Thresholding (TILT) for 3D image segmentation. Computational Geosciences 20:231-244. doi:10.1007/s10596-016-9560-9
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s10596-016-9560-9.pdf (publisher version)
- found: 2026-11-12 OpenAlex "ISO 50 threshold determination edge location bias computed tomography simulation"
- areas: T02
- stages: I
- data-levels: D2-D3
- summary: Local-threshold segmentation of thin gaps with partial-volume voxels: a mask is built by dilating a first fracture estimate so that the histogram inside the mask shows the gap class more strongly,
  a threshold is computed inside the mask, and the mask and threshold are iterated until stable; a multi-scale Hessian (vesselness-type) filter separates planar gaps from pores.
  Compared with other global/local segmentation methods; those others overestimated fracture volume (up to 80 %) and surface area (up to 60 %) by misclassifying fracture edges (as stated).
- concepts: iterative local thresholding; fracture-dilation mask; multi-scale Hessian filter; partial-volume effect on thin apertures; histogram separability
- inputs/outputs: reconstructed volume -> binary gap/matrix segmentation and aperture geometry.
- materials/conditions: limestone cores (geological, not engineered); the thin-gap / partial-volume problem transfers to cracks and delaminations in engineered parts (transfer rationale: purely image-processing method).
- reported-results: as in summary; comparison methods and permeability effects stated in paper.
- stated-limitations: granular rock matrix specific filter design; sub-voxel apertures rely on the filter.
- follow-up: Voorn et al. multi-scale Hessian fracture filter

### probabilistic-marching-cubes-data-driven_athawale_2024
- cite: Athawale, T.M.; Zhe, S.; Johnson, C.R.; Pugmire, D. et al. (2024). Data-Driven Computation of Probabilistic Marching Cubes for Efficient Visualization of Level-Set Uncertainty. EuroVis 2024 Short Papers. doi:10.2312/evs.20241071
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: https://www.osti.gov/servlets/purl/2406718 (OSTI accepted manuscript; the Eurographics version is CC BY)
- found: 2026-11-12 OpenAlex "probabilistic marching cubes level-set crossing probability uncertain isosurface"
- areas: T02
- stages: H, I, Q
- data-levels: D2-D3 (any scalar volume with a per-voxel mean and covariance)
- summary: Probabilistic marching cubes (PMC; Pöthkow, Weber, Hege 2011) treats the eight vertex values of each grid cell as a multivariate Gaussian and computes the probability that the iso-level passes through the cell
  (level-crossing probability, LCP), which is a per-cell surface-position uncertainty map. Because the multivariate Gaussian has no closed-form integral, Monte Carlo sampling is used.
  This paper reduces sampling through an eigenvalue decomposition of the cell covariance (few dominant eigenvalues) and an adaptive probability model; speedups of up to 3.38 times on synthetic and 2.30 times on real data with negligible differences (as stated).
  The cited PMC cost was 194 min for a 432 x 219 x 68 grid with eight samples per cell on one core (as stated in the paper's intro).
- concepts: probabilistic marching cubes; level-crossing probability; multivariate Gaussian noise model with spatial correlation; Monte Carlo sampling; FunMC2 parallel filter; uncertain isosurface
- inputs/outputs: voxel-wise mean field and covariance (ensemble or model) + iso-value -> per-cell crossing probability map.
- materials/conditions: general scalar fields (synthetic Ackley-function ensembles; real simulation datasets); not CT-specific, transfers to any reconstructed volume that has per-voxel uncertainty (e.g. the voxel-variance outputs collected in T01).
- reported-results: speedups above; correlated vs independent noise models give different cell probabilities (attributed to the PMC paper).
- stated-limitations: cost of sampling for correlated Gaussian; Gaussian assumption.
- implementations-mentioned: FunMC2 (multi-core / GPU filter; Wang et al. 2023)
- follow-up: Pöthkow, Petz, Hege 2012 doi:10.1615/Int.J.UncertaintyQuantification.2012003958 (approximate LCP; Begell DL); He et al. 2015 possibilistic marching cubes doi:10.1615/Int.J.UncertaintyQuantification.2015013730; T01 voxel-variance sources.

### uncertainty-limits-xray-radiographic-metrology_panas_2020
- cite: Panas, R.M.; Cuadra, J.A.; Mohan, K.A.; Morales, R. (2020). A Systems Approach to Estimating the Uncertainty Limits of X-Ray Radiographic Metrology. Journal of Micro and Nano-Manufacturing 8(4). doi:10.1115/1.4049421 (LLNL preprint LLNL-JRNL-758624 read)
- lang: en
- type: report
- tier: T2
- copyright: PD
- read-copy: https://www.osti.gov/servlets/purl/1765796 (OSTI, US DOE lab preprint)
- found: 2026-11-12 OpenAlex "surface determination uncertainty CT point-wise uncertainty of surface position from image noise"
- areas: T02, T01
- stages: I, Q
- data-levels: D0-D1 (radiographs; step toward reconstruction)
- summary: Signal Variation Flow Graph (SVFG) model: analytical propagation of variation in radiographs through five basis models (energy, intensity, length, blur, position).
  The blur model treats edge sharpness as a convolution with a PSF whose width combines source size, object scatter, detector cross-talk and motion; edge profiles of a rolled-edge roll bar with a scatter plate are used to measure it at several locations between source and detector.
  Presented as first step toward uncertainty of reconstructions, so the edge-position uncertainty in projections feeds later edge location in D2.
- concepts: SVFG; 1D blur model; PSF from edge profile; rolled-edge blur artefact; edge position variation; scatter PSF
- inputs/outputs: radiographic system parameters -> predicted variation in edge position, blur and intensity.
- materials/conditions: micro-/nano-scale X-ray radiography set-up; edge resolution at the 100 nm scale (motion PSF about 200 nm FWHM as stated).
- stated-limitations: radiography only; reconstruction uncertainty not yet modelled.

### stochastic-poisson-surface-reconstruction_sellan_2022
- cite: Sellán, S.; Jacobson, A. (2022). Stochastic Poisson Surface Reconstruction. ACM Transactions on Graphics 41(6):227. doi:10.1145/3550454.3555441 (arXiv:2206.15236)
- lang: en
- type: preprint
- tier: T3
- copyright: OL:arXiv-CC-BY-NC-SA-4.0 (licence as listed by OpenAlex for the arXiv copy)
- read-copy: https://arxiv.org/pdf/2206.15236 (arXiv v2)
- found: 2026-11-12 OpenAlex "kriging OR Gaussian process surface reconstruction point cloud uncertainty implicit surface"
- areas: T02
- stages: H, I (surface from points), N-adjacent
- data-levels: D4 (oriented point cloud); also D2-derived surface points with normals
- summary: Recasts Poisson surface reconstruction as a Gaussian process over the implicit function: the surface is the zero level set of the mean, and the variance field gives the likelihood that any point in space is on the surface or inside the solid.
  Statistical queries (probability of containment, where to scan next for information gain) become possible; the point-cloud input with normals is the only data used.
- concepts: Poisson surface reconstruction (PSR); Gaussian process implicit function; mean and variance field; probability of a point being inside; information-gain scan planning
- inputs/outputs: oriented point cloud -> implicit-function mean and variance on a grid; probabilistic inside/outside and surface likelihood.
- materials/conditions: computer-graphics scans; not CT-specific. Transfer rationale: purely mathematical surface-from-points method applicable to CT surface points that carry normals.
- stated-limitations: see paper (assumes input normals; variance depends on grid and priors).
- implementations-mentioned: not stated in the part read.
- follow-up: Kazhdan et al. 2006 Poisson surface reconstruction; Williams & Fitzgibbon 2007 GP implicit surfaces

### single-image-phase-retrieval-comparison_boone_2012
- cite: Boone, M.N.; Devulder, W.; Dierick, M.; Brabant, L.; Pauwels, E.; Van Hoorebeke, L. (2012). Comparison of two single-image phase-retrieval algorithms for in-line x-ray phase-contrast imaging. Journal of the Optical Society of America A 29(12):2667-2672. doi:10.1364/josaa.29.002667
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://biblio.ugent.be/publication/3063471/file/3063484.pdf (university repository, publisher reprint made available with permission)
- found: 2026-11-12 OpenAlex "Paganin single-image phase retrieval laboratory microfocus source polychromatic edge fringes"
- areas: T02 (P0-16)
- stages: E, I (refraction edge enhancement before surface determination)
- data-levels: D1 (phase retrieval on projections)
- summary: In micro-CT with a microfocus source, refraction adds edge-enhancement fringes to the transmission images, and reconstruction then shows edge artefacts. Two single-distance retrieval methods are compared on simulated and real data:
  the modified Bronnikov algorithm (pure-phase object assumption) and simultaneous phase-and-amplitude retrieval (SPAR; homogeneous-object assumption).
  Data at 50, 90 and 120 kVp are used; the mean detected photon energy changes the attenuation of the sample and the retrieval parameter mu/delta.
- concepts: in-line phase contrast; modified Bronnikov algorithm; SPAR (homogeneous object, Paganin-type); MTF50 of the retrieved image; cupping from violated pure-phase assumption; heterogeneous-object failure
- inputs/outputs: single projection per angle + mu/delta ratio -> retrieved projection (attenuation-proportional) for FBP.
- materials/conditions: simulated homogeneous and semi-homogeneous phantoms; experimental lab scans at three tube voltages; a synchrotron limestone-with-water example is shown for heterogeneity.
- reported-results: both methods similar for low attenuation; with rising attenuation the Bronnikov variant gives cupping; SPAR quality stays constant (authors prefer SPAR on that basis); both fail for heterogeneous objects (phase artefacts left or inclusions blurred).
- stated-limitations: homogeneous-object or pure-phase assumptions; phantoms are limiting cases.
- follow-up: Beltran et al. 2011 multi-material interface-specific retrieval (doi:10.1088/0031-9155/56/23/002; biological, mathematics transfers); Staude et al. 2014 (BAM lead, in log).

### beam-hardening-errors-ct-dimensional-simulation_tan_2014
- cite: Tan, Y.; Kiekens, K.; Welkenhuyzen, F.; Angel, J.; De Chiffre, L.; Kruth, J.-P.; Dewulf, W. (2014). Simulation-aided investigation of beam hardening induced errors in CT dimensional metrology. Measurement Science and Technology 25(6):064014. doi:10.1088/0957-0233/25/6/064014
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://lirias.kuleuven.be/retrieve/220269b7-ee39-4e20-864d-7369324212f8 (KU Leuven repository, author manuscript)
- found: 2026-11-12 OpenAlex "local adaptive threshold CT dimensional metrology comparison of surface determination methods"
- areas: T02
- stages: I (edge offset of the surface step), D/E (beam-hardening correction)
- data-levels: D0-D2 (simulated polychromatic and monochromatic scans, reconstruction, local adaptive thresholding)
- summary: Simulation of a pin inside a stepped cylinder with polychromatic and monochromatic sources, with and without beam-hardening correction (BHC), measured with a local adaptive threshold. Shows the edge offset of internal vs external features,
  how it flips direction or grows with no or over-corrected BHC, and a diameter discontinuity where the pin enters the surrounding material that can be used to tune BHC polynomial coefficients.
  Proposes a case-dependent calibration object to derive BHC coefficients and edge-offset correction terms.
- concepts: edge offset; local adaptive thresholding; internal vs external feature offset; BHC polynomial coefficient tuning; discontinuity-minimisation criterion; case-dependent calibration artefact
- inputs/outputs: simulated or real scans of the step-cylinder-with-pin object -> diameter/distance deviations vs section, edge-offset correction terms.
- materials/conditions: steel pin in steel step cylinder; voltages about 200-210 kV (as in tables); simulation vs real scan comparison; commercial packages named only as the tools used.
- reported-results: even with monochromatic source and no scatter, a non-zero edge offset remains with the local adaptive threshold (stated); pin discontinuity about 2.5 um with no BHC and 3.5 um over-corrected, near zero with optimised BHC;
  an edge offset correction from the calibration object reduces but does not remove errors in plane distances; a single offset term is insufficient where internal and external features coexist (as stated).
- stated-limitations: feature-dependent errors and scatter differences between artefact and part.
- follow-up: Dewulf, Tan, Kiekens 2012 CIRP Annals (BHC in CT metrology); Lifton thesis 2015 (Southampton, blocked)

### analysis-visualization-industrial-ct_heinzl_2008
- cite: Heinzl, C. (2008). Analysis and Visualization of Industrial CT Data. Doctoral thesis, TU Wien. doi:10.2312/diss.20098220
- lang: en
- type: thesis-phd
- tier: T2
- copyright: FR
- read-copy: https://repositum.tuwien.at/bitstream/20.500.12708/13414/2/Heinzl%20Christoph%20-%202008%20-%20Analysis%20and%20visualization%20of%20industrial%20CT%20data.pdf (thesis repository)
- found: 2026-11-12 OpenAlex "subvoxel edge detection CT dimensional metrology"
- areas: T02, T07 (segmentation), T01
- stages: I, J, Q
- data-levels: D2-D3 (chapter 3 and 4 need two reconstructed volumes: a low-energy and a high-energy scan)
- summary: Three surface-extraction pipelines for metrology. (Ch. 2) Homogeneous workpieces: edge-preserving pre-filtering, 3D watershed on the gradient-magnitude image to produce a binary volume, then constrained elastic surface nets to a smooth feature-preserving mesh;
  compared against global (Otsu) thresholding with CMM-measured diameters. (Ch. 3) Multi-material parts: dual-energy CT workflow that registers a low-energy and a high-energy scan and fuses them
  (accuracy of the low-energy set where its gradient edges are valid, robustness of the high-energy set near artefacts), followed by a local adaptive surface step that moves initial surface points along the normal to the gradient-magnitude maximum.
  (Ch. 4) Statistical analysis of multi-material parts: local histogram analysis gives probability density functions and posteriors, i.e. fuzzy probability volumes per material, with uncertainty visualisation.
- concepts: watershed on gradient magnitude; constrained elastic surface nets; Otsu global threshold; local adaptive surface extraction along normals; dual-energy CT (DECT) fusion; probability volumes / fuzzy segmentation; actual-nominal comparison
- inputs/outputs: ch.2 one volume -> mesh; ch.3 LE + HE volumes -> fused volume + surface; ch.4 two volumes -> per-material probability volumes.
- materials/conditions: industrial test part and components (including a terminal block with metal and plastic); CMM reference measurements.
- reported-results: ch.2 pipeline vs Otsu on diameters (deviations of tens of um; workpiece three: mean deviation of +/- 36 um to the CAD model where global thresholding left holes, as stated); ch.3 for the terminal block the mean deviation per inspection feature fell by about a third vs the LE set and nearly a half vs the HE set (as stated).
- stated-limitations: base CT device accuracy and calibration out of scope; results shown on a few components.
- follow-up: Kasperl 2005 (FAU, industrial CT artefact reduction; P0-08 lead); Steinbeiss-type local surface step (via Pirillo entry)

### local-quality-value-surface-points-ct_flessner_2014
- cite: Fleßner, M.; Müller, A.; Helmecke, E.; Hausotte, T. (2014). Evaluating and visualizing the quality of surface points determined from computed tomography volume data. MacroScale 2014, Recent developments in traceable dimensional measurements. doi:10.7795/810.20150223A
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://oar.ptb.de/files/download/810.20150223A.pdf (PTB Open Access Repository; no rights statement found on the record page or in the PDF)
- found: 2026-11-12 WebSearch "surface determination industrial CT ... edge spread function model fitting ..."
- areas: T02, T01
- stages: I, P, Q
- data-levels: D2-D3 (plus any surface dataset produced by an arbitrary algorithm)
- summary: Assigns a Local Quality Value (LQV) to each point of an extracted surface from the volume data near it. Variants: sharpness and symmetry of the grey-value transition along the surface normal;
  homogeneity of grey values in a patch tangent to the surface; combinations. Colour-coded 3D display marks low-quality points (beam-hardening streaks, noise, rounded edges, fixture contact).
  Related per-volume quality indicators cited: histogram two-level criterion (Reiter), Shannon entropy of grey values (Schielein), uncertainty map of metal-artefact-reduction-modified voxels (Amirkhanov), per-voxel Bayesian classification giving a 'material interface probability' (Heinzl, see entry).
- concepts: local quality value (LQV); transition sharpness and symmetry; surface-point quality; rounded-off edges; fixture-induced grey-value variation
- inputs/outputs: volume + extracted surface points with normals -> scalar quality per surface point (a flag, not a calibrated standard uncertainty).
- materials/conditions: two touching steel spheres (5 and 6 mm) at 130 kV; hollow acrylic step cylinder (45 mm high, 42 mm max diameter); aluminium cylinder (12 x 18 mm) with tape layers.
- reported-results: qualitative: low LQV flags the incorrectly determined surface at streaks, near edges, at longer penetration lengths and at the tape (stated).
- stated-limitations: indicator only; relation to dimensional error not quantified in this paper.
- follow-up: Müller, Butzhammer, Wohlgemuth 2020 doi:10.1515/teme-2019-0116 (excluded host, see T01); Fleßner et al. (P0-09 structural-resolution entry).

### gp-tomography-reconstruction-uncertainty_dasgupta_2023
- cite: Dasgupta, A.; Graziani, C.; Di, Z.W. (2023). Simultaneous Reconstruction and Uncertainty Quantification for Tomography. arXiv:2103.15864v2 [stat.AP]
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2103.15864 (arXiv v2)
- found: 2026-11-12 WebSearch "Gaussian process regression sub-voxel surface position X-ray computed tomography uncertainty per surface point"
- areas: T02, T01
- stages: H (probabilistic interpolation), C/D-adjacent (reconstruction), Q
- data-levels: D0-D1 as input (projections); output D2-like image with per-pixel variance
- summary: Treats tomographic reconstruction as Gaussian process regression: a prior over the object with kernel mixtures (length scales), heteroscedastic measurement-noise models, hyperparameters by maximising likelihood (replacing regularisation parameters);
  the posterior mean is the reconstruction and the posterior covariance diagonal is a per-pixel uncertainty. Reported to give reconstructions comparable to regularised iterative solvers, with uncertainty under several noise models.
- concepts: Gaussian process regression; kernel mixture; heteroscedastic noise; posterior variance; hyperparameter marginal likelihood; ill-posedness as uncertainty
- inputs/outputs: sinogram/projections + noise model -> reconstructed image (posterior mean) and uncertainty (posterior variance).
- materials/conditions: 2D test images with various noises (not CT-metrology specific). Transfer: purely mathematical.
- stated-limitations: 2D only in this paper (3D extension said to be possible slice by slice); cost of GP inference.
- follow-up: Svensson et al. GP tomography for stellarator emissivity (cited inside); relation to T01 voxel-variance sources.

### bayesian-ct-dimensional-uncertainty_khoeiniha_2025
- cite: Khoeiniha, N.; Guerrero, P.; van Leeuwen, T.; Dewulf, W. (n.d., about 2025). Bayesian Uncertainty Quantification and Regularized Reconstruction for CT-Based Dimensional Metrology. Manuscript, CWI repository record 35722 (venue and year unknown)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://ir.cwi.nl/pub/35722/35722.pdf (CWI repository manuscript)
- found: 2026-11-12 WebSearch "Gaussian process regression sub-voxel surface position ... uncertainty per surface point"
- areas: T02, T01
- stages: H/I (voxel distribution to upper/lower grey-value models), Q
- data-levels: D0-D2 (projections in, reconstructed volume with per-voxel distribution out)
- summary: Fast regularised MCMC reconstruction (sTV vs Tikhonov regularisation; Metropolis-adjusted Langevin sampling with step size tuned to the Lipschitz constant, "LipMALA") gives a distribution per voxel.
  The distribution is turned into three grey-value volumes (central value, upper and lower confidence bound); bi-directional and uni-directional length measurements on each give a task-specific measurement uncertainty on real scans (step gauge block, a manifold part).
  Stated to need far fewer simulations than classic Monte Carlo.
- concepts: Bayesian reconstruction; MALA / LipMALA; sTV vs Tikhonov regularisation; per-voxel posterior; triplet (centre, upper, lower) grey-value volumes; length measurement on each bound
- inputs/outputs: projections -> per-voxel mean and confidence bounds -> length intervals.
- materials/conditions: real CT data of a step gauge block and a manifold; detector pitch 0.2 mm; source-detector distance 1091.9 mm; lengths 3.5 to 26.5 mm (tables).
- reported-results: lengths from the three volumes agree within a few um on the gauge-block lengths (tables); confidence-bound lengths bracket the reference for the manifold example (as shown in tables).
- stated-limitations: only reconstruction noise; geometry parameters not yet included.
- follow-up: T01 Bayesian reconstruction entry (chapdelaine 2019); Dewulf group Monte Carlo reconstruction.

### isosurface-uncertainty-interpolation-methods_ouermi_2024
- cite: Ouermi, T.A.J.; Li, J.; Athawale, T.; Johnson, C.R. (2024). Estimation and Visualization of Isosurface Uncertainty from Linear and High-Order Interpolation Methods. arXiv:2409.00043v1 [cs.GR]
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2409.00043 (arXiv v1)
- found: 2026-11-12 WebSearch "marching cubes accuracy sub-voxel linear interpolation error iso-surface CT metrology partial volume model..."
- areas: T02
- stages: H, I
- data-levels: D2-D3 (any scalar grid)
- summary: Treats the interpolation model itself as a source of isosurface uncertainty: the marching-cubes vertex from linear interpolation is compared with vertices from cubic and WENO (weighted essentially non-oscillatory) interpolation, per vertex, to give an approximate error map.
  Cells with all corner values on one side of the iso-value can still hide surface pieces ("hidden features"); local cubic Lagrange polynomials in such cells are used to reconstruct them. Gives an interactive tool for querying vertex differences.
- concepts: marching cubes with linear interpolation; cubic Lagrange and WENO interpolation; model uncertainty vs data uncertainty; hidden features; edge-crossing error; vertex-wise error estimate
- inputs/outputs: scalar grid + iso-value -> isosurface with per-vertex position difference between interpolation orders and extra recovered features.
- materials/conditions: synthetic and simulation/real-world scalar fields (not CT-metrology specific); the interpolation-model error transfers to any iso-value surface from a CT volume.
- stated-limitations: error estimate is relative to the other interpolations, not to a true surface (true surface is usually unavailable, as the authors note).
- follow-up: Etiene et al. verification of isosurface extraction (verify_iso, SCI Utah; not read); Pöthkow & Hege level-crossing probabilities (see athawale entry)

### multi-material-volumes-modeling_fayolle_2021
- cite: Fayolle, P.-A.; McLoughlin, L.; Sanchez, M.; Pasko, G.; Pasko, A. (2021). Modeling and Visualization of Multi-material Volumes. Scientific Visualization 13(2):117-148. doi:10.26583/sv.13.2.09
- lang: en
- type: journal
- tier: T2
- copyright: FR
- read-copy: http://sv-journal.org/2021-2/09/en.pdf (publisher PDF)
- found: 2026-11-12 OpenAlex "multi-material marching cubes material interface reconstruction nonmanifold surface extraction labeled volume"
- areas: T02, T07
- stages: H, I, K (representation)
- data-levels: D2-D4 (representation concepts)
- summary: Survey and terminology for multi-material volumes: classification by spatial partition, domain of the material distribution, scalar-field types (density, fraction, label) and model types (voxel/grid, mesh, function representation, field-based composition);
  lists challenges for adopting such representations. Provides vocabulary for describing mixed voxels (per-material fractions) versus hard labels at interfaces.
- concepts: heterogeneous volume modelling; material fraction field vs label field; function representation (FRep); compositional vs structural heterogeneity; material-interface representation
- inputs/outputs: conceptual; classification of representations.
- materials/conditions: design/fabrication and visualisation context (additive manufacturing); not CT-specific.
- stated-limitations: survey; challenges listed rather than solved.
