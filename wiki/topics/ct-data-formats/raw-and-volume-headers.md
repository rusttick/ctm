[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › RAW volumes and volume headers

# RAW volumes and volume headers

A [RAW volume](../../glossary/r.md#raw-volume) is a block of voxel values with nothing else in the file; a small [header](../../glossary/h.md#header) says how to read it and where each voxel sits in space.
Many volume formats from medicine, astronomy and electron microscopy are such headers, and they differ in exactly the facts metrology needs: spacing, origin, orientation and value scaling.

## In brief

- To read a RAW file one needs the data type, the dimensions, the [byte order](../../glossary/e.md#endianness) and the length of any preamble.
- [NRRD](../../glossary/n.md#nrrd) and [MetaImage](../../glossary/m.md#metaimage) are text headers that can sit next to an existing RAW file without changing it.
- VTK has a text legacy format, an XML format and an HDF5-based format; its point and cell data make the sample position explicit.
- [NIfTI](../../glossary/n.md#nifti) carries two [affine](../../glossary/a.md#affine-transform) mappings from voxel index to space, and a slope and intercept for the values.
- The MRC format of electron microscopy puts the origin at the corner of the first voxel; NRRD puts it at the centre.
- [FITS](../../glossary/f.md#fits) from astronomy has an explicit rule that a valid file stays valid forever.
- These headers describe volumes ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../../data-levels/D3-post-processed-volume.md)); VTK formats also hold meshes and points ([D4 (surface mesh or point cloud)](../../data-levels/D4-surface-mesh.md)).

## What a RAW volume needs

- ImageJ's raw import asks exactly what a RAW file lacks [Ferreira & Rasband 2012](../../sources/i/imagej-user-guide_ferreira_2012.md):
  - image type (fourteen choices), width, height, offset to the first image, number of images and the gap between them;
  - white-is-zero, little-endian byte order, open all files in a folder, and virtual stack.
  - 16-bit signed data are converted to unsigned by adding 32768.
- A lab CT [metadata](../../glossary/m.md#metadata) [schema](../../glossary/s.md#schema) records the file format, header name, location and size, that is, RAW plus header [lab_CT schema](../../sources/l/lab-ct-metadata-schema_kit_2024.md).
- A CT scan-description format refers to 2D and 3D data as TIFF or RAW; a RAW file is described by type, dimensions, endianness and header size, with row-first index order stated [CTSimU scenario format](../../sources/c/ctsimu-scenario-file-format_bam_2023.md).

## NRRD

- NRRD ("nearly raw raster data") is a plain-text header of "field: value" lines followed by raw or encoded data [NRRD definition (Kindlmann)](../../sources/n/nrrd-format-definition_kindlmann_2005.md):
  - the data may follow in the same file (.nrrd) or sit in separate files named by a [detached header](../../glossary/h.md#header) (.nhdr), including numbered slice lists;
  - required fields are type, dimension, sizes and encoding (raw, ascii, hex, gzip, bzip2); endian is needed for multi-byte [raw data](../../glossary/r.md#raw-data);
  - "byte skip" and "line skip" let a header describe a foreign raw file with a preamble, without touching it.
- Orientation is given by a named space, the "space origin" (the position of the centre of the first sample) and "space directions" (one vector per axis that combines direction and spacing).
  The text contrasts this with DICOM's direction cosines.
- Per-axis fields include spacing, thickness, units and "centers": cell-centred samples sit inside grid elements, node-centred samples on their boundaries.
  A worked example shows the two give different sample positions and spacings for the same extent; see [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md).
- Orientation fields are optional; without them only per-axis spacings can be given.

## MetaImage

- MetaImage is the "key = value" text header of ITK-based tools, detached (.mhd, pointing to a raw file) or combined with the data (.mha) [MetaIO documentation](../../sources/m/metaio-metaimage-documentation_itk_2012.md):
  - a minimal header gives object type, number of dimensions, size per dimension, element type and the data file;
  - without further tags a reader assumes no preamble, unit cubic voxels and native byte order;
  - "HeaderSize" skips a preamble (−1 infers it from the file size), and a byte-order flag sets endianness;
  - slice stacks are a list of file names or a numbered pattern with start, stop and step.
- It separates ElementSpacing (centre-to-centre distance between voxels) from ElementSize (physical extent of a voxel); each defaults to the other, and both to 1.
- Geometry: Offset (position of the first element, in millimetres in a machine or patient frame) and Rotation (orientation matrix).
- Compressed foreign formats must be converted to uncompressed data before a header can describe them.

## VTK formats

- VTK documents three families [VTK file formats](../../sources/v/vtk-file-formats_vtk_2026.md):
  - legacy (.vtk): text header plus ASCII or big-endian binary data; a regular volume gives dimensions, origin and spacing, aligned with the axes;
  - XML (.vti for image data): byte order, optional compressor, extent, origin and spacing; data in ASCII, base64 or "appended" raw form, in which case the file is not strictly valid XML;
  - VTKHDF: the same model on [HDF5](../../glossary/h.md#hdf5), with an orientation matrix ("Direction").
- Point arrays have the image's shape and cell arrays one less per axis, so point data and cell data make the sample-position convention explicit.
- The page notes that VTK-specific formats may not be supported by many other tools.

## NIfTI-1 and NIfTI-2

- NIfTI comes from neuroimaging; its voxel-to-world mapping is purely geometric and widely implemented, so it transfers to any volume [Cox 2004](../../sources/n/nifti-1-data-format_cox_2004.md).
  - It fits extra metadata into the 348-byte header of an older format: one file (.nii) or a header and image pair (.hdr/.img).
  - Two affine mappings with "meaning" codes: qform (a rotation as a quaternion, offsets and voxel spacings) and sform (all 12 affine elements).
  - Units for space and time are coded (metres, millimetres, microns; seconds and fractions).
  - scl_slope and scl_inter map stored values to true values; intent codes say what the values mean.
- NIfTI-2 widens the header to 540 bytes and 64-bit fields [NIfTI-2 definition](../../sources/n/nifti-2-format_nifti_2011.md).
  - The stated reason is NIfTI-1's limit of 32,767 voxels per axis, which matters for large industrial volumes.
  - The two versions, and the byte order, are told apart from the first four bytes.

## MRC2014

- The MRC format of electron microscopy has a fixed 1024-byte header and an optional extended header [Cheng et al. 2015b](../../sources/m/mrc2014-format-extensions_cheng_2015.md).
  - [Voxel size](../../glossary/v.md#voxel-size) per axis is the cell length (in ångström) divided by the number of sampling intervals.
  - The origin is defined as the outer corner of the first pixel, not the centre of the first sample; two software packages used opposite sign conventions.
  - Some tools stored unsigned 16-bit data in a signed mode by subtracting 32768, which a reader must undo.
  - Undetermined statistics are flagged by impossible values (maximum below minimum, negative RMS).

## FITS

- FITS is the astronomy standard, maintained since 1981 [FITS 4.0](../../sources/f/fits-standard-4-0_iau_2018.md):
  - 2880-byte blocks; a header of 80-character ASCII keyword records, then big-endian binary data; several header–data units per file;
  - BITPIX sets the type (8- to 64-bit integers, 32- and 64-bit floats); physical value = BZERO + BSCALE × stored value;
  - the [world coordinate system](../../glossary/w.md#world-coordinate-system) keywords map pixel indices to physical axes through a reference pixel, its value and a scale or matrix;
  - a tiled compression convention and a [checksum](../../glossary/c.md#checksum) convention exist; see [Compression codecs inside CT formats](compression-codecs.md).
- Its permanence rule and archival assessment are on [Archiving CT data](ct-data-archival.md).

## A voxel format with materials

- A Japanese standard defines a voxel model with material per voxel and attached inspection results; it is on [National standards for NDT image data](national-nde-data-standards.md) [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md).

## Open-source tools

- [ITK](../../software/itk.md) and [SimpleITK](../../software/simpleitk.md) (both Apache-2.0) read and write MetaImage, NRRD, NIfTI, TIFF, DICOM and others.
- [VTK](../../software/vtk.md) (BSD-3-Clause) reads and writes its own formats and several image formats.
- [RTK](../../software/rtk.md) (Apache-2.0) reads volumes through ITK; [TIGRE](../../software/tigre.md) (BSD-3-Clause, citation requested) loads MetaImage files.

## Gaps and open questions

- The voxel coordinate reference differs: centre in NRRD, corner in MRC, point or cell in VTK; see [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md).
- The research found no Library of Congress assessment for NIfTI or NRRD.

## See also

- [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md) — spacing, origin and value scaling compared across these headers.
- [TIFF stacks, BigTIFF and OME-TIFF](tiff-stacks.md) — the other common way to hand over a volume.
- [Surface representation (stage K)](../../stages/K-surface-representation.md) — mesh and point formats for [D4 (surface mesh or point cloud)](../../data-levels/D4-surface-mesh.md).

## Sources

- [Cheng et al. 2015b](../../sources/m/mrc2014-format-extensions_cheng_2015.md) — MRC2014: Extensions to the MRC format header for electron cryo-microscopy and tomography
- [Cox 2004](../../sources/n/nifti-1-data-format_cox_2004.md) — NIfTI-1 File Format: Summary and Rationale (slides)
- [Ferreira & Rasband 2012](../../sources/i/imagej-user-guide_ferreira_2012.md) — ImageJ User Guide — IJ 1.46r
- [IAU FITS Working Group 2016](../../sources/f/fits-standard-4-0_iau_2018.md) — Definition of the Flexible Image Transport System (FITS), The FITS Standard, Version 4.0 (updated 2016-07-22; language-edited 2018-08-13)
- [ITK](../../software/itk.md)
- [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md) — JIS B 9442:2019 — 3Dモデル用FAVフォーマットの仕様 (Specification of FAV format for 3D models)
- [Kindlmann, NRRD format definition](../../sources/n/nrrd-format-definition_kindlmann_2005.md) — Kindlmann, G. (Teem project) (n.d., text states it covers the format as supported by Teem 1.9 and later; format versions NRRD0001–NRRD0005). Definition of NRRD 
- [KIT Data Manager / NFFA-Europe contributors 2025](../../sources/l/lab-ct-metadata-schema_kit_2024.md) — Lab CT metadata schema (JSON Schema draft 2020-12): "lab_CT.json"
- [MetaIO documentation](../../sources/m/metaio-metaimage-documentation_itk_2012.md) — Insight Software Consortium (n.d., archived ITK wiki). ITK/MetaIO/Documentation — MetaIO and the MetaImage header format (.mha/.mhd). https://insightsoftwarecon
- [NIfTI Data Format Working Group 2011](../../sources/n/nifti-2-format_nifti_2011.md) — NIfTI-2 format — a 64-bit update to the NIfTI format (approved 2011-03-16)
- [RTK](../../software/rtk.md)
- [SimpleITK](../../software/simpleitk.md)
- [TIGRE](../../software/tigre.md)
- [VTK](../../software/vtk.md)
- [VTK Developers 2026](../../sources/v/vtk-file-formats_vtk_2026.md) — VTK File Formats: Simple Legacy Formats; XML File Formats; VTKHDF File Format specification
- [WIPANO CTSimU Project 2023](../../sources/c/ctsimu-scenario-file-format_bam_2023.md) — CTSimU Scenario Descriptions — a data format specification in JSON, version 1.2 (2023-09-05)

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 topic 5; L2 topics 5 and 8 (NIfTI-2, FITS); open questions on coordinate reference and scaling
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-04; § 4 track T07 (VTK formats)

<!-- referenced-by:start -->
## Referenced by

- [CT data formats and metadata](README.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: H](../../glossary/h.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: N](../../glossary/n.md)
- [Glossary: R](../../glossary/r.md)
- [HDF5, NeXus and Data Exchange](hdf5-nexus-and-data-exchange.md)
- [Post-processed volume (data level D3)](../../data-levels/D3-post-processed-volume.md)
- [Reconstructed volume (data level D2)](../../data-levels/D2-reconstructed-volume.md)
- [Surface representation (stage K)](../../stages/K-surface-representation.md)
- [Tessellated nominals and tolerances on meshes](../cad-and-pmi-inputs/tessellated-nominals.md)
- [TIFF stacks, BigTIFF and OME-TIFF](tiff-stacks.md)
- [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md)
<!-- referenced-by:end -->
