[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › The GUM and measurement models

# The GUM and measurement models

The [GUM](../../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement) (Guide to the expression of [uncertainty](../../glossary/u.md#uncertainty) in measurement) is the internationally agreed way to evaluate and state [measurement uncertainty](../../glossary/m.md#measurement-uncertainty); since 2017 the name covers a whole suite of documents.
This page describes the core method, its 2026 amendment on non-linear models, the guidance on building a [measurement model](../../glossary/m.md#measurement-model), the worked examples, and the NIST and German texts that restate or parallel them.

## In brief

- The suite (list of 2026): JCGM 100 with Amendment 1, JCGM 101, 102 and 106, and the parts GUM-1, GUM-5 and GUM-6.
- An evaluation has three stages: formulate ([measurand](../../glossary/m.md#measurand), model, knowledge of inputs), propagate, report.
- The core method combines standard uncertainties of the inputs through a first-order model, with their [covariances](../../glossary/c.md#covariance), and multiplies by a [coverage factor](../../glossary/c.md#coverage-factor).
- That relies on linearisation; Amendment 1 says to use Monte Carlo or second-order terms when a model is significantly non-linear.
- GUM-6 is about building the model: multi-stage models, model choice and model uncertainty, statistical and Bayesian models.
- NIST separates measurement equations from [observation equations](../../glossary/o.md#observation-equation) and accepts both bottom-up and top-down evaluation.
- GUM-5 collects worked examples, one of them on the effect of pixels on a computed area.

## The GUM suite

- The introduction to the suite replaces the 2009 introduction document [GUM-1](../../sources/g/gum-part1-introduction_jcgm_2023.md).
  - It explains why uncertainty is evaluated and maps each document to the step it governs.
  - It states that since 2017 the whole portfolio of JCGM working group 1 is called "the GUM".
  - A one-page JCGM list dated 2026-08-12 names the current members: JCGM 100:2008 (English and French) with Amendment 1:2026, JCGM 101:2008, JCGM 102:2011, JCGM 106:2012, GUM-1:2023, GUM-5:2026 and GUM-6:2020.
  - Supplement 3 (modelling) and a document on concepts and basic principles were announced in 2009; their status was not checked.
- All JCGM documents are free to download; their terms forbid rewriting and republishing the text.
- Monte Carlo and multivariate propagation (JCGM 101 and 102) are on [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md); [conformity assessment](../../glossary/c.md#conformity-assessment) (JCGM 106) is on [Decision rules and the risk of wrong decisions](decision-rules-and-conformity-risk.md).

## The core method (JCGM 100)

- The measurand Y is expressed as a model Y = f(X1, …, XN) of input quantities [GUM (JCGM 100)](../../sources/g/gum-jcgm100_jcgm_2008.md).
- Each input gets a [standard uncertainty](../../glossary/s.md#standard-uncertainty), evaluated either statistically from repeated observations ([Type A evaluation](../../glossary/t.md#type-a-evaluation)) or by other means ([Type B evaluation](../../glossary/t.md#type-b-evaluation)).
  - Type B evaluations use assumed distributions: [rectangular](../../glossary/r.md#rectangular-distribution), triangular, trapezoidal or U-shaped.
  - Known systematic effects are corrected, and the correction carries its own uncertainty.
- The [law of propagation of uncertainty](../../glossary/l.md#law-of-propagation-of-uncertainty) combines them by a first-order Taylor series with [sensitivity coefficients](../../glossary/s.md#sensitivity-matrix) and covariances, giving the combined standard uncertainty.
- The expanded uncertainty is U = k·u_c; the coverage factor k comes from the [effective degrees of freedom](../../glossary/e.md#effective-degrees-of-freedom) by the Welch–Satterthwaite formula.
- The contributions are listed in an [uncertainty budget](../../glossary/u.md#uncertainty-budget).
- Annexes give the rationale and worked examples, among them a gauge-block calibration.
- Stated limits: the law of propagation relies on linearisation, and the coverage-factor approach assumes an output that is roughly normal or a scaled t distribution.

## Non-linear models: Amendment 1

- The five-page amendment of 2026 adds a note to the GUM [GUM Amendment 1](../../sources/g/gum-amendment1-nonlinearity_jcgm_2026.md):
  - for a significantly non-linear model, apply the [Monte Carlo method](../../glossary/m.md#monte-carlo-method) of JCGM 101 or include higher-order Taylor terms in the estimate;
  - for independent normal inputs it gives the second-order bias of the estimate: half the sum of second derivatives times variances;
  - it revises the gauge-block example to show two second-order terms that are not negligible there.
- The record notes that the DOI printed in the suite list differs from the path used on the publisher's page.

## Building the measurement model (GUM-6)

- GUM-6 gives guidance on the model that every evaluation needs [GUM-6](../../sources/g/gum-part6-measurement-models_jcgm_2020.md).
- It covers:
  - specifying the measurand; theoretical, empirical and hybrid models; models from differential equations;
  - fitness for purpose and approximations, and loss of numerical accuracy;
  - multi-stage models, where the outputs of one stage feed the next;
  - identifying effects, adding well and poorly understood ones, effects shared between inputs ([correlation](../../glossary/c.md#correlation)), and drift;
  - statistical models: observation equations, calibration, homogeneity, adjustment, time series and Bayesian models;
  - model selection, model uncertainty and checks of model adequacy;
  - explicit and implicit, univariate and multivariate, and complex models, including use beyond the validated range.
- A multi-stage model matches the structure of a CT chain, in which each stage feeds the next; [Uncertainty (stage Q)](../../stages/Q-uncertainty.md) shows how far the record carries this.

## Measurement and observation equations (NIST)

- NIST adopted the GUM approach as policy in Technical Note 1297 [NIST TN 1297](../../sources/g/guidelines-expressing-uncertainty-nist_taylor_1994.md).
  - The 25-page note restates Type A and Type B evaluation and expanded uncertainty, with k = 2 as the NIST default.
- Technical Note 1900 complements it with a four-step procedure: measurand and model; inputs; evaluation; result [NIST TN 1900](../../sources/s/simple-guide-uncertainty-nist_possolo_2015.md).
  - A measurement equation gives the output as a function of the inputs, for GUM or Monte Carlo propagation.
  - An observation equation is a statistical model of the data, estimated by maximum likelihood, Bayesian or other statistical methods.
  - Both bottom-up evaluation (a budget) and [top-down evaluation](../../glossary/t.md#top-down-uncertainty-evaluation) (for example from proficiency tests) are allowed.
  - A result may be reported as a standard uncertainty, a coverage region or a full distribution.
  - Its 35 worked examples include [gauge blocks](../../glossary/g.md#gauge-block), a load-cell calibration, a Weibull strength, random-effects consensus values and model selection.
  - It names the NIST Uncertainty Machine, a web application; the status of its code was not checked.
- An IUPAC technical report gives a compact tutorial on classical and Bayesian evaluation, with annotated code for every example [IUPAC brief guide](../../sources/b/brief-guide-measurement-uncertainty-iupac_possolo_2024.md).
  - It covers measurement models, Gauss's formula (first-order propagation), maximum likelihood, Monte Carlo, non-parametric and Bayesian methods, and reporting.

## Worked examples (GUM-5)

- GUM-5 is a 145-page compendium; each example states measurand, model, propagation and interpretation [GUM-5](../../sources/g/gum-part5-examples_jcgm_2026.md).
- Examples include linear [interpolation](../../glossary/i.md#interpolation), simple linear models with normal and rectangular inputs, second-order effects in a mass calibration, gauge-block calibration, and least squares against Bayesian evaluation for a torque calibration.
- Others treat [conformity](../../glossary/c.md#conformity) assessment with a [decision rule](../../glossary/d.md#decision-rule), homogeneity of reference materials and a multivariate temperature measurement.
- Example 11 computes the uncertainty of an area outlined on a pixel image; see [Uncertainty from pixels, voxels and quantisation](discretisation-and-quantisation-uncertainty.md).
- Several examples came from the European project "Examples of Measurement Uncertainty Evaluation" (EMUE), which published its examples with data and code [EMUE pixel and voxel example](../../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md).

## The German line: DIN 1319

- DIN 1319 Part 3 evaluates value and uncertainty of a single measurand, measured directly or computed by a known function [DIN 1319](../../sources/d/din-1319-series_din.md).
  - A secondary source states that it applies also to computer-simulated measurements.
- Part 4 treats more general cases, such as least-squares adjustment and several measurands evaluated together.
- Part 4, with the GUM, is the basis of the VDI/VDE guideline on analytical budgets for [coordinate measuring machines](../../glossary/c.md#coordinate-measuring-machine); see [Task-specific uncertainty in coordinate measurement](task-specific-dimensional-uncertainty.md).
- The Bayesian theory said to underlie Part 4 is on [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md).

## How the GUM reaches CT

- [Uncertainty (stage Q)](../../stages/Q-uncertainty.md) shows how the frameworks are applied to CT, and its sub-pages give the routes: [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md), [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md) and [Propagating uncertainty through point clouds and fitted features](../../stages/point-cloud-uncertainty-propagation.md).
- Laboratory guides that turn the GUM into procedures are on [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md).

## Gaps and open questions

- The status of the announced Supplement 3 (modelling) and the concepts document was not checked.
- The ISO editions of the GUM (ISO/IEC Guide 98 parts) were not recorded.
- The paper describing the NIST Uncertainty Machine was not read (closed access).
- When a multi-stage model of a whole CT chain is fit for purpose is not addressed by any source in this area.

## See also

- [Metrology vocabulary and basic concepts](metrology-vocabulary.md) — the terms used here.
- [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md) — propagation of distributions and Bayesian methods.
- [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md) — how laboratories apply the GUM.
- [National adoptions and guidance on uncertainty and conformity](national-uncertainty-and-conformity-guidance.md) — national adoptions and translations of the GUM.

## Sources

- [Caebergs & Cox 2021](../../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md) — Effect of considering a 2D or 3D image as a set of pixels or voxels on a computed quantity (EMUE-D5-1-PixelVoxelUncertainty, EMUE activity A2.3.1)
- [DIN 1319](../../sources/d/din-1319-series_din.md) — DIN 1319 — Grundlagen der Meßtechnik / Fundamentals of metrology — Teil 1:1995-01 Grundbegriffe (basic terms; 35 pp.); Teil 2:2005-10 Begriffe für Messmittel (terms for …
- [JCGM 2008a](../../sources/g/gum-jcgm100_jcgm_2008.md) — Evaluation of measurement data — Guide to the expression of uncertainty in measurement
- [JCGM 2020](../../sources/g/gum-part6-measurement-models_jcgm_2020.md) — Guide to the expression of uncertainty in measurement — Part 6: Developing and using measurement models
- [JCGM 2023](../../sources/g/gum-part1-introduction_jcgm_2023.md) — Guide to the expression of uncertainty in measurement — Part 1: Introduction
- [JCGM 2026a](../../sources/g/gum-amendment1-nonlinearity_jcgm_2026.md) — Evaluation of measurement data — Guide to the expression of uncertainty in measurement
- [JCGM 2026b](../../sources/g/gum-part5-examples_jcgm_2026.md) — Guide to the expression of uncertainty in measurement — Part 5: Examples
- [Possolo 2015](../../sources/s/simple-guide-uncertainty-nist_possolo_2015.md) — Simple Guide for Evaluating and Expressing the Uncertainty of NIST Measurement Results
- [Possolo et al. 2024](../../sources/b/brief-guide-measurement-uncertainty-iupac_possolo_2024.md) — A brief guide to measurement uncertainty (IUPAC Technical Report)
- [Taylor & Kuyatt 1994](../../sources/g/guidelines-expressing-uncertainty-nist_taylor_1994.md) — Guidelines for Evaluating and Expressing the Uncertainty of NIST Measurement Results

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 "Uncertainty evaluation frameworks" (law of propagation, measurement models, NIST guides, worked examples); L3 coverage (GUM suite, German basics)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06; § 3.1 (frameworks held)

<!-- referenced-by:start -->
## Referenced by

- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: O](../../glossary/o.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: T](../../glossary/t.md)
- [Laboratory uncertainty guides and top-down evaluation](laboratory-guides-and-top-down-uncertainty.md)
- [Measurement uncertainty and conformity](README.md)
- [Metrology vocabulary and basic concepts](metrology-vocabulary.md)
- [Monte Carlo, multivariate and Bayesian evaluation](monte-carlo-and-bayesian-evaluation.md)
- [Propagating uncertainty through point clouds and fitted features](../../stages/point-cloud-uncertainty-propagation.md)
- [The digital SI: values, units and uncertainty for machines](../digital-quality-infrastructure/digital-si-and-units.md)
- [Topics](../README.md)
- [Uncertainty (stage Q)](../../stages/Q-uncertainty.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
- [Uncertainty from pixels, voxels and quantisation](discretisation-and-quantisation-uncertainty.md)
- [Uncertainty of a registration](../../stages/registration-uncertainty.md)
<!-- referenced-by:end -->
