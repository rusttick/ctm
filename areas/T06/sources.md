### fibre-orientation-accuracy-xct_salaberger_2015
- cite: Salaberger, D.; Hine, P.J.; Jerabek, M.; Kastner, J. (2015). Assessment of accuracy of fibre orientation measurement using X-ray computed tomography. 20th Int. Conf. on Composite Materials (ICCM-20), Copenhagen, session 6-02. doi:10.5281/zenodo.15445628
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-SA-4.0 (Zenodo deposit)
- read-copy: https://zenodo.org/records/15445628/files/paper-1213-4.pdf (Zenodo author deposit; library/fibre-orientation-accuracy-xct_salaberger_2015.pdf/.txt)
- found: 2026-11-12 WebSearch "fibre orientation X-ray computed tomography structure tensor short fibre composites"
- areas: T06 (also P0-09 fibre artefact gap)
- stages: O
- data-levels: D2-D3
- summary: Accuracy of individual-fibre extraction and the second-order orientation tensor for glass-fibre PP (30 wt %) from lab micro-CT.
  Ground truth: manual cylinder fits to every fibre in small cut-outs, compared with automatic extraction at 1, 2 and 3 um voxel size; error classes are separated fibres, wrongly connected fibres, lost short fibres.
  Second part: orientation tensors through a 2 mm moulded sheet (21 depth positions) compared with polishing, plasma etching and light-optical ellipse fitting.
- concepts: individual-fibre tracking, fibre start/end points, second-order orientation tensor, orientation degree OD = (lambda_max - 1/3) * 3/2, core-shell structure, correct-fibre-fraction accuracy
- inputs/outputs: in: reconstructed volume (voxel 1-3 um); out: per-fibre start/end points, length, tensor components, tensor ellipsoids
- materials/conditions: PP + 30 wt % glass fibre, 12.5 um fibre diameter, 80 kV, 1700 projections, voxel 1/2/3 um, injection-moulded
- reported-results: fraction of correctly extracted fibres 97.2 / 93.7 / 76.9 % at 1 / 2 / 3 um; tensor diagonal values nearly independent of voxel size in this range; CT vs sectioning mean-tensor deviations below 0.007 (attributed)
- stated-limitations: length distribution more resolution-sensitive than orientation; 3 um blurs touching fibres; ground truth built by manual fits; only one material system
- implementations-mentioned: in-house analysis tool (iAnalyse, not open-source as far as stated); a commercial package used for ground-truth cylinder fits (fact only)
- follow-up: Salaberger 2011 (fibre length/orientation from CT, Int. Polym. Process.); Pinter 2018 NDT&E Int. (comparison of orientation algorithms, ScienceDirect, not read)

