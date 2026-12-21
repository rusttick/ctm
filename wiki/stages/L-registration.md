[Home](../README.md) › [Stages](README.md) › L — Registration

# Registration (stage L)

[Registration](../glossary/r.md#registration) brings CT data into the coordinate system of the [CAD model](../glossary/c.md#cad-model), of another scan or of the part's [datums](../glossary/d.md#datum), so that deviations can be measured.
Every deviation to CAD and every datum-related tolerance depends on this alignment, and an error in it shows up as a deviation of the part.

Previous: [stage K (surface representation)](K-surface-representation.md) · Next: [stage M (multi-scan fusion)](M-multi-scan-fusion.md) · Works on: [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md), [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md); [D0 (raw projections)](../data-levels/D0-raw-projections.md) and [D1 (corrected projections)](../data-levels/D1-corrected-projections.md) for registration of a CAD model to the projections

## In brief

- Most registration methods work on points or surfaces and come from robotics and computer graphics; almost none was written for CT.
- Local methods ([iterative closest point](../glossary/i.md#iterative-closest-point), ICP, and its variants) need a rough start; [global methods](../glossary/g.md#global-registration) find the alignment without one.
- CT-specific sources register a CAD model to the grey-value volume, to the raw [projections](../glossary/p.md#projection), or to a surface extracted from the volume.
- Datum alignment is covered only by planar datum fits from one [national metrology institute](../glossary/n.md#national-metrology-institute); no open source compares it with [best-fit alignment](../glossary/b.md#best-fit-alignment) on CT data.
- The uncertainty of a registration can be estimated as a [covariance](../glossary/c.md#covariance), but no source carries it into CT dimensional results.
- Open code exists for many point-based and volume-based methods; none was found for datum or [reference point system](../glossary/r.md#reference-point-system) alignment.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): everything listed for D2 and D4 on one's own reconstruction; in addition, [3D/2D registration](../glossary/0-9.md#3d2d-registration) of a CAD model to the projections and per-view pose optimisation.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D0.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): CAD-to-volume registration on grey values, [non-rigid registration](../glossary/n.md#non-rigid-registration) of CAD to the volume, and [intensity-based registration](../glossary/i.md#intensity-based-registration) of two volumes.
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2. The intensity methods assume consistent [grey values](../glossary/g.md#grey-value) across scans; no source studies registration on post-processed volumes.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): ICP variants, global and robust methods, covariance-producing methods, datum-plane fits and [fiducial](../glossary/f.md#fiducial)-based registration.

## Method families

### Point-set registration (iterative closest point and global methods)

Details, numbers and tools are on [Point-set registration: ICP and global methods](point-set-registration.md).

- ICP alternates two steps: pair points of the two sets, then find the [rigid transformation](../glossary/r.md#rigid-transformation) that best aligns the pairs; it needs a rough start [Rusinkiewicz & Levoy 2001](../sources/i/icp-variants-efficient_rusinkiewicz_2001.md).
- Variants differ in how points are chosen, paired and weighted, and in the error metric, such as the [point-to-plane distance](../glossary/p.md#point-to-plane-distance).
- [Generalized ICP](../glossary/g.md#generalized-icp) weights each pair by local surface covariances [Segal et al. 2009](../sources/g/generalized-icp_segal_2009.md); [coherent point drift](../glossary/c.md#coherent-point-drift) uses soft pairs in a probabilistic model [Myronenko & Song 2010](../sources/c/coherent-point-drift-registration_myronenko_2010.md).
- [Global methods](../glossary/g.md#global-registration) need no start: exhaustive [branch and bound](../glossary/b.md#branch-and-bound) [Yang et al. 2016](../sources/g/go-icp-global-optimal-registration_yang_2016.md), or [robust](../glossary/r.md#robust-estimator) fits to [feature](../glossary/f.md#feature-descriptor) [correspondences](../glossary/c.md#correspondence) [Zhou et al. 2016](../sources/f/fast-global-registration_zhou_2016.md).
- One of them tolerated more than 99 % wrong correspondences and can certify its own optimality [Yang et al. 2021](../sources/t/teaser-certifiable-point-cloud-registration_yang_2020.md).
- A survey also covers learned methods and registration across sensors [Huang et al. 2021](../sources/p/point-cloud-registration-survey_huang_2021.md).
- None of these sources uses CT data.

### Registration of a CAD model to CT data

- A CAD surface model was aligned to CT data by point-set ICP, started from control points chosen by the user [Malik et al. 2008](../sources/v/variance-comparison-volumetric-industrial-ct_malik_2008.md).
  - Deviations were then measured along the model normals inside the volume, without meshing the CT data.
- At [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md), for turned parts: the rotation axis is found from ellipses fitted per slice, and the voxelised CAD model is then shifted to maximise overlap [Ogonowski et al. 2026](../sources/c/cad-to-ct-registration-cylinders-ellipse-axis_ogonowski_2026.md).
  - [RANSAC](../glossary/r.md#ransac) removes wrong ellipse centres; a principal component fit through the centres gives the axis.
  - The authors argue that intensity metrics fail on uncalibrated grey values, and that ICP needs a thresholded surface with its edge shifts.
  - Simulated scans: tilt and orientation errors below 0.1° and [sub-voxel](../glossary/s.md#sub-voxel) translation.
  - Real scans of ionisation chambers at about 0.1 mm voxels: interior volume +0.04 % (standard deviation 0.17 %) against a [coordinate measuring machine](../glossary/c.md#coordinate-measuring-machine).
- At D2, non-rigid: a VoxelMorph-type network maps a voxelised CAD model onto the CT volume of metal lattice structures from laser powder-bed fusion [Chand et al. 2025](../sources/d/dl-3d-volume-correlation-am-xct_chand_2025.md).
  - Training was unsupervised, on pairs from the same structure family; volumes were binarised; voxels of about 10 µm or finer.
  - Against classical [digital volume correlation](../glossary/d.md#digital-volume-correlation), [Dice score](../glossary/d.md#dice-score) rose by 9.2 % and voxel match rate by 9.9 %; interaction time fell from days to minutes (as stated).
  - A rigid pre-registration, done by hand in the paper, is needed.
- At [D0 (raw projections)](../data-levels/D0-raw-projections.md) and [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): CAD mesh parts of turbine blades were registered directly to radiographs [Valtchanov et al. 2025](../sources/g/gas-turbine-blade-3d2d-registration-ct_valtchanov_2025.md).
  - Simulated radiographs were compared with measured ones by normalised [mutual information](../glossary/m.md#mutual-information); the outer shell came first, then internal parts.
  - A greedy search picked the view angles; views about 90° apart were most accurate, and a third view added little.
  - Errors were 0.05–0.1 pixel in noise-free simulation and 0.36–0.42 pixel root-mean-square against CT-derived values (pixel: magnified detector pitch).
  - Registration succeeded in some cases where CT reconstruction failed; the rigid model cannot follow elastic deformation.
- A differentiable projector supports registration to projections; it was about 8 times faster than an earlier one at comparable accuracy (authors) [Jiang et al. 2025](../sources/d/differentiable-projector-rigid-motion-geometry_jiang_2025.md).
- A CAD-guided sparse-view reconstruction registers the CAD to the projections as one step; see [Reconstruction (stage D)](D-reconstruction.md) [Bussy 2024](../sources/c/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.md).
- When the nominal is a tessellated model, one recommended practice keeps a link from each triangle face to the exact CAD surface, so measurement on it stays exact [CAx Implementor Forum 2019](../sources/r/rp-tessellated-3d-geometry_caxif_2024.md).
- Not read (blocked or paywalled): ICP of a CAD mesh to the CT volume of an assembly; fully automated CT-to-CAD registration; datum-constrained fine registration; coordinate-measuring-machine data merged into a CAD-based mesh.

### Volume-to-volume registration

- A generic framework combines a similarity metric, a transform and an optimiser, with automatic scaling of rotations against translations and a [multi-resolution pyramid](../glossary/m.md#multi-resolution-pyramid) [Avants et al. 2014](../sources/i/itk-image-registration-framework_avants_2014.md).
  - Transforms run from rigid to dense displacement fields; it was evaluated on brain images only.
- In CT use, low- and high-energy volumes were registered by multi-resolution mutual information, with the high-energy volume fixed [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md).
- Rescans of a part turned by hand were first aligned by image moments, then refined by mutual information [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md).
  - Four 90° candidates per axis resolve flips; the moment step is ambiguous for symmetric shapes.
- Scans of one rock sample at 6 and 2 µm voxels were registered by normalised mutual information; grey values were matched by a linear map [Jackson et al. 2022](../sources/m/multi-resolution-micro-ct-deep-learning-multiscale_jackson_2022.md).

### Datum and best-fit alignment

- Constrained [least-squares fits](../glossary/l.md#least-squares-fit) of datum planes, the standards that define datums, and the missing comparisons are on [Datum and best-fit alignment](datum-and-best-fit-alignment.md).

## Open-source tools

- Points and meshes: [PCL](../software/pcl.md) (BSD-3-Clause), [Open3D](../software/open3d.md) (MIT), [TEASER++](../software/teaser.md) (MIT; asks for a citation), [probreg](../software/probreg.md) (MIT), [KISS-ICP](../software/kiss-icp.md) (MIT), [small\_gicp](../software/small_gicp.md) (MIT; bundled parts under their own licences).
- Small registration helpers and graphical programs: [libigl](../software/libigl.md) (MPL-2.0, [copyleft](../glossary/c.md#copyleft) part GPL-3.0), [trimesh](../software/trimesh.md) (MIT), [CloudCompare](../software/cloudcompare.md) (GPL version 2 or later), [VCGlib and MeshLab](../software/vcglib-and-meshlab.md) and [PyMeshLab](../software/pymeshlab.md) (GPL-3.0).
- Volumes: [ITK](../software/itk.md) and [SimpleITK](../software/simpleitk.md) (Apache-2.0), [elastix](../software/elastix.md) (Apache-2.0), [ANTs](../software/ants.md) (Apache-2.0), [VoxelMorph](../software/voxelmorph.md) (Apache-2.0; pretrained-weight licences not read).
- [SPAM](../software/spam.md) (volume [correlation](../glossary/c.md#correlation)): GPL-3.0-or-later on PyPI, CC-BY-4.0 on the archived release; its source repository was not read.
- [scan2cad-deviation](../software/scan2cad-deviation.md) aligns a [point cloud](../glossary/p.md#point-cloud) to a CAD mesh but has no licence (all rights reserved).
- Author code named in papers, licence not checked: Go-ICP; code for the ICP covariance paper; ec-clem for fiducial registration error.
- No open code was found for datum or reference-point alignment, ISO 5459 association, CAD registration to projections, or alignment to a CAD-derived volume.

## Uncertainty

- The stage can produce a covariance of the registration: closed-form, sampled or learned for ICP, and an error ellipse for fiducial-based registration.
  Details are on [Uncertainty of a registration](registration-uncertainty.md).
- Where the chain breaks: no source links registration covariance to CT dimensional results.
- No source asks whether registration residuals should carry the surface-position uncertainty of each scan ([Uncertainty of the surface position](surface-position-uncertainty.md)).

## Gaps and open questions

- ISO 5459 association against the ASME constrained least-squares default on CT points; reference-point and "3-2-1" alignment on CT data: no source.
- How the "pre-knowledge" and CAD qualifiers of the draft [acceptance test](../glossary/a.md#acceptance-test) [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md) interact with CAD-based alignment is open.
- Registration uncertainty carried into dimensions; registration on post-processed or 8-bit volumes; non-rigid or thermal change between scans: no source.
- Not covered by the research: robust ICP variants such as sparse or trimmed ICP, normal distributions transform registration, and German and Chinese literature.
- Most CT-specific papers were blocked; registration coverage is not saturated.

## See also

- [Surface representation (stage K)](K-surface-representation.md) — the surfaces and point clouds that D4 registration works on.
- [Multi-scan fusion (stage M)](M-multi-scan-fusion.md) — combining scans after they are registered.
- [Point-set registration: ICP and global methods](point-set-registration.md), [Uncertainty of a registration](registration-uncertainty.md) and [Datum and best-fit alignment](datum-and-best-fit-alignment.md) — sub-pages of this stage.
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md) — deviations and tolerances evaluated in the aligned frame.
- [Datums and datum systems](../topics/tolerancing-gdt-gps/datums-and-datum-systems.md) — datum systems in the ISO and ASME dialects, and how the fit changes the frame.
- [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md) — nominals given only as meshes.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — where registration sits in the chain of uncertainty.

## Sources

- [ANTs](../software/ants.md)
- [Avants et al. 2014](../sources/i/itk-image-registration-framework_avants_2014.md) — The Insight ToolKit image registration framework
- [Bussy 2024](../sources/c/cad-prior-sparse-view-xray-tomography-thesis_bussy_2024.md) — Integration of a priori data to optimise industrial X-ray tomographic reconstruction
- [CAx Implementor Forum 2019](../sources/r/rp-tessellated-3d-geometry_caxif_2024.md) — Recommended Practices for 3D Tessellated Geometry
- [Chand et al. 2025](../sources/d/dl-3d-volume-correlation-am-xct_chand_2025.md) — Deep Learning based 3D Volume Correlation for Additive Manufacturing Using High-Resolution Industrial X-ray Computed Tomography
- [CloudCompare](../software/cloudcompare.md)
- [elastix](../software/elastix.md)
- [Heinzl 2008](../sources/a/analysis-visualization-industrial-ct_heinzl_2008.md) — Analysis and Visualization of Industrial CT Data
- [Huang et al. 2021](../sources/p/point-cloud-registration-survey_huang_2021.md) — A comprehensive survey on point cloud registration
- [ISO/DIS 10360-11:2021](../sources/i/iso-dis-10360-11-preview_iso_2021.md) — ISO/DIS 10360-11:2021 — Geometrical product specifications (GPS) — Acceptance and reverification tests for coordinate measuring systems (CMS) — Part 11: CMSs using the …
- [ITK](../software/itk.md)
- [Jackson et al. 2022](../sources/m/multi-resolution-micro-ct-deep-learning-multiscale_jackson_2022.md) — Deep learning of multi-resolution X-Ray micro-CT images for multi-scale modelling
- [Jiang et al. 2025](../sources/d/differentiable-projector-rigid-motion-geometry_jiang_2025.md) — Differentiable forward and back-projector for rigid motion estimation in X-ray imaging
- [KISS-ICP](../software/kiss-icp.md)
- [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md) — Registration-based multi-orientation tomography
- [libigl](../software/libigl.md)
- [Malik et al. 2008](../sources/v/variance-comparison-volumetric-industrial-ct_malik_2008.md) — Variance Comparison for Volumetric Industrial CT Data
- [Myronenko & Song 2010](../sources/c/coherent-point-drift-registration_myronenko_2010.md) — Point Set Registration: Coherent Point Drift
- [Ogonowski et al. 2026](../sources/c/cad-to-ct-registration-cylinders-ellipse-axis_ogonowski_2026.md) — CAD-to-CT Registration of Cylindrical Objects via Ellipse-Based Axis Estimation
- [Open3D](../software/open3d.md)
- [PCL](../software/pcl.md)
- [probreg](../software/probreg.md)
- [PyMeshLab](../software/pymeshlab.md)
- [Rusinkiewicz & Levoy 2001](../sources/i/icp-variants-efficient_rusinkiewicz_2001.md) — Efficient Variants of the ICP Algorithm
- [scan2cad-deviation](../software/scan2cad-deviation.md)
- [Segal et al. 2009](../sources/g/generalized-icp_segal_2009.md) — Generalized-ICP. Robotics: Science and Systems V (proceedings)
- [SimpleITK](../software/simpleitk.md)
- [small_gicp](../software/small_gicp.md)
- [SPAM](../software/spam.md)
- [TEASER++](../software/teaser.md)
- [trimesh](../software/trimesh.md)
- [Valtchanov et al. 2025](../sources/g/gas-turbine-blade-3d2d-registration-ct_valtchanov_2025.md) — Accurate Reconstruction of Gas Turbine Blade Geometry Using 3D/2D Rigid Registration and CT View Optimization
- [VCGlib and MeshLab](../software/vcglib-and-meshlab.md)
- [VoxelMorph](../software/voxelmorph.md)
- [Yang et al. 2016](../sources/g/go-icp-global-optimal-registration_yang_2016.md) — Go-ICP: A Globally Optimal Solution to 3D ICP Point-Set Registration
- [Yang et al. 2021](../sources/t/teaser-certifiable-point-cloud-registration_yang_2020.md) — TEASER: Fast and Certifiable Point Cloud Registration
- [Zhou et al. 2016](../sources/f/fast-global-registration_zhou_2016.md) — Fast Global Registration

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row L
- [areas/T04/digest.md](../../areas/T04/digest.md) — overview; topics 1–6; data-level requirements; gaps; saturation; terminology; cross-references
- [overviews/T12.md](../../overviews/T12.md) — § 2.4 row L and the "L:" source list; § 3.1 step 10; § 3.3 step 10; § 3.4 step 8; § 3.5 step 4; § 4.1 row L; § 4.4 row on datums; § 5.2; § 5.4; § 6.3; § 6.4
- [overviews/P0.md](../../overviews/P0.md) — § 4 block T04; § 5.1 block T04
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table; topics "Registration L"; not found as open code
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table (ITK, SimpleITK)

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](../topics/cad-and-pmi-inputs/README.md)
- [Datum and best-fit alignment](datum-and-best-fit-alignment.md)
- [Datums and datum systems](../topics/tolerancing-gdt-gps/datums-and-datum-systems.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: 0-9](../glossary/0-9.md)
- [Glossary: B](../glossary/b.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: F](../glossary/f.md)
- [Glossary: G](../glossary/g.md)
- [Glossary: I](../glossary/i.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: R](../glossary/r.md)
- [Glossary: T](../glossary/t.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Mesh and point-cloud processing](mesh-and-point-cloud-processing.md)
- [Multi-scan fusion (stage M)](M-multi-scan-fusion.md)
- [Pipeline from D2, steps 8 to 14](../data-levels/pipeline-from-d2-steps-8-to-14.md)
- [Point-set registration: ICP and global methods](point-set-registration.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Reference objects and calibration artefacts](../topics/reference-objects/README.md)
- [Reproducibility and archival](../topics/reproducibility-and-archival/README.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [Surface representation (stage K)](K-surface-representation.md)
- [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md)
- [The processing pipeline](../start/pipeline.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Uncertainty of a registration](registration-uncertainty.md)
- [Wall thickness and warpage](wall-thickness-and-warpage.md)
<!-- referenced-by:end -->
