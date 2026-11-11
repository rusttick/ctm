# P0-08 — sources (L1)

## Attenuation and interaction data (public databases)

### xcom-photon-cross-sections_berger_2010
- cite: Berger, M.J.; Hubbell, J.H.; Seltzer, S.M.; Chang, J.; Coursey, J.S.; Sukumar, R.; Zucker, D.S.; Olsen, K. (2010). XCOM: Photon Cross Sections Database (version 1.5), NIST Standard Reference Database 8 (XGAM). NIST, Gaithersburg MD. doi:10.18434/T48G6X. Original program described in NBSIR 87-3597 (Berger & Hubbell 1987).
- lang: en
- type: web (reference database with documentation)
- tier: T1
- copyright: PD (US federal government work, NIST SRD)
- read-copy: https://physics.nist.gov/PhysRefData/Xcom/Text/intro.html, chap2.html, chap3.html, chap4.html, ref.html (local: library/xcom-photon-cross-sections_berger_2010.html and .txt)
- found: 2026-11-08 direct (named in hand-off brief)
- areas: P0-08, P1-01
- summary: Web program and element database that computes photon cross sections and attenuation coefficients for any element (Z = 1–100),
  compound (chemical formula) or mixture (mass fractions) between 1 keV and 100 GeV.
  Outputs partial cross sections for coherent (Rayleigh) and incoherent (Compton) scattering, photoelectric absorption and pair production
  (nuclear and electron field), plus total attenuation with and without coherent scattering.
  Compound and mixture values are mass-fraction-weighted sums of element values; energies just above and below every absorption edge are added automatically.
- concepts: mass attenuation coefficient μ/ρ (cm²/g); partial interaction coefficients; barns/atom; mixture rule (Bragg additivity);
  absorption edges (K, L1–L3, M1…); Klein–Nishina with Hartree–Fock incoherent scattering function; relativistic Hartree–Fock form factors;
  Scofield Hartree–Slater photoionisation (no renormalisation); Bethe–Heitler pair production; log-log cubic-spline interpolation.
- inputs/outputs: in: element, formula or mass fractions, optional energy list (≤ 75 added energies per element). out: table and graph of μ/ρ and partials.
- materials/conditions: any material defined by composition; isolated-neutral-atom model.
- reported-results: Documentation states the Scofield renormalisation (omitted here) changes the total photoeffect by no more than 10 % above 1 keV,
  and that reviews found agreement with experiment better without it.
- stated-limitations: Isolated neutral atoms: molecular and solid-state effects (notably near edges, i.e. XAFS-type structure) are not modelled;
  Delbrück scattering, two-photon Compton and photonuclear absorption are omitted (photonuclear can add a few percent at 5–30 MeV);
  no energy-absorption coefficients; compound values near edges are less accurate.
- implementations-mentioned: NIST web form (HTML and text versions); downloadable XCOM program is listed on NIST pages (not checked in this pass).
- follow-up: NBSIR 87-3597; Hubbell 1982 Int J Appl Radiat Isot 33:1269; Hubbell et al. 1975 JPCRD 4:471 (form factors); Scofield UCRL-51326 (1973);
  Hubbell & Øverbø 1979 JPCRD 8:69; Storm & Israel 1970; McMaster et al. UCRL-50174 (1969); Henke et al. 1982 ADNDT 27:1.

### xray-mass-attenuation-coefficients_hubbell_2004
- cite: Hubbell, J.H.; Seltzer, S.M. (2004, v1.4; first issued 1995 as NISTIR 5632). Tables of X-Ray Mass Attenuation Coefficients and Mass Energy-Absorption Coefficients from 1 keV to 20 MeV for Elements Z = 1 to 92 and 48 Additional Substances of Dosimetric Interest. NIST Standard Reference Database 126. doi:10.18434/T4D01F
- lang: en
- type: web (reference tables with documentation; NISTIR 5632)
- tier: T1
- copyright: PD (US federal government work)
- read-copy: https://physics.nist.gov/PhysRefData/XrayMassCoef/chap2.html, chap3.html, chap4.html, tab1.html (local: library/xray-mass-attenuation-coefficients_hubbell_2004.html and .txt)
- found: 2026-11-08 snowball from xcom-photon-cross-sections_berger_2010 (NIST PML data family)
- areas: P0-08, P1-01
- summary: Tabulated μ/ρ and μen/ρ for Z = 1–92 and 48 compounds/mixtures, 1 keV–20 MeV, including values at all absorption edges.
  Explains the narrow-beam exponential law, the relation μ/ρ = σtot/(uA), the partial cross sections used (same family as XCOM),
  and how μen/ρ is derived from the energy-transfer coefficient via fluorescence, bremsstrahlung, annihilation-in-flight and impact-ionisation losses.
  Table 1 lists Z/A, mean excitation energy I and density for each element; Table 2 lists compositions of the 48 substances.
- concepts: narrow-beam (good-geometry) attenuation I/I0 = exp(−(μ/ρ)ρt); mass thickness; σtot sum of photoeffect, coherent, incoherent,
  pair, triplet; photonuclear term omitted; sawtooth edge model (no XAFS); μtr/ρ, μen/ρ, kerma; radiative yield g; Bragg additivity.
- inputs/outputs: tables of μ/ρ and μen/ρ versus energy; element constants.
- materials/conditions: elements Z ≤ 92; compounds/mixtures mostly of dosimetric interest (some engineering materials: e.g. concrete, glass types, polyethylene, PMMA).
- reported-results: Photonuclear absorption is stated to contribute up to about 5–10 % of total interaction in a narrow band between 5 and 40 MeV and is excluded;
  edge fine structure is ignored (sawtooth assumption); interpolation differs slightly from XCOM (cubic Hermite per subshell), giving small differences near M and N edges of high-Z elements.
- stated-limitations: Mixture rule assumes homogeneous material; edge fine structure depends on chemistry, phase and temperature and is not represented.
- follow-up: Seltzer 1993 Radiat Res 136:147 (μen calculation); Creagh & Hubbell IUCr X-ray attenuation project (1987, 1990, 1992); Gerward 1993 review; Hubbell 1994 bibliography of measured data.

### xray-form-factor-attenuation-ffast_chantler_2026
- cite: Chantler, C.T. (2026). X-Ray Form Factor, Attenuation and Scattering Tables (FFAST), version 2.2, NIST Standard Reference Database 66. https://physics.nist.gov/ffast. Originally published as Chantler, C.T. (1995) J. Phys. Chem. Ref. Data 24:71–643 (doi:10.1063/1.555974) and Chantler, C.T. (2000) J. Phys. Chem. Ref. Data 29(4):597–1048 (doi:10.1063/1.1321055).
- lang: en
- type: web (reference database) with two journal papers
- tier: T1
- copyright: FR (NIST-hosted database pages; author is not stated to be a federal employee, so PD not assumed). The two JPCRD papers were not read (publisher site; status not checked).
- read-copy: https://www.nist.gov/pml/x-ray-form-factor-attenuation-and-scattering-tables and its sub-pages (local: library/xray-form-factor-attenuation-ffast_chantler_2026.html and .txt)
- found: 2026-11-08 direct (named in hand-off brief)
- areas: P0-08, P1-01
- summary: Theoretical tabulation for Z = 1–92 of the complex atomic form factor (f1, f2), photoelectric attenuation coefficient (total and K-shell),
  and a simple isolated-atom estimate of the scattering contribution, computed in a self-consistent Dirac–Hartree–Fock framework from about 1–10 eV up to 0.4–1 MeV.
  The 2000 revision improves soft-X-ray edge regions (Z = 30–36 and 60–89, 0.1–10 keV) by addressing wavefunction convergence.
  Version 2.0 added compound output, linear attenuation and user-defined densities; v2.2 (May 2026) made results downloadable.
- concepts: atomic form factor f = f1 + i f2; anomalous dispersion f′, f″; photoelectric μ; K-shell μ; Dirac–Hartree–Fock; isolated-atom approximation; edge structure.
- inputs/outputs: element or compound, energy range → f1, f2, μ/ρ (photoelectric and estimated total), linear coefficients.
- materials/conditions: elements Z = 1–92; compounds via additivity.
- reported-results: Table 2 of the database states estimated uncertainties by region, e.g. 50–100 % (gases) and 100–200 % (solids/liquids) for f2 and μPE below 200 eV;
  about 10 % (gases) and 10–20 % (solids/liquids) within about 10 % of K edges; 2–3 % for f2 and μPE above 200 keV.
  The abstract states that discrepancies of up to 200 % exist between theoretical approaches for many elements at 1–3 keV, attributed to edge smoothing,
  non-relativistic wavefunctions and lack of convergence.
- stated-limitations: Isolated atom; accuracy degrades towards the low- and high-energy extremes; solid-state near-edge structure not included.
- follow-up: doi:10.1063/1.555974; doi:10.1063/1.1321055; comparisons of FFAST and XCOM against measured data (e.g. Chantler et al. X-ray extended-range technique papers).

### epdl97-evaluated-photon-data-library_cullen_1997
- cite: Cullen, D.E.; Hubbell, J.H.; Kissel, L. (1997). EPDL97: the Evaluated Photon Data Library, '97 Version. Lawrence Livermore National Laboratory report UCRL-50400 Vol. 6 Rev. 5. OSTI 295438. doi:10.2172/295438
- lang: en
- type: report
- tier: T2
- copyright: PD (US DOE laboratory report, OSTI full text)
- read-copy: https://www.osti.gov/servlets/purl/295438 (publisher version; local: library/epdl97-evaluated-photon-data-library_cullen_1997.pdf and .txt)
- found: 2026-11-08 OSTI API title "EPDL97"
- areas: P0-08, P1-01
- summary: Documents the evaluated photon interaction library for Z = 1–100, 1 eV–100 GeV, used by Monte Carlo transport codes:
  subshell photoionisation, photoexcitation, coherent (Rayleigh) and incoherent (bound Compton) scattering, pair and triplet production,
  form factors, incoherent scattering functions, anomalous scattering factors and mean energies of secondaries.
  Supersedes EPDL89; adds data down to 1 eV, photoexcitation and improved anomalous scattering (which lowers coherent cross sections near edges).
- concepts: EPDL; coherent vs elastic, incoherent vs inelastic terminology; anomalous scattering factors; optical theorem sum rule;
  subshell binding energies (Scofield); fluorescence yield, Auger and Coster–Kronig widths; EPICSHOW viewer; EEDL companion electron library.
- inputs/outputs: tabulated cross sections and distribution parameters per element for transport codes.
- materials/conditions: cold, neutral, isolated ground-state atoms; unpolarised photons.
- reported-results: Rough maximum photoionisation uncertainty stated per energy band (solid / gas):
  10–100 eV about 1000 % / 20 %; 100–500 eV 100–200 % / 10–20 %; 0.5–1 keV 10–20 % / 5 %; 1–5 keV 5 %; 5–100 keV 2 %; 0.1–10 MeV 1–2 %; 0.01–100 GeV 2–5 %.
  About 1 % disagreement in elemental edge energies between sources; large-angle coherent scattering from form factors may be off by up to a factor 2;
  Auger widths known to better than 15 % except where Coster–Kronig transitions apply.
  Usage guidance: safe down to about 1 keV; usable with larger uncertainty at 0.1–1 keV; not usable for transport below 100 eV.
- stated-limitations: No solid-state, ion, plasma or field effects; no polarisation; no resonant inelastic (Raman) scattering;
  no Delbrück or nuclear scattering (relevant above about 1 MeV); no photonuclear data (5–10 % in a band within 5–40 MeV); no differential cross sections.
- follow-up: EPICS2017 / EPDL2017 (IAEA-NDS-225 update, Cullen 2018); Scofield subshell parameters; Kissel & Pratt S-matrix Rayleigh scattering;
  lead for P2: Livermore tomography tools (OSTI 1808751, doi:10.1016/j.ndteint.2021.102595).

## X-ray tube spectra and spectrum models

### tasmics-tungsten-spectra-20-640kv_hernandez_2014
- cite: Hernandez, A.M.; Boone, J.M. (2014). Tungsten anode spectral model using interpolating cubic splines: Unfiltered x-ray spectra from 20 kV to 640 kV. Medical Physics 41(4):042101. doi:10.1118/1.4866216
- lang: en
- type: journal
- tier: T1
- copyright: FR (publisher version free in PMC3985923, full text not machine-downloadable; author preprint in eScholarship)
- read-copy: abstract only, from NCBI efetch db=pmc id=3985923 (publisher withholds XML full text); eScholarship PDF returned a bot challenge (BW)
- found: 2026-11-08 OpenAlex "TASMIP tungsten anode spectral model interpolating polynomials"
- areas: P0-08, P1-01
- summary: Monte Carlo (MCNPX 2.6.0) generation of 35 lightly filtered (0.8 mm Be) tungsten-anode spectra from 20 to 640 kV,
  interpolated with cubic splines into 621 spectra at 1 kV steps and 1 keV energy bins (TASMICS).
  Transfer note: the model concerns bremsstrahlung and characteristic emission from a tungsten target and is independent of the medical application;
  its 20–640 kV range covers industrial tube potentials.
- concepts: TASMICS; TASMIP (predecessor, 30–140 kV); bremsstrahlung; tungsten characteristic lines; inherent filtration; effective energy; spline interpolation of basis spectra.
- inputs/outputs: tube potential (kV), filtration applied afterwards → photon fluence per keV bin.
- materials/conditions: tungsten target; 0.8 mm Be window; anode angle as in the source (not seen).
- reported-results: Mean overall / mean absolute differences against prior spectra (bins above 1 % of peak): TASMIP 2.7 % / 9.7 %; Birch & Marshall 1979 0.1 % / 12.0 %;
  Poludniowski model 0.4 % / 8.1 %; AAPM TG-195 0.4 % / 8.1 %. Effective energy with 2.5 mm Al added: 17 keV (20 kV) to 138 keV (640 kV);
  with 0.2 mm Cu: 9 keV to 169 keV (as stated).
- stated-limitations: Not read beyond the abstract; tabulated spectra stated to be available by emailing the author (identity needed; not requested).
- follow-up: doi:10.1118/1.597953 (TASMIP); Birch & Marshall 1979 PMB 24:505; doi:10.1117/12.2042295 (conference version); MANUAL_DOWNLOADS candidate https://escholarship.org/uc/item/3cb876g1

### tasmip-microfocus-spectra_sisniega_2014
- cite: Sisniega, A.; Desco, M.; Vaquero, J.J. (2014). Modification of the TASMIP x-ray spectral model for the simulation of microfocus x-ray sources. Medical Physics 41(1):011902. doi:10.1118/1.4837220
- lang: en
- type: journal
- tier: T1
- copyright: FR (accepted version in the e-Archivo UC3M repository, which returned 403 → BW for agents)
- read-copy: abstract only (OpenAlex metadata)
- found: 2026-11-08 OpenAlex "TASMIP tungsten anode spectral model interpolating polynomials"
- areas: P0-08, P1-01
- summary: Adapts the empirical TASMIP model to microfocus tungsten sources by estimating and removing the inherent filtration of the radiology version,
  merging the radiology and mammography datasets and calibrating against measured exposure from a microfocus tube; validated with exposure and
  attenuation data for several materials and kVp on two tubes. Transfer note: microfocus sources are the usual source type in industrial µCT.
- concepts: TASMIP; inherent filtration; negative filtration; anode surface roughness; microfocus source; exposure calibration.
- inputs/outputs: kVp, filtration → spectrum (polynomial evaluation per energy bin).
- reported-results: Inherent filtration of TASMIP radiology spectra equivalent to 1.68 mm Al relative to the mammography model; matching measured exposure
  required about −0.21 mm Al and an anode roughness of 0.003 mm W; exposure and attenuation errors stated to be in line with other models.
- stated-limitations: not read beyond the abstract.
- follow-up: MANUAL_DOWNLOADS candidate http://hdl.handle.net/10016/19386

### tasmip-tungsten-spectra-30-140kv_boone_1997
- cite: Boone, J.M.; Seibert, J.A. (1997). An accurate method for computer-generating tungsten anode x-ray spectra from 30 to 140 kV. Medical Physics 24(11):1661–1670. doi:10.1118/1.597953
- lang: en
- type: journal
- tier: T1
- copyright: PW (no open copy listed in OpenAlex)
- read-copy: abstract only (OpenAlex metadata)
- found: 2026-11-08 OpenAlex "TASMIP tungsten anode spectral model interpolating polynomials"
- areas: P0-08, P1-01
- summary: TASMIP: an empirical model that interpolates measured constant-potential tungsten spectra (Fewell et al. 1981, numerically hardened and normalised to a
  laboratory tube) with per-energy-bin polynomials in kV (131 polynomials, 1 keV bins, 10–140 keV); includes generator kV ripple.
  Transfer note: tube-spectrum modelling is independent of application; widely used as a baseline and adapted for microfocus sources.
- concepts: TASMIP; interpolating polynomials φ(E) = Σ a_n(E) kV^n; kV ripple; HVL; photon fluence per exposure.
- reported-results: For fluences above 10 % of peak, mean difference to the modified Fewell spectra −1.43 % (SD 3.8 %) at 50 kV, −0.89 % (1.37 %) at 70 kV,
  and below 0.20 % (SD below about 1.1 %) for 80–140 kV (as stated).
- stated-limitations: no physical model of x-ray production; limited to 30–140 kV.
- follow-up: Fewell, Shuping & Hawkins (1981) Handbook of Computed Tomography X-ray Spectra (US GPO; possibly PD); blocked:PW

### spekpy-v2-toolkit-spectra_poludniowski_2021
- cite: Poludniowski, G.G.; Omar, A.; Bujila, R.; Andreo, P. (2021). Technical Note: SpekPy v2.0 — a software toolkit for modeling x-ray tube spectra. Medical Physics 48(7):3630–3637. doi:10.1002/mp.14945
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND-4.0 (publisher PDF; Wiley returned a bot challenge → BW for agents)
- read-copy: abstract only (OpenAlex metadata)
- found: 2026-11-08 OpenAlex "SpekPy x-ray spectrum model"
- areas: P0-08, P1-01, P2
- summary: Describes version 2 of an MIT-licensed Python toolkit for x-ray tube spectra: added target materials, a more accurate anode heel-effect model,
  several selectable physics models (default "casim"; "kqp" fully includes bremsstrahlung anisotropy), on- and off-axis spectra for W and Mo targets.
  Transfer note: physics of tube emission is application-independent; the stated kV range of validation is diagnostic.
- concepts: SpekPy; bremsstrahlung anisotropy; heel effect; off-axis spectrum; first and second HVL; deterministic spectrum models.
- reported-results: Agreement with measured RQR tungsten spectra and one Mo mammography spectrum: first and second HVL within 2 %;
  relative tube output versus kV (normalised at 120 kV) within 4 % over 70–140 kV for one CT scanner (as stated).
- stated-limitations: not read beyond the abstract; validation shown for diagnostic qualities only.
- implementations-mentioned: SpekPy (MIT licence) — Phase 2 lead.
- follow-up: Omar, Andreo & Poludniowski (2020) Part I bremsstrahlung, doi:10.1002/mp.14359 (OL:CC-BY-4.0, Wiley BW); Part II characteristic x rays;
  Bujila et al. (2020) validation of SpekPy, doi:10.1016/j.ejmp.2020.04.026; SpekPy Web doi:10.1002/acm2.14301 (CC-BY).

### spekcalc-tungsten-spectra_poludniowski_2009
- cite: Poludniowski, G.; Landry, G.; DeBlois, F.; Evans, P.M.; Verhaegen, F. (2009). SpekCalc: a program to calculate photon spectra from tungsten anode x-ray tubes. Physics in Medicine and Biology 54(19):N433–N438. doi:10.1088/0031-9155/54/19/N01
- lang: en
- type: journal
- tier: T1
- copyright: PW
- read-copy: abstract only (OpenAlex metadata)
- found: 2026-11-08 OpenAlex "SpekCalc program calculate photon spectra tungsten anode"
- areas: P0-08, P1-01
- summary: Freeware for tungsten-anode spectra over 40–300 kVp and anode angles of about 6–30°, based on the deterministic spectrum model of
  Poludniowski (2007, Med Phys 34:2175) with filtration by air, water, Be, Al, Cu, Sn and W; compared with BEAMnrc Monte Carlo and IPEM78.
  The abstract names industrial x-ray tube users as a possible audience.
- concepts: SpekCalc; deterministic bremsstrahlung model with electron penetration; anode angle; self-filtration in the target.
- reported-results: not read.
- stated-limitations: tungsten only; 40–300 kVp.
- follow-up: Poludniowski & Evans (2007) Med Phys 34:2164 and Poludniowski (2007) Med Phys 34:2175 (Parts I and II); blocked:PW

## Reviews and theses on CT physics and influence factors

### xray-computed-tomography-primer_withers_2021
- cite: Withers, P.J.; Bouman, C.; Carmignato, S.; Cnudde, V.; Grimaldi, D.; Hagen, C.K.; Maire, E.; Manley, M.; Du Plessis, A.; Stock, S.R. (2021). X-ray computed tomography. Nature Reviews Methods Primers 1:18. doi:10.1038/s43586-021-00015-4
- lang: en
- type: journal (review)
- tier: T1
- copyright: PW (publisher page served a purchase preview on 2026-11-08 although OpenAlex lists it as hybrid CC-BY)
- read-copy: none (abstract and figure list only)
- found: 2026-11-08 OpenAlex "industrial computed tomography dimensional metrology influence factors review"
- areas: P0-08, P0-07, P1-02, P1-04
- summary: Primer on CT principles, acquisition with tubes and synchrotrons, contrast modes (absorption, phase), reconstruction, segmentation,
  applications across fields and common reconstruction artefacts (figure 7). Not read.
- follow-up: Henke, Gullikson & Davis (1993) ADNDT 54:181 (cited there; low-energy interaction data).

## Beam hardening: physics and nonlinearity of polychromatic data

### beam-hardening-streaks-analysis_katsevich_2025
- cite: Katsevich, A. (2025). Analysis of beam hardening streaks in tomography. arXiv:2505.03095 [math.NA].
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv non-exclusive distribution licence)
- read-copy: https://arxiv.org/pdf/2505.03095v1 (preprint; local: library/beam-hardening-streaks-analysis_katsevich_2025.pdf and .txt)
- found: 2026-11-08 arXiv API abs:"beam hardening"
- areas: P0-08, P1-04, P1-02
- summary: Starts from the polychromatic Beer–Lambert data model g(L) = −ln ∫ρ(E) exp(−∫_L μ(x,E)dx) dE, where ρ(E) is source spectrum times detector efficiency,
  so CT data are not line integrals. Uses the two-basis (Alvarez–Macovski) model μ(x,E) = μ1(E)f1(x) + μ2(E)f2(x) and characterises, in 2D,
  where nonlinearity-induced streaks appear in an FBP image and their leading singular behaviour (microlocal analysis), checked by a numerical experiment.
- concepts: polychromatic Beer–Lambert law; effective energy; three beam-hardening artefact types (cupping, dark bands between high-Z objects, streaks);
  water precorrection / single-material linearisation (works only if μ(x,E) = μ(E)f(x)); Alvarez–Macovski basis decomposition; K-edge extra basis terms;
  wavefront set; conormal and paired Lagrangian distributions.
