[Home](../README.md) › [Glossary](README.md) › D

# Glossary: D

### D-SI

*Also: Digital System of Units; D-SI format; SI format; digital SI; 数字国际单位制; 国際単位系のデジタル表現*

An XML format for numbers in metrology: value, SI unit and uncertainty, given as an expanded uncertainty or a coverage interval, with covariance for lists of values. [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md)

Main article: [The digital SI: values, units and uncertainty for machines](../topics/digital-quality-infrastructure/digital-si-and-units.md)

### Dark field

*Also: dark fields; dark image; dark frame; offset image; offset correction; Dunkelbild; 偏移校正*

An image taken without X-rays, giving each pixel's signal with no radiation; it is subtracted before the flat-field division.
One practice paper counts this offset correction as part of detector calibration. [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md)

Main article: [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md)

### Dark uncertainty

A spread among the results of a comparison that their stated uncertainties do not explain. (general definition)
Statisticians advising the international comparisons ask that it be accounted for when it is significant; hierarchical models carry it into the reference value. [Possolo 2021](../sources/c/cipm-mra-g-11-explanations_possolo_2021.md) [Possolo et al. 2021](../sources/d/decision-tree-key-comparisons_possolo_2021.md)

Main article: [Comparing and combining measurement results](../topics/uncertainty-and-conformity/comparing-and-combining-results.md)

### Data carrier

*Also: data carriers; RFID tag; RFID tags; NFC tag; DataMatrix; QR code*

A physical medium on an object, such as a printed 2D code or an RFID or NFC tag, from which a machine reads an identifier or data. (general definition)
One group stores a reduced calibration certificate on a group of RFID tags fixed to the instrument. [Kan et al. 2024](../sources/d/dcc-rfid-tag-storage_kan_2024.md) [DPP standards landscape (StandICT.eu 2023)](../sources/d/dpp-standards-landscape_walshe_2023.md)

Main article: [Identifiers for instruments, artefacts and documents](../topics/digital-quality-infrastructure/identifiers-for-instruments-and-documents.md)

### Data completeness

*Also: Tuy completeness; Tuy-Smith completeness; soft Tuy completeness; completeness criterion; data completeness criterion*

How fully a set of source positions samples the object for exact reconstruction. One paper replaces the yes-or-no Tuy test by a graded score of how well planes through a region are covered. [Schneider & Maier 2026](../sources/s/soft-tuy-completeness-projection-selection_schneider_2026.md)

Main article: [Scan planning (stage A)](../stages/A-scan-planning.md)

### Data Exchange

*Also: DXfile; Scientific Data Exchange; dxchange*

A simple HDF5 layout for tomography: projections, dark and white fields with their angles, mandatory units and a provenance table. [De Carlo et al. 2014](../sources/s/scientific-data-exchange-hdf5_decarlo_2014.md)

Main article: [HDF5, NeXus and Data Exchange](../topics/ct-data-formats/hdf5-nexus-and-data-exchange.md)

### Data fusion

*Also: fusion; multi-scan fusion; Datenfusion; image-domain fusion*

Combining several data sets of the same part into one result that is better than each alone in some respect. (general definition)
In CT it ranges from one joint reconstruction of scans at several poses to correcting a dense point cloud with sparse, more accurate points. [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md) [Ding et al. 2020](../sources/g/gp-multisensor-fusion-complex-surfaces_ding_2020.md)

Main article: [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)

### Data integrity

*Also: integridad de datos; ALCOA; ALCOA+; dynamic data; datos dinámicos*

The assurance that data are attributable, traceable, accurate and retrievable over their whole life. [G-ENAC-24](../sources/d/data-integrity-guide-g-enac-24_enac_2022.md)
The Spanish accreditation guide names ALCOA and ALCOA+, and asks inspection bodies to keep the "dynamic data" that let a result be reproduced from the primary data.

Main article: [Electronic records, signatures and data integrity](../topics/report-formats/electronic-records-and-data-integrity.md)

### Data item description

*Also: DID; data item descriptions; contract data requirements list; CDRL*

A US defence document that sets the content and format of data a contractor delivers; a contract data requirements list calls it up. (general definition)
Defence spare-parts rules use one for first article test reports. [DLAD Subpart 9.3](../sources/d/dlad-subpart-9-3-first-article_dla_2024.md) [DI-NDTI-80809B](../sources/t/test-inspection-report-did_dod_1997.md)

Main article: [Authority conformity inspection and government first article testing](../topics/first-article-inspection/authority-and-government-first-article.md)

### Data level

*Also: data levels; data-level ladder*

In this research, one of six forms in which a CT system may hand over its data, from raw projections ([D0 (raw projections)](../data-levels/D0-raw-projections.md)) to results computed by the system's own software ([D5 (results from the system software)](../data-levels/D5-system-results.md)).
Each level has lost some information that the level above it still holds.

Main article: [Data levels](../data-levels/README.md)

### Data pedigree

*Also: material pedigree*

The documented history of a data item or a material: where it came from and which processes and measurements it went through. (general definition)
The process-agnostic part of a community AM data dictionary became the ASTM practice on data pedigree. [Kuan et al. 2024](../sources/a/am-common-data-dictionary-model_kuan_2024.md)

Main article: [Additive manufacturing data and build records](../topics/report-formats/additive-manufacturing-data-records.md)

### Datum

