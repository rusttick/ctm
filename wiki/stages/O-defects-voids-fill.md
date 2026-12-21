[Home](../README.md) › [Stages](README.md) › O — Defects, voids and fill

# Defects, voids and fill (stage O)

This stage finds the flaws inside a part, such as [pores](../glossary/p.md#pore), [voids](../glossary/v.md#void), [cracks](../glossary/c.md#crack), [inclusions](../glossary/i.md#inclusion), unfilled regions and misaligned fibres, and measures their size, shape and position in the CT volume.
For first-article inspection these results decide whether the inside of a part is acceptable, so how small a flaw CT can see, and how well it sizes it, matter as much as the outer dimensions.

Previous: [stage N (dimensional evaluation)](N-dimensional-evaluation.md) · Next: [stage P (data quality and limits)](P-data-quality.md) · Works on: [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md); [D0 (raw projections)](../data-levels/D0-raw-projections.md) and [D1 (corrected projections)](../data-levels/D1-corrected-projections.md) through one's own reconstruction, plus a few methods that work on projections

## In brief

- Nearly every [defect](../glossary/d.md#defect) method works on a [reconstructed volume](../glossary/r.md#reconstructed-volume); a surface mesh has no interior to analyse.
- Detection is [segmentation](../glossary/s.md#segmentation): thresholds, mixture models, [random forests](../glossary/r.md#random-forest) and neural networks, each checked against a destructive or optical reference.
- One free casting guideline defines CT porosity measures and a [porosity key](../glossary/p.md#porosity-key); it states that shape measures depend on [resolution](../glossary/r.md#resolution).
- [Probability of detection](../glossary/p.md#probability-of-detection) for CT rests on two NIST papers; the general statistics come from NASA guides and one model-assisted method paper.
- Fibre orientation comes from image texture or from tracking single fibres; stated resolution needs start at about 2–3 voxels per fibre diameter.
- Criticality sources link CT-measured pores to [fatigue](../glossary/f.md#fatigue) life; [fracture mechanics](../glossary/f.md#fracture-mechanics) procedures were not found in open form.
- No source and no open code gives the [uncertainty](../glossary/u.md#uncertainty) of pore volume, diameter or [sphericity](../glossary/s.md#sphericity) as a function of threshold and [voxel size](../glossary/v.md#voxel-size).

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): everything listed for D2, on one's own reconstruction; in addition, a pipeline that reconstructs from few or noisy [projections](../glossary/p.md#projection) with a learned method before it segments flaws [Ziabari et al. 2025](../sources/x/xct-porosity-high-throughput-am-ornl_ziabari_2025.md).
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D2 on one's own reconstruction, plus defect detection on the projections themselves.
  Sources train detectors on simulated X-ray images [Kemeter et al. 2024](../sources/d/defect-detection-simulated-data-reduce-labeling_kemeter_2024.md) or segment voids in 2D images of solder joints [Neeluru & Ahuja 2019](../sources/v/void-segmentation-bga-unet-synthetic_neeluru_2019.md).
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): all the method families below, including synthetic pore generators [Ogoke et al. 2022](../sources/d/deep-learned-generators-porosity-distributions_ogoke_2022.md).
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2. Size and shape measures depend on resolution [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md), and pore counts depend on voxel size [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md).
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): not possible, because the [grey values](../glossary/g.md#grey-value) of the interior are gone. Defects that break the surface show up only as deviations in [stage N (dimensional evaluation)](N-dimensional-evaluation.md); no source treats defect characterisation from a mesh.

## Method families

### Detection and segmentation

Details, training data and numbers are on [Defect detection and segmentation](defect-detection-and-segmentation.md).

- A casting guideline lists [iso-50 %](../glossary/i.md#iso50-threshold), [Otsu](../glossary/o.md#otsu-method) and [Kittler-Illingworth](../glossary/k.md#kittler-illingworth-threshold) thresholds, back-calculation from a body of known inner volume, and [local-contrast](../glossary/l.md#local-adaptive-threshold) thresholds [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md).
- A [Gaussian mixture model](../glossary/g.md#gaussian-mixture-model) fitted by [expectation-maximisation](../glossary/e.md#expectation-maximisation) classed a voxel as void only at 95 % confidence or more [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md).
- Against a [serial-section](../glossary/s.md#serial-sectioning) reference, a random forest found small pores with the fewest false positives; iso-50 missed some of the largest pores [Massey et al. 2025](../sources/d/defect-damage-am-ti5553-xct-traditional_massey_2025.md).
- Learned segmenters were trained on threshold labels [Wong et al. 2021](../sources/v/volumetric-segmentation-am-defects-3d-unet_wong_2021.md), prompted without training [Era et al. 2024](../sources/p/promptable-defect-segmentation-sam-lam-xct_era_2023.md) or trained by [active learning](../glossary/a.md#active-learning) [Ziabari et al. 2025](../sources/x/xct-porosity-high-throughput-am-ornl_ziabari_2025.md).
- A [decision tree](../glossary/d.md#decision-tree) and a neural network sorted [lack of fusion](../glossary/l.md#lack-of-fusion), gas pores and [keyhole pores](../glossary/k.md#keyhole-pore) from nine shape parameters [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md).

### Pore and void measures

Definitions and numbers are on [Pore and void measures](pore-and-void-measures.md).

- The guideline defines [volume porosity](../glossary/p.md#porosity) in three kinds of [reference volume](../glossary/r.md#reference-volume), single-pore volume, [equivalent diameter](../glossary/e.md#equivalent-diameter), sphericity, [compactness](../glossary/c.md#compactness) and distance to the surface [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md).
- Other sources describe pores by an equivalent ellipsoid [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md), by [local thickness](../glossary/l.md#local-thickness) [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md) or by elongation, extent and similar factors [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md).
- CT has been compared with [Archimedes](../glossary/a.md#archimedes-method) density [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md), [acid digestion](../glossary/a.md#acid-digestion) [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md) and metallography [Nourian-Avval & Fatemi 2020](../sources/p/porosity-hpdc-metallography-radiography-microct_nourian-avval_2020.md).

### Probability of detection

The statistics, the CT studies and the stated limits are on [Probability of detection](probability-of-detection.md).

- One CT study used defect volume both as the signal and as the true size, with optically measured reference volumes [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md).
- Another ranked scan settings by image noise and drew POD curves from Otsu-thresholded volumes [Kim et al. 2019a](../sources/x/xct-acquisition-parameters-image-quality-pod_kim_2019.md).
- Stated limits: a pore must span at least 2–3 voxels (8–27 voxels in 3D) [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md); pores near 8 connected voxels were missed [Massey et al. 2025](../sources/d/defect-damage-am-ti5553-xct-traditional_massey_2025.md).
- Statistics guides cover [model-assisted POD](../glossary/m.md#model-assisted-probability-of-detection) [Le Gratiet et al. 2016](../sources/m/model-assisted-pod-metamodel-methodology_le-gratiet_2016.md), [limited-sample POD](../glossary/l.md#limited-sample-pod) [Koshti et al. 2021](../sources/p/pod-ls-pod-nasa-special-nde_koshti_2021.md) and the design of a POD study [NASA Engineering and Safety Center 2022](../sources/p/pod-nasa-nde-standard-study_nesc_2022.md).

### Fibres

Methods and numbers are on [Fibre orientation and length](fibre-orientation-and-length.md).

- Texture-based methods give a [fibre orientation tensor](../glossary/f.md#fibre-orientation-tensor) without resolving single fibres; [individual-fibre tracking](../glossary/i.md#individual-fibre-tracking) gives length too [Utu & Utu 2026](../sources/f/fibre-architecture-digital-twins-sfrp-review_utu_2026.md).
- The share of correctly extracted fibres fell from 97.2 % at 1 µm voxels to 76.9 % at 3 µm [Salaberger et al. 2015](../sources/f/fibre-orientation-accuracy-xct_salaberger_2015.md).
- One tracking method works at about 2.8 voxels per fibre diameter and up to 30 vol % fibre [Martulli et al. 2025](../sources/f/fibre-length-orientation-automated-microct-sfrp_martulli_2025.md).

### Criticality and acceptance

Models, standards and the 2D-versus-3D question are on [Defect criticality and acceptance](defect-criticality-and-acceptance.md).

- Fatigue life has been predicted from pore descriptors by a neural network [Moon et al. 2021](../sources/p/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.md) and by a [weakest-link model](../glossary/w.md#weakest-link-model) fed with CT pore fields [Palchoudhary et al. 2024](../sources/m/multiscale-probabilistic-hcf-process-pores_palchoudhary_2024.md).
- [Extreme value statistics](../glossary/e.md#extreme-value-statistics) estimate the largest defect in a specimen from 2D or 3D data [Nourian-Avval & Fatemi 2020](../sources/p/porosity-hpdc-metallography-radiography-microct_nourian-avval_2020.md).
- The guideline states that [area porosity](../glossary/a.md#area-porosity) from sections and volume porosity from CT are not comparable [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md).

## Open-source tools

- Pore measures on labelled volumes: [PoreSpy](../software/porespy.md) (MIT), [BoneJ](../software/bonej.md) (BSD-2-Clause), [MorphoLibJ](../software/morpholibj.md) (LGPL-3.0), [scikit-image](../software/scikit-image.md) (BSD-3-Clause) and [localthickness](../software/localthickness.md) (GPL-3.0).
- Trainable defect segmentation: [nnU-Net](../software/nnu-net.md) (Apache-2.0; licences of pretrained weights not checked) and [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md) (GPL-3.0, with a GPL-2.0 random-forest part).
- Fibre orientation: [structure-tensor](../software/structure-tensor.md) (MIT).
- Author code named in a paper, licence not read: a fibre-bed segmentation pipeline, stated to be permissive [de Siqueira et al. 2021](../sources/f/fibre-segmentation-unidirectional-beds-fcn_siqueira_2021.md).
- Not found as open code: POD estimation, defect-size uncertainty and individual-fibre tracking.
  The reconstruction and segmentation frameworks of Oak Ridge National Laboratory do not state code availability.

## Uncertainty

- POD curves with [bootstrap](../glossary/b.md#bootstrap) confidence bands are what the stage produces about detection [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md) [Le Gratiet et al. 2016](../sources/m/model-assisted-pod-metamodel-methodology_le-gratiet_2016.md).
  - One study put the uncertainty of the reference volumes, 3–13 % of volume, into the POD regression.
- A review argues that detecting a flaw gives an indication, not a measured value, so [detection uncertainty](../glossary/d.md#detection-uncertainty) is the relevant quantity [Grześkowiak 2024](../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md).
- One [uncertainty budget](../glossary/u.md#uncertainty-budget) after the GUM ([Guide to the expression of uncertainty in measurement](../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement)) for the size of a drilled-hole "defect" gave an expanded uncertainty of about 0.2 mm (k = 2) on its length [Song & Zhang 2023](../sources/c/ct-defect-size-uncertainty_song_2023.md).
- A confidence interval on porosity from the pore statistics leaves out the systematic error of [denoising](../glossary/d.md#denoising) and segmentation [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md).
- Where the chain breaks: no source gives the uncertainty of pore volume, diameter, sphericity or wall distance against threshold, voxel size and noise.
- Segmentation uncertainty upstream is on [Segmentation uncertainty and probabilistic labels](segmentation-uncertainty.md); the whole chain is on [Uncertainty from end to end](../threads/uncertainty-end-to-end.md).

## Gaps and open questions

- CT POD beyond the two NIST papers sits behind walls: simulated POD by pore shape (Baumgärtner 2023), POD from experiment plus simulation (NDT&E Int. 2021) and digital-twin POD.
  NASA's POD study for CT of additive parts exists only as slides; its report (NTRS 20240013267) was not read.
- Crack and planar-defect detectability: no open source was read; planar limits are only asserted [Waller et al. 2014](../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md) [MSFC-STD-3716](../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md).
  The one thin-gap thresholding method held comes from rock fractures [Deng et al. 2016](../sources/i/iterative-local-thresholding-fracture_deng_2016.md).
- Fill, potting, impregnation, underfill and [encapsulation](../glossary/e.md#encapsulation): nothing beyond solder-joint and composite voids. Foams: standards only. Inclusions, welds, assemblies: no CT method source.
- Ground truth for single short fibres is built by hand or by other measurements; an orientation-algorithm comparison (Pinter 2018) was not read.
- No source relates CT porosity keys to leak tightness; the guideline states CT cannot give tightness information.
- Not found in open form: [fracture mechanics](../glossary/f.md#fracture-mechanics) procedures (BS 7910, API 579) and their translation to CT.
  A study of how image processing changes the √area defect parameter (Gebhardt 2022) and a 2026 segmentation-impact study are [metadata](../glossary/m.md#metadata) only.
- Mapping between 2D and 3D size distributions (stereological unfolding, Reppel 2019) was not read.
- Text not read: MIL-HDBK-1823A (no free official copy); ASTM E3505 (designation only); ISO 10110-18 and IEC 61191-6, whose classes stay unmapped to CT measures.
- The research on this stage is not saturated; German foundry material was searched once, other languages not at all.

## See also

- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md) — the stage before; local-thickness tools serve both stages.
- [Data quality and limits (stage P)](P-data-quality.md) — the next stage; detectability limits and image quality.
- [Segmentation (stage J)](J-segmentation.md) and [Learned segmentation](learned-segmentation.md) — segmentation methods in general.
- [Defects by material and process](../topics/defects-by-material-and-process/README.md) — defect taxonomies and acceptance standards by manufacturing process.
- [Two-dimensional and volumetric acceptance](../topics/defects-by-material-and-process/two-dimensional-and-volumetric-acceptance.md) — which acceptance limits are 2D or volumetric, and the quantities CT would have to measure.
- [Casting defects](../topics/defects-by-material-and-process/casting-defects.md), [Additive manufacturing defects](../topics/defects-by-material-and-process/additive-manufacturing-defects.md) and [Composite defects](../topics/defects-by-material-and-process/composite-defects.md) — the processes behind the casting, additive and fibre-composite cases on this page.
- [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md) — when a detection or examination result needs an uncertainty.
- [Material and defect coverage](../threads/material-and-defect-coverage.md) — which materials and defect types have CT sources at all.
- [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md) — artefacts with calibrated pores and fibres.

## Sources

- [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) — BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deut
- [BoneJ](../software/bonej.md)
- [de Siqueira et al. 2021](../sources/f/fibre-segmentation-unidirectional-beds-fcn_siqueira_2021.md) — A reusable pipeline for large-scale fiber segmentation on unidirectional fiber beds using fully convolutional neural networks
- [Deng et al. 2016](../sources/i/iterative-local-thresholding-fracture_deng_2016.md) — Quantifying fracture geometry with X-ray tomography: Technique of Iterative Local Thresholding (TILT) for 3D image segmentation
- [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md) — Void Content Determination of Carbon Fiber Reinforced Polymers: A Comparison between Destructive and Non-Destructive Methods
- [Era et al. 2024](../sources/p/promptable-defect-segmentation-sam-lam-xct_era_2023.md) — An Unsupervised Approach Towards Promptable Defect Segmentation In Laser Additive Manufacturing By Segment Anything
- [Grześkowiak 2024](../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md) — Niepewność i wiarygodność badań nieniszczących, Część 1
- [Kemeter et al. 2024](../sources/d/defect-detection-simulated-data-reduce-labeling_kemeter_2024.md) — Towards Reducing Data Acquisition and Labeling for Defect Detection using Simulated Data
- [Kim et al. 2019a](../sources/x/xct-acquisition-parameters-image-quality-pod_kim_2019.md) — The Influence of X-Ray Computed Tomography Acquisition Parameters on Image Quality and Probability of Detection of Additive Manufacturing Defects
- [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md) — Probability of detection of X-ray computed tomography of additive manufacturing defects
- [Koshti et al. 2021](../sources/p/pod-ls-pod-nasa-special-nde_koshti_2021.md) — Guidebook for Limited Sample Probability of Detection (LS-POD) Demonstration for Signal-Response Nondestructive Evaluation (NDE) Methods
- [Le Gratiet et al. 2016](../sources/m/model-assisted-pod-metamodel-methodology_le-gratiet_2016.md) — Model Assisted Probability of Detection curves: new statistical tools and progressive methodology
- [localthickness](../software/localthickness.md)
- [Martulli et al. 2025](../sources/f/fibre-length-orientation-automated-microct-sfrp_martulli_2025.md) — Fully automated measurement of the spatial distribution of both fibre length and orientation from micro-CT images of short fibre reinforced polymers
- [Massey et al. 2025](../sources/d/defect-damage-am-ti5553-xct-traditional_massey_2025.md) — Defect and damage characterization of additively manufactured titanium alloy Ti-5553 using traditional computed tomography volume segmentation and machine learning …
- [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md) — A dataset of void characteristics in multidirectional carbon fiber/epoxy composite laminates, obtained using X-ray micro-computed tomography
- [Moon et al. 2021](../sources/p/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.md) — Impact of Surface and Pore Characteristics on Fatigue Life of Laser Powder Bed Fusion Ti-6Al-4V Alloy Described by Neural Network Models
- [MorphoLibJ](../software/morpholibj.md)
- [MSFC-STD-3716](../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md) — MSFC-STD-3716 — . Standard for Additively Manufactured Spaceflight Hardware by Laser Powder Bed Fusion in Metals. NASA Marshall Space Flight Center.
- [NASA Engineering and Safety Center 2022](../sources/p/pod-nasa-nde-standard-study_nesc_2022.md) — Guidance on the design and analysis of a NASA Standard NDE probability of detection study (NESC-TI-21-01657)
- [Neeluru & Ahuja 2019](../sources/v/void-segmentation-bga-unet-synthetic_neeluru_2019.md) — Void region segmentation in ball grid array using U-Net approach and synthetic data
- [nnU-Net](../software/nnu-net.md)
- [Nourian-Avval & Fatemi 2020](../sources/p/porosity-hpdc-metallography-radiography-microct_nourian-avval_2020.md) — Characterization and Analysis of Porosities in High Pressure Die Cast Aluminum by Using Metallography, X-Ray Radiography, and Micro-Computed Tomography
- [Ogoke et al. 2022](../sources/d/deep-learned-generators-porosity-distributions_ogoke_2022.md) — Deep-Learned Generators of Porosity Distributions Produced During Metal Additive Manufacturing
- [Palchoudhary et al. 2024](../sources/m/multiscale-probabilistic-hcf-process-pores_palchoudhary_2024.md) — A multi-scale probabilistic methodology to predict high-cycle fatigue lifetime for alloys with process-induced pores
- [PoreSpy](../software/porespy.md)
- [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md) — Feature-based volumetric defect classification in metal additive manufacturing
- [Salaberger et al. 2015](../sources/f/fibre-orientation-accuracy-xct_salaberger_2015.md) — Assessment of accuracy of fibre orientation measurement using X-ray computed tomography
- [scikit-image](../software/scikit-image.md)
- [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md) — Porosity Measurements and Analysis for Metal Additive Manufacturing Process Control
- [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md) — Quantitative estimation of closed cell porosity in low density ceramic composites using X-ray microtomography
- [Song & Zhang 2023](../sources/c/ct-defect-size-uncertainty_song_2023.md) — 工业CT系统检测过程中缺欠尺寸的测量不确定度 [Measurement uncertainty of defect (missing) dimensions in the detection process of industrial CT systems]
- [structure-tensor](../software/structure-tensor.md)
- [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md)
- [Utu & Utu 2026](../sources/f/fibre-architecture-digital-twins-sfrp-review_utu_2026.md) — From Fiber Architecture to Digital Twins: Characterization, Orientation Modeling, and Artificial Intelligence in Short Fiber-Reinforced Polymer Composites
- [Waller et al. 2014](../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md) — Nondestructive Evaluation of Additive Manufacturing: State-of-the-Discipline Report
- [Wong et al. 2021](../sources/v/volumetric-segmentation-am-defects-3d-unet_wong_2021.md) — Automatic Volumetric Segmentation of Additive Manufacturing Defects with 3D U-Net
- [Ziabari et al. 2025](../sources/x/xct-porosity-high-throughput-am-ornl_ziabari_2025.md) — High-Throughput Characterization Tools/Algorithms To Outline Porosity Variability in AM Samples as a Function of Processing Conditions

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row O; scope notes of proposed areas P0-13 and P0-14
- [areas/T06/digest.md](../../areas/T06/digest.md) — overview; topics 1–7; gaps; saturation; terminology; cross-references
- [overviews/T12.md](../../overviews/T12.md) — § 1; § 2.5 row O and the "O:" source list; § 3.1 step 10; § 3.2 step 7; § 3.3 step 12; § 3.4 step 9; § 3.5 step 7; § 4.1 row O; § 4.3; § 5.1–5.5 items on O; § 6.3, § 6.4
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T06; § 5.1 block T06; disposition of P0-13 and P0-14
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; "Defects, porosity, fibres (O)"
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table (localthickness, BoneJ)

<!-- referenced-by:start -->
## Referenced by

- [CT and NDT report clauses](../topics/report-formats/ct-and-ndt-report-clauses.md)
- [CT standards and performance verification](../topics/ct-standards-and-verification/README.md)
- [Data quality and limits (stage P)](P-data-quality.md)
- [Defect criticality and acceptance](defect-criticality-and-acceptance.md)
- [Defect detection and segmentation](defect-detection-and-segmentation.md)
- [Defect type coverage](../threads/defect-type-coverage.md)
- [Defect, imperfection, flaw and discontinuity](../topics/defects-by-material-and-process/defect-imperfection-flaw-vocabulary.md)
- [Defects by material and process](../topics/defects-by-material-and-process/README.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Fibre orientation and length](fibre-orientation-and-length.md)
- [First article inspection](../topics/first-article-inspection/README.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: C](../glossary/c.md)
- [Learned segmentation](learned-segmentation.md)
- [Material and defect coverage](../threads/material-and-defect-coverage.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Overview](../start/overview.md)
- [Pipeline from D2, steps 8 to 14](../data-levels/pipeline-from-d2-steps-8-to-14.md)
- [Pore and void measures](pore-and-void-measures.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Probability of detection](probability-of-detection.md)
- [Processing stages](README.md)
- [Product definition for additive manufacturing](../topics/cad-and-pmi-inputs/additive-manufacturing-product-definition.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Report and output formats](../topics/report-formats/README.md)
- [Reproducibility and archival](../topics/reproducibility-and-archival/README.md)
- [Segmentation (stage J)](J-segmentation.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [The processing pipeline](../start/pipeline.md)
- [Tolerancing specific to manufacturing processes](../topics/tolerancing-gdt-gps/process-specific-tolerancing.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Wall thickness and warpage](wall-thickness-and-warpage.md)
- [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md)
<!-- referenced-by:end -->
