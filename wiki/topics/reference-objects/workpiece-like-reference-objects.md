[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Workpiece-like reference objects and master samples

# Workpiece-like reference objects and master samples

Generic artefacts show how a CT system performs in general, but the [uncertainty](../../glossary/u.md#uncertainty) of a real measuring task needs a reference that looks like the part: same material, similar size, similar features.
This page covers such workpiece-like objects, artefacts for [additive manufacturing](../../glossary/a.md#additive-manufacturing) and surface texture, and the master samples that serve as references in production.

## In brief

- The [substitution method](../../glossary/s.md#substitution-method) compares CT results on a calibrated object similar to the part; similarity in material, size and geometry motivates these designs.
- A [workpiece-near reference standard](../../glossary/w.md#workpiece-near-reference-standard) made from a cast cylinder head was split into segments so tactile probes could reach the inside.
- Additive-manufacturing artefacts carry pins, holes, spheres, walls and rough surfaces; some hide features under covers that come off for calibration.
- Same-material artefacts in titanium and AlSi10Mg were built to match the parts measured.
- A battery-cell object of real electrode sheets used fiducials seen by both the optical reference and CT.
- In production, an approved [master sample](../../glossary/m.md#master-sample) is the reference for checking fixtures; one thesis proposes making them by additive manufacturing.

## Why look like the part

- ISO 15530-3 uses [calibrated workpieces](../../glossary/c.md#calibrated-workpiece) of similar size and geometry for the uncertainty of a task [ISO 15530-3:2011](../../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md).
- A fibre-length object was built to meet the similarity conditions of attenuation, transmission length, geometry and procedure [Zanini & Carmignato 2019](../../sources/f/fibre-length-measurement-xct-composites_zanini_2019.md).
- A review's design guide asks that [measurands](../../glossary/m.md#measurand) match the final application [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- The routes themselves are on [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md).

## Cast and freeform standards

- PTB and BAM split a miniaturised sand-cast aluminium single-cylinder head into four segments [Bartscher et al. 2011](../../sources/c/cast-freeform-reference-standard_bartscher_2011.md).
  - Each segment carries [registration](../../glossary/r.md#registration) features (spheres on carbon-fibre rods, cylinders) so CT and tactile data can be aligned.
  - CT patches of 1 mm were compared with single tactile points on surfaces with [roughness](../../glossary/r.md#roughness) Rz 2–135 µm.
  - [Sub-voxel](../../glossary/s.md#sub-voxel) accuracy claims held only for smooth, single-material surfaces; rough surfaces gave deviations of the order of a voxel.
  - Tactile surface normals from the probe force deviated up to 25° from the true normal in a cited study.
- A European project made hyperbolic-paraboloid freeforms in titanium, with fitted steel spheres, and in polymer, with empty calottes [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md).
  - Scale correction by hole-foil substitution cut the freeform grid-point failure rate from 82 % to 17.2 %.
  - Scale correction from sphere diameters failed on the polymer freeform, whose calottes were of low quality.
- A review names a double-sine freeform [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).

## Artefacts for additive manufacturing

- A Zaragoza multi-feature standard has four corner spheres as datum, stairs, leaning walls, hollow cylinders and sinusoidal and rough profiles [Albajez et al. 2021](../../sources/r/reference-standard-xct-macro-micro_albajez_2021.md).
  - Some features sit under detachable covers, so a CMM and a focus-variation microscope can calibrate them before CT.
  - Spheres are Ø12 mm at 57 and 40 mm spacing; the prototype is printed in polymer.
  - For a 2.00 mm feature: CMM 1.915 mm, U = 49.81 µm; microscope 1.897 mm, U = 9.91 µm; [normalised error](../../glossary/n.md#normalised-error) 0.354.
- PTB built an AlSi10Mg test artefact after the ISO/ASTM 52902 test-artefact standard (designation only here) [Krasniqi et al. 2025](../../sources/a/am-alsi10mg-test-artifact-ct-cmm_krasniqi_2025.md).
  - It has pins, holes, spheres, length specimens and inclined surfaces, measured by CMM and CT beside a calibrated [hole plate](../../glossary/h.md#hole-plate).
  - Between-wall distances showed an offset of about 40 µm; their expanded uncertainty was 41.0 µm.
  - Roughness (13.6 µm) and systematic errors (15 µm) were the largest contributions.
- A Nanjing group made hole plates of the same titanium alloy as its lattice parts [Su et al. 2019](../../sources/l/lattice-dimension-traceable-holeplate_su_2019.md); see [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md).
- A modular AlSi10Mg artefact with real pores serves substitution for a nozzle-like part [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md); see [Defect, porosity and fibre reference objects](defect-and-porosity-artefacts.md).
- A Zaragoza study tested low-cost polymer precision spheres on a printed resin base as a cheaper route to such standards [Gallardo et al. 2022](../../sources/p/polymer-spheres-dimensional-stability-ct-standard_gallardo_2022.md); see [Materials and stability of reference objects](artefact-materials-and-stability.md).

## Surface texture

- NPL made a 3D roughness sample by electron-beam melting, with spheres, one-sided steps and four faces of Ra 10–40 µm [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md).
- A keynote names surface-texture [material measures](../../glossary/m.md#material-measure) of the ISO 25178-70 kind used for CT [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- A review names artificial-roughness specimens [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).

## Battery cells

- NPL built a flat object from real cathode and anode sheets, laser-cut so the anode overhangs in steps, between glass plates [Yao et al. 2025](../../sources/b/battery-electrode-misalignment-reference_yao_2025.md).
  - It is 19 mm × 7 mm with seven steps of 0.25 mm, each 1 mm wide; coatings of 45–60 µm sit on foils of 9–16 µm.
  - [Fiducial markers](../../glossary/f.md#fiducial) seen by both instruments make the optical and CT sampling lines coincide.
  - Reference values come from [confocal laser scanning microscopy](../../glossary/c.md#confocal-laser-scanning-microscopy); CT differed by less than 12 µm (1.2 voxels) on average.
  - A full uncertainty evaluation was not yet possible.

## Master samples and reference parts in production

- In automotive production part approval, the master sample is the reference used to calibrate and validate checking fixtures and production devices and to train operators [Fischer 2021](../../sources/m/master-sample-additive-manufacturing-ppap_fischer_2021.md).
  - A Brazilian thesis calls making it a major cost and time bottleneck and proposes making it by additive manufacturing; only the abstract was read.
- Checking fixtures and master samples in [first article](../../glossary/f.md#first-article) and approval practice are on [Production part approval and initial-sample approval](../first-article-inspection/production-part-approval.md).

## Assemblies

- No [reference object](../../glossary/r.md#reference-object) for assemblies, electronics or [wall thickness](../../glossary/w.md#wall-thickness) was found.
- The closest are metal–polymer test objects; see [Artefacts for material influence and multi-material parts](material-influence-artefacts.md).

## Gaps and open questions

- The Zaragoza standard's CT results on several systems were left for further work.
- How the uncertainty of a calibrated artefact carries over to real parts of other material and size is open in the record.
- Whether same-material artefacts or material-neutral ones better serve [traceability](../../glossary/t.md#traceability) of real parts is open; see [Design criteria and the choice of artefact](artefact-design-and-choice.md).

## See also

- [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md) — how calibrated workpieces enter the uncertainty.
- [CT standards for additive manufacturing](../ct-standards-and-verification/additive-manufacturing-ct-standards.md) — standards for CT of additive parts.
- [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md) — the freeform comparisons these objects test.
- [Measuring and recording results in first article inspection](../first-article-inspection/fai-measurement-and-results.md) — measurement in first article inspection.

## Sources

- [Albajez et al. 2021](../../sources/r/reference-standard-xct-macro-micro_albajez_2021.md) — Reference standard for the uncertainty estimation of X-ray computed tomography measurements of complex macro- and micro-geometries
- [Bartscher et al. 2011](../../sources/c/cast-freeform-reference-standard_bartscher_2011.md) — Application of an industrial CT reference standard for cast freeform shaped workpieces
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Fischer 2021](../../sources/m/master-sample-additive-manufacturing-ppap_fischer_2021.md) — Projeto para manufatura aditiva (DFAM) aplicado na fabricação de "peça modelo" utilizada na validação de gabaritos de controle e dispositivos de produção
- [Gallardo et al. 2022](../../sources/p/polymer-spheres-dimensional-stability-ct-standard_gallardo_2022.md) — Evaluación de la estabilidad dimensional de esferas calibradas poliméricas para su aplicación en un patrón de referencia para tomografía computarizada (CT) [Evaluation …
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md) — Metrological evaluation and classification of porosity in metal additive manufacturing using X-ray computed tomography
- [ISO 15530-3:2011](../../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md) — ISO 15530-3:2011 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 3: Use of calibrated workpieces or measurement standards
- [Krasniqi et al. 2025](../../sources/a/am-alsi10mg-test-artifact-ct-cmm_krasniqi_2025.md) — Evaluation of CT and CMM measurement uncertainty for an additively manufactured AlSi10Mg test artifact
- [Neuschaefer-Rube 2022](../../sources/a/advanct-final-publishable-report_euramet_2021.md) — 17IND08 AdvanCT — Advanced Computed Tomography for dimensional and surface measurements in industry
- [Su et al. 2019](../../sources/l/lattice-dimension-traceable-holeplate_su_2019.md) — 基于轮廓特征的点阵尺寸可溯源测量 [Traceable dimensional measurement of lattice structures based on contour features]
- [Yao et al. 2025](../../sources/b/battery-electrode-misalignment-reference_yao_2025.md) — Development of reference standards for metrological evaluation of battery electrode misalignment using X-ray computed tomography
- [Zanini & Carmignato 2019](../../sources/f/fibre-length-measurement-xct-composites_zanini_2019.md) — Enhancing fiber length measurements performed by X-ray computed tomography for improving the production quality of composite materials

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 "Workpiece-like and freeform standards", "Surface texture artefacts"; L2 "Task-specific / uncertainty (substitution)"; language-sweep open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 3.3 (master samples); § 3.6
- [AREAS.md](../../../AREAS.md) — scope notes for P0-09

<!-- referenced-by:start -->
## Referenced by

- [Batteries, mechanical assemblies and foams](../defects-by-material-and-process/batteries-assemblies-and-foams.md)
- [Experimental uncertainty routes](../../stages/experimental-uncertainty-routes.md)
- [Families of reference objects](reference-object-families.md)
- [Glossary: W](../../glossary/w.md)
- [Reference objects and calibration artefacts](README.md)
<!-- referenced-by:end -->
