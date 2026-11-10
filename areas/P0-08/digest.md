# P0-08 — X-ray physics and material limits — digest

pass-state: snowball in-progress since 2026-11-09 (p0-08-snowball-agent)
progress: 22 new entries (adds Bhatia scatter thesis); 1 excluded. Remaining: HAL focal spot/detector, source stability, bound ~40.

## L3 area overview

Scope covered in the seed pass: public attenuation and interaction data, tube spectrum models, the physics of beam hardening and metal streaks,
multi-material transmission thresholds, penetration of thick steel with MeV sources, detector image-quality parameters and unsharpness,
focal spot measurement, and the radiography standards that set tube voltage against thickness, focal spot and unsharpness rules.
Correction algorithms were recorded only as concepts and leads for P1-04.

Topics and coverage (slugs in sources.md):
- Attenuation and interaction data, all public: XCOM (xcom-photon-cross-sections_berger_2010, PD), NIST μ/ρ and μen/ρ tables
  (xray-mass-attenuation-coefficients_hubbell_2004, PD), FFAST form factors (xray-form-factor-attenuation-ffast_chantler_2026),
  EPDL97 (epdl97-evaluated-photon-data-library_cullen_1997, PD), X-ray transition and edge energies (xray-transition-energies_deslattes_2005, PD).
- Tube spectrum models: TASMIP (tasmip-tungsten-spectra-30-140kv_boone_1997, PW), TASMIP for micro-focus (tasmip-microfocus-spectra_sisniega_2014, BW),
  TASMICS 20–640 kV (tasmics-tungsten-spectra-20-640kv_hernandez_2014, BW), SpekCalc (spekcalc-tungsten-spectra_poludniowski_2009, PW),
  SpekPy v2, MIT-licensed (spekpy-v2-toolkit-spectra_poludniowski_2021, BW).
- Beam hardening as nonlinearity of polychromatic data: theory of streak location and strength (beam-hardening-streaks-analysis_katsevich_2025,
  beam-hardening-microlocal-cone-beam_webber_2026), analytic cupping of a cylinder (beam-hardening-cylinder-analytical_nakano_2018, BW),
  accuracy needed for spectrum estimation from step wedges (beam-hardening-correction-accuracies_deshmukh_2025), and a review
  (beam-hardening-correction-methods-review_ahmed_2018). P0-09 holds a multi-material beam-hardening reference object (beam-hardening-multi-material-reference_reiter_2018).
- Metal and high-density effects: streak characterisation (metal-artifacts-characterization_park_2014); transmission threshold I/I0 ≈ 0.16 in metal–polymer assemblies
  (metal-polymer-assembly-xct-intensity_gallardo_2025).
- Penetration limits: tube voltage against penetrated thickness for metals is a figure in ISO 17636-2 (iso-17636-2-digital-radiography-welds_iso_2022, PW);
  MeV linac CT of steel up to about 280 mm chord (high-energy-ct-heavy-section-blocks_house_1996, PD).
- Detector physics and image quality: SRb, SNRN, efficiency, contrast sensitivity, compensation principles (digital-radiography-minimum-requirements_ewert_2014);
  two-component (short- and long-range) detector unsharpness and housing scatter (detector-unsharpness-two-component_zscherpel_2003, abstract only);
  ASTM E2597 DDA characterisation incl. lag and burn-in (astm-e2597-dda-characterization_astm_2022, PW); ISO 19232-5 duplex wire (PW).
- Focal spot and geometric unsharpness: ISO 32543-1/-2/-3 (2024–2026) replacing EN 12543-2/-4/-5 (iso-32543-focal-spot-series_iso_2026, PW), EN 12543-1/-3 (PW),
  ASTM E1165/E2903 (PW); NMI circular-edge method 0.1–200 µm (focal-spot-circular-edge-traceable_bircher_2022, BW);
  tomographic focal-spot reconstruction below 5 µm (focal-spot-structured-targets_ewert_2021, German); off-focal radiation (off-focal-radiation-dimensional-ct_flay_2020, BW).
- System characterisation for simulation (geometry, detector, source): ctsimu2-realistic-simulation_reuter_2023.
- Dual- and multi-energy material discrimination (Zeff): multi-energy-radiography-theory_naydenov_2005.
- Reviews and theses recorded by citation only: xray-computed-tomography-primer_withers_2021 (PW), noise-influence-xct-uncertainty-review_rodriguezsanchez_2020 (BW),
  scatter-beam-hardening-ct-metrology_lifton_2015, introduction-computed-tomography_cantatore_2011, ct-measurement-deviations-spatial-resolution_trapp_2022 (all BW).

