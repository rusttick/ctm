# T10 — Open-source tool survey, imaging side (stages B–K, O) — digest

pass-state: track complete 2026-11-13 (t10-agent)
progress: 38 software entries in sources.md; 1 exclusion; 3 blocked; ~35-tool cap reached, deferred leads listed in log.md and below.

## L3 area overview

Scope: open-source software for stages B (projection correction), C (geometry calibration), D (reconstruction), E (volume artefact correction), F (noise, resolution), G, H, I, J, K and O,
plus simulators, spectrum generators and CT data I/O libraries. Data levels D0–D3. Geometry-side tools (registration, fitting, GD&T, CAD, uncertainty, reporting) belong to T11.
Facts come from local partial clones (git log, tags, licence files, README, build files, source listings); GitHub REST API use: 3 requests.
No evaluation or ranking is made; every entry lists only stated facts and constraints.

### Tool table (tool x stages x data levels x licence)

| tool | stages | data levels | licence (SPDX, as recorded) |
|------|--------|-------------|------------------------------|
| ASTRA Toolbox | D | D0-D1 | GPL-3.0 |
| TIGRE | D, F | D0-D1 (+D2 TV) | BSD-3-Clause |
| RTK | B, D | D0-D1 | Apache-2.0 |
| CIL | B, C, D | D0-D1 | Apache-2.0 |
| tomopy | B, C, D | D0-D1 | BSD-style custom (Argonne) |
| tomosipo | C, D | D0-D1 | GPL-3.0-only |
| LEAP | B, D, E, F | D0-D3 | MIT |
| mbircone | B, D | D0-D1 | BSD-3-Clause |
| svmbir | D | D0-D1 | BSD-3-Clause |
| DIRECTT GUI | D, E | D0-D1 | GPL-2.0 |
| XCal | B, C | D0-D1 | BSD-3-Clause |
| noise2inverse | F | D0-D2 | GPL-3.0 |
| msdnet | D, F, J | D2-D3 | MIT |
| nnU-Net | J, O | D2-D3 | Apache-2.0 |
| scikit-image | F, I, J, K, O | D2-D3 | BSD-3-Clause |
| ITK | F, H, I, J, K | D2-D3 | Apache-2.0 |
| SimpleITK | F, H, I, J | D2-D3 | Apache-2.0 |
| MorphoLibJ | F, J, O | D2-D3 | LGPL-3.0 |
| Trainable Weka Segmentation | J, O | D2-D3 | GPL-3.0 (+GPL-2.0 part) |
| PoreSpy | F, J, O | D2-D3 | MIT |
| BoneJ | O | D3 | BSD-2-Clause |
| structure-tensor | O | D2-D3 | MIT |
| VTK | K | D2-D4 | BSD-3-Clause |
| Open3D | K | D2-D4 | MIT |
| CGAL (meshing packages) | K | D2-D4 | GPL-3.0-or-later / LGPL-3.0-or-later per file |
| gVXR | A, B | D0 | BSD-3-Clause (PyPI statement) |
| GATE 10 | A | D0 | LGPL-3.0 |
| Geant4 | A | D0 | Geant4 Software License 1.0 (custom) |
| CTSimU toolbox | A, B, F | D0-D2 | Apache-2.0 |
| SpekPy | A, B | D0 | MIT |
| xpecgen | A, B | D0 | GPL-3.0 |
| spektr 3.0 | A | D0 | none (all rights reserved); README only |
| xraylib | A, B | D0 | BSD-style (3-clause) |
| NXtomomill | B (input layer) | D0-D1 | MIT |
| hdf5plugin | I/O | D0-D3 | MIT (+ bundled filters under other licences) |
| numcodecs | I/O | D0-D3 | MIT |
| Bio-Formats | I/O | D2-D3 | GPL-2.0 (+ BSD-style components) |
| highdicom | I/O, J outputs | D1-D3 | MIT |

