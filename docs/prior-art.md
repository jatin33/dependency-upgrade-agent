# Prior art

Link a few of these in your intro post.

## The course (checked against the repo, commit 354f8e74, 2026-12-23)
AI Engineering from Scratch (free, MIT): https://github.com/rohitg00/ai-engineering-from-scratch

The course already has things close to our project. Read them before you write the intro post.

| Course item | What it is | How ours is different |
|---|---|---|
| Phase 19 / 09 Code Migration Agent | Upgrades repos to a new Java or Python version. 50 real repos, pass rate, failure taxonomy. About 30 hours. | Ours upgrades package versions, not the language version. It is built one stage at a time. |
| Phase 19 / 16 GitHub Issue-to-PR Agent | An agent turns a labeled issue into a PR. | Ours starts from a failed dependency PR. |
| Phase 19 / 01 Terminal-Native Coding Agent | A full coding agent in TypeScript. | Ours is in Python and focused on one task. |
| Phase 19 / 20 to 29 (agent harness track) | A harness built from scratch: loop with ten hooks, tool registry, JSON-RPC, dispatcher, plan and execute, gates, sandbox runner, eval harness, OTel traces, end-to-end demo. It uses a fixed fake policy, not a real model. | Ours uses a real model on real repos. Each stage starts from a measured failure and shows rejected options. |
| projects/tiny-coding-agent (Python) | A repair agent that checks its own success claims. | Same idea for a small fixture. Ours runs on real repos. |
| projects/durable-agent-jobs (Go) | A job queue with claim, receipt, and restart. | Ours puts durability inside an agent run. |
| projects/agent-trace-debugger (TypeScript) | Finds overlap and cost in agent traces. | Ours adds rewind and fork. |
| projects/agent-budget-planner (Python) | A budget controller for agent spending. | We use the same idea for run limits in stage 6. |

Our difference in one line: a real model, real repos, dependency upgrades, a measured failure for every stage, and the rejected options shown.

The course also has its own Agent Systems Engineering route (`learning-paths/agentic-ai-engineer.json`). Our "Read after your first build" lists cover every lesson in it except `13-tools-and-protocols/06-mcp-fundamentals`, which we skip unless we use MCP.

What the course does not cover: Renovate, Dependabot, semver, release notes, and the GitHub PR API. Rewinding and forking a run is also not covered.

## The System Design Primer (a supplement for systems thinking)
https://github.com/donnemartin/system-design-primer (checked: commit `ae9bbd7`, 2026-03-20)

- License: CC BY 4.0. You can reuse it if you credit it. See `docs/publishing-workflow.md`.
- What it is: one long README (about 1,800 lines) and worked interview solutions. It teaches how to design large systems. It was written to prepare people for system design interviews.
- It is not about AI agents. It is about queues, caches, and load.

**Good for our project** (sections, in the order of the stages):
- "How to approach a system design interview question": four steps
- Latency vs throughput, and performance vs scalability
- The HTTP verbs table (the "Idempotent" column) and RPC
- Availability in numbers: the "in sequence" formula
- Cache: "When to update the cache"
- Asynchronism: message queues, task queues, back pressure
- Consistency patterns, CAP, and availability patterns (fail-over)
- The web crawler solution: a job queue with duplicate detection and a re-crawl time

**Weak or missing for our project.** Use the course instead:
- Idempotency: only one column in the HTTP verbs table.
- Retries: one sentence about exponential backoff, inside the back pressure paragraph. Timeouts: only a passing mention (in CAP and TCP).
- Rate limiting: only a link to an outside article in a table.
- Circuit breakers, at-least-once and exactly-once delivery, checkpoints, and dead-letter queues: not in the README.
- Security: the section says it needs updates.

**Skip:** DNS, CDN, load balancers, reverse proxy, the database chapter (SQL and NoSQL), TCP and UDP, the object-oriented questions, the company blog lists, and the Anki cards.

I read the README and the web crawler solution. I did not open the outside articles it links to.

## Tools that do part of this
- Renovate (finds updates, opens PRs, has schedules and PR limits): https://docs.renovatebot.com
- GitLab agentic breaking change resolution: https://docs.gitlab.com/ee/user/application_security/dependency_scanning/agentic-breaking-change-resolution.html
- JetBrains automated dependency upgrades: https://www.jetbrains.com/help/air/automate-dependency-upgrades.html.md
- Google dependency update agent: https://dev.to/googleai/the-future-of-autonomous-software-maintenance-a-dependency-update-agent-1pk4

## Papers
- LLM Agents for Automated Dependency Upgrades (J.P. Morgan): https://arxiv.org/abs/2510.03480
- Byam, fixing breaking dependency updates: https://arxiv.org/abs/2505.07522

## Benchmarks for evals
- TimeMachine-bench (Python): https://arxiv.org/abs/2601.22597
- FreshBrew (Java): https://arxiv.org/abs/2510.04852
- SWE-Chain (Python): https://arxiv.org/abs/2605.14415

## Tutorials for the first stages
- Real Python, the agentic loop: https://realpython.com/agentic-loop/
- Coding agent from scratch: https://github.com/osama96gh/coding-agent-from-scratch
- Build Your Own Coding Agent (book): https://leanpub.com/build-your-own-coding-agent
