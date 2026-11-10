# P0-11 — Reproducibility and long-term archival concepts — digest

pass-state: snowball complete 2026-11-10
progress: snowball pass finished: 38 new entries (79 in total), 8 exclusions, blocked 4 PW + 4 BW, 0 supplanted.
  Next pass: language sweep (German Langzeitarchivierung/nestor, French archivage électronique/NF Z42-013, Japanese, Chinese GB/T electronic archives, Russian GOST R), then gap fill.

## L3 area overview

Scope: concepts needed so that an inspection can be re-run or re-checked years later, and its records stay usable and trustworthy:
reproducible builds and computational reproducibility, numerical (floating-point) reproducibility across platforms (including GPUs and learned components), provenance models,
archival reference models and trustworthy repositories, software source archival and intrinsic identifiers, emulation and virtualisation as preservation strategies,
FAIR principles, preservation metadata, packaging and storage layout, archival format assessments (including point and CAD data and the stated IP status of codecs), bit preservation,
and the integrity/retention rules for quality and measurement records.
Tools (Nix, Guix, containers, SBOM, archive software) belong to P2-12; certificate signing and machine-readable certificates belong to P0-12; container/codec specifications belong to P0-04.

Topics and coverage after seed + snowball (details in L2):
- Reproducible builds and supply chain: definition and causes (Lamb 2022); timestamp normalisation spec (SOURCE_DATE_EPOCH); environment vs output reproducibility, large-scale rebuild studies (Malka 2024, 2025);
  container recipes do not guarantee reproducibility (Malka 2026); functional deployment from package to whole system (Dolstra 2006, NixOS 2010); bootstrappable builds and source-history authentication (Courtès 2023);
  source availability via a universal source archive (Courtès 2024); relaxed criteria: accountable builds (Pöll 2021), graded binary equivalence levels 1–4 (Dietrich 2025);
  supply-chain step attestation (in-toto 2019) and build-provenance format with levels L0–L3 (SLSA v1.2); adoption obstacles (Fourné 2023).
- Terminology: Plesser 2018; Benureau & Rougier 2018 (R1–R5: re-runnable, repeatable, reproducible, reusable, replicable); Gundersen 2023 (outcome / analysis / interpretation reproducibility);
  Pouchard 2019 (numerical vs performance reproducibility); NIST metrology view (Plant & Hanisch 2018: VIM reproducibility conditions within a GUM-style uncertainty framework).
- Numerical reproducibility: OS/library drift (Glatard 2015); hardware micro-architecture (FMA/AVX2) and packaging variability in a volumetric registration step (Vila 2024);
  floating-point semantics survey (Boldo 2023; Monniaux 2008); reproducible summation and solvers (Collange 2015; Ahrens 2016; Mukunoki 2021 CG with CPU–GPU bitwise identity);
  statistical acceptance when bitwise identity is lost (Baker 2015; Milroy 2018; Chatelain 2024 voxel-wise stability test from random rounding).
- GPU and machine-learning non-determinism (B2 addition): taxonomy of 41 irreproducibility factors incl. GPU auto-tuned primitives and processing unit (Gundersen 2023);
  measured implementation noise and the cost of deterministic training (Zhuang 2022); GPU reductions in solvers (Mukunoki 2021); GPU as an emulation obstacle (Rosenthal 2015).
- Archival reference models and repository trust: OAIS (CCSDS 650.0-M-3 = ISO 14721:2025); audit criteria (CCSDS 652.0-M-2 = ISO 16363); requirements for certifying bodies (CCSDS 652.1-M-3 ≈ ISO 16919);
  CoreTrustSeal 2026–2028; electronic archiving system specification ISO 14641:2018 (PW; contents list only).
- Provenance: W3C PROV family; database why/where provenance (Buneman 2001); workflow provenance levels 0–3 and 19 sharing recommendations (CWLProv, Khan 2019);
  Workflow Run RO-Crate (Leo 2024) and its fusion with experimental (lab/measurement) provenance (Ott 2026); build provenance (SLSA, in-toto); provenance + performance capture (Pouchard 2019).
