# P0-11 — Reproducibility and long-term archival concepts — digest

pass-state: seed complete 2026-11-08
progress: seed pass finished with 41 entries (31 read in full or from free previews, 10 PW standards recorded from public pages), 2 exclusions, 10 PW and 2 BW blocked items.
  Next pass: snowball (backward/forward from Lamb 2022, Malka 2024/2025, Glatard 2015, Collange 2015, OAIS M-3, PROV-DM, RO-Crate, Software Heritage papers).

## L3 area overview

Scope: concepts needed so that an inspection can be re-run or re-checked years later, and its records stay usable and trustworthy:
reproducible builds and computational reproducibility, numerical (floating-point) reproducibility across platforms, provenance models,
archival reference models and trustworthy repositories, software source archival and intrinsic identifiers, FAIR principles,
preservation metadata and packaging, and the integrity/retention rules for quality records.
Tools (Nix, Guix, containers, SBOM, archive software) belong to P2-12; certificate signing and machine-readable certificates belong to P0-12.

Topics and coverage after the seed pass:
- Reproducible builds: definition and causes of unreproducibility (Lamb & Zacchiroli 2022); build-environment reproducibility "in space and time" and
  large-scale bitwise rebuild studies (Malka et al. 2024, 2025); adoption obstacles (Fourné et al. 2023); conceptual base of functional deployment (Dolstra 2006 thesis).
- Terminology: repeatability / replicability / reproducibility, Claerbout vs ACM vs VIM usage, Goodman lexicon (Plesser 2018).
- Numerical reproducibility: OS math-library drift in volumetric image pipelines (Glatard 2015); non-associativity and correctly rounded/reproducible summation
  (Collange 2015; Ahrens, Nguyen, Demmel 2016); below-source floating-point semantics (Monniaux 2008); statistical consistency testing when bit-for-bit identity is lost
  (Baker et al. 2015); IEEE 754-2019 (PW, public page only).
- Archival reference models and repository trust: OAIS Issue 3 (CCSDS 650.0-M-3 = ISO 14721:2025), CCSDS 652.0-M-2 (= ISO 16363:2025), CoreTrustSeal 2026–2028.
- Provenance: W3C PROV family (Overview, DM, O, CONSTRAINTS); workflow-run provenance packaging (RO-Crate; Workflow Run RO-Crate profiles mapped to PROV).
  The Open Provenance Model is recorded only as blocked (no unrestricted copy).
- Software source archival and identifiers: Software Heritage principles (2017), intrinsic vs extrinsic identifiers (2018), SWHID v1.2 (= ISO/IEC 18670:2025).
- FAIR: FAIR data principles (2016), FAIR4RS (2022), a PTB/university case of FAIR and metrologically traceable measurement data (Dorst et al. 2023), CGPM 2026 Resolution 3.
- Preservation metadata, packaging and fixity: PREMIS 3.0, BagIt (RFC 8493), NDSA Levels v2.0, LoC format sustainability factors, ISO 19005 PDF/A (PW).
- Quality-record integrity and retention: EU GMP Annex 11, MHRA GxP data integrity guidance, PIC/S PI 041-1 (all regulatory, pharma-origin but general);
  ISO 15489-1 records management (PW); EN 9300 LOTAR series for long-term archiving of CAD/PMI/PDM (PW; references OAIS);
  OIML D 31 on identifying measurement software and protecting stored measurement data.
  Cross-references, not duplicated: ISO 9001 7.5 (P0-01), ISO/IEC 17025 (P0-05), 21 CFR Part 11 (P0-05), retention periods in FAI/PPAP sources (P0-01), PDF/A-3 DCC (P0-05).

Gaps (for snowball, language-sweep and gap-fill passes):
- Open Provenance Model and Herschel et al. 2017 provenance survey: no unrestricted copy found (see blocked list); older surveys (Simmhan 2005, Freire 2008, Buneman 2001 why/where provenance) not searched.
- Provenance extensions: ProvONE, OPMW, CWLProv, PROV-XML, PROV-PRIMER; PREMIS↔PROV mappings; provenance for image-processing pipelines specifically.
- Numerical-instability assessment (Monte Carlo arithmetic, stochastic rounding studies, cross-compiler studies); Demmel & Nguyen 2013/2015 (PW); IEEE 754-2019 clause on reproducible results (PW);
  GPU non-determinism (atomics, library algorithm choice) as a concept; reproducibility of learned/ML components (training non-determinism) — not searched.
- Reproducible-builds extras: bootstrappable builds, accountable builds, Bajaj et al. taxonomy of unreproducibility causes, SOURCE_DATE_EPOCH spec, "Whole Tale" (FGCS 2018), ACM artifact badging policy,
  Goodman et al. 2016 lexicon, National Academies 2019 "Reproducibility and Replicability in Science".
