[Home](../../README.md) › [Topics](../README.md) › [Report and output formats](README.md) › Material certificates and product inspection documents

# Material certificates and product inspection documents

Materials, semi-finished products and fasteners arrive with inspection documents that state what was tested and who vouches for it.
A [first article](../../glossary/f.md#first-article) record refers to them as material evidence, so their types and contents are part of what an inspection hands over and receives.

## In brief

- The European standard for metallic products defines four types of inspection document, from a plain declaration to a certificate validated by the purchaser's inspector.
- A companion standard lists the information a steel inspection document may carry; it defines content, not a file format.
- An asset administration shell [submodel](../../glossary/s.md#submodel) makes steel inspection documents [machine-readable](../../glossary/m.md#machine-readable).
- Japan and the fastener sector have their own standards for document types; a German vocabulary standard on inspection certificates was withdrawn.
- None of the standards was read beyond catalogue data, except the submodel.

## Document types for metallic products

EN 10204:2004 defines the types of [inspection document](../../glossary/m.md#material-certificate) supplied with metallic products such as plates, bars, forgings and castings [EN 10204:2004](../../sources/e/en-10204_cen_2004.md):

| type | name | content and [validation](../../glossary/v.md#validation) |
|------|------|------------------------|
| 2.1 | declaration of compliance with the order | no test results |
| 2.2 | [test report](../../glossary/t.md#test-report) | results of non-specific inspection |
| 3.1 | [inspection certificate](../../glossary/i.md#inspection-certificate) | specific-inspection results, validated by the maker's inspector, independent of production |
| 3.2 | inspection certificate | as 3.1, also validated by the purchaser's inspector or one named in regulations |

- The 2004 edition merged the 1991 types 3.1.A, 3.1.B, 3.1.C and 3.2 into 3.1 and 3.2, and dropped type 2.3.
- Public summaries disagree on whether it applies to non-metallic products.
- Its international counterpart ISO 10474 is withdrawn.

## Content of steel inspection documents

- EN 10168:2004 lists and describes the information that may appear in inspection documents for steel products [EN 10168:2004](../../sources/e/en-10168_cen_2004.md).
  - Information is grouped by type: commercial transaction and parties, product description, inspection, tests and validation.
  - It defines content and no electronic format; a revision is listed as in preparation.
- An [asset administration shell](../../glossary/a.md#asset-administration-shell) submodel represents steel inspection documents following both standards [IDTA 02032](../../sources/i/idta-02032-inspection-documents-steel_idta_2025.md).
  - It carries maker and customer, order data, product specification, mechanical test results, chemical analysis and validation information.
  - It is exchanged from supplier to manufacturer for direct import into quality and production systems.

## Other national and sector standards

- Japan: JIS G 0415 sets the types of inspection documents (検査文書) for steel, the counterpart of EN 10204, with editions of 1999, 2014 and 2024 [JIS G 0415:2024](../../sources/j/jis-g-0415-steel-inspection-documents_jsa_2024.md).
  - Such documents are colloquially called mill sheets (ミルシート). The clause text was not seen; the 2024 edition is assumed current.
- Fasteners: ISO 16228:2017 sets the types of inspection documents issued by a maker, distributor or authorised representative on the purchaser's request [ISO 16228:2017](../../sources/i/iso-16228-fastener-inspection-documents_iso_2017.md).
  - It is the fastener-sector analogue of EN 10204 for products with dimensional and mechanical characteristics; clause content was not seen.
- Germany: DIN 55350-18 (1987, withdrawn) defined concepts for certificates on the results of quality inspections [DIN 55350-18](../../sources/d/din-55350-18-quality-inspection-certificates_din_1987.md).

## How they enter a first article record

- The aerospace product-accountability form lists materials and [special processes](../../glossary/s.md#special-process) with specification, supplier, certificate of conformance number and acceptance report number [9102 forms (IAQG 2020)](../../sources/a/as9102-forms_iaqg_2020.md).
  - EN 10204 types decide what validation stands behind such a certificate, as the entry for the standard notes [EN 10204:2004](../../sources/e/en-10204_cen_2004.md).
- One defence prime does not accept a plain [certificate of conformance](../../glossary/c.md#certificate-of-conformance) in place of material certificates; see [First article records and reports](../first-article-inspection/fai-records-and-reports.md).
- Oil-and-gas procurement specifications are related to the same document types [IOGP JIP33](../../sources/i/iogp-jip33-quality-requirements-specifications_iogp_2022.md); see [Record and document requirements by sector](sector-record-requirements.md).

## Gaps and open questions

- The texts of EN 10204, EN 10168, JIS G 0415 and ISO 16228 were not read (paywalled).
- The research holds no other open machine-readable format for material certificates than the steel submodel.
- How material certificates for non-metallic materials (polymers, composites, ceramics) are typed is not recorded here.

## See also

- [Records, reports and certificates](inspection-records-reports-and-certificates.md) — where material certificates sit among records, reports and certificates.
- [Digital certificates and reports as outputs](digital-certificates-and-reports.md) — other machine-readable certificates.
- [First article records and reports](../first-article-inspection/fai-records-and-reports.md) — the material evidence a first article record needs.

## Sources

- [DIN 55350-18:1987-07 Begriffe der… 1986](../../sources/d/din-55350-18-quality-inspection-certificates_din_1987.md) — Committee NA 147-00-01 AA (NQSZ)
- [EN 10168:2004](../../sources/e/en-10168_cen_2004.md) — EN 10168:2004 — Steel products — Inspection documents — List of information and description
- [EN 10204:2004](../../sources/e/en-10204_cen_2004.md) — EN 10204:2004 — Metallic products — Types of inspection documents
- [IAQG 2020](../../sources/a/as9102-forms_iaqg_2020.md) — 9102 Form 1 (Part Number Accountability), Form 2 (Product Accountability — Materials, Special Processes, and Functional Testing), Form 3 (Characteristic Accountability, …
- [Industrial Digital Twin Association 2025b](../../sources/i/idta-02032-inspection-documents-steel_idta_2025.md) — IDTA 02032 Inspection Documents of Steel Products, Version 1.0 (May 2025)
- [IOGP JIP33 2019](../../sources/i/iogp-jip33-quality-requirements-specifications_iogp_2022.md) — Quality Requirements Specifications (QRS, IOGP S-6xxQ / S-7xxQ series, e.g. S-616Q line pipe v2022-08, S-619Q unfired fusion-welded pressure vessels v2022-04, S-708Q …
- [ISO 16228:2017](../../sources/i/iso-16228-fastener-inspection-documents_iso_2017.md) — ISO 16228:2017 — Fasteners — Types of inspection documents
- [JIS G 0415:2024](../../sources/j/jis-g-0415-steel-inspection-documents_jsa_2024.md) — JIS G 0415:2024 — 鋼及び鋼製品—検査文書 (English: Steel and steel products — Inspection documents). Editions 1999, 2014

## Built from

- [areas/P0-05/digest.md](../../../areas/P0-05/digest.md) — L2 "Material certificates"; language sweep "Material/product inspection documents"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-05 (material certificates); § 6.2 "Provenance" (material certificates)

<!-- referenced-by:start -->
## Referenced by

- [Asset administration shell and digital product passports](../digital-quality-infrastructure/asset-administration-shell-and-product-passports.md)
- [Digital certificates and reports as outputs](digital-certificates-and-reports.md)
- [Glossary: M](../../glossary/m.md)
- [National report conventions](national-report-conventions.md)
- [Records, reports and certificates](inspection-records-reports-and-certificates.md)
- [Reference-material documents, conformity certificates and test reports](../digital-quality-infrastructure/reference-material-and-conformity-documents.md)
- [Report and output formats](README.md)
<!-- referenced-by:end -->
