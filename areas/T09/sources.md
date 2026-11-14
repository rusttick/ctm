### traceability-dimensional-xct-review_ferrucci_2021
- cite: Ferrucci, M.; Ametova, E. (2021). Charting the course towards dimensional measurement traceability by x-ray computed tomography. Meas. Sci. Technol. 32(9):092001. doi:10.1088/1361-6501/abf058
- lang: en
- type: journal
- tier: T1
- copyright: FR
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=931374 (NIST-hosted publisher PDF; library/traceability-dimensional-xct-review_ferrucci_2021.pdf/.txt; no terms stamp seen; tsapps.nist.gov has no robots.txt)
- found: 2026-11-13 WebSearch "voxel size correction calibrated sphere reference scale factor X-ray CT"
- areas: T09 (cross-ref T01, T08)
- stages: G, Q, C
- data-levels: D0 (pre-reconstruction geometry/scale), D2 (post-reconstruction rescaling)
- summary: Topical review of traceability of CT dimensional measurements. Section 3.1 compares ways to calibrate the length scale: (a) calibrate source-to-rotation-axis and source-to-detector distances before reconstruction, (b) rescale the voxel size after reconstruction from a linear fit of CT-measured to calibrated lengths of a reference object scanned together with the part or of calibrated features embedded in the part, (c) full seven-parameter geometry calibration from projections of a calibrated sphere framework, with the sphere centres as the length standard.
  Reports that voxel size is a convention (pixel size divided by magnification) and that rescaling acts on data reconstructed with an imperfect back-projection geometry.
  Also covers empirical, simulation-based (Monte Carlo) and model-based uncertainty routes (xref T01).
- concepts: voxel rescaling factor, SRD/SDD calibration, two-sphere reference, PCB hole-grid, embedded calibrated features, seven-parameter geometry, nuisance parameters, scale traceability, spectrum-dependent detector position
- inputs/outputs: in: projections or reconstructions of a calibrated reference (ball bar, grid, sphere framework); out: voxel size (or SRD/SDD) with residual uncertainty entering the budget
- materials/conditions: review; examples at voxel sizes about 9-40 um
- reported-results: reported by sources it reviews: Zemek two-sphere SRD/SDD method gave centre distances within 0.05 voxel; Illemann saw detector longitudinal position vary up to 100 um with tube voltage; detector flatness peak-to-peak about 1 mm (Luthi)
- stated-limitations: validation on the same object used for calibration may mislead; use a separate validation object
- follow-up: Illemann et al. (PCB/grid magnification, 2015 and later); Zemek et al. (two-sphere SRD/SDD); Katic et al. 2020 (xref P0-09 temperature-induced-errors-xct_katic_2020); Kumar et al. (ball-bar sensitivity to positioning); Ferrucci et al. 2018 (geometry calibration with sphere framework)

### soft-tuy-completeness-projection-selection_schneider_2026
- cite: Schneider, L.-S.; Maier, A. (2026). Soft Tuy-Completeness for Robust Projection Selection in Cone-Beam CT. arXiv:2605.24023 [cs.CV] (v1, 20 May 2026)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2605.24023 (preprint v1; library/soft-tuy-completeness-projection-selection_schneider_2026.pdf/.txt)
- found: 2026-11-13 WebSearch "arxiv task-driven acquisition trajectory optimization cone-beam CT detectability non-circular industrial inspection"
- areas: T09
- stages: A
- data-levels: any (planning stage; needs geometry model of scanner and region of interest, optionally a CAD/occlusion model)
- summary: Replaces the binary Tuy completeness test (does every plane through the object cut the source path) by a graded near-orthogonality score and a resolution-aware saturated coverage objective for choosing a subset of projection directions that focus on a region of interest.
  Shows the discrete selection problems are NP-complete (reduction from Set Cover); proposes a submodular greedy method (1-1/e guarantee) and a mixed-integer linear programme that certifies optimality of the greedy result.
  Introduces an "effective spatial resolution" diagnostic that maps directional sampling gaps to feature size without reconstructing.
  Origin mostly medical (C-arm); the mathematics is geometry-only and the introduction cites industrial object-aware planning (CAD-based detectability-index optimisation).
