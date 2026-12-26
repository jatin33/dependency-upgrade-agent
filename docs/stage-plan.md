# Stage plan

Each stage starts with a failure you can measure. Each stage adds one idea to fix it.

- Language: Python 3.10 or newer.
- Stages 0 to 5: the agent runs alone. You give it a repo and a task.
- From stage 6: Renovate finds updates and opens PRs. The agent starts when a Renovate PR fails its tests and pushes fixes.

## How to use the course

Course: https://github.com/rohitg00/ai-engineering-from-scratch
All lesson names below were checked against the real repo (commit `354f8e74`, 2026-12-23). A lesson is a folder under `phases/`. The text is in `docs/en.md` inside the folder.

- **Build first.** Build a rough version of the stage with a real model. Run the eval set. Find the failure.
- **Read after your first build:** read these lessons after you see the failure. Read the ones the failure needs. You can skip a lesson if your build did not need it.
- **Reference build:** a lesson in Phase 19 that builds the same part of a harness. Do not read it before you build. After your own version works, read it and run it. Compare it with yours. The reference lessons use a simple fake policy and no real model. Your version uses a real model.
- **Gap:** the course has no lesson for this. Study it yourself.
- Study time is the lesson time from the lesson headers. It does not include building.
- **Primer (optional):** the System Design Primer helps you think about queues, retries, and load: https://github.com/donnemartin/system-design-primer. Each stage below has a "Primer" line when it helps. Read it in the same reading slot, after your first build. All the primer lines together are about 1 hour of text. The primer is weak on idempotency, retries, rate limits, and circuit breakers. For those, use the course lessons. See `docs/prior-art.md`.
- **Exception:** stage 2 (sandbox). Read first. A mistake can harm your computer. Run the agent only in Docker.
- **Tutor:** for the hard ideas, use a Socratic tutor after your first build (see README, "Learning method"). Pass its final assessment before you improve your version.

Total: up to 47 hours of reading plus about 12 hours of reference builds. You will read less, because you read only what your failures need.

### Skip list (not needed to build this project)
- Phases 1 to 10 and 12: math, ML, deep learning, vision, NLP, speech, transformers, generative AI, RL, LLMs from scratch, multimodal. Read them later, in a weekly background slot, if you want more depth.
- Phase 13 lessons 32 to 45: reverse engineering.
- Phase 13 MCP lessons (06 to 19, 23, 28 to 31): skip unless you decide to use MCP.
- Phases 17 (except lesson 25 if you want it), 18, and the other Phase 19 capstones.

## Before stage 0: Python and setup (about 4 hours)
- Read first (setup):
  - `00-setup-and-tooling/01-dev-environment`
  - `00-setup-and-tooling/02-git-and-collaboration`
  - `00-setup-and-tooling/04-apis-and-keys`
  - `00-setup-and-tooling/06-python-environments`
  - `00-setup-and-tooling/13-python-for-ai-engineering`
- Do: set up the Python environment, git, a model API key, and a monthly cost cap.

## Stage 0: Eval set and baseline (about 3 hours)
- Problem: you cannot say if a change helps without a test set.
- Idea: 5 to 10 repos with known upgrades. Sources: TimeMachine-bench (Python), FreshBrew (Java), or your own.
- Measure: pass rate, token cost, steps. Also run a no-agent baseline.
- Read after your first build:
  - `11-llm-engineering/10-evaluation`
  - `14-agent-engineering/19-benchmarks-swebench-gaia`
  - `14-agent-engineering/30-eval-driven-agent-development`
- Reference build: `19-capstone-projects/27-eval-harness-fixture-tasks` (fixture tasks, pass@1, pass@k, latency, cost).
- Primer (about 5 minutes): "How to approach a system design interview question", step 1 (use cases, constraints, assumptions) and back-of-the-envelope calculations. Use step 1 to set the size of the eval set and the cost budget.

## Stage 1: Agent loop and tools (about 5 hours)
- Problem: upgrade one named package in one repo.
- Idea: the agent loop. Tools: read file, edit file, run tests.
- Compare: raw model API vs an agent framework.
- Read after your first build:
  - `13-tools-and-protocols/01-the-tool-interface`
  - `13-tools-and-protocols/02-function-calling-deep-dive`
  - `13-tools-and-protocols/05-tool-schema-design`
  - `14-agent-engineering/01-the-agent-loop`
  - `14-agent-engineering/06-tool-use-and-function-calling`
