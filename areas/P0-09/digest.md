# P0-09 — Reference objects and calibration artefacts — digest

pass-state: snowball complete 2026-11-09
progress: snowball pass finished: 20 included (1 of them later supplanted; 19 live new entries), 4 excluded, 10 blocked items (+1 service block), 2 supplanted (1 seed entry, 1 snowball entry).
Seed pass: 26 entries (2 later excluded by the orchestrator, 1 supplanted in this pass).

## L3 area overview

Scope covered in the seed and snowball passes: design, materials, calibration and stability of reference objects used to verify, calibrate
and evaluate uncertainty of dimensional X-ray CT, plus the classical CMM artefacts (ball/hole plates, step gauges, ball bars,
spheres) whose NMI calibration practice CT artefacts inherit.
The CT performance-verification standards themselves (ISO 10360-11, VDI/VDE 2630-1.3, ASME B89.4.23, EN 16016, ASTM E1695)
belong to P0-07 and are only cross-referenced here.

Topics and coverage (slugs in sources.md):
- Reviews and theses: a structured review of CT artefacts by purpose plus a good-practice guide on material choice, design,
  manufacture, packaging and calibration (reference-standards-traceable-xct_hermanek_2017); geometry-calibration review with phantom designs
  (geometrical-calibration-xct-review_ferrucci_2015); PTB overview slides (ct-coordinate-metrology-ptb-overview_bartscher_2013).
- Multi-sphere standards: sphere forest with 27 ruby spheres on ceramic shanks and an Invar base (dimensional-xct-development_fujimoto_2015);
  CT ball plate with 5 x 5 ruby spheres on CFRP (ct-ball-plate-reference-object_muller_2012); 18-sphere alumina/aluminium
  object and sensitivity of sphere layout to geometry errors (b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021);
  two-sphere and 13-sphere test artefacts and hourglass evaluation (performance-verification-3d-xct-discussion_moroni_2018);
  METAS ceramic/aluminium multi-sphere standards and ruby/Si3N4/steel tetrahedra (advanct-final-publishable-report_euramet_2021).
- Hole plates, step gauges, plane-parallel artefacts: PTB hole plates in Al and steel (magnification-dependent-mpe-ct_villarragagomez_2017);
  hole-plate sizing by tube voltage and material, asymmetric 28-hole design (ct-coordinate-metrology-ptb-overview_bartscher_2013);
  polymer step gauges (polymer-step-gauge-stability_angel_2015); "cactus" step gauge, step cylinders and step wedges via the
  review in hermanek 2017 (primary papers blocked).
- Radiographic scale and geometry artefacts: 2D Invar hole-grid foils and reversal radiographs (radiographic-scale-calibration-validation_neuschaeferrube_2022);
  point-marker, helix, ring and grid phantoms (geometrical-calibration-xct-review_ferrucci_2015); CT calibration tube CT2 (hermanek 2017).
- Multi-material artefacts: Al/Ti hole cube used
  to benchmark beam-hardening corrections (beam-hardening-multi-material-reference_reiter_2018); gap standards (hermanek 2017);
  cast-aluminium workpiece-near standard with added ceramic spheres (cast-freeform-reference-standard_bartscher_2011).
- Workpiece-like and freeform standards: dismountable cast cylinder head (bartscher 2011); hyperbolic paraboloid freeforms in
  Ti and polymer (advanct 2021); AM multi-feature standard with detachable covers (reference-standard-xct-macro-micro_albajez_2021);
  battery-electrode overhang object with fiducials (battery-electrode-misalignment-reference_yao_2025).
- Structural resolution and image quality: aperiodic spatial frequency standard (structural-resolution-frequency-response_flessner_2014);
  hourglass, PTB groove/flange standard, multi-wave standard, JIMA chart, line-pair gauges, focal-spot cameras (via hermanek 2017).
- Porosity and defect artefacts: hemispherical-calotte dismountable porosity standard (hermanek 2017); PBF-LB/M-like pore
  shapes calibrated by data fusion (ct-porosity-reference-object-pbf_bonato_2025); silicon DRIE flaw phantoms with direct
  bonding (xct-flaw-phantom-photolithography_kim_2025); virtual porosity twins and POD (traceable-porosity-digital-twins_bircher_2021).
