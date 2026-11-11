# P0-08 — X-ray physics and material limits — digest

pass-state: language-sweep complete 2026-11-11
progress: language sweep added 18 entries (84 in sources.md; 2 abstract-only), 6 new exclusion lines covering 7 items (5 lines use-restriction, 1 commercial-doc), 0 supplanted. Languages: fr 4, de 7, ru 3, zh 2, ja 1, ko 1; it, es, pl, pt, cs checked (no includable items).

## L3 area overview

Scope covered (seed + snowball): public attenuation and interaction data; tube spectrum models and spectrum estimation from transmission data and tube/filter metadata;
beam hardening, metal and multi-material effects; scatter (object, detector, cabinet) from 100 kV to 9 MeV; photon starvation and counting statistics; detector physics (glare, cross-talk, DQE, photon counting);
focal spot size, shape, drift, off-focal radiation and target ageing; penetration rules (kV versus thickness) and MeV CT; material discrimination limits.
Correction algorithms are recorded only as concepts and leads for P1-04.

Topics and coverage (slugs in sources.md; seed items listed in the seed digest lines below, snowball items added here):
- Attenuation and interaction data, all public: xcom-photon-cross-sections_berger_2010 (PD), xray-mass-attenuation-coefficients_hubbell_2004 (PD), xray-form-factor-attenuation-ffast_chantler_2026,
  epdl97-evaluated-photon-data-library_cullen_1997 (PD), xray-transition-energies_deslattes_2005 (PD).
- Spectrum models: TASMIP, micro-focus TASMIP, TASMICS, SpekCalc, SpekPy v2 (seed, mostly blocked); readable additions: spekpy-web-spectrum-calculations_vorbau_2024 (open web/API, primary beam only, HVL within 1.1–3.5 % of BIPM qualities),
  spektr3-tasmics-toolkit_punnoose_2016 (TASMICS default, tuning to a specific tube from measured output).
- Spectrum estimation from data (scope addition "spectrum from tube and filter metadata"): xray-spectrum-qde-bezier-estimation_lifton_2021 (W(E) = spectrum × QDE, 8 parameters, ≤5 % prediction error on a held-out material),
  spectrum-estimation-indirect-transmission_zhao_2015 (mixture of model spectra, <0.5 keV mean-energy error), xcal-model-based-spectral-calibration_li_2025 (separable source–filter–scintillator model, known kV/filter settings,
  open Python code), beam-hardening-correction-accuracies_deshmukh_2025 (seed).
- Beam hardening, metal and multi-material effects: seed theory papers plus metal-artifacts-attenuation-phase-microct_glinz_2022 (Ti in PA12; 0.5 mm Cu filter trades streaks for CNR),
  metal-artifacts-transparency-adc-depth_osipov_2023 (abstract: starvation and ADC depth), metal-polymer-material-density-xct_gallardo_2024 and metal-polymer-assembly-xct-intensity_gallardo_2025 (metal amount/density vs polymer feature errors; I/I0 ≈ 0.16),
  riveted-joints-xct-challenges_schromm_2024 (steel rivets in Al; spot-size–power coupling P ≈ 1 W/µm; penumbra condition F < P/(M−1)).
- Scatter: anti-scatter-grid-industrial-xct_lifton_2025 (450 kV, CoCr and IN718; grid + glare model; CNR +14.5 % / +61.5 %), xray-scatter-defect-detection-pod_andriiashen_2024 (Monte Carlo SPR maps for PMMA/Al/Fe, 90–450 kV),
  scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016 (object vs detector scatter; Compton-regime kernels scale with electron density; detector PSF depends on spectrum), scatter-correction-high-energy-tomography_tisseur_2018 (9 MeV),
  mev-cbct-contrast-cupping-hardware_vondeschwanden_2021 (6 MeV; SPR grows with transmission length; detector-side filters), mev-cbct-image-degradation_stritt_2017 (citation only).
- Photon starvation and noise statistics: transmission-densitometry-xray-gamma_lassahn_1979 (Poisson error; optimum μx = 2, transmission ≈ 13.5 %; dead time, pile-up), physical-effects-dimensional-deviations-simulation_yosifov_2026
  (Poisson–Gaussian noise model σ² = σ_G² + I/K; per-effect dimensional deviations: gain correction 18 µm, focal-spot blur 16 µm, MTF 10 µm, noise 8 µm on an Al hole plate), metal-artifacts-transparency-adc-depth_osipov_2023.