### model-assisted-pod-metamodel-methodology_le-gratiet_2016
- cite: Le Gratiet, L.; Iooss, B.; Blatman, G.; Browne, T.; Cordeiro, S.; Goursaud, B. (2016). Model Assisted Probability of Detection curves: new statistical tools and progressive methodology. J. Nondestruct. Eval. 36:8. doi:10.1007/s10921-016-0387-z (arXiv:1601.05914)
- lang: en
- type: preprint (of a journal article)
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/1601.05914 (arXiv preprint; library/model-assisted-pod-metamodel-methodology_le-gratiet_2016.pdf/.txt)
- found: 2026-11-12 WebSearch "model-assisted probability of detection computed tomography simulation"
- areas: T06 (also T01 simulation-based uncertainty, P0-06)
- stages: O, P, Q
- data-levels: any (technique-agnostic; demonstrated on simulated eddy-current data; applicable to simulated-CT signal or hit/miss outputs at D2-D3)
- summary: Generic model-assisted POD (MAPOD) procedure: identify the influential inputs of the NDT model, sample the input space (Monte Carlo or Sobol' sequences), run the simulator, and build POD(a) from the continuous signal response against a decision threshold.
  Compares the classical Berens linear signal-response model, a binomial-Berens variant without the normality assumption, and two metamodel routes (polynomial chaos, kriging) that cut the number of simulator runs and give confidence bands from kriging variance.
  Adds variance-based (Sobol') sensitivity indices on the POD curve itself, to rank which inputs drive detection.
- concepts: MAPOD; signal-response (a-hat versus a) vs hit/miss; Berens model; binomial-Berens; polynomial chaos; kriging / Gaussian-process metamodel; Sobol' indices; a90 and a90/95
- inputs/outputs: in: simulator with defect size a and nuisance inputs X, decision threshold; out: POD(a), confidence bound, a90/a90/95, input sensitivity indices
- materials/conditions: eddy-current testing numerical data (one example, a90 about 0.30 mm, a90/95 about 0.31-0.32 mm across the four estimators)
- reported-results: the four estimators give a90 about 0.30-0.305 mm and a90/95 between 0.305 and 0.32 mm on the example (attributed)
- stated-limitations: Berens method rests on linearity and normal-residual hypotheses; method shown only on eddy current
- follow-up: Berens 1988 (signal-response POD); MIL-HDBK-1823A (held as PD, see log leads); Georgiou 2006 HSE RR454 (not read)

### volumetric-segmentation-am-defects-3d-unet_wong_2021
- cite: Wong, V.W.H.; Ferguson, M.; Law, K.H.; Lee, Y.-T.T.; Witherell, P. (2021). Automatic Volumetric Segmentation of Additive Manufacturing Defects with 3D U-Net. arXiv:2101.08993 (AAAI Spring Symposium 2020 paper)
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2101.08993 (arXiv preprint; library/volumetric-segmentation-am-defects-3d-unet_wong_2021.pdf/.txt)
- found: 2026-11-12 WebSearch "pore segmentation industrial CT deep learning porosity additive manufacturing"
- areas: T06
- stages: O (J)
- data-levels: D2-D3
- summary: Pore and defect voxel classification in XCT volumes of AM cylinders with three 3D U-Net variants (batch-norm, group-norm, residual symmetric) on 128^3 patches with 32-voxel stride.
  Labels come from classical Bernsen local-contrast thresholding of median- and non-local-means-filtered volumes (public dataset of four specimens by Kim et al.); defect-labelled training from three specimens, validation on one.
  Notes that medical-imaging 3D CNNs transfer but AM defects are small, irregular and sparse (0.37-19 % porosity).
- concepts: voxel-wise defect segmentation, 3D U-Net, group normalisation, Bernsen local thresholding as label generator, mean IoU, patch inference
- inputs/outputs: in: 8-bit XCT volume patches; out: binary defect mask
- materials/conditions: four AM cylindrical specimens with process-parameter-induced defects, porosity 0.37 / 1.01 / 11.01 / 19.28 %; GPU Tesla T4, 2000 iterations
- reported-results: mean IoU 0.863 / 0.881 / 0.884 for the three variants; training time 6.6 / 14.0 / 20.0 h (attributed)
- stated-limitations: errors on regions with very few voxels; labels inherit thresholding errors; single dataset
- training-data: three labelled volumes (about 6.5e8 voxels each), labels from threshold segmentation; public dataset by Kim et al. 2019 (cited, not located here)
- implementations-mentioned: public 3D U-Net implementation (Wolny 2019); no code released by authors stated
- follow-up: Kim et al. 2017 (porosity dataset, local-contrast threshold; potential duplicate with T02/T03 Smith 2023 pipeline)

### porosity-measurements-am-process-control_slotwinski_2014
- cite: Slotwinski, J.A.; Garboczi, E.J.; Hebenstreit, K.M. (2014). Porosity Measurements and Analysis for Metal Additive Manufacturing Process Control. J. Res. Natl. Inst. Stand. Technol. 119:494-528. doi:10.6028/jres.119.019
- lang: en
- type: journal
- tier: T1
- copyright: PD (NIST authors; one co-author university-affiliated, treat as FR if in doubt)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=915141 (NIST-hosted publisher version; library/porosity-measurements-am-process-control_slotwinski_2014.pdf/.txt)
- found: 2026-11-12 WebSearch "Kim Moylan Garboczi Slotwinski ... NIST pore"
- areas: T06 (also P0-09 porosity reference samples)
- stages: O
- data-levels: D2-D3
- summary: Builds sixteen CoCr DMLS disks with graded porosity, then measures bulk porosity three ways (mass/volume, Archimedes, micro-CT of cut-out cylinders at about 0.8 and 2.4-2.5 um voxels) for an ultrasonic wave-speed porosity sensor study.
  The CT part uses a single global grey-level threshold chosen visually (stated as subjective), then 3D image analysis: percolation ("burning") test of the pore space, pore labelling with a 27-voxel minimum pore volume to exclude noise, and voxel-based finite-element elastic moduli of the segmented volume.
  Discusses why CT, Archimedes and mass/volume disagree (surface-open pores, pore detectability, subjective threshold).
- concepts: porosity by thresholding; pore percolation / burning algorithm; minimum pore size in voxels; Archimedes vs CT comparison; connected vs isolated pores; image-based finite elements
- inputs/outputs: in: reconstructed 16-bit slices; out: porosity fraction (with 1 sigma error), pore count and size, percolated fraction, effective elastic moduli
- materials/conditions: CoCr (EOS M270 DMLS), porosity levels from near zero to tens of percent; two voxel sizes on the same samples
- reported-results: pore count about 1400 (high resolution) vs about 8100 (low resolution) on one sample with isolated pores; about 93 % of the pore volume in one percolating cluster in a high-porosity sample at both resolutions; in two low-porosity cylinders CT gave zero while other methods gave about 1-2 % (attributed, indicates a lower detectability limit)
- stated-limitations: no single ground truth for porosity; CT threshold subjective; CT layers thinner than the melted layer; cone-beam end slices discarded
- follow-up: Kim, Moylan, Garboczi, Slotwinski (2017) Addit. Manuf. 17:23-38, doi:10.1016/j.addma.2017.06.011 (CoCr pore structure by XCT, ScienceDirect; NIST dataset page nist.gov "CoCr AM XCT data"); percolation burning algorithm ref [28] in the paper

### pod-ls-pod-nasa-special-nde_koshti_2021
- cite: Koshti, A.; Parker, P.A.; Forsyth, D.S.; Suits, M.W.; Walker, J.L.; Prosser, W.H. (2021). Guidebook for Limited Sample Probability of Detection (LS-POD) Demonstration for Signal-Response Nondestructive Evaluation (NDE) Methods. NASA/TM-20210018515 (NESC-TI-20-01545), corrected copy, July 2021.
- lang: en
- type: report
- tier: T1
- copyright: PD (NASA)
- read-copy: https://ntrs.nasa.gov/api/citations/20210018515/downloads/20210018515_corrected.pdf (NASA NTRS; library/pod-ls-pod-nasa-special-nde_koshti_2021.pdf/.txt)
- found: 2026-11-12 WebSearch "ntrs.nasa.gov probability of detection NDE reliability additive manufacturing computed tomography"
- areas: T06 (also P0-06, P0-10 NASA-STD-5009C)
- stages: O, P
- data-levels: any (signal-response NDE output; for CT the signal would have to be a scalar per flaw, e.g. a contrast or defect-indicator value, from D2-D3)
- summary: Procedure that demonstrates 90/95 POD for a single target flaw size with a small flaw sample, assuming a signal-response (a-hat) relation that increases with flaw size.
  Inputs: signal measurements from roughly 10-30 flawed specimens (flaws near the target size) and 40-60 unflawed measurements; the method estimates the decision threshold that gives 90/95 POD and one giving 1/95 probability of false call (POF) via tabulated k1 factors (Appendices C, D).
  Includes checks (distribution assumption, increasing-response, signal-saturation, test-flaw and sample-size limits), noise monitoring in field use, and an analytical and simulation comparison with MIL-HDBK-1823A (Appendix E).
- concepts: limited-sample POD; point-estimate POD; decision threshold; 90/95 POD; probability of false calls (POF); unflawed measurement distribution; target flaw size; signal-response vs hit/miss; k1 tolerance factors
- inputs/outputs: in: flaw signals, unflawed (noise) signals, target flaw size; out: decision threshold and pass/fail of the 90/95 POD demonstration at that size, POF limit
- materials/conditions: generic; examples ultrasonic and eddy current (raised-head fastener, MIL-HDBK-1823A example 1)
- reported-results: Appendix B reproduces the MIL-HDBK-1823A example and shows simulated POD limits versus sample size (attributed; no CT example)
- stated-limitations: restricted to signal-response methods; assesses only one flaw size; not for hit/miss-only methods
- follow-up: MIL-HDBK-1823A (Appendix G example); NASA-STD-5009 definitions; NASA/TM-20220013822 (NESC POD study); NTRS 20160005251 (consistent POD practices)

### pod-nasa-nde-standard-study_nesc_2022
- cite: NASA Engineering and Safety Center (2022). Guidance on the design and analysis of a NASA Standard NDE probability of detection study (NESC-TI-21-01657). NASA/TM-20220013822, September 2022.
- lang: en
- type: report
- tier: T1
- copyright: PD (NASA)
- read-copy: https://ntrs.nasa.gov/api/citations/20220013822/downloads/20220013822.pdf (NASA NTRS; library/pod-nasa-nde-standard-study_nesc_2022.pdf/.txt)
- found: 2026-11-12 WebSearch "ntrs.nasa.gov probability of detection NDE reliability additive manufacturing computed tomography"
- areas: T06 (also P0-06 POD review, P0-10 NASA-STD-5009C / P0-13)
- stages: O, P
- data-levels: any (study-design and statistics guidance for signal-response and hit/miss outputs)
- summary: How to design and analyse a "Standard NDE" POD study that demonstrates 90/95 detection of a flaw size for fracture-critical hardware: method specification, specimen characteristics, statistical flaw-size design, inspector sampling (fully crossed design, about 10 inspectors), independent flaw characterisation, and per-inspector a90/95 estimation with false-positive probability.
  Recommends numbers of flaws per MIL-HDBK-1823A (40 for signal-response, 60 for hit/miss) and gives worked examples of logistic hit/miss and signal-response analyses, with alternatives to the k1-factor approach in Appendix D.
  States that CT can characterise some flaws non-destructively as ground truth (so specimens can be reused), but cracks may need proof loading to open them, which changes their as-inspected condition.
- concepts: standard NDE flaw size; a90/95; per-inspector logistic model; hit/miss versus signal-response; decision threshold and left censoring; probability of false positive; independent flaw characterisation; fully crossed inspector design
- inputs/outputs: in: inspection calls or signals per flaw and inspector, independently measured flaw sizes; out: a90, a90/95 per inspector, estimated standard NDE flaw size, POF
- materials/conditions: generic fracture-critical metallic hardware; examples synthetic (one inspired by the MIL-HDBK-1823A example 1)
- reported-results: study-design recommendations (flaw counts, inspectors) as stated; no CT-specific POD numbers
- stated-limitations: independent flaw characterisation can dominate study cost; destructive characterisation precludes specimen reuse
- follow-up: Annis et al. 2012 (hit/miss POD, cited in the report); MIL-HDBK-1823A (Appendix G example)

### fibre-segmentation-unidirectional-beds-fcn_siqueira_2021
- cite: de Siqueira, A.F.; Ushizima, D.M.; van der Walt, S.J. (2021). A reusable pipeline for large-scale fiber segmentation on unidirectional fiber beds using fully convolutional neural networks. arXiv:2101.04823
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv; code stated to be under a permissive licence)
- read-copy: https://arxiv.org/pdf/2101.04823 (arXiv preprint; library/fibre-segmentation-unidirectional-beds-fcn_siqueira_2021.pdf/.txt)
- found: 2026-11-12 WebSearch "arxiv individual fibre segmentation 3D X-ray CT fibre length orientation"
- areas: T06
- stages: O (J)
- data-levels: D2-D3
- summary: Segments individual fibres in cross-section slices of unidirectional ceramic-composite fibre beds (about 5000-6200 fibres per stack, fibre radius about 6.4 um, 13-20 px diameter) with four fully convolutional networks (2D and 3D U-Net, 2D and 3D Tiramisu), trained on the semi-supervised segmentation published with the dataset.
  Compares predictions with that reference by Dice and Matthews coefficients over twelve large datasets (about 140 GB); notes that in some cases the networks separate fibres the reference misses.
- concepts: fibre bed segmentation; U-Net; Tiramisu (FC-DenseNet); Dice and Matthews coefficients; per-slice vs 3D networks; fibre detection at bed edges
- inputs/outputs: in: reconstructed slice stacks of fibre beds; out: binary fibre masks (individual-fibre instance separation by post-processing not covered)
- materials/conditions: SiC-type ceramic-matrix composite precursor fibre beds; data acquired at a synchrotron beamline (out-of-scope source type; the method is image-based and applies to any volume with resolved fibre cross-sections, note for transfer to lab micro-CT where fibres are about 13-20 px across)
- reported-results: Dice and Matthews above 92.28 +/- 9.65 %, up to 98.42 +/- 0.03 %, relative to the semi-supervised reference (attributed); 2D U-Net trained fastest (about 7.7 h) and gave the best accuracy for three of five samples
- stated-limitations: reference labels are themselves algorithmic; reconstructions of different samples differ; unidirectional fibre beds only
- training-data: slices from two samples with reference segmentations from the dataset authors; labels from semi-supervised connected-region and neighbouring-slice rules
- implementations-mentioned: open-source pipeline released by the authors (permissive licence stated; repository not read); datasets on the Materials Data Facility
- follow-up: Larson et al. fibre-bed datasets (Materials Data Facility); Emerson et al. 2017 individual fibre segmentation for UD composites (ScienceDirect, blocked)

### multiscale-probabilistic-hcf-process-pores_palchoudhary_2024
- cite: Palchoudhary, A.; Ovalle, C.; Maurel, V.; Kerfriden, P. (2024). A multi-scale probabilistic methodology to predict high-cycle fatigue lifetime for alloys with process-induced pores. arXiv:2409.16565 [cs.CE]
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2409.16565 (arXiv preprint; library/multiscale-probabilistic-hcf-process-pores_palchoudhary_2024.pdf/.txt)
- found: 2026-11-12 WebSearch "arxiv fatigue life prediction from X-ray CT porosity defect size location ..."
- areas: T06 (P0-13 criticality: how CT-measured pores feed a lifetime model)
- stages: O
- data-levels: D2-D3 (pore field from a segmented CT volume of a representative sample; not per-part)
- summary: Probabilistic high-cycle fatigue lifetime for structures with process pores whose exact positions are unknown. A statistical generator of synthetic pore fields is built from a CT scan of a small block of the same porous material;
  pores below a volume-equivalent sphere radius of 50 um are discarded, the rest smoothed into surface meshes and placed in finite-element specimens.
  A probabilistic element-wise strain-life criterion (with a Neuber-type plasticity correction and weakest-link failure) is fitted by maximum likelihood on fatigue data, and shows a statistical size effect and weaker subsurface than core porous material.
- concepts: statistical pore-population model; volume-equivalent sphere radius filter; weakest-link probability of failure; element-wise strain-life criterion; subsurface vs core porosity; size effect
- inputs/outputs: in: CT-segmented pore geometries from a reference block, fatigue test data; out: probability of failure / lifetime distribution for a porous structure
- materials/conditions: cast aluminium alloy with two porosity levels; reference CT of 12 x 13 x 3 mm region at about 11 um resolution (424 x 1211 x 1000 voxels), global grey-level threshold
- reported-results: model identified with less data than homogenised-porosity models because one base material is shared across two porosity grades (attributed); numerical studies reproduce the size effect
- stated-limitations: transferability between pore populations not fully achieved; surface roughness effects at scales below the CT resolution not modelled; pore filtering threshold taken from literature
- implementations-mentioned: a commercial 3D image package used for meshing (fact only)
- follow-up: weakest-link and Murakami-type size arguments cited in the paper (refs 30, 37, 4)

### pore-surface-characteristics-fatigue-nn-lpbf_moon_2021
- cite: Moon, S.; Ma, R.; Attardo, R.; Tomonto, C.; Nordin, M.; Wheelock, P.; Glavicic, M.; Layman, M.; Billo, R.; Luo, T. (2021). Impact of Surface and Pore Characteristics on Fatigue Life of Laser Powder Bed Fusion Ti-6Al-4V Alloy Described by Neural Network Models. arXiv:2109.09655
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2109.09655 (arXiv preprint; library/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.pdf/.txt)
- found: 2026-11-12 WebSearch "arxiv fatigue life prediction from X-ray CT porosity defect size ..."
- areas: T06 (P0-13 criticality: pore descriptors as predictors of fatigue life)
- stages: O
- data-levels: D2-D3
- summary: 197 LPBF Ti-6Al-4V fatigue bars printed with varied scan speed (varied pore geometry) and two surface states (grit-blasted vs machined); every gauge region scanned by micro-CT, pores extracted with per-pore coordinate, diameter, compactness and sphericity.
  Reports which pore statistics correlate with fatigue life (average pore size and projected area perpendicular to the load for machined bars; contour-scan pore-depletion zone and surface pores for grit-blasted bars).
  Trains a dropout neural network (DONN) on surface and pore features to predict log fatigue life with an estimate of prediction uncertainty.
- concepts: pore descriptors (diameter, compactness, sphericity, projected area, location relative to surface); surface vs internal pore populations; pore-depletion zone; dropout neural network with uncertainty; pore volume vs diameter power law
- inputs/outputs: in: per-pore descriptors and roughness features per specimen; out: predicted log N with uncertainty
- materials/conditions: LPBF Ti-6Al-4V; CT detects pores with equivalent size above about 28-42 um (stated for the voxel size used, 14 um or larger); a commercial package extracted pore features (fact only)
- reported-results: surface pores show a different sphericity-compactness relation than internal pores; pore volume vs diameter exponent about 2.1 for internal pores (attributed); DONN predicts logN with good accuracy and gives uncertainty (attributed)
- stated-limitations: detection limited by scan resolution; higher resolution costs scan time and data volume
- training-data: 197 bars with fatigue life and CT-derived features (data not stated as public)
- follow-up: Murakami-type defect-size arguments (cited); P0-13 / NASA-STD-5009C detectability of critical flaws

### void-content-cfrp-destructive-nondestructive_elkolali_2022
- cite: Elkolali, M.; Nogueira, L.P.; Rønning, P.O.; Alcocer, A. (2022). Void Content Determination of Carbon Fiber Reinforced Polymers: A Comparison between Destructive and Non-Destructive Methods. Polymers 14(6):1212. doi:10.3390/polym14061212
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC8951427/ (PMC article HTML, publisher version; library/void-content-cfrp-destructive-nondestructive_elkolali_2022.html/.txt)
- found: 2026-11-12 WebSearch "composite void content micro-CT compared acid digestion density measurement"
- areas: T06 (also P0-10 composite void-content standards)
- stages: O
- data-levels: D2-D3
- summary: Carbon-fibre/epoxy laminate void and constituent content determined by two acid-digestion routes (sulfuric vs nitric) and by micro-CT at 3.5 um pixel size (samples about 70 mm^3).
  CT segmentation by Otsu thresholding (cited reference) separates pores from fibre, matrix and background; closed porosity, closed-pore count and volume, and pore size via a local-thickness (maximal inscribed sphere) measure are reported.
  CT pore locations are exported to a micro-scale finite-element model of one layer showing failure loci at voids, as a route from CT voids to property prediction.
- concepts: void content by acid digestion vs micro-CT; closed porosity; local thickness pore size; Otsu threshold; exporting CT void geometry to FE damage models
- inputs/outputs: in: reconstructed micro-CT volume of a cut-out; out: closed porosity, pore size distribution, pore locations for numerical models
- materials/conditions: CFRP laminates; micro-CT 3.5 um/pixel; destructive digestion with sulfuric (about 1 h) and nitric acid (about 40 h)
- reported-results: CT found voids larger than about 3 um consistently, but could not separate fibre from matrix (insufficient contrast); sulfuric-acid digestion had about one third of the variation of the nitric-acid method; the two acid methods differed by 0.35 % (attributed)
- stated-limitations: fine CT resolution forced very small cut-out samples; digestion cannot resolve void morphology; commercial reconstruction/analysis software used (fact only)
- follow-up: Schell et al. (micro-CT of glass-fibre composite void/fibre content, cited); Hildebrand and Ruegsegger 1997 (local thickness; see T05 wall-thickness thread)

### void-dataset-cfrp-microct_mehdikhani_2019
- cite: Mehdikhani, M.; Straumit, I.; Gorbatikh, L.; Lomov, S.V. (2019). A dataset of void characteristics in multidirectional carbon fiber/epoxy composite laminates, obtained using X-ray micro-computed tomography. Data in Brief 27:104686. doi:10.1016/j.dib.2019.104686 (PMC6859219; companion to Compos. Part A 125:105532). Author list per PMC page begins Mehdikhani, Straumit, Gorbatikh, further authors not checked.
- lang: en
- type: journal (data article)
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC6859219/ (PMC article HTML; library/void-dataset-cfrp-microct_mehdikhani_2019.html/.txt)
- found: 2026-11-12 WebSearch "composite void content micro-CT compared acid digestion ..."
- areas: T06 (also P0-10 composite voids; the review mehdikhani_2019 is held there)
- stages: O
- data-levels: D2-D3
- summary: Public micro-CT image stacks (8-bit TIF, 6.56 um pixel) and per-void tables for five carbon/epoxy lay-ups with deliberately induced voids (cure cycle altered); each void is described by an equivalent ellipsoid with the same inertia tensor.
  Void segmentation uses grey-value Gaussian mixture modelling with expectation-maximisation and a minimum void classification confidence of 95 %; voids below two voxels are discarded (a software limit).
  Per void: volume, centroid, three semi-axes, geometric mean of transverse semi-axes, in-plane orientation, elongation factor, cross-section roundness factor; per specimen mean, SD, CV, skewness, percentiles.
- concepts: void size / shape / orientation / location statistics; equivalent ellipsoid (inertia tensor); elongation factor; roundness factor; Gaussian mixture + EM segmentation with confidence level; 2-voxel minimum void
- inputs/outputs: in: micro-CT stacks of laminate cut-outs; out: void table (ellipsoid parameters) and statistics; repository copies of image stacks (Mendeley Data)
- materials/conditions: carbon/epoxy laminates, lay-ups [+-45]2s, [+-67.5]2s, [67.5/22.5]2s, [0/90]2s, [0/90]4s; X-ray source 240 kV class micro-focus with 40 x 40 cm flat-panel detector (lab micro-CT)
- reported-results: void content 0.22 %, 0.40 %, 0.78 %, 0.26 %, 1.24 % respectively for the five lay-ups (attributed)
- stated-limitations: voids are deliberately induced and excessive; software-limited minimum void volume of two voxels (562 um^3)
- training-data: n/a; the data are offered as inputs for void-modelling studies
- implementations-mentioned: in-house processing software VoxTex (KU Leuven MTM; method summary only, no code link given)
- follow-up: Mehdikhani et al. 2019 Compos. Part A 125:105532 (companion article; ScienceDirect, not read); Mendeley Data deposit (not fetched)

### bdg-p203-ct-porosity-guideline_bdg_2019
- cite: BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deutschen Gießerei-Industrie, Düsseldorf. 38 pages. (Vom Fachausschuss "Leichtmetall, Sand- und Kokillenguss" erstellt.)
- title-orig: Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT)
- lang: de
- type: standard (industry-association guideline; free PDF on the publisher site)
- tier: T1
- copyright: FR (no use or text-mining restriction found in the document; the site publishes it openly)
- read-copy: https://www.guss.de/fileadmin/user_upload/richtlinien/bdg-richtlinie_p_203.pdf (association site; library/bdg-p203-ct-porosity-guideline_bdg_2019.pdf/.txt)
- found: 2026-11-12 WebSearch "VDG P 203 Computertomographie Porositätsbewertung Druckguss ..."
- areas: T06 (P0-14 2D vs volumetric; also P0-10 holds a citation-only entry bdg-vdg-p201-p202-p203-casting-porosity_bdg_2010, which stated that no free text exists: a free text exists)
- stages: O, P
- data-levels: D2-D3
- summary: Specification and evaluation of volume deficits (gas and shrinkage porosity) in Al/Mg/Zn castings from industrial CT.
  Covers CT basics, detail recognisability (native voxel size VS = SOD * PS / SDD; theoretical detail recognisability 2-3 voxels, i.e. 8-27 voxels for a 3D feature), artefacts and their reduction, simulation, system qualification, and a data-quality check on the part (resolution with a reference body placed at the part, CNR with CNR >= 3 cited from ISO 15708-3 as reliable detectability).
  Segmentation: global iso-50 %, Otsu and Kittler-Illingworth thresholds, a reference body of known inner volume scanned with the part to back-calculate the global threshold, local-contrast thresholds when artefacts defeat a global threshold.
  Defines 3D quantities (global PG, free-ROI PROI and geometric reference volume PV volume porosity; single-pore volume Vp; enclosing-sphere diameter Op; equivalent diameter Oaq; sphericity; compactness C; ignored-pore size U; pore gap; distance to surface da; permitted pore count Z) and a porosity key, e.g. BDG P203 - PV7 / Op6 / UOp2 (volume porosity at most 7 % in the reference volume, largest pore 6 mm, pores of 2 mm and below ignored).
  States that area porosity (sections, BDG P 201/P 202) and volume porosity are generally not comparable: area values in square reference areas of one casting scattered from 0.12 to 4.66 % against 1.22 % volume porosity in a ROI, so applying 2D criteria to CT data can tighten requirements without functional basis.
