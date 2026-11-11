# AREAS

The living list of research areas.
Status values: `todo`, `active`, `pass:<seed|snowball|lang|gap>`, `saturated`, `proposed`, `merged-into:<id>`, `dropped:<why>`.
Saturation is defined in `RESEARCH_GUIDELINES.md` § 9.3.
Areas may be added, merged or split at any time; record the change in the changelog at the bottom.

## Phase 0 — domain, standards, physics

| id    | area                                                                 | status |
|-------|----------------------------------------------------------------------|--------|
| P0-01 | FAI processes across industries                                      | pass:lang |
| P0-02 | GD&T / GPS dialects and semantics                                    | pass:lang |
| P0-03 | Input representations: CAD, PMI, characteristic definition           | pass:lang |
| P0-04 | CT volume and projection data formats and metadata                   | pass:lang |
| P0-05 | Output and report formats                                            | pass:lang |
| P0-06 | Metrology fundamentals: uncertainty, traceability, decision rules    | pass:lang |
| P0-07 | CT metrology standards and performance verification                  | pass:lang |
| P0-08 | X-ray physics and material limits                                    | pass:lang |
| P0-09 | Reference objects and calibration artefacts                          | pass:lang |
| P0-10 | Defect taxonomies by material and process                            | pass:lang |
| P0-11 | Reproducibility and long-term archival concepts                      | pass:lang |
| P0-12 | Digital quality infrastructure                                       | pass:lang |
| P0-13 | Defect criticality and fitness-for-purpose acceptance                | proposed |
| P0-14 | CT-native (volumetric) acceptance criteria versus 2D radiographic ones | proposed |
| P0-15 | Engineering-material composition and density data                    | proposed |
| P0-16 | Phase-contrast edge effects in lab micro-CT                          | proposed |
| P0-17 | Virtual and digital reference objects and their validation           | proposed |
| P0-18 | Product-standard tolerancing dialects                                | proposed |
| P0-19 | Conformity decisions across many characteristics                     | proposed |
| P0-20 | Uncertainty and traceability of machine-learning measurement stages  | proposed |
| P0-21 | Integrity and tamper-evidence of inspection and test records         | proposed |

Scope notes:
- P0-01: aerospace (AS9102, IAQG), automotive (PPAP/AIAG, VDA), medical device, defence, energy, rail,
  ISO 9001 generic, and others; process steps, required records, per-cavity / per-tool practice.
- P0-02: ASME Y14.5, the ISO GPS suite (ISO 1101, 5459, 14405, 8015, 2692, 1660, 17450, ...), DIN, JIS, GB/T, GOST and others;
  semantics, datums, modifiers, how dialects differ, and how they map onto each other.
- P0-03: STEP AP203/AP214/AP242 (semantic and presentation PMI), QIF (ISO 23952), JT, IGES, 3D PDF/PRC,
  2D drawings (vector and scanned), DMIS, plain characteristic lists; every input source, whoever authors it.
- P0-04: TIFF stacks, RAW plus header, NRRD, MetaImage, HDF5/NeXus, Zarr/OME-Zarr, DICONDE (ASTM E2339 and related), VTK, and others;
  the metadata needed for metrology (geometry, voxel size, spectrum, filters, detector).
  Vendor manuals are excluded (§ 4.3); open format specifications and standards are allowed.
- P0-05: AS9102 forms, PPAP PSW and dimensional results, VDA, QIF Results/Statistics, DMIS output, ISO 10012 records,
  SPC exchange formats (e.g. AQDEF; its specification comes from a commercial vendor, so check it against § 4.3),
  CMM report conventions, other industry forms.
- P0-06: JCGM GUM and its supplements, VIM, ISO 14253 decision rules, ISO 15530 series, MSA (AIAG, VDA 5), Bayesian metrology,
  task-specific uncertainty, traceability chains.
- P0-07: ISO 10360-11, VDI/VDE 2630 series, ASTM E1441/E1570/E1695/E1672/E1935, ISO 15708 series, ASME B89.4.23, JIS, GB/T and others;
  interlaboratory comparisons (CT Audit and others).
- P0-08: attenuation and interaction physics, spectra, beam hardening, scatter, photon starvation, metal and multi-material effects,
  detector physics, focal spot, geometric unsharpness, penetration limits by material and thickness; public data (e.g. NIST XCOM).
