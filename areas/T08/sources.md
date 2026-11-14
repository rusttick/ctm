### polyenergetic-statistical-reconstruction_elbakri_2002
- cite: Elbakri, I.A.; Fessler, J.A. (2002). Statistical image reconstruction for polyenergetic X-ray computed tomography. IEEE Trans. Med. Imaging 21(2):89-99. doi:10.1109/42.993128
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://web.eecs.umich.edu/~fessler/papers/lists/files/jour/02/pre/tmi,sir.pdf (author preprint, no terms stamp; library/polyenergetic-statistical-reconstruction_elbakri_2002.pdf/.txt)
- found: 2026-11-13 WebSearch "arXiv model-based iterative reconstruction penalized likelihood polychromatic X-ray CT metal"
- areas: T08 (cross-ref T03 beam hardening)
- stages: D, B
- data-levels: D0 (raw counts with blank scan; needs spectrum and detector sensitivity)
- summary: Penalised-likelihood reconstruction with a polyenergetic forward model: each voxel's attenuation is density times a known energy-dependent mass attenuation of a small number of non-overlapping materials (soft tissue and bone in the paper).
  Poisson measurement model with blank-scan factor and known background (scatter) term; penalised weighted least squares variant for pre-log data; ordered-subsets algorithm, monotone with one subset.
  Medical origin; transfers because the physical model (spectrum, material basis, Poisson counts) is source-agnostic.
- concepts: penalized likelihood, ordered subsets (OS), PWLS-OS, polyenergetic model, mass-attenuation basis, blank scan, background term r_i, monotonic convergence
- inputs/outputs: in: raw photon counts, blank scan, source spectrum x detector response, mass attenuation functions per material; out: per-voxel density map per material
- materials/conditions: simulated phantoms with bone and soft tissue; monoenergetic comparison; segmentation into materials assumed known/estimated
- reported-results: reduced beam-hardening artefacts vs conventional FBP in simulation (attributed)
- stated-limitations: needs a known spectrum and a material class per voxel; long compute; simulation only
- implementations-mentioned: none given
- follow-up: De Man 2001 (iterative ML polychromatic, IEEE TMI 20:999); Erdogan & Fessler 1999 (ordered subsets for transmission)

### ring-artifacts-implicit-neural-representation-sinogram_shi_2024
- cite: Shi, L.; Jiang, X.; Liu, Y.; Liu, C.; Yang, P.; Guo, S.; Zhao, X. (2024/2025). Ring artifacts removal based on implicit neural representation of sinogram data. arXiv:2409.15731 (v3, 30 Jun 2025)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2409.15731 (preprint v3; library/ring-artifacts-implicit-neural-representation-sinogram_shi_2024.pdf/.txt)
- found: 2026-11-13 WebSearch "arXiv ring artifact removal sinogram tomography flat-field correction stripe removal method"
- areas: T08 (cross-ref T03 volume-domain ring methods)
- stages: B
- data-levels: D0-D1 (sinogram / projection domain)
- summary: Splits the sinogram into an ideal sinogram and a stripe-artefact component, each parameterised by an implicit neural representation (coordinate-network with hash-style feature codes); defective pixel responses and angle-direction stripe features are fitted together per scan under an optimisation constraint, with no labelled data (unsupervised, per-sample).
  Positions itself against detector calibration (dark/flat/bad pixel), sinogram filtering, image-domain polar post-processing, dual-domain iterative and supervised methods.