Gaps (not covered or only by title):
- Scatter physics in industrial CT: no readable source. Two theses were excluded as ip-restricted and the open ones are bot-walled (Lifton, Trapp, Flay).
  Scatter-to-primary ratios by material and thickness are therefore not documented yet.
- Photon starvation and noise statistics (Poisson and compound-Poisson statistics, electronic noise floor, minimum detectable transmission): only the I/I0 threshold
  (Gallardo, after Villarraga-Gómez et al. 2020, doi:10.1016/j.precisioneng.2020.03.005, PW) and a review read by title.
- Quantitative penetration tables by material (e.g. the ISO 17636-2 figure, ASTM E1441 / ISO 15708 guidance in P0-07) are PW; no free table of maximum thickness by material and kV was found.
- Photon-counting and energy-resolving detectors (CdTe, Timepix-type) in industrial CT; scintillator physics, afterglow and lag beyond the ASTM scope note.
- Phase-contrast edge enhancement in micro-focus lab CT and its effect on edges (not searched).
- High-energy (linac) CT physics beyond one example: pair production regime, larger focal spots, detector efficiency at MeV.
- Henke/CXRO low-energy data, xraylib (doi:10.1016/j.sab.2011.09.011, Elsevier) and Elam et al. data compilations: leads only.
- Heel effect, target wear and focal-spot drift over time: mentioned in SpekPy and Bircher abstracts only.

Open questions (recorded, not answered):
- How far do the radiographic tube-voltage-versus-thickness rules (ISO 17636-2) carry over to CT, where every projection angle has a different chord length?
- Is the I/I0 ≈ 0.16 transmission threshold material-independent? Gallardo et al. report that equal I/I0 gave more noise for steel than for aluminium.
- Which uncertainty can be attached to attenuation data in the 20–600 keV range? EPDL97 states about 1–2 % for photoionisation at 5 keV–10 MeV and
  FFAST states 2–3 % above 200 keV. Edge regions are less certain.

Saturation (§ 9.3): not saturated. Almost every query in this seed pass returned new relevant items, far above the 10 % threshold.
The main limit was access (bot walls at Wiley, Elsevier, IOP, IOS, Nature, eScholarship, Southampton, Nottingham, Heidelberg, DTU Orbit), not a lack of sources.

Access notes for later passes:
- Works without a wall: NIST PML pages, OSTI full text, arXiv, Springer open-access PDFs, BAM OPUS repository (opus4.kobv.de/opus4-bam), PTB EMPIR project pages,
  Slovak standards portal (API, price pages, previews), INIS API (metadata).
- OpenAlex anonymous search was rate-limited (HTTP 429) twice during the pass; Crossref worked as a fallback.
- Scatter-correction theses often state their own methods are restricted; screen each before reading in full (§ 4.2).
- LLNL "UCRL-JC" preprints on OSTI may carry a "not to be cited without permission" notice (excluded under § 4.4).

Terminology (original-language terms included):
- μ/ρ mass attenuation coefficient; μen/ρ mass energy-absorption coefficient; Bragg additivity (mixture rule); absorption edge (K, L1–L3);
  coherent (Rayleigh) vs incoherent (Compton) scattering; photoeffect; pair and triplet production; photonuclear absorption (giant dipole resonance, 5–40 MeV).
- Atomic form factor f1, f2; anomalous dispersion f′, f″; XAFS (near-edge structure, not in the tables).
- Bremsstrahlung; characteristic lines (Kα, Kβ, Lα); inherent filtration; heel effect; HVL; effective energy; kV ripple.
- Beam hardening (Strahlaufhärtung; Malay: pengerasan alang); cupping; streaks; water precorrection / linearisation; Alvarez–Macovski basis decomposition; effective atomic number Zeff.
- Metal streaks; photon starvation; transmission ratio I/I0.
- Focal spot (Brennfleck); macro/mini/micro/nano focus; pinhole camera (Lochkamera); edge method (Kantenmethode); Siemens star (Siemensstern); line-group target (Strichgruppen-Prüfkörper); off-focal (extra-focal, secondary) radiation.
- Geometric unsharpness Ug; total unsharpness U_T = 2·SRb; basic spatial resolution SRb (iSRb); SNRN; EPS; CNR; contrast sensitivity; DDA; CR (imaging plate); lag (afterglow); burn-in (ghosting); MTF; ERF; detector glare (long-range blur).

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