- Surface texture artefacts: NPL 3D Roughness Sample made by EBM (advanct 2021; primary paper blocked).
- NMI calibration practice for classical artefacts: ball plate and hole plate key comparisons (apmp-l-k6-ball-hole-plate-comparison_takatsuji_2012,
  euromet-l-k6-ball-plate-comparison_jusko_2013); step gauge key comparison with an in-circulation length change
  (euramet-l-k5-2016-step-gauge-comparison_coveney_2020); reversal calibration and traceability transfer for a CT ball plate (muller 2012).
- Materials and stability: CTE and attenuation tables and selection factors (hermanek 2017); secular change of Zerodur and
  Clearceram vs quartz (long-term-stability-glass-ceramic-scales_takahashi_2011); PEEK/PPS step-gauge stability over one year
  (polymer-step-gauge-stability_angel_2015); hygroscopic expansion of ABS (humidity-length-polymer-parts_gonzalezmadruga_2016);
  transport damage and instability (L-K5 steel step gauge; Empa step cylinders cracking in advanct 2021).

Added in the snowball pass (2026-11-09):
- Reviews and theses: CIRP 2022 keynote cataloguing artefacts per test and error source (metrological-traceability-performance-xct_dewulf_2022);
  Padova thesis with the ISO WG 10 material-influence contribution, hourglass MSR method and focal-spot tests
  (xct-coordinate-metrology-industrial_zanini_2017); PoliTo thesis with low-cost CFRP ball bar and ball plate and a 4-month
  scale-factor series (xct-dimensional-cultural-heritage_vigorelli_2023).
- NMIJ/AIST (Japan) line of work: provisional WG 10 P/E/M/EM tests and their gauges (xct-accuracy-evaluation-standardization_fujimoto_2016);
  beryllium-insert internal-feature gauge, with an aluminium-cast variant proposed for high-energy CT (gauges-industrial-xct-evaluation_osawa_2011);
  step cylinder vs hole plate for material influence (material-dependent-xct-errors_matsuzaki_2015) and its journal follow-up
  on form errors of small features and rotationally asymmetric gauges (bidirectional-measurement-material-xct_matsuzaki_2017);
  W/Al hole-grid plate for detector distortion (detector-distortion-reference-xct_kajima_2014); interim check with a low-CTE
  ceramic 25-sphere artefact (interim-check-xct-performance_sato_2015); NMI dissemination model for CT gauges (dimensional-xct-accuracy-survey_matsuzaki_2017).
- Calibration of the spheres themselves: survey of NMI sphere-diameter routes (sphere interferometers, Abbe machines, low-force
  interferometer, µ-CMM three-sphere method, AIST µ-CMM two-point diameter at 21 nm) (sphere-diameter-calibration-micro-cmm_kondo_2022).
- Hole plates in practice: NPL hole plate in three orientations with co-scanned ball bar (xct-performance-observations-holeplate_corcoran_2016);
  PTB hole plate as scale check beside an AM test artefact (am-alsi10mg-test-artifact-ct-cmm_krasniqi_2025).
- Composites/fibres: dismountable fibre-length reference object for glass-fibre PP (fibre-length-measurement-xct-composites_zanini_2019).
- Porosity/defects: primary paper of the dismountable Al calotte porosity object (porosity-reference-object-xct_hermanek_2016);
  EBM Ti6Al4V artefact with voids and unfused powder (am-artifact-unfused-powder-ct_tawfik_2020).
- Structural resolution: simulated aluminium borehole-pair ISR specimen (interface-structural-resolution-simulation_busch_2023).
- Stability/drift: CFRP ball bar and 100 µm sphere as thermal and focal-spot drift references (temperature-induced-errors-xct_katic_2020).

Cross-references to other areas:
- P0-07: ISO 10360-11, VDI/VDE 2630-1.3/2.1, ASME B89.4.23, CT Audit and other interlaboratory comparisons; P0-07 holds NIST
  JRes Parts I-II on sphere-based performance evaluation (xct-performance-detector-geometry-errors_muralikrishnan_2019,
  xct-performance-rotation-stage-errors_muralikrishnan_2019). The CT Audit euspen 2011 paper was downloaded as
  library/first-intercomparison-ct-dimensional_carmignato_2011 and left for P0-07.
