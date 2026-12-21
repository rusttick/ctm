[Home](../README.md) › [Stages](README.md) › [N — Dimensional evaluation](N-dimensional-evaluation.md) › ISO 16610 profile and surface filters

# ISO 16610 profile and surface filters

The filters of the ISO 16610 series split a measured profile or surface into its short-wavelength [roughness](../glossary/r.md#roughness), longer waviness and overall form, so that each can be evaluated on its own.
In this wiki "[filtering](../glossary/f.md#filtering)" has three other meanings as well, each handled at a different stage, so this page names the sense it uses.

## In brief

- The record holds one standard preview, ISO/TS 16610-31:2010 on the [robust Gaussian regression filter](../glossary/r.md#robust-gaussian-regression-filter), and one open comparison paper.
- The other members of the family (spline, morphological, wavelet, areal) are known only as walled leads.
- No read source applies these filters to CT data.
- ISO 1101 states that the default filter for geometrical tolerances is not yet defined.
- The only open code found filters areal height maps; no open ISO 16610 profile filter was found.

## Four senses of "filtering"

- [stage D (reconstruction)](D-reconstruction.md): the reconstruction filter, for example in [filtered back-projection](../glossary/f.md#filtered-back-projection).
- [stage F (noise and resolution)](F-noise-and-resolution.md): [denoising](../glossary/d.md#denoising) of the volume.
- [stage K (surface representation)](K-surface-representation.md): [outlier](../glossary/o.md#outlier) removal from [point clouds](../glossary/p.md#point-cloud) and meshes.
- Stage N (this page): the ISO 16610 profile and surface filters.

## The filter family

- One paper maps the family of profile filters [Pang et al. 2025](../sources/s/ssa-roughness-profile-separation_pang_2025.md).
  - The analog 2RC filter distorts phase.
  - The [Gaussian filter](../glossary/g.md#gaussian-filter) of ISO 16610-21, successor of ISO 11562, and spline filters, with their robust variants, are the ISO contour filters.
  - Fourier and wavelet filters, empirical mode decomposition and morphological filters are further options.
- The ISO/TS 16610-31 preview names the related parts [ISO/TS 16610-31:2010](../sources/i/iso-ts-16610-31-robust-gaussian-regression-filter_iso_2010.md).
  - Basic concepts are in parts 1, 20 and 30; part 32 is the robust spline filter (its status was disputed in sources seen).
  - Part 71 is the robust areal Gaussian regression filter, and ISO 25178-3 gives areal operators. None of these was read.
- How strongly a filter smooths is set by its [cut-off wavelength](../glossary/c.md#cut-off-wavelength), which ISO calls the nesting index.

## Robust Gaussian regression filter

- ISO/TS 16610-31:2010 specifies a robust filter for profiles with spikes such as deep valleys or high peaks [ISO/TS 16610-31:2010](../sources/i/iso-ts-16610-31-robust-gaussian-regression-filter_iso_2010.md).
  - At each position it fits a second-degree polynomial with Gaussian weights, the weight function of ISO 16610-21.
  - A biweight function with a scale parameter is applied in iterations, so that outliers end with zero weight; this makes it a [robust estimator](../glossary/r.md#robust-estimator) (M-estimator).
  - It also gives recommended nesting indices, the filter designation and worked examples in annexes.
- It was superseded by ISO 16610-31:2016 and a 2025 edition, which were not read; only the preview of the 2010 text was read.

## Singular spectrum analysis

- [Singular spectrum analysis](../glossary/s.md#singular-spectrum-analysis) embeds a profile in a Hankel matrix, decomposes it by [singular value decomposition](../glossary/s.md#singular-value-decomposition), groups the components and averages them back [Pang et al. 2025](../sources/s/ssa-roughness-profile-separation_pang_2025.md).
  - It was compared with the Gaussian profile filter on NIST roughness profiles measured by stylus, not CT.
  - The roughness parameters Ra, Rq and Rku matched the Gaussian-filter values for a suitable window length (numbers in the paper).
  - Grouping of the components is manual and needs experience; the method is 1D only, with no areal extension.

## CT surfaces

- CT surfaces are a stated application area only in leads that could not be read.
  - Areal texture from CT of additively made parts with ISO 25178-3 filtering (Townsend et al. 2017).
  - Gaussian regression filters (Seewig; Brinkmann), spline and morphological filter papers, ISO 16610-71 and ISO 25178-3.
- ISO 1101 states that the default filter for geometrical tolerances is not yet defined in GPS standards [ISO 1101:2017](../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md).
- No default [roundness](../glossary/r.md#roundness) filter or probe-tip size is defined either, and no read source answers the question.

## Open-source tools

- [surfalize](../software/surfalize.md) (GPL-3.0) offers Gaussian low-, high- and band-pass filters with cut-offs in micrometres and the field parameters of ISO 25178-2.
  - It works on areal height maps from optical or stylus instruments, not on CT surfaces; ISO 16610 profile filters are not named in the lines read.
- No open implementation of the ISO 16610 profile filters (Gaussian, robust Gaussian, spline, morphological) for roundness or [straightness](../glossary/s.md#straightness) profiles was found.
- Gwyddion, a program for areal surface analysis (GPL), was named but not checked.

## Gaps and open questions

- How areal, spline, morphological and wavelet filters behave on CT-derived surfaces: all leads were walled.
- The default filter for geometrical tolerances, and the default roundness filter and probe tip: undefined in the standards read.
- ISO 16610 filters, ISO 25178-3 and ISO/TS 17863 were not recorded as entries in the tolerancing research.

## See also

- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md) — the parent stage page.
- [Noise and resolution (stage F)](F-noise-and-resolution.md) — filtering in the sense of volume denoising.
- [Mesh and point-cloud processing](mesh-and-point-cloud-processing.md) — filtering in the sense of outlier removal and smoothing of surfaces.
- [Surface texture indications](../topics/tolerancing-gdt-gps/surface-texture-indications.md) — profile and areal texture callouts, whose defaults include filters.
- [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md) — the default filter that GPS standards leave undefined.

## Sources

- [ISO 1101:2017](../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md) — ISO 1101:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and run-out
- [ISO/TS 16610-31:2010](../sources/i/iso-ts-16610-31-robust-gaussian-regression-filter_iso_2010.md) — ISO/TS 16610-31:2010 — Geometrical product specifications (GPS) - Filtration - Part 31: Robust profile filters: Gaussian regression filters
- [Pang et al. 2025](../sources/s/ssa-roughness-profile-separation_pang_2025.md) — Surface roughness profile separation using singular spectrum analysis
- [surfalize](../software/surfalize.md)

## Built from

- [AREAS.md](../../AREAS.md) — note on the four senses of "filtering"
- [areas/T05/digest.md](../../areas/T05/digest.md) — overview; topic 6; gaps; saturation
- [overviews/T12.md](../../overviews/T12.md) — § 1 (filtering senses); § 4.4 row on filters; § 5.3 row on areal filtering; § 5.4
- [overviews/P0.md](../../overviews/P0.md) — § 5.1 block T05
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table (surfalize); not found as open code; leads (Gwyddion)

<!-- referenced-by:start -->
## Referenced by

- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Geometrical tolerances and their modifiers](../topics/tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [Processing stages](README.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Surface texture indications](../topics/tolerancing-gdt-gps/surface-texture-indications.md)
- [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md)
- [The processing pipeline](../start/pipeline.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md)
<!-- referenced-by:end -->
