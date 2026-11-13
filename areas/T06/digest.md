# T06 — Defects, voids, fill, fibres; probability of detection; volumetric acceptance measures — digest

pass-state: track complete 2026-11-12 (t06-agent)
progress: pass finished with 27 entries in sources.md, 0 supplanted, 4 exclusion lines (excluded.md), about 35 blocked or metadata-only leads in log.md.
OpenAlex was at its daily budget (HTTP 429) for the whole pass; discovery ran through WebSearch, Crossref, arXiv, PMC article pages, NASA NTRS, OSTI, NIST, a trade-association site and one Italian repository.

## L3 area overview

Scope: stage O (defects, voids, porosity, fibres) at D2-D3, probability of detection (POD) and detectability limits (stage P, shared with T01),
and the two absorbed Phase 0 proposals P0-13 (how CT-measured defect parameters feed fatigue / fracture assessments) and P0-14 (volumetric versus 2D acceptance).
Keys are entries in `sources.md` of this folder unless marked P0-xx / T0x. Data levels are given per entry.

Central observations (descriptive):
- Defect detection and measurement is nearly always described at D2-D3 (a reconstructed volume with a calibrated voxel size).
  The only methods that reach below D2 are the ORNL pipeline (deep-learning reconstruction from sparse projections, D0-D1, with CAD registration) and the sim-to-real work on projections (D1).
- Acceptance and specification language is the layer that is still mostly 2D. The one free CT-specific acceptance document found is BDG P 203 (Al/Mg/Zn castings), with BDG P 202 as its free 2D counterpart;
  both are newly readable (P0-10 had recorded them as not freely available).
- POD for CT is documented by two NIST papers (signal-response, defect volume as signal, reference-size uncertainty in the regression, bootstrap) and by general MAPOD and NASA statistics guides that are not CT-specific.
  Most CT-specific POD work found (simulation-based POD, Baumgaertner 2023, Fischer-type merged experiment/simulation, Fuchs, Springer digital-twin POD) sits behind walls (log).
- Criticality sources found are fatigue-oriented (pore descriptors, extreme-value maximum defect size, probabilistic weakest-link models); fracture-mechanics standards (BS 7910, API 579) were not found in any open form.
- Fibre topics split into texture-based orientation (structure tensor, Hessian) and individual-fibre tracking (length, orientation); resolution requirements stated per method range from about 2-3 voxels per fibre diameter to 5 or more.
- Resin fill, potting, impregnation and foam defects: no usable source found in this pass (see gaps).

## Topics and coverage (L2)

1. POD and detectability for CT (O, P; any data level for the statistics, D2-D3 for the CT-specific parts)
   - CT-specific: signal-response POD with defect volume as a-hat and a, optically measured reference volumes with uncertainty, bootstrap bands, 8-voxel decision threshold [xct-pod-am-defects-signal-response_kim_2019];
     acquisition-parameter ranking by noise (fractional factorial + LASSO) and POD curves with the threshold-versus-critical-size argument [xct-acquisition-parameters-image-quality-pod_kim_2019].
   - Cross-references held in other areas: hit/miss POD with simulated CT and learned segmenters (T01 defect-detectability-pod-traditional-dl_yosifov_2023);
     scatter-dependent SPR maps and POD (P0-08 xray-scatter-defect-detection-pod_andriiashen_2024); CNR and detail-detectability definitions (P0-08, P0-07 ewert_2023, astm-e3505 designation only);
     POD review in Polish (P0-06 ndt-uncertainty-reliability-pod_grzeskowiak_2024); virtual porosity twins and POD (P0-09 traceable-porosity-digital-twins_bircher_2021).
   - Statistics guides (not CT-specific): model-assisted POD with Berens, binomial-Berens, polynomial-chaos and kriging estimators and Sobol' indices on the POD curve [model-assisted-pod-metamodel-methodology_le-gratiet_2016];
     limited-sample signal-response POD at one target size with 10-30 flaws and 40-60 unflawed measurements [pod-ls-pod-nasa-special-nde_koshti_2021];
     design and analysis of a standard NDE POD study (inspector sampling, 40 / 60 flaws for signal-response / hit-miss per MIL-HDBK-1823A, CT as non-destructive flaw characterisation) [pod-nasa-nde-standard-study_nesc_2022].
   - Detectability limits as stated: 2-3 voxels, 8-27 voxels for a 3D feature, and CNR of at least 3 [bdg-p203-ct-porosity-guideline_bdg_2019]; 8 connected voxels in a serial-section comparison [defect-damage-am-ti5553-xct-traditional_massey_2025];
     CT reading zero where Archimedes gave 1-2 % [porosity-measurements-am-process-control_slotwinski_2014]; pores detected only above about 28-42 um at 14 um voxels [pore-surface-characteristics-fatigue-nn-lpbf_moon_2021]; 2-voxel minimum void by software [void-dataset-cfrp-microct_mehdikhani_2019].
