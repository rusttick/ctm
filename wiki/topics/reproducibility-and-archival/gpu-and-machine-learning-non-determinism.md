[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Non-determinism in GPUs and learned components

# Non-determinism in GPUs and learned components

Programs that run on a [graphics processing unit](../../glossary/g.md#graphics-processing-unit) or that learn from data can give a different result on each run, even with the same inputs and settings.
This page lists the causes the record names, what controlling them cost, why GPUs are hard to preserve, and which recorded CT tools have GPU-dependent results.

## In brief

- A review lists 41 documented choices that can make machine-learning results irreproducible, from [seeds](../../glossary/r.md#random-seed) to the GPU model.
- Measured training runs show that implementation noise alone, from the order of floating-point accumulation on GPUs, is substantial.
- Deterministic training cost up to 746 %, 241 % and 196 % extra run time on three GPU architectures.
- A deterministic GPU implementation gives a different deterministic result on another GPU model.
- Faithful [emulation](../../glossary/e.md#emulation) of a recent GPU is described as infeasible, which makes GPU results hard to preserve.
- Several recorded reconstruction and learning tools for CT state GPU- or version-dependent results.

## Sources of irreproducibility

- A review sorts 41 documented experiment-design choices into study-design, algorithmic, implementation, observation and evaluation factors [Gundersen et al. 2023](../../sources/s/sources-irreproducibility-machine-learning_gundersen_2023.md).
  - Each is mapped to whether it changes the outcome, the analysis or the conclusion; these degrees are on [Repeatability, reproducibility and replicability](reproducibility-terminology.md).
- Algorithmic factors include weight initialisation, stochastic layers, data shuffling, batch ordering and hyperparameter search.
- Implementation factors relevant to a pipeline with learned components:
  - initialisation seeds, and software and library versions;
  - parallel execution order with non-associative floating-point sums, and compiler settings;
  - run-time auto-selection of GPU primitive operations by benchmarking ("auto-tuning");
  - the processing unit: a deterministic implementation on one GPU model gives another deterministic result on a different model;
  - accumulation of rounding errors.
- Deterministic primitives, single threading and serial execution give determinism only for a given set-up.
- The review quotes a case where 16 identical training runs varied in test accuracy from 9 % to 99 %.
- It is a review compiled from the literature, without new experiments.

## Measured implementation noise

- A study separates algorithmic noise (initialisation, shuffling, stochastic layers, augmentation) from implementation noise (libraries and accelerator hardware) [Zhuang et al. 2022](../../sources/r/randomness-neural-network-training-tooling_zhuang_2022.md).
  - Implementation noise comes from non-deterministic accumulation order in massively parallel reductions, and from input ordering that changes reduction order.
  - Each source was measured alone and combined, on several GPU generations, GPU matrix units and one deterministic-by-design accelerator.
- Stability was measured by the spread of accuracy, predictive churn (the share of predictions that differ between runs), distance between trained weights and errors on sub-groups.
- Findings, for image-classification benchmarks:
  - implementation noise alone is substantial;
  - controlling only one source of noise does little;
  - headline metrics hide larger variance on under-represented subsets.
- Deterministic training cost up to 746 %, 241 % and 196 % overhead on different GPU architectures, relative to non-deterministic training.
- Only classification tasks and the hardware available to the authors were covered.

## GPUs in numerical solvers

- In conjugate-gradient solvers, reduction order on GPUs changes both the solution and the iteration count; correctly rounded inner products made results identical on two CPU and two GPU platforms [Mukunoki et al. 2021](../../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md).
- Details and costs are on [Floating-point results across platforms](floating-point-reproducibility.md).

## GPUs as a preservation obstacle

- A review of emulation for digital preservation singles out GPUs [Rosenthal 2015](../../sources/e/emulation-virtualization-preservation_rosenthal_2015.md):
  - paravirtualised GPU support covers 3D rendering only, not general computation, and needs a faster host GPU;
  - faithful emulation of a recent GPU is described as infeasible.
- A functional operating-system design had to choose one hardware-specific graphics library at run time rather than fix it at build time [Dolstra et al. 2010](../../sources/n/nixos-purely-functional-distribution_dolstra_2010.md).
- Emulation and [virtual machines](../../glossary/v.md#virtual-machine) in general are on [Migration, emulation and virtualisation](migration-and-emulation.md).

## Recorded CT tools with GPU-dependent results

- Numerical results that depend on the GPU are noted for [ASTRA Toolbox](../../software/astra-toolbox.md) (GPL-3.0), [TIGRE](../../software/tigre.md) (BSD-3-Clause), [RTK](../../software/rtk.md) (Apache-2.0, CUDA build) and [LEAP](../../software/leap.md) (MIT).
- The same is noted for the learning tools [msdnet](../../software/msdnet.md) (MIT), [nnU-Net](../../software/nnu-net.md) (Apache-2.0) and [noise2inverse](../../software/noise2inverse.md) (GPL-3.0).
- The [noise2inverse](../../glossary/n.md#noise2inverse) README warns that a different ASTRA version changes pixel intensities.
- The reconstruction view is on [Reconstruction uncertainty and reproducibility](../../stages/reconstruction-uncertainty-and-reproducibility.md); learned stages are on [Learned segmentation](../../stages/learned-segmentation.md) and [Uncertainty of learned stages](../../stages/uncertainty-of-learned-stages.md).

## Gaps and open questions

- GPU determinism at the hardware level (deterministic atomic operations, 2020) was not read.
- The cited studies on deterministic GPU implementations across models and on variance in deep-learning training were not read.
- No source measures [non-determinism](../../glossary/n.md#non-determinism) of learned CT [segmentation](../../glossary/s.md#segmentation) or [defect](../../glossary/d.md#defect) detection.
- Whether GPU-dependent variation should be pinned, removed or bounded is open; see [Accepting a re-run](accepting-a-re-run.md).

## See also

- [Floating-point results across platforms](floating-point-reproducibility.md) — the arithmetic behind accumulation-order effects.
- [Accepting a re-run](accepting-a-re-run.md) — statistical acceptance when identical bits are lost.
- [Uncertainty of learned stages](../../stages/uncertainty-of-learned-stages.md) — uncertainty of learned measurement stages.
- [Migration, emulation and virtualisation](migration-and-emulation.md) — keeping old software and hardware usable.

## Sources

- [ASTRA Toolbox](../../software/astra-toolbox.md)
- [Dolstra et al. 2010](../../sources/n/nixos-purely-functional-distribution_dolstra_2010.md) — NixOS: A purely functional Linux distribution
- [Gundersen et al. 2023](../../sources/s/sources-irreproducibility-machine-learning_gundersen_2023.md) — Sources of Irreproducibility in Machine Learning: A Review
- [LEAP](../../software/leap.md)
- [msdnet](../../software/msdnet.md)
- [Mukunoki et al. 2021](../../sources/c/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.md) — Conjugate Gradient Solvers with High Accuracy and Bit-wise Reproducibility between CPU and GPU using Ozaki scheme
- [nnU-Net](../../software/nnu-net.md)
- [noise2inverse](../../software/noise2inverse.md)
- [Rosenthal 2015](../../sources/e/emulation-virtualization-preservation_rosenthal_2015.md) — Emulation & Virtualization as Preservation Strategies
- [RTK](../../software/rtk.md)
- [TIGRE](../../software/tigre.md)
- [Zhuang et al. 2022](../../sources/r/randomness-neural-network-training-tooling_zhuang_2022.md) — Randomness in Neural Network Training: Characterizing the Impact of Tooling

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "GPU and machine-learning non-determinism", gaps, terminology); L2 "GPU and machine-learning non-determinism"
- [areas/T10/digest.md](../../../areas/T10/digest.md) — "Reproducibility constraints seen" (GPU-dependent numerical results); tool table (licences)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 4 block T10; § 5.1 block T08
- [AREAS.md](../../../AREAS.md) — scope addition from B3 for P0-11 (non-determinism of GPU and machine-learning components)

<!-- referenced-by:start -->
## Referenced by

- [Build environments, package managers and containers](build-environments-and-containers.md)
- [Floating-point results across platforms](floating-point-reproducibility.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: N](../../glossary/n.md)
- [Learned segmentation](../../stages/learned-segmentation.md)
- [Licence landscape of the open-source tools](../../threads/licence-landscape.md)
- [Migration, emulation and virtualisation](migration-and-emulation.md)
- [Reconstruction uncertainty and reproducibility](../../stages/reconstruction-uncertainty-and-reproducibility.md)
- [Repeatability, reproducibility and replicability](reproducibility-terminology.md)
- [Reproducibility and archival](README.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
- [Uncertainty of learned stages](../../stages/uncertainty-of-learned-stages.md)
<!-- referenced-by:end -->