- concepts: Volumendefizit; Porositätsschlüssel; Bezugsvolumen (geometric reference volume, default maximal-fitting cube placed at maximum porosity); freely defined ROI; Äquivalenzdurchmesser; Sphärizität; Kompaktheit; Abstand zur Oberfläche; unberücksichtigte Poren; macro (>= 0.5 mm) vs micro porosity; native voxel size; CNR; iso-50 % threshold; local contrast threshold
- inputs/outputs: in: CT volume of the casting plus drawing-defined reference volumes; out: porosity key values per volume, per-pore tables, test report content (chapter 8)
- materials/conditions: Al, Mg and Zn casting alloys; example data at voxel size 19.35 um; CT cannot give tightness (leak) information (stated)
- reported-results: smallest detectable pore stated as at least 2-3 times the native voxel size (8-27 voxels); sphericity and compactness depend strongly on resolution and should be used comparatively only (all attributed)
- stated-limitations: pore gap computed from enclosing-sphere distances can give negative values (convention to be agreed between supplier and customer); pores near surfaces or in thin walls can be mis-assigned to air; calculation rules for da and gap left to agreement; CT image vs micrograph comparable only with defined boundary conditions
- implementations-mentioned: none named as required; commercial software appears in figures only (fact)
- follow-up: BDG P 202 / VDG P 201 (2D, see P0-10); ISO 15708-3 (held in P0-07); Kittler-Illingworth thresholding; reference-body threshold calibration (annex fig. 38)

