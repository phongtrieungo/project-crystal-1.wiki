# Development workflow

1. Start with a repository issue, its phase milestone, and the requirements and acceptance criteria. Check technical-concept for feature compatibility. [Feature template](https://github.com/phongtrieungo/project-crystal-1/issues/new?template=feature.md) · [Product specification](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/product/specification.md)
2. Create the issue branch from current main using `codex/<issue-number>-<title-slug>`, or resume the existing issue branch. Keep discoveries and changes linked to their evidence. [Agent instructions](https://github.com/phongtrieungo/project-crystal-1/blob/main/AGENTS.md) · [Issue branch workflow](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/review.md#starting-issue-work)
3. Test the affected behavior and open a linked pull request and delivery review. The reviewer checks scope and conflicts, verifies the evidence, then checks the workflow and knowledge handoff. [Testing strategy](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/testing.md) · [Delivery review gates](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/review.md#review-gates)
4. After acceptance, merge the reviewed revision, update the Project card and close the completed issues. [Development roadmap](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/development-roadmap.md)

## GitHub tracking fields

Agents set the issue type, milestone, relevant labels and known ownership when publishing. Pull requests and delivery reviews carry the work milestone and relevant labels. Use Project operations for cross-phase upkeep. [Tracking workflow](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/tracking.md)

## Finding work and checking blockers

Open the [campaign view](https://github.com/users/phongtrieungo/projects/9/views/3), [release view](https://github.com/users/phongtrieungo/projects/9/views/4) or an [asset phase](Asset-production). These tables include completed stories. [Active work](https://github.com/users/phongtrieungo/projects/9/views/2) shows open items across phases. Without Project access, follow the [public milestones](https://github.com/phongtrieungo/project-crystal-1/milestones) to the parent issue and its child stories.

**Depends on** lists direct prerequisites. **Required by** lists the stories that depend on this one. A completed prerequisite stays in the list. Check the linked issue’s state, merged revision, review and remaining inputs before starting work.

Edit dependencies in GitHub issue relationships. These links are authoritative. [PR #174](https://github.com/phongtrieungo/project-crystal-1/pull/174) extends the scheduled sync from Phase 03 to Phase 04 and all 12 asset views. Check the [operations guide](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/phase03-dependencies.md) and the latest successful [sync job](https://github.com/phongtrieungo/project-crystal-1/actions/workflows/phase03-dependencies.yml) for coverage. Until a run reports 14 views, verify cross-phase references on both stories manually.

For original assets, review the [source and handoff requirements](Asset-production#what-each-handoff-needs). Planning approval alone does not authorize asset generation, dependency adoption or distribution.