- inputs/outputs: object with piecewise-smooth boundaries, spectrum → location and strength of streaks.
- reported-results: Main theorem (as stated): singularities of the data lie on the set of lines tangent to object boundaries; streaks arise along lines
  tangent to the boundary at two distinct points, containing a straight boundary segment, or one-sided tangent at a corner; order of the singularity depends
  on tangency versus corner (r = 3/2 or 2 in the paper's notation).
- stated-limitations: 2D parallel geometry; two-basis model; ignores scatter and noise.
- follow-up: beam-hardening-microlocal-cone-beam_webber_2026 (3D cone-beam extension); arXiv:2304.05320 (Wang: identification of nonlinear beam-hardening effects);
  Alvarez & Macovski (1976) PMB 21:733; Park, Choi & Seo (2017) characterisation of metal artefacts (cited as [22]).

### beam-hardening-microlocal-cone-beam_webber_2026
- cite: Webber, J.W.; Katsevich, A. (2026). Microlocal analysis of non-linear artifacts in cone beam CT. arXiv:2608.19233.
- lang: en
- type: preprint
- tier: T3
- copyright: OL:CC-BY-4.0
- read-copy: https://arxiv.org/pdf/2608.19233v1 (preprint; local: library/beam-hardening-microlocal-cone-beam_webber_2026.pdf and .txt)
- found: 2026-11-08 arXiv API abs:"beam hardening"
- areas: P0-08, P1-04, P1-02
- summary: Extends the beam-hardening singularity analysis to cone-beam CT with sources on a smooth curve. For μ with a jump across a surface S,
  the exponential in the Beer–Lambert model creates data singularities absent from the linear X-ray transform when a ray is tangent to S at two points;
  after FBP-type reconstruction the artefacts are conormal and lie on the surface formed by all double-tangent rays meeting the source curve.
  Also treats non-smooth S with ridges (e.g. cuboid edges) and shows simulated circular cone-beam reconstructions of metal objects.
- concepts: cone-beam source trajectory; double-tangent rays; conormal distributions; ridges/edges; metal objects; artefact order relative to true edges.
- reported-results: The artefacts are stated to be weaker than the reconstructed jumps (quantified by the order of the conormal distributions).
- stated-limitations: Mathematical model; noise, scatter and detector effects not included.
- follow-up: beam-hardening-streaks-analysis_katsevich_2025.

### beam-hardening-correction-accuracies_deshmukh_2025
- cite: Deshmukh, N. (2025). Beam hardening correction of Bremsstrahlung X-ray computed tomography measurements and required measurement accuracies. arXiv:2508.08515.
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv non-exclusive distribution licence)
- read-copy: https://arxiv.org/pdf/2508.08515v1 (preprint; local: library/beam-hardening-correction-accuracies_deshmukh_2025.pdf and .txt)
- found: 2026-11-08 arXiv API abs:"beam hardening"
- areas: P0-08, P1-04, P0-06
- summary: Simulation study of how errors in step-wedge-style transmission measurements and in sheet thicknesses propagate through spectrum estimation
  (an ill-conditioned linear inverse problem, solved with truncated SVD; Tikhonov gave similar results) to the beam-hardening correction curve and
  to the corrected reconstruction of an acrylic cylinder, following the procedure of Lifton et al. (2013). Recorded here for the physics of spectrum
  estimation from transmission data and its accuracy demands; the correction itself belongs to P1-04.
- concepts: spectrum unfolding from transmission measurements; condition number; truncated SVD; beam-hardening correction curve; scatter not corrected by BHC.
- materials/conditions: titanium sheets for spectrum estimation; acrylic object; simulated, scatter-free projections.
- reported-results: To keep the corrected reconstruction within ±2.5 % the spectrum error (SD) must stay below about 5 %, which requires transmission-fraction
  uncertainty better than about ±0.8×10⁻³ and titanium sheet thickness uncertainty better than about ±1 µm (one error source at a time, no scatter; as stated).
- stated-limitations: single error source per simulation; scatter-free; combined errors would tighten the requirements.
- follow-up: Lifton, Malcolm & McBride (2013) "The application of beam hardening correction for industrial X-ray CT", Proc. 5th Int. Symp. NDT in Aerospace (likely NDT.net, BW);
  arXiv:2511.02259 (same author: density estimation with reference sheets).

### beam-hardening-correction-methods-review_ahmed_2018
- cite: Ahmed, O.M.H.; Song, Y. (2018). A Review of Common Beam Hardening Correction Methods for Industrial X-ray Computed Tomography. Sains Malaysiana 47(8):1883–1890. doi:10.17576/jsm-2018-4708-29
- title-orig: (Malay abstract title) Ulasan Mengenai Kaedah Pembetulan Pengerasan Alang bagi Tomografi X-ray Berkomputer Industri
- lang: en (abstract also in ms)
- type: journal (review)
- tier: T1
- copyright: FR (diamond open access journal; no licence statement found in the PDF)
- read-copy: http://www.ukm.my/jsm/pdf_files/SM-PDF-47-8-2018/29%20O.M.H.%20Ahmed.pdf (publisher version; local: library/beam-hardening-correction-methods-review_ahmed_2018.pdf and .txt)
- found: 2026-11-08 OpenAlex "Lifton scatter beam hardening X-ray computed tomography dimensional metrology"
- areas: P0-08, P1-04
- summary: Short review for industrial CT: x-ray production (bremsstrahlung and characteristic lines; tubes and linacs), polychromatic Beer–Lambert attenuation,
  the nonlinearity of attenuation versus thickness (cupping, streaks) and a survey of correction families. Physics content used here;
  the correction families are leads for P1-04 only: physical prefiltration, single-material linearisation (Brooks & Di Chiro 1976, Herman 1979),
  bimodal energy model (Van de Casteele et al. 2002), post-reconstruction polynomial (Nalcioglu & Lou 1979), two-material sequential (Gao et al. 2006),
  iterative polychromatic reconstruction (Brabant et al. 2012), segmentation and reprojection (Krumm et al. 2008), step-wedge multi-material linearisation (Lifton 2017),
  Monte Carlo-based approaches.
- concepts: beam hardening; cupping (bright edge, dark centre); streaks; prefiltration trade-off (lower flux and SNR, BH not removed); linearisation; effective attenuation coefficient;
  artefact classes (beam hardening, scatter, geometric, metal, ring; after Cantatore & Müller 2011); high-energy (MeV) range where μ varies little with energy.
- stated-limitations: The authors note that multi-material correction without spectrum or material prior knowledge remains open.
- follow-up: Brooks & Di Chiro (1976) PMB 21:390; Herman (1979) PMB 24:81; Van de Casteele et al. (2002) PMB 47:4181; Hanna & Ketcham (2017) Geosphere review of artefacts;
  Cantatore & Müller (2011) DTU introduction to CT; Lifton (2017) multi-material linearisation; Krumm, Kasperl & Franz (2008) NDT&E Int.

### beam-hardening-cylinder-analytical_nakano_2018
- cite: Nakano, T.; Nakashima, Y. (2018). Analytical expressions for the reconstructed image of a homogeneous cylindrical sample exhibiting a beam hardening artifact in X-ray computed tomography. Journal of X-Ray Science and Technology 26(5):691–705. doi:10.3233/XST-18378
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY (per OpenAlex; IOS Press download returned a bot challenge → BW)
- read-copy: abstract only (OpenAlex metadata)
- found: 2026-11-08 OpenAlex "Lifton scatter beam hardening X-ray computed tomography dimensional metrology"
- areas: P0-08, P0-09, P1-04
- summary: Derives closed-form FBP cupping profiles for a homogeneous cylinder by expanding polychromatic projection data as a power series in penetration thickness;
  links the series coefficients to moments of the attenuation-coefficient spectrum, and applies the result to finite-bandwidth reconstruction filters.
- concepts: cupping profile; power-series projection model; spectral moments of μ; Ram-Lak filter; Nyquist wavenumber; cylindrical phantom.
- stated-limitations: not read beyond the abstract.

### noise-influence-xct-uncertainty-review_rodriguezsanchez_2020
- cite: Rodríguez-Sánchez, Á.; Thompson, A.; Körner, L.; Brierley, N.; Leach, R. (2020). Review of the influence of noise in X-ray computed tomography measurement uncertainty. Precision Engineering 66:382–391. doi:10.1016/j.precisioneng.2020.08.004
- lang: en
- type: journal (review)
- tier: T1
- copyright: FR (author copy in the Nottingham repository; returned a bot challenge → BW)
- read-copy: none (no abstract in OpenAlex)
- found: 2026-11-08 OpenAlex "Lifton scatter beam hardening X-ray computed tomography dimensional metrology"
- areas: P0-08, P0-06, P1-17
- summary: Review of noise sources in XCT (photon statistics and detector noise among them, by title) and their effect on dimensional measurement uncertainty. Not read.
- follow-up: MANUAL_DOWNLOADS candidate https://nottingham-repository.worktribe.com/file/4846192/1/Review%20of%20the%20influence%20of%20noise%20in%20X-ray%20computed%20tomography%20measurement%20uncertainty

## Standards: radiographic technique, penetration, focal spot, unsharpness (§ 8.2; all PW)

### iso-17636-2-digital-radiography-welds_iso_2022
- cite: ISO 17636-2:2022 (corrected version 2023-02) / EN ISO 17636-2:2022 Non-destructive testing of welds — Radiographic testing — Part 2: X- and gamma-ray techniques with digital detectors (current; replaces the 2013 edition)
- copyright: PW
- scope: Digital radiography (computed radiography and digital detector arrays, manual and automated) of fusion-welded joints in metallic plates and pipes,
  with two technique classes. Seen in the free Slovak preview (national foreword, list of changes): the standard contains a figure (figure 20) of tube voltage values
  against penetrated thickness; 7.3.1 of the 2022 edition allows a lower normalised SNR (SNRN) when the tube voltage is reduced to below 80 % of the figure 20 values
  or energy-discriminating detectors are used; it uses duplex-wire IQIs (ISO 19232-5) for basic spatial resolution and wire/step-hole IQIs (ISO 19232-1/-2/-4);
  focal spot size per the EN 12543 series; new annexes F and G (content not seen).
- governs: Choice of tube voltage versus material and penetrated thickness; source-to-object distance and geometric unsharpness limits; minimum SNRN and basic
  spatial resolution of detectors; IQI-based image quality. Transfer to CT: these limits are radiographic; CT standards (ISO 15708, ASTM E1441) are in P0-07.
- related: iso-17636-1-film-radiography-welds_iso_2022; iso-5579-radiography-basic-rules_iso_2013; ISO 19232 series; ISO 16371-1 (CR); ASTM E747; JIS Z 2306; EN 12679; ISO 10675 acceptance levels (P0-10).
- source-of-info: https://normy.normoff.gov.sk/norma/137977/ and preview https://normy.normoff.gov.sk/norma/137977/nahlad (local: library/iso-17636-2-digital-radiography-welds-preview_iso_2022.pdf and .txt)
- purchase: Slovak Office of Standards (STN EN ISO 17636-2:2024, Slovak text, 72 pp.): 25.92 € / 28.80 € / 37.44 € as shown (format tiers), checked 2026-11-08.

### iso-17636-1-film-radiography-welds_iso_2022
- cite: ISO 17636-1:2022 / EN ISO 17636-1:2022 Non-destructive testing of welds — Radiographic testing — Part 1: X- and gamma-ray techniques with film (current)
- copyright: PW
- scope: Film radiography of fusion-welded joints in metallic plates and pipes (including vessels and boiler drums), aimed at satisfactory and repeatable results;
  does not set acceptance levels (ISO 10675 does).
- governs: Film-technique counterpart of the tube-voltage-versus-thickness and geometric-unsharpness rules in Part 2.
- related: iso-17636-2-digital-radiography-welds_iso_2022; ISO 5579.
- source-of-info: https://normy.normoff.gov.sk/norma/138002/
- purchase: Slovak Office of Standards (STN EN ISO 17636-1:2024, 48 pp.): 17.01 € / 18.90 € / 24.57 € as shown, checked 2026-11-08.

### iso-5579-radiography-basic-rules_iso_2013
- cite: ISO 5579:2013 / EN ISO 5579:2013 Non-destructive testing — Radiographic testing of metallic materials using film and X- or gamma rays — Basic rules (current per Slovak portal; replaced EN 444)
- copyright: PW
- scope: General rules for film radiography of metallic materials (not limited to welds); scope text not shown on the portal.
- governs: General tube-voltage, geometry and image-quality rules for radiography of metals (the welded-joint standards are ISO 17636-1/-2).
- related: EN 444:1994 (replaced); ISO 17636-1; ASTM E94 (US radiographic examination guide; not checked).
- source-of-info: https://normy.normoff.gov.sk/norma/119055/
- purchase: Slovak Office of Standards (14 pp.): 8.73 € / 9.70 € / 12.61 € as shown, checked 2026-11-08.

### iso-32543-focal-spot-series_iso_2026
- cite: ISO 32543-1:2024 / EN ISO 32543-1:2025 Non-destructive testing — Characteristics of focal spots in industrial X-ray systems — Part 1: Pinhole camera radiographic method;
  ISO 32543-2:2026 Part 2: Edge method with hole or disk type test objects; ISO 32543-3:2026 Part 3: Measurement of the effective focal spot size of mini and micro focus X-ray tubes (all current)
- copyright: PW
- scope: Part 1: effective focal spot dimensions above 0.1 mm for systems up to 1000 kV by pinhole camera with digital evaluation (visual film evaluation limited to 200 kV);
  gives an image of the spot showing its state (e.g. anode cratering). Part 2: effective focal spot dimensions above 0.2 µm by the edge method on digital images of hole- or
  disk-type test objects when no phase contrast is observed; for standard, mini and micro spots and long-term monitoring without a pinhole camera.
  Part 3: focal spots of 5–300 µm on systems up to 225 kV using an edge image evaluated digitally; Annex A gives nominal values for characterising tube types; higher kV possible by agreement with poorer accuracy.
  All three state that image quality and resolution depend on the size and two-dimensional intensity distribution of the effective focal spot as seen from the detector.
- governs: Focal spot size and intensity distribution, an input to geometric unsharpness and to the system blur model.
- related: Replaces EN 12543-2 (pinhole), EN 12543-4 (edge) and EN 12543-5 (mini/micro focus); en-12543-focal-spot-scanning-slit_cen_1999 still current; ASTM E1165 (pinhole) and ASTM E2903 (edge) are US counterparts (not checked).
- source-of-info: https://normy.normoff.gov.sk/norma/141515/, https://normy.normoff.gov.sk/norma/142229/, https://normy.normoff.gov.sk/norma/142225/
- purchase: Slovak Office of Standards: Part 1 (28 pp.) and Part 3 (24 pp.) 12.69 € / 14.10 € / 18.33 €; Part 2 (32 pp.) 15.48 € / 17.20 € / 22.36 € as shown, checked 2026-11-08.

### en-12543-focal-spot-scanning-slit_cen_1999
- cite: EN 12543-1:1999 Non-destructive testing — Characteristics of focal spots in industrial X-ray systems for use in non-destructive testing — Part 1: Scanning method;
  EN 12543-3:1999 Part 3: Slit camera radiographic method (both current per Slovak portal)
- copyright: PW
- scope: Part 1: measurement of focal spot dimensions of industrial X-ray equipment up to 500 kV by a scanning method. Part 3: focal spots above 0.1 mm up to 500 kV by slit camera.
- governs: Focal spot characterisation (older methods still in force).
- related: iso-32543-focal-spot-series_iso_2026 (replaces Parts 2, 4, 5).
- source-of-info: https://normy.normoff.gov.sk/norma/84937/, https://normy.normoff.gov.sk/norma/84939/
- purchase: Slovak Office of Standards (12 pp. each): 8.73 € / 9.70 € / 12.61 € as shown, checked 2026-11-08.

### iso-19232-5-duplex-wire-unsharpness_iso_2018
- cite: ISO 19232-5:2018 / EN ISO 19232-5:2018 Non-destructive testing — Image quality of radiographs — Part 5: Determination of the image unsharpness and basic spatial resolution value using duplex wire-type image quality indicators (current)
- copyright: PW
- scope: Method for total image unsharpness and basic spatial resolution of radiographs and radioscopic images with duplex-wire IQIs;
  IQIs with up to 13 wire pairs usable up to 600 kV, more than 13 pairs below 225 kV; results may be unsatisfactory in the MV range.
- governs: Measured total unsharpness (geometric plus detector) and basic spatial resolution (SRb).
- related: iso-17636-2-digital-radiography-welds_iso_2022; ASTM E2002 (not checked); ISO 15708 (P0-07).
- source-of-info: https://normy.normoff.gov.sk/norma/128971/
- purchase: Slovak Office of Standards (20 pp.): 12.69 € / 14.10 € / 18.33 € as shown, checked 2026-11-08.

## Multi-material effects and transmission (penetration) thresholds

### metal-polymer-assembly-xct-intensity_gallardo_2025
- cite: Gallardo, D.; Díaz, L.-C.; Albajez, J.A.; Yagüe-Fabra, J.A. (2025). Metal-Polymer Assembly Dimensional Evaluation by X-Ray Computed Tomography: An Experimental Approach Through Relative Intensity Intercomparison. Journal of Nondestructive Evaluation 44:94. doi:10.1007/s10921-025-01234-5
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s10921-025-01234-5.pdf (publisher version; local: library/metal-polymer-assembly-xct-intensity_gallardo_2025.pdf and .txt)
- found: 2026-11-08 OpenAlex "multi-material computed tomography dimensional measurement metal polymer effect" (OA filter)
- areas: P0-08, P0-09, P1-07
- summary: Uses relative transmitted intensity I/I0 (computed from XCOM attenuation curves, a SpekPy/Spektr-type spectrum and penetration length) as an indicator
  of expected CT measurement quality in metal–polymer assemblies. A test object (PA12 base with four Ø6 mm PA12 cylinders, surrounded by hollow 6061 Al or AISI 1040 steel
  cylinders sized to give I/I0 = 0.08, 0.16, 0.24, 0.48) was simulated and scanned; CNR and dimensional deviations of the polymer features were compared.
- concepts: relative intensity / transmission I/I0 as penetration criterion; average energy Eav; penetration length; minimum-transmission threshold; CNR; metal-induced noise and scatter;
  multi-material surface determination.
- inputs/outputs: material, thickness, spectrum → I/I0; CT scans → CNR and dimensional deviation.
- materials/conditions: Al 6061 thicknesses 10–40 mm at 160–190 kV with 1–2 mm Al filter; steel 2–8 mm at 190–195 kV with 0.75–1 mm Cu filter; 47.47 µm voxels;
  225 kV system with W target and 0.4 mm Al inherent filtration (as stated); polymer PA12 (SLS).
- reported-results: Better CNR and smaller deviations correlate with higher I/I0 in simulation and experiment. At the threshold I/I0 ≈ 0.16 (taken from Villarraga-Gómez et al. 2020)
  deviations of the polymer features were up to about 3 times larger than at a slightly lower attenuation (about 33 % more transmission).
  Equal I/I0 does not give equal quality across materials: steel produced more noise (attributed to scatter) than aluminium at the same I/I0.
- stated-limitations: Two metals, one polymer, one system; simulation models do not fully capture scatter and noise.
- follow-up: Villarraga-Gómez, Körner, Leach & Smith (2020) Amplitude-wavelength maps for X-ray CT systems, Precis. Eng. 64:228–242, doi:10.1016/j.precisioneng.2020.03.005 (source of the I/I0 threshold);
  doi:10.1016/j.cirpj.2024.08.003 (material density effect in metal–polymer parts, CC-BY-NC-ND, Elsevier); ref [36] earlier study by the same group.

## Attenuation and interaction data (continued)

### xray-transition-energies_deslattes_2005
- cite: Deslattes, R.D.; Kessler, E.G. Jr.; Indelicato, P.; de Billy, L.; Lindroth, E.; Anton, J.; Coursey, J.S.; Schwab, D.J.; Chang, J.; Sukumar, R.; Olsen, K.; Dragoset, R.A. (2005). X-ray Transition Energies Database, NIST Standard Reference Database 128 (data last updated September 2005). doi:10.18434/T4859Z. Published as Deslattes et al. (2003) X-ray transition energies: new approach to a comprehensive evaluation. Rev. Mod. Phys. 75:35–99.
- lang: en
- type: web (reference database)
- tier: T1
- copyright: PD (NIST SRD; several co-authors are not federal employees, but the database is NIST-published) — the Rev. Mod. Phys. paper was not read
- read-copy: https://www.nist.gov/pml/x-ray-transition-energies-database (local: library/xray-transition-energies_deslattes_2005.html and .txt)
- found: 2026-11-08 snowball from xcom-photon-cross-sections_berger_2010 (NIST PML data family)
- areas: P0-08, P1-01
- summary: Energies of K transitions (K shell to n = 2–4) and L transitions (L1–L3 to n = 3–4) for Z = 10–100, with experimental values on an SI-consistent scale
  (1998 CODATA constants) and theoretical (relativistic) values for all transitions; also experimental absorption-edge energies (direct, combined, vapour).
  Relevance: characteristic lines of tube targets (W, Mo, Cu, Ag, Rh) and fluorescence of sample elements; edge positions used in spectral and dual-energy work.
- concepts: Kα1, Kα2, Kβ, Lα, Lβ lines (Siegbahn and IUPAC notation); absorption edges; theoretical versus experimental transition energies.
- inputs/outputs: element, transition or energy range → energies (eV) with uncertainties.
- stated-limitations: Shell coverage limited to the listed transitions.
- follow-up: doi:10.1103/RevModPhys.75.35 (likely PW).

## Penetration limits: thick and dense parts, high-energy (MeV) CT

### high-energy-ct-heavy-section-blocks_house_1996
- cite: House, M.B.; Ross, D.M.; Janucik, F.X.; Friedman, W.D.; Yancey, R.N. (1996). Visualization of flaws within heavy section ultrasonic test blocks using high energy computed tomography. Knolls Atomic Power Laboratory report KAPL-P-000042 (K96028), conference paper CONF-960534. OSTI 296771.
- lang: en
- type: report (conference paper)
- tier: T2
- copyright: PD (US DOE laboratory report, OSTI full text)
- read-copy: https://www.osti.gov/servlets/purl/296771 (scanned; local: library/high-energy-ct-heavy-section-blocks_house_1996.pdf, .ocr.pdf and .txt)
- found: 2026-11-08 OSTI API title="high energy computed tomography"
- areas: P0-08, P0-10, P1-14
- summary: Feasibility of 9 MeV linac CT for detecting planar and volumetric flaws in clad carbon-steel (A533) pressure-vessel mock-up blocks,
  compared with contact ultrasonic testing, intended flaw geometry and serial metallography; 3D isosurface visualisation of flaws.
  States that CT had been extended to steel components up to about 11 inches (≈ 280 mm) maximum radiographic chord length using a linac.
- concepts: high-energy (MeV) bremsstrahlung CT; linac source; maximum radiographic chord length; planar versus volumetric flaw contrast; detection confidence from feature-size-versus-contrast curves (ASTM E1570).
- materials/conditions: five A533 steel blocks (up to 20 × 8 × 8 in and 20 × 6 × 10.5 in); 9 MeV linac; 0.06 in (≈ 1.5 mm) source spot; 9.2 ft source-to-detector distance;
  0.04 in (≈ 1 mm) slice thickness and detector aperture (fan-beam CT).
- reported-results: All planar and volumetric flaws in blocks 1–4 detected; in block 5 two volumetric and three planar flaws found, two planar cracks of about 0.45 × 0.15 in missed;
  planar flaws detected at 75 % confidence and volumetric flaws above 99 % (as stated); planar flaws (cracks, lack of fusion) harder to image due to small volume.
- stated-limitations: Reconstruction with a proprietary FBP of the CT system supplier (recorded only as a fact); flaw heights picked visually.
- follow-up: ASTM E1570 (CT examination practice, P0-07); Wright Laboratory report WL-TR-93-4016 (1994).

## Detector physics and image-quality parameters

### digital-radiography-minimum-requirements_ewert_2014
- cite: Ewert, U.; Zscherpel, U. (2014, year inferred from content). Minimum Requirements for Digital Radiography Equipment and Measurement Procedures by Different Industries and Standard Organizations. Conference paper, NDT.net open-access database id 16708 (probably 11th ECNDT, Prague 2014).
- lang: en
- type: conference
- tier: T2
- copyright: FR (BAM repository copy; no licence statement in the PDF)
- read-copy: https://opus4.kobv.de/opus4-bam/files/32308/460_Ewert.pdf (BAM institutional repository; local: library/digital-radiography-minimum-requirements_ewert_2014.pdf and .txt)
- found: 2026-11-08 WebSearch "Ewert Zscherpel digital detector arrays basic spatial resolution normalized SNR contrast sensitivity BAM opus pdf"
- areas: P0-08, P0-07
- summary: Compares ISO, CEN, ASTM and ASME rules for digital radiography with computed radiography (imaging plates) and digital detector arrays (DDAs),
  and states that only three parameters are essential for achievable contrast sensitivity: basic spatial resolution of the image (SRb_image), SNR, and specific contrast μeff.
  Explains the equivalent penetrameter sensitivity (EPS) of hole-type IQIs, the normalised SNR (SNRN = SNR scaled by basic spatial resolution), detector efficiency and
  the ISO 17636-2 compensation principles. Transfer note: the same detector parameters (SRb, SNRN, efficiency, lag) characterise the projection detector of a CT system.
- concepts: SRb_detector as effective pixel size; total unsharpness U_T = 2·SRb_image; geometric unsharpness from focal spot and distances; duplex-wire IQI; EPS;
  contrast sensitivity CS = 100/CNR on a 5 % step; SNRN; detector efficiency (SNRN at 1 mGy, 220 kV, 8 mm Cu per ASTM E2597); achievable SNRN; compensation principles I–III;
  CR system classes (ISO 16371-1, ASTM E2446); thickness contrast sensitivity improving about with 1/√(material thickness).
