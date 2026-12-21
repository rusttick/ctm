[Home](../README.md) › [Threads](README.md) › Material and defect coverage

# Material and defect coverage

The project must cover every material a CT scanner can image and every kind of [defect](../glossary/d.md#defect) those materials can hold, with plastics, metals and composites of main interest.
This page goes through the [material classes](../glossary/m.md#material-class) one by one and says what the research holds for each, from attenuation data to measurement and defect studies with CT data; the defect types have their own page, [Defect type coverage](defect-type-coverage.md).

## In brief

- Attenuation tables cover every element and compound in a generic way; a compendium gives the composition of about 410 materials, but not of several common engineering alloys and polymers.
- Aluminium alloys, steels and titanium alloys have both dimensional and defect studies with CT data, many from [additive manufacturing](../glossary/a.md#additive-manufacturing).
- Polymers and [fibre composites](../glossary/f.md#fibre-reinforced-polymer) are covered mainly by artefact studies, fibre measurement and void data sets.
- Glass and elastomers have no CT method source, only defect taxonomies; foams have one [segmentation](../glossary/s.md#segmentation) study and no defect source.
- Heavy metals and MeV CT are held only as physics; no dimensional study of them was readable.
- No source maps a material and its thickness to a confidence value carried with the result.

## Where materials come up

- [X-ray physics and material limits](../topics/xray-physics-and-material-limits/README.md): how much each material weakens the beam and where measurement stops. Start with [X-ray attenuation and interaction data](../topics/xray-physics-and-material-limits/xray-attenuation-and-interactions.md), [Penetration limits and voltage selection](../topics/xray-physics-and-material-limits/penetration-limits-and-voltage-selection.md) and [Material limits and measurement confidence](../topics/xray-physics-and-material-limits/material-limits-and-confidence.md).
- [CT standards and performance verification](../topics/ct-standards-and-verification/README.md): newer [acceptance tests](../glossary/a.md#acceptance-test) state error limits per material class and maximum [penetration length](../glossary/p.md#penetration-length); see [How the CT acceptance test designs differ](../topics/ct-standards-and-verification/ct-acceptance-test-designs-compared.md).
- [Reference objects](../topics/reference-objects/README.md): artefacts made of several materials, and their stability; see [Artefacts for material influence and multi-material parts](../topics/reference-objects/material-influence-artefacts.md) and [Materials and stability of reference objects](../topics/reference-objects/artefact-materials-and-stability.md).
- [Defects by material and process](../topics/defects-by-material-and-process/README.md): what can go wrong in each material and process, named and limited; the defect types are followed on [Defect type coverage](defect-type-coverage.md).
- Stages: [stage A (scan planning)](../stages/A-scan-planning.md) plans voltage per material and thickness.
- [stage E (volume artefact correction)](../stages/E-volume-artefact-correction.md) corrects [beam hardening](../glossary/b.md#beam-hardening), which needs per-material data; see [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md).
- [stage I (surface determination)](../stages/I-surface-determination.md) and [stage J (segmentation)](../stages/J-segmentation.md) handle interfaces between materials; see [Multi-material interfaces](../stages/multi-material-interfaces.md).

## Composition and attenuation data

- Element and compound cross sections come from public tables [XCOM](../sources/x/xcom-photon-cross-sections_berger_2010.md).
- A compendium for radiation transport lists the composition of about 410 materials [Detwiler et al. 2021](../sources/m/material-composition-compendium-radiation-transport_detwiler_2021.md), including aluminium alloys, steels, Inconel, nylons, PET, PE, ceramics and glasses.
- Missing: Ti-6Al-4V, AlSi10Mg, PEEK, fibre and matrix data for composites, filled polymers and the process-dependent density of additive parts.

## Material classes

### Aluminium, magnesium and zinc alloys

- Dimensional and surface studies: a stepped aluminium part [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md), an aluminium cylinder [Fleßner et al. 2014a](../sources/l/local-quality-value-surface-points-ct_flessner_2014.md), an aluminium comparison campaign [Obaton et al. 2023](../sources/x/xct-comparison-campaign-aluminium_obaton_2023.md).
- Defect studies: the casting [porosity](../glossary/p.md#porosity) guideline [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md), [die-cast](../glossary/h.md#high-pressure-die-casting) A356 [Nourian-Avval & Fatemi 2020](../sources/p/porosity-hpdc-metallography-radiography-microct_nourian-avval_2020.md), cast-aluminium [fatigue](../glossary/f.md#fatigue) [Palchoudhary et al. 2024](../sources/m/multiscale-probabilistic-hcf-process-pores_palchoudhary_2024.md), and wheels [Kemeter et al. 2024](../sources/d/defect-detection-simulated-data-reduce-labeling_kemeter_2024.md).

### Steels

- Artefact studies: a steel pin in a [step cylinder](../glossary/s.md#step-cylinder) and beam-hardening [phantoms](../glossary/p.md#phantom) [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md) [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md).
- Defect studies: [probability of detection](../glossary/p.md#probability-of-detection) on 17-4 PH additive parts [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md), high-throughput porosity on 316L and 316H [Ziabari et al. 2025](../sources/x/xct-porosity-high-throughput-am-ornl_ziabari_2025.md).

### Titanium alloys

- No composition entry for Ti-6Al-4V.
- Dimensional and artefact studies: a lattice [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md), a titanium ring [Chen et al. 2016](../sources/b/beam-hardening-new-manifestation-correction_chen_2016.md).
- Defect studies on laser powder-bed parts: pore features and fatigue [Moon et al. 2021](../sources/p/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.md), defect classification [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md), Ti-5553 [Massey et al. 2025](../sources/d/defect-damage-am-ti5553-xct-traditional_massey_2025.md).

### Nickel and cobalt alloys

- Turbine blades from radiographs [Valtchanov et al. 2025](../sources/g/gas-turbine-blade-3d2d-registration-ct_valtchanov_2025.md); Inconel and nickel-cobalt additive parts [Rahman et al. 2023](../sources/d/deep-learning-workflow-accelerated-industrial-xct_rahman_2023.md).
- Cobalt-chromium additive porosity [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md) [Era et al. 2024](../sources/p/promptable-defect-segmentation-sam-lam-xct_era_2023.md).

### Heavy metals and MeV CT

- Physics only: a high-energy imaging system for thick steel [Maulin 2022](../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md) and [scatter](../glossary/s.md#scatter) correction at high energy [Tisseur et al. 2018](../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md).
- No dimensional artefact for MeV CT; see [High-energy (MeV) CT](../topics/xray-physics-and-material-limits/high-energy-mev-ct.md) and [Reference objects for high-energy CT and dense parts](../topics/reference-objects/high-energy-and-dense-part-artefacts.md).

### Unfilled polymers

- Artefact and dimensional studies: a polymer part in an [uncertainty](../glossary/m.md#measurement-uncertainty) study [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md), the stability of polymer [step gauges](../glossary/s.md#step-gauge) [Angel et al. 2015](../sources/p/polymer-step-gauge-stability_angel_2015.md), humidity and length [Gonzalez-Madruga et al. 2016](../sources/h/humidity-length-polymer-parts_gonzalezmadruga_2016.md).
- Defects: porosity examples from [material extrusion](../glossary/m.md#material-extrusion) in one book chapter [Sietins et al. 2022](../sources/m/material-evaluation-xct-book-chapter_sietins_2022.md); taxonomies on [Polymer and elastomer moulding defects](../topics/defects-by-material-and-process/polymer-and-elastomer-moulding-defects.md).

### Short- and long-fibre thermoplastics

- Fibre and matrix data are missing.
- Local fibre orientation [Baranowski et al. 2020](../sources/l/local-fibre-orientation-roi-ct_baranowski_2020.md), [warpage](../glossary/w.md#warpage) metrics [Martin et al. 2021](../sources/w/warpage-metrics-composite-components_martin_2021.md).
- Fibre orientation and length in glass-filled PP and PA66 [Salaberger et al. 2015](../sources/f/fibre-orientation-accuracy-xct_salaberger_2015.md) [Martulli et al. 2025](../sources/f/fibre-length-orientation-automated-microct-sfrp_martulli_2025.md); learned segmentation of PA66-GF [Bertoldo et al. 2021](../sources/m/modular-unet-xct-composites-pa66gf_bertoldo_2023.md). See [Fibre orientation and length](../stages/fibre-orientation-and-length.md).

### Carbon- and glass-fibre laminates

- Scan planning by [contrast-to-noise ratio](../glossary/c.md#contrast-to-noise-ratio) for CFRP [Casaccia et al. 2024](../sources/c/ct-parameter-optimization-cnr-cfrp_casaccia_2024.md); carbon-fibre rods in a measurement procedure [Kraemer & Lanza 2016](../sources/m/measurement-procedure-dimensional-ct_kraemer_2016.md).
- [Void](../glossary/v.md#void) data: a carbon/epoxy data set [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md), [digestion](../glossary/a.md#acid-digestion) against CT [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md), a glass-fibre data set [Emerson et al. 2018](../sources/m/multimodal-ud-gfrp-dataset_emerson_2018.md). See [Composite defects](../topics/defects-by-material-and-process/composite-defects.md).

### Ceramics, ceramic- and metal-matrix composites

- No dimensional source.
- Closed porosity in a ceramic composite [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md), fibre beds from [synchrotron data](../glossary/s.md#synchrotron) [de Siqueira et al. 2021](../sources/f/fibre-segmentation-unidirectional-beds-fcn_siqueira_2021.md), [denoising](../glossary/d.md#denoising) of an Al-Si composite [Tsamos et al. 2023](../sources/n/noise-blur-removal-xct-synthcond_tsamos_2023.md).

### Glass

- Composition data only; no CT method source.
- Defect taxonomies: optical [imperfections](../glossary/i.md#imperfection) [ISO 10110-7:2017](../sources/i/iso-10110-7-18-optical-imperfections_iso_2017.md) and float glass [EN 572-2:2012](../sources/e/en-572-2-float-glass-defects_cen_2012.md). See [Glass, ceramic and coating defects](../topics/defects-by-material-and-process/glass-ceramic-and-coating-defects.md).

### Elastomers and foams

- Elastomers: no composition entry and no CT source; a moulding-defect taxonomy only [Mizumoto 2009](../sources/r/rubber-mould-forming-troubles_mizumoto_2009.md).
- Foams: a segmentation of polyurethane foam [Grolig et al. 2025](../sources/h/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.md); no defect source. See [Batteries, mechanical assemblies and foams](../topics/defects-by-material-and-process/batteries-assemblies-and-foams.md).

### Multi-material parts and assemblies

- Artefact studies: metal in plastic [Amirkhanov et al. 2011](../sources/p/projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011.md), multi-material joints [Busch & Hausotte 2022](../sources/e/edge-detection-surface-determination-ct_busch_2022.md), ionisation chambers [Ogonowski et al. 2026](../sources/c/cad-to-ct-registration-cylinders-ellipse-axis_ogonowski_2026.md), plastic with metal discs [Yang et al. 2024](../sources/p/pixel-weighted-multi-pose-fusion-metal-artifact_yang_2024.md).
- No source on defects of assemblies. See [Metal and multi-material effects](../topics/xray-physics-and-material-limits/metal-and-multi-material-effects.md).

### Electronics and batteries

- A circuit board, a light bulb and a battery scanned in several orientations [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md).
- [Solder voids](../glossary/s.md#solder-void) from 2D images [Neeluru & Ahuja 2019](../sources/v/void-segmentation-bga-unet-synthetic_neeluru_2019.md), CT of grid-array workmanship [Ghaffarian 2012](../sources/0-9/3d-xray-ct-bga-cga-workmanship-defects_ghaffarian_2012.md), electrode defects [Günther 2023](../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md). See [Electronics assembly defects](../topics/defects-by-material-and-process/electronics-assembly-defects.md).

## Limits that depend on the material

- Penetration and transmission limits: radiographic voltage charts [International Atomic Energy Agency 2015](../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md), a [transmission threshold](../glossary/r.md#relative-transmission) in metal–polymer assemblies [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md), [maximum detectable steel thickness](../glossary/m.md#maximum-detectable-steel-thickness) in Chinese standards [Chinese CT standards, supplement (series)](../sources/g/gb-t-ct-standards-iso-adoptions-supplement_sac_2021.md).
- Errors that depend on the material [Matsuzaki et al. 2015](../sources/m/material-dependent-xct-errors_matsuzaki_2015.md) [Guo et al. 2024](../sources/m/material-influence-ct-accuracy-experiment_guo_2024.md); per-class limits in the draft acceptance test [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md).
- [Material limits and measurement confidence](../topics/xray-physics-and-material-limits/material-limits-and-confidence.md) gathers these without drawing a conclusion.

## Gaps and open questions

- Composition and attenuation data for Ti-6Al-4V, AlSi10Mg, PEEK, CFRP lay-ups, filled polymers and additive density.
- Any CT method source for glass and elastomers; heavy-metal and MeV dimensional artefacts.
- Reference materials for foams, glass, elastomers and ceramics; long-term stability of CFRP and adhesives.
- Whether a transmission threshold holds for every material; a mapping from material and thickness to confidence.
- The full list is on [Gaps and open questions](gaps-and-open-questions.md).

## See also

- [Defect type coverage](defect-type-coverage.md) — the defect types, their taxonomies and acceptance.
- [Uncertainty from end to end](uncertainty-end-to-end.md) — how confidence is meant to travel with a result.
- [Material limits and measurement confidence](../topics/xray-physics-and-material-limits/material-limits-and-confidence.md) — limits and measured errors by material.
- [Defects, voids and fill (stage O)](../stages/O-defects-voids-fill.md) — the stage that finds and measures defects.

## Sources

- [Amirkhanov et al. 2011](../sources/p/projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011.md) — Projection-Based Metal-Artifact Reduction for Industrial 3D X-ray Computed Tomography
- [Angel et al. 2015](../sources/p/polymer-step-gauge-stability_angel_2015.md) — Medium term stability investigation of polymer step gauges for CT scanner verification
- [Baranowski et al. 2020](../sources/l/local-fibre-orientation-roi-ct_baranowski_2020.md) — Local Fiber Orientation from X-ray Region-of-Interest Computed Tomography of large Fiber Reinforced Composite Components
- [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) — BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deut
- [Berger et al. 2010](../sources/x/xcom-photon-cross-sections_berger_2010.md) — XCOM: Photon Cross Sections Database (version 1.5), NIST Standard Reference Database 8 (XGAM)
- [Bertoldo et al. 2021](../sources/m/modular-unet-xct-composites-pa66gf_bertoldo_2023.md) — A modular U-Net for automated segmentation of X-ray tomography images in composite materials
- [Busch & Hausotte 2022](../sources/e/edge-detection-surface-determination-ct_busch_2022.md) — Application of an edge detection algorithm for surface determination in industrial X-ray computed tomography
- [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md) — Development of Beam Hardening Correction Algorithms for Industrial Computed Tomography
- [Casaccia et al. 2024](../sources/c/ct-parameter-optimization-cnr-cfrp_casaccia_2024.md) — Design of an experimental approach based on the contrast-to-noise ratio measurement for X-ray computed tomography parameters optimization applied to a carbon …
- [Chen et al. 2016](../sources/b/beam-hardening-new-manifestation-correction_chen_2016.md) — 硬化伪影的新型表现形式及其校正 [Form and correction of a new type of artifact induced by beam hardening]
- [Chinese CT standards, supplement (series)](../sources/g/gb-t-ct-standards-iso-adoptions-supplement_sac_2021.md) — Chinese national CT standards not in gb-t-industrial-ct-series_sac_2012: GB/T 41123.1-2021, GB/T 41123.2-2021, GB/T 41123.3-2021 无损检测 工业射线计算机层析成像检测 第1部分：原理、设备和样
- [de Siqueira et al. 2021](../sources/f/fibre-segmentation-unidirectional-beds-fcn_siqueira_2021.md) — A reusable pipeline for large-scale fiber segmentation on unidirectional fiber beds using fully convolutional neural networks
- [Detwiler et al. 2021](../sources/m/material-composition-compendium-radiation-transport_detwiler_2021.md) — Compendium of Material Composition Data for Radiation Transport Modeling, PNNL-15870 Rev
- [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md) — Void Content Determination of Carbon Fiber Reinforced Polymers: A Comparison between Destructive and Non-Destructive Methods
- [Emerson et al. 2018](../sources/m/multimodal-ud-gfrp-dataset_emerson_2018.md) — A multimodal data-set of a unidirectional glass fibre reinforced polymer composite
- [EN 572-2:2012](../sources/e/en-572-2-float-glass-defects_cen_2012.md) — EN 572-2:2012 — Glass in building — Basic soda lime silicate glass products — Part 2: Float glass
- [Era et al. 2024](../sources/p/promptable-defect-segmentation-sam-lam-xct_era_2023.md) — An Unsupervised Approach Towards Promptable Defect Segmentation In Laser Additive Manufacturing By Segment Anything
- [Fleßner et al. 2014a](../sources/l/local-quality-value-surface-points-ct_flessner_2014.md) — Evaluating and visualizing the quality of surface points determined from computed tomography volume data
- [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md) — Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison
- [Ghaffarian 2012](../sources/0-9/3d-xray-ct-bga-cga-workmanship-defects_ghaffarian_2012.md) — 3D X-ray CT for BGA/CGA Workmanship Defect Detection
- [Gonzalez-Madruga et al. 2016](../sources/h/humidity-length-polymer-parts_gonzalezmadruga_2016.md) — The influence of humidity on accuracy length measurement on polymer parts
- [Grolig et al. 2025](../sources/h/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.md) — Unsupervised segmentation of micro-CT scans of polyurethane structures by combining hidden-Markov-random-fields and a U-Net
- [Guo et al. 2024](../sources/m/material-influence-ct-accuracy-experiment_guo_2024.md) — 材料对工业CT测量精度影响的实验研究 [Experimental research on the influence of materials on the measurement accuracy of industrial CT]
- [Günther 2023](../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md) — Untersuchungen zu Fehlern beim Kalandrieren von Lithium-Ionen-Elektroden (Investigations into defects occurring during the calendering of lithium-ion electrodes)
- [International Atomic Energy Agency 2015](../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md) — Guidelines on Training, Examination and Certification in Digital Industrial Radiology Testing (RT-D)
- [ISO 10110-7:2017](../sources/i/iso-10110-7-18-optical-imperfections_iso_2017.md) — ISO 10110-7:2017 — Optics and photonics — Preparation of drawings for optical elements and systems — Part 7: Surface imperfections
- [ISO/DIS 10360-11:2021](../sources/i/iso-dis-10360-11-preview_iso_2021.md) — ISO/DIS 10360-11:2021 — Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the …
- [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md) — Experimental approach for the uncertainty assessment of 3D complex geometry dimensional measurements using computed tomography at the mm and sub-mm scales
- [Kemeter et al. 2024](../sources/d/defect-detection-simulated-data-reduce-labeling_kemeter_2024.md) — Towards Reducing Data Acquisition and Labeling for Defect Detection using Simulated Data
- [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md) — Probability of detection of X-ray computed tomography of additive manufacturing defects
- [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md) — Registration-based multi-orientation tomography
- [Kraemer & Lanza 2016](../sources/m/measurement-procedure-dimensional-ct_kraemer_2016.md) — Assessment of the Measurement Procedure for Dimensional Metrology with X-ray Computed Tomography
- [Martin et al. 2021](../sources/w/warpage-metrics-composite-components_martin_2021.md) — Quantitative Characterization of Warpage for Composite Components
- [Martulli et al. 2025](../sources/f/fibre-length-orientation-automated-microct-sfrp_martulli_2025.md) — Fully automated measurement of the spatial distribution of both fibre length and orientation from micro-CT images of short fibre reinforced polymers
- [Massey et al. 2025](../sources/d/defect-damage-am-ti5553-xct-traditional_massey_2025.md) — Defect and damage characterization of additively manufactured titanium alloy Ti-5553 using traditional computed tomography volume segmentation and machine learning …
- [Matsuzaki et al. 2015](../sources/m/material-dependent-xct-errors_matsuzaki_2015.md) — 幾何形状計測用X線CTにおける試料材質由来の寸法測定誤差に関する研究 [Detecting measurement error caused by object material for dimensional X-ray CT]
- [Maulin 2022](../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md) — Développement d'un système d'imagerie haute énergie et haute résolution
- [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md) — A dataset of void characteristics in multidirectional carbon fiber/epoxy composite laminates, obtained using X-ray micro-computed tomography
- [Mizumoto 2009](../sources/r/rubber-mould-forming-troubles_mizumoto_2009.md) — Troubles and Measures in the Rubber Moulding
- [Moon et al. 2021](../sources/p/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.md) — Impact of Surface and Pore Characteristics on Fatigue Life of Laser Powder Bed Fusion Ti-6Al-4V Alloy Described by Neural Network Models
- [Neeluru & Ahuja 2019](../sources/v/void-segmentation-bga-unet-synthetic_neeluru_2019.md) — Void region segmentation in ball grid array using U-Net approach and synthetic data
- [Nourian-Avval & Fatemi 2020](../sources/p/porosity-hpdc-metallography-radiography-microct_nourian-avval_2020.md) — Characterization and Analysis of Porosities in High Pressure Die Cast Aluminum by Using Metallography, X-Ray Radiography, and Micro-Computed Tomography
- [Obaton et al. 2023](../sources/x/xct-comparison-campaign-aluminium_obaton_2023.md) — Dimensional XCT comparison campaign on an aluminium object
- [Ogonowski et al. 2026](../sources/c/cad-to-ct-registration-cylinders-ellipse-axis_ogonowski_2026.md) — CAD-to-CT Registration of Cylindrical Objects via Ellipse-Based Axis Estimation
- [Palchoudhary et al. 2024](../sources/m/multiscale-probabilistic-hcf-process-pores_palchoudhary_2024.md) — A multi-scale probabilistic methodology to predict high-cycle fatigue lifetime for alloys with process-induced pores
- [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md) — A Surface Determination Technique for Dimensional and Geometrical Analysis in Industrial X-ray Computed Tomography
- [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md) — Feature-based volumetric defect classification in metal additive manufacturing
- [Rahman et al. 2023](../sources/d/deep-learning-workflow-accelerated-industrial-xct_rahman_2023.md) — Deep learning based workflow for accelerated industrial X-ray computed tomography
- [Salaberger et al. 2015](../sources/f/fibre-orientation-accuracy-xct_salaberger_2015.md) — Assessment of accuracy of fibre orientation measurement using X-ray computed tomography
- [Sietins et al. 2022](../sources/m/material-evaluation-xct-book-chapter_sietins_2022.md) — Material Evaluation Using X-ray Computed Tomography (book chapter manuscript; DEVCOM Army Research Laboratory and NASA Goddard)
- [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md) — Porosity Measurements and Analysis for Metal Additive Manufacturing Process Control
- [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md) — Quantitative estimation of closed cell porosity in low density ceramic composites using X-ray microtomography
- [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md) — Simulation-aided investigation of beam hardening induced errors in CT dimensional metrology
- [Tisseur et al. 2018](../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md) — Evaluation of a scattering correction method for high energy tomography
- [Tsamos et al. 2023](../sources/n/noise-blur-removal-xct-synthcond_tsamos_2023.md) — Noise and blur removal from corrupted X-ray computed tomography scans: A multilevel and multiscale deep convolutional framework approach with synthetic training data …
- [Valtchanov et al. 2025](../sources/g/gas-turbine-blade-3d2d-registration-ct_valtchanov_2025.md) — Accurate Reconstruction of Gas Turbine Blade Geometry Using 3D/2D Rigid Registration and CT View Optimization
- [Yang et al. 2024](../sources/p/pixel-weighted-multi-pose-fusion-metal-artifact_yang_2024.md) — Pixel-weighted Multi-pose Fusion for Metal Artifact Reduction in X-ray Computed Tomography
- [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md) — Uncertainty determination of X-ray computed tomography dimensional measurements of additively manufactured metal lattice structures. euspen's 21st International …
- [Ziabari et al. 2025](../sources/x/xct-porosity-high-throughput-am-ornl_ziabari_2025.md) — High-Throughput Characterization Tools/Algorithms To Outline Porosity Variability in AM Samples as a Function of Processing Conditions

## Built from

- [overviews/T12.md](../../overviews/T12.md) — § 4.3 (material classes); § 5.2 "Materials"
- [overviews/P0.md](../../overviews/P0.md) — § 3.5 (material limits); § 5.1 blocks T03, T06
- [PROJECT.md](../../PROJECT.md) — "Scope"; "Inputs" (materials of main interest)

<!-- referenced-by:start -->
## Referenced by

- [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)
- [Cross-cutting threads](README.md)
- [Defect type coverage](defect-type-coverage.md)
- [Defects, voids and fill (stage O)](../stages/O-defects-voids-fill.md)
- [Gaps and open questions](gaps-and-open-questions.md)
- [Gaps by subject](gaps-by-subject.md)
- [Material limits and measurement confidence](../topics/xray-physics-and-material-limits/material-limits-and-confidence.md)
- [National standards families that parallel ISO](national-standards-families.md)
- [Uncertainty from end to end](uncertainty-end-to-end.md)
- [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)
<!-- referenced-by:end -->
