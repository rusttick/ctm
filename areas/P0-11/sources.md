# P0-11 — sources (L1)

Entries follow RESEARCH_GUIDELINES.md § 8.1 (literature) and § 8.2 (standards).
Scope: concepts only; tools belong to P2-12, certificate signing to P0-12.

## Reproducible builds and computational reproducibility

### reproducible-builds-supply-chains_lamb_2022
- cite: Lamb, C.; Zacchiroli, S. (2022). Reproducible Builds: Increasing the Integrity of Software Supply Chains. IEEE Software 39(2):62–70. doi:10.1109/MS.2021.3073045
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://arxiv.org/pdf/2104.06020 (preprint v1, 2021)
- found: 2026-11-08 OpenAlex "reproducible builds integrity software supply chains"
- areas: P0-11, P2-12
- summary: Defines a reproducible build: once the source version and all build dependencies are designated,
  every build yields bit-for-bit identical artifacts regardless of the build environment.
  Independent builders can then compare artifact checksums (possibly by distributed consensus) to establish trust in binaries.
  Classifies causes of unreproducibility into uncontrolled build inputs (time, environment variables, build path, locale, user)
  and build non-determinism (hash-table iteration order, filesystem ordering, randomness, uninitialised memory, parallelism),
  and the remedies used (fixed reference timestamp, path-prefix maps, sorted iteration, normalised archive metadata).
  Reports that reproducibility testing also surfaces quality bugs and a build-time secret shared by all users.
- concepts: reproducible build; bit-for-bit identical artifacts; uncontrolled build inputs; build non-determinism; SOURCE_DATE_EPOCH;
  independent rebuilders; checksum comparison; varied-environment rebuild testing; bootstrappable builds; trusting-trust problem;
  detached signatures (signed artifacts cannot be reproduced without the key).
- inputs/outputs: designated source version + build dependencies + toolchain → artifacts whose hashes can be compared.
- reported-results: Debian reached about 95 % reproducible packages out of more than 30 000 (as stated, 2021).
- stated-limitations: signed artifacts; mobile app stores; regressions in previously reproducible packages; residual trust in toolchain binaries
  (addressed by bootstrappable builds, minimal binary seed reported as about 6 KB).
- implementations-mentioned: diffoscope, disorderfs, reprotest (tools; detail belongs to P2-12).
- follow-up: Thompson 1984 "Reflections on trusting trust"; SOURCE_DATE_EPOCH specification (reproducible-builds.org/specs); bootstrappable.org.

### build-environments-space-time_malka_2024
- cite: Malka, J.; Zacchiroli, S.; Zimmermann, T. (2024). Reproducibility of Build Environments through Space and Time. ICSE-NIER '24, ACM, 5 pp. doi:10.1145/3639476.3639767
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://arxiv.org/pdf/2402.00424 (preprint v1)
- found: 2026-11-08 OpenAlex "reproducibility of build environments through space and time"
- areas: P0-11, P2-12
- summary: Separates reproducibility of the build environment from bit-for-bit reproducibility of build outputs.
  A build environment (all components and variables, with exact versions, needed to build) is reproducible "in space"
  if the same environment can be obtained on another machine, and "in time" if that property does not decay.
  Uses the functional package management model (packages as pure functions of their inputs, content-addressed store paths,
  hermetic sandboxed builds) as the test case and studies historical package-set revisions 2017–2023.
- concepts: build environment; reproducibility in space; reproducibility in time; rebuildability; dependency hell;
  functional deployment model (Dolstra); derivation; content-addressed (hash-named) store paths; binary cache / substitution;
  lockfiles vs whole-stack pinning; sandbox leakage.
- reported-results: build environments reproduced for about 7 million packages from 200 historical revisions (99.99 % as stated);
  99.94 % of about 14 000 packages from a six-year-old revision rebuilt (not necessarily bit-identical).
- stated-limitations: bit-for-bit output reproducibility left for future work; remaining failures attributed to sandbox leakage
  (build scripts seeing kernel or OS version) and to upstream source availability; external-validity threats for newer revisions.
- follow-up: Dolstra 2006 thesis (functional deployment model); functional-package-reproducible-scale_malka_2025.

### functional-package-reproducible-scale_malka_2025
- cite: Malka, J.; Zacchiroli, S.; Zimmermann, T. (2025). Does Functional Package Management Enable Reproducible Builds at Scale? Yes. MSR 2025, IEEE. doi:10.1109/MSR66628.2025.00115
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://arxiv.org/pdf/2501.15919 (preprint)
- found: 2026-11-08 OpenAlex "functional package management reproducible builds at scale"
- areas: P0-11, P2-12
- summary: Large empirical study of bitwise reproducibility: about 709 000 packages rebuilt from historical snapshots (2017–2023)
  of a cross-ecosystem package collection and compared bitwise with the historical builds.
  Distinguishes rebuildable (build succeeds) from bitwise reproducible (identical output), measures both over time,
  and classifies causes of non-reproducibility by automatic analysis of recursive diffs.
  Releases a dataset of build logs, statuses and diffs.
- concepts: bitwise reproducibility; rebuildability; independent-builder consensus; unreproducibility causes (embedded dates, etc.);
  accountable builds (explained vs unexplained differences) as a relaxed criterion; per-ecosystem reproducibility rates;
  bisection to find the change that fixed a reproducibility failure.
- reported-results: bitwise reproducibility 69–91 % across the period with an upward trend; rebuildability above 99 %;
  about 15 % of failures attributed to embedded build dates; rates differ by language ecosystem (one stagnating around 60 %).
- stated-limitations: rebuild on different hardware/runner than the historical builds; cause detection heuristic covers selected causes only.
- follow-up: accountable builds (ref. [27] in the paper); Bajaj et al. taxonomy of unreproducibility causes; Fourné et al. 2023 interview study.

### reproducible-builds-flossing-teeth_fourne_2023
- cite: Fourné, M.; Wermke, D.; Enck, W.; Fahl, S.; Acar, Y. (2023). It's like flossing your teeth: On the Importance and Challenges of Reproducible Builds for Software Supply Chain Security. IEEE Symposium on Security and Privacy (SP 2023), 1527–1544. doi:10.1109/SP46215.2023.10179320
- type: conference
- tier: T2
- copyright: FR (the figshare record states "All Rights Reserved"; OpenAlex lists CC-BY)
- read-copy: https://ndownloader.figshare.com/files/43248912 (CISPA institutional copy on figshare, record 24614676)
- found: 2026-11-08 OpenAlex "importance challenges reproducible builds software supply chain security"
- areas: P0-11
- summary: Qualitative study (24 semi-structured interviews with experts from the reproducible-builds community)
  of why reproducible builds are adopted or not.
  Uses the definition "same source code, build environment and build instructions → any party can recreate bit-by-bit identical
  copies of all specified artifacts".
  Reports motivations (quality indicator, security, more efficient artifact caching), hindrances (workload, missing organisational
  buy-in, communication with upstream projects, perception that full reproducibility is only theoretical) and enablers.
- concepts: reproducible build (R-B) definition with build environment and build instructions as inputs; multi-party rebuild;
  build provenance; verifiable builds; bootstrappable builds; upstream communication; R-B as quality signal.
- reported-results: interview findings only (qualitative).
- stated-limitations: interviewees drawn from one community; self-selection.
- follow-up: in-toto (Torres-Arias et al. 2019); verifiable builds (ref. [6] in the paper); bootstrappable.org.

### functional-software-deployment-model_dolstra_2006
- cite: Dolstra, E. (2006). The Purely Functional Software Deployment Model. PhD thesis, Universiteit Utrecht. ISBN 90-393-4130-3
- title-orig: Het puur functionele softwaredeploymentmodel (Dutch summary title)
- type: thesis-phd
- tier: T2
- copyright: FR
- read-copy: https://edolstra.github.io/pubs/phd-thesis.pdf (author copy)
- found: 2026-11-08 snowball from build-environments-space-time_malka_2024 (ref. [10] Dolstra)
- areas: P0-11, P2-12
- summary: Conceptual foundation of the functional deployment model used by the package managers studied in the Malka papers.
  Treats deployment by analogy with memory management: components live in a store under paths that embed a cryptographic hash
  of all build inputs, so different versions coexist and dependencies can be found by scanning for those hashes.
  Requires deploying complete closures (a component plus everything it references) to rule out missing dependencies.
  Formalises two store models: the extensional model (path = hash of the build inputs) and the intensional model
  (content-addressable store, path = hash of the output contents, with hash rewriting), the latter allowing a store to be shared securely.
  Binary deployment is defined as a transparent optimisation of source deployment (substitutes), and a build farm for continuous integration is described.
- concepts: purely functional deployment model; component store; input-hash (extensional) addressing; content-addressable (intensional) store;
  hash rewriting; closure; closure invariant; substitutes (pre-built binaries replacing a build); derivation; garbage collection of components;
  atomic upgrades and rollbacks; build farm / continuous integration.
- inputs/outputs: purely functional build descriptions (all inputs explicit) → store paths identified by hashes; closures for deployment.
- stated-limitations: extensional model cannot securely share a store among mutually untrusted users (fixed by the intensional model);
  the model assumes build processes are essentially pure; the thesis notes that a derivation may still yield different outputs (e.g. timestamps),
  i.e. an "output equivalence class" whose membership cannot in general be tested.
- follow-up: NixOS paper (Dolstra, Löh, Pierron 2010, J. Functional Programming, doi:10.1017/S0956796810000195); Courtès 2013 functional package management with Guix (arXiv:1305.4584).

## Terminology: repeatability, reproducibility, replicability

