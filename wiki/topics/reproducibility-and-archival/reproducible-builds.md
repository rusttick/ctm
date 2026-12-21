[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Reproducible builds

# Reproducible builds

A build is reproducible when the same source code, with all its build inputs named, always yields bit-for-bit identical programs, so that anyone can rebuild and compare.
For an inspection that must be re-run years later, it is what ties the program that ran to source code that a person can read.

## In brief

- A [reproducible build](../../glossary/r.md#reproducible-build) gives bit-for-bit identical artefacts from a designated source version and dependencies, whatever machine builds it.
- Causes of failure are uncontrolled inputs, such as time, paths and locale, and [non-determinism](../../glossary/n.md#non-determinism) inside the build.
- Embedded build dates were about 15 % of failures in one large study; a shared timestamp variable removes them.
- Reported rates: about 95 % of more than 30 000 Debian packages; 69–91 % in a cross-ecosystem package collection over 2017–2023.
- Where identity is impossible, [accountable builds](../../glossary/a.md#accountable-build) explain every difference, and [levels of binary equivalence](../../glossary/l.md#levels-of-binary-equivalence) grade weaker matches.
- A reproducible build of a compromised compiler reproduces the compromise; [bootstrappable builds](../../glossary/b.md#bootstrappable-build) reduce the opaque binary seed.
- Practitioners value reproducible builds as a quality signal; workload and missing buy-in hold them back.

## Definition

- Once the source version and all build dependencies are designated, every build yields bit-for-bit identical artefacts, regardless of the build environment [Lamb & Zacchiroli 2022](../../sources/r/reproducible-builds-supply-chains_lamb_2022.md).
- Independent builders can then compare [checksums](../../glossary/c.md#checksum) of the artefacts, possibly by consensus, to establish trust in binaries.
- An interview study states it with three inputs: the same source code, [build environment](../../glossary/b.md#build-environment) and build instructions let any party recreate identical copies of all specified artefacts [Fourné et al. 2023](../../sources/r/reproducible-builds-flossing-teeth_fourne_2023.md).
- A large study separates "rebuildable" (the build succeeds) from "bitwise reproducible" (the output is identical) [Malka et al. 2025](../../sources/f/functional-package-reproducible-scale_malka_2025.md).

## Why builds differ

- Uncontrolled build inputs: time, environment variables, build path, locale and user [Lamb & Zacchiroli 2022](../../sources/r/reproducible-builds-supply-chains_lamb_2022.md).
- Non-determinism in the build: hash-table iteration order, file-system ordering, randomness, uninitialised memory and parallelism.
- Remedies in use: a fixed reference timestamp, path-prefix maps, sorted iteration and normalised archive [metadata](../../glossary/m.md#metadata).
- [Reproducibility](../../glossary/r.md#reproducibility) testing also surfaced ordinary quality bugs and, in one case, a build-time secret shared by all users.
- A compressed-file header can carry a modification time and the original file name, one way an archive step brings non-determinism into a build [Library of Congress: GZIP](../../sources/l/loc-gzip-format-description_loc.md).

## Embedded timestamps

- The SOURCE_DATE_EPOCH specification defines one environment variable that passes a build timestamp to all build steps [SOURCE_DATE_EPOCH specification](../../sources/s/source-date-epoch-spec_reproduciblebuilds_2017.md).
  - The value is an integer UNIX time, deterministic given the source, normally the last modification of the source including packaging changes.
  - Build steps must use it instead of the current time and must clamp other timestamps so that none is later.
  - Formatting for a locale or time zone is left to run time.
- About 15 % of the failures in a study of 709 000 rebuilt packages were attributed to embedded build dates [Malka et al. 2025](../../sources/f/functional-package-reproducible-scale_malka_2025.md).
- An early experiment built 485 derivations twice on two machines [Dolstra et al. 2010](../../sources/n/nixos-purely-functional-distribution_dolstra_2010.md):
  - 3.4 % of regular files differed in content, 0.4 % after [filtering](../../glossary/f.md#filtering) file types known to carry timestamps, and 0.03 % in size;
  - differences came mostly from timestamps and host names, and none was observed to change behaviour.

## How often builds are reproducible

- Debian reached about 95 % reproducible packages out of more than 30 000, as stated for 2021 [Lamb & Zacchiroli 2022](../../sources/r/reproducible-builds-supply-chains_lamb_2022.md).
- About 709 000 packages were rebuilt from historical snapshots of a cross-ecosystem package collection, 2017–2023, and compared bitwise [Malka et al. 2025](../../sources/f/functional-package-reproducible-scale_malka_2025.md):
  - [bitwise reproducibility](../../glossary/b.md#bitwise-reproducibility) was 69–91 % across the period, with an upward trend;
  - rebuildability was above 99 %;
  - rates differed by language ecosystem, one stagnating around 60 %.
  - The rebuilds ran on different hardware from the historical builds.

## When identity is out of reach

- Some artefacts cannot be identical by design, for example when they carry signatures made with keys that a re-builder must not have [Pöll & Roland 2021](../../sources/a/aosp-system-image-reproducibility_poll_2021.md).
- Two builds are accountable when every difference between them has an identified, explainable origin; an unexplained difference breaks accountability.
  - The authors rebuild, normalise [container formats](../../glossary/c.md#container-format) and noise, compare, and classify differences such as signatures, certificates and renamed packages.
  - A simple weighted change score, which they call trivial, tracks reproducibility over time.
  - The operating-system images studied were neither fully reproducible nor fully accountable at the time.
- Another paper grades equivalence of binaries from alternative builds in four levels, modelled on code-clone types [Dietrich et al. 2025](../../sources/l/levels-binary-equivalence_dietrich_2025.md):
  - level 1, identical bytes;
  - level 2, differences only in non-semantic bytes or an isomorphic reordering;
  - level 3, equivalent instruction sequences after a normalising mapping;
  - level 4, semantic similarity by statistical or learned measures, without transitivity or [provenance](../../glossary/p.md#provenance).
- In 14 156 pairs of independently built Java archives, 26.49 % differed in at least one class file; under the proposed relations the share fell to 13.65 % in some configurations.
- The authors argue a trade-off: agreement between very different build environments is stronger evidence, but can usually be shown only at a weaker level.
- The same graded idea, statistical acceptance in place of identity, is used for numerical results; see [Accepting a re-run](accepting-a-re-run.md).

## Trusting the toolchain

- Reproducibility leaves residual trust in the binaries of the toolchain; bootstrappable builds address it, with a minimal binary seed reported as about 6 KB [Lamb & Zacchiroli 2022](../../sources/r/reproducible-builds-supply-chains_lamb_2022.md).
- A reproducible build of a compromised toolchain reproduces the compromise [Courtès 2023](../../sources/s/secure-supply-chain-guix_courtes_2023.md).
  - One distribution reduced the opaque binary seed at the root of its dependency graph from about 250 MiB to a program of a few hundred bytes.
  - This "full-source [bootstrap](../../glossary/b.md#bootstrap)" was reported as reached in 2022.
- In that model, pre-built binaries are accepted only as signed stand-ins for a local build, and anyone can check them by rebuilding and comparing bit for bit.
- The classic paper on the trusting-trust problem (Thompson 1984) is named in the record but was blocked.

## Adoption

- An interview study of 24 experts from the reproducible-builds community asked why projects adopt reproducible builds or not [Fourné et al. 2023](../../sources/r/reproducible-builds-flossing-teeth_fourne_2023.md).
  - Motivations: a quality indicator, security, and more efficient caching of build artefacts.
  - Hindrances: workload, missing organisational buy-in, communication with upstream projects, and a view that full reproducibility is only theoretical.
  - The interviewees came from one community and selected themselves.
- The papers name comparison and test tools used by the community; the research did not survey build tools.

## Gaps and open questions

- A 2024 taxonomy of causes of unreproducible builds (Bajaj et al.) is paywalled and was not read.
- The record holds no study of reproducible builds of CT or metrology software.
- Which criterion a re-run inspection should meet, bit-for-bit or a relaxed one, is open; see [Accepting a re-run](accepting-a-re-run.md).

## See also

- [Build environments, package managers and containers](build-environments-and-containers.md) — obtaining the same environment again.
- [Software supply-chain attestation](supply-chain-attestation.md) — signed statements about how a build was made.
- [Archiving and identifying source code](software-source-archival.md) — keeping the source that a reproducible build starts from.
- [Repeatability, reproducibility and replicability](reproducibility-terminology.md) — the other senses of "reproducible".

## Sources

- [Courtès 2023](../../sources/s/secure-supply-chain-guix_courtes_2023.md) — Building a Secure Software Supply Chain with GNU Guix
- [Dietrich et al. 2025](../../sources/l/levels-binary-equivalence_dietrich_2025.md) — Levels of Binary Equivalence for the Comparison of Binaries from Alternative Builds
- [Dolstra et al. 2010](../../sources/n/nixos-purely-functional-distribution_dolstra_2010.md) — NixOS: A purely functional Linux distribution
- [Fourné et al. 2023](../../sources/r/reproducible-builds-flossing-teeth_fourne_2023.md) — It's like flossing your teeth: On the Importance and Challenges of Reproducible Builds for Software Supply Chain Security
- [Lamb & Luo 2017](../../sources/s/source-date-epoch-spec_reproduciblebuilds_2017.md) — SOURCE_DATE_EPOCH specification, revision 1.1 (27 November 2017; revision 1.0 of 1 September 2015)
- [Lamb & Zacchiroli 2022](../../sources/r/reproducible-builds-supply-chains_lamb_2022.md) — Reproducible Builds: Increasing the Integrity of Software Supply Chains
- [Library of Congress 2024b](../../sources/l/loc-gzip-format-description_loc.md) — GZIP (format description fdd000599, last significant update 2024-01-30, draft status preliminary)
- [Malka et al. 2025](../../sources/f/functional-package-reproducible-scale_malka_2025.md) — Does Functional Package Management Enable Reproducible Builds at Scale? Yes
- [Pöll & Roland 2021](../../sources/a/aosp-system-image-reproducibility_poll_2021.md) — Analyzing the Reproducibility of System Image Builds from the Android Open Source Project

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Reproducible builds and supply chain", open questions, gaps, terminology); L2 "Reproducible builds and build environments" and its snowball additions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.9

<!-- referenced-by:start -->
## Referenced by

- [Accepting a re-run](accepting-a-re-run.md)
- [Build environments, package managers and containers](build-environments-and-containers.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: R](../../glossary/r.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Repeatability, reproducibility and replicability](reproducibility-terminology.md)
- [Reproducibility and archival](README.md)
- [Software supply-chain attestation](supply-chain-attestation.md)
<!-- referenced-by:end -->
