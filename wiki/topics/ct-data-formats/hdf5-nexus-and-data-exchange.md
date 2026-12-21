[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › HDF5, NeXus and Data Exchange

# HDF5, NeXus and Data Exchange

[HDF5](../../glossary/h.md#hdf5) is a binary [container format](../../glossary/c.md#container-format) that holds many named arrays and their attributes in one file; [NeXus](../../glossary/n.md#nexus) and [Data Exchange](../../glossary/d.md#data-exchange) are agreements on which arrays and attributes a tomography file should contain.
Large X-ray facilities and several reconstruction tools use them for [projection](../../glossary/p.md#projection) stacks and volumes, so they show how raw CT data and its processing history can be kept together.

## In brief

- HDF5 stores groups, datasets and attributes; datasets can be split into [chunks](../../glossary/c.md#chunk) and passed through a [filter pipeline](../../glossary/f.md#filter-pipeline) for compression.
- NeXus adds a group hierarchy, optional named fields ("base classes") and per-technique required content ("application definitions").
- The [NXtomo](../../glossary/n.md#nxtomo) definition fixes the minimum content of a raw tomography file ([D0 (raw projections)](../../data-levels/D0-raw-projections.md)); NXtomoproc does the same for a [reconstructed volume](../../glossary/r.md#reconstructed-volume) ([D2 (reconstructed volume)](../../data-levels/D2-reconstructed-volume.md)).
- No NeXus definition exists for laboratory cone-beam CT: NXtomo requires no [source-to-detector distance](../../glossary/s.md#source-to-detector-distance), [tube voltage](../../glossary/t.md#tube-voltage) or filtration.
- Data Exchange is a simpler HDF5 layout with projections, dark and flat fields, angles, mandatory units and a [provenance](../../glossary/p.md#provenance) table.
- NeXus files written at different stations still differed, so one facility converts everything to NXtomo before reconstruction.
- netCDF-4 files are HDF5 files that use only a subset of HDF5.

## The HDF5 container

- The HDF5 file format specification defines the bytes on disk [HDF5 format specification](../../sources/h/hdf5-file-format-specification-4_hdfgroup_2026.md):
  - users see a directed graph of groups, datasets and committed datatypes;
  - on disk there is a superblock (found at offset 0, 512, 1024 and further doublings), object headers, B-trees, heaps and free-space records;
  - all [metadata](../../glossary/m.md#metadata) fields are little-endian, and all metadata [checksums](../../glossary/c.md#checksum) use Jenkins' lookup3;
  - a dataset's object header holds messages for its datatype, its shape, its layout (contiguous, chunked or virtual) and its filter pipeline.
- Library 1.10 added the [virtual dataset](../../glossary/v.md#virtual-dataset) layout; library 2.0 added a complex-number datatype.
- The specification describes low-level objects only; their meaning is left to the HDF5 user guide and to [schemas](../../glossary/s.md#schema) built on top.
- Filters are identified in the file only by a number; what those numbers mean is on [Compression codecs inside CT formats](compression-codecs.md).

## NeXus

- NeXus is a data exchange and archival format for neutron, X-ray and muon experiments, built on HDF5 and governed by an international committee [Könnecke et al. 2015](../../sources/n/nexus-data-format_koennecke_2015.md).
  - Each scan or run is an NXentry; NXinstrument holds one group per beamline component; NXsample, NXmonitor and NXdata follow.
  - Base classes are dictionaries of named fields, all optional; application definitions fix the minimum content for one technique.
  - Definitions are written in an XML-based language (NXDL) and files can be validated against them.
  - Processed files carry NXprocess groups recording program, version, date and parameters.
  - Component positions are stored as ordered chains of translations and rotations, since such transformations do not commute.
  - The HDF4 and XML back-ends and the NeXus API are frozen; HDF5 alone is recommended.
- The base classes include fields usable for a laboratory tube, filters and detectors; they are listed on [Acquisition metadata for CT metrology](ct-acquisition-metadata.md) [NeXus base classes](../../sources/n/nexus-base-classes_niac_2026.md).

### NXtomo and NXtomoproc

- NXtomo fixes the minimum content of a raw tomography file [NXtomo definition](../../sources/n/nxtomo-application-definition_niac_2026.md):
  - a detector frame stack [nFrames, xSize, ySize] with a per-frame "image_key": 0 projection, 1 [flat field](../../glossary/f.md#flat-field-correction), 2 [dark field](../../glossary/d.md#dark-field), 3 invalid;
  - a required rotation angle per frame, and optional sample translations;
  - optional detector pixel size, detector–sample distance and the pixel position of the rotation axis;
  - an optional monitor with per-frame counts for beam-fluctuation correction.
- The definition assumes the rotation axis lies along one detector pixel direction, and leaves other orientations open.
- It requires no source-to-detector distance, magnification, cone-beam geometry, tube voltage or filtration; it comes from parallel-beam practice.
- NXtomoproc fixes the minimum content of a reconstructed volume: source, sample, an NXprocess "reconstruction" with program, version, date, parameters and the raw file it came from.
  The 3D array needs transform, offset and scaling attributes and x, y, z axis arrays with units.
- The definitions repository, at a commit of 2026-10-29, holds no application or contributed definition for laboratory cone-beam CT [NXtomo definition](../../sources/n/nxtomo-application-definition_niac_2026.md).
  - Nearest are a phase-contrast tomography definition and a single-crystal base definition.
  - Contributed definitions describe solids by constructive solid geometry and quadric surfaces; the record notes this as a possible way to attach nominal geometry, not read further.

### Why NeXus alone did not unify files

- At one [synchrotron](../../glossary/s.md#synchrotron) facility, stations wrote slightly different files that all complied with NeXus, so every reader needed its own extraction code [Payno et al. 2022](../../sources/n/nxtomo-esrf-tomography-processing_payno_2022.md).
  - The stated reason: NeXus fixes conventions but not which fields must exist.
  - The answer was to convert all tomography data into NXtomo, which names the required fields, before reconstruction.
- The converter, [NXtomomill](../../software/nxtomomill.md) (MIT), reads the facility's legacy format, the Data Exchange layout, and any layout described in a user "description file".
  - It builds its output from HDF5 virtual datasets, so converting does not copy the [raw data](../../glossary/r.md#raw-data).

## Data Exchange

- Data Exchange is a deliberately simple HDF5 layout that describes the technique rather than the instrument and tracks analysis provenance [De Carlo et al. 2014](../../sources/s/scientific-data-exchange-hdf5_decarlo_2014.md).
  - The mandatory "exchange" group holds the primary data; an "implements" string lists the groups present.
  - Optional groups hold static instrument and sample information and a provenance table.
  - Every variable must state its unit as a UDUNITS string.
- For full-field tomography the raw file holds projections, dark fields, white (flat) fields and an angle array.
  - Dark and white frames carry their own angle arrays, because they may be taken before, during or after the scan.
  - The default array order is (angle, detector row, detector column).
- The provenance table records each step (copy, normalisation, reconstruction, export) with status and a link to its parameters, so a workflow can be re-run.
- The online reference (version 0.6) adds optional per-angle data shifts and a detector orientation matrix; source-to-object and [object-to-detector distances](../../glossary/o.md#object-to-detector-distance) for [cone beam](../../glossary/c.md#cone-beam) are not required.
- The authors report I/O gains of up to 57 % in one case for reconstruction pipelines reading Data Exchange files instead of single TIFF files at a synchrotron beamline.
  Intermediate chunk sizes performed best in their tests.
- The same authors' public repository converts equally spaced angular scans into one Data Exchange file each; see [Archiving CT data](ct-data-archival.md) [De Carlo et al. 2018](../../sources/t/tomobank-tomographic-data-repository_decarlo_2018.md).

## netCDF-4

- A Library of Congress assessment describes netCDF-4 as a self-describing, machine-independent array format whose storage layer is HDF5 [Library of Congress 2012](../../sources/l/loc-netcdf-4-format-description_loc_2012.md).
  - A netCDF-4 file is a valid HDF5 file, but it uses only a subset of HDF5, so many HDF5 files are not netCDF-4 files.
  - It adds groups, several unlimited dimensions, per-variable compression and chunking, and either byte order; a "classic model" subtype restricts the data model.
  - Community conventions (such as CF) are layered on top.
- The research judged the netCDF conventions off-domain and left them as a lead.

## Other HDF5 uses

- VTK's newer format maps its image data model onto HDF5; see [RAW volumes and volume headers](raw-and-volume-headers.md) [VTK file formats](../../sources/v/vtk-file-formats_vtk_2026.md).
- [CIL](../../software/cil.md) (Apache-2.0) reads and writes NeXus files with geometry attached [Jørgensen et al. 2021a](../../sources/c/core-imaging-library-part1_jorgensen_2021.md).
- A German NDT committee paper names HDF5 as an open alternative to [DICONDE](../../glossary/d.md#diconde) with less standardised information models [Vrana & DGZfP Subcommittee Interfaces 2020](../../sources/n/nde-4-0-digital-twin-interfaces_vrana_2020.md).
- A natural-history CT handbook describes HDF5 as flexible but needing expertise [Keklikoglou et al. 2019](../../sources/m/micro-ct-natural-history-best-practice_keklikoglou_2019.md).

## Gaps and open questions

- No NeXus definition for laboratory cone-beam CT exists; the required content for such data is open.
- NXtomo cannot yet [express](../../glossary/e.md#express) a rotation axis that does not lie along a detector pixel direction.
- No container standard in the record requires cone-beam distances or per-projection geometry vectors; see [Describing projection geometry in files](projection-geometry-conventions.md).

## See also

- [Acquisition metadata for CT metrology](ct-acquisition-metadata.md) — the NeXus base-class fields for source, filters and detector.
- [Compression codecs inside CT formats](compression-codecs.md) — the HDF5 filter registry and its codecs.
- [Raw data and data levels in CT files](raw-data-and-data-levels.md) — dark and flat fields kept with projections.
- [Chunked array stores: Zarr, OME-Zarr and N5](chunked-array-stores.md) — Zarr and N5, the chunked alternatives.

## Sources

- [CIL](../../software/cil.md)
- [De Carlo et al. 2014](../../sources/s/scientific-data-exchange-hdf5_decarlo_2014.md) — Scientific data exchange: a schema for HDF5-based storage of raw and analyzed data
- [De Carlo et al. 2018](../../sources/t/tomobank-tomographic-data-repository_decarlo_2018.md) — TomoBank: a tomographic data repository for computational x-ray science
- [Jørgensen et al. 2021a](../../sources/c/core-imaging-library-part1_jorgensen_2021.md) — Core Imaging Library — Part I: a versatile Python framework for tomographic imaging
- [Keklikoglou et al. 2019](../../sources/m/micro-ct-natural-history-best-practice_keklikoglou_2019.md) — Micro-computed tomography for natural history specimens: a handbook of best practice protocols
- [Könnecke et al. 2015](../../sources/n/nexus-data-format_koennecke_2015.md) — The NeXus data format
- [Library of Congress 2012](../../sources/l/loc-netcdf-4-format-description_loc_2012.md) — NetCDF-4 (Network Common Data Form, version 4)
- [NeXus International Advisory Committee 2026a](../../sources/n/nexus-base-classes_niac_2026.md) — NeXus base classes NXsource, NXattenuator, NXfilter, NXdetector, NXtransformations
- [NeXus International Advisory Committee 2026b](../../sources/n/nxtomo-application-definition_niac_2026.md) — NXtomo (X-ray or neutron tomography raw data) and NXtomoproc (tomography reconstruction result) application definitions
- [NXtomomill](../../software/nxtomomill.md)
- [Payno et al. 2022](../../sources/n/nxtomo-esrf-tomography-processing_payno_2022.md) — Overcoming the data processing challenges of unifying tomography techniques at ESRF. J. Phys.: Conf
- [The HDF Group 2026a](../../sources/h/hdf5-file-format-specification-4_hdfgroup_2026.md) — HDF5 File Format Specification Version 4.0 (for HDF5 library 2.0; earlier versions 1.0–3.0 cover library 1.x)
- [Vrana & DGZfP Subcommittee Interfaces 2020](../../sources/n/nde-4-0-digital-twin-interfaces_vrana_2020.md) — NDE 4.0: The Fourth Revolution in Non-Destructive Evaluation: Digital Twin, Semantics, Interfaces, Networking, Feedback, New Markets and Integration into the Industrial …
- [VTK Developers 2026](../../sources/v/vtk-file-formats_vtk_2026.md) — VTK File Formats: Simple Legacy Formats; XML File Formats; VTKHDF File Format specification

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 topic 2; L2 topics 2 and 8 (containers); gaps and Phase 2 hand-offs
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-04; § 3.4; § 3.8 (NXprocess provenance); § 4 track T08, T10

<!-- referenced-by:start -->
## Referenced by

- [Acquisition metadata for CT metrology](ct-acquisition-metadata.md)
- [Chunked array stores: Zarr, OME-Zarr and N5](chunked-array-stores.md)
- [Compression codecs inside CT formats](compression-codecs.md)
- [Corrected projections (data level D1)](../../data-levels/D1-corrected-projections.md)
- [CT data formats and metadata](README.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: H](../../glossary/h.md)
- [Glossary: N](../../glossary/n.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: V](../../glossary/v.md)
- [Provenance models](../reproducibility-and-archival/provenance-models.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Raw projections (data level D0)](../../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../../data-levels/D2-reconstructed-volume.md)
<!-- referenced-by:end -->
