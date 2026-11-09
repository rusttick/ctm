# P0-12 sources

Entries follow RESEARCH_GUIDELINES.md § 8.1 (literature) and § 8.2 (standards).
Related entries elsewhere (not duplicated here): P0-05 dcc-xsd_ptb_2024, dcc-end-to-end-quality-infrastructure_hackel_2023,
pdfa3-dcc_boschung_2021, dcc-industrial-application_nummiluikki_2023, dsi-guide_hutzschenreuter_2020,
digital-reference-material-document_prellwitz_2025, digital-certificate-of-conformity_ptb_2026, idta-02049, idta-02032, idta-02065;
P0-11 fair-traceable-data-sets-case-study_dorst_2023, cgpm-2026-resolution3-digital-transformation_bipm_2026, cfr21 (P0-05);
P0-04 diconde-asset-administration-shell_leinenbach_2026; P0-03 rp-cross-domain-exchange-downstream_caxif_2026 (persistent UUIDs).

## Digital calibration certificates (DCC): structure, practice, harmonisation

### dcc-universal-structure_wiedenhoefer_2019
- cite: Wiedenhöfer, T.; Hutzschenreuter, D.; Smith, I.; Brown, C. (2019). Document describing a universal and flexible structure for digital calibration certificates (DCC). EMPIR 17IND02 SmartCom deliverable, Zenodo. doi:10.5281/zenodo.3696567
- lang: en
- type: report
- tier: T1 (EMPIR project output, PTB and NPL authors)
- copyright: OL:CC-BY-4.0
- read-copy: https://zenodo.org/records/3696567 (library/dcc-universal-structure_wiedenhoefer_2019.pdf, 3 pp.)
- found: 2026-11-09 OpenAlex "digital calibration certificate"
- areas: P0-12, P0-05
- summary: The founding concept note of the DCC: a calibration certificate covering every ISO/IEC 17025 reporting item, structured in four layers:
  administrative data (mandatory; DCC software, core data such as language and dates, calibrated items, laboratory, responsible persons, customer, statements),
  calibration results (a regulated part following the D-SI rules plus an unregulated part for extra information),
  individual information (comments, tables, graphics in any format), and an optional attachment holding a human-viewable (non-machine-readable) file such as a PDF.
  Lists framework conditions: long-term readability, integrity and authenticity, stable format, electronic signatures, cross-border mutual recognition,
  privacy, interoperability, verification and validation, withdrawal. The concept is stated to be independent of programming language and of XML vs JSON.
- concepts: DCC four-layer (later "ring") model; administrative layer; regulated vs unregulated results; D-SI minimum (value + unit); human-readable attachment; withdrawal of certificates.
- inputs/outputs: ISO/IEC 17025 certificate content -> structured digital document.
- stated-limitations: Concept only; no schema details (schema in dcc-xsd_ptb_2024, P0-05).
- follow-up: dcc-xsd_ptb_2024 (P0-05); dsi-guide_hutzschenreuter_2020 (P0-05).

### dcc-generation-use-case-study_smith_2024
- cite: Smith, I. M.; Veltcheva, R. I.; Griffin, D. J. (2024). Case study on the generation and use of digital calibration certificates. NPL Report MS 56, National Physical Laboratory. doi:10.47120/npl.MS56
- lang: en
- type: report
- tier: T1 (national metrology institute report)
- copyright: FR (© NPL Management Limited; extracts may be reproduced with acknowledgement)
- read-copy: http://eprintspublications.npl.co.uk/9984/1/MS56.pdf (publisher version; library/dcc-generation-use-case-study_smith_2024.pdf, 31 pp.)
- found: 2026-11-09 OpenAlex "digital calibration certificate"
- areas: P0-12, P0-05
- summary: NMI plus composites-manufacturing centre case study using DCC schema 3.1.2 (XML) for three temperature-sensor calibrations.
  Calibration information was held in spreadsheet workbooks (one for administrative data, one for results); software filled a minimal schema-valid template DCC
  by converting XML elements to nested dictionaries and back, then validated the result against the D-SI and DCC schemas.
  Gives the mandatory/optional children of dcc:administrativeData (dccSoftware, coreData, items, calibrationLaboratory, respPersons, customer; statements optional)
  and dcc:coreData (country code, used and mandatory language codes, uniqueIdentifier, begin/end performance dates, performance location; optional identifications, receipt date, previousReport).
  On the user side, a certificate-led workflow read the customer asset identifier from dcc:items/item/identifications to find the asset record and wrote supplier, last calibration date and results automatically.
  A second use case treated a robot end-effector tool-centre-point offset, measured with a calibrated laser tracker, as a calibrated artefact reported as a DCC,
  so that a manufacturing cell's control data could be updated from the latest as-measured certificate.
- concepts: template DCC; schema validation; customer-issued item identification; certificate-led record management; DCC as carrier for in-house (non-accredited) calibration of manufacturing equipment;
  optional dcc:comment (human-oriented content) and dcc:document (encoded human-readable form) left out of scope.
- inputs/outputs: spreadsheet-held calibration data -> XML DCC; XML DCC -> asset-management record fields.
- stated-limitations: optional elements and XML attributes out of scope; workbooks filled by hand (error-prone); signature and security not addressed;
  replacing the cell control file automatically was not feasible.
- implementations-mentioned: Python with openpyxl and xmlschema (open source); commercial asset-management, cloud API and inspection-reporting products were used (facts only).
- follow-up: dcc-xsd_ptb_2024 (P0-05); SmartCom outputs (zenodo).

### dcc-coordinate-metrology_janzen_2024
- cite: Janzen, K.; Heißelmann, D. (2024). Development of digital calibration certificates for coordinate metrology applications. Measurement: Sensors 38 (Suppl.), 101478 (IMEKO XXIV World Congress 2024). doi:10.1016/j.measen.2024.101478
- lang: en
- type: conference
- tier: T2
- copyright: BW (gold open access per OpenAlex; ScienceDirect PDF returned HTTP 403); author deposit in Science Data Bank doi:10.57760/sciencedb.33887 is CC-BY-NC-ND-4.0 but its file listing needs a login (RW)
- read-copy: none (blocked)
- found: 2026-11-09 OpenAlex "digital calibration certificate"
- areas: P0-12, P0-07, P0-05
- summary: Not read. Title and PTB authorship indicate DCC content models for coordinate-metrology calibrations (CMMs and dimensional artefacts),
  i.e. the certificate type that would carry calibration of CT reference objects and CMM reference measurements.
- follow-up: Manual download candidate; check PTB OAR for a copy.