- Reference build (about 4.5 hours):
  - `19-capstone-projects/20-agent-harness-loop-contract`
  - `19-capstone-projects/21-tool-registry-schema-validation`
  - `19-capstone-projects/23-function-call-dispatcher` (timeouts, retries, idempotency keys)
- Note: write the event log from day one. Stages 5, 9, and 10 depend on it.
- Primer (about 10 minutes): latency vs throughput; performance vs scalability; the HTTP verbs table (look at the "Idempotent" column); RPC (remote calls are slower and less reliable than local calls, and a tool call is a remote call); availability in numbers, the "in sequence" part.
  - Use the in-sequence idea for a number in your post. If each step works 95% of the time, 20 steps in a row work about 36% of the time (0.95 to the power of 20). This assumes the steps are independent. Measure your own per-step rate.

## Stage 1b: Package discovery (about 1 hour)
- Problem: the agent should find the packages to update by itself.
- Idea: a plain tool. Read the manifest, run the ecosystem command (npm outdated, pip list --outdated), sort by patch, minor, or major, fetch release notes, make a work list.
- Compare: model reads the manifest vs ecosystem command vs registry API vs Renovate's local scan.
- Read after your first build: `13-tools-and-protocols/04-structured-output`
- Gap: package managers, semver, registries, release notes. The course has no lesson on these. It also never mentions Renovate or Dependabot.

## Stage 2: Sandbox and permissions (about 5 hours)
- Problem: install scripts and shell commands can do harm.
- Idea: run in a container. Rules for allow, deny, and ask.
- Compare: Docker vs gVisor vs command allow-list.
- Read first (safety: do this before you run anything):
  - `13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust`
  - `15-autonomous-systems/10-claude-code-permission-modes`
  - `14-agent-engineering/27-prompt-injection-defense`
  - `00-setup-and-tooling/07-docker-for-ai` (skip the GPU parts)
- Reference build (about 3 hours):
  - `19-capstone-projects/25-verification-gates-observation-budget`
  - `19-capstone-projects/26-sandbox-runner-denylist`
- Warning: the reference sandbox is a denylist and a path jail inside one process. It is not a container. You still need Docker for real isolation.

## Stage 3: Context compaction (about 6 hours)
- Problem: test logs fill the context by step 30.
- Idea: trim logs, summarize old steps, keep notes in a file.
- Compare: truncate vs summarize vs notes file.
- Read after your first build:
  - `11-llm-engineering/05-context-engineering`
  - `11-llm-engineering/15-prompt-caching`
  - `14-agent-engineering/07-memory-virtual-context-memgpt`
  - `14-agent-engineering/08-memory-blocks-sleep-time-compute`
  - `14-agent-engineering/34-repo-memory-and-state`
- Primer (optional, about 6 minutes): the Cache section, mainly "When to update the cache" (cache-aside, write-through, write-behind, refresh-ahead) and "Caching at the object level". Use it to think about your notes file and your summaries. This is an analogy only. Prompt caching in the course is a different thing.

## Stage 4: Subagents (about 5 hours)
- Problem: 40 packages in one context is slow and messy.
- Idea: one child agent per package, with its own context and budget. It returns a short result.
- Compare: one agent vs parallel children vs sequential children.
- Read after your first build:
  - `14-agent-engineering/17-claude-agent-sdk` (subagents, hooks, session store)
  - `14-agent-engineering/45-delegate-with-isolation`
  - `16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern`
  - `14-agent-engineering/28-orchestration-patterns`
- Primer (about 5 minutes): Asynchronism (message queues and task queues) and the Application layer (workers, and small services that do one job). Use them to decide how the parent agent hands work to the child agents.

## Stage 5: Durable execution (about 5 hours)
- Problem: a crash at package 31 loses hours of work.
- Idea: checkpoints, a job queue, resume.
- Compare: file checkpoints vs database vs workflow engine.
- Read after your first build:
  - `14-agent-engineering/13-langgraph-stateful-graphs`
  - `15-autonomous-systems/12-durable-execution` (checkpoint, retry, and replay from an event log)
  - `15-autonomous-systems/16-checkpoints-rollback`
  - `16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints`
  - `14-agent-engineering/40-multi-session-handoff`
- Primer (about 15 minutes): consistency patterns; CAP; availability patterns (in fail-over, a heartbeat tells the standby that the active server is alive, like a lease); Asynchronism again. The primer says Amazon SQS can deliver a message twice and Redis as a broker can lose messages. This is why you need idempotency keys. The primer does not teach them, so use the course lessons. Then read the web crawler solution (`solutions/system_design/web_crawler`). It is a job queue with duplicate detection and a re-crawl time.
- Optional project: `projects/durable-agent-jobs` (Go, about 8 hours).
- Warning: Phase 19 lessons 47 and 80 are about checkpoints for model training. They are not about agents. Do not use them.