- Software source archival and identifiers: Software Heritage (2017, 2018, 2020 — archival/reference/description/citation separation, contextual qualifiers); SWHID v1.2 (= ISO/IEC 18670); link-rot measurements (Courtès 2024).
- Emulation and virtualisation (B2 addition): Rothenberg 1999 (encapsulation + emulator specification), Granger 2000 (critique), Rosenthal 2015 (state of the art; execution vs experiential fidelity; GPU and legal barriers).
- Preservation metadata, packaging, storage layout and fixity: PREMIS 3.0, BagIt, OCFL 1.1 (versioned, content-addressed object layout), NDSA levels, bit-preservation limits (Rosenthal 2010), product-data archival metadata (Lubell 2010).
- Archival formats (B2 addition, with P0-03/P0-04): LoC assessments for STEP-file, LAS 1.4, E57 (ASTM E2807 designation only), PLY, JPEG XL; format sustainability factors; PDF/A (PW).
  Codec IP status: LoC codec pages were screened; one with no stated restriction recorded (JPEG XL; reference implementation Apache-2.0), seven excluded by identifier (§ 4.2); JPEG 2000 family not opened (grey per P0-04).
  Volumetric containers (HDF5, TIFF/BigTIFF, netCDF, FITS, Zarr) are held or excluded by P0-04 and not duplicated.
- Integrity, retention and archiving of quality and measurement records: EU GMP Annex 11, MHRA 2018, PIC/S PI 041-1, WHO TRS 1033 Annex 4 (archiving vs backup, true copy, reconstruction of processing, validated migration);
  ISO 15489-1 (PW); ISO 14641 (PW); EN 9300 LOTAR (PW); OIML D 31 and WELMEC Guide 7.2:2026 (asset protection, evidence of intervention, software identifiers incl. OS and drivers).

Gaps (for language-sweep and gap-fill passes):
- Blocked classics: Thompson 1984 (BW), OPM v1.1 and its formal account, Herschel 2017, Simmhan 2005, Freire 2008 (PW); Bajaj 2024 taxonomy (PW); OECD GLP No. 17 (BW); ACM artifact badging (BW); PREMIS 3 OWL page (BW); Smith 2016 software citation (BW).
- Not yet read: NASEM 2019 consensus report itself (only the commissioned NIST paper); ProvONE (DataONE purl 503); PROV-XML; Research Object model (Bechhofer 2013); FAIR for computational workflows (2025); Milroy 2016; Parker 1997 Monte Carlo arithmetic.
- No source yet on archival of CT projection/volume data specifically (no LoC description for DICOM, NIfTI, NRRD, Zarr — P0-04 notes the same); no metrology-specific guidance on lossy compression error bounds for archived measurement data.
- Records standards not recorded: VDA 4958 (only via P0-03), ISO 16175, ISO 23081, ISO 30300, ISO/TR 17797 storage-media selection, NARA format guidance, ISO 16919 current edition (PW).
- Emulation-as-a-service literature (Rechert et al., iPRES) and preserved-system-image format standardisation not followed.
- GPU determinism at hardware level (deterministic atomics, Chou 2020) not read; one vendor-coauthored GPU paper excluded as grey.
- Language sweep pending (German: Langzeitarchivierung, nestor-Kriterien, DIN 31644/31645; French: archivage électronique, NF Z42-013, CINES; Japanese, Chinese GB/T 18894 electronic records archiving; Russian GOST R on electronic archives).

Open questions (documented, not resolved):
- Which acceptance criterion applies to a re-run inspection: bit-for-bit identity, accountable/explained differences (Pöll 2021), graded equivalence (Dietrich 2025), or statistical consistency
  with bounds from numerical variability (Baker 2015, Milroy 2018, Chatelain 2024) — the sources show all four in use in different communities.
- Whether hardware-dependent variation (FMA/AVX2, GPU model, auto-tuned primitives) is to be pinned, emulated, eliminated by reproducible arithmetic (Mukunoki 2021) or bounded statistically; emulation of GPUs is described as infeasible (Rosenthal 2015).
- How OAIS "Preservation Objectives" (re-processing and comparing with ingest results) relate to re-running an inspection with an archived environment and archived source (Courtès 2024).
- How regulatory "dynamic record" and "reconstruction of all data processing" expectations (MHRA, PIC/S, WHO) map onto CT volumes, analysis parameters and software identifiers (WELMEC, OIML D 31).
- How PROV, PREMIS events, RO-Crate run profiles, SLSA/in-toto build provenance and experimental (ISA-style) provenance combine for one inspection run; whether a single graph (Ott 2026) or layered records is used.
- How intrinsic identifiers (SWHID, content hashes, store paths) and extrinsic identifiers (DOI, contextual qualifiers) are combined in one record (P0-12 overlap).