### bdg-p202-volume-deficits-castings-2d_bdg_2010
- cite: BDG Reference Sheet P 202 (version September 2010, BDG layout August 2015): Volume Deficits of Castings Made from Aluminium, Magnesium, and Zinc Casting Alloys. Bundesverband der Deutschen Gießerei-Industrie, Düsseldorf. 24 pages (English translation; the German version is authoritative).
- lang: en
- type: standard (industry-association guideline; free PDF on the publisher site)
- tier: T1
- copyright: FR (page footer carries a copyright mark of the association; no use or text-mining restriction found)
- read-copy: https://www.guss.de/fileadmin/user_upload/richtlinien/bdg-richtlinie_p_202_eng.pdf (association site; library/bdg-p202-volume-deficits-castings-2d_bdg_2010.pdf/.txt)
- found: 2026-11-12 www.guss.de guideline index page linked from the P 203 search
- areas: T06 (P0-14: the 2D side of the 2D vs volumetric comparison; P0-10 holds a citation-only entry for P 202 that says the text is not orderable; a free English copy exists)
- stages: O
- data-levels: n/a (2D microsection and section evaluation; defines the quantities that CT data would have to be mapped to)
- summary: Describes causes of shrinkage cavities, hot cracks and gas porosity (thermodynamic, fluid-mechanical, mould-material), discusses how porosity affects static strength (cross-section weakening by area fraction), cyclic strength (notch effect rises with area porosity, falls with roundness, larger radius and distance from the surface) and tightness.
  Reviews test methods (RT with image intensifier, UT, leak test, visual, density, microsection) and specifies porosity evaluation by microsection or section plus image analysis on defined reference areas, with a roughness requirement (Rz = 0 as polished section by default; Table of grit sizes).
  Porosity key parameters: pore content in % area (5 % steps, 1 % steps for cyclic parts), pore diameter (equivalent circle diameter or maximum Feret length), distance of adjacent pores, disregarded pores, number of pores, pore accumulation and localised aggregated porosity (edge vs core thirds of the wall), with drawing notes.
- concepts: Porositätsschlüssel (2D); reference area; pore content in % of area; equivalent diameter vs maximum Feret; pore accumulation (distance below smaller pore diameter); localised aggregated porosity; roughness-dependent detectability
- inputs/outputs: in: microsection or machined-surface images; out: area porosity key values per agreed reference area
- materials/conditions: Al, Mg and Zn castings by die, permanent mould, sand and investment casting
- reported-results: none numeric beyond the key examples (e.g. VDG P202 - %5 / OL2 / H0)
- stated-limitations: 2D area values do not equal volume values; pore detectability depends on the preparation of the reference area
- follow-up: BDG P 203 (CT, entry bdg-p203-ct-porosity-guideline_bdg_2019); VDG P 201 (not seen on the association index)

### xct-pod-am-defects-signal-response_kim_2019
- cite: Kim, F.H.; Pintar, A.L.; Fox, J.; Tarr, J.; Donmez, M.A.; Obaton, A.-F. (2019). Probability of detection of X-ray computed tomography of additive manufacturing defects. 46th Annual Review of Progress in Quantitative NDE (QNDE2019-1234), Portland, OR. (NIST publication record, published 2019-07-19)
- lang: en
- type: conference
- tier: T2
- copyright: FR (NIST-hosted copy carries an "(c) 2019 by ASME" page footer but no terms-of-use stamp; authors mostly NIST employees; treat as FR; if the orchestrator reads the ASME footer as a use restriction, this entry is the only one affected)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=927902 (NIST-hosted conference paper; library/xct-pod-am-defects-signal-response_kim_2019.pdf/.txt)
- found: 2026-11-12 WebSearch "osti.gov X-ray computed tomography ... probability of detection additive manufacturing"
- areas: T06 (also T01 simulated POD thread, P0-09 flaw artefacts)
- stages: O, P
- data-levels: D2-D3
- summary: Signal-response (a-hat versus a) POD for CT where both the response and the true size are defect volumes.
  Artefact: two-piece 17-4 steel LPBF cylinder with 14 rectangular surface slots (1 mm long, 40 um deep, widths 10 um to 1 mm) that become internal when mated in a polymer holder; the true volume is measured on the separated pieces by an optical topography system with an uncertainty budget (3-13 % of volume).
  CT volume of each slot by local-contrast thresholding (a commercial module; fact only) at 18.7 um pixel size; decision threshold set at 8 voxels (Nyquist argument); POD curve from log-scale linear regression that incorporates the uncertainty of the reference size, with confidence bands by bootstrap.
