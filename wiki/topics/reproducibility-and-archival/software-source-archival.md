[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Archiving and identifying source code

# Archiving and identifying source code

Re-running an old inspection needs the exact source code of every program involved, long after the sites that hosted it may have gone.
This page covers a universal archive of public source code, identifiers computed from the code itself, and what happens when the sources of a pinned environment vanish.

## In brief

- Source code is argued to be the only form of software that carries human-readable knowledge, so it should be preserved with its development history.
- An [intrinsic identifier](../../glossary/i.md#intrinsic-identifier) is computed from the object itself and can be checked without any registry; an extrinsic one, such as a DOI, is assigned by a registry.
- The [SWHID](../../glossary/s.md#swhid) names file contents, directories, revisions, releases and snapshots by a cryptographic hash; it became ISO/IEC 18670 in 2025.
- Qualifiers add context, such as the origin repository or a line range, without breaking the intrinsic check.
- 91.5 % of package sources were still available upstream after five years; a source archive can fill the gap.
- The FAIR principles for software ask for an identifier for each version.

## Source code as a preservation object

- A 2017 paper states the principles of a universal archive of public source code [Di Cosmo & Zacchiroli 2017](../../sources/s/software-heritage-why-how_dicosmo_2017.md):
  - transparency, using only free and open-source components, since an archive must know the inner workings of every tool it runs on;
  - replication and diversity at every level: geographic mirrors, different technologies and several institutions;
  - multi-stakeholder, non-profit governance;
  - intrinsic identifiers that support integrity checks without a registry;
  - one data model across all hosting platforms.
- The archive stores contents, directories, revisions, releases and snapshots of origins as a [Merkle](../../glossary/m.md#merkle-tree) graph, which stores identical objects once.
- Identifiers let a result point to exactly the source code it was produced with.
- In 2017 the archive held more than 3 billion unique source files and 700 million commits, as stated.
- It covers source code only; executables and build or run environments are left to other efforts.

## Intrinsic and extrinsic identifiers

- A 2018 paper separates two kinds of identifier [Di Cosmo et al. 2018](../../sources/i/identifiers-software-source-preservation_dicosmo_2018.md):
  - digital identifiers of objects (DOI, ARK, handles): registry-based, extrinsic and resolvable;
  - identifiers for digital objects: intrinsic, computed from the object, and verifiable without third parties, guaranteeing that the identified content never changes.
- It argues that both are needed: extrinsic ones for citation and [metadata](../../glossary/m.md#metadata), intrinsic ones for integrity and [reproducibility](../../glossary/r.md#reproducibility).
- It notes concerns about collisions of the SHA-1 hash, and that resolving an identifier needs an archive holding the object.

## The SWHID

- The SWHID specification v1.2 defines identifiers that anyone holding a copy can compute from a software artefact [SWHID v1.2](../../sources/s/swhid-specification-v12_swhid_2025.md).
  - Core identifiers have the form swh:1:<type>:<40 hex digits>, for contents, directories, revisions, releases and snapshots.
  - The hashes are compatible with the object model of a widely used distributed version-control system.
  - Qualified identifiers add the origin URL, the visit snapshot, an anchor, a path and line ranges.
  - Files prone to SHA-1 collision attacks are detected and get no valid identifier.
  - [Resolution](../../glossary/r.md#resolution), retrieving the object, is out of scope.
- It was adopted as ISO/IEC 18670:2025 (paywalled) through the publicly available specification route.

## Archive, reference, description, citation

- A 2020 paper separates four concerns for software as a research output: archival, reference, description and citation [Di Cosmo 2020](../../sources/a/archiving-referencing-source-code-swh_dicosmo_2020.md).
  - Reference for reproducibility needs only stable intrinsic identifiers; description and citation need curation.
  - Research software is usually a thin layer over many external dependencies, so archiving only an institution's own code misses what reproducibility needs.
- The archive covers bulk harvesting of public repositories, on-demand archiving of a given repository, and deposit.
- Qualifiers can point to the exact lines of a code fragment printed in a paper.
- A [machine-readable](../../glossary/m.md#machine-readable) metadata file (CodeMeta JSON-LD or a citation file) can sit at the repository root.
- Only publicly available code is harvested.

## When upstream sources vanish

- A pinned environment cannot be re-deployed years later if upstream source code has gone [Courtès et al. 2024](../../sources/s/source-code-archiving-reproducible-deployment_courtes_2024.md).
  - A functional deployment tool was connected to the universal source archive, so each package source, identified by its hash, can be fetched from the archive.
  - The paper measures [link rot](../../glossary/l.md#link-rot): 96.4 % of package sources were still available unchanged upstream after one year, and 91.5 % after five years.
- Two mismatches had to be bridged:
  - the deployment tool hashes a normalised file tree or the exact compressed archive, while the archive uses version-control tree hashes and stores unpacked content;
  - compressed archives are "disassembled" into stored content plus a small description from which the exact file is rebuilt bit for bit.
- 97.3 % of 41 521 tested compressed source archives could be rebuilt bit-identically.
- Some archive formats are not handled, and sources outside version control cannot be submitted on demand.
- The same idea, a hash in the package definition naming the source, underlies [Build environments, package managers and containers](build-environments-and-containers.md).

## Version identifiers in FAIR software

- The [FAIR principles for research software](../../glossary/f.md#fair-principles-for-research-software) ask for identifiers at several levels of granularity and for each version [Barker et al. 2022](../../sources/f/fair-principles-research-software_barker_2022.md); see [FAIR principles for data, software and measurements](fair-for-data-and-software.md).
- Tracing a result to the exact revision that produced it is also one of the properties of a reproducible program [Benureau & Rougier 2018](../../sources/r/rerun-repeat-reproduce-reuse-replicate_benureau_2018.md).

## Gaps and open questions

- A 2016 paper on software citation principles was blocked.
- Tooling for the source archive was named but not surveyed.
- How intrinsic identifiers (SWHIDs, content hashes, store paths) and extrinsic ones (DOIs, contextual qualifiers) are combined in one record is open; identifiers in [quality infrastructure](../../glossary/q.md#quality-infrastructure) are on [Identifiers for instruments, artefacts and documents](../digital-quality-infrastructure/identifiers-for-instruments-and-documents.md).

## See also

- [Build environments, package managers and containers](build-environments-and-containers.md) — environments that depend on available sources.
- [Software supply-chain attestation](supply-chain-attestation.md) — hashes and signatures over build steps.
- [Preservation metadata, packaging and fixity](preservation-metadata-packaging-and-fixity.md) — content-addressed storage of digital objects.
- [FAIR principles for data, software and measurements](fair-for-data-and-software.md) — FAIR principles for software.

## Sources

- [Barker et al. 2022](../../sources/f/fair-principles-research-software_barker_2022.md) — Introducing the FAIR Principles for research software
- [Benureau & Rougier 2018](../../sources/r/rerun-repeat-reproduce-reuse-replicate_benureau_2018.md) — Re-run, Repeat, Reproduce, Reuse, Replicate: Transforming Code into Scientific Contributions
- [Courtès et al. 2024](../../sources/s/source-code-archiving-reproducible-deployment_courtes_2024.md) — Source Code Archiving to the Rescue of Reproducible Deployment
- [Di Cosmo & Zacchiroli 2017](../../sources/s/software-heritage-why-how_dicosmo_2017.md) — Software Heritage: Why and How to Preserve Software Source Code
- [Di Cosmo 2020](../../sources/a/archiving-referencing-source-code-swh_dicosmo_2020.md) — Archiving and Referencing Source Code with Software Heritage
- [Di Cosmo et al. 2018](../../sources/i/identifiers-software-source-preservation_dicosmo_2018.md) — Identifiers for Digital Objects: the Case of Software Source Code Preservation
- [SWHID.org 2025](../../sources/s/swhid-specification-v12_swhid_2025.md) — SoftWare Hash IDentifier (SWHID) Specification, version 1.2 (Publicly Available Specification used as the starting point of ISO/IEC 18670:2025)

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Software source archival and identifiers", open questions, terminology); L2 "Software source archival and identifiers" and the snowball additions
- [areas/T11/digest.md](../../../areas/T11/digest.md) — leads (source-archive tooling deferred)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.8

<!-- referenced-by:start -->
## Referenced by

- [Build environments, package managers and containers](build-environments-and-containers.md)
- [FAIR principles for data, software and measurements](fair-for-data-and-software.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: S](../../glossary/s.md)
- [Identifiers for instruments, artefacts and documents](../digital-quality-infrastructure/identifiers-for-instruments-and-documents.md)
- [Licence landscape of the open-source tools](../../threads/licence-landscape.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Repeatability, reproducibility and replicability](reproducibility-terminology.md)
- [Reproducibility and archival](README.md)
- [Reproducible builds](reproducible-builds.md)
- [Software supply-chain attestation](supply-chain-attestation.md)
<!-- referenced-by:end -->
