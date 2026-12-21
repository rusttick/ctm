[Home](../../README.md) › [Topics](../README.md) › [CT data formats and metadata](README.md) › Acquisition metadata for CT metrology

# Acquisition metadata for CT metrology

[Metadata](../../glossary/m.md#metadata) are the facts stored beside the image data: how the scan was made, with which source, filters and detector, and how the data were processed afterwards.
A measurement pipeline needs them to correct the data, to judge their quality and to repeat the work; the record found only two field lists that cover a laboratory CT scan in full.

## In brief

- A community [JSON](../../glossary/j.md#json) [schema](../../glossary/s.md#schema) for laboratory CT ("lab_CT") lists source, filters, geometry, scaling, detector, acquisition, reconstruction and environment fields.
- The CTSimU scenario format describes a real or simulated industrial scan with every value given with unit, [standard uncertainty](../../glossary/s.md#standard-uncertainty) and drift.
- Only these two carry an explicit [X-ray spectrum](../../glossary/x.md#x-ray-spectrum); DICOM, NeXus and [NXtomo](../../glossary/n.md#nxtomo) carry tube settings at most.
- NeXus base classes and DICOM modules offer many optional fields; the tomography minimum (NXtomo) requires almost none of them.
- Users report that scanners name metadata differently, even within one manufacturer, and that some fields are proprietary.
- One project turned a NeXus-like CT schema into an [ontology](../../glossary/o.md#ontology) with machine-checkable forms.

## Field lists

- The lab_CT schema describes one micro- or nano-CT measurement on a laboratory tube instrument [lab_CT schema](../../sources/l/lab-ct-metadata-schema_kit_2024.md):
  - required top level: title, technique, links to related records, purpose, start and end time, acquisition software and version, user, instrument and data;
  - source: tube identity, anode and target material, target thickness, shape and tilt, voltage, current or power, focal-spot mode, source drift, characteristic line and an energy spectrum field;
  - beam and optics: beam geometry (cone, parallel and others), divergence, up to two [filters](../../glossary/p.md#prefilter) plus additional ones (material and thickness), collimator, and X-ray microscope optics;
  - geometry and scaling: [source-to-object](../../glossary/s.md#source-to-object-distance) and [object-to-detector](../../glossary/o.md#object-to-detector-distance) distances, magnification, stage motor positions with drift and shift, and measured and reference scaling factors;
  - detector: type, size, pixel size, sensor material and thickness, [binning](../../glossary/b.md#binning), [bit depth](../../glossary/b.md#bit-depth), gain, cooling temperature, [energy threshold](../../glossary/e.md#energy-threshold), bad-pixel map;
  - acquisition: number of [projections](../../glossary/p.md#projection), start, end and step angle, exposure, frames averaged, numbers of dark and bright images, total time, scanning mode;
  - reconstruction and data: algorithm, software and version, filter, region, image and volume pixel size per axis with [uncertainty](../../glossary/u.md#uncertainty) fields, grey-value representation, bit-depth conversion range, file format and header;
  - environment: room temperature and humidity, and in-situ cells.
- The CTSimU scenario format documents a real industrial scan or fully describes a virtual one [CTSimU scenario format](../../sources/c/ctsimu-scenario-file-format_bam_2023.md):
  - sections for environment, geometry (source, detector, stage), detector, source, samples, acquisition, materials and software settings, plus a separate metadata file for the projection and volume files;
  - detector: pixel count and pitch, bit depth, integration time, image lag, grey-value response, efficiency curve, noise, [resolution](../../glossary/r.md#resolution) or MTF, bad-pixel map, [scintillator](../../glossary/s.md#scintillator), window and filters;
  - source: voltage, current, target, focal-spot profile, spectrum file, window and filter stacks;
  - acquisition: start and stop angle, direction, stop-and-go or continuous, number of projections, dark and flat counts, whether projections are already corrected, binning;
  - materials: density and composition; non-ideal motion as deviations and drifts, on [Describing projection geometry in files](projection-geometry-conventions.md).
- The DICOM CT and X-ray modules carry tube settings, filters, distances, detector details and calibration dates; see [DICONDE and DICOM](diconde-and-dicom.md) [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).
- The NeXus base classes, all optional unless an application definition requires them, offer [NeXus base classes](../../sources/n/nexus-base-classes_niac_2026.md):
  - source: voltage, current, power, target and anode material, source size, and an optional spectral distribution;
  - filters and attenuators: type, thickness, density, chemical formula, transmission data;
  - detector: pixel size and offset arrays, distance and angles, sensor material and thickness, bit depth, gain, saturation value, calibration date and method;
  - detector corrections: flags saying whether flat-field, pixel-mask, count-rate and angular corrections were already applied, with the correction arrays.
- The NXtomo minimum and the [Data Exchange](../../glossary/d.md#data-exchange) layout require angles and image types but no cone-beam distances, [tube voltage](../../glossary/t.md#tube-voltage) or filters; see [HDF5, NeXus and Data Exchange](hdf5-nexus-and-data-exchange.md) [NXtomo definition](../../sources/n/nxtomo-application-definition_niac_2026.md).

## Source, spectrum and filters

- Explicit spectra appear only in lab_CT and CTSimU.
  CTSimU gives photons per second, steradian and milliampere per energy bin, including the tube window but not external filters [CTSimU scenario format](../../sources/c/ctsimu-scenario-file-format_bam_2023.md).
- The DICOM filter-material codes do not include typical industrial filter alloys such as brass or stainless steel [DICOM PS3](../../sources/d/dicom-ps3_nema_2026.md).
- How spectra are used and estimated is on [Estimating the effective spectrum](../xray-physics-and-material-limits/spectrum-estimation-from-transmission.md) and [Projection correction (stage B)](../../stages/B-projection-correction.md).

## Detectors that count photons

- A photon-counting data set adds the energy thresholds (15 and 30 keV), projections per threshold, and flat fields per energy bin taken from slabs of PMMA and aluminium [Zhou et al. 2025](../../sources/p/photon-counting-cone-beam-dataset_zhou_2025.md).
  - Stated conditions: 80 kV, 200 µA, 0.5 mm aluminium filter, 100 µm pixels.
- An open reconstruction library adds a channel axis to its acquisition geometry for energy or time channels; energies are an array index there, not a physical axis [Papoutsellis et al. 2021](../../sources/c/core-imaging-library-part2_papoutsellis_2021.md).

## Semantic descriptions

- A [synchrotron](../../glossary/s.md#synchrotron) nano-CT group built a measurement schema whose hierarchy follows NeXus, then split off a separate laboratory CT schema (lab_CT) [Kirchner et al. 2026](../../sources/n/nano-ct-ontology-eln_kirchner_2026.md).
  - The schema became an OWL ontology; numbers such as pixel size are value objects linked to quantities and units.
  - SHACL shapes both generate data-entry forms in an electronic lab notebook and validate graphs supplied from outside.
- That ontology is aligned to a materials-science core ontology whose pattern, aligned with W3C [PROV](../../glossary/p.md#provenance), is process – device – object – value object [Bayerlein et al. 2024](../../sources/p/pmd-core-ontology-interoperability_bayerlein_2024.md).
  - Objects derive from other objects, so a specimen's history becomes a provenance chain; the paper's examples are heat treatment and tensile testing, not CT.

## Processing history

- NeXus records processing in NXprocess groups (program, version, date, parameters) [Könnecke et al. 2015](../../sources/n/nexus-data-format_koennecke_2015.md).
- Data Exchange keeps a provenance table of processing steps with links to their parameters [De Carlo et al. 2014](../../sources/s/scientific-data-exchange-hdf5_decarlo_2014.md).
- [OME-Zarr](../../glossary/o.md#ome-zarr) stores derived label images with the [raw data](../../glossary/r.md#raw-data) [Moore et al. 2021](../../sources/o/ome-ngff-next-generation_moore_2021.md); DICOM ties objects together by [UIDs](../../glossary/u.md#unique-identifier) and a frame of reference.

## What users report

- A network of non-clinical CT users states that raw and metadata files are usually incompatible across scanners, even within one manufacturer [Gignac et al. 2024](../../sources/t/tomography-users-research-network_gignac_2024.md).
  - Acquisition fields are named differently and some are proprietary, so users cannot read metadata from instruments they have not used.
  - DICOM and the OME formats are named as rare successful standardisations; synchrotron communities define metadata well.
- A natural-history CT handbook states that its community has no metadata standard and gives a minimum list for in-house systems [Keklikoglou et al. 2019](../../sources/m/micro-ct-natural-history-best-practice_keklikoglou_2019.md):
  - dataset and specimen identifiers, purpose, persons per action, preparation, scan date and all scan parameters;
  - storage location, licence, provenance and version, and links to derived publications or data.
- A Russian CT scanner project keeps scanner settings, computed parameters, experiment metadata and reconstruction-algorithm descriptions with every experiment [Chasovnikov & Popov 2018](../../sources/c/ct-data-storage-algorithmisation_chasovnikov_2018.md).

## Gaps and open questions

- Spectrum and filter fields exist only in lab_CT and CTSimU.
- No source maps lab_CT, CTSimU, NeXus and DICOM fields onto each other.
- A further JSON exchange format for reconstruction geometry is named in one project report, but no open specification was found [CTSimU scenario format](../../sources/c/ctsimu-scenario-file-format_bam_2023.md).

## See also

- [Voxel size, coordinates and grey-value scaling](voxel-size-and-coordinates.md) — scaling fields and what "voxel size" means.
- [Describing projection geometry in files](projection-geometry-conventions.md) — how geometry fields are organised.
- [Raw data and data levels in CT files](raw-data-and-data-levels.md) — worked data packages with their acquisition tables.
- [Formats for result records](../../stages/result-record-formats.md) — scan metadata inside result records.

## Sources

- [Bayerlein et al. 2024](../../sources/p/pmd-core-ontology-interoperability_bayerlein_2024.md) — PMD Core Ontology: Achieving semantic interoperability in materials science
- [Chasovnikov & Popov 2018](../../sources/c/ct-data-storage-algorithmisation_chasovnikov_2018.md) — Алгоритмизация системы хранения данных для компьютерного томографа [Algorithmisation of the data storage system for a computed tomograph]
- [De Carlo et al. 2014](../../sources/s/scientific-data-exchange-hdf5_decarlo_2014.md) — Scientific data exchange: a schema for HDF5-based storage of raw and analyzed data
- [Gignac et al. 2024](../../sources/t/tomography-users-research-network_gignac_2024.md) — The role of networks to overcome large-scale challenges in tomography: The non-clinical tomography users research network
- [Keklikoglou et al. 2019](../../sources/m/micro-ct-natural-history-best-practice_keklikoglou_2019.md) — Micro-computed tomography for natural history specimens: a handbook of best practice protocols
- [Kirchner et al. 2026](../../sources/n/nano-ct-ontology-eln_kirchner_2026.md) — An ontology-based description of nano computed tomography measurements in electronic laboratory notebooks
- [KIT Data Manager / NFFA-Europe contributors 2025](../../sources/l/lab-ct-metadata-schema_kit_2024.md) — Lab CT metadata schema (JSON Schema draft 2020-12): "lab_CT.json"
- [Könnecke et al. 2015](../../sources/n/nexus-data-format_koennecke_2015.md) — The NeXus data format
- [Moore et al. 2021](../../sources/o/ome-ngff-next-generation_moore_2021.md) — OME-NGFF: a next-generation file format for expanding bioimaging data-access strategies
- [NEMA 2026](../../sources/d/dicom-ps3_nema_2026.md) — DICOM PS3 2026d — Digital Imaging and Communications in Medicine, Parts 1–22 (notably PS3.3 Information Object Definitions, PS3.5 Data Structures and Encoding, PS3.6 …
- [NeXus International Advisory Committee 2026a](../../sources/n/nexus-base-classes_niac_2026.md) — NeXus base classes NXsource, NXattenuator, NXfilter, NXdetector, NXtransformations
- [NeXus International Advisory Committee 2026b](../../sources/n/nxtomo-application-definition_niac_2026.md) — NXtomo (X-ray or neutron tomography raw data) and NXtomoproc (tomography reconstruction result) application definitions
- [Papoutsellis et al. 2021](../../sources/c/core-imaging-library-part2_papoutsellis_2021.md) — Core Imaging Library — Part II: multichannel reconstruction for dynamic and spectral tomography
- [WIPANO CTSimU Project 2023](../../sources/c/ctsimu-scenario-file-format_bam_2023.md) — CTSimU Scenario Descriptions — a data format specification in JSON, version 1.2 (2023-09-05)
- [Zhou et al. 2025](../../sources/p/photon-counting-cone-beam-dataset_zhou_2025.md) — A cone-beam photon-counting CT dataset for spectral image reconstruction and deep learning

## Built from

- [areas/P0-04/digest.md](../../../areas/P0-04/digest.md) — L3 topic 6, coverage, open questions on spectrum and filters; L2 topics 6 and 8 (semantics and community)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-04; § 3.4; § 3.8; § 4 track T08; § 5.1 track T08 item
- [AREAS.md](../../../AREAS.md) — scope note for P0-04 (metadata needed for metrology)

<!-- referenced-by:start -->
## Referenced by

- [CT data formats and metadata](README.md)
- [Describing projection geometry in files](projection-geometry-conventions.md)
- [Estimating the effective spectrum from tube data and transmission measurements](../xray-physics-and-material-limits/spectrum-estimation-from-transmission.md)
- [Formats for result records](../../stages/result-record-formats.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: J](../../glossary/j.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: O](../../glossary/o.md)
- [HDF5, NeXus and Data Exchange](hdf5-nexus-and-data-exchange.md)
- [Ontologies and semantic approaches for certificates](../digital-quality-infrastructure/ontologies-for-certificates.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Raw projections (data level D0)](../../data-levels/D0-raw-projections.md)
- [Results data model (stage S)](../../stages/S-results-data-model.md)
- [Results data model and records](../../threads/results-and-records.md)
- [Topics](../README.md)
<!-- referenced-by:end -->
