[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › High-energy (MeV) CT

# High-energy (MeV) CT

Parts too thick or dense for X-ray tubes, such as large steel components, are scanned with electron [linear accelerators](../../glossary/l.md#linear-accelerator) or [betatrons](../../glossary/b.md#betatron) that produce photons of several MeV.
At these energies the physics changes: [Compton scattering](../../glossary/c.md#compton-scattering) and [pair production](../../glossary/p.md#pair-production) dominate, [scatter](../../glossary/s.md#scatter) is strong and forward-directed, and detectors absorb little of the beam, so [resolution](../../glossary/r.md#resolution) and contrast are much poorer than in micro-CT.

## In brief

- Linac CT has reached steel chords of about 280 mm; surveyed systems resolve around 500 µm.
- Compton scattering dominates from about 0.5 to 4 MeV, and pair production adds 511 keV annihilation photons.
- Scatter grows with transmission length and comes from both object and detector.
- Detector efficiency is low; filters in front of the detector improved contrast and cupping in one 6 MeV study.
- Flat panels were strongly veiled behind 200 mm of steel; a lens-coupled [scintillator](../../glossary/s.md#scintillator) detector resolved a 0.3 mm slot there.
- Linac [focal spots](../../glossary/f.md#focal-spot) in the sources range from about 390 µm to about 2 mm, and the standard sheet method gave poorly repeatable results.
- Material discrimination at MeV is fundamentally limited; see [Material discrimination, dual energy and photon counting](material-discrimination-and-spectral-detection.md).

## Physics at MeV energies

- Compton and pair production dominate at a few MeV [Naydenov et al. 2005](../../sources/m/multi-energy-radiography-theory_naydenov_2005.md) [Maulin 2022](../../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md).
- Forward-peaked Compton scatter raises the chance that scattered photons reach the detector; above 1.022 MeV pair production adds annihilation photons [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md).
- Photonuclear absorption, left out of the attenuation tables, contributes up to about 5–10 % in a narrow band within 5–40 MeV [Hubbell & Seltzer 2004](../../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md).
- At MeV energies μ varies little with energy, which weakens [beam hardening](../../glossary/b.md#beam-hardening) [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md).

## What has been done

- 9 MeV fan-beam CT of steel pressure-vessel blocks found all planar and volumetric flaws in four of five blocks; two cracks of about 0.45 × 0.15 inch were missed in the fifth [House et al. 1996](../../sources/h/high-energy-ct-heavy-section-blocks_house_1996.md).
  - Detection confidence was stated as 75 % for planar and above 99 % for volumetric flaws.
  - Source spot 0.06 inch (about 1.5 mm); slice thickness about 1 mm.
- A French thesis surveyed eight high-energy CT systems from 600 kV to 21 MeV and intercompared several with one steel [phantom](../../glossary/p.md#phantom) [Maulin 2022](../../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md):
  - surveyed systems resolve around 500 µm; the best intercompared system (6 MeV linac with flat panel) about 350 µm;
  - after upgrade, about 350 µm (lens-coupled scintillator) and 310 µm (flat panel) on 50 mm steel;
  - behind 200 mm steel the flat panel was strongly veiled by its internal scatter; the lens-coupled detector resolved a 0.3 mm slot and a 2 mm hole.
- Thickness-adapted scatter kernels were applied to 9 MeV cone-beam CT of a drum of about 400 mm with steel bars, reducing cupping [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md).

## Blur budget

- Total MTF is the product of source, scintillator, optics and sensor MTFs [Maulin 2022](../../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md).
- Simulated scintillator resolution (60–63 µm) was far from the measured 260–410 µm, attributed to simplified scintillator modelling.
- Deblurring reached 150–250 µm on 50 mm steel, with noise amplification and artefacts.

## Scatter and detectors at MeV

- At 6 MeV with a Gd2O2S flat panel, strong single and multiple scatter and low, energy-dependent detector efficiency gave heavy [cupping](../../glossary/c.md#cupping) and contrast loss in steel [von Deschwanden et al. 2021](../../sources/m/mev-cbct-contrast-cupping-hardware_vondeschwanden_2021.md):
  - the [scatter-to-primary ratio](../../glossary/s.md#scatter-to-primary-ratio) grew with step diameter (40–220 mm);
  - filters in front of the detector improved the signal more than the same filters at the source; 2 mm lead gave the largest contrast gain, 5 mm copper the strongest cupping reduction;
  - the filters add blur through their own scatter, not yet quantified.
- The thesis behind that study, on image degradation in MeV cone-beam CT, was not readable [Stritt 2017](../../sources/m/mev-cbct-image-degradation_stritt_2017.md).
- Scatter at 6 MeV comes increasingly from inside the detector [Bhatia 2016](../../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md).
- Scintillator thickness trades absorption, light yield and blur [Maulin 2022](../../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md).
- A design study for 9 MeV cargo inspection simulated thick CdWO4 crystals: about 15–20 mm suited low reflectance and 25–30 mm high reflectance [Lim et al. 2020](../../sources/c/cdwo4-scintillator-thickness-high-energy-detector_lim_2020.md). Only the abstract was read.
- Flat-panel radiation hardness at MeV is a stated concern [Maulin 2022](../../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md).

## Source spot and image-quality tests

- Linac spots: about 390 µm FWHM in one adjustable research linac, about 1.5 mm for commercial linacs according to the same author [Maulin 2022](../../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md); 2.10 mm by slit scan on a 9 MeV CT linac [Song et al. 2023](../../sources/l/linac-focal-spot-slit-scan-high-energy-ct_song_2023.md).
- Measurement methods are on [Measuring the focal spot](focal-spot-measurement.md).
- Duplex-wire indicators may give unsatisfactory results in the MV range [ISO 19232-5:2018](../../sources/i/iso-19232-5-duplex-wire-unsharpness_iso_2018.md).
- A duplex-plate indicator of tungsten plate pairs was proposed for energies above 1 MeV and steel above 25 mm, where wires give too little contrast [Ewert et al. 2022a](../../sources/d/duplex-plate-iqi-high-energy-radiography_ewert_2022.md).

## Tools named

- Simulations used [Geant4](../../software/geant4.md) [von Deschwanden et al. 2021](../../sources/m/mev-cbct-contrast-cupping-hardware_vondeschwanden_2021.md), MCNP6 for kernels [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md), and MCNP6 with DETECT2000 for light transport [Lim et al. 2020](../../sources/c/cdwo4-scintillator-thickness-high-energy-detector_lim_2020.md).
- Reconstruction used the open [RTK](../../software/rtk.md) toolkit (Apache-2.0) [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md).

## Gaps and open questions

- High-energy detector efficiency data beyond simulations.
- [Reference objects](../../glossary/r.md#reference-object) for heavy metals and MeV dimensional CT are few; see [Reference objects for high-energy CT and dense parts](../reference-objects/high-energy-and-dense-part-artefacts.md).
- No readable source reports dimensional [uncertainty](../../glossary/u.md#uncertainty) for MeV CT.

## See also

- [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md) — where tubes stop and accelerators start.
- [Scatter physics](scatter-physics.md) — scatter at lower energies.
- [Material discrimination, dual energy and photon counting](material-discrimination-and-spectral-detection.md) — dual energy at MeV.
- [Scatter estimation and correction](../../stages/scatter-estimation-and-correction.md) — the kernel methods used at MeV.

## Sources

- [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md) — A Review of Common Beam Hardening Correction Methods for Industrial X-ray Computed Tomography
- [Bhatia 2016](../../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md) — Scattering correction in cone beam tomography using continuously thickness-adapted kernels
- [Ewert et al. 2022a](../../sources/d/duplex-plate-iqi-high-energy-radiography_ewert_2022.md) — Neue Testkörper zur Messung der Basisortsauflösung und Unschärfe sowie für die Brennfleckmessung in der Hochenergie-Radiographie [New test bodies for measuring basic …
- [Geant4](../../software/geant4.md)
- [House et al. 1996](../../sources/h/high-energy-ct-heavy-section-blocks_house_1996.md) — Visualization of flaws within heavy section ultrasonic test blocks using high energy computed tomography
- [Hubbell & Seltzer 2004](../../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md) — Hubbell, J.H.; Seltzer, S.M. (2004, v1.4; first issued 1995 as NISTIR 5632). Tables of X-Ray Mass Attenuation Coefficients and Mass Energy-Absorption Coefficien
- [ISO 19232-5:2018](../../sources/i/iso-19232-5-duplex-wire-unsharpness_iso_2018.md) — ISO 19232-5:2018 — EN ISO 19232-5:2018 Non-destructive testing — Image quality of radiographs — Part 5: Determination of the image unsharpness and basic spatial …
- [Lim et al. 2020](../../sources/c/cdwo4-scintillator-thickness-high-energy-detector_lim_2020.md) — 고에너지 X-선 영상검출을 위한 CdWO4 섬광체 두께와 반사체의 반사율 변화에 따른 광 수집량의 변화
- [Maulin 2022](../../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md) — Développement d'un système d'imagerie haute énergie et haute résolution
- [Naydenov et al. 2005](../../sources/m/multi-energy-radiography-theory_naydenov_2005.md) — Multi-Energy Radiography Against Terrorism
- [RTK](../../software/rtk.md)
- [Song et al. 2023](../../sources/l/linac-focal-spot-slit-scan-high-energy-ct_song_2023.md) — 高能工业CT电子直线加速器焦点测量方法与装置研制
- [Stritt 2017](../../sources/m/mev-cbct-image-degradation_stritt_2017.md) — Assessment and Correction of Image Degradation in MeV Cone Beam Computed Tomography
- [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md) — Evaluation of a scattering correction method for high energy tomography
- [von Deschwanden et al. 2021](../../sources/m/mev-cbct-contrast-cupping-hardware_vondeschwanden_2021.md) — Hardware based contrast enhancement and cupping reduction in industrial MeV Cone Beam Computed Tomography

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topic "Scatter" (MeV items) and "Penetration limits" (MeV examples); language-sweep additions "High-energy (MeV) CT"; gaps (high-energy detector efficiency)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08 (high-energy cluster); § 4 track T03

<!-- referenced-by:start -->
## Referenced by

- [Forging, rolling and extrusion defects](../defects-by-material-and-process/forging-rolling-and-extrusion-defects.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: P](../../glossary/p.md)
- [Material and defect coverage](../../threads/material-and-defect-coverage.md)
- [Material discrimination, dual energy and photon counting](material-discrimination-and-spectral-detection.md)
- [Penetration limits and voltage selection](penetration-limits-and-voltage-selection.md)
- [Reference objects for high-energy CT and dense parts](../reference-objects/high-energy-and-dense-part-artefacts.md)
- [Scatter estimation and correction](../../stages/scatter-estimation-and-correction.md)
- [Scatter physics](scatter-physics.md)
- [X-ray detector physics](xray-detector-physics.md)
- [X-ray physics and material limits](README.md)
<!-- referenced-by:end -->