- Detector physics: flat-panel-crosstalk-spatial-resolution_karimi_2022 (cross-talk dominated MTF at 450 kV; spot 0.4→1 mm changed MTF only ~5 %), cmos-ndt-detector-dqe-mtf-nnps_linardatos_2021 (STP/MTF/NNPS/DQE chain per IEC 62220-1-1),
  photon-counting-ct-element-discrimination-cdte_shibuya_2025 (CdTe thresholds separate Fe/Cu at 250 kV), glare in anti-scatter-grid-industrial-xct_lifton_2025, seed BAM/ASTM/ISO items.
- Focal spot, drift, off-focal radiation, target ageing (scope addition "source stability"): penumbra-focal-spot-mixture-model_kueh_2016 (Gaussian spot + diffuse soft off-focal component, suppressed by thin Cu),
  focal-spot-shape-tungsten-sphere_leblanc_2026 (2D spot shape from one sphere image), thermal-drift-geometric-errors-ct_deoliveira_2014 (abstract), xray-tube-factors-dimensional-ct_flay_2016 (citation only),
  anode-surface-morphology-xray-output_siller_2021 (target roughening from thermal cycling cuts output, hardens beam), seed standards and Bircher/Ewert papers.
  Cross-area: metrological-traceability-performance-xct_dewulf_2022 (P0-09) covers focal-spot drift after warm-up, heel effect and photon starvation ("extinction artefacts").
- Penetration limits (gap "free kV-versus-thickness tables"): digital-industrial-radiology-training-guidelines_iaea_2015 (free copy of the ISO 17636 kV-vs-thickness chart for Cu/Ni, steel, Ti, Al, 1–1000 mm, up to 1000 kV);
  ct-voltage-selection-material-density_ostrowska_2024 (minimum kV vs density at fixed thickness); cross-area: Dewulf 2022 (P0-09) Table 1 gives CT maximum penetrable thickness per kV for steel/ceramic, aluminium and plastic
  (e.g. steel <8 mm at 150 kV, <40 mm at 225 kV, <70 mm at 450 kV; aluminium <50/<150/<250 mm), attributed there to Christoph & Neumann 2011; Al/steel conditions in Gallardo 2024/2025; MeV examples in von Deschwanden 2021 and House 1996.
- Material discrimination limits: multi-energy-radiography-theory_naydenov_2005 (seed), mev-dual-energy-material-discrimination-crlb_gilbert_2025 (CRLB; Compton dominance 0.5–4 MeV limits Z discrimination), photon-counting entry above.

Gaps (after snowball):
- Measured scatter-to-primary ratios by material, thickness and kV for industrial cone-beam CT remain scattered across single cases (Andriiashen simulations, von Deschwanden MeV); no tabulated SPR set found.
  Key scatter sources blocked: Lifton 2015 thesis and Lifton & Carmignato 2017 (MST), Stritt 2017 thesis.
- Detector noise models for industrial flat panels (electronic noise floor, lag/afterglow, burn-in at high kV) are covered only through medical-physics leads (Wiley BW) and the ASTM E2597 designation.
- Free CT-specific kV-vs-thickness data beyond the Dewulf 2022 table and the radiographic chart; how the radiographic limits carry over to CT (varying chord length per angle) remains open.
- Heel effect quantification for industrial reflection targets; target wear for transmission targets (only noted in Schromm 2024 and Dewulf 2022).
- High-energy detector efficiency (QAE) data beyond von Deschwanden 2021 simulations; photon-counting detector limits at high flux (pile-up, charge sharing) not covered in readable industrial sources.
- Language sweep done 2026-11-11 (see below).

Language sweep (2026-11-11) — what it added to the coverage above:
- High-energy (MeV) CT: blur budget of a linac CT chain, focal spot of linacs and its measurement, scintillator choice, panel veiling at 200 mm steel
  [high-energy-high-resolution-imaging-system_maulin_2022, linac-focal-spot-slit-scan-high-energy-ct_song_2023, cdwo4-scintillator-thickness-high-energy-detector_lim_2020 (abstract)].
- Scatter and detector-internal signal: object vs detector scatter by energy, detector PSF, air scatter, detector efficiency [xray-ct-acquisition-chain-artefact-correction_wils_2011, monte-carlo-xray-interactions-sample-detector-ct_chyba_2009];
  detector back-illumination/glare violating Beer–Lambert [detector-glare-correction-ct-projections_lange_2011]; detector backscatter in composite CT [xray-ct-optimisation-composite-defects_uhry_2016].