- P0-09: spheres, ball bars, plates, step gauges, hole plates, tetrahedra, multi-material and dimensional phantoms,
  calibration practice, materials and stability of artefacts.
- P0-10: every manufacturing process with equal weight (e.g. additive manufacturing, casting, composites lay-up and moulding,
  forming, joining and welding, machining, moulding of polymers and elastomers, sintering of powders (MIM/CIM/PM),
  assembly, electronics manufacture, and any others found); defect definitions, classification standards and acceptance criteria.
- P0-11: reproducible builds, bit-for-bit reproducibility, provenance models (W3C PROV and others), software and data archival
  (OAIS, Software Heritage), digital preservation of measurement records; concepts only (tools are in P2-12).
- P0-12: machine-readable certificates and quality documents: digital calibration certificates (DCC), D-SI units and uncertainty,
  digital reference-material documents (DRMD), digital certificates of conformity (D-CoC), Asset Administration Shell quality
  submodels, XML signing (XAdES/XML-DSig), persistent identifiers linking design, inspection and results data.
  Proposed by P0-03, P0-05 and P0-06 in B1.

- P0-13 (proposed by P0-10 in B2): fracture-mechanics limits (BS 7910, API 579, NASA fracture control), effect-of-defect studies;
  several sources state that workmanship quality levels are not fitness-for-purpose criteria.
- P0-14 (proposed by P0-10 in B2): almost all acceptance limits found are 2D (projected area, % porosity, void % of joint area);
  BDG P 203 and NASA-STD-6030 examples are the only CT-native criteria found; how 2D criteria map to volumetric measures.
- P0-15 (proposed by P0-08 in B2): alloy, polymer, ceramic and filler compositions and densities needed to compute attenuation of real materials.
- P0-16 (proposed by P0-08 in B2): phase-contrast edge enhancement in micro-focus lab CT and its effect on surface determination; not searched yet.
- P0-17 (proposed by P0-09 in B2): virtual or digital reference objects and how they are validated; overlaps P1-01; could merge into P0-09 or P1-01.

- P0-18 (proposed by P0-02 in B3): product standards that define their own tolerance terms outside ISO GPS
  (EN 755-9, EN 12020-2 extrusions; EN 10243 forgings; ISO 1328 gears; ISO 13920 welded constructions); could be P0-02 gap fill.
- P0-19 (proposed by P0-06 in B3): joint or total risk of a wrong decision across all characteristics of a first article;
  only the IUPAC/CITAC guide found, nothing for GPS characteristics.
- P0-20 (proposed by P0-06 in B3): uncertainty and traceability of learned measurement stages; one 2026 review found (PW);
  overlaps P1-17 and P1-19.
- P0-21 (proposed by P0-05 in B5): integrity, data control and tamper-evidence of inspection and test records (G-ENAC-24, ISO/IEC 17020:2026
  data clause, Korean anti-forgery and digital test reports, blockchain QC records, Russian Order 2510); spans P0-05, P0-11 and P0-12.

Scope additions from B1 (for the snowball and gap-fill passes):
- P0-01: FAI analogues in sectors that do not use the term (medical IQ/OQ/PQ process validation, nuclear commercial-grade
  dedication, space MIP/MRR/EIDP, Russian first-lot qualification tests); model-based or digital FAI;
  sectors not yet searched (shipbuilding, electronics/IPC, castings and forgings, additive build qualification,
  semiconductor equipment, packaging).
- P0-02: surface texture indications (ISO 21920, ISO 25178, legacy ISO 1302); process-specific tolerancing
  (ASME Y14.8, ISO 8062, ISO 10135); legacy dialect editions found on old drawings and mapping between editions
  (ANSI Y14.5M-1982, ASME Y14.5M-1994, older ISO 1101, DIN 7167, DIN ISO 2768).
- P0-03: tessellated-only nominals (STL, 3MF, AMF) and how tolerances attach to them; drawing-practice standards and
  vector drawing formats (ASME Y14.100, ISO 128, ISO 129-1, DXF, ISO 32000-2 / PDF/E, ECMA-363 U3D).
