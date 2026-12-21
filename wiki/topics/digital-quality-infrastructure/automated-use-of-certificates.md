[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › Using certificates automatically

# Using certificates automatically

The point of a [machine-readable](../../glossary/m.md#machine-readable) certificate is that the receiver's software can take its results over without retyping: check the certificate, update the instrument record, and correct live measurements with the calibration data.
This page describes the demonstrators and pilots the research recorded, from receipt of a certificate to process data that stay [traceable](../../glossary/m.md#metrological-traceability) to it.

## In brief

- One demonstrator runs from receipt of a sensor certificate to corrected, uncertainty-tagged process values without metrological or IT expertise.
- An NMI case study wrote supplier, date and results into an asset-management record from the certificate.
- A German project passed one certificate from the national institute through a calibration laboratory to industry.
- A crane demonstrator signs every measurement record, anchors its hash in a ledger and links it to the certificates of the instruments used.
- Commercial instrument-management databases could not yet hold certificate data in a Czech pilot.
- None of these sources concerns CT or dimensional measurement of parts.

## From receipt to corrected process values

A demonstrator led by Germany's materials institute monitors a process temperature with four sensors whose calibrations arrive as certificates [Brunner et al. 2026](../../sources/a/automated-traceability-process-monitoring-dcc_brunner_2026.md). Once a certificate is dropped in, the steps run on their own:

1. [Schema validation](../../glossary/s.md#schema-validation), with the [schema](../../glossary/s.md#schema) found from the certificate's own preamble.
2. [Electronic seal](../../glossary/e.md#electronic-seal) [validation](../../glossary/v.md#validation) in five steps: integrity, validity period of the key certificate (two years in the example), non-revocation, path to a trusted root, and the [digital accreditation symbol](../../glossary/d.md#digital-accreditation-symbol).
   The result is shown as three indicators: integrity, authentic issuer and [accreditation](../../glossary/a.md#accreditation).
3. Receiving inspection against system parameters: the right sensor and the recalibration interval.
4. Reading reference and measured values by their [refTypes](../../glossary/r.md#reftype), fitting a correction function and determining the [uncertainty](../../glossary/u.md#uncertainty).
5. Correcting live readings and judging process [conformity](../../glossary/c.md#conformity) in three states; see [Machine-readable statements of conformity](machine-readable-conformity-statements.md).

The authors contrast this with paper certificates (forgery, transcription errors). The code is published; the authors call it a starting point, not production software.

## Updating instrument records

- In a UK case study, a certificate-led workflow read the customer's asset identifier from the certificate's item data [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md).
  - It found the asset record and wrote supplier, last calibration date and results automatically.
- A second use case treated a robot tool-centre-point offset, measured with a calibrated laser tracker, as a calibrated artefact reported in a certificate.
  - The aim was to update a manufacturing cell's control data from the latest certificate; replacing the control file automatically was not feasible.
- A Czech pilot found that commercial instrument-management databases could not store certificate data or issue compatible orders [ÚNMZ pilot (Korčák 2025)](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md).
  - The digital test-report step could therefore not be verified.

## A digital traceability chain

A German project ran one certificate through the whole chain [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md):

- PTB calibrated a humidity sensor and issued a certificate from a harmonised template.
- The accredited laboratory read it with prototype software, took over the deviation data and calibrated customer devices against it.
- It then issued its own sealed certificates.
- Integration into laboratory IT had only started; the prototypes still need verification before productive use.
- Source code of the prototypes is stated to be on the project website; its licence was not checked.

A consortium had earlier built a two-link temperature chain with seals and an import into a calibration management system [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md); see [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md).

## Linking process data to instrument certificates

- A Finnish and German demonstrator on a smart overhead crane makes every measurement record tamper-evident [Mustapää et al. 2022](../../sources/s/secure-exchange-metrological-data-crane_mustapaa_2022.md):
  - each record has [metadata](../../glossary/m.md#metadata) (device, ISO 8601 time, measured object), results in D-SI and an XML signature;
  - records are signed in XAdES form by an eIDAS-based signing service, and each record's hash is anchored in a [distributed ledger](../../glossary/b.md#blockchain);
  - every search re-validates the records; the user can open each instrument's certificate, check its signature and see the signer's [PKI](../../glossary/x.md#x509-certificate) details;
  - it was tested against several tampering attacks; device resources and data volumes limit where signing can be done.
- The doctoral thesis around it adds sensor trust in collaborative sensing and a platform-based calibration process for the pharmaceutical industry [Mustapää 2022](../../sources/m/metrology-digitalisation-iiot-thesis_mustapaa_2022.md).
  - It names harmonised domain practice and differing national signature rules as main obstacles, and discusses a separate global PKI for metrology.
- A PTB study restructured an industrial test-bed data set of 24 sensors to be [FAIR](../../glossary/f.md#fair-data-principles) and traceable [Dorst et al. 2023](../../sources/f/fair-traceable-data-sets-case-study_dorst_2023.md):
  - D-SI units and quantities, [ontology](../../glossary/o.md#ontology) terms for [quantity kinds](../../glossary/q.md#quantity-kind) and sensors, and calibration-derived uncertainty as the [traceability](../../glossary/t.md#traceability) link.
- A Chinese group stores reduced certificates on RFID tags and uses their calibration points for piecewise-linear correction of logger readings [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md).
  - The calibration points of one logger had an expanded uncertainty of 0.1 °C; the authors state that the correction reduced the logger errors.

## Remote calibration and sharing networks

- China's national institute reports a full remote digital calibration for time and frequency: the terminal uploads logs, the server computes results and returns a signed certificate [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md).
  - Vibration, gears and charging piles for electric vehicles are in progress.
- A Japanese overview of digital transformation in metrology has remote calibration, blockchain and [digital twins](../../glossary/d.md#digital-twin) among its keywords; only its metadata were read [Takatsuji 2023](../../sources/m/metrology-dx-thinking_takatsuji_2023.md).
- A Turkish proposal shares certificates and [digital test reports](../../glossary/d.md#digital-test-report) through a consortium blockchain run by an accreditation body or a regional body [Danacı & Aydemir 2024](../../sources/d/dcc-dtr-sharing-metrology-network_danaci_2024.md):
  - issuers join through a [smart contract](../../glossary/b.md#blockchain), access is controlled by e-signature, and each new certificate of an instrument is chained to the previous one's hash;
  - a fee per certificate is foreseen; it is a concept, with no blockchain test.

## Gaps and open questions

- No demonstrator links a certificate to a CT system, a CT [reference object](../../glossary/r.md#reference-object) or a CT measurement.
- Differences in content between accredited certificates limit machine use.
- Long-term validity of ledger anchoring was not evaluated in the crane demonstrator.

## See also

- [Generating, validating and revising certificates](certificate-generation-validation-and-revision.md) — checks a receiver runs before use.
- [Accreditation in the trust chain](accreditation-in-the-trust-chain.md) — the accreditation check in step 2.
- [Calibration and verification workflows (stage R)](../../stages/R-calibration-and-verification.md) — calibration workflows of a CT pipeline.
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — signatures, hash chains and ledgers for result records.

## Sources

- [Brunner et al. 2026](../../sources/a/automated-traceability-process-monitoring-dcc_brunner_2026.md) — Towards fully automated metrological traceability in process monitoring: a demonstrator approach highlighting the benefits of Digital Calibration Certificates (DCCs)
- [Danacı & Aydemir 2024](../../sources/d/dcc-dtr-sharing-metrology-network_danaci_2024.md) — Investigation of Digital Calibration Certificate - Digital Test Report Sharing in Metrology Network
- [Dorst et al. 2023](../../sources/f/fair-traceable-data-sets-case-study_dorst_2023.md) — A case study on providing FAIR and metrologically traceable data sets
- [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md) — Design and Implementation of Digital Calibration Certificate for RFID Tag Storage
- [Korčák 2025](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md) — Závěrečná zpráva k úkolu Programu rozvoje metrologie 2025: VII/9/25 Tvorba číselníků měřidel s jejich specifikacemi MPE a MPL pro DCC a jejich zpracování na straně …
- [Mustapää 2022](../../sources/m/metrology-digitalisation-iiot-thesis_mustapaa_2022.md) — Digitalisation of metrology for improving trustworthiness and management of measurement data in industrial IoT systems
- [Mustapää et al. 2022](../../sources/s/secure-exchange-metrological-data-crane_mustapaa_2022.md) — Secure Exchange of Digital Metrological Data in a Smart Overhead Crane
- [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md) — Digital Calibration Certificate in an industrial application
- [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md) — DCC Use Case: Vollständig digitale Rückführungskette vom nationalen Metrologieinstitut über Kalibrierlabor in die Industrie (DCC2Ind)
- [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md) — Case study on the generation and use of digital calibration certificates
- [Takatsuji 2023](../../sources/m/metrology-dx-thinking_takatsuji_2023.md) — 計測のDXについて考える [Thinking about the digital transformation of metrology]
- [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md) — The architecture of the metrological digital certificate system based on the SI Digital Framework

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L2 "DCC practice and case studies"; language-sweep additions (DCC2Ind, national programmes); gap list
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (DCC concept and practice); § 3.8

<!-- referenced-by:start -->
## Referenced by

- [Accreditation in the trust chain](accreditation-in-the-trust-chain.md)
- [Digital quality infrastructure](README.md)
- [Generating, validating and revising certificates](certificate-generation-validation-and-revision.md)
- [Machine-readable statements of conformity](machine-readable-conformity-statements.md)
- [Signatures, seals and time stamps for quality documents](signatures-seals-and-time-stamps.md)
<!-- referenced-by:end -->
