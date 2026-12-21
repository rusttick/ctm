[Home](../README.md) › [Stages](README.md) › [E — Volume artefact correction](E-volume-artefact-correction.md) › Beam-hardening correction and material data

# Beam-hardening correction and material data

An X-ray tube sends a mix of photon energies, and the part absorbs the low energies first, so the beam "hardens" along its path and the CT volume shows cupping, streaks and shifted edges.
This page gathers the corrections that model this error with the help of a first reconstruction, how they were compared, and the material data such models need.

## In brief

- [Beam hardening](../glossary/b.md#beam-hardening) makes attenuation grow less than linearly with thickness; a review lists the correction families used in industrial CT.
- [Reprojection-based beam-hardening correction](../glossary/r.md#reprojection-based-beam-hardening-correction) segments a first reconstruction into materials, simulates the [polychromatic](../glossary/p.md#polychromatic) error and removes it. It needs the [projections](../glossary/p.md#projection), except in one image-domain variant.
- A thesis compared four families on industrial [phantoms](../glossary/p.md#phantom); each reduced some artefacts and had drawbacks that the thesis states.
- A calibrated multi-material [reference object](../glossary/r.md#reference-object) serves as a benchmark on dimensional [measurands](../glossary/m.md#measurand).
- Learned methods are few; one estimates beam-hardening parameters for single-material additive parts.
- Models need per-material [attenuation coefficients](../glossary/a.md#attenuation-coefficient) and densities. Open tables cover elements, compounds and about 410 materials, but not several common engineering materials.

## Physics and correction families

- Low-energy photons are absorbed first, so the mean energy rises with path length; homogeneous parts show [cupping](../glossary/c.md#cupping) and [streaks](../glossary/s.md#streak-artefact) [Ahmed & Song 2018](../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md).
- The review lists these families: physical prefiltration, single-material [beam-hardening linearisation](../glossary/b.md#beam-hardening-linearisation), a [bimodal energy model](../glossary/b.md#bimodal-energy-model), a post-reconstruction polynomial, and two-material sequential correction.
  Further: [iterative polychromatic reconstruction](../glossary/p.md#polyenergetic-reconstruction), [segmentation](../glossary/s.md#segmentation) and reprojection, step-wedge multi-material linearisation, and Monte Carlo-based approaches [Ahmed & Song 2018](../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md).
- The authors note that multi-material correction without prior knowledge of [spectrum](../glossary/x.md#x-ray-spectrum) or materials remains open.
- Linearisation on the projections is on [Projection correction (stage B)](B-projection-correction.md); spectrum models inside the reconstruction are on [Reconstruction (stage D)](D-reconstruction.md).

## Reprojection-based correction

- Unknown spectrum and materials, estimated from the scan itself [Van Gompel et al. 2011](../sources/i/iterative-beam-hardening-correction-ct_vangompel_2011.md):
  - The object is segmented into a few materials (thresholds, with a k-means start).
  - The spectrum (a few energy bins) and the relative attenuation of each material are fitted so that a simulated polychromatic [sinogram](../glossary/s.md#sinogram) matches the measured one.
  - Three variants: a gradient-based reconstruction, an update based on [filtered back-projection](../glossary/f.md#filtered-back-projection), and an iterative sinogram precorrection.
  - On real three-material phantoms (high and low contrast) and simulated clinical data, all three reduced cupping, also from a poor first segmentation (qualitative).
  - The gradient variant is expensive; the FBP-based one has no convergence guarantee; few distinguishable materials are assumed.
- A regression model in the Joseph-Spital framework for dual- and multi-material parts [Cao et al. 2019](../sources/m/multi-material-beam-hardening-segmentation_cao_2019.md):
  - Polychromatic against [monochromatic](../glossary/m.md#monochromatic) projection values are simulated over the path lengths of each material, and a regression model replaces the lookup table.
  - The path length of the dense material along each ray is traced through a first reconstruction; projections are corrected and reconstructed again.
  - Performance was comparable with the conventional method at 0.6 % of its memory.
  - Simulated hole-radius offsets: largest about 10 µm uncorrected against under 3 µm corrected; under 2 µm in a four-material simulation.
  - Experiments: a steel-in-nylon rod phantom (240 kVp, peak [tube voltage](../glossary/t.md#tube-voltage)) and the aluminium–titanium hole cube of PTB, the German [national metrology institute](../glossary/n.md#national-metrology-institute) (200 kVp), on laboratory [cone-beam](../glossary/c.md#cone-beam) systems.
  - It needs a spectrum model and the material identities; no public code.
- A variant that also works on the volume alone [Zhao et al. 2018](../sources/m/multi-material-beam-hardening-correction-ct_zhao_2018.md):
  - The uncorrected volume is segmented into a few components and reprojected twice: with an estimated polychromatic spectrum and with one energy.
  - The scaled difference is added to the projections, or reconstructed as an artefact image and added to the volume ([image domain](../glossary/i.md#image-domain) version).
  - The spectrum is estimated from the data with a small set of model spectra; attenuation values come from NIST tables.
  - Tested with attenuation values scaled to 90 % and 110 %. It reduced cupping and streaks and restored grey-value accuracy.
  - Medical scanner at 80 kVp: an acrylic cylinder with aluminium and water inserts, and animal data.

## Linearisation with path lengths from the volume

- Crossing dark bands between the holes of a titanium ring combine into regular [hole artefacts](../glossary/h.md#hole-artefact) in its cavity, which can be mistaken for real features [Chen et al. 2016](../sources/b/beam-hardening-new-manifestation-correction_chen_2016.md).
  - Phantom: titanium alloy ring, outer diameter 25 mm, inner 15 mm, eight 3 mm holes; 95 kV, 0.16 mm [voxel](../glossary/v.md#voxel).
  - A third-order polynomial fit of the projection value to path length, with path lengths from the thresholded first volume, suppressed the effect.
  - Hole shape became more regular (qualitative). The coefficients are specific to the scan and the object; one phantom only.

## Comparing the families

- A thesis compared linearisation, segmentation-based multi-material linearisation, [dual energy](../glossary/d.md#dual-energy-ct) and iterative correction [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md).
  - Measures: [contrast-to-noise ratio](../glossary/c.md#contrast-to-noise-ratio), the 10 % point of the [modulation transfer function](../glossary/m.md#modulation-transfer-function), a streak index, a cupping index and dimensional offsets.
  - Linearisation reduced artefacts only near the dense material.
  - Segmentation-based correction reduced artefacts of both materials and improved dimensional accuracy, but lowered low-contrast visibility.
  - Dual energy removed artefacts and improved both, but was the most sensitive to a wrong spectrum; the segmentation-based method was the least sensitive.
  - [Iterative methods](../glossary/i.md#iterative-reconstruction) removed streaks but needed much more memory, could alias near edges and gave weaker dimensional accuracy.
  - Dual-energy and iterative variants were impractical for large data sets (e.g. 2000 × 2000 × 3600 voxels, 16 bit).
  - The spectrum was estimated from [step wedge](../glossary/s.md#step-wedge) transmissions with an estimator that tolerates [scatter](../glossary/s.md#scatter).
- The PTB [multi-material hole cube](../glossary/m.md#multi-material-hole-cube) was used to test two empirical corrections on lengths [Reiter et al. 2019](../sources/b/beam-hardening-multi-material-reference_reiter_2018.md).
  - The 30 mm cube has halves of aluminium EN AW 5083 and Ti6Al4V; [voxel size](../glossary/v.md#voxel-size) about 31.7 µm.
  - [Empirical cupping correction](../glossary/e.md#empirical-cupping-correction) reduced the extreme multi-material length errors by more than a factor of 4.
  - [Empirical dual-energy calibration](../glossary/e.md#empirical-dual-energy-calibration) made [grey values](../glossary/g.md#grey-value) more even but gave a slightly larger total error range, owing to noise.
  - Aluminium with titanium is a moderate pair; steel or tungsten with plastic was not covered.
- In a simulated steel pin in a steel [step cylinder](../glossary/s.md#step-cylinder), the diameter step was about 2.5 µm with no correction, 3.5 µm over-corrected and near zero when optimised [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md).

## Learned correction

- A two-stage workflow for laser powder-bed parts [Rahman et al. 2023](../sources/d/deep-learning-workflow-accelerated-industrial-xct_rahman_2023.md):
  - A network maps a projection value and an estimated path length to the three parameters of a two-energy model; it is trained on [synthetic training data](../glossary/s.md#synthetic-training-data) only.
  - Path lengths come from an [Otsu](../glossary/o.md#otsu-method)-segmented [FDK](../glossary/f.md#fdk-algorithm) volume, [forward-projected](../glossary/f.md#forward-projection); averaged parameters give a linearisation polynomial.
  - A [U-Net](../glossary/u.md#u-net) then maps a [sparse-view](../glossary/s.md#sparse-view-ct) volume to one like a [model-based reconstruction](../glossary/m.md#model-based-iterative-reconstruction).
  - Parts in steel, aluminium, Inconel, AlCe and NiCo; stated to generalise across alloys without retraining (qualitative). Single-material parts only.
- The thesis above also builds a neural-network pipeline that synthesises a pseudo-monochromatic image, trained on simulated data [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md).
- A review of medical cone-beam CT finds learned beam-hardening studies scarce compared with scatter and metal [Amirian et al. 2024](../sources/a/artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024.md).

## Material composition and attenuation data

- XCOM computes attenuation for any element, compound or mixture from 1 keV to 100 GeV [Berger et al. 2010](../sources/x/xcom-photon-cross-sections_berger_2010.md).
  - Compound values are mass-weighted sums of element values (the [mixture rule](../glossary/m.md#mixture-rule)); molecular and solid-state effects near [absorption edges](../glossary/a.md#absorption-edge) are not modelled.
- NIST tables give [mass attenuation coefficients](../glossary/a.md#attenuation-coefficient) for elements Z = 1–92 and 48 substances, 1 keV–20 MeV, with densities and compositions
  [Hubbell & Seltzer 2004](../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md).
- A public-domain compendium lists density and elemental composition ([weight and atom fractions](../glossary/m.md#mass-fraction)) for about 410 materials [Detwiler et al. 2021](../sources/m/material-composition-compendium-radiation-transport_detwiler_2021.md).
  - Among them: aluminium alloys (2024, 3003, 6061, 7075 and others), stainless steels, Inconel 600/625/718, nylons, PET, polyethylene, detector crystals and building materials.
  - Values are nominal, without [uncertainty](../glossary/m.md#measurement-uncertainty); variation in practice is expected. Coverage of carbon-fibre composites is not apparent.
- Densities of specific test materials appear in dimensional studies: polymer spheres from 0.87 g/cm³ (PP) to 2.16 g/cm³ (PTFE) [Gallardo et al. 2024](../sources/m/metal-polymer-material-density-xct_gallardo_2024.md).
- One laboratory set its tube voltage from sample density over 0.661–8.429 g/cm³ [Ostrowska et al. 2024](../sources/c/ct-voltage-selection-material-density_ostrowska_2024.md).
- Spectrum models and estimators are open: [SpekPy](../software/spekpy.md) (MIT) and [XCal](../software/xcal.md) (BSD-3-Clause).

## Gaps and open questions

- No open composition table for Ti-6Al-4V, AlSi10Mg, PEEK, carbon-fibre lay-ups (fibre and matrix densities, fibre fraction), filled polymers, or density that depends on the additive process.
- A 2026 study on the attenuation of printed polymers, which reports that it varies with additives and must be measured, was walled and not read.
- No source gives the [uncertainty](../glossary/u.md#uncertainty) of composition or density values for CT use.
- Learned beam-hardening correction for multi-material industrial parts: the relevant papers were on NDT.net and not read.
- Open: whether a finished volume carries enough information for reprojection correction without projections (see [Volume artefact correction (stage E)](E-volume-artefact-correction.md)).

## See also

- [Volume artefact correction (stage E)](E-volume-artefact-correction.md) — the parent stage page.
- [Projection correction (stage B)](B-projection-correction.md) — linearisation and spectrum estimation on the projections.
- [Surface determination (stage I)](I-surface-determination.md) — how [beam-hardening correction](../glossary/b.md#beam-hardening-correction) shifts the measured edge.
- [Artefacts for material influence and multi-material parts](../topics/reference-objects/material-influence-artefacts.md) — the multi-material hole cube and other artefacts for material influence.
- [Beam hardening: physics and artefacts](../topics/xray-physics-and-material-limits/beam-hardening-physics.md) — why polychromatic data are nonlinear, and the artefacts this causes.
- [Estimating the effective spectrum from tube data and transmission measurements](../topics/xray-physics-and-material-limits/spectrum-estimation-from-transmission.md) — estimating the effective spectrum that model-based corrections need.
- [X-ray attenuation and interaction data](../topics/xray-physics-and-material-limits/xray-attenuation-and-interactions.md) — the public attenuation tables and their accuracy.
- [Material and defect coverage](../threads/material-and-defect-coverage.md) — material classes against what the research holds.

## Sources

- [Ahmed & Song 2018](../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md) — A Review of Common Beam Hardening Correction Methods for Industrial X-ray Computed Tomography
- [Amirian et al. 2024](../sources/a/artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024.md) — Artifact Reduction in 3D and 4D Cone-beam Computed Tomography Images with Deep Learning - A Review
- [Berger et al. 2010](../sources/x/xcom-photon-cross-sections_berger_2010.md) — XCOM: Photon Cross Sections Database (version 1.5), NIST Standard Reference Database 8 (XGAM)
- [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md) — Development of Beam Hardening Correction Algorithms for Industrial Computed Tomography
- [Cao et al. 2019](../sources/m/multi-material-beam-hardening-segmentation_cao_2019.md) — An improved segmentation method for multi-material beam hardening correction in industrial X-ray computed tomography
- [Chen et al. 2016](../sources/b/beam-hardening-new-manifestation-correction_chen_2016.md) — 硬化伪影的新型表现形式及其校正 [Form and correction of a new type of artifact induced by beam hardening]
- [Detwiler et al. 2021](../sources/m/material-composition-compendium-radiation-transport_detwiler_2021.md) — Compendium of Material Composition Data for Radiation Transport Modeling, PNNL-15870 Rev
- [Gallardo et al. 2024](../sources/m/metal-polymer-material-density-xct_gallardo_2024.md) — On the effect of material density in dimensional evaluations by X-ray computed tomography of metal-polymer multi-material parts
- [Hubbell & Seltzer 2004](../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md) — Hubbell, J.H.; Seltzer, S.M. (2004, v1.4; first issued 1995 as NISTIR 5632). Tables of X-Ray Mass Attenuation Coefficients and Mass Energy-Absorption Coefficien
- [Ostrowska et al. 2024](../sources/c/ct-voltage-selection-material-density_ostrowska_2024.md) — A New Methodology for Selecting CT Scanning Parameters Depending on the Density of Materials
- [Rahman et al. 2023](../sources/d/deep-learning-workflow-accelerated-industrial-xct_rahman_2023.md) — Deep learning based workflow for accelerated industrial X-ray computed tomography
- [Reiter et al. 2019](../sources/b/beam-hardening-multi-material-reference_reiter_2018.md) — Case study of empirical beam hardening correction methods for dimensional X-ray computed tomography using a dedicated multi-material reference standard
- [SpekPy](../software/spekpy.md)
- [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md) — Simulation-aided investigation of beam hardening induced errors in CT dimensional metrology
- [Van Gompel et al. 2011](../sources/i/iterative-beam-hardening-correction-ct_vangompel_2011.md) — Iterative correction of beam hardening artifacts in CT. Medical Physics 38(S1):S36-S49
- [XCal](../software/xcal.md)
- [Zhao et al. 2018](../sources/m/multi-material-beam-hardening-correction-ct_zhao_2018.md) — Multi-materials beam hardening artifacts correction for computed tomography (CT) based on X-ray spectrum estimation

## Built from

- [areas/T03/digest.md](../../areas/T03/digest.md) — topics 1 and 10; gaps; open questions; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 2.2 "E:" source list; § 4.3 (material data); § 5.2 "Materials"; § 5.5 item from T03
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T03 (absorbed P0-15); § 5.1 block T03

<!-- referenced-by:start -->
## Referenced by

- [Beam hardening: physics and artefacts](../topics/xray-physics-and-material-limits/beam-hardening-physics.md)
- [Estimating the effective spectrum from tube data and transmission measurements](../topics/xray-physics-and-material-limits/spectrum-estimation-from-transmission.md)
- [Glossary: A](../glossary/a.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: H](../glossary/h.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Material and defect coverage](../threads/material-and-defect-coverage.md)
- [Processing stages](README.md)
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md)
- [X-ray attenuation and interaction data](../topics/xray-physics-and-material-limits/xray-attenuation-and-interactions.md)
<!-- referenced-by:end -->
