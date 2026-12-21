[Home](../../README.md) › [Topics](../README.md) › [Tolerancing: GD&T and GPS](README.md) › Statistical and population tolerancing

# Statistical and population tolerancing

Most tolerances apply to each part on its own; [statistical tolerancing](../../glossary/s.md#statistical-tolerancing) instead sets conditions on the distribution of a characteristic across many parts, and some newer proposals use statistics inside one feature.
For CT inspection this matters when a drawing carries such a callout, and because rank-order statistics are proposed as a way to deal with stray points from CT artefacts.

## In brief

- ISO 18391 sets how population specifications are written: conditions on statistics of one characteristic value per part, across a population.
- ASME has a statistical tolerance symbol; around 2014 it was listed as an ASME-only symbol.
- ISO 14405-1:2025 renamed "rank-order size" to "statistical size", a size taken within one feature.
- Committee members propose quartile and percentile [tolerance zones](../../glossary/t.md#tolerance-zone), partly to handle outliers from optical scanning and CT.
- How ISO statistical size relates to the ASME statistical tolerance is an open gap.

## Population specifications in ISO

- ISO 18391:2016 gives rules to set up and indicate population specifications [ISO 18391:2016](../../sources/i/iso-18391-population-specification_iso_2016.md):
  - a population characteristic is computed from one characteristic value per workpiece across a population;
  - the population specification complements the individual, per-workpiece specification;
  - the standard states the statistical hypotheses on the population and does not prescribe a tolerancing method.
- The surface-texture indication standard leaves population (batch) specifications to ISO 18391 [ISO 21920-1:2021](../../sources/i/iso-21920-1-surface-texture-indication_iso_2021.md).
- ISO 14253-1 [decision rules](../../glossary/d.md#decision-rule) apply to a workpiece characteristic or to a population of workpieces [ISO 14253-1:2017](../../sources/i/iso-14253-1-decision-rules_iso_2017.md).

## Statistical tolerancing in ASME

- The 2009 edition of Y14.5 lists statistical tolerancing in its general-tolerancing section [ASME Y14.5-2009](../../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2009.md).
- A 2014 paper lists the statistical tolerance symbol among symbols then found only in ASME [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md).
- The research holds the symbol's existence, not its rules: the ASME texts were not read.

## Statistics inside one feature

- ISO 14405-1:2025 renamed "rank-order size" as "statistical size" [ISO 14405-1:2025](../../sources/i/iso-14405-1-linear-sizes_iso_2025.md).
  - It is one of the size kinds a drawing can call for; the research holds no description of how it is computed.
- A NIST report defines median (L1-type, rank-order) lines and planes for [point clouds](../../glossary/p.md#point-cloud), beside the usual least-squares elements [Shakarji et al. 2025](../../sources/m/median-lines-planes-coordinate-metrology_shakarji_2025.md):
  - the authors, active in ASME and ISO committees, propose quartile and percentile tolerance zones, a new kind of tolerance meaning based on rank-order statistics;
  - they want a standardised way to treat outliers;
  - motivating cases are one-sided anomalies such as spurious points from optical scanning or X-ray CT artefacts, and protrusions on additive parts;
  - the problems are solvable with free general-purpose solvers; only lines and planes are covered so far.
- For tolerance zones of variable width, a paper on the [measurand](../../glossary/m.md#measurand) proposes an inflation factor times a conventional statistic of the width function, which it says should be standardised [Frizza & Balsamo 2024](../../sources/m/measurand-iso-gps-verification_frizza_2024.md); see [The measurand and verification of tolerances](tolerance-measurand-and-verification.md).

## Tolerance analysis and allocation

- A CIRP review covers tolerance analysis and synthesis (allocation) across the product life cycle [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md).
  The research holds no account of the stack-up methods themselves.

## Gaps and open questions

- ISO statistical size against ASME statistical tolerancing: named as a gap, not compared in any source read.
- Rank-order tolerance zones are a proposal; extension beyond lines and planes is left to future work.
- No source read applies a population specification to CT results.

## See also

- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md) — the other kinds of size in ISO 14405-1.
- [Decision rules and the risk of wrong decisions](../uncertainty-and-conformity/decision-rules-and-conformity-risk.md) — decision rules and the risk of wrong decisions.
- [Fitting geometric elements](../../stages/fitting-geometric-elements.md) — least-squares and other fits that median fits sit beside.

## Sources

- [ASME Y14.5-2009](../../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2009.md) — ASME Y14.5-2009 — Dimensioning and Tolerancing — Engineering Drawing and Related Documentation Practices
- [Frizza & Balsamo 2024](../../sources/m/measurand-iso-gps-verification_frizza_2024.md) — The measurand in ISO GPS verification
- [ISO 14253-1:2017](../../sources/i/iso-14253-1-decision-rules_iso_2017.md) — ISO 14253-1:2017 — Geometrical product specifications (GPS) — Inspection by measurement of workpieces and measuring equipment — Part 1: Decision rules for verifying …
- [ISO 14405-1:2025](../../sources/i/iso-14405-1-linear-sizes_iso_2025.md) — ISO 14405-1:2025 — Geometrical product specifications (GPS) — Dimensional tolerancing — Part 1: Linear sizes
- [ISO 18391:2016](../../sources/i/iso-18391-population-specification_iso_2016.md) — ISO 18391:2016 — Geometrical product specifications (GPS) — Population specification
- [ISO 21920-1:2021](../../sources/i/iso-21920-1-surface-texture-indication_iso_2021.md) — ISO 21920-1:2021 — Geometrical product specifications (GPS) — Surface texture: Profile — Part 1: Indication of surface texture
- [Lemu 2014](../../sources/g/geometric-tolerance-information-intelligent-manufacturing_lemu_2014.md) — Current status and challenges of using geometric tolerance information in intelligent manufacturing systems
- [Morse et al. 2018b](../../sources/t/tolerancing-managing-uncertainty_morse_2018.md) — Tolerancing: Managing uncertainty from conceptual design to final product
- [Shakarji et al. 2025](../../sources/m/median-lines-planes-coordinate-metrology_shakarji_2025.md) — Theory and Computation of Median Straight Lines and Planes in Coordinate Metrology

## Built from

- [areas/P0-02/digest.md](../../../areas/P0-02/digest.md) — L2 "Statistical and population tolerancing"; L3 gaps (ISO 14405 statistical size against ASME ST)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-02 (statistical cluster); § 3.2; § 5.1 T05 items

<!-- referenced-by:start -->
## Referenced by

- [ASME Y14.5 and the American standards line](asme-y14-5-system.md)
- [Formal semantics and proposed tolerancing languages](tolerance-semantics-and-languages.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: S](../../glossary/s.md)
- [Measurement system analysis and capability](../uncertainty-and-conformity/measurement-capability-and-msa.md)
- [Size tolerances and the envelope question](size-tolerancing-and-envelope.md)
- [Surface texture indications](surface-texture-indications.md)
- [The measurand and verification of tolerances](tolerance-measurand-and-verification.md)
- [Tolerancing: GD&T and GPS](README.md)
<!-- referenced-by:end -->
