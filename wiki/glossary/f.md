[Home](../README.md) › [Glossary](README.md) › F

# Glossary: F

### Fatigue

*Also: fatigue life; fatigue strength; high-cycle fatigue; HCF; cyclic strength*

Damage and eventual fracture of a material under repeated loading below its static strength. (general definition)
Pores act as starting points, so CT-measured pore size, shape and depth are used to predict fatigue life. [Moon et al. 2021](../sources/p/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.md) [Palchoudhary et al. 2024](../sources/m/multiscale-probabilistic-hcf-process-pores_palchoudhary_2024.md)

Main article: [Defect criticality and acceptance](../stages/defect-criticality-and-acceptance.md)

### FDK algorithm

*Also: FDK; Feldkamp-Davis-Kress; Feldkamp–Davis–Kress; Feldkamp algorithm*

The analytical reconstruction for circular cone-beam scans: a filtered back-projection with a fixed filter and weights.
Because the data are incomplete away from the central plane, it leaves a position-dependent geometric deviation. [Xue et al. 2014](../sources/f/fdk-geometric-deviation-cone-beam-measurement_xue_2014.md) [Lagerwerf et al. 2020](../sources/n/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Feature descriptor

*Also: feature descriptors; FPFH; FPFH features; feature correspondences*

A short numeric signature computed for each point from its neighbourhood, used to propose matching points between two scans without a starting alignment. (general definition)
Two global methods take their correspondences from FPFH descriptors; the research holds no description of FPFH. [Zhou et al. 2016](../sources/f/fast-global-registration_zhou_2016.md) [Yang et al. 2021](../sources/t/teaser-certifiable-point-cloud-registration_yang_2020.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Feature of size

*Also: features of size; Größenmaßelement*

A feature with a size that can be measured between opposite points, such as a cylinder, a sphere or two parallel opposite planes. (general definition)
ISO 14405-1 defines which kinds of size can be specified for it. [ISO 14405-1:2025](../sources/i/iso-14405-1-linear-sizes_iso_2025.md)

Main article: [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md)

### Fibre length distribution

*Also: FLD; fibre length distributions; fibre orientation distribution; FOD*

The spread of fibre lengths in a short-fibre composite, usually given with the distribution of fibre directions.
Tracking single fibres in CT yields both for far more fibres than counting by hand. [Martulli et al. 2025](../sources/f/fibre-length-orientation-automated-microct-sfrp_martulli_2025.md)

Main article: [Fibre orientation and length](../stages/fibre-orientation-and-length.md)

### Fibre orientation tensor

*Also: orientation tensor; orientation tensors; second-order orientation tensor*

A matrix that summarises the directions of the fibres in a region; texture-based methods build it by averaging local structure tensors.
In one study its diagonal values barely changed between 1 and 3 µm voxels. [Salaberger et al. 2015](../sources/f/fibre-orientation-accuracy-xct_salaberger_2015.md) [Utu & Utu 2026](../sources/f/fibre-architecture-digital-twins-sfrp-review_utu_2026.md)

Main article: [Fibre orientation and length](../stages/fibre-orientation-and-length.md)

### Fibre-reinforced polymer

*Also: FRP; fibre composite; fibre composites; CFRP; GFRP; carbon-fibre reinforced polymer; glass-fibre reinforced polymer; short-fibre reinforced polymer; SFRP*

A plastic stiffened by embedded glass or carbon fibres, either short fibres in moulded parts or long fibres in laminates. (general definition)
CT measures its fibre orientation and length and its void content. [Utu & Utu 2026](../sources/f/fibre-architecture-digital-twins-sfrp-review_utu_2026.md) [Mehdikhani et al. 2019a](../sources/v/void-dataset-cfrp-microct_mehdikhani_2019.md)

Main article: [Fibre orientation and length](../stages/fibre-orientation-and-length.md)

### Fiducial

*Also: fiducials; fiducial marker; fiducial markers; landmark; landmarks*

A marker or feature that can be located in both data sets and is used for point-based registration. (general definition)
One framework predicts the registration error anywhere from the fiducial positions and their localisation noise. [Potier et al. 2021](../sources/r/registration-error-estimation-framework-correlative_potier_2021.md)

Main article: [Uncertainty of a registration](../stages/registration-uncertainty.md)

### Fiducial localisation error

*Also: FLE; fiducial localization error*

The error in locating each fiducial in its image or point set.
In one framework it may differ by direction (anisotropic) and from fiducial to fiducial. [Potier et al. 2021](../sources/r/registration-error-estimation-framework-correlative_potier_2021.md)

Main article: [Uncertainty of a registration](../stages/registration-uncertainty.md)

### Fill fraction

*Also: volume fill fraction; fill fractions*

The share of the volume around a grid node that a voxelised structure fills; one method draws a smooth boundary where it equals 50 %. [Huff & Poovathingal 2026](../sources/c/consistent-interface-reconstruction-fill-fractions_huff_2026.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Filtered back-projection

*Also: FBP; filtered backprojection; filtered back-projections*

An analytical reconstruction: each projection is filtered and then back-projected through the volume. [Lagerwerf et al. 2020](../sources/n/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.md) [Bussy 2024](../sources/c/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### First article inspection

*Also: FAI; first-article inspection; first article inspection report; FAIR; first-article report*

A complete check of the first part made by a new or changed process against every requirement of its design, recorded in a report. (general definition)
In aerospace the report is made of three forms: part identity, materials and processes, and a table of characteristics with results. [IAQG 2020](../sources/a/as9102-forms_iaqg_2020.md)

Main article: [First article inspection](../topics/first-article-inspection/README.md)

### Flat-field correction

*Also: flat field; flat fields; flat-field; gain correction; gain-offset correction; two-point flat field; blank scan; white field; Hellfeld- und Dunkelbildkorrektur; correction de champ plat*

Division of each projection by an image taken without the object (the flat field or blank scan), after subtracting the dark field, so that differences between pixels cancel.
The two-point form assumes a straight-line response per pixel; extensions fit a full response curve. [Croton et al. 2018](../sources/p/pixelwise-response-correction-ring-artifact_croton_2018.md) [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md)

Main article: [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md)

### Flatness

*Also: flatness tolerance*

How far a surface departs from a perfect plane: the gap between two parallel planes that hold all its points. (general definition)
ISO 1101 defines it among the form tolerances. [ISO 1101:2017](../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Flying edges

*Also: discrete flying edges*

An iso-surface extraction filter in [VTK](../software/vtk.md), with a discrete variant for label volumes.
The research holds no description of how it works.

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Focal spot

*Also: focal-spot; focal spot size*

The small area on the X-ray tube target where the X-rays are produced. (general definition)
Its size blurs the projections, and thermal drift moves it during a scan. [Karimi et al. 2022](../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md) [de Oliveira et al. 2014](../sources/t/thermal-drift-geometric-errors-ct_deoliveira_2014.md)

Main article: [Projection correction (stage B)](../stages/B-projection-correction.md)

### Form error

*Also: form errors; form deviation; Formabweichung; form characteristic*

How far a measured feature departs from its ideal shape, as for straightness, flatness, roundness or cylindricity. (general definition)
Its value depends on the fitting criterion; one paper states that least squares overestimates it compared with minimum zone. [Ravindra et al. 2007](../sources/m/minimum-zone-cylindricity-cmm-data_ravindra_2007.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Forward projection

*Also: forward projector; projector; projectors; reprojection; forward-projects; forward-projected*

Computing the projections that a given volume would produce in a given geometry; iterative reconstruction compares them with the measured ones. (general definition)
Model-based methods depend on the projector's form and on whether it is matched to the back-projector. [Topcicek et al. 2026](../sources/m/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.md) [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Foundation model

*Also: foundation models; Segment Anything Model; Segment Anything; SAM; SAM3D; promptable segmentation*

A large pretrained network used without retraining. The Segment Anything Model segments a 2D image from prompts such as points or lines drawn by a user.
Sources use it slice by slice on CT and MRI volumes and on CT slices of printed metal parts. [Chan et al. 2024](../sources/s/sam3d-zero-shot-3d-segmentation_chan_2024.md) [Era et al. 2024](../sources/p/promptable-defect-segmentation-sam-lam-xct_era_2023.md)

Main article: [Learned segmentation](../stages/learned-segmentation.md)

### Fracture mechanics

*Also: fracture-mechanics; damage tolerance; damage-tolerance analysis; fitness-for-service*

The study of how cracks grow and when they cause failure, used to set the largest flaw a part may contain. (general definition)
NASA-STD-5009C assumes reliably detectable crack sizes as initial flaws in damage-tolerance analysis; procedures such as BS 7910 and API 579 were not found in open form. [NASA-STD-5009C](../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md)

Main article: [Defect criticality and acceptance](../stages/defect-criticality-and-acceptance.md)