- reported-results: As stated: film contrast sensitivity about 0.5–10 % of thickness depending on IQI and thickness; film unsharpness about 10–30 µm at 100–300 keV;
  CR SRb_detector 40–160 µm, DDA 80–400 µm; ISO 17636-2 requires SRb_detector of 40–400 µm depending on material thickness without magnification;
  CR systems on the market exceed SNRN 130.
- stated-limitations: Comparison of standards as of about 2014; ISO 17636-2 has since been revised (2022).
- follow-up: Ewert et al. (2010) New compensation principles, Materials Evaluation 68(2):163–168; BAM opus 26697 (concepts for image quality in digital radiology, 2016);
  BAM opus 47348 (ECNDT 2018: prediction of IQI visibility from SRb and CNR); ASTM E2597, E2698, E2446, E746, E1025, E747.

## Focal spot, unsharpness and system characterisation

### focal-spot-structured-targets_ewert_2021
- cite: Ewert, U.; Jaenisch, G.-R.; Schumacher, D.; Zscherpel, U.; Deresch, A.; Bircher, B.; Meli, F. (2021). Schnelle Messung und tomographische Rekonstruktion von Brennflecken < 5 µm durch Aufnahmen strukturierter Prüfkörper. DGZfP-Jahrestagung 2021 (poster).
- title-orig: Schnelle Messung und tomographische Rekonstruktion von Brennflecken < 5 µm durch Aufnahmen strukturierter Prüfkörper (English: Fast measurement and tomographic reconstruction of focal spots below 5 µm from images of structured test objects)
- lang: de
- type: conference (poster abstract)
- tier: T2
- copyright: OL:CC-BY-ND-4.0
- read-copy: https://opus4.kobv.de/opus4-bam/files/52669/P15.pdf (BAM repository; local: library/focal-spot-structured-targets_ewert_2021.pdf and .txt)
- found: 2026-11-08 WebSearch "site:opus4.kobv.de opus4-bam computed tomography focal spot unsharpness scattered radiation pdf"
- areas: P0-08, P0-09, P0-07
- summary: Work from the EMPIR project NanoXSpot (focal spots down to 100 nm). The pinhole method (EN 12543-2, ASTM E1165-20) does not suit micro-focus tubes because pinholes
  below 10 µm are hard to make and exposures are long. The poster reconstructs the 2D focal spot intensity distribution tomographically from the direction-dependent
  edge unsharpness of a pinhole image or from the stripe unsharpness of a Siemens-star image (a sinogram is derived and reconstructed), and compares the result
  with edge and pinhole methods, CNR and measuring time. Calibrated structured targets (JIMA line-group target, a high-contrast line-group target, a NanoXSpot target)
  are a prerequisite for traceable resolution and spot-size determination.
- concepts: Brennfleck (focal spot); Kantenunschärfe (edge unsharpness); Lochkamera (pinhole camera); Siemensstern (Siemens star); Strichgruppen-Prüfkörper (line-group target);
  focal spot classes: macro ≥ 1 mm, mini 0.1–1 mm, micro 1–100 µm, nano < 1 µm; single-shot focal-spot CT.
- reported-results: Table as stated: standards exist for macro focus (EN 12543-2:2021, ASTM E1165-20), micro focus above 5 µm (EN 12543-5, ASTM E2903-18), none below 5 µm;
  example reconstructed spot of 1.2 µm FWHM from a 240 µm × 240 µm Siemens-star image.
- stated-limitations: Poster; quantitative comparison results not given in the two pages.
- follow-up: EMPIR 19ENG? NanoXSpot project https://www.ptb.de/empir2019/nanoxspot/home/ (publishable summary, likely free); Ewert et al. DIR 2019 Tu.2.A.1 (line-group evaluation);
  iso-32543-focal-spot-series_iso_2026 (successor of EN 12543-2/-4/-5).

### ctsimu2-realistic-simulation_reuter_2023
- cite: Reuter, T.; Borges de Oliveira, F.; Abt, C.; Ballach, F.; Bartscher, M.; Bellon, C.; Dennerlein, F.; Fuchs, P.; Günnewig, O.; Hausotte, T.; Hess, J.; Kasperl, S.; Maass, N.; Kimmig, W.; Schielein, R.; von Schmid, M.; Suppes, A.; Wagner, G.; Watzl, C.; Wohlgemuth, F. (2023). Introduction to "Realistic Simulation of real CT systems with a basic-qualified Simulation Software — CTSimU2". 12th Conference on Industrial Computed Tomography (iCT 2023), Fürth. NDT.net id 27715.
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: https://opus4.kobv.de/opus4-bam/files/58920/Reuter-CTSimU2-RealisticSimulation-iCT2023.pdf (BAM repository; local: library/ctsimu2-realistic-simulation_reuter_2023.pdf and .txt)
- found: 2026-11-08 WebSearch "site:opus4.kobv.de opus4-bam computed tomography focal spot unsharpness scattered radiation pdf"
- areas: P0-08, P1-01, P1-17, P0-07
- summary: Introduces the CTSimU2 project (follow-up of CTSimU 2019–2022, which produced a draft VDI/VDE 2630 part on qualifying radiographic simulation software).
  Goal: a toolbox to characterise a specific real CT system and build its digital replica, plus tests showing whether the replica is good enough for simulation-based
  measurement uncertainty. Groups the physical effects to characterise by component: system geometry, detector, X-ray source.
- concepts: digital twin of a CT system; characterisation methods per effect: geometry (PTB Invar hole-grid plate, METAS Zerodur multi-sphere standard),
  detector unsharpness (duplex wire per ISO 19232-5 / ASTM E2597, placed near the detector, tilted 2–5°, interpolated basic spatial resolution),
  focal spot (pinhole camera per ASTM E1165 / EN 12543-2; JIMA line-pattern mask, spot size taken where contrast is 2/3), combined focal spot and detector unsharpness
  (MTF of a profile across a 3°-inclined tungsten edge to limit aliasing); JSON scenario description from CTSimU.
- reported-results: Earlier CTSimU comparison of replicas with real systems is stated to show that realistic simulation needs low-uncertainty parameters, a standard characterisation method and a replica test.
- stated-limitations: Project introduction; no quantitative results.
- implementations-mentioned: simulation packages named only as existing (aRTist, Scorpius XLab, SimCT, in-house codes); CTSimU JSON scenario format.
- follow-up: Bircher et al. (CT geometry from multi-sphere standard); Hiller et al. (system characterisation); Ferrucci et al.; Binder et al.; CTSimU references [2–6]; VDI/VDE 2630 drafts (P0-07).

### focal-spot-circular-edge-traceable_bircher_2022
- cite: Bircher, B.A.; Meli, F.; Küng, A.; Sofiienko, A. (2022). Traceable x-ray focal spot reconstruction by circular edge analysis: from sub-microfocus to mesofocus. Measurement Science and Technology 33(7):074005. doi:10.1088/1361-6501/ac6225
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY (per OpenAlex; IOP PDF returned a captcha → BW)
- read-copy: abstract only (OpenAlex metadata)
- found: 2026-11-08 snowball from focal-spot-structured-targets_ewert_2021 (NanoXSpot publications page https://www.ptb.de/empir2019/nanoxspot/information-communication/publications/)
- areas: P0-08, P0-09, P0-07
- summary: NMI (METAS) method mapping the 2D focal spot intensity distribution from radial edge profiles of a circular aperture, reconstructed by filtered back projection,
  for spots from 0.1 µm to above 50 µm, with emphasis on traceability and influence factors (image noise, aperture geometry). Validated for 0.3–200 µm against
  JIMA line-pair gauges (1–10 µm), electron-beam characterisation (0.3–1 µm) and pinhole imaging (50–200 µm).
- concepts: focal spot size and shape as figure of merit; anisotropic blur from irregular spots; spot size set by electron-beam diameter and electron–target interactions;
  drift from target wear and electron optics; edge penetration of a finite-thickness aperture; sub-microfocus, microfocus, mesofocus.
- reported-results: Good agreement with the complementary methods (as stated); edge penetration through the finite gauge thickness verified as a limitation;
  pinhole imaging stated to be limited to spots larger than about 50 µm.
- stated-limitations: Gauge thickness and aperture diameter constrain accuracy; recommendations for improved gauge geometry derived.
- follow-up: Ewert et al. DIR 2019 Tu.2.A.1 (https://www.dir2019.com/portals/dir2019/bb/Tu.2.A.1.pdf); NanoXSpot publishable summary.

### detector-unsharpness-two-component_zscherpel_2003
- cite: Zscherpel, U.; Osterloh, K.; Ewert, U. (2003). Unsharpness characteristics of digital detectors for industrial radiographic imaging. Conference contribution (BAM), indexed in INIS vol. 35 no. 1, record p2req-7tk13.
- lang: en
- type: conference
- tier: T2
- copyright: unknown (only the INIS metadata record and abstract were read; no full text attached)
- read-copy: https://inis.iaea.org/api/records/p2req-7tk13 (abstract)
- found: 2026-11-08 WebSearch "site:opus4.kobv.de opus4-bam computed tomography focal spot unsharpness scattered radiation pdf" (INIS hit)
- areas: P0-08, P1-01, P1-04
- summary: Edge response functions of imaging plates and flat-panel detectors measured as a function of radiation energy show two superposed unsharpness components:
  a short-range one (dominating line-pair and duplex-wire resolution) and a long-range one that spreads signal over larger distances and affects the MTF at low spatial
  frequencies. The long-range component is stated to be a major cause of distortions in 3D CT. Additional unsharpness from radiation scattered in material adjacent to the
  detector layer (flat-panel casings, cassettes) is measured via MTF and edge response.
- concepts: energy-dependent detector unsharpness; edge response function (ERF); MTF low-frequency drop; long-range detector blur ("detector glare"); detector-internal and housing scatter.
- stated-limitations: Abstract only.

### off-focal-radiation-dimensional-ct_flay_2020
- cite: Flay, N.; Brown, S.; Sun, W.; Blumensath, T.; Su, R. (2020). Effects of off-focal radiation on dimensional measurements in industrial cone-beam micro-focus X-ray computed tomography systems. Precision Engineering 66:472–481. doi:10.1016/j.precisioneng.2020.08.014
- lang: en
- type: journal
- tier: T1
- copyright: FR (author copy in the Nottingham repository; bot challenge → BW)
- read-copy: none (no abstract in OpenAlex)
- found: 2026-11-08 OpenAlex "scattered radiation industrial cone beam computed tomography" (OA filter)
- areas: P0-08, P1-04
- summary: By title: off-focal (extra-focal, secondary) radiation produced outside the primary focal spot of micro-focus tubes and its effect on CT dimensional measurements. Not read.
- follow-up: MANUAL_DOWNLOADS candidate https://nottingham-repository.worktribe.com/file/5033225/1/2020-9%20Nadia%20PE%20Off-focal%20Radiation

## Standards: detector and focal spot (ASTM; § 8.2; PW)

### astm-e2597-dda-characterization_astm_2022
- cite: ASTM E2597/E2597M-22 Standard Practice for Manufacturing Characterization of Digital Detector Arrays (current; earlier editions 2007, 2014)
- copyright: PW
- scope: Evaluation of digital detector arrays (DDAs) so that one common standard allows quantitative comparison of detectors for NDT; results to be based on at least three
  detectors of a model. Items evaluated include interpolated basic spatial resolution (iSRb_detector), efficiency (normalised SNR per dose; per digital-radiography-minimum-requirements_ewert_2014
  measured at 220 kV with 8 mm Cu prefilter), contrast sensitivity, specific material thickness range, image lag and burn-in, and bad pixels; the 2007 edition also listed internal scatter radiation (from search snippets of store and catalogue pages).
- governs: Detector characterisation: resolution, noise/efficiency, lag (afterglow), burn-in (ghosting), bad pixels, detector-internal scatter — inputs to detector models and to the confidence of projection data.
- related: ASTM E2737 (DDA performance monitoring), ASTM E2698 (radiographic examination with DDAs), ASTM E2446 (CR classification), ISO 17636-2, iso-19232-5-duplex-wire-unsharpness_iso_2018 (none checked except as noted).
- source-of-info: https://store.astm.org/e2597_e2597m-22.html (search snippet; page not fetched), https://eshop.normservis.sk/norma/astm-e2597-e2597m-22-1.1.2022.html
- purchase: ASTM store; price not checked.

### astm-e1165-e2903-focal-spot_astm_2020
- cite: ASTM E1165-20 Standard Test Method for Measurement of Focal Spots of Industrial X-Ray Tubes by Pinhole Imaging (current); ASTM E2903-18 (reapproved 2024) Standard Test Method for Measurement of the Effective Focal Spot Size of Mini and Micro Focus X-ray Tubes (current)
- copyright: PW
- scope: E1165-20: effective size of standard and mini focal spots from 100 µm to several mm for sources up to 600 kV by pinhole imaging (down to 50 µm with less precision);
  Annex A gives an alternative plaque-hole IQI edge method; smaller spots are referred to E2903. E2903-18: effective focal spot dimensions of 5–300 µm for systems up to 225 kV
  from radiographs of edges; based on EN 12543-5 (scope text from search snippets of the ASTM store and the iTeh sample).
- governs: Focal spot size, an input to geometric unsharpness and blur models.
- related: iso-32543-focal-spot-series_iso_2026 (ISO successors of EN 12543-2/-4/-5); en-12543-focal-spot-scanning-slit_cen_1999; focal-spot-circular-edge-traceable_bircher_2022.
- source-of-info: https://store.astm.org/e1165-20.html, https://store.astm.org/e2903-18.html, iTeh sample https://cdn.standards.iteh.ai/samples/108184/33c022a53e2d445181590ae1304ea705/ASTM-E1165-20.pdf (not downloaded)
- purchase: ASTM store / ANSI webstore; prices not checked (ANSI webstore is bot-walled per § 5.1).

## Dual- and multi-energy material discrimination (effective atomic number)

### multi-energy-radiography-theory_naydenov_2005
- cite: Naydenov, S.V.; Ryzhikov, V.D.; Smith, C.F.; Wood, D. (2005). Multi-Energy Radiography Against Terrorism. Theory and Experiments. arXiv:physics/0504170.
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv assumed licence 1991–2003 terms)
- read-copy: https://arxiv.org/pdf/physics/0504170v2 (preprint; local: library/multi-energy-radiography-theory_naydenov_2005.pdf and .txt)
- found: 2026-11-08 arXiv API abs:"effective atomic number" AND abs:"dual-energy"
- areas: P0-08, P1-15, P1-14
- summary: Theory and experiments for multi-energy (dual and triple) radiography, where transmitted radiation is detected in separate energy channels to estimate effective atomic number Zeff
  independently of density and thickness, using a "radiography reflex" quantity built from the channel signals. Discusses which interaction pair dominates in which energy window
  (photoeffect and Compton at tens to hundreds of keV; Compton and pair production at a few MeV), and scintillator pairs (ZnSe(Te), CsI(Tl), CdWO4) for low/high-energy detectors.
  Transfer note: developed for luggage inspection; the material-discrimination physics applies to industrial multi-material objects.
- concepts: multi-energy radiography; effective atomic number Zeff; energy channels; photoelectric/Compton and Compton/pair-production regimes; sandwich detectors; scintillator choice (Zeff, light yield).
- reported-results: Dual-energy radiography stated to determine Zeff with accuracy of up to 80–90 %; agreement between theory and experiment within 10 % (as stated); example energy pairs in experiments
  (effective energies around 62/127 keV and 95/127 keV, as read from figure captions); scintillator thicknesses 0.6 mm ZnSe(Te) and 4 mm CsI(Tl) stated as optimal for their set-up.
- stated-limitations: Conference-style preprint; accuracy figures are not tied to a defined uncertainty model.
- follow-up: arXiv:0810.0583 (spectrometric dual-energy radiography with reference samples); Alvarez & Macovski (1976) basis decomposition; arXiv:2204.00096 and 2308.01290 (electron density and Zeff reconstruction, P1 leads).

## Metal and high-density effects

### metal-artifacts-characterization_park_2014
- cite: Park, H.S.; Choi, J.K.; Seo, J.K. (2014). Characterization of Metal Artifacts in X-ray Computed Tomography. arXiv:1406.0318 (published 2017 in Communications on Pure and Applied Mathematics 70(11):2191–2217, per later citing work; not verified).
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv non-exclusive distribution licence)
- read-copy: https://arxiv.org/pdf/1406.0318v1 (preprint; local: library/metal-artifacts-characterization_park_2014.pdf and .txt)
- found: 2026-11-08 arXiv API all:"characterization of metal artifacts" (lead from beam-hardening-streaks-analysis_katsevich_2025 ref [22])
- areas: P0-08, P1-04
- summary: Characterises metal streak artefacts with wavefront sets: with a metal region whose attenuation varies (approximately linearly) with energy over a narrow spectrum,
  the measured sinogram is no longer the Radon transform of an image and FBP produces streaks determined by the boundary geometry of the metal region.
  Streaks appear only when the wavefront set of the Radon transform of the metal's characteristic function does not contain that of its square; a sufficient
  condition for the absence of streaks is given (e.g. related to the convexity/shape of metal regions). Transfer note: motivated by dental/medical implants; purely mathematical and applies to metal in industrial parts.
- concepts: metal streak artefacts; forward-model mismatch; wavefront set; microlocal analysis; narrow-spectrum linearised energy dependence of metal attenuation; boundary geometry (flat or concave edges, multiple metal regions).
- stated-limitations: Ignores noise, scatter and photon starvation; narrow-spectrum approximation.
- follow-up: beam-hardening-streaks-analysis_katsevich_2025 and beam-hardening-microlocal-cone-beam_webber_2026 (generalisations).

## Theses and course reports recorded by citation only (access blocked)

### scatter-beam-hardening-ct-metrology_lifton_2015
- cite: Lifton, J.J. (2015). The influence of scatter and beam hardening in X-ray computed tomography for dimensional metrology. PhD thesis, University of Southampton. ePrints Soton 378342.
- lang: en
- type: thesis-phd
- tier: T2
- copyright: FR (institutional repository; OpenAlex lists a licence, not verified)
- read-copy: none — https://eprints.soton.ac.uk/378342/1/Thesis%2520Joseph%2520Lifton%2520Final.pdf returned a bot check (BW)
- found: 2026-11-08 OpenAlex "industrial computed tomography dimensional metrology influence factors review"
- areas: P0-08, P1-04, P1-07
- summary: By title and citing works: doctoral study of how scatter and beam hardening affect CT dimensional measurements; the step-wedge spectrum-estimation and
  multi-material linearisation procedure used in beam-hardening-correction-accuracies_deshmukh_2025 and cited in beam-hardening-correction-methods-review_ahmed_2018 comes from this author.
- follow-up: MANUAL_DOWNLOADS candidate (free thesis).

### introduction-computed-tomography_cantatore_2011
- cite: Cantatore, A.; Müller, P. (2011). Introduction to computed tomography. DTU Mechanical Engineering, Kgs. Lyngby (course report, March 2011).
- lang: en
- type: course
- tier: T3
- copyright: FR (DTU Orbit publisher PDF)
- read-copy: none — https://orbit.dtu.dk/files/51297792/Introduction_to_CT.pdf returned a Cloudflare challenge (BW); Scribd and core.ac.uk copies not used
- found: 2026-11-08 WebSearch "Cantatore Müller Introduction to computed tomography DTU 2011 pdf orbit"
- areas: P0-08, P0-07
- summary: Introductory report on CT for metrology (history, principles, artefact classes); its artefact classification (beam hardening, scatter, geometric, metal, ring) is cited in beam-hardening-correction-methods-review_ahmed_2018. Not read.
- follow-up: MANUAL_DOWNLOADS candidate.

### ct-measurement-deviations-spatial-resolution_trapp_2022
- cite: Trapp, P. (2022). Reduction of Measurement Deviations and Spatial Resolution Optimization in CT. Doctoral dissertation, Heidelberg University (volltextserver 32035).
- lang: en
- type: thesis-phd
- tier: T2
- copyright: FR
- read-copy: none — archiv.ub.uni-heidelberg.de returned an Anubis bot check (BW)
- found: 2026-11-08 WebSearch "dissertation scattered radiation industrial cone-beam computed tomography metal parts pdf"
- areas: P0-08, P1-04
- summary: From the search snippet only: covers systematic measurement deviations from scattered radiation in industrial cone-beam CT and spatial-resolution optimisation. Not read;
  must be screened for restricted methods (§ 4.2) before use, as two other scatter theses in this pass were excluded for that reason.
- follow-up: MANUAL_DOWNLOADS candidate (human screening).

## Scatter, detector glare and noise (snowball pass 2026-11-09)

### anti-scatter-grid-industrial-xct_lifton_2025
- cite: Lifton, J.J.; Tan, Z.J.; Filemon, C. (2025). Performance of a focused 2D anti-scatter grid for industrial X-ray computed tomography. Journal of X-Ray Science and Technology 33(3). doi:10.1177/08953996251325072
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-4.0 (PMC copy licence statement; OpenAlex lists CC-BY for the publisher version; SAGE PDF returned 403 → BW)
- read-copy: NCBI efetch db=pmc id=13172390 (publisher version XML; local: library/anti-scatter-grid-industrial-xct_lifton_2025.xml and .txt)
- found: 2026-11-09 OpenAlex "scatter to primary ratio industrial X-ray computed tomography metal" (snowball on the Lifton 2015 thesis lead)
- areas: P0-08, P1-04
- summary: Scatter in cone-beam CT of dense metal parts at 450 kV; Compton scattering dominates at these energies and degrades contrast, causes cupping and streaks and blurs edges.
  An additively manufactured tungsten 2D focused grid (septa 0.1 mm, pitch 2 mm, height 30 mm, ratio 15:1) is placed before a 0.2 mm-pixel flat panel.
  Signal in the shadow of the 30 mm-thick grid frame is not zero; the authors attribute it to veiling glare (optical-photon spread in the scintillator) and find it linear in the unblocked signal.
  Detected signal is modelled as primary + object/cabinet scatter + detector glare; a second scan with the grid gives a primary estimate (concept only, for P1-04).
- concepts: primary vs scattered radiation; Compton dominance at high kV; scatter-induced cupping, streaks and contrast loss; fan-beam collimation vs cone-beam; air-gap method; anti-scatter grid (1D, 2D, focused; grid ratio; septa);
  veiling glare (detector glare) as a separate additive signal; CNR; edge response and line spread function width as sharpness measure; Compton scatter raises with object density and energy.
- inputs/outputs: two projection sets (with and without grid) → scatter + glare estimate → corrected projections; CNR and LSF width before/after.
- materials/conditions: CoCr stepped cylinder (outer 15 and 20 mm, inner 10 mm), IN718 part with internal channels; 400–430 kV, 200–225 µA, 4 mm Sn filter, 1.4 s exposure, 115–140 µm voxels; 450 kV W-target cone-beam system, 400 × 400 mm detector (as stated).
- reported-results: CNR rose by 14.5 % (CoCr) and 61.5 % (IN718); LSF σ fell from 2.15 to 2.02 px (outer edge) and 2.66 to 2.21 px (inner edge). Noise (σ) of material grey values also rose after scatter removal.
  Cupping became more visible after scatter removal (scatter and beam hardening interact). Authors state 225–300 kV micro-focus systems penetrate only a few millimetres of steel.
- stated-limitations: Needs an extra scan; grid left in place causes ring artefacts because septa are half a pixel wide; focal-spot drift and rotary-stage homing errors between the two scans can misalign projections.
- follow-up: Schörner (2012) TUM thesis (excluded: ip-restricted, do not chase); Jarry et al. 2006 doi:10.1118/1.2358324 (MC scatter characterisation, medical); Bhatia et al. 2016 NDT&E Int 78:52 (thickness-adapted kernels, P1-04);
  Lazos & Williamson 2012 Med Phys 39:5639 (veiling glare); Liu & Fan 2016 doi:10.1016/j.apradiso.2015.09.003 (grid for MeV flash radiography); Watson et al. 2005 IEEE NSS (MeV grid).

