[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Accepting a re-run

# Accepting a re-run

When an inspection is computed again on new hardware or with updated software, the result may differ in the last bits, and someone must decide whether it still counts as the same result.
The record shows four criteria in use in different communities, from bit-for-bit identity to statistical tests against the program's own numerical variability.

## In brief

- Four criteria are in use: bit-for-bit identity, accountable differences, graded equivalence, and statistical consistency with bounds from numerical variability.
- A climate model is expected to be bit-for-bit identical only on the same machine and processor count with the same version and parameters.
- An [ensemble consistency test](../../glossary/s.md#statistical-consistency-test) accepts a changed set-up if a few new runs fall inside the spread of slightly perturbed runs.
- A short nine-step version of that test is about 70 times cheaper; builds with FMA or AVX2 enabled failed it.
- A voxel-wise results stability test accepts a new result within the numerical variability of the reference version, sampled by [random rounding](../../glossary/m.md#monte-carlo-arithmetic).
- The record does not say which criterion a repeated CT inspection should meet.

## Four criteria

- Bit-for-bit identity: the [bitwise reproducibility](../../glossary/b.md#bitwise-reproducibility) of [Reproducible builds](reproducible-builds.md), or of reproducible arithmetic on [Floating-point results across platforms](floating-point-reproducibility.md).
- Accountable differences: every difference has an identified, explainable origin [Pöll & Roland 2021](../../sources/a/aosp-system-image-reproducibility_poll_2021.md).
- Graded equivalence: four levels from identical bytes to semantic similarity [Dietrich et al. 2025](../../sources/l/levels-binary-equivalence_dietrich_2025.md).
- Statistical consistency: the new result lies inside bounds set by the numerical variability of the system [Baker et al. 2015](../../sources/e/ensemble-consistency-test-cesm_baker_2015.md) [Milroy et al. 2018](../../sources/u/ultra-fast-consistency-testing_milroy_2018.md) [Chatelain et al. 2024](../../sources/n/numerical-variability-stability-tests_chatelain_2024.md).
- The digest records all four in use in different communities; the first three are described on [Reproducible builds](reproducible-builds.md), the last below.

## Ensemble consistency tests

- In a climate model, new compilers, optimisation flags, libraries, hardware or code changes break bit-for-bit identity, so "same result" was redefined statistically [Baker et al. 2015](../../sources/e/ensemble-consistency-test-cesm_baker_2015.md).
  - An ensemble of runs differs only by tiny initial perturbations, of order 1e-14 in one initial field, to capture the system's natural variability.
  - Many output variables are reduced by principal component analysis.
  - A few new runs pass if they fall within the ensemble distribution, at a controlled false-positive rate.
  - The test used an ensemble of 151 runs; it detected introduced errors and environment-related changes.
  - It is specific to the variables, ensemble and run length chosen, and does not locate the cause of a failure.
- A later version compares global means after nine time steps against an "accepted" ensemble built from perturbations and runs with several compilers [Milroy et al. 2018](../../sources/u/ultra-fast-consistency-testing_milroy_2018.md).
  - New runs are projected into the ensemble's principal components; scores outside a confidence band are counted across three runs.
  - It detected small changes the yearly test could miss and is about 70 times cheaper to run.
  - Different compilers, builds without optimisation or threading, and other machines passed.
  - Enabling FMA or AVX2 on two machines failed, with failure rates of 77.2 % and 92.2 % in the exhaustive test; the same machines with these features disabled passed.
  - The chosen false-positive rate was 0.5 %.
  - The ensemble needs the right spread: too much hides bugs, too little makes the test over-strict.

## Results stability tests

- A test for long-term [reproducibility](../../glossary/r.md#reproducibility) accepts a new result if it lies within bounds estimated from the numerical variability of the reference version itself [Chatelain et al. 2024](../../sources/n/numerical-variability-stability-tests_chatelain_2024.md).
  - Reference variability is sampled by random rounding of maths-library results, a form of [Monte Carlo arithmetic](../../glossary/m.md#monte-carlo-arithmetic) at full double precision, and by varying the [random seed](../../glossary/r.md#random-seed).
  - Each voxel of a test image is compared with the perturbed reference mean and standard deviation by a z-test, corrected for about a million comparisons.
  - Numerical stability is summarised as the number of significant bits per voxel; the mean ranged from 2.5 to 8.5 bits per subject in the study.
  - The test rejected results from different subjects and caught subtle algorithm changes between releases, while accepting numerical variation within the reference version.
- The application was an MRI pre-processing pipeline; the authors state that the construction is generic and applies to voxel images.
- Its assumptions: normally distributed, independent voxel values, spatial smoothing, a chosen confidence level; perturbing only the maths library may under-sample variability.
- Random rounding was also used as a proxy for hardware perturbation in a CPU study, where hardware, software and numerical variability had similar sizes [Vila et al. 2024](../../sources/h/hardware-variability-docker-guix_vila_2024.md).

## Bitwise identity as a development tool

- In one climate-model project, bitwise reproducibility was enforced on fixed inputs while code was developed, then relaxed once the code was stable [Pouchard et al. 2019](../../sources/w/workflow-reproducibility-extreme-scales_pouchard_2019.md).
- A stored low-resolution run was regenerated from harvested [provenance](../../glossary/p.md#provenance) and reproduced bit for bit on the same machine.
- A higher-resolution case showed that directory-structure information had not been captured.

## Bearing on measurement uncertainty

- A metrology view treats re-obtaining the same result as one indicator of confidence inside a fuller analysis of [uncertainty](../../glossary/u.md#uncertainty) sources [Plant & Hanisch 2018](../../sources/r/reproducibility-metrology-perspective_plant_2018.md).
- The research overview lists numerical variability beside [measurement uncertainty](../../glossary/m.md#measurement-uncertainty) as a separate sense of "uncertainty", and as a contributor for [stage Q (uncertainty)](../../stages/Q-uncertainty.md) [overviews/P0.md](../../../overviews/P0.md).
- How a numerical-variability bound would enter a CT [uncertainty budget](../../glossary/u.md#uncertainty-budget) is not addressed in the record.

## Gaps and open questions

- Which criterion applies to a re-run inspection: bit-for-bit identity, accountable differences, graded equivalence or statistical consistency.
- Whether hardware-dependent variation (FMA and AVX2, GPU model, auto-tuned primitives) is to be pinned, emulated, removed by reproducible arithmetic, or bounded statistically.
- A 2016 study on composing ensembles from several compilers was not read.
- No source applies these tests to CT volumes or dimensional results.

## See also

- [Reproducible builds](reproducible-builds.md) — accountable builds and graded equivalence in detail.
- [Floating-point results across platforms](floating-point-reproducibility.md) — where the numerical differences come from.
- [Reconstruction uncertainty and reproducibility](../../stages/reconstruction-uncertainty-and-reproducibility.md) — the same question at the reconstruction stage.
- [Uncertainty (stage Q)](../../stages/Q-uncertainty.md) — the uncertainty stage.

## Sources

- [Baker et al. 2015](../../sources/e/ensemble-consistency-test-cesm_baker_2015.md) — A new ensemble-based consistency test for the Community Earth System Model (pyCECT v1.0)
- [Chatelain et al. 2024](../../sources/n/numerical-variability-stability-tests_chatelain_2024.md) — A Numerical Variability Approach to Results Stability Tests and Its Application to Neuroimaging
- [Dietrich et al. 2025](../../sources/l/levels-binary-equivalence_dietrich_2025.md) — Levels of Binary Equivalence for the Comparison of Binaries from Alternative Builds
- [Milroy et al. 2018](../../sources/u/ultra-fast-consistency-testing_milroy_2018.md) — Nine time steps: ultra-fast statistical consistency testing of the Community Earth System Model (pyCECT v3.0)
- [Plant & Hanisch 2018](../../sources/r/reproducibility-metrology-perspective_plant_2018.md) — Reproducibility and Replicability in Science, A Metrology Perspective
- [Pouchard et al. 2019](../../sources/w/workflow-reproducibility-extreme-scales_pouchard_2019.md) — Computational reproducibility of scientific workflows at extreme scales
- [Pöll & Roland 2021](../../sources/a/aosp-system-image-reproducibility_poll_2021.md) — Analyzing the Reproducibility of System Image Builds from the Android Open Source Project
- [Vila et al. 2024](../../sources/h/hardware-variability-docker-guix_vila_2024.md) — The Impact of Hardware Variability on Applications Packaged with Docker and Guix: a Case Study in Neuroimaging

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topics "Numerical reproducibility" and "Reproducible builds", open questions, terminology); L2 "Numerical reproducibility across platforms" and "Numerical reproducibility and statistical acceptance"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11 (open questions); § 3.1; § 3.9; § 4 block T01; § 5.1 block T09; § 6.2 "Uncertainty"

<!-- referenced-by:start -->
## Referenced by

- [Floating-point results across platforms](floating-point-reproducibility.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: U](../../glossary/u.md)
- [Non-determinism in GPUs and learned components](gpu-and-machine-learning-non-determinism.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Reconstruction uncertainty and reproducibility](../../stages/reconstruction-uncertainty-and-reproducibility.md)
- [Repeatability, reproducibility and replicability](reproducibility-terminology.md)
- [Reproducibility and archival](README.md)
- [Reproducible builds](reproducible-builds.md)
- [Topics](../README.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
