[Home](../README.md) › [Glossary](README.md) › T

# Glossary: T

### Tactile measurement

*Also: tactile; tactile probing; tactile data; tactile probe*

Measuring points by touching the part with a probe, as on a coordinate measuring machine. (general definition)

Main article: [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)

### Target registration error

*Also: TRE*

The error, after registration, at a point of interest that was not used for the fit.
One framework predicts it as an error ellipse for any target location from the fiducial noise. [Potier et al. 2021](../sources/r/registration-error-estimation-framework-correlative_potier_2021.md)

Main article: [Uncertainty of a registration](../stages/registration-uncertainty.md)

### Task-specific uncertainty

*Also: task-specific measurement uncertainty*

The uncertainty of one particular measurement (one feature of one part, measured by one procedure), as opposed to a general accuracy figure for the instrument. (general definition)
For CT the guideline VDI/VDE 2630-2.1 determines it with calibrated workpieces. [VDI/VDE 2630-2.1](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md)

Main article: [Uncertainty (stage Q)](../stages/Q-uncertainty.md)

### Tessellated geometry

*Also: tessellated model; tessellated nominal; tessellated nominals; tessellation; tessellated*

A surface made of many small flat facets, usually triangles, as in STL files. (general definition)
One recommended practice keeps a link from each facet to its exact CAD face so measurement stays exact. [CAx Implementor Forum 2019](../sources/r/rp-tessellated-3d-geometry_caxif_2024.md)

Main article: [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md)

### Test-process suitability

*Also: test process suitability; Prüfprozesseignung; suitability ratio*

Whether a measurement process is good enough for a given tolerance, judged by comparing its uncertainty with the tolerance.
The CT guideline VDI/VDE 2630-2.1 states it as a ratio compared with a limit. [VDI/VDE 2630-2.1](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md)

Main article: [Conformity decisions across many characteristics](../stages/conformity-decisions-many-characteristics.md)

### Thermal drift

*Also: drift*

Slow movement of the focal spot and the manipulator during a scan as the system heats up, which shifts later projections against earlier ones. [de Oliveira et al. 2014](../sources/t/thermal-drift-geometric-errors-ct_deoliveira_2014.md)

Main article: [Projection correction (stage B)](../stages/B-projection-correction.md)

### Tolerance zone

*Also: tolerance zones*

The region of space, such as two parallel planes or a cylinder, within which a toleranced feature must lie. (general definition)
One paper notes that ISO GPS often leaves open how to turn a zone into a single measured value. [Frizza & Balsamo 2024](../sources/m/measurand-iso-gps-verification_frizza_2024.md)

Main article: [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md)

### Topological ambiguity

*Also: ambiguous case; ambiguous cases; face ambiguity; interior ambiguity; asymptotic decider*

A sign pattern at the corners of a cell, or of one face, that allows more than one way of connecting the surface; resolving it wrongly leaves cracks or wrong connections. [Lewiner et al. 2003](../sources/m/marching-cubes-cases-topological-guarantees_lewiner_2003.md)
With uncertain corner values, several cases can occur in a cell, each with a probability. [Athawale et al. 2021](../sources/u/uncertainty-visualization-mc-topology-cases_athawale_2021.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Total nuclear variation

*Also: TNV; nonlocal total nuclear generalized variation*

A regulariser for multi-channel images that couples the channels through a low-rank constraint, so that they share structure; one source extends it with nonlocal and second-order terms for multi-energy CT. [Cheng et al. 2019](../sources/m/multi-energy-ct-nonlocal-total-nuclear-generalized-variation_cheng_2019.md)

Main article: [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)

### Total risk

*Also: total consumer's risk; total producer's risk; particular risk*

The probability of a wrong decision about an item as a whole, over all its controlled characteristics, as against the particular risk for one characteristic. [Kuselman et al. 2021](../sources/f/false-decision-risks-multicomponent-iupac-citac_kuselman_2020.md)

Main article: [Conformity decisions across many characteristics](../stages/conformity-decisions-many-characteristics.md)

### Total variation

*Also: TV; TV regularisation; total-variation*

The sum of the gradient magnitudes over an image. As a regularisation term it favours piecewise constant volumes with sharp edges.
[Sidky & Pan 2008](../sources/a/asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008.md) [Aggrawal et al. 2017](../sources/c/convex-reconstruction-uncertain-flat-fields_aggrawal_2017.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Transition band

*Also: transition pixels; transition voxels*

The blurred band between two phases, whose grey values can look like a third phase. One workflow removes these pixels first and assigns them at the end. [West et al. 2017](../sources/u/unsupervised-multiphase-segmentation-workflow_west_2017.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Triangle mesh

*Also: mesh; meshes; polygon mesh; triangle meshes*

A surface made of triangles that share edges and corners. (general definition)
STL files store one, with a normal per triangle. [Library of Congress 2025e](../sources/s/stl-format-description_loc_2025.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Triangle soup

*Also: triangle soups*

A set of triangles with no guaranteed connections, orientation or closure; one repair method turns any such set into a watertight manifold mesh. [Huang et al. 2020](../sources/m/manifoldplus-watertight-manifold-triangle-soups_huang_2020.md)

Main article: [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md)

### Trilinear interpolation

*Also: trilinear*

Estimating a value inside a cube from its eight corner values, linearly along each of the three axes. (general definition)
The topology guarantee of MC33 holds under this model of the cell. [Lewiner et al. 2003](../sources/m/marching-cubes-cases-topological-guarantees_lewiner_2003.md)

Main article: [Interpolation and sampling (stage H)](../stages/H-interpolation.md)

### Truncated least squares

*Also: truncated-least-squares*

A least-squares cost in which each residual counts only up to a set bound, so that larger residuals stop pulling the result. (general definition)
TEASER uses it to estimate scale, rotation and translation from correspondences that are mostly wrong. [Yang et al. 2021](../sources/t/teaser-certifiable-point-cloud-registration_yang_2020.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Tuy condition

*Also: Tuy's sufficiency condition; Tuy sufficiency condition; Tuy*

A condition on the source path for cone-beam data to be complete; a circular orbit does not meet it, so FDK volumes lose grey value along the rotation axis as the cone angle grows. [Magkos et al. 2021](../sources/c/cone-beam-artefacts-directt_magkos_2021.md)

Main article: [Volume artefact correction (stage E)](../stages/E-volume-artefact-correction.md)

### Two-point size

*Also: two-point sizes; LP; local size; statistical size*

A size measured between two opposite points; ISO 14405-1 also defines least-squares, inscribed, circumscribed and statistical sizes. [ISO 14405-1:2025](../sources/i/iso-14405-1-linear-sizes_iso_2025.md)

Main article: [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md)

### Type A evaluation

*Also: Type A; type A evaluation of uncertainty*

Evaluating a standard uncertainty by statistical analysis of repeated observations. [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md)

Main article: [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)

### Type B evaluation

*Also: Type B; type B evaluation of uncertainty*

Evaluating a standard uncertainty by means other than statistics of repeated observations, such as certificates, specifications or earlier data. [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md)

Main article: [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