2. Defect detection and segmentation methods (O, J; D2-D3)
   - Thresholding families: global iso-50 %, Otsu, Kittler-Illingworth, reference body of known volume for threshold back-calculation, local-contrast thresholds, Bernsen local thresholding as label generator
     [bdg-p203-ct-porosity-guideline_bdg_2019], [volumetric-segmentation-am-defects-3d-unet_wong_2021], [void-content-cfrp-destructive-nondestructive_elkolali_2022]. Global thresholding fails under beam hardening in several sources.
   - Probabilistic segmentation: Gaussian mixture model with expectation-maximisation and a 95 % minimum classification confidence [void-dataset-cfrp-microct_mehdikhani_2019].
   - Ground truth for CT porosity from serial sectioning, comparison of contrast-based, iso, and random-forest segmentation [defect-damage-am-ti5553-xct-traditional_massey_2025]; Archimedes and mass/volume comparison [porosity-measurements-am-process-control_slotwinski_2014];
     acid digestion for composites [void-content-cfrp-destructive-nondestructive_elkolali_2022].
   - Learned segmenters: 3D U-Net variants trained on threshold-generated labels [volumetric-segmentation-am-defects-3d-unet_wong_2021]; foundation-model (SAM) segmentation with clustered prompts and bootstrap Dice intervals [promptable-defect-segmentation-sam-lam-xct_era_2023];
     active-learning 3D segmentation with CAD registration and region-wise void density [xct-porosity-high-throughput-am-ornl_ziabari_2025]; 2D U-Net for solder-ball voids with synthetic voids [void-segmentation-bga-unet-synthetic_neeluru_2019];
     sim-to-real domain adaptation for defect detection [defect-detection-simulated-data-reduce-labeling_kemeter_2024]. T02 / T03 hold the denoising and closed-cell porosity pipeline (closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023).
   - Defect-type classification: nine morphological parameters, overlap ranking, decision tree and neural network (lack of fusion, gas pore, keyhole) [volumetric-defect-classification-feature-based-am_poudel_2022]; pore-type shapes in P0-09 (NIST pore types).
   - Synthetic defects: pore-field generators from CT [deep-learned-generators-porosity-distributions_ogoke_2022]; P0-09 virtual porosity twins, flaw phantoms (hermanek, bonato, kim_2025, meng, tu, cong).
3. Defect measurement quantities and their definitions (O; D2-D3)
   - BDG P 203 quantities: PG, PROI and PV volume porosity; Vp; enclosing-sphere diameter and equivalent diameter; sphericity; compactness; distance to surface; pore gap; permitted pore number; ignored-pore size; porosity key syntax; sphericity and compactness flagged as resolution-dependent [bdg-p203-ct-porosity-guideline_bdg_2019].
   - Other descriptor sets: elongation, roundness, extent, sparseness [volumetric-defect-classification-feature-based-am_poudel_2022]; ellipsoid parameters via inertia tensor, elongation and roundness factors [void-dataset-cfrp-microct_mehdikhani_2019];
     local-thickness pore size and closed porosity [void-content-cfrp-destructive-nondestructive_elkolali_2022]; maximum 3D diameter, equivalent-area diameter, sphericity, elongation [xct-porosity-high-throughput-am-ornl_ziabari_2025].
   - Size and partial-volume effects: sub-voxel dependence is stated mainly as detectability limits above; pore-count dependence on voxel size (about 1400 vs 8100 pores at two resolutions of one sample) [porosity-measurements-am-process-control_slotwinski_2014];
     no source in this pass quantifies the uncertainty of volume or equivalent diameter versus threshold and voxel size for engineering pores (search returned only biomedical and rock studies; not included).
