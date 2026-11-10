# P0-10 — Defect taxonomies by material and process — digest

pass-state: snowball complete 2026-11-10
progress: snowball pass finished with 28 new entries (67 in sources.md), 2 exclusions, about 15 access-blocked leads logged.
Services used in the snowball: OpenAlex (worked until its anonymous daily budget ran out, then HTTP 429), Crossref, ÚNMS SR API, NCBI efetch (PMC),
J-STAGE, standards.nasa.gov, ecss.nl, IntechOpen, HAL, WebSearch/WebFetch.
Seed pass: complete 2026-11-08 (39 entries).

## L3 area overview

Scope: defect vocabularies, classification schemes and acceptance criteria per manufacturing process,
plus cross-process NDE flaw-size and terminology frameworks. Detection algorithms are recorded only as P1-14 leads.

Coverage by process after seed + snowball (slugs in sources.md):
- Fusion and pressure welding: full ISO chain as PW stubs (ISO 6520-1/-2, 5817, 10042, 13919-1/-2, 17635, 10675-1/-2).
- Welding of thermoplastics (new): EN 16296 quality levels B/C/D (PW), same structure as ISO 5817.
- Brazing: ISO 18279 (PW). Soldering: see electronics.
- Adhesive bonding (new): review mapping kissing bond, porosity vs voids, poor cure, bond-line thickness to failure zones (dachev 2025, CC BY);
  NASA-STD-8739.1B bond-line voiding requirement; ASTM D5573 failure modes (designation only). No bonding acceptance standard found.
- Casting: ASTM reference-radiograph families, EN 12681, BDG/VDG P 201–203, CIATF atlas, sika 2020, shimoda 1972 (seed);
  die casting (new): blow hole vs shrinkage porosity by pore-outline fractal dimension (hangai 2006), macro porosity defined by visual detectability
  and stochastic (blondheim 2021, abstract only), NADCA standards and Porosity Guidebook recorded as PW leads. Investment casting: still nothing usable.
- Bulk forming (new): central bursting / chevron cracks in drawing and extrusion (moritoki 1990; Avitzur 1968 PW lead);
  Al forging folds/laps, flow-through, vortex instability with a three-type fold classification (wang 2026, CC BY); EN 10228-1/-3 forging NDT (PW);
  ISO 6157 fastener discontinuities (seed). Rolling (new): EN 10163-1/-2/-3 surface discontinuity depth/area limits (PW).
  Extrusion of aluminium profiles (seam/charge welds, back-end defect, streaks) and sheet forming (wrinkling, splits, springback, surface lows): no usable free source found.
- Machining (new): burr classification by location and by cross-section mechanism (hashimura 1999); surface-integrity founding report (koster 1970, PD, bot-walled);
  ISO 8785 (seed) and ISO 13715 (held in P0-02). Machining-induced subsurface defects still lack a readable source.
- Additive manufacturing, metal: TR 52905, TR 52906, 52900 (PW), NASA-STD-6030, waller 2014 (seed); MSFC-STD-3716 (new, PD: L-PBF planar defects along the
  build plane with low contained volume; weld/casting classes said not to apply). AM CT standards such as ASTM E3166 are held in P0-07 (cross-reference).
- Additive manufacturing, polymer (new): FFF defect groups and void origins (wickramasinghe 2020, CC BY); FFF composite intra-/inter-bead voids and
  macro/meso/micro-scale voids (ashebir 2024, CC BY); Erokhin 2023 FFF defect classification blocked. Polymer powder bed fusion: leads only.
- Composites: seed sources plus leads (Potter 2008, Belnoue 2017 AFP, Talreja chapter) that are walled; HAL copy of the preforming classification excluded (Springer AM terms).
- Polymer injection moulding: kato 2024, hamano 2023 (seed). Elastomer moulding: yamaguchi 2017 (seed) and mizumoto 2009 (new; appearance, dimensional and
  rubber–metal bonding defects with causes, incl. backrind, bare, flow mark, knit defects).
- Powders (PM, MIM, CIM): seed CT papers plus PIM stage-wise defects (gonzalez-gutierrez 2012, CC BY: segregation, bloating, blistering, slumping, cracks),
  ISO 3252 vocabulary and MPIF 35 (material property standard, no defect content seen).
