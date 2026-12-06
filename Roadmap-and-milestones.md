# Roadmap and milestones

Each milestone tracks repository issues for one phase. The GitHub Project is the maintainer's view of phase outcomes and decisions. Use the versioned roadmap for exit criteria and the backlog for task dependencies. [GitHub Project](https://github.com/users/phongtrieungo/projects/9) · [Repository roadmap](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/development-roadmap.md) · [Prototype backlog](https://github.com/phongtrieungo/project-crystal-1/blob/main/backlog/prototype.md)

| Milestone | Outcome |
|---|---|
| [Phase 0 · Technical discovery](https://github.com/phongtrieungo/project-crystal-1/milestone/1) | Review the build, replay, browser and provenance evidence. Record the core and frontend decisions. |
| [Phase 1 · Core proof](https://github.com/phongtrieungo/project-crystal-1/milestone/2) | Verify a headless command and replay contract, local content import and a semantic world and battle trace. |
| [Phase 2 · Cornelia prototype](https://github.com/phongtrieungo/project-crystal-1/milestone/3) | Meet the planned opening slice acceptance criteria for gameplay, presentation, enhanced rules and save recovery. |
| [Phase 3 · Campaign coverage](https://github.com/phongtrieungo/project-crystal-1/milestone/4) | Record progression checkpoints and verify behavior through the ending. |
| [Phase 4 · Platform and release](https://github.com/phongtrieungo/project-crystal-1/milestone/5) | Verify device builds, accessibility and storage. Review distribution and cleared content. |

## Current progression · 2026-12-06

- **Phase 0 discovery complete.** The four audits are reviewed. The upstream clearance investigation is deferred, and the frontend selection remains open. [Phase 0 card](https://github.com/phongtrieungo/project-crystal-1/issues/22) · [Reviewed evidence](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/technical-concept.md)
- **Phase 01 in progress.** The executable contract passed review, and the independent-core decision merged in PR #41. [Specification review #28](https://github.com/phongtrieungo/project-crystal-1/issues/28) · [Decision review #42](https://github.com/phongtrieungo/project-crystal-1/issues/42) · [Merged ADR](https://github.com/phongtrieungo/project-crystal-1/pull/41)

The native C ABI and synthetic headless adapter are complete in [#30](https://github.com/phongtrieungo/project-crystal-1/issues/30) and merged at `5a63198`. ABI-01, TRACE-01 and the separate native C client passed on Apple Silicon. Link inspection found libSystem as the core’s only external dependency. [Merged implementation](https://github.com/phongtrieungo/project-crystal-1/pull/44) · [Delivery review](https://github.com/phongtrieungo/project-crystal-1/issues/45) · [Verified technical concept](https://github.com/phongtrieungo/project-crystal-1/blob/5a6319864b54d199e7a95e217a69297da2b326e2/docs/knowledge/technical-concept.md#current-technical-evidence)

Next comes [canonical replay #31](https://github.com/phongtrieungo/project-crystal-1/issues/31), followed by [checkpoint recovery #32](https://github.com/phongtrieungo/project-crystal-1/issues/32), [local import #33](https://github.com/phongtrieungo/project-crystal-1/issues/33) and [phase verification #34](https://github.com/phongtrieungo/project-crystal-1/issues/34). The passing synthetic trace covers the scoped native ABI. Phase exit still requires all adapter scenarios and private supported-revision import evidence.
