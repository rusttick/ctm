# T03 — Volume-domain artefact correction; noise, resolution, deconvolution — digest

pass-state: track complete 2026-11-12 (t03-agent)
progress: pass finished with 27 entries (sources.md), 6 exclusion lines (excluded.md), about 20 blocked or metadata-only leads logged, 0 supplanted. OpenAlex daily budget was used up after 3 queries; discovery continued with Crossref, WebSearch and repository searches.

## L3 area overview

Scope: stage E (volume-domain artefact correction: beam hardening via reprojection or post-reconstruction linearisation, rings, metal and multi-material artefacts, cone-beam artefacts, scatter effects visible in the volume) and stage F (noise and resolution: denoising, MTF / ESF / NPS measurement, PSF estimation including edge-model fitting handed over from T02, deconvolution); absorbed proposal P0-15 (composition and density data).
Phase 0 supplied the physics and the verification side (P0-08 spectra, beam hardening, scatter, noise, detector, focal spot; P0-09 multi-material and structural-resolution artefacts; P0-07 image-quality verification). This pass collected method papers. Keys are entries in `sources.md` of this folder unless marked P0-xx / T0x.

The central finding about data levels: very few of the methods found work from a finished volume alone (D2/D3). Most beam-hardening, metal, ring and cone-beam methods need the projections (D0/D1) or a first reconstruction plus the projections (reprojection family). Volume-only (D2/D3) methods found are: image-domain variants of reprojection beam-hardening correction (needs a spectrum model and material attenuation values), learned image-to-image artefact extraction, polar-coordinate ring removal, classical and learned denoising (single volume), deblurring and super-resolution CNNs, volume deconvolution with a known PSF, and MTF / PSF / NPS estimation from reconstructed slices. Self-supervised denoising that exploits independent noise (Noise2Inverse) needs the projections split into subsets.

Topics and coverage:

1. Beam hardening: reprojection, linearisation, learned (E; D0-D2, one image-domain variant D2)
   - Segmentation-based reprojection (Joseph-Spital family): iterative sinogram/reconstruction variants with estimated spectrum bins and material values [iterative-beam-hardening-correction-ct_vangompel_2011]; statistical-learning version with 0.6 % of the memory for multi-material industrial data [multi-material-beam-hardening-segmentation_cao_2019]; spectrum estimation + reprojection with an explicit image-domain implementation (volume in, artefact image added) [multi-material-beam-hardening-correction-ct_zhao_2018].
   - Comprehensive comparison and thesis: linearisation vs segmentation-based multi-material linearisation vs dual-energy vs iterative, spectral-mismatch sensitivity, spectrum estimation from step-wedge transmissions, CNR / MTF10 / streak index / cupping index framework [beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019].
   - Single-material polynomial linearisation and a structure-related "hole artefact" in Ti [beam-hardening-new-manifestation-correction_chen_2016] (zh).
   - Learned: network estimating bimodal-energy model parameters from projection value and thickness (trained on synthetic data only), then a U-Net on the FDK volume [deep-learning-workflow-accelerated-industrial-xct_rahman_2023]; review of learned CBCT artefact reduction (beam-hardening studies scarce) [artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024].
   - Cross-area: P0-08 [beam-hardening-correction-methods-review_ahmed_2018], [spekpy..., xcal...] spectrum tools; P0-09 [beam-hardening-multi-material-reference_reiter_2018] (ECC / EDEC benchmark on the Al/Ti hole cube); T02 [beam-hardening-errors-ct-dimensional-simulation_tan_2014] (edge offset sign flips with BHC).
2. Metal and multi-material artefacts (E; D0-D3)
   - Industrial, projection-space: segment metal in a first reconstruction, forward-project the mask, interpolate the voided projection regions, reconstruct, re-insert metal [projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011].
   - Image-domain learned: metal-only artefact extraction without ground truth (implant-specific) [nonlinear-decomposition-ct-metal-artifact-reduction_park_2017]; survey of learned approaches in the CBCT review.
   - Gap: industrial-CT MAR papers (prior-image generation, multi-position fusion, Pauwels CNN) sit behind NDT.net.
