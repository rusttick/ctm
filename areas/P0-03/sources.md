# P0-03 sources — Input representations: CAD, PMI, characteristic definition

### testing-digital-thread_hedberg_2016
- cite: Hedberg, T.; Lubell, J.; Fischer, L.; Maggiano, L.; Barnard Feeney, A. (2016). Testing the Digital Thread in Support of Model-Based Manufacturing and Inspection. J. Comput. Inf. Sci. Eng. 16(2):021001. doi:10.1115/1.4032697
- lang: en
- type: journal
- tier: T1
- copyright: PD (NIST author manuscript; US federal work; PMC notes the file is available for text mining)
- read-copy: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=4904719 (AAM, PMC4904719)
- found: 2026-11-08 OpenAlex title_and_abstract.search "model-based definition"
- areas: P0-03, P0-01, P1-21
- summary: Pilot study comparing drawing-based and model-based definition through design annotation, machining and CMM inspection of three prismatic test parts.
  Distinguishes presentation PMI (human-readable, on drawing or in 3D) from representation (semantic, machine-readable) PMI, and notes that ASME Y14.41-2012 and MIL-STD-31000A Appendix B govern presentation and model organisation but no standard governed how CAD systems structure representation PMI at the time.
  Also covers product data quality (PDQ) checks of the model before downstream use (MIL-STD-31000A Appendix C, SASIG/VDA/JAMA criteria) and validation of translated models against native ones.
- concepts: model-based definition (MBD), model-based enterprise (MBE), digital thread, presentation PMI, representation (semantic) PMI, model organisation schema, PDQ, annotation methods (full-dimension, hybrid, reduced-annotation with default profile tolerance note), computer interpretability, data associativity, cross-highlighting
- inputs/outputs: native CAD, AP203 as backup, AP242 assumed equivalent; outputs CAM programs and CMM inspection plans
- reported-results: authors report a 74.8 % average reduction in total cycle time (60.3 h vs 15.2 h) for model-based vs drawing-based processes in their three test cases; drawing-based supplier raised 12 interpretation questions, model-based none; a depth callout omitted from both definitions caused a nonconforming through-hole only in the drawing-based path, because the model-based path had the modelled geometry plus a default profile tolerance note.
- stated-limitations: AP242 not yet published or supported at study time; three prismatic machined parts only; possible observation bias; drawing-based inspection reused the supplier's rebuilt model.
- follow-up: ASME Y14.41-2012; ASME Y14.41.1; MIL-STD-31000A; ISO 10303-203:2011; refs [12,13] on semantic PMI

### promoting-mbd-complete-definition_ruemler_2016
- cite: Ruemler, S.P.; Zimmerman, K.E.; Hartman, N.W.; Hedberg, T.; Barnard Feeney, A. (2017). Promoting Model-Based Definition to Establish a Complete Product Definition. J. Manuf. Sci. Eng. 139(5):051008. doi:10.1115/1.4034625 (conference version MSEC2016-8702, doi:10.1115/msec2016-8702)
- lang: en
- type: journal
- tier: T1
- copyright: FR (NIST author manuscript, PMC; co-authors partly non-federal, so not tagged PD; PMC notes text mining allowed)
- read-copy: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=5215895 (AAM, PMC5215895)
- found: 2026-11-08 OpenAlex title_and_abstract.search "model-based definition"
- areas: P0-03, P0-01
- summary: Literature review plus industry survey (37 responses, mostly US Midwest) on what information a 3D model must carry to replace a drawing, aiming at a "Common Information Model" shared by design, manufacturing and quality views.
  Notes that ASME Y14.41 and ISO 16792 say how to annotate a model but not what minimum information it must contain.
  Lists content an MBD must carry: geometry, GD&T and functional tolerances and annotations (FT&A), base coordinate systems, flag notes, material, surface finish, weight, general notes, product metadata (part number, BOM, version, change history).
- concepts: MBD, Common Information Model, FT&A, role-based views, NIST Core Product Model (CPM), Open Assembly Model (OAM), information loss in neutral-format translation
- inputs/outputs: survey of received formats: native CAD, STEP, 3D PDF, JT, IGES, 2D PDF, DXF
- reported-results: authors report that 74 % of respondents still receive a drawing in some form; native CAD (14 of 18) and STEP (11 of 18) were the most-received formats; CMM/inspection programs were the most frequent model use; 60 % could make a part from model alone but would need to interrogate the model manually for dimensions.
- stated-limitations: small, regionally concentrated sample; a Common Information Model could not be established from the survey.
- follow-up: Quintana 2010 (doi:10.1016/j.compind.2010.01.005); ISO 16792; Sudarsan et al. NIST information modelling framework

### mbd-design-plm_alemanni_2011
- cite: Alemanni, M.; Destefanis, F.; Vezzetti, E. (2011). Model-based definition design in the product lifecycle management scenario. Int. J. Adv. Manuf. Technol. 52(1-4):1-14. doi:10.1007/s00170-010-2699-y
- lang: en
- type: journal
- tier: T1
- copyright: FR (author accepted manuscript in institutional repository)
- read-copy: https://iris.polito.it/bitstream/11583/2353253/1/MBD.pdf (AAM)
- found: 2026-11-08 OpenAlex title_and_abstract.search "model-based definition"
- areas: P0-03
- summary: Aerospace-industry view of MBD as a data-structuring problem inside native CAD and PLM.
  Describes three MBD scenarios: (I) 3D model master for geometry with drawings generated from it; (II) drawing suppression with 3D functional tolerancing and annotation (FT&A) and shop-floor viewers; (III) enterprise MBD where material, process and lifecycle data are also embedded in the model.
  Uses Quality Function Deployment with an industry group to derive key requirements for an MBD data structure (accessibility, centralisation, consistency, standardisation and others).
  Notes that at the time the only standards for MBD content were those for FT&A (ASME Y14.5-2009, ISO 1101:2004).
- concepts: MBD scenarios (product-, process-, enterprise-oriented), FT&A, associativity, low-end viewers (LEV), QFD for data-structure requirements, paperless engineering
- inputs/outputs: native CAD with annotations and parameters; PLM datasets (item master, material form, revision form) that MBD folds into the model
- stated-limitations: validated only in aerospace and defence with one industry community; heavily tied to native CAD/PLM mechanics.
- follow-up: Quintana 2010

### mbd-replace-drawings_quintana_2010
- cite: Quintana, V.; Rivest, L.; Pellerin, R.; Venne, F.; Kheddouci, F. (2010). Will Model-based Definition replace engineering drawings throughout the product lifecycle? A global perspective from aerospace industry. Computers in Industry 61(5):497-508. doi:10.1016/j.compind.2010.01.005
- lang: en
- type: journal
- tier: T1
- copyright: PW (repository records at espace2.etsmtl.ca/id/eprint/520 and publications.polymtl.ca/17743 hold metadata only)
- found: 2026-11-08 OpenAlex title_and_abstract.search "model-based definition"; cited by ruemler_2016
- areas: P0-03, P0-01
- read-copy: full text reproduced as Annex 1 of elimination-dessins-modification-ingenierie_quintana_2011 (thesis version, CC-BY-NC-ND); publisher version not read
- summary: Per the thesis summary of this article (Article 1): 34 interviews in two aerospace companies (2007–2009) on why drawings are still used, the seven drawing-dependent processes, technological and legal constraints, and requirements for annotated 3D models; see the thesis entry for details. Per ruemler_2016: an aerospace-industry assessment of whether and how MBD can replace drawings across the lifecycle, and the effort needed to assess drawing replacement.

### mbd-enterprise-state-of-art_goher_2021
- cite: Goher, K.; Shehab, E.; Al-Ashaab, A. (2021). Model-Based Definition and Enterprise: State-of-the-art and future trends. Proc. IMechE Part B: J. Eng. Manuf. 235(14):2288-2299. doi:10.1177/0954405420971087
- lang: en
- type: journal
- tier: T1
- copyright: BW (open access CC-BY per OpenAlex, but publisher PDF and Cranfield repository copy both return a Cloudflare challenge to automated clients)
- found: 2026-11-08 OpenAlex title_and_abstract.search "model-based definition"
- areas: P0-03
- summary: not read (bot wall). Per title: a state-of-the-art review of MBD and MBE with future trends; candidate for MANUAL_DOWNLOADS.

### pmi-cad-models-verification-guide_lipman_2017
- cite: Lipman, R.R.; Filliben, J.J. (2017). Guide to the NIST PMI CAD Models and CAD System PMI Modeling Capability Verification Testing Results. NIST Advanced Manufacturing Series 100-10. doi:10.6028/NIST.AMS.100-10
- lang: en
- type: report
- tier: T1
- copyright: PD
- read-copy: https://nvlpubs.nist.gov/nistpubs/ams/NIST.AMS.100-10.pdf (publisher version)
- found: 2026-11-08 WebSearch "NIST MBE PMI validation and conformance testing test cases report"
- areas: P0-03, P0-02, P1-20
- summary: Companion guide to the NIST MBE PMI Validation and Conformance Testing Project, which built a test system (test cases, test CAD models, verification and validation results) for conformance of CAD software PMI to ASME Y14.5/Y14.41.
  Defines 5 combined test cases (CTC, PMI not a complete specification) and 6 fully-toleranced test cases (FTC, every feature controlled) on discrete-part geometry, tabulates per test case the counts of each tolerance type, dimension type, datum and datum target, tolerance-zone characteristic and modifier.
  Re-analyses the verification results (CAD models in four anonymised CAD systems compared to the test-case drawings) by exploratory data analysis, separating semantic (representation) PMI errors from graphic (presentation) PMI errors.
- concepts: CTC, FTC, semantic PMI vs graphic PMI, PMI representation vs presentation, saved views, supplemental geometry, verification (CAD model vs drawing) vs validation (derivative STEP/JT/3D PDF vs native), composite tolerances, all-around, datum targets, main-effects and block plots (EDA)
- inputs/outputs: test-case drawings → native CAD models → derivative STEP, JT and 3D PDF files; error counts per characteristic
- reported-results: authors report that hole dimensions (depth, counterbore, countersink, thread) had significantly more errors than other annotation types in the CTC analysis; results reflect 2012 and 2015 CAD versions and may no longer hold.
- stated-limitations: snapshot in time; test cases exercise valid ASME Y14 presentations and are not meant as best-practice GD&T; FTC 7, 10, 11 not modelled.
- implementations-mentioned: NIST STEP File Analyzer (enumerates annotation characteristics); Keshif visualisation at https://pages.nist.gov/CAD-PMI-Testing/models.html; a commercial CAD validation tool was used for model-vs-drawing comparison (fact only)
- follow-up: NIST GCR 15-997, 15-998, 15-999 (project reports by contractors); project page https://www.nist.gov/el/systems-integration-division-73400/mbe-pmi-validation-and-conformance-testing

### pmi-modeling-capability-ctc-verification_cheney_2015
- cite: Cheney, D.C.; Fischer, B.R. (2015). Measuring the PMI Modeling Capability in CAD Systems: Report 1 - Combined Test Case Verification. NIST GCR 15-997. doi:10.6028/NIST.GCR.15-997
- lang: en
- type: report
- tier: T2
- copyright: FR (contractor report published free of charge by NIST; states the test system can be used without restrictions)
- read-copy: https://nvlpubs.nist.gov/nistpubs/gcr/2015/NIST.GCR.15-997.pdf (publisher version)
- found: 2026-11-08 WebSearch "NIST MBE PMI validation and conformance testing test cases report"
- areas: P0-03, P0-02, P1-20
- summary: First of three contractor reports of the NIST MBE PMI Validation and Conformance Testing Project; describes test-case definition, test-model creation in four CAD systems, and verification of each model's PMI against the test-case drawings.
  Gives a structured account of what an MBD contains and what "good" representation and presentation look like for each MBD component: product geometry (solid/shell, defect-free topology, metadata), annotations (typed, with named parameters, associated to exactly the affected faces), coordinate systems (named association to the datum reference frames they realise), supplemental geometry (e.g. datum-target areas, hole centrelines) and saved views (annotation subsets with view orientation, possibly cross-sections).
  Describes verification (model vs specification) and equivalence validation between dissimilar CAD models, and why annotation matching must go through matched geometry rather than presentation attributes.
- concepts: PMI representation (semantic PMI), PMI presentation (graphical PMI), saved views, cross-highlighting, supplemental geometry, coordinate system to datum reference frame association, representation limitations, presentation limitations, style differences, verification vs validation
- inputs/outputs: test-case drawings and PMI constructs list (Appendix A) → native CAD models with PMI; limitation counts by characteristic
- reported-results: authors report that several PMI constructs are modelled differently by different CAD systems while each is valid under ASME standards, which complicates automated verification and validation; per-system limitation counts are in the report (systems anonymised in the later NIST guide).
- stated-limitations: results apply to the 2012 CAD versions tested.
- follow-up: NIST GCR 15-998 (Report 2, combined test case validation of derivative STEP/JT/3D PDF), NIST GCR 15-999 (Report 3, fully-toleranced test case verification) — same series, not yet read; pmi-cad-models-verification-guide_lipman_2017

### testing-gdt-implementations-cad_lipman_2020
- cite: Lipman, R.R.; Filliben, J.J. (2020). Testing Implementations of Geometric Dimensioning and Tolerancing in CAD Software. Computer-Aided Design and Applications 17(6):1241-1265. doi:10.14733/cadaps.2020.1241-1265
- lang: en
- type: journal
- tier: T1
- copyright: PD (NIST authors; NIST author manuscript PMC7543061)
- read-copy: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=7543061 (AAM)
- found: 2026-11-08 NCBI esearch PMC "STEP AP242 PMI"
- areas: P0-03, P0-02, P1-20
- summary: Peer-reviewed account of the NIST 2012–2015 CAD GD&T testing project (see pmi-cad-models-verification-guide_lipman_2017 for the full tables).
  Explains syntax (symbolic presentation) versus semantics (tolerance zone meaning) of a GD&T symbol, and that a CAD system may store GD&T either as plain graphic text or as a semantic object (type, zone magnitude, modifiers, datum system, associated faces) from which the graphic is generated.
  Reviews testing scenarios (model capability, round trip, derivative neutral file against a reference STEP file, automation) and the conformance-plus-interoperability procedure for STEP (coverage analysis, syntax/structure conformance checking, semantic analysis after import).
  Lists the MIL-STD-31000A Appendix C annotation-quality criteria (ten categories) and notes they do not cover correct presentation with missing semantics.