- Focal spot: NanoXSpot draft standards, methods and round robin [focal-spot-standard-drafts-nanoxspot_ewert_2022, focal-spot-round-robin-nanoxspot_schumacher_2022, focal-spot-characterisation-micro-nano-en12543_costin_2022];
  spot vs power and line-gauge pitfalls [tube-current-voltage-ct-comparison_illerhaus_2014]; electron diffusion in transmission targets [electron-beam-transmission-target-microfocus_niu_2019].
- Noise: projection-noise model and its effect on 52 dimensional measurands in Ti and Al [image-noise-dimensional-ct-simulation_reuter_2021].
- Penetration / parameter choice: pre-filter + kV examples for IN718, steel, Ti, Al [prefilter-tube-voltage-optimisation-simulation_mueller_2021]; pseudo-monochromatic dual energy by Cu pre-filters and ADC depth in the signal model [ct-fuel-element-inspection-autoabstract_trinh_2019];
  low-contrast carbon/epoxy limits vs kV [xray-ct-optimisation-composite-defects_uhry_2016]; casting review (abstract) [xray-ct-castings-resolution-contrast-review_toda_2021].
- Photon-counting detectors: charge sharing by diffusion, tube-endpoint energy calibration, Si/GaAs/CdTe layer thicknesses [multienergy-ct-medipix-detectors-thesis_kozhevnikov_2019].
- System characterisation and error-source classes for a 150 kV micro-CT [micro-ct-parameters-characteristics-autoabstract_batranin_2016].

Gaps after the language sweep:
- The most direct free source on maximum transmissible thickness by material (Wenzl 2008, Leoben) is excluded (repository TDM/AI reservation) → human-read; Russian Defektoskopiya papers of the Osipov group stay unread (robots-disallowed PDF path).
- Chinese industrial-CT scatter review (Zhang et al. 2009, CT Theory and Applications) and Atomic Energy Sci. Technol. focal-spot items blocked (bot walls).
- Still no tabulated SPR data set by material/thickness/kV; detector lag/afterglow and burn-in at high kV still uncovered in any language; heel effect for industrial targets still thin.

Open questions (recorded, not answered):
- How far do radiographic tube-voltage-versus-thickness rules carry over to CT, where each projection angle has a different chord length?
- Is the I/I0 ≈ 0.16 threshold material-independent? Gallardo et al. report more noise for steel than aluminium at equal I/I0; the classical counting-statistics optimum is μx = 2 (≈ 13.5 %) for a single path (Lassahn 1979).
- How large is detector scatter/glare relative to object scatter at 200–450 kV for typical panels? Bhatia 2016 and Lifton 2025 both find it non-negligible; Karimi 2022 finds cross-talk dominating the MTF.
- Which uncertainty can be attached to attenuation data in the 20–600 keV range (EPDL97 ~1–2 %, FFAST 2–3 % above 200 keV)?

Saturation (§ 9.3), language sweep 2026-11-11: not saturated; across the last ten distinct queries about 5 yielded a new included source (~40–50 %), but most yields were single items and several productive routes are walled (Defektoskopiya, CTTA, yznkxjs, Zaguan, FAU, Leoben). Earlier (snowball): not saturated. In the snowball pass most queries still returned at least one new relevant item; across the last ten distinct queries or snowball steps about 4 gave new included sources (~30–40 %).
Diminishing returns are visible for: arXiv (mostly medical/ML), OSTI full-text searches (mostly applications), and forward citations of metrology papers (mostly applications).

Access notes for later passes:
- Work without a wall: NCBI efetch for PMC copies (Sensors, Materials, JACMP, Med Phys author manuscripts, J X-Ray Sci Technol), HAL theses and papers, OSTI full text, UNT Digital Library DOE reports,
  imec and Empa (DORA) repository copies, Zaragoza Zaguan, ORBi (Liège), Springer and Nature open-access PDFs, IAEA publication PDFs.
- Walls: MDPI PDFs and preprints.org (403), SAGE (403), IEEE (418), ETH Research Collection (429), Empa DORA for some items (403), Southampton eprints (401), scientific.net (403), EPJ conferences PDF (403),
  Ghent biblio files behind a university sign-in (RW), everyspec (BW per § 5).
