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
- follow-up: PS3.3 C.8.15 (Enhanced CT), C.8.11 (DX detector), PS3.10 (file format), PS3.16 Annex P (filter material codes); ISO 12052 (ISO adoption of DICOM)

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
- follow-up: ITK Software Guide image orientation (direction cosines) chapter; MetaIO repository (Phase 2)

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
- related: NEMA DICOM PS3 (dicom-ps3_nema_2026); EN 12052:2005 (CEN, older European standard); ASTM E2339 (DICONDE).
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
