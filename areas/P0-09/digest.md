# P0-09 — Reference objects and calibration artefacts — digest

pass-state: seed complete 2026-11-08
progress: seed pass finished with 26 entries in sources.md; 3 exclusions; 15 blocked events (10 BW, 3 RW, 2 PW) in log.md.
The pass was interrupted once by an API limit and resumed from the log tail.

## L3 area overview

Scope covered in the seed pass: design, materials, calibration and stability of reference objects used to verify, calibrate
and evaluate uncertainty of dimensional X-ray CT, plus the classical CMM artefacts (ball/hole plates, step gauges, ball bars,
spheres) whose NMI calibration practice CT artefacts inherit.
The CT performance-verification standards themselves (ISO 10360-11, VDI/VDE 2630-1.3, ASME B89.4.23, EN 16016, ASTM E1695)
belong to P0-07 and are only cross-referenced here.

Topics and coverage (slugs in sources.md):
- Reviews and theses: a structured review of CT artefacts by purpose plus a good-practice guide on material choice, design,
  manufacture, packaging and calibration (reference-standards-traceable-xct_hermanek_2017); PTB multi-material acceptance-test
  dissertation (multi-material-acceptance-testing-ct_borgesdeoliveira_2021); geometry-calibration review with phantom designs
  (geometrical-calibration-xct-review_ferrucci_2015); PTB overview slides (ct-coordinate-metrology-ptb-overview_bartscher_2013);
  PTB CMM-traceability article in German (rueckfuehrung-koordinatenmessgeraete_jusko_2007).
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
- Multi-material artefacts: compound hemisphere spheres and two-part hole cubes (borgesdeoliveira 2021); Al/Ti hole cube used
  to benchmark beam-hardening corrections (beam-hardening-multi-material-reference_reiter_2018); gap standards (hermanek 2017);
  cast-aluminium workpiece-near standard with added ceramic spheres (cast-freeform-reference-standard_bartscher_2011).
- Workpiece-like and freeform standards: dismountable cast cylinder head (bartscher 2011); hyperbolic paraboloid freeforms in
  Ti and polymer (advanct 2021); AM multi-feature standard with detachable covers (reference-standard-xct-contact-noncontact_albajez_2021);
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
  transport damage and instability (borgesdeoliveira 2021 hole-cube shift; L-K5 steel step gauge; Empa step cylinders cracking in advanct 2021).

Cross-references to other areas:
- P0-07: ISO 10360-11, VDI/VDE 2630-1.3/2.1, ASME B89.4.23, CT Audit and other interlaboratory comparisons; P0-07 holds NIST
  JRes Parts I-II on sphere-based performance evaluation (xct-performance-detector-geometry-errors_muralikrishnan_2019,
  xct-performance-rotation-stage-errors_muralikrishnan_2019). The CT Audit euspen 2011 paper was downloaded as
  library/first-intercomparison-ct-dimensional_carmignato_2011 and left for P0-07.
- P0-06: ISO 15530-3 substitution method and calibrated workpieces; GUM-based uncertainty budgets for artefact calibration.
- P0-08: attenuation of artefact materials, multi-material and beam-hardening effects.
- P0-10: process-specific defect shapes (lack of fusion, keyhole, spatter pores) used in defect artefacts.
- P1-03 / P1-06: geometry calibration and voxel-scale correction methods that use these artefacts.

Gaps (not covered or only as blocked stubs):
- Several primary artefact papers are behind bot walls or closed access: Kiekens 2011 cactus step gauge, Léonard 2014
  touching-sphere tetrahedron, Hiller 2012 ball bar, Illemann 2014 structural-resolution standard, Zanini 2017 hourglass,
  Carmignato 2009 fibre gauge, Bartscher 2016 ISO material-influence survey, Stolfi 2016 CT tube, Müller 2013 DTU thesis,
  Sun 2022 AM roughness traceability, Kruth 2011 review.
- NDT.net proceedings (iCT, DIR) carry many artefact papers (METAS multi-sphere radiography, LNE/Obaton AM machined standards,
  PTB multi-material P/E tests, Illemann hole foils); all BW.
- Spheres themselves: no source yet on sphere calibration (diameter/form) for CT use, sphere materials' homogeneity, or
  ruby/alumina/zirconia/Si3N4 sphere grades.
- Carbon-fibre (CFRP) frame stability, adhesive creep and humidity effects on CFRP: only statements inside reviews.
- Artefacts for heavy metals and high-energy CT (steel, Ni alloys, tungsten), large-volume and linac CT: hardly covered.
- Composite and fibre artefacts (fibre orientation, fibre length), foams, glass, ceramics, elastomers: one blocked lead only.
- Assemblies and electronics artefacts (beyond the battery object), wall-thickness standards, internal-thread/channel artefacts.
- Virtual / digital reference objects and their validation (only one source).
- Non-English sources: one German article; Japanese, Chinese, Korean, French, Italian, Czech (CMI freeform) not yet searched.
- Commercial artefacts are known only through mentions in papers (§ 4.3: catalogues not used).

