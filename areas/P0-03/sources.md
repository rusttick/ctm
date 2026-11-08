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
