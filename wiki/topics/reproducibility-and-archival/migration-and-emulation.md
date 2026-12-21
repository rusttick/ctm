[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Migration, emulation and virtualisation

# Migration, emulation and virtualisation

When the software that reads a record goes out of use, the record can be converted to a newer format ([migration](../../glossary/f.md#format-migration)), or the old software can be kept running on an imitation of its original computer ([emulation](../../glossary/e.md#emulation)).
This page sets out the two strategies as the record describes them, their critics, and what regulated-records guidance says about legacy software.

## In brief

- The OAIS model names four kinds of digital migration (refreshment, replication, repackaging, transformation) and keeps access services alive by porting, wrapping or emulation.
- A 1999 report argued that repeated migration loses content cumulatively and proposed keeping the original bits and software with an emulator specification.
- A 2000 critique answered that emulation cannot solve every preservation problem and that its cost and [metadata](../../glossary/m.md#metadata) need study.
- A 2015 review finds emulation technically feasible for legacy artefacts but costlier per item than migration, with legal and GPU barriers.
- It separates execution fidelity, which is achievable, from experiential fidelity (peripherals, timing, input devices).
- Pharmaceutical guidance allows keeping legacy software, for example in a virtual environment, or migrating with as many true-copy attributes as possible.

## Kinds of migration

- OAIS Issue 3 names four types of digital migration [OAIS (CCSDS 650.0-M-3)](../../sources/o/oais-reference-model_ccsds_2024.md):
  - refreshment: copying to new media without changing the bits;
  - replication: making further copies;
  - repackaging: changing the packaging information;
  - transformation: changing the content's representation, which can be reversible or not.
- It preserves access services by porting, wrapping and emulation, and Issue 3 adds preservation techniques besides migration.
- ISO/TR 18492:2005 gives methodological guidance for keeping authentic document-based information usable beyond the life of its hardware and software [ISO/TR 18492:2005](../../sources/i/iso-tr-18492-long-term-preservation_iso_2005.md).
  - Its contents list names media renewal, metadata and migration as elements of a strategy, with policy, quality control, security and environmental monitoring.
  - It is paywalled; the record holds the contents list and store summaries.
- China adopts it with modifications as GB/T 23283-2026, in force from 2027-10-01 [GB/T 23283-2026](../../sources/g/gb-t-23283-long-term-preservation-electronic-documents_sac_2026.md); the text was not read.
- A Russian adoption, ГОСТ Р 54989-2012, is known only from secondary sources.
- The French preservation centre plans "logical migration" of holdings whose formats it lists as obsolete [CINES format selection](../../sources/c/cines-format-selection_cines.md).
- A Japanese standard covers media migration of scanned documents on optical discs; see [Preservation metadata, packaging and fixity](preservation-metadata-packaging-and-fixity.md).

## The case for emulation

- A 1999 report reviews printing to paper, reliance on standard formats, computer museums and repeated migration, and finds each insufficient alone [Rothenberg 1999](../../sources/a/avoiding-technological-quicksand_rothenberg_1999.md).
  - Repeated migration loses context and content cumulatively and needs work for every document type.
- It sets criteria for an ideal solution:
  - designed once and applied uniformly at every media refresh;
  - keeps the original functionality and look;
  - minimises translation and makes any unavoidable translation reversible;
  - supports acceptance testing when material enters the archive;
  - assumes of future computers only that they can compute any computable function.
- It proposes encapsulating each document with its original bit stream and software, a specification of an emulator for the original platform, and human-readable explanation, labels and [provenance](../../glossary/p.md#provenance).
- It proposes research directions, not a working system; emulator specifications and legal access to obsolete software are left open.

## The critique

- A 2000 article distinguishes three emulation targets: applications, operating systems and hardware platforms [Granger 2000](../../sources/e/emulation-preservation-strategy_granger_2000.md).
- It sees emulation's main attraction in keeping look, feel and interactivity that migration may lose.
- It questions the dismissal of partial methods, the practicality of complete emulator specifications, and the cost.
- It concludes that emulation may have a strategic role but cannot solve all preservation problems, and calls for cost-benefit analysis and a defined emulation metadata set.

## The state of the art in 2015

- A report to a research foundation reviews emulation and virtualisation as alternatives to migration [Rosenthal 2015](../../sources/e/emulation-virtualization-preservation_rosenthal_2015.md).
- Terms it defines:
  - [virtualisation](../../glossary/v.md#virtual-machine): guest and host share an instruction set and most instructions run natively;
  - paravirtualisation: guest drivers are replaced by drivers for virtual devices;
  - emulation: every guest instruction is translated, possibly just in time;
  - a preserved system image: configuration metadata, storage contents and optionally memory state.
- An emulation-based preservation system has three parts: emulators, a curated collection of system images with metadata on which emulator runs each, and a delivery framework.
- It separates execution fidelity (the program runs correctly, achievable for processor and memory) from experiential fidelity (peripherals, timing, input devices).
- Emulation can also help migration, by letting the original software do the conversion.
- It costs more than migration per artefact.
- Barriers:
  - poor tools for creating system images and technical metadata;
  - unclear and restrictive legal conditions for software (the legal discussion is US-specific);
  - the shift of current artefacts to network services, mobile devices and GPUs, which are hard to emulate (see [Non-determinism in GPUs and learned components](gpu-and-machine-learning-non-determinism.md)).
- Emulated legacy software also meets security exploits found after it was archived.

## Legacy software in regulated records

- UK data-integrity guidance asks that archives allow recovery and readability of data and metadata for the whole [retention period](../../glossary/r.md#retention-period) [MHRA 2018](../../sources/g/gxp-data-integrity-guidance_mhra_2018.md).
  - When legacy software can no longer be supported, it may be kept, for example in a virtual environment, or the data migrated to a format that keeps as many true-copy attributes as possible.
  - The trade-off is long-term accessibility against loss of "dynamic" functions such as re-processing; see [Archiving quality and measurement records](quality-and-measurement-record-archiving.md).
- An inspectorate guide notes that keeping data readable after software is replaced may require maintaining suitable software and hardware [PIC/S PI 041-1](../../sources/d/data-management-integrity-pi041_pics_2021.md).

## National practice

- A Korean paper's background chapter compares migration, emulation and [encapsulation](../../glossary/e.md#encapsulation), and cites Korean literature calling for a national emulation strategy [Oh et al. 2016](../../sources/p/preservation-formats-open-formats_oh_2016.md).

## Gaps and open questions

- Emulation-as-a-service work and standardisation of preserved system-image formats were not followed.
- Faithful emulation of recent GPUs is described as infeasible, which leaves GPU-dependent results without an emulation route.
- No source discusses migration or emulation of CT reconstruction or evaluation software.

## See also

- [Build environments, package managers and containers](build-environments-and-containers.md) — rebuilding environments from declared inputs instead.
- [The OAIS reference model](oais-reference-model.md) — the model that names these techniques.
- [Assessing file formats for archiving](archival-format-assessment.md) — choosing formats to reduce migration.
- [Archiving quality and measurement records](quality-and-measurement-record-archiving.md) — readability of regulated records over retention periods.

## Sources

- [CCSDS 2024b](../../sources/o/oais-reference-model_ccsds_2024.md) — Reference Model for an Open Archival Information System (OAIS)
- [CINES – Centre Informatique National de… 2022](../../sources/c/cines-format-selection_cines.md) — File format selection (Expertises – file format – sélection)
- [GB/T 23283-2026](../../sources/g/gb-t-23283-long-term-preservation-electronic-documents_sac_2026.md) — GB/T 23283-2026 — 电子文档信息的长期保存 / Long-term preservation of electronic document-based information
- [Granger 2000](../../sources/e/emulation-preservation-strategy_granger_2000.md) — Emulation as a Digital Preservation Strategy
- [ISO/TR 18492:2005](../../sources/i/iso-tr-18492-long-term-preservation_iso_2005.md) — ISO/TR 18492:2005 — Long-term preservation of electronic document-based information
- [Medicines and Healthcare products Regulatory… 2018](../../sources/g/gxp-data-integrity-guidance_mhra_2018.md) — 'GXP' Data Integrity Guidance and Definitions, Revision 1, March 2018
- [Oh et al. 2016](../../sources/p/preservation-formats-open-formats_oh_2016.md) — 공개포맷에 기반한 전자기록 보존 포맷 재설계 방향 연구
- [PIC/S 2021](../../sources/d/data-management-integrity-pi041_pics_2021.md) — Good Practices for Data Management and Integrity in Regulated GMP/GDP Environments
- [Rosenthal 2015](../../sources/e/emulation-virtualization-preservation_rosenthal_2015.md) — Emulation & Virtualization as Preservation Strategies
- [Rothenberg 1999](../../sources/a/avoiding-technological-quicksand_rothenberg_1999.md) — Avoiding Technological Quicksand: Finding a Viable Technical Foundation for Digital Preservation

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Emulation and virtualisation", language-sweep "Strategy and media", gaps, terminology); L2 snowball "Emulation and virtualisation"; language-sweep "Strategy, media and engineering records"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.10
- [AREAS.md](../../../AREAS.md) — scope addition from B3 for P0-11 (emulation and virtualisation)

<!-- referenced-by:start -->
## Referenced by

- [Archiving quality and measurement records](quality-and-measurement-record-archiving.md)
- [Assessing file formats for archiving](archival-format-assessment.md)
- [Build environments, package managers and containers](build-environments-and-containers.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: V](../../glossary/v.md)
- [Non-determinism in GPUs and learned components](gpu-and-machine-learning-non-determinism.md)
- [Reproducibility and archival](README.md)
- [The OAIS reference model](oais-reference-model.md)
<!-- referenced-by:end -->
