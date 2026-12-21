[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › Beam hardening

# Beam hardening: physics and artefacts

Because a tube beam contains many photon energies and the low ones are absorbed first, the beam gets "harder" as it passes through material and attenuation no longer grows in proportion to thickness.
Reconstruction assumes proportional growth, so the mismatch shows up as [cupping](../../glossary/c.md#cupping), dark bands and [streaks](../../glossary/s.md#streak-artefact), and as shifted edges in dimensional measurements.

## In brief

- With a [polychromatic](../../glossary/p.md#polychromatic) beam, CT data are not line integrals of one attenuation value; [Beer–Lambert](../../glossary/b.md#beer-lambert-law) holds only per energy.
- The artefacts are cupping, dark bands between dense objects, and streaks.
- Mathematical analyses locate the streaks: along lines that touch an object boundary at two points, or along straight edges and corners.
- A single-material [linearisation](../../glossary/b.md#beam-hardening-linearisation) works only when the part is one material; several materials need a [two-basis](../../glossary/m.md#material-decomposition) or multi-material model.
- A [prefilter](../../glossary/p.md#prefilter) removes low energies and reduces the effect, at the cost of signal and [contrast-to-noise ratio](../../glossary/c.md#contrast-to-noise-ratio).
- At MeV energies attenuation changes little with energy, so [beam hardening](../../glossary/b.md#beam-hardening) is weaker there.
- Correction methods are on stage and sub-pages; this page holds the physics.

## Why the data become nonlinear

- The polychromatic data model is g(L) = −ln ∫ρ(E) exp(−∫_L μ(x,E)dx) dE, with ρ(E) the source spectrum times detector efficiency [Katsevich 2025](../../sources/b/beam-hardening-streaks-analysis_katsevich_2025.md).
- The mean energy of the beam rises along the path, because low-energy photons are absorbed first [Glinz et al. 2022](../../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md).
- Attenuation therefore grows less than linearly with thickness [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md).
- The spectrum that matters is the [effective spectrum](../../glossary/x.md#x-ray-spectrum) of tube, filters and detector; see [Estimating the effective spectrum from tube data and transmission measurements](spectrum-estimation-from-transmission.md).
- At MeV energies μ varies little with energy, so the effect is weaker [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md).

## The artefacts

- Three types are named: cupping, dark bands between high-Z objects, and streaks [Katsevich 2025](../../sources/b/beam-hardening-streaks-analysis_katsevich_2025.md).
- Cupping is a bright edge and a dark centre in a homogeneous object [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md).
- The [filtered back-projection](../../glossary/f.md#filtered-back-projection)'s high-pass filter turns inconsistent data into bright and dark streaks [Glinz et al. 2022](../../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md).
- Beam-hardening artefacts depend on the direction of transmission: in riveted joints, the residual sheet thickness was visible in one plane and not in another at 70 kV [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md).
- An introductory DTU report classifies CT artefacts as beam hardening, [scatter](../../glossary/s.md#scatter), geometric, metal and ring [Cantatore & Müller 2011](../../sources/i/introduction-computed-tomography_cantatore_2011.md); it was not read, and the classes are known through the review that cites it [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md).
- A methods primer shows common reconstruction artefacts in one figure; it was not read [Withers et al. 2021](../../sources/x/xray-computed-tomography-primer_withers_2021.md).
- Scatter adds cupping of its own, and the two effects interact; see [Scatter physics](scatter-physics.md).

## Where streaks appear: the mathematics

- In 2D parallel geometry, data singularities lie on lines tangent to object boundaries [Katsevich 2025](../../sources/b/beam-hardening-streaks-analysis_katsevich_2025.md).
  - Streaks arise along lines tangent at two distinct points, along straight boundary segments, or one-sided tangents at corners.
  - The analysis uses a two-basis model and ignores scatter and noise.
- In cone-beam CT the artefacts lie on the surface formed by all rays tangent to an object surface at two points that meet the source curve [Webber & Katsevich 2026](../../sources/b/beam-hardening-microlocal-cone-beam_webber_2026.md).
  - Edges such as those of a cuboid are treated too; the artefacts are weaker than the true jumps.
- Metal streaks appear only for some boundary shapes; a sufficient condition for their absence is given, related to the shape of the metal region [Park et al. 2014](../../sources/m/metal-artifacts-characterization_park_2014.md). See [Metal and multi-material effects](metal-and-multi-material-effects.md).
- For a homogeneous cylinder, closed-form cupping profiles follow from a power series of the data in thickness; the coefficients link to moments of the attenuation spectrum [Nakano & Nakashima 2018](../../sources/b/beam-hardening-cylinder-analytical_nakano_2018.md). Only the abstract was read.

## One material, two bases, many materials

- Water precorrection or single-material linearisation is exact only when μ(x,E) = μ(E)f(x), that is, one material [Katsevich 2025](../../sources/b/beam-hardening-streaks-analysis_katsevich_2025.md).
- The Alvarez–Macovski model writes μ(x,E) as a sum of two energy functions times two images; [K-edges](../../glossary/a.md#absorption-edge) in the range need extra basis terms [Katsevich 2025](../../sources/b/beam-hardening-streaks-analysis_katsevich_2025.md).
- Correcting several materials without prior knowledge of the spectrum or materials is stated as open [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md).
- [Beam-hardening correction](../../glossary/b.md#beam-hardening-correction) does not remove scatter [Deshmukh 2025](../../sources/b/beam-hardening-correction-accuracies_deshmukh_2025.md).

## Prefiltration and its trade-off

- A prefilter removes low-energy photons before the part; beam hardening falls, but so do flux, [signal-to-noise ratio](../../glossary/s.md#signal-to-noise-ratio) and contrast-to-noise ratio [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md) [Glinz et al. 2022](../../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md).
- One method measures beam hardening as an "absorption ratio": the effective [attenuation coefficient](../../glossary/a.md#attenuation-coefficient) at the full penetrated length divided by that at 1 % of it, 1 meaning none [Müller et al. 2021](../../sources/p/prefilter-tube-voltage-optimisation-simulation_mueller_2021.md).
- Heavy copper prefiltration makes a beam nearly monoenergetic ("pseudo-monochromatic"); in one fuel-element study it cut throughput about 2.8 times and strongly reduced the beam-hardening bias [Trinh 2019](../../sources/c/ct-fuel-element-inspection-autoabstract_trinh_2019.md).
- Filtration reduced cupping to about 10 % in a composite study, while lowering contrast-to-noise ratio by about 10 % at 60 kV in one zone [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md).
- Filter and voltage choices for specific materials are on [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md).

## Effect on measurements

- Beam hardening shifts measured edges, and internal and external features shift differently [Tan et al. 2014](../../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md):
  - a steel pin in a steel [step cylinder](../../glossary/s.md#step-cylinder), simulated near 200 kV, showed a diameter jump of about 2.5 µm where the pin entered the cylinder without correction, and 3.5 µm when over-corrected;
  - with an optimised correction the jump was near zero, and one offset term could not serve internal and external features together.
- In a simulation of single effects on an aluminium [hole plate](../../glossary/h.md#hole-plate), beam hardening and scatter were not part of the effect set [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md); the research holds no equivalent per-effect number for beam hardening.
- A doctoral thesis on scatter and beam hardening in dimensional CT was not readable [Lifton 2015](../../sources/s/scatter-beam-hardening-ct-metrology_lifton_2015.md).

## Correction methods

- Correction families (prefiltration, linearisation, dual-energy, iterative polychromatic reconstruction, [segmentation](../../glossary/s.md#segmentation) and reprojection, Monte Carlo) are listed on [Beam-hardening correction and material data](../../stages/beam-hardening-reprojection-and-material-data.md) and [Volume artefact correction (stage E)](../../stages/E-volume-artefact-correction.md).

## Gaps and open questions

- Beyond one simulated steel case, no readable source quantifies dimensional error from beam hardening alone across materials and voltages.
- The mathematical analyses leave out scatter, noise and detector effects.
- How beam hardening and scatter interact in measured data is described qualitatively.

## See also

- [Metal and multi-material effects](metal-and-multi-material-effects.md) — what dense inserts add to beam hardening.
- [Scatter physics](scatter-physics.md) — the other source of cupping.
- [X-ray attenuation and interaction data](xray-attenuation-and-interactions.md) — the energy dependence behind the effect.
- [Beam-hardening correction and material data](../../stages/beam-hardening-reprojection-and-material-data.md) — correction methods.

## Sources

- [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md) — A Review of Common Beam Hardening Correction Methods for Industrial X-ray Computed Tomography
- [Cantatore & Müller 2011](../../sources/i/introduction-computed-tomography_cantatore_2011.md) — Introduction to computed tomography
- [Deshmukh 2025](../../sources/b/beam-hardening-correction-accuracies_deshmukh_2025.md) — Beam hardening correction of Bremsstrahlung X-ray computed tomography measurements and required measurement accuracies
- [Glinz et al. 2022](../../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md) — Metal Artifacts in Attenuation and Phase Contrast X-Ray Microcomputed Tomography: A Comparative Study
- [Katsevich 2025](../../sources/b/beam-hardening-streaks-analysis_katsevich_2025.md) — Analysis of beam hardening streaks in tomography
- [Lifton 2015](../../sources/s/scatter-beam-hardening-ct-metrology_lifton_2015.md) — The influence of scatter and beam hardening in X-ray computed tomography for dimensional metrology
- [Müller et al. 2021](../../sources/p/prefilter-tube-voltage-optimisation-simulation_mueller_2021.md) — Methode zur Optimierung der Bildqualität mittels Simulation geeigneter Röntgenparameter
- [Nakano & Nakashima 2018](../../sources/b/beam-hardening-cylinder-analytical_nakano_2018.md) — Analytical expressions for the reconstructed image of a homogeneous cylindrical sample exhibiting a beam hardening artifact in X-ray computed tomography
- [Park et al. 2014](../../sources/m/metal-artifacts-characterization_park_2014.md) — Characterization of Metal Artifacts in X-ray Computed Tomography
- [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md) — Challenges in non-destructive X-ray CT testing of riveted joints in the automotive industry
- [Tan et al. 2014](../../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md) — Simulation-aided investigation of beam hardening induced errors in CT dimensional metrology
- [Trinh 2019](../../sources/c/ct-fuel-element-inspection-autoabstract_trinh_2019.md) — Разработка системы комплексного контроля параметров тепловыделяющих элементов для ядерных реакторов методом компьютерной томографии
- [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md) — Optimisation du procédé de tomographie X appliqué à la détection des défauts dans les matériaux composites
- [Webber & Katsevich 2026](../../sources/b/beam-hardening-microlocal-cone-beam_webber_2026.md) — Microlocal analysis of non-linear artifacts in cone beam CT. arXiv:2608.19233
- [Withers et al. 2021](../../sources/x/xray-computed-tomography-primer_withers_2021.md) — X-ray computed tomography
- [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md) — Investigating the influence of individual physical effects on dimensional measurement deviations using XCT simulations

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topic "Beam hardening, metal and multi-material effects"; L2 "Beam hardening, metal and multi-material effects"; terminology
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08; § 4 track T03 (stage E bearing)

<!-- referenced-by:start -->
## Referenced by

- [Beam-hardening correction and material data](../../stages/beam-hardening-reprojection-and-material-data.md)
- [Estimating the effective spectrum from tube data and transmission measurements](spectrum-estimation-from-transmission.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: M](../../glossary/m.md)
- [Material discrimination, dual energy and photon counting](material-discrimination-and-spectral-detection.md)
- [Metal and multi-material effects](metal-and-multi-material-effects.md)
- [Powder metallurgy and sintering defects](../defects-by-material-and-process/powder-metallurgy-and-sintering-defects.md)
- [Scatter physics](scatter-physics.md)
- [Topics](../README.md)
- [Volume artefact correction (stage E)](../../stages/E-volume-artefact-correction.md)
- [X-ray attenuation and interaction data](xray-attenuation-and-interactions.md)
- [X-ray physics and material limits](README.md)
- [X-ray tubes and spectrum models](xray-tubes-and-spectrum-models.md)
<!-- referenced-by:end -->