- Screen theses and reports for IP-restriction statements before including (§ 4.2; two HAL theses excluded this pass).

Proposed new areas (from this pass): none beyond P0-15 (material composition and density data) and P0-16 (phase-contrast edge effects) already proposed.
Leads for them: P0-16 — Glinz 2022 (propagation-based edge enhancement in attenuation micro-CT; Talbot–Lau), Chabior et al. beam hardening in grating interferometry; P0-15 — density values used in Gallardo 2024 and Ostrowska 2024 (pycnometry).

Terminology (original-language terms included):
- μ/ρ mass attenuation coefficient; μen/ρ mass energy-absorption coefficient; Bragg additivity (mixture rule); absorption edge (K, L1–L3); coherent (Rayleigh) vs incoherent (Compton) scattering; photoeffect;
  pair and triplet production; annihilation (511 keV) photons; photonuclear absorption (giant dipole resonance, 5–40 MeV); electron density scaling in the Compton regime.
- Atomic form factor f1, f2; anomalous dispersion f′, f″; XAFS (near-edge structure, not in the tables).
- Bremsstrahlung; characteristic lines (Kα, Kβ, Lα); inherent filtration; heel effect; HVL; effective energy; kV ripple; effective spectrum W(E) = S(E)·η(E); quantum detection/absorption efficiency (QDE, QAE);
  take-off angle; transmission vs reflection target; target (anode) ageing, surface roughening.
- Beam hardening (Strahlaufhärtung; fr durcissement de faisceau; ru ужесточение спектра/пучка; zh 射线硬化/射束硬化; ja 線質硬化; es endurecimiento del haz; it indurimento del fascio; Malay: pengerasan alang); cupping; streaks; streak index; water precorrection / linearisation; Alvarez–Macovski basis decomposition; effective atomic number Zeff.
- Metal streaks; photon starvation; extinction artefacts; radioscopic transparency (Russian-origin term in Osipov 2023); transmission ratio I/I0; optimum transmission (μx = 2); ADC bit depth / dynamic range.
- Scatter-to-primary ratio (SPR); object, detector and cabinet (environmental) scatter; air gap; anti-scatter grid (focused, 1D/2D, grid ratio, septa); scatter kernel superposition (SKS); beam stop / beam-hole arrays;
  build-up layer; detector-side filtration; diffusé (French: rayonnement diffusé, rayonnement secondaire, rétrodiffusion); de Streustrahlung, Luftstreuung, detektorinhärente Streuung, Hinterleuchten (glare) vs Nachleuchten (afterglow); ru рассеянное излучение; zh 散射/散射校正; ja 散乱線; ko 산란 보정.
- Focal spot (Brennfleck; fr tache focale; ru фокусное пятно; zh 焦点尺寸/焦斑; ja 焦点寸法; ko 초점 크기); linac sandwich/laminated-sheet method (zh 三明治法/叠片法, IEC 62976, GB/T 20129); slit translation scan (zh 狭缝平移扫描法); Lochkantenmethode, Brennfleckrekonstruktion, Strichgruppen-/Liniengruppen-Testkörper; focal-spot classes FS 24–34; macro/mini/micro/nano focus; pinhole camera (Lochkamera); edge method (Kantenmethode); Siemens star (Siemensstern); line-group target (Strichgruppen-Prüfkörper);
  off-focal (extra-focal, secondary) radiation; penumbra; focal-spot drift; image drift; warm-up.
- Detectors in other languages: fr détecteur à reprise d'image (lens-coupled detector), fond de diffusion interne/voile; ru разрядность АЦП, диапазон линейности детектора, разделение заряда (charge sharing), счёт фотонов; ko 섬광체 두께 (scintillator thickness).
- Penetration and parameters: de Durchstrahlung, durchstrahlbare Wandstärke, Aufnahmegrenzen, Vorfilter, Röhrenspannung; ru массовая толщина, псевдомонохроматическое излучение, метод дуальных энергий, эффективный атомный номер; ja 空間分解能, コントラスト.
- Geometric unsharpness Ug; total unsharpness U_T = 2·SRb; basic spatial resolution SRb (iSRb); SNRN; EPS; CNR; contrast sensitivity; DDA; CR (imaging plate); lag (afterglow); burn-in (ghosting); MTF; ERF; NNPS; DQE;
  detector glare (veiling glare, long-range blur); cross-talk; Poisson–Gaussian noise; compound Poisson; Swank factor; dead time; pile-up; photon-counting thresholds; charge sharing; Cramér–Rao lower bound.

