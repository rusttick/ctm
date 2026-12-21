[Home](../README.md) › [Stages](README.md) › [O — Defects, voids and fill](O-defects-voids-fill.md) › Pore and void measures

# Pore and void measures

Once [defects](../glossary/d.md#defect) are segmented, the part and each defect in it are described by numbers: [porosity](../glossary/p.md#porosity), pore volume, [equivalent diameter](../glossary/e.md#equivalent-diameter), shape factors and distance to the surface.
These numbers depend on how each is defined and on the threshold and [voxel size](../glossary/v.md#voxel-size) used, and the research found no study of how much.

## In brief

- One free guideline, BDG P 203 for light-alloy castings, defines CT porosity quantities and a [porosity key](../glossary/p.md#porosity-key) for drawings.
- Other sources use their own descriptor sets: equivalent ellipsoids, [local thickness](../glossary/l.md#local-thickness), maximum diameter, elongation, extent and others.
- The guideline states that [sphericity](../glossary/s.md#sphericity) and [compactness](../glossary/c.md#compactness) depend strongly on [resolution](../glossary/r.md#resolution) and should only be compared, not used as absolute values.
- Pore counts on one sample differed about sixfold between two voxel sizes.
- CT, density measurement, [acid digestion](../glossary/a.md#acid-digestion) and metallography give different porosity values; none is a perfect reference.
- No source gives the [uncertainty](../glossary/u.md#uncertainty) of these measures as a function of threshold, voxel size and noise.

## Quantities in the BDG P 203 guideline

- [Volume porosity](../glossary/p.md#porosity) is defined for three kinds of [reference volume](../glossary/r.md#reference-volume) [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md):
  - global (PG), over the whole part;
  - in a freely defined region (PROI);
  - in a geometric reference volume (PV), by default the largest cube that fits, placed where porosity is highest.
- Per pore: volume Vp, diameter of the enclosing sphere, equivalent diameter, sphericity and compactness.
- Between pores and to the part: the gap between neighbouring pores and the distance to the surface.
  - A gap computed from enclosing spheres can be negative; the guideline leaves the calculation rules to agreement between supplier and customer.
- Further terms: the size below which pores are ignored, the number of pores permitted, and macro-porosity (0.5 mm and above) against micro-porosity.
- A porosity key combines these on a drawing, for example "BDG P203 - PV7 / Op6 / UOp2".
  - It reads: at most 7 % porosity in the reference volume, largest pore 6 mm, pores of 2 mm and below ignored.
- Pores near surfaces or in thin walls can be wrongly assigned to the surrounding air.
- The guideline's example data were taken at a voxel size of 19.35 µm.

## Other descriptor sets

- Voids in carbon/epoxy laminates were described by an equivalent ellipsoid with the same inertia tensor [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md).
  - Per void: volume, centroid, three semi-axes, in-plane orientation, an elongation factor and a [roundness](../glossary/r.md#roundness) factor.
  - Void contents were 0.22, 0.40, 0.78, 0.26 and 1.24 % for five lay-ups at 6.56 µm pixels; the voids were induced on purpose.
  - The image stacks and void tables are public.
- Pore size as local thickness (the largest inscribed sphere), with closed porosity and pore count [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md).
- Maximum 3D diameter, equivalent-area diameter, sphericity, elongation and position [Ziabari et al. 2025](../sources/x/xct-porosity-high-throughput-am-ornl_ziabari_2025.md).
  - Void density was also reported with surface layers of 52, 104 and 208 µm left out, to separate near-surface from bulk flaws.
- Maximum dimension, sphericity, roundness, sparseness, aspect ratio, elongation and extent, used to classify defect types [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md).
- Per pore coordinate, diameter, compactness and sphericity, with projected area perpendicular to the load [Moon et al. 2021](../sources/p/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.md).
- A survey chapter lists the usual outputs: overall void percentage, porosity against distance from the surface, sphericity and void-volume histograms [Sietins et al. 2022](../sources/m/material-evaluation-xct-book-chapter_sietins_2022.md).
  - Internal voids are separated from the outside air by morphological steps.
- In a high-porosity cobalt-chromium (CoCr) sample, about 93 % of the pore volume formed one connected cluster at both resolutions ([percolation](../glossary/p.md#percolation) test) [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md).

## Resolution, threshold and partial volume

- One CoCr sample with isolated pores, scanned at about 0.8 and 2.4–2.5 µm voxels, gave about 1400 pores at high resolution and about 8100 at low [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md).
  - In two low-porosity cylinders CT found zero porosity where the other methods gave about 1–2 %.
- A virtual porosity sample (1 % porosity, spherical pores, 2 µm voxels) was scanned in simulation at four levels of physical detail [Bircher et al. 2021](../sources/t/traceable-porosity-digital-twins_bircher_2021.md).
  - Detected pores fell from 1813 to 1722–1767, and the porosity error ranged from −0.1 % to −6.8 %.
  - A 3 × 3 × 3 [median filter](../glossary/m.md#median-filter) raised the error to −10.4 %.
- In a calibrated AlSi10Mg artefact, all compared [segmentation](../glossary/s.md#segmentation) methods agreed for pores larger than five voxels, with systematic errors of about one voxel [Holgado et al. 2025](../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md).
- In a dismountable aluminium [reference object](../glossary/r.md#reference-defect), best scan settings gave errors below 5 µm on calotte diameters and below 3 µm on depths [Hermanek & Carmignato 2016](../sources/p/porosity-reference-object-xct_hermanek_2016.md).
  - Defects of 100–200 µm were harder, with errors growing fast for the smallest.
- With powder trapped in the pores, deviations for the smallest pores exceeded 50 % with one commercial algorithm and were 20–40 % with another [Bonato et al. 2025](../sources/c/ct-porosity-reference-object-pbf_bonato_2025.md).
- At 5 µm voxels, 20 µm artificial defects were detected and sized within 10 µm of metallography; smaller ones erred more, put down to the [partial-volume effect](../glossary/p.md#partial-volume-effect) (abstract only) [Tu et al. 2024](../sources/a/am-small-defects-microct-metallography_tu_2024.md).

## CT against destructive references

- CT, [Archimedes](../glossary/a.md#archimedes-method) density and mass over volume disagreed on CoCr disks [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md).
  - Reasons given: pores open to the surface, the [detectability limit](../glossary/d.md#detectability-limit) of CT, and the subjective threshold.
- Acid digestion of carbon-fibre laminates was compared with CT at 3.5 µm pixels [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md).
  - Sulfuric-acid digestion varied about one third as much as nitric-acid digestion; the two differed by 0.35 %.
  - CT found voids larger than about 3 µm consistently; digestion cannot show void shape.
- In [high-pressure die-cast](../glossary/h.md#high-pressure-die-casting) A356 aluminium, pores on micrographs were smaller than in CT at 12 µm voxels [Nourian-Avval & Fatemi 2020](../sources/p/porosity-hpdc-metallography-radiography-microct_nourian-avval_2020.md).
- A closed-porosity study gave 95 % confidence intervals from the pore-size distribution, without the systematic error of [denoising](../glossary/d.md#denoising) and segmentation [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md).

## Open-source tools

- [PoreSpy](../software/porespy.md) (MIT): porosity, porosity profiles, pore-size distributions, local thickness, percolation tests, [watershed](../glossary/w.md#watershed) pore partition and 3D region properties.
  Its README says it is not a segmentation package for general defects.
- [BoneJ](../software/bonej.md) (BSD-2-Clause): thickness, skeleton analysis, ellipsoid factor and anisotropy on binary 3D images; designed for bone.
- [MorphoLibJ](../software/morpholibj.md) (LGPL-3.0): volume, surface area, inertia ellipsoid and Feret diameters of labelled regions.
- [scikit-image](../software/scikit-image.md) (BSD-3-Clause): region properties of labelled volumes. [localthickness](../software/localthickness.md) (GPL-3.0): local thickness and separation maps.
- No open tool estimates the uncertainty of a defect size.

## Gaps and open questions

- No source quantifies the uncertainty of pore volume, equivalent diameter, sphericity or distance to the wall against threshold, voxel size and noise for engineering materials.
  Searches returned only biomedical and rock studies, which were not included.
- The guideline leaves the rules for the distance to the surface and the pore gap to agreement.
- Many [reference objects](../glossary/r.md#reference-object) for porosity sit on [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md); several Chinese papers here were read as abstracts only.

## See also

- [Defects, voids and fill (stage O)](O-defects-voids-fill.md) — the parent stage page.
- [Defect detection and segmentation](defect-detection-and-segmentation.md) — how the defects are found first.
- [Defect criticality and acceptance](defect-criticality-and-acceptance.md) — how these measures enter acceptance and fatigue models.
- [Wall thickness and warpage](wall-thickness-and-warpage.md) — the same local-thickness tools applied to walls.
- [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md) — closed calottes, etched and printed pores and other porosity references.
- [Casting defects](../topics/defects-by-material-and-process/casting-defects.md) — casting porosity guidelines and graded images.
- [Two-dimensional and volumetric acceptance](../topics/defects-by-material-and-process/two-dimensional-and-volumetric-acceptance.md) — the quantities volumetric acceptance would need CT to measure.

## Sources

- [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) — BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deut
- [Bircher et al. 2021](../sources/t/traceable-porosity-digital-twins_bircher_2021.md) — High-resolution X-ray computed tomography for additive manufacturing: towards traceable porosity defect measurements using digital twins
- [Bonato et al. 2025](../sources/c/ct-porosity-reference-object-pbf_bonato_2025.md) — Improving X-ray CT porosity analysis towards enhanced in-situ monitoring and real-time defect prediction in metal laser powder bed fusion
- [BoneJ](../software/bonej.md)
- [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md) — Void Content Determination of Carbon Fiber Reinforced Polymers: A Comparison between Destructive and Non-Destructive Methods
- [Hermanek & Carmignato 2016](../sources/p/porosity-reference-object-xct_hermanek_2016.md) — Reference object for evaluating the accuracy of porosity measurements by X-ray computed tomography
- [Holgado et al. 2025](../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md) — Metrological evaluation and classification of porosity in metal additive manufacturing using X-ray computed tomography
- [localthickness](../software/localthickness.md)
- [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md) — A dataset of void characteristics in multidirectional carbon fiber/epoxy composite laminates, obtained using X-ray micro-computed tomography
- [Moon et al. 2021](../sources/p/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.md) — Impact of Surface and Pore Characteristics on Fatigue Life of Laser Powder Bed Fusion Ti-6Al-4V Alloy Described by Neural Network Models
- [MorphoLibJ](../software/morpholibj.md)
- [Nourian-Avval & Fatemi 2020](../sources/p/porosity-hpdc-metallography-radiography-microct_nourian-avval_2020.md) — Characterization and Analysis of Porosities in High Pressure Die Cast Aluminum by Using Metallography, X-Ray Radiography, and Micro-Computed Tomography
- [PoreSpy](../software/porespy.md)
- [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md) — Feature-based volumetric defect classification in metal additive manufacturing
- [scikit-image](../software/scikit-image.md)
- [Sietins et al. 2022](../sources/m/material-evaluation-xct-book-chapter_sietins_2022.md) — Material Evaluation Using X-ray Computed Tomography (book chapter manuscript; DEVCOM Army Research Laboratory and NASA Goddard)
- [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md) — Porosity Measurements and Analysis for Metal Additive Manufacturing Process Control
- [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md) — Quantitative estimation of closed cell porosity in low density ceramic composites using X-ray microtomography
- [Tu et al. 2024](../sources/a/am-small-defects-microct-metallography_tu_2024.md) — 增材制造小缺陷的显微CT检测 [Micro-CT detection of small defects in additive manufacturing]
- [Ziabari et al. 2025](../sources/x/xct-porosity-high-throughput-am-ornl_ziabari_2025.md) — High-Throughput Characterization Tools/Algorithms To Outline Porosity Variability in AM Samples as a Function of Processing Conditions

## Built from

- [areas/T06/digest.md](../../areas/T06/digest.md) — topics 2 (ground truth), 3 and 5; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 3.3 step 12; § 3.4 step 9; § 4.1 row O
- [overviews/P0.md](../../overviews/P0.md) — § 5.1 block T06 (porosity artefacts)
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table (localthickness)

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing defects](../topics/defects-by-material-and-process/additive-manufacturing-defects.md)
- [Casting defects](../topics/defects-by-material-and-process/casting-defects.md)
- [Composite defects](../topics/defects-by-material-and-process/composite-defects.md)
- [CT standards for additive manufacturing](../topics/ct-standards-and-verification/additive-manufacturing-ct-standards.md)
- [Defect criticality and acceptance](defect-criticality-and-acceptance.md)
- [Defect detection and segmentation](defect-detection-and-segmentation.md)
- [Defect type coverage](../threads/defect-type-coverage.md)
- [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md)
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: A](../glossary/a.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: E](../glossary/e.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: V](../glossary/v.md)
- [Powder metallurgy and sintering defects](../topics/defects-by-material-and-process/powder-metallurgy-and-sintering-defects.md)
- [Processing stages](README.md)
- [Two-dimensional and volumetric acceptance](../topics/defects-by-material-and-process/two-dimensional-and-volumetric-acceptance.md)
<!-- referenced-by:end -->