- concepts: Tuy data completeness, soft near-orthogonality score, saturated coverage, submodular greedy, MILP certificate, effective spatial resolution (ESR), occlusion, projection budget
- inputs/outputs: in: candidate source positions, target region, occlusion/visibility model, projection budget; out: selected projection set and ESR diagnostic
- materials/conditions: simulated benchmark, six target regions, several budgets, four occlusion conditions
- reported-results: pooled median greedy-to-MILP objective ratio 0.998 (authors)
- stated-limitations: idealised detector geometry and visibility in earlier discrete completeness methods (the paper's motivation); validated in simulation
- follow-up: Fischer et al. 2016 doi:10.1038/srep19135; Herl et al. (task-specific trajectories, multiple features); Maier et al. 2015 doi:10.1007/978-3-662-46224-9_10; Clackdoyle & Noo 2020 doi:10.1109/trpms.2019.2918222

### bladechain-engine-blade-inspection-traceability_hafez_2026
- cite: Hafez, M.; Ouda, E.; Eltoum, M.A.M.; Salah, K.; Abdulrahman, Y. (2026). A Blockchain-based Traceability System for AI-Driven Engine Blade Inspection ("BladeChain"). arXiv:2603.08288 [cs.CR] (v1, 9 Mar 2026)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2603.08288 (preprint v1; library/bladechain-engine-blade-inspection-traceability_hafez_2026.pdf/.txt)
- found: 2026-11-13 WebSearch "blockchain tamper-evident inspection records manufacturing quality measurement results hash chain audit trail paper"
- areas: T09 (cross-ref P0-11 provenance, P0-05 G-ENAC-24 integrity)
- stages: S
- data-levels: D5-like (inspection results with attached image evidence); concept applies at any level
- summary: Permissioned-ledger design for inspection records of serialised parts shared among manufacturer, operator, repair shop and regulator.
  Inspection artefacts (images) are stored off-chain and bound to the on-chain record by content identifier and SHA-256 hash; each record carries the detector model name and version, defect list with per-defect confidence, overall pass/fail/critical result, inspector identity, organisation and timestamp.
  A state machine over the ledger triggers inspections by hour, cycle or calendar thresholds.
  Gives a concrete field list for an inspection record with model provenance.
- concepts: Hyperledger Fabric, chaincode state machine, endorsement policy, off-chain storage by content hash, IPFS CID, model-version provenance, tamper detection by hash recomputation
- inputs/outputs: in: inspection image, detector output, actor identity; out: on-chain record plus verifiable artefact hash
- materials/conditions: prototype with up to 100 blades; aero-engine blade borescope inspection (not CT)
- reported-results: tamper detection by hash verification in about 17 ms; 100 % life-cycle completion at 26 operations per minute versus a centralised SQL baseline (authors, prototype)
- stated-limitations: prototype scale; honest-majority assumption among endorsing organisations
- follow-up: Section II references on blockchain for aviation traceability

### auditweave-tamper-evident-evidence-layer_nakrani_2026
- cite: Nakrani, V. (2026). AuditWeave: A Tamper-Evident, Auditor-Navigable Evidence Layer for AI-Assisted and Data-Transformation Workflows. arXiv:2607.09682 [cs.LG] (v1, 14 Jun 2026)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2607.09682 (preprint v1; library/auditweave-tamper-evident-evidence-layer_nakrani_2026.pdf/.txt)
- found: 2026-11-13 WebSearch (same query as bladechain)
- areas: T09 (cross-ref P0-11)
- stages: S
- data-levels: any (record layer)
- summary: Append-only ledger whose events are linked by a SHA-256 hash chain; a small event vocabulary spans retrieval-augmented and tabular data-transformation steps so one conclusion can be traced to its evidence.
  Within a sealed ledger any modification, reordering, insertion or deletion is detected by chain verification.
  States that this is tamper-evidence, not tamper-resistance: an attacker who can recompute the whole chain defeats it, so the chain head must be anchored to an external append-only reference (external timestamping / root anchoring discussed as an extension).
- concepts: hash-chained ledger, seal, Trail, event vocabulary, chain-head anchoring, evidentiary ancestry
- inputs/outputs: in: workflow events; out: sealed trail plus verification report
- materials/conditions: reference Python library without runtime dependencies; non-CT, document/data workflows
- reported-results: tens of microseconds per event recording overhead; every injected mutation flagged across four mutation classes in 2,000 randomised trials (author)
- stated-limitations: no protection against full-chain recomputation without external anchoring; assumes events are recorded faithfully
- implementations-mentioned: PyPI package "auditweave" (licence not checked)

### ct-parameter-optimization-cnr-cfrp_casaccia_2024
- cite: Casaccia, S.; Pandarese, G.; Castorani, V.; Revel, G.M. (2024). Design of an experimental approach based on the contrast-to-noise ratio measurement for X-ray computed tomography parameters optimization applied to a carbon fiber-reinforced polymer materials scan. Acta IMEKO 13(3):1-8. doi:10.21014/actaimeko.v13i3.1789
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-3.0
- read-copy: https://acta.imeko.org/index.php/acta-imeko/article/download/1789/3019 (publisher PDF; library/ct-parameter-optimization-cnr-cfrp_casaccia_2024.pdf/.txt; robots.txt allows; no tdmrep)
- found: 2026-11-13 OpenAlex "scan parameter selection X-ray CT measurement uncertainty penetration length"
- areas: T09 (cross-ref P0-08 parameter choice)
- stages: A
- data-levels: any (planning; CNR measured on D0/D1 projections, validated on D2)
- summary: Design-of-experiments route to scan parameters: a four-factor five-level central composite design (voltage, filter, exposure time, source-detector distance) with contrast-to-noise ratio measured on projection images as the response; quadratic response-surface model; stationary point gives the predicted optimum, which is then validated by extra scans and CNR on reconstructed images.
  Tube current is not a free factor in the studied scanner (set from voltage).
  Projections saturating the detector linear range are excluded using greyscale limits.
- concepts: central composite design (CCD), response surface methodology (RSM), CNR on projections, ANOVA, linearity limits, saturation exclusion
- inputs/outputs: in: set of trial scans over parameter grid; out: fitted quadratic CNR model and optimal parameter combination
- materials/conditions: CFRP; 80-160 kV, exposure 2000-10000 ms, filter and distance levels per table; one commercial cone-beam system named as a fact
- reported-results: model R2 97.1 % (authors); the predicted optimum agreed with highest CNR measured on reconstructed images in validation scans
- stated-limitations: one material and one scanner; objective is CNR, not dimensional accuracy
- follow-up: Khalifa et al. (DOE review, cited); RSM-based CT parameter papers cited in section 1

### geometry-calibration-reprojection-simulated_ferrucci_2018
- cite: Ferrucci, M.; Hermanek, P.; Ametova, E.; Carmignato, S.; Dewulf, W. (2018). Measurement of the X-ray computed tomography instrument geometry by minimization of reprojection errors - implementation on simulated data. Precision Engineering 54:7-20 (accepted manuscript). doi:10.1016/j.precisioneng.2018.03.012
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://zenodo.org/record/2586859 (accepted manuscript, record licence CC-BY-4.0; library/geometry-calibration-reprojection-simulated_ferrucci_2018.pdf/.txt; zenodo robots.txt allows /api/records/*/files)
- found: 2026-11-13 OpenAlex "CT length measurement error correction using calibrated reference spheres"
- areas: T09 (G; cross-ref T08 stage C)
- stages: G, C
- data-levels: D0 (projections of the sphere reference), applied to D2
- summary: Measures the cone-beam geometry (detector position, orientation, rotation-axis position) by minimising reprojection errors of the sphere centres of a calibrated reference object (a sphere tube designed to limit overlaps), then compares three ways to treat a misaligned scan: leave as is, rescale the voxel size, or reconstruct with the measured geometry.
  Gives a worked scale-correction comparison: sphere centre-to-centre errors up to 1175 um in the misaligned data fell to below 220 um with voxel rescaling and within 2 um after geometry adjustment (simulation).
  The reference object need not be aligned; its pose enters as nuisance parameters.
- concepts: reprojection error minimisation, CT2 calibration tube, nuisance parameters, voxel rescaling vs geometry adjustment, parameter coupling of rotation-axis and detector longitudinal positions
- inputs/outputs: in: projections of a sphere reference with known sphere-centre coordinates; out: seven geometric parameters, SRD/SDD, effective voxel size
- materials/conditions: simulated data, magnification 2.94 in the example; reconstruction and measurement with commercial packages named as facts
- reported-results: as in summary (simulation); radius errors up to about 100 um unchanged by rescaling, within 1 um after adjustment
- stated-limitations: simulated data only (experimental follow-up is a separate paper); other error sources (beam hardening, scatter, drift) not included
- follow-up: Ferrucci et al. 2018 experimental part doi:10.1016/j.precisioneng.2018.05.007; Stolfi & De Chiffre (3D artefact for concurrent scale calibration); Illemann et al. 2022 doi:10.1088/1361-6501/ac74a3

### embedding-x509-certificates-3d-models_hedberg_2016
- cite: Hedberg, T.D., Jr.; Krima, S.; Camelio, J.A. (2016). Embedding X.509 Digital Certificates in Three-Dimensional Models for Authentication, Authorization, and Traceability of Product Data. J. Comput. Inf. Sci. Eng. 17(1):011008 (accepted manuscript, NIST copy). doi:10.1115/1.4034131
- lang: en
- type: journal
- tier: T1
- copyright: PD (NIST official contribution, "not subject to copyright in the United States" per its disclaimer; co-authors outside NIST, so treat as PD for the NIST part)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=920392 (author accepted manuscript; library/embedding-x509-certificates-3d-models_hedberg_2016.pdf/.txt)
- found: 2026-11-13 WebSearch "mapping QIF measurement results to digital calibration certificate OR AP242 ..."
- areas: T09 (cross-ref P0-03 QIF, P0-12 signing)
- stages: S
- data-levels: any (record layer; applies to CAD/QIF/STEP files carrying results)
- summary: Method for putting X.509 certificate-based digital signatures inside product-data files (STEP Part 21, QIF, PDF/PRC, JT) so a result or model carries authentication, authorisation and a traceability trail ("who did what when").
  Proposes a signature block called a trace that holds a signature plus free metadata and allows several signatures along a hierarchy (a signature may vouch for an earlier signed file rather than all preceding bytes), because the then-current STEP edition 3 signature covers all bytes before it and has no placeholder for transformation metadata.
  Shows an implementation of signatures in QIF 2.1 and an aerospace use case; an open-source "digital manufacturing certificate" toolkit is mentioned.
- concepts: X.509 PKI, digital manufacturing certificate (DMC), signature block with metadata (PKCS_TRACE), multi-path hierarchical signing, authentication / authorisation / traceability, certificate authority, XML-DSig in QIF
- inputs/outputs: in: product-data file (STEP, QIF, PDF/PRC, JT), signer certificate; out: signed file with trace metadata; verification of signer and integrity
- materials/conditions: not CT-specific; examples use CAD/PMI and QIF documents
- reported-results: qualitative use case; gaps found in STEP and QIF signature support were taken to the standards bodies (as stated)
- stated-limitations: the approach does not itself provide security mechanisms beyond the certificates; key and certificate management left to future work; metadata recommendations still to be developed
- implementations-mentioned: Digital Manufacturing Certificate (DMC) toolkit (open source per authors; licence not checked)
- follow-up: ISO 10303-21 edition 3 signature clauses; QIF signature block (xref P0-03 QIF 3.0)

### tamper-evident-logging-data-structures_crosby_2009
- cite: Crosby, S.A.; Wallach, D.S. (2009). Efficient Data Structures for Tamper-Evident Logging. Proc. 18th USENIX Security Symposium, pp. 317-334.
- lang: en
- type: conference
- tier: T2
- copyright: FR (open-access proceedings PDF; no terms stamp seen)
- read-copy: https://www.usenix.org/legacy/event/sec09/tech/full_papers/crosby.pdf (publisher PDF; library/tamper-evident-logging-data-structures_crosby_2009.pdf/.txt; robots.txt does not list /legacy/; tdmrep 404)
- found: 2026-11-13 own knowledge lead from tamper-evident-logging search; URL taken from the venue's paper list pattern and verified by download
- areas: T09 (cross-ref P0-11, P0-12)
- stages: S
- data-levels: any (record layer)
- summary: Defines tamper-evidence of an append-only log by an auditing game: an untrusted logger serves clients and must prove to auditors (a) that a given event is in the log and (b) that the log as seen now extends the log as seen earlier.
  Gives a tree-based history structure with logarithmic-size membership and consistency proofs, contrasted with a classic hash chain whose proof for one event is linear in the log length.
  Adds authenticated search results over event attributes so a server can delete old events in an agreed way while proving nothing else was removed.
- concepts: tamper-evident log, history tree, membership proof, incremental (consistency) proof, commitment signed per event, untrusted logger, auditor, authenticated deletion
- inputs/outputs: in: event stream, signing key; out: signed commitments and logarithmic proofs
- materials/conditions: prototype on an 80-million-event syslog trace
- reported-results: 3 KB proof versus about 800 MB for a hash-chain trace at 80 million events; 1,750 events per second on one core (10,500 with signatures offloaded) (authors)
- stated-limitations: tamper-resistance is not claimed; auditors must exchange commitments to detect forked views
- follow-up: Schneier & Kelsey secure audit logs (1999, ACM TISSEC; not read); Merkle-tree logs in RFC 9162

### merkle-log-certificate-transparency-v2_laurie_2021
- cite: Laurie, B.; Messeri, E.; Stradling, R. (2021). Certificate Transparency Version 2.0. RFC 9162, IETF (Experimental), December 2021.
- lang: en
- type: standard
- tier: T1
- copyright: FR (IETF Trust RFC)
- read-copy: https://www.rfc-editor.org/rfc/rfc9162.txt (library/merkle-log-certificate-transparency-v2_laurie_2021.txt; robots.txt allows)
- found: 2026-11-13 gap check for Merkle-tree audit logs (corpus holds RFC 3161 timestamping in P0-12)
- areas: T09 (cross-ref P0-12, P0-11)
- stages: S
- data-levels: any (record layer)
- summary: Specifies a public append-only log built on a Merkle tree, with signed tree heads, inclusion proofs (an item is in the log) and consistency proofs (a later tree extends an earlier one), checked by independent auditors and monitors.
  Section 2.1 gives the tree definition and proof generation and verification algorithms independent of the certificate use case; the concept is cited here as a generic method for tamper-evident record logs with third-party witnessing.
- concepts: Merkle tree hash, signed tree head, inclusion proof, consistency proof, log, monitor, auditor
- inputs/outputs: in: log entries; out: signed tree head and proofs
- materials/conditions: protocol for TLS certificates; the tree and proof algorithms are generic
- reported-results: none (specification)
- stated-limitations: Experimental status; not a standards-track document
- follow-up: tamper-evident-logging-data-structures_crosby_2009 (design basis of logarithmic proofs)

### geometry-calibration-reprojection-experimental_ferrucci_2018
- cite: Ferrucci, M.; Ametova, E.; Carmignato, S.; Dewulf, W.; et al. (2018). Measurement of the X-ray computed tomography instrument geometry by minimization of reprojection errors - implementation on experimental data. Precision Engineering 54 (accepted manuscript; author list as on the Zenodo record, check). doi:10.1016/j.precisioneng.2018.05.007
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://zenodo.org/record/2586851 (accepted manuscript, record licence CC-BY-4.0; library/geometry-calibration-reprojection-experimental_ferrucci_2018.pdf/.txt)
- found: 2026-11-13 OpenAlex locations for the simulated-data companion paper
- areas: T09 (G; cross-ref T08 stage C)
- stages: G, C
- data-levels: D0 (sphere-reference projections), D2 (validation by reconstruction)
- summary: Experimental companion to the simulated-data paper: the sphere-reference geometry measurement is applied to an experimental twinned cone-beam instrument; effects of projection count and stepped versus continuous rotation on parameter quality are studied; the result drives a physical re-alignment of the instrument.
  Gives a measured comparison of scale-error treatments on a validation object: maximum sphere centre-to-centre error 843 um in the initial (misaligned) data, about 82 um after voxel rescaling, under 20 um after adjustment (about the focal spot size of 23.6 um).
  Rescaling removed the length-dependent part of the error but not the sphere-form distortion.
- concepts: voxel rescaling factor from calibrated lengths, geometry adjustment, stepped vs continuous rotation, validation object different from calibration object
- inputs/outputs: in: projections of CT2 sphere reference, CMM-calibrated sphere centres (CMM MPE 2 + L/300 um); out: instrument geometry, physical adjustment, rescaling factor
- materials/conditions: 100 kV maximum; flat-panel detector; test objects are sphere plates; commercial reconstruction software named as a fact
- reported-results: as in summary (authors, one instrument)
- stated-limitations: single experimental instrument; residual errors from other sources not addressed
- follow-up: geometry-calibration-reprojection-simulated_ferrucci_2018

### twin-robot-ct-maximum-reachability_schnitzer_2026
- cite: Schnitzer, J.; Sathyanarayana Raju, V.R.; Erdebil, N.E.; Herl, G.; Maier, A. (2026). Pushing the boundaries of robotic computed tomography: automated twin-robot CT scan with maximum reachability. Sci. Rep. 16:20331. doi:10.1038/s41598-026-56718-9
- lang: en
- type: journal
- tier: T1
- copyright: OL:CC-BY-4.0
- read-copy: https://opus4.kobv.de/opus4-thd/files/453/41598_2026_Article_56718.pdf (repository copy of publisher PDF, TH Deggendorf OPUS; DC.rights CC BY 4.0; no robots.txt on host, 404)
- found: 2026-11-13 OpenAlex "scan planning X-ray CT part pose selection simulation CAD model path length"
- areas: T09
- stages: A
- data-levels: any (planning; works from CAD geometry and robot kinematics)
- summary: Planning method for region-of-interest scans of large parts with two robots (source and detector): the CAD geometry of the part defines the collision-free workspace, inverse kinematics gives reachable source and detector poses, and extra degrees of freedom (variable source-detector distance, detector rotation, linear axis positions) are added to widen reachability.
  A data-completeness criterion (Tuy-type coverage of viewing directions) scores each candidate region of interest.
  Demonstrated by batch simulation on a car body-in-white over 273 ROI positions.
  The introduction surveys object-specific trajectory objectives: shortest X-ray path (avoid beam hardening and photon starvation), edge-informative directions, Tuy-Smith completeness, detectability index, voxel-wise completeness with detector offsets.
- concepts: twin-robot CT, reachability, inverse kinematics, collision-free workspace from CAD, workspace coverage, data completeness criterion, region-of-interest trajectory, digital-twin simulation
- inputs/outputs: in: CAD of part and environment, robot models, ROI list; out: reachable pose sets and coverage metric per ROI
- materials/conditions: automotive body-in-white (large sheet-metal assembly); simulation only
- reported-results: with all added degrees of freedom a 220-degree arc criterion reached at 66.3 % of positions versus 43.6 % for the coupled baseline (authors, simulation)
- stated-limitations: simulation; robot positioning inaccuracies handled elsewhere (stated as a separate challenge)
- follow-up: Herl dissertation on multipositional tomography (FAU; host reserves AI use, not read); Linde et al. few-view robot-based CT trajectory optimisation; Hiller et al. faulty scanning trajectories in robot-based CT; Bauer PhD thesis TUM (trajectory optimisation for sparse CT); Fischer et al. 2016 doi:10.1038/srep19135; Schneider et al. learning-based trajectory optimisation for twin-robot CT

### xray-simulation-gvxr-ct-setup_vidal_2024
- cite: Vidal, F.P.; et al. (2024). X-ray simulations with gVXR as a useful tool for education, data analysis, set-up of CT scans, and scanner development. Proc. SPIE 13152 (Developments in X-Ray Tomography XV). doi:10.1117/12.3025315
- lang: en
- type: conference
- tier: T2
- copyright: FR (repository author copy, no terms stamp seen)
- read-copy: https://orbi.uliege.be/bitstream/2268/323992/1/SPIE_2024___shorter_paper.pdf (author copy; library/xray-simulation-gvxr-ct-setup_vidal_2024.pdf/.txt; orbi robots.txt allows bitstreams; /.well-known/tdmrep.json requested separately returned a not-found page)
- found: 2026-11-13 OpenAlex "specimen orientation pose prediction multi-material CT scan ray casting"
- areas: T09 (cross-ref P0-08 gVXR named; T10 tool survey)
- stages: A
- data-levels: any (planning; produces simulated D0)
- summary: Overview paper of the open-source GPU X-ray simulator gVXR (Beer-Lambert on triangle meshes) with applications to CT planning.
  Section 4.3 uses simulation to test feasibility of resolving the interface between two similar ceramics and seeded defects before scanning.
  Section 4.5.3 describes a framework (by a manufacturing technology centre) that configures gVXR setups, seeds defects into a part, tracks defect positions as the part is reoriented, and maximises an "inspection performance map" at the defect locations using a Nelder-Mead simplex over rotations, translations and source-to-object distance.
  In the worked example (additively manufactured titanium aerofoil, 225 kV, 400 mm detector) the optimiser raised magnification toward the bracket region and tilted the part, accepting a longer path length for a higher magnification.
- concepts: virtual X-ray scanner / digital twin of scanner, scan planning by simulation, defect seeding, inspection performance map, Nelder-Mead pose and distance optimisation, field-of-view check at sampled points
- inputs/outputs: in: part mesh, material densities, source spectrum, detector model, seeded defects; out: simulated projections and optimised pose/geometry parameters
- materials/conditions: Ti-6Al-4V aerofoil (250 x 15 x 70 mm), ceramics kernels in zirconia matrix; simulation
- reported-results: qualitative improvement of defect indication in magnification and contrast after optimisation (authors); optimiser checked only 7 positions for field of view, so part of the bracket fell outside the scan (authors' stated shortcoming)
- stated-limitations: field-of-view check too sparse; noise and scanner digital twins under validation
- implementations-mentioned: gVXR (open source, licence not checked here), WebCT web app; Python framework for automatic setup configuration (not stated as released)
- follow-up: Brierley, Nye, McGuinness (2019) Mapping the spatial performance variability of an X-ray CT inspection, NDT&E Int. 107:102127

### highdicom-python-library-dicom-annotations_bridge_2021
- cite: Bridge, C.P.; Gorman, C.; Pieper, S.; Doyle, S.W.; Lennerz, J.K.; Kalpathy-Cramer, J.; Clunie, D.A.; Fedorov, A.Y.; Herrmann, M.D. (2022). Highdicom: A Python library for standardized encoding of image annotations and machine learning model outputs in pathology and radiology. arXiv:2106.07806 (v3, 8 May 2022); journal version J. Digit. Imaging 35:1719-1737
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2106.07806 (preprint v3; library/highdicom-python-library-dicom-annotations_bridge_2021.pdf/.txt)
- found: 2026-11-13 WebSearch "DICOM Structured Reporting measurements quantitative analysis results representation provenance ..."
- areas: T09 (cross-ref P0-05 DICOM SR TID 1500, P0-04 DICONDE)
- stages: S
- data-levels: D5-like (results object) referencing D2/D3 volumes and segmentations
- summary: Describes how analysis results are encoded in DICOM Structured Reporting using the generic Measurement Report template (TID 1500): coded finding types, numeric measurements with coded units, qualitative evaluations, tracking identifiers, regions of interest stored by value (3D spatial coordinates) or by reference to segmentation images and segments, and the image reference that ties the result to its source series.
  Medical origin; transfers as a worked example of one published results model with references to source images and graphics, and of a typed object API that enforces the template constraints.
- concepts: DICOM SR, TID 1500 Measurement Report, TID 1501 / TID 300 / TID 1419 sub-templates, coded concepts, NUM content item, SCOORD3D, IMAGE reference, tracking identifier, observer context, subject context
- inputs/outputs: in: image references, ROI graphics or segmentations, measurements with units; out: DICOM SR document
- materials/conditions: pathology and radiology use cases; non-medical use not shown
- reported-results: interoperability demonstrated with several open-source viewers and archives (authors)
- stated-limitations: only a subset of SR templates implemented; medical concept vocabularies
- implementations-mentioned: highdicom (open-source Python library, GitHub; licence not checked here); dcmqi, 3D Slicer, dcm4chee-arc-light, dicomweb-client named
- follow-up: dcmqi (Herz et al. 2017, Cancer Res. 77:e87); Fedorov et al. DICOM for quantitative imaging biomarker development; DICOM PS3.16 TID 1500 (xref P0-04 dicom-ps3_nema_2026)

### provenance-curation-quality-metrology_cheney_2021
- cite: Cheney, J.; Chapman, A.; Davidson, J.; Forbes, A. (2021). Data provenance, curation and quality in metrology. In: Advanced Mathematical and Computational Tools in Metrology and Testing XII, WSPC Proceedings. arXiv:2102.08228 [cs.DB] (v1, 16 Feb 2021)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2102.08228 (preprint v1; library/provenance-curation-quality-metrology_cheney_2021.pdf/.txt)
- found: 2026-11-13 WebSearch "PROV-O provenance traceability measurement uncertainty calibration chain ontology metrology paper open access"
- areas: T09 (cross-ref P0-11 PROV, PREMIS)
- stages: S
- data-levels: any
- summary: Scoping study with a national metrology institute and industry participants (including advanced manufacturing) on needs for provenance, curation and data quality, followed by a survey of provenance technology and standards (W3C PROV family, workflow and database provenance) and a gap analysis.
  Notes that traceability chains already express provenance of a result as an unbroken chain of calibrations with uncertainties, but that provenance-research techniques have little uptake in industrial metrology; only the life-science participants already knew RDF and PROV.
  Lists requirement dimensions (content, management, use) from the provenance-requirements literature and maps use cases onto them.
- concepts: data metrology, provenance dimensions (content, management, use), W3C PROV-DM / PROV-O, workflow provenance, curation, traceability chain as provenance, data quality
- inputs/outputs: study; in: interviews and use cases; out: requirement summary and gap list
- materials/conditions: UK national-metrology and industrial participants; not CT-specific
- reported-results: qualitative; gap between research prototypes and day-to-day industrial needs (authors)
- stated-limitations: scoping study, no implementation
- follow-up: Groth, Gil, Cheney, Miles requirements for provenance on the Web; White 2025 Provenance in the context of metrological traceability doi:10.3390/metrology5030052 (MDPI, not fetched)

### material-thickness-ct-metrology-thermal-drift_schlecht_2014
- cite: Schlecht, J.; Ferley, E.; Coughlin, S.; Phillips, S.D.; Lee, V.D.; Shakarji, C.M. (2014). Evaluating CT for Metrology: The Influence of Material Thickness on Measurements. 11th European Conference on Non-Destructive Testing (ECNDT 2014), Prague.
- lang: en
- type: conference
- tier: T2
- copyright: FR (NIST-hosted copy; mixed NIST and industry authors; no terms stamp found)
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=916961 (library/material-thickness-ct-metrology-thermal-drift_schlecht_2014.pdf/.txt)
- found: 2026-11-13 WebSearch "X-ray CT dimensional scale drift during scan thermal expansion ..."
- areas: T09 (cross-ref T03, T01)
- stages: G, A
- data-levels: D2 (hole-plate and stylus-forest measurements on reconstructions)
- summary: Varies the thickness of same-material shells around artefacts (hole plate, stylus forest) to test whether thickness-dependent artefacts bias dimensional measurements.
  Side finding relevant to scale: series of repeated scans show a time-ordered, linear drift in measured lengths that the authors attribute to progressive uncorrected thermal expansion; a linear regression over the series (described as equivalent to a thermal expansion correction) brought about 90 % of stylus-forest measurements within 1 um of the fit line, and the drift exceeded any thickness-related bias.
  Also reports cone-beam-artefact-induced sphere form and diameter error growing with stylus height.
- concepts: thermal drift in scan series, regression as thermal-expansion correction, hole plate, stylus forest, material shells, cone-beam artefact
- inputs/outputs: in: repeated scans of artefacts under shells; out: length deviations versus scan order and stylus height
- materials/conditions: aluminium-like shells (gear and thread shells) around artefacts; one commercial CT system
- reported-results: shell-induced errors not significant and within published MPEs of some CT systems (authors); 90 % of stylus-forest values within 1 um of a linear fit
- stated-limitations: single material class and system; drift not separately measured with a temperature sensor
- follow-up: none within this pass

### metrological-traceability-faq-nist-policy_possolo_2021
- cite: Possolo, A.; Bruce, S.S.; Watters, R.L., Jr. (2021). Metrological Traceability: Frequently Asked Questions and NIST Policy. NIST Technical Note 2156. doi:10.6028/NIST.TN.2156
- lang: en
- type: report
- tier: T1
- copyright: PD
- read-copy: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=932360 (library/metrological-traceability-faq-nist-policy_possolo_2021.pdf/.txt)
- found: 2026-11-13 WebSearch "PROV-O provenance traceability measurement uncertainty calibration chain ontology metrology"
- areas: T09 (cross-ref T01, P0-12, P0-05)
- stages: S, G, R
- data-levels: any
- summary: Policy and question-and-answer document on what a traceability claim requires.
  Section 5.2.1 lists what must be in place for each link of the calibration chain: the measured property, a full description of the measurement system or working standard, a stated measurement result with a documented uncertainty evaluation, the references used at its latest calibration, and internal measurement-assurance programmes for both the system and the reference.
  States that the provider of a result is responsible for establishing its traceability, and that traceability alone does not make a result fit for purpose; section 6 is a checklist for traceability through calibration.
  Useful as a content list for what a result record carries when a scale or calibration artefact is part of the chain.
- concepts: metrological traceability chain, unbroken chain of calibrations, measurement assurance programme, calibration report, certificate of traceability, reference material certificate
- inputs/outputs: policy; in: calibration chain description; out: checklist of record contents
- materials/conditions: general metrology (chemistry, physical standards); not CT-specific
- reported-results: none (policy)
- stated-limitations: NIST policy scope; users decide adequacy for their purpose
- follow-up: NIST TN 1297, TN 1900 (uncertainty evaluation); NIST SP 260-136

### secure-calibration-traceability-iot_shah_2020
- cite: Shah, R.; McIntee, M.; Nagaraja, S.; Bhandary, S.; Arote, P.; Kuri, J. (2020). Secure Calibration for Safety-Critical IoT: Traceability for Safety Resilience. arXiv:1908.00740 [cs.CR] (v4, 29 Feb 2020)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1908.00740 (preprint v4; library/secure-calibration-traceability-iot_shah_2020.pdf/.txt)
- found: 2026-11-13 WebSearch "PROV-O provenance traceability measurement uncertainty calibration chain ontology metrology"
- areas: T09 (cross-ref P0-12 digital calibration certificates)
- stages: S, G
- data-levels: any (calibration records of reference devices)
- summary: Treats the calibration chain (national metrology institute, master device, reference devices, field devices) as a record structure that can be attacked or become stale, and proposes verifying calibration status on the fly back to the root of trust with authentication and non-repudiation.
  Implemented as smart contracts on a public-blockchain test network; revocation of a parent device's calibration status propagates to dependants, which paper-based datasheets cannot do until the next calibration cycle.
  Reports gas and execution cost measurements of each contract function on a test network.
- concepts: calibration traceability chain as ledger, root of trust, non-repudiation, status revocation propagation, smart contract, gas cost
- inputs/outputs: in: calibration events per device and scope; out: verifiable calibration status of any device along its chain
- materials/conditions: sensors in industrial IoT and surgical-robot examples; Ethereum test network
- reported-results: conclusion that the chosen ledger is likely to meet protection requirements of traceable measurements (authors); per-function gas costs tabulated
- stated-limitations: public-ledger cost and latency are discussed as open trade-offs; not tested in production
- follow-up: Section 2 references on calibration infrastructure supply chains

### gradient-trajectory-optimisation-sparse-view-cbct_schneider_2026
- cite: Schneider, L.-S.; Wittl, S.; Herl, G.; Maier, A. (2026). Gradient-Based Trajectory Optimisation over Continuous Poses for Sparse-View Cone-Beam CT. arXiv:2610.09579 [cs.CV] (v1, 7 Oct 2026)
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/2610.09579 (preprint v1; library/gradient-trajectory-optimisation-sparse-view-cbct_schneider_2026.pdf/.txt; two-column text garbled by extraction)
- found: 2026-11-13 WebSearch "Linde Sause trajectory optimization few-view robot-based CT static to dynamic"
- areas: T09
- stages: A
- data-levels: any (planning; optional low-dose prescan as object model)
- summary: Treats every source pose as a continuous variable and moves all poses jointly by gradient ascent on the scanner's kinematic manifold, instead of selecting from a fixed candidate pool.
  Objective combines a soft Tuy plane-coverage score, a continuous view-covariance loss (a closed-form surrogate of reconstruction error) and an analytic attenuation-aware ray-bundle penalty against photon starvation.
  The same optimiser handles circular, limited C-arm, two-axis and free-sphere parametrisations.
  Tests on a flange with laminar defects and a fuel nozzle, and a robot-bench execution of prescan-planned poses.
- concepts: continuous pose optimisation, soft-Tuy coverage, view covariance loss, attenuation-aware penalty, prescan planning, kinematic manifold, sparse-view budget
- inputs/outputs: in: object model (CAD or prescan), scanner kinematics, view budget; out: optimised source poses
- materials/conditions: simulated and measured flange and fuel nozzle; robot CT bench; photon-noise variants
- reported-results: continuous selection recovers laminar defects invisible to a circular orbit; matches discrete swap search on the free sphere at the sparser budget and leads at the denser one; selection takes seconds; robot-bench poses showed feasibility but no consistent metric gain over uniform band sampling (authors)
- stated-limitations: no consistent measured gain on the robot bench; planned and prescan manifolds should match
- follow-up: Linde et al. 2025 Tomography of Materials and Structures 7:100058 (few-view robot CT trajectories, RANSAC in 3D Radon space; ScienceDirect, not fetched); Lin et al. view covariance loss swap search; soft-tuy-completeness-projection-selection_schneider_2026

### scitt-architecture-transparent-supply-chains_birkholz_2026
- cite: Birkholz, H.; Delignat-Lavaud, A.; Fournet, C.; Deshpande, Y.; Lasker, S. (2026). An Architecture for Trustworthy and Transparent Digital Supply Chains (SCITT). RFC 9943, IETF (Standards Track), June 2026.
- lang: en
- type: standard
- tier: T1
- copyright: FR (IETF Trust RFC)
- read-copy: https://www.rfc-editor.org/rfc/rfc9943.txt (library/scitt-architecture-transparent-supply-chains_birkholz_2026.txt; robots.txt allows)
- found: 2026-11-13 WebSearch "SCITT architecture trustworthy transparent digital supply chains RFC"
- areas: T09 (cross-ref P0-11 in-toto, P0-12 signatures)
- stages: S
- data-levels: any (record layer)
- summary: Architecture in which an issuer signs a statement about an artifact (a COSE-signed payload, or its hash when the content is large or sensitive), registers it with a transparency service that applies a registration policy and appends it to a verifiable append-only data structure, and receives a receipt proving inclusion.
  Generalises the Merkle-log approach of Certificate Transparency (RFC 9162 is one supported verifiable-data-structure profile).
  States that it does not stop an issuer making false statements; it makes issuers accountable by making statements registered, auditable and non-repudiable.
  A signed result record (a statement about a measured part) fits the statement/receipt model; the document is generic and mentions no inspection use.
- concepts: signed statement, issuer, transparency service, registration policy, receipt, verifiable data structure (VDS), append-only log, COSE, hash-of-content statements
- inputs/outputs: in: signed statement; out: receipt with inclusion proof; verification by relying parties
- materials/conditions: generic supply-chain artefacts
- reported-results: none (architecture)
- stated-limitations: trust anchors for issuer authentication required; does not prevent false statements; single-issuer statements only
- follow-up: RFC 9942 (COSE receipts); RFC 9162 (merkle-log-certificate-transparency-v2_laurie_2021); xref in-toto in P0-11

### voxel-size-automatic-calibration-cbct_yang_2013
- cite: Yang, M.; Wang, X.; Liu, Y.; Men, F.; Li, X.; Liu, W.; Wei, D. (2013). Automatic Calibration Method of Voxel Size for Cone-beam 3D-CT Scanning System. arXiv:1305.1354
- lang: en
- type: preprint
- tier: T3
- copyright: FR
- read-copy: https://arxiv.org/pdf/1305.1354 (preprint; library/voxel-size-automatic-calibration-cbct_yang_2013.pdf/.txt)
- found: 2026-11-13 WebSearch "AdvanCT ... voxel size calibration traceability industrial computed tomography"
- areas: T09 (cross-ref T08 stage C)
- stages: G
- data-levels: D0 (projections of a spherical phantom at several table positions)
- summary: Calibrates voxel size as a function of rotary-table position along the beam: projections of a CMM-calibrated steel ball are taken at several table positions, the ball diameter in pixels is found by sub-pixel edge tracing and non-linear least-squares ellipse/circle fitting, voxel size follows from geometric magnification at each position, and a linear equation of voxel size versus table displacement from a nominal zero is fitted.
  The linear model is then loaded into the scanner's calibration module so the voxel size is exported dynamically as the table moves.
  Check on a standard phantom with a tactile CMM gave relative errors of 0.14-0.42 % after reconstruction and measurement.
- concepts: voxel size versus table displacement, spherical phantom projection, sub-pixel edge tracing, least-squares fit, geometric magnification ratio (GMR), nominal zero position
- inputs/outputs: in: projections of a calibrated sphere at several table positions; out: linear voxel-size-versus-displacement relation
- materials/conditions: 19 mm steel ball; source-to-detector distance 695 mm; 200 mm x 200 mm imaging area; commercial 3D visualisation software named as a fact
- reported-results: relative errors 0.21 %, 0.23 %, 0.42 %, 0.14 % on four phantom dimensions against a CMM (authors); reported accuracy far coarser than later traceable methods
- stated-limitations: assumes a linear voxel-size relation; sphere form and detector distortion influence not analysed; not traceability-assessed
- follow-up: Yang Min et al. earlier voxel-size papers cited in the references (Chinese-language)

### ct-traceability-calibration-accuracy-slides_dewulf_2013
- cite: Dewulf, W. (2013). CT Traceability - Calibration and Accuracy. Workshop presentation, KU Leuven CT symposium 2013 (slides, 62 pp).
- lang: en
- type: course
- tier: T3
- copyright: FR (workshop slides; no terms stamp found)
- read-copy: https://www.mech.kuleuven.be/ct-symposia-2013/presentation/CT_traceability%E2%80%93calibration-and-accuracy.pdf (library/ct-traceability-calibration-accuracy-slides_dewulf_2013.pdf/.txt; mech.kuleuven.be robots.txt allows all)
- found: 2026-11-13 WebSearch "AdvanCT EMPIR ... voxel size calibration"
- areas: T09 (cross-ref T01, T03)
- stages: G, R
- data-levels: D2 (calibration objects measured on reconstructions)
- summary: Slide deck framing CT dimensional accuracy as two calibration questions, voxel size and edge offset.
  Voxel size: influence of workpiece position along the magnification axis (changes of 1-2 um shown), calibration with traceable reference objects (sphere distances) with excellent repeatability, calibration by combining CT and CMM measurements on the workpiece itself, influence of X-ray source drift (after Vogeler et al. 2011) and of detector or rotation-stage tilt.
  Edge offset: partial-volume edge detection, deviation versus grey value for edge detection relative to CMM, calibration workpieces, influence of material, roughness, spot size and position.
- concepts: voxel size calibration, edge offset calibration, traceable reference object, CT plus CMM combined calibration, source drift, grey-value threshold dependence
- inputs/outputs: slides; in: reference objects and CMM data; out: voxel size and edge offset corrections
- materials/conditions: one commercial industrial CT system and two commercial software packages named as facts
- reported-results: data-processing repeatability sigma about 1 um (range about 5.7 um, 30 measurements in software); repeatability including data acquisition range 15 um at 35 uA / 180 kV and 30 um with current and voltage varying (160-190 kV) in a non-temperature-controlled room (slides, conditions as shown)
- stated-limitations: slides, results shown graphically without full method detail
- follow-up: Vogeler et al. 2011 (source drift); Carmignato et al. 2009 (edge offset by CT-CMM comparison)

