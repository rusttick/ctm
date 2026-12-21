[Home](../README.md) › [Glossary](README.md) › B

# Glossary: B

### B-rep

*Also: boundary representation; exact B-rep; exact geometry*

A CAD model that describes a solid by its exact bounding faces, edges and vertices, each face carrying a mathematical surface. (general definition)
Semantic GD&T in STEP AP242 is meant only for exact B-rep geometry, not for tessellated geometry. [CAx Implementor Forum 2024](../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md)

Main article: [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md)

### Back-projection

*Also: backprojection; back-projector; back-projects; back-projected*

The operation that spreads each measured projection value back along its ray through the volume; it is the counterpart of forward projection. (general definition)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Backup

*Also: backups; back-up; archive and backup*

A periodic copy of live data, kept for restoring them after a failure or disaster.
Data-integrity guidance separates it from an archive, which is protected long-term storage of complete records for the whole retention period. [WHO TRS 1033 Annex 4](../sources/w/who-data-integrity-guideline_who_2021.md) [MHRA 2018](../sources/g/gxp-data-integrity-guidance_mhra_2018.md)

Main article: [Archiving quality and measurement records](../topics/reproducibility-and-archival/quality-and-measurement-record-archiving.md)

### Bad pixel

*Also: bad pixels; dead pixel; defective pixel; defective pixels; bad-pixel correction; 坏像素校正*

A detector pixel whose response is faulty or missing.
Bad-pixel correction is part of the detector calibration, with dark and gain correction, that one practice paper places before the original image is stored. [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md)

Main article: [Projection correction (stage B)](../stages/B-projection-correction.md)

### BagIt

*Also: bag; bags; BagIt bag; RFC 8493*

A file-layout convention for storing and moving any digital content: a "bag" holds a payload directory and manifests that list a checksum for every file, and is valid when every checksum verifies. [RFC 8493 (BagIt)](../sources/b/bagit-packaging-format_kunze_2018.md)

Main article: [Preservation metadata, packaging and fixity](../topics/reproducibility-and-archival/preservation-metadata-packaging-and-fixity.md)

### Ball bar

*Also: ball bars; Kugelstab; ボールバー; two-sphere phantom; two-ball phantom*

A rigid bar carrying two spheres a known distance apart, used to test length measurement. (general definition)
A review lists a ball bar measured in eight orientations among CT performance-evaluation artefacts. [Muralikrishnan et al. 2021a](../sources/b/b89-4-23-tests-geometry-errors-xct_muralikrishnan_2021.md)

Main article: [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../topics/reference-objects/sphere-based-length-standards.md)

### Ball grid array

*Also: BGA; BGAs; land grid array; LGA; column grid array; CGA*

An electronic package soldered to a board through an array of solder balls (or columns) underneath it, so the joints are hidden from view. (general definition)
Voids in these joints are inspected by X-ray; CT separates stacked layers that 2D X-ray cannot. [Ghaffarian 2012](../sources/0-9/3d-xray-ct-bga-cga-workmanship-defects_ghaffarian_2012.md)

Main article: [Electronics assembly defects](../topics/defects-by-material-and-process/electronics-assembly-defects.md)

### Ball plate

*Also: ball plates; Kugelplatte; step ball plate; 台阶球板标准器; piatto con sfere*

A flat plate carrying a grid of spheres whose centre positions are calibrated. (general definition)
In one CT test a ball plate covered seven measuring positions with one move. [Moroni & Petrò 2016](../sources/t/threshold-performance-verification-ct_moroni_2016.md)

Main article: [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](../topics/reference-objects/sphere-based-length-standards.md)

### Ballooned drawing

*Also: ballooned drawings; ballooning; ballooned document; ballooned documents; balloon number; balloon numbers; numbered drawing; バルーン文書; Positionsnummern*

A drawing, purchase order or digital product definition on which every characteristic carries a unique sequential number, the "balloon", that the first-article report refers to. [EN 9102:2024](../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md)

Main article: [First article records and reports](../topics/first-article-inspection/fai-records-and-reports.md)

### Baseline part number

*Also: baseline part; ベースラインとなる部品番号*

The configuration that passed the previous first article inspection, against which a partial FAI is made. [EN 9102:2024](../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md)

Main article: [When first article inspection is required](../topics/first-article-inspection/fai-triggers-and-repeats.md)

