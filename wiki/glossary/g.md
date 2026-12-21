[Home](../README.md) › [Glossary](README.md) › G

# Glossary: G

### Gauss-Newton method

*Also: Gauss-Newton; Gauss–Newton*

An iterative method for nonlinear least squares that solves a linearised problem at each step. (general definition)
An NPL report uses it, with stable parametrisations, to fit circles, spheres, cylinders and cones. [Forbes 1991](../sources/l/least-squares-best-fit-geometric-elements_forbes_1989.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Gaussian filter

*Also: Gaussian smoothing; Gaussian filtering; Gaussian profile filter; ISO 16610-21*

A filter whose weights fall off as a Gaussian curve; the term is used in two senses.
- Volume smoothing: each value is replaced by a weighted mean of its neighbours. (general definition) Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)
- Surface-texture filter of ISO 16610-21 (successor of ISO 11562): it separates roughness from waviness and form in a measured profile. [Pang et al. 2025](../sources/s/ssa-roughness-profile-separation_pang_2025.md) Main article: [ISO 16610 profile and surface filters](../stages/iso-16610-filters.md)

### Gaussian mixture model

*Also: GMM; blurred interface mixture model; BIMM*

A statistical model that describes the grey values of a volume as a sum of Gaussian distributions, one per material.
The blurred interface mixture model adds terms for voxels on blurred interfaces between materials. [Brenne et al. 2021](../sources/b/blurred-interface-mixture-model-tomography_brenne_2021.md)
In point-set registration, coherent point drift places a Gaussian on each point of one set and fits the mixture to the other set. [Myronenko & Song 2010](../sources/c/coherent-point-drift-registration_myronenko_2010.md)

Main article: [Segmentation (stage J)](../stages/J-segmentation.md)

### Gaussian process

*Also: GP; Gaussian process regression; kriging*

A probabilistic model of an unknown function, set by a mean and a covariance kernel.
Used to interpolate or reconstruct, it gives an estimate (the posterior mean) and a posterior variance at every point. [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md)

Main article: [Interpolation and sampling (stage H)](../stages/H-interpolation.md)

### Generalized ICP

*Also: GICP; generalised ICP; plane-to-plane ICP; plane-to-plane*

A probabilistic form of iterative closest point in which every point carries a covariance that models the locally flat surface around it, taken from its neighbours.
Residuals are weighted by these covariances; point-to-point and point-to-plane ICP become special cases. [Segal et al. 2009](../sources/g/generalized-icp_segal_2009.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Generative adversarial network

*Also: GAN; GANs; adversarial network; EDSRGAN; CycleGAN*

A type of neural network used for super-resolution and artefact reduction. [Amirian et al. 2024](../sources/a/artifact-reduction-3d-4d-cbct-deep-learning-review_amirian_2024.md)
One source notes that it recovers realistic-looking texture but may add texture that is not in the object. [Wang et al. 2019](../sources/s/super-resolution-micro-ct-deeprock-edsrgan_wang_2019.md) The research holds no description of its structure.

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Geometric dimensioning and tolerancing

*Also: GD&T; geometrical tolerancing*

The system of symbols and rules on drawings or models that limits the size, form, orientation and location of features, usually relative to datums. (general definition)

Main article: [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md)

### Geometric magnification

*Also: magnification; geometrical magnification; magnification ratio*

The ratio of source-to-detector distance to source-to-object distance. (general definition)
The voxel size is the detector pixel size divided by it. [Ferrucci & Ametova 2021](../sources/t/traceability-dimensional-xct-review_ferrucci_2021.md)

Main article: [Scale correction (stage G)](../stages/G-scale-correction.md)

### Geometry calibration

*Also: geometric calibration; geometrical calibration*

Determining the positions and orientations of the source, rotation axis and detector of a CT system, from images of reference objects or by direct measurement. [Ferrucci et al. 2015](../sources/g/geometrical-calibration-xct-review_ferrucci_2015.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Global registration

*Also: global alignment; global method; global methods*

Registration that does not need a starting alignment near the answer: it searches the whole space of poses, or starts from feature correspondences. [Yang et al. 2016](../sources/g/go-icp-global-optimal-registration_yang_2016.md) [Zhou et al. 2016](../sources/f/fast-global-registration_zhou_2016.md)

Main article: [Registration (stage L)](../stages/L-registration.md)

### Global risk

*Also: global consumer's risk; global producer's risk*

The probability of a wrong decision averaged over a population of items, using the spread of the production process; it contrasts with the specific risk for one measured item. [JCGM 106](../sources/u/uncertainty-conformity-assessment_jcgm_2012.md)

Main article: [Conformity decisions across many characteristics](../stages/conformity-decisions-many-characteristics.md)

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

### Guard band

*Also: guard bands; guarded acceptance; guarded rejection*

A margin by which the acceptance limit is moved away from the tolerance limit to lower the risk of a wrong decision; it is often set equal to the expanded uncertainty. [ILAC-G8](../sources/d/decision-rules-statements-conformity_ilac_2019.md)

Main article: [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)

### Guide to the expression of uncertainty in measurement

*Also: GUM; JCGM 100; GUM uncertainty framework*

The base document of uncertainty evaluation: it defines the measurement model, Type A and Type B evaluation, the law of propagation of uncertainty and the expanded uncertainty. [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md)

Main article: [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
