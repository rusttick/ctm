[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › How reference objects are calibrated

# How reference objects are calibrated

A [reference object](../../glossary/r.md#reference-object) is only useful once its features have reference values with a stated [uncertainty](../../glossary/u.md#uncertainty), measured on an instrument more accurate than CT and traceable to the metre.
This page describes the routes the sources use: tactile and optical coordinate measurement, microscopy, dismountable designs for internal features, and the calibration of the spheres themselves.

## In brief

- Most artefacts are calibrated on a tactile [coordinate measuring machine](../../glossary/c.md#coordinate-measuring-machine), often with a [reversal method](../../glossary/r.md#reversal-method) or against [gauge blocks](../../glossary/g.md#gauge-block) or a calibrated plate.
- Optical instruments take over for thin foils, small holes, fibres and soft or rough surfaces.
- Internal features cannot be touched: the sources make objects dismountable, look through transparent layers, or propose CT at a national institute.
- National institutes calibrate sphere diameters by interferometry, length machines or [micro-CMMs](../../glossary/m.md#micro-cmm), down to tens of nanometres.
- Reported artefact calibration uncertainties range from about 2 nm (a hole-grid pitch) to several micrometres (a CT [ball plate](../../glossary/b.md#ball-plate)).
- In 2017 no country yet disseminated CT dimensional standards; by 2021 three institutes reported new CT calibration services.

## Tactile coordinate measurement

- The DTU ball plate was calibrated by reversal: measured at 0° and 180°, three times on three days with re-fixturing [Müller et al. 2012](../../sources/c/ct-ball-plate-reference-object_muller_2012.md).
  - [Traceability](../../glossary/t.md#traceability) was transferred from a calibrated CMM ball plate; the budget covers certificate, transfer and [repeatability](../../glossary/r.md#repeatability).
- PTB's multi-material cube was probed with a 1 mm coated diamond stylus, as ruby probes are a problem on aluminium [Reiter et al. 2019](../../sources/b/beam-hardening-multi-material-reference_reiter_2018.md).
  - About 500 000 points were taken on circumferential lines at 7 heights.
- DTU's polymer [step gauges](../../glossary/s.md#step-gauge) were calibrated against grade I steel gauge blocks with a simplified budget [Angel et al. 2015](../../sources/p/polymer-step-gauge-stability_angel_2015.md).
  - Contributions: reference artefact, CMM error limit, workpiece form, temperatures of instrument and artefact, and [reproducibility](../../glossary/r.md#reproducibility).
- [Sphere forests](../../glossary/s.md#sphere-forest) and multi-sphere objects were calibrated off-line on CMMs [Fujimoto et al. 2015](../../sources/d/dimensional-xct-development_fujimoto_2015.md) [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md).
- Hourglass spheres were calibrated for diameter and form on a tactile CMM with 1.5 µm uncertainty [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md).
- A Chinese step ball plate was calibrated on a micro/nano CMM to better than 1.5 µm at 100 mm, with GUM and Monte Carlo evaluation [Tan et al. 2025](../../sources/s/step-ball-plate-xray-3d-measuring-machine_tan_2025.md).
- Tactile probing of rough freeform surfaces raises the question of the surface normal; probe-force normals can be off by up to 25° [Bartscher et al. 2011](../../sources/c/cast-freeform-reference-standard_bartscher_2011.md).
- On rough additively made surfaces the stylus filters the surface mechanically, limiting tactile reference values [Krasniqi et al. 2025](../../sources/a/am-alsi10mg-test-artifact-ct-cmm_krasniqi_2025.md).

## Optical routes

- PTB's Invar hole foils are calibrated on an optical CMM traced to a Zerodur scale, about 4 h per foil, to about 2 nm in mean grid distance [Neuschaefer-Rube et al. 2022](../../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md).
- A tungsten–aluminium grid plate was measured on an imaging CMM [Kajima et al. 2014](../../sources/d/detector-distortion-reference-xct_kajima_2014.md):
  - a spiral path in and out, six round trips, and four orientations 90° apart in a [multi-step method](../../glossary/m.md#multi-step-method);
  - scale corrected against a [line scale](../../glossary/l.md#line-scale) calibrated by laser interferometer, about 0.04 µm at 40 mm;
  - repeatability 1.38 µm on the metal plate against 0.09 µm on a glass sample; edge detection on machined metal dominates.
- A low-cost ball plate was calibrated by [fringe projection](../../glossary/s.md#structured-light-scanning) with a stated σ of ±0.002 mm [Vigorelli 2023](../../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md).
- Optical sensors failed on plain alumina spheres because light [scatters](../../glossary/s.md#scatter) inside them [Bartscher et al. 2011](../../sources/c/cast-freeform-reference-standard_bartscher_2011.md).
- Calottes in the [porosity](../../glossary/p.md#porosity) object were measured by two optical systems while open, U = 1.8–2.5 µm [Hermanek & Carmignato 2016](../../sources/p/porosity-reference-object-xct_hermanek_2016.md).
- [Focus-variation microscopes](../../glossary/f.md#focus-variation-microscopy) gave reference values for additive artefacts and unfused-powder features [Albajez et al. 2021](../../sources/r/reference-standard-xct-macro-micro_albajez_2021.md) [Tawfik et al. 2020](../../sources/a/am-artifact-unfused-powder-ct_tawfik_2020.md).
- Process-like pores were calibrated by fusing multi-view focus-variation data with local high-resolution CT [Bonato et al. 2025](../../sources/c/ct-porosity-reference-object-pbf_bonato_2025.md).
- An imaging-probe CMM measured fibres through transparent layers, including form and misorientation in the uncertainty [Zanini & Carmignato 2019](../../sources/f/fibre-length-measurement-xct-composites_zanini_2019.md).
- Electrode steps were measured by [confocal laser scanning microscopy](../../glossary/c.md#confocal-laser-scanning-microscopy) [Yao et al. 2025](../../sources/b/battery-electrode-misalignment-reference_yao_2025.md).
- An accredited laboratory calibrated pores optically; a multi-sensor micro-CMM calibrated the sphere distances [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md).
- A Nanjing institute used an optical image measuring instrument as reference; only the abstract was read [Guo et al. 2024](../../sources/m/material-influence-ct-accuracy-experiment_guo_2024.md).

## Microscopy and sectioning

- NIST measured etched holes by scanning electron microscopy: top views, stage tilt and polished cross-sections [Kim et al. 2025b](../../sources/x/xct-flaw-phantom-photolithography_kim_2025.md).
  - Cross-section polishing is slow; interferometry and focused ion beams were to be tried.
- A review lists micro-CMM, electron and atomic-force microscopy among artefact calibration routes [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- A Chinese study used metallographic sections as the reference for [defect](../../glossary/d.md#defect) sizes; only the abstract was read [Tu et al. 2024](../../sources/a/am-small-defects-microct-metallography_tu_2024.md).
- A Suzhou institute [assigned values](../../glossary/a.md#assigned-value) to a lithographic standard with several morphology methods; abstract only [Wang et al. 2024a](../../sources/c/ct-spatial-resolution-standard-traceability_wang_2024.md).

## Internal features

- Tactile CMMs cannot reach internal features; a Japanese survey concludes that a dimensional CT at the national institute would be needed to supply them [Matsuzaki 2017](../../sources/d/dimensional-xct-accuracy-survey_matsuzaki_2017.md).
- Dismountable designs measure features open, then close them: [dismountable objects](../../glossary/d.md#dismountable-reference-object) for pores, fibres and multi-material grooves [Hermanek & Carmignato 2016](../../sources/p/porosity-reference-object-xct_hermanek_2016.md) [Uhlmann et al. 2015](../../sources/i/internal-features-multimaterial-step-cylinder_uhlmann_2015.md).
- Detachable covers hide features of an additive artefact until after calibration [Albajez et al. 2021](../../sources/r/reference-standard-xct-macro-micro_albajez_2021.md).
- Embedded inserts of known shape stand in for voids [Osawa et al. 2011](../../sources/g/gauges-industrial-xct-evaluation_osawa_2011.md).

## Calibrating the spheres

- A Japanese article surveys how national institutes calibrate sphere diameters [Kondo 2022](../../sources/s/sphere-diameter-calibration-micro-cmm_kondo_2022.md):
  - sphere interferometers for the 94 mm silicon spheres of the Avogadro project reach about 1 nm but cannot take 1–30 mm [reference spheres](../../glossary/r.md#reference-sphere);
  - Abbe-type length machines reach 0.1–0.2 µm;
  - an industrial vacuum-interferometer machine with 0.7 N gauging force and [Hertz](../../glossary/h.md#hertzian-deformation) correction reaches 74 nm (k = 2);
  - NIST's low-force interferometer reaches below 10 nm (k = 2), for bare spheres only;
  - METAS's micro-CMM with a [three-sphere method](../../glossary/t.md#three-sphere-method) lists 40–78 nm (k = 2) for 2–45 mm spheres.
- The AIST route measures the mean [two-point diameter](../../glossary/t.md#two-point-diameter) at the equator on a micro-CMM [Kondo 2022](../../sources/s/sphere-diameter-calibration-micro-cmm_kondo_2022.md).
  - The probe radius (0.5 mm, 0.3 mN contact force) is calibrated on a low-expansion ceramic gauge block measured by a double-sided interferometer.
  - Atomic-force microscopy corrects the [roughness](../../glossary/r.md#roughness) between optical and mechanical surface: 10–30 nm on special blocks, 30–50 nm on a commercial zirconia block.
  - The example reached 21 nm (k = 2); the roughness correction dominates.
- Sphere specifications as stated: grade 3 zirconia spheres with form below 0.08 µm [Neukamm et al. 2010](../../sources/c/ct-geometry-test-body-photogrammetry_neukamm_2010.md); grade 5 alumina spheres [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md).
- Polymer precision spheres came with ±25 µm diameter and ±12 µm form tolerances [Gallardo et al. 2022](../../sources/p/polymer-spheres-dimensional-stability-ct-standard_gallardo_2022.md).

## Who calibrates

- A European project reports new CT calibration services at PTB, VTT and METAS [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md).
- NMIJ planned a model in which it assigns calibrated values, such as sphere distances, to gauges held by calibration laboratories [Matsuzaki 2017](../../sources/d/dimensional-xct-accuracy-survey_matsuzaki_2017.md).
  - The survey states that no country then disseminated CT dimensional standards.
- An accredited laboratory certified the centre distance of a bought two-sphere bar [Scherberich et al. 2025](../../sources/t/two-ball-phantom-ct-measurement-accuracy_scherberich_2025.md).
- Accepted routes to traceability are on [Traceability and the calibration hierarchy](../uncertainty-and-conformity/traceability-and-calibration-hierarchy.md).
- [Machine-readable](../../glossary/m.md#machine-readable) certificates for dimensional artefacts are on [Virtual reference objects and digital records](virtual-reference-objects.md).

## Gaps and open questions

- No source covers routes for sphere form calibration, homogeneity or density of sphere materials.
- Calibrating internal features traceably without dismounting is open.
- How the artefact's calibration uncertainty carries into the uncertainty for real parts is open in the record.

## See also

- [Key comparisons of plate and step-gauge artefacts](artefact-key-comparisons.md) — how national institutes compare their artefact calibrations.
- [Traceability and the calibration hierarchy](../uncertainty-and-conformity/traceability-and-calibration-hierarchy.md) — the chain to the metre.
- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — where artefact uncertainty enters.
- [stage R (calibration and verification workflows)](../../stages/R-calibration-and-verification.md) — the workflows.

## Sources

- [Albajez et al. 2021](../../sources/r/reference-standard-xct-macro-micro_albajez_2021.md) — Reference standard for the uncertainty estimation of X-ray computed tomography measurements of complex macro- and micro-geometries
- [Angel et al. 2015](../../sources/p/polymer-step-gauge-stability_angel_2015.md) — Medium term stability investigation of polymer step gauges for CT scanner verification
- [Bartscher et al. 2011](../../sources/c/cast-freeform-reference-standard_bartscher_2011.md) — Application of an industrial CT reference standard for cast freeform shaped workpieces
- [Bonato et al. 2025](../../sources/c/ct-porosity-reference-object-pbf_bonato_2025.md) — Improving X-ray CT porosity analysis towards enhanced in-situ monitoring and real-time defect prediction in metal laser powder bed fusion
- [Fujimoto et al. 2015](../../sources/d/dimensional-xct-development_fujimoto_2015.md) — Development of dimensional X-ray computed tomography
- [Gallardo et al. 2022](../../sources/p/polymer-spheres-dimensional-stability-ct-standard_gallardo_2022.md) — Evaluación de la estabilidad dimensional de esferas calibradas poliméricas para su aplicación en un patrón de referencia para tomografía computarizada (CT) [Evaluation …
- [Guo et al. 2024](../../sources/m/material-influence-ct-accuracy-experiment_guo_2024.md) — 材料对工业CT测量精度影响的实验研究 [Experimental research on the influence of materials on the measurement accuracy of industrial CT]
- [Hermanek & Carmignato 2016](../../sources/p/porosity-reference-object-xct_hermanek_2016.md) — Reference object for evaluating the accuracy of porosity measurements by X-ray computed tomography
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md) — Metrological evaluation and classification of porosity in metal additive manufacturing using X-ray computed tomography
- [Kajima et al. 2014](../../sources/d/detector-distortion-reference-xct_kajima_2014.md) — 画像測定機によるX線CT装置用検出器画像ひずみ基準器の評価 [Evaluation of a reference for X-ray CT detector distortion using a CMM with an imaging probing system]
- [Kim et al. 2025b](../../sources/x/xct-flaw-phantom-photolithography_kim_2025.md) — X-ray computed tomography flaw phantom development: stepper photolithography and deep reactive ion etching — fabrication and reference measurements
- [Kondo 2022](../../sources/s/sphere-diameter-calibration-micro-cmm_kondo_2022.md) — µ-CMMを用いた球の直径校正 [Sphere diameter measurement using a micro-coordinate measuring machine]
- [Krasniqi et al. 2025](../../sources/a/am-alsi10mg-test-artifact-ct-cmm_krasniqi_2025.md) — Evaluation of CT and CMM measurement uncertainty for an additively manufactured AlSi10Mg test artifact
- [Matsuzaki 2017](../../sources/d/dimensional-xct-accuracy-survey_matsuzaki_2017.md) — 計測用X線CTの高精度化に関する調査研究 [A survey on improving accuracy of dimensional X-ray computed tomography]
- [Müller et al. 2012](../../sources/c/ct-ball-plate-reference-object_muller_2012.md) — New reference object for metrological performance testing of industrial CT systems
- [Neukamm et al. 2010](../../sources/c/ct-geometry-test-body-photogrammetry_neukamm_2010.md) — Untersuchung der geometrischen Eigenschaften industrieller CT mit Hilfe eines neuartigen Prüfkörpers und den Methoden der Photogrammetrie [Investigation of the geometric …
- [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md) — 17IND08 AdvanCT — Advanced Computed Tomography for dimensional and surface measurements in industry
- [Neuschaefer-Rube et al. 2022](../../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md) — Validation of a fast and traceable radiographic scale calibration of dimensional computed tomography
- [Osawa et al. 2011](../../sources/g/gauges-industrial-xct-evaluation_osawa_2011.md) — 産業用X線CT装置の幾何形状計測精度検証のための基準器開発 [Development of gauges used for evaluation of dimension measurement capability of industrial X-ray CT systems]
- [Reiter et al. 2019](../../sources/b/beam-hardening-multi-material-reference_reiter_2018.md) — Case study of empirical beam hardening correction methods for dimensional X-ray computed tomography using a dedicated multi-material reference standard
- [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md) — Simple interim check of measuring performance for X-ray computed tomography used as coordinate measuring system
- [Scherberich et al. 2025](../../sources/t/two-ball-phantom-ct-measurement-accuracy_scherberich_2025.md) — Measurement accuracy of CT systems: The importance of calibration phantoms
- [Tan et al. 2025](../../sources/s/step-ball-plate-xray-3d-measuring-machine_tan_2025.md) — X射线三维尺寸测量机台阶球板标准器的研制及应用 [Development and application of a step ball-plate standard for X-ray three-dimensional size measuring machines]
- [Tawfik et al. 2020](../../sources/a/am-artifact-unfused-powder-ct_tawfik_2020.md) — Development of an additive manufactured artifact to characterize unfused powder using computed tomography
- [Tu et al. 2024](../../sources/a/am-small-defects-microct-metallography_tu_2024.md) — 增材制造小缺陷的显微CT检测 [Micro-CT detection of small defects in additive manufacturing]
- [Uhlmann et al. 2015](../../sources/i/internal-features-multimaterial-step-cylinder_uhlmann_2015.md) — Einflüsse bei der messtechnischen Erfassung innenliegender Merkmale mittels Computertomographie [Influences on the measurement of internal features by computed …
- [Vigorelli 2023](../../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md) — Dimensional measurements with X-ray computed tomography and application to cultural heritage
- [Wang et al. 2024a](../../sources/c/ct-spatial-resolution-standard-traceability_wang_2024.md) — 一种新型工业CT空间分辨率标准器定值溯源及应用研究 [Metrological traceability and application of a new kind of industrial CT spatial resolution standard device]
- [Yao et al. 2025](../../sources/b/battery-electrode-misalignment-reference_yao_2025.md) — Development of reference standards for metrological evaluation of battery electrode misalignment using X-ray computed tomography
- [Zanini & Carmignato 2019](../../sources/f/fibre-length-measurement-xct-composites_zanini_2019.md) — Enhancing fiber length measurements performed by X-ray computed tomography for improving the production quality of composite materials
- [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md) — X-ray computed tomography for coordinate metrology and industrial applications

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L2 "Calibration routes of artefacts", "Sphere calibration routes", "Internal-feature reference values"; L3 open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 3.1, § 3.3; § 5.1 track T01 items attributed to P0-09

<!-- referenced-by:start -->
## Referenced by

- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md)
- [Defect, porosity and fibre reference objects](defect-and-porosity-artefacts.md)
- [Families of reference objects](reference-object-families.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: H](../../glossary/h.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: T](../../glossary/t.md)
- [Good-practice certificates and the refType vocabulary](../digital-quality-infrastructure/good-practice-certificates-and-reftypes.md)
- [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md)
- [Key comparisons of plate and step-gauge artefacts](artefact-key-comparisons.md)
- [Materials and stability of reference objects](artefact-materials-and-stability.md)
- [Reference objects and calibration artefacts](README.md)
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](sphere-based-length-standards.md)
- [Traceability and the calibration hierarchy](../uncertainty-and-conformity/traceability-and-calibration-hierarchy.md)
<!-- referenced-by:end -->
