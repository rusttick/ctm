pass-state: track complete 2026-11-13 (t09-agent)
progress: pass finished with 23 entries (21 after the orchestrator removed 2 duplicates of Phase 0 entries, 2026-11-13), 3 exclusion lines (1 IEEE personal-use stamp item, 2 hosts with AI-agent reservations: ptb.de, wrap.warwick.ac.uk), 12 blocked or metadata-only leads, 0 supplanted.

# T09 — Scan planning, scale correction, results data model — digest

## L3 area overview

Scope: stage A (scan planning, any level), stage G (scale correction, D2-D4) and stage S (results data model, all levels, with record integrity absorbed from proposed P0-21).
Phase 0 already holds the standards and specifications (QIF, DICOM PS3, DCC / D-SI, PROV, PREMIS, RO-Crate, in-toto, RFC 3161, BSI TR-ESOR); this track collected papers and methods and cross-references those entries rather than repeating them.
Keys are slugs in `sources.md` of this folder unless marked "xref" (entry held in another area).
One pass: seed plus targeted snowball, English only (no language sweep run; no lead pointed to another language except the Chinese-origin voxel-size preprint, which is in English).
Most of the NDT.net iCT papers that dominate scan-planning and scale-correction literature are bot-walled; the list of metadata-only leads is at the end.

Topics and coverage:

1. Scan planning: parameter selection (A; any level)
   - Design-of-experiments route (central composite design, response surface) using projection CNR as the response: [ct-parameter-optimization-cnr-cfrp_casaccia_2024].
   - Simulation-based set-up: virtual scanner (gVXR) with seeded defects, Nelder-Mead over pose and distances, objective a spatial "inspection performance map": [xray-simulation-gvxr-ct-setup_vidal_2024].
   - xref P0-08: [ct-voltage-selection-material-density_ostrowska_2024] (voltage vs density), [prefilter-tube-voltage-optimisation-simulation_mueller_2021], [digital-industrial-radiology-training-guidelines_iaea_2015]; xref P0-07 L_p,max.
   - Not obtained (walled): Fraunhofer simulation-based planning of orientation, kV and prefilter; RWTH optimal imaging parameters for monomaterial workpieces and Unity ray-casting pose prediction; workpiece-orientation quality criteria (iCT 2020, 2022); Brierley et al. inspection performance map.
2. Scan planning: orientation and trajectory (A)
   - Completeness-based projection selection: graded Tuy score, submodular greedy with MILP certificate [soft-tuy-completeness-projection-selection_schneider_2026]; continuous gradient-based pose optimisation with attenuation penalty [gradient-trajectory-optimisation-sparse-view-cbct_schneider_2026].
   - Reachability and collision-free planning from CAD for twin-robot systems [twin-robot-ct-maximum-reachability_schnitzer_2026].
   - Statements in these papers about objectives: shortest X-ray path (beam hardening, photon starvation), edge-informative directions, Tuy-Smith completeness, detectability index, voxel-wise completeness with detector offsets.
   - xref T04: multi-pose and orientation selection digests (iso-ts-15530-2-multiple-orientations_iso_2026, registration-based-multi-orientation-tomography_kostenko_2018).
   - Excluded: view covariance loss selection (IEEE personal-use stamp); leads: Fischer 2016 object-specific trajectory optimisation (detectability index, CAD), Linde 2025 few-view robot CT, RoboCT overview, hexapod trajectories.
