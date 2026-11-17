# T11 — Open-source tool survey, geometry side (stages L, N, Q, S) — digest

pass-state: track complete 2026-11-16 (t11-agent)
progress: 43 entries in sources.md (3 are cross-references to T10/ITK entries); 1 exclusion; 2 blocked (SPAM source, PTB pafix; corrected by the orchestrator 2026-11-16); 5 targeted searches; ~35-tool cap exceeded slightly because short registration, CAD and record entries were grouped.

## L3 area overview

Scope: open-source software for stage L (registration), N (dimensional evaluation, CAD/STEP/PMI input, distance to CAD, thickness, filters), Q (uncertainty propagation tools) and S (results data model, certificates, provenance).
Facts come from shallow partial clones (README, licence file, source listings) read on 2026-11-16, plus PyPI and Zenodo metadata where a repository could not be read.
No evaluation or ranking is made. Entries in areas/T10 are cross-referenced, not repeated.

### Tool table (tool x stages x data levels x licence)

| tool | stages | data levels | licence (as recorded) |
|------|--------|-------------|------------------------|
| Open3D (registration side; T10) | L, N | D3-D4 | MIT |
| PCL | L | D3-D4 | BSD-3-Clause |
| TEASER++ | L | D3-D4 | MIT |
| probreg | L | D3-D4 | MIT |
| KISS-ICP | L | D4 | MIT |
| small_gicp | L | D3-D4 | MIT (bundled parts under own licences) |
| libigl | L, N | D4 | MPL-2.0 (main), GPL-3.0 (copyleft part) |
| trimesh | L, N | D4 | MIT |
| VCGlib + MeshLab | L, N | D4 | GPL-3.0 |
| PyMeshLab | L, N | D4 | GPL-3.0 |
| CloudCompare | L, N | D4 | GPL (v2 or later in header; README links v3) |
| ANTs | L | D2 | Apache-2.0 |
| elastix (+SimpleElastix, ITKElastix) | L | D2 | Apache-2.0 |
| ITK / SimpleITK registration (T10) | L | D2 | Apache-2.0 |
| SPAM | L | D2 | GPL-3.0-or-later (PyPI; source repo not read) |
| VoxelMorph | L | D2 | Apache-2.0 |
| ITK Thickness3D | N | D2-D3 | Apache-2.0 |
| localthickness | N, O | D2-D3 | GPL-3.0 |
| BoneJ thickness (T10) | O, N | D3 | BSD-2-Clause |
| OCCT | N, L | D2-D4 (CAD) | LGPL-2.1 + OCCT exception |
| pythonocc-core | N, L | D2-D4 (CAD) | LGPL-3.0 |
| CadQuery | N, L | D4 (CAD) | Apache-2.0 |
| NIST STEP File Analyzer and Viewer | N, S | D4 (CAD) | none stated in repository (NIST disclaimer only) |
| STEPcode | N, S | D4 (CAD) | BSD-3-Clause |
| StepParser | N, S | D4 (CAD) | GPL-3.0 |
| lib3mf | N, S | D4 | BSD-2-Clause |
| FreeCAD, FreeCAD-GDT | N | D4 (CAD) | LGPL-2.1 |
| Mayo | N | D4 (CAD) | BSD-2-Clause |
| QIF bindings and samples | N, S | D4 | BSL-1.0 |
| qif-validation-tools | S | all | BSL-1.0 |
| qif-brep2mesh | N | D4 | MIT |
| surfalize | N | D4 (height map) | GPL-3.0 |
| GTC (GUM Tree Calculator) | Q | all | MIT |
| uncertainties | Q | all | BSD-3-Clause |
| PyDynamic | Q | D0-D1 | LGPL-3.0 |
| EUCoM open software (spreadsheets) | Q, N | D4 | CC-BY-NC-3.0 (non-commercial clause) |
| DCC XSD | S | all | LGPL-3.0 |
| GEMIMEG tool desktop | S | all | EUPL-1.2 (wrapped web app not public) |
| DCC ontology; SI Digital Framework | S | all | CC-BY-4.0; CC-BY-3.0-IGO |
| BaSyx Python SDK (AAS) | S | all | MIT |
| prov | S | all | MIT |
| ro-crate-py | S | all | Apache-2.0 |
| in-toto | S | all | Apache-2.0 |
| highdicom, NXtomomill, CTSimU toolbox (T10) | S, Q-side simulation | D1-D3 | MIT, MIT, Apache-2.0 |
| scan2cad-deviation | L, N | D4 | none (all rights reserved) |

