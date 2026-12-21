[Home](../README.md) › [Glossary](README.md) › U

# Glossary: U

### U-Net

*Also: U-net; U-Nets*

A convolutional neural network design used by several sources for image-to-image tasks such as artefact extraction and volume improvement.
[Park et al. 2017](../sources/n/nonlinear-decomposition-ct-metal-artifact-reduction_park_2017.md) [Rahman et al. 2023](../sources/d/deep-learning-workflow-accelerated-industrial-xct_rahman_2023.md) The research holds no description of its structure.

Main article: [Learned segmentation](../stages/learned-segmentation.md)

### U3D

*Also: Universal 3D; ECMA-363*

A binary 3D format for meshes, points and lines with levels of detail, embeddable in PDF; it defines no PMI. [Ecma International 2007](../sources/u/u3d-universal-3d-file-format_ecma_2007.md)

Main article: [JT, IGES and 3D PDF](../topics/cad-and-pmi-inputs/lightweight-and-legacy-cad-formats.md)

### Uncertainty

A term with several senses in the record:
- the GUM's [measurement uncertainty](m.md#measurement-uncertainty): the spread of values that can reasonably be attributed to the measured quantity;
- in ISO GPS, further terms attached to the specification and the method rather than to the measurement alone, such as [specification uncertainty](s.md#specification-uncertainty), [correlation uncertainty](c.md#correlation-uncertainty) and [method uncertainty](m.md#method-uncertainty): see [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md);
- in verification tests of instruments, the [test value uncertainty](t.md#test-value-uncertainty) of ISO 14253-5;
- in computing, the numerical variability of results between runs and platforms: see [Floating-point results across platforms](../topics/reproducibility-and-archival/floating-point-reproducibility.md) and [Accepting a re-run](../topics/reproducibility-and-archival/accepting-a-re-run.md).
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

Main article: [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md)

### Uncertainty budget

*Also: uncertainty budgets; Messunsicherheitsbudget; Messunsicherheitsbilanz; bilan d'incertitude; 不確かさのバジェット*

A table of the contributions to a measurement uncertainty, each with its standard uncertainty, and of how they combine. [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md)

Main article: [Experimental uncertainty routes](../stages/experimental-uncertainty-routes.md)

### Undercut

*Also: undercuts; Einbrandkerbe*

A groove melted into the base metal along the toe of a weld and not filled. (general definition)
It is among the weld imperfections that visual testing assesses against ISO 5817. [Meißner 2011](../sources/s/sichtpruefung-schweissverbindungen-bewertung_meissner_2011.md)

Main article: [Welding and brazing imperfections](../topics/defects-by-material-and-process/welding-and-brazing-imperfections.md)

### Unequally disposed zone

*Also: unequal zone; UZ; unequally disposed profile; unequally disposed*

A profile tolerance zone not centred on the exact surface; ISO writes UZ with a signed offset, ASME an unequally disposed modifier. [Humienny & Zdrojewski 2023](../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md) [ISO 1660:2017](../sources/i/iso-1660-profile-tolerancing_iso_2017.md)

Main article: [Geometrical tolerances and their modifiers](../topics/tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md)

### Unfused powder

*Also: entrapped powder; powder-filled pore; powder-filled pores*

Loose metal powder left inside a pore or cavity of an additively made part. [Tawfik et al. 2020](../sources/a/am-artifact-unfused-powder-ct_tawfik_2020.md)
It makes grey-value segmentation of small pores much less accurate. [Bonato et al. 2025](../sources/c/ct-porosity-reference-object-pbf_bonato_2025.md)

Main article: [Defect, porosity and fibre reference objects](../topics/reference-objects/defect-and-porosity-artefacts.md)

### Unique identifier

*Also: UID; UIDs; DICOM UID; SOP instance UID; Frame of Reference UID*

A globally unique dotted number that DICOM gives each study, series, object and frame of reference, so files can refer to each other. (general definition)
In DICONDE the identifiers make each inspection traceable. [Jacob et al. 2023](../sources/d/diconde-ndt-data-exchange_jacob_2023.md)

Main article: [DICONDE and DICOM](../topics/ct-data-formats/diconde-and-dicom.md)

### Unsigned distance field

*Also: UDF; unsigned distance function*

A function that gives, at each point in space, the distance to the nearest surface, with no sign for inside or outside. (general definition)
One interface-extraction method derives labelled regions from a learned field of this kind. [Chen et al. 2025](../sources/m/material-interface-generation-udf-non-manifold_chen_2025.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### UUID

*Also: UUIDs; universally unique identifier; universally unique identifiers; GUID*

A 128-bit identifier, written as 32 hexadecimal digits in five groups, that is unique without a central registry. (general definition)
A joint STEP and QIF practice uses UUIDs to link design characteristics to measured results. [CAx Implementor Forum and Digital Metrology… 2026](../sources/r/rp-cross-domain-exchange-downstream_caxif_2026.md)

Main article: [Linking the definition to inspection data](../topics/cad-and-pmi-inputs/definition-to-inspection-links.md)
