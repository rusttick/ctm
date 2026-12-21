[Home](../README.md) › [Stages](README.md) › [B — Projection correction](B-projection-correction.md) › Scatter estimation and correction

# Scatter estimation and correction

Some X-ray photons change direction inside the part, the cabinet or the detector and still reach the detector, adding a smooth background to every [projection](../glossary/p.md#projection).
This [scatter](../glossary/s.md#scatter) lowers contrast, causes [cupping](../glossary/c.md#cupping) and streaks and blurs edges, so it is estimated and subtracted before or during reconstruction.

## In brief

- Industrial scans of dense parts at high voltage have much more scatter than medical scans; detector-internal scatter can be a large share.
- [Scatter kernel superposition](../glossary/s.md#scatter-kernel-superposition) models scatter as blur kernels added up over the projection.
- Learned methods estimate scatter from the projection and a first reconstruction; their training data are simulated.
- Scatter can also be modelled inside an iterative polyenergetic reconstruction.
- Hardware routes (anti-scatter grids, [beam stops](../glossary/b.md#beam-stop-array), [air gaps](../glossary/a.md#air-gap)) measure or block scatter at the cost of extra scans or flux.
- Correction methods are mostly medical; the industrial sources here measure physics or apply kernels.

## Physics and measurement

- At 450 kV on dense metal, Compton scatter dominates [Lifton et al. 2025](../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md).
  - A printed tungsten [anti-scatter grid](../glossary/a.md#anti-scatter-grid) (ratio 15:1) in front of the panel raised the [contrast-to-noise ratio](../glossary/c.md#contrast-to-noise-ratio) by 14.5 % (CoCr part) and 61.5 % (IN718 part).
  - Signal behind the grid frame was not zero; the authors attribute it to [veiling glare](../glossary/v.md#veiling-glare) in the [scintillator](../glossary/s.md#scintillator) and model it separately.
  - The grid needs a second scan and causes rings if left in; drift between the two scans can misalign them.
- A Monte Carlo study shows how the [scatter-to-primary ratio](../glossary/s.md#scatter-to-primary-ratio) changes with material, voltage and position on the projection [Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md).
  - More scattered photons reached the detector at higher voltage and for lighter materials; for iron the scatter pattern followed the object shape.
  - In [defect](../glossary/d.md#defect) detection, scatter changed the detectable size by under 5 % in most cases and by up to about 15 % (about 0.4 mm) where the ratio lay between 1 and 5.
  - The detector was ideal: no detector scatter, gain or electronic noise.
- A thesis on industrial cone-beam CT from hundreds of kV to 6 MeV separates object scatter from detector scatter [Bhatia 2016](../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md).
  - Detector scatter was a major part of the total in the cases studied; correcting object scatter alone was then insufficient (as stated).
  - Under Compton dominance the kernels depend on [electron density](../glossary/e.md#electron-density), so equivalent thicknesses can be used across materials.
  - It reports from the literature that an air gap reduced the ratio by a factor of 2–6.
- At 9 MeV, [pair production](../glossary/p.md#pair-production) adds 511 keV photons to the scatter [Tisseur et al. 2018](../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md).
  - Thickness-adapted kernels simulated in MCNP6 reduced cupping in a large drum (qualitative); reconstruction used the open [RTK](../software/rtk.md).

## Correction methods

### Kernel superposition

- For a two-source micro-focus system, total scatter is split into ambient (cabinet), cross-scatter between the beams, and forward scatter [Sun et al. 2025](../sources/s/scatter-correction-microfocus-dual-source_sun_2025.md).
  - Ambient scatter measured on the authors' own system reached over 60 % of the single-source projection intensity.
  - In a [Monte Carlo simulation](../glossary/m.md#monte-carlo-simulation) [phantom](../glossary/p.md#phantom) the scatter-weighted error was 1.32 %, against 12.99 % for a compared method.
  - The ambient term must be measured per system; the geometry is specific to two sources.
- Thickness-adapted kernels with a four-Gaussian shape separate object and detector parts [Bhatia 2016](../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md).

### Blind deconvolution

- The scatter kernel is estimated from the contaminated projection itself, and the projection is deconvolved with it [Xie & Yan 2016](../sources/s/scatter-correction-regularized-deconvolution-cbct_xie_2016.md).
  - A scatter artefact index fell from 12.930 to 2.133 (the authors' own metric) on medical phantom data; one kernel is assumed.

### Learned estimation

- Two networks estimate the scatter in each projection from the measured projection and an initial reconstruction [Iskender & Bresler 2021](../sources/s/scatter-correction-physics-inspired-deep-learning_iskender_2021.md).
  - Network structure and loss follow a slice-by-slice scatter blur model; parallel and [cone beam](../glossary/c.md#cone-beam) are covered.
  - Training data are Monte Carlo simulations of voxelised phantoms; transfer to real data was not tested.
  - The paper reviews the families: Monte Carlo, transport solvers, kernels, hardware and learned methods.
  - It needs a first-pass volume, so it uses an intermediate like [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) besides the projections.

### Scatter inside the reconstruction

- A polyenergetic convolution scatter model is updated at each iteration of a [polyenergetic reconstruction](../glossary/p.md#polyenergetic-reconstruction) instead of being computed once beforehand
  [Mason et al. 2018](../sources/p/polyenergetic-scatter-model-fusion-cbct_mason_2018.md).
  - A beam-stop-array estimate was one comparison method; the fused model gave better density estimates in the authors' tests (no numbers recorded).
  - Medical energy range and phantoms; kernel parameters are needed per system.
- A known background term for scatter also enters one statistical reconstruction model [Elbakri & Fessler 2002](../sources/p/polyenergetic-statistical-reconstruction_elbakri_2002.md).

## Open-source tools

- [RTK](../software/rtk.md) (Apache-2.0): scatter-glare correction and a further scatter correction. [LEAP](../software/leap.md) (MIT): scatter correction.
- The sources above state no public code. [gVXR](../software/gvxr.md) and [Geant4](../software/geant4.md) simulate scatter but were not studied as correction tools.

## Gaps and open questions

- Not read (paywalled or blocked): a two-part scatter correction review (Rührnschopf & Klingenbeck 2011); an industrial cone-beam scatter study with a transport solver (Shiroma);
  a Chinese review (Zhang 2009); Lifton's 2015 thesis.
- No source attaches an [uncertainty](../glossary/u.md#uncertainty) to a scatter estimate; one concept paper names it as a possible extension [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md).
- Monte Carlo scatter workflows as correction tools were not studied.

## See also

- [Projection correction (stage B)](B-projection-correction.md) — the parent stage page.
- [Flat fields and ring correction](flat-field-and-ring-correction.md) — the detector-side corrections of the same stage.
- [Reconstruction (stage D)](D-reconstruction.md) — statistical and polyenergetic reconstruction, where scatter can be modelled.
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md) — scatter and other artefacts handled on or via the volume.
- [Scatter physics](../topics/xray-physics-and-material-limits/scatter-physics.md) — where scatter comes from, how large it is, and what geometry and hardware change.
- [High-energy (MeV) CT](../topics/xray-physics-and-material-limits/high-energy-mev-ct.md) — scatter in linear-accelerator CT of thick steel.

## Sources

- [Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) — Quantifying the effect of X-ray scattering for data generation in real-time defect detection
- [Bhatia 2016](../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md) — Scattering correction in cone beam tomography using continuously thickness-adapted kernels
- [Elbakri & Fessler 2002](../sources/p/polyenergetic-statistical-reconstruction_elbakri_2002.md) — Statistical image reconstruction for polyenergetic X-ray computed tomography
- [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) — Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography
- [Geant4](../software/geant4.md)
- [gVXR](../software/gvxr.md)
- [Iskender & Bresler 2021](../sources/s/scatter-correction-physics-inspired-deep-learning_iskender_2021.md) — Scatter correction in X-ray CT by physics-inspired deep learning
- [LEAP](../software/leap.md)
- [Lifton et al. 2025](../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) — Performance of a focused 2D anti-scatter grid for industrial X-ray computed tomography
- [Mason et al. 2018](../sources/p/polyenergetic-scatter-model-fusion-cbct_mason_2018.md) — Quantitative cone-beam CT reconstruction with polyenergetic scatter model fusion
- [RTK](../software/rtk.md)
- [Sun et al. 2025](../sources/s/scatter-correction-microfocus-dual-source_sun_2025.md) — A comprehensive scatter correction model for micro-focus dual-source imaging systems: combining ambient, cross, and forward scatter
- [Tisseur et al. 2018](../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md) — Evaluation of a scattering correction method for high energy tomography
- [Xie & Yan 2016](../sources/s/scatter-correction-regularized-deconvolution-cbct_xie_2016.md) — Scattering correction based on regularization de-convolution for Cone-Beam CT. arXiv:1604.01581

## Built from

- [areas/T08/digest.md](../../areas/T08/digest.md) — topic 3; terminology; cross-area notes (P0-08)
- [overviews/T12.md](../../overviews/T12.md) — § 2.1 row B; § 3.1 step 3; § 5.3 row on the scatter review
- [areas/T10/digest.md](../../areas/T10/digest.md) — topic "Projection-side correction (B)"

<!-- referenced-by:start -->
## Referenced by

- [Flat fields and ring correction](flat-field-and-ring-correction.md)
- [Glossary: A](../glossary/a.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: V](../glossary/v.md)
- [High-energy (MeV) CT](../topics/xray-physics-and-material-limits/high-energy-mev-ct.md)
- [Processing stages](README.md)
- [Projection correction (stage B)](B-projection-correction.md)
- [Scatter physics](../topics/xray-physics-and-material-limits/scatter-physics.md)
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md)
<!-- referenced-by:end -->
