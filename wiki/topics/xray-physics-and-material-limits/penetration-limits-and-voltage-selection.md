[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › Penetration limits and voltage selection

# Penetration limits and voltage selection

How much material an X-ray beam can cross and still give a usable signal decides whether a part can be measured at all, and with which [tube voltage](../../glossary/t.md#tube-voltage) and [prefilter](../../glossary/p.md#prefilter).
The sources give radiographic voltage charts, one CT table, a density-based rule and transmission thresholds, each under its own conditions.

## In brief

- Radiography standards give the highest recommended tube voltage for each penetrated thickness of four metal groups; the only free copy of that chart is in an IAEA training text.
- One CT review table gives maximum penetrable steel thickness of under 8 mm at 150 kV, under 40 mm at 225 kV and under 70 mm at 450 kV.
- One laboratory set the lowest voltage per material density; materials above about 8 g/cm³ could not be scanned on its system.
- Transmission thresholds are stated as I/I0 ≈ 0.16 in CT, and as an optimum of about 13.5 % for a single measured path.
- Equal transmission does not give equal quality across materials.
- With a 9 MeV [linear accelerator](../../glossary/l.md#linear-accelerator), CT has reached steel chords of about 280 mm.
- How radiographic rules carry over to CT, where the path length changes with angle, is open.

## Radiographic voltage-versus-thickness charts

- ISO 17636-2 (digital detectors) contains a figure of tube voltage against penetrated thickness [ISO 17636-2:2022](../../sources/i/iso-17636-2-digital-radiography-welds_iso_2022.md).
  - Its 2022 edition allows a lower [normalised signal-to-noise ratio](../../glossary/n.md#normalised-signal-to-noise-ratio) when the voltage is below 80 % of the figure's values or energy-discriminating detectors are used.
  - Only the national foreword and list of changes were read.
- ISO 17636-1 (film) [ISO 17636-1:2022](../../sources/i/iso-17636-1-film-radiography-welds_iso_2022.md) and ISO 5579 (basic rules for metals) [ISO 5579:2013](../../sources/i/iso-5579-radiography-basic-rules_iso_2013.md) hold the film counterparts; their texts were not read.
- An IAEA training text reproduces the chart for copper/nickel alloys, steel, titanium alloys and aluminium alloys, 1–1000 mm and up to 1000 kV [International Atomic Energy Agency 2015](../../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md).
  - Values read by eye from the log–log chart (±10–20 %): at 1 mm about 125, 110, 75 and 40 kV for the four groups; at about 10 mm about 200, 170, 110 and 60 kV.
  - The copper/nickel and steel curves reach 1000 kV at about 80–100 mm; aluminium reaches about 500 kV at 1000 mm.
  - The text calls these maxima film best practice: digital detectors can work at higher voltage if the [signal-to-noise ratio](../../glossary/s.md#signal-to-noise-ratio) is raised.
- The IAEA text sets out compensation principles: lower contrast from higher voltage can be offset by higher signal-to-noise ratio, and so can higher detector unsharpness [International Atomic Energy Agency 2015](../../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md) [Ewert & Zscherpel 2014](../../sources/d/digital-radiography-minimum-requirements_ewert_2014.md).
- A radiography comparison notes that thickness contrast sensitivity improves roughly with 1/√(material thickness) [Ewert & Zscherpel 2014](../../sources/d/digital-radiography-minimum-requirements_ewert_2014.md).

## CT-specific limits

- A CIRP review gives maximum penetrable thickness per voltage for steel or ceramic, aluminium and plastic, attributed there to Christoph and Neumann 2011 [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md):
  - steel under 8 mm at 150 kV, under 40 mm at 225 kV, under 70 mm at 450 kV;
  - aluminium under 50, under 150 and under 250 mm at the same voltages.
- Authors of an anti-scatter-grid study state that 225–300 kV microfocus systems penetrate only a few millimetres of steel [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md).
- The draft ISO [acceptance test](../../glossary/a.md#acceptance-test) asks makers to rate a maximum [penetration length](../../glossary/p.md#penetration-length) per [material class](../../glossary/m.md#material-class), with voltage, power, prefilter and exposure stated [ISO/DIS 10360-11](../../sources/i/iso-dis-10360-11-preview_iso_2021.md).
- Chinese standards define a [maximum detectable steel thickness](../../glossary/m.md#maximum-detectable-steel-thickness) with a [phantom](../../glossary/p.md#phantom); see [Image quality and resolution verification](../ct-standards-and-verification/ct-image-quality-verification.md).

## Voltage by material density

- An accredited laboratory built a curve of minimum tube voltage against density for samples of similar thickness on one 180–240 kV-class micro-CT [Ostrowska et al. 2024](../../sources/c/ct-voltage-selection-material-density_ostrowska_2024.md):
  - the lower limit kept the [projection](../../glossary/p.md#projection) grey-value histogram inside a target range; [ring artefacts](../../glossary/r.md#ring-artefact) appeared when it left that range;
  - the minimum rose from 70 kV at 0.66 g/cm³ to about 160 kV at 7.63 g/cm³; the maximum was held at 190 kV by tube-power protection;
  - materials above about 8.0 g/cm³ could not be scanned without the tube-protection alarm;
  - thickness dependence is not yet included.

## Prefilter and voltage examples

- One simulation method picks the filter and voltage from a beam-hardening measure and the signal loss caused by the filter, keeping the detector in its linear range [Müller et al. 2021](../../sources/p/prefilter-tube-voltage-optimisation-simulation_mueller_2021.md). Its examples, not general limits:
  - nickel alloy 718, 25 mm: 4 mm tin plus 0.5 mm molybdenum at 450 kV;
  - steel, 30 mm: 2 mm lead plus 2 mm tin at 450 kV;
  - titanium, 40 mm: 2.5 mm tin at 340 kV;
  - aluminium, 60 mm: 0.5 mm molybdenum plus 0.5 mm aluminium at 210 kV.
- In a riveted steel–aluminium joint, 250–290 kV with heavier filtration gave the fewest artefacts [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md).
- For carbon–epoxy composites, simulated [contrast-to-noise ratio](../../glossary/c.md#contrast-to-noise-ratio) was best at 60 kV and changed little above 90 kV; on real parts changing voltage did not improve [defect](../../glossary/d.md#defect) distinction [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md).
- A foundry review explains [spatial resolution](../../glossary/s.md#spatial-resolution) and contrast as the two quantities that decide what can be seen in aluminium and cast-iron castings; only its abstract was read [Toda et al. 2021](../../sources/x/xray-ct-castings-resolution-contrast-review_toda_2021.md).
- Ways to plan a scan from these inputs are on [Scan planning (stage A)](../../stages/A-scan-planning.md).

## More current or more voltage

- A comparison of 225–320 kV [microfocus tubes](../../glossary/m.md#microfocus-tube) on three systems records rules of thumb [Illerhaus & Onel 2014](../../sources/t/tube-current-voltage-ct-comparison_illerhaus_2014.md):
  - at equal power, higher voltage gives disproportionately more photons;
  - but flat panels become increasingly transparent above about 200 kV, so detection efficiency drops.
- Raising maximum energy from 160 to 225 keV raised the energy absorbed in a simulated object by 26 % and, with a deeper ADC, reduced [metal artefacts](../../glossary/m.md#metal-artefact) [Osipov et al. 2023](../../sources/m/metal-artifacts-transparency-adc-depth_osipov_2023.md). Only the abstract was read.

## Transmission thresholds

- For counting statistics on a single path, the fractional error of an attenuation measurement is smallest when the path is two [mean free paths](../../glossary/m.md#mean-free-path) (μx = 2), a transmission of about 13.5 % [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md).
  - This is few-beam densitometry, not tomography.
- In CT of metal–polymer assemblies, deviations grew markedly near I/I0 ≈ 0.16, a threshold taken from earlier work by Villarraga-Gómez and co-authors [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md).
  - Steel gave more noise than aluminium at equal I/I0.
- A phase-contrast scan of titanium ran with a minimum transmission of about 7.5 % [Glinz et al. 2022](../../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md).
- Noise behind these thresholds is on [Photon statistics, noise and photon starvation](photon-statistics-and-noise.md).

## Thick steel at MeV energies

- With a 9 MeV linear accelerator, CT had been extended to steel parts with a maximum radiographic chord of about 280 mm [House et al. 1996](../../sources/h/high-energy-ct-heavy-section-blocks_house_1996.md).
- A 6 MeV cone-beam study scanned a steel [step cylinder](../../glossary/s.md#step-cylinder) from 40 to 220 mm in diameter [von Deschwanden et al. 2021](../../sources/m/mev-cbct-contrast-cupping-hardware_vondeschwanden_2021.md).
- More on [High-energy (MeV) CT](high-energy-mev-ct.md).

## Gaps and open questions

- How far radiographic voltage rules carry over to CT, where each projection angle has a different chord length.
- Whether the I/I0 ≈ 0.16 threshold is independent of material; one study shows it does not give equal quality for steel and aluminium.
- Free CT-specific voltage-versus-thickness data beyond one review table.
- Density-based voltage rules without thickness dependence.

## See also

- [Scan planning (stage A)](../../stages/A-scan-planning.md) — choosing voltage, filter and pose.
- [Material limits and measurement confidence](material-limits-and-confidence.md) — what these limits mean for confidence in results.
- [Acceptance and reverification test documents for CT](../ct-standards-and-verification/ct-acceptance-test-documents.md) — material classes and penetration length in CT acceptance tests.
- [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../reference-objects/sphere-based-length-standards.md) — test bodies with obstructive bodies that raise penetration length.

## Sources

- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Ewert & Zscherpel 2014](../../sources/d/digital-radiography-minimum-requirements_ewert_2014.md) — Minimum Requirements for Digital Radiography Equipment and Measurement Procedures by Different Industries and Standard Organizations
- [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [Glinz et al. 2022](../../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md) — Metal Artifacts in Attenuation and Phase Contrast X-Ray Microcomputed Tomography: A Comparative Study
- [House et al. 1996](../../sources/h/high-energy-ct-heavy-section-blocks_house_1996.md) — Visualization of flaws within heavy section ultrasonic test blocks using high energy computed tomography
- [Illerhaus & Onel 2014](../../sources/t/tube-current-voltage-ct-comparison_illerhaus_2014.md) — Mehr Strom oder mehr Spannung, ein Vergleich dreier Röntgenröhren in der CT. DGZfP-Jahrestagung 2014, Potsdam, Di.1.A.1
- [International Atomic Energy Agency 2015](../../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md) — Guidelines on Training, Examination and Certification in Digital Industrial Radiology Testing (RT-D)
- [ISO 17636-1:2022](../../sources/i/iso-17636-1-film-radiography-welds_iso_2022.md) — ISO 17636-1:2022 — EN ISO 17636-1:2022 Non-destructive testing of welds — Radiographic testing — Part 1: X- and gamma-ray techniques with film
- [ISO 17636-2:2022](../../sources/i/iso-17636-2-digital-radiography-welds_iso_2022.md) — ISO 17636-2:2022 — EN ISO 17636-2:2022 Non-destructive testing of welds — Radiographic testing — Part 2: X- and gamma-ray techniques with digital detectors
- [ISO 5579:2013](../../sources/i/iso-5579-radiography-basic-rules_iso_2013.md) — ISO 5579:2013 — EN ISO 5579:2013 Non-destructive testing — Radiographic testing of metallic materials using film and X- or gamma rays — Basic rules
- [ISO/DIS 10360-11:2021](../../sources/i/iso-dis-10360-11-preview_iso_2021.md) — ISO/DIS 10360-11:2021 — Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the …
- [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md) — X-ray and gamma ray transmission densitometry
- [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) — Performance of a focused 2D anti-scatter grid for industrial X-ray computed tomography
- [Müller et al. 2021](../../sources/p/prefilter-tube-voltage-optimisation-simulation_mueller_2021.md) — Methode zur Optimierung der Bildqualität mittels Simulation geeigneter Röntgenparameter
- [Osipov et al. 2023](../../sources/m/metal-artifacts-transparency-adc-depth_osipov_2023.md) — The Nature of Metal Artifacts in X-ray Computed Tomography and Their Reduction by Optimization of Tomography Systems Parameters
- [Ostrowska et al. 2024](../../sources/c/ct-voltage-selection-material-density_ostrowska_2024.md) — A New Methodology for Selecting CT Scanning Parameters Depending on the Density of Materials
- [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md) — Challenges in non-destructive X-ray CT testing of riveted joints in the automotive industry
- [Toda et al. 2021](../../sources/x/xray-ct-castings-resolution-contrast-review_toda_2021.md) — X線CT : どういう技術で, 鋳物の何が見え何が見えないのか? 鋳造工学 (Journal of Japan Foundry Engineering Society) 93(10):594–603
- [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md) — Optimisation du procédé de tomographie X appliqué à la détection des défauts dans les matériaux composites
- [von Deschwanden et al. 2021](../../sources/m/mev-cbct-contrast-cupping-hardware_vondeschwanden_2021.md) — Hardware based contrast enhancement and cupping reduction in industrial MeV Cone Beam Computed Tomography

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topic "Penetration limits" (with the cross-area Dewulf table); L2 "Penetration limits"; language-sweep additions "Penetration / parameter choice"; gaps; open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08 (stated numbers); § 3.5; § 4 track T09 (stage A bearing) and the stage table (row A); § 5.1 track T01 items
- [AREAS.md](../../../AREAS.md) — P0-08 scope additions (free kV-versus-thickness tables)

<!-- referenced-by:start -->
## Referenced by

- [Artefacts for material influence and multi-material parts](../reference-objects/material-influence-artefacts.md)
- [Beam hardening: physics and artefacts](beam-hardening-physics.md)
- [Data quality and limits (stage P)](../../stages/P-data-quality.md)
- [Estimating the effective spectrum from tube data and transmission measurements](spectrum-estimation-from-transmission.md)
- [Glossary: P](../../glossary/p.md)
- [High-energy (MeV) CT](high-energy-mev-ct.md)
- [Material and defect coverage](../../threads/material-and-defect-coverage.md)
- [Material limits and measurement confidence](material-limits-and-confidence.md)
- [Metal and multi-material effects](metal-and-multi-material-effects.md)
- [Photon statistics, noise and photon starvation](photon-statistics-and-noise.md)
- [Reference objects for high-energy CT and dense parts](../reference-objects/high-energy-and-dense-part-artefacts.md)
- [Scan planning (stage A)](../../stages/A-scan-planning.md)
- [Two-dimensional and volumetric acceptance](../defects-by-material-and-process/two-dimensional-and-volumetric-acceptance.md)
- [X-ray physics and material limits](README.md)
<!-- referenced-by:end -->
