[Home](../../README.md) › [Topics](../README.md) › Reproducibility and archival

# Reproducibility and archival

The project aims to version-lock its components so that years later any inspection can be reproduced exactly as it happened, and its records kept usable and trustworthy.
This topic gathers the concepts, models and standards behind that aim: what "reproducible" means, why the same program can give different numbers, how to record what ran, and how archives keep records readable and credible.

## In brief

- "Reproducible" has a measurement sense (precision under stated conditions) and several computing senses, two of which swap the words [reproducibility](../../glossary/r.md#reproducibility) and [replicability](../../glossary/r.md#replicability).
- Re-running a program years later needs its source code, its [build environment](../../glossary/b.md#build-environment) and the same arithmetic; each can drift, and [container images](../../glossary/c.md#container-image) alone do not guarantee a rebuild.
- Floating-point results change with processor, GPU, compiler and library; reproducible arithmetic exists at a cost, otherwise a re-run must be accepted by explained differences or statistical tests.
- GPUs and learned components add their own [non-determinism](../../glossary/n.md#non-determinism), and GPUs are hard to emulate later.
- [Provenance](../../glossary/p.md#provenance) models (W3C PROV, workflow-run packages, build attestations) record what ran, on what, by whom; [intrinsic identifiers](../../glossary/i.md#intrinsic-identifier) name source code by its own hash.
- Archives follow the OAIS reference model; audits and certifications judge their trustworthiness; PREMIS, BagIt and OCFL describe, package and check the bits.
- Format assessments, migration and [emulation](../../glossary/e.md#emulation) keep content usable; regulated-records rules ask that all processing stay reconstructable and records readable for the [retention period](../../glossary/r.md#retention-period).
- No source in any language addresses archiving CT projections or volumes, or reproducing CT software specifically.

## Pages

- [Repeatability, reproducibility and replicability](reproducibility-terminology.md) — [repeatability](../../glossary/r.md#repeatability), reproducibility and replicability in metrology and in computing, with the five properties of a research program.
- [Reproducible builds](reproducible-builds.md) — bit-for-bit identical builds: definition, causes of failure, rates, [accountable builds](../../glossary/a.md#accountable-build), graded equivalence and bootstrapping.
- [Build environments, package managers and containers](build-environments-and-containers.md) — [functional package managers](../../glossary/f.md#functional-package-manager), [lock files](../../glossary/l.md#lock-file) and pinning, container rebuild studies, and the constraints seen in the recorded CT tools.
- [Floating-point results across platforms](floating-point-reproducibility.md) — why the same code gives different numbers on other platforms, and [reproducible summation](../../glossary/r.md#reproducible-summation) and solvers.
- [Accepting a re-run](accepting-a-re-run.md) — the four criteria in use, with ensemble consistency tests and voxel-wise stability tests.
- [Non-determinism in GPUs and learned components](gpu-and-machine-learning-non-determinism.md) — sources of irreproducibility in learned components and GPUs, the cost of determinism, and GPU-dependent CT tools.
- [Provenance models](provenance-models.md) — the W3C PROV family and why- and where-provenance.
- [Workflow provenance and research objects](workflow-provenance-and-research-objects.md) — provenance levels, RO-Crate run profiles, and joining laboratory and computational records.
- [Software supply-chain attestation](supply-chain-attestation.md) — in-toto, SLSA [build provenance](../../glossary/b.md#build-provenance) and source-history authentication.
- [Archiving and identifying source code](software-source-archival.md) — a universal source archive, intrinsic identifiers (SWHID) and [link rot](../../glossary/l.md#link-rot).
- [The OAIS reference model](oais-reference-model.md) — the OAIS model, information packages, [preservation objectives](../../glossary/p.md#preservation-objective) and packages in practice.
- [Trustworthy repositories and their certification](trustworthy-repositories.md) — audit criteria, certification bodies, CoreTrustSeal, German and Brazilian criteria, electronic-archiving systems.
- [Preservation metadata, packaging and fixity](preservation-metadata-packaging-and-fixity.md) — PREMIS, BagIt, OCFL, bit preservation and preservation levels.
- [Assessing file formats for archiving](archival-format-assessment.md) — sustainability factors, national format policies, and assessments of CAD, point-cloud, image, compressed and report formats.
- [Migration, emulation and virtualisation](migration-and-emulation.md) — migration types, the case for and against emulation, virtualisation and legacy software.
- [FAIR principles for data, software and measurements](fair-for-data-and-software.md) — FAIR principles for data, for research software, and for traceable measurement data.
- [Archiving quality and measurement records](quality-and-measurement-record-archiving.md) — data-integrity rules, archive and backup, true copies, [records management](../../glossary/r.md#records-management) and measurement-software identification.
- [Keeping the evidential value of archived records](evidential-value-over-time.md) — re-time-stamping, [evidence records](../../glossary/e.md#evidence-record), and evidence inside national archival packages.

## How this bears on the pipeline

- [stage S (results data model)](../../stages/S-results-data-model.md) — the result record: provenance, [preservation metadata](../../glossary/p.md#preservation-metadata), packaging, integrity, retention and [evidential value](../../glossary/e.md#evidential-value). Its own sub-page is [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md).
- [stage D (reconstruction)](../../stages/D-reconstruction.md) — reproducible arithmetic is pointed at [iterative reconstruction](../../glossary/i.md#iterative-reconstruction); several reconstruction tools have GPU-dependent results. See [Reconstruction uncertainty and reproducibility](../../stages/reconstruction-uncertainty-and-reproducibility.md).
- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — numerical variability is listed as a contributor to [uncertainty](../../glossary/u.md#uncertainty); statistical acceptance of a re-run bears on it.
- [stage J (segmentation)](../../stages/J-segmentation.md) and [stage O (defects, voids and fill)](../../stages/O-defects-voids-fill.md) — learned [segmentation](../../glossary/s.md#segmentation) and detection carry the non-determinism of training and GPUs.
- [stage L (registration)](../../stages/L-registration.md) — a registration step changed with the CPU's instruction set in one study.
- [stage K (surface representation)](../../stages/K-surface-representation.md) and [D4 (surface mesh or point cloud)](../../data-levels/D4-surface-mesh.md) — archival assessments of point-cloud and mesh formats (PLY, E57, LAS).
- Every stage — each tool needs its source, build environment and identifiers kept so that the stage can be run again.

## Open questions across the subject

- Which criterion applies to a re-run inspection: bit-for-bit identity, accountable differences, graded equivalence, or statistical consistency.
- Whether hardware-dependent variation (FMA and AVX2, GPU model, auto-tuned primitives) is to be pinned, emulated, removed by reproducible arithmetic, or bounded statistically.
- How OAIS preservation objectives relate to re-running an inspection with an archived environment and archived source.
- How regulatory "[dynamic record](../../glossary/d.md#dynamic-record)" and "reconstruction of all processing" expectations map onto CT volumes, analysis parameters and software identifiers.
- How PROV, PREMIS events, RO-Crate run profiles, SLSA and in-toto attestations and experimental provenance combine for one inspection run.
- How intrinsic identifiers (SWHIDs, content hashes, store paths) and extrinsic ones (DOIs, contextual qualifiers) are combined in one record.
- How CT projections and volumes should be archived, and what lossy-compression error is acceptable for measurement data: no source in any language.

<details>
<summary>Terms in other languages</summary>

- French:
  - système d'archivage électronique (SAE) — electronic archiving system; archivage à valeur probatoire — archiving for evidential value; coffre-fort numérique — digital safe (NF Z42-020)
  - veille de formats — format watch; migration logique — logical migration; archivage pérenne; format pérenne; archivage électronique
  - archivage long terme et récupération — French title of the EN 9300 (LOTAR) series
  - Exigences générales pour les instruments de mesure contrôlés par logiciel — French title of OIML D 31
- German:
  - digitales Langzeitarchiv (dLZA) — digital long-term archive; Vertrauenswürdigkeit — trustworthiness; Zielgruppe — target group (≈ designated community); Langzeitverfügbarkeit
  - Repräsentationsinformation — representation information; Übergabe-, Archiv-, Nutzungspaket — submission, archival, dissemination package; signifikante Eigenschaften — significant properties
  - Angemessenheit — adequacy; Bewertbarkeit — assessability; Informationsübernahme — transfer of information into the archive
  - Beweiswerterhaltung — preservation of evidential value; Integritätsnachweis — integrity evidence; Archivzeitstempel, Neuzeitstempelung — archive time stamp, re-time-stamping; Hashbaum — hash tree; Evidence Record; Bewahrungsdienst — preservation service
  - Forschungsdaten — research data; digitales Kuratieren — digital curation
  - Langzeitarchivierung und -bereitstellung digitaler technischer Produktdokumentationen — German title of the EN 9300 (LOTAR) series
- Dutch: Het puur functionele softwaredeploymentmodel — Dutch title of the thesis on the purely functional software deployment model
- Chinese:
  - 电子文件 — electronic document; 电子档案 — electronic record; 归档 — archiving, filing; 长期保存 — long-term preservation
  - 真实性、完整性、可用性、安全性 — the four properties: authenticity, integrity, usability, security; 版式文档 — fixed-layout document (OFD)
  - 可重现构建 / 确定性构建 — reproducible / deterministic build
- Russian: долговременное хранение; долговременная сохранность электронных документов; электронный архив; аутентичность; целостность; достоверность; воспроизводимость вычислений
- Japanese:
  - 見読性の維持 — maintaining legibility; 媒体移行 — media migration; 情報パッケージ — information package (AIP); 真正性 — authenticity; 技術的メタデータ — technical metadata
  - 長期保存; デジタル保存; 定期品質検査; 保存メタデータ
- Korean:
  - 보존포맷 — preservation format; 권고포맷 — recommended format; 수용가능포맷 — acceptable format; 장기보존포맷 / 장기보존패키지 — long-term preservation format / package (NEO, NEO2, NEO3)
  - 필수보존속성 — significant properties; 진본성 — authenticity; 무결성 — integrity; 행정전자서명 — administrative digital signature
  - 인캡슐레이션 — encapsulation; 에뮬레이션 — emulation; 마이그레이션 — migration
- Italian:
  - pacchetto di versamento / archiviazione / distribuzione (PdV / PdA / PdD) — submission / archival / dissemination package; indice del PdA — AIP index (SInCRO)
  - unità documentaria — documentary unit; rapporto di versamento — ingest report; evidenze di conservazione — preservation evidence
  - conservazione digitale; sistema di conservazione; riversamento
- Spanish: política de gestión de documentos electrónicos — electronic records-management policy; calendario de conservación — retention calendar; copia auténtica — authentic copy; e-EMGDE — metadata scheme; conservación; trazabilidad; custodia
- Portuguese (Brazil): repositório arquivístico digital confiável (RDC-Arq) — trustworthy digital archival repository; presunção de autenticidade — presumption of authenticity; cadeia de custódia — chain of custody; relação orgânica — archival bond; Sigad — records-management system; SAAI — OAIS
- Polish: archiwizacja długoterminowa; długoterminowa ochrona; pakiet informacyjny
- Czech: dlouhodobá ochrana digitálních dokumentů (LTP); bitová ochrana; spisová služba

</details>

## See also

- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — provenance and integrity applied to a CT result record.
- [Archiving CT data](../ct-data-formats/ct-data-archival.md) — archiving CT data, and [Compression codecs inside CT formats](../ct-data-formats/compression-codecs.md) for codecs inside CT formats.
- [Validating translations and archiving CAD](../cad-and-pmi-inputs/cad-translation-validation-and-archiving.md) — archiving CAD and PMI definitions (LOTAR).
- [Electronic records, signatures and data integrity](../report-formats/electronic-records-and-data-integrity.md) — electronic records and signatures in report rules.
- [Metrology vocabulary and basic concepts](../uncertainty-and-conformity/metrology-vocabulary.md) — repeatability and reproducibility in the measurement sense.
- [Digital quality infrastructure](../digital-quality-infrastructure/README.md) — certificates, identifiers and signing formats.

## Sources

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (scope, topics, language-sweep additions, gaps, open questions, saturation, terminology); L2 topic digests
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.4, 3.8, 3.9, 3.10; § 4 blocks T08, T09, T10, T11 and the stage table; § 5.1 items attributed to P0-11; § 5.2; § 6.2 (reproducibility, provenance, traceability); § 7 (access note on P0-11)
- [AREAS.md](../../../AREAS.md) — scope note and scope additions for P0-11; proposed area P0-21
- [PROJECT.md](../../../PROJECT.md) — "Software, licensing, reproducibility"; "Scope" (no certification sought)
