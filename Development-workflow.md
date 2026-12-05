# Development workflow

1. Start with a repository issue, its phase milestone, and the requirements and acceptance criteria. Check technical-concept for feature compatibility. [Feature template](https://github.com/phongtrieungo/project-crystal-1/issues/new?template=feature.md) · [Product specification](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/product/specification.md)
2. Create the issue branch from current main using `codex/<issue-number>-<title-slug>`, or resume the existing issue branch. Keep discoveries and changes linked to their evidence. [Agent instructions](https://github.com/phongtrieungo/project-crystal-1/blob/main/AGENTS.md) · [Issue branch workflow](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/review.md#starting-issue-work)
3. Test the affected behavior and open a linked pull request and delivery review. The reviewer checks scope and conflicts, verifies the evidence, then checks the workflow and knowledge handoff. [Testing strategy](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/testing.md) · [Delivery review gates](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/review.md#review-gates)
4. After acceptance, merge the reviewed revision, update the Project card and close the completed issues. [Development roadmap](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/development-roadmap.md)

## GitHub tracking fields

Agents set the issue type, milestone, relevant labels and known ownership when publishing. Pull requests and delivery reviews carry the work milestone and relevant labels. Use Project operations for cross-phase upkeep. [Tracking workflow](https://github.com/phongtrieungo/project-crystal-1/blob/main/docs/knowledge/tracking.md)
