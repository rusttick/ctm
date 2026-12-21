[Home](../README.md) › [Stages](README.md) › D — Reconstruction

# Reconstruction (stage D)

Reconstruction computes the 3D volume of [grey values](../glossary/g.md#grey-value) from the set of X-ray images taken around the part.
The algorithm and its settings decide how sharp, noisy and geometrically true the volume is, and some algorithms also model the physics or report how uncertain each value is.

Previous: [stage C (geometry calibration)](C-geometry-calibration.md) · Next: [stage E (volume artefact correction)](E-volume-artefact-correction.md) · Works on: [D0 (raw projections)](../data-levels/D0-raw-projections.md), [D1 (corrected projections)](../data-levels/D1-corrected-projections.md)

## In brief

- Analytical methods ([filtered back-projection](../glossary/f.md#filtered-back-projection), [FDK](../glossary/f.md#fdk-algorithm)) are fast; FDK itself leaves position-dependent geometric deviations in [cone beam](../glossary/c.md#cone-beam) scans.
- [Iterative reconstruction](../glossary/i.md#iterative-reconstruction) (algebraic, [total variation](../glossary/t.md#total-variation), statistical) repeatedly compares the volume's simulated projections with the measured ones; sources apply it to few views and limited angles.
- Statistical models can include photon noise, the [X-ray spectrum](../glossary/x.md#x-ray-spectrum), [scatter](../glossary/s.md#scatter) and uncertain flat fields; these need [D0 (raw projections)](../data-levels/D0-raw-projections.md) data.
- Learned methods speed up or regularise reconstruction; their training targets are reconstructions, not traceable geometry.
- A [CAD model](../glossary/c.md#cad-model) can guide reconstruction from very few views.
- Some reconstructions also return a spread per [voxel](../glossary/v.md#voxel); no source exports it with the volume.
- No tomography-specific source on bitwise-reproducible reconstruction was found.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): FDK and FBP; algebraic methods; TV-constrained; statistical and polyenergetic; blind spectrum estimation; learned; CAD prior; reconstructions with per-voxel variance.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): all of these except statistical models that need raw counts. NN-FDK, algebraic, TV and CAD-prior methods remain.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md), [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): not applicable; the system reconstructed before export.

## Method families

### Analytical: FBP and FDK

- [Filtered back-projection](../glossary/f.md#filtered-back-projection) filters each [projection](../glossary/p.md#projection) and [back-projects](../glossary/b.md#back-projection) it through the volume; FDK is its approximate form for circular cone-beam scans,
  whose data are incomplete away from the central plane [Xue et al. 2014](../sources/f/fdk-geometric-deviation-cone-beam-measurement_xue_2014.md) [Lagerwerf et al. 2020](../sources/n/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.md).
- FDK alone causes a geometric deviation, isolated in noise-free simulations of spheres, a cube or cylinder, and a [hole plate](../glossary/h.md#hole-plate)
  [Xue et al. 2014](../sources/f/fdk-geometric-deviation-cone-beam-measurement_xue_2014.md).
  - The deviation depends on position in the volume and on how the object is slanted; the authors state it cannot be ignored for large dimensions.
  - Only simple shapes were simulated; a correction from the deviation map is sketched.
- FDK needs a number of projections set by the sampling theorem (as summarised in [Yue et al. 2025](../sources/o/os-sart-limited-projections-xct-geometric-measurement_yue_2025.md)).
- Per-view detector motion enters FDK only through interpolating or rebinning the projections, at a cost in [resolution](../glossary/r.md#resolution) [Topcicek et al. 2026](../sources/m/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.md).

### Algebraic methods with few projections

- [Algebraic reconstruction](../glossary/a.md#algebraic-reconstruction) (ART, SART, SIRT, OS-SART) is a family of iterative methods; the research describes them by their settings, not their equations.
- [Ordered subsets](../glossary/o.md#ordered-subsets) update the volume from one group of views at a time; how the groups are chosen is a setting [Yue et al. 2025](../sources/o/os-sart-limited-projections-xct-geometric-measurement_yue_2025.md).
- One study varied three OS-SART settings at full, 1/4 and 1/16 of the projections, against [CMM](../glossary/c.md#coordinate-measuring-machine) values on a multi-cylinder part [Yue et al. 2025](../sources/o/os-sart-limited-projections-xct-geometric-measurement_yue_2025.md).
  - Measured: one size, [cylindricity](../glossary/c.md#cylindricity) and [flatness](../glossary/f.md#flatness); 300 kV microfocus system. One subset strategy held at 1/16, another failed there.
  - An FDK start volume helped diameters at 1/4 but worsened results at 1/16; at very few views, at least 10 iterations from a zero start did better (authors).
  - Limits: one part, few feature types; when to stop iterating at few views is left open.
- The [CGLS](../glossary/c.md#conjugate-gradient-least-squares) method is shown in the CIL framework, with a discussion of when to stop iterating [Jørgensen et al. 2021b](../sources/c/core-imaging-library-python-framework-tomography_jorgensen_2021.md).
- The research mentions a further metrology paper comparing CGLS and TV with FDK for fast scans (Rossides 2022), but holds no entry for it.

### Total-variation constrained reconstruction

- [ASD-POCS](../glossary/a.md#asd-pocs) minimises the total variation of the volume while keeping the simulated projections within a tolerance of the measured ones [Sidky & Pan 2008](../sources/a/asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008.md).
  - It assumes the gradient image is sparse, as in piecewise constant parts; when that fails, quality falls back to that of plain projection methods.
  - It is claimed to work with [limited angles](../glossary/l.md#limited-angle-tomography) or [few views](../glossary/s.md#sparse-view-ct) and to reduce [cone-angle artefacts](../glossary/c.md#cone-beam-artefact).
  - [Phantoms](../glossary/p.md#phantom) were medical and simulated; parameters must be set, and early stopping is to be studied.

### Statistical and model-based reconstruction

- [Model-based iterative reconstruction](../glossary/m.md#model-based-iterative-reconstruction) puts a model of the measurement and its noise into the cost, usually with a [regularisation](../glossary/r.md#regularisation) term.
- [Penalised likelihood](../glossary/p.md#penalised-likelihood) with a polyenergetic model: each voxel holds a density times a known attenuation curve of a few materials [Elbakri & Fessler 2002](../sources/p/polyenergetic-statistical-reconstruction_elbakri_2002.md).
  - Counts are Poisson with a [blank scan](../glossary/f.md#flat-field-correction) and a known background; it needs a known spectrum and a [material class](../glossary/m.md#material-class) per voxel.
  - Beam-hardening artefacts were lower than with FBP in simulation (attributed). The physics is not specific to medical data.
- Blind single-material reconstruction estimates the density and a [mass-attenuation spectrum](../glossary/m.md#mass-attenuation-spectrum) together, without a known spectrum [Gu & Dogandžić 2015](../sources/p/polychromatic-reconstruction-mass-attenuation-spectrum_gu_2015.md).
  - [Fan beam](../glossary/f.md#fan-beam), one homogeneous material; simulated and real data. The authors' code is on GitHub; its licence was not checked.
- A [Poisson-Gaussian noise model](../glossary/p.md#poisson-gaussian-noise-model) on raw counts, including zero and negative readings [Ding et al. 2018b](../sources/p/poisson-gaussian-statistical-ct-reconstruction_ding_2018.md).
  - Lower noise and bias than FBP and two other statistical methods at ultra-low dose (authors); relevant to [photon-starved](../glossary/p.md#photon-starvation) paths through dense metal.
- Further models put into the cost: flat-field [uncertainty](../glossary/u.md#uncertainty) [Aggrawal et al. 2017](../sources/c/convex-reconstruction-uncertain-flat-fields_aggrawal_2017.md); scatter, updated inside a [polyenergetic reconstruction](../glossary/p.md#polyenergetic-reconstruction) [Mason et al. 2018](../sources/p/polyenergetic-scatter-model-fusion-cbct_mason_2018.md);
  per-view detector displacements [Topcicek et al. 2026](../sources/m/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.md). They are described on [Projection correction (stage B)](B-projection-correction.md) and [Geometry calibration (stage C)](C-geometry-calibration.md).

### Learned reconstruction

- [NN-FDK](../glossary/n.md#nn-fdk) keeps the FDK structure but replaces its fixed filter by a small network fed with several filtered back-projections per voxel [Lagerwerf et al. 2020](../sources/n/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.md).
  - Training needs high-quality reconstructions of similar objects; the network is tied to its training geometry and noise.
  - Faster than all compared methods other than FDK; training much cheaper than deep networks with a slight accuracy loss (authors).
  - Code and data are public and built on ASTRA; the licence was not checked.
- A [plug-and-play prior](../glossary/p.md#plug-and-play-prior): an artefact-reduction [convolutional neural network](../glossary/c.md#convolutional-neural-network) acts as the prior inside a few data-consistency iterations
  [Pramanik et al. 2025](../sources/l/learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025.md).
  - The regularisation weight is picked per scan from an image-quality score.
  - Tests: printed stainless-steel parts, a detector with 127 µm pitch, 138 views for the sparse input.
  - Training targets are dense-view model-based reconstructions, expensive to produce and not traceable geometry.

### CAD-guided sparse-view reconstruction

- A thesis uses the CAD model as an approximate prior for [sparse-view CT](../glossary/s.md#sparse-view-ct) [Bussy 2024](../sources/c/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.md).
  - Steps: view selection; registering the CAD to the projections; reconstruction inside a CAD mask or on a tetrahedral mesh; dictionary [denoising](../glossary/d.md#denoising).
  - View selection gained up to several dB of [peak signal-to-noise ratio](../glossary/p.md#peak-signal-to-noise-ratio); [registration](../glossary/r.md#registration) reached a few pixels; the mask added several dB (authors).
  - The CAD is only approximate, and its deviations are what metrology wants to measure, so the prior must be used selectively.

### Frameworks and geometry conventions

- CIL wraps ASTRA and TIGRE in a modular layer of operators, functions and algorithms; its demonstrations used [synchrotron](../glossary/s.md#synchrotron), neutron, [laminography](../glossary/l.md#laminography) and PET data
  [Jørgensen et al. 2021b](../sources/c/core-imaging-library-python-framework-tomography_jorgensen_2021.md).
- The ASTRA, TIGRE and RTK papers define how a data set's geometry is described; see [Geometry calibration (stage C)](C-geometry-calibration.md)
  [van Aarle et al. 2016](../sources/a/astra-toolbox-fast-flexible_vanaarle_2016.md) [Biguri et al. 2025](../sources/t/tigre-v3-iterative-toolbox_biguri_2025.md) [RTK Consortium 2026](../sources/r/rtk-3d-circular-geometry_rtk_2026.md).

## Open-source tools

- [ASTRA Toolbox](../software/astra-toolbox.md) (GPL-3.0): FBP, FDK, SIRT, SART, CGLS, EM and many projectors, including vector geometries.
- [TIGRE](../software/tigre.md) (BSD-3-Clause; the README asks for citation): FDK, SART, OS-SART, SIRT, the ASD-POCS family, Krylov methods.
- [RTK](../software/rtk.md) (Apache-2.0): FDK, SART, OSEM, conjugate gradient, TV, 4D and spectral reconstruction.
- [CIL](../software/cil.md) (Apache-2.0; its ASTRA plugin is GPL-3.0): variational framework, CGLS, SIRT, primal-dual methods.
- [tomopy](../software/tomopy.md) (BSD-style Argonne licence with a marking clause): gridrec, FBP, ART, SIRT, ML-type methods; mainly parallel beam.
- [tomosipo](../software/tomosipo.md) (GPL-3.0-only): projection operators and geometry layer.
- [LEAP](../software/leap.md) (MIT): matched projectors, FBP including helical, OS-SART, ASD-POCS and weighted least squares.
- [mbircone](../software/mbircone.md) and [svmbir](../software/svmbir.md) (BSD-3-Clause): model-based iterative reconstruction; [DIRECTT reconstruction GUI](../software/directt-reconstruction-gui.md) (GPL-2.0).
- No open code was found for the variance-producing reconstructions; the NN-FDK and blind-spectrum author code was not surveyed.

## Uncertainty

- Four sources return a spread per [voxel](../glossary/v.md#voxel): Monte Carlo over geometry parameters, [variational Bayes](../glossary/v.md#variational-bayes), Gaussian-process regression and Markov chain sampling; details on [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md)
  [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md) [Khoeiniha et al. 2025](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md).
- Conjugate-gradient solvers can give bit-identical results across CPU and GPU, at a cost [Mukunoki et al. 2021](../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md); no tomography source applies this.
- Results depend on the GPU and library version in several tools; one README warns that a different ASTRA version changes pixel intensities.
- Where the chain breaks: no [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) or [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md) export in any source carries per-voxel variance.

## Gaps and open questions

- No tomography-specific source on bitwise-reproducible reconstruction (two searches).
- Helical and laminography reconstruction were not sourced in the research.
- Among the method sources, only three judge reconstruction choices by dimensional error: the FDK deviation study, the OS-SART study and the Rossides 2022 paper, which has no entry.
- Many method papers have a medical origin; each source states what transfers.
- Training targets of the learned methods are reconstructions, not geometry with [traceability](../glossary/t.md#traceability).
- Tool leads not surveyed: Savu, ODL, TomoPhantom, CCPi regularisation toolkit, CASToR, AIR Tools II.

## See also

- [Geometry calibration (stage C)](C-geometry-calibration.md) — the geometry the reconstruction assumes.
- [Projection correction (stage B)](B-projection-correction.md) — corrections applied before or inside reconstruction.
- [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md) — sub-page of this stage.
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md) — artefacts corrected after or around reconstruction.
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md) — the data level this stage produces.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — how uncertainty is carried from stage to stage.
- [Describing projection geometry in files](../topics/ct-data-formats/projection-geometry-conventions.md) — geometry conventions of files and frameworks.
- [Floating-point results across platforms](../topics/reproducibility-and-archival/floating-point-reproducibility.md) — why numbers differ across platforms.

## Sources

- [Aggrawal et al. 2017](../sources/c/convex-reconstruction-uncertain-flat-fields_aggrawal_2017.md) — A convex reconstruction model for X-ray tomographic imaging with uncertain flat-fields
- [ASTRA Toolbox](../software/astra-toolbox.md)
- [Biguri et al. 2025](../sources/t/tigre-v3-iterative-toolbox_biguri_2025.md) — TIGRE v3: Efficient and easy to use iterative computed tomographic reconstruction toolbox for real datasets
- [Bussy 2024](../sources/c/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.md) — Integration of a priori data to optimise industrial X-ray tomographic reconstruction
- [Chapdelaine 2019](../sources/b/bayesian-iterative-reconstruction-3d-xct_chapdelaine_2019.md) — Bayesian iterative reconstruction methods for 3D X-ray computed tomography
- [CIL](../software/cil.md)
- [Dasgupta et al. 2023](../sources/g/gp-tomography-reconstruction-uncertainty_dasgupta_2023.md) — Simultaneous Reconstruction and Uncertainty Quantification for Tomography
- [Ding et al. 2018b](../sources/p/poisson-gaussian-statistical-ct-reconstruction_ding_2018.md) — Statistical image reconstruction using mixed Poisson-Gaussian noise model for X-ray CT. arXiv:1801.09533
- [DIRECTT reconstruction GUI](../software/directt-reconstruction-gui.md)
- [Elbakri & Fessler 2002](../sources/p/polyenergetic-statistical-reconstruction_elbakri_2002.md) — Statistical image reconstruction for polyenergetic X-ray computed tomography
- [Ferrucci et al. 2021](../sources/m/monte-carlo-reconstruction-uncertainty-ct_ferrucci_2021.md) — Monte Carlo reconstruction: a concept for propagating uncertainty in computed tomography
- [Gu & Dogandžić 2015](../sources/p/polychromatic-reconstruction-mass-attenuation-spectrum_gu_2015.md) — Polychromatic X-ray CT image reconstruction and mass-attenuation spectrum estimation
- [Jørgensen et al. 2021b](../sources/c/core-imaging-library-python-framework-tomography_jorgensen_2021.md) — Core Imaging Library - Part I: a versatile Python framework for tomographic imaging
- [Khoeiniha et al. 2025](../sources/b/bayesian-ct-dimensional-uncertainty_khoeiniha_2025.md) — Bayesian Uncertainty Quantification and Regularized Reconstruction for CT-Based Dimensional Metrology
- [Lagerwerf et al. 2020](../sources/n/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.md) — A computationally efficient reconstruction algorithm for circular cone-beam computed tomography using shallow neural networks
- [LEAP](../software/leap.md)
- [Mason et al. 2018](../sources/p/polyenergetic-scatter-model-fusion-cbct_mason_2018.md) — Quantitative cone-beam CT reconstruction with polyenergetic scatter model fusion
- [mbircone](../software/mbircone.md)
- [Mukunoki et al. 2021](../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md) — Conjugate Gradient Solvers with High Accuracy and Bit-wise Reproducibility between CPU and GPU using Ozaki scheme
- [Pramanik et al. 2025](../sources/l/learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025.md) — A fast, scalable, and robust deep learning-based iterative reconstruction framework for accelerated industrial cone-beam X-ray computed tomography
- [RTK](../software/rtk.md)
- [RTK Consortium 2026](../sources/r/rtk-3d-circular-geometry_rtk_2026.md) — 3D projection geometry (ThreeDCircularProjectionGeometry)
- [Sidky & Pan 2008](../sources/a/asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008.md) — Image reconstruction in circular cone-beam computed tomography by constrained, total-variation minimization
- [svmbir](../software/svmbir.md)
- [TIGRE](../software/tigre.md)
- [tomopy](../software/tomopy.md)
- [tomosipo](../software/tomosipo.md)
- [Topcicek et al. 2026](../sources/m/mbir-view-dependent-detector-displacements-cbct_topcicek_2026.md) — Model-based iterative reconstruction with view-dependent detector displacements for cone-beam CT. arXiv:2609.22032 (18 Sep 2026)
- [van Aarle et al. 2016](../sources/a/astra-toolbox-fast-flexible_vanaarle_2016.md) — Fast and flexible X-ray tomography using the ASTRA toolbox
- [Xue et al. 2014](../sources/f/fdk-geometric-deviation-cone-beam-measurement_xue_2014.md) — Analysis of geometric deviation feature induced by the FDK for computed tomography measurements
- [Yue et al. 2025](../sources/o/os-sart-limited-projections-xct-geometric-measurement_yue_2025.md) — Application assessment of OS-SART reconstruction algorithm with limited number of projections in XCT geometric measurement

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row D
- [areas/T08/digest.md](../../areas/T08/digest.md) — topics 4 and 6; data levels needed; coverage and gaps; terminology
- [overviews/T12.md](../../overviews/T12.md) — § 2.1 row D and the "D:" source list; § 3.1 step 5; § 3.2 step 5; § 4.1 row "C, D" and reproducibility bullet; § 5.2; § 5.4; § 5.5; § 6.2; § 6.4
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T08 (D); § 5.1 block T08 (P0-11)
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table; topic "Reconstruction toolboxes (D)"; reproducibility constraints

<!-- referenced-by:start -->
## Referenced by

- [Beam-hardening correction and material data](beam-hardening-reprojection-and-material-data.md)
- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [CT data formats and metadata](../topics/ct-data-formats/README.md)
- [Describing projection geometry in files](../topics/ct-data-formats/projection-geometry-conventions.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Floating-point results across platforms](../topics/reproducibility-and-archival/floating-point-reproducibility.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Geometry calibration (stage C)](C-geometry-calibration.md)
- [Glossary: A](../glossary/a.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: I](../glossary/i.md)
- [Glossary: L](../glossary/l.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: O](../glossary/o.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: T](../glossary/t.md)
- [ISO 16610 profile and surface filters](iso-16610-filters.md)
- [Multi-scan fusion (stage M)](M-multi-scan-fusion.md)
- [Noise and resolution (stage F)](F-noise-and-resolution.md)
- [Overview](../start/overview.md)
- [Processing stages](README.md)
- [Projection correction (stage B)](B-projection-correction.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reconstruction uncertainty and reproducibility](reconstruction-uncertainty-and-reproducibility.md)
- [Registration (stage L)](L-registration.md)
- [Reproducibility and archival](../topics/reproducibility-and-archival/README.md)
- [Scatter estimation and correction](scatter-estimation-and-correction.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [The processing pipeline](../start/pipeline.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Volume artefact correction (stage E)](E-volume-artefact-correction.md)
<!-- referenced-by:end -->
