[Home](../README.md) › [Stages](README.md) › F — Noise and resolution

# Noise and resolution (stage F)

Every CT volume is blurred and noisy: blur widens edges and hides small details, and noise [scatters](../glossary/s.md#scatter) the [grey values](../glossary/g.md#grey-value) of homogeneous material.
This stage measures both and reduces them by [denoising](../glossary/d.md#denoising) and [deconvolution](../glossary/d.md#deconvolution), which changes the grey values that later stages use to place surfaces.

Previous: [stage E (volume artefact correction)](E-volume-artefact-correction.md) · Next: [stage G (scale correction)](G-scale-correction.md) · Works on: [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md) (as the stage map tags it); some methods need [D0 (raw projections)](../data-levels/D0-raw-projections.md) or [D1 (corrected projections)](../data-levels/D1-corrected-projections.md)

"[Filtering](../glossary/f.md#filtering)" here means denoising the volume. The reconstruction filter belongs to [stage D (reconstruction)](D-reconstruction.md), point-cloud outlier removal to [stage K (surface representation)](K-surface-representation.md) and ISO 16610 surface filters to [stage N (dimensional evaluation)](N-dimensional-evaluation.md).

## In brief

- [Resolution](../glossary/r.md#resolution) is measured as a [modulation transfer function](../glossary/m.md#modulation-transfer-function) (MTF) from an edge in a slice, from an ordinary image under a Gaussian blur assumption, or on surface data as [structural resolution](../glossary/s.md#structural-resolution).
- In one study resolution was lower at the edge of the scan field than on the [rotation axis](../glossary/c.md#centre-of-rotation).
- Noise is measured as a [noise power spectrum](../glossary/n.md#noise-power-spectrum) from two repeat scans.
- Denoising ranges from classical filters ([total variation](../glossary/t.md#total-variation), [non-local means](../glossary/n.md#non-local-means), [bilateral](../glossary/b.md#bilateral-filter), [median](../glossary/m.md#median-filter)) to networks.
- [Self-supervised denoising](../glossary/s.md#self-supervised-denoising) needs no clean data but needs projections split into subsets or a second contrast; other networks are trained on synthetic volumes.
- Deconvolution with a measured or estimated [point spread function](../glossary/p.md#point-spread-function) (PSF) works on projections or on the volume; learned deblurring and [super-resolution](../glossary/s.md#super-resolution) work on slices or volumes.
- No source relates denoising or deconvolution to surface position or dimensional error; the dedicated studies were not readable.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): deconvolution of the [projections](../glossary/p.md#projection) with a PSF measured through a pinhole; staged removal of source and detector blur in an [iterative reconstruction](../glossary/i.md#iterative-reconstruction); [Noise2Inverse](../glossary/n.md#noise2inverse) on split projections.
  Then all D2 options on one's own reconstruction.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D0, except models of the raw noise.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): MTF and edge profiles from slices; image-only MTF; noise power from two repeat scans; structural resolution.
  Also: total variation, non-local means, bilateral and median filters; learned denoising and deblurring; super-resolution; volume deconvolution with a measured PSF; Noise2Contrast.
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2. The noise is already correlated by filtering, so noise power and MTF describe the filtered data, not the scanner.
  Noise power from repeat scans needs both scans post-processed alike, which no source discusses.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): not applicable; the grey values are lost.

## Method families

### Measuring resolution and noise

Methods, set-ups and numbers are on [Measuring resolution and noise](resolution-and-noise-measurement.md).

- The [edge spread function](../glossary/e.md#edge-spread-function) of a tube edge in a slice gave the MTF at the centre and at the edge of the field [Shan et al. 2026](../sources/n/non-uniform-spatial-resolution-xct-mtf_shan_2026.md).
  An MTF can also be estimated from an ordinary image if the PSF is Gaussian [Saiga et al. 2018](../sources/m/mtf-estimation-sample-images_saiga_2017.md).
- A [pinhole plate](../glossary/p.md#pinhole-plate) gave the projection PSF [Zhang et al. 2014](../sources/p/psf-modeling-image-restoration-cone-beam-ct_zhang_2014.md); an [error-function edge model](../glossary/e.md#error-function-edge-model) separates source and detector blur [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md).
- [Line pairs](../glossary/l.md#line-pair-structure) were compared with edge MTF [Staude & Goebbels 2011](../sources/s/spatial-resolution-mtf-line-pairs-ct_staude_2011.md); a surface frequency response defines structural resolution [Fleßner et al. 2014b](../sources/s/structural-resolution-frequency-response_flessner_2014.md).
- Noise power spectra came from the difference of two repeat scans [Ghani et al. 2017](../sources/n/noise-power-micro-ct-system_ghani_2017.md).

### Classical denoising

- Total-variation denoising (the Rudin-Osher-Fatemi model with Chambolle's algorithm) is described for reproducible implementation [Duran et al. 2013](../sources/t/total-variation-denoising-chambolle-projection_duran_2013.md).
  - The smoothing weight is set so that the removed part matches the noise standard deviation.
  - It assumes white Gaussian noise, which CT noise after [filtered back-projection](../glossary/f.md#filtered-back-projection) is not. [Staircasing](../glossary/s.md#staircasing) is a known effect.
- A [porosity](../glossary/p.md#porosity) pipeline for low-density ceramics uses 3D non-local means, then [CNN](../glossary/c.md#convolutional-neural-network) [segmentation](../glossary/s.md#segmentation) [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md).
  - Gaussian, median, bilateral and non-local-means filters were compared on grey-value histograms; patch 9 × 9 × 9 [voxels](../glossary/v.md#voxel) in the example.
  - Fewer pores were mis-segmented than with thresholding. The confidence interval excludes the systematic error of denoising.

### Self-supervised denoising

- [Noise2Inverse](../glossary/n.md#noise2inverse) reconstructs K subsets of the projections separately and trains a network to predict one from the others [Hendriksen et al. 2020](../sources/n/noise2inverse-denoising-tomography_hendriksen_2020.md).
  - It converges to the clean image if the subsets' noise is zero-mean and independent; no clean data or noise model is needed.
  - Simulated foam: [peak signal-to-noise ratio](../glossary/p.md#peak-signal-to-noise-ratio) (PSNR) about 21.7 dB against 18.8 dB for [SIRT](../glossary/a.md#algebraic-reconstruction); a supervised network scored slightly higher.
  - Tested on simulated and [synchrotron](../glossary/s.md#synchrotron) data only. Errors shared by all subsets, such as rings, stay (the record infers this).
- Noise2Contrast uses two contrasts of the same object, such as two energies, as each other's training target [Wagner et al. 2022](../sources/n/noise2contrast-multi-contrast-denoising_wagner_2022.md).
  - On dual-energy X-ray microscopy of a bone, PSNR rose by 43.6–50.5 % over the noisy input. It needs co-registered volumes.

### Learned denoising, deblurring and super-resolution

- A denoising network, a deblurring network and a light non-local-means pass condition volumes [Tsamos et al. 2023](../sources/n/noise-blur-removal-xct-synthcond_tsamos_2023.md).
  - Trained on [synthetic training data](../glossary/s.md#synthetic-training-data) of an aluminium-silicon composite, since artefact-free real volumes do not exist.
  - Stated efficiencies on the authors' metrics: 92 % combined, 99 % denoising, 95 % sharpening. Trained for one [material class](../glossary/m.md#material-class).
- [Super-resolution](../glossary/s.md#super-resolution) networks were trained on 12000 pairs of rock slices [Wang et al. 2019](../sources/s/super-resolution-micro-ct-deeprock-edsrgan_wang_2019.md).
  - The plain network gave 3–5 dB better pixel accuracy than bicubic [interpolation](../glossary/i.md#interpolation).
  - The [generative adversarial network](../glossary/g.md#generative-adversarial-network) version recovered realistic texture but scored lower per pixel, and may regenerate noise-like texture.
- A [U-Net](../glossary/u.md#u-net) that improves [sparse-view](../glossary/s.md#sparse-view-ct) volumes is part of a learned workflow on [stage E (volume artefact correction)](E-volume-artefact-correction.md) [Rahman et al. 2023](../sources/d/deep-learning-workflow-accelerated-industrial-xct_rahman_2023.md).

### Deconvolution

- Projections were restored with [Richardson-Lucy deconvolution](../glossary/r.md#richardson-lucy-deconvolution) and the pinhole PSF, after non-local-means pre-filtering [Zhang et al. 2014](../sources/p/psf-modeling-image-restoration-cone-beam-ct_zhang_2014.md).
  Edges were sharper at roughly constant noise (qualitative); no dimensional evaluation.
- Source and detector blur are removed from projections, then the reconstruction weights [correlated noise](../glossary/c.md#correlated-noise) [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md).
  In the example, this raised resolution by 42 % at matched variance.
- Volumes were deconvolved with damped Richardson-Lucy and a PSF measured from beads, or by [blind deconvolution](../glossary/b.md#blind-deconvolution) [Song et al. 2022](../sources/v/volume-deconvolution-measured-psf-ct-calcification_song_2022.md).
  - Errors in medical calcium scores fell from 23 %, 18 % and −19 % to 9 %, 1 % and −1 %. [Ringing](../glossary/r.md#ringing) at edges is a stated risk.
- No source quantifies dimensional error before and after deconvolution of industrial parts.

## Open-source tools

- [scikit-image](../software/scikit-image.md) (BSD-3-Clause): Chambolle total variation, bilateral, non-local means, wavelet denoising, Richardson-Lucy, unsupervised Wiener deconvolution.
- [ITK](../software/itk.md) (Apache-2.0): anisotropic diffusion, bilateral, total variation, patch-based denoising, and Richardson-Lucy, Wiener and Tikhonov deconvolution; [SimpleITK](../software/simpleitk.md) (Apache-2.0) wraps them.
- [TIGRE](../software/tigre.md) (BSD-3-Clause; the README asks that the authors be cited): 3D total-variation denoising.
- [noise2inverse](../software/noise2inverse.md) (GPL-3.0): reference code. It calls the GPL-3.0 [ASTRA Toolbox](../software/astra-toolbox.md); its README warns that another ASTRA version changes pixel intensities.
- [msdnet](../software/msdnet.md) (MIT; citation requested): a [mixed-scale dense network](../glossary/m.md#mixed-scale-dense-network) for denoising. [PoreSpy](../software/porespy.md) (MIT): non-local means. [MorphoLibJ](../software/morpholibj.md) (LGPL-3.0): morphological filters.
- [LEAP](../software/leap.md) (MIT; NOTICE with a US-government sponsorship disclaimer): detector deblur on projections and 3D denoising.
- [CTSimU toolbox](../software/ctsimu-toolbox.md) (Apache-2.0): MTF from an edge or [line spread function](../glossary/l.md#line-spread-function), and noise measurement.
- No open code was found for noise power from repeat scans, or for MTF and noise [phantom](../glossary/p.md#phantom) evaluation beyond the CTSimU routine.

## Uncertainty

- No source attaches an [uncertainty](../glossary/m.md#measurement-uncertainty) to a denoising or deconvolution step; which [uncertainty](../glossary/u.md#uncertainty) belongs to a learned step is open. See [Uncertainty from end to end](../threads/uncertainty-end-to-end.md).
- What the stage can pass on: MTF and noise figures that describe the data, and in simulation the share of dimensional deviation each effect causes.
  - On an aluminium [hole plate](../glossary/h.md#hole-plate), detector MTF caused about 0.010 mm and noise about 0.008 mm [Yosifov et al. 2026](../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md); details on [Measuring resolution and noise](resolution-and-noise-measurement.md).
- The resolution study plans to turn the centre-to-edge difference into an uncertainty contribution [Shan et al. 2026](../sources/n/non-uniform-spatial-resolution-xct-mtf_shan_2026.md).
- Where the chain breaks: filtering changes the noise statistics that later noise-based methods assume, and no source quantifies how filters move the surface (see [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md)).

## Gaps and open questions

- How do smoothing and denoising shift the [iso-surface](../glossary/i.md#iso-surface), and does it depend on the filter? The dedicated studies found (WCNDT 2012, a calotte-cube study and others) were not readable.
- How does an MTF-10 or MTF-50 value from an edge relate to the edge-position bias of threshold-based [surface determination](../glossary/s.md#surface-determination)? Open.
- Not read: 3D position-dependent PSF mapping (Chen & Ning 2004) and sphere-based 3D MTF papers; local 3D noise power for [FDK](../glossary/f.md#fdk-algorithm) (Baek & Pelc 2011).
- No noise power source for [polychromatic](../glossary/p.md#polychromatic) industrial systems with metal parts.
- Learned methods rely on synthetic or domain-specific training data; one source flags invented texture from adversarial networks.
- A 3D learned deblurring paper (2026) was walled. [Language sweeps](../glossary/l.md#language-sweep) were not run, and the subject is not saturated.

## See also

- [Measuring resolution and noise](resolution-and-noise-measurement.md) — sub-page: measuring MTF, PSF, structural resolution and noise power.
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md) — artefact corrections, some of them learned, that come before this stage.
- [Surface determination (stage I)](I-surface-determination.md) — edge fitting and the surface position that filters may move.
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md) — what post-processing removes from the data.
- [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md) — image-quality and resolution tests in standards.
- [Objects for resolution, image quality and the focal spot](../topics/reference-objects/resolution-and-image-quality-objects.md) — test bodies for resolution and image quality.
- [Photon statistics, noise and photon starvation](../topics/xray-physics-and-material-limits/photon-statistics-and-noise.md) — where the noise comes from: counting statistics and detector noise.
- [Focal spot, geometric unsharpness and source stability](../topics/xray-physics-and-material-limits/focal-spot-and-source-stability.md) — focal spot size and geometric unsharpness, one source of blur.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — how uncertainty is carried, and where it is not.

## Sources

- [ASTRA Toolbox](../software/astra-toolbox.md)
- [CTSimU toolbox](../software/ctsimu-toolbox.md)
- [Duran et al. 2013](../sources/t/total-variation-denoising-chambolle-projection_duran_2013.md) — Chambolle's Projection Algorithm for Total Variation Denoising
- [Fleßner et al. 2014b](../sources/s/structural-resolution-frequency-response_flessner_2014.md) — Determination of metrological structural resolution of a CT system using the frequency response on surface structures
- [Ghani et al. 2017](../sources/n/noise-power-micro-ct-system_ghani_2017.md) — Noise power characteristics of a micro computed tomography system
- [Hendriksen et al. 2020](../sources/n/noise2inverse-denoising-tomography_hendriksen_2020.md) — Noise2Inverse: Self-Supervised Deep Convolutional Denoising for Tomography
- [ITK](../software/itk.md)
- [LEAP](../software/leap.md)
- [MorphoLibJ](../software/morpholibj.md)
- [msdnet](../software/msdnet.md)
- [noise2inverse](../software/noise2inverse.md)
- [PoreSpy](../software/porespy.md)
- [Rahman et al. 2023](../sources/d/deep-learning-workflow-accelerated-industrial-xct_rahman_2023.md) — Deep learning based workflow for accelerated industrial X-ray computed tomography
- [Saiga et al. 2018](../sources/m/mtf-estimation-sample-images_saiga_2017.md) — Method for estimating modulation transfer function from sample images
- [scikit-image](../software/scikit-image.md)
- [Shan et al. 2026](../sources/n/non-uniform-spatial-resolution-xct-mtf_shan_2026.md) — Investigating non-uniformity of spatial resolution in X-ray computed tomography. euspen's 26th International Conference & Exhibition, Krakow, June 2026 (2-page paper, …
- [SimpleITK](../software/simpleitk.md)
- [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md) — Quantitative estimation of closed cell porosity in low density ceramic composites using X-ray microtomography
- [Song et al. 2022](../sources/v/volume-deconvolution-measured-psf-ct-calcification_song_2022.md) — Improved accuracy and reproducibility of coronary artery calcification features using deconvolution
- [Staude & Goebbels 2011](../sources/s/spatial-resolution-mtf-line-pairs-ct_staude_2011.md) — Ortsauflösung in der Computertomographie – Vergleich von MTF und Linienpaarstrukturen [Spatial resolution in computed tomography – comparison of MTF and line-pair …
- [TIGRE](../software/tigre.md)
- [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md) — Model-based iterative reconstruction for flat-panel cone-beam CT with focal spot blur, detector blur, and correlated noise
- [Tsamos et al. 2023](../sources/n/noise-blur-removal-xct-synthcond_tsamos_2023.md) — Noise and blur removal from corrupted X-ray computed tomography scans: A multilevel and multiscale deep convolutional framework approach with synthetic training data …
- [Wagner et al. 2022](../sources/n/noise2contrast-multi-contrast-denoising_wagner_2022.md) — Noise2Contrast: Multi-Contrast Fusion Enables Self-Supervised Tomographic Image Denoising
- [Wang et al. 2019](../sources/s/super-resolution-micro-ct-deeprock-edsrgan_wang_2019.md) — Boosting Resolution and Recovering Texture of micro-CT Images with Deep Learning
- [Yosifov et al. 2026](../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md) — Investigating the influence of individual physical effects on dimensional measurement deviations using XCT simulations
- [Zhang et al. 2014](../sources/p/psf-modeling-image-restoration-cone-beam-ct_zhang_2014.md) — Point spread function modeling and images restoration for cone-beam CT. arXiv:1406.3157 (submitted to Chinese Physics C)

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row F; note on the four senses of "filtering"
- [areas/T03/digest.md](../../areas/T03/digest.md) — topics 6–9; data-level map; gaps; open questions; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 1; § 2.2 row F and the "F:" source list; § 3.1 step 7; § 3.3 step 3; § 3.4 step 3; § 4.1 row "E, F" and the bullet on physical contributors; § 5.2–5.5 items on F; § 6
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T03; § 5.1 block T03
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; topic "Volume artefact correction and noise/resolution"

<!-- referenced-by:start -->
## Referenced by

- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [CT standards and performance verification](../topics/ct-standards-and-verification/README.md)
- [Data quality and limits (stage P)](P-data-quality.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Disagreements between sources, and key years](../about/source-disagreements-and-key-years.md)
- [Focal spot, geometric unsharpness and source stability](../topics/xray-physics-and-material-limits/focal-spot-and-source-stability.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [ISO 16610 profile and surface filters](iso-16610-filters.md)
- [Learned segmentation](learned-segmentation.md)
- [Measuring resolution and noise](resolution-and-noise-measurement.md)
- [Multi-scan fusion (stage M)](M-multi-scan-fusion.md)
- [Objects for resolution, image quality and the focal spot](../topics/reference-objects/resolution-and-image-quality-objects.md)
- [Photon statistics, noise and photon starvation](../topics/xray-physics-and-material-limits/photon-statistics-and-noise.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Scale correction (stage G)](G-scale-correction.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md)
- [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md)
<!-- referenced-by:end -->
