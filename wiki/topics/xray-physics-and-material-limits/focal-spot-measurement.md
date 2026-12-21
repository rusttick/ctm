[Home](../../README.md) › [Topics](../README.md) › [X-ray physics and material limits](README.md) › Focal spot measurement

# Measuring the focal spot

The [focal spot](../../glossary/f.md#focal-spot)'s size and shape are measured by imaging a small hole, an edge, a line pattern or a sphere at high magnification and working back from the blur.
Older standards cover spots down to a few micrometres; newer drafts, a European project and [national metrology institutes](../../glossary/n.md#national-metrology-institute) extend this to sub-micrometre spots and to the megavolt sources of [linear accelerators](../../glossary/l.md#linear-accelerator).

## In brief

- Pinhole cameras suit spots larger than about 50 µm; smaller spots need edge, hole, line-group or sphere methods.
- The current ISO series has three parts: pinhole camera, edge method with holes or disks, and an edge method for mini and micro spots.
- A European project drafted methods for spots from 100 nm to 10 mm, including reconstruction of the 2D spot from hole-edge profiles; a round robin found them reproducible.
- A metrology institute reconstructs the 2D spot from a circular edge, traceably, for spots from 0.1 µm to over 50 µm.
- Single-image methods estimate spot shape from a tungsten sphere or a Siemens star.
- Linac spots are measured with stacked sheets or a scanning slit; the sheet method varied by more than 30 % between repeats in one study.
- The detector's own unsharpness must be measured separately and removed.

## Standards

- ISO 32543 [ISO 32543-1, -2, -3](../../sources/i/iso-32543-focal-spot-series_iso_2026.md):
  - Part 1, pinhole camera: spots above 0.1 mm, systems up to 1000 kV; the image also shows the spot's state, such as anode cratering;
  - Part 2, edge method with hole or disk test objects: spots above 0.2 µm, when no [phase contrast](../../glossary/p.md#phase-contrast) is seen; also for long-term monitoring;
  - Part 3, mini and micro spots of 5–300 µm on systems up to 225 kV from an edge image.
  - The parts replace EN 12543-2, -4 and -5. Their texts were not read.
- EN 12543-1 (scanning method, up to 500 kV) and EN 12543-3 (slit camera, spots above 0.1 mm) remain in force [EN 12543-1 and -3](../../sources/e/en-12543-focal-spot-scanning-slit_cen_1999.md). Not read.
- Two US test methods; the research holds designation, title and edition only [ASTM E1165-20 and E2903-18](../../sources/a/astm-e1165-e2903-focal-spot_astm_2020.md):
  - ASTM E1165-20, "Standard Test Method for Measurement of Focal Spots of Industrial X-Ray Tubes by Pinhole Imaging";
  - ASTM E2903-18, "Standard Test Method for Measurement of the Effective Focal Spot Size of Mini and Micro Focus X-ray Tubes".
- A project poster tabulated the coverage in 2021: standards for macro spots and for micro spots above 5 µm, none below 5 µm [Ewert et al. 2021](../../sources/f/focal-spot-structured-targets_ewert_2021.md).

## Methods for micro and nano spots

### Why pinholes fail

- Pinholes below 10 µm are hard to make and exposures are long [Ewert et al. 2021](../../sources/f/focal-spot-structured-targets_ewert_2021.md).
- Pinhole imaging is limited to spots larger than about 50 µm [Bircher et al. 2022](../../sources/f/focal-spot-circular-edge-traceable_bircher_2022.md).

### Line groups, holes and stars

- A European project, NanoXSpot, submitted draft standards in 2022 for spots from 100 nm to 10 mm [Ewert et al. 2022b](../../sources/f/focal-spot-standard-drafts-nanoxspot_ewert_2022.md):
  - EN 12543-4 rewritten for 1 µm–10 mm using hole or disc images;
  - a new line-group method for 0.1–100 µm, with a "user" reading at 20 % dip and a "manufacturer" fit of the line profile;
  - a new reconstruction of the 2D spot by filtered back [projection](../../glossary/p.md#projection) of hole-edge profiles, 0.3–100 µm, as an alternative to pinholes;
  - spot classes FS 24 to FS 34 for nominal sizes from 20 µm down to 2 µm; the larger of the horizontal and vertical sizes is reported.
- The detector's unsharpness is removed with a correction of the form s = M/(M−1)·√(iU² − (2·iSRb/M)²), with iSRb the detector's [basic spatial resolution](../../glossary/b.md#basic-spatial-resolution) [Ewert et al. 2022b](../../sources/f/focal-spot-standard-drafts-nanoxspot_ewert_2022.md) [Costin & Touron 2022](../../sources/f/focal-spot-characterisation-micro-nano-en12543_costin_2022.md).
- The project's test target carries gold structures on thin silicon: line groups of 3–12 µm in 8 orientations, star patterns and holes of 10 µm–1 mm [Costin & Touron 2022](../../sources/f/focal-spot-characterisation-micro-nano-en12543_costin_2022.md).
  - Target [imperfections](../../glossary/i.md#imperfection) changed results by under 5 %, except at extremes and for 0.5 µm sources outside the recommended pixel size and magnification.
  - Five evaluation methods were implemented in an analysis tool (NxS Tool) and validated on simulated images; uncertainties were still in progress.
- The 2D spot can also be reconstructed from the direction-dependent edge blur of a pinhole image or the stripe blur of a [Siemens star](../../glossary/s.md#siemens-star) image [Ewert et al. 2021](../../sources/f/focal-spot-structured-targets_ewert_2021.md).
  - Example: a 1.2 µm spot reconstructed from a 240 µm Siemens star image.
  - Calibrated structured targets are stated as a prerequisite for traceable results.
- A first round robin of five partners found both new methods reproducible, with systems run at their [resolution](../../glossary/r.md#resolution) limit [Schumacher et al. 2022](../../sources/f/focal-spot-round-robin-nanoxspot_schumacher_2022.md).
  - The fit gives only 1D information per measurement; reconstruction needs its boundary conditions met.
- The project's evaluation software is stated to have an open public version (from CEA); its licence was not checked [Ewert et al. 2022b](../../sources/f/focal-spot-standard-drafts-nanoxspot_ewert_2022.md).

### Circular edge, traceable

- A national metrology institute maps the 2D spot from radial edge profiles of a circular aperture, reconstructed by filtered back projection, for spots from 0.1 µm to above 50 µm [Bircher et al. 2022](../../sources/f/focal-spot-circular-edge-traceable_bircher_2022.md).
  - Validated for 0.3–200 µm against line-pair gauges, electron-beam characterisation and pinhole imaging. Only the abstract was read.
  - Edge penetration through the finite thickness of the aperture limits accuracy.

### One image of a sphere

- The 2D spot shape of a micro-focus tube was estimated from one radiograph of a 1 mm tungsten sphere at magnification about 70 [Leblanc et al. 2026](../../sources/f/focal-spot-shape-tungsten-sphere_leblanc_2026.md):
  - a sharp simulated image from the open simulator [gVXR](../../software/gvxr.md) is compared with the measured one, and the spot is recovered by [deconvolution](../../glossary/d.md#deconvolution) on small edge regions;
  - magnification was recovered within about 1 %; the spot is assumed constant over the image.

### Edge fits

- A penumbra model fitted to images of a cylinder or wire at several powers gives the spot parameters, including an off-focal component [Kueh et al. 2016](../../sources/p/penumbra-focal-spot-mixture-model_kueh_2016.md).
- For a simulated replica of a system, spot size is taken where a line-pattern mask's contrast is 2/3, or from a pinhole camera; combined spot and detector blur from a tilted tungsten edge [Reuter et al. 2023](../../sources/c/ctsimu2-realistic-simulation_reuter_2023.md).

### Pitfalls with line gauges

- Line-pattern resolution is about half the spot size [Illerhaus & Onel 2014](../../sources/t/tube-current-voltage-ct-comparison_illerhaus_2014.md).
- Thin (1 µm tungsten) line gauges become transparent at higher energies, so the true spot is smaller than read.
- Aliasing can make unresolved line patterns look resolved; counting the lines guards against it.

## Linear-accelerator spots

- The standard method for linac spots stacks thin metal and plastic sheets ("sandwich") imaged on film [Song et al. 2023](../../sources/l/linac-focal-spot-slit-scan-high-energy-ct_song_2023.md):
  - simulation showed the sheet thicknesses alone change the result by more than ±12.5 %; repeat measurements differed by more than 30 %;
  - a 0.1 mm slit scanned across the beam gave 2.10 mm with a maximum deviation of ±0.95 %, consistent with the 2.02 mm implied by CT resolution of a 9 MeV system.
- A French thesis measured a linac spot of about 390 µm FWHM with a scanning 10 µm tungsten slit and an ionisation chamber [Maulin 2022](../../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md).
- A curved-edge copper test body gives the linac spot from the MTF [Ewert et al. 2022a](../../sources/d/duplex-plate-iqi-high-energy-radiography_ewert_2022.md).
- Test bodies for spot and resolution are also catalogued on [Objects for resolution, image quality and the focal spot](../reference-objects/resolution-and-image-quality-objects.md).

## Gaps and open questions

- [Uncertainty](../../glossary/u.md#uncertainty) statements for the new micro and nano methods were not yet available in the sources read.
- Chinese focal-spot papers in a nuclear-science journal could not be read.
- Several standards were recorded from catalogue data only.

## See also

- [Focal spot, geometric unsharpness and source stability](focal-spot-and-source-stability.md) — what the spot does to images and how it drifts.
- [Image quality and resolution verification](../ct-standards-and-verification/ct-image-quality-verification.md) — resolution tests that include the spot.
- [Objects for resolution, image quality and the focal spot](../reference-objects/resolution-and-image-quality-objects.md) — the test bodies used.
- [Measuring resolution and noise](../../stages/resolution-and-noise-measurement.md) — edge-based resolution measurement in the volume.

## Sources

- [ASTM E1165-20](../../sources/a/astm-e1165-e2903-focal-spot_astm_2020.md) — ASTM E1165-20 — Standard Test Method for Measurement of Focal Spots of Industrial X-Ray Tubes by Pinhole Imaging
- [Bircher et al. 2022](../../sources/f/focal-spot-circular-edge-traceable_bircher_2022.md) — Traceable x-ray focal spot reconstruction by circular edge analysis: from sub-microfocus to mesofocus
- [Costin & Touron 2022](../../sources/f/focal-spot-characterisation-micro-nano-en12543_costin_2022.md) — Méthodes de caractérisation de la tache focale des générateurs RX de type micro et nano foyer : contribution à l'évolution de la norme EN 12543
- [EN 12543-1:1999](../../sources/e/en-12543-focal-spot-scanning-slit_cen_1999.md) — EN 12543-1:1999 — Non-destructive testing — Characteristics of focal spots in industrial X-ray systems for use in non-destructive testing — Part 1: Scanning method; EN …
- [Ewert et al. 2021](../../sources/f/focal-spot-structured-targets_ewert_2021.md) — Schnelle Messung und tomographische Rekonstruktion von Brennflecken < 5 µm durch Aufnahmen strukturierter Prüfkörper
- [Ewert et al. 2022a](../../sources/d/duplex-plate-iqi-high-energy-radiography_ewert_2022.md) — Neue Testkörper zur Messung der Basisortsauflösung und Unschärfe sowie für die Brennfleckmessung in der Hochenergie-Radiographie [New test bodies for measuring basic …
- [Ewert et al. 2022b](../../sources/f/focal-spot-standard-drafts-nanoxspot_ewert_2022.md) — EMPIR-Projekt NanoXSpot: Neue Normentwürfe für die Brennfleckmessung an Röntgenröhren im Makro-, Mikro- und Nanometerbereich für Hersteller und Anwender
- [gVXR](../../software/gvxr.md)
- [Illerhaus & Onel 2014](../../sources/t/tube-current-voltage-ct-comparison_illerhaus_2014.md) — Mehr Strom oder mehr Spannung, ein Vergleich dreier Röntgenröhren in der CT. DGZfP-Jahrestagung 2014, Potsdam, Di.1.A.1
- [ISO 32543-1:2024](../../sources/i/iso-32543-focal-spot-series_iso_2026.md) — ISO 32543-1:2024 — EN ISO 32543-1:2025 Non-destructive testing — Characteristics of focal spots in industrial X-ray systems — Part 1: Pinhole camera radiographic method; …
- [Kueh et al. 2016](../../sources/p/penumbra-focal-spot-mixture-model_kueh_2016.md) — Modelling the penumbra in Computed Tomography
- [Leblanc et al. 2026](../../sources/f/focal-spot-shape-tungsten-sphere_leblanc_2026.md) — Focal spot shape estimation of computed X-ray radiography devices using multiple regions of interest on a single image of a tungsten sphere
- [Maulin 2022](../../sources/h/high-energy-high-resolution-imaging-system_maulin_2022.md) — Développement d'un système d'imagerie haute énergie et haute résolution
- [Reuter et al. 2023](../../sources/c/ctsimu2-realistic-simulation_reuter_2023.md) — Introduction to "Realistic Simulation of real CT systems with a basic-qualified Simulation Software — CTSimU2"
- [Schumacher et al. 2022](../../sources/f/focal-spot-round-robin-nanoxspot_schumacher_2022.md) — EMPIR-Projekt NanoXSpot: Ringversuch zur Untersuchung der neu entwickelten Methoden für die Brennfleckmessung an Röntgenröhren im Mikro- und Nanometerbereich
- [Song et al. 2023](../../sources/l/linac-focal-spot-slit-scan-high-energy-ct_song_2023.md) — 高能工业CT电子直线加速器焦点测量方法与装置研制

## Built from

- [areas/P0-08/digest.md](../../../areas/P0-08/digest.md) — L2 "Detectors, focal spot and unsharpness"; snowball additions "Source"; language-sweep additions "Focal spot standards and measurement" and "High-energy CT chain and linac focal spot"; gaps after the language sweep; terminology
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-08; § 3.3 (focal-spot bodies); § 5.1 track T03 item (blocked focal-spot items)

<!-- referenced-by:start -->
## Referenced by

- [Focal spot, geometric unsharpness and source stability](focal-spot-and-source-stability.md)
- [Glossary: S](../../glossary/s.md)
- [High-energy (MeV) CT](high-energy-mev-ct.md)
- [Measuring resolution and noise](../../stages/resolution-and-noise-measurement.md)
- [Objects for resolution, image quality and the focal spot](../reference-objects/resolution-and-image-quality-objects.md)
- [Reference objects for high-energy CT and dense parts](../reference-objects/high-energy-and-dense-part-artefacts.md)
- [X-ray physics and material limits](README.md)
<!-- referenced-by:end -->