Open questions (documented, not answered):
- How calibrated-artefact uncertainty (e.g. 0.9-4 µm for the CT ball plate, about 2 nm for hole-grid pitch) propagates into
  task-specific CT uncertainty for real parts that differ in material and size from the artefact.
- Whether an artefact designed with negligible material influence (sphere forests) and one with strong material influence
  (hole plates, hole cubes) test the same error sources; sources disagree on whether one is sufficient.
- Long-term stability data for CT artefact materials other than glass ceramics and two polymers are missing from the corpus.
- How spectrum-dependent detector penetration depth limits radiographic scale calibration on dense parts (stated as open in 2022).

Saturation estimate: not saturated.
In the last ten distinct queries or snowball steps, about half returned at least one new relevant, readable source; new-item
rate well above 10 %, with access walls (rather than lack of literature) limiting yield.
Snowball (Hermanek 2017, Borges de Oliveira 2021, Muralikrishnan 2021 reference lists) and NDT.net-free alternative copies
are the obvious next steps.

Terminology (with original-language terms):
- reference standard, reference object, test object, artefact/artifact, phantom, calibrated workpiece, material measure.
- German: Prüfkörper (test body), Normal / Bezugsnormal (reference standard), Kugelplatte (ball plate), Lochplatte (hole plate),
  Stufenendmaß (step gauge), Kugelstab (ball bar), Kalottenwürfel / Kalottenplatte (calotte cube / plate), Kugelwürfel,
  Kugeltetraeder (sphere cube, sphere tetrahedron), Mehrwellennormal (multi-wave standard), werkstücknaher Prüfkörper
  (workpiece-near test body), Umschlagverfahren (reversal method), Rückführung (traceability).
- Design families: sphere forest / probe forest / stylus star; ball plate; CT tree; CT crown; CT tube; tetrahedron; hourglass
  (two touching spheres); calotte plate/cube; hole plate; hole cube (MM-HC); hole grid standard / hole foil; step gauge;
  step cylinder; step wedge; pan flute gauge; fibre gauge; ASFS; multi-wave standard; flaw phantom; digital twin / virtual reference sample.
- Measurands and tests: probing error form/size (PF, PS), length measurement error E (uni-/bi-directional), sphere
  centre-to-centre distance, structural resolution, En number, KCRV, attenuation-coefficient ratio classes,
  mono-/inter-/in-material measurement, secular change (ppm/yr), coefficient of moisture expansion.

## L2 topic digests

### Artefact families by purpose
- Scale and length error (volume mapping): multi-sphere [fujimoto 2015, muller 2012, muralikrishnan 2021, moroni 2018];
  hole plates [villarragagomez 2017, bartscher 2013]; step gauges [angel 2015]; summary of all families [hermanek 2017].
- Probing (form/size) and threshold setting: single and paired calibrated spheres [moroni 2018]; compound multi-material spheres [borgesdeoliveira 2021].
- Geometry and voxel size: hole-grid foils with reversal radiographs [neuschaeferrube 2022]; multi-sphere + axis shifts and
  in-situ monitoring [advanct 2021]; point-marker/helix/ring phantoms [ferrucci 2015]; CT2 tube [hermanek 2017].
- Structural resolution: ASFS [flessner 2014]; hourglass [moroni 2018, hermanek 2017].
- Material influence: MM-HC and compound spheres [borgesdeoliveira 2021, reiter 2018]; gap standards [hermanek 2017];
  workpiece-near cast part with inserts [bartscher 2011]; step cylinders [advanct 2021, bartscher 2013].
- Task-specific / uncertainty (substitution): freeforms [advanct 2021, bartscher 2011]; AM multi-feature [albajez 2021];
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
- Features: ruby, alumina, ZTA, Si3N4, zirconia spheres; N-SF6 optical glass [borgesdeoliveira 2021]; aluminium, titanium, SiC,
  PEEK, PPS, ABS, acrylic, borosilicate, silicon [hermanek 2017, angel 2015, flessner 2014, kim 2025].
- Joining: epoxy (gap 50-150 µm in compound spheres; CTE above 100e-6/K warned), PEEK screws, direct bonding without adhesive
  [borgesdeoliveira 2021, hermanek 2017, reiter 2018, kim 2025].

### Stability and handling evidence
- Glass ceramics shrink about 0.16-0.23 ppm/yr over two years [takahashi 2011].
- PPS step gauges within 3 µm and PEEK within 4 µm over one year [angel 2015]; ABS changes about 15 µm over 50-90 %RH [gonzalezmadruga 2016].
- Transport: hole-cube halves shifted [borgesdeoliveira 2021]; steel step gauge length change with bent case screws [coveney 2020];
  ball plate stable despite 10-40 °C and 30-90 %RH in transit [takatsuji 2012]; step cylinders cracked [advanct 2021];
  packaging practice (sealed boxes, foam cases) [hermanek 2017].
