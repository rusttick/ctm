# P0-04 sources — CT volume and projection data formats and metadata

### astm-e2339-diconde_astm_2021
- cite: ASTM E2339-21 Standard Practice for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE) (approved 2021-12-01, status: current; earlier editions -04, -06, -08, -15)
- copyright: PW
- scope: Per public catalogue summaries: the base DICONDE practice; defines NDE-specific information object definitions (IODs) that, used together with the DICOM standard (NEMA PS3) and one method-specific DICONDE practice, give a common way to describe, transfer and archive NDE image and signal data so that it can be displayed on any conforming system regardless of modality or vendor.
  The catalogue text states it is not a complete implementation description, conformance test or system-feature specification.
- governs: container and metadata structure for NDE image data exchange and archiving (component/part, inspection-study, series and equipment information mapped onto the DICOM information model).
- related: method-specific DICONDE practices E2767 (X-ray CT), E2699 (digital radiography), E2738 (computed radiography), E2663 (ultrasonic), E2934 (eddy current); E3147 (interoperability evaluation); E3169 (implementation guide); NEMA DICOM PS3 (dicom-ps3_nema_2026).
- source-of-info: https://standards.nimonik.com/products/astm/e2339/ (page read); https://standards.iteh.ai/catalog/standards/astm/7cf389d5-91cc-4690-ad39-4f919ccfa4ba/astm-e2339-21 (search result only)
- purchase: ASTM via resellers, USD 76 (PDF, nimonik listing), checked 2026-11-08.
- note: the ASTM web store states that use of AI on ASTM standards and related IP is prohibited; any copy bought is for human reading only (§ 4.4).

### astm-e2767-diconde-ct_astm_2024
- cite: ASTM E2767-24e1 Standard Practice for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE) for X-ray Computed Tomography (CT) Test Methods (status: current; earlier editions -10, -11, -13, -13(2018), -21)
- copyright: PW
- scope: Per public catalogue summaries: extends E2339 with information object definitions, information modules and a data dictionary specific to X-ray CT test methods, so CT technique parameters and results can be stored, transferred and displayed on conforming devices; aimed at people who create, transfer and store tomographic NDE data.
  Whether and how it carries scan geometry, reconstruction parameters, spectrum and filtration is not visible from the public pages.
- governs: storage and exchange of CT projection and reconstructed image data with technique metadata.
- related: E2339; DICOM PS3; E2699 and E2738 (radiographic modalities).
- source-of-info: https://store.astm.org/e2767-24.html (catalogue facts only); https://standards.nimonik.com/products/astm/e2767/
- purchase: ASTM store USD 96, 11 pages, doi:10.1520/E2767-24, committee E07.11, checked 2026-11-08.
- note: same ASTM AI-use notice as astm-e2339-diconde_astm_2021.

### astm-e2699-diconde-dr_astm_2023
- cite: ASTM E2699-23 Standard Practice for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE) for Digital Radiographic (DR) Test Methods (first issued 2010; status: current per reseller listing)
- copyright: PW
- scope: Per public catalogue summaries: information modules that, with E2339 and DICOM, organise digital X-ray (flat-panel and similar detector) test parameters and results; relevant to single radiographs and therefore to CT projection images held as DR objects.
- governs: metadata and structure of digital radiographs (projections).
- related: E2339; E2767; E2738.
- source-of-info: https://shop.standards.ie/en-ie/standards/astm-e-2699-2023-158744_saig_astm_astm_3314051/ ; https://standards.nimonik.com/products/astm/e2699/ (search results only)
- purchase: price not checked; ASTM via resellers.

### astm-e2738-diconde-cr_astm
- cite: ASTM E2738 Standard Practice for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE) for Computed Radiography (CR) Test Methods (first issued 2009; current edition year not confirmed)
- copyright: PW
- scope: Per search-result catalogue summaries: the CR (imaging-plate) counterpart of E2699; listed for completeness of the DICONDE family because radiographic metadata modules are shared with CT practice.
- related: E2339; E2699.
- source-of-info: WebSearch catalogue snippets 2026-11-08 (no catalogue page read)
- purchase: unknown

### astm-e3147-diconde-interoperability_astm_2025
- cite: ASTM E3147-25 Standard Practice for Evaluating DICONDE Interoperability of Nondestructive Testing and Inspection Systems (title as given in catalogue snippets; edition per reseller listing)
- copyright: PW
- scope: Per catalogue snippets: defines how far two or more DICONDE-compliant applications can exchange and interpret each other's data, and gives a verification and validation means between acquisition systems; E2339 refers to it for demonstrating conformance.
- governs: conformance and interoperability testing of DICONDE files.
- related: E2339; E3169.
- source-of-info: WebSearch catalogue snippets; https://standards.nimonik.com/products/astm/e2339/ (reference to E3147)
- purchase: unknown

### astm-e3169-diconde-guide_astm
- cite: ASTM E3169 Standard Guide for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE) (E3169-18; a 2026 edition is listed by DIN Media; status of each not confirmed)
- copyright: PW
- scope: Per catalogue snippets: entry-point guide to the set of DICONDE method and interoperability standards maintained by ASTM E07.11.
- related: E2339, E2663, E2699, E2738, E2767, E2934, E3147.
- source-of-info: https://www.dinmedia.de/en/standard/astm-e-3169/402405369 (listing seen in search results only)
- purchase: unknown

### dicom-ps3_nema_2026
- cite: NEMA (2026). DICOM PS3 2026d — Digital Imaging and Communications in Medicine, Parts 1–22 (notably PS3.3 Information Object Definitions, PS3.5 Data Structures and Encoding, PS3.6 Data Dictionary, PS3.10 Media Storage and File Format, PS3.16 Content Mapping Resource). National Electrical Manufacturers Association, Rosslyn VA. https://dicom.nema.org/medical/dicom/current/
- lang: en
- type: standard
- tier: T1
- copyright: FR (Copyright NEMA; free to read online; front matter is a liability disclaimer only, no use restriction found)
- read-copy: https://dicom.nema.org/medical/dicom/current/output/chtml/part03/ sections C.8.2 (CT modules), C.7.6.2 (Image Plane), C.8.7.10 (X-Ray Filtration), C.8.21.3 (X-Ray 3D Acquisition); saved as library/dicom-ps3_nema_2026.<section>.html
- found: 2026-11-08 referenced as the base of DICONDE by astm-e2339-diconde_astm_2021
- areas: P0-04, P0-08
- summary: The medical imaging data standard on which DICONDE is built: a tagged attribute model (group, element, value representation, type 1/1C/2/3 requiredness) organised into information object definitions (IODs) made of modules and macros, with a file format (PS3.10) and network services.
  Medical content is out of scope; the encoding and the CT and X-ray acquisition modules are recorded because DICONDE reuses them and they show which acquisition metadata a mature format carries.
  The CT Image module carries tube voltage (KVP), tube current and exposure time, generator power, focal spot(s), filter type, source-to-detector and source-to-isocentre distances, data collection and reconstruction diameters, convolution kernel, rotation direction, spiral pitch and collimation, plus Rescale Slope/Intercept with a Rescale Type that defaults to Hounsfield units for non-multi-energy images.
  The X-Ray Filtration macro carries filter material (coded terms in PS3.16 Annex P), minimum and maximum filter thickness in mm and beam path length in the filter.
  The Image Plane module defines voxel geometry: Pixel Spacing (row, column, mm), Image Position and Image Orientation (direction cosines) in a patient-based coordinate system that replaced an earlier, ambiguous equipment-based one; Spacing Between Slices is centre-to-centre.
  The X-Ray 3D Acquisition module (cone-beam 3D from projection series) links reconstructions to the projection acquisitions that produced them and records positioner scan arc, start angle and increment, and the detector field of view offset in detector pixels.
  Multi-energy CT has its own acquisition sequence and detector macros (energy windows, monoenergetic equivalents).
- concepts: IOD, module, macro, attribute tag, value representation (VR), attribute type (1, 1C, 2, 3), SOP class, multi-frame (Enhanced CT, X-Ray 3D), transfer syntax, patient-based coordinate system, direction cosines, Rescale Slope/Intercept, Rescale Type, Hounsfield unit, coded terminology (PS3.16 context groups)
- inputs/outputs: per-image or multi-frame pixel data plus attribute header; projection (DX, XA) and reconstructed (CT, Enhanced CT, X-Ray 3D) objects
- stated-limitations: patient-based coordinate system and patient-centric information model; industrial adaptation is left to DICONDE (ASTM E2339 family).
- snowball-addendum (2026-11-09): further sections read (saved as library/dicom-ps3_nema_2026.part03_sect_C.8.15.3*.html, part03_sect_C.8.11.4, part10_chapter_7, part16_sect_CID_10006):
  Enhanced CT (PS3.3 C.8.15.3) moves acquisition metadata into per-frame or shared functional-group macros, so each frame of one multi-frame object can carry its own values:
  CT Acquisition Type (acquisition type, tube angle, constant-volume flag), CT Acquisition Details (rotation direction, revolution time, collimation widths, gantry/detector tilt, data collection diameter),
  CT Geometry (distance source to detector, distance source to data collection centre, per X-ray path index), CT Reconstruction (algorithm, kernel, reconstruction diameter and field of view, reconstruction pixel spacing, reconstruction angle, image filter),
  CT Exposure (exposure time, tube current, mAs, modulation type, dose indices), CT X-Ray Details (kVp, focal spots, filter type and filter material, energy weighting factor), CT Pixel Value Transformation (rescale slope, intercept and type per frame).
  DX Detector module (C.8.11.4) separates three spacings: Imager Pixel Spacing (centre-to-centre at the front plane of the detector housing, i.e. not corrected for magnification), Detector Element Physical Size and Detector Element Spacing (which differ when there are insensitive gaps);
  it also carries detector type, configuration, mode, binning, temperature, sensitivity, active area shape/dimensions/origin, field-of-view origin, rotation and flip relative to the physical detector, and date/time of last calibration and exposures since calibration; it states that tiled multi-panel detectors cannot be described accurately by this model.
  PS3.10 chapter 7 file layout: 128-byte preamble (zeros if unused, not to be relied on), the 4-byte "DICM" prefix, then group 0002 File Meta Information (group length, version, media storage SOP class and instance UIDs, transfer syntax UID, implementation class UID and version name, source/sending/receiving AE titles); explicit-VR transfer syntaxes recommended.
  PS3.16 CID 10006 X-Ray Filter Material (extensible, version 20190817): molybdenum, aluminium, copper, rhodium, niobium, europium, lead, tantalum, silver, tin, coded with SNOMED CT concept ids (SNOMED CT is a separately licensed terminology; only the code meanings are recorded here); industrial filter materials such as brass or stainless steel are not in the list.
  PS3.5 § 8.2 and Annex A.4 (table of contents and § 8.2 read; library/dicom-ps3_nema_2026.part05_sect_8.2.html): native pixel data (32-bit length field limits size; float and double-float pixel data elements exist), and encapsulated compressed transfer syntaxes named for JPEG (lossless and lossy), RLE, JPEG-LS, JPEG 2000, High-Throughput JPEG 2000, JPEG XL, deflated image frame, MPEG-2, H.264 and H.265 video; DICOM leaves the clinical acceptability of lossy compression out of scope. Codec texts were not read here (see the codec entries and excluded.md).
- follow-up: PS3.5 transfer syntaxes and the compressed-pixel-data encapsulation (codec list; check for restriction statements before reading); ISO 12052 (ISO adoption of DICOM); PS3.3 C.8.21 Enhanced XA/XRF and X-Ray 3D geometry details

### nexus-data-format_koennecke_2015
- cite: Könnecke, M.; Akeroyd, F.A.; Bernstein, H.J.; Brewster, A.S.; Campbell, S.I.; Clausen, B.; Cottrell, S.; Hoffmann, J.U.; Jemian, P.R.; Männicke, D.; Osborn, R.; Peterson, P.F.; Richter, T.; Suzuki, J.; Watts, B.; Wintersberger, E.; Wuttke, J. (2015). The NeXus data format. J. Appl. Cryst. 48(1):301–305. doi:10.1107/S1600576714027575
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-2.0-UK
- read-copy: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=4453170 (publisher version, PMC4453170); journals.iucr.org PDF returned a bot challenge
- found: 2026-11-08 OpenAlex search "NeXus data format"
- areas: P0-04, P0-11
- summary: Describes NeXus, a community data exchange and archival format for neutron, X-ray and muon experiments built on HDF5, governed by the NeXus International Advisory Committee (NIAC).
  NeXus adds to HDF5 a group hierarchy (NXentry per scan or run, NXinstrument with one group per beamline component, NXsample, NXmonitor, NXdata for default plotting via links), a dictionary of named fields organised as "base classes" (all fields optional), and "application definitions" that fix the minimum required content for a technique (tomographic reconstruction is named as an example of processed-data use).
  Definitions are written in the XML-based NeXus Definition Language (NXDL) and can be validated.
  Processed-data files carry NXprocess groups recording program, version, date and NXparameter input/output parameters.
  Component positions and orientations are stored as ordered chains of translations and rotations from a reference coordinate system (McStas convention, as in CIF), since transformations do not commute.
  Scans use HDF5 unlimited dimensions so the scan axis can grow; HDF4 and XML back-ends and the NeXus API are frozen, HDF5 alone is recommended.
  Source context is large facilities (mostly neutron and synchrotron); the format itself is not source-specific.
- concepts: NeXus, NIAC, HDF5 groups/datasets/attributes/links, NX_class attribute, NXentry, NXinstrument, NXdetector, NXsample, NXdata, NXprocess, NXparameter, NXcollection, NXsubentry, base class, application definition, contributed definition, NXDL, depends_on transformation chains, unlimited dimension
- inputs/outputs: raw detector frames plus instrument metadata; processed data plus processing provenance
- stated-limitations: base classes cannot mark fields as mandatory (only application definitions can); uptake slow where existing pipelines work; some application definitions still awaiting ratification at the time.
- implementations-mentioned: NeXus API (NAPI, frozen); NXvalidate (Java GUI); HDFView; EPICS areaDetector NeXus plug-in; CBFlib
- follow-up: NeXus manual and NXtomo / NXxbase application definitions (nexusformat.org); Könnecke & NIAC 2006 (doi:10.1016/j.physb.2006.06.106)

### ome-ngff-next-generation_moore_2021
- cite: Moore, J.; Allan, C.; Besson, S.; Burel, J.-M.; Diel, E.; Gault, D.; Kozlowski, K.; Lindner, D.; Linkert, M.; Manz, T.; Moore, W.; Pape, C.; Tischer, C.; Swedlow, J.R. (2021). OME-NGFF: a next-generation file format for expanding bioimaging data-access strategies. Nature Methods 18(12):1496–1498. doi:10.1038/s41592-021-01326-w
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (PMC licence tag; publisher line says exclusive licence to Springer Nature)
- read-copy: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=8648559 (PMC8648559)
- found: 2026-11-08 OpenAlex search "OME-Zarr cloud-optimized bioimaging"
- areas: P0-04, P0-11
- summary: Bioimaging paper (domain out of scope; the format discussion is domain-neutral) arguing that OME-TIFF, HDF5 and a chunked cloud-native format (Zarr) together cover most storage needs if they share one metadata model.
  Distinguishes on-the-fly translation of proprietary formats (repeated on every read) from one-time conversion to an open format.
  Introduces OME-NGFF on Zarr: multidimensional, multiresolution ("pyramidal") chunked arrays, derived label images stored with the raw data for provenance.
  Reports a latency benchmark (tifffile, h5py, Zarr-Python via fsspec) of random chunk reads from local disk, HTTP and object storage.
- concepts: next-generation file format (NGFF), OME-NGFF, Zarr, chunking, multiscale pyramid, label image, translation vs conversion, object storage, FAIR data, bioformats2raw, raw2ometiff
- reported-results: authors report that on local storage NGFF chunk access was similar to HDF5 and both well ahead of TIFF; over cloud storage NGFF was at least an order of magnitude faster than HDF5; the 3D TIFF case exceeded memory and failed; many small chunks slow down copying (synthetic 1024^3 × 100 volume, 32^3 chunks).
- stated-limitations: OME-NGFF still in development; chunk-size choice trades read speed against file count and copy time.
- implementations-mentioned: bioformats2raw, raw2ometiff, omero-cli-zarr, ome-zarr-py, napari, MoBIE (Fiji), vizarr/Viv; benchmark code published by the authors
- follow-up: https://ngff.openmicroscopy.org/latest/ (specification); ome-zarr-cloud-optimized_moore_2023

### ome-zarr-cloud-optimized_moore_2023
- cite: Moore, J.; Basurto-Lozada, D.; Besson, S.; et al. (2023). OME-Zarr: a cloud-optimized bioimaging file format with international community support. Histochemistry and Cell Biology 160(3):223–251. doi:10.1007/s00418-023-02209-1
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=10492740 (PMC10492740)
- found: 2026-11-08 OpenAlex search "OME-Zarr cloud-optimized bioimaging"
- areas: P0-04
- summary: Community survey of the OME-Zarr format, its specification process and tool ecosystem (bioimaging domain; recorded for the format).
  OME-Zarr stores N-dimensional chunks with per-chunk compression (e.g. GZIP, Blosc), multiple resolution levels, and a hierarchy of Zarr groups each carrying JSON metadata, so raw, processed and segmented data can sit together with provenance.
  Specification version at the time allowed up to five dimensions (t, c, z, y, x); the announced 0.5 version relaxes this; future work named: complex coordinate transformations, point clouds, versioning of data and metadata, mapping the model onto HDF5.
  Unlike OME-TIFF (one OME-XML slot), several metadata standards can be stored side by side.
  A JSON-schema validator for OME-Zarr metadata exists.
- concepts: OME-Zarr, OME-NGFF specification versions (0.4, 0.5), Zarr group/array, JSON metadata, chunk compression (Blosc, GZIP), multiscales, labels, high-content screening layout, ome-ngff-validator, N5, Neuroglancer
- stated-limitations: dimensionality limit in the then-current spec; transformations limited (more complex ones under discussion); large numbers of chunk files.
- implementations-mentioned: ome-zarr-py, napari, MoBIE/BigDataViewer (Fiji), ITKWidgets/ITKWasm, Neuroglancer, webKnossos, Viv, AGAVE, ome-ngff-validator
- follow-up: Zarr v3 core specification; OME-NGFF coordinate transformations RFC; N5 specification

### ome-ngff-specification-0-5_ngff_2025
- cite: OME-NGFF community (2025). Next-generation file format (NGFF) specifications, version 0.5 (OME-Zarr). https://ngff.openmicroscopy.org/specifications/0.5/ (development version 0.9.dev2 also listed; earlier 0.1–0.4)
- lang: en
- type: standard
- tier: T2
- copyright: OL:W3C-Software-and-Document-License (spec repository LICENSE.md; contributions under W3C CLA; sample software Apache-2.0)
- read-copy: https://ngff.openmicroscopy.org/specifications/0.5/index.html (saved library/ome-ngff-specification-0-5_ngff_2025.html)
- found: 2026-11-08 link from ome-ngff-next-generation_moore_2021
- areas: P0-04
- summary: Community specification of the OME-Zarr layout on top of Zarr v3 (zarr-v3-core-specification_zarr_2023), with RFC 2119 requirement keywords.
  An image is a Zarr group whose zarr.json attributes carry "multiscales" metadata; each resolution level is a separate Zarr array of 2–5 dimensions, ordered time, channel, then space axes; label images sit in a "labels" subgroup.
  "axes" entries carry a name, a type (space, time, channel or custom) and a unit drawn from UDUNITS-2 names (e.g. millimeter, micrometer).
  Each resolution level MUST carry exactly one "scale" transformation giving the voxel size in physical units, and MAY carry one "translation" (origin offset, listed after scale); only these two types are allowed at this level, so the data-to-physical mapping is axis-aligned scale plus offset (no rotation or general affine in 0.5).
  Multiscales metadata SHOULD name the downsampling method.
  No statement found on whether coordinates refer to voxel centres or corners.
- concepts: OME-Zarr, multiscales, datasets, axes (type, unit), coordinateTransformations (scale, translation), labels, plate/well (HCS), transitional metadata, bioformats2raw layout, UDUNITS-2 unit strings
- inputs/outputs: N-dimensional arrays plus JSON group/array metadata
- stated-limitations: dimensionality 2–5 in 0.5; transformation types restricted at dataset level.
- follow-up: development spec (0.9.dev) and coordinate-transformations proposal; Zarr v3 sharding codec