### xray-scatter-defect-detection-pod_andriiashen_2024
- cite: Andriiashen, V.; van Liere, R.; van Leeuwen, T.; Batenburg, K.J. (2024). Quantifying the effect of X-ray scattering for data generation in real-time defect detection. Journal of X-Ray Science and Technology 32(4):1099–1119. doi:10.3233/XST-230389
- lang: en
- type: journal
- tier: T1
- copyright: FR (arXiv non-exclusive distribution licence; publisher version at IOS Press not read)
- read-copy: https://arxiv.org/pdf/2305.12822v2 (preprint; local: library/xray-scatter-defect-detection-pod_andriiashen_2024.pdf and .txt)
- found: 2026-11-09 arXiv abs:"scatter-to-primary"
- areas: P0-08, P1-04, P0-10
- summary: GATE (Geant4) Monte Carlo simulation of cone-beam radiographs of cylinders with ellipsoidal voids in PMMA, aluminium and iron at several tube voltages,
  with and without scatter; neural detectors trained on each set are compared by probability-of-detection curves.
  Gives a physics description of how the scattered-photon distribution changes with material and voltage, and how the scatter-to-primary ratio (SPR) varies across a projection.
- concepts: scatter-to-primary ratio (SPR); Rayleigh vs Compton share; scatter spatial distribution (uniform for low Z, following object shape for high Z); half-value layer (HVL) as material–voltage descriptor;
  Poisson counting statistics (compound Poisson for energy-integrating detectors); detector electronic noise; scintillator blur; anti-scatter grid metrics (contrast improvement factor);
  probability of detection (POD), s90 / s90/95.
- inputs/outputs: object geometry and chemical formula, tube spectrum (xpecgen empirical model), geometry → primary, scatter and SPR images.
- materials/conditions: PMMA at 90 and 150 kV (HVL 27.8 and 31.7 mm), Al at 90, 150, 300 kV (HVL 4.28, 6.25, 17.9 mm), Fe at 300 and 450 kV (HVL 3.85 and 4.6 mm) (as stated);
  SOD 200 mm, SDD 300 mm, 0.3 mm pixels, ideal (fully absorbing) detector, 10⁹ photons per projection; cylinder radii 1–25 mm.
- reported-results: Number of scattered photons rises with voltage and with lower atomic number (as stated); for iron the scatter pattern follows the object shape.
  Scatter changed s90 by under 5 % in most cases; where 1 < SPR < 5 the detection difference reached about 15 % (about 0.4 mm). Defects above about 1.3 mm were reliably detected without scatter in training.
- stated-limitations: Ideal detector (no detector scatter, gain or electronic noise); simple shapes; single geometry.
- implementations-mentioned: GATE / Geant4; xpecgen (empirical tube spectrum generator, lead for P2 and spectrum topic).
- follow-up: ref [27] SPR dependence on field of view, air gap and energy; ref [35] detector-gain-free Poisson model; refs [38–39] detector noise and scintillator blur; xpecgen (Hernández & Boone-type model; P2 lead).

## Metal and multi-material effects (snowball pass 2026-11-09)

### metal-artifacts-attenuation-phase-microct_glinz_2022
- cite: Glinz, J.; Zabler, S.; Kastner, J.; Senck, S. (2022). Metal Artifacts in Attenuation and Phase Contrast X-Ray Microcomputed Tomography: A Comparative Study. Experimental Mechanics 62:837–847. doi:10.1007/s11340-022-00835-9
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s11340-022-00835-9.pdf (publisher version; local: library/metal-artifacts-attenuation-phase-microct_glinz_2022.pdf and .txt)
- found: 2026-11-09 OpenAlex "photon starvation industrial computed tomography minimum transmission" (is_oa)
- areas: P0-08, P0-16, P1-04
- summary: Compares streak artefacts and CNR around four Ø1 mm Ti6Al4V pins in a PA12 block (about 12 × 12 × 25 mm) for attenuation-contrast micro-CT without and with a 0.5 mm Cu pre-filter,
  with and without a metal-artefact-reduction step, against Talbot–Lau grating-interferometer phase-contrast CT.
  Explains streaks and cupping as consequences of the polychromatic spectrum (spectrum mean energy shifts upward along the path; FBP high-pass filter turns inconsistencies into bright/dark streaks).
- concepts: beam hardening; streak and cupping artefacts; hardware pre-filtration trade-off (fewer low-energy photons → less beam hardening but lower photon statistics and CNR); streak index SI (after Cao et al.);
  CNR; minimum transmission; propagation-based edge enhancement visible in attenuation micro-CT (P0-16 lead); grating-interferometer dark-field and phase signals.
- materials/conditions: attenuation scans at 100 kV/120 µA without filter and 150 kV/150 µA with 0.5 mm Cu, 8 µm voxels, 2800 projections; phase-contrast scans at 50 kV with 0.045 mm Cu, 11.4 µm voxels,
  minimum transmission about 7.5 % through the titanium (as stated); reference scan without inserts at 80 kV.
- reported-results: Without pre-filter severe streaks appear between the inserts; 0.5 mm Cu brings the streak index close to that of the insert-free reference but clearly lowers CNR;
  artefacts close to the metal surface were not removed by the software correction; phase-contrast data showed the lowest streaking without correction, at lower spatial resolution (larger source).
- stated-limitations: One specimen geometry and one metal; phase-contrast set-up limited to 50 kV and low energy for titanium; differing voxel sizes between modalities.
- follow-up: Cao et al. streak index (ref [39]); Chabior et al. beam hardening in grating-interferometry CT (ref [19], P0-16); Zanette et al. CNR in phase contrast (P0-16).

### metal-artifacts-transparency-adc-depth_osipov_2023
- cite: Osipov, S.P.; Chakhlov, S.V.; Zhvyrblya, V.Yu.; Sednev, D.A.; Osipov, O.S.; Usachev, E.Yu. (2023). The Nature of Metal Artifacts in X-ray Computed Tomography and Their Reduction by Optimization of Tomography Systems Parameters. Applied Sciences 13(4):2666. doi:10.3390/app13042666
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (MDPI; PDF returned 403 → BW)
- read-copy: abstract only (Crossref and DOAJ metadata)
- found: 2026-11-09 OpenAlex "photon starvation industrial computed tomography minimum transmission" (is_oa)
- areas: P0-08
- summary: Treats metal artefacts as a consequence of radioscopic transparency close to zero (photon starvation), not only beam hardening.
  A parallel-beam simulation model (sinogram generation, filtered back projection) is used to study how the maximum X-ray energy and the detector ADC bit depth change artefact levels.
- concepts: radioscopic transparency (transmission) near zero; ADC bit depth / dynamic range as a limit; maximum tube energy; effective atomic number of inclusions; absorbed energy in the object.
- materials/conditions: Al cylinder Ø200 mm with Ø80 mm central cavity and Ø12 mm inserts, densities 1.5–10 g/cm³, Zeff 13–47; 160 and 225 keV maximum energy (as stated in the abstract).
- reported-results: At 160 keV, raising ADC depth alone did not reduce the artefact level substantially; raising energy to 225 keV together with 24- or 32-bit ADC did;
  160 → 225 keV increased the absorbed energy in the object by 26 % (as stated).
- stated-limitations: Simulation only, parallel-beam geometry (from abstract).
- follow-up: MANUAL_DOWNLOADS candidate (MDPI open access, BW for agents); same group's Russian-language papers (Tomsk Polytechnic) for a language sweep.

## Penetration limits (snowball pass 2026-11-09)

### digital-industrial-radiology-training-guidelines_iaea_2015
- cite: International Atomic Energy Agency (2015). Guidelines on Training, Examination and Certification in Digital Industrial Radiology Testing (RT-D). IAEA Training Course Series No. 60 (IAEA-TCS-60), Vienna. Prepared by U. Ewert.
- lang: en
- type: report
- tier: T2
- copyright: FR (IAEA copyright notice: reproduction or translation needs permission; no restriction on reading or use of the information)
- read-copy: https://www-pub.iaea.org/MTCD/Publications/PDF/TCS-60_web.pdf (publisher version; local: library/digital-industrial-radiology-training-guidelines_iaea_2015.pdf and .txt)
- found: 2026-11-09 WebSearch "IAEA training course series industrial radiography pdf tube voltage maximum thickness steel aluminium exposure chart" (gap: free kV-versus-thickness table)
- areas: P0-08, P0-07, P0-04
- summary: Training and certification syllabus for digital industrial radiology (CR, DDA, CT) with a technical introduction on image quality.
  Its Fig. 12 reproduces the recommended maximum X-ray tube voltage versus penetrated thickness (1–1000 mm, 10–1000 kV, log–log) for four material groups from ISO 17636-1/-2,
  the only freely readable copy of that chart found so far. The text states these maxima are film best practice and that digital detectors can work at higher voltage if SNR is raised.
  It summarises the "compensation principles": lower contrast (higher kV) compensated by higher SNR; higher detector unsharpness compensated by higher SNR.
- concepts: maximum tube voltage versus penetrated thickness by material (Cu/Ni alloys, steel, Ti alloys, Al alloys); CNR per thickness difference = SNR · μeff; perception threshold; SRb (detector and image); total unsharpness
  u_total² = u_detector² + u_geometry²; normalised specific CNR; EPS (equivalent IQI sensitivity); fan-beam (linear detector array) vs cone-beam CT and scatter suppression; structure noise of imaging plates.
- inputs/outputs: material group and penetrated thickness → recommended maximum kV (figure).
- materials/conditions: chart curves for copper/nickel and alloys, steel, titanium and alloys, aluminium and alloys; X-ray devices up to 1000 kV.
- reported-results: Approximate values read from Fig. 12 by eye (log scales; ±10–20 % reading uncertainty): at 1 mm about 125 kV (Cu/Ni), 110 kV (steel), 75 kV (Ti), 40 kV (Al);
  at about 10 mm about 200 / 170 / 110 / 60 kV; the Cu/Ni and steel curves reach 1000 kV at about 80–100 mm; the Al curve reaches about 500 kV at 1000 mm.
  For imaging plates with coarse grain, about 20 % lower kV than the chart is proposed; step-wedge example: 80 → 150 kV cut exposure time to 20 % with DDA at equal IQI visibility.
- stated-limitations: Values are radiographic (single-projection) best-practice limits, not CT-specific; digital detectors permit higher voltages when SNR suffices.
- follow-up: iso-17636-2-digital-radiography-welds_iso_2022 (source of the chart); EN 14784-2; ASTM E1000, E2002, E2445, E2446, E2597, E746, E1025 (designation only);
  Jaenisch, Bellon, Ewert "aRTist" radiographic simulation (ref [13], P2 lead); Ewert & Zscherpel IAEA/RCA lecture scripts (refs [10–11]).

## Source stability, focal spot drift and off-focal radiation (snowball pass 2026-11-09)

### thermal-drift-geometric-errors-ct_deoliveira_2014
- cite: de Oliveira, F.B.; Porath, M.C.; Nardelli, V.C.; Arenhart, F.A.; Donatelli, G.D. (2014). Characterization and Correction of Geometric Errors Induced by Thermal Drift in CT Measurements. Key Engineering Materials 613:327–334. doi:10.4028/www.scientific.net/KEM.613.327
- lang: en
- type: journal
- tier: T2
- copyright: OL:CC-BY (per OpenAlex; scientific.net returned 403 → BW)
- read-copy: abstract only (Crossref metadata)
- found: 2026-11-09 OpenAlex "focal spot drift X-ray source computed tomography thermal" (is_oa)
- areas: P0-08, P0-07, P1-03
- summary: Experimental study of thermal drift during industrial CT scans: cabinet heating and changing ambient conditions move the focal spot and distort the manipulator,
  shifting projections relative to each other and distorting the reconstructed volume. A correction (concept, for P1) re-acquires the first projection at scan end
  and distributes the measured displacement proportionally over the projections.
- concepts: focal-spot position drift; thermal drift of manipulator; projection displacement vector; roundness deviation of a precision sphere as drift indicator.
- reported-results: Roundness deviation measured on a precision sphere was significantly reduced after correction (abstract; no numbers given).
- stated-limitations: Not stated in the abstract; assumes drift grows linearly with time (implied by proportional correction).
- follow-up: MANUAL_DOWNLOADS candidate (CC-BY, BW); Vavřík, Jandejsek, Pichotka (2016) JINST 11:C01029 doi:10.1088/1748-0221/11/01/C01029 (tube spot movement correction in micro-CT, IOP BW);
  X-ray source tracking for focal spot drift, iCT 2020 doi:10.58286/25087 (NDT.net, CC-BY, BW).

### xray-tube-factors-dimensional-ct_flay_2016
- cite: Flay, N. (2016). An investigation of the factors associated with the X-ray tube and their influence on dimensional measurement in micro-focus cone-beam industrial X-ray computed tomography systems. PhD thesis, University of Southampton. https://eprints.soton.ac.uk/414010/
- lang: en
- type: thesis-phd
- tier: T2
- copyright: FR (repository rights field "uos_thesis"; PDF returned a 401 bot check → BW)
- read-copy: none (repository record metadata only)
- found: 2026-11-09 WebSearch "focal spot drift during CT scan dimensional measurement error ..."
- areas: P0-08, P0-07
- summary: Thesis on X-ray tube influences in micro-focus cone-beam CT for dimensional measurement: positional stability (drift) of the focal spot, off-focal radiation,
  focal spot size and shape, including simulation of focal-spot drift and its effect on a reconstructed sphere (as described in the search-result snippet; not read).
- concepts: focal spot drift; off-focal radiation; focal spot size and shape; micro-focus tube.
- follow-up: MANUAL_DOWNLOADS candidate (free thesis, BW); off-focal-radiation-dimensional-ct_flay_2020 (journal paper from the same work); Flay et al. DIR 2015 (NDT.net, BW).

### physical-effects-dimensional-deviations-simulation_yosifov_2026
- cite: Yosifov, M.; Fernandes, T.L.; Zanini, F.; Carmignato, S.; De Beenhouwer, J.; Sijbers, J.; Kastner, J.; Heinzl, C. (2026). Investigating the influence of individual physical effects on dimensional measurement deviations using XCT simulations. Measurement 263:120168. doi:10.1016/j.measurement.2025.120168
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://imec-publications.be/bitstreams/c00499fd-dbad-4ca5-b31d-9e815f889f4a/download (publisher version in the imec repository; local: library/physical-effects-dimensional-deviations-simulation_yosifov_2026.pdf and .txt)
- found: 2026-11-09 WebSearch "focal spot drift during CT scan dimensional measurement error open access pdf repository ..."
- areas: P0-08, P0-07, P0-09, P1-03
- summary: Real and simulated scans of a calibrated aluminium hole plate (56 holes) are compared, switching single physical effects on and off in a CT simulator:
  focal-spot blur (Gaussian), detector MTF, Poisson–Gaussian noise and flat-field ("virtual") gain correction. Hole diameters and distances are compared with CMM reference values
  to attribute dimensional deviations to each effect.
- concepts: Poisson–Gaussian noise model σ_PG = sqrt(σ_G² + I/K) (photon noise plus electronic/dark noise; K depends on gain, integration time, spectrum); focal-spot blur as Gaussian kernel;
  detector MTF; gain (flat-field) correction residuals; simulation-based uncertainty contribution analysis; SSIM, PSNR, Jaccard as data-similarity metrics.
- inputs/outputs: system parameters (tube, detector, geometry, noise parameters) and CAD/surface model → simulated projections → FDK volumes → dimensional deviations per effect.
- materials/conditions: aluminium hole plate; 110 kV, 155 µA, 1 s integration, 2000 × 2000 px detector, SOD 120.43 mm, SDD 1176.83 mm, magnification 9.77, 20.5 µm voxels, 120 and 1000 projections (as stated).
  Beam hardening and scatter were not part of the effect set.
- reported-results: Largest single-effect deviations: gain correction about 0.018 mm and focal-spot blur about 0.016 mm; detector MTF about 0.010 mm; Poisson–Gaussian noise about 0.008 mm (as stated).
  Simulated 1000-projection data reached SSIM 0.9645 against the real scan.
- stated-limitations: Single material and simple geometry; one voxel size; detector-noise model does not capture spatial correlation of real detector noise; results not generalised to multi-material or complex parts.
- implementations-mentioned: SimCT (simulator used); ASTRA Toolbox, aRTist, XSimulation named as alternatives (P2 leads); open_iA (visualisation).
- follow-up: SimCT reference [51]; gain-correction reference [59]; Hiller et al. simulation studies; Orgeldinger et al. [73]; Rossides et al. [77] (hole plates); Tan et al. [55] (beam hardening and measurement accuracy).

### metal-polymer-material-density-xct_gallardo_2024
- cite: Gallardo, D.; Díaz, L.-C.; Zanini, F.; Albajez, J.A.; Carmignato, S.; Yagüe-Fabra, J.A. (2024). On the effect of material density in dimensional evaluations by X-ray computed tomography of metal-polymer multi-material parts. CIRP Journal of Manufacturing Science and Technology 54:1–13. doi:10.1016/j.cirpj.2024.08.003
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://zaguan.unizar.es/record/136442/files/texto_completo.pdf (Universidad de Zaragoza repository copy in publisher layout; local: library/metal-polymer-material-density-xct_gallardo_2024.pdf and .txt)
- found: 2026-11-09 follow-up of metal-polymer-assembly-xct-intensity_gallardo_2025; also in OpenAlex forward citations of Villarraga-Gómez et al. 2020
- areas: P0-08, P0-09, P1-07
- summary: Experimental study of how the amount and density of metal in a metal–polymer assembly affects dimensional and surface-texture measurement of the polymer features.
  Four scenarios on one PETG base (55 × 40 × 17 mm): no metal, steel screws/bolts as inserts, plus 3.85 mm aluminium covering plates, or 2 mm steel covering plates;
  measurands are four precision spheres of different polymers (PP 0.87, PA6.6 1.11, POM 1.37, PTFE 2.16 g/cm³) and FDM inclined ramps; two CT systems.
- concepts: density / attenuation contrast between materials; metal-induced noise and artefacts; surface determination errors near low-density features; scatter from metal; filter choice raising kV;
  form error and Sz as sensitive measurands vs diameters, distances, Sa, Sq as robust measurands.
- materials/conditions: 130–220 kV with 0–0.85 mm Cu on one system (36.02 µm voxels), 140–195 kV with 2 mm Al or 0.75 mm Cu on the other (47.56 µm voxels), 1500 projections (as stated);
  XCT expanded uncertainty 12–13 µm for diameters and distances, 6–7 µm for form error; CMM 2.1–2.6 µm.
- reported-results: Steel coverings produced strong noise and artefacts; ramps could not be extracted in the steel-plate scenario; aluminium had less influence.
  Lower-density polymers were more affected (larger density difference to the metal). Form error and Sz were most affected; diameters, distances, Sa and Sq were more stable.
- stated-limitations: One assembly design and two metals; results tendencies rather than general rules; future work to vary sheet thickness, geometry and metal percentage.
- follow-up: Lifton & Carmignato (2017) Simulating the influence of scatter and beam hardening in dimensional XCT, Meas. Sci. Technol. (ref [10]); ref [23–24] predictive models of achievable accuracy; metal-polymer-assembly-xct-intensity_gallardo_2025 (follow-on study).

## Spectrum estimation from transmission data (snowball pass 2026-11-09)

### xray-spectrum-qde-bezier-estimation_lifton_2021
- cite: Lifton, J.; Malcolm, A. (2021). Estimating the Product of the X-ray Spectrum and Quantum Detection Efficiency of a CT System and Its Application to Beam Hardening Correction. Sensors 21(9):3284. doi:10.3390/s21093284
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: NCBI efetch db=pmc id=8126163 (publisher version XML; local: library/xray-spectrum-qde-bezier-estimation_lifton_2021.xml and .txt)
- found: 2026-11-09 OpenAlex "Lifton Carmignato simulating influence scatter beam hardening dimensional"
- areas: P0-08, P1-04
- summary: Polychromatic transmission −ln(I/I0) = −ln ∫ W(E) exp(−μ(E)t) dE depends on the effective spectrum W(E) = S(E)·η(E), the tube spectrum times detector quantum detection efficiency.
  Direct inversion from step-wedge data is ill-conditioned; the paper parameterises W(E) by a rational Bézier curve (6 control points, 8 free parameters) fitted to attenuation measured through
  known thicknesses of two materials, then checks prediction on a third material. Explains spectrum composition (bremsstrahlung, characteristic lines) and a simple scintillator QDE model.
- concepts: effective spectrum W(E) (spectrum × QDE); QDE η(E) = 1 − exp(−μ_d(E)·t_d) for a CsI scintillator (photodiode quantum efficiency ignored); ill-conditioned spectrum inversion; EM spectrum estimation (Sidky et al., Zhang et al.);
  linearisation; cupping; bremsstrahlung vs characteristic X-rays; step wedge; XCOM attenuation look-up.
- inputs/outputs: transmission through known thicknesses of known materials + XCOM μ(E) → W(E) estimate → predicted attenuation of other materials, linearisation function.
- materials/conditions: simulation with Boone–Seibert W-anode spectrum 10–100 keV in 3 keV bins, 600 µm CsI (4.51 g/cm³); Al and steel 0.1–1 mm; experiment with Al and steel measurements, Ti held out; Al workpiece CT (as stated).
- reported-results: Measured vs estimated attenuation within 5 % for all three materials including held-out titanium; beam hardening correction of the Al workpiece removed cupping and raised CNR from 6.8 to 9.6 (+41 %).
- stated-limitations: Material composition of the object must be known; characteristic lines not the focus; other curve families untested; a per-system database of W(E) at several kV is proposed as future work.
- follow-up: Sidky et al. (2005) spectrum estimation by EM (ref [18]); Zhang et al. (ref [19]); Boone & Seibert 1997 (tasmip-tungsten-spectra-30-140kv_boone_1997); Lifton & Carmignato (2017) scatter and beam hardening simulation (MST).

## Detectors: photon counting, glare, QDE (snowball pass 2026-11-09)

### photon-counting-ct-element-discrimination-cdte_shibuya_2025
- cite: Shibuya, K.; Nakasone, S.; Yoshii, T.; Yunoki, A.; Sakai, H.; Kimura, H.; Fujiwara, T.; Takeuchi, T.; Kawarabayashi, J. (2025). Discriminability of selected periods III–IV elements in photon-counting computed tomography using a pixelated CdTe detector. Scientific Reports 15:42645. doi:10.1038/s41598-025-26812-5
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (as stated in OpenAlex; "OPEN" article)
- read-copy: https://www.nature.com/articles/s41598-025-26812-5.pdf (publisher version; local: library/photon-counting-ct-element-discrimination-cdte_shibuya_2025.pdf and .txt)
- found: 2026-11-09 OpenAlex "photon counting detector industrial computed tomography non-destructive testing" (is_oa) — gap: photon-counting detectors
- areas: P0-08, P1-07
- summary: Industrial photon-counting CT (co-authored by a national metrology institute) of 20 mm cubes of Al, Fe and Cu at 250 kV with a pixelated 1 mm CdTe detector (55 µm pixels, two energy thresholds).
  Because K-edges of Al, Fe and Cu (1.58, 7.11, 8.98 keV) are too low for room-temperature semiconductor detectors, discrimination uses the change of normalised CT value with the upper energy threshold
  (60, 120, 180 keV) instead of K-edge imaging; overlap of Fe and Cu distributions is quantified by the Bhattacharyya coefficient.
- concepts: photon-counting detector (PCD); energy thresholds (lower and second threshold level); K-edge imaging and its limit for light elements; energy-dependent attenuation slope; normalised CT value (Al = 0, air = −1000);
  elemental map from two threshold images; Bhattacharyya coefficient; detector sensitivity falls with higher threshold (more mAs needed for equal counts).
- materials/conditions: 250 kV, 1.0 mm focal spot, 1 mm Cu filter at the port (to protect detector electronics), 0.5–6 mA, equal total counts (~1.2–1.7 × 10⁹ per projection), 180 projections over 360°,
  parallel-beam approximation (source–centre 1555 mm), 2.2 mm reconstruction pixels (as stated).
- reported-results: Single-threshold images left substantial Fe/Cu overlap even at 180 keV; two-threshold maps reduced overlap by about an order of magnitude: B2 = 0.094 (60–120 keV), 0.265 (120–180 keV), 0.085 (60–180 keV).
  The larger slope of μ(E) between 60 and 120 keV than between 120 and 180 keV explains the better 60–120 keV result (as stated).
- stated-limitations: Three metals in simple cube geometry; edge pixels and artefacts not corrected; alloys (Ni, cupronickel, brass) left for future work.
- implementations-mentioned: commercial CdTe Medipix-based detector used (fact only).
- follow-up: refs 33–35 (filters, higher-density subjects); refs 40–48 artefact algorithms for PCCT (P1); Medipix/Timepix literature (CERN thesis-2005-032 lead).

