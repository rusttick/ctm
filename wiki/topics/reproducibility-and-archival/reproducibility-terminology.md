[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Repeatability, reproducibility and replicability

# Repeatability, reproducibility and replicability

"Reproducible" means one thing to a metrologist and others to computer scientists, and two computing conventions even swap the words.
This page sets the computing senses beside the measurement sense, so that a claim that an inspection "can be reproduced" can be read precisely.

## In brief

- In metrology, [repeatability](../../glossary/r.md#repeatability) and [reproducibility](../../glossary/r.md#reproducibility) describe the spread of results under stated conditions; in computing they say whether a program gives the same result again.
- One computing convention calls re-running the same code "reproducing"; another, which follows metrology, calls it "repeating" or "replicating".
- One scheme orders five properties of a research program: re-runnable, repeatable, reproducible, reusable and replicable.
- A machine-learning review separates reproducing the outputs, the analysis and the conclusion.
- Simulation projects separate numerical reproducibility from performance reproducibility, and each community sets its own bounds.
- A metrology institute's view treats reproduction as one indicator of confidence inside a full [uncertainty](../../glossary/u.md#uncertainty) analysis.

## The measurement sense

- The [VIM](../../glossary/i.md#international-vocabulary-of-metrology) defines [measurement precision](../../glossary/m.md#measurement-precision) under repeatability, intermediate and reproducibility conditions [VIM 3](../../sources/v/vim3-vocabulary-metrology_jcgm_2012.md).
- Under the conditions of ISO 5725-2, the reproducibility variance is the repeatability variance plus a between-laboratory part, s_R² = s_r² + s_L² [Plesser 2018](../../sources/r/reproducibility-replicability-terminology_plesser_2018.md).
- ISO 21748 uses repeatability, reproducibility and trueness estimates from collaborative studies to evaluate [measurement uncertainty](../../glossary/m.md#measurement-uncertainty); the record holds its scope from a catalogue page [ISO 21748:2017](../../sources/i/iso-21748-reproducibility-uncertainty_iso_2017.md).
- The measurement senses are set out on [Metrology vocabulary and basic concepts](../uncertainty-and-conformity/metrology-vocabulary.md); this page adds the computing senses.

## Two computing conventions

- In the convention traced back to Claerbout, *reproducing* means getting the same results from the same software and input data [Plesser 2018](../../sources/r/reproducibility-replicability-terminology_plesser_2018.md).
  - *Replicating* means writing new software from the published description and getting similar results.
- The ACM artifact-badging definitions follow the metrology usage instead [Plesser 2018](../../sources/r/reproducibility-replicability-terminology_plesser_2018.md):
  - repeatability: the same team with the same setup;
  - [replicability](../../glossary/r.md#replicability): a different team with the same setup or the authors' artefacts;
  - reproducibility: a different team with a different setup and independently developed artefacts.
- The ACM policy page itself blocked automated access; the definitions come from the review.
- The review presents a third lexicon to escape the clash: methods, results and inferential reproducibility.
- It argues that software, scripts and input data should be kept even when re-running fails, because failures can come from subtle differences in system software.

## Five properties of a research program

- One paper defines five properties, each building on the one before, using successive versions of a tiny random-walk program [Benureau & Rougier 2018](../../sources/r/rerun-repeat-reproduce-reuse-replicate_benureau_2018.md):
  - re-runnable: it can be executed again; this depends on the environment, so the code must describe the environment well enough to recreate it;
  - repeatable: it gives the same output when re-run, which needs fixed and recorded [random seeds](../../glossary/r.md#random-seed) and a mechanical comparison of outputs;
  - reproducible: another person can obtain the published result from the original code, given the exact code revision, parameters, seed and environment recorded with the result;
  - reusable: it is easy to use, understand and modify;
  - replicable: the description in the article is enough to write new code that gives the same result.
- The authors note that a language-level change, such as a random generator behaving differently in a new interpreter version, can silently break repeatability.
- They recommend archiving code and data in a long-term repository; see [Archiving and identifying source code](software-source-archival.md).

## Outcome, analysis and interpretation

- A machine-learning review uses three degrees [Gundersen et al. 2023](../../sources/s/sources-irreproducibility-machine-learning_gundersen_2023.md):
  - outcome reproducibility: the same outputs;
  - analysis reproducibility: the same analysis gives the same result;
  - interpretation reproducibility: a different analysis reaches the same conclusion.
- It also grades documentation in four levels: text only, text and code, text and data, text with code and data.
- Its list of factors that break reproducibility is on [Non-determinism in GPUs and learned components](gpu-and-machine-learning-non-determinism.md).

## Numerical and performance reproducibility

- A paper on large scientific workflows treats reproducibility as several axes [Pouchard et al. 2019](../../sources/w/workflow-reproducibility-extreme-scales_pouchard_2019.md):
  - replicability of scientific results;
  - numerical reproducibility, used to check that code is correct;
  - performance reproducibility, the run-time behaviour under contention and mixed hardware.
- It argues that each community must set its own goals and error bounds.
- In one climate-model project, [bitwise reproducibility](../../glossary/b.md#bitwise-reproducibility) was enforced while the code was developed and then relaxed, because enforcing it in parallel runs over-constrains execution order.

## Reproducibility of builds

- In software engineering, a build is reproducible when the same source and build inputs always give bit-for-bit identical programs [Lamb & Zacchiroli 2022](../../sources/r/reproducible-builds-supply-chains_lamb_2022.md); see [Reproducible builds](reproducible-builds.md).
- A [build environment](../../glossary/b.md#build-environment) is reproducible "in space" if it can be obtained on another machine and "in time" if that property does not decay [Malka et al. 2024](../../sources/b/build-environments-space-time_malka_2024.md); see [Build environments, package managers and containers](build-environments-and-containers.md).

## The metrology view

- Two NIST authors wrote a paper for the US National Academies' committee on reproducibility [Plant & Hanisch 2018](../../sources/r/reproducibility-metrology-perspective_plant_2018.md).
  - They treat reproducibility in the VIM sense, precision under changed and stated conditions, as one of many indicators of confidence.
  - They offer a systematic treatment of the sources of uncertainty, in the manner of the [GUM](../../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement), as a broader framework than re-obtaining the same result.
- They propose a five-part checklist for a study:
  - state the plan;
  - look for systematic bias and uncertainty, such as calibration, controls and environment;
  - characterise data quality and robustness, including reproduction by other people, laboratories and instruments;
  - minimise bias in data reduction, including testing algorithms and software against reference datasets;
  - minimise confusion in reporting, releasing data, code and [metadata](../../glossary/m.md#metadata) archived with the numbers.
- On software, they note known reliability problems of numerical software; running the same code on other machines and operating systems shows generality beyond one environment.
- On [provenance](../../glossary/p.md#provenance), they note that [persistent identifiers](../../glossary/p.md#persistent-identifier) for instruments would trace data to an instrument and its calibration.
- They list "metrological caveats": results that are identities rather than numbers, complex multi-step measurement systems, absence of ground truth, and one-time events.
- The opinions are the authors', not the committee's; their examples come mainly from biology and genomics.

## Gaps and open questions

- The National Academies' 2019 consensus report itself was not read; only the commissioned metrology paper was.
- Which sense a repeated CT inspection is meant to meet is open; the criteria in use are on [Accepting a re-run](accepting-a-re-run.md).
- No source in the record applies these terms to CT measurement software.

## See also

- [Metrology vocabulary and basic concepts](../uncertainty-and-conformity/metrology-vocabulary.md) — the VIM senses of repeatability and reproducibility.
- [Accepting a re-run](accepting-a-re-run.md) — the criteria used to decide that a re-run gave the same result.
- [Reproducible builds](reproducible-builds.md) — reproducibility of the programs themselves.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — the uncertainty framework the metrology view builds on.

## Sources

- [Benureau & Rougier 2018](../../sources/r/rerun-repeat-reproduce-reuse-replicate_benureau_2018.md) — Re-run, Repeat, Reproduce, Reuse, Replicate: Transforming Code into Scientific Contributions
- [Gundersen et al. 2023](../../sources/s/sources-irreproducibility-machine-learning_gundersen_2023.md) — Sources of Irreproducibility in Machine Learning: A Review
- [ISO 21748:2017](../../sources/i/iso-21748-reproducibility-uncertainty_iso_2017.md) — ISO 21748:2017 — Guidance for the use of repeatability, reproducibility and trueness estimates in measurement uncertainty evaluation
- [JCGM 2012b](../../sources/v/vim3-vocabulary-metrology_jcgm_2012.md) — International vocabulary of metrology — Basic and general concepts and associated terms (VIM)
- [Lamb & Zacchiroli 2022](../../sources/r/reproducible-builds-supply-chains_lamb_2022.md) — Reproducible Builds: Increasing the Integrity of Software Supply Chains
- [Malka et al. 2024](../../sources/b/build-environments-space-time_malka_2024.md) — Reproducibility of Build Environments through Space and Time
- [Plant & Hanisch 2018](../../sources/r/reproducibility-metrology-perspective_plant_2018.md) — Reproducibility and Replicability in Science, A Metrology Perspective
- [Plesser 2018](../../sources/r/reproducibility-replicability-terminology_plesser_2018.md) — Reproducibility vs. Replicability: A Brief History of a Confused Terminology
- [Pouchard et al. 2019](../../sources/w/workflow-reproducibility-extreme-scales_pouchard_2019.md) — Computational reproducibility of scientific workflows at extreme scales

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Terminology", open questions, gaps); L2 "Terminology of reproducibility" and the snowball additions to it; L3 "Terminology"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 6.2 "Reproducibility"

<!-- referenced-by:start -->
## Referenced by

- [Glossary: R](../../glossary/r.md)
- [Metrology vocabulary and basic concepts](../uncertainty-and-conformity/metrology-vocabulary.md)
- [Non-determinism in GPUs and learned components](gpu-and-machine-learning-non-determinism.md)
- [Reproducibility and archival](README.md)
- [Reproducible builds](reproducible-builds.md)
<!-- referenced-by:end -->