- Ceramics and glass: NIST SP 960-16 (seed), EN 843-6 (PW); glass products (new): EN 572-2 float glass, ISO 12543-6 laminated glass appearance,
  ISO 10110-7 surface imperfections and ISO 10110-18 bulk imperfections (bubbles, inclusions, striae; volumetric acceptance), all PW.
- Coatings and thermal spray (new): ISO 14917, ISO 14923, ISO 4628 series (PW). No readable defect classification for sprayed coatings found.
- Foams: no usable source; one foam-casting defect paper excluded (ip-restricted).
- Electronics: ECSS-Q-ST-70-61C and ghaffarian 2012 (seed); PCB fabrication (new): ECSS-Q-ST-70-60C Rev.1 (FR; defect definitions and per-feature acceptance by
  microsection; no X-ray method); IEC 61191-6 BGA/LGA void criteria tied to thermal-cycle life with an X-ray method (PW); IPC designation-only.
- Assembly (new, partial): NASA-STD-8739.1B (staking, bonding, coating, encapsulation bubbles/voids with numeric limits) and NASA-STD-8739.4A
  (crimp, harness, strand and insulation-gap criteria). Mechanical-assembly defects (missing or misplaced parts, fastener seating, gaps, interference)
  remain without any source; NASA-STD-5020 (threaded fastening) is the only lead.
- Cross-process: NASA-STD-5009C, EN 1330-2, ASTM E1316 (seed).

Thin processes, in rough order of thinness after this pass:
mechanical assembly (none); foams (none); sheet forming and aluminium extrusion (none readable); thermal-spray coatings (standards only);
investment casting (none); polymer powder bed fusion (leads only); machining subsurface damage (one blocked report); adhesive bonding acceptance (none).

Cross-cutting observations (documented, not judged):
- Two layers recur in every process: a taxonomy layer and an acceptance layer. The B/C/D quality-level pattern of ISO 5817 recurs in ISO 10042, 13919, 18279
  and EN 16296 (polymer welds); graded reference images recur in ASTM casting radiographs and ISO 4628 coatings; per-feature tables with an inspection
  method recur in ECSS-Q-ST-70-60C and the NASA workmanship standards.
- Several schemes classify by mechanism or cause rather than appearance: fold types in forging (wang 2026), burr cross-section types (hashimura 1999),
  blow hole vs shrinkage (hangai 2006), inter-/intra-bead voids (ashebir 2024), feature vs defect (ashebir 2024), static vs kinematic bifurcation for central bursts (moritoki 1990).
- Size-scale vocabularies differ: macro/meso/micro voids by visibility (composites), macrovoids 10 µm to several hundred µm vs planar microvoids (IEC 61191-6),
  macro porosity defined by the visual detectability limit (blondheim 2021).
- Acceptance limits found in this pass are again mostly 2D or visual (microsection, visual inspection, projected X-ray); volumetric criteria appear in
  ISO 10110-18 (bubbles and inclusions in optical material) and implicitly in NASA-STD-8739.1B (bubble diameter in encapsulation).
- MSFC-STD-3716 and NASA-STD-6030 both state that weld and casting defect classes do not carry over to L-PBF; MSFC-STD-3716 adds that L-PBF planar defects
  have little contained volume and limited Z-height, which it says challenges radiography and CT.
- Some die-casting OEM porosity standards are said to be confidential (blondheim 2021 snippet), so published thresholds are rare.

Open questions (documented, not answered):
- Crosswalk between ISO 6520-1 numbering, ASTM casting categories, CIATF atlas groups and PN-85/H-83105 (no source yet).
- Whether ISO 10110-18 grades map to any CT-measurable volumetric quantity; whether IEC 61191-6 criteria use void area % or diameter.
- How EN 10228 quality classes and EN 10163 depth limits relate to volumetric indications.
- What mechanical-assembly defect classes FAI programmes use (none found in literature or standards searched).

Leads noted for other areas (not searched here):
- P1-14 (detection): fractal pore-type classification (hangai 2006 and its 2007 companion), ML for rolled-strip surface defects, AFP and drilling defect detection,
  micro-CT of FFF composites (ashebir 2024), CIRP 1993 ultrasonic evaluation of central bursts.
- Proposed P0-13 (fracture-mechanics acceptance): MSFC-STD-3716 Class A crack-like defect treatment; Talreja chapter on effects of composite defects.
- Proposed P0-14 (volumetric vs 2D acceptance): ISO 10110-18 (volumetric), IEC 61191-6 (X-ray, life-based), ECSS-Q-ST-70-60C (microsection-only).