### zarr-v3-core-specification_zarr_2023
- cite: Miles, A.; Striebel, J.; Rzepka, N.; Maitin-Shepard, J.; Moore, J. (eds.) (2023, current revision 3.1). Zarr core specification, version 3. Zarr core development team. https://zarr-specs.readthedocs.io/en/latest/v3/core/ (ZEP0001 accepted 2023-05-15)
- lang: en
- type: standard
- tier: T2
- copyright: OL:CC-BY-3.0 (stated on the page; repository LICENSE file reports CC-BY-4.0)
- read-copy: https://zarr-specs.readthedocs.io/en/latest/v3/core/index.html (saved library/zarr-v3-core-specification_zarr_2023.html)
- found: 2026-11-08 reference from ome-ngff-specification-0-5_ngff_2025
- areas: P0-04, P0-11
- summary: Defines a storage format for N-dimensional typed arrays aimed at parallel and distributed access; supersedes Zarr v2.
  A hierarchy of groups and arrays, each described by a JSON zarr.json document; array metadata gives shape, data_type (e.g. float64), chunk_grid, chunk key encoding, a required fill_value, an ordered codecs list (array-to-array, exactly one array-to-bytes such as "bytes" with explicit endianness, then bytes-to-bytes compressors), optional storage transformers, user attributes and optional dimension_names.
  Data types, chunk grids, codecs and storage transformers are extension points; a sharding codec packs many chunks into one stored object.
  The store abstraction makes the same hierarchy usable on a local file system, over HTTP or in object storage.
- concepts: Zarr v3, ZEP (Zarr Enhancement Proposal), group, array, zarr.json, data_type, chunk_grid (regular), chunk_key_encoding, fill_value, codecs, sharding codec, storage transformer, dimension_names, extension point, store
- inputs/outputs: N-dimensional arrays with JSON metadata
- stated-limitations: user attributes in a separate document still being worked on at the time of the text read.
- follow-up: Zarr v2 specification; N5 specification; sharding codec specification

### nxtomo-application-definition_niac_2026
- cite: NeXus International Advisory Committee (2026). NXtomo (X-ray or neutron tomography raw data) and NXtomoproc (tomography reconstruction result) application definitions. NeXus manual v2026.01, §3.3.2. https://manual.nexusformat.org/classes/applications/NXtomo.html ; NXDL source https://github.com/nexusformat/definitions/blob/main/applications/NXtomo.nxdl.xml
- lang: en
- type: standard
- tier: T2
- copyright: OL:LGPL (nexusformat/definitions COPYING points to LGPL.txt)
- read-copy: manual.nexusformat.org NXtomo and NXtomoproc pages (saved library/nxtomo-application-definition_niac_2026.html and .nxtomoproc.html)
- found: 2026-11-08 follow-up from nexus-data-format_koennecke_2015
- areas: P0-04
- summary: NXtomo fixes the minimum content of a raw tomography file: one NXentry with definition "NXtomo"; an NXdetector holding a frame stack [nFrames, xSize, ySize] and a per-frame image_key (0 projection, 1 flat field, 2 dark field, 3 invalid); optional detector x/y pixel size, detector–sample distance and the rotation-axis pixel position; an NXsample with a required per-frame rotation_angle and optional x/y/z translations; an optional monitor with per-frame integral counts for beam-fluctuation correction; NXdata linking data, angle and key.
  The definition states that the rotation axis is assumed aligned with one detector pixel direction (usually vertical), and leaves horizontal axes as an open question; it carries no source-to-detector distance, magnification, cone-beam geometry, tube voltage or filtration fields as required items (parallel-beam origin).
  NXtomoproc fixes the minimum content of a reconstructed volume: source type, name and probe; sample name; an NXprocess "reconstruction" with program, version, date, NXparameters and the raw file it was derived from; a 3D data array with required transform, offset and scaling attributes and x, y, z axis arrays with units, the unit attribute naming the physical quantity stored.
- concepts: NXtomo, NXtomoproc, image_key, flat field, dark field, rotation_angle, rotation-axis pixel position, NXprocess provenance, NXparameters, axis arrays, NX_LENGTH/NX_ANGLE unit categories
- inputs/outputs: projection stacks with darks and flats → reconstructed 3D volume with provenance
- stated-limitations: rotation-axis orientation other than along a detector pixel direction not yet expressible (as stated in the definition).
- follow-up: NXtransformations base class; NXdetector and NXsource base classes (fields for distances, voltage, filters); NXxbase; contributed definitions for cone-beam laboratory CT if any
- snowball-addendum (2026-11-09): the definitions repository (clone clones/github.com__nexusformat__definitions, commit 97434b2 of 2026-10-29, licence file LGPL as before) holds no application or contributed definition for laboratory cone-beam CT.
  Nearest: NXtomophase (phase-contrast tomography; separate detector groups for bright field, dark field and sample images with sequence numbers, x/y pixel size, detector distance, sample rotation angle and x/y/z translations) and NXxbase (single-crystal base; detector pixel sizes and distance, sample orientation matrix).
  Contributed definitions NXcsg, NXquadric and NXsolid_geometry describe solids by constructive solid geometry and quadric surfaces (a possible way to attach nominal geometry to a sample; not read further); NXarchive is an archival metadata profile for a facility catalogue.

### nexus-base-classes_niac_2026
- cite: NeXus International Advisory Committee (2026). NeXus base classes NXsource, NXattenuator, NXfilter, NXdetector, NXtransformations. NeXus manual v2026.01, §3.3.1. https://manual.nexusformat.org/classes/base_classes/
- lang: en
- type: standard
- tier: T2
- copyright: OL:LGPL (nexusformat/definitions)
- read-copy: manual.nexusformat.org base-class pages (saved library/nexus-base-classes_niac_2026.<class>.html)
- found: 2026-11-08 follow-up from nxtomo-application-definition_niac_2026 (fields that NXtomo does not require)
- areas: P0-04, P0-08
- summary: The NeXus field dictionary that an application definition can draw on; all fields optional at base-class level.
  NXsource has fields usable for a laboratory X-ray tube: voltage, current, power, target_material and anode_material, filament and emission current, source size (sigma_x, sigma_y), energy, a distance, a depends_on link into a transformation chain and an optional spectral "distribution".
  NXattenuator and NXfilter carry type or description, thickness, density, chemical formula, transmission data and position; NXfilter also substrate and coating materials.
  NXdetector carries per-pixel size and offset arrays, distance and angles, sensor material and thickness, bit depth, gain setting, saturation and underload values, frame and readout times, threshold energy, calibration date and method, and whether flat-field, pixel-mask, count-rate and angular corrections were already applied (with the correction arrays themselves), plus an efficiency curve versus wavelength.
  NXtransformations stores each axis as a translation or rotation with a vector, an optional offset and a depends_on link to the next transformation, so component poses are explicit ordered chains.
- concepts: NXsource (voltage, current, target_material, sigma_x/sigma_y), NXattenuator, NXfilter, NXdetector (x_pixel_size, sensor_material, sensor_thickness, saturation_value, flatfield_applied, pixel_mask, bit_depth_readout, efficiency), NXtransformations (transformation_type, vector, offset, depends_on), NXoff_geometry
- inputs/outputs: metadata fields only
- stated-limitations: fields are optional unless an application definition requires them (nexus-data-format_koennecke_2015).

### scientific-data-exchange-hdf5_decarlo_2014
- cite: De Carlo, F.; Gürsoy, D.; Marone, F.; Rivers, M.; Parkinson, D.Y.; Khan, F.; Schwarz, N.; Vine, D.J.; Vogt, S.; Gleber, S.-C.; Narayanan, S.; Newville, M.; Lanzirotti, T.; Sun, Y.; Hong, Y.P.; Jacobsen, C. (2014). Scientific data exchange: a schema for HDF5-based storage of raw and analyzed data. J. Synchrotron Rad. 21(6):1224–1230. doi:10.1107/S160057751401604X
- lang: en
- type: journal
- tier: T1
- copyright: FR (repository copy, OpenAlex licence "other-oa")
- read-copy: https://www.dora.lib4ri.ch/psi/dload/psi:9437/PDF/view (PSI repository, labelled submitted version; layout matches the journal pages)
- found: 2026-11-08 OpenAlex search "Scientific Data Exchange HDF5 tomography"; journals.iucr.org PDF was bot-walled
- areas: P0-04, P0-11
- summary: Describes "Data Exchange", a deliberately simple HDF5 schema that describes the technique rather than the instrument and tracks analysis provenance (synchrotron context; the schema is not source-specific).
  Mandatory content is an "exchange" group with the primary data and an "implements" string listing the groups present; optional "measurement" (static instrument and sample information, names chosen to be compatible with NeXus and CXI) and "provenance" groups.
  For full-field tomography the raw file holds projections (data), dark fields (data_dark), white/flat fields (data_white) and a theta array; dark and white frames are tied to the rotation angle at which they were taken, since they can be acquired before, during or after the scan; default array order is (angle, detector y, detector x).
  Every variable must state physical units using UDUNITS strings.
  The provenance group holds a process table (process name, status, message, link to a parameter group) recording each step such as copy, normalisation, reconstruction, export, so workflows can be re-run with recorded parameters.
  Plain HDF5 calls are used instead of a dedicated API; HDF5 dimension scales attach axes.
  Notes that TIFF private tags (as used by OME-TIFF, GeoTIFF) are an alternative but TIFF has file-size limits and often needs sidecar metadata files.
