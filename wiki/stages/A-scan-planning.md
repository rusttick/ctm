[Home](../README.md) › [Stages](README.md) › A — Scan planning

# Scan planning (stage A)

Scan planning chooses how a part will be scanned before any X-rays are taken: the [tube voltage](../glossary/t.md#tube-voltage), the [prefilter](../glossary/p.md#prefilter), the exposure, the part's orientation and the path of source and detector around it.
These choices decide whether the X-rays get through the part at all and how clean the data are, so every later stage inherits them.

Previous: none (first stage) · Next: [stage B (projection correction)](B-projection-correction.md) · Works on: any data level, from [D0 (raw projections)](../data-levels/D0-raw-projections.md) to [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md); planning uses the [CAD model](../glossary/c.md#cad-model) or a [prescan](../glossary/p.md#prescan), a model of the scanner and a [spectrum](../glossary/x.md#x-ray-spectrum) or material model, not the scan data themselves

## In brief

- Planning starts from how far the beam must pass through the material ([penetration length](../glossary/p.md#penetration-length)); charts and tables relate the needed voltage to material and thickness.
- Voltage, filter, [exposure time](../glossary/e.md#exposure-time) and distances can be tuned by a [design of experiments](../glossary/d.md#design-of-experiments) that scores trial scans by [contrast-to-noise ratio](../glossary/c.md#contrast-to-noise-ratio).
- A simulated scanner can try out set-ups on the CAD model first, including the part's pose and its distance from the source.
- Newer work chooses the [trajectory](../glossary/t.md#trajectory) of the source by a [data completeness](../glossary/d.md#data-completeness) score, and plans robot poses that avoid collisions.
- Most of the literature on planning for dimensional accuracy sits behind paywalls; the readable sources mostly aim at image quality or [defect](../glossary/d.md#defect) visibility.
- Open simulators and spectrum tools exist; no open code was found that optimises orientation or trajectory.

## What is possible at each data level

Planning happens before the scan, so the options are the same whatever [data level](../glossary/d.md#data-level) the scanner will later deliver.

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): parameter choice by design of experiments on [projection](../glossary/p.md#projection) contrast-to-noise ratio; voltage against material density; prefilter and voltage by simulation; simulated set-up optimisation; trajectory by completeness; robot reachability.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D0.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): as D0.
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D0.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): as D0.

## Method families

Physics of penetration and material limits is on [Penetration limits and voltage selection](../topics/xray-physics-and-material-limits/penetration-limits-and-voltage-selection.md); this page covers how planning uses it.

### Penetration and voltage

- A training guideline reproduces the radiographic chart of maximum tube voltage against penetrated thickness for four material groups, taken from ISO 17636 [IAEA 2015](../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md).
  - Read by eye from the chart: at 1 mm about 110 kV for steel and 40 kV for aluminium; at about 10 mm about 170 kV and 60 kV.
  - The guideline calls these film best practice; digital detectors can work at higher voltage if the [signal-to-noise ratio](../glossary/s.md#signal-to-noise-ratio) is raised.
- A CIRP keynote holds a table of the largest thickness CT can penetrate per voltage for steel or ceramic, aluminium and plastic [Dewulf et al. 2022](../sources/m/metrological-traceability-performance-xct_dewulf_2022.md). The research recorded the table's existence, not its values.
- An accredited laboratory built a curve of minimum voltage against material density for samples of similar thickness, on one micro-CT [Ostrowska et al. 2024](../sources/c/ct-voltage-selection-material-density_ostrowska_2024.md).
  - The lowest voltage kept the projection [grey values](../glossary/g.md#grey-value) inside a target range; the highest was set by the tube's power protection.
  - Minimum voltage rose from 70 kV (0.66 g/cm³) to about 160 kV (7.63 g/cm³); above about 8.0 g/cm³ the tube alarm stopped the scan.
  - Thickness was not yet a variable, and parts of several materials were not handled.
- The draft ISO [acceptance test](../glossary/a.md#acceptance-test) asks the maker to rate a maximum penetration length per [material class](../glossary/m.md#material-class), stated with voltage, power, prefilter and exposure time [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md).
- [Attenuation coefficients](../glossary/a.md#attenuation-coefficient) for any element, compound or mixture from 1 keV to 100 GeV come from a NIST database [Berger et al. 2010](../sources/x/xcom-photon-cross-sections_berger_2010.md).
- One study predicts CT quality in metal–polymer parts from the [relative transmission](../glossary/r.md#relative-transmission) I/I0; near 0.16 the polymer deviations grew markedly [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md).

### Prefilter and voltage by simulation

- One method picks prefilter material and thickness and the voltage by simulation, scoring each set-up on two criteria [Müller et al. 2021](../sources/p/prefilter-tube-voltage-optimisation-simulation_mueller_2021.md).
  - The first is how much the beam hardens along the penetrated length ([beam hardening](../glossary/b.md#beam-hardening)); the second is the signal lost to the filter.
  - The detector must stay in its linear range above a minimum signal.
  - Examples as stated: 60 mm aluminium with 0.5 mm Mo plus 0.5 mm Al at 210 kV; 30 mm steel with 2 mm Pb plus 2 mm Sn at 450 kV.
  - Simulated and measured results differ through [scatter](../glossary/s.md#scatter).
- Spectrum models feed such simulations: a toolkit for tube spectra [Poludniowski et al. 2021](../sources/s/spekpy-v2-toolkit-spectra_poludniowski_2021.md), and a method that estimates the effective spectrum of source, filters and detector from scans of known objects [Li et al. 2025](../sources/x/xcal-model-based-spectral-calibration_li_2025.md).

### Parameter choice by design of experiments

- A [design of experiments](../glossary/d.md#design-of-experiments) varied voltage, filter, exposure time and [source-to-detector distance](../glossary/s.md#source-to-detector-distance) at five levels each, on carbon-fibre composite [Casaccia et al. 2024](../sources/c/ct-parameter-optimization-cnr-cfrp_casaccia_2024.md).
  - The response was contrast-to-noise ratio measured on projections; a quadratic [response surface](../glossary/r.md#response-surface-methodology) gave the predicted best setting.
  - The model explained 97.1 % of the variation; extra scans confirmed the optimum on reconstructed images.
  - [Tube current](../glossary/t.md#tube-current) was not free on that scanner. Projections that saturated the detector were left out.
  - One material, one scanner, and the target was image contrast, not dimensional accuracy.

### Simulation-based set-up

- An open GPU X-ray simulator was used to check before scanning whether two similar ceramics and seeded defects could be told apart [Vidal et al. 2024](../sources/x/xray-simulation-gvxr-ct-setup_vidal_2024.md).
- The same paper reports a framework that seeds defects into a part, follows them as the part turns, and maximises an [inspection performance map](../glossary/i.md#inspection-performance-map) at their positions [Vidal et al. 2024](../sources/x/xray-simulation-gvxr-ct-setup_vidal_2024.md).
  - A [Nelder-Mead](../glossary/n.md#nelder-mead-method) search varied rotations, translations and [source-to-object distance](../glossary/s.md#source-to-object-distance).
  - On a titanium aerofoil at 225 kV it raised [magnification](../glossary/g.md#geometric-magnification) and tilted the part, accepting a longer path for higher magnification.
  - The field of view was checked at only seven points, so part of the region fell outside the scan (authors' stated shortcoming).
- Simulators of this kind also serve [Simulation-based uncertainty](simulation-based-uncertainty.md).

### Orientation and trajectory

- One paper replaces the yes-or-no [Tuy condition](../glossary/t.md#tuy-condition) by a graded score of how well planes through a region are covered [Schneider & Maier 2026](../sources/s/soft-tuy-completeness-projection-selection_schneider_2026.md).
  - It picks a subset of projection directions with a greedy method and certifies the result with a [mixed-integer linear programme](../glossary/m.md#mixed-integer-linear-programme); the pooled median ratio of the two was 0.998.
  - It also maps gaps in directional sampling to the smallest feature resolvable, without reconstructing. Validated in simulation; medical origin.
- A follow-up moves all source poses together by gradient ascent instead of choosing from a fixed pool [Schneider et al. 2026](../sources/g/gradient-trajectory-optimisation-sparse-view-cbct_schneider_2026.md).
  - Its objective combines plane coverage, a surrogate of reconstruction error, and a penalty on rays that would suffer [photon starvation](../glossary/p.md#photon-starvation).
  - It recovered laminar defects that a circular orbit missed; on a robot bench the planned poses showed no consistent gain.
- For [robotic CT](../glossary/r.md#robotic-ct) of large parts, the CAD model defines the collision-free space and inverse kinematics the reachable poses [Schnitzer et al. 2026](../sources/t/twin-robot-ct-maximum-reachability_schnitzer_2026.md).
  - With extra [degrees of freedom](../glossary/d.md#degrees-of-freedom) a 220° arc criterion was met at 66.3 % of 273 positions on a car body, against 43.6 % for the coupled baseline (simulation).
  - Its survey of objectives: shortest X-ray path, edge-informative directions, completeness, detectability, voxel-wise completeness.
- A thesis on [sparse-view CT](../glossary/s.md#sparse-view-ct) chooses the most informative projections from data simulated on the CAD model [Bussy 2024](../sources/c/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.md).
- Scanning a part in several orientations and combining the results is a separate route, on [Multi-scan fusion (stage M)](M-multi-scan-fusion.md) and [Experimental uncertainty routes](experimental-uncertainty-routes.md) [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md) [ISO/TS 15530-2](../sources/i/iso-ts-15530-2-multiple-orientations_iso_2026.md).

## Open-source tools

- Simulators: [gVXR](../software/gvxr.md) (BSD-3-Clause, from the package index), [GATE 10](../software/gate-opengate.md) (LGPL-3.0) on [Geant4](../software/geant4.md) (its own custom licence), [CTSimU toolbox](../software/ctsimu-toolbox.md) (Apache-2.0).
- Spectra and attenuation data: [SpekPy](../software/spekpy.md) (MIT), [xpecgen](../software/xpecgen.md) (GPL-3.0), [xraylib](../software/xraylib.md) (BSD-style), [XCal](../software/xcal.md) (BSD-3-Clause).
- [spektr 3.0](../software/spektr-3.0.md) has no licence file and is therefore not open source.
- No open code was found for orientation or trajectory optimisation.

## Uncertainty

- Planning produces no [uncertainty](../glossary/u.md#uncertainty) value of its own. It sets the conditions under which later contributors arise.
- The draft ISO acceptance test lets error limits grow with penetration length, for example in the form A + B·L + C·L_p [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md).
- Sources relate quality to material through penetration limits, a transmission threshold, material-dependent errors and [detectability limits](../glossary/d.md#detectability-limit) [Dewulf et al. 2022](../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) [Matsuzaki et al. 2015](../sources/m/material-dependent-xct-errors_matsuzaki_2015.md).
- Where the chain breaks: no source maps material and thickness to a confidence value carried to the result.

## Gaps and open questions

- Orientation for dimensional accuracy (path length, several materials) is known only from walled conference papers and a search snippet.
- Not read (walled or blocked): simulation-based planning of orientation, voltage and prefilter from a German institute; optimal imaging parameters and ray-casting pose prediction from a German university; workpiece-orientation criteria (two conference papers).
- Also not read: the original inspection performance map paper (Brierley et al. 2019), object-specific trajectory optimisation (Fischer et al. 2016), few-view robot CT, a robotic CT overview and hexapod trajectories.
- How radiographic voltage limits carry over to CT, where the path length changes with angle, is open.
- The search ran in English only; planning was not judged saturated.

## See also

- [Penetration limits and voltage selection](../topics/xray-physics-and-material-limits/penetration-limits-and-voltage-selection.md) — voltage charts, penetrable thickness and filter examples behind the choice of voltage.
- [X-ray tubes and spectrum models](../topics/xray-physics-and-material-limits/xray-tubes-and-spectrum-models.md) — how the tube makes its spectrum, and the spectrum models and tools.
- [Simulation tools for X-ray physics](../topics/xray-physics-and-material-limits/xray-simulation-tools.md) — the X-ray simulators that can try out a set-up before the scan.
- [stage B (projection correction)](B-projection-correction.md) — the first processing stage after the scan.
- [Simulation-based uncertainty](simulation-based-uncertainty.md) — the same simulators used to estimate uncertainty.
- [Data quality and limits (stage P)](P-data-quality.md) — contrast, transmission and detectability as checks on the data.
- [Scale correction (stage G)](G-scale-correction.md) — how the scan set-up affects the [voxel](../glossary/v.md#voxel) scale.

## Sources

- [Berger et al. 2010](../sources/x/xcom-photon-cross-sections_berger_2010.md) — XCOM: Photon Cross Sections Database (version 1.5), NIST Standard Reference Database 8 (XGAM)
- [Bussy 2024](../sources/c/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.md) — Integration of a priori data to optimise industrial X-ray tomographic reconstruction
- [Casaccia et al. 2024](../sources/c/ct-parameter-optimization-cnr-cfrp_casaccia_2024.md) — Design of an experimental approach based on the contrast-to-noise ratio measurement for X-ray computed tomography parameters optimization applied to a carbon …
- [CTSimU toolbox](../software/ctsimu-toolbox.md)
- [Dewulf et al. 2022](../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [GATE / OpenGATE](../software/gate-opengate.md)
- [Geant4](../software/geant4.md)
- [gVXR](../software/gvxr.md)
- [International Atomic Energy Agency 2015](../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md) — Guidelines on Training, Examination and Certification in Digital Industrial Radiology Testing (RT-D)
- [ISO/DIS 10360-11:2021](../sources/i/iso-dis-10360-11-preview_iso_2021.md) — ISO/DIS 10360-11:2021 — Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the …
- [ISO/TS 15530-2:2026](../sources/i/iso-ts-15530-2-multiple-orientations_iso_2026.md) — ISO/TS 15530-2:2026 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 2: Use of multiple workpiece orientations and calibrated simple …
- [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md) — Registration-based multi-orientation tomography
- [Li et al. 2025](../sources/x/xcal-model-based-spectral-calibration_li_2025.md) — XCal: model-based approach to X-ray CT spectral calibration
- [Matsuzaki et al. 2015](../sources/m/material-dependent-xct-errors_matsuzaki_2015.md) — 幾何形状計測用X線CTにおける試料材質由来の寸法測定誤差に関する研究 [Detecting measurement error caused by object material for dimensional X-ray CT]
- [Müller et al. 2021](../sources/p/prefilter-tube-voltage-optimisation-simulation_mueller_2021.md) — Methode zur Optimierung der Bildqualität mittels Simulation geeigneter Röntgenparameter
- [Ostrowska et al. 2024](../sources/c/ct-voltage-selection-material-density_ostrowska_2024.md) — A New Methodology for Selecting CT Scanning Parameters Depending on the Density of Materials
- [Poludniowski et al. 2021](../sources/s/spekpy-v2-toolkit-spectra_poludniowski_2021.md) — Technical Note: SpekPy v2.0 — a software toolkit for modeling x-ray tube spectra
- [Schneider & Maier 2026](../sources/s/soft-tuy-completeness-projection-selection_schneider_2026.md) — Soft Tuy-Completeness for Robust Projection Selection in Cone-Beam CT. arXiv:2605.24023 [cs.CV] (v1, 20 May 2026)
- [Schneider et al. 2026](../sources/g/gradient-trajectory-optimisation-sparse-view-cbct_schneider_2026.md) — Gradient-Based Trajectory Optimisation over Continuous Poses for Sparse-View Cone-Beam CT. arXiv:2610.09579 [cs.CV] (v1, 7 Oct 2026)
- [Schnitzer et al. 2026](../sources/t/twin-robot-ct-maximum-reachability_schnitzer_2026.md) — Pushing the boundaries of robotic computed tomography: automated twin-robot CT scan with maximum reachability
- [SpekPy](../software/spekpy.md)
- [spektr 3.0](../software/spektr-3.0.md)
- [Vidal et al. 2024](../sources/x/xray-simulation-gvxr-ct-setup_vidal_2024.md) — X-ray simulations with gVXR as a useful tool for education, data analysis, set-up of CT scans, and scanner development
- [XCal](../software/xcal.md)
- [xpecgen](../software/xpecgen.md)
- [xraylib](../software/xraylib.md)

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row A
- [areas/T09/digest.md](../../areas/T09/digest.md) — overview; topics 1 and 2; data levels per method; gaps; saturation; blocked leads
- [overviews/T12.md](../../overviews/T12.md) — § 2.1 row A and the "A:" source list; § 3.1 step 1; § 3.3 step 1; § 3.4 step 1; § 3.5 step 1; § 4.1 "Confidence scaling with material"; § 5.3 rows on planning; § 5.5; § 6
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T09 (A bearing)
- [areas/P0-08/digest.md](../../areas/P0-08/digest.md) — "Penetration limits"; the gap on CT voltage–thickness data
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; topic "Simulation and spectra"

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing data and build records](../topics/report-formats/additive-manufacturing-data-records.md)
- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [CT standards and performance verification](../topics/ct-standards-and-verification/README.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: I](../glossary/i.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: T](../glossary/t.md)
- [Material and defect coverage](../threads/material-and-defect-coverage.md)
- [Overview](../start/overview.md)
- [Penetration limits and voltage selection](../topics/xray-physics-and-material-limits/penetration-limits-and-voltage-selection.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Projection correction (stage B)](B-projection-correction.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Report and output formats](../topics/report-formats/README.md)
- [Scale correction (stage G)](G-scale-correction.md)
- [Simulation tools for X-ray physics](../topics/xray-physics-and-material-limits/xray-simulation-tools.md)
- [Simulation-based uncertainty](simulation-based-uncertainty.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [The processing pipeline](../start/pipeline.md)
- [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md)
- [X-ray tubes and spectrum models](../topics/xray-physics-and-material-limits/xray-tubes-and-spectrum-models.md)
<!-- referenced-by:end -->