Saturation estimate: not saturated overall, but this snowball pass reached diminishing returns.
Of the last ten distinct queries or snowball steps, about seven returned nothing new and relevant (OpenAlex forward cites of kato, hamano, quinn, ohashi;
investment-casting, thermal-spray, foam, sheet-forming, glass-container and assembly queries; Crossref references of mehdikhani), i.e. under ~30 % new.
Remaining gains are expected from the language sweeps (German VDG/DVS/VDI, Chinese GB/T, Russian GOST 19200, Polish PN, Japanese JIS) and gap fill
on assembly, foams, sheet forming, extrusion and investment casting, and from human-fetched blocked items.

## Terminology (original-language terms collected)

- English: imperfection, discontinuity, flaw, defect, indication, quality level (B/C/D), acceptance level, severity level, graded/ungraded reference radiograph,
  detrimental defect, critical initial flaw size, reliably detectable flaw size (a90/95), fracture origin, volume-/surface-distributed flaw, wrinkle, fibre-path defect, gap/overlap (AFP), void content.
- German: Unregelmäßigkeit (weld imperfection, EN ISO 5817 German title), Bewertungsgruppe (quality level), Volumendefizit (volume deficit, BDG P 202), Gussfehler, Porosität.
- French: défaut (de fonderie / de fabrication), niveau de qualité, défaut macroscopique / mésoscopique, plis, boucles, décohésion, ondulation dans le plan, trou (gap), recouvrement (overlap).
- Polish: wada odlewu (casting defect); PN-85/H-83105 "Odlewy. Klasyfikacja i terminologia wad".
- Slovak (portal titles): chyby zvarových spojov (weld imperfections), stupne kvality (quality levels).
- Japanese: 成形不良 (moulding defect), ヒケ (sink mark), ボイド / ヒケ巣 (void / shrinkage void), ウェルドライン, ジェッティング, 銀条 (silver streak), バリ (flash), ショートショット,
  反り (warpage), 金型汚染 (mould fouling), ベア, バックラインディング (backrinding), ブツ, フクレ (blister), 脱脂 / 脱バインダ (debinding), 焼結収縮 (sintering shrinkage),
  密度分布 (density distribution), 鍛造割れ, かぶりきず (lap), 焼割れ (quench crack), 偏析 (segregation), 非金属介在物 (non-metallic inclusion).

- Japanese (snowball): 中心割れ (central bursting), 内部割れ (internal crack), 引抜き / 押出し (drawing / extrusion), ブローホール (blow hole), 引け巣 (shrinkage porosity),
  内部鋳造欠陥 (internal casting defect), ばり / 出口ばり / 入口ばり (burr / exit / entrance burr), 練りゴム (rubber compound), スコーチ (scorch), ベア (bare, non-fill depression),
  フローマーク (flow mark), 融合部の不良 (knit defect), バックラインド (backrind), 界面はく離 (interfacial separation), 寸法不良 (dimensional defect).
- English (snowball): intra-/inter-bead void, staircase effect, kissing bond, weak bond, poor cure, bond line thickness, central burst / chevron crack, fold / lap,
  flow-through defect, build anomaly, witness line, laminar defect, contained volume, resin void, wedge void, measling, crazing, smear, wicking, nail heading,
  hole-wall pull-away, pad lift, birdcaging, insulation gap, pinhole, bloating, slumping, sagging, macro porosity, dig, edge chip, striae, stones.
- Slovak (portal scope texts): necelistvosti (discontinuities), nedokonalosti a chyby (imperfections and defects), optické a vizuálne chyby (optical and visual faults).

## L2 topic digests

### Taxonomy (classification) documents by process
- Fusion/pressure welding: iso-6520-1-fusion-weld-imperfections_iso_2007, iso-6520-2-pressure-weld-imperfections_iso_2013.
- Brazing: iso-18279-brazed-joint-imperfections_iso_2023.
- Casting: international-atlas-casting-defects_rowley_1974; open-atlas-defects-cast-iron_sika_2020 (compares Polish, French, English/German schemes);
  astm-casting-reference-radiograph-family_astm_2020 (categories A–G for steel); astm-e505-e155-light-alloy-casting-radiographs_astm_2022; defects-cast-forged-steel-products_shimoda_1972.
