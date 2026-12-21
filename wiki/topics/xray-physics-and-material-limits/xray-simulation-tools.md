[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › Simulation tools for X-ray physics

# Simulation tools for X-ray physics

Simulating a scan lets each physical effect, such as [scatter](../../glossary/s.md#scatter), focal-spot blur or noise, be switched on or off to see what it does, and lets a scan be tried out before it is made.
The sources use two kinds of simulator: [Monte Carlo](../../glossary/m.md#monte-carlo-simulation) codes that follow single photons, and faster deterministic ones that compute attenuation along rays.

## In brief

- Monte Carlo codes (Geant4, GATE, MCNP6) model scatter and detector-internal effects; they are slow and need a detailed detector model.
- Deterministic ray-tracing simulators (gVXR, VXI, and others named only) compute primary attenuation quickly; scatter must be added separately.
- Simulations that ignored detector physics deviated 50–150 % from measurements in one thesis.
- A German project builds a simulated replica of a real CT system from measured parameters and tests whether it is good enough for [uncertainty](../../glossary/u.md#uncertainty) work.
- Single-effect simulation attributed hole-plate deviations of 8–18 µm to gain correction, focal-spot blur, detector MTF and noise.
- Open tools with recorded licences: Geant4 (own licence), GATE (LGPL-3.0), gVXR (BSD-3-Clause), CTSimU toolbox (Apache-2.0), RTK (Apache-2.0), ASTRA Toolbox (GPL-3.0).

## Monte Carlo transport

- [Geant4](../../software/geant4.md) is a toolkit for Monte Carlo transport of particles in matter, under its own licence (Geant4 Software License 1.0).
  - Used for scatter and detector simulation in a French thesis, with a layered flat-panel model approximated from a commercial panel [Wils 2011](../../sources/x/xray-ct-acquisition-chain-artefact-correction_wils_2011.md);
  - for scatter-to-primary spectra and detector efficiency at 6 MeV [von Deschwanden et al. 2021](../../sources/m/mev-cbct-contrast-cupping-hardware_vondeschwanden_2021.md);
  - for tube spectra behind spectrum estimation [Zhao et al. 2015b](../../sources/s/spectrum-estimation-indirect-transmission_zhao_2015.md) [Li et al. 2025](../../sources/x/xcal-model-based-spectral-calibration_li_2025.md).
- [GATE / OpenGATE](../../software/gate-opengate.md) wraps Geant4 in Python (LGPL-3.0); it simulated primary and scatter images of PMMA, aluminium and iron with an ideal detector [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md).
- MCNP6 simulated scatter kernels at 9 MeV [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md) and photon transport in thick [scintillators](../../glossary/s.md#scintillator), with DETECT2000 for light transport [Lim et al. 2020](../../sources/c/cdwo4-scintillator-thickness-high-energy-detector_lim_2020.md); MCNPX produced the TASMICS spectra [Hernandez & Boone 2014](../../sources/t/tasmics-tungsten-spectra-20-640kv_hernandez_2014.md). No licence is recorded for these codes.
- Monte Carlo codes draw on evaluated photon data such as EPDL97 [Cullen et al. 1997](../../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md).
- An in-house Monte Carlo code, cross-checked with MCNP, explained where simulated [projections](../../glossary/p.md#projection) departed from an industrial micro-CT [Chyba 2009](../../sources/m/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.md):
  - simulations ignoring detector physics deviated 50–150 %; detector efficiency and a detector point spread explained most of the residual;
  - full detector scatter simulation was too noisy, so a point-spread convolution was used.
- A Monte Carlo model of a photon-counting pixel was validated on a gallium arsenide detector [Kozhevnikov 2019](../../sources/m/multienergy-ct-medipix-detectors-thesis_kozhevnikov_2019.md).

## Deterministic simulators

- [gVXR](../../software/gvxr.md) computes X-ray images of [triangle meshes](../../glossary/t.md#triangle-mesh) on the GPU by the [Beer-Lambert law](../../glossary/b.md#beer-lambert-law), without photon scattering; licence BSD-3-Clause.
  - It gave the sharp reference image for a focal-spot estimate [Leblanc et al. 2026](../../sources/f/focal-spot-shape-tungsten-sphere_leblanc_2026.md) and is used for planning scans [Vidal et al. 2024](../../sources/x/xray-simulation-gvxr-ct-setup_vidal_2024.md).
- VXI, a deterministic simulator from INSA Lyon, was matched to experiments on composite [phantoms](../../glossary/p.md#phantom); detector backscatter and measured noise had to be added [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md). Its licence is not recorded.
- SimCT simulated the single-effect hole-plate study; ASTRA Toolbox, aRTist and XSimulation are named as alternatives [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md).
- aRTist (from BAM) is named in a filter-selection method [Müller et al. 2021](../../sources/p/prefilter-tube-voltage-optimisation-simulation_mueller_2021.md), a noise study [Reuter et al. 2021](../../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md) and a training text [International Atomic Energy Agency 2015](../../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md); it is recorded by name only.
- [ASTRA Toolbox](../../software/astra-toolbox.md) (GPL-3.0) and [RTK](../../software/rtk.md) (Apache-2.0) are reconstruction toolkits; RTK reconstructed MeV data in one study [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md).

## Spectrum and data inputs

- Simulators need a tube spectrum and attenuation data; the tools are on [X-ray tubes and spectrum models](xray-tubes-and-spectrum-models.md) and [X-ray attenuation and interaction data](xray-attenuation-and-interactions.md): [SpekPy](../../software/spekpy.md) (MIT), [xpecgen](../../software/xpecgen.md) (GPL-3.0), [XCal](../../software/xcal.md) (BSD-3-Clause), [xraylib](../../software/xraylib.md) (BSD-3-Clause-style).
- [spektr 3.0](../../software/spektr-3.0.md) has no licence file and is recorded as not open source.

## Building a replica of a real system

- The CTSimU2 project characterises a specific real CT system and builds its digital replica, with tests of whether the replica is good enough for simulation-based uncertainty [Reuter et al. 2023](../../sources/c/ctsimu2-realistic-simulation_reuter_2023.md):
  - effects are grouped by component: geometry, detector, source;
  - methods named include duplex wires near the detector for detector unsharpness, pinhole or line-pattern masks for the spot, and a tilted tungsten edge for combined blur;
  - an earlier comparison showed that realistic simulation needs low-uncertainty parameters, a standard characterisation method and a replica test.
- The [CTSimU toolbox](../../software/ctsimu-toolbox.md) (Apache-2.0) reads scenario files and evaluates MTF and noise.
- One study's simulated data reached a structural similarity of 0.9645 against the real scan [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md).
- Qualifying simulation for uncertainty is on [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md) and [Simulation, virtual instruments and software validation](../uncertainty-and-conformity/simulation-and-virtual-experiments.md).

## What single-effect simulation has shown

- Aluminium [hole plate](../../glossary/h.md#hole-plate): gain correction about 18 µm, focal-spot blur about 16 µm, detector MTF about 10 µm, noise about 8 µm [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md).
- Noise alone on 52 [measurands](../../glossary/m.md#measurand): form deviations grew in mean with falling [signal-to-noise ratio](../../glossary/s.md#signal-to-noise-ratio), sizes and distances grew in spread [Reuter et al. 2021](../../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md).
- Scatter in training data changed [defect](../../glossary/d.md#defect) detectability little except at high [scatter-to-primary ratios](../../glossary/s.md#scatter-to-primary-ratio) [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md).
- Details are on [Photon statistics, noise and photon starvation](photon-statistics-and-noise.md) and [Scatter physics](scatter-physics.md).

## Gaps and open questions

- Detector models inside simulators are approximate; layer data of commercial panels are not public.
- Simulated and measured results still differ in strongly attenuating zones in one composite study, unexplained.
- Licences of VXI, the NanoXSpot evaluation tool, MCNP6 and DETECT2000 are not recorded.

## See also

- [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md) — using simulation for uncertainty.
- [Scan planning (stage A)](../../stages/A-scan-planning.md) — using simulation to plan a scan.
- [Open-source software](../../software/README.md) — the tool pages with licences and versions.
- [X-ray detector physics](xray-detector-physics.md) — what detector models must capture.

## Sources

- [Andriiashen et al. 2024](../../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) — Quantifying the effect of X-ray scattering for data generation in real-time defect detection
- [ASTRA Toolbox](../../software/astra-toolbox.md)
- [Chyba 2009](../../sources/m/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.md) — Monte-Carlo Methoden zur Beschreibung der physikalischen Wechselwirkungen von Röntgenstrahlung mit Probe und Detektor in der Computertomographie
- [CTSimU toolbox](../../software/ctsimu-toolbox.md)
- [Cullen et al. 1997](../../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md) — EPDL97: the Evaluated Photon Data Library, '97 Version
- [GATE / OpenGATE](../../software/gate-opengate.md)
- [Geant4](../../software/geant4.md)
- [gVXR](../../software/gvxr.md)
- [Hernandez & Boone 2014](../../sources/t/tasmics-tungsten-spectra-20-640kv_hernandez_2014.md) — Tungsten anode spectral model using interpolating cubic splines: Unfiltered x-ray spectra from 20 kV to 640 kV. Medical Physics 41(4):042101
- [International Atomic Energy Agency 2015](../../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md) — Guidelines on Training, Examination and Certification in Digital Industrial Radiology Testing (RT-D)
- [Kozhevnikov 2019](../../sources/m/multienergy-ct-medipix-detectors-thesis_kozhevnikov_2019.md) — Развитие метода мультиэнергетической рентгеновской томографии с применением детекторов на основе микросхем семейства Medipix
- [Leblanc et al. 2026](../../sources/f/focal-spot-shape-tungsten-sphere_leblanc_2026.md) — Focal spot shape estimation of computed X-ray radiography devices using multiple regions of interest on a single image of a tungsten sphere
- [Li et al. 2025](../../sources/x/xcal-model-based-spectral-calibration_li_2025.md) — XCal: model-based approach to X-ray CT spectral calibration
- [Lim et al. 2020](../../sources/c/cdwo4-scintillator-thickness-high-energy-detector_lim_2020.md) — 고에너지 X-선 영상검출을 위한 CdWO4 섬광체 두께와 반사체의 반사율 변화에 따른 광 수집량의 변화
- [Müller et al. 2021](../../sources/p/prefilter-tube-voltage-optimisation-simulation_mueller_2021.md) — Methode zur Optimierung der Bildqualität mittels Simulation geeigneter Röntgenparameter
- [Reuter et al. 2021](../../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md) — Simulative Untersuchung des Einflusses von Bildrauschen auf dimensionelle Messungen mit industriellen Computertomografen
- [Reuter et al. 2023](../../sources/c/ctsimu2-realistic-simulation_reuter_2023.md) — Introduction to "Realistic Simulation of real CT systems with a basic-qualified Simulation Software — CTSimU2"
- [RTK](../../software/rtk.md)
- [SpekPy](../../software/spekpy.md)
- [spektr 3.0](../../software/spektr-3.0.md)
- [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md) — Evaluation of a scattering correction method for high energy tomography
- [Uhry 2016](../../sources/x/xray-ct-optimisation-composite-defects_uhry_2016.md) — Optimisation du procédé de tomographie X appliqué à la détection des défauts dans les matériaux composites
- [Vidal et al. 2024](../../sources/x/xray-simulation-gvxr-ct-setup_vidal_2024.md) — X-ray simulations with gVXR as a useful tool for education, data analysis, set-up of CT scans, and scanner development
- [von Deschwanden et al. 2021](../../sources/m/mev-cbct-contrast-cupping-hardware_vondeschwanden_2021.md) — Hardware based contrast enhancement and cupping reduction in industrial MeV Cone Beam Computed Tomography
- [Wils 2011](../../sources/x/xray-ct-acquisition-chain-artefact-correction_wils_2011.md) — Tomographie par rayons X : correction des artefacts liés à la chaîne d'acquisition
- [XCal](../../software/xcal.md)
- [xpecgen](../../software/xpecgen.md)
- [xraylib](../../software/xraylib.md)
- [Yosifov et al. 2026](../../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md) — Investigating the influence of individual physical effects on dimensional measurement deviations using XCT simulations
- [Zhao et al. 2015b](../../sources/s/spectrum-estimation-indirect-transmission_zhao_2015.md) — An indirect transmission measurement-based spectrum estimation method for computed tomography

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — snowball and language-sweep "Implementations named" lines; topics citing simulation; gaps
- [overviews/P0.md](../../../overviews/P0.md) — § 3.9 (simulation tools as Phase 2 leads); § 4 track T10 read-first list; § 5.1 tool list

<!-- referenced-by:start -->
## Referenced by

- [Scan planning (stage A)](../../stages/A-scan-planning.md)
- [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md)
- [Virtual reference objects and digital records](../reference-objects/virtual-reference-objects.md)
- [X-ray attenuation and interaction data](xray-attenuation-and-interactions.md)
- [X-ray physics and material limits](README.md)
- [X-ray tubes and spectrum models](xray-tubes-and-spectrum-models.md)
<!-- referenced-by:end -->
