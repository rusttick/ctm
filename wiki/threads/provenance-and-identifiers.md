[Home](../README.md) › [Threads](README.md) › Provenance, identifiers and signatures

# Provenance, identifiers and signatures

To trust an inspection result years later, one must be able to say which part and which requirement it belongs to, which data and programs produced it, and that nobody changed it since.
This page follows those three questions from the [CAD model](../glossary/c.md#cad-model) to the signed result, and points to the stage and topic pages that hold the detail.

## In brief

- A NIST experiment found that no identifier survived from the CAD model through the exchange files to the measuring machine; a 2026 joint STEP and QIF practice now carries [UUIDs](../glossary/u.md#uuid) along that path.
- [Provenance](../glossary/p.md#provenance) models record who did what to which data; they come from the web, research workflows and digital preservation, and how they combine for one inspection is open.
- Software can be named by its own content with an [intrinsic identifier](../glossary/i.md#intrinsic-identifier), and builds can be compared bit for bit or by [graded equivalence](../glossary/l.md#levels-of-binary-equivalence).
- [Floating-point](../glossary/f.md#floating-point-arithmetic) results change with processor, [GPU](../glossary/g.md#graphics-processing-unit) and library, so reproducing a computation needs more than the same source code.
- Signatures, seals and [time stamps](../glossary/t.md#time-stamp) give [tamper evidence](../glossary/t.md#tamper-evidence); their proof value must be renewed as algorithms age.
- No source signs, identifies or archives a CT volume or [projection](../glossary/p.md#projection) set as such.

## Identifiers from CAD to result

[CAD and PMI inputs](../topics/cad-and-pmi-inputs/README.md) holds the start of the chain.
[Linking the definition to inspection data](../topics/cad-and-pmi-inputs/definition-to-inspection-links.md) reports that features once had to be linked by hand, and gives the joint practice that puts deterministic UUIDs on the product, each semantic [PMI](../glossary/p.md#pmi) [characteristic](../glossary/c.md#characteristic) and each feature, from AP242 Edition 4 into QIF [CAx Implementor Forum and Digital Metrology… 2026](../sources/r/rp-cross-domain-exchange-downstream_caxif_2026.md).
[Characteristic lists and DMIS](../topics/cad-and-pmi-inputs/characteristic-lists-and-dmis.md) shows how a QIF characteristic carries a designator and a UUID.

Long-term archiving of the CAD side follows [LOTAR](../glossary/l.md#lotar), whose parts cover authentication and integrity checks during archiving [EN 9300 (LOTAR)](../sources/l/lotar-en9300-series_asd_2026.md); see [Validating translations and archiving CAD](../topics/cad-and-pmi-inputs/cad-translation-validation-and-archiving.md).
On the result side, [QIF results and statistics](../topics/report-formats/qif-results-and-statistics.md) links each result to its plan by identifier and adds an [inspection traceability](../glossary/i.md#inspection-traceability) block.
[Digital quality infrastructure](../topics/digital-quality-infrastructure/README.md) adds identifiers for instruments, artefacts and certificates on [Identifiers for instruments, artefacts and documents](../topics/digital-quality-infrastructure/identifiers-for-instruments-and-documents.md), and the [global asset identifier](../glossary/g.md#global-asset-identifier) of the [asset administration shell](../glossary/a.md#asset-administration-shell).

## Provenance of the processing

- [Provenance models](../topics/reproducibility-and-archival/provenance-models.md) describes W3C PROV: entities, activities and agents, linked by generation, use and derivation [PROV-DM](../sources/p/prov-data-model_w3c_2013.md).
- [Workflow provenance and research objects](../topics/reproducibility-and-archival/workflow-provenance-and-research-objects.md) separates the plan from the record of what actually ran, and packages both with [RO-Crate](../glossary/r.md#research-object).
- A materials-science [ontology](../glossary/o.md#ontology) aligned to PROV links process, device, specimen and measured values [Bayerlein et al. 2024](../sources/p/pmd-core-ontology-interoperability_bayerlein_2024.md); a lab-CT ontology is aligned to it.
- On the data side, [Acquisition metadata for CT metrology](../topics/ct-data-formats/ct-acquisition-metadata.md) and [HDF5, NeXus and Data Exchange](../topics/ct-data-formats/hdf5-nexus-and-data-exchange.md) show where scan settings and processing steps can be written next to the projections.
- A Chinese practice paper defines the original radiographic image as the first corrected one and asks that processing be recorded as parameters, not as new images [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md).
- In metrology itself a [traceability](../glossary/m.md#metrological-traceability) chain is already a provenance record; see [Provenance and integrity of result records](../stages/result-record-provenance-and-integrity.md) and [Traceability and the calibration hierarchy](../topics/uncertainty-and-conformity/traceability-and-calibration-hierarchy.md).

## Reproducing the computation

[Reproducibility and archival](../topics/reproducibility-and-archival/README.md) holds this part.

- [Archiving and identifying source code](../topics/reproducibility-and-archival/software-source-archival.md): the [SWHID](../glossary/s.md#swhid) names source files, directories and revisions by a hash of their content [SWHID.org 2025](../sources/s/swhid-specification-v12_swhid_2025.md).
- [Reproducible builds](../topics/reproducibility-and-archival/reproducible-builds.md) and [Build environments, package managers and containers](../topics/reproducibility-and-archival/build-environments-and-containers.md): [bit-for-bit](../glossary/b.md#bitwise-reproducibility) rebuilds where possible, and graded levels of binary equivalence where not [Dietrich et al. 2025](../sources/l/levels-binary-equivalence_dietrich_2025.md).
- [Software supply-chain attestation](../topics/reproducibility-and-archival/supply-chain-attestation.md): signed records of each build step and of which platform built which artefact.
- [Floating-point results across platforms](../topics/reproducibility-and-archival/floating-point-reproducibility.md): the same packaged program gave identical bits on equivalent processors and different results across processor generations and packagings [Vila et al. 2024](../sources/h/hardware-variability-docker-guix_vila_2024.md).
- [Accepting a re-run](../topics/reproducibility-and-archival/accepting-a-re-run.md): criteria from bit identity to statistical consistency, including a voxel-wise stability test [Chatelain et al. 2024](../sources/n/numerical-variability-stability-tests_chatelain_2024.md).
- A bitwise-reproducible conjugate-gradient solver on CPU and GPU is the record's pointer towards reproducible [iterative reconstruction](../glossary/i.md#iterative-reconstruction) [Mukunoki et al. 2021](../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md); [Reconstruction uncertainty and reproducibility](../stages/reconstruction-uncertainty-and-reproducibility.md) lists the CT tools whose results depend on the GPU.

## Signing and keeping the record

- [Signatures, seals and time stamps for quality documents](../topics/digital-quality-infrastructure/signatures-seals-and-time-stamps.md) covers XML signatures, the [XAdES](../glossary/x.md#xades) profile [ETSI EN 319 132-1](../sources/x/xades-baseline-signatures-en-319-132-1_etsi_2024.md), PDF signatures, RFC 3161 time stamps and [electronic seals](../glossary/e.md#electronic-seal).
- [stage S (results data model)](../stages/S-results-data-model.md) adds signatures inside STEP and QIF files [Hedberg et al. 2016a](../sources/e/embedding-x509-certificates-3d-models_hedberg_2016.md) and append-only logs and ledgers; see [Provenance and integrity of result records](../stages/result-record-provenance-and-integrity.md).
- Regulated records need [audit trails](../glossary/a.md#audit-trail) and signatures linked so they cannot be copied off [21 CFR Part 11](../sources/c/cfr21-part11-electronic-records_fda_2026.md); accredited bodies keep the data that let a result be reproduced [G-ENAC-24](../sources/d/data-integrity-guide-g-enac-24_enac_2022.md).
- [Keeping the evidential value of archived records](../topics/reproducibility-and-archival/evidential-value-over-time.md) explains why signatures and time stamps must be renewed, and [Preservation metadata, packaging and fixity](../topics/reproducibility-and-archival/preservation-metadata-packaging-and-fixity.md) how archives check that files are unchanged.
- [Retention periods](../glossary/r.md#retention-period) and record rules are on [Results data model and records](results-and-records.md) and [Electronic records, signatures and data integrity](../topics/report-formats/electronic-records-and-data-integrity.md).

## Where the chain breaks

- Identifiers: whether the joint STEP and QIF practice is implemented end to end is not reported; which data is authoritative and which is reference has no common marking.
- Provenance: how PROV, preservation events, workflow runs, build [attestations](../glossary/s.md#supply-chain-attestation) and laboratory records combine for one inspection is an open question.
- Computation: no tomography source on bitwise-reproducible reconstruction; GPU determinism at hardware level was not read.
- Signing: no source signs or archives CT volumes or projections, and no tool for signing measurement records was searched beyond one attestation framework.
- Records: what a "[dynamic record](../glossary/d.md#dynamic-record)" that can be re-processed means for a CT volume is not settled; intrinsic and registry-assigned identifiers are both in use.

## Gaps and open questions

- Stable identifiers from CAD through AP242 and QIF to results.
- Pinning, emulating, removing or bounding hardware variation; the acceptance criterion for a re-run of a CT inspection.
- Signing, time-stamping and archiving CT data; lossy-compression error bounds for measurement data.
- The consolidated list is on [Gaps and open questions](gaps-and-open-questions.md).

## See also

- [Results data model and records](results-and-records.md) — what the record holds and in which formats.
- [Uncertainty from end to end](uncertainty-end-to-end.md) — reproducibility as an uncertainty contributor.
- [Licence landscape of the open-source tools](licence-landscape.md) — licences of the provenance and record tools.
- [Provenance and integrity of result records](../stages/result-record-provenance-and-integrity.md) — the stage sub-page on provenance and integrity.

## Sources

- [21 CFR Part 11](../sources/c/cfr21-part11-electronic-records_fda_2026.md) — US FDA. 21 — CFR Part 11 Electronic Records; Electronic Signatures
- [Bayerlein et al. 2024](../sources/p/pmd-core-ontology-interoperability_bayerlein_2024.md) — PMD Core Ontology: Achieving semantic interoperability in materials science
- [CAx Implementor Forum and Digital Metrology… 2026](../sources/r/rp-cross-domain-exchange-downstream_caxif_2026.md) — Recommended Practices for Cross-Domain Exchange for Downstream Uses
- [Chatelain et al. 2024](../sources/n/numerical-variability-stability-tests_chatelain_2024.md) — A Numerical Variability Approach to Results Stability Tests and Its Application to Neuroimaging
- [Dietrich et al. 2025](../sources/l/levels-binary-equivalence_dietrich_2025.md) — Levels of Binary Equivalence for the Comparison of Binaries from Alternative Builds
- [EN 9300b](../sources/l/lotar-en9300-series_asd_2026.md) — EN 9300 — series, Aerospace series — LOTAR — LOng Term Archiving and Retrieval of digital technical product documentation such as 3D, CAD and PDM data (ASD-STAN / CEN; …
- [ENAC 2022](../sources/d/data-integrity-guide-g-enac-24_enac_2022.md) — G-ENAC-24 Guía para el aseguramiento de la integridad de datos, Rev. 4, marzo 2022, Serie 0 (English: Guide to assuring data integrity)
- [ETSI EN 319c](../sources/x/xades-baseline-signatures-en-319-132-1_etsi_2024.md) — ETSI EN 319 — 132-1 V1.3.1
- [Hedberg et al. 2016a](../sources/e/embedding-x509-certificates-3d-models_hedberg_2016.md) — Embedding X.509 Digital Certificates in Three-Dimensional Models for Authentication, Authorization, and Traceability of Product Data
- [Moreau et al. 2013](../sources/p/prov-data-model_w3c_2013.md) — PROV-DM: The PROV Data Model
- [Mukunoki et al. 2021](../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md) — Conjugate Gradient Solvers with High Accuracy and Bit-wise Reproducibility between CPU and GPU using Ozaki scheme
- [Sun 2014](../sources/r/raw-image-data-digital-radiography_sun_2014.md) — 数字射线成像中原始图像数据的定义与保存 [Definition and preservation of original digital image data in digital radiography]
- [SWHID.org 2025](../sources/s/swhid-specification-v12_swhid_2025.md) — SoftWare Hash IDentifier (SWHID) Specification, version 1.2 (Publicly Available Specification used as the starting point of ISO/IEC 18670:2025)
- [Vila et al. 2024](../sources/h/hardware-variability-docker-guix_vila_2024.md) — The Impact of Hardware Variability on Applications Packaged with Docker and Guix: a Case Study in Neuroimaging

## Built from

- [overviews/P0.md](../../overviews/P0.md) — § 3.4 (identifiers on the nominal side, raw data); § 3.8 (provenance, identifiers, records, signatures); § 3.9 (reproducibility of the computation); § 5.1 block T09
- [overviews/T12.md](../../overviews/T12.md) — § 4.2 (provenance, integrity); § 5.2 "Results (S)"

<!-- referenced-by:start -->
## Referenced by

- [Cross-cutting threads](README.md)
- [Gaps and open questions](gaps-and-open-questions.md)
- [Gaps by subject](gaps-by-subject.md)
- [Results data model and records](results-and-records.md)
- [Tolerancing dialects and CAD inputs across the pipeline](tolerancing-and-cad-inputs.md)
- [Topics](../topics/README.md)
<!-- referenced-by:end -->
