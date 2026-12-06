# Project Crystal

Project Crystal is an open-source JRPG engine project in **Phase 01 core proof**. The repository holds the versioned specifications, decisions, and evidence. This wiki is the reading guide for that material.

## Start here

- [Roadmap and milestones](Roadmap-and-milestones) explains the five phases and where to track their progress.
- [Technical concept](Technical-concept) points to the reviewed technical baseline and feature compatibility check.
- [Development workflow](Development-workflow) explains how agents pick up an issue, test their work, and submit evidence for review.
- [Repository index](https://github.com/phongtrieungo/project-crystal-1/blob/main/README.md) links to the complete documentation.

## Current phase

The four Phase 0 audits are complete. Phase 01 is in progress. ADR-001 authorizes an independently authored headless core based on the reviewed synthetic contract. FF1-recomp reuse is deferred. The clearance inventory is on main, with upstream lineage still unresolved. The frontend decision remains open. [ADR-001 at d9f135c](https://github.com/phongtrieungo/project-crystal-1/blob/d9f135ce2b3bfbf27d90aa3f45fe1d5a97991dae/docs/adr/README.md#adr-001--reuse-ff1-recomp-conditionally) · [Clearance inventory](https://github.com/phongtrieungo/project-crystal-1/pull/38)

The native C ABI and synthetic headless adapter are complete in [#30](https://github.com/phongtrieungo/project-crystal-1/issues/30) and merged at `5a63198`. ABI-01, TRACE-01 and the separate native C client passed on Apple Silicon. Link inspection found libSystem as the core’s only external dependency. [Merged implementation](https://github.com/phongtrieungo/project-crystal-1/pull/44) · [Delivery review](https://github.com/phongtrieungo/project-crystal-1/issues/45) · [Verified technical concept](https://github.com/phongtrieungo/project-crystal-1/blob/5a6319864b54d199e7a95e217a69297da2b326e2/docs/knowledge/technical-concept.md#current-technical-evidence)

[#31](https://github.com/phongtrieungo/project-crystal-1/issues/31) is ready to start canonical replay verification. Checkpoint recovery, local import and end-to-end phase verification remain queued. [Phase 01 card](https://github.com/phongtrieungo/project-crystal-1/issues/23) · [Executable specification](https://github.com/phongtrieungo/project-crystal-1/blob/main/specs/phase-01/README.md)