- concepts: signal-response POD for CT; defect volume as a-hat and a; reference-size uncertainty in POD; bootstrap confidence; 8-voxel decision threshold; mating-piece artefact with surface-measurable defects
- inputs/outputs: in: CT volumes and optically measured true defect volumes; out: POD(a) with uncertainty band
- materials/conditions: 17-4 stainless LPBF; 220 kV, Cu 3 mm filter, 1000 projections, magnification 6.8, 60 min per scan
- reported-results: POD estimated without the reference-size uncertainty was underestimated relative to the analysis that includes it, for the chosen threshold (attributed); the more rigorous approach "improved the economy" of inspection
- stated-limitations: the method is shown on a simple rectangular-defect artefact; 3-page extended abstract; real AM defect shapes and model-assisted POD are future work
- follow-up: Kim, Pintar, Moylan, Garboczi 2019 J. Manuf. Sci. Eng. (entry xct-acquisition-parameters-image-quality-pod_kim_2019); Kim et al. 2017 Addit. Manuf. 17:23-38; Berens and Hovey 1983

### xct-acquisition-parameters-image-quality-pod_kim_2019
- cite: Kim, F.H.; Pintar, A.L.; Moylan, S.P.; Garboczi, E.J. (2019). The Influence of X-Ray Computed Tomography Acquisition Parameters on Image Quality and Probability of Detection of Additive Manufacturing Defects. J. Manuf. Sci. Eng. 141(11):111002. doi:10.1115/1.4044515
- lang: en
- type: journal
- tier: T1
- copyright: PD (NIST authors; the PDF states it is a work of the US Government, not subject to copyright in the US)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=926707 (NIST-hosted version; library/xct-acquisition-parameters-image-quality-pod_kim_2019.pdf/.txt)
- found: 2026-11-12 WebSearch "osti.gov X-ray computed tomography ... probability of detection additive manufacturing"
- areas: T06 (also T01 scan-parameter and noise thread, P0-08)
- stages: O, P
- data-levels: D2-D3
- summary: LPBF 17-4 steel artefact of hollow cubes (200 um to 2 mm edge) that trap unfused powder; 20 scans from a fractional factorial design over six acquisition parameters (voltage, current, magnification, frame rate, images averaged per projection, reconstruction algorithm).
  Noise (SD of grey values in uniform material) is the image-quality response; a LASSO regression ranks the factors (number of averaged images most influential and negative, then magnification, frame rate, voltage; algorithm and its interaction with frame rate minor).
  POD part: Otsu thresholding gives binary detection responses and defect volumes; signal-response (a-hat vs a) POD with a normal model on the fitted line, bootstrap confidence limit curves; discusses how the decision threshold relates to a critical defect size, ROC-style balancing of true and false positive rates, and an iterative choice of threshold.
- concepts: acquisition-parameter ranking; noise SD as quality metric; fractional factorial design; LASSO; binary detection vs noise level; decision threshold choice; true positive / false positive rate; a90/95; sub-voxel volume accuracy (about 1/10 voxel surface uncertainty, cited) for a higher-resolution reference scan
- inputs/outputs: in: 20 scans with known acquisition settings; out: noise level per setting, factor ranking, POD curves and lower confidence limit
- materials/conditions: 17-4 stainless LPBF cubes with trapped powder; two XCT systems (a higher-resolution reference used for true volumes)
- reported-results: Table 2 LASSO coefficients -0.32 (number of images), 0.18 (magnification), 0.16 (frame rate), -0.061 (voltage); smaller defects (200 um) were not always thresholded at high noise (attributed); the example threshold of 8 voxels for minimum measurable size and a 100 um cube critical size used for illustration only
- stated-limitations: true defect sizes could not be measured independently of CT, so POD numbers are expository; thresholding algorithm influence not studied; SIRT result may depend on iteration count
- follow-up: Hermanek and Carmignato (calotte reference sample, P0-09); Mueller et al. (full-factorial CT parameter study); Kim et al. 2017 Addit. Manuf.

### defect-damage-am-ti5553-xct-traditional_massey_2025
- cite: Massey, C.E.; Miers, J.C.; Moore, D.G.; Specht, P.E.; Branch, B.A. (2025). Defect and damage characterization of additively manufactured titanium alloy Ti-5553 using traditional computed tomography volume segmentation and machine learning algorithms. Materials Evaluation 83(1). SAND2025-02606J. (OSTI 2530839, accepted manuscript)
- lang: en
- type: journal
- tier: T1
- copyright: FR (accepted manuscript on OSTI, Sandia report number; no publisher terms stamp found in the text)
- read-copy: https://www.osti.gov/pages/servlets/purl/2530839 (OSTI accepted manuscript; library/defect-damage-am-ti5553-xct-traditional_massey_2025.pdf/.txt)
- found: 2026-11-12 WebSearch "osti.gov X-ray computed tomography porosity defect detection probability of detection additive manufacturing"
- areas: T06
- stages: O (J)
- data-levels: D2-D3
- summary: Compares porosity segmentation of one LPBF Ti-5553 coupon scanned by CT (37 um voxels) against a progressive serial-section volume (ground truth, itself segmented by machine learning because thresholding mislabelled scratches and brightness gradients).
  CT segmentation methods: absolute contrast, local relative contrast, voxel-intensity SD, global iso-50 thresholding (commercial module implementations; fact only) and a random-forest pixel classifier trained on user-labelled markers using multi-scale filter features (1-8 voxel kernels, an open image-processing plug-in).
  Reports missed pores and false positives relative to the ground truth, then applies the same tools to post-impact spall cavities (high-strain-rate impact tests) on 10 um resampled data.
- concepts: serial-section ground truth for CT porosity; contrast-based vs iso-threshold vs random-forest segmentation; missed pores and false-positive pores as metrics; detectability limit of 8 connected voxels; beam-hardening intensity gradient defeats global threshold; spall cavity segmentation
- inputs/outputs: in: XCT volume, serial-section image stack aligned to the XCT volume; out: pore masks, counts of missed and false-positive pores, porosity volume percent
- materials/conditions: LPBF Ti-5553, 37 um voxel for the ground-truth comparison, impact-tested samples at about 1 um resampled to 10 um (stated)
- reported-results: all XCT methods except iso-thresholding found the 15 largest pores (ground truth equivalent diameters 167-446 um, at least four times the voxel size); pores near the 8-connected-voxel limit were missed; random forest and absolute contrast detected small pores, random forest gave fewest false positives; the commercial local-contrast tools matched volume, surface area and shape of the largest pores better than the random forest mask (attributed)
- stated-limitations: single coupon; ground truth derived by ML on serial sections; detectability limit set by voxel size
- training-data: random forest trained on hand-labelled markers in the same volumes (small, interactive)
- implementations-mentioned: open-source interactive trainable segmentation plug-in (Arganda-Carreras et al. 2017); commercial VGSTUDIO MAX modules (fact only)
- follow-up: Kim et al. 2017 Addit. Manuf. (porosity by XCT); Thompson, Maskery, Leach 2016 (XCT for AM review)

### xct-porosity-high-throughput-am-ornl_ziabari_2025
- cite: Ziabari, A.; Rahman, O.; Sprayberry, M.; Franklin, R.; Peles, A.; Hyer, H.; Joslin, C.; Graham, S.; Schmitt, E.; Nandwana, P.; Massey, C.; Morankar, S.K.; Chuiraazi, W.; Zhang, X.; Dryepondt, S.; Plotkowski, A.; Dehoff, R. (2025). High-Throughput Characterization Tools/Algorithms To Outline Porosity Variability in AM Samples as a Function of Processing Conditions. ORNL/SPR-2025/3776 (OSTI 3002622), February 2025.
- lang: en
- type: report
- tier: T1
- copyright: PD (US DOE report, "approved for public release, distribution unlimited")
- read-copy: https://www.osti.gov/servlets/purl/3002622 (OSTI report; library/xct-porosity-high-throughput-am-ornl_ziabari_2025.pdf/.txt)
- found: 2026-11-12 WebSearch "osti.gov X-ray computed tomography porosity defect detection ... additive manufacturing"
- areas: T06 (also T03 deep-learning reconstruction, T04 CAD registration)
- stages: O (also D, J, L)
- data-levels: D0-D3 (deep-learning reconstruction from sparse or noisy projections; segmentation and flaw analysis on the volume; CAD registration of the result)
- summary: Pipeline for porosity quantification across thousands of AM coupons: multi-sample holders (e.g. 10 samples per scan), deep-learning reconstruction from few or noisy projections ("order-of-magnitude" shorter acquisition stated), a trained 3D segmentation network labelling flaw, material and ambient voxels, then registration of the segmented volume to the CAD model by a two-stage ICP on point clouds to partition regions (gauge, thin walls, overhangs) and separate near-surface from bulk flaws.
  Segmentation labels come from an active-learning loop: heuristic segmentation, expert correction in an open-source viewer, training, prediction on new scans, correction, retraining.
  Per-flaw measures: maximum 3D diameter, equivalent-area diameter, sphericity, elongation, position; void density reported for the whole part and with 52, 104 and 208 um surface layers excluded; a Bayesian-optimisation loop uses the XCT porosity with expert priors to propose new process parameters.
