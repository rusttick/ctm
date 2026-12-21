[Home](../README.md) › [Glossary](README.md) › W

# Glossary: W

### Wall thickness

*Also: thickness; thickness analysis; ray method; ray-based thickness; Wanddickenmessung; 肉厚*

The distance across the material at a point of a part. (general definition)
On meshes it is defined by a ray cast inward along the normal or by the largest inscribed sphere; the two fail in different places. [Baltadouros & Duflou 2026](../sources/p/process-aware-thickness-analysis-cad_baltadouros_2026.md)

Main article: [Wall thickness and warpage](../stages/wall-thickness-and-warpage.md)

### Warpage

*Also: warp; warping; 反り; коробление*

Unwanted bending or twisting of a part away from its nominal shape, for example after moulding. (general definition)
One study reduces it to single-number metrics of the deviation from CAD. [Martin et al. 2021](../sources/w/warpage-metrics-composite-components_martin_2021.md)

Main article: [Wall thickness and warpage](../stages/wall-thickness-and-warpage.md)

### Watershed

A region-based segmentation method; applied to the gradient-magnitude image of a CT volume, it gives a binary volume of the part.
[Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md) [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Watertight

*Also: watertight mesh; closed mesh*

A mesh with no holes or gaps, so that it encloses a volume. (general definition)
Screened Poisson reconstruction and one repair method produce such meshes. [Kazhdan & Hoppe 2013](../sources/s/screened-poisson-surface-reconstruction_kazhdan_2013.md) [Huang et al. 2020](../sources/m/manifoldplus-watertight-manifold-triangle-soups_huang_2020.md)

Main article: [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md)

### Wavelet-FFT stripe removal

*Also: wavelet-FFT; Waveletfft*

A stripe and ring removal method often used as a comparison in ring-artefact papers. [Wedekind et al. 2023](../sources/r/ring-artifact-correction-feature-sensitive_wedekind_2022.md) [Selim et al. 2022](../sources/s/sparsity-ring-artifact-elimination-ct_selim_2022.md)
The research holds no description of it; the original paper (Münch 2009) was not read.

Main article: [Flat fields and ring correction](../stages/flat-field-and-ring-correction.md)

### Weakest-link model

*Also: weakest link; weakest-link; weakest-link probability of failure*

A model in which a part fails when its weakest element fails, so the probability of failure grows with the stressed volume. (general definition)
One fatigue model applies it element by element to finite-element specimens holding pores from CT. [Palchoudhary et al. 2024](../sources/m/multiscale-probabilistic-hcf-process-pores_palchoudhary_2024.md)

Main article: [Defect criticality and acceptance](../stages/defect-criticality-and-acceptance.md)

### WENO interpolation

*Also: WENO; weighted essentially non-oscillatory interpolation*

A higher-order interpolation scheme; it is one of the interpolants compared with linear interpolation to estimate the error of an iso-surface.
[Ouermi et al. 2024](../sources/i/isosurface-uncertainty-interpolation-methods_ouermi_2024.md)

Main article: [Interpolation and sampling (stage H)](../stages/H-interpolation.md)

### Wetting

*Also: dewetting; non-wetting; poor wetting*

The spreading of molten solder over a surface to form a bond. (general definition)
Dewetting and poor or no wetting are rejection criteria in a space soldering standard, the latter also on X-ray. [ECSS-Q-ST-70-61C](../sources/e/ecss-q-st-70-61c-high-reliability-assembly_ecss_2022.md)

Main article: [Electronics assembly defects](../topics/defects-by-material-and-process/electronics-assembly-defects.md)

### Winding number

*Also: winding numbers; generalised winding number; generalized winding number; fast winding number; fast winding numbers*

For a point and a closed surface, how many times the surface wraps around the point: about 1 inside and 0 outside. (general definition)
A generalised form gives a robust inside-or-outside answer for meshes with holes or self-intersections and for point clouds. [Barill et al. 2018](../sources/f/fast-winding-numbers-soups-clouds_barill_2018.md)

Main article: [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md)

### Witness specimen

*Also: witness specimens*

A test specimen built or processed together with a part, so that tests on it stand for the part's material. (general definition)
Space AM production reports include witness-specimen test results. [ECSS-Q-ST-70-80C](../sources/e/ecss-q-st-70-80c-metallic-pbf-space_ecss_2021.md)

Main article: [Additive manufacturing data and build records](../topics/report-formats/additive-manufacturing-data-records.md)

### Workflow

*Also: workflows; computational workflow; computational workflows; workflow run; workflow management system*

A defined sequence of computational steps, each a tool with inputs, parameters and outputs, run by a workflow management system. (general definition)

Main article: [Workflow provenance and research objects](../topics/reproducibility-and-archival/workflow-provenance-and-research-objects.md)

### Workflow provenance

*Also: retrospective provenance; prospective provenance; provenance levels; CWLProv*

The record of a workflow: prospectively its plan, with formal parameters; retrospectively what actually ran, with values, times, software and data. [Leo et al. 2024](../sources/w/workflow-run-provenance-ro-crate_leo_2024.md)
One review grades it in levels 0 to 3. [Khan et al. 2019](../sources/w/workflow-provenance-cwlprov_khan_2019.md)

Main article: [Workflow provenance and research objects](../topics/reproducibility-and-archival/workflow-provenance-and-research-objects.md)

### Workpiece-near reference standard

*Also: workpiece-near standard; workpiece-like reference object; workpiece-like reference objects; werkstücknaher Prüfkörper*

A reference standard shaped like a real part, so that its errors resemble those of the measuring task. PTB and BAM split a cast cylinder head into segments for this. [Bartscher et al. 2011](../sources/c/cast-freeform-reference-standard_bartscher_2011.md)

Main article: [Workpiece-like reference objects and master samples](../topics/reference-objects/workpiece-like-reference-objects.md)

### World coordinate system

*Also: WCS; world coordinates; CRPIX; CRVAL; CDELT*

A set of header keywords that maps pixel indices to physical coordinates through a reference pixel, its value and a scale or matrix. [FITS 4.0](../sources/f/fits-standard-4-0_iau_2018.md)

Main article: [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md)
