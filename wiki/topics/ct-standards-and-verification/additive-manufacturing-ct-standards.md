[Home](../../README.md) › [Topics](../README.md) › [CT standards and performance verification](README.md) › Additive manufacturing CT standards

# CT standards for additive manufacturing

Parts made by [additive manufacturing](../../glossary/a.md#additive-manufacturing) often have internal features and pores that only CT can reach, and standards bodies have started documents for CT of such parts.
Most are joint ISO/ASTM or ASTM documents held by designation only, or still in preparation; the most detailed published practice is a set of laboratory protocols and a round robin built on them.

## In brief

- ASTM E3166 covers non-destructive examination of metal additive aerospace parts after build; the record holds its designation, title and edition only.
- ISO/ASTM TR 52905:2023 covers [defect](../../glossary/d.md#defect) detection by NDT in metal additive parts; as a joint ISO/ASTM document it is held by designation, title and edition only.
- A preliminary work item, ISO/ASTM PWI 52971, on dimensional measurements on CT images of additive parts, was agreed in March 2025.
- ASTM is drafting a practice for CT examination of additive components (WK71550).
- A series of four "standard method" papers sets micro-CT protocols for a 10 mm coupon: porosity, density, surface roughness and powder.
- A round robin of ten laboratories used those protocols: every flaw was found, but quantitative values differed.

## Standards and drafts

- [ASTM E3166](../../sources/a/astm-e3166-nde-metal-am-parts_astm_2020.md) Standard Guide for Nondestructive Examination of Metal Additively Manufactured Aerospace Parts After Build; edition 2020 as cited, developed as work item WK47031; current edition not verified.
- [ISO/ASTM TR 52905:2023](../../sources/i/iso-astm-tr-52905-am-defect-detection_iso_2023.md) Additive manufacturing of metals — [Non-destructive testing](../../glossary/n.md#non-destructive-testing) and evaluation — Defect detection in parts; first edition, June 2023.
  - Defect classes of additive processes are on [Additive manufacturing defects](../defects-by-material-and-process/additive-manufacturing-defects.md).
- Four further joint ISO/ASTM documents were seen by designation only. Their subjects:
  - test artefacts for the geometric capability of additive systems;
  - post-processing, inspection and testing of powder-bed parts;
  - [installation, operational and performance qualification](../../glossary/i.md#installation-operational-and-performance-qualification) of laser powder-bed equipment;
  - [acceptance tests](../../glossary/a.md#acceptance-test) for laser metal powder-bed machines in aerospace.
- ISO/TC 261 and ASTM F42 (joint group 59) agreed the preliminary work item ISO/ASTM PWI 52971 "Additive manufacturing — NDT and evaluation — Dimensional measurements on XCT images" in March 2025 [Obaton et al. 2025](../../sources/i/image-quality-ct-standardisation_obaton_2025.md).
- ASTM drafts named by the same paper: WK71550 (CT examination of additive components) and WK84977 (quality of CT dimensional measurements with [representative quality indicators](../../glossary/i.md#image-quality-indicator)).
- In 2019 the round-robin authors cited the draft technical report that became TR 52905 and the ASTM work item WK47031 as under development [du Plessis et al. 2019](../../sources/l/lab-xct-metal-am-round-robin_duplessis_2019.md).

## Laboratory protocols for an additive coupon

- Four method papers (2018) set micro-CT workflows for metal additive quality control on a fixed 10 mm cube coupon of Ti6Al4V, so that results from different machines and CT laboratories can be compared [du Plessis et al. 2018 (four papers)](../../sources/m/microct-am-qc-standard-methods-series_duplessis_2018.md).
  - Part 1, [porosity](../../glossary/p.md#porosity): scan settings; tilt of 10–45° in foam to avoid edge artefacts; no [denoising](../../glossary/d.md#denoising); strong [beam-hardening correction](../../glossary/b.md#beam-hardening-correction); [segmentation](../../glossary/s.md#segmentation) with minimal user choice.
  - Part 1 also classifies pores, for example subsurface [lack of fusion](../../glossary/l.md#lack-of-fusion) against pores along the build direction.
  - Part 2, density: mean density from the CT total volume ([sub-voxel](../../glossary/s.md#sub-voxel) edge, pores included) and balance mass, compared with the [Archimedes method](../../glossary/a.md#archimedes-method).
  - Part 3, [roughness](../../glossary/r.md#roughness) of as-built faces from the same scan, compared with a tactile profile.
  - Part 4, powder feedstock: sample preparation, scan, particle and internal-pore or impurity analysis.
  - A fifth protocol, on [witness specimens](../../glossary/w.md#witness-specimen), exists only as an online protocol.
- Settings named: about 1 µm voxel per mm of part, 15 µm voxels, 200 kV, a 0.5 mm filter, 2400 projections with frame averaging.
- Reported result for part 2: nine coupons; CT density agreed well with Archimedes except one outlier, attributed to water entering surface-connected pores in the Archimedes test.
- Stated limits: written around one commercial analysis package (steps described as transferable), one material, no [uncertainty](../../glossary/u.md#uncertainty) statement.
  - Heavier metals need higher voltage and stronger beam-hardening correction, as stated.

## The round robin on additive parts

- Ten micro-CT laboratories measured three Ti6Al4V parts made by [laser powder bed fusion](../../glossary/l.md#laser-powder-bed-fusion), each with a characteristic flaw, using the published protocols but without information on the parts [du Plessis et al. 2019](../../sources/l/lab-xct-metal-am-round-robin_duplessis_2019.md).
- All found the flaws; porosity, pore size, roughness and warping values differed widely. The full account is on [CT interlaboratory comparisons](ct-interlaboratory-comparisons.md).
- The authors propose protocol changes and note that the steps for roughness and CAD alignment were under-specified.

## Other links to additive parts

- Ceramic disc image quality indicators were made by vat photopolymerisation for the detail-sensitivity work towards ISO 15708-5 [Obaton et al. 2025](../../sources/i/image-quality-ct-standardisation_obaton_2025.md); see [Image quality and resolution verification](ct-image-quality-verification.md).
- Two French conference papers on reference standards representing additive parts and a comparison on them were not readable.
- Additive product definition and [build records](../../glossary/b.md#build-record) are on [Product definition for additive manufacturing](../cad-and-pmi-inputs/additive-manufacturing-product-definition.md) and [Additive manufacturing data and build records](../report-formats/additive-manufacturing-data-records.md).

## Gaps and open questions

- The content of the ASTM and joint ISO/ASTM documents is not in the record.
- PWI 52971 and WK71550 had no published text.
- The coupon protocols cover one alloy and carry no uncertainty statement.

## See also

- [Additive manufacturing defects](../defects-by-material-and-process/additive-manufacturing-defects.md) — the defects these documents are meant to find.
- [Pore and void measures](../../stages/pore-and-void-measures.md) — measuring pores in CT data.
- [NDT standards for CT systems](ndt-ct-standards.md) — the general CT standards.
- [Defect criticality and acceptance](../../stages/defect-criticality-and-acceptance.md) — acceptance of defects found by CT.

## Sources

- [ASTM E3166](../../sources/a/astm-e3166-nde-metal-am-parts_astm_2020.md) — ASTM E3166 — Standard Guide for Nondestructive Examination of Metal Additively Manufactured Aerospace Parts After Build
- [du Plessis et al. 2018](../../sources/m/microct-am-qc-standard-methods-series_duplessis_2018.md) — Standard method for microCT-based additive manufacturing quality control 1: Porosity analysis
- [du Plessis et al. 2019](../../sources/l/lab-xct-metal-am-round-robin_duplessis_2019.md) — Laboratory X-ray tomography for metal additive manufacturing: round robin test
- [ISO/ASTM TR 52905:2023](../../sources/i/iso-astm-tr-52905-am-defect-detection_iso_2023.md) — ISO/ASTM TR 52905:2023 — Additive manufacturing of metals — Non-destructive testing and evaluation — Defect detection in parts
- [Obaton et al. 2025](../../sources/i/image-quality-ct-standardisation_obaton_2025.md) — Determination of the image quality in computed tomography and its standardisation

## Built from

- [areas/P0-07/digest.md](../../../areas/P0-07/digest.md) — L3 overview (AM-specific standards; snowball additions); L2 topic "NDT CT system performance"
- [overviews/P0.md](../../../overviews/P0.md) — § 3.6 (defect definitions and acceptance)
- [AREAS.md](../../../AREAS.md) — scope additions for P0-07 (AM-specific CT standards; PWI 52971)

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing defects](../defects-by-material-and-process/additive-manufacturing-defects.md)
- [CT interlaboratory comparisons](ct-interlaboratory-comparisons.md)
- [CT standards and performance verification](README.md)
- [Defect type coverage](../../threads/defect-type-coverage.md)
- [History and status of CT standardisation](ct-standardisation-history-and-status.md)
- [NDT standards for CT systems](ndt-ct-standards.md)
- [Workpiece-like reference objects and master samples](../reference-objects/workpiece-like-reference-objects.md)
<!-- referenced-by:end -->
