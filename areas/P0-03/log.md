# P0-03 provenance log

Format: <YYYY-MM-DD> | <agent-id> | <service> | <query, snowball step or URL> | <hits> | <action and slugs>

2026-11-08 | P0-03-seed | - | pass: seed started | - | -
2026-11-08 | P0-03-seed | OpenAlex | title_and_abstract.search "model-based definition" sorted by citations | 30 | included testing-digital-thread_hedberg_2016; leads noted (Quintana 2010, Alemanni 2011, Ruemler 2016, Goher 2020, Miller 2018)
2026-11-08 | P0-03-seed | europepmc.org | PDF render PMC4904719 | - | blocked:BW (Cloudflare challenge); used NCBI efetch (eutils, no key) instead
2026-11-08 | P0-03-seed | NCBI efetch | PMC5215895 | 1 | included promoting-mbd-complete-definition_ruemler_2016
2026-11-08 | P0-03-seed | iris.polito.it | AAM of doi:10.1007/s00170-010-2699-y | 1 | included mbd-design-plm_alemanni_2011
2026-11-08 | P0-03-seed | OpenAlex locations + espace2.etsmtl.ca | doi:10.1016/j.compind.2010.01.005 | 1 | blocked:PW mbd-replace-drawings_quintana_2010 — most-cited MBD-vs-drawing paper (207 cites in OpenAlex), cited by ruemler_2016; repositories hold metadata only
2026-11-08 | P0-03-seed | journals.sagepub.com; dspace.lib.cranfield.ac.uk | doi:10.1177/0954405420971087 | 1 | blocked:BW mbd-enterprise-state-of-art_goher_2021 — CC-BY review of MBD/MBE, the only recent general MBD review found so far; manual download candidate
2026-11-08 | P0-03-seed | WebSearch | NIST MBE PMI validation and conformance testing test cases report nvlpubs | 17 | included pmi-cad-models-verification-guide_lipman_2017; leads GCR 15-997/998/999, GCR 16-003
2026-11-08 | P0-03-seed | nvlpubs.nist.gov | NIST.GCR.15-997 (from AMS 100-10 refs) | 1 | included pmi-modeling-capability-ctc-verification_cheney_2015; GCR 15-998 and 15-999 noted as follow-up
2026-11-08 | P0-03-seed | NCBI esearch (PMC) | "STEP AP242 PMI" | 15 | included testing-gdt-implementations-cad_lipman_2020; leads PMC7339768, 7340544, 5497520, 5497522, 11167730, 13189002, 6774362
2026-11-08 | P0-03-seed | NCBI esearch (PMC) | QIF / DMIS / MBD inspection | 90 | mostly off-topic; leads PMC7340544, 7437158
2026-11-08 | P0-03-seed | nvlpubs.nist.gov | jres.122.016 (PMC7339768 has no full text in XML) | 1 | included step-file-analyzer_lipman_2017
2026-11-08 | P0-03-seed | nvlpubs.nist.gov | jres.124.036 (PMC7340544) | 1 | included qif-pmi-report-software_lipman_2019
2026-11-08 | P0-03-seed | OpenAlex locations; tsapps.nist.gov | doi:10.1115/1.4029050 | 1 | included step-tolerancing-portrait_feeney_2015
2026-11-08 | P0-03-seed | OpenAlex locations | doi:10.1016/j.cad.2015.04.002 (Lipman & Lubell 2015, conformance checking of PMI in STEP) | 0 free copies | lead kept; try tsapps.nist.gov
2026-11-08 | P0-03-seed | WebSearch; nist.gov/node/557526 | "Conformance checking of PMI representation in CAD model STEP data exchange files" | 10 | blocked:PW pmi-step-conformance-checking_lipman_2015 — primary paper on checking AP242 semantic PMI against CAx-IF RP; cited by 2 corpus sources; partial free alternative: testing-gdt-implementations_lipman_2020
2026-11-08 | P0-03-seed | WebFetch | https://www.mbx-if.org/home/cax/recpractices/ | 22 RP documents listed | included rp-pmi-representation-presentation-ap242_caxif_2024 (terms checked: copyright line only)
2026-11-08 | P0-03-seed | mbx-if.org | rec_prac_cross-domain_exchange_v10.pdf | 1 | included rp-cross-domain-exchange-downstream_caxif_2026 (terms checked: copyright lines only)
2026-11-08 | P0-03-seed | WebFetch | https://qifstandards.org/download/ | 1 | blocked:RW QIF 3.0 specification PDF (name, organisation, email, newsletter consent) — primary free-of-charge definition of QIF; XSDs available openly as alternative
2026-11-08 | P0-03-seed | GitHub API (anonymous) | orgs/QualityInformationFramework/repos | 7 | included qif3-mbd-plan-schema_dmsc_2018 (clone already present from P0-05; dup check: P0-05 entry qif3-results-statistics-schema_dmsc_2018 covers results side only)
2026-11-08 | P0-03-seed | WebSearch; iso.org (403) | ISO 23952:2020 | 10 | blocked:PW iso-23952_iso_2020 — primary QIF standard; free near-equivalent ANSI/DMSC QIF 3.0 behind registration (RW); P0-05 asked P0-03 to hold this entry
2026-11-08 | P0-03-seed | grep areas/P0-05 | DMIS / ISO 22093 | 1 | dup: dmis-5-3_dmsc_2016 held by P0-05 (covers input and output language); not duplicated here
2026-11-08 | P0-03-seed | standards.iso.org | /iso/10303/ electronic inserts (EXPRESS schemas) | 1 | excluded (use-restriction: ISO Customer Licence Agreement on download)
2026-11-08 | P0-03-seed | WebSearch; iso.org (403) | ISO 10303-242:2025 edition 4 | 10 | blocked:PW iso-10303-242_iso_2025 — primary standard for semantic PMI exchange; partial free alternatives: CAx-IF RPs (FR); cited by 6 corpus sources
2026-11-08 | P0-03-seed | WebSearch | ISO 10303-21:2016 / -203:2011 / -214:2010 status | 20 | blocked:PW iso-10303-21_iso_2016 — encoding of every STEP input; 203/214 status not returned, lead kept
2026-11-08 | P0-03-seed | WebSearch; nvlpubs.nist.gov | IGES version 5.3 1996 NIST pdf public domain NBSIR | 19 | included iges-v1_nagel_1980 (PD); FIPS PUB 177-1 read and folded into its follow-up; blocked:PW iges-5-3_uspro_1996 (no lawful free copy; document-sharing copies not used) — low importance (legacy format)
2026-11-08 | P0-03-seed | WebSearch | ISO 14306 JT status; ISO 14306-1:2024 | 27 | blocked:PW iso-14306-1_iso_2024 — JT is a common derivative PMI format; no free spec found from non-vendor source
2026-11-08 | P0-03-seed | WebSearch | ISO 14739-1 PRC status; ISO 32000-2 no-cost | 19 | blocked:PW iso-14739-1_iso_2014 — 3D PDF PRC; ISO 32000-2 no-cost access and ECMA-363 (U3D, free from Ecma) still to check
2026-11-08 | P0-03-seed | WebSearch | ASME Y14.41-2019 scope; ISO 16792:2021 scope | 10 | blocked:PW iso-16792_iso_2021, asme-y14-41_asme_2019 — primary MBD authoring/presentation standards, cited by 4 corpus sources; a full-text ISO 16792 copy on a university server was seen in results and not used (not a lawful public copy)
2026-11-08 | P0-03-seed | webstore.ansi.org | ISO 16792 preview pages | 1 | blocked:BW (Cloudflare challenge)
2026-11-08 | P0-03-seed | WebSearch | MIL-STD-31000B technical data packages model-based definition 2018 pdf | 10 | included mil-std-31000-tdps-acquisition_windham_2024 (PD slides); blocked:BW mil-std-31000b_dod_2018 (EverySpec 403) — PD government standard defining authoritative vs reference TDP data; cited by 3 corpus sources; manual download from ASSIST
2026-11-08 | P0-03-seed | OpenAlex | title_and_abstract.search "engineering drawing" dimension tolerance recognition; title.search digitisation complex engineering drawings | 21 | included digitisation-complex-engineering-drawings_morenogarcia_2019; leads doi:10.3390/machines11080802, doi:10.3389/fmtec.2023.1154132, arXiv 2505.01530, doi:10.1016/j.procir.2024.10.041
2026-11-08 | P0-03-seed | OpenAlex → frontiersin.org | doi:10.3389/fmtec.2023.1154132 | 1 | included ocr-engineering-drawings-quality-control_villenatoro_2023
2026-11-08 | P0-03-seed | mdpi.com | doi:10.3390/machines11080802 (Integration of Deep Learning for Automatic Recognition of 2D Engineering Drawings, CC-BY) | 1 | blocked:BW (Access Denied to automated client) — secondary lead for drawing recognition; P1-20 may chase
2026-11-08 | P0-03-seed | OpenAlex | title_and_abstract.search "model-based definition" / "product manufacturing information" / "quality information framework", type:dissertation | 26 | included mbd-manufacturing-ecosystems_uski_2024; leads: Quintana 2011 PhD (ÉTS, fr), Minho 2024 QIF MSc (pt), Bath 2016 resource-independent CAI (closed), several MSc theses (KTH, LiU, Purdue, Tampere) noted for later
2026-11-08 | P0-03-seed | espace.etsmtl.ca | eprint 885 (Quintana 2011 thesis) | 1 | included elimination-dessins-modification-ingenierie_quintana_2011 (CC-BY-NC-ND); thesis Annex 1 gives free access to mbd-replace-drawings_quintana_2010 content (blocked:PW entry updated with read-copy note)
2026-11-08 | P0-03-seed | NCBI efetch | PMC5497520 | 1 | included linking-design-tolerancing-metrology_morse_2016
2026-11-08 | P0-03-seed | NCBI efetch | PMC5497522 (doi:10.1115/MSEC2016-8792) | 1 | excluded (grey: describes internals of a named commercial product, § 4.3)
2026-11-08 | P0-03-seed | NCBI efetch | PMC11167730 | 1 | included requirements-design-manufacturing-inspection_hedberg_2022
2026-11-08 | P0-03-seed | OpenAlex; WebSearch | doi:10.1016/j.cad.2007.06.006 | 0 free copies | blocked:PW standardizing-specification-verification-exchange_srinivasan_2008 — review linking GPS specification, verification and STEP exchange; cited by 1 corpus source; lead: Srinivasan 2014 'Geometric interoperability via queries' (NIST pub_id=914283)
2026-11-08 | P0-03-seed | tsapps.nist.gov | pub_id=914283 | 1 | included geometric-interoperability-queries_hoffmann_2014
2026-11-08 | P0-03-seed | WebSearch (zh) | GB/T 24734 技术产品文件 数字化产品定义数据通则 标准 状态 | 9 | blocked:PW gbt-24734_sac_2009 — Chinese MBD practice series; lead GB/T 46849-2025 and openstd.samr.gov.cn for language pass
2026-11-08 | P0-03-seed | WebSearch (de) | VDA 4953-2 zeichnungslose Produktdokumentation ZPD 3D-Master | 18 | blocked:PW vda-4953_vda_2014 — automotive drawing-free definition guideline; vendor pages in results ignored (§ 4.3); lead Agovic 2022 TU Wien repositum
2026-11-08 | P0-03-seed | repositum.tuwien.at | Agovic 2022 VoR | 1 | included drawingless-manufacturing-implementation_agovic_2022 (product-specific details not recorded)
2026-11-08 | P0-03-seed | - | pass: seed complete; 37 entries (22 read, 15 blocked records), 2 exclusions, 0 supplanted | - | -