Saturation:
- Snowball axes near saturation: the last 10 steps (3 forward-citation lists of the seed's central papers, 2 further forward lists for saturation, 3 Crossref saturation queries, ISO 16919 and PREMIS–PROV lookups)
  yielded about 9 new relevant items out of roughly 170 hits (about 5 %); forward lists are dominated by supply-chain-security, domain-workflow and HPC-numerics papers outside P0-11's concept scope.
- Area overall not saturated: language sweep and gap fill not done; several key classics blocked rather than exhausted.

Terminology (original-language terms where seen):
- reproducible build (R-B); bit-for-bit / bitwise identical; rebuildability; build environment; reproducibility in space / in time; uncontrolled build input; build non-determinism;
  SOURCE_DATE_EPOCH; timestamp clamping; bootstrappable build; binary seed; full-source bootstrap; trusting-trust attack; accountable build (accountable vs unaccountable difference); explainable build;
  levels of binary equivalence (1 bitwise, 2 noise/reordering, 3 semantic normalisation, 4 similarity); functional deployment model; closure; input-addressed vs content-addressed store; derivation; substitute;
  supply-chain layout, link metadata, functionary, materials/products/byproducts (in-toto); build provenance, buildDefinition, runDetails, builder id, SLSA build levels L0–L3.
- repeatability / replicability / reproducibility (Claerbout vs ACM vs VIM); R1–R5 (re-runnable, repeatable, reproducible, reusable, replicable); outcome / analysis / interpretation reproducibility; performance reproducibility.
- non-associativity; correctly rounded sum; superaccumulator (Kulisch long accumulator); pre-rounding; FMA contraction; double rounding; preferred width; strict floating-point mode; BFB / non-BFB;
  ensemble consistency test; accepted ensemble; random rounding; Monte Carlo arithmetic; significant bits; results stability test; Ozaki scheme (error-free splitting); hardware / software / numerical variability.
- algorithmic vs implementation noise; auto-selection of primitive operations; deterministic training mode; predictive churn.
- OAIS; Designated Community; Representation Information; Preservation Objectives; PDI; SIP/AIP/DIP; TDR; CoreTrustSeal; certification body (ISO/IEC 17021-1 overlay).
- provenance; why- vs where-provenance; lineage; prospective vs retrospective provenance; black-box vs white-box provenance; provenance levels 0–3 (CWLProv); experimental vs computational provenance; LabProtocol/LabProcess.
- intrinsic vs extrinsic identifier; SWHID (swh:1:cnt|dir|rev|rel|snp) with contextual qualifiers (origin, visit, anchor, path, lines); link rot; disassembly/reassembly of compressed archives.
- emulation; virtualisation; paravirtualisation; hypervisor; preserved system image; execution vs experiential fidelity; emulator specification; encapsulation; transliteration; universal virtual computer.
- PREMIS; BagIt; OCFL (inventory, manifest, logical state, version directory); fixity; bit half-life; MTTDL; correlated failures; latent sector errors; NDSA levels; format sustainability factors.
- ALCOA+; true copy; archive vs backup; audit trail; evidence of an intervention; software identifier; asset (WELMEC); 3Rs reference/reuse/rationale (product data).
- French: Exigences générales pour les instruments de mesure contrôlés par logiciel (OIML D 31); archivage long terme et récupération (EN 9300 FR title); archivage électronique (lead).
- German: Langzeitarchivierung und -bereitstellung digitaler technischer Produktdokumentationen (EN 9300 DE title).
- Dutch: Het puur functionele softwaredeploymentmodel (Dolstra thesis).

Access notes for other agents:
- OpenAlex anonymous access worked throughout this pass (2026-11-10), including cites: filters.
- Springer Nature AM copies and KCL repository copies carry use restrictions (§ 4.4); kclpure.kcl.ac.uk, peerj.com, dl.acm.org (PDF 403), one.oecd.org (403), acm.org policy pages (403), academic.oup.com PDFs (403), degruyterbrill.com (202 holding page) and id.loc.gov ontology pages (403/502) block automated access.
- Worked: CCSDS, OIML, WELMEC, PIC/S, WHO cdn, gov.uk, loc.gov format pages, W3C TR, rfc-editor.org, swhid.org, ocfl.io, slsa.dev, reproducible-builds.org, Copernicus, Frontiers PDFs, IJDC galleys, D-Lib, CLIR, UNT Digital Library,
  NAP resource PDFs, OSTI, HAL, arXiv, Penn repository (DSpace bitstreams), NCBI efetch for PMC full text (used for OUP and De Gruyter articles), DIN table-of-contents PDFs.
- Some ACM/HAL deposits carry both a CC licence and ACM's standard personal/classroom-copy notice (vila_2024, gundersen_2023); recorded under the item's own open licence and flagged for orchestrator check.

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

### Snowball-pass additions to the L2 topics (2026-11-10)

Reproducible builds and supply chain:
- Timestamp normalisation: source-date-epoch-spec_reproduciblebuilds_2017. Whole-system functional configuration: nixos-purely-functional-distribution_dolstra_2010.
- Bootstrapping and source-history authentication: secure-supply-chain-guix_courtes_2023. Source availability over time: source-code-archiving-reproducible-deployment_courtes_2024.
- Relaxed or graded criteria: aosp-system-image-reproducibility_poll_2021 (accountable builds); levels-binary-equivalence_dietrich_2025 (levels 1–4).
- Attestation and build provenance: in-toto-supply-chain-integrity_torresarias_2019; slsa-build-provenance-v12_openssf_2025.
- Containers: docker-not-reproducibility_malka_2026 (ladder from rebuildable to bitwise); hardware-variability-docker-guix_vila_2024 (container vs declared environment).

Terminology:
- rerun-repeat-reproduce-reuse-replicate_benureau_2018; sources-irreproducibility-machine-learning_gundersen_2023; workflow-reproducibility-extreme-scales_pouchard_2019; reproducibility-metrology-perspective_plant_2018.

Numerical reproducibility and statistical acceptance:
- Survey: floating-point-arithmetic-survey_boldo_2023. Hardware variability: hardware-variability-docker-guix_vila_2024.
- Reproducible solvers: cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.
- Acceptance without bitwise identity: ultra-fast-consistency-testing_milroy_2018 (FMA/AVX2 builds flagged); numerical-variability-stability-tests_chatelain_2024 (voxel-wise test from random rounding).

GPU and machine-learning non-determinism:
- sources-irreproducibility-machine-learning_gundersen_2023 (factor taxonomy); randomness-neural-network-training-tooling_zhuang_2022 (measured noise, determinism overhead);
  cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021; emulation-virtualization-preservation_rosenthal_2015 (GPU emulation limits). One vendor-coauthored GPU paper excluded (grey).

Provenance:
- why-where-data-provenance_buneman_2001; workflow-provenance-cwlprov_khan_2019; ro-crate-computational-experimental-provenance_ott_2026; workflow-reproducibility-extreme-scales_pouchard_2019 (provenance + performance);
  build provenance in slsa-build-provenance-v12_openssf_2025 and in-toto-supply-chain-integrity_torresarias_2019.

Archival reference models and certification:
- audit-bodies-trustworthy-repositories_ccsds_2024 (certifying bodies); iso-14641-electronic-archiving_iso_2018 (PW).

Software source archival:
- archiving-referencing-source-code-swh_dicosmo_2020 (four concerns; contextual qualifiers); source-code-archiving-reproducible-deployment_courtes_2024 (link rot; archive fallback).

Emulation and virtualisation:
- avoiding-technological-quicksand_rothenberg_1999 (proposal); emulation-preservation-strategy_granger_2000 (critique); emulation-virtualization-preservation_rosenthal_2015 (assessment).

Packaging, storage layout, bit preservation:
- ocfl-specification-v11_ocfl_2024; bit-preservation-solved-problem_rosenthal_2010; product-data-preservation-metadata_lubell_2010 (3Rs; METS/PREMIS for product data).

Archival format assessments and codec IP status:
- CAD: loc-step-file-format-description_loc. Point data: loc-las-1-4-format-description_loc; loc-e57-format-description_loc; loc-ply-format-description_loc.
- Codec: loc-jpeg-xl-format-description_loc (no restriction stated; Apache-2.0 reference implementation). Seven LoC codec pages excluded by identifier (see excluded.md). P0-04 holds Zstandard, LZ4, Blosc2, HDF5 filter registry.

Records integrity and legal metrology:
- who-data-integrity-guideline_who_2021; software-guide-7-2_welmec_2026.