- concepts: implicit neural representation (INR), stripe / ring artefact separation, defective pixel, unsupervised sinogram correction, PSNR/SSIM evaluation
- inputs/outputs: in: sinogram with stripes; out: corrected sinogram (then FBP)
- materials/conditions: simulated fan-beam sinograms with injected stripes and dead pixels; real data also used; low-dose public dataset with simulated stripes (medical images as phantoms)
- reported-results: highest PSNR/SSIM among compared methods on simulated sets (authors' statement; numbers not recorded here)
- stated-limitations: per-scan optimisation cost; evaluated mostly on simulated stripe patterns
- training-data: none (unsupervised, fitted per scan)
- implementations-mentioned: not stated in the text read
- follow-up: dual-domain regularization (T03 entry dual-domain-regularization-ring-artifact-ct_zhu_2024)

### ring-artifact-removal-scintillator-variations_vagberg_2017
- cite: Vågberg, W.; Larsson, J.C.; Hertz, H.M. (2017). Removal of ring artifacts in microtomography by characterization of scintillator variations. Opt. Express 25(19):23191-23198. doi:10.1364/OE.25.023191
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://www.aphys.kth.se/polopoly_fs/1.754473.1600689957!/Article.pdf (author-hosted copy of the published article; plain copyright line only; library/ring-artifact-removal-scintillator-variations_vagberg_2017.pdf/.txt)
- found: 2026-11-13 WebSearch "Vo Atwood Drakopoulos ... ring artifacts" (side lead)
- areas: T08 (P0-08 detector physics)
- stages: B
- data-levels: D0 (needs spectrum-dependent detector calibration series)
- summary: Ring artefacts left after flat-field correction are attributed to the combination of beam hardening and fine-scale thickness variation of a powder scintillator screen: the detector response is spectrum-dependent per pixel.
  Method: image a series of filter thicknesses, fit per pixel a physical response model R(T_f, T_s, t) (spectrum x filter attenuation x scintillator conversion/absorption, gain, dark) for local scintillator thickness and gain, then correct projections using that per-pixel energy-dependent response.
- concepts: flat-field correction residual, energy-dependent detector response, scintillator thickness map, per-pixel inverse problem, Swank conversion/transfer expression
- inputs/outputs: in: filter-series calibration images, source spectrum, projections; out: per-pixel thickness and gain maps; projections with reduced ring artefacts
- materials/conditions: 60 kV liquid-metal-jet microfocus source, 9 um CCD with 15 um Gd2O2S screen (equipment named as fact only); experimental phantom; 5.6 h calibration exposure
- reported-results: measured thickness mean 15.2 um with s.d. 1.2 um (7.6 %); rings strongly reduced relative to flat-field only (authors)
- stated-limitations: precise for thickness variations, not for absolute thickness; long calibration; shown for thin high-resolution scintillators where relative variation is largest
- implementations-mentioned: none
- follow-up: Lifton & Liu 2019 Opt. Express 27(3) multi-point piecewise linear flat-field (Optica, captcha); Vo, Atwood & Drakopoulos 2018 Opt. Express 26:28396 (Optica; synchrotron origin); Davidson 2003 (Medipix energy response)

### scatter-correction-microfocus-dual-source_sun_2025
- cite: Sun, J.; Duan, J.; Li, G.; Jiang, X.; Zhao, X. (2025). A comprehensive scatter correction model for micro-focus dual-source imaging systems: combining ambient, cross, and forward scatter. arXiv:2503.14386
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2503.14386 (preprint v1; library/scatter-correction-microfocus-dual-source_sun_2025.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "deep learning scatter correction industrial cone beam CT metrology Monte Carlo"
- areas: T08 (cross-ref P0-08 scatter)
- stages: B
- data-levels: D0 (projections plus system geometry)
- summary: For a two-beam (cross-distributed) micro-focus system, decomposes total scatter into ambient (hardware/cabinet-induced), cross-scatter between the two beams and forward scatter.
  Adds a cross-scatter kernel superposition module (single and multiple cross-scatter on non-primary paths) and a fast object-adaptive scatter kernel superposition module for forward scatter.
  Reports a measured hardware ambient scatter up to over 60 % of single-source projection intensity on their own system.
- concepts: scatter kernel superposition (SKS), xSKS, FOSKS, ambient scatter, cross-scatter, SPMAPE (scatter-to-primary-weighted MAPE), Monte Carlo reference
- inputs/outputs: in: projections, object model/thickness estimate, geometry; out: scatter estimate per projection for subtraction
- materials/conditions: custom water-bone phantom in MC simulation; physical experiments on a self-built dual-source micro-focus system
- reported-results: SPMAPE 1.32 % vs 12.99 % for a compared state-of-the-art method (MC phantom, authors)
- stated-limitations: dual-source geometry specific; ambient term measured per system
- implementations-mentioned: not stated in text read
- follow-up: kernel-superposition literature (Star-Lack, Sun et al.); T08 learned scatter entries below

### scatter-correction-physics-inspired-deep-learning_iskender_2021
- cite: Iskender, B.; Bresler, Y. (2021/2022). Scatter correction in X-ray CT by physics-inspired deep learning. arXiv:2103.11509 (v3, 2 Feb 2022)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2103.11509 (preprint v3; library/scatter-correction-physics-inspired-deep-learning_iskender_2021.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "deep learning scatter correction industrial cone beam CT metrology Monte Carlo"
- areas: T08 (cross-ref T03 scatter-correction-regularized-deconvolution-cbct_xie_2016, P0-08)
- stages: B, D
- data-levels: D0 + an initial reconstruction (D2-like intermediate); needs scatter-corrupted projections and a first-pass volume
- summary: Two networks (PhILSCAT, OV-PhILSCAT) estimate the scatter in each projection from the scatter-corrupted measurement and an initial reconstruction of the object, with a network structure and cost function derived from the physics (slice-by-slice scatter blur model, loss defined on corrected projections).
  Reviews scatter estimation families: Monte Carlo, linear Boltzmann transport solvers, slice-by-slice kernel methods, hardware (grids, beam stops) and learned methods.
  Covers parallel-beam and cone-beam, 30-450 keV range mentioned for NDT.
- concepts: PhILSCAT, OV-PhILSCAT, initial-reconstruction input, scatter-to-primary, Monte Carlo ground truth, Compton scatter, projection-domain deep scatter estimation baseline
- inputs/outputs: in: corrupted projections plus initial reconstruction; out: scatter estimate per view (corrected projection)
- materials/conditions: Monte Carlo simulations of voxelised phantoms (27 phantoms for training in one setup); simulation only
- reported-results: consistent improvement over a recent projection-only deep network method on simulated data (authors)
- stated-limitations: needs many phantoms with known materials, so training data are simulated; simulation-to-real gap not tested
- training-data: Monte Carlo-simulated detector readouts of voxelised phantoms, split phantom-wise; supervision by MC scatter
- implementations-mentioned: not stated in text read
- follow-up: Maier 2018 deep scatter estimation (DSE, Erlangen); Roser 2021 (arXiv:2005.03470 deep scatter splines)

### differentiable-projector-rigid-motion-geometry_jiang_2025
- cite: Jiang, X.; Wang, X.; Uneri, A.; Zbijewski, W.B.; Stayman, J.W. (2025). Differentiable forward and back-projector for rigid motion estimation in X-ray imaging. arXiv:2508.13304
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2508.13304 (preprint v1; library/differentiable-projector-rigid-motion-geometry_jiang_2025.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "geometric calibration cone-beam CT differentiable projection geometry parameter estimation"
- areas: T08 (cross-ref T04 registration)
- stages: C, D, L
- data-levels: D0 (projections + initial geometry), D2 for registration use
- summary: Analytical (not autodiff) gradient of forward and back-projection with respect to rigid pose, expressed through the projection operators themselves, for any projector type; discretised with a speed/memory trade-off.
  Used for 2D/3D registration, motion-compensated analytical reconstruction and online (per-view, 6-DoF) calibration of non-circular cone-beam orbits, optimising an image-sharpness style objective; a 9-DoF extension is named as future work.
- concepts: differentiable projector, analytic gradient, per-view geometry calibration, image sharpness metric, CMA-ES gradient-free baseline, 2D/3D registration
- inputs/outputs: in: projections, initial geometry, projector; out: refined per-view pose / geometry and sharper reconstruction
- materials/conditions: simulation plus real phantom data on non-circular orbits (medical C-arm style); source-agnostic mathematics
- reported-results: about 8x speed-up over an existing differentiable projector for registration at comparable accuracy; better sharpness than gradient-free and other gradient-based solutions (authors)
- stated-limitations: 6-DoF rigid model only; 9-DoF calibration future work; sharpness objective can be non-convex (capture range)
- implementations-mentioned: DiffDRR and CMA-ES as baselines; no code link seen
- follow-up: Ref on calibration for non-circular CBCT orbits using fiducials; 3D-2D registration calibration (Ouadah et al.)

### convex-reconstruction-uncertain-flat-fields_aggrawal_2017
- cite: Aggrawal, H.O.; Andersen, M.S.; Rose, S.; Sidky, E.Y. (2017). A convex reconstruction model for X-ray tomographic imaging with uncertain flat-fields. arXiv:1707.04531 (IEEE Trans. Comput. Imaging, later version)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1707.04531 (preprint v1; library/convex-reconstruction-uncertain-flat-fields_aggrawal_2017.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "Poisson-Gaussian noise model flat-panel detector X-ray tomography"
- areas: T08 (cross-ref T03 ring correction, T01/T02 uncertainty)
- stages: B, D
- data-levels: D0 (needs raw projections and the individual flat-field frames, not a single corrected image)
- summary: Treats the flat-field (incident intensity) as a measured, uncertain quantity instead of a known one.
  Builds a statistical measurement model with a prior on the true flat field given the measured frames (variance of estimate falling with intensity and number of frames), and derives a convex reconstruction cost that is minimised jointly with the usual non-negativity and total-variation priors (accelerated proximal gradient).
  Shows that flat-field estimation error in low-intensity or few-frame acquisitions produces systematic ring artefacts that strong image priors alone do not remove.
- concepts: flat-field uncertainty, weighted least squares with uncertain intensity, ring artefacts from flat-field error, nonnegativity + TV prior, proximal gradient
- inputs/outputs: in: raw projections, set of flat-field frames, dark field; out: reconstruction with reduced ring artefacts
- materials/conditions: simulated phantom with low intensity; real data sets (details not recorded); not industrial specific
- reported-results: ring artefacts of FBP and of WLS-TV reconstructions are reduced by the proposed model in low-intensity cases (authors; qualitative and error metrics)
- stated-limitations: under normal exposure the effect of flat-field uncertainty is small; dead or miscalibrated pixels are not modelled
- implementations-mentioned: not stated in text read
- follow-up: Aggrawal & Andersen later extensions; experimental flat-field study cited in paper (ref [8])

### poisson-gaussian-statistical-ct-reconstruction_ding_2018
- cite: Ding, Q.; Long, Y.; Zhang, X.; Fessler, J.A. (2018). Statistical image reconstruction using mixed Poisson-Gaussian noise model for X-ray CT. arXiv:1801.09533
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1801.09533 (preprint v1; library/poisson-gaussian-statistical-ct-reconstruction_ding_2018.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "Poisson-Gaussian noise model flat-panel detector X-ray tomography"
- areas: T08 (cross-ref P0-08 photon starvation, noise models)
- stages: B, D
- data-levels: D0 (raw pre-log data including non-positive values; needs electronic-noise level)
- summary: Models raw detector counts as Poisson (quantum) plus Gaussian (electronic) noise and reconstructs directly from raw data, including zero and negative readings that break log-based methods.
  Cost: reweighted least squares data term, edge-preserving regulariser, non-negativity; solved by ADMM splitting.
  Medical ultra-low-dose origin; transfers to photon-starved industrial paths (dense metal) because the noise physics is the same; electronic-noise standard deviation is an input parameter.
- concepts: mixed Poisson-Gaussian (MPG), shifted Poisson, post-log vs pre-log statistics, photon starvation, ADMM, reweighted least squares
- inputs/outputs: in: raw (pre-log) projections, blank scan, electronic-noise sigma; out: reconstructed attenuation image
- materials/conditions: 3D simulated cone-beam data; synthetic helical data from clinical data; 50-100 photons per ray stated for tests
- reported-results: lower noise and bias than FBP, PWLS and shifted Poisson at ultra-low dose in these data (authors)
- stated-limitations: needs electronic-noise parameter; scatter and beam hardening not part of this model
- implementations-mentioned: not stated in text read
- follow-up: Fessler's shifted-Poisson work (Fessler 1996); Whiting 2006 compound-Poisson CT noise

### os-sart-limited-projections-xct-geometric-measurement_yue_2025
- cite: Yue, K.; Shao, H.; Petrò, S.; Moroni, G. (2025). Application assessment of OS-SART reconstruction algorithm with limited number of projections in XCT geometric measurement. 14th Conference on Industrial Computed Tomography (iCT 2025), Antwerp; e-J. Nondestr. Test. doi:10.58286/30737
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: https://re.public.polimi.it/bitstream/11311/1282090/1/Application%20Assessment%20of%20OS-SART...pdf (publisher layout, repository copy; library/os-sart-limited-projections-xct-geometric-measurement_yue_2025.pdf/.txt)
- found: 2026-11-13 WebSearch "industrial computed tomography reconstruction algorithms comparison FDK iterative SIRT dimensional measurement accuracy"
- areas: T08 (cross-ref T01 measurement uncertainty)
- stages: D
- data-levels: D0-D1
- summary: Factorial study of three OS-SART settings (subset selection strategy, initial volume, number of iterations) at full, 1/4 and 1/16 of the full projection count, with error against coordinate-measurement values for one size dimension plus form deviations (cylindricity, flatness) on a multi-cylinder part; ANOVA used to rank factor effects.
  Background section summarises earlier work: FDK needs a projection number set by the sampling theorem; ART-family methods (ART, SART, SIRT, OS-SART, TV-regularised variants, OS-ASD-POCS) tested for wall thickness and diameters with few projections (Jones et al., Sun et al., Villarraga-Gomez et al. cited).
- concepts: OS-SART, subset selection strategies, initial value (zero vs FDK), stopping rule by iteration count, number of projections Np, ANOVA, OS-ASD-POCS, TV regularisation
- inputs/outputs: in: projections at reduced Np, geometry; out: volume, dimensional deviations from CMM reference
- materials/conditions: one multi-cylinder part, 300 kV microfocus system with 0.2 mm detector pixels (instrument named as fact)
- reported-results: subset strategy Cn consistent at 1/4 and 1/16 Np while Cs fails at 1/16; FDK initial value helps diameters at 1/4 Np but worsens results at 1/16 Np; no fewer than 10 iterations from zero initial value gave better results at very low Np (authors)
- stated-limitations: single part and single feature types; stopping policy under limited Np left as future work
- implementations-mentioned: not named in the passages read
- follow-up: Jones et al. (ART variants wall thickness); Sun et al. (OS-ASD-POCS, 60 projections); Villarraga-Gomez et al. (effect of number of projections)

### fdk-geometric-deviation-cone-beam-measurement_xue_2014
- cite: Xue, L.; Suzuki, H.; Ohtake, Y.; Fujimoto, H.; Abe, M.; Sato, O.; Takatsuji, T. (2014). Analysis of geometric deviation feature induced by the FDK for computed tomography measurements. 11th Laser Metrology for Precision Measurement and Inspection in Industry (LMPMI 2014), Tsukuba; IMEKO TC14.
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://imeko.org/publications/tc14-2014/IMEKO-TC14-2014-35.pdf (publisher/conference copy; library/fdk-geometric-deviation-cone-beam-measurement_xue_2014.pdf/.txt)
- found: 2026-11-13 WebSearch "industrial computed tomography reconstruction algorithms comparison FDK iterative SIRT dimensional measurement accuracy"
- areas: T08 (cross-ref T01, P0-09)
- stages: D
- data-levels: D0-D1 (algorithm choice at reconstruction); effect assessed on noise-free simulation
- summary: Isolates the geometric error caused by the FDK approximation itself (circular-orbit cone-beam, incomplete data away from the mid-plane) from other artefacts by simulating noise-free projections of a sphere, cube/cylinder and a hole plate; maps the resulting size and position-dependent deviation as a function of position in the volume and of object slant.
  Proposes using the deviation distribution to improve measurement accuracy (correction strategy sketched).
- concepts: FDK effect, cone-beam artefact, position-dependent geometric deviation, numerical phantom, hole plate, sphere
- inputs/outputs: in: simulated noise-free projections; out: deviation maps of surface/size per spatial position
- materials/conditions: numerical phantoms only; 0.2 pixel size units stated in figures; effect stated severe for large specimens
- reported-results: deviation features depend on position and slant; FDK error cannot be ignored for large dimensions (authors, qualitative)
- stated-limitations: only simple standard shapes; complex shapes in future work
- implementations-mentioned: none
- follow-up: Kruth 2011 CIRP Annals; Welkenhuyzen 2009 OPTIME thesis; Amirkhanov scan-position optimisation

### detector-lag-forward-bias-a-si-flat-panel_starman_2012
- cite: Starman, J.; Tognina, C.; Partain, L.; Fahrig, R. (2012). A forward bias method for lag correction of an a-Si flat panel detector. Med. Phys. 39(1). doi:10.1118/1.3664004 (OSTI ID 22098712)
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://www.osti.gov/biblio/22098712 (OSTI record with full abstract; no full text read; library/detector-lag-forward-bias-a-si-flat-panel_starman_2012.html)
- found: 2026-11-13 WebSearch "detector lag afterglow correction flat-panel cone-beam CT projection deconvolution artifacts ghosting"
- areas: T08 (fills P0-08 lag/afterglow gap, medical-origin)
- stages: B
- data-levels: D0 (hardware/firmware mode of the detector; not a post-hoc correction of delivered data)
- summary: Describes lag (residual signal of several percent after exposure) of an a-Si flat panel as caused largely by charge trapping in defect states, causing projection ghosting and a shading "radar" artefact in cone-beam reconstructions.
  Software lag corrections are said to assume linearity and time invariance; the paper instead adds a forward-bias operating step between readout and acquisition that fills traps with charge, needing only a minor panel change.
- concepts: detector lag, ghosting, radar artefact, trap filling, forward bias, lag frame residual, linear time-invariant lag model
- inputs/outputs: in: panel operation mode; out: reduced residual lag in projections
- materials/conditions: modified commercial 40x30 cm a-Si panel (named as fact only); pelvic and head phantoms (medical)
- reported-results: residual lag at frames 2 and 100 reduced 70-88 %; radar artefact in phantom reconstructions reduced 48-81 %; small loss of signal and small noise increase (abstract)
- stated-limitations: improves only the a-Si photodiode response; hybrid mode suggested as future work
- implementations-mentioned: none
- follow-up: nonlinear lag correction with exposure-dependent impulse response (NLCSC, Med. Phys.) and multi-exponential temporal deconvolution lag models named in search snippets; Hsieh lag correction for CT; Mail et al. 2009

### nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020
- cite: Lagerwerf, M.J.; Pelt, D.M.; Palenstijn, W.J.; Batenburg, K.J. (2020). A computationally efficient reconstruction algorithm for circular cone-beam computed tomography using shallow neural networks. J. Imaging 6(12):135 (preprint arXiv:2010.00421 as IEEE Trans. Comput. Imaging submission)
- lang: en
- type: preprint
- tier: T2
- copyright: FR
- read-copy: https://arxiv.org/pdf/2010.00421 (preprint v1; library/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "neural network FDK shallow networks cone-beam reconstruction ASTRA industrial CT"
- areas: T08 (cross-ref T04 none; ASTRA toolbox entry astra-toolbox-fast-flexible_vanaarle_2016)
- stages: D
- data-levels: D0-D1 (projections; geometry known); training needs a pair of low-quality FDK input and a high-quality reference reconstruction
- summary: NN-FDK keeps the FDK structure but replaces the single fixed filter/weights by a small multilayer perceptron whose inputs are several filtered back-projections (exponentially binned filters) per voxel, trained voxel-wise with an l2 loss (Levenberg-Marquardt).
  Compared with FDK, SIRT-type iterative reconstruction and two deep networks that clean FDK slices (MS-D, U-Net); aimed at high-throughput scanning where FDK is the only affordable method.
- concepts: NN-FDK, multilayer perceptron, exponential binning of filters, voxel-wise training, Levenberg-Marquardt, circular cone-beam, FDK
- inputs/outputs: in: projections, geometry, trained network; out: reconstruction at near-FDK cost
- materials/conditions: datasets of the authors (a 3D dataset with high-quality references and a second validation dataset; industrial and materials-science origin); cases of high noise, few angles and large cone angle
- reported-results: substantially faster than all alternatives other than FDK; accurate under high noise, few angles, large cone angles; training orders of magnitude cheaper than deep networks with a slight accuracy loss (authors)
- stated-limitations: needs high-quality reference reconstructions of similar objects for training; network is specific to geometry/noise regime of training data
- training-data: low quality tomographic inputs with high quality targets; small training sets (voxel-wise samples); labels are reconstructions, not human annotation
- implementations-mentioned: public code and data on GitHub and Zenodo (links in paper; built on ASTRA)
- follow-up: Pelt & Batenburg MS-D; Learned Wavelet-Sparse FDK (arXiv:2505.13579); learned iterative industrial CBCT (arXiv:2501.13961)

### learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025
- cite: Pramanik, A.; Rahman, O.; Venkatakrishnan, S.V.; Ziabari, A. (2025). A fast, scalable, and robust deep learning-based iterative reconstruction framework for accelerated industrial cone-beam X-ray computed tomography. arXiv:2501.13961
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2501.13961 (preprint v1; library/learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "neural network FDK shallow networks cone-beam reconstruction ASTRA industrial CT"
- areas: T08 (cross-ref T03 learned artefact reduction)
- stages: D
- data-levels: D0-D1 (projections plus forward model of the cone-beam system)
- summary: Plug-and-play style iterative reconstruction for large cone-beam volumes: an artefact-reduction CNN (trained on sparse-view FDK input vs dense-view model-based reconstruction as target) acts as the prior inside a few data-consistency iterations; the regularisation weight is picked automatically per scan from an image-quality score (BRISQUE) over a geometric sequence of candidate values.
  Targets dense thick metal parts where FDK needs long exposure; also tested on scans outside the training distribution.
- concepts: model-based iterative reconstruction (MBIR), CNN prior (plug-and-play), automated regularisation parameter selection, BRISQUE score, sparse-view FDK, out-of-distribution generalisation
- inputs/outputs: in: sparse-view projections, forward model, trained CNN; out: 3D reconstruction in a few iterations
- materials/conditions: stainless-steel printed parts on a commercial 1840x1450 detector (127 um pitch) CT system (named as fact only); 138 views in short-scan setting for the sparse FDK input
- reported-results: higher quality than supervised learning methods trained on the same data for noisy, streaky dense-metal scans, in a few iterations (authors)
- stated-limitations: needs matched dense-view model-based reconstructions as training targets (which are expensive to produce); metal parts of limited variety
- training-data: sparse-view FDK volumes vs dense-view MBIR volumes of printed stainless-steel parts; reference is reconstruction, not geometry-traceable ground truth
- implementations-mentioned: not stated in text read
- follow-up: Venkatakrishnan et al. plug-and-play priors; Ziabari et al. MBIR industrial CT

### geometric-calibration-bundle-adjustment-cbct_ladikos_2012
- cite: Ladikos, A.; Wein, W. (2012). Geometric calibration using bundle adjustment for cone-beam computed tomography devices. Proc. SPIE 8313, Medical Imaging 2012: Physics of Medical Imaging, 83132T. doi:10.1117/12.906238
- lang: en
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://iacl.ece.jhu.edu/proceedings/spie2012/DATA/8313_101.PDF (proceedings copy with SPIE copyright line only; library/geometric-calibration-bundle-adjustment-cbct_ladikos_2012.pdf/.txt)
- found: 2026-11-13 WebSearch "Wein Ladikos Baumgartner self-calibration of geometric parameters in cone-beam computed tomography"
- areas: T08 (cross-ref T01 geometry calibration workflows; P0-09 geometry-error review)
- stages: C
- data-levels: D0 (projections of a bead phantom; per-projection geometry output)
- summary: Calibration with a low-cost phantom (cylinder with steel beads) whose bead positions need not be known precisely: bead centres are found to sub-pixel precision in each projection (with background subtraction for the phantom body), a direct-linear-transform projection matrix per view is refined by least squares on reprojection error, and a bundle adjustment then optimises device geometry and bead positions together.
  Generic per-projection geometry (no circular-orbit assumption), so reproducible gantry deviations are calibrated.
- concepts: bundle adjustment, direct linear transform (DLT), per-projection projection matrix, bead centre extraction, source position / direction errors, reprojection error
- inputs/outputs: in: projections of bead phantom; out: projection geometry for every view and refined bead coordinates
- materials/conditions: simulation of 992x672 detector, 0.1 mm pixel, SOD 340 mm, SDD 530 mm, 5 degree source tilt, 360 views; real device compared with precision phantom vs hand-made phantom (dental-type device)
- reported-results: point extraction expected 0.1-0.2 px for 5-10 % image noise; with phantom point optimisation, source-position error becomes almost independent of noise in initial bead positions (simulation tables); real reconstruction comparable between precision and hand-made phantom (qualitative, authors)
- stated-limitations: evaluated on one device; beads must be extractable in every view
- implementations-mentioned: none
- follow-up: Wein, Ladikos & Baumgartner 2011 self-calibration of geometric and radiometric parameters (Fully3D; PDF not retrievable); Graetz 2021 (in P0-04 entry cone-beam-autocalibration-vector-geometry_graetz_2021)

### geometric-parameters-two-piece-ball-micro-ct_zhao_2015
- cite: Zhao, J.; Hu, X.; Zou, J.; Hu, X. (2015). Geometric parameters estimation and calibration in cone-beam micro-CT. Sensors 15(9):22811-22825. doi:10.3390/s150922811
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC4610559/ (PMC article HTML, publisher version; library/geometric-parameters-two-piece-ball-micro-ct_zhao_2015.html)
- found: 2026-11-13 WebSearch (lead from "Wein Ladikos Baumgartner self-calibration")
- areas: T08 (cross-ref P0-09 geometrical-calibration-xct-review_ferrucci_2015)
- stages: C
- data-levels: D0 (projections of a calibration phantom at one stage position)
- summary: A two-piece ball phantom (two planes, nine ruby balls each, calibrated by a national metrology institute) is imaged at a single rotation position; the projected ball centres give an iterative estimate of the full set of cone-beam misalignment parameters (source/detector offsets and three tilt angles) without turning the rotation stage, so rotation-stage errors do not enter.
  Converges in 3-5 iterations; checked in simulation and on a SiC sample where reconstruction artefacts were reduced.
- concepts: two-piece-ball (TPB) phantom, misalignment parameters (offsets, three tilt angles), single-position calibration, ball-centre extraction, iterative parameter update
- inputs/outputs: in: projections of the TPB phantom (ball centres); out: geometric misalignment parameters used for reconstruction
- materials/conditions: ruby balls; micro-CT system; SiC sample reconstruction before/after
- reported-results: simulated parameter errors small when ball centres are accurately extracted; artefacts reduced on the SiC sample (authors, qualitative)
- stated-limitations: focal-spot drift not handled (future work)
- implementations-mentioned: none
- follow-up: Lesaint et al. 2017 consistency-condition calibration (creatis author page); Yang 2006 geometric calibration; Cho 2005 (ball-bearing phantom calibration)

### cad-prior-sparse-view-xray-tomography-thesis_bussy_2024
- cite: Bussy, V. (2024). Integration of a priori data to optimise industrial X-ray tomographic reconstruction. PhD thesis, INSA de Lyon (NNT 2024ISAL0116; HAL tel-04961293). doi:10.70675/c8ef98d1z3067z4704zb219z3ef247286c74
- lang: en (French summary appendix)
- type: thesis-phd
- tier: T2
- copyright: FR
- read-copy: https://theses.hal.science/tel-04961293/document (thesis repository; plain copyright line "tous droits reserves"; library/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.pdf/.txt)
- found: 2026-11-13 WebSearch "exploitation of geometric a priori knowledge limited data tomography NDT known CAD model reconstruction"
- areas: T08 (cross-ref T04 CAD registration, T05)
- stages: D, L, A
- data-levels: D0 (sparse-view projections + CAD); the CAD is also a D-independent input
- summary: Sparse-view industrial CT using the CAD as approximate geometric prior, treated as a methodology rather than one method: (ch.2) choosing the most informative projections with empirical-interpolation-based selection (DEIM, QDEIM, CQDEIM) from CAD-simulated data; (ch.3) 2D/3D registration of the CAD to measured projections (visual-servoing with image moments; convex-hull inverse iterative perspective matching, ICP-like); (ch.4) reconstruction on a mask obtained by voxelising the CAD mesh (masked projection/back-projection operators for any algorithm) and on tetrahedral CAD meshes with BVH ray tracing, plus hierarchical structures; (ch.5) sparse coding and convolutional dictionary learning to denoise sparse-view reconstructions.
  Basic chapter 1 reviews physics, analytical (FBP/FDK) and iterative methods and quality metrics.
- concepts: sparse-view CT, trajectory/projection selection, empirical interpolation method (DEIM/QDEIM), 3D/2D registration, visual servoing, CAD mask reconstruction, voxelisation, tetrahedral mesh ray tracing, convolutional sparse coding, PSNR/SSIM
- inputs/outputs: in: CAD mesh, few projections, similar-object reconstruction (for dictionaries); out: registered CAD, selected view angles, masked reconstruction, denoised volume
- materials/conditions: simulated phantoms and experimental parts, including an additively manufactured plastic part and aluminium blocks; robotised X-ray set-up
- reported-results: projection selection gives gains up to several dB PSNR; registration reaches an accuracy of a few pixels; mask raises PSNR by several dB with reduced artefacts and sharper discontinuities (authors)
- stated-limitations: CAD prior only approximate and the deviations are what NDT/metrology wants to measure, so the prior must be used selectively; registration needs extension to grey-scale features and truncated projections; adaptive CAD meshing difficult
- implementations-mentioned: none assessed
- follow-up: author's papers cited in the thesis ([4, 9, 11-14] on selection, registration, mask reconstruction); a CEA List QNDE paper on CAD mask for fewer than 12 views (metadata only)

### core-imaging-library-python-framework-tomography_jorgensen_2021
- cite: Jørgensen, J.S.; Ametova, E.; Burca, G.; Fardell, G.; Papoutsellis, E.; Pasca, E.; Thielemans, K.; Turner, M.; Warr, R.; Lionheart, W.R.B.; Withers, P.J. (2021). Core Imaging Library - Part I: a versatile Python framework for tomographic imaging. Phil. Trans. R. Soc. A 379:20200192; arXiv:2102.04560
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://arxiv.org/pdf/2102.04560 (preprint v2; library/core-imaging-library-python-framework-tomography_jorgensen_2021.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "Core Imaging Library CIL tomography reconstruction framework regularised iterative X-ray CT"
- areas: T08 (toolbox; T10 will survey tools; cross-ref astra-toolbox-fast-flexible_vanaarle_2016, tigre-v3-iterative-toolbox_biguri_2025)
- stages: D, B
- data-levels: D0-D1
- summary: Describes a modular optimisation layer for reconstruction (operators, functions, algorithm objects) that supports algebraic methods (CGLS shown, with semi-convergence discussed), sparsity and total-variation regularisation, plus data readers, pre-processing and geometry objects (AcquisitionGeometry / ImageGeometry) that wrap ASTRA, TIGRE and a regularisation toolkit.
  Demonstrated on synchrotron data and three hard cases (golden-ratio neutron tomography, cone-beam laminography, PET).
- concepts: acquisition geometry objects, AcquisitionData, ProjectionOperator, CGLS, total variation, regularised least squares, multichannel data, plugins
- inputs/outputs: in: acquisition data with geometry; out: reconstruction via chosen algorithm
- materials/conditions: synchrotron, neutron, laminography and PET examples (not lab industrial); method code is source-agnostic
- reported-results: qualitative demonstrations only
- stated-limitations: plugins may carry different licences; binary distribution via Anaconda (as stated)
- implementations-mentioned: CIL (Apache-2.0 per paper; the ASTRA plugin is GPL-3.0 per paper); ASTRA, TIGRE, TomoPy, Savu, AIR Tools II, CASToR named as related; demo data repository CIL-Data on GitHub
- follow-up: CIL Part II arXiv:2102.06126 (multichannel); stochastic extensions arXiv:2406.15159; licence verification belongs to T10

### asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008
- cite: Sidky, E.Y.; Pan, X. (2008). Image reconstruction in circular cone-beam computed tomography by constrained, total-variation minimization. Phys. Med. Biol. 53(17):4777-4807. doi:10.1088/0031-9155/53/17/021
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC2630711/ (PMC author manuscript, no terms stamp; library/sidky-asd-pocs.html)
- found: 2026-11-13 WebSearch "Sidky Pan image reconstruction in circular cone-beam CT by constrained total-variation minimization arXiv"
- areas: T08
- stages: D
- data-levels: D0-D1 (projections plus geometry; works for limited angle / few views)
- summary: ASD-POCS: minimise total variation of the volume subject to (i) a data-consistency tolerance on estimated vs measured projections and (ii) non-negativity; constraints enforced by projection onto convex sets, TV reduced by steepest descent with an adaptive step size.
  Relies on a sparse gradient magnitude image assumption; claimed to also stabilise cone-angle artefacts of circular cone-beam scans and to be usable for limited angular range or low angular sampling; falls back to POCS-like quality when sparsity fails.
- concepts: ASD-POCS, constrained TV minimisation, compressive sensing, sparse gradient magnitude image (GMI), POCS, adaptive steepest descent, data tolerance, Defrise disk phantom, FORBILD jaw phantom
- inputs/outputs: in: projections, tolerance on data fit, system model; out: TV-minimal volume consistent with data
- materials/conditions: computerised Defrise disk and jaw phantoms; compared with POCS and EM; medical origin, mathematics transfers
- reported-results: accurate reconstruction possible under highly under-sampled data when the GMI is sparse; resolves low-contrast structures near high-contrast ones under limited angle/few views (authors, simulation)
- stated-limitations: efficiency and effect of early truncation (stopping) to be studied for practical scanning systems; parameters need setting
- implementations-mentioned: none; follow-on uses in the dimensional-measurement papers (e.g. Sun et al. cited in yue_2025)
- follow-up: Sidky, Kao & Pan 2006 (accurate image reconstruction from few-views and limited-angle data); Sidky & Pan arXiv high-resolution TV minimisation (arXiv:1104.0909)

### pixelwise-response-correction-ring-artifact_croton_2018
- cite: Croton, L.C.P.; Ruben, G.; Morgan, K.S.; Paganin, D.M.; Kitchen, M.J. (2018). A simple, pixel-wise response correction for ring artifact removal in both absorption and phase contrast X-ray computed tomography. arXiv:1811.09354 (Opt. Express 2019)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1811.09354 (preprint v1; library/pixelwise-response-correction-ring-artifact_croton_2018.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "dead pixel detection flat-field images ... detector element map CT ring artifacts"
- areas: T08 (cross-ref T03 ring removal, entry ring-artifact-removal-scintillator-variations_vagberg_2017)
- stages: B
- data-levels: D0 (needs a dedicated detector-sweep image sequence, so extra calibration data, not only dark/flat)
- summary: Replaces the two-point (dark, flat) calibration by a per-pixel response function fitted from hundreds of intensity values per detector pixel, obtained by sweeping the detector through the (non-uniform) empty beam so each pixel sees a wide range of intensities; makes no assumption about the physical cause of the non-uniformity and is sample independent; one sequence per set-up.
  Defines an image-quality metric specific to ring-artefact suppression (variance of azimuthally averaged radial profile in a sample-free region).
- concepts: pixel-wise response curve, detector sweep, non-linear detector response, flat-field generalisation, ring-artefact metric, absorption and phase contrast
- inputs/outputs: in: detector sweep sequence, projections; out: per-pixel corrected projections
- materials/conditions: two CT data sets on two scientific cameras (named as fact), biological test sample in the shown example; method is detector-side, not sample specific
- reported-results: SNR increase of up to 55 % after correction (authors)
- stated-limitations: needs the sweep sequence for each set-up; stability of the response over time not part of the paper summary read
- implementations-mentioned: not stated in text read
- follow-up: Lifton & Liu 2019 multi-point flat-field (blocked); low-rank flat-field correction arXiv:2203.01637; Vo 2018 (blocked)

### low-rank-flat-field-correction-spectral-ct_bangsgaard_2022
- cite: Bangsgaard, K.O.; Burca, G.; Ametova, E.; Andersen, M.S.; Jørgensen, J.S. (2022). Low-rank flat-field correction for artifact reduction in spectral computed tomography. arXiv:2203.01637
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2203.01637 (preprint v1; library/low-rank-flat-field-correction-spectral-ct_bangsgaard_2022.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "dead pixel detection flat-field images ... ring artifacts"
- areas: T08 (spectral / photon-counting detectors; cross-ref P0-04 per-bin flat fields)
- stages: B, D
- data-levels: D0 (per-energy-bin flat fields needed)
- summary: Extended flat-field model for energy-resolved projections: the set of per-channel flat fields is assumed well described by a low-rank matrix; the correction is estimated inside the reconstruction model and combines with FBP or iterative methods.
  Needs only one spectral flat-field image where earlier methods need several for the same ring reduction (authors).
- concepts: spectral flat field, low-rank approximation, channel-wise reconstruction, ring artefacts from flat-field error, extended measurement model
- inputs/outputs: in: spectral projections, spectral flat fields; out: channel-wise reconstructions with fewer rings
- materials/conditions: validated on a neutron spectral tomography data set (not X-ray); transfers to energy-resolved X-ray detectors only by analogy
- reported-results: ring artefacts diminished and image quality improved on the neutron data; robust with a single spectral flat-field image (authors)
- stated-limitations: low-rank assumption on flat fields; tested on one neutron data set
- implementations-mentioned: not stated in text read (built in CIL context by authors; unverified)
- follow-up: Aggrawal et al. 2017 (convex model with uncertain flat fields, entry above); Van Nieuwenhove 2015 dynamic flat-field (metadata only)

### polychromatic-reconstruction-mass-attenuation-spectrum_gu_2015
- cite: Gu, R.; Dogandžić, A. (2015). Polychromatic X-ray CT image reconstruction and mass-attenuation spectrum estimation. arXiv:1509.02193 (Iowa State University)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1509.02193 (preprint v1; library/polychromatic-reconstruction-mass-attenuation-spectrum_gu_2015.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "polychromatic spectral estimation from CT projections joint reconstruction beam hardening unknown spectrum"
- areas: T08 (cross-ref T03 beam hardening entries; P0-08 spectra)
- stages: D, B
- data-levels: D0 (raw counts or log data; blind: material and spectrum unknown)
- summary: Blind polychromatic reconstruction for a single-material object: the energy integral is changed to mass attenuation so incident spectrum and attenuation merge into one unknown "mass-attenuation spectrum" (Laplace-integral measurement model, first-order B-spline basis).
  Penalised negative log-likelihood (lognormal or Poisson noise) with non-negativity, TV and wavelet-l1 sparsity on the density map is minimised by block-coordinate descent (Nesterov proximal gradient for the image, L-BFGS-B for spectrum coefficients); biconvexity conditions and Kurdyka-Lojasiewicz property proved.
- concepts: mass-attenuation spectrum, blind spectrum estimation, Laplace integral form, B-spline basis, block coordinate descent, biconvexity, Kurdyka-Lojasiewicz property, penalised NLL, TV and DWT l1 penalties
- inputs/outputs: in: polychromatic CT measurements, no spectrum or material identity; out: density map and mass-attenuation spectrum
- materials/conditions: simulated fan-beam data plus real X-ray CT data (object and instrument not recorded here); single homogeneous material assumed
- reported-results: simulations and real-data reconstructions demonstrate the scheme (authors; numbers not recorded)
- stated-limitations: single material; fan-beam; faster step schemes left as future work
- implementations-mentioned: authors' MATLAB/GPU code on GitHub (isucsp/imgRecSrc); licence not checked (T10 task)
- follow-up: Elbakri & Fessler 2002 (entry above); Gu & Dogandzic later papers on the same model with Poisson noise

### mbir-view-dependent-detector-displacements-cbct_topcicek_2026
- cite: Topcicek, D.; Majumder, S.; Poling, W.A.; Bruder, D.D.; Feng, Z.; Wang, D.; Wang, X. (2026). Model-based iterative reconstruction with view-dependent detector displacements for cone-beam CT. arXiv:2609.22032 (18 Sep 2026)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2609.22032 (preprint v1, 5 pages; library/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "geometric calibration industrial cone-beam CT ... detector tilt rotation axis"
- areas: T08 (cross-ref P0-09 geometry errors, Ferrucci 2015 review)
- stages: C, D, B
- data-levels: D0 (projections plus recorded per-view detector positions)
- summary: Detector shifting is used in industrial cone-beam CT to reduce ring artefacts, but the motion varies between views in both detector dimensions so that fixed offsets cannot describe it.
  The separable distance-driven MBIR projector is extended so that the recorded horizontal and vertical displacement of each view enters the voxel-footprint overlap computation; measured projections are left unchanged (no interpolation or rebinning, as an FDK treatment would need).
  Names projection interpolation and rebinning as the analytical-reconstruction options with resolution cost.
- concepts: detector shifting, view-dependent detector displacement, separable distance-driven projector, MBIR, forward-model geometry mismatch, per-view geometry
- inputs/outputs: in: projections, recorded per-view detector displacements; out: MBIR volume
- materials/conditions: industrial cone-beam CT datasets (1080 views in the first); two industrial data sets; instrument details not recorded here
- reported-results: forward-projection NRMSE 0.0338 over 1080 views; 3D SSIM 0.9404 and NRMSE 0.0406 vs 0.5396 and 0.1740 for fixed-detector MBIR; second data set showed fewer structured artefacts than FDK (authors)
- stated-limitations: short conference-style paper; reference for scoring not stated in text read
- implementations-mentioned: not stated in text read
- follow-up: Ferrucci et al. geometry-error corrections (P0-09); detector-shift ring methods

### polyenergetic-scatter-model-fusion-cbct_mason_2018
- cite: Mason, J.H.; Perelli, A.; Nailon, W.H.; Davies, M.E. (2018/2020). Quantitative cone-beam CT reconstruction with polyenergetic scatter model fusion. arXiv:1805.04411 (v2, 13 Jan 2020); Phys. Med. Biol. 2018
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1805.04411 (preprint v2; library/polyenergetic-scatter-model-fusion-cbct_mason_2018.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "beam stop array scatter measurement cone-beam CT primary modulation scatter correction method comparison"
- areas: T08 (cross-ref T03 scatter-correction-regularized-deconvolution-cbct_xie_2016; P0-08)
- stages: B, D
- data-levels: D0 (raw projections + spectrum; iterative polyenergetic reconstruction with scatter inside the loop)
- summary: Fuses a polyenergetic convolutional scatter model (PolySKS) directly into iterative polyenergetic reconstruction, using the current estimate and information available at each iteration instead of a scatter estimate computed once before reconstruction; claims lower bias and adaptation to spectral and spatial properties of the object.
  The paper's background section gives a short taxonomy: beam-stop/beam-hole arrays (sparse measurement with interpolation, moving blockers), primary modulation, scatter kernel superposition (SKS / beam scatter kernels), Monte Carlo and Boltzmann solvers; a beam-stop-array estimate is used as one comparison method.
- concepts: PolySKS, fast adaptive scatter kernel superposition (fASKS), beam stop array (BSA), polyenergetic reconstruction, scatter-in-loop, electron density estimation
- inputs/outputs: in: CBCT projections, spectrum model, kernels; out: reconstruction with fused scatter estimate
- materials/conditions: numerical and real CBCT measurements of anthropomorphic (medical) phantoms, pelvis and head, half/full fan; medical energy range
- reported-results: significantly better electron-density estimates and artefact mitigation than pre-calculated fASKS; BSA competitive but behind PolySKS in the authors' tests (stated in text, numbers not recorded)
- stated-limitations: medical energy range and phantoms; kernel parameters needed per system
- implementations-mentioned: not stated in text read
- follow-up: Sun & Star-Lack 2010 (SKS); Ning 2004 (BSA); Zhu 2005 (moving blocker); Ruhrnschopf & Klingenbeck 2011 (scatter correction review, T03/P0-08 candidate)

### geometry-parameter-estimation-sparse-xray-log-imaging_senchukova_2022
- cite: Senchukova, A.; Suuronen, J.; Heikkinen, J.; Roininen, L. (2022/2023). Geometry parameter estimation for sparse X-ray log imaging. arXiv:2206.14444 (v2, 8 Dec 2023)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2206.14444 (preprint v2; library/geometry-parameter-estimation-sparse-xray-log-imaging_senchukova_2022.pdf/.txt)
- found: 2026-11-13 WebSearch (arxiv.org) "geometric calibration cone-beam CT differentiable projection geometry ..."
- areas: T08 (cross-ref T01 calibration workflows)
- stages: C, D
- data-levels: D0 (projections of a calibration object scanned with the part)
- summary: Fan-beam industrial scanner whose source-detector pair position is not directly known: five geometry parameters are estimated by maximising the cross-correlation between the known-size calibration object and its FBP reconstruction, optimised with differential evolution; works with full-angle and sparse-angle calibration data.
  Shows numerically that several parameter vectors give almost equal cross-correlation and adequate reconstructions, so the aim is reconstruction quality, not unique parameters; reconstruction of synthetic and real data from very few views uses Bayesian inversion with first-order isotropic Cauchy difference priors.
- concepts: geometry calibration, five-parameter fan-beam geometry, cross-correlation objective, differential evolution, non-uniqueness of geometry parameters, Bayesian inversion, Cauchy difference prior, sparse-view
- inputs/outputs: in: projections of a known-size calibration object; out: geometry parameter set for reconstruction
- materials/conditions: industrial sawmill log scanner (wood, not an engineered-part material); the method itself is object-agnostic; 2 mm slice width
- reported-results: parameters estimated from full and sparse measurements; artefact-free reconstructions from different parameter sets (numerical, authors)
- stated-limitations: fan-beam 2D; parameters not unique; calibration phantom must be scanned jointly
- implementations-mentioned: not stated in text read
- follow-up: Graetz 2021 (vector geometry; P0-04 entry); Ladikos & Wein 2012 (entry above)

### ring-artifacts-stripe-classification-median-sinogram_zou_2025
- cite: Zou, Y.; Qi, M.; Zhang, J.; Zhang, D.; Wang, S.; Zhang, J.; Yao, S.; Jiang, H. (2025). Ring artifacts correction method in X-ray computed tomography based on stripe classification and removal in sinogram images. arXiv:2505.19513
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2505.19513 (preprint; library/ring-artifacts-stripe-classification-median-sinogram_zou_2025.pdf/.txt)
- found: 2026-11-13 WebSearch "arXiv ring artifact removal sinogram tomography flat-field correction stripe removal method"
- areas: T08 (cross-ref T03 ring-removal entries)
- stages: B
- data-levels: D0-D1 (sinogram)
- summary: Sinogram stripes are classified as single-pixel-wide or multi-pixel-wide; single stripes are removed with median filtering, multiple stripes with polyphase decomposition plus median filtering, and a combined three-step algorithm (median, polyphase decomposition, median) handles all stripe forms at once.
  Positioned for medical, industrial and other CT readers; classical filter-based method with no training.
- concepts: stripe classification, median filter, polyphase (multiphase) decomposition, sinogram-domain ring removal
- inputs/outputs: in: sinogram; out: de-striped sinogram
- materials/conditions: simulated data and one synchrotron tomogram (insect, 600 projections, 0.055 s exposure; white fields at ninety angles, five dark fields); lab-source data not shown
- reported-results: stripes removed in simulation and the experimental slice (authors, qualitative)
- stated-limitations: data available on request only; no lab industrial CT test shown
- implementations-mentioned: none stated
- follow-up: Munch et al. 2009 wavelet-FFT; Vo et al. 2018 (blocked); Eldib 2017 (Sensors)