- concepts: active-learning segmentation; multi-sample holder; sparse-view deep-learning reconstruction; CAD-registered region-based porosity; surface-layer exclusion filters; flaw morphology table; energy density alone insufficient to explain porosity
- inputs/outputs: in: short-scan projections (17.8 um voxel in the main studies; 794 projections, 180 deg + 16.32 deg fan), CAD; out: porosity maps, per-flaw tables, region-resolved void density
- materials/conditions: PBF 316L, 316H and an advanced alloy on two PBF systems; also DED and collaborator parts (nuclear-application qualification)
- reported-results: porosity and flaw statistics for hundreds of parameter sets (figures; not reproduced here); energy density alone does not explain porosity (attributed)
- stated-limitations: the registration is not pixel-accurate and is used only for region-level analysis; the segmentation needs labelled data for each material class; scan time and algorithm limits motivate the AI tools
- training-data: expert-corrected labels from active learning on the authors' own scans (size not summarised here); GAN-synthesised training data also used for reconstruction
- implementations-mentioned: in-house reconstruction (Simurgh) and segmentation (Kakapo) frameworks (code availability not stated); scikit-image for morphology; 3D Slicer for label correction
- follow-up: Ziabari et al. deep-learning reconstruction papers (T03 area); OSTI 3002622 section 6 (melt pool, not CT)

### fibre-length-orientation-automated-microct-sfrp_martulli_2025
- cite: Martulli, L.M.; Sordi, M.; Dinosio, A.; Bernasconi, A. (2025). Fully automated measurement of the spatial distribution of both fibre length and orientation from micro-CT images of short fibre reinforced polymers. Compos. Sci. Technol. 259:110943. doi:10.1016/j.compscitech.2024.110943 (DOI checked via Crossref)
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (stated in the article footer)
- read-copy: https://re.public.polimi.it/bitstream/11311/1276643/3/1-s2.0-S026635382400513X-main.pdf (institutional repository, publisher version; library/fibre-length-orientation-automated-microct-sfrp_martulli_2025.pdf/.txt)
- found: 2026-11-12 WebSearch "zenodo fibre length distribution short fibre composite micro-CT individual fibre tracking ..."
- areas: T06 (also P0-09 fibre artefact gap)
- stages: O
- data-levels: D2-D3
- summary: Fibre tracking algorithm for short-fibre composites that works at about 2-3 voxels per fibre diameter and up to 30 vol % fibre content, giving per-fibre position, orientation and length from one pass.
  Steps: per-sub-volume (cubes of 30 fibre diameters) brightness rescaling between the 30th and 95th percentiles; fibre-versus-matrix voxel split using the smallest eigenvalue of the Hessian of the grey values; starting voxels centred by iterated brightness-weighted barycentre shifts; direction by weighted line fit refined by cone searches with shrinking angle (4, 4, 2, 1, 0.5 degrees) choosing the longest line; cylindricality check (fibre voxel brightness at least twice that of a one-voxel hollow shell); multiple tracking from varied starting points and keeping fibres found often enough (acceptance rule with a 60 % volume criterion).
  Fibres are not removed after detection (removal would erase crossing neighbours at low resolution).
- concepts: fibre tracking algorithm (FTA); Hessian smallest eigenvalue; weighted-barycentre centring; cone direction search; cylindricality check; fibre length distribution (FLD); fibre orientation distribution (FOD); multi-pass detection rate; recycled-material length shift
- inputs/outputs: in: micro-CT volume, nominal fibre diameter (from supplier); out: per-fibre centre, orientation (theta, phi), length; FLD, FOD, orientation tensor maps
- materials/conditions: PA66-GF35 and other glass-fibre PA specimens, 7-30 vol % fibre, 3.62 um voxel (about 2.8 voxels per fibre diameter), specimens from tensile bars, recycled blends 0 / 25 / 50 %
- reported-results: fibre detection rate relative to nominal 94-111 % across five specimens; orientation agreement with a commercial software analysis generally good, difference about 6 %; FLD agrees with an earlier fibre-counting measurement (about 1000 fibres per specimen) qualitatively and quantitatively while using a far larger sample (attributed)
- stated-limitations: straight-cylinder assumption limits it to short fibres (below about 1 mm); fibre diameter is an input, not measured; validation only against other measurements, not synthetic ground truth (synthetic generators named as future work); strongest mismatch at the highest fibre content
- implementations-mentioned: algorithm described only; code availability not stated; comparison used a commercial analysis package (fact only)
- follow-up: Pinter et al. 2018 NDT&E Int. (orientation algorithm comparison); Gloeckner et al., Hessmann et al. (model-based cylinder tracking, refs 15-16 in the paper); Teszmann et al. 2010 EURASIP (fibre length from CT; Springer-hosted, not fetched)

### material-evaluation-xct-book-chapter_sietins_2022
- cite: Sietins, J.M.; Green, W.H.; Jones, J.S. (2022). Material Evaluation Using X-ray Computed Tomography (book chapter manuscript; DEVCOM Army Research Laboratory and NASA Goddard). NASA NTRS 20220004999.
- lang: en
- type: chapter
- tier: T2
- copyright: PD (US government authors; NTRS public copy)
- read-copy: https://ntrs.nasa.gov/api/citations/20220004999/downloads/CT%20book%20chapter_Final.docx.pdf (NASA NTRS; library/material-evaluation-xct-book-chapter_sietins_2022.pdf/.txt)
- found: 2026-11-12 WebSearch "dispersion of resin fill potting encapsulation voids X-ray computed tomography ..."
- areas: T06 (also T01 image-quality indicators, P0-08)
- stages: O, P
- data-levels: D2-D3 (with D0-D1 scan-technique sections)
- summary: Survey chapter on XCT for materials: scanning and reconstruction variants (linear detector array, helical, dual energy, phase contrast, in-situ loading, 4D), post-scan analyses (advanced segmentation, tolerance deviation, porosity analysis, fibre orientation, failure analysis) and practical limits (resolution, field of view, unsharpness, attenuation, noise, artefacts).
  Porosity section lists the usual outputs: overall 3D void volume percentage, porosity versus distance (e.g. from the surface), pore sphericity and void-volume histograms; separates internal voids from external air by morphological steps.
  Fibre orientation section: carbon-fibre ply misalignment detected at 0.75 um voxel; notes that fibre-scale resolution was first reached at synchrotrons and later confirmed on lab systems.
  Section 4.1.1 distinguishes image quality indicators (general, calibrated) from representative quality indicators (similar to the scan object) and notes that a contrast-sensitivity measure should show that a relevant void (shape and size) is detectable in similar material and thickness.
- concepts: image quality indicator (IQI) vs representative quality indicator (RQI); contrast sensitivity vs spatial resolution; plaque penetrameter analogue for CT; porosity versus distance; internal-void isolation from external air
- inputs/outputs: overview; no single method
- materials/conditions: examples on polymers (FDM porosity vs print speed), carbon-fibre composites, aluminium trusses, AM metal parts, electronics failure analysis
- reported-results: overview examples only (e.g. FDM porosity reduced by slower printing and by a filament surface treatment; numbers in the chapter)
- stated-limitations: fibre-scale detection needs small samples; typical fibres about 10 um diameter
- follow-up: chapter reference list (sections 3 and 4); P0-08 and P0-09 for IQI definitions

### defect-detection-simulated-data-reduce-labeling_kemeter_2024
- cite: Kemeter, L.M.; Hvingelby, R.; Sierak, P.; Schoen, T.; Gosswami, B. (2024). Towards Reducing Data Acquisition and Labeling for Defect Detection using Simulated Data. AI for Manufacturing Workshop 2023 (ECML-PKDD, Turin); arXiv:2406.19175
- lang: en
- type: preprint (workshop paper)
- tier: T3
- copyright: OL:CC-BY-4.0 (stated on the pages)
- read-copy: https://arxiv.org/pdf/2406.19175 (arXiv preprint; library/defect-detection-simulated-data-reduce-labeling_kemeter_2024.pdf/.txt)
- found: 2026-11-12 WebSearch "arxiv Fuchs Kahl Heidelberg defect detection CT scans cast aluminum parts ..."
- areas: T06 (also T01 simulated data and uncertainty of learned stages)
- stages: O
- data-levels: D1 (X-ray projections of aluminium wheels; the domain-shift argument also applies to learned detectors on D2-D3 volumes)
- summary: Defect detection (object detection with bounding boxes) in X-ray images of aluminium wheels, comparing a model trained only on simulated images, a fully supervised model on real annotated images, and domain-adaptive Faster R-CNN variants (unsupervised and semi-supervised with a gradient-reversal domain classifier) that use simulated plus unlabelled real images.
  Question asked: what training strategy gives the best detection per annotation cost.