Licence counts (38 entries): permissive 27 (including the custom Geant4 licence and the Argonne BSD-style licence), copyleft 10 (strong: ASTRA, tomosipo, xpecgen, DIRECTT GUI, noise2inverse, TWS, Bio-Formats, CGAL per-file; weak LGPL: MorphoLibJ, GATE),
non-commercial 0, none 1 (spektr 3.0).
The GPL-3.0 tools ASTRA and tomosipo are the projector backends that CIL, tomopy, noise2inverse and the DIRECTT GUI call (stated in their entries).

### Topics and coverage

- Reconstruction toolboxes (D): ASTRA (projectors and FBP/FDK/SIRT/CGLS/EM/DART), TIGRE (FDK and many iterative/TV methods), RTK (FDK, iterative, 4D, spectral; ITK-based), CIL (variational framework with plugins),
  tomopy (parallel-beam, many stripe-removal methods), tomosipo (geometry layer), LEAP (projectors plus pre-processing and denoising), mbircone/svmbir (model-based iterative), DIRECTT GUI. Corpus links are in each entry.
- Projection-side correction (B): RTK (gain, lag, scatter-glare, I0), tomopy (normalise, stripe removal, distortion), CIL (normaliser, ring remover), LEAP (outlier, deblur, ring, scatter), mbircone (defective pixels, weights), CTSimU toolbox (flat field).
  No open tool found in this pass that implements a general beam-hardening linearisation with calibration-phantom fitting other than LEAP's multi-material BHC and XCal's spectral estimate (both described only at feature level).
- Geometry calibration (C): only CIL (centre of rotation, laminography geometry), tomopy (centre finding, alignment), XCal (spectral, not geometric) and geometry-description layers (tomosipo, RTK geometry files) were found; phantom-based cone-beam geometry calibration code was not found among the tools surveyed.
- Volume artefact correction and noise/resolution (E, F): LEAP, noise2inverse, msdnet, TIGRE TV, scikit-image/ITK restoration filters, CTSimU toolbox MTF; MTF/NPS measurement tools beyond the CTSimU routine were not found.
- Interpolation, surface determination (H, I): only generic image-library functionality (ITK, SimpleITK, scikit-image); no open tool found implementing probabilistic interpolation or PSF-model edge fitting from T02 corpus entries.
- Segmentation (J): scikit-image, ITK/SimpleITK (level sets, watershed, MRF), MorphoLibJ, Trainable Weka Segmentation, msdnet, nnU-Net, PoreSpy (SNOW).
- Surface extraction (K): scikit-image (marching cubes), VTK (flying edges, marching cubes, surface nets, decimation, smoothing), ITK mesh sources, Open3D (Poisson, ball pivoting, decimation, outlier removal), CGAL (reconstruction, repair, Mesh_3).
- Defects, porosity, fibres (O): PoreSpy, BoneJ, MorphoLibJ, scikit-image regionprops, structure-tensor (orientation), nnU-Net/TWS for defect segmentation. No open tool found in this pass that implements probability-of-detection or void-size-uncertainty estimation.
- Simulation and spectra (A): gVXR, GATE/Geant4, CTSimU toolbox plus scenario files, SpekPy, xpecgen, spektr (no licence), XCal, xraylib.
- Data I/O: NXtomomill (NXtomo), hdf5plugin and numcodecs (compression filters), Bio-Formats and highdicom (TIFF/DICOM). CIL has NeXus, Nikon and ZEISS readers; TIGRE has Nikon, Varian, Philips loaders.

### Reproducibility constraints seen (feeds P0-11 concepts)