3. Ring artefacts (E, B; D0-D2)
   - Sinogram gain-offset correction with per-pixel projection subsets [ring-artifact-correction-feature-sensitive_wedekind_2022]; sparsity-based error component [sparsity-ring-artifact-elimination-ct_selim_2022]; dual-domain regularisation, with a taxonomy (hardware, flat-field, sinogram, polar-coordinate image post-processing, dual-domain) and the resolution-loss risk of polar post-processing [dual-domain-regularization-ring-artifact-ct_zhu_2024].
   - Volume-only (polar-coordinate) methods are described in the taxonomy; no standalone polar-method paper was read (Münch 2009 blocked).
4. Cone-beam artefacts (E, D; D0-D1)
   - FDK grey-value fall-off with cone angle for a circular orbit; DIRECTT with an artefact model [cone-beam-artefacts-directt_magkos_2021]; earlier two-pass / multi-pass artefact subtraction (Hsieh, Han & Baek, Maass) named there. Industrial-oriented orientation planning via Tuy condition (Ametova iCT 2017) is a blocked lead.
5. Scatter effects (E, B; mostly D0-D1)
   - Convolution/deconvolution kernel estimation [scatter-correction-regularized-deconvolution-cbct_xie_2016]; learned scatter estimators in the CBCT review; P0-08 holds scatter physics (Bhatia 2016, Lifton 2025, Andriiashen 2024). Gap: no volume-domain scatter correction for industrial parts found.
6. Resolution: MTF / ESF / PSF measurement and non-uniformity (F, P; D2)
   - ESF-LSF-MTF from a circular tube edge in reconstructed slices, centre vs edge position, MTF-10 / MTF-50 [non-uniform-spatial-resolution-xct-mtf_shan_2026]; image-only MTF estimation assuming Gaussian PSF (log power spectrum vs squared frequency) [mtf-estimation-sample-images_saiga_2017]; pinhole-plate projection PSF measured over 100-400 kV and grey level and modelled as a 2D Gaussian [psf-modeling-image-restoration-cone-beam-ct_zhang_2014]; erf edge fits for edge location and blur width, source vs detector MTF separation, correlated noise [mbir-cone-beam-focal-spot-detector-blur_tilley_2017].
   - Cross-area: P0-09 [spatial-resolution-mtf-line-pairs-ct_staude_2011], [structural-resolution-frequency-response_flessner_2014] (structural resolution); P0-08 detector and focal-spot MTF items; T02 handed over the edge-model fitting item, which appears here via Tilley (erf fit of an edge profile, FWHM from the fitted width).
7. Noise: measurement and statistical models (F, P; D2)
   - 1D / 2D / 3D NPS from two repeat scans, dependence on views, kV, exposure, object size, voxel size, back-projection filter, reconstruction magnification [noise-power-micro-ct-system_ghani_2017]; local/global 3D NPS in FDK cone-beam (Baek & Pelc 2011) is a blocked lead; P0-08 holds the Poisson-Gaussian projection noise models.
8. Denoising (F; D2-D3 or D0-D2)
   - Classical: total variation (Chambolle projection algorithm, lambda tied to noise sigma) [total-variation-denoising-chambolle-projection_duran_2013]; Gaussian / median / bilateral / 3D filters compared on a ceramic composite, with their effect on phase histograms [closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023] (its pipeline also uses a patch-based non-local filter).
   - Learned, self-supervised: Noise2Inverse (needs split projections) [noise2inverse-denoising-tomography_hendriksen_2020]; Noise2Contrast (needs registered multi-contrast volumes) [noise2contrast-multi-contrast-denoising_wagner_2022].
   - Learned, volume-only with synthetic training data: denoise + deblur + final classical pass, 92 % / 99 % / 95 % stated efficiencies on an Al-Si composite [noise-blur-removal-xct-synthcond_tsamos_2023]; super-resolution CNN/GAN for rock micro-CT with pixel-accuracy vs texture trade-off [super-resolution-micro-ct-deeprock-edsrgan_wang_2019].
   - Effect of filters on dimensional results: the relevant studies sit behind NDT.net (WCNDT 2012, calotte-cube study) or a repository excluded for a TDM reservation (DTU Orbit, 3D median filter study); neither was read, so no finding is recorded.
9. Deconvolution (F; D0-D2)
   - Projection-domain Richardson-Lucy with a pinhole PSF model and non-local-means pre-filtering [psf-modeling-image-restoration-cone-beam-ct_zhang_2014]; staged deconvolution + correlated-noise reconstruction [mbir-cone-beam-focal-spot-detector-blur_tilley_2017]; volume-domain damped Richardson-Lucy with a bead-measured 3D PSF and blind variants [volume-deconvolution-measured-psf-ct-calcification_song_2022] (medical application, generic method).
   - Gap: no source quantifying dimensional-measurement error before/after deconvolution for industrial parts (stated by search results; none read).
