[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › Material discrimination and spectral detection

# Material discrimination, dual energy and photon counting

Two materials of different composition can attenuate one X-ray energy equally, so a single [grey value](../../glossary/g.md#grey-value) cannot always tell them apart; measuring at two or more energies can, because the elements' attenuation changes differently with energy.
The sources describe [dual-energy](../../glossary/d.md#dual-energy-ct) and multi-energy methods, [photon-counting detectors](../../glossary/p.md#photon-counting-detector) that sort photons by energy, and the physical limits on how well these separate materials.

## In brief

- Measurements at two energies can estimate an [effective atomic number](../../glossary/e.md#effective-atomic-number) largely independent of density and thickness.
- A [material decomposition](../../glossary/m.md#material-decomposition) writes attenuation as a sum of two or more basis functions of energy.
- Two energies can come from two [tube voltages](../../glossary/t.md#tube-voltage), two filters, stacked detector layers or the [energy thresholds](../../glossary/e.md#energy-threshold) of a photon-counting detector.
- [K-edges](../../glossary/a.md#absorption-edge) of light metals such as aluminium, iron and copper lie too low for room-temperature detectors, so discrimination uses the slope of attenuation instead.
- From about 0.5 to 4 MeV [Compton scattering](../../glossary/c.md#compton-scattering) dominates and the elements look alike: only coarse high-Z against low-Z separation is feasible there.
- Photon-counting detectors suffer from [charge sharing](../../glossary/c.md#charge-sharing) and [pile-up](../../glossary/p.md#pile-up); their limits at high flux are not covered by readable industrial sources.

## The principle

- In multi-energy radiography the transmitted radiation is recorded in separate energy channels to estimate Zeff independently of density and thickness [Naydenov et al. 2005](../../sources/m/multi-energy-radiography-theory_naydenov_2005.md).
  - Dual-energy radiography is stated to determine Zeff with accuracy of up to 80–90 %; theory and experiment agreed within 10 %, without a defined [uncertainty](../../glossary/u.md#uncertainty) model.
  - The pairs of dominant interactions differ by energy window: photoeffect and Compton at tens to hundreds of keV, Compton and [pair production](../../glossary/p.md#pair-production) at a few MeV.
- The two-basis (Alvarez–Macovski) model writes μ(x,E) = μ1(E)f1(x) + μ2(E)f2(x); a K-edge in the energy range needs an extra basis term [Katsevich 2025](../../sources/b/beam-hardening-streaks-analysis_katsevich_2025.md).
- Edge energies are tabulated for Z = 10–100 [Deslattes et al. 2005](../../sources/x/xray-transition-energies_deslattes_2005.md).

## Ways to get two energies

- Two tube voltages, the usual dual-energy CT; an [empirical dual-energy calibration](../../glossary/e.md#empirical-dual-energy-calibration) was tested on a multi-material [reference object](../../glossary/r.md#reference-object) [Reiter et al. 2019](../../sources/b/beam-hardening-multi-material-reference_reiter_2018.md).
- Two filters at one voltage: a "pseudo-monochromatic" method replaces two voltages by two copper [prefilter](../../glossary/p.md#prefilter) thicknesses, chosen from allowed errors in density and Zeff [Trinh 2019](../../sources/c/ct-fuel-element-inspection-autoabstract_trinh_2019.md).
  - Filtration cut throughput about 2.8 times; radial density and Zeff came close to results with monoenergetic gamma rays. Only the author's abstract was read.
- Stacked ("sandwich") detectors with two [scintillators](../../glossary/s.md#scintillator): one source names scintillator pairs such as ZnSe(Te), CsI(Tl) and CdWO4 [Naydenov et al. 2005](../../sources/m/multi-energy-radiography-theory_naydenov_2005.md); another names dual-layer detectors for dual energy [Linardatos et al. 2021](../../sources/c/cmos-ndt-detector-dqe-mtf-nnps_linardatos_2021.md).
- A coarse patterned filter grid in front of the detector gives single-shot dual energy at a cost in [resolution](../../glossary/r.md#resolution) [Gilbert et al. 2025](../../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md).
- Energy thresholds of a photon-counting detector (below).

## Photon-counting detectors

### Industrial example

- 20 mm cubes of aluminium, iron and copper were scanned at 250 kV with a 1 mm cadmium telluride pixel detector (55 µm pixels, two thresholds) [Shibuya et al. 2025](../../sources/p/photon-counting-ct-element-discrimination-cdte_shibuya_2025.md):
  - the K-edges of Al, Fe and Cu (1.58, 7.11 and 8.98 keV) are too low for such detectors, so the change of CT value with the upper threshold was used;
  - one threshold left a large Fe/Cu overlap even at 180 keV; two-threshold maps cut the overlap about tenfold;
  - the 60–120 keV pair worked better than 120–180 keV because attenuation changes more steeply there;
  - sensitivity falls with higher thresholds, so more [tube current](../../glossary/t.md#tube-current) is needed for equal counts.
- A photon-counting scan of a steel rivet in aluminium at 160 kV gave better quality than a 12-scan series with an energy-integrating panel [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md).

### Detector physics

- A Russian thesis studied hybrid pixel detectors with silicon, gallium arsenide and cadmium telluride sensors [Kozhevnikov 2019](../../sources/m/multienergy-ct-medipix-detectors-thesis_kozhevnikov_2019.md):
  - charge sharing between pixels is driven mainly by charge diffusion during drift;
  - thresholds were equalised using the end point of the tube spectrum, improving energy resolution about 2.5 times in one setting;
  - optimal layer thicknesses for 90–160 keV were 300 µm Si, 500 µm GaAs and 2000 µm CdTe in a three-layer stack;
  - samples were largely biomedical [phantoms](../../glossary/p.md#phantom); only the detector physics is used here.
- Measuring a spectrum directly with an energy-resolving detector at CT flux is limited by pile-up [Zhao et al. 2015b](../../sources/s/spectrum-estimation-indirect-transmission_zhao_2015.md).
- Flat fields per energy bin are on [Flat fields and ring correction](../../stages/flat-field-and-ring-correction.md).

## The MeV limit

- An information bound ([Cramér–Rao lower bound](../../glossary/c.md#cramérrao-lower-bound)) was computed for material estimates from MeV dual-energy radiographs, checked by an inverse algorithm and real [betatron](../../glossary/b.md#betatron) data at 7.5 and 4 MeV end points [Gilbert et al. 2025](../../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md):
  - from about 0.5 to 4 MeV Compton scattering dominates and most elements' attenuation curves are alike, so only broad high-Z against low-Z separation is feasible;
  - high-Z beam filters were found optimal; a lower end point did not help when flux was lower;
  - inaccurate [scatter](../../glossary/s.md#scatter) models biased discrimination strongly; with known scatter it was restored.
- This is radiography, not CT.

## Where this is used

- [Segmentation](../../glossary/s.md#segmentation) by material is on [Segmentation (stage J)](../../stages/J-segmentation.md); surfaces between materials on [Multi-material interfaces](../../stages/multi-material-interfaces.md).
- Fusion of two scans at different energies for surface finding is on [Multi-material interfaces](../../stages/multi-material-interfaces.md).

## Gaps and open questions

- Photon-counting detector limits at high flux (pile-up, charge sharing) in industrial use.
- Discrimination of alloys of neighbouring elements (nickel, cupronickel, brass) was left for future work by the industrial study.
- No source states an uncertainty for Zeff or density estimates on engineering parts.

## See also

- [X-ray attenuation and interaction data](xray-attenuation-and-interactions.md) — the energy dependence that makes discrimination possible.
- [High-energy (MeV) CT](high-energy-mev-ct.md) — the MeV regime.
- [X-ray detector physics](xray-detector-physics.md) — energy-integrating detectors.
- [Beam hardening: physics and artefacts](beam-hardening-physics.md) — the basis models also used for correction.

## Sources

- [Deslattes et al. 2005](../../sources/x/xray-transition-energies_deslattes_2005.md) — X-ray Transition Energies Database, NIST Standard Reference Database 128 (data last updated September 2005)
- [Gilbert et al. 2025](../../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md) — Advanced Methods for High Energy Radiography: Multi-energy radiography for materials discrimination feasibility report
- [Katsevich 2025](../../sources/b/beam-hardening-streaks-analysis_katsevich_2025.md) — Analysis of beam hardening streaks in tomography
- [Kozhevnikov 2019](../../sources/m/multienergy-ct-medipix-detectors-thesis_kozhevnikov_2019.md) — Развитие метода мультиэнергетической рентгеновской томографии с применением детекторов на основе микросхем семейства Medipix
- [Linardatos et al. 2021](../../sources/c/cmos-ndt-detector-dqe-mtf-nnps_linardatos_2021.md) — On the Response of a Micro Non-Destructive Testing X-ray Detector
- [Naydenov et al. 2005](../../sources/m/multi-energy-radiography-theory_naydenov_2005.md) — Multi-Energy Radiography Against Terrorism
- [Reiter et al. 2019](../../sources/b/beam-hardening-multi-material-reference_reiter_2018.md) — Case study of empirical beam hardening correction methods for dimensional X-ray computed tomography using a dedicated multi-material reference standard
- [Schromm et al. 2024](../../sources/r/riveted-joints-xct-challenges_schromm_2024.md) — Challenges in non-destructive X-ray CT testing of riveted joints in the automotive industry
- [Shibuya et al. 2025](../../sources/p/photon-counting-ct-element-discrimination-cdte_shibuya_2025.md) — Discriminability of selected periods III–IV elements in photon-counting computed tomography using a pixelated CdTe detector
- [Trinh 2019](../../sources/c/ct-fuel-element-inspection-autoabstract_trinh_2019.md) — Разработка системы комплексного контроля параметров тепловыделяющих элементов для ядерных реакторов методом компьютерной томографии
- [Zhao et al. 2015b](../../sources/s/spectrum-estimation-indirect-transmission_zhao_2015.md) — An indirect transmission measurement-based spectrum estimation method for computed tomography

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topic "Material discrimination limits"; L2 "Beam hardening, metal and multi-material effects" (Zeff); language-sweep additions on photon counting and dual energy; gaps; terminology
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08; § 4 track T07 and the stage table (row J); § 5.1 track T07 item

<!-- referenced-by:start -->
## Referenced by

- [Flat fields and ring correction](../../stages/flat-field-and-ring-correction.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: M](../../glossary/m.md)
- [High-energy (MeV) CT](high-energy-mev-ct.md)
- [Multi-material interfaces](../../stages/multi-material-interfaces.md)
- [Multi-scan fusion (stage M)](../../stages/M-multi-scan-fusion.md)
- [Segmentation (stage J)](../../stages/J-segmentation.md)
- [X-ray attenuation and interaction data](xray-attenuation-and-interactions.md)
- [X-ray detector physics](xray-detector-physics.md)
- [X-ray physics and material limits](README.md)
<!-- referenced-by:end -->