- AM: iso-astm-tr-52905-am-defect-detection_iso_2023; iso-astm-52900-am-vocabulary_iso_2021 (process categories); nasa-std-6030-am-requirements-spaceflight_nasa_2021 (detrimental-defect examples).
- Composites: voids-frp-composites-review_mehdikhani_2019 (voids); consolidation-defect-generation-thick-composites_belnoue_2018 (wrinkles; Potter taxonomy lead);
  defauts-mesoscopiques-mise-en-forme_allaoui_2014 (macro/meso preforming defects); defauts-placement-robot-composites_mechin_2019 (AFP gaps/overlaps).
- Polymer and elastomer moulding: injection-molding-defects-introduction_kato_2024 (by process stage); rubber-forming-troubles-mold-pollution_yamaguchi_2017.
- Powders: metal-powder-injection-molding-advance_nishiyabu_2009 (by stage); debinding-powder-compacts-xct_arakawa_1997; density-distribution-powder-compacts-xct_ohashi_1995.
- Ceramics and glass: fractography-ceramics-glasses_quinn_2026.
- Formed fasteners: iso-6157-fastener-surface-discontinuities_iso_1988.
- Surfaces (any process): iso-8785-surface-imperfections_iso_1998.
- Electronics: ecss-q-st-70-61c-high-reliability-assembly_ecss_2022 (rejection lists); 3d-xray-ct-bga-cga-workmanship-defects_ghaffarian_2012 (defect types vs detectability);
  ipc-electronics-acceptability-standards_ipc_2024 (citation only).
- Terminology: en-1330-2-ndt-common-terms_cen_1998; nasa-std-5009c-nde-fracture-critical_nasa_2023 (flaw types: naturally occurring, simulated fabricated, simulated induced).

### Acceptance criteria and quality classes
- Quality levels B/C/D by imperfection dimension: iso-5817-weld-quality-levels_iso_2023, iso-10042-aluminium-weld-quality-levels_iso_2018, iso-13919-beam-weld-quality-levels_iso_2019, iso-18279 (brazing).
- NDT acceptance levels linked to quality levels: iso-17635-ndt-welds-general-rules_iso_2025, iso-10675-rt-weld-acceptance-levels_iso_2021.
- Comparison with graded images (severity 1–4 or 1–5): ASTM casting families (two entries).
- Porosity classes for castings: bdg-vdg-p201-p202-p203-casting-porosity_bdg_2010 (2D in P 201/P 202; CT in P 203).
- Volume % and pore-size thresholds as examples (L-PBF): nasa-std-6030 (0.25 % by volume, 100 µm, five layer thicknesses; stated as examples).
- Rejection lists with % void area: ecss-q-st-70-61c (25 % cumulative, 10 % single through-void, 2D X-ray basis); IPC (not readable).
- Fracture-mechanics acceptance (flaw must be detectable at 90/95 POD): nasa-std-5009c, nasa-std-6030 (Class A), nde-additive-manufacturing-state-discipline_waller_2014.
- Composites: void-content measurement standards only (composite-void-content-test-standards_iso_1990); the acceptance limits sit in non-public material/process specifications.
- Workmanship/disposition classes: sika 2020 (C-I to C-III), NASA MRB disposition (return, rework, use-as-is, scrap).

### Defect quantities that CT would have to measure (as named by the sources)
- Porosity fraction (projected % area in welds and castings; volume % in AM; void content by volume in composites); individual pore size; pore type/shape descriptors (NIST AM alumina pore types).
- Density distribution and gradients (PM compacts: ohashi 1995; debinding: arakawa 1997).
- Planar defects: cracks, lack of fusion, laps, cold shuts, delaminations — several sources state CT limits for cracks oriented unfavourably (waller 2014, ghaffarian 2012).
- Geometric defects: wrinkles/waviness (composites), gaps/overlaps (AFP), warpage and dimensional defects (moulding, MIM), misalignment and bridges (electronics).
- Inclusions and foreign matter: high-density inclusions (EBM Ti, waller 2014), sand/slag (castings), FOD (ECSS), foreign material (ASTM E505).

### CT-specific items in this area
- BDG P 203 (CT porosity in Al/Mg/Zn castings), ISO/ASTM TR 52905 (XCT trials and Annex E parameters), NASA-STD-5009C NER 24 (CT needs a POD study),
  hamano 2023 (CT void volume, 25–90 µm voxels), ohashi 1995 and arakawa 1997 (CT density), ghaffarian 2012 (3D X-ray of BGA/CGA).

