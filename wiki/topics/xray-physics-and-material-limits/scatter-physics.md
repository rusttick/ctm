[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › Scatter physics

# Scatter physics

Some photons are deflected in the part, in the air and cabinet, or inside the detector itself, and still reach the detector at the wrong place, adding a smooth unwanted signal.
In industrial cone-beam CT of dense parts this [scatter](../../glossary/s.md#scatter) can equal or exceed the direct signal, and it lowers contrast, adds [cupping](../../glossary/c.md#cupping) and streaks and biases measured values.

## In brief

- Scatter comes from the object, from the cabinet and air, and from inside the detector; detector scatter can be a large share.
- In the energy range of industrial CT, [Compton scattering](../../glossary/c.md#compton-scattering) dominates; at small angles [Rayleigh scattering](../../glossary/r.md#rayleigh-scattering) can matter more than its smaller cross section suggests.
- The [scatter-to-primary ratio](../../glossary/s.md#scatter-to-primary-ratio) grows with object size and transmission length and with voltage; it is far higher than in medical CT.
- Above 1.022 MeV, [pair production](../../glossary/p.md#pair-production) adds 511 keV annihilation photons to the scatter.
- In the Compton range, scatter depends on [electron density](../../glossary/e.md#electron-density) rather than on [atomic number](../../glossary/a.md#atomic-number).
- Scatter and [beam hardening](../../glossary/b.md#beam-hardening) interact; removing one makes the other more visible.
- No tabulated set of scatter-to-primary ratios by material, thickness and voltage was found.

## Where scatter comes from

- Object scatter, cabinet or environmental scatter, and detector-internal scatter are distinguished [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) [Bhatia 2016](../../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md).
- Inside the detector, backscatter from material behind the [scintillator](../../glossary/s.md#scintillator) and light spread in the scintillator ([veiling glare](../../glossary/v.md#veiling-glare)) both add signal [Bhatia 2016](../../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md).
- Radiation scattered in material next to the detector layer (panel casings, cassettes) adds unsharpness [Zscherpel et al. 2003](../../sources/d/detector-unsharpness-two-component_zscherpel_2003.md). Only the abstract was read.
- A composite-CT thesis found a backscatter signal generated inside the detector that its simulator had not modelled; it was measured behind a lead-blocked strip [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md).
- Air scatter was modelled separately in a Monte Carlo thesis [Chyba 2009](../../sources/m/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.md).
- Detector glare and cross-talk are on [X-ray detector physics](xray-detector-physics.md).

## Which interactions produce it

- At 450 kV Compton scattering dominates; it degrades contrast, causes cupping and streaks and blurs edges; it rises with object density and energy [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md).
- In the Compton-dominated range, scatter kernels for a given thickness depend on electron density, not atomic number, so equivalent thicknesses can be used across materials [Bhatia 2016](../../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md).
- At small angles, coherent scatter contributed more than incoherent at 200 kV, despite a ten-times smaller cross section [Chyba 2009](../../sources/m/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.md).
- At MeV energies, forward-peaked Compton scattering raises the chance that scattered photons reach the detector, and pair production adds annihilation photons [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md).

## How large it is

### Simulations by material and voltage

- [Monte Carlo simulation](../../glossary/m.md#monte-carlo-simulation) of PMMA, aluminium and iron cylinders from 90 to 450 kV gave primary and scatter images [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md):
  - scattered photons rose with voltage and with lower atomic number;
  - for low atomic number the scatter was nearly uniform; for iron it followed the object's shape;
  - with an ideal detector, scatter changed [defect](../../glossary/d.md#defect) detectability by under 5 % in most cases, and by about 15 % where the ratio lay between 1 and 5.

### Measured and simulated cases

- In a simulated water cube with iron and aluminium inserts, object scatter behind aluminium was of the order of the primary and much larger behind iron; detector scatter also exceeded primary behind iron [Wils 2011](../../sources/x/xray-ct-acquisition-chain-artefact-correction_wils_2011.md).
  - Detector-internal scatter at the hit pixel was about 10 % at 90 keV (local) and about 3 % at 400 keV (spread wider).
  - It cites a ratio over 100 % for a 2 cm iron plate 1 cm from the detector at 200 keV.
- For an aluminium cylinder with an iron rod at 200 kV, object scatter was at most about 1 % of the intensity behind the sample [Chyba 2009](../../sources/m/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.md).
  - Simulations that ignored detector physics deviated 50–150 % from measurements; detector efficiency and a detector point spread explained most of it.
- Industrial cone-beam CT from hundreds of kV to 6 MeV has much higher ratios than medical CT; detector scatter was a major part in the cases studied [Bhatia 2016](../../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md).
- At 6 MeV the ratio grew with transmission length through steel, and scatter was concentrated at lower energies [von Deschwanden et al. 2021](../../sources/m/mev-cbct-contrast-cupping-hardware_vondeschwanden_2021.md).

### Scatter and noise

- Steel produced more noise than aluminium at the same transmission, attributed to scatter [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md); scatter from metal also degraded polymer features [Gallardo et al. 2024](../../sources/m/metal-polymer-material-density-xct_gallardo_2024.md).
- In composites, object scatter lowered [contrast-to-noise ratio](../../glossary/c.md#contrast-to-noise-ratio) more than changing the voltage did [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md).

## How geometry and hardware change it

- The scatter-to-primary ratio depends on field of view, [air gap](../../glossary/a.md#air-gap) and energy; an air gap reduced it by a factor of 2–6 in the literature reviewed [Bhatia 2016](../../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md).
- Fan-beam CT with a line detector suppresses scatter compared with cone-beam CT [International Atomic Energy Agency 2015](../../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md).
- A focused tungsten [anti-scatter grid](../../glossary/a.md#anti-scatter-grid) at 400–430 kV raised contrast-to-noise ratio by 14.5 % (cobalt–chromium) and 61.5 % (nickel alloy 718), and made cupping more visible [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md).
- Collimation limits scatter in single-path measurements [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md).
- Filters in front of the detector at 6 MeV improved contrast more than the same filters at the source [von Deschwanden et al. 2021](../../sources/m/mev-cbct-contrast-cupping-hardware_vondeschwanden_2021.md); see [High-energy (MeV) CT](high-energy-mev-ct.md).

## What scatter does to results

- Scatter is not removed by [beam-hardening correction](../../glossary/b.md#beam-hardening-correction) [Deshmukh 2025](../../sources/b/beam-hardening-correction-accuracies_deshmukh_2025.md).
- Scatter explained the differences between simulated and measured beam-hardening ratios in a filter-selection study [Müller et al. 2021](../../sources/p/prefilter-tube-voltage-optimisation-simulation_mueller_2021.md).
- In MeV dual-energy radiography, inaccurate scatter models biased material discrimination strongly; known scatter restored it [Gilbert et al. 2025](../../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md).
- Three theses on scatter could not be read:
  - a doctoral study of scatter and beam hardening in dimensional CT [Lifton 2015](../../sources/s/scatter-beam-hardening-ct-metrology_lifton_2015.md);
  - a dissertation on measurement deviations from scatter in cone-beam CT [Trapp 2022](../../sources/c/ct-measurement-deviations-spatial-resolution_trapp_2022.md);
  - a thesis on image degradation in MeV cone-beam CT [Stritt 2017](../../sources/m/mev-cbct-image-degradation_stritt_2017.md).
- Estimation and correction methods are on [Scatter estimation and correction](../../stages/scatter-estimation-and-correction.md).

## Gaps and open questions

- No tabulated scatter-to-primary ratios by material, thickness and voltage for industrial cone-beam CT; the data are single cases.
- How large detector scatter and glare are beside object scatter at 200–450 kV for typical panels; two sources find detector scatter non-negligible.
- A Chinese review of industrial CT scatter was not readable.

## See also

- [Scatter estimation and correction](../../stages/scatter-estimation-and-correction.md) — estimating and removing scatter.
- [X-ray detector physics](xray-detector-physics.md) — glare and cross-talk inside the detector.
- [Beam hardening: physics and artefacts](beam-hardening-physics.md) — the other cause of cupping.
- [Probability of detection](../../stages/probability-of-detection.md) — how scatter changes defect detectability.

## Sources

- [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) — Quantifying the effect of X-ray scattering for data generation in real-time defect detection
- [Bhatia 2016](../../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md) — Scattering correction in cone beam tomography using continuously thickness-adapted kernels
- [Chyba 2009](../../sources/m/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.md) — Monte-Carlo Methoden zur Beschreibung der physikalischen Wechselwirkungen von Röntgenstrahlung mit Probe und Detektor in der Computertomographie
- [Deshmukh 2025](../../sources/b/beam-hardening-correction-accuracies_deshmukh_2025.md) — Beam hardening correction of Bremsstrahlung X-ray computed tomography measurements and required measurement accuracies
- [Gallardo et al. 2024](../../sources/m/metal-polymer-material-density-xct_gallardo_2024.md) — On the effect of material density in dimensional evaluations by X-ray computed tomography of metal-polymer multi-material parts
- [Gallardo et al. 2025](../../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [Gilbert et al. 2025](../../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md) — Advanced Methods for High Energy Radiography: Multi-energy radiography for materials discrimination feasibility report
- [International Atomic Energy Agency 2015](../../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md) — Guidelines on Training, Examination and Certification in Digital Industrial Radiology Testing (RT-D)
- [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md) — X-ray and gamma ray transmission densitometry
- [Lifton 2015](../../sources/s/scatter-beam-hardening-ct-metrology_lifton_2015.md) — The influence of scatter and beam hardening in X-ray computed tomography for dimensional metrology
- [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) — Performance of a focused 2D anti-scatter grid for industrial X-ray computed tomography
- [Müller et al. 2021](../../sources/p/prefilter-tube-voltage-optimisation-simulation_mueller_2021.md) — Methode zur Optimierung der Bildqualität mittels Simulation geeigneter Röntgenparameter
- [Stritt 2017](../../sources/m/mev-cbct-image-degradation_stritt_2017.md) — Assessment and Correction of Image Degradation in MeV Cone Beam Computed Tomography
- [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md) — Evaluation of a scattering correction method for high energy tomography
- [Trapp 2022](../../sources/c/ct-measurement-deviations-spatial-resolution_trapp_2022.md) — Reduction of Measurement Deviations and Spatial Resolution Optimization in CT. Doctoral dissertation, Heidelberg University (volltextserver 32035)
- [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md) — Optimisation du procédé de tomographie X appliqué à la détection des défauts dans les matériaux composites
- [von Deschwanden et al. 2021](../../sources/m/mev-cbct-contrast-cupping-hardware_vondeschwanden_2021.md) — Hardware based contrast enhancement and cupping reduction in industrial MeV Cone Beam Computed Tomography
- [Wils 2011](../../sources/x/xray-ct-acquisition-chain-artefact-correction_wils_2011.md) — Tomographie par rayons X : correction des artefacts liés à la chaîne d'acquisition
- [Zscherpel et al. 2003](../../sources/d/detector-unsharpness-two-component_zscherpel_2003.md) — Unsharpness characteristics of digital detectors for industrial radiographic imaging

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topic "Scatter"; L2 "Noise and scatter"; snowball additions "Scatter physics and measurement"; language-sweep additions "Scatter, detector-internal signal and glare"; gaps; open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08; § 3.5 (detectability); § 4 tracks T01, T03, T08; § 5.1 track T01 and T03 items; § 5.2 (blocked scatter sources)

<!-- referenced-by:start -->
## Referenced by

- [Beam hardening: physics and artefacts](beam-hardening-physics.md)
- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: E](../../glossary/e.md)
- [High-energy (MeV) CT](high-energy-mev-ct.md)
- [Projection correction (stage B)](../../stages/B-projection-correction.md)
- [Scatter estimation and correction](../../stages/scatter-estimation-and-correction.md)
- [Simulation tools for X-ray physics](xray-simulation-tools.md)
- [Volume artefact correction (stage E)](../../stages/E-volume-artefact-correction.md)
- [X-ray attenuation and interaction data](xray-attenuation-and-interactions.md)
- [X-ray detector physics](xray-detector-physics.md)
- [X-ray physics and material limits](README.md)
<!-- referenced-by:end -->
