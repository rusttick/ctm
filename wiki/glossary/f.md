[Home](../README.md) › [Glossary](README.md) › F

# Glossary: F

### FDK algorithm

*Also: FDK; Feldkamp-Davis-Kress; Feldkamp–Davis–Kress; Feldkamp algorithm*

The analytical reconstruction for circular cone-beam scans: a filtered back-projection with a fixed filter and weights.
Because the data are incomplete away from the central plane, it leaves a position-dependent geometric deviation. [Xue et al. 2014](../sources/f/fdk-geometric-deviation-cone-beam-measurement_xue_2014.md) [Lagerwerf et al. 2020](../sources/n/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Filtered back-projection

*Also: FBP; filtered backprojection; filtered back-projections*

An analytical reconstruction: each projection is filtered and then back-projected through the volume. [Lagerwerf et al. 2020](../sources/n/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.md) [Bussy 2024](../sources/c/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Flat-field correction

*Also: flat field; flat fields; flat-field; gain correction; gain-offset correction; two-point flat field; blank scan; white field; Hellfeld- und Dunkelbildkorrektur; correction de champ plat*

Division of each projection by an image taken without the object (the flat field or blank scan), after subtracting the dark field, so that differences between pixels cancel.
The two-point form assumes a straight-line response per pixel; extensions fit a full response curve. [Croton et al. 2018](../sources/p/pixelwise-response-correction-ring-artifact_croton_2018.md) [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md)

Main article: [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md)

### Focal spot

*Also: focal-spot; focal spot size*

The small area on the X-ray tube target where the X-rays are produced. (general definition)
Its size blurs the projections, and thermal drift moves it during a scan. [Karimi et al. 2022](../sources/f/flat-panel-crosstalk-spatial-resolution_karimi_2022.md) [de Oliveira et al. 2014](../sources/t/thermal-drift-geometric-errors-ct_deoliveira_2014.md)

Main article: [Projection correction (stage B)](../stages/B-projection-correction.md)

### Forward projection

*Also: forward projector; projector; projectors; reprojection; forward-projects; forward-projected*

Computing the projections that a given volume would produce in a given geometry; iterative reconstruction compares them with the measured ones. (general definition)
Model-based methods depend on the projector's form and on whether it is matched to the back-projector. [Topcicek et al. 2026](../sources/m/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.md) [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)