10. Composition and density data (P0-15; any level)
   - Open compendium of density and elemental composition for about 410 materials (Al alloys, stainless steels, Inconel, nylons, PET, polyethylene, detector crystals, building materials), PD [material-composition-compendium-radiation-transport_detwiler_2021]. Generic attenuation tables stay in P0-08 (XCOM, Hubbell; NIST tables 1-2 list densities and mass fractions of compounds). Density values used in Gallardo 2024 and Ostrowska 2024 (P0-08).
   - Gap: no open table for CT-relevant engineering materials such as Ti-6Al-4V, AlSi10Mg, PEEK, CFRP lay-ups (fibre/matrix densities, fibre volume fraction), filled polymers, or AM-process-dependent density; a 2026 study (PMC12916599, walled) says attenuation of 3D-printed polymers varies with additives and must be measured.

Data-level map (entries; "needs" = minimum input):
- D2/D3 only: mtf-estimation-sample-images_saiga_2017; non-uniform-spatial-resolution-xct-mtf_shan_2026; noise-power-micro-ct-system_ghani_2017 (two repeat scans); total-variation-denoising-chambolle-projection_duran_2013; closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023; noise-blur-removal-xct-synthcond_tsamos_2023; super-resolution-micro-ct-deeprock-edsrgan_wang_2019; nonlinear-decomposition-ct-metal-artifact-reduction_park_2017 (plus metal geometry); volume-deconvolution-measured-psf-ct-calcification_song_2022 (plus PSF).
- D2 + spectrum/material model (image-domain reprojection): multi-material-beam-hardening-correction-ct_zhao_2018.
- D2 + a second co-registered volume: noise2contrast-multi-contrast-denoising_wagner_2022.
- D0-D2 (projections plus a first reconstruction): iterative-beam-hardening-correction-ct_vangompel_2011; multi-material-beam-hardening-segmentation_cao_2019; beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019; beam-hardening-new-manifestation-correction_chen_2016; projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011; deep-learning-workflow-accelerated-industrial-xct_rahman_2023; noise2inverse-denoising-tomography_hendriksen_2020 (split reconstructions).
- D0-D1 (projections only): ring-artifact-correction-feature-sensitive_wedekind_2022; sparsity-ring-artifact-elimination-ct_selim_2022; dual-domain-regularization-ring-artifact-ct_zhu_2024; cone-beam-artefacts-directt_magkos_2021; psf-modeling-image-restoration-cone-beam-ct_zhang_2014; scatter-correction-regularized-deconvolution-cbct_xie_2016; mbir-cone-beam-focal-spot-detector-blur_tilley_2017.
- Any level (reference data): material-composition-compendium-radiation-transport_detwiler_2021; review: artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024.

Gaps (after one pass):
- Hardly any volume-only beam-hardening, scatter or metal correction validated on industrial parts with dimensional ground truth; the only quantified dimensional offsets are in the Cao work (simulation and phantoms) and in P0-09 / T02 sources.
- Deconvolution and learned deblurring: no source relating the correction to surface position or dimensional error; learned methods rely on synthetic or domain-specific training data; GAN texture hallucination is flagged by one source.
- PSF / MTF: no source read on 3D position-dependent PSF mapping for industrial cone-beam systems (Chen & Ning 2004 3D PSF by iterative edge blurring and the sphere-based 3D MTF papers are walled); no source relating MTF/ESF width to the sigmoid/erf edge model used for surface positioning other than Tilley (erf fit) and Shan (ESF around circular edges).
- NPS: local 3D NPS for FDK (Baek & Pelc) and task-based studies are walled; no NPS source for polychromatic industrial cone-beam systems with metal parts.
- Industrial-CT-specific items are mostly on NDT.net (iCT, WCNDT): Pauwels CNN scatter/BH, Zemek prior images for MAR, Herl multipositional fusion, Ametova Tuy condition, WCNDT 2012 data filtering.
- Chinese-language industrial CT artefact reviews (sciengine host reserved; CNKI / researching.cn / cttacn walled); German sweep only touched via BAM records (Lange backlighting items belong to P0-08 / T08).
- Material data: see topic 10.

