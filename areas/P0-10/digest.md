# P0-10 — Defect taxonomies by material and process — digest

pass-state: language-sweep complete 2026-11-11
language-sweep: 26 new entries (93 in sources.md); 0 exclusions; ~10 access-blocked leads (see log). Languages: zh, ru, de, ja, pl, ko, cs/sk, it; pt, es, fr searched with no includable result.
previous-pass: snowball complete 2026-11-10; snowball pass finished with 28 new entries (67 in sources.md), 2 exclusions, about 15 access-blocked leads logged.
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

Language-sweep additions 2026-11-11 (slugs in sources.md, sections "Language sweep 2026-11-11"):
- Casting: ISO/TR 16078:2013 (ISO cast-iron imperfection classification, newly found) and its Chinese MOD adoption GB/T 41972-2022; GB/T 45164-2024 investment-casting defect classification (first source for investment casting);
  GB/T 29092-2012 Mg die-casting defect terms; GB/T 11346 / 46654 RT defect grading (Al, Ti castings); ISO 11971 / ISO 19959 visual testing via GB/T adoptions; MSS SP-55-2011 (12 surface types, graded photographs; via triolo 2022);
  GOST 19200-80 (five groups, D/E/F equivalents); STN/ČSN 42 1240 (7 groups, 37 kinds, valid since 1965) and the Czech three-digit classes 100–700 (jakubec 2015, with group counts for British, CIATF, Soviet, Polish, Bulgarian schemes);
  HPDC defect lists with cause matrices and casting duty groups 1Г–3Г (chechukha 2023, 2024, CC BY); fractured chill layer and double-layer defects in die castings (takemura 2011); MMC castings (gawdzinska 2018).
- Welding: Chinese (GB/T 6417.1-2026 etc.), Japanese (JIS Z 3001-4:2013, definitions instead of ISO numbers) and German (meissner 2011, DVS 0703) renderings of ISO 6520-1/5817; DVS 2960 resistance-spot-weld imperfections (new joining process); GB/T 33214 / ISO 12932 laser-arc hybrid welds.
- AM: VDI 3405 Blatt 2.8:2022 PBF-LB/M defect catalogue (structural, geometry, process-event classes; preview only); GB/T 44524-2024 AM porosity by CT; GB/T 42401-2023 laser-cladding quality levels; ГОСТ Р 58418-2019 AM feedstock defect classes, ГОСТ Р 58598-2019 NDT vs AM defects.
- Rolling and extrusion of aluminium: GB/T 26492.1–.5-2011 (ingot, cast-rolled strip, sheet/strip, foil, tubes/bars/profiles/wire); ГОСТ 21014-2022 surface defects of steel products.
- Sheet forming: GB/T 33217-2016 stamping burr height; six springback/shape-defect modes of a stamped S-rail (jung 2013, ko).
- Polymer moulding: VDI 3822 Blatt 2.1.2:2024 injection-moulding processing defects (visual vs morphological), ГОСТ 24105-80 plastics-product defect terms; moulded seals visual imperfections (ISO 6194-5, ISO 16589-5 via GB/T).
- Sintered and pressed powder products: ferrite and magnetic-powder core surface-irregularity limits (IEC 63093-1, IEC 63182-1 via GB/T); fine-ceramic macro-heterogeneity (ISO 18550 via GB/T 46779).
- Foams: only cell-structure test standards (GB/T 12811-2025 mean cell size, GB/T 10799-2008 open/closed cells); no foam defect taxonomy found in zh, ru, pt, de.
- Battery electrode manufacture (new process family): calendering defects in three classes, geometric / structural / mechanical (guenther 2023).
- Electronics: GB/T 33772.1 (IEC 61193-1 defect registration on PCB assemblies).

