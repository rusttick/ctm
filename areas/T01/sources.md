# T01 sources

### monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021
- cite: Ferrucci, M.; Ametova, E.; Dewulf, W. (2021). Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography. Measurement Science and Technology 32(9). doi:10.1088/1361-6501/ac07db
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND-3.0 (accepted manuscript; stated to become CC BY-NC-ND after a 12-month embargo)
- read-copy: https://lirias.kuleuven.be/retrieve/9ead7390-5ed1-4087-8627-c204e30f355a (AAM, library/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.pdf)
- found: 2026-11-11 OpenAlex "simulation-based uncertainty evaluation computed tomography dimensional measurements virtual experiment"
- areas: T01
- stages: Q, D, C
- data-levels: D0 (needs projections plus geometry-parameter uncertainties) -> D2 (output is a voxel-wise grey-value distribution)
- summary: Monte Carlo reconstruction (MCR) follows the JCGM 101 Monte Carlo idea but varies only the reconstruction inputs on one fixed set of projections, instead of re-simulating the whole scan per trial.
  For each trial the instrument geometry parameters (source, axis, detector position and tilt) are sampled from their uncertainty distributions and the volume is reconstructed again.
  The result is a 4-D model: a grey-value distribution per voxel, reduced to three volumes (central value, lower and upper limit; mean +/- k*sigma or quantiles).
  Surface determination and bidirectional length measurement on the three volumes give an uncertainty interval for the length without analysing all N volumes.
  Extension sketch: scatter-estimate and detector-correction (dark/flat) uncertainty as perturbations of the projections.
