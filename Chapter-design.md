# Chapter design

The maintainer approved four directions for The Fading Light. The [current Mac playtest](Chapter-01) still ends at the first prowler. These choices describe future work.

[Design record](https://github.com/phongtrieungo/project-crystal-1/blob/8237bf939976286eb27efb882d6ec9a1548fed22/specs/chapter-01/design-decisions.md) · [Tracker #229](https://github.com/phongtrieungo/project-crystal-1/issues/229) · [Milestone](https://github.com/phongtrieungo/project-crystal-1/milestone/21) · [Project view](https://github.com/users/phongtrieungo/projects/9/views/19)

## What players will see

**Lantern Ford at dusk.** Warm windows lead to Keeper’s Hall. Reflections point down to the ferry, while the dark beacon stands out against the sky. Original pixel characters move among layered docks, steps and textured buildings. The [approved scale and camera](Asset-production) stay in place.

**Enemies in the field.** Classic uses random encounters in ordinary danger zones. In Enhanced, watch a patrol and choose when to pass or engage. The first Reedwood prowler and the Warden in Echo Cave remain story encounters in both profiles.

**Turn-based battles.** A warning and a short camera transition lead into a battle scene that shares landmarks and lighting with the surrounding forest or cave. Reduced motion and faster playback must preserve the same outcomes.

**Windows and Android.** Once a Mac route includes battle and return, the team plans to compare offline play, input, performance and save recovery on Windows x86-64 and Android ARM64. These targets still need approved toolchains, native builds and device evidence. [Phase 04](Roadmap-and-milestones) owns release qualification.

[Enhanced Combat](Enhanced-Combat) covers the planned responses to enemy attacks and how a player can finish the chapter without timing a button press.

## Review order

After [Godot workflow acceptance](https://github.com/phongtrieungo/project-crystal-1/issues/228), review [the village composition](https://github.com/phongtrieungo/project-crystal-1/issues/230) and [encounter rules](https://github.com/phongtrieungo/project-crystal-1/issues/231) in parallel. Combine them in [the battle storyboard](https://github.com/phongtrieungo/project-crystal-1/issues/232), then use that route for [the platform test plan](https://github.com/phongtrieungo/project-crystal-1/issues/233). Each story covers design only.
