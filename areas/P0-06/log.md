# P0-06 — provenance log

Format: <YYYY-MM-DD> | <agent-id> | <service> | <query, snowball step or URL> | <hits> | <action and slugs>

2026-11-08 | sa-P0-06-seed | — | pass: seed, agent sa-P0-06-seed | — | pass started
2026-11-08 | sa-P0-06-seed | WebFetch | https://www.bipm.org/en/committees/jc/jcgm/publications | 12 | listing of JCGM publications and terms
2026-11-08 | sa-P0-06-seed | curl | BIPM JCGM 100:2008 PDF | 1 | included gum-jcgm100_jcgm_2008
2026-11-08 | sa-P0-06-seed | curl | BIPM JCGM 100 Amd.1:2026 PDF | 1 | included gum-amendment1-nonlinearity_jcgm_2026
2026-11-08 | sa-P0-06-seed | curl | BIPM JCGM GUM-1:2023 PDF + GUM suite list 2026 | 2 | included gum-part1-introduction_jcgm_2023 (suite list folded in; JCGM 104:2009 replaced)
2026-11-08 | sa-P0-06-seed | curl | BIPM JCGM GUM-5:2026 PDF | 1 | included gum-part5-examples_jcgm_2026
2026-11-08 | sa-P0-06-seed | curl | BIPM JCGM GUM-6:2020 PDF | 1 | included gum-part6-measurement-models_jcgm_2020
2026-11-08 | sa-P0-06-seed | curl | BIPM JCGM 101:2008 PDF | 1 | included gum-supplement1-monte-carlo_jcgm_2008
2026-11-08 | sa-P0-06-seed | curl | BIPM JCGM 102:2011 PDF | 1 | included gum-supplement2-multivariate_jcgm_2011
2026-11-08 | sa-P0-06-seed | curl | BIPM JCGM 106:2012 PDF | 1 | included uncertainty-conformity-assessment_jcgm_2012
2026-11-08 | sa-P0-06-seed | curl | BIPM JCGM 200:2012 PDF | 1 | included vim3-vocabulary-metrology_jcgm_2012
2026-11-08 | sa-P0-06-seed | curl | nvlpubs.nist.gov TN 1297 | 1 | included guidelines-expressing-uncertainty-nist_taylor_1994
2026-11-08 | sa-P0-06-seed | curl | nvlpubs.nist.gov TN 1900 | 1 | included simple-guide-uncertainty-nist_possolo_2015
2026-11-08 | sa-P0-06-seed | WebFetch | iso.org/standard/70137.html | 0 | blocked:403 (ISO site refuses automated fetch; national store pages used instead)
2026-11-08 | sa-P0-06-seed | WebSearch | "ISO 14253-1:2017 decision rules ... scope" | 10 | scope from public pages
2026-11-08 | sa-P0-06-seed | WebFetch | sis.se SS-EN ISO 14253-1:2017 | 1 | included iso-14253-1-decision-rules_iso_2017; blocked:PW — primary GPS decision-rule standard, no free alternative (JCGM 106 is the free probabilistic counterpart)
2026-11-08 | sa-P0-06-seed | WebSearch | site:sis.se ISO 14253-2/-5/-6 | 10 | pages located
2026-11-08 | sa-P0-06-seed | WebFetch | sis.se SS-EN ISO 14253-2:2011 | 1 | included iso-14253-2-gps-uncertainty-puma_iso_2011; blocked:PW — primary GPS uncertainty guide (PUMA)
2026-11-08 | sa-P0-06-seed | WebFetch | sis.se SS-EN ISO 14253-5:2015 | 1 | included iso-14253-5-uncertainty-verification-testing_iso_2015; blocked:PW — test uncertainty for instrument verification
2026-11-08 | sa-P0-06-seed | WebFetch | sis.se SIS-ISO/TR 14253-6:2021 | 1 | included iso-tr-14253-6-generalised-decision-rules_iso_2012; blocked:PW — generalised decision rules
2026-11-08 | sa-P0-06-seed | WebSearch | site:sis.se ISO 15530 CMM uncertainty | 19 | pages located
2026-11-08 | sa-P0-06-seed | WebFetch | committee.iso.org ISO/TS 15530-2 (86108) | 1 | included iso-ts-15530-2-multiple-orientations_iso_2026; blocked:PW
2026-11-08 | sa-P0-06-seed | WebFetch | sis.se SS-EN ISO 15530-3:2011 | 1 | included iso-15530-3-calibrated-workpieces_iso_2011; blocked:PW — primary experimental task-specific method, basis of CT practice
2026-11-08 | sa-P0-06-seed | WebFetch | sis.se SIS-ISO/TS 15530-4:2008 | 1 | included iso-ts-15530-4-simulation_iso_2008; blocked:PW — simulation-based uncertainty validation
2026-11-08 | sa-P0-06-seed | WebFetch | sis.se SIS-CEN ISO/TS 15530-1:2015 | 1 | included iso-ts-15530-1-cmm-uncertainty-overview_iso_2013; blocked:PW
2026-11-08 | sa-P0-06-seed | WebSearch | "ILAC-G8:09/2019 Guidelines on Decision Rules and Statements of Conformity pdf" | 17 | lead to ilac.org
2026-11-08 | sa-P0-06-seed | WebFetch | ilac.org guidance series page | 3 | G8, G17 links
2026-11-08 | sa-P0-06-seed | curl | ilac.org G8:09/2019 | 1 | included decision-rules-statements-conformity_ilac_2019
2026-11-08 | sa-P0-06-seed | curl | ilac.org G17:01/2021 | 1 | included measurement-uncertainty-testing_ilac_2021
2026-11-08 | sa-P0-06-seed | WebFetch | ilac.org policy series page | 2 | P10, P14 links
2026-11-08 | sa-P0-06-seed | curl | ilac.org P10:07/2020 | 1 | included policy-metrological-traceability_ilac_2020
2026-11-08 | sa-P0-06-seed | curl | ilac.org P14:09/2020 | 1 | included policy-uncertainty-calibration_ilac_2020
2026-11-08 | sa-P0-06-seed | WebSearch | "EA-4/02 M:2022 Evaluation of the Uncertainty of Measurement in Calibration pdf" | 10 | copies on accreditation-body sites
2026-11-08 | sa-P0-06-seed | WebFetch | european-accreditation.org/?p=1383 | 0 | 404
2026-11-08 | sa-P0-06-seed | WebFetch+curl | european-accreditation.org/publications/ea-4-02-m/ | 0 | no PDF link found on page
2026-11-08 | sa-P0-06-seed | curl | enac.es EA-4/02 copy | 0 | returned HTML, not PDF; not pursued
2026-11-08 | sa-P0-06-seed | curl | cai.cz EA-4/02 M:2022 Czech translation | 1 | included uncertainty-measurement-calibration_ea_2022 (read-copy cs)
2026-11-08 | sa-P0-06-seed | WebFetch | eurachem.org guides page | 6 | guide list
2026-11-08 | sa-P0-06-seed | WebFetch | eurachem.org compliance guide page | 1 | PDF link + terms
2026-11-08 | sa-P0-06-seed | curl | eurachem.org MUC2021_P1_EN.pdf | 1 | included uncertainty-compliance-assessment_williams_2021
2026-11-08 | sa-P0-06-seed | curl | eurachem.org QUAM2012_P1.pdf | 1 | included quantifying-uncertainty-analytical-measurement_ellison_2012
2026-11-08 | sa-P0-06-seed | WebSearch | "VDA Band 5 Mess- und Prüfprozesse Eignung Planung Management 2021 3. Auflage" | 10 | publisher overview located
2026-11-08 | sa-P0-06-seed | WebFetch | vda-qmc.de White-Paper-Standard-VDA-5-24.pdf (publisher overview of the standard, used as source-of-info) | 1 | included vda5-measurement-test-processes_vda_2021; blocked:PW — primary automotive capability guideline (German), no free alternative
2026-11-08 | sa-P0-06-seed | WebSearch | "AIAG Measurement Systems Analysis MSA-4 reference manual 4th edition ..." | 10 | unofficial copies and vendor pages not used
2026-11-08 | sa-P0-06-seed | WebSearch | aiag.org MSA-4 (allowed_domains aiag.org) | 9 | included msa-reference-manual_aiag_2010; blocked:PW — primary automotive MSA manual, cited by PPAP (P0-01)
2026-11-08 | sa-P0-06-seed | WebSearch | "site:sis.se ISO 22514-7 capability of measurement processes" | 10 | other store pages
2026-11-08 | sa-P0-06-seed | WebFetch | committee.iso.org 89276 | 1 | included iso-22514-7-capability-measurement-processes_iso_2026; blocked:PW
2026-11-08 | sa-P0-06-seed | grep | areas/*/sources.md for ISO/IEC 17025 | 1 | dup: iso-iec-17025_iso_2017 already in P0-05; not duplicated
2026-11-08 | sa-P0-06-seed | WebSearch | "ASME B89.7.3.1 ... B89.7.3.2 B89.7.5 traceability" (asme.org) | 10 | catalogue/committee pages
2026-11-08 | sa-P0-06-seed | WebFetch | asme.org B89.7.3.1 product page | 1 | included asme-b89-7-3-1-decision-rules_asme_2001; blocked:PW — decision-rule guideline, terminology used by ILAC G8; cheap (USD 37)
2026-11-08 | sa-P0-06-seed | — | ASME catalogue info | 2 | included asme-b89-7-3-2-dimensional-uncertainty_asme_2007, asme-b89-7-series-other_asme; blocked:PW — B89.7.5 is the US dimensional-traceability document
2026-11-08 | sa-P0-06-seed | OpenAlex | "conformity assessment measurement uncertainty decision rule risk" | 8 | leads: Pendrill 2014, Allard 2019, Phillips 2014 (tm, closed)
2026-11-08 | sa-P0-06-seed | curl | iopscience Metrologia 51 S206 PDF | 1 | included uncertainty-decision-making-conformity_pendrill_2014
2026-11-08 | sa-P0-06-seed | OpenAlex | "measurement uncertainty review Bayesian metrology" | 8 | leads: Meija 2023, Possolo 2018, Elster 2014 (closed), Possolo & Iyer 2017 (closed)
2026-11-08 | sa-P0-06-seed | curl | iopscience PDF Meija 2023 Metrologia doi:10.1088/1681-7575/acf66b | 0 | blocked:BW — HTML returned instead of PDF after one successful IOP download; "Ode to Bayesian methods in metrology", free-to-read (bronze), review of Bayesian metrology; no other copy checked yet
2026-11-08 | sa-P0-06-seed | curl | iopscience PDF Bich 2014 Metrologia doi:10.1088/0026-1394/51/4/S155 | 0 | blocked:BW — "Revision of the GUM: why and how", free-to-read (bronze), background to GUM revision
2026-11-08 | sa-P0-06-seed | curl+WebFetch | edpsciences CIM 2019 doi:10.1051/metrology/201916001 | 0 | blocked:BW (403) — Allard et al. "Risk calculations for conformity assessment in practice", OA (hybrid); practical risk computation
2026-11-08 | sa-P0-06-seed | OpenAlex | "task-specific measurement uncertainty coordinate measuring machine" | 10 | leads; Wilhelm 2001 CIRP closed
2026-11-08 | sa-P0-06-seed | OpenAlex | "virtual coordinate measuring machine uncertainty Monte Carlo" | 6 | leads: Hu 2011 (Brunel AAM), Jalid 2016 (IJMQE), Sładek 2012 (closed)
2026-11-08 | sa-P0-06-seed | curl | etheses.bham.ac.uk 3439 | 1 | excluded (ip-restricted); downloads deleted
2026-11-08 | sa-P0-06-seed | curl | arXiv 1707.01091 | 1 | excluded (grey, § 4.3 doubt); downloads deleted
2026-11-08 | sa-P0-06-seed | WebFetch | bipm.org mises en pratique page | 5 | metre MeP + CCL nanometrology documents
2026-11-08 | sa-P0-06-seed | WebFetch | bipm.org/en/copyright | 1 | BIPM site materials CC BY 4.0 unless otherwise stated (JCGM documents state their own terms)
2026-11-08 | sa-P0-06-seed | curl | bipm.org SI-App2-metre.pdf | 1 | included mise-en-pratique-metre_bipm_2026
2026-11-08 | sa-P0-06-seed | OpenAlex | "Software Support for Metrology Best Practice Guide uncertainty evaluation" | 5 | NPL BPG 6 found in metadata only (no OA location); not fetched this pass
2026-11-08 | sa-P0-06-seed | OpenAlex | "EMUE compendium examples measurement uncertainty evaluation" | 5 | lead to Zenodo EMUE records
2026-11-08 | sa-P0-06-seed | Zenodo API | q=EMUE (pages 1–3) | ~30 relevant | listing recorded in sources.md section note
2026-11-08 | sa-P0-06-seed | Zenodo | record 5027868 PDF | 1 | included pixel-voxel-uncertainty-emue_caebergs_2021
2026-11-08 | sa-P0-06-seed | Zenodo | record 4793471 PDF | 1 | included traceability-from-conformity-emue_greenwood_2021
2026-11-08 | sa-P0-06-seed | WebSearch | "UKAS M3003 The Expression of Uncertainty and Confidence in Measurement edition pdf" | 16 | official UKAS PDF; third-party copies not used
2026-11-08 | sa-P0-06-seed | curl | ukas.com M3003 Edition 6 | 1 | included expression-uncertainty-confidence-m3003_ukas_2024
2026-11-08 | sa-P0-06-seed | OpenAlex | "Bayesian uncertainty evaluation GUM measurement models guidance" (is_oa) | 6 | leads: Wübbeler 2022, Sommer 2006, Possolo 2014, O'Hagan 2023 (IOP, BW)
2026-11-08 | sa-P0-06-seed | curl+WebFetch | mdpi.com Metrology 2(1) 8 | 0 | blocked:BW (HTML/403) — Wübbeler et al. 2022 "GUM-compliant uncertainty evaluation using virtual experiments", CC-BY; NMI paper on simulation-based uncertainty, directly relevant to virtual CT; included gum-compliant-virtual-experiments_wubbeler_2022 from abstract metadata
2026-11-08 | sa-P0-06-seed | OpenAlex | W2034456101 metadata | 1 | included task-specific-uncertainty-coordinate-measurement_wilhelm_2001; blocked:PW — CIRP keynote, ~200 citations, core review of task-specific CMM uncertainty
2026-11-08 | sa-P0-06-seed | WebSearch | "site:sis.se ISO 21748:2017 OR ISO 5725-2:2019 ..." | 10 | store pages
2026-11-08 | sa-P0-06-seed | WebFetch | sis.se ISO 21748:2017 | 1 | included iso-21748-reproducibility-uncertainty_iso_2017; blocked:PW
2026-11-08 | sa-P0-06-seed | WebFetch | genorma.com ISO 5725-2:2019 | 1 | included iso-5725-accuracy-trueness-precision_iso (series entry); blocked:PW
2026-11-08 | sa-P0-06-seed | — | pass end | — | seed complete: 41 entries, 2 excluded, 17 PW + 4 BW blocked, 0 supplanted; L3 overview written
2026-11-09 | sa-P0-06-snowball | — | pass: snowball, agent sa-P0-06-snowball | — | pass started
2026-11-09 | sa-P0-06-snowball | OpenAlex | forward: cites:W2034456101 (Wilhelm 2001), top 50 by citations | 202 | most hits are CT-specific (P0-07) or CMM-hardware; P0-06-relevant leads picked below
2026-11-09 | sa-P0-06-snowball | curl | sciendo.com doi:10.1515/msr-2015-0017 | 1 | included uncertainty-complex-surfaces-cmm_vrba_2015
2026-11-09 | sa-P0-06-snowball | curl | bura.brunel.ac.uk 2438/29790 (CC-BY published version) | 1 | included bayesian-part-quality-multistage_papananias_2019
2026-11-09 | sa-P0-06-snowball | OpenAlex | doi:10.3390/app9010006 (Cheng 2018, Applied Sciences, CC-BY) | 1 | blocked:BW — mdpi.com known bot wall (§ 5); task-oriented CMM uncertainty based on GPS; lead from seed digest; recorded below from metadata
2026-11-09 | sa-P0-06-snowball | — | doi:10.3390/app9010006 | 1 | included task-oriented-uncertainty-cmm-gps_cheng_2018 (abstract only)
2026-11-09 | sa-P0-06-snowball | Crossref/OpenAlex | backward: references of bayesian-part-quality-multistage_papananias_2019 (Forbes 2006, Forbes 2013) | 2 | leads followed below
2026-11-09 | sa-P0-06-snowball | OpenAlex | search "measurement uncertainty and optimized conformance assessment" | 3 | included optimized-conformance-assessment_forbes_2006; blocked:PW — NPL conformance-optimisation paper, 56 citations, free alternatives JCGM 106 and Pendrill 2014
2026-11-09 | sa-P0-06-snowball | curl | metrology-journal.org IJMQE PDFs (doi:10.1051/ijmqe/2012038 Willink 2013 "An improved procedure for combining Type A and Type B components"; doi:10.1051/ijmqe/2012032 Forbes 2013 "Uncertainty associated with form assessment in coordinate metrology") | 0 | blocked:BW (HTTP 403 JS challenge) — both free to read (IJMQE OA); Forbes 2013 is the NPL treatment of form-assessment uncertainty, directly relevant to CT form characteristics
2026-11-09 | sa-P0-06-snowball | OpenAlex | search "uncertainty associated with form assessment in coordinate metrology" | 6 | lead Senin 2021
2026-11-09 | sa-P0-06-snowball | curl | nottingham-repository.worktribe.com file 5268852 | 0 | blocked:BW (403 challenge) — Senin et al. 2021 statistical point cloud model, OA AAM; included statistical-point-cloud-uncertainty_senin_2021 from metadata
2026-11-09 | sa-P0-06-snowball | OpenAlex | search "virtual coordinate measuring machine uncertainty" (is_oa) | 15 | leads: Hu thesis + TIM paper (Brunel), Sładek 2013 arm (Springer OA), Jalid 2016 IJMQE (BW), others CMM-hardware or MDPI
2026-11-09 | sa-P0-06-snowball | curl | bura.brunel.ac.uk 2438/6340 + landing page terms | 1 | included virtual-cmm-design-testing_hu_2012
2026-11-09 | sa-P0-06-snowball | curl | bura.brunel.ac.uk 2438/7507 (PhD thesis) | 1 | included virtual-cmm-advanced_hu_2010
2026-11-09 | sa-P0-06-snowball | WebSearch | "Eurolab Technical Report 1/2017 Decision rules applied to conformity assessment pdf" (backward ref of ILAC G8 / Eurachem compliance guide) | 10 | eurolab.org listing + EUROLAB-D copy
2026-11-09 | sa-P0-06-snowball | curl | eurolab.org pubs-techreports (4 direct PDF links: Cook Books 1, 3, 8, 15) | 4 | Cook Book 8 read (folded into TR entry); Cook Books 1, 3, 15 off-topic for P0-06 (method validation, sample handling, trueness by RM) — no-new
2026-11-09 | sa-P0-06-snowball | curl | eurolab-d.de TR 1/2017 PDF | 1 | included decision-rules-conformity-eurolab-tr1_eurolab_2017
2026-11-09 | sa-P0-06-snowball | WebSearch | "OIML G 19:2017 role of measurement uncertainty in conformity assessment decisions in legal metrology pdf" (lead from P0-05 follow-up and ILAC G17) | 9 | official OIML URL; third-party copy not used
2026-11-09 | sa-P0-06-snowball | curl | oiml.org g019-e17.pdf | 1 | included measurement-uncertainty-conformity-legal-metrology_oiml_2017
2026-11-09 | sa-P0-06-snowball | WebSearch | "VDI/VDE 2617 Blatt 11 Messunsicherheitsbilanzen" and "VDI/VDE 2617 Blatt 7 Simulation / Blatt 8 Prüfprozesseignung" (scope addition B1) | 20 | vdi.de pages; third-party sample PDFs not used; DKD-R 4-5 lead (PTB OAR)
2026-11-09 | sa-P0-06-snowball | curl | vdi.de VDI/VDE-Handbuch Fertigungsmesstechnik page (list of 2617 parts) | 16 | P0-06-relevant parts: Blatt 7, 8, 11; others (2.x, 4, 6.x, 12.x, 13) are instrument tests → P0-07/P0-09
2026-11-09 | sa-P0-06-snowball | curl | vdi.de detail pages + public contents previews 1468557, 2858037, 1725012 | 3 | included vdi-vde-2617-7-cmm-uncertainty-simulation_vdi_2008, vdi-vde-2617-8-test-process-suitability-cmm_vdi_2018, vdi-vde-2617-11-cmm-uncertainty-budgets_vdi_2011; blocked:PW — German task-specific CMM uncertainty guidelines (Blatt 8 is the CMM basis of VDI/VDE 2630-2.1 for CT; Blatt 7 revision to add E_n evaluation and DCC output); no free alternative
2026-11-09 | sa-P0-06-snowball | curl | oar.ptb.de DKD-R 4-5 (lead from VDI search) | 1 | included cmm-application-guideline-dkd-r-4-5_dkd_2023
2026-11-09 | sa-P0-06-snowball | WebSearch | "DKD-L 13-1 Leitfaden Messunsicherheit PTB oar.ptb.de" (backward ref of DKD-R 4-5) | 9 | PTB OAR record + DKD TC 13 page
2026-11-09 | sa-P0-06-snowball | curl | ptb.de DKD Fachausschuss 13 Messunsicherheit page | 8 links | 4 documents (en/de/es editions)
2026-11-09 | sa-P0-06-snowball | curl | oar.ptb.de DKD-L 13-1, DKD-L 13-2, DKD-L 13-3, DKD-E 13-1 | 4 | included praxisgerechte-messunsicherheit-dkd-l-13-1_dkd_2012, validation-uncertainty-budgets-dkd-l-13-2_dkd_2020, rounding-results-uncertainties-dkd-l-13-3_dkd_2021, uncertainty-quantisation-dkd-e-13-1_dkd_2020
2026-11-09 | sa-P0-06-snowball | WebSearch | "DIN 1319-1 ... 1319-4 Grundlagen der Meßtechnik ... dinmedia" (scope addition B1; cited by VDI/VDE 2617-11) | 9 | DIN Media pages
2026-11-09 | sa-P0-06-snowball | WebFetch | dinmedia.de DIN 1319-4 and 1319-3 pages; de.wikipedia DIN 1319 | 3 | included din-1319-series_din (series entry); blocked:PW — German basic metrology terms and evaluation rules, cited by VDI/VDE 2617-11; GUM covers the method freely
2026-11-09 | sa-P0-06-snowball | Slovak portal API | name=23165, 14253-3, 14253-4, 17865, 14978, 3534-1, 98-3 | 5 relevant | catalogue data; preview found for ISO 14978 (128831); 14253-3/-4 previews 404; 23165 and 17865 not listed
2026-11-09 | sa-P0-06-snowball | WebSearch | "ISO/TS 23165:2006 ... CMM test uncertainty scope" | 10 | iTeh publisher preview used; vendor-hosted book excluded from use (§ 4.3) and unofficial copies not used
2026-11-09 | sa-P0-06-snowball | curl | iTeh preview ISO/TS 23165:2006 | 1 | included iso-ts-23165-cmm-test-uncertainty_iso_2006; blocked:PW — test-uncertainty basis cited by CT acceptance-test standards (P0-07)
2026-11-09 | sa-P0-06-snowball | WebSearch+curl | iTeh preview ISO 14253-3:2011 | 1 | included iso-14253-3-agreement-uncertainty-statements_iso_2011; blocked:PW
2026-11-09 | sa-P0-06-snowball | WebSearch | "ISO/TS 14253-4 functional limits and specification limits in decision rules" | 9 | included iso-ts-14253-4-functional-specification-limits_iso_2010 (from EVS/iTeh catalogue text); blocked:PW
2026-11-09 | sa-P0-06-snowball | curl | normy.normoff.gov.sk/norma/128831/nahlad/ | 1 | included iso-14978-gps-measuring-equipment_iso_2018; blocked:PW
2026-11-09 | sa-P0-06-snowball | OpenAlex | search "evaluation of key comparison data" (P0-07 lead: Cox 2002; B2 scope addition KCRV/E_n/χ²) | 10 | Cox 2002 closed; Cox 2007, Cox 2012 KCR curves, Decker 2006 CCL recommendations OA at IOP; Acta IMEKO paper CC-BY
2026-11-09 | sa-P0-06-snowball | curl | iopscience Cox 2007 Metrologia 44(3) 187 PDF | 0 | blocked:BW (HTML) — "determining the largest consistent subset", free to read, 151 citations; method used in length/CT comparisons
2026-11-09 | sa-P0-06-snowball | curl | acta.imeko.org Chunovkina 2013 | 1 | included inconsistent-key-comparison-data_chunovkina_2013
2026-11-09 | sa-P0-06-snowball | OpenAlex | doi:10.1088/0026-1394/39/6/10 | 1 | included key-comparison-data-evaluation_cox_2002 (metadata only); blocked:PW — primary KCRV/χ² procedure paper, 436 citations; cited by P0-07 sources
2026-11-09 | sa-P0-06-snowball | WebSearch | "CIPM MRA-G-11 Measurement comparisons in the CIPM MRA guidelines pdf bipm.org" (successor of MRA-D-05 cited by P0-07) | 9 | BIPM PDF, EURAMET Guide 4, Possolo explanations, CCQM quick guide
2026-11-09 | sa-P0-06-snowball | curl | bipm.org CIPM-MRA-G-11.pdf v1.2 | 1 | included measurement-comparisons-cipm-mra-g-11_bipm_2025
2026-11-09 | sa-P0-06-snowball | curl | euramet.org EURAMET Guide No. 4 v2.0 | 1 | read; folded into the G-11 entry (repeats G-11); no separate entry
2026-11-09 | sa-P0-06-snowball | curl | bipm.org G-11 v1.2 explanations (Possolo) | 1 | included cipm-mra-g-11-explanations_possolo_2021
2026-11-09 | sa-P0-06-snowball | OpenAlex | search "concepts and tools for the evaluation of measurement uncertainty", "NIST uncertainty machine", "consensus building ...", "dark uncertainty" | 16 | Possolo & Iyer 2017 RSI (closed; PubMed only), Lafarge & Possolo 2015 (closed), Koepke 2017 (IOP), Thompson & Ellison 2011 (Birkbeck eprint)
2026-11-09 | sa-P0-06-snowball | NCBI eutils | elink pubmed 28147677 → pmc (citing items only); esearch pmc "Possolo[author] uncertainty", "Koepke[author] consensus building key comparisons" | 2 relevant | JRes NIST 126.007 and 126.004
2026-11-09 | sa-P0-06-snowball | curl | nvlpubs.nist.gov jres.126.007, jres.126.004 | 2 | included decision-tree-key-comparisons_possolo_2021, coverage-intervals_stoudt_2021
2026-11-09 | sa-P0-06-snowball | OpenAlex+curl | doi:10.1007/s00769-011-0803-0 (Thompson & Ellison 2011 "Dark uncertainty", Accred. Qual. Assur.) + eprints.bbk.ac.uk 9205 | 0 | blocked:PW — repository record has no downloadable file; origin of the dark-uncertainty concept used by CIPM MRA-G-11 v1.2 explanations and the NIST decision tree; 164 citations
2026-11-09 | sa-P0-06-snowball | OpenAlex | search "how many shades of grey are in conformity assessment due to measurement uncertainty" (Pendrill 2014 follow-up), "risk assessment conformity measurement uncertainty Pendrill 2007", "total risk of false decisions conformity assessment multicomponent" | 15 | Kuselman/Pennecchi series at INRiM IRIS; Pendrill 2007 NCSLI Measure not found as OA
2026-11-09 | sa-P0-06-snowball | curl | iris.inrim.it 11696/66170 (IUPAC/CITAC guide, CC BY-NC-ND) | 1 | included false-decision-risks-multicomponent-iupac-citac_kuselman_2020
2026-11-09 | sa-P0-06-snowball | curl | iris.inrim.it 11696/61207 (Kuselman et al. 2019 J. Phys. Conf. Ser. 1420 012001, CC BY) | 1 | supplanted-by false-decision-risks-multicomponent-iupac-citac_kuselman_2020 (4-page summary of the same risk classification; not entered)
2026-11-09 | sa-P0-06-snowball | — | session resumed after API-limit interruption (same agent, same pass); progress note and log tail re-read | — | continuing
2026-11-09 | sa-P0-06-snowball | OpenAlex | filter type:dissertation, searches "Bayesian measurement uncertainty", "task-specific measurement uncertainty coordinate", "Messunsicherheit Koordinatenmesstechnik" | 30 | leads: Dietlmaier 2012 (FAU, benefit of a measurement result), FAU docId 2182 (CT simulation uncertainty; already in P0-09 log, left to P0-07/P0-09), UMD 2003 CMS-software uncertainty thesis; Huddersfield thesis not pursued (repository TDM reservation, § 4.4); excluded Birmingham thesis not touched
2026-11-09 | sa-P0-06-snowball | curl | opus4.kobv.de/opus4-fau/files/2097/AdrianDietlmaierDissertation.pdf | 0 | blocked:BW — FAU repository now serves a script-only page instead of the PDF; Dietlmaier, A. (2012) "Der quantifizierte Nutzen eines Messergebnisses – Grundlage der Wirtschaftlichkeitsbewertung von Messeinrichtungen", PhD thesis FAU Erlangen-Nürnberg; free to read; only source found that monetises the benefit of a measurement result (expected avoided loss of wrong inspection decisions); manual download
2026-11-09 | sa-P0-06-snowball | grep | areas/*/sources.md for ISO 10012 (lead from P0-01) | 1 | dup: iso-10012_iso_2026 already in P0-05 (2nd edition 2026-02 replaces 2003); cross-referenced in digest, not duplicated
2026-11-09 | sa-P0-06-snowball | WebSearch | "ISO 22514-1 ISO 22514-2 ISO 22514-4 process capability performance ... scope" (lead from P0-05: capability reporting, not in Slovak portal) | 10 | EVS + iTeh publisher previews; unofficial copies not used
2026-11-09 | sa-P0-06-snowball | curl | iTeh previews ISO 22514-1:2014, ISO 22514-2:2017 | 2 | included iso-22514-capability-series-other-parts_iso (series entry); blocked:PW — capability indices used in PPAP/FAI capability evidence; no free alternative found
2026-11-09 | sa-P0-06-snowball | WebFetch | bipm.org JCGM publications page (VIM4 and unpublished GUM parts) | 13 | only published documents listed (all already in this area); no GUM-2/-3/-4, JCGM 103/105
2026-11-09 | sa-P0-06-snowball | WebFetch | bipm.org JCGM-WG2 (VIM) page | 10 | VIM4 2CD (2023-07-31) and comment files; next WG2 meeting Dec 2026
2026-11-09 | sa-P0-06-snowball | curl | bipm.org VIM4_2CD_clean | 1 | included vim4-2cd-vocabulary-metrology_jcgm_2023
2026-11-09 | sa-P0-06-snowball | OpenAlex | forward: cites of Wübbeler 2022 (32), Pendrill 2014 (149), NIST decision tree 2021 (32); top 25 each | 75 | relevant new: ~8 (virtual-experiment cluster, IUPAC brief guide, confusion-matrix conformity metrics, ML-measurement traceability review, KC with DCC); many MDPI/IOP/Elsevier (BW) or off-topic (social/health measurement, chemistry KCs)
2026-11-09 | sa-P0-06-snowball | curl | degruyter.com pac-2022-1203 PDF | 0 | HTTP 202 HTML; used NRC Canada repository copy instead
2026-11-09 | sa-P0-06-snowball | curl | nrc-publications.canada.ca IUPAC brief guide | 1 | included brief-guide-measurement-uncertainty-iupac_possolo_2024
2026-11-09 | sa-P0-06-snowball | curl | arXiv 2404.10530 | 1 | included jcgm101-compliant-virtual-experiments_hughes_2025
2026-11-09 | sa-P0-06-snowball | OpenAlex | doi:10.1088/1361-6501/aeb042 (Bartl et al. 2026, automated KC evaluation on gauge blocks with DCC, CC-BY), 10.1088/1681-7575/acd6fd (Kok et al. 2023 virtual experiments, CC-BY), 10.3390/app13148187 (confusion-matrix metrics for conformity decisions, CC-BY), 10.3390/metrology4030021 (shared framework for virtual experiments and digital twins, CC-BY) | 0 | blocked:BW (IOP / MDPI known bot walls, not attempted) — free to read; Bartl 2026 overlaps P0-12 (DCC); recorded here as leads for manual download
2026-11-09 | sa-P0-06-snowball | OpenAlex | doi:10.1016/j.measurement.2026.123752 (2026 review: uncertainty and traceability of ML-based measurement systems) | 0 | blocked:PW — directly relevant to learned CT pipeline stages; no OA copy
2026-11-09 | sa-P0-06-snowball | — | pass end | — | snowball complete: 33 new entries (74 total), 0 excluded, 13 PW + 10 BW blocked items, 1 supplanted; L3 overview and saturation evidence written
