# T03 sources (stages E, F)

### ring-artifact-correction-feature-sensitive_wedekind_2022
- cite: Wedekind, M.; Castillo, S.; Magnor, M. (2023). Feature-Sensitive Ring Artifact Correction for Computed Tomography. Journal of Nondestructive Evaluation 42:5. doi:10.1007/s10921-022-00914-w
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s10921-022-00914-w.pdf (publisher version; local library/ring-artifact-correction-feature-sensitive_wedekind_2022.pdf/.txt)
- found: 2026-11-12 OpenAlex "ring artifact reduction computed tomography reconstructed images"
- areas: T03
- stages: E, B
- data-levels: D0-D1 (sinogram / projection domain; not a volume-domain method)
- summary: Ring artefacts from imperfectly normalised detector elements are corrected on the sinogram by estimating a per-pixel gain and offset (linear regression of the measured response against the median of the eight neighbours) using, per pixel, only the projections where local variation near that pixel is small. Works inline during acquisition and can be limited to a column around the rotation axis.
- concepts: ring artefact; gain and offset normalisation error; median-of-neighbours reference; pixel-wise projection subset; inline correction; alternative of polar-coordinate smoothing in the reconstructed image (Gaussian, wavelet-FFT, total variation) cited
- inputs/outputs: projections (after dark/flat normalisation) -> corrected projections (then reconstruct).
- materials/conditions: synthetic Shepp-Logan and cylinder; real scan 1000 projections of 1024 x 1024 (or 1504 x 1256 inline case).
- reported-results: on synthetic data RMSE vs ground truth 24.3 % of the uncorrected value (gain+offset, subset) versus 75.3 % for a reconstruction-software ring correction level 1 and 178 % for a wavelet-FFT method; added computation about 6 % of an FDK run (1.3 s vs 21 s, one GPU).
- stated-limitations: code not public (industrial cooperation); unfit projections must be omitted; accuracy lower when run inline.
- implementations-mentioned: none public; compares to a commercial reconstruction package's ring correction (fact only) and Münch et al. wavelet-FFT.
- follow-up: Münch 2009 Optics Express (wavelet-FFT); Croton 2018 (gain-offset sweep); Salehjahromi 2019 (below)