- Software preservation beyond source: emulation/virtualisation as preservation strategy (OAIS mentions; MHRA mentions virtual environments) — no dedicated source yet.
- Records and archiving standards not recorded: ISO 14641 (electronic archiving), ISO 16175, ISO 23081, ISO 30300, ISO 16919, NARA guidance, VDA 4958 (automotive), WELMEC 7.2,
  OECD GLP No. 17 (computerised systems), WHO data integrity guidance, ISO/IEC 60559.
- Archival formats for volumetric and point data (LoC format descriptions for HDF5, TIFF, DICOM-like or NetCDF; STEP/QIF archival profiles beyond LOTAR) — not checked.
- Software citation principles (Smith et al. 2016) blocked by bot wall.
- Language sweep pending (German: Langzeitarchivierung, nestor; French: archivage pérenne, CINES; Japanese, Chinese GB/T archival standards; Russian GOST R on electronic archives).

Open questions (documented, not resolved):
- Where bit-for-bit identity is required versus where a statistical-consistency criterion (Baker 2015) or "accountable differences" (Malka 2025) is the stated alternative.
- How OAIS "Preservation Objectives" (re-processing a dataset and comparing with results recorded at ingest) relate to re-running an inspection with an archived software environment.
- How regulatory "dynamic record" expectations (MHRA, PIC/S: keep re-processable raw data and metadata, not only printouts) map onto CT volumes and analysis parameters.
- How intrinsic identifiers (SWHID, content hashes, Nix-style store paths) and extrinsic identifiers (DOI) are combined in one record (P0-12 overlap).
- How PROV, PREMIS events and RO-Crate run profiles overlap or map to one another for a single inspection run.

Saturation: not saturated (seed pass). Nearly every query returned new relevant items; well over 10 % new.

Terminology (original-language terms where seen):
- reproducible build (R-B); bit-for-bit / bitwise identical; rebuildability; build environment; reproducibility in space / in time; uncontrolled build input; build non-determinism;
  SOURCE_DATE_EPOCH; bootstrappable build; accountable build; functional deployment model; closure; content-addressable store; derivation; substitute.
- repeatability / replicability / reproducibility (Claerbout vs ACM vs VIM); methods / results / inferential reproducibility.
- non-associativity; correctly rounded sum; superaccumulator (Kulisch accumulator); pre-rounding / indexed type; double rounding; FMA contraction; BFB; ensemble consistency test.
- OAIS; Designated Community; Knowledge Base; Independently Understandable; Preservation Objectives; Representation Information; PDI (provenance, context, reference, fixity, access rights);
  SIP / AIP / DIP; Refreshment / Replication / Repackaging / Transformation; TDR; CoreTrustSeal.
- provenance; entity / activity / agent; wasGeneratedBy / used / wasDerivedFrom / wasAssociatedWith / plan; bundle; retrospective vs prospective provenance; Process/Workflow/Provenance Run Crate.
- intrinsic vs extrinsic identifier (IDO vs DIO); SWHID (swh:1:cnt|dir|rev|rel|snp); Merkle DAG.
- FAIR; FAIR4RS; machine-actionability; FAIR digital object; D-SI.
- PREMIS (Object, Event, Agent, Rights; environment as object); BagIt (complete / valid bag, payload manifest, Payload-Oxum); fixity; NDSA levels; format sustainability factors.
- ALCOA / ALCOA+; true copy; static vs dynamic record; audit trail; archive vs backup; data governance; software identification (OIML D 31); traced vs verified update.
- French: Exigences générales pour les instruments de mesure contrôlés par logiciel (OIML D 31); archivage long terme et récupération (EN 9300 FR title).
- German: Langzeitarchivierung und -bereitstellung digitaler technischer Produktdokumentationen (EN 9300 DE title).
- Dutch: Het puur functionele softwaredeploymentmodel (Dolstra thesis).

Access notes for other agents:
- OpenAlex anonymous access ran out of its shared daily budget mid-pass (the notice asks for an API key → not used); Crossref, HAL, Zenodo and OSF APIs worked.
- Springer Nature accepted-manuscript copies carry AM terms (academic research only, no commercial use) → excluded under § 4.4; King's College London repository copies
  carry "private study or research" / no-profit-use terms → excluded. kclpure.kcl.ac.uk and peerj.com served challenge pages (BW).
- CCSDS (ccsds.org/Pubs/), OIML, PIC/S, gov.uk, loc.gov, W3C TR, rfc-editor.org, swhid.org and Copernicus served files to curl without problems.

## L2 topic digests

