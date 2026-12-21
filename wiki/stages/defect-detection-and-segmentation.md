[Home](../README.md) › [Stages](README.md) › [O — Defects, voids and fill](O-defects-voids-fill.md) › Defect detection and segmentation

# Defect detection and segmentation

Detecting a [defect](../glossary/d.md#defect) in a CT volume means deciding which [voxels](../glossary/v.md#voxel) belong to a [pore](../glossary/p.md#pore), [void](../glossary/v.md#void) or other flaw rather than to material or air.
The research holds threshold, statistical and learned methods for this, each checked against a reference that is itself imperfect, such as sections cut through the part.

## In brief

- Defect detection is [segmentation](../glossary/s.md#segmentation) of a [reconstructed volume](../glossary/r.md#reconstructed-volume) ([D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) or [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md)); two methods work on 2D X-ray images ([D1 (corrected projections)](../data-levels/D1-corrected-projections.md)).
- A casting guideline lists five threshold routes, one of which calibrates the threshold with a body of known inner volume scanned with the part.
- [Global thresholds](../glossary/g.md#global-threshold) fail where [beam hardening](../glossary/b.md#beam-hardening) makes [grey values](../glossary/g.md#grey-value) drift across the part.
- In one comparison with a [serial-section](../glossary/s.md#serial-sectioning) reference, every method missed pores near 8 connected voxels.
- Learned segmenters were trained on threshold labels, on expert-corrected labels, on hand-labelled defects, or not trained at all.
- The type of an additive-manufacturing defect can be classified from shape parameters, but single-parameter rules do not separate the types.

## Thresholds

- The BDG P 203 guideline for castings names a [global iso-50 %](../glossary/i.md#iso50-threshold) threshold, the [Otsu method](../glossary/o.md#otsu-method) and the [Kittler-Illingworth threshold](../glossary/k.md#kittler-illingworth-threshold) [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md).
  - A reference body of known inner volume, scanned together with the part, lets the global threshold be back-calculated.
  - [Local-contrast thresholds](../glossary/l.md#local-adaptive-threshold) are named for cases where artefacts defeat a global threshold.
- A NIST study on cobalt-chromium (CoCr) parts chose one global threshold by eye and called the choice subjective [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md).
  - Objects under 27 voxels were dropped as noise; a [percolation](../glossary/p.md#percolation) ("burning") test found which pores connect.
- Otsu thresholding separated pores from fibre, matrix and background in carbon-fibre laminates; fibre and matrix could not be told apart [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md).
- For thin gaps, the research holds one iterative local threshold, built for fractures in rock [Deng et al. 2016](../sources/i/iterative-local-thresholding-fracture_deng_2016.md).
  - The other methods it was compared with overestimated fracture volume by up to 80 % and surface area by up to 60 %.
  - The [partial-volume effect](../glossary/p.md#partial-volume-effect) at thin gaps is the problem it addresses; its transfer to [cracks](../glossary/c.md#crack) in parts is untested.

## Statistical classification

- A [Gaussian mixture model](../glossary/g.md#gaussian-mixture-model) of the grey values, fitted by [expectation-maximisation](../glossary/e.md#expectation-maximisation), classed a voxel as void only at 95 % confidence or more [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md).
  - Voids below two voxels were discarded, a limit of the software used.
- A [random forest](../glossary/r.md#random-forest) pixel classifier learns from markers a user draws in the same volume, using filter features at kernel sizes of 1–8 voxels [Massey et al. 2025](../sources/d/defect-damage-am-ti5553-xct-traditional_massey_2025.md).

## Comparison with a destructive reference

- One [laser powder-bed-fused](../glossary/l.md#laser-powder-bed-fusion) Ti-5553 coupon, scanned at 37 µm voxels, was compared with a serial-section volume of the same coupon [Massey et al. 2025](../sources/d/defect-damage-am-ti5553-xct-traditional_massey_2025.md).
  - The section stack was itself segmented by machine learning, because thresholds mislabelled scratches and brightness gradients.
  - CT methods compared: absolute contrast, local relative contrast, grey-value standard deviation, global iso-50 and the random forest.
  - All but iso-50 found the 15 largest pores, with [equivalent diameters](../glossary/e.md#equivalent-diameter) of 167–446 µm (at least four voxels).
  - Pores near the limit of 8 connected voxels were missed. The random forest gave the fewest false positives.
  - The local-contrast tools matched volume, surface area and shape of the largest pores better than the random-forest mask.
- Other references in the record are [Archimedes](../glossary/a.md#archimedes-method) density, [acid digestion](../glossary/a.md#acid-digestion) and metallography; their results are on [Pore and void measures](pore-and-void-measures.md).

## Learned segmentation of defects

Learned segmentation in general is on [Learned segmentation](learned-segmentation.md); the methods below are specific to defects.

- Three 3D [U-Net](../glossary/u.md#u-net) variants labelled defect voxels in [additively made](../glossary/a.md#additive-manufacturing) cylinders, working on 128³ patches [Wong et al. 2021](../sources/v/volumetric-segmentation-am-defects-3d-unet_wong_2021.md).
  - Training data: three labelled volumes (about 6.5e8 voxels each), one more for validation; the specimens had 0.37–19.28 % [porosity](../glossary/p.md#porosity).
  - The labels came from Bernsen local thresholding of filtered volumes, so they carry thresholding errors.
  - Mean [IoU](../glossary/j.md#jaccard-index) was 0.863, 0.881 and 0.884; training took 6.6, 14.0 and 20.0 hours on one GPU.
  - Errors concentrated on regions of very few voxels.
- The [Segment Anything Model](../glossary/f.md#foundation-model), prompted with cluster centres found without supervision, segmented pores in CT slices of CoCr parts [Era et al. 2024](../sources/p/promptable-defect-segmentation-sam-lam-xct_era_2023.md).
  - Training data: none; the pre-trained model was used as is.
  - With prompts reused from the previous slice the [Dice score](../glossary/d.md#dice-score) was about 0.83 ± 0.09; one sample fluctuated strongly.
  - It works slice by slice, and its reference masks were thresholded.
- At Oak Ridge National Laboratory, an [active learning](../glossary/a.md#active-learning) loop labelled flaw, material and air voxels in thousands of additively made coupons [Ziabari et al. 2025](../sources/x/xct-porosity-high-throughput-am-ornl_ziabari_2025.md).
  - Training data: a heuristic segmentation, corrected by experts in 3D Slicer, then retraining on new scans; labels are needed for each [material class](../glossary/m.md#material-class).
  - The segmented volume is aligned to the [CAD model](../glossary/c.md#cad-model) by a two-stage [iterative closest point](../glossary/i.md#iterative-closest-point) fit, to assign flaws to regions such as thin walls and overhangs.
  - The alignment is not voxel-accurate and is used only for region-level results.
- For low-density ceramics, [non-local means](../glossary/n.md#non-local-means) [denoising](../glossary/d.md#denoising) came first, then a network trained on hand-labelled 2D slices [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md).
- In glass-fibre polyamide, pores were one of three phases segmented by a modular U-Net from 10 annotated layers of [synchrotron](../glossary/s.md#synchrotron) data [Bertoldo et al. 2021](../sources/m/modular-unet-xct-composites-pa66gf_bertoldo_2023.md).

## Detection on X-ray images

- On X-ray images of aluminium wheels, a detector trained only on simulated images reached over 90 % average recall on simulated tests but at most about 11 % on real images [Kemeter et al. 2024](../sources/d/defect-detection-simulated-data-reduce-labeling_kemeter_2024.md).
  - Training data: 2386 annotated real images, over 35 000 simulated defects and unlabelled real images.
  - With a fixed annotation budget, [domain adaptation](../glossary/d.md#domain-adaptation) from simulated to real images was more cost-efficient than full supervision (preliminary).
- A U-Net segmented voids in the solder balls of [ball grid array](../glossary/b.md#ball-grid-array) packages on 2D X-ray images [Neeluru & Ahuja 2019](../sources/v/void-segmentation-bga-unet-synthetic_neeluru_2019.md).
  - Training data: 3574 real balls annotated by hand-checked contours, plus circular synthetic voids painted onto void-free balls.

## Classifying defect type

- In laser powder-bed-fused Ti-6Al-4V, nine shape parameters were used to sort defects into [lack of fusion](../glossary/l.md#lack-of-fusion), gas pores and [keyhole pores](../glossary/k.md#keyhole-pore) [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md).
  - Ranges of single parameters overlap; published one-parameter rules (such as size above 100 µm and [sphericity](../glossary/s.md#sphericity) below 0.6–0.7 for lack of fusion) performed unevenly.
  - A [decision tree](../glossary/d.md#decision-tree) reached 98.8 % test accuracy (five-fold cross-validation 97.9 ± 0.76 %); a neural network exceeded 99 %.
  - Training data: 1970 hand-labelled defects, 70 % for training and 30 % for testing; 186 defects under 30 µm were left out.
  - The thresholds depend on the process, the CT system and the scan settings.
- Over- and under-melting pores in a calibrated AlSi10Mg artefact were classified with over 95 % accuracy [Holgado et al. 2025](../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md).

## Synthetic defects

- One generator learns single pore shapes with a 3D [generative adversarial network](../glossary/g.md#generative-adversarial-network) and places them by conditional distributions of their metrics [Ogoke et al. 2022](../sources/d/deep-learned-generators-porosity-distributions_ogoke_2022.md).
  - The metrics include distance to the boundary, distance to the nearest neighbour, volume and anisotropy.
  - Training data: twelve segmented CT volumes of Al-10Si-Mg coupons at about 4 µm voxels.
  - Generated parts matched the pore-metric distributions of the data; the stated use is fatigue simulation.
- Virtual porosity samples and simulated scans that measure detection are on [Probability of detection](probability-of-detection.md).

## Open-source tools

- Thresholds, labelling and region properties: [scikit-image](../software/scikit-image.md) (BSD-3-Clause) and [MorphoLibJ](../software/morpholibj.md) (LGPL-3.0).
- Interactive random-forest segmentation: [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md) (GPL-3.0; its random-forest part GPL-2.0); the Ti-5553 study used an open trainable plug-in of this kind.
- Supervised networks: [nnU-Net](../software/nnu-net.md) (Apache-2.0; licences of pretrained weights not checked).
- The 3D U-Net study used a public implementation and released no code; the Oak Ridge frameworks do not state code availability.

## Gaps and open questions

- No open source on detecting cracks or planar defects by CT was read.
- Not read: a network trained only on simulated cast-aluminium CT (Fuchs et al. 2021, blocked) and fine-tuning of the foundation model on simulated additive data (arXiv 2412.11381).
- Every learned method here was checked against labels that are themselves thresholded or produced by another algorithm.
- Labels per material class remain a stated need of the active-learning pipeline.

## See also

- [Defects, voids and fill (stage O)](O-defects-voids-fill.md) — the parent stage page.
- [Segmentation (stage J)](J-segmentation.md) and [Learned segmentation](learned-segmentation.md) — segmentation methods in general.
- [Pore and void measures](pore-and-void-measures.md) — what is computed from the segmented defects.
- [Segmentation uncertainty](segmentation-uncertainty.md) — per-voxel probabilities and why they stop at the segmentation.
- [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md) — reference objects with known pores and other defects.
- [Additive manufacturing defects](../topics/defects-by-material-and-process/additive-manufacturing-defects.md) — the defects of additive processes.
- [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md) — detection uncertainty, and uncertainty for learned stages.

## Sources

- [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) — BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deut
- [Bertoldo et al. 2021](../sources/m/modular-unet-xct-composites-pa66gf_bertoldo_2023.md) — A modular U-Net for automated segmentation of X-ray tomography images in composite materials
- [Deng et al. 2016](../sources/i/iterative-local-thresholding-fracture_deng_2016.md) — Quantifying fracture geometry with X-ray tomography: Technique of Iterative Local Thresholding (TILT) for 3D image segmentation
- [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md) — Void Content Determination of Carbon Fiber Reinforced Polymers: A Comparison between Destructive and Non-Destructive Methods
- [Era et al. 2024](../sources/p/promptable-defect-segmentation-sam-lam-xct_era_2023.md) — An Unsupervised Approach Towards Promptable Defect Segmentation In Laser Additive Manufacturing By Segment Anything
- [Holgado et al. 2025](../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md) — Metrological evaluation and classification of porosity in metal additive manufacturing using X-ray computed tomography
- [Kemeter et al. 2024](../sources/d/defect-detection-simulated-data-reduce-labeling_kemeter_2024.md) — Towards Reducing Data Acquisition and Labeling for Defect Detection using Simulated Data
- [Massey et al. 2025](../sources/d/defect-damage-am-ti5553-xct-traditional_massey_2025.md) — Defect and damage characterization of additively manufactured titanium alloy Ti-5553 using traditional computed tomography volume segmentation and machine learning …
- [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md) — A dataset of void characteristics in multidirectional carbon fiber/epoxy composite laminates, obtained using X-ray micro-computed tomography
- [MorphoLibJ](../software/morpholibj.md)
- [Neeluru & Ahuja 2019](../sources/v/void-segmentation-bga-unet-synthetic_neeluru_2019.md) — Void region segmentation in ball grid array using U-Net approach and synthetic data
- [nnU-Net](../software/nnu-net.md)
- [Ogoke et al. 2022](../sources/d/deep-learned-generators-porosity-distributions_ogoke_2022.md) — Deep-Learned Generators of Porosity Distributions Produced During Metal Additive Manufacturing
- [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md) — Feature-based volumetric defect classification in metal additive manufacturing
- [scikit-image](../software/scikit-image.md)
- [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md) — Porosity Measurements and Analysis for Metal Additive Manufacturing Process Control
- [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md) — Quantitative estimation of closed cell porosity in low density ceramic composites using X-ray microtomography
- [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md)
- [Wong et al. 2021](../sources/v/volumetric-segmentation-am-defects-3d-unet_wong_2021.md) — Automatic Volumetric Segmentation of Additive Manufacturing Defects with 3D U-Net
- [Ziabari et al. 2025](../sources/x/xct-porosity-high-throughput-am-ornl_ziabari_2025.md) — High-Throughput Characterization Tools/Algorithms To Outline Porosity Variability in AM Samples as a Function of Processing Conditions

## Built from

- [areas/T06/digest.md](../../areas/T06/digest.md) — topic 2; topic 3 (ground truth); gaps; cross-references
- [overviews/T12.md](../../overviews/T12.md) — § 2.5 row O; § 3.2 step 7; § 3.3 step 12; § 4.3 (defect-source column; cracks row)
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; "Defects, porosity, fibres (O)"

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing defects](../topics/defects-by-material-and-process/additive-manufacturing-defects.md)
- [Defect criticality and acceptance](defect-criticality-and-acceptance.md)
- [Defect type coverage](../threads/defect-type-coverage.md)
- [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md)
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md)
- [Electronics assembly defects](../topics/defects-by-material-and-process/electronics-assembly-defects.md)
- [Glossary: A](../glossary/a.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: K](../glossary/k.md)
- [Glossary: L](../glossary/l.md)
- [Glossary: R](../glossary/r.md)
- [Pore and void measures](pore-and-void-measures.md)
- [Processing stages](README.md)
<!-- referenced-by:end -->
