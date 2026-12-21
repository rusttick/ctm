[Home](../README.md) › [Glossary](README.md) › M

# Glossary: M

### Machine-readable

*Also: machine readable; machine-interpretable; machine interpretable; machine-actionable; machine-understandable; legível por máquina; interpretável por máquina*

Machine-readable content can be parsed by a program; machine-interpretable content also tells the program what it means. [Wang et al. 2024b](../sources/d/dcc-measurement-terminology-ontology_wang_2024.md) [Eichstädt et al. 2022](../sources/q/quality-infrastructure-digital-age_eichstaedt_2022.md)

Main article: [Ontologies and semantic approaches for certificates](../topics/digital-quality-infrastructure/ontologies-for-certificates.md)

### Macro porosity

*Also: macroporosity; micro porosity; microporosity*

Porosity large enough to be seen; the boundary to micro porosity is set differently by each source.
- Die casting: the limit of visual detectability, according to one abstract. [Blondheim & Monroe 2021](../sources/m/macro-porosity-formation-hpdc_blondheim_2021.md)
- German CT casting guideline: pores of 0.5 mm and above. [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md)

Main article: [Casting defects](../topics/defects-by-material-and-process/casting-defects.md)

### Magnification axis

*Also: magnification axes*

The line from source to detector along which the part is moved to change the magnification. (general definition)
Slides show measured lengths changing by 1–2 µm with the workpiece position along it. [Dewulf 2013](../sources/c/ct-traceability-calibration-accuracy-slides_dewulf_2013.md)

Main article: [Scale correction (stage G)](../stages/G-scale-correction.md)

### Mandatory inspection point

*Also: MIP; MIPs; mandatory inspection points; government mandatory inspection point; government mandatory inspection points; GMIP; GMIPs; hold point; hold points*

A point in production where work waits until an agreed inspection, often by the customer or government, is done. (general definition)
Space rules place them where the next step is irreversible or a feature becomes inaccessible. [ECSS-Q-ST-20C](../sources/e/ecss-q-st-20c-rev2-quality-assurance_ecss_2018.md) [NPR 8735.2C](../sources/h/hardware-qa-program-requirements-npr-8735-2c_nasa_2021.md)

Main article: [First article equivalents across sectors](../topics/first-article-inspection/fai-sector-equivalents.md)

### Manifold mesh

*Also: manifold; 2-manifold; non-manifold; non-manifold edge; non-manifold junction; quasi-manifold; manifoldness*