4. Fibres (O; D2-D3)
   - Orientation with ground truth and a sectioning comparison; error classes of single-fibre extraction (separated, wrongly connected, lost); fraction of correctly extracted fibres by voxel size [fibre-orientation-accuracy-xct_salaberger_2015].
   - Individual-fibre tracking at low resolution (Hessian smallest eigenvalue, weighted-barycentre centring, cone direction search, cylindricality check, repeated tracking) [fibre-length-orientation-automated-microct-sfrp_martulli_2025].
   - Fibre-bed segmentation with fully convolutional networks (synchrotron data noted) [fibre-segmentation-unidirectional-beds-fcn_siqueira_2021]; public multimodal reference data with microscopy ground truth [multimodal-ud-gfrp-dataset_emerson_2018].
   - Review of texture-based vs individual-fibre descriptors and of the measurement-chain errors [fibre-architecture-digital-twins-sfrp-review_utu_2026]; carbon-fibre misalignment example in [material-evaluation-xct-book-chapter_sietins_2022].
   - Held in other areas: ROI orientation of large components (T04 local-fibre-orientation-roi-ct_baranowski_2020); dismountable fibre-length reference object (P0-09 fibre-length-measurement-xct-composites_zanini_2019).
5. Porosity and void fraction of composites and other materials (O; D2-D3)
   - Composite void content by acid digestion vs micro-CT and the void dataset with ellipsoid descriptors (entries above); composite void-content standards in P0-10.
   - Metal porosity: HPDC aluminium by metallography, radiography and micro-CT with extreme-value statistics [porosity-hpdc-metallography-radiography-microct_nourian-avval_2020]; AM metal comparisons above.
6. Criticality and fitness-for-purpose from CT-measured defects (P0-13; D2-D3)
   - Fatigue life as a function of pore descriptors and surface proximity with a prediction-uncertainty network [pore-surface-characteristics-fatigue-nn-lpbf_moon_2021];
     weakest-link probabilistic strain-life model fed by CT-derived pore fields (50 um volume-equivalent radius filter) [multiscale-probabilistic-hcf-process-pores_palchoudhary_2024];
     extreme-value statistics of the largest defect from 2D and 3D data with a fracture-surface check [porosity-hpdc-metallography-radiography-microct_nourian-avval_2020];
     casting guideline statements on how pore area, roundness, size and distance to the surface enter static and cyclic strength [bdg-p202-volume-deficits-castings-2d_bdg_2010].
   - Held elsewhere: NASA-STD-5009C (detectable flaw sizes at 90/95 POD) and MSFC-STD-3716 (P0-10); NASA-STD-6030 volume and size limits as examples (P0-10).
   - Not found in open form: BS 7910, API 579 fitness-for-service procedures and CT-specific translation of them; CT image-processing sensitivity of the sqrt-area parameter (Gebhardt 2022, Wiley) and a 2026 Springer segmentation-impact study are metadata leads only.
7. Volumetric versus 2D acceptance (P0-14; D2-D3)
   - BDG P 203 gives the explicit statement that 2D area porosity and volume porosity are not comparable, with a scatter example (0.12-4.66 % area porosity in reference squares against 1.22 % volume porosity) and the rule that porosity values depend on the size and place of the reference volume.
   - BDG P 202 gives the 2D porosity key (area %, equivalent diameter or maximum Feret length, accumulations, edge vs core thirds) that P 203 replaces for CT.
   - Radiography-based classification found unreliable relative to 2D / 3D defect data [porosity-hpdc-metallography-radiography-microct_nourian-avval_2020].
   - Translation methods between 2D and 3D size distributions (stereological unfolding, Reppel 2019 ZAMM; serial sectioning reported to underestimate pore diameter on single planes) are metadata leads only (walled). ISO 10110-18, IEC 61191-6 and ECSS acceptance classes remain unmapped (no open text; P0-10 open questions unchanged).

## Gaps and open questions (documented, not answered)

