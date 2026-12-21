[Home](../../README.md) › [Topics](../README.md) › Digital quality infrastructure

# Digital quality infrastructure

[Calibration certificates](../../glossary/c.md#calibration-certificate), reference-material certificates, [conformity](../../glossary/c.md#conformity) certificates and [test reports](../../glossary/t.md#test-report) are being turned from paper and PDF into structured files that software can check, sign and read, together with the units, identifiers and trust services they rely on.
A CT result is only as trustworthy as the calibrations behind it, so this subject bears on how a result record could point to those calibrations and how the record itself could be issued and protected.

## In brief

- The [digital calibration certificate](../../glossary/d.md#digital-calibration-certificate) (DCC) is an XML file with [administrative data](../../glossary/a.md#administrative-data), results written in the [D-SI](../../glossary/d.md#d-si) format, optional human-readable parts and an optional signature.
- The general [schema](../../glossary/s.md#schema) is too free for machines to rely on, so German expert reports fix restricted forms per field and tag values with a shared [refType](../../glossary/r.md#reftype) vocabulary.
- Some certificates already carry [machine-readable](../../glossary/m.md#machine-readable) statements of conformity: [decision rule](../../glossary/d.md#decision-rule), tolerance and [acceptance limits](../../glossary/a.md#acceptance-limit), and pass or fail per point.
- The SI is being published as linked [knowledge graphs](../../glossary/k.md#knowledge-graph) with an identifier for every unit; ontologies add meaning to certificate content.
- Certificates are signed or sealed under European signature standards; in Germany the seal can carry the [accreditation](../../glossary/a.md#accreditation) status of the issuer.
- The same approach reaches reference-material documents, certificates of conformity, test reports, [asset administration shells](../../glossary/a.md#asset-administration-shell) and product passports.
- Pilots run in Germany, China, the UK, Finland, Brazil, Czechia and elsewhere; none concerns CT, and no source links a certificate to a CT [reference object](../../glossary/r.md#reference-object) or a CT result.
- The research on this subject is less complete than on the others: it stopped before the usual round of following references in English sources, so more may exist.

## Pages

- [The digital calibration certificate: concept and structure](dcc-concept-and-structure.md) — the founding four-layer concept, administrative data, results, the human-readable part and tools.
- [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md) — the harmonised core, refType and id/refId, the vocabulary, and guides for [gauge blocks](../../glossary/g.md#gauge-block), resistors, temperature and pressure.
- [Machine-readable statements of conformity](machine-readable-conformity-statements.md) — decision rules, tolerance and acceptance limits, and per-point results in certificates.
- [Generating, validating and revising certificates](certificate-generation-validation-and-revision.md) — making certificates, schema and [Schematron](../../glossary/s.md#schematron) [validation](../../glossary/v.md#validation), RFID carriers, versions and superseded certificates.
- [Using certificates automatically](automated-use-of-certificates.md) — demonstrators that take certificates over into instrument records and process data.
- [The digital SI: values, units and uncertainty for machines](digital-si-and-units.md) — D-SI, quality classes of units, the CGPM [resolutions](../../glossary/r.md#resolution), the [SI Reference Point](../../glossary/s.md#si-reference-point), [quantity kinds](../../glossary/q.md#quantity-kind) and scales.
- [Ontologies and semantic approaches for certificates](ontologies-for-certificates.md) — machine-readable versus machine-interpretable, the Semantic SI [ontology](../../glossary/o.md#ontology), a measurement-term ontology and lighter layers.
- [Signatures, seals and time stamps for quality documents](signatures-seals-and-time-stamps.md) — XML signature, XAdES, PAdES, validation, [time stamps](../../glossary/t.md#time-stamp), national practice, credentials and [decentralised identifiers](../../glossary/d.md#decentralised-identifier).
- [Accreditation in the trust chain](accreditation-in-the-trust-chain.md) — the German [digital accreditation symbol](../../glossary/d.md#digital-accreditation-symbol), its five-step check and what it cannot show.
- [Reference-material documents, conformity certificates and test reports](reference-material-and-conformity-documents.md) — reference-material, conformity, verification and test documents, and which might carry an [inspection report](../../glossary/i.md#inspection-report).
- [Asset administration shell and digital product passports](asset-administration-shell-and-product-passports.md) — the shell [metamodel](../../glossary/m.md#metamodel), quality [submodels](../../glossary/s.md#submodel), passport [metadata](../../glossary/m.md#metadata) and the European passport standards.
- [Identifiers for instruments, artefacts and documents](identifiers-for-instruments-and-documents.md) — identifiers of certificates, objects, instruments, units and issuers, with their carriers.
- [Digital maturity of the quality infrastructure and machine-readable standards](digital-maturity-and-machine-readable-standards.md) — the maturity scale of the [quality infrastructure](../../glossary/q.md#quality-infrastructure) and machine-readable standards.
- [National programmes for digital certificates](national-digital-certificate-programmes.md) — what each country's institutes and accreditation bodies have done.

## How this bears on the pipeline

- [stage S (results data model)](../../stages/S-results-data-model.md) — certificates, D-SI, identifiers and signatures could form parts of a CT result record and of its protection.
- [stage R (calibration and verification workflows)](../../stages/R-calibration-and-verification.md) — artefacts and instruments used to calibrate and verify a CT system come with calibration certificates, which could be machine-readable.
- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — D-SI and the certificate carry expanded [uncertainty](../../glossary/u.md#uncertainty) and [covariance](../../glossary/c.md#covariance) in a form that uncertainty software could read.
- [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md) — machine-readable conformity statements exist per calibration point, not yet per part characteristic.
- [Formats for result records](../../stages/result-record-formats.md) and [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — how these formats and trust services apply to CT result records.

## Open questions across the subject

- Which document type, if any, would carry a [first article](../../glossary/f.md#first-article) or inspection report: the calibration certificate, the certificate of conformity, or the result formats of QIF and the machining submodel.
- No source links a machine-readable certificate to a CT reference object or a CT measurement result.
- Dimensional certificates exist only for gauge blocks; papers on coordinate-metrology and hole-plate certificates were blocked.
- No refTypes exist for form, position, coordinate or CT [measurands](../../glossary/m.md#measurand).
- D-SI as used lost numeric resolution (trailing zeros); the paper on this was not read.
- How QIF's combined uncertainty maps to D-SI and to STEP's [qualified measures](../../glossary/q.md#qualified-measure).
- The certificate-of-conformity specification, the eIDAS text and several ETSI documents were not read; GS1 Digital Link, ISO/IEC 15459 and IEC 61406-2 were not searched.
- The scope of accreditation cannot be verified from a seal, and a signature cannot mark a certificate as superseded.

<details>
<summary>Terms in other languages</summary>

- German:
  - digitaler Kalibrierschein — digital calibration certificate; Expertenbericht DKD-E — expert report (good-practice certificate)
  - Messgröße; Measurand-basiertes Strukturkonzept — measurand-based structure; Taxonomie-Pfad — taxonomy path; "lokal vor global" — local before global
  - Konformitätsaussage — conformity statement; Entscheidungsregel — decision rule; Toleranzgrenze / Akzeptanzgrenze — tolerance limit / acceptance limit
  - digitales Akkreditierungssymbol — digital accreditation symbol; elektronisches Siegel — electronic seal; eAttestation
  - Revisionsvalidierung — revision validation; Rückführungskette — traceability chain; Skala vs Einheit — scale vs unit (ITS-90, T90)
  - Verwaltungsschale — asset administration shell; digitaler Produktpass — digital product passport
- Japanese:
  - デジタル校正証明書 — digital calibration certificate; 遠隔校正 — remote calibration; 国際単位系のデジタル表現 — digital SI; 量・単位・尺度
  - 独立可用性 — independence availability; 計測データのパスポート — measurement-data passport; データ認証 — data certification
- Chinese:
  - 数字国际单位制 — D-SI; 数字校准证书 — DCC; 元数据模型; 奖牌系统 — medal system; 测量不确定度; 非SI单位量（混合量）
  - 计量数字证书 — metrological digital certificate
- Russian:
  - цифровой сертификат калибровки; машиночитаемый; регулируемые административные данные; расширенная неопределенность; коэффициент охвата
- Spanish:
  - certificado de calibración digital; informe digital — digital report; firma digital — digital signature
  - validación de certificados — certificate validation; cadena de emisión — issuance chain; informes apócrifos — forged reports
- Portuguese:
  - certificado digital de calibração; legível / interpretável por máquina — machine readable / machine interpretable; assinatura digital ICP-Brasil; ontologia
- Italian:
  - certificato di taratura digitale — digital calibration certificate; marchio di accreditamento digitale — digital accreditation mark
  - cartaceo / elettronico / digitale — paper / electronic / digital
- Czech:
  - digitální kalibrační list — digital calibration certificate; DCR / DCA — digital calibration request / answer
  - digitální zkušební protokol — digital test report; číselník měřidel — instrument catalogue; identifikátor měřidla; pravidlo prohlášení o shodě — decision rule
- Korean: 디지털 교정성적서; 시험성적서
- Turkish: dijital kalibrasyon sertifikası
- Polish: cyfrowe świadectwo wzorcowania
- French: certificat d'étalonnage numérique

</details>

## See also

- [Report and output formats](../report-formats/README.md) — certificates and reports as outputs, with the schema fields in detail.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — traceability, decision rules and statements of conformity.
- [Reproducibility and archival](../reproducibility-and-archival/README.md) — provenance, evidential value and long-term keeping of signed records.
- [Reference objects](../reference-objects/README.md) — the artefacts whose calibration certificates a CT pipeline relies on.
- [First article inspection](../first-article-inspection/README.md) — the report a CT result would feed.

## Sources

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 area overview (scope, topics and coverage, terminology, gaps and open questions, saturation)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12; § 3.1, 3.2, 3.3, 3.4, 3.8; § 4 block T09 and the stage table (rows R and S); § 5.1 items attributed to P0-12; § 5.2; § 5.3; § 6.2
- [AREAS.md](../../../AREAS.md) — scope notes and scope additions for P0-12