- P0-05: industry forms not yet searched (rail ISO/TS 22163, nuclear, oil and gas, space ECSS, electronics IPC,
  NDT report clauses for castings and welds, additive build reports).
- P0-06: VDI/VDE 2617, DIN 1319, ISO 10012, ISO/TS 23165, ISO 14253-3/-4; task-specific and Bayesian uncertainty theses.
- P0-07: accreditation and proficiency testing (ISO/IEC 17043, interlaboratory comparisons in general).

Scope additions from B6:
- P0-10: battery electrode and cell manufacture (calendering and coating defects; Günther 2023, TUM), proposed by P0-10; resistance spot welding, investment casting,
  aluminium extrusions and sheet-forming springback now have first sources; still thin: mechanical assembly, foams, machining subsurface damage,
  adhesive-bonding acceptance, polymer powder-bed fusion; crosswalk between national casting-defect schemes (partly answered by Jakubec 2015).
- P0-12: machine-readable conformity statements (decision rule, acceptance limits, per-point pass/fail, false accept/reject; DKD-E 6-1, refType), with P0-06;
  instrument and artefact identifiers (check characters, UUIDs as DCC identifiers, IEC 61406). General English snowball still to do (seed and language passes only).
- P0-07: GB/T 48559-2026 and JIS Z 3110:2017 (leads from P0-04); no Chinese JJF for dimensional CT found; national ILCs not found outside existing ones.
- P0-09: DGZfP channel still yields (linac and high-energy IQIs and test bodies); NMIJ monograph no. 8 (blocked).
- P0-04 / P0-11: no source in any language on archiving CT volume or projection data or on lossy-compression error bounds for measurement data (gap fill).
- P0-11: evidential-value material (BSI TR-ESOR, re-time-stamping) feeds proposed P0-21.
- P0-16: leads VUT 2016 (phase contrast in CT), KIT 2016 (Talbot–Lau), from P0-08.

Scope additions from B5:
- P0-01: EU CPR type determination and FPC, PED; classification-society type approval (IACS UR Z26, DNV, LR, ABS, PRS); API Q2, ISO 29001,
  IOGP JIP33; ГОСТ РВ 15 / ДСТУ В 15 test categories; legal status of FAI/PPAP approval.
- P0-02: ST SEV / RGW unified standards behind the Soviet, Polish and Czechoslovak legacy dialects; JIS B 0021/0022/0024/0420-1 (retry JSA after 2026-11-11).
- P0-03: product data quality and definition-quality checking now has a non-English strand (ISO 10303-59, JSPE PDQ series, Chinese
  completeness checks, VDA 4955); possible future split.
- P0-05: KOLAS-R report rules, NMPA Announcement 126 annex; OIML "part 3" test-report pattern as a precedent for normative report layouts.
- P0-06: total risk across many characteristics (with P0-19); ČIA MPA 10-01 forbids an overall conformity statement built from partial ones.
- P0-07, P0-10: Czech CT-metrology theses (CTU, VUT, UTB, Charles University), lead from P0-05. P0-12: AIST DCC review (Takatsuji 2023), VNIIFTRI 2024.

Scope additions from B4:
- P0-04: archival of CT projection and volume data (no Library of Congress assessment for DICOM, NIfTI, NRRD or Zarr found);
  acceptable error bounds for lossy compression of CT measurement data (no metrology guidance found); with P0-11.
- P0-07: national CT standards and accreditation documents (GB/T 37158, KS, GOST R, DAkkS/DKD, UKAS/NPL);
  EN ISO 15708-5 and ISO/ASTM PWI 52971 as they appear; ISO 10360-11 history (project abandoned 2018–2020).
- P0-09: NPL modular artefact framework for AM XCT (euspen 2025, PRE25116); still thin: heavy-metal and high-energy artefacts,
  CFRP and adhesive stability, foams, glass, elastomers, fibre orientation, sphere form and homogeneity.
- P0-10: still no readable source for mechanical-assembly defects (NASA-STD-5020 lead), foams, sheet forming,
  aluminium extrusion, investment casting; thermal-spray coatings standards only; polymer PBF leads only.
- P0-11: Research Object model, ProvONE, emulation-as-a-service, National Academies 2019 report (not served).
- Phase 1 (for P1 refinement): reproducible arithmetic for iterative reconstruction (bitwise-reproducible CG on CPU and GPU, from P0-11).