Correction (orchestrator, 2026-11-16, from the T12 recount by entry): 25 permissive, 1 CC-BY content, 7 weak copyleft, 7 GPL, 1 non-commercial, 2 without licence (43). The counts below are the original estimate.
Licence counts over the 43 entries (including the cross-references): permissive about 27 (MIT, BSD, Apache, BSL-1.0), weak copyleft (LGPL, MPL-2.0, EUPL-1.2) 8, strong copyleft (GPL) 7 (MeshLab/VCGlib, PyMeshLab, CloudCompare, libigl copyleft part, localthickness, surfalize, StepParser, SPAM), non-commercial 1 (EUCoM), none or not stated 2 (scan2cad-deviation, SFA).
Counts are approximate and entry-based; tools with split licences (libigl, FreeCAD plugins) are counted once.

### Topics and coverage

- Registration L (point/mesh): PCL (largest set of ICP variants, correspondence rejection, NDT, 4PCS-family, graph-based), Open3D (ICP, colored, generalized, symmetric ICP, FPFH global registration, pose graph), TEASER++ (global robust from correspondences), probreg (CPD, FilterReg, GMMReg, Bayesian CPD), small_gicp and KISS-ICP (fast fine registration, LiDAR origin), libigl and trimesh (small Procrustes/ICP helpers), CloudCompare and MeshLab (GUI).
- Registration L (volume): ITK/SimpleITK, elastix, ANTs (intensity-based, medical origin), SPAM (materials, image/volume correlation), VoxelMorph (learned). No datum/RPS-based alignment tool (ISO 5459 style) and no scan-to-CAD alignment with a CAD-derived volume were found as open code.
- CAD input and PMI: OCCT carries the STEP AP242 semantic PMI classes (XCAFDimTolObjects); pythonocc-core and CadQuery wrap OCCT; STEPcode generates schema-based readers; StepParser and NIST SFA read and report PMI; lib3mf and qif-brep2mesh handle tessellated nominals; QIF bindings read and write QIF 3.0. Mayo/OCCT forum threads show difficulty reading tolerance values from AP242 files in OCCT 7.9 (not read; named in search results).
- Dimensional evaluation N: no open minimum-zone, Chebyshev or one-sided fitting library for GD&T was found; fitting is available as plain least squares in general libraries (CloudCompare sphere and plane dialogs; Open3D/PCL RANSAC models, not recorded). Point-to-mesh distance and signed distance: libigl, trimesh, Open3D, CloudCompare, MeshLab. Thickness: ITK Thickness3D, localthickness, BoneJ (T10), libigl shape diameter function. ISO 16610/25178 filters: surfalize (Gaussian band/high/low-pass on height maps).
- Uncertainty Q: GTC (GUM), uncertainties (first order), PyDynamic (dynamic measurements), EUCoM spreadsheets (CMM virtual-model components and fit sensitivity matrices), CTSimU toolbox plus GATE/Geant4/gVXR (simulation inputs, T10). METAS UncLib has a proprietary licence statement on PyPI (excluded). No open Monte Carlo virtual-CT or virtual-CMM program found.
- Records S: DCC XSD, GEMIMEG tool, DCC ontology, SI Digital Framework graphs, BaSyx (AAS), QIF bindings/validation, prov (W3C PROV), ro-crate-py (RO-Crate), in-toto (signed step metadata), highdicom (DICOM SR in T10). No QIF Results writer producing a CT result was found; no open DICOM SR TID 1500 CT-metrology tool beyond highdicom's generic classes.

### Constraints seen (feeds P0-11 and design weighing)

- Many point-cloud libraries are C++ with Eigen, FLANN, Boost or similar; Python bindings are separate or third-party (PCL).
- GPL tools (CloudCompare, MeshLab, PyMeshLab, localthickness, surfalize, StepParser) restrict linking by non-GPL code; LGPL tools (OCCT, pythonocc, FreeCAD, PyDynamic, DCC XSD) allow dynamic linking under their terms.
- SFA is a Windows/Excel-automation Tcl program with a version-locked wrapper (freewrap 6.51); no licence file in the repository.
- SPAM's source repository is on a host whose robots.txt names AI agents: only PyPI/Zenodo metadata was read.
- GEMIMEG tool desktop wraps a web application that sits in a private submodule; only the Electron wrapper is public. The submodule URL in the repository embeds credentials; they are not recorded.
- Some tools are no longer maintained or in transition: SimpleElastix (unmaintained, merged into SimpleITK), ITK Thickness3D remote module (moved into ITK main), qif-validation-tools (last commit 2021), FreeCAD-GDT (2024), GTC (2024), localthickness (2023).
- Lock files: gemimeg-tool-desktop (package-lock.json, mise.toml); most others have tags only.