- P0-06: ISO 15530-3 substitution method and calibrated workpieces; GUM-based uncertainty budgets for artefact calibration.
- P0-08: attenuation of artefact materials, multi-material and beam-hardening effects.
- P0-10: process-specific defect shapes (lack of fusion, keyhole, spatter pores) used in defect artefacts.
- P1-03 / P1-06: geometry calibration and voxel-scale correction methods that use these artefacts.
- P0-07 also holds performance-testing-dimensional-xct-systems_zwanenburg_2022 (artefacts per test; cross-reference only).
- P0-08 holds metal-polymer multi-material items (10.1016/j.cirpj.2024.08.003, metal-polymer-assembly-xct-intensity_gallardo_2025).
- P0-12 holds dimensional-artefact DCCs and Katić et al. iCT 2019 voxel-size calibration strategies (10.58286/23709).

Gaps (not covered or only as blocked stubs):
- Primary artefact papers still behind walls or closed: Kiekens 2011 cactus step gauge, Léonard 2014 tetrahedron, Hiller 2012
  ball bar, Illemann 2014, Zanini & Carmignato 2017 hourglass (method now covered via zanini 2017 thesis), Carmignato 2009 fibre
  gauge, Bartscher 2016 ISO material-influence survey (partly covered via zanini 2017 ch. 4), Stolfi 2016 CT tube, Müller 2013
  DTU thesis, Sun 2022 AM roughness traceability, Kruth 2011 review; and, found in this pass, the CIRP 2020 keynote on dimensional
  artefacts (10.1016/j.cirp.2020.05.009, repository copy restricted) and the 2022 high-energy XCT review (10.1088/1361-6633/ac43f6).
- NDT.net proceedings (iCT, DIR) remain the largest walled pool of artefact papers.
- Spheres: one survey on diameter calibration; nothing yet on form calibration routes, homogeneity or density/porosity of
  ruby/alumina/Si3N4/zirconia spheres, or on sphere grades (ISO 3290 for bearing balls not yet recorded).
- CFRP frame and adhesive stability: still only statements in reviews plus one CFRP-mirror lead (Arao 2009, repository down);
  CTE-related statements in katic 2020 and vigorelli 2023 only.
- Heavy metals and high-energy CT: one proposal (osawa 2011, beryllium in cast aluminium); no artefact for steel, Ni alloys,
  tungsten or linac CT was found readable.
- Foams, glass, elastomers, ceramics as artefact or workpiece-like reference materials: nothing found beyond glass spheres
  (hourglass) and borosilicate tubes (pan flute); fibre orientation artefacts still missing (fibre length now covered).
- Assemblies/electronics artefacts, wall-thickness standards: unchanged.
- Virtual / digital reference objects: unchanged (one source; proposed area P0-17).
- Language sweep: Japanese partially covered through J-STAGE in this pass (NMIJ items); Chinese, Korean, French, Italian, Czech,
  Croatian (Horvatić Novak 2018 thesis, host unreachable) still open.
- Commercial artefacts are known only through mentions in papers (§ 4.3: catalogues not used).

Open questions (documented, not answered):
- How calibrated-artefact uncertainty (e.g. 0.9-4 µm for the CT ball plate, about 2 nm for hole-grid pitch) propagates into
  task-specific CT uncertainty for real parts that differ in material and size from the artefact.
- Whether an artefact designed with negligible material influence (sphere forests) and one with strong material influence
  (hole plates, hole cubes) test the same error sources; sources disagree on whether one is sufficient.
- Long-term stability data for CT artefact materials other than glass ceramics and two polymers are missing from the corpus;
  the only CT-side time series are scale-factor drift of the instrument (vigorelli 2023, sato 2015), not artefact drift.
- Whether the WG 10 material-influence tests are better served by step cylinders, hole plates or rotationally asymmetric
  gauges: the NMIJ sources report the hole plate insensitive in one set-up (matsuzaki 2015) and sensitive through form errors
  in another (matsuzaki 2017); zanini 2017 and corcoran 2016 report pose dependence.
