[Home](../../README.md) › [Topics](../README.md) › [Defects by material and process](README.md) › Powder metallurgy and sintering defects

# Powder metallurgy and sintering defects

Parts pressed from powder, or injection-moulded from powder mixed with a binder, pass through several stages before [sintering](../../glossary/s.md#sintering) fuses them, and each stage has its own [defects](../../glossary/d.md#defect).
This page covers pressed powder metallurgy, metal and ceramic [powder injection moulding](../../glossary/p.md#powder-injection-moulding), and sintered magnetic cores, including two early studies that used CT on powder compacts.

## In brief

- Defects of powder parts are tied to process stages: mixing of feedstock, moulding or pressing, [debinding](../../glossary/d.md#debinding) and sintering.
- Debinding is named as one of the most critical steps; binder removed too fast causes cracks, [blistering](../../glossary/b.md#blistering) and bloating.
- [Density gradients](../../glossary/d.md#density-gradient) in pressed compacts were measured by CT in 1995, using the [correlation](../../glossary/c.md#correlation) of CT values with density.
- Sintering shrinkage gives dimensional deviation and distortion; a tolerance of about 0.1–0.5 % is stated for metal injection moulding.
- The vocabulary standard for powder metallurgy and the US materials standard were recorded, but no defect content was seen in them.
- Surface-irregularity limits exist for sintered ferrite cores and pressed magnetic powder cores.

## Pressed compacts and density

- An industrial CT scanner at about 200–300 keV measured density distribution in pressed aluminium powder compacts [Ohashi & Arakawa 1995](../../sources/d/density-distribution-powder-compacts-xct_ohashi_1995.md):
  - CT values correlated highly with density for compacts of one material;
  - sample size and [beam hardening](../../glossary/b.md#beam-hardening) of the [polychromatic](../../glossary/p.md#polychromatic) beam also changed CT values;
  - in a wrought aluminium sample of uniform density the [scatter](../../glossary/s.md#scatter) of CT values was about 2.5 % of mean density, so a similar error must be allowed for compacts.
- Density non-uniformity of the [green part](../../glossary/g.md#green-part) is the defect class this addresses.

## Powder injection moulding (MIM, CIM)

- A chapter on metal and ceramic injection moulding ties defects to each stage [González-Gutiérrez et al. 2012](../../sources/p/pim-metal-ceramic-parts_gonzalez-gutierrez_2012.md):
  - feedstock: [segregation](../../glossary/s.md#segregation) of powder and binder gives visual defects, excess [porosity](../../glossary/p.md#porosity), [warpage](../../glossary/w.md#warpage) and cracks after sintering; powder and binder can also separate during moulding;
  - debinding: inadequate debinding gives bloating, blistering, surface cracking and large internal voids;
  - too-fast heating raises vapour pressure in the core, causing cracks or shape change;
  - solvent debinding can give cracking, slumping and sagging, linked to swelling of the binder;
  - sintering: shrinkage is ideally the same in all directions; distortion comes from gravity or stress relaxation.
- It compares thermal, solvent and catalytic debinding, including their defect risks, and names the green part and the brown part (after debinding).
- A Japanese tutorial on metal injection moulding gives the same chain [Nishiyabu 2009](../../sources/m/metal-powder-injection-molding-advance_nishiyabu_2009.md):
  - uneven mixing of powder and binder causes cracks and distortion;
  - fast debinding causes deformation and damage;
  - sintering shrinkage causes dimensional deviation, with residual carbon and oxidation;
  - large total shrinkage makes machining-level tolerances hard to reach; distortion and micro-cracks remain quality issues.
  - It states a typical tolerance of about 0.1–0.5 %, harder to hold as parts get smaller.
- CT followed binder loss in moulded alumina compacts during thermal debinding [Arakawa & Ohashi 1997](../../sources/d/debinding-powder-compacts-xct_arakawa_1997.md):
  - the average change in CT value per cross-section was proportional to the loss of density;
  - binder removed too fast causes cracks and blisters, which is why long debinding cycles are used;
  - density differences along the compact change local debinding.

## Vocabulary and material standards

- ISO 3252:2023 defines the terms of powder metallurgy [ISO 3252:2023](../../sources/i/iso-3252-pm-vocabulary_iso_2023.md).
  - Whether it defines defect terms such as green cracks is not visible in the record.
  - ISO 2738:2026, on density, oil content and open porosity of permeable sintered metals, is named alongside it.
- MPIF Standard 35-SP (2024) gives property data and density classes of press-and-sinter structural materials [MPIF Standard 35-SP 2024](../../sources/m/mpif-standard-35-pm-materials_mpif_2024.md).
  - Separate editions cover self-lubricating bearings, powder forging and metal injection moulding.
  - It is a material specification; no defect content was seen in its descriptions.

## Sintered cores

- Limits of surface irregularities are set for ferrite cores (IEC 63093-1:2020, modified Chinese adoption) and for magnetic powder cores (IEC 63182-1:2020, identical adoption) [GB/T 44069.1 and GB/T 48071.1](../../sources/g/gbt-other-process-defect-standards_sac.md).
  - Their content was not visible.
- Sintered and injection-moulded ceramics share flaw types with other ceramics; see [Glass, ceramic and coating defects](glass-ceramic-and-coating-defects.md).

## What CT would have to see

- Density gradients in green compacts, and binder distribution during debinding.
- Internal voids, cracks and blisters from debinding.
- Distortion and dimensional deviation from sintering shrinkage.

## Gaps and open questions

- No defect taxonomy for press-and-sinter parts was found; lamination and green cracks are not described by any read source.
- No acceptance criteria for defects in sintered or injection-moulded powder parts were found.
- Books and papers on debinding defects are named only as follow-up leads.

## See also

- [Additive manufacturing defects](additive-manufacturing-defects.md) — other processes that start from powder.
- [Metal and multi-material effects](../xray-physics-and-material-limits/metal-and-multi-material-effects.md) — CT physics for dense metals.
- [Beam hardening: physics and artefacts](../xray-physics-and-material-limits/beam-hardening-physics.md) — why CT values drift in dense parts.
- [Pore and void measures](../../stages/pore-and-void-measures.md) — porosity quantities from CT.

## Sources

- [Arakawa & Ohashi 1997](../../sources/d/debinding-powder-compacts-xct_arakawa_1997.md) — X線CTスキャナによる粉末成形体脱バインダ挙動評価 (Characterization of Debinding Behavior for Powder Compacts using an X-ray CT Scanner)
- [Chinese defect standards for other processes (series)](../../sources/g/gbt-other-process-defect-standards_sac.md) — SAC. Series entry of defect standards for thin processes (all current; catalogue facts only): GB/T 33217-2016 冲压件毛刺高度 (Burr height for stampings; national); GB/
- [González-Gutiérrez et al. 2012](../../sources/p/pim-metal-ceramic-parts_gonzalez-gutierrez_2012.md) — Powder Injection Molding of Metal and Ceramic Parts
- [ISO 3252:2023](../../sources/i/iso-3252-pm-vocabulary_iso_2023.md) — ISO 3252:2023 — Powder metallurgy — Vocabulary
- [MPIF Standard 35-SP 2024](../../sources/m/mpif-standard-35-pm-materials_mpif_2024.md) — Materials Standards for PM Structural Parts
- [Nishiyabu 2009](../../sources/m/metal-powder-injection-molding-advance_nishiyabu_2009.md) — 粉末成形の基礎と素材製造プロセス 3
- [Ohashi & Arakawa 1995](../../sources/d/density-distribution-powder-compacts-xct_ohashi_1995.md) — X線CTスキャナによる粉末成形体密度分布の測定 (Density Distribution Measurement for Powder Compacts Using an X-ray CT Scanner)

## Built from

- [areas/P0-10/digest.md](../../../areas/P0-10/digest.md) — L3 overview (powders: PM, MIM, CIM; sintered and pressed powder products); L2 topics on taxonomy, defect quantities and CT-specific items; Terminology section (Japanese terms)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-10

<!-- referenced-by:start -->
## Referenced by

- [Defect type coverage](../../threads/defect-type-coverage.md)
- [Defects by material and process](README.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: S](../../glossary/s.md)
<!-- referenced-by:end -->