### Basic qualification

*Also: Basisqualifizierung; basic software qualification*

In a draft German guideline, the test of basic functions and physical correctness that X-ray simulation software must pass before it may be used to find CT measurement uncertainty. [VDI/VDE 2630-2.2 (draft)](../sources/v/vdi-vde-2630-2-2-simulation-software-draft_vdi_2026.md)

Main article: [Task-specific uncertainty and test-process suitability for CT](../topics/ct-standards-and-verification/ct-task-specific-uncertainty-standards.md)

### Basic spatial resolution

*Also: SRb; iSRb; interpolated basic spatial resolution; Basisortsauflösung; базовое пространственное разрешение*

A radiography measure of detector or image sharpness, about the effective pixel size; total unsharpness is twice its value. [Ewert & Zscherpel 2014](../sources/d/digital-radiography-minimum-requirements_ewert_2014.md)
It is read from a duplex-wire indicator. [ISO 19232-5](../sources/i/iso-19232-5-duplex-wire-unsharpness_iso_2018.md)

Main article: [X-ray detector physics](../topics/xray-physics-and-material-limits/xray-detector-physics.md)

### Bayesian inference

*Also: Bayesian approach; Bayesian methods; Bayesian evaluation; Bayesian statistics; Bayes' theorem; prior; prior distribution; posterior; posterior distribution; Bayessche Theorie*

Updating a prior probability distribution of a quantity with measured data, through Bayes' theorem, to a posterior distribution from which estimate and uncertainty are read. (general definition)
In conformity assessment the prior can come from production data. [Pendrill 2014](../sources/u/uncertainty-decision-making-conformity_pendrill_2014.md) [JCGM 106](../sources/u/uncertainty-conformity-assessment_jcgm_2012.md)

Main article: [Monte Carlo, multivariate and Bayesian evaluation](../topics/uncertainty-and-conformity/monte-carlo-and-bayesian-evaluation.md)

### Bayesian reconstruction

*Also: posterior variance; posterior mean*

A reconstruction that returns a probability distribution for the volume instead of a single estimate, usually as a mean and a variance per voxel.
The variance says how uncertain each grey value is. [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) [Khoeiniha et al. (about 2025)](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md)

Main article: [Uncertainty of the surface position](../stages/surface-position-uncertainty.md)

### Beam hardening

*Also: BH; Strahlaufhärtung; durcissement de faisceau; ужесточение спектра; ужесточение пучка; 射线硬化; 射束硬化; 線質硬化; endurecimiento del haz; indurimento del fascio; pengerasan alang*

In a polychromatic X-ray beam the mean photon energy rises along the path through material, because low-energy photons are absorbed first.
The reconstruction then shows streaks and cupping, and measured edges shift. [Glinz et al. 2022](../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md) [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md)

Main article: [Beam hardening: physics and artefacts](../topics/xray-physics-and-material-limits/beam-hardening-physics.md)

### Beam stop array

*Also: BSA; beam-stop array; beam hole array*

Small absorbers placed in the beam so that scatter can be measured at sparse points behind them and interpolated in between. [Mason et al. 2018](../sources/p/polyenergetic-scatter-model-fusion-cbct_mason_2018.md)

Main article: [Scatter estimation and correction](../stages/scatter-estimation-and-correction.md)

### Beam-hardening correction

*Also: BHC*

