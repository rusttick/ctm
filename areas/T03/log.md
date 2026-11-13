2026-11-12 | t03-agent | - | track pass start (stages E, F; absorbs P0-15) | - | session start
2026-11-12 | t03-agent | api.openalex.org, api.crossref.org | robots.txt read each alone (openalex allow all; crossref none/no route) | - | ok
2026-11-12 | t03-agent | link.springer.com | robots.txt read alone (/content/ allowed) ; Wedekind 2022 pdf | 1 | included ring-artifact-correction-feature-sensitive_wedekind_2022
2026-11-12 | t03-agent | api.openalex.org | daily budget exhausted (429) after 3 queries | - | blocked:429; fallback Crossref + WebSearch
2026-11-12 | t03-agent | arxiv.org | robots.txt read alone: /pdf allowed, crawl-delay 15 s | - | ok
2026-11-12 | t03-agent | arxiv.org | 2001.11801v3 (15 s delay) | 1 | included noise2inverse-denoising-tomography_hendriksen_2020
2026-11-12 | t03-agent | lirias.kuleuven.be | robots.txt read alone: 404 (no rules) | - | ok
2026-11-12 | t03-agent | lirias.kuleuven.be | Van Gompel 2011 and Cao 2019 author manuscripts | 2 | included iterative-beam-hardening-correction-ct_vangompel_2011, multi-material-beam-hardening-segmentation_cao_2019
2026-11-12 | t03-agent | crossref | Brabant 2012 NDT&E Int. doi:10.1016/j.ndteint.2012.07.002 (BH correction needing no prior knowledge, in iterative recon); Ahmed 2018 review already in P0-08 (beam-hardening-correction-methods-review_ahmed_2018) | 2 | blocked:PW (ScienceDirect); dup (Ahmed)
2026-11-12 | t03-agent | osti.gov | robots.txt read alone: only named-crawler blocks and /search paths for *, /servlets not restricted | - | ok
2026-11-12 | t03-agent | osti.gov | purl 1782721 (PNNL-15870 Rev 2, PD) | 1 | included material-composition-compendium-radiation-transport_detwiler_2021 (P0-15)
2026-11-12 | t03-agent | arxiv.org | 1406.3157 (15 s delay) | 1 | included psf-modeling-image-restoration-cone-beam-ct_zhang_2014
2026-11-12 | t03-agent | iopscience / wiley | Chen & Ning 2004 PMB 49:1865 (3D PSF iterative edge-blurring), Lee 2020 Med Phys 3D MTF sphere (doi:10.1002/mp.14147), Ohkubo 2009 | 3 | blocked:BW/PW (metadata leads)
2026-11-12 | t03-agent | arxiv.org | 2309.14371, 1812.02365, 1604.01581 (16 s spacing) | 3 | downloaded
2026-11-12 | t03-agent | arxiv.org | Zhao 2018, Rahman 2023, Xie 2016 read | 3 | included multi-material-beam-hardening-correction-ct_zhao_2018, deep-learning-workflow-accelerated-industrial-xct_rahman_2023, scatter-correction-regularized-deconvolution-cbct_xie_2016
2026-11-12 | t03-agent | pmc.ncbi.nlm.nih.gov | robots.txt read alone: /articles/ allowed, crawl-delay 1 | - | ok
2026-11-12 | t03-agent | pmc.ncbi.nlm.nih.gov | PMC5998663 Zhang & Yu 2018 CNN MAR | 1 | excluded (use-restriction: IEEE AAM personal-use notice)
2026-11-12 | t03-agent | arxiv.org | 1708.00244 (15 s delay) | 1 | included nonlinear-decomposition-ct-metal-artifact-reduction_park_2017
2026-11-12 | t03-agent | ndt.net | Zemek 2022 doi:10.58286/26592 (prior images for MAR in industrial CT); Herl 2019 doi:10.58286/23645 (artefact reduction by multipositional data fusion); Ametova iCT2017 abstract (Tuy condition vs CAD) | 3 | blocked:BW (NDT.net, not retried); importance: only industrial-CT MAR/artefact leads
2026-11-12 | t03-agent | ieee/sciencedirect | Amirkhanov 2011 TVCG doi:10.1109/tvcg.2011.228 projection-based MAR industrial CT; Brabant 2012 | 2 | blocked:PW (metadata leads); Amirkhanov TU Wien repository not yet checked
2026-11-12 | t03-agent | www.cg.tuwien.ac.at | robots.txt read alone: only /archive,/bin,/tmp etc. disallowed | - | ok
2026-11-12 | t03-agent | www.cg.tuwien.ac.at | Amirkhanov 2011 author copy | 1 | included projection-based-metal-artifact-reduction-industrial-xct_amirkhanov_2011
2026-11-12 | t03-agent | www.euspen.eu | robots.txt read alone: only wc-logs and woocommerce transient paths disallowed | - | ok
2026-11-12 | t03-agent | euspen.eu | ICE26263 pdf | 1 | included non-uniform-spatial-resolution-xct-mtf_shan_2026
2026-11-12 | t03-agent | arxiv.org | 1711.09776 (15 s delay) | 1 | included mtf-estimation-sample-images_saiga_2017 (synchrotron data; method image-only, transfers)
2026-11-12 | t03-agent | pmc.ncbi.nlm.nih.gov | PMC5233553 article HTML | 1 | included noise-power-micro-ct-system_ghani_2017
2026-11-12 | t03-agent | pmc.ncbi.nlm.nih.gov | PMC3078160 Baek & Pelc 2011 Med Phys 38:2122 doi:10.1118/1.3556590 (local/global 3D NPS, FDK cone beam) | 1 | blocked:BW (reCAPTCHA challenge; PMC walls now active, stopped using PMC); importance: core 3D NPS derivation, other copy Wiley (PW)
2026-11-12 | t03-agent | backend.orbit.dtu.dk | Enhancing accuracy of CT measurements using data filtering (3D median filter before/after surface determination, En up to 22 %) | 1 | excluded (use-restriction: DTU Orbit TDM reservation); NDT.net WCNDT 2012 paper 'Influence of data filtering on dimensional measurements with CT' (calotte cube, filters shift surface) and ECNDT 2006 multiresolution CT denoising | 2 | blocked:BW
2026-11-12 | t03-agent | arxiv.org | 2212.04832 (15 s delay) | 1 | included noise2contrast-multi-contrast-denoising_wagner_2022
2026-11-12 | t03-agent | arxiv.org | 1706.05418 (15 s delay) | 1 | included mbir-cone-beam-focal-spot-detector-blur_tilley_2017
2026-11-12 | t03-agent | zenodo.org | robots.txt read alone: /search and /api disallowed (only /api/records/*/files allowed), crawl-delay 10 | - | Zenodo search/API not used (robots); records fetched by page only if found elsewhere
2026-11-12 | t03-agent | websearch | open dataset attenuation/density engineering alloys and polymers (P0-15) | 8 | only NIST SRD 126 tables (already P0-08 hubbell_2004) and PNNL compendium; XDen-1K excluded (out-of-scope); 3D-printed polymer attenuation paper PMC12916599 doi unknown | blocked:BW (PMC wall) metadata lead
2026-11-12 | t03-agent | arxiv.org | 2207.05879 (15 s delay) | 1 | included volume-deconvolution-measured-psf-ct-calcification_song_2022 (medical application, generic method)
2026-11-12 | t03-agent | www.nature.com | robots.txt read alone: /search, figures, tables etc. disallowed; /articles/*.pdf not disallowed | - | ok
2026-11-12 | t03-agent | nature.com | s41598-022-27114-w pdf | 1 | included closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023
2026-11-12 | t03-agent | journals.plos.org | robots.txt read alone: crawl-delay 30, /search /user /article/metrics disallowed | - | ok
2026-11-12 | t03-agent | journals.plos.org | pone.0268410 printable pdf | 1 | included sparsity-ring-artifact-elimination-ct_selim_2022
2026-11-12 | t03-agent | arxiv.org | 2403.18565 (15 s delay) | 1 | included artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024
2026-11-12 | t03-agent | opus4.kobv.de | robots.txt read alone: 404 (no rules) | - | ok
2026-11-12 | t03-agent | opus4.kobv.de | docId 53108 (CC BY) and 57912 (CC BY-NC-ND) DC.rights checked; files downloaded | 2 | downloaded
2026-11-12 | t03-agent | opus4.kobv.de | docId 53108 and 57912 | 2 | included cone-beam-artefacts-directt_magkos_2021, noise-blur-removal-xct-synthcond_tsamos_2023
2026-11-12 | t03-agent | opus4.kobv.de | other BAM records seen: 53466 (DIRECTT limited-angle), 56465 (iterative recon from under-sampled CT), 59379 (simulation-assisted missing wedge/ROI augmentation) | 3 | leads not read
2026-11-12 | t03-agent | opus4.kobv.de | search 'beam hardening', 'ring artefact', 'PSF deconvolution', 'SynthMAT' | ~25 | Schumacher 2018 PCD scatter/BH (doi:10.1088/1361-6501/aabef7; record has no file) lead only; Lange 2012 backlighting (docId 25835) same group as P0-08 detector-glare-correction-ct-projections_lange_2011 (cross-ref); 24554 MTF vs line pairs = P0-09 spatial-resolution-mtf-line-pairs-ct_staude_2011 (dup); BAM segmentation/GNN items belong to T07
2026-11-12 | t03-agent | lirias.kuleuven.be | Cao 2019 PhD thesis bitstream (screened: no restriction statements) | 1 | included beam-hardening-correction-algorithms-industrial-ct-thesis_cao_2019
2026-11-12 | t03-agent | ndt.net, researchgate | Pauwels, Cao et al. iCT 2019 CNN scatter/BH reduction (e-JNDT 24(3), ndt.net id 23724); Cao 2018 J. Microscopy comparative BHC; Cao 2018 MST spectrum influence (doi unknown); Krumm, Kasperl, Franz 2008 NDT&E Int. 41:242 doi:10.1016/j.ndteint.2007.12.001 | 4 | blocked:BW/PW (metadata leads)
2026-11-12 | t03-agent | visielab.uantwerpen.be | robots.txt request returned a web.archive.org playback page (host redirects to an archive mirror, no robots.txt readable) | - | not used; Van de Casteele et al. 2004 'A model-based correction method for beam hardening artefacts in X-ray microtomography' J X-Ray Sci Technol 12:43 = metadata lead (bimodal energy model; cited by Rahman 2023)
2026-11-12 | t03-agent | websearch | ORNL CAD-model deep-learning reconstruction papers (npj Comput. Mater. 2023; ASME IMECE 2020) | 2 | excluded (grey; identifier in excluded.md); not read
2026-11-12 | t03-agent | - | multi-material-beam-hardening-correction-ct_zhao_2018 reference list screened: contains citations flagged for orchestrator review under RESEARCH_GUIDELINES 4.2; entry text does not describe or name them; kept pending orchestrator decision | 1 | correction-note
2026-11-12 | t03-agent | websearch zh | 工业CT 射线硬化伪影 校正 图像域 反卷积 PSF | 9 | leads: sciengine.com review 杨富强等 'X射线工业CT成像过程复杂伪影抑制方法综述' (host sciengine.com reserves AI use via robots: not fetched); hplpb.com.cn 2016 (doi:10.11884/HPLPB201628.160047) checked next; researching.cn / cttacn.org.cn known walls
2026-11-12 | t03-agent | - | rule slip: one throwaway curl output written to /tmp (deleted); no content kept | - | correction
2026-11-12 | t03-agent | www.hplpb.com.cn | robots.txt 404 (no rules); article page + PDF preview | 1 | included beam-hardening-new-manifestation-correction_chen_2016 (zh)
2026-11-12 | t03-agent | opg.optica.org | robots.txt read alone: /viewmedia.cfm, /getimage*, /user/ disallowed for * (PDF path viewmedia not used) | - | ok
2026-11-12 | t03-agent | opg.optica.org | Münch, Trtik, Marone, Stampanoni 2009 Opt. Express 17:8567 doi:10.1364/OE.17.008567 (wavelet-FFT stripe/ring removal; cited by Wedekind 2022, Selim 2022) | 1 | blocked:BW (Radware captcha); not retried; importance: most-cited sinogram ring removal method, other free copy not located
2026-11-12 | t03-agent | arxiv.org | 2403.08247 (15 s delay) | 1 | included dual-domain-regularization-ring-artifact-ct_zhu_2024; leads 2505.19513 (ring artefact correction), 2309.00494 (multi-stage DL for parallel-beam CT) not read
2026-11-12 | t03-agent | sciencedirect | DeepDeblur3D (Tomography of Materials and Structures, S2949673X26000070): 3D U-Net denoise+deblur micro-CT, trained on synthetic sharp/degraded pairs | 1 | blocked:BW (ScienceDirect); not in BAM OPUS; metadata lead
2026-11-12 | t03-agent | arxiv.org | 1907.07131 (15 s delay) | 1 | included super-resolution-micro-ct-deeprock-edsrgan_wang_2019 (geoscience; transfer note)
2026-11-12 | t03-agent | www.ipol.im | robots.txt read alone: User-agent * with no Disallow | - | ok
2026-11-12 | t03-agent | www.ipol.im | 2011 bcm_nlm article | 1 | excluded (ip-restricted; identifier in excluded.md); flagged for orchestrator
2026-11-12 | t03-agent | www.ipol.im | 2013/61 article pdf | 1 | included total-variation-denoising-chambolle-projection_duran_2013
2026-11-12 | t03-agent | websearch | scatter correction industrial CBCT deep learning | 9 | leads only: Shiroma et al. 3D VSHARP scatter correction for industrial CBCT (cited in arXiv 2103.11509 Iskender & Bresler, projection-domain, medical); beam-hole-array learned scatter correction (ResearchGate listing) | no-new includable (T08 projection-domain)
2026-11-13 | orchestrator | - | earlier lines that fetched from link.springer.com | - | correction: link.springer.com declares a TDM reservation in /.well-known/tdmrep.json (Springer Nature policy: consent required for all TDM purposes; seen 2026-11-12, date of the change unknown); the route was listed as working in RESEARCH_GUIDELINES § 5.1. User decision 2026-11-13: entries kept; route withdrawn.