## L2 topic digests

### Attenuation and interaction data
- Element and compound μ/ρ, 1 keV–100 GeV, any composition: xcom-photon-cross-sections_berger_2010.
- Tabulated μ/ρ and μen/ρ, Z ≤ 92, 48 materials, with I-values and densities: xray-mass-attenuation-coefficients_hubbell_2004.
- Form factors and photoabsorption with stated uncertainty bands: xray-form-factor-attenuation-ffast_chantler_2026.
- Transport-code library with per-band uncertainty and usage limits: epdl97-evaluated-photon-data-library_cullen_1997.
- Line and edge energies: xray-transition-energies_deslattes_2005.
- Shared limitations stated across these sources: isolated-atom model (no solid-state or near-edge structure) and no photonuclear term.
  Accuracy is lowest near edges and below about 1 keV.
- Leads: Henke et al. 1993 ADNDT 54:181; xraylib (Schoonjans et al. 2011); Hubbell 1982 and 2006 reviews; Seltzer 1993.

### Spectrum models
- Empirical interpolation: TASMIP [tasmip-tungsten-spectra-30-140kv_boone_1997], micro-focus TASMIP [tasmip-microfocus-spectra_sisniega_2014].
- Monte Carlo basis spectra: TASMICS 20–640 kV [tasmics-tungsten-spectra-20-640kv_hernandez_2014].
- Deterministic and semi-analytical models: SpekCalc [spekcalc-tungsten-spectra_poludniowski_2009] and SpekPy v2 [spekpy-v2-toolkit-spectra_poludniowski_2021].
- Spectrum estimation from transmission data, with accuracy requirements: beam-hardening-correction-accuracies_deshmukh_2025.
- Leads: Birch & Marshall 1979; Fewell et al. 1981 handbook; Omar, Andreo & Poludniowski 2020 (bremsstrahlung angular model); spektr 3.0; SpekPy validation (Bujila 2020).

### Beam hardening, metal and multi-material effects
- Data model and artefact theory: beam-hardening-streaks-analysis_katsevich_2025 (2D), beam-hardening-microlocal-cone-beam_webber_2026 (cone beam),
  metal-artifacts-characterization_park_2014 (metal streaks), beam-hardening-cylinder-analytical_nakano_2018 (cupping).
- Review of correction families (concepts only, for P1-04): beam-hardening-correction-methods-review_ahmed_2018.
- Multi-material transmission threshold: metal-polymer-assembly-xct-intensity_gallardo_2025; reference object in P0-09 (beam-hardening-multi-material-reference_reiter_2018).
- Material discrimination by Zeff: multi-energy-radiography-theory_naydenov_2005.

### Penetration limits
- Radiographic rule (tube voltage against penetrated thickness, by material): iso-17636-2-digital-radiography-welds_iso_2022, iso-17636-1-film-radiography-welds_iso_2022,
  iso-5579-radiography-basic-rules_iso_2013 (all PW).
- Transmission-based criterion: metal-polymer-assembly-xct-intensity_gallardo_2025 (I/I0 ≈ 0.16).
- MeV CT of thick steel: high-energy-ct-heavy-section-blocks_house_1996.
- Physics regimes by energy (photoeffect/Compton below a few hundred keV; Compton/pair at MeV): multi-energy-radiography-theory_naydenov_2005, xray-mass-attenuation-coefficients_hubbell_2004.

### Detectors, focal spot and unsharpness
- Detector parameters: digital-radiography-minimum-requirements_ewert_2014, astm-e2597-dda-characterization_astm_2022, iso-19232-5-duplex-wire-unsharpness_iso_2018,
  detector-unsharpness-two-component_zscherpel_2003.
- Focal spot measurement: iso-32543-focal-spot-series_iso_2026, en-12543-focal-spot-scanning-slit_cen_1999, astm-e1165-e2903-focal-spot_astm_2020,
  focal-spot-circular-edge-traceable_bircher_2022, focal-spot-structured-targets_ewert_2021.
- Off-focal radiation: off-focal-radiation-dimensional-ct_flay_2020 (title only).
- Characterising a real system for simulation: ctsimu2-realistic-simulation_reuter_2023.

### Noise and scatter
- Recorded by citation only: noise-influence-xct-uncertainty-review_rodriguezsanchez_2020, scatter-beam-hardening-ct-metrology_lifton_2015,
  ct-measurement-deviations-spatial-resolution_trapp_2022.
