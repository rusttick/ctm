[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Artefacts for material influence and multi-material parts

# Artefacts for material influence and multi-material parts

The material of a part and the length of material the X-rays cross change CT dimensional results, so a test on sphere distances alone can miss errors that real parts show.
This page describes the objects built to reveal that [material influence](../../glossary/m.md#material-influence): step cylinders, [hole plates](../../glossary/h.md#hole-plate) in several poses, multi-material cubes and dismountable bodies of mixed materials.

## In brief

- A [step cylinder](../../glossary/s.md#step-cylinder) changes the [penetration length](../../glossary/p.md#penetration-length) along its axis; comparing inner and outer diameters per step exposes material effects.
- Hole plates revealed material influence in some set-ups and not in others; one study traced the effect to [form errors](../../glossary/f.md#form-error) of the holes.
- PTB's [multi-material hole cube](../../glossary/m.md#multi-material-hole-cube) joins aluminium and titanium halves; it was also used to benchmark [beam hardening](../../glossary/b.md#beam-hardening) corrections on lengths.
- Dismountable bodies let tactile probes reach features that become internal once assembled, and let the material around them be changed.
- Several studies saw errors grow with material density or with denser neighbouring parts.
- The physics behind these effects is on [Metal and multi-material effects](../xray-physics-and-material-limits/metal-and-multi-material-effects.md) and [Penetration limits and voltage selection](../xray-physics-and-material-limits/penetration-limits-and-voltage-selection.md).

## Step cylinders

- A Japanese national-institute series used an aluminium step cylinder with five outer diameters and one inner diameter [Fujimoto et al. 2016](../../sources/x/xct-accuracy-evaluation-standardization_fujimoto_2016.md).
  - Before and after corrections the errors went from about ±40 µm to ±20 µm; the inner/outer split was attributed mainly to the [polychromatic](../../glossary/p.md#polychromatic) spectrum.
- A second test used an aluminium step cylinder of up to 60 mm outer diameter, calibrated on a CMM [Matsuzaki et al. 2015](../../sources/m/material-dependent-xct-errors_matsuzaki_2015.md).
  - Material influence showed as a difference between inner- and outer-diameter errors.
- A keynote shows two designs: up to 50 mm with a central bore (Japan), and 250 mm without a bore (PTB) [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- A Polish group used an aluminium stepped cylinder with seven steps from 40 to 10 mm and a 5 mm through-bore [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md).
  - Outer-diameter errors were −11 to −22 µm; inner ones ranged from about −1 µm to over 0.1 mm, the largest blamed on a damaged bore.
- A European project made step cylinders of ABS, aluminium and steel with 8–28 mm steps and used them as a scale of difficulty [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md).
  - They cracked over time, which compromised a fast-CT study.
- PTB slides add the step cylinder as an extra material test to the length test [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md).
- A review lists step cylinders with and without a central hole, [step wedges](../../glossary/s.md#step-wedge) and hollow cylinders [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).

## Hole plates as material gauges

- A 48 × 48 mm aluminium hole plate measured in seven directions did not show material influence, because the penetration length did not vary in that set-up [Matsuzaki et al. 2015](../../sources/m/material-dependent-xct-errors_matsuzaki_2015.md).
  - The study took a "representative point" from ISO 10360-8 to reduce surface noise in single-point probing.
  - It cites an error model E = a + b·l + c + d·L, with measured length l and penetration length L.
- A follow-up traced the gap between between-centre and between-wall errors to local form errors of the holes [Matsuzaki et al. 2017](../../sources/b/bidirectional-measurement-material-xct_matsuzaki_2017.md).
  - Simulation attributed them mainly to beam hardening, with [scatter](../../glossary/s.md#scatter) much smaller.
  - It proposes a [rotationally asymmetric gauge](../../glossary/r.md#rotationally-asymmetric-gauge), whose penetration length changes with [projection](../../glossary/p.md#projection) angle.
- A Padova survey for the ISO working group scanned an uncalibrated PTB aluminium hole plate in three poses [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md).
  - Tilting the plate from vertical to 45° changed lengths significantly; a 10 mm aluminium block over half the plate did not visibly change variability.
  - Two beam-hardening presets visibly changed the between-wall results.
- An NPL plate scanned at 0°, 45° and 90° showed the largest spread at 0°; noise appeared to depend on the material traversed [Corcoran et al. 2016](../../sources/x/xct-performance-observations-holeplate_corcoran_2016.md).
- Hole-plate designs are on [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md).

## Multi-material hole cube

- PTB's cube is 30 mm across, of an aluminium half (EN AW 5083) and a titanium half (Ti6Al4V) joined with PEEK screws [Reiter et al. 2019](../../sources/b/beam-hardening-multi-material-reference_reiter_2018.md).
  - It has 17 bore holes and 12 V-grooves; a step-like cut gives different aluminium-to-titanium ratios along its height.
  - It was made for a multi-material length test; holes crossing both halves were excluded, as the halves may not be concentric.
  - An [empirical cupping correction](../../glossary/e.md#empirical-cupping-correction) cut the extreme multi-material length errors by more than a factor of 4 (as stated).
- The authors call aluminium with titanium a moderate pair; steel or tungsten with plastic was not covered.

## Dismountable and mixed-material bodies

- TU Berlin and Fraunhofer IPK built a three-part body of two step cylinders and one cylinder [Uhlmann et al. 2015](../../sources/i/internal-features-multimaterial-step-cylinder_uhlmann_2015.md).
  - Parts of POM (1.4 g/cm³), aluminium (2.7 g/cm³) and brass (8.5 g/cm³) can be swapped, so the material around an internal feature changes.
  - Outer grooves are measured by touch; assembled, they form internal features for CT.
  - Mean offsets were 1.3 µm (POM against aluminium) and 1.8 µm (POM against aluminium and brass), on one system.
  - Groove diameters fell by about 0.02 µm per kV over 90–130 kV.
- A PTB/BAM cast-aluminium segment with added zirconia-toughened alumina spheres was used to study multi-material disturbance on 34 surface patches [Bartscher et al. 2011](../../sources/c/cast-freeform-reference-standard_bartscher_2011.md).
- A review describes multi-material gap standards of aluminium, titanium and silicon carbide, scanned with [dual-energy CT](../../glossary/d.md#dual-energy-ct), and a sphere of two bonded hemispheres [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- A Japanese proposal embeds low-attenuation beryllium cylinders in epoxy, so they appear as voids of known shape [Osawa et al. 2011](../../sources/g/gauges-industrial-xct-evaluation_osawa_2011.md); see [Reference objects for high-energy CT and dense parts](high-energy-and-dense-part-artefacts.md).

## Metal–polymer test objects

- A Zaragoza test object surrounds four PA12 cylinders with aluminium or steel tubes sized for transmitted fractions of 0.08 to 0.48 [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md).
  - Steel gave more noise than aluminium at the same transmitted fraction.
- A second object carries polymer precision spheres (PP, PA6.6, POM, PTFE) on a PETG base, covered by steel screws, aluminium or steel plates [Gallardo et al. 2024](../../sources/m/metal-polymer-material-density-xct_gallardo_2024.md).
  - Lower-density polymers were affected more; form error was affected most.
- A Nanjing metrology institute scanned samples of several metals and non-metals and found errors growing with density; only the abstract was read [Guo et al. 2024](../../sources/m/material-influence-ct-accuracy-experiment_guo_2024.md).

## Gaps and open questions

- Findings conflict: the hole plate was insensitive in one Japanese set-up and sensitive through hole form errors in another; two other studies report pose dependence.
- Whether low- and high-material-influence artefacts test the same error sources is open; see [Design criteria and the choice of artefact](artefact-design-and-choice.md).
- No multi-material artefact for strongly distorting pairs such as steel with plastic was found.
- No [uncertainty](../../glossary/u.md#uncertainty) statement was yet possible for multi-material internal features [Uhlmann et al. 2015](../../sources/i/internal-features-multimaterial-step-cylinder_uhlmann_2015.md).

## See also

- [stage E (volume artefact correction)](../../stages/E-volume-artefact-correction.md) — corrections tested with these artefacts.
- [Multi-material interfaces](../../stages/multi-material-interfaces.md) — surfaces between materials.
- [material class](../../glossary/m.md#material-class) — how acceptance tests split limits by material.
- [Metal and multi-material effects](../xray-physics-and-material-limits/metal-and-multi-material-effects.md) — the physics of the effects.

## Sources

- [Bartscher et al. 2011](../../sources/c/cast-freeform-reference-standard_bartscher_2011.md) — Application of an industrial CT reference standard for cast freeform shaped workpieces
- [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md) — Coordinate metrology using computed tomography systems — an overview of PTB's activities with a focus to standardization
- [Corcoran et al. 2016](../../sources/x/xct-performance-observations-holeplate_corcoran_2016.md) — Observations on the performance of X-ray computed tomography for dimensional metrology
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Fujimoto et al. 2016](../../sources/x/xct-accuracy-evaluation-standardization_fujimoto_2016.md) — X線CT装置の精度評価法標準化と高度化 [Development of X-ray CT system for dimensional metrology and standardization of accuracy evaluation method]
- [Gallardo et al. 2024](../../sources/m/metal-polymer-material-density-xct_gallardo_2024.md) — On the effect of material density in dimensional evaluations by X-ray computed tomography of metal-polymer multi-material parts
- [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [Guo et al. 2024](../../sources/m/material-influence-ct-accuracy-experiment_guo_2024.md) — 材料对工业CT测量精度影响的实验研究 [Experimental research on the influence of materials on the measurement accuracy of industrial CT]
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md) — Wzorce do badania dokładności przemysłowych tomografów komputerowych i przykłady ich zastosowania [Gauges for accuracy tests of industrial CT scanners and examples of …
- [Matsuzaki et al. 2015](../../sources/m/material-dependent-xct-errors_matsuzaki_2015.md) — 幾何形状計測用X線CTにおける試料材質由来の寸法測定誤差に関する研究 [Detecting measurement error caused by object material for dimensional X-ray CT]
- [Matsuzaki et al. 2017](../../sources/b/bidirectional-measurement-material-xct_matsuzaki_2017.md) — A study of mechanism of bi-directional measurement influenced by material on dimensional measurement using X-ray CT. International Journal of Automation Technology …
- [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md) — 17IND08 AdvanCT — Advanced Computed Tomography for dimensional and surface measurements in industry
- [Osawa et al. 2011](../../sources/g/gauges-industrial-xct-evaluation_osawa_2011.md) — 産業用X線CT装置の幾何形状計測精度検証のための基準器開発 [Development of gauges used for evaluation of dimension measurement capability of industrial X-ray CT systems]
- [Reiter et al. 2019](../../sources/b/beam-hardening-multi-material-reference_reiter_2018.md) — Case study of empirical beam hardening correction methods for dimensional X-ray computed tomography using a dedicated multi-material reference standard
- [Uhlmann et al. 2015](../../sources/i/internal-features-multimaterial-step-cylinder_uhlmann_2015.md) — Einflüsse bei der messtechnischen Erfassung innenliegender Merkmale mittels Computertomographie [Influences on the measurement of internal features by computed …
- [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md) — X-ray computed tomography for coordinate metrology and industrial applications

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 "Multi-material artefacts", snowball and language-sweep additions; L2 "Material-influence gauges", "Internal-feature reference values"; open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-09; § 3.5; § 4 track T03 and T07; § 5.1 track T01 items attributed to P0-09

<!-- referenced-by:start -->
## Referenced by

- [Beam-hardening correction and material data](../../stages/beam-hardening-reprojection-and-material-data.md)
- [Design criteria and the choice of artefact](artefact-design-and-choice.md)
- [Families of reference objects](reference-object-families.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: S](../../glossary/s.md)
- [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md)
- [How the CT acceptance test designs differ](../ct-standards-and-verification/ct-acceptance-test-designs-compared.md)
- [Material and defect coverage](../../threads/material-and-defect-coverage.md)
- [Metal and multi-material effects](../xray-physics-and-material-limits/metal-and-multi-material-effects.md)
- [Multi-material interfaces](../../stages/multi-material-interfaces.md)
- [Reference objects and calibration artefacts](README.md)
- [Reference objects for high-energy CT and dense parts](high-energy-and-dense-part-artefacts.md)
- [Volume artefact correction (stage E)](../../stages/E-volume-artefact-correction.md)
- [Workpiece-like reference objects and master samples](workpiece-like-reference-objects.md)
<!-- referenced-by:end -->
