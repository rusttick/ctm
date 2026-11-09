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