### machine-readable-certificates-iso17000_krah_2024
- cite: Krah, T.; Czaske, M.; Demir, M.-A.; Doering, L.; Härtig, F.; Hutzschenreuter, D.; Schönhals, S. (2024). Common requirements for machine-readable certificates in the ISO 17000 series. Expert report DKD-E 0-2, edition 08/2024, revision 0. PTB / Deutscher Kalibrierdienst. doi:10.7795/550.20240812 (translation of the German original doi:10.7795/550.20240809)
- lang: en (German original available)
- type: report
- tier: T1 (national metrology institute / national calibration service expert report)
- copyright: OL:CC-BY-NC-ND-3.0-DE (text states commercial use of the content in calibration laboratories is explicitly allowed)
- read-copy: https://oar.ptb.de/files/download/681c53f053218de84f08e934 (publisher version; library/machine-readable-certificates-iso17000_krah_2024.pdf, 12 pp.)
- found: 2026-11-09 PTB OAR search "digital calibration certificate"
- areas: P0-12, P0-05
- summary: First of a planned DKD series of expert reports harmonising DCC use; it fixes which administrative data must be treated identically in every
  machine-readable certificate of the ISO/IEC 17000 family (calibration and test reports per ISO/IEC 17025, reference-material certificates per ISO 17034,
  proficiency-test reports per ISO/IEC 17043, product-certification certificates per ISO/IEC 17065, EU-type examination certificates per WELMEC Guide 8.3).
  For each term it gives a description, the clause references in each standard and a cardinality (1 = "shall", 0..1 = "should"):
  type of certificate (1), certificate number (1), revision number (0..1), number of the first certificate issued (0..1), name and address of the issuing organisation (1), date of issue (1).
  Notes that DCC-specific harmonised content is addressed through "refTypes" kept by DKD subcommittees in a machine-interpretable thesaurus (https://digilab.ptb.de/dkd/refType/vocab),
  which do not yet exist for the other certificate types; a DKD-wide administrative-data report and subject-specific result reports are planned on top.
- concepts: ISO 17000 series administrative data; cardinality mapping of "shall"/"should"; refType thesaurus; certificate revision and first-certificate reference;
  common core across DCC, DRMD, D-CoC and proficiency-test reports.
- inputs/outputs: clause requirements of conformity-assessment standards -> list of harmonised administrative fields with cardinality.
- stated-limitations: results section not harmonised (larger differences in meaning between standards); ISO/IEC 17065 depends on certification programmes.
- follow-up: DKD refType vocabulary (digilab.ptb.de/dkd/refType/vocab); subject-specific DKD-E reports (gauge blocks DKD-E 4-3, temperature DKD-E 5-3, force DKD-E 3-1);
  idta-02065-digital-quality-documents_idta_2026 (P0-05, same 170xx core idea).

### dcc-gauge-blocks-dkd-e-4-3_bartl_2024
- cite: Bartl, G.; Heißelmann, D.; Janzen, K.; Liske, R.; Sander, C.; et al. (2024/2025). Instructions on how to use the DCC schema to create a digital calibration certificate for gauge blocks. Expert report DKD-E 4-3, edition 12/2024. PTB / Deutscher Kalibrierdienst, Technical Committee Length. doi:10.7795/550.20250428 (German original doi:10.7795/550.20250131; supplement with example XML doi:10.7795/550.20250201)
- lang: en (German original available)
- type: report
- tier: T1
- copyright: OL:CC-BY-NC-ND-3.0-DE
- read-copy: https://oar.ptb.de/files/download/68370eb7e0f90e510f109af4 (publisher version; library/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.pdf, 21 pp.)
- found: 2026-11-09 PTB OAR search "digital calibration certificate"
- areas: P0-12, P0-09, P0-07
- summary: "Good practice" (GP) DCC for a dimensional artefact, built on DCC schema 3.3.0 and D-SI 2.2.1; argues that the general schema is too free for machine interpretation
  and each measurement community must agree a restricted structure and shared semantic tags.
  Semantics are carried by refType attributes from a DKD thesaurus grouped by "broader term" (basic, length, math), e.g. length_centralLength, length_deviationFromNominalLength,
  length_upperDeviationFo / lowerDeviationFu, length_accuracyClass, length_referenceMeasurementStandard, length_measuringDeviceLength, basic_temperature, basic_referenceTemperature,
  basic_metrologicallyTraceableToSI, basic_isInCMC, math_minimum / math_maximum.
  id/refId attributes create links that the XML tree cannot express: results point to the calibrated item (individual block or set via dcc:subItems),
  and results point to statements (traceable to SI, within the laboratory's CMC) through metadata with valid true/false.
  Results are si:real values in metre with si:measurementUncertaintyUnivariate / si:expandedMU (value, coverage factor, coverage probability, about 95 %, k = 2);
  accuracy class (ISO 3650) is a character list with a pass/fail conformity metadata element and the governing standard; the set's class is a separate result.
  Methods reference VDI/VDE/DGQ 2618-3.1; reference standards and their own certificates are listed under measuring equipment (traceability chain);
  influence conditions record min/max ambient temperature (or object temperature with length_itemTemperature).
- concepts: good-practice DCC; refType thesaurus; broader term; id/refId linking; item/subItem hierarchy; si:measurementUncertaintyUnivariate; expandedMU; conformity pass/fail with norm;
  traceability statement; CMC statement; reference temperature 20 °C; certificate chaining via dcc:certificate of measuring equipment.
- inputs/outputs: gauge-block calibration (central length, fo, fu, temperatures, class) -> GP DCC XML.
- stated-limitations: some refTypes (math_minimum/maximum, identificationNumber) not yet released at publication; material names not yet standardised (English terms recommended meanwhile);
  document reflects the schema discussion at the time.
- follow-up: DKD refType vocabulary; supplement doi:10.7795/550.20250201 (example DCC); dcc-coordinate-metrology_janzen_2024; ISO 3650 (P0-09).

## Digital SI: D-SI, SI Digital Framework, SI Reference Point, units

### non-si-units-digital-system_valdes_2024
- cite: Valdés, J. (2024). On non-SI units accepted for use with the SI in a digital system of units. Journal of Sensors and Sensor Systems 13:25–29. doi:10.5194/jsss-13-25-2024
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://jsss.copernicus.org/articles/13/25/2024/jsss-13-25-2024.pdf (publisher version; library/non-si-units-digital-system_valdes_2024.pdf)
- found: 2026-11-09 OpenAlex "SI digital framework"
- areas: P0-12, P0-06
- summary: Discusses how non-SI units accepted for use with the SI (dalton, neper, bel, decibel) fit a machine-actionable digital SI.
  Restates the D-SI guide's machine-readability quality classes: platinum (SI base units, unit one, degree/minute/second of angle, day, minute),
  gold "2030", silver "2024" (SI derived units and accepted non-SI units such as hectare, litre, tonne, electronvolt, dalton, astronomical unit, neper, bel, decibel)
  and bronze "2020", with an "improvable" class; non-SI units are allowed only for transition periods and via the D-SI "hybrid" adapter.
  Reports the CIPM Task Group on the SI Digital Framework and the CIPM Forum on Metrology and Digitalization (2023), whose agenda includes a unique, machine-actionable
  SI Reference Point (SIRP) to which other unit systems (QUDT, UCUM) should map; notes that unit symbols need a time-line to be machine-interpretable (several historical metre definitions).
  Points out that decibel quantities need reference values and weightings that humans rarely record, which machines cannot infer.
- concepts: D-SI quality classes (platinum/gold/silver/bronze); hybrid unit adapter; SI Reference Point (SIRP); CIPM Forum on Metrology and Digitalization (FORUM-MD);
  QUDT; UCUM; time-versioned unit definitions; logarithmic ratio quantities; VIM4 draft.
- stated-limitations: position paper on unit policy, no data model detail.
- follow-up: dsi-guide_hutzschenreuter_2020 (P0-05); BIPM SI Digital Framework pages; Hall/Kuster papers on digital units.

### metrology-information-layer_kuster_2023
- cite: Kuster, M. J. (2023). Toward a metrology-information layer for digital systems. Acta IMEKO 12(1), article 18, 1–4. doi:10.21014/actaimeko.v12i1.1416
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0
- read-copy: https://acta.imeko.org/index.php/acta-imeko/article/download/1416/2789 (publisher version; library/metrology-information-layer_kuster_2023.pdf)
- found: 2026-11-09 OpenAlex "digital SI units machine-readable metrology"
- areas: P0-12, P0-06
- summary: Develops the metrology-information layer (M-Layer) proposal toward a concrete model: a value written as number + unit is extended with an "aspect" identifier
  (generalised quantity kind) so machines can tell, for example, length from other quantities of the same unit; each aspect can map to one unprefixed unit so software carries number + aspect only.
  Core dataset "Aspects" (AspectID as a lightweight persistent identifier, e.g. a DOI-structured registry entry; name; symbol; definition or pointer to a unique reference point; scale type),
  with optional datasets for quantity and unit systems (including past and future SI versions), units with symbolic conversion functions, scale types and allowed operations
  (ratio, interval, cyclic, logarithmic, ordinal, nominal), base dimensions and aspect relations (equations).
  Argues measurand-level metadata (e.g. NCSL International measurement-information-infrastructure taxons such as Measure.Length.Diameter.Outside) are still needed to match results to
  specifications, capabilities and certificates automatically.
- concepts: M-Layer; aspect; scale and scale type; aspect identifier as PID; symbolic unit conversion; measurement information infrastructure (MII); measurand taxonomy (taxons);
  distributed registries; FAIR resource.
- inputs/outputs: quantity value + aspect ID -> unambiguous machine-actionable value; registries -> conversions and rendering.
- stated-limitations: model still fluid; prototype in progress; aspect qualifiers (e.g. influence quantities) not covered.
- follow-up: NCSL International MII measurand taxonomy; Hall & Kuster M-Layer papers (Measurement: Sensors 2021/2022).

### si-reference-point_bipm_2026
- cite: BIPM / CIPM Forum on Metrology and Digitalization (2024–2026). SI Reference Point, version 1.0.0 (first stable release announced 2026-06-18): knowledge graphs (TTL) of the SI Brochure, documentation and web services. Repository TheBIPM/SI_Digital_Framework, commit 9fbe531 (2026-06-11); services https://si-digital-framework.org/SI
- lang: en (labels en/fr)
- type: standard (machine-readable reference data of an intergovernmental body)
- tier: T1
- copyright: OL:CC-BY-3.0-IGO (repository file LICENCE)
- read-copy: clone clones/github.com__TheBIPM__SI_Digital_Framework (SI_Reference_Point/docs/README.md, vocabulary.md, knowledge_graphs/); announcement https://www.bipm.org/en/-/2026-06-18-the-first-stable-version-of-the-si-reference-point
- found: 2026-11-09 WebSearch "BIPM SI Reference Point SI Digital Framework"; scope note (CGPM 2026 Resolution 3)
- areas: P0-12, P0-06
- summary: Machine-actionable encoding of the SI Brochure as interlinked OWL/SKOS knowledge graphs in five pillars: SI/units (base units, 22 special-named units, non-SI units accepted for use,
  compound units incl. examples from the KCDB), SI/prefixes, SI/decisions (CGPM/CIPM decisions), constants (the 7 defining constants) and quantities (base and example quantities, KCDB quantities).
  Data model (T-box "si") has MeasurementUnit with subclasses SIBaseUnit, SISpecialNamedUnit, nonSIUnit and CompoundUnit (PrefixedUnit, UnitMultiple, UnitPower, UnitProduct);
  Definition objects carry defining resolution, constant, equation, text, start/end validity and previous/next definition, so historical unit definitions are versioned;
  QuantityKind with compound forms; Constant with value, unit and datatype. Every entity has a resolvable URI used as a persistent identifier (e.g. .../SI/units/metre).
  Access by web pages, a REST API documented in Swagger (JSON, XML or TTL by Accept header), a SPARQL endpoint, and a tool to encode and parse prefixed and combined units (µm, m s-1).
  Further graphs in the repository: KCDB service-category classifications per Consultative Committee (e.g. length: dimensional metrology, gauge blocks, CMM, CMM artefacts, form, complex geometry,
  thermal expansion artefact) and supporting graphs of responsible bodies (CGPM, CIPM, CCTF).
  Stated purposes include digital metrological traceability and harmonisation of digital calibration certificates and digital reference-material certificates.
- concepts: SI Reference Point (SIRP); SI Digital Framework; FORUM-MD; knowledge graph; T-box/A-box; unit PID (URI); time-valid unit definitions; KCDB service categories; SPARQL; QUDT/UnitsML alignment.
- inputs/outputs: unit string or URI -> authoritative unit entity, definition and conversions; KCDB category URIs for classifying calibration services.
- stated-limitations: documentation still labels parts as beta and open for comment; quantity list to be extended to all KCDB quantities; links to external vocabularies (IEV, IUPAC Gold Book) planned.
- implementations-mentioned: web service and API at si-digital-framework.org; a commercial graph-database desktop tool suggested for browsing (fact only).
- follow-up: cgpm-2026-resolution3-digital-transformation_bipm_2026 (P0-11); non-si-units-digital-system_valdes_2024; Semantic SI ontology (Jordan et al. 2025, doi:10.5220/0013707600004000).

## Signing, sealing and time-stamping of quality documents (handed over from P0-11)

### xml-signature-syntax-processing-1-1_w3c_2013
- cite: Eastlake, D.; Reagle, J.; Solo, D.; Hirsch, F.; Roessler, T.; Yiu, K. (eds.) (2013). XML Signature Syntax and Processing Version 1.1. W3C Recommendation, 11 April 2013. https://www.w3.org/TR/xmldsig-core1/
- lang: en
- type: standard
- tier: T1
- copyright: FR (W3C document licence; © IETF Trust & W3C, document use rules)
- read-copy: https://www.w3.org/TR/xmldsig-core1/ (library/xml-signature-syntax-processing-1-1_w3c_2013.html, .txt)
- found: 2026-11-09 snowball from dcc-xsd_ptb_2024 (P0-05: DCC imports the W3C XML Signature schema; ds:Signature optional child of the DCC root)
- areas: P0-12, P0-11, P0-05
- summary: The signature syntax used inside DCC, DRMD and D-CoC XML. A ds:Signature holds SignedInfo (canonicalisation method, signature method, one or more References each with URI,
  optional Transforms, DigestMethod and DigestValue), SignatureValue, optional KeyInfo (key values, X.509 data, retrieval methods) and optional Object elements (Manifest, SignatureProperties).
  Generation: transform and digest each referenced object, build SignedInfo, canonicalise it and sign; core validation: re-digest each reference and compare, then verify SignatureValue over canonical SignedInfo.
  Enveloped, enveloping and detached signatures are possible; the enveloped-signature transform removes the signature from the signed document.
  Algorithm table with required/recommended/discouraged status: SHA-256 required, SHA-1 discouraged; RSA-SHA256 and ECDSA-SHA256 required; Canonical XML 1.0/1.1 and Exclusive C14N.
  Security considerations stress "what is signed" (transforms and canonicalisation decide what a signature covers; only what is signed is secure; "see what is signed").
- concepts: XML-DSig; SignedInfo; Reference; Transform; canonicalisation (C14N, exclusive C14N); enveloped/enveloping/detached signature; KeyInfo; X509Data; Manifest; SignatureProperties; core validation vs reference validation.
- inputs/outputs: XML document (or any referenced data) + private key -> signed XML; signed XML + certificate -> validity result.
- stated-limitations: trust in keys (certificate path validation, revocation, time) is outside the specification; profiles such as XAdES add these.
- follow-up: XAdES (ETSI EN 319 132-1); XML Signature 2.0 note; RFC 3161 time-stamps.

### xades-baseline-signatures-en-319-132-1_etsi_2024
- cite: ETSI EN 319 132-1 V1.3.1 (2024-07). Electronic Signatures and Trust Infrastructures (ESI); XAdES digital signatures; Part 1: Building blocks and XAdES baseline signatures (current; earlier V1.1.1 2016, V1.2.1 2022)
- lang: en
- type: standard
- tier: T1
- copyright: FR (free download from ETSI; © ETSI, reproduction needs written permission)
- read-copy: https://www.etsi.org/deliver/etsi_en/319100_319199/31913201/01.03.01_60/en_31913201v010301p.pdf (library/xades-baseline-signatures-en-319-132-1_etsi_2024.pdf, 77 pp.)
- found: 2026-11-09 snowball from dcc-industrial-application_nummiluikki_2023 (P0-05: XAdES organisation seals on DCCs); ETSI deliver directory listing
- areas: P0-12, P0-11
- summary: Profiles XML-DSig into XAdES by adding signed and unsigned "qualifying properties" in a QualifyingProperties container referenced from the signature.
  Signed properties include SigningTime, SigningCertificateV2 (digest of the signer's certificate), CommitmentTypeIndication (e.g. proof of origin, approval), DataObjectFormat (MIME type of signed data),
  SignatureProductionPlaceV2, SignerRoleV2 (claimed or certified role), data-object time-stamps, SignaturePolicyIdentifier/SignaturePolicyStore.
  Unsigned properties include SignatureTimeStamp, CertificateValues and RevocationValues (validation material), TimeStampValidationData, ArchiveTimeStamp and countersignatures.
  Defines four cumulative baseline levels: B-B (basic signed properties), B-T (trusted time-stamp proving existence of the signature at a time), B-LT (all certificates and revocation data needed
  for validation embedded), B-LTA (archive time-stamps renewed over time so validation remains possible after certificates expire or algorithms weaken).
  Discusses canonicalisation pitfalls when signing document sub-trees (Canonical XML 1.0 vs 1.1 vs exclusive).
  Creation, augmentation and validation procedures are in EN 319 102-1; guidance in TR 119 100.
- concepts: XAdES; qualifying properties; SigningCertificateV2; CommitmentTypeIndication; SignerRoleV2; signature policy; baseline levels B-B/B-T/B-LT/B-LTA; long-term validation (LTV);
  archive time-stamp; countersignature; electronic seal vs signature (regulatory context: EU eIDAS).
- inputs/outputs: XML document + signing certificate (+ time-stamp authority, revocation data) -> XAdES signature at a chosen level.
- stated-limitations: validation procedures out of scope; long-term preservation beyond B-LTA needs extra techniques (EN 319 102-1, TS 119 511/512 cited).
- follow-up: ETSI EN 319 102-1 (signature validation procedures); ETSI EN 319 142-1 (PAdES, for PDF/A-3 DCC containers); ETSI TS 119 312 (cryptographic suites); RFC 3161; eIDAS regulation.

### signature-validation-procedures-en-319-102-1_etsi_2024
- cite: ETSI EN 319 102-1 V1.4.1 (2024-06). Electronic Signatures and Trust Infrastructures (ESI); Procedures for Creation and Validation of AdES Digital Signatures; Part 1: Creation and Validation (current)
- lang: en
- type: standard
- tier: T1
- copyright: FR (free download from ETSI; © ETSI)
- read-copy: https://www.etsi.org/deliver/etsi_en/319100_319199/31910201/01.04.01_60/en_31910201v010401p.pdf (library/signature-validation-procedures-en-319-102-1_etsi_2024.pdf, 88 pp.)
- found: 2026-11-09 snowball from xades-baseline-signatures-en-319-132-1_etsi_2024 (scope clause)
- areas: P0-12, P0-11
- summary: Format-independent procedures to create AdES signatures (XAdES, CAdES, PAdES) and to decide whether a signature is technically valid, driven by creation, augmentation and validation policies.
  Defines signature classes by verifiability over time: basic signature (valid while certificates are neither revoked nor expired), signature with time, signature with long-term validation material,
  and signature providing long-term availability and integrity of validation material; matching validation processes (basic, with time and LTV material, with archival data/past-signature validation).
  The validation report gives one of three main status indications, TOTAL-PASSED, TOTAL-FAILED or INDETERMINATE, with sub-indications explaining failures (e.g. revoked, expired, no proof of existence).
- concepts: AdES; signature creation/augmentation/validation policy; basic signature; LTV; proof of existence; validation report; TOTAL-PASSED / TOTAL-FAILED / INDETERMINATE; chain building and revocation checking at a reference time.
- inputs/outputs: signed document + trust anchors + policy (+ time-stamps, revocation data) -> validation status with sub-indication and report.
- stated-limitations: key generation, algorithm selection, data formats and legal interpretation out of scope.
- follow-up: ETSI TS 119 102-2 (validation report format); ETSI TS 119 312 (cryptographic suites); ETSI TS 119 511/512 (preservation services).

### pades-baseline-signatures-en-319-142-1_etsi_2024
- cite: ETSI EN 319 142-1 V1.2.1 (2024-01). Electronic Signatures and Infrastructures (ESI); PAdES digital signatures; Part 1: Building blocks and PAdES baseline signatures (current; V1.3.0 draft listed 2026)
- lang: en
- type: standard
- tier: T1
- copyright: FR (free download from ETSI; © ETSI)
- read-copy: https://www.etsi.org/deliver/etsi_en/319100_319199/31914201/01.02.01_60/en_31914201v010201p.pdf (library/pades-baseline-signatures-en-319-142-1_etsi_2024.pdf, 24 pp.)
- found: 2026-11-09 snowball from xades-baseline-signatures-en-319-132-1_etsi_2024; relevant to pdfa3-dcc_boschung_2021 (P0-05: DCC embedded in PDF/A-3)
- areas: P0-12, P0-11
- summary: Signature profile for PDF documents (ISO 32000 signatures with a CAdES-equivalent encoding), with the same four cumulative baseline levels (B-B, B-T, B-LT, B-LTA) as XAdES.
  Adds a Document Security Store (DSS) dictionary, with per-signature VRI entries, to carry certificates, OCSP responses and CRLs inside the PDF, and document time-stamps added by incremental updates
  so long-term validation material can be refreshed without invalidating earlier signatures.
- concepts: PAdES; PDF signature; Document Security Store (DSS); VRI; document time-stamp; incremental update; baseline levels.
- inputs/outputs: PDF (e.g. PDF/A-3 with an embedded XML certificate) + signing certificate -> signed PDF with embedded validation data.
- stated-limitations: creation and validation procedures in EN 319 102-1.
- follow-up: iso-19005-pdfa_iso_2020 (P0-11); pdfa3-dcc_boschung_2021 (P0-05).

### time-stamp-protocol-rfc3161_adams_2001
- cite: Adams, C.; Cain, P.; Pinkas, D.; Zuccherato, R. (2001). Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP). RFC 3161, IETF (Proposed Standard; updated by RFC 5816 (2010, ESSCertIDv2); later updates not checked). doi:10.17487/RFC3161
- lang: en
- type: standard
- tier: T1
- copyright: FR (IETF Trust; RFC text freely available)
- read-copy: https://www.rfc-editor.org/rfc/rfc3161.txt (library/time-stamp-protocol-rfc3161_adams_2001.txt); RFC 5816 abstract read
- found: 2026-11-09 snowball from xades-baseline-signatures-en-319-132-1_etsi_2024 (time-stamp tokens in B-T and B-LTA levels)
- areas: P0-12, P0-11
- summary: Protocol by which a Time-Stamping Authority (TSA) proves that a datum existed before a given time: the requester sends only a hash (MessageImprint) of the data, optional policy OID and nonce;
  the TSA returns a signed TimeStampToken (CMS SignedData) whose TSTInfo holds the policy, the same message imprint, a serial number, genTime, optional accuracy, ordering flag, nonce and TSA name.
  Lists TSA requirements (trustworthy time source, no identification of the requester needed, signing key dedicated to time-stamping with the critical extended key usage).
  RFC 5816 allows the TSA signer certificate to be identified with SHA-2 hashes (ESSCertIDv2) instead of SHA-1.
- concepts: time-stamp token; TSA; MessageImprint; TSTInfo; genTime; accuracy; nonce; policy OID; proof of existence; long-term re-time-stamping.
- inputs/outputs: hash of a document (e.g. a DCC or inspection report) -> signed time-stamp token.
- stated-limitations: TSA trust and time-source quality are policy matters; token validity depends on the TSA certificate and algorithms over time (addressed by re-time-stamping, cf. B-LTA).
- follow-up: ETSI EN 319 422 (time-stamping profile); xades-baseline-signatures-en-319-132-1_etsi_2024.

### verifiable-credentials-data-model-2-0_w3c_2025
- cite: Sporny, M.; Thibodeau Jr, T.; Herman, I.; Cohen, G.; Jones, M. B. (eds.) (2025). Verifiable Credentials Data Model v2.0. W3C Recommendation, 15 May 2025. https://www.w3.org/TR/vc-data-model-2.0/
- lang: en
- type: standard
- tier: T1
- copyright: FR (W3C document licence)
- read-copy: https://www.w3.org/TR/vc-data-model-2.0/ (library/verifiable-credentials-data-model-2-0_w3c_2025.html, .txt)
- found: 2026-11-09 snowball from digital-reference-material-document_prellwitz_2025 (P0-05: discusses W3C verifiable credentials for DRMD trust)
- areas: P0-12, P0-11
- summary: JSON-LD data model for tamper-evident claims in a three-party ecosystem: an issuer issues a credential about a subject, a holder stores it and derives presentations, a verifier checks them;
  a verifiable data registry holds identifiers, keys and schemas.
  Core properties: @context, id, type, issuer, credentialSubject, validFrom/validUntil, credentialStatus (revocation/suspension lists), credentialSchema, name/description,
  plus advanced features: relatedResource with digests (integrity of linked files), evidence, termsOfUse, refreshService, and zero-knowledge/selective disclosure.
  Securing is separated from the model: embedded proofs (Data Integrity) or enveloping proofs (JOSE/COSE, SD-JWT) are defined in companion specifications.
  Includes privacy (correlation, minimal disclosure), security and validation considerations, and the trust model (verifier decides whom to trust).
- concepts: verifiable credential; verifiable presentation; issuer/holder/verifier; verifiable data registry; credentialStatus; credentialSchema; relatedResource digest;
  securing mechanism (Data Integrity, JOSE/COSE); validity period; selective disclosure.
- inputs/outputs: issuer claims (e.g. a certificate's statements) -> signed JSON-LD credential; credential + trust policy -> verification result.
- stated-limitations: the model does not decide trust in issuers; securing mechanisms are specified elsewhere.
- follow-up: W3C Decentralized Identifiers (DID) v1.0; Securing Verifiable Credentials using JOSE and COSE; Bitstring Status List; EU digital identity wallet (eIDAS 2.0).

## Asset Administration Shell, identifiers and digital product passports

### aas-metamodel-idta-01001_idta_2026
- cite: Industrial Digital Twin Association (2025/2026). Specification of the Asset Administration Shell — Part 1: Metamodel, IDTA-01001, version 3.2 (Antora source in repository admin-shell-io/aas-specs-metamodel, commit ecd1912 of 2026-07-20; schemas in XSD, JSON Schema and RDF/SHACL). Related international standard: IEC 63278-1:2023 (structure) and IEC 63278-2 (metamodel).
- lang: en
- type: standard (consortium specification)
- tier: T2
- copyright: OL:CC-BY-4.0 (LICENSE.txt and per-file SPDX headers)
- read-copy: clone clones/github.com__admin-shell-io__aas-specs-metamodel (documentation/IDTA-01001/modules/ROOT/pages/: spec-metamodel/overview.adoc, submodel-elements.adoc, annex/general.adoc, annex/dpp.adoc)
- found: 2026-11-09 snowball from idta-02065-digital-quality-documents_idta_2026 (P0-05) and diconde-asset-administration-shell_leinenbach_2026 (P0-04)
- areas: P0-12, P0-04, P0-05
- summary: Metamodel underlying all IDTA submodel templates (including the quality submodels in P0-05). One AAS represents exactly one asset, either a type asset or an instance asset
  (assetKind), may reference the AAS it was derived from, carries a globalAssetId (IRI, recommended once released; format per IEC 61406, e.g. read from a QR code or RFID) and any number of
  specificAssetIds (serial number, manufacturer or customer part IDs). AAS, submodels and concept descriptions are globally identifiable (IRI/URL, IRDI per ISO 29002-5/ISO/IEC 11179-6, or custom IDs such as UUIDs);
  other elements have local idShorts. Submodels contain submodel elements: Property, MultiLanguageProperty, Range, Blob, File, ReferenceElement, (Annotated)RelationshipElement, Entity,
  SubmodelElementCollection, SubmodelElementList, Operation, Capability, BasicEventElement; each can carry a semanticId (e.g. ECLASS/IEC CDD IRDI) and qualifiers.
  Describes submodel templates vs instances, matching strategies for semantic identifiers and references.
  The v3.2 annex "Digital Product Passport" maps the CEN/CENELEC JTC 24 DPP standards (EN 18216 data exchange protocols, EN 18219 unique identifiers, EN 18220 data carriers, EN 18221 storage and
  persistence, EN 18222 APIs, EN 18223 system interoperability, EN 18239 access rights and EN 18246 authentication/integrity, the last two not yet released) onto the AAS: an AAS is not itself a DPP,
  but a DPP JSON document is derived from an AAS whose submodels carry the required data points plus a DPP-metadata submodel; the battery passport (IDTA-02035 series) is the worked example.
- concepts: Asset Administration Shell (AAS); type vs instance asset; globalAssetId; specificAssetId; IRI/IRDI/custom identifiers; submodel; submodel template; semanticId; concept description;
  data specification IEC 61360; AASX package (Part 5); DPP derivation; EN 18219/18223; modular reuse of type-level submodels by instance AAS.
- inputs/outputs: asset data organised as submodels -> AAS serialised in XML, JSON, RDF, or AASX package; AAS -> DPP document.
- stated-limitations: DPP annex is one recommended pathway; two DPP standards not yet released at writing.
- implementations-mentioned: schema validation scripts in repository (no further inspection).
- follow-up: IDTA-01002 (API), IDTA-01005 (AASX package format); IDTA 02004 Handover Documentation; IDTA 02006 Digital Nameplate; IEC 61406-1 (identification link); EN 18219/EN 18223 (PW, check public pages).

### iec-61406-1-identification-link_iec_2022
- cite: IEC 61406-1:2022 Identification Link — Part 1: General requirements (edition 1, 2022-09, IEC TC 65/SC 65E; current; edition 2 in development per a national project listing; EN IEC 61406-1 adopted; formerly DIN SPEC 91406)
- copyright: PW
- scope: Minimum requirements for a globally unique identification of physical objects that at the same time is a link to the object's digital information ("Identification Link", IL);
  the IL string has the format of a URL and is attached machine-readably as a 2D symbol or NFC tag. Applies to objects supplied by the manufacturer as individual units that already have a unique manufacturer identity;
  does not regulate nameplate content or layout.
- governs: The physical-to-digital identifier that can tie a scanned part, a reference artefact or an instrument to its AAS, certificates and results (AAS globalAssetId format per aas-metamodel-idta-01001_idta_2026).
- related: aas-metamodel-idta-01001_idta_2026; IEC 61406-2 (types/models, lots, batches); ISO/IEC 15459 (unique identifiers); GS1 Digital Link; EN 18219 (DPP unique identifiers).
- source-of-info: https://iteh.es/catalog/standards/iec/46fb4519-73ad-47c4-9ebe-ad2da74240b5/iec-61406-1-2022 ; https://dps.gov.al/en/project/show/iec:proj:104621 ; https://webstore.iec.ch/en/publication/67673 (WebSearch snippets 2026-11-09)
- purchase: IEC webstore and national bodies; price not checked on 2026-11-09.

### en-18219-dpp-unique-identifiers_cen_2026
- cite: EN 18219:2026 Digital product passport — Unique identifiers (CEN/CENELEC JTC 24; edition 1; current; STN EN 18219 published 2026-08; 60 pp.)
- copyright: PW
- scope: Principles, requirements and guidelines for unique product identifiers, unique economic-operator identifiers and unique facility identifiers used in digital product passports,
  covering global uniqueness, persistence, syntax, granularity, interoperability and openness; product identifiers at three granularity levels (model, batch, individual item);
  describes identification schemes with issuing agencies, self-issuing systems or both.
- governs: Persistent identification of a product type, batch or serial item, the level at which an FAI or CT inspection result would be attached in a passport.
- related: EN 18216 (data exchange protocols), EN 18220 (data carriers), EN 18221 (storage, archiving, persistence), EN 18222 (APIs), EN 18223 (system interoperability), EN 18239 and EN 18246 (security, authentication; in preparation);
  Regulation (EU) 2024/1781 (ESPR, blocked:BW); iec-61406-1-identification-link_iec_2022; aas-metamodel-idta-01001_idta_2026 (DPP annex).
- source-of-info: https://normy.normoff.gov.sk/norma/142901/ (Slovak portal API, 2026-11-09)
- purchase: national standards bodies (STN online purchase available); price not checked.

### en-18223-dpp-system-interoperability_cen_2026
- cite: EN 18223:2026 Digital Product Passport — System interoperability (CEN/CENELEC JTC 24; edition 1; current; STN EN 18223 published 2026-08; 28 pp.)
- copyright: PW
- scope: Semantic description of a product including its properties and lifecycle aspects; a common information model for data-dictionary systems; metadata models and formats for exchange
  and for integrating dictionaries; rules for using these metadata models when building product-group-specific data models and dictionaries; technical and organisational interoperability, following layered interoperability.
  EN 18216 (same series) sets JSON as the syntax for DPP data exchange (per the AAS DPP annex), with XML and JSON-LD by content negotiation.
- governs: Data model and dictionary layer for passport content, including any quality or conformity data a product-group regulation may require.
- related: en-18219-dpp-unique-identifiers_cen_2026; aas-metamodel-idta-01001_idta_2026 (maps EN 18223 to the AAS); IEC 61360 / ECLASS dictionaries.
- source-of-info: https://normy.normoff.gov.sk/norma/142905/ ; https://normy.normoff.gov.sk/norma/142900/ (EN 18216 scope) (Slovak portal API, 2026-11-09)
- purchase: national standards bodies; price not checked.

### persistent-identification-instruments_stocker_2020
- cite: Stocker, M.; Darroch, L.; Krahl, R.; Habermann, T.; Devaraju, A.; Schwardmann, U.; D'Onofrio, C.; Häggström, I. (2020). Persistent Identification of Instruments. Data Science Journal 19:18. doi:10.5334/dsj-2020-018
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://datascience.codata.org/articles/10.5334/dsj-2020-018 (publisher HTML; library/persistent-identification-instruments_stocker_2020.html, .txt)
- found: 2026-11-09 OpenAlex "persistent identification of instruments PIDINST"
- areas: P0-12, P0-11
- summary: Research Data Alliance working group result: globally unique, persistent, resolvable identifiers for instrument instances so that data can be traced to the instrument
  (and, through its metadata, to configuration and calibration questions). From 10 use cases, 43 metadata properties were collected; common ones are persistent identifier, name, description,
  instrument type, owner, manufacturer and date. The PIDINST schema adds model, related identifiers (e.g. papers, previous version), alternate identifiers (serial number) and measured variables.
  Prototyped on two PID infrastructures: DataCite DOIs (mapping to DataCite schema 4.3; gaps found: no "Instrument" resource type, no model/series property, no "was used in" relation) and
  ePIC Handles with a typed data-type registry and small metadata in the Handle record; tested with a synchrotron facility and an oceanographic data centre.
- concepts: PIDINST; instrument instance PID; DOI vs Handle; DataCite metadata schema mapping; ePIC data type registry; PID information types; landing page; related identifiers.
- inputs/outputs: instrument metadata -> resolvable PID with landing page and machine-readable record.
- stated-limitations: serial number only as alternate identifier (hard to search); measured-variable field vague free text; detailed configuration and calibration metadata out of scope of the core schema.
- follow-up: PIDINST schema updates (zenodo 23708213, 23709267, 2026); Persistent Hardware Descriptors (zenodo 20540892); PIDs for instruments and facilities review (doi:10.7191/jeslib.964).

## Machine-readable standards (SMART standards)

### digitizing-standardization-scenarios-idis_din-dke_2021
- cite: Czarny, D. A.; Diemer, J.; Schacht, M.; Bülow, G.; Noll, M.; Lochner, D.; Gayko, J.; Pervin, J. N.; Rauh, P.; Diedrich, C. (2021). Scenarios for Digitizing Standardization and Standards. White paper of the Initiative Digital Standards (IDiS), DIN e.V. and DKE, June 2021 (English translation of the German original).
- lang: en (German original)
- type: report
- tier: T3 (standards-body white paper, not peer reviewed)
- copyright: FR (no licence or use restriction stated in the document)
- read-copy: https://www.dke.de/resource/blob/2272802/facc9bde1806e2194a3d26a60c79bf77/idis-whitepaper-1-en---download-data.pdf (library/digitizing-standardization-scenarios-idis_din-dke_2021.pdf, 28 pp.)
- found: 2026-11-09 WebSearch "SMART standards IEC ISO machine-applicable machine-interpretable levels"
- areas: P0-12, P0-03
- summary: Describes the IEC (SG12-originated) utility model for digital standards and extends it to six levels: 0 not machine-processable (paper), 1 machine-visualisable digital document (PDF, Word),
  2 machine-readable document with content and structure separated (XML, e.g. NISO-STS), 3 machine-readable and -executable content (granular information units semantically tagged,
  stipulations such as requirements and recommendations identifiable and exportable to requirements-management systems), 4 machine-interpretable content (information models linking
  standard content with implementation information so machines apply it directly, e.g. conformity checks), 5 machine-controllable, self-optimising content (visionary).
  For each level it gives scenarios for content creation, management, delivery and usage; names building blocks such as XML authoring, Content-as-a-Service, property repositories
  (e.g. IEC CDD, ECLASS), ReqIF for requirements and RDF, and a NISO Standards Specific Ontology effort.
- concepts: SMART standards (Standards Machine Applicable, Readable and Transferable); utility/maturity model levels 0–5; NISO-STS; granularity/fragments; provision types (requirement, recommendation, permission);
  Content-as-a-Service; ReqIF; property repositories; machine-interpretable conformity checking.
- inputs/outputs: standard text -> XML -> tagged, granular, semantically linked content -> machine-executable rules.
- stated-limitations: white paper with scenarios; levels 4–5 largely prospective at the time.
- follow-up: ISO/IEC SMART programme pages (iso.org/smart); DKE/DIN IDiS white papers II and III; SMART standards Procedia CIRP 2021 (doi:10.1016/j.procir.2021.05.025, BW); NISO-STS enrichment paper (FUP 2023).

### requirements-extraction-industrial-standards_deribaupierre_2021
- cite: de Ribaupierre, H.; Cutting-Decelle, A.-F.; Baumier, N.; Blumental, S. (2021). Automatic extraction of requirements expressed in industrial standards: a way towards machine readable standards? arXiv:2112.13091
- lang: en
- type: preprint
- tier: T3
- copyright: FR (arXiv preprint, default arXiv licence)
- read-copy: https://arxiv.org/pdf/2112.13091 (library/requirements-extraction-industrial-standards_deribaupierre_2021.pdf, 18 pp.)
- found: 2026-11-09 OpenAlex "SMART standards machine readable"
- areas: P0-12, P0-03
- summary: Industry-funded case study (grid operator, universities) on turning the requirements of one normative document (IEC 60376:2018, technical-grade SF6) into machine-processable form.
  Analyses sentence structure and the vocabulary of provisions; builds a concept dictionary and ontology manually and semi-automatically (semantic annotation and NLP);
  extracts and indexes requirement sentences separately from requirements held in tables, for later querying; compares with other machine-readable-standard approaches
  (CEN/CENELEC and IEC/ISO SMART initiatives).
  Concludes that normative wording is not neutral: vague qualifiers ("carefully", "certain", "deliberate") and implicit profession-specific knowledge block automatic interpretation,
  so requirement drafting would need to be aligned with the ISO/IEC Directives for machine use.
- concepts: machine readable standards (MRS); requirement extraction; NLP; ontology; concept dictionary; provisions in text vs tables; ISO/IEC Directives drafting rules.
- inputs/outputs: standard text -> annotated requirement sentences + ontology -> queryable requirement store.
- stated-limitations: single standard; relations to referenced standards not addressed.
- follow-up: digitizing-standardization-scenarios-idis_din-dke_2021.

### cgpm-2022-resolution2-digital-transformation_bipm_2022
- cite: CGPM (2022). Resolution 2 of the 27th meeting of the General Conference on Weights and Measures: On the global digital transformation and the International System of Units. BIPM. https://www.bipm.org/en/cgpm-2022/resolution-2
- lang: en
- type: standard (intergovernmental resolution)
- tier: T1
- copyright: FR (BIPM web page)
- read-copy: https://www.bipm.org/en/cgpm-2022/resolution-2 (library/cgpm-2022-resolution2-digital-transformation_bipm_2022.html, .txt)
- found: 2026-11-09 backward from cgpm-2026-resolution3-digital-transformation_bipm_2026 (P0-11)
- areas: P0-12, P0-06
- summary: Predecessor of CGPM 2026 Resolution 3 (P0-11). States that confidence in measurement comparability will require a full digital representation of the SI, with robust, unambiguous,
  machine-actionable representations of units, values and uncertainties, and asks the CIPM to develop an SI Digital Framework with: a globally accepted digital SI usable in data-exchange standards
  while compatible with non-digital practice; use of digital certificates within the existing infrastructure for recognition of calibration and measurement capabilities (CIPM MRA);
  FAIR principles for metrological data and metadata; and recognition by other communities of metrological traceability of data.
  Invites NMIs, RMOs and quality-infrastructure organisations (standardisation, accreditation, conformity assessment, market surveillance; ISO, IEC, OIML, ILAC, CODATA named) to join.
- concepts: SI Digital Framework; machine-actionable units, values and uncertainties; digital certificates; CIPM MRA; FAIR metrological data; quality infrastructure; anchor of trust.
- related: cgpm-2026-resolution3-digital-transformation_bipm_2026 (P0-11); si-reference-point_bipm_2026.

### joint-statement-intent-digital-transformation_bipm_2025
- cite: Knaak, (initial unknown) et al. (2025). Joint Statement of Intent on the Digital Transformation in the International Scientific and Quality Infrastructure. Poster, BIPM 150th anniversary symposium. doi:10.59161/lhhx6388
- lang: en
- type: web (poster)
- tier: T3
- copyright: FR (no licence stated)
- read-copy: https://thebipm150.org/wp-content/uploads/formidable/12/BIPM150-JSI.pdf (library/joint-statement-intent-digital-transformation_bipm_2025.pdf, 1 p.)
- found: 2026-11-09 OpenAlex "SI digital framework"
- areas: P0-12
- summary: Summarises the Joint Statement of Intent (JSI) signed by CIE, CIPM (for BIPM), CODATA, IEC, ILAC, IMEKO, ISC, ISO, NCSLI and OIML to support development, implementation and promotion of the
  SI Digital Framework, as part of the CIPM / FORUM-MD initiative toward a world-wide uniform and secure data-exchange format based on the SI, with mutual information exchange on digital standards
  and support for developments such as the SI Reference Point.
- concepts: JSI; FORUM-MD; SI Digital Framework governance; standards bodies and accreditation (ISO, IEC, ILAC) aligned with the digital SI.
- stated-limitations: poster; the JSI text itself not read.
- follow-up: JSI text on bipm.org; si-reference-point_bipm_2026.

### dcc-modifications-tracking-viewing_galpin_2023
- cite: Galpin, V.; Smith, I.; Hippolyte, J.-L. (2023). Tracking and viewing modifications in digital calibration certificates. Acta IMEKO 12(1), article 11, 1–7. doi:10.21014/actaimeko.v12i1.1407 (extended version of IMEKO TC6 M4Dconf 2022 paper doi:10.21014/tc6-2022.024)
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0
- read-copy: https://acta.imeko.org/index.php/acta-imeko/article/download/1407/2791 (publisher version; library/dcc-modifications-tracking-viewing_galpin_2023.pdf)
- found: 2026-11-09 OpenAlex "digital calibration certificate"
- areas: P0-12, P0-11
- summary: University and NMI prototype that stores DCC XML (schema 3.1.2) in a relational database in a schema-agnostic way, labelling each node with the Dynamic Dewey (DDE) scheme
  (two tables: nodes and attributes), and adds transaction-time temporal columns so every change is kept rather than overwritten.
  The web interface shows the current certificate, its state at a past date-time, and differences between two versions, with collapsible subtrees highlighting changed parts.
  Frames this as provenance: laboratories must compare successive calibrations of the same artefact both in data (new results) and in provenance (e.g. a different signatory),
  as ISO/IEC 17025 requires preserving methods, software, equipment and staff information.
  Notes that schema-agnostic storage survived a DCC schema version change, which also revealed a missing compulsory element in the test certificate.
- concepts: temporal database (transaction time vs valid time); Dynamic Dewey labelling; schema-agnostic XML storage; certificate versioning and diff; provenance of calibration data;
  tierless language with language-integrated query (Links).
- inputs/outputs: successive DCC XML versions -> versioned store -> as-of views and diffs.
- stated-limitations: single-certificate prototype; editing, schema validation, signing, multi-certificate comparison and who/what-software provenance left for future work.
- implementations-mentioned: Links programming language (open source, University of Edinburgh) with PostgreSQL.
- follow-up: prov-data-model_w3c_2013 (P0-11); machine-readable-certificates-iso17000_krah_2024 (revision number / first certificate fields).

## Digital quality infrastructure: concepts and cross-pillar architecture

### quality-infrastructure-digital-age_eichstaedt_2022
- cite: Eichstädt, S.; Hutzschenreuter, D.; Niederhausen, J.; Neumann, J. (2022). The quality infrastructure in the digital age: beyond machine-readable documents. IMEKO TC6 International Conference on Metrology and Digital Transformation (M4Dconf 2022), Berlin. doi:10.21014/tc6-2022.042
- lang: en
- type: conference
- tier: T2
- copyright: FR (IMEKO proceedings, free to read; no licence stated in the text)
- read-copy: https://www.imeko.org/publications/tc6-2022/IMEKO-TC6-2022-042.pdf (publisher version; library/quality-infrastructure-digital-age_eichstaedt_2022.pdf, 4 pp.)
- found: 2026-11-09 OpenAlex "digital SI units machine-readable metrology"
- areas: P0-12
- summary: PTB authors map the standardisation community's digital-maturity levels (1 PDF, 2 XML, 3 machine-executable granular content, 4 machine-interpretable content with semantic context,
  5 machine-controllable content) onto all pillars of the quality infrastructure (metrology, standardisation, accreditation, conformity assessment, market surveillance).
  D-SI quantities and the DCC are placed at level 3 (granular tagged content); level 4 needs refType-style context metadata drawn from shared terminologies or ontologies
  (the VIM in its current form is noted as not machine-readable), domain good-practice representations (e.g. per measurand), and possibly RDF-based structures under an open-world approach.
  Argues context metadata must be interoperable between QI pillars and over the product lifecycle; e.g. tolerances from standards must be compatible with digital measurement representations.
  Discusses that automated and remote calibration may shift accreditation toward software, and that level 5 could mean automated compliance checking in market surveillance; mentions QI-Digital and the joint statement of QI organisations.
- concepts: quality infrastructure (QI) pillars; digital maturity levels 1–5; level-4 context metadata; refType; ontologies; open-world semantics; document-less QI; QI-Digital; cloud/API-based certificates.
- stated-limitations: conceptual outlook; no implementation.
- follow-up: digitizing-standardization-scenarios-idis_din-dke_2021 (the level model, ref [3]); QI-Digital publications; dcc-gauge-blocks-dkd-e-4-3_bartl_2024 (refTypes in practice).

### dcc-xml-validation-methods_soylevoktem_2023
- cite: Söylev Öktem, G.; Hackel, S.; Gloger, B.; Loewe, J.; Schönhals, S. (2023). Validation methods in the preparation of XML-based Digital Calibration Certificates (DCCs). IMEKO TC8, TC11 and TC24 Joint Conference, Madeira, pp. 60–64. doi:10.21014/tc8-2023.01
- lang: en
- type: conference
- tier: T2
- copyright: FR (IMEKO proceedings, free to read; no licence stated)
- read-copy: https://www.imeko.org/publications/tc8-2023/IMEKO-TC8-2023-01.pdf (publisher version; library/dcc-xml-validation-methods_soylevoktem_2023.pdf, 5 pp.)
- found: 2026-11-09 OpenAlex "digital calibration certificate"
- areas: P0-12, P0-05
- summary: PTB DCC team describes two validation layers for DCC XML. XSD schema validation catches structural errors: missing mandatory fields (certificate identifier, laboratory name),
  misspelt or misplaced elements, wrong data types (xs:string, xs:date, xs:dateTime, xs:boolean) and multiplicity.
  Schema validation cannot check logical or integrity constraints, e.g. that the begin performance date is not after the end performance date; such rules are written in Schematron (ISO standard),
  which evaluates XPath assertions in rule contexts grouped into patterns, with roles such as warning or error and messages from sch:assert / sch:report.
  PTB built a Schematron validation tool from open-source resources.
- concepts: XSD validation; Schematron; XPath assertion; rule context; pattern; assert vs report; role warning/error; integrity constraints; well-formedness.
- inputs/outputs: DCC XML + XSD + Schematron rules -> validation report.
- stated-limitations: short paper; rule set not published in the paper.
- follow-up: ISO/IEC 19757-3 (Schematron); dcc-gauge-blocks-dkd-e-4-3_bartl_2024 (good-practice sub-structures that rules could enforce); dcc-industrial-application_nummiluikki_2023 (P0-05: schema-valid DCCs still failing import).

## Digital reference-material certificates

### digital-nist-reference-materials_diniscamara_2023
- cite: Dinis Camara, W.; Choquette, S.; Delak, K.; Hanisch, R.; Long, B.; Phillips, M.; Ragland, J. M.; Rimmer, C. (2023). DIGITAL NIST: An examination of the obstacles and opportunities in the digital transformation of NIST's reference materials. Acta IMEKO 12(1), article 7, 1–4. doi:10.21014/actaimeko.v12i1.1403 (conference version doi:10.21014/tc6-2022.031)
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0
- read-copy: https://acta.imeko.org/index.php/acta-imeko/article/download/1403/2790 (publisher version; library/digital-nist-reference-materials_diniscamara_2023.pdf)
- found: 2026-11-09 OpenAlex "digital certificate of analysis reference material machine readable"
- areas: P0-12, P0-09
- summary: NIST pilot (2022) producing digital calibration reports and digital certificates of analysis for Standard Reference Materials (over 1100 SRMs in about 30 categories).
  Finds the DCC (built around ISO/IEC 17025) unsuitable for reference-material certificates (ISO 17034, ISO Guide 31 content) and calls for a separate schema compared afterwards with the DCC for reusable parts.
  Challenges listed: diverse certificate content; certificates that apply to a whole batch (between-unit homogeneity) vs serialised per-unit certificates (within-unit homogeneity) that are customer-private
  and need access control; values reported as single values, multiple values or DNA sequences; stakeholder demand for non-SI units (e.g. mils for coating thickness, percent);
  special characters; certificate revisions (150–200 updated per year) with links to historical versions and the need for users to hold the current version; figures and photos;
  human-readable versions still needed; on-the-fly unit conversion for search. Plans a data-curation tool and repository to generate certificates.
- concepts: digital reference material certificate (DRMC); certificate of analysis; ISO 17034; batch vs serialised certificate; certificate versioning; human-readable rendering; non-SI unit demand.
- stated-limitations: pilot in progress; schema not yet defined at writing.
- follow-up: digital-reference-material-document_prellwitz_2025 (P0-05, BAM DRMD); companion paper on NIST calibration services (doi:10.21014/tc6-2022.039); NIST measurement services paper (doi:10.21014/tc8-2023.02).

### dpp-standards-landscape_walshe_2023
- cite: Gayko, J.; Helfritz, B. (eds.); Walshe, R.; Farell, S.; Guth-Orlowski, S.; Rossetti, M.; Schrundner, R.; Poggiali, F.; Roedding, T.; Heemskerk, G.; Olsson, S.; Clark, J. (2023). Report of TWG Digital Product Passport: Landscape of Digital Product Passport Standards, V1.0. StandICT.eu 2026 (EU grant 101091933). Zenodo. doi:10.5281/zenodo.7728381
- lang: en
- type: report
- tier: T3 (EU coordination-action report, not peer reviewed)
- copyright: OL:CC-BY-4.0 (Zenodo record; report text: reuse authorised with acknowledgement)
- read-copy: https://zenodo.org/records/7728381 (library/dpp-standards-landscape_walshe_2023.pdf, 87 pp.)
- found: 2026-11-09 OpenAlex "XAdES calibration certificate signature" (unexpected hit)
- areas: P0-12
- summary: Landscape prepared for the European Commission ahead of the ESPR, listing 186 European/international standards and 78 from other SDOs relevant to digital product passports,
  grouped under seven standardisation needs: data carriers (2D codes, RFID, print quality); unique identifiers and their verification; link between physical product and digital representation
  (URL/URI-based or combined); access rights management (role-based access, rights expression, dataspace connectors); interoperability (semantics, exchange protocols, data models, calculation methods);
  data storage; and authentication, integrity, security and privacy (certificates and signatures, encryption).
  Entries include IEC 61406-1/-2, IEC 63278-1/-2/-3 (AAS), IEC 61360 parts (common data dictionary), ISO/IEC 15459 and 6523 (identifiers), ISO/IEC 11179 (metadata registries),
  W3C DIDs, VCs, DID resolution, VC integrity, ODRL, JSON-LD, OpenID for verifiable credentials, and a sector entry from aerospace (ASD S2000M).
  The relevance assessment is stated as a first, non-exhaustive view.
- concepts: DPP; ESPR; data carrier; unique identifier; product-to-digital link; access rights; dataspace; interoperability layers; verifiable credentials; DID.
- stated-limitations: first assessment; not aligned with the authoring groups of each standard; predates the EN 18216–18246 series.
- follow-up: en-18219-dpp-unique-identifiers_cen_2026; en-18223-dpp-system-interoperability_cen_2026; ISO/IEC 15459; GS1 Digital Link; W3C DID Core.

### idta-02099-1-digital-product-passport_idta_2026
- cite: Industrial Digital Twin Association (2026). IDTA 02099-1 Digital Product Passport — Part 1: Metadata, version 1.0.1 (2026-07-08; 1.0 released 2026-05-28). Submodel Template of the Asset Administration Shell. 24 pp.
- lang: en
- type: standard (consortium specification)
- tier: T2
- copyright: OL:CC-BY-4.0 (repository admin-shell-io/submodel-templates LICENSE.txt)
- read-copy: clone clones/github.com__admin-shell-io__submodel-templates (blob-less), file published/Digital Product Passport/Digital Product Passport Part-1/1/0/2/ (library/idta-02099-1-digital-product-passport_idta_2026.pdf)
- found: 2026-11-09 git ls-tree of admin-shell-io/submodel-templates (snowball from aas-metamodel-idta-01001_idta_2026 DPP annex)
- areas: P0-12
- summary: Submodel "DppMetadata" that, together with existing submodels, turns an AAS into an EN 18223-conformant DPP.
  Fields: digitalProductPassportId, uniqueProductIdentifier (mapped to AAS globalAssetId), granularity (Item/Model/Batch mapped to AAS assetKind Instance/Type/Batch),
  dppSchemaVersion, dppStatus, lastUpdate (EN 18223 has no explicit versioning, only last update), economicOperatorId, facilityId, and contentSpecificationIds listing the submodels
  that make up the passport (examples: nameplate, technical data, handover documentation, product condition, material composition, circularity; carbon footprint for the battery case).
  Explains value-only payloads and EN 18223 "compressed" vs "expanded" serialisations; type-level submodels can be reused by batch or item passports in the AAS, which EN 18223 itself does not support.
- concepts: DPP metadata; granularity item/batch/model; contentSpecificationIds; value-only serialisation; compressed vs expanded DPP; reuse of type-level data.
- inputs/outputs: AAS with submodels -> DPP JSON (EN 18223).
- stated-limitations: EN schema identifiers shown as placeholders ("ENXXX") as no formal identifier existed at writing; no submodel for quality/inspection evidence is named in the examples.
- follow-up: en-18223-dpp-system-interoperability_cen_2026; idta-02065-digital-quality-documents_idta_2026 (P0-05) as a candidate content specification; IDTA 02004 Handover Documentation.

### semantic-si-ontology_jordan_2025
- cite: Jordan, M.; Lanza, G.; Schönhals, S.; Auer, S. (2025). The Semantic SI Ontology: Engineering, Alignment, and Validation of a Semantic SI Model. Proc. IC3K 2025 (KEOD/KMIS), vol. 2, pp. 28–39. SCITEPRESS. doi:10.5220/0013707600004000
- lang: en
- type: conference
- tier: T2
- copyright: OL:CC-BY-NC-ND-4.0
- read-copy: https://www.scitepress.org/PublishedPapers/2025/137076/pdf/index.html (publisher HTML rendering of the PDF; library/semantic-si-ontology_jordan_2025.html, .txt)
- found: 2026-11-09 OpenAlex "SI digital framework"
- areas: P0-12, P0-06
- summary: PTB/TIB ontology (SIS) as the OWL counterpart of the D-SI XML schema, so quantity values, kind of quantity, SI unit and uncertainty in DCCs can be reasoned over and linked.
  Abstract class sis:QuantityValue (close match to the VIM "quantity value") with subclasses for real, complex and constant values; sis:MeasurementUncertainty split into univariate
  (e.g. ExpandedMU with coverage factor and probability, CoverageIntervalMU), multivariate (covariance-based) and lists of univariate uncertainties.
  Units and quantity kinds align with the SI Reference Point and QUDT. Describes the XSD-to-OWL transformation and its main loss: OWL has no native ordered sequence, so xs:sequence and xs:list order is lost
  and must be modelled explicitly. Validation chain: a Python tool generates OWL individuals from D-SI XML, SHACL shapes per class are checked with pySHACL, and OWL reasoners test consistency.
  Applications: the DCC ontology and the Metadata4Ing engineering-data ontology (whose numerical variables are to subclass sis:QuantityValue and reuse its uncertainty model).
- concepts: Semantic SI ontology (SIS); D-SI; XSD-to-OWL mapping; QuantityValue; MeasurementUncertaintyUnivariate/Multivariate; ExpandedMU; CoverageIntervalMU; SHACL; OWL reasoning; QUDT and SIRP alignment; Metadata4Ing; DCC ontology.
- inputs/outputs: D-SI XML -> RDF/OWL individuals -> SHACL validation report and reasoning results.
- stated-limitations: loss of ordering from XML lists; behaviour on large datasets and in distributed systems is future work.
- implementations-mentioned: pySHACL (open source); a Python generation toolchain (repository link given in the paper, not inspected).
- follow-up: si-reference-point_bipm_2026; dsi-guide_hutzschenreuter_2020 (P0-05); DCC ontology (gitlab.com/ptb/dcc ontology-dcc, cited in P0-05).

### cmm-hole-plate-dcc_lin_2023
- cite: Lin, M.-X.; Hsieh, T.-H. (2023). Geometric Error Parameterization of a CMM via Calibrated Hole Plate Archived Utilizing DCC Formatting. Applied Sciences 13(10):6344. doi:10.3390/app13106344
- lang: en
- type: journal
- tier: T1
- copyright: BW (publisher licence OL:CC-BY-4.0; MDPI is a known bot wall for automated clients, not tried; not read)
- read-copy: none (blocked)
- found: 2026-11-09 lead handed over by P0-05; metadata via Crossref
- areas: P0-12, P0-07, P0-09
- summary: Not read. Title indicates a calibrated hole plate used to parameterise CMM geometric errors, with the hole-plate calibration data archived in DCC format,
  i.e. a dimensional-artefact DCC of the same kind as CT reference objects (hole plates are also used for CT; see P0-09).
- follow-up: Manual download; compare with dcc-gauge-blocks-dkd-e-4-3_bartl_2024 and dcc-coordinate-metrology_janzen_2024.

### metrology-digitalisation-iiot-thesis_mustapaa_2022
- cite: Mustapää, T. (2022). Digitalisation of metrology for improving trustworthiness and management of measurement data in industrial IoT systems. Doctoral thesis, Aalto University, Doctoral Theses 139/2022. ISBN 978-952-64-0959-7. http://urn.fi/URN:ISBN:978-952-64-0959-7
- lang: en
- type: thesis-phd
- tier: T2
- copyright: FR (© author; no further terms on the repository record or in the PDF)
- read-copy: https://aaltodoc.aalto.fi/items/8d4e52fb-5067-4553-825b-adf6574d6dc2 (thesis repository; library/metrology-digitalisation-iiot-thesis_mustapaa_2022.pdf, 100 pp. summary part)
- found: 2026-11-09 lead handed over by P0-05; WebSearch "Mustapää doctoral thesis Aalto digital metrology"
- areas: P0-12, P0-05, P0-11
- summary: Compilation thesis (SmartCom-linked) on using DCC and D-SI to make industrial sensor data trustworthy. Three strands:
  (1) a method for data trustworthiness of IoT sensors in collaborative sensing using DCCs, D-SI and cryptographic identifiers;
  (2) a demonstrator on a smart overhead crane in which each measurement is collected over OPC UA, written as an XML measurement file, signed by an eIDAS signing service,
  hashed and anchored in a distributed ledger, then stored; on retrieval every record is re-validated against the ledger, and the DCCs of the instruments used can be inspected
  with their signatures and PKI details (traceability of a measurement record to calibrated instruments);
  (3) analysis of calibration data management in the pharmaceutical industry and a platform-based, fully digital process (with the DCC as the exchanged object).
  Concludes that harmonised domain-specific DCC practices and differences in national digital-signature practice are main obstacles, and discusses a separate global PKI for the metrology infrastructure.
- concepts: DCC; D-SI; data trustworthiness; cryptographic identifiers; digital signature/seal (eIDAS); hash fingerprint; distributed ledger anchoring; OPC UA; traceability of process data to instrument calibrations;
  calibration management platform; metrology PKI.
- inputs/outputs: sensor data + instrument DCCs -> signed, ledger-anchored measurement records with verifiable link to instrument calibration.
- stated-limitations: demonstrators and pilots; early stage of digital metrology; global applicability limited by heterogeneous signature regulation.
- implementations-mentioned: OPC UA, an open-source distributed ledger (IOTA), SQL database, React UI (facts only).
- follow-up: Secure exchange of digital metrological data in a smart overhead crane (Sensors 2022, doi:10.3390/s22041548; Aalto ACRIS copy https://acris.aalto.fi/ws/portalfiles/portal/106907318/sensors_22_01548_v2.pdf);
  Metrological challenges in collaborative sensing (Sensors 2020, doi:10.3390/s20174730; Aalto copy); dcc-industrial-application_nummiluikki_2023 (P0-05).

### gemimeg-ii-metrology-digital_engel_2023
- cite: Engel, T. (2023). GEMIMEG-II — How metrology can go digital ... Measurement Science and Technology 34(10):104002. doi:10.1088/1361-6501/ace468
- lang: en
- type: journal
- tier: T1
- copyright: BW (publisher licence OL:CC-BY; iopscience serves a captcha to automated clients, not tried again; not read)
- read-copy: none (blocked)
- found: 2026-11-09 lead handed over by P0-05; WebSearch "GEMIMEG-II project digital calibration certificate results"
- areas: P0-12, P0-05
- summary: Not read. Per search snippets: status paper of the German GEMIMEG-II project (secure, end-to-end, legally compliant information for networked measurement systems) in its final phase,
  with the DCC as central element, results to be shown in five "Realbeds", and a "quality of sensing / quality of data" concept. Project pages: https://www.gemimeg.ptb.de/en/project/objectives/
- follow-up: Manual download; GEMIMEG tool in gitlab.com/ptb/dcc (noted in P0-05 dcc-xsd_ptb_2024).

### secure-exchange-metrological-data-crane_mustapaa_2022
- cite: Mustapää, T.; Tunkkari, H.; Taponen, J.; Immonen, L.; Heeren, W.; Baer, O.; Brown, C.; Viitala, R. (2022). Secure Exchange of Digital Metrological Data in a Smart Overhead Crane. Sensors 22(4):1548. doi:10.3390/s22041548
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0 (item licence; the repository cover sheet's research/education-only wording does not govern an item with its own open licence, § 4.4)
- read-copy: https://acris.aalto.fi/ws/portalfiles/portal/106907318/sensors_22_01548_v2.pdf (publisher version in Aalto repository; library/secure-exchange-metrological-data-crane_mustapaa_2022.pdf)
- found: 2026-11-09 follow-up from metrology-digitalisation-iiot-thesis_mustapaa_2022 (publisher site MDPI is a bot wall; Aalto copy used)
- areas: P0-12, P0-11
- summary: Aalto–PTB demonstrator for tamper-evident industrial measurement records linked to instrument calibrations.
  Each measurement file (XML) has three parts: metadata (source device/system ID, ISO 8601 timestamp, identifier of the measured object), results expressed with D-SI 1.3.1, and an XML signature.
  Instruments carry DCCs (schema 3.0.0-rc.2) to prove calibration and traceability; the user interface lets one inspect each instrument DCC, validate its signature and see the signer's PKI.
  Security requirements: no measurement may be added, removed or altered unnoticed, and DCC authenticity must be verifiable; met by XAdES signatures from an eIDAS-based signing service
  (built from EU eSignature/CEF example components), plus anchoring each record's hash in a distributed ledger for non-repudiation, and re-validation on every search.
  Tested against several data-tampering attacks. Explains PKI and X.509 basics and notes that legal validity of signatures depends on jurisdiction (eIDAS in the EU).
- concepts: measurement-record schema (metadata/results/signature); D-SI; DCC of instruments as traceability evidence; XAdES; eIDAS signing service; X.509 PKI; hash anchoring in a distributed ledger;
  tamper detection; non-repudiation.
- inputs/outputs: sensor values over OPC UA -> signed XML measurement record + ledger transaction hash -> validated record with links to instrument DCCs.
- stated-limitations: demonstrator; device resources and data volumes limit where signing can be done; ledger choice and long-term validity not evaluated in depth.
- implementations-mentioned: EU eSignature (DSS) example code, IOTA ledger, OPC UA, SQL database (facts only).
- follow-up: xades-baseline-signatures-en-319-132-1_etsi_2024; time-stamp-protocol-rfc3161_adams_2001 (an alternative proof-of-existence mechanism).

### decentralized-identifiers-did-core_w3c_2022
- cite: Sporny, M.; Guy, A.; Sabadello, M.; Reed, D. (eds.) (2022). Decentralized Identifiers (DIDs) v1.0: Core architecture, data model, and representations. W3C Recommendation, 19 July 2022. https://www.w3.org/TR/did-core/
- lang: en
- type: standard
- tier: T1
- copyright: FR (W3C document licence)
- read-copy: https://www.w3.org/TR/did-core/ (library/decentralized-identifiers-did-core_w3c_2022.html, .txt)
- found: 2026-11-09 follow-up from verifiable-credentials-data-model-2-0_w3c_2025 and dpp-standards-landscape_walshe_2023 (W3C DIDs listed)
- areas: P0-12, P0-11
- summary: URI scheme "did:<method>:<method-specific-id>" for identifiers whose controller can prove control without a central registry, identity provider or certificate authority.
  A DID resolves to a DID document listing verification methods (public keys), verification relationships (authentication, assertionMethod for issuing credentials, keyAgreement,
  capability invocation/delegation), service endpoints, controller and alsoKnownAs; representations in JSON and JSON-LD.
  DID methods (defined elsewhere, e.g. web-domain-based or ledger-based) specify create/resolve/update/deactivate operations; DID URLs add paths, queries and fragments;
  resolution returns document metadata (created, updated, deactivated, versionId) so earlier versions can be retrieved.
- concepts: DID; DID subject vs controller; DID document; verification method; assertionMethod; service endpoint; DID method; DID resolution; versionId/versionTime; decentralised PKI alternative.
- inputs/outputs: DID -> DID document with keys and endpoints, used to verify signatures on credentials or documents (e.g. an issuer of a certificate).
- stated-limitations: method-specific security and privacy properties vary; the core does not prescribe any registry.
- follow-up: W3C DID Resolution; did:web method; verifiable-credentials-data-model-2-0_w3c_2025.

### automated-traceability-process-monitoring-dcc_brunner_2026
- cite: Brunner, N.; Thomas, M.; Deuber, D.; Tiebe, C.; Melzer, M. (2026). Towards fully automated metrological traceability in process monitoring: a demonstrator approach highlighting the benefits of Digital Calibration Certificates (DCCs). Journal of Sensors and Sensor Systems 15:77–87. doi:10.5194/jsss-15-77-2026 (code: doi:10.5281/zenodo.18963210)
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://jsss.copernicus.org/articles/15/77/2026/jsss-15-77-2026.pdf (publisher version; library/automated-traceability-process-monitoring-dcc_brunner_2026.pdf, 11 pp.)
- found: 2026-11-09 OpenAlex "digital certificate of conformity machine readable" (saturation-check query)
- areas: P0-12, P0-05, P0-06
- summary: BAM-led demonstrator monitoring a process temperature with four sensors whose calibrations arrive as DCCs; once a DCC is dropped in, everything runs without metrological or IT expertise:
  (1) schema validation — the DCC preamble names the schema version and its location, which is read by XPath, downloaded and used for validation (structural and terminology check only);
  (2) electronic-seal validation in five steps: signature integrity, public-key certificate validity period (2 years in the example), non-revocation (the accreditation body revokes the key
  certificate if accreditation is suspended or withdrawn), certificate path up to a trusted root, and presence of the "digital accreditation symbol" carried as an OID in the key certificate
  (shown as three indicators: DCC integrity, issuer authentic, accreditation);
  (3) receiving inspection against system parameters (right sensor, recalibration interval); then reading reference and measured values via refTypes (basic_referenceValue, basic_measuredValue),
  fitting a correction (regression) function, determining the uncertainty, correcting live readings and judging process conformity with a three-state indicator
  (within acceptance / in the uncertainty zone between acceptance and hard limit / out of limits); without calibration a larger uncertainty is applied.
  Contrasts paper and digital certificates (forgery detection, transcription errors, automation). Code is published.
- concepts: automated traceability; schema discovery from the DCC preamble; electronic seal; digital accreditation symbol (OID in X.509 certificate); revocation as accreditation status signal;
  certificate-path validation; refType addressing; calibration-based correction and uncertainty; guard-banded conformity indication.
- inputs/outputs: DCCs of sensors + live readings -> validated, corrected values with uncertainty and conformity state.
- stated-limitations: demonstrator; code is a starting point, not production software.
- implementations-mentioned: Python with the xmlschema module (open source); code on Zenodo (licence not checked).
- follow-up: Melzer 2026 harmonisation paper (blocked:BW); DAkkS digital accreditation symbol specification (not searched); statements-conformity-laboratories_cop_2023 (P0-05, decision rules).

