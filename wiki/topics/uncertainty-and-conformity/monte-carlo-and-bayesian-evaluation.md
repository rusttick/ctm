[Home](../../README.md) › [Topics](../README.md) › [Measurement uncertainty and conformity](README.md) › Monte Carlo and Bayesian evaluation

# Monte Carlo, multivariate and Bayesian evaluation

When a [measurement model](../../glossary/m.md#measurement-model) is strongly non-linear, its output far from normal, or its result made of several correlated numbers, the first-order GUM formula is not enough.
The GUM supplements propagate whole distributions by Monte Carlo and extend the method to several outputs; Bayesian methods add prior knowledge to the data; and the meaning of the resulting intervals has been examined in its own right.

## In brief

- Supplement 1 (JCGM 101) propagates [probability distributions](../../glossary/p.md#probability-density-function) through a model with one output by the [Monte Carlo method](../../glossary/m.md#monte-carlo-method).
- It gives rules for assigning distributions to inputs, an adaptive stopping rule, shortest coverage intervals, and a test of the first-order GUM result against Monte Carlo.
- Supplement 2 (JCGM 102) handles any number of outputs and gives covariance matrices and coverage regions, the situation of fitted feature parameters.
- [Bayesian inference](../../glossary/b.md#bayesian-inference) appears throughout the suite and in a German line of work that the record holds only by citation.
- A Monte Carlo [coverage interval](../../glossary/c.md#coverage-interval) covers a stated proportion of the output distribution, not a parameter such as the mean.
- For a quantity with a natural bound, the symmetric interval loses its coverage; Bayesian priors are one answer.
- A Bayesian regression has predicted final-inspection results and their [uncertainty](../../glossary/u.md#uncertainty) from in-process measurements.

## Propagation of distributions (Supplement 1)

- JCGM 101 propagates probability distributions, not only standard uncertainties, through a model with one scalar output [GUM Supplement 1 (JCGM 101)](../../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md).
- It sets out:
  - rules for assigning a distribution to each input from the available information, using the [maximum entropy principle](../../glossary/m.md#maximum-entropy-principle) and Bayes' theorem;
  - sampling procedures, the number of trials, and requirements on the random-number generator;
  - an adaptive procedure that stops when the results are numerically stable to a set tolerance;
  - probabilistically symmetric and shortest coverage intervals;
  - a procedure that validates the first-order GUM result against the Monte Carlo result.
- Worked examples include additive models, mass calibration, microwave power and gauge-block calibration.
- Stated limits: one scalar output only, and the model must be cheap enough to evaluate many times.
- The 2026 amendment to the GUM points to this method for significantly non-linear models [GUM Amendment 1](../../sources/g/gum-amendment1-nonlinearity_jcgm_2026.md).

## Several outputs (Supplement 2)

- JCGM 102 extends both the law of propagation and Monte Carlo to models with several outputs, explicit or implicit, real or complex [GUM Supplement 2 (JCGM 102)](../../sources/g/gum-supplement2-multivariate_jcgm_2011.md).
- It produces an output [covariance](../../glossary/c.md#covariance) matrix and uses [sensitivity matrices](../../glossary/s.md#sensitivity-matrix).
- It defines multivariate coverage regions: hyper-ellipsoidal, hyper-rectangular, and smallest regions from Monte Carlo.
- It includes a [validation](../../glossary/v.md#validation) of the multivariate first-order result by Monte Carlo.
- The record notes its relevance where one measurement gives several correlated outputs, such as the parameters of a fitted feature; see [Propagating uncertainty through point clouds and fitted features](../../stages/point-cloud-uncertainty-propagation.md).

## Bayesian evaluation

- In Bayesian inference a prior distribution of the [measurand](../../glossary/m.md#measurand) is updated by the data into a posterior distribution, from which estimate and uncertainty are read.
- Within the GUM suite:
  - GUM-6 lists Bayesian statistical models among the model types [GUM-6](../../sources/g/gum-part6-measurement-models_jcgm_2020.md);
  - GUM-5 compares least squares with a Bayesian evaluation for a torque calibration [GUM-5](../../sources/g/gum-part5-examples_jcgm_2026.md);
  - Supplement 1 uses Bayes' theorem to assign input distributions.
- NIST TN 1900 lists maximum likelihood, Bayesian estimation and Markov chain Monte Carlo among its tools [NIST TN 1900](../../sources/s/simple-guide-uncertainty-nist_possolo_2015.md). See [Markov chain Monte Carlo](../../glossary/m.md#markov-chain-monte-carlo).
- An IUPAC technical report teaches classical and Bayesian methods side by side, with code [IUPAC brief guide](../../sources/b/brief-guide-measurement-uncertainty-iupac_possolo_2024.md).
- A PTB report of 1992, published in English in 1993, set out a Bayesian theory of [measurement uncertainty](../../glossary/m.md#measurement-uncertainty) [Weise & Wöger 1992](../../sources/b/bayesian-theory-measurement-uncertainty_weise_1992.md).
  - Related papers apply it to comparing two results, to model–data inconsistency, and to coverage probability in a simple model.
  - Secondary literature states that, with the maximum entropy principle, it underlies DIN 1319-4 and later the propagation-of-distributions view of Supplement 1; the record did not verify this.
  - These texts are paywalled and were not read.
- In [conformity assessment](../../glossary/c.md#conformity-assessment), process data can serve as the prior; see [Decision rules and the risk of wrong decisions](decision-rules-and-conformity-risk.md).
- A Bayesian inversion of a pixel-size effect is on [Uncertainty from pixels, voxels and quantisation](discretisation-and-quantisation-uncertainty.md).

## Bayesian prediction from in-process data

- A Bayesian linear regression predicts final-inspection results and their uncertainty from coordinates measured during a multistage manufacturing process [Papananias et al. 2019](../../sources/b/bayesian-part-quality-multistage_papananias_2019.md).
  - The posterior predictive distribution gives the uncertainty of the predicted characteristic.
  - It was compared with an analysis-of-variance approach and a neural-network model.
  - Two case studies evaluated [flatness](../../glossary/f.md#flatness) of machined metal parts against a comparator system as reference.
  - Predictions "compared well" with the comparator, and the Bayesian and neural-network models gave similar results (as stated).
  - Stated limits: flatness only, and part of a larger system still to be built.

## What a coverage interval means

- A NIST review compares GUM coverage intervals with confidence, credible, prediction, tolerance and non-parametric intervals [Stoudt et al. 2021](../../sources/c/coverage-intervals_stoudt_2021.md).
  - GUM coverage intervals are built like confidence intervals but read more like Bayesian credible intervals or tolerance intervals.
  - Intervals from Supplement 1 Monte Carlo samples can have an actual coverage of, for example, the mean that is very different from the nominal one.
  - The authors read them as covering a stated proportion of the distribution of the output quantity, not a parameter such as the mean, except in special cases such as the average of a Gaussian sample.
  - A Pareto example shows a case where no non-trivial interval covers the true mean with the stated probability.
- The record names this reading as an open question for the pipeline.
- The two senses of [tolerance interval](../../glossary/t.md#tolerance-interval) are kept apart in the glossary.

## Quantities with a natural bound

- Two VNIIM authors treat a measurand bounded above, such as a purity close to 1 [Stepanov & Chunovkina 2024](../../sources/b/bayesian-coverage-interval-bounded-measurand_stepanov_2024.md).
  - The symmetric interval x ± 2u crosses the bound, and cutting it off loses coverage: about 0.477 for x = 1 and 0.819 for x = 1 − u (as stated).
  - The posterior is a prior times a normal likelihood; four priors are compared, including a two-sided power family.
  - The criterion for choosing a prior: it should not move the posterior mean far from x, nor the posterior standard deviation far from u.
  - The authors' software gives posterior mean, mode, standard deviation, shortest coverage interval and the actual coverage of the usual interval.
- The record notes possible dimensional analogues, such as non-negative form deviations or a [porosity](../../glossary/p.md#porosity) fraction; the authors do not state this transfer.

## Gaps and open questions

- How a Supplement 1 coverage interval should be read in a report (a proportion of the output distribution or an interval for a parameter).
- The Weise and Wöger texts, a review of Bayesian methods in metrology, and a paper bridging Supplement 1 and a Bayesian framework were not readable.
- Supplement 1 needs many model evaluations; the cost of doing so for a full CT chain is discussed on [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md), not here.

## See also

- [The GUM and measurement models](gum-and-measurement-models.md) — the first-order method these extend.
- [Simulation, virtual instruments and software validation](simulation-and-virtual-experiments.md) — Monte Carlo with a simulated instrument.
- [Comparing and combining measurement results](comparing-and-combining-results.md) — Bayesian hierarchical models for combining results.
- [Uncertainty (stage Q)](../../stages/Q-uncertainty.md) — how these methods are applied to CT.

## Sources

- [JCGM 2008b](../../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md) — Evaluation of measurement data — Supplement 1 to the GUM — Propagation of distributions using a Monte Carlo method
- [JCGM 2011](../../sources/g/gum-supplement2-multivariate_jcgm_2011.md) — Evaluation of measurement data — Supplement 2 to the GUM — Extension to any number of output quantities
- [JCGM 2020](../../sources/g/gum-part6-measurement-models_jcgm_2020.md) — Guide to the expression of uncertainty in measurement — Part 6: Developing and using measurement models
- [JCGM 2026a](../../sources/g/gum-amendment1-nonlinearity_jcgm_2026.md) — Evaluation of measurement data — Guide to the expression of uncertainty in measurement
- [JCGM 2026b](../../sources/g/gum-part5-examples_jcgm_2026.md) — Guide to the expression of uncertainty in measurement — Part 5: Examples
- [Papananias et al. 2019](../../sources/b/bayesian-part-quality-multistage_papananias_2019.md) — A Bayesian framework to estimate part quality and associated uncertainties in multistage manufacturing
- [Possolo 2015](../../sources/s/simple-guide-uncertainty-nist_possolo_2015.md) — Simple Guide for Evaluating and Expressing the Uncertainty of NIST Measurement Results
- [Possolo et al. 2024](../../sources/b/brief-guide-measurement-uncertainty-iupac_possolo_2024.md) — A brief guide to measurement uncertainty (IUPAC Technical Report)
- [Stepanov 2024](../../sources/b/bayesian-coverage-interval-bounded-measurand_stepanov_2024.md) — О применении Байесовского подхода к построению интервала охвата при ограничениях на значения измеряемой величины
- [Stoudt et al. 2021](../../sources/c/coverage-intervals_stoudt_2021.md) — Coverage Intervals
- [Weise & Wöger 1992](../../sources/b/bayesian-theory-measurement-uncertainty_weise_1992.md) — Eine Bayessche Theorie der Messunsicherheit

## Built from

- [areas/P0-06/digest.md](../../../areas/P0-06/digest.md) — L2 "Uncertainty evaluation frameworks" (Monte Carlo, multivariate, Bayesian) and the language-sweep Bayesian items; L3 open questions (coverage intervals)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-06 (Bayesian and interval interpretation); § 3.1

<!-- referenced-by:start -->
## Referenced by

- [Comparing and combining measurement results](comparing-and-combining-results.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: T](../../glossary/t.md)
- [Measurement uncertainty and conformity](README.md)
- [Propagating uncertainty through point clouds and fitted features](../../stages/point-cloud-uncertainty-propagation.md)
- [Simulation, virtual instruments and software validation](simulation-and-virtual-experiments.md)
- [Simulation-based uncertainty](../../stages/simulation-based-uncertainty.md)
- [The GUM and measurement models](gum-and-measurement-models.md)
- [Uncertainty (stage Q)](../../stages/Q-uncertainty.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
- [Uncertainty from pixels, voxels and quantisation](discretisation-and-quantisation-uncertainty.md)
<!-- referenced-by:end -->