### Leads for P1-14 (detection), not followed here
- MIL-HDBK-1823A POD; NASA/TM-20220003648 (POD similarity guidebook); ZAero in-line AFP inspection; casting-defect image-classification papers in Crossref results; star artefact and à-la-carte artefact in TR 52905 (also P0-08).

### Leads for the next passes
- Standards: ISO 4993 (RT of steel castings), EN 1369/1371/12680/12454 (other founding NDT), ISO 10110-7 (optical surface imperfections), EN 843-6 (ceramic fractography), ASTM C1322,
  ECSS-Q-ST-70-60C (PCB), IEC 61191 series, MPIF Standard 35, ISO 13715 (edges/burrs), EN 10228 series (forgings), ASTM E3166, ASTM E2533, MSFC-STD-3716, PN-85/H-83105, GOST casting-defect standards (e.g. ГОСТ 19200), STN 42 1240.
- Literature: Potter et al. 2008 Compos. A 39(9) and Potter 2009 ICCM-17 composites defect taxonomy; Mesogitis et al. 2014 review (Cranfield copy bot-walled);
  doi:10.21741/9781644901038-9 (casting classification applied to MMCs, BW); HAL hal-04695282 (preforming defects classification chapter); Seikei-Kakou 36(4) special issue remaining articles;
  Investment Casting Institute online atlas; Donohue & Frye 1999.

### Snowball additions 2026-11-10 (grouped by topic)
- Taxonomy by mechanism or origin: central-bursting-drawing-extrusion_moritoki_1990; al-forging-flow-line-defects-review_wang_2026 (fold types);
  burr-classification-face-milling_hashimura_1999; pore-defects-die-casting-fractal_hangai_2006; fdm-polymer-composite-defects-review_wickramasinghe_2020;
  mex-frtp-multiscale-defects-detection_ashebir_2024; pim-metal-ceramic-parts_gonzalez-gutierrez_2012 (by process stage);
  adhesive-bonding-mechanisms-defects-review_dachev_2025 (by failure zone); rubber-mould-forming-troubles_mizumoto_2009 (by appearance/dimension/bond, with causes).
- Quality levels and acceptance tables: en-16296-thermoplastic-weld-imperfections_cen_2021 (B/C/D); en-10163-hot-rolled-surface-discontinuities_cen_2004 (depth/area);
  en-572-2-float-glass-defects_cen_2012; iso-12543-6-laminated-glass-appearance_iso_2021; iso-10110-7-18-optical-imperfections_iso_2017 (surface and bulk);
  ecss-q-st-70-60c-pcb-qualification-procurement_ecss_2025 (per feature, microsection); iec-61191-6-bga-lga-void-criteria_iec_2010 (life-based, X-ray);
  nasa-std-87391b-polymeric-application-electronics_nasa_2016 and nasa-std-87394a-crimping-cables-harnesses_nasa_2016 (assembly workmanship);
  msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017 (L-PBF NDE and build anomalies); en-10228-steel-forgings-ndt_cen_2016.
- Rating scales for defect quantity and size: iso-4628-coating-defect-designation_iso_2016.
- Vocabularies: iso-3252-pm-vocabulary_iso_2023; iso-14917-thermal-spray-terminology_iso_2017; en-843-6-ceramics-fractography_cen_2009.
- Material specifications without defect content: mpif-standard-35-pm-materials_mpif_2024; iso-14923-thermal-spray-coating-characterization_iso_2003 (title-level).
- Definitions of porosity scale by detectability: macro-porosity-formation-hpdc_blondheim_2021 (abstract only); ashebir 2024; IEC 61191-6.
- Blocked but central (see log): koster 1970 (DTIC 403), Aurich 2009 CIRP burrs (eScholarship), Erokhin 2023 FFF classification (ChemRxiv 403),
  Potter 2008 and Belnoue 2017 (Bristol Pure behind Cloudflare), Thor 2020 waviness classification (OPUS Augsburg timeout, MDPI 403), Avitzur 1968 (PW),
  Valberg 2002 extrusion welds (PW), Le Saux 2010 elastomer defect population (PW), NADCA Product Specification Standards and Porosity Guidebook (PW).