A correction for beam hardening, for example a polynomial applied to the data with coefficients tuned to the case.
Too little or too much correction changes the edge offset of measured features. [Tan et al. 2014](../sources/b/beam-hardening-errors-ct-dimensional-simulation_tan_2014.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Beam-hardening linearisation

*Also: linearisation; linearization; BH linearisation; single-material linearisation*

A correction that maps the measured attenuation of a polychromatic beam, which grows less than linearly with thickness, onto a straight line.
Single-material, step-wedge multi-material and segmentation-based variants exist. [Ahmed & Song 2018](../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md) [Cao 2019](../sources/b/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.md)

Main article: [Projection correction (stage B)](../stages/B-projection-correction.md)

### Beer-Lambert law

*Also: Beer–Lambert law; Beer-Lambert; log transform; minus-log*

The law that X-ray intensity falls exponentially with the attenuation along the path, so the logarithm of the normalised intensity gives the attenuation summed along the ray.
For a polychromatic beam the relation between this value and thickness is not linear. [Ahmed & Song 2018](../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md)

Main article: [Projection correction (stage B)](../stages/B-projection-correction.md)

### Best-fit alignment

*Also: best fit; best-fit; best-fit registration; Best-Fit-Ausrichtung*

Aligning measured data to the CAD model by minimising the distances between all measured points and the nominal surface, rather than through datum features. (general definition)
The research found no source that compares best-fit with datum-based alignment on CT data.

Main article: [Datum and best-fit alignment](../stages/datum-and-best-fit-alignment.md)

### Betatron

A circular electron accelerator used as a source of MeV X-rays. (general definition)
A dual-energy feasibility study used betatron data with 7.5 and 4 MeV end points. [Gilbert et al. 2025](../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md)

Main article: [High-energy (MeV) CT](../topics/xray-physics-and-material-limits/high-energy-mev-ct.md)

### Bhattacharyya coefficient

*Also: Bhattacharyya*

A measure of how much two probability distributions overlap, from 0 (no overlap) to 1 (identical). (general definition)
One random-walker method derives its edge weights from it; a photon-counting study uses it to state how far iron and copper overlap. [Drees et al. 2022](../sources/n/noise-model-aware-random-walker-segmentation_drees_2022.md) [Shibuya et al. 2025](../sources/p/photon-counting-ct-element-discrimination-cdte_shibuya_2025.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Bias

*Also: systematic deviation; systematic deviations; systematic error; residual bias*

The part of a measurement error that stays the same, on average, when the measurement is repeated. (general definition)
The CT guideline VDI/VDE 2630-2.1 adds an uncorrected systematic deviation to the expanded uncertainty instead of correcting it. [VDI/VDE 2630-2.1](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md)

Main article: [Experimental uncertainty routes](../stages/experimental-uncertainty-routes.md)

### BigTIFF

*Also: Big TIFF*

The 64-bit-offset variant of TIFF for files beyond 4 GB: header version 43 instead of 42 and larger directory entries. [Library of Congress: BigTIFF](../sources/b/bigtiff-format-description_loc_2024.md)

Main article: [TIFF stacks, BigTIFF and OME-TIFF](../topics/ct-data-formats/tiff-stacks.md)

### Bilateral filter

*Also: bilateral; bilateral filtering*

A smoothing filter for images, compared with Gaussian, median and non-local-means filters in one porosity study. [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md)
The research holds no description of how it works.

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Bill of characteristics

*Also: BoC; bills of characteristics*

The list of characteristics an inspection plan must verify, with designators, identifiers, links to features, datums and tolerances. [Huang et al. 2016](../sources/q/qif-end-to-end-demo-imts_huang_2016.md)

Main article: [Characteristic lists and DMIS](../topics/cad-and-pmi-inputs/characteristic-lists-and-dmis.md)

### Bimodal energy model

*Also: two-energy model; bimodal-energy model*

A beam-hardening model that represents the polychromatic beam by two energies, with three parameters. [Ahmed & Song 2018](../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md)
One learned workflow estimates these parameters from a projection value and the path length. [Rahman et al. 2023](../sources/d/deep-learning-workflow-accelerated-industrial-xct_rahman_2023.md)

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)

### Binarisation

*Also: binarization; бинаризация; image binarisation*

Turning a grey or colour image into black and white, as a first step in reading scanned drawings. [Molchanova 2015](../sources/a/adaptive-binarisation-technical-drawings_molchanova_2015.md)

Main article: [Extracting requirements from drawings](../topics/cad-and-pmi-inputs/drawing-requirement-extraction.md)

### Binning

*Also: hardware binning; pixel binning*

Adding the signals of neighbouring detector pixels into one larger pixel. (general definition)
One data set used 2×2 binning for an effective pixel of 149.6 µm. [Der Sarkissian et al. 2019](../sources/c/cone-beam-ct-walnut-data-collection_dersarkissian_2019.md)

Main article: [Acquisition metadata for CT metrology](../topics/ct-data-formats/ct-acquisition-metadata.md)

### Bit depth

*Also: bits allocated; bits stored; bit-depth conversion; ADC bit depth; разрядность АЦП*

The number of bits used per stored value, for example 8, 16 or 32. (general definition)
A practice paper asks that the original radiograph be kept at full bit depth. [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md)

Main article: [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md)

### Bitwise reproducibility

*Also: bit-wise reproducibility; bitwise-reproducible; bit-identical; bit-for-bit; bit-for-bit identical; BFB; bitwise identical*

Getting exactly the same bits in a result when the same computation runs on another platform.
In iterative solvers, rounding and the order of parallel sums usually prevent it. [Mukunoki et al. 2021](../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md)

Main article: [Floating-point results across platforms](../topics/reproducibility-and-archival/floating-point-reproducibility.md)

### Blind deconvolution

*Also: blind PSF estimation*

Deconvolution in which the blur kernel is not known beforehand and is estimated from the data themselves.
It has been used for a scatter kernel in projections and for the 3D point spread function of a volume. [Xie & Yan 2016](../sources/s/scatter-correction-regularized-deconvolution-cbct_xie_2016.md) [Song et al. 2022](../sources/v/volume-deconvolution-measured-psf-ct-calcification_song_2022.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Blistering

*Also: blister; blisters; bloating; フクレ; 膨れ*

A local swelling of a surface or layer over trapped gas or vapour. (general definition)
In powder injection moulding, inadequate or too-fast debinding causes bloating, blistering and cracks. [González-Gutiérrez et al. 2012](../sources/p/pim-metal-ceramic-parts_gonzalez-gutierrez_2012.md) [Arakawa & Ohashi 1997](../sources/d/debinding-powder-compacts-xct_arakawa_1997.md)

Main article: [Powder metallurgy and sintering defects](../topics/defects-by-material-and-process/powder-metallurgy-and-sintering-defects.md)

### Blockchain

*Also: ledger; ledgers; distributed ledger; permissioned ledger; smart contract; smart contracts*

A shared, append-only record kept by several parties, in which each block is bound to the one before by a hash. (general definition)
One design keeps inspection records of serial-numbered parts on a permissioned ledger, with the images stored elsewhere and bound by their hash. [Hafez et al. 2026](../sources/b/bladechain-engine-blade-inspection-traceability_hafez_2026.md)

Main article: [Provenance and integrity of result records](../stages/result-record-provenance-and-integrity.md)

### Blosc

*Also: Blosc2; meta-compressor*

A meta-compressor that splits a chunk into blocks, applies filters such as shuffle, and hands each block to an inner codec. [Blosc2 format description](../sources/b/blosc2-chunk-format_blosc_2026.md)

Main article: [Compression codecs inside CT formats](../topics/ct-data-formats/compression-codecs.md)

### Blow hole

*Also: blow holes; blowhole; blowholes; ブローホール*

A gas cavity in a casting; in die castings, gas or vaporised release agent caught by fast injection, near-spherical with smooth walls.
On sections of aluminium die castings its outline had a lower fractal dimension than shrinkage porosity. [Hangai et al. 2006](../sources/p/pore-defects-die-casting-fractal_hangai_2006.md)

Main article: [Casting defects](../topics/defects-by-material-and-process/casting-defects.md)

### Bootstrap

*Also: bootstrapping; bootstrapped; bootstrap confidence band*

Estimating the spread of a result by recomputing it many times on data resampled with replacement. (general definition)
CT studies use it for confidence bands on POD curves and intervals on Dice scores. [Kim et al. 2019b](../sources/x/xct-pod-am-defects-signal-response_kim_2019.md) [Era et al. 2024](../sources/p/promptable-defect-segmentation-sam-lam-xct_era_2023.md)

Main article: [Probability of detection](../stages/probability-of-detection.md)

### Bootstrappable build

*Also: bootstrappable builds; full-source bootstrap; binary seed; trusting-trust attack*

Building a whole software system from source, starting from a very small opaque binary "seed", so that little unverifiable code remains at the root.
One distribution reduced its seed from about 250 MiB to a few hundred bytes. [Courtès 2023](../sources/s/secure-supply-chain-guix_courtes_2023.md)

Main article: [Reproducible builds](../topics/reproducibility-and-archival/reproducible-builds.md)

### Branch and bound

*Also: branch-and-bound*

In Go-ICP, a search that splits the space of rotations and translations into ever smaller cubes and discards every cube whose error bound shows it cannot hold the best alignment. [Yang et al. 2016](../sources/g/go-icp-global-optimal-registration_yang_2016.md)

Main article: [Point-set registration: ICP and global methods](../stages/point-set-registration.md)

### Bremsstrahlung

*Also: braking radiation*

X-rays produced when electrons slow down in the tube target; they form the continuous part of the spectrum, up to the tube voltage. [Ahmed & Song 2018](../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md) [Lifton & Malcolm 2021](../sources/x/xray-spectrum-qde-bezier-estimation_lifton_2021.md)

Main article: [X-ray tubes and spectrum models](../topics/xray-physics-and-material-limits/xray-tubes-and-spectrum-models.md)

### Bubble

*Also: bubbles; air bubble; air bubbles; 気泡*

A gas-filled cavity enclosed in glass, a polymer or a potting compound. (general definition)
Optical-glass tolerances treat bubbles and inclusions as one category of bulk imperfection; NASA limits bubbles in potting by diameter. [ISO 10110-18](../sources/i/iso-10110-7-18-optical-imperfections_iso_2017.md) [NASA-STD-8739.1B](../sources/n/nasa-std-87391b-polymeric-application-electronics_nasa_2016.md)

Main article: [Glass, ceramic and coating defects](../topics/defects-by-material-and-process/glass-ceramic-and-coating-defects.md)

### Build anomaly

*Also: build anomalies; witness line; witness lines; laminar defect; laminar defects*

An irregularity seen on a part during or after an additive build, recorded on visual inspection before blasting.
MSFC-STD-3716 lists witness lines, unusual discolouration, laminar defects (cracks, tears), separation from supports and geometric distortion. [MSFC-STD-3716](../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md)

Main article: [Additive manufacturing defects](../topics/defects-by-material-and-process/additive-manufacturing-defects.md)

### Build environment

*Also: build environments; reproducibility in space; reproducibility in time; rebuildability; rebuildable*

All the components and variables, at exact versions, needed to build a piece of software. It is reproducible "in space" if it can be obtained on another machine, and "in time" if that does not decay. [Malka et al. 2024](../sources/b/build-environments-space-time_malka_2024.md)
"Rebuildable" means only that a build succeeds, not that its output is identical. [Malka et al. 2025](../sources/f/functional-package-reproducible-scale_malka_2025.md)

Main article: [Build environments, package managers and containers](../topics/reproducibility-and-archival/build-environments-and-containers.md)

### Build provenance

*Also: SLSA; SLSA provenance; SLSA build levels; Supply-chain Levels for Software Artifacts; provenance attestation*

A signed record that a build platform produced given artefacts by executing a stated build definition with stated inputs. SLSA defines its format and grades builds in levels L0 to L3. [SLSA v1.2](../sources/s/slsa-build-provenance-v12_openssf_2025.md)

Main article: [Software supply-chain attestation](../topics/reproducibility-and-archival/supply-chain-attestation.md)

### Build record

*Also: build records; hardware production report; hardware production reports; HPR*

The record of how one additively made item was built and checked. (general definition)
In space powder-bed fusion it is the hardware production report: fabrication procedure, witness-specimen and NDT results, shop traveller, nonconformance and waiver references. [ECSS-Q-ST-70-80C](../sources/e/ecss-q-st-70-80c-metallic-pbf-space_ecss_2021.md)

Main article: [Additive manufacturing data and build records](../topics/report-formats/additive-manufacturing-data-records.md)

### Bundle adjustment

A calibration in which the geometry of every view and the 3D positions of the markers are optimised together, so that predicted marker images match measured ones.
The marker positions need not be known precisely beforehand. [Ladikos & Wein 2012](../sources/g/geometric-calibration-bundle-adjustment-cbct_ladikos_2012.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Burr

*Also: burrs; exit burr; entrance burr; ばり; 出口ばり; 入口ばり; 冲压件毛刺*

Unwanted material left projecting at an edge after cutting, machining or stamping. (general definition)
In face milling, burrs are classed by place relative to tool motion and, for exit burrs, by cross-section shapes that reflect deformation or fracture. [Hashimura & Dornfeld 1999](../sources/b/burr-classification-face-milling_hashimura_1999.md)

Main article: [Sheet forming and machining defects](../topics/defects-by-material-and-process/sheet-forming-and-machining-defects.md)
