[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Defect, porosity and fibre reference objects

# Defect, porosity and fibre reference objects

To know how well CT finds and sizes pores, voids or fibres, one needs an object whose internal features are known, yet internal features cannot be touched by a probe.
The sources solve this by making the features open, calibrating them, and then closing the object, or by etching features that are sealed afterwards.

## In brief

- Most [defect](../../glossary/d.md#defect) artefacts are dismountable: the features are measured while open and become internal [reference defects](../../glossary/r.md#reference-defect) once the parts are joined.
- Early artefacts used regular shapes such as hemispherical calottes; a keynote quotes criticism that these do not look like additive-manufacturing pores.
- Newer ones imitate process pores: [lack of fusion](../../glossary/l.md#lack-of-fusion), keyhole and [spatter](../../glossary/s.md#spatter) shapes, or real pores made by over-melting.
- A silicon [phantom](../../glossary/p.md#phantom) made by microfabrication sealed holes down to a few micrometres by bonding without adhesive.
- Pores holding [unfused powder](../../glossary/u.md#unfused-powder) are harder for grey-value [segmentation](../../glossary/s.md#segmentation) than empty ones.
- A fibre-length object exists; no fibre-orientation artefact was found.

## Machined and etched pores

- A Padova object is an aluminium cylinder with four pins whose end faces carry micro-milled hemispherical calottes [Hermanek & Carmignato 2016](../../sources/p/porosity-reference-object-xct_hermanek_2016.md).
  - It holds 72 defects of 100–500 µm, 18 per pin; two optical systems calibrated them with expanded [uncertainty](../../glossary/u.md#uncertainty) 1.8–2.5 µm.
  - With the best voltage and current, CT diameter errors stayed below 5 µm and depth errors below 3 µm; the 100–200 µm defects were harder.
  - Diameter and depth only suit regular shapes; volume [measurands](../../glossary/m.md#measurand) were left for later work.
- A keynote quotes a published criticism that such machined calottes do not represent pores in [additive manufacturing](../../glossary/a.md#additive-manufacturing) [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md).
  - It also states that no material-independent traceable method for pore measurement had been shown.
- NIST etched hole arrays into single-crystal silicon by photolithography and [deep reactive ion etching](../../glossary/d.md#deep-reactive-ion-etching) [Kim et al. 2025b](../../sources/x/xct-flaw-phantom-photolithography_kim_2025.md).
  - Diameters fall in √2 steps from 400 µm to 4.4 µm; depths are about 30–65 µm; layouts follow a Sobol sequence or are clustered.
  - Some cavities have scalloped walls that imitate lack-of-fusion pores.
  - [Direct bonding](../../glossary/d.md#direct-bonding) to a blank chip closes the holes without adhesive; scanning electron microscopy gives the reference sizes.
  - CT measurements of the phantoms were future work; silicon attenuates weakly.
- A two-piece steel cylinder from laser powder-bed fusion carries 14 surface slots, 1 mm long, 40 µm deep, 10 µm to 1 mm wide [Kim et al. 2019b](../../sources/x/xct-pod-am-defects-signal-response_kim_2019.md).
  - Mated in a polymer holder, the slots become internal; optical topography gives their volumes with 3–13 % uncertainty.
  - It served a [probability-of-detection](../../stages/probability-of-detection.md) study.

## Process-like pores

- A Padova object for [laser powder bed fusion](../../glossary/l.md#laser-powder-bed-fusion) is a 5 mm printed cylinder with open-top defects shaped like lack-of-fusion, keyhole and spatter pores [Bonato et al. 2025](../../sources/c/ct-porosity-reference-object-pbf_bonato_2025.md).
  - The top is milled and polished and closed by a polished counterpart.
  - The defects are calibrated by fusing [focus-variation microscopy](../../glossary/f.md#focus-variation-microscopy) with local high-resolution CT, using the calotte object as reference.
  - With powder trapped in pores, deviations for the smallest pores exceeded 50 % with one commercial algorithm.
- A Basque and Zaragoza group built a "modular volumetric artefact" that holds real [porosity](../../glossary/p.md#porosity) [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md):
  - a 3 mm AlSi10Mg plate printed with about 40 % too much energy is clamped between two machined half-cylinders, Ø30 or Ø50 mm and 60 mm long;
  - the plate is cut by wire erosion (recast layer below 8 µm) and can be removed, so an accredited laboratory calibrates ten pores optically;
  - pore calibration U = 0.005 mm (k = 2); eight 4 mm alumina spheres glued in milled seats give the scale.
  - It serves the [substitution method](../../glossary/s.md#substitution-method) for a nozzle-like part of matching [wall thicknesses](../../glossary/w.md#wall-thickness).
- An electron-beam-melted Ti6Al4V bar of 6 mm carries designed features of 50–1400 µm, some empty, some holding unfused powder [Tawfik et al. 2020](../../sources/a/am-artifact-unfused-powder-ct_tawfik_2020.md).
  - At 7 µm voxels CT agreed with the microscope within 2 %; at 75 µm within 15 % for large defects, and small ones vanished.
  - Solid, semi-fused and unfused material had distinct [grey values](../../glossary/g.md#grey-value).

## Defect test blocks in Chinese aerospace practice

The following are known from abstracts only.

- An aircraft maker's group places an assembled block with micro-defects in the region of interest of metal AM parts [Meng & Xiao 2024](../../sources/a/am-microdefect-ct-sensitivity-test-block_meng_2024.md).
  - The smallest undetectable defect grew as magnification fell and as distance from the axis grew.
- A precision-machinery institute checked micro-CT on artificial defects against metallographic sections [Tu et al. 2024](../../sources/a/am-small-defects-microct-metallography_tu_2024.md).
  - At 5 µm voxels, 20 µm defects were found and CT and sections differed by less than 10 µm.
- A study of reference blocks for laser-melted aviation parts varied hole form, position, [roughness](../../glossary/r.md#roughness) and block making [Cong et al. 2024](../../sources/a/aviation-slm-reference-test-blocks-ct_cong_2024.md).
  - Through holes were easier to detect than blind holes; holes near the centre suffered more from [ring artefacts](../../glossary/r.md#ring-artefact).

## Virtual porosity

- A digital porosity twin modelled spherical pores and simulated their scan; it is described on [Virtual reference objects and digital records](virtual-reference-objects.md) [Bircher et al. 2021](../../sources/t/traceable-porosity-digital-twins_bircher_2021.md).

## Fibre artefacts

- A Padova object calibrates fibre length for glass-fibre-reinforced polypropylene [Zanini & Carmignato 2019](../../sources/f/fibre-length-measurement-xct-composites_zanini_2019.md):
  - single glass fibres, straight, curved, crossing or touching, lie between two thin transparent polymer layers of matrix-like density;
  - their lengths are calibrated optically through the layers; the two sub-samples are then sandwiched between layers cut from a real part;
  - 41 fibres of 0.076–1.5 mm and 0.68–4.2 mm; CT expanded uncertainty 8.7 µm, with [normalised errors](../../glossary/n.md#normalised-error) below 1 for all fibres.
- A review names an earlier fibre gauge of 125 µm glass fibres; its paper was behind a wall [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- Fibre-orientation studies use manual fits on small cut-outs as ground truth, not a calibrated artefact [Salaberger et al. 2015](../../sources/f/fibre-orientation-accuracy-xct_salaberger_2015.md).
- Fibre measurement itself is on [Fibre orientation and length](../../stages/fibre-orientation-and-length.md).

## Gaps and open questions

- No artefact for fibre orientation, foams or elastomers was found.
- How to calibrate internal features traceably without dismounting remains open; see [How reference objects are calibrated](calibrating-reference-objects.md).
- The process-like artefacts were shown for one alloy each; transfer to dense alloys needs further study [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md).

## See also

- [Pore and void measures](../../stages/pore-and-void-measures.md) — what is measured on pores.
- [Probability of detection](../../stages/probability-of-detection.md) — reference defects in detection studies.
- [Defect detection and segmentation](../../stages/defect-detection-and-segmentation.md) — finding defects in the volume.
- [Defects by material and process](../defects-by-material-and-process/README.md) — the defects these objects imitate.

## Sources

- [Bircher et al. 2021](../../sources/t/traceable-porosity-digital-twins_bircher_2021.md) — High-resolution X-ray computed tomography for additive manufacturing: towards traceable porosity defect measurements using digital twins
- [Bonato et al. 2025](../../sources/c/ct-porosity-reference-object-pbf_bonato_2025.md) — Improving X-ray CT porosity analysis towards enhanced in-situ monitoring and real-time defect prediction in metal laser powder bed fusion
- [Cong et al. 2024](../../sources/a/aviation-slm-reference-test-blocks-ct_cong_2024.md) — 航空增材SLM制件对比试块的代表性研究 [Representativeness of reference test blocks for aviation additive SLM parts]
- [Dewulf et al. 2022](../../sources/m/metrological-traceability-performance-xct_dewulf_2022.md) — Advances in the metrological traceability and performance of X-ray computed tomography
- [Hermanek & Carmignato 2016](../../sources/p/porosity-reference-object-xct_hermanek_2016.md) — Reference object for evaluating the accuracy of porosity measurements by X-ray computed tomography
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Holgado et al. 2025](../../sources/p/porosity-evaluation-classification-am-xct_holgado_2025.md) — Metrological evaluation and classification of porosity in metal additive manufacturing using X-ray computed tomography
- [Kim et al. 2019b](../../sources/x/xct-pod-am-defects-signal-response_kim_2019.md) — Probability of detection of X-ray computed tomography of additive manufacturing defects
- [Kim et al. 2025b](../../sources/x/xct-flaw-phantom-photolithography_kim_2025.md) — X-ray computed tomography flaw phantom development: stepper photolithography and deep reactive ion etching — fabrication and reference measurements
- [Meng & Xiao 2024](../../sources/a/am-microdefect-ct-sensitivity-test-block_meng_2024.md) — 一种金属增材结构中微缺陷的工业CT检测灵敏度验证方法 [A sensitivity verification method of industrial CT detection for micro-defects in metal additive manufacturing structures]
- [Salaberger et al. 2015](../../sources/f/fibre-orientation-accuracy-xct_salaberger_2015.md) — Assessment of accuracy of fibre orientation measurement using X-ray computed tomography
- [Tawfik et al. 2020](../../sources/a/am-artifact-unfused-powder-ct_tawfik_2020.md) — Development of an additive manufactured artifact to characterize unfused powder using computed tomography
- [Tu et al. 2024](../../sources/a/am-small-defects-microct-metallography_tu_2024.md) — 增材制造小缺陷的显微CT检测 [Micro-CT detection of small defects in additive manufacturing]
- [Zanini & Carmignato 2019](../../sources/f/fibre-length-measurement-xct-composites_zanini_2019.md) — Enhancing fiber length measurements performed by X-ray computed tomography for improving the production quality of composite materials

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 "Porosity and defect artefacts", "Composites/fibres", snowball and language-sweep defect items; L2 "AM defects", "Defect/porosity artefacts"
- [overviews/P0.md](../../../overviews/P0.md) — § 3.6; § 4 track T06; stage table row O; § 5.1 track T06 item attributed to P0-09

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing defects](../defects-by-material-and-process/additive-manufacturing-defects.md)
- [Casting defects](../defects-by-material-and-process/casting-defects.md)
- [Composite defects](../defects-by-material-and-process/composite-defects.md)
- [Defect detection and segmentation](../../stages/defect-detection-and-segmentation.md)
- [Defect type coverage](../../threads/defect-type-coverage.md)
- [Defects, voids and fill (stage O)](../../stages/O-defects-voids-fill.md)
- [Families of reference objects](reference-object-families.md)
- [Fibre orientation and length](../../stages/fibre-orientation-and-length.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: U](../../glossary/u.md)
- [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md)
- [Objects for resolution, image quality and the focal spot](resolution-and-image-quality-objects.md)
- [Pore and void measures](../../stages/pore-and-void-measures.md)
- [Probability of detection](../../stages/probability-of-detection.md)
- [Reference objects and calibration artefacts](README.md)
- [Virtual reference objects and digital records](virtual-reference-objects.md)
- [Workpiece-like reference objects and master samples](workpiece-like-reference-objects.md)
<!-- referenced-by:end -->