### Reproducible builds and build environments
- Definition and causes: reproducible-builds-supply-chains_lamb_2022 (inputs vs non-determinism; remedies); reproducible-builds-flossing-teeth_fourne_2023 (definition with environment + instructions; adoption).
- Environment vs output reproducibility: build-environments-space-time_malka_2024 (space/time; rebuildability); functional-package-reproducible-scale_malka_2025 (bitwise rates over 2017–2023; causes).
- Conceptual base: functional-software-deployment-model_dolstra_2006 (input-hash vs content-addressed store; closures; output equivalence class).
- Relaxed criteria: accountable builds (cited in malka_2025); statistical consistency (ensemble-consistency-test-cesm_baker_2015).

### Terminology of reproducibility
- reproducibility-replicability-terminology_plesser_2018; VIM conditions recorded in P0-06 (vim3-vocabulary-metrology_jcgm_2012) and ISO 5725 / ISO 21748 (P0-06).

### Numerical reproducibility across platforms
- Cause in pipelines (OS math library, static vs dynamic linking, accumulation along a pipeline): reproducibility-analyses-across-os_glatard_2015.
- Cause in arithmetic (non-associativity, reduction order): numerical-reproducibility-parallel-reduction_collange_2015; reproducible-summation-blas_ahrens_2016.
- Cause below source (extended precision, FMA, compiler flags, I/O conversion): floating-point-verification-pitfalls_monniaux_2008.
- Standard: ieee-754-floating-point_ieee_2019 (PW).
- When identity is lost: ensemble-consistency-test-cesm_baker_2015.

### Archival reference models and trustworthy repositories
- Model: oais-reference-model_ccsds_2024 (free) = iso-14721-oais_iso_2025 (PW).
- Audit/certification: trustworthy-digital-repositories-audit_ccsds_2024 (free) = iso-16363-trustworthy-repositories_iso_2025 (PW); coretrustseal-requirements-2026-2028_coretrustseal_2025.
- Domain application (engineering product data): lotar-en9300-series_asd_2026 (normatively references OAIS; reference processes ingest / archival storage / retrieval / removal).

### Provenance models
- W3C PROV: prov-overview_w3c_2013; prov-data-model_w3c_2013; prov-ontology_w3c_2013; prov-constraints_w3c_2013.
- Execution provenance packaging: ro-crate-research-artefacts_soilandreyes_2022; workflow-run-provenance-ro-crate_leo_2024 (mapping to PROV; ProvONE/OPMW/wfprov reviewed).
- Provenance as preservation metadata: OAIS PDI provenance (oais-reference-model_ccsds_2024); PREMIS events and agents (premis-data-dictionary-v3_premis_2015); FAIR R1.2 (fair-guiding-principles_wilkinson_2016).
- Blocked: Open Provenance Model v1.1 (Moreau et al. 2011) and its formal account (2015); Herschel et al. 2017 survey.

### Software source archival and identifiers
- software-heritage-why-how_dicosmo_2017 (principles); identifiers-software-source-preservation_dicosmo_2018 (IDO vs DIO); swhid-specification-v12_swhid_2025 (= ISO/IEC 18670:2025, PW).
- Version-level identifiers as a FAIR4RS requirement: fair-principles-research-software_barker_2022 (F1.2).

### FAIR and measurement data
- fair-guiding-principles_wilkinson_2016; fair-principles-research-software_barker_2022; fair-traceable-data-sets-case-study_dorst_2023 (metrological metadata, D-SI, HDF5);
  cgpm-2026-resolution3-digital-transformation_bipm_2026 (policy level; overlaps P0-12).

### Preservation metadata, packaging, fixity and formats
- Metadata: premis-data-dictionary-v3_premis_2015.
- Packaging and fixity: bagit-packaging-format_kunze_2018; ro-crate-research-artefacts_soilandreyes_2022 (crate independent of BagIt/OCFL/ZIP).
- Programme levels: levels-digital-preservation-matrix_ndsa_2019 (storage, integrity, control, metadata, content).
- Formats: format-sustainability-factors_loc_2026; iso-19005-pdfa_iso_2020 (PW).

### Integrity, retention and archiving of quality and measurement records
- Regulatory data-integrity family: gmp-annex11-computerised-systems_ec_2011 (archiving clause 17; migration checks 4.8); gxp-data-integrity-guidance_mhra_2018 (ALCOA+, dynamic records, archive vs backup, legacy software in virtual environments);
  data-management-integrity-pi041_pics_2021 (all metadata incl. audit trails; readability after software replacement; restore testing).
- Records management: iso-15489-1-records-management_iso_2016 (PW; authenticity, reliability, integrity, useability).
- Measurement software: software-controlled-instruments-d31_oiml_2023 (software identification incl. checksum; protection and completeness of stored data; audit trail).
- Elsewhere in the corpus: ISO 9001 7.5 (P0-01), ISO/IEC 17025 (P0-05), 21 CFR Part 11 (P0-05), FAIR/PPAP retention periods (P0-01).
