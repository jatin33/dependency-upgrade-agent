# Decision: target JS repos, and pick the eval repos myself

Stage: 0 (decided early, in week 1)

## Problem (with evidence)
The eval set needs 5 to 10 repos with known upgrades. `docs/stage-plan.md` names TimeMachine-bench (Python) and FreshBrew (Java) as sources. Neither is JS.

## Numbers and limits
- 5 to 10 repos (from the stage plan).
- TODO: cost budget, time limit.

## Concept used
Eval set (fixed test repos).

## Options considered
| Option | Pros | Cons | Verdict |
|---|---|---|---|
| Python target repos | Same language as the agent. TimeMachine-bench exists | Not the upgrades I care about | No |
| JS target repos, picked myself | Matches my Next 12 to 14 example | No ready benchmark named in the docs. I pick and check each repo | Chosen |
| Ask readers to send broken upgrades | Real cases | I expect few replies. Too slow to rely on | No |

## Chosen
JS target repos. I find them myself.

## Why
I care about JS upgrades like Next 12 to 14. I don't think readers will send repos, so I won't wait for them.

## Result
TODO

## Bottleneck
TODO

## What broke or surprised me
TODO