3. Scale correction (G; D0-D4)
   - Review of the options: calibrate SRD/SDD before reconstruction, rescale voxel size afterwards from calibrated lengths scanned with or inside the part, or full geometry calibration from a sphere framework [traceability-dimensional-xct-review_ferrucci_2021].
   - Measured comparison of misaligned vs rescaled vs geometry-adjusted data, simulation and experiment [geometry-calibration-reprojection-simulated_ferrucci_2018], [geometry-calibration-reprojection-experimental_ferrucci_2018].
   - Scale from two radiographs of a calibrated 2D hole grid (no CT scan, before/after for drift) with validation at three institutes [radiographic-scale-calibration-validation_neuschaeferrube_2022 (P0-09)].
   - Voxel size as a function of table position from sphere projections [voxel-size-automatic-calibration-cbct_yang_2013]; workshop slides on traceable reference objects and CT-plus-CMM combination [ct-traceability-calibration-accuracy-slides_dewulf_2013].
   - Drift and temperature: linear drift across a scan series treated by regression [material-thickness-ct-metrology-thermal-drift_schlecht_2014]; xref P0-09 [temperature-induced-errors-xct_katic_2020], [two-ball-phantom-ct-measurement-accuracy_scherberich_2025], [xct-dimensional-cultural-heritage_vigorelli_2023]; xref P0-08 [thermal-drift-geometric-errors-ct_deoliveira_2014]; xref T08 geometry calibration entries.
   - Not obtained (walled): Lifton et al. voxel size correction and reference workpiece (NDT.net, SPIE); Zemek et al. small-field voxel calibration; Illemann et al. detector/focal-spot positions and grid methods; Bircher iCT 2019; source tracking for focal-spot drift; temperature-induced tube target displacement; flat-panel detector geometry correction; standard uncertainty due to voxel size (Precision Eng. 2022).
4. Results data model (S)
   - How uncertainty is carried in exchange standards: STEP qualified measures, QIF MeasuredDecimalType with optional combinedUncertainty, no mandatory uncertainty [uncertainty-representation-data-transfer-standards_rios_2020 (P0-05)]; xref P0-12 D-SI / Semantic SI ontology (Jordan 2025), P0-05 / P0-03 QIF Results and Statistics entries, [knowledge-graph-as-inspected_kwon_2020] (STEP+QIF mapped to a knowledge graph; the only STEP-to-QIF mapping paper found; xref P0-05).
   - A published results model with image references: DICOM SR measurement report (TID 1500) with coded units, ROI by value or by reference, tracking identifiers [highdicom-python-library-dicom-annotations_bridge_2021]; xref P0-04 dicom-ps3_nema_2026.
   - What a traceability claim must carry per calibration link [metrological-traceability-faq-nist-policy_possolo_2021].
   - Inspection record with detector-model provenance and image hash [bladechain-engine-blade-inspection-traceability_hafez_2026].
   - No paper was found that maps QIF Results to DCC / D-SI, or that maps DICOM SR measurements to metrology models; the web search returned only vendor pages and discussion threads (not used).
5. Provenance of results (S; xref P0-11)
   - Scoping study of provenance needs in metrology and industry, survey of PROV-family techniques, gap analysis [provenance-curation-quality-metrology_cheney_2021].
   - xref P0-11 PROV-DM / PROV-O / PREMIS / RO-Crate / in-toto entries; xref P0-03 [qif-end-to-end-demo-imts_huang_2016], [testing-digital-thread_hedberg_2016].
6. Record integrity and tamper evidence (S; absorbed P0-21, result records only)
   - Signing inside the data file: X.509 signature blocks with trace metadata in STEP and QIF, hierarchical multi-signature [embedding-x509-certificates-3d-models_hedberg_2016].
   - Append-only logs: hash chain with sealed trails and the need for external anchoring [auditweave-tamper-evident-evidence-layer_nakrani_2026]; tree-based history with logarithmic membership and consistency proofs and agreed deletion [tamper-evident-logging-data-structures_crosby_2009]; Merkle log with signed heads and third-party auditors [merkle-log-certificate-transparency-v2_laurie_2021]; signed statements plus receipts from transparency services [scitt-architecture-transparent-supply-chains_birkholz_2026].
   - Ledger approaches: permissioned ledger with off-chain evidence by content hash [bladechain-engine-blade-inspection-traceability_hafez_2026]; calibration-chain status and revocation on a public ledger [secure-calibration-traceability-iot_shah_2020].
   - xref P0-05 / P0-11 / P0-12: G-ENAC-24, PI 041, BSI TR-ESOR, RFC 3161, RFC 4998 / 6283 evidence records, in-toto, PAdES (all in Phase 0).
   - All integrity entries are non-CT; each states tamper-evidence, not tamper-resistance, and several need an external anchor or trust root.

