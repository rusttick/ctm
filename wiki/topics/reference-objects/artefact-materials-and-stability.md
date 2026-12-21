[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Materials and stability of reference objects

# Materials and stability of reference objects

A [reference object](../../glossary/r.md#reference-object) must keep its calibrated dimensions between calibrations, show up well in CT, and be X-rayed through without trouble, and these needs pull the choice of material in different directions.
This page gathers the material properties the sources state and the evidence they give on thermal, moisture and long-term stability, joints and handling.

## In brief

- Selection factors named: intended use, thermal and long-term stability, attenuation, machinability, cost, homogeneity and joining.
- Ruby or ceramic spheres on [carbon-fibre](../../glossary/f.md#fibre-reinforced-polymer) frames recur; [invar](../../glossary/i.md#invar), [glass ceramics](../../glossary/g.md#glass-ceramic) and low-expansion ceramics serve where expansion must be near zero.
- Glass ceramics shrank by about 0.16–0.23 ppm a year over two years; synthetic quartz stayed within a few nanometres.
- Polymer [step gauges](../../glossary/s.md#step-gauge) held within 3–4 µm over a year; an ABS part grew about 15 µm between 50 and 90 % relative humidity.
- Adhesives can expand by more than 100e-6 /K; screws can bend parts and cause [metal artefacts](../../glossary/m.md#metal-artefact).
- Long-term data on carbon-fibre frames and adhesives were not found; the CT-side time series are of instrument drift.

## Choosing a material

- A Padova good-practice guide lists the selection factors above and draws material charts limited to expansion below 30e-6 /K and density below 5000 kg/m³ [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
  - Carbon-fibre frames with ruby spheres recur for stability, stiffness, cost, commercial sphere grades and contrast.
  - Aluminium is favoured for machining; polymers absorb water and are noted as not stable in the long term.
  - It tabulates [attenuation coefficients](../../glossary/a.md#attenuation-coefficient) at 20–200 kV for the usual materials, cited from NIST data.
- A Croatian thesis asks for a material penetrable at the available power, stable in time, and fixtures that do not disturb the grey-value histogram [Horvatić Novak 2018](../../sources/c/ct-traceability-dimensional-metrology-thesis_horvaticnovak_2018.md).
- A ceramic-stem [sphere forest](../../glossary/s.md#sphere-forest) was proposed instead of carbon fibre for stability in CMM calibration, as cited in a NIST paper [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md).
- Same-material artefacts in titanium and AlSi10Mg match the part instead [Su et al. 2019](../../sources/l/lattice-dimension-traceable-holeplate_su_2019.md) [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md).

## Properties as stated

[Expansion coefficients](../../glossary/c.md#coefficient-of-thermal-expansion) given by the Padova guide [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md):

| material | expansion, 1e-6 /K |
|---|---|
| carbon fibre | 0.2 |
| Zerodur | 0.1 |
| SiC (Cesic) | 2.09 |
| borosilicate glass | 3–5 |
| ruby | 5.4 |
| ceramic spheres | about 8 |
| titanium | 8.5–9 |
| steel | 10–17 |
| aluminium | 21–24 |

- The Croatian thesis gives, from an online database [Horvatić Novak 2018](../../sources/c/ct-traceability-dimensional-metrology-thesis_horvaticnovak_2018.md):
  - aluminium alloy 2.70–2.84 g/cm³, 21.8–26.1e-6 /K; ruby 3.92–4.00 g/cm³, 8.7–9.1e-6 /K;
  - zirconia 6.00–6.13 g/cm³, 9.8–10.2e-6 /K; carbon-fibre composite 1.55–1.58 g/cm³, −0.4 to 0.2e-6 /K.
- PEEK: 1.31 g/cm³, 50e-6 /K; glass-filled PPS: 1.65 g/cm³, 30e-6 /K [Angel et al. 2015](../../sources/p/polymer-step-gauge-stability_angel_2015.md).
- POM 1.4, aluminium 2.7, brass 8.5 g/cm³ [Uhlmann et al. 2015](../../sources/i/internal-features-multimaterial-step-cylinder_uhlmann_2015.md).
- Invar foils measured below 1e-6 /K [Neuschaefer-Rube et al. 2022](../../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md); an Invar fixture 1.5e-6 /K [Gonzalez-Madruga et al. 2016](../../sources/h/humidity-length-polymer-parts_gonzalezmadruga_2016.md).
- A low-expansion ceramic sphere object: 0.0e-6 /K ± 0.5e-8 /K, as stated [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md).
- AlSi10Mg: about 23.8–23.9 µm/(m·°C), as used [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md).
- Artefacts of [key comparisons](../../glossary/k.md#key-comparison): steel [ball plate](../../glossary/b.md#ball-plate) (11.5 ± 1.0)e-6 /K, glass-ceramic [hole plate](../../glossary/h.md#hole-plate) (0 ± 0.5)e-6 /K [Takatsuji 2012](../../sources/a/apmp-l-k6-ball-hole-plate-comparison_takatsuji_2012.md).

## Frames, stems and joints

- Adhesives can exceed 100e-6 /K and should be kept thin; screws can bend parts, relax and cause metal artefacts [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- Joints in use: two-component epoxy for ruby spheres on carbon fibre [Müller et al. 2012](../../sources/c/ct-ball-plate-reference-object_muller_2012.md); spheres glued in concave seats [Vigorelli 2023](../../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md).
- PEEK screws hold the aluminium and titanium halves of a cube [Reiter et al. 2019](../../sources/b/beam-hardening-multi-material-reference_reiter_2018.md).
- Silicon chips are joined by [direct bonding](../../glossary/d.md#direct-bonding), with no adhesive [Kim et al. 2025b](../../sources/x/xct-flaw-phantom-photolithography_kim_2025.md).
- Hole foils sit in a holder of polycarbonate, PET and PEEK that lets them expand freely [Neuschaefer-Rube et al. 2022](../../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md).
- Ruby probes stick to aluminium during tactile calibration; a diamond probe was used instead [Reiter et al. 2019](../../sources/b/beam-hardening-multi-material-reference_reiter_2018.md).

## Long-term stability

- Six 300 mm [line scales](../../glossary/l.md#line-scale) were measured interferometrically for two years [Takahashi 2011](../../sources/l/long-term-stability-glass-ceramic-scales_takahashi_2011.md):
  - Zerodur −0.22 and −0.23 ppm/yr, Clearceram −0.16 and −0.16 ppm/yr, under a linear model of [secular change](../../glossary/s.md#secular-change);
  - synthetic quartz, the stability reference, stayed within 4.3 nm and 5.4 nm (2σ).
  - Earlier work reports non-linear behaviour over longer periods.
- PPS step gauges changed by less than 3 µm (U below 5 µm), PEEK by 4 µm (7 µm) over about one year [Angel et al. 2015](../../sources/p/polymer-step-gauge-stability_angel_2015.md).
  - The glass fibre in PPS was credited; humidity was not reported as controlled.
- Polymer precision spheres on a printed resin base changed in diameter by 1.64 µm (PTFE), 4.84 µm (POM), 2.35 µm (PP) and 9.79 µm (nylon) [Gallardo et al. 2022](../../sources/p/polymer-spheres-dimensional-stability-ct-standard_gallardo_2022.md).
  - Sphere distances changed by 13.8 µm (CT) and 19.5 µm (CMM); the base grew uniformly; the time span was not given.
- A 27-sphere forest on Invar repeated within 2 µm over two months [Fujimoto et al. 2015](../../sources/d/dimensional-xct-development_fujimoto_2015.md).
- [Step cylinders](../../glossary/s.md#step-cylinder) of a European project cracked over time [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md).
- Carbon-fibre [ball bars](../../glossary/b.md#ball-bar) are treated as length-stable; one set of certificates states zero expansion [Katić et al. 2020](../../sources/t/temperature-induced-errors-xct_katic_2020.md) [Budiš 2013](../../sources/x/xray-microtomography-metrology-comparison_budis_2013.md).
- Drift series in the CT sources are of the instrument, not the artefact [Vigorelli 2023](../../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md) [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md).

## Moisture

- Eight ABS parts of 31.8 mm were held at 20 ± 0.2 °C and five humidity levels for 24 h each [Gonzalez-Madruga et al. 2016](../../sources/h/humidity-length-polymer-parts_gonzalezmadruga_2016.md).
  - Length changed on average by about 15 µm over 50–90 %RH, at most 550 ppm for one part.
  - The [coefficient of moisture expansion](../../glossary/c.md#coefficient-of-moisture-expansion) was 69 ± 4 µm per mg of water uptake, for those conditions.

## Handling and packaging

- The guide recommends designing for transport, with sealed boxes and foam cases [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- A sphere forest carries a protective acrylic cover [Fujimoto et al. 2015](../../sources/d/dimensional-xct-development_fujimoto_2015.md).
- CT comparison items travelled in thin plastic boxes that also prevented measurement with other sensors [Carmignato et al. 2011](../../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md).
- One test soaked objects at least 24 h in rooms at 20 °C ± 1 °C [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md).
- Transport evidence from key comparisons is on [Key comparisons of plate and step-gauge artefacts](artefact-key-comparisons.md).

## Gaps and open questions

- Stability data for carbon-fibre frames and adhesives, and for materials other than glass ceramics and two polymers, are missing.
- Longer-term and humidity-controlled data for low-cost polymer artefacts are missing.
- The two thesis tables disagree on ruby: 5.4e-6 /K against 8.7–9.1e-6 /K, both as stated.

## See also

- [Design criteria and the choice of artefact](artefact-design-and-choice.md) — design rules that follow from these properties.
- [X-ray attenuation and interaction data](../xray-physics-and-material-limits/xray-attenuation-and-interactions.md) — attenuation of the materials.
- [coefficient of thermal expansion](../../glossary/c.md#coefficient-of-thermal-expansion) — the property in the glossary.
- [How reference objects are calibrated](calibrating-reference-objects.md) — recalibration as the check on stability.

## Sources

- [Angel et al. 2015](../../sources/p/polymer-step-gauge-stability_angel_2015.md) — Medium term stability investigation of polymer step gauges for CT scanner verification
- [Budiš 2013](../../sources/x/xray-microtomography-metrology-comparison_budis_2013.md) — Srovnání možností uplatnění rentgenové mikrotomografie v metrologii s konvenčními přístupy [Comparison of X-ray microtomography possibilities of application in metrology …
- [Carmignato et al. 2011](../../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md) — First international intercomparison of computed tomography systems for dimensional metrology
- [Fujimoto et al. 2015](../../sources/d/dimensional-xct-development_fujimoto_2015.md) — Development of dimensional X-ray computed tomography
- [Gallardo et al. 2022](../../sources/p/polymer-spheres-dimensional-stability-ct-standard_gallardo_2022.md) — Evaluación de la estabilidad dimensional de esferas calibradas poliméricas para su aplicación en un patrón de referencia para tomografía computarizada (CT) [Evaluation …
- [Gonzalez-Madruga et al. 2016](../../sources/h/humidity-length-polymer-parts_gonzalezmadruga_2016.md) — The influence of humidity on accuracy length measurement on polymer parts
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md) — Metrological evaluation and classification of porosity in metal additive manufacturing using X-ray computed tomography
- [Horvatić Novak 2018](../../sources/c/ct-traceability-dimensional-metrology-thesis_horvaticnovak_2018.md) — Uspostavljanje sljedivosti kod računalne tomografije u dimenzionalnom mjeriteljstvu [Establishing traceability of computed tomography in dimensional metrology]
- [Katić et al. 2020](../../sources/t/temperature-induced-errors-xct_katic_2020.md) — Investigation of temperature-induced errors in XCT metrology
- [Kim et al. 2025b](../../sources/x/xct-flaw-phantom-photolithography_kim_2025.md) — X-ray computed tomography flaw phantom development: stepper photolithography and deep reactive ion etching — fabrication and reference measurements
- [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md) — ASME B89.4.23 performance evaluation tests and geometry errors in X-ray computed tomography systems
- [Müller et al. 2012](../../sources/c/ct-ball-plate-reference-object_muller_2012.md) — New reference object for metrological performance testing of industrial CT systems
- [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md) — 17IND08 AdvanCT — Advanced Computed Tomography for dimensional and surface measurements in industry
- [Neuschaefer-Rube et al. 2022](../../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md) — Validation of a fast and traceable radiographic scale calibration of dimensional computed tomography
- [Reiter et al. 2019](../../sources/b/beam-hardening-multi-material-reference_reiter_2018.md) — Case study of empirical beam hardening correction methods for dimensional X-ray computed tomography using a dedicated multi-material reference standard
- [Sato et al. 2015](../../sources/i/interim-check-xct-performance_sato_2015.md) — Simple interim check of measuring performance for X-ray computed tomography used as coordinate measuring system
- [Su et al. 2019](../../sources/l/lattice-dimension-traceable-holeplate_su_2019.md) — 基于轮廓特征的点阵尺寸可溯源测量 [Traceable dimensional measurement of lattice structures based on contour features]
- [Takahashi 2011](../../sources/l/long-term-stability-glass-ceramic-scales_takahashi_2011.md) — Measurement of long-term dimensional stability of glass ceramics using a high-precision line scale calibration system
- [Takatsuji 2012](../../sources/a/apmp-l-k6-ball-hole-plate-comparison_takatsuji_2012.md) — APMP Regional Key Comparison APMP.L-K6.2007: Calibration of ball plate and hole plate
- [Uhlmann et al. 2015](../../sources/i/internal-features-multimaterial-step-cylinder_uhlmann_2015.md) — Einflüsse bei der messtechnischen Erfassung innenliegender Merkmale mittels Computertomographie [Influences on the measurement of internal features by computed …
- [Vigorelli 2023](../../sources/x/xct-dimensional-cultural-heritage_vigorelli_2023.md) — Dimensional measurements with X-ray computed tomography and application to cultural heritage
- [Zwanenburg et al. 2022](../../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md) — Performance testing of dimensional X-ray computed tomography systems

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 "Materials and stability"; L2 "Materials (as stated in sources)", "Stability and handling evidence"; gaps and open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-09 (stated numbers, gaps); § 5.1 track T01 items attributed to P0-09
- [AREAS.md](../../../AREAS.md) — scope additions for P0-09 (CFRP and adhesive stability)

<!-- referenced-by:start -->
## Referenced by

- [Adhesive bonding and joining of plastics](../defects-by-material-and-process/adhesive-bonding-and-plastics-joining.md)
- [Design criteria and the choice of artefact](artefact-design-and-choice.md)
- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Families of reference objects](reference-object-families.md)
- [Glass, ceramic and coating defects](../defects-by-material-and-process/glass-ceramic-and-coating-defects.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: S](../../glossary/s.md)
- [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md)
- [Key comparisons of plate and step-gauge artefacts](artefact-key-comparisons.md)
- [Known inconsistencies in the research record](../../about/record-inconsistencies.md)
- [Material and defect coverage](../../threads/material-and-defect-coverage.md)
- [Reference objects and calibration artefacts](README.md)
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](sphere-based-length-standards.md)
- [Workpiece-like reference objects and master samples](workpiece-like-reference-objects.md)
<!-- referenced-by:end -->