### riveted-joints-xct-challenges_schromm_2024
- cite: Schromm, T.; Beckmann, F.; Moosmann, J.; Berthe, D.; Pfeiffer, F.; Grosse, C. (2024). Challenges in non-destructive X-ray CT testing of riveted joints in the automotive industry. Discover Applied Sciences 6:333. doi:10.1007/s42452-024-05954-7
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s42452-024-05954-7.pdf (publisher version; local: library/riveted-joints-xct-challenges_schromm_2024.pdf and .txt)
- found: 2026-11-09 OpenAlex "photon counting detector industrial computed tomography non-destructive testing" (is_oa)
- areas: P0-08, P0-10
- summary: Analyses why lab CT struggles with steel self-piercing rivets in aluminium sheet: radiodensity and beam hardening, the coupling of focal-spot size to tube power, and acquisition time.
  A 12-scan series at constant 43.5 W (70–290 kV, filters 0.5 mm Cu to 1 mm Cu + 0.5 mm Sn) shows how artefacts fall with voltage and filtration and depend on transmission direction;
  a photon-counting detector scan at 160 kV is compared (a synchrotron comparison in the paper is out of scope here).
  Notes: the paper also compiles a tube market overview from product data, which is not recorded here (§ 4.3).
- concepts: focal-spot size vs power coupling (power-density limit of the anode; rule of thumb P ≈ F, i.e. about 1 W per µm of spot diameter, consistent with 43.5 W at 43.47 µm nominal in the paper);
  anode damage from excessive power density causing extra spectral filtering and spot distortion; penumbra condition F < P/(M − 1) for no spot-induced blur (F spot diameter, P pixel size, M magnification);
  directional dependence of beam-hardening artefacts; nano/micro/meso/macro focus classes; liquid-metal-jet anode (power density concept); photon-counting vs energy-integrating detectors.
- materials/conditions: two Al plates 1.5 mm joined by boron-steel 38B2 half-hollow rivets (Ø5.25 mm shaft, Ø8 mm head); 300 kV micro-focus tube, 200 µm detector pixels, M = 6.67, 30 µm voxels, 1700 projections, 334 ms, 3 averages (as stated).
- reported-results: Scans at 250–290 kV with heavier filtration showed the fewest artefacts in the series; the Al–Al gap and a thin Al foil became visible only at higher kV; residual sheet thickness at the rivet foot was visible at 70 kV in one plane but not another;
  the photon-counting scan at 160 kV gave better quality than the 12-scan series (as stated); authors conclude lab CT does not yet meet in-line testing needs for such joints.
- stated-limitations: One joint type; economic feasibility and in-situ reachability are part of the conclusions.
- follow-up: ref [15] (spot size–power relation); ref [6] (target damage and spectral filtering); Sjölin et al. [9] photon-counting review; Dreier et al. [10] liquid-metal-jet + photon-counting CT.

## Spectrum models (snowball pass 2026-11-09)

### spekpy-web-spectrum-calculations_vorbau_2024
- cite: Vorbau, R.; Poludniowski, G.G. (2024). Technical note: SpekPy Web—online x-ray spectrum calculations using an interface to the SpekPy toolkit. Journal of Applied Clinical Medical Physics 25(3):e14301. doi:10.1002/acm2.14301
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: NCBI efetch db=pmc id=10929988 (publisher version XML; local: library/spekpy-web-spectrum-calculations_vorbau_2024.xml and .txt)
- found: 2026-11-09 follow-up of spekpy-v2-toolkit-spectra_poludniowski_2021 (OpenAlex locations → PMC)
- areas: P0-08, P2
- summary: Describes a web interface and public JSON API around the open-source SpekPy toolkit: tube spectrum from target material, anode angle, tube potential and multi-layer filtration
  (445 materials, Z = 1–92), with HVL, mean and effective energy, and the filter thickness needed for a target HVL or kerma reduction.
  States that SpekPy models only the primary beam leaving the anode (no scatter or fluorescence from filter materials). Medical-physics venue, but the inputs are the same tube and filter metadata an industrial system reports.
- concepts: spectrum from tube metadata (target, anode angle, kV, inherent and added filtration, air path); physics models ("kqp" and others); HVL; mean and effective energy; reference beam qualities (BIPM).
- inputs/outputs: target material, anode angle, kV, filter stack → spectrum table (TSV), HVL, mean/effective energy.
- materials/conditions: test against 15 BIPM tungsten-anode reference beam qualities (25–250 kV) for a 20° W anode with 3.0 mm Be window, filters Al/Cu/Mo plus air 500–1200 mm (as stated).
- reported-results: First HVL within 1.1–3.5 % of BIPM reference values (mean 1.6 %), all estimates lower than reference; 1.4–6.5 s per calculation via the web service.
- stated-limitations: Primary beam only (no scatter or filter fluorescence); kV range depends on physics model and target material (queried via the API).
- implementations-mentioned: SpekPy (Python, open source); SpekPy Web source under GPL-3.0 on request; other spectrum tools named: spektr 3.0 (doi:10.1118/1.4955438, PMC4958109), xpecgen (J. Open Source Softw., Hernández & Fernández 2016), SpekCalc, TASMICS.
- follow-up: Bujila, Omar & Poludniowski (2020) SpekPy validation doi:10.1016/j.ejmp.2020.04.026; Omar, Andreo & Poludniowski (2020) Parts I–II doi:10.1002/mp.14359, 10.1002/mp.14360 (CC-BY, Wiley BW, not in PMC); Fewell & Shuping 1977 measured spectra; spektr 3.0 and xpecgen for P2.

### spektr3-tasmics-toolkit_punnoose_2016
- cite: Punnoose, J.; Xu, J.; Sisniega, A.; Zbijewski, W.; Siewerdsen, J.H. (2016). Technical Note: spektr 3.0—A computational tool for x-ray spectrum modeling and analysis. Medical Physics 43(8):4711–4717. doi:10.1118/1.4955438
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (PMC author manuscript licence statement)
- read-copy: NCBI efetch db=pmc id=4958109 (author manuscript XML; local: library/spektr3-tasmics-toolkit_punnoose_2016.xml and .txt)
- found: 2026-11-09 reference list of spekpy-web-spectrum-calculations_vorbau_2024 (also a seed lead from the TASMIP search)
- areas: P0-08, P2
- summary: Update of a MATLAB spectrum toolkit to use TASMICS (Monte Carlo-based tungsten spectra, defined 20–640 kV) as default instead of TASMIP (measured, 30–140 kV).
  Spectrum is computed from kV, added Al filtration and kV ripple; attenuation of filters uses NIST XCOM values. A tuning function fits added filtration / scale factors so that calculated tube output matches
  measured air kerma (or exposure) per mAs for a particular tube; matching by HVL is named as an alternative.
- concepts: TASMIP vs TASMICS; inherent filtration (1.6 mm Al equivalent in TASMIP); minimally filtered spectra (0.8 mm Be); kV ripple; tube output (mGy/mAs at 100 cm); fluence per air kerma;
  spectrum "tuning" to a specific tube from dosimeter measurements (after Sisniega et al.); μ/ρ for elements and compounds.
- inputs/outputs: kV, added filtration, ripple, optional measured tube output → photon fluence per energy bin (1 keV), air kerma, HVL-type quantities.
- materials/conditions: tungsten anode; toolkit capped at 150 kV for backward compatibility although TASMICS data reach 640 kV (as stated; extension described).
- stated-limitations: 150 kV cap in the released code; tuning by output only (HVL matching would need code changes); developed for diagnostic tubes.
- implementations-mentioned: spektr 3.0 MATLAB code, http://istar.jhu.edu/downloads/ (licence not stated in the paper; check in P2).
- follow-up: tasmics-tungsten-spectra-20-640kv_hernandez_2014; tasmip-microfocus-spectra_sisniega_2014 (tuning approach); Fewell et al. measured spectra.

## High-energy (MeV) CT (snowball pass 2026-11-09)

### mev-cbct-contrast-cupping-hardware_vondeschwanden_2021
- cite: von Deschwanden, C.; Schielein, R.; Plamondon, M.; Hofmann, J.; Flisch, A.; Kasperl, S.; Hanke, R.; Dommann, A. (2021). Hardware based contrast enhancement and cupping reduction in industrial MeV Cone Beam Computed Tomography. Nuclear Instruments and Methods in Physics Research A 994:165044. doi:10.1016/j.nima.2021.165044
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.dora.lib4ri.ch/empa/dload/empa:24429/PDF/view (Empa repository, publisher layout; local: library/mev-cbct-contrast-cupping-hardware_vondeschwanden_2021.pdf and .txt)
- found: 2026-11-09 seed lead (OpenAlex scatter query, 2026-11-08), copy located via OpenAlex locations
- areas: P0-08, P1-04
- summary: Cone-beam CT with a 6 MeV linac and a Gd2O2S:Tb flat panel suffers from strong scatter (single and multiple) and from low, energy-dependent detector conversion efficiency, which together give
  heavy cupping and contrast loss in steel. Filters placed in front of the detector (Pb, Cu, W, combinations) are compared with equal filters at the source on a steel step cylinder (Ø40–220 mm);
  Geant4 simulations give scatter-to-primary spectra versus transmission length and the detector's quantum absorption efficiency (QAE) with each filter.
- concepts: MeV linac CT; fan-beam (collimated line detector) vs cone-beam; scatter-to-primary ratio rising with transmission length, scatter concentrated at lower energies; detector QAE;
  build-up layer (from portal dosimetry); detector-side vs source-side filtration; cupping and contrast metrics; pair production and bremsstrahlung in simulation models.
- materials/conditions: 6 MeV linac, tungsten transmission target, 409.6 × 409.6 mm flat panel with 208 µm Gd2O2S:Tb; steel step cylinder, 20 mm steps, outer diameters 40–220 mm with inner hole;
  1600 projections, 4 frames averaged, FDK reconstruction; filters 2 mm Cu, 5 mm Cu, 2 mm Pb, 1 mm W, Cu + W (as stated).
- reported-results: All detector-side filters improved the reconstructed signal compared with no filter, and more than the same filter at the source; 2 mm Pb gave the largest contrast gain,
  5 mm Cu the strongest cupping reduction; benefit largest at long transmission lengths; Pb most suppresses low-energy detection, 5 mm Cu most raises high-energy detection efficiency (simulation).
  SPR increased with step diameter (as stated).
- stated-limitations: The filter adds blur through scatter in the filter (PSF effect not yet quantified); one material and geometry.
- follow-up: Stritt (2017) PhD thesis ETH Zurich "Assessment and Correction of Image Degradation in MeV Cone Beam CT" (seed lead doi:10.3929/ethz-b-000219410); Stritt et al. (2016) Materials Testing 58(2):122 (German: scatter contributions in high-energy CT);
  Kiunke et al. (2016) NIM B 377:50 (ROSI vs Geant4 at high energy); Jaffray et al. (1995) Med Phys 22:1077 (MeV quantum noise).

### mev-cbct-image-degradation_stritt_2017
- cite: Stritt, C. (2017). Assessment and Correction of Image Degradation in MeV Cone Beam Computed Tomography. Doctoral thesis, ETH Zurich. doi:10.3929/ethz-b-000202042
- lang: en
- type: thesis-phd
- tier: T2
- copyright: FR (ETH Research Collection, open access per OpenAlex; ETH returned 429 and the Empa copy 403 → BW)
- read-copy: none (metadata only)
- found: 2026-11-09 reference [8] of mev-cbct-contrast-cupping-hardware_vondeschwanden_2021
- areas: P0-08, P1-04
- summary: Thesis on which the MeV cone-beam CT filter study is based: assessment of scatter and detector-related image degradation in 6 MeV linac cone-beam CT (from the citing paper; not read).
- concepts: MeV CBCT; scatter contributions; detector quantum absorption efficiency.
- follow-up: MANUAL_DOWNLOADS candidate; Stritt et al. (2016) Materials Testing 58(2):122–126 (title-orig: "Quantitative Untersuchung der Streubeiträge in Hochenergie-Röntgencomputertomografie").

### flat-panel-crosstalk-spatial-resolution_karimi_2022
- cite: Karimi, S.; Townsend, A.; Tringe, J. (2022). Spatial Resolution and Cross-Talk with a Flat Panel. Conference presentation, Lawrence Livermore National Laboratory, LLNL-CONF-839032. OSTI 1884634.
- lang: en
- type: conference (slides)
- tier: T3
- copyright: PD (US DOE laboratory work, OSTI full text; no citation-restriction notice found)
- read-copy: https://www.osti.gov/servlets/purl/1884634 (slides; local: library/flat-panel-crosstalk-spatial-resolution_karimi_2022.pdf and .txt)
- found: 2026-11-09 OSTI API q="cross-talk" flat panel detector CT image quality Karimi (looking for an open copy of doi:10.1109/OJIM.2023.3332342)
- areas: P0-08, P0-09
- summary: Measures and models the MTF of a 450 kV industrial cone-beam CT with a Gd2O2S flat panel (0.2 mm pixels) and two focal spots (0.4 and 1.0 mm) using a 50 µm tungsten wire phantom.
  The first model (source rect, detector rect, reconstruction filter, backprojection) did not match; inter-pixel cross-talk, isolated from the autocovariance of repeated air projections
  (Wiener–Khinchin: noise power spectrum ∝ |H|² for white input), was the missing and dominant blur term.
- concepts: detector cross-talk (X-ray, energy dependent; optical, energy independent); autocovariance / noise power spectrum; wire-phantom MTF; PSF/LSF; focal-spot and pixel apertures as rect–sinc terms;
  log-transform covariance approximation; rings and bands affecting low-frequency MTF.
- materials/conditions: 100–400 kV, filters 2 mm Al or 2 mm Al + 2 mm Cu, wire in acrylic tube empty or water-filled, magnification factor stated as 0.7857 (source-to-centre / source-to-detector), 300 air views (as stated).
- reported-results: Model with cross-talk matched measurement within 5 %; changing focal spot from 0.4 to 1.0 mm changed the MTF by only about 5 %; autocovariance was nearly unchanged across spectra and filling (as stated).
  The follow-on journal paper reports that cross-talk can reduce resolution by over 30 % and noise by about a factor of two, with correlated noise (abstract of doi:10.1109/OJIM.2023.3332342).
- stated-limitations: Low-frequency measurement affected by calibration (rings, bands); X-ray cross-talk expected to change at higher energies; bored-phantom verification pending.
- follow-up: Karimi, Hall, Smith & Tringe (2023) The Impact of Cross-Talk in a Flat Panel Detector on CT Image Quality, IEEE Open J. Instrum. Meas., doi:10.1109/OJIM.2023.3332342 (CC-BY; IEEE PDF 418 → BW).

### xcal-model-based-spectral-calibration_li_2025
- cite: Li, W.; Mohan, K.A.; Sridhar, V.; Liu, X.; Forien, J.-B.; Bendahan, J.; Singh, S.; Buzzard, G.T.; Bouman, C.A. (2025). XCal: model-based approach to X-ray CT spectral calibration. Optics Express. doi:10.1364/OE.566319 (accepted manuscript LLNL-JRNL-871468)
- lang: en
- type: journal
- tier: T1
- copyright: PD (US DOE laboratory accepted manuscript on OSTI with the standard LLNL disclaimer only; the Optica version is open access, licence not checked)
- read-copy: https://www.osti.gov/servlets/purl/2588495 (accepted manuscript; local: library/xcal-model-based-spectral-calibration_li_2025.pdf and .txt)
- found: 2026-11-09 OSTI API q="x-ray spectrum" estimation "computed tomography" transmission measurements (scope addition: spectrum from tube and filter metadata)
- areas: P0-08, P1-04, P2
- summary: The effective spectrum of a CT system (source × filters × detector response) is needed for quantitative reconstruction, but its direct estimation from transmission data is ill-posed.
  XCal models it separably: source spectrum from a pre-computed table over one unknown (target thickness for transmission tubes via Geant4; take-off angle for reflection tubes via SpekPy) interpolated in that parameter;
  filters by Beer–Lambert with unknown material (discrete choice) and thickness; scintillator detector by absorbed-energy efficiency with unknown material and thickness.
  Known user settings (kV, chosen filter) enter directly, so one calibration with known objects at several voltages/filters covers later setting changes.
- concepts: effective spectrum; separable source–filter–detector model; transmission vs reflection anode (target thickness, take-off angle); scintillator energy response via μ and μ_en; multi-energy (multi-kV) calibration improves conditioning;
  joint discrete (materials) and continuous (thicknesses) parameter search; normalised RMSE; pre-processing of measured data (air normalisation, flux correction from an unattenuated "stamp" region, median filter for outliers, deblurring).
- inputs/outputs: calibration scans of known objects at several kV/filters + candidate material lists → estimated source parameter, filter materials and thicknesses, scintillator material and thickness → effective spectrum for any setting.
- materials/conditions: simulations at 50, 100, 150 kV with random Cu/other filters (0–1 mm) and scintillators (1–500 µm), Poisson noise; measured data from a lab micro-CT (cone beam) and from a synchrotron beamline (the synchrotron part is out of scope here).
- reported-results: Simulated mean NRMSE of the normalised effective spectrum 0.00083–0.00168 for XCal vs 0.0165–0.0324 for a baseline method; filter and scintillator materials identified in >93 % of 100 simulated cases;
  in leave-one-material-out cross-validation on measured data, transmission NRMS deviation 0.0303 (lowest of the compared methods) and 100 % scintillator identification (as stated).
- stated-limitations: Source model depends on tables from external simulation software and on candidate material lists; ill-posedness reduced, not removed.
- implementations-mentioned: open-source Python implementation https://github.com/cabouman/xcal (PyTorch-based; licence to be checked in P2); uses Geant4 and SpekPy.
- follow-up: reference methods compared ("BWSC", dictionary-based DictSE; refs in paper) for P1-04; SABER deblurring (ref [47]); spekpy-v2-toolkit-spectra_poludniowski_2021.

### ct-voltage-selection-material-density_ostrowska_2024
- cite: Ostrowska, K.; Sładek, J.A.; Wołkanowski, P.; Dominik, I.; Owczarek, D.; Nykiel, M.; Tomczyk, K.; Stoliński, M. (2024). A New Methodology for Selecting CT Scanning Parameters Depending on the Density of Materials. Materials 17(24):6172. doi:10.3390/ma17246172
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: NCBI efetch db=pmc id=11678745 (publisher version XML; local: library/ct-voltage-selection-material-density_ostrowska_2024.xml and .txt); MDPI and preprints.org copies returned 403
- found: 2026-11-09 WebSearch "maximum penetrable material thickness industrial computed tomography tube voltage steel aluminium table open access paper"
- areas: P0-08, P0-07
- summary: Accredited-laboratory study that builds an empirical curve of minimum tube voltage against material density (samples of similar thickness, so thickness is held roughly constant) on one 180–240 kV-class micro-CT,
  then interpolates it with cubic splines to fill a parameter-selection table. The lower voltage limit was set by keeping the projection grey-value histogram inside a target range;
  the upper limit by the system's tube-power protection. Ring artefacts appeared when the histogram left that range.
- concepts: minimum and maximum tube voltage vs material density; histogram (grey-value) range as exposure criterion; tube head overheating limit for dense materials; cubic-spline interpolation; helium pycnometry for density.
- materials/conditions: 70–220 kV, 300 µA, 100 ms; densities 0.661–8.429 g/cm³; samples of similar thickness (one example 8.575 mm, 4.621 g/cm³) (as stated).
- reported-results: Minimum voltage 70 kV (0.66 g/cm³) rising to about 160 kV (7.63 g/cm³); maximum held at 190 kV; materials above about 8.0 g/cm³ could not be scanned without the tube-protection alarm (as stated);
  plane distances on verification parts within 3.2 µm of CMM values.
- stated-limitations: Thickness dependence not yet included (planned); single system and its histogram criterion; multi-material parts not handled.
- follow-up: Fig. 2 of the paper reproduces a maximum-voltage-vs-thickness plot for Cu, Fe, Ti, Al (likely the ISO 17636 chart; see digital-industrial-radiology-training-guidelines_iaea_2015).

### spectrum-estimation-indirect-transmission_zhao_2015
- cite: Zhao, W.; Niu, K.; Schafer, S.; Royalty, K. (2015). An indirect transmission measurement-based spectrum estimation method for computed tomography. Physics in Medicine and Biology 60(1):339. doi:10.1088/0031-9155/60/1/339
- lang: en
- type: journal
- tier: T1
- copyright: FR (arXiv non-exclusive distribution licence; IOP version not read)
- read-copy: https://arxiv.org/pdf/1503.02047v1 (preprint; local: library/spectrum-estimation-indirect-transmission_zhao_2015.pdf and .txt)
- found: 2026-11-09 OpenAlex "heel effect x-ray tube spectrum industrial computed tomography" (is_oa)
- areas: P0-08, P1-04
- summary: Estimates the effective spectrum of a CT scanner from ordinary projections of a phantom of known materials (no dedicated step wedge): the spectrum is a weighted sum of a few model spectra
  (Geant4 W-target spectra with different Al filtration), and the weights are fitted by minimising the difference between polychromatic forward projections (path lengths from a segmented reconstruction) and measured projections.
  Medical cone-beam setting; the method is purely physical/mathematical and transfers to lab CT with known calibration objects.
- concepts: spectrum estimation as ill-posed inverse problem; model-spectra mixture to reduce degrees of freedom; indirect transmission measurement (segmented phantom path lengths); pile-up limiting direct spectrum measurement
  with energy-resolving detectors at CT flux; Geant4 tube simulation (W target 20°, Be window, Al filters); NRMSE and mean-energy difference as accuracy measures; comparison against SpekCalc.
- inputs/outputs: raw projections of a phantom with known composition + segmented geometry + model spectra → spectrum weights → effective spectrum.
- materials/conditions: water-tank (water + PMMA) numerical phantom from CBCT images, 70 kVp simulation; experimental data on a uniform phantom module (as stated).
- reported-results: Mean-energy difference between true (or SpekCalc reference) and estimated spectra under 0.5 keV for simulation and experiment; robust to the choice of model-spectrum generator (as stated).
- stated-limitations: Experimental ground-truth spectrum unavailable (comparison with vendor-configured SpekCalc spectra); detector response folded into the estimate.
- follow-up: Sidky et al. (2005) EM spectrum estimation; Duan et al. step-wedge methods; xray-spectrum-qde-bezier-estimation_lifton_2021 and xcal-model-based-spectral-calibration_li_2025 (later approaches).

## Photon statistics and optimum transmission (snowball pass 2026-11-09)

### transmission-densitometry-xray-gamma_lassahn_1979
- cite: Lassahn, G.D.; Stephens, A.G.; Taylor, D.J.; Wood, D.B. (1979). X-ray and gamma ray transmission densitometry. Idaho National Engineering Laboratory (EG&G Idaho), CONF-790692-1. 149 pp.
- lang: en
- type: report
- tier: T2
- copyright: PD (US DOE laboratory report, "distribution of this document is unlimited"; scanned, OCR text layer of moderate quality)
- read-copy: https://digital.library.unt.edu/ark:/67531/metadc1111930/m2/1/high_res_d/6060412.pdf (UNT Digital Library copy of the DOE report; local: library/transmission-densitometry-xray-gamma_lassahn_1979.pdf and .txt)
- found: 2026-11-09 OpenAlex "optimal transmission signal to noise ratio x-ray attenuation measurement thickness energy selection" (is_oa) — gap: photon starvation and noise statistics
- areas: P0-08
- summary: Self-contained theory and practice of measuring material density from the attenuation of a few X-ray or gamma beams (applied to two-phase flow in pipes).
  Derives the statistical (Poisson counting) error of an attenuation measurement and shows that for a fixed path length the fractional error is minimised when the path equals two mean free paths
  (μ·x = 2, i.e. transmission e⁻² ≈ 13.5 %); discusses error from container walls, which grows exponentially with their attenuation; lists the assumptions behind Beer–Lambert use
  (narrow beam, negligible small-angle scatter, no beam interaction, no dead time/pile-up, negligible statistics) and the corrections when they fail.
- concepts: Poisson counting statistics (σ = √N); statistical error equation for pulse-counting and current-mode detectors (effective averaging time from electronic filtering); optimum photon energy μ(E)·ρ·x = 2;
  mean free path; build-up and small-angle scatter entering the detector; collimation to limit scatter; dead time (paralysable e^(−N·τ) and non-paralysable corrections); pile-up; scatter correction from spectra (skewed photopeak); detector gain instability and fatigue.