- How to calibrate internal features of artefacts traceably when tactile access is impossible (embedded spheres, inserts):
  dismountable designs (hermanek 2016, zanini 2019, albajez 2021), optical access through transparent media, or CT at an NMI
  (matsuzaki 2017 survey) are the routes stated.
- How spectrum-dependent detector penetration depth limits radiographic scale calibration on dense parts (stated as open in 2022).

Saturation estimate: approaching saturation for freely readable sources; not saturated for the literature as a whole.
In the last ten distinct snowball steps or queries of this pass (CFRP stability, high-energy CT, multi-material, texture
artefacts, sphere material, OSTI, forward cites of muralikrishnan 2021 / fujimoto 2015 / neuschaefer-rube 2022, three OpenAlex
artefact searches, recent-artefact search) four returned one or two new readable sources each; overall new-item rate about
15-20 %, and most remaining relevant items are walled (NDT.net, ScienceDirect, IOP, Southampton, DTU, Huddersfield, restricted
Padova copies). Next passes with yield: language sweep (Chinese, Korean, German, French, Italian, Czech, Croatian) and gap fill
on spheres, CFRP stability and high-energy artefacts; the walled items need manual downloads.

Terminology (with original-language terms):
- reference standard, reference object, test object, artefact/artifact, phantom, calibrated workpiece, material measure.
- German: Prüfkörper (test body), Normal / Bezugsnormal (reference standard), Kugelplatte (ball plate), Lochplatte (hole plate),
  Stufenendmaß (step gauge), Kugelstab (ball bar), Kalottenwürfel / Kalottenplatte (calotte cube / plate), Kugelwürfel,
  Kugeltetraeder (sphere cube, sphere tetrahedron), Mehrwellennormal (multi-wave standard), werkstücknaher Prüfkörper
  (workpiece-near test body), Umschlagverfahren (reversal method), Rückführung (traceability).
- Design families: sphere forest / probe forest / stylus star; ball plate; CT tree; CT crown; CT tube; tetrahedron; hourglass
  (two touching spheres); calotte plate/cube; hole plate; hole cube (MM-HC); hole grid standard / hole foil; step gauge;
  step cylinder; step wedge; pan flute gauge; fibre gauge; ASFS; multi-wave standard; flaw phantom; digital twin / virtual reference sample.
- Japanese: 基準器 (reference gauge), ゲージ (gauge), フォレストゲージ (forest gauge), ボールバー, ステップシリンダ / 段付き円筒ゲージ
  (step cylinder), ホールプレート / 穴空き平板ゲージ (hole plate), 回転非対称ゲージ (rotationally asymmetric gauge), 内部評価用基準器,
  画像ひずみ基準器 (detector-distortion reference), 中間点検 (interim check), 標準供給 (dissemination), 二点直径 (two-point diameter),
  標準球 / 基準球 (reference sphere), 試料材質の影響 (material influence), 透過長さ (penetration length), 計測用X線CT (dimensional CT).
- Measurands and tests: probing error form/size (PF, PS), length measurement error E (uni-/bi-directional), sphere
  centre-to-centre distance, structural resolution, En number, KCRV, attenuation-coefficient ratio classes,
  mono-/inter-/in-material measurement, secular change (ppm/yr), coefficient of moisture expansion.

## L2 topic digests

### Artefact families by purpose
- Scale and length error (volume mapping): multi-sphere [fujimoto 2015, muller 2012, muralikrishnan 2021, moroni 2018];
  hole plates [villarragagomez 2017, bartscher 2013]; step gauges [angel 2015]; summary of all families [hermanek 2017].
- Probing (form/size) and threshold setting: single and paired calibrated spheres [moroni 2018].
- Geometry and voxel size: hole-grid foils with reversal radiographs [neuschaeferrube 2022]; multi-sphere + axis shifts and
  in-situ monitoring [advanct 2021]; point-marker/helix/ring phantoms [ferrucci 2015]; CT2 tube [hermanek 2017].
- Structural resolution: ASFS [flessner 2014]; hourglass [moroni 2018, hermanek 2017].
- Material influence: multi-material hole cube [reiter 2018]; gap standards [hermanek 2017];
  workpiece-near cast part with inserts [bartscher 2011]; step cylinders [advanct 2021, bartscher 2013].