- concepts: sim-to-real domain gap; domain-adaptive Faster R-CNN (gradient reversal layers); unsupervised / semi-supervised domain adaptation; cost-efficiency of annotation; average recall over IoU thresholds
- inputs/outputs: in: simulated labelled projections (over 35 000 defects), 2386 real annotated images, unlabelled real images; out: defect bounding boxes
- materials/conditions: aluminium wheels, automotive inspection
- reported-results: a model trained only on simulated images reached over 90 % average recall on simulated test data but not more than about 11 % on real data; with a fixed number of annotated samples, sim-to-real domain adaptation was more cost-efficient than a fully supervised oracle (preliminary, attributed)
- stated-limitations: preliminary results; 2D projections rather than reconstructed volumes
- training-data: 2386 real annotated images (10 folds of 477), 35 000+ simulated defects, unlabelled real images
- follow-up: Fuchs, Kroeger, Garbe (2021) Neurocomputing 453:85-96 (CT defect segmentation trained only on simulated cast-aluminium CT; ScienceDirect, blocked); Schoen/Fraunhofer EZRT simulation pipeline (cited as ref 25)

### void-segmentation-bga-unet-synthetic_neeluru_2019
- cite: Neeluru, V.K.; Ahuja, V. (2019). Void region segmentation in ball grid array using U-Net approach and synthetic data. arXiv:1907.04222 [eess.IV]
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/1907.04222 (arXiv preprint; library/void-segmentation-bga-unet-synthetic_neeluru_2019.pdf/.txt)
- found: 2026-11-12 WebSearch "dispersion of resin fill potting encapsulation voids X-ray ... underfill void detection electronics"
- areas: T06 (also P0-10 IEC 61191-6 BGA void criteria)
- stages: O
- data-levels: D1 (2D X-ray images of solder balls; the synthetic-void augmentation idea is image-level and transfers to volumes)
- summary: U-Net segmentation of voids inside soldering balls of BGA packages in 2D X-ray images (64 x 64 grey crops, ball diameter about 40 px) for void-area measurement.
  Real annotated voids come from Laplacian-of-Gaussian contours reviewed by hand; synthetic voids (circular, random radius, count, brightness, blur and noise within set ranges) are painted onto void-free balls to enlarge the training set.
  The encoder is first trained as a void / no-void classifier and then extended with a decoder and skip connections.
- concepts: BGA void ratio; LoG contour annotation; synthetic void augmentation (location, radius, brightness, blur, noise, count); encoder pre-training; minimum void area threshold (9 px)
- inputs/outputs: in: grey crops of solder balls; out: per-pixel void probability mask
- materials/conditions: solder balls in BGA packages, 2D X-ray; 3574 real balls
- reported-results: comparison of training on real only, synthetic only and real plus synthetic, tested on real voids (numbers in the paper; not transcribed)
- stated-limitations: voids assumed circular in the synthetic data; confounders listed (vias, plating reflections, traces, parallax)
- training-data: 3574 real annotated balls plus generated synthetic voids
- follow-up: Said et al. (solder-ball segmentation), Peng and Nam 2012 (blob-filter void detection), Mouri et al. 2014 (matrix-decomposition void detection), all cited in the paper

### promptable-defect-segmentation-sam-lam-xct_era_2023
- cite: Era, I.Z.; Ahmed, I.; Liu, Z.; Das, S. (2024). An Unsupervised Approach Towards Promptable Defect Segmentation In Laser Additive Manufacturing By Segment Anything. arXiv:2312.04063v3 [cs.CV]
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2312.04063 (arXiv preprint; library/promptable-defect-segmentation-sam-lam-xct_era_2023.pdf/.txt)
- found: 2026-11-12 WebSearch "arxiv pore segmentation industrial CT deep learning porosity analysis additive manufacturing"
- areas: T06
- stages: O (J)
- data-levels: D2 (2D slices of CT volumes)
- summary: Label-free porosity segmentation in CT slices of L-PBF CoCr cylinders with a pre-trained foundation segmentation model (Segment Anything). Multi-point prompts are produced by unsupervised clustering of the image (cluster centroids as prompts); centroids from one layer can be reused for adjacent layers to save latency; bootstrapping the prompts gives 95 % confidence intervals on the Dice score.
  Uses four specimens of the public NIST CoCr XCT porosity dataset (the Kim et al. data also used in wong_2021) with threshold-based reference masks.
- concepts: foundation-model segmentation; unsupervised multi-point prompt generation; prompt reuse across layers; Dice similarity (DSC) with bootstrap confidence interval; zero-label deployment
- inputs/outputs: in: 8-bit slices; out: pore masks per slice
- materials/conditions: CoCr L-PBF cylinders with varying scan speed and hatch spacing (porosity differs by sample); slice-wise 2D only
- reported-results: DSC about 0.83 +/- 0.09 when reusing prompts from the previous layer; 95 % bootstrap interval lengths about 0.015 for one sample; one sample (Sample 4) shows large fluctuations (attributed)
- stated-limitations: image-based, not volumetric; unstable on the specimen with sparse or irregular pores; SAM expects natural RGB inputs; reference labels are themselves thresholded
- training-data: none (pre-trained foundation model, no labels used for prompt tuning)
- implementations-mentioned: Segment Anything Model (open model, licence not checked here)
- follow-up: Kim et al. 2017 Addit. Manuf. dataset; arXiv:2412.11381 (fine-tuning SAM on GAN-simulated AM data; not read)

### multimodal-ud-gfrp-dataset_emerson_2018
- cite: Emerson, M.J.; Dahl, V.A.; Conradsen, K.; Mikkelsen, L.P.; Dahl, A.B. (2018). A multimodal data-set of a unidirectional glass fibre reinforced polymer composite. Data in Brief 18:1388-1393. doi:10.1016/j.dib.2018.04.039 (author list as read from the PMC page begins Emerson, Dahl; remaining authors per the page header, not fully checked)
- lang: en
- type: journal (data article)
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC6060273/ (PMC article HTML; library/multimodal-ud-gfrp-dataset_emerson_2018.html/.txt)
- found: 2026-11-12 WebSearch "zenodo fibre length distribution short fibre composite micro-CT individual fibre tracking ..."
- areas: T06 (also P0-09 fibre reference gap)
- stages: O (also P)
- data-levels: D2-D3
- summary: Public reference data (Zenodo doi:10.5281/zenodo.1195879) for individual-fibre segmentation: one region of a unidirectional glass-fibre bundle imaged by polished-surface optical microscopy and SEM and by four volumetric X-ray CT scans (laboratory CT at several resolutions plus one synchrotron scan) with pixel sizes 0.18 to 2.81 um.
  The overlap between scans lets a fibre-detection method be tested against the higher-resolution modalities and its robustness to coarser pixel size checked; the companion study used it to show that fibre geometry can be measured precisely at relatively low CT resolution if the analysis method is robust.
- concepts: multimodal reference data; fibre-scale ground truth from microscopy; robustness of fibre segmentation to resolution; unidirectional bundle
- inputs/outputs: dataset: reconstructed CT volumes (lab and synchrotron), SEM and OM images of the same cross-section
- materials/conditions: UD glass-fibre composite bundle; lab CT on a high-resolution cone-beam system; one scan from a synchrotron beamline (out-of-scope source for that scan only)
- reported-results: none in the data article (the related article demonstrates precision of fibre geometry from lab CT; not read)
- stated-limitations: one specimen region; unidirectional fibres only
- implementations-mentioned: fibre segmentation method of Emerson et al. cited as the intended analysis (code not read)
- follow-up: Emerson et al. 2018 (precision of CT fibre geometry; Compos. Sci. Technol., ScienceDirect, not read); Emerson et al. 2017 individual fibre segmentation (Compos. Part A, ScienceDirect, blocked); Zenodo 10.5281/zenodo.1195879

### porosity-hpdc-metallography-radiography-microct_nourian-avval_2020
- cite: Nourian-Avval, A.; Fatemi, A. (2020). Characterization and Analysis of Porosities in High Pressure Die Cast Aluminum by Using Metallography, X-Ray Radiography, and Micro-Computed Tomography. Materials 13(14):3068. doi:10.3390/ma13143068
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC7412358/ (PMC article HTML; library/porosity-hpdc-metallography-radiography-microct_nourian-avval_2020.html/.txt)
- found: 2026-11-12 WebSearch "stereological estimation 3D pore size distribution from 2D sections ... casting porosity"
- areas: T06 (P0-13 criticality via maximum defect size; P0-14 2D to 3D translation)
- stages: O
- data-levels: D2-D3
- summary: A356 HPDC fatigue specimens (two section sizes) are sorted into four porosity levels by maximum defect size on X-ray radiographs, then characterised by serial full-section metallography (500x stitched micrographs) and micro-CT at (12 um)^3 voxels, well below the 50-100 um critical defect size for fatigue.
  Compares 2D and 3D defect statistics (size, circularity / sphericity, radial distribution, density) and estimates the maximum defect size expected in a specimen with extreme value statistics (Murakami block-maxima procedure on control areas for 2D; Gumbel and generalised extreme value distributions fitted by maximum likelihood to 2D and 3D data), checked against the largest defect found on fatigue fracture surfaces.
  Reports that radiography-based classification is not reliable for defect evaluation, that pores measured on micrographs are smaller than in CT, that more sections improve 2D estimates, and that GEV on metallography data estimates maxima reasonably.
