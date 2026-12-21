[Home](../README.md) › [Glossary](README.md) › I

# Glossary: I

### Identification link

*Also: identification links; IEC 61406; Identification Link*

A globally unique identifier of a physical object that is at the same time a web link to its digital information, attached as a 2D code or NFC tag. [IEC 61406-1](../sources/i/iec-61406-1-identification-link_iec_2022.md)

Main article: [Identifiers for instruments, artefacts and documents](../topics/digital-quality-infrastructure/identifiers-for-instruments-and-documents.md)

### IGES

*Also: Initial Graphics Exchange Specification; IGES 5.3*

The first neutral CAD exchange format (version 1.0 in 1980, last version 5.3 in 1996); its dimensions are drafting graphics, not semantic tolerances. [Nagel et al. 1980](../sources/i/iges-v1_nagel_1980.md) [US Product Data Association / IGES/PDES… 1996](../sources/i/iges-5-3_uspro_1996.md)

Main article: [JT, IGES and 3D PDF](../topics/cad-and-pmi-inputs/lightweight-and-legacy-cad-formats.md)

### Image domain

*Also: image-domain; volume domain; volume-domain; image space*

Processing that acts on the reconstructed images or volume, as opposed to the projections.
One review sorts learned artefact methods by whether they work on projections, on the volume or inside the reconstruction. [Amirian et al. 2024](../sources/a/artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Image file directory

*Also: IFD; IFDs; image file directories*

The table in a TIFF file that lists the tags and data offsets of one image; a multi-page TIFF has one per page. (general definition)
BigTIFF widens its entries from 12 to 20 bytes. [Library of Congress: BigTIFF](../sources/b/bigtiff-format-description_loc_2024.md)

Main article: [TIFF stacks, BigTIFF and OME-TIFF](../topics/ct-data-formats/tiff-stacks.md)

### Image orientation

*Also: direction cosines; image position; space directions; Direction matrix*

The directions of a volume's rows, columns and slices in a physical frame, given as unit vectors or a matrix. (general definition)
DICOM gives them as direction cosines, NRRD as one vector per axis that includes the spacing. [DICOM PS3](../sources/d/dicom-ps3_nema_2026.md) [NRRD definition (Kindlmann)](../sources/n/nrrd-format-definition_kindlmann_2005.md)

Main article: [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md)

### Image quality indicator

*Also: IQI; IQIs; representative quality indicator; RQI; disc IQI; disk IQI*

A test object scanned with or like the part to show what the image can resolve or detect.
A survey separates general, calibrated indicators from representative ones that resemble the part in material and thickness. [Sietins et al. 2022](../sources/m/material-evaluation-xct-book-chapter_sietins_2022.md)

Main article: [Probability of detection](../stages/probability-of-detection.md)

### Imperfection

*Also: imperfections; weld imperfection; weld imperfections; Unregelmäßigkeit; 缺欠; 溶接不完全部*

Any deviation from the intended state of a part or joint, whether acceptable or not.
In the ISO weld classification an unacceptable imperfection is a defect; Chinese adoptions keep 缺欠 for imperfection, apart from 缺陷 for defect. [ISO 6520-1:2007](../sources/i/iso-6520-1-fusion-weld-imperfections_iso_2007.md) [GB/T weld imperfection standards](../sources/g/gbt-weld-imperfection-standards_sac.md)

Main article: [Defect, imperfection, flaw and discontinuity](../topics/defects-by-material-and-process/defect-imperfection-flaw-vocabulary.md)

### Inclusion

*Also: inclusions; foreign body; foreign bodies; high-density inclusion; non-metallic inclusion; non-metallic inclusions; 介在物; 非金属介在物; wtrącenia niemetaliczne*

Foreign material enclosed in a part, such as a ceramic particle in metal. (general definition)
High-density inclusions in electron-beam-melted titanium are among the CT examples in a NASA survey; the research holds no CT method source for inclusions. [Waller et al. 2014](../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md)

Main article: [Defects by material and process](../topics/defects-by-material-and-process/README.md)

### Inclusion proof

*Also: inclusion proofs; membership proof; membership proofs; audit path*

A short proof that a given entry is in a log, checked against the log's signed root hash. [RFC 9162](../sources/m/merkle-log-certificate-transparency-v2_laurie_2021.md)

Main article: [Provenance and integrity of result records](../stages/result-record-provenance-and-integrity.md)

### Incomplete penetration

*Also: lack of penetration; ungenügende Durchschweißung; 溶込不良*

A weld that does not reach through the full depth of the joint. (general definition)
It shares the fourth of the six ISO main groups with lack of fusion. [Meißner 2011](../sources/s/sichtpruefung-schweissverbindungen-bewertung_meissner_2011.md)

Main article: [Welding and brazing imperfections](../topics/defects-by-material-and-process/welding-and-brazing-imperfections.md)

### Independency principle

*Also: independency; principle of independency; Unabhängigkeitsprinzip; 独立の原則; 独立原则; principio de independencia; independence principle*

The ISO GPS default that each requirement holds on its own; in particular a size tolerance, read as a two-point size, does not limit form. [Hirano et al. 2019](../sources/s/size-tolerance-teaching-errors_hirano_2019.md) [ISO 8015:2011](../sources/i/iso-8015-gps-fundamentals_iso_2011.md)
ASME's default is the opposite, Rule #1. [Humienny & Zdrojewski 2023](../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md)

Main article: [Size tolerances and the envelope question](../topics/tolerancing-gdt-gps/size-tolerancing-and-envelope.md)

### Indication

*Also: indications; NDT indication*

What an NDT method shows in its data, before it is known what in the part caused it.
NDT terminology standards separate it from the imperfection in the part and from the defect that is rejected. [EN 1330-2:1998](../sources/e/en-1330-2-ndt-common-terms_cen_1998.md)

Main article: [Defect, imperfection, flaw and discontinuity](../topics/defects-by-material-and-process/defect-imperfection-flaw-vocabulary.md)

### Individual-fibre tracking

*Also: fibre tracking; individual fibre tracking; single-fibre extraction; fibre tracking algorithm*

Finding each fibre in a CT volume and following its centre line, which gives its position, direction and length.
It needs finer voxels than texture-based orientation methods; at 3 µm voxels, 76.9 % of glass fibres were extracted correctly in one study. [Salaberger et al. 2015](../sources/f/fibre-orientation-accuracy-xct_salaberger_2015.md) [Martulli et al. 2025](../sources/f/fibre-length-orientation-automated-microct-sfrp_martulli_2025.md)

Main article: [Fibre orientation and length](../stages/fibre-orientation-and-length.md)

### Influence quantity

*Also: influence quantities; Einflussgröße*

A quantity that is not the measurand but affects the result, such as temperature. (general definition)
German practice guides identify and quantify influence quantities as a step of every budget. [DKD-L 13-1](../sources/p/praxisgerechte-messunsicherheit-dkd-l-13-1_dkd_2012.md)

Main article: [Laboratory uncertainty guides and top-down evaluation](../topics/uncertainty-and-conformity/laboratory-guides-and-top-down-uncertainty.md)

### Information object definition

*Also: IOD; IODs; information object definitions; 信息对象定义*

In DICOM and DICONDE, the definition of one kind of stored object, such as a CT image, as a set of modules and macros of attributes. [DICOM PS3](../sources/d/dicom-ps3_nema_2026.md)

Main article: [DICONDE and DICOM](../topics/ct-data-formats/diconde-and-dicom.md)

### Information value

*Also: информативность; информативность РКТ*

A Russian term for the quality of the results of a CT inspection.
A 2023 review groups its influences into equipment, environment, data processing, object properties and inspection technique. [Krupnina et al. 2023](../sources/x/xct-information-value-metallic-products_krupnina_2023.md)

Main article: [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md)

### Inherent filtration

*Also: inherent filter*

Filtering of the beam by the tube's own target and window, before any added filter. (general definition)
For the radiology TASMIP spectra it equals 1.68 mm aluminium relative to the mammography model; spektr 3.0 gives 1.6 mm aluminium. [Sisniega et al. 2014](../sources/t/tasmip-microfocus-spectra_sisniega_2014.md) [Punnoose et al. 2016](../sources/s/spektr3-tasmics-toolkit_punnoose_2016.md)

Main article: [X-ray tubes and spectrum models](../topics/xray-physics-and-material-limits/xray-tubes-and-spectrum-models.md)

### Inspection and test plan

*Also: ITP; ITPs; inspection and test plans*

A plan that lists the inspections and tests of an item, where in production they occur and who performs or witnesses them. (general definition)
Oil-and-gas procurement specifications require quality plans and inspection and test plans with stated content. [IOGP JIP33](../sources/i/iogp-jip33-quality-requirements-specifications_iogp_2022.md)

Main article: [Record and document requirements by sector](../topics/report-formats/sector-record-requirements.md)

### Inspection body

*Also: inspection bodies; ISO/IEC 17020 body*

An organisation that examines products and decides on their conformity, accredited under ISO/IEC 17020 rather than ISO/IEC 17025. (general definition)
ILAC guidance sets when its measurements must also meet ISO/IEC 17025. [ILAC-G27:07/2019](../sources/m/measurements-inspection-process-ilac-g27_ilac_2019.md)

Main article: [Accreditation of CT laboratories](../topics/ct-standards-and-verification/accreditation-of-ct-laboratories.md)

### Inspection certificate

*Also: inspection certificates*

- An output of an inspection body under the inspection-body standard, beside the inspection report. [ISO/IEC 17020](../sources/i/iso-iec-17020_iso_2012.md)
- A material certificate of type 3.1 or 3.2, with specific-inspection results validated by an inspector independent of production, and for 3.2 also by the purchaser's. [EN 10204:2004](../sources/e/en-10204_cen_2004.md)

Main article: [Records, reports and certificates](../topics/report-formats/inspection-records-reports-and-certificates.md)

### Inspection lot

*Also: inspection lots; 检验批; main control item; main control items; 主控项目; general items; 一般项目*

A batch of work accepted or rejected as a unit on the basis of a sampled inspection. (general definition)
Chinese construction acceptance records each inspection lot in a table of main control items and general items, with sample sizes and results. [Ningbo unified forms 2022](../sources/c/construction-unified-record-forms-ningbo_nbjs_2022.md)

Main article: [Record and document requirements by sector](../topics/report-formats/sector-record-requirements.md)

### Inspection performance map

*Also: inspection performance maps*

A map of how well a CT set-up would reveal defects at each position in a part. One simulation framework maximised it at seeded defect positions to choose pose and distances. [Vidal et al. 2024](../sources/x/xray-simulation-gvxr-ct-setup_vidal_2024.md)

Main article: [Scan planning (stage A)](../stages/A-scan-planning.md)

### Inspection record

*Also: inspection records; inspection and test records; QA records; quality records; 检验记录*

The documented measured data and observations of an inspection, kept as evidence. (general definition)
US nuclear rules require it to identify the inspector, the type of observation, results, acceptability and action on deficiencies. [10 CFR 50 App. B](../sources/c/cfr10-part50-appb-qa-criteria_nrc_2026.md)

Main article: [Records, reports and certificates](../topics/report-formats/inspection-records-reports-and-certificates.md)

### Inspection report

*Also: inspection reports; 检验报告*

A report that states the results of an inspection and judges conformity against requirements. (general definition)
Space rules ask it to link each requirement to the verification control document, with expected finding, conformance or deviation, signature and date. [ECSS-E-ST-10-02C](../sources/e/ecss-e-st-10-02c-rev1-verification_ecss_2018.md)
Reports, records and certificates are told apart differently between sectors and countries: see [certificate](c.md#certificate).

Main article: [Records, reports and certificates](../topics/report-formats/inspection-records-reports-and-certificates.md)

### Inspection traceability

*Also: InspectionTraceability; traceability fields; traceability block*

The block of a QIF results file that records who inspected what, for whom and when: organisations, orders, report number, scope, software, operator, times and plan. [QIF 3.0 schemas](../sources/q/qif3-results-statistics-schema_dmsc_2018.md)
It is traceability of the record, not metrological traceability.

Main article: [QIF results and statistics](../topics/report-formats/qif-results-and-statistics.md)

### Installation, operational and performance qualification

*Also: IQ/OQ/PQ; IQ; OQ; PQ; installation qualification; operational qualification; performance qualification*

The three stages of validating a process: check that the equipment is installed as specified, challenge it at the limits of its settings, then show repeated conforming output at nominal settings. [Guerra 2020](../sources/i/injection-moulding-validation-heart-valve-packaging_guerra_2020.md) [ISO 11607-2:2019](../sources/i/iso-11607-2-packaging-process-validation_iso_2019.md)

Main article: [Process validation and qualification](../topics/first-article-inspection/process-validation-and-qualification.md)

### Instrument uncertainty

*Also: přístrojová nejistota*

In a Czech thesis, an uncertainty for a micro-CT found from ball-bar bias and spread, fitted against pixel size so that it serves any resolution in the calibrated range. [Budiš 2013](../sources/x/xray-microtomography-metrology-comparison_budis_2013.md)

Main article: [Task-specific uncertainty and test-process suitability for CT](../topics/ct-standards-and-verification/ct-task-specific-uncertainty-standards.md)

### Intensity-based registration

*Also: volume-to-volume registration; image registration; grey-value registration*

Registration that compares the grey values of two images directly, built from a similarity metric, a transform model and an optimiser, without extracting surfaces first. [Avants et al. 2014](../sources/i/itk-image-registration-framework_avants_2014.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Inter-bead void

*Also: inter-bead voids; intra-bead void; intra-bead voids; inter-layer void; inter-layer voids*

A void between neighbouring beads or layers of a material-extrusion print; an intra-bead void lies inside a bead or fibre bundle.
Inter-bead voids come from poor flow at a cold interface and low pressure; intra-bead voids from incomplete impregnation. [Ashebir et al. 2024](../sources/m/mex-frtp-multiscale-defects-detection_ashebir_2024.md) [Wickramasinghe et al. 2020](../sources/f/fdm-polymer-composite-defects-review_wickramasinghe_2020.md)

Main article: [Additive manufacturing defects](../topics/defects-by-material-and-process/additive-manufacturing-defects.md)

### Interim check

*Also: interim checks; Zwischenprüfung; 中間点検; 核查*

A short check, between full tests, that a measuring system still performs as before. (general definition)
ISO 15530-3 and the Japanese CT standard both include one. [ISO 15530-3:2011](../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md) [JIS B 7440-11:2024](../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md)
The record uses the term in two ways:
- a verification step for CT and coordinate measuring systems between acceptance or reverification tests (Zwischenprüfung, 中間点検, 核查): see [Calibration and verification workflows (stage R)](../stages/R-calibration-and-verification.md);
- the intermediate checks of the German calibration guideline for coordinate measuring systems (DKD-R 4-5), with intervals set by risk: see [Task-specific uncertainty in coordinate measurement](../topics/uncertainty-and-conformity/task-specific-dimensional-uncertainty.md).
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

Main article: [Calibration and verification workflows (stage R)](../stages/R-calibration-and-verification.md)

### Interlaboratory comparison

*Also: interlaboratory comparisons; ILC; ILCs; round robin; round robins; Ringvergleich; 試験所間比較; 实验室间比对; porównanie międzylaboratoryjne; mezilaboratorní porovnání*

Measuring the same object in several laboratories and comparing the results. (general definition)
The normalised error of ISO/IEC 17043 is one score used for such comparisons. [Frese et al. 2022](../sources/e/eucom-d3-d4-report_euramet_2022.md)

Main article: [CT interlaboratory comparisons](../topics/ct-standards-and-verification/ct-interlaboratory-comparisons.md)

### International vocabulary of metrology

*Also: VIM; VIM3; VIM4; JCGM 200; Vocabulaire international de métrologie; Vocabulario Internacional de Metrología; Vocabulário Internacional de Metrologia*

The reference vocabulary of metrology, published by the Joint Committee for Guides in Metrology; the third edition (JCGM 200:2012) is current and a fourth is in draft. [VIM (JCGM 200)](../sources/v/vim3-vocabulary-metrology_jcgm_2012.md) [VIM4 draft (2023)](../sources/v/vim4-2cd-vocabulary-metrology_jcgm_2023.md)

Main article: [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md)

### Interpolation

*Also: resampling; interpolation kernel; interpolator*

Estimating a value between the points of a grid from the neighbouring grid values, for example with a nearest-neighbour, linear, cubic or B-spline kernel (general definition).

Main article: [Interpolation and sampling (stage H)](../stages/H-interpolation.md)

### Intrinsic identifier

*Also: intrinsic identifiers; extrinsic identifier; extrinsic identifiers; identifier for digital objects; IDO; DIO*

An identifier computed from the object itself, such as a cryptographic hash, which anyone holding a copy can check without a registry. An extrinsic identifier, such as a DOI, is assigned and resolved by a registry. [Di Cosmo et al. 2018](../sources/i/identifiers-software-source-preservation_dicosmo_2018.md)

Main article: [Archiving and identifying source code](../topics/reproducibility-and-archival/software-source-archival.md)

### Invar

*Also: Invar foil*

An iron–nickel alloy with very low thermal expansion. (general definition)
It serves as the base of a sphere forest and as etched foils for hole-grid standards, measured below 1e-6 /K. [Fujimoto et al. 2015](../sources/d/dimensional-xct-development_fujimoto_2015.md) [Neuschaefer-Rube et al. 2022](../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md)

Main article: [Materials and stability of reference objects](../topics/reference-objects/artefact-materials-and-stability.md)

### Investment casting

*Also: investment castings; 熔模铸件*

Casting into a ceramic shell built around a pattern that is melted out. (general definition)
A Chinese standard of 2024 classifies and names its defects; no readable text on them was found. [GB/T 45164-2024](../sources/g/gbt-casting-defect-classification-standards_sac.md)

Main article: [Casting defects](../topics/defects-by-material-and-process/casting-defects.md)

### Invocation principle

*Also: zasada powołania*

The ISO 8015 rule that citing any ISO GPS standard on a drawing invokes the whole GPS system, unless a regional, national or company standard is named. [Humienny 2020](../sources/g/gps-language-second-native-language_humienny_2020.md)

Main article: [The ISO GPS system and its concepts](../topics/tolerancing-gdt-gps/gps-system-and-concepts.md)

### Iso-surface

*Also: isosurface; iso-value; iso-level*

The surface on which the interpolated grey value equals a chosen value, the iso-value; a global threshold defines one.
Marching cubes extracts it as a mesh. [Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### ISO50 threshold

*Also: ISO50; ISO 50 % threshold; 50 % method*

A global threshold set halfway between the grey value of the background and that of the material, taken from the two peaks of the histogram.
[Moroni & Petrò 2016](../sources/t/threshold-performance-verification-ct_moroni_2016.md) Local adaptive methods often start from it. [Kraemer & Lanza 2016](../sources/m/measurement-procedure-dimensional-ct_kraemer_2016.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Iterative closest point

*Also: ICP; point-to-point ICP; ICP variants*

A local registration method that repeats two steps: pair points of one set with nearby points of the other, then find the rigid transformation that best aligns the pairs.
It needs a rough initial alignment. [Rusinkiewicz & Levoy 2001](../sources/i/icp-variants-efficient_rusinkiewicz_2001.md)

Main article: [Point-set registration: ICP and global methods](../stages/point-set-registration.md)

### Iterative local thresholding

*Also: TILT*

A local-threshold segmentation for thin gaps: a mask is grown around a first estimate, a threshold is computed inside it, and both are repeated until stable.
[Deng et al. 2016](../sources/i/iterative-local-thresholding-fracture_deng_2016.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Iterative reconstruction

*Also: iterative reconstructions; iterative methods*

A reconstruction that improves a volume step by step until its simulated projections agree with the measured ones within a tolerance, often with a regularisation term. [Sidky & Pan 2008](../sources/a/asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008.md) [Pramanik et al. 2025](../sources/l/learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)