- concepts: Monte Carlo reconstruction (MCR), Monte Carlo simulation (MCS), voxel-wise grey-value confidence limits, bidirectional vs unidirectional length, ISO50 threshold, instrument geometry uncertainty, filtered back-projection with non-standard geometry
- inputs/outputs: in: projections plus geometry parameter distributions (from the authors' sphere-based geometry calibration); out: voxel-wise central, lower and upper grey-value volumes, then surface-based length intervals
- materials/conditions: simulated only (10 mm cube tilted 45 deg and upright; impeller 50 mm; monochromatic, no scatter, no noise, 2000^2 detector, 0.2 mm pixels, magnification 20 and 6.7); 50 Monte Carlo trials limited by storage
- reported-results: MCR and MCS plane-to-plane intervals for the tilted cube agree to about 0.01 mm at 2000, 1000 and 500 pixel detectors (e.g. approx. 9.98 to 10.02 mm); small differences attributed to partial-volume effects
- stated-limitations: proof of concept with inefficient storage; only geometry uncertainty; ideal simulated physics; trials count (cites Hiller >200 trials; Wohlgemuth: 100 trials within 20 % of 2500-trial result)
- implementations-mentioned: ASTRA toolbox non-conventional geometry FDK; in-house ray tracer and MATLAB statistics
- follow-up: Ferrucci et al. review of model-based CT uncertainty; Wohlgemuth convergence study (doi:10.58286/25082)

### deep-ensembles-predictive-uncertainty_lakshminarayanan_2016
- cite: Lakshminarayanan, B.; Pritzel, A.; Blundell, C. (2017). Simple and scalable predictive uncertainty estimation using deep ensembles. Advances in Neural Information Processing Systems 30 (NIPS 2017); arXiv:1612.01474 (2016). doi:10.48550/arxiv.1612.01474
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://arxiv.org/pdf/1612.01474 (preprint)
- found: 2026-11-11 OpenAlex "deep ensembles predictive uncertainty estimation"
- areas: T01
- stages: Q
- data-levels: any (ML stage inside a pipeline; applies to D2/D3 inputs when the stage is a network)
- summary: Non-Bayesian recipe for predictive uncertainty of neural networks: train several networks of the same architecture from random initialisations with a proper scoring rule (negative log-likelihood or Brier score),
  optionally with adversarial-example smoothing, and combine them as a uniformly weighted mixture; for regression each network outputs a mean and a variance.
  Evaluates calibration with proper scoring rules and behaviour on inputs from unseen classes (out-of-distribution).
- concepts: proper scoring rule, Brier score, calibration, ensemble mixture of Gaussians, adversarial training (fast gradient sign), out-of-distribution entropy
- inputs/outputs: in: any supervised network and training set; out: predictive mean and variance or class probabilities that are better calibrated than a single network
- materials/conditions: benchmarks on regression toy data, UCI regression, MNIST, SVHN, ImageNet; no CT data
- reported-results: ensembles of about 5 networks gave better log-likelihood / Brier calibration than single networks and were competitive with approximate Bayesian methods on the stated benchmarks (attributed)
- stated-limitations: ensembles cost several times the training and inference of one network; calibration is evaluated on benchmarks, not tied to any measurand
- training-data: labelled training set of the task; ensemble members trained independently
- follow-up: Mehrtash 2020 (calibration for segmentation); Gal & Ghahramani 2016 (MC dropout)

### conformal-semantic-segmentation-posthoc_mossina_2024
- cite: Mossina, L.; Dalmau, J.; Andéol, L. (2024). Conformal semantic image segmentation: post-hoc quantification of predictive uncertainty. CVPR Workshops 2024. arXiv:2405.05145. doi:10.1109/cvprw63382.2024.00361
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://arxiv.org/pdf/2405.05145 (preprint)
- found: 2026-11-11 OpenAlex "conformal prediction segmentation guarantee uncertainty"
- areas: T01
- stages: Q, J
- data-levels: D2-D3 (any image/volume segmented by a pre-trained network that outputs per-pixel scores)
- summary: Split conformal prediction applied to a frozen segmentation network: a calibration set picks a threshold lambda so that the multi-label mask (all classes whose softmax exceeds 1-lambda per pixel)
  contains the true mask with a user-chosen risk level, using conformal risk control; the number of labels per pixel is shown as an uncertainty heatmap.
  Works with any model that returns per-pixel scores, including API-only models; gives marginal finite-sample coverage, not per-pixel conditional coverage.
- concepts: split conformal prediction, conformal risk control, nonconformity score, multi-label prediction set, calibration set exchangeability
- inputs/outputs: in: softmax maps, held-out calibration images with ground truth, risk level alpha; out: multi-label masks with a coverage guarantee, heatmap of set size
- materials/conditions: street-scene and similar 2-D benchmarks; no CT data
- reported-results: empirical coverage close to the target on the benchmark datasets; metrics for empirical validity are defined in the paper (details not extracted)
- stated-limitations: guarantee is marginal (averaged over test images) and needs exchangeable calibration data
- training-data: needs a labelled calibration set independent of the training set; no retraining
- implementations-mentioned: not stated in the pages read
- follow-up: Mossina & Friedrich 2025 morphological prediction sets (arXiv:2503.05618)

### confidence-calibration-segmentation_mehrtash_2020
- cite: Mehrtash, A.; Wells, W. M.; Tempany, C. M.; Abolmaesumi, P.; Kapur, T. (2020). Confidence calibration and predictive uncertainty estimation for deep medical image segmentation. IEEE Transactions on Medical Imaging 39(12):3868-3878. doi:10.1109/tmi.2020.3006437
- lang: en
- type: journal
- tier: T1
- copyright: FR (PMC author manuscript; licence not read)
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC7704933/ (PMC HTML, author manuscript)
- found: 2026-11-11 OpenAlex "deep ensembles predictive uncertainty estimation"
- areas: T01
- stages: Q, J
- data-levels: D2-D3 (volume segmentation networks); medical data in the paper, included because the calibration methodology is image-domain mathematics that transfers
- summary: Shows that U-Net style segmentation networks trained with batch normalisation and Dice loss give overconfident per-voxel probabilities, whereas cross-entropy gives better calibration at some cost in overlap.
  Proposes ensembling to calibrate Dice-trained networks, measures calibration with reliability diagrams and expected calibration error (ECE),
  and shows that the spread of class probabilities over a predicted structure flags out-of-distribution examples and predicts segmentation quality.
- concepts: expected calibration error, reliability diagram, Dice loss vs cross-entropy, model ensembling, Monte Carlo dropout (reviewed), out-of-distribution detection, segmentation quality prediction
- inputs/outputs: in: segmentation network(s) and a labelled test set; out: calibrated class probabilities, ECE, structure-level confidence
- materials/conditions: brain, heart and prostate MRI segmentation (medical; out of scope as data)
- reported-results: ensembling consistently improved calibration in the three applications (attributed; numbers not extracted)
- stated-limitations: not stated in the pages read
- training-data: labelled MRI volumes per application; ensembles of independently trained networks
- follow-up: Gal & Ghahramani 2016 (MC dropout); Lakshminarayanan 2016

### uncertainty-evaluation-machine-learning_thompson_2022
- cite: Thompson, A.; Jagan, K.; Sundar, A.; Khatry, R.; Donlevy, J.; Thomas, S.; Harris, P. (2021). Uncertainty evaluation for machine learning. NPL Report MS 34, National Physical Laboratory. doi:10.47120/npl.MS34
- lang: en
- type: report
- tier: T1
- copyright: FR (NPL: extracts may be reproduced with acknowledgement)
- read-copy: http://eprintspublications.npl.co.uk/9306/1/MS34.pdf (publisher report)
- found: 2026-11-11 OpenAlex "measurement uncertainty neural network GUM propagation metrology machine learning traceability"
- areas: T01
- stages: Q
- data-levels: any (ML regression stages; generic metrology setting)
- summary: NMI study of uncertainty-aware regression for ML-based measurement: Gaussian processes, Monte Carlo dropout and deep ensembles are tried on numerical test problems (random effects, missing data, extrapolation).
  From this the report derives metrology requirements: model bias and generalisability (validity of any uncertainty rests on them), capture of random effects and of insufficient data, propagation of input uncertainties (GUM / GUM-S1 viewpoint),
  and principled and scalable evaluation. The three methods are assessed against each requirement.
- concepts: aleatoric vs epistemic uncertainty, Gaussian process regression, MC dropout, deep ensembles with double-headed (mean, variance) networks, errors-in-variables, heteroscedastic noise, overfitting / underfitting checks
- inputs/outputs: in: training data (inputs, outputs, possibly input uncertainties); out: predictive mean and uncertainty plus a requirement-by-requirement assessment
- materials/conditions: synthetic regression problems; no CT
- reported-results: GP captured missing-data uncertainty best in extrapolation; deep ensembles with two heads estimated known aleatoric noise accurately and handled heteroscedastic noise but gave smaller uncertainty than GP in extrapolation; MC dropout (residual-based noise) was unreliable in the authors' tests (attributed)
- stated-limitations: no method propagates input-quantity uncertainties; combining model uncertainty with propagated input uncertainties beyond GUM-S1 is listed as open; scaling of GP is poor for large data
- training-data: small synthetic datasets
- follow-up: Bilson, Cox, Pustogvar 2025 (doi:10.1088/1681-7575/ae1bae, metrological framework for ML classification); Kendall & Gal 2017 (aleatoric + epistemic)

### total-risk-false-decision-alloy-correlation_kuselman_2018
- cite: Kuselman, I.; Pennecchi, F. R.; da Silva, R. J. N. B.; Hibbert, D. B.; Anchutina, E. (2018). Total risk of a false decision on conformity of an alloy due to measurement uncertainty and correlation of test results. Talanta 189:666-674. doi:10.1016/j.talanta.2018.07.049
- lang: en
- type: journal
- tier: T1
- copyright: FR (author accepted manuscript on institutional repository; repository states terms per record, publisher copyright)
- read-copy: https://iris.inrim.it/bitstream/11696/59855/7/REV_Kuselman_2018_Talanta_189.pdf (AAM)
- found: 2026-11-11 OpenAlex "conformity assessment multivariate multiple characteristics consumer's risk joint probability"
- areas: T01
- stages: Q, S
- data-levels: any (statistics on final per-characteristic results)
- summary: Computes the total probability of a wrong accept/reject decision for an item with several controlled characteristics when the measured results are correlated.
  Uses a matrix Bayesian approach: multivariate normal prior for the true characteristics (estimated from batch data incl. correlation matrix), multivariate normal likelihood of the test results, risk integrated over the acceptance region;
  distinguishes specific risk (for one item/batch with given results) and global risk (averaged over the population of items).
  Shows that ignoring correlation between two strongly correlated components changes the global risk. R code for the risk calculation is printed in the paper.
- concepts: specific vs global (consumer's and producer's) risk, multivariate normal prior, correlation matrix, total risk of false decision, acceptance region, Bayesian conformity
- inputs/outputs: in: tolerance limits per characteristic, measurement-uncertainty covariance, population mean and covariance of the characteristics, measured results; out: specific and global total risk
- materials/conditions: PtRh alloy with four controlled components, 100-batch data set (chemical testing; method is domain-free)
- reported-results: global total risk very small for this alloy; using all four correlated components vs only two practically independent ones changed the global risk significantly (attributed)
- stated-limitations: multivariate normal assumptions; approach demonstrated on a four-dimensional problem
- implementations-mentioned: R code in the paper
- follow-up: Kuselman et al. IUPAC/CITAC guide 2020/2023 (P0-06 false-decision-risks-multicomponent-iupac-citac_kuselman_2020; 2023 follow-up guide doi:10.1515/pac-2022-0801)

### experimental-uncertainty-3d-complex-geometry-ct_jimenez_2017
- cite: Jiménez, R.; Torralba, M.; Yagüe-Fabra, J. A.; Ontiveros, S.; Tosello, G. (2017). Experimental approach for the uncertainty assessment of 3D complex geometry dimensional measurements using computed tomography at the mm and sub-mm scales. Sensors 17(5):1137. doi:10.3390/s17051137
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC5470813/ (PMC HTML)
- found: 2026-11-11 OpenAlex "bootstrap uncertainty industrial computed tomography dimensional"; web search for PMC id
- areas: T01 (P0-09 holds a different Jiménez entry)
- stages: Q, R, I
- data-levels: D2-D3 (needs reconstructed volume plus surface extraction); calibration artefacts scanned beforehand
- summary: Experimental uncertainty route for CT measurements of parts that cannot be calibrated on a more accurate system (internal or miniature complex geometry), i.e. where ISO 15530-3 substitution is not available.
  The system's maximum permissible error (MPE) is determined from several calibrated reference artefacts (spheres, internal and external features, different materials, sizes, orientations) and used as a global error term in an adaptation of the ISO 14253-2 budget (u_ref, repeatability u_p, scale u_b1, residual bias u_b2, etc.).
  Compared against VDI/VDE 2630-2.1 budgets on a dog-bone test part and a dental file, with two surface extraction strategies (ISO50 vs local adaptation with bias-compensated offset).
- concepts: MPE-based uncertainty, ISO 14253-2 adaptation, VDI/VDE 2630-2.1 budget (u_ref, u_p, u_w, u_b), surface extraction strategy as uncertainty source, bias compensation
- inputs/outputs: in: calibrated artefact measurements, repeated CT scans of the part; out: U95 (k=2) per measurand
- materials/conditions: micro-CT, polymer dog-bone and miniature dental file (steel-like), mm and sub-mm features; surface extraction ISO50 (CT1) vs offset-compensated (CT2)
- reported-results: for the dog-bone, U95 from MPE-based method about 7.5 to 9.9 micrometre vs about 5 to 6 um under VDI/VDE 2630-2.1 (approximate; Tables 4 and 5, attributed); u_ref dominates both (4 vs 2.6 um)
- stated-limitations: MPE is a global expression valid inside the calibrated dimensional range; uses only the artefact set measured
- follow-up: Yagüe-Fabra et al. 2018 surface extraction influence (doi:10.1016/j.procir.2018.04.036)

### bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019
- cite: Chapdelaine, C. (2019). Bayesian iterative reconstruction methods for 3D X-ray computed tomography. PhD thesis, Université Paris-Saclay (NNT 2019SACLS092), HAL tel-02110033v2.
- lang: en
- type: thesis-phd
- tier: T2
- copyright: FR (HAL thesis; no open licence read)
- read-copy: https://theses.hal.science/tel-02110033v2/file/78114_CHAPDELAINE_2019_archivage.pdf (thesis repository)
- found: 2026-11-11 OpenAlex "reconstruction uncertainty per-voxel Bayesian X-ray tomography posterior sampling"
- areas: T01 (also bears on stage D, T08)
- stages: Q, D, J
- data-levels: D0-D1 (projections in, volume with per-voxel posterior variance out)
- summary: Industrial (aerospace-part) CT reconstruction as a Bayesian problem. Chapters cover GPU matched/unmatched projector pairs, a Gauss-Markov-Potts prior for joint reconstruction and segmentation of piecewise-constant parts,
  an "error-splitting" forward model for polychromatic effects (scatter, beam hardening) with variance terms for measurement and linear-model uncertainty,
  and in chapter 6 a variational Bayesian algorithm that returns the posterior mean and per-voxel posterior variances (the uncertainty of the reconstruction) jointly with the volume.
  The diagonal of the posterior covariance is computed on the fly with "squared" projector/backprojector operators; this needs a matched projector/backprojector pair.
- concepts: posterior mean vs MAP, variational Bayesian approach (VBA), JMAP, Gauss-Markov-Potts prior, error-splitting forward model, separable footprint projector, matched pair, voxel-wise posterior variance
- inputs/outputs: in: projections plus geometry; out: reconstruction, class segmentation, per-voxel variance (in a region of interest)
- materials/conditions: simulated (Shepp-Logan, piecewise-constant phantoms, 256^3 voxels) and aerospace part data; computational limits stated for large volumes
- reported-results: VBA gave smoother contours and converged faster than JMAP on simulated data (attributed)
- stated-limitations: memory cost higher than JMAP so uncertainty only in a small region of interest; the authors state the uncertainty estimate needs improvement and real-data application remains to be done
- implementations-mentioned: GPU projector/backprojector code (own); not released per pages read
- follow-up: Fessler 1996 (voxel variance of penalised-likelihood); Perrone-style confidence regions on MAP (cited as [Per17])

### geometry-misalignment-uncertainty-model-ct_ametova_2018
- cite: Ametova, E.; Ferrucci, M.; Chilingaryan, S.; Dewulf, W. (2018). A computationally inexpensive model for estimating dimensional measurement uncertainty due to X-ray computed tomography instrument misalignments. Measurement Science and Technology 29(6):065007. doi:10.1088/1361-6501/aab1a1
- lang: en
- type: journal
- tier: T1
- copyright: FR (IOP accepted manuscript on KU Leuven Lirias; no licence text in the copy)
- read-copy: https://lirias.kuleuven.be/retrieve/499566 (AAM)
- found: 2026-11-11 OpenAlex "Ametova Dewulf computed tomography uncertainty review model-based"; web search for open copy
- areas: T01 (P0-07 cites it as a follow-up only)
- stages: Q, C
- data-levels: D0 (geometry parameters) -> D2 (edge positions in reconstructed volume); needs CAD surface points
- summary: A cheap surrogate for the Monte Carlo-by-simulation uncertainty route: instead of simulating and reconstructing each trial, surface points taken from the CAD model are forward-projected with the aligned geometry and back-projected with a misaligned geometry,
  giving the displacement of reconstructed edges caused by each geometry error. Sphere-centre distances and radii derived from the displaced points were compared with simulated and experimental CT data.
  Geometry-parameter uncertainties (from the authors' sphere-phantom calibration) can then be sampled in a Monte Carlo loop at a small cost per trial.
- concepts: geometrical error model, forward/back-projection of surface points, instrument misalignment (source, stage axis, detector), Monte Carlo by simulation, Gaussian sphere fit
- inputs/outputs: in: CAD surface points, nominal and perturbed geometry parameters; out: predicted edge displacement and dimensional error per measurand
- materials/conditions: object of spheres in a defined arrangement (simulated and one experimental scan); single-run time reported about 1 s (MATLAB, laptop CPU) versus tens of minutes to hours for a full simulated scan
- reported-results: predicted edge errors agreed with errors in simulated and experimental reconstructions for the sphere object (attributed; numeric agreement not extracted)
- stated-limitations: only a simple object and some geometry parameters tested; extension to other parameters and objects is future work
- follow-up: Ferrucci, Ametova, Dewulf 2021 MCR (entry in this file)

### segmentation-free-ct-geometric-inspection_petro_2021
- cite: Petrò, S.; Pagani, L.; Moroni, G. (2021). Conformance and nonconformance in segmentation-free X-ray computed tomography geometric inspection. Precision Engineering 70 (preprint March 2021). doi:10.1016/j.precisioneng.2021.03.019
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND-4.0 (stated on the repository copy)
- read-copy: https://re.public.polimi.it/bitstream/11311/1168494/1/ (Polimi IRIS, author preprint)
- found: 2026-11-11 OpenAlex "decision rule guard band conformity many characteristics first article inspection"
- areas: T01 (P0-02 and P0-07 hold other Moroni/Petrò papers)
- stages: Q, N, S
- data-levels: D2-D3 (grey-value volume compared with a volumetric nominal; no surface determination)
- summary: Conformance verification of a part directly from the XCT grey values without segmentation.
  The nominal geometry and tolerance are expressed as voxelised maximum- and minimum-material continua; the verification uses the mutual information shared between the measured grey-value image and this nominal volumetric representation, and outputs a conformance statement rather than a measured value.
  Because there is no measurand, GUM-style uncertainty and the usual decision rules do not apply; consumer's and producer's risks are estimated instead by simulation: kernel density estimates of the grey values in inner and outer shells give a numerical model from which size deviations are simulated.
- concepts: mutual information, maximum/minimum material continuum, inner and outer shell grey-value distributions, kernel density estimation, consumer's / producer's risk, risk-based decision rule in place of uncertainty, volumetric tolerance
- inputs/outputs: in: XCT volume registered to nominal voxel model with tolerance; out: conformance / nonconformance statement with estimated risks
- materials/conditions: additive-manufactured part and a calibrated artefact case study (details not extracted)
- reported-results: consistent results on the case studies; the approach was more conservative in declaring conformance than the conventional segment-and-compare approach (attributed)
- stated-limitations: a detailed comparison with the conventional approach is still needed; risk evaluation is simulation-based and a-posteriori
- follow-up: Moroni et al. earlier mutual-information papers (cited therein; see P0-02 moroni_2017 entries)

### uncertainty-attribution-medical-imaging-pipelines_feiner_2023
- cite: Feiner, L. F.; Menten, M. J.; Hammernik, K.; Hager, P.; Huang, W.; Rueckert, D.; Braren, R. F.; Peeken, J. C. (2023). Propagation and attribution of uncertainty in medical imaging pipelines. UNSURE 2023 Workshop, Lecture Notes in Computer Science 14291:1-11; arXiv:2309.16831. doi:10.1007/978-3-031-44336-7_1
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://arxiv.org/pdf/2309.16831 (preprint)
- found: 2026-11-11 OpenAlex "propagation of uncertainty through image processing pipeline"
- areas: T01
- stages: Q, D, J
- data-levels: any (cascade of learned stages: reconstruction followed by interpretation); data is medical MR, included because the propagation scheme is image-domain mathematics
- summary: Propagates predictive uncertainty through a cascade of two learned models by Monte Carlo sampling: samples from the first model's output distribution (pixel-wise independent normal, from aleatoric heads) are fed to the second model,
  and the joint uncertainty of the final prediction is aggregated; contributions of each stage to the final aleatoric uncertainty are reported separately.
- concepts: uncertainty propagation through model cascades, aleatoric contribution per stage, Monte Carlo sampling through a network, pixel-wise independence assumption
- inputs/outputs: in: undersampled raw data, two trained networks with variance outputs; out: final prediction with joint uncertainty and per-stage contribution
- materials/conditions: accelerated MR reconstruction followed by brain-volume or knee-side prediction (medical; out of scope as data)
- reported-results: propagated uncertainty correlated with input uncertainty; relative stage contributions quantified (attributed)
- stated-limitations: spatial correlation of pixel uncertainties not captured; epistemic uncertainty not included; calibration of pipeline uncertainty unresolved; no agreed metric for comparing propagation methods
- training-data: paired training data for each stage (public MR datasets)
- follow-up: Mehrtash 2020; Lakshminarayanan 2016 (entries in this file)

### defect-detectability-pod-traditional-dl_yosifov_2023
- cite: Yosifov, M.; Weinberger, P.; Reiter, M.; Fröhler, B.; De Beenhouwer, J.; Sijbers, J.; Kastner, J.; Heinzl, C. (2023). Defect detectability analysis via probability of defect detection between traditional and deep learning methods in numerical simulations. 12th Conference on Industrial Computed Tomography (iCT 2023), Fürth; e-Journal of Nondestructive Testing 28(2). doi:10.58286/27716 (Zenodo doi:10.5281/zenodo.8098318)
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0 (Zenodo record)
- read-copy: https://zenodo.org/records/8098319/files/Miroslav%20Yosifov%20_iCT2023_2.pdf (Zenodo author deposit)
- found: 2026-11-11 OpenAlex "probability of detection hit-miss model-assisted POD computed tomography"
- areas: T01 (P0-08 holds another Yosifov entry; overlaps stage O in T06)
- stages: P, O, Q
- data-levels: D2-D3 (detection on reconstructed volumes; simulated)
- summary: Hit/miss probability-of-detection (POD) curves from numerically simulated XCT of aluminium cylinder-head specimens containing six defect types with controlled size, shape and position (SimCT simulator).
  Compares k-means, watershed, Otsu thresholding (2-D) with U-Net, V-Net and a modified 3D U-Net (3-D) as the detector; reports POD curves, smallest detected and largest undetected defect size per defect type.
  Motivation: faster scans with fewer projections raise noise, so detection limits must be characterised per scan setting.
- concepts: hit/miss POD, detection limit (a90-style size limits), simulated ground truth, segmentation as detector, numerical XCT simulation
- inputs/outputs: in: simulated volumes with known defect inventory; out: POD curve and detection limit per defect type and segmentation method
- materials/conditions: aluminium cylinder-head model, simulated; defects around 400 micrometre become hard to segment in the noisy data
- reported-results: watershed had higher detectability than k-means and Otsu in 2-D but over-segmented; CNN methods raised detection counts, strongly for irregular shapes (attributed)
- stated-limitations: ground truth built from simplified defect models; task-specific uncertainty not yet treated; manual segmentation improved detectability but is slow
- training-data: CNNs trained on the simulated volumes (details not extracted)
- implementations-mentioned: SimCT (simulation tool; commercial-origin mention only as a fact)
- follow-up: Yosifov et al. 2022 NDT&E Int. POD from simulation (doi:10.1080/10589759.2022.2071892)

### uncertainty-xct-am-dimensional_zanini_2021
- cite: Zanini, F.; Savio, E.; Carmignato, S. (2021). Uncertainty determination of X-ray computed tomography dimensional measurements of additively manufactured metal lattice structures. euspen's 21st International Conference & Exhibition, Copenhagen, June 2021 (2-page paper). doi:10.5281/zenodo.6323597
- lang: en
- type: conference
- tier: T2
- copyright: FR (Zenodo record states "License Not Specified"; euspen conference paper)
- read-copy: https://zenodo.org/records/6323598/files/ (Zenodo deposit by the author group)
- found: 2026-11-11 OpenAlex "task-specific measurement uncertainty X-ray computed tomography substitution method calibrated workpiece"
- areas: T01
- stages: Q, R
- data-levels: D2-D3 (repeated scans in several orientations plus a simple calibrated standard)
- summary: Applies the "multiple measurements approach" (orientation-randomised repeated measurements, adapted from CMM practice and refined in the EUCoM project; the ISO/TS 15530-2 idea) to CT of Ti6Al4V lattice struts,
  where a substitution reference object cannot be calibrated for non-accessible features.
  Systematic CT errors (geometry errors, artefacts) are randomised by scanning the workpiece in five orientations and taking the variance of the results; scale errors are corrected with a simple calibrated length/form standard (six 1 mm spheres on a carbon-fibre support), which need not resemble the part.
  Validated on a dismountable reference sample with 0.4 mm pins calibrated on a tactile CMM; E_n < 1 for all pins; expanded uncertainty close to that of the substitution approach.
- concepts: multiple measurements approach, substitution approach (VDI/VDE 2630-2.1), orientation randomisation, calibrated sphere standard for scale correction, normalised error E_n, EUCoM project
- inputs/outputs: in: scans of the part in five orientations, scans of a calibrated standard; out: corrected values and expanded uncertainty per feature
- materials/conditions: Ti6Al4V LPBF lattice, nominal strut 0.4 mm, 180 kV, 38 uA, 2 s exposure, voxel 9 um
- reported-results: E_n below 1 for all pins; expanded uncertainty very close to that of substitution; the authors note substitution should also include texture and form effects that differ in the reference object
- stated-limitations: short paper; extension to further geometries not shown
- follow-up: EUCoM project outputs (eucom-empir.eu); ISO/TS 15530-2 (P0-06 iso-ts-15530-2-multiple-orientations_iso_2026)

### eucom-final-publishable-report_euramet_2022
- cite: EUCoM consortium (coordinator Balsamo, A., INRIM) (2022). Final publishable report, EMPIR 17NRM03 EUCoM "Standards for the evaluation of the uncertainty of coordinate measurements in industry". EURAMET/EMPIR, 25 pp.
- lang: en
- type: report
- tier: T1
- copyright: FR (public EMPIR report, status PU)
- read-copy: http://eucom-empir.eu/wp-content/uploads/sites/20/2022/07/06_Final_Publishable_Report_17NRM03-v4.pdf (project website; robots.txt allows)
- found: 2026-11-11 lead from Zanini 2021 (euspen) -> project website
- areas: T01 (not in Phase 0)
- stages: Q, R, N
- data-levels: D4 point cloud level (CMM-derived; project states the methods may extend to CT); D2-D3 when applied to CT through surface determination
- summary: Three standardisable methods for task-specific uncertainty of coordinate measurements.
  Method A (a posteriori, type A): repeat the measurement of the actual workpiece in four orientations (home plus 90 deg rotations about each axis, 3 to 5 repeats each), separate geometry and repeatability effects by ANOVA,
  add probe-system error from a calibrated test sphere (ISO 10360-5 style) and scale error from a few calibrated length standards (ISO 10360-2 style); for form-type measurands ANOVA is applied per point (signed local deviations) or, if raw points are hidden, with a maximum-entropy symmetric assumption; spreadsheets released.
  Method B1 (a priori, NPL): point-cloud uncertainty as a 3m x 3m covariance matrix from a reduced geometry-error model (scale and squareness errors) with spatial correlation controlled by a length scale, tuned so that the machine is plausibly consistent with its ISO 10360 MPEs, then propagated by sensitivity matrices (look-up tables).
  Method B2 (a priori, ATH): reduce the point cloud to an "essential set" of points equal to the feature's degrees of freedom (e.g. four points for flatness) giving closed-form equations, with distance errors bounded by E_L,MPE.
  Validation (D3/D4) compared methods with reference uncertainties via normalised error E_n. The report states a slight adaptation of method A was tested on CT with encouraging results.
- concepts: type A / type B evaluation, ANOVA of orientation x repeat x point, point-cloud covariance, spatially correlated error model, essential point set, sensitivity matrices, maximum entropy, E_n validation, ISO 15530-2 / -5 plans
- inputs/outputs: method A in: repeated multi-orientation measurements plus sphere and length-standard measurements; out: value and uncertainty by spreadsheet. B1/B2 in: nominal points, MPEs; out: a priori uncertainty
- materials/conditions: tactile CMM; prismatic and freeform artefacts; CT only mentioned as an adaptation test
- reported-results: ISO/TC 213 WG 10 accepted method A as input and ISO 15530-2 moved from preliminary to regular project (attributed to report); B methods under scrutiny for a possible ISO 15530-5
- stated-limitations: method A needs 90-degree reorientation (large heavy parts impractical) and is blind to probe sampling combined with form error and to unsynchronised thermal effects, which method B handles
- implementations-mentioned: spreadsheets on Zenodo doi:10.5281/zenodo.6563175 (open software) and open data doi:10.5281/zenodo.6563144
- follow-up: D1, D2, D3-D4 reports (entries below); Forbes 2021 Measurement: Sensors papers (doi:10.1016/j.measen.2021.100304, 100302); Płowucha 2020 (doi:10.24425/mms.2020.134843); Rosner 2021 (doi:10.1016/j.measen.2021.100323); Sato 2022 practical DoE (doi:10.1142/9789811242380_0023)

### eucom-d1-report_euramet_2022
- cite: Sato, O.; Balsamo, A. (2021/2022). EUCoM Deliverable D1: report describing the procedure for a posteriori (type A) evaluation of measurement uncertainty. EMPIR 17NRM03, 33 pp.
- lang: en
- type: report
- tier: T1
- copyright: FR (public deliverable)
- read-copy: http://eucom-empir.eu/wp-content/uploads/sites/20/2022/07/EUCoM-D1-v2.pdf
- found: 2026-11-11 EUCoM public reports page
- areas: T01
- stages: Q, R
- data-levels: D4 (point-based); cites an X-ray CT application of the approach
- summary: Step-by-step procedure for method A: measurements on the workpiece in several orientations, measurements of length standards, measurements of a test sphere; then calculation of the uncorrected value, average scale error E_S, probe size error E_D, probe location error, and ANOVA-based combination into the expanded uncertainty with a spreadsheet.
  The report notes uses: calibrating workpieces that later serve in ISO 15530-3, and conformity verification under ISO 14253-1.
- concepts: method A procedure, scale error E_S, probe size and location errors, ANOVA variance components, calibrated workpiece production
- inputs/outputs: in: orientation-repeat measurement table, standard measurements; out: corrected value, uncertainty
- materials/conditions: tactile CMM with probing systems
- reported-results: see validation entry
- stated-limitations: validated for tactile CMMs only; other systems "may be applicable"
- follow-up: Zanini et al. 2021 multiple-measurement CT (entry in this file)

### eucom-d2-report_euramet_2022
- cite: Forbes, A.; Płowucha, W.; Balsamo, A. (2022). EUCoM Deliverable D2: guidelines on uncertainty of coordinate measurements a priori using type B evaluation. EMPIR 17NRM03, 207 pp.
- lang: en
- type: report
- tier: T1
- copyright: FR (public deliverable)
- read-copy: http://eucom-empir.eu/wp-content/uploads/sites/20/2022/07/EUCoM-D2-v2_compressed.pdf (table of contents and introduction read; sections B1 and B2 not read in full)
- found: 2026-11-11 EUCoM public reports page
- areas: T01
- stages: Q, N
- data-levels: D4
- summary: Full guideline for the two a priori methods: input uncertainties from ISO 10360 characteristics (E_L, P_Size, P_Form, L_Dia), sensitivity coefficients, Method B1 (Gaussian-process style spatially correlated geometry-error model giving point-cloud covariance) and Method B2 (essential-point closed forms), with worked cases for common features.
- concepts: type B evaluation, sensitivity coefficients, point-cloud variance matrix, Gaussian-associated features
- inputs/outputs: in: nominal probing points, MPE or measured characteristics; out: uncertainty before any measurement
- stated-limitations: not read in depth in this pass

### eucom-d3-d4-report_euramet_2022
- cite: Frese, J.; Neuschaefer-Rube, U.; Bartscher, M.; Balsamo, A. et al. (2022). EUCoM Deliverables D3 and D4: validation report describing results of uncertainty evaluations (against the GUM) of the developed methods, prismatic and freeform. EMPIR 17NRM03, 73 pp.
- lang: en
- type: report
- tier: T1
- copyright: FR (public version)
- read-copy: http://eucom-empir.eu/wp-content/uploads/sites/20/2022/07/EUCoM-D3-D4-combined-Public-version-v3_compressed.pdf
- found: 2026-11-11 EUCoM public reports page
- areas: T01
- stages: Q, R
- data-levels: D4
- summary: Measurement campaign on prismatic and freeform artefacts (connecting rod, hyperbolic paraboloid and others) by consortium partners; uncertainties from methods A, B1, B2 are compared with reference uncertainties and with each other using the normalised error E_n (ISO/IEC 17043).
- concepts: E_n comparison of uncertainties, intra- and inter-method consistency, freeform variability of method-A uncertainty
- reported-results: method A mostly agreed with reference data and was internally consistent, tending to be higher than reference values; some cases showed A possibly too high (very low E_n scores) and A-vs-A comparisons failed more often than A-vs-reference, which the report says may indicate underestimation, with follow-up strongly recommended; B1 (tested on the hyperbolic paraboloid) gave higher uncertainty than reference or method A (attributed)
- stated-limitations: four-orientation effort for method A; geometry error u_geo identified as main cause of variability on freeform parts

### cmm-influence-factors-length-uncertainty_forbes_2024
- cite: Forbes, A. (2024/2025). CMM influence factors and uncertainty associated with length measurement. Applied Sciences 15(1):271. doi:10.3390/app15010271
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: http://eucom-empir.eu/wp-content/uploads/sites/20/2025/01/Forb24-CMMInfluenceFactors.pdf (publisher PDF hosted by the project)
- found: 2026-11-11 EUCoM publications page
- areas: T01
- stages: Q
- data-levels: D4 (point cloud); the point-cloud covariance idea is source-agnostic
- summary: GUM-based, direct (no optimisation, no Monte Carlo) evaluation of the covariance of a measured point cloud and of distances derived from it.
  Coordinate errors are written as explicit functions of influence factors (kinematic errors, probing); kinematic and probing errors are modelled as Gaussian processes with few hyper-parameters (amplitude, length scale), describing plausible departure of an error-corrected machine from its model.
  The resulting length-measurement uncertainty is compared directly with the length MPE statement.
- concepts: Gaussian-process error model, point-cloud variance matrix, length-scale hyper-parameter, law of propagation of uncertainty, length measurement capability vs MPE
- inputs/outputs: in: nominal point positions, hyper-parameters; out: point-cloud covariance, length uncertainty
- materials/conditions: CMM; no CT data
- stated-limitations: models plausible behaviour, not error correction; approximate by design
- follow-up: Forbes 2021 numerical artefacts with spatially correlated form errors (doi:10.1016/j.measen.2021.100302), approximate CMM models (doi:10.1016/j.measen.2021.100304) - ScienceDirect, not fetched

### sensitivity-gaussian-associated-features_forbes_2022
- cite: Forbes, A. (2022). Sensitivity analysis for Gaussian-associated features. Applied Sciences 12(6):2808. doi:10.3390/app12062808
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: http://eucom-empir.eu/wp-content/uploads/sites/20/2025/01/Forb22-SensitivityMatrices.pdf (publisher PDF hosted by the project)
- found: 2026-11-11 EUCoM publications page
- areas: T01
- stages: Q, N
- data-levels: D4 (fitted features from point clouds)
- summary: Computes sensitivity matrices for least-squares (Gaussian-associated) fitted features (planes, spheres, cylinders, cones, circles, partial features) so that the covariance of fitted parameters follows from the point-cloud covariance by the GUM law of propagation.
  Tables give a priori uncertainties of fitted parameters for a proposed point layout when the point covariance is a multiple of the identity; the matrices serve general covariances. No optimisation or Monte Carlo is needed; spreadsheet implementable.
- concepts: sensitivity matrix, variance matrix of feature parameters, Gaussian (least-squares) association, partial features, a priori strategy planning
- inputs/outputs: in: point layout and point covariance; out: covariance of feature parameters
- materials/conditions: generic coordinate data
- follow-up: EUCoM D2 report (entry in this file)

### conformal-prediction-gentle-introduction_angelopoulos_2021
- cite: Angelopoulos, A. N.; Bates, S. (2023). Conformal prediction: a gentle introduction. Foundations and Trends in Machine Learning 16(4):494-591; arXiv:2107.07511 (2021). doi:10.1561/2200000101
- lang: en
- type: journal
- tier: T1
- copyright: FR (arXiv preprint)
- read-copy: https://arxiv.org/pdf/2107.07511 (preprint, abstract and structure read; not read in full)
- found: 2026-11-11 OpenAlex "gentle introduction to conformal prediction"
- areas: T01
- stages: Q
- data-levels: any (post-hoc wrapper around any trained predictor)
- summary: Tutorial on conformal prediction: a calibration set of held-out labelled examples turns any pre-trained predictor into prediction sets or intervals with a user-chosen coverage (for example 90 %) that holds in finite samples without distributional or model assumptions (marginal coverage under exchangeability).
  Covers split conformal recipes, conformalised quantile regression for adaptive intervals, conditional-coverage limits, and extensions to structured outputs, covariate shift, outliers and abstention; Python code samples.
- concepts: split conformal prediction, nonconformity score, calibration set, marginal vs conditional coverage, conformalised quantile regression, covariate shift, exchangeability
- inputs/outputs: in: black-box model, calibration data, miscoverage level; out: prediction sets or intervals with coverage guarantee
- materials/conditions: domain-free
- stated-limitations: guarantee is marginal and rests on exchangeability of calibration and test data; exact conditional coverage is impossible in general (stated in the text)
- training-data: needs labelled calibration data separate from training data
- implementations-mentioned: Python code samples in the text

### dropout-bayesian-approximation_gal_2015
- cite: Gal, Y.; Ghahramani, Z. (2016). Dropout as a Bayesian approximation: representing model uncertainty in deep learning. Proc. 33rd International Conference on Machine Learning (ICML), PMLR 48; arXiv:1506.02142 (2015).
- lang: en
- type: conference
- tier: T2
- copyright: FR (arXiv preprint)
- read-copy: https://arxiv.org/pdf/1506.02142 (preprint, abstract and introduction read)
- found: 2026-11-11 lead from Mehrtash 2020 and NPL MS 34
- areas: T01
- stages: Q
- data-levels: any
- summary: Shows that training a network with dropout can be read as approximate variational inference in a deep Gaussian process; keeping dropout active at test time and averaging several stochastic forward passes gives a predictive mean and a model (epistemic) uncertainty estimate without retraining.
- concepts: Monte Carlo dropout, approximate Bayesian inference, epistemic uncertainty, predictive log-likelihood
- inputs/outputs: in: network trained with dropout; out: predictive distribution from repeated stochastic passes
- reported-results: improved predictive log-likelihood and RMSE over then-current methods on regression and MNIST tasks (attributed); NPL MS 34 found the residual-based MC-dropout variant unreliable in its tests
- stated-limitations: captures model (parameter) uncertainty, not input noise unless extended (see Kendall and Gal 2017 cited in NPL MS 34)

### uncertainty-quantification-deep-learning-review_abdar_2020
- cite: Abdar, M. et al. (2021). A review of uncertainty quantification in deep learning: techniques, applications and challenges. Information Fusion 76:243-297; arXiv:2011.06225 (2020). doi:10.1016/j.inffus.2021.05.008
- lang: en
- type: journal
- tier: T1
- copyright: FR (arXiv preprint)
- read-copy: https://arxiv.org/pdf/2011.06225 (preprint, abstract read)
- found: 2026-11-11 OpenAlex "uncertainty quantification deep learning review"
- areas: T01
- stages: Q
- data-levels: any
- summary: Survey of UQ methods in deep learning, centred on Bayesian approximation (including MC dropout) and ensemble learning, their use in computer vision, image processing, medical image analysis and reinforcement learning, and open research challenges.
- concepts: Bayesian approximation, ensembles, MC dropout, epistemic vs aleatoric, UQ evaluation
- stated-limitations: survey; not tied to metrology or traceability

