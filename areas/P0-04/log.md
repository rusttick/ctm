# P0-04 provenance log

Format: <YYYY-MM-DD> | <agent-id> | <service> | <query, snowball step or URL> | <hits> | <action and slugs>

2026-11-08 | P0-04-seed | - | pass: seed started | - | -
2026-11-08 | P0-04-seed | WebSearch | ASTM E2339 DICONDE E2767 E2699 E2738 current edition | 10 | leads: nimonik, iteh, standards.ie catalogue pages
2026-11-08 | P0-04-seed | curl | cdn.standards.iteh.ai ASTM-E2339-21.pdf sample | 0 | not a PDF (BlobNotFound XML); deleted
2026-11-08 | P0-04-seed | WebFetch | document-center.com ASTM-E2339 | 0 | blocked:403 (catalogue page only; nothing lost)
2026-11-08 | P0-04-seed | WebFetch | standards.nimonik.com/products/astm/e2339/ | 1 | included astm-e2339-diconde_astm_2021 — blocked:PW; primary NDE imaging data standard, base of the DICONDE family; no free alternative except DICOM itself
2026-11-08 | P0-04-seed | WebSearch; WebFetch store.astm.org/e2767-24.html | E2767 DICONDE CT | 10 | included astm-e2767-diconde-ct_astm_2024 — blocked:PW; the only CT-specific NDE data-format standard found; no free alternative. store.astm.org shows a notice prohibiting use of AI on ASTM standards: only catalogue facts recorded; flag for orchestrator (§ 4.4, human-read only if bought)
2026-11-08 | P0-04-seed | WebSearch | DICONDE method-specific practices E2663 E2699 E2738 E2934 E3147 E3169 | 10 | included astm-e2699-diconde-dr_astm_2023, astm-e2738-diconde-cr_astm, astm-e3147-diconde-interoperability_astm_2025, astm-e3169-diconde-guide_astm (all blocked:PW, title-level); E2663 (UT) and E2934 (ET) noted as out of CT scope
2026-11-08 | P0-04-seed | curl | cdn.standards.iteh.ai ASTM-E3169-18.pdf sample | 0 | not a PDF (BlobNotFound); deleted
2026-11-08 | P0-04-seed | curl | dicom.nema.org PS3.3 2026d front matter, Notice, sections C.8.2, C.7.6.2, C.8.7.10, C.8.21.3 | 1 | included dicom-ps3_nema_2026 (terms checked: liability disclaimer only)
2026-11-08 | P0-04-seed | OpenAlex | search "NeXus data format"; "Scientific Data Exchange HDF5 tomography"; "OME-Zarr cloud-optimized bioimaging" | 18 | leads: Könnecke 2015, De Carlo 2014, Moore 2021, Moore 2023
2026-11-08 | P0-04-seed | curl | journals.iucr.org PDFs po5029, pp5047 | 0 | blocked:BW (Cloudflare challenge); used PMC where available
2026-11-08 | P0-04-seed | PMC idconv + NCBI efetch | PMC4453170 | 1 | included nexus-data-format_koennecke_2015 (CC-BY-2.0-UK)
2026-11-08 | P0-04-seed | NCBI efetch | PMC8648559 | 1 | included ome-ngff-next-generation_moore_2021 (CC-BY-4.0)
2026-11-08 | P0-04-seed | NCBI efetch | PMC10492740 | 1 | included ome-zarr-cloud-optimized_moore_2023 (CC-BY-4.0)
2026-11-08 | P0-04-seed | curl | ngff.openmicroscopy.org/specifications/0.5/; github ome/ngff LICENSE.md | 1 | included ome-ngff-specification-0-5_ngff_2025 (W3C Software and Document License)
2026-11-08 | P0-04-seed | curl | zarr-specs.readthedocs.io v3 core; github zarr-developers/zarr-specs licence | 1 | included zarr-v3-core-specification_zarr_2023 (CC-BY)
2026-11-08 | P0-04-seed | curl | manual.nexusformat.org NXtomo, NXtomoproc; github nexusformat/definitions licence | 1 | included nxtomo-application-definition_niac_2026 (LGPL)
2026-11-08 | P0-04-seed | curl | manual.nexusformat.org base classes NXsource, NXattenuator, NXfilter, NXdetector, NXtransformations | 1 | included nexus-base-classes_niac_2026 (LGPL)
2026-11-08 | P0-04-seed | OpenAlex locations; OSTI search | doi:10.1107/S160057751401604X | 1 | included scientific-data-exchange-hdf5_decarlo_2014 (read PSI DORA repository copy)
2026-11-08 | P0-04-seed | WebSearch; curl | HDF5 File Format Specification; support.hdfgroup.org _f_m_t4.html; HDFGroup/hdf5 LICENSE | 17 | included hdf5-file-format-specification-4_hdfgroup_2026
2026-11-08 | P0-04-seed | curl | https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.pdf | 1 | excluded (ip-restricted); local copy deleted
2026-11-08 | P0-04-seed | curl | loc.gov FDD fdd000022 | 1 | excluded (ip-restricted)
2026-11-08 | P0-04-seed | curl | loc.gov FDD fdd000229 | 1 | excluded (ip-restricted)
2026-11-08 | P0-04-seed | grep | all included texts so far checked for restriction statements | 0 | none found
2026-11-08 | P0-04-seed | curl | loc.gov FDD fdd000328 (BigTIFF) | 1 | included bigtiff-format-description_loc_2024 (PD)
2026-11-08 | P0-04-seed | curl | ome-model.readthedocs.io OME-TIFF specification; openmicroscopy.org ome.xsd 2016-06; ome/ome-model LICENSE.md | 1 | included ome-tiff-specification_ome_2025 (BSD-2-Clause; no restriction statements)
2026-11-08 | P0-04-seed | curl | teem.sourceforge.net/nrrd/format.html | 1 | included nrrd-format-definition_kindlmann_2005 (no restriction statements)
2026-11-08 | P0-04-seed | curl | itk.org/Wiki/ITK/MetaIO/Documentation (redirect to ITKWikiArchive) | 1 | included metaio-metaimage-documentation_itk_2012 (no restriction statements)
2026-11-08 | P0-04-seed | curl | docs.vtk.org VTK file formats: legacy, XML, VTKHDF specification | 1 | included vtk-file-formats_vtk_2026 (no restriction statements)
2026-11-08 | P0-04-seed | curl | nifti.nimh.nih.gov/pub/dist/src/niftilib/nifti1.h | 0 | 404
2026-11-08 | P0-04-seed | WebSearch; curl | NIfTI-1 qform sform; afni.nimh.nih.gov nifti1_cox.pdf | 18 | included nifti-1-data-format_cox_2004 (PD)
2026-11-08 | P0-04-seed | OpenAlex; Crossref | search "DICONDE" | 10+10 | leads: ECNDT 2023 DLR paper, Handbook of NDE 4.0 DICONDE chapter, DICONDE in AAS (2026), dent digital twin (2026), ASTM E3463-25, E3169-26
2026-11-08 | P0-04-seed | curl | ndt.net ECNDT2023_PAPER_195.pdf | 0 | blocked:403 (BW, as known); elib.dlr.de/195772 returned 401
2026-11-08 | P0-04-seed | curl | elib.dlr.de/196684/1/ECNDT2023_PAPER_195.pdf | 1 | included diconde-ndt-data-exchange_jacob_2023 (CC-BY-4.0)
2026-11-08 | P0-04-seed | Fraunhofer Publica REST (publica-rest.fraunhofer.de, no login) | handles publica/523810 (wrong item), 523812, 502211, 484413 | 1 | included diconde-asset-administration-shell_leinenbach_2026 (CC-BY-4.0); handbook chapter records 502211/484413 have no file
2026-11-08 | P0-04-seed | OpenAlex | doi:10.1007/978-3-030-48200-8_6-1 (Casperson, Leinenbach, Martin 2025, DICONDE: Enabling FAIR Data and Communication in NDE 4.0, Handbook of NDE 4.0, Springer) | 1 | blocked:PW — the only review-type text on DICONDE found; no free copy in repositories; cited as background by the AAS paper
2026-11-08 | P0-04-seed | OpenAlex; NCBI efetch | Sci Data walnut cone-beam collection PMC6805882 | 1 | included cone-beam-ct-walnut-data-collection_dersarkissian_2019 (CC-BY-4.0)
2026-11-08 | P0-04-seed | OpenAlex; curl | nature.com s40494-026-02480-0 PDF | 1 | included heritage-ct-dicom-pipeline_song_2026 (CC-BY-4.0)
2026-11-08 | P0-04-seed | normoff.gov.sk API | name=12052 | 7 | included iso-12052-dicom_iso_2026 (blocked:PW; low importance because NEMA DICOM text is free)
2026-11-08 | P0-04-seed | curl | imagej.net/ij/docs/guide/user-guide.pdf | 1 | included imagej-user-guide_ferreira_2012 (no restriction statements; grep for 'Ferreira' hit an unrelated P0-11 author, not a duplicate)
2026-11-08 | P0-04-seed | WebSearch | ASTM E1475 data fields digital radiological examination | 10 | included astm-e1475-radiological-data-fields_astm_2023 (blocked:PW, title-level); an unauthorised full-text copy in the results was not opened and is logged in excluded.md
2026-11-08 | P0-04-seed | PMC idconv; NCBI efetch | doi:10.1016/j.jsb.2015.04.002 (PMC4642651) | 1 | included mrc2014-format-extensions_cheng_2015 (CC-BY-4.0)
2026-11-08 | P0-04-seed | OpenAlex; curl | metadata schema CT ontology; nature.com s41597-026-07052-2 PDF | 8 | included nano-ct-ontology-eln_kirchner_2026 (CC-BY-4.0); lead: NFFA lab_ct schema
2026-11-08 | P0-04-seed | curl | metarepo.nffa.eu/api/v1/schemas/lab_ct; github kit-data-manager/Metadata-Schemas-for-Materials-Science licence and last commit | 1 | included lab-ct-metadata-schema_kit_2024 (CC0-1.0)
2026-11-08 | P0-04-seed | OpenAlex; NCBI efetch | doi:10.1098/rsta.2020.0192 (PMC8255949) | 1 | included core-imaging-library-part1_jorgensen_2021 (CC-BY-4.0; vendor formats recorded only as named facts)
2026-11-08 | P0-04-seed | OpenAlex locations; curl | doi:10.1364/OE.24.025129; ir.cwi.nl/pub/24770/24770D.pdf | 1 | included astra-toolbox-fast-flexible_vanaarle_2016
2026-11-08 | P0-04-seed | - | pass: seed complete; digest L3/L2 written; 35 entries (26 read, 9 blocked:PW), 5 exclusions, 0 supplanted | - | -
2026-11-09 | P0-04-snowball | - | pass: snowball started (leads from seed digest, follow-up fields, scope additions B2) | - | -
2026-11-09 | P0-04-snowball | WebSearch; curl | openCTJSON (from P0-09 advanct report) → bamresearch.github.io/ctsimu-scenarios PDF v1.2 | 1 | included ctsimu-scenario-file-format_bam_2023 (Apache-2.0)
2026-11-09 | P0-04-snowball | WebSearch | "openCTJSON"; "OpenCT" reconstruction file format JSON projection matrices | 18 | no-new: no open specification of openCTJSON found; only vendor documentation would describe it (§ 4.3, not pursued); GitHub code search not used
2026-11-09 | P0-04-snowball | OpenAlex; NCBI efetch | follow-up doi:10.1038/s41597-023-02484-6 (PMC10477177) | 1 | included 2detect-ct-dataset-machine-learning_kiss_2023 (CC-BY-4.0)
2026-11-09 | P0-04-snowball | OpenAlex; NCBI efetch | doi:10.1038/s41597-025-06246-4 (PMC12714755), from openCTJSON search results | 1 | included photon-counting-cone-beam-dataset_zhou_2025 (CC-BY-4.0; biological sample, detector metadata only)
2026-11-09 | P0-04-snowball | OpenAlex; NCBI efetch | follow-up CIL Part II doi:10.1098/rsta.2020.0193 (PMC8255950) | 1 | included core-imaging-library-part2_papoutsellis_2021 (CC-BY-4.0)
2026-11-09 | P0-04-snowball | HAL API; curl | "Reconstruction Toolkit" Rit → hal-04753304 (RTK v2, ICCR 2024); RTK v1 doi:10.1088/1742-6596/489/1/012079 no HAL file | 3 | read RTK v2 paper (background only, cited inside rtk-3d-circular-geometry_rtk_2026)
2026-11-09 | P0-04-snowball | curl | openrtk.org/Doxygen/DocGeo3D.html → docs.openrtk.org Geometry page; RTK LICENSE.TXT | 1 | included rtk-3d-circular-geometry_rtk_2026 (Apache-2.0)
2026-11-09 | P0-04-snowball | OpenAlex search "tomosipo"; HAL API | doi:10.1364/oe.439909 → hal-03722417 | 1 | included tomosipo-3d-tomography-python_hendriksen_2021 (FR, HAL author version)
2026-11-09 | P0-04-snowball | OpenAlex locations; curl | TIGRE doi:10.1088/2057-1976/2/5/055010: opus.bath.ac.uk returned an HTML page instead of the PDF; CERN CDS record without file link; iopscience known bot wall | 0 | blocked:BW — TIGRE: a MATLAB-GPU toolbox for CBCT image reconstruction (Biguri et al. 2016, CC-BY); geometry parameterisation of a widely used open toolbox; free copy exists but not reachable by script → MANUAL_DOWNLOADS candidate
2026-11-09 | P0-04-snowball | curl | dicom.nema.org PS3.3 C.8.15.3.1–10 (Enhanced CT functional groups), C.8.11.4 (DX Detector), PS3.10 ch. 7, PS3.16 CID 10006 | 4 | no new source; dicom-ps3_nema_2026 extended with a snowball addendum (follow-up of its own entry)
2026-11-09 | P0-04-snowball | curl | dicom.nema.org PS3.5 § 8.2, Annex A.4, table of contents | 3 | no new source; compressed transfer syntax list added to dicom-ps3_nema_2026 (names only; no IP statements found in these pages)
2026-11-09 | P0-04-snowball | curl | rfc-editor.org RFC 1951 (scope addition: codec IP status) | 1 | excluded (ip-restricted); local copy deleted
2026-11-09 | P0-04-snowball | curl | rfc-editor.org RFC 8878 (Zstandard), scope addition codec IP status | 1 | included zstandard-compression-rfc8878_collet_2021 (no restriction statement in text)
2026-11-09 | P0-04-snowball | curl | raw.githubusercontent.com lz4/lz4 doc/lz4_Frame_format.md, lz4_Block_format.md | 1 | included lz4-frame-format_collet_2020 (copy permission notice; no restriction statement)
2026-11-09 | P0-04-snowball | curl | raw.githubusercontent.com Blosc/c-blosc2 README_CHUNK_FORMAT.rst, README_CFRAME_FORMAT.rst, LICENSE.txt | 1 | included blosc2-chunk-format_blosc_2026 (BSD-3-Clause; no restriction statement)
2026-11-09 | P0-04-snowball | WebFetch; curl | itu.int T-REC-T.800 (JPEG 2000 core coding system; also ISO/IEC 15444-1) edition list; recommendation page returned an empty body to curl | 4 editions | not read: the IP-rights front matter could not be checked, so the text was left unread (grey, § 4); JPEG XL (ISO/IEC 18181) and HTJ2K (T.814 / ISO/IEC 15444-15) not pursued for the same reason
2026-11-09 | P0-04-snowball | WebSearch; curl | HDF5 registered filter plugins (follow-up of hdf5-file-format-specification-4_hdfgroup_2026) → raw RegisteredFilterPlugins.md | 1 | included hdf5-registered-filter-plugins_hdfgroup_2026 (ids, names and licence pointers only)
2026-11-09 | P0-04-snowball | curl | zarr-specs.readthedocs.io v2/v2.0.html (follow-up of zarr-v3 entry) | 1 | included zarr-v2-storage-specification_zarr_2016
2026-11-09 | P0-04-snowball | curl | raw.githubusercontent.com saalfeldlab/n5 README.md, LICENSE.md (follow-up "N5 specification") | 1 | included n5-specification_saalfeld_2026 (BSD-2-Clause)
2026-11-09 | P0-04-snowball | WebSearch; curl | NIfTI-2 (follow-up of nifti-1 entry); nifti.nimh.nih.gov nifti2.h 404 → nitrc.org nifti2_doc.html | 9 | included nifti-2-format_nifti_2011
2026-11-09 | P0-04-snowball | curl | fits.gsfc.nasa.gov standard40 fits_standard40aa-le.pdf (seed lead) | 1 | included fits-standard-4-0_iau_2018 (no notice; codec names in § 10 listed only)
2026-11-09 | P0-04-snowball | curl | cfconventions.org CF 1.12 (seed lead netCDF/CF) | 1 | not included this pass: page fetched, domain is earth-system coordinates (lat/lon/time) with little bearing on CT volume metadata; kept as a lead for a gap-fill pass
2026-11-09 | P0-04-snowball | gh repo clone nexusformat/definitions (depth 1) | applications/, contributed_definitions/ listing; NXxbase, NXtomophase, NXarchive docs | 3 | no new source; nxtomo-application-definition_niac_2026 extended (no lab cone-beam CT definition exists)
2026-11-09 | P0-04-snowball | gh repo clone kit-data-manager/Metadata-Schemas-for-Materials-Science (depth 1, commit 7a8c568, 2026-09-18) | sibling schemas TEM, SEM, SEM-FIB tomography, APE-HE, creep, MRI; no synchrotron-CT schema | 0 | no-new: siblings are other modalities; SEM-FIB tomography schema (serial-section stacks: rows, columns, tiles, images) noted only; Joseph et al. 2021 SEM schema not pursued (not CT)
2026-11-09 | P0-04-snowball | OpenAlex; curl | PMDco (follow-up of nano-ct-ontology-eln_kirchner_2026) doi:10.1016/j.matdes.2023.112603 → KIT repository PDF | 1 | included pmd-core-ontology-interoperability_bayerlein_2024 (CC-BY-4.0 per PDF)
2026-11-09 | P0-04-snowball | OpenAlex cites:W1995415765 (forward citations of scientific-data-exchange-hdf5_decarlo_2014) | 100 | candidates: TIGRE v3, TomoBank, non-clinical tomography network, neutron imaging data processing; rest synchrotron or application papers
2026-11-09 | P0-04-snowball | curl | arxiv.org/pdf/2412.10129 (TIGRE v3) | 1 | included tigre-v3-iterative-toolbox_biguri_2025 (CC-BY-4.0; vendor loaders named only)
2026-11-09 | P0-04-snowball | curl | osti.gov purl 1427546 (TomoBank AAM) | 1 | included tomobank-tomographic-data-repository_decarlo_2018 (FR)
2026-11-09 | P0-04-snowball | curl | discovery.ucl.ac.uk 10195135 (NoCTURN paper) | 1 | included tomography-users-research-network_gignac_2024 (CC-BY-NC-4.0)
2026-11-09 | P0-04-snowball | - | Processing Neutron Imaging Data – Quo Vadis? (doi:10.1016/j.phpro.2015.07.047) | 1 | not pursued: neutron imaging (other modality); kept as a lead
2026-11-09 | P0-04-snowball | OpenAlex cites:W1980404382 (NeXus) and cites:W4383710649 (OME-Zarr), title filter tomography/computed | 8 + 4 | candidates: ESRF NXtomo paper (included), Savu, MMX-I, multimodal processing (synchrotron, not pursued); OME-Zarr citers are cryo-EM/OCT (out of scope) → no-new
2026-11-09 | P0-04-snowball | HAL; curl | hal-05075985 | 1 | included nxtomo-esrf-tomography-processing_payno_2022 (CC-BY)
2026-11-09 | P0-04-snowball | curl | raw.githubusercontent.com imagej/ImageJ ij/io/FileSaver.java, TiffDecoder.java, LICENSE.txt; GitHub API commits (1 call) | 1 | included imagej-tiff-description-convention_rasband_2026 (PD; code read under § 4.5)
2026-11-09 | P0-04-snowball | OpenAlex; WebSearch | DICONDE ndt.net leads doi:10.58286/33237 (dent digital twins, ECNDT 2026, CC-BY on ndt.net) and doi:10.58286/33306 (UT waveform DICONDE, ECNDT 2026) | 2 | blocked:BW — ndt.net blocks scripts (known); 33237: DLR elib record lists no full text; open-access on ndt.net → MANUAL_DOWNLOADS candidate (DICONDE practice with mixed data incl. point clouds and STEP; 2 corpus mentions); 33306 is ultrasonic (outside CT) → low importance
2026-11-09 | P0-04-snowball | curl | elib.dlr.de/206798 (Jacob, Raddatz, Wende 2024, The DICONDE information model for inspection of aircraft structures, CBM aerospace conference talk) | 1 | blocked:401 — PDF requires login (RW); refereed conference item; DICONDE information-model content otherwise only in the AAS paper → MANUAL_DOWNLOADS/PAYWALLED candidate, medium importance
2026-11-09 | P0-04-snowball | curl | loc.gov FDD fdd000279 (GeoTIFF) | 1 | excluded (ip-restricted); local copy deleted; GeoTIFF OGC standard not pursued for the same reason (grey)
2026-11-09 | P0-04-snowball | curl | loc.gov FDD fdd000317 (FITS_3), fdd000332 (NetCDF-4); browse_list.shtml checked (no DICOM, NIfTI, NRRD or Zarr descriptions found) | 2 | included loc-fits-format-description_loc_2023, loc-netcdf-4-format-description_loc_2012 (PD; licensing sections checked: no issues)
2026-11-09 | P0-04-snowball | curl | loc.gov RFS 2025-2026 PDF | 1 | included recommended-formats-statement_loc_2025 (PD; no volumetric-data category found)
