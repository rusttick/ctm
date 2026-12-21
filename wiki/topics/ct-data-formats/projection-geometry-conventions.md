[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › Describing projection geometry in files

# Describing projection geometry in files

To reconstruct a volume from [projections](../../glossary/p.md#projection), software must know where the source and the detector were, and how the detector was turned, for every image.
Tools and formats write this down in four different ways, with different frames, angle orders and origins, and convert between them only in pairs.

## In brief

- The shortest description of a circular scan is a few numbers: detector size and pixel size, two distances and the list of angles.
- A middle form gives named parameters per projection (RTK: nine; TIGRE: every parameter except volume and detector size).
- The [vector geometry](../../glossary/v.md#vector-geometry) form gives source, detector centre and two detector axes per projection: 12 numbers that [express](../../glossary/e.md#express) any tilt, shift or [trajectory](../../glossary/t.md#trajectory).
- A [projection matrix](../../glossary/p.md#projection-matrix) per view (3×4) is a fourth form; it can be converted exactly into vectors, but not its absolute scale.
- Frames, angle orders and detector origins differ between tools; no container standard requires cone-beam distances or per-projection vectors.
- How the geometry is measured is [stage C (geometry calibration)](../../stages/C-geometry-calibration.md); this page covers how it is written down.

## A few parameters for a circular scan

- The ASTRA Toolbox's default cone-beam form has five sets of parameters [van Aarle et al. 2016](../../sources/a/astra-toolbox-fast-flexible_vanaarle_2016.md):
  - detector pixel count, detector pixel size, [source-to-rotation-centre](../../glossary/s.md#source-to-object-distance) and rotation-centre-to-detector distances, and the projection angles;
  - the detector is assumed perpendicular to, and centred on, the line from source to rotation centre.
  - This form cannot express non-circular trajectories or [detector tilt](../../glossary/d.md#detector-tilt) and shift without interpolating the projections, which the authors say introduces inaccuracies.
- The tomography minimum in NeXus ([NXtomo](../../glossary/n.md#nxtomo)) has per-frame rotation angles and the pixel position of the rotation axis, but no cone-beam distances [NXtomo definition](../../sources/n/nxtomo-application-definition_niac_2026.md).
- [Data Exchange](../../glossary/d.md#data-exchange) stores the angles of projections, dark and flat fields, with optional per-angle shifts [De Carlo et al. 2014](../../sources/s/scientific-data-exchange-hdf5_decarlo_2014.md).
- DICOM's X-ray 3D acquisition records scan arc, start angle, angle increment and the detector field-of-view offset [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).
- An open reconstruction library holds an acquisition geometry (beam type, detector, angles, positions and directions of source, detector and rotation axis) and a separate image geometry for the volume [Jørgensen et al. 2021a](../../sources/c/core-imaging-library-part1_jorgensen_2021.md).
  - It notes that the rotation axis can rarely be aligned perfectly with the detector, and supports a [centre of rotation](../../glossary/c.md#centre-of-rotation) offset and tilted-axis [laminography](../../glossary/l.md#laminography).
  - Its multichannel extension adds a channel axis to the acquisition geometry [Papoutsellis et al. 2021](../../sources/c/core-imaging-library-part2_papoutsellis_2021.md).

## Named parameters per projection

- RTK describes each projection by nine named parameters, stored once if constant and per projection if not [RTK Consortium 2026](../../sources/r/rtk-3d-circular-geometry_rtk_2026.md):
  - source-to-isocentre and [source-to-detector](../../glossary/s.md#source-to-detector-distance) distances, gantry angle (about y), out-of-plane angle (about x), in-plane angle (about z);
  - source offsets and projection offsets in x and y.
  - Euler order ZXY; angles in degrees in files and radians internally; the distance unit is not enforced.
  - The fixed frame, with the isocentre at the origin, is taken from a radiotherapy standard (IEC 61217).
  - Its XML file also stores a 3×4 projection matrix per projection "for information", checked for consistency on reading.
  - It notes that its names need not match what a scanner reports, and that some algorithms assume a y rotation axis.
- TIGRE describes source–detector and source–origin distances, volume size and offset, a centre-of-rotation shift, Euler ZYZ angles, detector size, offset and in-place rotations, and curved detectors [Biguri et al. 2025](../../sources/t/tigre-v3-iterative-toolbox_biguri_2025.md).
  - Since version 3 every parameter except volume and detector size may vary per projection, without changing to vectors.
  - The detector frame's origin is at its bottom-left corner.

## Vectors per projection

- ASTRA's vector form gives four 3D vectors per projection in the volume frame: source position, detector centre, and the two detector pixel axes, whose lengths are the pixel sizes [van Aarle et al. 2016](../../sources/a/astra-toolbox-fast-flexible_vanaarle_2016.md).
  - Tilt, shift, laminography and arbitrary trajectories are then modelled directly; the authors state that the trajectory must be computed carefully.
- A laboratory data set ships its geometry this way: 12 numbers per projection, from source position, detector centre and the vectors from pixel (0,0) to (1,0) and (0,1) [Der Sarkissian et al. 2019](../../sources/c/cone-beam-ct-walnut-data-collection_dersarkissian_2019.md).
  - It gives two geometry files: one deduced from motor positions and one after geometric correction.
- tomosipo gives every geometry a "simple" form and a "vector" form [Hendriksen et al. 2021](../../sources/t/tomosipo-3d-tomography-python_hendriksen_2021.md):
  - the volume can have a vector form too, so a moving object can be described; tomosipo converts it into equivalent projection vectors;
  - geometries are built by composing translations, rotations and scalings, because computing vectors by hand is tedious and error-prone;
  - geometries can be rendered to check them visually.
- The CTSimU format places source, detector and stage each by a centre point and two orthogonal basis vectors in a right-handed world frame [CTSimU scenario format](../../sources/c/ctsimu-scenario-file-format_bam_2023.md).
  - Non-ideal motion is a list of "deviations" (translations or rotations about named or arbitrary axes) and per-frame "drifts".
  - Each carries a flag "known_to_reconstruction", saying whether the reconstruction may use it.
  - Helical and other trajectories are drifts on top of the circular rotation; the project derives projection matrices from the description.
  - It fixes no coordinate convention beyond right-handedness.

## Projection matrices and conversion

- A calibration paper gives the exact conversion between a 3×4 projection matrix P and the vector form [Graetz (Dittmann) 2021](../../sources/c/cone-beam-autocalibration-vector-geometry_graetz_2021.md):
  - with source s, detector origin d and detector stride vectors H and V, P = [H V d−s]⁻¹ · [I | −s], up to scale;
  - and the inverse, from P back to source and detector positions and orientations relative to the rotation axis.
- The same paper lists what a matrix cannot fix without prior knowledge: length unit and object scale, the zero angle, the origin along the axis, and a joint change of detector scale and distance.
  Detector tilt towards the rotation axis is poorly determined.
- Conversions between other conventions exist only pairwise; the record holds no common exchange format for geometry.

## Frames and origins differ

- RTK: fixed frame from IEC 61217 with the isocentre at the origin; the detector origin is at (0,0) of its own frame [RTK Consortium 2026](../../sources/r/rtk-3d-circular-geometry_rtk_2026.md).
- TIGRE: Euler ZYZ angles; detector uv origin at the bottom-left [Biguri et al. 2025](../../sources/t/tigre-v3-iterative-toolbox_biguri_2025.md).
- CTSimU: right-handed world frame; the image origin at the top-left; [RAW data](../../glossary/r.md#raw-data) in row-first order [CTSimU scenario format](../../sources/c/ctsimu-scenario-file-format_bam_2023.md).
- NeXus: component poses as ordered chains of translations and rotations [NeXus base classes](../../sources/n/nexus-base-classes_niac_2026.md).
- DICOM: a patient-based frame [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).

## Measured or nominal geometry

- Geometry in a file may be nominal (from motor positions) or corrected; the walnut data set gives both [Der Sarkissian et al. 2019](../../sources/c/cone-beam-ct-walnut-data-collection_dersarkissian_2019.md).
- A 2D data set states that its distances are motor readings, not independently calibrated [Kiss et al. 2023](../../sources/0-9/2detect-ct-dataset-machine-learning_kiss_2023.md).
- The lab_CT [schema](../../glossary/s.md#schema) records stage positions with drift and shift [lab_CT schema](../../sources/l/lab-ct-metadata-schema_kit_2024.md).

## Open-source tools

- [ASTRA Toolbox](../../software/astra-toolbox.md) (GPL-3.0): circular and vector geometries.
- [tomosipo](../../software/tomosipo.md) (GPL-3.0-only): geometry composition over ASTRA.
- [TIGRE](../../software/tigre.md) (BSD-3-Clause; the README asks for citation): per-projection parameters.
- [RTK](../../software/rtk.md) (Apache-2.0): nine-parameter geometry and XML files.
- [CIL](../../software/cil.md) (Apache-2.0): acquisition and image geometries, with ASTRA and TIGRE back-ends.
- [CTSimU toolbox](../../software/ctsimu-toolbox.md) (Apache-2.0): reads and writes CTSimU scenario and [metadata](../../glossary/m.md#metadata) files.

## Gaps and open questions

- No container standard requires cone-beam distances or per-projection vectors.
- Conversions between conventions exist only pairwise; frames, angle orders and origins differ.
- A projection-based geometry does not fix the absolute scale; see [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md).

## See also

- [Geometry calibration (stage C)](../../stages/C-geometry-calibration.md) — how the geometry is measured; "Describing the geometry" summarises the same forms.
- [Reconstruction (stage D)](../../stages/D-reconstruction.md) — the reconstruction tools that read these descriptions.
- [Acquisition metadata for CT metrology](ct-acquisition-metadata.md) — the other scan facts stored beside the geometry.

## Sources

- [ASTRA Toolbox](../../software/astra-toolbox.md)
- [Biguri et al. 2025](../../sources/t/tigre-v3-iterative-toolbox_biguri_2025.md) — TIGRE v3: Efficient and easy to use iterative computed tomographic reconstruction toolbox for real datasets
- [CIL](../../software/cil.md)
- [CTSimU toolbox](../../software/ctsimu-toolbox.md)
- [De Carlo et al. 2014](../../sources/s/scientific-data-exchange-hdf5_decarlo_2014.md) — Scientific data exchange: a schema for HDF5-based storage of raw and analyzed data
- [Der Sarkissian et al. 2019](../../sources/c/cone-beam-ct-walnut-data-collection_dersarkissian_2019.md) — A cone-beam X-ray computed tomography data collection designed for machine learning
- [Graetz (Dittmann) 2021](../../sources/c/cone-beam-autocalibration-vector-geometry_graetz_2021.md) — Auto-calibration of cone beam geometries from arbitrary rotating markers using a vector geometry formulation of projection matrices
- [Hendriksen et al. 2021](../../sources/t/tomosipo-3d-tomography-python_hendriksen_2021.md) — Tomosipo: fast, flexible, and convenient 3D tomography for complex scanning geometries in Python
- [Jørgensen et al. 2021a](../../sources/c/core-imaging-library-part1_jorgensen_2021.md) — Core Imaging Library — Part I: a versatile Python framework for tomographic imaging
- [Kiss et al. 2023](../../sources/0-9/2detect-ct-dataset-machine-learning_kiss_2023.md) — 2DeteCT — A large 2D expandable, trainable, experimental Computed Tomography dataset for machine learning
- [KIT Data Manager / NFFA-Europe contributors 2025](../../sources/l/lab-ct-metadata-schema_kit_2024.md) — Lab CT metadata schema (JSON Schema draft 2020-12): "lab_CT.json"
- [NEMA 2026](../../sources/d/dicom-ps3_nema_2026.md) — DICOM PS3 2026d — Digital Imaging and Communications in Medicine, Parts 1–22 (notably PS3.3 Information Object Definitions, PS3.5 Data Structures and Encoding, PS3.6 …
- [NeXus International Advisory Committee 2026a](../../sources/n/nexus-base-classes_niac_2026.md) — NeXus base classes NXsource, NXattenuator, NXfilter, NXdetector, NXtransformations
- [NeXus International Advisory Committee 2026b](../../sources/n/nxtomo-application-definition_niac_2026.md) — NXtomo (X-ray or neutron tomography raw data) and NXtomoproc (tomography reconstruction result) application definitions
- [Papoutsellis et al. 2021](../../sources/c/core-imaging-library-part2_papoutsellis_2021.md) — Core Imaging Library — Part II: multichannel reconstruction for dynamic and spectral tomography
- [RTK](../../software/rtk.md)
- [RTK Consortium 2026](../../sources/r/rtk-3d-circular-geometry_rtk_2026.md) — 3D projection geometry (ThreeDCircularProjectionGeometry)
- [TIGRE](../../software/tigre.md)
- [tomosipo](../../software/tomosipo.md)
- [van Aarle et al. 2016](../../sources/a/astra-toolbox-fast-flexible_vanaarle_2016.md) — Fast and flexible X-ray tomography using the ASTRA toolbox
- [WIPANO CTSimU Project 2023](../../sources/c/ctsimu-scenario-file-format_bam_2023.md) — CTSimU Scenario Descriptions — a data format specification in JSON, version 1.2 (2023-09-05)

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 topic 7 and open question on geometry; L2 topics 7 and 8 (geometry conventions)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-04; § 3.4; § 4 track T08 and the stage table (rows C, D); § 5.1 track T08 item
- [AREAS.md](../../../AREAS.md) — scope additions from B2 (projection-geometry conventions)

<!-- referenced-by:start -->
## Referenced by

- [Acquisition metadata for CT metrology](ct-acquisition-metadata.md)
- [CT data formats and metadata](README.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Geometry calibration (stage C)](../../stages/C-geometry-calibration.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: L](../../glossary/l.md)
- [HDF5, NeXus and Data Exchange](hdf5-nexus-and-data-exchange.md)
- [Known inconsistencies in the research record](../../about/record-inconsistencies.md)
- [Objects for geometry and voxel-size calibration](../reference-objects/geometry-calibration-objects.md)
- [Raw projections (data level D0)](../../data-levels/D0-raw-projections.md)
- [Reconstruction (stage D)](../../stages/D-reconstruction.md)
- [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md)
<!-- referenced-by:end -->
