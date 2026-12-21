[Home](../README.md) › [Data levels](README.md) › [D2 — Reconstructed volume](D2-reconstructed-volume.md) › Pipeline from D2, steps 8 to 14

# Pipeline from D2, steps 8 to 14

This page continues the [pipeline outline](../glossary/p.md#processing-pipeline) for data that arrive as a [reconstructed volume](../glossary/r.md#reconstructed-volume) ([D2 (reconstructed volume)](D2-reconstructed-volume.md)), from dividing the volume into materials to the result record.
The first seven steps, the contents of the level and what it has lost are on [the D2 page](D2-reconstructed-volume.md).

## In brief

- [Segmentation](../glossary/s.md#segmentation), surface extraction, [registration](../glossary/r.md#registration) and defect analysis all have many methods at this level, most with open code.
- Registration can work on [grey values](../glossary/g.md#grey-value) directly, or on a mesh once one has been extracted.
- [Fusion](../glossary/d.md#data-fusion) of several registered volumes has sources but no open code.
- Dimensional evaluation can work on the volume without a surface, or use every method for [meshes](../glossary/t.md#triangle-mesh) and points.
- Experimental [uncertainty](../glossary/m.md#measurement-uncertainty) routes remain; routes that need the projection geometry are lost.

## Steps 8 to 14

The numbers continue those of the D2 page, which follow the research's outline; defect analysis comes before dimensional evaluation there.
Methods, tools with their licences, and sources are on each stage page.

8. [stage J (segmentation)](../stages/J-segmentation.md) (materials and phases; [defects](../glossary/d.md#defect) are step 12)
   - Options: [mixture models](../glossary/g.md#gaussian-mixture-model); transition-band workflows; [random walker](../glossary/r.md#random-walker) with weights from a noise model; [graph cuts](../glossary/g.md#graph-cut); [watershed](../glossary/w.md#watershed) hierarchies.
   - Learned options: [networks](../glossary/c.md#convolutional-neural-network) of several kinds, including zero-shot models; probabilistic and calibrated per-voxel labels.
   - Dual-energy decomposition, if two energies are delivered.
   - Missing: no source carries segmentation [uncertainty](../glossary/u.md#uncertainty) through to surface positions or dimensions.
9. [stage K (surface representation)](../stages/K-surface-representation.md)
   - Options: [marching cubes](../glossary/m.md#marching-cubes) with topology tables, [marching tetrahedra](../glossary/m.md#marching-tetrahedra), [flying edges](../glossary/f.md#flying-edges), [surface nets](../glossary/s.md#surface-nets), [dual contouring](../glossary/d.md#dual-contouring), sub-grid extraction, interfaces between several materials.
   - Then smoothing, [decimation](../glossary/m.md#mesh-decimation) and [repair](../glossary/m.md#mesh-repair), as at [D4 (surface mesh or point cloud)](D4-surface-mesh.md).
   - Missing: no source quantifies how extraction, smoothing, decimation or repair change the dimensions.
10. [stage L (registration)](../stages/L-registration.md)
    - Options: aligning the [CAD model](../glossary/c.md#cad-model) to the grey values without a surface; [non-rigid](../glossary/n.md#non-rigid-registration) learned CAD-to-volume registration; volume-to-volume [mutual information](../glossary/m.md#mutual-information).
    - Or, after step 9, every method for meshes and points (see [D4 (surface mesh or point cloud)](D4-surface-mesh.md)).
    - Missing: open code for alignment to a volume made from CAD; an open method for [datum](../glossary/d.md#datum) or reference-point alignment beyond planar datums.
11. [stage M (multi-scan fusion)](../stages/M-multi-scan-fusion.md)
    - Options: weighted, minimum or maximum fusion of registered volumes; dual-energy fusion weighted at edges; pairs of scans at different [resolutions](../glossary/r.md#resolution); or fusion of points as at [D4 (surface mesh or point cloud)](D4-surface-mesh.md).
    - Lost: [joint reconstruction](../glossary/j.md#joint-reconstruction) of several poses from the [projections](../glossary/p.md#projection). No open code for fusion itself was found.
12. [stage O (defects, voids and fill)](../stages/O-defects-voids-fill.md)
    - Detection: thresholds ([ISO50](../glossary/i.md#iso50-threshold), [Otsu](../glossary/o.md#otsu-method), [Kittler-Illingworth](../glossary/k.md#kittler-illingworth-threshold), back-calculation from a reference body, local contrast); mixture models with a confidence floor.
    - Detection, learned: [random forest](../glossary/r.md#random-forest); 3D [U-Net](../glossary/u.md#u-net); [promptable segmentation](../glossary/f.md#foundation-model); [active learning](../glossary/a.md#active-learning) with CAD registration.
    - Measures: [porosity](../glossary/p.md#porosity) and [pore](../glossary/p.md#pore) measures of a casting guideline [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md); pore-type classes by shape; [fibre orientation](../glossary/f.md#fibre-orientation-tensor) and tracking.
    - Assessment: [probability of detection](../glossary/p.md#probability-of-detection); criticality from pore descriptors.
    - Missing: open code for probability of detection or defect-size uncertainty; [crack](../glossary/c.md#crack) detectability, fill, [potting](../glossary/e.md#encapsulation) and foam: nothing found.
13. [stage N (dimensional evaluation)](../stages/N-dimensional-evaluation.md)
    - Options on the volume: comparison of the volume with CAD; [conformity](../glossary/c.md#conformity-assessment) decided from voxels without a surface; [local thickness](../glossary/l.md#local-thickness) on the [voxel](../glossary/v.md#voxel) grid.
    - After steps 7 to 10: every option for meshes and points (see [D4 (surface mesh or point cloud)](D4-surface-mesh.md)).
14. [stage Q (uncertainty)](../stages/Q-uncertainty.md), then [stage S (results data model)](../stages/S-results-data-model.md)
    - Options: [substitution](../glossary/s.md#substitution-method) with a [calibrated workpiece](../glossary/c.md#calibrated-workpiece); a budget built from the [maximum permissible error](../glossary/m.md#maximum-permissible-error); [multiple orientations](../glossary/m.md#multi-orientation-tomography) with a sphere standard.
    - Options: per-point quality values and level-crossing probabilities; uncertainty of learned stages; joint [conformity](../glossary/c.md#conformity) risk; [consumer](../glossary/c.md#consumers-risk) and [producer risk](../glossary/p.md#producers-risk) from voxels.
    - Lost: [Monte Carlo reconstruction](../glossary/m.md#monte-carlo-reconstruction) and propagation of geometry errors, which need [D0 (raw projections)](D0-raw-projections.md) geometry and its uncertainty.
    - Missing: no source carries the whole chain into one uncertainty representation.
    - The result record holds the same fields at every level; at D2 it can point back to the delivered volume, not to [raw data](../glossary/r.md#raw-data).

## See also

- [Reconstructed volume (data level D2)](D2-reconstructed-volume.md) — steps 1 to 7, and what the level contains and has lost.
- [Surface mesh or point cloud (data level D4)](D4-surface-mesh.md) — the mesh and point methods that steps 10, 11 and 13 can also use.
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md) — the uncertainty thread across the stages.

## Sources

- [BDG P 203](../sources/b/bdg-p203-ct-porosity-guideline_bdg_2019.md) — BDG-Richtlinie P 203 (Stand 12 December 2019): Porositätsanalyse und -beurteilung mittels industrieller Röntgen-Computertomographie (CT). Bundesverband der Deut

## Built from

- [overviews/T12.md](../../overviews/T12.md) — § 2.3 to § 2.5 (column D2); § 2.5 row notes (stage S); § 3.3 steps 8–14; § 5.2

<!-- referenced-by:start -->
## Referenced by

- [Corrected projections (data level D1)](D1-corrected-projections.md)
- [Data levels](README.md)
- [Raw projections (data level D0)](D0-raw-projections.md)
- [Reconstructed volume (data level D2)](D2-reconstructed-volume.md)
<!-- referenced-by:end -->
