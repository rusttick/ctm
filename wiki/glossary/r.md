[Home](../README.md) › [Glossary](README.md) › R

# Glossary: R

### Radiography in reversal orientation

*Also: RRT; radiography in reversal orientation technique; reversal radiographs*

A scale calibration that images a calibrated hole grid in two radiographs 180° apart; averaging the two magnifications removes the unknown offset of the grid from the axis. [Neuschaefer-Rube et al. 2022](../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md)

Main article: [Scale correction (stage G)](../stages/G-scale-correction.md)

### Random forest

*Also: random forests; random-forest classifier; random-forest*

A classifier that combines the votes of many decision trees, each trained on a random part of the data and features. (general definition)
Trained on markers drawn in the same CT volume, it found small pores with the fewest false positives in one comparison. [Massey et al. 2025](../sources/d/defect-damage-am-ti5553-xct-traditional_massey_2025.md)

Main article: [Defect detection and segmentation](../stages/defect-detection-and-segmentation.md)

### Random seed

*Also: random seeds; seed value; random-number seed*

The starting value of a pseudo-random number generator; fixing and recording it makes a program that uses randomness repeatable. [Benureau & Rougier 2018](../sources/r/rerun-repeat-reproduce-reuse-replicate_benureau_2018.md)
Not the hand-labelled [seeds](s.md#seed) of a segmentation.

Main article: [Repeatability, reproducibility and replicability](../topics/reproducibility-and-archival/reproducibility-terminology.md)

### Random walker

*Also: random walker segmentation; random walks*

A seeded segmentation that gives each pixel or voxel a probability for each class, computed on a graph whose edge weights follow the image.
One variant derives the weights from a noise model. [Drees et al. 2022](../sources/n/noise-model-aware-random-walker-segmentation_drees_2022.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Random-effects model

*Also: random-effects models; random effects; laboratory effect; laboratory effects; DerSimonian–Laird; DerSimonian-Laird*

A statistical model in which each laboratory's result carries its own random bias around a common value, so that results that disagree can still be combined. [Possolo et al. 2021](../sources/d/decision-tree-key-comparisons_possolo_2021.md) [Chunovkina et al. 2013](../sources/i/inconsistent-key-comparison-data_chunovkina_2013.md)

Main article: [Comparing and combining measurement results](../topics/uncertainty-and-conformity/comparing-and-combining-results.md)

### RANSAC

*Also: random sample consensus*

A procedure for fitting a model to data that contain outliers. It is named among global registration routes, and one CAD-to-CT method uses it to discard wrong ellipse centres. [Huang et al. 2021](../sources/p/point-cloud-registration-survey_huang_2021.md) [Ogonowski et al. 2026](../sources/c/cad-to-ct-registration-cylinders-ellipse-axis_ogonowski_2026.md)
The research holds no description of how it works.

Main article: [Point-set registration: ICP and global methods](../stages/point-set-registration.md)

### Raster drawing

*Also: raster drawings; scanned drawing; scanned drawings; スキャン図面*

A drawing stored as an image, from digital tools or from scans and photographs of paper; its text must be recognised before use. [Villena Toro et al. 2023](../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md) [Maupou et al. 2024](../sources/r/raster-drawing-digitisation-legacy-parts_maupou_2024.md)

Main article: [Engineering drawings as an input](../topics/cad-and-pmi-inputs/engineering-drawings-as-input.md)

### Raw data

*Also: raw projections; original image; original image data; 原始图像数据*

A term with more than one meaning in the record:
- in this wiki's data levels, projections at each angle with dark and flat fields and the scan parameters ([D0 (raw projections)](../data-levels/D0-raw-projections.md));
- in one radiography practice paper, the first image after offset, gain and bad-pixel correction, which this wiki calls corrected projections ([D1 (corrected projections)](../data-levels/D1-corrected-projections.md)) [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md);
- in DICOM, stored pixel values as against values after rescaling [Song 2026](../sources/h/heritage-ct-dicom-pipeline_song_2026.md).
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

Main article: [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md)

### RAW volume

*Also: RAW file; RAW files; raw volume; brick of bytes; RAW plus header*

A file of voxel values only, with no description; type, dimensions, byte order and preamble length must come from elsewhere. (general definition)
ImageJ's raw import asks for exactly these. [Ferreira & Rasband 2012](../sources/i/imagej-user-guide_ferreira_2012.md)

Main article: [RAW volumes and volume headers](../topics/ct-data-formats/raw-and-volume-headers.md)

### Rayleigh scattering

*Also: coherent scattering; coherent scatter; elastic scattering; kohärente Streuung*

Scattering in which the photon changes direction without losing energy. [Cullen et al. 1997](../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md)
At the small angles of one micro-CT set-up at 200 kV it contributed more scatter than Compton scattering. [Chyba 2009](../sources/m/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.md)

Main article: [X-ray attenuation and interaction data](../topics/xray-physics-and-material-limits/xray-attenuation-and-interactions.md)

### Reconstructed volume

*Also: reconstructed volumes; CT volume; CT volumes; volume data*

The 3D grid of grey values that reconstruction computes from the projections of a CT scan; each voxel holds one value. (general definition)
In the data levels of this wiki, the volume as the system's reconstruction left it is [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), and a filtered or otherwise processed one is [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md).

Main article: [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)

### Records management

*Also: records-management system; records management system; Sigad; ISO 15489*

Controlling how records are created, captured, described, kept and disposed of, so that they remain authoritative evidence over time. [ISO 15489-1:2016](../sources/i/iso-15489-1-records-management_iso_2016.md)

Main article: [Archiving quality and measurement records](../topics/reproducibility-and-archival/quality-and-measurement-record-archiving.md)

### Rectangular distribution

*Also: rectangular distributions; uniform distribution; uniform distributions*

A distribution in which every value between two limits is equally likely. (general definition)
The GUM uses it for Type B evaluations; a ±1/2 pixel rectangular uncertainty gives about 0.29 pixel. [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md) [GUM-5](../sources/g/gum-part5-examples_jcgm_2026.md)

Main article: [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md)

### Reference defect

*Also: reference defects; artificial defect; artificial defects; flaw phantom; flaw phantoms; calibrated defect; seeded flaw*

A defect of known, calibrated size built into a test object, used to check how well CT finds and sizes real defects.
Examples are milled calottes closed inside an aluminium body and etched holes sealed in silicon. [Hermanek & Carmignato 2016](../sources/p/porosity-reference-object-xct_hermanek_2016.md) [Kim et al. 2025b](../sources/x/xct-flaw-phantom-photolithography_kim_2025.md)

Main article: [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md)

### Reference object

*Also: reference objects; reference standard; reference standards; reference artefact; reference artefacts; calibration artefact; calibration artefacts; test artefact; test artefacts; test body; calibration body; Prüfkörper; Kalibrierkörper; 基準器; referentni predmet; objeto de referencia*

An object with calibrated dimensions or known properties that is scanned to test, calibrate or correct a CT system. (general definition)
One thesis groups CT reference objects by purpose: verification and scale, specific properties, geometry calibration and uncertainty evaluation. [Heřmánek 2017](../sources/r/reference-standards-traceable-xct_hermanek_2017.md)

Main article: [Families of reference objects](../topics/reference-objects/reference-object-families.md)

### Reference point system

*Also: RPS; RPS alignment; Referenzpunktsystem; 3-2-1 alignment*

Aligning a measured part through a defined set of reference points or small reference areas on it, as in "3-2-1" alignment. (general definition)
The research found no source on it for CT data.

Main article: [Datum and best-fit alignment](../stages/datum-and-best-fit-alignment.md)

### Reference radiograph

*Also: reference radiographs; graded reference radiograph; graded reference radiographs; digital reference image; digital reference images*

A radiograph of a real defect at a known severity, against which production radiographs are compared. (general definition)
ASTM publishes families of them for castings by alloy and wall thickness; the research holds their designations and titles only. [ASTM casting reference radiographs](../sources/a/astm-casting-reference-radiograph-family_astm_2020.md)

Main article: [Casting defects](../topics/defects-by-material-and-process/casting-defects.md)

### Reference software

*Also: reference algorithm; reference algorithms; reference implementation*

Fitting software built and checked by a national metrology institute so that other software can be compared with it. [Shakarji 1998](../sources/l/ls-fitting-nist-ats_shakarji_1998.md) [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md)

Main article: [Reference data and testing of fitting software](../stages/fitting-software-reference-data.md)

### Reference sphere

*Also: reference spheres; calibrated sphere; calibrated spheres; ruby sphere; ruby spheres; ceramic sphere; ceramic spheres; 標準球; 基準球*

A precision sphere, often of ruby, alumina, silicon nitride or zirconia, whose diameter, form or centre position is calibrated. (general definition)
National institutes calibrate sphere diameters by interferometers, length machines or micro-CMMs. [Kondo 2022](../sources/s/sphere-diameter-calibration-micro-cmm_kondo_2022.md)

Main article: [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../topics/reference-objects/sphere-based-length-standards.md)

### Reference volume

*Also: reference volumes; Bezugsvolumen; reference area; reference areas*

The region of a part, set on the drawing, in which porosity is evaluated; in 2D evaluation it is a reference area of a section.
BDG P 203 states that porosity values depend on its size and place. [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md)

Main article: [Pore and void measures](../stages/pore-and-void-measures.md)

### refType

*Also: refTypes; refType attribute; refType namespace*

An attribute that tags an element of a digital calibration certificate with a term from a shared vocabulary, such as length_centralLength, so that software knows what the value is. [DKD-E 4-3](../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md)

Main article: [Good-practice certificates and the refType vocabulary](../topics/digital-quality-infrastructure/good-practice-certificates-and-reftypes.md)

### Region indicator

*Also: region indicators; bounded surface region indicator; volume region indicator*

In ASME Y14.46, a symbol that bounds a surface or volume region of an additive part so that a tolerance can apply to it. [ASME Y14.46-2022](../sources/a/asme-y14-46_asme_2022.md)

Main article: [Product definition for additive manufacturing](../topics/cad-and-pmi-inputs/additive-manufacturing-product-definition.md)

### Region-of-interest CT

*Also: ROI CT; region of interest; region-of-interest; ROI; local tomography*

Scanning only part of an object at higher magnification, so that the object extends beyond the field of view and the data are cut off at the sides. [Baranowski et al. 2020](../sources/l/local-fibre-orientation-roi-ct_baranowski_2020.md)

Main article: [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)

### Registration

*Also: alignment; align; aligning; aligned; Ausrichtung; Registrierung; scan-to-CAD registration; scan-to-scan registration*

Finding the transformation that brings two data sets of the same object, or a data set and its CAD model, into one coordinate system. (general definition)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Registration level

*Also: registration levels; acceptance level; acceptance levels*

In NDT, the indication size above which an indication is recorded; the acceptance level is the size above which it leads to rejection. (general definition)
The space NDT report lists the indications above each level. [ECSS-Q-ST-70-15C](../sources/e/ecss-q-st-70-15c-non-destructive-testing_ecss_2021.md)

Main article: [CT and NDT report clauses](../topics/report-formats/ct-and-ndt-report-clauses.md)

### Regularisation

*Also: regularization; regulariser; regularizer; regularisation term*

A term added to the reconstruction cost that favours plausible volumes, such as smooth or piecewise constant ones; its weight must be set by hand or automatically.
[Pramanik et al. 2025](../sources/l/learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025.md) [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Relative transmission

*Also: I/I0; transmission threshold; relative intensity*

The fraction of the X-ray intensity that passes through the part, I/I0. (general definition)
One study used it to predict CT quality in metal–polymer assemblies; near 0.16, deviations grew markedly. [Gallardo et al. 2025](../sources/m/metal-polymer-assembly-xct-intensity_gallardo_2025.md)

Main article: [Data quality and limits (stage P)](../stages/P-data-quality.md)

### Reliably detectable flaw size

*Also: a90/95; a90; a90/95 flaw size; 90/95 POD; s90*

The flaw size found with 90 % probability (a90), or with 90 % probability at 95 % confidence (a90/95).
NASA-STD-5009C defines it after MIL-HDBK-1823A. [NASA-STD-5009C](../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md) [Le Gratiet et al. 2016](../sources/m/model-assisted-pod-metamodel-methodology_le-gratiet_2016.md)

Main article: [Probability of detection](../stages/probability-of-detection.md)

### Repeatability

*Also: repeatability conditions*

The closeness of results when the same measurement is repeated with the same procedure, operator and system over a short time. (general definition)
CT uncertainty budgets carry it as a term of its own. [Jiménez et al. 2017](../sources/e/experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017.md)

Main article: [Repeatability, reproducibility and replicability](../topics/reproducibility-and-archival/reproducibility-terminology.md)

### Replicability

*Also: replicable*

A term whose meaning depends on the convention:
- in the Claerbout convention, obtaining similar results with new software written from the published description; in the ACM convention, which follows metrology, a different team obtaining the result with the same setup or the authors' artefacts [Plesser 2018](../sources/r/reproducibility-replicability-terminology_plesser_2018.md);
- in a five-step scheme for research code, the published description alone suffices to write new code that gets the same result [Benureau & Rougier 2018](../sources/r/rerun-repeat-reproduce-reuse-replicate_benureau_2018.md).

Main article: [Repeatability, reproducibility and replicability](../topics/reproducibility-and-archival/reproducibility-terminology.md)

### Representation information

*Also: Representation Information; Repräsentationsinformation*

In the OAIS model, the information needed to interpret a data object's bits as meaningful content: its structure and semantics, possibly with rendering software. [OAIS (CCSDS 650.0-M-3)](../sources/o/oais-reference-model_ccsds_2024.md)

Main article: [The OAIS reference model](../topics/reproducibility-and-archival/oais-reference-model.md)

### Reproducibility

*Also: reproducibility conditions*

A term with several senses in the record:
- in the VIM and ISO 5725 sense, the precision of results under changed, stated conditions such as other laboratories, operators or instruments [Plant & Hanisch 2018](../sources/r/reproducibility-metrology-perspective_plant_2018.md) [ISO 5725 series](../sources/i/iso-5725-accuracy-trueness-precision_iso.md). Main article: [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md)
- in computing, obtaining the same result again from the same data and code, up to [bitwise reproducibility](b.md#bitwise-reproducibility): see [Accepting a re-run](../topics/reproducibility-and-archival/accepting-a-re-run.md).
- in computing conventions that differ among themselves: re-running the same code on the same data (Claerbout), or a different team with a different setup and independent artefacts (ACM, after metrology) [Plesser 2018](../sources/r/reproducibility-replicability-terminology_plesser_2018.md); in a five-step scheme, another person obtaining the published result from the original code [Benureau & Rougier 2018](../sources/r/rerun-repeat-reproduce-reuse-replicate_benureau_2018.md). Main article: [Repeatability, reproducibility and replicability](../topics/reproducibility-and-archival/reproducibility-terminology.md)
- in CT interlaboratory comparisons, the reproducibility standard deviation s_R between laboratories, computed by ISO 5725 and used in scoring: see [CT interlaboratory comparisons](../topics/ct-standards-and-verification/ct-interlaboratory-comparisons.md).
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

Main article: [Repeatability, reproducibility and replicability](../topics/reproducibility-and-archival/reproducibility-terminology.md)

### Reproducible build

*Also: reproducible builds; R-B; deterministic build; SOURCE_DATE_EPOCH; timestamp clamping; 可重现构建; 确定性构建*

A build that yields bit-for-bit identical artefacts whenever the same source version and build dependencies are used, whatever the build environment, so that independent builders can compare checksums. [Lamb & Zacchiroli 2022](../sources/r/reproducible-builds-supply-chains_lamb_2022.md)
The SOURCE_DATE_EPOCH variable fixes the dates embedded during a build. [SOURCE_DATE_EPOCH specification](../sources/s/source-date-epoch-spec_reproduciblebuilds_2017.md)

Main article: [Reproducible builds](../topics/reproducibility-and-archival/reproducible-builds.md)

### Reproducible summation

*Also: superaccumulator; long accumulator; Kulisch accumulator; pre-rounding; Ozaki scheme; error-free transformation; reproducible BLAS*

Ways of summing floating-point numbers so that the result does not depend on order: an exact long accumulator with one final rounding, pre-rounding into fixed bins, or splitting operands so that their products are exact. [Collange et al. 2015](../sources/n/numerical-reproducibility-parallel-reduction_collange_2015.md) [Ahrens et al. 2016](../sources/r/reproducible-summation-blas_ahrens_2016.md) [Mukunoki et al. 2021](../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md)

Main article: [Floating-point results across platforms](../topics/reproducibility-and-archival/floating-point-reproducibility.md)

### Reprojection error

*Also: reprojection errors; reprojection error minimisation*

The difference between where a feature appears in a projection and where the assumed geometry predicts it. One geometry calibration minimises it for the sphere centres of a calibrated object. [Ferrucci et al. 2018b](../sources/g/geometry-calibration-reprojection-simulated_ferrucci_2018.md)

Main article: [Scale correction (stage G)](../stages/G-scale-correction.md)

### Reprojection-based beam-hardening correction

*Also: Joseph-Spital method; Joseph-Spital framework; JS method; segmentation-based beam-hardening correction; segmentation-based multi-material linearisation; reprojection correction*

A beam-hardening correction that segments a first reconstruction into materials, simulates polychromatic and monochromatic projections through them, and uses the difference to correct the data.
[Van Gompel et al. 2011](../sources/i/iterative-beam-hardening-correction-ct_vangompel_2011.md) [Cao et al. 2019](../sources/m/multi-material-beam-hardening-segmentation_cao_2019.md) [Zhao et al. 2018](../sources/m/multi-material-beam-hardening-correction-ct_zhao_2018.md)

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)

### Request for deviation

*Also: RFD; RFDs; requests for deviation; request for waiver; requests for waiver; RFW; RFWs*

A formal request to accept an item or a plan that departs from a requirement. (general definition)
Space verification documents and AM production reports refer to such requests. [ECSS-E-ST-10-02C](../sources/e/ecss-e-st-10-02c-rev1-verification_ecss_2018.md) [ECSS-Q-ST-70-80C](../sources/e/ecss-q-st-70-80c-metallic-pbf-space_ecss_2021.md)

Main article: [Record and document requirements by sector](../topics/report-formats/sector-record-requirements.md)

### Rescale slope and intercept

*Also: rescale slope; rescale intercept; Rescale Slope/Intercept; rescale type; value scaling; scl_slope; scl_inter; BSCALE; BZERO*

A linear mapping, output = slope × stored value + intercept, that a header gives to turn stored integers into meaningful values. (general definition)
DICOM, NIfTI and FITS each carry one. [DICOM PS3](../sources/d/dicom-ps3_nema_2026.md) [Cox 2004](../sources/n/nifti-1-data-format_cox_2004.md) [FITS 4.0](../sources/f/fits-standard-4-0_iau_2018.md)

Main article: [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md)

### Research object

*Also: research objects; RO-Crate; RO-Crates; Process Run Crate; Workflow Run Crate; Provenance Run Crate*

A package of the artefacts behind a research result (data, software, workflows) with machine-readable metadata on identifiers, provenance and relations.
RO-Crate realises it with one JSON-LD file; profiles of it record tool and workflow runs. [Soiland-Reyes et al. 2022](../sources/r/ro-crate-research-artefacts_soilandreyes_2022.md) [Leo et al. 2024](../sources/w/workflow-run-provenance-ro-crate_leo_2024.md)

Main article: [Workflow provenance and research objects](../topics/reproducibility-and-archival/workflow-provenance-and-research-objects.md)

### Resolution

A term with several senses in the record:
- the grid spacing of the data, as [voxel size](v.md#voxel-size) or pixel spacing: see [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md);
- the finest detail an image can still show apart, as [spatial resolution](s.md#spatial-resolution) measured with the [modulation transfer function](m.md#modulation-transfer-function), line pairs or hourglass objects, or as [structural resolution](s.md#structural-resolution) in dimensional terms: see [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md);
- the smallest density difference an image can show, as [density resolution](d.md#density-resolution): see [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md);
- the resolution of a measuring instrument's readings, in GPS and measurement-system-analysis terms: see [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md);
- in detector sources, the [bit depth](b.md#bit-depth) of the analogue-to-digital converter: see [X-ray detector physics](../topics/xray-physics-and-material-limits/xray-detector-physics.md);
- in machine-readable certificates, the number of digits a value keeps; one D-SI use stored 1.00 as 1: see [The digital SI: values, units and uncertainty for machines](../topics/digital-quality-infrastructure/digital-si-and-units.md).
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

Main article: [CT vocabulary standards](../topics/ct-standards-and-verification/ct-vocabulary-standards.md)

### Resource Description Framework

*Also: RDF; Turtle; TTL; linked data*

A W3C model that writes data as linked statements whose terms are web addresses, used for knowledge graphs and ontologies. (general definition)
The SI Reference Point publishes the SI as linked graphs in Turtle. [SI Reference Point (BIPM)](../sources/s/si-reference-point_bipm_2026.md)

Main article: [Ontologies and semantic approaches for certificates](../topics/digital-quality-infrastructure/ontologies-for-certificates.md)

### Response surface methodology

*Also: RSM; response surface; response surfaces*

Fitting a simple model, often quadratic, of a response to designed trial settings, then reading the best setting from the model. (general definition)
One CT study fitted contrast-to-noise ratio over four scan settings this way. [Casaccia et al. 2024](../sources/c/ct-parameter-optimization-cnr-cfrp_casaccia_2024.md)

Main article: [Scan planning (stage A)](../stages/A-scan-planning.md)

### Retention period

*Also: retention periods; record retention; Aufbewahrung*

How long a record must be kept. (general definition)
The oil-and-gas quality standard raised it from 5 years to 10, per secondary sources. [API Spec Q1](../sources/a/api-spec-q1-oil-gas-qms_api_2023.md)

Main article: [Electronic records, signatures and data integrity](../topics/report-formats/electronic-records-and-data-integrity.md)

### Reverification test

*Also: reverification tests; reverification; Bestätigungsprüfung; 定期検査*

A repeat of the acceptance test that the user makes periodically to check that the system still meets its stated limits. [JIS B 7440-11:2024](../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md)

Main article: [Acceptance and reverification test documents for CT](../topics/ct-standards-and-verification/ct-acceptance-test-documents.md)

### Reversal method

*Also: reversal calibration; reversal; Umschlagverfahren*

Measuring an artefact in two orientations, for example 0° and 180°, so that errors of the instrument cancel. The DTU CT ball plate was calibrated this way on a tactile CMM. [Müller et al. 2012](../sources/c/ct-ball-plate-reference-object_muller_2012.md)

Main article: [How reference objects are calibrated](../topics/reference-objects/calibrating-reference-objects.md)

### Richardson-Lucy deconvolution

*Also: Richardson-Lucy; Lucy-Richardson; RL; damped Richardson-Lucy*

An iterative deconvolution with a known point spread function; it has been applied to projections and to whole volumes.
A damped variant takes a damping threshold and a noise array from a homogeneous region. [Zhang et al. 2014](../sources/p/psf-modeling-image-restoration-cone-beam-ct_zhang_2014.md) [Song et al. 2022](../sources/v/volume-deconvolution-measured-psf-ct-calcification_song_2022.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Rigid transformation

*Also: rigid transform; rigid transforms; rigid motion; rigid registration; pose; poses; SE(3)*

A movement made only of a rotation and a translation, so all distances and angles are kept; SE(3) is the mathematical name for the set of all such movements in 3D. (general definition)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Ring artefact

*Also: ring artefacts; ring artifact; ring artifacts; stripe artefact; stripe artefacts; Ringartefakt; artefact en anneaux*

Rings centred on the rotation axis in reconstructed slices, caused by detector pixels whose response is not fully corrected; in the sinogram they are straight stripes.
[Vågberg et al. 2017](../sources/r/ring-artifact-removal-scintillator-variations_vagberg_2017.md) [Wedekind et al. 2023](../sources/r/ring-artifact-correction-feature-sensitive_wedekind_2022.md)

Main article: [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md)

### Ringing

*Also: ringing artefact*

Oscillations of grey values next to sharp edges, which sharpening or deconvolution can produce. (general definition)
One volume deconvolution source names it as a risk for edges and small objects. [Song et al. 2022](../sources/v/volume-deconvolution-measured-psf-ct-calcification_song_2022.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Robotic CT

*Also: robot CT; robot-based CT; twin-robot CT; robotic computed tomography*

CT in which robots hold the source and detector, or the part, so that large parts can be scanned along free paths. (general definition)
One planning method finds collision-free, reachable poses from the CAD model. [Schnitzer et al. 2026](../sources/t/twin-robot-ct-maximum-reachability_schnitzer_2026.md)

Main article: [Scan planning (stage A)](../stages/A-scan-planning.md)

### Robust estimator

*Also: robust estimation; M-estimator; M-estimation; robust objective; Geman-McClure*

A fitting cost that grows slowly for large residuals, so that outliers pull the result less than in least squares. (general definition)
One global method uses a scaled Geman-McClure penalty, another a multi-sensor registration with M-estimation. [Zhou et al. 2016](../sources/f/fast-global-registration_zhou_2016.md) [Ding et al. 2020](../sources/g/gp-multisensor-fusion-complex-surfaces_ding_2020.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Robust Gaussian regression filter

*Also: robust Gaussian filter; robust Gaussian regression; ISO 16610-31*

A profile filter that fits a local second-degree polynomial with Gaussian weights and iterates so that spikes get zero weight. [ISO/TS 16610-31:2010](../sources/i/iso-ts-16610-31-robust-gaussian-regression-filter_iso_2010.md)

Main article: [ISO 16610 profile and surface filters](../stages/iso-16610-filters.md)

### Rotationally asymmetric gauge

*Also: rotationally asymmetric gauges; 回転非対称ゲージ*

A gauge whose penetration length changes with projection angle, proposed for testing material influence through the form errors of small features. [Matsuzaki et al. 2017](../sources/b/bidirectional-measurement-material-xct_matsuzaki_2017.md)

Main article: [Artefacts for material influence and multi-material parts](../topics/reference-objects/material-influence-artefacts.md)

### Roughness

*Also: roughness profile; surface roughness; waviness; Ra; Rq; Rku*

The fine, short-wavelength part of a surface's texture; waviness is the longer-wavelength part, and form the overall shape. (general definition)
Filters split a measured profile into these parts before parameters such as Ra are computed. [Pang et al. 2025](../sources/s/ssa-roughness-profile-separation_pang_2025.md)

Main article: [ISO 16610 profile and surface filters](../stages/iso-16610-filters.md)

### Roundness

*Also: circularity; 真円度; roundness error*

How far a circular section departs from a perfect circle: the gap between two concentric circles that hold all its points. (general definition)
Its uncertainty falls as the number of measured points grows. [Kusojin et al. 1984](../sources/r/roundness-uncertainty-number-of-points_kusojin_1984.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Runout

*Also: run-out; total run-out; circular run-out*

A tolerance on the variation of a surface as the part turns about a datum axis. (general definition)
ISO 1101 defines it; the research found no algorithm source for evaluating it. [ISO 1101:2017](../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md)

Main article: [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md)
