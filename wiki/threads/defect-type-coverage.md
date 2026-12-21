[Home](../README.md) › [Threads](README.md) › [Material and defect coverage](material-and-defect-coverage.md) › Defect types

# Defect type coverage

Each kind of [defect](../glossary/d.md#defect) reaches a CT inspection in three forms: a taxonomy that names it, an acceptance document that limits it, and methods that find and measure it in CT data.
This page goes through the defect types and says, for each, which of the three the research holds and whether open code exists; the [material classes](../glossary/m.md#material-class) are on [Material and defect coverage](material-and-defect-coverage.md).

## In brief

- [Gas porosity](../glossary/p.md#pore) and [voids](../glossary/v.md#void) are the best covered: a CT-native casting guideline, many method sources and several open tools.
- Additive-manufacturing defects have catalogues and method sources, but the joint ISO/ASTM documents are held by designation only.
- [Cracks](../glossary/c.md#crack), [inclusions](../glossary/i.md#inclusion), [weld imperfections](../glossary/i.md#imperfection), density variation, fill and [potting](../glossary/e.md#encapsulation), foam cells and assembly defects have taxonomies or nothing; CT method sources are missing or only transferred from other fields.
- Most [acceptance limits](../glossary/a.md#acceptance-limit) are 2D or visual, and how a 2D limit becomes a volumetric one is open.
- Criticality sources tie CT-measured pores to [fatigue](../glossary/f.md#fatigue); [fracture-mechanics](../glossary/f.md#fracture-mechanics) procedures were not found in open form.
- No source gives the size [uncertainty](../glossary/u.md#uncertainty) of a pore as a function of threshold and [voxel size](../glossary/v.md#voxel-size).

## Where defects come up

- [Defects by material and process](../topics/defects-by-material-and-process/README.md) holds the taxonomies and acceptance documents, process by process; start with [Taxonomy and acceptance layers](../topics/defects-by-material-and-process/taxonomy-and-acceptance-layers.md) and [Defect, imperfection, flaw and discontinuity](../topics/defects-by-material-and-process/defect-imperfection-flaw-vocabulary.md).
- [stage O (defects, voids and fill)](../stages/O-defects-voids-fill.md) holds the methods: [Defect detection and segmentation](../stages/defect-detection-and-segmentation.md), [Pore and void measures](../stages/pore-and-void-measures.md), [Fibre orientation and length](../stages/fibre-orientation-and-length.md), [Probability of detection](../stages/probability-of-detection.md) and [Defect criticality and acceptance](../stages/defect-criticality-and-acceptance.md).
- [Reference objects](../topics/reference-objects/README.md) holds artefacts with known defects; see [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md).
- [CT standards and performance verification](../topics/ct-standards-and-verification/README.md) holds the CT standards for additive parts; see [CT standards for additive manufacturing](../topics/ct-standards-and-verification/additive-manufacturing-ct-standards.md).
- Defect analysis needs the volume: it runs at [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) and [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md) and is lost at [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md).

## Defect types

### Gas porosity and voids

- Acceptance: the CT-native casting guideline [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) and its 2D companion; example limits for additive parts [NASA-STD-6030](../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md).
- Methods: many; see [Defect detection and segmentation](../stages/defect-detection-and-segmentation.md) and [Pore and void measures](../stages/pore-and-void-measures.md).
- Open code: [PoreSpy](../software/porespy.md), [BoneJ](../software/bonej.md), [MorphoLibJ](../software/morpholibj.md), [scikit-image](../software/scikit-image.md), [nnU-Net](../software/nnu-net.md), [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md).

### Lack of fusion and keyhole pores

- Additive processes leave [lack of fusion](../glossary/l.md#lack-of-fusion) and [keyhole pores](../glossary/k.md#keyhole-pore) beside gas pores.
- Taxonomy: a German catalogue for [laser powder-bed fusion](../glossary/l.md#laser-powder-bed-fusion) [VDI 3405-2.8](../sources/v/vdi-3405-2-8-pbf-lb-defect-catalogue_vdi_2022.md); the ISO/ASTM report on defect detection [ISO/ASTM TR 52905](../sources/i/iso-astm-tr-52905-am-defect-detection_iso_2023.md) by designation only.
- Methods: classification from shape features [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md). Open code: generic region properties only.

### Trapped powder

- No taxonomy entry; one CT study on cubes that trap [unfused powder](../glossary/u.md#unfused-powder) [Kim et al. 2019a](../sources/x/xct-acquisition-parameters-image-quality-pod_kim_2019.md). No open code.

### Fibre misorientation and length

- A fibre-length [reference object](../glossary/r.md#reference-object) [Zanini & Carmignato 2019](../sources/f/fibre-length-measurement-xct-composites_zanini_2019.md); orientation and tracking sources on [Fibre orientation and length](../stages/fibre-orientation-and-length.md).
- Open code: [structure-tensor](../software/structure-tensor.md) for orientation; none for tracking single fibres.

### Cracks, planar defects and delamination

- [Delamination](../glossary/d.md#delamination) and other planar defects are named in the process taxonomies; CT limits for planar defects are asserted, not measured [Waller et al. 2014](../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md).
- Methods: only a thin-gap thresholding method from geology, transferred [Deng et al. 2016](../sources/i/iterative-local-thresholding-fracture_deng_2016.md). No open code.

### Inclusions and foreign bodies

- Taxonomies only; no CT method source and no open code.

### Density variation in powder parts

- CT values correlated with density in pressed powder compacts in one 1995 study [Ohashi & Arakawa 1995](../sources/d/density-distribution-powder-compacts-xct_ohashi_1995.md); no method source in the stage research. See [Powder metallurgy and sintering defects](../topics/defects-by-material-and-process/powder-metallurgy-and-sintering-defects.md).

### Weld imperfections

- Classification [ISO 6520-1](../sources/i/iso-6520-1-fusion-weld-imperfections_iso_2007.md) and [quality levels](../glossary/q.md#quality-level) [ISO 5817](../sources/i/iso-5817-weld-quality-levels_iso_2023.md); no CT method source. See [Welding and brazing imperfections](../topics/defects-by-material-and-process/welding-and-brazing-imperfections.md).

### Solder and grid-array voids

- Void criteria on a scale of thermal-cycle life, with an X-ray method; the limit values were not visible [IEC 61191-6](../sources/i/iec-61191-6-bga-lga-void-criteria_iec_2010.md).
- Methods: 2D only [Neeluru & Ahuja 2019](../sources/v/void-segmentation-bga-unet-synthetic_neeluru_2019.md). See [Electronics assembly defects](../topics/defects-by-material-and-process/electronics-assembly-defects.md).

### Fill, potting, impregnation, underfill and encapsulation

- Nothing found in the stage research; workmanship standards give bubble and void limits for potting.

### Foam cell defects

- Standards on cell structure only; no defect source.

### Assembly defects

- Missing or misplaced parts, seating and gaps: no source; one space standard is a lead. See [Batteries, mechanical assemblies and foams](../topics/defects-by-material-and-process/batteries-assemblies-and-foams.md).

### Geometric defects

- [Springback modes](../glossary/s.md#springback) of a stamped rail [Jung et al. 2013](../sources/s/s-rail-springback-mode-classification_jung_2013.md); [warpage](../glossary/w.md#warpage) metrics from deviations to CAD [Martin et al. 2021](../sources/w/warpage-metrics-composite-components_martin_2021.md). See [Wall thickness and warpage](../stages/wall-thickness-and-warpage.md).
- Open code: point-to-mesh distances in [libigl](../software/libigl.md), [trimesh](../software/trimesh.md) and [Open3D](../software/open3d.md); no warpage tool.

## Acceptance and criticality

- Two layers recur: a taxonomy and an acceptance document; acceptance is mostly 2D or visual, and CT-native criteria are rare [BDG P 201–P 203](../sources/b/bdg-vdg-p201-p202-p203-casting-porosity_bdg_2010.md). See [Two-dimensional and volumetric acceptance](../topics/defects-by-material-and-process/two-dimensional-and-volumetric-acceptance.md).
- The casting guideline states that 2D [area porosity](../glossary/a.md#area-porosity) and volume [porosity](../glossary/p.md#porosity) are not comparable, and that CT gives no information on leak-tightness.
- Optical-glass, solder-void and space-standard classes remain unmapped to volumetric quantities.
- Criticality: fatigue models from CT pore fields [Moon et al. 2021](../sources/p/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.md) [Palchoudhary et al. 2024](../sources/m/multiscale-probabilistic-hcf-process-pores_palchoudhary_2024.md); detectable flaw sizes for fracture-critical parts [NASA-STD-5009C](../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md).
- BS 7910 and API 579 were not found in open form. See [Defect criticality and fitness for purpose](../topics/defects-by-material-and-process/defect-criticality-and-fitness-for-purpose.md).
- Additive bridges: an FDA guidance [US Food and Drug Administration 2017](../sources/a/am-medical-devices-technical-considerations_fda_2017.md), a Chinese CT porosity standard [SAC. GB/T 44524-2024](../sources/g/gbt-44524-am-metal-porosity-ct_sac.md) and a porosity reference object [Bonato et al. 2025](../sources/c/ct-porosity-reference-object-pbf_bonato_2025.md).

## Detection and size uncertainty

- [Probability of detection](../glossary/p.md#probability-of-detection) for CT rests on two NIST papers; [detection uncertainty](../glossary/d.md#detection-uncertainty) is a kind of its own [Grześkowiak 2024](../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md).
- [Scatter](../glossary/s.md#scatter) changed detectability in simulation [Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md); [digital twins](../glossary/d.md#digital-twin) of porosity give traceable references [Bircher et al. 2021](../sources/t/traceable-porosity-digital-twins_bircher_2021.md).
- No source gives the uncertainty of pore volume, diameter or [sphericity](../glossary/s.md#sphericity) against threshold and voxel size. See [Uncertainty from end to end](uncertainty-end-to-end.md).

## Gaps and open questions

- CT methods for cracks, inclusions, welds, fill and potting, foams and assemblies; density variation by CT in the stage research.
- Mapping 2D acceptance onto volumetric quantities beyond the casting guideline; a crosswalk between national casting schemes.
- Fracture-mechanics translation of CT findings; a POD study for CT on fracture-critical parts.
- Porosity artefacts with real process pores; a fibre-orientation artefact.
- The consolidated list is on [Gaps and open questions](gaps-and-open-questions.md).

## See also

- [Material and defect coverage](material-and-defect-coverage.md) — the material classes.
- [Defects, voids and fill (stage O)](../stages/O-defects-voids-fill.md) — the stage page.
- [Defects by material and process](../topics/defects-by-material-and-process/README.md) and [Taxonomy and acceptance layers](../topics/defects-by-material-and-process/taxonomy-and-acceptance-layers.md) — taxonomies and acceptance by process.
- [National standards families that parallel ISO](national-standards-families.md) — national defect schemes among the other national families.

## Sources

- [Andriiashen et al. 2024](../sources/x/xray-scatter-defect-detection-pod_andriiashen_2024.md) — Quantifying the effect of X-ray scattering for data generation in real-time defect detection
- [BDG P 201, P 202, P 203](../sources/b/bdg-vdg-p201-p202-p203-casting-porosity_bdg_2010.md) — BDG-Richtlinie P 202:2010-09 / VDG-Merkblatt P 202 Volumendefizite von Gussstücken aus Aluminium-, Magnesium- und Zinkgusslegierungen (English: Volume deficits 
- [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) — BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deut
- [Bircher et al. 2021](../sources/t/traceable-porosity-digital-twins_bircher_2021.md) — High-resolution X-ray computed tomography for additive manufacturing: towards traceable porosity defect measurements using digital twins
- [Bonato et al. 2025](../sources/c/ct-porosity-reference-object-pbf_bonato_2025.md) — Improving X-ray CT porosity analysis towards enhanced in-situ monitoring and real-time defect prediction in metal laser powder bed fusion
- [BoneJ](../software/bonej.md)
- [Deng et al. 2016](../sources/i/iterative-local-thresholding-fracture_deng_2016.md) — Quantifying fracture geometry with X-ray tomography: Technique of Iterative Local Thresholding (TILT) for 3D image segmentation
- [Grześkowiak 2024](../sources/n/ndt-uncertainty-reliability-pod_grzeskowiak_2024.md) — Niepewność i wiarygodność badań nieniszczących, Część 1
- [IEC 61191-6:2010](../sources/i/iec-61191-6-bga-lga-void-criteria_iec_2010.md) — IEC 61191-6:2010 — Printed board assemblies — Part 6: Evaluation criteria for voids in soldered joints of BGA and LGA and measurement method
- [ISO 5817:2023](../sources/i/iso-5817-weld-quality-levels_iso_2023.md) — ISO 5817:2023 — Welding — Fusion-welded joints in steel, nickel, titanium and their alloys (beam welding excluded) — Quality levels for imperfections
- [ISO 6520-1:2007](../sources/i/iso-6520-1-fusion-weld-imperfections_iso_2007.md) — ISO 6520-1:2007 — Welding and allied processes — Classification of geometric imperfections in metallic materials — Part 1: Fusion welding
- [ISO/ASTM TR 52905:2023](../sources/i/iso-astm-tr-52905-am-defect-detection_iso_2023.md) — ISO/ASTM TR 52905:2023 — Additive manufacturing of metals — Non-destructive testing and evaluation — Defect detection in parts
- [Jung et al. 2013](../sources/s/s-rail-springback-mode-classification_jung_2013.md) — Investigation of shape accuracy in the forming of a thin-walled S-rail with classification of springback modes
- [Kim et al. 2019a](../sources/x/xct-acquisition-parameters-image-quality-pod_kim_2019.md) — The Influence of X-Ray Computed Tomography Acquisition Parameters on Image Quality and Probability of Detection of Additive Manufacturing Defects
- [libigl](../software/libigl.md)
- [Martin et al. 2021](../sources/w/warpage-metrics-composite-components_martin_2021.md) — Quantitative Characterization of Warpage for Composite Components
- [Moon et al. 2021](../sources/p/pore-surface-characteristics-fatigue-nn-lpbf_moon_2021.md) — Impact of Surface and Pore Characteristics on Fatigue Life of Laser Powder Bed Fusion Ti-6Al-4V Alloy Described by Neural Network Models
- [MorphoLibJ](../software/morpholibj.md)
- [NASA 2021b](../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md) — NASA-STD-6030 Additive Manufacturing Requirements for Spaceflight Systems
- [NASA 2023](../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md) — NASA-STD-5009C Nondestructive Evaluation Requirements for Fracture Critical Metallic Components
- [Neeluru & Ahuja 2019](../sources/v/void-segmentation-bga-unet-synthetic_neeluru_2019.md) — Void region segmentation in ball grid array using U-Net approach and synthetic data
- [nnU-Net](../software/nnu-net.md)
- [Ohashi & Arakawa 1995](../sources/d/density-distribution-powder-compacts-xct_ohashi_1995.md) — X線CTスキャナによる粉末成形体密度分布の測定 (Density Distribution Measurement for Powder Compacts Using an X-ray CT Scanner)
- [Open3D](../software/open3d.md)
- [Palchoudhary et al. 2024](../sources/m/multiscale-probabilistic-hcf-process-pores_palchoudhary_2024.md) — A multi-scale probabilistic methodology to predict high-cycle fatigue lifetime for alloys with process-induced pores
- [PoreSpy](../software/porespy.md)
- [Poudel et al. 2022](../sources/v/volumetric-defect-classification-feature-based-am_poudel_2022.md) — Feature-based volumetric defect classification in metal additive manufacturing
- [SAC. GB/T 44524-2024](../sources/g/gbt-44524-am-metal-porosity-ct_sac.md) — SAC. GB/T 44524-2024 — 增材制造 金属制件孔隙率 工业计算机层析成像（CT）检测方法 (Additive manufacturing — Porosity of metal parts — Industrial computed tomography (CT) testing method), published …
- [scikit-image](../software/scikit-image.md)
- [structure-tensor](../software/structure-tensor.md)
- [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md)
- [trimesh](../software/trimesh.md)
- [US Food and Drug Administration 2017](../sources/a/am-medical-devices-technical-considerations_fda_2017.md) — Technical Considerations for Additive Manufactured Medical Devices — Guidance for Industry and FDA Staff
- [VDI 3405 Blatt 2.8:2022-12](../sources/v/vdi-3405-2-8-pbf-lb-defect-catalogue_vdi_2022.md) — VDI 3405 Blatt 2.8:2022-12 — Additive Fertigungsverfahren — Pulverbettbasiertes Schmelzen von Metall mittels Laserstrahl (PBF-LB/M) — Fehlerkatalog — Fehlerbilder beim …
- [Waller et al. 2014](../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md) — Nondestructive Evaluation of Additive Manufacturing: State-of-the-Discipline Report
- [Zanini & Carmignato 2019](../sources/f/fibre-length-measurement-xct-composites_zanini_2019.md) — Enhancing fiber length measurements performed by X-ray computed tomography for improving the production quality of composite materials

## Built from

- [overviews/T12.md](../../overviews/T12.md) — § 4.3 (defect types, criticality, acceptance); § 5.2 "Defects"
- [overviews/P0.md](../../overviews/P0.md) — § 3.6 (defect definitions and acceptance); § 5.1 block T06

<!-- referenced-by:start -->
## Referenced by

- [Cross-cutting threads](README.md)
- [Gaps by processing stage](gaps-by-stage.md)
- [Gaps by subject](gaps-by-subject.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Material and defect coverage](material-and-defect-coverage.md)
<!-- referenced-by:end -->
