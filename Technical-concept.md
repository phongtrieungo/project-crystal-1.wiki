# Technical concept

Consult the repository's technical-concept section before drafting or implementing a feature. Record the current main revision, the relevant evidence and decisions, and the checks that will detect conflicts. Delivery reviewers verify this comparison and update the baseline with newly reviewed findings. [Current technical-concept](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/technical-concept.md)

The technical baseline covers the candidate Apple Silicon build, headless state access, deterministic replay and the browser integration probe. Each finding links to its scope and limitations. The architecture decisions record the maintainer's adoption choices. [Knowledge base](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/README.md) · [Architecture decisions](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/adr/README.md) · [System design](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/architecture/system-design.md)

## Approved implementation

**Phase 01 is complete.** The maintainer accepted the native headless proof at `cb8b221`. All six public cases passed on macOS ARM64, and approved private import evidence was recorded separately. [Phase 01 evidence](https://github.com/phongtrieungo/project-crystal-1/blob/cb8b221688e99a8f502f9fcd0507429fdfefb59e/docs/knowledge/phase-01-proof.md) · [Main CI](https://github.com/phongtrieungo/project-crystal-1/actions/runs/47728464531) · [Delivery review #55](https://github.com/phongtrieungo/project-crystal-1/issues/55)

The verified implementation covers the native C ABI, deterministic replay, checkpoint recovery, revision-gated import and native execution from an offline imported synthetic pack. The public evidence is scoped to macOS ARM64. The phase decision does not establish broader platform or frontend support.

Use the Phase 01 technical baseline when drafting the Phase 02 scenario contract. [Contract planning #56](https://github.com/phongtrieungo/project-crystal-1/issues/56)
