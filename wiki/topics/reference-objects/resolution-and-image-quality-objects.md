[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Objects for resolution, image quality and the focal spot

# Objects for resolution, image quality and the focal spot

How fine a structure CT can measure or detect depends on [focal spot](../../glossary/f.md#focal-spot), detector, magnification and processing, and test objects with known fine features are scanned to find out.
This page describes those objects; the methods and figures of merit are on [Measuring resolution and noise](../../stages/resolution-and-noise-measurement.md) and [Image quality and resolution verification](../ct-standards-and-verification/ct-image-quality-verification.md).

## In brief

- [Structural resolution](../../glossary/s.md#structural-resolution) objects test dimensional results on small features: the [hourglass standard](../../glossary/h.md#hourglass-standard), a cylinder with aperiodic surface structures, and a bore-pair specimen.
- Line-pair bodies and cards test [spatial resolution](../../glossary/s.md#spatial-resolution); bars well below 1 mm cannot be made, so they suit large systems.
- Discs with drilled holes test the smallest detail an observer can see.
- Focal-spot objects include pinholes, slits, line patterns, the [siemens star](../../glossary/s.md#siemens-star), circular edges and tungsten edges and spheres.
- A small sphere fixed in the beam tracks focal-spot drift during warm-up.
- Several objects were simulated only, or known only from abstracts.

## Structural resolution objects

### Hourglass

- The hourglass is two equal spheres touching; the blurred neck where they meet measures [resolution](../../glossary/r.md#resolution) [Moroni & Petrò 2018](../../sources/p/performance-verification-3d-xct-discussion_moroni_2018.md).
  - One evaluation takes the neck height h from sphere diameter D and neck diameter d as h = D − √(D² − d²), in nine steps.
  - Hourglasses of Ø5 mm and Ø1 mm spheres were used at 37 µm and 2.1 µm voxels.
- A Padova thesis extends the evaluation to several neck heights and diameters [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md).
  - Its hourglasses are of 8 mm alumina, ruby and borosilicate spheres, calibrated for diameter and form on a CMM with 1.5 µm [uncertainty](../../glossary/u.md#uncertainty).
  - A [median filter](../../glossary/m.md#median-filter) improved [probing errors](../../glossary/p.md#probing-error) on the two spheres while it worsened structural resolution.
- The primary hourglass paper of 2017 was behind a wall.

### Frequency response and other surface objects

- The [aperiodic spatial frequency standard](../../glossary/a.md#aperiodic-spatial-frequency-standard) (ASFS) is a cylinder with small, non-repeating structures on its side [Fleßner et al. 2014b](../../sources/s/structural-resolution-frequency-response_flessner_2014.md).
  - Surface lines are Fourier-analysed against a reference measurement to give how much of each spatial frequency survives.
  - A prototype of laser-cut acrylic glass with millimetre features cost about 0.10 € per piece; finer features were only simulated.
- The same paper names a sharp-edge standard, a multi-wave standard and periodic 3D structures; the research holds no description of them.
- A keynote names a local-curvature object and multi-wave standards, and separates metrological from interface structural resolution [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- PTB's groove-and-flange standard is named in a review [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).

### Interface structural resolution

- An aluminium specimen of 15 mm diameter and 2.5 mm height carries through-bores in pairs whose wall gap equals the bore diameter [Busch & Hausotte 2023](../../sources/i/interface-structural-resolution-simulation_busch_2023.md).
  - Bore sizes follow the [duplex-wire IQI](../../glossary/d.md#duplex-wire-iqi); pairs sit on circles of 6, 9.5 and 13 mm; the study is simulation only.
- A Japanese tutorial shows a comb of metal plates at varied gaps for structural resolution [Matsuzaki 2022](../../sources/x/xct-measurement-performance_matsuzaki_2022.md).

## Spatial resolution objects

- BAM made line-pair cylinders after the draft EN 16016-3, in brass and aluminium [Staude & Goebbels 2011](../../sources/s/spatial-resolution-mtf-line-pairs-ct_staude_2011.md).
  - The draft shows square material–air bars in a 65 mm cylinder, eight sizes from 0.4 to 2.5 mm (1.25 to 0.2 LP/mm).
  - On large systems the line pairs and the edge [MTF](../../glossary/m.md#modulation-transfer-function) agreed; on aluminium micro-CT data they differed after [beam-hardening correction](../../glossary/b.md#beam-hardening-correction).
- A Chinese line-pair gauge is made of metrologically checked feeler-gauge leaves, 1.0–5.0 lp/mm, beside an aluminium disc for the edge method [Guo et al. 2015](../../sources/c/ct-spatial-resolution-two-methods_guo_2015.md).
- A Chinese group designed a line-pair test card and verified a 6 MeV system at 1 LP/mm; only the abstract was read [Xiao et al. 2024](../../sources/c/ct-spatial-resolution-test-card-6mev_xiao_2024.md).
- A Suzhou institute made a lithographic resolution standard with traceably [assigned values](../../glossary/a.md#assigned-value); only the abstract was read [Wang et al. 2024a](../../sources/c/ct-spatial-resolution-standard-traceability_wang_2024.md).
- The [JIMA chart](../../glossary/j.md#jima-chart) has line-pair sets of 0.4–15 µm but is a 2D radiographic test [Zwanenburg et al. 2026](../../sources/x/xct-spatial-resolution-verification-objects_zwanenburg_2026.md).
  - 3D line-pair objects were made as etched intrusions and as printed walls; walls down to 5 µm, 50 µm high, were stable.
- Line-pair tests at MeV energies are on [Reference objects for high-energy CT and dense parts](high-energy-and-dense-part-artefacts.md).

## Detail detectability and contrast

- Aluminium discs of 40 mm with drilled holes of 50–250 µm monitor [detail detectability](../../glossary/d.md#detail-detectability); a round robin used them [Ewert et al. 2023](../../sources/d/detail-detectability-ct-hole-phantoms_ewert_2023.md).
  - Cylinders serve for the MTF; plates with hole groups were planned.
- A European project makes traceable multi-scale gauges with structures of 2–200 µm and outer diameters of 1.44–50 mm [SensMonCT II consortium 2026](../../sources/s/sensmonct2-publishable-summary_euramet_2026.md).
  - Holes from 63 µm are calibrated by tactile CMM; smaller ones by optical, atomic-force or electron microscopy, under evaluation.
- A Japanese contrast object holds cylinders of six materials of 1.00–3.00 g/cm³ in liquids of varied density [Matsuzaki 2022](../../sources/x/xct-measurement-performance_matsuzaki_2022.md).

## Focal-spot and drift objects

- A review lists slit, pinhole, star and MURA cameras and a focal-spot drift object [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- A keynote lists bar patterns, the JIMA mask, the Siemens star, a disk and a rotating edge, and stationary spheres for drift [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- A Padova method matches the measured and simulated MTF of a 0.25 mm tungsten edge, checked with a JIMA slit chart [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md).
- A 100 µm precision sphere near the source showed the focal spot moving about 35 µm during warm-up [Katić et al. 2020](../../sources/t/temperature-induced-errors-xct_katic_2020.md).
- A circular aperture gives the 2D spot shape; its thickness and diameter limit the accuracy [Bircher et al. 2022](../../sources/f/focal-spot-circular-edge-traceable_bircher_2022.md).
- A 1 mm tungsten sphere radiograph gave the spot shape by [deconvolution](../../glossary/d.md#deconvolution) [Leblanc et al. 2026](../../sources/f/focal-spot-shape-tungsten-sphere_leblanc_2026.md).
- Calibrated line-group targets are a prerequisite for traceable spot sizes [Ewert et al. 2021](../../sources/f/focal-spot-structured-targets_ewert_2021.md).
- Gauges in draft focal-spot standards include gold structures on silicon with holes of 5–1000 µm [Ewert et al. 2022b](../../sources/f/focal-spot-standard-drafts-nanoxspot_ewert_2022.md).
- The measurement methods are on [Measuring the focal spot](../xray-physics-and-material-limits/focal-spot-measurement.md).

## Gaps and open questions

- The physical bore-pair specimen and fine ASFS structures were future work in the sources.
- No ISO test for structural resolution existed when the Padova thesis was written.
- Several Chinese objects are known from abstracts only.

## See also

- [stage F (noise and resolution)](../../stages/F-noise-and-resolution.md) — noise and resolution in the volume.
- [stage P (data quality and limits)](../../stages/P-data-quality.md) — data quality and limits.
- [image quality indicator](../../glossary/i.md#image-quality-indicator) — the general term for these objects.
- [Defect, porosity and fibre reference objects](defect-and-porosity-artefacts.md) — artificial defects for detection studies.

## Sources

- [Bircher et al. 2022](../../sources/f/focal-spot-circular-edge-traceable_bircher_2022.md) — Traceable x-ray focal spot reconstruction by circular edge analysis: from sub-microfocus to mesofocus
- [Busch & Hausotte 2023](../../sources/i/interface-structural-resolution-simulation_busch_2023.md) — Simulation-based investigation of the metrological interface structural resolution capability of X-ray computed tomography scanners
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Ewert et al. 2021](../../sources/f/focal-spot-structured-targets_ewert_2021.md) — Schnelle Messung und tomographische Rekonstruktion von Brennflecken < 5 µm durch Aufnahmen strukturierter Prüfkörper
- [Ewert et al. 2022b](../../sources/f/focal-spot-standard-drafts-nanoxspot_ewert_2022.md) — EMPIR-Projekt NanoXSpot: Neue Normentwürfe für die Brennfleckmessung an Röntgenröhren im Makro-, Mikro- und Nanometerbereich für Hersteller und Anwender
- [Ewert et al. 2023](../../sources/d/detail-detectability-ct-hole-phantoms_ewert_2023.md) — Numerische Vorhersage der Detail-Erkennbarkeit durch menschliche Bewerter in der industriellen Computer-Tomographie [Numerical prediction of detail visibility by human …
- [Fleßner et al. 2014b](../../sources/s/structural-resolution-frequency-response_flessner_2014.md) — Determination of metrological structural resolution of a CT system using the frequency response on surface structures
- [Guo et al. 2015](../../sources/c/ct-spatial-resolution-two-methods_guo_2015.md) — 工业CT系统空间分辨率两种测试方法分析与评价 [Analysis and evaluation of two assessment techniques for ICT scanner spatial resolution measurement]
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Katić et al. 2020](../../sources/t/temperature-induced-errors-xct_katic_2020.md) — Investigation of temperature-induced errors in XCT metrology
- [Leblanc et al. 2026](../../sources/f/focal-spot-shape-tungsten-sphere_leblanc_2026.md) — Focal spot shape estimation of computed X-ray radiography devices using multiple regions of interest on a single image of a tungsten sphere
- [Matsuzaki 2022](../../sources/x/xct-measurement-performance_matsuzaki_2022.md) — X線CTの計測性能 [Introduction of the measurement performance of X-ray CT]
- [Moroni & Petrò 2018](../../sources/p/performance-verification-3d-xct-discussion_moroni_2018.md) — A discussion on performance verification of 3D X-ray computed tomography systems
- [SensMonCT II consortium 2026](../../sources/s/sensmonct2-publishable-summary_euramet_2026.md) — Publishable summary for 23NRM05 SensMonCT II — Advanced detail sensitivity monitoring by new concepts to improve the reliability of safety relevant products using …
- [Staude & Goebbels 2011](../../sources/s/spatial-resolution-mtf-line-pairs-ct_staude_2011.md) — Ortsauflösung in der Computertomographie – Vergleich von MTF und Linienpaarstrukturen [Spatial resolution in computed tomography – comparison of MTF and line-pair …
- [Wang et al. 2024a](../../sources/c/ct-spatial-resolution-standard-traceability_wang_2024.md) — 一种新型工业CT空间分辨率标准器定值溯源及应用研究 [Metrological traceability and application of a new kind of industrial CT spatial resolution standard device]
- [Xiao et al. 2024](../../sources/c/ct-spatial-resolution-test-card-6mev_xiao_2024.md) — 工业CT空间分辨力测试卡设计及测试方法研究 [Design and test method of an industrial CT spatial-resolution test card]
- [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md) — X-ray computed tomography for coordinate metrology and industrial applications
- [Zwanenburg et al. 2026](../../sources/x/xct-spatial-resolution-verification-objects_zwanenburg_2026.md) — Micro-manufacturing for XCT spatial resolution verification objects

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 "Structural resolution and image quality" and snowball and language-sweep items; L2 "Structural resolution", "Resolution/detectability"
- [overviews/P0.md](../../../overviews/P0.md) — § 4 tracks T01, T02, T03; stage table rows F, P

<!-- referenced-by:start -->
## Referenced by

- [Data quality and limits (stage P)](../../stages/P-data-quality.md)
- [Families of reference objects](reference-object-families.md)
- [Focal spot, geometric unsharpness and source stability](../xray-physics-and-material-limits/focal-spot-and-source-stability.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: H](../../glossary/h.md)
- [Glossary: S](../../glossary/s.md)
- [Image quality and resolution verification](../ct-standards-and-verification/ct-image-quality-verification.md)
- [Measuring resolution and noise](../../stages/resolution-and-noise-measurement.md)
- [Measuring the focal spot](../xray-physics-and-material-limits/focal-spot-measurement.md)
- [Noise and resolution (stage F)](../../stages/F-noise-and-resolution.md)
- [Reference objects and calibration artefacts](README.md)
- [Reference objects for high-energy CT and dense parts](high-energy-and-dense-part-artefacts.md)
<!-- referenced-by:end -->
