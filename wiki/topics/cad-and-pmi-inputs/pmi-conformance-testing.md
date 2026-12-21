[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Testing PMI in CAD software and exchange files

# Testing PMI in CAD software and exchange files

Before an inspection can trust the tolerances in a supplied model, the CAD system that wrote them and the translator that exported them must carry them correctly.
NIST built a public test system for this, and its results, together with smaller studies, show how much PMI is lost between systems.

## In brief

- A NIST project built test cases, test [CAD models](../../glossary/c.md#cad-model) and verification and [validation](../../glossary/v.md#validation) results for PMI under ASME Y14.5 and Y14.41.
- Verification compares a CAD model with the test-case drawing; validation compares a derivative file (STEP, JT, [3D PDF](../../glossary/0-9.md#3d-pdf)) with the native model.
- In 2014 releases, two CAD systems represented more than 90 % of PMI elements and two about 80 %.
- Hole dimensions and datum targets were frequent error sources.
- In a 2013 translation test, no derivative file was free of significant differences; STEP kept 76 % of annotations semantically unchanged.
- A Czech test found 47 % of PMI transferred and evaluable after STEP AP242 import into one inspection program.
- NIST tools check STEP and QIF files against the implementer practices; the results are snapshots of their time.

## The NIST test system

- The NIST project defines five combined test cases (CTC) and six fully-toleranced test cases (FTC) on discrete-part geometry [Lipman & Filliben 2017](../../sources/p/pmi-cad-models-verification-guide_lipman_2017.md).
  - A CTC is a collection of PMI constructs, not a complete specification; in an FTC every feature is controlled.
  - Per test case, the guide tabulates the counts of each tolerance type, dimension type, datum, datum target, zone characteristic and [modifier](../../glossary/m.md#modifier).
  - The [test models](../../glossary/p.md#pmi-test-case) are public, and the AP242 practice also lists simplified test cases (STC) [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md).
- The 11 test cases hold 421 GD&T characteristics in all [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md).
- The guide separates verification (CAD model against the test-case drawing) from validation (derivative STEP, JT or 3D PDF file against the native model).
- The QIF community repository holds the NIST test models converted to QIF [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md).
- The strategy behind the system [Frechette et al. 2013](../../sources/g/gdt-conformance-testing-strategy_frechette_2013.md):
  - atomic test cases derived from formalised requirements of ASME Y14.41-2003, with Y14.5-2009 and Y14.6-2001;
  - five concept categories: directly toleranced dimensions and symbols, basic and reference dimensions, geometric tolerances, datum features and targets, and dimensioning constructs;
  - three steps: build the construct in the system under test, check a native round trip for presentation, and export to a [neutral format](../../glossary/n.md#neutral-format) and compare its representation with a validated reference, or query it through an API.
- The same paper states limits of [conformance testing](../../glossary/c.md#conformance-testing):
  - testing can only show non-conformance, not prove conformance;
  - no uniform set of requirements existed to test software against ISO 1101 and ISO TC 213, or against ASME Y14.5;
  - engineering software is a recognised contributor to the [uncertainty](../../glossary/u.md#uncertainty) of measured characteristics.
- A later paper lists four test scenarios: model capability, round trip, a derivative neutral file against a reference STEP file, and automation [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md).
  - For STEP it describes coverage analysis, syntax and structure conformance checking, and semantic analysis after import.

## What the CAD tests found

- In 2012 CAD versions, the first report found PMI constructs modelled differently by different systems while each was valid under ASME [Cheney & Fischer 2015c](../../sources/p/pmi-modeling-capability-ctc-verification_cheney_2015.md).
- In 2014 releases, on three fully-toleranced cases (FTC 6, 8 and 9) [Cheney & Fischer 2015b](../../sources/p/pmi-ftc-verification-report3_cheney_2015.md):
  - two systems represented more than 90 % of PMI elements, the other two about 80 %;
  - presentation-only limitations ranged from 3 % to 30 % of elements across systems;
  - findings are classed as representation limitations, presentation-only limitations and style differences.
- A re-analysis of the combined cases found significantly more errors on hole dimensions (depth, counterbore, countersink, thread) than on other annotation types [Lipman & Filliben 2017](../../sources/p/pmi-cad-models-verification-guide_lipman_2017.md).
  - It separates semantic PMI errors from graphic PMI errors; the results reflect 2012 and 2015 CAD versions and may no longer hold.
- The peer-reviewed account found no general improvement from the 2012 versions (CTC) to the 2015 versions (FTC), with the caveat that the test sets differ [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md):
  - datum targets and hole dimensions were frequent error sources for some systems;
  - semantic errors were typed as geometry, parameters or structure, graphic errors as visibility, layout, location, orientation, lines or text;
  - one example is a size tolerance associated with a cylinder's edges instead of its face;
  - all errors were weighted equally, and the tolerance types were unevenly spread.

## What survives translation

- The combined test models, built in four CAD systems, were translated into STEP AP242, JT and 3D PDF by members of the three implementor forums [Cheney & Fischer 2015a](../../sources/p/pmi-ctc-validation-report2_cheney_2015.md).
  - Each PMI element was classed as removed, added or changed, separately for representation and presentation.
  - Share of annotations unchanged, representation / presentation: STEP 76 % / 39 %, PDF 48 % / 66 %, JT 52 % / 57 % (JT with about 50 % extraneous data).
  - Coordinate systems: JT 83 % / 33 %, STEP 45 % / 45 %, PDF 25 % / 25 %.
  - Product geometry was near 100 % in representation in all formats; [saved views](../../glossary/s.md#saved-view) in presentation: PDF 92 %, JT 58 %, STEP 18 %.
  - Every translated model had both representation and presentation issues; the authors attribute the differences to translator maturity rather than format capability.
  - Conditions: CAD versions of early 2013, partly pre-release translators, one test case to ASME Y14.5-1994 and Y14.41-2003.
- A Czech bachelor's thesis exported a bracket with ISO GPS annotations to STEP AP242 and imported it into one optical-inspection program [Ronďoš 2023](../../sources/d/drawingless-documentation-engineering_rondos_2023.md):
  - of the PMI created (notes and [roughness](../../glossary/r.md#roughness) excluded), 47 % transferred and was evaluated, 13 % transferred but could not be evaluated, 40 % transferred only partly;
  - [flatness](../../glossary/f.md#flatness), parallelism, perpendicularity and [cylindricity](../../glossary/c.md#cylindricity) tolerances arrived with their values;
  - symmetry tolerances arrived but could not be evaluated, because the program did not build the median planes;
  - sizes toleranced by ISO tolerance classes (H16, JS13, H12) arrived as nominal values only;
  - two of four sizes with limit deviations arrived as two-point distances instead of face-to-face sizes;
  - the offset of a [position tolerance](../../glossary/p.md#position-tolerance) zone ([UZ](../../glossary/u.md#unequally-disposed-zone)) was lost; notes and roughness arrived as untyped placeholders;
  - limits: one part, one CAD system, one receiving program.
- A robotics paper states that most CAD systems tested by NIST lost semantics on AP242 export and needed third-party converters [Mohammed et al. 2024](../../sources/s/semantic-gdt-step-ap242-robotic_mohammed_2023.md).
- A Chinese group parses STEP files to unify PMI structures and rebuild PMI in a receiving system, and reports high accuracy among three CAD systems [Qiao et al. 2023](../../sources/p/pmi-analysis-step-information-flow_qiao_2023.md).
  - Only the abstract was read; no figures are given there.

## Checking tools

- A NIST tool turns a Part 21 STEP file into a spreadsheet at the entity level and reports PMI representation, presentation and [validation properties](../../glossary/v.md#validation-property) against the implementer practices [Lipman 2017](../../sources/s/step-file-analyzer_lipman_2017.md).
  - The implementer forum uses it for semantic analysis of AP242 files and for feedback to CAD vendors; see [NIST STEP File Analyzer and Viewer](../../software/nist-step-file-analyzer-and-viewer.md).
- A paper describes the approach behind its conformance check of PMI representation; only its abstract was read (paywalled) [Lipman & Lubell 2015](../../sources/p/pmi-step-conformance-checking_lipman_2015.md).
- A second NIST tool renders the semantic PMI in a QIF file as a spreadsheet of readable annotations and reports QIF identifiers [Lipman 2019](../../sources/q/qif-pmi-report-software_lipman_2019.md).
- Checks of a received model for data quality and semantic errors are on [Checking the quality of a supplied definition](definition-quality-checking.md).

## Gaps and open questions

- The public results date from 2012 to 2015; the research found no later public round of the same tests.
- No uniform requirement set exists for testing software against ISO GPS [Frechette et al. 2013](../../sources/g/gdt-conformance-testing-strategy_frechette_2013.md).
- Whether the Czech result for one inspection program holds for others.

## See also

- [Semantic and presentation PMI](semantic-and-presentation-pmi.md) — the two forms of PMI.
- [Validating translations and archiving CAD](cad-translation-validation-and-archiving.md) — validation properties and long-term archiving.
- [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md) — JT and 3D PDF as derivative formats.
- [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md) — how the received tolerances are evaluated.

## Sources

- [CAx Implementor Forum 2024](../../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md) — Recommended Practices for the Representation and Presentation of Product Manufacturing Information (PMI) (AP242)
- [Cheney & Fischer 2015a](../../sources/p/pmi-ctc-validation-report2_cheney_2015.md) — Measuring the PMI Modeling Capability in CAD Systems: Report 2 - Combined Test Case Validation
- [Cheney & Fischer 2015b](../../sources/p/pmi-ftc-verification-report3_cheney_2015.md) — Measuring the PMI Modeling Capability in CAD Systems: Report 3 - Fully-Toleranced Test Case Verification
- [Cheney & Fischer 2015c](../../sources/p/pmi-modeling-capability-ctc-verification_cheney_2015.md) — Measuring the PMI Modeling Capability in CAD Systems: Report 1 - Combined Test Case Verification
- [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas for the input side: QIFDocument.xsd, QIFProduct.xsd (MBD), Features.xsd, Characteristics.xsd, IntermediatesPMI.xsd, …
- [Frechette et al. 2013](../../sources/g/gdt-conformance-testing-strategy_frechette_2013.md) — Strategy for Testing Conformance to Geometric Dimensioning & Tolerancing Standards
- [Lipman & Filliben 2017](../../sources/p/pmi-cad-models-verification-guide_lipman_2017.md) — Guide to the NIST PMI CAD Models and CAD System PMI Modeling Capability Verification Testing Results
- [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md) — Testing Implementations of Geometric Dimensioning and Tolerancing in CAD Software
- [Lipman & Lubell 2015](../../sources/p/pmi-step-conformance-checking_lipman_2015.md) — Conformance checking of PMI representation in CAD model STEP data exchange files
- [Lipman 2017](../../sources/s/step-file-analyzer_lipman_2017.md) — STEP File Analyzer Software
- [Lipman 2019](../../sources/q/qif-pmi-report-software_lipman_2019.md) — Software to Report Product and Manufacturing Information in QIF Files
- [Mohammed et al. 2024](../../sources/s/semantic-gdt-step-ap242-robotic_mohammed_2023.md) — Using semantic Geometric Dimensioning and Tolerancing (GD&T) information from STEP AP242 neutral exchange files for robotic applications
- [NIST STEP File Analyzer and Viewer](../../software/nist-step-file-analyzer-and-viewer.md)
- [Qiao et al. 2023](../../sources/p/pmi-analysis-step-information-flow_qiao_2023.md) — An Innovative Approach to PMI Analysis and Enhancing Information Flow Efficiency
- [Ronďoš 2023](../../sources/d/drawingless-documentation-engineering_rondos_2023.md) — Bezvýkresová dokumentace ve strojírenství

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L2 "Semantic vs presentation PMI; conformance and validation testing"; "Translation validation and archiving"; language-sweep notes (Czech result, Chinese STEP parsing)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (conformance and translation clusters, stated numbers); § 4 block T11; § 6.2 ("Conformity", "Validation")

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Checking the quality of a supplied definition](definition-quality-checking.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: P](../../glossary/p.md)
- [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md)
- [National practice for model-based definition](national-mbd-practice.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
- [Semantic and presentation PMI](semantic-and-presentation-pmi.md)
- [STEP application protocols](step-application-protocols.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
- [Validating translations and archiving CAD](cad-translation-validation-and-archiving.md)
<!-- referenced-by:end -->
