[Home](../README.md) › [Glossary](README.md) › C

# Glossary: C

### CAD model

*Also: CAD; CAD nominal; nominal model; nominal geometry*

The designed geometry of a part, made in computer-aided design (CAD) software; measured data are aligned to it and compared with it. (general definition)

Main article: [CAD and PMI inputs](../topics/cad-and-pmi-inputs/README.md)

### Calendering

*Also: Kalandrieren; calendering defect; calendering defects; electrode waviness; Elektrodenwelligkeit*

Compacting a coated sheet, such as a battery electrode, between rolls. (general definition)
Its defects on lithium-ion electrodes fall into geometric, structural and mechanical classes; acceptance values are cell makers' know-how. [Günther 2023](../sources/c/calendering-li-ion-electrode-defects_guenther_2023.md)

Main article: [Batteries, mechanical assemblies and foams](../topics/defects-by-material-and-process/batteries-assemblies-and-foams.md)

### Calibrated workpiece

*Also: calibrated workpieces; calibrated test piece; kalibriertes Werkstück*

A part, or one like it, whose dimensions were measured with a smaller uncertainty on another instrument, so that CT results on it can be compared with known values. (general definition)
ISO 15530-3 uses calibrated workpieces of similar size and geometry to find the uncertainty of a measuring task. [ISO 15530-3:2011](../sources/i/iso-15530-3-calibrated-workpieces_iso_2011.md)

Main article: [Experimental uncertainty routes](../stages/experimental-uncertainty-routes.md)

### Calibration

*Also: calibrations; instrument calibration; wzorcowanie*