Scope additions from B3:
- P0-01: GOST 15.309, GJB 908A (2024 edition?), DFARS 209.3 and the DoD FAI data item, API Q1/Q2, ASME NQA-1,
  classification-society type approval; language sweep leads in the digest.
- P0-03: additive-manufacturing product definition (ASME Y14.46, AM file formats); quality checks on a supplied definition
  (semantic-error detection, conformance testing).
- P0-05: ECSS-Q-ST-10-09 nonconformance DRD, ECSS-E-ST-10-03 test DRDs; construction and medical-device inspection report forms.
- P0-06: ISO 22514 parts 3, 5, 6, 8.
- P0-07, P0-09: dimensional-artefact DCCs (gauge blocks, hole plates, CMM), shared with P0-12.
- P0-12: digital accreditation symbol / accreditation status in seal certificates; GS1 Digital Link (check its IP-policy terms first);
  links between machine-readable certificates and CT reference objects or CT results (none found).

Scope additions from B2:
- P0-04: projection-geometry description conventions (few circular-scan parameters versus a geometry vector per projection).
- P0-07: AM-specific CT standards (ISO/ASTM TR 52905 and similar); NMI comparison methodology (KCRV, E_n, χ² tests), overlapping P0-06.
- P0-08: X-ray source stability (focal-spot drift, target wear, off-focal radiation); reconstructing the spectrum from tube and filter
  metadata; open gaps: scatter physics, photon starvation and noise statistics, free kV-versus-thickness tables.
- P0-09: artefacts for heavy metals and high-energy CT; artefacts for composites, fibres, foams, elastomers and glass;
  calibration of the spheres themselves (diameter, form, homogeneity); long-term stability of CFRP frames and adhesives.
- P0-10: assembly-level defects (missing or misplaced parts, fastener seating, gaps, interference); thin processes: machining,
  sheet forming, extrusion, rolling, drawing, polymer AM, glass (ISO 10110-7), elastomers, adhesive bonding, PCB fabrication,
  PM (MPIF 35), foams, coatings, investment and die casting.
- P0-11: emulation and virtualisation as preservation strategies; archival formats for volumetric and point data (with P0-03/04/05);
  non-determinism of GPU and machine-learning components; IP status of compression codecs used inside data formats (with P0-04).

## Phase 1 — theoretical algorithms (draft; refine before Phase 1 starts)

| id    | area                                                                     | status |
|-------|--------------------------------------------------------------------------|--------|
| P1-01 | Forward models and CT simulation                                         | todo   |
| P1-02 | Reconstruction                                                           | todo   |
| P1-03 | Geometry calibration and misalignment correction                         | todo   |
| P1-04 | Artefact correction                                                      | todo   |
| P1-05 | Volume preprocessing: denoising, deconvolution, normalisation            | todo   |
| P1-06 | Scale and voxel-size calibration and correction                          | todo   |
| P1-07 | Surface determination and sub-voxel edge localisation                    | todo   |
| P1-08 | Segmentation, multi-material, partial volume                             | todo   |
| P1-09 | Surface representation: meshing, point extraction, mesh/point processing | todo   |
| P1-10 | Registration and alignment                                               | todo   |
| P1-11 | Geometric feature extraction and fitting                                 | todo   |
| P1-12 | GD&T / GPS evaluation algorithms                                         | todo   |
| P1-13 | Nominal–actual comparison, wall thickness, warpage, deformation          | todo   |
| P1-14 | Defect detection and characterisation                                    | todo   |
| P1-15 | Microstructure characterisation                                          | todo   |
| P1-16 | Assembly and multi-part analysis                                         | todo   |
| P1-17 | Measurement uncertainty estimation and propagation                       | todo   |
| P1-18 | Data quality assessment and detection of data limitations                | todo   |
| P1-19 | Learned and data-driven methods across all stages                        | todo   |
| P1-20 | PMI / GD&T interpretation and feature recognition                        | todo   |
| P1-21 | Measurement planning and automation                                      | todo   |

