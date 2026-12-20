# Technical concept

Consult the repository's technical-concept section before drafting or implementing a feature. Record the current main revision, the relevant evidence and decisions, and the checks that will detect conflicts. Delivery reviewers verify this comparison and update the baseline with newly reviewed findings. [Current technical-concept](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/technical-concept.md)

The technical baseline covers the candidate Apple Silicon build, headless state access, deterministic replay, the browser integration probe, and the verified Phase 01–03 deliveries. Each finding links to its scope and limitations. The architecture decisions record the maintainer's adoption choices. [Knowledge base](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/README.md) · [Architecture decisions](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/adr/README.md) · [System design](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/architecture/system-design.md)

## Approved implementation

**[Character movement](Asset-production#preview-character-movement)** uses the [offline asset pack](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/asset-pack.md). A separate Godot scene replays native field snapshots and checks sprite anchors, facing and depth order. The core owns the route. [Verification and limitations](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/field-motion.md)

**[Chapter 01](Chapter-01) field movement is available.** The C core resolves movement, facing, collisions and transitions. Godot 4.6.1 Compatibility follows the party on Apple Silicon. The `fading-light@1` field saves isolate Classic and Enhanced and reject prototype files. [Field contract](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/chapter-01-field.md) · [Verification](https://github.com/phongtrieungo/project-crystal-1/pull/208#issuecomment-7845379120)

**Phase 03 is complete.** The [Tideway contract](https://github.com/phongtrieungo/project-crystal-1/blob/main/specs/phase-03/tideway.md) extends the original campaign to 15 regions. Classic misses a fallen target at step 120. Enhanced redirects the strike to the living guard. Both paths retain the seal and finish with the same resources. V10 field checkpoints support offline resume. V11 combat state is for replay only.

Run the [full verification procedure](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/phase-03-proof.md) with Godot 4.6.1 and its macOS template to compare the packaged game against the adapter. [Accepted scope and exclusions](Roadmap-and-milestones#accepted-milestones)

**Phase 01 is complete.** The maintainer accepted the native headless proof at `cb8b221`. All six public cases passed on macOS ARM64, and approved private import evidence was recorded separately. [Phase 01 evidence](https://github.com/phongtrieungo/project-crystal-1/blob/cb8b221688e99a8f502f9fcd0507429fdfefb59e/docs/knowledge/phase-01-proof.md) · [Main CI](https://github.com/phongtrieungo/project-crystal-1/actions/runs/47728464531) · [Delivery review #55](https://github.com/phongtrieungo/project-crystal-1/issues/55)

**Phase 02 is complete.** The maintainer accepted and closed the Lantern Ford opening-slice prototype at `972b2bc`. The [opening-slice contract](https://github.com/phongtrieungo/project-crystal-1/blob/972b2bc5b02986db7b6913172dd2e66839b9d3d4/specs/phase-02/README.md) and all eight scenarios (`PH2-P03`–`PH2-P10`) are verified on macOS ARM64:

- **Core gameplay & checkpoints (`P03`–`P07`, `P09`):** Ordered party creation, core-owned town navigation/commerce/equipment, seeded encounters, one-time quest unlock, V7 offline field checkpoint restore and crossing (with V2–V6 compatibility and previous-good recovery), and versioned `Enhanced@1` fallen-target retargeting isolated from `Classic@1`.
- **Frontend & presentation (`#57`, `P08`):** Accepted pinned Godot `4.6.1.stable.official.14d19694e` (Compatibility renderer), typed GDScript and a thin ARM64 C GDExtension over `core/include/crystal_core.h` under ADR-002 and ADR-017, with original Lantern Ford HD-2D town/battle views, keyboard controls, quality/reduced-motion/text-scale options, and daylight/night readability captures. Chrome JavaScript/Wasm remains experimental under ADR-011.
- **Integrated offline proof (`P10`):** `verify_phase02.py` verifies `PH2-P03`–`PH2-P10`, the Phase 01 baseline, offline 0/10 ms restore parity, cleared repository inventory, import/crossing fault detection, and macOS ARM64 load/memory telemetry (~1.23 s wall-clock, ~240 MiB peak RSS). [Phase 02 proof](https://github.com/phongtrieungo/project-crystal-1/blob/972b2bc5b02986db7b6913172dd2e66839b9d3d4/docs/knowledge/phase-02-proof.md) · [Delivery review #85](https://github.com/phongtrieungo/project-crystal-1/issues/85)

Sustained 1080p FPS, browser gameplay save persistence, non-macOS desktop platforms, mobile, final art, notarized release packaging and private upstream Classic ROM parity remain tracked separately. [Technical-concept index](https://github.com/phongtrieungo/project-crystal-1/blob/972b2bc5b02986db7b6913172dd2e66839b9d3d4/docs/knowledge/technical-concept.md#current-technical-evidence) · [Phase 02 card](https://github.com/phongtrieungo/project-crystal-1/issues/24)

## What the newer checks establish

The [Windward contract](https://github.com/phongtrieungo/project-crystal-1/blob/main/specs/phase-03/README.md) defines five campaign scenarios. From the repository root, run these checks with Python 3.

```sh
python3 specs/phase-03/check.py --self-test
python3 -B specs/phase-03/test_checker.py
```

The transport test deliberately drops the seal on restart and expects the checker to reject step 19. The corrected response passes. These [checker results](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/campaign-contract.md) exercise synthetic responses. The full verification above also exercises the delivered game and adapter.

The [asset contract](https://github.com/phongtrieungo/project-crystal-1/pull/133) checks evidence references and declared origin. Reviewers must inspect the actual sources, artwork, audio and rights records. The [Phase 04 contract](https://github.com/phongtrieungo/project-crystal-1/pull/104) checks release report consistency. Reviewers must verify the builds and measurements on each claimed device.
