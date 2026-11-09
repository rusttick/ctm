# P0-11 — provenance log

Format: <YYYY-MM-DD> | <agent-id> | <service> | <query, snowball step or URL> | <hits> | <action and slugs>

2026-11-08 | sa-P0-11-seed | — | pass: seed, agent sa-P0-11-seed | — | pass started
2026-11-08 | sa-P0-11-seed | OpenAlex | "reproducible builds integrity software supply chains" | 6 | included reproducible-builds-supply-chains_lamb_2022 (arXiv copy)
2026-11-08 | sa-P0-11-seed | OpenAlex | "reproducibility of build environments through space and time" | 6 | included build-environments-space-time_malka_2024 (arXiv copy)
2026-11-08 | sa-P0-11-seed | OpenAlex | "functional package management reproducible builds at scale" | 6 | included functional-package-reproducible-scale_malka_2025 (arXiv copy)
2026-11-08 | sa-P0-11-seed | OpenAlex+figshare API | "importance challenges reproducible builds software supply chain security" | 6 | included reproducible-builds-flossing-teeth_fourne_2023 (figshare institutional copy)
2026-11-08 | sa-P0-11-seed | OpenAlex | "reproducibility vs replicability brief history confused terminology" | 6 | included reproducibility-replicability-terminology_plesser_2018
2026-11-08 | sa-P0-11-seed | snowball | backward from build-environments-space-time_malka_2024 ref. Dolstra; https://edolstra.github.io/pubs/phd-thesis.pdf | 1 | included functional-software-deployment-model_dolstra_2006 (author copy)
2026-11-08 | sa-P0-11-seed | snowball | backward from reproducibility-replicability-terminology_plesser_2018 (Glatard 2015) | 1 | included reproducibility-analyses-across-os_glatard_2015 (medical application; computational mechanism transfers)
2026-11-08 | sa-P0-11-seed | OpenAlex | "numerical reproducibility parallel reduction multi many-core" | 6 | included numerical-reproducibility-parallel-reduction_collange_2015 (HAL copy)
2026-11-08 | sa-P0-11-seed | OpenAlex | "fast reproducible floating-point summation" | 6 | blocked:PW Demmel & Nguyen 2013 ARITH doi:10.1109/ARITH.2013.9 — foundational reproducible-summation paper (95 citations); free alternative: Berkeley EECS tech reports on ReproBLAS (to check)
2026-11-08 | sa-P0-11-seed | curl | https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-121.pdf (free alternative to Demmel & Nguyen 2013) | 1 | included reproducible-summation-blas_ahrens_2016
2026-11-08 | sa-P0-11-seed | OpenAlex+HAL API | "pitfalls of verifying floating-point computations Monniaux" | 6 | included floating-point-verification-pitfalls_monniaux_2008 (HAL copy)
2026-11-08 | sa-P0-11-seed | curl | https://public.ccsds.org/Pubs/650x0m2.pdf | 1 | dup-superseded: Issue 2 (2012) marked historical; download deleted, Issue 3 used instead
2026-11-08 | sa-P0-11-seed | curl | https://ccsds.org/Pubs/650x0m3.pdf | 1 | included oais-reference-model_ccsds_2024
2026-11-08 | sa-P0-11-seed | Slovak portal API | name=14721 | 3 | no-new (only an unrelated EN 14721 concrete standard; ISO 14721 not adopted as STN)
2026-11-08 | sa-P0-11-seed | WebSearch+WebFetch | "ISO 14721 OAIS new edition 2025"; sis.se ISO 14721:2025 | 8 | included iso-14721-oais_iso_2025; blocked:PW — primary archival reference standard, but a free equivalent (CCSDS 650.0-M-3) exists → low purchase priority
2026-11-08 | sa-P0-11-seed | curl | https://ccsds.org/Pubs/652x0m2.pdf | 1 | included trustworthy-digital-repositories-audit_ccsds_2024
2026-11-08 | sa-P0-11-seed | WebSearch | "ISO 16363:2025 audit and certification of trustworthy digital repositories" | 9 | included iso-16363-trustworthy-repositories_iso_2025; blocked:PW — free equivalent CCSDS 652.0-M-2 exists → low purchase priority
2026-11-08 | sa-P0-11-seed | curl+pandoc | W3C TR PROV-Overview, PROV-DM, PROV-O, PROV-CONSTRAINTS (2013-04-30 versions) | 4 | included prov-overview_w3c_2013, prov-data-model_w3c_2013, prov-ontology_w3c_2013, prov-constraints_w3c_2013
2026-11-08 | sa-P0-11-seed | OpenAlex | "open provenance model core specification" | 6 | excluded KCL repository copy of Moreau et al. 2011 OPM v1.1 (use-restriction); download deleted; publisher version PW → blocked:PW doi:10.1016/j.future.2010.07.005 — predecessor model of W3C PROV, 742 citations; CC-BY formal account used instead
2026-11-08 | sa-P0-11-seed | curl | https://kclpure.kcl.ac.uk/portal/files/84916417/fopm.pdf (Kwasnikowska, Moreau, Van den Bussche 2015 "A Formal Account of the Open Provenance Model", ACM TWeb, doi:10.1145/2734116, CC-BY) | 0 | blocked:BW — challenge page; formal semantics of OPM, open-licensed; add to MANUAL_DOWNLOADS
2026-11-08 | sa-P0-11-seed | OpenAlex | (any query) | 0 | blocked:429-like — anonymous shared daily budget exhausted (notice asks for an API key = identity → not used); switched to Crossref, HAL, arXiv, WebSearch
2026-11-08 | sa-P0-11-seed | Crossref+WebSearch | "survey on provenance what for what form what from Herschel" | 10 | excluded AAM copy (Springer Nature AM terms: academic-research-only, no commercial use); download deleted; blocked:PW publisher version doi:10.1007/s00778-017-0486-1 — main recent provenance survey (273 citations), no unrestricted free copy found
2026-11-08 | sa-P0-11-seed | Crossref | "Packaging research artefacts with RO-Crate" | 6 | included ro-crate-research-artefacts_soilandreyes_2022 (arXiv copy)
2026-11-08 | sa-P0-11-seed | Crossref | "Recording provenance of workflow runs with RO-Crate" | 6 | included workflow-run-provenance-ro-crate_leo_2024
2026-11-08 | sa-P0-11-seed | HAL API | title "Software Heritage" AND author Di Cosmo | 7 | included software-heritage-why-how_dicosmo_2017
2026-11-08 | sa-P0-11-seed | HAL API | title "identifiers digital objects software source code" | 1 | included identifiers-software-source-preservation_dicosmo_2018
2026-11-08 | sa-P0-11-seed | WebSearch+curl | "ISO/IEC 18670 SWHID"; https://www.swhid.org/specification/v1.2/ | 10 | included swhid-specification-v12_swhid_2025; ISO/IEC 18670:2025 recorded under related (PW, free PAS text exists → low purchase priority)
2026-11-08 | sa-P0-11-seed | Crossref | "FAIR Guiding Principles for scientific data management and stewardship" | 6 | included fair-guiding-principles_wilkinson_2016 (DOI known; publisher PDF)
2026-11-08 | sa-P0-11-seed | Crossref | "Introducing the FAIR Principles for research software" | 6 | included fair-principles-research-software_barker_2022
2026-11-08 | sa-P0-11-seed | curl | https://www.loc.gov/standards/premis/v3/premis-3-0-final.pdf | 1 | included premis-data-dictionary-v3_premis_2015
2026-11-08 | sa-P0-11-seed | curl | https://www.rfc-editor.org/rfc/rfc8493.txt | 1 | included bagit-packaging-format_kunze_2018
2026-11-08 | sa-P0-11-seed | WebSearch+OSF API | "NDSA Levels of Digital Preservation version 2.0"; osf.io nodes qgz98, 2mkwx, nt8u9 | 9 | included levels-digital-preservation-matrix_ndsa_2019 (matrix + implementation guide)
2026-11-08 | sa-P0-11-seed | curl | https://health.ec.europa.eu/system/files/2016-11/annex11_01-2011_en_0.pdf | 1 | included gmp-annex11-computerised-systems_ec_2011
2026-11-08 | sa-P0-11-seed | WebSearch | "EudraLex Annex 11 computerised systems revision draft consultation 2025 Chapter 4" | 9 | status of 2025 drafts recorded under related (consultation page only; commentary sites not used as sources)
2026-11-08 | sa-P0-11-seed | curl | https://assets.publishing.service.gov.uk/media/5aa2b9ede5274a3e391e37f3/MHRA_GxP_data_integrity_guide_March_edited_Final.pdf | 1 | included gxp-data-integrity-guidance_mhra_2018
2026-11-08 | sa-P0-11-seed | curl | https://picscheme.org/docview/4234 | 1 | included data-management-integrity-pi041_pics_2021
2026-11-08 | sa-P0-11-seed | Slovak portal API | name="EN 9300" (2 pages) | 24 | included lotar-en9300-series_asd_2026 (series entry); previews of parts 003 and 005 read; blocked:PW — primary aerospace long-term archiving standard for CAD/PMI, references OAIS; no free alternative; parts 003, 005, 100, 121 most relevant
2026-11-08 | sa-P0-11-seed | Slovak portal API | name="15489", "19005", "14641" | 3 | no-new (ISO 15489, ISO 19005, ISO 14641 not adopted as STN; only unrelated EN 15489)
2026-11-08 | sa-P0-11-seed | WebFetch | https://standards.ieee.org/ieee/754/6210/ | 1 | included ieee-754-floating-point_ieee_2019; blocked:PW — primary arithmetic standard behind numerical reproducibility; cited by collange 2015, ahrens 2016, monniaux 2008; no free alternative (ISO/IEC 60559 also PW)
2026-11-08 | sa-P0-11-seed | WebSearch+WebFetch | "sis.se ISO 15489-1:2016 records management concepts and principles"; SIS preview 920396 | 9 | included iso-15489-1-records-management_iso_2016; blocked:PW — general records-management standard (authenticity, reliability, integrity, useability); free preview gives scope and principles
2026-11-08 | sa-P0-11-seed | curl | https://www.oiml.org/en/files/pdf_d/d031-e23.pdf | 1 | included software-controlled-instruments-d31_oiml_2023
2026-11-08 | sa-P0-11-seed | Crossref+curl | "Software citation principles Smith Katz Niemeyer"; https://peerj.com/articles/cs-86.pdf (doi:10.7717/peerj-cs.86, CC-BY) | 6 | blocked:BW — challenge page; FORCE11 software citation principles, open-licensed, 221 citations; add to MANUAL_DOWNLOADS
2026-11-08 | sa-P0-11-seed | curl+pandoc | https://www.loc.gov/preservation/digital/formats/sustain/sustain.shtml | 1 | included format-sustainability-factors_loc_2026 (one factor omitted per § 4.2)
2026-11-08 | sa-P0-11-seed | Crossref | "new ensemble-based consistency test Community Earth System Model Baker" | 6 | included ensemble-consistency-test-cesm_baker_2015
2026-11-08 | sa-P0-11-seed | Crossref+WebSearch | "FAIR data metrology ..."; "Providing FAIR and metrologically traceable data sets" | 15 | included fair-traceable-data-sets-case-study_dorst_2023 (Acta IMEKO version)
2026-11-08 | sa-P0-11-seed | curl+pandoc | https://www.bipm.org/en/cgpm-2026/resolution-3 (doi:10.59161/cgpm2026res3e) | 1 | included cgpm-2026-resolution3-digital-transformation_bipm_2026 (primarily P0-12)
2026-11-08 | sa-P0-11-seed | WebSearch+WebFetch | "sis.se ISO 19005-4:2020 PDF/A-4"; SIS product page | 10 | included iso-19005-pdfa_iso_2020 (series entry); blocked:PW — archival PDF format standard; touches P0-05 (report outputs) and P0-12
2026-11-08 | sa-P0-11-seed | Zenodo API | title:(CoreTrustSeal Requirements 2026) | 10 | included coretrustseal-requirements-2026-2028_coretrustseal_2025 (2023–2025 edition noted as predecessor)
2026-11-08 | sa-P0-11-seed | — | ISO/IEC 18670:2025 SWHID (iso.org/standard/89985.html) | 1 | blocked:PW — ISO adoption of the SWHID specification; free PAS text (swhid-specification-v12_swhid_2025) exists → low purchase priority
2026-11-08 | sa-P0-11-seed | — | end-of-pass check: grep of area files for restricted terms (none), library partial downloads (none) | — | seed pass complete: 41 included, 2 excluded, 10 blocked:PW, 2 blocked:BW, 0 supplanted
