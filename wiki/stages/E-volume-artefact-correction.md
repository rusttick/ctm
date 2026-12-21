[Home](../README.md) › [Stages](README.md) › E — Volume artefact correction

# Volume artefact correction (stage E)

Volume artefact correction removes errors in a CT volume that come from the physics of the scan rather than from the part: beam hardening, metal streaks, rings and cone-beam artefacts.
These errors bend [grey values](../glossary/g.md#grey-value) and shift edges, so they move measured dimensions; most corrections the research found need the [projections](../glossary/p.md#projection), not only the finished volume.

Previous: [stage D (reconstruction)](D-reconstruction.md) · Next: [stage F (noise and resolution)](F-noise-and-resolution.md) · Works on: [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md) (as the stage map tags it); most methods found also need [D0 (raw projections)](../data-levels/D0-raw-projections.md) or [D1 (corrected projections)](../data-levels/D1-corrected-projections.md)

## In brief

- Very few methods found work from a finished volume alone. Most need the projections, or the projections plus a first reconstruction that is [reprojected](../glossary/f.md#forward-projection).
- [Beam hardening](../glossary/b.md#beam-hardening) corrections segment a first reconstruction into materials, simulate the error and remove it. One variant works in the [image domain](../glossary/i.md#image-domain) if a [spectrum](../glossary/x.md#x-ray-spectrum) and material values are given.
- [Metal artefact reduction](../glossary/m.md#metal-artefact-reduction) for industrial parts fills the [metal trace](../glossary/m.md#metal-trace) in each projection by [interpolation](../glossary/i.md#interpolation); a learned medical method extracts the artefact from the image alone.
- [Ring](../glossary/r.md#ring-artefact) removal on the volume works in polar coordinates and risks a loss of [resolution](../glossary/r.md#resolution); projection-side ring methods are on [Flat fields and ring correction](flat-field-and-ring-correction.md).
- [Cone-beam artefacts](../glossary/c.md#cone-beam-artefact) of a circular scan were reduced inside an [iterative reconstruction](../glossary/i.md#iterative-reconstruction) that models them.
- No source attaches an [uncertainty](../glossary/m.md#measurement-uncertainty) to a correction, and hardly any validates a volume-only correction on industrial parts against dimensional reference values.
- No open code is confirmed for volume-only use.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): the projection and reprojection forms. Segmentation-based beam-hardening reprojection, [linearisation](../glossary/b.md#beam-hardening-linearisation), projection-based metal artefact reduction, [sinogram](../glossary/s.md#sinogram) ring correction.
  Also cone-beam artefact reduction inside reconstruction, scatter [deconvolution](../glossary/d.md#deconvolution) and learned [beam-hardening correction](../glossary/b.md#beam-hardening-correction).
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D0, except methods that need raw counts.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): volume-only families: image-domain reprojection correction (needs a spectrum model and material values), learned image-domain metal artefact reduction, polar ring removal, learned artefact reduction.
  No open code was found for this cell.
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2, but no source evaluates these methods on post-processed volumes. No open code.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): not applicable; the grey values are lost.

## Method families

### Beam hardening

Methods, numbers and the material data they need are on [Beam-hardening correction and material data](beam-hardening-reprojection-and-material-data.md).

- A [polychromatic](../glossary/p.md#polychromatic) beam causes [cupping](../glossary/c.md#cupping) and [streaks](../glossary/s.md#streak-artefact); a review lists the industrial correction families [Ahmed & Song 2018](../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md).
- [Reprojection-based beam-hardening correction](../glossary/r.md#reprojection-based-beam-hardening-correction) segments a first reconstruction and estimates spectrum and material values from the data
  [Van Gompel et al. 2011](../sources/i/iterative-beam-hardening-correction-ct_vangompel_2011.md) [Cao et al. 2019](../sources/m/multi-material-beam-hardening-segmentation_cao_2019.md).
  - One variant reconstructs the simulated error as an artefact image and adds it to the uncorrected volume [Zhao et al. 2018](../sources/m/multi-material-beam-hardening-correction-ct_zhao_2018.md).
- Linearisation with path lengths from a first reconstruction removed a [hole artefact](../glossary/h.md#hole-artefact) in a titanium ring [Chen et al. 2016](../sources/b/beam-hardening-new-manifestation-correction_chen_2016.md).
- Comparisons and benchmarks: a thesis on four families [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md); a [multi-material hole cube](../glossary/m.md#multi-material-hole-cube) [Reiter et al. 2019](../sources/b/beam-hardening-multi-material-reference_reiter_2018.md).
- A learned workflow estimates beam-hardening parameters for single-material additive parts [Rahman et al. 2023](../sources/d/deep-learning-workflow-accelerated-industrial-xct_rahman_2023.md).

### Metal and multi-material artefacts

- [Metal artefacts](../glossary/m.md#metal-artefact) are streaks and dark bands around dense metal in a lighter part.
- Projection-based reduction for plastic parts with metal inlays [Amirkhanov et al. 2011](../sources/p/projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011.md):
  - Metal segmented in a first reconstruction is [forward-projected](../glossary/f.md#forward-projection); the resulting [metal trace](../glossary/m.md#metal-trace) is filled by interpolation in each projection.
  - A metal-free volume is reconstructed with [FDK](../glossary/f.md#fdk-algorithm) and the metal is put back. Streaks fell visibly (qualitative); no dimensional figures were recorded.
  - [Segmentation](../glossary/s.md#segmentation) needs user input; large voids lose data inside and near the metal.
- Learned extraction from the volume alone, on medical data [Park et al. 2017](../sources/n/nonlinear-decomposition-ct-metal-artifact-reduction_park_2017.md):
  - In a water-like background the artefact is close to the image of the metal alone; a [U-Net](../glossary/u.md#u-net)-type network learns it from metal-only simulations and it is subtracted.
  - On four pelvis test images the normalised deviation was 13.6–16.9 against 46.7–65.8 uncorrected (the paper's units).
  - The network is trained per metal geometry and needs the metal mask.
- In metal–polymer assemblies, [relative transmission](../glossary/r.md#relative-transmission) I/I0 indicated expected quality [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md).
  - At I/I0 about 0.16, polymer features deviated up to about 3 times more than with about 33 % more transmission.
  - Steel gave more noise than aluminium at equal I/I0, which the authors attribute to [scatter](../glossary/s.md#scatter).
- Steel covering plates on a polymer base caused strong noise and artefacts; lower-density polymers and form [measurands](../glossary/m.md#measurand) suffered most [Gallardo et al. 2024](../sources/m/metal-polymer-material-density-xct_gallardo_2024.md).

### Rings on the volume

- A review groups ring removal as hardware, [flat-field correction](../glossary/f.md#flat-field-correction), sinogram [filtering](../glossary/f.md#filtering), polar-coordinate post-processing and dual-domain methods [Zhu et al. 2024](../sources/d/dual-domain-regularization-ring-artifact-ct_zhu_2024.md).
  It states that [polar-coordinate ring removal](../glossary/p.md#polar-coordinate-ring-removal) risks degrading [spatial resolution](../glossary/s.md#spatial-resolution).
- Polar smoothing (Gaussian, [wavelet-FFT](../glossary/w.md#wavelet-fft-stripe-removal), [total variation](../glossary/t.md#total-variation)) served as a comparison for projection-side methods
  [Wedekind et al. 2023](../sources/r/ring-artifact-correction-feature-sensitive_wedekind_2022.md) [Selim et al. 2022](../sources/s/sparsity-ring-artifact-elimination-ct_selim_2022.md); see [Flat fields and ring correction](flat-field-and-ring-correction.md).
- No standalone paper on a polar method was read.
- A learned volume-conditioning chain removed rings as a side effect [Tsamos et al. 2023](../sources/n/noise-blur-removal-xct-synthcond_tsamos_2023.md); see [Noise and resolution (stage F)](F-noise-and-resolution.md).

### Cone-beam artefacts

- A circular orbit does not meet the [Tuy condition](../glossary/t.md#tuy-condition), so FDK volumes lose grey value along the axis as the cone angle grows [Magkos et al. 2021](../sources/c/cone-beam-artefacts-directt_magkos_2021.md).
  - The authors estimate and compensate these artefacts inside the [DIRECTT](../glossary/d.md#directt) reconstruction; without the artefact model DIRECTT failed (as stated).
  - Test: a concrete rod, 3000 projections, [voxel size](../glossary/v.md#voxel-size) 0.016 mm; results are qualitative. It needs the projections.
- Earlier two-pass and multi-pass subtraction methods are named there; the research holds no description of them.

### Scatter seen in the volume

- Scatter adds cupping and streaks; its correction acts on projections, see [Scatter estimation and correction](scatter-estimation-and-correction.md) and the industrial physics in [Bhatia 2016](../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md).
- A [blind deconvolution](../glossary/b.md#blind-deconvolution) estimates one scatter kernel per projection [Xie & Yan 2016](../sources/s/scatter-correction-regularized-deconvolution-cbct_xie_2016.md).
  An artefact index fell from 12.930 to 2.133 (the authors' metric) on medical [phantom](../glossary/p.md#phantom) data.
- The research found no volume-domain scatter correction for industrial parts.

### Learned artefact reduction

- A review of medical cone-beam CT sorts learned methods by artefact type and by place: [projection domain](../glossary/p.md#projection-domain), volume, or inside reconstruction [Amirian et al. 2024](../sources/a/artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024.md).
  - Training data come from simulation; open data sets are lacking; transfer to industrial parts is not discussed.
- The learned sources here rely on [synthetic](../glossary/s.md#synthetic-training-data) or domain-specific training data.

## Open-source tools

- [LEAP](../software/leap.md) (MIT; NOTICE with a US-government sponsorship disclaimer): metal artefact reduction and multi-material beam-hardening correction.
  It is tagged D0–D3, but volume-only use of these two functions is not stated.
- [DIRECTT reconstruction GUI](../software/directt-reconstruction-gui.md) (GPL-2.0; built on the GPL-3.0 [ASTRA Toolbox](../software/astra-toolbox.md)): DIRECTT with a cone-beam variant.
- [tomopy](../software/tomopy.md) (BSD-style Argonne licence; modified versions must be marked) and [CIL](../software/cil.md) (Apache-2.0): ring and stripe removal on projections.
- [RTK](../software/rtk.md) (Apache-2.0): scatter-glare correction on projections.
- Spectrum tools that feed beam-hardening models are listed on [Beam-hardening correction and material data](beam-hardening-reprojection-and-material-data.md).
- No open code was found for industrial metal artefact reduction variants, or confirmed for volume-only beam-hardening, metal or ring correction.

## Uncertainty

- No source attaches an [uncertainty](../glossary/u.md#uncertainty) to a correction step. Which uncertainty belongs to a learned correction is an open question; see [Uncertainty from end to end](../threads/uncertainty-end-to-end.md).
- What the stage passes on: with no or over-corrected beam-hardening correction, the [edge offset](../glossary/e.md#edge-offset) of features flips or grows [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md).
- Dimensional offsets after correction are quantified only in simulation and on phantoms [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md) [Reiter et al. 2019](../sources/b/beam-hardening-multi-material-reference_reiter_2018.md).
- Where the chain breaks: studies on how corrections and filters move the surface position were walled and not read.

## Gaps and open questions

- Hardly any volume-only beam-hardening, scatter or metal correction has been validated on industrial parts with dimensional reference values.
- No open code for volume-only correction at [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) or [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md).
- Open: does a finished volume carry enough information for reprojection correction without the projections?
  - The image-domain variant needs a spectrum model and material values; it tolerated ±10 % attenuation mismatch in simulation [Zhao et al. 2018](../sources/m/multi-material-beam-hardening-correction-ct_zhao_2018.md).
  - The thesis found the segmentation-based approach the least sensitive to the spectrum [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md).
- No open composition or attenuation data for several engineering materials (see the sub-page).
- Not read (walled, mostly NDT.net): industrial metal artefact reduction with prior images (Zemek 2022) and multi-position fusion (Herl); learned scatter and beam-hardening correction (Pauwels).
- Also not read: the wavelet-FFT ring paper (Münch 2009); orientation planning by the Tuy condition (Ametova 2017); Chinese-language industrial artefact reviews.
- [Language sweeps](../glossary/l.md#language-sweep) beyond one Chinese query were not run, and the subject is not saturated.

## See also

- [Beam-hardening correction and material data](beam-hardening-reprojection-and-material-data.md) — sub-page: beam-hardening methods in detail and material data.
- [Projection correction (stage B)](B-projection-correction.md) — linearisation, flat fields and scatter on the projections.
- [Flat fields and ring correction](flat-field-and-ring-correction.md) and [Scatter estimation and correction](scatter-estimation-and-correction.md) — projection-side views of rings and scatter.
- [Reconstruction (stage D)](D-reconstruction.md) — polyenergetic and iterative reconstruction, where some corrections live.
- [Noise and resolution (stage F)](F-noise-and-resolution.md) — learned conditioning, [denoising](../glossary/d.md#denoising) and deblurring of volumes.
- [Multi-material interfaces](multi-material-interfaces.md) — [surface determination](../glossary/s.md#surface-determination) where metal meets plastic.
- [Beam hardening: physics and artefacts](../topics/xray-physics-and-material-limits/beam-hardening-physics.md) — why polychromatic data are nonlinear, the artefacts, and where streaks form.
- [Metal and multi-material effects](../topics/xray-physics-and-material-limits/metal-and-multi-material-effects.md) — measured effects of metal next to polymer or aluminium.
- [Scatter physics](../topics/xray-physics-and-material-limits/scatter-physics.md) — where scatter comes from and what geometry and hardware change.
- [Artefacts for material influence and multi-material parts](../topics/reference-objects/material-influence-artefacts.md) — reference objects for material influence and multi-material parts.
- [Material and defect coverage](../threads/material-and-defect-coverage.md) — which materials the research covers.

## Sources

- [Ahmed & Song 2018](../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md) — A Review of Common Beam Hardening Correction Methods for Industrial X-ray Computed Tomography
- [Amirian et al. 2024](../sources/a/artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024.md) — Artifact Reduction in 3D and 4D Cone-beam Computed Tomography Images with Deep Learning - A Review
- [Amirkhanov et al. 2011](../sources/p/projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011.md) — Projection-Based Metal-Artifact Reduction for Industrial 3D X-ray Computed Tomography
- [ASTRA Toolbox](../software/astra-toolbox.md)
- [Bhatia 2016](../sources/s/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.md) — Scattering correction in cone beam tomography using continuously thickness-adapted kernels
- [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md) — Development of Beam Hardening Correction Algorithms for Industrial Computed Tomography
- [Cao et al. 2019](../sources/m/multi-material-beam-hardening-segmentation_cao_2019.md) — An improved segmentation method for multi-material beam hardening correction in industrial X-ray computed tomography
- [Chen et al. 2016](../sources/b/beam-hardening-new-manifestation-correction_chen_2016.md) — 硬化伪影的新型表现形式及其校正 [Form and correction of a new type of artifact induced by beam hardening]
- [CIL](../software/cil.md)
- [DIRECTT reconstruction GUI](../software/directt-reconstruction-gui.md)
- [Gallardo et al. 2024](../sources/m/metal-polymer-material-density-xct_gallardo_2024.md) — On the effect of material density in dimensional evaluations by X-ray computed tomography of metal-polymer multi-material parts
- [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [LEAP](../software/leap.md)
- [Magkos et al. 2021](../sources/c/cone-beam-artefacts-directt_magkos_2021.md) — Suppression of Cone-Beam Artefacts with Direct Iterative Reconstruction Computed Tomography Trajectories (DIRECTT)
- [Park et al. 2017](../sources/n/nonlinear-decomposition-ct-metal-artifact-reduction_park_2017.md) — Machine-learning-based nonlinear decomposition of CT images for metal artifact reduction
- [Rahman et al. 2023](../sources/d/deep-learning-workflow-accelerated-industrial-xct_rahman_2023.md) — Deep learning based workflow for accelerated industrial X-ray computed tomography
- [Reiter et al. 2019](../sources/b/beam-hardening-multi-material-reference_reiter_2018.md) — Case study of empirical beam hardening correction methods for dimensional X-ray computed tomography using a dedicated multi-material reference standard
- [RTK](../software/rtk.md)
- [Selim et al. 2022](../sources/s/sparsity-ring-artifact-elimination-ct_selim_2022.md) — Sparsity-based method for ring artifact elimination in computed tomography
- [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md) — Simulation-aided investigation of beam hardening induced errors in CT dimensional metrology
- [tomopy](../software/tomopy.md)
- [Tsamos et al. 2023](../sources/n/noise-blur-removal-xct-synthcond_tsamos_2023.md) — Noise and blur removal from corrupted X-ray computed tomography scans: A multilevel and multiscale deep convolutional framework approach with synthetic training data …
- [Van Gompel et al. 2011](../sources/i/iterative-beam-hardening-correction-ct_vangompel_2011.md) — Iterative correction of beam hardening artifacts in CT. Medical Physics 38(S1):S36-S49
- [Wedekind et al. 2023](../sources/r/ring-artifact-correction-feature-sensitive_wedekind_2022.md) — Feature-Sensitive Ring Artifact Correction for Computed Tomography
- [Xie & Yan 2016](../sources/s/scatter-correction-regularized-deconvolution-cbct_xie_2016.md) — Scattering correction based on regularization de-convolution for Cone-Beam CT. arXiv:1604.01581
- [Zhao et al. 2018](../sources/m/multi-material-beam-hardening-correction-ct_zhao_2018.md) — Multi-materials beam hardening artifacts correction for computed tomography (CT) based on X-ray spectrum estimation
- [Zhu et al. 2024](../sources/d/dual-domain-regularization-ring-artifact-ct_zhu_2024.md) — A Dual-domain Regularization Method for Ring Artifact Removal of X-ray CT. arXiv:2403.08247

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row E
- [areas/T03/digest.md](../../areas/T03/digest.md) — topics 1–5 and 10; data-level map; gaps; open questions; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 1; § 2.2 row E and the "E:" source list; § 3.1 step 6; § 3.3 step 2; § 3.4 step 2; § 4.1 row "E, F"; § 5.1–5.5 items on E; § 6
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T03; § 5.1 block T03
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; topic "Volume artefact correction and noise/resolution"

<!-- referenced-by:start -->
## Referenced by

- [Artefacts for material influence and multi-material parts](../topics/reference-objects/material-influence-artefacts.md)
- [Beam hardening: physics and artefacts](../topics/xray-physics-and-material-limits/beam-hardening-physics.md)
- [Beam-hardening correction and material data](beam-hardening-reprojection-and-material-data.md)
- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [Flat fields and ring correction](flat-field-and-ring-correction.md)
- [Gaps and open questions](../threads/gaps-and-open-questions.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: A](../glossary/a.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: I](../glossary/i.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: T](../glossary/t.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Material and defect coverage](../threads/material-and-defect-coverage.md)
- [Metal and multi-material effects](../topics/xray-physics-and-material-limits/metal-and-multi-material-effects.md)
- [Multi-scan fusion (stage M)](M-multi-scan-fusion.md)
- [Noise and resolution (stage F)](F-noise-and-resolution.md)
- [Overview](../start/overview.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Projection correction (stage B)](B-projection-correction.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reconstruction (stage D)](D-reconstruction.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Scatter estimation and correction](scatter-estimation-and-correction.md)
- [Segmentation (stage J)](J-segmentation.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md)
<!-- referenced-by:end -->
