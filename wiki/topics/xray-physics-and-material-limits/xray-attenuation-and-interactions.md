[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › X-ray attenuation and interaction data

# X-ray attenuation and interaction data

X-rays lose intensity in matter because single photons are absorbed or knocked off course, and how often that happens depends on photon energy, on the elements present and on density.
Public databases tabulate these interactions for every element and mixture, and every model of CT signals, [beam hardening](../../glossary/b.md#beam-hardening) or penetration starts from them.

## In brief

- A narrow beam weakens exponentially with the material it crosses ([Beer-Lambert law](../../glossary/b.md#beer-lambert-law)); the rate is the [attenuation coefficient](../../glossary/a.md#attenuation-coefficient).
- Four processes add up: [photoelectric absorption](../../glossary/p.md#photoelectric-absorption), [Rayleigh scattering](../../glossary/r.md#rayleigh-scattering), [Compton scattering](../../glossary/c.md#compton-scattering) and [pair production](../../glossary/p.md#pair-production).
- Which process dominates depends on energy and [atomic number](../../glossary/a.md#atomic-number): absorption at low energy, Compton from a few hundred keV, pair production at MeV.
- Values for compounds and mixtures are sums of element values weighted by [mass fraction](../../glossary/m.md#mass-fraction).
- The main tables are public US government data (XCOM, the Hubbell–Seltzer tables, EPDL97) or hosted by NIST (FFAST).
- All of them treat atoms as isolated: structure near [absorption edges](../../glossary/a.md#absorption-edge) that depends on the solid is not modelled.
- Stated uncertainties are a few percent in the energy range of industrial CT, and much larger near edges and below 1 keV.

## Attenuation of a narrow beam

- For a narrow beam in "good geometry" the transmitted fraction is I/I0 = exp(−(μ/ρ)ρt), with μ/ρ the mass attenuation coefficient and ρt the [mass thickness](../../glossary/a.md#areal-density) [Hubbell & Seltzer 2004](../../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md).
- μ/ρ is the total cross section per atom divided by the atomic mass; the total sums photoeffect, coherent and incoherent scattering, and pair and triplet production [Hubbell & Seltzer 2004](../../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md).
- The [mixture rule](../../glossary/m.md#mixture-rule) (Bragg additivity) adds element values by mass fraction and assumes a homogeneous material [Hubbell & Seltzer 2004](../../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md) [Berger et al. 2010](../../sources/x/xcom-photon-cross-sections_berger_2010.md).
- The same tables give the mass energy-absorption coefficient, the share of energy left in the material; it matters for dose and [air kerma](../../glossary/a.md#air-kerma) rather than for transmission [Hubbell & Seltzer 2004](../../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md).
- A CT beam is [polychromatic](../../glossary/p.md#polychromatic) and partly scattered, so real [projections](../../glossary/p.md#projection) depart from this law; see [Beam hardening: physics and artefacts](beam-hardening-physics.md) and [Scatter physics](scatter-physics.md).
- One densitometry report lists the conditions for using the law: a narrow beam, negligible small-angle [scatter](../../glossary/s.md#scatter), no [dead time](../../glossary/d.md#dead-time) or [pile-up](../../glossary/p.md#pile-up), and enough counts [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md).

## The interaction processes

- In [photoelectric absorption](../../glossary/p.md#photoelectric-absorption) the photon disappears and frees an inner electron; the cross section jumps at each absorption edge (K, L1–L3, M1 and so on) [Berger et al. 2010](../../sources/x/xcom-photon-cross-sections_berger_2010.md).
- [Rayleigh scattering](../../glossary/r.md#rayleigh-scattering) (coherent) changes the photon's direction without energy loss; [Compton scattering](../../glossary/c.md#compton-scattering) (incoherent) passes part of its energy to an electron [Cullen et al. 1997](../../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md).
- [Pair production](../../glossary/p.md#pair-production) in the field of a nucleus or an electron starts above 1.022 MeV and adds 511 keV annihilation photons to the scatter [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md).
- Photonuclear absorption is left out of all the tables. Its stated size differs by source:
  - a few percent at 5–30 MeV [Berger et al. 2010](../../sources/x/xcom-photon-cross-sections_berger_2010.md);
  - up to about 5–10 % of the total in a narrow band between 5 and 40 MeV [Hubbell & Seltzer 2004](../../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md) [Cullen et al. 1997](../../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md).
- Energy regimes, as one multi-energy radiography paper describes them: photoeffect and Compton at tens to hundreds of keV, Compton and pair production at a few MeV [Naydenov et al. 2005](../../sources/m/multi-energy-radiography-theory_naydenov_2005.md).
- From about 0.5 to 4 MeV Compton scattering dominates for most elements, so attenuation curves look alike and say little about the element [Gilbert et al. 2025](../../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md); see [Material discrimination, dual energy and photon counting](material-discrimination-and-spectral-detection.md).
- At 450 kV Compton scattering already dominates in dense metal parts [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md).
- An industrial CT review notes that at MeV energies μ varies little with energy [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md).

## Public data sources

### XCOM

- Web program and database from NIST for any element (Z = 1–100), compound (by formula) or mixture (by mass fractions), 1 keV to 100 GeV [Berger et al. 2010](../../sources/x/xcom-photon-cross-sections_berger_2010.md).
- It returns each partial cross section and the total with and without coherent scattering, and adds energies just above and below every edge.
- It gives no energy-absorption coefficients. Public domain.

### Hubbell–Seltzer tables

- μ/ρ and μen/ρ for Z = 1–92 and 48 compounds and mixtures, 1 keV to 20 MeV, with values at every edge [Hubbell & Seltzer 2004](../../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md).
- Table 1 gives Z/A, mean excitation energy and density per element; the mixtures are mostly of dosimetric interest, with a few engineering materials such as glass, polyethylene and PMMA.

### FFAST

- Theoretical tables of the complex atomic form factor, photoelectric attenuation and an estimate of scattering for Z = 1–92, from about 1–10 eV up to 0.4–1 MeV [Chantler 2026](../../sources/x/xray-form-factor-attenuation-ffast_chantler_2026.md).
- Version 2.0 added compounds and linear coefficients; version 2.2 (May 2026) made results downloadable. The two journal papers behind it were not read.

### EPDL97

- The evaluated photon library used by [Monte Carlo transport codes](../../glossary/m.md#monte-carlo-simulation), Z = 1–100, 1 eV to 100 GeV [Cullen et al. 1997](../../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md).
- It holds subshell photoionisation, coherent and bound Compton scattering, pair and triplet production, form factors and the mean energies of secondary particles.

### Line and edge energies

- Energies of K and L transitions for Z = 10–100, with experimental absorption-edge energies [Deslattes et al. 2005](../../sources/x/xray-transition-energies_deslattes_2005.md).
- They give the [characteristic lines](../../glossary/c.md#characteristic-radiation) of tube targets (W, Mo, Cu, Ag, Rh), fluorescence of elements in a part, and the edge positions used in spectral work.

### Software

- [xraylib](../../software/xraylib.md) is an open C library with many language bindings for cross sections, line and edge energies and attenuation coefficients of elements and compounds; its licence is recorded as BSD-3-Clause-style.
- Spectrum and simulation tools draw on these data; see [X-ray tubes and spectrum models](xray-tubes-and-spectrum-models.md) and [Simulation tools for X-ray physics](xray-simulation-tools.md).
- The research names further tables only as leads, for example Henke et al. 1993 for low energies, cited in a CT methods primer that was itself not read [Withers et al. 2021](../../sources/x/xray-computed-tomography-primer_withers_2021.md).

## Accuracy and limits of the data

- All the tables model cold, neutral, isolated atoms; solid-state and chemical effects near edges are not represented [Berger et al. 2010](../../sources/x/xcom-photon-cross-sections_berger_2010.md) [Cullen et al. 1997](../../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md).
- Edge fine structure depends on chemistry, phase and temperature; the Hubbell–Seltzer tables use a sawtooth edge model [Hubbell & Seltzer 2004](../../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md).
- EPDL97 states rough maximum photoionisation uncertainties by energy band [Cullen et al. 1997](../../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md):
  - 5 % at 1–5 keV, 2 % at 5–100 keV, 1–2 % at 0.1–10 MeV;
  - large-angle coherent scattering from form factors may be off by up to a factor of 2;
  - the data are safe down to about 1 keV.
- FFAST states 2–3 % for f2 and photoelectric attenuation above 200 keV and 10–20 % for solids within about 10 % of a K edge [Chantler 2026](../../sources/x/xray-form-factor-attenuation-ffast_chantler_2026.md).
  - Its abstract reports discrepancies of up to 200 % between theoretical approaches at 1–3 keV for many elements.
- XCOM omits a renormalisation of the photoeffect that would change it by no more than 10 % above 1 keV; its compound values near edges are less accurate [Berger et al. 2010](../../sources/x/xcom-photon-cross-sections_berger_2010.md).
- The Hubbell–Seltzer tables and XCOM interpolate differently, giving small differences near the M and N edges of heavy elements [Hubbell & Seltzer 2004](../../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md).
- Attenuating a real part needs its composition and density. The research holds only generic tables; per-alloy and per-polymer data were proposed as a separate subject and not collected ([Beam-hardening correction and material data](../../stages/beam-hardening-reprojection-and-material-data.md)).

## Gaps and open questions

- Which [uncertainty](../../glossary/u.md#uncertainty) to attach to attenuation data in the 20–600 keV range used by industrial CT.
- Composition and density data for real engineering alloys, polymers, ceramics and fillers are not in the research.
- Near-edge structure that depends on the solid is in no table.

## See also

- [Beam hardening: physics and artefacts](beam-hardening-physics.md) — what a polychromatic beam does to these exponential laws.
- [X-ray tubes and spectrum models](xray-tubes-and-spectrum-models.md) — where the photon energies come from.
- [Beam-hardening correction and material data](../../stages/beam-hardening-reprojection-and-material-data.md) — material data as an input to correction.
- [Material discrimination, dual energy and photon counting](material-discrimination-and-spectral-detection.md) — using the energy dependence to tell materials apart.

## Sources

- [Ahmed & Song 2018](../../sources/b/beam-hardening-correction-methods-review_ahmed_2018.md) — A Review of Common Beam Hardening Correction Methods for Industrial X-ray Computed Tomography
- [Berger et al. 2010](../../sources/x/xcom-photon-cross-sections_berger_2010.md) — XCOM: Photon Cross Sections Database (version 1.5), NIST Standard Reference Database 8 (XGAM)
- [Chantler 2026](../../sources/x/xray-form-factor-attenuation-ffast_chantler_2026.md) — X-Ray Form Factor, Attenuation and Scattering Tables (FFAST), version 2.2, NIST Standard Reference Database 66
- [Cullen et al. 1997](../../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md) — EPDL97: the Evaluated Photon Data Library, '97 Version
- [Deslattes et al. 2005](../../sources/x/xray-transition-energies_deslattes_2005.md) — X-ray Transition Energies Database, NIST Standard Reference Database 128 (data last updated September 2005)
- [Gilbert et al. 2025](../../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md) — Advanced Methods for High Energy Radiography: Multi-energy radiography for materials discrimination feasibility report
- [Hubbell & Seltzer 2004](../../sources/x/xray-mass-attenuation-coefficients_hubbell_2004.md) — Hubbell, J.H.; Seltzer, S.M. (2004, v1.4; first issued 1995 as NISTIR 5632). Tables of X-Ray Mass Attenuation Coefficients and Mass Energy-Absorption Coefficien
- [Lassahn et al. 1979](../../sources/t/transmission-densitometry-xray-gamma_lassahn_1979.md) — X-ray and gamma ray transmission densitometry
- [Lifton et al. 2025](../../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) — Performance of a focused 2D anti-scatter grid for industrial X-ray computed tomography
- [Naydenov et al. 2005](../../sources/m/multi-energy-radiography-theory_naydenov_2005.md) — Multi-Energy Radiography Against Terrorism
- [Tisseur et al. 2018](../../sources/s/scatter-correction-high-energy-tomography_tisseur_2018.md) — Evaluation of a scattering correction method for high energy tomography
- [Withers et al. 2021](../../sources/x/xray-computed-tomography-primer_withers_2021.md) — X-ray computed tomography
- [xraylib](../../software/xraylib.md)

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L3 topic "Attenuation and interaction data"; terminology; open questions; L2 "Attenuation and interaction data" and "Penetration limits" (physics regimes)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08 (stated numbers, open questions); § 3.5 (material composition data); § 4 track T03 (absorbed material-data topic)
- [AREAS.md](../../../AREAS.md) — P0-08 scope note and the proposed material-data area

<!-- referenced-by:start -->
## Referenced by

- [Beam hardening: physics and artefacts](beam-hardening-physics.md)
- [Beam-hardening correction and material data](../../stages/beam-hardening-reprojection-and-material-data.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: R](../../glossary/r.md)
- [Material and defect coverage](../../threads/material-and-defect-coverage.md)
- [Material discrimination, dual energy and photon counting](material-discrimination-and-spectral-detection.md)
- [Materials and stability of reference objects](../reference-objects/artefact-materials-and-stability.md)
- [Simulation tools for X-ray physics](xray-simulation-tools.md)
- [Topics](../README.md)
- [X-ray physics and material limits](README.md)
<!-- referenced-by:end -->