- inputs/outputs: source energy, path length, material attenuation, count rate, averaging time → expected statistical error; design choices for beams and energies.
- materials/conditions: gas–liquid mixtures in pipes; isotopic sources and X-ray tubes; optimum energies about 5–40 keV for a 7.62 cm water path (as stated for the example).
- stated-limitations: Few-beam densitometry, not tomography; examples oriented to water/steam in steel pipes; error equation covers the main (statistical) component only.
- follow-up: report reference 4 (dead-time treatment); later CT noise analyses for the same optimum-transmission argument (e.g. Chesler et al. 1976 doi:10.1118/1.594240, PW).

### scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016
- cite: Bhatia, N. (2016). Scattering correction in cone beam tomography using continuously thickness-adapted kernels. PhD thesis, INSA Lyon (with CEA LIST). HAL tel-01693958; 2016LYSEI092
- lang: en (French summary appended)
- type: thesis-phd
- tier: T2
- copyright: FR (HAL deposit; footer "© N. Bhatia, 2016, INSA Lyon, tous droits réservés"; no restriction on the method stated)
- read-copy: https://theses.hal.science/tel-01693958/document (thesis repository; local: library/scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016.pdf and .txt)
- found: 2026-11-09 HAL API q=scatter AND tomography AND (industrial OR "non-destructive") with file — follow-up of Bhatia et al. 2016 cited in anti-scatter-grid-industrial-xct_lifton_2025
- areas: P0-08, P1-04
- summary: Industrial cone-beam CT at hundreds of kV to 6 MeV has much higher scatter-to-primary ratios than medical CT; scatter comes from the object and, increasingly at high energy, from inside the detector.
  The thesis reviews scatter-reduction and -correction families (air gap, collimation/limited FOV, grids, beam stops, kernels, Monte Carlo), then models scatter as thickness-dependent convolution kernels
  and separates object and detector contributions with a four-Gaussian kernel (concepts recorded for P1-04).
  Physics findings: in the Compton-dominated range, kernels for a given thickness depend on electron density, not atomic number, so equivalent thicknesses can be used across materials;
  the detector PSF is not constant but depends on the spectrum and therefore on the object thickness in front of it; detector scatter was a major part of the total scatter in the cases studied.
- concepts: scatter-to-primary ratio (SPR) and its dependence on field of view, air gap and energy; object vs detector scatter (backscatter from material behind the scintillator, optical spread in the scintillator = glare);
  scatter kernel superposition (SKS); equivalent thickness; electron-density scaling under Compton dominance; spectrum-dependent detector PSF; negative primary estimates at high SPR; collimator-slit validation.
- inputs/outputs: projections + thickness map (from Beer–Lambert or equivalent thickness) + kernel library (Monte Carlo and/or calibration) → scatter estimate → corrected projections.
- materials/conditions: aluminium turbine part, iron gear and hub, aluminium cylinders with air inserts, Al slab with Fe cylinder; 400 kV tube with Gd2O2S/a-Si flat panel (127 µm pixels), 150 kV simulations, 6 MeV acquisitions (as stated);
  kernels simulated with Monte Carlo and a commercial NDT simulation platform (fact only).
- reported-results: Air gap reduced SPR by a factor 2–6 in the literature reviewed (as stated); thickness-adapted kernels improved reconstruction values especially at object edges; object-only correction was insufficient when detector scatter is significant (as stated).
- stated-limitations: Detector model approximate in simulation; object and detector contributions entangled in fitting; complex geometries challenge kernel methods.
- follow-up: Bhatia et al. (2016) NDT&E Int 78:52 doi:10.1016/j.ndteint.2015.11.004 (HAL hal-01272912); Bhatia et al. (2016) JXST doi:10.3233/XST-160583 (HAL hal-01438209); Wils (2011) thesis tel-00708545 (French, acquisition-chain artefacts);
  thesis ref [26] (backscatter from behind the detector).

### scatter-correction-high-energy-tomography_tisseur_2018
- cite: Tisseur, D.; Bhatia, N.; Estre, N.; Berge, L.; Eck, D.; Payan, E. (2018). Evaluation of a scattering correction method for high energy tomography. EPJ Web of Conferences 170:06006 (ANIMMA 2017). doi:10.1051/epjconf/201817006006
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0 (EPJ conference PDF returned 403; HAL copy read)
- read-copy: https://hal.science/hal-02417730/document (HAL copy of the publisher version; local: library/scatter-correction-high-energy-tomography_tisseur_2018.pdf and .txt)
- found: 2026-11-10 OpenAlex forward citations of Bhatia et al. 2016 (doi:10.1016/j.ndteint.2015.11.004)
- areas: P0-08, P1-04
- summary: Applies thickness-adapted scatter-kernel superposition to 9 MeV linac cone-beam CT of a large object. States the MeV physics: forward-peaked Compton scattering raises the chance that scattered photons reach the detector;
  above 1.022 MeV pair production adds 511 keV annihilation photons to the scatter; scatter arises in both object and detector. Kernels are simulated with MCNP6 (pencil beam through slabs, transmission-dependent Lorentzian-type fit).
- concepts: SPR at MeV; forward Compton scatter; annihilation radiation from pair production as extra scatter; object and detector scatter; transmission-dependent kernels; iterative primary estimation; FDK with the open-source RTK toolkit.
- materials/conditions: 9 MeV linac with 20 mm steel filter, SDD 3.5 m, SOD 2.85 m, Gd2O2S screen imaged by an sCMOS camera via 45° mirror (80 × 60 cm, 334 µm pixels), 1200 projections;
  ~400 mm bitumen drum with steel bars plus Al, SiO2, Mg and water calibration materials; kernels from 45 cm bitumen slabs (as stated).
- reported-results: Corrected reconstructions show reduced cupping and more uniform values for calibration materials (qualitative in the paper); method previously tested 100 keV–6 MeV (as stated).
- stated-limitations: Single large-object case; quantitative accuracy not tabulated in this short paper.
- implementations-mentioned: MCNP6 (kernels); RTK (reconstruction, open source).
- follow-up: Sossin (2016) thesis HAL tel-01753898 (energy-resolved scatter in multi-energy imaging); Sun & Star-Lack (2010) adaptive SKS (P1-04).

### anode-surface-morphology-xray-output_siller_2021
- cite: Siller, M.; Minkkinen, M.; Bogust, P.; Jelinek, A.; Schatte, J.; Bostrom, N.; Greenland, K.; Knabl, W.; Clemens, H.; Pippan, R.; Maier-Kiener, V. (2021). Geometrical model for calculating the effect of surface morphology on total x-ray output of medical x-ray tubes. Medical Physics 48(4):1546–1556. doi:10.1002/mp.14649
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: NCBI efetch db=pmc id=8248437 (publisher version XML; local: library/anode-surface-morphology-xray-output_siller_2021.xml and .txt)
- found: 2026-11-10 OpenAlex "anode surface roughness aging x-ray tube spectrum output" (is_oa) — scope addition: target wear
- areas: P0-08
- summary: Tube ageing through thermal cycling roughens the W–Re anode surface (crack networks, pitting, local melting); X-rays generated at the electron penetration depth then cross extra tungsten
  in the surface features, which reduces output and hardens the beam. A geometric model on confocal-microscopy surface data predicts air-kerma loss from the surface shape.
  Medical tubes, but the mechanism (self-filtration by a damaged reflection target) applies to any reflection-target tube.
- concepts: anode (target) ageing; thermal cycling damage; surface roughness Ra; self-attenuation of X-rays in surface features; take-off angle; air-kerma (output) reduction; orientation of surface features; a few µm of extra W strongly attenuate low-energy emission.
- materials/conditions: stationary W–Re anode samples cycled at high temperature in a test system; 100 kV, 10° take-off angle, 2 mm added Al (as stated); 12 samples incl. 3 with synthetic structuring.
- reported-results: Model vs measured air-kerma reduction within <10 % average error over 12 samples; within comparable damage types Ra correlated linearly with output loss; orientated structuring raised surface area by 150 % with ≤5 % initial output loss (as stated).
  Surface alteration from thermal cycling identified as the main contributor to tube ageing.
- stated-limitations: Average electron penetration depth only; output computed in one direction; stationary rather than rotating anodes; further work on rotating anodes needed.
- follow-up: Kákonyi, Erdélyi & Szabó (2010) Monte Carlo of anode roughness effects on spectra, Med Phys 37:5737 doi:10.1118/1.3495541; Nagel (1988) total filtration limits doi:10.1088/0031-9155/33/2/006; transmission-target damage noted in riveted-joints-xct-challenges_schromm_2024.

### cmos-ndt-detector-dqe-mtf-nnps_linardatos_2021
- cite: Linardatos, D.; Koukou, V.; Martini, N.; Konstantinidis, A.; Bakas, A.; Fountos, G.; Valais, I.; Michail, C. (2021). On the Response of a Micro Non-Destructive Testing X-ray Detector. Materials 14(4):888. doi:10.3390/ma14040888
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: NCBI efetch db=pmc id=7917680 (publisher version XML; local: library/cmos-ndt-detector-dqe-mtf-nnps_linardatos_2021.xml and .txt); MDPI PDF is BW
- found: 2026-11-10 OpenAlex "scintillator thickness detection efficiency spatial resolution high energy x-ray flat panel non-destructive" (is_oa)
- areas: P0-08, P0-07
- summary: Measures the imaging performance of a 20 µm-pitch CMOS sensor with an 85 µm Gd2O2S:Tb screen intended for industrial inspection, following the IEC 62220-1-1 method:
  signal transfer property (linearity, gain), MTF (edge method), normalised noise power spectrum (NNPS) and detective quantum efficiency (DQE). Gives a worked example of the detector-metric chain
  (STP → MTF, NNPS → DQE with photon fluence per air kerma) usable for any flat-panel detector characterisation; a commercial sensor was measured as a black box (fact only).
- concepts: STP (mean pixel value vs detector air kerma); gain factor; MTF; NNPS; DQE(f) = MTF²/(q·NNPS); photon fluence per air kerma for a beam quality; RQA beam qualities (HVL-defined); dynamic range and offset;
  sandwich (dual-layer) detectors for dual energy.
- materials/conditions: RQA-5 (70 kVp, HVL 6.8 mm Al with 21 mm added Al), W anode, 0.6 mm focal spot, SDD 156 cm; exposures up to ~55 µGy (as stated). Low-energy medical beam quality, not high-kV industrial conditions.
- reported-results: R² = 0.9978 linearity; gain 6.829 DU/µGy; DQE peak 33 %, 10 % at 3 cycles/mm at 28.1 µGy; MTF by the 2015 IEC method lower at high frequency than by the 2003 method (as stated).
- stated-limitations: Single beam quality; results specific to this sensor–screen pair.
- follow-up: IEC 62220-1-1:2015 (standard, designation only); ASTM E2597 (already in corpus, designation only); Konstantinidis (2012) earlier sensor study (ref [32]).

### penumbra-focal-spot-mixture-model_kueh_2016
- cite: Kueh, A.; Warnett, J.M.; Gibbons, G.J.; Brettschneider, J.A.; Nichols, T.E.; Williams, M.A.; Kendall, W.S. (2016). Modelling the penumbra in Computed Tomography. Journal of X-Ray Science and Technology 24(4):583–597. doi:10.3233/XST-160576
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-4.0
- read-copy: NCBI efetch db=pmc id=4969716 (publisher version XML; local: library/penumbra-focal-spot-mixture-model_kueh_2016.xml and .txt)
- found: 2026-11-10 lead from OpenAlex "off-focal radiation extra-focal x-ray tube imaging" (2026-11-09), copy located via OpenAlex locations
- areas: P0-08, P0-09
- summary: Fits a Beer's-law penumbra model to radiographs of a cylinder/wire in an industrial micro-focus reflection-target system to infer the source intensity distribution.
  A single Gaussian spot fails at edges; a mixture of a small Gaussian spot plus a larger uniform spot fits well. The uniform component's size does not follow power, and a thin copper pre-filter suppresses it,
  so it is attributed to low-energy X-rays scattered inside the source housing and emitted through the window — an off-focal (extra-focal) radiation component in a reflection target, analogous to findings for transmission targets.
- concepts: penumbra (geometric unsharpness) model; focal spot as Gaussian; off-focal / extra-focal radiation as diffuse uniform spot; spot size scaling with power (about 1 µm per W assumed: 14.6 W → 14.6 µm expected); pre-filtration suppresses soft off-focal X-rays;
  residual-whiteness test of fit; monochromatic, scatter-free model assumptions; heel effect negligible at the distance used.
- inputs/outputs: radiographs of a known cylinder/edge at several powers → spot-model parameters (Gaussian width, uniform-spot size and weight), attenuation coefficient.
- materials/conditions: micro-focus reflection-target CT, powers around 14.6 W in the example (as stated); with and without thin Cu pre-filter.
- reported-results: Mixture model gives white-noise-like residuals; uniform-spot parameters similar across powers; thin Cu filter reduces the effective penumbra (as stated).
- stated-limitations: Monochromatic model (beam hardening inside the cylinder excluded from fit); detector blur and scatter ignored.
- follow-up: Boone et al. (ref [4]) extra-focal radiation in transmission-target geometry; off-focal-radiation-dimensional-ct_flay_2020; xray-tube-factors-dimensional-ct_flay_2016.

### focal-spot-shape-tungsten-sphere_leblanc_2026
- cite: Leblanc, C.; Libertiaux, V.; Béchet, É. (2026). Focal spot shape estimation of computed X-ray radiography devices using multiple regions of interest on a single image of a tungsten sphere. NDT & E International 103688. doi:10.1016/j.ndteint.2026.103688
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-SA-4.0 (ORBi submitted version; publisher version not read)
- read-copy: https://orbi.uliege.be/bitstream/2268/341871/1/NDT%26E.pdf (preprint submitted to the journal; local: library/focal-spot-shape-tungsten-sphere_leblanc_2026.pdf and .txt)
- found: 2026-11-09 OpenAlex forward citations of focal-spot-circular-edge-traceable_bircher_2022 (lead), read 2026-11-10
- areas: P0-08, P0-09, P1-03
- summary: Estimates the 2D effective focal-spot shape of a micro-focus tube from one radiograph of a 1 mm tungsten sphere at high magnification: a simulated sharp image (open-source gVirtualXray)
  of the sphere is compared with the measured blurred image and the spot is recovered by Richardson–Lucy deconvolution on small, automatically chosen edge regions; the sphere position is refined iteratively.
  Estimated spots are then used to deblur radiographs (duplex IQI, PCB).
- concepts: effective focal spot (size and shape, not only FWHM); sphere/edge methods (cf. EN 12543-5, ISO 32543); magnification needed so spot blur exceeds pixel blur (m_min from spot size, pixel pitch);
  digitally reconstructed radiograph (DRR) as sharp reference; Richardson–Lucy deconvolution; duplex-wire dip percentage (ISO 19232-5) as resolution measure.
- materials/conditions: 150 kV micro-focus tube with nominal 7, 10, 20, 50 µm spots, 50–315 µA; 200 µm-pitch flat panel, magnification about 70 (SOD about 11.8 mm) (as stated).
- reported-results: Magnification recovered within about 1 % of the image-based estimate; small ROIs cut computation time while raising RRMSE by 1.6 %; after deblurring, duplex-wire dips rose by +4 to +23 percentage points (as stated).
- stated-limitations: Needs high-gradient object and accurate geometry; complex objects add scatter and manufacturing deviations; spot assumed stationary over the image.
- implementations-mentioned: gVirtualXray (open-source X-ray simulation, P2 lead).
- follow-up: focal-spot-circular-edge-traceable_bircher_2022; iso-32543-focal-spot-series_iso_2026; refs on focal-spot measurement in digital detectors (Pereira & Alves).

### mev-dual-energy-material-discrimination-crlb_gilbert_2025
- cite: Gilbert, A.J.; Campbell, L.W.; Kasparek, D.M.; Rose, P.; Miller, E.A. (2025). Advanced Methods for High Energy Radiography: Multi-energy radiography for materials discrimination feasibility report. Pacific Northwest National Laboratory, PNNL-38868. doi:10.2172/17427689
- lang: en
- type: report
- tier: T2
- copyright: PD (US DOE laboratory report on OSTI; no restriction notice found)
- read-copy: https://www.osti.gov/servlets/purl/17427689 (report; local: library/mev-dual-energy-material-discrimination-crlb_gilbert_2025.pdf and .txt)
- found: 2026-11-10 OSTI title look-up during OpenAlex dual-energy query
- areas: P0-08, P1-07
- summary: Quantifies how much material information MeV dual-energy radiographs contain, using the Cramér–Rao lower bound (CRLB) on areal-density/material estimates under counting statistics, an inverse algorithm on simulated data,
  and real betatron data (7.5 MeV and 4 MeV endpoints). Because Compton scattering dominates from about 0.5 to 4 MeV, attenuation curves of most elements have similar energy dependence,
  so discrimination is fundamentally limited; only broad high-Z vs low-Z separation is feasible. Inaccurate scatter models bias discrimination strongly; known scatter restores it.
- concepts: Cramér–Rao lower bound as information/uncertainty limit for transmission measurements; areal density; Compton-dominated regime (~0.5–4 MeV) and loss of Z contrast; high-Z beam filters; endpoint energy vs flux trade-off;
  scatter as systematic error in quantitative inversion; single-shot dual energy with a coarse patterned filter grid (resolution cost).
- inputs/outputs: spectra, detector response, object geometry/materials → CRLB on material/thickness estimates; dual-energy radiographs → material class estimates.
- materials/conditions: betatron spectra 7.5 MeV (and 4 MeV) endpoint; example 3/4 inch (19 mm) steel slab; tungsten samples of known areal density (e.g. 12.2 g/cm²) (as stated).
- reported-results: CRLB uncertainties tracked inverse-algorithm and measured results; high-Z beam filters found optimal; lower endpoint energy did not help when betatron flux is lower; scatter levels up to 50 % of signal studied (as stated).
- stated-limitations: Radiography (not CT); scatter in real data limited accuracy; grid single-shot experiments preliminary.
- follow-up: Roessl et al. (2009) CRLB for multi-energy X-ray imaging doi:10.1088/0031-9155/54/5/014; Ogorodnikov (2002) MeV dual-energy discrimination.

## Language sweep additions (2026-11-11)

### high-energy-high-resolution-imaging-system_maulin_2022
- cite: Maulin, M. (2022). Développement d'un système d'imagerie haute énergie et haute résolution. PhD thesis, Université Grenoble Alpes (CEA Cadarache). HAL tel-04002374. doi:10.70675/b1560a9cz0ae1z446ez99cfz95c51d49ce5a
- title-orig: Développement d'un système d'imagerie haute énergie et haute résolution
- title-en: Development of a high-energy, high-resolution imaging system
- lang: fr
- type: thesis-phd
- tier: T2
- copyright: FR (HAL thesis deposit; no restriction statement found on screening)
- read-copy: https://theses.hal.science/tel-04002374/document (thesis repository; local: library/high-energy-high-resolution-imaging-system_maulin_2022.pdf and .txt)
- found: 2026-11-09 HAL lead from the snowball pass (high energy AND tomography); read 2026-11-11
- areas: P0-08, P1-04
- summary: Upgrades a linac CT system (9–21 MeV electron linac, scintillator viewed by a low-noise camera through a 45° mirror) towards about 100 µm resolution for 50–200 mm steel-equivalent objects.
  Surveys eight high-energy CT systems (600 kV to 21 MeV) and intercompares several with one steel phantom; decomposes total blur into source (focal spot), scintillator, optics and camera MTFs;
  compares a commercial high-energy flat panel with an optimised scintillator–camera detector; then tests deconvolution and a CNN deblurring step (algorithm content → P1 lead).
- concepts: blur budget of a high-energy CT chain (MTF_total = MTF_source × MTF_scintillator × MTF_optics × MTF_sensor); linac focal spot measured by a scanning 10 µm tungsten slit + ionisation chamber (LSF, double-Gaussian fit);
  scintillator thickness vs light yield vs blur at MeV energies (GOS screens on tantalum build-up plate); internal scatter background ("fond de diffusion", veil/"voile") in flat panels at MeV reducing contrast for thick steel;
  spatial resolution RS(10 %) from MTF; Compton and pair production as dominant interactions at MeV; optical demagnification G_opt of lens-coupled detectors.
- inputs/outputs: tomograms of steel phantoms (50 mm inserts, 200 mm phantom with drilled holes and slots) → RS(10 %), CNR, SNR per detector.
- materials/conditions: steel phantoms 50 and 200 mm diameter; 9 MeV irradiations; linac spot FWHM ≈ 390 ± 20 µm (adjustable; commercial linacs ~1.5 mm according to the author); magnification 1.48 in the original set-up (as stated).
- reported-results: Surveyed systems have a global resolution around 500 µm; best intercompared system (6 MeV linac + flat panel) ≈ 350 µm. Original CEA detector > 800 µm (detector-limited).
  After upgrade: ≈ 350 µm (lens-coupled scintillator) and ≈ 310 µm (flat panel) on 50 mm steel; flat panel images strongly veiled for 200 mm steel (internal panel scatter), lens-coupled detector resolves a 0.3 mm slot and 2 mm hole at 200 mm steel.
  Simulated scintillator resolution (60–63 µm) far from measured (260–410 µm), attributed to simplified scintillator modelling. Deblurring reached 150–250 µm on 50 mm steel (as stated).
- stated-limitations: Flat panel radiation hardness at MeV a concern; deconvolution amplifies noise and creates artefacts; CNN trained on simulated data.
- follow-up: system references [28]–[45] in chapter 2 (Empa, LLNL CoLOSSIS, Fraunhofer XXL-CT); Wils 2011 (scatter/high energy, CEA).

### xray-ct-acquisition-chain-artefact-correction_wils_2011
- cite: Wils, P. (2011). Tomographie par rayons X : correction des artefacts liés à la chaîne d'acquisition. PhD thesis, INSA de Lyon (CNDRI / CREATIS). HAL tel-00708545; INSA 2011ISAL0120.
- title-orig: Tomographie par rayons X : correction des artefacts liés à la chaîne d'acquisition
- title-en: X-ray tomography: correction of artefacts caused by the acquisition chain
- lang: fr (one appended article draft in English)
- type: thesis-phd
- tier: T2
- copyright: FR ("tous droits réservés", INSA de Lyon; no restriction statement beyond standard copyright)
- read-copy: https://theses.hal.science/tel-00708545/document (thesis repository; broken font encoding, OCR'd locally: library/xray-ct-acquisition-chain-artefact-correction_wils_2011.pdf, .ocr.pdf, .txt)
- found: 2026-11-09 HAL lead from the snowball pass (scatter AND tomography); read 2026-11-11
- areas: P0-08, P1-04
- summary: Characterises scatter (object and detector "secondary radiation") and beam hardening in industrial micro-CBCT of multi-material manufactured parts and builds a correction.
  A hybrid Monte Carlo simulator (built on Geant4 9.2, NIST cross-sections) of source, object and a layered flat-panel model (carbon cover, 0.6 mm CsI, lead back plate; layer data approximated from a commercial panel and withheld by the author) is validated against a real bench.
  Detector-generated secondary signal is studied by energy; a 2D (convolution) detector model is found adequate. Correction: segment a first reconstruction into a density/material voxel model, simulate its scatter, and correct iteratively (algorithm → P1-04 lead).
- concepts: rayonnement secondaire (secondary radiation) from object vs from detector; SPR (scatter-to-primary ratio); detector point response vs energy; K-fluorescence in CsI and in the back plate; low-frequency back-plate contribution;
  cupping from scatter + beam hardening; hybrid (forced-detection/point-target) Monte Carlo for scatter maps; spectra from TASMIP (30–140 kV); optical light spread in the scintillator.
- inputs/outputs: source spectrum, geometry, voxelised object (density + material), detector layer model → primary and secondary images per angle, SPR profiles.
- materials/conditions: water cube with iron and aluminium inserts; aluminium cube; monoenergetic 90 and 400 keV pencil beams on the detector model; polychromatic 100–160 kV spectra (e.g. 160 kV, 0.5 mm Cu) (as stated).
- reported-results: Detector-internal SPR at the hit pixel ≈ 10 % at 90 keV (mostly photoelectric/fluorescence in the scintillator, local), ≈ 3 % at 400 keV but spread wider into neighbouring pixels (edge blur); lead back-plate contribution is low-frequency and small.
  Object scatter behind Al was of the order of the primary and much larger behind Fe in the simulated water/Fe/Al cube; detector scatter also exceeded primary behind Fe. Cites SPR > 100 % for a 2 cm iron plate 1 cm from the detector at 200 keV (as stated).
