[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › Chunked array stores: Zarr, OME-Zarr and N5

# Chunked array stores: Zarr, OME-Zarr and N5

[Zarr](../../glossary/z.md#zarr) and [N5](../../glossary/n.md#n5) store a large array as many small, separately compressed pieces ([chunks](../../glossary/c.md#chunk)) plus short [JSON](../../glossary/j.md#json) descriptions, so a program can read one region of a volume without reading the whole file, also over a network.
[OME-Zarr](../../glossary/o.md#ome-zarr) adds rules for images: physical units, voxel size, several [resolution](../../glossary/r.md#resolution) levels and label images stored beside the [raw data](../../glossary/r.md#raw-data).

## In brief

- A Zarr store is a tree of groups and arrays; each array's JSON [metadata](../../glossary/m.md#metadata) gives shape, data type, chunk grid, fill value and the [codec](../../glossary/c.md#codec) chain.
- Zarr version 3 supersedes version 2, adds a sharding codec that packs many chunks into one stored object, and allows named dimensions.
- The same store works on a local disk, over HTTP or in object storage.
- OME-Zarr version 0.5 gives each resolution level exactly one scale (the [voxel size](../../glossary/v.md#voxel-size)) and at most one translation; rotations are not allowed.
- Neither OME-Zarr 0.5 nor N5 states whether coordinates refer to voxel centres or corners.
- N5 keeps each chunk as a file with a small big-endian header; edge chunks may be smaller, while Zarr version 2 pads them.
- The record describes these formats for image volumes and label images ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md), [D3 (post-processed volume)](../../data-levels/D3-post-processed-volume.md) and [segmentations](../../glossary/s.md#segmentation)); it holds no CT [projection](../../glossary/p.md#projection) example.

## Zarr version 3

- The Zarr core specification, version 3, defines storage for N-dimensional typed arrays aimed at parallel and distributed access [Zarr v3 specification](../../sources/z/zarr-v3-core-specification_zarr_2023.md).
  - Groups and arrays each have one JSON document, "zarr.json".
  - Array metadata: shape, data type, chunk grid, chunk key encoding, a required fill value, the codec list, optional storage transformers, user attributes and optional dimension names.
  - The codec list runs array-to-array steps, then exactly one array-to-bytes step (such as "bytes", with explicit [endianness](../../glossary/e.md#endianness)), then byte-to-byte compressors.
  - Data types, chunk grids, codecs and storage transformers are extension points.
  - A store abstraction makes the same hierarchy usable on a file system, over HTTP or in object storage.
- At the time read, user attributes in a separate document were still being worked on.

## Zarr version 2

- Version 2 is superseded but still common in existing data; OME-Zarr up to 0.4 is built on it [Zarr v2 specification](../../sources/z/zarr-v2-storage-specification_zarr_2016.md).
  - An array is a key–value store with a ".zarray" JSON (shape, chunks, data type, compressor, fill value, order, filters), optional ".zattrs" for user attributes and ".zgroup" for groups.
  - The data type string carries the byte order, for example "<f4" for little-endian 32-bit float.
  - Chunks are stored under keys such as "0.0" or "0/0"; all chunks have the same shape, edge chunks are padded, and missing chunks read as the fill value.
  - The fill value has JSON encodings for NaN and infinities; values inside a chunk are in C or Fortran order.
- Codec ids refer to an outside registry, not to the specification itself; that registry is the [numcodecs](../../software/numcodecs.md) library (MIT; its bundled c-blosc sources carry their own licence).
- Version 2 has no sharding and no dimension names.

## OME-Zarr

- OME-NGFF 0.5 is the community specification of the OME-Zarr layout on Zarr version 3, with requirement keywords in the RFC 2119 sense [OME-NGFF 0.5](../../sources/o/ome-ngff-specification-0-5_ngff_2025.md).
  - An image is a Zarr group whose attributes carry "multiscales" metadata; each resolution level is its own array of 2 to 5 dimensions, ordered time, channel, then space.
  - Each axis has a name, a type (space, time, channel or custom) and a unit from the UDUNITS-2 names, such as "millimeter".
  - Each level must carry exactly one "scale" transformation, which gives the voxel size in physical units, and may carry one "translation", the origin offset.
  - So the mapping from voxel index to position is a scale plus an offset along the axes: no rotation and no general [affine transform](../../glossary/a.md#affine-transform) in 0.5.
  - The multiscales metadata should name the downsampling method; label images sit in a "labels" subgroup.
  - No statement was found on whether coordinates refer to voxel centres or corners.
- A 2021 paper introduced the format for bioimaging; its format discussion is domain-neutral [Moore et al. 2021](../../sources/o/ome-ngff-next-generation_moore_2021.md).
  - It contrasts translating a proprietary format on every read with converting it once to an open format.
  - It stores [multiresolution ("pyramidal")](../../glossary/m.md#multi-resolution-pyramid) chunked arrays, and derived label images with the raw data for [provenance](../../glossary/p.md#provenance).
  - The authors report a benchmark of random chunk reads (synthetic 1024³ × 100 volume, 32³ chunks):
    - on local storage, Zarr chunk access was similar to HDF5, and both were well ahead of TIFF;
    - over cloud storage, Zarr was at least an order of magnitude faster than HDF5; the 3D TIFF case exceeded memory and failed;
    - many small chunks slowed down copying, so chunk size trades read speed against file count and copy time.
- A 2023 community survey adds [Moore et al. 2023](../../sources/o/ome-zarr-cloud-optimized_moore_2023.md):
  - each chunk is compressed on its own (for example with gzip or [Blosc](../../glossary/b.md#blosc)), and each group carries JSON metadata;
  - raw, processed and segmented data can sit together with their provenance;
  - unlike [OME-TIFF](../../glossary/o.md#ome-tiff), which has one metadata slot per file, several metadata standards can be stored side by side;
  - a JSON-schema validator for the metadata exists;
  - named future work: more general coordinate transformations, [point clouds](../../glossary/p.md#point-cloud), versioning of data and metadata, and mapping the model onto HDF5.

## N5

- N5 is a chunked N-dimensional array container in which each group is a directory with an optional "attributes.json" [N5 specification](../../sources/n/n5-specification_saalfeld_2026.md).
  - A dataset must state its dimensions, block size, data type and compression (raw, gzip, zlib, bzip2, xz, lz4; add-ons such as Blosc and [Zstandard](../../glossary/z.md#zstandard)).
  - Chunks are files in a directory tree named by grid position (for example 0/4/1/7); they may be missing, may not exceed 2 GB, and end chunks may be smaller.
  - Each chunk starts with a small big-endian header (mode, number of dimensions, size per dimension), followed by big-endian data.
  - The specification version is the "n5" attribute of the root group; separate back-ends store the same model in HDF5, Zarr or cloud object stores.
- The README does not state how the order of dimensions relates to memory layout, which is open for conversion to and from Zarr.

## Tools

- [numcodecs](../../software/numcodecs.md) (MIT) supplies the compression and filter codecs used by Zarr versions 2 and 3.
- The sources name zarr-python, ome-zarr-py, napari, the Fiji viewers MoBIE and BigDataViewer, and the N5 Java libraries; their licences were not part of this record.

## Gaps and open questions

- Voxel coordinate reference (centre or corner) is not stated in OME-Zarr 0.5 or N5; see [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md).
- OME-Zarr 0.5 cannot [express](../../glossary/e.md#express) rotation or a general affine mapping; richer transformations were still under discussion.
- The record holds no use of these formats for CT projections or for industrial CT volumes.

## See also

- [HDF5, NeXus and Data Exchange](hdf5-nexus-and-data-exchange.md) — the single-file alternative.
- [TIFF stacks, BigTIFF and OME-TIFF](tiff-stacks.md) — OME-TIFF, the TIFF-based sibling of OME-Zarr.
- [Compression codecs inside CT formats](compression-codecs.md) — Blosc, Zstandard, LZ4 and DEFLATE inside chunks.
- [Segmentation (stage J)](../../stages/J-segmentation.md) — storing label volumes.

## Sources

- [Miles et al. 2023](../../sources/z/zarr-v3-core-specification_zarr_2023.md) — Zarr core specification, version 3
- [Moore et al. 2021](../../sources/o/ome-ngff-next-generation_moore_2021.md) — OME-NGFF: a next-generation file format for expanding bioimaging data-access strategies
- [Moore et al. 2023](../../sources/o/ome-zarr-cloud-optimized_moore_2023.md) — OME-Zarr: a cloud-optimized bioimaging file format with international community support
- [numcodecs](../../software/numcodecs.md)
- [OME-NGFF community 2025](../../sources/o/ome-ngff-specification-0-5_ngff_2025.md) — Next-generation file format (NGFF) specifications, version 0.5 (OME-Zarr)
- [Saalfeld 2017](../../sources/n/n5-specification_saalfeld_2026.md) — N5 — file-system specification version 4.0.0 (README of the N5 API repository)
- [Zarr Developers 2016](../../sources/z/zarr-v2-storage-specification_zarr_2016.md) — Zarr Storage Specification Version 2 (status: superseded by v3)

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 topic 3; L2 topics 3 and 8 (Zarr v2, N5); open questions (voxel coordinate reference)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-04; § 4 track T02; § 5.1 track T02 item

<!-- referenced-by:start -->
## Referenced by

- [Compression codecs inside CT formats](compression-codecs.md)
- [CT data formats and metadata](README.md)
- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: N](../../glossary/n.md)
- [Glossary: O](../../glossary/o.md)
- [Glossary: Z](../../glossary/z.md)
- [HDF5, NeXus and Data Exchange](hdf5-nexus-and-data-exchange.md)
- [Post-processed volume (data level D3)](../../data-levels/D3-post-processed-volume.md)
- [Reconstructed volume (data level D2)](../../data-levels/D2-reconstructed-volume.md)
- [Segmentation (stage J)](../../stages/J-segmentation.md)
- [TIFF stacks, BigTIFF and OME-TIFF](tiff-stacks.md)
<!-- referenced-by:end -->
