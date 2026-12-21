[Home](../README.md) › [Glossary](README.md) › N

# Glossary: N

### NN-FDK

*Also: neural-network FDK*

A reconstruction that keeps the FDK structure but replaces its fixed filter by a small neural network fed with several filtered back-projections per voxel.
It is trained on pairs of low- and high-quality reconstructions of similar objects. [Lagerwerf et al. 2020](../sources/n/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Noise power spectrum

*Also: NPS; noise power; noise power spectra*

How the noise in an image is spread over spatial frequencies.
One micro-CT study measured it in one, two and three dimensions from the difference of two identical scans. [Ghani et al. 2017](../sources/n/noise-power-micro-ct-system_ghani_2017.md)

Main article: [Measuring resolution and noise](../stages/resolution-and-noise-measurement.md)

### Noise2Inverse

A self-supervised denoising method for tomography: the projections are split into subsets, each is reconstructed, and a network learns to predict one sub-reconstruction from the others. [Hendriksen et al. 2020](../sources/n/noise2inverse-denoising-tomography_hendriksen_2020.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Non-local means

*Also: NLM; non-local-means; NLM filter; non-local means filter*

A patch-based denoising filter that compares small blocks of voxels within a search window and uses a noise estimate and a smoothing parameter. [Smith et al. 2023](../sources/c/closed-cell-porosity-ceramic-composites-microct-nlm_smith_2023.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Normal vector

*Also: normal; normals; surface normal; oriented normals; normal estimation*

The direction perpendicular to a surface at a point. (general definition)
Poisson reconstruction needs normals with a consistent orientation; one source estimates them by weighted fitting. [Kazhdan & Hoppe 2013](../sources/s/screened-poisson-surface-reconstruction_kazhdan_2013.md) [Ben-Shabat & Gould 2020](../sources/d/deepfit-surface-fitting-weighted-least-squares_ben-shabat_2020.md)

Main article: [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md)

### Normalised root-mean-square error

*Also: NRMSE; RMSE; root-mean-square error*

The square root of the mean squared difference between a result and a reference, divided by a normalising value; lower means closer. (general definition)
