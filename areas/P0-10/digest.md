# P0-10 — Defect taxonomies by material and process — digest

pass-state: seed complete 2026-11-08
progress: seed pass finished with 39 entries in sources.md (no duplicates with P0-01..P0-06 found by grep).
Services used: ÚNMS SR API and previews, Crossref, HAL, NASA NTRS, standards.nasa.gov, J-STAGE, NIST nvlpubs, ecss.nl, WebSearch/WebFetch.
OpenAlex anonymous search was paused on 2026-11-08 ("Search temporarily unavailable"), so no OpenAlex snowballing was done.

## L3 area overview

Scope covered in the seed pass: defect vocabularies, classification schemes and acceptance criteria per manufacturing process,
plus cross-process NDE flaw-size and terminology frameworks. Detection algorithms are recorded only as P1-14 leads.

Coverage by process (slugs in sources.md):
- Fusion and pressure welding: full ISO chain recorded as PW stubs — taxonomy ISO 6520-1/-2, quality levels ISO 5817 (preview read), ISO 10042, ISO 13919-1/-2,
  NDT bridge ISO 17635, radiographic acceptance ISO 10675-1/-2. Densest process in this pass, but all PW.
- Brazing: ISO 18279 (PW). Soldering: through the electronics sources. Adhesive bonding: only the ISO 10365 lead (failure patterns after testing, not included).
- Casting: ASTM reference-radiograph family (E505/E155/E446/E186/E280/E192/E689/E802/E272/E310/E1320 and digital E2422/E2660/E2669/E2868/E2869/E2973/E3030/E3185) as two PW entries;
  EN 12681-1/-2 (PW); BDG/VDG P 201/P 202/P 203 porosity guidelines (PW; P 203 is the only CT-specific casting porosity guideline found);
  international casting atlas (Rowley 1974, PW); one free paper comparing Polish, French and English/German casting-defect classification structures (sika 2020);
  one free Japanese paper on cast and forged steel defects by stage (shimoda 1972).
- Additive manufacturing (metal): ISO/ASTM TR 52905 (preview read; defect classification and CT trials), TR 52906 (seeded flaws), ISO/ASTM 52900 (vocabulary), all PW;
  NASA-STD-6030 (PD, with example L-PBF detrimental-defect thresholds) and NASA AM NDE state-of-the-discipline report (PD). AM ceramics: NIST fractography guide (pore types). Polymer AM: nothing yet.
- Composites: void-content test standards (ISO 7822, EN 2564; ASTM D2734/D3171 by title only), most-cited void review (Mehdikhani 2019, BW),
  wrinkle formation in thick laminates (Belnoue 2018, CC BY), French sources on preforming defects (Allaoui 2014) and AFP gap/overlap defects (Méchin 2019, CC BY).
- Polymer injection moulding: Japanese review classifying defects by process stage (Kato 2024) and a CT-based void study in POM (Hamano 2023).
- Elastomer moulding: Japanese review with a table of rubber moulding troubles and causes (Yamaguchi 2017).
- Sintering of powders: CT density-distribution of PM compacts (Ohashi 1995), CT of debinding in alumina compacts (Arakawa 1997), MIM tutorial with stage-wise defect sources (Nishiyabu 2009).
- Ceramics and glass: NIST SP 960-16e4 (Quinn 2026, PD) — the most detailed free flaw taxonomy found in any material class.
- Forming and forging: ISO 6157-1/-2/-3 fastener surface discontinuities (PW) and the 1972 cast/forged steel paper; sheet forming, extrusion, rolling and drawing not covered.
- Machining: ISO 8785 GPS surface imperfections (PW) only; no free source on machining-induced defects (burrs, white layer, chatter marks, tears).
- Electronics manufacture: ECSS-Q-ST-70-61C (FR; explicit visual and X-ray rejection criteria, including void thresholds), JPL/NEPP CT report on BGA/CGA workmanship defects (FR),
  IPC standards citation-only (PW plus an AI-use prohibition).
- Assembly (as a process): nothing found; the Crossref query returned no relevant hits.
- Cross-process frameworks: NASA-STD-5009C (PD; reliably detectable flaw sizes, POD 90/95, Standard vs Special NDE, CT needs a POD study); EN 1330-2 and ASTM E1316 NDT terminology (PW / citation-only).

Thin processes, in rough order of thinness (for the next passes):
assembly (none); machining (one PW vocabulary standard); sheet forming / extrusion / rolling / drawing (none); polymer AM (none); glass (only via NIST);
elastomers (one source); adhesive bonding (lead only); PCB fabrication defects (IPC restricted; ECSS-Q-ST-70-60 not yet read); PM and MIM standards (MPIF 35, ISO PM standards not yet recorded);
foams, coatings and thermal spray, investment-casting atlas (Investment Casting Institute), die-casting-specific classifications (e.g. NADCA), wire/tube and wood-composite processes (none).

Cross-cutting observations (documented, not judged):
- Two layers recur in every process: a taxonomy layer (names and numbers of imperfection types) and an acceptance layer (size or severity limits per quality class).
  Welding separates them into different standards (ISO 6520 vs ISO 5817/10042/13919); castings combine them in graded reference images (ASTM) or guideline classes (BDG/VDG);
  electronics, ECSS and NASA-STD-6030 combine them in rejection-criteria lists.
- Existing acceptance criteria are mostly stated in 2D (radiographic projected area, % porosity in projection, surface sections, X-ray void % of joint area).
  CT-specific acceptance criteria were found only in BDG P 203 (casting porosity, PW) and implicitly in NASA-STD-6030 (volume %, pore size).
- Several sources state that welding and casting NDT acceptance criteria do not carry over directly to AM (NASA-STD-6030, TR 52905 introduction).
- Terminology differs by community: NDT (indication → imperfection/discontinuity → defect), fracture mechanics (flaw, critical initial flaw size), fractography (flaw, fracture origin; "defect" avoided), welding (imperfection; quality levels).
- Access walls: ASTM pages state a ban on AI use of ASTM standards and related material; IPC's 2024 statement bans AI and text/data mining of IPC standards and metadata.
  Both families are central to casting radiography and electronics, so even purchased copies would be human-read only.

Open questions (documented, not answered):
- How the ISO 6520-1 numbering, the ASTM casting categories, the CIATF atlas groups and PN-85/H-83105 map onto each other (no crosswalk found).
- Whether EN 12681 contains casting severity levels, and what P 203 specifies for CT voxel size, evaluation zones and porosity classes.
- Whether TR 52905 clause 6.2 classification matches the NASA-STD-6030 detrimental-defect list.
- How 2D acceptance limits (ISO 10675, ECSS 25 % void area, ASTM severity levels) relate to volumetric CT measures; no source addressing this conversion found.

Saturation estimate: not saturated. The seed pass reached one to five sources per process. Most queries still returned new and relevant items (well above 10 % new), except for assembly, forming and OSTI queries.
Snowball (OpenAlex when available), the language sweeps (German, Chinese, Polish, Czech, Russian casting and welding classifications especially) and gap fill are all still open.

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
