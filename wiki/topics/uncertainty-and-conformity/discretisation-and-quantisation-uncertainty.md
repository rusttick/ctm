[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › Discretisation and quantisation

# Uncertainty from pixels, voxels and quantisation

A CT volume represents a part as a grid of [voxels](../../glossary/v.md#voxel) whose [grey values](../../glossary/g.md#grey-value) come in discrete steps, and both the grid and the steps add [uncertainty](../../glossary/u.md#uncertainty) to anything computed from them.
The general metrology record holds two worked treatments of pixel and voxel effects and one of quantised readings; their use for industrial CT is a transfer the record notes, not one the sources make.

## In brief

- A European worked example gives boundary pixel centres a rectangular uncertainty of ±1/2 pixel (about 0.29 pixel) and propagates it to a computed area.
- The boundary is fitted by a Fourier series whose degree is chosen by information criteria; the same example is GUM-5 example 11.
- A second example models the error of taking the highest pixel as the height of a nanoparticle, and offers a Bayesian inversion.
- Finer pixels improve the estimate but cost time and bring in other instrument effects, so they may not lower the total uncertainty.
- A German expert report models quantisation of a digital reading as a triangular distribution two steps wide.
- No source in this area treats [discretisation uncertainty](../../glossary/d.md#discretisation-uncertainty) for an industrial CT measurement directly.

## Boundaries on a pixel grid

- The EMUE example (a European project on worked uncertainty examples) treats the area of a section outlined on a pixel image [Caebergs & Cox 2021](../../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md).
  - The image is CT-derived and medical; the record notes that the model is purely geometric.
  - Each boundary pixel centre gets a [rectangular](../../glossary/r.md#rectangular-distribution) uncertainty of ±1/2 pixel.
  - The boundary is fitted by a parametric Fourier series; the degree is chosen with information criteria (AICc, BIC).
  - The area and its uncertainty are computed from the fitted coefficients.
- GUM-5 example 11 is built from it [GUM-5](../../sources/g/gum-part5-examples_jcgm_2026.md).
  - Boundary pixel centres get u ≈ 0.29 pixel; Fourier series of increasing degree are fitted, and the degree is chosen by stated criteria.
  - The result is compared with the mean of the inner and outer pixel-union areas.
  - The record notes that the method transfers to any pixel or voxel boundary measurement.

## The highest pixel as a height

- The second EMUE example measures nanoparticle height by atomic force microscopy as the value of the highest pixel [Caebergs & Cox 2021](../../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md).
  - A probabilistic model of the pixel-size effect gives a GUM-style uncertainty.
  - It gives a correction for single particles and for the population, including particles missed altogether.
  - A [Bayesian](../../glossary/b.md#bayesian-inference) inversion corrects and evaluates in one step, as an alternative.
- The authors note the trade-off: finer pixels improve the estimate, but cost time and expose other instrument effects, and may not reduce the total uncertainty.
- Data and source files are on the project's open record.

## Quantised readings

- A German expert report analyses the uncertainty contribution of quantisation in digitally indicating instruments [DKD-E 13-1](../../sources/u/uncertainty-quantisation-dkd-e-13-1_dkd_2020.md).
  - It separates "scale uncertainty", the unknown position of the code transitions, from "rounding uncertainty".
  - Under ideal-quantiser assumptions (no missing codes, monotonic, equal steps, negligible hysteresis, offsets corrected) the two rectangular parts convolve into a triangular distribution two steps wide.
  - Its [standard uncertainty](../../glossary/s.md#standard-uncertainty) is about 0.41·(2a); a normal approximation, 0.5·(2a), slightly overestimates.
  - It is offered as an alternative view, not a binding replacement for the usual ±0.5 digit rectangular term.
  - It is worked on a digital voltmeter; the record notes that relevance to grey-value and voxel quantisation is a transfer, not stated by the source.
  - See [quantisation uncertainty](../../glossary/q.md#quantisation-uncertainty).
- A French [accreditation](../../glossary/a.md#accreditation) guide's worked budget for a ring gauge includes the quantisation of vernier and dial instruments [COFRAC LAB GTA 18](../../sources/d/dimensional-metrology-accreditation-lab-gta-18_cofrac.md).
- The GUM's Type B distributions, rectangular among them, are on [The GUM and measurement models](gum-and-measurement-models.md).

## What this means for CT

- In CT the boundary between materials is found inside a band of partly filled voxels; see [transition band](../../glossary/t.md#transition-band), [stage I (surface determination)](../../stages/I-surface-determination.md) and [Surface determination (stage I)](../../stages/I-surface-determination.md).
- The pixel-boundary example bears on [stage H (interpolation and sampling)](../../stages/H-interpolation.md), where grey values are interpolated between voxel centres; see [Interpolation and sampling (stage H)](../../stages/H-interpolation.md).
- The record links this example to stage H and to the surface-determination track; the CT-specific contributors are on [Uncertainty of the surface position](../../stages/surface-position-uncertainty.md).
- Voxel size itself is a measured, scale-corrected quantity; see [voxel size](../../glossary/v.md#voxel-size) and [Scale correction (stage G)](../../stages/G-scale-correction.md).
- Grey values are stored with a finite [bit depth](../../glossary/b.md#bit-depth); how that quantisation propagates to a dimension is not treated by any source here.

## Gaps and open questions

- No source in this area evaluates voxel discretisation for an industrial CT dimension; both examples are medical or nanometrology.
- The effect of grey-value quantisation on a CT surface position is not treated; the DKD report concerns digital indications.
- How a discretisation term should sit beside the other terms of a CT budget is not addressed.

## See also

- [Measuring resolution and noise](../../stages/resolution-and-noise-measurement.md) — resolution and noise of CT data.
- [Uncertainty of the surface position](../../stages/surface-position-uncertainty.md) — uncertainty of a determined surface.
- [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md) — Bayesian inversion and Monte Carlo propagation.
- [The GUM and measurement models](gum-and-measurement-models.md) — the worked examples of GUM-5.

## Sources

- [Caebergs & Cox 2021](../../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md) — Effect of considering a 2D or 3D image as a set of pixels or voxels on a computed quantity (EMUE-D5-1-PixelVoxelUncertainty, EMUE activity A2.3.1)
- [Comité français d'accréditation COFRAC 2023](../../sources/d/dimensional-metrology-accreditation-lab-gta-18_cofrac.md) — LAB GTA 18 Métrologie dimensionnelle, révision 03 (applicable from 2024-02-01), 23 pp
- [Frieling et al. 2020](../../sources/u/uncertainty-quantisation-dkd-e-13-1_dkd_2020.md) — Expert report DKD-E 13-1 Measurement uncertainty contribution in the quantisation of measurement values
- [JCGM 2026b](../../sources/g/gum-part5-examples_jcgm_2026.md) — Guide to the expression of uncertainty in measurement — Part 5: Examples

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 "Image and voxel discretisation"; L3 coverage (quantisation and discretisation); snowball DKD expert report
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06 (image/voxel discretisation); § 3.1 (contributors named by sources); § 4 track T02 and the stage table (row H)

<!-- referenced-by:start -->
## Referenced by

- [Glossary: D](../../glossary/d.md)
- [Glossary: Q](../../glossary/q.md)
- [Interpolation and sampling (stage H)](../../stages/H-interpolation.md)
- [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md)
- [Measurement uncertainty and conformity](README.md)
- [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md)
- [Surface determination (stage I)](../../stages/I-surface-determination.md)
- [The GUM and measurement models](gum-and-measurement-models.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
- [Uncertainty of the surface position](../../stages/surface-position-uncertainty.md)
<!-- referenced-by:end -->
