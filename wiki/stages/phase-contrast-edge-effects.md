[Home](../README.md) › [Stages](README.md) › [I — Surface determination](I-surface-determination.md) › Phase-contrast edge effects

# Phase-contrast edge effects

With a small X-ray [focal spot](../glossary/f.md#focal-spot), rays bend slightly at material edges, and the [projections](../glossary/p.md#projection) show bright and dark fringes along each edge.
The fringes carry through reconstruction into the volume, right where [surface determination](../glossary/s.md#surface-determination) looks for the edge.

## In brief

- Edge fringes from [phase contrast](../glossary/p.md#phase-contrast) are visible in ordinary attenuation micro-CT.
- [Phase retrieval](../glossary/p.md#phase-retrieval) from a single projection per angle can remove them before reconstruction, under assumptions about the object.
- Two single-distance methods behaved alike at low attenuation; at higher attenuation one of them produced [cupping](../glossary/c.md#cupping).
- Both failed for objects made of several materials.
- No source quantifies how far the fringes shift a measured surface.

## The effect

- In micro-CT with a microfocus source, refraction adds edge-enhancement fringes to the transmission images; the reconstruction then shows edge artefacts
  [Boone et al. 2012](../sources/s/single-image-phase-retrieval-comparison_boone_2012.md).
- Edge enhancement from propagation was also noted in attenuation micro-CT of a polymer block with titanium pins [Glinz et al. 2022](../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md).
- The same study compared grating-interferometer phase-contrast CT: it showed the least streaking without correction, at lower [spatial resolution](../glossary/s.md#spatial-resolution).

## Single-distance phase retrieval

- Two methods were compared on simulated data and on laboratory scans at peak [tube voltages](../glossary/t.md#tube-voltage) of 50, 90 and 120 kVp [Boone et al. 2012](../sources/s/single-image-phase-retrieval-comparison_boone_2012.md).
  - The modified Bronnikov algorithm assumes a pure-phase object.
  - Simultaneous phase-and-amplitude retrieval (SPAR, a Paganin-type method) assumes a homogeneous object.
- The mean detected photon energy changes the attenuation of the sample and with it the retrieval parameter.
- Both gave similar results at low attenuation; with rising attenuation the Bronnikov variant gave cupping, while SPAR quality stayed constant.
- The authors prefer SPAR on that basis.
- Both failed for heterogeneous objects: phase artefacts remained or inclusions were blurred.
- Phase retrieval acts on the corrected projections ([D1 (corrected projections)](../data-levels/D1-corrected-projections.md)), before reconstruction.

## Open-source tools

- [tomopy](../software/tomopy.md) (BSD-style licence with a marking clause) and [CIL](../software/cil.md) (Apache-2.0) both include a Paganin phase-retrieval step for projections.

## Gaps and open questions

- No source quantifies the surface-position shift caused by propagation-based phase effects for a given source size, magnification and material.
- No source describes how threshold or gradient surface methods respond to the fringes.
- Staude et al. 2014 was seen as an abstract only. It states that single-distance retrieval reduces the edge enhancement
  and raises the [signal-to-noise ratio](../glossary/s.md#signal-to-noise-ratio) enough for dimensional measurement of small, weakly absorbing parts.
- Not read (blocked): Zaprazny 2013 on laboratory projection processing; Malecek 2025 on localised retrieval for multi-material samples; Lioliou 2026 (preprint).

## See also

- [Surface determination (stage I)](I-surface-determination.md) — the parent stage.
- [Multi-material interfaces](multi-material-interfaces.md) — other edge problems in parts made of several materials.
- [Metal and multi-material effects](../topics/xray-physics-and-material-limits/metal-and-multi-material-effects.md) — phase contrast in laboratory sources, with edge enhancement in ordinary attenuation scans.
- [Focal spot, geometric unsharpness and source stability](../topics/xray-physics-and-material-limits/focal-spot-and-source-stability.md) — focal spot size and geometric unsharpness.
- [Projection correction (stage B)](B-projection-correction.md) — other corrections applied to projections.

## Sources

- [Boone et al. 2012](../sources/s/single-image-phase-retrieval-comparison_boone_2012.md) — Comparison of two single-image phase-retrieval algorithms for in-line x-ray phase-contrast imaging
- [CIL](../software/cil.md)
- [Glinz et al. 2022](../sources/m/metal-artifacts-attenuation-phase-microct_glinz_2022.md) — Metal Artifacts in Attenuation and Phase Contrast X-Ray Microcomputed Tomography: A Comparative Study
- [tomopy](../software/tomopy.md)

## Built from

- [areas/T02/digest.md](../../areas/T02/digest.md) — topic 6; gaps carried on
- [overviews/T12.md](../../overviews/T12.md) — § 2.3 row I (column D1); § 3.1 step 10; § 3.2 step 6; § 5.2
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T02 (phase-contrast leads)

<!-- referenced-by:start -->
## Referenced by

- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: P](../glossary/p.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Metal and multi-material effects](../topics/xray-physics-and-material-limits/metal-and-multi-material-effects.md)
- [Multi-material interfaces](multi-material-interfaces.md)
- [Processing stages](README.md)
- [Surface determination (stage I)](I-surface-determination.md)
<!-- referenced-by:end -->