- stated-limitations: Monte Carlo run time; needs material knowledge of the object for the voxel model; detector internal composition approximate.
- implementations-mentioned: Geant4 (open source); TASMIP spectra.
- follow-up: Bhatia 2016 thesis (same lab line, scatter-correction-thickness-adapted-kernels-thesis_bhatia_2016); reference [2] (SPR of iron plate at 200 keV).

### xray-ct-optimisation-composite-defects_uhry_2016
- cite: Uhry, C. (2016). Optimisation du procédé de tomographie X appliqué à la détection des défauts dans les matériaux composites. PhD thesis, Université de Lyon (INSA Lyon). HAL tel-01469390; INSA 2016LYSEI083.
- title-orig: Optimisation du procédé de tomographie X appliqué à la détection des défauts dans les matériaux composites
- title-en: Optimisation of the X-ray tomography process applied to defect detection in composite materials
- lang: fr
- type: thesis-phd
- tier: T2
- copyright: FR ("tous droits réservés", INSA Lyon; no restriction statement beyond standard copyright)
- read-copy: https://theses.hal.science/tel-01469390/document (thesis repository; local: library/xray-ct-optimisation-composite-defects_uhry_2016.pdf and .txt)
- found: 2026-11-09 HAL lead from the snowball pass; read 2026-11-11
- areas: P0-08, P0-10, P1-04
- summary: Studies the physics limiting carbon/epoxy contrast in lab CT of CFRP parts (filament-wound pressure vessels, wound fabric cylinders) by matching experiments with the deterministic simulator VXI (INSA Lyon lab code) on a purpose-built phantom.
  Finds an unmodelled backscatter signal generated inside the detector (rétrodiffusion), measures it with a lead-blocked strip and adds it to simulations; measures projection noise (shown to be quantum/Poisson) and adds it to simulations;
  then evaluates CNR against tube voltage (60–200 kV), filter material and thickness, and object scatter.
- concepts: low intrinsic contrast between carbon fibre and epoxy (similar composition, close μ); CNR carbon/resin and carbon/porosity; tube-voltage choice vs acquisition time; pre-filtration (Cu, Sm; high-pass vs band-pass filters);
  object scatter (rayonnement diffusé objet) and detector backscatter (rétrodiffusion dans le détecteur) as CNR-reducing effects; Rayleigh vs Compton scatter maps; quantum noise model; cupping reduction by filtration.
- inputs/outputs: CAD model of phantom/part, tube spectra (Birch & Marshall catalogue), measured noise and backscatter → simulated projections and CNR maps vs kV and filter.
- materials/conditions: carbon/epoxy composites, about 1 cm wall in the vessel; 60, 70, 90, 120, 160, 200 kV; 100 µm Cu standard filter (as stated).
- reported-results: Simulated CNR best at 60 kV, with small changes above 90 kV; in thick regions CNR lower at low kV because of strong attenuation. Object scatter reduced CNR more than the variation of CNR with kV.
  Filtration lowered CNR by about 10 % at 60 kV in one zone and filter material (high-pass vs band-pass) made little difference; filtration reduced cupping to about 10 %. Experimental CNR in high-attenuation zones much lower than simulated (unexplained gap);
  on real parts, changing kV did not improve defect distinction (as stated).
- stated-limitations: Backscatter correction assumes cylindrical objects (measured on one vertical strip); residual contrast gap in strongly attenuating zones unexplained; simulation noise added empirically.
- implementations-mentioned: VXI (Virtual X-ray Imaging, Duvauchelle et al. 2000; INSA Lyon); other simulators named only (EDF, CEA, BAM codes).
- follow-up: Duvauchelle et al. (2000) NIM B 170:245 (VXI); Freud et al. (2004) deterministic first-order scatter simulation; Birch & Marshall (1979) spectra catalogue.

### focal-spot-characterisation-micro-nano-en12543_costin_2022
- cite: Costin, M.; Touron, A. (2022). Méthodes de caractérisation de la tache focale des générateurs RX de type micro et nano foyer : contribution à l'évolution de la norme EN 12543. Semaine scientifique COFREND 2022, Paris, May 2022 (slides). HAL cea-04410146.
- title-orig: Méthodes de caractérisation de la tache focale des générateurs RX de type micro et nano foyer : contribution à l'évolution de la norme EN 12543
- title-en: Methods for characterising the focal spot of micro- and nano-focus X-ray generators: contribution to the revision of EN 12543
- lang: fr
- type: conference
- tier: T3 (slides)
- copyright: FR (HAL deposit; no restriction statement)
- read-copy: https://cea.hal.science/cea-04410146/document (slides; local: library/focal-spot-characterisation-micro-nano-en12543_costin_2022.pdf and .txt)
- found: 2026-11-11 OpenAlex "tache focale tube rayons X" (language:fr)
- areas: P0-08, P0-09, P1-03
- summary: CEA work package of EMPIR 18NRM07 NanoXSpot (with BAM, PTB and others). Existing focal-spot standards (EN 12543-x, ASTM E1165) are limited to spots above about 5 µm; the project defines a new test target (gold structures on a thin Si substrate: line groups 3–12 µm in 8 orientations, star-like patterns, holes 10 µm–1 mm),
  checks by simulation how target manufacturing imperfections bias the spot result, and implements five evaluation methods in an analysis tool, validated on simulated images; proposals feed EN 12543 parts 2, 6 and 7.
- concepts: geometric blur from a non-point source; separating source blur from detector unsharpness (iSRb_detector, measured separately); line-group profile fit with a pseudo-Voigt LSF; modulation (dip) interpolation between images below/above 20 % dip;
  focal-spot reconstruction by back-projection of pseudo-sinograms from hole and star targets (after Di Domenico et al. 2016) with 2D fit; "double sharp edge" ERV50; magnification M from a known target length; spot size s = M/(M−1)·sqrt(blur² − (2/M·iSRb)²) type corrections.
