[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Sphere-based standards

# Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra

Most CT length tests measure the distances between the centres of calibrated spheres, held on bars, plates, stems or frames.
This page describes those objects: what they are made of, how they are laid out, and what the sources report about using them.

## In brief

- A sphere centre is found from the whole surface and depends little on where the surface threshold is set; sphere diameters do depend on it.
- A single calibrated sphere tests probing form and size; two spheres let one set the threshold for the other.
- [Ball bars](../../glossary/b.md#ball-bar) carry two spheres on a carbon-fibre rod; [ball plates](../../glossary/b.md#ball-plate) carry a grid of spheres on a plate.
- [Sphere forests](../../glossary/s.md#sphere-forest) and other [multi-sphere standards](../../glossary/m.md#multi-sphere-standard) stand spheres on stems at several heights to fill the measuring volume.
- Small sphere groups such as [tetrahedra](../../glossary/t.md#tetrahedron-artefact) serve small volumes and comparisons.
- A simulation found that only an object filling the measuring volume was highly sensitive to all 55 geometry errors studied.

## Why spheres

- Sphere-to-sphere distances avoid edge effects that change with source power, which diameters suffer [Katić et al. 2020](../../sources/t/temperature-induced-errors-xct_katic_2020.md).
- Centre-to-centre distances are threshold-independent; diameters and lengths on real objects are not [Vigorelli 2023](../../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md).
- Sphere arrangements have negligible [material influence](../../glossary/m.md#material-influence), unlike [hole plates](../../glossary/h.md#hole-plate) [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md).
- How the spheres themselves are calibrated is on [How reference objects are calibrated](calibrating-reference-objects.md).

## Single spheres for probing tests

- One study used ceramic spheres of Ø25 mm and Ø5 mm for [probing form and size](../../glossary/p.md#probing-error) [Moroni & Petrò 2018](../../sources/p/performance-verification-3d-xct-discussion_moroni_2018.md).
  - With the default threshold: P_F 68.1 µm and P_S −104.9 µm on a large system, 2.2 µm and 9.0 µm on a micro system.
  - With a second calibrated sphere setting the threshold: 29.4 µm and −30.5 µm, and 3.0 µm and 2.2 µm.
- A Japanese national-institute article used a silicon nitride [reference sphere](../../glossary/r.md#reference-sphere) for its probing test [Fujimoto et al. 2016](../../sources/x/xct-accuracy-evaluation-standardization_fujimoto_2016.md).
- PTB slides show an 8 mm ruby sphere whose pole region carried an artefact over about 0.6 % of the hemisphere [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md).
  - The 95 % dispersion measure excludes such a region.
- In the ISO draft the probing sphere sits beside an [obstructive body](../../glossary/o.md#obstructive-body) that lengthens the path through material [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).

## Ball bars

- A Turin thesis built a low-cost [carbon-fibre](../../glossary/f.md#fibre-reinforced-polymer) ball bar with two alumina spheres, centre distance 35.040 ± 0.002 mm, calibrated optically [Vigorelli 2023](../../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md).
- A radiology group used a bought two-sphere bar: 2 mm ruby spheres on a carbon-fibre rod [Scherberich et al. 2025](../../sources/t/two-ball-phantom-ct-measurement-accuracy_scherberich_2025.md).
  - Certified centre distance 19.89221 mm, [uncertainty](../../glossary/u.md#uncertainty) 0.0008 mm at 20 °C, from an accredited laboratory.
  - The bar was held with parafilm and polystyrene foam; one micro-CT read lengths up to about 2 % short.
- A Czech thesis calibrated three carbon-fibre ball bars of 100, 40 and 4 mm nominal length on a CMM, with U = 1–2 µm (k = 2) [Budiš 2013](../../sources/x/xray-microtomography-metrology-comparison_budis_2013.md).
  - Their certificates state a zero expansion coefficient, which the author treats as expansion neglected.
- A short carbon-fibre ball bar with a thermistor served as a thermally inert length when testing heating of a scanner [Katić et al. 2020](../../sources/t/temperature-induced-errors-xct_katic_2020.md).
- A ball bar of about 85.5 mm was scanned beside a hole plate to give scale [Corcoran et al. 2016](../../sources/x/xct-performance-observations-holeplate_corcoran_2016.md).

## Ball plates

- The DTU "CT ball plate" holds 5 × 5 ruby spheres of Ø5 mm, glued with two-component epoxy on a carbon-fibre plate [Müller et al. 2012](../../sources/c/ct-ball-plate-reference-object_muller_2012.md).
  - It follows PTB's [calotte plate](../../glossary/c.md#calotte-plate), with spheres instead of calottes to reduce manufacturing inaccuracy.
  - Calibration U (k = 2): diameter 0.9 µm, X 2.2 µm, Y 1.7 µm, Z 4.0 µm.
  - Scanned at four positions, it showed larger length errors near the detector border than in the centre.
- A copy built in Turin uses 5 × 5 alumina spheres of 5 mm at 10 mm pitch in concave seats on carbon fibre [Vigorelli 2023](../../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md).
  - A copper wire marks sphere A; its 300 centre distances give a scale correction factor.
- In a Padova test the DTU ball plate's sphere-distance errors stayed within the maker's limit for the system [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md).
- A review describes plates of 25 ruby spheres used to rescale the voxel by regression of distance error on length [Ferrucci et al. 2015](../../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md).
- A Chinese "step ball plate" had its sphere layout optimised by simulation and response surfaces [Tan et al. 2025](../../sources/s/step-ball-plate-xray-3d-measuring-machine_tan_2025.md).
  - Calibrated on a micro/nano CMM, its uncertainty is better than 1.5 µm at 100 mm; only the abstract was read.
- Large steel ball plates for CMMs are on [Key comparisons of plate and step-gauge artefacts](artefact-key-comparisons.md).

## Sphere forests and multi-sphere standards

- A Japanese 27-sphere forest has 5 mm ruby spheres on ceramic shanks on an [invar](../../glossary/i.md#invar) base [Fujimoto et al. 2015](../../sources/d/dimensional-xct-development_fujimoto_2015.md).
  - Four levels 10 mm apart hold 1, 4, 8 and 14 spheres on pitch circles of 40, 75 and 113 mm; an acrylic cover protects them.
  - Repeated measurements agreed within 2 µm over two months.
- A NIST object holds 18 alumina spheres on an aluminium support, 8 of them on a 50 mm circle, with planes 50 mm apart [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md).
- A standard used to test four systems has 22 ruby spheres on ceramic rods of four lengths on an aluminium base [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
  - It was made with 2 mm and with 15 mm spheres to fill a small and a 200 mm volume without repositioning.
- An Italian 13-sphere object has four lines of four spheres sharing one origin sphere [Moroni & Petrò 2018](../../sources/p/performance-verification-3d-xct-discussion_moroni_2018.md).
- A Polish group used in-house 13- and 16-sphere gauges with 78 and 120 reference distances [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md).
- A low-expansion ceramic object of φ104 mm × 45 mm with 25 spheres of 5 mm serves an [interim check](../../glossary/i.md#interim-check) [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md).
  - Its stated expansion coefficient is 0.0e-6 /K ± 0.5e-8 /K.
- A Croatian thesis proposes 13 spheres on carbon-fibre rods along three axes [Horvatić Novak 2018](../../sources/c/ct-traceability-dimensional-metrology-thesis_horvaticnovak_2018.md):
  - a zirconia centre sphere, a ring of ruby spheres and an outer ring of aluminium spheres;
  - diameters scale 1 : 1.5 : 2 for aluminium, ruby and zirconia, and the aluminium and ruby spheres carry bores.
  - It is a design proposal.
- A European project built ceramic, aluminium and glass-ceramic multi-sphere standards for geometry; see [Objects for geometry and voxel-size calibration](geometry-calibration-objects.md) [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md).

## What the layout must cover

- Earlier NIST simulations recommend eight spheres at 0°, 90°, 180° and 270°, far from the axis, at the lowest and highest positions [Muralikrishnan et al. 2019a](../../sources/x/xct-performance-detector-geometry-errors_muralikrishnan_2019.md).
  - Their face and body diagonals are sensitive to detector errors; a companion study did the same for rotation-stage errors [Muralikrishnan et al. 2019b](../../sources/x/xct-performance-rotation-stage-errors_muralikrishnan_2019.md).
- In a NIST simulation, an object filling the volume reached a sensitivity ratio of at least 0.9 to all 55 geometry errors [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md).
  - A centred object scaled to 66 % detected about one tenth of them at full sensitivity.
  - Form tests caught more errors than distance tests but are limited where the mounting hides the sphere.
  - Spheres far from the axis in top and bottom planes, and lines rotated about the axis, add sensitivity.
- A follow-up found the most sensitive positions at low magnification and asked that both distances, not magnification alone, be stated [Jaganmohan et al. 2021](../../sources/x/xct-performance-magnifications_jaganmohan_2021.md).
- On the Japanese forest the scale changed with height; correcting it reduced the deviation range from about 10 µm to below 5 µm [Fujimoto et al. 2015](../../sources/d/dimensional-xct-development_fujimoto_2015.md).
- With CT, adding spheres does not lengthen the scan, so redundant features cost nothing [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md).
- Design choices across families are compared on [Design criteria and the choice of artefact](artefact-design-and-choice.md).

## Tetrahedra and small sphere groups

- The CT tetrahedron of four ruby spheres on a carbon-fibre frame circulated in the first international CT comparison [Carmignato et al. 2011](../../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md).
- A review lists a touching-sphere tetrahedron and a carbon-fibre tetrahedron [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md).
- A European project used sphere tetrahedra of ruby, silicon nitride and steel [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md).
- An early micro-CT comparison used a tetrahedral group of 0.5 mm spheres [Sun et al. 2012](../../sources/o/overview-industrial-xct-npl-eng32_sun_2012.md).

## Gaps and open questions

- The primary papers on the tetrahedron and on an early ball bar were behind walls.
- Nothing in the record covers sphere form calibration, homogeneity or density of ruby, alumina, silicon nitride or zirconia spheres, or sphere grades.
- Whether ceramic stems or carbon-fibre rods keep a sphere forest more stable is stated, not measured; see [Materials and stability of reference objects](artefact-materials-and-stability.md).

## See also

- [How the CT acceptance test designs differ](../ct-standards-and-verification/ct-acceptance-test-designs-compared.md) — how the tests that use these objects differ.
- [Test positions and sensitivity to geometry errors](../ct-standards-and-verification/ct-test-positions-and-geometry-errors.md) — which positions and lengths reveal which geometry errors.
- [stage G (scale correction)](../../stages/G-scale-correction.md) — scale correction from sphere distances.
- [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md) — the other main family of length artefacts.

## Sources

- [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md) — Coordinate metrology using computed tomography systems — an overview of PTB's activities with a focus to standardization
- [Budiš 2013](../../sources/x/xray-microtomography-metrology-comparison_budis_2013.md) — Srovnání možností uplatnění rentgenové mikrotomografie v metrologii s konvenčními přístupy [Comparison of X-ray microtomography possibilities of application in metrology …
- [Carmignato et al. 2011](../../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md) — First international intercomparison of computed tomography systems for dimensional metrology
- [Corcoran et al. 2016](../../sources/x/xct-performance-observations-holeplate_corcoran_2016.md) — Observations on the performance of X-ray computed tomography for dimensional metrology
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Ferrucci et al. 2015](../../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md) — Towards geometrical calibration of x-ray computed tomography systems — a review
- [Fujimoto et al. 2015](../../sources/d/dimensional-xct-development_fujimoto_2015.md) — Development of dimensional X-ray computed tomography
- [Fujimoto et al. 2016](../../sources/x/xct-accuracy-evaluation-standardization_fujimoto_2016.md) — X線CT装置の精度評価法標準化と高度化 [Development of X-ray CT system for dimensional metrology and standardization of accuracy evaluation method]
- [Horvatić Novak 2018](../../sources/c/ct-traceability-dimensional-metrology-thesis_horvaticnovak_2018.md) — Uspostavljanje sljedivosti kod računalne tomografije u dimenzionalnom mjeriteljstvu [Establishing traceability of computed tomography in dimensional metrology]
- [Jaganmohan et al. 2021](../../sources/x/xct-performance-magnifications_jaganmohan_2021.md) — X-ray computed tomography instrument performance evaluation, Part III: Sensitivity to detector geometry and rotation stage errors at different magnifications
- [Katić et al. 2020](../../sources/t/temperature-induced-errors-xct_katic_2020.md) — Investigation of temperature-induced errors in XCT metrology
- [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md) — Wzorce do badania dokładności przemysłowych tomografów komputerowych i przykłady ich zastosowania [Gauges for accuracy tests of industrial CT scanners and examples of …
- [Moroni & Petrò 2018](../../sources/p/performance-verification-3d-xct-discussion_moroni_2018.md) — A discussion on performance verification of 3D X-ray computed tomography systems
- [Muralikrishnan et al. 2019a](../../sources/x/xct-performance-detector-geometry-errors_muralikrishnan_2019.md) — X-ray computed tomography instrument performance evaluation, Part I: Sensitivity to detector geometry errors
- [Muralikrishnan et al. 2019b](../../sources/x/xct-performance-rotation-stage-errors_muralikrishnan_2019.md) — X-ray computed tomography instrument performance evaluation, Part II: Sensitivity to rotation stage errors
- [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md) — ASME B89.4.23 performance evaluation tests and geometry errors in X-ray computed tomography systems
- [Müller et al. 2012](../../sources/c/ct-ball-plate-reference-object_muller_2012.md) — New reference object for metrological performance testing of industrial CT systems
- [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md) — 17IND08 AdvanCT — Advanced Computed Tomography for dimensional and surface measurements in industry
- [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md) — Simple interim check of measuring performance for X-ray computed tomography used as coordinate measuring system
- [Scherberich et al. 2025](../../sources/t/two-ball-phantom-ct-measurement-accuracy_scherberich_2025.md) — Measurement accuracy of CT systems: The importance of calibration phantoms
- [Sun et al. 2012](../../sources/o/overview-industrial-xct-npl-eng32_sun_2012.md) — An overview of industrial X-ray computed tomography
- [Tan et al. 2025](../../sources/s/step-ball-plate-xray-3d-measuring-machine_tan_2025.md) — X射线三维尺寸测量机台阶球板标准器的研制及应用 [Development and application of a step ball-plate standard for X-ray three-dimensional size measuring machines]
- [Vigorelli 2023](../../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md) — Dimensional measurements with X-ray computed tomography and application to cultural heritage
- [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md) — X-ray computed tomography for coordinate metrology and industrial applications
- [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md) — Performance testing of dimensional X-ray computed tomography systems

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 "Multi-sphere standards" and language-sweep additions; L2 "Artefact families by purpose"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-09 (multi-sphere cluster); § 4 track T01

<!-- referenced-by:start -->
## Referenced by

- [Acceptance and reverification test documents for CT](../ct-standards-and-verification/ct-acceptance-test-documents.md)
- [Families of reference objects](reference-object-families.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: T](../../glossary/t.md)
- [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md)
- [How the CT acceptance test designs differ](../ct-standards-and-verification/ct-acceptance-test-designs-compared.md)
- [Objects for geometry and voxel-size calibration](geometry-calibration-objects.md)
- [Penetration limits and voltage selection](../xray-physics-and-material-limits/penetration-limits-and-voltage-selection.md)
- [Reference objects and calibration artefacts](README.md)
- [Scale correction (stage G)](../../stages/G-scale-correction.md)
- [Test positions and sensitivity to geometry errors](../ct-standards-and-verification/ct-test-positions-and-geometry-errors.md)
- [Uncertainty of a registration](../../stages/registration-uncertainty.md)
<!-- referenced-by:end -->
