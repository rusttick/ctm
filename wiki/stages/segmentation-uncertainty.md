[Home](../README.md) › [Stages](README.md) › [J — Segmentation](J-segmentation.md) › Segmentation uncertainty and probabilistic labels

# Segmentation uncertainty and probabilistic labels

A [segmentation](../glossary/s.md#segmentation) can say how sure it is of each label, as a probability per [voxel](../glossary/v.md#voxel) or as a set of plausible segmentations, instead of one hard answer.
This is the raw material for carrying segmentation doubt into later measurements, a link the research found no source to close.

## In brief

- Per-voxel class probabilities come from the [random walker](../glossary/r.md#random-walker), from mixture models and from networks.
- A probabilistic U-Net samples many plausible segmentations of one image, learned from several annotators.
- Network probabilities are often overconfident; [calibration](../glossary/c.md#confidence-calibration) measures and corrects this.
- [Conformal prediction](../glossary/c.md#conformal-prediction) turns network scores into label sets with a stated coverage.
- No source propagates any of these into surface position or into a dimension with [traceability](../glossary/t.md#traceability).

## Probabilities per voxel

- The random walker gives each pixel a probability for each class from user [seeds](../glossary/s.md#seed) [Drees et al. 2022](../sources/n/noise-model-aware-random-walker-segmentation_drees_2022.md).
  Its edge weights can come from a noise model; see [Segmentation (stage J)](J-segmentation.md).
- The blurred interface [Gaussian mixture model](../glossary/g.md#gaussian-mixture-model) supplies probabilistic labels that can feed other probabilistic methods
  [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md).
- A U-Net trained with a [Markov random field](../glossary/m.md#markov-random-field) loss also outputs a fuzzy confidence map per voxel [Grolig et al. 2025](../sources/h/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.md).
- Image-domain dual-energy decomposition gives a [volume fraction](../glossary/v.md#volume-fraction) per material and voxel, a soft alternative to hard labels
  [Ding et al. 2018a](../sources/i/image-domain-multi-material-decomposition-dect_ding_2017.md).
- Local histograms can give a probability volume per material at interfaces; see [Multi-material interfaces](multi-material-interfaces.md).

## Ensembles of plausible segmentations

- The [probabilistic U-Net](../glossary/p.md#probabilistic-u-net) joins a [U-Net](../glossary/u.md#u-net) to a conditional [variational autoencoder](../glossary/v.md#variational-autoencoder) [Kohl et al. 2018](../sources/p/probabilistic-unet-ambiguous-segmentation_kohl_2018.md).
  - A low-dimensional random code is fed into the last layers; each sample gives one plausible segmentation.
  - It was trained on lung CT nodules with four expert outlines each (about 15,000 2D crops from 1018 scans) and on road scenes.
  - It scored better than a plain U-Net, a [model ensemble](../glossary/m.md#model-ensemble) and a multi-head baseline at equal numbers of samples, using a distance based on the [Jaccard index](../glossary/j.md#jaccard-index).
  - The calibration is of whole-segmentation modes, not of per-voxel probabilities.
  - It needs several annotations per image, and the ambiguity it learns is that of the annotators.
- The entry notes that such an ensemble could be pushed through surface extraction and measurement by a later stage; no source does this.

## Calibrated probabilities

- U-Net style networks trained with a Dice loss gave overconfident per-voxel probabilities [Mehrtash et al. 2020](../sources/c/confidence-calibration-segmentation_mehrtash_2020.md).
  - Training with cross-entropy gave better calibration at some cost in overlap.
  - Ensembling independently trained networks improved calibration in all three applications (brain, heart and prostate MRI).
  - Calibration was measured with reliability diagrams and the expected calibration error.
  - The spread of class probabilities over a predicted structure flagged unusual inputs and predicted segmentation quality.

## Conformal label sets

- Split conformal prediction is applied to a frozen segmentation network [Mossina et al. 2024](../sources/c/conformal-semantic-segmentation-posthoc_mossina_2024.md).
  - A labelled calibration set fixes a threshold, so that the set of classes kept per pixel contains the true mask at a chosen risk level.
  - The number of classes kept per pixel is shown as an [uncertainty](../glossary/u.md#uncertainty) map.
  - It needs only per-pixel scores, so it works with any trained model and no retraining.
  - The guarantee is averaged over test images, not per pixel, and needs calibration data exchangeable with the test data. Tests were on street scenes.

## From labels to surfaces

- For a field whose values carry uncertainty, the number of possible marching-cubes cases per cell and their entropy can be computed
  [Athawale et al. 2021](../sources/u/uncertainty-visualization-mc-topology-cases_athawale_2021.md); see [Surface representation (stage K)](K-surface-representation.md).
- The probability that the surface passes through a cell is on [Uncertainty of the surface position](surface-position-uncertainty.md) [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md).

## Where the chain breaks

- No source propagates segmentation uncertainty into surface position or into a dimensional result with traceability.
- The closest finds (an analytic propagation of the [ISO50 threshold](../glossary/i.md#iso50-threshold); studies that sample the threshold) are leads only, not entries of this stage.
- Calibration and conformal methods need labelled calibration data from the measurement domain; the sources here use medical or street-scene data.

## Gaps and open questions

- Not read: a variant of the probabilistic U-Net with a PCA-based latent space.
- Gaussian-process or Bayesian segmentation of CT was not sourced.

## See also

- [Segmentation (stage J)](J-segmentation.md) — the parent stage page.
- [Learned segmentation](learned-segmentation.md) — the networks whose outputs are calibrated here.
- [Uncertainty of the surface position](surface-position-uncertainty.md) — uncertainty of the surface position from voxel distributions.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — how uncertainty is carried from scan to result, and where it stops.
- [Uncertainty (stage Q)](Q-uncertainty.md) — uncertainty evaluation as a stage.
- [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md) — uncertainty for nominal properties and for learned stages.

## Sources

- [Athawale et al. 2021](../sources/u/uncertainty-visualization-mc-topology-cases_athawale_2021.md) — Uncertainty visualization of the marching squares and marching cubes topology cases
- [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md) — Data-Driven Computation of Probabilistic Marching Cubes for Efficient Visualization of Level-Set Uncertainty
- [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md) — A physical model for microstructural characterization and segmentation of 3D tomography data
- [Ding et al. 2018a](../sources/i/image-domain-multi-material-decomposition-dect_ding_2017.md) — Image-domain multi-material decomposition for dual-energy CT based on correlation and sparsity of material images
- [Drees et al. 2022](../sources/n/noise-model-aware-random-walker-segmentation_drees_2022.md) — A Bhattacharyya coefficient-based framework for noise model-aware random walker image segmentation
- [Grolig et al. 2025](../sources/h/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.md) — Unsupervised segmentation of micro-CT scans of polyurethane structures by combining hidden-Markov-random-fields and a U-Net
- [Kohl et al. 2018](../sources/p/probabilistic-unet-ambiguous-segmentation_kohl_2018.md) — A probabilistic U-Net for segmentation of ambiguous images
- [Mehrtash et al. 2020](../sources/c/confidence-calibration-segmentation_mehrtash_2020.md) — Confidence calibration and predictive uncertainty estimation for deep medical image segmentation
- [Mossina et al. 2024](../sources/c/conformal-semantic-segmentation-posthoc_mossina_2024.md) — Conformal semantic image segmentation: post-hoc quantification of predictive uncertainty

## Built from

- [areas/T07/digest.md](../../areas/T07/digest.md) — topic 4; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 2.3 row J; § 4.1 row J and the learned-stages bullet; § 5.2 (surface and segmentation)

<!-- referenced-by:start -->
## Referenced by

- [Defect detection and segmentation](defect-detection-and-segmentation.md)
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: V](../glossary/v.md)
- [Learned segmentation](learned-segmentation.md)
- [Processing stages](README.md)
- [Segmentation (stage J)](J-segmentation.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty of learned stages](uncertainty-of-learned-stages.md)
<!-- referenced-by:end -->