Thin processes, in rough order of thinness after the language sweep:
mechanical assembly (still none; J-STAGE assembly-reliability papers unreadable, a German assembly-error thesis gave contents only); foams (cell-structure standards only);
machining subsurface damage (none new); thermal-spray coatings (GB/Z 45463 porosity guidance title only); polymer powder bed fusion (leads only); adhesive bonding acceptance (none);
investment casting and aluminium extrusion now have catalogue-level standards (GB/T 45164, GB/T 26492.5) but no readable text; sheet forming has one readable abstract-level source.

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
- Crosswalk between ISO 6520-1 numbering, ASTM casting categories, CIATF atlas groups and PN-85/H-83105: partly answered by group/defect counts in jakubec 2015 (CIATF 7 classes / 17 groups / 41 subgroups / 109 defects; ČSN 42 1240 7 groups / 37 kinds; Polish 5 groups / 64; Soviet 9 / 36; Bulgarian 8 groups), not a term-by-term map.
- Whether ISO/TR 16078:2013 reuses the CIATF grouping (not confirmed by any read source).
- National divergence: number-based classification (ISO 6520-1, GB/T 6417) vs definitions-only (JIS Z 3001-4).
- Whether ISO 10110-18 grades map to any CT-measurable volumetric quantity; whether IEC 61191-6 criteria use void area % or diameter.
- How EN 10228 quality classes and EN 10163 depth limits relate to volumetric indications.
- What mechanical-assembly defect classes FAI programmes use (none found in literature or standards searched).

Leads noted for other areas (not searched here):
- P1-14 (detection): fractal pore-type classification (hangai 2006 and its 2007 companion), ML for rolled-strip surface defects, AFP and drilling defect detection,
  micro-CT of FFF composites (ashebir 2024), CIRP 1993 ultrasonic evaluation of central bursts.
- Proposed P0-13 (fracture-mechanics acceptance): MSFC-STD-3716 Class A crack-like defect treatment; Talreja chapter on effects of composite defects.
- Proposed P0-14 (volumetric vs 2D acceptance): ISO 10110-18 (volumetric), IEC 61191-6 (X-ray, life-based), ECSS-Q-ST-70-60C (microsection-only).

Saturation estimate (after language sweep 2026-11-11): not saturated.
Of the last ten distinct queries in the sweep, about five returned something new and relevant (VDI/DVS, ČSN, Czech thesis, Günther, polito), so above the 10 % threshold.
The national standards catalogues (std.samr.gov.cn, Slovak portal) still give new process-specific standards; readable full texts remain rare outside open journals and thesis repositories.
Expected further gains: gap fill on assembly, foams, machining and AFP (Falcó 2014 and TU Delft tow-gap thesis), human-fetched blocked items, and contents previews of DVS documents (dvs-media.eu).
Previous estimate (snowball, 2026-11-10): diminishing returns, under ~30 % new in the last ten steps.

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
- Chinese (language sweep): 缺陷 (defect), 缺欠 (imperfection, ISO sense), 分类及命名 (classification and designation), 质量分级 (quality levels), 缺陷分级 (defect grading), 熔模铸件 (investment casting),
  压铸 (die casting), 铸铁件 (iron casting), 射线照相检测 (radiographic testing), 目视检测 (visual testing), 变形铝 (wrought aluminium), 铸锭 (ingot), 型材 (profile), 激光熔覆 (laser cladding), 孔隙率 (porosity),
  冲压件毛刺 (stamping burr), 表面缺陷极限 (surface-irregularity limits), 外观缺陷 (appearance defect), 泡孔尺寸 (cell size), 开孔/闭孔 (open/closed cell), 低倍组织缺陷 (macrostructural defect).
- Russian: дефект, несплошность (discontinuity), газовая пористость / раковина, усадочная раковина / пористость, рыхлота, горячая / холодная трещина, спай (cold shut), утяжина, облой (flash), недолив (misrun),
  смещение полуформ (mismatch), коробление (warpage), критический / значительный / малозначительный дефект, явный / скрытый, исправимый / неисправимый, Ндп (deprecated synonym mark in GOST terminology).
- German (language sweep): Fehler (VDI 3405-2.8 and ISO 6520-1 sense: unacceptable imperfection), Fehlerbild (defect pattern), Fehlerkatalog, Gefügefehler (structural defect), Einzelpore, Porennest, Randporosität, Bindefehler,
  Treppenstufeneffekt, Schichtversatz, Konturüberhöhung, Prozessereignis; Ungänze; Schadensanalyse; augenscheinliche / morphologische Phänomene; Hauptgruppe; Einbrandkerbe, Wurzelrückfall, Durchbrand;
  Elektrodenwelligkeit, Bandsäbel, Schichtablösung, Folienriss.