- concepts: Data Exchange (DXfile), exchange group, implements, measurement/instrument/sample groups, provenance process table, data/data_dark/data_white/theta, UDUNITS, HDF5 dimension scales, chunking, CXI format
- reported-results: authors report I/O gains (up to 57 % in one case) for reconstruction pipelines reading Data Exchange files instead of individual TIFF files at a synchrotron beamline; intermediate HDF5 chunk sizes performed best in their tests.
- implementations-mentioned: reference definition and example readers/writers published by Argonne (2014); TomoPy (Gürsoy et al. 2014); HDFView, h5dump
- follow-up: Data Exchange online reference (dxfile documentation); Schwarz et al. 2013; Maia 2012 (CXI)
- snowball-addendum (2026-11-10): the online DXfile reference (https://dxfile.readthedocs.io/en/latest/source/xraytomo.html, DXfile 0.6; repository licence BSD-style, UChicago Argonne 2016; local: library/scientific-data-exchange-hdf5_decarlo_2014.dxfile-xraytomo.html) fixes the tomography layout:
  exchange/data, data_dark and data_white as 3D arrays with axes theta:y:x and their own angle arrays (theta, theta_dark, theta_white, in deg) so dark and flat fields can be taken at any time; optional per-angle data_shift_x/y; root attribute "implements" lists the groups present.
  Instrument groups cover many synchrotron optics; the detector group has pixel sizes, ROI, counts_per_joule and basis_vectors (detector orientation matrix); sample stage stacks carry an optional detector_distance and a geometry group; source-to-object and object-to-detector distances for cone beam are not required fields.

### hdf5-file-format-specification-4_hdfgroup_2026
- cite: The HDF Group (2026). HDF5 File Format Specification Version 4.0 (for HDF5 library 2.0; earlier versions 1.0–3.0 cover library 1.x). https://support.hdfgroup.org/documentation/hdf5/latest/_f_m_t4.html
- lang: en
- type: standard
- tier: T2
- copyright: FR (documentation of the open-source HDF5 library, BSD-style licence in the HDF5 repository LICENSE; The HDF Group is a non-profit; no use restriction on the page)
- read-copy: support.hdfgroup.org page above (saved library/hdf5-file-format-specification-4_hdfgroup_2026.html)
- found: 2026-11-08 WebSearch "HDF5 File Format Specification Version 3.0 superblock"
- areas: P0-04, P0-11
- summary: Byte-level definition of the HDF5 container used by NeXus, Data Exchange and many CT tools; recorded as the physical layer under those schemas and for long-term readability.
  The file appears to users as a directed graph of groups, datasets and committed datatypes; on disk it is a superblock (found at offset 0, 512, 1024, … doubling), B-tree nodes, heaps, object headers, object data and free-space records, arranged in three levels (file metadata; shared infrastructure; data objects).
  All metadata fields are little-endian; all checksums use Jenkins' lookup3; address and length field widths are set in the superblock.
  Datasets are object headers with messages for datatype, dataspace, layout (contiguous, chunked, virtual) and a filter pipeline (compression and other filters).
  Version history in the document: library 1.10 added new layout versions including virtual datasets; 1.12 added datatype message version 4 and new reference types; 2.0 added datatype message version 5 with a complex-number class.
- concepts: superblock (versions 0–3), superblock extension, object header, message types (datatype, dataspace, data layout, filter pipeline, attribute), B-tree v1/v2, fractal heap, global heap, virtual dataset (VDS), chunked layout, Jenkins lookup3 checksum, file consistency flags (file locking)
- inputs/outputs: binary container for any array data and attributes
- stated-limitations: describes low-level objects only; higher-level semantics are in the HDF5 User Guide.
- follow-up: HDF5 User Guide; registered filter plug-ins list; NASA Earthdata copy of the format appendix (older version)

### bigtiff-format-description_loc_2024
- cite: Library of Congress (2024). BigTIFF (format description fdd000328, last significant update 2024-04-15, draft status partial). Sustainability of Digital Formats. https://www.loc.gov/preservation/digital/formats/fdd/fdd000328.shtml
- lang: en
- type: web
- tier: T2
- copyright: PD (US federal government work)
- read-copy: page above (saved library/bigtiff-format-description_loc_2024.html)
- found: 2026-11-08 Library of Congress format description pages (direct URL)
- areas: P0-04, P0-11
- summary: Government preservation-format description of BigTIFF, the 64-bit-offset variant of TIFF used for files beyond the 4 GB limit of classic TIFF (32-bit offsets), which matters for CT volumes and projection stacks.
  Differences listed: header version number 43 instead of 42, offset size field fixed at 8 bytes, larger IFD entries (20 bytes instead of 12); otherwise supports the TIFF 6.0 tags and GeoTIFF metadata.
  States that the libtiff BigTIFF extensions were donated to the public domain by their author.
  The page also records the format's relationships (extension of TIFF 6.0 and GeoTIFF 1.0) and sustainability factors used by the Library for preservation decisions.
- concepts: BigTIFF, TIFF classic vs BigTIFF header (42/43), IFD (image file directory), 64-bit offsets, sustainability factors (disclosure, adoption, transparency, self-documentation, external dependencies)
- stated-limitations: draft status "partial" per the page.
- follow-up: Library of Congress FDD pages for DICOM, NetCDF, NIfTI, FITS (check each for restriction statements before use); libtiff BigTIFF design notes

### ome-tiff-specification_ome_2025
- cite: Open Microscopy Environment (2025). OME-TIFF specification, and OME data model schema 2016-06 (ome.xsd). OME Model documentation. https://ome-model.readthedocs.io/en/stable/ome-tiff/specification.html ; https://www.openmicroscopy.org/Schemas/OME/2016-06/ome.xsd
- lang: en
- type: standard
- tier: T2
- copyright: OL:BSD-2-Clause (ome/ome-model LICENSE.md; holders are universities, NIH and a software company as consortium members)
- read-copy: pages above (saved library/ome-tiff-specification_ome_2025.html); ome.xsd attributes checked by grep
- found: 2026-11-08 reference from ome-ngff-next-generation_moore_2021 and scientific-data-exchange-hdf5_decarlo_2014
- areas: P0-04
- summary: Specifies how to carry a full metadata model inside ordinary TIFF or BigTIFF files: an OME-XML document is embedded in the ImageDescription tag (270) of the first IFD, so any TIFF reader still sees the pixel planes and OME-aware readers get the metadata.
  The Pixels element declares dimension sizes, DimensionOrder (e.g. XYZTC), pixel Type, SignificantBits, BigEndian, and physical voxel size per axis (PhysicalSizeX/Y/Z with explicit unit attributes in the 2016-06 schema).
  TiffData elements map IFDs to (Z, C, T) plane positions, with defaults when omitted.
  A dataset may span several files: each file gets a UUID on the root element and TiffData elements point to planes in other files by UUID (FileName recommended); metadata is either repeated in every file or kept in one master block that the others reference.
  BigTIFF-specific extensions (.ome.tf2, .ome.tf8, .ome.btf) are listed for files beyond 4 GB.
- concepts: OME-TIFF, OME-XML, ImageDescription tag, IFD, Pixels element, DimensionOrder, PhysicalSizeX/Y/Z and units, SignificantBits, TiffData, UUID multi-file sets, partial metadata blocks (companion file), BigTIFF
- inputs/outputs: TIFF plane stacks with embedded XML metadata
- stated-limitations: one OME-XML slot per file (noted by ome-zarr-cloud-optimized_moore_2023); 5D model (XYZCT).
- follow-up: Goldberg et al. 2005 (OME data model, doi:10.1186/gb-2005-6-5-r47); Linkert et al. 2010 (Bio-Formats, doi:10.1083/jcb.201004104)

### nrrd-format-definition_kindlmann_2005
- cite: Kindlmann, G. (Teem project) (n.d., text states it covers the format as supported by Teem 1.9 and later; format versions NRRD0001–NRRD0005). Definition of NRRD File Format. https://teem.sourceforge.net/nrrd/format.html (year in slug approximate)
- lang: en
- type: standard
- tier: T3
- copyright: FR (project web page of the open-source Teem library; no restriction notice on the page)
- read-copy: page above (saved library/nrrd-format-definition_kindlmann_2005.html)
- found: 2026-11-08 scope list (NRRD named in AREAS.md)
- areas: P0-04
- summary: Defines NRRD ("nearly raw raster data"): a plain-text header (magic NRRD000X, one "field: value" per line, then a blank line) followed by raw or encoded array data, either in the same file (.nrrd) or in one or more separate data files named by a detached header (.nhdr, "data file:" field, including a numbered-pattern or LIST form for slice stacks).
  Required fields are type, dimension, sizes and encoding (raw, ascii, hex, gzip, bzip2); endian is needed for multi-byte raw data; byte skip and line skip let a header describe foreign raw files with preambles, so a NRRD header can be written next to an existing RAW volume without touching it.
  Orientation is given by "space" (named frames such as RAS/LAS/LPS for medical data, scanner-xyz, 3D-right-handed, 3D-left-handed) or "space dimension", "space origin" (position of the centre of the first sample) and "space directions" (one vector per axis combining direction and spacing, contrasted in the text with DICOM direction cosines), with "space units" and a "measurement frame" for vector or tensor data.
  Per-axis fields include spacings, thicknesses, axis mins/maxs, labels, units, kinds (domain vs range axes) and "centers": cell-centred samples sit inside grid elements, node-centred samples on the boundaries; the text gives a five-sample worked example showing the two give different sample positions and spacings for the same axis extent.
  Key/value pairs (from NRRD0002) carry free metadata.
- concepts: NRRD, NRRD000X magic and versions, detached header (.nhdr), data file LIST, byte skip, line skip, encoding, endian, space, space origin, space directions, space units, measurement frame, centers/centerings (cell vs node), kinds, key/value pairs
- inputs/outputs: N-dimensional raster with text header
- stated-limitations: orientation fields are optional; when absent, only per-axis spacings (axis-aligned) can be given.
- follow-up: Teem nrrd library (Phase 2); NRRD-compatible comments in PNG/PGM

### metaio-metaimage-documentation_itk_2012
- cite: Insight Software Consortium (n.d., archived ITK wiki). ITK/MetaIO/Documentation — MetaIO and the MetaImage header format (.mha/.mhd). https://insightsoftwareconsortium.github.io/ITKWikiArchive/Wiki/ITK/MetaIO/Documentation/ (code: https://github.com/Kitware/MetaIO; year in slug approximate)
- lang: en
- type: web
- tier: T3
- copyright: FR (archived documentation of an open-source library; no restriction notice found). Note: documentation of open-source software, not of a commercial product (§ 4.3), although the code repository is hosted by a company.
- read-copy: page above (saved library/metaio-metaimage-documentation_itk_2012.html)
- found: 2026-11-08 scope list (MetaImage named in AREAS.md)
- areas: P0-04
- summary: Describes MetaImage, the plain-text "key = value" header used by ITK-based tools, either detached (.mhd pointing to a raw file) or combined with the data (.mha, ElementDataFile = LOCAL).
  Minimal header: ObjectType, NDims, DimSize, ElementType (e.g. MET_USHORT), ElementDataFile (must be the last tag); without further tags the reader assumes no file preamble, unit cubic voxels and native byte order.
  HeaderSize skips a preamble (HeaderSize = -1 lets the reader infer it from file size, assuming trailing image data), ElementByteOrderMSB sets endianness, so a header can describe an existing RAW volume.
  Distinguishes ElementSpacing (centre-to-centre distance between voxels per axis) from ElementSize (physical extent of a voxel per axis); each defaults to the other, and both to 1 if absent.
  Slice stacks: ElementDataFile = LIST followed by file names, or a printf-style pattern with start, stop and step (stepping slices changes the effective spacing).
  Geometry: Offset (position of the first element, described as millimetres in a machine or patient frame; equivalent to Position/Origin) and Rotation (equivalent to Orientation/TransformMatrix), with a CenterOfRotation and anatomical orientation in the class interface.
- concepts: MetaImage, MetaIO, .mhd/.mha, ObjectType, NDims, DimSize, ElementType, ElementDataFile (LOCAL, LIST, pattern), HeaderSize, ElementByteOrderMSB / BinaryDataByteOrderMSB, ElementSpacing vs ElementSize, Offset/Origin/Position, Rotation/Orientation/TransformMatrix, CompressedData, brick-of-bytes
- inputs/outputs: raw voxel files plus text header
- stated-limitations: compressed foreign formats (JPEG, GIF, some PNG/TIFF) must first be converted to uncompressed data to be described by a header.
- follow-up: ITK Software Guide (excluded 2026-11-10, see excluded.md); MetaIO repository (Phase 2)

### vtk-file-formats_vtk_2026
- cite: VTK Developers (2026). VTK File Formats: Simple Legacy Formats; XML File Formats; VTKHDF File Format specification. VTK documentation (latest). https://docs.vtk.org/en/latest/vtk_file_formats/index.html
- lang: en
- type: standard
- tier: T3
- copyright: FR (page footer "Copyright 2023, VTK Developers"; documentation of the open-source VTK library; no restriction notice). Documentation of open-source software, not of a commercial product (§ 4.3).
- read-copy: legacy, XML and VTKHDF specification pages (saved library/vtk-file-formats_vtk_2026.<page>.html)
- found: 2026-11-08 scope list (VTK named in AREAS.md)
- areas: P0-04
- summary: Three families of VTK data files are documented.
  Legacy (.vtk): text header plus ASCII or big-endian binary data; a regular volume is DATASET STRUCTURED_POINTS with DIMENSIONS, ORIGIN and SPACING (axis-aligned; "aspect ratio" was the version 1.0 name for spacing).
  XML (.vti for ImageData, plus rectilinear, structured, unstructured and parallel "P" variants): VTKFile root with byte_order, optional header_type and compressor; ImageData carries WholeExtent, Origin and Spacing (constant across pieces); DataArray values are ascii, base64 "binary" (optionally compressed) or "appended" raw/base64 data at offsets after an underscore marker, in which case the file is not strictly valid XML.
  VTKHDF: the same data model mapped onto HDF5, with a VTKHDF group whose attributes include Version, Type (ImageData, PolyData, UnstructuredGrid, …), WholeExtent, Origin, Spacing and Direction (orientation matrix); point arrays have the image shape [Z, Y, X, components] and cell arrays one less per axis, i.e. point data and cell data make the sample-location convention explicit; temporal and partitioned variants exist.
- concepts: vtkImageData, STRUCTURED_POINTS, RectilinearGrid, StructuredGrid, UnstructuredGrid, PolyData, WholeExtent, piece extent, Origin, Spacing, Direction, PointData vs CellData, appended data, base64, vtkDataCompressor, VTKHDF, PImageData ghost levels
- inputs/outputs: volumes, meshes and point data
- stated-limitations: the page notes the VTK-specific formats may not be supported by many other tools.
- follow-up: VTKHDF changelog and status pages

### nifti-1-data-format_cox_2004
- cite: Cox, R.W. (with input from Ashburner, J.; Smith, S.; Jenkinson, M.) (c. 2004). NIfTI-1 File Format: Summary and Rationale (slides). NIMH, NIH. https://afni.nimh.nih.gov/pub/dist/doc/nifti/nifti1_cox.pdf (format defined by the commented header nifti1.h of the NIfTI Data Format Working Group)
- lang: en
- type: course
- tier: T3
- copyright: PD (US federal government work, NIH)
- read-copy: PDF above (library/nifti-1-data-format_cox_2004.pdf/.txt)
- found: 2026-11-08 WebSearch "nifti1.h header definition qform sform pixdim"; the nifti.nimh.nih.gov nifti1.h URL returned 404
- areas: P0-04
- summary: Neuroimaging format (domain out of scope); recorded because its voxel-to-world mapping is purely geometric and is widely implemented by general volume tools, so it transfers to any volume.
  NIfTI-1 squeezes extra metadata into the 348-byte ANALYZE 7.5 header so that older tools can still read files: single-file .nii (magic "n+1", data from vox_offset) or paired .hdr/.img (magic "ni1").
  Two affine definitions with "meaning" codes: qform (rotation as a quaternion plus offsets and pixdim spacings, orthogonal only, sign factor qfac in pixdim[0]) and sform (all 12 affine elements, general); spatial axes are always dim[1..3], time dim[4], vector components dim[5].
  Units for space and time are coded in xyzt_units (metres, millimetres, microns; s, ms, µs).
  scl_slope and scl_inter map stored values to true values; cal_min/cal_max give a display range; intent codes state what the values mean (statistics, labels, vectors and others); data types from 8 to 128 bits including complex.
- concepts: NIfTI-1, ANALYZE 7.5 header, .nii / .hdr+.img, vox_offset, qform (quaternion), sform (general affine), qform_code/sform_code (scanner, aligned, standard frames), pixdim, qfac, xyzt_units, scl_slope/scl_inter, intent_code, dim[] convention
- inputs/outputs: N-dimensional volume with affine header
- stated-limitations: fixed-size header inherited from ANALYZE; vector components must share one type; display paradigm not defined.
- follow-up: nifti1.h (authoritative comments); NIfTI-2 (64-bit fields); nibabel documentation on sform/qform precedence (Phase 2)

### diconde-ndt-data-exchange_jacob_2023
- cite: Jacob, G.; Tuppatsch, J.-P.; Rodeck, R.; Raddatz, F.; Wende, G. (2023). Using DICONDE for NDT Data Exchange. 13th European Conference on Non-Destructive Testing (ECNDT 2023), Lisbon. e-Journal of Nondestructive Testing. doi:10.58286/28089
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: https://elib.dlr.de/196684/1/ECNDT2023_PAPER_195.pdf (DLR repository, accepted version; ndt.net copy returns 403; elib record 195772 returned 401)
- found: 2026-11-08 OpenAlex search "DICONDE"
- areas: P0-04
- summary: DLR study converting manual and immersion ultrasonic and thermography data from mixed proprietary sources into DICONDE files (CT is named as one of the DICONDE modalities but not converted here).
  Describes the DICONDE file as a DICOM-style header of tagged attributes plus pixel data, with the DICOM patient level renamed to component and a component → study (one per NDT method) → series (scan) → instance hierarchy; unique identifiers (UIDs) make inspections traceable.
  Conversion used open-source DCMTK and pydicom, with the pydicom dictionary modified for DICONDE tags; generic DICOM viewers display the files but label the component as "patient".
  Spatial alignment of different inspections is discussed through the NDE Geometry module and the Coordinate System Transform Sequence; trajectory-based data (tracked manual probes) are not yet well covered.
  Private tags can extend content but heavy custom-tag use defeats a common structure; the authors prefer extending the standard.
- concepts: DICONDE, component/study/series/instance hierarchy, UID, NDE Geometry module, Coordinate System Transform Sequence, private tag dictionary, NDE 4.0, multi-modal data fusion
- stated-limitations: few open-source tools read DICONDE-specific attributes; limited public example data; non-image data (manual UT) need extension of the standard.
- implementations-mentioned: DCMTK, pydicom, 3D Slicer, ImageJ, Weasis (open viewers); commercial acquisition hardware and viewers are mentioned only as used
- follow-up: Vrana et al. DICONDE chapter in Handbook of NDE 4.0 (doi:10.1007/978-3-030-48200-8_6-1); DICONDE in the Asset Administration Shell (doi:10.58286/34565)

### diconde-asset-administration-shell_leinenbach_2026
- cite: Leinenbach, F.; Panchal, D.; Poondru, M. (2026). DICONDE in the Asset Administration Shell: Concepts and Data Workflows for Semantic Interoperability in NDE. Research and Review Journal of Nondestructive Testing (ReJNDT) 4(2), selected papers DGZfP Annual Conference 2026. doi:10.58286/34565
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: https://publica-rest.fraunhofer.de/server/api/core/bitstreams/a4b31957-65ae-4c37-b29a-6ab88e8a0917/content (Fraunhofer Publica, handle publica/523812; ndt.net copy is bot-walled)
- found: 2026-11-08 OpenAlex search "DICONDE"
- areas: P0-04, P0-12
- summary: States that the DICONDE standards exist only as static PDF documents, with no official machine-readable representation (no XML schema, JSON model or ontology), so implementers transcribe tag definitions by hand; contrasts this with OPC UA NodeSet-XML companion specifications and the Asset Administration Shell (AAS) metamodel with AASX/JSON/XML serialisations.
  Summarises how a DICONDE attribute is specified (attribute name, 32-bit tag as group/element, DICOM value representation VR, value multiplicity VM, requiredness type 1, 1C, 2, 2C, 3, description with conditions) and the split into the base practice E2339 plus method-specific documents.
  Lists the method documents as of 2026: digital radiography, computed tomography, ultrasonic (E2663), eddy current (E2934), thermography (E3440).
  Notes that ISO/EN NDT standards (EN ISO 17636-2, ISO 15708, EN 16016, EN ISO 13588, EN ISO 18563) demand digital documentation and traceability but define no modality-independent exchange format.
  Method: tables with Tag/VR/VM/Type columns extracted from the standard PDFs (pdfplumber) into AAS submodels per method document; DICONDE/DICOM files then converted to AAS instances keeping the original metadata structure; used as context for a language-model question-answering demonstrator (not relevant here).
- concepts: DICONDE, Asset Administration Shell (AAS), submodel, AASX, OPC UA information model / NodeSet-XML, value representation (VR), value multiplicity (VM), attribute type 1/1C/2/2C/3, machine-readable standard, NDE 4.0, digital twin
- stated-limitations: mapping depends on extracting tables from PDF standards; no officially maintained DICONDE information model exists.
- implementations-mentioned: pdfplumber (Python), custom scripts (not stated as published)
- follow-up: ASTM E3440 (DICONDE for thermography); OPC UA companion specifications for NDT; AAS specifications (P0-12)

### diconde-fair-data-nde40_casperson_2025
- cite: Casperson, R.; Leinenbach, F.; Martin, J. (2025). DICONDE: Enabling FAIR Data and Communication in NDE 4.0. In: Meyendorf, N.; Ida, N.; Singh, R.; Vrana, J. (eds.), Handbook of Nondestructive Evaluation 4.0. Springer, Cham. doi:10.1007/978-3-030-48200-8_6-1 (also doi:10.1007/978-3-031-84477-5_6)
- lang: en
- type: chapter
- tier: T2
- copyright: PW
- read-copy: none (Fraunhofer Publica records publica/502211 and publica/484413 hold metadata only)
- found: 2026-11-08 OpenAlex search "DICONDE"
- areas: P0-04
- summary: Not read. Per title and indexing: handbook chapter on DICONDE as a means to FAIR NDE data and communication; authors from BAM and Fraunhofer IZFP.
- follow-up: check for an author manuscript in later passes

### cone-beam-ct-walnut-data-collection_dersarkissian_2019
- cite: Der Sarkissian, H.; Lucka, F.; van Eijnatten, M.; Colacicco, G.; Coban, S.B.; Batenburg, K.J. (2019). A cone-beam X-ray computed tomography data collection designed for machine learning. Scientific Data 6:215. doi:10.1038/s41597-019-0235-y
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (metadata files CC0)
- read-copy: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=6805882 (PMC6805882)
- found: 2026-11-08 OpenAlex search "computed tomography dataset projections cone-beam geometry Scientific Data"
- areas: P0-04, P1 (reconstruction test data)
- summary: Data descriptor for 42 walnuts scanned on a custom laboratory micro-CT (microfocus source limited to 90 kV/90 W, 14-bit flat panel, rotation stage) with three circular orbits at different source heights; biological specimen, recorded here only for how raw lab cone-beam data and geometry are packaged and documented.
  Package layout: per sample and orbit, a dark-field TIFF, flat-field TIFFs before and after the orbit, one 16-bit unsigned TIFF per projection with raw counts, a copy of the scanner script, and two plain-text geometry files (as deduced from motor positions, and after geometric correction); reconstructions are stored as one TIFF per slice.
  Geometry is given per projection as 12 numbers: source position (x, y, z), detector centre position (x, y, z), and the two detector basis vectors from pixel (0,0) to (1,0) and to (0,1), which encodes magnification, detector tilt and pixel pitch for arbitrary trajectories.
  The acquisition-parameter table lists tube voltage (40 kV), tube power (12 W), exposure time (80 ms), averaging, hardware binning (2×2, effective pixel 149.6 µm), detector rows and columns, source–object distance (66 mm), source–detector distance (199 mm), magnification (3.016), number of projections per orbit (1201) and angular increment (0.3°).
  Pre-processing to line integrals uses dark (D) and flat (F) images via the Beer–Lambert law; geometric distortions such as in-plane detector tilt were corrected and checked visually.
- concepts: per-projection vector geometry (source, detector centre, detector u/v vectors), dark field, flat field (before/after), raw counts, motor-position vs corrected geometry, binning, magnification, circular cone-beam orbit, machine-accessible metadata file
- inputs/outputs: raw projection TIFF stacks plus geometry text files → reconstructed slice stacks
- materials/conditions: walnuts; 40 kV, 12 W; 149.6 µm effective pixel; magnification about 3
- stated-limitations: samples whose geometry correction failed were discarded.
- implementations-mentioned: ASTRA Toolbox (scripts provided by the authors), ImageJ, MATLAB, Python
- follow-up: 2DeteCT dataset (doi:10.1038/s41597-023-02484-6); FIPS open X-ray datasets

### heritage-ct-dicom-pipeline_song_2026
- cite: Song, J.-I. (2026). Pipeline integrating cultural heritage X-ray computed radiography and computed tomography data using DICOM. npj Heritage Science. doi:10.1038/s40494-026-02480-0
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.nature.com/articles/s40494-026-02480-0.pdf (publisher version; local file library/heritage-ct-dicom-pipeline_song_2026.pdf)
- found: 2026-11-08 OpenAlex search "FAIR metadata X-ray computed tomography materials"
- areas: P0-04, P0-11
- summary: Non-medical CT and CR data (a lacquered wooden mask with a metal fastener) packaged as standard DICOM Part 10 files through a generate–validate–publish workflow ("DICOCH"); states that medical and industrial standards (DICOM, DICONDE E2339) lack fields for heritage context.
  CT slices are written as standard CT image instances with Frame of Reference UID and Rescale Slope/Intercept; CR as CR image storage with ImagerPixelSpacing for length.
  Object context, rights, IIIF links, gray-value point and ROI statistics and an "HU calibration sequence" are carried in a registered-style private group (0013,xxxx) with a published private dictionary.
  Validation with the DICOM validator dciodvfy is required to report zero errors; Type 1/2/1C/2C conditions and value representations are enforced at generation time.
  Raw stored values are kept separate from displayed "nominal HU", which here come from a generic transform (intercept −1024, slope 1) and are stated not to be physical densities; the design records the transform lineage so that later material calibration (e.g. from reference phantoms) can be applied without altering pixel data.
- concepts: DICOM Part 10, CT Image Storage, CR Image Storage, Frame of Reference UID, Rescale Slope/Intercept, stored value vs nominal HU, private group and private dictionary, dciodvfy, IIIF Presentation 3.0, FAIR/CARE principles, provenance embedded in the image object
- reported-results: author reports zero-error validation for the generated files and display in both medical viewers and IIIF web viewers; ROI statistics on stored values (e.g. metal fastener vs nearby streak artefact) are tabulated as examples.
- stated-limitations: nominal HU are not radiometric calibrations; industrial CT systems are not calibrated to the water/air HU scale (as stated).
- implementations-mentioned: pydicom, numpy, dciodvfy; code, templates, validation logs and private dictionary on GitHub (SONG-JUNG-IL/DICOCH_TAG)
- follow-up: ISO 21127 (CIDOC CRM); IIIF Presentation 3.0

### iso-12052-dicom_iso_2026
- cite: ISO 12052:2026 Health informatics — Digital imaging and communication in medicine (DICOM) including workflow and data management (status: current; adopted as STN EN ISO 12052:2026-06; replaces ISO 12052:2017, which replaced ISO 12052:2006)
- copyright: PW
- scope: Per public catalogue titles: the ISO/CEN adoption of DICOM as an international standard for medical image communication, workflow and data management; it references the NEMA DICOM standard, which is freely readable (dicom-ps3_nema_2026), so the technical content is available without purchase.
- governs: formal international status of the DICOM data model on which DICONDE is based.
- related: NEMA DICOM PS3 (dicom-ps3_nema_2026); EN 12052:2005 (CEN, older European standard); ASTM E2339 (DICONDE); Korean adoption KS X ISO 12052 보건의료정보 — 작업흐름 및 데이터 관리를 포함하는 의료영상 전송 표준(DICOM) (edition year not shown; KSSN listing 2026-11-11, language sweep); din-ts-25498-diconde-workflow-data-management_din_draft reuses this title pattern for NDT.
- source-of-info: https://normy.normoff.gov.sk/norma/142475/ (Slovak portal API record, 2026-11-08)
- purchase: national standards bodies; price not checked.

### imagej-user-guide_ferreira_2012
- cite: Ferreira, T.; Rasband, W. (2012). ImageJ User Guide — IJ 1.46r. National Institutes of Health (last updated 2012-10-02). https://imagej.net/ij/docs/guide/user-guide.pdf
- lang: en
- type: book
- tier: T3
- copyright: FR (guide to public-domain software from NIH; second author is an NIH employee, first is not, so not tagged PD; no restriction notice)
- read-copy: PDF above (library/imagej-user-guide_ferreira_2012.pdf/.txt), sections Image Types and Formats, File > Import > Raw, Image > Properties
- found: 2026-11-08 PROJECT.md context (data opens in Fiji/ImageJ)
- areas: P0-04
- summary: Recorded for the conventions of the viewer named in PROJECT.md, through which the project's data are currently opened.
  Native formats: TIFF (default; 1-, 8-, 16-bit unsigned, 32-bit float, RGB; multi-image TIFFs open as stacks or hyperstacks; lossless compressed TIFF read), DICOM (uncompressed only; header shown via Show Info; folders open as sorted sequences), FITS, PGM, BMP, GIF, JPEG, PNG; other formats through plug-ins, falling back to the OME Bio-Formats library.
  Raw import asks for image type (fourteen choices), width, height, offset to first image, number of images, gap between images, white-is-zero, little-endian byte order, open-all-files-in-folder and virtual stack, i.e. exactly the facts a RAW volume needs to be read; 16-bit signed data are converted to unsigned by adding 32768.
  Spatial calibration is held as Pixel Width, Pixel Height and Voxel Depth with a Unit of Length (nm, µm, mm, cm, metre, km, inch converted automatically), an origin in pixels and a frame interval for time series; a calibration can be made global for a session.
  Virtual stacks are disk-resident and read-only, the way to handle stacks larger than memory.
- concepts: TIFF stack, hyperstack (c, z, t), virtual stack, File > Import > Raw parameters (offset, gap, byte order), Image > Properties (pixel width/height, voxel depth, unit, origin), global calibration, Bio-Formats fallback, DICOM header display
- inputs/outputs: image files → in-memory or disk-resident stacks with spatial calibration
- stated-limitations: DICOM limited to uncompressed files; 16-bit signed converted to unsigned with an offset.
- follow-up: how ImageJ stores calibration in its TIFF ImageDescription (needs a source in a later pass); Fiji and Bio-Formats (Phase 2)

### astm-e1475-radiological-data-fields_astm_2023
- cite: ASTM E1475-13(2023) Standard Guide for Data Fields for Computerized Transfer of Digital Radiological Examination Data (reapproved 2023; status: current per reseller listing; earlier -97, -02, -02(2008), -13, -13(2018) withdrawn 2023-06-29 per BSI listing)
- copyright: PW
- scope: Per catalogue titles and listings: a guide naming the data fields to be carried when digital radiological (X-ray) examination data are transferred between computer systems; predates and is complementary to the DICONDE family (relationship not visible from public pages).
- governs: minimum descriptive fields for exchanged radiological examination data (technique, equipment, object, results), as implied by the title.
- related: astm-e2339-diconde_astm_2021; astm-e2699-diconde-dr_astm_2023; astm-e2767-diconde-ct_astm_2024.
- source-of-info: https://standards.nimonik.com/products/astm/e1475/ ; https://knowledge.bsigroup.com/products/standard-guide-for-data-fields-for-computerized-transfer-of-digital-radiological-examination-data (search snippets only)
- purchase: ASTM via resellers; price not checked.
- note: same ASTM AI-use notice applies (see astm-e2339-diconde_astm_2021).

### mrc2014-format-extensions_cheng_2015
- cite: Cheng, A.; Henderson, R.; Mastronarde, D.; Ludtke, S.J.; Schoenmakers, R.H.M.; Short, J.; Marabini, R.; Dallakyan, S.; Agard, D.; Winn, M. (2015). MRC2014: Extensions to the MRC format header for electron cryo-microscopy and tomography. J. Struct. Biol. 192(2):146–150. doi:10.1016/j.jsb.2015.04.002
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=4642651 (PMC4642651)
- found: 2026-11-08 known reference for volume formats in electron tomography (scope list "and others")
- areas: P0-04
- summary: Electron-microscopy and crystallography format (domain outside CT; recorded as another volume container with a fixed binary header whose geometric conventions differ from NRRD and MetaImage).
  The MRC/CCP4 file has a 1024-byte main header (words for dimensions, data mode, sampling, cell lengths, statistics, origin, machine stamp) and an optional extended header whose length is given by NSYMBT; the paper proposes a 4-character EXTTYP to declare the extended-header type and a version number.
  Data modes are clarified (mode 0 signed 8-bit by consensus; de facto mode 6 for unsigned 16-bit adopted); some tools had stored unsigned 16-bit data by subtracting 32768 into a signed mode, which must be undone on reading.
  Voxel size per axis is defined as cell length (CELLA, in ångström) divided by the number of sampling intervals (MX/MY/MZ); volume stacks are distinguished from image stacks by the space-group field and MZ.
  Undetermined density statistics are flagged (DMAX < DMIN, DMEAN below both, RMS < 0).
  The ORIGIN field for real-space data is defined (recommended convention) as the position of the outer corner of the first pixel relative to the coordinate origin in physical units, rather than the centre of the first sample; two software packages used opposite sign conventions.
- concepts: MRC/CCP4 format, main header (1024 bytes), extended header, NSYMBT, EXTTYP, NVERSION, data mode (0, 1, 2, 6, 12 proposed elsewhere), CELLA, MX/MY/MZ, NSTART, ORIGIN (corner vs centre), machine stamp (endianness), ISPG, DMIN/DMAX/DMEAN/RMS sentinels, tilt-series per-image metadata (tilt angle, stage position, exposure)
- stated-limitations: extended-header contents remain package-specific; legacy files may not follow the clarified conventions.
- implementations-mentioned: CCP4, IMOD, UCSF Chimera, SerialEM, UCSFtomo (open or academic packages); one instrument vendor's acquisition software named as a producer of mode-6 files

### nano-ct-ontology-eln_kirchner_2026
- cite: Kirchner, F.; Wieland, D.C.F.; Irvine, S.; Schimek, S.; Reimers, J.; Aversa, R.; Boubnov, A.; Lucas, C.; Flenner, S.; Greving, I.; Lopes Marinho, A.; Wong, T.M.; Willumeit-Römer, R.; Eschke, C.; Zeller-Plumhoff, B. (2026). An ontology-based description of nano computed tomography measurements in electronic laboratory notebooks. Scientific Data 13:432. doi:10.1038/s41597-026-07052-2
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.nature.com/articles/s41597-026-07052-2.pdf (publisher version)
- found: 2026-11-08 OpenAlex search "metadata schema computed tomography experiment materials science ontology"
- areas: P0-04, P0-11, P0-12
- summary: Builds a CT measurement metadata schema at a synchrotron nano-CT endstation (source type out of scope; the schema method and structure are not source-specific) and turns it into ontology-backed data-entry forms in a semantic electronic lab notebook, storing entries in an RDF knowledge graph queried with SPARQL.
  The schema hierarchy follows NeXus: Entry (one scan, like NXentry), Experiment, Users (from NXuser), Contact, Technique, Sample (like NXsample, optionally with a persistent URL for provenance), Measurement Conditions (in situ environment), Instrument with modular component groups, Configuration (geometric setup), Sample Stage (motor positions), Detector (physical specification) and Tomo Acquisition (key tomographic acquisition parameters).
  The authors split the original schema in two and published a separate laboratory CT schema meant for micro- and nano-CT on laboratory instruments (NFFA metadata repository, schema "lab_ct").
  Implementation: OWL 2 ontology aligned to the PMD core ontology (PMDco) and the PRIMA ontology; numeric parameters such as pixel size are value objects linked to QUDT quantities and units; SHACL shapes both generate the forms and validate externally supplied graphs.
- concepts: FAIR metadata, electronic lab notebook (ELN), knowledge graph, RDF, OWL 2, SHACL shapes, SPARQL competency questions, PMDco, PRIMA, QUDT units, PROV, NeXus-aligned hierarchy, lab CT schema (NFFA metarepo)
- stated-limitations: the synchrotron schema contains beamline-specific detail; lab CT needs differ, hence the split.
- implementations-mentioned: Herbie semantic ELN; MDMC-NEP top-level ontology (GitHub, Materials-Data-Science-and-Informatics)
- follow-up: https://metarepo.nffa.eu/api/v1/schemas/lab_ct (lab CT metadata schema); Joseph et al. 2021 SEM metadata schema (doi:10.5445/IR/1000141604); PMDco

### lab-ct-metadata-schema_kit_2024
- cite: KIT Data Manager / NFFA-Europe contributors (2025, last commit 2025-09-25). Lab CT metadata schema (JSON Schema draft 2020-12): "lab_CT.json". Metadata-Schemas-for-Materials-Science repository, https://github.com/kit-data-manager/Metadata-Schemas-for-Materials-Science/blob/main/CT/lab_CT.json ; served at https://metarepo.nffa.eu/api/v1/schemas/lab_ct (year in slug approximate)
- lang: en
- type: standard
- tier: T3
- copyright: PD (CC0-1.0, repository LICENSE)
- read-copy: https://metarepo.nffa.eu/api/v1/schemas/lab_ct (saved library/lab-ct-metadata-schema_kit_2024.json); property names listed with jq
- found: 2026-11-08 follow-up from nano-ct-ontology-eln_kirchner_2026
- areas: P0-04, P0-12
- summary: Community JSON Schema describing one micro- or nano-CT measurement on a laboratory X-ray-tube instrument (also usable for SEM-based X-ray CT); the closest item found to a vendor-neutral metadata list for lab CT.
  Required top level: title, technique, parents (links to related records), measurement purpose, start and end time, program (acquisition software and version), user, instrument and data.
  Source fields: tube identity, anode type and material, target material, thickness, shape and tilt angle, voltage, current or power setting, focal-spot mode, target current and drift correction, source drift, characteristic line and energy, and an X-ray energy spectrum field.
  Beam and optics: beam geometry (cone, parallel and others), divergence angle, filters (material and thickness, up to two plus additional), collimator, monochromator, energy filter, lenses, zone plates and phase rings for X-ray microscopes.
  Geometry and scaling: source-to-object and object-to-detector distances, geometric and optical magnification, stage motor hierarchy and positions with drift and shift, and system scaling with measured and reference scaling factors and an adjust-system-scaling flag.
  Detector: type, manufacturer and ID, dimensions, pixel size, sensor material and thickness, binning, bit depth, camera gain, cooling temperature, energy threshold, bad-pixel map.
  Acquisition: number of projections, start, end and step angle, blind angle, exposure per frame, frames averaged per projection, number of dark and bright (flat) images, frame skip, total acquisition time, counts per projection, scanning mode, large field of view.
  Reconstruction and data: algorithm, software and version, projection padding and filter, ROI, cropping, number of slices, image and volume pixel size per axis with uncertainty fields, grey-value representation, bit-depth conversion range, file formats, header name, location and size (i.e. RAW plus header), image correction flags.
  Environment: room temperature and humidity, sample environment and in situ cells (furnace, load frame, flow, corrosion, cooling and others).
- concepts: JSON Schema 2020-12, lab CT metadata, system scaling / scaling factor, source drift, focal spot mode, filter material and thickness, geometric magnification, SOD/ODD, dark and bright images, blind angle, grey-value representation, voxel size uncertainty, NFFA metadata repository, KIT Data Manager
- inputs/outputs: JSON metadata record per CT measurement
- stated-limitations: none stated in the schema text read; field semantics are short descriptions only.
- follow-up: sibling schemas in the same repository (synchrotron CT, SEM); Joseph et al. 2021 SEM metadata schema

### core-imaging-library-part1_jorgensen_2021
- cite: Jørgensen, J.S.; Ametova, E.; Burca, G.; Fardell, G.; Papoutsellis, E.; Pasca, E.; Thielemans, K.; Turner, M.; Warr, R.; Lionheart, W.R.B.; Withers, P.J. (2021). Core Imaging Library — Part I: a versatile Python framework for tomographic imaging. Phil. Trans. R. Soc. A 379(2204):20200192. doi:10.1098/rsta.2020.0192
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=8255949 (PMC8255949)
- found: 2026-11-08 OpenAlex search "Core Imaging Library CIL tomographic imaging acquisition geometry"
- areas: P0-04, P2 (software)
- summary: Open-source reconstruction framework paper; recorded here only for what it says about data formats and the split of geometry metadata (algorithms and software belong to P1/P2).
  States that tomographic data come in formats that depend on instrument manufacturer or facility; the library's readers return projection data with geometry attached for two named vendor formats, for NeXus files written by the library itself and for TIFF stacks (TIFF stacks need the geometry to be supplied separately); other formats are read through DXchange (Data Exchange) and the geometry built by hand; writing is to NeXus or TIFF stacks.
  Geometry is held in two objects: an acquisition geometry (parallel or cone beam, 2D or 3D, detector size and pixel count, projection angles, configurable source, detector and rotation-axis positions and directions, which also covers tilted-axis laminography) and an image geometry (number and size of voxels of the reconstruction volume).
  Pre-processing steps listed include binning, flat- and dark-field normalisation, centre-of-rotation offset estimation and correction, padding, slicing, masking and ring removal; the paper notes the rotation axis can rarely be aligned perfectly with the detector.
- concepts: AcquisitionGeometry, ImageGeometry, AcquisitionData/ImageData, dimension labels, centre-of-rotation offset, flat/dark normalisation, laminography geometry, NeXus export, TIFF stack reader, DXchange
- stated-limitations: native readers limited to the listed formats; others need manual geometry.
- implementations-mentioned: CIL (open source); ASTRA Toolbox and TIGRE as back-ends; DXchange; vendor formats are named only as read
- follow-up: CIL Part II (doi:10.1098/rsta.2020.0193); ASTRA vector geometry (van Aarle et al. 2016, doi:10.1364/OE.24.025129)

### astra-toolbox-fast-flexible_vanaarle_2016
- cite: van Aarle, W.; Palenstijn, W.J.; Cant, J.; Janssens, E.; Bleichrodt, F.; Dabravolski, A.; De Beenhouwer, J.; Batenburg, K.J.; Sijbers, J. (2016). Fast and flexible X-ray tomography using the ASTRA toolbox. Optics Express 24(22):25129–25147. doi:10.1364/OE.24.025129
- lang: en
- type: journal
- tier: T1
- copyright: FR (repository copy, OpenAlex licence "other-oa"; Optica open-access journal)
- read-copy: https://ir.cwi.nl/pub/24770/24770D.pdf (CWI repository)
- found: 2026-11-08 follow-up from cone-beam-ct-walnut-data-collection_dersarkissian_2019 and core-imaging-library-part1_jorgensen_2021
- areas: P0-04, P1 (reconstruction), P2 (software)
- summary: Open-source (GPLv3) reconstruction toolbox paper; recorded here for its two ways of describing projection geometry, which define what geometric metadata a projection data set must carry.
  Default form for circular cone beam: five parameter sets (detector pixel count, detector pixel size, source-to-rotation-centre distance, rotation-centre-to-detector distance, list of projection angles), with the detector assumed perpendicular to and centred on the source–rotation-centre line; this form cannot express non-circular trajectories or common misalignments such as detector tilt or detector shift without interpolating the projections, which the authors say introduces inaccuracies.
  Vector form: each projection is described by four 3D vectors in the volume frame (source position S, detector centre D, detector pixel axes U and V whose lengths are the pixel sizes), i.e. 12 numbers per projection, so tilt, shift, laminography and arbitrary trajectories are modelled directly; a worked example builds the vectors from angles, source–object and object–detector distances and detector pixel sizes.
- concepts: projection geometry, volume geometry, parallel/fan/cone beam, circular trajectory, vector-based geometry (cone_vec, parallel3d_vec), source position S, detector centre D, detector axes U/V, detector tilt and shift, laminography, SOD/ODD
- inputs/outputs: projection data plus geometry description → reconstructed volume
- stated-limitations: vector geometry requires the user to compute trajectories carefully (as stated).
- implementations-mentioned: ASTRA Toolbox (GPLv3, MATLAB and Python interfaces)
- follow-up: Phase 1 entries on reconstruction and geometric calibration

### ctsimu-scenario-file-format_bam_2023
- cite: WIPANO CTSimU Project (2023). CTSimU Scenario Descriptions — a data format specification in JSON, version 1.2 (2023-09-05). BAM, Berlin (project 03TNH026A). https://bamresearch.github.io/ctsimu-scenarios/
- lang: en
- type: standard
- tier: T2 (open project specification; government-funded project with national-institute participation; not a formal standard)
- copyright: OL:Apache-2.0 (stated on the title page: "free to use"; repository BAMresearch/ctsimu-scenarios is Apache-2.0)
- read-copy: https://bamresearch.github.io/ctsimu-scenarios/ctsimu-scenarios_1.2.pdf (local: library/ctsimu-scenario-file-format_bam_2023.pdf, .txt)
- found: 2026-11-09 snowball: openCTJSON named in advanct-final-publishable-report_euramet_2021 (P0-09) → WebSearch "openCTJSON BAM geometry reconstruction" → CTSimU repository
- areas: P0-04, P0-08, P0-09, P0-11
- summary: JSON file format meant both to document a real industrial CT scan (every parameter with value, unit, standard uncertainty and drifts) and to describe a virtual scan completely for simulation.
  Sections: file, environment (atmosphere material, temperature), geometry (source, detector, stage), detector, source, samples, acquisition, materials, software-specific settings; plus a separate "metadata" JSON that documents the resulting projection and tomogram files.
  Geometry is free-form: a right-handed world frame in which source, detector and stage each get a centre point and two orthogonal basis vectors (u, w; v follows), so tilts and offsets are expressed directly rather than through a fixed set of circular-scan parameters.
  Non-ideal motion is described by ordered "deviations" (translations or rotations about named world/local/sample axes or arbitrary vectors, with optional pivot) and by per-parameter "drifts" (absolute per-frame deviations from frame 0, given inline or from a one-column CSV, linearly interpolated if fewer than frames); each carries a flag "known_to_reconstruction".
  Helical and other trajectories are expressed as drifts on top of the circular stage rotation; the project derives projection matrices for reconstruction from the description.
  Detector: pixel count and pitch, bit depth, integration and dead time, image lag (after ASTM E2597 GlobalLag1f), grey-value response (min/max, linear factor/offset on deposited energy, or CSV curve), quantum-efficiency curve, SNR or noise curve, gain mode (documentation only), basic spatial resolution or MTF CSV, bad-pixel map, scintillator, window and front/rear filters.
  Source: voltage and current, target material/type/thickness and angles, spot profile (Gaussian sigmas, 2D image or 3D RAW volume), spectrum CSV (photons per s·sr·mA per energy bin, filtered by the tube window but not by external filters), window and filter stacks.
  Acquisition: start/stop angle, CW/CCW, stop-and-go vs continuous, number of projections, whether the final angle is included, frame averaging, dark/flat counts and averaging and whether projections are already corrected, binning, scatter.
  Materials: density and composition by formula and mass fraction.
  Referred data: CSV/TSV for 1D curves; TIFF or RAW for 2D/3D, RAW described by type, dimensions, endianness and header size, with row-first index order stated explicitly.
- concepts: scenario description, world/local/stage/sample coordinate systems ({x,y,z}, {u,v,w}, {r,s,t}), centre + basis-vector placement, deviation, drift, known_to_reconstruction, stop&go vs continuous scan, include_final_angle, projection matrix, metadata file, MSB0 byte order note, RAW header size
- inputs/outputs: JSON scenario + CSV/TIFF/RAW side files → simulation input or documentation of a real scan; metadata JSON linking projection file patterns (printf-style numbering), dark/flat files, tomogram file, voxel size and the scenario
- materials/conditions: worked example is a glass-ceramic tetrahedron with an aluminium frame, tilted detector and wobbling axis
- stated-limitations: no fixed coordinate convention (only right-handedness); binning operation left to software; gain parameter informational only
- implementations-mentioned: aRTist CTSimU module and CTSimU toolbox (BAM, open source; Phase 2); example scenarios in the GitHub repository; openCTJSON named in the AdvanCT report as a related reconstruction-geometry exchange format (no specification text found yet)
- follow-up: ASTM E2597 (designation only; P0-08); openCTJSON specification; CTSimU toolbox (Phase 2); ctsimu2-realistic-simulation_reuter_2023 (P0-08)

### 2detect-ct-dataset-machine-learning_kiss_2023
- cite: Kiss, M. B.; Coban, S. B.; Batenburg, K. J.; van Leeuwen, T.; Lucka, F. (2023). 2DeteCT — A large 2D expandable, trainable, experimental Computed Tomography dataset for machine learning. Scientific Data 10:576. doi:10.1038/s41597-023-02484-6
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: PMC10477177 via NCBI efetch (publisher version; local: library/2detect-ct-dataset-machine-learning_kiss_2023.txt)
- found: 2026-11-09 snowball: follow-up of cone-beam-ct-walnut-data-collection_dersarkissian_2019
- areas: P0-04, P0-11
- summary: Data descriptor of 5,000 fan-beam slices acquired on a laboratory cone-beam micro-CT by reading out only the central detector row, in three acquisition modes (low-noise, high-noise, beam-hardening/no filter) plus out-of-distribution slices.
  Recorded for its packaging and metadata conventions, not for its samples (a mix of dried plant material and stones; the sample type is out of project scope, the conventions transfer).
  Packaging: one folder per slice and mode, each with sinogram.tif (uint16, all 3,601 projections over 360° stacked), dark.tif, flat1.tif and flat2.tif (flats before and after each batch), reconstruction.tif (float32) and segmentation.tif (uint8); raw and derived data split into separate Zenodo deposits with their own DOIs.
  The acquisition table gives tube voltage and power, filter stack (Sn 0.1, Cu 0.2, Al 0.5 mm), exposure, effective detector pixel size (74.8 µm), SOD and SDD (431.020 and 529.000 mm) with a note that these are derived from motor readings, number of projections and angular increment.
  Notes that the scanner keeps log files of every scan for traceability and that file count, names and dimensions were checked by script; one raw projection file per angle was originally written (540 million files in total) before being merged into sinograms.
- concepts: fan-beam from central detector row, sinogram TIFF, dark/flat fields before and after batch, motor-reading-derived geometry, magnification factor, out-of-distribution data, split raw vs derived deposits
- inputs/outputs: raw photon counts (uint16 TIFF) → reference reconstructions (float32 TIFF) and segmentations
- materials/conditions: FleX-ray lab scanner (90 kV, 90 W max), 1,912 detector pixels used, 60.95 µm resolution as stated
- stated-limitations: geometry values are motor readings translated into physical quantities, not independently calibrated (as stated in the table footnote)
- implementations-mentioned: Python scripts for sinogram production, reconstruction and segmentation; imageio; ImageJ named as reader
- follow-up: FleX-ray scanner paper (Coban et al. 2020, "Explorative imaging and its implementation at the FleX-ray Laboratory", doi:10.3390/jimaging6040018)

### photon-counting-cone-beam-dataset_zhou_2025
- cite: Zhou, E.; Li, W.; Xu, W.; Wan, K.; Lu, Y.; Chen, S.; Zheng, G.; Xie, T.; Liu, Q. et al. (2025). A cone-beam photon-counting CT dataset for spectral image reconstruction and deep learning. Scientific Data 12:1955. doi:10.1038/s41597-025-06246-4
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: PMC12714755 via NCBI efetch (publisher version; local: library/photon-counting-cone-beam-dataset_zhou_2025.txt)
- found: 2026-11-09 WebSearch "OpenCT reconstruction file format JSON projection matrices cone beam" (search for openCTJSON lead)
- areas: P0-04, P0-08
- summary: Data descriptor for a micro photon-counting CT (two energy thresholds) data set: raw multi-energy projections, acquisition geometry, detector calibration tables and calibration-phantom projections, plus reconstruction code.
  Recorded for the metadata an energy-resolving detector adds: energy thresholds (15 and 30 keV), per-threshold projections, flat-field calibration from slab stacks of PMMA and aluminium per energy bin; geometry given as SID and SDD (140 and 325 mm), continuous scan, 1,440 views per orbit, four circular orbits at different bed positions.
  Reconstructions are converted to Hounsfield units from a water-cylinder pre-scan and stored as DICOM; the samples are biological (walnuts) and the HU convention is medical, so only the detector-metadata and packaging aspects transfer.
- concepts: photon-counting detector (PCD), energy threshold, energy bin, multi-energy flat field, calibration table, multiple circular orbits, HU conversion, DICOM output
- inputs/outputs: raw two-threshold projections + calibration tables → corrected projections → reconstructions and material decompositions
- materials/conditions: 80 kV, 200 µA, 0.5 mm Al filter, 100 µm PCD pixels, 2063 × 505 effective pixels (as stated)
- stated-limitations: rows cropped at detector edges to avoid marginal artefacts (as stated)
- implementations-mentioned: reconstruction code deposited with the data on Zenodo
- follow-up: none

### core-imaging-library-part2_papoutsellis_2021
- cite: Papoutsellis, E.; Ametova, E.; Delplancke, C.; Fardell, G.; Jørgensen, J. S.; Pasca, E.; Turner, M.; Warr, R.; Lionheart, W. R. B.; Withers, P. J. (2021). Core Imaging Library — Part II: multichannel reconstruction for dynamic and spectral tomography. Phil. Trans. R. Soc. A 379:20200193. doi:10.1098/rsta.2020.0193
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: PMC8255950 via NCBI efetch (publisher version; local: library/core-imaging-library-part2_papoutsellis_2021.txt)
- found: 2026-11-09 snowball: follow-up of core-imaging-library-part1_jorgensen_2021
- areas: P0-04, P1
- summary: Second part of the CIL description, on reconstruction of multichannel data (colour, dynamic/time-resolved and hyperspectral/energy-resolved tomography).
  For data description the relevant point is small: the acquisition geometry object gains a channel dimension (set_channels) next to source/detector positions, panel size and angle list, and subsets of the angle list are sliced into their own geometries for stochastic algorithms; energy channels are otherwise carried as array index, not as a physical energy axis in the geometry.
  The algorithmic content (vectorial TV, TGV, SPDHG) belongs to Phase 1.
- concepts: multichannel acquisition geometry, channel axis, dynamic CT, spectral CT, energy-sensitive pixelated detector, data subsets
- inputs/outputs: multichannel sinograms + acquisition geometry → multichannel reconstructions
- stated-limitations: regularisation parameters chosen by hand in the examples (as stated)
- implementations-mentioned: CIL (open source), ASTRA and TIGRE back-ends
- follow-up: Phase 1 areas for the algorithms

### rtk-3d-circular-geometry_rtk_2026
- cite: RTK Consortium (2026). 3D projection geometry (ThreeDCircularProjectionGeometry). RTK user documentation, RTK 2.7. https://docs.openrtk.org/en/latest/documentation/docs/Geometry.html ; background: Rit, S.; Brousmiche, S.; Finet, J.; Sharp, G. C.; Steininger, P. (2024). Reconstruction Toolkit (RTK) v2, an Insight Toolkit (ITK) module for tomographic reconstruction. Proc. ICCR 2024, Lyon, pp. 641–644. HAL hal-04753304
- lang: en
- type: web
- tier: T3 (documentation of an open-source project; the RTK v2 paper is T2)
- copyright: OL:Apache-2.0 (repository RTKConsortium/RTK, LICENSE.TXT); the HAL copy of the paper carries the HAL deposit authorisation only → FR
- read-copy: https://docs.openrtk.org/en/latest/documentation/docs/Geometry.html (local: library/rtk-3d-circular-geometry_rtk_2024.html); https://hal.science/hal-04753304/document (local: library/reconstruction-toolkit-rtk-v2_rit_2024.pdf, .txt)
- found: 2026-11-09 snowball for the B2 scope addition (projection-geometry conventions); RTK named alongside ASTRA and TIGRE in core-imaging-library-part1_jorgensen_2021 context; HAL API search "Reconstruction Toolkit" Rit
- areas: P0-04, P1
- summary: Describes a third geometry-description convention between "few circular parameters" and ASTRA's free 12-number vectors: nine named parameters per projection, stored per projection only when they vary.
  Parameters: SourceToIsocenterDistance, SourceToDetectorDistance, GantryAngle (rotation about y), OutOfPlaneAngle (about x), InPlaneAngle (about z), SourceOffsetX/Y, ProjectionOffsetX/Y; Euler order ZXY; angles in degrees in files, radians internally, wrapped to 0–360°; distance unit not enforced (consistency left to the user, mm typical).
  Each projection also yields a 3×4 projection matrix; the XML geometry file stores the parameters (once if constant, per projection otherwise) plus the matrix "for information", checked for consistency on reading.
  Fixed frame = tomography frame with isocentre at origin, taken from the radiotherapy standard IEC 61217; SDD = 0 switches to parallel geometry; a cylindrical-detector radius is an optional parameter (added in v2 per the paper).
  Notes that parameter names need not match what a scanner reports; the project ships readers for several scanners' geometry files (named in the navigation only; vendor contents not recorded).
  The rotation axis is assumed to be y by some algorithms although the trajectory need not be strictly circular.
- concepts: ThreeDCircularProjectionGeometry, per-projection parameter set, projection matrix (3×4), IEC 61217 fixed/gantry/receptor coordinate systems, gantry angle, out-of-plane and in-plane detector angles, source and projection offsets, isocentre, SAD/SID naming, cylindrical detector, parallel-beam limit, ITK image origin/spacing/direction
- inputs/outputs: per-projection parameters ↔ XML geometry file ↔ projection matrices
- stated-limitations: no unit enforced for distances; only one geometry class; algorithms may assume a y rotation axis
- implementations-mentioned: RTK (Apache-2.0), ITK remote module, Python wheels itk-rtk; rtkshowgeometry viewer
- follow-up: IEC 61217 (radiotherapy equipment coordinates; medical, designation only if needed); ITK Software Guide (excluded, see excluded.md); Rit et al. 2014 J. Phys. Conf. Ser. 489:012079 (RTK v1; iopscience bot wall)

### tomosipo-3d-tomography-python_hendriksen_2021
- cite: Hendriksen, A. A.; Schut, D.; Palenstijn, W. J.; Viganò, N.; Kim, J.; Pelt, D. M.; van Leeuwen, T.; Batenburg, K. J. (2021). Tomosipo: fast, flexible, and convenient 3D tomography for complex scanning geometries in Python. Optics Express 29(24):40494–40513. doi:10.1364/OE.439909
- lang: en
- type: journal
- tier: T1
- copyright: FR (HAL deposit authorisation; Optica open-access terms of the published version not checked)
- read-copy: https://hal.science/hal-03722417/document (submitted/author version per HAL; local: library/tomosipo-3d-tomography-python_hendriksen_2021.pdf, .txt)
- found: 2026-11-09 snowball for the B2 scope addition (projection-geometry conventions); OpenAlex search "tomosipo"; follows astra-toolbox-fast-flexible_vanaarle_2016 terminology
- areas: P0-04, P1
- summary: Python layer over the ASTRA Toolbox whose main point is how acquisition geometry is represented and composed.
  Every geometry has two forms: a "simple" one for a standard trajectory (circular cone beam: angles, shape, size, source–origin and source–detector distances; single-axis parallel beam) and a "vector" one in which each time step has its own source position, detector centre and detector u/v vectors (cone_vec), or ray direction plus detector frame (parallel_vec).
  The volume also has a vector form (per-step position and w, v, u axes) so that a moving or rotating object can be expressed; ASTRA has no moving-volume geometry, so tomosipo converts it into equivalent projection-geometry vectors.
  Geometries are built by composing transforms (translation, rotation, scaling, reflection, perspective) with primitive geometries and can be subsampled or concatenated; they can be rendered (3D, SVG, video) to check them visually.
  States that computing source/detector vectors by hand with trigonometric formulas is tedious and error-prone, which motivates the composition approach; changing the centre of rotation is shown as a typical adjustment.
- concepts: simple vs vector geometry, cone_vec, parallel_vec, volume_vec, geometric transform composition, flexible volume geometry, subsampling and concatenation of geometries, geometry visualisation
- inputs/outputs: geometry objects + projection data arrays (NumPy, PyTorch, CuPy) → projection operator and reconstructions
- materials/conditions: examples on laboratory micro-CT and synchrotron data (synchrotron examples out of scope)
- implementations-mentioned: tomosipo (open source), ts_algorithms, ASTRA Toolbox, PyTorch, CuPy
- follow-up: Phase 2 (tomosipo licence and version)

### zstandard-compression-rfc8878_collet_2021
- cite: Collet, Y.; Kucherawy, M. (Ed.) (2021). Zstandard Compression and the 'application/zstd' Media Type. RFC 8878 (Informational; obsoletes RFC 8478). IETF. doi:10.17487/RFC8878
- lang: en
- type: standard
- tier: T2 (IETF informational RFC, not standards track — the RFC says so itself)
- copyright: FR (IETF Trust Legal Provisions, BCP 78; code components under Simplified BSD; no statement restricting use of the method found in the text)
- read-copy: https://www.rfc-editor.org/rfc/rfc8878.txt (local: library/zstandard-compression-rfc8878_collet_2021.txt)
- found: 2026-11-09 scope addition (IP status of codecs used inside data formats); Zstandard is a codec in the Zarr v3 codec set (zarr-v3-core-specification_zarr_2023) and an HDF5 registered filter
- areas: P0-04, P0-11
- summary: Byte-level description of the Zstandard lossless format, written so that it is independent of CPU type, operating system and file system and usable for streaming with bounded memory.
  Data consist of independent frames (magic number, frame header with window descriptor, optional dictionary id, optional content size, blocks, optional 32-bit content checksum from xxHash-64) and skippable frames for user metadata; blocks are raw, RLE or compressed (Huffman-coded literals plus FSE-coded sequences with repeat offsets).
  Defines a dictionary format; decoders are recommended to support windows of at least 8 MB for interoperability; registers the media type application/zstd and the +zstd suffix.
  Relevant to archival and reproducibility because the format, not a particular library, is specified, and because it carries an integrity checksum per frame.
- concepts: frame, skippable frame, block (raw, RLE, compressed), window size, dictionary id, content checksum (xxHash-64), FSE (finite state entropy), Huffman coding, repeat offsets
- inputs/outputs: arbitrary byte stream ↔ zstd frames
- stated-limitations: informational, not standards track; decoder memory limits are implementation-chosen; decompressors must guard against malicious input (security considerations)
- implementations-mentioned: reference implementation (zstd library) referred to in the RFC
- follow-up: Blosc and LZ4 format specifications; HDF5 registered filter list; Zarr v3 codec specifications

### lz4-frame-format_collet_2020
- cite: Collet, Y. (2013–2026). LZ4 Frame Format Description (version 1.6.5) and LZ4 Block Format Description (revised 2026-10-26). lz4 project documentation, doc/lz4_Frame_format.md and doc/lz4_Block_format.md. https://github.com/lz4/lz4/tree/dev/doc
- lang: en
- type: web
- tier: T3 (format specification maintained by an open-source project)
- copyright: FR (frame description: permission to copy and distribute for any purpose without charge, with the notice preserved and changes marked; block description carries no separate notice; no statement restricting use of the method found)
- read-copy: https://raw.githubusercontent.com/lz4/lz4/dev/doc/lz4_Frame_format.md and lz4_Block_format.md (local: library/lz4-frame-format_collet_2020.md, library/lz4-block-format_collet_2020.md)
- found: 2026-11-09 scope addition (IP status of codecs used inside data formats); LZ4 is a Blosc sub-codec and an HDF5 registered filter
- areas: P0-04, P0-11
- summary: Two short documents that define the LZ4 format independently of any implementation.
  Block format: an LZ77-type byte-oriented sequence of literals plus match copies (token with literal and match lengths, little-endian 2-byte offset), no entropy coder, no framing; end-of-block rules stated.
  Frame format: magic number, frame descriptor (flags for block independence, block checksum, content size, content checksum, dictionary id; maximum block size 64 KB–4 MB; one-byte header checksum), data blocks (uncompressed flag in the size field), end mark, optional xxHash-32 content and block checksums; skippable frames carry user data; random access is explicitly not a goal.
  A legacy frame format (fixed 8 MB blocks, no checksum) is described and marked as not to be used by new compressors.
- concepts: LZ4 block, sequence, token, literals, match offset, frame descriptor, block independence, content checksum, block checksum, skippable frame, legacy frame, xxHash-32
- inputs/outputs: byte stream ↔ LZ4 frames or raw blocks
- stated-limitations: no random access within a frame; legacy format too restrictive (as stated)
- implementations-mentioned: lz4 reference library (BSD-2-Clause per the project; not read)
- follow-up: Blosc2 format specification

### blosc2-chunk-format_blosc_2026
- cite: Blosc Development Team (2026). Blosc/Blosc2 Chunk Format (README_CHUNK_FORMAT.rst) and Blosc2 Contiguous Frame Format (README_CFRAME_FORMAT.rst). c-blosc2 repository, main branch, read 2026-11-09. https://github.com/Blosc/c-blosc2
- lang: en
- type: web
- tier: T3 (format description maintained by an open-source project)
- copyright: OL:BSD-3-Clause (repository LICENSE.txt "BSD License"; no separate notice on the format documents; no statement restricting use found)
- read-copy: https://raw.githubusercontent.com/Blosc/c-blosc2/main/README_CHUNK_FORMAT.rst and README_CFRAME_FORMAT.rst (local: library/blosc2-chunk-format_blosc_2026.rst, library/blosc2-frame-format_blosc_2026.rst)
- found: 2026-11-09 scope addition (codecs inside data formats); Blosc named as an OME-Zarr chunk codec in ome-zarr-cloud-optimized_moore_2023 and part of the Zarr v3 codec set
- areas: P0-04, P0-11
- summary: Byte layout of Blosc, a meta-compressor that splits a chunk into blocks, applies a filter pipeline and hands each block to an inner codec.
  Chunk: 16-byte Blosc1 header (format version, inner-codec format version, flags, type size, uncompressed size, block size, compressed size) extended in Blosc2 by 16 or 32 bytes with a six-slot filter pipeline and per-filter metadata, a user-defined codec id and codec metadata; "lazy" chunks keep only offsets plus a trailer for reading from storage; special-value chunks (runs of zeros, NaN, uninitialised) need no data.
  Filters: byte shuffle, bit shuffle, delta, truncate-precision (a lossy step), plus registered and user-defined ids; inner codecs: BloscLZ, LZ4/LZ4HC, zlib, Zstandard, user-defined (slot 2, formerly Snappy, is now free).
  Contiguous frame: msgpack-encoded header (magic "b2frame", sizes, type, block and chunk sizes, codec flags), chunk section with offsets, and a trailer holding variable-length user metadata; fixed-size "metalayers" in the header carry structure such as N-dimensional shape.
  All non-msgpack integers little endian; msgpack integers big endian.
- concepts: meta-compressor, chunk, block, filter pipeline, byte shuffle, bit shuffle, delta filter, truncate precision (lossy), lazy chunk, special-value chunk, contiguous frame (cframe), super-chunk, metalayer, variable-length metadata (vlmeta), msgpack
- inputs/outputs: typed array buffers ↔ Blosc chunks and frames
- stated-limitations: version-dependent header layout (Blosc1 vs Blosc2 extended header)
- implementations-mentioned: c-blosc2 library; python-blosc2 (not read)
- follow-up: bitshuffle (Masui et al. 2015, doi:10.1016/j.ascom.2015.07.002); HDF5 registered filter list

### hdf5-registered-filter-plugins_hdfgroup_2026
- cite: The HDF Group (2026). Registered HDF5 Filter Plugins. hdf5_plugins repository, docs/RegisteredFilterPlugins.md, read 2026-11-09. https://github.com/HDFGroup/hdf5_plugins/blob/master/docs/RegisteredFilterPlugins.md
- lang: en
- type: web
- tier: T3 (registry maintained by the non-profit steward of an open format)
- copyright: FR (repository COPYING applies to the code; the registry page carries no separate notice)
- read-copy: https://raw.githubusercontent.com/HDFGroup/hdf5_plugins/master/docs/RegisteredFilterPlugins.md (local: library/hdf5-registered-filter-plugins_hdfgroup_2026.md)
- found: 2026-11-09 follow-up of hdf5-file-format-specification-4_hdfgroup_2026 ("registered filter plug-ins list"); WebSearch "HDF5 registered filter plugins list"
- areas: P0-04, P0-11
- summary: The authoritative registry of HDF5 filter identifiers. A dataset's filter pipeline in the file stores only these numeric ids and parameters, so a reader must have a plugin for each id; the registry is what maps ids to codecs.
  Id ranges: 0–255 predefined by the library (e.g. deflate, shuffle, Fletcher-32, szip, n-bit, scale-offset), 256–511 temporary testing, 512–32,767 assigned by The HDF Group to third-party plugins, 32,768–65,535 private and untracked.
  Registered ids met in imaging/volume contexts include Blosc 32001, LZ4 32004, CBF 32006, bitshuffle 32008, JPEG-LS 32012, zfp 32013, fpzip 32014, Zstandard 32015, B³D 32016, SZ 32017, JPEG 32019, BitGroom 32022, Granular BitRound 32023, SZ3 32024, Blosc2 32026, SPERR 32028, TERSE/PROLIX 32029, JPEG2000 32031, BitRound 32032, HTJ2K 32033; several of them are lossy or quantising (zfp, SZ, SZ3, SPERR, BitGroom, BitRound, FFMPEG, JPEG).
  Each entry lists maintainer, repository, the meaning of the filter parameters (cd_values) and a licence link; the licences range from BSD/MIT/GPL to at least one proprietary end-user licence, so the licence of each codec has to be checked separately.
- concepts: filter pipeline, filter id, plugin, cd_nelmts/cd_values, dynamically loaded filters, lossless vs lossy (error-bounded, quantisation) filters
- inputs/outputs: chunked dataset bytes ↔ filtered chunks, identified by filter id in the dataset's object header
- stated-limitations: the registry gives no guarantee about plugins; help is from each maintainer
- implementations-mentioned: hdf5plugin (Python), h5py, PyTables, netCDF (as users of particular filters; not read)
- follow-up: HDF5 dynamically loaded filters RFC (support.hdfgroup.org); zfp (Lindstrom 2014, doi:10.1109/TVCG.2014.2346458) and SZ papers for Phase 1 if lossy compression of volumes is studied

### zarr-v2-storage-specification_zarr_2016
- cite: Zarr Developers (2016, with later clarifications). Zarr Storage Specification Version 2 (status: superseded by v3). https://zarr-specs.readthedocs.io/en/latest/v2/v2.0.html
- lang: en
- type: standard
- tier: T3 (community specification)
- copyright: OL:CC-BY-4.0 (zarr-specs repository licence, as recorded for zarr-v3-core-specification_zarr_2023; no restriction statement in the page)
- read-copy: https://zarr-specs.readthedocs.io/en/latest/v2/v2.0.html (local: library/zarr-v2-storage-specification_zarr_2016.html)
- found: 2026-11-09 follow-up of zarr-v3-core-specification_zarr_2023 and ome-zarr-cloud-optimized_moore_2023
- areas: P0-04, P0-11
- summary: The earlier Zarr layout, still common in existing data (OME-NGFF up to 0.4 is built on it).
  An array is a key–value store: ".zarray" JSON (zarr_format, shape, chunks, dtype as NumPy-style string with mandatory byte order such as "<f4", compressor object with an "id" or null, fill_value with JSON encodings for NaN and infinities, order "C" or "F" inside each chunk, filters list or null, optional dimension_separator "." or "/"), optional ".zattrs" for user attributes, ".zgroup" for groups; chunks stored under keys such as "0.0" or "0/0".
  All chunks have the same shape (edge chunks padded); missing chunks read as fill_value (undefined if null).
  Codec ids refer to an external registry (numcodecs) rather than to the specification itself; the example uses a delta filter and a Blosc/LZ4 compressor.
  Differences from v3 (zarr-v3-core-specification_zarr_2023): one JSON per array/group in v3 (zarr.json), codec chain incl. array-to-bytes step, sharding, explicit dimension names; v2 has no sharding and no dimension names.
- concepts: .zarray, .zattrs, .zgroup, dtype string with byte order, compressor, filters, fill_value, C/F order, dimension_separator, logical path normalisation, chunk key
- inputs/outputs: N-dimensional array ↔ JSON metadata + one stored object per chunk
- stated-limitations: superseded by v3 (as stated)
- implementations-mentioned: zarr-python, numcodecs (not read)
- follow-up: N5 specification; numcodecs codec ids (Phase 2)

### n5-specification_saalfeld_2026
- cite: Saalfeld, S. et al. (2017–2026). N5 — file-system specification version 4.0.0 (README of the N5 API repository). https://github.com/saalfeldlab/n5
- lang: en
- type: web
- tier: T3 (specification in the README of an open-source project)
- copyright: OL:BSD-2-Clause (LICENSE.md, Copyright 2017–2026 S. Saalfeld); no restriction statement
- read-copy: https://raw.githubusercontent.com/saalfeldlab/n5/master/README.md (local: library/n5-specification_saalfeld_2026.md)
- found: 2026-11-09 follow-up of ome-zarr-cloud-optimized_moore_2023 and zarr-v3-core-specification_zarr_2023 ("N5 specification")
- areas: P0-04
- summary: A chunked N-dimensional array container in which every group is a directory with an optional attributes.json, and a dataset is a group with mandatory attributes dimensions, blockSize, dataType and compression (raw, gzip, zlib, bzip2, xz, lz4; extensible, e.g. Blosc and Zstandard add-ons).
  Chunks are files in a directory tree named by grid position (e.g. 0/4/1/7), may be missing (sparse), may not exceed 2 GB, and end chunks may be smaller (unlike Zarr v2, which pads edge chunks).
  Each chunk starts with a small big-endian header (mode: default, varlength or object; number of dimensions; size per dimension; optional element count) followed by big-endian data; the specification version is stored as the "n5" attribute of the root group.
  The API is backend-neutral (file system, HDF5, Zarr, cloud object stores via separate backends).
  The README does not state the axis order of dimensions relative to memory layout (open question for conversion to and from Zarr).
- concepts: N5 group, attributes.json, dataset attributes (dimensions, blockSize, dataType, compression), chunk header (mode, ndim, block dimensions), sparse datasets, varlength chunks, backend
- inputs/outputs: N-dimensional tensors + JSON attributes ↔ directory tree of chunk files
- stated-limitations: chunk size limit 2 GB; data types limited to listed integers, floats and object
- implementations-mentioned: n5 (Java), n5-hdf5, n5-zarr, n5-google-cloud, n5-aws-s3, n5-blosc, n5-zstandard (not read)
- follow-up: none

### nifti-2-format_nifti_2011
- cite: NIfTI Data Format Working Group (2011). NIfTI-2 format — a 64-bit update to the NIfTI format (approved 2011-03-16). NITRC document. https://www.nitrc.org/docman/view.php/26/1302/nifti2_doc.html
- lang: en
- type: standard
- tier: T3 (community format definition)
- copyright: FR (no notice on the page; NIfTI-1 itself is a US-government-sponsored public-domain definition, nifti-1-data-format_cox_2004)
- read-copy: https://www.nitrc.org/docman/view.php/26/1302/nifti2_doc.html (local: library/nifti-2-format_nifti_2011.html)
- found: 2026-11-09 follow-up of nifti-1-data-format_cox_2004 ("NIfTI-2 (64-bit fields)"); WebSearch "NIfTI-2 format nifti2.h header 540 bytes"
- areas: P0-04
- summary: Extends NIfTI-1 to 64-bit sizes without adding fields: dim[8] and vox_offset become int64, pixdim, scaling (scl_slope, scl_inter), calibration range, quaternion and sform rows become double, codes become int, magic grows to 8 bytes; seldom-used legacy fields are dropped and fields reordered for 8-byte alignment.
  Header size 540 bytes (sizeof_hdr = 540 vs 348), extension flag in bytes 541–544, so data start stays 16-byte aligned; NIfTI-1 and NIfTI-2 are told apart, and byte order detected, from the first four bytes.
  Same file layouts as NIfTI-1 (.nii, .hdr/.img pair, gzipped); the 16-bit dimension limit of NIfTI-1 (32,767 per axis) is the stated reason for the change — relevant to large industrial CT volumes stored as NIfTI.
- concepts: sizeof_hdr 348/540, int64 dim, double pixdim, vox_offset, qform/sform, scl_slope/scl_inter, magic "n+2", header extension, byte-order detection
- inputs/outputs: N-D image + affine header ↔ .nii file
- stated-limitations: not bitwise compatible with NIfTI-1; NIfTI-1 remains the default output in many tools (as stated in 2011)
- implementations-mentioned: niftilib; list of neuro-imaging packages that agreed to support it (named only)
- follow-up: none

### fits-standard-4-0_iau_2018
- cite: IAU FITS Working Group (2016; language-edited 2018). Definition of the Flexible Image Transport System (FITS), The FITS Standard, Version 4.0 (updated 2016-07-22; language-edited 2018-08-13). International Astronomical Union, Commission B2. https://fits.gsfc.nasa.gov/fits_standard.html
- lang: en
- type: standard
- tier: T1 (formal standard of an international scientific union, maintained since 1981)
- copyright: FR (no copyright or use notice in the document; distributed by the NASA FITS Support Office)
- read-copy: https://fits.gsfc.nasa.gov/standard40/fits_standard40aa-le.pdf (local: library/fits-standard-4-0_iau_2018.pdf, .txt)
- found: 2026-11-09 seed lead "FITS standard 4.0 (NASA)"; follow-up of bigtiff-format-description_loc_2024 (LoC pages for FITS)
- areas: P0-04, P0-11
- summary: A self-describing archival format from astronomy, recorded because it is one of the few image formats with an explicit permanence rule and a long track record: "any structure that is a valid FITS structure shall remain a valid FITS structure at all future times" (§ 3.7, paraphrased; deprecation allowed, invalidation not).
  Structure: 2880-byte blocks; header of 80-character ASCII keyword records (restricted ASCII set), followed by big-endian binary data; primary array plus extensions (IMAGE, ASCII TABLE, BINTABLE), multi-extension files.
  Data typing and scaling: BITPIX (8, 16, 32, 64 integer; −32, −64 IEEE float); physical value = BZERO + BSCALE × stored value, with BZERO offsets used to store unsigned integers; BLANK for undefined integer pixels; units recommended in an IAU-style unit string syntax.
  World coordinates: WCS keywords (CRPIX reference pixel, CRVAL value, CDELTi or PCi_j / CDi_j matrices, CTYPE, CUNIT) map pixel indices to physical axes, with alternate descriptions; a time-coordinate chapter.
  Tiled image compression convention (tiles compressed separately; ZBITPIX/ZNAXIS keywords; quantisation of floats with optional dithering, ZQUANTIZ) with Rice, gzip, IRAF/PLIO and H-compress listed; a CHECKSUM/DATASUM convention for integrity, with implementation guidelines.
- concepts: 2880-byte block, keyword record, HDU (header–data unit), primary array, IMAGE/BINTABLE extension, BITPIX, BSCALE/BZERO, BLANK, WCS (CRPIX, CRVAL, CDELT, PC, CD, CTYPE, CUNIT), tiled image compression, quantisation/dithering, CHECKSUM/DATASUM, permanence rule ("once FITS, always FITS")
- inputs/outputs: N-dimensional arrays and tables + ASCII header ↔ .fits file
- stated-limitations: header keywords limited to 8-character names and restricted ASCII; the standard defines structure, conventions for specific domains are registered separately
- implementations-mentioned: example C code for the checksum (Appendix J); CFITSIO referred to for compression conventions
- follow-up: FITS registry of conventions (fits.gsfc.nasa.gov/fits_registry.html)

### pmd-core-ontology-interoperability_bayerlein_2024
- cite: Bayerlein, B.; Schilling, M.; Birkholz, H.; Jung, M.; Waitelonis, J.; Mädler, L.; Sack, H. (2024). PMD Core Ontology: Achieving semantic interoperability in materials science. Materials & Design 237:112603. doi:10.1016/j.matdes.2023.112603
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (statement printed in the PDF; OpenAlex lists CC BY-NC-ND for the publisher page — the PDF statement was taken)
- read-copy: https://publikationen.bibliothek.kit.edu/1000169236/152442804 (KIT repository, publisher layout; local: library/pmd-core-ontology-interoperability_bayerlein_2024.pdf, .txt)
- found: 2026-11-09 follow-up of nano-ct-ontology-eln_kirchner_2026 ("PMDco"); OpenAlex search "PMD core ontology semantic interoperability materials"
- areas: P0-04, P0-12, P0-11
- summary: Describes the Platform MaterialDigital core ontology (PMDco), a mid-level OWL 2 ontology between top-level ontologies and domain application ontologies in materials science, maintained openly on GitHub with a community curation process and persistent w3id IRIs.
  Its core pattern, aligned with W3C PROV-O, is process (activity) – processing node (the device or agent) – object (material, specimen, part) – value object (the carrier for measured or set values and metadata, linked to units); objects derive from other objects, so a specimen's history (heat treatment, cutting, testing) is a provenance chain.
  The lab-CT ontology in nano-ct-ontology-eln_kirchner_2026 is aligned to this ontology; the paper's own worked examples are heat treatment and tensile testing, not CT.
- concepts: mid-level ontology, application ontology (AO), top-level ontology (TLO), PMDco classes pmd:Process, pmd:ProcessingNode, pmd:Object, pmd:ValueObject, PROV-O alignment, prov:wasDerivedFrom, community curation, w3id persistent identifiers, OWL 2 reasoning (Pellet, FaCT++)
- inputs/outputs: domain terms and data records → RDF knowledge graph linked to PMDco
- stated-limitations: generic top-level terms too abstract and domain terms too specific is the stated motivation; ongoing curation needed (as stated)
- implementations-mentioned: https://github.com/materialdigital/core-ontology (Phase 2); Protégé named as editor
- follow-up: PMD application ontologies for imaging/CT if any (later pass); P0-12 for semantic metadata

### tigre-v3-iterative-toolbox_biguri_2025
- cite: Biguri, A.; Sadakane, T.; Lindroos, R.; Liu, Y.; Sabaté Landman, M.; Du, Y.; Lohvithee, M.; Kaser, S.; Hatamikia, S.; Bryll, R.; Valat, E.; Wonglee, S.; Blumensath, T.; Schönlieb, C.-B. (2025). TIGRE v3: Efficient and easy to use iterative computed tomographic reconstruction toolbox for real datasets. Engineering Research Express 7:015011. doi:10.1088/2631-8695/adbb3a
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (arXiv and publisher)
- read-copy: https://arxiv.org/pdf/2412.10129 (preprint v1; local: library/tigre-v3-iterative-toolbox_biguri_2025.pdf, .txt)
- found: 2026-11-09 forward citation of scientific-data-exchange-hdf5_decarlo_2014 (OpenAlex cites:W1995415765); also fills the blocked TIGRE 2016 lead
- areas: P0-04, P1
- summary: Update of the TIGRE GPU toolbox; for this area the geometry model and the data-loading remarks matter.
  Geometry (Appendix B): DSD, DSO, volume size and voxel count (so voxel size follows), origin offset of the volume, centre-of-rotation shift, Euler ZYZ angles per projection (arbitrary rotation axis, e.g. C-arm), detector size and pixel count, detector offset in its own uv frame (origin bottom-left), in-place detector rotations (φ, θ, ψ) for tilt, laminography or tomosynthesis, and curved detectors via a flattening transform.
  Since v3 every parameter except volume and detector sizes may be given per projection, so the "circular parameters" description becomes a per-projection description without changing to ASTRA-style vectors.
  States that no standard file format for sinograms exists and that each scanner manufacturer stores measurements and scan parameters its own way, changing between software versions; TIGRE therefore ships loaders for several named medical and micro-CT vendors plus the Data Exchange format (vendor formats recorded here only as the fact that loaders exist; their contents are not recorded, § 4.3).
- concepts: DSD, DSO, offOrigin, COR shift, Euler ZYZ gantry angles, offDetector, rotDetector, curved detector, per-projection geometry, data loader, Beer–Lambert conversion at load time
- inputs/outputs: projections + geometry structure + angles → reconstructions (FDK, iterative)
- materials/conditions: examples include lab micro-CT, medical CBCT, proton CT and neutron tomography (medical and neutron parts out of scope)
- stated-limitations: image and detector sizes cannot vary per projection
- implementations-mentioned: TIGRE (open source, MATLAB and Python); DXchange
- follow-up: TIGRE 2016 paper (doi:10.1088/2057-1976/2/5/055010, blocked:BW in this pass); Phase 2 (TIGRE licence)

### tomobank-tomographic-data-repository_decarlo_2018
- cite: De Carlo, F.; Gürsoy, D.; Ching, D. J.; Batenburg, K. J.; Ludwig, W.; Mancini, L.; Marone, F.; Mokso, R.; Pelt, D. M.; Sijbers, J.; Rivers, M. (2018). TomoBank: a tomographic data repository for computational x-ray science. Measurement Science and Technology 29(3):034004. doi:10.1088/1361-6501/aa9c19
- lang: en
- type: journal
- tier: T1
- copyright: FR (author-submitted manuscript on OSTI from a US DOE laboratory; no use restriction beyond copyright found)
- read-copy: https://www.osti.gov/servlets/purl/1427546 (author submitted manuscript MST-105880.R1; local: library/tomobank-tomographic-data-repository_decarlo_2018.pdf, .txt)
- found: 2026-11-09 forward citation of scientific-data-exchange-hdf5_decarlo_2014 (OpenAlex cites:W1995415765)
- areas: P0-04, P0-11
- summary: Describes a public catalogue of raw tomography data sets and simulated phantoms aimed at algorithm developers, with "reference" and "challenge" catalogues.
  Data-format practice: data sets are kept in their original form (multi-file TIFF, Data Exchange, EDF and a microscope vendor format are named) and, for equally spaced angular scans, also converted to a single Data Exchange HDF5 file holding raw, dark and flat arrays with the required metadata; parallel-beam sets ship with a reading and reconstruction script.
  Each data set gets a DOI pointing to a permanent landing page with authors, supporting article, data citation, description and download link; contributors must supply author list, title, description, DOI, licence and raw-data link; bulk transfer through Globus.
  Mostly synchrotron data (out of project scope); a few laboratory cone-beam micro-CT sets (Elettra TomoLab) are included.
- concepts: raw-data repository, reference vs challenge catalogue, original format plus normalised Data Exchange copy, per-dataset DOI landing page, simulated phantoms (XDesign), data licence at submission
- inputs/outputs: contributed raw data + metadata → catalogued, DOI-identified data sets
- stated-limitations: conversion to Data Exchange only for standard equally spaced angular scans (as stated)
- implementations-mentioned: TomoPy, XDesign, DXchange, Globus
- follow-up: none

### tomography-users-research-network_gignac_2024
- cite: Gignac, P. M.; Aceves, V.; Baker, S.; … De Carlo, F.; … Warnett, J. M.; … Zobek, C. M. (2024). The role of networks to overcome large-scale challenges in tomography: The non-clinical tomography users research network. Tomography of Materials and Structures 5:100031. doi:10.1016/j.tmater.2024.100031
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-4.0
- read-copy: https://discovery.ucl.ac.uk/10195135/1/1-s2.0-S2949673X24000081-main.pdf (publisher version in UCL Discovery; local: library/tomography-users-research-network_gignac_2024.pdf, .txt)
- found: 2026-11-09 forward citation of scientific-data-exchange-hdf5_decarlo_2014 (OpenAlex cites:W1995415765)
- areas: P0-04, P0-11
- summary: Position paper of an NSF-funded network of non-clinical CT users (NoCTURN) on data and metadata standardisation for reuse; the user base is mostly natural-history and life sciences but the stated problems are the same for engineering CT.
  Stated situation: raw and metadata files are usually incompatible across scanners even within one manufacturer; metadata fields describing acquisition are named differently and some are proprietary, so users cannot interpret metadata from instruments they have not used; files written during 3D rendering (several named software-specific extensions) are fully or partly proprietary, and only derived products (meshes, JSON, image stacks) are portable; public repositories therefore hold mostly TIFF stacks, plain-text metadata and meshes.
  Notes that DICOM and OME Bio-Formats are among the few successful metadata standardisations in imaging and that synchrotron communities define metadata well (Data Exchange, NeXus).
  Organisation: working groups on findability (persistent identifiers for tomography data, repository minimum standards, archiving of data and metadata), on metadata and interoperability, and on accessibility/reuse, plus open-science and coordination committees.
- concepts: FAIR, FAIROS, data reuse, proprietary metadata, scanner-to-scanner incompatibility, persistent identifiers for CT data, repository minimum standards, Nelson memorandum (US open-access policy)
- inputs/outputs: (community process) → guidelines and standards under development
- stated-limitations: network outputs (standards, guidelines) still in development at publication
- implementations-mentioned: repositories MorphoSource, MorphoBank, Phenome10K, OSF; viewers 3D Slicer, Blob3D, SPIERS (named only)
- follow-up: NoCTURN metadata outputs (later pass, if published openly)

### nxtomo-esrf-tomography-processing_payno_2022
- cite: Payno, H.; Paleo, P.; Nemoz, C.; Cloetens, P.; Di Michiel, M.; Rack, A.; Tafforeau, P.; Solé, V. A.; Viganò, N. R. (2022). Overcoming the data processing challenges of unifying tomography techniques at ESRF. J. Phys.: Conf. Ser. 2380:012106 (SRI 2021). doi:10.1088/1742-6596/2380/1/012106
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-3.0 (article; HAL deposit under CC BY 4.0)
- read-copy: https://cnrs.hal.science/hal-05075985/document (publisher version; local: library/nxtomo-esrf-tomography-processing_payno_2022.pdf, .txt)
- found: 2026-11-09 forward citation of nexus-data-format_koennecke_2015 (OpenAlex cites:W1980404382, title filter "tomography")
- areas: P0-04, P0-11
- summary: Synchrotron facility paper (facility out of scope; the data-format experience transfers) on moving tomography raw data from a legacy image format to HDF5 following NeXus, and on why that alone did not unify data.
  Stated problem: NeXus fixes conventions but not which fields must exist, so beamlines wrote slightly different, all NeXus-compliant files and every reader needed dedicated extraction code; the answer was to convert everything into the NXtomo application definition, which specifies required fields and names, before reconstruction.
  The converter (NXtomomill) accepts the legacy format, the APS Data Exchange layout and arbitrary layouts described by a user "description file" that points to where raw data and metadata live; output files are shallow copies built with HDF5 virtual datasets, so the conversion does not duplicate the raw data; a Python API writes NXtomo directly.
- concepts: NeXus base vs application class, NXtomo compliance, format conversion, description/configuration file, HDF5 virtual dataset (VDS) shallow copy, technique-dependent pre-processing (phase-contrast filtering, XRF elemental fitting, XRD azimuthal integration)
- inputs/outputs: heterogeneous raw tomography files → NXtomo HDF5 → reconstruction (Nabu)
- stated-limitations: work in progress at the time; data portal integration planned (as stated)
- implementations-mentioned: NXtomomill, Nabu, Bliss (open source; Phase 2)
- follow-up: Phase 2 (NXtomomill licence and NXtomo writer)

### imagej-tiff-description-convention_rasband_2026
- cite: Rasband, W. S. et al. (ImageJ 1.x source code). ij/io/FileSaver.java (method getDescriptionString) and ij/io/TiffDecoder.java. github.com/imagej/ImageJ, master branch; last change to FileSaver.java at commit 3b62815 (2024-03-25); read 2026-11-09.
- lang: en
- type: web
- tier: T3 (source code of an open-source program, read under § 4.5)
- copyright: PD (LICENSE.txt: developed at NIH by a federal employee; not subject to copyright under 17 U.S.C. § 105)
- read-copy: https://raw.githubusercontent.com/imagej/ImageJ/master/ij/io/FileSaver.java and .../TiffDecoder.java (local: library/imagej-tiff-description-convention_rasband_2026.FileSaver.java, .TiffDecoder.java)
- found: 2026-11-09 follow-up of imagej-user-guide_ferreira_2012 ("how ImageJ stores calibration in its TIFF ImageDescription")
- areas: P0-04
- summary: Documents, from the code, how ImageJ (and therefore Fiji, which the project context names as the viewer) writes and reads spatial calibration in a TIFF file — the de facto "TIFF stack with voxel size" convention.
  Writing: the ImageDescription tag (270) receives a newline-separated key=value text that starts with "ImageJ=<version>" and may contain images, channels, slices, frames, hyperstack, mode, unit (length unit), cf and c0…cn (value-calibration function and coefficients) with vunit (value unit) and zeroclip, finterval/tunit, yunit and zunit when they differ from unit, spacing (z step, i.e. voxel depth, only for stacks), fps, loop, min and max (display range for 16/32-bit), xorigin/yorigin/zorigin when non-zero, info, inverty, name; the text is NUL-terminated and special characters are escaped as for Java properties.
  Pixel width and height are not in this text: they go into the standard XResolution/YResolution tags (pixels per unit, so pixel size = 1/resolution), with ResolutionUnit 1 (none), 2 (inch; 72 dpi is read as "uncalibrated") or 3 (cm); any other unit (e.g. µm, mm) is carried only by the "unit=" key.
  Further ImageJ data (ROIs, overlay, properties, slice labels, display ranges) go into the private tags 50838/50839 (MetaDataByteCounts/MetaData, noted in the code as registered with Adobe).
  Consequence recorded as fact: a reader that ignores ImageDescription sees only XResolution/YResolution in inch or cm and no z spacing.
- concepts: TIFF ImageDescription, XResolution, YResolution, ResolutionUnit, ImageJ hyperstack keys, spacing (voxel depth), unit/yunit/zunit, value calibration (cf, c0…, vunit), display range (min/max), origin keys, private tags 50838/50839
- inputs/outputs: ImagePlus with Calibration ↔ TIFF with ImageDescription text + resolution tags
- stated-limitations: info key written only if ≤ 64 characters without "=" or newline (code condition)
- implementations-mentioned: ImageJ 1.x (public domain); Fiji (bundles ImageJ 1.x)
- follow-up: Bio-Formats/OME-TIFF reading of ImageJ TIFFs (Phase 2)

### loc-fits-format-description_loc_2023
- cite: Library of Congress (2023). Flexible Image Transport System (FITS), Version 3.0. Sustainability of Digital Formats, format description fdd000317 (last significant update 2023-11-28, status full). https://www.loc.gov/preservation/digital/formats/fdd/fdd000317.shtml
- lang: en
- type: web
- tier: T2 (government preservation report)
- copyright: PD (US federal government work)
- read-copy: https://www.loc.gov/preservation/digital/formats/fdd/fdd000317.shtml (local: library/loc-fdd000317.html)
- found: 2026-11-09 follow-up of bigtiff-format-description_loc_2024 ("LoC FDD pages for … FITS"); scope addition (archival formats for volumetric data, shared with P0-11)
- areas: P0-04, P0-11
- summary: Preservation assessment of FITS as an archival format for n-dimensional regularly spaced arrays ("n-cubes") and tables, classed by the Library primarily as a dataset format and only secondarily as an image format.
  Records the design aim of long-term archival use and the backwards-compatibility maxim ("once FITS, always FITS") as the governing rule of the IAU working group; summarises version 3 additions (64-bit integers, variable-length table arrays, WCS conventions) and notes that FITS carries photometric and spatial calibration and origin metadata; no defined colour space.
  Sustainability factors: openly documented, non-proprietary, maintained under an international scientific union; the licensing factor is recorded as without issues; the header is human-readable ASCII.
- concepts: n-cube, HDU, WCS, backwards compatibility rule, sustainability factors (disclosure, adoption, transparency, self-documentation, external dependencies, licensing)
- related: fits-standard-4-0_iau_2018 (the standard itself); format-sustainability-factors_loc_2026 (P0-11, the evaluation framework)
- follow-up: none

### loc-netcdf-4-format-description_loc_2012
- cite: Library of Congress (2012). NetCDF-4 (Network Common Data Form, version 4). Sustainability of Digital Formats, format description fdd000332 (last significant update 2012-02-26, status full). https://www.loc.gov/preservation/digital/formats/fdd/fdd000332.shtml
- lang: en
- type: web
- tier: T2 (government preservation report)
- copyright: PD (US federal government work)
- read-copy: https://www.loc.gov/preservation/digital/formats/fdd/fdd000332.shtml (local: library/loc-fdd000332.html)
- found: 2026-11-09 follow-up of bigtiff-format-description_loc_2024 ("LoC FDD pages for … NetCDF"); scope addition (archival formats)
- areas: P0-04, P0-11
- summary: Describes netCDF-4 as a self-describing, machine-independent array format whose storage layer is HDF5 (1.8+): a netCDF-4 file is a valid HDF5 file, but it deliberately uses only a subset of HDF5 (no non-hierarchical groups, references, multiple links, user-defined atomic types, stored property lists or HDF5 date/time type), so many HDF5 files are not netCDF-4 files.
  Additions over netCDF-3: groups, multiple unlimited dimensions, new primitive and user-defined types, per-variable compression and chunking, either byte order (netCDF-3 is always big-endian); a classic-model subtype (netCDF-4C) restricts the data model for compatibility.
  Assessed for middle- and final-state archiving; community-specific metadata conventions (e.g. CF) are layered on top; licensing factor recorded as without concerns; cites a 2011 NASA working-group recommendation endorsing netCDF-4/HDF5.
- concepts: netCDF-3 classic and 64-bit offset, netCDF-4 enhanced model, netCDF-4 classic model, HDF5 subset, conventions, chunking, per-variable compression
- related: hdf5-file-format-specification-4_hdfgroup_2026; loc HDF5 page excluded in the seed pass (excluded.md)
- follow-up: NASA ESDS-RFC-022 (netCDF-4/HDF5 endorsement; PD) in a later pass

### recommended-formats-statement_loc_2025
- cite: Library of Congress (2025). Recommended Formats Statement 2025–2026. Washington DC. https://www.loc.gov/preservation/resources/rfs/RFS%202025-2026.pdf (PDF metadata title still reads 2024–2025)
- lang: en
- type: report
- tier: T2 (government preservation guidance)
- copyright: PD (US federal government work)
- read-copy: the URL above (local: library/recommended-formats-statement_loc_2025.pdf, .txt)
- found: 2026-11-09 WebSearch "loc.gov preservation digital formats fdd DICOM Sustainability of Digital Formats NIfTI FITS NetCDF Zarr"; scope addition (archival formats for volumetric data, shared with P0-11)
- areas: P0-04, P0-11, P0-03
- summary: The Library's yearly list of "preferred" and "acceptable" formats per content type, judged on its seven format-sustainability factors plus local factors (staff expertise, tool availability, workflow, access).
  Datasets: platform-independent character-based formats preferred when complete and lossless, then de facto standards; acceptable are non-proprietary, publicly documented formats endorsed by a professional community or agency (CDF and HDF given as examples) and text formats with schema; unencrypted ZIP/tar/7z for transfer; metadata list includes software used to produce, render or compress the data, checksums, permanent version specifiers, identifiers and a key to each data field.
  Still images: highest resolution and bit depth, uncompressed or lossless, TIFF, JPEG 2000, PNG preferred; metadata may be embedded or in a sidecar file.
  Design and 3D (reworked in this edition): raster and vector CAD formats (SVG, DXF; acceptable X3D, 3MF, STEP/IFC, PDF/A) and scanned 3D objects (STL, PLY, OBJ, RTI acceptable).
  Recorded fact: no category or format for volumetric (voxel) or tomographic data appears in this edition (no hits for voxel, volumetric, tomography or DICOM in the text).
- concepts: preferred vs acceptable formats, sustainability factors, local/institutional factors, sidecar metadata, lossless compression, checksums and version specifiers as deposit metadata
- related: format-sustainability-factors_loc_2026 (P0-11); loc-netcdf-4-format-description_loc_2012; bigtiff-format-description_loc_2024
- follow-up: earlier RFS editions only if a change history is needed

### cone-beam-autocalibration-vector-geometry_graetz_2021
- cite: Graetz (Dittmann), J. (2021). Auto-calibration of cone beam geometries from arbitrary rotating markers using a vector geometry formulation of projection matrices. Physics in Medicine & Biology 66(7):075022. doi:10.1088/1361-6560/abe75f
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (published version per OpenAlex; read copy is the arXiv manuscript, no licence statement on it)
- read-copy: https://arxiv.org/pdf/1808.03337 (v2, 2020-08-20, author manuscript; local: library/cone-beam-autocalibration-vector-geometry_graetz_2021.pdf, .txt)
- found: 2026-11-10 Crossref query "cone-beam CT geometry file format projection matrices calibration" (saturation check)
- areas: P0-04, P1
- summary: Laboratory micro-CT (Würzburg university and an applied-research institute; journal is medical-physics but the systems are industrial/micro-CT) calibration paper that is recorded here for its explicit link between the two geometry descriptions used by data formats.
  Gives the exact conversion between a per-projection 3×4 projection matrix P and the vector geometry used by ASTRA-type tools (source position s, detector origin d, detector row and column stride vectors H and V, so a pixel (h, v) sits at d + hH + vV): P = [H V d−s]⁻¹ · [I | −s] up to scale, and the inverse mapping from P back to real-space source and detector positions and orientations relative to the rotation axis.
  States which quantities a projection matrix cannot fix without external knowledge: length unit, object scale and the related source–object distance, the φ = 0 orientation and the origin along the axis, and a proportional change of detector scale and distance (a reflection through the focal spot is also invisible); detector tilt towards the rotation axis is poorly determined; the paper states that resolving these needs prior knowledge of the sample or the detector.
  The calibration method itself (rotating fiducials of unknown position, homography constraints) belongs to Phase 1.
- concepts: projection matrix (3×4, homogeneous coordinates), vector geometry (s, d, H, V), conversion matrix ↔ vectors, projective ambiguity, object scale, detector tilt degeneracy, auto-calibration from rotating markers
- inputs/outputs: marker projections → projection matrices → real-space source/detector vectors (unknown global scale)
- materials/conditions: simulation study over randomly generated cone-beam configurations (cone angles about 12 ± 5° as stated)
- stated-limitations: global scale and some orientations undetermined without prior knowledge (as stated); detector tilt weakly determined
- implementations-mentioned: explicit algorithms in the appendix
- follow-up: Phase 1 geometric calibration areas

### micro-ct-natural-history-best-practice_keklikoglou_2019
- cite: Keklikoglou, K.; Faulwetter, S.; Chatzinikolaou, E.; Wils, P.; Brecko, J.; Kvaček, J.; Metscher, B.; Arvanitidis, C. (2019). Micro-computed tomography for natural history specimens: a handbook of best practice protocols. European Journal of Taxonomy 522:1–55. doi:10.5852/ejt.2019.522
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://europeanjournaloftaxonomy.eu/index.php/ejt/article/download/693/1613 (publisher version; local: library/micro-ct-natural-history-best-practice_keklikoglou_2019.pdf, .txt)
- found: 2026-11-10 OpenAlex query "CT reconstruction volume voxel size metadata HDF5 industrial" (saturation check)
- areas: P0-04, P0-11
- summary: Lab micro-CT protocol handbook for museum specimens (biological samples, out of scope; only the data-management chapter is recorded because it transfers).
  Formats: reconstructed slices ideally kept uncompressed as 16-bit TIFF, which can also carry voxel size and scan parameters, but systems differ in what they write; 8-bit or lossy formats only for sharing, depending on later analyses.
  Metadata: states that no metadata standard exists for this community; reviews DICOM (embeds metadata, adaptable, but hard to learn, needs dedicated software and is not written by many scanners), ISA-TAB (tabular protocol description) and HDF5 (flexible, needs expertise); many labs keep metadata in databases or text files that must be re-attached when data are passed on.
  Minimum metadata list for in-house systems: unique dataset identifier, specimen description and identifier, purpose, persons per action, preparation (e.g. staining), scan date/time and all scan parameters, storage location, usage restrictions/licence, provenance and version, links to derived publications or data sets.
  Storage and archival: which products a lab keeps (only projections vs also reconstructions and derivatives), consistent directory and file naming, storage media trade-offs (portable disks, RAID, NAS, tape, off-site/cloud), and compression as an option for limited storage.
- concepts: 16-bit TIFF slices, lossless vs lossy derivative formats, minimum metadata set, ISA-TAB, DICOM, HDF5, raw vs reconstructed data retention, file naming, storage tiers
- inputs/outputs: (practice guidance) scan → documented and archived data set
- stated-limitations: community lacks a metadata standard (as stated)
- implementations-mentioned: volume rendering and repository platforms (tables; named only)
- follow-up: Mancini et al. 2018, compression of micro-CT data (doi:10.1088/1361-6501/aaa0fa)

### deflate-compressed-data-format_deutsch_1996
- cite: Deutsch, L. P. (1996). DEFLATE Compressed Data Format Specification version 1.3. RFC 1951 (Informational), IETF / RFC Editor, May 1996. doi:10.17487/RFC1951
- lang: en
- type: standard
- tier: T1 (IETF RFC; the reference definition of the format)
- copyright: FR (author's notice permits copying and distribution, including translations, if the notice is kept and changes are marked; no use restriction)
- read-copy: https://www.rfc-editor.org/rfc/rfc1951.txt (local: library/deflate-compressed-data-format_deutsch_1996.txt)
- found: 2026-11-11 required entry (user decision 2026-11-10, § 4.2: DEFLATE and formats built on it are included); first fetched 2026-11-09 in the snowball pass
- areas: P0-04, P0-11
- summary: Defines the lossless "deflate" bit-stream used by zlib, gzip, PNG, ZIP, TIFF (deflate compression), the HDF5 deflate filter, NetCDF-4, Zarr/numcodecs zlib/gzip codecs, NRRD "gzip" encoding, MetaImage compressed data, VTK XML zlib blocks and the DICOM deflated transfer syntaxes.
  A stream is a series of blocks; each block is stored (uncompressed, up to 65,535 bytes), compressed with fixed Huffman codes, or compressed with dynamic Huffman codes transmitted in compact form ahead of the data.
  Content is a mix of literal bytes and back-references (length 3–258, backward distance up to 32 KiB, may cross block boundaries); one code tree for literals/lengths and one for distances; end-of-block symbol 256.
  Bit packing: data elements packed from the least-significant bit; Huffman codes packed starting from their most-significant bit; multi-byte numbers little-endian.
  Compliance: a decompressor must accept the full value ranges and blocks of any size; a compressor may restrict ranges.
  The format is stated to be independent of CPU, OS and character set, to need only bounded memory for arbitrarily long streams, and to be implementable and practised freely (§ 1.1).
  § 4 (informative, not part of the definition) outlines a compressor using a chained hash table over 3-byte sequences with optional deferred ("lazy") match selection, tuned by run-time parameters; the RFC states this general algorithm is free to use.
- concepts: deflate, block types BTYPE 00/01/10, stored block, fixed and dynamic Huffman codes, canonical prefix codes, code-length alphabet (HLIT, HDIST, HCLEN), literal/length and distance alphabets, 32 KiB window, maximum match 258, end-of-block code 256, worst-case expansion 5 bytes per 32 KiB block
- inputs/outputs: byte sequence ↔ compressed bit stream (no container, no checksum; zlib RFC 1950 and gzip RFC 1952 add headers and integrity checks)
- reported-results: worst-case expansion about 0.015 % for large inputs; text typically 2.5–3× (as stated); raster data "may compress much more" (as stated, no numbers)
- stated-limitations: no random access into the compressed stream; not designed to match specialised (e.g. image) compressors; corruption tends to spread, so the RFC recommends an integrity check in the carrying format (§ 6)
- implementations-mentioned: zlib (Gailly and Adler) as the reference C implementation
- follow-up: RFC 1950 (zlib format), RFC 1952 (gzip format); per-chunk deflate in HDF5, Zarr, TIFF and VTK (see hdf5-registered-filter-plugins_hdfgroup_2026, zarr-v2-storage-specification_zarr_2016, vtk-file-formats_vtk_2026)

## Language sweep 2026-11-11 — China (zh)

### gbt-30821-ndt-digital-imaging-communication_sac_2014
- cite: GB/T 30821-2014 无损检测 数字图像处理与通信 (Non-destructive testing — Practice for digital imaging and communication) (issued 2014-05-06, in force 2014-12-31; status: current; last review 2022-01-14 with conclusion "revise" (修订))
- title-orig: 无损检测 数字图像处理与通信
- lang: zh
- copyright: PW (recommended national standard; full text may be viewable on openstd.samr.gov.cn, which returned empty bodies to scripts in B1; not read)
- scope: The Chinese national counterpart of the DICONDE base practice (the English title matches ASTM E2339 wording; formal adoption degree not shown on the platform page).
  Per the 2017 journal paper below and search-result summaries: defines an NDE image data file format aligned with DICOM, with NDE-specific information objects outside the medical modalities, a component–study–series–instance hierarchy and a modality code per file, so that images from CT, CR, ultrasonic, infrared and eddy-current inspection can be shown on one workstation independent of acquisition modality.
- governs: container and metadata structure for NDE image exchange and archiving in China (all methods; method-specific parts follow in separate standards).
- related: astm-e2339-diconde_astm_2021 (base practice; edition adopted not stated); GB/T 43613-2023 (digital radiography counterpart, gbt-43613-dr-image-processing-communication_sac_2023); GB/T 37540-2019 无损检测 涡流检测数字图像处理与通信 (eddy-current counterpart, out of CT scope); GB/T 25759-2010 无损检测 数字化超声检测数据的计算机传输数据段指南 (ultrasonic data segments, out of CT scope); no CT-specific (E2767-type) GB/T found on the platform (searches "图像处理与通信", "工业计算机层析成像", 2026-11-11).
- source-of-info: https://std.samr.gov.cn/gb/search/gbDetailed?id=71F772D7F38DD3A7E05397BE0A0AB82A (national standards information platform: dates, TC 56, drafting bodies, review conclusion)
- drafting: SAC/TC 56; China Academy of Engineering Physics Institute of Applied Electronics; National X-ray Digital Imaging Instrument Centre; one company.
- purchase: China Standards Press; price not checked.

### gbt-43613-dr-image-processing-communication_sac_2023
- cite: GB/T 43613-2023 无损检测 数字射线检测图像处理与通信 (Non-destructive testing — Image processing and communication of digital radiographic testing) (issued and in force 2023-12-28; status: current; standard category: basic (基础))
- title-orig: 无损检测 数字射线检测图像处理与通信
- lang: zh
- copyright: PW (not read)
- scope: Method-specific counterpart for digital radiography, following GB/T 30821 in the way ASTM E2699 follows E2339 (correspondence inferred from titles; adoption not stated on the platform page).
  Relevant to CT because single radiographs, and therefore CT projections stored as DR objects, fall under it. Content not visible from public pages.
- governs: image data and metadata of digital radiographic testing (projections).
- related: gbt-30821-ndt-digital-imaging-communication_sac_2014; astm-e2699-diconde-dr_astm_2023; NB/T 47013.11-2023 (pressure-equipment digital radiography, listed as a similar standard on the platform).
- source-of-info: https://std.samr.gov.cn/gb/search/gbDetailed?id=0DF2F72AE365403DE06397BE0A0A87C4
- drafting: SAC/TC 56; drafting bodies are aerospace research institutes, a materials institute, Nanchang Hangkong University, a nuclear-services company and several companies (18 named drafters; names not recorded).
- purchase: China Standards Press; price not checked.

### diconde-file-construction-dcmtk_li_2017
- cite: Li, Z.; Wang, M.; Zhang, J. (2017). 基于DCMTK的DICONDE文件构造生成 [Construction and generation of DICONDE files based on DCMTK]. 无损检测 (Nondestructive Testing) 39(4):49–53. doi:10.11973/wsjc201704010
- title-orig: 基于DCMTK的DICONDE文件构造生成
- lang: zh
- type: journal
- tier: T1
- copyright: FR (free PDF preview on the journal site; no licence statement)
- read-copy: https://wsjc.mat-test.com/cn/article/pdf/preview/10.11973/wsjc201704010.pdf (publisher version; local: library/diconde-file-construction-dcmtk_li_2017.pdf, .txt)
- found: 2026-11-11 WebSearch "无损检测 数字图像 通信 DICONDE 国家标准 GB/T 工业CT 数据格式"
- areas: P0-04
- summary (translated, paraphrased): Walks through the DICONDE information model (IOD made of modules made of attributes; normalised vs composite IODs; DIMSE-N/DIMSE-C services; SOP classes; eight service classes, four composite and four normalised) and gives a generic construction procedure: pick the service class, the SOP class, then fill the IOD attributes and choose a storage service.
  Describes the file layout: 128-byte preamble, "DICM" prefix, group-0002 file meta information (always explicit-VR little endian; media storage SOP class/instance UIDs, transfer syntax), then the data set; data elements are tag (group, element), VR (omitted in implicit VR), length (2 or 4 bytes, even), value; pixel data in (7FE0,0010).
  Example: a digital X-ray image stored with the DX "for presentation" storage SOP class and implicit-VR little-endian transfer syntax, written with the open DCMTK toolkit; tabulates commonly needed elements (character set, software versions, samples per pixel, photometric interpretation MONOCHROME1/2, rows, columns, bits allocated/stored, high bit, pixel representation, window centre/width).
  NDE-specific points: (0010,0010) is Component Name rather than Patient Name; (0010,2160) used for material name; Specific Character Set GB18030 for Chinese text; DICONDE version stored as the first value of Software Versions (0018,1020) to tell DICONDE from DICOM files.
- concepts: DICONDE 信息模型 (information model); 信息对象定义 IOD; 服务对象对类 SOP; 服务类 (service class); 文件元信息 (file meta information); 导言 (preamble); 前缀 (prefix); 数据元素 (data element); 传输语法 (transfer syntax); 隐式/显式VR (implicit/explicit VR); 小端/大端 (little/big endian); 组件名称 (component name); 材料名称 (material name)
- inputs/outputs: 8-bit grey image + component and study attributes → DICONDE (.dcm) file
- materials/conditions: digital radiograph of an aluminium-alloy wheel disc (example)
- reported-results: generated files were recognised as DICONDE and read correctly, including Chinese text, by two viewers (one commercial, one from BAM; named only)
- stated-limitations: example covers DX storage only; no CT IOD, geometry or acquisition-parameter fields
- implementations-mentioned: DCMTK 3.6.0 (OFFIS, open source); zlib
- follow-up: 孙朝明 (Sun Chaoming) 2014, 数字射线成像中原始图像数据的定义与保存 [definition and preservation of raw image data in digital radiography], 无损检测 36(2):56–59 (volume as printed: 35)

### raw-image-data-digital-radiography_sun_2014
- cite: Sun, C. (2014). 数字射线成像中原始图像数据的定义与保存 [Definition and preservation of original digital image data in digital radiography]. 无损检测 (Nondestructive Testing) 36(2):56–59 (article number 1000-6656(2014)02-0056-04; page footers print "2013, vol. 35, no. 2")
- title-orig: 数字射线成像中原始图像数据的定义与保存
- lang: zh
- type: journal
- tier: T1
- copyright: FR (free PDF preview on the journal site; no licence statement)
- read-copy: https://wsjc.mat-test.com/cn/article/pdf/preview/bd1d4806-335d-4c6a-97ec-befdff70f65a.pdf (publisher version; local: library/raw-image-data-digital-radiography_sun_2014.pdf, .txt)
- found: 2026-11-11 backward snowball from diconde-file-construction-dcmtk_li_2017 (ref. 1)
- areas: P0-04, P0-11
- summary (translated, paraphrased): Practice paper written from a debate during drafting of the Chinese digital-radiography standards on what "keep the original image data" should mean.
  Argues that the original image is the first image after detector calibration (offset/dark, gain/flat and bad-pixel correction), not the uncorrected A/D output and not the offset or gain images themselves; it should be stored at full resolution and bit depth, and only detector-calibration processing may precede storage.
  Display processing (windowing, contrast, filtering, magnification) should not overwrite the original; the methods and parameters used during evaluation should be recorded instead of storing processed images.
  Cites definitions of the original digital image in ASTM E2007 (CR: binary data after the initial look-up table) and the then-draft ISO 17636-2, and record-retention rules (JB/T 4730-2005: at least 7 years; nuclear in-service inspection: plant lifetime); proposes database-based management and DICONDE's study → series → instance structure for archiving.
- concepts: 原始图像数据 (original/raw image data); 偏移校正 (offset correction); 增益校正 (gain correction); 坏像素校正 (bad-pixel correction); 查找表 LUT; 调窗 (windowing); 保存期 (retention period); 归档 (archiving)
- inputs/outputs: detector raw frames + calibration images → stored original image + record of evaluation processing
- stated-limitations: practice paper; the author's own image database had weak input efficiency and maintenance reliability (as stated); no CT-specific discussion
- follow-up: ASTM E2007, E1411, E2597 (designation-only, P0-07/P0-08 overlap); ISO 17636-2 (P0-07)

## Language sweep 2026-11-11 — Germany (de; German authors and DGZfP committee work)

### nde-4-0-digital-twin-interfaces_vrana_2020
- cite: Vrana, J.; DGZfP Subcommittee Interfaces (2020). NDE 4.0: The Fourth Revolution in Non-Destructive Evaluation: Digital Twin, Semantics, Interfaces, Networking, Feedback, New Markets and Integration into the Industrial Internet of Things. Materials Evaluation 78(7):835–851. doi:10.32548/2020.me-04131 (arXiv:2004.05193)
- lang: en (German authors; written for the DGZfP technical committee ZfP 4.0, subcommittee on interfaces)
- type: journal
- tier: T1
- copyright: FR (arXiv non-exclusive distribution licence)
- read-copy: https://arxiv.org/pdf/2004.05193 (preprint; local: library/nde-4-0-digital-twin-interfaces_vrana_2020.pdf, .txt)
- found: 2026-11-11 WebSearch "工业CT 图像 DICONDE 格式 存储 实现 论文 计算机层析成像 数据" (lead to DGZfP work on NDE data interfaces)
- areas: P0-04, P0-12
- summary: Position paper from the DGZfP interfaces subcommittee on how NDE data should connect to Industry 4.0 systems, by analogy with hospital IT (HL7 for orders and results, DICOM/PACS for images).
  Proposes OPC UA for order data, status, notifications and reported results (KPIs) to ERP/MES, and DICONDE as the protocol and archive format for large raw data (radiography, CT, automated UT/ET, SAFT/TFM), with a "translator" between the two; inspection-order IDs queried digitally and stored in DICONDE metadata keep NDE raw data linked to ERP/MES records.
  States that DICONDE fits radiography well and is established in CT, while the UT and ET DICONDE parts were not supported by device makers at the time; names HDF5 as an alternative open format with less standardised information models; stresses revision-safe storage, retrievability, integrity and data sovereignty; places the Asset Administration Shell as the digital-twin interface and suggests DICOM/DICONDE's open data dictionary as a base for NDE ontologies.
- concepts: NDE 4.0; Industrie 4.0; Asset Administration Shell (AAS, Verwaltungsschale); OPC UA; DICONDE; HL7 analogy; PACS; RAMI 4.0; International Data Spaces (IDSA); semantic interoperability; revision-safe archiving (revisionssicher); digital twin/thread
- inputs/outputs: inspection orders and results (OPC UA) ↔ raw image/signal data and metadata (DICONDE archive)
- stated-limitations: concept paper; no implementation or evaluation; mapping DICONDE ↔ OPC UA and DICONDE for UT/ET still to be defined (as stated)
- follow-up: diconde-asset-administration-shell_leinenbach_2026 (later realisation of the AAS mapping); diconde-fair-data-nde40_casperson_2025; DGZfP committee ZfP 4.0 publications (German)

### din-ts-25498-diconde-workflow-data-management_din_draft
- cite: DIN/TS 25498 (planned number) Non destructive testing — Digital Imaging and Communication in non destructive testing (DICONDE) including workflow and data management (German project title: Zerstörungsfreie Prüfung — Datenformate, per search snippets) (DIN project 06236882, started 2025-07-01; status: draft project, not yet published)
- title-orig: (German title not shown on the English project page)
- lang: de
- copyright: PW (when published)
- scope: Per the DIN project abstract: applies to every NDT procedure that produces digital test data; aims at interoperability of NDT systems by specifying network communication protocols between conforming devices, the syntax and semantics of commands and associated information, a file format and directory structure for exchange media, and the information an implementation must state when it claims conformity.
  Excludes testing where indications are assessed manually or by threshold without recording digital data.
  The 2026 DIN poster (Schmitt et al., doi:10.58286/32804, abstract only) states it deals with standardised NDT data formats and is meant to become a harmonised European standard; search snippets connect its scope to the EU Data Act (not on the page read).
  The structure of the abstract (protocols, command semantics, media file format and directory, conformance statement) and the title wording ("including workflow and data management") mirror ISO 12052 (DICOM) almost word for word; whether it adopts ASTM E2339 content is not stated.
- governs: NDE data file format, directory structure, network exchange and conformance statements (all methods, including CT).
- related: astm-e2339-diconde_astm_2021 and the method practices; gbt-30821-ndt-digital-imaging-communication_sac_2014 (Chinese counterpart); cen-cr-13935-generic-nde-data-format_cen_2000 (earlier European model); DGZfP Merkblatt ZfP 4.0-01 (excluded, human-read only); DIN committee NA 062-11-01 AA "Übergreifende Themen der zerstörungsfreien Prüfung" (founded end of 2024).
- source-of-info: https://www.din.de/en/wdc-proj:din21:389577877 (project page read 2026-11-11); OpenAlex abstract of doi:10.58286/32804
- purchase: not yet available.

### cen-cr-13935-generic-nde-data-format_cen_2000
- cite: CEN Report CR 13935:2000 Non-destructive testing — Generic NDE data format model; German edition DIN-Fachbericht 89:2000 Zerstörungsfreie Prüfung — Modell für ein universelles Datenformat in der zerstörungsfreien Prüfung (status: withdrawn; text in English, 80 pages; doi:10.31030/9082465)
- title-orig: Zerstörungsfreie Prüfung — Modell für ein universelles Datenformat in der zerstörungsfreien Prüfung (German catalogue title)
- lang: de (catalogue), en (text)
- copyright: PW (not read)
- scope: Per the catalogue title only: a European technical report proposing a generic data format model for NDE data, published before DICONDE (ASTM E2339 first edition 2004). Content, and whether it covers radiography or CT, is not visible from public pages.
- governs: generic NDE data model (historical; withdrawn).
- related: din-ts-25498-diconde-workflow-data-management_din_draft (current DIN project on NDE data formats); astm-e2339-diconde_astm_2021.
- source-of-info: https://www.dinmedia.de/en/technical-rule/din-fachbericht-89/36775611 (catalogue page read 2026-11-11)
- purchase: DIN Media, EUR 66.80 incl. VAT (download or print, English), checked 2026-11-11.

## Language sweep 2026-11-11 — Japan (ja)

### jis-b-9442-fav-format_jsa_2019
- cite: JIS B 9442:2019 3Dモデル用FAVフォーマットの仕様 (Specification of FAV format for 3D models) (established 2019-11-20; drafted by the Fab Earth Society Consortium (ファブ地球社会コンソーシアム) and JSA; status: current per JSA preview; corresponds to FAV specification version 1.1a per a university press release)
- title-orig: 3Dモデル用FAVフォーマットの仕様
- lang: ja
- copyright: PW (full text); FR (5-page free preview; generic copyright notice forbidding unauthorised reproduction)
- scope: From the preview: specifies the FAV ("fabricatable voxel") file format, which defines shape, material, colour, bonding strength and similar manufacturing information per volume element, for both surface and interior, and lets analysis-result and inspection-result data (検査結果データ) be attached to the design model so design, analysis and inspection steps can exchange one 3D model.
  A voxel is the smallest building element to which shape, material, colour and bonding strength can be assigned independently; voxel shapes are not limited to cubes (cuboids, spheres, cylinders and user-defined shapes and sizes are allowed).
  Contents list (structure of the XML-described format): principles (environment, description method, format structure, security); root <fav>; <metadata> (id, title, author, licence, note); <palette> with <geometry> and <material>; <voxel> (geometry_info, material_info, display colour, application_note properties, external <reference>); <object> with <grid> and <structure>; informative annexes with a table of all elements, structure element descriptions and XML examples.
  A university press release (2019) states that the 2019 specification extends FAV to non-printing data such as structural-analysis results and 3D measurement data for checking dimensions and shape.
- governs: voxel-based 3D model exchange format with per-voxel material and property data; one of the few national standards for a voxel data container.
- related: no ISO counterpart named in the preview; 3MF volumetric extensions and other voxel formats not checked; P0-03 (CAD/model formats) and P0-05 (inspection-result data) may also use it.
- source-of-info: https://webdesk.jsa.or.jp/preview/pre_jis_b_09442_000_000_2019_j_ed10_ch.pdf (free preview, 5 pages: committee list, imprint, contents, foreword, scope, first two definitions; local library/jis-b-9442-fav-format_jsa_2019.pdf, .txt); https://www.kri.sfc.keio.ac.jp/ja/wp/wp-content/uploads/2019/11/20191121_FAVJIS_keio.pdf (Keio SFC research institute press release, read for the version and number only)
- notes: the foreword carries the generic JIS notice that parts of a standard might conflict with third-party rights and that METI/JISC take no responsibility for checking (same boilerplate as all JIS; no specific restriction is stated); scope note 1 states "FAV" is a registered trademark name (naming only; no use condition stated). Judgement call recorded in the log.
- purchase: JSA webdesk; price not checked.

## Language sweep 2026-11-11 — Korea (ko) and catalogue finds

### astm-e3267-diconde-bim-archiving-guide_astm_2021
- cite: ASTM E3267-21 Standard Guide for Building Information Models and Archiving for Digital Imaging and Communication in Nondestructive Evaluation (DICONDE) (published 2021-03-15; status: current per KSSN catalogue listing)
- copyright: PW
- scope: Title only (§ 4.4: designation, title and edition only). Listed here because it is the only DICONDE family document whose title names archiving.
- governs: (per title) building information models and archiving of DICONDE data.
- related: astm-e2339-diconde_astm_2021; astm-e3169-diconde-guide_astm; other DICONDE family members seen in the same listing: E3440-24 (thermography), E3463-25 (interoperability for image and presentation-state display), E3169-26 (guide, new edition), E3147-25, E2663-25, E2738-23, E2934-23, E2699-23, E2767-24e1.
- source-of-info: https://www.kssn.net/front/search/list.do?CATAGORY=TOTAL&kwd=E3267 (Korean Standards Service Network catalogue listing, read 2026-11-11; ASTM store not read)
- purchase: via KSSN or ASTM; price not checked.
- note: ASTM AI-use notice applies (see astm-e2339-diconde_astm_2021); human-read only if bought.

## Language sweep 2026-11-11 — Russia (ru)

### ct-data-storage-algorithmisation_chasovnikov_2018
- cite: Chasovnikov, K. V.; Popov, A. S. (supervisor Obkhodsky, A. V.) (2018). Алгоритмизация системы хранения данных для компьютерного томографа [Algorithmisation of the data storage system for a computed tomograph]. In: Молодёжь и современные информационные технологии, XV International Scientific and Practical Conference of Students, Postgraduates and Young Scientists, Tomsk, 24–27 (month as printed) 2018, vol. 7, pp. 186–188. Tomsk State University Publishing House.
- title-orig: Алгоритмизация системы хранения данных для компьютерного томографа
- lang: ru
- type: conference
- tier: T3 (student conference paper)
- copyright: FR (repository rights field: openAccess; no licence)
- read-copy: https://earchive.tpu.ru/bitstream/11683/50944/1/conference_tpu-2018-C21_V7_p186-188.pdf (TPU repository, handle 11683/50944; local library/ct-data-storage-algorithmisation_chasovnikov_2018.pdf, .txt)
- found: 2026-11-11 WebSearch "подсистема хранения данных компьютерного томографа база данных метаданные эксперимента Томский политехнический"
- areas: P0-04, P0-11
- summary (translated, paraphrased): Describes a data-management subsystem built into the information system of a laboratory X-ray CT scanner under development at Tomsk Polytechnic.
  Lists what one experiment produces and must be kept in full: raster image files in DICOM (DCM) format, scanner settings, computed parameters, metadata describing the experiment, and descriptions of the reconstruction algorithms used.
  A relational database (PostgreSQL) holds a hierarchy Tomograph → Research → Detector → Algorithm → Data; each experiment directory has a head XML file describing the experiment's files, which is checked against the database structure and loaded as a new record; local and remote stores support attribute search, remote copy and selective replication.
- concepts: система хранения данных СХД (data storage system); метаданные эксперимента (experiment metadata); головной XML-файл (head XML file); формат DCM; параметры настройки томографа (scanner settings); алгоритм реконструкции (reconstruction algorithm) as a stored record with output data type and format
- inputs/outputs: experiment directory (DCM images, settings, XML descriptor) → database record with searchable attributes
- reported-results: single-attribute search about 1 s on a 40 GB database (as stated, conditions not given)
- stated-limitations: short conference paper; table fields listed but not defined; no geometry or spectrum fields beyond "measurement parameters" and "DAQ settings"
- follow-up: the related article "Система хранения данных компьютерного томографа" (Chasovnikov, supervisor Obkhodsky; only a CORE copy found, core.ac.uk/download/161605634.pdf, not fetched: known bot wall)

## Language sweep 2026-11-11 — Brazil (pt)

### lossless-compression-ct-projections-wavelet_sanches_2001
- cite: Sanches, I. J. (2001). Compressão sem perdas de projeções de tomografia computadorizada usando a transformada Wavelet [Lossless compression of computed tomography projections using the wavelet transform]. MSc dissertation, Universidade Federal do Paraná, Programa de Pós-Graduação em Informática (supervisor E. P. Ribeiro). 127 pp. hdl:1884/24753
- title-orig: Compressão sem perdas de projeções de tomografia computadorizada usando a transformada Wavelet
- lang: pt
- type: thesis-msc
- tier: T3
- copyright: FR (UFPR institutional repository; no licence or rights field shown)
- read-copy: https://acervodigital.ufpr.br/xmlui/bitstream/handle/1884/24753/D%20-%20SANCHES%2c%20IONILDO%20JOSE.pdf?sequence=1&isAllowed=y (repository scan with OCR; local library/lossless-compression-ct-projections-wavelet_sanches_2001.pdf, .txt)
- found: 2026-11-11 OpenAlex (language:pt) "tomografia computadorizada industrial formato de dados" → sibling record of Martins 2002
- areas: P0-04, P0-11
- summary (translated, paraphrased): Argues that CT projections (sinograms) must be stored losslessly because any loss propagates into the reconstruction, and evaluates reversible integer-to-integer wavelet transforms (S, (1,3), (2,6), (5,3) and S+P, lifting-based with precision preservation) followed by arithmetic or Huffman coding.
  Test data: ten 16-bit sinograms from a laboratory X-ray tomograph (e.g. 768 detector columns × 90 angles), of an acrylic test phantom, concrete, a cable, babaçu nut, teeth and other samples, with reconstructions in an appendix.
  Gives first-order entropies of the raw sinograms and of the transform coefficients, compressed file sizes and a comparison with general-purpose gzip; also splits each 16-bit sinogram into most- and least-significant byte planes.
  Reviews lossless image coding of the time (DPCM, lossless JPEG, JPEG-LS, CALIC, BTPC, JPEG 2000 drafts) as background only; no restriction statements found in the text.
- concepts: senograma (sinogram); compressão sem perdas (lossless compression); transformada wavelet de inteiros (integer wavelet transform); lifting scheme; transformada S+P; codificação aritmética (arithmetic coding); entropia de primeira ordem (first-order entropy); bits por pixel (bpp)
- inputs/outputs: 16-bit sinogram → losslessly compressed bit stream (and back)
- materials/conditions: acrylic phantom, concrete, cable, plant seed, teeth; 16-bit projections; detector and energy details not given in the parts read
- reported-results: S+P gave the lowest coefficient entropy on all ten 16-bit sinograms (mean 5.56 bpp vs 5.63–6.19 bpp for the other transforms; raw first-order entropy 6.19–7.13 bits); mean compressed size 96,691 bytes (S+P + arithmetic), 96,954 (S+P + Huffman) vs 120,820 (gzip); on byte-split data the S transform was best (mean 4.96 bpp); all as stated by the author
- stated-limitations: ten images only; a single scanner; computational cost higher for the byte-split variant
- implementations-mentioned: own implementation (not published); gzip used for comparison
- follow-up: Martins, V. (2002), Avaliação da taxa de compressão sem perdas em projeções de tomografia computadorizada, MSc UFPR, hdl:1884/24743 (same group, not read)

## Language sweep 2026-11-11 — found through the sweep's DICONDE queries (en)

### dicom-to-tiff-archival-nuclear-stockpile_mcguiness_2026
- cite: McGuiness, L. (2026). DICOMs, Missiles, and Metadata: The U.S. Nuclear Weapons Program Leverages a Medical Standard. Issues in Science and Technology Librarianship (short communication, published 2026-01-07). doi:10.29173/istl2937. LANL report LA-UR-25-29163.
- lang: en
- type: journal
- tier: T1 (peer-reviewed library-science journal; short communication)
- copyright: OL:CC-BY-NC-4.0 (per OpenAlex for the publisher version; DOAJ lists CC BY-SA); AAM with US Government licence notice read
- read-copy: https://www.osti.gov/servlets/purl/3374227 (accepted manuscript via OSTI; local library/dicom-to-tiff-archival-nuclear-stockpile_mcguiness_2026.pdf, .txt). The publisher host (journals.library.ualberta.ca) was not fetched: its robots.txt disallows AI agents by name.
- found: 2026-11-11 OpenAlex search "DICONDE" (publication_year > 2021)
- areas: P0-04, P0-11
- summary: Case report from a national-laboratory research library on making about 1,243 DICOM files of industrial radiographs and CT of weapon components findable and viewable in an institutional repository.
  Each record keeps three files: the original DICOM (preservation copy), a TIFF access copy, and a plain-text dump of all metadata including recursively flattened nested sequences (pixel data excluded).
  Conversion logic keyed on SamplesPerPixel, BitsAllocated and PhotometricInterpretation: 8-bit grey → 8-bit TIFF, >8-bit grey → 16-bit TIFF, RGB kept, YBR converted to RGB, unknown → 8-bit grey with a log entry.
  Problems met: 16-bit sources saved as 8-bit, low-contrast or black outputs, files missing PhotometricInterpretation, very large metadata (thousands of fields); fixed by checking BitsAllocated and rescaling pixel values to the full 16-bit range; subject-matter experts compared originals and copies visually.
  States that the radiographers repurposed medical DICOM fields in a DICONDE-like way (e.g. weapon system in Patient ID, part serial number in Patient Name).
- concepts: preservation copy vs access copy; DICOM nested sequences (VR SQ); metadata sidecar (TXT); BitsAllocated/BitsStored; PhotometricInterpretation (MONOCHROME1, RGB, YBR_FULL); value rescaling; repurposed patient fields
- inputs/outputs: DICOM files (radiographs, CT) → TIFF access copies + TXT metadata dumps, alongside the original DICOM
- reported-results: 1,243 files converted; experts saw no loss of structural detail in side-by-side comparison (as stated; no quantitative check)
- stated-limitations: some nonstandard DICOM files defaulted to 8-bit; metadata excluded selected fields; the rescaling step changes stored grey values (as described; the author does not discuss quantitative use)
- implementations-mentioned: own Python script using pydicom, Pillow, NumPy (not published)
- follow-up: none in scope (references are trade press and the DICOM standard)