### noise2inverse-denoising-tomography_hendriksen_2020
- cite: Hendriksen, A.A.; Pelt, D.M.; Batenburg, K.J. (2020). Noise2Inverse: Self-Supervised Deep Convolutional Denoising for Tomography. IEEE Transactions on Computational Imaging 6:1320-1335. doi:10.1109/TCI.2020.3019647 (arXiv:2001.11801)
- lang: en
- type: journal
- tier: T1
- copyright: FR (arXiv version)
- read-copy: https://arxiv.org/pdf/2001.11801v3 (preprint v3; local library/noise2inverse-denoising-tomography_hendriksen_2020.pdf/.txt)
- found: 2026-11-12 WebSearch "Noise2Inverse self-supervised denoising tomography"
- areas: T03
- stages: F, D
- data-levels: D0-D2 (needs the projections split into K disjoint subsets, each reconstructed separately; cannot be applied to a finished D2/D3 volume alone)
- summary: Self-supervised CNN denoiser for tomography. Projections (angles) are split into K interleaved subsets; each subset is reconstructed on its own, giving K independent-noise volumes. A CNN is trained to map the mean of K-1 sub-reconstructions (or one) to the held-out one; the theory shows that this converges to the clean image if noise in the sub-reconstructions is zero-mean and independent. At inference all input arrangements are averaged. Needs no noise model and no clean data.
- concepts: Noise2Noise / Noise2Self lineage; X:1 and 1:X training strategies; K splits; mixed-scale dense (MS-D) network; compared with SIRT, TV minimisation, BM3D, deep image prior, supervised CNN; noise correlation between pixels of a reconstruction
- inputs/outputs: projection/sinogram data -> K sub-reconstructions -> trained network -> denoised reconstruction.
- materials/conditions: simulated foam phantoms with several Poisson noise levels; simulated low-dose abdominal CT; one real synchrotron dataset (glass beads, 6 ms/projection). Only simulated and synchrotron data in the paper; lab polychromatic data not tested.
- reported-results: on simulated foam datasets PSNR about 21.7 dB (SSIM 0.79) for the method in the highlighted table row against lower values for SIRT (18.8 dB); a supervised CNN trained on clean data scored slightly higher. K = 4 reported as a robust choice (attributed).
- stated-limitations: relies on independence of noise between sub-reconstructions; correlated noise or artefacts shared by all subsets (e.g. systematic ring, beam hardening, scatter) are not removed (inferred from the assumption statement).
- training-data: trained on the single scan being denoised (self-supervised); network trained per dataset for 100 epochs in the experimental case.
- implementations-mentioned: msd_pytorch (MS-D network); TomoPy for preprocessing; code name noise2inverse (authors' repository, not inspected here).
- follow-up: Rotational augmented Noise2Inverse arXiv:2312.12644; Lehtinen 2018 Noise2Noise; Batson & Royer 2019 Noise2Self

### iterative-beam-hardening-correction-ct_vangompel_2011
- cite: Van Gompel, G.; Van Slambrouck, K.; Defrise, M.; Batenburg, K.J.; de Mey, J.; Sijbers, J.; Nuyts, J. (2011). Iterative correction of beam hardening artifacts in CT. Medical Physics 38(S1):S36-S49. doi:10.1118/1.3577758
- lang: en
- type: journal
- tier: T1
- copyright: FR (author manuscript)
- read-copy: https://lirias.kuleuven.be/retrieve/b2a470cd-625a-4852-89b6-127f0d5cdacb (author manuscript; local library/iterative-beam-hardening-correction-ct_vangompel_2011.pdf/.txt)
- found: 2026-11-12 OpenAlex "post-reconstruction beam hardening correction industrial computed tomography image-based"
- areas: T03
- stages: E, D
- data-levels: D0-D2 (measured sinogram plus an initial reconstruction that is segmented; the ISP variant is a sinogram preprocessing step)
- summary: Corrects beam hardening when the spectrum and material attenuation values are unknown. The object is segmented (thresholds, k-means start) into a few materials; the spectrum (few energy bins) and per-material relative attenuation are estimated by minimising the difference between measured and simulated polychromatic sinograms. Three variants: gradient-based reconstruction (IGR), FBP-based update (IFR) and an iterative sinogram precorrection (ISP).
- concepts: polychromatic forward model; N-material segmented image; spectrum parameterised by energy bins; alternating segmentation and parameter update; tolerance to poor segmentation; Joseph-Spital-type reprojection of segmented materials
- inputs/outputs: measured sinogram (+ preliminary FBP image) -> corrected image or corrected sinogram; estimated bin weights and material attenuation values.
- materials/conditions: real data from a high-contrast and a low-contrast three-material hardware phantom plus simulated clinical data (medical origin; physics is geometry-agnostic).
- reported-results: all three methods reduce cupping so that homogeneous regions reconstruct homogeneously, including with a poor initial segmentation (qualitative, as stated).
- stated-limitations: IGR computationally expensive; IFR has no convergence guarantee; assumes few distinguishable materials.
- follow-up: Joseph & Spital 1978; Krumm, Kasperl, Franz 2008 (multi-material, NDT&E Int.); Van Slambrouck & Nuyts 2012; De Man 2001 iterative polychromatic

### multi-material-beam-hardening-segmentation_cao_2019
- cite: Cao, W.; Hawker, S.; Fardell, G.; Price, B.; Dewulf, W. (2019). An improved segmentation method for multi-material beam hardening correction in industrial X-ray computed tomography. Measurement Science and Technology 30(10):105402 (as indexed). doi:10.1088/1361-6501/ab30bb
- lang: en
- type: journal
- tier: T1
- copyright: FR (author manuscript)
- read-copy: https://lirias.kuleuven.be/retrieve/7f832b5c-b78c-48df-b399-a58ddfe3aa29 (author manuscript; local library/multi-material-beam-hardening-segmentation_cao_2019.pdf/.txt)
- found: 2026-11-12 OpenAlex "post-reconstruction beam hardening correction industrial computed tomography image-based"
- areas: T03
- stages: E
- data-levels: D0-D2 (initial reconstruction -> propagation lengths of the dense material -> correction of projections -> new FBP; needs projections)
- summary: Statistical-learning variant of the Joseph-Spital segmentation framework for dual- or multi-material objects. A table of polychromatic vs monochromatic projection values (surface in dimension of path lengths of each material) is simulated from the transmission model and a regression model for the correction is trained; the path length of the strongly absorbing material through each ray is traced from an initial reconstruction; projections are corrected and reconstructed by FBP.
- concepts: Joseph-Spital (JS) beam-hardening framework; multi-dimensional polychromatic surface and monochromatic hyperplane; regression model replacing lookup tables; propagation length of hard material; linearisation limited to one material
- inputs/outputs: raw/normalised projections + initial reconstruction + assumed spectrum -> corrected projections -> FBP volume.
- materials/conditions: simulated four-material phantom (Ti, Cu, stainless steel in a plastic matrix, 150 kVp, 2 mm Al); experimental steel-in-nylon rod phantom (240 kVp, unfiltered) and PTB Al/Ti multi-material hole cube (200 kVp, unfiltered), lab cone-beam systems.
- reported-results: comparable performance to conventional JS with 0.6 % of its memory; hole-radius offsets in a simulated case: largest about 10 um without correction vs under 3 um corrected; four-material simulation offsets under 2 um (attributed, simulation).
- stated-limitations: requires the spectrum model and material identities; segmentation quality of the initial image matters; accuracy tested on few phantoms.
- implementations-mentioned: none public.
- follow-up: Krumm 2008; Reiter et al. multi-material hole-cube benchmark (P0-09 beam-hardening-multi-material-reference_reiter_2018); Brabant 2012 (closed)

### material-composition-compendium-radiation-transport_detwiler_2021
- cite: Detwiler, R.S.; McConn, R.J. Jr.; Grimes, T.F.; Upton, S.A.; Engel, E.J. (2021). Compendium of Material Composition Data for Radiation Transport Modeling, PNNL-15870 Rev. 2 (200-DMAMC-128170). Pacific Northwest National Laboratory. OSTI ID 1782721. (Earlier: Rev. 1, McConn et al. 2011, OSTI 1023125; Rev. 0, Williams et al. 2006, OSTI 902408)
- lang: en
- type: report
- tier: T2
- copyright: PD
- read-copy: https://www.osti.gov/servlets/purl/1782721 (US DOE report; local library/material-composition-compendium-radiation-transport_detwiler_2021.pdf/.txt, 298 pp.)
- found: 2026-11-12 WebSearch "Compendium of Material Composition Data for Radiation Transport Modeling"
- areas: T03 (absorbed P0-15)
- stages: E, F (material inputs for beam-hardening, scatter and simulation methods); also A
- data-levels: any (reference data)
- summary: Open tabulation of density, atom density and elemental composition (weight and atom fractions, with source references per material) for about 410 materials: elements, aluminium alloys (2024, 3003, 6061, 7075 and others), stainless steels (202, 302, 304 and others), Inconel 600/625/718, nylons (types 6, 6/6, 6/10, 11), PET, polyethylene, and many others, plus detector materials and building materials. Revision 2 reviews all entries and adds 39 materials; data are also kept in a web database with isotope specification option.
- concepts: material composition; mass density; atom density; weight vs atom fraction; isotopic composition; representative values (variation in practice expected)
- inputs/outputs: material name -> density and elemental composition usable with XCOM-type attenuation calculators (P0-08 xcom-photon-cross-sections_berger_2010).
- materials/conditions: tabulated at nominal density; metals, alloys, polymers, ceramics, glasses, concretes, soils, detector crystals.
- reported-results: values stated as reasonably representative, with variations in composition and density expected in practice.
- stated-limitations: nominal values only; no uncertainty on composition or density; coverage of composites (carbon-fibre/epoxy lay-ups) not apparent in the table of contents (not checked in full).
- implementations-mentioned: web database maintained by PNNL (URL not recorded here); MCNP input conventions.
- follow-up: composition data for fibre-reinforced polymers and filled polymers; NIST Standard Reference Data on stainless steel compositions

### psf-modeling-image-restoration-cone-beam-ct_zhang_2014
- cite: Zhang, H.; Huang, K.-D.; Shi, Y.-K.; Xu, Z. (2014). Point spread function modeling and images restoration for cone-beam CT. arXiv:1406.3157 (submitted to Chinese Physics C)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1406.3157 (preprint; local library/psf-modeling-image-restoration-cone-beam-ct_zhang_2014.pdf/.txt)
- found: 2026-11-12 WebSearch "deconvolution reconstructed CT volume point spread function ... industrial cone-beam"
- areas: T03
- stages: F, B
- data-levels: D0-D1 (restores projection images before reconstruction; PSF measured with a pinhole plate)
- summary: Measures the projection-domain PSF of a flat-panel cone-beam system with a thick lead plate carrying a pinhole of the same size as the nominal focal spot, fits a 2D Gaussian (amplitude a, width b) and models a and b as polynomials of tube voltage and projection grey level (16 measured settings, 100-400 kV), so the PSF for other scan settings is computed without new measurements. Projections are then deconvolved with Richardson-Lucy (blind iteration used only to obtain the PSF) after non-local-means pre-denoising (noise image added back) and restricted to a segmented rectangle around the object.
- concepts: pinhole / beam-stop-plate PSF measurement; system PSF = detector PSF convolved with focal-spot PSF; Gaussian PSF model; Richardson-Lucy; non-local means pre-filtering; pre-segmentation; comparison of PSF measurement routes (grating, slit, step edge, pinhole)
- inputs/outputs: averaged pinhole projections + scan voltage and grey level -> PSF model; raw projections -> restored projections -> reconstruction.
- materials/conditions: 450 kV tube with 2.5 mm nominal focus, amorphous-silicon flat panel, 20 mm lead plate with 2.5 mm pinhole; 100-400 kV.
- reported-results: fitted Gaussian widths b about 3.7-4.2 pixels over the 16 settings (increase with kV); restoration sharpens edges at roughly constant noise level (qualitative, as stated).
- stated-limitations: assumes linear shift-invariant PSF; no quantitative dimensional evaluation; Gaussian shape assumed.
- follow-up: Chen & Ning 2004 Phys Med Biol 49:1865 (3D PSF by iterative edge-blurring; IOP, not read); Ohkubo 2009 Med Phys (PSF by deconvolution of phantom)

### multi-material-beam-hardening-correction-ct_zhao_2018
- cite: Zhao, W.; Li, D.; Niu, K.; Qin, W.; Peng, H.; Niu, T. (2018). Multi-materials beam hardening artifacts correction for computed tomography (CT) based on X-ray spectrum estimation. arXiv:1812.02365
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1812.02365 (preprint; local library/multi-material-beam-hardening-correction-ct_zhao_2018.pdf/.txt)
- found: 2026-11-12 OpenAlex "beam hardening correction polychromatic multi-material reprojection image domain"
- areas: T03
- stages: E
- data-levels: D2 (image-domain variant: forward-project the uncorrected volume) or D0-D2 (projection-domain variant); needs an estimated spectrum and material attenuation values
- summary: Segments the uncorrected reconstruction into a few components (simple segmentation), reprojects the template with the estimated polychromatic spectrum and with a single monochromatic energy, and adds the scaled difference to the raw projections (projection-domain version) or reconstructs the difference as an artefact image added to the uncorrected volume (image-domain version). The spectrum is estimated from the data with a small set of model spectra.
- concepts: reprojection-based beam hardening correction (Joseph-Spital family); template image from segmentation; spectrum estimation from model spectra; polychromatic vs monochromatic forward projection; image-domain implementation; robustness to attenuation-coefficient mismatch (attenuation values from NIST tables, +/-10 % tested); comparison with empirical beam hardening correction and water correction
- inputs/outputs: uncorrected volume (or projections) + spectrum model + per-component attenuation coefficients -> artefact image or corrected projections -> corrected volume.
- materials/conditions: medical diagnostic scanner (80 kVp), PMMA cylinder with Al and water inserts (simulated and measured), animal data; physics is object-agnostic.
- reported-results: reduces cupping and streaks and restores CT-number accuracy; tested with component attenuation values scaled to 90 % and 110 % (attributed; numbers in paper).
- stated-limitations: needs segmentation into few components; sensitive to spectrum/attenuation assumptions; medical scanner only.
- follow-up: empirical beam hardening correction (Kyriakou 2010); Joseph & Spital 1978

### deep-learning-workflow-accelerated-industrial-xct_rahman_2023
- cite: Rahman, O.; Venkatakrishnan, S.V.; Scime, L.; Brackman, P.; Frederick, C.; Dehoff, R.; Paquit, V.; Ziabari, A. (2023). Deep learning based workflow for accelerated industrial X-ray computed tomography. arXiv:2309.14371
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2309.14371 (preprint; local library/deep-learning-workflow-accelerated-industrial-xct_rahman_2023.pdf/.txt)
- found: 2026-11-12 WebSearch "deep learning beam hardening artifact correction industrial CT reconstructed images neural network"
- areas: T03
- stages: E, F, D
- data-levels: D0-D2 (stage 1 corrects projections using a thickness estimate from a segmented first reconstruction; stage 2 is volume-to-volume on an FDK volume)
- summary: Two-stage workflow for single-material metal AM parts. Network 1 (fully connected) maps (measured projection value, estimated path length) pairs to the three parameters of a two-energy beam-hardening model; averaged parameters give a linearisation polynomial. It is trained only on synthetic data from the bimodal energy model, so no calibration scans or material knowledge are needed. Network 2 is a U-Net that maps a sparse-view FDK volume to a dense-view model-based-reconstruction-like volume, trained on dense scans of several parts.
- concepts: bimodal-energy beam-hardening model (Van de Casteel); thickness from Otsu-segmented FDK volume forward-projected; learned linearisation parameters; U-Net artefact/noise reduction; sparse-view CT; bias-free CNN for generalisation
- inputs/outputs: raw projections -> BH-corrected projections -> sparse-view FDK volume -> improved volume.
- materials/conditions: laser-powder-bed AM parts in steel, aluminium, Inconel, AlCe, NiCo; industrial cone-beam system; the reference BH correction used CAD-based thickness.
- reported-results: stated to generalise across several alloys and sparsity levels without retraining (qualitative / image comparisons in the paper).
- stated-limitations: single-material parts only for stage 1; stage 2 trained on dense scans of the same machine type.
- training-data: stage 1 synthetic (uniform parameter ranges from past alloys, extended about 20 % up and 15 % down); stage 2 dense-view scans of 3D-printed test components in three materials plus FDK-to-reference pairs.
- implementations-mentioned: none stated in the part read.
- follow-up: Ziabari et al. beam-hardening and CAD-based deep learning for 3D-printed metal parts; Venkatakrishnan MBIR

### scatter-correction-regularized-deconvolution-cbct_xie_2016
- cite: Xie, S.; Yan, R. (2016). Scattering correction based on regularization de-convolution for Cone-Beam CT. arXiv:1604.01581
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1604.01581 (preprint; local library/scatter-correction-regularized-deconvolution-cbct_xie_2016.pdf/.txt)
- found: 2026-11-12 WebSearch "image-domain cupping correction empirical cupping correction ... scatter"
- areas: T03
- stages: E, B
- data-levels: D0-D1 (deconvolves projections with a scatter kernel before reconstruction)
- summary: Convolution-based scatter mitigation; the unknown scatter kernel is estimated from the scatter-contaminated projection by alternating minimisation with an l1-l2 regularisation on both the intermediate image and the kernel, and the projection is deconvolved with it.
- concepts: scatter kernel estimation; blind deconvolution; bi-l1-l2 regularisation; convolution-based scatter correction
- inputs/outputs: contaminated projections -> scatter-reduced projections.
- materials/conditions: medical CBCT phantom data; not industrial.
- reported-results: scatter artefact index reduced from 12.930 to 2.133 (as stated, own metric).
- stated-limitations: not evaluated on industrial metal parts; single kernel assumed.
- follow-up: kernel superposition methods in P0-08 scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016

### nonlinear-decomposition-ct-metal-artifact-reduction_park_2017
- cite: Park, H.S.; Lee, S.M.; Kim, H.P.; Seo, J.K. (2017). Machine-learning-based nonlinear decomposition of CT images for metal artifact reduction. arXiv:1708.00244
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1708.00244 (preprint; local library/nonlinear-decomposition-ct-metal-artifact-reduction_park_2017.pdf/.txt)
- found: 2026-11-12 WebSearch "deep learning beam hardening artifact correction industrial CT reconstructed images neural network"
- areas: T03
- stages: E
- data-levels: D2-D3 (image-domain, volume in -> artefact image out; needs knowledge of the metal geometry or segmentation of the implant)
- summary: Observes that, for metal inserted in a water-like background, the beam-hardening artefact can be approximated by subtracting the image of the metal alone, so a U-Net-type multiscale CNN is trained on pairs of (image with metal, artefact generated by the metal only), never needing artefact-free ground truth of real objects. The extracted artefact is subtracted from the corrupted image. Implant-specific: tied to the metal shape.
- concepts: image-domain beam-hardening extraction; metal-only simulation; multi-scale CNN (U-net); implant-specific training; artefact image subtraction
- inputs/outputs: volume with metal artefacts (and metal mask) -> estimated artefact image -> corrected volume.
- materials/conditions: real pelvis CT scans with simulated hip prostheses (medical; physics of dense insert in a lighter matrix transfers conceptually, mathematics not material-specific).
- reported-results: lowest normalised RMS deviation among compared correction methods on four pelvis test images (e.g. 13.6-16.9 versus 46.7-65.8 for uncorrected, in the paper's units), training about one hour, 200 epochs.
- stated-limitations: implant-specific (the network is trained per metal geometry); small training set; background-dependent assumption of water-like surrounding.
- training-data: simulated metal-only artefact pairs generated from real metal-free scans; no ground truth needed.
- follow-up: Lin 2019 DuDoNet (arXiv:1907.00273); Gjesteby 2016 MAR review (IEEE Access)

### projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011
- cite: Amirkhanov, A.; Heinzl, C.; Reiter, M.; Kastner, J.; Gröller, M.E. (2011). Projection-Based Metal-Artifact Reduction for Industrial 3D X-ray Computed Tomography. IEEE Transactions on Visualization and Computer Graphics 17(12):2193-2202. doi:10.1109/TVCG.2011.228
- lang: en
- type: journal
- tier: T1
- copyright: FR (author copy on the group's publication page)
- read-copy: https://www.cg.tuwien.ac.at/research/publications/2011/amirkhanov-2011/amirkhanov-2011-paper.pdf (author copy; local library/projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011.pdf/.txt)
- found: 2026-11-12 OpenAlex "metal artifact reduction industrial computed tomography"
- areas: T03
- stages: E, J
- data-levels: D0-D2 (segments metal in the reconstructed volume, forward-projects the metal mask into the projections, interpolates the voided regions in 2D, reconstructs, then fuses the metal back into the volume)
- summary: Metal-artefact reduction for multi-material parts (plastic housings or connectors with metal inlays). Metal is first segmented in a reconstruction (with an interactive visual-analysis tool for parameter selection), its projection footprint is treated as void and filled by interpolation in each projection (3D sinogram viewed as a set of 2D sinograms), a metal-free reconstruction is made with GPU FDK, and the metal from the first reconstruction is re-inserted by a fusion stage. Compares conceptually with dual-energy, multi-scan fusion (Heinzl) and segmentation-based multi-material correction (Krumm).
- concepts: projection-space metal-artefact reduction; metal segmentation; forward projection of metal mask; interpolation of void regions (linear; directional and inpainting alternatives cited); re-insertion of metal (fusion); visual analysis of segmentation parameters
- inputs/outputs: raw projections + first reconstruction -> metal-free volume with metal re-inserted.
- materials/conditions: multi-material components (plug/connector specimens with metal parts in plastic) from industrial 3DXCT.
- reported-results: significant visible reduction of streaks and dark bands around metal, enabling material characterisation of the plastic (qualitative; no dimensional error figures in the sections read).
- stated-limitations: metal segmentation parameters need user input; interpolation of large void regions loses data inside/near metal.
- follow-up: Heinzl et al. multi-scan fusion (see T02 analysis-visualization-industrial-ct_heinzl_2008); Krumm, Kasperl, Franz 2008; Oehler & Buzug directional interpolation; NMAR (Meyer 2010)

### non-uniform-spatial-resolution-xct-mtf_shan_2026
- cite: Shan, S.; Sun, W.; Chen, X.; Lou, S. (2026). Investigating non-uniformity of spatial resolution in X-ray computed tomography. euspen's 26th International Conference & Exhibition, Krakow, June 2026 (2-page paper, ICE26263).
- lang: en
- type: conference
- tier: T2
- copyright: FR (euspen knowledge base, no licence stated)
- read-copy: https://www.euspen.eu/knowledge-base/ICE26263.pdf (publisher; local library/non-uniform-spatial-resolution-xct-mtf_shan_2026.pdf/.txt)
- found: 2026-11-12 lead from T02 log (euspen 2026 non-uniform resolution)
- areas: T03
- stages: F, P
- data-levels: D2 (MTF from reconstructed slices; simulation comparison needs the scan model)
- summary: Measures how spatial resolution varies within the scan volume. Two Nitinol tubes were scanned together, one on the rotation axis and one at the edge of the stage, in a physical scan and in a simulation. The outer tube edge profile (edge spread function, mapped around every angle and averaged per ring) is differentiated into a line spread function and Fourier transformed to an MTF; MTF-10 and MTF-50 are quoted as resolution measures.
- concepts: ESF map around a circular edge; mean LSF; MTF-10 / MTF-50; centre vs edge position resolution non-uniformity; slice upsampling by linear interpolation before profile extraction
- inputs/outputs: reconstructed slices of a cylindrical/tubular edge -> ESF -> LSF -> MTF curves.
- materials/conditions: Nitinol tubes 4.0 mm OD, 3.4 mm ID; 200 kV, 133 uA, 40 um voxel, 3142 projections, 2000 x 2000 detector, magnification 5; simulation without noise and scatter.
- reported-results: edge-position tube shows lower resolution; MTF-10 wavelength 88.5 um (centre) vs 97.3 um (edge) physical, 63.7 vs 67.3 um simulated; MTF-50 165 vs 183 um physical, 104 vs 114 um simulated (as stated).
- stated-limitations: preliminary; only one geometry; no noise or scatter in the simulation; future work to turn the effect into a measurement uncertainty contribution.
- implementations-mentioned: Python FDK, commercial analysis and simulation software used (fact only).
- follow-up: Sun et al. euspen 2016 (Nottingham) MTF method (ref. 4); Anam et al. 2025 Physica Medica 129:104876 statistical phase alignment of the ESF

### mtf-estimation-sample-images_saiga_2017
- cite: Saiga, R.; Takeuchi, A.; Uesugi, K.; Terada, Y.; Suzuki, Y.; Mizutani, R. (2018). Method for estimating modulation transfer function from sample images. Micron (preprint arXiv:1711.09776; published doi:10.1016/j.micron.2017.11.009)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1711.09776 (preprint; local library/mtf-estimation-sample-images_saiga_2017.pdf/.txt)
- found: 2026-11-12 WebSearch "euspen 2016 Nottingham ... modulation transfer function X-ray computed tomography"
- areas: T03
- stages: F, P
- data-levels: D2-D3 (needs only the reconstructed slice or image; no dedicated test object)
- summary: Estimates the MTF from an ordinary sample image by assuming a Gaussian PSF: the log of the squared Fourier magnitude plotted against squared frequency is linear at low frequencies for Gaussian blur, and the slope gives the PSF width; the MTF follows from the fitted Gaussian. Validated on electron-microscope and satellite images blurred with known PSFs and on an X-ray microtomography section, against an edge-profile MTF from an aluminium test object.
- concepts: image-only MTF estimation; Gaussian PSF assumption; log power spectrum vs squared frequency; noise floor kink; edge-method (LSF from edge profile) as reference
- inputs/outputs: single image or reconstructed slice -> Gaussian PSF width -> MTF.
- materials/conditions: transmission X-ray microscope tomography of a fly brain at 8 keV, 262 nm effective pixel (synchrotron origin; the method is image-mathematical and transfers to lab CT slices, subject to the Gaussian assumption); aluminium test pattern with 1.0-0.6 um wells.
- reported-results: MTF from the Gaussian approximation agrees with the edge-profile MTF within the plotted +/-10 % band on the micro-CT section (as stated); synthetic circular-aperture PSFs show deviation from the Gaussian approximation.
- stated-limitations: fails if no linear region exists in the log plot (non-Gaussian PSF); noise dominating the spectrum prevents estimation; image truncation produces spikes.
- follow-up: Mizutani et al. 2016 (PSF from sample images); Judy 1976 edge method

### noise-power-micro-ct-system_ghani_2017
- cite: Ghani, M.U.; Ren, L.; Wong, M.; et al. (2017). Noise power characteristics of a micro computed tomography system. Journal of Computer Assisted Tomography 41(1):82-89. doi:10.1097/RCT.0000000000000483 (PMC5233553, author manuscript)
- lang: en
- type: journal
- tier: T1
- copyright: FR (NIH-funded author manuscript, PMC)
- read-copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC5233553/ (author manuscript HTML; local library/noise-power-micro-ct-system_ghani_2017.html/.txt)
- found: 2026-11-12 WebSearch "Baek Pelc local and global 3D noise power spectrum cone-beam PMC" (related hit)
- areas: T03
- stages: F, P
- data-levels: D2 (NPS computed from the reconstructed volume; needs two repeat scans for the difference method)
- summary: Measures 1D, 2D and 3D noise power spectra of a cone-beam micro-CT with the two-identical-scans subtraction method (factor 2 compensation; 16 overlapping 256 x 256 ROIs per slice, 24 VOIs per volume) and tracks how NPS changes with projection count, tube voltage, exposure, slice position, object diameter, voxel size, geometric and reconstruction magnification, and back-projection filter.
- concepts: NPS by repeated-scan subtraction; 3D NPS; in-plane vs z-plane noise power anisotropy; reconstruction-magnification (sinogram upsampling) effect on noise power; filter kernel effect on NPS width and amplitude
- inputs/outputs: two repeat reconstructions -> noise-only difference volume -> NPS curves.
- materials/conditions: preclinical flat-panel micro-focus system (127 um detector pitch), conical phantom tubes 16-70 mm, 50-90 kV, 17 s (512 views) and 122.5 s (918 views) scans; voxel size 118 um case.
- reported-results: noise power much lower with 3672 views than 511 views at equal exposure rate, similar at equal total exposure; 50 kV noisier than 90 kV at equal exposure; 16 mm tube less noisy than 28 and 56 mm; in-plane noise power lower than z-plane (all as stated).
- stated-limitations: vendor reconstruction not documented (interpolation scheme unknown); phantom study on one system.
- follow-up: Baek & Pelc 2011 Med Phys 38:2122 (local and global 3D NPS in FDK cone-beam; PMC3078160, not read); Zeng 2019 local NPS estimation (Wiley); Siewerdsen 2002 NEQ for cone-beam

### noise2contrast-multi-contrast-denoising_wagner_2022
- cite: Wagner, F.; Thies, M.; Pfaff, L.; Maul, N.; Pechmann, S.; Gu, M.; Utz, J.; Aust, O.; Weidner, D.; Neag, G.; Uderhardt, S.; Choi, J.-H.; Maier, A. (2022). Noise2Contrast: Multi-Contrast Fusion Enables Self-Supervised Tomographic Image Denoising. arXiv:2212.04832
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2212.04832 (preprint; local library/noise2contrast-multi-contrast-denoising_wagner_2022.pdf/.txt)
- found: 2026-11-12 WebSearch "self-supervised denoising 3D volume lab X-ray micro-CT Noise2Void Noise2Noise"
- areas: T03
- stages: F
- data-levels: D2-D3 (two or more reconstructions of the same object at different contrasts, e.g. dual-energy, with independent noise; training on reconstructed images)
- summary: Self-supervised denoiser trained from several measured contrasts of the same object: the denoiser is stacked with a domain-transfer operator between contrasts so that independent noise in the other contrast provides the training target. Tested on brain MRI and on dual-energy X-ray microscopy of a mouse tibia (medical/biological; the idea applies to any dual-energy or multi-energy volume set).
- concepts: self-supervised denoising; Noise2Void baseline; domain-transfer operator; known-operator learning; independence of noise between contrasts
- inputs/outputs: registered multi-contrast volumes -> denoised volume per contrast.
- materials/conditions: brain MRI and dual-energy CT X-ray microscopy data (biological samples, so out of project scope in application; method mathematical).
- reported-results: gain over the noisy baseline of 43.6-50.5 % PSNR and 57.1-77.1 % SSIM on the dual-energy data, 4.7-11.0 % / 4.8-7.3 % on MRI, and exceeding other self-supervised baselines (as stated).
- stated-limitations: needs multiple co-registered contrasts with independent noise; contrasts must be related by a learnable transfer.
- training-data: self-supervised; trained on the same scans (no clean data).
- follow-up: Noise2Inverse (noise2inverse-denoising-tomography_hendriksen_2020); Noise2Void (Krull 2019); multi-material photon-counting micro-CT with self-supervised 3D denoising (Brun et al. 2022, Optics Express 30:42995, code N2N_3D)

### mbir-cone-beam-focal-spot-detector-blur_tilley_2017
- cite: Tilley, S. II; Siewerdsen, J.H.; Stayman, J.W. (2016). Model-based iterative reconstruction for flat-panel cone-beam CT with focal spot blur, detector blur, and correlated noise. Physics in Medicine and Biology 61(1):296-319. doi:10.1088/0031-9155/61/1/296 (arXiv:1706.05418, author-created version)
- lang: en
- type: journal
- tier: T1
- copyright: FR (author-created version on arXiv)
- read-copy: https://arxiv.org/pdf/1706.05418 (author-created, un-copyedited version; local library/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.pdf/.txt)
- found: 2026-11-12 WebSearch "edge spread function error function fit computed tomography blur sigma sub-voxel edge position"
- areas: T03
- stages: F, D, C
- data-levels: D0-D1 (staged: projection deconvolution of source and detector blur, log transform, then generalised least-squares reconstruction with a non-diagonal weighting for the correlated noise); the edge-fit measurements are the part that also works on D2 volumes
- summary: Models flat-panel cone-beam projections as blurred by a Gaussian focal-spot blur and a scintillator blur, which makes noise correlated between detector pixels. Projections are deconvolved and a correlated-noise (non-diagonal) statistical weighting is used in the reconstruction. Resolution in simulation is quantified by fitting an error-function model to the radial profile across a disc edge (FWHM from the fitted width); on the bench, source and detector MTFs are measured from tungsten-edge projections whose edge location is found by erf fits per row or column, with the ESF binned, differentiated and Fourier transformed, the detector MTF modelled as Gaussian x sinc, and the source MTF obtained by dividing the combined MTF by the detector MTF in several edge orientations.
- concepts: erf edge-response fit; ESF to LSF to MTF; source blur vs detector blur separation; Gaussian focal-spot blur model; correlated noise covariance; separable 2D MTF; staged deconvolution + generalised least squares
- inputs/outputs: projections + measured source/detector blur -> deblurred projections -> reconstruction with correlated-noise weighting; edge profiles -> FWHM / MTF.
- materials/conditions: simulated discs and lines; physical flat-panel cone-beam test bench (clinical-type tube, 0.34 mm FWHM scintillator blur and 0.70 mm FWHM focal-spot blur in the highlighted example).
- reported-results: using the correlated-noise model instead of an uncorrelated one increased resolution by 42 % at matched variance (6.9e-8 mm^-2) for the example system; benefits largest where source blur exceeds detector blur (as stated).
- stated-limitations: Gaussian blur models; shift-invariant blur; test-bench rather than industrial systems.
- implementations-mentioned: GPU separable-footprint projectors (cited), LSQR solvers; no public code stated in the part read.
- follow-up: Samei 1998 edge MTF technique; Tilley et al. staged deconvolution extensions

### volume-deconvolution-measured-psf-ct-calcification_song_2022
- cite: Song, Y.; Hoori, A.; Wu, H.; Vembar, M.; Al-Kindi, S.; Ciancibello, L.; Terry, J.G.; Jacobs, D.R. Jr.; Carr, J.J.; Wilson, D.L. (2022). Improved accuracy and reproducibility of coronary artery calcification features using deconvolution. arXiv:2207.05879 (published in a medical-imaging journal; DOI not recorded)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2207.05879 (preprint; local library/volume-deconvolution-measured-psf-ct-calcification_song_2022.pdf/.txt)
- found: 2026-11-12 WebSearch "3D deconvolution reconstructed micro-CT volume measured PSF improves resolution"
- areas: T03
- stages: F
- data-levels: D2 (applied to the reconstructed volume; needs the 3D PSF, either measured with small beads or estimated blind from high-detail structures)
- summary: Deconvolves reconstructed CT volumes before feature extraction. Two routes: damped Richardson-Lucy with a PSF measured from small spherical beads in a phantom (9 beads averaged; bead sphere of 0.2 mm; PSF modelled as Gaussian and resampled by cubic convolution, 80 iterations, damping threshold 0 HU, noise array from a homogeneous region) combined with a 3D edge-seeking diffusion filter to suppress noise (5 iterations), and 3D blind deconvolution where the PSF is optimised on high-detail structures. Output features (volume, mass, Agatston-type score) are more accurate and reproducible.
- concepts: 3D Lucy-Richardson; damped RL; blind deconvolution; PSF from bead phantom; noise array; anisotropic (edge-seeking) diffusion regularisation; ringing; partial-volume effect
- inputs/outputs: reconstructed volume + PSF (measured or blind) -> deconvolved volume -> object features.
- materials/conditions: medical calcium-scoring scans (phantom with known calcium mass, cadaver hearts, cohort scans); application is medical, method is generic volume deconvolution and is recorded for its mathematics only.
- reported-results: on cohort calcifications the errors in Agatston, volume and mass scores fall from 23 %, 18 %, -19 % to 9 %, 1 %, -1 %; reproducibility improved in 21 of 24 features (as stated).
- stated-limitations: deconvolution blurs/ringing risk for edges and small objects; PSF accuracy matters; clinical resolution regime.
- implementations-mentioned: none public stated.
- follow-up: Lucy 1974; Richardson 1972; Chen & Ning 2004 3D PSF by iterative edge blurring; PMB 2019 3D PSF from spheres of known radius (PubMed 31381159)

### closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023
- cite: Smith, J.D.; Garcia, C.; Rodriguez, J.; Scharf, T.W. (2023). Quantitative estimation of closed cell porosity in low density ceramic composites using X-ray microtomography. Scientific Reports 13:127. doi:10.1038/s41598-022-27114-w
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.nature.com/articles/s41598-022-27114-w.pdf (publisher version; local library/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.pdf/.txt)
- found: 2026-11-12 WebSearch "edge-preserving denoising micro-CT reconstructed volume total variation non-local means comparison"
- areas: T03
- stages: F, J, O
- data-levels: D2-D3 (denoises the reconstructed volume, then segments)
- summary: Three-stage pipeline for porosity in low-density ceramics where pore and matrix grey values overlap: 3D non-local means denoising (patch 9 x 9 x 9 voxels, search 7 voxels in the example), CNN segmentation trained on labels drawn on denoised slices, and 3D pore-metric analysis with a statistical confidence interval from the pore-size distribution (error bars from the number and size of pores, not from the denoising/segmentation systematic error). Compares Gaussian, median, bilateral and NLM filters on histograms and on 2D vs 3D NLM search windows.
- concepts: non-local means (NLM) with noise estimate and smoothing parameter; Gaussian / bilateral / median comparison; NLM computational cost O(N P d R d); histogram separation of phases after denoising; CNN segmentation on 2D slices; statistical error of porosity from pore distribution; over- and under-segmentation
- inputs/outputs: reconstructed XRM volume -> denoised volume -> segmentation -> porosity fraction with confidence interval.
- materials/conditions: SiC-TiC-diamond composites by reactive spark plasma sintering, porosity 2-9 vol%; 80 kV, 7 W, 20x objective, about 0.8 um effective pixel (lab microscope-type XRM).
- reported-results: NLM-CNN processing reduces over- and under-segmentation compared with thresholding; 95 % confidence intervals on porosity computed from the 3D pore distribution (Eq. 7 in the paper); one case with a -0.0083 % error against a reference is cited for a TiC-coated sample (as stated).
- stated-limitations: systematic error introduced by denoising/segmentation is not straightforward to estimate and is not included in the confidence interval; CNN trained on cross-sections (2D).
- training-data: CNN trained on manually annotated 2D slices of denoised volumes using a cloud-based tool.
- implementations-mentioned: cloud CNN segmentation tool (commercial vendor platform, fact only); NLM implementation not specified in the part read.
- follow-up: Buades, Coll, Morel 2005 non-local means (Multiscale Model. Simul. 4:490); TV denoising for pore extraction in AM parts (ResearchGate listing, not read)

### sparsity-ring-artifact-elimination-ct_selim_2022
- cite: Selim, M.; Rashed, E.A.; Atiea, M.A.; Kudo, H. (2022). Sparsity-based method for ring artifact elimination in computed tomography. PLoS ONE 17(6):e0268410. doi:10.1371/journal.pone.0268410
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0268410&type=printable (publisher version; local library/sparsity-ring-artifact-elimination-ct_selim_2022.pdf/.txt)
- found: 2026-11-12 OpenAlex "ring artifact reduction computed tomography reconstructed images"
- areas: T03
- stages: E, D
- data-levels: D0-D1 (the projection data are modelled as ideal values plus a ring-causing error term, solved during reconstruction)
- summary: Compressed-sensing formulation: projection data = ideal part + error part causing rings; sparsity-inducing norms on the error part (several norms compared), solved with ADMM; variants add a smoothing penalty and an angular-constrained form for errors that are constant over all angles (non-uniform detector sensitivity). Evaluated against Gaussian-polar, wavelet-FFT and other published ring removal methods.
- concepts: ring artefact as sinogram stripe error; sparsity-induced norms; ADMM; angular-constrained error (constant over angle); smoothing penalty; comparison with image-domain polar-coordinate and sinogram filtering methods (wavelet-FFT, Gaussian)
- inputs/outputs: sinogram -> corrected image reconstructed jointly with the error term.
- materials/conditions: simulated phantoms and one synchrotron propagation-based phase-contrast micro-CT dataset (SPring-8); method itself is geometry-agnostic.
- reported-results: RRMSE and SSIM improvements over compared methods in three simulation studies (tables in paper); real-data central slice visually corrected.
- stated-limitations: parameters of competing methods tuned for best RRMSE; iterative cost.
- follow-up: Münch et al. 2009 Optics Express 17:8567 (wavelet-FFT stripe removal); Wedekind 2022

### artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024
- cite: Amirian, M.; Barco, D.; Herzig, I.; Schilling, F.-P. (2024). Artifact Reduction in 3D and 4D Cone-beam Computed Tomography Images with Deep Learning - A Review. arXiv:2403.18565 (IEEE Access template)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2403.18565 (preprint; local library/artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024.pdf/.txt)
- found: 2026-11-12 WebSearch "deep learning beam hardening artifact correction industrial CT reconstructed images neural network arXiv"
- areas: T03
- stages: E, F, D
- data-levels: D0-D3 (review sorts methods by projection-domain, volume-domain and inside-reconstruction placement)
- summary: Review organised by artefact type (cone-beam geometry, low-dose and sparse-view, limited angle, scatter and beam hardening, metal, motion) rather than by network architecture, for medical cone-beam CT. It describes training-data generation and simulation pipelines per artefact (e.g. Monte Carlo scatter ground truth, metal insertion into clean volumes), and lists volume-domain U-Nets, GAN/CycleGAN and diffusion-based approaches and learned scatter estimators (deep scatter estimation, ScatterNet) against a classical scatter-kernel-superposition baseline. Notes that beam-hardening-specific learned studies are scarce compared with scatter and metal, and that open training datasets are lacking.
- concepts: projection-domain vs volume-domain vs in-reconstruction learning; deep scatter estimation; ScatterNet; CycleGAN CBCT-to-CT conversion; score-based/diffusion models; Monte Carlo-based ground truth; artefact simulation for training
- inputs/outputs: survey of mappings (projections or volumes in, corrected projections or volumes out).
- materials/conditions: medical CBCT only (radiotherapy, dental, orthopaedic); transfer to industrial parts is the reader's question and is not discussed by the authors.
- reported-results: qualitative synthesis; relative statements (a U-Net-based scatter estimator outperforms a fast adaptive kernel-superposition method; beam-hardening studies are scarce) as stated by the authors.
- stated-limitations: need for diverse, open datasets and simulations; research gaps listed by the authors.
- follow-up: Maier et al. 2018 Deep scatter estimation; Nomura et al. 2019 ScatterNet; Gjesteby et al. 2016 metal artefact review

### cone-beam-artefacts-directt_magkos_2021
- cite: Magkos, S.; Kupsch, A.; Bruno, G. (2021). Suppression of Cone-Beam Artefacts with Direct Iterative Reconstruction Computed Tomography Trajectories (DIRECTT). Journal of Imaging 7(8):147. doi:10.3390/jimaging7080147
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://opus4.kobv.de/opus4-bam/files/53108/Magkos_JImaging_7_2021_147.pdf (publisher version in BAM repository; local library/cone-beam-artefacts-directt_magkos_2021.pdf/.txt)
- found: 2026-11-12 WebSearch "DIRECTT iterative reconstruction cone-beam artefacts" -> BAM OPUS record 53108
- areas: T03
- stages: E, D
- data-levels: D0-D1 (iterative direct reconstruction from the projections with an artefact model; not applicable to a finished volume)
- summary: Circular-orbit cone-beam data violate Tuy's sufficiency condition, so FDK reconstructions lose grey value and image quality along the rotation axis with growing cone angle. The authors combine the DIRECTT algorithm (direct iterative reconstruction of CT trajectories) with a model of the cone-beam artefacts, estimating and compensating them, and describe superior volumes versus conventional algorithms. They cite earlier artefact subtraction methods: Hsieh's two-pass method (segment high-density material, estimate and subtract artefacts), Han and Baek's multi-pass variant for larger cone angles, and Maass et al.'s iterative estimate without segmentation.
- concepts: Tuy sufficiency condition; FDK cone-angle grey-value drop; two-pass / multi-pass artefact estimation; DIRECTT; artefact model; missing-cone data
- inputs/outputs: cone-beam projections of a circular scan -> volume with reduced cone-angle artefacts.
- materials/conditions: concrete rod; 3000 projections over 360 degrees, 2024 x 2024 detector, magnification 12.5, voxel size 0.016 mm, 0.5 mm Cu prefilter, 6 s per projection, lab cone-beam system.
- reported-results: qualitative; DIRECTT volumes free of the axial grey-value fall-off seen in FDK; applying DIRECTT to the whole dataset without the artefact model fails (severe artefacts and missing data) as stated.
- stated-limitations: plain DIRECTT is not suited to the whole cone-beam dataset; requires the artefact model; short article.
- implementations-mentioned: DIRECTT in-house implementation (authors; availability not stated in the part read).
- follow-up: Hsieh 2000 two-pass algorithm; Han & Baek; Maass et al. iterative artefact estimate; Magkos & Kupsch 2020 Rev. Sci. Instrum. (DIRECTT from limited number of projections); BAM record 53467 (poster-type record)

### noise-blur-removal-xct-synthcond_tsamos_2023
- cite: Tsamos, A.; Evsevleev, S.; Bruno, G. (2023). Noise and blur removal from corrupted X-ray computed tomography scans: A multilevel and multiscale deep convolutional framework approach with synthetic training data (BAM SynthCOND). Tomography of Materials and Structures 2:100011. doi:10.1016/j.tmater.2023.100011
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://opus4.kobv.de/opus4-bam/files/57912/1-s2.0-S2949673X23000098-main.pdf (publisher version in BAM repository; local library/noise-blur-removal-xct-synthcond_tsamos_2023.pdf/.txt)
- found: 2026-11-12 BAM OPUS search "DIRECTT Magkos" (neighbouring record 57912)
- areas: T03
- stages: F, E
- data-levels: D2-D3 (works on reconstructed volumes; the authors say it could be applied to projections too)
- summary: Sequential volume conditioning framework: deep denoising CNN, then deep deblurring (sharpening) CNN, then a low-intensity non-local-means pass (sigma 3, smoothing factor 1 chosen on synthetic data). Training uses synthetic XCT volumes of Al-Si metal-matrix-composite microstructures generated by an in-house library (BAM SynthMAT), since artefact-free experimental XCT volumes do not exist; brightness/contrast augmentation of +/-20 % is used to bridge the synthetic-experimental grey-level gap. Introduces 2D/3D ACEnet_Denoise and ACEnet_Deblur and "Assertive Contrast Enhancement" training; multi-view median inference. Also removes ring artefacts as a side effect.
- concepts: synthetic training data; ACEnet; Assertive Contrast Enhancement training; multi-view (mean/median) inference; sequential denoise-deblur-NLM; data conditioning; trim of 8 voxels at the volume border; in-situ fast scans, photon starvation
- inputs/outputs: corrupted reconstructed volume -> denoised, sharpened volume.
- materials/conditions: Al-Si12CuMgNi metal matrix composite microstructures; 512^3 voxel synthetic and experimental volumes (six experimental, three noise/blur levels); input patches 64^3 for the 3D network.
- reported-results: conditioning efficiencies stated as 92 % (combined denoising and sharpening), 99 % (denoising alone) and 95 % (sharpening alone) on the authors' metrics (histogram-based and SSIM-type); independent of artefact intensity (as stated).
- stated-limitations: slight over-conditioning (loss of grey levels) when re-applied to already conditioned data; trained for one material class; metrics partly defined on synthetic ground truth.
- training-data: seven synthetic 512^3 microstructures for training/validation, one for testing; no experimental labels.
- implementations-mentioned: BAM SynthMAT (MATLAB synthetic XCT library); the networks are the authors' own.
- follow-up: Tsamos et al. SynthMAT paper (reference 17 in the article); Magkos et al. 2021

### beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019
- cite: Cao, W. (2019). Development of Beam Hardening Correction Algorithms for Industrial Computed Tomography. PhD thesis, KU Leuven, Arenberg Doctoral School, Faculty of Engineering Technology (supervisors Dewulf, Kruth), 198 pp.
- lang: en
- type: thesis-phd
- tier: T2
- copyright: FR (standard rights-reserved notice)
- read-copy: https://lirias.kuleuven.be/server/api/core/bitstreams/d6ae4923-92fe-404d-8427-f7eaebd24ccc/content (repository PDF; local library/beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019.pdf/.txt)
- found: 2026-11-12 WebSearch "Wenchao Cao PhD thesis KU Leuven beam hardening ... industrial"
- areas: T03
- stages: E, F, B, P
- data-levels: D0-D2 (BHC variants: linearisation, segmentation-based multi-material linearisation, dual energy, iterative polychromatic; the pseudo-monochromatic synthesis method of Ch. 5.2 and spectral estimation need projections and spectra)
- summary: Comparative study and development of beam-hardening correction for multi-material industrial cone-beam CT. Ch. 2 compares four correction families (linearisation, segmentation-based multi-material linearisation after Joseph-Spital, dual-energy, iterative) on a virtual phantom with a "phantom-based validation framework" combining CNR, MTF (10 % value from ESF), and two task-driven artefact indices (streak/shading index SI, cupping index CI) and dimensional offsets. Ch. 3 tests sensitivity to spectral mismatch. Ch. 4 treats X-ray spectrum estimation from transmission measurements with step wedges (influence factors; an EM-based estimator that tolerates scatter without prior scatter correction). Ch. 5 develops (5.1) a regression-based memory-saving version of segmentation BHC (see multi-material-beam-hardening-segmentation_cao_2019) and (5.2) a neural-network pseudo-monochromatic image synthesis pipeline for multi-material objects. Ch. 6 applies the optimised ensemble with measured spectra to a rod phantom and the PTB multi-material hole cube on a Nikon XTH 450.
- concepts: Joseph-Spital segmentation linearisation; dual-energy BHC; iterative polychromatic reconstruction; CNR, MTF10, streak index, cupping index; spectral-mismatch sensitivity; transmission-based spectrum estimation (EM); narrow-beam collimation to minimise scatter; pseudo-monochromatic image synthesis; dimensional offsets as accuracy measure
- inputs/outputs: projections and/or reconstructions, measured or simulated spectra -> corrected volumes; step-wedge transmissions -> estimated spectrum.
- materials/conditions: Ti, steel, Cu, Al, PPS, nylon phantoms; simulated 50-240 kVp spectra; Nikon XTH 450 system; PTB multi-material hole cube.
- reported-results (as stated in the conclusions): linearisation reduces artefacts only near the hard material; segmentation-based linearisation reduces artefacts of both materials and improves dimensional accuracy but degrades low-contrast visibility; dual energy removes artefacts and improves low-contrast visibility and dimensional accuracy but is the most sensitive to spectral mismatch; the segmentation-based method is the least sensitive; iterative methods remove streaks but need much more memory, can produce aliasing near edges and give weaker dimensional accuracy.
- stated-limitations: dual-energy and iterative variants impractical for large data sets (e.g. 2000 x 2000 x 3600, 16 bit); spectra often unknown; scatter limits spectral estimation.
- training-data: NN pipeline trained on simulated data (details in Ch. 5.2).
- follow-up: Cao et al. 2018 Journal of Microscopy comparative assessment of BHC algorithms on simulated data; Cao et al. 2018 Meas. Sci. Technol. spectrum influence study; Pauwels, Cao et al. iCT 2019 CNN scatter/BH reduction (NDT.net, blocked)

### beam-hardening-new-manifestation-correction_chen_2016
- cite: Chen, Y.; Chen, S.; Li, J. (2016). 硬化伪影的新型表现形式及其校正 [Form and correction of a new type of artifact induced by beam hardening]. 强激光与粒子束 (High Power Laser and Particle Beams) 28(10):104001. doi:10.11884/HPLPB201628.160047
- title-orig: 硬化伪影的新型表现形式及其校正
- lang: zh
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://www.hplpb.com.cn/cn/article/pdf/preview/10.11884/HPLPB201628.160047.pdf (publisher PDF; local library/beam-hardening-new-manifestation-correction_chen_2016.pdf/.txt); host robots.txt returns 404 (no rules)
- found: 2026-11-12 WebSearch (Chinese) "工业CT 射线硬化伪影 校正 图像域 反卷积 点扩散函数"
- areas: T03
- stages: E
- data-levels: D0-D2 (polynomial linearisation uses the projections plus path lengths from a binarised first reconstruction)
- summary: Describes and explains by simulation a structure-related beam-hardening artefact: crossing dark bands between the holes of a titanium ring phantom combine into regularly arranged "hole artefacts" inside the central cavity, which can be mistaken for real features. A two-term polynomial model of the monochromatic-vs-polychromatic projection relation reproduces the effect; a third-order polynomial linearisation (fit of polychromatic projection to path length obtained by forward projecting the thresholded first reconstruction) suppresses it and improves hole geometry and measurement accuracy.
- concepts: 射束硬化 (beam hardening); 杯状伪影 (cupping); 带状伪影 (band/streak artefact); 圆孔伪影 (hole artefact); 线性化校正 (linearisation); 二值化分割、正投影 (binarisation, forward projection) for path length; 多项式拟合 (polynomial fit)
- inputs/outputs: polychromatic projections + path lengths from a segmented first reconstruction -> polynomial mapping -> linearised projections -> reconstruction.
- materials/conditions: self-made Ti alloy ring phantom (density 4.5 g/cm3, OD 25 mm, ID 15 mm, eight 3 mm holes); low-energy industrial CT of the authors' institute, 95 kV, 0.16 mm voxel.
- reported-results: fitted third-order mapping coefficients [0, 1, -0.380023, 0.077463] for the experiment (scan-, object- and data-dependent); hole artefacts clearly reduced and hole shape more regular (qualitative profiles in Fig. 7, 8).
- stated-limitations: single phantom; linearisation coefficients specific to scan conditions and object.
- follow-up: Ye & Zhang 2003 CT Theory and Applications 12(2):10 (spectrum estimation and BH correction); Li et al. 2014 HPLPB 26:059004 (cupping correction for low-energy industrial CT); Prell et al. 2010 (metal artefact, flat-detector CT)

### dual-domain-regularization-ring-artifact-ct_zhu_2024
- cite: Zhu, H.; Lu, X.; Qin, Y.; Yu, X.; Sun, T.; Zhao, Y. (2024). A Dual-domain Regularization Method for Ring Artifact Removal of X-ray CT. arXiv:2403.08247
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2403.08247 (preprint; local library/dual-domain-regularization-ring-artifact-ct_zhu_2024.pdf/.txt)
- found: 2026-11-12 WebSearch "arXiv ring artifact removal reconstructed slice polar coordinates stripe removal"
- areas: T03
- stages: E, B
- data-levels: D0-D2 (sinogram compensation coefficients plus a sparsity constraint on the reconstructed image; also its introduction classifies post-processing in polar coordinates as D2-only)
- summary: Ring-artefact removal that estimates per-detector-unit response compensation coefficients that may vary with projection view, using group-sparse and view-direction sparse constraints on the stripe component in the sinogram, together with a sparse constraint on the reconstructed image; solved by alternating minimisation with ADMM. The introduction gives a taxonomy: hardware (moving detector or sample during acquisition), flat-field correction, sinogram pre-processing (frequency or wavelet filtering), image post-processing in polar coordinates (ICA, variation-based, relative total variation) and dual-domain methods, and notes that polar-coordinate post-processing risks degrading spatial resolution.
- concepts: response inconsistency compensation coefficient; group sparsity; polar-coordinate (Cartesian-to-polar) ring-to-stripe transform; dual-domain methods; comparison with Podgorsak, Wu, Salehjahromi and Waveletfft-type methods
- inputs/outputs: dark/flat-normalised projections -> compensation coefficients -> corrected sinogram and image.
- materials/conditions: photon-counting detector scans (100 kV, 720 views, 2068 x 512 units of 0.075 mm, two energy bins 50/60 keV) of a water-and-bone sample and a pork-with-bone sample (biological sample, method mathematical).
- reported-results: compared visually and with metrics against four published ring removal methods; claims better structure preservation (numbers not recorded here).
- stated-limitations: real-data tests on a single photon-counting device; fan-beam formulation used as the example.
- follow-up: Salehjahromi et al. 2019 (Med Phys; ring total variation), Podgorsak, Wu methods; Davis et al. detector-motion hardware approach

### super-resolution-micro-ct-deeprock-edsrgan_wang_2019
- cite: Wang, Y.D.; Armstrong, R.T.; Mostaghimi, P. (2019). Boosting Resolution and Recovering Texture of micro-CT Images with Deep Learning. arXiv:1907.07131
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1907.07131 (preprint v3; local library/super-resolution-micro-ct-deeprock-edsrgan_wang_2019.pdf/.txt)
- found: 2026-11-12 WebSearch "super-resolution deblurring micro-CT volume deep learning paired low and high resolution scans"
- areas: T03
- stages: F
- data-levels: D2-D3 (2D slices of reconstructed volumes in, higher-resolution slices out)
- summary: Learned resolution enhancement for micro-CT of geological media: a super-resolution CNN (SRCNN) and a generative adversarial variant (EDSRGAN) trained to map low-resolution slices to high-resolution ones using a public training dataset of 12000 slice pairs (sandstone, carbonate, coal; 500 x 500 px) with noise and blur augmentation. The authors state that SRCNN gives +3-5 dB pixel accuracy (50-70 % lower relative error) over bicubic interpolation, while the adversarial network recovers texture that looks realistic but scores lower in pixel-wise accuracy; because texture and noise are both high-frequency features, the GAN may regenerate noise-like texture.
- concepts: single-image super-resolution; SRCNN; EDSR; GAN-based texture recovery; pixel-accuracy vs perceptual-quality trade-off; training pairs from downsampled high-resolution images; digital-rock micro-CT
- inputs/outputs: low-resolution slice -> super-resolved slice (3D handled slice-wise).
- materials/conditions: geological samples (not engineered materials); the mathematics and training-data design transfer to any micro-CT volume, the learned prior does not.
- reported-results: as in the summary (attributed to the authors, on their dataset).
- stated-limitations: GAN output can add plausible but non-physical texture; resolution gain judged mostly by image metrics.
- training-data: DeepRock-SR dataset (12000 slice pairs, public per the paper), low-resolution inputs synthesised from high-resolution slices.
- implementations-mentioned: dataset and code references in the paper (not inspected).
- follow-up: arXiv:2501.06939 (3D GAN with unpaired LSM data), arXiv:2505.18664 (octree GAN), arXiv:2111.01270 (EDSR for multiphase flow micro-CT); DeepDeblur3D (Tomography of Materials and Structures 2026, walled)

### total-variation-denoising-chambolle-projection_duran_2013
- cite: Duran, J.; Coll, B.; Sbert, C. (2013). Chambolle's Projection Algorithm for Total Variation Denoising. Image Processing On Line 3:311-331. doi:10.5201/ipol.2013.61 (communicated by A. Chambolle)
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-SA
- read-copy: https://www.ipol.im/pub/art/2013/61/article_lr.pdf (publisher; local library/total-variation-denoising-chambolle-projection_duran_2013.pdf/.txt)
- found: 2026-11-12 WebSearch "Chambolle algorithm for total variation minimization and applications"
- areas: T03
- stages: F
- data-levels: D2-D3 (generic image / volume denoiser; also usable as a regulariser inside reconstruction)
- summary: Describes the Rudin-Osher-Fatemi total-variation denoising model under additive white Gaussian noise and the implementation of Chambolle's dual projection algorithm for it, with the stopping criterion, the choice of the trade-off parameter lambda by matching the noise standard deviation sigma (an iteration that converges monotonically to the lambda with ||u - f||^2 = sigma^2), and a vectorial extension for colour images. Parameters are analysed and varied to give a reproducible implementation; C source code and an online demo accompany the article.
- concepts: total variation (TV); ROF model; Chambolle projection algorithm; trade-off parameter lambda vs noise sigma; stopping criterion; staircasing; edge-preserving regularisation
- inputs/outputs: noisy grey-level image + noise sigma (or lambda) -> denoised image; 3D use is a straightforward extension (not covered in the article).
- materials/conditions: natural test images with synthetic Gaussian noise; not CT-specific. CT noise is non-Gaussian and correlated after FBP, so the Gaussian model is an assumption.
- reported-results: parameter sensitivity studies only (no CT results).
- stated-limitations: Gaussian noise model; staircasing is a known effect of TV (not examined in detail in the part read).
- implementations-mentioned: ANSI C source code and demo on the IPOL page (licence of the code not inspected here).
- follow-up: Rudin, Osher, Fatemi 1992; Chambolle 2004 J. Math. Imaging Vis. 20:89; Chambolle & Pock 2011
