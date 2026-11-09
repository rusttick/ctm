# P0-08 — provenance log

2026-11-08 | p0-08-seed-agent | - | pass: seed start | - | -
2026-11-08 | p0-08-seed-agent | curl | https://physics.nist.gov/PhysRefData/Xcom/Text/{intro,chap2,chap3,chap4,ref}.html | 5 pages | included xcom-photon-cross-sections_berger_2010 (PD)
2026-11-08 | p0-08-seed-agent | curl | https://physics.nist.gov/PhysRefData/XrayMassCoef/{chap2,chap3,chap4,tab1}.html | 4 pages | included xray-mass-attenuation-coefficients_hubbell_2004 (PD)
2026-11-08 | p0-08-seed-agent | curl | https://www.nist.gov/pml/x-ray-form-factor-attenuation-and-scattering-tables (+3 sub-pages) | 4 pages | included xray-form-factor-attenuation-ffast_chantler_2026 (FR)
2026-11-08 | p0-08-seed-agent | OSTI API | q="EPDL97 evaluated photon data library" | 10 | leads (MC code manuals not used; LTT doi:10.1016/j.ndteint.2021.102595 lead for P1/P2)
2026-11-08 | p0-08-seed-agent | OSTI API | title=EPDL97 | 1 | included epdl97-evaluated-photon-data-library_cullen_1997 (PD)
2026-11-08 | p0-08-seed-agent | OSTI API | title=EPICS2017 | 0 | no-new
2026-11-08 | p0-08-seed-agent | OpenAlex | "SpekPy x-ray spectrum model" | 10 | leads: doi:10.1002/mp.14945, 10.1016/j.ejmp.2020.04.026, 10.1002/acm2.14301
2026-11-08 | p0-08-seed-agent | OpenAlex | "SpekCalc program calculate photon spectra tungsten anode" | 8 | leads: doi:10.1088/0031-9155/54/19/n01, 10.1118/1.4866216, 10.1088/1361-6560/abfbb2
2026-11-08 | p0-08-seed-agent | OpenAlex | "TASMIP tungsten anode spectral model interpolating polynomials" | 8 | leads: doi:10.1118/1.597953, 10.1118/1.4837220, 10.1118/1.4955438
2026-11-08 | p0-08-seed-agent | curl | https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/mp.14945 | - | blocked:BW (Wiley challenge page; affects all Wiley Med Phys PDFs)
2026-11-08 | p0-08-seed-agent | NCBI efetch | db=pmc id=3985923 | 1 | abstract only (XML full text withheld by publisher)
2026-11-08 | p0-08-seed-agent | curl | https://escholarship.org/content/qt3cb876g1/qt3cb876g1.pdf | - | blocked:BW (HTTP 202 challenge); included tasmics-tungsten-spectra-20-640kv_hernandez_2014 from abstract — only open spectrum model spanning 20–640 kV; free-to-read author copy exists → MANUAL_DOWNLOADS
2026-11-08 | p0-08-seed-agent | curl | http://hdl.handle.net/10016/19386 (e-Archivo UC3M) | - | blocked:403 (BW) for doi:10.1118/1.4837220
2026-11-08 | p0-08-seed-agent | OpenAlex | "Poludniowski calculation of x-ray spectra emerging from an x-ray tube" | 5 | leads: doi:10.1002/mp.14359 (Wiley BW), 10.1016/j.nima.2011.09.046
2026-11-08 | p0-08-seed-agent | curl | https://biblio.ugent.be/publication/1939129/file/1939142.pdf | 1 | excluded doi:10.1016/j.nima.2011.09.046 (grey: internal design of a named commercial tube head); files deleted
2026-11-08 | p0-08-seed-agent | OpenAlex | doi:10.1118/1.4837220 metadata | 1 | included tasmip-microfocus-spectra_sisniega_2014 (abstract only; blocked:BW) — microfocus spectrum model, author copy exists → MANUAL_DOWNLOADS
2026-11-08 | p0-08-seed-agent | OpenAlex | doi:10.1118/1.597953 metadata | 1 | included tasmip-tungsten-spectra-30-140kv_boone_1997; blocked:PW — baseline empirical spectrum model, cited by most spectrum papers; free alternatives exist (TASMICS, SpekPy)
2026-11-08 | p0-08-seed-agent | OpenAlex | doi:10.1002/mp.14945 metadata | 1 | included spekpy-v2-toolkit-spectra_poludniowski_2021 (abstract only; blocked:BW at Wiley; CC-BY-NC-ND) — open spectrum toolkit paper, 500 citations
2026-11-08 | p0-08-seed-agent | OpenAlex | doi:10.1088/0031-9155/54/19/N01 metadata | 1 | included spekcalc-tungsten-spectra_poludniowski_2009; blocked:PW — widely cited (777) spectrum program note; 40–300 kVp
2026-11-08 | p0-08-seed-agent | OpenAlex | "industrial computed tomography dimensional metrology influence factors review" | 12 | leads: Lifton 2015 thesis, doi:10.1038/s43586-021-00015-4, 10.1088/0957-0233/27/7/072001, Zanini 2017 thesis (Padua)
2026-11-08 | p0-08-seed-agent | curl | https://eprints.soton.ac.uk/378342/1/Thesis%2520Joseph%2520Lifton%2520Final.pdf | - | blocked:BW (401 bot-check page)
2026-11-08 | p0-08-seed-agent | curl | https://www.nature.com/articles/s43586-021-00015-4(.pdf) | - | blocked:PW (OpenAlex lists hybrid cc-by, page serves a purchase preview); doi:10.1038/s43586-021-00015-4 Withers et al. 2021 X-ray CT primer — 1220 citations, broad review of lab and synchrotron CT incl. artefacts; free alternatives partial; files deleted
2026-11-08 | p0-08-seed-agent | arXiv API | abs:"beam hardening" | 40 | mostly correction/ML (P1-04 leads: 1812.02365, 2511.02259, 1811.04102, 2607.15812); included 3 below
2026-11-08 | p0-08-seed-agent | arXiv | 2505.03095 | 1 | included beam-hardening-streaks-analysis_katsevich_2025
2026-11-08 | p0-08-seed-agent | arXiv | 2608.19233 | 1 | included beam-hardening-microlocal-cone-beam_webber_2026
2026-11-08 | p0-08-seed-agent | arXiv | 2508.08515 | 1 | included beam-hardening-correction-accuracies_deshmukh_2025
2026-11-08 | p0-08-seed-agent | OpenAlex | "Lifton scatter beam hardening X-ray computed tomography dimensional metrology" | 10 | leads: 10.1016/j.precisioneng.2020.08.004, 10.3233/xst-18378, 10.1088/1361-6501/abf058, 10.1016/j.cirp.2022.05.001
2026-11-08 | p0-08-seed-agent | curl | http://www.ukm.my/jsm/pdf_files/SM-PDF-47-8-2018/29%20O.M.H.%20Ahmed.pdf | 1 | included beam-hardening-correction-methods-review_ahmed_2018
2026-11-08 | p0-08-seed-agent | curl | nottingham-repository.worktribe.com file 4846192 | - | blocked:BW; included noise-influence-xct-uncertainty-review_rodriguezsanchez_2020 (citation only) — only review found on noise in XCT uncertainty; author copy free → MANUAL_DOWNLOADS
2026-11-08 | p0-08-seed-agent | curl | content.iospress.com xst18378 | - | blocked:BW; included beam-hardening-cylinder-analytical_nakano_2018 (abstract only, CC-BY)
2026-11-08 | p0-08-seed-agent | WebSearch | "dissertation scattered radiation industrial cone-beam computed tomography metal parts pdf" | 10 | leads: Miceli 2008 (Bologna), Trapp 2022 (Heidelberg), core.ac.uk 224819873, TUM 603149; excluded-class and vendor hits ignored (§ 4.2, § 4.3)
2026-11-08 | p0-08-seed-agent | curl | https://amsdottorato.unibo.it/id/eprint/848/1/Tesi_Miceli_Alice.pdf | 1 | excluded (ip-restricted); files deleted
2026-11-08 | p0-08-seed-agent | curl | archiv.ub.uni-heidelberg.de volltextserver 32035 (Trapp 2022 dissertation) | - | blocked:BW (Anubis bot check)
2026-11-08 | p0-08-seed-agent | Slovak portal API | name=17636-2, 17636-1, 5579, 12543, 12543-2, 32543, 19232-5, 16371-1 | 8 queries | included iso-17636-2-digital-radiography-welds_iso_2022, iso-17636-1-film-radiography-welds_iso_2022, iso-5579-radiography-basic-rules_iso_2013, iso-32543-focal-spot-series_iso_2026, en-12543-focal-spot-scanning-slit_cen_1999, iso-19232-5-duplex-wire-unsharpness_iso_2018
2026-11-08 | p0-08-seed-agent | Slovak portal | preview /norma/137977/nahlad | 1 | read (national foreword and change list of ISO 17636-2:2022)
2026-11-08 | p0-08-seed-agent | - | blocked:PW ISO 17636-2:2022 — primary source of tube-voltage-versus-penetrated-thickness limits (figure 20) for metals with digital detectors; no free alternative found
2026-11-08 | p0-08-seed-agent | - | blocked:PW ISO 32543-1/-2/-3 — current focal spot measurement standards (pinhole, edge, micro focus); no free alternative
2026-11-08 | p0-08-seed-agent | - | blocked:PW ISO 5579, ISO 17636-1, EN 12543-1/-3, ISO 19232-5 — radiographic basics, focal spot, unsharpness; lower importance (overlap with the above)
2026-11-08 | p0-08-seed-agent | arXiv API | abs:"photon starvation" | 16 | no-new (medical low-dose / ML; P1 leads only)
2026-11-08 | p0-08-seed-agent | OpenAlex | "scattered radiation industrial cone beam computed tomography" (OA filter) | - | 429 rate limit (anonymous search under load); retry later
2026-11-08 | p0-08-seed-agent | OpenAlex | "multi-material computed tomography dimensional measurement metal polymer effect" (OA filter) | 10 | included metal-polymer-assembly-xct-intensity_gallardo_2025; leads 10.1016/j.cirpj.2024.08.003, Zanini 2017 thesis, Vigorelli 2023 thesis
2026-11-08 | p0-08-seed-agent | curl | http://paduaresearch.cab.unipd.it/10219/1/zanini_filippo_tesi.pdf | - | no PDF (repository page returned HTML); not retried
2026-11-08 | p0-08-seed-agent | WebSearch | "Cantatore Müller Introduction to computed tomography DTU 2011 pdf orbit" | 10 | lead; core.ac.uk and Scribd copies not used
2026-11-08 | p0-08-seed-agent | curl | https://orbit.dtu.dk/files/51297792/Introduction_to_CT.pdf | - | blocked:BW (Cloudflare challenge on file; record page readable) — DTU course report covering CT physics and artefacts, cited in corpus (ahmed 2018); free → MANUAL_DOWNLOADS
2026-11-08 | p0-08-seed-agent | curl | https://www.nist.gov/pml/x-ray-transition-energies-database | 1 | included xray-transition-energies_deslattes_2005 (PD)
2026-11-08 | p0-08-seed-agent | OSTI API | title="high energy computed tomography" | 20 | 3 with full text; leads 891725 (HEDP targets), 9105, 296771
2026-11-08 | p0-08-seed-agent | OSTI | purl/9105 | 1 | excluded (use-restriction: LLNL preprint citation notice); files deleted
2026-11-08 | p0-08-seed-agent | OSTI | purl/296771 | 1 | included high-energy-ct-heavy-section-blocks_house_1996 (PD; OCR)
2026-11-08 | p0-08-seed-agent | WebSearch | "Ewert Zscherpel digital detector arrays basic spatial resolution normalized SNR contrast sensitivity BAM opus pdf" | 10 | leads: BAM opus 32308, 47348, 26697; ASTM E2597 iteh preview; vendor blog and Scribd ignored
2026-11-08 | p0-08-seed-agent | curl | https://opus4.kobv.de/opus4-bam/files/32308/460_Ewert.pdf | 1 | included digital-radiography-minimum-requirements_ewert_2014 (BAM repository copy works without bot wall)
2026-11-08 | p0-08-seed-agent | WebSearch | "site:opus4.kobv.de opus4-bam computed tomography focal spot unsharpness scattered radiation pdf" | 10 | leads: BAM opus 58920, 52669, INIS p2req-7tk13, FAU 211526281 (Orgeldinger 2019); excluded-class hits ignored (§ 4.2)
2026-11-08 | p0-08-seed-agent | curl | https://opus4.kobv.de/opus4-bam/files/58920/Reuter-CTSimU2-RealisticSimulation-iCT2023.pdf | 1 | included ctsimu2-realistic-simulation_reuter_2023 (CC-BY-4.0)
2026-11-08 | p0-08-seed-agent | curl | https://opus4.kobv.de/opus4-bam/files/52669/P15.pdf | 1 | included focal-spot-structured-targets_ewert_2021 (CC-BY-ND-4.0, German)
2026-11-08 | p0-08-seed-agent | curl | https://www.ptb.de/empir2019/nanoxspot/information-communication/publications/ | 2 | leads 10.1088/1361-6501/ac6225, DIR2019 Tu.2.A.1
2026-11-08 | p0-08-seed-agent | curl | https://iopscience.iop.org/article/10.1088/1361-6501/ac6225/pdf | - | blocked:BW (captcha); included focal-spot-circular-edge-traceable_bircher_2022 from abstract — NMI traceable focal spot method, CC-BY → MANUAL_DOWNLOADS
2026-11-08 | p0-08-seed-agent | curl | https://www.dir2019.com/portals/dir2019/bb/Tu.2.A.1.pdf | - | 404 dead link
2026-11-08 | p0-08-seed-agent | INIS API | records/p2req-7tk13 | 1 | included detector-unsharpness-two-component_zscherpel_2003 (abstract; no file in INIS)
2026-11-08 | p0-08-seed-agent | OpenAlex | "scattered radiation industrial cone beam computed tomography" (OA filter) | 12 | leads: TUM mediatum 1097730, ETH 10.3929/ethz-b-000219410, 10.1016/j.precisioneng.2020.08.014, 10.1016/j.nima.2021.165044; Miceli already excluded
2026-11-08 | p0-08-seed-agent | curl | http://mediatum.ub.tum.de/doc/1097730/document.pdf | 1 | excluded (ip-restricted); files deleted
2026-11-08 | p0-08-seed-agent | curl | nottingham-repository.worktribe.com file 5033225 | - | blocked:BW; included off-focal-radiation-dimensional-ct_flay_2020 (citation only) — only open-candidate paper on off-focal radiation in micro-focus CT metrology → MANUAL_DOWNLOADS
2026-11-08 | p0-08-seed-agent | curl | cdn.standards.iteh.ai ASTM-E2597-E2597M-22 sample | - | 404 BlobNotFound; iTeh catalogue page fetch returned only a banner
2026-11-08 | p0-08-seed-agent | WebSearch | "ASTM E2597 E2597M-22 Standard Practice for Manufacturing Characterization of Digital Detector Arrays scope ..." | 10 | included astm-e2597-dda-characterization_astm_2022; blocked:PW — primary DDA characterisation standard (lag, burn-in, iSRb, efficiency); cited by BAM papers in corpus
2026-11-08 | p0-08-seed-agent | WebSearch | "ASTM E1165-20 pinhole imaging focal spot scope; ASTM E2903-18 edge method focal spot microfocus scope" | 20 | included astm-e1165-e2903-focal-spot_astm_2020; blocked:PW — US focal spot standards, overlap with ISO 32543
2026-11-08 | p0-08-seed-agent | arXiv API | abs:"effective atomic number" AND abs:"dual-energy" | 8 | included multi-energy-radiography-theory_naydenov_2005; P1 leads 2204.00096, 2308.01290; medical items skipped
2026-11-08 | p0-08-seed-agent | arXiv API | abs:"energy-integrating" AND abs:noise AND abs:x-ray | 5 | no-new
2026-11-08 | p0-08-seed-agent | arXiv API | all:"characterization of metal artifacts"; abs:"metal artifacts" AND "beam hardening" AND photon | 1 + 4 | included metal-artifacts-characterization_park_2014; rest ML/medical (no-new)
2026-11-08 | p0-08-seed-agent | - | (earlier blocks) | 3 | included citation-only entries scatter-beam-hardening-ct-metrology_lifton_2015, introduction-computed-tomography_cantatore_2011, ct-measurement-deviations-spatial-resolution_trapp_2022 (all BW, free → MANUAL_DOWNLOADS)
2026-11-08 | p0-08-seed-agent | - | pass: seed complete (38 entries, 4 excluded, 0 supplanted); digest L2/L3 written | - | -
2026-11-08 | p0-08-seed-agent | - | correction to the two WebSearch lines of this pass that end "... hits ignored (§ 4.2 ...)": read as "search results of an excluded document class were not opened or used (§ 4.2)"; orchestrator may reword the originals if § 4.2 requires | - | correction
2026-11-08 | orchestrator | - | lines 34 and 54 | - | correction: orchestrator reworded the two WebSearch lines to name no excluded class (§ 4.2); meaning unchanged
