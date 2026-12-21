[Home](../README.md) › [Stages](README.md) › H — Interpolation and sampling

# Interpolation and sampling (stage H)

A CT volume holds one [grey value](../glossary/g.md#grey-value) per [voxel](../glossary/v.md#voxel), but surfaces and measuring points fall between the voxel centres, so software has to estimate the values in between.
This stage covers how that estimate is made, and how far the choice of method can move a measured surface.

Previous: [stage G (scale correction)](G-scale-correction.md) · Next: [stage I (surface determination)](I-surface-determination.md) · Works on: [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) and [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md); [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md) only for surfaces fitted to points

## In brief

- Classical [interpolation](../glossary/i.md#interpolation) kernels (nearest, linear, cubic, B-spline) are part of general image libraries.
  The research found no study of their effect on CT dimensional results.
- The interpolation order is itself a source of [uncertainty](../glossary/m.md#measurement-uncertainty): linear and higher-order interpolants put an [iso-surface](../glossary/i.md#iso-surface) in different places.
- Probabilistic interpolation gives each voxel a mean and a variance, for example with a [Gaussian process](../glossary/g.md#gaussian-process).
  It needs a reconstruction that outputs such distributions.
- [Partial-volume](../glossary/p.md#partial-volume-effect) models describe voxels that straddle an interface as a blend of materials.
- Representing a part as voxels adds an [uncertainty](../glossary/u.md#uncertainty) of its own, which can be modelled.
- Open code exists only for the classical kernels; none was found for probabilistic interpolation.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): all D2 options on one's own reconstruction.
  In addition, reconstructions that give a distribution per voxel (Gaussian process or [Markov chain Monte Carlo](../glossary/m.md#markov-chain-monte-carlo)); no open code was found for them.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): all D2 options on one's own reconstruction; Gaussian-process reconstruction works from [projections](../glossary/p.md#projection) as at D0.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): classical kernels; interpolation order as model uncertainty; probabilistic level crossing; blurred-interface mixture models; voxel [discretisation uncertainty](../glossary/d.md#discretisation-uncertainty).
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2. The noise-based models assume noise that [filtering](../glossary/f.md#filtering) has since changed.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): no grid is left. A surface with a variance field can be fitted to oriented points; no open code was found.
  The pipeline outline for D4 lists grid interpolation as not applicable.

## Method families

### Classical interpolation kernels

- Nearest-neighbour, linear, cubic and B-spline kernels estimate a value from the neighbouring grid points.
- A search for studies of kernel choice (nearest, linear, cubic, B-spline, Lanczos) on CT dimensional results returned only medical and radiomics items.
- None of the papers read states whether a voxel coordinate refers to the voxel's centre or its corner.
  Several volume formats leave this unstated too (see [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md)).

### Interpolation order as model uncertainty

- [Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md) compares [marching cubes](../glossary/m.md#marching-cubes) vertices from linear interpolation with vertices from cubic and [WENO interpolation](../glossary/w.md#weno-interpolation).
- The difference at each vertex serves as an approximate error map; an interactive tool lets the user query it.
- Cells whose corner values all lie on one side of the iso-value can still hide pieces of surface.
  Local cubic polynomials in such cells recover these "hidden features".
- The estimate is relative to the other interpolants, not to the true surface, which is usually unknown (stated by the authors).
- Tested on synthetic, simulation and real-world scalar fields, not on CT data.

### Sub-voxel position from local derivatives

- [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md) fits a third-order Taylor expansion to the grey-value profile along the gradient.
  The surface point is placed at the maximum of the gradient, between voxel centres.
- The method is described in full on [Surface determination (stage I)](I-surface-determination.md).

### Probabilistic interpolation

- Gaussian-process regression can serve as the reconstruction itself [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md).
  The posterior mean is the image; the diagonal of the posterior [covariance](../glossary/c.md#covariance) is an uncertainty per pixel.
- That paper is 2D only; a 3D extension slice by slice is said to be possible, and the cost of the inference is a stated limitation.
- [Bayesian reconstruction](../glossary/b.md#bayesian-reconstruction) by Markov chain Monte Carlo gives a distribution per voxel, reduced to a central, an upper and a lower volume
  [Khoeiniha et al. (about 2025)](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md).
- A variational Bayesian reconstruction returns a posterior variance per voxel, for a small region only because of memory cost
  [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md).
- [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction) gives a grey-value distribution per voxel from the uncertainty of the scanner geometry
  [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md).
- [Probabilistic marching cubes](../glossary/p.md#probabilistic-marching-cubes) turn a per-voxel mean and covariance into a [level-crossing probability](../glossary/l.md#level-crossing-probability) for each cell
  [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md).
- How these outputs lead to surface uncertainty is on [Uncertainty of the surface position](surface-position-uncertainty.md).

### Partial-volume and mixed-voxel models

- The blurred interface mixture model adds Gaussian-blurred interface terms to a [Gaussian mixture model](../glossary/g.md#gaussian-mixture-model) of grey values and gradient magnitudes
  [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md).
- Fitted to an unsegmented volume, its parameters give [volume fractions](../glossary/v.md#volume-fraction), interface areas, blur width and noise level.
- On fuel-cell electrode data from X-ray ptychography it gave volume fractions with standard deviations of 0.5–1 %.
  The data did not come from a laboratory cone-beam source.
- Its interface area avoided the surface-area bias of marching cubes on artificial data.
- It assumes isotropic Gaussian blur and homogeneous phases; the authors state that beam-hardening and shading artefacts would violate the model.
- A survey of multi-material volumes separates [fraction fields](../glossary/m.md#material-fraction-field) (a share of each material per voxel) from label fields (one material per voxel)
  [Fayolle et al. 2021](../sources/m/multi-material-volumes-modeling_fayolle_2021.md).

### Voxel discretisation uncertainty

- [Caebergs & Cox 2021](../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md) gives boundary pixel centres a rectangular ±1/2-pixel uncertainty.
  A Fourier-series boundary is fitted, and the area and its uncertainty follow from the coefficients.
- The examples are medical and nanometrology; the record notes that the geometric model transfers to industrial CT.
- Finer pixels improve the estimate but cost time and expose other instrument effects, so total uncertainty need not fall.

### Surfaces with a variance field, fitted to points

- Stochastic [Poisson surface reconstruction](../glossary/p.md#poisson-surface-reconstruction) recasts the fitting of a surface to oriented points as a Gaussian process
  [Sellán & Jacobson 2022](../sources/s/stochastic-poisson-surface-reconstruction_sellan_2022.md).
- The surface is the zero [level set](../glossary/l.md#level-set) of the mean; the variance gives the probability that a point in space lies inside the solid or on its surface.
- It also supports "where to scan next" queries. It needs point normals and is not specific to CT.

## Open-source tools

- [ITK](../software/itk.md) (Apache-2.0) and [SimpleITK](../software/simpleitk.md) (Apache-2.0) provide resampling and interpolators.
- The synthesis also lists [scikit-image](../software/scikit-image.md) (BSD-3-Clause) for classical kernels.
- The tool survey found no open tool for probabilistic interpolation, and no open code for the reconstructions that output per-voxel distributions.
- FunMC2, a multi-core and GPU filter named in the probabilistic marching cubes paper, is author code whose licence was not checked.
- At [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md), no open code was found for a Gaussian-process or stochastic Poisson surface.

## Uncertainty

- This stage can pass on three things: per-voxel distributions, if the reconstruction made them; per-vertex differences between interpolation orders; and the discretisation uncertainty.
- No reconstructed-volume export in any source carries per-voxel variance.
  The Monte Carlo reconstruction paper names storage as its limit (50 trials).
- Level-crossing values are probabilities of position within a cell, not length uncertainties.
- At [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md), filtering has changed the noise that the probabilistic models assume.
- The whole chain is traced on [Uncertainty from end to end](../threads/uncertainty-end-to-end.md).

## Gaps and open questions

- No source on the effect of the resampling kernel on CT dimensional results.
- Voxel centre or corner: the convention is unstated in the papers read and in several formats.
  Which spacing counts as "the calibrated [voxel size](../glossary/v.md#voxel-size)" after rescaling is also open.
- No source turns per-voxel variance into a [standard uncertainty](../glossary/s.md#standard-uncertainty) per surface point with [metrological traceability](../glossary/m.md#metrological-traceability).
- Not read: the original probabilistic marching cubes papers (Pöthkow, Weber and Hege 2011; Pöthkow, Petz and Hege 2012) and the possibilistic variant (He et al. 2015).
- Gaussian-process implicit surfaces from robotics appeared in searches but were not read.

## See also

- [Surface determination (stage I)](I-surface-determination.md) — places the surface using the interpolated values.
- [Uncertainty of the surface position](surface-position-uncertainty.md) — what the probabilistic methods say about where a surface lies.
- [Segmentation (stage J)](J-segmentation.md) — mixture models with blurred interfaces are also segmentation methods.
- [Surface representation (stage K)](K-surface-representation.md) — marching cubes and other ways to turn a level into a mesh.
- [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md) — voxel coordinate conventions and voxel size in file formats.
- [Uncertainty from pixels, voxels and quantisation](../topics/uncertainty-and-conformity/discretisation-and-quantisation-uncertainty.md) — worked examples of uncertainty from pixel grids, and what they mean for voxels.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — how uncertainty passes from stage to stage.

## Sources

- [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md) — Data-Driven Computation of Probabilistic Marching Cubes for Efficient Visualization of Level-Set Uncertainty
- [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md) — A physical model for microstructural characterization and segmentation of 3D tomography data
- [Caebergs & Cox 2021](../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md) — Effect of considering a 2D or 3D image as a set of pixels or voxels on a computed quantity (EMUE-D5-1-PixelVoxelUncertainty, EMUE activity A2.3.1)
- [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) — Bayesian iterative reconstruction methods for 3D X-ray computed tomography
- [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md) — Simultaneous Reconstruction and Uncertainty Quantification for Tomography
- [Fayolle et al. 2021](../sources/m/multi-material-volumes-modeling_fayolle_2021.md) — Modeling and Visualization of Multi-material Volumes
- [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) — Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography
- [ITK](../software/itk.md)
- [Khoeiniha et al. 2025](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md) — Bayesian Uncertainty Quantification and Regularized Reconstruction for CT-Based Dimensional Metrology
- [Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md) — Estimation and Visualization of Isosurface Uncertainty from Linear and High-Order Interpolation Methods
- [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md) — A Surface Determination Technique for Dimensional and Geometrical Analysis in Industrial X-ray Computed Tomography
- [scikit-image](../software/scikit-image.md)
- [Sellán & Jacobson 2022](../sources/s/stochastic-poisson-surface-reconstruction_sellan_2022.md) — Stochastic Poisson Surface Reconstruction
- [SimpleITK](../software/simpleitk.md)

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row H
- [areas/T02/digest.md](../../areas/T02/digest.md) — topics 3, 4 and 5; data levels; gaps carried on
- [overviews/T12.md](../../overviews/T12.md) — § 2.2 row H and the "H:" source list; § 3.1 step 10; § 3.3 step 6; § 3.4 step 6; § 3.5; § 4.1 row "H, I"; § 5.1; § 5.4; § 6.4
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T02; § 5.1 block T02
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; topic "Interpolation, surface determination"

<!-- referenced-by:start -->
## Referenced by

- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [CT data formats and metadata](../topics/ct-data-formats/README.md)
- [Gaps and open questions](../threads/gaps-and-open-questions.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: I](../glossary/i.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: T](../glossary/t.md)
- [Glossary: W](../glossary/w.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Multi-material interfaces](multi-material-interfaces.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Scale correction (stage G)](G-scale-correction.md)
- [Segmentation (stage J)](J-segmentation.md)
- [Surface determination (stage I)](I-surface-determination.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Surface representation (stage K)](K-surface-representation.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty from pixels, voxels and quantisation](../topics/uncertainty-and-conformity/discretisation-and-quantisation-uncertainty.md)
- [Uncertainty of the surface position](surface-position-uncertainty.md)
- [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md)
<!-- referenced-by:end -->
