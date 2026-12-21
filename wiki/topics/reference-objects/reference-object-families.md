[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Families of reference objects

# Families of reference objects

A [reference object](../../glossary/r.md#reference-object) is a part whose dimensions or other properties were measured beforehand with a smaller [uncertainty](../../glossary/u.md#uncertainty), so that a CT scan of it shows how far the CT result is off.
Reference objects come in families, each built to expose one kind of error: scale, probing, [material influence](../../glossary/m.md#material-influence), scanner geometry, [resolution](../../glossary/r.md#resolution), [defects](../../glossary/d.md#defect), or the errors of one particular task.

## In brief

- The sources use many words for the same thing: reference standard, reference object, test object, artefact, [phantom](../../glossary/p.md#phantom), [calibrated workpiece](../../glossary/c.md#calibrated-workpiece), [material measure](../../glossary/m.md#material-measure).
- Reviews sort CT artefacts by purpose: verification and scale, specific properties such as resolution or [porosity](../../glossary/p.md#porosity), [geometry calibration](../../glossary/g.md#geometry-calibration), and uncertainty of a task.
- One grouping separates artefacts with strong material influence (hole plates, calotte standards) from those with almost none (sphere arrangements).
- Spheres dominate because a sphere centre hardly depends on where the surface is placed.
- Many designs are known only through reviews; their primary papers were behind walls.
- No artefact was found for assemblies, electronics or [wall thickness](../../glossary/w.md#wall-thickness), nor for foams, elastomers or most ceramics.

## What counts as a reference object

- The record's terms cover documentary standards and physical ones; "standard" can mean either, and "phantom" also names density phantoms in [non-destructive testing](../../glossary/n.md#non-destructive-testing) ([overviews/P0.md](../../../overviews/P0.md) § 6.2).
- A [calibrated workpiece](../../glossary/c.md#calibrated-workpiece) is a real part, or one like it, calibrated on a more accurate instrument for the [substitution method](../../glossary/s.md#substitution-method) [ISO 15530-3:2011](../../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md).
- A reference object can be simulated instead of made; such virtual objects are on [Virtual reference objects and digital records](virtual-reference-objects.md).
- In production, an approved [master sample](../../glossary/m.md#master-sample) plays a similar part for checking fixtures; see [Workpiece-like reference objects and master samples](workpiece-like-reference-objects.md).

## How the reviews group them

- A Padova thesis gives the fullest structured review, by purpose [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md):
  - performance verification and scale correction: sphere arrangements, hole and calotte arrangements, plane-parallel features, others;
  - application-specific standards: structural and [spatial resolution](../../glossary/s.md#spatial-resolution), [focal spot](../../glossary/f.md#focal-spot), drift, porosity, fibres, nominal-to-actual comparison;
  - geometry calibration of the instrument;
  - uncertainty evaluation with calibrated workpieces.
- A CIRP keynote maps artefact types to tests and error sources, and lists 14 types of length standard in one figure [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- A second Padova thesis reviews sphere objects, calotte standards, fibre and step gauges, step cylinders, a freeform cylinder head and porosity objects [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md).
- A Croatian thesis surveys reference objects by purpose (voxel-size correction, grey-value threshold, others) and by geometry [Horvatić Novak 2018](../../sources/c/ct-traceability-dimensional-metrology-thesis_horvaticnovak_2018.md).
  - It also lists the objects circulated in two international CT comparisons.
- A review of geometry calibration notes that many phantom designs come from medical cone-beam CT and transfer because they are purely geometric [Ferrucci et al. 2015](../../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md).
- PTB slides group length-test artefacts by material influence [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md):
  - with material influence: [hole plates](../../glossary/h.md#hole-plate), [calotte plate](../../glossary/c.md#calotte-plate) and [calotte cube](../../glossary/c.md#calotte-cube), and internal features;
  - with negligible material influence: multi-sphere "probe forests" and stylus stars.
- A PTB paper on a cast freeform standard also shows other PTB objects: a (10 mm)³ titanium calotte cube, a PMMA cylinder with spherical landmarks, and a ruby micro-tetrahedron of 0.5 mm spheres [Bartscher et al. 2011](../../sources/c/cast-freeform-reference-standard_bartscher_2011.md).

## The families and where each is described

### Length and scale

- [Ball bars](../../glossary/b.md#ball-bar), [ball plates](../../glossary/b.md#ball-plate), [sphere forests](../../glossary/s.md#sphere-forest), [multi-sphere standards](../../glossary/m.md#multi-sphere-standard) and [tetrahedra](../../glossary/t.md#tetrahedron-artefact): [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](sphere-based-length-standards.md).
- Hole plates, calotte standards and [step gauges](../../glossary/s.md#step-gauge): [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md).
- A [gauge block](../../glossary/g.md#gauge-block) is of limited use in CT: the beam crosses the whole block, so usable lengths stay near 30 mm [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md).

### Probing, form and threshold

- Single calibrated spheres test probing form and size; pairs of spheres let one sphere set the surface threshold for the other [Moroni & Petrò 2018](../../sources/p/performance-verification-3d-xct-discussion_moroni_2018.md).
- See [Sphere-based standards: spheres, ball bars, ball plates, sphere forests and tetrahedra](sphere-based-length-standards.md), section on single spheres.

### Material influence and penetration

- [Step cylinders](../../glossary/s.md#step-cylinder), hole plates in several poses, [hole cubes](../../glossary/m.md#multi-material-hole-cube) and dismountable multi-material bodies: [Artefacts for material influence and multi-material parts](material-influence-artefacts.md).

### Instrument geometry and voxel size

- Point-marker phantoms, [hole grids](../../glossary/h.md#hole-grid-standard), calibration tubes and sphere bodies: [Objects for geometry and voxel-size calibration](geometry-calibration-objects.md).

### Resolution, image quality and focal spot

- [Hourglass standards](../../glossary/h.md#hourglass-standard), frequency-response cylinders, line-pair bodies, hole discs and focal-spot objects: [Objects for resolution, image quality and the focal spot](resolution-and-image-quality-objects.md).

### Defects, porosity and fibres

- Closed calottes, etched and printed pores, unfused-powder artefacts and fibre-length objects: [Defect, porosity and fibre reference objects](defect-and-porosity-artefacts.md).

### Task-specific and workpiece-like

- Cast and freeform standards, additive-manufacturing artefacts, battery objects and master samples: [Workpiece-like reference objects and master samples](workpiece-like-reference-objects.md).

### High energy and dense parts

- Embedded-insert gauges, linac line-pair bodies and plate-type indicators: [Reference objects for high-energy CT and dense parts](high-energy-and-dense-part-artefacts.md).

## Designs known only through reviews

The research holds no primary description of the following; they appear in reviews and catalogues only.

- A "cactus" step gauge of aluminium with internal grooves, a replica step gauge and a miniature step gauge [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- A [pan flute gauge](../../glossary/p.md#pan-flute-gauge) of glass tubes on carbon fibre, a [CT calibration tube](../../glossary/c.md#ct-calibration-tube), a "CT tree", a "CT crown" and a "mini probe" [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- A multi-material sphere of bonded hemispheres, a double-sine freeform and artificial-roughness specimens [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- A ball rail, a star probe, a sphere disk and a local-curvature object, named as examples [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
- Commercial artefacts are known only where a paper names one as used; catalogues were not used as sources.

## Gaps and open questions

- Primary papers on the cactus step gauge, the tetrahedron, an early ball bar, the hourglass, the fibre gauge and the CT tube were behind walls and not read.
- No artefact was found for assemblies, electronics or wall-thickness measurement.
- Beyond glass spheres and borosilicate tubes, nothing was found on foams, glass, elastomers or ceramics as artefact or workpiece-like materials.
- Fibre-orientation artefacts are missing; only fibre length has one.
- Whether artefacts with low and with high material influence test the same error sources is open; see [Design criteria and the choice of artefact](artefact-design-and-choice.md).

## See also

- [stage R (calibration and verification workflows)](../../stages/R-calibration-and-verification.md) — the workflows that use these objects.
- [Acceptance and reverification test documents for CT](../ct-standards-and-verification/ct-acceptance-test-documents.md) — the tests that prescribe some of them.
- [How reference objects are calibrated](calibrating-reference-objects.md) — how their reference values are obtained.
- [Materials and stability of reference objects](artefact-materials-and-stability.md) — what they are made of and how long they last.

## Sources

- [Bartscher et al. 2011](../../sources/c/cast-freeform-reference-standard_bartscher_2011.md) — Application of an industrial CT reference standard for cast freeform shaped workpieces
- [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md) — Coordinate metrology using computed tomography systems — an overview of PTB's activities with a focus to standardization
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Ferrucci et al. 2015](../../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md) — Towards geometrical calibration of x-ray computed tomography systems — a review
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Horvatić Novak 2018](../../sources/c/ct-traceability-dimensional-metrology-thesis_horvaticnovak_2018.md) — Uspostavljanje sljedivosti kod računalne tomografije u dimenzionalnom mjeriteljstvu [Establishing traceability of computed tomography in dimensional metrology]
- [ISO 15530-3:2011](../../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md) — ISO 15530-3:2011 — GPS — CMM: Technique for determining the uncertainty of measurement — Part 3: Use of calibrated workpieces or measurement standards
- [Kowaluk & Ratajczyk 2015](../../sources/c/ct-accuracy-test-gauges_kowaluk_2015.md) — Wzorce do badania dokładności przemysłowych tomografów komputerowych i przykłady ich zastosowania [Gauges for accuracy tests of industrial CT scanners and examples of …
- [Moroni & Petrò 2018](../../sources/p/performance-verification-3d-xct-discussion_moroni_2018.md) — A discussion on performance verification of 3D X-ray computed tomography systems
- [Zanini 2017](../../sources/x/xct-coordinate-metrology-industrial_zanini_2017.md) — X-ray computed tomography for coordinate metrology and industrial applications

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 overview (scope, topics, gaps, terminology); L2 "Artefact families by purpose"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-09; § 3.3; § 6.2 (phantom, standard)
- [AREAS.md](../../../AREAS.md) — scope notes and scope additions for P0-09

<!-- referenced-by:start -->
## Referenced by

- [Batteries, mechanical assemblies and foams](../defects-by-material-and-process/batteries-assemblies-and-foams.md)
- [Design criteria and the choice of artefact](artefact-design-and-choice.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: R](../../glossary/r.md)
- [Reference objects and calibration artefacts](README.md)
- [Topics](../README.md)
<!-- referenced-by:end -->