- Lock files found in the clones: PoreSpy (uv.lock), nnU-Net bounds, CIL conda environment files; most others have only tags and version ranges.
- GPU-dependent numerical results: ASTRA, TIGRE, RTK(CUDA), LEAP, msdnet, nnU-Net, noise2inverse (README warns that a different ASTRA version changes pixel intensities).
- Packaging channels: PyPI, conda-forge, a project conda channel (ASTRA, CIL); TIGRE is not on PyPI (README); GPL/LGPL components at runtime in several stacks (CIL with ASTRA plugin).
- Source availability: gVXR source hosted on SourceForge (code browsing disallowed by robots; PyPI wheels available); spektr has no licence; CGAL is distributed primarily as release tarballs per its README.
- Tools with older last activity: msdnet (2021), noise2inverse (2021), spektr (2022), mbircone (2024), tomopy (2025-10), CTSimU toolbox (2025-06).

### Gaps and open questions (collected, not evaluated)

- No open implementation found for: geometry calibration from phantom scans in cone-beam lab CT, MTF/NPS phantoms evaluation beyond CTSimU, sub-voxel edge/surface determination with uncertainty, probabilistic interpolation, scale correction (G), POD for CT defects.
  These may exist as author code linked from papers (not all T02/T03/T08 implementations-mentioned items were chased within the ~35-tool cap).
- Deferred leads: napari plugins, ome-zarr-py, pydicom, Savu, ODL, TomoPhantom, ccpi-regularisation, CASToR, AIR Tools II, nxtomo/tomoscan, MeshLab/PyMeshLab, trimesh, libigl, McXtrace, MCNP6 (distribution terms not checked),
  NxS Tool and VXI (no public repository found), SAM-based tools, OpenPNM, the `localthickness` Python package, the author code named in T07/T08 entries (isucsp/imgRecSrc, dsr-benchmark, ManifoldPlus, maxflow_algorithms, Vox2tet).
- Licence nuance to settle later: tomopy licence text is BSD-style with a marking clause for modified versions; gVXR licence file not read; CGAL licence is per package; Geant4 licence has additional conditions (see entry).

### Leads for T11 (geometry side; not surveyed here)

- Registration: ITK/SimpleITK registration modules, Open3D registration pipelines (ICP, colored ICP, global), TEASER++ (named in T04), ANTs, SPAM, VoxelMorph.
- Fitting and thickness: BoneJ thickness, ITK Thickness3D remote module, the `localthickness` package, CGAL packages beyond meshing, libigl.
- Uncertainty and simulation: GATE/Geant4 and gVXR as simulation back ends for simulation-based uncertainty; CTSimU scenario/metadata files (ctsimu-scenarios repository, cloned: clones/github.com__BAMresearch__ctsimu-scenarios); NIST STEP File Analyzer, QIF tools (P0-03).
- DICOM/NeXus metadata tools (highdicom, nxtomomill) for reporting and provenance (S).

### Saturation estimate

Candidate list from the task was covered except items deferred above; of the last ten distinct tool lookups (LEAP, noise2inverse, MorphoLibJ, TWS, GATE, structure-tensor, highdicom, Geant4, xraylib, CGAL), about six were new relevant tools,
because the search was seeded by named candidates and not by open-ended discovery. The area is not saturated by the 9.3 rule; open-ended discovery queries (e.g. by stage name) were not run.

### Terminology

- FDK (Feldkamp-Davis-Kress); FBP; SIRT; SART; OS-SART; CGLS; MLEM/OSEM; ASD-POCS; MBIR (model-based iterative reconstruction); MACE; qGGMRF; DART; DIRECTT;
  supervoxel; separable footprint; matched projector pair; Siddon ray tracing; centre of rotation (CoR); stripe/ring removal; Paganin phase retrieval;
  SNOW (sub-network of the oversegmented watershed); local thickness; mean intercept length (MIL); structure tensor (sigma, rho); marching cubes; flying edges; surface nets; quadric decimation; Poisson reconstruction;
  NXtomo, NeXus, HDF5 filter, Blosc, Zarr, DICOM SEG; spectrum, HVL, kerma; CTSimU scenario file.

