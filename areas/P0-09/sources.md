# P0-09 — sources (L1)

## Reviews, theses and overviews of CT reference standards

### reference-standards-traceable-xct_hermanek_2017
- cite: Heřmánek, P. (2017). Reference standards and methods for traceable X-ray computed tomography dimensional metrology. PhD thesis, Università degli Studi di Padova (supervisor S. Carmignato), INTERAQCT project (EU FP7 grant 607817). hdl:11577/3426671
- lang: en
- type: thesis-phd
- tier: T2
- copyright: FR
- read-copy: https://www.research.unipd.it/retrieve/e14fb26f-a416-3de1-e053-1705fe0ac030/Hermanek_Petr_Thesis.pdf (thesis repository; local library/reference-standards-traceable-xct_hermanek_2017.txt)
- found: 2026-11-08 OpenAlex "reference standards dimensional computed tomography"
- areas: P0-09, P0-07, P0-06, P1-03
- summary: Thesis built around reference standards for CT dimensional metrology.
  Chapter 3.4 is a structured review of CT artefacts grouped by purpose: (i) performance verification and scale
  correction (sphere arrangements, hole/calotte arrangements, plane-parallel features, other), (ii) application-specific
  standards (structural resolution, spatial resolution, focal spot, drift, porosity, fibres, nominal/actual),
  (iii) geometry calibration, (iv) uncertainty evaluation (calibrated workpieces).
  New artefacts: a dismountable aluminium porosity standard with hemispherical calottes (calibrated by micro-CMM when open),
  the "CT calibration tube" (CT2) with steel spheres for instrument-geometry calibration with a minimisation procedure and
  Monte Carlo uncertainty, and multi-material gap standards (Al/Ti/SiC combinations) with dual-energy CT.
  Chapter 7 is a good-practice guide for developing CT reference standards: material choice, design, manufacturing, calibration.
- concepts: ball bar; 27-sphere gauge; CT tetrahedron; micro tetrahedron; CT ball plate (5 x 5 ruby spheres on CFRP plate);
  CT tree; mini probe; CT crown; CT tube (concurrent scale calibration); calotte plate (Zerodur); calotte cube (titanium);
  hole plate (symmetric 7 x 7, asymmetric seven-direction design); "cactus" step gauge (Al, internal grooves);
  replica step gauge; pan flute gauge (borosilicate tubes on CFRP); QFM cylinder; fibre gauge (125 µm glass fibres);
  step cylinder (with/without central hole); step wedge; hollow cylinders; hourglass (two touching spheres);
  PTB groove/flange structural-resolution standard; multi-wave standard (MWS); aperiodic spatial frequency standard (ASFS);
  JIMA resolution chart; line-pair gauges (EN 16016-3); slit/pinhole/star/MURA focal-spot cameras; focal-spot drift object;
  multi-material sphere (bonded hemispheres); multi-material hole cube (MM-HC); free-form standards (double-sine,
  hyperbolic paraboloid); artificial-roughness specimens; reversal calibration; dismountable work-piece-near standard.
- inputs/outputs: artefact designs, materials, calibration routes (tactile CMM, micro-CMM, SEM, AFM, multisensor) and uses.
- materials/conditions: CTE values as stated: carbon fibre 0.2e-6/K, ruby 5.4e-6/K, aluminium 21-24e-6/K, titanium 8.5-9e-6/K,
  Zerodur 0.1e-6/K, borosilicate 3-5e-6/K, ceramic spheres about 8e-6/K, SiC (Cesic) 2.09e-6/K, steel 10-17e-6/K;
  a table of attenuation coefficients 20-200 kV for C, ruby, Al, Ti, Fe, SiC, Zerodur, borosilicate, Si3N4, PEEK, PPS
  (cited from NIST data); typical artefact material densities 1000-5000 kg/m3.
- reported-results: The guide lists material-selection factors: intended use, thermal and long-term stability, attenuation,
  manufacturability, cost, homogeneity, joining. Carbon-fibre frames with ruby spheres recur because of stability,
  stiffness, cost, commercial sphere grades and contrast. Aluminium is favoured for machinability; polymers are noted as
  not dimensionally stable long-term (water absorption). Adhesives can exceed 100e-6/K and should be kept thin;
  screws can bend parts, relax and cause metal artefacts. Radiographic-use artefacts (geometry calibration) may use
  high-attenuation materials (steel); tomographic-use artefacts need full penetration.
  Design guidance: match measurands to the final application, prefer continuous over discrete features, prefer primitives,
  design for minimum machining set-ups, design for transport and packaging (sealed boxes, foam cases).
  Summary of CT Audit, CIA-CT and INTERAQCT assembly comparisons as reported.
- stated-limitations: Ashby charts limited to CTE < 30e-6/K and density < 5000 kg/m3; review reflects state to 2017;
  ISO 10360-11 was a committee draft at the time.
- follow-up: 10.1016/j.cirp.2011.05.006 (Kruth 2011); 10.1016/j.cirp.2012.03.021 (CT Audit); 10.1016/j.cirp.2007.05.118;
  Müller 2012 DTU thesis; 10.1088/0957-0233/25/6/064015; 10.1088/1361-6501/aa85b7; 10.1088/0957-0233/25/6/065401;
  10.1016/j.cirp.2016.04.069; 10.1016/S0007-8506(07)60733-1; 10.1088/0957-0233/25/6/064013; 10.1088/0957-0233/19/8/084010;
  10.1088/0957-0233/22/11/115502; 10.1088/0957-0233/20/8/084021; 10.1016/j.cirp.2017.04.067; 10.1016/j.csndt.2016.05.005;
  10.1016/S0141-6359(01)00098-8; CIA-CT and INTERAQCT comparison final reports (DTU).

## Multi-material reference standards

### beam-hardening-multi-material-reference_reiter_2018
- cite: Reiter, M.; Borges de Oliveira, F.; Bartscher, M.; Gusenbauer, C.; Kastner, J. (2019). Case study of empirical beam hardening correction methods for dimensional X-ray computed tomography using a dedicated multi-material reference standard. Journal of Nondestructive Evaluation 38:10. doi:10.1007/s10921-018-0548-3
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s10921-018-0548-3.pdf (publisher version)
- found: 2026-11-08 OpenAlex "reference standards dimensional computed tomography"
- areas: P0-09, P0-08, P1-04
- summary: Uses PTB's calibrated multi-material hole cube (MM-HC), designed for a multi-material length-measurement-error
  (E) test in CT acceptance testing, as a benchmark for two empirical beam-hardening corrections (empirical cupping
  correction, empirical dual-energy calibration). Describes the MM-HC design and tactile calibration, and shows a second use
  of an acceptance-test artefact: testing correction algorithms on dimensional measurands rather than grey values.
- concepts: multi-material hole cube (MM-HC); centre-centre distance; patch-based bidirectional length; in-material and
  inter-material measurands; multi-material ratio along height; V-grooves as reproducible measurement heights; ECC; EDEC;
  material-specific thresholds; CNR.
- inputs/outputs: calibrated artefact + CT scans (single and dual spectra) -> length errors per groove height and hole pair.
- materials/conditions: 30 mm cube, two symmetric halves of aluminium EN AW 5083 and titanium Ti6Al4V, 17 bore holes,
  12 V-grooves, step-like cut giving different Al/Ti ratios; joined with PEEK screws; voxel size about 31.7 µm;
  tactile calibration with a 1 mm coated diamond probe (ruby probes noted as problematic on aluminium),
  about 500 000 points on circumferential lines at 7 heights. Commercial CT system and analysis software were used (fact only).
- reported-results: ECC reduced extreme multi-material length errors by more than a factor of 4 (as stated);
  EDEC reduced grey-value inhomogeneity more but gave a slightly larger total error range due to noise.
  Holes straddling both materials were excluded (possible non-concentricity of the halves).
- stated-limitations: Al/Ti is a moderate combination; strongly distorting pairs (steel/plastic, tungsten/plastic) not covered;
  manual refinement of templates needed.
- follow-up: Borges de Oliveira et al. 2017 iCT papers on multi-material P and E tests; 10.1016/j.csndt.2016.04.001.