### Not found as open code (this pass)

- Minimum-zone / Chebyshev / one-sided fitting library for lines, planes, circles, cylinders, cones (NIST reference algorithms, ASU feature-fitting library: papers/theses only; code not located).
- Datum reference frame solver (ISO 5459 / ASME Y14.5 constrained alignment) and GD&T zone evaluator on a point cloud or mesh.
- Open implementation of ISO 16610 profile filters (Gaussian, robust Gaussian, spline, morphological) for roundness and straightness profiles; surfalize covers areal height-map filtering only.
- Warpage or flatness-deviation evaluation tools for CT meshes; point-to-face assignment with CAD faces from STEP (only mesh-level distances found).
- Virtual CMM / virtual CT task-specific uncertainty simulation (PTB's VCMM and pafix are described in searches; pafix lives on a PTB host that redirects to a login).
- NIST Uncertainty Machine source code (web application; no source repository found; robots.txt 404 at uncertainty.nist.gov).
- METAS UncLib (proprietary classifier on PyPI; no open source found).
- Bayesian measurement-uncertainty tools specific to dimensional metrology (generic PyMC/Stan not surveyed).
- QIF Results writers or readers for CT measurements beyond the sample files and bindings; DICOM SR TID 1500 for industrial CT.
- Signing / time-stamping of measurement records beyond in-toto metadata (not searched in depth: sigstore, RFC 3161 tools).

### Leads for T12 (and further tool passes)

- Deferred or unchecked tools: Gwyddion (SPM/areal surface analysis, GPL; SVN-hosted, not cloned), Go-ICP and libpointmatcher, Open3D RANSAC primitive fitting, PCL sample-consensus models, CGAL packages beyond meshing (K-nearest-neighbour search, optimal transformations), geomdl/NURBS libraries, OpenSCAD, FreeCAD Part module for distance queries, Slicer, ITKElastix, SimpleITK elastix integration, Software Heritage tooling, BagIt/OCFL tools, sigstore, ExifTool for provenance, metrolopy (GPL-3.0-only on PyPI, repository not located), uncertainties-style Monte Carlo packages (mcerp, others).
- Literature leads named in search results (not read): Mohan et al. 2015 feature-fitting library (doi:10.1007/s12541-015-0272-1, Springer: TDM-reserved host), Shakarji and Clement 2004 Chebyshev reference algorithms, Tehnicki Vjesnik 2020 survey of non-commercial flatness software, Manlay et al. 2024 Python virtual CMM, Oliveira Neto et al. 2022 open tool for deviated point clouds, Stamati et al. 2020 SPAM (JOSS).
- Corpus cross-links for T12: T04 (TEASER++, VoxelMorph, SPAM, ITK registration), T05 (thickness tools, libigl, localthickness, fitting reference algorithms), T09 (highdicom, DMC toolkit named; auditweave on PyPI named), P0-03 (SFA, QIF, lib3mf), P0-12 (GEMIMEG, DCC), P0-06 (NIST Uncertainty Machine).
- Open questions: how DCC, D-SI, QIF and AAS identifiers map onto each other in code (no tool found that converts between them); whether a point-cloud/mesh library can read STEP PMI directly (none does in the entries read).

### Saturation estimate

Candidate list covered except deferred leads; of the last ten distinct lookups (SPAM, METAS, EUCoM, PyDynamic, minimum-zone search, scan-to-CAD search, virtual CMM search, STEP PMI search, prov/ro-crate/in-toto, StepParser) about five yielded new relevant tools.
Discovery was seeded by named candidates; open-ended discovery by stage (e.g. GD&T evaluation, datum solving) found little, which is itself recorded as the not-found list.
Area not saturated under the 9.3 rule.

### Terminology

ICP (point-to-point, point-to-plane, GICP, colored, trimmed); FPFH; 4PCS; CPD; NDT; TLS (truncated least squares); Procrustes; pose graph; signed distance; Hausdorff distance; minimum zone; Chebyshev fit; one-sided fit; GPS/GD&T; PMI (semantic, graphic); XDE/XCAF; AP242; Part 21; QIF; DCC; D-SI; AAS; PROV; RO-Crate; GUM; GUM Supplement 1 Monte Carlo; virtual CMM; ISO 16610 profile filter; ISO 25178 areal parameters; local thickness; medial axis.
