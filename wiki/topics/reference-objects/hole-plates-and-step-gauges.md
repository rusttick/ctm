[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Hole plates, calotte standards and step gauges

# Hole plates, calotte standards and step gauges

Hole plates, calotte plates and cubes, and step gauges carry calibrated features cut into solid material rather than spheres on stems.
Because X-rays must pass through the body of the artefact, they test length measurement together with the influence of the material, which sphere arrangements largely avoid.

## In brief

- A [hole plate](../../glossary/h.md#hole-plate) is a plate with drilled holes whose centres, diameters and form are calibrated; lengths are taken between hole centres or between opposite hole walls.
- Lengths between centres hardly changed with magnification; lengths between walls, diameters and [roundness](../../glossary/r.md#roundness) got worse as magnification fell.
- PTB scaled hole-plate size and hole diameter to [tube voltage](../../glossary/t.md#tube-voltage) and material, from 18 mm aluminium plates at 90 kV to 77 mm at 600 kV.
- [Calotte plates](../../glossary/c.md#calotte-plate) and [calotte cubes](../../glossary/c.md#calotte-cube) carry spherical dimples on flat faces; they served in comparisons and as 3D references.
- [Step gauges](../../glossary/s.md#step-gauge) have parallel faces at stepped distances; for CT, miniature polymer versions with grooves were made.
- Whether hole plates reveal [material influence](../../glossary/m.md#material-influence) depended on the set-up; see [Artefacts for material influence and multi-material parts](material-influence-artefacts.md).

## Hole plates

### Designs

- PTB used an aluminium plate of 48 × 48 × 8 mm and a steel plate of 6 × 6 × 1 mm, each with 28 drilled holes [Villarraga-Gómez & Smith 2017](../../sources/m/magnification-dependent-mpe-ct_villarragagomez_2017.md).
  - Each gives 165 characteristics: 62 lengths between centres, 47 lengths between walls, 28 diameters and 28 roundness values.
  - Features are taken at the mid-plane, where each hole cuts a reference circle; tactile reference values had about 1 µm [uncertainty](../../glossary/u.md#uncertainty).
- PTB slides show a hole plate with four primitive directions and a newer asymmetric design of 28 holes that measures 7 lengths in one set-up [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md).
- A Padova review names a symmetric 7 × 7 design and an asymmetric seven-direction design [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- NPL made an aluminium plate of 48 × 48 × 8 mm with holes of 2 mm nominal radius after the PTB design [Corcoran et al. 2016](../../sources/x/xct-performance-observations-holeplate_corcoran_2016.md).
  - It was calibrated on a tactile CMM with an MPE of (1.2 + L/400) µm and scanned in a carbon-fibre frame on a plastic disk.
- A Nanjing group made simplified hole plates of the same titanium alloy as the lattice parts they measure [Su et al. 2019](../../sources/l/lattice-dimension-traceable-holeplate_su_2019.md).
  - Each plate has 10 holes in 7 directions; three plates stand in an equilateral triangle to cover the rotating volume.
  - CMM uncertainty (0.6 + L/850) µm; the CT limit found was ±(50 + L/400) µm at 450 kV and 200 µm voxels.
- A Japanese test series used an aluminium plate with cylindrical holes for a combined length and material test [Fujimoto et al. 2016](../../sources/x/xct-accuracy-evaluation-standardization_fujimoto_2016.md).

### Sizing to voltage and material

PTB slides give hole-plate sizes for aluminium at low magnification [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md):

| tube voltage | plate | hole diameter |
|---|---|---|
| 90 kV | 18 × 3 mm | 1.5 mm |
| 130 kV | 30 × 5 mm | 2.5 mm |
| 225 kV | 48 × 8 mm | 4 mm |
| 450 kV | 66 × 11 mm | 5.5 mm |
| 600 kV | 77 × 13 mm | 6 mm |

- For steel at 225 kV the plate shrinks to 6 × 1 mm with 0.5 mm holes; zirconia and tungsten carbide are listed for 450–600 kV.
- The same slides ask that residual [scale error](../../glossary/s.md#scale-error) and axis tilt be corrected before a hole-plate test, and scale drift checked after.
- One hole-plate scan at 190 kV and 50 µm voxels gave a 95 % form dispersion of 3.1 µm per cylinder (as stated).

### What hole plates showed

- Between-centre lengths were nearly independent of magnification: mean deviations 0.7 µm (steel) and 1.2 µm (aluminium) over 434 results each [Villarraga-Gómez & Smith 2017](../../sources/m/magnification-dependent-mpe-ct_villarragagomez_2017.md).
  - Diameter, roundness and between-wall deviations and their spread grew as magnification fell.
  - Substitution uncertainties of 3–5 µm were stated for between-centre lengths.
- The NPL plate showed between-wall spreads about ten times the between-centre spreads; scale was correctable, radius variation was not [Corcoran et al. 2016](../../sources/x/xct-performance-observations-holeplate_corcoran_2016.md).
- A PTB hole plate measured beside an additively made artefact showed between-centre deviations up to 5 µm, mainly CT scale error [Krasniqi et al. 2025](../../sources/a/am-alsi10mg-test-artifact-ct-cmm_krasniqi_2025.md).
- PTB slides judge between-wall error statements still necessary in CT length tests [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md).
- Pose and material effects on hole plates are on [Artefacts for material influence and multi-material parts](material-influence-artefacts.md).

## Calotte plates and cubes

- PTB's calotte plate is of Zerodur, a [glass ceramic](../../glossary/g.md#glass-ceramic); its calotte cube is of titanium [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- The calotte cube in the first CT comparison had 75 calottes on three faces of a hollow titanium cube [Carmignato et al. 2011](../../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md).
- A (10 mm)³ titanium calotte cube is among PTB's objects [Bartscher et al. 2011](../../sources/c/cast-freeform-reference-standard_bartscher_2011.md).
- The calotte cube served as a 3D reference when validating a radiographic scale method [Neuschaefer-Rube et al. 2022](../../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md).
- PTB groups calotte standards with hole plates as artefacts with material influence [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md).
- Closed calottes inside a body serve as artificial pores; see [Defect, porosity and fibre reference objects](defect-and-porosity-artefacts.md).

## Step gauges

- A step gauge has measurement faces at stepped distances from a datum face; positions can be taken from one side or from both [Coveney 2020](../../sources/e/euramet-l-k5-2016-step-gauge-comparison_coveney_2020.md).
  - Large ceramic and steel gauges for CMMs, and their behaviour in transport, are on [Key comparisons of plate and step-gauge artefacts](artefact-key-comparisons.md).
- DTU replaced a miniature step gauge of dental composite, found not hard or stable enough, with milled PEEK and PPS gauges [Angel et al. 2015](../../sources/p/polymer-step-gauge-stability_angel_2015.md).
  - Five of each were made, with 10 groove distances measured from one side and from both.
  - Short and long edges mark the orientation; groove faces have Ra 0.8–1.0 µm, and [roughness](../../glossary/r.md#roughness) affects the CT threshold.
  - Their stability over one year is on [Materials and stability of reference objects](artefact-materials-and-stability.md).
- Reviews name a cactus step gauge of aluminium with internal grooves, a replica step gauge and a miniature step gauge; their primary papers were not read [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- A [gauge block](../../glossary/g.md#gauge-block) is limited to about 30 mm in CT because the beam crosses the whole block [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md).

## Gaps and open questions

- The 2014 PTB hole-plate protocol and the cactus step-gauge paper were closed to the research.
- The asymmetric PTB design is known from slides, with numbers shown only in graphs.
- No calibrated hole plate for steel or nickel parts at MeV energies was found; see [Reference objects for high-energy CT and dense parts](high-energy-and-dense-part-artefacts.md).

## See also

- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](sphere-based-length-standards.md) — the sphere family of length artefacts.
- [Artefacts for material influence and multi-material parts](material-influence-artefacts.md) — hole plates as material-influence gauges.
- [How the CT acceptance test designs differ](../ct-standards-and-verification/ct-acceptance-test-designs-compared.md) — between-centre and between-wall lengths in the tests.
- [How reference objects are calibrated](calibrating-reference-objects.md) — tactile and optical calibration of holes and faces.

## Sources

- [Angel et al. 2015](../../sources/p/polymer-step-gauge-stability_angel_2015.md) — Medium term stability investigation of polymer step gauges for CT scanner verification
- [Bartscher et al. 2011](../../sources/c/cast-freeform-reference-standard_bartscher_2011.md) — Application of an industrial CT reference standard for cast freeform shaped workpieces
- [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md) — Coordinate metrology using computed tomography systems — an overview of PTB's activities with a focus to standardization
- [Carmignato et al. 2011](../../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md) — First international intercomparison of computed tomography systems for dimensional metrology
- [Corcoran et al. 2016](../../sources/x/xct-performance-observations-holeplate_corcoran_2016.md) — Observations on the performance of X-ray computed tomography for dimensional metrology
- [Coveney 2020](../../sources/e/euramet-l-k5-2016-step-gauge-comparison_coveney_2020.md) — EURAMET Key Comparison EURAMET.L-K5.2016: Calibration of 1-D CMM artefacts — step gauges (EURAMET project 1365)
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Fujimoto et al. 2016](../../sources/x/xct-accuracy-evaluation-standardization_fujimoto_2016.md) — X線CT装置の精度評価法標準化と高度化 [Development of X-ray CT system for dimensional metrology and standardization of accuracy evaluation method]
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md) — Wzorce do badania dokładności przemysłowych tomografów komputerowych i przykłady ich zastosowania [Gauges for accuracy tests of industrial CT scanners and examples of …
- [Krasniqi et al. 2025](../../sources/a/am-alsi10mg-test-artifact-ct-cmm_krasniqi_2025.md) — Evaluation of CT and CMM measurement uncertainty for an additively manufactured AlSi10Mg test artifact
- [Neuschaefer-Rube et al. 2022](../../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md) — Validation of a fast and traceable radiographic scale calibration of dimensional computed tomography
- [Su et al. 2019](../../sources/l/lattice-dimension-traceable-holeplate_su_2019.md) — 基于轮廓特征的点阵尺寸可溯源测量 [Traceable dimensional measurement of lattice structures based on contour features]
- [Villarraga-Gómez & Smith 2017](../../sources/m/magnification-dependent-mpe-ct_villarragagomez_2017.md) — Magnification dependent MPE-equation for dimensional X-ray CT metrology

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 "Hole plates, step gauges, plane-parallel artefacts", "Hole plates in practice", language-sweep scale additions; L2 "Artefact families by purpose"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-09 (hole plates, step gauges cluster)

<!-- referenced-by:start -->
## Referenced by

- [Artefacts for material influence and multi-material parts](material-influence-artefacts.md)
- [Design criteria and the choice of artefact](artefact-design-and-choice.md)
- [Families of reference objects](reference-object-families.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: H](../../glossary/h.md)
- [Glossary: S](../../glossary/s.md)
- [Good-practice certificates and the refType vocabulary](../digital-quality-infrastructure/good-practice-certificates-and-reftypes.md)
- [Key comparisons of plate and step-gauge artefacts](artefact-key-comparisons.md)
- [Reference objects and calibration artefacts](README.md)
- [Reference objects for high-energy CT and dense parts](high-energy-and-dense-part-artefacts.md)
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](sphere-based-length-standards.md)
- [Workpiece-like reference objects and master samples](workpiece-like-reference-objects.md)
<!-- referenced-by:end -->