*Also: datums; datum feature; datum features; datum plane; datum planes; datum target*

A reference (plane, axis, point) established from a real feature of the part, from which other features are located and toleranced. (general definition)
ISO 5459 sets out how datums and datum systems are specified. [ISO 5459:2024](../sources/i/iso-5459-datums-datum-systems_iso_2024.md)
The record uses the word in two settings, with different national terms:
- in tolerancing, datum features and the [datum reference frame](d.md#datum-reference-frame) built from them: see [Datums and datum systems](../topics/tolerancing-gdt-gps/datums-and-datum-systems.md);
- in processing, the datums used to align a scan with its CAD model in registration: see [Datum and best-fit alignment](../stages/datum-and-best-fit-alignment.md);
- the Chinese term is 基准 and the Russian база, with 基准体系 and комплект баз for a datum system: see [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md).
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

Main article: [Datums and datum systems](../topics/tolerancing-gdt-gps/datums-and-datum-systems.md)

### Datum feature simulator

*Also: datum feature simulators; simulated datum feature; practical datum feature; 実用データム形体*

The physical or ideal counterpart, such as a surface plate or a mandrel fitted to a bore, that contacts a datum feature to set up the datum. (general definition)
A NIST data model of datum systems names it among its concepts; a 1984 JIS clause used the term simulated datum feature. [McCaleb 1999](../sources/c/conceptual-data-model-datum-systems_mccaleb_1999.md) [Yoshimoto 1984](../sources/g/geometrical-tolerances-verification_yoshimoto_1984.md)

Main article: [Datums and datum systems](../topics/tolerancing-gdt-gps/datums-and-datum-systems.md)

### Datum reference frame

*Also: DRF; datum system; datum systems; datum coordinate system*

A coordinate system built from up to three datums taken in order of precedence: primary, secondary, tertiary. (general definition)
One paper breaks it into a point, a line through the point and a plane containing the line. [Wu & Gu 2016](../sources/d/drf-composition-principle_wu_2016.md)

Main article: [Datums and datum systems](../topics/tolerancing-gdt-gps/datums-and-datum-systems.md)

### Dead time

The time after a counted event during which a detector cannot count another, so high count rates are underestimated. (general definition)
A densitometry report gives corrections for paralysable and non-paralysable detectors. [Lassahn et al. 1979](../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md)

Main article: [Photon statistics, noise and photon starvation](../topics/xray-physics-and-material-limits/photon-statistics-and-noise.md)

### Debinding

*Also: 脱脂; 脱バインダ; thermal debinding; solvent debinding; catalytic debinding; binder removal*

Removing the binder from a moulded powder part before sintering. (general definition)
It is named as one of the most critical steps of powder injection moulding; removing binder too fast causes cracks, blisters and bloating. [González-Gutiérrez et al. 2012](../sources/p/pim-metal-ceramic-parts_gonzalez-gutierrez_2012.md) [Arakawa & Ohashi 1997](../sources/d/debinding-powder-compacts-xct_arakawa_1997.md)

Main article: [Powder metallurgy and sintering defects](../topics/defects-by-material-and-process/powder-metallurgy-and-sintering-defects.md)

### Debonding

*Also: fibre–matrix debonding; interfacial separation; 界面はく離*

Loss of adhesion at an interface, between fibre and matrix or between rubber and metal. (general definition)
A review counts it among interface-related composite defects; in bonded rubber parts it stems from poor surface treatment of the metal. [Ashebir et al. 2024](../sources/m/mex-frtp-multiscale-defects-detection_ashebir_2024.md) [Mizumoto 2009](../sources/r/rubber-mould-forming-troubles_mizumoto_2009.md)

Main article: [Composite defects](../topics/defects-by-material-and-process/composite-defects.md)

### Decentralised identifier

*Also: decentralised identifiers; decentralized identifier; decentralized identifiers; DIDs; DID document*

A W3C identifier whose controller can prove control without a central registry or certificate authority; it resolves to a document listing keys and service endpoints. [DID Core (W3C)](../sources/d/decentralized-identifiers-did-core_w3c_2022.md)

Main article: [Signatures, seals and time stamps for quality documents](../topics/digital-quality-infrastructure/signatures-seals-and-time-stamps.md)

### Decision rule

*Also: decision rules; regola decisionale; Entscheidungsregel; pravidlo prohlášení o shodě; règle de décision; rozhodovací pravidlo; правило принятия решения; 判定规则; 判定ルール; 의사결정 규칙; zasada podejmowania decyzji; regla de decisión*

A documented rule for how measurement uncertainty is taken into account when an item is accepted or rejected against a specification. [ILAC-G8](../sources/d/decision-rules-statements-conformity_ilac_2019.md)
ISO 14253-1 sets a default rule for geometrical product specifications. [ISO 14253-1:2017](../sources/i/iso-14253-1-decision-rules_iso_2017.md)

Main article: [Decision rules and the risk of wrong decisions](../topics/uncertainty-and-conformity/decision-rules-and-conformity-risk.md)

### Decision threshold

*Also: decision thresholds*

In signal-response POD, the response level above which an indication counts as a detected flaw; raising it lowers false calls and POD alike.
One CT study set it at 8 voxels of defect volume. [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md) [Koshti et al. 2021](../sources/p/pod-ls-pod-nasa-special-nde_koshti_2021.md)

Main article: [Probability of detection](../stages/probability-of-detection.md)

### Decision tree

*Also: decision trees*

A classifier that assigns a class through a sequence of tests on feature values. (general definition)
One reached 98.8 % test accuracy in sorting additive-manufacturing defects into three types from shape parameters. [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md)

Main article: [Defect detection and segmentation](../stages/defect-detection-and-segmentation.md)

### Deconvolution

*Also: deconvolve; deconvolved; deconvolving; Entfaltung*

Undoing a blur of an image or volume with the help of a model of the blur, usually a point spread function.
It sharpens edges but can amplify noise and cause ringing. [Zhang et al. 2014](../sources/p/psf-modeling-image-restoration-cone-beam-ct_zhang_2014.md) [Song et al. 2022](../sources/v/volume-deconvolution-measured-psf-ct-calcification_song_2022.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Deep ensemble

*Also: deep ensembles*

Several neural networks of the same design, trained from different random starts and averaged; their disagreement is read as predictive uncertainty.
For regression each network can output a mean and a variance. [Lakshminarayanan et al. 2017](../sources/d/deep-ensembles-predictive-uncertainty_lakshminarayanan_2016.md)

Main article: [Uncertainty of learned stages](../stages/uncertainty-of-learned-stages.md)

### Deep reactive ion etching

*Also: DRIE*

A plasma process that etches deep, steep-walled holes into silicon. (general definition)
NIST used it with photolithography to make silicon flaw phantoms with holes down to a few micrometres. [Kim et al. 2025b](../sources/x/xct-flaw-phantom-photolithography_kim_2025.md)

Main article: [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md)

### Defect

*Also: defects; Fehler; дефект; 缺陷; vada; wada; chyba; défaut; Fehlerbild; defect pattern*

A deviation that matters; sources draw the line in different places.
- German edition of the ISO weld classification (DIN EN ISO 6520-1): "Fehler" is an imperfection that is not acceptable. This is as reported by a German defect catalogue for laser powder bed fusion, which departs from that sense and does not judge acceptability. [VDI 3405 Blatt 2.8](../sources/v/vdi-3405-2-8-pbf-lb-defect-catalogue_vdi_2022.md)
- Casting practice: any deviation from the applicable documents, then sorted by consequence, visibility and repair. [Jakubec 2015](../sources/s/steel-casting-defects-classification_jakubec_2015.md) [Chechukha & Sadokha 2023](../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md)
- Battery-electrode thesis: a defect pattern (Fehlerbild), defined against the required quality characteristics. [Günther 2023](../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md)
- Neighbouring words: an [imperfection](i.md#imperfection) is any deviation, acceptable or not; a [flaw](f.md#flaw) and a [discontinuity](d.md#discontinuity) are named without judging the part.
- Other languages keep these apart: German Fehler (an unacceptable imperfection) against Unregelmäßigkeit (imperfection) and Ungänze (discontinuity); Chinese 缺陷 against 缺欠; Russian дефект against несплошность.
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

Main article: [Defect, imperfection, flaw and discontinuity](../topics/defects-by-material-and-process/defect-imperfection-flaw-vocabulary.md)

### Definitional uncertainty

*Also: incertidumbre definicional*

The part of measurement uncertainty that comes from the finite detail in the definition of the measurand. (general definition)
The VIM defines it. [VIM (JCGM 200)](../sources/v/vim3-vocabulary-metrology_jcgm_2012.md)

Main article: [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md)

### DEFLATE

*Also: deflate; zlib; gzip; RFC 1951*

A lossless bit-stream format of literals and back-references coded with Huffman codes, used inside zlib, gzip, PNG, TIFF, HDF5, Zarr and many others. [RFC 1951](../sources/d/deflate-compressed-data-format_deutsch_1996.md)

Main article: [Compression codecs inside CT formats](../topics/ct-data-formats/compression-codecs.md)

### Degree of equivalence

*Also: degrees of equivalence; graph of equivalence; leave-one-out degree of equivalence; bilateral degree of equivalence*

The deviation of a participant's result from the key comparison reference value, with its expanded uncertainty at 95 %; plotted for all participants as a graph of equivalence. [CIPM MRA-G-11](../sources/m/measurement-comparisons-cipm-mra-g-11_bipm_2025.md)

Main article: [Comparing and combining measurement results](../topics/uncertainty-and-conformity/comparing-and-combining-results.md)

### Degrees of freedom

*Also: degree of freedom; DOF*

The independent ways a rigid body can move: three translations and three rotations. (general definition)
Datums in a datum reference frame are said to lock them; ISO patterns need extra modifiers when datums leave one free. [Iglesias & Cazzola Duarte 2026](../sources/g/gdt-gpsv-paradigmas-comparado_iglesias_2026.md) [Humienny & Zdrojewski 2023](../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md)

Main article: [Datums and datum systems](../topics/tolerancing-gdt-gps/datums-and-datum-systems.md)

### Delamination

*Also: delaminations; disbond; disbonds; Schichtablösung*

Separation between layers of a laminate, coating or layered part. (general definition)
NASA-STD-5009C counts delaminations and disbonds among simulated induced flaws [NASA-STD-5009C](../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md); a defect catalogue for laser powder-bed fusion lists delamination as a structural defect. [VDI 3405 Blatt 2.8](../sources/v/vdi-3405-2-8-pbf-lb-defect-catalogue_vdi_2022.md)

Main article: [Defects by material and process](../topics/defects-by-material-and-process/README.md)

### Denoising

*Also: denoise; denoised; denoiser; noise reduction*

Reducing random noise in an image or volume while keeping its structures. (general definition)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Density gradient

*Also: density gradients; density distribution; density non-uniformity; 密度分布*

An uneven distribution of density through a part, as in pressed powder compacts. (general definition)
It was measured by CT in compacts, using the correlation between CT values and density. [Ohashi & Arakawa 1995](../sources/d/density-distribution-powder-compacts-xct_ohashi_1995.md)

Main article: [Powder metallurgy and sintering defects](../topics/defects-by-material-and-process/powder-metallurgy-and-sintering-defects.md)

### Density resolution

*Also: contrast resolution; 密度分辨力; 密度分辨率; 濃度分解能; コントラスト分解能*

The smallest difference in CT value that can still be told from the background, given the noise, as a Japanese vocabulary defines it. [Matsuzaki 2022](../sources/x/xct-measurement-performance_matsuzaki_2022.md)
ISO 15708-4 and Chinese phantoms test it. [ISO 15708-4:2025](../sources/i/iso-15708-4-qualification-preview_iso_2025.md) [GB/T industrial CT series](../sources/g/gb-t-industrial-ct-series_sac_2012.md)

Main article: [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md)

### Derivative model

*Also: derivative; derivatives; derivative file; derivative files; derivative models; master model; master and derivative*

A file made from the master (authoring) model, for example a STEP, JT or 3D PDF export. US defence practice labels each file master or derivative. [US Army DEVCOM Armaments Center 2024](../sources/m/mil-std-31000-tdps-acquisition_windham_2024.md) [Cheney & Fischer 2015a](../sources/p/pmi-ctc-validation-report2_cheney_2015.md)

Main article: [Standards for authoring and delivering model-based definitions](../topics/cad-and-pmi-inputs/mbd-practice-standards.md)

### Derived feature

*Also: derived features; integral feature; integral features; median line; median surface; extracted median line; производный элемент; полный элемент*

A feature obtained from real surfaces, such as a median line, median surface or axis, as against an integral feature, which is part of the surface itself. (general definition)
ISO 1101 calls derived features of perfect form an axis or median plane, and those of imperfect form a median line or median surface. [ISO 1101:2017](../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md) [ISO 17450-3:2016](../sources/i/iso-17450-3-toleranced-features_iso_2016.md)

Main article: [The ISO GPS system and its concepts](../topics/tolerancing-gdt-gps/gps-system-and-concepts.md)

### Design characteristic

*Also: design characteristics; 設計特性*

Any dimensional, visual, functional, mechanical or material feature or property that makes up a design, including in-process features such as as-cast dimensions and process results such as coating thickness. [EN 9102:2024](../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md)

Main article: [First article records and reports](../topics/first-article-inspection/fai-records-and-reports.md)

### Design for inspection

*Also: measurability analysis*

Checking before release that a product definition can be measured with the organisation's rules and resources; in QIF the outcome is a measurement plan. [Morse et al. 2016](../sources/l/linking-design-tolerancing-metrology_morse_2016.md)

Main article: [QIF on the input side](../topics/cad-and-pmi-inputs/qif-product-definition-and-plans.md)

### Design of experiments

*Also: DoE; designed experiment; central composite design*

Choosing a planned set of trial settings so that the effect of each factor on a response can be estimated from few runs. (general definition)
One CT study used a central composite design over four scan settings with contrast-to-noise ratio as the response. [Casaccia et al. 2024](../sources/c/ct-parameter-optimization-cnr-cfrp_casaccia_2024.md)

Main article: [Scan planning (stage A)](../stages/A-scan-planning.md)

### Designated community

*Also: Designated Community; Zielgruppe*

In the OAIS model, the group of users for whom an archive preserves information; long-term preservation means keeping the information independently understandable by this group. [OAIS (CCSDS 650.0-M-3)](../sources/o/oais-reference-model_ccsds_2024.md)

Main article: [The OAIS reference model](../topics/reproducibility-and-archival/oais-reference-model.md)

### Designed tooling

*Also: qualified tooling; designed or qualified tooling; check fixture; check fixtures; checking fixture; checking fixtures; checking aid; checking aids; gabarito de controle*

Product-specific tooling made to check characteristics, such as check fixtures and CMM programs. [EN 9102:2024](../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md)
Aerospace FAI validates its use; one prime forbids special inspection tooling as the FAI medium. [Textron Systems 2018](../sources/s/supplier-fai-instruction-qa-sp52_textron_2018.md)

Main article: [Measuring and recording results in first article inspection](../topics/first-article-inspection/fai-measurement-and-results.md)

### Detail detectability

*Also: Detail-Erkennbarkeit; detail detection sensitivity; DDS*

The smallest detail, such as a drilled hole, that can be seen in a CT slice.
One method predicts it from contrast-detail curves and the MTF and tests it on aluminium discs with 50–250 µm holes. [Ewert et al. 2023](../sources/d/detail-detectability-ct-hole-phantoms_ewert_2023.md)

Main article: [Probability of detection](../stages/probability-of-detection.md)

### Detectability limit

*Also: detectability limits; detection limit; minimum detectable defect size; smallest detectable pore*

The smallest defect a given scan finds reliably, often stated in voxels.
The BDG P 203 guideline states at least 2–3 native voxel sizes, i.e. 8–27 voxels for a 3D feature. [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md)

Main article: [Probability of detection](../stages/probability-of-detection.md)

### Detection uncertainty

*Also: niepewność wykrywania; niepewność badania*

The uncertainty of whether a discontinuity was detected, as against the uncertainty of a measured value; it is expressed by probability of detection and false calls. [Grześkowiak 2024](../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md)

Main article: [Uncertainty beyond measured values: detection, examination and learned stages](../topics/uncertainty-and-conformity/detection-examination-and-learned-stages.md)

### Detective quantum efficiency

*Also: DQE*

How well a detector passes on the signal-to-noise ratio of the incoming X-rays, as a function of spatial frequency. (general definition)
A European project uses it to evaluate detail sensitivity in CT. [SensMonCT II consortium 2026](../sources/s/sensmonct2-publishable-summary_euramet_2026.md)

Main article: [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md)

### Detector cross-talk

*Also: cross-talk; crosstalk*

Signal from one detector pixel leaking into its neighbours, by X-rays or by light.
In a 450 kV flat panel it was the dominant blur term; its X-ray part depends on energy, its optical part does not. [Karimi et al. 2022](../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md)

Main article: [X-ray detector physics](../topics/xray-physics-and-material-limits/xray-detector-physics.md)

### Detector lag

*Also: lag; afterglow; ghosting; Nachleuchten*

A residual signal that stays in the detector after an exposure and appears in later frames.
In amorphous-silicon panels it is several percent, mainly from trapped charge, and causes ghosting and a "radar" artefact. [Starman et al. 2012](../sources/d/detector-lag-forward-bias-a-si-flat-panel_starman_2012.md)

Main article: [Projection correction (stage B)](../stages/B-projection-correction.md)

### Detector shifting

*Also: detector shift; detector displacement*

Moving the detector by small amounts between views so that pixel errors do not add up to rings.
The shift differs per view in both directions, so the reconstruction must know it for every view. [Topcicek et al. 2026](../sources/m/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Detector tilt

*Also: detector slant; detector skew; in-plane rotation; out-of-plane angle*

A rotation of the detector away from its ideal orientation, about any of its three axes.
Tilt towards the rotation axis is poorly determined from projections alone. [Graetz (Dittmann) 2021](../sources/c/cone-beam-autocalibration-vector-geometry_graetz_2021.md) [Ferrucci et al. 2015](../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Detrimental defect

*Also: detrimental defects*

A defect that NASA's additive-manufacturing standard requires as-built material to be free of, shown on cross-sections.
A defect may count as detrimental because it shows poor process control, even when its effect on properties cannot be measured. [NASA-STD-6030](../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md)

Main article: [Additive manufacturing defects](../topics/defects-by-material-and-process/additive-manufacturing-defects.md)

### Dice score

*Also: Dice; Dice coefficient; DSC; Dice similarity coefficient; Dice loss*

A measure of the overlap between two segmentations, from 0 (none) to 1 (identical). (general definition)
Several segmentation sources report it; one finds that networks trained with a Dice loss give overconfident probabilities. [Grolig et al. 2025](../sources/h/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.md) [Mehrtash et al. 2020](../sources/c/confidence-calibration-segmentation_mehrtash_2020.md)

Main article: [Learned segmentation](../stages/learned-segmentation.md)

### DICOM

*Also: Digital Imaging and Communications in Medicine; DICOM PS3*

The medical imaging standard for image files, their metadata and their exchange; its CT modules carry tube voltage, current, filter, distances and voxel geometry. [DICOM PS3](../sources/d/dicom-ps3_nema_2026.md)

Main article: [DICONDE and DICOM](../topics/ct-data-formats/diconde-and-dicom.md)

### DICOM structured report

*Also: DICOM SR; structured reporting; TID 1500; measurement report; DICOM measurement report*

A DICOM document that holds analysis results; its measurement-report template stores coded findings, numbers with coded units and regions of interest, with references to the source images. [Bridge et al. 2022](../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md)

Main article: [Formats for result records](../stages/result-record-formats.md)

### DICONDE

*Also: Digital Imaging and Communication in Nondestructive Evaluation; DICONDE file; DICONDE files; 无损检测 数字图像处理与通信*

The NDT counterpart of DICOM: the same tagged file structure and services, with NDT-specific information objects and the patient level renamed to the inspected component. [Jacob et al. 2023](../sources/d/diconde-ndt-data-exchange_jacob_2023.md)
The ASTM practices that define it were recorded by designation and title only. [ASTM E2339-21](../sources/a/astm-e2339-diconde_astm_2021.md)

Main article: [DICONDE and DICOM](../topics/ct-data-formats/diconde-and-dicom.md)

### Digital accreditation symbol

*Also: digitales Akkreditierungssymbol; digital accreditation mark; marchio di accreditamento digitale*

A machine-verifiable accreditation mark: an eIDAS electronic seal whose certificate carries the accreditation number and an identifier marking it as the symbol. [Deutsche Akkreditierungsstelle 2024](../sources/d/digital-accreditation-symbol_dakks_2026.md)
The German accreditation body has offered it since 2024. [Schönhals et al. 2026](../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md)

Main article: [Accreditation in the trust chain](../topics/digital-quality-infrastructure/accreditation-in-the-trust-chain.md)

### Digital calibration certificate

*Also: DCC; DCCs; digital calibration certificates; digitaler Kalibrierschein; デジタル校正証明書; 数字校准证书; certificato di taratura digitale; digitální kalibrační list*

A machine-readable calibration certificate in XML, with administrative data, measurement results with units and uncertainties, statements including conformity, and an optional signature. [Physikalisch-Technische Bundesanstalt 2019](../sources/d/dcc-xsd_ptb_2024.md)

Main article: [The digital calibration certificate: concept and structure](../topics/digital-quality-infrastructure/dcc-concept-and-structure.md)

### Digital certificate of conformity

*Also: D-CoC; digital certificates of conformity*

A modular machine-readable XML schema for conformity-assessment results under ISO/IEC 17065, with first profiles for legal metrology and explosion protection. [D-CoC (PTB)](../sources/d/digital-certificate-of-conformity_ptb_2026.md)

Main article: [Digital certificates and reports as outputs](../topics/report-formats/digital-certificates-and-reports.md)

### Digital maturity levels

*Also: digital maturity level; maturity levels; utility model; digitalisation levels; livelli di digitalizzazione*

A scale for how far a document can be used by machines, from paper (0) through PDF and XML to machine-executable, machine-interpretable and machine-controllable content (5). [Czarny et al. 2021](../sources/d/digitizing-standardization-scenarios-idis_din-dke_2021.md)

Main article: [Digital maturity of the quality infrastructure and machine-readable standards](../topics/digital-quality-infrastructure/digital-maturity-and-machine-readable-standards.md)

### Digital product definition

*Also: DPD; digital product definitions*

Digital files that state product requirements, such as a 3D model with reduced 2D sheets or a model with characteristics as text. [EN 9102:2024](../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md)

Main article: [Digital and model-based first article inspection](../topics/first-article-inspection/model-based-fai.md)

### Digital product passport

*Also: digital product passports; DPP; DPPs; digitaler Produktpass; ESPR*

A structured data set about a product, required by EU product regulation, reachable through an identifier on the product. (general definition)
A passport document can be derived from an asset administration shell with a metadata submodel; identifiers work at model, batch or item level. [IDTA 02099-1](../sources/i/idta-02099-1-digital-product-passport_idta_2026.md) [EN 18219](../sources/e/en-18219-dpp-unique-identifiers_cen_2026.md)

Main article: [Asset administration shell and digital product passports](../topics/digital-quality-infrastructure/asset-administration-shell-and-product-passports.md)

### Digital quality document

*Also: digital quality documents; DQD; DQDs*

An asset administration shell submodel for a machine-readable certificate or report that states conformity of an asset, such as a calibration or a type approval. [IDTA 02065-1](../sources/i/idta-02065-digital-quality-documents_idta_2026.md)

Main article: [Digital certificates and reports as outputs](../topics/report-formats/digital-certificates-and-reports.md)

### Digital reference material document

*Also: DRMD; digital reference material documents; DRMC; digital reference material certificate; DCRM; digital certificate of reference material*

An XML form of a reference-material certificate, built on the digital calibration certificate and D-SI, with property values, uncertainties, statements and several signatures. [Prellwitz et al. 2025](../sources/d/digital-reference-material-document_prellwitz_2025.md)

Main article: [Digital certificates and reports as outputs](../topics/report-formats/digital-certificates-and-reports.md)

### Digital signature

*Also: digital signatures; electronic signature; electronic signatures; XML signature; XML-DSig; firma digital*

A cryptographic value computed with a private key over data, which anyone with the matching certificate can check for origin and integrity. (general definition)
One method embeds such signatures, with metadata on who did what, inside STEP and QIF files. [Hedberg et al. 2016a](../sources/e/embedding-x509-certificates-3d-models_hedberg_2016.md)

Main article: [Signatures, seals and time stamps for quality documents](../topics/digital-quality-infrastructure/signatures-seals-and-time-stamps.md)

### Digital test report

*Also: digital test reports; electronic test report; electronic test reports; digitaler Prüfbericht; 디지털시험성적서; 电子检验检测报告; DTR; digitální zkušební protokol*

A test report issued as a machine-readable or signed electronic file instead of paper. (general definition)
Korea distributes test reports of seven accredited bodies this way; a German project used the calibration-certificate schema for test reports of AM parts. [MOTIE 2025](../sources/d/digital-test-report-distribution-utradehub_motie_2025.md) [Laquai & Krasniqi 2026](../sources/d/digital-test-report-additive-parts-dcc_laquai_2026.md)

Main article: [Digital certificates and reports as outputs](../topics/report-formats/digital-certificates-and-reports.md)

### Digital thread

*Also: digital threads*

A linked flow of product data across the life cycle, from as-designed through as-built to as-fielded. (general definition)
A US defence pilot puts first-article data into it. [Ismailov & Lewis 2024](../sources/m/model-based-first-article-inspection_ndia_2024.md)

Main article: [Digital and model-based first article inspection](../topics/first-article-inspection/model-based-fai.md)

### Digital twin

*Also: digital twins; digital replica; digital replicas; virtual reference sample; virtual reference object; virtual reference objects; digitale Nachbildung*

A simulation model of a specific object or measuring system, detailed enough that its simulated results can stand in for real ones. (general definition)
A planned CT guideline is to test whether the digital replica of a measurement gives results compatible with the real one. [VDI/VDE 2630-2.3 (project)](../sources/v/vdi-vde-2630-2-3-digital-twin-project_vdi.md)

Main article: [Simulation-based uncertainty](../stages/simulation-based-uncertainty.md)

### Digital volume correlation

*Also: DVC; volume correlation*

Matching sub-volumes of two 3D images to measure displacement and strain fields, for example in deforming materials. [SPAM](../software/spam.md)
On CAD-versus-CT pairs it lost accuracy because the two volumes' grey values correlate poorly. [Chand et al. 2025](../sources/d/dl-3d-volume-correlation-am-xct_chand_2025.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Dimensional Markup Language

*Also: DML; AIAG D-23*

An XML format for dimensional inspection results of discrete parts, passed from CMMs to analysis, reporting and database applications. [AIAG D-23](../sources/d/dml-d23_aiag_2009.md)
CMMs of several makers exported results in it at trade-show demonstrations in 2004 and 2005. [Rippey 2005](../sources/m/metrology-interoperability-demo_rippey_2005.md)

Main article: [Lineage of results formats](../topics/report-formats/results-format-lineage.md)

### Dimensioning completeness

*Also: dimension completeness; completeness check; 完备性检查; 尺寸完备性*

Whether the dimensions on a model fix its geometry with none missing and none redundant. Chinese studies check it automatically. [Luo et al. 2018](../sources/d/dimension-completeness-mapping-matrix_luo_2018.md)

Main article: [Checking the quality of a supplied definition](../topics/cad-and-pmi-inputs/definition-quality-checking.md)

### Direct bonding

*Also: silicon direct bonding; fusion bonding*

Joining two polished silicon surfaces without adhesive. (general definition)
It closed etched holes into fully enclosed pores in a NIST flaw phantom. [Kim et al. 2025b](../sources/x/xct-flaw-phantom-photolithography_kim_2025.md)

Main article: [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md)

### DIRECTT

*Also: direct iterative reconstruction of computed tomography trajectories*

An iterative reconstruction algorithm that builds the image pixel by pixel from back-projections. [DIRECTT reconstruction GUI](../software/directt-reconstruction-gui.md)
Combined with a model of cone-beam artefacts, it removed the grey-value fall-off along the axis of a circular scan. [Magkos et al. 2021](../sources/c/cone-beam-artefacts-directt_magkos_2021.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Discontinuity

*Also: discontinuities; несплошность; nieciągłość; necelistvosti; Ungänze; porušení souvislosti*

An interruption in the material of a part, such as a crack, pore or lap. (general definition)
NDT terminology standards fix it against indication and defect; their definitions were not visible. [EN 1330-2:1998](../sources/e/en-1330-2-ndt-common-terms_cen_1998.md)

Main article: [Defect, imperfection, flaw and discontinuity](../topics/defects-by-material-and-process/defect-imperfection-flaw-vocabulary.md)

### Discretisation uncertainty

*Also: pixelisation uncertainty; voxelisation uncertainty; pixel/voxel uncertainty; pixelisation; voxelisation*

The uncertainty a computed quantity takes on because the object is represented as a grid of pixels or voxels. [Caebergs & Cox 2021](../sources/p/pixel-voxel-uncertainty-emue_caebergs_2021.md)
One worked example gives boundary pixel centres a rectangular ±1/2 pixel uncertainty. [GUM-5](../sources/g/gum-part5-examples_jcgm_2026.md)

Main article: [Uncertainty from pixels, voxels and quantisation](../topics/uncertainty-and-conformity/discretisation-and-quantisation-uncertainty.md)

### Dismountable reference object

*Also: dismountable artefact; dismountable artefacts; dismountable standard; dismountable reference standard; dreiteiliger Prüfkörper*

A reference object built in parts, so that features are calibrated while open and become internal once it is assembled. Examples hold milled calottes as pores or stepped cylinders of several materials. [Hermanek & Carmignato 2016](../sources/p/porosity-reference-object-xct_hermanek_2016.md) [Uhlmann et al. 2015](../sources/i/internal-features-multimaterial-step-cylinder_uhlmann_2015.md)

Main article: [How reference objects are calibrated](../topics/reference-objects/calibrating-reference-objects.md)

### DMIS

*Also: Dimensional Measuring Interface Standard; ISO 22093; DMIS 5.3; DMIS program*

A neutral, human-readable language for dimensional measuring programs, with an input part (features, tolerances, sensors, operations) and an output part for results. [ANSI/DMIS 105.3-2016](../sources/d/dmis-5-3_dmsc_2016.md)

Main article: [Characteristic lists and DMIS](../topics/cad-and-pmi-inputs/characteristic-lists-and-dmis.md)

### Document requirements definition

*Also: DRD; DRDs; document requirements definitions*

A normative annex of a space standard that sets the content of one document, such as a test, inspection or NDT report, but not its layout or file format. [ECSS-E-ST-10-02C](../sources/e/ecss-e-st-10-02c-rev1-verification_ecss_2018.md)

Main article: [Record and document requirements by sector](../topics/report-formats/sector-record-requirements.md)

### Domain adaptation

*Also: sim-to-real; sim-to-real domain adaptation; domain gap; domain shift*

Training a model so that what it learned on one kind of data, such as simulated images, also works on another, such as real images.
A defect detector trained only on simulated X-ray images reached at most about 11 % average recall on real images; adaptation with unlabelled real images helped. [Kemeter et al. 2024](../sources/d/defect-detection-simulated-data-reduce-labeling_kemeter_2024.md)

Main article: [Defect detection and segmentation](../stages/defect-detection-and-segmentation.md)

### Drawingless product documentation

*Also: drawingless; drawing-free documentation; drawingless documentation; drawingless manufacturing; zeichnungslose Produktdokumentation; ZPD; 3D master; 3D masters; 3D-Master; bezvýkresová dokumentace; безчертежная технология*

Product documentation in which the 3D master model carries the definition and no drawing is made. German automotive guidance VDA 4953-2 describes it. [VDA 4953-1](../sources/v/vda-4953_vda_2014.md) [Agovic et al. 2022](../sources/d/drawingless-manufacturing-implementation_agovic_2022.md)

Main article: [Standards for authoring and delivering model-based definitions](../topics/cad-and-pmi-inputs/mbd-practice-standards.md)

### DTPD

*Also: digital technical product documentation; JIS B 0060; デジタル製品技術文書情報*

The Japanese standard series JIS B 0060 on 3D annotated models as product definition, in ten parts. [JIS B 0060-1…-10](../sources/j/jis-b0060-dtpd-series_jsa_2015.md)

Main article: [National practice for model-based definition](../topics/cad-and-pmi-inputs/national-mbd-practice.md)

### Dual contouring

*Also: DC; manifold dual contouring*

A mesh extraction method that places one vertex inside each grid cell, where an error function built from the cell's edge crossings and normals is smallest, so sharp edges and corners are kept. [Ju et al. 2002](../sources/d/dual-contouring-hermite-data_ju_2002.md)
The manifold variant allows several vertices per cell so that the output is always a closed manifold. [Schaefer et al. 2007](../sources/m/manifold-dual-contouring_schaefer_2007.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Dual-energy CT

*Also: DECT; dual energy; dual-energy method; метод дуальных энергий*

Scanning the same part at a low and a high X-ray energy and combining the two results.
In one industrial workflow the two volumes are registered and fused, each contributing where its edges are reliable. [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md)

Main article: [Multi-material interfaces](../stages/multi-material-interfaces.md)

### Duality principle

*Also: duality*

The GPS principle that verification mirrors specification. [Maltauro & Morse 2023](../sources/g/geometric-verification-specifications_maltauro_2023.md)
A tutorial review lists it among the principles of ISO 8015. [Zupan & Kunc 2024](../sources/i/iso-gps-principles-rules-overview_zupan_2024.md)

Main article: [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md)

### Duplex-plate IQI

*Also: duplex-plate image quality indicator; duplex-plate indicator; Doppelplatten-Bildgütetestkörper; DP-BPK*

An image quality indicator of tungsten plate pairs, with the gap equal to the plate thickness, for basic spatial resolution above 1 MeV and through more than 25 mm of steel, where duplex wires give too little contrast. [Ewert et al. 2022a](../sources/d/duplex-plate-iqi-high-energy-radiography_ewert_2022.md)

Main article: [Reference objects for high-energy CT and dense parts](../topics/reference-objects/high-energy-and-dense-part-artefacts.md)

### Duplex-wire IQI

*Also: duplex wire; duplex wires; duplex-wire indicator; duplex-wire indicators; duplex-wire image quality indicator; Doppeldraht-Bildgüteprüfkörper*

An image quality indicator made of pairs of wires of decreasing size; the contrast dip between the wires of each pair gives total unsharpness and basic spatial resolution. [ISO 19232-5](../sources/i/iso-19232-5-duplex-wire-unsharpness_iso_2018.md) [Ewert et al. 2022b](../sources/f/focal-spot-standard-drafts-nanoxspot_ewert_2022.md)

Main article: [X-ray detector physics](../topics/xray-physics-and-material-limits/xray-detector-physics.md)

### DXF

*Also: Drawing Interchange Format; DXF file*

A plain-text CAD drawing format of group codes and values, mainly for 2D drawings, maintained by one CAD vendor and openly documented. [Library of Congress 2026a](../sources/d/dxf-format-description_loc_2024.md)

Main article: [Engineering drawings as an input](../topics/cad-and-pmi-inputs/engineering-drawings-as-input.md)

### Dynamic record

*Also: dynamic records; static record; static records*

An electronic record that can still be re-processed, interrogated or trended, as against a static one such as a printout.
Data-integrity guidance asks that dynamic raw data stay available in that state; a paper printout of a dynamic record is not the raw data. [MHRA 2018](../sources/g/gxp-data-integrity-guidance_mhra_2018.md)

Main article: [Archiving quality and measurement records](../topics/reproducibility-and-archival/quality-and-measurement-record-archiving.md)

### Dynamic tolerance diagram

*Also: dynamic tolerance diagrams; 動的公差線図*

A diagram used in Japanese teaching to explain the maximum material requirement; American books use a table of size against bonus tolerance instead. [Suzuki & Koike 2018](../sources/m/mmr-explanation_suzuki_2018.md) [Takamasu 2010](../sources/g/gps-international-standardisation-trends_takamasu_2010.md)
The record names it but does not describe it.

Main article: [Geometrical tolerances and their modifiers](../topics/tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md)
