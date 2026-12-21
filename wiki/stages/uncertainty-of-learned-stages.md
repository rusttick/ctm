[Home](../README.md) › [Stages](README.md) › [Q — Uncertainty](Q-uncertainty.md) › Uncertainty of learned stages

# Uncertainty of learned stages

When a stage of the CT chain is a trained network, for example a [segmentation](../glossary/s.md#segmentation), its output also needs a stated [uncertainty](../glossary/u.md#uncertainty), but the methods differ from those used for physical models.
This page gathers what the research found: requirements from a [national metrology institute](../glossary/n.md#national-metrology-institute), methods that give a predictive spread, checks of calibration and coverage, and one scheme that passes uncertainty through two learned stages.

## In brief

- A metrology institute report lists what uncertainty from machine learning must satisfy and tests three methods against the list.
- [Deep ensembles](../glossary/d.md#deep-ensemble) and [Monte Carlo dropout](../glossary/m.md#monte-carlo-dropout) give a predictive spread; [conformal prediction](../glossary/c.md#conformal-prediction) gives sets that hold the true answer at a chosen rate on held-out data.
- [Calibration](../glossary/c.md#confidence-calibration) of per-voxel probabilities is measured with the expected calibration error and reliability diagrams.
- One scheme samples uncertainty through a cascade of two learned stages and reports each stage's share.
- All need labelled data from the measurement domain, and none carries the uncertainty of the input quantities through the network.
- No source used CT data; two are medical and were kept because the mathematics transfers to any image or volume.

## Requirements from a metrology institute

- A National Physical Laboratory report tried [Gaussian process](../glossary/g.md#gaussian-process) regression, Monte Carlo dropout and deep ensembles on synthetic regression problems [NPL MS 34](../sources/u/uncertainty-evaluation-machine-learning_thompson_2022.md).
  - The test cases covered random effects, missing data and extrapolation.
- The requirements it derives:
  - Model [bias](../glossary/b.md#bias) and ability to generalise, on which the validity of any uncertainty rests.
  - Capture of random effects and of regions with too little data.
  - Propagation of input uncertainties, in the sense of the [GUM](../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement) and its Monte Carlo supplement.
  - Evaluation that is principled and scales to large data.
- Findings, as attributed: Gaussian processes captured missing-data uncertainty best when extrapolating.
  - Deep ensembles with mean and variance outputs estimated known [aleatoric](../glossary/a.md#aleatoric-uncertainty) noise well, also when it varied, but gave smaller uncertainty than Gaussian processes when extrapolating.
  - Monte Carlo dropout with a residual-based noise term was unreliable in the authors' tests.
- Stated limits: no method propagates input-quantity uncertainty; combining model uncertainty with propagated input uncertainty is open; Gaussian processes scale poorly.

## Methods that give a predictive spread

- Deep ensembles train several networks of one design from random starts with a [proper scoring rule](../glossary/p.md#proper-scoring-rule) and average them [Lakshminarayanan et al. 2017](../sources/d/deep-ensembles-predictive-uncertainty_lakshminarayanan_2016.md).
  - For regression each network outputs a mean and a variance.
  - About 5 networks were better calibrated than one on the stated benchmarks, and competitive with approximate Bayesian methods (as attributed).
  - They cost several times the training and inference of one network; calibration was judged on benchmarks, not on a [measurand](../glossary/m.md#measurand).
- Monte Carlo dropout keeps dropout active at test time and averages several passes; the spread estimates model ([epistemic](../glossary/e.md#epistemic-uncertainty)) uncertainty [Gal & Ghahramani 2016](../sources/d/dropout-bayesian-approximation_gal_2015.md).
  - It does not capture input noise unless extended. Only the abstract and introduction were read.
- A survey covers Bayesian approximations and ensembles across vision and medical imaging; only its abstract was read [Abdar 2021](../sources/u/uncertainty-quantification-deep-learning-review_abdar_2020.md).

## Calibration and coverage

- Segmentation networks of the U-Net type trained with a [Dice loss](../glossary/d.md#dice-score) gave overconfident per-voxel probabilities; cross-entropy calibrated better at some cost in overlap [Mehrtash et al. 2020](../sources/c/confidence-calibration-segmentation_mehrtash_2020.md).
  - Ensembling calibrated the Dice-trained networks in three MRI applications.
  - The spread of probabilities over a predicted structure flagged [out-of-distribution](../glossary/o.md#out-of-distribution) inputs and predicted segmentation quality.
- Conformal prediction uses a labelled calibration set to turn any trained model into sets or intervals that contain the truth at a chosen rate, for example 90 % [Angelopoulos & Bates 2023](../sources/c/conformal-prediction-gentle-introduction_angelopoulos_2021.md).
  - The guarantee is an average over test cases and needs [exchangeability](../glossary/e.md#exchangeability) of calibration and test data; exact coverage for each case is impossible in general.
  - Only the abstract and structure of this tutorial were read.
- Applied to a frozen segmentation network, it keeps per pixel every class whose score passes a threshold set on the calibration set [Mossina et al. 2024](../sources/c/conformal-semantic-segmentation-posthoc_mossina_2024.md).
  - The number of labels per pixel is shown as an uncertainty map; tested on street scenes, not CT.
- More on segmentation probabilities: [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md).

## Through a cascade of learned stages

- Samples from the output distribution of a first network were fed to a second, and the joint uncertainty of the final prediction was collected [Feiner et al. 2023](../sources/u/uncertainty-attribution-medical-imaging-pipelines_feiner_2023.md).
  - Each stage's contribution to the final aleatoric uncertainty was reported separately.
  - The example chain was a fast MR reconstruction followed by a brain-volume or knee-side prediction.
  - Stated limits: spatial [correlation](../glossary/c.md#correlation) between pixels and epistemic uncertainty are left out; calibrating the pipeline uncertainty is unresolved.

## Gaps and open questions

- No open source gives traceable [validation](../glossary/v.md#validation) procedures for segmentation networks in dimensional CT.
- No source attaches an uncertainty to a learned artefact-correction or [denoising](../glossary/d.md#denoising) stage.
- Not read (no open copy): a 2025 metrological framework for classification models, a 2025 paper on traceable [defect](../glossary/d.md#defect) measurement with convolutional networks, and a 2026 review of the field.

## See also

- [Uncertainty (stage Q)](Q-uncertainty.md) — the parent stage page.
- [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md) and [Learned segmentation](learned-segmentation.md) — the learned stage most often met in CT.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — how learned stages fit into the whole chain.
- [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md) — what uncertainty frameworks say about learned stages.
- [Non-determinism in GPUs and learned components](../topics/reproducibility-and-archival/gpu-and-machine-learning-non-determinism.md) — sources of irreproducibility in learned components.

## Sources

- [Abdar 2021](../sources/u/uncertainty-quantification-deep-learning-review_abdar_2020.md) — A review of uncertainty quantification in deep learning: techniques, applications and challenges
- [Angelopoulos & Bates 2023](../sources/c/conformal-prediction-gentle-introduction_angelopoulos_2021.md) — Conformal prediction: a gentle introduction
- [Feiner et al. 2023](../sources/u/uncertainty-attribution-medical-imaging-pipelines_feiner_2023.md) — Propagation and attribution of uncertainty in medical imaging pipelines
- [Gal & Ghahramani 2016](../sources/d/dropout-bayesian-approximation_gal_2015.md) — Dropout as a Bayesian approximation: representing model uncertainty in deep learning
- [Lakshminarayanan et al. 2017](../sources/d/deep-ensembles-predictive-uncertainty_lakshminarayanan_2016.md) — Simple and scalable predictive uncertainty estimation using deep ensembles
- [Mehrtash et al. 2020](../sources/c/confidence-calibration-segmentation_mehrtash_2020.md) — Confidence calibration and predictive uncertainty estimation for deep medical image segmentation
- [Mossina et al. 2024](../sources/c/conformal-semantic-segmentation-posthoc_mossina_2024.md) — Conformal semantic image segmentation: post-hoc quantification of predictive uncertainty
- [Thompson et al. 2021](../sources/u/uncertainty-evaluation-machine-learning_thompson_2022.md) — Uncertainty evaluation for machine learning

## Built from

- [areas/T01/digest.md](../../areas/T01/digest.md) — topic 5; topic note "ML uncertainty method family"; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 4.1 "Learned stages"; § 5.2 item on Q; § 5.3 row on ML-stage uncertainty
- [AREAS.md](../../AREAS.md) — scope note for the proposed area on learned measurement stages
- [overviews/P0.md](../../overviews/P0.md) — § 3.1 "Learned stages"; disposition of merged proposals

<!-- referenced-by:start -->
## Referenced by

- [Glossary: D](../glossary/d.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: O](../glossary/o.md)
- [Glossary: P](../glossary/p.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Non-determinism in GPUs and learned components](../topics/reproducibility-and-archival/gpu-and-machine-learning-non-determinism.md)
- [Processing stages](README.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
