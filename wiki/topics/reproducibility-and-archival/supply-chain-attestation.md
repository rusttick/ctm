[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Software supply-chain attestation

# Software supply-chain attestation

An attestation is a signed statement about how a software artefact was made: which steps ran, who ran them and from which inputs.
For an inspection pipeline built from many open-source parts, such statements are one way to show later which program produced a result and that nobody altered it on the way.

## In brief

- in-toto models a software supply chain as steps that each consume "materials" and produce "products", identified by [hashes](../../glossary/h.md#hash).
- A project owner signs a layout of required steps and parties; each party signs link [metadata](../../glossary/m.md#metadata) on what its step did.
- SLSA defines a [build provenance](../../glossary/b.md#build-provenance) record: which build platform produced which artefacts from which build definition.
- SLSA grades builds in levels L0 to L3; a reproducible rebuild is named as one acceptable way to produce trustworthy [provenance](../../glossary/p.md#provenance).
- A source-history scheme authenticates new commits against keys listed in the history itself and blocks downgrades.
- The record holds no source on [software bills of materials](../../glossary/s.md#software-bill-of-materials).

## The supply chain as signed steps

- in-toto treats a [software supply chain](../../glossary/s.md#supply-chain-attestation) as a set of steps [Torres-Arias et al. 2019](../../sources/i/in-toto-supply-chain-integrity_torresarias_2019.md):
  - each step consumes materials and produces products, both identified by cryptographic hashes, plus byproducts such as standard output and return value;
  - a signed layout states which steps must happen, which parties ("functionaries") with which keys may perform them, and how many must agree;
  - artefact rules state which files each step may create, modify or consume;
  - every party signs link metadata recording what its step actually did.
- A verifier receiving the product with its layout and links checks signatures, thresholds and the chaining of products to materials, and can run inspections on the delivered files.
- Security degrades gradually with key compromise rather than all at once.
- The authors' deployments could have addressed between 83 % and 100 % of 30 analysed historical supply-chain compromises.
- It cannot protect against a compromised layout key, and a step is only as well checked as its declared rules.
- [Reproducible builds](../../glossary/r.md#reproducible-build) fit in as several functionaries performing the same build step, with a threshold that must agree.

## Build provenance

- SLSA v1.2 defines a build-provenance record: an attestation that a build platform produced a set of artefacts by executing a stated build definition [SLSA v1.2](../../sources/s/slsa-build-provenance-v12_openssf_2025.md).
  - The build definition holds a parameterised template ("buildType"), external parameters that must be verified downstream, internal parameters, and resolved dependencies each with a URI and digest.
  - The run details hold the builder's identity, its dependencies and version, an invocation id, start and finish times and byproducts.
  - The record is a signed JSON statement bound to artefact digests, which a consumer checks against the expected build type and parameters.
- Build levels:
  - L1: provenance exists, possibly unsigned or incomplete; the specification states it is trivial to bypass or forge;
  - L2: provenance generated and signed by a hosted build platform;
  - L3: a hardened platform that isolates runs and keeps signing secrets away from user-defined steps.
- A reproducible rebuild is named as one acceptable way of producing trustworthy provenance; see [Reproducible builds](reproducible-builds.md).
- Communication with build caches and the control plane is not captured directly.
- SLSA uses the in-toto statement and attestation framework.

## Authenticating source history

- A functional distribution authenticates new revisions of its version-controlled source history [Courtès 2023](../../sources/s/secure-supply-chain-guix_courtes_2023.md):
  - commits must be signed by keys on an authorised list carried in the history itself, starting from a declared "introduction" commit;
  - an update must descend from the currently deployed revision, which blocks downgrade attacks.
- This had been in production for about two years when the paper was written.
- The threat model excludes a compromised authorised developer key and attacks on the cryptographic primitives.
- In the same model, store names derived from the hash of all inputs give end-to-end provenance, and pre-built binaries are signed stand-ins that anyone can rebuild and compare.

## How these fit together

- Reproducible builds, build provenance and source authentication answer different questions:
  - whether a binary matches its source (rebuild and compare);
  - who built it, how and from what (attestation);
  - whether the source itself is the authorised one (signed history).
- An interview study lists build provenance and verifiable builds beside reproducible builds as concepts practitioners use [Fourné et al. 2023](../../sources/r/reproducible-builds-flossing-teeth_fourne_2023.md).
- The in-toto entry raises, without answering, how its steps, materials and products map onto W3C PROV; see [Provenance models](provenance-models.md).
- Signing a measurement record, rather than software, is on [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md); certificate and signature formats are on [Signatures, seals and time stamps for quality documents](../digital-quality-infrastructure/signatures-seals-and-time-stamps.md).

## Open-source tools

- [in-toto](../../software/in-toto.md) (Apache-2.0) implements layouts, signed link metadata and verification in Python.
  - As recorded, it could give a tamper-evident record of pipeline steps and the files each consumed and produced; it is not designed for measurement records.
- Signing and time-stamping tools beyond in-toto metadata were not searched in depth.

## Gaps and open questions

- No source on software bills of materials was recorded.
- The SLSA source track and the update-framework work cited with in-toto were not read.
- How build attestations combine with [workflow provenance](../../glossary/w.md#workflow-provenance) and [preservation metadata](../../glossary/p.md#preservation-metadata) for one inspection run is open.

## See also

- [Reproducible builds](reproducible-builds.md) — independent rebuilds as evidence.
- [Provenance models](provenance-models.md) — the general provenance model.
- [Archiving and identifying source code](software-source-archival.md) — identifiers computed from source code.
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — integrity of measurement records.

## Sources

- [Courtès 2023](../../sources/s/secure-supply-chain-guix_courtes_2023.md) — Building a Secure Software Supply Chain with GNU Guix
- [Fourné et al. 2023](../../sources/r/reproducible-builds-flossing-teeth_fourne_2023.md) — It's like flossing your teeth: On the Importance and Challenges of Reproducible Builds for Software Supply Chain Security
- [in-toto](../../software/in-toto.md)
- [OpenSSF SLSA community 2025](../../sources/s/slsa-build-provenance-v12_openssf_2025.md) — Supply-chain Levels for Software Artifacts (SLSA) specification v1.2: "Build: Provenance" (predicate type https://slsa.dev/provenance/v1) and "Build: Track Basics" …
- [Torres-Arias et al. 2019](../../sources/i/in-toto-supply-chain-integrity_torresarias_2019.md) — in-toto: Providing farm-to-table guarantees for bits and bytes

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Reproducible builds and supply chain", terminology); snowball additions "Attestation and build provenance"
- [areas/T11/digest.md](../../../areas/T11/digest.md) — tool table (in-toto); "Not found as open code" (signing and time-stamping)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 4 block T11; § 5.1 blocks T10/T11

<!-- referenced-by:start -->
## Referenced by

- [Archiving and identifying source code](software-source-archival.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: S](../../glossary/s.md)
- [Provenance models](provenance-models.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Reproducibility and archival](README.md)
- [Reproducible builds](reproducible-builds.md)
<!-- referenced-by:end -->
