[Home](../../README.md) › [Topics](../README.md) › Reference objects and calibration artefacts

# Reference objects and calibration artefacts

[Reference objects](../../glossary/r.md#reference-object) are parts with calibrated dimensions or known features that are scanned to test, calibrate or correct a CT system: spheres on bars and plates, plates with holes, stepped cylinders, bodies with hidden pores, and many more.
This folder describes the objects themselves, what they are made of, how their reference values are obtained and how stable they are; the tests and workflows that use them are on other pages.

## In brief

- Each family exposes one kind of error: length and scale, probing, [material influence](../../glossary/m.md#material-influence), scanner geometry, [resolution](../../glossary/r.md#resolution), [defects](../../glossary/d.md#defect), or the errors of one task.
- Calibrated spheres on carbon-fibre or ceramic supports carry most length tests, because sphere centres depend little on the surface threshold.
- [Hole plates](../../glossary/h.md#hole-plate), [step cylinders](../../glossary/s.md#step-cylinder) and multi-material cubes add the influence of the material the X-rays cross; whether they test the same errors as spheres is disputed.
- Thin hole-grid foils, sphere bodies and [multi-sphere standards](../../glossary/m.md#multi-sphere-standard) calibrate scanner geometry and [voxel size](../../glossary/v.md#voxel-size), some to 1e-5 or 100 nm as stated.
- Internal features cannot be touched, so pore, fibre and multi-material artefacts are built to come apart for calibration.
- National institutes calibrate artefacts and spheres by tactile and optical coordinate measurement and interferometry, and compare their results in [key comparisons](../../glossary/k.md#key-comparison).
- [Glass ceramics](../../glossary/g.md#glass-ceramic) shrank by fractions of a ppm a year; polymers moved by micrometres with time and humidity; carbon-fibre frames and adhesives lack data.
- The ISO draft for CT [acceptance tests](../../glossary/a.md#acceptance-test) was abandoned mainly over which artefacts to prescribe.

## Pages

- [Families of reference objects](reference-object-families.md) — what counts as a reference object, how the reviews group them, and designs known only through reviews.
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](sphere-based-length-standards.md) — single spheres, [ball bars](../../glossary/b.md#ball-bar), [ball plates](../../glossary/b.md#ball-plate), [sphere forests](../../glossary/s.md#sphere-forest) and tetrahedra.
- [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md) — hole plates and their sizing, [calotte plates](../../glossary/c.md#calotte-plate) and cubes, [step gauges](../../glossary/s.md#step-gauge).
- [Artefacts for material influence and multi-material parts](material-influence-artefacts.md) — step cylinders, hole plates as material gauges, the [multi-material hole cube](../../glossary/m.md#multi-material-hole-cube), dismountable mixed-material bodies.
- [Objects for geometry and voxel-size calibration](geometry-calibration-objects.md) — point-marker [phantoms](../../glossary/p.md#phantom), hole-grid foils and plates, multi-sphere standards for geometry.
- [Objects for resolution, image quality and the focal spot](resolution-and-image-quality-objects.md) — hourglass and frequency-response standards, line pairs, detectability discs, focal-spot and drift objects.
- [Defect, porosity and fibre reference objects](defect-and-porosity-artefacts.md) — closed calottes, etched and printed pores, [unfused powder](../../glossary/u.md#unfused-powder), test blocks, fibre-length objects.
- [Workpiece-like reference objects and master samples](workpiece-like-reference-objects.md) — cast and freeform standards, additive-manufacturing and battery artefacts, surface texture, [master samples](../../glossary/m.md#master-sample).
- [Reference objects for high-energy CT and dense parts](high-energy-and-dense-part-artefacts.md) — gauges and test bodies for 450 kV and MeV CT and dense parts.
- [How reference objects are calibrated](calibrating-reference-objects.md) — tactile, optical and microscopic calibration, internal features, sphere diameters, calibration services.
- [Key comparisons of plate and step-gauge artefacts](artefact-key-comparisons.md) — national-institute comparisons of ball plates, hole plates and step gauges, and what they show about handling.
- [Materials and stability of reference objects](artefact-materials-and-stability.md) — material choice and properties, joints, long-term and moisture stability, packaging.
- [Design criteria and the choice of artefact](artefact-design-and-choice.md) — stated design rules, size and layout, material-neutral against material-specific, the standardisation debate.
- [Virtual reference objects and digital records](virtual-reference-objects.md) — simulated reference objects, how replicas are checked against real scanners, digital certificates of artefacts.

## How this bears on the pipeline

- [stage R (calibration and verification workflows)](../../stages/R-calibration-and-verification.md) — acceptance and [reverification tests](../../glossary/r.md#reverification-test), artefact calibration and [interim checks](../../glossary/i.md#interim-check) all run on these objects.
- [stage C (geometry calibration)](../../stages/C-geometry-calibration.md) — point-marker phantoms, hole grids and multi-sphere standards give the scanner geometry.
- [stage G (scale correction)](../../stages/G-scale-correction.md) — ball bars, ball plates and hole foils give the scale correction factor.
- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — the artefact's calibration [uncertainty](../../glossary/u.md#uncertainty) enters [task-specific uncertainty](../../glossary/t.md#task-specific-uncertainty); [calibrated workpieces](../../glossary/c.md#calibrated-workpiece) serve substitution.
- [stage I (surface determination)](../../stages/I-surface-determination.md) — probing spheres and two-sphere artefacts expose the effect of the surface threshold.
- [stage E (volume artefact correction)](../../stages/E-volume-artefact-correction.md) — multi-material artefacts benchmark beam-hardening and multi-material corrections.
- [stage F (noise and resolution)](../../stages/F-noise-and-resolution.md) and [stage P (data quality and limits)](../../stages/P-data-quality.md) — resolution, detectability and focal-spot objects measure what the data can resolve.
- [stage O (defects, voids and fill)](../../stages/O-defects-voids-fill.md) — [porosity](../../glossary/p.md#porosity), defect and fibre artefacts check detection and sizing.
- [stage L (registration)](../../stages/L-registration.md) and [stage M (multi-scan fusion)](../../stages/M-multi-scan-fusion.md) — [fiducials](../../glossary/f.md#fiducial) and [registration](../../glossary/r.md#registration) features link CT to reference data; hole-plate results depend on pose.
- [stage J (segmentation)](../../stages/J-segmentation.md) — multi-material artefacts test separation of materials.

## Open questions across the subject

- How an artefact's calibration uncertainty carries into the uncertainty of real parts of other material and size.
- Whether artefacts with low and with high material influence test the same error sources; findings on step cylinders, hole plates and asymmetric gauges conflict.
- Whether a standard should prescribe one artefact type or design criteria, and whether same-material or material-neutral artefacts better serve [traceability](../../glossary/t.md#traceability).
- How internal features can be calibrated traceably without taking the object apart.
- Long-term stability of carbon-fibre frames, adhesives and low-cost polymers; sphere form, homogeneity and grades.
- Dimensional artefacts for steel and nickel parts at MeV energies; artefacts for assemblies, fibre orientation, foams and elastomers.
- How spectrum-dependent detector penetration limits radiographic scale calibration on dense parts.
- Primary papers on the cactus step gauge, the tetrahedron, an early ball bar and the hourglass, and a Japanese monograph on 2D gauge calibration, were behind walls ([overviews/P0.md](../../../overviews/P0.md) § 5.2).

<details>
<summary>Terms in other languages</summary>

- English variants: reference standard, reference object, test object, artefact (artifact), phantom, calibrated workpiece, material measure.
- Design families named in the record: sphere forest, probe forest, stylus star; ball plate; CT tree; CT crown; CT tube; tetrahedron; hourglass; calotte plate and cube; hole plate; hole cube (MM-HC); hole grid standard, hole foil; step gauge; step cylinder; step wedge; pan flute gauge; fibre gauge; ASFS; multi-wave standard; flaw phantom; digital twin, virtual reference sample.
- German:
  - Prüfkörper — test body; Normal, Bezugsnormal — reference standard; Kalibrierkörper — calibration body
  - Kugelplatte — ball plate; Lochplatte — hole plate; Stufenendmaß — step gauge; Kugelstab — ball bar
  - Kalottenwürfel, Kalottenplatte — calotte cube, calotte plate; Kugelwürfel, Kugeltetraeder — sphere cube, sphere tetrahedron
  - Mehrwellennormal — multi-wave standard; werkstücknaher Prüfkörper — workpiece-near test body
  - Umschlagverfahren — reversal method; Rückführung — traceability
  - Kugelhantel, Maßstab — sphere dumbbell scale; Bündelblockausgleichung — bundle adjustment; innenliegende Merkmale — internal features; dreiteiliger Prüfkörper — three-part test body
  - Linienpaarstrukturen — line-pair structures; Kontrastfaktor — contrast factor; Doppelplatten-Bildgütetestkörper — duplex-plate IQI; Basisortsauflösung SRb — basic spatial resolution
  - Detail-Erkennbarkeit — detail detectability; Lochtestscheiben — hole test discs; Ringversuch — round robin
- Japanese:
  - 基準器 — reference gauge; ゲージ — gauge; フォレストゲージ — forest gauge; ボールバー — ball bar
  - ステップシリンダ, 段付き円筒ゲージ — step cylinder; ホールプレート, 穴空き平板ゲージ — hole plate; 回転非対称ゲージ — rotationally asymmetric gauge
  - 内部評価用基準器 — gauge for internal measurement; 画像ひずみ基準器 — detector-distortion reference; 中間点検 — interim check
  - 標準供給 — dissemination; 二点直径 — two-point diameter; 標準球, 基準球 — reference sphere
  - 試料材質の影響 — material influence; 透過長さ — penetration length; 計測用X線CT — dimensional CT
- Chinese:
  - 孔板标准器 — hole-plate standard; 孔板校准器 — hole-plate calibrator assembly; 台阶球板标准器 — step ball-plate standard
  - 空间分辨率标准器, 空间分辨力测试卡 — spatial-resolution standard, test card; 定值溯源 — value assignment and traceability; 量值传递 — dissemination
  - 对比试块 — reference test block; 参考标样 — reference specimen; 人工缺陷 — artificial defect; 组装式试块 — assembled test block
  - 示值误差 — indication error; 最大允许误差 MPE — maximum permissible error
- Italian: campione di riferimento; foresta di sfere — sphere forest; piatto con sfere — ball plate; cilindro con sfere — cylinder with spheres; matrice di Pugh — Pugh matrix; specifica tecnica — technical specification.
- Croatian: referentni predmet — reference object; sljedivost — traceability; korekcija veličine voksela — voxel-size correction; granična vrijednost sive skale — grey-value threshold; mjerna nesigurnost — measurement uncertainty.
- Spanish: patrón de referencia; pieza patrón; esferas calibradas poliméricas — calibrated polymer spheres; estabilidad dimensional — dimensional stability; objeto de referencia.
- Polish: wzorzec — gauge, standard; wzorzec z elementami kulistymi; stopniowy stożek cylindryczny; parametry wymiarowo-materiałowe GS/GF/GG.
- Czech: etalon, kalibrační vzorek, referenční těleso.
- Korean: 기준물, 기준 게이지, 볼 플레이트, 측정 불확도.
- French: étalon, pièce de référence, pièce étalon.

</details>

## See also

- [CT standards and performance verification](../ct-standards-and-verification/README.md) — the acceptance tests, comparisons and image-quality standards that use these objects.
- [X-ray physics and material limits](../xray-physics-and-material-limits/README.md) — penetration, multi-material effects and focal-spot measurement.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — traceability, substitution and uncertainty.
- [Defects by material and process](../defects-by-material-and-process/README.md) — the defects that defect artefacts imitate.
- [Processing stages](../../stages/README.md) — the processing stages these objects calibrate and test.

## Sources

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 area overview (scope, topics, gaps, open questions, terminology); all L2 topic digests
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-09; § 3.1, 3.3, 3.4, 3.5, 3.6; § 4 tracks T01, T02, T03, T04, T06, the disposition of P0-17 and the stage table; § 5.1 items attributed to P0-09; § 5.2; § 6.2
- [AREAS.md](../../../AREAS.md) — scope notes and scope additions for P0-09
