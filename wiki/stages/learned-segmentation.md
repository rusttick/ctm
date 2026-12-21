[Home](../README.md) › [Stages](README.md) › [J — Segmentation](J-segmentation.md) › Learned segmentation

# Learned segmentation

Learned [segmentation](../glossary/s.md#segmentation) uses a trained [convolutional neural network](../glossary/c.md#convolutional-neural-network) to assign a material or phase to each [voxel](../glossary/v.md#voxel) of a CT volume.
How many labelled examples a network needs, and where they came from, decides whether a method can be set up for a new part and material at all.

## In brief

- The research holds two general network designs, two networks trained on materials-science CT volumes, and a zero-shot method built on a [foundation model](../glossary/f.md#foundation-model).
- Label needs range from none, through 10 annotated slices, to about 1000 images without pre-training.
- Pre-training on simulated images from a [digital twin](../glossary/d.md#digital-twin) cut the labels needed to a handful in one study.
- The data are mostly medical, biological or materials science; none is an industrial dimensional task.
- Industrial multi-material and CAD-guided learned segmentation exists only behind walls.

## Network designs

### Mixed-scale dense network

- A [mixed-scale dense network](../glossary/m.md#mixed-scale-dense-network) uses one repeated operation: dilated convolutions at many scales in each layer, with every feature map connected to all later ones
  [Pelt & Sethian 2018](../sources/m/mixed-scale-dense-cnn-image-analysis_pelt_2018.md).
  - The aim is few parameters and no architecture tuning.
  - On a road-scene benchmark, global and class accuracy were 85.1 % and 56.8 % with 0.048 million parameters (100 layers).
    A [U-Net](../glossary/u.md#u-net) with 1.9 million parameters reached 83.2–85.5 % and 48.4–50.4 %.
  - On tomographic reconstructions of cells, test accuracy was 94.1 % and 93.1 %.
  - Training data: tens to a few hundred manually labelled images or slices; for the cells, six cells for training, one for [validation](../glossary/v.md#validation), one for testing.

### Self-configuring U-Net

- nnU-Net derives its settings from the data: patch size, pooling steps, batch size within the GPU memory, normalisation, augmentation, ensembling and post-processing
  [Isensee et al. 2018](../sources/n/nnunet-self-adapting-framework_isensee_2018.md).
  - Plain 2D and 3D U-Nets configured this way gave the highest mean [Dice score](../glossary/d.md#dice-score) on seven first-phase tasks of a medical segmentation challenge, with one exception, at submission.
  - Training data: tens to hundreds of labelled volumes per task, all medical (CT and MRI).
  - GPU memory limits patch and batch size. This version gives no [uncertainty](../glossary/u.md#uncertainty) output.

## Materials-science volumes

### Modular U-Net for a fibre composite

- A modular U-Net in 2D, 2.5D and 3D variants separates matrix, glass fibre and pores in glass-fibre-reinforced polyamide 66
  [Bertoldo et al. 2021](../sources/m/modular-unet-xct-composites-pa66gf_bertoldo_2023.md).
  - Classes are unbalanced: 82.3 % matrix, 17.2 % fibre, 0.5 % pores. Pores were the hardest class.
  - Results comparable with a human were reached from 10 annotated layers; a shallow network did better than a deeper one, and 2D slightly better than 3D.
  - The metric is the mean class-wise [Jaccard index](../glossary/j.md#jaccard-index), against a baseline of 76.2 %.
  - The data are one 2048³ volume from a [synchrotron](../glossary/s.md#synchrotron) pink beam (25 keV); transfer to laboratory cone-beam data is not shown.

### Markov random field loss and digital-twin pre-training

- A U-Net is trained without labels by using a hidden [Markov random field](../glossary/m.md#markov-random-field) energy as the loss [Grolig et al. 2025](../sources/h/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.md).
  - The energy adds a class-likelihood term and a neighbourhood term (several variants); the network also gives a fuzzy confidence map per voxel.
  - Data: polyurethane foam micro-CT, 1300 × 951 × 960 voxels at 2.75 µm.
  - Most neighbourhood variants reached an average Dice score of 0.950–0.957; one variant fell to 0.77 with a large weight.
  - Pre-training on 20,000 artificial 256 × 256 images from a digital twin let supervised models reach high Dice with as few as five labelled images.
    Without pre-training they needed at least about 1000.
  - One two-phase material only. The [synthetic training data](../glossary/s.md#synthetic-training-data) came from the same digital-twin workflow as the real data.

## Prompted foundation models

- SAM3D turns the 2D [Segment Anything Model](../glossary/f.md#foundation-model) into a 3D tool without training [Chan et al. 2024](../sources/s/sam3d-zero-shot-3d-segmentation_chan_2024.md).
  - The user draws positive and negative lines on fewer than ten slices; the volume is sliced along several turned axes and the 2D masks are recombined in 3D.
  - Data: abdominal CT (16 cases) and brain MRI. It was weak on thin and branching structures, and errors grew with many slices.
  - Training data: none; the model stays frozen. It needs user prompts.
- The same model, prompted from unsupervised clustering, segmented pores in CT slices of laser powder-bed-fused cobalt-chromium parts
  [Era et al. 2024](../sources/p/promptable-defect-segmentation-sam-lam-xct_era_2023.md).
  - Reusing prompts from the previous layer gave a Dice score of about 0.83 ± 0.09; one sample fluctuated strongly.
  - It works slice by slice, and the reference labels were themselves thresholded. [Defect](../glossary/d.md#defect) segmentation is [stage O (defects, voids and fill)](O-defects-voids-fill.md).

## Training data at a glance

| method | labels needed | data |
|--------|---------------|------|
| Markov random field loss | none (labels only for evaluation) | polymer foam micro-CT |
| SAM3D | none (user prompts) | medical CT and MRI |
| modular U-Net | 10 annotated layers | synchrotron composite |
| pre-trained U-Net | about 5 images | foam, with digital-twin images |
| U-Net without pre-training | about 1000 images | foam |
| mixed-scale network | tens to a few hundred images | cells, road scenes |
| nnU-Net | tens to hundreds of volumes | medical |

## Open-source tools

- [msdnet](../software/msdnet.md) (MIT): the mixed-scale dense network; the README asks for citation of the paper.
- [nnU-Net](../software/nnu-net.md) (Apache-2.0): the self-configuring framework; licences of downloadable pretrained weights were not checked.
- [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md) (GPL-3.0, with a GPL-2.0 random-forest part): classifiers trained from user labels.
- The Segment Anything models used by the sources are open models whose licences were not checked.
- The tool survey notes results that depend on the GPU for msdnet and nnU-Net.

## Uncertainty

- The [probabilistic U-Net](../glossary/p.md#probabilistic-u-net), calibration of network probabilities and conformal sets are on [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md).
- General methods for learned stages (ensembles, dropout sampling, [conformal prediction](../glossary/c.md#conformal-prediction)) are on [Uncertainty from end to end](../threads/uncertainty-end-to-end.md).

## Gaps and open questions

- Industrial multi-material and CAD-guided learned segmentation is entirely behind walls: a benchmark data set, Weiss 2024 (NDT), and ECNDT and CTC 2023 papers.
- Not read: a sparse regularised network for multi-class micro-CT; zero-shot volumetric segmentation with a later Segment Anything version.
- No source evaluates a learned segmentation against dimensional reference values.

## See also

- [Segmentation (stage J)](J-segmentation.md) — the parent stage page with the other method families.
- [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md) — probabilities and ensembles from networks.
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md) — learned segmentation of pores and defects.
- [Noise and resolution (stage F)](F-noise-and-resolution.md) — the same network types used for denoising.
- [Non-determinism in GPUs and learned components](../topics/reproducibility-and-archival/gpu-and-machine-learning-non-determinism.md) — why learned components and GPUs may not repeat a result exactly.
- [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md) — what uncertainty frameworks say about learned stages.

## Sources

- [Bertoldo et al. 2021](../sources/m/modular-unet-xct-composites-pa66gf_bertoldo_2023.md) — A modular U-Net for automated segmentation of X-ray tomography images in composite materials
- [Chan et al. 2024](../sources/s/sam3d-zero-shot-3d-segmentation_chan_2024.md) — SAM3D: zero-shot semi-automatic segmentation in 3D medical images with the Segment Anything Model
- [Era et al. 2024](../sources/p/promptable-defect-segmentation-sam-lam-xct_era_2023.md) — An Unsupervised Approach Towards Promptable Defect Segmentation In Laser Additive Manufacturing By Segment Anything
- [Grolig et al. 2025](../sources/h/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.md) — Unsupervised segmentation of micro-CT scans of polyurethane structures by combining hidden-Markov-random-fields and a U-Net
- [Isensee et al. 2018](../sources/n/nnunet-self-adapting-framework_isensee_2018.md) — nnU-Net: self-adapting framework for U-Net-based medical image segmentation
- [msdnet](../software/msdnet.md)
- [nnU-Net](../software/nnu-net.md)
- [Pelt & Sethian 2018](../sources/m/mixed-scale-dense-cnn-image-analysis_pelt_2018.md) — A mixed-scale dense convolutional neural network for image analysis
- [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md)

## Built from

- [areas/T07/digest.md](../../areas/T07/digest.md) — topic 3 and its training-data note; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 2.3 row J; § 3.3 step 8; § 4.1 (reproducibility bullet); § 5.3 row on industrial multi-material segmentation; § 6.3 (model weights)
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; topic "Segmentation (J)"

<!-- referenced-by:start -->
## Referenced by

- [Defect detection and segmentation](defect-detection-and-segmentation.md)
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md)
- [Extracting requirements from drawings](../topics/cad-and-pmi-inputs/drawing-requirement-extraction.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: J](../glossary/j.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: U](../glossary/u.md)
- [Non-determinism in GPUs and learned components](../topics/reproducibility-and-archival/gpu-and-machine-learning-non-determinism.md)
- [Processing stages](README.md)
- [Segmentation (stage J)](J-segmentation.md)
- [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md)
- [Uncertainty of learned stages](uncertainty-of-learned-stages.md)
<!-- referenced-by:end -->
