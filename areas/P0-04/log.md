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