## Application-specific (workpiece-like) reference objects

### battery-electrode-misalignment-reference_yao_2025
- cite: Yao, X.; Gorman, D. M.; Chatzopoulos, G.; Kubiak, P.; Sun, W. (2025). Development of reference standards for metrological evaluation of battery electrode misalignment using X-ray computed tomography. Journal of Energy Storage 132:117835. doi:10.1016/j.est.2025.117835
- lang: en
- type: journal
- tier: T1
- copyright: FR (author manuscript in KU Leuven repository; licence not stated in the copy read)
- read-copy: https://lirias.kuleuven.be/retrieve/f2248864-66b2-4a2f-8e78-272cc5970c98 (AAM)
- found: 2026-11-08 OpenAlex "reference standards dimensional computed tomography"
- areas: P0-09, P0-10
- summary: NPL work on a workpiece-like reference object for battery cells: a flat two-layer object of real cathode (LFP on
  Al foil) and anode (graphite on Cu foil) sheets, laser-cut so the anode has a stepped "overhang" profile, mounted between
  glass substrates, with fiducial markers visible to both optical and CT measurement so the same sampling lines are used.
  Reference values from confocal laser scanning microscopy; CT results compared to them (comparator approach).
- concepts: reference object replicating structure and chemistry of the target; overhang distance; fiducial markers as
  common datum between reference instrument and CT; comparator / substitution approach; partial volume effect.
- inputs/outputs: calibrated object + CT volume -> deviation per step between CT and optical reference values.
- materials/conditions: object 19 mm x 7 mm, seven steps of 0.25 mm, 1 mm wide; electrode coatings 45-60 µm on 9-16 µm foils;
  voxel size 10 µm.
- reported-results: Optical reference standard deviations mostly below 10 µm; CT standard deviations 10-25 µm;
  mean CT-reference difference below 12 µm (1.2 voxels) without a systematic trend (as stated).
- stated-limitations: Full uncertainty evaluation not yet possible; edge quality from laser cutting and partial volume effect
  named as contributions; a more targeted design is needed for instrument-response uncertainty.

## NMI and EMPIR/EMRP project outputs

### advanct-final-publishable-report_euramet_2021
- cite: Neuschaefer-Rube, U. (coord.) et al. (2022). 17IND08 AdvanCT — Advanced Computed Tomography for dimensional and surface measurements in industry. Final Publishable Report. EURAMET EMPIR (project June 2018 – Nov 2021; partners PTB, BAM, DTI, FSB, LNE, METAS, NPL, VTT, CEA, Empa, FAU, UBATH, UNOTT, UoS and industry).
- lang: en
- type: report
- tier: T1
- copyright: FR (report status "PU Public"; no licence stated)
- read-copy: https://www.euramet.org/download?...17IND08_Final_Publishable_Report.pdf (EURAMET project page; local library/advanct-final-publishable-report_euramet_2021.txt)
- found: 2026-11-08 WebSearch "EURAMET EMPIR 17IND08 AdvanCT final publishable report reference standards computed tomography"
- areas: P0-09, P0-07, P0-08, P1-02, P1-03, P1-06
- summary: Final report of the EMPIR project on traceable dimensional and surface CT.
  Reference-standard results: more than ten standards developed, characterised and shared; 3D multi-sphere standards
  (low-CTE ceramic and aluminium, METAS) and 2D hole foils (Invar, PTB) for CT geometry determination, calibrated by
  PTB, METAS, LNE, VTT and Werth with uncertainties down to 100 nm (as stated); performance-evaluation standards with complex
  geometry and several materials (METAS, VTT, LNE); hyperbolic paraboloid freeform in titanium (fitted steel spheres) and
  polymer (empty calottes) versions; NPL 3D Roughness Sample (3DRS) made by electron-beam melting; PTB multi-material standard;
  step cylinders (ABS, Al, steel; 8-28 mm steps) from Empa and LNE; PTB hole plate; ruby/Si3N4/steel sphere tetrahedra.
  Also thermal characterisation of CT systems, X-ray target drift, detector penetration-depth effects, stage error mapping,
  openCTJSON geometry file format, TIGRE reconstruction toolkit.
- concepts: 2D hole foil (radiographic scale-factor determination from two radiographs); multi-sphere standard plus measured
  linear-axis shifts; substitution with a calibrated foil vs internal standard (reference features on the workpiece);
  scale correction from sphere distances or diameters; 3-2-1 vs best-fit registration; normalised error EN;
  roughness reference sample with spheres, one-sided steps and four faces of different Ra; step cylinder as difficulty scale;
  one-step vs two-step multi-material surface determination; dual-energy decomposition; phase contrast at high resolution.
- materials/conditions: Invar hole foils; ceramic and aluminium multi-sphere standards; Ti and polymer freeforms; EBM 3DRS with
  Ra 10-40 µm faces; ABS/Al/steel step cylinders. Synchrotron work (BESSY II) on tetrahedra is out of project scope here
  except as a reference result.
- reported-results: Hole-foil voxel-size determination agreed with calibrated-object scans to relative 1e-5 at moderate
  magnification; multi-sphere geometry calibration slightly better than the industrial method at the calibration position
  (< 1e-5) but degraded away from it; METAS in-situ monitoring gave reproducible sphere-to-sphere standard deviations
  below 50 nm at high magnification; scale correction by hole-foil substitution reduced freeform grid-point failure rate
  from 82 % to 17.2 %; sphere-diameter scale correction failed on the polymer freeform with low-quality empty calottes
  (reference features must be chosen carefully); step cylinders accumulated damage (cracking) over time, which compromised
  the fast-CT study. NMIs PTB, VTT and METAS reported new CT calibration services.