Data levels per method (summary):
- Planning methods (A) need no scan data; they use CAD or a prescan, scanner kinematics and a spectrum or material model; any level.
- Scale methods (G): radiographic grid and sphere-projection methods use D0 (projections); rescaling from calibrated lengths uses D2; the correction can be applied to D2-D4 data (a scalar on lengths), but geometry-based adjustment needs D0 and a re-reconstruction.
- Results-model and integrity methods (S): level-independent; they attach to whatever result object exists (D5-like or the project's own).

Gaps and open questions (documented, not resolved):
- No open paper compares scale-correction strategies at D2-D4 when only a reconstructed volume and a calibrated voxel size are delivered.
- No paper found on scale correction for D4 surfaces (mesh rescaling) as a separate case.
- Orientation optimisation for dimensional accuracy (path length, multi-material) is known only through walled iCT papers and a search snippet; no readable source in this pass.
- Mapping between QIF, DCC / D-SI and DICOM SR: no source; D-SI numeric resolution loss and the QIF optional-uncertainty issue are open in the Phase 0 notes.
- Record integrity papers are not CT-specific; none ties a signature to a CT volume or projection set (xref P0-04 archival gap).
- Hall and White "Digital representation of measurement uncertainty" (Measurement: Sensors 2021) is the key D-SI uncertainty paper and is walled.

Saturation estimate: not saturated for A and G (most relevant papers sit behind NDT.net, IOP, ScienceDirect and Springer walls; the open reachable set was small); S is largely covered by Phase 0 with 6 new method papers; the last ten distinct queries returned about 30-40 % new items on A/G (mostly walled) and under 10 % new on S.

Terminology (original-language terms collected): voxel size correction / Voxelgrößenkorrektur; scale factor / Maßstabsfaktor; Skalenkorrektur; scan planning / Scanplanung; Durchstrahlungslänge (penetration length); Werkstückorientierung (workpiece orientation); Normalenvektor-Abdeckung (coverage); tamper-evident / manipulationssicher; Nachweiskette (evidence chain); Prüfprotokoll (inspection record); Radiography in reversal orientation technique (RRT); mean grid distance (MGD); inspection performance map; reachability.

Blocked or metadata-only leads (access class):
- Fischer et al. 2016 Object Specific Trajectory Optimization for Industrial X-ray CT, doi:10.1038/srep19135 (nature.com BW).
- Hall & White 2021, doi:10.1016/j.measen.2021.100074 and doi:10.3390/metrology1020011 (ScienceDirect, MDPI 403); White 2025 Provenance in the context of metrological traceability, doi:10.3390/metrology5030052 (MDPI 403).
- Lifton et al. voxel size correction / reference workpiece (ndt.net id 14606; SPIE 8769); Zemek et al. doi:10.58286/23714; Zemek/Blazek voxel size calibration doi:10.58286/25109; Bircher et al. iCT 2019 paper 43 (NDT.net BW).
- Fraunhofer simulation-based planning (publica.fraunhofer.de, Anubis wall); RWTH records 1033355 and 751633 (JS challenge); Brierley et al. 2019 doi:10.1016/j.ndteint.2019.102127 (ScienceDirect).
- Linde et al. 2025 few-view robot CT (ScienceDirect); Practical part-specific trajectory optimisation doi:10.1007/s10921-022-00888-9 (Springer TDM reservation); RoboCT overview doi:10.3390/s25103076 (MDPI).
- Stopping rules for iterative reconstruction with dimensional XCT (Precision Eng.; pii S0141635925000315; WRAP host reserves AI use); PTB EMRP Good Practice Guide CT 2016 (ptb.de reserves AI use by name).
- IEEE-stamped: Lin et al. view covariance loss doi:10.1109/TPAMI.2025.3600072 (excluded).