Scope notes:
- P1-01: ray tracing, polychromatic models, Monte Carlo photon transport, detector and focal-spot models, virtual CT.
- P1-02: analytic (FBP, FDK, helical), algebraic, statistical, model-based iterative, sparse-view, limited-angle,
  laminography, learned reconstruction.
- P1-04: beam hardening, scatter, metal and high-density artefacts, rings, cone-beam artefacts, motion and drift,
  detector lag and afterglow.
- P1-07: iso-50 %, local adaptive thresholds, gradient-based, model-fitting, sub-voxel methods, multi-material interfaces.
- P1-10: CAD-to-volume, datum-based, best fit, RPS, ICP variants, robust and global registration.
- P1-11: least squares, Chebyshev/minimum zone, maximum inscribed / minimum circumscribed, robust fitting, sampling strategies.
- P1-12: datum reference frames, form, orientation, location, profile, runout, size (ISO 14405), material modifiers, virtual condition.
- P1-14: voids and porosity, cracks, inclusions, delamination, density variation, foreign bodies; probability of detection.
- P1-15: fibre orientation and length, filler distribution, foams and cells, other microstructure CT can resolve.
- P1-17: GUM propagation, Monte Carlo, simulation-based, bootstrap, Bayesian, sensitivity analysis,
  propagation through a multi-stage pipeline.
- P1-18: SNR, CNR, MTF and resolution, local quality metrics, detectability limits, per-measurement confidence.
- P1-19: cross-cutting; every entry records its training-data requirements.
- P1-20: semantic PMI processing, automatic feature recognition from B-rep, recognition of GD&T in 2D drawings (vector and scanned).
- P1-21: scan parameter selection, part orientation, automated inspection planning.

## Phase 2 — open-source apps and libraries (draft; refine before Phase 2 starts)

| id    | area                                                            | status |
|-------|-----------------------------------------------------------------|--------|
| P2-01 | Reconstruction and CT simulation toolkits                       | todo   |
| P2-02 | Volume and image processing, segmentation (incl. Fiji/ImageJ)   | todo   |
| P2-03 | ML frameworks, models, annotation tools for volumetric data     | todo   |
| P2-04 | Mesh, point cloud and surface processing                        | todo   |
| P2-05 | CAD kernels; STEP/PMI/QIF/JT/DMIS parsers; drawing/OCR tools    | todo   |
| P2-06 | Geometric fitting, GD&T/GPS evaluation, metrology libraries     | todo   |
| P2-07 | Uncertainty, statistics, Monte Carlo, GUM libraries             | todo   |
| P2-08 | Data formats and I/O libraries                                  | todo   |
| P2-09 | Visualisation                                                   | todo   |
| P2-10 | Reporting and document generation                               | todo   |
| P2-11 | Workflow, orchestration, provenance tracking                    | todo   |
| P2-12 | Reproducibility and packaging tooling                           | todo   |
| P2-13 | Public datasets, phantoms, benchmarks, reference data           | todo   |
| P2-14 | End-to-end open-source CT analysis applications                 | todo   |

Scope notes:
- P2-12: Nix, Guix, Spack, conda-lock/pixi, containers with pinned digests, reproducible-builds practice,
  SBOM (SPDX, CycloneDX), Software Heritage; record each tool's constraints.
- P2-13: CT datasets of engineered objects, phantoms, round-robin data, labelled defect data (needed by P1-19).

## Changelog

- 2026-11-08: initial list created in the planning session.
- 2026-11-08: after B1, added P0-12 (digital quality infrastructure) and scope additions for P0-01/02/03/05/06/07.
- 2026-11-09: after B2, P0-04/07/08/09/10/11 at pass:seed; proposed P0-13 to P0-17; scope additions from B2.
- 2026-11-09: after B3, P0-01/02/03/05/06 at pass:snowball, P0-12 at pass:seed; proposed P0-18 to P0-20; scope additions from B3.
- 2026-11-10: after B4, P0-04/07/08/09/10/11 at pass:snowball (none saturated); scope additions from B4; no new areas proposed.
- 2026-11-10: after B5, P0-01/02/03/05/06 at pass:lang; proposed P0-21; scope additions from B5.
- 2026-11-11: after B6, P0-04/07/08/09/10/11/12 at pass:lang (none saturated; P0-07 and P0-04 language sweeps near); scope additions from B6; no new areas proposed.