- stated-limitations: detector penetration-depth correction not verified on 3D data; phase-retrieval study incomplete.
- implementations-mentioned: TIGRE (https://github.com/CERN/TIGRE), openCTJSON; commercial CT and analysis software used (fact only).
- follow-up: AdvanCT publications list (Bircher et al. iCT 2019/2020/2022, Precision Engineering 2021; Obaton et al. iCT 2020/2022;
  Sun et al. Additive Manufacturing 2022; Thompson et al. euspen 2021; Kat et al. IJAT 2020); Zenodo datasets (advanct-scan-datasets_zenodo_2019).

### b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021
- cite: Muralikrishnan, B.; Shilling, M.; Lee, V. (2021). ASME B89.4.23 performance evaluation tests and geometry errors in X-ray computed tomography systems. Journal of Research of NIST 126:126042. doi:10.6028/jres.126.042
- lang: en
- type: journal
- tier: T1
- copyright: PD (US federal government work, NIST)
- read-copy: https://nvlpubs.nist.gov/nistpubs/jres/126/jres.126.042.pdf (publisher version)
- found: 2026-11-08 NCBI esearch db=pmc "X-ray computed tomography dimensional metrology artifact Muralikrishnan"
- areas: P0-09, P0-07, P1-03
- summary: Simulation study (single-point ray tracing) of how the layout of a sphere-based reference object, used to meet
  ASME B89.4.23-2020 length and form tests, determines sensitivity to 55 detector and rotation-stage geometry error sources.
  Includes a literature review of CT performance-evaluation artefacts (sphere forest, ball bar in eight orientations,
  touching-sphere tetrahedron, CFRP tetrahedron, ball plate, hole plate, spheres on hollow cylinders) and a physically
  realised 18-sphere object (alumina spheres on an aluminium support; 8 spheres on a 50 mm circle, top/bottom planes 50 mm apart).
- concepts: sphere centre-to-centre distance error; sphere form error (unconstrained least-squares); sensitivity coefficient
  and sensitivity ratio; full-volume vs 66 % scaled reference object; horizontal/vertical/diagonal test planes; two
  magnifications; sphere forest; obstructive bodies; rated material classes (plastic, aluminium, steel) in B89.4.23.
- inputs/outputs: sphere layout + geometry error parameters -> distance/form error per sphere pair or sphere.
- reported-results: A reference object filling the measurement volume reached sensitivity ratio >= 0.9 to all 55 error sources;
  a 66 %-scaled, centred object detected about one tenth of sources at maximum sensitivity; form tests capture more error
  sources than distance tests but are more outlier-prone and limited by sphere mounting (occluded surface); spheres far from
  the rotation axis in top/bottom planes are needed for several form sensitivities; lines rotated about the object axis add
  sensitivity. Literature notes as cited: ceramic stems proposed instead of carbon fibre for sphere forests (Su et al. 2020)
  for CMM-calibration stability; near-planar sphere forests benefit from several heights (Fujimoto et al. 2015).
- stated-limitations: one rated material only; material penetration, obstructive bodies and size error not considered.
- follow-up: 10.1007/s12541-019-00279-7 (Su 2020); 10.20965/ijat.2015.p0567 (Fujimoto 2015, NMIJ); 10.1088/0957-0233/23/8/085404
  (Hiller 2012 ball bar); 10.1016/j.procir.2018.04.064 (Moroni & Petrò 2018); 10.1016/j.precisioneng.2021.10.015;
  10.1117/12.2518108; 10.1088/0957-0233/22/3/035105 (Kumar 2011); 10.6028/jres.124.015 and 10.6028/jres.126.029 (Parts II, III);
  ASME B89.4.23-2020 itself belongs to P0-07.

## Multi-sphere standards (sphere forests, ball plates, tetrahedra, ball bars)

### dimensional-xct-development_fujimoto_2015
- cite: Fujimoto, H.; Abe, M.; Osawa, S.; Sato, O.; Takatsuji, T. (2015). Development of dimensional X-ray computed tomography. International Journal of Automation Technology 9(5):567–571. doi:10.20965/ijat.2015.p0567
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-ND-4.0
- read-copy: https://www.fujipress.jp/ijat/au/ijate000900050567/ (publisher PDF via the page's public download button)
- found: 2026-11-08 snowball backward from b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021 ref [17]
- areas: P0-09, P0-07, P1-06
- summary: NMIJ (AIST) performance test of a dimensional CT using a CMM-calibrated 27-sphere "forest" gauge.
  Sphere-pair distances measured at several vertical positions show a scale (magnification) change proportional to the
  vertical position; a correction proportional to height reduced the deviation range from about 10 µm to below 5 µm.
- concepts: forest phantom / sphere forest; spatial distortion of the measurement volume; magnification variation along the
  rotation axis (detector tilt vs rotation axis, vertical-stage travel not parallel to the axis); protective acrylic cover.
- materials/conditions: 5 mm ruby spheres on ceramic shanks on an Invar base plate; 27 spheres on four levels 10 mm apart
  (1, 4, 8, 14 spheres; pitch-circle diameters 40, 75, 113 mm); positions calibrated off-line by CMM; artefact was a commercial
  product and analysis used commercial software (facts only); 225 kV microfocus system with temperature-controlled enclosure.
- reported-results: Height-proportional magnification coefficient about −3.5e-6 /mm from the 14-sphere level series and
  −8e-6 /mm from the full-gauge fit; corrected range below 5 µm; repeatability of repeated gauge measurements below 2 µm over
  two months; sphere-position uncertainty sub-micrometre (as stated).
- stated-limitations: spheres cannot cover the whole volume; measuring the horizontal plane at several heights is suggested;
  separating individual misalignments needs further combined experiments.

### performance-verification-3d-xct-discussion_moroni_2018
- cite: Moroni, G.; Petrò, S. (2018). A discussion on performance verification of 3D X-ray computed tomography systems. Procedia CIRP 75:125–130 (15th CIRP Conference on Computer Aided Tolerancing). doi:10.1016/j.procir.2018.04.064
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0 (Procedia CIRP open access)
- read-copy: https://re.public.polimi.it/bitstream/11311/1060948/1/1-s2.0-S2212827118305808-main.pdf (institutional repository copy of publisher version)
- found: 2026-11-08 snowball backward from b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021 ref [24]
- areas: P0-09, P0-07
- summary: Experience of applying VDI/VDE 2617-13 style tests (probing error, length error, structural resolution) to two CT
  systems with purpose-built artefacts. Shows that the iso-value (threshold) choice dominates the probing size error PS and
  propagates into length error and resolution results, and proposes two-sphere artefacts in which one calibrated sphere sets
  the threshold and the other is evaluated.
- concepts: single calibrated sphere probing test (PF form, PS size); two-sphere probing artefact (spheres at different heights);
  13-sphere length artefact with four series of four aligned spheres sharing an origin sphere (five calibrated lengths per
  series; two placements: diameter and chord of the measuring volume; six scans for three repetitions); hourglass artefact
  (two touching spheres) with an explicit nine-step evaluation h = D − sqrt(D² − d²); test uncertainty per ISO/TS 23165.
- materials/conditions: ceramic spheres Ø25 mm and Ø5 mm; hourglass Ø5 mm and Ø1 mm; voxel sizes 37 µm and 2.1 µm;
  two commercial CT systems (named in the paper; facts only).
- reported-results: Single-sphere results PF 68.1 µm / PS −104.9 µm (large system) and PF 2.2 µm / PS 9.0 µm (micro system)
  changed to PF 29.4 / PS −30.5 µm and PF 3.0 / PS 2.2 µm with the two-sphere threshold procedure; structural resolution
  estimates changed from 31 and 21 µm to 43 and 2 µm when the iso-value was set from the calibrated sphere (as stated);
  the micro system was conforming or non-conforming to the customer MPE depending on how PS was estimated.
- stated-limitations: the workarounds apply to performance verification only, not to normal measurement conditions;
  optimal threshold selection remains open.
- follow-up: Lifton et al. 2013 reference workpiece for voxel-size correction (10.1117/12.2020916); 10.1016/j.cirpj.2014.04.002 (substitution method).

## Geometry-calibration reference objects

### geometrical-calibration-xct-review_ferrucci_2015
- cite: Ferrucci, M.; Leach, R. K.; Giusca, C.; Carmignato, S.; Dewulf, W. (2015). Towards geometrical calibration of x-ray computed tomography systems — a review. Measurement Science and Technology 26(9):092003. doi:10.1088/0957-0233/26/9/092003
- lang: en
- type: journal
- tier: T1
- copyright: FR (IOP topical review; institutional copy; bronze OA on publisher site)
- read-copy: https://www.research.unipd.it/bitstream/11577/3190076/2/2015_MST_FerrucciEtAl.pdf (publisher PDF in repository)
- found: 2026-11-08 OpenAlex DOI lookup (cited by muralikrishnan 2021 ref [32])
- areas: P0-09, P1-03, P1-06
- summary: Review (NPL, KU Leuven, Padova) of geometry influence factors in cone-beam CT and of methods to determine them.
  Organises methods as (a) imaging of reference objects — scale correction with calibrated sphere plates (25 ruby spheres
  in a grid; linear regression of sphere-distance error vs calibrated length to rescale the voxel), vertical sphere stacks for
  non-uniform scale, grids for detector distortion, point-marker objects (ball bearings, small spheres) imaged at several
  rotation positions for parameter estimation, cubes of 26 spheres, helical sphere arrangements, two circular rings of 24 ball
  bearings, orthogonal 13-14 point arrangements — and (b) methods based on reference instruments (interferometers, tactile
  probes, levels) measuring the system directly. Many phantom designs originate in medical cone-beam CT (purely geometric, transferable).
- concepts: point markers; ball bar sensitivity to source/detector misalignment (tilt, slant, in-plane rotation); voxel-scale
  correction factor from slope of sphere-distance error; helix phantom (more spheres and higher pitch improve estimation);
  static circular-trajectory phantom; centroid vs ellipse-centre of a projected ball; reference-object coordinate frame.
- inputs/outputs: calibrated marker positions + radiographs or volumes -> geometry parameters (source position, detector
  position and angles, principal point, SDD, SRD) or scale factor.
- reported-results: Reported as in the cited studies (e.g. ball-bar error maps versus misalignment; accuracy of parameter
  estimation depending on marker number and arrangement); not re-stated here.
- stated-limitations: imaging methods often assume a fixed stage and perfectly known marker positions; manufacturing
  inaccuracy of phantoms affects estimates; traceable geometric calibration not yet established at the time.
- follow-up: helix and cube phantom papers [80, 81]; [84] two-ring object; [86-88] orthogonal arrangements; Müller et al. CT ball plate.

### radiographic-scale-calibration-validation_neuschaeferrube_2022
- cite: Neuschaefer-Rube, U.; Illemann, J.; Sturm, M.; Bircher, B. A.; Meli, F.; Bellon, C.; Evsevleev, S. (2022). Validation of a fast and traceable radiographic scale calibration of dimensional computed tomography. Measurement Science and Technology 33:094007. doi:10.1088/1361-6501/ac74a3
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://opus4.kobv.de/opus4-bam/files/55327/Neuschaefer-Rube_2022_Meas._Sci._Technol._33_094007.pdf (publisher version in BAM repository)
- found: 2026-11-08 WebSearch "oar.ptb.de computed tomography reference standard hole plate multi-material dimensional"
- areas: P0-09, P1-06, P0-07
- summary: PTB, METAS and BAM validation (AdvanCT) of the radiography-in-reversal-orientation technique (RRT): a calibrated
  thin 2D hole-grid standard is imaged in two radiographs 180° apart; the harmonic mean of the two magnifications removes the
  unknown standard-to-axis offset and gives the voxel size without a CT scan. Validated against CT scans of the foil itself
  and of 3D reference objects (PTB calotte cube, star-styli sphere, METAS MTCnano and Zerodur multi-sphere standard).
- concepts: hole grid standard (HGS); substitution principle; reversal (front/back) radiographs; mean grid distance (MGD);
  cosine error from foil misalignment (< 1/20° gives < 0.4 ppm); optical CMM calibration traced to a Zerodur scale;
  holder design letting the foil expand freely (PC back plate, PET cover, PEEK clamp).
- materials/conditions: 50 µm etched Invar foils, 40 x 40 holes (1591 holes, nine missing as orientation marks), hole
  diameter 2/3 of pitch; grid edges 7.5, 15, 30 mm (also 60 and 120 mm); measured CTE < 1e-6 /K; MGD standard uncertainty
  about 2 nm; calibration time about 4 h per foil; validation on two cone-beam systems and a synchrotron beamline (the latter
  outside project scope; noted only).
- reported-results: Relative deviations between RRT voxel size and reference-object voxel size about 1e-5 at moderate
  magnification (15 and 30 mm grids); e.g. METAS Zerodur multi-sphere standard 8.460078 µm vs foil 8.459819 µm (as stated);
  foil production deviations about 1.5 µm in hole positions; lack of warm-up affected one RRT series.
- stated-limitations: accuracy limited by spectrum-dependent detector penetration depth (object-dependent magnification);
  at very high magnification (about 100x) hole form errors and source-target spectral effects grow and need study;
  method assumes a precise rotary axis.
- follow-up: Illemann et al. DIR 2015, ECNDT 2018, iCT 2018 (NDT.net, BW); Neugebauer et al. 2007 tm 74:565 (calotte cube);
  Bircher et al. iCT 2019 multi-sphere standards (NDT.net).

### multi-material-acceptance-testing-ct_borgesdeoliveira_2021
- cite: Borges de Oliveira, F. (2021). Multi-Material Acceptance Testing for Computed Tomography-Based Coordinate Measurement Systems. Dissertation, TU Braunschweig; PTB-Bericht F-66, Physikalisch-Technische Bundesanstalt, Braunschweig. ISBN 978-3-95606-562-0. doi:10.7795/110.20210517
- lang: en (German Kurzfassung included)
- type: thesis-phd
- tier: T1 (PTB report series; also a doctoral thesis)
- copyright: FR
- read-copy: https://oar.ptb.de/files/download/110.20210517.pdf (PTB Open Access Repository)
- found: 2026-11-08 WebSearch "oar.ptb.de computed tomography reference standard hole plate multi-material dimensional"
- areas: P0-09, P0-07, P0-08
- summary: Proposes a multi-material (MuMat) acceptance test for CT coordinate measuring systems, extending the ISO 10360
  probing-error (P) and length-measurement-error (E) concepts, and builds twelve calibrated standards to verify it:
  compound test spheres of two bonded hemispheres and two-part hole cubes, each in multi- and mono-material versions.
  Defines classes of attenuation-coefficient ratio and three measurement situations (mono-, inter-, in-material).
- concepts: MuMat P-test and E-test; compound sphere (two polished 9/16 in hemispheres glued with high-stability epoxy);
  attenuation-coefficient ratio classes low (<= 0.2), low-moderate, moderate, moderate-high, high (0.8-1);
  mono-material vs inter-material vs in-material measurands; multi-material hole cube (MM-HC); decision matrix for material
  selection (attenuation, cost, delivery time, surface/geometry quality, homogeneity, lead content).
- materials/conditions: spheres in Si3N4, Al2O3 and lead-free optical glass N-SF6 (pairings Al2O3/Si3N4, Si3N4/N-SF6,
  Al2O3/N-SF6 plus mono-material references); Ti, ZrO2 and SF6 considered as third material; glue gap between halves
  50-150 µm (optical check); hole cubes in Al, Ti and CFRP-reinforced SiC combinations (see also reiter 2018);
  example: at 150 kV unfiltered, Si3N4/Al2O3 ratio about 0.9; N-SF6 and Al2O3 attenuate 2.3x and 1.1x Si3N4 (as stated);
  more extreme pairs (steel/PEEK etc.) by simulation only.
- reported-results: Multi-material influence found on both P- and E-test results; proposed test judged suitable for
  multi-material performance verification (as stated). Lead-containing material (grained form) caused local surface offsets
  in preliminary tests.
- stated-limitations: one half of a hole cube shifted relative to the other, presumably in transport, requiring
  re-calibration (dedicated transport case recommended); imperfect manufacture of the Ti/Ti cube degraded tactile and CT
  results; calibration uncertainty is a main contributor to test-value uncertainty (measuring in several orientations
  suggested); only a limited range of material combinations; validity across the measurement volume not verified.
- follow-up: PTB multi-material probing and length tests at iCT 2017 (NDT.net); hermanek 2017 gap standards; ISO 10360-11 (P0-07).

### cast-freeform-reference-standard_bartscher_2011
- cite: Bartscher, M.; Ehrig, K.; Staude, A.; Goebbels, J.; Neuschaefer-Rube, U. (2011). Application of an industrial CT reference standard for cast freeform shaped workpieces. International Symposium on Digital Industrial Radiology and Computed Tomography (DIR 2011), Berlin, paper We.4.3.
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-ND-3.0 (NDT.net licence line in the paper)
- read-copy: https://opus4.kobv.de/opus4-bam/files/24553/we43.pdf (BAM institutional repository)
- found: 2026-11-08 WebSearch "oar.ptb.de computed tomography reference standard hole plate multi-material dimensional"
- areas: P0-09, P0-06
- summary: PTB/BAM dismountable "workpiece-near" reference standard: a miniaturised sand-cast aluminium single-cylinder head
  split into four segments, each carrying registration geometry (spheres on carbon-fibre rods, cylinders) so CT data and
  tactile CMM reference data can be registered. One segment, with added zirconia-toughened alumina (ZTA) spheres, is used to
  study multi-material disturbance of measurements on 34 patches of the aluminium freeform surface.
- concepts: workpiece-near (task-specific) reference standard; dismountable segments for access to interior surfaces;
  registration features; patch-based comparison (1 mm patches vs one tactile point with surface normal); surface-normal
  determination for tactile freeform probing (CAD normal vs force vector vs empirical); roughness vs voxel size;
  other PTB standards shown: titanium calotte cube (10 mm)³, PMMA cylinder with spherical landmarks, ruby micro-tetrahedron (0.5 mm spheres).
- materials/conditions: cast Al segment with roughness Rz 2-135 µm (as-cast regions about 81 µm); ZTA spheres; voxel size
  54 µm at 210 kV with 1 mm Cu filter (PTB), second set-up at BAM (commercial systems; facts only).
- reported-results: Sub-voxel ratios (down to 1/10 voxel) quoted in the literature hold only for mono-material, smooth,
  artefact-free surfaces with strong averaging; for rough surfaces and local (single-point) evaluation deviations of the
  order of the voxel size can occur (as stated); optical sensors failed on plain alumina because of volume scattering;
  CMM force-vector normals deviated up to 25° from true normals in a cited study.
- stated-limitations: matching CT and tactile data on rough surfaces needs further work (morphological filtering of probes).

## Hole plates, step gauges and plane-parallel artefacts

### magnification-dependent-mpe-ct_villarragagomez_2017
- cite: Villarraga-Gómez, H.; Smith, S. T. (2017). Magnification dependent MPE-equation for dimensional X-ray CT metrology. Proceedings of euspen's 17th International Conference & Exhibition, Hannover, May 2017 (paper ICE17208).
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://www.euspen.eu/knowledge-base/ICE17208.pdf (publisher, free download)
- found: 2026-11-08 WebSearch "oar.ptb.de computed tomography reference standard hole plate multi-material dimensional"
- areas: P0-09, P0-07, P0-06
- summary: Uses two PTB hole plates with tactile-CMM reference values (uncertainty about 1 µm) to show how CT-CMM deviations
  of different measurand types change with geometric magnification; proposes adding a magnification-dependent term to the
  length MPE (A + X/B + L/K). First author also affiliated with a CT manufacturer (stated in paper; peer-reviewed conference work).
- concepts: hole plate measurands at the mid-plane (intersection circles); uni-directional (centre-to-centre) vs
  bi-directional (point-to-point) lengths; diameter and roundness of reference circles; magnification axis position X;
  substitution-method uncertainty per VDI/VDE 2630-2.1.
- materials/conditions: aluminium hole plate 48 x 48 x 8 mm and steel hole plate 6 x 6 x 1 mm, each with 28 drilled holes;
  165 characteristics per plate (62 uni-directional, 47 bi-directional, 28 diameters and roundness); seven magnifications;
  smallest voxel sizes as stated (e.g. 33.9 µm for the Al plate).
- reported-results: Uni-directional lengths nearly magnification-independent: mean deviation 0.7 µm (s 0.8 µm, steel plate)
  and 1.2 µm (s 2.2 µm, Al plate) over 434 results each; diameter, roundness and bi-directional deviations and dispersion grow
  as magnification falls; substitution-method uncertainties 3-5 µm for uni-directional lengths (as stated).
- stated-limitations: preliminary results; full uncertainty analysis deferred.
- follow-up: Villarraga-Gómez et al. 2014 ASPE; bartscher 2016 CS-NDTE (blocked, see log).

### ct-ball-plate-reference-object_muller_2012
- cite: Müller, P.; Hiller, J.; Cantatore, A.; Tosello, G.; De Chiffre, L. (2012). New reference object for metrological performance testing of industrial CT systems. Proceedings of the 12th euspen International Conference, Stockholm, June 2012 (paper ICE12109).
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://www.euspen.eu/knowledge-base/ICE12109.pdf (publisher, free download)
- found: 2026-11-08 WebSearch "site:euspen.eu knowledge-base computed tomography reference artefact calibration sphere"
- areas: P0-09, P0-07
- summary: DTU "CT ball plate": 5 x 5 array of 5 mm ruby spheres glued with two-component epoxy on a carbon-fibre plate,
  modelled on PTB's calotte plate but with sphere features to reduce manufacturing inaccuracy. Calibrated on a tactile CMM
  by a reversal method (positions D0 and D180, three repetitions on three days, re-fixturing), with traceability transferred
  from a calibrated CMM ball plate. Scanned per VDI/VDE 2630-1.3 at four positions to map length errors in the volume.
- concepts: ball plate; reversal calibration (0°/180°); traceability transfer from a calibrated CMM ball plate; uncertainty
  budget (certificate, transfer, repeatability); probing error, sphere distance error, length error; scale correction by
  linear regression; positional anisotropy of errors; Feldkamp (cone-beam) effect near detector borders.
- materials/conditions: ruby spheres Ø5 mm, CFRP plate, epoxy bond; tactile CMM and micro-CT (commercial instruments; facts only).
- reported-results: Calibration expanded uncertainties U (k=2): diameter 0.9 µm, X 2.2 µm, Y 1.7 µm, Z 4.0 µm;
  length errors after scale correction larger at the detector border position than at the centre (plots, ±20 µm scale).
- stated-limitations: first tests only; further use planned to quantify errors in the CT volume.

### reference-standard-xct-contact-noncontact_albajez_2021
- cite: Albajez, J. A.; Nuño, S.; Díaz-Pérez, L. C.; Jiménez, R.; Yagüe-Fabra, J. A. (2021). Design of a reference standard for X-ray CT and other contact and non-contact metrological instruments. Proceedings of euspen's 21st International Conference & Exhibition, Copenhagen, June 2021 (paper ICE21121).
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://www.euspen.eu/knowledge-base/ICE21121.pdf (publisher, free download)
- found: 2026-11-08 WebSearch "site:euspen.eu knowledge-base computed tomography reference artefact calibration sphere"
- areas: P0-09
- summary: University of Zaragoza design of an additively manufactured, multi-feature reference standard with detachable
  covers so internal features can be calibrated by CMM and focus-variation microscope (FVM) and then measured by CT, for
  substitution-method uncertainty of macro and micro features and roughness in visible and hidden regions.
  Short state-of-the-art table of CT standards (Padova spheres on CFRP, Padova removable Al cylinders, Nottingham polymer
  cube with spheres, Huddersfield Ti6Al4V roughness profiles).
- concepts: detachable parts for calibration access; design for AM without overhangs (no supports); four corner spheres as
  datum; stepped stairs (2 and 4 mm), leaning walls, sinusoidal profile for roughness; design constraints from reference
  instruments (1 mm stylus radius access; 17.5 mm working distance at 10x); calibration before and after CT for stability.
- materials/conditions: about 70 x 50 x 30 mm; spheres Ø12 mm at 57 and 40 mm spacing; hollow cylinders Øi 6/8 mm;
  first prototype printed by material jetting (PolyJet; polymer).
- reported-results: CMM and FVM results and uncertainties agreed on common features (no numbers given in the short paper).
- stated-limitations: prototype stage; CT measurements not reported.

## Calibration practice for classical CMM artefacts (NMI key comparisons)

### apmp-l-k6-ball-hole-plate-comparison_takatsuji_2012
- cite: Takatsuji, T. (2012). APMP Regional Key Comparison APMP.L-K6.2007: Calibration of ball plate and hole plate. Final Report (NMIJ/AIST pilot), 10 Sep 2012; published Metrologia 51 (2014) Tech. Suppl. 04003.
- lang: en
- type: report
- tier: T1
- copyright: FR
- read-copy: https://www.bipm.org/documents/20126/45451664/APMP.L-K6.pdf/92417cdd-cc38-462a-0b8f-04238f2dcf86 (BIPM KCDB)
- found: 2026-11-08 WebSearch "CCL-K6 key comparison final report ball plate hole plate CMM two-dimensional artefact Metrologia technical supplement"
- areas: P0-09, P0-06
- summary: Regional key comparison (14 NMIs, May 2006 – Oct 2008, three circulation loops with control measurements at the
  pilot) of CMM calibration of a 2D ball plate and hole plate; documents artefact specification, handling and transport,
  environmental logging, measurement instructions, uncertainty-source table, stability checks, two-dimensional
  (coordinate-based) analysis and KCRV / En evaluation.
- concepts: ball plate; hole plate; 2D coordinate measurand vs distance-from-ball-1 measurand (as used in CCL-K6);
  object reference coordinate system; KCRV; En number; outlier elimination; pilot stability measurements; ATA carnet logistics;
  temperature correction to 20 °C with pilot-supplied CTE; uncertainty contributions (temperature drift of plate and CMM,
  CTE uncertainty, temperature difference).
- materials/conditions: ball plate 620 mm steel frame with 5 x 5 ceramic balls Ø22 mm at 133 mm pitch,
  CTE (11.5 ± 1.0)e-6 /K; hole plate 600 mm of zero-expansion glass ceramic (Schott Robax) with ceramic rings, 44 holes Ø20 mm
  at 50 mm pitch, CTE (0 ± 0.5)e-6 /K; measurement at (20 ± 0.3) °C; transport saw 10-40 °C and humidity < 30 % to > 90 %.
- reported-results: No damage; ball plate stable (largest deviation about 0.15 µm, below pilot uncertainty); hole plate
  deviations about equal to pilot uncertainty (either underestimated uncertainty or insufficient stability — both stated
  as possible). Hole plate results were worse than ball plate results; gauge "insturdiness" and imperfect dimensions named as
  possible reasons; some participants underestimated device-under-test effects; incorrect uncertainty from a poor temperature
  environment at one lab.
- stated-limitations: star-shaped circulation impossible; methods to compare 2D coordinates still being developed.
- follow-up: CCL-K6 (Viliesid, Metrologia 46 (2009) 04003); euromet-l-k6-ball-plate-comparison_jusko_2013;
  Sato, Abe, Takatsuji (2018) MAPAN 10.1007/s12647-017-0250-4 (coordinate-based reference values).

### euromet-l-k6-ball-plate-comparison_jusko_2013
- cite: Jusko, O. (2012). EURAMET Key Comparison EURAMET.L-K6: CMM 2-D Artifact — Ball Plate. Final Report (PTB pilot), 2012-12-21; published Metrologia 50 (2013) Tech. Suppl. 04001.
- lang: en
- type: report
- tier: T1
- copyright: FR
- read-copy: https://www.bipm.org/utils/common/pdf/final_reports/L/K6/EUROMET.L-K6.pdf (BIPM KCDB)
- found: 2026-11-08 same WebSearch as apmp-l-k6-ball-hole-plate-comparison_takatsuji_2012
- areas: P0-09, P0-06
- summary: European key comparison (11 NMIs, April 2004 – March 2006) of the calibration of the 25 ball centres of a steel
  ball plate; handling rules (inspection for scratches, cleaning of balls and probing areas, three hemispherical supports in
  pilot-marked tapped holes), uncertainty-source table per GUM, KCRV and En analysis.
- materials/conditions: 420 mm steel ball plate with 5 x 5 ceramic balls Ø22 mm at 83 mm pitch (332 mm x 332 mm grid);
  measurement at (20 ± 0.3) °C.
- reported-results: Artefact stable (checked by PTB before, during, after); results support participants' CMC claims;
  some results show length-periodic systematic effects; one participant's probe damage and repair degraded results (as stated).

### euramet-l-k5-2016-step-gauge-comparison_coveney_2020
- cite: Coveney, T. (2020). EURAMET Key Comparison EURAMET.L-K5.2016: Calibration of 1-D CMM artefacts — step gauges (EURAMET project 1365). Final Report, National Physical Laboratory (pilot), June 2020.
- lang: en
- type: report
- tier: T1
- copyright: FR
- read-copy: https://www.bipm.org/documents/20126/45451596/EURAMET.L-K5-2016.pdf/21d936a0-fcf0-ec46-ed40-2e584e63222f (BIPM KCDB)
- found: 2026-11-08 WebSearch "BIPM KCDB final report step gauge key comparison CMM 1-D artefact EUROMET.L-K5 OR CCL-K5 pdf"
- areas: P0-09, P0-06
- summary: Key comparison of step-gauge calibration by 19 NMIs with a 1020 mm monolithic ceramic step gauge and a 610 mm steel
  step gauge; documents artefact details, KCRV with correlations, artefact stability analysis, and how a one-off length change
  of the steel gauge during circulation was handled (comparison split into sub-comparisons by decision of EURAMET TC-L).
- concepts: step gauge (measurement faces, front/back faces, datum face); uni- and bi-directional face positions; KCRV;
  correlations between participants; En values; length-dependent uncertainty Q[a, b·L]; artefact stability monitoring by
  pilot re-measurement; transport-case damage as stability evidence.
- materials/conditions: 1020 mm ceramic step gauge, 20 mm steps, 52 faces, 5.4 kg, calibrated CTE 2.3e-6 /K; 610 mm steel
  step gauge, 10 mm steps, 52 faces, 7.2 kg, CTE 10.7e-6 /K (both commercial artefacts; identification as stated in report).
- reported-results: Steel gauge did not remain stable: an apparent one-off length change (not a linear drift), partly
  affecting only the section furthest from the datum face; bent retaining screws in the wooden case found by one participant,
  cause not established. Submitted standard uncertainties range roughly from Q[0.035, 0.275e-3 L] µm to Q[0.254, 1.4e-3 L] µm
  (L in mm); several participants' claims not supported (En > 1 on some intervals).
- stated-limitations: provisional results suggested an earlier length change; sub-comparison approach required.
- follow-up: ccl-k5-step-gauge-ball-bar-comparison_jusko_2009 (CCL-K5 degrees-of-equivalence tables, downloaded: 1020 mm step
  gauge with 51 steps, steel and Super Invar ball bars 400/800 mm); EURAMET project 1547 (610 mm step gauges, 2022-2023).

## Structural-resolution and image-quality reference objects

### structural-resolution-frequency-response_flessner_2014
- cite: Fleßner, M.; Vujaklija, N.; Helmecke, E.; Hausotte, T. (2014). Determination of metrological structural resolution of a CT system using the frequency response on surface structures. MacroScale 2014 — Recent developments in traceable dimensional measurements, Vienna. doi:10.7795/810.20150223B
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://oar.ptb.de/files/download/681c517853218de84f08e689 (PTB Open Access Repository)
- found: 2026-11-08 snowball backward from reference-standards-traceable-xct_hermanek_2017 ref [72]
- areas: P0-09, P0-07, P1-05
- summary: FAU proposal of an Aperiodic Spatial Frequency Standard (ASFS): a cylinder with small aperiodic, non-sinusoidal
  structures on its side; circumferential surface lines are extracted after surface determination, Fourier-analysed and
  compared with a reference measurement to give the transmission (damping) of spatial frequencies of the whole CT
  measurement chain on surface data — an MTF analogue on coordinates rather than grey values.
- concepts: metrological structural resolution; frequency response on surface data; transmission threshold (e.g. 50 %) as a
  structural-resolution definition; related standards cited: calibrated microspheres (VDI/VDE 2630-1.3), hourglass,
  sharp-edge/small-radius standard (Illemann), multi-wave standard (Arenhart), periodic 3D structures (Weiß).
- materials/conditions: simulated ASFS with features about 50 µm wide (voxel sizes 10/25/44 µm); experimental prototype of
  laser-cut acrylic glass with millimetre features, cost about 0.10 € per piece; compared with a fringe-projection sensor.
- reported-results: Simulation: at 10 µm voxel size about 50 % amplitude transmitted at 8 /mm, near zero at 12 /mm;
  magnification, focal spot and detector unsharpness shape the curve; frame averaging affects noise only (as stated).
- stated-limitations: prototype lacks fine structures; a standard with much smaller features and a more uniform frequency
  spectrum is needed.

## Porosity and defect reference objects (physical and virtual)

### ct-porosity-reference-object-pbf_bonato_2025
- cite: Bonato, N.; Zanini, F.; Carmignato, S. (2025). Improving X-ray CT porosity analysis towards enhanced in-situ monitoring and real-time defect prediction in metal laser powder bed fusion. Joint euspen/ASPE Special Interest Group meeting: Advancing Precision in Additive Manufacturing, TU Berlin, October 2025 (paper AM2525104).
- lang: en
- type: conference
- tier: T3 (extended abstract)
- copyright: FR
- read-copy: https://www.euspen.eu/knowledge-base/AM2525104.pdf (publisher, free download)
- found: 2026-11-08 WebSearch "reference object artificial pores calibrated X-ray computed tomography porosity measurement accuracy additive manufacturing open access"
- areas: P0-09, P0-10
- summary: Padova reference object for PBF-LB/M porosity: a 5 mm cylinder printed with open-top artificial defects shaped
  like lack-of-fusion, keyhole and spatter pores, top milled and polished and closed by a polished counterpart so the defects
  become internal voids for CT; defects calibrated by data fusion of multi-view focus-variation microscopy and local
  high-resolution CT point clouds, with systematic-error correction and calibration uncertainty by an adapted ISO 15530-3
  substitution method using the earlier hemispherical-calotte porosity standard (hermanek 2017) as reference.
  Used to test two commercial porosity-analysis algorithms and a new "advanced local-adaptive" segmentation.
- concepts: realistic (process-specific) artificial defects vs regular hemispherical calottes; dismountable two-part
  closure; removable build-plate insert; data fusion calibration; entrapped powder in pores; porosity labels for ML training.
- materials/conditions: PBF-LB/M metal sample (alloy not restated here), CT at 3 µm voxel size.
- reported-results: With entrapped powder, deviations exceeded 50 % for the smallest pores with one commercial algorithm and
  were 20-40 % with the other; the new method improved detection of smaller defects but large deviations remained for the
  smallest defects (as stated).
- stated-limitations: grey-value-based segmentation limited for powder-filled pores.
- follow-up: 10.1115/1.4043192 (traceable porosity with calibrated internal artificial defects, Padova 2019); ref [6] reference object design paper.

### traceable-porosity-digital-twins_bircher_2021
- cite: Bircher, B. A.; Wyss, S.; Gage, D.; Küng, A.; Körner, C.; Meli, F. (2021). High-resolution X-ray computed tomography for additive manufacturing: towards traceable porosity defect measurements using digital twins. Joint euspen/ASPE SIG meeting Advancing Precision in Additive Manufacturing, St. Gallen, 2021 (paper AM21106).
- lang: en
- type: conference
- tier: T3 (extended abstract)
- copyright: FR
- read-copy: https://euspen.eu/knowledge-base/AM21106.pdf (publisher, free download)
- found: 2026-11-08 same WebSearch as ct-porosity-reference-object-pbf_bonato_2025
- areas: P0-09, P0-10, P1-01
- summary: METAS/FAU "digital porosity twin": a virtual reference sample (Ø3.8 mm cylinder with 1 % porosity of
  non-overlapping spherical pores, radii log-normal in 0.2-50 µm) generated with FreeCAD's Python API, simulated in the
  aRTist radiographic simulator under four fidelity levels (point vs Gaussian focal spot, mono vs polychromatic, ideal vs
  noisy detector), reconstructed at 2 µm voxels, and analysed to obtain probability of detection (POD) and deviations of
  equivalent radius and sphericity versus defect size; then compared with an experimental EBM sample.
- concepts: virtual reference sample / digital twin of porosity; POD curve; equivalent radius; sphericity to separate gas
  pores from lack-of-fusion defects; similarity requirement of the substitution method (VDI/VDE 2630-2.1) as motivation.
- reported-results: Detected pores fell from 1813 (reference) to 1722-1767 and porosity error ranged −0.1 % to −6.8 % across
  scenarios; −10.4 % with a 3x3x3 median filter; minimum detectable radius about 1.5 voxels (3 µm) with a point source, about
  the focal-spot FWHM (4 µm) with a finite source, about 3 voxels (6 µm) after median filtering; experimental EBM sample:
  476 defects, 0.37 % porosity (as stated).
- stated-limitations: spherical pores only; digital twin needs more complex defect shapes.
- implementations-mentioned: FreeCAD 0.17 Python API; aRTist 2.0 (BAM); commercial reconstruction and analysis software (facts only).

## Materials and long-term stability of artefacts

### long-term-stability-glass-ceramic-scales_takahashi_2011
- cite: Takahashi, A. (2011). Measurement of long-term dimensional stability of glass ceramics using a high-precision line scale calibration system. International Journal of Automation Technology 5(2):120–125. doi:10.20965/ijat.2011.p0120
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-ND-4.0
- read-copy: https://www.fujipress.jp/ijat/au/ijate000500020120/ (publisher PDF via the page's public download button)
- found: 2026-11-08 WebSearch "long-term dimensional stability Zerodur Invar ceramic gauge blocks interferometric measurement PTB NMIJ temporal length change"
- areas: P0-09, P0-06
- summary: Two-year interferometric length monitoring of six 300 mm line scales (two each of synthetic quartz, Zerodur and
  Clearceram) made at the same time, on an ISO 17025-accredited vacuum-path laser-interferometer line-scale calibration
  system (author at an instrument manufacturer; peer-reviewed journal paper). Quartz serves as the stability reference;
  a linear secular-change model gives a yearly stability coefficient per material.
- concepts: secular change (long-term dimensional instability) of low-CTE glass ceramics; stability coefficient (ppm/yr);
  linear vs non-linear ageing models; storage at 20 °C ± 1 K; four-remounting measurement sets.
- materials/conditions: synthetic quartz, Zerodur, Clearceram; measurement temperatures 19.899-20.098 °C.
- reported-results: Yearly stability coefficients −0.22 and −0.23 ppm/yr (Zerodur), −0.16 and −0.16 ppm/yr (Clearceram);
  synthetic quartz stable within 4.3 nm and 5.4 nm (2σ); no significant difference between the two scales of each material
  (as stated).
- stated-limitations: two years only; earlier work reports non-linear behaviour over longer periods.
- follow-up: Bayer-Helms, Darnedde, Exner (PTB) on Zerodur length stability; Schödel & Abou-Zeid (PTB) high-accuracy
  stability measurements; Flügge, Schödel, Köning, Bosse long-term stability.

### polymer-step-gauge-stability_angel_2015
- cite: Angel, J.; De Chiffre, L.; Cantatore, A. (2015). Medium term stability investigation of polymer step gauges for CT scanner verification. Proceedings of euspen's 15th International Conference & Exhibition, Leuven, June 2015 (paper ICE15-P3.45), pp. 205–206.
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://www.euspen.eu/knowledge-base/ICE15-P3.45.pdf (publisher, free download)
- found: 2026-11-08 WebSearch "polymer reference artefact dimensional stability humidity moisture absorption computed tomography calibration PEEK POM ABS artefact"
- areas: P0-09
- summary: DTU replaced a miniature step gauge made of a dental composite (found not hard or stable enough) with milled PEEK
  and PPS miniature step gauges (five each) for optical and CT verification; calibrated on a tactile CMM against grade I steel
  gauge blocks with a simplified PUMA-style budget, and monitored over about one year (eight repetitions of 10 groove
  distances, uni- and bi-directional).
- concepts: miniature polymer step gauge with grooves; short and long edges for orientation; uncertainty contributors
  (reference artefact, CMM MPE, workpiece form, temperature: instrument, artefact, deviation from 20 °C, reproducibility);
  En per ISO 17043 for stability over time; roughness affects CT threshold determination.
- materials/conditions: PEEK density 1.31 g/cm³, CTE 50e-6 /K; PPS (glass-fibre filled) 1.65 g/cm³, CTE 30e-6 /K;
  groove-face roughness Ra 0.8-1.0 µm.
- reported-results: Over about one year, PPS deviations below 3 µm with U (k=2) below 5 µm; PEEK 4 µm and 7 µm; average |En| 0.2;
  PPS better than PEEK, attributed to glass-fibre content (as stated).
- stated-limitations: medium term (about one year) only; humidity not reported as controlled.
- follow-up: De Chiffre et al. 2009 replica step gauge (euspen); borges de oliveira multi-material step gauges (Al/PPS/PEEK).

### humidity-length-polymer-parts_gonzalezmadruga_2016
- cite: Gonzalez-Madruga, D.; Alexiou, A.; Dalla Costa, G.; De Chiffre, L.; Neves, L. C. (2016). The influence of humidity on accuracy length measurement on polymer parts. Proceedings of euspen's 16th International Conference & Exhibition, Nottingham, May 2016 (paper ICE16-P1.46).
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://euspen.eu/knowledge-base/ICE16-P1.46.pdf (publisher, free download)
- found: 2026-11-08 same WebSearch as polymer-step-gauge-stability_angel_2015
- areas: P0-09, P0-06
- summary: DTU/industry experiment on hygroscopic expansion of ABS moulded parts for length metrology: eight 31.8 mm parts in an
  Invar fixture with inductive probes inside a humidity chamber at 20 ± 0.2 °C, weighed at each of five humidity levels
  (50-90 %RH) after 24 h acclimatisation; derives a condition-specific coefficient of moisture expansion.
- concepts: hygroscopic equilibrium; coefficient of moisture expansion (length change per water uptake); humidity as an
  uncertainty contributor for polymer parts and polymer artefacts; weighing at a reference humidity.
- materials/conditions: ABS; Invar fixture CTE 1.5e-6 /K; probe resolution 0.1 µm; balance resolution 0.1 mg.
- reported-results: Average length variation about 15 µm over 50-90 %RH; maximum variation 550 ppm for one part (as stated);
  moisture expansion coefficient 69 ± 4 µm per mg weight change (condition-specific).
- stated-limitations: one polymer and part geometry; coefficient specific to conditions.

### xct-flaw-phantom-photolithography_kim_2025
- cite: Kim, F. H.; Robinson, S. M.; Klimov, N. N.; Scott, J. H. J. (2025). X-ray computed tomography flaw phantom development: stepper photolithography and deep reactive ion etching — fabrication and reference measurements. NIST Advanced Manufacturing Series AMS 100-63. doi:10.6028/NIST.AMS.100-63
- lang: en
- type: report
- tier: T1
- copyright: PD (NIST publication)
- read-copy: https://nvlpubs.nist.gov/nistpubs/ams/NIST.AMS.100-63.pdf (publisher)
- found: 2026-11-08 WebSearch "NIST X-ray computed tomography reference artifact embedded internal defects additive manufacturing nvlpubs pdf"
- areas: P0-09, P0-10
- summary: NIST flaw (defect) phantom made in silicon by stepper photolithography and deep reactive ion etching (DRIE):
  arrays of holes from a few to hundreds of micrometres, in several shapes and Sobol-sequence or clustered distributions,
  including scalloped cavities imitating metal-AM lack-of-fusion pores; holes turned into fully enclosed pores by
  adhesive-free silicon direct bonding to a blank chip; sizes and depths calibrated by SEM (top view, stage-tilt, polished
  cross-sections) as reference values for probability-of-detection and pore-sizing studies.
- concepts: engineered flaw phantom; ground-truth pore geometry; diameter series in √2 steps (400 µm to 4.4 µm);
  rectangular slots 200 µm wide with varying height; neighbour-spacing patterns (1x-3x hole diameter); small hole surrounded
  by six larger holes; direct (fusion) bonding; scalability to wafer-level production of reference materials.
- materials/conditions: single-crystal silicon chips; hole depths about 30-65 µm.
- reported-results: Hole volumes estimated with low variability; manufacturing showed high accuracy and reproducibility at
  micrometre scale (as stated); CT measurements of the phantoms are future work.
- stated-limitations: cross-section polishing is slow and may not suit smaller holes; alternative bonding (wafer, oxide) and
  characterisation (optical interferometry, FIB) to be investigated; silicon only (low attenuation).
- follow-up: NIST AMS 100-16 (AM defect literature review, P0-10); NISTIR 8234 (LPBF tensile specimens with designed defects).

### ct-coordinate-metrology-ptb-overview_bartscher_2013
- cite: Bartscher, M.; Sato, O.; Illemann, J.; Neuschaefer-Rube, U.; Härtig, F. (2013). Coordinate metrology using computed tomography systems — an overview of PTB's activities with a focus to standardization. Industrial CT Scanning German-Austrian-Danish Workshop, Munich, 2013 (slides).
- lang: en
- type: course (workshop slides)
- tier: T3
- copyright: FR
- read-copy: https://www.dti.dk/_/media/54948_Coordinate%20metrology%20using%20computed%20tomography%20systems_Bartscher.pdf (Danish Technological Institute host)
- found: 2026-11-08 WebSearch "PTB-Mitteilungen Computertomografie Koordinatenmesstechnik Prüfkörper Kalottenwürfel Lochplatte pdf"
- areas: P0-09, P0-07
- summary: PTB slide set (cited as ref [57] in hermanek 2017) on artefacts for CT acceptance testing during ISO 10360-11
  drafting: hole plate with four primitive directions; hole-plate length-error study with and without beam-hardening
  correction (uni- vs bi-directional errors); a new 28-hole asymmetric hole-plate design measuring 7 lengths in one set-up,
  with dimensions scaled to tube voltage and material; probing test on an 8 mm ruby sphere with a local pole artefact;
  structural resolution approaches.
- concepts: grouping of E-test artefacts by material influence — with material influence (hole plate, calotte plate,
  calotte cube; internal features) vs negligible material influence (multi-sphere "stylus/probe forest", stylus star);
  step cylinder as additional material test; quality-assurance provisions before a hole-plate test (correct residual scale
  error and rotation-axis tilt first, check scale drift after); probing dispersion PForm.Sph.D95%.
- materials/conditions: hole-plate sizing table for aluminium (low magnification): 90 kV → 18 x 3 mm plate, 1.5 mm holes;
  130 kV → 30 x 5 mm, 2.5 mm; 225 kV → 48 x 8 mm, 4 mm; 450 kV → 66 x 11 mm, 5.5 mm; 600 kV → 77 x 13 mm, 6 mm;
  steel at 225 kV → 6 x 1 mm, 0.5 mm holes; ZrO2 and WC listed for 450-600 kV; hole plate scan at 190 kV, 0.3 mm Cu,
  50 µm voxels, 95 % form dispersion of individual cylinders 3.1 µm (as stated); one hole plate supplied by an instrument maker (fact only).
- reported-results: Bi-directional error statements judged still necessary for CT E testing; pole-region artefact on a
  sphere affected about 0.6 % of the hemisphere area and is excluded by the D95% dispersion measure (as stated).
- stated-limitations: slides; numbers shown graphically.

### rueckfuehrung-koordinatenmessgeraete_jusko_2007
- cite: Jusko, O.; Neugebauer, M. (2007). Grundlagen der Rückführung von Koordinatenmessgeräten. PTB-Mitteilungen 117(4):354–362 (theme issue Koordinatenmesstechnik).
- title-orig: Grundlagen der Rückführung von Koordinatenmessgeräten (English: Fundamentals of the traceability of coordinate measuring machines)
- lang: de
- type: report (NMI journal article)
- tier: T1
- copyright: FR
- read-copy: https://oar.ptb.de/files/download/310.20070499.pdf (PTB Open Access Repository; whole issue, local library/rueckfuehrung-koordinatenmessgeraete_jusko_2007.txt)
- found: 2026-11-08 WebSearch "PTB-Mitteilungen Computertomografie Koordinatenmesstechnik Prüfkörper Kalottenwürfel Lochplatte pdf"
- areas: P0-09, P0-06
- summary: PTB overview of CMM traceability through calibrated reference standards (Prüfkörper, Normale), from 1D to 3D and
  micro artefacts: full spheres and rings, step gauges (Stufenendmaß), ball bars (Kugelstab, including a dismountable
  ball-bar design calibrated element by element), ball plates and hole plates (Kugel-/Lochplatte), sphere polyhedra
  (Kugelwürfel, Kugeltetraeder) of Zerodur plate or CFRP rods, contour standards, multi-wave form standards, and micro
  artefacts (micro contour standards, micro calotte cube) with "cooperative" surfaces for tactile, optical and X-ray sensing.
- concepts: Bezugsnormal (reference standard); Umschlagverfahren (reversal method) simplified by two-sided probing of ball
  plates; calibration of sphere polyhedra from 1D distance measurements using geometric constraints; CMM tests over at least
  66 % of the space diagonal (VDI/VDE 2617).
- materials/conditions: step gauges of cylindrical end gauges fixed by thermal press-fit in a carrier, monolithic, or wrung
  gauge blocks, 100-2500 mm; ball plate carrier e.g. of glass ceramic with balls set in bores; micro artefacts by wire and
  sink EDM or diamond turning.
- reported-results: Sphere form deviation typically below 50 nm (full spheres can be treated as ideal at CMM uncertainty
  > 0.5 µm); step gauge calibration U = 0.1 µm + 0.5·L (L in m, as printed); ball/hole plate U = 0.5 µm; micro contour standard
  comparisons agreed partly better than 1 µm (as stated). 3D standards less widespread due to cost and handling.
- stated-limitations: overview article; CT treated only briefly.