- Japanese (language sweep): 溶接不完全部 (weld imperfection), 割れ, 空洞, 介在物, 融合不良・溶込不良, 形状不良; 破断チル層 (fractured chill layer), 二重乗り欠陥 (double-layer defect), 粒間腐食, めっき膨れ; 組立不良 (assembly defect), 組立信頼性 (assembly reliability).
- Korean: 스프링백, 형상불량, 벽휨 (side-wall curl), 상부처짐 (ridge curl), 단면비틀림 / 축비틀림 (section / axial twist), 파단 (split), 주름 (wrinkle).
- Polish (language sweep): odlew kompozytowy, nieciągłość, porowatość, rzadzizna (microshrinkage), wtrącenia niemetaliczne, W-kody (W-1xx shape, W-2xx surface) in PN-85/H-83105.
- Czech / Slovak: vada odlitku, třída / skupina / druh vady, porušení (přerušení) souvislosti, dutiny, bubliny, bodliny, staženiny, struskovitost, zálupy, zjevná / skrytá, přípustná / nepřípustná / opravitelná / odstranitelná vada;
  chyby odliatkov, názvoslovie a triedenie chýb (STN 42 1240).
- Italian: getto di fusione, irregolarità superficiale, strappi a caldo, ritiro, inclusioni di sabbia, porosità da gas, venatura, coda di topo, riprese a freddo, croste, cappelletti.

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


### Language sweep additions 2026-11-11 (grouped by layer)
- Taxonomy documents: iso-tr-16078-cast-iron-casting-imperfections_iso_2013; gbt-casting-defect-classification-standards_sac; gost-19200-iron-steel-casting-defect-terms_gost_1980; stn-csn-42-1240-casting-defect-classification_unms_1965;
  gbt-26492-wrought-aluminium-product-defects_sac; gost-defect-terminology-series_gost; vdi-3405-2-8-pbf-lb-defect-catalogue_vdi_2022; vdi-3822-2-1-2-thermoplastic-processing-damage_vdi_2024; jis-z-3001-4-welding-imperfections_jsa_2013;
  gbt-weld-imperfection-standards_sac; calendering-li-ion-electrode-defects_guenther_2023; s-rail-springback-mode-classification_jung_2013.
- Acceptance documents: gbt-casting-radiographic-visual-defect-levels_sac; mss-sp-55-steel-castings-visual-surface-irregularities_mss_2011 (graded photographs); gbt-42401-laser-cladding-imperfection-quality-levels_sac; dvs-weld-imperfection-guidance_dvs (DVS 0703 limits);
  gbt-other-process-defect-standards_sac (surface-irregularity limits for cores, stamping burr height).
- Cause-linked lists and industrial practice: hpdc-defects-gas-prevention_chechukha_2023 and hpdc-casting-defects-prevention_chechukha_2024 (cause matrices, duty groups); die-casting-defect-cases_takemura_2011;
  casting-defects-classification-pumps_triolo_2022 (sub-classes under SP-55 with causes); steel-casting-defects-classification_jakubec_2015 (history and crosswalk counts); sichtpruefung-schweissverbindungen-bewertung_meissner_2011.
- CT-related: gbt-44524-am-metal-porosity-ct_sac (CT porosity method for AM metal parts); mmc-casting-quality-material-factors_gawdzinska_2018 (CT porosity map of MMC casting).
- Quantities without a defect vocabulary: gbt-rigid-foam-cell-structure-standards_sac (cell size, open/closed cells).
- Recurring patterns seen in the sweep (documented, not judged): defect classes split by visibility (explicit/hidden in ru, cs; visual/morphological in VDI 3822; surface-only scope in SP-55);
  acceptability kept out of the taxonomy (VDI 3405-2.8 explicitly; JIS Z 3001-4 as a definitions standard) versus combined taxonomy-plus-acceptance documents (SP-55, GB/T defect-grading standards);
  several sources state that acceptance thresholds are company know-how or not published (guenther 2023 for electrodes; chechukha 2023 links them to drawing-specified tests per duty group).
