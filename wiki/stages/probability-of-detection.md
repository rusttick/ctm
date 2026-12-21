[Home](../README.md) › [Stages](README.md) › [O — Defects, voids and fill](O-defects-voids-fill.md) › Probability of detection

# Probability of detection

[Probability of detection](../glossary/p.md#probability-of-detection) (POD) states how likely an inspection is to find a flaw of a given size; the size found with 90 % probability at 95 % confidence is the usual single figure.
For CT it tells which [defects](../glossary/d.md#defect) a scan can be trusted to reveal, and the open research holds two CT-specific POD studies, general statistics guides, and a set of detectability limits stated in voxels.

## In brief

- POD curves are built from [hit/miss data](../glossary/h.md#hitmiss-data) (found or not) or from [signal-response data](../glossary/s.md#signal-response-data) (a measured response against true flaw size).
- Two NIST papers apply signal-response POD to CT, using defect volume as the signal.
- The statistics guides held are not CT-specific: model-assisted POD, limited-sample POD and the design of a POD study.
- Detectability limits are stated as voxel counts: 2–3 voxels across, 8 connected voxels, or 2 voxels as a software limit.
- A NASA standard requires a POD study before CT may be used on fracture-critical metal parts.
- No open code for POD estimation was found, and most CT-specific POD papers sit behind walls.

## Terms used in the sources

- In hit/miss data each flaw is a binary call; in signal-response data a scalar response (â) is regressed on true size (a) and a [decision threshold](../glossary/d.md#decision-threshold) turns it into calls [Le Gratiet et al. 2016](../sources/m/model-assisted-pod-metamodel-methodology_le-gratiet_2016.md).
- The [reliably detectable flaw size](../glossary/r.md#reliably-detectable-flaw-size) a90/95 is the size found with 90 % probability at 95 % confidence, as defined in MIL-HDBK-1823A [NASA-STD-5009C](../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md).
- The [probability of false call](../glossary/p.md#probability-of-false-call) counts indications where there is no flaw; it trades against POD as the threshold moves [Koshti et al. 2021](../sources/p/pod-ls-pod-nasa-special-nde_koshti_2021.md).
- A review argues that [non-destructive testing](../glossary/n.md#non-destructive-testing) gives indications rather than measured values, so the quantity of interest is [detection uncertainty](../glossary/d.md#detection-uncertainty) [Grześkowiak 2024](../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md).
  - It quotes a Nordtest reading of a90/95 for hit/miss data: 45 of 46 flaws found.

## POD studies for CT

### Signal response with defect volumes

- A two-piece 17-4 stainless steel cylinder made by [laser powder bed fusion](../glossary/l.md#laser-powder-bed-fusion) carried 14 slots, 1 mm long and 40 µm deep, 10 µm to 1 mm wide [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md).
  - The slots became internal defects when the pieces were mated; their volumes were measured optically on the open pieces, with 3–13 % [uncertainty](../glossary/u.md#uncertainty).
- CT volumes came from local-contrast thresholding at 18.7 µm pixels; the decision threshold was 8 voxels, from a sampling argument.
- The POD curve came from a log-scale regression that includes the uncertainty of the [reference volumes](../glossary/r.md#reference-volume); confidence bands came from the [bootstrap](../glossary/b.md#bootstrap).
- Leaving out the reference uncertainty underestimated POD for the chosen threshold.
- Stated limits: simple rectangular defects only, in a three-page extended abstract; real defect shapes are future work.

### Scan settings, noise and POD

- Hollow cubes of 200 µm to 2 mm edge, holding trapped powder, were scanned 20 times in a fractional factorial design over six settings [Kim et al. 2019a](../sources/x/xct-acquisition-parameters-image-quality-pod_kim_2019.md).
- Image noise was the response; a [LASSO regression](../glossary/l.md#lasso-regression) ranked the settings.
  - Coefficients: −0.32 for images averaged per [projection](../glossary/p.md#projection), 0.18 for magnification, 0.16 for frame rate, −0.061 for voltage.
- Otsu thresholding gave detection calls and volumes; 200 µm cubes were not always found at high noise.
- The paper discusses how the decision threshold relates to a [critical defect](../glossary/c.md#critical-defect) size, balancing true and false positive rates.
- True sizes could not be measured independently of CT, so the POD numbers are illustrative; so are the 8-voxel threshold and the 100 µm critical size.

### Simulated studies

- Hit/miss POD was computed on simulated scans of an aluminium cylinder head with six defect types [Yosifov et al. 2023](../sources/d/defect-detectability-pod-traditional-dl_yosifov_2023.md).
  - Detectors: k-means, [watershed](../glossary/w.md#watershed) and Otsu in 2D; U-Net, V-Net and a modified 3D U-Net.
  - Defects around 400 µm became hard to segment in noisy data; the networks found more defects, strongly so for irregular shapes.
- Simulated radiographs of voids in acrylic (PMMA), aluminium and iron showed how [scatter](../glossary/s.md#scatter) changes detection by trained networks [Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md).
  - Scatter changed the 90 % detectable size by under 5 % in most cases, and by about 15 % (about 0.4 mm) where the [scatter-to-primary ratio](../glossary/s.md#scatter-to-primary-ratio) lay between 1 and 5.
- A virtual [porosity](../glossary/p.md#porosity) sample gave a minimum detectable radius of about 1.5 voxels (3 µm) with a point source [Bircher et al. 2021](../sources/t/traceable-porosity-digital-twins_bircher_2021.md).
  - With a finite [focal spot](../glossary/f.md#focal-spot) it was about the spot's width (4 µm); after median [filtering](../glossary/f.md#filtering), about 3 voxels (6 µm).

## Statistics guides, not specific to CT

- [Model-assisted probability of detection](../glossary/m.md#model-assisted-probability-of-detection) runs a simulator over sampled inputs and builds POD from the continuous response [Le Gratiet et al. 2016](../sources/m/model-assisted-pod-metamodel-methodology_le-gratiet_2016.md).
  - It compares the classical Berens model, a variant without the normality assumption, and two [metamodels](../glossary/m.md#metamodel) (polynomial chaos, [kriging](../glossary/g.md#gaussian-process)).
  - Sobol' sensitivity indices on the POD curve show which inputs drive detection.
  - On an eddy-current example the four estimators gave a90 about 0.30–0.305 mm and a90/95 between 0.305 and 0.32 mm.
- [Limited-sample POD](../glossary/l.md#limited-sample-pod) demonstrates 90/95 POD at one target size from about 10–30 flawed and 40–60 unflawed measurements [Koshti et al. 2021](../sources/p/pod-ls-pod-nasa-special-nde_koshti_2021.md).
  - It applies only to signal-response methods; for CT the signal would have to be one scalar per flaw.
- A NASA guide sets out a full POD study: 40 flaws for signal response and 60 for hit/miss, and about ten inspectors in a fully crossed design [NASA Engineering and Safety Center 2022](../sources/p/pod-nasa-nde-standard-study_nesc_2022.md).
  - It notes that CT can measure some flaws without destroying them, so specimens can be reused; [cracks](../glossary/c.md#crack) may need proof loading to open them.

## Detectability limits as stated

- BDG P 203: the [smallest detectable pore](../glossary/d.md#detectability-limit) is at least 2–3 native [voxel sizes](../glossary/v.md#voxel-size), i.e. 8–27 voxels in 3D; a [contrast-to-noise ratio](../glossary/c.md#contrast-to-noise-ratio) of at least 3 counts as reliable [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md).
- Pores near 8 connected voxels were missed against a serial-section reference [Massey et al. 2025](../sources/d/defect-damage-am-ti5553-xct-traditional_massey_2025.md).
- CT reported zero porosity where density methods found about 1–2 % [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md).
- Pores were detected only above about 28–42 µm at voxels of 14 µm or larger [Moon et al. 2021](../sources/p/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.md).
- Voids under two voxels (562 µm³) were discarded by the software [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md); voids above about 3 µm were found at 3.5 µm pixels [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md).
- [Detail detectability](../glossary/d.md#detail-detectability) was predicted from contrast-detail curves and the [modulation transfer function](../glossary/m.md#modulation-transfer-function), tested on aluminium discs with 50–250 µm holes [Ewert et al. 2023](../sources/d/detail-detectability-ct-hole-phantoms_ewert_2023.md).
  - The limit depends on ray path length and on the shape of the indication.
  - The ASTM practice for this, ASTM E3505, is recorded by designation only; its text was not read [ASTM E3505-25](../sources/a/astm-e3505-ct-detail-detection-sensitivity_astm_2025.md).
- A survey separates general [image quality indicators](../glossary/i.md#image-quality-indicator) from representative ones that resemble the part [Sietins et al. 2022](../sources/m/material-evaluation-xct-book-chapter_sietins_2022.md).
  - It notes that contrast sensitivity should show that a void of relevant shape and size is detectable in similar material and thickness.

## Reference defects for detection studies

- A NIST silicon [phantom](../glossary/p.md#phantom) holds etched holes from 400 µm down to 4.4 µm in √2 steps, sealed by bonding, with sizes from electron microscopy [Kim et al. 2025b](../sources/x/xct-flaw-phantom-photolithography_kim_2025.md).
  - It is meant for POD and pore-sizing studies; CT measurements of it are future work.
- A test block placed in the region of interest showed smaller detectable defects at higher magnification and less eccentric placement (abstract only) [Meng & Xiao 2024](../sources/a/am-microdefect-ct-sensitivity-test-block_meng_2024.md).
- In test blocks for aviation parts, through holes were easier to detect than blind holes; holes near the centre suffered from [ring artefacts](../glossary/r.md#ring-artefact) (abstract only) [Cong et al. 2024](../sources/a/aviation-slm-reference-test-blocks-ct_cong_2024.md).
- More [reference defects](../glossary/r.md#reference-defect) are on [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md).

## Use in standards

- NASA-STD-5009C tabulates crack sizes for standard methods and requires a POD study to establish the capability of CT [NASA-STD-5009C](../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md).
- NASA-STD-6030 treats the inspection of its highest-class additive parts as such "special" NDE; detectable sizes must be demonstrated [NASA-STD-6030](../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md).
- A 2014 NASA survey found no POD data for [additively made](../glossary/a.md#additive-manufacturing) parts [Waller et al. 2014](../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md).

## Gaps and open questions

- No open code estimates POD from CT data.
- Behind walls: simulated POD of pores by shape (Baumgärtner 2023), POD merging experiment and simulation (NDT&E Int. 2021) and digital-twin POD.
- MIL-HDBK-1823A has no free official copy; the NASA guides reproduce its method. A UK report on POD curves (Georgiou 2006) was not read.
- Crack and planar-defect detectability by CT: no open source.

## See also

- [Defects, voids and fill (stage O)](O-defects-voids-fill.md) — the parent stage page.
- [Data quality and limits (stage P)](P-data-quality.md) — image quality and detectability as data-quality indicators.
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md) — measurement uncertainty and decision rules, the counterpart for measured values.
- [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md) — detection uncertainty, and when a test needs an uncertainty at all.
- [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md) — detail detection sensitivity and image-quality tests in standards.
- [Defect criticality and fitness for purpose](../topics/defects-by-material-and-process/defect-criticality-and-fitness-for-purpose.md) — production quality against fitness for purpose, and fracture-mechanics rules.

## Sources

- [Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) — Quantifying the effect of X-ray scattering for data generation in real-time defect detection
- [ASTM E3505-25](../sources/a/astm-e3505-ct-detail-detection-sensitivity_astm_2025.md) — ASTM E3505-25 — Standard Practice for Direct Determination of Computed Tomography (CT) Detail Detection Sensitivity and Calculation of Numerical Detection Limit
- [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) — BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deut
- [Bircher et al. 2021](../sources/t/traceable-porosity-digital-twins_bircher_2021.md) — High-resolution X-ray computed tomography for additive manufacturing: towards traceable porosity defect measurements using digital twins
- [Cong et al. 2024](../sources/a/aviation-slm-reference-test-blocks-ct_cong_2024.md) — 航空增材SLM制件对比试块的代表性研究 [Representativeness of reference test blocks for aviation additive SLM parts]
- [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md) — Void Content Determination of Carbon Fiber Reinforced Polymers: A Comparison between Destructive and Non-Destructive Methods
- [Ewert et al. 2023](../sources/d/detail-detectability-ct-hole-phantoms_ewert_2023.md) — Numerische Vorhersage der Detail-Erkennbarkeit durch menschliche Bewerter in der industriellen Computer-Tomographie [Numerical prediction of detail visibility by human …
- [Grześkowiak 2024](../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md) — Niepewność i wiarygodność badań nieniszczących, Część 1
- [Kim et al. 2019a](../sources/x/xct-acquisition-parameters-image-quality-pod_kim_2019.md) — The Influence of X-Ray Computed Tomography Acquisition Parameters on Image Quality and Probability of Detection of Additive Manufacturing Defects
- [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md) — Probability of detection of X-ray computed tomography of additive manufacturing defects
- [Kim et al. 2025b](../sources/x/xct-flaw-phantom-photolithography_kim_2025.md) — X-ray computed tomography flaw phantom development: stepper photolithography and deep reactive ion etching — fabrication and reference measurements
- [Koshti et al. 2021](../sources/p/pod-ls-pod-nasa-special-nde_koshti_2021.md) — Guidebook for Limited Sample Probability of Detection (LS-POD) Demonstration for Signal-Response Nondestructive Evaluation (NDE) Methods
- [Le Gratiet et al. 2016](../sources/m/model-assisted-pod-metamodel-methodology_le-gratiet_2016.md) — Model Assisted Probability of Detection curves: new statistical tools and progressive methodology
- [Massey et al. 2025](../sources/d/defect-damage-am-ti5553-xct-traditional_massey_2025.md) — Defect and damage characterization of additively manufactured titanium alloy Ti-5553 using traditional computed tomography volume segmentation and machine learning …
- [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md) — A dataset of void characteristics in multidirectional carbon fiber/epoxy composite laminates, obtained using X-ray micro-computed tomography
- [Meng & Xiao 2024](../sources/a/am-microdefect-ct-sensitivity-test-block_meng_2024.md) — 一种金属增材结构中微缺陷的工业CT检测灵敏度验证方法 [A sensitivity verification method of industrial CT detection for micro-defects in metal additive manufacturing structures]
- [Moon et al. 2021](../sources/p/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.md) — Impact of Surface and Pore Characteristics on Fatigue Life of Laser Powder Bed Fusion Ti-6Al-4V Alloy Described by Neural Network Models
- [NASA 2021b](../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md) — NASA-STD-6030 Additive Manufacturing Requirements for Spaceflight Systems
- [NASA 2023](../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md) — NASA-STD-5009C Nondestructive Evaluation Requirements for Fracture Critical Metallic Components
- [NASA Engineering and Safety Center 2022](../sources/p/pod-nasa-nde-standard-study_nesc_2022.md) — Guidance on the design and analysis of a NASA Standard NDE probability of detection study (NESC-TI-21-01657)
- [Sietins et al. 2022](../sources/m/material-evaluation-xct-book-chapter_sietins_2022.md) — Material Evaluation Using X-ray Computed Tomography (book chapter manuscript; DEVCOM Army Research Laboratory and NASA Goddard)
- [Slotwinski et al. 2014](../sources/p/porosity-measurements-am-process-control_slotwinski_2014.md) — Porosity Measurements and Analysis for Metal Additive Manufacturing Process Control
- [Waller et al. 2014](../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md) — Nondestructive Evaluation of Additive Manufacturing: State-of-the-Discipline Report
- [Yosifov et al. 2023](../sources/d/defect-detectability-pod-traditional-dl_yosifov_2023.md) — Defect detectability analysis via probability of defect detection between traditional and deep learning methods in numerical simulations

## Built from

- [areas/T06/digest.md](../../areas/T06/digest.md) — topic 1; gaps; cross-references
- [overviews/T12.md](../../overviews/T12.md) — § 2.5 row O; § 3.3 step 12; § 4.1 row O; § 5.3 row on CT POD; § 5.4
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T06; § 5.1 block T06
- [areas/T10/digest.md](../../areas/T10/digest.md) — "Defects, porosity, fibres (O)" (no POD tool)

<!-- referenced-by:start -->
## Referenced by

- [Data quality and limits (stage P)](P-data-quality.md)
- [Defect criticality and acceptance](defect-criticality-and-acceptance.md)
- [Defect criticality and fitness for purpose](../topics/defects-by-material-and-process/defect-criticality-and-fitness-for-purpose.md)
- [Defect detection and segmentation](defect-detection-and-segmentation.md)
- [Defect type coverage](../threads/defect-type-coverage.md)
- [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md)
- [Defects by material and process](../topics/defects-by-material-and-process/README.md)
- [Defects, voids and fill (stage O)](O-defects-voids-fill.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: H](../glossary/h.md)
- [Glossary: I](../glossary/i.md)
- [Glossary: L](../glossary/l.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md)
- [Processing stages](README.md)
- [Scatter physics](../topics/xray-physics-and-material-limits/scatter-physics.md)
- [Two-dimensional and volumetric acceptance](../topics/defects-by-material-and-process/two-dimensional-and-volumetric-acceptance.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