A term with several senses in the record:
- relating the indications of an instrument or the value of a standard to a reference, with a stated uncertainty (general definition); each calibration is a link of the traceability chain [ILAC-P10](../sources/p/policy-metrological-traceability_ilac_2020.md); the result is stated in a [calibration certificate](c.md#calibration-certificate), also in digital form ([digital calibration certificate](d.md#digital-calibration-certificate)). Main article: [Traceability and the calibration hierarchy](../topics/uncertainty-and-conformity/traceability-and-calibration-hierarchy.md)
- finding the acquisition geometry of a CT scanner: see [geometry calibration](g.md#geometry-calibration);
- calibrating a reference artefact, or correcting the voxel scale: see [reference object](r.md#reference-object) and [Scale correction (stage G)](../stages/G-scale-correction.md); how artefacts are calibrated is on [How reference objects are calibrated](../topics/reference-objects/calibrating-reference-objects.md);
- in "calibrated voxel size", the voxel size a CT data set is delivered with; which of several spacings that is remains an open question in the record: see [voxel size](v.md#voxel-size) and [Voxel size, coordinates and grey-value scaling](../topics/ct-data-formats/voxel-size-and-coordinates.md).
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

Main article: [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md)

### Calibration and measurement capability

*Also: CMC; CMCs; calibration and measurement capabilities; 校正測定能力; kalibrační a měřicí schopnost*

The smallest uncertainty a calibration laboratory offers its customers under normal conditions, stated on its accreditation scope as an expanded uncertainty at about 95 %; a certificate may not state less. [ILAC-P14](../sources/p/policy-uncertainty-calibration_ilac_2020.md)
National metrology institutes list theirs in the BIPM key comparison database. [ILAC-P10](../sources/p/policy-metrological-traceability_ilac_2020.md)

Main article: [Traceability and the calibration hierarchy](../topics/uncertainty-and-conformity/traceability-and-calibration-hierarchy.md)

### Calibration certificate

*Also: calibration certificates; certificat d'étalonnage; certificado de calibração*

A document from a calibration laboratory giving calibration results with their uncertainty, the influencing conditions and evidence of metrological traceability. [NIST 17025 crosswalk](../sources/i/iso17025-78-crosswalk_nist_2018.md)
French company metrology separates it from the verification report, which states only whether an instrument conforms. [FD X07-012](../sources/f/fd-x07-012-calibration-certificate-measuring-means_afnor_1995.md) [NF X07-011](../sources/n/nf-x07-011-verification-report-measuring-means_afnor_1994.md)

Main article: [Reports of laboratories and inspection bodies](../topics/report-formats/laboratory-and-inspection-body-reports.md)

### Calibration hierarchy

*Also: traceability chain; traceability chains; calibration chain; Rückführungskette*

The sequence of calibrations from a reference, such as the realisation of an SI unit, down to the final measuring system, each link adding its uncertainty. (general definition)
The VIM defines the traceability chain beside metrological traceability. [VIM (JCGM 200)](../sources/v/vim3-vocabulary-metrology_jcgm_2012.md)

Main article: [Traceability and the calibration hierarchy](../topics/uncertainty-and-conformity/traceability-and-calibration-hierarchy.md)

### Calibration specification

*Also: calibration specifications; JJF; 校准规范*

In China, a national or local metrological technical specification (JJF) for calibrating a kind of instrument. (general definition)
None was found for dimensional CT; papers state that its absence makes CT results hard to trace. [Zhan & Yao 2024](../sources/i/industrial-ct-dimensional-calibration-method_zhan_2024.md) [Li et al. 2021](../sources/i/industrial-ct-dimensional-uncertainty-evaluation_li_2021.md)

Main article: [National CT standards and practice](../topics/ct-standards-and-verification/national-ct-standards.md)

### Calotte cube

*Also: calotte cubes; Kalottenwürfel*

A hollow cube with calibrated spherical dimples (calottes) on its faces, used to test CT length measurement. The one circulated in the first CT comparison was of titanium, with 75 calottes on three faces. [Carmignato et al. 2011](../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md)

Main article: [Hole plates, calotte standards and step gauges](../topics/reference-objects/hole-plates-and-step-gauges.md)

### Calotte plate

*Also: calotte plates; Kalottenplatte*

A plate with a grid of calibrated spherical dimples (calottes); PTB's is made of Zerodur. [Heřmánek 2017](../sources/r/reference-standards-traceable-xct_hermanek_2017.md)
A CT ball plate was modelled on it, with spheres in place of calottes. [Müller et al. 2012](../sources/c/ct-ball-plate-reference-object_muller_2012.md)

Main article: [Hole plates, calotte standards and step gauges](../topics/reference-objects/hole-plates-and-step-gauges.md)

### Canny edge detector

*Also: Canny*

An edge-detection method that marks voxels lying on grey-value edges.
In CT surface determination it can supply start points that a sub-voxel step then refines. [Pirillo et al. 2024](../sources/s/surface-determination-technique-industrial-ct_pirillo_2024.md)

Main article: [Surface determination (stage I)](../stages/I-surface-determination.md)

### Canonicalisation

*Also: canonicalization; canonical XML; C14N; exclusive canonicalisation*

Turning an XML document into one standard byte form before it is digested and signed, so that harmless differences in layout do not break the signature. [XML Signature 1.1 (W3C)](../sources/x/xml-signature-syntax-processing-1-1_w3c_2013.md)
The choice of method decides what a signature covers. [ETSI EN 319 132-1](../sources/x/xades-baseline-signatures-en-319-132-1_etsi_2024.md)

Main article: [Signatures, seals and time stamps for quality documents](../topics/digital-quality-infrastructure/signatures-seals-and-time-stamps.md)

### Casting duty group

*Also: casting duty groups; casting group; 1Г; 2Г; 3Г*

A class of casting by how critical its service is, which sets the inspections it must pass.
A Belarusian standard has three: 1Г non-critical, 2Г critical under static load, 3Г especially critical under cyclic load. [Chechukha & Sadokha 2023](../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md)

Main article: [Defect criticality and fitness for purpose](../topics/defects-by-material-and-process/defect-criticality-and-fitness-for-purpose.md)

### Casting tolerance grade

*Also: casting tolerance grades; DCTG; GCTG; RMAG; DCTG 15wt; machining allowance grade*

One of the grades in ISO 8062-3 that set general dimensional and geometrical tolerances and machining allowances for castings, named DCTG, GCTG and RMAG. [ISO 8062-3:2023](../sources/i/iso-8062-3-castings-general-tolerances_iso_2023.md)
The 2023 edition replaced grade DCTG 16 by DCTG 15wt to clarify wall thickness.

Main article: [Tolerancing specific to manufacturing processes](../topics/tolerancing-gdt-gps/process-specific-tolerancing.md)

### Cavity

*Also: cavities; mould cavity; mold cavity; multi-cavity tool; multi-cavity mould; Formnest*

One of several part-forming hollows in a mould, die or pattern; each cavity makes its own version of the part. (general definition)
Automotive approval rules ask for a measured piece from every cavity, each identified. [Astemo Americas 2026](../sources/s/supplier-development-manual-section-02_astemo_2026.md)

Main article: [Per-cavity, per-tool and per-site practice](../topics/first-article-inspection/fai-per-cavity-tool-and-site.md)

### CAx Implementor Forum

*Also: CAx-IF; MBx Interoperability Forum; implementor forum; recommended practice; recommended practices*

A forum where CAD vendors test STEP translators and publish recommended practices on how to write data such as PMI into AP242 files. [CAx Implementor Forum 2024](../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md) [Barnard Feeney et al. 2015](../sources/s/step-tolerancing-portrait_feeney_2015.md)

Main article: [STEP application protocols](../topics/cad-and-pmi-inputs/step-application-protocols.md)

### Central burst

*Also: central bursts; central bursting; chevron crack; chevron cracks; 中心割れ*

An internal crack on the axis of a drawn or extruded bar, invisible from outside.
One paper treats it as a loss of uniqueness of the plastic flow and links it to dispersed voids and inclusions. [Moritoki 1990](../sources/c/central-bursting-drawing-extrusion_moritoki_1990.md)

Main article: [Forging, rolling and extrusion defects](../topics/defects-by-material-and-process/forging-rolling-and-extrusion-defects.md)

### Centre of rotation

*Also: CoR; COR; rotation axis; centre-of-rotation offset*

The axis about which the part turns during the scan, and where it falls on the detector; a wrong value blurs and distorts the reconstruction. (general definition)
Open tools find it from image sharpness or cross-correlation. [CIL](../software/cil.md) [tomopy](../software/tomopy.md)

Main article: [Geometry calibration (stage C)](../stages/C-geometry-calibration.md)

### Certifiable registration

*Also: certifiable; certifiable algorithm; optimality certificate*

A registration method that, besides its result, can check whether the result is the global optimum, or bound its error.
TEASER does this for registration from correspondences, given a bound on the noise of the correct ones; the check may fail when noise is large. [Yang et al. 2021](../sources/t/teaser-certifiable-point-cloud-registration_yang_2020.md)

Main article: [Point-set registration: ICP and global methods](../stages/point-set-registration.md)

### Certificate

*Also: certificates*

A term for several kinds of document in the record:
- a laboratory's [calibration certificate](c.md#calibration-certificate), with results and their uncertainty; French practice sets it apart from a verification report, which states only whether an instrument conforms;
- a supplier's [certificate of conformance](c.md#certificate-of-conformance), stating that delivered items meet the order;
- a [material certificate](m.md#material-certificate) or [inspection certificate](i.md#inspection-certificate), with test results for a material or product;
- machine-readable forms of these: the [digital calibration certificate](d.md#digital-calibration-certificate), the [digital certificate of conformity](d.md#digital-certificate-of-conformity) and the [digital reference material document](d.md#digital-reference-material-document);
- in digital signatures, an [X.509 certificate](x.md#x509-certificate) that binds a public key to its holder.
How certificates, reports such as the [test report](t.md#test-report) and [inspection report](i.md#inspection-report), and records are told apart differs between sectors and countries.
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

Main article: [Records, reports and certificates](../topics/report-formats/inspection-records-reports-and-certificates.md)

### Certificate of conformance

*Also: certificates of conformance; C of C; CoC; certificate of conformity; certificates of conformity; Osvědčení o jakosti a kompletnosti; 产品合格证*

A supplier's statement that delivered items meet the order's requirements. (general definition)
Aerospace FAI accepts a detailed one from special-process suppliers; one prime does not accept a plain one in place of material certificates. [EN 9102:2024](../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md) [Textron Systems 2018](../sources/s/supplier-fai-instruction-qa-sp52_textron_2018.md)

Main article: [First article records and reports](../topics/first-article-inspection/fai-records-and-reports.md)

### Certificate revocation

*Also: revocation; revoked certificate; revocation status; OCSP; CRL; revocation list*

Withdrawal of a public-key certificate before it expires; a validator checks the status at a reference time by an online query (OCSP) or a published list (CRL). [DAkkS TSPS](../sources/d/dakks-trust-service-practice-statement_dakks_2026.md)
For the German accreditation seal, revocation follows withdrawal of accreditation; documents sealed before it stay valid. [Deutsche Akkreditierungsstelle 2024](../sources/d/digital-accreditation-symbol_dakks_2026.md)

Main article: [Accreditation in the trust chain](../topics/digital-quality-infrastructure/accreditation-in-the-trust-chain.md)

### Chain of custody

*Also: cadeia de custódia*

The documented succession of those responsible for keeping a record. (general definition)
A Brazilian archival guideline treats transfer to permanent keeping as a break in this chain that a trustworthy repository must bridge. [CONARQ RDC-Arq v2](../sources/d/diretrizes-rdc-arq-v2_conarq_2023.md)

Main article: [Keeping the evidential value of archived records](../topics/reproducibility-and-archival/evidential-value-over-time.md)

### Chamfer distance

*Also: Chamfer*

A distance between two point sets: the mean distance from each point to the nearest point of the other set, taken both ways. (general definition)
A survey of point-cloud denoising uses it to score results. [Wang et al. 2025](../sources/d/deep-learning-point-cloud-denoising-survey_wang_2025.md)

Main article: [Mesh and point-cloud processing](../stages/mesh-and-point-cloud-processing.md)

### Characteristic

*Also: characteristics; inspection characteristic; product characteristic; key characteristic; key characteristics; KC; Prüfmerkmal*

A feature of a part that has a requirement, such as a dimension with a tolerance, and is checked during inspection. (general definition)
The first-article forms list each characteristic with its number, requirement and result. [IAQG 2020](../sources/a/as9102-forms_iaqg_2020.md)
Key characteristics are those whose variation the aerospace standard EN 9103 requires to be managed, from assemblies down to materials. [EN 9103:2023](../sources/e/en-9103-key-characteristics-variation_asdstan_2023.md)

Main article: [Characteristic lists and DMIS](../topics/cad-and-pmi-inputs/characteristic-lists-and-dmis.md)

### Characteristic accountability

*Also: Form 3; FAI Form 3*

The third aerospace first-article form: a table of every characteristic with its number, location, requirement, result, tooling used and any nonconformance. [9102 forms (IAQG 2020)](../sources/a/as9102-forms_iaqg_2020.md)

Main article: [First article records and reports](../topics/first-article-inspection/fai-records-and-reports.md)

### Characteristic designator

*Also: characteristic designators; criticality level; criticality*

In QIF, the identifier of a characteristic: a balloon-type designator, an optional UUID and an optional criticality level (minor, major, critical, key) and area. [Dimensional Metrology Standards Consortium 2018a](../sources/q/qif3-mbd-plan-schema_dmsc_2018.md)

Main article: [Characteristic lists and DMIS](../topics/cad-and-pmi-inputs/characteristic-lists-and-dmis.md)

### Characteristic radiation

*Also: characteristic lines; characteristic line; characteristic X-rays; Kα; Kβ*

X-rays at sharp energies typical of the target element, added to the bremsstrahlung in a tube spectrum. [Lifton & Malcolm 2021](../sources/x/xray-spectrum-qde-bezier-estimation_lifton_2021.md)
Their energies (K and L lines) are tabulated for Z = 10–100. [Deslattes et al. 2005](../sources/x/xray-transition-energies_deslattes_2005.md)

Main article: [X-ray tubes and spectrum models](../topics/xray-physics-and-material-limits/xray-tubes-and-spectrum-models.md)

### Charge sharing

*Also: разделение заряда*

In a photon-counting detector, the charge from one photon spreading over neighbouring pixels. (general definition)
One thesis found it driven mainly by charge diffusion during drift. [Kozhevnikov 2019](../sources/m/multienergy-ct-medipix-detectors-thesis_kozhevnikov_2019.md)

Main article: [Material discrimination, dual energy and photon counting](../topics/xray-physics-and-material-limits/material-discrimination-and-spectral-detection.md)

### Chebyshev fit

*Also: Chebyshev fits; minimax fit; Chebyshev association; Chebyshev best fit; Tschebyscheff-Ausgleich*

A fit that minimises the largest distance from the points to the ideal element, rather than the sum of squared distances. [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md)
For form it gives the minimum zone; its cost has corners and hidden local minima, so it is harder to compute than least squares. [Shakarji c. 2000](../sources/o/one-two-sided-fitting-algorithms-industrial-software_shakarji_2000.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Check character

*Also: check characters; check digit; check digits; ISO/IEC 7064; MOD 37,36*

An extra character computed from the other characters of an identifier, so that typing or reading errors can be detected. (general definition)
A Czech proposal for instrument identifiers ends each one with a check character by ISO/IEC 7064 MOD 37,36. [ÚNMZ pilot (Korčák 2025)](../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md)

Main article: [Identifiers for instruments, artefacts and documents](../topics/digital-quality-infrastructure/identifiers-for-instruments-and-documents.md)

### Checksum

*Also: checksums; content checksum; CHECKSUM; DATASUM*

A short value computed from data and stored with it, so that later corruption can be detected. (general definition)
Zstandard frames, HDF5 metadata and FITS units can carry one; DEFLATE cannot. [RFC 8878](../sources/z/zstandard-compression-rfc8878_collet_2021.md) [HDF5 format specification](../sources/h/hdf5-file-format-specification-4_hdfgroup_2026.md) [FITS 4.0](../sources/f/fits-standard-4-0_iau_2018.md) [RFC 1951](../sources/d/deflate-compressed-data-format_deutsch_1996.md)

Main article: [Archiving CT data](../topics/ct-data-formats/ct-data-archival.md)

### Chunk

*Also: chunks; chunking; chunked; chunk grid; shard; sharding; sharding codec*

A fixed-size block of an array that is stored and compressed on its own, so a reader can fetch one region without reading the rest. (general definition)
Zarr version 3 can pack many chunks into one stored object (a shard). [Zarr v3 specification](../sources/z/zarr-v3-core-specification_zarr_2023.md)

Main article: [Chunked array stores: Zarr, OME-Zarr and N5](../topics/ct-data-formats/chunked-array-stores.md)

### CIPM MRA

*Also: KCDB; BIPM KCDB; key comparison database*

The international arrangement under which the calibration services of national metrology institutes, with their capabilities, are listed in the BIPM key comparison database (KCDB) and supported by key comparisons. [ILAC-P10](../sources/p/policy-metrological-traceability_ilac_2020.md) [CIPM MRA-G-11](../sources/m/measurement-comparisons-cipm-mra-g-11_bipm_2025.md)

Main article: [Comparing and combining measurement results](../topics/uncertainty-and-conformity/comparing-and-combining-results.md)

### Cloud of points check

*Also: COPS; cloud of points*

A validation property: sample points on each face of a STEP model, so the receiver can check that the translated face stays within an accepted deviation. [CAx Implementor Forum 2023a](../sources/r/rp-geometric-validation-properties_caxif_2024.md)

Main article: [Validating translations and archiving CAD](../topics/cad-and-pmi-inputs/cad-translation-validation-and-archiving.md)

### Codec

*Also: codecs; compression codec; compressor; compressors*

A method for encoding data, here a compression method applied to chunks or blocks inside a container. (general definition)
Zarr version 3 lists its codecs as an ordered chain. [Zarr v3 specification](../sources/z/zarr-v3-core-specification_zarr_2023.md)

Main article: [Compression codecs inside CT formats](../topics/ct-data-formats/compression-codecs.md)

### Coefficient of moisture expansion

*Also: hygroscopic expansion; moisture expansion coefficient*

The change in length of a part per amount of water it takes up. For moulded ABS parts one study found 69 ± 4 µm per mg of weight change, for its conditions. [Gonzalez-Madruga et al. 2016](../sources/h/humidity-length-polymer-parts_gonzalezmadruga_2016.md)

Main article: [Materials and stability of reference objects](../topics/reference-objects/artefact-materials-and-stability.md)

### Coefficient of thermal expansion

*Also: CTE; thermal expansion; thermal expansion coefficient; coefficients of thermal expansion*

The relative change in length of a material per kelvin of temperature change. (general definition)
A hole grid used to calibrate CT scale was made of Invar foil with a coefficient below 1e-6 /K. [Neuschaefer-Rube et al. 2022](../sources/r/radiographic-scale-calibration-validation_neuschaeferrube_2022.md)

Main article: [Scale correction (stage G)](../stages/G-scale-correction.md)

### Coherent point drift

*Also: CPD*

A probabilistic point-set registration: the points of one set are the centres of a Gaussian mixture fitted to the other set, with an extra uniform term for outliers.
It needs no explicit point pairs, and has rigid, affine and non-rigid forms. [Myronenko & Song 2010](../sources/c/coherent-point-drift-registration_myronenko_2010.md)

Main article: [Point-set registration: ICP and global methods](../stages/point-set-registration.md)

### Cold shut

*Also: cold shuts; спай; riprese a freddo; flow-front weld*

A seam in a casting where two metal streams met without fusing. (general definition)
In one die-casting plant cold shuts made up 24 % of detected scrap and were the main cause of leak-test failures. [Chechukha & Sadokha 2023](../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md)

Main article: [Casting defects](../topics/defects-by-material-and-process/casting-defects.md)

### Combined zone

*Also: CZ; CZR; SZ; SIM; separate zones; simultaneous requirement*

ISO modifiers that group several tolerance zones with fixed location or orientation to each other (CZ, CZR) or state that they apply together (SIM); SZ keeps zones separate. [ISO 5458:2018](../sources/i/iso-5458-pattern-combined-specification_iso_2018.md)

Main article: [Geometrical tolerances and their modifiers](../topics/tolerancing-gdt-gps/geometrical-tolerances-and-modifiers.md)

### Commercial off-the-shelf

*Also: COTS; commercial off-the-shelf item; catalogue item; catalogue items; standard catalogue hardware*

An item sold to a published catalogue specification rather than made to the buyer's design. (general definition)
Aerospace FAI exempts unmodified ones and requires an FAI for modified ones. [EN 9102:2024](../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md)

Main article: [What first article inspection is](../topics/first-article-inspection/fai-definition-and-scope.md)

### Commercial-grade dedication

*Also: CGD; dedication; commercial-grade item; commercial-grade items; dedication of commercial-grade items*

The nuclear process that accepts a commercial item for safety-related use by verifying its critical characteristics through one of four acceptance methods. [NRC IP 43004](../sources/i/ip-43004-commercial-grade-dedication_nrc_2023.md)

Main article: [First article equivalents across sectors](../topics/first-article-inspection/fai-sector-equivalents.md)

### Compactness

*Also: Kompaktheit*

A shape factor of a single pore defined in the BDG P 203 guideline; the research does not record its formula.
The guideline states that it depends strongly on resolution and should be used only for comparison. [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md)

Main article: [Pore and void measures](../stages/pore-and-void-measures.md)

### Composite tolerance

*Also: composite tolerancing; composite tolerances; composite position; composite positional tolerance; composite profile; multiple single-segment; PLTZF; FRTZF; 복합윤곽공차*

An ASME callout with one symbol and two or more rows: the upper row locates a pattern or surface to the datums, the lower rows control only orientation, spacing or form. [Qin et al. 2017](../sources/c/composite-positional-tolerance-semantics-ontology_qin_2016.md) [Kim et al. 2016](../sources/c/composite-multiple-segment-profile_kim_2016.md)
ISO no longer defines composite frames and uses combined zones instead. [Humienny & Zdrojewski 2023](../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md)

Main article: [ASME Y14.5 and the American standards line](../topics/tolerancing-gdt-gps/asme-y14-5-system.md)

### Compton scattering

*Also: incoherent scattering; inelastic scattering; Compton effect; inkohärente Streuung*

Scattering in which the photon passes part of its energy to an electron and changes direction. [Cullen et al. 1997](../sources/e/epdl97-evaluated-photon-data-library_cullen_1997.md)
It dominates at 450 kV in dense metal parts, and from about 0.5 to 4 MeV for most elements. [Lifton et al. 2025](../sources/a/anti-scatter-grid-industrial-xct_lifton_2025.md) [Gilbert et al. 2025](../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md)

Main article: [X-ray attenuation and interaction data](../topics/xray-physics-and-material-limits/xray-attenuation-and-interactions.md)

### Computed radiography

*Also: CR; imaging plate; imaging plates*

Radiography with reusable imaging plates that are read out after exposure. (general definition)
Radiography standards set requirements for it beside digital detector arrays. [Ewert & Zscherpel 2014](../sources/d/digital-radiography-minimum-requirements_ewert_2014.md)

Main article: [X-ray detector physics](../topics/xray-physics-and-material-limits/xray-detector-physics.md)

### Computed tomography

*Also: CT; X-ray computed tomography; X-ray CT; XCT; industrial CT; industrial computed tomography*

Imaging that records X-ray images of an object from many angles and computes from them a 3D volume of the object's X-ray attenuation. (general definition)

Main article: [Overview](../start/overview.md)

### Cone beam

*Also: cone-beam; cone-beam CT; CBCT; circular cone beam*

A scan geometry in which X-rays spread in a cone from a small source onto a flat detector, so each projection covers a 3D region. (general definition)
With a circular orbit the data are incomplete away from the central plane. [Xue et al. 2014](../sources/f/fdk-geometric-deviation-cone-beam-measurement_xue_2014.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Cone-beam artefact

*Also: cone-beam artefacts; cone-angle artefact; cone-angle artefacts*

A reconstruction error in circular cone-beam CT that grows away from the central plane, where the data are incomplete.
With FDK it appears as a geometric deviation that depends on position. [Xue et al. 2014](../sources/f/fdk-geometric-deviation-cone-beam-measurement_xue_2014.md) [Sidky & Pan 2008](../sources/a/asd-pocs-circular-cone-beam-tv-minimisation_sidky_2008.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Confidence calibration

*Also: calibration of probabilities; probability calibration; calibrated probabilities; expected calibration error; ECE; reliability diagram*

How well the probabilities a model gives match how often it is right: a calibrated model that says 80 % is right about 80 % of the time. (general definition)
Segmentation networks trained with a Dice loss were overconfident, and ensembling improved their calibration. [Mehrtash et al. 2020](../sources/c/confidence-calibration-segmentation_mehrtash_2020.md)

Main article: [Segmentation uncertainty and probabilistic labels](../stages/segmentation-uncertainty.md)

### Confocal laser scanning microscopy

*Also: confocal microscopy; confocal microscope; CLSM*

Optical measurement of surface height by scanning a focused laser spot and keeping only in-focus light. (general definition)
It gave the reference values for a battery-electrode reference object. [Yao et al. 2025](../sources/b/battery-electrode-misalignment-reference_yao_2025.md)

Main article: [How reference objects are calibrated](../topics/reference-objects/calibrating-reference-objects.md)

### Conformal coating

*Also: conformal coatings*

A thin polymer layer applied over an electronic assembly to protect it. (general definition)
Space and NASA standards treat bubbles or voids in it that bridge conductors, and coating in keep-out areas, as defects. [ECSS-Q-ST-70-61C](../sources/e/ecss-q-st-70-61c-high-reliability-assembly_ecss_2022.md) [NASA-STD-8739.1B](../sources/n/nasa-std-87391b-polymeric-application-electronics_nasa_2016.md)

Main article: [Electronics assembly defects](../topics/defects-by-material-and-process/electronics-assembly-defects.md)

### Conformal prediction

*Also: split conformal prediction; conformal risk control; conformal label sets; conformal*

A way to turn the scores of a trained model into sets of answers that contain the true one at a chosen rate, using a separate labelled calibration set.
For segmentation it keeps, per pixel, every class above a threshold fixed on the calibration set; the guarantee holds on average over images, not per pixel. [Mossina et al. 2024](../sources/c/conformal-semantic-segmentation-posthoc_mossina_2024.md)

Main article: [Segmentation uncertainty and probabilistic labels](../stages/segmentation-uncertainty.md)

### Conformance probability

*Also: probability of conformity; probability of conformance; conformance probabilities; probabilità di conformità; probabilidad de conformidad; вероятность соответствия; 合格概率*

The probability, given a measured value and its uncertainty, that the true value of the item lies within the tolerance. [JCGM 106](../sources/u/uncertainty-conformity-assessment_jcgm_2012.md)
Some decision rules accept an item when it reaches a set value, such as 95 %. [ACCREDIA DT-10-DT](../sources/d/decision-rules-calibration-dt-10-dt_accredia_2021.md)

Main article: [Decision rules and the risk of wrong decisions](../topics/uncertainty-and-conformity/decision-rules-and-conformity-risk.md)

### Conformance testing

*Also: conformance test; conformance tests; conformance checking*

Testing whether software implements a standard correctly, for example whether a CAD system or a STEP file carries GD&T as the standard defines it. It can show non-conformance but not prove conformance. [Frechette et al. 2013](../sources/g/gdt-conformance-testing-strategy_frechette_2013.md)

Main article: [Testing PMI in CAD software and exchange files](../topics/cad-and-pmi-inputs/pmi-conformance-testing.md)

### Conformity

A term with several senses in the record:
- a statement of conformity: the outcome of a [decision rule](d.md#decision-rule) applied to a measured value and its tolerance: see [conformity assessment](c.md#conformity-assessment) and [Statements of conformity and guard bands in practice](../topics/uncertainty-and-conformity/statements-of-conformity-in-practice.md);
- a manufacturer's declaration of conformity for a product, which Czech practice keeps apart from a laboratory's statement of conformity: see [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md);
- an aviation authority's [conformity inspection](c.md#conformity-inspection) of an article against its approved design;
- the conformance of software or a data model to a standard, checked by [conformance testing](c.md#conformance-testing).
The senses are set out in the research overview [overviews/P0.md](../../overviews/P0.md), § 6.2.

Main article: [Metrology vocabulary and basic concepts](../topics/uncertainty-and-conformity/metrology-vocabulary.md)

### Conformity assessment

*Also: conformance; statement of conformity; statements of conformity; conformity statement; Konformitätsaussage; déclaration de conformité; výrok o shodě; 符合性声明; 適合性の表明; 적합성 진술; stwierdzenie zgodności; dichiarazione di conformità*

Deciding whether an item meets its specified requirements, such as a tolerance, when the measurement has an uncertainty.
JCGM 106 treats it with probability distributions for the measured quantity. [JCGM 106](../sources/u/uncertainty-conformity-assessment_jcgm_2012.md)

Main article: [Decision rules and the risk of wrong decisions](../topics/uncertainty-and-conformity/decision-rules-and-conformity-risk.md)

### Conformity inspection

*Also: conformity inspections; first article conformity; conformity inspection record; request for conformity*

An aviation authority's inspection that an article conforms to its approved design and that the facility can produce it, recorded on a conformity inspection record. [FAA Order 8110.42D](../sources/p/pma-procedures-order-8110-42d_faa_2014.md) [FAA Order 8120.22B](../sources/p/production-approval-procedures-8120-22b_faa_2025.md)

Main article: [Authority conformity inspection and government first article testing](../topics/first-article-inspection/authority-and-government-first-article.md)

### Conjugate gradient least squares

*Also: CGLS*

An iterative least-squares reconstruction method, shown in the CIL framework paper together with a discussion of when to stop its iterations. [Jørgensen et al. 2021b](../sources/c/core-imaging-library-python-framework-tomography_jorgensen_2021.md)

Main article: [Reconstruction (stage D)](../stages/D-reconstruction.md)

### Consensus equilibrium

*Also: multi-agent consensus equilibrium; MACE; conjugate proximal map*

An extension of plug-and-play reconstruction in which several agents, one per data set plus a denoiser that acts as the prior, are brought to one common solution.
For scans at several poses, each pose's data term is written in a common frame through the pose transform. [Yang et al. 2022](../sources/m/multi-pose-fusion-sparse-view-consensus-equilibrium_yang_2022.md)

Main article: [Multi-scan fusion (stage M)](../stages/M-multi-scan-fusion.md)

### Consistency proof

*Also: consistency proofs; incremental proof*

A short proof that a log as seen now is an extension of the log as seen earlier, with nothing removed or changed. [RFC 9162](../sources/m/merkle-log-certificate-transparency-v2_laurie_2021.md)
Its size grows only with the logarithm of the log length in tree-based logs. [Crosby & Wallach 2009](../sources/t/tamper-evident-logging-data-structures_crosby_2009.md)

Main article: [Provenance and integrity of result records](../stages/result-record-provenance-and-integrity.md)

### Constrained least-squares datum fit

*Also: constrained least squares; constrained least-squares fit; constrained L₂; constrained total least squares*

A datum fit: the plane that minimises the squared distances to the measured points while lying entirely outside the material. [Shakarji & Srinivasan 2015](../sources/c/constrained-l2-planar-datum-establishment_shakarji_2015.md)
It touches the surface like a physical surface plate, and balances like least squares when the surface would rock. [Shakarji & Srinivasan 2016](../sources/c/constrained-total-least-squares-planar-datum_shakarji_2016.md)

Main article: [Datum and best-fit alignment](../stages/datum-and-best-fit-alignment.md)

### Consumer's risk

*Also: consumer risk; consumer's risks; riesgo del consumidor*

The probability that a nonconforming item is accepted. (general definition)
JCGM 106 separates the specific risk for one item from the global risk over a population. [JCGM 106](../sources/u/uncertainty-conformity-assessment_jcgm_2012.md)

Main article: [Decision rules and the risk of wrong decisions](../topics/uncertainty-and-conformity/decision-rules-and-conformity-risk.md)

### Container format

*Also: container; containers; container formats; file container*

A file format that packages data arrays together with their descriptions, without fixing what they mean. (general definition)
HDF5, Zarr and the DICOM file format are examples in this wiki. [HDF5 format specification](../sources/h/hdf5-file-format-specification-4_hdfgroup_2026.md)

Main article: [CT data formats and metadata](../topics/ct-data-formats/README.md)

### Container image

*Also: container images; software container; software containers; Docker image; OCI image; container recipe*

A layered file-system snapshot, built from a recipe file, that packages a program with the software it needs; not to be confused with a [container format](c.md#container-format) for data.
Rebuilding 5298 historical images from their recipes gave no image with its original hash. [Malka et al. 2026](../sources/d/docker-not-reproducibility_malka_2026.md)

Main article: [Build environments, package managers and containers](../topics/reproducibility-and-archival/build-environments-and-containers.md)

### Content addressing

*Also: content-addressed; content-addressable; content-addressed storage; content-addressable store; input-addressed*

Naming stored content by a hash of the content itself, so that identical content is stored once and any change gives a different name. An input-addressed store names a component by a hash of its build inputs instead. [Dolstra 2006](../sources/f/functional-software-deployment-model_dolstra_2006.md)
The OCFL layout addresses files by SHA-512 or SHA-256 digests. [OCFL 1.1](../sources/o/ocfl-specification-v11_ocfl_2024.md)

Main article: [Build environments, package managers and containers](../topics/reproducibility-and-archival/build-environments-and-containers.md)

### Contrast-detail diagram

*Also: CDD; contrast discrimination function; CDF; диаграмма контраст-детализация*

A curve giving, for each detail size, the smallest contrast at which the detail can still be seen.
For CT it is computed from the contrast discrimination function and the modulation transfer function; it underlies a numerical detail detection sensitivity. [Obaton et al. 2025](../sources/i/image-quality-ct-standardisation_obaton_2025.md)

Main article: [Image quality and resolution verification](../topics/ct-standards-and-verification/ct-image-quality-verification.md)

### Contrast-to-noise ratio

*Also: CNR*

The difference between the mean grey values of a feature and its background, divided by the noise.
One simulation study uses (mean of object − mean of background) / (standard deviation of object + standard deviation of background). [Reuter et al. 2021](../sources/i/image-noise-dimensional-ct-simulation_reuter_2021.md)

Main article: [Measuring resolution and noise](../stages/resolution-and-noise-measurement.md)

### Control plan

*Also: control plans; plan de contrôle*

A document that lists, for each process step, the characteristics and parameters to be controlled and how. (general definition)
It is an element of production part approval and of key-characteristic management. [Hermans & Liu 2013](../sources/n/new-product-development-ppap-approach_hermans_2013.md) [EN 9103:2023](../sources/e/en-9103-key-characteristics-variation_asdstan_2023.md)

Main article: [Production part approval and initial-sample approval](../topics/first-article-inspection/production-part-approval.md)

### Controlled vocabulary

*Also: controlled vocabularies; thesaurus; SKOS; refType vocabulary*

A maintained list of agreed terms, often with broader and narrower relations, that data can point to instead of free text. (general definition)
The German calibration service keeps the refType terms for certificates in such a thesaurus, with a web service and a SPARQL endpoint. [DKD refType vocabulary](../sources/d/dkd-reftype-vocabulary-tematres_dkd_2026.md)

Main article: [Good-practice certificates and the refType vocabulary](../topics/digital-quality-infrastructure/good-practice-certificates-and-reftypes.md)

### Convex hull

*Also: convex hulls*

The smallest convex shape that contains a set of points. (general definition)
Combinatorial Chebyshev fitting methods and a 2D minimum-zone line search work on it. [Anthony et al. 1993](../sources/c/chebyshev-best-fit-geometric-elements_anthony_1993.md) [Srinivasan et al. 2012](../sources/e/enduring-appeal-ls-fitting_srinivasan_2012.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)

### Convolutional neural network

*Also: CNN; neural network; neural networks; deep learning; deep network*

A neural network made of learned image filters and trained on examples. (general definition)
In this wiki such networks reduce artefacts, estimate scatter or act as a prior in reconstruction. [Pramanik et al. 2025](../sources/l/learned-iterative-reconstruction-industrial-cone-beam_pramanik_2025.md) [Iskender & Bresler 2021](../sources/s/scatter-correction-physics-inspired-deep-learning_iskender_2021.md)

Main article: [Learned segmentation](../stages/learned-segmentation.md)

### Coordinate measuring machine

*Also: CMM*

A machine that measures the coordinates of points on a part, usually by touching it with a probe; CT results are often checked against CMM measurements (general definition).

Main article: [Task-specific uncertainty in coordinate measurement](../topics/uncertainty-and-conformity/task-specific-dimensional-uncertainty.md)

### Coordinate measuring system

*Also: CMS; CMSs; coordinate measuring systems; 座標測定システム*

A system that measures the coordinates of points on a workpiece and evaluates dimensions from them, whatever its sensor. (general definition)
The ISO 10360 series tests such systems; its CT draft and the Japanese CT standard treat a CT system used for dimensions as one. [ISO/DIS 10360-11](../sources/i/iso-dis-10360-11-preview_iso_2021.md) [JIS B 7440-11:2024](../sources/j/jis-b-7440-11-ct-cms-acceptance_jsa_2024.md)

Main article: [Acceptance and reverification test documents for CT](../topics/ct-standards-and-verification/ct-acceptance-test-documents.md)

### Copy exactly

*Also: copy-exactly; process freeze; frozen process*

The semiconductor practice of freezing a process recipe, with no changes, for a period while production is ramped up. [Terwiesch & Xu 2004](../sources/c/copy-exactly-ramp-up-strategy_terwiesch_2004.md)

Main article: [Process validation and qualification](../topics/first-article-inspection/process-validation-and-qualification.md)

### Copyleft

*Also: copyleft licence; copyleft licences; weak copyleft; strong copyleft*

A licence condition that lets anyone use, change and pass on a program, but requires that copies and derived works be passed on under the same licence. (general definition)
Weak copyleft licences, such as the LGPL, MPL and EUPL, apply the condition to the licensed files or library; strong copyleft licences, such as the GPL, extend it to the whole program built with them. (general definition)

Main article: [Licence landscape of the open-source tools](../threads/licence-landscape.md)

### Correct rounding

*Also: correctly rounded; rounding mode; rounding modes; rounding direction; faithful rounding*

Returning the floating-point number nearest to the exact result in the chosen rounding direction. A correctly rounded result is unique and so the same on every platform; maths libraries that do not round correctly give results that depend on the implementation. [Boldo et al. 2023](../sources/f/floating-point-arithmetic-survey_boldo_2023.md)

Main article: [Floating-point results across platforms](../topics/reproducibility-and-archival/floating-point-reproducibility.md)

### Correlated noise

*Also: noise correlation; correlated noise model*

Noise whose values in neighbouring pixels or voxels are not independent of each other.
Detector blur correlates the noise of projections, and reconstruction correlates the noise between voxels. [Tilley et al. 2016](../sources/m/mbir-cone-beam-focal-spot-detector-blur_tilley_2017.md) [Hendriksen et al. 2020](../sources/n/noise2inverse-denoising-tomography_hendriksen_2020.md)

Main article: [Noise and resolution (stage F)](../stages/F-noise-and-resolution.md)

### Correlation

*Also: correlated inputs; correlated input quantities; shared effects; 相関*

A statistical dependence between quantities; in an uncertainty evaluation, inputs that share an effect are correlated and their covariances enter the propagation. [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md) [GUM-6](../sources/g/gum-part6-measurement-models_jcgm_2020.md)

Main article: [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md)

### Correlation uncertainty

*Also: niepewność korelacji*

In the GPS uncertainty terms, the uncertainty in how well a specification expresses the function the part must fulfil. [Morse et al. 2018b](../sources/t/tolerancing-managing-uncertainty_morse_2018.md) [Humienny 2007](../sources/g/geometrical-tolerances-measure-new-iso_humienny_2007.md)

Main article: [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md)

### Correspondence

*Also: correspondences; point correspondence; point correspondences; putative correspondences; data association*

A pairing of a point in one data set with the point it is taken to match in the other.
ICP re-pairs points in every iteration; global methods often start from pairs proposed by feature descriptors, most of which may be wrong. [Rusinkiewicz & Levoy 2001](../sources/i/icp-variants-efficient_rusinkiewicz_2001.md) [Yang et al. 2021](../sources/t/teaser-certifiable-point-cloud-registration_yang_2020.md)

Main article: [Point-set registration: ICP and global methods](../stages/point-set-registration.md)

### Covariance

*Also: covariance matrix; covariances*

A measure of how two uncertain quantities vary together; a covariance matrix holds it for every pair of quantities, with the variances on its diagonal. (general definition)
For a rigid registration it is a 6 × 6 matrix over three rotations and three translations. [Brossard et al. 2020](../sources/i/icp-covariance-estimation-3d_brossard_2019.md)

Main article: [Uncertainty of a registration](../stages/registration-uncertainty.md)

### Coverage factor

*Also: coverage factor k; коэффициент охвата; 包含係数; fator de abrangência; factor de cobertura*

The number by which a combined standard uncertainty is multiplied to give an expanded uncertainty; the GUM chooses it from the effective degrees of freedom. [GUM (JCGM 100)](../sources/g/gum-jcgm100_jcgm_2008.md)
CT budgets in the record use k = 2. [VDI/VDE 2630-2.1](../sources/v/vdi-vde-2630-2-1-uncertainty-suitability_vdi_2015.md)

Main article: [The GUM and measurement models](../topics/uncertainty-and-conformity/gum-and-measurement-models.md)

### Coverage interval

*Also: coverage intervals; coverage probability; coverage region; coverage regions; hyper-ellipsoidal coverage region; shortest coverage interval; интервал охвата; Überdeckungswahrscheinlichkeit; probabilidade de abrangência*

An interval that contains the value of a quantity with a stated probability. (general definition)
D-SI can state uncertainty as a coverage interval with standard uncertainty, bounds and probability, and as hyper-ellipsoidal coverage regions for vectors. [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md)

Main article: [Monte Carlo, multivariate and Bayesian evaluation](../topics/uncertainty-and-conformity/monte-carlo-and-bayesian-evaluation.md)

### Crack

*Also: cracks; crack-like flaw; crack-like flaws; planar defect; planar defects; planar flaw; 割れ*

A thin separation in the material, with little volume but large area. (general definition)
NASA's flaw sizes for fracture-critical parts are framed around cracks [NASA-STD-5009C](../sources/n/nasa-std-5009c-nde-fracture-critical_nasa_2023.md); CT is poor at cracks lying unfavourably to the beam. [Waller et al. 2014](../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md)

Main article: [Defects, voids and fill (stage O)](../stages/O-defects-voids-fill.md)

### Cramér–Rao lower bound

*Also: CRLB; Cramér-Rao lower bound*

The smallest variance that any unbiased estimate can reach for given data and noise. (general definition)
One study used it to show how much material information MeV dual-energy radiographs contain; measured results tracked the bound. [Gilbert et al. 2025](../sources/m/mev-dual-energy-material-discrimination-crlb_gilbert_2025.md)

Main article: [Material discrimination, dual energy and photon counting](../topics/xray-physics-and-material-limits/material-discrimination-and-spectral-detection.md)

### Creative Commons licence

*Also: Creative Commons licences; CC BY; CC-BY; CC BY-NC; CC-BY-NC; CC BY-ND; non-commercial licence; open licence*

A family of licences for texts, data and other content: the basic form asks for credit, and variants forbid commercial use (NC), forbid derived works (ND) or require the same licence for them (SA). (general definition)
The research tagged sources under such licences as open licence, and held that NC and ND restrict reuse of the text, not of its ideas. [RESEARCH_GUIDELINES.md](../../RESEARCH_GUIDELINES.md)

Main article: [How the research was done](../about/research-method.md)

### Critical characteristic

*Also: critical characteristics; CC*

A characteristic singled out because its failure matters most; sectors define it differently.
- Nuclear dedication: a characteristic whose verification gives reasonable assurance that the item will perform its safety function. [NRC IP 43004](../sources/i/ip-43004-commercial-grade-dedication_nrc_2023.md)
- European space QA: a characteristic that is always inspected under critical-item control, never by operator self-inspection alone. [ECSS-Q-ST-20C](../sources/e/ecss-q-st-20c-rev2-quality-assurance_ecss_2018.md)
- Supplier practice: a class of special characteristic marked on the drawing, beside significant ones. [Endress+Hauser Sicherheitstechnik 2016](../sources/i/initial-sample-guideline-process-instrumentation_endress_2016.md)

Main article: [First article equivalents across sectors](../topics/first-article-inspection/fai-sector-equivalents.md)

### Critical defect

*Also: critical defects; major defect; major defects; minor defect; minor defects; критический дефект; значительный дефект; малозначительный дефект*

A defect classed by its consequence; critical, major and minor are the three classes. (general definition)
A Belarusian die-casting paper uses this split beside explicit or hidden and correctable or not. [Chechukha & Sadokha 2023](../sources/h/hpdc-defects-gas-prevention_chechukha_2023.md)

Main article: [Defect, imperfection, flaw and discontinuity](../topics/defects-by-material-and-process/defect-imperfection-flaw-vocabulary.md)

### Critical initial flaw size

*Also: CIFS; critical flaw size; critical flaw sizes*

The largest flaw a part may start service with, as found by fracture analysis. (general definition)
NASA's additive-manufacturing rules expect it from fracture mechanics, with a demonstration part to show that inspection finds it. [Waller et al. 2014](../sources/n/nde-additive-manufacturing-state-discipline_waller_2014.md) [MSFC-STD-3716](../sources/m/msfc-std-3716-lpbf-spaceflight-hardware_nasa_2017.md)

Main article: [Defect criticality and fitness for purpose](../topics/defects-by-material-and-process/defect-criticality-and-fitness-for-purpose.md)

### Critical safety item

*Also: CSI; critical safety items; aviation critical safety item; ship critical safety item*

A US defence item whose failure, malfunction or absence could cause catastrophic or critical failure, or unacceptable risk of injury or death; it may be bought only from sources the design control activity approves. [DFARS Part 209](../sources/d/dfars-part-209-contractor-qualifications_dod_2026.md)

Main article: [Authority conformity inspection and government first article testing](../topics/first-article-inspection/authority-and-government-first-article.md)

### Cross-highlighting

*Also: cross highlighting; associativity; 要素間連携; ассоциативность*

Selecting an annotation in a model highlights the faces it applies to, and the other way round. [Cheney & Fischer 2015c](../sources/p/pmi-modeling-capability-ctc-verification_cheney_2015.md)

Main article: [Semantic and presentation PMI](../topics/cad-and-pmi-inputs/semantic-and-presentation-pmi.md)

### CT calibration tube

*Also: CT tube; CT2; calibration tube*

A tubular reference object carrying steel spheres, used to calibrate the instrument geometry by a minimisation with Monte Carlo uncertainty. [Heřmánek 2017](../sources/r/reference-standards-traceable-xct_hermanek_2017.md)
A tube scanned together with the workpiece allows concurrent scale calibration. [Dewulf et al. 2022](../sources/m/metrological-traceability-performance-xct_dewulf_2022.md)

Main article: [Objects for geometry and voxel-size calibration](../topics/reference-objects/geometry-calibration-objects.md)

### CT system qualification

*Also: qualification of a CT system; CT qualification; Qualifizierung; qualification of a CT test procedure*

Showing that a CT system, or a CT test procedure for defects or dimensions, performs well enough for a given task.
ISO 15708-4 gives guidance with an overall system check and component checks. [ISO 15708-4:2025](../sources/i/iso-15708-4-qualification-preview_iso_2025.md)

Main article: [NDT standards for CT systems](../topics/ct-standards-and-verification/ndt-ct-standards.md)

### Cupping

An image artefact in which a homogeneous object shows lower grey values towards its centre than near its edges (general definition).

Main article: [Beam hardening: physics and artefacts](../topics/xray-physics-and-material-limits/beam-hardening-physics.md)

### Cut-off wavelength

*Also: cut-off; cutoff; cutoff wavelength; nesting index; λc*

The wavelength at which a surface-texture filter separates what it keeps from what it removes, for example roughness from waviness. (general definition)
ISO 16610 calls this filter setting the nesting index; ISO/TS 16610-31 gives recommended values. [ISO/TS 16610-31:2010](../sources/i/iso-ts-16610-31-robust-gaussian-regression-filter_iso_2010.md)

Main article: [ISO 16610 profile and surface filters](../stages/iso-16610-filters.md)

### Cylindricity

*Also: 円筒度; cylindrical form error*

How far a cylindrical surface departs from a perfect cylinder: the gap between two coaxial cylinders that hold all its points. (general definition)
It is evaluated by minimum zone, least-squares, maximum inscribed or minimum circumscribed reference cylinders. [Ravindra et al. 2007](../sources/m/minimum-zone-cylindricity-cmm-data_ravindra_2007.md)

Main article: [Fitting geometric elements](../stages/fitting-geometric-elements.md)
