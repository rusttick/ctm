[Home](../README.md) › [Stages](README.md) › [Q — Uncertainty](Q-uncertainty.md) › Propagating uncertainty through point clouds

# Propagating uncertainty through point clouds and fitted features

Analytical propagation computes the [uncertainty](../glossary/u.md#uncertainty) of a result from the uncertainties of its inputs by formulas, instead of repeating the measurement.
For coordinate measurements it starts from the [covariance](../glossary/c.md#covariance) of the measured points and carries it into fitted features and dimensions; the models found were built for [coordinate measuring machines](../glossary/c.md#coordinate-measuring-machine) and would need a covariance for CT points as input.

## In brief

- The [law of propagation of uncertainty](../glossary/l.md#law-of-propagation-of-uncertainty) of the [GUM](../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement) carries standard uncertainties and covariances through a linearised model; Supplement 2 extends it to many outputs.
- A [Gaussian process](../glossary/g.md#gaussian-process) error model gives the covariance of a whole [point cloud](../glossary/p.md#point-cloud) from a few parameters, tuned so the machine stays consistent with its [maximum permissible error](../glossary/m.md#maximum-permissible-error).
- [Sensitivity matrices](../glossary/s.md#sensitivity-matrix) carry a point-cloud covariance into the parameters of [least-squares features](../glossary/l.md#least-squares-fit) without Monte Carlo.
- A second method reduces a feature to an [essential point set](../glossary/e.md#essential-point-set) with closed-form equations.
- No source gives the covariance of a CT point cloud, so the chain from CT data to these methods is not closed.

## The law of propagation

- The GUM writes a [measurement model](../glossary/m.md#measurement-model) Y = f(X1, …, XN) and evaluates input uncertainties by [Type A evaluation](../glossary/t.md#type-a-evaluation) (statistics) or [Type B evaluation](../glossary/t.md#type-b-evaluation) (other information) [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md).
  - The law of propagation combines them by a first-order Taylor series, with covariances.
  - The [expanded uncertainty](../glossary/s.md#standard-uncertainty) is the combined uncertainty times a [coverage factor](../glossary/c.md#coverage-factor) k, chosen from the [effective degrees of freedom](../glossary/e.md#effective-degrees-of-freedom).
  - Stated limits: it relies on linearisation and on a roughly normal output distribution.
- Supplement 2 extends this to several outputs, with covariance matrices, sensitivity matrices and coverage regions [GUM Supplement 2 (JCGM 102)](../sources/g/gum-supplement2-multivariate_jcgm_2011.md).
  The record notes it fits cases where one measurement gives several correlated outputs, such as the parameters of a fitted feature.

## Covariance of a point cloud

- The European project EUCoM wrote guidelines for two methods that give an uncertainty before any measurement is made [Forbes et al. 2022](../sources/e/eucom-d2-report_euramet_2022.md).
  - Inputs come from the acceptance-test characteristics of the machine (length error, probing size and [form errors](../glossary/f.md#form-error)).
  - Only the contents and introduction of this 207-page report were read.
- Method B1 writes the uncertainty of m points as a 3m × 3m covariance matrix [EUCoM consortium 2022](../sources/e/eucom-final-publishable-report_euramet_2022.md).
  - It comes from a reduced model of geometry errors (scale and squareness), with a length scale that sets how strongly nearby points are correlated.
  - The model is tuned so that the machine is plausibly consistent with its maximum permissible errors; sensitivity matrices then propagate it.
- A related paper writes each coordinate error as an explicit function of influence factors, kinematic and probing [Forbes 2024](../sources/c/cmm-influence-factors-length-uncertainty_forbes_2024.md).
  - The errors are Gaussian processes with an amplitude and a length scale; the covariance follows directly, with no optimisation or Monte Carlo.
  - The resulting length uncertainty is compared with the length maximum permissible error.
  - It models plausible behaviour, not an error correction, and is approximate by design.
- Method B2 reduces the point cloud to as many points as the feature has [degrees of freedom](../glossary/d.md#degrees-of-freedom), for example four for [flatness](../glossary/f.md#flatness), and solves closed-form equations [EUCoM consortium 2022](../sources/e/eucom-final-publishable-report_euramet_2022.md).
  Distance errors are bounded by the length maximum permissible error.

## From points to fitted features

- Sensitivity matrices were computed for least-squares planes, spheres, cylinders, cones, circles and partial features [Forbes 2022](../sources/s/sensitivity-gaussian-associated-features_forbes_2022.md).
  - The covariance of the fitted parameters then follows from the point covariance by the law of propagation.
  - Tables give a priori uncertainties for a planned point layout when all points share one variance; the matrices also serve general covariances.
  - It can be done in a spreadsheet.

## Validation

- In the project's [validation](../glossary/v.md#validation) campaign, method B1, tested on a hyperbolic paraboloid, gave a higher uncertainty than the reference and than method A [Frese et al. 2022](../sources/e/eucom-d3-d4-report_euramet_2022.md).
- The B methods were under study for a possible ISO 15530-5 [EUCoM consortium 2022](../sources/e/eucom-final-publishable-report_euramet_2022.md).

## What this means for CT

- These methods do not care where the points came from, once a point cloud and its covariance exist.
- For CT the covariance would have to come from [surface determination](../glossary/s.md#surface-determination) and the stages before it; no open source gives it.
  A statistical point-cloud model that might transfer to CT was recorded but not read [Senin et al. 2021](../sources/s/statistical-point-cloud-uncertainty_senin_2021.md).
- Data that enter as a mesh ([D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md)) have lost every grey-value contributor: surface determination, [segmentation](../glossary/s.md#segmentation) and noise.
- The uncertainty of the alignment before fitting is on [Uncertainty of a registration](registration-uncertainty.md); software and point count as contributors are on [Dimensional evaluation (stage N)](N-dimensional-evaluation.md).

## Open-source tools

- [EUCoM open software](../software/eucom-open-software.md) (CC-BY-NC-3.0, a non-commercial licence): workbooks for method A, for B1 machine models with sensitivity matrices of plane and cylinder fits, and for B2.
  The error models are specific to coordinate measuring machines; the workbooks were not opened in the record.
- [GTC](../software/gum-tree-calculator.md) (MIT): first-order GUM propagation with [correlations](../glossary/c.md#correlation), degrees of freedom and an [uncertainty budget](../glossary/u.md#uncertainty-budget).
- [uncertainties](../software/uncertainties.md) (BSD-3-Clause): first-order propagation through calculations with correlated variables, without a GUM budget.

## Gaps and open questions

- No source gives the covariance of a CT point cloud, and none quantifies CT uncertainty from a mesh alone.
- Two related papers by the project's author were not fetched: numerical artefacts with spatially correlated form errors, and approximate machine models.

## See also

- [Uncertainty (stage Q)](Q-uncertainty.md) — the parent stage page.
- [Experimental uncertainty routes](experimental-uncertainty-routes.md) — method A, the measured counterpart.
- [Fitting geometric elements](fitting-geometric-elements.md) — the fits whose parameters these matrices describe.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — where this sits in the whole chain.
- [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md) — the GUM method and building measurement models.
- [Monte Carlo, multivariate and Bayesian evaluation](../topics/uncertainty-and-conformity/monte-carlo-and-bayesian-evaluation.md) — Monte Carlo and multivariate propagation.
- [Task-specific uncertainty in coordinate measurement](../topics/uncertainty-and-conformity/task-specific-dimensional-uncertainty.md) — task-specific uncertainty and research on CMM uncertainty.

## Sources

- [EUCoM consortium 2022](../sources/e/eucom-final-publishable-report_euramet_2022.md) — Final publishable report, EMPIR 17NRM03 EUCoM "Standards for the evaluation of the uncertainty of coordinate measurements in industry"
- [EUCoM open software](../software/eucom-open-software.md)
- [Forbes 2022](../sources/s/sensitivity-gaussian-associated-features_forbes_2022.md) — Sensitivity analysis for Gaussian-associated features
- [Forbes 2024](../sources/c/cmm-influence-factors-length-uncertainty_forbes_2024.md) — CMM influence factors and uncertainty associated with length measurement
- [Forbes et al. 2022](../sources/e/eucom-d2-report_euramet_2022.md) — EUCoM Deliverable D2: guidelines on uncertainty of coordinate measurements a priori using type B evaluation
- [Frese et al. 2022](../sources/e/eucom-d3-d4-report_euramet_2022.md) — EUCoM Deliverables D3 and D4: validation report describing results of uncertainty evaluations (against the GUM) of the developed methods, prismatic and freeform
- [GUM Tree Calculator](../software/gum-tree-calculator.md)
- [JCGM 2008a](../sources/g/gum-jcgm100_jcgm_2008.md) — Evaluation of measurement data — Guide to the expression of uncertainty in measurement
- [JCGM 2011](../sources/g/gum-supplement2-multivariate_jcgm_2011.md) — Evaluation of measurement data — Supplement 2 to the GUM — Extension to any number of output quantities
- [Senin et al. 2021](../sources/s/statistical-point-cloud-uncertainty_senin_2021.md) — Statistical point cloud model to investigate measurement uncertainty in coordinate metrology
- [uncertainties](../software/uncertainties.md)

## Built from

- [areas/T01/digest.md](../../areas/T01/digest.md) — topic 3; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 2.5 row Q (D4 cell); § 3.5 step 8; § 4.1 row N
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table (GTC, uncertainties, EUCoM open software)

<!-- referenced-by:start -->
## Referenced by

- [Experimental uncertainty routes](experimental-uncertainty-routes.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: L](../glossary/l.md)
- [Glossary: S](../glossary/s.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Monte Carlo, multivariate and Bayesian evaluation](../topics/uncertainty-and-conformity/monte-carlo-and-bayesian-evaluation.md)
- [Processing stages](README.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Task-specific uncertainty in coordinate measurement](../topics/uncertainty-and-conformity/task-specific-dimensional-uncertainty.md)
- [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
