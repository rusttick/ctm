[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › Voxel size, coordinates and grey-value scaling

# Voxel size, coordinates and grey-value scaling

Three numbers turn a stored volume into a measurement: the [voxel size](../../glossary/v.md#voxel-size), the position of the first voxel and the meaning of the stored values.
File formats record each of them differently, and some leave out what a voxel coordinate refers to, so the same file can be read with a half-voxel offset or a different grey scale.

## In brief

- "Voxel size" can mean the detector pixel pitch, the spacing in the reconstructed image, or a spacing corrected against a reference; DICOM keeps these apart.
- Which of them the project's "calibrated voxel size" refers to is an open question in the record.
- A [projection](../../glossary/p.md#projection) matrix cannot fix the absolute scale without outside knowledge, so the scale of a volume comes from a separate calibration.
- The voxel coordinate reference is explicit in NRRD (centre), MRC (corner), [MetaImage](../../glossary/m.md#metaimage), VTK and FITS, and unstated in [OME-Zarr](../../glossary/o.md#ome-zarr) 0.5, N5 and the ImageJ TIFF convention.
- Value scaling is a slope and intercept in DICOM, NIfTI and FITS; DICOM's default unit is the [Hounsfield unit](../../glossary/h.md#hounsfield-unit), a scale industrial CT is not calibrated to.
- Format conversions may rescale stored [grey values](../../glossary/g.md#grey-value); no source discusses the effect on quantitative use.

## Which spacing is the voxel size

- DICOM's detector module separates three spacings [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md):
  - Imager Pixel Spacing: centre-to-centre at the front plane of the detector housing, not corrected for [magnification](../../glossary/g.md#geometric-magnification);
  - Detector Element Physical Size and Detector Element Spacing, which differ when there are insensitive gaps.
- The reconstructed image has its own spacing: the image plane's pixel spacing and the reconstruction pixel spacing of Enhanced CT, with slice spacing measured centre to centre.
- A heritage CR pipeline used Imager Pixel Spacing for lengths on radiographs [Song 2026](../../sources/h/heritage-ct-dicom-pipeline_song_2026.md).
- The lab_CT [schema](../../glossary/s.md#schema) holds image and volume pixel sizes per axis with [uncertainty](../../glossary/u.md#uncertainty) fields, and measured and reference scaling factors with a flag to adjust the system scaling [lab_CT schema](../../sources/l/lab-ct-metadata-schema_kit_2024.md).
- The CTSimU [metadata](../../glossary/m.md#metadata) file records the voxel size of the tomogram next to the scenario [CTSimU scenario format](../../sources/c/ctsimu-scenario-file-format_bam_2023.md).
- MetaImage separates ElementSpacing (centre-to-centre distance) from ElementSize (physical extent of a voxel); each defaults to the other [MetaIO documentation](../../sources/m/metaio-metaimage-documentation_itk_2012.md).
- MRC defines voxel size as cell length divided by the number of sampling intervals [Cheng et al. 2015b](../../sources/m/mrc2014-format-extensions_cheng_2015.md).
- OME-Zarr 0.5 requires exactly one scale per [resolution](../../glossary/r.md#resolution) level, in a named unit [OME-NGFF 0.5](../../sources/o/ome-ngff-specification-0-5_ngff_2025.md).
- ImageJ keeps pixel width, pixel height and voxel depth with one length unit [Ferreira & Rasband 2012](../../sources/i/imagej-user-guide_ferreira_2012.md).
  In a TIFF it writes width and height as resolution tags in inch or cm and the depth only into its description text [ImageJ source code](../../sources/i/imagej-tiff-description-convention_rasband_2026.md).
- One laboratory data set states its source and detector distances were derived from motor readings, not calibrated independently [Kiss et al. 2023](../../sources/0-9/2detect-ct-dataset-machine-learning_kiss_2023.md).
- A calibration paper states what a [projection matrix](../../glossary/p.md#projection-matrix) cannot fix without prior knowledge of the sample or detector [Graetz (Dittmann) 2021](../../sources/c/cone-beam-autocalibration-vector-geometry_graetz_2021.md):
  - the length unit, the object scale and with it the source–object distance;
  - a joint change of detector scale and distance.
- How the scale is corrected in practice is on [Scale correction (stage G)](../../stages/G-scale-correction.md).

## Where a voxel coordinate points

- NRRD: "space origin" is the centre of the first sample [NRRD definition (Kindlmann)](../../sources/n/nrrd-format-definition_kindlmann_2005.md).
  - Each axis can be cell-centred (samples inside grid elements) or node-centred (samples on their boundaries).
  - The text's five-sample example shows the two give different positions and spacings for the same extent.
- MRC2014: the origin is the outer corner of the first pixel, not the centre of the first sample; two software packages used opposite sign conventions [Cheng et al. 2015b](../../sources/m/mrc2014-format-extensions_cheng_2015.md).
- MetaImage: Offset is the position of the first element [MetaIO documentation](../../sources/m/metaio-metaimage-documentation_itk_2012.md).
- VTK: point arrays have the image's shape and cell arrays one less per axis, so point and cell data state the convention [VTK file formats](../../sources/v/vtk-file-formats_vtk_2026.md).
- FITS: the [world coordinate system](../../glossary/w.md#world-coordinate-system) maps pixel indices to physical axes through a stated reference pixel [FITS 4.0](../../sources/f/fits-standard-4-0_iau_2018.md).
- DICOM: Image Position and orientation in a patient-based frame; slice spacing is centre to centre [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).
- No statement was found in OME-Zarr 0.5 [OME-NGFF 0.5](../../sources/o/ome-ngff-specification-0-5_ngff_2025.md), in the N5 README [N5 specification](../../sources/n/n5-specification_saalfeld_2026.md), or in the ImageJ convention, which writes origins only as numbers [ImageJ source code](../../sources/i/imagej-tiff-description-convention_rasband_2026.md).
- Why a half-voxel matters for [interpolation](../../glossary/i.md#interpolation) and surface points is on [Interpolation and sampling (stage H)](../../stages/H-interpolation.md).

## Orientation

- Several headers give a full orientation:
  - NRRD's space directions [NRRD definition (Kindlmann)](../../sources/n/nrrd-format-definition_kindlmann_2005.md);
  - MetaImage's Rotation [MetaIO documentation](../../sources/m/metaio-metaimage-documentation_itk_2012.md);
  - VTKHDF's Direction matrix [VTK file formats](../../sources/v/vtk-file-formats_vtk_2026.md);
  - NIfTI's two [affine mappings](../../glossary/a.md#affine-transform), qform and sform, each with a code naming its frame [Cox 2004](../../sources/n/nifti-1-data-format_cox_2004.md);
  - DICOM's [direction cosines](../../glossary/i.md#image-orientation) [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).
- OME-Zarr 0.5 allows only a scale and an offset along the axes [OME-NGFF 0.5](../../sources/o/ome-ngff-specification-0-5_ngff_2025.md); NRRD without orientation fields does the same.
- DICOM's frame is patient-based; [DICONDE](../../glossary/d.md#diconde) practice aligns inspections through a coordinate-system transform [Jacob et al. 2023](../../sources/d/diconde-ndt-data-exchange_jacob_2023.md).

## What the stored values mean

- DICOM: [rescale slope and intercept](../../glossary/r.md#rescale-slope-and-intercept) map stored values to output values, and the rescale type defaults to Hounsfield units for CT images that are not multi-energy [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).
  Enhanced CT can carry them per frame.
- NIfTI: scl_slope and scl_inter map stored to true values; cal_min and cal_max give a display range [Cox 2004](../../sources/n/nifti-1-data-format_cox_2004.md). NIfTI-2 stores them in double precision [NIfTI-2 definition](../../sources/n/nifti-2-format_nifti_2011.md).
- FITS: physical value = BZERO + BSCALE × stored value; BZERO offsets also store unsigned integers [FITS 4.0](../../sources/f/fits-standard-4-0_iau_2018.md).
- ImageJ: a value-calibration function with coefficients and a value unit in the description text [ImageJ source code](../../sources/i/imagej-tiff-description-convention_rasband_2026.md).
- NXtomoproc: the reconstructed array must carry transform, offset and scaling attributes and name the quantity stored [NXtomo definition](../../sources/n/nxtomo-application-definition_niac_2026.md).
- lab_CT: grey-value representation and the range used for bit-depth conversion [lab_CT schema](../../sources/l/lab-ct-metadata-schema_kit_2024.md).
- The heritage pipeline kept raw stored values apart from displayed "nominal HU" made with a generic transform (intercept −1024, slope 1) [Song 2026](../../sources/h/heritage-ct-dicom-pipeline_song_2026.md).
  - It states these are not physical densities, and that industrial CT systems are not calibrated to the water–air Hounsfield scale.
  - It records the transform so that a later material calibration can be applied without changing pixel data.
- A photon-counting data set converted its volumes to Hounsfield units from a water-cylinder [prescan](../../glossary/p.md#prescan), a medical convention [Zhou et al. 2025](../../sources/p/photon-counting-cone-beam-dataset_zhou_2025.md).

## Values that change on the way

- ImageJ converts 16-bit signed data to unsigned by adding 32768 [Ferreira & Rasband 2012](../../sources/i/imagej-user-guide_ferreira_2012.md); some MRC tools subtracted 32768 to store unsigned data as signed [Cheng et al. 2015b](../../sources/m/mrc2014-format-extensions_cheng_2015.md).
- A library that made TIFF access copies of DICOM radiographs and CT rescaled pixel values to the full 16-bit range after 16-bit sources had been saved as 8-bit [McGuiness 2026](../../sources/d/dicom-to-tiff-archival-nuclear-stockpile_mcguiness_2026.md).
  - Experts compared the copies visually; the author does not discuss quantitative use.

## Gaps and open questions

- Which spacing is "the calibrated voxel size" named in the project brief.
- Whether a voxel coordinate refers to a centre or a corner, in formats that do not say.
- How grey values of industrial CT should be scaled, given that the medical scale does not apply.
- Effects of value rescaling in conversions on quantitative use.

## See also

- [Scale correction (stage G)](../../stages/G-scale-correction.md) — correcting the voxel size against calibrated lengths.
- [Interpolation and sampling (stage H)](../../stages/H-interpolation.md) — sampling between voxel centres.
- [RAW volumes and volume headers](raw-and-volume-headers.md) — the headers compared here.
- [Describing projection geometry in files](projection-geometry-conventions.md) — where scale enters through the geometry.

## Sources

- [Cheng et al. 2015b](../../sources/m/mrc2014-format-extensions_cheng_2015.md) — MRC2014: Extensions to the MRC format header for electron cryo-microscopy and tomography
- [Cox 2004](../../sources/n/nifti-1-data-format_cox_2004.md) — NIfTI-1 File Format: Summary and Rationale (slides)
- [Ferreira & Rasband 2012](../../sources/i/imagej-user-guide_ferreira_2012.md) — ImageJ User Guide — IJ 1.46r
- [Graetz (Dittmann) 2021](../../sources/c/cone-beam-autocalibration-vector-geometry_graetz_2021.md) — Auto-calibration of cone beam geometries from arbitrary rotating markers using a vector geometry formulation of projection matrices
- [IAU FITS Working Group 2016](../../sources/f/fits-standard-4-0_iau_2018.md) — Definition of the Flexible Image Transport System (FITS), The FITS Standard, Version 4.0 (updated 2016-07-22; language-edited 2018-08-13)
- [ImageJ TIFF description convention](../../sources/i/imagej-tiff-description-convention_rasband_2026.md) — Rasband, W. S. et al. (ImageJ 1.x source code). ij/io/FileSaver.java (method getDescriptionString) and ij/io/TiffDecoder.java. github.com/imagej/ImageJ, master 
- [Jacob et al. 2023](../../sources/d/diconde-ndt-data-exchange_jacob_2023.md) — Using DICONDE for NDT Data Exchange
- [Kindlmann, NRRD format definition](../../sources/n/nrrd-format-definition_kindlmann_2005.md) — Kindlmann, G. (Teem project) (n.d., text states it covers the format as supported by Teem 1.9 and later; format versions NRRD0001–NRRD0005). Definition of NRRD 
- [Kiss et al. 2023](../../sources/0-9/2detect-ct-dataset-machine-learning_kiss_2023.md) — 2DeteCT — A large 2D expandable, trainable, experimental Computed Tomography dataset for machine learning
- [KIT Data Manager / NFFA-Europe contributors 2025](../../sources/l/lab-ct-metadata-schema_kit_2024.md) — Lab CT metadata schema (JSON Schema draft 2020-12): "lab_CT.json"
- [McGuiness 2026](../../sources/d/dicom-to-tiff-archival-nuclear-stockpile_mcguiness_2026.md) — DICOMs, Missiles, and Metadata: The U.S. Nuclear Weapons Program Leverages a Medical Standard
- [MetaIO documentation](../../sources/m/metaio-metaimage-documentation_itk_2012.md) — Insight Software Consortium (n.d., archived ITK wiki). ITK/MetaIO/Documentation — MetaIO and the MetaImage header format (.mha/.mhd). https://insightsoftwarecon
- [NEMA 2026](../../sources/d/dicom-ps3_nema_2026.md) — DICOM PS3 2026d — Digital Imaging and Communications in Medicine, Parts 1–22 (notably PS3.3 Information Object Definitions, PS3.5 Data Structures and Encoding, PS3.6 …
- [NeXus International Advisory Committee 2026b](../../sources/n/nxtomo-application-definition_niac_2026.md) — NXtomo (X-ray or neutron tomography raw data) and NXtomoproc (tomography reconstruction result) application definitions
- [NIfTI Data Format Working Group 2011](../../sources/n/nifti-2-format_nifti_2011.md) — NIfTI-2 format — a 64-bit update to the NIfTI format (approved 2011-03-16)
- [OME-NGFF community 2025](../../sources/o/ome-ngff-specification-0-5_ngff_2025.md) — Next-generation file format (NGFF) specifications, version 0.5 (OME-Zarr)
- [Saalfeld 2017](../../sources/n/n5-specification_saalfeld_2026.md) — N5 — file-system specification version 4.0.0 (README of the N5 API repository)
- [Song 2026](../../sources/h/heritage-ct-dicom-pipeline_song_2026.md) — Pipeline integrating cultural heritage X-ray computed radiography and computed tomography data using DICOM. npj Heritage Science
- [VTK Developers 2026](../../sources/v/vtk-file-formats_vtk_2026.md) — VTK File Formats: Simple Legacy Formats; XML File Formats; VTKHDF File Format specification
- [WIPANO CTSimU Project 2023](../../sources/c/ctsimu-scenario-file-format_bam_2023.md) — CTSimU Scenario Descriptions — a data format specification in JSON, version 1.2 (2023-09-05)
- [Zhou et al. 2025](../../sources/p/photon-counting-cone-beam-dataset_zhou_2025.md) — A cone-beam photon-counting CT dataset for spectral image reconstruction and deep learning

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 open questions (coordinate reference, calibrated voxel size, grey-value scaling); L2 topics 1, 5, 6
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-04 open questions; § 3.5 (value scaling); § 4 tracks T02 and T09 and the stage table (rows G, H); § 5.1 track T02 item; § 6.2 (calibration, size, raw data)
- [PROJECT.md](../../../PROJECT.md) — "Context" (reconstructed volume with a calibrated voxel size)

<!-- referenced-by:start -->
## Referenced by

- [Acquisition metadata for CT metrology](ct-acquisition-metadata.md)
- [Chunked array stores: Zarr, OME-Zarr and N5](chunked-array-stores.md)
- [CT data formats and metadata](README.md)
- [Describing projection geometry in files](projection-geometry-conventions.md)
- [DICONDE and DICOM](diconde-and-dicom.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: H](../../glossary/h.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: V](../../glossary/v.md)
- [Glossary: W](../../glossary/w.md)
- [Interpolation and sampling (stage H)](../../stages/H-interpolation.md)
- [Post-processed volume (data level D3)](../../data-levels/D3-post-processed-volume.md)
- [RAW volumes and volume headers](raw-and-volume-headers.md)
- [Reconstructed volume (data level D2)](../../data-levels/D2-reconstructed-volume.md)
- [Scale correction (stage G)](../../stages/G-scale-correction.md)
- [TIFF stacks, BigTIFF and OME-TIFF](tiff-stacks.md)
<!-- referenced-by:end -->
