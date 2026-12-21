[Home](../README.md) › [Glossary](README.md) › V

# Glossary: V

### Validation

A term with several senses in the record:
- for a production process, showing by objective evidence that it consistently makes conforming product: see [process validation](p.md#process-validation) and [installation, operational and performance qualification](i.md#installation-operational-and-performance-qualification);
- for product data, values written into an exchange file so that the receiver can confirm the data survived translation: see [validation property](v.md#validation-property);
- for a simulation model or measurement software, checking it against its intended use: see [Simulation, virtual instruments and software validation](../topics/uncertainty-and-conformity/simulation-and-virtual-experiments.md);
- for an uncertainty evaluation, checking and documenting it with a checklist, as the German guide DKD-L 13-2 does: see [Laboratory uncertainty guides and top-down evaluation](../topics/uncertainty-and-conformity/laboratory-guides-and-top-down-uncertainty.md).
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

Main article: [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md)

### Validation property

*Also: validation properties; geometric validation properties; tessellated validation properties; PMI validation properties*

A value such as volume, area, centroid or an annotation count written into an exchange file, so the receiver can recompute it and confirm the data survived translation. [CAx Implementor Forum 2023a](../sources/r/rp-geometric-validation-properties_caxif_2024.md)

Main article: [Validating translations and archiving CAD](../topics/cad-and-pmi-inputs/cad-translation-validation-and-archiving.md)

### Value representation

*Also: VR; value representations; value multiplicity; VM; implicit VR; explicit VR; 隐式VR; 显式VR*

The data type of a DICOM attribute (for example text, integer, decimal or sequence); value multiplicity is how many values it holds. [Leinenbach et al. 2026](../sources/d/diconde-asset-administration-shell_leinenbach_2026.md)
In implicit-VR files the type is left out and taken from the dictionary. [Li et al. 2017](../sources/d/diconde-file-construction-dcmtk_li_2017.md)

Main article: [DICONDE and DICOM](../topics/ct-data-formats/diconde-and-dicom.md)

### Variables data

*Also: variables; variable data; attribute data; attributes; 変数データ; 属性データ*

Variables data are measured values; attribute data, as the aerospace FAI standard defines them, are conform or not-conform judgements. [EN 9102:2024](../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md)
Aerospace FAI records toleranced characteristics as variables data to the tolerance's decimals, and attributes only where no variables method exists. [SJAC 9102C draft](../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md)

Main article: [Measuring and recording results in first article inspection](../topics/first-article-inspection/fai-measurement-and-results.md)

### Variational autoencoder

*Also: VAE; conditional variational autoencoder; conditional VAE*

In the probabilistic U-Net, a conditional variational autoencoder supplies a low-dimensional random code; each sample of the code gives one plausible segmentation. [Kohl et al. 2018](../sources/p/probabilistic-unet-ambiguous-segmentation_kohl_2018.md)
The research holds no further description.

Main article: [Segmentation uncertainty and probabilistic labels](../stages/segmentation-uncertainty.md)

### Variational Bayes

*Also: variational Bayesian; variational Bayesian approach; VBA*

Approximating a posterior distribution by the closest member of a simpler family, found by optimisation instead of sampling. (general definition)
One CT thesis uses it to reconstruct a volume together with a variance per voxel. [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md)

Main article: [Reconstruction uncertainty and reproducibility](../stages/reconstruction-uncertainty-and-reproducibility.md)

### Vector drawing

*Also: vector drawings; vector PDF; digital PDF drawing*

A drawing stored as lines and text objects, such as a CAD-exported PDF, DXF or SVG, whose text can be read without character recognition. [Villena Toro et al. 2023](../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md)

Main article: [Engineering drawings as an input](../topics/cad-and-pmi-inputs/engineering-drawings-as-input.md)

### Vector geometry

*Also: vector form; vector geometries*

A description of scan geometry by four 3D vectors per projection: source position, detector centre and the two pixel axes, 12 numbers per view.
It can express detector tilt, shift and any trajectory. [van Aarle et al. 2016](../sources/a/astra-toolbox-fast-flexible_vanaarle_2016.md) [Graetz (Dittmann) 2021](../sources/c/cone-beam-autocalibration-vector-geometry_graetz_2021.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Veiling glare

*Also: detector glare; glare; Hinterleuchten; back-illumination*

Light spreading inside the scintillator that adds signal beyond the directly hit pixels; one study measured it separately from scatter. [Lifton et al. 2025](../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md)

Main article: [Scatter estimation and correction](../stages/scatter-estimation-and-correction.md)

### Verifiable credential

*Also: verifiable credentials; VC; VCs; verifiable presentation*

A W3C data model for tamper-evident claims that an issuer makes about a subject, which a holder keeps and a verifier checks. [VC Data Model 2.0 (W3C)](../sources/v/verifiable-credentials-data-model-2-0_w3c_2025.md)

Main article: [Signatures, seals and time stamps for quality documents](../topics/digital-quality-infrastructure/signatures-seals-and-time-stamps.md)

### Verification control document

*Also: VCD; VCDs; verification matrix*

A space-project document that lists each requirement with its verification method and points to the evidence and the close-out status. [ECSS-E-ST-10-02C](../sources/e/ecss-e-st-10-02c-rev1-verification_ecss_2018.md)

Main article: [Record and document requirements by sector](../topics/report-formats/sector-record-requirements.md)

### Verification of measuring instruments

*Also: verification of a measuring instrument; поверка; verification certificate; verification certificates; свидетельство о поверке; constat de vérification; verification report; verification reports; notice of unfitness; извещение о непригодности; 检定*

Checking whether a measuring instrument meets its metrological requirements, such as maximum permissible errors, with a conforms-or-not result. (general definition)
French company metrology records it in a verification report; Russian legal metrology records it first in a federal registry. [NF X07-011](../sources/n/nf-x07-011-verification-report-measuring-means_afnor_1994.md) [Order No. 2510](../sources/v/verification-procedure-certificate-content-order-2510_minpromtorg_2020.md)

Main article: [Records, reports and certificates](../topics/report-formats/inspection-records-reports-and-certificates.md)

### Verification operator

*Also: verification operators; opérateur de vérification*

The set of operations a measurement actually performs to check a GPS specification, as against the specification operator that states its meaning. [ISO 17450-2:2012](../sources/i/iso-17450-2-tenets-operators-uncertainties_iso_2012.md)
ISO 5459 leaves the verification operator for datums out of scope. [ISO 5459:2024](../sources/i/iso-5459-datums-datum-systems_iso_2024.md)

Main article: [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md)

### Virtual CMM

*Also: virtual coordinate measuring machine; virtual CMMs; virtual CT*

A simulation of a coordinate measuring machine, or of a CT system, that repeats a measurement many times with sampled errors to give its task-specific uncertainty.
ISO/TS 15530-4 sets requirements for such software. [ISO/TS 15530-4:2008](../sources/i/iso-ts-15530-4-simulation_iso_2008.md)

Main article: [Simulation-based uncertainty](../stages/simulation-based-uncertainty.md)

### Virtual condition

*Also: virtual size; virtual sizes; maximum material virtual size; least material virtual size; MMVS; MMVC; virtual boundary; 最大実体実効状態*

The fixed boundary formed by a feature's maximum (or least) material size combined with its geometrical tolerance; material requirements are read against it. (general definition)
ISO 2692:2021 allows this virtual size to be indicated directly. [ISO 2692:2021](../sources/i/iso-2692-mmr-lmr-rpr_iso_2021.md) [Suzuki & Koike 2018](../sources/m/mmr-explanation_suzuki_2018.md)

Main article: [Geometrical tolerances and their modifiers](../topics/tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md)

### Virtual dataset

*Also: VDS; virtual datasets; HDF5 virtual dataset*

An HDF5 dataset that maps pieces of other datasets, possibly in other files, without copying them. [HDF5 format specification](../sources/h/hdf5-file-format-specification-4_hdfgroup_2026.md)
One converter builds NXtomo files this way. [Payno et al. 2022](../sources/n/nxtomo-esrf-tomography-processing_payno_2022.md)

Main article: [HDF5, NeXus and Data Exchange](../topics/ct-data-formats/hdf5-nexus-and-data-exchange.md)

### Virtual experiment

*Also: virtual experiments*

A numerical model that produces simulated data mimicking a real measurement; with Monte Carlo it can, under conditions, give a GUM-compliant uncertainty. [Wübbeler et al. 2022](../sources/g/gum-compliant-virtual-experiments_wubbeler_2022.md) [Hughes et al. 2025](../sources/j/jcgm101-compliant-virtual-experiments_hughes_2025.md)

Main article: [Simulation-based uncertainty](../stages/simulation-based-uncertainty.md)

### Virtual machine

*Also: virtual machines; virtualisation; virtualization; hypervisor; paravirtualisation*

A software imitation of a computer on which an operating system runs. In virtualisation, guest and host share an instruction set so most instructions run natively; in emulation each is translated. [Rosenthal 2015](../sources/e/emulation-virtualization-preservation_rosenthal_2015.md)

Main article: [Migration, emulation and virtualisation](../topics/reproducibility-and-archival/migration-and-emulation.md)

### Void

*Also: voids; volume deficit; volume deficits; Volumendefizit; ボイド; 空洞*

An empty space inside a part; in castings the guidelines call gas and shrinkage porosity together volume deficits. (general definition)
In composites, void content is measured by CT or by acid digestion. [BDG P 202](../sources/b/bdg-p202-volume-deficits-castings-2d_bdg_2010.md) [Elkolali et al. 2022](../sources/v/void-content-cfrp-destructive-nondestructive_elkolali_2022.md)

Main article: [Pore and void measures](../stages/pore-and-void-measures.md)

### Volume fraction

*Also: volume fractions; phase fraction; phase fractions*

The share of a volume, or of one voxel, taken by one material or phase. (general definition)
A mixture model reads phase fractions from the histogram; dual-energy decomposition gives one per material and voxel. [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md) [Ding et al. 2018a](../sources/i/image-domain-multi-material-decomposition-dect_ding_2017.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Volume shrinkage

*Also: shrinkage*

The loss of volume when a mesh is smoothed, so that the smoothed part is smaller than the original. [Chen et al. 2022](../sources/m/mesh-denoising-geometric-learning-survey_chen_2022.md)

Main article: [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md)

### Voronoi diagram

*Also: Voronoi diagrams; nearest-neighbour Voronoi diagram; furthest-neighbour Voronoi diagram*

A division of space into cells, one per point, holding the places closer to that point than to any other (or, furthest-neighbour, further). (general definition)
The centre of a constrained least-squares inscribed or circumscribed circle or sphere lies on it. [Shakarji & Srinivasan 2018](../sources/c/constrained-ls-circles-spheres-algorithms_shakarji_2018.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Voxel

A volume element: one cell of the regular 3D grid of a CT volume, holding one grey value (general definition).

Main article: [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md)

### Voxel size

*Also: voxel spacing; calibrated voxel size*

The edge length of a voxel in length units; it scales every length measured in the volume (general definition).

Main article: [Scale correction (stage G)](../stages/G-scale-correction.md)