A mesh in which every edge belongs to one or two faces and the faces around each vertex form a single fan, so it is a clean surface. (general definition)
MC33 and manifold dual contouring guarantee it; junctions where three or more materials meet are non-manifold. [Lewiner et al. 2003](../sources/m/marching-cubes-cases-topological-guarantees_lewiner_2003.md) [Schaefer et al. 2007](../sources/m/manifold-dual-contouring_schaefer_2007.md) [Chen et al. 2025](../sources/m/material-interface-generation-udf-non-manifold_chen_2025.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Marching cubes

*Also: MC*

A method that builds a triangle mesh of an iso-surface cell by cell, placing each vertex on a cell edge by linear interpolation between corner values.
[Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Marching tetrahedra

*Also: MT; MT5; MT6; subgrid marching tetrahedra*

A variant of marching cubes that splits each cell into tetrahedra (for example 5, 6 or 24) and builds the mesh tetrahedron by tetrahedron. [Patera & Skala 2004](../sources/c/comparison-isosurface-extraction-methods_patera_2005.md)
The subgrid variant allows many surface patches per tetrahedron, from counts of edge crossings. [Baktash et al. 2026](../sources/s/subgrid-marching-tetrahedra_baktash_2026.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Markov chain Monte Carlo

*Also: MCMC; MALA; LipMALA*

A family of methods that draw random samples from a probability distribution step by step.
In CT reconstruction it gives a distribution of grey values per voxel. [Khoeiniha et al. (about 2025)](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md)

Main article: [Monte Carlo, multivariate and Bayesian evaluation](../topics/uncertainty-and-conformity/monte-carlo-and-bayesian-evaluation.md)

### Markov random field

*Also: MRF; hidden Markov random field; HMRF; Potts model; Gauss-Markov-Potts prior*

A model in which the label of each voxel depends on the labels of its neighbours. Its energy adds a term for how well a label fits the grey value and a term for agreement with the neighbours.
One source uses such an energy as the loss of a network trained without labels; a Bayesian reconstruction uses a related prior to segment while it reconstructs. [Grolig et al. 2025](../sources/h/hmrf-unet-polyurethane-microct-unsupervised_grolig_2025.md) [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Mass fraction

*Also: mass fractions; weight fraction; atom fraction; elemental composition*

The share of each element in a material by mass (weight fraction) or by number of atoms (atom fraction).
A public-domain compendium lists both, with density, for about 410 materials. [Detwiler et al. 2021](../sources/m/material-composition-compendium-radiation-transport_detwiler_2021.md)

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)

### Mass-attenuation spectrum

A single unknown that merges the incident X-ray spectrum with the energy dependence of the material's attenuation, so neither needs to be known separately.
It is estimated together with the density in a blind reconstruction of a single-material object. [Gu & Dogandžić 2015](../sources/p/polychromatic-reconstruction-mass-attenuation-spectrum_gu_2015.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Master sample

*Also: master samples; peça modelo*

An approved part kept as the reference to validate checking fixtures and production devices and to train operators. [Fischer 2021](../sources/m/master-sample-additive-manufacturing-ppap_fischer_2021.md)
One automotive customer keeps samples and master samples per cavity, tool and line. [Astemo Americas 2026](../sources/s/supplier-development-manual-section-02_astemo_2026.md)

Main article: [Production part approval and initial-sample approval](../topics/first-article-inspection/production-part-approval.md)

### Material certificate

*Also: material certificates; mill sheet; mill sheets; ミルシート; inspection document; inspection documents; 検査文書*

A document supplied with a material or product that states its properties and test results and who validated them. (general definition)
For metallic products EN 10204 defines types 2.1, 2.2, 3.1 and 3.2, from a declaration without results to a certificate also validated by the purchaser. [EN 10204:2004](../sources/e/en-10204_cen_2004.md)

Main article: [Material certificates and product inspection documents](../topics/report-formats/material-inspection-documents.md)

### Material class

*Also: material classes; material class j*

In CT acceptance tests, a group of materials for which the maker states separate error limits: plastic, aluminium and steel.
The ISO draft pairs each class with a rated maximum penetration length. [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md) [ASME B89.4.23-2020](../sources/a/asme-b89-4-23-xct-performance-evaluation_asme_2020.md)

Main article: [Acceptance and reverification test documents for CT](../topics/ct-standards-and-verification/ct-acceptance-test-documents.md)

### Material decomposition

*Also: basis material decomposition; basis-material decomposition; basis decomposition; Alvarez–Macovski decomposition; two-basis model*

Writing a material's energy-dependent attenuation as a combination of two or more basis functions or basis materials, so that measurements at several energies give the amount of each.
The Alvarez–Macovski model uses two bases; K-edges in the energy range need extra terms. [Katsevich 2025](../sources/b/beam-hardening-streaks-analysis_katsevich_2025.md) [Kozhevnikov 2019](../sources/m/multienergy-ct-medipix-detectors-thesis_kozhevnikov_2019.md)

Main article: [Material discrimination, dual energy and photon counting](../topics/xray-physics-and-material-limits/material-discrimination-and-spectral-detection.md)

### Material extrusion

*Also: fused filament fabrication; FFF; FDM; filament printing*

Additive manufacturing by pushing a heated material, usually a polymer filament, through a nozzle bead by bead. (general definition)
Its inherent defects include voids in and between beads, distortion from residual stress and a stepped surface. [Wickramasinghe et al. 2020](../sources/f/fdm-polymer-composite-defects-review_wickramasinghe_2020.md)

Main article: [Additive manufacturing defects](../topics/defects-by-material-and-process/additive-manufacturing-defects.md)

### Material fraction field

*Also: fraction field; label field*

A way to store a multi-material volume in which each voxel holds the share of each material.
In a label field, by contrast, each voxel names one material. [Fayolle et al. 2021](../sources/m/multi-material-volumes-modeling_fayolle_2021.md)

Main article: [Multi-material interfaces](../stages/multi-material-interfaces.md)

### Material influence

*Also: material-influence test; M test; 試料材質の影響*

The part of a CT length error caused by the material and the length of material the X-rays cross, rather than by scale or geometry. (general definition)
On one system a step cylinder showed it as a difference between inner- and outer-diameter errors; a hole plate did not. [Matsuzaki et al. 2015](../sources/m/material-dependent-xct-errors_matsuzaki_2015.md)

Main article: [Artefacts for material influence and multi-material parts](../topics/reference-objects/material-influence-artefacts.md)

### Material measure

*Also: material measures*

A device that reproduces a quantity of known value during use, such as a gauge block or a calibrated artefact. (general definition)

Main article: [Families of reference objects](../topics/reference-objects/reference-object-families.md)

### Material review board

*Also: MRB; disposition; use-as-is*

The body that decides what happens to a nonconforming item. (general definition)
In NASA practice the dispositions are return, rework, use-as-is and scrap. [NASA-STD-5009C](../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md)

Main article: [Defect criticality and fitness for purpose](../topics/defects-by-material-and-process/defect-criticality-and-fitness-for-purpose.md)

### Maximum detectable steel thickness

*Also: 最大可检测钢厚度; steel-equivalent thickness*

A Chinese CT performance measure: under set resolution conditions, the outer diameter of a phantom disc at a defined threshold. [GB/T CT standards (2011–2021)](../sources/g/gb-t-ct-standards-iso-adoptions-supplement_sac_2021.md)
Chinese accreditation practice lists it among the regular checks. [Ni et al. 2021](../sources/i/industrial-ct-laboratory-accreditation-cnas_ni_2021.md)

Main article: [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md)

### Maximum entropy principle

*Also: principle of maximum entropy; Prinzip der maximalen Entropie*

A rule for assigning a probability distribution to an input quantity: choose the distribution that adds no information beyond what is known. (general definition)
GUM Supplement 1 uses it to assign input distributions. [GUM Supplement 1 (JCGM 101)](../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md)

Main article: [Monte Carlo, multivariate and Bayesian evaluation](../topics/uncertainty-and-conformity/monte-carlo-and-bayesian-evaluation.md)

### Maximum inscribed fit

*Also: maximum inscribed; maximum-inscribed; maximum inscribed circle; maximum inscribed cylinder; largest inscribed; largest inscribed feature*

The largest ideal circle, sphere or cylinder that fits inside the measured points. [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md)
It is a one-sided relative of the Chebyshev fit. [Feng & Hopp 1991](../sources/r/review-geometric-tolerancing-theories-algorithms_feng_1991.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Maximum inscribed sphere

*Also: MIS; inscribed sphere; sphere method; sphere-based thickness; Kugelmethode*

In thickness analysis, the largest sphere inside the material that touches a given surface point; its diameter is the thickness there. [Inui et al. 2016](../sources/s/shrinking-sphere-thickness-3d-objects_inui_2016.md)
It underestimates thickness near convex edges and corners. [Baltadouros & Duflou 2026](../sources/p/process-aware-thickness-analysis-cad_baltadouros_2026.md)

Main article: [Wall thickness and warpage](../stages/wall-thickness-and-warpage.md)

### Maximum material requirement

*Also: MMR; maximum material condition; MMC; least material requirement; LMR; LMC; reciprocity requirement; RPR; bonus tolerance*

An ISO modifier that ties a geometrical tolerance to the size of a feature, typically to secure assembly (MMR) or a minimum wall (LMR). [ISO 2692:2021](../sources/i/iso-2692-mmr-lmr-rpr_iso_2021.md)
It applies only to cylinders and pairs of parallel opposite planes; ASME expresses the idea with MMC and LMC modifiers.

Main article: [Geometrical tolerances and their modifiers](../topics/tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md)

### Maximum permissible error

*Also: MPE; erreur maximale tolérée; EMT; error máximo permitido; EMP; Grenzwert der Längenmessabweichung*

The largest measurement error that a specification allows an instrument to have. [VIM (JCGM 200)](../sources/v/vim3-vocabulary-metrology_jcgm_2012.md)
CT acceptance tests state one for each tested characteristic. [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md)

Main article: [How the CT acceptance test designs differ](../topics/ct-standards-and-verification/ct-acceptance-test-designs-compared.md)

### Maximum permissible uncertainty

*Also: MPU; MPU_EI*

The largest uncertainty allowed for the test that checks an instrument against its maximum permissible error; legal metrology usually sets it at one third or one fifth of the MPE. [OIML G 19](../sources/m/measurement-uncertainty-conformity-legal-metrology_oiml_2017.md)

Main article: [Statements of conformity and guard bands in practice](../topics/uncertainty-and-conformity/statements-of-conformity-in-practice.md)

### MC33

*Also: Marching Cubes 33; marching cubes 33*

A form of marching cubes that reduces the 256 sign patterns of a cell to 33 cases and resolves ambiguous ones by tests on faces and the cell interior, so the mesh is manifold and has no cracks. [Lewiner et al. 2003](../sources/m/marching-cubes-cases-topological-guarantees_lewiner_2003.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Mean free path

*Also: mean free paths; attenuation length*

The average distance a photon travels before it interacts, 1/μ. (general definition)
For counting statistics on one path, the error of an attenuation measurement is smallest when the path is two mean free paths. [Lassahn et al. 1979](../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md)

Main article: [Photon statistics, noise and photon starvation](../topics/xray-physics-and-material-limits/photon-statistics-and-noise.md)

### Measurand

*Also: measurands; operative measurand*

The quantity intended to be measured. (general definition)
One paper argues that ISO GPS does not say how to get a single value from many zone tolerances, and proposes a definition. [Frizza & Balsamo 2024](../sources/m/measurand-iso-gps-verification_frizza_2024.md)

Main article: [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md)

### Measurand taxonomy

*Also: measurand taxonomies; taxonomy path; Taxonomie-Pfad; measurand-based structure; Measurand-basiertes Strukturkonzept*

A hierarchy of named measurands; newer certificates name the measured quantity by a dot-separated path such as Electromagnetic.Impedance.DC.Resistance. [DKD-E 1-1](../sources/d/dcc-standard-resistors-dkd-e-1-1_schuur_2026.md)

Main article: [Good-practice certificates and the refType vocabulary](../topics/digital-quality-infrastructure/good-practice-certificates-and-reftypes.md)

### Measurement accuracy

*Also: accuracy*

Closeness of agreement between a measured value and the true value of the measurand; a concept, not a number. (general definition)
NIST guidance advises against using "accuracy" as a quantity. [NIST TN 1297](../sources/g/guidelines-expressing-uncertainty-nist_taylor_1994.md)

Main article: [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md)

### Measurement capability index

*Also: C_m; Messfähigkeitsindex; 测量能力指数; índice de capacidad de medición; indice di capacità di misura*

A ratio of the tolerance to the measurement uncertainty, defined in JCGM 106; a Chinese technical report writes it as T/(4u) and notes that some documents call it TUR. [JCGM 106](../sources/u/uncertainty-conformity-assessment_jcgm_2012.md) [CNAS-TRL-010](../sources/u/uncertainty-conformity-decision-cnas-trl-010_cnas_2019.md)
It is not the machine-capability index of production, for which see [process capability index](p.md#process-capability-index).

Main article: [Measurement system analysis and capability](../topics/uncertainty-and-conformity/measurement-capability-and-msa.md)

### Measurement error

*Also: measurement errors; error of measurement; measurement deviation; Messabweichung*

The measured value minus a reference value of the quantity. (general definition)
Legal-metrology guidance treats error and uncertainty as distinct concepts that coexist in calibration and verification. [OIML G 19](../sources/m/measurement-uncertainty-conformity-legal-metrology_oiml_2017.md)

Main article: [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md)

### Measurement management system

*Also: measurement management systems; metrological confirmation; ISO 10012*

A management system that controls measurement processes and confirms measuring equipment, so that measurement results can be trusted. [ISO 10012:2026](../sources/i/iso-10012_iso_2026.md)

Main article: [Reports of laboratories and inspection bodies](../topics/report-formats/laboratory-and-inspection-body-reports.md)

### Measurement model

*Also: measurement models; measurement equation; measurement equations; model equation; multi-stage model; multi-stage models*

The mathematical relation Y = f(X1, …, XN) between the measurand and the input quantities, on which an uncertainty evaluation rests. [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md)
GUM-6 gives guidance on building one, including multi-stage models in which each stage feeds the next. [GUM-6](../sources/g/gum-part6-measurement-models_jcgm_2020.md)

Main article: [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md)

### Measurement precision

*Also: precision; intermediate precision; intermediate precision conditions*

Closeness of agreement between results of repeated measurements under stated conditions: repeatability, intermediate precision or reproducibility conditions. (general definition)
The ISO 5725 series sets the experiments that estimate it. [ISO 5725 series](../sources/i/iso-5725-accuracy-trueness-precision_iso.md)

Main article: [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md)

### Measurement process capability

*Also: capability of measurement processes; C_MS; C_MP; Q_MS; Q_MP; Messprozesseignung*

Whether a measuring system and measurement process meet the needs of a task, stated as capability figures or ratios that compare the expanded uncertainty with the tolerance. [ISO 22514-7:2026](../sources/i/iso-22514-7-capability-measurement-processes_iso_2026.md) [VDA 5](../sources/v/vda5-measurement-test-processes_vda_2021.md)

Main article: [Measurement system analysis and capability](../topics/uncertainty-and-conformity/measurement-capability-and-msa.md)

### Measurement standard

*Also: measurement standards; etalon; etalons*

A realisation of a quantity with a stated value and uncertainty, used as a reference in calibration. (general definition)
The VIM has a chapter on measurement standards (etalons); in CT, physical references are called [reference objects](r.md#reference-object). [VIM (JCGM 200)](../sources/v/vim3-vocabulary-metrology_jcgm_2012.md)

Main article: [Traceability and the calibration hierarchy](../topics/uncertainty-and-conformity/traceability-and-calibration-hierarchy.md)

### Measurement system analysis

*Also: MSA; gauge R&R; gage R&R; GRR; %GRR; gauge repeatability and reproducibility; number of distinct categories; ndc; gauge study; Messsystemanalyse*

A study of how much of a tolerance or of the process variation a measuring system's repeatability and reproducibility take up. (general definition)
An automotive case judged one against a GRR below 10 % and at least 5 distinct categories. [Alvarado Retana et al. 2026](../sources/a/apqp-dimensional-validation-busbar_alvarado_2026.md)

Main article: [Measurement system analysis and capability](../topics/uncertainty-and-conformity/measurement-capability-and-msa.md)

### Measurement trueness

*Also: trueness*

Closeness of agreement between the average of many measured values and a reference value; its lack is a bias. (general definition)
The ISO 5725 series defines it beside precision. [ISO 5725 series](../sources/i/iso-5725-accuracy-trueness-precision_iso.md)

Main article: [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md)

### Measurement uncertainty

*Also: uncertainty of measurement; Messunsicherheit; incertitude de mesure; nejistota měření; неопределенность измерений; 测量不确定度; 測定不確かさ; 測定の不確かさ; 측정불확도; incertidumbre de medida*

A non-negative parameter that describes the spread of the values that can reasonably be attributed to the quantity being measured.
[VIM (JCGM 200)](../sources/v/vim3-vocabulary-metrology_jcgm_2012.md) [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md)

Main article: [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)

### Measurement volume

*Also: measuring volume; measurement volumes; V1; V2*

The region in which a CT system can measure in one set-up. (general definition)
The ISO CT draft lets makers state a minimum and a maximum measurement volume, tied to two magnifications. [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md)

Main article: [Acceptance and reverification test documents for CT](../topics/ct-standards-and-verification/ct-acceptance-test-documents.md)

### Medial axis

*Also: medial axis transform; medial axis transformation; MAT; skeleton*

The set of centres of all spheres (or circles) inside a shape that touch its boundary at two or more points. (general definition)
It is a reference for thickness but costly and sensitive to noise on meshes; it also yields minimum zones for straightness and flatness. [Cabiddu & Attene 2017](../sources/e/epsilon-shapes-thin-features_cabiddu_2017.md) [Feng & Hopp 1991](../sources/r/review-geometric-tolerancing-theories-algorithms_feng_1991.md)

Main article: [Wall thickness and warpage](../stages/wall-thickness-and-warpage.md)

### Median filter

*Also: median filtering; 3D median filter*

A filter that replaces each value by the median of the values around it. (general definition)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Merkle tree

*Also: Merkle trees; Merkle log; hash tree; hash trees; history tree; Merkle-tree log*

A tree of hashes in which each node is the hash of its children, so one root value commits to all entries and short proofs show that an entry is included. [RFC 9162](../sources/m/merkle-log-certificate-transparency-v2_laurie_2021.md) [Crosby & Wallach 2009](../sources/t/tamper-evident-logging-data-structures_crosby_2009.md)

Main article: [Provenance and integrity of result records](../stages/result-record-provenance-and-integrity.md)

### Mesh decimation

*Also: decimation; mesh simplification; surface simplification; decimated*

Reducing the number of triangles of a mesh while keeping its shape as far as possible. (general definition)
Quadric decimation is one method; it gives an error estimate per vertex, not a guaranteed bound. [Garland & Heckbert 1997](../sources/s/surface-simplification-quadric-error-metrics_garland_1997.md)

Main article: [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md)

### Mesh repair

*Also: repair; hole filling; Netzreparatur*

Fixing defects of a mesh such as holes, gaps, self-intersections and non-manifold elements, so that later steps can use it.
Local repairs work on the surface, global ones through a volume; guarantees are often traded against fidelity. [Attene et al. 2013](../sources/p/polygon-mesh-repairing-application-perspective_attene_2013.md)

Main article: [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md)

### Mesh smoothing

*Also: mesh denoising; Laplacian smoothing; Netzglättung*

Moving the vertices of a mesh to reduce noise. Smoothing equally in all directions shrinks the model and blurs features; some methods aim to keep volume or features. [Chen et al. 2022](../sources/m/mesh-denoising-geometric-learning-survey_chen_2022.md)

Main article: [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md)

### Metadata

*Also: metadata schema; acquisition metadata; scan metadata; метаданные эксперимента*

Data about data: here, how a scan was made and processed, stored beside the images. (general definition)
Users report that CT metadata fields are named differently across scanners. [Gignac et al. 2024](../sources/t/tomography-users-research-network_gignac_2024.md)

Main article: [Acquisition metadata for CT metrology](../topics/ct-data-formats/ct-acquisition-metadata.md)

### MetaImage

*Also: MetaIO; .mhd; .mha; MHD; MHA*

The "key = value" text header of ITK-based tools, detached or combined with the data; it separates voxel spacing from voxel size. [MetaIO documentation](../sources/m/metaio-metaimage-documentation_itk_2012.md)

Main article: [RAW volumes and volume headers](../topics/ct-data-formats/raw-and-volume-headers.md)

### Metal artefact

*Also: metal artefacts; metal artifact; metal artifacts; metal-induced artefacts*

Streaks and dark bands around dense metal in a reconstruction, which hide the lighter material nearby. [Amirkhanov et al. 2011](../sources/p/projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Metal artefact reduction

*Also: MAR; metal-artefact reduction; metal artifact reduction*

Methods that reduce metal artefacts, either by replacing the metal trace in the projections or by removing an estimated artefact image from the volume.
[Amirkhanov et al. 2011](../sources/p/projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011.md) [Park et al. 2017](../sources/n/nonlinear-decomposition-ct-metal-artifact-reduction_park_2017.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Metal trace

*Also: metal traces; metal footprint*

The region of each projection covered by metal, found by forward-projecting a metal mask from a first reconstruction.
Metal artefact reduction treats it as void and fills it by interpolation. [Amirkhanov et al. 2011](../sources/p/projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Metamodel

*Also: metamodels; surrogate model; surrogate models; polynomial chaos*

A fast approximation of a slow simulator, fitted to a limited number of its runs. (general definition)
Polynomial-chaos and kriging metamodels cut the simulator runs needed for model-assisted POD and give confidence bands. [Le Gratiet et al. 2016](../sources/m/model-assisted-pod-metamodel-methodology_le-gratiet_2016.md)

Main article: [Probability of detection](../stages/probability-of-detection.md)

### Method performance study

*Also: method performance studies; collaborative study; collaborative studies*

An interlaboratory study in which all participants use one method under validation; it presumes competence and gives no per-laboratory performance. [Eurachem leaflet on ILCs (2024)](../sources/i/ilcs-other-than-pt-leaflet_eurachem_2024.md)

Main article: [Proficiency testing and the scoring of comparisons](../topics/ct-standards-and-verification/proficiency-testing-and-scoring.md)

### Method uncertainty

One of the GPS uncertainty terms, named with correlation, specification, implementation and measurement uncertainty. [Morse et al. 2018b](../sources/t/tolerancing-managing-uncertainty_morse_2018.md) [ISO 17450-2:2012](../sources/i/iso-17450-2-tenets-operators-uncertainties_iso_2012.md)
The record holds the term but not the standard's definition.

Main article: [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md)

### Methods divergence

*Also: method divergence*

The finding that different fitting software, or software and hand gauging, give different results for the same part; a 1988 alert brought it to attention. [Srinivasan et al. 2012](../sources/e/enduring-appeal-ls-fitting_srinivasan_2012.md) [Shakarji & Raffaldi 2004](../sources/c/cmm-software-geometry-uncertainties_shakarji_2004.md)

Main article: [Reference data and testing of fitting software](../stages/fitting-software-reference-data.md)

### Metrological traceability

*Also: traceable; traçabilité métrologique; trazabilidad metrológica; rastreabilidade; Rückführung; Rückführbarkeit; raccordement*

The property of a measurement result that relates it to a reference through a documented, unbroken chain of calibrations, each adding to the uncertainty.
[VIM (JCGM 200)](../sources/v/vim3-vocabulary-metrology_jcgm_2012.md)

Main article: [Traceability and the calibration hierarchy](../topics/uncertainty-and-conformity/traceability-and-calibration-hierarchy.md)

### Metrology information layer

*Also: M-Layer; aspect; aspect identifier*

A proposal to add an identifier of the quantity kind, called an aspect, to every value and unit, with registries of units, scales and conversions. [Kuster 2023](../sources/m/metrology-information-layer_kuster_2023.md)

Main article: [The digital SI: values, units and uncertainty for machines](../topics/digital-quality-infrastructure/digital-si-and-units.md)

### Micro-CMM

*Also: µ-CMM; micro coordinate measuring machine; micro/nano CMM*

A coordinate measuring machine with a very small probe and low contact force, for small parts and features. (general definition)
AIST calibrated a sphere's two-point diameter on one to 21 nm (k = 2). [Kondo 2022](../sources/s/sphere-diameter-calibration-micro-cmm_kondo_2022.md)

Main article: [How reference objects are calibrated](../topics/reference-objects/calibrating-reference-objects.md)

### Microfocus tube

*Also: microfocus; micro-focus; micro-focus tube; micro-focus tubes; microfocus tubes; microfocus source; nanofocus; minifocus; mesofocus; focal-spot class*

An X-ray tube with a focal spot between about 1 and 100 µm; one project lists macro (≥ 1 mm), mini (0.1–1 mm), micro (1–100 µm) and nano (< 1 µm) spots. [Ewert et al. 2021](../sources/f/focal-spot-structured-targets_ewert_2021.md)
Microfocus sources are the usual source in industrial micro-CT. [Sisniega et al. 2014](../sources/t/tasmip-microfocus-spectra_sisniega_2014.md)

Main article: [Focal spot, geometric unsharpness and source stability](../topics/xray-physics-and-material-limits/focal-spot-and-source-stability.md)

### Minimum circumscribed fit

*Also: minimum circumscribed; minimum-circumscribed; minimum circumscribed circle; minimum circumscribed cylinder; smallest circumscribed*

The smallest ideal circle, sphere or cylinder that encloses all measured points. [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Minimum zone

*Also: minimum-zone; MZ; minimum zone method; minimum tolerance zone; 最小領域法*

The narrowest zone of a given shape, such as two parallel planes or two concentric circles, that contains all measured points; its width is the form error. [Shimokawabe et al. 1984](../sources/m/minimum-zone-form-errors-method_shimokawabe_1984.md)
It is found by a Chebyshev fit. [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Mise en pratique

*Also: mise en pratique of the metre; MeP*

Guidance on how the definition of an SI unit is realised in practice; for the metre, by the travel time of light, by interferometry, or by the silicon lattice at the nanoscale. [mise en pratique of the metre](../sources/m/mise-en-pratique-metre_bipm_2026.md)

Main article: [Traceability and the calibration hierarchy](../topics/uncertainty-and-conformity/traceability-and-calibration-hierarchy.md)

### Misrun

*Also: misruns; недолив; incomplete casting*

A casting that is incomplete because the metal did not fill the mould. (general definition)
It is among the defects of aluminium die castings that a Belarusian plant lists with causes. [Chechukha & Sadokha 2024](../sources/h/hpdc-casting-defects-prevention_chechukha_2024.md)

Main article: [Casting defects](../topics/defects-by-material-and-process/casting-defects.md)

### Mixed-integer linear programme

*Also: MILP; mixed-integer linear program; integer programme*

An optimisation problem with a linear objective and constraints in which some variables must be whole numbers. (general definition)
One trajectory paper uses one to certify that a fast greedy choice of projections is close to optimal. [Schneider & Maier 2026](../sources/s/soft-tuy-completeness-projection-selection_schneider_2026.md)

Main article: [Scan planning (stage A)](../stages/A-scan-planning.md)

### Mixed-scale dense network

*Also: MS-D network; MS-D; MSD network; mixed-scale dense convolutional neural network*

A segmentation network whose layers apply dilated convolutions at many scales and connect every feature map to all later ones, so it has few parameters. [Pelt & Sethian 2018](../sources/m/mixed-scale-dense-cnn-image-analysis_pelt_2018.md)

Main article: [Learned segmentation](../stages/learned-segmentation.md)

### Mixture rule

*Also: Bragg additivity*

The attenuation of a compound or mixture taken as the mass-weighted sum of the attenuation of its elements.
It assumes a homogeneous material. [Berger et al. 2010](../sources/x/xcom-photon-cross-sections_berger_2010.md) [Hubbell & Seltzer 2004](../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md)

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)

### Model attribute

*Also: model attributes; non-displayed requirement; non-displayed requirements; 非表示要求事項; атрибуты модели*

A requirement held in a 3D model as data without being shown as an annotation, such as a table of hole positions and tolerances. [Sarakai 2020](../sources/j/jis-b0060-dtpd-development_jama_2020.md) [Kanada 2017](../sources/d/dtpd-3d-drawing-standard_kanada_2017.md)

Main article: [Semantic and presentation PMI](../topics/cad-and-pmi-inputs/semantic-and-presentation-pmi.md)

### Model ensemble

*Also: ensemble; ensembles; ensembling; ensemble of segmentations*

Several independently trained models whose outputs are combined; their spread indicates uncertainty. (general definition)
Ensembling improved the calibration of segmentation networks in one study. [Mehrtash et al. 2020](../sources/c/confidence-calibration-segmentation_mehrtash_2020.md)

Main article: [Segmentation uncertainty and probabilistic labels](../stages/segmentation-uncertainty.md)

### Model-assisted probability of detection

*Also: MAPOD; model-assisted POD*

POD estimated from a simulation of the inspection over sampled flaw sizes and nuisance inputs, instead of from many physical specimens.
One method paper compares four estimators and adds sensitivity indices on the POD curve; it was shown on eddy-current data only. [Le Gratiet et al. 2016](../sources/m/model-assisted-pod-metamodel-methodology_le-gratiet_2016.md)

Main article: [Probability of detection](../stages/probability-of-detection.md)

### Model-based definition

*Also: MBD; model-based; model-based definitions*

Using the annotated 3D model, rather than a drawing, as the authoritative product definition. (general definition)
A study at two suppliers found first-article effort about the same in drawing-based and model-based flows. [Sandia 2018](../sources/m/model-authorized-product-realization_snl_2018.md)

Main article: [Model-based definition: concept and evidence](../topics/cad-and-pmi-inputs/mbd-concept-and-adoption.md)

### Model-based enterprise

*Also: MBE*

An organisation in which annotated 3D models drive design, manufacturing and inspection, linked by a digital thread. (general definition) [Hedberg et al. 2016b](../sources/t/testing-digital-thread_hedberg_2016.md)

Main article: [Model-based definition: concept and evidence](../topics/cad-and-pmi-inputs/mbd-concept-and-adoption.md)

### Model-based iterative reconstruction

*Also: MBIR; statistical reconstruction; statistical image reconstruction; model-based reconstruction*

An iterative reconstruction whose cost holds a model of the measurement physics and noise (for example Poisson counts, spectrum or geometry) plus a regularisation term.
[Elbakri & Fessler 2002](../sources/p/polyenergetic-statistical-reconstruction_elbakri_2002.md) [Pramanik et al. 2025](../sources/l/learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025.md) [Topcicek et al. 2026](../sources/m/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Modifier

*Also: modifiers; specification modifier; size modifier; size modifiers*

A symbol added to a tolerance or size callout that changes what is toleranced or how, such as Ⓔ, Ⓜ, CZ, or a size modifier such as LP or GN. (general definition)
ISO 1101:2017 added several, among them five for associated toleranced features. [Humienny 2020](../sources/g/gps-language-second-native-language_humienny_2020.md) [ISO 14405-1:2025](../sources/i/iso-14405-1-linear-sizes_iso_2025.md)

Main article: [Geometrical tolerances and their modifiers](../topics/tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md)

### Modulation transfer function

*Also: MTF; MTF-10; MTF-50; MTF10; MTF50; ФПМ*

A curve that shows how much contrast an imaging system keeps at each spatial frequency; it is computed as the Fourier transform of the line spread function.
MTF-10 and MTF-50 are the points where it falls to 10 % and 50 %. [Shan et al. 2026](../sources/n/non-uniform-spatial-resolution-xct-mtf_shan_2026.md)

Main article: [Measuring resolution and noise](../stages/resolution-and-noise-measurement.md)

### Monochromatic

*Also: monochromatic beam; monoenergetic; single energy*

X-rays of a single photon energy, as from a synchrotron monochromator or in an idealised simulation; laboratory tubes give a polychromatic beam. (general definition)

Main article: [Beam hardening: physics and artefacts](../topics/xray-physics-and-material-limits/beam-hardening-physics.md)

### Monte Carlo arithmetic

*Also: MCA; random rounding; numerical variability; significant bits*

Running a computation many times with small random perturbations of its rounding, to measure how much its results vary numerically.
One test samples it at full double precision and counts the significant bits of each voxel. [Chatelain et al. 2024](../sources/n/numerical-variability-stability-tests_chatelain_2024.md)

Main article: [Accepting a re-run](../topics/reproducibility-and-archival/accepting-a-re-run.md)

### Monte Carlo dropout

*Also: MC dropout*

Keeping dropout, the random switching-off of network units, active at prediction time and averaging several passes, so that the spread of the outputs estimates the model's uncertainty. [Gal & Ghahramani 2016](../sources/d/dropout-bayesian-approximation_gal_2015.md)

Main article: [Uncertainty of learned stages](../stages/uncertainty-of-learned-stages.md)

### Monte Carlo method

*Also: MCM; propagation of distributions*

Propagating whole probability distributions through a measurement model by drawing many random samples of the inputs and evaluating the model for each; set out in GUM Supplement 1. [GUM Supplement 1 (JCGM 101)](../sources/g/gum-supplement1-monte-carlo_jcgm_2008.md)

Main article: [Simulation-based uncertainty](../stages/simulation-based-uncertainty.md)

### Monte Carlo reconstruction

*Also: MCR*

An uncertainty method that samples the inputs of the reconstruction, such as the scanner geometry, from their uncertainty and reconstructs once per trial.
The result is a distribution of grey values per voxel. [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md)

Main article: [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)

### Monte Carlo simulation

*Also: MC simulation; Monte Carlo photon transport; Monte Carlo transport*

Simulating many single photon paths with random interactions to predict detector signals, including scatter. Codes used include Geant4 (through GATE) and MCNP6.
[Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) [Tisseur et al. 2018](../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md)

Main article: [Scatter estimation and correction](../stages/scatter-estimation-and-correction.md)

### MTConnect

*Also: MTConnect data*

An open standard for reading data from machine tools. (general definition)
In a NIST experiment its identifiers were tied to data items, not to part features, so machine data could not be linked to features automatically. [Hedberg et al. 2022](../sources/r/requirements-design-manufacturing-inspection_hedberg_2022.md)

Main article: [Linking the definition to inspection data](../topics/cad-and-pmi-inputs/definition-to-inspection-links.md)

### Multi-label marching cubes

*Also: multi-material marching cubes; multiple material marching cubes; M3C*

A marching-cubes pass over a volume of labels that extracts the interfaces between regions, including junctions where three or more regions meet. [Chen et al. 2025](../sources/m/material-interface-generation-udf-non-manifold_chen_2025.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Multi-material hole cube

*Also: MM-HC; hole cube*

A calibrated 30 mm cube made of an aluminium half and a titanium half with bore holes, built by PTB for multi-material length tests in CT.
It has also been used to benchmark beam-hardening corrections on lengths. [Reiter et al. 2019](../sources/b/beam-hardening-multi-material-reference_reiter_2018.md)

Main article: [Artefacts for material influence and multi-material parts](../topics/reference-objects/material-influence-artefacts.md)

### Multi-orientation tomography

*Also: multi-orientation CT; multi-pose CT; multi-pose; multi-axis tomography; multi-position CT; multiple orientations; Mehrlagenmessung*

Scanning one object several times in different orientations (poses) and combining the scans, so that regions poorly seen in one scan are seen better in another. [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md)

Main article: [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)

### Multi-resolution pyramid

*Also: image pyramid; multi-resolution registration; pyramid*

Running a registration first on coarse, downsampled copies of the images and then refining it on finer ones. [Avants et al. 2014](../sources/i/itk-image-registration-framework_avants_2014.md)
- In image storage formats such as OME-Zarr, the word names a set of downsampled copies of an image stored side by side, one per resolution level. [Moore et al. 2021](../sources/o/ome-ngff-next-generation_moore_2021.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Multi-sensor coordinate metrology

*Also: multisensor; multi-sensor; multi-sensor fusion; multisensor fusion; Multisensor-Koordinatenmesstechnik*

Measuring one part with several sensors, for example CT, a tactile probe and an optical scanner, and combining their data. (general definition)
One method corrects a dense, less accurate optical data set with sparse, more accurate CMM-type points. [Ding et al. 2020](../sources/g/gp-multisensor-fusion-complex-surfaces_ding_2020.md)

Main article: [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)

### Multi-sphere standard

*Also: multi-sphere standards; multi-sphere artefact; multi-sphere artefacts; multi-sphere object*

A reference object with many calibrated spheres at different positions and heights, so that sphere distances cover the measuring volume. [Zwanenburg et al. 2022](../sources/p/performance-testing-dimensional-xct-systems_zwanenburg_2022.md)
Ceramic, aluminium and glass-ceramic versions were made for CT geometry determination. [Neuschaefer-Rube 2022](../sources/a/advanct-final-publishable-report_euramet_2021.md)

Main article: [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../topics/reference-objects/sphere-based-length-standards.md)

### Multi-step method

*Also: four-orientation method; multi-step*

Calibrating a 2D artefact by measuring it in several rotated orientations, so that errors of the instrument and of the artefact can be separated. A tungsten–aluminium grid plate was measured in four orientations 90° apart. [Kajima et al. 2014](../sources/d/detector-distortion-reference-xct_kajima_2014.md)

Main article: [How reference objects are calibrated](../topics/reference-objects/calibrating-reference-objects.md)

### Multiple characteristics

*Also: multiple characteristic; multiple actuals; n places*

Identical characteristics at several locations defined once, for example "4 places". [EN 9102:2024](../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md)
FAI lists them one by one or as a minimum and maximum, with any nonconforming one separate. [9102 forms (IAQG 2020)](../sources/a/as9102-forms_iaqg_2020.md)

Main article: [Measuring and recording results in first article inspection](../topics/first-article-inspection/fai-measurement-and-results.md)

### Multiple measurements approach

*Also: multiple-measurements approach; method A; EUCoM method A*

Finding the uncertainty from repeated measurements of the actual part in several orientations, with calibrated simple standards for scale and probing errors. [EUCoM consortium 2022](../sources/e/eucom-final-publishable-report_euramet_2022.md)
One CT study applied it with five orientations and a sphere standard. [Zanini et al. 2021](../sources/u/uncertainty-xct-am-dimensional_zanini_2021.md)

Main article: [Experimental uncertainty routes](../stages/experimental-uncertainty-routes.md)

### Mutual information

*Also: MI; normalised mutual information; normalized mutual information; NMI; Mattes mutual information*

A similarity measure that is high when the grey values of one image predict those of the other, even if the two show the same material with different values. (general definition)
CT sources use it to register volumes at two energies, rotated rescans, scans at two resolutions, and a CAD model to radiographs. [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md) [Valtchanov et al. 2025](../sources/g/gas-turbine-blade-3d2d-registration-ct_valtchanov_2025.md)

Main article: [Registration (stage L)](../stages/L-registration.md)
