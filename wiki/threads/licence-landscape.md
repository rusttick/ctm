[Home](../README.md) › [Threads](README.md) › Licence landscape of the open-source tools

# Licence landscape of the open-source tools

Every component of the planned pipeline must be [open-source software](../glossary/o.md#open-source-software), and anything built on a component inherits the conditions of its licence.
This page lists the licences of the tools the research recorded, grouped by licence family, as the tool entries state them; it gives no advice on what the licences allow.

## In brief

- The research recorded 81 tool entries in two surveys, one for the imaging side and one for the geometry side; each tool has its own page with its licence as recorded.
- About two thirds are under a [permissive licence](../glossary/p.md#permissive-licence); 9 are under a weak [copyleft](../glossary/c.md#copyleft) licence, 15 under a strong copyleft licence (the GPL), one under a [non-commercial licence](../glossary/c.md#creative-commons-licence) and three have no licence at all.
- Several copyleft tools are back ends that other tools call or build on: two projector libraries, a mesh library and a CAD kernel.
- Some licences were read only from package [metadata](../glossary/m.md#metadata), some tools add terms such as citation requests, and bundled third-party code and model weights were not all read.
- Code that authors name in papers was not surveyed, and its licences were not checked.

## Counts by licence family

Counts are by entry, as the synthesis recounted them; a tool with a split licence counts under its main tree.

| family | imaging side | geometry side | total |
|--------|--------------|---------------|-------|
| permissive | 27 | 25 | 52 |
| open content (CC-BY) | 0 | 1 | 1 |
| weak copyleft | 2 | 7 | 9 |
| strong copyleft | 8 | 7 | 15 |
| non-commercial | 0 | 1 | 1 |
| none stated | 1 | 2 | 3 |

- The surveys held 38 and 43 entries; two geometry-side entries point to imaging-side tools and are counted in both columns.
- The geometry digest's own first estimate differed; the recount above replaced it. The [SPDX identifiers](../glossary/s.md#spdx-identifier) and licence-file paths are on each tool page.

## Tools by licence family

### Permissive

- MIT: [LEAP](../software/leap.md), [msdnet](../software/msdnet.md), [PoreSpy](../software/porespy.md), [structure-tensor](../software/structure-tensor.md), [Open3D](../software/open3d.md), [SpekPy](../software/spekpy.md), [NXtomomill](../software/nxtomomill.md), [hdf5plugin](../software/hdf5plugin.md), [numcodecs](../software/numcodecs.md), [highdicom](../software/highdicom.md), [TEASER++](../software/teaser.md), [probreg](../software/probreg.md), [KISS-ICP](../software/kiss-icp.md), [small_gicp](../software/small_gicp.md), [trimesh](../software/trimesh.md), [qif-brep2mesh](../software/qif-brep2mesh.md), [GUM Tree Calculator](../software/gum-tree-calculator.md), [Eclipse BaSyx Python SDK](../software/eclipse-basyx-python-sdk.md), [prov](../software/prov.md).
- Apache-2.0: [RTK](../software/rtk.md), [CIL](../software/cil.md), [nnU-Net](../software/nnu-net.md), [ITK](../software/itk.md), [SimpleITK](../software/simpleitk.md), [CTSimU toolbox](../software/ctsimu-toolbox.md), [ANTs](../software/ants.md), [elastix](../software/elastix.md), [VoxelMorph](../software/voxelmorph.md), [ITK Thickness3D](../software/itk-thickness3d.md), [CadQuery](../software/cadquery.md), [ro-crate-py](../software/ro-crate-py.md), [in-toto](../software/in-toto.md).
- BSD family: [TIGRE](../software/tigre.md), [mbircone](../software/mbircone.md), [svmbir](../software/svmbir.md), [XCal](../software/xcal.md), [scikit-image](../software/scikit-image.md), [VTK](../software/vtk.md), [PCL](../software/pcl.md), [STEPcode](../software/stepcode.md), [uncertainties](../software/uncertainties.md) and [gVXR](../software/gvxr.md) (BSD-3-Clause); [BoneJ](../software/bonej.md), [lib3mf](../software/lib3mf.md) and [Mayo](../software/mayo.md) (BSD-2-Clause).
- BSD-style custom licences: [tomopy](../software/tomopy.md) (Argonne) and [xraylib](../software/xraylib.md).
- Boost (BSL-1.0): [QIF bindings and samples](../software/qif-bindings-and-samples.md) and [qif-validation-tools](../software/qif-validation-tools.md).
- Custom: [Geant4](../software/geant4.md), under its own licence, whose open-source approval status is not stated in its entry.

### Open content

- [DCC ontology and SI Digital Framework data](../software/dcc-ontology-and-si-digital-framework-data.md): CC-BY-4.0 for the [ontology](../glossary/o.md#ontology), CC-BY-3.0-IGO for the SI graphs.

### Weak copyleft

- LGPL: [MorphoLibJ](../software/morpholibj.md), [GATE / OpenGATE](../software/gate-opengate.md), [pythonocc-core](../software/pythonocc-core.md), [PyDynamic](../software/pydynamic.md) and [DCC XSD](../software/dcc-xsd.md) (LGPL-3.0); [FreeCAD and the FreeCAD-GDT workbench](../software/freecad-and-the-freecad-gdt-workbench.md) (LGPL-2.1); [Open CASCADE Technology](../software/open-cascade-technology.md) (LGPL-2.1 with its own exception, whose text was not read).
- MPL-2.0: [libigl](../software/libigl.md) main tree; its copyleft part is GPL-3.0.
- EUPL-1.2: [GEMIMEG tool](../software/gemimeg-tool.md); the web application it wraps is not public.

### Strong copyleft

- GPL-3.0: [ASTRA Toolbox](../software/astra-toolbox.md), [tomosipo](../software/tomosipo.md) (GPL-3.0-only), [noise2inverse](../software/noise2inverse.md), [xpecgen](../software/xpecgen.md), [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md) (with a GPL-2.0 part), [VCGlib and MeshLab](../software/vcglib-and-meshlab.md), [PyMeshLab](../software/pymeshlab.md), [localthickness](../software/localthickness.md), [StepParser](../software/stepparser.md), [surfalize](../software/surfalize.md).
- GPL-2.0: [DIRECTT reconstruction GUI](../software/directt-reconstruction-gui.md) and [Bio-Formats](../software/bio-formats.md), whose API components are BSD-style.
- [CloudCompare](../software/cloudcompare.md): GPL version 2 or later in the file header; its README links version 3.
- [CGAL](../software/cgal.md): GPL-3.0-or-later or LGPL-3.0-or-later, package by package.
- [SPAM](../software/spam.md): GPL-3.0-or-later per its package metadata; its source repository was not read.

### Non-commercial and none

- [EUCoM open software](../software/eucom-open-software.md): CC-BY-NC-3.0 for the workbooks and CC-BY-NC-ND-3.0 for the data set.
- No licence, so all rights reserved and not open source under the research rules: [spektr 3.0](../software/spektr-3.0.md), [scan2cad-deviation](../software/scan2cad-deviation.md), and [NIST STEP File Analyzer and Viewer](../software/nist-step-file-analyzer-and-viewer.md), which has a NIST disclaimer but no licence file.

## Copyleft back ends that other tools depend on

- ASTRA and tomosipo are the projector back ends called by CIL through its ASTRA plugin, by tomopy, [noise2inverse](../glossary/n.md#noise2inverse) and the [DIRECTT](../glossary/d.md#directt) GUI.
- Code published with two papers is built on ASTRA: a neural-network reconstruction [Lagerwerf et al. 2020](../sources/n/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.md) and a multi-orientation method [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md).
- CGAL, with tetgen, is pulled in by libigl's copyleft directory.
- VCGlib sits under MeshLab and PyMeshLab.
- Open CASCADE sits under pythonocc-core, CadQuery, FreeCAD and Mayo.
- Geant4 sits under GATE 10.
- Trainable Weka [Segmentation](../glossary/s.md#segmentation) bundles a [random-forest](../glossary/r.md#random-forest) library under GPL-2.0.

## Licences read from metadata, extra terms and unread parts

- Read from package metadata only: gVXR (its repository file was not inspected) and SPAM (an archived release is CC-BY-4.0 on its data-archive record).
- Extra terms recorded: modified versions to be marked (tomopy); authors to be cited (TIGRE); a distribution statement and citation request (mbircone); citation requests (TEASER++, msdnet, elastix); a sponsorship disclaimer (LEAP); a liability notice (DCC XSD).
- Bundled third-party licences not read in full: the hdf5plugin filters, numcodecs, Open3D, VTK, ITK, small_gicp, CloudCompare plugins and part of the QIF bindings.
- Pretrained weights: the licences of nnU-Net and VoxelMorph weights, and of the segmentation models used by some papers, were not checked.
- One mesh-repair library, excluded by one survey and re-admitted in principle later, has no licence read and no tool page.
- Code published with one [graph-cut](../glossary/g.md#graph-cut) comparison is licensed for research use only; under the research rules the paper stays a lead and the code is not usable.

## Author code named in papers

These programs are named in source entries; they were not surveyed as tools and their licences were not checked.

- Surface and mesh: a [probabilistic marching cubes](../glossary/p.md#probabilistic-marching-cubes) code [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md), a watertight-mesh code [Huang et al. 2020](../sources/m/manifoldplus-watertight-manifold-triangle-soups_huang_2020.md), a surface-reconstruction benchmark [Sulzer et al. 2023](../sources/s/survey-benchmark-surface-reconstruction-point-clouds_sulzer_2023.md).
- Graphs and reconstruction: max-flow implementations [Jensen et al. 2022](../sources/m/min-cut-max-flow-algorithms-review-vision_jensen_2022.md), a [polychromatic](../glossary/p.md#polychromatic) reconstruction code [Gu & Dogandžić 2015](../sources/p/polychromatic-reconstruction-mass-attenuation-spectrum_gu_2015.md), [total-variation](../glossary/t.md#total-variation) [denoising](../glossary/d.md#denoising) [Duran et al. 2013](../sources/t/total-variation-denoising-chambolle-projection_duran_2013.md).
- Registration and thickness: a correlative registration tool [Potier et al. 2021](../sources/r/registration-error-estimation-framework-correlative_potier_2021.md), a globally optimal ICP [Yang et al. 2016](../sources/g/go-icp-global-optimal-registration_yang_2016.md), a thickness analyser [Baltadouros & Duflou 2026](../sources/p/process-aware-thickness-analysis-cad_baltadouros_2026.md).
- Records: a toolkit for signatures in model files [Hedberg et al. 2016a](../sources/e/embedding-x509-certificates-3d-models_hedberg_2016.md) and an evidence-layer package [Nakrani 2026](../sources/a/auditweave-tamper-evident-evidence-layer_nakrani_2026.md).
- Fibres: a fibre-bed pipeline stated as permissively licensed, not read [de Siqueira et al. 2021](../sources/f/fibre-segmentation-unidirectional-beds-fcn_siqueira_2021.md).
- MATLAB listings printed in NIST papers on datums and inscribed circles.

## Reproducibility constraints seen with the licences

- [Lock files](../glossary/l.md#lock-file) are rare; most tools have only release tags and version ranges. See [Build environments, package managers and containers](../topics/reproducibility-and-archival/build-environments-and-containers.md).
- Several reconstruction and learning tools state GPU- or version-dependent results; see [Non-determinism in GPUs and learned components](../topics/reproducibility-and-archival/gpu-and-machine-learning-non-determinism.md).
- Some tools are unmaintained or in transition, and one source is hosted where code browsing is disallowed to automated readers.

## Gaps and open questions

- The Open CASCADE exception text, bundled licences and pretrained-weight licences were not read.
- Deferred tool leads were not surveyed, and open-ended discovery by stage was not run; see [Coverage and saturation of the research](../about/coverage-and-saturation.md).
- Which methods have no open code at all is listed on [Gaps and open questions](gaps-and-open-questions.md).

## See also

- [Open-source software](../software/README.md) — every tool page, with licence file and constraints.
- [Uncertainty from end to end](uncertainty-end-to-end.md) and [Results data model and records](results-and-records.md) — the tools by role in two threads.
- [Archiving and identifying source code](../topics/reproducibility-and-archival/software-source-archival.md) — identifying and archiving source code.
- [How the research was done](../about/research-method.md) — the rules on open-source code during the research.

## Sources

- [ANTs](../software/ants.md)
- [ASTRA Toolbox](../software/astra-toolbox.md)
- [Athawale et al. 2024](../sources/p/probabilistic-marching-cubes-data-driven_athawale_2024.md) — Data-Driven Computation of Probabilistic Marching Cubes for Efficient Visualization of Level-Set Uncertainty
- [Baltadouros & Duflou 2026](../sources/p/process-aware-thickness-analysis-cad_baltadouros_2026.md) — Process-Aware Thickness Analysis in CAD Models using Hybrid Geometric Methods
- [Bio-Formats](../software/bio-formats.md)
- [BoneJ](../software/bonej.md)
- [CadQuery](../software/cadquery.md)
- [CGAL](../software/cgal.md)
- [CIL](../software/cil.md)
- [CloudCompare](../software/cloudcompare.md)
- [CTSimU toolbox](../software/ctsimu-toolbox.md)
- [DCC ontology and SI Digital Framework data](../software/dcc-ontology-and-si-digital-framework-data.md)
- [DCC XSD](../software/dcc-xsd.md)
- [de Siqueira et al. 2021](../sources/f/fibre-segmentation-unidirectional-beds-fcn_siqueira_2021.md) — A reusable pipeline for large-scale fiber segmentation on unidirectional fiber beds using fully convolutional neural networks
- [DIRECTT reconstruction GUI](../software/directt-reconstruction-gui.md)
- [Duran et al. 2013](../sources/t/total-variation-denoising-chambolle-projection_duran_2013.md) — Chambolle's Projection Algorithm for Total Variation Denoising
- [Eclipse BaSyx Python SDK](../software/eclipse-basyx-python-sdk.md)
- [elastix](../software/elastix.md)
- [EUCoM open software](../software/eucom-open-software.md)
- [FreeCAD and the FreeCAD-GDT workbench](../software/freecad-and-the-freecad-gdt-workbench.md)
- [GATE / OpenGATE](../software/gate-opengate.md)
- [Geant4](../software/geant4.md)
- [GEMIMEG tool](../software/gemimeg-tool.md)
- [Gu & Dogandžić 2015](../sources/p/polychromatic-reconstruction-mass-attenuation-spectrum_gu_2015.md) — Polychromatic X-ray CT image reconstruction and mass-attenuation spectrum estimation
- [GUM Tree Calculator](../software/gum-tree-calculator.md)
- [gVXR](../software/gvxr.md)
- [hdf5plugin](../software/hdf5plugin.md)
- [Hedberg et al. 2016a](../sources/e/embedding-x509-certificates-3d-models_hedberg_2016.md) — Embedding X.509 Digital Certificates in Three-Dimensional Models for Authentication, Authorization, and Traceability of Product Data
- [highdicom](../software/highdicom.md)
- [Huang et al. 2020](../sources/m/manifoldplus-watertight-manifold-triangle-soups_huang_2020.md) — ManifoldPlus: a robust and scalable watertight manifold surface generation method for triangle soups
- [in-toto](../software/in-toto.md)
- [ITK](../software/itk.md)
- [ITK Thickness3D](../software/itk-thickness3d.md)
- [Jensen et al. 2022](../sources/m/min-cut-max-flow-algorithms-review-vision_jensen_2022.md) — Review of serial and parallel min-cut/max-flow algorithms for computer vision
- [KISS-ICP](../software/kiss-icp.md)
- [Kostenko et al. 2018](../sources/r/registration-based-multi-orientation-tomography_kostenko_2018.md) — Registration-based multi-orientation tomography
- [Lagerwerf et al. 2020](../sources/n/nn-fdk-shallow-neural-networks-cone-beam_lagerwerf_2020.md) — A computationally efficient reconstruction algorithm for circular cone-beam computed tomography using shallow neural networks
- [LEAP](../software/leap.md)
- [lib3mf](../software/lib3mf.md)
- [libigl](../software/libigl.md)
- [localthickness](../software/localthickness.md)
- [Mayo](../software/mayo.md)
- [mbircone](../software/mbircone.md)
- [MorphoLibJ](../software/morpholibj.md)
- [msdnet](../software/msdnet.md)
- [Nakrani 2026](../sources/a/auditweave-tamper-evident-evidence-layer_nakrani_2026.md) — AuditWeave: A Tamper-Evident, Auditor-Navigable Evidence Layer for AI-Assisted and Data-Transformation Workflows
- [NIST STEP File Analyzer and Viewer](../software/nist-step-file-analyzer-and-viewer.md)
- [nnU-Net](../software/nnu-net.md)
- [noise2inverse](../software/noise2inverse.md)
- [numcodecs](../software/numcodecs.md)
- [NXtomomill](../software/nxtomomill.md)
- [Open CASCADE Technology](../software/open-cascade-technology.md)
- [Open3D](../software/open3d.md)
- [PCL](../software/pcl.md)
- [PoreSpy](../software/porespy.md)
- [Potier et al. 2021](../sources/r/registration-error-estimation-framework-correlative_potier_2021.md) — A Registration Error Estimation Framework for Correlative Imaging
- [probreg](../software/probreg.md)
- [prov](../software/prov.md)
- [PyDynamic](../software/pydynamic.md)
- [PyMeshLab](../software/pymeshlab.md)
- [pythonocc-core](../software/pythonocc-core.md)
- [QIF bindings and samples](../software/qif-bindings-and-samples.md)
- [qif-brep2mesh](../software/qif-brep2mesh.md)
- [qif-validation-tools](../software/qif-validation-tools.md)
- [ro-crate-py](../software/ro-crate-py.md)
- [RTK](../software/rtk.md)
- [scan2cad-deviation](../software/scan2cad-deviation.md)
- [scikit-image](../software/scikit-image.md)
- [SimpleITK](../software/simpleitk.md)
- [small_gicp](../software/small_gicp.md)
- [SPAM](../software/spam.md)
- [SpekPy](../software/spekpy.md)
- [spektr 3.0](../software/spektr-3.0.md)
- [STEPcode](../software/stepcode.md)
- [StepParser](../software/stepparser.md)
- [structure-tensor](../software/structure-tensor.md)
- [Sulzer et al. 2023](../sources/s/survey-benchmark-surface-reconstruction-point-clouds_sulzer_2023.md) — A survey and benchmark of automatic surface reconstruction from point clouds
- [surfalize](../software/surfalize.md)
- [svmbir](../software/svmbir.md)
- [TEASER++](../software/teaser.md)
- [TIGRE](../software/tigre.md)
- [tomopy](../software/tomopy.md)
- [tomosipo](../software/tomosipo.md)
- [Trainable Weka Segmentation](../software/trainable-weka-segmentation.md)
- [trimesh](../software/trimesh.md)
- [uncertainties](../software/uncertainties.md)
- [VCGlib and MeshLab](../software/vcglib-and-meshlab.md)
- [VoxelMorph](../software/voxelmorph.md)
- [VTK](../software/vtk.md)
- [XCal](../software/xcal.md)
- [xpecgen](../software/xpecgen.md)
- [xraylib](../software/xraylib.md)
- [Yang et al. 2016](../sources/g/go-icp-global-optimal-registration_yang_2016.md) — Go-ICP: A Globally Optimal Solution to 3D ICP Point-Set Registration

## Built from

- [overviews/T12.md](../../overviews/T12.md) — § 6.1–6.4; § 5.4 (author code)
- [areas/T10/digest.md](../../areas/T10/digest.md) — tool table (licence column); reproducibility constraints; gaps
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table (licence column); constraints seen; counts correction
- [RESEARCH_GUIDELINES.md](../../RESEARCH_GUIDELINES.md) — § 4.5 (open-source code)

<!-- referenced-by:start -->
## Referenced by

- [Coverage and saturation of the research](../about/coverage-and-saturation.md)
- [Cross-cutting threads](README.md)
- [Disagreements between sources, and key years](../about/source-disagreements-and-key-years.md)
- [Gaps and open questions](gaps-and-open-questions.md)
- [Gaps by subject](gaps-by-subject.md)
- [Glossary: C](../glossary/c.md)
- [Glossary: P](../glossary/p.md)
- [Glossary: S](../glossary/s.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Provenance, identifiers and signatures](provenance-and-identifiers.md)
- [Tolerancing dialects and CAD inputs across the pipeline](tolerancing-and-cad-inputs.md)
<!-- referenced-by:end -->
