# Chapter 01 · The Fading Light

Lantern Ford’s beacon has gone dark while the last ferry is still out. In the current build, your goal is to **get Sen’s forest pass and reach Reedwood**. The full rescue comes later.

See [Chapter design](Chapter-design) for the planned encounter rules and battle presentation beyond this playtest.

The [defense teaching route](Enhanced-Combat) is planned for future battles. The current playtest still stops before combat.

[Build and test on Apple Silicon](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/chapter-01-field.md) · [Story and playtests](https://github.com/phongtrieungo/project-crystal-1/blob/main/specs/chapter-01/README.md) · [Chapter tracker](https://github.com/phongtrieungo/project-crystal-1/issues/193)

**Which sprites will I see?** The playable build uses temporary sprites. The [character movement preview](Asset-production#preview-character-movement) shows the new walk cycles in a separate scene. [#196](https://github.com/phongtrieungo/project-crystal-1/issues/196) tracks their integration into the chapter.

[Meet the party](Campaign-Narrative) and see how the planned story fits the wider campaign. The additional scenes are still in design.

## Start the Mac build

Use the [Mac prerequisites](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/tideway-desktop.md#build-and-play-offline) to set `GODOT` and `TEMPLATE` for version 4.6.1. Run these commands from the repository root. Keep `--chapter` to build The Fading Light. Omitting it builds Tideway.

```sh
python3 -B tools/build_tideway.py --chapter --godot "$GODOT" --template "$TEMPLATE"
open build/chapter-01/FadingLight.app
```

## Walk to Reedwood

Allow 2–3 minutes. Use the compass direction in the top right to orient yourself. North points toward the upper right of the screen.

1. **Find Keeper’s Hall.** Head west around the lantern and look for the teal roof. Approach the door from the south. Hold Shift and tap Up to face north, then press E.
2. **Ask Sen for the pass.** Walk three tiles north and press E. Look for the forest pass message.
3. **Check your save.** Turn south with Shift + Down. Press F5, quit and reopen the app. Press F9. The party should be back in the hall facing south.
4. **Enter Reedwood.** Walk to the south door and press E. Follow the village path to the north gate. Face north and press E. The location changes to Reedwood. At the prowler, press Esc to retreat.

If the route is hard to follow, use the [tile-by-tile directions](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/chapter-01-field.md#try-the-movement-route). The party briefly overlaps after crossing a threshold. Walking spreads the party out again.

| Action | Keyboard |
|---|---|
| Walk | Arrow keys or WASD |
| Turn in place | Shift + direction |
| Talk or use a door | E, Enter or Space |
| Save or load outside encounters | F5 or F9, with Fn if needed |
| Start a fresh Classic or Enhanced session | 1 or 2 |

**Save tip.** The app opens in Classic. To resume Enhanced, press 2 and then F9. Starting either profile discards unsaved progress. Each has its own chapter slot. Tideway saves cannot be imported.

## What comes next

[Story design](https://github.com/phongtrieungo/project-crystal-1/pull/206), [map layouts](https://github.com/phongtrieungo/project-crystal-1/pull/207) and [field movement](https://github.com/phongtrieungo/project-crystal-1/pull/208) have merged. Native tests cover 22 directed crossings across 11 maps in both profiles. Tests use staged saves for later areas. The current walk ends before combat.

| Checkpoint | Remaining work |
|---|---|
| [PT-01 · Lantern Ford](https://github.com/phongtrieungo/project-crystal-1/issues/199) | [Character integration](https://github.com/phongtrieungo/project-crystal-1/issues/196), [environment art](https://github.com/phongtrieungo/project-crystal-1/issues/197), shopping, equipment and rest |
| [PT-02 · Reedwood](https://github.com/phongtrieungo/project-crystal-1/issues/200) | Fight the prowler, gain a level and resume after quitting |
| [PT-03 · Echo Cave](https://github.com/phongtrieungo/project-crystal-1/issues/201) | Explore both floors, align the mirrors and defeat the Warden |
| [PT-04 · Ferry rescue](https://github.com/phongtrieungo/project-crystal-1/issues/202) | Restore the beacon, rescue the ferry and verify the ending with [full chapter testing](https://github.com/phongtrieungo/project-crystal-1/issues/205) |

[Original asset production](Asset-production) · [Public milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/19) · [Project view for members](https://github.com/users/phongtrieungo/projects/9/views/17)
