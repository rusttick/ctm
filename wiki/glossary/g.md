[Home](../README.md) › [Glossary](README.md) › G

# Glossary: G

### Gaussian filter

*Also: Gaussian smoothing; Gaussian filtering*

A smoothing filter that replaces each value by a weighted mean of its neighbours, with weights that fall off as a Gaussian curve. (general definition)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Gaussian mixture model

*Also: GMM; blurred interface mixture model; BIMM*

A statistical model that describes the grey values of a volume as a sum of Gaussian distributions, one per material.
The blurred interface mixture model adds terms for voxels on blurred interfaces between materials. [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Gaussian process

*Also: GP; Gaussian process regression; kriging*

A probabilistic model of an unknown function, set by a mean and a covariance kernel.
Used to interpolate or reconstruct, it gives an estimate (the posterior mean) and a posterior variance at every point. [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md)

Main article: [Interpolation and sampling (stage H)](../stages/H-interpolation.md)

### Generative adversarial network

*Also: GAN; GANs; adversarial network; EDSRGAN; CycleGAN*

A type of neural network used for super-resolution and artefact reduction. [Amirian et al. 2024](../sources/a/artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024.md)
One source notes that it recovers realistic-looking texture but may add texture that is not in the object. [Wang et al. 2019](../sources/s/super-resolution-micro-ct-deeprock-edsrgan_wang_2019.md) The research holds no description of its structure.

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Geometry calibration

*Also: geometric calibration; geometrical calibration*

Determining the positions and orientations of the source, rotation axis and detector of a CT system, from images of reference objects or by direct measurement. [Ferrucci et al. 2015](../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Global threshold

*Also: global thresholding; threshold*

One grey value used for the whole volume to separate material from background; surface points lie where the grey value crosses it.
ISO50 and Otsu are global thresholds. [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Gradient maximum along the normal

*Also: gradient-maximum method; gradient-normal-profile maximum*

A way of placing a surface point: starting from an initial surface, the point moves along the surface normal to where the grey-value gradient is largest.
[Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md) [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Graph cut

*Also: graph cuts; min-cut/max-flow; min-cut max-flow; minimum cut; graph-cut*

A segmentation that writes the task as an energy, a cost per voxel and label plus a cost between neighbours with different labels, and finds the best labelling as a minimum cut of a graph.
Multi-label versions exist; solvers differ in speed and memory. [Jensen et al. 2022](../sources/m/min-cut-max-flow-algorithms-review-vision_jensen_2022.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Gravity-centre algorithm

*Also: gravity centre*

One of three ways of extracting surface points in a published classification, beside marching cubes and the gradient maximum along the normal.
The research did not read a description of how it works. [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md)

### Grey value

*Also: gray value; grey level*

The number stored in one voxel of a reconstructed CT volume; it rises with the X-ray attenuation of the material there (general definition).