- POD for CT beyond the two NIST papers: simulated POD of pores by shape and material (Baumgaertner 2023), merged experiment-and-simulation POD (NDT&E Int. 2021), CT digital-twin POD, NASA's POD study for CT in AM (project slides only; NTRS 20240013267 not read) are all behind walls or unpublished.
- Measurement uncertainty of pore volume, equivalent diameter, sphericity and nearest-wall distance as functions of threshold, voxel size and noise for engineering materials: no source found; the P0-09 / T02 sources cover only part of this.
- Crack and planar-defect detectability by CT (opening width, orientation): no open source read; planar-flaw limits are asserted in P0-10 sources only.
- Resin fill, potting, impregnation, underfill and encapsulation void characterisation: nothing found beyond BGA void segmentation and composite voids; a pre/post-fill registration idea appears only in medical dental papers (not included).
- Foams and cellular materials: cell-structure standards (P0-10) only.
- Individual-fibre ground truth for short fibres is built by hand or by other measurements in every source found; synthetic ground truth is named as future work (martulli_2025); a fibre-orientation algorithm comparison (Pinter 2018) is walled.
- No source relates CT-measured porosity keys to leak tightness; BDG P 203 says CT cannot provide tightness information.
- Fracture-mechanics translation (BS 7910, API 579) and ISO 10110-18 grade mapping remain open.

## Saturation estimate

Not saturated. Of the last ten distinct queries or snowball steps, five or six produced a new includable open source (fatigue-from-CT, composite voids, casting porosity, defect classification, fibre review, synthetic pores), well above the 10 % threshold.
Thin axes: simulated and model-assisted POD for CT, fill / potting / impregnation, crack detectability, partial-volume uncertainty, fracture-mechanics standards.
German DGZfP / BDG material was searched once (BDG P 202 / P 203 found; DGZfP papers are on NDT.net, walled). Other languages not searched in this pass (no leads pointed there beyond German).

## Terminology (original-language terms collected)

- English: probability of detection (POD), a90, a90/95, hit/miss, signal response (a-hat vs a), model-assisted POD (MAPOD), limited-sample POD, probability of false calls (POF), decision threshold, ROC, true / false positive rate;
  volume porosity, closed porosity, void content, equivalent diameter, sphericity, compactness, elongation, roundness, sparseness, local thickness, percolation, extreme value statistics (Gumbel, GEV), block maxima, control area, sqrt-area parameter;
  fibre orientation distribution (FOD), fibre length distribution (FLD), orientation tensor, structure tensor, individual-fibre tracking, active learning, domain gap, sim-to-real.
- German (BDG P 202 / P 203): Volumendefizit, Porositätsschlüssel, Bezugsvolumen, frei definierter Teilbereich (ROI), Volumenporosität (global PG, ROI PROI, geometric PV), Einzelporenvolumen, Porendurchmesser, Äquivalenzdurchmesser, Sphärizität, Kompaktheit,
  unberücksichtigte Poren, Abstand benachbarter Poren, Abstand zur Oberfläche, Anzahl zugelassener Poren, Makroporosität / Mikroporosität, native Voxelgröße, Detailerkennbarkeit, Kontrast-Rausch-Verhältnis, Schliff / Schnittprüfung, Flächenporosität.

## Cross-references into other areas

- P0-10: bdg-vdg-p201-p202-p203-casting-porosity_bdg_2010 (now has free texts P 202 English and P 203 German, see log; P 201 not on the association index); iso-astm-tr-52905, nasa-std-5009c, nasa-std-6030, msfc-std-3716.
- P0-09: porosity and flaw reference objects (hermanek, bonato, kim_2025, meng, tu, cong, holgado, bircher); fibre-length-measurement-xct-composites_zanini_2019.
- T01: defect-detectability-pod-traditional-dl_yosifov_2023 (hit/miss POD, simulated); monte-carlo and Bayesian uncertainty entries for the uncertainty of the segmentation stage.
- T02 / T03: closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023 and denoising entries (the NIST local-contrast threshold of Kim et al. 2017 is the label source of wong_2021 and era_2023).
- T04: local-fibre-orientation-roi-ct_baranowski_2020 (ROI orientation); CAD registration of segmented flaws in xct-porosity-high-throughput-am-ornl_ziabari_2025.
- T05: wall-thickness / local-thickness methods (used for pore size in elkolali_2022).
