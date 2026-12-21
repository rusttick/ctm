[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › Compression codecs inside CT formats

# Compression codecs inside CT formats

A [codec](../../glossary/c.md#codec) is the compression method a container applies to each block or chunk of data; HDF5, Zarr, TIFF, DICOM and the header formats all name one per data set.
For measurement data the question is whether the codec is [lossless](../../glossary/l.md#lossless-compression), whether its description is open, and whether a reader decades later can still decode it.

## In brief

- [DEFLATE](../../glossary/d.md#deflate), [Zstandard](../../glossary/z.md#zstandard) and [LZ4](../../glossary/l.md#lz4) are lossless general-purpose formats with open descriptions; the record found no statement restricting their use.
- [Blosc](../../glossary/b.md#blosc) is a meta-compressor: it splits a chunk into blocks, applies filters such as byte [shuffle](../../glossary/s.md#shuffle-filter), and passes each block to an inner codec.
- An HDF5 file stores only a numeric filter id; a registry maps ids to codecs, several of which are [lossy](../../glossary/l.md#lossy-compression) and whose licences range from BSD to proprietary.
- DICOM lists JPEG, JPEG-LS, JPEG 2000, JPEG XL, deflate and video codecs as [transfer syntaxes](../../glossary/t.md#transfer-syntax), and leaves the acceptability of lossy compression out of scope.
- One thesis argues that CT [projections](../../glossary/p.md#projection) must be stored losslessly, because any loss propagates into the reconstruction.
- No source gives metrology guidance on acceptable error bounds for lossy compression.

## The general-purpose lossless formats

- DEFLATE, defined in RFC 1951, is the bit stream inside zlib, gzip, PNG, ZIP, TIFF deflate compression, the HDF5 deflate filter, netCDF-4, the Zarr zlib and gzip codecs, NRRD "gzip", [MetaImage](../../glossary/m.md#metaimage) and VTK compressed data, and DICOM's deflated transfer syntaxes [RFC 1951](../../sources/d/deflate-compressed-data-format_deutsch_1996.md).
  - A stream is a series of blocks: stored (up to 65,535 bytes), or compressed with fixed or dynamic Huffman codes.
  - The content mixes literal bytes and back-references of length 3–258 at distances up to 32 KiB.
  - It has no container and no checksum; the RFC recommends an integrity check in the carrying format, since corruption tends to spread.
  - Worst-case expansion is about 0.015 % for large inputs; the RFC states that the format can be implemented and used freely.
- Zstandard, described in RFC 8878 (informational), is a lossless format specified independently of any library [RFC 8878](../../sources/z/zstandard-compression-rfc8878_collet_2021.md).
  - Data are independent frames, each with an optional 32-bit content [checksum](../../glossary/c.md#checksum), plus skippable frames for user [metadata](../../glossary/m.md#metadata).
  - Decoders are recommended to support windows of at least 8 MB for interoperability.
- LZ4 is defined by two short documents, a block format and a frame format [LZ4 format description](../../sources/l/lz4-frame-format_collet_2020.md).
  - Blocks are literals plus match copies, with no entropy coder; frames add a descriptor, optional block and content checksums, and skippable frames.
  - Maximum block size is 64 KB to 4 MB; random access inside a frame is explicitly not a goal; a legacy frame format is not to be used by new compressors.

## Blosc and filters

- The Blosc and Blosc2 format descriptions give the byte layout of each chunk [Blosc2 format description](../../sources/b/blosc2-chunk-format_blosc_2026.md):
  - a 16-byte header (versions, flags, type size, uncompressed size, block size, compressed size), extended in Blosc2 by a six-slot filter pipeline and a codec id;
  - filters: byte shuffle, bit shuffle, delta, and truncate-precision, which is a lossy step;
  - inner codecs: BloscLZ, LZ4 and LZ4HC, zlib, Zstandard, or user-defined;
  - a contiguous frame holds many chunks, an offsets index and user metadata; non-msgpack integers are little-endian.
- [OME-Zarr](../../glossary/o.md#ome-zarr) names gzip and Blosc as chunk codecs [Moore et al. 2023](../../sources/o/ome-zarr-cloud-optimized_moore_2023.md), and Zarr version 2's example uses a delta filter with Blosc and LZ4 [Zarr v2 specification](../../sources/z/zarr-v2-storage-specification_zarr_2016.md).

## Codecs as named by each container

- HDF5: each dataset's [filter pipeline](../../glossary/f.md#filter-pipeline) lists filter ids and parameters; a reader needs a plug-in for every id [HDF5 filter registry](../../sources/h/hdf5-registered-filter-plugins_hdfgroup_2026.md).
  - Ids 0–255 are predefined by the library (for example deflate, shuffle, Fletcher-32, n-bit, scale-offset); 256–511 are for testing; 512–32,767 are assigned to third parties; 32,768–65,535 are private.
  - Registered ids met for images and volumes include Blosc (32001), LZ4 (32004), bitshuffle (32008), JPEG-LS (32012), zfp (32013), Zstandard (32015), SZ3 (32024), Blosc2 (32026) and JPEG 2000 (32031).
  - Several are lossy or quantising: zfp, SZ, SZ3, SPERR, BitGroom, BitRound, FFMPEG and JPEG.
  - Licences range from BSD, MIT and GPL to at least one proprietary end-user licence, so each codec's licence has to be checked; the registry gives no guarantee.
- Zarr version 3 runs an ordered codec chain with exactly one array-to-bytes step [Zarr v3 specification](../../sources/z/zarr-v3-core-specification_zarr_2023.md); version 2 refers codec ids to an outside registry.
- N5 lists raw, gzip, zlib, bzip2, xz and lz4, with Blosc and Zstandard as add-ons [N5 specification](../../sources/n/n5-specification_saalfeld_2026.md).
- DICOM compresses through encapsulated transfer syntaxes: lossless and lossy JPEG, RLE, JPEG-LS, JPEG 2000, High-Throughput JPEG 2000, JPEG XL, deflated image frames, MPEG-2, H.264 and H.265 [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).
  - DICOM leaves the clinical acceptability of lossy compression out of scope.
- FITS has a tiled compression convention: tiles compressed separately, floats optionally quantised with dithering, with Rice, gzip and other methods listed [FITS 4.0](../../sources/f/fits-standard-4-0_iau_2018.md).
- NRRD encodings are raw, ASCII, hex, gzip and bzip2 [NRRD definition (Kindlmann)](../../sources/n/nrrd-format-definition_kindlmann_2005.md); ImageJ reads lossless compressed TIFF [Ferreira & Rasband 2012](../../sources/i/imagej-user-guide_ferreira_2012.md).

## Lossless and lossy compression of CT data

- A Brazilian master's thesis argues that [sinograms](../../glossary/s.md#sinogram) must be stored losslessly, because any loss propagates into the reconstruction [Sanches 2001](../../sources/l/lossless-compression-ct-projections-wavelet_sanches_2001.md).
  - It tested reversible integer wavelet transforms followed by arithmetic or Huffman coding on ten 16-bit sinograms from a laboratory tomograph (for example 768 detector columns × 90 angles).
  - As reported, the S+P transform gave the lowest coefficient entropy on all ten (mean 5.56 bits per pixel, against 5.63–6.19 for the other transforms; raw first-order entropy 6.19–7.13 bits).
  - Mean compressed sizes: 96,691 bytes (S+P with arithmetic coding) and 96,954 (with Huffman), against 120,820 for gzip.
  - Stated limits: ten images and a single scanner.
- A natural-history CT handbook keeps reconstructed slices uncompressed and uses 8-bit or lossy formats only for sharing [Keklikoglou et al. 2019](../../sources/m/micro-ct-natural-history-best-practice_keklikoglou_2019.md).
- The Library of Congress prefers uncompressed or lossless still images and lossless datasets [LoC Recommended Formats Statement 2025–26](../../sources/r/recommended-formats-statement_loc_2025.md).
- No source in any language was found on acceptable error bounds for lossy compression of CT measurement data; a 2018 paper on compressing micro-CT data could not be fetched.

## Open status of the codec descriptions

- The record took in open format descriptions that carry no restriction statement: DEFLATE, Zstandard, LZ4 and Blosc2.
- The JPEG 2000 family texts were not opened, because their intellectual-property front matter could not be checked.
- Some format and codec texts were left out under the project's IP rules; later readers are asked to check any TIFF or HDF5 compression documentation the same way.

## Open-source tools

- [hdf5plugin](../../software/hdf5plugin.md) (MIT for its own code) bundles HDF5 filters for Bitshuffle, Blosc, Blosc2, BZip2, LZ4, ZFP, HTJ2K, SPERR, SZ, SZ3, Zstd and others; each bundled filter keeps its own licence.
  Lossy among them: ZFP, SZ, SZ3 and SPERR.
- [numcodecs](../../software/numcodecs.md) (MIT; bundled c-blosc under its own licence) supplies Blosc, Zstd, LZ4, zlib, gzip, bz2, LZMA, shuffle, delta, bit-round, quantise and ZFP codecs for Zarr.

## Gaps and open questions

- Acceptable error bounds for lossy compression of CT measurement data: none found.
- Codec licences in the HDF5 registry vary and must be checked one by one.
- Whether codec and library versions need to be recorded for [reproducibility](../../glossary/r.md#reproducibility) is taken up on [Reproducibility and archival](../reproducibility-and-archival/README.md).

## See also

- [Chunked array stores: Zarr, OME-Zarr and N5](chunked-array-stores.md) and [HDF5, NeXus and Data Exchange](hdf5-nexus-and-data-exchange.md) — the containers that apply these codecs per chunk.
- [Archiving CT data](ct-data-archival.md) — lossless preference and integrity checks in archival guidance.
- [DICONDE and DICOM](diconde-and-dicom.md) — the transfer syntax that names a DICOM file's codec.

## Sources

- [Blosc Development Team 2026](../../sources/b/blosc2-chunk-format_blosc_2026.md) — Blosc/Blosc2 Chunk Format (README_CHUNK_FORMAT.rst) and Blosc2 Contiguous Frame Format (README_CFRAME_FORMAT.rst). c-blosc2 repository, main branch, read 2026-11-09
- [Collet & Kucherawy 2021](../../sources/z/zstandard-compression-rfc8878_collet_2021.md) — Zstandard Compression and the 'application/zstd' Media Type
- [Collet 2013](../../sources/l/lz4-frame-format_collet_2020.md) — LZ4 Frame Format Description (version 1.6.5) and LZ4 Block Format Description (revised 2026-10-26)
- [Deutsch 1996](../../sources/d/deflate-compressed-data-format_deutsch_1996.md) — DEFLATE Compressed Data Format Specification version 1.3
- [Ferreira & Rasband 2012](../../sources/i/imagej-user-guide_ferreira_2012.md) — ImageJ User Guide — IJ 1.46r
- [hdf5plugin](../../software/hdf5plugin.md)
- [IAU FITS Working Group 2016](../../sources/f/fits-standard-4-0_iau_2018.md) — Definition of the Flexible Image Transport System (FITS), The FITS Standard, Version 4.0 (updated 2016-07-22; language-edited 2018-08-13)
- [Keklikoglou et al. 2019](../../sources/m/micro-ct-natural-history-best-practice_keklikoglou_2019.md) — Micro-computed tomography for natural history specimens: a handbook of best practice protocols
- [Kindlmann, NRRD format definition](../../sources/n/nrrd-format-definition_kindlmann_2005.md) — Kindlmann, G. (Teem project) (n.d., text states it covers the format as supported by Teem 1.9 and later; format versions NRRD0001–NRRD0005). Definition of NRRD 
- [Library of Congress 2025d](../../sources/r/recommended-formats-statement_loc_2025.md) — Recommended Formats Statement 2025–2026
- [Miles et al. 2023](../../sources/z/zarr-v3-core-specification_zarr_2023.md) — Zarr core specification, version 3
- [Moore et al. 2023](../../sources/o/ome-zarr-cloud-optimized_moore_2023.md) — OME-Zarr: a cloud-optimized bioimaging file format with international community support
- [NEMA 2026](../../sources/d/dicom-ps3_nema_2026.md) — DICOM PS3 2026d — Digital Imaging and Communications in Medicine, Parts 1–22 (notably PS3.3 Information Object Definitions, PS3.5 Data Structures and Encoding, PS3.6 …
- [numcodecs](../../software/numcodecs.md)
- [Saalfeld 2017](../../sources/n/n5-specification_saalfeld_2026.md) — N5 — file-system specification version 4.0.0 (README of the N5 API repository)
- [Sanches 2001](../../sources/l/lossless-compression-ct-projections-wavelet_sanches_2001.md) — Compressão sem perdas de projeções de tomografia computadorizada usando a transformada Wavelet [Lossless compression of computed tomography projections using the wavelet …
- [The HDF Group 2026b](../../sources/h/hdf5-registered-filter-plugins_hdfgroup_2026.md) — Registered HDF5 Filter Plugins
- [Zarr Developers 2016](../../sources/z/zarr-v2-storage-specification_zarr_2016.md) — Zarr Storage Specification Version 2 (status: superseded by v3)

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 topic 8 and open question on lossy compression; L2 topics 8 and 9 (codecs), IP notes
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-04 (codecs and IP status); § 3.4; § 3.9; § 5.1 track T09 and T10 items
- [AREAS.md](../../../AREAS.md) — scope additions from B2 and B4 for P0-04

<!-- referenced-by:start -->
## Referenced by

- [Archiving CT data](ct-data-archival.md)
- [Assessing file formats for archiving](../reproducibility-and-archival/archival-format-assessment.md)
- [Chunked array stores: Zarr, OME-Zarr and N5](chunked-array-stores.md)
- [CT data formats and metadata](README.md)
- [DICONDE and DICOM](diconde-and-dicom.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: Z](../../glossary/z.md)
- [HDF5, NeXus and Data Exchange](hdf5-nexus-and-data-exchange.md)
- [Known inconsistencies in the research record](../../about/record-inconsistencies.md)
- [RAW volumes and volume headers](raw-and-volume-headers.md)
- [Reproducibility and archival](../reproducibility-and-archival/README.md)
<!-- referenced-by:end -->