Open questions (recorded, not answered):
- Does a finished (D2/D3) volume carry enough information to apply reprojection beam-hardening correction without projections, given that the image-domain variant needs a spectrum model and per-material attenuation values (Zhao 2018 tolerates +/-10 % attenuation mismatch in simulation; Cao thesis finds the segmentation approach least spectrum-sensitive)?
- How does smoothing/denoising shift the iso-surface position, and does the answer depend on filter type? (the dedicated studies were not readable.)
- What is the relation between an MTF-10 / MTF-50 value from an edge in a slice and the edge-position bias of threshold-based surface determination (T02)?
- Which uncertainty belongs to a learned correction stage (links to T01 P0-20)?

Saturation (§ 9.3): not saturated. In the last ten distinct queries or steps (post-reconstruction BHC, ring artefacts DL, super-resolution, TV, DIRECTT/BAM, Cao thesis, CAD-DL, Chinese sweep, scatter DL, filter effects) about 5 yielded new includable sources (roughly 40-50 %), but many were medical or geoscience; core industrial-CT items sit behind NDT.net, IOP, ScienceDirect, IEEE, Wiley and PMC walls. Language sweeps (de, zh, ja, ko, ru, fr) not performed beyond one Chinese query.

Terminology (original-language terms included):
- beam hardening (Strahlaufhärtung, durcissement de faisceau, 射束硬化 / 射线硬化); cupping (杯状伪影); streak/band artefacts (带状伪影, Streifenartefakte); hole artefact (圆孔伪影); linearisation (线性化校正); reprojection; Joseph-Spital (JS) method; empirical cupping correction (ECC); empirical dual-energy correction (EDEC); water precorrection; pseudo-monochromatic image; segmentation-based multi-material linearisation.
- ring artefact (Ringartefakt, 环状伪影); stripe removal; wavelet-FFT; polar-coordinate transform; response inconsistency compensation coefficient; flat-field normalisation error.
- metal artefact reduction (MAR); NMAR (named in sources only); photon starvation; interpolation / inpainting of metal traces; prior image.
- cone-beam artefact; Tuy sufficiency condition; FDK (Feldkamp-Davis-Kress); axial intensity drop; missing cone; DIRECTT.
- PSF, LSF, ESF (edge spread function), MTF (modulation transfer function), MTF-10 / MTF-50, NPS (noise power spectrum), NEQ, DQE; edge method; sphere method; pinhole / beam-stop plate; erf (error function) edge model; Gaussian PSF; focal-spot blur; scintillator blur.
- deconvolution (Entfaltung, 反卷积); Richardson-Lucy (Lucy-Richardson); damped RL; blind deconvolution; Wiener filter; regularisation.
- denoising: total variation (ROF, Chambolle); non-local means; bilateral; median; BM3D; Noise2Noise / Noise2Void / Noise2Self / Noise2Inverse; self-supervised; synthetic training data; super-resolution (SRCNN, EDSR, GAN).
- composition data: mass fraction, atom fraction, atom density, bulk density, Bragg additivity.

## L2 topic notes

See topics 1-10 above; the numbered list is the topic digest. Slugs refer to `sources.md` in this folder.

Access notes for later passes:
- Worked without wall: link.springer.com /content/, lirias.kuleuven.be retrieve and bitstream URLs, arxiv.org/pdf (15 s delay), osti.gov servlets, opus4.kobv.de (BAM; DC.rights is in the record meta tags), cg.tuwien.ac.at, euspen.eu knowledge base, journals.plos.org printable PDF, nature.com article PDF, ipol.im, hplpb.com.cn.
- Walls met: pmc.ncbi.nlm.nih.gov (reCAPTCHA after one article HTML succeeded), opg.optica.org (Radware captcha), ScienceDirect, IOP, IEEE, Wiley, NDT.net, researchgate; OpenAlex daily budget exhausted (HTTP 429); zenodo.org robots disallow /api and /search; visielab.uantwerpen.be returns an archive-mirror page.
- Hosts that reserve or restrict: DTU Orbit (TDM/AI reservation footer); sciengine.com (AI agents named in robots, from § 5); IEEE accepted-manuscript notices ("personal use") on PMC copies.

Proposed new areas: none beyond (a) a possible small area "material attenuation and composition data for engineering materials (alloys, filled polymers, composites, AM-dependent density)" if the user wants P0-15 pursued beyond the compendium found here; (b) "learned correction stages: training data, synthetic-to-real transfer, uncertainty" which overlaps T01 P0-20.
