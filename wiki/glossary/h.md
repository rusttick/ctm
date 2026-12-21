[Home](../README.md) › [Glossary](README.md) › H

# Glossary: H

### Hausdorff distance

*Also: symmetric Hausdorff distance; Hausdorff*

The largest distance from a point on one surface to the nearest point on the other, taken both ways. (general definition)
It is used to compare iso-surface methods with analytic shapes; quadric decimation does not bound it. [Patera & Skala 2004](../sources/c/comparison-isosurface-extraction-methods_patera_2005.md) [Garland & Heckbert 1997](../sources/s/surface-simplification-quadric-error-metrics_garland_1997.md)

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Hermite data

The points where a surface crosses the edges of a grid, each with the surface normal there; dual contouring builds its mesh from them. [Ju et al. 2002](../sources/d/dual-contouring-hermite-data_ju_2002.md)
A sampled CT volume gives grey values, so these data must come from a sub-voxel surface model.

Main article: [Surface representation (stage K)](../stages/K-surface-representation.md)

### Hierarchical segmentation

*Also: ultrametric watershed; ultrametric watersheds; watershed cut; watershed cuts; segmentation hierarchy*

A nested series of segmentations from fine to coarse, made by merging small regions step by step.
One paper proves that every such hierarchy corresponds to an ultrametric watershed, so a watershed can compute it; picking a level needs an outside criterion. [Najman 2011](../sources/u/ultrametric-watersheds-hierarchical-segmentations_najman_2011.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Hole artefact

*Also: hole artefacts; 圆孔伪影*

A beam-hardening artefact in which dark bands between holes in a dense part cross and form regular spots that can be mistaken for real features. [Chen et al. 2016](../sources/b/beam-hardening-new-manifestation-correction_chen_2016.md)

Main article: [Beam-hardening correction and material data](../stages/beam-hardening-reprojection-and-material-data.md)

### Hough transform

*Also: Hough; sequential Hough transform*

A detection method in which each data point votes for all shapes it could belong to; shapes with many votes are found. (general definition)
One paper finds cylinders in point clouds in two low-dimensional steps: axis direction, then centre and radius. [Rabbani & van den Heuvel 2005](../sources/h/hough-transform-cylinders-point-clouds_rabbani_2005.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)
