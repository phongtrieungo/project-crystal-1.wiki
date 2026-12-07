# Technical concept

Consult the repository's technical-concept section before drafting or implementing a feature. Record the current main revision, the relevant evidence and decisions, and the checks that will detect conflicts. Delivery reviewers verify this comparison and update the baseline with newly reviewed findings. [Current technical-concept](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/technical-concept.md)

The technical baseline covers the candidate Apple Silicon build, headless state access, deterministic replay and the browser integration probe. Each finding links to its scope and limitations. The architecture decisions record the maintainer's adoption choices. [Knowledge base](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/README.md) · [Architecture decisions](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/adr/README.md) · [System design](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/architecture/system-design.md)

## Approved implementation

**Phase 01 is complete.** The maintainer accepted the native headless proof at `cb8b221`. All six public cases passed on macOS ARM64, and approved private import evidence was recorded separately. [Phase 01 evidence](https://github.com/phongtrieungo/project-crystal-1/blob/cb8b221688e99a8f502f9fcd0507429fdfefb59e/docs/knowledge/phase-01-proof.md) · [Main CI](https://github.com/phongtrieungo/project-crystal-1/actions/runs/47728464531) · [Delivery review #55](https://github.com/phongtrieungo/project-crystal-1/issues/55)

The verified implementation covers the native C ABI, deterministic replay, checkpoint recovery, revision-gated import and native execution from an offline imported synthetic pack. The public evidence is scoped to macOS ARM64. The phase decision does not establish broader platform or frontend support.

**Phase 02 implementation through P04.** The [opening-slice contract](https://github.com/phongtrieungo/project-crystal-1/blob/abd589a1eb89d93b566400189e2718ff0c95a5ef/specs/phase-02/README.md) defines the original Lantern Ford fixture and the PH2-P03–PH2-P10 scenarios.

- **P03** verified four ordered party members and starting resources across fresh-process checkpoint restore. [Party ABI and checkpoint evidence](https://github.com/phongtrieungo/project-crystal-1/blob/a82b0149c1d4561b12baad8ac45881ee42c20e0f/docs/knowledge/party-creation.md) · [Review #69](https://github.com/phongtrieungo/project-crystal-1/issues/69)
- **P04** verified core-owned town movement, dialogue, buying and equipping. PH2-P04 checks rejection atomicity, V3 persistence and recovery of the earlier P03 V2 format. [Town ABI and checkpoint evidence](https://github.com/phongtrieungo/project-crystal-1/blob/257074f8a4a903391910aafd6fea84dd9e13d7df/docs/knowledge/town-interactions.md) · [Review #71](https://github.com/phongtrieungo/project-crystal-1/issues/71)

The Phase 02 evidence covers the original Classic@1 fixture and local native saves. [Technical-concept index](https://github.com/phongtrieungo/project-crystal-1/blob/257074f8a4a903391910aafd6fea84dd9e13d7df/docs/knowledge/technical-concept.md#current-technical-evidence) · [Phase card](https://github.com/phongtrieungo/project-crystal-1/issues/24)
