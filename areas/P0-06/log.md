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
