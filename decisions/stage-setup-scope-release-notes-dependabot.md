# Decision: keep release-note guides and Dependabot out of the plan for now

Stage: setup (week 1)

## Problem (with evidence)
Two features came up while drafting the intro post:
- The agent follows the upgrade guide in a package's release notes (example: Next 12 to Next 14 needs folder-level changes).
- The agent also fixes PRs opened by Dependabot, not only by Renovate.

Neither is in `docs/roadmap.md`. No eval data yet. There is no agent yet.

## Numbers and limits
- Plan: 13 stages, ends 16 May 2027, about 9 hours a week.
- TODO: no measured numbers yet.

## Concept used
Scope control: build something small first, then grow it.

## Options considered
| Option | Pros | Cons | Verdict |
|---|---|---|---|
| A. Fold into existing stages (changelog tool in stage 1, Dependabot in stage 6) | Little extra time | Stage 1 gets a 4th tool | No |
| B. Add new stages | Each feature gets its own post | End date moves past 16 May | No |
| C. Keep for later, list as "ideas for later" | No change to the plan | Features wait | Chosen |

## Chosen
C.

## Why
I want to build something small first and go from there. Revisit after version 1 (stage 10 first run), when there are numbers.

## Order for later
Fixing errors and following a migration guide use the same loop (read, edit, run tests). Migration adds one input: the guide. So they come in this order:
1. Stages 0 to 5: fix what breaks after an upgrade. No change to the plan.
2. After version 1: add a tool that fetches the migration guide for the new version, and make the **required** changes it lists. Measure if the pass rate goes up.
3. Later: **optional** structural changes (example: Pages Router to App Router) only when the user opts in. This is the big part: many files, and tests rarely check structure.

Evidence: a JavaScript study (BDUpdater) raised success from 26.9% to 92.3% when the model got breaking-change records. See `docs/research/renovate-dependabot-value.md`. Not my number. TODO: measure my own.

## Result
TODO: none yet.

## Bottleneck
TODO

## What broke or surprised me
TODO
