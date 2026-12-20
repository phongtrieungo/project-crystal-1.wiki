# Original asset production

The asset roadmap builds on the [accepted campaign](Roadmap-and-milestones#accepted-milestones). The goal is a playable HD-2D scene in which an animated hero can enter a furnished house, follow a tree-lined path, cross a bridge, board a skiff and encounter an enemy near a cave. The team will create the art, music and sound effects for this route.

## Production status

**[A01 is complete](https://github.com/phongtrieungo/project-crystal-1/issues/120).** The maintainer accepted the [evidence contract](https://github.com/phongtrieungo/project-crystal-1/blob/main/specs/assets/README.md), [pixel scale and camera guide](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/art-direction/hd-2d.md#original-art-guide--a01-s02) and [offline pack pipeline](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/asset-pack.md). The pack checks cover original synthetic sprites, meshes and sounds. Distribution clearance remains with A12.

**[A02 is in progress](https://github.com/phongtrieungo/project-crystal-1/issues/121).** The [twelve class designs](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/role-designs.md) and [four-direction movement](https://github.com/phongtrieungo/project-crystal-1/pull/213) have merged. [Battle actions and atlas checks](https://github.com/phongtrieungo/project-crystal-1/issues/139) are the remaining A02 story. [Chapter 01 integration](https://github.com/phongtrieungo/project-crystal-1/issues/196) is a separate task covering the party, villagers and interaction poses.

## Preview character movement

On an Apple Silicon Mac, use Python 3, Apple command line tools and the official Godot 4.6.1 stable editor. Replace the editor path and run from the repository root. No export template, ROM or external artwork is required.

```sh
export GODOT=/path/to/Godot.app/Contents/MacOS/Godot
python3 -B tests/assets/verify_walk.py --godot "$GODOT"
```

The command prints a temporary folder on its first line. Open that folder in Finder. Select one group of PNG files, press Space and use the arrow keys to inspect the sequence.

| Files | What to look for |
|---|---|
| `cast-00.png` through `cast-47.png` | At 3×, compare six classes, six promoted looks marked + and the keeper, vendor and villager. The sequence turns south, west, north and east. |
| `step-000.png` through `step-285.png` | At game scale, watch the party walk a square, stop, reverse, pass behind and in front of the sign, then enter Keeper’s Hall. |
| `walk.pack` | The validated pack holds 15 atlases with 32 frames each. Every cell is 32×48 with a bottom-center pivot. |

The [reviewed run](https://github.com/phongtrieungo/project-crystal-1/pull/213#issuecomment-7878738434) checked three party orders at normal and double speed against the same native route. Both rules profiles produced the same tile and facing history. Mirrored side poses can swap equipment sides. The [frame and timing guide](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/field-motion.md) documents the checks and limits.

The [playable chapter](Chapter-01) still uses temporary sprites. Running this preview leaves the game and its saves unchanged.

## Find a story

Each phase has three stories in dependency order. The phase name opens the public parent issue. The second column links directly to all 36 work issues. Project members can use the last column to see status, assignees, linked PRs, completion dates and dependencies.

| Phase and milestone | Stories in order | Requires | Project view |
|---|---|---|---|
| [A01 · Art direction and asset pipeline](https://github.com/phongtrieungo/project-crystal-1/issues/120) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/7) | [Contract #132](https://github.com/phongtrieungo/project-crystal-1/issues/132) · [Scale and palette #135](https://github.com/phongtrieungo/project-crystal-1/issues/135) · [Pack validation #136](https://github.com/phongtrieungo/project-crystal-1/issues/136) | None | [A01 table](https://github.com/users/phongtrieungo/projects/9/views/5) |
| [A02 · Characters and animation](https://github.com/phongtrieungo/project-crystal-1/issues/121) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/8) | [Silhouettes #137](https://github.com/phongtrieungo/project-crystal-1/issues/137) · [Walking #138](https://github.com/phongtrieungo/project-crystal-1/issues/138) · [Battle poses #139](https://github.com/phongtrieungo/project-crystal-1/issues/139) | A01 | [A02 table](https://github.com/users/phongtrieungo/projects/9/views/6) |
| [A03 · Natural environments](https://github.com/phongtrieungo/project-crystal-1/issues/122) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/9) | [Ground tiles #140](https://github.com/phongtrieungo/project-crystal-1/issues/140) · [Vegetation #141](https://github.com/phongtrieungo/project-crystal-1/issues/141) · [Water #142](https://github.com/phongtrieungo/project-crystal-1/issues/142) | A01 | [A03 table](https://github.com/users/phongtrieungo/projects/9/views/7) |
| [A04 · Towns and buildings](https://github.com/phongtrieungo/project-crystal-1/issues/123) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/10) | [Exteriors #143](https://github.com/phongtrieungo/project-crystal-1/issues/143) · [Interiors #144](https://github.com/phongtrieungo/project-crystal-1/issues/144) · [Town route #145](https://github.com/phongtrieungo/project-crystal-1/issues/145) | A03 | [A04 table](https://github.com/users/phongtrieungo/projects/9/views/8) |
| [A05 · Caves and dungeons](https://github.com/phongtrieungo/project-crystal-1/issues/124) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/11) | [Caves #146](https://github.com/phongtrieungo/project-crystal-1/issues/146) · [Ruins #147](https://github.com/phongtrieungo/project-crystal-1/issues/147) · [Low light #148](https://github.com/phongtrieungo/project-crystal-1/issues/148) | A03 | [A05 table](https://github.com/users/phongtrieungo/projects/9/views/9) |
| [A06 · Monsters and bosses](https://github.com/phongtrieungo/project-crystal-1/issues/125) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/12) | [Families #149](https://github.com/phongtrieungo/project-crystal-1/issues/149) · [Actions #150](https://github.com/phongtrieungo/project-crystal-1/issues/150) · [Bosses #151](https://github.com/phongtrieungo/project-crystal-1/issues/151) | A02 | [A06 table](https://github.com/users/phongtrieungo/projects/9/views/10) |
| [A07 · Vehicles and world objects](https://github.com/phongtrieungo/project-crystal-1/issues/126) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/13) | [Boats #152](https://github.com/phongtrieungo/project-crystal-1/issues/152) · [Flight #153](https://github.com/phongtrieungo/project-crystal-1/issues/153) · [Docks #154](https://github.com/phongtrieungo/project-crystal-1/issues/154) | A03 | [A07 table](https://github.com/users/phongtrieungo/projects/9/views/11) |
| [A08 · Magic and visual effects](https://github.com/phongtrieungo/project-crystal-1/issues/127) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/14) | [Cue timing #155](https://github.com/phongtrieungo/project-crystal-1/issues/155) · [Spells #156](https://github.com/phongtrieungo/project-crystal-1/issues/156) · [Ambient effects #157](https://github.com/phongtrieungo/project-crystal-1/issues/157) | A06 | [A08 table](https://github.com/users/phongtrieungo/projects/9/views/12) |
| [A09 · UI and icons](https://github.com/phongtrieungo/project-crystal-1/issues/128) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/15) | [HUD #158](https://github.com/phongtrieungo/project-crystal-1/issues/158) · [Icons #159](https://github.com/phongtrieungo/project-crystal-1/issues/159) · [Portraits #160](https://github.com/phongtrieungo/project-crystal-1/issues/160) | A01 | [A09 table](https://github.com/users/phongtrieungo/projects/9/views/13) |
| [A10 · Music and sound effects](https://github.com/phongtrieungo/project-crystal-1/issues/129) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/16) | [Sound palette #161](https://github.com/phongtrieungo/project-crystal-1/issues/161) · [Themes #162](https://github.com/phongtrieungo/project-crystal-1/issues/162) · [Mix #163](https://github.com/phongtrieungo/project-crystal-1/issues/163) | A01 | [A10 table](https://github.com/users/phongtrieungo/projects/9/views/14) |
| [A11 · HD-2D integration and polish](https://github.com/phongtrieungo/project-crystal-1/issues/130) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/17) | [Showcase #164](https://github.com/phongtrieungo/project-crystal-1/issues/164) · [Lighting #165](https://github.com/phongtrieungo/project-crystal-1/issues/165) · [Profiling #166](https://github.com/phongtrieungo/project-crystal-1/issues/166) | A04, A05, A07, A08, A09, A10 | [A11 table](https://github.com/users/phongtrieungo/projects/9/views/15) |
| [A12 · Asset verification and release](https://github.com/phongtrieungo/project-crystal-1/issues/131) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/18) | [Rights #167](https://github.com/phongtrieungo/project-crystal-1/issues/167) · [Rebuilds #168](https://github.com/phongtrieungo/project-crystal-1/issues/168) · [Pack handoff #169](https://github.com/phongtrieungo/project-crystal-1/issues/169) | A11 | [A12 table](https://github.com/users/phongtrieungo/projects/9/views/16) |

## How the work connects

After A01, four branches of work can proceed in parallel. Character design leads to monsters and spell effects. Terrain work supplies the shared ground, vegetation and water for buildings, caves and transport. Interface and audio work can proceed alongside both paths.

```mermaid
flowchart TD
    A01[A01 Art direction] --> A02[A02 Characters] --> A06[A06 Monsters] --> A08[A08 Effects]
    A01 --> A03[A03 Environments]
    A03 --> A04[A04 Towns]
    A03 --> A05[A05 Dungeons]
    A03 --> A07[A07 Vehicles]
    A01 --> A09[A09 UI]
    A01 --> A10[A10 Audio]
    A04 --> A11[A11 Integration]
    A05 --> A11
    A07 --> A11
    A08 --> A11
    A09 --> A11
    A10 --> A11
    A11 --> A12[A12 Verification] --> P[Phase 04 packaging]
```

## What each handoff needs

1. **Original sources.** Keep editable project-authored sources in approved storage. Record creators, tools, settings, seeds when applicable, file hashes and rights evidence. Exclude downloaded art packs, external models, sample libraries and extracted game content.
2. **In-game checks.** Test each asset at its intended scale and under the relevant lighting, motion and audio settings. For example, a bridge should look closed until the core unlocks it. Changing the bridge mesh must leave the crossing rules intact.
3. **Review evidence.** Record one failure and its correction, the exact revision and test environment. Keep working media, private captures and raw traces outside Git. Follow the [development workflow](Development-workflow).
4. **Release handoff.** [A12 verification #169](https://github.com/phongtrieungo/project-crystal-1/issues/169) supplies the asset pack and notices for [packaging #117](https://github.com/phongtrieungo/project-crystal-1/issues/117). The [release decision #118](https://github.com/phongtrieungo/project-crystal-1/issues/118) also requires [campaign verification #99](https://github.com/phongtrieungo/project-crystal-1/issues/99). Publication needs explicit maintainer approval.