- Scatter attributed as the noise source for steel versus aluminium at equal transmission: metal-polymer-assembly-xct-intensity_gallardo_2025.
- Detector-housing scatter: detector-unsharpness-two-component_zscherpel_2003.

### Snowball additions (2026-11-10)
- Scatter physics and measurement: anti-scatter-grid-industrial-xct_lifton_2025, xray-scatter-defect-detection-pod_andriiashen_2024, scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016,
  scatter-correction-high-energy-tomography_tisseur_2018, mev-cbct-contrast-cupping-hardware_vondeschwanden_2021, mev-cbct-image-degradation_stritt_2017 (citation only).
- Noise and starvation: transmission-densitometry-xray-gamma_lassahn_1979, physical-effects-dimensional-deviations-simulation_yosifov_2026, metal-artifacts-transparency-adc-depth_osipov_2023 (abstract).
- Spectrum from metadata or data: spekpy-web-spectrum-calculations_vorbau_2024, spektr3-tasmics-toolkit_punnoose_2016, xray-spectrum-qde-bezier-estimation_lifton_2021, spectrum-estimation-indirect-transmission_zhao_2015,
  xcal-model-based-spectral-calibration_li_2025.
- Metal / multi-material: metal-artifacts-attenuation-phase-microct_glinz_2022, metal-polymer-material-density-xct_gallardo_2024, riveted-joints-xct-challenges_schromm_2024.
- Detectors: flat-panel-crosstalk-spatial-resolution_karimi_2022, cmos-ndt-detector-dqe-mtf-nnps_linardatos_2021, photon-counting-ct-element-discrimination-cdte_shibuya_2025.
- Source: penumbra-focal-spot-mixture-model_kueh_2016, focal-spot-shape-tungsten-sphere_leblanc_2026, thermal-drift-geometric-errors-ct_deoliveira_2014 (abstract), xray-tube-factors-dimensional-ct_flay_2016 (citation only),
  anode-surface-morphology-xray-output_siller_2021.
- Penetration and discrimination limits: digital-industrial-radiology-training-guidelines_iaea_2015, ct-voltage-selection-material-density_ostrowska_2024, mev-dual-energy-material-discrimination-crlb_gilbert_2025.
- Implementations named (P2 leads): SpekPy / SpekPy Web, spektr 3.0, xpecgen, XCal (github.com/cabouman/xcal), gVirtualXray / gVXR, Geant4, GATE, MCNP6, RTK, ASTRA, aRTist (named only), SimCT (named only).

### Language sweep additions (2026-11-11)
- High-energy CT chain and linac focal spot: high-energy-high-resolution-imaging-system_maulin_2022 (fr), linac-focal-spot-slit-scan-high-energy-ct_song_2023 (zh), cdwo4-scintillator-thickness-high-energy-detector_lim_2020 (ko, abstract).
- Scatter, detector-internal signal and glare: xray-ct-acquisition-chain-artefact-correction_wils_2011 (fr), monte-carlo-xray-interactions-sample-detector-ct_chyba_2009 (de), detector-glare-correction-ct-projections_lange_2011 (de), xray-ct-optimisation-composite-defects_uhry_2016 (fr).
- Focal spot standards and measurement: focal-spot-standard-drafts-nanoxspot_ewert_2022 (de), focal-spot-round-robin-nanoxspot_schumacher_2022 (de), focal-spot-characterisation-micro-nano-en12543_costin_2022 (fr), tube-current-voltage-ct-comparison_illerhaus_2014 (de), electron-beam-transmission-target-microfocus_niu_2019 (zh).
- Noise: image-noise-dimensional-ct-simulation_reuter_2021 (de).
- Penetration, filtration, dual energy: prefilter-tube-voltage-optimisation-simulation_mueller_2021 (de), ct-fuel-element-inspection-autoabstract_trinh_2019 (ru), xray-ct-castings-resolution-contrast-review_toda_2021 (ja, abstract).
- Photon counting: multienergy-ct-medipix-detectors-thesis_kozhevnikov_2019 (ru).
- System characterisation: micro-ct-parameters-characteristics-autoabstract_batranin_2016 (ru).
- Implementations named (P2 leads): NxS Tool (NanoXSpot evaluation software, CEA; "open public version" stated), VXI (INSA Lyon), Geant4, MCNP6, DETECT2000, aRTist (named only).