- concepts: semantic representation vs graphical presentation, test case definition, coverage analysis, conformance checking (syntax and structure), interoperability testing, annotation semantic error types (geometry, parameters, structure), graphic error types (visibility, layout, location, orientation, lines, text), association of a size tolerance to the cylinder face vs its edges, MIL-STD-31000A geometry criteria (66) and annotation criteria (10 categories)
- inputs/outputs: test-case definitions (421 GD&T characteristics across 11 test cases) → native CAD → STEP AP242, JT, 3D PDF
- reported-results: authors report that the 2015 CAD versions (FTC) did not show a general improvement over the 2012 versions (CTC), with the caveat that the test sets differ; datum targets and hole dimensions were frequent error sources for some systems.
- stated-limitations: all errors weighted equally; uneven distribution of tolerance types (few cylindrical-feature tolerances); multiple errors per annotation not separated.
- implementations-mentioned: NIST CAD models (https://go.usa.gov/mGVm); Keshif open-source visualisation; NIST STEP File Analyzer
- follow-up: Frechette & Fischer testing scenarios; Kindrick et al. STEP conformance testing procedure; MIL-STD-31000A

### step-file-analyzer_lipman_2017
- cite: Lipman, R. (2017). STEP File Analyzer Software. J. Res. Natl. Inst. Stand. Technol. 122:16. doi:10.6028/jres.122.016 (software doi:10.18434/M39886)
- lang: en
- type: journal
- tier: T2 (two-page software announcement)
- copyright: PD
- read-copy: https://nvlpubs.nist.gov/nistpubs/jres/122/jres.122.016.pdf (publisher version)
- found: 2026-11-08 NCBI esearch PMC "STEP AP242 PMI"
- areas: P0-03, P2 (software)
- summary: Announces a NIST tool that turns an ISO 10303-21 STEP file into a spreadsheet or CSV files at the entity/attribute level, and reports on PMI representation, PMI presentation and validation properties according to CAx-IF Recommended Practices.
  States the tool is used by the CAx-IF to perform semantic analysis of AP242 files with PMI and to feed back to CAD vendors.
  Relevant here as evidence that semantic PMI in AP242 is checked against CAx-IF Recommended Practices, and as a pointer to the open source code (later renamed STEP File Analyzer and Viewer).
- concepts: ISO 10303-21 (Part 21 clear-text encoding), entity/attribute inspection, PMI representation report, PMI presentation report, validation properties, LOTAR long-term archiving
- inputs/outputs: STEP Part 21 file → spreadsheet / CSV
- implementations-mentioned: source https://github.com/usnistgov/SFA (Tcl; Phase 2 to record licence and details); uses third-party STEP toolkits (named in source; fact only)
- follow-up: Lipman & Lubell 2015 doi:10.1016/j.cad.2015.04.002; CAx-IF Recommended Practices for Representation and Presentation of PMI (AP242); LOTAR

### qif-pmi-report-software_lipman_2019
- cite: Lipman, R.R. (2019). Software to Report Product and Manufacturing Information in QIF Files. J. Res. Natl. Inst. Stand. Technol. 124:124036. doi:10.6028/jres.124.036 (software doi:10.18434/M32087)
- lang: en
- type: journal
- tier: T2 (three-page software announcement)
- copyright: PD
- read-copy: https://nvlpubs.nist.gov/nistpubs/jres/124/jres.124.036.pdf (publisher version)
- found: 2026-11-08 NCBI esearch PMC "model-based definition" AND inspection
- areas: P0-03, P0-05, P2 (software)
- summary: Announces a NIST tool that renders the semantic PMI in a QIF file (the QIF MBD part) as a spreadsheet of human-readable annotations, ignoring QIF graphical PMI; it also reports measurements and QIF persistent identifiers (QPIds).
  Illustrates the QIF characteristic structure with a reference dimension: a DistanceBetween characteristic split into a CharacteristicDefinition (type, tolerance, reference flag) and a CharacteristicNominal (nominal value, linked features), connected by IDs.
  Describes QIF as an XML framework from the Digital Metrology Standards Consortium (DMSC), free to implementers.
- concepts: QIF MBD, CharacteristicDefinition / CharacteristicNominal split, DistanceBetween, QPId persistent identifiers, semantic vs graphical PMI in QIF
- inputs/outputs: QIF 2.0, 2.1, 3.0 files → spreadsheet
- implementations-mentioned: NIST QIF PMI Report (QPR), Tcl; https://www.nist.gov/services-resources/software/qif-pmi-report-software
- follow-up: QIF standard (ISO 23952 / ANSI/DMSC QIF 3.0); qifstandards.org repository of QIF sample files

### step-tolerancing-portrait_feeney_2015
- cite: Barnard Feeney, A.; Frechette, S.P.; Srinivasan, V. (2015). A Portrait of an ISO STEP Tolerancing Standard as an Enabler of Smart Manufacturing Systems. J. Comput. Inf. Sci. Eng. 15(2):021001. doi:10.1115/1.4029050
- lang: en
- type: journal
- tier: T1
- copyright: PD (NIST authors)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=915430 (NIST manuscript; keynote version for the 13th CIRP Conference on Computer Aided Tolerancing, 2014)
- found: 2026-11-08 OpenAlex locations for doi:10.1115/1.4029050 (known lead)
- areas: P0-03, P0-02
- summary: Describes ISO 10303-242 (AP242, "Managed Model Based 3D Engineering"), formed in 2009 by merging AP203 (aerospace and defence) and AP214 (automotive), and its contents (PDM, 3D shape exact/tessellated/parametric, 3D PMI, 2D draughting, presentation, composites, kinematics, form features, shape data quality).
  Lays out the three-committee chain for PMI: ISO TC 213 and ASME Y14.5 define syntax and semantics; ISO TC 10 (ISO 16792) defines 2D/3D presentation; ISO TC 184/SC 4 defines computable exchange models; vendor implementations are then tested in the CAx Implementor Forum, with time lags at each step.
  Contrasts presentation PMI (for human viewing, also via 3D PDF and JT) with representation PMI (machine-readable, queryable by CAM and CMM planning).
- concepts: AP242, AP203, AP214, STEP modular architecture, EXPRESS and XML schemas, PMI presentation vs representation, ISO 16792, CAx-IF, "PMI 1.0 / PMI 2.0", standards time lag
- inputs/outputs: CAD model with PMI → AP242 exchange file → CAM/CMM planners
- stated-limitations: newer ISO GPS standards must be added to later AP242 editions with a time lag.
- follow-up: NIST TN 1820 (MBE Summit report 2013); Frechette, Jones, Fischer 2013 Procedia CIRP 10:211-215 (strategy for testing conformance to GD&T standards); Srinivasan 2008 CAD 40:738-749 (standardizing specification, verification and exchange of geometry); Feeney 2002 STEP modular architecture; Peak et al. 2005 STEP, XML, UML

### pmi-step-conformance-checking_lipman_2015
- cite: Lipman, R.R.; Lubell, J. (2015). Conformance checking of PMI representation in CAD model STEP data exchange files. Computer-Aided Design 66:14-23. doi:10.1016/j.cad.2015.04.002
- lang: en
- type: journal
- tier: T1
- copyright: PW (no free copy found; NIST publication page links only the DOI)
- source-of-info: https://www.nist.gov/publications/conformance-checking-pmi-representation-cad-model-step-data-exchange-files (abstract)
- found: 2026-11-08 cited by step-file-analyzer_lipman_2017 and qif-pmi-report-software_lipman_2019; WebSearch for a free copy
- areas: P0-03, P1-20
- summary: not read. Per the public abstract: recommended practices supplement exchange standards with implementation guidance; the paper presents an approach, implemented in a software tool (the NIST STEP File Analyzer), for checking STEP files against the CAx-IF recommended practice for PMI representation (geometric tolerances, dimensional tolerances, datum features associated to edges and faces).

### rp-pmi-representation-presentation-ap242_caxif_2024
- cite: CAx Implementor Forum (CAx-IF, now MBx Interoperability Forum) (2024). Recommended Practices for the Representation and Presentation of Product Manufacturing Information (PMI) (AP242). Version 4.1, 20 June 2024, status Release. 157 pp.
- lang: en
- type: standard (implementer recommended practice; not a formal standard)
- tier: T2
- copyright: FR (document carries only "© CAx Interoperability Forum"; no use restriction found in the document or on the download page, checked 2026-11-08 per § 4.4)
- read-copy: https://www.mbx-if.org/home/wp-content/uploads/2024/06/rec_pracs_pmi_v41.pdf (publisher version)
- found: 2026-11-08 WebFetch https://www.mbx-if.org/home/cax/recpractices/ (lead from step-file-analyzer_lipman_2017)
- areas: P0-03, P0-02, P1-20
- summary: The implementer-level rules for how GD&T PMI is written into an AP242 Part 21 file, as semantic representation, as graphic presentation (polyline or tessellated), or both, and how the two are linked.
  Covers: declaring the dimensioning standard (ASME or ISO, which sets envelope vs independence default), default decimal places and rounding conflicts (ASME round-to-even vs ISO round-half-up), global modelling uncertainty, dimensional location and size entities and their string-typed names, values with plus/minus bounds, ranges, limits and fits, association of tolerances to features, to dimensions, to the whole part (all-over or default tolerance) and to multiple features, datums, datum systems and datum targets, feature control frames and supported tolerance types (AIC 519), saved views and annotation planes, and PMI validation properties (counts and checks for semantic and graphic PMI so a receiver can verify completeness).
  States explicitly that semantic PMI is supported only by AP242 and is meant only for exact B-rep geometry, not tessellated geometry; AP203 Ed.2 and AP214 Ed.3 carry presentation only.
  Notes that product_definition_shape name 'nominal model' marks a geometry intended to be manufactured, as opposed to simplified or offset models.
- concepts: semantic representation, graphic presentation (polyline, tessellated), character-based presentation, presentation placeholder, linking representation to presentation, saved views, annotation planes, PMI validation properties, dimensional_location, dimensional_size, angular_location, geometric_tolerance subtypes (with_datum_reference, with_modifiers), shape_aspect, geometric_item_specific_usage, datum_system, datum_target, global_uncertainty_assigned_context, file_description RP identification string, CTC/FTC/STC test models, LOTAR
- inputs/outputs: native CAD PMI → AP242 Part 21 (exact B-rep with semantic PMI, plus presentation and validation properties)
- stated-limitations: not a primer on GD&T and not bound to one GD&T standard; GD&T at assembly level, semantic PMI on tessellated geometry, and rounding-rule ambiguity are out of scope.
- implementations-mentioned: NIST test models (CTC-01..05, FTC-06..11, STC-06..10) at https://go.usa.gov/mGVm
- follow-up: other CAx-IF RPs on the same page: Cross-Domain Exchange for Downstream Uses (joint with DMSC, v1.0 2026), Persistent IDs v1.8, Supplemental Geometry v1.3, Tessellated 3D Geometry v1.1, Geometric and Assembly Validation Properties v4.6, Model Styling and Organization v1.10, User Defined Attributes v1.8, PMI Unicode strings v1.0, PMI Polyline Presentation v2.3 (AP203/AP214)

### rp-cross-domain-exchange-downstream_caxif_2026
- cite: CAx Implementor Forum and Digital Metrology Standards Consortium (2026). Recommended Practices for Cross-Domain Exchange for Downstream Uses. Release 1.0, 29 January 2026. 26 pp.
- lang: en
- type: standard (implementer recommended practice, approved by the DMSC board)
- tier: T2
- copyright: FR (co-branded "© CAx Interoperability Forum" and "© Digital Metrology Standards Consortium"; no use restriction found in the document, checked 2026-11-08 per § 4.4)
- read-copy: https://www.mbx-if.org/home/wp-content/uploads/2026/02/rec_prac_cross-domain_exchange_v10.pdf (publisher version)
- found: 2026-11-08 WebFetch https://www.mbx-if.org/home/cax/recpractices/
- areas: P0-03, P0-05, P0-11
- summary: Joint STEP/QIF practice for keeping traceability from a design MBD published in STEP AP242 Edition 4 to downstream metrology data in QIF 3.0 (Plans, Results, Statistics) through persistent universally unique identifiers (UUIDs) on the product, each semantic PMI characteristic, each geometric feature and model attributes.
  Recommends deterministic version-5 (namespace plus SHA-1 name) UUIDs built from part name or number, serial number if any, entity type or path, and a persistent entity ID, so the same UUID can be regenerated; notes that several QIF applications currently use random version-4 UUIDs.
  Describes two ways to store UUIDs in STEP (internal identifier in the Part 21 data section vs other mechanisms), a mapping table of STEP entities to QIF elements, and two ways to link QIF Results to Plans (copying FeatureNominal and CharacteristicNominal data into Results, vs external references from Results to the Plan file, the latter described as more efficient).
  Names the terminology harmonisation: STEP "GUID", QIF 3.0 "QPid", both to be called UUID from AP242 Ed.4 and QIF 4.0.
- concepts: persistent IDs, UUID versions 1–5 (ISO/IEC 9834-8, ITU-T X.667), QPid, as designed / as planned / as measured / as reported, advanced_brep_shape_representation, FeatureNominal, CharacteristicNominal, QIF Plans/Results/Statistics, Part 21 Edition 3 anchor section (future scope)
- inputs/outputs: AP242 Ed.4 Part 21 with UUIDs → QIF 3.0 Plans/Results with the same UUIDs; example data TEST7 and TEST8 (zip files on the RP page)
- stated-limitations: metrology use case only; no STEP-to-QIF attribute mapping or pre/post-processor details; manufacturing features, process plans, feedback to design, and QIF 4.0 out of scope.
- follow-up: CAx-IF Recommended Practices for Persistent IDs for Design Iteration and Downstream Exchange (v1.70/1.8); QIF 3.0 §5.4 quality compliance; NIST FTC-06 model used in the example

### qif3-mbd-plan-schema_dmsc_2018
- cite: Dimensional Metrology Standards Consortium (2018). Quality Information Framework (QIF) 3.0 — XML schemas for the input side: QIFDocument.xsd, QIFProduct.xsd (MBD), Features.xsd, Characteristics.xsd, IntermediatesPMI.xsd, PrimitivesPMI.xsd, QIFPlan.xsd, QIFRules.xsd, QIFMeasurementResources.xsd, Geometry.xsd, Topology.xsd. ANSI/DMSC QIF 3.0-2018; adopted as ISO 23952:2020. Distributed in the qif-community repository (commit 64268c1, 2026-03-20).
- lang: en
- type: standard (machine-readable schema)
- tier: T1
- copyright: OL:BSL-1.0 (repository LICENSE.md; schema header states QIF 3.0 is "an open, industry-wide standard" and must not be used to claim proprietary rights; CodeSynthesis C++ bindings under a separate licence)
- read-copy: https://github.com/QualityInformationFramework/qif-community (clone: clones/github.com__QualityInformationFramework__qif-community; schemas under bindings/CPP-Kramer/schema/)
- found: 2026-11-08 GitHub anonymous API listing of the QualityInformationFramework organisation (after qifstandards.org download page proved to need a form)
- areas: P0-03, P0-05, P1-20, P1-21
- summary: Companion to P0-05 entry qif3-results-statistics-schema_dmsc_2018, covering the parts of QIF 3.0 that carry the product definition and the measurement plan rather than results.
  A QIFDocument may hold, in order: header, version history, validation counts, product data quality, external QIF references, standards/software/algorithm definitions, pre-inspection traceability, units, datum definitions, datum target definitions, transforms, coordinate systems, datum reference frames, measurement resources, thread specifications, Product (B-rep geometry and topology, parts, assemblies), Features, FeatureZones, Characteristics, Plan, Results, Statistics, manufacturing process traceabilities, Rules, user XML, signature.
  Features and characteristics each have four aspects — definition (reusable type and tolerance), nominal (located on the model geometry), item (instance on a part, carries name and designator) and actual (measured) — tied by key/keyref constraints.
  Characteristic types cover all ISO/ASME geometric tolerances plus size and distance dimensions (e.g. DistanceBetween, Diameter, Depth, Thickness, Thread, ConicalTaper), surface texture, weld symbols (about 18 weld types) and user-defined characteristics (linear, angular, area, mass, force, pressure, temperature, time, speed and others).
  Feature types: about 35 (plane, cylinder, cone, sphere, torus, circle, line, point, elongated cylinder, opposite parallel planes, extruded cross-section, surface of revolution, threaded, point-defined curve/surface, marking, group, other).
  A CharacteristicDesignator holds a designator (balloon-type identifier), an optional UUID and an optional criticality: level MINOR, MAJOR, CRITICAL, KEY or user string, and area SAFETY, MISSION, FIT, FUNCTION, APPEARANCE.
  QIFPlan defines the root of a measurement plan; QIFRules holds rules for inspecting features and for selecting measuring equipment.
- concepts: QIF MBD, QIF Plans, QIF Rules, QIF Resources, four aspects (definition / nominal / item / actual), FeatureZones, DatumReferenceFrames, ThreadSpecifications, CharacteristicDesignator, CriticalityLevelEnum, CriticalityAreaEnum, QPId, ValidationCounts, ProductDataQuality, key/keyref integrity constraints, external QIF references
- inputs/outputs: XML instance documents; a plain characteristic list can be expressed in QIF without geometry (characteristic definitions and items), while full MBD links characteristics to B-rep faces through feature nominals
- implementations-mentioned: C++, C#, Python bindings in the repository; samples including NIST test models converted to QIF (samples/NISTmodels); qif-validation-tools (no licence), QIFRulesEditor and QIFResourcesEditor (BSL-1.0), qif-brep2mesh and qif-workshop (MIT) — Phase 2
- follow-up: QIF 3.0 specification PDF (registration form); QIF 4.0 page; iso-23952_iso_2020; rp-cross-domain-exchange-downstream_caxif_2026

### iso-23952_iso_2020
- cite: ISO 23952:2020 Automation systems and integration — Quality information framework (QIF) — An integrated model for manufacturing quality information (edition 1, status: current; reported confirmed 2026)
- copyright: PW
- scope: Per public catalogue and reseller pages: overview of the QIF information model and its top-level data structures, expanded in later clauses through data dictionaries and XML schema files; how to build QIF instance documents for quality workflows supporting MBD-based manufacturing quality; core structures reflect ASME GD&T and ISO GPS content and the plan and result content of DMIS. About 498 pages; prepared by ISO/TC 184/SC 4.
- governs: exchange of product definition for metrology (QIF MBD), measurement plans, rules, resources, results and statistics; input side in P0-03, results side in P0-05.
- related: ANSI/DMSC QIF 3.0-2018 (same content, free after a registration form at https://qifstandards.org/download/ → RW); QIF 4.0 (DMSC, newer); XSD schemas free under BSL-1.0 (qif3-mbd-plan-schema_dmsc_2018, qif3-results-statistics-schema_dmsc_2018); ISO 22093 (DMIS)
- source-of-info: https://www.iso.org/standard/77461.html (403 to automated client); https://iteh.es/catalog/standards/iso/66a062b7-f0ca-42a6-b4a4-a1f417b37e5b/iso-23952-2020 ; WebSearch summary 2026-11-08
- purchase: ISO, CHF 227 as reported by search summary, 2026-11-08

### iso-10303-242_iso_2025
- cite: ISO 10303-242:2025 Industrial automation systems and integration — Product data representation and exchange — Part 242: Application protocol: Managed model-based 3D engineering (edition 4, August 2025, status: current; a revision is at CD stage, ISO/CD 10303-242, comment period closing April 2026)
- copyright: PW
- scope: Per public catalogue summaries: an application protocol for exchanging and archiving managed 3D engineering data for automotive, aerospace and mechanical products and suppliers (parts, tools, raw materials), including product data management, long-term archiving, geometry as wireframe, surface, faceted, constructive solid, parametric and 3D tessellated models, assembly mating constraints, kinematics, composites, materials, additive manufacturing and requirements management.
  Per step-tolerancing-portrait_feeney_2015 and rp-pmi-representation-presentation-ap242_caxif_2024: the only STEP AP carrying semantic (machine-readable) PMI/GD&T, with presentation (graphic) PMI and saved views; formed by merging AP203 and AP214 (decision 2009, edition 1 in 2014).
  Per rp-cross-domain-exchange-downstream_caxif_2026: edition 4 adds persistent UUIDs for traceability to downstream (QIF) systems.
- governs: the CAD + PMI input (nominal geometry, GD&T, datums, saved views, validation properties) to inspection planning.
- related: replaces ISO 10303-242:2022 (edition 3), earlier editions 2014 and 2020; ISO 10303-203 and -214 (predecessors); ISO 10303-21 (Part 21 encoding); ISO 10303-28 (XML); CAx-IF recommended practices; LOTAR (EN 9300 series)
- source-of-info: https://www.iso.org/standard/84300.html (403 to automated client); https://www.evs.ee/en/iso-10303-242-2025 ; https://genorma.com/en/standards/iso-10303-242-2025 ; WebSearch summaries 2026-11-08
- purchase: ISO, CHF 204 as reported by search summary, 2026-11-08

### iso-10303-21_iso_2016
- cite: ISO 10303-21:2016 Industrial automation systems and integration — Product data representation and exchange — Part 21: Implementation methods: Clear text encoding of the exchange structure (edition 3, status: current, confirmed 2022)
- copyright: PW
- scope: Per public catalogue summary: the clear-text ("Part 21", .stp/.step) file format for transferring product data described in EXPRESS between systems; edition 3 adds anchor, reference and signature sections (external references and persistent anchors), compressed exchange structures in an archive, digital signatures and UTF-8.
- governs: the physical encoding of the STEP AP203/AP214/AP242 CAD and PMI input file.
- related: replaces ISO 10303-21:2002 (edition 2, withdrawn); ISO 10303-28 (XML encoding); ISO 10303-11 (EXPRESS); rp-cross-domain-exchange-downstream_caxif_2026 names the edition 3 anchor section as future scope for UUIDs.
- source-of-info: https://www.iso.org/standard/63141.html (403 to automated client); https://online.standard.no/en/iso-10303-21-2016 ; WebSearch summary 2026-11-08
- purchase: ISO and national bodies; price not captured, 2026-11-08

### iges-v1_nagel_1980
- cite: Nagel, R.N.; Braithwaite, W.W.; Kennicott, P.R. (1980). Initial Graphics Exchange Specification IGES Version 1.0. NBSIR 80-1978, National Bureau of Standards. 210 pp.
- lang: en
- type: report
- tier: T2
- copyright: PD (US federal report; NBS-led committee with industry contributors)
- read-copy: https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nbsir80-1978.pdf (scanned publisher copy with text layer)
- found: 2026-11-08 WebSearch "Initial Graphics Exchange Specification IGES version 5.3 1996 NIST pdf public domain NBSIR"
- areas: P0-03, P0-11
- summary: The original neutral CAD exchange specification: a file of directory entries and parameter data for geometric entities (points, lines, arcs, conics, splines, surfaces), drafting entities (linear, angular, diameter, radius dimensions, leaders, witness lines, general notes, centrelines, drawings and views) and structural entities.
  Drafting entities are built from subordinate entities and defined in a 2D definition space with a transformation into model space, so dimensions in IGES are graphic annotations linked to geometry only by placement, not semantic tolerances.
  States its own limits: not a national standard (at v1.0), not a database structure, not complete.
- concepts: IGES, directory entry / parameter data sections, entity numbers (e.g. 106 centreline, 202 angular dimension, 404 drawing), drafting entities, definition space (XT, YT, ZT), transformation matrix, extensibility
- inputs/outputs: CAD system → IGES file → other CAD/CAM system (2D and 3D vector geometry and drawings)
- stated-limitations: version 1.0 covers wireframe/surface geometry and drafting; solids and B-rep came in later versions (per later history, not this source).
- follow-up: FIPS PUB 177-1 (1996, PD, https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub177-1.pdf) adopts IGES 5.2 (ANSI/US PRO/IPO-100-1993) with application protocols and lists NISTIR 4600 (IGES 5.0 recommended practices) and NISTIR 5541 (NIST IGES validation test service); IGES 5.3 (1996, US PRO, ANSI until 2006; no lawful free copy found); MIL-D-28000A IGES application subsets

### iges-5-3_uspro_1996
- cite: US Product Data Association / IGES/PDES Organization (1996). Initial Graphics Exchange Specification IGES 5.3 (ANSI/US PRO/IPO-100-1996), 23 September 1996 (status: ANSI approval lapsed 2006; no further versions)
- copyright: PW (the 5.3 document is copyrighted by its publisher; copies seen on document-sharing sites are not legitimate alternative copies and were not used)
- scope: Per fips-177-1 and iges-v1_nagel_1980: file structure, syntax, and representation of geometric, topological (including B-rep solids in later versions) and non-geometric product definition data, including drafting annotation entities for 2D and 3D vector-based models; 5.3 is the last version.
- governs: legacy CAD input format; annotation is drafting graphics, not semantic GD&T.
- related: IGES 1.0 (NBSIR 80-1978, PD); IGES 4.0 = ASME/ANSI Y14.26M-1989; IGES 5.2 = ANSI/US PRO/IPO-100-1993, adopted by FIPS PUB 177-1 (1996); succeeded in practice by STEP (ISO 10303)
- source-of-info: https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub177-1.pdf ; WebSearch summary 2026-11-08
- purchase: not located, 2026-11-08

### iso-14306-1_iso_2024
- cite: ISO 14306-1:2024 Industrial automation systems and integration — JT file format specification for 3D visualization — Part 1: Overview and fundamental principles (edition 1, August 2024, status: current); with ISO 14306-2:2024 and ISO 14306-3:2025 published and ISO 14306-4 in development
- copyright: PW
- scope: Per public catalogue summaries: the multi-part series defines a binary file format for product information needed for 3D visualisation across computer systems over the product lifecycle; Part 1 gives purpose, principles, part structure and file conformance. Per testing-gdt-implementations-cad_lipman_2020 and pmi-cad-models-verification-guide_lipman_2017, JT files can carry semantic and graphic PMI derived from CAD and were validated in the NIST PMI project; per step-tolerancing-portrait_feeney_2015 JT is a light-weight PMI viewing format.
- governs: lightweight CAD/PMI input (tessellated and optionally precise geometry, PMI) as an alternative to STEP.
- related: replaces ISO 14306:2012 and ISO 14306:2017 (2017 edition reported withdrawn 2026-04); vendor-published JT format references exist but are commercial-origin and were not used (§ 4.3)
- source-of-info: https://www.iso.org/standard/86063.html (403 to automated client); https://www.evs.ee/en/iso-14306-1-2024 ; https://standards.iteh.ai/catalog/standards/iso/18fd19fd-36e6-452c-8494-aebda2332a93/iso-14306-2017 ; WebSearch summaries 2026-11-08
- purchase: ISO and national bodies; price not captured, 2026-11-08

### iso-14739-1_iso_2014
- cite: ISO 14739-1:2014 Document management — 3D use of Product Representation Compact (PRC) format — Part 1: PRC 10001 (edition 1, status: current, confirmed 2021; edition 2 under development as ISO/CD 14739-1)
- copyright: PW
- scope: Per title and catalogue pages: the PRC format for 3D product representation (exact and tessellated geometry, structure, and PMI) as embedded in PDF documents ("3D PDF"); with the PDF 3D annotation mechanism of ISO 32000 it carries 3D models and PMI for viewing. Per testing-gdt-implementations-cad_lipman_2020, 3D PDF derivatives with PMI were validated against native CAD in the NIST project.
- governs: 3D PDF CAD/PMI input; a document-oriented, mainly human-viewing route.
- related: ISO 32000-1/-2 (PDF; 3D annotations with U3D or PRC streams); ISO 24517-1 (PDF/E-1, engineering documents); ECMA-363 (U3D)
- source-of-info: https://www.iso.org/standard/54948.html (403 to automated client); https://standards.iteh.ai/catalog/standards/iso/4d54f51f-9177-49e0-ac0d-1a38db865154/iso-14739-1-2014 ; WebSearch summary 2026-11-08
- purchase: ISO, CHF 227 as reported by search summary, 2026-11-08

### iso-16792_iso_2021
- cite: ISO 16792:2021 Technical product documentation — Digital product definition data practices (edition 3, April 2021, status: current; a revision reported in development)
- copyright: PW
- scope: Per public catalogue summaries: requirements for preparing and revising digital product definition data, supporting two application methods — 3D model only, and 3D model with a 2D drawing in digital format; intended to improve modelling and annotation practice in CAD and as a guideline for CAx software developers; interprets ISO TPD and GPS rules (e.g. ISO 129-1, ISO 1101) for 3D annotation.
  Per step-tolerancing-portrait_feeney_2015: mainly a presentation standard (how PMI is shown on a 3D model for a human reader), the ISO TC 10 step between TC 213 semantics and TC 184/SC 4 exchange models.
- governs: how PMI is attached to and displayed on 3D models (annotation planes, saved views, associativity), i.e. the authoring side of PMI input.
- related: ASME Y14.41 (US counterpart); replaces ISO 16792:2015 and :2006; ISO 1101; ISO 129-1; P0-02 GPS entries
- source-of-info: https://iteh.es/catalog/standards/iso/9847106e-01cf-488a-98cc-0b4032b34e1d/iso-16792-2021 ; https://www.standards.govt.nz/shop/ISO-167922021 ; ANSI preview pages (https://webstore.ansi.org/preview-pages/ISO/preview_ISO+16792-2021.pdf) returned a Cloudflare challenge (BW); WebSearch summary 2026-11-08
- purchase: ISO and national bodies; price not captured, 2026-11-08

### asme-y14-41_asme_2019
- cite: ASME Y14.41-2019 Digital Product Definition Data Practices (status: current edition per ASME at time of check unclear; ANSI store marks the 2019 listing "historical")
- copyright: PW
- scope: Per ANSI store listing: requirements for preparing and revising digital product definition data; defines exceptions and additional requirements to existing ASME standards for using digital data sets or drawings in digital format; where silent, other ASME Y14 standards apply.
  Per testing-digital-thread_hedberg_2016: defines the basic structure of an MBD (presentation, model organisation) but not a computer-readable model-organisation schema; ASME Y14.41.1 (3D model organisation schema, derived from MIL-STD-31000A Appendix B) was then in development.
- governs: authoring and organisation of annotated 3D models (US practice) used as FAI and inspection input.
- related: ISO 16792 (international counterpart); ASME Y14.5-2018 (P0-02); ASME Y14.41.1 (model organisation); ASME Y14.47 (model organization practices, title to verify); MIL-STD-31000
- source-of-info: https://webstore.ansi.org/standards/asme/ASMEY14412019 (via WebSearch summary 2026-11-08)
- purchase: ASME / ANSI webstore; price not captured, 2026-11-08

### mil-std-31000b_dod_2018
- cite: US Department of Defense (2018). MIL-STD-31000B Department of Defense Standard Practice: Technical Data Packages. 31 October 2018 (status: current per corpus sources; supersedes MIL-STD-31000A 2013 and MIL-STD-31000 2009)
- copyright: BW (US government work, PD in content, Distribution A; EverySpec mirror returned HTTP 403; official ASSIST/quicksearch.dla.mil not tried by agent)
- scope: Per mil-std-31000-tdps-acquisition_windham_2024 and corpus citations: defines what a technical data package (TDP) is, its elements, how it is ordered on a contract (option selection worksheet, Appendix A), and data-management products; recognises 2D (drawing-based) and 3D (model-based) TDPs; Revision A Appendix B defines a model organisation schema and Appendix C gives product data quality criteria (66 geometry criteria, 10 annotation-quality categories) per testing-gdt-implementations-cad_lipman_2020; Revision B adds 3D-intelligent PDF ("3Di PDF") viewables.
- governs: what counts as the authoritative product definition delivered to a supplier or inspector (master vs derivative, authoritative vs reference data).
- related: ASME Y14.41, Y14.41.1, Y14.100; MIL-T-31000 (older general specification); MIL-D-28000A (IGES subsets, historic)
- source-of-info: https://everyspec.com/MIL-STD/MIL-STD-10000-and-Up/MIL-STD-31000B_55788 (403); https://www.nist.gov/system/files/documents/2024/04/24/Windham_MIL-STD-31000_TDPs_in_Acquisition.pdf
- purchase: free (government); manual download candidate from https://quicksearch.dla.mil (ASSIST), 2026-11-08

### mil-std-31000-tdps-acquisition_windham_2024
- cite: US Army DEVCOM Armaments Center (2024). MIL-STD-31000 Technical Data Packages in Acquisition. Presentation at the NIST Model-Based Enterprise Summit, 17 April 2024. 34 slides. Distribution A.
- lang: en
- type: course (workshop slides)
- tier: T3
- copyright: PD (US government work, Distribution A, approved for public release)
- read-copy: https://www.nist.gov/system/files/documents/2024/04/24/Windham_MIL-STD-31000_TDPs_in_Acquisition.pdf
- found: 2026-11-08 WebSearch "MIL-STD-31000B technical data packages model-based definition 2018 pdf"
- areas: P0-03, P0-01, P0-11
- summary: Summarises MIL-STD-31000B: the TDP is the authoritative engineering definition of an item (not a manufacturing document) used for manufacture, inspection, logistics and configuration management.
  Defines three product-definition approaches (fully defined, performance based, commercial item), three TDP levels (conceptual, developmental, product), two TDP types (2D drawing based; 3D model based, comprising native CAD, 3Di PDF viewables, neutral files and derived 2D drawings), and the TDP elements (engineering design data, specifications, special inspection equipment, special tooling, software documentation, packaging, quality assurance provisions, critical manufacturing process descriptions, additive manufacturing data files).
  Gives a format taxonomy: native (high fidelity, authoring), neutral (e.g. STEP, IGES, STL; machine-to-machine), viewable (e.g. 3Di PDF, JT, X3D; human-readable, typically fully annotated), each either master or derivative, and either authoritative (can "build to" and "inspect to") or reference (cannot be inspected to).
- concepts: TDP, master vs derivative, authoritative vs reference, native / neutral / viewable formats, 3Di PDF, option selection worksheet, quality assurance provisions
- inputs/outputs: acquirer requirements → TDP content and formats delivered by a supplier
- stated-limitations: slide summary; detailed rules are in MIL-STD-31000B and the ASME Y14 series.
- follow-up: mil-std-31000b_dod_2018

### digitisation-complex-engineering-drawings_morenogarcia_2019
- cite: Moreno-García, C.F.; Elyan, E.; Jayne, C. (2019). New trends on digitisation of complex engineering drawings. Neural Computing and Applications 31:1695-1712. doi:10.1007/s00521-018-3583-1
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s00521-018-3583-1.pdf (publisher version)
- found: 2026-11-08 OpenAlex title.search "digitisation complex engineering drawings"
- areas: P0-03, P1-20, P1-19
- summary: Review of raster (scanned) engineering-drawing digitisation, organised as a framework: preprocessing (binarisation, thinning), shape detection (specific vs holistic), feature extraction and representation, recognition and classification of symbols, text and connectors, and contextualisation (interpreting the recognised elements by domain rules).
  The worked case is piping and instrumentation diagrams, but the review also points to earlier surveys on converting paper mechanical drawings into CAD/3D models and on OCR in drawings.
  Identifies data problems for learned methods: many symbol standards across industries, scarce labelled datasets, overlapping text and graphics, arbitrary text sizes, and association of text to the right symbol; suggests synthetic training data and data augmentation.
- concepts: engineering drawing (ED) digitisation, contextualisation, binarisation, skeletonisation, vectorisation, symbol spotting, OCR, text–graphics separation, class imbalance, data augmentation, human-in-the-loop / interactive learning
- inputs/outputs: raster drawing images → symbols, text strings, connectors and their relations
- training-data: reviewed learned methods need labelled symbol sets; authors note no well-defined public dataset existed for complex EDs
- stated-limitations: focus on P&IDs rather than mechanical part drawings with GD&T.
- follow-up: refs [64, 109] (paper mechanical drawings to CAD / 3D reconstruction surveys); refs [70, 78, 88] (OCR surveys); Ablameyko & Uchida 2007 recognition of engineering drawing entities

### ocr-engineering-drawings-quality-control_villenatoro_2023
- cite: Villena Toro, J.; Wiberg, A.; Tarkian, M. (2023). Optical character recognition on engineering drawings to achieve automation in production quality control. Frontiers in Manufacturing Technology 3:1154132. doi:10.3389/fmtec.2023.1154132
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://www.frontiersin.org/articles/10.3389/fmtec.2023.1154132/pdf (publisher version)
- found: 2026-11-08 OpenAlex title_and_abstract.search "engineering drawing" dimension tolerance recognition
- areas: P0-03, P1-20, P1-19
- summary: Presents eDOCr, a pipeline that reads mechanical 2D drawings for quality control: segments the drawing into the information block and tables, feature control frames, and the remaining view area; runs separate OCR pipelines for the title-block text, for FCF content (dual recogniser for GD&T symbols and ordinary characters) and for dimensions (patch-wise recognition with a tolerance checker); outputs a table plus a colour mask over the drawing for human verification.
  Classifies drawing inputs by condition: (1) vector drawings (PDF, DXF, SVG) whose text and lines can be read without OCR and linked to a CAD model heuristically; (2) high-quality raster drawings from digital tools; (3) low-quality raster scans or photographs of old paper drawings with possible loss of content.
  Sets requirements R1–R5 for a drawing reader used in QC: raster and PDF input, assembly vs production drawings, grouping and ignoring reference information, tolerance recognition, GD&T symbols in FCFs.
- concepts: eDOCr, information block (title block, ISO 7200), feature control frame (ISO 1101 / ASME Y14.5), dimension pipeline, tolerance checker, character error rate (CER), keras-ocr (CRAFT detector + CRNN recogniser), vector vs raster drawings
- inputs/outputs: drawing image or PDF → table of dimensions, tolerances, FCFs and title-block fields
- reported-results: authors report precision and recall of 90 % in detection, F1 94 % in recognition and CER 8 %, tested on high-quality raster images.
- training-data: recognisers trained on synthetic samples of drawing fonts and GD&T symbols (as described in the paper; details there)
- stated-limitations: tested on high-quality raster only; assembly-drawing recognition (R2) and grouping (R4 partly) not fully investigated; dimension–feature association to a CAD model not done.
- implementations-mentioned: eDOCr shared on GitHub (per the paper; repository and licence to record in Phase 2); built on the open-source keras-ocr library
- follow-up: Scheibel et al. 2021 (extraction of dimension requirements from drawings for QC); Schlagenhauf et al. 2022; Henderson 2014 (250 million drawings a year)

### mbd-manufacturing-ecosystems_uski_2024
- cite: Uski, P. (2024). Model-Based Definition in Manufacturing Ecosystems: A Case of Finnish Mechanical Engineering Industry. Doctoral dissertation, Tampere University Dissertations 1145. ISBN 978-952-03-3718-6. urn:nbn:fi / http://urn.fi/URN:ISBN:978-952-03-3718-6
- title-orig: (English original; Finnish abstract "Mallipohjainen tuotemäärittely")
- lang: en
- type: thesis-phd
- tier: T2
- copyright: FR (© author 2024; institutional repository)
- read-copy: https://trepo.tuni.fi/bitstream/10024/161995/2/978-952-03-3718-6.pdf (thesis repository)
- found: 2026-11-08 OpenAlex title_and_abstract.search "model-based definition", type:dissertation
- areas: P0-03, P0-01, P1-21
- summary: Article-based dissertation (four peer-reviewed papers) on MBD use across a network of mostly small and micro mechanical-engineering firms.
  Defines the MBD dataset as a 3D model carrying geometry plus PMI (surface qualities, tolerances, materials, additional instructions, identification), readable by humans and machines, enabling generated machining and measuring paths.
  Includes a CMM experiment (ICED23 paper, doi:10.1017/pds.2023.391) on three parts comparing four inspection-programming methods, from manual to fully automatic programming from semantic PMI, and surveys of company expectations and barriers.
- concepts: MBD dataset, semantic PMI, CAI (computer-aided inspection) programming from PMI, PMI-based vs human-assisted ("PMIfp") vs manual CMM programming, MBD maturity, manufacturing ecosystem, digital thread; Finnish term "mallipohjainen tuotemäärittely"
- inputs/outputs: CAD with semantic PMI → CAM and CMM programs
- reported-results: the author reports that adding PMI at the design stage speeds machining and automatic inspection; fully automatic PMI-driven CMM programming saved programming time for small series, while a competent human programmer's code was more time-efficient per part in large series; the main adoption barrier reported is lack of personnel skills, the main objective is product and operations quality.
- stated-limitations: Finnish SME context; three parts in the CMM experiment; tool compatibility between systems limited automation.
- follow-up: Uski et al. 2020 (manufacturing ecosystem MBD study); Agovic et al. 2022; Völz et al. 2010

### elimination-dessins-modification-ingenierie_quintana_2011
- cite: Quintana, V. (2011). Vers l'élimination des dessins d'ingénierie des processus de modification d'ingénierie en aéronautique. Doctoral thesis, École de technologie supérieure (ÉTS), Université du Québec, Montréal.
- title-orig: Vers l'élimination des dessins d'ingénierie des processus de modification d'ingénierie en aéronautique
- title-en: Towards the elimination of engineering drawings from engineering change processes in aerospace
- lang: fr (English abstract included)
- type: thesis-phd
- tier: T2
- copyright: OL:CC-BY-NC-ND (licence statement on the title page)
- read-copy: https://espace.etsmtl.ca/id/eprint/885/1/QUINTANA_Virgilio.pdf (thesis repository)
- found: 2026-11-08 OpenAlex title_and_abstract.search "model-based definition", type:dissertation
- areas: P0-03, P0-01, P0-11
- summary: Article-based thesis with two Canadian aerospace firms; Annex 1 holds the full text of mbd-replace-drawings_quintana_2010, so that paywalled paper's content is accessible here.
  From 34–41 interviews across engineering, configuration management, airworthiness, certification, manufacturing, inspection and knowledge management, identifies seven processes that still depend on drawings: bidding, validation and release, manufacturing, inspection, certification, engineering change management, and long-term storage.
  Proposes classifying drawing content into core, peripheral and management elements, and for each element whether in the annotated 3D model it stays required, becomes optional, must be adapted, or is no longer needed; sets requirements for annotated models on accessibility and visualisation, content (geometric and non-geometric), presentation, management, security and long-term storage (lifecycles beyond 50 years noted for aerospace).
  Re-engineers engineering change management around an MBD dataset made of the annotated CAD model plus a lightweight distribution file produced by a visualisation application.
- concepts: définition du produit (DP), dessin d'ingénierie (DI), modèle 3D enrichi / annoté, processus de gestion des modifications (PGM) = engineering change management (ECM), core / peripheral / management elements, lightweight distribution file, marked-up print, long-term archiving, certification authority acceptance
- inputs/outputs: drawings → annotated 3D models; ECM process models → discrete-event simulation
- reported-results: author reports a 96 % feasibility rate for transposing drawing annotations to the 3D model over eleven sample drawings; interviews with the civil aviation authority representatives indicated annotated models can replace drawings in certification if data stay accessible over the lifecycle; simulation of the MBD-driven ECM process in one company gave about 11 % reduction in average processing time and cost.
- stated-limitations: two aerospace companies; one CAD system in use limited some required functions; results from simulation.
- follow-up: mbd-replace-drawings_quintana_2010 (Annex 1); Quintana et al. 2012 Computers in Industry (re-engineering ECM for a drawing-less environment, doi:10.1016/j.compind.2011.10.003)

### linking-design-tolerancing-metrology_morse_2016
- cite: Morse, E.; Heysiattalab, S.; Barnard Feeney, A.; Hedberg, T. (2016). Interoperability: linking design and tolerancing with metrology. Procedia CIRP 43:13-16 (14th CIRP Conference on Computer Aided Tolerancing). doi:10.1016/j.procir.2016.04.106
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=5497520 (AAM, PMC5497520)
- found: 2026-11-08 NCBI esearch PMC "STEP AP242 PMI"
- areas: P0-03, P0-05, P1-21
- summary: Overview of QIF (versions 2.0/2.1) as a chain of XML application schemas over common libraries: product definition (QIF MBD, or AP242 or native CAD as alternatives), measurement planning (QIF Plans: the "whats" from quality requirements, the "hows" from QIF Resources and QIF Rules), execution (DMIS 5.2), results (QIF Results) and analysis (QIF Statistics).
  Details the QIF Resources hierarchy (fixtures, tools, detachable sensors, measurement devices; CMM types extend a universal device with measuring volume, speeds, accuracy) and trust/traceability via an X.509 digital signature block plus traceability elements (who, when, what).
  Describes a "design for inspection" flow: check before release that a product definition is measurable with the organisation's rules and resources, producing a QIF Plan if so.
- concepts: QIF MBD, QIF Plans ("whats" and "hows"), QIF Resources, QIF Rules, QIF Results, QIF Statistics, QIF libraries, measurability analysis, digital signature (X.509 / ISO/IEC 9594-8), traceability, digital thread
- inputs/outputs: part geometry and tolerances (QIF MBD / AP242) + rules + resources → measurement plan → DMIS → results
- stated-limitations: overview paper; QIF Resources described at version 2.1.
- follow-up: NISTIR 8102 (end-to-end QIF demonstration, IMTS 2014); Ouertani et al. 2011 traceability of product knowledge (CAD 43:546-562)

### requirements-design-manufacturing-inspection_hedberg_2022
- cite: Hedberg, T.D.; Sharp, M.E.; Maw, T.M.M.; Helu, M.M.; Rahman, M.M.; Jadhav, S.; Whicker, J.J.; Barnard Feeney, A. (2022). Defining requirements for integrating information between design, manufacturing, and inspection. Int. J. Prod. Res. 60(11):3339-3359. doi:10.1080/00207543.2021.1920057
- lang: en
- type: journal
- tier: T1
- copyright: FR (NIST author manuscript PMC11167730; mixed federal and non-federal authors; text mining allowed per PMC)
- read-copy: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=11167730 (AAM)
- found: 2026-11-08 NCBI esearch PMC "STEP AP242 PMI"
- areas: P0-03, P0-05, P0-11
- summary: NIST–MTC experiment implementing a small model-based enterprise with open standards (ASME Y14.41, ASME Y14.47, ISO 16792, AP242, MTConnect, QIF) to link as-designed, as-planned, as-executed and as-inspected data for machined parts.
  The CAD model was translated to QIF MBD; inspection software read the PMI, recognised features and characteristics, set datum structures and point/scan strategies, exported DMIS 5.2 for CMM execution, and results came back as DMIS output converted to QIF Results.
  Reports that feature-to-feature linking across phases could not be automated because no identifier persisted across formats: CAD feature identifiers were lost in translation to AP242, MTConnect identifiers are tied to data items rather than part features, and QIF UUIDs match across result sets only if the same plan is used; linking was done manually.
  Notes that the same data element can have a different context or grouping in each format, so mappings need expertise and time.
- concepts: digital thread, as-designed / as-planned / as-executed / as-inspected, persistent feature identification, QIF MBD, QIF Results, DMIS 5.2, MTConnect, ASME Y14.47 (model organisation), data alignment
- inputs/outputs: native CAD → AP242 and QIF MBD → CMM plan (DMIS) → QIF Results; MTConnect machine data
- reported-results: authors report the information chain could not be fully linked automatically; manual visual alignment still yielded process insight (e.g. relation of spindle speed and feed to feature quality).
- stated-limitations: small-scale experiment; tooling relied on available commercial software (fact only).
- follow-up: Hedberg et al. 2017b (AP242 + MTConnect + QIF recommendation); Fischer et al. 2015; Trainer, Barnard Feeney, Hedberg 2015 (mapping between CAD, CAM, CAI formats); rp-cross-domain-exchange-downstream_caxif_2026 (later persistent-ID practice)

### standardizing-specification-verification-exchange_srinivasan_2008
- cite: Srinivasan, V. (2008). Standardizing the specification, verification, and exchange of product geometry: Research, status and trends. Computer-Aided Design 40(7):738-749. doi:10.1016/j.cad.2007.06.006
- lang: en
- type: journal
- tier: T1
- copyright: PW (OpenAlex lists no open copy; no NIST-hosted copy found, 2026-11-08)
- found: 2026-11-08 cited by step-tolerancing-portrait_feeney_2015; OpenAlex and WebSearch for a free copy
- areas: P0-03, P0-02
- summary: not read. Per its title and its citation in step-tolerancing-portrait_feeney_2015: review of the standards for specifying (ISO GPS / ASME), verifying (metrology) and exchanging (STEP) product geometry, their research basis, status and trends as of 2007.

### geometric-interoperability-queries_hoffmann_2014
- cite: Hoffmann, C.; Shapiro, V.; Srinivasan, V. (2014). Geometric interoperability via queries. Computer-Aided Design 46:148-159. doi:10.1016/j.cad.2013.08.027
- lang: en
- type: journal
- tier: T1
- copyright: FR (NIST-hosted author copy; mixed federal and university authors)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=914283 (NIST repository copy of the published article)
- found: 2026-11-08 WebSearch for Srinivasan 2008 → related NIST record pub_id=914283
- areas: P0-03, P1-09, P1-12
- summary: Argues that geometric interoperability (model quality, exchange, interchangeability, integration) should be defined by queries against a common reference model rather than by translating data files.
  Two models are interchangeable for a task if they answer the needed queries (point membership classification, distance field, bounds, dimension and others in a query hierarchy) to within a stated accuracy; e.g. a polyhedral model can stand in for a NURBS model if the query tolerance is coarse enough.
  Applies this to GD&T: in CAD, GD&T is stored as attributes on B-rep faces designating datums and toleranced features; conformance of a measured part is a two-stage procedure (sample and segment the part per feature, fit datums and features, compare to tolerance zones), which the authors show can be phrased as queries, and they sketch "virtual metrology".
- concepts: query-centric vs data-centric interoperability, reference model M0, interchangeability, point membership classification (PMC), distance field query, bounds query, query accuracy ε, incidence structure, tolerance zones as reference model, virtual metrology
- inputs/outputs: any shape representation (B-rep, NURBS, mesh, point cloud) answering queries to stated accuracy
- stated-limitations: conceptual framework; implementation of query semantics across systems left as open work.
- follow-up: Srinivasan 2008 (doi:10.1016/j.cad.2007.06.006); refs on least-squares fitting in computational coordinate metrology (JCISE 2012)

### gbt-24734_sac_2009
- cite: GB/T 24734.1~.11-2009 技术产品文件 数字化产品定义数据通则 (Technical product documentation — Digital product definition data practices), Parts 1–11 (issued 2009-11-30, implemented 2010-09-01; status: listed as valid by a reseller database snapshot of October 2025, not confirmed on the official platform)
- title-orig: 技术产品文件 数字化产品定义数据通则
- copyright: PW (official free online reading may exist at openstd.samr.gov.cn; not checked)
- scope: Per reseller listings: Chinese national series adapted from ISO 16792:2006 on digital product definition data; Part 1 terms and definitions, Part 4 requirements for the design model, other parts on annotation and model content (part titles to verify). A 2025 series, GB/T 46849 (title not yet identified), still cites GB/T 24734.1 for terms.
- governs: Chinese-dialect MBD authoring practice (counterpart of ISO 16792 / ASME Y14.41).
- related: ISO 16792:2006; iso-16792_iso_2021; GB/T 46849.x-2025 (lead); P0-02 GB/T entries
- source-of-info: https://www.chinesestandard.net/PDF/English.aspx/GBT24734.4-2009 ; https://www.chinesestandard.net/Related.aspx/GBT24734.1-2009 (reseller pages, via WebSearch 2026-11-08)
- purchase: reseller translations; prices not captured, 2026-11-08

### vda-4953_vda_2014
- cite: VDA 4953-1 Vereinfachte Zeichnung (simplified drawing) and VDA 4953-2:2014-11 Zeichnungslose Produktdokumentation (ZPD) / Drawing-free Product Documentation, Verband der Automobilindustrie (Part 2 edition 2014-11, status: current per VDA webshop; Part 1 edition not checked)
- title-orig: Zeichnungslose Produktdokumentation
- copyright: PW
- scope: Per webshop and search summaries: Part 1 describes working with simplified drawings combined with 3D models and a master data sheet; Part 2 describes options for drawing-free product documentation with the 3D master model carrying the product definition, and a data-management concept with drawing-free process containers.
- governs: German automotive practice for model-based (drawing-free) definition delivered to suppliers.
- related: VDA 4958 (long-term archiving); MIL-STD-31000B; ISO 16792; ASME Y14.41; Agovic et al. 2022 (TU Wien, drawing-less manufacturing, lead)
- source-of-info: https://webshop.vda.de/VDA/en/vda-4953-112014en ; https://www.din.de/de/mitwirken/normenausschuesse/nat/veroeffentlichungen/wdc-beuth:din21:233884643 ; WebSearch summary 2026-11-08
- purchase: VDA webshop; price not captured, 2026-11-08

### drawingless-manufacturing-implementation_agovic_2022
- cite: Agovic, A.; Trautner, T.; Bleicher, F. (2022). Digital Transformation – Implementation of Drawingless Manufacturing: A Case Study. Procedia CIRP 107:1479-1484 (55th CIRP Conference on Manufacturing Systems). doi:10.1016/j.procir.2022.05.178
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://repositum.tuwien.at/bitstream/20.500.12708/209487/1/Agovic-2022-Digital%20Transformation%20-%20Implementation%20of%20Drawingless%20Manufa...-vor.pdf (version of record, resupplied 2023)
- found: 2026-11-08 WebSearch (de) "VDA 4953-2 zeichnungslose Produktdokumentation ZPD 3D-Master"
- areas: P0-03, P1-21
- summary: Case study of moving an Austrian large enterprise from drawings to drawing-free definition along the CAD–CAM–CAQ chain, combining MBD with feature technology to automate NC and CMM program generation.
  Summarises the VDA two-stage path: VDA 4953-1 simplified drawings (only identifying text on the drawing, the rest in a master data list) and VDA 4953-2 drawing-free documentation, plus VDA drawing-free process (DFP) containers holding non-geometric metadata and 3D data with PMI, with no redundant capture across CAx and PDM systems.
  Raises practical authoring questions: which dimensions still to show when viewers can measure the model (kept as on drawings during transition; dimensions under general tolerances expected to be dropped later), how to place PMI in a structured way, whether design history should be removed from data sent to external suppliers, and human- vs machine-readable formats.
- concepts: drawingless manufacturing, 3D master, single point of truth (SPOT), VDA DFP container, simplified drawing, master data list, feature technology (FT), general tolerances, front-loading; German terms "zeichnungslose Produktdokumentation (ZPD)", "3D-Master"
- inputs/outputs: native CAD with PMI → CAM and CMM programs
- reported-results: authors report that a team creating about fifty 3D masters found PMI application took about 30 % less time than drawing creation, and that all drawing information could be carried as PMI in their case; a commercial CAD/PDM environment was used (fact only).
- stated-limitations: single company; transition-phase decisions.
- follow-up: vda-4953_vda_2014; Saab Aeronautics MBD case study; Polish aeronautics case study (ref [2]); Boeing supplier digital product definition quality standard (ref [4], commercial-origin, not to be used)

### pmi-ctc-validation-report2_cheney_2015
- cite: Cheney, D.C.; Fischer, B.R. (2015). Measuring the PMI Modeling Capability in CAD Systems: Report 2 - Combined Test Case Validation. NIST GCR 15-998. doi:10.6028/NIST.GCR.15-998
- lang: en
- type: report
- tier: T2
- copyright: PD (contractor report published by NIST, "available free of charge"; the test system "can be used without any restrictions")
- read-copy: https://nvlpubs.nist.gov/nistpubs/gcr/2015/NIST.GCR.15-998.pdf (publisher copy)
- found: 2026-11-09 snowball from pmi-modeling-capability-ctc-verification_cheney_2015 follow-up
- areas: P0-03, P0-11
- summary: Measures how well PMI survives translation from native CAD models into three neutral/derivative formats (STEP AP242, JT, 3D PDF/PRC), using the NIST combined test case (CTC) models built in four CAD systems and translated by members of the three implementor forums.
  Each PMI element of each derivative file is matched against the native model and classed as removed, added or changed, separately for representation (semantic) and presentation (graphic); a "no change" percentage summarises each format by element type.
  States that every translated model had both representation and presentation issues; no translation was free of significant differences.
- concepts: derivative file validation, representation vs presentation PMI, removed / added / changed elements, extraneous data, PMI element types (annotations, coordinate systems, product geometry, supplemental geometry, model properties, saved views), implementor forums (CAx-IF, JT-IF, 3D PDF IF)
- inputs/outputs: native CAD test models → derivative STEP/JT/PDF files → per-element comparison counts and percentages
- materials/conditions: one combined test case (about ten PMI constructs per ASME Y14.5-1994 / Y14.41-2003); CAD versions available early 2013; translators partly pre-release; a commercial CAD validation tool used for comparison (recorded as a fact only)
- reported-results: as stated, annotations: STEP 76 % representation / 39 % presentation, PDF 48 % / 66 %, JT 52 % / 57 % with about 50 % extraneous data; coordinate systems: JT 83 % / 33 %, STEP 45 % / 45 %, PDF 25 % / 25 %; product geometry near 100 % representation in all formats; saved views presentation PDF 92 %, JT 58 %, STEP 18 %; model properties 42–56 % representation. Authors attribute the differences to translator maturity rather than format capability.
- stated-limitations: snapshot in time; specific standard and software versions; test case combines constructs and is not a functional fully-toleranced part.
- follow-up: pmi-ftc-verification-report3_cheney_2015; ISO/PAS 26183:2006 (SASIG PDQ guidelines); ISO 24517-1 (PDF/E-1); NIST TN 1753 (MBE/TDP Summit 2012)

### pmi-ftc-verification-report3_cheney_2015
- cite: Cheney, D.C.; Fischer, B.R. (2015). Measuring the PMI Modeling Capability in CAD Systems: Report 3 - Fully-Toleranced Test Case Verification. NIST GCR 15-999. doi:10.6028/NIST.GCR.15-999
- lang: en
- type: report
- tier: T2
- copyright: PD (contractor report published by NIST free of charge; test system usable without restriction)
- read-copy: https://nvlpubs.nist.gov/nistpubs/gcr/2015/NIST.GCR.15-999.pdf (publisher copy)
- found: 2026-11-09 snowball from pmi-modeling-capability-ctc-verification_cheney_2015 follow-up
- areas: P0-03, P0-02
- summary: Verifies whether four CAD systems (2014 releases) can model the PMI of three fully-toleranced test cases (FTC 6, 8, 9), in which every feature is controlled and all hierarchical datum relationships are accounted for.
  Classifies findings as representation limitations, presentation-only limitations and style differences, with appendices of examples of each and the full test-case drawings.
- concepts: fully-toleranced test case (FTC), representation limitation, presentation limitation, style difference, PMI construct, modelling precedence of representation over presentation
- inputs/outputs: test-case drawings (ASME Y14.5-1994 / Y14.41-2003) → native CAD models with PMI → per-element limitation counts
- materials/conditions: three prismatic test parts; four commercial CAD systems named in the report (facts only)
- reported-results: as stated, two systems represented more than 90 % of PMI elements, the other two about 80 %; presentation-only limitations ranged from 3 % to 30 % of elements across systems.
- stated-limitations: snapshot in time; specific standard and software versions; test cases may not represent typical PMI.
- follow-up: NIST TN 1820 (MBE Summit 2013); NIST TN 1753; ISO/PAS 26183; LOTAR; STEP Application Handbook (SCRA 2006)

### 3mf-core-specification_3mfc_2025
- cite: 3MF Consortium (2025). 3D Manufacturing Format — Core Specification & Reference Guide. Version 1.4.0, status Published, 6 February 2025 (first version 1.0, 29 April 2015).
- lang: en
- type: standard
- tier: T1
- copyright: OL:BSD-2-Clause (repository licence, "Copyright (c) 2018, 3MF Consortium"; specification text carries only a warranty disclaimer)
- read-copy: https://github.com/3MFConsortium/spec_core (clone clones/github.com__3MFConsortium__spec_core, commit 997b385, 2025-02-11; file "3MF Core Specification.md")
- found: 2026-11-09 GitHub API (anonymous) orgs/3MFConsortium/repos (B1 scope addition: tessellated-only nominals)
- areas: P0-03, P0-04, P0-11
- summary: XML-in-ZIP package format (built on the Open Packaging Conventions) describing one or more 3D objects for manufacturing as triangle meshes with components, transforms, base materials, colours, thumbnails, metadata and digital signatures.
  Meshes of type "model" must be manifold, consistently oriented with outward normals; a positive fill rule defines insideness for overlapping or self-intersecting meshes; the model element carries an explicit unit (micron to metre, default millimetre).
  Version 1.3 added triangle sets: named, identifiable groups of triangles inside a mesh that may be referenced externally.
  The core carries no dimensions, tolerances, datums or other PMI; extensions (materials, beam lattice, slice, production, volumetric, displacement, booleans, toolpath, secure content) add other content.
- concepts: 3MF, OPC package, 3D payload, model / resources / build, object types (model, solidsupport, support, surface, other), manifold edges, positive fill rule, overlapping order, triangle sets (t:triangleset), unit attribute, required / recommended extensions, MustPreserve
- inputs/outputs: authoring or slicing software → 3MF package (meshes + metadata) → manufacturing device or other consumer
- stated-limitations: mesh-only core; producers should avoid self-intersections and degenerate triangles but consumers must accept them.
- implementations-mentioned: lib3mf (open-source reference implementation, https://github.com/3MFConsortium/lib3mf)
- follow-up: 3MF extension specs (spec_volumetric, spec_materials, spec_production, spec_booleans; all BSD-2-Clause on GitHub); ISO/IEC adoption of 3MF (to check); ISO/ASTM 52915 (AMF) for comparison

### iso-iec-25422_iso_2025
- cite: ISO/IEC 25422:2025 Information technology — 3D Manufacturing Format (3MF) specification suite (edition 1, published 2025-06-05, status: current)
- copyright: PW
- scope: Per the Standards Council of Canada catalogue page: describes the 3MF format suite — the Core Specification and its extensions, and the components needed to implement it; the suite stays unchanged when a component gets a new edition and changes only when components are added or removed.
  Per trade-press search summaries (not used as content): extensions named include materials and properties, production, beam lattice, slice, secure content and boolean operations.
- governs: tessellated (mesh) nominal geometry input from additive manufacturing workflows; no PMI or tolerances in the core.
- related: 3mf-core-specification_3mfc_2025 (free BSD-2-Clause text of the core and extensions); ISO/ASTM 52915 (AMF); STL (no formal standard).
- source-of-info: https://ccn-scc.ca/standardsdb/standards/2057251 ; https://www.iso.org/standard/90283.html (not fetched; iso.org bot wall)
- purchase: ISO; price not captured, 2026-11-09

### iso-astm-52915_iso_2020
- cite: ISO/ASTM 52915:2020 Specification for additive manufacturing file format (AMF) Version 1.2 (edition 2020, status: current per the Slovak catalogue; replaces the 2016 edition; EN ISO/ASTM 52915:2020)
- copyright: PW
- scope: Recorded by designation, title and edition only (RESEARCH_GUIDELINES § 4.4: joint ISO/ASTM standard falls under the ASTM AI-use notice).
- governs: tessellated nominal geometry (AMF) for additive manufacturing.
- related: iso-iec-25422_iso_2025 (3MF); 3mf-core-specification_3mfc_2025
- source-of-info: https://normy.normoff.gov.sk/norma/131542/ (catalogue record: designation, edition, replaced edition)
- purchase: national bodies and ISO; human-read only per § 4.4

### stl-format-description_loc_2025
- cite: Library of Congress (2025). STL (STereoLithography) File Format Family. Format description fdd000504, last significant update 2025-02-25, status preliminary. Sustainability of Digital Formats. https://www.loc.gov/preservation/digital/formats/fdd/fdd000504.shtml
- lang: en
- type: web
- tier: T2
- copyright: PD (US federal government work; one quoted excerpt on the page is reprinted with permission and was not used)
- read-copy: https://www.loc.gov/preservation/digital/formats/fdd/fdd000504.shtml (WebFetch summary)
- found: 2026-11-09 direct (loc.gov format descriptions; B1 scope addition STL)
- areas: P0-03, P0-11, P0-05
- summary: Describes STL as a triangle-mesh surface format (each facet: three vertices plus an outward unit normal) from late-1980s stereolithography, in ASCII and binary variants.
  States there is no formal governance and that the original 1988/1989 specification could not be located; descriptions rest on secondary sources.
  Records what STL does not carry: units, colour (two incompatible binary conventions), other appearance, more than one object, metadata; notes tessellation commonly produces gaps and holes.
- concepts: STL ASCII / binary, facet normal, vertex ordering, PRONOM x-fmt/108 and fmt/865, media types model/stl and application/sla, DICOM encapsulation (binary only)
- inputs/outputs: CAD/scan → STL mesh → AM or other consumer
- stated-limitations: no unit field; single object; no metadata or annotation; no single authoritative specification.
- follow-up: Chua, Gan, Tong 1997 (CAD–RP interface, Part 1); Szilvási-Nagy & Mátyási 2003 "Analysis of STL files" (Math. Comput. Modelling 38:945-960); NCSA ISDA08-002 (2008); DICOM Supplement 205 (encapsulated STL); LoC entries for 3MF and AMF

### rp-tessellated-3d-geometry_caxif_2024
- cite: CAx Implementor Forum (CAx-IF) (2019). Recommended Practices for 3D Tessellated Geometry. Release 1.1, 22 August 2019 (file posted 2024-05 on mbx-if.org). 34 pp.
- lang: en
- type: standard
- tier: T2
- copyright: FR (copyright line "© CAx Interoperability Forum" only; no further terms)
- read-copy: https://www.mbx-if.org/home/wp-content/uploads/2024/05/rec_prac_3dtess_geo_v11.pdf (library/rp-tessellated-3d-geometry_caxif_2024.pdf/.txt)
- found: 2026-11-09 snowball from rp-pmi-representation-presentation-ap242_caxif_2024 follow-up (CAx-IF RP list)
- areas: P0-03, P0-11
- summary: How AP242 carries triangle-based tessellated geometry (point sets, polylines, triangulated surface sets, tessellated solids and shells) through ISO 10303-42 tessellated entities, with units forced through a global unit context.
  Distinguishes unstructured tessellated surface sets from "tessellated structured geometry", which keeps one tessellated face/edge/vertex per exact B-rep entity and an optional geometric_link back to the exact surface or curve; the RP recommends keeping that link so measurement and positioning on tessellated entities stay exact, and names PMI presentation linkage as a use case.
  Defines tessellation accuracy parameters (AP242 Ed. 2: angular deviation, chordal deviation, length-to-height ratio, maximum edge length, long/short edge ratio; stated as not yet tested) and tessellated validation properties (bounding box, number of facets, surface area, centre point, curve length) at part and geometry level.
- concepts: tessellated_shape_representation, tessellated_shape_representation_with_accuracy_parameters, coordinates_list, triangulated_surface_set, complex_triangulated_surface_set (strips, fans), tessellated_solid / shell / face / edge / vertex, geometric_link, watertight tessellation via connecting edges, tessellated validation properties, levels of detail
- inputs/outputs: exact B-rep (optional) → AP242 tessellated or structured tessellated geometry with validation properties → viewer / downstream consumer
- stated-limitations: polygon and curved-triangle tessellations, 2D tessellation, textures, scan results and alternative-shape management out of scope (separate documents); accuracy parameters untested in the forum.
- follow-up: rp-pmi-representation-presentation-ap242_caxif_2024 § 2 and § 3.4 (semantic PMI "shall only be used when exchanging exact geometry", not with tessellated geometry; application of semantic PMI to tessellated geometry is out of scope); rp-alternative-shapes_caxif_2025; ISO 10303-42 tessellated entities

### rp-geometric-validation-properties_caxif_2024
- cite: CAx Implementor Forum (CAx-IF) (2023). Recommended Practices for Geometric and Assembly Validation Properties. Release 4.6, 21 April 2023 (file posted 2024-05 on mbx-if.org). 39 pp.
- lang: en
- type: standard
- tier: T2
- copyright: FR (copyright line only)
- read-copy: https://www.mbx-if.org/home/wp-content/uploads/2024/05/rec_prac_gvp_v46.pdf (library/rp-geometric-validation-properties_caxif_2024.pdf/.txt)
- found: 2026-11-09 snowball from rp-pmi-representation-presentation-ap242_caxif_2024 follow-up
- areas: P0-03, P0-11
- summary: Defines validation properties written into STEP files so a receiver can check that geometry survived translation: centroid, volume and surface area for solids; centroid and area for surfaces; values for independent curves and points; centroids for instance positioning in assemblies; instance counts and placements for assemblies with external references.
  Includes the "Cloud Of PointS" (COPS) check — sample points on each face so the receiver can verify the translated face stays within an accepted deviation of the original — stated as required for long-term archiving and certified STEP data delivery.
- concepts: basic / extended validation properties, COPS (cloud of points), assembly validation properties, centroid, volume, surface area, LOTAR
- inputs/outputs: exact geometry → property values in the exchange file → receiver-side recomputation and comparison
- stated-limitations: validation properties for PMI, tessellation and other capabilities live in their own RPs.
- follow-up: rp-tessellated-3d-geometry_caxif_2024 (tessellated validation properties); EN 9300 (LOTAR) parts on validation properties

### rp-supplemental-geometry_caxif_2025
- cite: CAx Implementor Forum (CAx-IF) (2025). Recommended Practices for Supplemental Geometry. Release 1.3, 1 August 2025. 13 pp.
- lang: en
- type: standard
- tier: T2
- copyright: FR (copyright line only)
- read-copy: https://www.mbx-if.org/home/wp-content/uploads/2025/09/rec_prac_suppl_geo_v13.pdf (library/rp-supplemental-geometry_caxif_2025.pdf/.txt)
- found: 2026-11-09 snowball from rp-pmi-representation-presentation-ap242_caxif_2024 follow-up
- areas: P0-03
- summary: How STEP marks geometry that is not part of the manufactured shape (planes, axes, points, coordinate systems, shells, wireframes, tessellated geometry) so it can be referenced by PMI — e.g. datum reference planes, centre lines, tool targets, named axis placements used for NC programming and coordinate measuring.
  Adopts the term "supplemental geometry" as defined in ASME Y14.41 and ISO 16792 and lists synonyms used in practice.
- concepts: supplemental geometry, construction / auxiliary / reference geometry, bound vs unbound elements, tool targets, named axis placements
- inputs/outputs: CAD supplemental elements → AP242 supplemental geometry referenced by PMI
- stated-limitations: properties beyond the element name, and styling/presentation, are out of scope.
- follow-up: asme-y14-41_asme_2019; iso-16792_iso_2021

### rp-alternative-shapes_caxif_2025
- cite: CAx Implementor Forum (CAx-IF) (2025). Recommended Practices for Alternative Shapes. Release 1.0, 20 October 2025. 16 pp. (authors J. Boy, R. Lipman)
- lang: en
- type: standard
- tier: T2
- copyright: FR (copyright line only)
- read-copy: https://www.mbx-if.org/home/wp-content/uploads/2025/10/rec_prac_alt_shapes_v1.pdf (library/rp-alternative-shapes_caxif_2025.pdf/.txt)
- found: 2026-11-09 snowball from rp-tessellated-3d-geometry_caxif_2024 (out-of-scope pointer)
- areas: P0-03
- summary: How one AP242 Part 21 file carries several shapes for the same part or assembly: equivalent representations (precise B-rep plus one or more tessellated levels of detail, or solid plus surface model), different part shapes (e.g. flat blank and formed sheet-metal part), assembly-modified instance shapes (e.g. drilled holes for fasteners, a gasket before and after assembly) and alternative assembly views (as designed vs as manufactured).
  Selection among shapes on import may be interactive or automatic.
- concepts: alternative representation, geometric context (same / separate), alternative part shape, alternative instance shape, alternative assembly view, level of detail
- inputs/outputs: CAD with several shapes per part → single AP242 file → receiver chooses which shape to use
- stated-limitations: "nested" (multi-file) case and AP242 XML out of scope.
- follow-up: PDM Schema Usage Guide (CAx-IF/PDM-IF, release 4.3)

### u3d-universal-3d-file-format_ecma_2007
- cite: Ecma International (2007). ECMA-363 Universal 3D File Format. 4th edition, June 2007 (TC43, now inactive; earlier editions 2004, 2005, 2006). 237 pp.
- lang: en
- type: standard
- tier: T1
- copyright: FR (free download from Ecma; "© Ecma International 2007, copyright protected document"; no further use terms seen)
- read-copy: https://ecma-international.org/wp-content/uploads/ECMA-363_4th_edition_june_2007.pdf (library/u3d-universal-3d-file-format_ecma_2007.pdf/.txt)
- found: 2026-11-09 direct (B1 scope addition ECMA-363)
- areas: P0-03, P0-11
- summary: Binary, extensible 3D format intended for downstream reuse and visualisation of CAD data; one of the two 3D stream types embeddable in PDF (the other being PRC).
  Content is a scene of model, light, view, shader and texture resources; meshes, point sets and line sets with continuous level of detail, progressive streaming and domain-specific compression; the 4th edition adds NURBS free-form curves and surfaces.
  An optional units scaling factor converts file units to metres (e.g. 0.001 for millimetres); the format defines no dimensions, tolerances or other PMI entities.
- concepts: U3D, CLOD (continuous level of detail) mesh, progressive streaming, author mesh, node / model / view / light resources, units scaling factor, free-form curve and surface extension
- inputs/outputs: CAD or visualisation data → U3D stream (stand-alone or inside a PDF) → viewer
- stated-limitations: does not address rendering, transport reliability or run-time extensibility.
- follow-up: ISO 32000-1/-2 (PDF 3D annotations: U3D or PRC); iso-14739-1_iso_2014 (PRC); ISO/IEC fast-track submission of edition 2 (outcome not checked)

### iso-32000-2_iso_2020
- cite: ISO 32000-2:2020 Document management — Portable document format — Part 2: PDF 2.0 (edition 2, 2020, status: current)
- copyright: BW (offered at no charge through a sponsored-standards programme of the PDF Association; the pdfa.org page returned HTTP 403 to the automated client, and the access route and licence terms could not be checked → treated as registration/bot-walled, not read)
- scope: Per search summaries and LoC format descriptions (not the text): the PDF 2.0 file format; carries 3D annotations whose 3D streams are U3D (ECMA-363) or PRC (ISO 14739-1), with views, and RichMedia annotations; basis of PDF/A-4 and PDF/A-4e (ISO 19005-4).
- governs: 3D PDF and 2D PDF drawings used as derivative or viewable product definition (3D PDF / 3Di PDF technical data packages per MIL-STD-31000B, as reported by LoC fdd000495).
- related: ISO 32000-1:2008 (PDF 1.7); iso-24517-1_iso_2008 (PDF/E-1); ISO 19005-4 (PDF/A-4, PDF/A-4e; held by P0-11); u3d-universal-3d-file-format_ecma_2007; iso-14739-1_iso_2014
- source-of-info: https://pdfa.org/announcing-no-cost-access-to-iso-32000-2-pdf-2-0/ (search summary only; pdfa.org 403); https://www.loc.gov/preservation/digital/formats/fdd/fdd000495.shtml
- purchase: no-cost access reported via the PDF Association sponsored-standards page (sponsors are commercial PDF vendors); otherwise ISO; checked 2026-11-09

### iso-24517-1_iso_2008
- cite: ISO 24517-1:2008 Document management — Engineering document format using PDF — Part 1: Use of PDF 1.6 (PDF/E-1) (edition 1, 26 pp., status: current, confirmed 2022; ISO/TC 171/SC 2)
- copyright: PW
- scope: Per LoC format description fdd000495 and search summaries: a constrained profile of PDF 1.6 for exchanging engineering and building documents — allows 3D artwork only as U3D, review comments, layers, XMP metadata, encryption and signatures; forbids external content, arbitrary active code (except JavaScript tied to 3D rendering) and XFA forms; requires embedded fonts and device-independent colour. Does not define distribution, creation/conversion, user interface, or validation methods.
  LoC reports that a PDF/E-2 draft (ISO 24517-2, on PDF 2.0) stalled, that PDF/A-4e (ISO 19005-4 Annex B) functionally supersedes PDF/E-1, and that practical use of PDF/E-1 was reported as almost none (2018).
- governs: 2D and 3D engineering drawings delivered as PDF.
- related: iso-32000-2_iso_2020; ISO 19005-4 (PDF/A-4e; P0-11); u3d-universal-3d-file-format_ecma_2007; LoC fdd000495 (PDF/E-1), fdd000491 (U3D), fdd000496 (PRC), fdd000313 (PDF 1.7 ext. 3, 3D with PRC), fdd000651 (PDF/A-4e)
- source-of-info: https://www.loc.gov/preservation/digital/formats/fdd/fdd000495.shtml ; https://www.iso.org/standard/42274.html (not fetched; search summary)
- purchase: ISO and national stores; price not captured, 2026-11-09

### iso-128-series_iso_2022
- cite: ISO 128 series, Technical product documentation (TPD) — General principles of representation: Part 1:2020 Introduction and fundamental requirements; Part 2:2022 Basic conventions for lines; Part 3:2022 Views, sections and cuts; Part 100:2020 Index (EN ISO 128-x adopted; status: current per the Slovak catalogue, 2026-11-09)
- copyright: PW
- scope: Per the Slovak catalogue records: Part 1 gives general rules for executing technical drawings (2D and 3D, manual or computer-based) across mechanical engineering, construction, architecture and shipbuilding, and structures the series, with "technical drawing" read as the whole documentation package specifying the product; Part 2 defines line types, designations and configurations and rules for leader and reference lines and instructions on them; Part 3 gives principles for views, sections and cuts using orthographic projection (ISO 5456-2), pointing to ISO 16792 for views and sections of 3D models.
- governs: how 2D drawings (vector or raster inputs) present geometry — needed to interpret drawings as an input source.
- related: replaces ISO 128-1:2003 and older ISO 128-2x/-3x/-4x/-5x parts (consolidated 2020–2022); ISO 128-15 (shipbuilding); ISO 5456-2 (projection); iso-16792_iso_2021; iso-129-1_iso_2018; ASME Y14.3 and Y14.100 (US counterparts)
- source-of-info: https://normy.normoff.gov.sk/norma/131606/ ; https://normy.normoff.gov.sk/norma/136282/ ; https://normy.normoff.gov.sk/norma/135885/ ; https://normy.normoff.gov.sk/norma/131607/
- purchase: ISO and national bodies (Part 1 16 pp., Part 2 80 pp., Part 3 60 pp. in the STN editions); price not captured, 2026-11-09

### iso-129-1_iso_2018
- cite: ISO 129-1:2018 Technical product documentation (TPD) — Presentation of dimensions and tolerances — Part 1: General principles, with Amd 1:2020 (EN ISO 129-1:2019/A1:2021; status: current per the Slovak catalogue; replaces ISO 129-1:2004)
- copyright: PW
- scope: Per the Slovak catalogue abstract (translated from Slovak by the model): rules for presenting dimensions and tolerances on any kind of drawing; does not cover the use or meaning of dimensional tolerances (ISO 14405-1 does); describes only the nominal model on the drawing, not tolerancing of the non-ideal skin model (GPS standards do); notes that per ISO 14405 a tolerance indication is unambiguous for linear or angular size of a feature of size and ambiguous otherwise; introduces the terms property indicator, developed length, between, surface indicator, specific note and textual instruction.
- governs: the presentation layer of dimensions and tolerances on 2D drawings and annotated models, separate from their GPS meaning.
- related: ISO 14405-1 (P0-02); iso-128-series_iso_2022; iso-16792_iso_2021; ISO 29845 (document types); ASME Y14.5 (P0-02)
- source-of-info: https://normy.normoff.gov.sk/norma/132821/ ; https://normy.normoff.gov.sk/norma/133386/
- purchase: ISO and national bodies (72 pp. STN edition, amendment 8 pp.); price not captured, 2026-11-09

### dxf-format-description_loc_2024
- cite: Library of Congress (n.d., checked 2026-11-09). DXF (AutoCAD Drawing Interchange Format), ASCII family. Format description fdd000446. Sustainability of Digital Formats. https://www.loc.gov/preservation/digital/formats/fdd/fdd000446.shtml
- lang: en
- type: web
- tier: T2
- copyright: PD (US federal government work)
- read-copy: https://www.loc.gov/preservation/digital/formats/fdd/fdd000446.shtml (WebFetch summary)
- found: 2026-11-09 direct (B1 scope addition DXF)
- areas: P0-03, P0-11
- summary: DXF is a plain-text sequence of group-code / value pairs organised in Header, Classes, Tables, Blocks, Entities, Objects and Thumbnail sections, mainly carrying 2D drawings and limited 3D (polymesh, 3DFACE, embedded solids); over 60 object types, layers, blocks, viewports, colour.
  The specification is maintained by a single CAD vendor (published since 1982, documentation now in vendor help; LoC describes it as proprietary but openly documented); some object types are undocumented or only partly documented; version is given by a header variable, UTF-8 from R2007.
  Descriptive metadata is minimal; vertical-application objects are exploded on export; DWG-to-DXF conversion may lose data.
- concepts: DXF group codes, sections, $ACADVER version codes (AC1006–AC1032), PRONOM fmt/63, media type image/vnd.dxf, blocks, layers, dimension entities (not detailed by LoC)
- inputs/outputs: CAD drawing → DXF text file → other CAD/CAM or drawing-interpretation software
- stated-limitations: vendor-controlled specification; partial documentation; declining use in some CAD/CAM contexts (as stated).
- follow-up: Ball, A. (2013) Preserving Computer-Aided Design (CAD), DPC Technology Watch Report 13-02; Archaeology Data Service "CAD: A Guide to Good Practice" (2011); the vendor's DXF reference itself is commercial documentation and not used (§ 4.3)

### preserving-cad_ball_2013
- cite: Ball, A. (2013). Preserving Computer-Aided Design (CAD). DPC Technology Watch Report 13-02, Digital Preservation Coalition. doi:10.7207/twr13-02
- lang: en
- type: report
- tier: T2
- copyright: FR (© DPC, A. Ball and University of Bath 2013; all rights reserved, standard copyright notice)
- read-copy: https://www.dpconline.org/docs/dpc-technology-watch-publications/technology-watch-reports-1/896-dpctw13-02-pdf/file (publisher copy; library/preserving-cad_ball_2013.pdf/.txt)
- found: 2026-11-09 snowball from dxf-format-description_loc_2024 (cited source); Crossref DOI lookup
- areas: P0-03, P0-11
- summary: Peer-reviewed technology-watch report on the history, formats and preservation of CAD models.
  Surveys exchange and viewing formats (IGES, STEP incl. LOTAR, VRML/X3D, U3D, PRC/3D PDF, JT, DWG/DXF/DWF), noting which carry B-rep, meshes, levels of detail and PMI (PRC and JT can; U3D is mesh-only until NURBS in edition 4), and that DXF and IGES have no defined conformance levels, so tools tend to implement partial support and silently drop unrecognised data.
  Describes preservation approaches: VDA 4958 (OAIS applied to industrial archives with a "requirements model" of the information needed to specify a product or prove compliance), the KIM project's lightweight formats, FACADE, SHAMAN, emulation.
- concepts: native vs neutral vs lightweight formats, conformance levels, significant properties, requirements model (VDA 4958), OAIS, LOTAR, levels of detail, PMI in PRC and JT
- inputs/outputs: CAD models and drawings → archival or exchange representations
- stated-limitations: 2013 snapshot; DXF specs reported insufficient for full implementation from R13 onwards (citing Eiteljorg et al. 2011).
- follow-up: VDA 4958 (industrial archiving); KIM project (lightweight formats for long-term retention); Eiteljorg et al. 2011 (ADS CAD guide); ISO 14721 (OAIS; likely P0-11)

### en-9300-lotar_asd_2024
- cite: EN 9300 series, Aerospace series — LOTAR — LOng Term Archiving and Retrieval of digital technical product documentation such as 3D, CAD and PDM data (ASD-STAN / CEN; joint with the LOTAR International project). Parts of interest: -001:2024 Structure; -003 Fundamentals and concepts (STN edition 2026-11); -100 Common concepts for CAD 3D mechanical information (STN 2026-07); -110:2018 CAD mechanical 3D explicit geometry; -115 explicit geometry of assemblies; -120:2023 CAD 3D explicit geometry with graphic PMI; -121:2023 semantic representation of CAD 3D explicit geometry with PMI; -125 graphic PMI on assemblies; -200/-210 PDM data (status: current per the Slovak catalogue, 2026-11-09)
- copyright: PW
- scope: Per the Slovak catalogue abstracts: requirements on a digital archive to preserve CAD 3D explicit geometry of single parts without loss relative to the originating CAD system, using an open data format (-110); preservation of PMI presentation and its links to the 3D shape (-120) and of semantic PMI representation and its links to the 3D shape (-121), both building on -110 and on the presentation/representation definitions of -100; -001 sets the structure of the series, which is split into parts so it extends to new archive formats.
- governs: how long-term archived CAD+PMI (typically STEP AP242 with validation properties) must be preserved and verified — relevant where a nominal model is retrieved from an archive for inspection or re-inspection.
- related: iso-10303-242_iso_2025; rp-geometric-validation-properties_caxif_2024 (COPS for LOTAR); rp-pmi-representation-presentation-ap242_caxif_2024; preserving-cad_ball_2013 (LOTAR overview); P0-11 (archival)
- source-of-info: https://normy.normoff.gov.sk/norma/127756/ ; https://normy.normoff.gov.sk/norma/138306/ ; https://normy.normoff.gov.sk/norma/138307/ ; https://normy.normoff.gov.sk/norma/139683/
- purchase: national bodies (STN edition page counts: -110 43 pp., -120 28 pp., -121 20 pp.); price not captured, 2026-11-09

### asme-y14-100_asme_2017
- cite: ASME Y14.100-2017 Engineering Product Definition and Related Documentation Practices (title changed in 2017 from "Engineering Drawing Practices"; status: current per retailer listings checked 2026-11-09; supersedes Y14.100-2013 and earlier editions)
- copyright: PW
- scope: Per retailer catalogue summaries: essential requirements and reference documents for preparing and revising engineering drawings and associated lists (and, from 2017, product definition more broadly), to be used with ASME Y14.24 (types and applications of drawings), Y14.34 (associated lists) and Y14.35 (revision of drawings).
- governs: US practice for the drawing/product-definition package that carries characteristics into inspection (title blocks, notes, revisions, drawing types) — the US counterpart of the ISO 128 / ISO 7200 family.
- related: asme-y14-41_asme_2019; ASME Y14.24, Y14.34, Y14.35, Y14.1 (sheet sizes), Y14.5 (P0-02); iso-128-series_iso_2022; DoD use via MIL-STD-31000B
- source-of-info: https://www.document-center.com/standards/show/ASME-Y14.100 ; https://shop.standards.ie/en-ie/standards/asme-y14-100-2017-138709_saig_asme_asme_297492 (WebSearch summaries; ANSI preview PDF not opened, webstore.ansi.org is a known bot wall and its copyright-notice preview was not needed)
- purchase: ASME and resellers; price not captured, 2026-11-09

### open-standards-flexible-manufacturing-mbe_white_2020
- cite: White, M.; Holterman, E.; Bakker, T.; Maggiano, L. (2020). Open Standards for Flexible Discrete Manufacturing in the Model-Based Enterprise. NIST GCR 20-024. doi:10.6028/NIST.GCR.20-024
- lang: en
- type: report
- tier: T2
- copyright: FR (cooperative-agreement report published by NIST free of charge; non-federal authors, so not assumed PD)
- read-copy: https://nvlpubs.nist.gov/nistpubs/gcr/2020/NIST.GCR.20-024.pdf (library/open-standards-flexible-manufacturing-mbe_white_2020.pdf/.txt); only §§ 1–3 used; the organisation profiles and § 4 (capabilities of named commercial software) were not used (§ 4.3)
- found: 2026-11-09 WebSearch "mapping STEP AP242 PMI to QIF specification NIST Trainer Feeney Hedberg"
- areas: P0-03, P0-05
- summary: Compares STEP AP242, JT (ISO 14306) and QIF 3.0 as open carriers of the product definition into an automated machine–inspect–rework cell that ends in a dimensional report, and states the mix chosen for that cell (AP242 for definition and PMI, QIF plans/resources/rules/results/statistics for metrology, MTConnect for device state).
  Notes for inspection use: JT has a PMI measurement-point entity (ISO 14306 clause 9.2.1.9) storing measurement locations and normals; JT at that time signalled the governing tolerancing standard (ASME Y14.5 vs ISO 1101) only through general notes, so the standard had to be transmitted separately or parsed from notes; CAx-IF external-reference practice then required AP203/AP214 leaf geometry, separating semantic PMI from geometry files.
  Records that a JT Industrial Application Package was specified as DIN SPEC 91383 for royalty-free neutral implementation, and that many JT consumers read the vendor format rather than the ISO edition.
- concepts: flexible manufacturing cell, à-la-carte QIF, AP242 XML business object model (ISO 10303-3001), JT IAP (DIN SPEC 91383), PMI measurement point, tolerancing-standard declaration, external references / leaf nodes, LOTAR
- inputs/outputs: product definition (AP242 / JT / QIF MBD) → CNC and CMM programs → QIF results → disposition (pass, rework, scrap)
- stated-limitations: architecture stated as under construction; JT CAM support limited at the time; statements about software support not confirmed by the authors.
- follow-up: DIN SPEC 91383 (JT IAP); ISO 10303-3001 (AP242 XML); ISO 14306 edition 3 (standard declaration); CCAM companion paper on network communication and semantics

### tolerancing-from-stl-data_leirmo_2020
- cite: Leirmo, T.L.; Semeniuta, O.; Martinsen, K. (2020). Tolerancing from STL data: A Legacy Challenge. Procedia CIRP 92:218-223 (16th CIRP Conference on Computer Aided Tolerancing). doi:10.1016/j.procir.2020.05.180
- lang: en
- type: conference
- tier: T2
- copyright: BW (OL:CC-BY-NC-ND-4.0 per OpenAlex; publisher PDF returned 403; NTNU repository copy (hdl:11250/2680167) now redirects to a script-only NVA page with no reachable file)
- read-copy: none (not read)
- found: 2026-11-09 OpenAlex title_and_abstract.search ("additive manufacturing" AND ("file format" OR "data format") AND (tolerance OR PMI OR GD&T))
- areas: P0-03, P0-02
- summary: Not read. Title and venue indicate it addresses specifying and checking tolerances when only STL (tessellated) nominal data exist — the B1 open question on tolerances for tessellated-only nominals.
- follow-up: manual download candidate; forward citations once read

### geometric-models-standards-am-survey_xiao_2016
- cite: Xiao, J.; Eynard, B.; Anwer, N.; Le Duigou, J.; Durupt, A. (2016). Geometric Models and Standards for Additive Manufacturing: A Preliminary Survey. Virtual Concept Workshop 2016 "Major Trends in Product Design", Milan. hal-01364825
- lang: en
- type: conference
- tier: T3
- copyright: FR (HAL deposit under HAL's standard deposit authorisation, no open licence)
- read-copy: https://hal.science/hal-01364825/document (author deposit; library/geometric-models-standards-am-survey_xiao_2016.pdf/.txt)
- found: 2026-11-09 OpenAlex title_and_abstract.search AM file format + tolerance/PMI/GD&T; HAL API
- areas: P0-03, P0-02
- summary: Short workshop survey comparing STL, AMF and STEP as AM data formats on two criteria — whether they can carry tolerancing and whether they are compatible with PMI.
  Tabulates STL as carrying neither, AMF as partial for tolerancing and not PMI-compatible, and STEP as carrying both; proposes a combined "STEP-AM" exchange concept; links the topic to skin-model shapes for representing geometric deviations on discrete (mesh / point cloud) geometry.
- concepts: STL deficiencies (redundancy, no exact geometry, undefined approximation), AMF, STEP AP242, PMI, skin model (continuous and discrete), STEP-AM
- inputs/outputs: CAD/PMI → AM format; comparison only
- stated-limitations: preliminary survey; no experiments.
- follow-up: Lipman & McFarlane 2015 (Exploring model-based engineering concepts for AM, SFF Symposium); NIST TN 1823 (AM technical workshop summary, 2013); Stroud & Xirouchakis 2000 (STL and extensions); Schleich et al. 2014 (skin model shapes, P0-02/P1)

### mbe-concepts-additive-manufacturing_lipman_2015
- cite: Lipman, R.R.; McFarlane, J.S. (2015). Exploring Model-Based Engineering Concepts for Additive Manufacturing. Proc. 26th Annual International Solid Freeform Fabrication Symposium, Austin TX, pp. 385-400 (NIST pub_id 919076).
- lang: en
- type: conference
- tier: T2
- copyright: PD (NIST authors; US federal work)
- read-copy: https://utw10945.utweb.utexas.edu/sites/default/files/2015/2015-31-Lipman.pdf (symposium proceedings copy; library/mbe-concepts-additive-manufacturing_lipman_2015.pdf/.txt)
- found: 2026-11-09 snowball from geometric-models-standards-am-survey_xiao_2016 (ref [12]); WebSearch for a copy
- areas: P0-03, P0-02, P0-11
- summary: Identifies a disconnection in AM between the process-independent CAD geometry with tolerances (used for inspection) and the tessellated geometry and slices actually printed, giving two parallel geometry representations.
  Compares STL (unstructured facets, repairs needed), AMF (curved triangles, recursive subdivision, materials, metadata including a single tolerance value for the whole part tied to subdivision accuracy; dimensional and geometric tolerances listed only as possible future content), 3MF (mesh, components, materials, metadata, signature; printing-oriented) and STEP AP242 (exact geometry, PMI, several tessellated representations and their associations in one file).
  States that because AP242 triangulated faces can reference exact surfaces, and tolerances attach to exact geometry, tessellated faces can be inspected against the tolerances associated with them; also covers validation properties, LOTAR, STEP-NC (AP238) and AM-specific tolerancing needs (build orientation, layer thickness, scan direction; analogies to ASME Y14.37 ply tables and Y14.8 grain direction; ASME Y14.46 committee formed 2015).
- concepts: eight AM information phases (design, raw tessellation, final tessellation, build file, machine data, printed, finished, validated part), dual geometry representations, curved triangles, recursive subdivision, tessellated face linked to exact surface, validation properties, STEP-NC AP238, ASME Y14.46
- inputs/outputs: CAD + GD&T → tessellated/AM formats → printed part → inspection against design tolerances
- stated-limitations: overview of standards as of 2015; AP242 Ed. 2 AM content was proposed, not published.
- follow-up: ASME Y14.46 (product definition for AM; record status); AP242 Ed. 2 AM build placement; ref [6] (eight phases of AM information, likely Kim et al. NIST); ref [54] (tolerance specification issues for AM); Bonnard et al. on STEP-NC for AM

### asme-y14-46_asme_2022
- cite: ASME Y14.46-2022 Product Definition for Additive Manufacturing (Engineering Product Definition and Related Documentation Practices; issued 8 June 2022; status: current per ASME listing; supersedes the 2017 draft standard for trial use)
- copyright: PW
- scope: Per ASME and reseller summaries: definitions of terms and features unique to AM and recommendations for specifying them uniformly in product definition data and related documents, covering design, manufacturing and quality-engineering detail; references to features, parts and processes are interpreted as AM unless otherwise stated.
  Per ASME's free table of contents: supplemental geometry for AM (coordinate systems, unit vectors for build and gravity direction, build surfaces); geometry, design and process-related characteristics (bounded surface and volume region indicators coupled with feature control frames and profile tolerances, lattice unit cells, material gradients, build direction, nesting in the build volume, free zones, layer thickness, track paths, infill, support-structure exclusion / limiting / required areas, test coupons); product definition data set types (AM design, build, processed and end-product PDDS) with required and optional elements, use of ASME Y14.47 codes and MBD metadata; non-mandatory appendices on AM notes, material transition regions with void and material fraction tolerances, conformance test references and complex geometry.
- governs: how AM-specific characteristics (including tolerances on regions, transitions and lattices) are defined in the input product definition.
- related: asme-y14-41_asme_2019; ASME Y14.47 (model organisation schema); ASME Y14.5 (P0-02); ISO/ASTM 52900 (P0-10); mbe-concepts-additive-manufacturing_lipman_2015 (committee formation 2015)
- source-of-info: https://www.asme.org/codes-standards/find-codes-standards/y14-46-product-definition-additive-manufacturing-(1) (search summary); https://www.asme.org/getmedia/055c1c67-3542-4894-b581-9459000c92e4/Table-of-Contents_Y14-46_2022.pdf (free table of contents, library/asme-y14-46-toc_asme_2022.pdf/.txt)
- purchase: ASME; price not captured, 2026-11-09

### asme-y14-47_asme_2023
- cite: ASME Y14.47-2023 Model Organization Practices (Engineering Product Definition and Related Documentation Practices; published 6 June 2023; status: current; supersedes Y14.47-2019)
- copyright: PW
- scope: Per ASME and reseller summaries: a model organisation framework for model-based definition with requirements and guidelines for CAD users, giving consumers consistent data content and structure; compliant with the annotated model of ASME Y14.41; mechanical items first, intended as a foundation for any discipline. ASME Y14.46-2022 (TOC) uses Y14.47 codes to state the level of content in a data set type.
- governs: how an MBD dataset is organised (model groups, views, data-set content levels) — where an automated reader finds the characteristics.
- related: asme-y14-41_asme_2019; asme-y14-46_asme_2022; MIL-STD-31000B (model organisation appendix, per testing-digital-thread_hedberg_2016); ASME Y14.41.1 (status not found)
- source-of-info: https://www.asme.org/codes-standards/find-codes-standards/model-organization-practices ; https://www.document-center.com/standards/show/ASME-Y14.47 (WebSearch summaries, 2026-11-09)
- purchase: ASME; price not captured, 2026-11-09

### parsing-engineering-drawings-donut_khan_2025
- cite: Khan, M.T.; Yong, Z.; Chen, L.; Tan, J.M.; Feng, W.; Moon, S.K. (2025). Automated Parsing of Engineering Drawings for Structured Information Extraction Using a Fine-tuned Document Understanding Transformer. arXiv:2505.01530v3 (accepted at IEEE IEEM 2025).
- lang: en
- type: preprint
- tier: T3
- copyright: OL:CC-BY-4.0
- read-copy: https://arxiv.org/pdf/2505.01530v3 (preprint; library/parsing-engineering-drawings-donut_khan_2025.pdf/.txt)
- found: 2026-11-09 digest lead (seed: arXiv 2505.01530); arXiv API
- areas: P0-03, P1-20
- summary: Raster 2D drawings → oriented-bounding-box detection of nine annotation categories → OCR-free transformer parsing of each crop into structured JSON.
  For P0-03 the category scheme is the input-side point: GD&T frames, general tolerances, measures (dimensions), materials, notes, radii, surface roughness, threads and title blocks — the classes of characteristic-bearing content a drawing input carries.
- concepts: 2D engineering drawing parsing, oriented bounding box (YOLOv11-obb), Donut (document understanding transformer), structured JSON output, hallucination rate, semi-automated labelling
- inputs/outputs: raster drawing images → per-annotation JSON records
- materials/conditions: 1,367 drawings from public sources; 11,469 patches, 1,000 manually labelled and augmented to 6,000
- reported-results: as stated, single model across categories outperformed per-category models; precision 94.77 % for GD&T, recall 100 % for most categories, F1 97.3 %, hallucination 5.23 %.
- stated-limitations: in-house dataset; more drawing types and annotation styles needed.
- training-data: in-house annotated patches with JSON ground truth (not stated as released).
- implementations-mentioned: YOLOv11, Donut, CVAT, PyTorch; tesseract cited as baseline OCR
- follow-up: Khan et al. earlier fine-tuned OCR for GD&T (ref [5]); P1-20 for algorithm coverage

### dimension-requirements-drawings-qc_scheibel_2021
- cite: Scheibel, B.; Mangler, J.; Rinderle-Ma, S. (2021). Extraction of dimension requirements from engineering drawings for supporting quality control in production processes. Computers in Industry 129:103442. doi:10.1016/j.compind.2021.103442
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://mediatum.ub.tum.de/download/1624520/1624520.pdf (publisher version deposited at TUM; library/dimension-requirements-drawings-qc_scheibel_2021.pdf/.txt)
- found: 2026-11-09 snowball from ocr-engineering-drawings-quality-control_villenatoro_2023 follow-up; OpenAlex title search
- areas: P0-03, P1-20
- summary: DigiEDraw extracts dimension sets (nominal, tolerances) and referenced standards from digital (vector) PDF drawings by converting PDF to positioned text elements and grouping them with density-based clustering (DBSCAN, epsilon tuned iteratively), then presents them in a UI where measured values are entered against each extracted dimension.
  Input-side points: drawings arrive as raster images (TIFF, PNG, JPEG), CAD formats (DXF, DWG, IGES, STEP) or vector formats (PDF, SVG); the authors state that drawings, not CAD models, usually remain the contractual and quality-control reference because tolerances and applicable standards are added there; references to standards are pulled by regular expressions.
- concepts: engineering drawing (ED) as contractual reference, digital vs scanned PDF, dimension set, DBSCAN clustering, standards references in title block/notes, drawing quality prerequisites
- inputs/outputs: digital PDF drawing → dimension sets and standards references → measurement entry and storage
- materials/conditions: seven real drawings from a production setting
- reported-results: as stated, recall 0.82–0.93 and precision 0.58–0.88 per drawing (Table 2); overall recall over 88 %.
- stated-limitations: works best when drawings follow ISO spacing rules, portrait/landscape layout, horizontal or vertical text and standard fonts; diagonal text and overlaps degrade results.
- implementations-mentioned: https://github.com/DigiEDraw/extraction, https://github.com/DigiEDraw/ui (licence not checked); pdftotext used for PDF parsing
- follow-up: Henderson 2014 (250 million drawings per year); Labisch & Weber 2008 (drawings as contractual basis); P1-20 for clustering-based extraction

### qif-end-to-end-demo-imts_huang_2016
- cite: Huang, H.-M.; Michaloski, J.; Campbell, D.; Stone, R.; Kramer, T.; Brown, C.; Brown, R.; Tatarliev, G. (2016). End-to-end Demonstration of the Quality Information Framework (QIF) Standard at the International Manufacturing Technology Show (IMTS) 2014. NISTIR 8102. doi:10.6028/NIST.IR.8102
- lang: en
- type: report
- tier: T2
- copyright: FR (NIST report with non-federal co-authors; published free of charge)
- read-copy: https://nvlpubs.nist.gov/nistpubs/ir/2016/NIST.IR.8102.pdf (library/qif-end-to-end-demo-imts_huang_2016.pdf/.txt); product-specific passages not recorded
- found: 2026-11-09 snowball from linking-design-tolerancing-metrology_morse_2016 follow-up
- areas: P0-03, P0-05, P0-01
- summary: Describes a QIF 2.0 chain demonstrated with several independent tools: CAD MBD → QIF MBD → semantic tolerance-definition check → QIF Plan (inspection scope) → DMIS execution → QIF Results → QIF Statistics.
  Input-side points: the plan's list of characteristics needing verification is called the Bill of Characteristics (BoC) and carries human-readable designators, universally unique ids, traceability to part features, datums, datum reference frames, tolerances and other product information; a tolerance-definition correctness check precedes plan creation; QIF identifiers are file-local ids plus QIF Persistent Identifiers (QPIds) across files.
  Traceability items listed: originating CAD system, designer and version; organisation, order number and assembly path; inspection scope (detail or assembly, as in AS9102A FAI); inspection mode (100 %, full/fail, partial/fail, or APQP/KPC/PPAP practice); the adopted tolerancing standard (e.g. ASME Y14.5); security classification.
  Notes earlier quality-data standards with low uptake (DML, QMD, AP219) and that 2D drawings still dominate as contract documents.
- concepts: Silos of Quality, Bill of Characteristics (BoC), QIF MBD / Plan / Resources / Rules / Results / Statistics, QPId, inspection scope and mode, adopted standard declaration, semantic tolerance check
- inputs/outputs: annotated CAD (MBD) → QIF MBD → QIF Plan (BoC) → DMIS → QIF Results/Statistics
- stated-limitations: QIF 2.0 had no execution component (DMIS used); QIF in an adoption stage; QIF 2.1 adding LOTAR requirements.
- follow-up: AIAG D-23-2009 (DML v3); ISO 10303-219 (held by P0-05); QIF 2.0 MBD section 7.4 (AsmPath); AS9102A (P0-01)

### gdt-conformance-testing-strategy_frechette_2013
- cite: Frechette, S.P.; Jones, A.T.; Fischer, B.R. (2013). Strategy for Testing Conformance to Geometric Dimensioning & Tolerancing Standards. Procedia CIRP 10:211-215 (12th CIRP Conference on Computer Aided Tolerancing, 2012). doi:10.1016/j.procir.2013.08.033
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND (publisher version per OpenAlex); copy read is the NIST author manuscript (pub_id 911123)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=911123 (AAM; library/gdt-conformance-testing-strategy_frechette_2013.pdf/.txt)
- found: 2026-11-09 snowball from step-tolerancing-portrait_feeney_2015 follow-up; OpenAlex title search
- areas: P0-03, P0-06
- summary: Lays out the strategy behind the NIST PMI test system: atomic test cases derived from formalised requirements of ASME Y14.41-2003 (with Y14.5-2009, Y14.6-2001), five GD&T concept categories (directly toleranced dimensions and symbols, basic and reference dimensions, geometric tolerances, datum features and targets, dimensioning and tolerancing constructs), and a three-step test (construct in the system under test, native round trip for presentation, export to neutral format and compare representation against a validated reference instance, or interrogate via API).
  States that falsification testing can only show non-conformance; that no uniform requirement set existed to test software against ISO 1101 / ISO TC 213 or ASME Y14.5; that GD&T standards still rely heavily on presentation to convey meaning; and that engineering software is a recognised contributor to uncertainty of measured characteristics.
- concepts: conformance testing, test assertion / atomic test case, coverage problem, falsification testing, derivative model equivalence, representation vs presentation, design-activity vs model/viewer requirements (Y14.41)
- inputs/outputs: GD&T standard requirements → test cases (native + STEP) → conformance verdicts per implementation
- stated-limitations: strategy paper; output-translator errors can confound neutral-format representation tests.
- follow-up: NAS 9300 P120 (AIA, 2010; LOTAR PMI); ISO/IEC Guide 2 (conformance); quintana_2012 (doi:10.1016/j.compind.2011.10.003); pmi-cad-models-verification-guide_lipman_2017 (the resulting test system)

### design-manufacturing-inspection-data-assembly_hedberg_2019
- cite: Hedberg, T.D.; Sharp, M.E.; Maw, T.M.M.; Rahman, M.M.; Jadhav, S.; Whicker, J.J.; Barnard Feeney, A.; Helu, M. (2019). Design, Manufacturing, and Inspection Data for a Three-Component Assembly. J. Res. Natl. Inst. Stand. Technol. 124:124004. doi:10.6028/jres.124.004 (data doi:10.18434/T4/1503154)
- lang: en
- type: journal
- tier: T1
- copyright: FR (JRES open article; NIST and non-federal (MTC) co-authors, so PD not assumed; dataset under the NIST licensing statement, data dictionaries under the MTConnect and QIF terms)
- read-copy: https://nvlpubs.nist.gov/nistpubs/jres/124/jres.124.004.pdf (library/design-manufacturing-inspection-data-assembly_hedberg_2019.pdf/.txt); dataset itself not downloaded
- found: 2026-11-09 lead from P0-01 (coordinator message)
- areas: P0-03, P0-05, P0-01
- summary: Data paper for a public technical data package of a three-part assembly made in a NIST–MTC model-based enterprise exercise: an annotated CAD product definition per ASME Y14.41-2012 (native format of one commercial CAD system), ISO 6983 NC programs, MTConnect machine data (raw, cleaned, split per operation and per part), and QIF 2.1 inspection results for first article inspection and for incoming inspection, 20 instances per part.
  For P0-03 it is a public example of an MBD input paired with the QIF inspection outputs derived from it; requirements-design-manufacturing-inspection_hedberg_2022 reports the experiment built on it.
- concepts: technical data package, MBD per ASME Y14.41, QIF 2.1 FAIR and incoming-inspection results, MTConnect, SMS Test Bed, digital thread
- inputs/outputs: annotated CAD → NC code → machining data → QIF results (FAI and receiving inspection)
- stated-limitations: CAD definition only in one vendor's native format per the directory listing (neutral exports not listed).
- implementations-mentioned: dataset at https://smstestbed.nist.gov/tdp/mtc
- follow-up: requirements-design-manufacturing-inspection_hedberg_2022; NIST SMS Test Bed TDP repository (other public MBD test parts); P0-05 for the QIF results side

### semantic-gdt-step-ap242-robotic_mohammed_2023
- cite: Mohammed, S.K.; Arbo, M.H.; Tingelstad, L. (2024). Using semantic Geometric Dimensioning and Tolerancing (GD&T) information from STEP AP242 neutral exchange files for robotic applications. Int. J. Interact. Des. Manuf. (IJIDeM) 18:6587-6603 (online 2023). doi:10.1007/s12008-023-01242-7
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://link.springer.com/content/pdf/10.1007/s12008-023-01242-7.pdf (publisher version; library/semantic-gdt-step-ap242-robotic_mohammed_2023.pdf/.txt)
- found: 2026-11-09 OpenAlex forward citations of testing-gdt-implementations-cad_lipman_2020
- areas: P0-03, P0-02
- summary: Two ways to put semantic GD&T into AP242 Ed. 2 files and read it back for automation: (1) a single structured Unicode string per annotation (prefix code for annotation type, GD&T symbols as Unicode code points between \X2\ and \X0\ escapes, custom four-letter codes for modifiers and abbreviations, separators between values and regions) stored as a text literal and linked to the part feature through a shape representation, following the CAx-IF PMI Unicode String RP but splitting every value; (2) the standard AP242 tolerance entities per the CAx-IF PMI RP (representation only).
  Lists seven combinations in which dimensions, feature control frames and datum callouts occur on a model, and states that most CAD systems tested in lipman_2020 lost semantics on AP242 export, needing third-party converters; gives extraction flowcharts and uses the values for worst-case mating-feature bounds in robotic assembly and welding.
- concepts: semantic PMI in AP242 Ed. 2, PMI Unicode string, TEXT_LITERAL, SHAPE_REPRESENTATION association, application modules (e.g. Part 47 shape tolerance schemas), JSDAI, dimension/FCF/datum combinations, flag notes
- inputs/outputs: CAD with GD&T → AP242 file (Unicode string or standard entities) → parsed tolerances → robot program parameters
- stated-limitations: the Unicode-string method is a custom extension of the CAx-IF practice; standard-entity route needs more steps to parse.
- implementations-mentioned: JSDAI (Java SDAI API) used to edit STEP files
- follow-up: CAx-IF "PMI Unicode String Specification Examples and Mapping Strategies" RP (v1.0, listed on mbx-if.org); Mohammed et al. earlier paper (ref [31]); Urbas, Vrabič, Vukašinović on displaying PMI (ref [35])

### pmi-semantic-representation-errors-ontology_chen_2024
- cite: Chen, Y.; Bai, B.; Gan, Y.; Wang, H.; Lin, X.; Chen, Y. (2024). Ontology-based methodology for the intelligent detection of product manufacturing information semantic representation errors in the model-based definition. J. Adv. Mech. Des. Syst. Manuf. (JAMDSM) 18(5):24-00074. doi:10.1299/jamdsm.2024jamdsm0065
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://www.jstage.jst.go.jp/article/jamdsm/18/5/18_2024jamdsm0065/_pdf (publisher version; library/pmi-semantic-representation-errors-ontology_chen_2024.pdf/.txt)
- found: 2026-11-09 OpenAlex forward citations of testing-gdt-implementations-cad_lipman_2020
- areas: P0-03, P0-02
- summary: Classifies semantic representation errors (SREs) in the PMI of an MBD model — errors that may show no visual difference but break machine interpretation — into four aspects and detects them with OWL classes plus SWRL rules over PMI extracted from the CAD model.
  Associated-object errors: a linear size attached to points or edges instead of two proper geometric elements; a tolerance attached to an inappropriate measured element; a datum feature symbol attached to an edge where a surface is required. Structural-integrity errors: missing (incomplete dimension chain), repeated or redundant dimensions. Parameter errors: misuse of modifiers and inconsistent values among tolerances on the same element (e.g. orientation value must exceed form value; line-element form below surface-element form; circular runout below total runout; line profile below surface profile). Symbol errors are a fourth class.
- concepts: semantic representation error (SRE), associated object, structural integrity, parameter and symbol errors, tolerance hierarchy rules, 3DPMIOnto, OWL, SWRL, MBD model quality
- inputs/outputs: MBD model PMI (extracted through a CAD API) → ontology instances → rule inference → list of errors fed back to the designer
- materials/conditions: prototype with two case studies; PMI extraction used a commercial CAD system's API (fact only)
- stated-limitations: covers GD&T, datum and roughness annotations; error types defined with experts.
- follow-up: Chen et al. 2023 (associated-object SRE types in 3D dimension annotation); González-Lluch et al. 2017 and Contero et al. 2002 (CAD model quality); Nzetchou et al. 2022; Asano et al. 2022

### rp-pmi-unicode-strings_caxif_2023
- cite: CAx Implementor Forum (CAx-IF) (2023). Recommended Practices for PMI Unicode String Specifications. Version 1.0, 25 April 2023 (successor of Revision J, developed at the request of LOTAR International 2009, released 2011). 34 pp.
- lang: en
- type: standard
- tier: T2
- copyright: FR (copyright line only)
- read-copy: https://www.mbx-if.org/home/wp-content/uploads/2024/05/rec_prac_unicode_strings_v1_20230425.pdf (library/rp-pmi-unicode-strings_caxif_2023.pdf/.txt)
- found: 2026-11-09 snowball from semantic-gdt-step-ap242-robotic_mohammed_2023 (ref [53]) and the CAx-IF RP list
- areas: P0-03, P0-02, P0-11
- summary: Rules for writing GD&T, surface-texture and weld annotations as structured Unicode strings when translating PMI into STEP: keywords naming the annotation type (e.g. DIM, FCF, DTM, TGT, all-around AAS, all-over AOS, threads, standard holes, spotface, SRF, WLD), Unicode code points for characteristic symbols, delimiters for compartments (\w), grouping (\u), stacked text (\n), concatenation (\x) and fractions (\v), and conventions for bracketed, parenthesised and enclosed characters.
  References ASME Y14.5-2018, Y14.36-2018, ISO 1101:2017, ISO 14405-3:2016 and ISO 2553:2019.
  States that graphical and semantic representation of GD&T is out of its scope — the string is a structured text form of the annotation, distinct from AP242 semantic entities.
- concepts: PMI Unicode string, keyword, compartment, delimiter, four-letter symbol codes, LOTAR origin
- inputs/outputs: CAD annotation → Unicode string in STEP (text) → parser on the receiving side
- stated-limitations: not an exhaustive example list; not semantic representation.
- follow-up: Revision J (2011) examples; semantic-gdt-step-ap242-robotic_mohammed_2023 (extends it with per-value separators)

### raster-drawing-digitisation-legacy-parts_maupou_2024
- cite: Maupou, C.; Yang, Y.; Fodop, G.; Qie, Y.; Migliorini, C.; Mehdi-Souzani, C.; Anwer, N. (2024). Automatic raster engineering drawing digitisation for legacy parts towards advanced manufacturing. Procedia CIRP 129:234-239 (18th CIRP Conference on Computer Aided Tolerancing). doi:10.1016/j.procir.2024.10.041
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://hal.science/hal-04842487/document (publisher version deposited on HAL; library/raster-drawing-digitisation-legacy-parts_maupou_2024.pdf/.txt)
- found: 2026-11-09 OpenAlex forward citations of ocr-engineering-drawings-quality-control_villenatoro_2023 (also a seed lead)
- areas: P0-03, P1-20
- summary: Four-stage pipeline for raster mechanical drawings of legacy parts: preprocessing and view detection, object recognition (title/information blocks, views, dimensions, GD&T callouts), dimension-set identification (line pool from a probabilistic Hough transform), and GD&T symbol classification.
  Input-side facts: legacy drawings are often exchanged as raster images or raster PDFs, unlike current CAD-exported vector drawings; the authors' industrial dataset of 217 drawings was 81 % CAD-produced and 19 % hand-drawn, with 52 % scanned documents.
- concepts: raster vs vector drawing input, legacy part, view detection, dimension set, GD&T callout classification, object detection
- inputs/outputs: raster drawing → extracted blocks, views, dimensions and GD&T
- materials/conditions: 217 industrial drawings (80/10/10 split)
- reported-results: as stated, complete dimension-set identification succeeded in 67 % of cases over the dataset; object-recognition mAP values reported per class (e.g. arrowhead 0.902).
- stated-limitations: Hough-based line pool sensitive to inter-drawing variation; more object classes (e.g. surface texture) needed.
- follow-up: vectorisation-based line pools (future work); P1-20 for algorithms

### drawing-ambiguities-reverse-engineering_company_2024
- cite: Company, P.; Plumed, R.; González-Lluch, C.; Contero, M.; Camba, J.D. (2024). A strategy to classify and resolve ambiguities when reverse engineering drawings to CAD models. Cogent Engineering 12(1). doi:10.1080/23311916.2024.2438810
- lang: en
- type: journal
- tier: T1
- copyright: BW (OL:CC-BY-4.0 per OpenAlex; publisher PDF behind a bot challenge; RiuNet repository record hdl:10251/220679 showed no reachable file)
- read-copy: none (not read)
- found: 2026-11-09 OpenAlex forward citations of ocr-engineering-drawings-quality-control_villenatoro_2023
- areas: P0-03
- summary: Not read. Title indicates a classification of ambiguities met when interpreting 2D drawings into CAD models — relevant to drawings as a characteristic input source.
- follow-up: manual download candidate

### gdt-pmi-mapping-step-stl_hallmann_2019
- cite: Hallmann, M.; Goetz, S.; Schleich, B. (2019). Mapping of GD&T information and PMI between 3D product models in the STEP and STL format. Computer-Aided Design 115:293-306. doi:10.1016/j.cad.2019.06.006
- lang: en
- type: journal
- tier: T1
- copyright: PW (no open-access location in OpenAlex; FAU CRIS record has metadata only)
- read-copy: none (not read)
- found: 2026-11-09 OpenAlex title_and_abstract.search "product manufacturing information" AND (inspection OR CMM OR metrology); WebSearch for a copy
- areas: P0-03, P0-02, P1-21
- summary: Not read. Per the British Library catalogue summary: an automatic method to map PMI/GD&T from STEP models onto STL (tessellated) models of the same part, including a feature-recognition method for tessellated surface models — directly on the B1 question of how tolerances attach to tessellated nominals.
- follow-up: manual purchase/download candidate; forward citations

### pmi-product-data-quality-3da-verification_kono_2025
- cite: Kono, A.; Tanaka, F.; Onosato, M. (2025–2026). 3DAモデルにおける国際標準に基づいた製品製造情報に関する製品データ品質の検証（第1報–第3報）. Proc. JSPE Semestrial Meeting 2025S:723–724 (doi:10.11522/pscjspe.2025S.0_723); 2025A:412–413 (doi:10.11522/pscjspe.2025A.0_412); 2026S:784–785 (doi:10.11522/pscjspe.2026S.0_784)
- title-orig: 3DAモデルにおける国際標準に基づいた製品製造情報に関する製品データ品質の検証（第1報 幾何公差のセマンティック表現に関する検証; 第2報 データムを含む幾何公差のセマンティック表現に関する検証; 第3報 修飾記号をもつ幾何公差のセマンティック表現に関する検証）
- title-en: Verification of product data quality for PMI in 3D annotated models based on international standards (1st report: semantic representation of geometric tolerances; 2nd: geometric tolerances with datums; 3rd: geometric tolerances with modifiers)
- lang: ja
- type: conference
- tier: T3 (two-page meeting abstracts)
- copyright: FR (© JSPE; J-STAGE free access)
- read-copy: J-STAGE article abstract pages (https://www.jstage.jst.go.jp/article/pscjspe/2025S/0/2025S_723/_article/-char/ja/ and the 2025A_412, 2026S_784 pages); PDFs not fetched (J-STAGE robots.txt disallows /*_pdf for generic agents)
- found: 2026-11-10 J-STAGE API "製品製造情報"
- areas: P0-03, P0-02
- summary: A three-report series from a university group on checking the product data quality (PDQ) of semantic PMI in exchanged STEP files of 3D annotated (3DA) models.
  The stated problem is that exchanged STEP data may lack the semantic information even when the PMI looks present, so quality is not assured; the group builds a system that verifies the data and displays the defective locations.
  Report 1 covers semantic representation of geometric tolerances, report 2 tolerances referring to datums, report 3 tolerances with modifiers.
- concepts: 3DAモデル (3D annotated model), 製品製造情報 PMI, セマンティック表現 (semantic representation), 製品データ品質 PDQ (product data quality), データム (datum), 修飾記号 (modifier symbols), STEP
- inputs/outputs: STEP file of a 3DA model → verification results with defect locations shown on the model
- stated-limitations: abstracts only; checks listed per report scope (tolerances, datums, modifiers)
- follow-up: tanaka_2019 (isciesci.63.5_182, same group, standards for smart machining); graphic-to-semantic-pmi-generation_murakami_2026

### graphic-to-semantic-pmi-generation_murakami_2026
- cite: Murakami, K.; Tanaka, F.; Onosato, M. (2026). モデルベース定義のためのグラフィックPMI国際標準データからセマンティックPMI情報の生成. Proc. JSPE Spring Meeting 2026S:788–789. doi:10.11522/pscjspe.2026S.0_788
- title-orig: モデルベース定義のためのグラフィックPMI国際標準データからセマンティックPMI情報の生成
- title-en: Generating semantic PMI information from graphic PMI international-standard data for model-based definition
- lang: ja
- type: conference
- tier: T3
- copyright: FR (© JSPE)
- read-copy: https://www.jstage.jst.go.jp/article/pscjspe/2026S/0/2026S_788/_article/-char/ja/ (abstract page)
- found: 2026-11-10 J-STAGE API "製品製造情報"
- areas: P0-03, P1-20
- summary: Notes that semantic PMI is easily lost during data exchange, leaving only graphic (presentation) PMI.
  Builds a system that recognises standard-conformant graphic PMI in exchanged data and generates semantic PMI from it; the talk presents the recognition step that extracts the information needed for the generation.
- concepts: グラフィックPMI (graphic / presentation PMI), セマンティックPMI (semantic PMI), モデルベース定義 (MBD), PMI recognition, presentation-to-semantic recovery
- inputs/outputs: standard data with polyline/graphic PMI → recognised annotation content → semantic PMI
- stated-limitations: abstract only; method details not given
- follow-up: pmi-product-data-quality-3da-verification_kono_2025

### mbd-3d-model-deformation-validation_fujitani_2010
- cite: Fujitani, T.; Gordon, J.; Uchida, T. (2010). 三次元図面(MBD)による設計情報の伝達・管理における3Dモデルデータ変形問題と変形・無変形の検証技術. Proc. JSME Annual Meeting 2010(7):333–334, J1201-2-4. doi:10.1299/jsmemecjo.2010.7.0_333
- title-orig: 三次元図面(MBD)による設計情報の伝達・管理における3Dモデルデータ変形問題と変形・無変形の検証技術
- title-en: The deforming problem of 3D model data in an MBD world and validation technology for deformation / non-deformation
- lang: ja (English abstract)
- type: conference
- tier: T3
- copyright: FR (© JSME)
- read-copy: https://www.jstage.jst.go.jp/article/jsmemecjo/2010.7/0/2010.7_333/_article/-char/ja/ (abstract page only)
- found: 2026-11-10 J-STAGE API "3D図面"
- areas: P0-03, P0-11
- summary: States that when the 3D model is the authority (MBD) in PDM/PLM workflows, the geometry can deform during translation, archiving and CAD-system upgrades,
  and that the US aviation regulator asks industry to define a check process against this. Reports examples from the USA and Japan and an analysis of causes.
  The authors' own validation tool is not described here (§ 4.3: tool internals not recorded).
- concepts: 三次元図面 (3D drawing), MBD, authority data, model deformation (モデル変形), translation / archive / CAD upgrade, validation (検証)
- inputs/outputs: authority 3D model before and after a translation/archive/upgrade → deformation / no-deformation finding
- stated-limitations: two-page abstract
- follow-up: rp-geometric-validation-properties_caxif_2024; en-9300-lotar_asd_2024

### cad-requirements-guideline-v4_jama_2026
- cite: JAMA/JAPIA (2026). JAMA/JAPIA CAD機能要求ガイドライン for 3D Annotated Model, JAMAEIC061 V4.0 (January 2026; V1.0 2009, V2.0 2021, V3.0 2024). Japan Automobile Manufacturers Association / Japan Auto Parts Industries Association, DE subcommittee, DE data-distribution reform task. 146 pp.
- title-orig: JAMA/JAPIA CAD機能要求ガイドライン for 3D Annotated Model
- title-en: JAMA/JAPIA CAD function requirements guideline for the 3D annotated model
- lang: ja
- type: report (industry-association guideline)
- tier: T2
- copyright: FR (© JAMA; standard trademark sentence only, no use restriction)
- read-copy: https://www.jama.or.jp/operation/it/dg_egr/docs/02_3d_drawing/CAD_Requirements_Guideline_V4.pdf (library/cad-requirements-guideline-v4_jama_2026.pdf/.txt)
- found: 2026-11-10 WebSearch "JAMA 3D図面標準化 ガイドライン DTPD 日本自動車工業会 3DA モデル"
- areas: P0-03, P0-02
- summary: Japanese automotive (OEM and supplier) requirements on what CAD systems must support so that a 3D annotated (3DA) model can be the product definition; each requirement cites the JIS B 0060 clause it serves, with requirement text, notes and a use case.
  Lineage stated: JAMA/JAPIA 3D drawing guidelines 2004 and 2007, SASIG 3D Annotated Model Standard 2008, this guideline 2009; revised after JIS B 0060 parts 1–10 (DTPD) were issued.
  Chapters: model management information and product characteristics; views; design-model representation; annotations; dimensions and tolerances; geometric tolerances; assemblies; design change and drawing check; data use.
  Input-relevant requirements include: listing all size and geometric tolerances; linking dimensions to feature control frames; general dimensional-tolerance class setting; indirect (attribute) vs direct indication of tolerances; datum targets, datums on cylinders/cones, composite position, projected tolerance;
  "virtual elements" (intersection line of two planes, intersection point of three planes) used as annotation targets, whose links to the source geometry must be readable by external systems such as measurement software; marking design-change locations; representations of moved, deformed and unfolded part states.
- concepts: 3DAモデル (3D annotated model), モデル管理情報 (model management information: part number, change history, parts list, title block, plus whole-product characteristics such as material and general geometrical tolerance), 製品特性 (product characteristics), 表示要求事項 / 非表示要求事項 (displayed requirements = annotation / non-displayed requirements = attributes), 要求事項配置面 (annotation plane), 補足幾何形状 (supplementary geometry), 要素間連携 (element-to-element association, cross-highlighting), 仮想要素 (virtual elements), 普通寸法公差 (general dimensional tolerance), R/L図・多品一葉 (left/right and multi-variant parts in one model)
- inputs/outputs: requirements on CAD authoring and on exchanged 3DA content (what a receiving system may expect to find)
- stated-limitations: aimed at design-stage CAD functions; downstream (manufacturing, quality) requirements named as future work; figures are examples and do not identify software.
- implementations-mentioned: none (vendor observers listed as participants only)
- follow-up: JAMA/JAPIA 3DAモデルガイドライン (2021/2022); JAMA 組立3DAモデルCAD/PDM機能ガイドライン; JIS B 0060-1…-10 (jis-b-0060-dtpd_jsa_2015 lead); SASIG 3DAMS V1 (2008); reference-data-manual-instrument-panel_jama_2026

### reference-data-manual-instrument-panel_jama_2026
- cite: JAMA (2026). お手本データの解説 — インストルメントパネル (Reference Data Manual, Instrument Panel), 31 March 2026. JAMA ICT committee, DE subcommittee, DE data-distribution reform task, 3D drawing issues team. 118 pp. (slide format)
- title-orig: お手本データの解説
- title-en: Explanation of the model (exemplar) 3D-drawing data — instrument panel
- lang: ja
- type: report (industry-association guide accompanying public sample data)
- tier: T2
- copyright: FR (© JAMA; terms forbid republishing or distributing the data and document unchanged or with trivial changes; no use or AI restriction; disclaimer)
- read-copy: https://www.jama.or.jp/operation/it/dg_egr/docs/02_3d_drawing/Reference_Data_Manual_Instrument_Panel.pdf (library/reference-data-manual-instrument-panel_jama_2026.pdf/.txt)
- found: 2026-11-10 WebSearch (same query as cad-requirements-guideline-v4_jama_2026)
- areas: P0-03, P0-02, P0-15
- summary: Describes publicly offered "exemplar" 3D-drawing (3DA) datasets made by Japanese OEMs and suppliers: seven parts published July 2024, then a large moulded instrument panel; stated use is as a reference for authoring and as test data for translation and exchange verification, including outside the automotive industry and outside Japan.
  Records the team's authoring policy: dimensions without tolerances are not annotated because the CAD geometry itself is the theoretically exact definition (TED) and can be measured; section views and saved views were dropped for this model; design instructions moved into the model tree and properties to avoid the "hedgehog" problem (annotation overload).
  Also covers model management information (an attached spreadsheet), GD&T and datum setting on a flexible plastic part, and open issues.
- concepts: お手本データ (exemplar / reference data), ハリネズミ問題 (hedgehog problem: annotation clutter), CAD as TED, 構成ツリー・プロパティ (model tree / properties as carriers of requirements), ±公差指示 simplification (ISO 129, JIS Z 8317-1), 樹脂部品のたわみ (compliance of plastic parts)
- inputs/outputs: native/neutral 3DA models (dataset) + this explanation
- materials/conditions: automotive moulded plastic instrument panel; earlier seven-part set
- stated-limitations: open issues listed in chapter 6; authoring effort higher than 2D drawings
- implementations-mentioned: dataset obtained from the JAMA "3D drawing standardisation" page after an anonymous questionnaire (not downloaded in this pass)
- follow-up: https://www.jama.or.jp/operation/it/dg_egr/3d_drawing.html (dataset page; questionnaire gate)

### jis-b0060-dtpd-development_jama_2020
- cite: Sarakai, S. (JAMA 3D-drawing JIS task) (2020). JIS DTPDに準じたJAMA 組立3DAモデル CAD/PDM機能ガイドラインの紹介. JAMA Electronic Information Forum 2020, 13 Feb 2020 (slides, 25 pp.)
- title-orig: JIS DTPDに準じたJAMA 組立3DAモデル CAD/PDM機能ガイドラインの紹介
- title-en: Introduction of the JAMA assembly-3DA-model CAD/PDM function guideline in line with JIS DTPD
- lang: ja
- type: report (slides)
- tier: T3
- copyright: FR (© JAMA, copyright line only)
- read-copy: https://www.jama.or.jp/operation/it/event/jdf2020/report/pdf/jdf2020_pm_B_08.pdf (library/jis-b0060-dtpd-development_jama_2020.pdf/.txt)
- found: 2026-11-10 WebSearch (same query as cad-requirements-guideline-v4_jama_2026)
- areas: P0-03, P0-02
- summary: History and status of Japanese 3D-drawing standardisation: JAMA started in 2003; combined 3D+2D drawing guideline 2004; 3DA model guideline 2008 (with SASIG); JIS B 0060 (DTPD) parts 1–2 issued 2015, 3–4 in 2017, 5–7 planned FY2019, 8–10 FY2020.
  Gives the part list: 1 general, 2 vocabulary, 3 design-model representation, 4 dimensions and tolerances, 5 geometric tolerances, 6 welding, 7 surface texture, 8 non-displayed requirements (attributes), 9 general matters and management information, 10 assembly 3DA models; and which parts were being fed into the ISO 16792 revision (2, 3, 6, 7) or proposed to ISO TC 10 WG19 / TC 213.
  Examples of 3D-specific practice: non-displayed (attribute) tables of hole coordinates, size and position tolerance instead of TED annotations; explicit radius-origin coordinates; title block, parts list and notes managed as separate data items in assembly models.
- concepts: DTPD (デジタル製品技術文書情報), 3DAモデル, 組立3DAモデル, 非表示要求事項 (attribute-based requirements), TED記入不要 (no TED annotation needed), 同一性検証ツール (identity-verification tools for translated data, JAMA task)
- inputs/outputs: standards landscape (no data)
- stated-limitations: status as of January 2020
- follow-up: JIS B 0060 parts 1–10 (catalogue check); ISO 16792:2021 (iso-16792_iso_2021); JAMA assembly 3DA model CAD/PDM function guideline

### jis-b0060-dtpd-series_jsa_2015
- cite: JIS B 0060-1…-10 デジタル製品技術文書情報 (Digital technical product documentation, DTPD), Japanese Standards Association / JISC. Parts 1–2 established October 2015; parts 3–4 2017 (per JAMA slides); part 8 (indication of attributes for 3D annotated models) March 2021; part 9 (general matters for DTPD and 3DA models) 22 March 2021; part 10 (assembly 3DA models) planned FY2020, status not confirmed (status: current per catalogue listings; JSA webdesk in maintenance)
- title-orig: デジタル製品技術文書情報 — 第1部：総則; 第2部：用語; 第3部：3DAモデルにおける設計モデルの表し方; 第4部：3DAモデルにおける表示要求事項の指示方法—寸法及び公差; 第5部：3DAモデルにおける幾何公差の指示方法; 第6部：溶接; 第7部：表面性状; 第8部：3DAモデルにおける非表示要求事項の指示方法; 第9部：DTPD及び3DAモデルにおける一般事項; 第10部：組立3DAモデルの表し方
- copyright: PW
- scope: Japanese national standard series for 3D annotated models as product definition: how the design model, displayed requirements (dimensions, tolerances, GD&T, welding, surface texture) and non-displayed requirements (attributes) are indicated and associated with geometry, management information, and assembly models; developed from JAMA/JAPIA guidelines and used as input to the ISO 16792 revision.
- governs: Japanese-dialect MBD authoring (counterpart of ISO 16792, ASME Y14.41, GB/T 24734, VDA 4953).
- related: iso-16792_iso_2021; P0-02 dtpd-3d-drawing-standard_kanada_2017; cad-requirements-guideline-v4_jama_2026; jis-b0060-dtpd-development_jama_2020
- source-of-info: jis-b0060-dtpd-development_jama_2020 (part list and dates); cad-requirements-guideline-v4_jama_2026 (cited part titles); https://www.boutique.afnor.org/en-gb/standard/jis-b-00608/digital-technical-product-documentation-part-8-indication-of-attributes-for/as027664/294082 (part 8 listing); webdesk.jsa.or.jp preview URL for part 9 (2021) returned the maintenance page on 2026-11-10
- purchase: JSA webdesk / AFNOR boutique; prices not captured, 2026-11-10

### gbt-46849-mbd-requirements_sac_2025
- cite: GB/T 46849.1~.9-2025 技术产品文件 基于模型的定义要求 (Technical product documentation — Requirements for model based definition), Parts 1–9. SAMR / SAC, issued 2025-12-31, implemented 2026-04-01 (status: current per reseller catalogue; Chinese part titles not confirmed on the official platform)
- title-orig: 技术产品文件 基于模型的定义要求 (series title as rendered by catalogues; to verify)
- copyright: PW (official free online reading may exist at openstd.samr.gov.cn; detail pages return an empty body to scripts)
- scope: Per reseller previews: a nine-part Chinese national MBD series — 1 general provisions, 2 3D annotation, 3 design data, 4 process data, 5 inspection (检测) data, 6 service data, 7 data organisation, 8 data check, 9 data release.
  Part 3 specifies classification and composition of model-based design data and its definition and management; it normatively references GB/T 24734.1 and .8-2009 and GB/T 26099.4-2010, so the 2009 DPD series stays in force alongside.
  Part 5 covers classification and composition of model-based inspection data, requirements for associating inspection data with the geometric model, definition and management of inspection data, and release of test-result data (informative annexes on a definition structure and a definition method); it references GB/T 20308-2020 (GPS matrix).
  Part 8 covers checking of model-based data at design, process, manufacturing, test and service stages: general requirements, check methods, check items, check process, results and their use; it references GB/T 24734.6/.7/.9 (modelling features, annotation, datums) and machining-process annotation standards JB/T 12392–12394.
- governs: Chinese-dialect MBD authoring, inspection-data association to the model, and quality checking of a supplied model-based dataset.
- related: gbt-24734_sac_2009; GB/T 46848.x-2025 (companion series on product design data management: check-and-issue, change control); JB/T 12394 (3D annotation of machining process information); iso-16792_iso_2021
- source-of-info: https://www.chinesestandard.net/PDF/English.amp.aspx/GBT46849.3-2025 ; …/GBT46849.5-2025 ; …/GBT46849.8-2025 (reseller draft-translation previews, via WebFetch 2026-11-10)
- purchase: reseller English translations; prices not captured, 2026-11-10

### mbd-model-information-completeness-check_liu_2025
- cite: Liu, Q.; Fang, X.; Cheng, D.; Zhang, S.; Luo, L.; Kong, J. (2025). 基于模型定义的三维模型信息完备性检查技术研究. 中国机械工程 (China Mechanical Engineering) 36(5):1035–1043
- title-orig: 基于模型定义的三维模型信息完备性检查技术研究
- title-en: Research on completeness-check technology for 3D model information based on model-based definition
- lang: zh
- type: journal
- tier: T1
- copyright: RW for the full text (login required on the publisher site); abstract page free
- read-copy: https://cjournal.hep.com.cn/1004-132X/CN/1160171628983411377 (abstract page; robots.txt allows)
- found: 2026-11-10 WebSearch "三维MBD模型 尺寸标注 完备性 检查 尺寸链 张胜文 图学学报 2020"
- areas: P0-03, P1-20
- summary: Addresses non-standard 3D annotation, hard-to-diagnose structural differences, redundant or missing dimensions and slow manual checking of MBD models.
  Three checks: (1) checking and correcting model information through the API of a commercial CAD system (fact only); (2) automatic capture of the principal-direction views of the model and comparison with views of models in a database by structural similarity (SSIM, OpenCV), with image subtraction to highlight structural differences;
  (3) classification of the model's dimensions by rules and a depth-first search over the dimension graph with redundancy/missing rules to check dimensional completeness. Demonstrated on a van-body (cabin) vehicle product.
- concepts: 完备性检查 (completeness check), 尺寸冗余/缺失 (redundant / missing dimension), 结构差异 (structural difference), 结构相似性 SSIM, 深度优先搜索 DFS, 二次开发 (CAD customisation)
- inputs/outputs: MBD model with dimensions → list of redundant/missing dimensions, highlighted structural differences, corrected annotation
- stated-limitations: abstract only; results not quantified in the abstract
- follow-up: Zhang, S.; You, Y.; Li, B.; Cheng, D. (2020). 数字化设计与制造三维MBD模型尺寸完备性检查及分析技术研究. 图学学报 41(4) (matrix representation of spatial dimensions to detect redundancy/missing, dimension-chain extraction; connecting rod of a marine diesel engine) — host sciengine.com disallows AI agents in robots.txt, txxb.com.cn 403 → not read

### dimension-completeness-mapping-matrix_luo_2018
- cite: Luo, L.; Liu, Y.; Zheng, G. (2018). 三维零件模型工程尺寸完备性检查算法. 计算机辅助设计与图形学学报 (J. Computer-Aided Design & Computer Graphics) 30(9):1748–1754. doi:10.3724/SP.J.1089.2018.16851
- title-orig: 三维零件模型工程尺寸完备性检查算法
- title-en: Algorithm for inspection of engineering dimensioning completeness on 3D part models
- lang: zh (English abstract)
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0 (dc.rights on the article page)
- read-copy: https://www.jcad.cn/article/doi/10.3724/SP.J.1089.2018.16851 (abstract page; library/dimension-completeness-mapping-matrix_luo_2018.html/.txt)
- found: 2026-11-10 WebSearch (Chinese completeness-check query, see log)
- areas: P0-03, P1-20
- summary: Automatic check of whether the engineering dimensions annotated on a 3D part model are complete (neither missing nor redundant).
  Builds a mapping between the set of engineering dimensions and the set of parametric modelling parameters, solves the mapping matrix by Newton iteration, reduces it by elementary row operations, and derives completeness criteria from the reduced matrix.
  Tested on representative parts in a Chinese CAD system (CAITA V5; fact only).
- concepts: 尺寸完备性 (dimensioning completeness), 映射矩阵 (mapping matrix), 尺寸约束 (dimensional constraint), 三维标注 (3D annotation), parametric modelling parameters
- inputs/outputs: parametric 3D part model + annotated engineering dimensions → completeness verdict (under-/over-dimensioned)
- stated-limitations: relies on access to the parametric modelling parameters (abstract)
- follow-up: dimension-completeness-rigid-body_cheng_2015; mbd-model-information-completeness-check_liu_2025

### dimension-completeness-rigid-body_cheng_2015
- cite: Cheng, Y.; Liu, X.; Liu, J.; Ni, Z. (2015). 利用刚性体识别的三维尺寸标注完备性检查. 计算机辅助设计与图形学学报 27(2):351–361
- title-orig: 利用刚性体识别的三维尺寸标注完备性检查
- title-en: Completeness testing of three-dimensional dimensions using rigid solid recognition
- lang: zh (English abstract)
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0 (dc.rights on the article page)
- read-copy: https://jcad.cn/article/id/77243e78-76ae-405f-9e05-42b2ebdade7b (abstract page; library/dimension-completeness-rigid-body_cheng_2015.html/.txt)
- found: 2026-11-10 WebSearch (same query)
- areas: P0-03, P1-20
- summary: Checks completeness of 3D dimensioning including cyclic constraints by turning cycle detection into recognition of rigid solids.
  Introduces located primitives and selects groups of them by intersecting degrees of invariance; recognises rigid solids by locus intersection; merges rigid solids by adding virtual dimensions inside them; classifies dimensions into four completeness states from the merge state and the usage of each dimension. Demonstrated on a model with cyclic constraints and redundant dimensions.
- concepts: 循环约束 (cyclic constraint), 定位元 (located primitive), 刚性体识别 (rigid solid recognition), 虚尺寸 (virtual dimension), 恒定度 (degree of invariance), 4 completeness states
- inputs/outputs: B-rep geometry + 3D dimensions → per-dimension completeness state (missing, redundant, …)
- stated-limitations: abstract only
- follow-up: dimension-completeness-mapping-matrix_luo_2018

### pmi-analysis-step-information-flow_qiao_2023
- cite: Qiao, H.; Hu, S.-B.; Zhang, L.; Li, J.-H.; You, L. (2023). An Innovative Approach to PMI Analysis and Enhancing Information Flow Efficiency. IEEE Access 11. doi:10.1109/ACCESS.2023.3291461
- lang: en (Chinese authors, Xi'an Technological University)
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (IEEE Access open access; licence per DOAJ listing of the journal)
- read-copy: https://doaj.org/api/articles/29d7cdabbc1d4316a11fe84ce6a380cc (DOAJ abstract record); full text on ieeexplore not fetched
- found: 2026-11-10 WebSearch "3차원 주석 모델 MBD 기하공차 STEP 변환 PMI 논문 한국CDE학회" (DOAJ hit)
- areas: P0-03
- summary: Starts from the observation that PMI in neutral formats is distorted or lost when moved between CAD systems.
  Proposes unifying PMI structures by parsing STEP files: GD&T annotations and several generic geometric element types are decomposed into basic dimensional elements and positional information, explicit model–PMI relationships are built, and the elements needed for exchange are stored in a STEP parser to rebuild PMI in another system.
  The authors report high accuracy in exchanges among three CAD systems (abstract; figures not given there).
- concepts: PMI structure unification, STEP parser, model–PMI relationship, decomposition into basic dimensional elements, cross-system PMI exchange
- inputs/outputs: STEP file with PMI → parsed, unified PMI structure → PMI rebuilt in a receiving system
- stated-limitations: abstract only
- follow-up: rp-pmi-representation-presentation-ap242_caxif_2024; semantic-gdt-step-ap242-robotic_mohammed_2023

### gost-2-052-electronic-product-model_rst_2021
- cite: ГОСТ 2.052-2021 Единая система конструкторской документации. Электронная модель изделия. Общие положения (interstate standard; in force 2021-08-01, replacing ГОСТ 2.052-2015, which replaced ГОСТ 2.052-2006; amendment of 2021-08-23). Application in the Russian Federation ends 2026-01-01 on the introduction of ГОСТ Р 2.052-2024 ЕСКД. Электронная геометрическая модель изделия. Основные положения (national standard, approved by Rosstandart 2024-11-20, in force 2026-01-01, early application allowed). (status: 2.052-2021 current outside Russia per catalogues; ГОСТ Р 2.052-2024 current in Russia)
- title-orig: Электронная модель изделия. Общие положения; Электронная геометрическая модель изделия. Основные положения
- title-en: Unified system for design documentation (ESKD). Electronic model of a product. General principles; Electronic geometric model of a product. Basic provisions
- copyright: PW (no authorised free copy found; texts on reposting sites not used)
- scope: Per catalogue and search summaries: the ESKD standard that makes the electronic (geometric) model of a product a design document — general requirements for model content and presentation; the 2006 edition has an informative annex on the schematic composition of a model; part-specific rules are in ГОСТ 2.056 (electronic model of a part; 2014 and 2021 editions) and the electronic model document (ЭМД) as a design document in ГОСТ Р 2.057 with ГОСТ Р 2.051 (electronic design documents); ГОСТ 2.053 covers the electronic product structure.
- governs: Russian/CIS-dialect model-based definition (counterpart of ISO 16792, ASME Y14.41, JIS B 0060, GB/T 24734/46849).
- related: ГОСТ 2.056-2014 / -2021 (electronic model of a part); ГОСТ Р 2.057 (ЭМД); ГОСТ Р 2.051 (electronic design documents); ГОСТ 2.053 (electronic product structure); ГОСТ Р 57412-2017 (computer models in development, production and operation); ГОСТ Р 58676-2019 (cited with 2.052 by a 2024 BMSTU article; title not checked); P0-02 gost-r-2-308-form-location-tolerances_rst_2023; iso-16792_iso_2021
- source-of-info: https://pravo.ppt.ru/prikaz/rosstandart/n-230-st-250500 and https://pravo.ppt.ru/prikaz/rosstandart/n-1708-st-306513 (Rosstandart orders, via WebSearch summary); https://www.normacs.info/documents/13356 (ГОСТ Р 2.052-2024 record: approved 2024-11-20, "введён впервые"); https://cn.gostinfo.ru/catalog/Details/?id=4151492 (2.052-2006 record), 2026-11-10
- purchase: Russian standards stores; prices not captured, 2026-11-10

### 3d-model-primary-source-quality_koltsova_2023
- cite: Koltsova, I. A.; Kadolich, Zh. V. (2023). 3D-модель первоисточник качества изделий и синергии современных цифровых технологий. In: Автотракторостроение и автомобильный транспорт: сборник научных трудов, vol. ?, pp. 94–102. Minsk: BNTU
- title-orig: 3D-модель первоисточник качества изделий и синергии современных цифровых технологий
- title-en: The 3D model as the primary source of product quality and the synergy of modern digital technologies
- lang: ru (Belarus)
- type: conference
- tier: T3
- copyright: FR (BNTU repository; no rights statement on the item)
- read-copy: https://rep.bntu.by/handle/data/139582 (bitstream 94-102.pdf via DSpace REST; library/3d-model-primary-source-quality_koltsova_2023.pdf/.txt)
- found: 2026-11-10 WebSearch "cyberleninka.ru статья электронная модель детали 3D-аннотации PMI контроль КИМ безбумажная технология MBD"
- areas: P0-03
- summary: Practice report from an agricultural-machinery design centre (Belarus) on moving to "drawingless" ESKD design documentation: the electronic geometric model consists of 3D geometry, attributes (parameters) and 3D annotations, and must be both human-readable and machine-readable.
  Lists what the model is expected to carry as annotations or attributes under ESKD practice: mass, density, material, units; technical requirements; blank/production-method requirements; dimensions with limit deviations; form and location tolerances and datum surfaces; fits; thread and surface-roughness designations; text notes and tables; weld/braze/adhesive joint designations; coating zones; inspection requirements; test conditions; marking.
  Names downstream uses including automatic generation of inspection characteristics for quality-control plans and automatic CMM programming and model-vs-part comparison. Model-quality checks named include attribute checks against company rules, associativity rules, dimension-chain analysis, sufficiency of annotations for a complete definition, geometric-integrity criteria and manufacturability checks (the named CAD tools are recorded as fact only).
- concepts: безчертежная технология (drawingless technology), электронная геометрическая модель (electronic geometric model), атрибуты (attributes), 3D-аннотации, ассоциативность (associativity), нормоконтроль (standards compliance check, ГОСТ 2.111), достаточность аннотаций (annotation sufficiency), ЭСИ (electronic product structure)
- inputs/outputs: description of practice (no data)
- stated-limitations: company-level practice; no quantitative results
- follow-up: ГОСТ 2.056-2021 (electronic model of a part); ГОСТ 2.111 (нормоконтроль); ГОСТ 2.503 (changes); gost-2-052-electronic-product-model_rst_2021

### adaptive-binarisation-technical-drawings_molchanova_2015
- cite: Molchanova, V. S. (2015). Адаптивный пороговый метод бинаризации растровых изображений технических чертежей. Радіоелектроніка, інформатика, управління (Radio Electronics, Computer Science, Control) 2(33). doi:10.15588/1607-3274-2015-2-8
- title-orig: Адаптивный пороговый метод бинаризации растровых изображений технических чертежей
- title-en: Adaptive threshold method for binarising raster images of technical drawings
- lang: ru (Ukraine; abstracts also in uk, en)
- type: journal
- tier: T1
- copyright: FR (© author; no licence shown on the CyberLeninka page)
- read-copy: https://cyberleninka.ru/article/n/adaptivnyy-porogovyy-metod-binarizatsii-rastrovyh-izobrazheniy-tehnicheskih-chertezhey (article HTML; library/adaptive-binarisation-technical-drawings_molchanova_2015.html/.txt)
- found: 2026-11-10 WebSearch (cyberleninka.ru) "распознавание чертежей размеры допуски векторизация сканированных чертежей статья"
- areas: P0-03, P1-20
- summary: Preprocessing step for scanned (raster) technical drawings: converts grey or colour scans to black-and-white before recognition, vectorisation and skeletonisation.
  Analyses drawing-specific properties (dominant straight lines of many lengths, thin lines, line intersections, background noise, wide brightness range, hand lettering, repeated copies, blueprints) and artefacts produced by general-purpose binarisation; proposes an adaptive local threshold built on the "C-shape" idea (small fragments of a drawing resemble a letter C or degenerate into a straight line) plus automatic correction of the global brightness threshold so white paper and blueprint ("синька") originals are both handled.
  Recommends scanning drawings in colour or greyscale rather than black-and-white.
- concepts: бинаризация (binarisation), метод с-форм (C-shape method), локальный / глобальный порог (local / global threshold), синька (blueprint), полнота (recall), F-мера, скелетизация, векторизация
- inputs/outputs: greyscale/colour raster drawing → binary image for vectorisation and recognition
- materials/conditions: 20 test fragments of drawings (about 100–320 px per side)
- reported-results: per the author, the proposed method gives the best recall and F-measure among the logical threshold, C-shape and global methods on the 20 fragments, at higher run time in fragments with "special situations"
- stated-limitations: vectorisation and full recognition left to future work
- follow-up: digitisation-complex-engineering-drawings_morenogarcia_2019; raster-drawing-digitisation-legacy-parts_maupou_2024

### vda-4955-cad-data-quality_vda_2002
- cite: VDA 4955 Umfang und Qualität von CAD/CAM-Daten (Scope and quality of CAD/CAM data), Verband der Automobilindustrie, AG Datenqualität; parts 4955/1 and 4955/2 (edition years not confirmed in free sources; 4955/2 described as the newer edition in 2002) (status: unknown)
- title-orig: Umfang und Qualität von CAD/CAM-Daten
- copyright: PW
- scope: Per trade press (2002) and secondary descriptions: German automotive recommendation defining check criteria for the geometric quality of exchanged CAD models, used to align "geometry checker" programs; typical defects targeted are gaps and overlaps between faces, kink angles, inverted normals, duplicate elements, tiny curves or segments and violated minimum radii; OEM-specific criteria are kept as selectable profiles, and suppliers generally have to check with their customers' criteria. International counterpart: the SASIG product data quality guidelines (ISO/PAS 26183:2006).
- governs: Product data quality (PDQ) of a supplied CAD definition before downstream use (geometry quality, not PMI semantics).
- related: ISO/PAS 26183:2006 (SASIG PDQ); JAMA PDQ guideline (lead); MIL-STD-31000A App. C criteria (via lipman_2020); rp-geometric-validation-properties_caxif_2024; vda-4953_vda_2014
- source-of-info: https://www.computerwoche.de/article/2666232/luecken-und-knicken-auf-der-spur.html (trade article, 2002-09-11, via WebFetch summary); vendor pages in the same search not used (§ 4.3)
- purchase: VDA webshop; not checked, 2026-11-10

### transposition-annotations-maquette-aeronautique_venne_2009
- cite: Venne, F. (2009). Capture des annotations au sein de la maquette numérique en développement de produits aéronautiques. Mémoire de maîtrise (M.Ing.), École de technologie supérieure, Montréal. 137 pp.
- title-orig: Capture des annotations au sein de la maquette numérique en développement de produits aéronautiques
- title-en: Capturing annotations in the 3D digital mock-up in aeronautical product development
- lang: fr (Canada; English abstract)
- type: thesis-msc
- tier: T3
- copyright: FR (© author; repository copy, no licence or use restriction stated)
- read-copy: https://espace.etsmtl.ca/id/eprint/88/1/VENNE_Fr%C3%A9d%C3%A9rick.pdf (library/transposition-annotations-maquette-aeronautique_venne_2009.pdf/.txt)
- found: 2026-11-10 WebSearch "BNAE RG.Aero définition numérique maquette annotée cotation 3D guide MBD aéronautique"
- areas: P0-03, P0-02
- summary: Part of the CRIAQ 4.7 project (towards eliminating engineering drawings in aerospace, with two engine/avionics industrial partners; companion of quintana_2011 and kheddouci_2010).
  Reviews the evolution of the engineering drawing (graphic expression, language, tools), then evaluates the feasibility of moving notes, dimensions and tolerances from 2D drawings into the 3D model in three tests:
  (1) re-creating the unit cases of ASME Y14.5M-1994 as 3D annotations following ASME Y14.41-2003 in one commercial CAD release (fact only); (2) checking how far industrial drawing samples conform to the standards; (3) transposing the industrial samples into annotated 3D models.
- concepts: maquette numérique 3D (3D digital mock-up), dessin d'ingénierie (DI), annotations, notes, cotes et tolérances, cas unitaires (unit test cases from the standard), adéquation normes / pratiques industrielles
- inputs/outputs: ASME Y14.5 unit cases and industrial 2D drawings → annotated 3D models; feasibility rates
- materials/conditions: aerospace part drawings from industrial partners; CAD release named in the thesis
- reported-results: per the author: 97 % of standard unit cases transposable; 81 % agreement between standards and industrial practice on the samples; 99.7 % of the industrial sample content transposable
- stated-limitations: technological feasibility only; archiving, visualisation and process management left open
- follow-up: elimination-dessins-modification-ingenierie_quintana_2011; mbd-replace-drawings_quintana_2010; archivage-maquette-annotee-pdf3d_kheddouci_2010

### archivage-maquette-annotee-pdf3d_kheddouci_2010
- cite: Kheddouci, F. (2010). L'archivage à long terme de la maquette numérique 3D annotée. Mémoire de maîtrise (M.Ing.), École de technologie supérieure, Montréal. 133 pp. (title from the title page)
- title-orig: L'archivage à long terme de la maquette numérique 3D annotée
- title-en: Long-term archiving of the annotated 3D digital mock-up
- lang: fr (Canada)
- type: thesis-msc
- tier: T3
- copyright: FR (© Tous droits réservés, author)
- read-copy: https://espace.etsmtl.ca/id/eprint/648/1/KHEDDOUCI_Fawzi.pdf (library/archivage-maquette-annotee-pdf3d_kheddouci_2010.pdf/.txt)
- found: 2026-11-10 WebSearch (same query as venne_2009)
- areas: P0-03, P0-11
- summary: Third CRIAQ 4.7 thesis: long-term archiving of the annotated 3D model (geometry, geometric and dimensional tolerances, notes) under aerospace regulatory and legal requirements (product lives beyond 70 years).
  Collects the archiving requirements, lists format alternatives and criteria for an archive format (open, self-describing, system-independent, widely used), and evaluates 3D PDF with PRC on 185 native CAD models (parts and assemblies) from industrial partners against criteria: exact-geometry transfer, 3D annotations, views/captures, and part positioning in assemblies.
- concepts: archivage à long terme (long-term archiving), maquette numérique 3D annotée, PDF 3D PRC, intégrité, pérennité, exigences réglementaires, format d'archivage
- inputs/outputs: native annotated CAD models → 3D PDF (PRC) archives; criteria-based evaluation
- materials/conditions: 185 aerospace part and assembly models
- reported-results: per the author: exact geometry preserved in direct conversion to PDF 3D PRC; 3D annotation display degraded in direct conversion, resolved by converting native → STEP → PDF 3D PRC; assemblies not satisfactory, so 2D drawings kept for assemblies in the short term
- stated-limitations: tool landscape of 2010
- follow-up: iso-14739-1_iso_2014 (PRC); en-9300-lotar_asd_2024; preserving-cad_ball_2013

### drawingless-documentation-engineering_rondos_2023
- cite: Ronďoš, R. (2023). Bezvýkresová dokumentace ve strojírenství. Bakalářská práce, Vysoké učení technické v Brně, Fakulta strojního inženýrství (supervisor P. Svoboda). 51 pp. hdl:11012/211831
- title-orig: Bezvýkresová dokumentace ve strojírenství
- title-en: Drawingless documentation in mechanical engineering
- lang: cs
- type: thesis-msc (bachelor's thesis)
- tier: T3
- copyright: FR (VUT standard licence agreement, full text accessible without restriction)
- read-copy: https://dspace.vut.cz/items/08ea9fd8-21a1-4bc5-a8ee-ef88ee5bf398 (bitstream final-thesis.pdf via DSpace REST; library/drawingless-documentation-engineering_rondos_2023.pdf/.txt)
- found: 2026-11-10 WebSearch "diplomová práce model based definition PMI 3D anotace bezvýkresová dokumentace STEP AP242 kontrola"
- areas: P0-03, P0-05
- summary: Czech review of MBD (semantic vs graphic PMI, formats STEP AP242, 3D PDF, JT, QIF) plus a small test of PMI portability: a bearing-bracket model with ISO GPS annotations was exported to STEP AP242, imported into one commercial optical-inspection program (fact only) and compared with a scan of a 3D-printed part.
  Outcome per PMI class as reported: geometric tolerances (parallelism, flatness, perpendicularity, cylindricity) transferred with values; symmetry tolerances transferred but could not be evaluated because the receiving program did not construct the median planes; sizes toleranced by ISO tolerance classes (H16, JS13, H12) arrived as nominal value only; two of four limit-deviation sizes arrived as a two-point distance instead of a face-to-face size; the offset (shifted) tolerance zone of a position tolerance was lost; notes and roughness arrived only as untyped placeholders without text.
- concepts: bezvýkresová dokumentace (drawingless documentation), PMI data (sémantická / grafická), přenositelnost PMI (PMI portability), toleranční třída (ISO tolerance class), posunuté toleranční pole (offset tolerance zone, UZ), STEP AP242
- inputs/outputs: CAD model with semantic PMI → STEP AP242 → inspection program; per-annotation transfer outcome
- materials/conditions: one FDM-printed bearing bracket; optical scan
- reported-results: of the PMI created (excluding notes and roughness), 47 % transferred and evaluated, 13 % transferred but not evaluable, 40 % transferred only partly
- stated-limitations: one part, one CAD system and one receiving program; bachelor-level work
- follow-up: pmi-ctc-validation-report2_cheney_2015; testing-gdt-implementations-cad_lipman_2020; Rantanen (Tampere University thesis on MBD formats, trepo.tuni.fi 10024/148231, Finnish lead)

### cad-model-quality-testing-survey_gonzalezlluch_2017
- cite: González-Lluch, C.; Company, P.; Contero, M.; Camba, J. D.; Plumed, R. (2017). A survey on 3D CAD model quality assurance and testing tools. Computer-Aided Design 83:64–79. doi:10.1016/j.cad.2016.10.003
- lang: en (Spanish research group, Universitat Jaume I / Universitat Politècnica de València)
- type: journal
- tier: T1
- copyright: FR (accepted manuscript in UJI repository, rights "© 2016 Elsevier Ltd. All rights reserved", InC; no repository TDM/AI reservation seen)
- read-copy: https://repositori.uji.es/server/api/core/bitstreams/29d6f9bd-b892-40ef-95a7-e944edfc45f3/content (AAM, handle 10234/166515; library/cad-model-quality-testing-survey_gonzalezlluch_2017.pdf/.txt)
- found: 2026-11-10 WebSearch "calidad de modelos CAD anotaciones 3D semánticas González-Lluch Company Contero ..." (follow-up named in pmi-semantic-representation-errors-ontology_chen_2024)
- areas: P0-03
- summary: Defines a taxonomy of CAD model quality as a frame of two dimensions: representation type (explicit — B-rep and mesh — vs procedural/feature-based) × three levels after Contero et al.: morphologic (geometric and topological correctness; maps to simplification), syntactic (proper use of modelling conventions; maps to interoperability) and semantic/pragmatic (ability to modify and reuse while keeping design intent; maps to reuse).
  Lists representative errors per cell from the literature: e.g. punctures/open shells, inconsistent facet orientation and internal non-manifold elements in meshes; geometric vs topological errors in B-reps; aliasing at sharp edges in tessellated or digitised meshes; lost design intent and undetected reference systems or datums in explicit models.
  Conclusion as stated: available testing tools address mostly low-semantic-level errors (homogenising documents for large OEMs); higher semantic quality such as design intent is largely uncovered; STEP AP203/AP214 solve interoperability reasonably for explicit models and AP242 is expected to help procedural exchange.
  Section 4 (survey of commercial checking products and prices) not used (§ 4.3).
- concepts: model quality testing (MQT), product data quality (PDQ, SASIG), morphologic / syntactic / semantic quality levels, explicit vs procedural models, simplification / interoperability / reuse, refeaturing, beautification, design intent
- inputs/outputs: taxonomy (no data)
- stated-limitations: conclusions to be validated by quantitative studies; 2D drawing checkers out of scope
- follow-up: Contero et al. 2002 (three quality levels; IEEE CG&A); Plumed et al. 2020 doi:10.1093/jcde/qwaa092 (CC BY-NC-ND, voice-based 3D annotation; project CAL-MBE on CAD quality in MBE); vda-4955-cad-data-quality_vda_2002; pmi-semantic-representation-errors-ontology_chen_2024

### iso-10303-59-shape-data-quality-development_hiraoka_2006
- cite: Hiraoka, H.; Tanaka, F.; Kobayashi, K.; Soma, A. (2006). 形状データ品質の国際規格ISO 10303-59の開発. Proc. JSME Design & Systems Conference 2006(16):291–292, paper 3117
- title-orig: 形状データ品質の国際規格ISO 10303-59の開発
- title-en: Development of ISO 10303-59, the international standard for product shape data quality
- lang: ja (English abstract)
- type: conference
- tier: T3
- copyright: FR (© JSME)
- read-copy: https://www.jstage.jst.go.jp/article/jsmedsd/2006.16/0/2006.16_291/_article/-char/ja/ (abstract page)
- found: 2026-11-10 J-STAGE API "PDQ 製品データ品質"
- areas: P0-03
- summary: Reports the Japanese-led development of ISO 10303-59 (STEP integrated generic resource for quality of product shape data), motivated by the economic loss from poor shape-data quality and building on the automotive makers' joint PDQ guideline.
  The standard is meant to capture shape-data quality correctly and let quality information travel with the data; the paper describes its scope, usage scenarios, management of shape-data quality and its representation, and development status in 2006.
- concepts: 形状データ品質 (shape data quality), PDQ, ISO 10303-59 (STEP Part 59, quality of product shape data), quality criteria and inspection results carried in STEP
- inputs/outputs: shape data + quality criteria → quality inspection results representable in STEP
- stated-limitations: two-page abstract; status as of 2006 (ISO 10303-59 later published; edition not checked here)
- follow-up: stepbased-pdq-assurance_tanaka_2004; vda-4955-cad-data-quality_vda_2002; ISO/PAS 26183; ISO/TS 10303-442 (AP242 modules incl. quality criteria and inspection results, gap-fill lead)

### stepbased-pdq-assurance_tanaka_2004
- cite: Tanaka, F.; Iwata, T.; Kishinami, T.; Akama, K.; Onosato, M. (2003–2005). STEPに基づく製品データ品質保証に関する研究 (第1報–第5報) / STEP製品データ交換のためのデータ品質管理に関する研究 (第4–5報). Proc. JSPE Semestrial Meetings 2003S:51, 2003A:7, 2004S:141–142, 2004A:49, 2005S:128 (e.g. doi:10.11522/pscjspe.2004S.0.141.0, doi:10.11522/pscjspe.2005S.0.128.0)
- title-orig: STEPに基づく製品データ品質保証に関する研究
- title-en: A study on product data quality assurance based on STEP technology (reports 1–5)
- lang: ja
- type: conference
- tier: T3
- copyright: FR (© JSPE)
- read-copy: J-STAGE abstract pages of 2004S_0_141 and 2005S_0_128 (others listed by the J-STAGE API only)
- found: 2026-11-10 J-STAGE API "PDQ 製品データ品質"
- areas: P0-03
- summary: University series (same group as pmi-product-data-quality-3da-verification_kono_2025, two decades earlier) on product data quality of exchanged models: because CAD systems differ in data representation and tolerance values, data created in one system is not read correctly in another, so PDQ criteria must be stated without ambiguity in terms of model description, topology and geometry; the series proposes expressing quality criteria with STEP.
  Report 5 classifies PDQ check items by measurement method, because existing PDQ guidelines lacked a systematic treatment of how each item is measured, and implements check algorithms in an equivalent-transformation programming language.
- concepts: 製品データ品質保証 (product data quality assurance), 品質基準表現 (representation of quality criteria), PDQ検証項目 (PDQ check items), 測定方法に基づく体系化 (classification by measurement method), 許容値 (system tolerance values)
- inputs/outputs: exchanged STEP model + criteria → PDQ check results
- stated-limitations: meeting abstracts only
- follow-up: iso-10303-59-shape-data-quality-development_hiraoka_2006

### drawing-dimension-check-cad-drawings_li_1991
- cite: Li, ?.; Ono, T.; Tsujio, S. (1991). CAD作図された機械図面に対するコンピュータ支援寸法検図システム (第1報) 一面図の局所寸法検図について. 精密工学会誌 (J. JSPE) 57(4):705–710. doi:10.2493/jjspe.57.705 (first author's given name garbled in the metadata)
- title-orig: CAD作図された機械図面に対するコンピュータ支援寸法検図システム (第1報) 一面図の局所寸法検図について
- title-en: A computer-aided drawing check system for mechanical drawings drawn with CAD (1st report): local dimension check of a single view
- lang: ja (English abstract)
- type: journal
- tier: T1
- copyright: FR (© JSPE)
- read-copy: https://www.jstage.jst.go.jp/article/jjspe1986/57/4/57_4_705/_article/-char/ja/ (abstract page)
- found: 2026-11-10 J-STAGE API "図面 認識 寸法"
- areas: P0-03, P1-20
- summary: Early automatic checking of dimensioning errors in 2D CAD drawings (the quality-check counterpart for drawing inputs): drawing elements split into local (chamfers, rounds, fillets, holes, arcs) and global ones; this report checks the local elements for missing dimensions and for input errors in dimension values and symbols, then simplifies them for a later global dimension check.
- concepts: 検図 (drawing check), 寸法不足 (missing dimension), 寸法数値・記号の入力誤り, 局所要素 / 全体要素 (local / global elements)
- inputs/outputs: vector CAD drawing → list of local dimensioning errors; simplified drawing for global check
- stated-limitations: abstract only; single-view drawings
- follow-up: later reports of the series (J-STAGE); dimension-completeness-rigid-body_cheng_2015 (3D counterpart)

### mechanical-drawing-recognition-blackboard_ota_1994
- cite: Ota, J.; Koezuka, T.; Arita, H.; Nakamura, T.; Tomiyama, K. (1994). 機械図面自動認識システム. 精密工学会誌 60(4):524–529. doi:10.2493/jjspe.60.524
- title-orig: 機械図面自動認識システム
- title-en: Automatic conversion of mechanical engineering drawings to CAD data
- lang: ja (English abstract)
- type: journal
- tier: T1
- copyright: FR (© JSPE)
- read-copy: https://www.jstage.jst.go.jp/article/jjspe1986/60/4/60_4_524/_article/-char/ja/ (abstract page)
- found: 2026-11-10 J-STAGE API "図面 認識 寸法"
- areas: P0-03, P1-20
- summary: Paper-to-CAD conversion of scanned mechanical drawings combining an enhanced bottom-up component recognition with a top-down check of valid component structures; recognisers are separate experts integrated on a blackboard, intended to be robust to noise and to variations in drawing format and to run in parallel.
  The authors report that it works on drawings in which character strings touch dimension lines.
- concepts: 機械図面自動認識 (automatic recognition of mechanical drawings), blackboard architecture, bottom-up / top-down recognition, dimension lines, character strings
- inputs/outputs: raster mechanical drawing → CAD data (components, dimensions, text)
- stated-limitations: abstract only
- follow-up: Recognition of Mechanical Drawings reports 2–4 (jjspe.58.169, 58.1721, 59.1884); raster-drawing-digitisation-legacy-parts_maupou_2024

### scanned-drawing-digit-recognition-lmm_fukui_2025
- cite: Fukui, C.; Wang, C.; Lan, Z.; Li, G.; Tamura, A.; Hanada, T.; Maeda, K.; Takahashi, S. (2025). 文字領域検出および LMM によるスキャン図面の数値識別. AI・データサイエンス論文集 (JSCE) 6(2):173–178. doi:10.11532/jsceiii.6.2_173
- title-orig: 文字領域検出および LMM によるスキャン図面の数値識別
- title-en: Text-region detection and LMM-based digit recognition in scanned drawings
- lang: ja
- type: journal
- tier: T1
- copyright: FR (© JSCE)
- read-copy: https://www.jstage.jst.go.jp/article/jsceiii/6/2/6_173/_article/-char/ja/ (abstract page)
- found: 2026-11-10 J-STAGE API "図面 認識 寸法"
- areas: P0-03, P1-20
- summary: Civil-infrastructure scanned drawings (not mechanical parts; recorded because the method transfers to scanned drawing inputs) are converted towards CAD data by first locating numerals with a text-detection model (FCENet) and then reading each cropped detection with a large multimodal model; per the authors, giving the LMM individual crops, with background and stray lines suppressed, gives more stable numeral recognition than letting the LMM find positions itself, and newer LMM versions improved accuracy.
- concepts: スキャン図面 (scanned drawing), 文字領域検出 (text-region detection), FCENet, LMM (large multimodal model), 数値識別 (numeral recognition)
- inputs/outputs: scanned drawing → detected text regions → recognised numerical values
- training-data: pretrained detector and a general-purpose LMM (details not in abstract)
- stated-limitations: abstract only; infrastructure drawings

### iso-10303-59_iso_2021
- cite: ISO 10303-59 Industrial automation systems and integration — Product data representation and exchange — Part 59: Integrated generic resource: Quality of product shape data (edition 1 2008-10; edition 2 2014; current edition published 2021-09 per a catalogue listing; status: current per that listing, ISO page not read)
- copyright: PW
- scope: Per catalogue summaries: structured STEP representation of product-data-quality criteria together with their measurement requirements, and of quality inspection results for product shape data; intended for quality declaration, quality assurance and recording inspection results so that exchanged data carries guaranteed quality; the 2021 edition extends scope to shape-related data. Developed under Japanese leadership from the automotive PDQ guidelines (hiraoka_2006).
- governs: Machine-readable quality criteria and quality-check results attached to a supplied STEP definition.
- related: iso-10303-59-shape-data-quality-development_hiraoka_2006; stepbased-pdq-assurance_tanaka_2004; ISO/PAS 26183 (SASIG PDQ); vda-4955-cad-data-quality_vda_2002; iso-10303-242_iso_2025 (uses Part 59 resources for quality criteria and inspection results, per ISO/TS 10303-442 summaries)
- source-of-info: https://committee.iso.org/standard/43054.html (2008 edition record, via WebSearch summary); https://standards.globalspec.com/std/14465997/10303-59 (2021 edition listing); https://sis.se/en/produkter/manufacturing-engineering/industrial-automation-systems/industrial-process-measurement-and-control/ssiso10303592011 (supersession), 2026-11-10
- purchase: ISO / national stores; not captured, 2026-11-10
