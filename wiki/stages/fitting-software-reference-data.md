[Home](../README.md) › [Stages](README.md) › [N — Dimensional evaluation](N-dimensional-evaluation.md) › Reference data and testing of fitting software

# Reference data and testing of fitting software

Fitting software can return a wrong diameter or [form error](../glossary/f.md#form-error) without any warning, and the error passes straight into the reported result.
[National metrology institutes](../glossary/n.md#national-metrology-institute) therefore built [reference software](../glossary/r.md#reference-software) and test data with known answers, and an ISO standard tests [least-squares fits](../glossary/l.md#least-squares-fit).

## In brief

- An alert about fitting software in 1988 led to reference-algorithm programmes at NIST and test-data work at NPL.
- The NIST [Algorithm Testing System](../glossary/a.md#algorithm-testing-system) has a data generator, reference algorithms and a comparator; a NIST service used it to test users' software.
- [Null-space data generation](../glossary/n.md#null-space-data-generation) builds test data with a known best fit without any reference software.
- ISO 10360-6 tests least-squares (Gaussian) features only; the sources state that no standard test covers [minimum zone](../glossary/m.md#minimum-zone), inscribed or circumscribed fits.
- In a NIST comparison, two industrial packages failed on some inscribed and circumscribed fits.
- Software is a recognised source of [measurement uncertainty](../glossary/m.md#measurement-uncertainty) that budgets usually leave out.
- All sources test software on generic coordinate data; none uses CT data.

## Reference algorithms and test services

- The NIST reference algorithms for least-squares fitting were written as part of the Algorithm Testing System [Shakarji 1998](../sources/l/ls-fitting-nist-ats_shakarji_1998.md).
  - The system has a data generator, the reference algorithms and a comparator; the ASME B89.4.10 committee used it.
  - The paper does not give the code.
- Under the NIST test service ATEP-CMS, users received generated data sets and returned their fit results for comparison [Diaz 1995](../sources/a/atep-cms-algorithm-testing-program_diaz_1995.md).
  - It was based on the ASME B89.4.10 draft standard; in 1995 it covered least squares only.
  - The long-range plan names other fit objectives, such as minimum zone and datum fits, and further features.
- A European project of NPL, PTB and CWI built reference software for [Chebyshev fits](../glossary/c.md#chebyshev-fit) and tested it independently [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md).
  - Test data were designed per element; the software was improved after feedback from PTB's tests.

## Test data with known answers

- Test data can be built from a chosen element by moving points along its normals so that the optimality conditions still hold [Cox & Forbes 1999](../sources/s/strategies-testing-form-assessment-software_cox_1999.md).
  - The best-fit parameters are then known by construction, so no reference software is needed.
  - The report also covers invariance tests under translation and rotation, comparison by parameters or by residuals, and a conformance-test procedure.
  - A case study tests circle-fitting algorithms on four data sets.
- A later paper extends the approach from least squares to Chebyshev fits [Cox et al. 2001](../sources/v/validation-cmm-form-assessment-software_cox_2001.md).
  - For least squares the residuals must lie in the null space of the transposed Jacobian, so many data sets share one known solution.
  - For Chebyshev fits it uses feasibility and the Kuhn-Tucker conditions on the active constraints.
  - It notes that many minimum-zone algorithms fail on simple data sets, and describes circle and cylinder sets built to expose weak software.
  - Minimum-circumscribed and maximum-inscribed problems are stated but not treated; probe-radius compensation is not considered.

## The ISO 10360-6 test

- ISO 10360-6:2001 tests software that computes least-squares features: line, plane, circle, sphere, cylinder, cone and torus [ISO 10360-6:2001](../sources/i/iso-10360-6-gaussian-associated-features-software-test_iso_2001.md).
  - The software is tested alone, independent of the [coordinate measuring machine](../glossary/c.md#coordinate-measuring-machine); each claimed feature needs its own test.
  - Reference data come from a normative procedure covering sizes, shapes, positions, sampling, [probing errors](../glossary/p.md#probing-error) and form deviations; each set is used once.
  - Results are compared per parameter class (location, orientation, size, angle) against a [maximum permissible error](../glossary/m.md#maximum-permissible-error).
  - Only the preview was read; a later edition was not checked.
- The sources state that ISO 10360-6 has no counterpart for Chebyshev, minimum-zone, inscribed or circumscribed software [Cox et al. 2001](../sources/v/validation-cmm-form-assessment-software_cox_2001.md) [Shakarji c. 2000](../sources/o/one-two-sided-fitting-algorithms-industrial-software_shakarji_2000.md).

## A comparison of industrial software

- NIST extended its reference algorithms to minimum-zone, [maximum-inscribed](../glossary/m.md#maximum-inscribed-fit) and [minimum-circumscribed](../glossary/m.md#minimum-circumscribed-fit) fits [Shakarji c. 2000](../sources/o/one-two-sided-fitting-algorithms-industrial-software_shakarji_2000.md).
  - Minimum zone covers lines, planes, circles, spheres, cylinders and cones; inscribed and circumscribed cover circles, spheres and cylinders.
- Two anonymous industrial packages were compared with them.
  - Data sets had fewer than 200 points, with simulated errors of 0.1–1.0 % of the feature size; ten data sets per geometry.
  - Classes: acceptable (below 10 % of the introduced error), bad (10–50 %), failure (above 50 % or no result).
- Both packages failed in some cases, for example on maximum-inscribed spheres and cylinders and on minimum-circumscribed spheres.
  - Circles were handled well; the author calls the results alarming.
  - Only two packages were compared; the author would have preferred five.

## Software as a source of uncertainty

- Software and calculations are on the ISO/TS 14253-2 list of [uncertainty](../glossary/u.md#uncertainty) contributors but are usually ignored in budgets [Shakarji & Raffaldi 2004](../sources/c/cmm-software-geometry-uncertainties_shakarji_2004.md).
  - The paper recounts the 1988 alert and [methods divergence](../glossary/m.md#methods-divergence), with relative errors up to 50 % attributed to differences in least-squares fitting (citing earlier work).
  - It classifies error types and their causes.
- Steps it lists for users:
  - Use testing by national laboratories, such as NIST's test service or PTB.
  - Measure calibrated artefacts and cross-check with other software.
  - Run simple cases with known answers, and look at pictures of the result.
- It also points to the software-validation clause of ISO/IEC 17025.
- How this enters the uncertainty of CT results is described on [Uncertainty (stage Q)](Q-uncertainty.md).

## Open-source tools

- None of the reference algorithms, data generators or comparators was found as open code.
- No open minimum-zone, Chebyshev or one-sided fitting library was found against which to test.

## Gaps and open questions

- Reference data sets with numerical sensitivity and uncertainty (Forbes et al. 2016): walled, not read.
- The status of later reference-data work for minimum-zone, inscribed and circumscribed fits: unknown.
- The research found no source that tests fitting software inside a CT evaluation chain.

## See also

- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md) — the parent stage page.
- [Fitting geometric elements](fitting-geometric-elements.md) — the fitting algorithms being tested.
- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md) — verification of the whole CT measurement chain.
- [Acceptance and reverification test documents for CT](../topics/ct-standards-and-verification/ct-acceptance-test-documents.md) — the CT acceptance tests of the ISO 10360 family and their counterparts.
- [Simulation, virtual instruments and software validation](../topics/uncertainty-and-conformity/simulation-and-virtual-experiments.md) — requirements for simulation software, and validating measurement software.

## Sources

- [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md) — Chebyshev best-fit geometric elements
- [Cox & Forbes 1999](../sources/s/strategies-testing-form-assessment-software_cox_1999.md) — Strategies for testing form assessment software
- [Cox et al. 2001](../sources/v/validation-cmm-form-assessment-software_cox_2001.md) — Validation of CMM form and tolerance assessment software
- [Diaz 1995](../sources/a/atep-cms-algorithm-testing-program_diaz_1995.md) — Algorithm Testing and Evaluation Program for Coordinate Measuring Systems: Long Range Plan
- [ISO 10360-6:2001](../sources/i/iso-10360-6-gaussian-associated-features-software-test_iso_2001.md) — ISO 10360-6:2001 — Geometrical product specifications (GPS) - Acceptance and reverification tests for coordinate measuring machines (CMM) - Part 6: Estimation of errors …
- [Shakarji & Raffaldi 2004](../sources/c/cmm-software-geometry-uncertainties_shakarji_2004.md) — Evaluating Coordinate Measuring Machine Software Geometry Uncertainties Using National and International Standards
- [Shakarji 1998](../sources/l/ls-fitting-nist-ats_shakarji_1998.md) — Least-Squares Fitting Algorithms of the NIST Algorithm Testing System
- [Shakarji c. 2000](../sources/o/one-two-sided-fitting-algorithms-industrial-software_shakarji_2000.md) — Shakarji, C.M. (c. 2000; year not printed, latest reference 1998). Evaluation of one- and two-sided geometric fitting algorithms in industrial software. NIST sh

## Built from

- [areas/T05/digest.md](../../areas/T05/digest.md) — overview; topic 5; topic 4 (software as a contributor); gaps
- [overviews/T12.md](../../overviews/T12.md) — § 4.4 row on software verification; § 5.3 row on reference data
- [areas/T11/digest.md](../../areas/T11/digest.md) — not found as open code

<!-- referenced-by:start -->
## Referenced by

- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Fitting geometric elements](fitting-geometric-elements.md)
- [Glossary: A](../glossary/a.md)
- [Glossary: M](../glossary/m.md)
- [Glossary: N](../glossary/n.md)
- [Glossary: R](../glossary/r.md)
- [Processing stages](README.md)
- [Simulation, virtual instruments and software validation](../topics/uncertainty-and-conformity/simulation-and-virtual-experiments.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->