- concepts: extreme value statistics of defect size (Gumbel, GEV); block maxima / control area; critical defect size for fatigue; defect sphericity decreasing with size; radial defect distribution; metallography vs micro-CT vs radiography; max defect from fracture surface as validation
- inputs/outputs: in: 2D micrograph defect lists and 3D CT defect lists; out: cumulative defect size distributions and estimated maximum defect size per specimen
- materials/conditions: A356 aluminium alloy, HPDC, gauge diameters 5 and 10 mm; micro-CT voxel 12 um
- reported-results: radiography classification not reliable relative to the 2D / 3D data and fracture surfaces; metallography pores smaller than micro-CT pores; GEV applied to metallography data gave maximum defect estimates in reasonable agreement with fracture-surface maxima (attributed; see paper for numbers)
- stated-limitations: metallography depends on the location of the random section; micro-CT not always accessible; one alloy and process
- follow-up: Murakami block-maxima method (ref 38 in the paper); Seniw et al. (pore distance to free surface and fatigue life); stereological unfolding of sectional pore radii (Reppel 2019 ZAMM, Wiley, not read)

### deep-learned-generators-porosity-distributions_ogoke_2022
- cite: Ogoke, O.F.; Johnson, K.; Glinsky, M.; Laursen, C.; Kramer, S.; Barati Farimani, A. (2022). Deep-Learned Generators of Porosity Distributions Produced During Metal Additive Manufacturing. arXiv:2205.05794 [cs.LG]
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv)
- read-copy: https://arxiv.org/pdf/2205.05794 (arXiv preprint; library/deep-learned-generators-porosity-distributions_ogoke_2022.pdf/.txt)
- found: 2026-11-12 WebSearch "arxiv pore segmentation industrial CT deep learning porosity analysis additive manufacturing"
- areas: T06 (also T01 virtual reference objects and simulated POD inputs)
- stages: O (P)
- data-levels: D2-D3 (learns from segmented CT volumes; generates synthetic defect fields for simulation)
- summary: Generator of synthetic porous AM parts from a small set of segmented CT volumes: the part is decomposed into surface roughness profile and individual pores; roughness is regenerated with a Mallat-scattering-transform microcanonical model, individual pore geometries with a 3D DCGAN, and pores are then placed using conditional spatial distributions of pore metrics (distance to boundary, nearest-neighbour distance, volume, anisotropy).
  Generated parts are compared with the CT data by univariate and bivariate statistics of pore metrics and by scattering-transform autocorrelations; intended for fatigue and failure simulation with realistic pore fields.
- concepts: synthetic porosity realisations; 3D DCGAN for pore shapes; scattering transform surface roughness model; boundary-dependent pore placement; pore anisotropy; nearest-neighbour distance
- inputs/outputs: in: twelve segmented tomographs; out: new stochastic part realisations with pores and rough boundary
- materials/conditions: Al-10Si-Mg L-PBF tensile coupons, about 2.4 mm diameter, 14.6 mm length, 4 um/voxel, 3000 cross-sections of about 600 x 600 px each
- reported-results: generated parts match univariate and bivariate distributions of the individual pore metrics of the original data (attributed)
- stated-limitations: trained on twelve samples from one alloy and process; pore metrics sampled directly as a fail-safe against unrealistic pores
- training-data: twelve segmented CT volumes (about 4 um voxel)
- follow-up: Sandia co-authors' fatigue-simulation use; P0-09 virtual porosity twins (bircher_2021) for the metrology-side counterpart

### volumetric-defect-classification-feature-based-am_poudel_2022
- cite: Poudel, A.; et al. (2022). Feature-based volumetric defect classification in metal additive manufacturing. Nat. Commun. 13:6369. doi:10.1038/s41467-022-34122-x (first author per the PMC page: Arun Poudel, Auburn University NCAME; co-author list not transcribed)
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC9606371/ (PMC article HTML; library/volumetric-defect-classification-feature-based-am_poudel_2022.html/.txt)
- found: 2026-11-12 WebSearch "osti.gov lack of fusion planar defects detectability X-ray computed tomography ..."
- areas: T06 (also P0-10 AM defect taxonomies: lack of fusion, gas pores, keyholes)
- stages: O
- data-levels: D2-D3
- summary: Classification of volumetric defect type (lack of fusion, gas-entrapped pore, keyhole) in L-PBF Ti-6Al-4V from high-resolution XCT by nine morphological parameters (maximum axis / dimension, sphericity, roundness, sparseness, aspect ratio, elongation, extent and others).
  1970 defects labelled by hand from coupons with deliberately shifted power and speed; ranges overlap between types so single-parameter criteria (as published by earlier authors, e.g. size above 100 um and sphericity below 0.6-0.7 for lack of fusion) cannot decide the type; parameters ranked by the fraction of defects in the overlap regions.
  A decision tree (98.8 % test accuracy; 5-fold cross-validation 97.9 +/- 0.76 %) and a neural network (over 99 %) use the most discriminating parameters; 186 small unlabelled defects (under 30 um) were left out of training.
- concepts: defect-type classification; morphological parameters from voxel regions; overlap-fraction ranking of features; decision tree; neural network; labelled-defect training set; comparison with literature classification criteria; critical-size filtering
- inputs/outputs: in: segmented defect list with nine shape parameters; out: defect type label (LoF, gas pore, keyhole)
- materials/conditions: L-PBF Ti-6Al-4V coupons printed at laser power -20 % / +20 % and speed 0 / -40 % relative to recommended; high-resolution XCT (voxel size not transcribed here)
- reported-results: accuracies above (attributed); classification criteria from earlier papers vary between systems and scan voxel sizes, so applied to this data they performed unevenly (stated)
- stated-limitations: thresholds depend on process, system and XCT scan parameters; small (under 30 um) defects not labelled; one alloy and process
- training-data: 1970 manually labelled defects (70 % training, 30 % test)
- follow-up: Snell et al., Kasperovich et al., Vilaro et al. (earlier classification criteria for LoF vs pores, Table 1 of the paper)

### fibre-architecture-digital-twins-sfrp-review_utu_2026
- cite: Utu, I.-D.; Utu, D. (2026). From Fiber Architecture to Digital Twins: Characterization, Orientation Modeling, and Artificial Intelligence in Short Fiber-Reinforced Polymer Composites. Polymers 18(20):2589. doi:10.3390/polym18202589 (PMC13709233; author names checked on the PMC page)
- lang: en
- type: journal (review)
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC13709233/ (PMC article HTML; library/fibre-architecture-digital-twins-sfrp-review_utu_2026.html/.txt)
- found: 2026-11-12 WebSearch "fibre orientation X-ray computed tomography structure tensor short fibre composites comparison error estimation open access"
- areas: T06 (also T01 uncertainty propagation across scales)
- stages: O
- data-levels: D2-D3
- summary: Review of how fibre length, orientation, dispersion and defects in short-fibre composites are measured (optical method of ellipses and 3D micro-CT), predicted (Jeffery, Folgar-Tucker, anisotropic rotary diffusion, slow-kinetics models) and carried into process digital twins, with an error-source table for the measurement chain.
  CT descriptor extraction is grouped into texture-based methods (local structure tensor from image gradients averaged into orientation tensors; fast, robust, work when fibres are not individually resolved) and individual-fibre methods (segment, separate touching fibres, trace centre lines; give length, curvature, position).
  Notes that about 1 um voxels are typical for individual glass-fibre analysis, carbon fibres are harder (smaller diameter, lower contrast), orientation results can differ between algorithms on the same data, and the region-of-interest representativeness limits part-scale conclusions. States as obstacles: scarce paired process-microstructure-property datasets and lack of uncertainty propagation across scales.
- concepts: structure-tensor orientation; individual-fibre tracing; orientation tensor; optical method of ellipses with sign ambiguity; ROI representativeness; measurement-chain error table; digital shadow vs digital twin
- inputs/outputs: review; CT volumes to descriptors (orientation tensors, length distributions)
- materials/conditions: glass- and carbon-fibre thermoplastics mainly injection-moulded; a fibre detection rate of 93.7 % relative to optical ground truth is cited for a U-Net on a ceramic-matrix composite (secondary figure, same dataset family as siqueira_2021)
- reported-results: review statements only (attributed)
- stated-limitations: algorithm-dependent differences on the same data; lack of synthetic ground truth and round robins; lab CT trade-off between resolution and sample size
- follow-up: refs 14, 15, 61, 62, 65 of the review (CT fibre analysis and orientation algorithm comparison; includes Pinter-type comparison, not read)

