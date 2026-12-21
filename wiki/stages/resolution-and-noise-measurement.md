[Home](../README.md) › [Stages](README.md) › [F — Noise and resolution](F-noise-and-resolution.md) › Measuring resolution and noise

# Measuring resolution and noise

How sharp a CT volume is, and how noisy, can be measured from edges, small holes or points, special test bodies, or two repeated scans.
These figures describe the data that surface determination works on, and simulation studies use them to estimate how much each effect moves measured dimensions.

## In brief

- The usual route takes the grey-value profile across an edge ([edge spread function](../glossary/e.md#edge-spread-function)), differentiates it ([line spread function](../glossary/l.md#line-spread-function)) and Fourier transforms it ([modulation transfer function](../glossary/m.md#modulation-transfer-function)).
- [Resolution](../glossary/r.md#resolution) was lower near the edge of the scan field than on the rotation axis in one study.
- An MTF can be estimated from an ordinary image if the blur is Gaussian, without a test object.
- The [point spread function](../glossary/p.md#point-spread-function) of the projections was measured through a pinhole; a 3D PSF of the volume was measured from small beads.
- [Structural resolution](../glossary/s.md#structural-resolution) measures the frequency response on surface data instead of grey values.
- Noise is measured as a [noise power spectrum](../glossary/n.md#noise-power-spectrum) from the difference of two repeat scans.
- In simulation, detector MTF and noise each moved hole-plate dimensions by several micrometres.

## Resolution from edges

- [Spatial resolution](../glossary/s.md#spatial-resolution) varies within the scan volume [Shan et al. 2026](../sources/n/non-uniform-spatial-resolution-xct-mtf_shan_2026.md):
  - Two Nitinol tubes (4.0 mm outer, 3.4 mm inner diameter) were scanned together, one on the [rotation axis](../glossary/c.md#centre-of-rotation) and one at the edge of the stage, in a real scan and in simulation.
  - The edge profile was mapped around the whole outer edge and averaged, then turned into a line spread function and an MTF.
  - Physical scan: MTF-10 wavelength 88.5 µm at the centre against 97.3 µm at the edge; MTF-50 165 against 183 µm.
  - Simulation (no noise, no [scatter](../glossary/s.md#scatter)): MTF-10 63.7 against 67.3 µm; MTF-50 104 against 114 µm.
  - Set-up: 200 kV, 40 µm [voxel](../glossary/v.md#voxel), 3142 projections, magnification 5. Preliminary; one geometry.
- Source and detector blur can be separated [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md):
  - The edge location in [projections](../glossary/p.md#projection) of a tungsten edge is found by an [error-function fit](../glossary/e.md#error-function-edge-model) per row or column; the binned profile gives the MTF.
  - The detector MTF is modelled as a Gaussian times a sinc; the source MTF is the combined MTF divided by it, in several edge orientations.
  - In simulation, the fitted width of an error function across a disc edge gives the blur as a full width at half maximum.
  - Example bench: [scintillator](../glossary/s.md#scintillator) blur 0.34 mm and [focal-spot](../glossary/f.md#focal-spot) blur 0.70 mm (full width at half maximum).
- [Line-pair structures](../glossary/l.md#line-pair-structure) were compared with the MTF from a cylinder edge on the same scans [Staude & Goebbels 2011](../sources/s/spatial-resolution-mtf-line-pairs-ct_staude_2011.md):
  - On a brass body at 12 MeV, both gave nearly the same resolution.
  - On aluminium (200 kV, 35.8 µm voxel) the resolution was about 11 LP/mm at contrast 0.2 without [beam-hardening correction](../glossary/b.md#beam-hardening-correction), and differed strongly after correction.
  - Contrast factors read lower than the MTF because they are normalised differently. Line pairs well below 1 mm cannot be made, so they suit large parts only.
- One beam-hardening study uses the 10 % point of the MTF from an edge as one of its image-quality measures [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md).

## Resolution from an ordinary image

- If the PSF is Gaussian, the logarithm of the image's power spectrum falls linearly with squared frequency at low frequencies; the slope gives the PSF width and so the MTF [Saiga et al. 2018](../sources/m/mtf-estimation-sample-images_saiga_2017.md).
  - No test object is needed. It was validated on images blurred with known PSFs and on a [synchrotron](../glossary/s.md#synchrotron) microtomography section.
  - On that section it agreed with an edge-based MTF within a ±10 % band (as stated).
  - It fails if the PSF is not Gaussian, if noise dominates the spectrum, or if truncation of the image creates spikes.

## Measuring the point spread function

- Projection PSF through a [pinhole plate](../glossary/p.md#pinhole-plate) [Zhang et al. 2014](../sources/p/psf-modeling-image-restoration-cone-beam-ct_zhang_2014.md):
  - A 20 mm lead plate with a 2.5 mm pinhole (the nominal focal-spot size) was imaged with a 450 kV tube and a flat panel.
  - A 2D Gaussian was fitted; its height and width were modelled as polynomials of [tube voltage](../glossary/t.md#tube-voltage) and [grey level](../glossary/g.md#grey-value) over 16 settings from 100 to 400 kV.
  - The fitted widths were about 3.7–4.2 pixels and grew with voltage. The model gives the PSF for other settings without new measurements.
  - It assumes a Gaussian blur that is the same everywhere in the image.
  - The paper also compares other routes: grating, slit and step edge.
- A 3D PSF of the volume was measured from nine small beads (0.2 mm), averaged and modelled as a Gaussian [Song et al. 2022](../sources/v/volume-deconvolution-measured-psf-ct-calcification_song_2022.md).

## Structural resolution

- A cylinder with small aperiodic structures on its side is scanned; surface lines are extracted, Fourier analysed and compared with a reference measurement [Fleßner et al. 2014b](../sources/s/structural-resolution-frequency-response_flessner_2014.md).
  - This gives the frequency response of the whole measurement chain on coordinates, an analogue of the MTF.
  - In simulation at 10 µm voxels, about 50 % of the amplitude passed at 8 /mm, and almost none at 12 /mm.
  - Magnification, focal spot and detector blur shaped the curve; averaging frames changed only the noise.
  - The prototype was laser-cut acrylic with millimetre features; finer structures are needed.

## Noise power spectrum

- Noise power spectra in one, two and three dimensions were measured on a micro-CT by subtracting two identical scans [Ghani et al. 2017](../sources/n/noise-power-micro-ct-system_ghani_2017.md).
  - Regions: 16 overlapping 256 × 256 regions per slice and 24 sub-volumes per volume.
  - With 3672 views the noise power was much lower than with 511 views at equal exposure rate, and similar at equal total exposure.
  - At equal exposure 50 kV was noisier than 90 kV, and a 16 mm tube less noisy than 28 and 56 mm tubes.
  - Noise power was lower in the slice plane than along the axis. The reconstruction filter changed the width and height of the spectrum.
  - One preclinical system; the vendor reconstruction was not documented.

## Effect on dimensions in simulation

- Single effects were switched on and off in simulated scans of a calibrated aluminium [hole plate](../glossary/h.md#hole-plate) with 56 holes [Yosifov et al. 2026](../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md).
  - Largest deviations: [gain correction](../glossary/f.md#flat-field-correction) about 0.018 mm, focal-spot blur about 0.016 mm, detector MTF about 0.010 mm, [Poisson-Gaussian noise](../glossary/p.md#poisson-gaussian-noise-model) about 0.008 mm.
  - Set-up: 110 kV, 20.5 µm voxels. [Beam hardening](../glossary/b.md#beam-hardening) and scatter were not part of the set; one material and geometry.
- Projection noise alone was varied in simulated scans of a titanium and an aluminium test body with 52 [measurands](../glossary/m.md#measurand) [Reuter et al. 2021](../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md).
  - As the [signal-to-noise ratio](../glossary/s.md#signal-to-noise-ratio) fell, form deviations grew in mean, while sizes and distances mainly grew in spread.
  - Titanium gave a higher [contrast-to-noise ratio](../glossary/c.md#contrast-to-noise-ratio) than aluminium at the same signal-to-noise ratio. The simulation was idealised: one energy, no scatter, no blur.

## Gaps and open questions

- Not read: 3D position-dependent PSF mapping by iterative edge blurring (Chen & Ning 2004) and sphere-based 3D MTF papers (Lee 2020); local and global 3D noise power for [FDK](../glossary/f.md#fdk-algorithm) (Baek & Pelc 2011).
- No noise power source for [polychromatic](../glossary/p.md#polychromatic) industrial systems with metal parts.
- No open code for noise power from repeat scans, or for MTF and noise [phantom](../glossary/p.md#phantom) evaluation beyond the [CTSimU toolbox](../software/ctsimu-toolbox.md) routine (Apache-2.0).
- How an MTF value relates to the edge-position bias of threshold-based [surface determination](../glossary/s.md#surface-determination) is open.
- On a post-processed volume ([D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md)) these measures describe the filtered data, not the scanner.

## See also

- [Noise and resolution (stage F)](F-noise-and-resolution.md) — the parent stage page: [denoising](../glossary/d.md#denoising) and [deconvolution](../glossary/d.md#deconvolution).
- [Surface determination (stage I)](I-surface-determination.md) — edge fitting for surface position.
- [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md) — resolution and image-quality tests in standards.
- [Objects for resolution, image quality and the focal spot](../topics/reference-objects/resolution-and-image-quality-objects.md) — test bodies for resolution.
- [Photon statistics, noise and photon starvation](../topics/xray-physics-and-material-limits/photon-statistics-and-noise.md) — counting statistics and detector noise.
- [Measuring the focal spot](../topics/xray-physics-and-material-limits/focal-spot-measurement.md) — standards and methods for measuring the focal spot.
- [Projection correction (stage B)](B-projection-correction.md) — detector and focal-spot effects on the projections.

## Sources

- [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md) — Development of Beam Hardening Correction Algorithms for Industrial Computed Tomography
- [CTSimU toolbox](../software/ctsimu-toolbox.md)
- [Fleßner et al. 2014b](../sources/s/structural-resolution-frequency-response_flessner_2014.md) — Determination of metrological structural resolution of a CT system using the frequency response on surface structures
- [Ghani et al. 2017](../sources/n/noise-power-micro-ct-system_ghani_2017.md) — Noise power characteristics of a micro computed tomography system
- [Reuter et al. 2021](../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md) — Simulative Untersuchung des Einflusses von Bildrauschen auf dimensionelle Messungen mit industriellen Computertomografen
- [Saiga et al. 2018](../sources/m/mtf-estimation-sample-images_saiga_2017.md) — Method for estimating modulation transfer function from sample images
- [Shan et al. 2026](../sources/n/non-uniform-spatial-resolution-xct-mtf_shan_2026.md) — Investigating non-uniformity of spatial resolution in X-ray computed tomography. euspen's 26th International Conference & Exhibition, Krakow, June 2026 (2-page paper, …
- [Song et al. 2022](../sources/v/volume-deconvolution-measured-psf-ct-calcification_song_2022.md) — Improved accuracy and reproducibility of coronary artery calcification features using deconvolution
- [Staude & Goebbels 2011](../sources/s/spatial-resolution-mtf-line-pairs-ct_staude_2011.md) — Ortsauflösung in der Computertomographie – Vergleich von MTF und Linienpaarstrukturen [Spatial resolution in computed tomography – comparison of MTF and line-pair …
- [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md) — Model-based iterative reconstruction for flat-panel cone-beam CT with focal spot blur, detector blur, and correlated noise
- [Yosifov et al. 2026](../sources/p/physical-effects-dimensional-deviations-simulation_yosifov_2026.md) — Investigating the influence of individual physical effects on dimensional measurement deviations using XCT simulations
- [Zhang et al. 2014](../sources/p/psf-modeling-image-restoration-cone-beam-ct_zhang_2014.md) — Point spread function modeling and images restoration for cone-beam CT. arXiv:1406.3157 (submitted to Chinese Physics C)

## Built from

- [areas/T03/digest.md](../../areas/T03/digest.md) — topics 6 and 7; gaps; open questions; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 2.2 "F:" source list; § 3.3 step 3; § 3.4 step 3; § 4.1 bullet on physical contributors; § 5.2; § 5.3 row "3D PSF / MTF"; § 5.4
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T03

<!-- referenced-by:start -->
## Referenced by

- [Data quality and limits (stage P)](P-data-quality.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: L](../glossary/l.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: S](../glossary/s.md)
- [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md)
- [Measuring the focal spot](../topics/xray-physics-and-material-limits/focal-spot-measurement.md)
- [Noise and resolution (stage F)](F-noise-and-resolution.md)
- [Objects for resolution, image quality and the focal spot](../topics/reference-objects/resolution-and-image-quality-objects.md)
- [Photon statistics, noise and photon starvation](../topics/xray-physics-and-material-limits/photon-statistics-and-noise.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Uncertainty from pixels, voxels and quantisation](../topics/uncertainty-and-conformity/discretisation-and-quantisation-uncertainty.md)
- [X-ray detector physics](../topics/xray-physics-and-material-limits/xray-detector-physics.md)
<!-- referenced-by:end -->
