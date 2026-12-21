[Home](../README.md) › [Glossary](README.md) › G

# Glossary: G

### Gauge block

*Also: gauge blocks; Endmaß*

A block with two flat, parallel faces a calibrated distance apart, used as a length standard. (general definition)
In CT its usable length is limited because the beam crosses the whole block; sphere gauges avoid this. [Kowaluk & Ratajczyk 2015](../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md)

Main article: [How the CT acceptance test designs differ](../topics/ct-standards-and-verification/ct-acceptance-test-designs-compared.md)

### Gauging zone

*Also: gauging zones; inflation factor*

A zone of the same shape and datum constraints as a tolerance zone but of variable width, inflated from zero until it holds the toleranced feature; one paper proposes its final width as the measurand. [Frizza & Balsamo 2024](../sources/m/measurand-iso-gps-verification_frizza_2024.md)

Main article: [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md)

### Gauss-Newton method

*Also: Gauss-Newton; Gauss–Newton*

An iterative method for nonlinear least squares that solves a linearised problem at each step. (general definition)
An NPL report uses it, with stable parametrisations, to fit circles, spheres, cylinders and cones. [Forbes 1991](../sources/l/least-squares-best-fit-geometric-elements_forbes_1989.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Gaussian filter

*Also: Gaussian smoothing; Gaussian filtering; Gaussian profile filter; ISO 16610-21*

A filter whose weights fall off as a Gaussian curve; the term is used in two senses.
- Volume smoothing: each value is replaced by a weighted mean of its neighbours. (general definition) Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)
- Surface-texture filter of ISO 16610-21 (successor of ISO 11562): it separates roughness from waviness and form in a measured profile. [Pang et al. 2025](../sources/s/ssa-roughness-profile-separation_pang_2025.md) Main article: [ISO 16610 profile and surface filters](../stages/iso-16610-filters.md)

### Gaussian mixture model

*Also: GMM; blurred interface mixture model; BIMM*