- Task-specific / uncertainty (substitution): freeforms [advanct 2021, bartscher 2011]; AM multi-feature [albajez 2021 (IOP)];
  AM test artefact after ISO/ASTM 52902 [krasniqi 2025]; fibre length [zanini 2019];
  battery cell [yao 2025]; porosity [hermanek 2017, bonato 2025, kim 2025, bircher 2021].

### Calibration routes of artefacts
- Tactile CMM with reversal (0°/180°) and transfer from a calibrated CMM ball plate [muller 2012]; tactile CMM with diamond
  probe on aluminium (ruby adhesion issue) [reiter 2018]; CMM against grade I gauge blocks [angel 2015];
  optical CMM traced to a Zerodur scale for hole foils [neuschaeferrube 2022]; confocal microscopy [yao 2025];
  focus variation plus local CT data fusion [bonato 2025]; SEM including cross-sections [kim 2025]; micro-CMM, SEM, AFM [hermanek 2017].
- NMI key-comparison practice (handling, cleaning, supports, environmental logging, pilot stability checks, KCRV/En):
  [takatsuji 2012, jusko 2013, coveney 2020].

### Materials (as stated in sources)
- Frames: CFRP (low attenuation, CTE about 0.2e-6/K) vs ceramic stems (more stable for CMM calibration, cited in muralikrishnan 2021);
  Invar base plates and foils [fujimoto 2015, neuschaefer-rube 2022]; Zerodur, Robax, glass ceramics [takatsuji 2012, takahashi 2011].
- Features: ruby, alumina, ZTA, Si3N4, zirconia spheres; aluminium, titanium, SiC,
  PEEK, PPS, ABS, acrylic, borosilicate, silicon [hermanek 2017, angel 2015, flessner 2014, kim 2025].
- Joining: epoxy, PEEK screws, direct bonding without adhesive [hermanek 2017, reiter 2018, kim 2025].

### Stability and handling evidence
- Glass ceramics shrink about 0.16-0.23 ppm/yr over two years [takahashi 2011].
- PPS step gauges within 3 µm and PEEK within 4 µm over one year [angel 2015]; ABS changes about 15 µm over 50-90 %RH [gonzalezmadruga 2016].
- Transport: steel step gauge length change with bent case screws [coveney 2020];
  ball plate stable despite 10-40 °C and 30-90 %RH in transit [takatsuji 2012]; step cylinders cracked [advanct 2021];
  packaging practice (sealed boxes, foam cases) [hermanek 2017].

### Snowball-pass additions to the L2 topics (2026-11-09)
- Material-influence gauges: step cylinder (inner vs outer) [fujimoto 2016, matsuzaki 2015]; hole plate in several poses
  [zanini 2017, corcoran 2016, matsuzaki 2017]; hole plate with added block [zanini 2017]; rotationally asymmetric gauge [matsuzaki 2017].
- Internal-feature reference values: embedded low-attenuation inserts [osawa 2011]; dismountable inserts [hermanek 2016];
  sandwich with transparent layers [zanini 2019]; detachable covers [albajez 2021].
- Sphere calibration routes: interferometric, Abbe-type, µ-CMM two-point, three-sphere self-calibration [kondo 2022];
  optical (fringe projection) calibration of low-cost ball plate [vigorelli 2023]; tactile CMM 1.5 µm for hourglass spheres [zanini 2017].
- Drift and interim checks: six-parameter affine check with a low-CTE ceramic artefact [sato 2015]; scale-factor series with a ball
  plate [vigorelli 2023]; stationary sphere radiographs for focal-spot drift [katic 2020, dewulf 2022].
- Structural resolution: hourglass extended evaluation [zanini 2017]; ISR borehole-pair specimen (simulation) [busch 2023];
  MSR vs ISR, type A vs type B [dewulf 2022].
- Geometry/detector: W/Al hole-grid plate calibrated by imaging CMM with four-orientation multi-step [kajima 2014].
- AM defects: hemispherical calottes [hermanek 2016]; voids vs unfused powder [tawfik 2020].
