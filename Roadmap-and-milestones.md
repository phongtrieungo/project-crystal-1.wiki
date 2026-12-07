# Roadmap and milestones

Each milestone tracks repository issues for one phase. The GitHub Project is the maintainer's view of phase outcomes and decisions. Use the versioned roadmap for exit criteria and the backlog for task dependencies. [GitHub Project](https://github.com/users/phongtrieungo/projects/9) · [Repository roadmap](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/development-roadmap.md) · [Prototype backlog](https://github.com/phongtrieungo/project-crystal-1/blob/main/backlog/prototype.md)

| Milestone | Outcome |
|---|---|
| [Phase 0 · Technical discovery](https://github.com/phongtrieungo/project-crystal-1/milestone/1) | Review the build, replay, browser and provenance evidence. Record the core and frontend decisions. |
| [Phase 1 · Core proof](https://github.com/phongtrieungo/project-crystal-1/milestone/2) | Verify a headless command and replay contract, local content import and a semantic world and battle trace. |
| [Phase 2 · Cornelia prototype](https://github.com/phongtrieungo/project-crystal-1/milestone/3) | Meet the planned opening slice acceptance criteria for gameplay, presentation, enhanced rules and save recovery. |
| [Phase 3 · Campaign coverage](https://github.com/phongtrieungo/project-crystal-1/milestone/4) | Record progression checkpoints and verify behavior through the ending. |
| [Phase 4 · Platform and release](https://github.com/phongtrieungo/project-crystal-1/milestone/5) | Verify device builds, accessibility and storage. Review distribution and cleared content. |

## Current progression · 2026-12-07

**Phase 0 discovery is complete.** Reuse of FF1-recomp remains deferred. [Reviewed discovery evidence](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/technical-concept.md)

**Phase 01 is complete.** The maintainer accepted the native headless proof at `cb8b221`. All six public cases passed on macOS ARM64, and approved private import evidence was recorded separately. [Phase 01 evidence](https://github.com/phongtrieungo/project-crystal-1/blob/cb8b221688e99a8f502f9fcd0507429fdfefb59e/docs/knowledge/phase-01-proof.md) · [Main CI](https://github.com/phongtrieungo/project-crystal-1/actions/runs/47728464531) · [Delivery review #55](https://github.com/phongtrieungo/project-crystal-1/issues/55)

**Phase 02 is in progress.** Track the opening slice and its remaining exit criteria on the [phase card](https://github.com/phongtrieungo/project-crystal-1/issues/24) and [milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/3).

| Work | Status and evidence |
|---|---|
| [Executable contract · #56](https://github.com/phongtrieungo/project-crystal-1/issues/56) | Merged at `abd589a`. [PH2-P03–PH2-P10 contract](https://github.com/phongtrieungo/project-crystal-1/blob/abd589a1eb89d93b566400189e2718ff0c95a5ef/specs/phase-02/README.md) · [Review #67](https://github.com/phongtrieungo/project-crystal-1/issues/67) |
| [P03 · #58](https://github.com/phongtrieungo/project-crystal-1/issues/58) | Merged at `a82b014`. Ordered party creation and fresh-process checkpoint restore. [Evidence](https://github.com/phongtrieungo/project-crystal-1/blob/a82b0149c1d4561b12baad8ac45881ee42c20e0f/docs/knowledge/party-creation.md) · [Review #69](https://github.com/phongtrieungo/project-crystal-1/issues/69) |
| [P04 · #59](https://github.com/phongtrieungo/project-crystal-1/issues/59) | Merged at `257074f`. Core-owned town movement, dialogue, purchases and equipment, with V3 save restore and V2 compatibility. [Evidence](https://github.com/phongtrieungo/project-crystal-1/blob/257074f8a4a903391910aafd6fea84dd9e13d7df/docs/knowledge/town-interactions.md) · [Review #71](https://github.com/phongtrieungo/project-crystal-1/issues/71) |
| [P05 · #60](https://github.com/phongtrieungo/project-crystal-1/issues/60) | Next core implementation assignment. Verify seeded encounters under PH2-P05. |
| [Frontend disposition · #57](https://github.com/phongtrieungo/project-crystal-1/issues/57) | Open. The maintainer owns the decision, which gates [HD-2D presentation #63](https://github.com/phongtrieungo/project-crystal-1/issues/63). |

P06–P10 still cover quest progression, field checkpoint and crossing, presentation, Enhanced targeting and the integrated offline desktop route. [Acceptance and dependencies](https://github.com/phongtrieungo/project-crystal-1/blob/abd589a1eb89d93b566400189e2718ff0c95a5ef/specs/phase-02/README.md#assignments-and-acceptance)
