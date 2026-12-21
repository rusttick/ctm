[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Build environments, package managers and containers

# Build environments, package managers and containers

To rebuild or re-run a program years later, every component around it (compilers, libraries, system tools, at exact versions) must be obtainable again.
This page covers the functional package model, lock files and [pinning](../../glossary/p.md#pinning), what studies found when environments and container images were rebuilt, and the constraints seen in the recorded CT tools.

## In brief

- A [build environment](../../glossary/b.md#build-environment) is every component and variable, at exact versions, needed to build; it is reproducible "in space" on another machine and "in time" if that does not decay.
- A [functional package manager](../../glossary/f.md#functional-package-manager) names each component by a [hash](../../glossary/h.md#hash) of all its build inputs and deploys complete closures.
- Environments of about 7 million packages from 200 historical revisions were reproduced (99.99 % as stated).
- Rebuilding 5298 historical [container image](../../glossary/c.md#container-image) builds gave no image with its original hash; 0.3 % had the same files.
- The same source packaged once as a container and once with a functional package manager gave different numerical results for most inputs.
- Pinning trades [reproducibility](../../glossary/r.md#reproducibility) against taking security updates.
- Among the recorded CT tools, [lock files](../../glossary/l.md#lock-file) are rare; most have only release tags and version ranges.

## What a build environment is

- A build environment holds all components and variables, with exact versions, needed to build a piece of software [Malka et al. 2024](../../sources/b/build-environments-space-time_malka_2024.md).
  - It is reproducible in space if the same environment can be obtained on another machine, and in time if that property does not decay.
  - This is separate from bit-for-bit reproducibility of the build outputs, which is on [Reproducible builds](reproducible-builds.md).
- The paper contrasts lock files, which fix the versions of one project's dependencies, with pinning of the whole stack.
- Remaining failures came from "sandbox leakage", where build scripts saw the kernel or operating-system version, and from upstream sources that were no longer available.

## The functional deployment model

- A thesis of 2006 sets out the model used by the package managers studied here [Dolstra 2006](../../sources/f/functional-software-deployment-model_dolstra_2006.md).
  - Components live in a store under paths that embed a cryptographic hash of all build inputs, so versions coexist.
  - A component is deployed with its closure, everything it references, to rule out missing dependencies.
  - Pre-built binaries ("substitutes") are a transparent optimisation of building from source.
- The thesis formalises two store models:
  - the extensional model, where the path is a hash of the build inputs;
  - the intensional model, a [content-addressed](../../glossary/c.md#content-addressing) store where the path is a hash of the output, which lets a store be shared securely.
- It notes that a build may still yield different outputs, for example through timestamps, so outputs form an equivalence class whose membership cannot in general be tested.
- A later paper extends the model to a whole operating system built from one declarative specification [Dolstra et al. 2010](../../sources/n/nixos-purely-functional-distribution_dolstra_2010.md).
  - A configuration can be reproduced on another machine, upgraded atomically and rolled back.
  - Mutable run-time state such as logs stays outside the model, and the operating system cannot enforce build purity.
  - One hardware-specific graphics library had to be chosen at run time rather than fixed at build time.

## Results at scale

- Using the functional model as test case, environments were reproduced for about 7 million packages from 200 historical revisions, 99.99 % as stated [Malka et al. 2024](../../sources/b/build-environments-space-time_malka_2024.md).
- 99.94 % of about 14 000 packages from a six-year-old revision were rebuilt, not necessarily bit-identical.
- A follow-up compared about 709 000 rebuilt packages bitwise with the historical builds; its rates are on [Reproducible builds](reproducible-builds.md) [Malka et al. 2025](../../sources/f/functional-package-reproducible-scale_malka_2025.md).

## Containers

- A container image is a layered file-system snapshot built from a recipe file; a study tested the claim that such recipes make environments reproducible [Malka et al. 2026](../../sources/d/docker-not-reproducibility_malka_2026.md).
- From the literature it collected the recommended practices:
  - pin base images by digest rather than by a mutable tag;
  - pin package versions;
  - avoid network fetches during the build;
  - fix the build timestamp.
- It rebuilt 5298 historical image builds from 2023 continuous-integration logs. About 72 % of jobs still rebuilt less than two years later.
- Of 1537 comparable images:
  - 72.6 % were rebuildable and 37.3 % had the same package set;
  - 26.4 % had the same major versions, 17.6 % the same major and minor versions, and 4.6 % the same exact versions;
  - 0.3 % had the same files, and none matched its original image hash.
- The authors conclude that no tested definition is guaranteed and no set of recipe rules reliably gives reproducible images.
- They note a trade-off between pinning and taking security updates.
- A neuroimaging registration step was packaged once as a container image and once with a functional package manager [Vila et al. 2024](../../sources/h/hardware-variability-docker-guix_vila_2024.md).
  - The two packagings of the same source version gave different results for most inputs, because compiler, maths-library and linear-algebra versions differed.
  - The authors contrast a container image, an opaque record of a build, with a fully declared build environment.
  - Effects of the processor on the same packaged program are on [Floating-point results across platforms](floating-point-reproducibility.md).

## Source availability

- A pinned environment cannot be rebuilt if upstream source code has vanished [Courtès et al. 2024](../../sources/s/source-code-archiving-reproducible-deployment_courtes_2024.md).
  - 96.4 % of package sources were still available unchanged upstream after one year, and 91.5 % after five years.
  - Fetching missing sources from a universal source archive by their hash is on [Archiving and identifying source code](software-source-archival.md).

## Constraints seen in the recorded CT tools

- Lock files found in the cloned repositories: [PoreSpy](../../software/porespy.md) (a uv lock file), [nnU-Net](../../software/nnu-net.md) (version bounds) and [CIL](../../software/cil.md) (conda environment files).
- Most other imaging tools carry only release tags and version ranges.
- On the geometry side, [GEMIMEG tool](../../software/gemimeg-tool.md) has lock files; most others have tags only.
- The [NIST STEP File Analyzer and Viewer](../../software/nist-step-file-analyzer-and-viewer.md) uses a version-locked wrapper (freewrap 6.51); its repository has no licence file.
- Packaging channels differ: PyPI, conda-forge and project conda channels ([ASTRA Toolbox](../../software/astra-toolbox.md), [CIL](../../software/cil.md)); [TIGRE](../../software/tigre.md) is not on PyPI, as its README states.
- Source availability varies:
  - [gVXR](../../software/gvxr.md) source is on a host whose robots rules disallow code browsing, though PyPI wheels exist;
  - [spektr 3.0](../../software/spektr-3.0.md) has no licence;
  - [CGAL](../../software/cgal.md) is distributed mainly as release tarballs.
- Tools with older last activity: [msdnet](../../software/msdnet.md) and [noise2inverse](../../software/noise2inverse.md) (2021), spektr (2022), [mbircone](../../software/mbircone.md) (2024), [tomopy](../../software/tomopy.md) (2025-10) and the [CTSimU toolbox](../../software/ctsimu-toolbox.md) (2025-06).
- Some geometry-side tools are unmaintained or have moved into other projects.
- Tools whose numerical results depend on the GPU are listed on [Non-determinism in GPUs and learned components](gpu-and-machine-learning-non-determinism.md).
- The project aims for version locking and repeatable builds of every component, and asks that cases where this is impossible be noted, not treated as blockers [PROJECT.md](../../../PROJECT.md).

## Gaps and open questions

- No source in the record studies build environments of CT or metrology software.
- Whether to pin, to rebuild from declared inputs or to keep images is not settled by the record; the sources show the trade-offs only.
- Package-manager and container tools themselves were not surveyed.

## See also

- [Reproducible builds](reproducible-builds.md) — identical outputs from the same inputs.
- [Archiving and identifying source code](software-source-archival.md) — keeping the sources a pinned environment needs.
- [Migration, emulation and virtualisation](migration-and-emulation.md) — keeping old software runnable by emulation or virtual machines.
- [Open-source software](../../software/README.md) — the recorded open-source tools with their licences.

## Sources

- [ASTRA Toolbox](../../software/astra-toolbox.md)
- [CGAL](../../software/cgal.md)
- [CIL](../../software/cil.md)
- [Courtès et al. 2024](../../sources/s/source-code-archiving-reproducible-deployment_courtes_2024.md) — Source Code Archiving to the Rescue of Reproducible Deployment
- [CTSimU toolbox](../../software/ctsimu-toolbox.md)
- [Dolstra 2006](../../sources/f/functional-software-deployment-model_dolstra_2006.md) — The Purely Functional Software Deployment Model
- [Dolstra et al. 2010](../../sources/n/nixos-purely-functional-distribution_dolstra_2010.md) — NixOS: A purely functional Linux distribution
- [GEMIMEG tool](../../software/gemimeg-tool.md)
- [gVXR](../../software/gvxr.md)
- [Malka et al. 2024](../../sources/b/build-environments-space-time_malka_2024.md) — Reproducibility of Build Environments through Space and Time
- [Malka et al. 2025](../../sources/f/functional-package-reproducible-scale_malka_2025.md) — Does Functional Package Management Enable Reproducible Builds at Scale? Yes
- [Malka et al. 2026](../../sources/d/docker-not-reproducibility_malka_2026.md) — Docker Does Not Guarantee Reproducibility
- [mbircone](../../software/mbircone.md)
- [msdnet](../../software/msdnet.md)
- [NIST STEP File Analyzer and Viewer](../../software/nist-step-file-analyzer-and-viewer.md)
- [nnU-Net](../../software/nnu-net.md)
- [noise2inverse](../../software/noise2inverse.md)
- [PoreSpy](../../software/porespy.md)
- [spektr 3.0](../../software/spektr-3.0.md)
- [TIGRE](../../software/tigre.md)
- [tomopy](../../software/tomopy.md)
- [Vila et al. 2024](../../sources/h/hardware-variability-docker-guix_vila_2024.md) — The Impact of Hardware Variability on Applications Packaged with Docker and Guix: a Case Study in Neuroimaging

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Reproducible builds and supply chain", terminology); L2 "Reproducible builds and build environments" and its snowball additions (containers)
- [areas/T10/digest.md](../../../areas/T10/digest.md) — "Reproducibility constraints seen"
- [areas/T11/digest.md](../../../areas/T11/digest.md) — "Constraints seen"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 4 blocks T10 and T11
- [PROJECT.md](../../../PROJECT.md) — "Software, licensing, reproducibility"

<!-- referenced-by:start -->
## Referenced by

- [Archiving and identifying source code](software-source-archival.md)
- [Floating-point results across platforms](floating-point-reproducibility.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: P](../../glossary/p.md)
- [Licence landscape of the open-source tools](../../threads/licence-landscape.md)
- [Migration, emulation and virtualisation](migration-and-emulation.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Repeatability, reproducibility and replicability](reproducibility-terminology.md)
- [Reproducibility and archival](README.md)
- [Reproducible builds](reproducible-builds.md)
<!-- referenced-by:end -->
