[Home](../README.md) › [Stages](README.md) › [L — Registration](L-registration.md) › Uncertainty of a registration

# Uncertainty of a registration

A [registration](../glossary/r.md#registration) is itself a measurement: it estimates a [rigid transformation](../glossary/r.md#rigid-transformation) from noisy data, and that estimate has an [uncertainty](../glossary/u.md#uncertainty).
In CT metrology this uncertainty enters every deviation measured after alignment, yet the research found no source that carries it into CT dimensional results.

## In brief

- The uncertainty of an [iterative closest point](../glossary/i.md#iterative-closest-point) (ICP) result is usually stated as a 6 × 6 [covariance](../glossary/c.md#covariance) over three rotations and three translations.
- It depends on how uncertain the starting pose was, not only on sensor noise.
- Three routes exist in the record: a closed-form estimate, sampling of the pose distribution, and a learned estimate.
- Registration on [fiducials](../glossary/f.md#fiducial) has an analytic error model that predicts the error anywhere on the part.
- All these sources come from robotics or bio-imaging; two CT papers report a registration error as a number, without a budget.

## Covariance of iterative closest point

- One paper derives the ICP covariance on SE(3), the space of rigid motions, in closed form [Brossard et al. 2020](../sources/i/icp-covariance-estimation-3d_brossard_2019.md).
  - Error sources: convergence to a wrong minimum, directions the geometry does not constrain, sensor noise, and sensor bias.
  - Its main point: the spread of ICP results depends on the uncertainty of the initial pose, so a covariance means something only together with that starting distribution.
  - The formula combines initialisation, noise and bias; the part due to local minima is assessed by sampling.
  - It assumes small Gaussian errors and was evaluated on LiDAR (laser range) scans only; the authors published code (licence not checked).
- Bayesian ICP samples the posterior distribution of the pose with [stochastic gradient Langevin dynamics](../glossary/s.md#stochastic-gradient-langevin-dynamics) [Maken et al. 2020](../sources/b/bayesian-icp-motion-uncertainty_maken_2020.md).
  - Wrong pairings, symmetries and noise then show in the samples rather than in a local Gaussian approximation.
  - It aims at the overconfident covariances of closed-form formulas.
  - Against a reference distribution from many ICP runs with perturbed starts, its posterior was closer than the compared estimators.
  - 2000–3000 samples were near-optimal; 6000 were used. Data: household objects and LiDAR scans.
- A learned method predicts the ICP error covariance from the pair of [point clouds](../glossary/p.md#point-cloud) [De Maio & Lacroix 2022](../sources/d/deep-bayesian-icp-covariance_demaio_2022.md).
  - It separates [aleatoric uncertainty](../glossary/a.md#aleatoric-uncertainty) from the data from [epistemic uncertainty](../glossary/e.md#epistemic-uncertainty) of the network.
  - Training data: LiDAR data sets with ground-truth poses; ICP runs on scan pairs give the error labels.
  - It must be trained per sensor and domain.

## Point-based (fiducial) registration

- Point-based registration, rigid or affine, can be written as multivariate linear regression [Potier et al. 2021](../sources/r/registration-error-estimation-framework-correlative_potier_2021.md).
  - This gives an analytic covariance of the [target registration error](../glossary/t.md#target-registration-error) at any point, with a 95 % error ellipse.
  - The [fiducial localisation error](../glossary/f.md#fiducial-localisation-error) may differ by direction and from fiducial to fiducial.
  - In simulation the ellipses covered close to 95 %; [leave-one-out cross-validation](../glossary/l.md#leave-one-out-cross-validation) underestimated the error.
  - The source comes from correlative microscopy; the record keeps it because the mathematics does not depend on the imaging method.
  - The noise model must be known or estimated. Code: ec-clem (licence not checked).
- [Multi-sphere standards](../glossary/m.md#multi-sphere-standard) are named in the record as fiducials for registering scans; see [Sphere-based standards](../topics/reference-objects/sphere-based-length-standards.md).

## Registration error reported in CT

- CAD-to-radiograph registration of turbine blades: 0.05–0.1 pixel in noise-free simulation and 0.36–0.42 pixel root-mean-square against CT-derived values [Valtchanov et al. 2025](../sources/g/gas-turbine-blade-3d2d-registration-ct_valtchanov_2025.md).
  - Noisy simulation was about one order of magnitude worse; redundant views could bias the result.
- CAD-to-CT alignment by ICP: over 20 repeated registrations on one test part, the mean registration error was considerably lower than the part's deviations (mean 0.27 mm, maximum 1.93 mm) [Malik et al. 2008](../sources/v/variance-comparison-volumetric-industrial-ct_malik_2008.md).
  - One run with badly chosen control points gave a large error.
  - The authors note that the registration error is part of what a deviation map shows.

## Where the chain breaks

- No source links a registration covariance to CT dimensional results.
- The ICP covariance formulas come from LiDAR odometry and assume small Gaussian errors or sampled posteriors.
- Covariance of point clouds and fitting methods is held elsewhere in the record; registration covariance is the missing link between them ([Uncertainty from end to end](../threads/uncertainty-end-to-end.md)).
- No source asks whether registration residuals should carry the surface-position uncertainty of each scan ([Uncertainty of the surface position](surface-position-uncertainty.md)).

## Gaps and open questions

- No CT-specific registration [uncertainty budget](../glossary/u.md#uncertainty-budget) was found.
- Not yet covered by the research: further registration-uncertainty work it names as follow-up, such as Censi (2007), Landry (2019, CELLO-3D) and arXiv:2412.20612.

## See also

- [Registration (stage L)](L-registration.md) — the parent stage page.
- [Point-set registration: ICP and global methods](point-set-registration.md) — the ICP methods whose covariance is estimated here.
- [Uncertainty (stage Q)](Q-uncertainty.md) — combining contributors into a measurement uncertainty.
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md) — uncertainty frameworks in general.
- [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md) — the GUM method and building measurement models.
- [Comparing and combining measurement results](../topics/uncertainty-and-conformity/comparing-and-combining-results.md) — comparing and combining results with stated uncertainties.

## Sources

- [Brossard et al. 2020](../sources/i/icp-covariance-estimation-3d_brossard_2019.md) — A New Approach to 3D ICP Covariance Estimation
- [De Maio & Lacroix 2022](../sources/d/deep-bayesian-icp-covariance_demaio_2022.md) — Deep Bayesian ICP Covariance Estimation
- [Maken et al. 2020](../sources/b/bayesian-icp-motion-uncertainty_maken_2020.md) — Estimating Motion Uncertainty with Bayesian ICP. arXiv:2004.07973 (ICRA 2020)
- [Malik et al. 2008](../sources/v/variance-comparison-volumetric-industrial-ct_malik_2008.md) — Variance Comparison for Volumetric Industrial CT Data
- [Potier et al. 2021](../sources/r/registration-error-estimation-framework-correlative_potier_2021.md) — A Registration Error Estimation Framework for Correlative Imaging
- [Valtchanov et al. 2025](../sources/g/gas-turbine-blade-3d2d-registration-ct_valtchanov_2025.md) — Accurate Reconstruction of Gas Turbine Blade Geometry Using 3D/2D Rigid Registration and CT View Optimization

## Built from

- [areas/T04/digest.md](../../areas/T04/digest.md) — overview; topic 3; gaps; saturation; cross-references (P0-09 fiducials, T01)
- [overviews/T12.md](../../overviews/T12.md) — § 4.1 row L; § 5.2

<!-- referenced-by:start -->
## Referenced by

- [Comparing and combining measurement results](../topics/uncertainty-and-conformity/comparing-and-combining-results.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: A](../glossary/a.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: L](../glossary/l.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: T](../glossary/t.md)
- [Point-set registration: ICP and global methods](point-set-registration.md)
- [Processing stages](README.md)
- [Propagating uncertainty through point clouds and fitted features](point-cloud-uncertainty-propagation.md)
- [Registration (stage L)](L-registration.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