## Stage 6: Renovate trigger and run limits (about 4 hours)
- Problem: failed Renovate PRs need a human. Agent runs can overlap, repeat, and cost too much.
- Idea: start the agent when a Renovate PR fails in CI. Add a cost budget, one lock per PR, no duplicate runs, back-off, and a circuit breaker. Do not rebuild Renovate's schedules and PR limits.
- Compare: CI job vs webhook vs scheduled poll. Plain cron vs GitHub Actions vs job queue.
- Check first: does Renovate stop updating a branch that someone else edited?
- Read after your first build:
  - `14-agent-engineering/29-production-runtimes` (queue, event, and cron runtimes)
  - `15-autonomous-systems/13-cost-governors`
  - `15-autonomous-systems/14-kill-switches-canaries`
  - `15-autonomous-systems/15-propose-then-commit` (idempotency keys)
- Read: `19-capstone-projects/09-code-migration-agent`. It sets hard limits for each repo (30 minutes, $8, 20 turns) and builds a failure taxonomy. Good model for your limits.
- Optional project: `projects/agent-budget-planner` (Python).
- Gap: Renovate, the GitHub PR API, and CI triggers.
- Primer (about 5 minutes, plus one outside article): the Back pressure paragraph in Asynchronism. It says to limit the queue size. When the queue is full, tell the client to retry later, with exponential backoff. Then read the article on API rate limiters linked in the Appendix table ("Design an API rate limiter"). I did not open that article. The primer has no circuit breaker and no idempotency lesson, so use the course lessons for those.

## Stage 7: Hooks and rules (about 3 hours)
- Problem: team policies are ignored (no hand edits to lockfiles, lint after every edit).
- Idea: rules in a YAML file, checked before and after each tool call.
- Compare: rules in the prompt vs rules in code.
- Read after your first build:
  - `14-agent-engineering/33-instructions-as-executable-constraints`
  - `14-agent-engineering/36-scope-contracts`
  - `14-agent-engineering/38-verification-gates`
- Reference build: `19-capstone-projects/20-agent-harness-loop-contract`. It defines ten hook points: before_plan, after_plan, before_tool_call, after_tool_call, before_step, after_step, on_error, on_pause, on_budget_exceeded, on_complete.

## Stage 8: Self-extending tools (about 3 hours)
- Problem: some upgrades need a custom tool, such as a codemod.
- Idea: the agent writes the tool, tests it in the sandbox, and registers it.
- Compare: fixed tools vs agent-written tools.
- Read after your first build:
  - `14-agent-engineering/10-skill-libraries-voyager`
  - `13-tools-and-protocols/22-skills-and-agent-sdks`

## Stage 9: Time-travel debugger (about 3 hours)
- Problem: the build broke at step 80 and you do not know why.
- Idea: record every step. Rewind to step 60. Start a new run from there.
- Compare: log replay vs full state snapshots.
- Read after your first build:
  - `13-tools-and-protocols/20-opentelemetry-genai`
  - `14-agent-engineering/23-otel-genai-conventions`
  - `14-agent-engineering/24-agent-observability-platforms`
- Reference build: `19-capstone-projects/28-observability-otel-traces` (spans in JSON Lines).
- Covered: `15-autonomous-systems/12-durable-execution` teaches replay from a durable event log.
- Gap: rewinding to a step and forking a new run is not in the course. Design it yourself.
- Optional project: `projects/agent-trace-debugger` (TypeScript).

## Stage 10: Eval arena (about 1 hour)
- Problem: you do not know which stages helped.
- Idea: run all versions on the same repos. Score each one. Run the final eval alone and behind Renovate.
- Read after your first build: `14-agent-engineering/26-failure-modes-agentic`
- Reference build: `19-capstone-projects/27-eval-harness-fixture-tasks`.
- Optional: the eval framework track, `19-capstone-projects/70-task-spec-format` to `75-end-to-end-eval-runner`.
- Primer (about 5 minutes): step 4, "Scale the design" (find the bottleneck, talk about the trade-offs), and the latency numbers in the Appendix. Use them for the part of your final post that says what limits the agent.

## Stages with no primer reading
Stages 1b, 2, 7, 8, and 9 have none. The primer's security section is a stub, so use the course for stage 2.
