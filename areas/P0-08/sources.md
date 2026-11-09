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
