[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Floating-point results across platforms

# Floating-point results across platforms

The same source code can give slightly different numbers on another processor, compiler, library version or graphics card, because [floating-point arithmetic](../../glossary/f.md#floating-point-arithmetic) rounds after each step and the order of steps is not fixed.
This page lists where such differences come from, what they did to imaging pipelines, and the methods that make arithmetic give identical bits everywhere.

## In brief

- Floating-point addition is not associative, so the order of a parallel sum (thread count, vector width, GPU or CPU) changes the result.
- Below the source code, results depend on extended precision, [fused multiply-add](../../glossary/f.md#fused-multiply-add) contraction, compiler choices and maths libraries that are not [correctly rounded](../../glossary/c.md#correct-rounding).
- The IEEE 754 standard fixes the results of the operations it specifies from inputs, order and formats; the record holds it from its public page.
- A changed system maths library altered neuroimaging results across operating systems; differences grew in long pipelines.
- Across nine CPU models, FMA with AVX2 changed registration results; the same executable on equivalent processors gave identical bits.
- [Reproducible summation](../../glossary/r.md#reproducible-summation) and correctly rounded inner products give bit-identical sums and solver results on CPUs and GPUs, at a cost of up to tens of times the run time.

## Why the same code gives different numbers

- Floating-point addition is not associative, so the reduction order, set by thread count, vector width or GPU against CPU, changes the result [Collange et al. 2015](../../sources/n/numerical-reproducibility-parallel-reduction_collange_2015.md).
- Heterogeneous platforms may also differ in intermediate precision and in the operators they provide.
- The actual meaning of floating-point code depends on factors below the source [Monniaux 2008](../../sources/f/floating-point-verification-pitfalls_monniaux_2008.md):
  - extended-precision registers on some architectures, and the double rounding they cause;
  - precision-control settings, and spilling of registers to memory;
  - contraction of a multiply and an add into one FMA;
  - compiler optimisation choices and non-compliance, and non-default rounding modes;
  - transcendental functions whose results differ between maths libraries;
  - decimal-to-binary conversion of literals and input, partly implementation-defined in C.
- A survey adds systems-level factors [Boldo et al. 2023](../../sources/f/floating-point-arithmetic-survey_boldo_2023.md):
  - the format of implicit intermediates is not fixed by the standard, so compiler choices such as a "preferred width" change results;
  - languages retreated from guaranteed [reproducibility](../../glossary/r.md#reproducibility) when hardware was non-compliant, making strict modes an opt-in;
  - correct rounding is unique and hence portable, while libraries that are not correctly rounded give implementation-dependent results;
  - vector and GPU maths libraries are limited to simpler, less accurate algorithms;
  - blocking of sums by core count, cache size, vector width or pipeline depth makes even matrix multiplication non-portable.

## The standard

- IEEE 754-2019 specifies binary and decimal floating-point formats, operations and exception handling, in hardware, software or both [IEEE 754-2019](../../sources/i/ieee-754-floating-point_ieee_2019.md).
  - Per the public IEEE page, results of the operations it specifies depend only on the input values, the sequence of operations and the destination formats.
  - That property is what platform-independent reproducibility rests on.
- The standard is paywalled; its clause on reproducible results, cited by the literature, was not read.
- ISO/IEC 60559:2020 is recorded as an identical international adoption.

## Measured effects in imaging pipelines

- The same open-source volumetric image-analysis packages were run on two Linux distributions with different C-library versions, and with static and dynamic builds [Glatard et al. 2015](../../sources/r/reproducibility-analyses-across-os_glatard_2015.md).
  - Seeds were fixed; outputs were compared by [checksums](../../glossary/c.md#checksum), then by overlap and local difference maps.
  - Differences were traced to the system maths library, whose single-precision functions change between versions.
  - Short pipelines were barely affected; differences accumulated in long ones.
  - Subcortical classification Dice coefficients were mostly above 0.9 across systems, with a minimum of 0.59; one fMRI analysis differed in about a third of subjects.
- The authors note the mechanism transfers to any multi-stage 3D image pipeline: [segmentation](../../glossary/s.md#segmentation), registration and thickness measures on volumes.
- A linear registration of brain images was run on nine CPU models from two vendors [Vila et al. 2024](../../sources/h/hardware-variability-docker-guix_vila_2024.md).
  - The same packaged executable gave bitwise-identical results on equivalent micro-architectures.
  - Differences across CPUs came from the vector instruction-set generation, FMA being available with AVX2.
  - Hardware-induced differences averaged 0.1 mm in translation (maximum 0.5 mm) and 0.02° in rotation (maximum 0.2°), on 148 input volumes.
  - Builds tuned for one architecture would not run on older CPU generations.
  - Hardware, software and numerical variability were of similar size and uncorrelated.

## Reproducible arithmetic

- One method computes the correctly rounded exact sum, which is unique and so bit-identical on every platform [Collange et al. 2015](../../sources/n/numerical-reproducibility-parallel-reduction_collange_2015.md).
  - It uses floating-point expansions as a fast filter and a long fixed-point "superaccumulator" for exact accumulation.
  - It reached reproducibility and correct rounding at no additional cost for large sums with a dynamic range up to about 90 orders of magnitude, tested on CPUs, a many-core co-processor and GPUs.
  - Overhead grows for small sums or very large dynamic range; only summation is covered.
- Another method pre-rounds inputs into fixed bins held in an "indexed" accumulator of a few floating-point words [Ahrens et al. 2016](../../sources/r/reproducible-summation-blas_ahrens_2016.md).
  - It defines reproducibility as bitwise identical results across runs of the same program, even with different hardware resources.
  - With a 6-word accumulator it needs about 7n additions for n summands; a 4096-element double-precision dot product was about 4 times slower than a tuned non-reproducible one.
  - It explicitly leaves out portability across compilers, flags, floating-point semantics and maths libraries.
  - Its reasons include debugging, redundant computations assumed identical, and contractual agreement between parties on a result.
- The survey gives the long accumulator for binary64 as 4288 bits, and describes the Demmel–Nguyen scheme for distributed reproducible reduction [Boldo et al. 2023](../../sources/f/floating-point-arithmetic-survey_boldo_2023.md).
- A conjugate-gradient solver was made bit-identical across two CPU and two GPU platforms [Mukunoki et al. 2021](../../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md).
  - In standard double precision, both the solution and the iteration count differed across platforms in most cases.
  - Each inner product was made correctly rounded by splitting operands into slices (the Ozaki scheme) whose products vendor libraries compute exactly.
  - Necessary details: stop the compiler re-associating expressions, use explicit intrinsics on the GPU, and write FMA explicitly.
  - The overhead was about 8–41 times on CPUs for the reported test matrices.

## Where this meets CT

- The research overview points reproducible arithmetic at [iterative reconstruction](../../glossary/i.md#iterative-reconstruction) ([stage D (reconstruction)](../../stages/D-reconstruction.md)); no tomography source on it was found [overviews/P0.md](../../../overviews/P0.md).
- Reconstruction tools with GPU-dependent results, and the stage view, are on [Reconstruction uncertainty and reproducibility](../../stages/reconstruction-uncertainty-and-reproducibility.md).
- When identical bits cannot be had, results may be accepted statistically; see [Accepting a re-run](accepting-a-re-run.md).

## Gaps and open questions

- Demmel and Nguyen's 2013 paper on fast reproducible summation is paywalled; the IEEE 754 clause on reproducibility was not read.
- [Monte Carlo arithmetic](../../glossary/m.md#monte-carlo-arithmetic) in its original 1997 definition was not read.
- GPU determinism at the hardware level, such as deterministic atomic operations, was not read.
- Whether hardware-dependent variation should be pinned, emulated, removed by reproducible arithmetic or bounded statistically is open.

## See also

- [Accepting a re-run](accepting-a-re-run.md) — tests that accept a result without identical bits.
- [Non-determinism in GPUs and learned components](gpu-and-machine-learning-non-determinism.md) — GPUs and learned components.
- [Reconstruction uncertainty and reproducibility](../../stages/reconstruction-uncertainty-and-reproducibility.md) — reproducibility at the reconstruction stage.
- [Build environments, package managers and containers](build-environments-and-containers.md) — library versions as a source of differences.

## Sources

- [Ahrens et al. 2016](../../sources/r/reproducible-summation-blas_ahrens_2016.md) — Efficient Reproducible Floating Point Summation and BLAS. Technical Report UCB/EECS-2016-121, EECS Department, University of California, Berkeley
- [Boldo et al. 2023](../../sources/f/floating-point-arithmetic-survey_boldo_2023.md) — Floating-point arithmetic
- [Collange et al. 2015](../../sources/n/numerical-reproducibility-parallel-reduction_collange_2015.md) — Numerical Reproducibility for the Parallel Reduction on Multi- and Many-Core Architectures
- [Glatard et al. 2015](../../sources/r/reproducibility-analyses-across-os_glatard_2015.md) — Reproducibility of neuroimaging analyses across operating systems
- [IEEE 754-2019](../../sources/i/ieee-754-floating-point_ieee_2019.md) — IEEE 754-2019 — IEEE Standard for Floating-Point Arithmetic
- [Monniaux 2008](../../sources/f/floating-point-verification-pitfalls_monniaux_2008.md) — The pitfalls of verifying floating-point computations
- [Mukunoki et al. 2021](../../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md) — Conjugate Gradient Solvers with High Accuracy and Bit-wise Reproducibility between CPU and GPU using Ozaki scheme
- [Vila et al. 2024](../../sources/h/hardware-variability-docker-guix_vila_2024.md) — The Impact of Hardware Variability on Applications Packaged with Docker and Guix: a Case Study in Neuroimaging

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Numerical reproducibility", open questions, gaps, terminology); L2 "Numerical reproducibility across platforms" and the snowball additions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.9; § 4 block T08 and stage table (row D); § 5.1 block T08

<!-- referenced-by:start -->
## Referenced by

- [Accepting a re-run](accepting-a-re-run.md)
- [Build environments, package managers and containers](build-environments-and-containers.md)
- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: U](../../glossary/u.md)
- [Non-determinism in GPUs and learned components](gpu-and-machine-learning-non-determinism.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Reconstruction (stage D)](../../stages/D-reconstruction.md)
- [Reconstruction uncertainty and reproducibility](../../stages/reconstruction-uncertainty-and-reproducibility.md)
- [Reproducibility and archival](README.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
