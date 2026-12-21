[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › TIFF stacks, BigTIFF and OME-TIFF

# TIFF stacks, BigTIFF and OME-TIFF

A TIFF stack stores a CT data set as a series of 2D images, one per [projection](../../glossary/p.md#projection) or one per slice, either in many files or as many pages of one file.
It is the form most often delivered and the one ImageJ and Fiji read by default, but the [voxel size](../../glossary/v.md#voxel-size) and scan settings travel in conventions or side files rather than in the format itself.

## In brief

- Classic [TIFF](../../glossary/t.md#tiff) uses 32-bit offsets, which limits a file to 4 GB; [BigTIFF](../../glossary/b.md#bigtiff) uses 64-bit offsets.
- [OME-TIFF](../../glossary/o.md#ome-tiff) embeds an XML [metadata](../../glossary/m.md#metadata) document, with physical voxel sizes and units, in the first image's description tag.
- ImageJ writes its own key=value text into the same tag; the z spacing and non-inch units are only there.
- A reader that ignores that text sees a pixel size in inches or centimetres and no z spacing.
- Published CT data sets ship one 16-bit TIFF per raw projection ([D0 (raw projections)](../../data-levels/D0-raw-projections.md)), [sinograms](../../glossary/s.md#sinogram), 32-bit float reconstructions ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md)) and 8-bit [segmentations](../../glossary/s.md#segmentation).
- Public repositories hold mostly TIFF stacks with plain-text metadata.

## BigTIFF

- A Library of Congress description lists the differences from classic TIFF [Library of Congress: BigTIFF](../../sources/b/bigtiff-format-description_loc_2024.md):
  - header version number 43 instead of 42;
  - offsets fixed at 8 bytes;
  - [image file directory](../../glossary/i.md#image-file-directory) entries of 20 bytes instead of 12;
  - otherwise the TIFF 6.0 tags and GeoTIFF metadata are supported.
- It states that the author donated the BigTIFF extensions of the libtiff library to the public domain; the page's own status is "partial".
- A tomography data paper notes TIFF's file-size limits and its frequent need for [sidecar metadata files](../../glossary/s.md#sidecar-file) [De Carlo et al. 2014](../../sources/s/scientific-data-exchange-hdf5_decarlo_2014.md).

## OME-TIFF

- The OME-TIFF specification carries a full metadata model inside ordinary TIFF or BigTIFF files [OME-TIFF specification](../../sources/o/ome-tiff-specification_ome_2025.md):
  - an OME-XML document sits in the ImageDescription tag (270) of the first image, so any TIFF reader still sees the pixel planes;
  - the Pixels element gives dimension sizes, dimension order (for example XYZTC), pixel type, significant bits, byte order and the physical size per axis with explicit units;
  - TiffData elements map each image directory to a (Z, C, T) plane position.
- A data set may span several files: each file gets a [UUID](../../glossary/u.md#uuid), and planes in other files are referenced by it.
  Metadata are repeated in every file or kept in one master block.
- BigTIFF variants use the extensions .ome.tf2, .ome.tf8 or .ome.btf.
- Stated limits: one OME-XML slot per file, and a five-dimensional model (X, Y, Z, channel, time) [Moore et al. 2023](../../sources/o/ome-zarr-cloud-optimized_moore_2023.md).

## ImageJ and Fiji

The project's data currently open in Fiji, which bundles ImageJ, so its conventions matter here.

- The ImageJ user guide lists the native formats and settings [Ferreira & Rasband 2012](../../sources/i/imagej-user-guide_ferreira_2012.md):
  - TIFF is the default: 1-, 8- and 16-bit unsigned, 32-bit float and RGB; multi-image TIFFs open as stacks or hyperstacks; lossless compressed TIFF is read;
  - DICOM is read uncompressed only, with the header shown on request; FITS is native too; other formats go through plug-ins, falling back to [Bio-Formats](../../software/bio-formats.md);
  - spatial calibration is held as pixel width, pixel height and voxel depth with a unit of length, plus an origin in pixels;
  - virtual stacks are disk-resident and read-only, the way to handle stacks larger than memory.
- ImageJ's source code shows how it writes calibration into a TIFF file [ImageJ source code](../../sources/i/imagej-tiff-description-convention_rasband_2026.md):
  - the ImageDescription tag receives newline-separated key=value text that starts with "ImageJ=" and the version;
  - keys include images, channels, slices, frames, unit, spacing (the z step, for stacks only), origins, display range, and a value calibration (cf, c0…, vunit);
  - pixel width and height go into the standard XResolution and YResolution tags as pixels per unit, so pixel size is 1/[resolution](../../glossary/r.md#resolution);
  - the resolution unit can only be none, inch (72 dpi is read as "uncalibrated") or centimetre; µm or mm are carried only by the "unit=" key;
  - further data (regions of interest, overlays, properties) go into two [private tags](../../glossary/p.md#private-tag).
- The record states the consequence: a reader that ignores ImageDescription sees only XResolution/YResolution in inch or cm, and no z spacing.

## How CT data sets use TIFF

- A laboratory cone-beam data set of 42 samples packs, per sample and orbit [Der Sarkissian et al. 2019](../../sources/c/cone-beam-ct-walnut-data-collection_dersarkissian_2019.md):
  - one 16-bit unsigned TIFF per projection with raw counts, a dark-field TIFF, and flat-field TIFFs taken before and after the orbit;
  - a copy of the scanner script and two plain-text geometry files;
  - reconstructions as one TIFF per slice.
- A 2D fan-beam data set stores per slice and mode [Kiss et al. 2023](../../sources/0-9/2detect-ct-dataset-machine-learning_kiss_2023.md):
  - "sinogram.tif" (16-bit unsigned, all 3,601 projections over 360°), a dark image and two flats;
  - a 32-bit float reconstruction and an 8-bit segmentation;
  - one raw file per angle was first written, 540 million files in total, before they were merged into sinograms.
- A natural-history CT handbook advises keeping reconstructed slices uncompressed as 16-bit TIFF [Keklikoglou et al. 2019](../../sources/m/micro-ct-natural-history-best-practice_keklikoglou_2019.md).
  - TIFF can carry the voxel size and scan parameters, but systems differ in what they write.
  - 8-bit or lossy formats are for sharing only, depending on the later analyses ([D3 (post-processed volume)](../../data-levels/D3-post-processed-volume.md)).
- An open reconstruction library reads TIFF stacks, but the geometry must then be supplied separately [Jørgensen et al. 2021a](../../sources/c/core-imaging-library-part1_jorgensen_2021.md).
- A national-laboratory library made TIFF access copies of DICOM radiographs and CT; it is on [Archiving CT data](ct-data-archival.md) [McGuiness 2026](../../sources/d/dicom-to-tiff-archival-nuclear-stockpile_mcguiness_2026.md).
- A network of non-clinical CT users states that public repositories hold mostly TIFF stacks, plain-text metadata and meshes [Gignac et al. 2024](../../sources/t/tomography-users-research-network_gignac_2024.md).
- A benchmark found TIFF chunk reads well behind HDF5 and Zarr; see [Chunked array stores: Zarr, OME-Zarr and N5](chunked-array-stores.md) [Moore et al. 2021](../../sources/o/ome-ngff-next-generation_moore_2021.md).

## Open-source tools

- [Bio-Formats](../../software/bio-formats.md): GPL-2.0 for the main distribution, a BSD-2-Clause-style licence for its API and BSD components; it reads ImageJ TIFF and OME-TIFF.
- [CTSimU toolbox](../../software/ctsimu-toolbox.md) (Apache-2.0) has its own TIFF reader and writer.
- ImageJ 1.x itself is public domain, as its source code states [ImageJ source code](../../sources/i/imagej-tiff-description-convention_rasband_2026.md).

## Gaps and open questions

- The ImageJ convention does not state whether the origin keys refer to voxel centres or corners; see [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md).
- TIFF stacks carry no projection geometry; it has to be kept in another file.
- How Bio-Formats reads ImageJ TIFFs is left to the tool survey.

## See also

- [RAW volumes and volume headers](raw-and-volume-headers.md) — the RAW import that ImageJ shares with header formats.
- [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md) — what the stored pixel sizes mean.
- [Raw data and data levels in CT files](raw-data-and-data-levels.md) — which data levels the published TIFF packages hold.
- [Archiving CT data](ct-data-archival.md) — TIFF in archival assessments.

## Sources

- [Bio-Formats](../../software/bio-formats.md)
- [CTSimU toolbox](../../software/ctsimu-toolbox.md)
- [De Carlo et al. 2014](../../sources/s/scientific-data-exchange-hdf5_decarlo_2014.md) — Scientific data exchange: a schema for HDF5-based storage of raw and analyzed data
- [Der Sarkissian et al. 2019](../../sources/c/cone-beam-ct-walnut-data-collection_dersarkissian_2019.md) — A cone-beam X-ray computed tomography data collection designed for machine learning
- [Ferreira & Rasband 2012](../../sources/i/imagej-user-guide_ferreira_2012.md) — ImageJ User Guide — IJ 1.46r
- [Gignac et al. 2024](../../sources/t/tomography-users-research-network_gignac_2024.md) — The role of networks to overcome large-scale challenges in tomography: The non-clinical tomography users research network
- [ImageJ TIFF description convention](../../sources/i/imagej-tiff-description-convention_rasband_2026.md) — Rasband, W. S. et al. (ImageJ 1.x source code). ij/io/FileSaver.java (method getDescriptionString) and ij/io/TiffDecoder.java. github.com/imagej/ImageJ, master 
- [Jørgensen et al. 2021a](../../sources/c/core-imaging-library-part1_jorgensen_2021.md) — Core Imaging Library — Part I: a versatile Python framework for tomographic imaging
- [Keklikoglou et al. 2019](../../sources/m/micro-ct-natural-history-best-practice_keklikoglou_2019.md) — Micro-computed tomography for natural history specimens: a handbook of best practice protocols
- [Kiss et al. 2023](../../sources/0-9/2detect-ct-dataset-machine-learning_kiss_2023.md) — 2DeteCT — A large 2D expandable, trainable, experimental Computed Tomography dataset for machine learning
- [Library of Congress 2024a](../../sources/b/bigtiff-format-description_loc_2024.md) — BigTIFF (format description fdd000328, last significant update 2024-04-15, draft status partial)
- [McGuiness 2026](../../sources/d/dicom-to-tiff-archival-nuclear-stockpile_mcguiness_2026.md) — DICOMs, Missiles, and Metadata: The U.S. Nuclear Weapons Program Leverages a Medical Standard
- [Moore et al. 2021](../../sources/o/ome-ngff-next-generation_moore_2021.md) — OME-NGFF: a next-generation file format for expanding bioimaging data-access strategies
- [Moore et al. 2023](../../sources/o/ome-zarr-cloud-optimized_moore_2023.md) — OME-Zarr: a cloud-optimized bioimaging file format with international community support
- [Open Microscopy Environment 2025](../../sources/o/ome-tiff-specification_ome_2025.md) — OME-TIFF specification, and OME data model schema 2016-06 (ome.xsd)

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 topic 4; L2 topics 4 and 8 (data sets, ImageJ convention)
- [PROJECT.md](../../../PROJECT.md) — "Context" (data opened in Fiji)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-04; § 5.1 track T02 and T10 items

<!-- referenced-by:start -->
## Referenced by

- [Chunked array stores: Zarr, OME-Zarr and N5](chunked-array-stores.md)
- [CT data formats and metadata](README.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: O](../../glossary/o.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: T](../../glossary/t.md)
- [Post-processed volume (data level D3)](../../data-levels/D3-post-processed-volume.md)
- [Raw projections (data level D0)](../../data-levels/D0-raw-projections.md)
- [RAW volumes and volume headers](raw-and-volume-headers.md)
- [Reconstructed volume (data level D2)](../../data-levels/D2-reconstructed-volume.md)
<!-- referenced-by:end -->
