[Home](../../README.md) › [Topics](../README.md) › [Reference objects and calibration artefacts](README.md) › Reference objects for high-energy CT and dense parts

# Reference objects for high-energy CT and dense parts

Steel, nickel alloys and thick castings need high [tube voltages](../../glossary/t.md#tube-voltage) or MeV linear accelerators, and the usual artefacts of ruby, aluminium and carbon fibre are then too thin or too transparent to test anything.
The research found test bodies for [resolution](../../glossary/r.md#resolution), image quality and geometry at these energies, but no calibrated length artefact for dense parts.

## In brief

- PTB scales [hole plates](../../glossary/h.md#hole-plate) up with tube voltage and lists zirconia and tungsten carbide for 450–600 kV.
- A Japanese proposal casts low-attenuation beryllium inserts into aluminium, so they appear as voids of known shape.
- A 450 kV set-up was calibrated with three steel spheres and then used on a nickel-alloy turbine blade.
- Line-pair cylinders in brass were scanned on a 12 MeV [linear accelerator](../../glossary/l.md#linear-accelerator); a Chinese card verified a 6 MeV system.
- A tungsten duplex-plate indicator was designed for energies above 1 MeV and steel thicker than 25 mm.
- No dimensional length artefact calibrated for steel or nickel parts at MeV energies was found.

## Why ordinary artefacts fall short

- A review notes that artefacts for tomographic use need full penetration, while radiographic geometry artefacts may be of dense material [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md).
- The draft German tests of 2011 hardly tested internal features, which prompted the Japanese insert proposal [Osawa et al. 2011](../../sources/g/gauges-industrial-xct-evaluation_osawa_2011.md).
- At high energy, duplex-wire indicators give too little contrast above 1 MeV and 25 mm of steel [Ewert et al. 2022a](../../sources/d/duplex-plate-iqi-high-energy-radiography_ewert_2022.md).
- Penetration limits by material and voltage are on [Penetration limits and voltage selection](../xray-physics-and-material-limits/penetration-limits-and-voltage-selection.md); MeV physics is on [High-energy (MeV) CT](../xray-physics-and-material-limits/high-energy-mev-ct.md).

## Length and internal-feature gauges

- PTB's hole-plate sizing runs from 66 × 11 mm plates with 5.5 mm holes at 450 kV to 77 × 13 mm with 6 mm holes at 600 kV, for aluminium [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md).
  - Zirconia and tungsten carbide are listed for 450–600 kV; the full table is on [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md).
- A Japanese gauge embeds precisely machined beryllium cylinders in epoxy [Osawa et al. 2011](../../sources/g/gauges-industrial-xct-evaluation_osawa_2011.md).
  - Beryllium (Z = 4, expansion about 11.3e-6 /K, melting point 1287 °C) shows as a void of pre-calibrated shape.
  - For high-energy CT the inserts would be cast into a low-melting metal such as aluminium; this is a proposal.
  - The meeting paper shows the inserts distinguishable in a scan; no dimensional results are given.
- A Nanjing group calibrated titanium-alloy hole plates and scanned them at 450 kV with 200 µm voxels [Su et al. 2019](../../sources/l/lattice-dimension-traceable-holeplate_su_2019.md).
- A Japanese survey notes national-institute work in 2013–2015 with a maker on a high-energy, high-resolution dimensional CT for large parts [Matsuzaki 2017](../../sources/d/dimensional-xct-accuracy-survey_matsuzaki_2017.md).

## Geometry calibration at high voltage

- BAM calibrated a freely movable 450 kV mesofocus set-up from about 30 [projections](../../glossary/p.md#projection) of three steel spheres in a 3D-printed frame [Zscherpel et al. 2022](../../sources/m/mesofocus-450kv-ct-geometric-calibration_zscherpel_2022.md).
  - Example results: a detector shift of about 7.4 pixels and tilts of about 2.24° and 0.13°.
  - The set-up then scanned a turbine blade 20 cm high and up to 40 mm thick (Ni 63 %, W 13 %, Co 11 %, Cr 8 %).
  - [Basic spatial resolution](../../glossary/b.md#basic-spatial-resolution) at 450 kV was stated as 0.1 mm (duplex-wire pair D10); no calibration [uncertainty](../../glossary/u.md#uncertainty) was given.

## Resolution and image-quality bodies

- BAM made line-pair cylinders after the draft EN 16016-3 in brass and scanned one on a 12 MeV linac [Staude & Goebbels 2011](../../sources/s/spatial-resolution-mtf-line-pairs-ct_staude_2011.md).
  - Conditions: 20 mm iron [prefilter](../../glossary/p.md#prefilter), magnification 1.38, voxel 0.145 mm; line pairs and the edge MTF gave nearly the same resolution.
- A Chinese test card verified a 6 MeV system at 1 LP/mm when line-pair modulation exceeded 10 % and the [contrast-to-noise ratio](../../glossary/c.md#contrast-to-noise-ratio) exceeded 3 [Xiao et al. 2024](../../sources/c/ct-spatial-resolution-test-card-6mev_xiao_2024.md).
  - Only the abstract was read; material and geometry of the card were not seen.
- A Chinese comparison used a line-pair gauge of feeler-gauge leaves and an aluminium disc on a 450 kV system and two 6 MV linacs [Guo et al. 2015](../../sources/c/ct-spatial-resolution-two-methods_guo_2015.md).
- A German group revived a 1960s design as a duplex-plate [image quality indicator](../../glossary/i.md#image-quality-indicator) [Ewert et al. 2022a](../../sources/d/duplex-plate-iqi-high-energy-radiography_ewert_2022.md):
  - tungsten plate pairs of rectangular section, gap equal to plate thickness, height six times the thickness;
  - checked by simulation and by linac shots through steel stacks up to 100 mm;
  - a curved copper edge after IEC 62976:2017 gives the linac [focal spot](../../glossary/f.md#focal-spot) from the MTF.
  - Only the two-page abstract was read; it was proposed for international standardisation.
- Linac focal-spot methods are on [Measuring the focal spot](../xray-physics-and-material-limits/focal-spot-measurement.md).

## Gaps and open questions

- No calibrated length artefact for steel, nickel alloys or tungsten at MeV energies was found readable.
- The 2022 review of high-energy CT was behind a wall.
- How detector penetration depth affects scale calibration on dense parts is open [Neuschaefer-Rube et al. 2022](../../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md).

## See also

- [High-energy (MeV) CT](../xray-physics-and-material-limits/high-energy-mev-ct.md) — sources and detectors at MeV energies.
- [Metal and multi-material effects](../xray-physics-and-material-limits/metal-and-multi-material-effects.md) — what dense metal does to the image.
- [Artefacts for material influence and multi-material parts](material-influence-artefacts.md) — artefacts for material effects at lower energy.
- [Objects for resolution, image quality and the focal spot](resolution-and-image-quality-objects.md) — resolution objects in general.

## Sources

- [Bartscher et al. 2013](../../sources/c/ct-coordinate-metrology-ptb-overview_bartscher_2013.md) — Coordinate metrology using computed tomography systems — an overview of PTB's activities with a focus to standardization
- [Ewert et al. 2022a](../../sources/d/duplex-plate-iqi-high-energy-radiography_ewert_2022.md) — Neue Testkörper zur Messung der Basisortsauflösung und Unschärfe sowie für die Brennfleckmessung in der Hochenergie-Radiographie [New test bodies for measuring basic …
- [Guo et al. 2015](../../sources/c/ct-spatial-resolution-two-methods_guo_2015.md) — 工业CT系统空间分辨率两种测试方法分析与评价 [Analysis and evaluation of two assessment techniques for ICT scanner spatial resolution measurement]
- [Heřmánek 2017](../../sources/r/reference-standards-traceable-xct_hermanek_2017.md) — Reference standards and methods for traceable X-ray computed tomography dimensional metrology
- [Matsuzaki 2017](../../sources/d/dimensional-xct-accuracy-survey_matsuzaki_2017.md) — 計測用X線CTの高精度化に関する調査研究 [A survey on improving accuracy of dimensional X-ray computed tomography]
- [Neuschaefer-Rube et al. 2022](../../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md) — Validation of a fast and traceable radiographic scale calibration of dimensional computed tomography
- [Osawa et al. 2011](../../sources/g/gauges-industrial-xct-evaluation_osawa_2011.md) — 産業用X線CT装置の幾何形状計測精度検証のための基準器開発 [Development of gauges used for evaluation of dimension measurement capability of industrial X-ray CT systems]
- [Staude & Goebbels 2011](../../sources/s/spatial-resolution-mtf-line-pairs-ct_staude_2011.md) — Ortsauflösung in der Computertomographie – Vergleich von MTF und Linienpaarstrukturen [Spatial resolution in computed tomography – comparison of MTF and line-pair …
- [Su et al. 2019](../../sources/l/lattice-dimension-traceable-holeplate_su_2019.md) — 基于轮廓特征的点阵尺寸可溯源测量 [Traceable dimensional measurement of lattice structures based on contour features]
- [Xiao et al. 2024](../../sources/c/ct-spatial-resolution-test-card-6mev_xiao_2024.md) — 工业CT空间分辨力测试卡设计及测试方法研究 [Design and test method of an industrial CT spatial-resolution test card]
- [Zscherpel et al. 2022](../../sources/m/mesofocus-450kv-ct-geometric-calibration_zscherpel_2022.md) — Neue Möglichkeiten für die CT durch Mesofocus-Röhren mit 450 kV [New possibilities for CT with 450 kV mesofocus tubes]

## Built from

- [areas/P0-09/digest.md](../../../areas/P0-09/digest.md) — L3 gaps on heavy metals and high-energy CT; snowball item on the beryllium-insert gauge; language-sweep German and Chinese items
- [overviews/P0.md](../../../overviews/P0.md) — § 3.5; § 5.1 track T01 item on MeV dimensional artefacts
- [AREAS.md](../../../AREAS.md) — scope additions for P0-09 (heavy metals and high-energy CT)

<!-- referenced-by:start -->
## Referenced by

- [Artefacts for material influence and multi-material parts](material-influence-artefacts.md)
- [Families of reference objects](reference-object-families.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: D](../../glossary/d.md)
- [High-energy (MeV) CT](../xray-physics-and-material-limits/high-energy-mev-ct.md)
- [Hole plates, calotte standards and step gauges](hole-plates-and-step-gauges.md)
- [Material and defect coverage](../../threads/material-and-defect-coverage.md)
- [Objects for resolution, image quality and the focal spot](resolution-and-image-quality-objects.md)
- [Reference objects and calibration artefacts](README.md)
<!-- referenced-by:end -->