A statistical model that describes the grey values of a volume as a sum of Gaussian distributions, one per material.
The blurred interface mixture model adds terms for voxels on blurred interfaces between materials. [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md)
In point-set registration, coherent point drift places a Gaussian on each point of one set and fits the mixture to the other set. [Myronenko & Song 2010](../sources/c/coherent-point-drift-registration_myronenko_2010.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Gaussian process

*Also: GP; Gaussian process regression; kriging*

A probabilistic model of an unknown function, set by a mean and a covariance kernel.
Used to interpolate or reconstruct, it gives an estimate (the posterior mean) and a posterior variance at every point. [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md)

Main article: [Interpolation and sampling (stage H)](../stages/H-interpolation.md)

### General tolerance

*Also: general tolerances; general specification; general geometrical specification; general size specification; Allgemeintoleranzen; 普通公差*

A default tolerance that applies to every feature or dimension without a tolerance of its own, usually called up in or near the title block. [ISO 22081:2021](../sources/i/iso-22081-general-geometrical-size-specifications_iso_2021.md) [Steger et al. 2025](../sources/0-9/3d-implicit-general-tolerances-din2769_steger_2025.md)
ISO 22081 defines the kinds but gives no values; national standards such as DIN 2769 supply them. [DIN 2769:2023](../sources/d/din-2769-general-tolerances_din_2023.md)

Main article: [General tolerances](../topics/tolerancing-gdt-gps/general-tolerances.md)

### Generalized ICP

*Also: GICP; generalised ICP; plane-to-plane ICP; plane-to-plane*

A probabilistic form of iterative closest point in which every point carries a covariance that models the locally flat surface around it, taken from its neighbours.
Residuals are weighted by these covariances; point-to-point and point-to-plane ICP become special cases. [Segal et al. 2009](../sources/g/generalized-icp_segal_2009.md)

Main article: [Point-set registration: ICP and global methods](../stages/point-set-registration.md)

### Generative adversarial network

*Also: GAN; GANs; adversarial network; EDSRGAN; CycleGAN*

A type of neural network used for super-resolution and artefact reduction. [Amirian et al. 2024](../sources/a/artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024.md)
One source notes that it recovers realistic-looking texture but may add texture that is not in the object. [Wang et al. 2019](../sources/s/super-resolution-micro-ct-deeprock-edsrgan_wang_2019.md) The research holds no description of its structure.

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Geometric dimensioning and tolerancing

*Also: GD&T; geometrical tolerancing*

The system of symbols and rules on drawings or models that limits the size, form, orientation and location of features, usually relative to datums. (general definition)

Main article: [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md)

### Geometric magnification

*Also: magnification; geometrical magnification; magnification ratio*

The ratio of source-to-detector distance to source-to-object distance. (general definition)
The voxel size is the detector pixel size divided by it. [Ferrucci & Ametova 2021](../sources/t/traceability-dimensional-xct-review_ferrucci_2021.md)

Main article: [Scale correction (stage G)](../stages/G-scale-correction.md)

### Geometric unsharpness

*Also: penumbra; Ug; focal-spot blur*

Blur of edges in a projection because the focal spot is not a point; it grows with spot size and magnification.
No spot blur occurs when the spot is smaller than P/(M − 1), with P the pixel size and M the magnification. [Schromm et al. 2024](../sources/r/riveted-joints-xct-challenges_schromm_2024.md) [International Atomic Energy Agency 2015](../sources/d/digital-industrial-radiology-training-guidelines_iaea_2015.md)

Main article: [Focal spot, geometric unsharpness and source stability](../topics/xray-physics-and-material-limits/focal-spot-and-source-stability.md)

### Geometrical product specifications

*Also: GPS; ISO GPS; GPS&V; Geometrische Produktspezifikation; 产品几何技术规范; 製品の幾何特性仕様; 제품의 형상 명세; Specyfikacje Geometrii Wyrobów; Geometrické špecifikácie výrobkov; Especificación Geométrica de Producto y Verificación*

The ISO system of standards, from ISO/TC 213, for stating and verifying the size, form, orientation, location and surface texture of workpieces. [ISO 14638:2015](../sources/i/iso-14638-gps-matrix-model_iso_2015.md) [Takamasu 2010](../sources/g/gps-international-standardisation-trends_takamasu_2010.md)
Its American counterpart is ASME Y14.5 GD&T.

Main article: [The ISO GPS system and its concepts](../topics/tolerancing-gdt-gps/gps-system-and-concepts.md)

### Geometry

A term with several senses in the record:
- in CT acquisition, the positions and orientations of source, rotation axis and detector: see [geometry calibration](g.md#geometry-calibration), [stage C (geometry calibration)](../stages/C-geometry-calibration.md) and [Describing projection geometry in files](../topics/ct-data-formats/projection-geometry-conventions.md);
- in tolerancing, the form, orientation and location of a part's features as stated by [geometrical product specifications](g.md#geometrical-product-specifications) and geometrical tolerances: see [Geometrical tolerances and their modifiers](../topics/tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md).
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

### Geometry calibration

*Also: geometric calibration; geometrical calibration*

Determining the positions and orientations of the source, rotation axis and detector of a CT system, from images of reference objects or by direct measurement. [Ferrucci et al. 2015](../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### GeoSpelling

A French-origin model of geometrical specification whose concepts (skin model, operators, operations, characteristics) were adopted into ISO 17450; a 2015 paper gives it a procedural syntax. [Ballu et al. 2015](../sources/f/formal-language-geospelling_ballu_2015.md)

Main article: [Formal semantics and proposed tolerancing languages](../topics/tolerancing-gdt-gps/tolerance-semantics-and-languages.md)

### Glass ceramic

*Also: glass ceramics; glass-ceramic; Zerodur; Clearceram; Robax; zero-expansion glass ceramic*

A glass partly crystallised so that its thermal expansion is close to zero. (general definition)
Zerodur and Clearceram line scales shrank by about 0.16–0.23 ppm a year over two years. [Takahashi 2011](../sources/l/long-term-stability-glass-ceramic-scales_takahashi_2011.md)

Main article: [Materials and stability of reference objects](../topics/reference-objects/artefact-materials-and-stability.md)

### Global asset identifier

*Also: globalAssetId; specificAssetId; specific asset identifier*

The identifier of the asset an asset administration shell describes, recommended as a web address in the identification-link format; specific identifiers such as serial numbers can be added. [AAS metamodel (IDTA-01001)](../sources/a/aas-metamodel-idta-01001_idta_2026.md)

Main article: [Asset administration shell and digital product passports](../topics/digital-quality-infrastructure/asset-administration-shell-and-product-passports.md)

### Global registration

*Also: global alignment; global method; global methods*

Registration that does not need a starting alignment near the answer: it searches the whole space of poses, or starts from feature correspondences. [Yang et al. 2016](../sources/g/go-icp-global-optimal-registration_yang_2016.md) [Zhou et al. 2016](../sources/f/fast-global-registration_zhou_2016.md)

Main article: [Point-set registration: ICP and global methods](../stages/point-set-registration.md)

### Global risk

*Also: global consumer's risk; global producer's risk; 全局风险; 글로벌 리스크; ryzyko ogólne*

The probability of a wrong decision averaged over a population of items, using the spread of the production process; it contrasts with the specific risk for one measured item. [JCGM 106](../sources/u/uncertainty-conformity-assessment_jcgm_2012.md)

Main article: [Conformity decisions across many characteristics](../stages/conformity-decisions-many-characteristics.md)

### Global threshold

*Also: global thresholding; threshold*

One grey value used for the whole volume to separate material from background; surface points lie where the grey value crosses it.
ISO50 and Otsu are global thresholds. [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Good-practice certificate

*Also: good-practice certificates; good-practice DCC; GP DCC; Expertenbericht; DKD expert report*

A digital calibration certificate restricted to an agreed structure and agreed tags for one kind of calibration, so that software can interpret it. [DKD-E 4-3](../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md)
German expert reports define them for gauge blocks, resistors, temperature and humidity, and pressure.

Main article: [Good-practice certificates and the refType vocabulary](../topics/digital-quality-infrastructure/good-practice-certificates-and-reftypes.md)

### Government quality assurance representative

*Also: GQAR; GQARs; government quality assurance representatives*

The customer government's representative who oversees a defence supplier's quality assurance and witnesses inspections. (general definition)
NATO final-inspection rules require telling the GQAR when an inspection device fails recalibration. [ČOS 051673 (AQAP-2131)](../sources/a/aqap-2131-final-inspection-test-cos-051673_uos_2021.md)

Main article: [Record and document requirements by sector](../topics/report-formats/sector-record-requirements.md)

### GPS matrix

*Also: GPS matrix model; matrix model; chain link; chain links; GPS Masterplan*

The framework of ISO 14638 that sorts GPS standards by geometrical property and by chain link (A to G), showing the scope of each and how they relate. [ISO 14638:2015](../sources/i/iso-14638-gps-matrix-model_iso_2015.md)

Main article: [The ISO GPS system and its concepts](../topics/tolerancing-gdt-gps/gps-system-and-concepts.md)

### Gradient maximum along the normal

*Also: gradient-maximum method; gradient-normal-profile maximum*

A way of placing a surface point: starting from an initial surface, the point moves along the surface normal to where the grey-value gradient is largest.
[Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md) [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Graph cut

*Also: graph cuts; min-cut/max-flow; min-cut max-flow; minimum cut; graph-cut*

A segmentation that writes the task as an energy, a cost per voxel and label plus a cost between neighbours with different labels, and finds the best labelling as a minimum cut of a graph.
Multi-label versions exist; solvers differ in speed and memory. [Jensen et al. 2022](../sources/m/min-cut-max-flow-algorithms-review-vision_jensen_2022.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Graphics processing unit

*Also: GPU; GPUs; graphics card*

A processor with many parallel cores, built for graphics and widely used for numerical computing. (general definition)
A preservation review describes faithful emulation of a recent GPU as infeasible. [Rosenthal 2015](../sources/e/emulation-virtualization-preservation_rosenthal_2015.md)

Main article: [Non-determinism in GPUs and learned components](../topics/reproducibility-and-archival/gpu-and-machine-learning-non-determinism.md)

### Grating interferometry

*Also: Talbot–Lau interferometer; Talbot–Lau; grating interferometer*

Phase-contrast imaging with gratings in the beam (Talbot–Lau set-up), giving phase and dark-field signals beside attenuation.
Around titanium pins in polyamide it showed the least streaking of the modes compared, at lower resolution. [Glinz et al. 2022](../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md)

Main article: [Metal and multi-material effects](../topics/xray-physics-and-material-limits/metal-and-multi-material-effects.md)

### Gravity-centre algorithm

*Also: gravity centre*

One of three ways of extracting surface points in a published classification, beside marching cubes and the gradient maximum along the normal.
The research did not read a description of how it works. [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Green part

*Also: green parts; green compact; brown part; brown parts; powder compact; 粉末成形体*

A pressed or moulded powder part before sintering; after debinding it is called a brown part. (general definition)
Density non-uniformity in green compacts and cracks from debinding are the defects that CT studies of such parts addressed. [González-Gutiérrez et al. 2012](../sources/p/pim-metal-ceramic-parts_gonzalez-gutierrez_2012.md) [Ohashi & Arakawa 1995](../sources/d/density-distribution-powder-compacts-xct_ohashi_1995.md)

Main article: [Powder metallurgy and sintering defects](../topics/defects-by-material-and-process/powder-metallurgy-and-sintering-defects.md)

### Grey value

*Also: gray value; grey level*

The number stored in one voxel of a reconstructed CT volume; it rises with the X-ray attenuation of the material there (general definition).

Main article: [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md)

### Guard band

*Also: guard bands; guarded acceptance; guarded rejection; Schutzabstand; ochranné pásmo; защитная полоса; 保护带; 보호대역; pasmo ochronne; zona de seguridad; bandas de guarda; banda di guardia*

A margin by which the acceptance limit is moved away from the tolerance limit to lower the risk of a wrong decision; it is often set equal to the expanded uncertainty. [ILAC-G8](../sources/d/decision-rules-statements-conformity_ilac_2019.md)

Main article: [Statements of conformity and guard bands in practice](../topics/uncertainty-and-conformity/statements-of-conformity-in-practice.md)

### Guide to the expression of uncertainty in measurement

*Also: GUM; JCGM 100; GUM uncertainty framework*

The base document of uncertainty evaluation: it defines the measurement model, Type A and Type B evaluation, the law of propagation of uncertainty and the expanded uncertainty. [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md)

Main article: [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md)