### reproducibility-replicability-terminology_plesser_2018
- cite: Plesser, H. E. (2018). Reproducibility vs. Replicability: A Brief History of a Confused Terminology. Frontiers in Neuroinformatics 11:76. doi:10.3389/fninf.2017.00076
- type: journal (opinion)
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.frontiersin.org/articles/10.3389/fninf.2017.00076/pdf (publisher version)
- found: 2026-11-08 OpenAlex "reproducibility vs replicability brief history confused terminology"
- areas: P0-11, P0-06
- summary: Traces the conflicting uses of "reproducible" and "replicable" in computational science.
  "Claerbout terminology": reproducing = same software on the same input data gives the same results; replicating = new software
  written from the published description gives similar results.
  This conflicts with the metrology usage (VIM repeatability and reproducibility conditions, ISO 5725-2, s_R² = s_r² + s_L²),
  which the ACM artifact-badging definitions follow: repeatability (same team, same setup), replicability (different team, same setup / author's artifacts),
  reproducibility (different team, different setup / independently developed artifacts).
  Presents the Goodman et al. 2016 lexicon (methods / results / inferential reproducibility) as a way to avoid the ambiguity,
  and argues that preserving software, scripts and input data matters both when re-running succeeds and when it fails
  (failures may come from subtle system-software differences).
- concepts: repeatability; replicability; reproducibility; Claerbout terminology; ACM terminology (artifact review and badging);
  methods reproducibility; results reproducibility; inferential reproducibility; computational artifacts; repeatability / reproducibility condition (VIM 2.21, 2.23).
- follow-up: Goodman, Fanelli, Ioannidis 2016 (Sci Transl Med) lexicon; Claerbout & Karrenbach 1992; Glatard et al. 2015 (cross-OS reproducibility of analyses, doi:10.3389/fninf.2015.00012);
  Rougier et al. 2017 (ReScience); Drummond 2009; ACM artifact review and badging policy.

## Numerical (floating-point) reproducibility across platforms

### reproducibility-analyses-across-os_glatard_2015
- cite: Glatard, T.; Lewis, L. B.; Ferreira da Silva, R.; Adalat, R.; Beck, N.; Lepage, C.; Rioux, P.; Rousseau, M.-E.; Sherif, T.; Deelman, E.; Khalili-Mahani, N.; Evans, A. C. (2015). Reproducibility of neuroimaging analyses across operating systems. Frontiers in Neuroinformatics 9:12. doi:10.3389/fninf.2015.00012
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.frontiersin.org/articles/10.3389/fninf.2015.00012/pdf (publisher version)
- found: 2026-11-08 snowball from reproducibility-replicability-terminology_plesser_2018 (cited there)
- areas: P0-11
- scope-note: medical-imaging application; recorded because the mechanism is purely computational and transfers to any multi-stage
  3D image-processing pipeline (segmentation, registration, thickness/distance measures on volumes).
- summary: Runs the same open-source volumetric image-analysis packages on two Linux distributions with different C-library versions
  (and with static vs dynamic builds), removes inter-run randomness by fixing seeds, and compares outputs by checksums, then by overlap and local difference maps.
  Traces differences with library-call and system-call interception to the system mathematical library, whose single-precision
  function implementations change between versions; classifies call-trace differences into types (same args/different results = implementation differences, etc.).
  Short pipelines are barely affected; differences accumulate in long pipelines.
- concepts: inter-OS reproducibility; inter-run reproducibility; static vs dynamic linking; system math library (libm) version drift;
  single-precision transcendental functions; library-call interception; error accumulation along a pipeline; numerical stability of pipelines.
- reported-results: subcortical classification Dice coefficients mostly above 0.9 across OSes, minimum 0.59 (as stated); ICA of fMRI differed in about one third of subjects
  (via motion correction); measurable OS/build effect on cortical thickness in some regions.
- stated-limitations: two platforms only; three packages; remedies (higher precision in critical sections, numerical-stability review) proposed, not evaluated.
- follow-up: works citing this paper on numerical-instability assessment (Monte Carlo arithmetic / "verificarlo" line of work, for P1/P2).

### numerical-reproducibility-parallel-reduction_collange_2015
- cite: Collange, S.; Defour, D.; Graillat, S.; Iakymchuk, R. (2015). Numerical Reproducibility for the Parallel Reduction on Multi- and Many-Core Architectures. Parallel Computing 49:83–97. doi:10.1016/j.parco.2015.09.001
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://hal-lirmm.ccsd.cnrs.fr/lirmm-01206348v1/file/superaccumulator.pdf (HAL author version)
- found: 2026-11-08 OpenAlex "numerical reproducibility parallel reduction multi many-core"
- areas: P0-11, P1 (numerics)
- summary: States the core cause of run-to-run and machine-to-machine differences in parallel floating-point code:
  floating-point addition is not associative, so reduction order (thread count, vector width, GPU vs CPU) changes the result,
  and heterogeneous platforms may differ in intermediate precision and operators.
  Proposes computing the correctly rounded exact sum, which is unique and therefore bit-wise reproducible by construction,
  using vectorised floating-point expansions as a filter and a long fixed-point "superaccumulator" (Kulisch-style) for the exact accumulation.
- concepts: non-associativity of floating-point addition; numerical reproducibility; bit-wise reproducibility; correct rounding of the exact sum;
  error-free transformations (TwoSum); floating-point expansions; Kulisch long accumulator / superaccumulator; carry-save representation;
  deterministic reduction.
- inputs/outputs: large vectors of floating-point numbers → correctly rounded sum, identical on every platform and thread count.
- materials/conditions: x86 CPUs, many-core co-processor, GPUs from two vendors (as stated).
- reported-results: reproducibility and correct rounding at no additional cost for large sums with dynamic range up to about 90 orders of magnitude (as stated).
- stated-limitations: overhead grows for small sums or very large dynamic range; summation only (other BLAS operations need extension).
- follow-up: Demmel & Nguyen 2013 "Fast reproducible floating-point summation" (ARITH, doi:10.1109/ARITH.2013.9, closed); ReproBLAS; ExBLAS (Iakymchuk et al.).

### reproducible-summation-blas_ahrens_2016
- cite: Ahrens, W.; Nguyen, H. D.; Demmel, J. (2016). Efficient Reproducible Floating Point Summation and BLAS. Technical Report UCB/EECS-2016-121, EECS Department, University of California, Berkeley.
- type: report
- tier: T3
- copyright: FR (author copyright; the notice permits personal/classroom copies and requires permission for republication — governs copying of the text only)
- read-copy: https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-121.pdf (publisher version)
- found: 2026-11-08 follow-up from numerical-reproducibility-parallel-reduction_collange_2015 (ReproBLAS lead; ARITH 2013 paper is PW)
- areas: P0-11, P1 (numerics)
- summary: Defines reproducibility as bitwise identical results from multiple runs of the same program,
  possibly with different hardware resources or other changes that ideally should not change the answer.
  Gives reasons: debugging and testing, redundant computations assumed identical, contractual agreement between parties on a result, replicating published results.
  Explicitly scopes out portability across machines, compilers, flags, floating-point semantics and math libraries,
  and addresses only summation-order non-reproducibility (dynamic thread counts, data alignment changing SIMD use).
  Presents an order-independent summation using pre-rounding into fixed bins (an "indexed" accumulator type of a few floating-point words),
  one pass / one reduction, relying only on a subset of IEEE 754-2008, extended to reproducible BLAS routines.
- concepts: bitwise reproducibility; order-independent summation; pre-rounding; bins; indexed type (reproducible accumulator);
  reproducible handling of overflow, underflow and exceptions; reproducible BLAS (dot, nrm2, gemv, gemm); communication-optimal reduction.
- reported-results: with a 6-word accumulator, about 7n additions for n summands; error bound up to about 1e-8 times the conventional bound in double precision;
  a 4096-element double-precision dot product about 4× slower than a tuned non-reproducible version (as stated).
- stated-limitations: does not address cross-compiler, cross-math-library or differing floating-point semantics; summation-type operations only.
- implementations-mentioned: ReproBLAS (Berkeley; tool detail for P2).
- follow-up: Demmel & Nguyen 2013 (ARITH) and 2015 (IEEE TC) parallel reproducible summation; IEEE 754-2019 clause on reproducible results.

### floating-point-verification-pitfalls_monniaux_2008
- cite: Monniaux, D. (2008). The pitfalls of verifying floating-point computations. ACM Transactions on Programming Languages and Systems 30(3):12. doi:10.1145/1353445.1353446
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://hal.science/hal-00128124/file/floating-point-article.pdf (HAL author version v6, revised 2025)
- found: 2026-11-08 OpenAlex "pitfalls of verifying floating-point computations Monniaux"; HAL API for the copy
- areas: P0-11, P2-12
- summary: Shows that the actual semantics of floating-point code depends on factors below the source level, so the same source can
  give different results on different platforms or builds: extended-precision intermediate registers on some architectures
  (and the resulting double rounding), precision-control settings, spilling of registers to memory, fused multiply-add contraction,
  compiler optimisation choices and non-compliance, non-default rounding modes, transcendental functions whose results differ between math libraries,
  and decimal-to-binary conversion of literals and input that the C standard leaves partly implementation-defined.
  Discusses consequences for testing and for static analysis (sound semantics, abstract interpretation, Hoare logic).
- concepts: IEEE 754 semantics vs implementation; extended precision; double rounding; FMA contraction; compiler floating-point flags and pragmas;
  rounding modes; correctly rounded transcendental functions (arbitrary-precision libraries with guaranteed rounding); decimal I/O conversion;
  implementation-defined behaviour; testing vs static analysis of numerical code.
- stated-limitations: focuses on C on common architectures; analysis-tool solutions are sketched, not complete.
- follow-up: IEEE 754-2008/2019; ISO C (C99/C11) Annex F; Goldberg 1991 (ACM Computing Surveys); Boldo et al. 2023 "Floating-point arithmetic" Acta Numerica (CC-BY, doi:10.1017/S0962492922000101).

### ensemble-consistency-test-cesm_baker_2015
- cite: Baker, A. H.; Hammerling, D. M.; Levy, M. N.; Xu, H.; Dennis, J. M.; Eaton, B. E.; Edwards, J.; Hannay, C.; Mickelson, S. A.; Neale, R. B.; Nychka, D.; Shollenberger, J.; Tribbia, J.; Vertenstein, M.; Williamson, D. (2015). A new ensemble-based consistency test for the Community Earth System Model (pyCECT v1.0). Geoscientific Model Development 8:2829–2840. doi:10.5194/gmd-8-2829-2015
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0
- read-copy: https://gmd.copernicus.org/articles/8/2829/2015/gmd-8-2829-2015.pdf (publisher version)
- found: 2026-11-08 Crossref "new ensemble-based consistency test Community Earth System Model Baker"
- areas: P0-11, P1 (verification of numerical software)
- scope-note: climate-model application; recorded for the general concept of verifying a changed software/hardware stack when bit-for-bit identity is lost.
- summary: The model is expected to be bit-for-bit (BFB) reproducible only on the same machine and processor count with identical version and parameters;
  new compilers, optimisation flags, libraries, hardware or code changes break BFB identity, so "same result" must be redefined statistically.
  Builds an ensemble of runs differing only by tiny initial perturbations (order 1e-14 in an initial field) to capture the system's natural variability,
  reduces many output variables with principal component analysis, and tests whether a few new runs fall within the ensemble distribution
  (pass/fail with a controlled false-positive rate). Reports use for detecting errors in software and hardware environments.
- concepts: bit-for-bit (BFB) reproducibility; non-BFB change; statistical consistency; ensemble of perturbed runs; natural (internal) variability; principal component scores;
  false-positive rate; software verification vs validation; ill-conditioned systems amplifying round-off differences.
- inputs/outputs: ensemble of reference runs + a few runs from a changed environment → accept/reject "statistically indistinguishable".
- reported-results: ensemble size 151 chosen for the test (as stated); detection of introduced errors and of environment-related changes (as stated).
- stated-limitations: test is specific to the chosen variables, ensemble and run length; does not localise the cause of a failure.
- follow-up: later pyCECT versions (Milroy et al. 2018, "nine time steps", doi:10.5194/gmd-11-697-2018); Rosinski & Williamson 1997 on round-off growth in climate models.

### ieee-754-floating-point_ieee_2019
- cite: IEEE 754-2019 IEEE Standard for Floating-Point Arithmetic (IEEE Computer Society, Microprocessor Standards Committee; approved 2019-06-13, published 2019-07-22; status: current; supersedes IEEE 754-2008)
- copyright: PW
- scope: Per the public IEEE page: formats and methods for binary and decimal floating-point arithmetic in programming environments, exception conditions and their default handling;
  implementable in hardware, software or both. For the operations it specifies, results are determined only by the input values, the sequence of operations and the destination formats,
  all under user control (the property that platform-independent reproducibility rests on).
- governs: the arithmetic layer under every numerical step of a pipeline; what can and cannot be bit-reproduced across platforms
  (the cited literature refers to its clause on reproducible floating-point results and to recommended correctly rounded functions — not read here).
- related: ISO/IEC 60559:2020 (identical international adoption, PW); IEEE 754-2008, IEEE 754-1985, IEEE 854-1987 (superseded); ISO C Annex F (binding for C).
- source-of-info: https://standards.ieee.org/ieee/754/6210/
- purchase: IEEE Standards store / subscription (price not shown on the page), checked 2026-11-08.

## Archival reference models and trustworthy repositories

### oais-reference-model_ccsds_2024
- cite: CCSDS (2024). Reference Model for an Open Archival Information System (OAIS). Recommended Practice CCSDS 650.0-M-3 (Magenta Book, Issue 3, December 2024). Consultative Committee for Space Data Systems. (Same model as ISO 14721:2025.)
- type: standard
- tier: T1
- copyright: FR (free download from CCSDS; no use restriction stated)
- read-copy: https://ccsds.org/Pubs/650x0m3.pdf (publisher version)
- found: 2026-11-08 curl CCSDS publications (650x0m2 = Issue 2, 2012, now marked "historical"; Issue 3 is current)
- areas: P0-11, P0-12
- summary: Reference model for an archive that must preserve information for a Designated Community over the Long Term
  (long enough for changing technology, media, formats and the community's Knowledge Base to matter; possibly indefinitely).
  Defines mandatory responsibilities of an OAIS, a functional model (Ingest, Archival Storage, Data Management, Administration,
  Preservation Planning, Access, Common Services) and a UML information model.
  Information Packages (Submission / Archival / Dissemination: SIP, AIP, DIP) combine Content Information (Content Data Object
  + Representation Information) with Preservation Description Information (PDI: Provenance, Context, Reference, Fixity, Access Rights)
  and Packaging Information, described by Package Description.
  Long Term Preservation = maintaining information Independently Understandable by the Designated Community, with evidence supporting its Authenticity.
  Issue 3 adds Preservation Objectives (specific, actionable, measurable aims, e.g. the ability to re-process a dataset and obtain the expected products,
  checked against reference results created at Ingest), a Preservation Watch function, additional preservation techniques besides migration,
  and new archive-interaction types.
  Digital Migration types: Refreshment, Replication, Repackaging, Transformation (reversible / non-reversible); access-service preservation by porting, wrapping and emulation.
- concepts: OAIS; Designated Community; Knowledge Base; Long Term Preservation; Independently Understandable; Authenticity; Preservation Objectives;
  Information Object; Content Data Object; Representation Information (structure, semantic; Representation Network; Representation Rendering Software);
  Preservation Description Information (Provenance, Context, Reference, Fixity, Access Rights Information); Packaging Information; SIP / AIP / DIP; AIC / AIU;
  Producer, Consumer, Management; functional entities; Preservation Planning / Preservation Watch; Digital Migration (Refreshment, Replication, Repackaging, Transformation);
  Reversible / Non-Reversible Transformation; Transformational Information Property; emulation; Producer-Archive Interface (PAIS, CCSDS 651.1-B-1).
- inputs/outputs: producer submissions (SIP) → archival packages (AIP) with representation and preservation metadata → consumer disseminations (DIP).
- stated-limitations: a reference model, not an implementation; non-digital objects (physical samples) accommodated but not modelled in detail;
  conformance is to the information model and mandatory responsibilities.
- related: ISO 14721:2025 (identical model, PW); Issue 2 = CCSDS 650.0-M-2 (2012) = ISO 14721:2012 (withdrawn); Issue 1 = CCSDS 650.0-B-1 (2002) = ISO 14721:2003;
  audit standard CCSDS 652.0-M / ISO 16363.

### iso-14721-oais_iso_2025
- cite: ISO 14721:2025 Space data system practices — Reference model for an open archival information system (OAIS) (edition 3, status: current)
- copyright: PW
- scope: Per public catalogue pages: defines the joint CCSDS/ISO reference model for an OAIS, an archive of hardware, software, information
  and policy-based processes operated by an organisation to preserve information for a designated community.
- governs: concepts and terms for long-term preservation of digital records (information packages, preservation metadata, archive responsibilities).
- related: replaces ISO 14721:2012; free technically equivalent text: oais-reference-model_ccsds_2024 (CCSDS 650.0-M-3).
- source-of-info: https://www.sis.se/en/produkter/aircraft-and-space-vehicle-engineering/space-systems-and-operations/iso-147212025/ ; https://www.iso.org/standard/57284.html (2012 edition, withdrawn; via search result)
- purchase: SIS (Sweden), 2 819 SEK (PDF or paper), checked 2026-11-08; ISO TC 20/SC 13.

### trustworthy-digital-repositories-audit_ccsds_2024
- cite: CCSDS (2024). Audit and Certification of Trustworthy Digital Repositories. Recommended Practice CCSDS 652.0-M-2 (Magenta Book, Issue 2, December 2024). (Same criteria as ISO 16363:2025.)
- type: standard
- tier: T1
- copyright: FR (free download from CCSDS)
- read-copy: https://ccsds.org/Pubs/652x0m2.pdf (publisher version)
- found: 2026-11-08 curl CCSDS publications, following the OAIS "related" pointers
- areas: P0-11
- summary: Audit criteria, each with supporting text, example evidence and discussion, against which a repository claiming OAIS-based
  long-term preservation is assessed.
  Three groups: organisational infrastructure (governance, staffing, procedural accountability and preservation policy, financial sustainability,
  contracts/licences/liabilities); digital object management (ingest and SIP verification, AIP definition and creation, persistent unique identifiers,
  preservation planning and monitoring, AIP preservation and integrity monitoring, information and access management);
  infrastructure and security risk management (technology watch, number/location of copies, security controls, disaster preparedness).
  Issue 2 aligns with OAIS Issue 3 (Preservation Objectives) and adds a criterion on exporting AIPs to a successor repository.
- concepts: trustworthy digital repository (TDR); contemporaneous records of actions; documented procedures for every action on AIPs;
  demonstrable compliance of actions with their specification; integrity (fixity) monitoring; persistent unique identifiers; preservation strategy;
  monitoring of the preservation environment / Representation Information adequacy; evidence of preservation effectiveness; succession planning
  (export of AIPs to a successor); copy management; change authorisation; disaster preparedness.
- stated-limitations: the criteria are for auditing repositories; requirements for the audit bodies themselves are in CCSDS 652.1 / ISO 16919.
- related: ISO 16363:2025 (PW); Issue 1 CCSDS 652.0-M-1 (2011) = ISO 16363:2012; predecessors TRAC (2007) and RLG/OCLC "Trusted Digital Repositories: Attributes and Responsibilities" (2002);
  CCSDS 652.1-M (requirements for bodies auditing repositories) = ISO 16919; CoreTrustSeal (lighter-weight certification).

### coretrustseal-requirements-2026-2028_coretrustseal_2025
- cite: CoreTrustSeal Standards and Certification Board (2025). CoreTrustSeal Trustworthy Data Repositories Requirements 2026–2028, v01.00 (with separate Extended Guidance and Glossary). Zenodo. doi:10.5281/zenodo.17660463
- type: standard (community certification requirements)
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: https://zenodo.org/api/records/17660463/files/CoreTrustSeal-Requirements-2026-2028_v01.00.pdf/content (publisher version)
- found: 2026-11-08 Zenodo API "CoreTrustSeal Requirements 2026"
- areas: P0-11
- summary: Sixteen requirements for a core-level certification of data repositories (a lighter alternative to the ISO 16363 audit), renewed every three years:
  organisational (R01 mission to provide access and actively preserve; R02 rights; R03 continuity plan for ongoing access and preservation; R04 legal and ethical compliance;
  R05 funding and staff; R06 expertise), digital object management (R07 authenticity and provenance information; R08 acceptance criteria for data and metadata;
  R09 planned, documented long-term preservation; R10 technical quality and standards compliance, with enough information for users to judge quality; R11 defined workflows deposit to access;
  R12 discovery and citation; R13 reuse over time with appropriate metadata), and technology (R14 documented storage and integrity processes; R15 well-supported OS and core software/hardware;
  R16 security of facility, data and services). Uses the OAIS term Designated Community.
- concepts: trustworthy data repository; core certification; Designated Community; authenticity and provenance information; preservation plan; continuity of access;
  data and metadata integrity; acceptance criteria; persistent citation; reuse over time; well-supported infrastructure; self-assessment with evidence.
- stated-limitations: core level, self-assessment reviewed by peers; extended or formal levels (e.g. ISO 16363) go further.
- related: 2023–2025 edition (doi:10.5281/zenodo.7051012); trustworthy-digital-repositories-audit_ccsds_2024; TRUST principles mapping (doi:10.5281/zenodo.11086867).

### iso-16363-trustworthy-repositories_iso_2025
- cite: ISO 16363:2025 Space data and information transfer systems — Audit and certification of trustworthy digital repositories (edition 2, status: current)
- copyright: PW
- scope: Per public catalogue and notice pages: criteria for auditing and certifying digital repositories as trustworthy for long-term preservation,
  revised for consistency with ISO 14721:2025; released March 2025.
- governs: assessment of an archive that would hold inspection records long term (organisation, object management, infrastructure and security).
- related: replaces ISO 16363:2012; free equivalent text: trustworthy-digital-repositories-audit_ccsds_2024 (CCSDS 652.0-M-2); ISO 16919 (audit bodies).
- source-of-info: https://www.rimpa.com.au/resource/new-edition-of-iso-16363-released-strengthening-trust-in-digital-repositories.html ; https://www.niso.org/niso-io/2025/04/new-and-emerging-specs-standards-april-2025 (via search results)
- purchase: not checked on a national store page (price unknown); BS ISO 16363:2025 listed by a national-body reseller.

## Provenance models

Common copyright note for the W3C PROV documents: © 2013 W3C, "W3C liability, trademark and document use rules apply".
The W3C document licence permits copying and redistribution with attribution but not modified versions of the specification text;
governs the text only; tagged `FR`. Pages saved as HTML in library/ and converted to text with pandoc.

### prov-overview_w3c_2013
- cite: Groth, P.; Moreau, L. (eds.) (2013). PROV-Overview: An Overview of the PROV Family of Documents. W3C Working Group Note, 30 April 2013. http://www.w3.org/TR/2013/NOTE-prov-overview-20130430/
- type: standard (W3C Note)
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.w3.org/TR/2013/NOTE-prov-overview-20130430/ (publisher version; library/prov-overview_w3c_2013.html)
- found: 2026-11-08 direct (W3C TR)
- areas: P0-11, P0-12
- summary: Roadmap of the 12 PROV documents of the W3C Provenance Working Group.
  Defines provenance as information about entities, activities and people involved in producing a piece of data or thing,
  usable to assess its quality, reliability or trustworthiness.
  Recommendations: PROV-DM (conceptual data model), PROV-O (OWL2 ontology / RDF), PROV-N (human-readable notation), PROV-CONSTRAINTS (validity).
  Notes: PROV-PRIMER, PROV-XML (XML schema), PROV-AQ (access and query via the Web), PROV-DICTIONARY, PROV-DC (Dublin Core mapping),
  PROV-SEM (first-order-logic semantics), PROV-LINKS (linking across bundles).
  The design follows the Provenance Incubator Group's eight recommendations, which include reproducibility, versioning,
  representing procedures, derivation, and provenance of provenance. Namespace http://www.w3.org/ns/prov#.
- concepts: provenance; PROV family; serialisations (RDF/OWL, XML, PROV-N); provenance access and query; provenance of provenance.
- follow-up: prov-data-model_w3c_2013; prov-ontology_w3c_2013; prov-constraints_w3c_2013; PROV-XML Note; PROV-PRIMER.

### prov-data-model_w3c_2013
- cite: Moreau, L.; Missier, P. (eds.); Belhajjame, K.; B'Far, R.; Cheney, J.; Coppens, S.; Cresswell, S.; Gil, Y.; Groth, P.; Klyne, G.; Lebo, T.; McCusker, J.; Miles, S.; Myers, J.; Sahoo, S.; Tilmes, C. (2013). PROV-DM: The PROV Data Model. W3C Recommendation, 30 April 2013. http://www.w3.org/TR/2013/REC-prov-dm-20130430/
- type: standard (W3C Recommendation)
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.w3.org/TR/2013/REC-prov-dm-20130430/ (publisher version; library/prov-data-model_w3c_2013.html)
- found: 2026-11-08 direct (W3C TR), from prov-overview_w3c_2013
- areas: P0-11, P0-12
- summary: Domain-agnostic conceptual model of provenance, organised in six components.
  (1) Entities and activities: entity (a thing with fixed aspects), activity (occurs over time, acts on entities), with generation, usage, communication, start, end, invalidation, all optionally timed.
  (2) Derivations: derivation (transformation of one entity into another, optionally via an activity, generation and usage), revision, quotation, primary source.
  (3) Agents and responsibility: agent (person, organisation, software agent), attribution, association (agent's role in an activity, optionally with a plan = an entity describing intended steps), delegation (acted on behalf of), influence.
  (4) Bundles: a named set of provenance descriptions, itself an entity, enabling provenance of provenance.
  (5) Alternate entities: specialization and alternate (different views or versions of the same thing).
  (6) Collections and membership.
  Plus identifiers, attributes (prov:type, prov:role, prov:location, prov:value, prov:label), values and qualified names.
- concepts: entity; activity; agent; wasGeneratedBy; used; wasInformedBy; wasStartedBy; wasEndedBy; wasInvalidatedBy; wasDerivedFrom; wasRevisionOf;
  wasQuotedFrom; hadPrimarySource; wasAttributedTo; wasAssociatedWith; plan (prov:Plan); actedOnBehalfOf; wasInfluencedBy; bundle; specializationOf; alternateOf;
  collection; hadMember; core vs extended structures; qualified (expanded) relations.
- inputs/outputs: descriptions of what was produced, by which process from which inputs, under whose responsibility and following which plan → a provenance graph.
- stated-limitations: no prescriptive requirements on the nature or representation of plans; validity rules are in PROV-CONSTRAINTS; serialisations defined elsewhere.

### prov-ontology_w3c_2013
- cite: Lebo, T.; Sahoo, S.; McGuinness, D. (eds.) (2013). PROV-O: The PROV Ontology. W3C Recommendation, 30 April 2013. http://www.w3.org/TR/2013/REC-prov-o-20130430/
- type: standard (W3C Recommendation)
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.w3.org/TR/2013/REC-prov-o-20130430/ (publisher version; library/prov-ontology_w3c_2013.html)
- found: 2026-11-08 direct (W3C TR), from prov-overview_w3c_2013
- areas: P0-11, P0-12
- summary: OWL2 encoding of PROV-DM for RDF / Linked Data.
  Starting-point terms (Entity, Activity, Agent and their direct relations), expanded terms (e.g. SoftwareAgent, Plan, Bundle, Collection, startedAtTime, generatedAtTime),
  and qualified terms that turn a binary relation into a class instance (e.g. qualifiedUsage → Usage with role and time; qualifiedAssociation → Association with hadPlan),
  so that extra attributes (role, time, plan) can be attached to a relation.
- concepts: PROV-O; OWL2-RL profile; starting-point / expanded / qualified terms; qualification pattern; prov:SoftwareAgent; prov:hadPlan; prov:hadRole; extension by subclassing.
- follow-up: domain extensions built on PROV-O (ProvONE for workflows; others found by forward snowball).

### prov-constraints_w3c_2013
- cite: Cheney, J.; Missier, P.; Moreau, L. (eds.); De Nies, T. (2013). Constraints of the PROV Data Model. W3C Recommendation, 30 April 2013. http://www.w3.org/TR/2013/REC-prov-constraints-20130430/
- type: standard (W3C Recommendation)
- tier: T1
- copyright: FR (see common note)
- read-copy: https://www.w3.org/TR/2013/REC-prov-constraints-20130430/ (publisher version; library/prov-constraints_w3c_2013.html)
- found: 2026-11-08 direct (W3C TR), from prov-overview_w3c_2013
- areas: P0-11
- summary: Defines when a set of PROV statements is valid: definitions and inferences that expand statements to a normal form,
  uniqueness constraints, event-ordering constraints (e.g. generation precedes usage and invalidation; start precedes end), and impossibility / type constraints;
  validity is decided on the normalised form, and two documents are equivalent if their normal forms coincide.
- concepts: valid provenance; normal form / normalisation; inference rules; uniqueness constraints; event ordering (precedes, strictly precedes); impossibility constraints;
  equivalence of PROV instances; validator.

### ro-crate-research-artefacts_soilandreyes_2022
- cite: Soiland-Reyes, S.; Sefton, P.; Crosas, M.; Castro, L. J.; Coppens, F.; Fernández, J. M.; Garijo, D.; Grüning, B.; La Rosa, M.; Leo, S.; Ó Carragáin, E.; Portier, M.; Trisovic, A.; RO-Crate Community; Groth, P.; Goble, C. (2022). Packaging research artefacts with RO-Crate. Data Science 5(2):97–138. doi:10.3233/DS-210053
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://arxiv.org/pdf/2108.06503 (preprint of the same article)
- found: 2026-11-08 Crossref "Packaging research artefacts with RO-Crate"
- areas: P0-11, P0-12
- summary: Describes RO-Crate, a lightweight way to package research artefacts (data, software, workflows) with machine-readable metadata
  in a single JSON-LD file (ro-crate-metadata.json) using Schema.org terms, realising the earlier "Research Object" concept with a small technology stack.
  An RO-Crate is a structured archive of everything that contributed to a result, with identifiers, provenance, relations and annotations;
  the crate is independent of the archive format used to store it (BagIt, OCFL, git, ZIP) and is referenced by a persistent identifier.
  Profiles specialise crates for particular uses; the paper surveys uses in several domains, including regulatory sciences.
- concepts: Research Object (RO); RO-Crate; RO-Crate Metadata File (JSON-LD); Schema.org; root data entity; data entities and contextual entities;
  "just enough" Linked Data; profiles; packaging independence (BagIt, OCFL, ZIP); persistent identifier (PID); FAIR.
- inputs/outputs: a directory of research artefacts + metadata → a self-describing package.
- stated-limitations: deliberately light on formal semantics; validation and profile conformance depend on community profiles.
- follow-up: workflow-run-provenance-ro-crate_leo_2024; BagIt RFC 8493; OCFL specification; Research Object model (Bechhofer et al. 2013).

### workflow-run-provenance-ro-crate_leo_2024
- cite: Leo, S.; Crusoe, M. R.; Rodríguez-Navas, L.; Sirvent, R.; Kanitz, A.; De Geest, P.; Wittner, R.; Pireddu, L.; Garijo, D.; Fernández, J. M.; Colonnelli, I.; Gallo, M.; Ohta, T.; Suetake, H.; Capella-Gutierrez, S.; de Wit, R.; Kinoshita, B. P.; Soiland-Reyes, S. (2024). Recording provenance of workflow runs with RO-Crate. PLOS ONE 19(9):e0309210. doi:10.1371/journal.pone.0309210
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0309210&type=printable (publisher version)
- found: 2026-11-08 Crossref "Recording provenance of workflow runs with RO-Crate"
- areas: P0-11
- summary: Defines three nested RO-Crate profiles for execution provenance:
  Process Run Crate (execution of one or more tools: the software application and its run as an action with instrument, agent, inputs/objects,
  outputs/results, start and end times), Workflow Run Crate (a run orchestrated by a predefined workflow, the workflow as the instrument),
  and Provenance Run Crate (adds the internal steps of the workflow run, tool-level executions and parameter values).
  Reviews earlier PROV-based workflow models (ProvONE, OPMW, D-PROV, wfprov/wfdesc) and states their limits (extensions not mutually interoperable,
  little cross-system adoption); describes a mapping from the profiles to W3C PROV.
  Reports that several workflow management systems export the format, so runs from different systems can be compared.
- concepts: retrospective provenance (execution trace) vs prospective provenance (workflow plan); Process / Workflow / Provenance Run Crate;
  Schema.org CreateAction / instrument / object / result / agent; formal parameters vs actual values; tool and step executions;
  granularity levels; mapping to PROV; interoperability across workflow systems.
- inputs/outputs: a computation run (plan, inputs, outputs, parameters, timestamps, software and versions) → a packaged, machine-readable provenance record.
- stated-limitations: profile adoption differs between systems; level of detail recorded depends on what each system can capture.
- follow-up: ProvONE (DataONE provenance model); wfprov/wfdesc (Belhajjame et al. 2015); CWLProv (Khan et al. 2019, GigaScience).

## Software source-code archival and intrinsic identifiers

### software-heritage-why-how_dicosmo_2017
- cite: Di Cosmo, R.; Zacchiroli, S. (2017). Software Heritage: Why and How to Preserve Software Source Code. iPRES 2017, 14th International Conference on Digital Preservation, Kyoto, pp. 1–10. hal-01590958
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://hal.science/hal-01590958/file/ipres-2017-software-heritage.pdf (HAL author version)
- found: 2026-11-08 HAL API title "Software Heritage" + author Di Cosmo
- areas: P0-11, P2-12
- summary: Argues that source code is the only representation of software carrying human-readable knowledge and must be a first-class object
  of digital preservation, together with its development history.
  States the archive's core principles: transparency and exclusive use of free/open-source components (one must know the inner workings of
  every tool used to run an archive), replication and diversification at all levels (geographic mirrors, different technologies, multiple institutions),
  multi-stakeholder non-profit governance (a single for-profit entity is said not to give sufficient durability guarantees),
  intrinsic identifiers computed from the object itself (cryptographic hashes) that support integrity checks without a registry,
  and a uniform data model across hosting platforms; it focuses on source code only and leaves executables to other initiatives.
  Describes the data model as a Merkle DAG over contents, directories, revisions, releases and snapshots of origins, which deduplicates identical objects,
  and the use of these identifiers for reproducibility (pinpointing exactly which source code a result was produced with).
- concepts: source code as preservation object; development history; intrinsic vs extrinsic identifiers; cryptographic hash identifiers;
  Merkle DAG; deduplication; origin; visit; snapshot; replication all the way down; mirrors; transparency of preservation tooling.
- reported-results: archive size as stated in 2017 (more than 3 billion unique source files and 700 million commits).
- stated-limitations: early phase; metadata and provenance of origins still incomplete; preserving build/run environments is a separate problem.
- follow-up: identifiers-software-source-preservation_dicosmo_2018; Rosenthal et al. on threats to long-term storage; swhid-specification-v12_swhid_2025.

### identifiers-software-source-preservation_dicosmo_2018
- cite: Di Cosmo, R.; Gruenpeter, M.; Zacchiroli, S. (2018). Identifiers for Digital Objects: the Case of Software Source Code Preservation. iPRES 2018, 15th International Conference on Digital Preservation, Boston. hal-01865790
- type: conference
- tier: T2
- copyright: FR
- read-copy: https://hal.science/hal-01865790/file/main.pdf (HAL author version)
- found: 2026-11-08 HAL API "identifiers digital objects software source code"
- areas: P0-11, P0-12
- summary: Distinguishes "digital identifiers of objects" (DIOs, e.g. DOI, ARK, handles: registry-based, extrinsic, resolvable)
  from "identifiers for digital objects" (IDOs: intrinsic, computed from the object, guaranteeing the identified content never changes,
  verifiable without third parties). Argues both are needed (DIOs for citation and metadata, IDOs for integrity and reproducibility).
  Surveys identifier schemes and presents the scheme swh:1:<type>:<hash> with types cnt (content), dir (directory), rev (revision), rel (release), snp (snapshot),
  based on the Merkle structure of version-control data, with qualifiers for context (origin, lines).
- concepts: intrinsic persistent identifier; extrinsic identifier; DIO vs IDO; integrity by construction; Merkle DAG; content / directory / revision / release / snapshot;
  contextual qualifiers; persistence independent of administrative processes; hash collision considerations.
- stated-limitations: SHA-1 collision concerns noted; resolution depends on an archive holding the objects.
- follow-up: swhid-specification-v12_swhid_2025; Juty et al. on persistent identifiers; DOI/ARK schemes (P0-12).

### swhid-specification-v12_swhid_2025
- cite: SWHID.org (2025). SoftWare Hash IDentifier (SWHID) Specification, version 1.2 (Publicly Available Specification used as the starting point of ISO/IEC 18670:2025). https://www.swhid.org/specification/v1.2/
- type: standard (community specification)
- tier: T1
- copyright: OL:Community-Spec-1.0
- read-copy: https://www.swhid.org/specification/v1.2/ (clauses 0, 1, 3, 4, 5, 6 saved via pandoc to library/swhid-specification-v12_swhid_2025.txt)
- found: 2026-11-08 WebSearch "ISO/IEC 18670 SWHID Software Hash Identifier standard published 2025"
- areas: P0-11, P0-12, P2-12
- summary: Specifies identifiers computed with cryptographic hash functions directly from software artifacts, by anyone holding a copy.
  Core identifiers swh:1:<object_type>:<40 hex digits> for contents, directories, revisions, releases and snapshots (hashes computed over objects with headers,
  compatible with the object model of a widely used distributed version-control system); qualified identifiers add context
  (origin URL, visit snapshot, anchor, path, line ranges).
  Collision-prone (SHA-1 attack) files are detected and get no valid identifier. Resolution (retrieving the object) is out of scope.
- concepts: SWHID; core identifier; qualified identifier; object types cnt/dir/rev/rel/snp; scheme version; origin / visit / anchor / path / lines qualifiers;
  SHA-1 with collision detection; intrinsic identification; resolution out of scope.
- related: ISO/IEC 18670:2025 Information technology — SoftWare Hash IDentifier (SWHID) Specification V1.2 (edition 1, JTC 1, adopted via the PAS procedure, published 2025-04-23; PW at iso.org/standard/89985.html).

## FAIR principles for data and software

### fair-guiding-principles_wilkinson_2016
- cite: Wilkinson, M. D.; Dumontier, M.; Aalbersberg, IJ. J.; et al. (2016). The FAIR Guiding Principles for scientific data management and stewardship. Scientific Data 3:160018. doi:10.1038/sdata.2016.18
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.nature.com/articles/sdata201618.pdf (publisher version)
- found: 2026-11-08 Crossref "FAIR Guiding Principles for scientific data management and stewardship"
- areas: P0-11, P0-05, P0-12
- summary: Fifteen guiding principles making data and metadata Findable (F1 globally unique persistent identifier; F2 rich metadata; F3 metadata include the data identifier;
  F4 registered or indexed), Accessible (A1 retrievable by identifier over a standardised protocol, A1.1 open/free/universal, A1.2 authentication/authorisation where needed;
  A2 metadata remain accessible when data are gone), Interoperable (I1 formal shared knowledge-representation language; I2 FAIR vocabularies; I3 qualified references)
  and Reusable (R1 richly described; R1.1 clear usage licence; R1.2 detailed provenance; R1.3 domain community standards).
  Emphasises machine-actionability and states the principles are not a standard or technology but steps along a path; they apply to data, metadata and other digital objects.
- concepts: FAIR; findability; accessibility; interoperability; reusability; machine-actionability; persistent identifier; metadata persistence (A2);
  provenance as a reuse requirement (R1.2); data stewardship; FAIR vocabularies.
- stated-limitations: principles, not implementation choices; degree of FAIRness is a continuum.
- follow-up: fair-principles-research-software_barker_2022; FAIR maturity indicators (Wilkinson et al. 2019); FAIR in metrology (gap).

### fair-principles-research-software_barker_2022
- cite: Barker, M.; Chue Hong, N. P.; Katz, D. S.; Lamprecht, A.-L.; Martinez-Ortiz, C.; Psomopoulos, F.; Harrow, J.; Castro, L. J.; Gruenpeter, M.; Martinez, P. A.; Honeyman, T. (2022). Introducing the FAIR Principles for research software. Scientific Data 9:622. doi:10.1038/s41597-022-01710-x
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.nature.com/articles/s41597-022-01710-x.pdf (publisher version)
- found: 2026-11-08 Crossref "Introducing the FAIR Principles for research software"
- areas: P0-11
- summary: Adapts FAIR to software (FAIR4RS, from an RDA/FORCE11/ReSA working group).
  Adds identifiers for granularity levels (F1.1) and for each version (F1.2); A2 metadata accessible after the software is gone;
  interoperability redefined as reading/writing/exchanging data per community standards (I1) and qualified references to other objects (I2);
  reusability requires a clear licence (R1.1), detailed provenance (R1.2), qualified references to other software i.e. dependencies (R2), and community standards (R3).
  Discusses how software differs from data (executable, dependency chains, frequent versions, rapid obsolescence).
- concepts: FAIR4RS; research software; version identifiers; granularity of components; software provenance; dependency references; software licence; software metadata.
- stated-limitations: principles are aspirational; adoption guidelines and metrics left to follow-up work.
- follow-up: software-citation-principles (Smith, Katz, Niemeyer 2016, PeerJ CS, doi:10.7717/peerj-cs.86); CodeMeta; SWHID for version-level identifiers.

## Preservation metadata, packaging and fixity

### premis-data-dictionary-v3_premis_2015
- cite: PREMIS Editorial Committee (2015). PREMIS Data Dictionary for Preservation Metadata, version 3.0 (June 2015, revised November 2015). Library of Congress. http://www.loc.gov/standards/premis
- type: standard (community data dictionary)
- tier: T1
- copyright: FR (no licence statement; maintained by an international editorial committee, hosted by the Library of Congress)
- read-copy: https://www.loc.gov/standards/premis/v3/premis-3-0-final.pdf (publisher version)
- found: 2026-11-08 direct (Library of Congress PREMIS site), lead from oais-reference-model_ccsds_2024 (PDI)
- areas: P0-11, P0-12
- summary: Implementable "semantic units" for the preservation metadata a repository needs to keep digital objects usable and authentic,
  translating OAIS PDI into concrete fields. Data model with four entities: Object (categories Intellectual Entity, Representation, File, Bitstream;
  with fixity, format, size, creating application, significant properties, storage, relationships), Event (actions such as ingest, fixity check, migration, validation,
  with date/time, outcome and detail), Agent (people, organisations, software — v3 adds agentVersion for software agents), and Rights (statements and granted permissions).
  Version 3 repositions Environments (hardware and software needed to use an object) as Objects so they can themselves be described and preserved,
  adds physical objects, and adds preservationLevelType and eventDetailInformation.
- concepts: preservation metadata; semantic unit; Object / Intellectual Entity / Representation / File / Bitstream; Event; Agent; Rights; fixity (messageDigestAlgorithm, messageDigest);
  format registry linkage; significant properties; environment as object; relationships (structural, derivation, dependency); linking identifiers; preservation level;
  core vs optional; mandatory/repeatable flags (M/O, R/NR).
- stated-limitations: implementation-neutral (schema and serialisation separate); does not cover descriptive metadata or format-specific technical metadata in detail.
- follow-up: PREMIS XML schema 3.0; PREMIS OWL ontology; PREMIS and PROV mappings (gap).

### bagit-packaging-format_kunze_2018
- cite: Kunze, J.; Littman, J.; Madden, E.; Scancella, J.; Adams, C. (2018). The BagIt File Packaging Format (V1.0). RFC 8493, Independent Submission, Informational. doi:10.17487/RFC8493
- type: standard (IETF RFC, informational)
- tier: T1
- copyright: FR (IETF Trust Legal Provisions, BCP 78)
- read-copy: https://www.rfc-editor.org/rfc/rfc8493.txt (publisher version; library/bagit-packaging-format_kunze_2018.txt)
- found: 2026-11-08 lead from ro-crate-research-artefacts_soilandreyes_2022 (packaging options)
- areas: P0-11, P2-12
- summary: Hierarchical file-layout convention ("bag") for storing and transferring arbitrary digital content without knowing the payload's internal semantics.
  A bag has a declaration file (version, tag-file encoding), a payload directory, payload manifests listing a checksum per payload file for one or more named algorithms,
  optional tag manifests over the tag files, optional bag metadata (bag-info.txt, e.g. Payload-Oxum = octet count and file count), and an optional fetch file
  listing payload to be retrieved from URLs. Defines "complete" (all required elements present) and "valid" (complete, and every checksum verifies) bags.
- concepts: bag; payload; tag files; bag declaration; payload manifest; tag manifest; checksum algorithms (e.g. SHA-512); bag-info metadata; Payload-Oxum;
  fetch.txt (holey bags); complete vs valid bag; fixity verification on transfer.
- stated-limitations: security considerations (special directory characters, control of fetch URLs and sizes, attacks on payload content);
  practical interoperability issues (file-name normalisation, Windows vs Unix naming, legacy checksum tools); no semantics for the payload.
- follow-up: OCFL (Oxford Common File Layout) specification; ro-crate-research-artefacts_soilandreyes_2022.

### levels-digital-preservation-matrix_ndsa_2019
- cite: NDSA Levels of Preservation Revisions Working Group (2019). Levels of Digital Preservation Matrix V2.0 (October 2019), with Implementation Guide and Working Definitions. National Digital Stewardship Alliance. https://osf.io/2mkwx/
- type: report (community guideline)
- tier: T3
- copyright: OL:CC-BY-4.0 (OSF project licence)
- read-copy: https://osf.io/download/qd54c/ (matrix, B/W); https://osf.io/download/vnc32/ (implementation guide; library/levels-digital-preservation-implementation_ndsa_2019.pdf)
- found: 2026-11-08 WebSearch "NDSA Levels of Digital Preservation version 2.0"; OSF API node qgz98
- areas: P0-11
- summary: A tiered matrix for building and self-assessing the technical side of a digital preservation programme:
  five functional areas (Storage, Integrity, Control, Metadata, Content) × four levels (1 know, 2 protect, 3 monitor, 4 sustain your content).
  Examples: two complete copies in separate locations (L1) up to at least three copies in places with different disaster threats and storage diversification (L4);
  generate/verify integrity information on receipt, on copying, at fixed intervals and on events, with documented verification and repair;
  define and log human and software agents allowed to read/write/move/delete; inventory and metadata standards, recording preservation actions with dates;
  document and verify file formats, monitor obsolescence, and perform migration, normalisation or emulation.
  Translations exist (French, German, Spanish, Portuguese, Turkish, Finnish, Arabic).
- concepts: levels of preservation; copies and geographic separation; storage diversification; obsolescence tracking; integrity (fixity) information; write-blockers;
  audit of fixity; access/action logs; inventory; metadata types (administrative, technical, descriptive, preservation, structural); format identification and verification;
  migration, normalisation, emulation.
- stated-limitations: covers technical aspects only, not organisational policy or funding; levels are not a certification.

## Record integrity, retention and archiving of quality records (regulatory concepts)

Cross-references (not duplicated here): ISO 9001:2015 clause 7.5 documented information (areas/P0-01 iso-9001-qms-requirements_iso_2015);
ISO/IEC 17025:2017 technical records and control of data (areas/P0-05 iso-iec-17025_iso_2017); 21 CFR Part 11 (areas/P0-05 cfr21-part11-electronic-records_fda_2026);
FAIR, PPAP and AS9102 retention periods (areas/P0-01).

### gmp-annex11-computerised-systems_ec_2011
- cite: European Commission (2011). EudraLex Volume 4, Good Manufacturing Practice, Annex 11: Computerised Systems (revision 1, in force since 30 June 2011). SANCO/C8/AM/sl/ares(2010)1064599.
- type: standard (regulatory guideline)
- tier: T1
- copyright: FR (EU Commission document; reuse of Commission documents is generally authorised with acknowledgement)
- read-copy: https://health.ec.europa.eu/system/files/2016-11/annex11_01-2011_en_0.pdf (publisher version)
- found: 2026-11-08 direct (EudraLex Volume 4), lead from the record-retention hand-off
- areas: P0-11, P0-01
- scope-note: pharmaceutical GMP; recorded for its general computerised-record concepts, which transfer to quality records of any regulated manufacturer.
- summary: Short principle-based guideline for computerised systems that replace manual operations in GMP.
  Relevant clauses: risk-based validation; checks that data are not altered in value or meaning when migrated to another format or system (4.8);
  built-in checks on data entry and exchange (5, 6); data storage secured physically and electronically, checked for accessibility, readability and accuracy,
  with access ensured throughout the retention period, and regular verified back-ups (7); clear printed copies (8);
  risk-based audit trails recording changes and deletions with reasons (9); change and configuration management (10); periodic evaluation (11);
  access control recording operator identity with date and time (12); electronic signatures permanently linked to their records with time and date (14);
  business continuity (16); archiving: archived data checked for accessibility, readability and integrity, and the ability to retrieve them ensured and tested
  whenever the system (equipment or programs) changes (17).
- concepts: computerised system; validation; data migration integrity; data storage and retention period; back-up and restore verification; audit trail;
  change and configuration management; periodic evaluation; electronic signature linked to record; business continuity; archiving with retrievability testing after system changes.
- stated-limitations: principles only; extent of controls left to risk assessment.
- related: revision drafts of Annex 11 and of Chapter 4 (Documentation), plus a new Annex 22, were published for consultation on 2025-07-07 (consultation closed 2025-10-07;
  adoption status on 2026-11-08 not confirmed — https://health.ec.europa.eu/consultations/stakeholders-consultation-eudralex-volume-4-good-manufacturing-practice-guidelines-chapter-4-annex_en);
  21 CFR Part 11 (P0-05); PIC/S PI 041-1; MHRA GxP data integrity guidance.

### gxp-data-integrity-guidance_mhra_2018
- cite: Medicines and Healthcare products Regulatory Agency (2018). 'GXP' Data Integrity Guidance and Definitions, Revision 1, March 2018. MHRA, London.
- type: standard (regulatory guidance)
- tier: T1
- copyright: FR (UK government publication; no licence statement in the PDF)
- read-copy: https://assets.publishing.service.gov.uk/media/5aa2b9ede5274a3e391e37f3/MHRA_GxP_data_integrity_guide_March_edited_Final.pdf (publisher version)
- found: 2026-11-08 direct (gov.uk), lead from gmp-annex11-computerised-systems_ec_2011 (data-integrity guidance family)
- areas: P0-11, P0-01, P0-05
- scope-note: pharmaceutical/clinical/laboratory GxP; recorded for definitions that apply to any regulated measurement record.
- summary: Definitions and expectations for data integrity across GxP.
  Data = original records and true copies, including source data and metadata and all subsequent transformations and reports, allowing full reconstruction and evaluation of the activity;
  data should be ALCOA (attributable, legible and permanent, contemporaneous, original or certified true copy, accurate) and complete, consistent, enduring and available.
  Raw data that are dynamic (electronic, re-processable) should remain available in that state; paper printouts of dynamic records are not raw data.
  Data processing must keep user-defined parameters traceable to raw data with attribution, and audit trails plus retained records must allow reconstruction of all processing,
  including repeated processing with progressively modified parameters.
  Retention distinguishes archive (protected long-term storage for verification) from backup (disaster recovery); archives must allow recovery and readability of data and metadata
  for the whole retention period, with validated electronic archiving and periodic checks that legacy systems still support review;
  when legacy software can no longer be supported, keeping it (e.g. in a virtual environment) or migrating to a format that keeps as many "true copy" attributes as possible,
  trading long-term accessibility against loss of dynamic functionality (interrogation, trending, re-processing).
- concepts: data integrity; ALCOA / ALCOA+ (complete, consistent, enduring, available); raw (source) data; metadata; data governance; data lifecycle; static vs dynamic records;
  original record and true copy; data processing traceability; reprocessing visibility; audit trail; data retention; archive vs backup; legacy systems; virtualisation of legacy software;
  format migration with loss of dynamic functionality; hybrid records.
- related: PIC/S PI 041-1 (data-management-integrity-pi041_pics_2021); EU GMP Annex 11; OECD GLP guidance; WHO data integrity guidance (not yet recorded).

### data-management-integrity-pi041_pics_2021
- cite: PIC/S (2021). Good Practices for Data Management and Integrity in Regulated GMP/GDP Environments. PI 041-1, 1 July 2021. Pharmaceutical Inspection Co-operation Scheme, Geneva.
- type: standard (inspectorate guidance)
- tier: T1
- copyright: FR (© PIC/S 2021; notice prohibits reproduction for commercial purposes and allows internal reproduction with acknowledgement — terms on copying the text only)
- read-copy: https://picscheme.org/docview/4234 (publisher version)
- found: 2026-11-08 direct (PIC/S publications), lead from gxp-data-integrity-guidance_mhra_2018
- areas: P0-11, P0-01
- scope-note: pharmaceutical GMP/GDP inspection guidance; recorded for record-management concepts that transfer.
- summary: Inspectorate guidance on data governance (risk-based, by data criticality and data risk), organisational influences (quality culture),
  ALCOA+ principles, true copies, paper and electronic record controls, and specific expectations for computerised systems.
  On storage and archival: stored data must include the entire original data and all relevant metadata including audit trails, through a validated process;
  true copies of dynamic electronic records must preserve the full content and meaning; data must stay readable for the whole regulatory retention period even after software
  is updated or replaced, which may require maintaining suitable software and hardware; archive copies kept in a separate, remote location; restore procedures regularly tested;
  retirement of a system must preserve continued readability (e.g. transfer to another system).
  Lists, per expectation, the risks inspectors check.
- concepts: data management; data governance system; data criticality; data risk; quality culture; ALCOA+; good documentation practices (GdocP); true copy;
  dynamic vs static records; metadata retention for reconstruction; backup vs archive; restore testing; superseded/legacy system data access; system retirement.

## Long-term archiving of engineering product data and archival formats (standards, PW)

### lotar-en9300-series_asd_2026
- cite: EN 9300 series, Aerospace series — LOTAR — LOng Term Archiving and Retrieval of digital technical product documentation such as 3D, CAD and PDM data
  (ASD-STAN / CEN; with prostep ivip and PDES, Inc.). Current parts per the Slovak portal (STN adoption date): -001 Structure (2024; STN 2025-01); -002 Requirements (2018);
  -003 Fundamentals and concepts (2026, supersedes 2012; editorial revision); -004 Description methods (2013); -005 Authentication and verification (2017);
  -007 Terms and definitions (2025); -010 Overview data flow (2026); -011 data preparation, -012 Ingest, -013 Archival storage, -014 Retrieval, -015 Removal (all 2013);
  -100 Common concepts for 3D mechanical CAD (2026); -110 CAD 3D explicit geometry (2018); -115 explicit CAD assembly structure; -120 3D explicit geometry with graphic PMI (2024);
  -121 semantic representation of 3D explicit geometry with PMI (2024); -125 assembly structure with graphic PMI (2024); -200 product structure (2018); -210 product management data "as designed" view (2026).
  (status: current)
- copyright: PW
- scope: Per the free STN previews of parts 003 and 005: part 003 specifies fundamentals and concepts for long-term preservation of digital product and technical data,
  with the series covering regulatory and business requirements and domain methods extensible to future archive formats; it normatively references ISO 14721 (OAIS) and EN 9300-007.
  Part 005 describes fundamentals of authentication and of verifying the integrity of digital documents and their content during archiving and retrieval;
  the data-domain parts (EN 9300-x00) specify qualification measures (validation properties) for the content.
  The reference-process parts follow the OAIS functions (ingest, archival storage, retrieval, removal).
- governs: long-term archiving and retrieval of the CAD/PMI/PDM definition data an inspection is made against (including semantic PMI per -121), and authentication/verification of archived content.
- related: ISO 14721 (OAIS); ISO 10303-242 (STEP AP242, areas/P0-03); NAS 9300 (US designation of the same series); VDA 4958 (automotive long-term archiving, lead in P0-03).
- source-of-info: https://normy.normoff.gov.sk/norma/143261/ (and /nahlad preview, library/lotar-fundamentals-en9300-003-preview_asd_2026.pdf);
  https://normy.normoff.gov.sk/norma/126292/ (and /nahlad, library/lotar-authentication-en9300-005-preview_asd_2017.pdf); Slovak portal API query name="EN 9300" (24 records).
- purchase: Slovak portal lists the parts as purchasable online (price not shown in the API); checked 2026-11-08.

### iso-15489-1-records-management_iso_2016
- cite: ISO 15489-1:2016 Information and documentation — Records management — Part 1: Concepts and principles (2nd edition, status: current; Swedish adoption SS-ISO 15489-1:2016 IDT)
- copyright: PW
- scope: Per the free SIS preview (scope, terms, clause 4): concepts and principles for creating, capturing and managing records of any structure or form, in any business
  or technological environment, over time: records, records metadata and records systems; policies, responsibilities, monitoring and training; recurrent analysis of business
  context and records requirements; records controls; processes for creating, capturing and managing records.
  Principles: records are authoritative evidence when they have authenticity, reliability, integrity and useability; records = content + metadata describing context, content,
  structure and management through time; decisions on records are based on risk assessment of business activities in legal and regulatory context; no normative references.
- governs: general records-management concepts for inspection reports and their supporting data as business records (retention, disposition, metadata over time).
- related: replaces ISO 15489-1:2001; ISO/TR 15489-2:2001 (guidelines; current status not checked); ISO 23081 (records metadata); ISO 30300 series (management systems for records); ISO 16175 (records software).
- source-of-info: https://www.sis.se/en/produkter/standardization/information-sciences-publishing/information-sciences/ssiso1548912016/ ; preview https://www.sis.se/api/document/preview/920396/ (library/records-management-iso15489-1-preview_iso_2016.pdf)
- purchase: SIS (Sweden), 1 250 SEK (PDF or paper), checked 2026-11-08.

### iso-19005-pdfa_iso_2020
- cite: ISO 19005 series, Document management — Electronic document file format for long-term preservation (PDF/A): Part 1 (2005, PDF/A-1), Part 2 (2011, PDF/A-2), Part 3 (2012, PDF/A-3, allows embedded files of any type) — dates of parts 1–3 from general knowledge, not verified;
  Part 4:2020 Use of ISO 32000-2 (PDF/A-4) (edition 1, approved 2020-11-17, status: current; a revision is reported in progress)
- copyright: PW
- scope: Per the SIS page for Part 4: use of PDF 2.0 (ISO 32000-2) to preserve the static visual representation of page-based electronic documents over time,
  also allowing other content as embedded files or attachments; conversion processes, rendering implementation, storage media and hardware/OS requirements are out of scope.
  Per search-result summaries (not verified on a store page): Part 4 adds a conformance level for engineering documents with interactive 3D content (PDF/A-4e).
- governs: archival rendition of human-readable inspection reports (and, via embedded files, machine-readable payloads such as the PDF/A-3 DCC approach recorded in P0-05).
- related: ISO 32000-2 (PDF 2.0); pdfa3-dcc_boschung_2021 (areas/P0-05); format-sustainability-factors_loc_2026 (LoC holds format descriptions for PDF/A).
- source-of-info: https://www.sis.se/en/produkter/information-technology-office-machines/applications-of-information-technology/it-applications-in-information-documentation-and-publishing/iso-19005-42020/
- purchase: SIS (Sweden), 1 958 SEK (PDF or paper), checked 2026-11-08.

### format-sustainability-factors_loc_2026
- cite: Library of Congress (2025). Sustainability of Digital Formats: Planning for Library of Congress Collections — Sustainability Factors (web page, last updated 2025-02-14). https://www.loc.gov/preservation/digital/formats/sustain/sustain.shtml
- type: web (national library guidance)
- tier: T3
- copyright: PD (US federal government work)
- read-copy: https://www.loc.gov/preservation/digital/formats/sustain/sustain.shtml (library/format-sustainability-factors_loc_2026.html, .txt)
- found: 2026-11-08 direct (loc.gov digital formats site)
- areas: P0-11, P0-05
- summary: Factors that affect whether a digital format can preserve content as an authentic resource for future users, independent of the content type.
  The page lists seven; six are recorded here (one is left out under the project's IP rules):
  disclosure (complete specifications and validation tools exist and are accessible), adoption (use by creators, disseminators and users as master, delivery and interchange format),
  transparency (open to direct analysis with basic tools; text in standard encodings such as UTF-8; encryption incompatible and compression inhibiting, except for transmission),
  self-documentation (metadata needed to render and understand the content embedded in the object), external dependencies (on particular hardware, OS or software for rendering),
  and technical protection mechanisms (formats bound to a carrier or device, or restricting copying/migration, are unsuitable).
  Separate "quality and functionality" factors depend on the content category; the site also holds per-format descriptions.
- concepts: format sustainability; disclosure; adoption; transparency; self-documentation; external dependencies; technical protection mechanisms; significant characteristics;
  master vs delivery format; normalisation and migration.
- follow-up: per-format descriptions on the same site (e.g. for 3D/CAD formats, scientific data and volumetric image formats — not yet checked); Lorie 2001 (JCDL) on long-term preservation.

## Software in measurement: identification, logging and data storage (legal-metrology concepts)

### software-controlled-instruments-d31_oiml_2023
- cite: OIML (2023). General requirements for software controlled measuring instruments. OIML D 31, Edition 2023 (E). International Organization of Legal Metrology, Paris.
- title-orig: Exigences générales pour les instruments de mesure contrôlés par logiciel (French title)
- type: standard (international document, informative)
- tier: T1
- copyright: FR (free download from OIML)
- read-copy: https://www.oiml.org/en/files/pdf_d/d031-e23.pdf (publisher version)
- found: 2026-11-08 direct (OIML publications), lead from the hand-off on software in measurement records
- areas: P0-11, P0-06
- scope-note: legal metrology (instruments under legal control); recorded for its general concepts on identifying measurement software and protecting stored measurement data.
- summary: Guidance for writing OIML Recommendations on software-controlled measuring instruments: risk assessment, software requirements, type evaluation and verification,
  with two examination levels (normal / extended) and named validation methods (documentation analysis, functional testing, code inspection/walkthrough, software module testing, data-flow analysis).
  Requires that legally relevant software modules be unambiguously and uniquely identified (software identification = readable characters such as name, version, checksum),
  accessible for checking while in service; algorithms correct with no hidden functions; evidence and prevention of intervention (audit trail of events and parameter changes);
  consistent timestamps; separation of legally relevant from non-relevant software and defined interfaces; protected, complete and automatically stored measurement data
  and protected data transmission; compatibility of operating systems and hardware; maintenance, software updates (traced vs verified update) and re-configuration; remote verification.
  Annex B gives an example software test report.
- concepts: legally relevant software; software identification (name, version, checksum); software separation; audit trail; evidence of intervention;
  protection of stored data; completeness of stored data; data transmission integrity; timestamps; traced update vs verified update; type evaluation; verification;
  examination levels; validation methods (AD, VFTSw, VFTM, CIWT, SMT, DFA); configuration management.
- related: WELMEC Guide 7.2 (European software guide for Measuring Instruments Directive instruments; not yet recorded); OIML D 31:2019 (previous edition); ISO/IEC/IEEE 12207.

## FAIR and traceable measurement data (metrology-specific)

### fair-traceable-data-sets-case-study_dorst_2023
- cite: Dorst, T.; Gruber, M.; Vedurmudi, A. P.; Hutzschenreuter, D.; Eichstädt, S.; Schütze, A. (2023). A case study on providing FAIR and metrologically traceable data sets. Acta IMEKO 12(1), article 5, 1–6. (Conference version: IMEKO TC6 M4Dconf 2022, Berlin, doi:10.21014/tc6-2022.003.)
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0
- read-copy: https://acta.imeko.org/index.php/acta-imeko/article/download/1401/2784 (publisher version)
- found: 2026-11-08 Crossref "FAIR data metrology measurement digital transformation reproducible"; WebSearch for the PDF
- areas: P0-11, P0-12, P0-05
- summary: NMI (PTB) and university authors restructure an existing industrial testbed data set (lifetime test of an electromechanical cylinder, 24 sensors) so that it is FAIR
  and metrologically traceable: a hierarchical HDF5 container with metadata attached to every group and data set; units and quantities in a machine-readable SI representation (D-SI);
  semantic descriptors from ontologies for quantity kinds and sensors; calibration-derived uncertainty as the traceability link; top-level metadata in JSON (Dublin Core terms, DOI from a public repository,
  temporal coverage, size). Argues that metrological metadata (unit, quantity type, uncertainty, traceability to standards) are needed beyond plain FAIR for measurement data.
- concepts: FAIR digital object; metrological traceability of data; D-SI (digital SI); machine-readable units and uncertainty; HDF5 hierarchical container; top-level metadata;
  semantic descriptors / ontologies (e.g. quantity kinds); persistent identifier (DOI); research data management for industrial measurement data.
- inputs/outputs: raw sensor recordings + calibration information → a versioned, self-describing, citable data set.
- stated-limitations: single case study; no single metadata scheme covers all needed concepts, so several schemes are combined.
- follow-up: D-SI guide (dsi-guide_hutzschenreuter_2020, in library/ from another area); "A framework for traceable storage and curation of measurement data" (Measurement: Sensors 2021, BW);
  CGPM 2026 resolution on digital transformation of the metrology system (doi:10.59161/cgpm2026res3e).

### cgpm-2026-resolution3-digital-transformation_bipm_2026
- cite: CGPM (2026). Resolution 3 of the 28th meeting of the General Conference on Weights and Measures: On the further digital transformation of the global metrology system. BIPM. doi:10.59161/CGPM2026RES3E
- type: standard (intergovernmental resolution)
- tier: T1
- copyright: FR (BIPM web page)
- read-copy: https://www.bipm.org/en/cgpm-2026/resolution-3 (publisher version; library/cgpm-2026-resolution3-digital-transformation_bipm_2026.html, .txt)
- found: 2026-11-08 Crossref (appeared in results for "FAIR data metrology measurement digital transformation reproducible")
- areas: P0-12, P0-11
- summary: Follows the 2022 CGPM Resolution 2 on digital transformation and the SI. Recognises data as a key asset and the growing incorporation of the FAIR principles into
  government and industrial practice; notes progress on the SI Reference Point, FAIR data and digital certificates; encourages the CIPM to extend the SI Reference Point
  into an authoritative digital framework for machine-actionable unit conversion, to harmonise digital metrological frameworks (standardised exchange formats, knowledge modelling),
  and to advance digital metrology for AI and sensor networks; invites NMIs and others to implement machine-actionable digital information and advanced digital certificates.
- concepts: digital transformation of metrology; FAIR data; SI Reference Point (SI digital framework); machine-actionable units; digital certificates; global digital quality infrastructure; FORUM-MD.
- related: CGPM 2022 Resolution 2; P0-12 (digital calibration certificates, D-SI).

## Snowball pass additions (2026-11-10)

### source-date-epoch-spec_reproduciblebuilds_2017
- cite: Lamb, C.; Luo, X. (2017). SOURCE_DATE_EPOCH specification, revision 1.1 (27 November 2017; revision 1.0 of 1 September 2015). Reproducible Builds project. https://reproducible-builds.org/specs/source-date-epoch/
- type: standard (community specification)
- tier: T3
- copyright: OL:MIT (licence text in the specification's copyright section)
- read-copy: https://reproducible-builds.org/specs/source-date-epoch/ (library/source-date-epoch-spec_reproduciblebuilds_2017.html, .txt)
- found: 2026-11-10 snowball, follow-up of reproducible-builds-supply-chains_lamb_2022
- areas: P0-11, P2-12
- summary: Defines one distribution-agnostic environment variable through which packaging systems pass a build timestamp to upstream build processes,
  so that embedded dates are a function of the source and not of the build time.
  The value is an integer UNIX time, must be deterministic given the source, and should be the last modification time of the source including packaging changes.
  Build processes must use it in place of the current time and must clamp other build-specific timestamps so none is later than it ("timestamp clamping");
  formatting for a user's locale or time zone is deferred to run time.
- concepts: embedded build timestamp; deterministic timestamp; last source modification time; timestamp clamping; changelog- or commit-derived date; locale and time-zone independence.
- inputs/outputs: source or packaging metadata (changelog entry, last commit date) → one timestamp consumed by all build steps → outputs that do not depend on wall-clock time.
- stated-limitations: setting the variable several times in one build is allowed but must not introduce non-determinism; version-control checkouts do not reset file timestamps by themselves.
- follow-up: reproducible-builds.org other specifications (build path prefix map); functional-package-reproducible-scale_malka_2025 (about 15 % of failures from embedded dates).

### secure-supply-chain-guix_courtes_2023
- cite: Courtès, L. (2023). Building a Secure Software Supply Chain with GNU Guix. The Art, Science, and Engineering of Programming 7(1), article 1, 26 pp. doi:10.22152/programming-journal.org/2023/7/1
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://arxiv.org/pdf/2206.14606 (preprint identical to the published layout; library/secure-supply-chain-guix_courtes_2023.pdf, .txt)
- found: 2026-11-10 snowball, follow-up "bootstrappable.org" of reproducible-builds-supply-chains_lamb_2022 and "Courtès 2013 Guix" of functional-software-deployment-model_dolstra_2006 (Crossref title lookup)
- areas: P0-11, P2-12
- summary: Places reproducible builds, bootstrappable builds and provenance tracking in one software-supply-chain model for a source-based functional deployment system.
  Concepts used: builds as pure functions of declared inputs in isolated environments; store names derived from the hash of all inputs as the basis of end-to-end provenance;
  pre-built binaries ("substitutes") accepted only as signed stand-ins for a local build, which anyone can re-check by rebuilding and comparing bit for bit.
  Explains why reproducibility alone does not remove the compiler-trust problem (a reproducible build of a compromised toolchain reproduces the compromise)
  and describes reducing the opaque binary seed at the root of the dependency graph from about 250 MiB to a program of a few hundred bytes (full-source bootstrap, reported as reached in 2022).
  Main contribution: authenticating new revisions of a version-controlled source history (signed commits checked against an authorised-key list carried in the history itself, from a declared "introduction" commit)
  and preventing downgrade attacks by requiring updates to be descendants of the currently deployed revision.
- concepts: software supply chain; functional deployment; input-addressed store; substitutes; independent verification vs attestation; rebuild-and-compare check; challenge against several servers;
  bootstrappable build; binary seed; full-source bootstrap; trusting-trust attack; commit authentication; channel introduction; downgrade attack; teleport attack; transactional upgrade and rollback.
- inputs/outputs: pinned source-history revision + package definitions → environment or system whose provenance is the revision; rebuilt binary → bit-for-bit comparison with a provided one.
- reported-results: commit authentication and downgrade prevention in production for about two years at writing (as stated); bootstrap seed size figures as stated above.
- stated-limitations: threat model excludes a compromised authorised developer key and attacks on the cryptographic primitives; requires the Linux kernel; kernel itself is not part of the reproducible graph.
- implementations-mentioned: GNU Guix; GNU Mes and MesCC; TUF and in-toto discussed as related work (tools → P2-12).
- follow-up: Thompson 1984 (blocked:BW); in-toto (Torres-Arias et al. 2019); Courant, Lepiller, Scherer 2022 "Debootstrapping without archeology" (Programming journal); bootstrappable.org.

### aosp-system-image-reproducibility_poll_2021
- cite: Pöll, M.; Roland, M. (2021). Analyzing the Reproducibility of System Image Builds from the Android Open Source Project. Technical report, Christian Doppler Laboratory for Private Digital Authentication in the Physical World (Digidow), Institute of Networks and Security, Johannes Kepler University Linz, July 2021, 27 pp.
- type: report
- tier: T3
- copyright: FR (no licence statement in the report)
- read-copy: https://www.digidow.eu/publications/2021-poell-tr-reproducibilityaospsystemimages/Poell_2021_ReproducibilityAOSPSystemImages.pdf (author institution copy; library/aosp-system-image-reproducibility_poll_2021.pdf, .txt)
- found: 2026-11-10 snowball, backward from functional-package-reproducible-scale_malka_2025 (ref. [27], "accountable builds")
- areas: P0-11, P2-12
- summary: Introduces "accountable builds" as a relaxed reproducibility criterion for cases where bit-for-bit equality is unattainable by design
  (for example artifacts carrying signatures made with keys a re-builder must not have).
  Two builds are accountable when every difference between them has an identified, explainable origin; unexplained differences break accountability.
  Describes an automated rebuild-compare-classify process over a large operating-system image build, normalising container formats and noise before comparison,
  classifying differences into accountable (signatures, certificates, renamed packages, property files, rendering, licence attribution) and unaccountable ones,
  and deriving a simple weighted change score to track reproducibility over time.
- concepts: deterministic build system; normalisation of build metadata (timestamps, absolute paths, host and user names); stripping vs deterministic derivation of metadata;
  accountable vs unaccountable difference; detachable signature as auxiliary metadata; difference score; noise reduction in binary comparison; reproducibility monitoring over time.
- inputs/outputs: two builds of the same source state → recursive difference report → classified differences and a weighted change metric.
- reported-results: the studied system images were neither fully reproducible nor fully accountable at the time (as stated).
- stated-limitations: change metric described by the authors as trivial; data-format specifications may mandate metadata that a deterministic build must then normalise; closed binary components cannot be verified from source.
- implementations-mentioned: diffoscope (tool → P2-12).
- follow-up: Ren et al. 2018 (ICSE) and 2022 (ASE) automated localisation of unreproducible builds; Randrianaina et al. 2024 (MSR) configuration options and non-reproducible builds.

### in-toto-supply-chain-integrity_torresarias_2019
- cite: Torres-Arias, S.; Afzali, H.; Kuppusamy, T.K.; Curtmola, R.; Cappos, J. (2019). in-toto: Providing farm-to-table guarantees for bits and bytes. 28th USENIX Security Symposium, Santa Clara, pp. 1393–1410. ISBN 978-1-939133-06-9
- type: conference
- tier: T2
- copyright: FR (USENIX open-access proceedings)
- read-copy: https://www.usenix.org/system/files/sec19-torres-arias.pdf (publisher version; library/in-toto-supply-chain-integrity_torresarias_2019.pdf, .txt)
- found: 2026-11-10 snowball, follow-up of reproducible-builds-flossing-teeth_fourne_2023 ("in-toto (Torres-Arias et al. 2019)")
- areas: P0-11, P0-12, P2-12
- summary: Models a software supply chain as a set of steps, each consuming "materials" and producing "products" (both artifacts identified by cryptographic hashes) plus "byproducts" (standard output, error output, return value).
  A project owner signs a "layout" that states which steps must happen, which parties ("functionaries") with which keys may perform them, how many independent parties must agree (threshold),
  and rules on which artifacts each step may create, modify or consume; every party signs "link metadata" recording what its step actually did.
  A verifier receiving the delivered product with layout and links checks signatures, thresholds and the chaining of products to materials, and can run "inspections" on the delivered artifacts.
  Security degrades gradually with key compromise rather than all at once; reproducible builds fit in as several functionaries performing the same build step with a threshold.
- concepts: software supply chain; step; materials / products / byproducts; artifact rules; layout; link metadata; functionary; threshold of independent executions; inspection;
  supply-chain verification vs securing individual steps; graceful degradation under key compromise; farm-to-table guarantee.
- inputs/outputs: signed layout + signed per-step link metadata + delivered artifacts → pass/fail verification of the whole chain.
- reported-results: the authors' deployments could have addressed between 83 % and 100 % of 30 analysed historical supply-chain compromises (as stated).
- stated-limitations: cannot protect against a compromised project-owner layout key; correctness of what a step does is only as good as the rules and inspections declared; requires key management for every functionary.
- implementations-mentioned: in-toto reference implementations; use within a Linux distribution's reproducible-builds effort (tools → P2-12).
- follow-up: SLSA provenance specification (build provenance attestation format; later work); TUF (The Update Framework); W3C PROV mapping of step/material/product (not stated in the paper; open question).

### slsa-build-provenance-v12_openssf_2025
- cite: OpenSSF SLSA community (2025). Supply-chain Levels for Software Artifacts (SLSA) specification v1.2: "Build: Provenance" (predicate type https://slsa.dev/provenance/v1) and "Build: Track Basics" (status: Approved). Open Source Security Foundation. https://slsa.dev/spec/v1.2/build-provenance ; https://slsa.dev/spec/v1.2/build-track-basics (year in slug approximate; v1.0 2023, v1.1 also published)
- type: standard (community specification)
- tier: T3
- copyright: OL:Community-Specification-License-1.0 (as named in the site footer)
- read-copy: https://slsa.dev/spec/v1.2/build-provenance and /build-track-basics (library/slsa-build-provenance-v12_openssf_2025.html/.txt, library/slsa-build-track-basics-v12_openssf_2025.html/.txt)
- found: 2026-11-10 snowball, follow-up of in-toto-supply-chain-integrity_torresarias_2019 (in-toto attestation framework)
- areas: P0-11, P0-12, P2-12
- summary: Defines a build-provenance record as an attestation that a given build platform produced a set of artifacts by executing a stated build definition,
  so that consumers can check the build against expectations and others can rebuild it.
  The record separates the build definition (a parameterised template "buildType", untrusted external parameters that must be verified downstream,
  optional platform-set internal parameters, and resolved dependencies each identified by URI and digest) from run details
  (builder identity representing the trusted closure of the platform, builder dependencies and version, invocation id, start and finish times, byproducts).
  A separate levels document grades builds L0–L3: L1 provenance exists (may be unsigned or incomplete), L2 provenance generated and signed by a hosted platform,
  L3 hardened platform isolating runs and keeping signing secrets from user-defined steps; a reproducible rebuild is named as one acceptable way of producing trustworthy provenance.
- concepts: build provenance; attestation; subject (artifact + digest); predicate type; build definition vs run details; external vs internal parameters; resolved dependencies;
  resource descriptor (uri, digest); builder id as transitive trust closure; byproducts; build levels L0–L3; tamper after vs during build; monotonic minor versions.
- inputs/outputs: build platform execution → signed JSON provenance statement bound to artifact digests → consumer verification against expected build type and parameters.
- stated-limitations: L1 provenance is trivial to bypass or forge (as stated); communication with build caches and the control plane is not captured directly.
- related: in-toto-supply-chain-integrity_torresarias_2019 (statement and attestation framework); W3C PROV (prov-data-model_w3c_2013) as the general provenance model; workflow-run-provenance-ro-crate_leo_2024.
- follow-up: SLSA v1.2 source track; in-toto attestation framework specification.

### nixos-purely-functional-distribution_dolstra_2010
- cite: Dolstra, E.; Löh, A.; Pierron, N. (2010). NixOS: A purely functional Linux distribution. Journal of Functional Programming 20(5–6):577–615. doi:10.1017/S0956796810000195
- type: journal
- tier: T1
- copyright: FR (author preprint; published version PW)
- read-copy: https://edolstra.github.io/pubs/nixos-jfp-final.pdf (author preprint dated 2010-09-02, "under consideration for publication"; library/nixos-purely-functional-distribution_dolstra_2010.pdf, .txt)
- found: 2026-11-10 snowball, follow-up of functional-software-deployment-model_dolstra_2006
- areas: P0-11, P2-12
- summary: Extends the purely functional package model to an entire operating-system configuration: packages, configuration files and start-up scripts are all built by pure functions
  from one declarative specification and stored immutably under input-derived names, so that a configuration can be reproduced on another machine, upgraded atomically and rolled back.
  Discusses the limits of purity: mutable run-time state (e.g. logs) stays outside the model; build purity cannot be enforced by the operating system and is approximated
  by clearing the environment, isolating store paths, unprivileged builders and optional chroot; one hardware-specific graphics library must be selected at run time rather than bound at build time.
- concepts: purely functional system configuration; stateless vs stateful deployment; atomic upgrade and rollback; immutable store; build-time binding of run-time dependencies (RPATH);
  impurity (environment variables, global paths, system time, network); chroot build; mutable state outside the model; hardware-specific run-time library as an exception to static binding.
- inputs/outputs: declarative system specification → complete immutable system closure; two independent builds → file-level comparison.
- reported-results: two builds of 485 derivations on two machines: 1 differing file name and content differences in 3.4 % of regular files, 0.4 % after filtering known timestamp-carrying file types,
  and 0.03 % with different file sizes; differences attributed mostly to embedded timestamps and host names; none observed to change behaviour (as stated).
- stated-limitations: purity not enforceable on contemporary operating systems; disk-space cost; a change to a base library triggers rebuild of all dependants; run-time state is managed imperatively.
- follow-up: build-environments-space-time_malka_2024 (later quantitative study of the same model).

### floating-point-arithmetic-survey_boldo_2023
- cite: Boldo, S.; Jeannerod, C.-P.; Melquiond, G.; Muller, J.-M. (2023). Floating-point arithmetic. Acta Numerica 32:203–290. doi:10.1017/S0962492922000101
- type: journal (survey)
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: Cambridge University Press open-access PDF (publisher version; library/floating-point-arithmetic-survey_boldo_2023.pdf, .txt); HAL hal-04095151 also lists a CC-BY submitted version
- found: 2026-11-10 snowball, follow-up of floating-point-verification-pitfalls_monniaux_2008 (OpenAlex DOI lookup for open copy)
- areas: P0-11, P1 (numerical methods)
- summary: Survey of binary and decimal floating-point arithmetic as specified by IEEE 754 (correct rounding of basic operations, FMA, rounding directions), its error analysis,
  error-free transformations, and the systems-level factors that affect results.
  Reproducibility-relevant parts: the "format of an implicit intermediate" is not fixed by the standard, so compiler choices (widest hardware format, operand width, preferred width) change results;
  double rounding on extended-precision hardware; language-level retreat from guaranteed reproducibility when hardware was non-compliant (strict mode as opt-in);
  compilers contracting a multiply and add into one FMA; mathematical libraries that are not correctly rounded give implementation-dependent results, whereas correct rounding is unique and hence portable;
  vectorised and GPU mathematical libraries constrained to simpler, less accurate algorithms; blocking of sums by core count, cache size, vector width or pipeline depth making even matrix multiplication non-portable.
  Remedies surveyed: long (Kulisch) accumulator giving correctly rounded sums, pre-rounding inputs to a common boundary, and the Demmel–Nguyen triple representation for distributed reproducible reduction.
- concepts: correct rounding; ulp; faithful rounding; FMA contraction; double rounding; preferred width (IEEE 754-2019 recommendation); strict floating-point mode; correctly rounded elementary functions;
  hard-to-round cases; vector and GPU math libraries; non-associativity; blocking and interleaving; long accumulator; error-free transformation; reproducible summation.
- reported-results: long accumulator for binary64 needs 4288 bits (as stated); W = 40 for the binary64 boundary in the Demmel–Nguyen scheme (as stated).
- stated-limitations: correctly rounded implementations of some elementary functions (e.g. sine over all binary64) do not yet have bounded worst-case cost (as stated at the time).
- follow-up: CORE-MATH correctly rounded library (Sibidanov, Zimmermann, Glondu 2022); Demmel & Nguyen 2015 (IEEE TC, PW); Kulisch 2013 (book); IEEE 754-2019 clause 11 and annex on reproducibility (PW).

### ultra-fast-consistency-testing_milroy_2018
- cite: Milroy, D.J.; Baker, A.H.; Hammerling, D.M.; Jessup, E.R. (2018). Nine time steps: ultra-fast statistical consistency testing of the Community Earth System Model (pyCECT v3.0). Geoscientific Model Development 11:697–711. doi:10.5194/gmd-11-697-2018
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0
- read-copy: https://gmd.copernicus.org/articles/11/697/2018/gmd-11-697-2018.pdf (publisher version; library/ultra-fast-consistency-testing_milroy_2018.pdf, .txt)
- found: 2026-11-10 snowball, follow-up of ensemble-consistency-test-cesm_baker_2015
- areas: P0-11
- summary: Extends the ensemble consistency test used as an alternative to bit-for-bit identity (Baker 2015): instead of yearly averages, compares instantaneous global means after nine time steps
  of a new configuration with an "accepted" ensemble built from tiny initial-condition perturbations (order 1e-14) and, following Milroy 2016, from runs with several compilers.
  Pass/fail is decided by projecting the new runs into the principal-component space of the ensemble and counting scores outside a confidence band across three runs, with a chosen false-positive rate.
  Shows that the short test detects small-scale changes the yearly test can miss and is about 70 times cheaper to run.
- concepts: non-BFB (bit-for-bit) output; statistical indistinguishability as a quality-assurance criterion; accepted ensemble; perturbation growth; principal component analysis; exhaustive-test failure rate;
  port verification; compiler-diverse ensemble; false-positive rate.
- inputs/outputs: accepted ensemble (hundreds of runs) + a small set of runs from a new machine, compiler, flags or code version → pass/fail and failure rate.
- reported-results: different compilers, no-optimisation and no-threading builds and other machines passed; enabling FMA or AVX2 on two machines failed (77.2 % and 92.2 % failure rates in the exhaustive test)
  while the same machines with those instruction-set features disabled passed; a chosen false-positive rate of 0.5 % (all as stated).
- stated-limitations: requires enough ensemble spread (too much spread hides bugs, too little makes the test over-strict); some changes are only detectable in longer runs; ensemble generation cost.
- related: ensemble-consistency-test-cesm_baker_2015; floating-point-arithmetic-survey_boldo_2023 (FMA contraction as a source of differences).
- follow-up: Milroy et al. 2016 (ensemble composition with several compilers); Rosinski & Williamson 1997 (round-off growth); Wan et al. 2017 (time-step convergence test).

### hardware-variability-docker-guix_vila_2024
- cite: Vila, G.; Medernach, E.; Gonzalez Pepe, I.; Bonnet, A.; Chatelain, Y.; Sdika, M.; Glatard, T.; Camarasu-Pop, S. (2024). The Impact of Hardware Variability on Applications Packaged with Docker and Guix: a Case Study in Neuroimaging. ACM Conference on Reproducibility and Replicability (ACM REP '24), Rennes, pp. 75–84. doi:10.1145/3641525.3663626
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0 (HAL deposit hal-04480308v2 states CC BY 4.0; the PDF also carries ACM's standard personal/classroom-copy notice — flagged for orchestrator check)
- read-copy: https://hal.science/hal-04480308/document (HAL v2, author deposit; library/hardware-variability-docker-guix_vila_2024.pdf, .txt)
- found: 2026-11-10 snowball (forward) from reproducibility-analyses-across-os_glatard_2015, OpenAlex cites: filter + search "numerical"
- areas: P0-11, P2-12
- summary: Medical application (brain-image linear registration); the mechanism is purely computational and transfers to any volumetric image-registration step.
  Runs the same registration on nine CPU models from two vendors, packaged once as a container image and once with a functional package manager, and compares the outputs bitwise (MD5)
  and by registration error, against numerical variability injected by random rounding.
  Same packaged executable on equivalent micro-architectures gave bitwise-identical results; differences across CPUs were attributed to the vector instruction-set generation (FMA availability with AVX2);
  the two packagings of the same source version gave different results for most inputs because of different compiler, maths-library and linear-algebra-library versions;
  hardware, software and numerical variability had similar magnitudes and were uncorrelated.
- concepts: hardware variability; software (build-environment) variability; numerical variability; CPU micro-architecture; instruction-set extension (SSE4.2, AVX, AVX2, AVX-512); FMA; run-time CPU dispatch;
  -march compilation flag and portability; container image as an opaque build record vs fully declared build environment; random rounding (Monte Carlo arithmetic) as a proxy for hardware perturbation.
- inputs/outputs: 148 input volumes (voxel size 1 × 1 × 1.25 mm, 256 × 256 × 128) → affine registration parameters and resampled volumes → bitwise checks and translation/rotation differences.
- reported-results: hardware-induced differences averaged 0.1 mm translation (max 0.5 mm) and 0.02° rotation (max 0.2°) (as stated); architecture-specific -march builds would not run on older CPU generations.
- stated-limitations: one application; only the -march flag studied among compilation options; finer attribution of differences left to further work.
- related: reproducibility-analyses-across-os_glatard_2015; ultra-fast-consistency-testing_milroy_2018 (FMA/AVX2 also flagged there); secure-supply-chain-guix_courtes_2023.
- follow-up: Salari et al. 2021 "Accurate simulation of operating system updates in neuroimaging using Monte-Carlo arithmetic" (arXiv 2108.03129); Kiar et al. 2021 PLoS One.

### numerical-variability-stability-tests_chatelain_2024
- cite: Chatelain, Y.; Tetrel, L.; Markiewicz, C.J.; Goncalves, M.; Kiar, G.; Esteban, O.; Bellec, P.; Glatard, T. (2024). A Numerical Variability Approach to Results Stability Tests and Its Application to Neuroimaging. IEEE Transactions on Computers. doi:10.1109/TC.2024.3475586
- type: journal
- tier: T1
- copyright: PD (arXiv record licensed CC0 1.0)
- read-copy: https://arxiv.org/pdf/2307.01373 (preprint v2, 2023-07-10; library/numerical-variability-stability-tests_chatelain_2024.pdf, .txt)
- found: 2026-11-10 snowball (forward) from reproducibility-analyses-across-os_glatard_2015, OpenAlex cites: filter
- areas: P0-11, P0-06
- summary: Medical application (MRI pre-processing pipeline); the test construction is generic and stated by the authors to apply to data analyses broadly, including voxel images.
  Proposes a "results stability test" for long-term reproducibility: a new result is accepted if it lies within acceptable variation bounds of a reference result,
  where the bounds are estimated from the numerical variability of the reference version itself.
  Reference variability is sampled by random rounding of maths-library outputs (Monte Carlo arithmetic at full double precision) and by varying the application's random seed;
  each voxel of a test image is z-tested against the perturbed reference mean and standard deviation, with Bonferroni correction over about a million voxels.
  Numerical stability is also summarised as the number of significant bits per voxel.
- concepts: results stability test; acceptable variation bounds; numerical variability; random rounding (RR); Monte Carlo arithmetic (MCA); random-seed perturbation; significant bits/digits;
  voxel-wise z-test; multiple-comparison correction; specificity (leave-one-out, IEEE vs perturbed reference) and sensitivity (detecting algorithm changes and different subjects); long-term-support releases.
- inputs/outputs: reference pipeline version + input image + k perturbed runs → per-voxel mean and SD → pass/fail for a result from another version, platform or environment.
- reported-results: mean significant bits per subject ranged from 2.5 to 8.5 bits (as stated); the test rejected results from different subjects and detected subtle algorithm changes between releases
  while accepting numerical variation within the reference version, for the settings studied (as stated).
- stated-limitations: assumes normally distributed perturbed voxel values and independence; requires spatial smoothing and choice of confidence level; perturbing only the maths library may under-sample variability.
- related: ensemble-consistency-test-cesm_baker_2015 and ultra-fast-consistency-testing_milroy_2018 (same "statistical acceptance instead of bit-for-bit identity" idea in climate codes); hardware-variability-docker-guix_vila_2024.
- follow-up: Parker 1997 Monte Carlo arithmetic (original definition); significant-digits estimation (Sohier et al. 2021, ACM TOMS).

### sources-irreproducibility-machine-learning_gundersen_2023
- cite: Gundersen, O.E.; Coakley, K.; Kirkpatrick, C.R.; Gil, Y. (2023). Sources of Irreproducibility in Machine Learning: A Review. arXiv:2204.07610v2 (2023-04-14), 9 pp.
- type: preprint
- tier: T3
- copyright: OL:CC-BY-4.0 (arXiv licence; the PDF also carries an ACM-style personal/classroom-copy permission template)
- read-copy: https://arxiv.org/pdf/2204.07610 (v2; library/sources-irreproducibility-machine-learning_gundersen_2023.pdf, .txt)
- found: 2026-11-10 gap lead "reproducibility of learned/ML components" (L3 gaps; B2 scope addition), arXiv by identifier
- areas: P0-11, P1 (learned methods)
- summary: Organises 41 documented experiment-design choices that can make machine-learning results irreproducible into study-design, algorithmic, implementation, observation and evaluation factors,
  and maps each to whether it changes the outcome, the analysis or the conclusion.
  Uses three degrees of reproducibility: outcome (same outputs), analysis (same analysis gives the same result) and interpretation (different analysis, same conclusion),
  and four documentation levels (text only; text + code; text + data; text + code + data).
  Implementation factors relevant to a pipeline with learned components: initialisation seeds, software and library versions, parallel execution order with non-associative floating-point sums,
  compiler settings, run-time auto-selection (benchmark-based auto-tuning) of GPU primitive operations, processing unit (a deterministic GPU implementation giving a different deterministic result on another GPU model),
  and rounding-error accumulation; deterministic primitives, single-threading and serial execution give determinism only for a given setup.
- concepts: outcome / analysis / interpretation reproducibility; documentation degrees R1–R4; algorithmic stochasticity (weight initialisation, stochastic layers, data shuffling, batch ordering, hyperparameter search);
  implementation factors (seeds, software, parallel execution, compiler, auto-selection of primitives, processing unit, rounding); single vs double precision trade-off; deterministic-for-a-given-setup.
- inputs/outputs: an ML experiment description → checklist of factors to report and their likely effect on outcome, analysis or conclusion.
- reported-results: cites a case of 16 identical training runs varying test accuracy from 9 % to 99 % (Pham et al. 2020, as quoted).
- stated-limitations: a review; factors compiled from literature without new experiments; no theoretical model linking factors to effect sizes.
- follow-up: Pham et al. 2020 (ASE) variance in DL training; Nagarajan et al. 2019 deterministic GPU implementation across GPU models; Zhuang et al. 2022 (randomness-neural-network-training-tooling_zhuang_2022).

### randomness-neural-network-training-tooling_zhuang_2022
- cite: Zhuang, D.; Zhang, X.; Song, S.L.; Hooker, S. (2022). Randomness in Neural Network Training: Characterizing the Impact of Tooling. Proceedings of Machine Learning and Systems (MLSys) 4. arXiv:2106.11872
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0 (arXiv licence)
- read-copy: https://arxiv.org/pdf/2106.11872 (preprint v1, 2021-06-22; library/randomness-neural-network-training-tooling_zhuang_2022.pdf, .txt)
- found: 2026-11-10 snowball, cited by sources-irreproducibility-machine-learning_gundersen_2023 (as Zhuang et al. 2021); arXiv by identifier
- areas: P0-11, P1 (learned methods)
- summary: Separates noise in neural-network training into algorithmic factors (random initialisation, data shuffling, stochastic layers, augmentation) and implementation factors
  (software libraries and accelerator hardware: non-deterministic floating-point accumulation order in massively parallel reductions, and input ordering changing reduction order),
  and measures each alone and combined across several GPU generations, GPU matrix units and a deterministic-by-design accelerator, several networks and open datasets.
  Stability is measured by standard deviation of accuracy, predictive churn (fraction of differing predictions), L2 distance between trained weights and sub-group error rates.
  Reports that implementation noise alone is substantial, that controlling only one source does little, that top-line metrics hide larger variance on under-represented subsets,
  and that deterministic training costs vary strongly with architecture and hardware.
- concepts: algorithmic vs implementation noise; floating-point accumulation order on GPUs; deterministic training mode; predictive churn; weight-space L2 divergence; sub-group variance;
  cost (overhead) of determinism; batch normalisation as a sensitivity factor; stack-wide control of non-determinism.
- inputs/outputs: fixed training recipe → repeated runs under controlled/uncontrolled noise sources → stability metrics and runtime overhead.
- materials/conditions: image-classification benchmarks (CIFAR-10/100, ImageNet, CelebA); small CNN, ResNet-18/50 and others; several GPU types (as stated).
- reported-results: overhead of deterministic training up to 746 %, 241 % and 196 % on different GPU architectures relative to non-deterministic training (as stated).
- stated-limitations: classification tasks only; hardware set limited to those available to the authors.
- implementations-mentioned: code at github.com/usyd-fsalab/NeuralNetworkRandomness (→ P2-12 if needed).
- follow-up: Chou et al. 2020 (deterministic GPU atomics, MICRO); Pham et al. 2020 (ASE).

### workflow-provenance-cwlprov_khan_2019
- cite: Khan, F.Z.; Soiland-Reyes, S.; Sinnott, R.O.; Lonie, A.; Goble, C.; Crusoe, M.R. (2019). Sharing interoperable workflow provenance: A review of best practices and their practical application in CWLProv. GigaScience 8(11):giz095. doi:10.1093/gigascience/giz095
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: PMC6824458 full text via NCBI efetch (publisher version; library/workflow-provenance-cwlprov_khan_2019.xml, .txt); the OUP PDF returned HTTP 403
- found: 2026-11-10 snowball, follow-up of workflow-run-provenance-ro-crate_leo_2024 ("CWLProv (Khan et al. 2019)"); OpenAlex search
- areas: P0-11, P2-12
- summary: Reviews published recommendations for sharing computational workflows and condenses them into 19 numbered recommendations (all parameters including defaults, no manual steps,
  intermediate results, exact software and reference-data versions, stable identifiers, environment details, workflow specification, packaged software, raw data, attribution,
  provenance trace, data-flow diagram, open licensing, system-neutral formats, easy re-execution, resource usage, example input and output).
  Proposes four provenance levels: Level 0 shares the specification, parameters, raw logs and outputs (prospective provenance only);
  Level 1 adds structured retrospective provenance (what, when, which software, which data, who, what was produced), re-executable environment, content-addressed inputs, outputs and intermediates and resource usage;
  Level 2 adds per-step and per-sub-workflow ("white-box") retrospective provenance enabling partial re-execution; Level 3 adds domain-specific annotations.
  Implements the levels as a research-object format combining a workflow language, BagIt packaging, W3C PROV (several serialisations) and research-object manifests.
- concepts: prospective vs retrospective provenance; black-box vs white-box (database) provenance; provenance levels 0–3; content-addressable data artefacts; workflow-centric research object; levels of conceptual interoperability;
  re-enactment; partial re-enactment; resource-use snapshot.
- inputs/outputs: one workflow run → a self-contained, checksummed package with workflow, inputs, outputs, intermediates and PROV trace.
- stated-limitations: hardware and infrastructure descriptions become outdated quickly; domain annotations (Level 3) require extra effort and community vocabularies; implementation tied to one workflow language.
- related: workflow-run-provenance-ro-crate_leo_2024 (later RO-Crate-based profiles); bagit-packaging-format_kunze_2018; prov-data-model_w3c_2013; ro-crate-research-artefacts_soilandreyes_2022.
- follow-up: Ludäscher on prospective/retrospective provenance; Research Object model (Bechhofer et al. 2013; Belhajjame et al. 2015 wfprov/wfdesc).

### ocfl-specification-v11_ocfl_2024
- cite: Jefferies, N.; Metz, R.; Morley, J.; Warner, S.; Woods, A. (eds.) (2024). Oxford Common File Layout Specification, version 1.1 (7 October 2022, updated 7 November 2024). OCFL editorial group. https://ocfl.io/1.1/spec/ (version 1.0 of 2020 is the predecessor)
- type: standard (community specification)
- tier: T3
- copyright: OL:CC-BY-4.0
- read-copy: https://ocfl.io/1.1/spec/ (library/ocfl-specification-v11_ocfl_2024.html, .txt)
- found: 2026-11-10 snowball, follow-up of bagit-packaging-format_kunze_2018 and ro-crate-research-artefacts_soilandreyes_2022 ("OCFL specification")
- areas: P0-11, P2-12
- summary: Specifies an application-independent layout for storing versioned digital objects on any hierarchical storage (file system or object store) so that they remain understandable without the original repository software.
  Driven by five stated requirements: completeness (metadata stored with content so an object can be rebuilt from files alone), parsability (humans and light-weight software can read layout and inventory),
  versioning (forward-delta version directories v1, v2, … that are immutable once written), robustness (fixity via content addressing to detect corruption and verify migrations), and storage diversity.
  Each object carries a JSON inventory with a manifest mapping content digests to stored files, per-version logical states mapping digests to logical paths, optional additional fixity values,
  and a sidecar digest of the inventory; content addressing uses SHA-512 (preferred) or SHA-256, which also deduplicates unchanged files across versions.
- concepts: OCFL object; storage root; object-at-rest vs object-in-motion; version directory; content directory; inventory; manifest; logical path vs content path; logical state; content addressing;
  digest algorithm (sha512/sha256; sha1 legacy fixity only); fixity block; inventory sidecar digest; NAMASTE conformance declaration; extensions; forward deltas; deduplication.
- inputs/outputs: files of a digital object and their successive changes → an immutable, versioned, self-describing directory tree verifiable by digest.
- stated-limitations: does not define what constitutes an object or what metadata is needed; operations on objects ("in motion") are in separate implementation notes; storage-system features (case sensitivity, path length) constrain portability.
- related: bagit-packaging-format_kunze_2018 (a bag can be stored inside an OCFL object); oais-reference-model_ccsds_2024 (AIP storage); premis-data-dictionary-v3_premis_2015.
- follow-up: OCFL implementation notes; Moab design for digital object versioning (cited as prior art).

### emulation-virtualization-preservation_rosenthal_2015
- cite: Rosenthal, D.S.H. (2015). Emulation & Virtualization as Preservation Strategies. Report to the Andrew W. Mellon Foundation, LOCKSS Program, Stanford University Libraries, November 2015, 37 pp.
- type: report
- tier: T2
- copyright: OL:CC-BY-SA-4.0 (stated in the report)
- read-copy: https://digital.library.unt.edu/ark:/67531/metadc799755/m2/1/high_res_d/rosenthal-emulation-2015.pdf (UNT Digital Library copy of the open-licensed report; library/emulation-virtualization-preservation_rosenthal_2015.pdf, .txt)
- found: 2026-11-10 gap lead "emulation/virtualisation as preservation strategy" (L3 gaps; B2 scope addition); WebSearch
- areas: P0-11, P2-12
- summary: State-of-the-art review of emulation and virtualisation as the alternative to format migration for keeping digital artefacts usable.
  Defines terms: virtual machine, virtualisation (guest and host share an instruction set; most instructions run natively), paravirtualisation (guest drivers replaced for virtual I/O devices),
  hypervisor, emulation (every guest instruction translated; possibly by just-in-time translation), preserved system image (configuration metadata, storage contents, optionally memory state).
  An emulation-based preservation system has three parts: emulators, a curated collection of preserved system images with metadata saying which emulator and configuration runs each, and a delivery framework.
  Distinguishes execution fidelity (program runs correctly — achievable for CPU and memory) from experiential fidelity (peripherals, timing, input devices).
  Concludes that emulation is technically feasible for legacy artefacts and can also assist migration by letting original software do it, but costs more than migration per artefact;
  main barriers are poor tools for creating system images and technical metadata, unclear and restrictive legal conditions for software, and the shift of current artefacts to network services, mobile devices and GPUs.
  GPUs are singled out: paravirtualised GPU support covers only 3D rendering, not general computation, and needs a faster host GPU; faithful emulation of a recent GPU is described as infeasible.
  Security: emulated software meets exploits discovered after ingest.
- concepts: migration vs emulation; virtualisation; paravirtualisation; hypervisor (VMM); just-in-time translation; preserved system image; emulation-as-a-service; execution vs experiential fidelity;
  technical metadata for emulation; universal virtual computer (UVC, historical); cloud delivery cost; security of emulated legacy software; GPU dependence as a preservation obstacle.
- stated-limitations: the intellectual-property discussion is explicitly US-specific and not legal advice; costs are estimates from cited deployments.
- related: oais-reference-model_ccsds_2024 (emulation as a way of meeting preservation objectives); gxp-data-integrity-guidance_mhra_2018 (legacy software kept in virtual environments); hardware-variability-docker-guix_vila_2024.
- follow-up: Rothenberg 1995 (Scientific American) and 1999 CLIR report "Avoiding technological quicksand"; Granger 2000 (D-Lib) on emulation; Lorie 2001 UVC (JCDL); bwFLA / emulation-as-a-service papers (Rechert et al., iPRES).

### avoiding-technological-quicksand_rothenberg_1999
- cite: Rothenberg, J. (1999). Avoiding Technological Quicksand: Finding a Viable Technical Foundation for Digital Preservation. Council on Library and Information Resources (CLIR), Washington DC, publication 77, January 1999, 41 pp. ISBN 1-887334-63-7
- type: report
- tier: T2
- copyright: FR (CLIR copyright; reproduction or transcription requires permission — reading and paraphrasing allowed)
- read-copy: https://www.clir.org/wp-content/uploads/sites/6/pub77.pdf (publisher version; library/avoiding-technological-quicksand_rothenberg_1999.pdf, .txt)
- found: 2026-11-10 snowball (backward) from emulation-virtualization-preservation_rosenthal_2015 (Rothenberg as originator of emulation for preservation)
- areas: P0-11
- summary: Foundational argument for emulation as a preservation strategy.
  Reviews and rejects as insufficient on their own: printing to paper, reliance on standard formats, computer museums, and repeated migration (which loses context and content cumulatively, and is labour-intensive per document type).
  States criteria for an ideal solution: designed once and applied uniformly at every media refresh; retains the original functionality and look; minimises translation and makes any unavoidable translation reversible;
  supports acceptance testing at accession time; assumes of future computers only that they can compute any computable function.
  Proposes encapsulating each document with (1) its original bit stream and original software, (2) a specification of an emulator for the original platform (written once per platform and itself kept human-readable),
  and (3) human-readable explanatory material, labels, provenance and life-cycle metadata that bootstrap the process — summarised as "annotate, encapsulate, transliterate and emulate".
- concepts: media refresh; migration and its cumulative loss; standard-format reliance; computer-museum approach; emulator specification; encapsulation; transliteration (reversible translation of explanatory text at copy time);
  bootstrap metadata; accession-time acceptance testing; functionality, look and feel retention.
- stated-limitations: proposes research directions rather than a working system; emulator specifications and legal access to obsolete software are open problems (as stated).
- related: emulation-virtualization-preservation_rosenthal_2015 (later assessment); oais-reference-model_ccsds_2024 (Representation Information as the formalised counterpart of explanatory material).

### emulation-preservation-strategy_granger_2000
- cite: Granger, S. (2000). Emulation as a Digital Preservation Strategy. D-Lib Magazine 6(10), October 2000. ISSN 1082-9873. doi:10.1045/october2000-granger
- type: journal (magazine article)
- tier: T2
- copyright: FR (copyright of the author)
- read-copy: https://www.dlib.org/dlib/october00/granger/10granger.html (publisher version; library/emulation-preservation-strategy_granger_2000.html, .txt)
- found: 2026-11-10 gap lead emulation (L3 gaps "Granger 2000"); snowball from avoiding-technological-quicksand_rothenberg_1999 (critical response)
- areas: P0-11
- summary: Critical assessment of emulation as a preservation strategy, framed around technical approach, content, legal/organisational issues and metadata.
  Distinguishes three possible emulation targets — applications, operating systems, hardware platforms — and argues that emulation's main attraction is preserving look, feel and interactivity that migration may lose.
  Questions the dismissal of other approaches (partial-preservation methods such as hard copy have always accepted some loss), the practicality of writing complete "emulator specifications",
  and the cost, concluding that emulation may have a strategic role but cannot resolve all preservation problems; calls for cost-benefit analysis of when look-and-feel matters and for a defined emulation metadata set.
- concepts: emulation target (application / operating system / hardware); look and feel; interactivity; emulator specification; chains of emulators; trusted organisations for emulation services; open specifications and standards as enablers; emulation metadata.
- stated-limitations: opinion and analysis piece without experiments.
- related: avoiding-technological-quicksand_rothenberg_1999; emulation-virtualization-preservation_rosenthal_2015.
- follow-up: Bearman 1999 D-Lib opinion piece on Rothenberg; Rothenberg 1996 on metadata for data quality and longevity.

### loc-step-file-format-description_loc
- cite: Library of Congress (2026). STEP-file, ISO 10303-21 (format description fdd000448, last significant update 2026-07-30, draft status preliminary). Sustainability of Digital Formats. https://www.loc.gov/preservation/digital/formats/fdd/fdd000448.shtml
- type: web (archival format assessment)
- tier: T1
- copyright: PD (US federal government work)
- read-copy: https://www.loc.gov/preservation/digital/formats/fdd/fdd000448.shtml (library/loc-step-file-format-description_loc.html, .txt)
- found: 2026-11-10 snowball, follow-up of format-sustainability-factors_loc_2026 ("per-format descriptions … 3D/CAD formats"); LoC format browse list
- areas: P0-11, P0-03
- summary: Archival assessment of the clear-text STEP exchange structure (editions 1994/96, 2002, 2016) against the LoC sustainability factors.
  Disclosure: international standard maintained by ISO TC 184/SC 4. Adoption: the usual carrier for STEP application protocols; the clear-text encoding is used more than the XML encoding (ISO 10303-28),
  and the 1996/2002 editions were more widely supported than 2016 at the time of the note. Self-documentation: carries the technical and structural metadata needed to load an instance of an EXPRESS schema.
  External dependency: software able to relate the file to its EXPRESS schema is needed for full validation and interpretation.
  Technical protection: no encryption or rights management; the 2016 edition allows digital signatures after the end terminator to verify content and signer.
  IP status as stated on the page: no licensing restriction concerns. The LoC Recommended Formats Statement lists STEP as acceptable for 2D and 3D CAD.
- concepts: exchange structure; EXPRESS schema dependency; header vs data sections; multiple data sections (2002); UTF-8 and escaped high code points (2016); embedded digital signatures; plain-text transparency with opaque entity numbering.
- related: iso-10303-21_iso_2016 and iso-10303-242_iso_2025 (P0-03, standards); lotar-en9300-series_asd_2026 (long-term archiving of CAD and PMI); recommended-formats-statement_loc_2025 (P0-04).

### loc-las-1-4-format-description_loc
- cite: Library of Congress (2020). LAS (LASer) File Format, Version 1.4 (format description fdd000418, last significant update 2020-01-30, draft status full). Sustainability of Digital Formats. https://www.loc.gov/preservation/digital/formats/fdd/fdd000418.shtml
- type: web (archival format assessment)
- tier: T1
- copyright: PD (US federal government work)
- read-copy: https://www.loc.gov/preservation/digital/formats/fdd/fdd000418.shtml (library/loc-las-1-4-format-description_loc.html, .txt)
- found: 2026-11-10 B2 scope addition "archival formats for volumetric and point data"; LoC format browse list
- areas: P0-11, P0-03
- summary: Archival assessment of the binary point-cloud format maintained by the American Society for Photogrammetry and Remote Sensing (ASPRS), version 1.4 (revisions R11–R15, 2011–2019).
  Disclosure: publicly available, intended for use without licence; maintenance moved to a public source repository from revision 14. Adoption: widely used for lidar point clouds; endorsed as an OGC community standard (2018);
  point clouds are usually shared as LAS or lossless compressed derivatives because ASCII point lists are slow to import.
  Self-documentation: a header with identification and retrieval metadata; richer metadata and provenance/quality documentation in variable-length records (VLR/EVLR).
  Stores x, y, z as scaled integers with per-file scale and offset. No technical protection mechanism; no dependencies beyond LAS-aware software.
  IP status as stated on the page: no licensing restriction concerns.
- concepts: point record formats; scaled integer coordinates (scale + offset); variable-length records (VLR, EVLR); point classification codes; coordinate reference system in header records; OGC community standard; lossless compressed derivative.
- related: recommended-formats-statement_loc_2025 (P0-04); loc-e57-format-description_loc; loc-ply-format-description_loc.

### loc-e57-format-description_loc
- cite: Library of Congress (2023). ASTM E57 3D file format (E57) (format description fdd000563, last significant update 2023-02-06, draft status preliminary). Sustainability of Digital Formats. https://www.loc.gov/preservation/digital/formats/fdd/fdd000563.shtml
- type: web (archival format assessment)
- tier: T1
- copyright: PD (US federal government work)
- read-copy: https://www.loc.gov/preservation/digital/formats/fdd/fdd000563.shtml (library/loc-e57-format-description_loc.html, .txt); the underlying ASTM standard itself was not read (§ 4.4)
- found: 2026-11-10 B2 scope addition "archival formats for volumetric and point data"; LoC format browse list
- areas: P0-11, P0-03
- summary: LoC's archival assessment of the 3D-imaging exchange format defined by ASTM E2807-11(2019)e1 "Standard Specification for 3D Imaging Data Exchange, Version 1.0" (recorded here by designation only; sold by ASTM).
  Per LoC: a single file combining binary sections (point data, 2D images) with an extensible XML section holding metadata for one or more point clouds, rigid-body transforms, and a geodetic datum/CRS reference;
  an open-source reference library implements it; the file contains no executable content, and the XML part carries the general XML security considerations (IANA registration).
  IP status as stated on the page: no licensing restriction concerns; specification text available for purchase only.
- concepts: E57 (3D imaging data exchange); binary + XML hybrid file; point clouds with pose (rigid-body transform); embedded 2D images; extensible XML metadata; reference implementation as adoption evidence.
- related: ASTM E2807-11(2019)e1 (designation only; not in the corpus elsewhere); loc-las-1-4-format-description_loc; loc-ply-format-description_loc.

### loc-ply-format-description_loc
- cite: Library of Congress (2025). Polygon File Format (PLY) Family (format description fdd000501, last significant update 2025-02-20, draft status preliminary). Sustainability of Digital Formats. https://www.loc.gov/preservation/digital/formats/fdd/fdd000501.shtml
- type: web (archival format assessment)
- tier: T1
- copyright: PD (US federal government work)
- read-copy: https://www.loc.gov/preservation/digital/formats/fdd/fdd000501.shtml (library/loc-ply-format-description_loc.html, .txt)
- found: 2026-11-10 B2 scope addition "archival formats for volumetric and point data"; LoC format browse list
- areas: P0-11, P0-03
- summary: Archival assessment of the PLY family (ASCII and binary variants), developed in the mid-1990s at a university graphics laboratory and openly documented but without formal governance;
  the most complete specification located by LoC is a 1994 university document, with no clearly later revision found.
  A mandatory header describes element types and properties; the format supports vertex lists with optional faces (so it can hold point clouds without faces) and arbitrary per-element properties,
  but no structured metadata beyond the header — comments can carry informal provenance. No external dependencies; no technical protection.
  IP status as stated on the page: no licensing restriction concerns. LoC's Recommended Formats Statement lists PLY as acceptable for scanned 3D objects; LoC holds fewer than 1500 PLY files (2025).
- concepts: header-described elements and properties; ASCII vs little-/big-endian binary variants; point cloud as vertices without faces; lack of formal governance as a sustainability factor; comment-based provenance.
- related: loc-las-1-4-format-description_loc; loc-e57-format-description_loc; LoC STL description fdd000504 (in P0-03).

### loc-jpeg-xl-format-description_loc
- cite: Library of Congress (2023). JPEG XL Image Coding System (format description fdd000536, last significant update 2023-01-10, draft status preliminary). Sustainability of Digital Formats. https://www.loc.gov/preservation/digital/formats/fdd/fdd000536.shtml
- type: web (archival format assessment)
- tier: T1
- copyright: PD (US federal government work)
- read-copy: https://www.loc.gov/preservation/digital/formats/fdd/fdd000536.shtml (library/loc-jpeg-xl-format-description_loc.html, .txt)
- found: 2026-11-10 B2 scope addition "IP status of compression codecs used inside data formats"; LoC format browse list (codec pages screened one by one, see log)
- areas: P0-11, P0-04
- summary: Archival assessment of the JPEG XL codestream and file format, specified in the ISO/IEC 18181 series (Part 1 core coding system published 2022, Part 2 file format 2021; Parts 3–4 then in development; PW standards).
  Disclosure: fully disclosed international standard. Adoption: limited at the time; not in the LoC Recommended Formats Statement; LoC holds no such files.
  Supports lossless and lossy coding, high bit depth and wide colour gamut; image data (including colour profile and orientation) is separated from compressible metadata.
  IP status as stated on the page: the reference implementation is under the Apache-2.0 licence, described as usable without royalty concerns; no restriction is stated for the coding system itself.
  No external dependencies; no technical protection.
- concepts: lossless and lossy modes in one codec; high bit depth; codestream vs container file; metadata separation; adoption as a sustainability factor; reference-implementation licence as the stated IP evidence.
- related: zstandard-compression-rfc8878_collet_2021, lz4-frame-format_collet_2020, blosc2-chunk-format_blosc_2026, hdf5-registered-filter-plugins_hdfgroup_2026 (P0-04, codec specifications); format-sustainability-factors_loc_2026.
- stated-limitations: page is preliminary; adoption information dated 2022–2023.

### who-data-integrity-guideline_who_2021
- cite: World Health Organization (2021). Guideline on data integrity. Annex 4 in: WHO Expert Committee on Specifications for Pharmaceutical Preparations, fifty-fifth report. WHO Technical Report Series No. 1033, pp. 135–159 (replaces TRS 996 Annex 5, 2016).
- type: standard (intergovernmental guideline)
- tier: T1
- copyright: FR (no licence statement in the annex PDF; WHO copyright)
- read-copy: https://cdn.who.int/media/docs/default-source/medicines/norms-and-standards/guidelines/inspections/trs1033-annex4-guideline-on-data-integrity.pdf (publisher version; library/who-data-integrity-guideline_who_2021.pdf, .txt)
- found: 2026-11-10 gap lead "WHO data integrity guidance" (L3 gaps)
- areas: P0-11, P0-05
- summary: Pharmaceutical-origin data-integrity guideline whose concepts are general for regulated quality records (electronic, paper and hybrid).
  Defines archiving as long-term storage protecting records from deterioration, alteration or deletion for the whole retention period, including complete data with metadata such as audit trails and electronic signatures,
  under control of independent personnel (GLP context); distinguishes backup (periodic copies of live data for restoration) from archive; defines a certified true copy as one verified to preserve content, context and structure.
  Requires that data records, processing-method versions and audit trails allow reconstruction of all data processing over the life cycle; data migration must be justified, validated and consider format and the risk of losing the meaning of records;
  archived data must stay protected, enduring, retrievable and readable for the retention period, with retention periods defined in procedures; signature metadata must be kept.
- concepts: ALCOA+; data governance; data life cycle; archiving vs backup; certified true copy; audit trail ("who, what, when, why"); hybrid system; metadata needed to interpret data (unit example);
  reconstruction of data processing; processing-method versioning; validated migration; retention period; legacy systems without audit trail and mitigation.
- related: gxp-data-integrity-guidance_mhra_2018; data-management-integrity-pi041_pics_2021; gmp-annex11-computerised-systems_ec_2011 (same regulatory family).

### software-guide-7-2_welmec_2026
- cite: WELMEC e.V. (2026). WELMEC Guide 7.2 Software Guide, Version 2026 (first issue of the recast, June 2026; Guide 7.2:2025 usable for an 18-month transition). European Cooperation in Legal Metrology, Braunschweig. https://www.welmec.org/welmec/documents/guides/7.2/2026/WELMEC_Guide_7.2_2026__English_.pdf
- type: standard (guide of a regional legal-metrology body)
- tier: T1
- copyright: FR (no licence statement; freely downloadable)
- read-copy: welmec.org PDF (publisher version; library/software-guide-7-2_welmec_2026.pdf, .txt)
- found: 2026-11-10 gap lead "WELMEC 7.2" (L3 gaps); WebSearch for current edition
- areas: P0-11, P0-12
- summary: Software examination guide for legally controlled measuring instruments under the EU instruments directives, recast in 2026 into a risk-based scheme across Guides 7.1 (concepts), 7.2 (core requirement and attack vectors),
  7.3 (acceptable solutions per risk class), 7.4 (examples) and 7.6 (risk assessment); recorded here as a measurement-software counterpart to OIML D 31.
  Core requirement: all assets — software, parameters, measurement data, measurement results, evidence of intervention, inscriptions — in every component and in transmission must be protected for integrity, authenticity and availability.
  Where protection works by making changes evident, the evidence must be informative, available for a reasonable time and checked periodically; unpermitted changes invalidate results;
  permitted changes must leave evidence with a time stamp and, for software, the identifiers before and after the change and the source of the new software.
  A generic attack vector covers ambiguous, missing or reused software identifiers (one identifier for different versions), including identifiers for operating system, drivers and legally relevant OS configuration.
  The examination checklist asks whether long-term data storage is foreseen, whether local or remote, fixed or removable.
- concepts: asset; instance of an asset; security properties (integrity, authenticity, availability); protection vs prevention; evidence of an intervention; risk classes B–E; generic attack vectors; acceptable solution;
  software identification (name, version, checksum — definition shared with OIML D 31:2023); legally relevant vs non-relevant software separation; time stamp; long-term storage of measurement data.
- related: software-controlled-instruments-d31_oiml_2023 (same terminology); P0-12 (WELMEC 8.3 cited there).
- stated-limitations: guides are advisory and add no requirements beyond the EU directives (as stated); scope is legal metrology, not industrial inspection.

### bit-preservation-solved-problem_rosenthal_2010
- cite: Rosenthal, D.S.H. (2010). Bit Preservation: A Solved Problem? International Journal of Digital Curation 5(1):134–148. doi:10.2218/ijdc.v5i1.148 (based on an iPRES 2008 paper)
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (as shown on the journal's article page)
- read-copy: https://ijdc.net/index.php/ijdc/article/download/148/224 (publisher version; library/bit-preservation-solved-problem_rosenthal_2010.pdf, .txt)
- found: 2026-11-10 snowball, follow-up of software-heritage-why-how_dicosmo_2017 ("Rosenthal et al. on threats to long-term storage"); Crossref title lookup
- areas: P0-11
- summary: Argues that keeping bits unchanged at the scale and duration now demanded is not a solved problem.
  States the known principles: more copies, more independent copies and more frequent audits are safer — but each becomes harder as data grow, so methods adequate at small scale break down.
  Shows that typical storage reliability figures (mean time to data loss models) assume uncorrelated failures and bug-free software and do not say how much is lost per event, so they say little about preservation.
  Proposes "bit half-life" (time after which a bit has a 50 % chance of having flipped) as a first, admittedly inadequate metric, and shows that keeping a petabyte for a century with 50 % probability
  needs a bit half-life of about 8 × 10^17 years — far beyond what any experiment could verify. Reviews field studies of disk, sector, silent-corruption and correlated failures, and
  recommends accepting that some loss will occur, agreeing on metrics and models, and spending limited funds where they reduce loss most.
- concepts: bit preservation; replication; independence of copies (technology, location, administration); audit (fixity checking) frequency; correlated failures; latent sector errors; silent data corruption;
  mean time to data loss (MTTDL) and its shortcomings; bit half-life; scale-dependence of preservation techniques; unverifiable reliability requirements.
- reported-results: petabyte-for-a-century target corresponds to a bit half-life of about 8 × 10^17 years, roughly 6 × 10^7 times the age of the universe (as stated).
- stated-limitations: bit half-life ignores correlated and whole-system failures; models rest on unverifiable assumptions.
- related: levels-digital-preservation-matrix_ndsa_2019 (copies, fixity); bagit-packaging-format_kunze_2018 and ocfl-specification-v11_ocfl_2024 (fixity); oais-reference-model_ccsds_2024 (Refreshment/Replication).
- follow-up: Baker et al. 2006 "A fresh look at the reliability of long-term digital storage" (EuroSys); Schroeder & Gibson 2007; Bairavasundaram et al. 2007/2008 (latent sector errors, silent corruption).

### reproducibility-metrology-perspective_plant_2018
- cite: Plant, A.L.; Hanisch, R.J. (2018). Reproducibility and Replicability in Science, A Metrology Perspective. Report commissioned by the National Academies of Sciences, Engineering, and Medicine Committee on Reproducibility and Replicability in Science, 15 June 2018, 21 pp. Published as a resource of: NASEM (2019) Reproducibility and Replicability in Science, The National Academies Press, doi:10.17226/25303
- type: report
- tier: T1
- copyright: PD (authors are NIST staff; US federal government work)
- read-copy: https://nap.nationalacademies.org/resource/25303/Metrology%20Perspective%20on%20Reproducibility.pdf (publisher resource; library/reproducibility-metrology-perspective_plant_2018.pdf, .txt)
- found: 2026-11-10 gap lead "National Academies 2019 Reproducibility and Replicability in Science" (L3 gaps); NAP catalogue page 25303 resource list
- areas: P0-11, P0-06
- summary: A national-metrology-institute view of the reproducibility debate: reproducibility in the VIM sense (precision under changed conditions, with the conditions stated) is one of many indicators of confidence,
  and a systematic treatment of sources of uncertainty (GUM-style) is offered as a broader framework than a narrow focus on re-obtaining the same result.
  Proposes a five-part checklist for research studies: state the plan; look for systematic bias and uncertainty (calibration, controls, environment); characterise data quality and robustness
  (repeatability, accuracy by orthogonal methods or reference materials, sensitivity to small protocol changes, reproduction by other people, labs, instruments); minimise bias in data reduction
  (justified statistics, combined uncertainty, testing algorithms and software against reference datasets); and minimise confusion in reporting (release data, code and metadata archived with the numbers).
  On software: numerical software has known reliability problems; running the same code with the same inputs on different machines and operating systems indicates generality beyond one computing environment.
  On provenance: persistent identification of instruments would trace data to an instrument and its calibration; harmonised metadata vocabularies are needed.
  Discusses "metrological caveats": identity-type results vs numerical values, complex multi-step measurement systems, absence of ground truth, and one-time events.
- concepts: VIM repeatability / reproducibility conditions; measurement assurance; sources of uncertainty (GUM list); fishbone-style step-by-step uncertainty analysis of a protocol; reference materials and reference data;
  interlaboratory comparison; testing software against reference datasets; cross-platform execution as a generality check; persistent identification of instruments (RDA working group); metadata harmonisation.
- stated-limitations: opinions are the authors', not endorsed by the committee (as stated); examples drawn mainly from biology and genomics.
- related: reproducibility-replicability-terminology_plesser_2018; vim3-vocabulary-metrology_jcgm_2012 (P0-06); reproducibility-analyses-across-os_glatard_2015; fair-traceable-data-sets-case-study_dorst_2023.
- follow-up: NASEM (2019) consensus report itself (doi:10.17226/25303; free PDF through NAP, also on NCBI Bookshelf NBK547537).

### why-where-data-provenance_buneman_2001
- cite: Buneman, P.; Khanna, S.; Tan, W.-C. (2001). Why and Where: A Characterization of Data Provenance. In: Van den Bussche, J.; Vianu, V. (eds.), Database Theory — ICDT 2001, LNCS 1973, Springer, pp. 316–330. doi:10.1007/3-540-44503-X_20
- type: conference
- tier: T2
- copyright: FR (author preprint; publisher version PW)
- read-copy: https://repository.upenn.edu/handle/20.500.14332/6246 (submitted version, University of Pennsylvania repository; library/why-where-data-provenance_buneman_2001.pdf, .txt)
- found: 2026-11-10 gap lead "older provenance surveys … Buneman 2001 why/where provenance" (L3 gaps); OpenAlex search for open locations
- areas: P0-11
- summary: Foundational definition of provenance for data derived by queries: given an output value d of a query Q over source data D, which parts of D account for it.
  Separates "why-provenance" (the source data whose presence influenced the existence of the output, e.g. every record entering an average used as a filter)
  from "where-provenance" (the location(s) in the source from which an output value was copied), the latter being needed to trace errors back and to carry annotations through derivations.
  Gives a syntactic, location-based treatment over a deterministic tree data model covering relational and hierarchical (XML-like) data, and shows that where-provenance depends on query formulation (not invariant under query equivalence) for some query classes.
- concepts: data provenance (lineage, pedigree); why-provenance (witness basis); where-provenance (source location); curated databases; views; annotation propagation; query rewriting and provenance invariance.
- inputs/outputs: query + source database + output element → set of contributing source records (why) or source locations (where).
- stated-limitations: covers query-derived data, not arbitrary programs; some results depend on query normal forms.
- related: prov-data-model_w3c_2013 (wasDerivedFrom, quotation); workflow-provenance-cwlprov_khan_2019 (black-box vs white-box/database provenance distinction).

### archiving-referencing-source-code-swh_dicosmo_2020
- cite: Di Cosmo, R. (2020). Archiving and Referencing Source Code with Software Heritage. In: Bigatti, A. et al. (eds.), Mathematical Software — ICMS 2020, LNCS 12097, Springer, pp. 362–373. doi:10.1007/978-3-030-52200-1_36
- type: conference
- tier: T2
- copyright: FR (HAL deposit under the HAL author-authorisation terms; publisher version PW)
- read-copy: https://hal.science/hal-02526083/document (HAL v4, author deposit; library/archiving-referencing-source-code-swh_dicosmo_2020.pdf, .txt)
- found: 2026-11-10 snowball, follow-up of identifiers-software-source-preservation_dicosmo_2018 and swhid-specification-v12_swhid_2025; HAL API title search
- areas: P0-11, P0-12, P2-12
- summary: Separates four concerns for software as a research output — archival, reference, description (metadata) and citation — and argues they are distinct, with reference for reproducibility
  needing only stable intrinsic identifiers while description and citation need curation.
  Notes that research software is usually a thin layer over many externally maintained dependencies, so institution-only archiving does not cover what reproducibility needs.
  Shows how a universal source archive covers archival (bulk harvesting of public repositories, on-demand archiving of a given repository, deposit) and reference at several granularities:
  core intrinsic identifiers for file contents, directories, revisions, releases and snapshots, plus contextual qualifiers (origin URL, visit snapshot, anchor, path, line range) that add extrinsic context
  without breaking intrinsic verifiability — e.g. pointing to the exact lines of a code fragment printed in a paper. Mentions embedding a machine-readable metadata file (CodeMeta JSON-LD or a citation file) at the repository root.
- concepts: archival vs reference vs description vs citation; intrinsic identifier; contextual qualifiers (origin, visit, anchor, path, lines); snapshot; on-demand archiving; deposit; code-fragment citation; dependency tail of research software; CodeMeta.
- related: software-heritage-why-how_dicosmo_2017; identifiers-software-source-preservation_dicosmo_2018; swhid-specification-v12_swhid_2025; fair-principles-research-software_barker_2022.
- stated-limitations: only publicly available source code is harvested; description and citation are out of the paper's scope.

### iso-14641-electronic-archiving_iso_2018
- cite: ISO 14641:2018 Electronic document management — Design and operation of an information system for the preservation of electronic documents — Specifications (1st edition 2018-06, status: current; replaces ISO 14641-1:2012)
- copyright: PW
- scope: Technical specifications and organisational policies for an information system that captures, stores and gives access to electronic documents so that they stay legible, intact and traceable for their whole preservation period;
  covers scanned paper and microform, digitally born documents and digitised audio/video; excludes systems in which captured documents can be replaced or modified.
  The contents list (40 pp.) shows: requirement levels; a technical description manual and archival system profiles; security (risk assessment, software security, change management and media migration,
  backups, continuity of access); date and time stamping; audit trails (secure preservation of the trail, archive life-cycle log, events log); storage media (removable, logical WORM, rewritable media with standard/strong/advanced security levels);
  archival capture with verification, integrity control of documents transferred from source applications, metadata capture and format conversion; compression types; archival operations; third-party archiving services (restitution, transferability, subcontracting);
  informative annexes on an archival policy, a declaration of archival practices and general service conditions.
- governs: design and audit of an electronic archive that holds records (e.g. inspection reports and their data) in unalterable form.
- related: oais-reference-model_ccsds_2024; iso-15489-1-records-management_iso_2016. Possible French national counterpart (NF Z42-013) not checked — lead for the French language sweep.
- source-of-info: https://www.din.de/de/mitwirken/normenausschuesse/nid/veroeffentlichungen/wdc-beuth:din21:291681102/toc-2866304/download (DIN table of contents, read; library/iso-14641-electronic-archiving_iso_2018.pdf, .txt); scope from national catalogue pages (WebSearch summary)
- purchase: ISO and national standards bodies (price not checked)

### levels-binary-equivalence_dietrich_2025
- cite: Dietrich, J.; White, T.; Hassanshahi, B.; Krishnan, P. (2025). Levels of Binary Equivalence for the Comparison of Binaries from Alternative Builds. IEEE International Conference on Software Maintenance and Evolution (ICSME 2025). doi:10.1109/ICSME64153.2025.00058. arXiv:2410.08427
- type: conference
- tier: T2
- copyright: OL:CC-BY-SA-4.0 (arXiv licence)
- read-copy: https://arxiv.org/pdf/2410.08427 (preprint; library/levels-binary-equivalence_dietrich_2025.pdf, .txt)
- found: 2026-11-10 snowball (forward) from reproducible-builds-supply-chains_lamb_2022, OpenAlex cites: filter (129 citing works)
- areas: P0-11, P2-12
- summary: When several independent parties build the same source, bitwise (hash) equality is often too strict to decide whether build A confirms build B; the paper proposes graded notions of equivalence, modelled on code-clone types.
  Level 1: identical byte sequences (sound, transitive, provenance = positions of differing bytes). Level 2: differences only in non-semantic bytes (e.g. debug attributes) and/or an isomorphic reordering (e.g. member or constant-pool order) — must be transitive and explain non-equivalence.
  Level 3: semantically equivalent instruction sequences via a normalising (possibly lossy) mapping to an abstract representation — transitive, with provenance. Level 4: semantically similar (statistical or learned similarity), without transitivity or provenance.
  Argues for a trade-off: equivalence between very different build environments is worth more as evidence (an adversary is unlikely to compromise all in the same way) but can usually only be shown at a weaker level, which is itself less trusted.
  The equivalence tooling's own quality and the provenance it gives for non-equivalence statements matter for trust.
- concepts: alternative builds; independent rebuilders; bitwise equality; graded equivalence levels 1–4; noise elimination; isomorphic reordering; normalisation / lifting to an intermediate representation; soundness vs "soundiness";
  provenance of non-equivalence statements; transitivity; value vs trust Pareto front; explainable builds.
- inputs/outputs: two binaries from the same source → equivalence verdict at a stated level + explanation of differences.
- materials/conditions: 14 156 pairs of independently built Java archives from several providers (as stated).
- reported-results: 26.49 % of pairs differed in at least one class file (so hashes differed); under the proposed relations the share of pairs with non-equivalent classes dropped to 13.65 % in some configurations (as stated).
- stated-limitations: experiments on one bytecode ecosystem; level 3/4 relations face corner cases with reflection and compiler changes.
- related: aosp-system-image-reproducibility_poll_2021 (accountable differences); slsa-build-provenance-v12_openssf_2025; ultra-fast-consistency-testing_milroy_2018 (statistical rather than bitwise acceptance in another domain).

### source-code-archiving-reproducible-deployment_courtes_2024
- cite: Courtès, L.; Sample, T.; Tournier, S.; Zacchiroli, S. (2024). Source Code Archiving to the Rescue of Reproducible Deployment. ACM Conference on Reproducibility and Replicability (ACM REP '24), Rennes, 10 pp. doi:10.1145/3641525.3663622
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0 (publisher version and HAL hal-04586520 listed as CC BY)
- read-copy: https://arxiv.org/pdf/2405.15516 (preprint v1; library/source-code-archiving-reproducible-deployment_courtes_2024.pdf, .txt)
- found: 2026-11-10 snowball (forward) from reproducible-builds-supply-chains_lamb_2022 (OpenAlex cites:)
- areas: P0-11, P2-12
- summary: Re-deploying a pinned software environment years later fails if upstream source code has vanished; the paper connects a functional deployment tool to a universal source archive so that every package source,
  identified by its cryptographic hash in the package definition, can be fetched from the archive when the original location is gone.
  Problems addressed: the deployment tool hashes a normalised file-tree serialisation or the exact compressed archive file, while the source archive identifies content by version-control tree hashes and stores unpacked contents only;
  solved by having the archive expose additional hash types for directories and by "disassembling" compressed archive files into stored content plus a small metadata description from which the exact original file can be reassembled bit for bit.
  A linting step requests archiving of version-controlled sources as packages are added.
  Measures link rot and archive coverage over five years of package-set history.
- concepts: link rot; source availability as a precondition of reproducible deployment; content-addressed fallback download; normalised archive (file-tree serialisation) hash vs version-control tree hash; extrinsic identifier mapping (hash type ↔ archive identifier);
  disassembly/reassembly of compressed archive files; non-reproducibility of creating compressed archives; on-demand archiving; time-machine redeployment.
- reported-results: 96.4 % of package sources still available unaltered upstream after one year, 91.5 % after five years; 97.3 % of 41 521 tested compressed source archives could be reassembled bit-identically from archived content plus metadata (as stated).
- stated-limitations: some archive formats and compression variants (a few percent of sources) not handled; archive-side hash lookups not yet computed for all content; non-version-controlled sources cannot be submitted on demand.
- related: secure-supply-chain-guix_courtes_2023; archiving-referencing-source-code-swh_dicosmo_2020; build-environments-space-time_malka_2024; software-heritage-why-how_dicosmo_2017.

### docker-not-reproducibility_malka_2026
- cite: Malka, J.; Zacchiroli, S.; Zimmermann, T. (2026). Docker Does Not Guarantee Reproducibility. arXiv:2601.12811 (v1, 2026-01-19), 28 pp.
- type: preprint
- tier: T3
- copyright: OL:CC-BY-4.0 (arXiv licence)
- read-copy: https://arxiv.org/pdf/2601.12811 (v1; library/docker-not-reproducibility_malka_2026.pdf, .txt)
- found: 2026-11-10 snowball (forward) from reproducible-builds-supply-chains_lamb_2022 (OpenAlex cites:)
- areas: P0-11, P2-12
- summary: Tests the common claim that container images built from recipe files make environments reproducible. A systematic literature review collects the beliefs and recommended practices
  (pinning base images by digest, pinning package versions, avoiding network fetches, fixing the build timestamp); an empirical study rebuilds 5298 historical image builds from 2023 continuous-integration logs
  and compares them with the originals under a ladder of definitions: rebuildable, same packages, same major, major+minor and exact package versions, same files (bitwise per file), same image hash.
  Concludes that no tested definition is guaranteed and no set of recipe rules reliably yields reproducible images; notes a trade-off between pinning (reproducibility) and taking security updates.
- concepts: container image as layered file-system snapshot (OCI); recipe-based rebuild vs stored image; rebuildability; functional (package-level) vs bitwise reproducibility; mutable tags vs digest pinning; build timestamp variable support unused; base-image availability; recipe "smells".
- reported-results: about 72 % of jobs still rebuilt less than two years later; of 1537 comparable images: 72.6 % rebuildable, 37.3 % same package set, 26.4 % same major versions, 17.6 % same major+minor, 4.6 % same exact versions, 0.3 % same files; no image matched its original hash (as stated).
- stated-limitations: data from one CI ecosystem and one year; recipes analysed are not representative of all uses; best-practice effects measured with weak statistical signal.
- related: build-environments-space-time_malka_2024; functional-package-reproducible-scale_malka_2025; source-date-epoch-spec_reproduciblebuilds_2017; hardware-variability-docker-guix_vila_2024; levels-binary-equivalence_dietrich_2025 (graded equivalence).

### ro-crate-computational-experimental-provenance_ott_2026
- cite: Ott, C.; Schneider, K.; Weil, H.L.; Wetzels, F.; Zimmer, D.; Garth, C.; Mühlhaus, T. (2026). Fusion of computational and experimental provenance in RO-Crate. Journal of Integrative Bioinformatics. doi:10.1515/jib-2025-0050
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: PMC13526443 full text via NCBI efetch (publisher version; library/ro-crate-computational-experimental-provenance_ott_2026.xml, .txt); the publisher site answered with a holding page (HTTP 202)
- found: 2026-11-10 snowball (forward) from workflow-run-provenance-ro-crate_leo_2024 (OpenAlex cites:)
- areas: P0-11, P0-12
- summary: Life-science research-data context; the provenance model is domain-neutral and transfers to "physical measurement followed by computational analysis" records.
  Experimental provenance (investigation, study and assay with parameterised laboratory protocols and executed lab processes linking input materials to outputs) and computational provenance
  (workflow definitions and execution traces in Workflow Run RO-Crate) are usually kept in separate models; the paper defines a profile in which a workflow is also typed as a laboratory protocol and a workflow run as a laboratory process,
  so one queryable graph connects samples, measurement assays, parameters, workflow runs and outputs.
  Granularity is a profile-guided choice: a minimal single end-to-end run with declared inputs/outputs is valid, and richer step-level traces can be added incrementally.
  Contrasts this packaging-first approach with PROV-extension approaches (each extension is a modelling "dialect" with fixed granularity, often tied to one workflow system) and with CWLProv (rich but multi-file and little adopted).
- concepts: experimental vs computational provenance; prospective (protocol, workflow definition) vs retrospective (lab process, workflow run) provenance; multi-typing of entities (CreateAction + LabProcess);
  investigation–study–assay (ISA) model; FAIR digital object; profile-constrained packaging; minimal → recommended → full compatibility pathway; single provenance graph across domains.
- stated-limitations: annotations not yet acted on by some registries; relies on schema.org/Bioschemas types; interoperability with PROV-native tools is indirect.
- related: workflow-run-provenance-ro-crate_leo_2024; workflow-provenance-cwlprov_khan_2019; ro-crate-research-artefacts_soilandreyes_2022; prov-data-model_w3c_2013.

### rerun-repeat-reproduce-reuse-replicate_benureau_2018
- cite: Benureau, F.C.Y.; Rougier, N.P. (2018). Re-run, Repeat, Reproduce, Reuse, Replicate: Transforming Code into Scientific Contributions. Frontiers in Neuroinformatics 11:69. doi:10.3389/fninf.2017.00069
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.frontiersin.org/articles/10.3389/fninf.2017.00069/pdf (publisher version; library/rerun-repeat-reproduce-reuse-replicate_benureau_2018.pdf, .txt)
- found: 2026-11-10 snowball (forward) from numerical-reproducibility-parallel-reduction_collange_2015 (OpenAlex cites:, saturation check)
- areas: P0-11
- summary: Defines five cumulative properties a research program should have, illustrated by successive versions of a tiny random-walk program:
  re-runnable (R1: can be executed again — not intrinsic, depends on the environment, so the code must describe its execution environment in enough detail to recreate it),
  repeatable (R2: produces the same output when re-run — requires making randomness deterministic, e.g. fixed and recorded seeds, and comparing outputs mechanically rather than by eye),
  reproducible (R3: another person can re-obtain the published result from the original code — requires recording the exact code version (e.g. revision identifier), parameters, seed and environment with the results, and archiving code and data in a long-term repository),
  reusable (R4: easy to use, understand and modify) and replicable (R5: the article's description suffices to write new code that obtains the same result).
  Notes that language-level changes (e.g. a random generator's behaviour across interpreter versions) can silently break repeatability.
- concepts: re-runnable / repeatable / reproducible / reusable / replicable (R1–R5); execution-environment description; determinism and seeds; recording code revision with results; refusing to run on uncommitted changes; long-term archiving of code; replication from the text alone.
- related: reproducibility-replicability-terminology_plesser_2018; sources-irreproducibility-machine-learning_gundersen_2023 (degrees of reproducibility); archiving-referencing-source-code-swh_dicosmo_2020.
- stated-limitations: illustrative, single toy program.

### workflow-reproducibility-extreme-scales_pouchard_2019
- cite: Pouchard, L.; Baldwin, S.; Elsethagen, T.; Jha, S.; Raju, B.; Stephan, E.; Tang, L.; Kleese Van Dam, K. (2019). Computational reproducibility of scientific workflows at extreme scales. International Journal of High Performance Computing Applications 33(5):763–776. doi:10.1177/1094342019839124
- type: journal
- tier: T1
- copyright: FR (accepted manuscript by US national-laboratory contractor staff, distributed by OSTI under the DOE public-access notice; publisher version PW)
- read-copy: https://www.osti.gov/servlets/purl/1542776 (accepted manuscript BNL-211854-2019-JAAM; library/workflow-reproducibility-extreme-scales_pouchard_2019.pdf, .txt)
- found: 2026-11-10 snowball (forward) from numerical-reproducibility-parallel-reduction_collange_2015 (OpenAlex cites:, saturation check)
- areas: P0-11
- summary: Treats computational reproducibility as several axes — replicability of scientific results, numerical reproducibility for code correctness, and performance reproducibility (run-time behaviour under contention and heterogeneity) —
  and argues each community must set its own goals and error bounds. Bitwise reproducibility is used in a climate-model project during code development to stabilise versions on fixed inputs, then relaxed once the code is stable,
  because enforcing it in parallel runs would over-constrain execution order.
  Proposes capturing provenance together with performance metrics for every run and storing them in a queryable store: in the climate case, a standardised set-up script records parameters, machine configuration (core count, nodes),
  code revision plus a diff of uncommitted local changes and compiler flags; a stored run was re-generated from provenance alone and reproduced bit for bit on the same machine.
- concepts: replicability vs numerical reproducibility vs performance reproducibility; bitwise reproducibility as a development-phase tool; provenance harvesting; capture of uncommitted code changes; run-configuration standardisation;
  reproducibility campaign; performance fluctuations (contention, memory order, I/O); multi-level reproducibility with trade-offs.
- reported-results: bit-for-bit reproduction of a low-resolution climate case from harvested provenance on the same machine; a higher-resolution case revealed missing captured directory-structure information (as stated).
- stated-limitations: reproduction shown on the same machine only; provenance capture incomplete for larger cases; performance reproducibility not achievable when workflows are themselves non-deterministic.
- implementations-mentioned: provenance and performance frameworks built by the authors (names as in the paper; tools → P2-12).
- related: ensemble-consistency-test-cesm_baker_2015; ultra-fast-consistency-testing_milroy_2018; workflow-provenance-cwlprov_khan_2019.

### cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021
- cite: Mukunoki, D.; Ozaki, K.; Ogita, T.; Iakymchuk, R. (2021). Conjugate Gradient Solvers with High Accuracy and Bit-wise Reproducibility between CPU and GPU using Ozaki scheme. HPC Asia 2021 (International Conference on High Performance Computing in Asia-Pacific Region), ACM, pp. 100–109. doi:10.1145/3432261.3432270
- type: conference
- tier: T2
- copyright: OL:CC-BY-4.0 (publisher version as listed by OpenAlex); read copy is the HAL preprint under HAL author-authorisation terms
- read-copy: https://hal.science/hal-02986873/document (preprint v1, 2020-11-03; library/cg-bitwise-reproducibility-cpu-gpu_mukunoki_2021.pdf, .txt); dl.acm.org returns HTTP 403 to automated clients
- found: 2026-11-10 snowball (forward) from numerical-reproducibility-parallel-reduction_collange_2015 (OpenAlex cites:, saturation check); B2 scope addition "non-determinism of GPU components"
- areas: P0-11, P1 (iterative solvers)
- summary: In Krylov iterative solvers such as conjugate gradient, rounding and non-deterministic reduction order make both the solution and the number of iterations differ between platforms, even for identical input.
  Makes every inner-product-based operation (dot product, sparse matrix-vector product) correctly rounded and therefore order-independent by an error-free splitting of the operands into several floating-point slices
  whose products are computed exactly with ordinary vendor linear-algebra routines and summed exactly; this yields bitwise-identical solutions and iteration counts across two CPU and two GPU platforms.
  Implementation details stated as necessary: preventing the compiler from re-associating expressions, using explicit intrinsics on the GPU, and implementing the vector update with explicit FMA because automatic FMA use is unknown.
- concepts: Krylov/CG convergence sensitivity to rounding; cross-platform (CPU–GPU) bitwise reproducibility; correctly rounded dot product; error-free transformation by operand splitting (Ozaki scheme); exact accumulation;
  reuse of non-reproducible vendor libraries inside a reproducible scheme; compiler re-association control; explicit FMA.
- inputs/outputs: sparse symmetric positive-definite system → solution and iteration count identical across platforms.
- reported-results: standard double precision gave non-identical solutions and iteration counts across platforms in most cases; the reproducible variant gave identical results on all four platforms
  and sometimes converged in fewer iterations; execution-time overhead about 8–41 times on CPUs in the reported test matrices (as stated).
- stated-limitations: large overhead depending on the number of split slices; CPU implementation did not yet use the faster sparse-matrix kernel path; optimal splitting parameter found by trial.
- related: numerical-reproducibility-parallel-reduction_collange_2015; reproducible-summation-blas_ahrens_2016; floating-point-arithmetic-survey_boldo_2023; P1 iterative CT reconstruction (CG/Krylov methods).

### audit-bodies-trustworthy-repositories_ccsds_2024
- cite: CCSDS (2024). Requirements for Bodies Providing Audit and Certification of Candidate Trustworthy Digital Repositories. Recommended Practice CCSDS 652.1-M-3 (Magenta Book, Issue 3, December 2024). Consultative Committee for Space Data Systems, Washington DC. (Counterpart of ISO 16919; earlier issues 652.1-M-1 and -M-2.)
- type: standard
- tier: T1
- copyright: FR (CCSDS publication, free download)
- read-copy: https://ccsds.org/Pubs/652x1m3.pdf (publisher version; library/audit-bodies-trustworthy-repositories_ccsds_2024.pdf, .txt)
- found: 2026-11-10 gap lead "ISO 16919" (L3 gaps), resolved to its free CCSDS counterpart; ccsds.org Pubs index pattern
- areas: P0-11
- summary: Requirements for organisations that audit and certify digital repositories against CCSDS 652.0 / ISO 16363, written as a small set of additions to the general conformity-assessment standard for bodies certifying management systems (ISO/IEC 17021-1),
  following its clause structure and substituting "trusted digital repository" for "management system".
  "Trustworthy" is defined as able to maintain the understandability and usability of digitally encoded information over the long term.
  Additions cover impartiality, auditor competence (qualifications and experience as criteria), on-site audits with remote audit only in extraordinary circumstances, audit duration rules, and procedures for granting, reducing, suspending or withdrawing certification.
- concepts: third-party certification of repositories; accreditation of certification bodies; ISO/IEC 17021-1 overlay; trustworthy digital repository (TDR); auditor competence; audit duration; surveillance and recertification.
- related: trustworthy-digital-repositories-audit_ccsds_2024 (= ISO 16363, the audit criteria); oais-reference-model_ccsds_2024; coretrustseal-requirements-2026-2028_coretrustseal_2025 (lighter-weight certification); ISO 16919 (PW, ISO adoption — not checked for current edition).
- governs: who may certify an archive as trustworthy; relevant only if an inspection-record archive sought formal certification (the project itself will not seek certification).

### product-data-preservation-metadata_lubell_2010
- cite: Lubell, J. (2010). Metadata for Long Term Preservation of Product Data. Proceedings of the International Symposium on XML for the Long Haul: Issues in the Long-term Preservation of XML, Montréal, 2 August 2010. Balisage Series on Markup Technologies vol. 6. doi:10.4242/BalisageVol6.Lubell01
- type: conference
- tier: T2
- copyright: PD (official contribution of NIST; not subject to copyright in the United States, as stated)
- read-copy: https://www.balisage.net/Proceedings/vol6/html/Lubell01/BalisageVol6-Lubell01.html (publisher version; library/product-data-preservation-metadata_lubell_2010.html, .txt)
- found: 2026-11-10 saturation query (Crossref) "long-term preservation of measurement data metrology archive"
- areas: P0-11, P0-03
- summary: Explains why long-term archiving of engineering product data (3D models, dimensions and tolerances, annotations, test analyses, datasets, documentation) is harder than for library material:
  many evolving formats, mismatch between standards and their implementations, and access needs that differ by use.
  Frames end-user access for an OAIS designated community as the "3Rs": reference (read and render faithfully), reuse (open and modify in a suitable software/hardware environment) and rationale (also explain the design decisions — intent);
  each level demands different granularity and packaging. Surveys digital-library metadata and packaging standards (Dublin Core, METS, PREMIS) and finds they need augmentation with product-specific descriptive information,
  proposing to draw it from technical-data-package option worksheets (top-down) and a product-life-cycle-support reference data library (bottom-up) inside a METS profile.
- concepts: product data; reference / reuse / rationale (3Rs); designated community; descriptive information (OAIS); METS profile; technical data package (TDP); product life cycle support (PLCS) reference data library; standards–implementation mismatch; format multiplicity.
- stated-limitations: position paper; proposed METS profile and prototype left as next steps.
- related: lotar-en9300-series_asd_2026; oais-reference-model_ccsds_2024; premis-data-dictionary-v3_premis_2015; loc-step-file-format-description_loc; P0-03 (Lubell's STEP/PMI papers).

### loc-gzip-format-description_loc
- cite: Library of Congress (2024). GZIP (format description fdd000599, last significant update 2024-01-30, draft status preliminary). Sustainability of Digital Formats. https://www.loc.gov/preservation/digital/formats/fdd/fdd000599.shtml
- type: web (archival format assessment)
- tier: T1
- copyright: PD (US federal government work)
- read-copy: https://www.loc.gov/preservation/digital/formats/fdd/fdd000599.shtml (library/loc-gzip-format-description_loc.html, .txt)
- found: 2026-11-10 LoC format browse list (screened in the snowball pass); entry added 2026-11-11 after user decision 2026-11-10 (§ 4.2 DEFLATE clause)
- areas: P0-11, P0-04
- summary: LoC's archival assessment of GZIP, a single-stream lossless compression wrapper (.gz) specified in RFC 1952 (v4.3), whose body is a DEFLATE stream (RFC 1951).
  Per LoC: a file is a sequence of concatenated "members", each with a 10-byte header (magic number, method byte, modification time), optional extra fields (e.g. original file name, header CRC16),
  the compressed payload and an 8-byte footer (CRC-32 of the uncompressed data and its length modulo 2^32); commonly combined with tar (.tar.gz) to bundle files and directory structure.
  Sustainability factors as stated: fully disclosed (two informational RFCs with unlimited distribution); wide adoption; no external dependencies; no encryption or technical protection;
  low transparency (needs software to read; building a decoder from scratch needs some sophistication); self-documentation limited to the header fields.
  IP status as stated on the page: the reference program is free software under GPL-3.0-or-later; the specification text is copyrighted by its author with unlimited distribution; no restriction on the format stated.
  LoC holds many GZIP files (mainly web archives); its Recommended Formats Statement lists GZIP as preferred for web archives.
- concepts: lossless compression wrapper; member concatenation; CRC-32 fixity inside the file; header timestamp and original file name (a source of build non-determinism, cf. source-date-epoch-spec_reproduciblebuilds_2017);
  zlib vs gzip vs raw DEFLATE wrappings (zlib wrapping: 6 bytes, Adler-32; gzip: at least 18 bytes, CRC-32); identifiers: MIME application/gzip (RFC 6713), PRONOM x-fmt/266, Wikidata Q10287816, NARA NF00204, magic 1F 8B 08.
- inputs/outputs: any byte stream in; compressed member(s) with integrity check out.
- stated-limitations: single stream only (bundling needs tar or similar); integrity check detects but does not correct errors; no encryption.
- related: RFC 1951, RFC 1952, RFC 6713 (rfc-editor.org); loc-png-format-description_loc (same compression inside a zlib wrapping); format-sustainability-factors_loc_2026; P0-04 holds container and codec specifications.

### loc-png-format-description_loc
- cite: Library of Congress (2025). PNG (Portable Network Graphics) (format description fdd000153, last significant update 2025-07-14, draft status full). Sustainability of Digital Formats. https://www.loc.gov/preservation/digital/formats/fdd/fdd000153.shtml
- type: web (archival format assessment)
- tier: T1
- copyright: PD (US federal government work)
- read-copy: https://www.loc.gov/preservation/digital/formats/fdd/fdd000153.shtml (library/loc-png-format-description_loc.html, .txt)
- found: 2026-11-10 LoC format browse list (screened in the snowball pass); entry added 2026-11-11 after user decision 2026-11-10 (§ 4.2 DEFLATE clause)
- areas: P0-11, P0-04, P0-05
- summary: LoC's archival assessment of PNG, a lossless raster format (datastream + file format) maintained by the W3C PNG Working Group; editions: W3C 1.0 (1996), 1.1, 1.2,
  ISO/IEC 15948:2004 (= W3C Second Edition) and W3C Third Edition Recommendation (2025-06-24; adds frame-based animation, APNG).
  Structure per LoC: an 8-byte signature followed by chunks (length, type, data, CRC); critical chunks IHDR, PLTE, IDAT, IEND, plus optional ancillary chunks; the only compression method defined is DEFLATE with a window of at most 32 KiB, always lossless.
  Indexed, greyscale and truecolour images with optional alpha; sample depths 1–16 bits; gamma, chromaticity and full ICC profile chunks; text chunks with predefined keywords (Title, Author, Description, Creation Time, Software, Source, Comment…);
  XMP embedding possible but practice is inconsistent.
  Sustainability factors as stated: open standard, fully documented; very wide adoption (LoC holds over 52 million PNG files, 2025; listed as preferred or acceptable by several national archives per the OPF comparison);
  IP status as stated on the page: none; no external dependencies; no technical protection; security notes only for application-extension and unregistered chunks.
  LoC Recommended Formats Statement: preferred for digital photographs, other graphic images and 2D/3D CAD raster images (no version specified).
- concepts: chunk-based datastream; critical vs ancillary chunks; per-chunk CRC (in-file fixity); 16-bit greyscale samples (relevant to storing CT slices or projections as 2D images); text-chunk metadata keywords (Software, Creation Time, Source as provenance carriers);
  identifiers: image/png, PRONOM fmt/11, fmt/12, fmt/13, NARA NF00381–NF00383 and NF00647, Wikidata Q178051.
- inputs/outputs: 2D raster image (single frame, or frames with APNG) in; lossless chunked file out.
- stated-limitations: limited and inconsistent metadata practice (XMP/EXIF); no CMYK; larger files than lossy formats; still 2D only (no volumetric structure).
- related: ISO/IEC 15948:2004 (PW; W3C Second Edition is the same text, free); W3C PNG Third Edition (2025); loc-gzip-format-description_loc (same compression, gzip wrapping); format-sustainability-factors_loc_2026.

### kriterienkatalog-vertrauenswuerdige-langzeitarchive_nestor_2008
- cite: nestor-Arbeitsgruppe Vertrauenswürdige Archive – Zertifizierung (Bergmeyer, W.; Dobratz, S.; Hänger, A.; Huth, K.; Keitel, C.; Klump, J.; Korb, N.; Rödig, P.; Rohde-Enslin, S.; Schoger, A.; Schröder, K.; Steinke, T.; Strathmann, S.; Wiesenmüller, H.) (2008).
  nestor-Kriterien: Kriterienkatalog vertrauenswürdige digitale Langzeitarchive, Version 2. nestor-materialien 8. Frankfurt am Main: nestor c/o Deutsche Nationalbibliothek. urn:nbn:de:0008-2008021802
- title-orig: nestor-Kriterien: Kriterienkatalog vertrauenswürdige digitale Langzeitarchive
- title-en: nestor criteria: catalogue of criteria for trusted digital long-term repositories (an English edition, nestor-materialien 8 eng, 2009, exists; not read)
- lang: de
- type: report (criteria catalogue; basis of DIN 31644)
- tier: T2
- copyright: FR (no licence or rights statement in the document)
- read-copy: https://files.dnb.de/nestor/materialien/nestor_mat_08.pdf (publisher copy; fetched via WebFetch because the host did not resolve from the local shell; library/kriterienkatalog-vertrauenswuerdige-langzeitarchive_nestor_2008.pdf, .txt)
- found: 2026-11-11 WebSearch "nestor Kriterienkatalog vertrauenswürdige digitale Langzeitarchive Version 2"
- areas: P0-11
- summary: German criteria catalogue for assessing whether a digital long-term repository (digitales Langzeitarchiv, dLZA) is trustworthy, written by archives, libraries, museums and a research data centre, aligned with OAIS terms and functions.
  Defines the repository as an organisation (people + technical systems) responsible for long-term preservation, availability and interpretability for a defined target group (Zielgruppe ≈ OAIS Designated Community),
  "long-term" meaning across changes of hardware, software and target group; distinguishes Langzeitarchivierung from IT "archiving" in the short-term sense (zip/tar archives).
  Trustworthiness is defined as a system operating according to its goals and specifications; integrity, authenticity, confidentiality and availability are the IT-security base values.
  Derivation principles: abstraction, OAIS terminology; application principles: documentation, transparency (internal/external, restricted disclosure to a certifier), adequacy (Angemessenheit: criteria judged against the repository's own goals) and assessability (indicators where no measurable property exists).
  14 criteria in three groups: A organisational framework (goals, target groups, access and interpretability, legal and contractual rules, financing, staff, long-term planning, succession, quality management and documentation);
  B handling of objects (integrity and authenticity at ingest, archival storage and access; technical planning; SIP/AIP/DIP specification; significant properties; technical control; transformation; storage and readability; preservation strategies;
  identification of objects and relations; metadata for description, structure, technical, logistical/rights and provenance; package-structure preservation); C infrastructure and security. Includes a checklist, glossary and an English/German core-requirements annex.
- concepts: digitales Langzeitarchiv; Vertrauenswürdigkeit; Zielgruppe; Informationsobjekt, Repräsentation, Repräsentationsinformation; Inhaltsdaten vs Metadaten; Informationspaket (Übergabe-, Archiv-, Nutzungspaket = SIP/AIP/DIP);
  signifikante Eigenschaften (significant properties: choose which properties to keep, possibly keep several representations); Integrität, Authentizität auf allen Stufen; Angemessenheit; Bewertbarkeit; Transparenz.
- inputs/outputs: repository documentation and practice in; a criteria-by-criteria self-assessment or certification evidence out.
- stated-limitations: criteria are abstract and goal-relative; examples reflect 2008 practice and are not exhaustive; some trust properties have no measurable indicator.
- related: oais-reference-model_ccsds_2024; trustworthy-digital-repositories-audit_ccsds_2024; DIN 31644 (derived standard); nestor-Siegel (extended certification); coretrustseal-requirements-2026-2028_coretrustseal_2025.

### din-31644-trustworthy-archives_din_2012
- cite: DIN 31644:2012-04 Information und Dokumentation – Kriterien für vertrauenswürdige digitale Langzeitarchive / Information and documentation – Criteria for trustworthy digital archives (status: current)
- title-orig: Information und Dokumentation – Kriterien für vertrauenswürdige digitale Langzeitarchive
- lang: de
- copyright: PW
- scope: German national standard that turns the nestor criteria catalogue into a framework standard for trustworthy digital long-term archives (per the contents list and the DIN committee page).
  Contents list: terms; realisation and evaluation of trustworthy archives; application principles (documentation, transparency, adequacy, assessability);
  criteria in three groups — organisational framework (goals, appropriate use of information objects and their representations, legal and contractual rules, planning),
  handling of information objects and their representations (integrity, authenticity, handling of packages, data management), infrastructure and security;
  informative annexes: English–German term concordance, examples of archives, examples per criterion.
- governs: trust criteria for any organisation that keeps digital records long term (self-assessment; basis of the nestor seal).
- related: kriterienkatalog-vertrauenswuerdige-langzeitarchive_nestor_2008 (source catalogue, free); din-31645-transfer-long-term-archives_din_2011; ISO 16363 / CCSDS 652.0 (trustworthy-digital-repositories-audit_ccsds_2024); nestor-Siegel.
- source-of-info: https://www.din.de/en/getting-involved/standards-committees/nid/publications/wdc-beuth:din21:147058907 and table-of-contents PDF …/toc-1854419/download (library/din-31644-trustworthy-archives_din_2012.pdf, .txt)
- purchase: DIN Media, from EUR 119.20 (checked 2026-11-11)
- areas: P0-11
- found: 2026-11-11 WebSearch "DIN 31644 Kriterien für vertrauenswürdige digitale Langzeitarchive …"

### din-31645-transfer-long-term-archives_din_2011
- cite: DIN 31645:2011-11 Information und Dokumentation – Leitfaden zur Informationsübernahme in digitale Langzeitarchive / Information and documentation – Guide to the transfer of information objects into digital long-term archives (status: current)
- title-orig: Information und Dokumentation – Leitfaden zur Informationsübernahme in digitale Langzeitarchive
- lang: de
- copyright: PW
- scope: Organisational guide for transferring information objects from a producer into a digital long-term archive while keeping integrity and authenticity; assigns responsibilities to producer and archive per planning step;
  covers one-off transfers and repeated or automated transfer processes (DIN page).
  Contents list: objects (selection of information to archive, analysis of the data export, adapting objects, selection and responsibility for metadata, identification, definition and documentation of significant properties);
  processes (definition of transfer packages: relationships, content structure, package identification; validation processes and their degrees of fulfilment, people, tools and timing; transfer from the producer system: framework analysis, infrastructure check, implementation);
  management (legal and contractual conditions incl. copyright status, liability; transfer agreement and transfer protocol; cost and staff estimates); normative annex A overview of planning steps; informative annex B metadata standards and a classification of significant properties.
- governs: the ingest (Übernahme) step between a producing system — e.g. a measurement or inspection system — and an archive.
- related: din-31644-trustworthy-archives_din_2012; OAIS producer–archive interface (CCSDS 651.0 / ISO 20652, not in the corpus); oais-reference-model_ccsds_2024.
- source-of-info: https://www.din.de/en/getting-involved/standards-committees/nid/publications/wdc-beuth:din21:145158117 and table-of-contents PDF …/toc-1818277/download (library/din-31645-transfer-long-term-archives_din_2011.pdf, .txt)
- purchase: DIN Media, from EUR 97.40 (checked 2026-11-11)
- areas: P0-11
- found: 2026-11-11 WebSearch "DIN 31644 … DIN 31645 Leitfaden Informationsübernahme"

### tr-esor-preservation-evidence_bsi_2024
- cite: Bundesamt für Sicherheit in der Informationstechnik (2024). BSI Technische Richtlinie 03125: Beweiswerterhaltung kryptographisch signierter Dokumente (TR-ESOR), Hauptdokument, Version 1.3 (2022-03-31), update 1.3-1 (2024-10-21). Bonn: BSI.
- title-orig: Beweiswerterhaltung kryptographisch signierter Dokumente (TR-ESOR)
- title-en: Preservation of evidence of cryptographically signed documents (BSI title)
- lang: de (an English edition and an English guideline TR-ESOR-LEIT v1.3 exist; not read)
- type: report (government technical guideline, with annexes and a certification scheme)
- tier: T2
- copyright: FR (© BSI 2024; no licence or use restriction stated)
- read-copy: https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Publikationen/TechnischeRichtlinien/TR03125/BSI_TR_03125_V1_3_1.pdf (publisher; library/tr-esor-preservation-evidence_bsi_2024.pdf, .txt)
- found: 2026-11-11 WebSearch "BSI TR-03125 TR-ESOR Beweiswerterhaltung kryptographisch signierter Dokumente"
- areas: P0-11, P0-12, P0-21
- summary: German federal technical guideline for keeping the evidential value (Beweiswert) of signed and unsigned electronic records over legally required retention periods; based on the eIDAS Regulation (EU 910/2014), the German trust-services act (VDG § 15)
  and the ETSI preservation standards (ETSI SR 019 510, TS 119 511, TS 119 512); it profiles existing formats rather than defining new ones.
  Defines integrity evidence as the technical ability to prove that information is unchanged, and authenticity as the ability to identify the issuer even after a long time.
  Core idea: signatures and time-stamps lose their proof value when algorithms or parameters stop being secure, so preserved data must be re-protected in time; a new qualified time-stamp over hash representations
  (hash trees, Evidence Records per RFC 4998 / RFC 6283, profiled in annex TR-ESOR-ERS) is legally sufficient, and validation data (certificates, revocation data) should be collected at signing/validation time and stored with the record.
  Specifies use cases of a preservation middleware (store signed and unsigned data, modify by versioning, retrieve, retrieve technical evidence, delete, retrieve preservation profiles and logs), self-contained archival information packages (XAIP, logical LXAIP, ASiC-AIP),
  a reference IT architecture (application – middleware – crypto module – long-term storage) with interface requirements, recommended document and exchange formats, organisational requirements and a conformity-certification scheme.
  Notes that some regimes (scientific studies, approval documentation) require research results to stay reproducible and evaluable over the retention period.
- concepts: Beweiswerterhaltung (preservation of evidential value); Integritätsnachweis; Authentizität; Bewahrungsdienst (preservation service); Archivzeitstempel / Neuzeitstempelung (re-time-stamping); Hashbaum (hash tree); Evidence Record (ERS);
  Validierungsdaten; selbsttragendes Archivinformationspaket (self-contained AIP: XAIP, LXAIP, ASiC-AIP); Preservation Evidence Policy (PEP); Eingangs-Hashwert / Eingangs-Zeitstempel (ingest hash or time-stamp for unsigned data); Aufbewahrungsfrist.
- inputs/outputs: records (signed or not) plus validation data in; preserved AIPs with evidence records and technical evidence (validation reports) out.
- stated-limitations: only the evidential value present from the start can be preserved; organisational hints are not a full security concept; formats limited to the profiles listed in the annexes.
- related: DIN 31647 (preservation of evidence of signed documents, DIN counterpart; not read); ETSI TS 119 511/512 (cited in P0-12); RFC 4998, RFC 6283; oais-reference-model_ccsds_2024; iso-14641-electronic-archiving_iso_2018.

### lza-forschungsdaten-bestandsaufnahme_neuroth_2012
- cite: Neuroth, H.; Strathmann, S.; Oßwald, A.; Scheffel, R.; Klump, J.; Ludwig, J. (eds.) (2012). Langzeitarchivierung von Forschungsdaten: Eine Bestandsaufnahme. Version 2.0. Boizenburg: Verlag Werner Hülsbusch / Göttingen: Universitätsverlag. ISBN 978-3-86488-008-7. urn:nbn:de:0008-2012031401
- title-orig: Langzeitarchivierung von Forschungsdaten: Eine Bestandsaufnahme
- title-en: Long-term archiving of research data: a stocktaking
- lang: de
- type: book (edited volume, nestor)
- tier: T2
- copyright: OL:CC-BY-NC-SA-3.0 (digital version; simple use rights with the publisher)
- read-copy: https://publikationen.ub.uni-frankfurt.de/opus4/files/24341/nestor_lza_forschungsdaten_bestandsaufnahme.pdf (repository copy of the publisher PDF; library/lza-forschungsdaten-bestandsaufnahme_neuroth_2012.pdf, .txt)
- found: 2026-11-11 WebSearch "Langzeitarchivierung von Forschungsdaten Eine Bestandsaufnahme Neuroth 2012"
- areas: P0-11
- summary: Comparative survey of how eleven disciplines (social sciences, psycholinguistics, education, humanities, classics, geosciences, climate research, biodiversity, medicine, particle physics, astronomy) handle long-term archiving of research data,
  each chapter structured by the same guiding questions (cooperative structures, data and metadata, internal organisation, perspectives); framed by the OAIS model and the national and international state of discussion (DFG, Alliance initiative, Wissenschaftsrat).
  The synthesis (Ludwig) and the theses (Neuroth, Oßwald, Schwiegelshohn) state: data centres per discipline are the preferred structure, but criteria and checks for their trustworthiness were still open;
  almost every discipline has its own (mostly XML) metadata formats and a large variety of data formats, often vendor-specific, with open formats used where instruments and prescribed software allow;
  format diversity is limited either by a policy, de facto by instruments, or not at all; the authors argue that the larger risk is not format obsolescence as such but losing the technical environment and the background information needed to interpret the data;
  data volumes could not be quantified but were rising sharply; preparatory data management upstream of the archive has discipline-specific and generic parts.
- concepts: Forschungsdaten; Langzeitarchivierung vs Langzeitverfügbarkeit; digitales Kuratieren (digital curation); Datenzentrum; Nachnutzung; fachspezifische Metadatenformate; Formatvielfalt; proprietäre Gerätesoftware;
  Hintergrundinformation zur Interpretation (≈ OAIS Representation Information); Vertrauenswürdigkeit von Datenzentren.
- inputs/outputs: discipline practices in; comparative findings and theses out.
- stated-limitations: exemplary selection of disciplines; state as of 2011/2012; no engineering or metrology discipline among the eleven (the closest are physics and geosciences instrument data).
- related: kriterienkatalog-vertrauenswuerdige-langzeitarchive_nestor_2008; oais-reference-model_ccsds_2024; nestor Handbuch (Neuroth et al., 2010, v2.3; lead, not read).

### nf-z42-013-archivage-electronique_afnor_2020
- cite: AFNOR NF Z42-013:2020-10 Archivage électronique – Recommandations et exigences / Electronic archiving – Guidance and requirements (78 p.; status: current; replaces NF Z42-013:2009-03)
- title-orig: Archivage électronique – Recommandations et exigences
- lang: fr
- copyright: PW
- scope: French national standard setting functional, organisational and security requirements and recommendations for designing and operating an electronic archiving system (Système d'Archivage Électronique, SAE)
  whose aim is to keep an electronic record under conditions that preserve and demonstrate its integrity for the whole retention period (AFNOR catalogue summary).
  The 2009 edition (cancelled) covered technical and organisational measures for recording, archiving, consulting and communicating digital documents to ensure their preservation and integrity.
  Secondary sources (not used as sources) describe the 2020 edition as broader and less prescriptive than 2009, with 275 requirements and 95 recommendations, and certification through the NF 461 mark jointly with ISO 14641.
- governs: design and operation of an archiving system for records that may need to serve as evidence (archivage à valeur probatoire).
- related: iso-14641-electronic-archiving_iso_2018 (international counterpart, derived from the 2009 edition); NF Z42-020 (digital safe component, coffre-fort numérique; not read); NF Z44-022 MEDONA and SEDA (exchange model; see francearchives entry if added).
- source-of-info: https://www.boutique.afnor.org/fr-fr/norme/nf-z42013/archivage-electronique-recommandations-et-exigences/fa197009/260701 (library/nf-z42-013-archivage-electronique_afnor_2020.html, .txt)
- purchase: AFNOR boutique (price not shown in the static page; checked 2026-11-11); AFNOR states that its national and European collection can be consulted free of charge in its regional offices.
- areas: P0-11
- found: 2026-11-11 WebSearch "NF Z42-013 2020 archivage électronique …"

### cines-format-selection_cines
- cite: CINES – Centre Informatique National de l'Enseignement Supérieur (n.d., site © 2022). File format selection (Expertises – file format – sélection). https://www.cines.fr/preservation/expertises/file-format/selection/
- title-orig: Sélection des formats (page body in English on the French site)
- lang: en (French public institution; French terms: archivage pérenne, format pérenne, migration logique)
- type: web (policy page of a national preservation centre)
- tier: T3
- copyright: FR (© CINES 2022)
- read-copy: https://www.cines.fr/preservation/expertises/file-format/selection/ (library/cines-format-selection_cines.html, .txt)
- found: 2026-11-11 WebSearch "CINES archivage pérenne formats de fichiers acceptés PAC …"
- areas: P0-11
- summary: Format admission policy of the French national centre for long-term preservation of higher-education and research data (platform PAC). The first condition for archiving a format is that it can be fully exploited for an unlimited period,
  so a complete specification must be available, free and without time limits; the format may be proprietary if published. Three criteria: published, widely used (or soon to be), standardised if possible.
  Selection serves validity checking at ingest, migration and long-term readability; the policy minimises the number of accepted formats to keep logical migration and monitoring manageable.
  Format watch (veille) runs five lists: under review; potentially acceptable; accepted (the only public list, checked by the FACILE validation service); threatened by obsolescence (users asked to stop submitting); obsolete (no longer accepted; holdings to be migrated).
- concepts: archivage pérenne; format pérenne; veille de formats (format watch); migration logique (logical migration); validation de format à l'ingest; list lifecycle (review → candidate → accepted → threatened → obsolete); FACILE; PAC.
- inputs/outputs: candidate formats and monitoring signals in; format lists and migration triggers out.
- stated-limitations: criteria are qualitative; the accepted list is published separately (FACILE) and changes over time.
- related: format-sustainability-factors_loc_2026 (LoC factors, comparable criteria); loc-png-format-description_loc; oais-reference-model_ccsds_2024 (preservation planning); CINES PAC certification documents (Data Seal of Approval 2014–2017; not read).

### gb-t-18894-electronic-records-archiving_sac_2016
- cite: GB/T 18894-2016 电子文件归档与电子档案管理规范 / Specification on electronic documents archiving and electronic records management (recommended national standard; issued 2016-08-29, in force 2017-03-01; last review 2023-12-28: remains valid; status: current; replaces GB/T 18894-2002)
- title-orig: 电子文件归档与电子档案管理规范
- lang: zh
- copyright: PW (official text readable online only through the national full-text system; not fetched — detail pages return an empty body to scripts; university reposts not used, § 4.4)
- scope: Not read. Per the national catalogue: a management standard (CCS A14, ICS 01.140.20) under the National Archives Administration of China (国家档案局, committee 241), drafted by that administration.
  It is the general Chinese standard for moving electronic documents (电子文件) into the archive and managing them as electronic records (电子档案); it is the base text that later sector standards (government web pages, government services, CAD files, accounting vouchers) specialise.
- governs: archiving of electronic records produced by business systems in China (including technical and inspection documents of enterprises).
- related: GB/T 17678-2025 (CAD records; gb-t-17678-cad-files-archiving_sac_2025); GB/T 39784-2021 电子档案管理系统通用功能要求 (general functional requirements for electronic-records management systems); GB/T 29194-2012 电子文件管理系统通用功能要求;
  GB/T 31021.2-2014 (conformance-test rules for archive management systems); GB/T 39755.1/.2-2021 (electronic-records management capability system and its assessment); GB/T 33190-2016 (fixed-layout document storage and exchange format, OFD); GB/T 44555-2024 (packaging of electronic accounting vouchers);
  archival industry standards DA/T 47-2009 (requirements for long-term-preservation formats of fixed-layout electronic files) and the "four properties" test (真实性、完整性、可用性、安全性 authenticity, integrity, usability, security) described in DA/T test standards (not read); iso-15489-1-records-management_iso_2016.
- source-of-info: https://std.samr.gov.cn/gb/search/gbDetailed?id=71F772D81026D3A7E05397BE0A0AB82A (library/gb-t-18894-electronic-records-archiving_sac_2016.html, .txt); catalogue search JSON std.samr.gov.cn/gb/search/gbQueryPage
- purchase: Standards Press of China (price not checked); free online reading through openstd.samr.gov.cn for humans
- areas: P0-11
- found: 2026-11-11 WebSearch "GB/T 18894-2016 电子文件归档与电子档案管理规范 …" + SAMR catalogue query "18894"

### gb-t-17678-cad-files-archiving_sac_2025
- cite: GB/T 17678-2025 CAD电子文件归档与管理规范 / Specification for filing and management of CAD electronic records (recommended national standard; issued 2025-12-31, in force 2026-07-01; status: current; replaces GB/T 17678.1-1999 and GB/T 17678.2-1999)
- title-orig: CAD电子文件归档与管理规范
- lang: zh
- copyright: PW (official text not fetched; see gb-t-18894 entry for access)
- scope: Not read. Per the national catalogue: management standard (CCS A14, ICS 01.140.20) under the National Archives Administration (committee 241); drafted by the Central Archives with a commercial-aircraft manufacturer, an aviation-industry group, a space-technology group and a power-construction group —
  i.e. written for engineering design records. It merges and replaces the 1999 two-part standard on optical-disc storage, archiving and management of CAD files (part 1 archiving and records management; part 2 information structure on optical discs).
- governs: archiving and management of CAD (design) records, the Chinese counterpart topic to EN 9300 LOTAR (lotar-en9300-series_asd_2026).
- related: GB/T 18894-2016; GB/T 17679-1999 (conformance test of CAD file optical-disc archiving; current); lotar-en9300-series_asd_2026; loc-step-file-format-description_loc.
- source-of-info: https://std.samr.gov.cn/gb/search/gbDetailed?id=473EBB99D730455EE06397BE0A0ABB9A (library/gb-t-17678-cad-files-archiving_sac_2025.html, .txt)
- purchase: Standards Press of China (price not checked)
- areas: P0-11, P0-03
- found: 2026-11-11 SAMR catalogue query "电子档案", "电子文件"

### gb-t-23283-long-term-preservation-electronic-documents_sac_2026
- cite: GB/T 23283-2026 电子文档信息的长期保存 / Long-term preservation of electronic document-based information (recommended national standard, method standard; issued 2026-09-28, in force 2027-10-01; status: issued, not yet in force; replaces GB/Z 23283-2009 基于文件的电子信息的长期保存)
- title-orig: 电子文档信息的长期保存
- lang: zh
- copyright: PW (official text not fetched)
- scope: Not read. Per the national catalogue: modified adoption (MOD) of ISO/TR 18492:2005 (Long-term preservation of electronic document-based information); committee TC86/SC7 (document imaging, general issues); ICS 37.080; drafted by Renmin University of China and municipal archives of Beijing and Shanghai (one technology firm also listed).
  The 2009 predecessor was a guidance document (GB/Z) adopting the same ISO technical report; the 2026 edition raises it to a recommended national standard.
- governs: strategy-level guidance for keeping electronic document-based information usable and trustworthy over technology changes (ISO/TR 18492 topic).
- related: ISO/TR 18492:2005 (PW, not in the corpus); GB/T 23286.1-2009 and GB/T 23286.3-2021 (PDF/A-1 and PDF/A-3 adoptions; iso-19005-pdfa_iso_2020); WH/T 72-2015 (library digital-resource long-term-preservation information package) and WH/Z 1-2012 (preservation metadata) — Chinese culture-sector standards listed as related by the catalogue;
  planned standard 20255037-T-469 信息与文献 互操作和保存用数据交换协议 (information and documentation — data exchange protocol for interoperability and preservation; draft).
- source-of-info: https://std.samr.gov.cn/gb/search/gbDetailed?id=5CB12E0EFAAC2034E06397BE0A0A34FB (library/gb-t-23283-long-term-preservation-electronic-documents_sac_2026.html, .txt)
- purchase: Standards Press of China (price not checked)
- areas: P0-11
- found: 2026-11-11 SAMR catalogue query "长期保存"

### iso-tr-18492-long-term-preservation_iso_2005
- cite: ISO/TR 18492:2005 Long-term preservation of electronic document-based information (ISO/TC 171/SC 1; technical report; status: current per national catalogues)
- copyright: PW
- scope: Practical methodological guidance for keeping authentic electronic document-based information usable and retrievable when the retention period exceeds the life of the hardware and software that created it; addressed jointly to IT staff, document and records managers and archivists;
  applies to information produced by information systems and kept as evidence of business transactions; excludes creation, capture and classification of the documents (store and national-body summaries).
  Contents list: goals of a long-term preservation strategy; strategy elements — media renewal, metadata, migration; developing a strategy — policy, quality control, security, environmental control and monitoring; informative annex of national electronic-records programmes.
- governs: preservation strategy for records kept as evidence (e.g. inspection reports and their data) beyond technology lifetimes.
- related: national adoptions found in this pass — GB/T 23283-2026 (MOD; gb-t-23283-long-term-preservation-electronic-documents_sac_2026) and its predecessor GB/Z 23283-2009; ГОСТ Р 54989-2012/ISO/TR 18492:2005 «Обеспечение долговременной сохранности электронных документов» (Russian adoption, per secondary sources; portal unreachable);
  AS ISO 18492-2006 (Australia); PD ISO/TR 18492:2005 (UK); DIN catalogue entry (contents list used here). Neighbours: ISO/TR 15801 (trustworthiness of electronically stored information; ГОСТ Р 54471-2011), iso-14641-electronic-archiving_iso_2018, iso-15489-1-records-management_iso_2016.
- source-of-info: DIN table-of-contents PDF https://www.din.de/de/mitwirken/normenausschuesse/nid/veroeffentlichungen/wdc-beuth:din21:85305139/toc-9663389/download (library/iso-tr-18492-long-term-preservation_iso_2005.pdf, .txt); store summaries found by WebSearch (GSO, iss.rs, standards.ie)
- purchase: national stores (prices not checked)
- areas: P0-11
- found: 2026-11-11 lead from the Chinese catalogue (adoption note of GB/T 23283-2026) and a Russian WebSearch (ГОСТ Р 54989-2012); WebSearch "ISO/TR 18492:2005 … scope"

### oais-information-package-historiographical_kim_2025
- cite: Kim, B. (金 甫榮); Nakamura, S. (中村 覚); Yamada, T. (山田 太造); Watanave, H. (渡邉 英徳) (2025). デジタル資料の長期保存のためのOAIS参照モデルによる情報パッケージの作成：東京大学史料編纂所を事例に. デジタルアーカイブ学会誌 (Journal of the Japan Society for Digital Archive) 9(3):e15–e24. doi:10.24506/jsda.9.3_e15
- title-orig: デジタル資料の長期保存のためのOAIS参照モデルによる情報パッケージの作成：東京大学史料編纂所を事例に
- title-en: Creation of an information package based on the OAIS reference model for the long-term preservation of digital materials: the case of the Historiographical Institute, the University of Tokyo
- lang: ja
- type: journal (practice paper)
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.jstage.jst.go.jp/article/jsda/9/3/9_e15/_article/-char/ja/ (landing page with abstract only; PDF path disallowed by J-STAGE robots.txt, not fetched; library/oais-information-package-historiographical_kim_2025.html, .txt)
- found: 2026-11-11 J-STAGE API "デジタル保存"
- areas: P0-11
- summary: Maps the metadata of an operational image-digitisation progress-management system onto the elements of an OAIS Archival Information Package to find what blocks AIP creation in practice.
  Per the abstract, three issues arise: (1) how to describe and package technical metadata with preservation planning, workflow and interoperability in mind; (2) making explicit the information that supports authenticity; (3) deciding the range of information the organisation can actually control.
  Contribution as stated: testing the abstract AIP concept on a concrete production system — analogous to deriving an AIP from an inspection or scan-management database.
- concepts: OAIS参照モデル (OAIS reference model); 情報パッケージ / AIP (アーカイブ情報パッケージ); 保存メタデータ; 技術的メタデータ (technical metadata); 真正性 (authenticity); 統制可能な情報範囲 (controllable scope of information); デジタル保存; 長期保存.
- inputs/outputs: an existing production/management system's metadata in; a metadata-to-AIP mapping and a list of issues out.
- stated-limitations: single case (historical-document images); details only in the full text, which was not read.
- related: oais-reference-model_ccsds_2024; premis-data-dictionary-v3_premis_2015; kriterienkatalog-vertrauenswuerdige-langzeitarchive_nestor_2008 (package structure criteria).

### preservation-formats-open-formats_oh_2016
- cite: Oh, S. (오세라); Jeong, M. (정미리); Yim, J. (임진희) (2016). 공개포맷에 기반한 전자기록 보존 포맷 재설계 방향 연구. 한국기록관리학회지 (Journal of Korean Society of Archives and Records Management) 16(4):79–120. doi:10.14404/JKSARM.2016.16.4.079
- title-orig: 공개포맷에 기반한 전자기록 보존 포맷 재설계 방향 연구
- title-en: Redesigning electronic records preservation formats based on open formats (journal's English title)
- lang: ko
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://www.accesson.kr/jksarm/assets/pdf/1351/journal-16-4-79.pdf (publisher; library/preservation-formats-open-formats_oh_2016.pdf, .txt); landing page https://www.accesson.kr/jksarm/v.16/4/79/1351
- found: 2026-11-11 WebSearch "국가기록원 표준 NAK/S 전자기록물 장기보존 포맷 기술 규격 …"
- areas: P0-11
- summary: Reviews the Korean public-records long-term preservation scheme in which documents were converted to a PDF/A-1-based document preservation format and records older than 30 years were wrapped into NEO
  (the National Archives of Korea long-term preservation format: an XML encapsulation of the records file hierarchy, original and converted files encoded inside XML, records-management metadata, management history and administrative digital signatures, modelled on the Australian VEO).
  Lists the operational problems reported (conversion errors, re-wrapping after any metadata change or certificate renewal, visual checking requiring decoding through a dedicated viewer) and the expected move from a proprietary word-processor format to ODF in cloud-based government document production.
  Proposes: keep ODF source documents in ODF extended with records-management metadata instead of converting to PDF/A-1; use ODF as a target for migrating proprietary formats; replace the XML-encapsulated package by a BagIt package zipped per ISO/IEC 21320-1 (ZIP profile) with signatures and metadata as separate files.
  Background chapter compares migration, emulation and encapsulation as preservation strategies and Korean literature calling for a national emulation strategy.
- concepts: 문서보존포맷 (document preservation format); 장기보존포맷 (long-term preservation format) NEO; 인캡슐레이션 (encapsulation); 마이그레이션 (migration); 에뮬레이션 (emulation); 진본성 (authenticity); 무결성 (integrity);
  행정전자서명 (administrative digital signature) and 시점확인 (time-stamping) inside the package; 공개포맷 / 오픈포맷 (open format); BagIt + ISO/IEC 21320 ZIP package; VEO (Victorian Electronic Records Strategy encapsulated object).
- inputs/outputs: records in proprietary or open office formats plus metadata and signatures in; a proposed package and format policy out.
- stated-limitations: proposal stage; national standards then in force (NAK/TS 2, NAK/TS 3) were later revised (NAK 30:2022, NAK 37:2022 per secondary sources; not read).
- related: bagit-packaging-format_kunze_2018; ocfl-specification-v11_ocfl_2024; tr-esor-preservation-evidence_bsi_2024 (signatures and re-time-stamping in AIPs); iso-19005-pdfa_iso_2020; emulation-virtualization-preservation_rosenthal_2015.

### preservation-format-selection-criteria_nak_2025
- cite: 국가기록원 (National Archives of Korea) (2025). NAK 37:2025(v2.0) 전자기록물 보존포맷 선정기준 / Selection criteria for preservation format of digital records, version 2.0 (first issued 2022-10-17 as v1.0, NAK notice 2022-5; revised 2025-12-26, notice 2025-10). Daejeon: National Archives of Korea.
- title-orig: 전자기록물 보존포맷 선정기준
- lang: ko
- type: standard (national records-management public standard; free)
- tier: T1
- copyright: FR (public work freely usable under Korean Copyright Act art. 24-2 with attribution; for-profit unauthorised reproduction and distribution of the text prohibited — a restriction on copying the text, treated like an NC term under § 4.4; ideas usable)
- read-copy: https://www.archives.go.kr/next/newdata/standardCondition.do → downloadFile.do (NAK 37 2025(v2.0) PDF; library/preservation-format-selection-criteria_nak_2025.pdf, .txt)
- found: 2026-11-11 WebSearch "NAK 37:2022 보존포맷 선정기준 …" + NAK standards list page
- areas: P0-11, P0-04
- summary: Korean national standard that lets each public body choose preservation formats that keep digital records authentic and renderable over time, replacing the earlier single PDF/A-1b document preservation format rule.
  Common criteria for all record types: 4 top criteria with 11 sub-criteria — openness (public availability: not locked to one vendor, other software exists, free read and free write, analysable with basic tools; disclosure: a standard and/or open-source code exists),
  interoperability (independence from OS, hardware and specific software; compatibility across versions and release cycles, roadmap; convertibility without information loss), adoption (ubiquity vs concentration in a specific community, scored separately with concentration as an exception),
  functionality (self-documentation, machine readability, protection mechanisms such as error detection, searchability); each item is a scored yes/no question.
  Type-specific criteria with significant properties (필수보존속성) for documents, audiovisual records and datasets (database type: character encoding, query strings and displayed queries, descriptive/technical/administrative metadata, schema, routines, linkage; further dataset subtypes in the full text).
  Method: formats scoring above a threshold on common criteria become candidates; candidates above a threshold on type criteria become recommended formats, split into preservation formats (internationally standardised, e.g. ISO, Ecma) and acceptable formats (not standardised);
  thresholds are left to each body's policy (higher: few stable formats; lower: broader choice); annexes list evaluated formats; NARA transfer-format tables cited as a model.
- concepts: 보존포맷 (preservation format); 권고포맷 (recommended format); 수용가능포맷 (acceptable format); 공통기준 / 고유기준 (common / type-specific criteria); 개방성, 상호운용성, 채택, 기능성; 공개가용성; 공표; 독립성; 호환성; 변환가능성; 편재성 / 편중성 (ubiquity / concentration);
  자체문서화; 기계가독성; 보호메커니즘; 필수보존속성 (significant properties); 진본성; 재현 (rendering/reproduction); 데이터세트 유형 (dataset type); 장기보존패키지 NEO2 (XML, NAK 31-1) / NEO3 (directory-structured, NAK 31-2).
- inputs/outputs: candidate file formats in; scores, recommended / preservation / acceptable format lists out.
- stated-limitations: type-specific criteria exist only for documents, audiovisual and dataset records; others to be added; threshold scores not fixed.
- related: format-sustainability-factors_loc_2026; cines-format-selection_cines; preservation-formats-open-formats_oh_2016; NAK 30:2022 (PDF/A-1b document preservation format), NAK 31-1:2022 (NEO2) and NAK 31-2:2022 (NEO3) long-term preservation package specifications (listed on the same NAK page; not read).

### interoperabilita-aip-sincro_agid_2022
- cite: Agenzia per l'Italia Digitale (AgID), working group on preservation systems, sub-group 3 (2022). Modelli di interoperabilità tra sistemi di conservazione (Interoperabilità AIP). Rome: AgID, December 2022. https://www.agid.gov.it/sites/default/files/repository_files/interoperabilita_aip.pdf
- title-orig: Modelli di interoperabilità tra sistemi di conservazione
- title-en: Interoperability models between preservation systems (AIP interoperability)
- lang: it
- type: report (government working-group report)
- tier: T2
- copyright: FR (no licence statement in the document)
- read-copy: publisher PDF (library/interoperabilita-aip-sincro_agid_2022.pdf, .txt)
- found: 2026-11-11 WebSearch "agid.gov.it Linee guida … sistema di conservazione pacchetto di archiviazione UNI 11386"
- areas: P0-11
- summary: Italian guidelines on electronic documents (in force 1 January 2022) make the UNI 11386 SInCRO XML index mandatory for the archival information package (pacchetto di archiviazione, PdA = AIP) and ask that dissemination packages for exchange between preservation systems coincide with or contain AIPs; the guideline states the goal but not how.
  This report combines SInCRO (common syntax: PIndex with SelfDescription, PVolume, FileGroup, File, Process; the 2020 revision adds ID/Label/Description, a Relation element and the process roles Submitter, Holder, AuthorizedSigner) with the semantic metadata sets of the guidelines' annex 5,
  using the documentary unit (unità documentaria, UD) as the smallest content element, and defines seven AIP models (one or several UDs per AIP; metadata attached at volume, file-group or file level), tested against use cases.
  It also proposes how to carry preservation evidence inside the AIP — submission-package index, ingest report (rapporto di versamento, required by regulation, signed or not) and other evidence — as one file group per submission, one for all evidence, or one per evidence item, linked by Relation; and sketches an interoperable AIP index (declaration, controlled vocabularies, namespaces, MoreInfo structuring).
- concepts: conservazione digitale; sistema di conservazione; pacchetto di versamento / archiviazione / distribuzione (PdV/PdA/PdD = SIP/AIP/DIP); indice del PdA; UNI 11386:2020 SInCRO (PIndex, PVolume, FileGroup, Relation, Process roles); unità documentaria; rapporto di versamento (ingest receipt);
  evidenze di conservazione (preservation evidence); polo di conservazione; interoperabilità tra conservatori (exchange of AIPs between custodians, i.e. exit from a preservation provider).
- inputs/outputs: SInCRO index + annex-5 metadata + content in; AIP structure models and an index proposal out.
- stated-limitations: SInCRO gives syntax, not semantics; evidence handling varies strongly between systems; models are proposals to start further analysis.
- related: UNI 11386:2020 (PW, not read); oais-reference-model_ccsds_2024; bagit-packaging-format_kunze_2018; ocfl-specification-v11_ocfl_2024; preservation-format-selection-criteria_nak_2025 (Korean packages NEO2/NEO3);
  AgID Allegato 2 "Formati di file e riversamento" excluded (see excluded.md).

### diretrizes-rdc-arq-v2_conarq_2023
- cite: Conselho Nacional de Arquivos (CONARQ), Câmara Técnica Consultiva – Certificação de Repositórios Arquivísticos Digitais Confiáveis (2023). Diretrizes para implementação de repositórios arquivísticos digitais confiáveis (RDC-Arq), versão 2. Resolução CONARQ nº 51, de 25 de agosto de 2023. Rio de Janeiro: Arquivo Nacional. ISBN 978-85-7009-024-9
- title-orig: Diretrizes para implementação de repositórios arquivísticos digitais confiáveis – RDC-Arq
- title-en: Guidelines for implementing trustworthy digital archival repositories (RDC-Arq), version 2
- lang: pt (Brazil)
- type: report (national archival council guideline adopted by resolution)
- tier: T2
- copyright: OL:CC-BY-4.0
- read-copy: https://www.gov.br/conarq/pt-br/assuntos/noticias/diretrizes-para-a-implementacao-de-repositorios-arquivisticos-digitais-confiaveis-versao-2/DIRETRIZESRDCArq12DEZ2023.pdf/@@download/file (publisher; library/diretrizes-rdc-arq-v2_conarq_2023.pdf, .txt)
- found: 2026-11-11 WebSearch "Resolução nº 51 2023 CONARQ diretrizes repositórios arquivísticos digitais confiáveis" (gov.br)
- areas: P0-11
- summary: Brazilian guideline (replacing Resolution 43/2015) for repositories that keep archival records authentic — defined as identity plus integrity — confidential, available and accessible over long periods, built on OAIS (Brazilian adoption ABNT NBR 15472:2007, "SAAI"),
  ISO 16363 and ISO 16919 (TRAC lineage). Key position: preservation must be tied to a trustworthy repository across the whole record life cycle (current, intermediate and permanent phases), not only after transfer to a public archive;
  records in current and intermediate phases are to be managed in a records-management system (Sigad, per e-ARQ Brasil) that preserves the archival bond (relação orgânica) and controls the life cycle, and any business system that creates records must include the basic Sigad functions;
  the change of custody at transfer to permanent keeping is treated as a break in the chain of custody (cadeia de custódia) that the repository must bridge. Covers organisational infrastructure (including contracts, licences and liabilities), digital-object management and technology/security requirements,
  and how the repository's processes and per-document metadata support the presumption of authenticity (presunção de autenticidade).
- concepts: repositório arquivístico digital confiável (RDC-Arq); autenticidade = identidade + integridade; presunção de autenticidade; cadeia de custódia (chain of custody); relação orgânica (archival bond); Sigad / e-ARQ Brasil; ciclo vital (current / intermediate / permanent phases); SAAI (ABNT NBR 15472 = OAIS); consórcio de preservação.
- inputs/outputs: records from a Sigad or business system in; trustworthy preservation and access, with documented custody and authenticity evidence, out.
- stated-limitations: guideline level; certification requirements and audit rules were assigned to a separate technical chamber.
- related: oais-reference-model_ccsds_2024; trustworthy-digital-repositories-audit_ccsds_2024; audit-bodies-trustworthy-repositories_ccsds_2024; kriterienkatalog-vertrauenswuerdige-langzeitarchive_nestor_2008; e-ARQ Brasil (requirements for Sigad; lead, not read); ABNT NBR 15472:2007 (PW, not read).

### nti-politica-gestion-documentos_boe_2012
- cite: Secretaría de Estado de Administraciones Públicas (2012). Resolución de 28 de junio de 2012, por la que se aprueba la Norma Técnica de Interoperabilidad de Política de gestión de documentos electrónicos. Boletín Oficial del Estado núm. 178, 26 de julio de 2012, BOE-A-2012-10048.
- title-orig: Norma Técnica de Interoperabilidad de Política de gestión de documentos electrónicos
- title-en: Technical interoperability standard on electronic records management policy (Spain)
- lang: es
- type: standard (government technical norm published as a legal resolution)
- tier: T2
- copyright: PD (Spanish official legal texts are excluded from copyright, LPI art. 13)
- read-copy: https://www.boe.es/diario_boe/txt.php?id=BOE-A-2012-10048 (library/nti-politica-gestion-documentos_boe_2012.html, .txt)
- found: 2026-11-11 WebSearch "Norma Técnica de Interoperabilidad Política de gestión de documentos electrónicos …"
- areas: P0-11
- summary: One of the Spanish National Interoperability Framework (ENI) technical norms; sets the minimum content of an organisation's electronic-records policy. Actors: top management, process owners, qualified records staff, all staff.
  A records-handling programme applies continuously over the whole life cycle and must guarantee authenticity, integrity, confidentiality, availability and traceability, protecting physical and logical preservation of documents and their context.
  Minimum processes: capture (with mandatory minimum metadata per the electronic-document norm), legal registration, classification (file formation per the electronic-file norm), description, access with traceability of actions, appraisal (essential documents, retention periods, decision of the appraisal authority),
  preservation according to retention calendars, transfer between repositories with custody responsibilities, and destruction under the national security framework. Metadata must stay permanently linked to each document; institutional metadata schemes build on the national e-EMGDE scheme.
  Staff training and maturity requirements for external preservation service providers.
- concepts: política de gestión de documentos electrónicos; programa de tratamiento; ciclo de vida; autenticidad, integridad, confidencialidad, disponibilidad, trazabilidad; captura; calificación; plazos / calendarios de conservación; documentos esenciales; transferencia entre repositorios; custodia; e-EMGDE (metadata scheme); copia auténtica y conversión (sister NTI).
- inputs/outputs: organisational context in; a records policy and programme out.
- stated-limitations: policy level; technical detail delegated to sister NTIs (electronic document, electronic file, digitisation, authentic copy and conversion) and to the metadata scheme.
- related: iso-15489-1-records-management_iso_2016; diretrizes-rdc-arq-v2_conarq_2023; gb-t-18894-electronic-records-archiving_sac_2016; NTI de Procedimientos de copiado auténtico y conversión (lead, not read).

### jis-z-6017-long-term-preservation_jsa_2013
- cite: JIS Z 6017:2013 電子化文書の長期保存方法 / Document management – Long-term preservation for electronic imaging documents (revised 2013-09-20, replaces JIS Z 6017:2006; draft by JIIMA and JSA; status: current per JSA, no later revision found)
- title-orig: 電子化文書の長期保存方法
- lang: ja
- copyright: PW (free preview of front matter, contents and clauses 1–2 only)
- scope: Specifies, for paper or microfilm documents digitised per JIS Z 6016, the recording media hardware and its use system, maintenance of legibility (見読性の維持), media-migration procedure and disposal for long-term retention; the recording media covered are optical discs (compatibility and long retention given as the reason).
  Contents list: documented retention rules and procedures (company rules, duties of the business and of the records department, management ledger); types of preserved files (incl. electronic signature and time-stamp); legibility maintenance (media and drives for long-term use, initial quality inspection, periodic post-recording inspection, optical-disc inspection flow, handling and storage);
  disposal; audit and retention of audit records; normative annex A on preserved-file types and long-term operation models; informative annexes on an optical-disc operation model and a Dublin-Core-based ledger.
  Per a national-library news item (not a primary source): the 2013 revision moved periodic optical-disc inspection from 3 to about 5 years and added Blu-ray media.
- governs: media-based long-term retention with periodic inspection and migration (bit-level preservation practice for scanned records).
- related: JIS Z 6016 (digitisation process for paper and microfilm documents); JIS Z 6018:2021 (COM/COLD long-term preservation, corresponds to ISO 11506:2017); JIS X 0836 (Dublin Core); bit-preservation-solved-problem_rosenthal_2010; levels-digital-preservation-matrix_ndsa_2019.
- source-of-info: https://webdesk.jsa.or.jp/preview/pre_jis_z_06017_000_000_2013_j_ed10_ch.pdf (library/jis-z-6017-long-term-preservation_jsa_2013.pdf, .txt)
- purchase: JSA webdesk (price not checked)
- areas: P0-11
- found: 2026-11-11 WebSearch "JIS Z 6017 電子化文書の長期保存方法 規格 適用範囲 改正"
