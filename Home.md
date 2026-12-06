# Project Crystal

Project Crystal is an open-source JRPG engine project in **Phase 01 core proof**. The repository holds the versioned specifications, decisions, and evidence. This wiki is the reading guide for that material.

## Start here

- [Roadmap and milestones](Roadmap-and-milestones) explains the five phases and where to track their progress.
- [Technical concept](Technical-concept) points to the reviewed technical baseline and feature compatibility check.
- [Development workflow](Development-workflow) explains how agents pick up an issue, test their work, and submit evidence for review.
- [Repository index](https://github.com/phongtrieungo/project-crystal-1/blob/main/README.md) links to the complete documentation.

## Current phase

The four Phase 0 audits are complete. Phase 01 is in progress. ADR-001 authorizes an independently authored headless core based on the reviewed synthetic contract. FF1-recomp reuse is deferred. The clearance inventory is on main, with upstream lineage still unresolved. The frontend decision remains open. [ADR-001 at d9f135c](https://github.com/phongtrieungo/project-crystal-1/blob/d9f135ce2b3bfbf27d90aa3f45fe1d5a97991dae/docs/adr/README.md#adr-001--reuse-ff1-recomp-conditionally) · [Clearance inventory](https://github.com/phongtrieungo/project-crystal-1/pull/38)

The specification and architecture prerequisites are closed. [#30](https://github.com/phongtrieungo/project-crystal-1/issues/30) is ready to start and covers the native C ABI and headless adapter. The phase still needs replay, checkpoint recovery, local import and end-to-end verification. [Phase 01 card](https://github.com/phongtrieungo/project-crystal-1/issues/23) · [Executable specification](https://github.com/phongtrieungo/project-crystal-1/blob/main/specs/phase-01/README.md)