- inputs/outputs: radiographs of the target at high magnification + detector iSRb → spot size (FWHM/ERF based) and 2D intensity distribution.
- materials/conditions: simulated systems: a NMI micro-focus CT with 100 µm-pitch panel, an industrial micro-focus CT with 150 µm pitch, a nano-focus metrology set-up; source diameters 0.1–30 µm; magnifications 200–5600; CNR 10–60 (as stated).
- reported-results: Target imperfections (line bending, waviness, corner radius, roundness, thickness ±2 µm) changed results by < 5 % except extreme cases and 0.5 µm sources when pixel size/magnification were outside recommendations; methods met < 5 % relative error in validation where recommendations were respected; uncertainty calculation and experimental validation on 7+ systems were in progress (as stated).
- stated-limitations: Slides only; uncertainties not yet given; validation simulated.
- implementations-mentioned: NxS Tool (CEA, analysis software with 5 methods; licence not stated → P2 lead); simulators named only (CEA, BAM and a tube maker's in-house code).
- follow-up: Di Domenico et al. (2016) Med. Phys. 43(1) (focal-spot reconstruction from hole images); NanoXSpot publishable summary; prEN 12543-6/-7 (later ISO 32543 series, iso-32543-focal-spot-series_iso_2026).

### detector-glare-correction-ct-projections_lange_2011
- cite: Lange, A.; Müller, B.R.; Hentschel, M.P.; Kupsch, A. (2011). Korrektur des Hinterleuchtens an CT-Synchrotrondaten. DGZfP-Jahrestagung 2011, Bremen, Poster 6. BAM OPUS (opus4-bam files/25003/p6.pdf).
- title-orig: Korrektur des Hinterleuchtens an CT-Synchrotrondaten
- title-en: Correction of detector back-illumination (glare) in synchrotron CT data
- lang: de
- type: conference
- tier: T2
- copyright: OL:CC-BY-ND-3.0-DE (licence printed on the paper)
- read-copy: https://opus4.kobv.de/opus4-bam/files/25003/p6.pdf (publisher/proceedings copy on BAM repository; local: library/detector-glare-correction-ct-projections_lange_2011.pdf and .txt)
- found: 2026-11-11 WebSearch "DGZfP Jahrestagung Computertomographie Streustrahlung Strahlaufhärtung pdf Portals"
- areas: P0-08, P1-04
- scope-note: data are monochromatic synchrotron CT (out of scope as a source type), but the effect studied is a detector property (diffuse light spread in a scintillator screen viewed by a lens-coupled camera) that equally affects lab detectors; recorded for the detector physics only.
- summary: Shows that a time-constant diffuse background in scintillator-screen + camera detectors ("Hinterleuchten", distinct from afterglow/phosphorescence) violates the Beer–Lambert law: the integral projected mass of a ZrO2 bar is not conserved over projection angle.
  Because beam hardening is excluded (monochromatic beam), the deviation is attributed to the detector. A homogeneous model (a fixed fraction of local intensity redistributed evenly over the screen, applied to sample and flat-field images) reduces the errors.
- concepts: Hinterleuchten (back-illumination / detector glare, veiling glare) vs Nachleuchten (afterglow); mass conservation of projections (sum over a sinogram row constant) as a consistency check; dependence on shadowed detector fraction (field-of-view coverage) and object dynamic range;
  field-of-view aperture behind the screen and beam collimation to the object cross-section as mitigations.
- inputs/outputs: projections + flat fields → glare fraction parameter → corrected projections.
- materials/conditions: ZrO2 bar about 1.18 × 0.38 mm², 60 keV monochromatic, 7 µm YAG:Ce screen, 3.72 µm effective pixels (as stated).
- reported-results: Integral projected mass deviated up to 14 % with projection angle; attenuation-coefficient errors of several tens of percent; a glare fraction of 10.5 % corrected errors of up to 20 %; effect grows with smaller field-of-view coverage and stronger object attenuation (as stated).
- stated-limitations: Homogeneous (spatially uniform) glare assumed; no local variation modelled.
- follow-up: lifton glare model in anti-scatter-grid-industrial-xct_lifton_2025; detector-unsharpness-two-component_zscherpel_2003.

### monte-carlo-xray-interactions-sample-detector-ct_chyba_2009
- cite: Chyba, B. (2009). Monte-Carlo Methoden zur Beschreibung der physikalischen Wechselwirkungen von Röntgenstrahlung mit Probe und Detektor in der Computertomographie. Dissertation, Technische Universität Wien. urn:nbn:at:at-ubtuw:1-25866; hdl:20.500.12708/12961
- title-orig: Monte-Carlo Methoden zur Beschreibung der physikalischen Wechselwirkungen von Röntgenstrahlung mit Probe und Detektor in der Computertomographie
- title-en: Monte Carlo methods for describing the physical interactions of X-rays with sample and detector in computed tomography (English title given by the repository)
- lang: de (English abstract)
- type: thesis-phd
- tier: T2
- copyright: FR (repository rights field: rightsstatements.org InC 1.0, standard copyright; no further restriction found)
- read-copy: https://repositum.tuwien.at/handle/20.500.12708/12961 (thesis repository PDF; local: library/monte-carlo-xray-interactions-sample-detector-ct_chyba_2009.pdf and .txt)
- found: 2026-11-11 OpenAlex "Strahlaufhärtung Computertomographie" (language:de) and WebSearch (DGZfP query)
- areas: P0-08, P1-04
- summary: Builds an in-house Monte Carlo code (photo-absorption, fluorescence, coherent and incoherent scatter, secondary photoelectron processes; energy-channel tallies; scatter history to second order) and cross-checks with MCNP, to explain where simulated cone-beam projections of simple Al/Fe test bodies depart from measurements on an industrial micro-CT.
  Covers angle-dependent tube spectra (Ebel analytical model), object scatter, air scatter, detector efficiency and detector-internal scatter (PSF) in a layered scintillator-panel model.
- concepts: Röntgenröhrenspektren (tube spectra, Ebel model, angular dependence / heel); kohärente vs inkohärente Streuung (coherent vs incoherent scatter); Luftstreuung (air scatter); Detektoreffizienz (detector efficiency vs energy, Gd-based scintillator, K-edge);
  detektorinhärente Streuung / Punktverbreiterung (detector-inherent scatter, point spread); scintillator protective cover material affects efficiency; library least-squares MC idea to infer detector efficiency from shadow profiles.
- inputs/outputs: tube spectrum, geometry, elemental test bodies, detector layer stack → energy-resolved primary/scatter projections, detector efficiency curve, pencil-beam PSF.
- materials/conditions: Al cylinder with Fe rod (test body TK01) at near- and far-detector positions; 200 kV tube voltage; cone opening about 15°; 1 mm Al plate in front of the detector (as stated).
- reported-results: Object scatter (primary + secondary) at most about 1 % of the intensity behind the sample at 200 kV, below 0.5 % at the far-from-detector position; coherent scatter contributed more than incoherent at the small angles involved, despite a ten-times smaller cross-section.
  Initial simulations ignoring detector physics deviated 50–150 % from measurements; detector efficiency (suppressing <~40 keV) and a detector-internal PSF explained most of the residual; the Ebel spectrum model is secured only up to about 50 kV and deviated at 200 kV; the 1 mm Al plate had no significant effect (as stated).
  Cites Miceli et al. (2007) with up to 5 % scatter at higher kV and wider cone.
- stated-limitations: Detector internal composition and efficiency not known exactly (inferred by comparison); integrated detector scatter simulation too noisy, so a PSF convolution was used; fundamental-parameter uncertainty.
- implementations-mentioned: own Monte Carlo code (no release stated); MCNP; MCXRF (named).
- follow-up: Ebel (2006) tube-spectrum model; Miceli et al. (2007) scatter in industrial cone-beam CT; Reiter (2007) detector efficiency measurement at HASYLAB.

### focal-spot-standard-drafts-nanoxspot_ewert_2022
- cite: Ewert, U.; Jaenisch, G.-R.; Schumacher, D.; Bircher, B.; Meli, F.; Deresch, A. (2022). EMPIR-Projekt NanoXSpot: Neue Normentwürfe für die Brennfleckmessung an Röntgenröhren im Makro-, Mikro- und Nanometerbereich für Hersteller und Anwender. DGZfP-Jahrestagung 2022, Kassel, Mi.2.B.2 (abstract + slides).
- title-orig: EMPIR-Projekt NanoXSpot: Neue Normentwürfe für die Brennfleckmessung an Röntgenröhren im Makro-, Mikro- und Nanometerbereich für Hersteller und Anwender
- title-en: EMPIR project NanoXSpot: new draft standards for focal-spot measurement of X-ray tubes in the macro, micro and nanometre range for manufacturers and users
- lang: de
- type: conference
- tier: T2
- copyright: OL:CC-BY-ND-4.0 (licence printed on the paper)
- read-copy: https://opus4.kobv.de/opus4-bam/files/56102/mi.2.b.2.pdf (BAM repository; local: library/focal-spot-standard-drafts-nanoxspot_ewert_2022.pdf and .txt)
- found: 2026-11-11 WebSearch "jt dgzfp.de Portals pdf Brennfleckgröße Messung Mikrofokus Computertomographie"
- areas: P0-08, P0-07, P0-09
- summary: Describes the draft standards produced by NanoXSpot for focal spots from 100 nm to 10 mm, submitted in 2022 to ISO TC 135/SC 5 and CEN TC 138/WG 1 (and presented at ASTM): EN 12543-4 rewritten for 1 µm–10 mm using hole or disc images; new prEN 12543-6 (line-group method, 0.1–100 µm);
  new prEN 12543-7 (focal-spot reconstruction from hole-edge profiles by filtered back-projection, 0.3–100 µm) as an alternative to pinhole cameras. Explains why spot size matters: user standards (ISO 17636-2, EN 12681-2, ASTM/ASME) limit total image unsharpness measured with duplex-wire IQIs.
- concepts: user method (interpolated unsharpness at 20 % dip from line groups) vs manufacturer method (pseudo-Voigt fit of the line profile, s = 1.24·FWHM); s = M/(M−1)·sqrt(iU² − (2·iSRb_detector/M)²) style correction for detector unsharpness;
  focal-spot classes (nominal sizes 20 µm down to 2 µm mapped to classes FS 24–FS 34; the larger of X and Y values is reported); hole-diameter rule 5·a_fs < HD < 15·a_fs; hole-edge sinogram (first derivative of radial profiles over 360°) → FBP → 2D spot; "integrated line profile" (ILP) evaluation equivalent to the pinhole method.
  Terms: Brennfleck (focal spot), Doppeldraht-Bildgüteprüfkörper (duplex-wire IQI), Liniengruppen-/Strichgruppen-Testkörper (line-group gauge), Lochkantenmethode (hole-edge method), Brennfleckrekonstruktion (focal-spot reconstruction), Basisortsauflösung (basic spatial resolution).
- inputs/outputs: radiographs of line-group, hole or disc gauges at known magnification + detector iSRb → effective spot size (X, Y), class, 2D shape.
- materials/conditions: gauges: JIMA line groups, a tube maker's high-contrast line-group gauge, the NxS gauge (gold structures on Si, holes 5–1000 µm), ASTM hole gauges for 0.1–10 mm (as stated).
- reported-results: Example of the ILP method on a 128 µm minifocus spot; evaluation software for the line-group fit stated to be available as an open public version from the project (CEA) besides commercial software (as stated).
- stated-limitations: Different gauges needed per size range; both draft methods need numerical evaluation software.
- implementations-mentioned: project evaluation tool (NxS Tool, CEA; "open public version" stated, licence not checked → P2 lead).
- follow-up: focal-spot-round-robin-nanoxspot_schumacher_2022; focal-spot-characterisation-micro-nano-en12543_costin_2022; iso-32543-focal-spot-series_iso_2026; ASTM E2903, E1165 (designation only).

### focal-spot-round-robin-nanoxspot_schumacher_2022
- cite: Schumacher, D.; Jaenisch, G.-R.; Ewert, U.; Bircher, B.; Meli, F.; Sofiienko, A.; Steffen, J.P.; Deresch, A. (2022). EMPIR-Projekt NanoXSpot: Ringversuch zur Untersuchung der neu entwickelten Methoden für die Brennfleckmessung an Röntgenröhren im Mikro- und Nanometerbereich. DGZfP-Jahrestagung 2022, Kassel, Poster 10.
- title-orig: EMPIR-Projekt NanoXSpot: Ringversuch zur Untersuchung der neu entwickelten Methoden für die Brennfleckmessung an Röntgenröhren im Mikro- und Nanometerbereich
- title-en: EMPIR project NanoXSpot: round robin on the newly developed methods for focal-spot measurement of micro- and nano-focus X-ray tubes
- lang: de
- type: conference
- tier: T3 (abstract + poster)
- copyright: OL:CC-BY-4.0 (licence printed on the paper)
- read-copy: https://opus4.kobv.de/opus4-bam/files/56103/p10.pdf (BAM repository; local: library/focal-spot-round-robin-nanoxspot_schumacher_2022.pdf and .txt)
- found: 2026-11-11 same WebSearch as focal-spot-standard-drafts-nanoxspot_ewert_2022
- areas: P0-08, P0-07
- summary: First round robin (5 partners: BAM, METAS and tube makers) testing the focal-spot CT (hole-edge reconstruction) and the pseudo-Voigt fit for line groups with the new NxS gauge, covering both the overlap with EN 12543-5 / ASTM E2903 (> 5 µm) and spots < 5 µm; focus on stability and repeatability.
- concepts: pseudo-Voigt LSF (Gauss + Lorentz mix, η Lorentz fraction, α HWHM) and its analytic ERF; 1D vs 2D spot information; boundary conditions for reconstruction.
- reported-results: Both methods gave reproducible results; radiographic systems were operated at their resolution limit; uncertainty evaluation deferred to a larger round robin ending 06/2022 (as stated).
- stated-limitations: Fit method gives only 1D spot information per measurement and relies on restricted geometric assumptions; reconstruction needs its boundary conditions to be met.
- follow-up: larger NanoXSpot round robin results (not found yet); focal-spot-standard-drafts-nanoxspot_ewert_2022.

### tube-current-voltage-ct-comparison_illerhaus_2014
- cite: Illerhaus, B.; Onel, Y. (2014). Mehr Strom oder mehr Spannung, ein Vergleich dreier Röntgenröhren in der CT. DGZfP-Jahrestagung 2014, Potsdam, Di.1.A.1.
- title-orig: Mehr Strom oder mehr Spannung, ein Vergleich dreier Röntgenröhren in der CT
- title-en: More current or more voltage: a comparison of three X-ray tubes in CT
- lang: de
- type: conference
- tier: T2
- copyright: OL:CC-BY-ND-3.0-DE (licence printed on the paper)
- read-copy: https://opus4.kobv.de/opus4-bam/files/30762/di1a1.pdf (BAM repository; local: library/tube-current-voltage-ct-comparison_illerhaus_2014.pdf and .txt)
- found: 2026-11-11 same WebSearch as focal-spot-standard-drafts-nanoxspot_ewert_2022
- areas: P0-08
- summary: BAM laboratory comparison of several 225–320 kV micro-focus tubes on three µCT systems: dose rate at 1 m against tube current at 200 kV, focal-spot size against kV and current read from a line-pattern resolution gauge, and SNR in CT of a 70 mm concrete core. Records the physics rules of thumb and pitfalls rather than tube-specific results here (§ 4.3).
- concepts: higher kV at equal power gives disproportionately more photons, but flat panels become increasingly transparent above about 200 kV (efficiency loss; line detectors later); rule of thumb spot size [µm] ≈ power [W]; spot size depends on both kV and current, measured separately in H and V;
  line-pattern resolution ≈ half the spot size (grating/duplex reading converts about 1.9:1); thin (1 µm W) line gauges become transparent at higher energies so the true spot is smaller than read; aliasing/interference can fake resolved line patterns (count the lines); horizontal spot size matters most for CT with a vertical axis; window/inherent filtration (e.g. 3.5 mm Al) worsened read-out resolution.
- materials/conditions: 225–320 kV micro-focus tubes (reflection and rotating targets, one bipolar), 190–290 kV, 0.5–1 mm Cu or 3.5 mm Al pre-filter; JIMA RT RC-02 gauge (0.4–15 µm); concrete core 70 mm; soil samples 30 mm at 190 kV, 70 µA, 1 mm Al (as stated).
- reported-results: Two groups of tubes differed in dose output per stated current; one rotating-target tube gave the same JIMA value over all currents at 190 kV; CT SNR values for the concrete core ranged roughly 28–42 across settings in the table (as stated).
- stated-limitations: Different flat panels on each system confound the comparison; conversion for inherent filtration only estimated; integration time limited, finer gratings might resolve with longer exposure.
- follow-up: JIMA RT RC-02 gauge documentation (Japan); Ewert et al. focal-spot gauges (focal-spot-structured-targets_ewert_2021).

### ct-fuel-element-inspection-autoabstract_trinh_2019
- cite: Чинь Ван Бак [Trinh, V.B.] (2019). Разработка системы комплексного контроля параметров тепловыделяющих элементов для ядерных реакторов методом компьютерной томографии. Автореферат диссертации на соискание ученой степени кандидата технических наук (05.11.13), Национальный исследовательский Томский политехнический университет. hdl:11683/55960
- title-orig: Разработка системы комплексного контроля параметров тепловыделяющих элементов для ядерных реакторов методом компьютерной томографии
- title-en: Development of a system for comprehensive inspection of nuclear-reactor fuel-element parameters by computed tomography (author's abstract of a candidate-of-sciences thesis)
- lang: ru
- type: thesis-phd (author's abstract, 21 pp.; full thesis 123 pp. not read)
- tier: T3
- copyright: FR (TPU eArchive; "На правах рукописи" is the standard heading of Russian thesis abstracts, read as "manuscript rights", not as a use restriction)
- read-copy: https://earchive.tpu.ru/jspui/bitstream/11683/55960/1/thesis_tpu-2019-15.pdf (repository; local: library/ct-fuel-element-inspection-autoabstract_trinh_2019.pdf and .txt)
- found: 2026-11-11 WebSearch (Russian) "Осипов Томский политехнический рентгеновская компьютерная томография артефакты …"
- areas: P0-08, P1-07
- summary: Tomsk (Osipov/Chakhlov group) work on CT of research-reactor fuel elements (three-layer elongated parts with a strongly attenuating uranium-bearing middle layer). Gives a signal model for an energy-integrating detector including spectrum, mass attenuation, detector absorbed energy, efficiency, noise and ADC bit depth k (quantisation interval);
  a scheme for choosing scan geometries for long symmetric objects; and a simplified "pseudo-monochromatic" dual-energy method where two copper pre-filter thicknesses replace two tube voltages, with filter thicknesses chosen from user-set maximum systematic errors in density and Zeff.
- concepts: ужесточение спектра / пучка (beam hardening); эффективный атомный номер (effective atomic number Zeff); метод дуальных энергий (dual-energy method); псевдомонохроматическое излучение (pseudo-monochromatic beam by heavy pre-filtration); разрядность АЦП (ADC bit depth) and квантование (quantisation) in the signal chain;
  массовая толщина (mass thickness, g/cm²); filter-thickness selection criterion |ρ − ρ_true| ≤ Δρ and |Z − Z_true| ≤ ΔZ over the set of expected mass thicknesses and Zeff; трудоёмкость (throughput) cost of filtration.
- inputs/outputs: spectrum, detector parameters, filter material/thickness, object mass thickness and Zeff range → predicted radial density and Zeff error profiles; CT slices of fuel-element simulants → wall thickness, inclusion detection.
- materials/conditions: simulated C, Al, steel, Cu cylinders; Cu pre-filters 1/5 mm and 4/10 mm; fuel simulant with Al-alloy tubes (16 mm and 10 mm, 1 mm walls) and lead shot 0.1–2 mm as heavy-metal particles; betatron tomograph mentioned in publications (as stated).
- reported-results: Pre-filtration reduced throughput about 2.8× but strongly reduced beam-hardening bias, allowing radial ρ and Zeff estimates close to monoenergetic gamma results; lead particles below 100 µm visible; tube wall thickness 1 mm measured with 0.28–0.4 % relative error; artefacts from lead vs matrix attenuation did not hinder particle separation (as stated).
- stated-limitations: Summary only; details in the full thesis and the papers listed.
- follow-up: Osipov, Chakhlov, Trinh et al. (2018) NDT&E Int 98:63–69 doi:10.1016/j.ndteint.2018.04.010 (closed); Osipov et al. (2018) IEEE TNS 65:2732 (parameters of digital radiography); Zhong, Chakhlov, Trinh (2016) IOP MSE 189:012022 (betatron tomograph magnification); Osipov et al. IOP MSE 168:012042 (2017, image model of scanning digital radiography, open).

### micro-ct-parameters-characteristics-autoabstract_batranin_2016
- cite: Батранин А.В. [Batranin, A.V.] (2016). Методы и средства контроля основных параметров и характеристик рентгеновских томографов высокого разрешения. Автореферат диссертации на соискание ученой степени кандидата технических наук (05.11.13), Томский политехнический университет. hdl:11683/35231
- title-orig: Методы и средства контроля основных параметров и характеристик рентгеновских томографов высокого разрешения
- title-en: Methods and means for checking the main parameters and characteristics of high-resolution X-ray tomographs (author's abstract of a candidate-of-sciences thesis)
- lang: ru
- type: thesis-phd (author's abstract, 19 pp.; full thesis 148 pp. not read)
- tier: T3
- copyright: FR (TPU eArchive; standard "На правах рукописи" heading)
- read-copy: https://earchive.tpu.ru/jspui/bitstream/11683/35231/1/thesis_tpu-2016-49.pdf (repository; local: library/micro-ct-parameters-characteristics-autoabstract_batranin_2016.pdf and .txt)
- found: 2026-11-11 WebSearch (Russian) "cyberleninka рентгеновский контроль предельная толщина просвечивания стали …"
- areas: P0-08, P0-07
- summary: Builds and characterises a portable 150 kV micro-CT (transmission W target, spot up to 50 µm; CMOS/CsI panel, 96 µm pixels) and proposes a procedure to choose scan parameters and to assess the factors limiting image quality: focal-spot size, shape and drift, detector resolution and MTF, detector linearity, reconstruction filtering.
  Gives a four-class classification of error sources (radiation, mechanical, detection, software).
- concepts: фокальное пятно (focal spot) size/shape/drift and its dependence on target current and voltage; нерезкость (unsharpness) from spot + detector; базовое пространственное разрешение (basic spatial resolution at 20 % modulation); ФПМ (MTF) of the CT from the edge response of a polycarbonate cylinder (per ASTM E1695/E1441/E1570 methods);
  диапазон линейности детектора (detector linearity range); ОСШ (SNR) vs kV; error-source classes: radiation (spot, spectrum/filters/target/air absorption, beam hardening, scatter), mechanical (thermal expansion, positioning, vibration, axis wobble), detection (scintillator collimation and conversion, sampling, ADC quantisation), software (reconstruction, filtering, ring/BH/misalignment corrections, CT window).
- materials/conditions: 50–150 kV, 70–100 µA; magnification 2.8; polycarbonate cylinder 25.4 mm; carbon–carbon composite with SiC coating; coal, wood samples (out-of-scope natural objects not recorded) (as stated).
- reported-results: Detector linear up to about 2000 counts; maximum detector SNR fell from 180 at 50 kV to 134 at 150 kV for the integration times used; detector basic resolution 99/103 µm (H/V); minimum projection unsharpness 78 µm at M = 2.8; CT resolution at 10 % MTF: 53 µm ideal, 63 µm unfiltered, 68 µm with ring filter, 111–143 µm with smoothing;
  SiC coating thickness 50–500 µm measured with about ±5 µm using Al foils of known thickness as reference (as stated).
- stated-limitations: Summary only; comparisons with a commercial system qualitative.
- follow-up: Batranin et al. (2013) Applied Mechanics and Materials 379:3–10 (scanner design); Batranin et al. (2015) Adv. Mater. Res. 1084:694 (performance evaluation of micro-CT scanners).

### linac-focal-spot-slit-scan-high-energy-ct_song_2023
- cite: 宋文龙; 李奉笑; 安康; 周日峰 [Song, W.; Li, F.; An, K.; Zhou, R.] (2023). 高能工业CT电子直线加速器焦点测量方法与装置研制. 光学学报 (Acta Optica Sinica) 43(23):2334001. doi:10.3788/AOS231257
- title-orig: 高能工业CT电子直线加速器焦点测量方法与装置研制
- title-en: Focal-spot measurement method and device for electron linear accelerators in high-energy industrial CT
- lang: zh (English abstract)
- type: journal
- tier: T1
- copyright: FR (publisher site free PDF; no licence or restriction statement found)
- read-copy: https://www.researching.cn/ArticlePdf/m00006/2023/43/23/2334001.pdf (publisher version; local: library/linac-focal-spot-slit-scan-high-energy-ct_song_2023.pdf and .txt)
- found: 2026-11-11 WebSearch "微焦点 X射线源 焦点尺寸 测量方法 工业CT 论文 pdf …"
- areas: P0-08, P0-09
- summary: Chongqing University ICT centre. The standard method for linac focal spots in NDT (the "sandwich" stack of thin metal and plastic sheets imaged on film, IEC 62976:2021 and GB/T 20129-2015, 叠片法) is tedious and operator-dependent; Monte Carlo simulation shows the sheet thicknesses alone can change the result by more than ±12.5 %.
  The authors build a slit-translation scanning device (0.1 mm slit, scanned in 0.2 mm steps over ±4 mm with a detector) and verify the result against CT spatial resolution of a 9 MeV system.
- concepts: 焦点尺寸 (focal-spot size) of 电子直线加速器 (electron linac); "三明治"法/叠片法 (sandwich / laminated-sheet method) and stripe counting at 50 % of central-stripe density; 狭缝平移扫描法 (slit translation scanning); effective beam width (W_BW) linking spot, detector aperture and magnification to CT resolution; MTF 10 % as nominal CT resolution; Monte Carlo simulation of the test module.
- inputs/outputs: slit-scan intensity profile → spot FWHM; CT line-pair images → MTF → back-calculated spot size.
- materials/conditions: 9 MeV standing-wave linac; flat panel (high-energy type), magnification 1.042; sandwich module Cu 0.1 mm / plastic 0.23 mm; module distances 300–800 mm from target (as stated).
- reported-results: Sandwich method gave 1.32–1.65 mm (stripe count 4–5), repeat measurements differed by more than 30 %; slit scan mean 2.10 mm with max deviation ±0.95 %; CT resolution about 3.33–4.82 lp/mm implied a spot of 2.02 mm, consistent with the slit scan (as stated).
- stated-limitations: Single linac type; slit alignment and dose-rate stability required.
- follow-up: IEC 62976:2021 (linac characteristics for NDT) and GB/T 20129-2015 (standards leads for P0-07/P0-08); Gao et al. (numerical response of the sandwich method); Yeboah, Su et al. (FWHM variant).

### electron-beam-transmission-target-microfocus_niu_2019
- cite: 牛耕; 刘俊标; 赵伟霞; 韩立; 马玉田 [Niu, G.; Liu, J.; Zhao, W.; Han, L.; Ma, Y.] (2019). 聚焦电子束对透射式微焦点X射线源的影响. 光学学报 (Acta Optica Sinica) 39(6):0634001. doi:10.3788/AOS201939.0634001
- title-orig: 聚焦电子束对透射式微焦点X射线源的影响
- title-en: Effect of the focused bombarding electron beam on transmission-type micro-focus X-ray sources
- lang: zh (English abstract)
- type: journal
- tier: T1
- copyright: FR (publisher site free PDF; no licence statement found)
- read-copy: https://www.researching.cn/ArticlePdf/m00006/2019/39/6/0634001.pdf (publisher version; local: library/electron-beam-transmission-target-microfocus_niu_2019.pdf and .txt; text layer partly garbled, abstract used)
- found: 2026-11-11 same WebSearch as linac-focal-spot-slit-scan-high-energy-ct_song_2023
- areas: P0-08
- summary: Monte Carlo study (Institute of Electrical Engineering, CAS) of how lateral electron diffusion in a transmission tungsten target sets the X-ray focal-spot size and intensity once the electron spot is a few micrometres. A Gaussian electron beam yields a Gaussian X-ray spot whose standard deviation can serve as the spot size;
  X-ray output peaks at the target thickness where about 60 % of the electron energy is deposited; thicker targets enlarge the spot; higher accelerating voltage can reduce the spot somewhat.
- concepts: 透射靶 (transmission target); 横向扩散 (lateral electron diffusion) in the target; 电子穿透深度 (electron penetration depth in W, a few µm at 90–150 keV); target-thickness optimum for yield vs spot size; 散焦 (defocusing) in the target.
- materials/conditions: tungsten (and other) target materials; 90, 120, 150 kV electrons; electron spot radius about 0.5 µm in examples (as stated).
- reported-results: Optimum yield at about 60 % deposited energy; spot grows with target thickness (as stated; exact values in the garbled text not transcribed).
- stated-limitations: Simulation only.
- follow-up: target-wear and spot-growth sources (anode-surface-morphology-xray-output_siller_2021).

### xray-ct-castings-resolution-contrast-review_toda_2021
- cite: 戸田 裕之; 清水 一行; 平山 恭介 [Toda, H.; Shimizu, K.; Hirayama, K.] (2021). X線CT : どういう技術で, 鋳物の何が見え何が見えないのか? 鋳造工学 (Journal of Japan Foundry Engineering Society) 93(10):594–603. doi:10.11279/jfes.93.594
- title-orig: X線CT : どういう技術で, 鋳物の何が見え何が見えないのか?
- title-en: X-ray CT: what can and cannot be seen in castings, and with what technique? (English title given by the journal)
- lang: ja (English abstract)
- type: journal (review)
- tier: T1
- copyright: FR (J-STAGE; full text not read — PDF paths disallowed by J-STAGE robots.txt; abstract only)
- read-copy: https://www.jstage.jst.go.jp/article/jfes/93/10/93_594/_article/-char/ja/ (landing page, abstract only)
- found: 2026-11-11 J-STAGE API "産業用X線CT 寸法計測"
- areas: P0-08, P0-10
- summary: Review for foundry engineers explaining the two quantities that decide whether a casting feature is visible in X-ray CT — spatial resolution and contrast — with examples of casting defects in aluminium and cast-iron castings, and an outlook on in-line inspection and CT coordinate measuring machines. Abstract only; details not read.
- concepts: 空間分解能 (spatial resolution); コントラスト (contrast); 鋳造欠陥 (casting defects); アルミニウム鋳物 / 鋳鉄 (aluminium and cast-iron castings); インライン検査 (in-line inspection).
- stated-limitations: Not available from the abstract.
- follow-up: same special issue of 鋳造工学 93(10) (2021) on CT evaluation of cast iron and die castings; doi:10.11279/jfes.93.618 is excluded by P0-09 (do not read).

### cdwo4-scintillator-thickness-high-energy-detector_lim_2020
- cite: 임창휘; 박종원; 이정희 [Lim, C.H.; Park, J.-W.; Lee, J.] (2020). 고에너지 X-선 영상검출을 위한 CdWO4 섬광체 두께와 반사체의 반사율 변화에 따른 광 수집량의 변화. 한국정보통신학회논문지 (J. Korea Inst. Inf. Commun. Eng.) 24(12):1704–1710. doi:10.6109/jkiice.2020.24.12.1704
- title-orig: 고에너지 X-선 영상검출을 위한 CdWO4 섬광체 두께와 반사체의 반사율 변화에 따른 광 수집량의 변화
- title-en: The change of collected light according to changing of reflectance and thickness of CdWO4 scintillator for high-energy X-ray imaging detection (English title given by the journal)
- lang: ko (English abstract)
- type: journal
- tier: T1
- copyright: FR (KoreaScience record; KISTI terms: authors hold copyright, commercial reproduction of the text needs permission — a reproduction rule, not a use restriction on ideas; abstract only, PDF path disallowed by koreascience robots.txt)
- read-copy: https://koreascience.kr/article/JAKO202005653790634.page (landing page via WebFetch summary; abstract only)
- found: 2026-11-11 WebSearch (Korean) "koreascience 비파괴검사학회지 고에너지 X선 선형가속기 CT 검출기 섬광체 두께 공간분해능" and title search
- areas: P0-08
- summary: Design study (one author from a company, two from KRISO) for a high-energy detector element for container inspection with X-rays up to 9 MeV: thick CdWO4 crystals coupled to a small optical sensor. X-ray interaction simulated with MCNP6 and light transport with DETECT2000 for several crystal thicknesses and surface reflectances.
  Recorded as one of few readable data points on scintillator thickness for MeV X-ray detection (gap: high-energy detector efficiency).
- concepts: 섬광체 두께 (scintillator thickness) vs absorption and light collection at MeV energies; 반사체 반사율 (reflector reflectance); optical light transport (DETECT2000); MCNP6 photon transport; 컨테이너 검색 시스템 (cargo/container inspection).
- materials/conditions: CdWO4, X-ray spectra up to 9 MeV (as stated in abstract).
- reported-results: About 15–20 mm thickness suited low surface reflectance; 25–30 mm suited high reflectance (as stated).
- stated-limitations: Simulation only; abstract-level information (full text not read).
- follow-up: mev-cbct-contrast-cupping-hardware_vondeschwanden_2021 (detector efficiency at MeV); Korean GAGG thickness study (koreascience JAKO201810263411851, not read).

### image-noise-dimensional-ct-simulation_reuter_2021
- cite: Reuter, T.; Plotzki, D.; Borges de Oliveira, F.; Hausotte, T. (2021). Simulative Untersuchung des Einflusses von Bildrauschen auf dimensionelle Messungen mit industriellen Computertomografen. DGZfP-Jahrestagung 2021 (online). BAM OPUS files/52714.
- title-orig: Simulative Untersuchung des Einflusses von Bildrauschen auf dimensionelle Messungen mit industriellen Computertomografen
- title-en: Simulation study of the influence of image noise on dimensional measurements with industrial computed tomography
- lang: de
- type: conference
- tier: T2
- copyright: OL:CC-BY-ND-4.0 (licence printed on the paper)
- read-copy: https://opus4.kobv.de/opus4-bam/files/52714/Reuter_Simulative_Untersuchung_des_Bildrauschens.pdf (BAM repository; local: library/image-noise-dimensional-ct-simulation_reuter_2021.pdf and .txt)
- found: 2026-11-11 WebSearch "oar.ptb.de Computertomographie Röntgen Spektrum Strahlaufhärtung Messunsicherheit Dissertation"
- areas: P0-08, P0-06, P0-07
- summary: CTSimU project (FAU, BAM, PTB). Isolates projection noise as the only influence in a simulated CT of a prismatic test body with 30 geometry elements and 52 measurands (form, orientation, location, sizes, distances, torus radii) in titanium and aluminium; 20 repeat simulations per noise level to obtain the spread of each measurand.
  Gives a physical rationale for the noise model: Poisson shot noise from the source and interactions, plus electronic/thermal noise, approximated by a normal distribution; SNR set at free beam (SNR_max) and scaled with the square root of local intensity; no intensity-independent noise term.
- concepts: Bildrauschen (image noise); Schrotrauschen (shot noise, Poisson); SNR = µ/σ per pixel, CNR = (µ_object − µ_background)/(σ_object + σ_background); SNR ∝ √intensity; repeat-simulation (Wiederholsimulation) to separate one influence quantity; CT measurement uncertainty per VDI/VDE 2630-2.1 needs ≥ 20 repeat measurements.
- inputs/outputs: simulated projections with controlled SNR → measurand mean deviations and standard deviations.
- materials/conditions: Ti (4.5 g/cm³) and Al (2.7 g/cm³) test body 22.2 × 21.8 × 15.0 mm; monochromatic 150 keV point source; SDD 1000 mm, SOD 100 mm (M = 10); 1000 × 1000 pixels of 0.4 mm; 40 µm voxels; 1500 projections over 360°; ideal energy-integrating detector; no scatter (as stated).
- reported-results: Eight noise levels from SNR_max ≈ 1413 down to ≈ 177 (CNR 174 → 22 for Ti; Al scenarios lower CNR, e.g. 53 vs 85 and 16 vs 25 at equal SNR); form deviations (cylindricity, flatness, roundness, sphericity) increased in mean with falling SNR, while sizes and distances mainly increased in spread; Ti gave better CNR than Al at the same SNR because of higher contrast (as stated).
- stated-limitations: Idealised simulation (monochromatic, no scatter, no blur, no constant noise term); single influence only; interactions between influences not studied.
- implementations-mentioned: aRTist 2.10 (BAM simulation software; named only).
- follow-up: Hiller et al. and Matern et al. (noise vs sphere form error); noise-influence-xct-uncertainty-review_rodriguezsanchez_2020; physical-effects-dimensional-deviations-simulation_yosifov_2026; ctsimu2-realistic-simulation_reuter_2023.

### multienergy-ct-medipix-detectors-thesis_kozhevnikov_2019
- cite: Кожевников Д.А. [Kozhevnikov, D.A.] (2019). Развитие метода мультиэнергетической рентгеновской томографии с применением детекторов на основе микросхем семейства Medipix. Диссертация на соискание учёной степени кандидата физико-математических наук (01.04.01), Объединённый институт ядерных исследований (JINR), Дубна.
- title-orig: Развитие метода мультиэнергетической рентгеновской томографии с применением детекторов на основе микросхем семейства Medipix
- title-en: Development of multi-energy X-ray tomography using detectors based on Medipix-family chips
- lang: ru
- type: thesis-phd
- tier: T2
- copyright: FR (thesis PDF on the defence-council host inp.nsk.su; standard "На правах рукописи" heading; no other restriction found)
- read-copy: https://inp.nsk.su/images/diss/Kozhevnikov_disser.pdf (thesis as submitted; local: library/multienergy-ct-medipix-detectors-thesis_kozhevnikov_2019.pdf and .txt)
- found: 2026-11-11 WebSearch (Russian) "cyberleninka.ru статья рентгеновская вычислительная томография рассеянное излучение детектор моделирование промышленная"
- areas: P0-08, P1-07
- scope-note: samples are largely biomedical contrast phantoms (out of scope as applications); recorded for the photon-counting detector physics (charge sharing, energy calibration, sensor-material/thickness choice), which transfers to industrial spectral CT.
- summary: Hybrid pixel photon-counting detectors (Medipix/Timepix with Si, GaAs, CdTe sensors) for multi-energy CT: Monte Carlo model of the pixel response validated on a GaAs Timepix; energy-threshold equalisation using the endpoint (edge) of the X-ray tube spectrum instead of preamplifier noise; a three-layer Si/GaAs/CdTe stacked detector for more energy bins;
  material decomposition by fitting energy-dependent attenuation to basis materials; mechanical alignment and geometric calibration of a spectral micro-CT.
- concepts: гибридный полупроводниковый детектор (hybrid semiconductor pixel detector); счёт фотонов (photon counting); энергетические пороги (energy thresholds) and their equalisation; эффект разделения заряда (charge sharing) — shown to be driven mainly by charge diffusion during drift; наложение событий (pile-up); край спектра рентгеновской трубки (tube-spectrum endpoint as an energy reference);
  sensor materials Si, GaAs, CdTe/CZT and thickness vs absorption; basis-material decomposition (базовые вещества).
- materials/conditions: 90–160 keV range for the stacked detector; GaAs 500–1000 µm at −500 to −900 V bias; up to 8 energy measurements per scan (as stated).
- reported-results: Optimal layer thicknesses for 90–160 keV: Si 300 µm, GaAs 500 µm, CdTe 2000 µm; tube-edge threshold equalisation improved energy resolution about 2.5× (20–55 keV, 1000 µm GaAs, −600 V) and about 11 % on the In Kα line (500 µm GaAs, −900 V); simulated pixel response agreed with measurement; geometric calibration gave about 80 µm resolution (as stated).
- stated-limitations: Low-flux laboratory conditions; contrast-agent phantoms rather than engineering materials.
- follow-up: photon-counting-ct-element-discrimination-cdte_shibuya_2025; Medipix/Timepix collaboration papers on charge sharing (P1-07 leads).

### prefilter-tube-voltage-optimisation-simulation_mueller_2021
- cite: Müller, J.; Herold, F.; Schneider, T. (2021). Methode zur Optimierung der Bildqualität mittels Simulation geeigneter Röntgenparameter. DGZfP-Jahrestagung 2021, Poster 14.
- title-orig: Methode zur Optimierung der Bildqualität mittels Simulation geeigneter Röntgenparameter
- title-en: Method for optimising image quality by simulating suitable X-ray parameters
- lang: de
- type: conference
- tier: T3 (abstract + poster)
- copyright: OL:CC-BY-ND-4.0 (licence printed on the paper)
- read-copy: https://jt2021.dgzfp.de/portals/jt2021/bb176/inhalt/p14.pdf (proceedings host; local: library/prefilter-tube-voltage-optimisation-simulation_mueller_2021.pdf and .txt)
- found: 2026-11-11 WebSearch "maximale durchstrahlbare Wandstärke Stahl Aluminium Röhrenspannung Computertomographie Tabelle Dissertation pdf"
- areas: P0-08, P1-04
- summary: Authors employed by an X-ray system maker (allowed under § 4.3; only the method and physics are recorded). Chooses pre-filter material/thickness (in 0.5 mm steps, combinations of 2–3 materials) and tube voltage by simulation (BAM aRTist), using a quality function built from two criteria:
  the beam-hardening "absorption ratio" (effective attenuation coefficient at the full penetrated length d divided by that at 1 % of d — 1 for no hardening) and the signal loss caused by the filter; the detector must stay in its linear range at a minimum signal level. Checked on an aluminium step wedge in simulation and experiment.
- concepts: Vorfilter (pre-filter) and Röhrenspannung (tube voltage) selection; effective µ(z) along penetrated length as a beam-hardening measure (µ(d)/µ(0.01·d)); Signalverlust (signal loss, longer exposure) as cost; Durchstrahlung (penetrated thickness); scatter as cause of simulation–measurement differences.
- materials/conditions: 200 µm-pitch flat panel; 20 mm Al with an optimal 0.5 mm steel filter in the example (as stated).
- reported-results: Example filter/voltage options (as stated, examples not general limits): Inconel 718, 25 mm: Sn 4 mm + Mo 0.5 mm at 450 kV; steel, 30 mm: Pb 2 mm + Sn 2 mm at 450 kV; titanium, 40 mm: Sn 2.5 mm at 340 kV; aluminium, 60 mm: Mo 0.5 mm + Al 0.5 mm at 210 kV.
- stated-limitations: Poster-level detail; simulated and real absorption ratios differ through scatter.
- implementations-mentioned: aRTist (BAM; named only).
- follow-up: digital-industrial-radiology-training-guidelines_iaea_2015 (radiographic kV–thickness chart); Dewulf 2022 penetration table (P0-08 digest).
