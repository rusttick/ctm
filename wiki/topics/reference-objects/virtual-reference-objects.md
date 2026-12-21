[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Virtual reference objects and digital records

# Virtual reference objects and digital records

A [reference object](../../glossary/r.md#reference-object) can also be a computer model: its geometry is known exactly, and a simulated scan of it shows what the CT chain does to that geometry.
This page covers such virtual objects, how the sources check them against reality, and the [machine-readable](../../glossary/m.md#machine-readable) certificates that carry the values of physical artefacts.

## In brief

- A virtual object has perfectly known features, but its results hold for a real scanner only if the simulation matches that scanner.
- One digital [porosity](../../glossary/p.md#porosity) twin simulated a cylinder with spherical pores at four levels of physical detail, then compared the result with a real sample.
- A German project builds digital replicas of real scanners from measurements made with physical artefacts: a hole grid, a [multi-sphere standard](../../glossary/m.md#multi-sphere-standard), wires and edges.
- A German guideline project will test whether a digital replica gives results compatible with the real measurement; it is not published.
- Several artefact designs were first tried only in simulation.
- Digital [calibration certificates](../../glossary/c.md#calibration-certificate) exist for [gauge blocks](../../glossary/g.md#gauge-block) and a [hole plate](../../glossary/h.md#hole-plate); no link from machine-readable certificates to CT reference objects was found.

## Virtual reference objects

- METAS and FAU built a [digital porosity twin](../../glossary/d.md#digital-twin) [Bircher et al. 2021](../../sources/t/traceable-porosity-digital-twins_bircher_2021.md):
  - a Ø3.8 mm cylinder with 1 % porosity of non-overlapping spherical pores, radii log-normal between 0.2 and 50 µm, generated through the Python interface of [FreeCAD](../../software/freecad-and-the-freecad-gdt-workbench.md);
  - scanned in a radiographic simulator under four levels of fidelity (point or Gaussian [focal spot](../../glossary/f.md#focal-spot), mono- or [polychromatic](../../glossary/p.md#polychromatic), ideal or noisy detector);
  - reconstructed at 2 µm voxels and analysed for [probability of detection](../../glossary/p.md#probability-of-detection) and for errors of equivalent radius and [sphericity](../../glossary/s.md#sphericity).
  - The smallest detectable radius was about 1.5 voxels (3 µm) with a point source and about the focal-spot width (4 µm) with a finite one.
  - A real electron-beam-melted sample with 476 [defects](../../glossary/d.md#defect) and 0.37 % porosity was compared with it.
  - Only spherical pores were modelled; the authors call for more complex defect shapes.
- Its motivation is the similarity the [substitution method](../../glossary/s.md#substitution-method) demands of a calibrated reference; numbers per scenario are on [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md).

## Objects first tried in simulation

- A bore-pair specimen for interface [structural resolution](../../glossary/s.md#structural-resolution) exists so far only as a simulated aluminium cylinder [Busch & Hausotte 2023](../../sources/i/interface-structural-resolution-simulation_busch_2023.md).
- The aperiodic frequency standard was simulated with 50 µm features before a coarse prototype was cut [Fleßner et al. 2014b](../../sources/s/structural-resolution-frequency-response_flessner_2014.md).
- NIST simulated sphere layouts by ray tracing to rank their sensitivity to 55 geometry errors [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md).
- A Japanese study simulated a calibrated hole plate at 160 kV polychromatic and 80 kV [monochromatic](../../glossary/m.md#monochromatic), with and without [scatter](../../glossary/s.md#scatter) [Matsuzaki et al. 2017](../../sources/b/bidirectional-measurement-material-xct_matsuzaki_2017.md).
- A Croatian thesis evaluated [uncertainty](../../glossary/u.md#uncertainty) by virtual CT plus Monte Carlo: 16–52 µm, against 6–34 µm by substitution (k = 2) [Horvatić Novak 2018](../../sources/c/ct-traceability-dimensional-metrology-thesis_horvaticnovak_2018.md).
- A European project tested its detail-sensitivity software in a virtual round robin on simulated data [SensMonCT II consortium 2026](../../sources/s/sensmonct2-publishable-summary_euramet_2026.md).

## Validating the virtual against the real

- A German research project characterises a real scanner to build its digital replica [Reuter et al. 2023](../../sources/c/ctsimu2-realistic-simulation_reuter_2023.md):
  - geometry with PTB's Invar hole-grid plate and a METAS glass-ceramic multi-sphere standard;
  - detector unsharpness with a [duplex-wire IQI](../../glossary/d.md#duplex-wire-iqi) near the detector, tilted 2–5°;
  - focal spot with a pinhole camera or a [JIMA](../../glossary/j.md#jima-chart) line mask; combined blur from a tungsten edge inclined 3°.
  - An earlier comparison is said to show that realistic simulation needs low-uncertainty parameters, a standard characterisation and a replica test.
- The planned guideline VDI/VDE 2630-2.3 is to test whether dimensional results of a digital replica agree with the real measurement [VDI/VDE 2630-2.3 (project)](../../sources/v/vdi-vde-2630-2-3-digital-twin-project_vdi.md).
  - It is stated as the second precondition, after basic software [qualification](../../glossary/q.md#qualification), for simulation-based uncertainty; issue is planned for 2027-08.
- A scenario file format can describe a real or virtual scan in full, including the object's materials by density and composition [WIPANO CTSimU Project 2023](../../sources/c/ctsimu-scenario-file-format_bam_2023.md).
  - Its worked example is a glass-ceramic tetrahedron with an aluminium frame, a tilted detector and a wobbling axis.
- Simulation as an uncertainty route is on [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md) and [Simulation, virtual instruments and software validation](../uncertainty-and-conformity/simulation-and-virtual-experiments.md).

## Digital records of physical artefacts

- A German good-practice [digital calibration certificate](../../glossary/d.md#digital-calibration-certificate) for gauge blocks restricts the general [schema](../../glossary/s.md#schema) and tags each result with agreed terms [Bartl et al. 2024](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md).
  - Results link to the calibrated item and to statements such as [traceability](../../glossary/t.md#traceability) to the SI; reference standards and their certificates are listed.
- A paper on archiving hole-plate calibration data as a digital certificate is recorded by title only, not read [Lin & Hsieh 2023](../../sources/c/cmm-hole-plate-dcc_lin_2023.md).
- BAM's [digital reference material document](../../glossary/d.md#digital-reference-material-document) carries reference-material property values, uncertainties and statements in XML [Prellwitz et al. 2025](../../sources/d/digital-reference-material-document_prellwitz_2025.md).
- A NIST pilot found the calibration-certificate schema unsuited to reference-material certificates [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md).
  - It separates batch certificates from per-unit ones and notes 150–200 certificate revisions a year.
- The record found no link between machine-readable certificates and CT reference objects or CT results ([AREAS.md](../../../AREAS.md), scope additions).
- Certificates as outputs are on [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md).

## Gaps and open questions

- Virtual and digital reference objects rest on one dedicated source; a separate search on them was proposed but not run.
- When a [virtual experiment](../../glossary/v.md#virtual-experiment) may stand in for a physical reference is open.
- How the values of a physical artefact reach a CT result in machine-readable form is not covered.

## See also

- [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md) — uncertainty by simulation.
- [Simulation tools for X-ray physics](../xray-physics-and-material-limits/xray-simulation-tools.md) — the simulators used.
- [Defect, porosity and fibre reference objects](defect-and-porosity-artefacts.md) — physical porosity artefacts.
- [Digital quality infrastructure](../digital-quality-infrastructure/README.md) — certificates and identifiers.

## Sources

- [Bartl et al. 2024](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md) — Instructions on how to use the DCC schema to create a digital calibration certificate for gauge blocks
- [Bircher et al. 2021](../../sources/t/traceable-porosity-digital-twins_bircher_2021.md) — High-resolution X-ray computed tomography for additive manufacturing: towards traceable porosity defect measurements using digital twins
- [Busch & Hausotte 2023](../../sources/i/interface-structural-resolution-simulation_busch_2023.md) — Simulation-based investigation of the metrological interface structural resolution capability of X-ray computed tomography scanners
- [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md) — DIGITAL NIST: An examination of the obstacles and opportunities in the digital transformation of NIST's reference materials
- [Fleßner et al. 2014b](../../sources/s/structural-resolution-frequency-response_flessner_2014.md) — Determination of metrological structural resolution of a CT system using the frequency response on surface structures
- [FreeCAD and the FreeCAD-GDT workbench](../../software/freecad-and-the-freecad-gdt-workbench.md)
- [Horvatić Novak 2018](../../sources/c/ct-traceability-dimensional-metrology-thesis_horvaticnovak_2018.md) — Uspostavljanje sljedivosti kod računalne tomografije u dimenzionalnom mjeriteljstvu [Establishing traceability of computed tomography in dimensional metrology]
- [Lin & Hsieh 2023](../../sources/c/cmm-hole-plate-dcc_lin_2023.md) — Geometric Error Parameterization of a CMM via Calibrated Hole Plate Archived Utilizing DCC Formatting
- [Matsuzaki et al. 2017](../../sources/b/bidirectional-measurement-material-xct_matsuzaki_2017.md) — A study of mechanism of bi-directional measurement influenced by material on dimensional measurement using X-ray CT. International Journal of Automation Technology …
- [Muralikrishnan et al. 2021a](../../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md) — ASME B89.4.23 performance evaluation tests and geometry errors in X-ray computed tomography systems
- [Prellwitz et al. 2025](../../sources/d/digital-reference-material-document_prellwitz_2025.md) — The Digital Reference Material Document: From Paper Certificates to Interoperable Data Objects in Digital Quality Infrastructure
- [Reuter et al. 2023](../../sources/c/ctsimu2-realistic-simulation_reuter_2023.md) — Introduction to "Realistic Simulation of real CT systems with a basic-qualified Simulation Software — CTSimU2"
- [SensMonCT II consortium 2026](../../sources/s/sensmonct2-publishable-summary_euramet_2026.md) — Publishable summary for 23NRM05 SensMonCT II — Advanced detail sensitivity monitoring by new concepts to improve the reliability of safety relevant products using …
- [VDI/VDE 2630 Blatt 2.3](../../sources/v/vdi-vde-2630-2-3-digital-twin-project_vdi.md) — VDI/VDE 2630 Blatt 2.3 — Bestimmung der Messunsicherheit durch Simulation — Qualifizierung von digitalen Nachbildungen von CT-Simulationen / Qualification of digital …
- [WIPANO CTSimU Project 2023](../../sources/c/ctsimu-scenario-file-format_bam_2023.md) — CTSimU Scenario Descriptions — a data format specification in JSON, version 1.2 (2023-09-05)

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 "Porosity and defect artefacts" (virtual twins), gaps (virtual / digital reference objects); L2 "Task-specific / uncertainty"
- [overviews/P0.md](../../../overviews/P0.md) — § 3.3 (virtual / digital reference objects); § 4 track T01 and the disposition of merged proposal P0-17
- [AREAS.md](../../../AREAS.md) — proposed P0-17; scope additions from B3 (artefact certificates)

<!-- referenced-by:start -->
## Referenced by

- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md)
- [Defect, porosity and fibre reference objects](defect-and-porosity-artefacts.md)
- [Families of reference objects](reference-object-families.md)
- [How reference objects are calibrated](calibrating-reference-objects.md)
- [Reference objects and calibration artefacts](README.md)
- [Simulation, virtual instruments and software validation](../uncertainty-and-conformity/simulation-and-virtual-experiments.md)
<!-- referenced-by:end -->
