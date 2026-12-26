# Roadmap: build, read, post

This is the full plan in one page. For each stage you do three things: build, read, and post. You build first. You read after you see the agent fail.

- Start: Monday 28 December 2026.
- Core harness ends: Saturday 28 February 2027 (9 weeks, with one personal break week on 25 to 31 January).
- Enhancements come after the core, one idea per stage. Their dates are set after the core eval.
- Time: about 9 hours a week. This is an estimate. If you have less time, stretch each stage. Do not skip the post.
- Lesson lists and exact course paths: `docs/stage-plan.md`.
- How to write the posts: `docs/publishing-workflow.md`.

## Why build first

- You see the failure first. Then the lesson has a purpose.
- You read only what your failure needs.
- Your posts tell a true story: it broke, then I learned why.
- The course example becomes a test. You compare it with yours.

**One exception:** stage 2 (sandbox). Read first. The agent runs install scripts and shell commands. A mistake can harm your computer. Run the agent only in Docker from the first run.

## The loop for a 2-week stage

**Week A: build and find the failure**

| Day | Do |
|---|---|
| Mon to Wed | Build a rough version with a real model. Run the eval set. Save the baseline numbers and the failing logs. |
| Day 1 | Tweet the problem and your baseline number. |
| Thu, Fri | Read the lessons your failure needs. For hard ideas, use the Socratic tutor. |
| Sat, Sun | Improve your version. Write decision notes (`decisions/`). |

**Week B: measure, compare, write**

| Day | Do |
|---|---|
| Mon, Tue | Fix what still breaks. Run the eval set again. Save the new numbers. |
| Wed | Read the course reference build. Run it. Compare it with yours. |
| Thu | Write a rough draft of the blog post yourself, alone. Then get feedback and rewrite (`posts/_TEMPLATE.md`). |
| Fri | Write the thread yourself (`threads/_TEMPLATE.md`). Read both once more. |
| Sat | Publish the blog post first. Then post the thread with the link. |
| Sun | Read replies. Update the README table. Plan the next stage. |

## The loop for a 1-week stage

| Day | Do |
|---|---|
| Mon, Tue | Build a rough version. Run the eval set. Find the failure. |
| Wed | Read the lessons your failure needs. |
| Thu | Improve. Measure again. Compare with the reference build if there is one. |
| Fri | Write the post and the thread yourself. Get feedback. |
| Sat | Publish the blog post first. Then post the thread. |
| Sun | Read replies. Update the README table. |

Keep the same publish day and time each time. Readers then know when to look.

## Calendar

### Core harness (weeks 1 to 9)

| Weeks | Dates | Stage | Post (Saturday) |
|---|---|---|---|
| 1 | 28 Dec - 3 Jan | Setup and Python basics | Intro post, 2 Jan |
| 2 | 4 - 10 Jan | Stage 0: eval set and baseline | 9 Jan |
| 3-4 | 11 - 24 Jan | Stage 1: agent loop and tools | 23 Jan |
| 5 | 25 - 31 Jan | Personal break. No project work. | none |
| 6 | 1 - 7 Feb | Stage 2: sandbox and permissions (read first) | 6 Feb |
| 7-8 | 8 - 21 Feb | Stage 3: context and memory | 20 Feb |
| 9 | 22 - 28 Feb | Core eval and demo | 27 Feb |

### Enhancements (after 28 February)

Dates are set after the core eval. Do them in this order. Each one adds one idea and gets one post.

| Order | Stage | Length |
|---|---|---|
| 1 | Memory across runs | 1 week |
| 2 | Stage 1b: package discovery | 1 week |
| 3 | Stage 4: subagents | 1 week |
| 4 | Stage 5: durable execution | 2 weeks |
| 5 | Stage 6: Renovate trigger and run limits | 1 week |
| 6 | Stage 7: hooks and rules | 1 week |
| 7 | Stage 8: self-extending tools | 1 week |
| 8 | Stage 9: time-travel debugger | 2 weeks |
| 9 | Final eval and wrap-up | 1 week |

Stages 1, 3, 5, and 9 are hard. They get 2 weeks. The others get 1 week.

On 26 December 2026 the plan was split into a core harness and enhancements, so there is something solid to show, explain, and demo after 9 weeks. See `decisions/stage-setup-core-and-enhancements.md`.

**Milestones**
- End of week 9 (28 February): the core harness works (stages 0 to 3), you have measured it, and you can demo it.
- After that: each enhancement works and has its own number. You can stop after any enhancement and still have a complete story.

## Week 1: setup

- Put this folder in a new git repo. Put the course next to it in `../course`.
- Install Python 3.10 or newer. Make a virtual environment.
- Get a model API key. Set a monthly cost cap.
- Install Docker.
- Install the Socratic tutor. Read its SKILL.md first.
- Read the 5 setup lessons (about 4 hours). See "Before stage 0" in `docs/stage-plan.md`.
- Make accounts for your blog and for Twitter.
- Write and publish the intro post: what you build, why, and the plan. Keep it short. Write the rough draft yourself first. See "Write the draft yourself" in `docs/publishing-workflow.md`.

## Infrastructure

Fixed now:
- Python 3.10 or newer, in a virtual environment.
- A git repo. The agent opens PRs on GitHub.
- A real model API, with a monthly cost cap. The key stays in an environment variable.
- Docker for the sandbox, from stage 2.
- An event log of every model call and tool call, from stage 1.
- A blog and Twitter.

Decide in the stage. Write a decision note each time:
- Stage 1: raw model API or an agent framework.
- Stage 2: Docker, gVisor, or an allow-list of commands.
- Stage 5: where checkpoints and the job queue are stored. A suggestion: one SQLite file. Move to a real queue only if the eval shows you need it.
- Stage 6: what starts the agent: a CI job, a webhook, or a scheduled poll. Also cron, GitHub Actions, or a job queue.
- Hosting: your own computer until stage 6.

## Stages: what you do and when you are done

### Core harness

**Stage 0: eval set and baseline (1 week)**
- Build: pick 5 to 10 repos with known upgrades. Write a script that scores a run. Run a no-agent baseline.
- Done when: you have a table of pass rate, cost, and steps for the baseline.
- Post: why you build the test before the agent.

**Stage 1: agent loop and tools (2 weeks)**
- Build: a loop with 3 tools (read file, edit file, run tests). Log every model call and tool call to an event log.
- Done when: the agent upgrades one named package in one repo, and you have its score on the eval set.
- Post: the loop, and where a real model breaks what the course example hides.

**Stage 2: sandbox and permissions (1 week, read first)**
- Read first: the safety lessons in the stage plan.
- Build: run the agent in Docker. Add allow, deny, and ask rules.
- Done when: a bad install script or a dangerous command is stopped, and you can show it.
- Post: what can go wrong when an agent runs install scripts.

**Stage 3: context and memory (2 weeks)**
- Build: let the agent run 50 steps. Watch the context fill up. Then trim test logs, summarize old steps, and keep a notes file. Try each option on its own.
- Memory: the notes file is the agent's memory inside one run. For example, it writes down the test command that works, so it does not search for it again.
- Done when: you can compare token count at step 30 before and after, and the pass rate does not drop.
- Post: three ways to shrink context, and which one won.

**Core eval and demo (1 week)**
- Build: run versions 0 to 3 on the same repos. Make one results table. Record a short demo of one run.
- Done when: you know which stage helped most and which helped least, and you can show one run from start to PR.
- Post: the results table, the demo, and what you learned about building a harness.

### Enhancements

**Enhancement: memory across runs (1 week)**
- Build: keep the notes file between runs. The agent reads it at the start of the next run.
- Done when: a second run on the same repo takes fewer steps than the first, and you can show the note that helped.
- Post: what the agent should remember, and what it should forget.

**Stage 1b: package discovery (1 week)**
- Build: a plain tool that reads the manifest, finds old packages, sorts them by patch, minor, and major, and makes a work list.
- Share (1 to 2 hours): publish the tool so others can try it. Make a command-line tool and a web page where a person pastes a file. Add a fun "roast" output. It uses no model and never runs install scripts, so it costs nothing and is safe.
- Be honest about it: it is not a better Dependabot or Renovate. They already list old packages and open PRs. Your real story is the agent that fixes failed PRs.
- Done when: the agent makes a correct work list for every repo in the eval set, and others can try the tool.
- Post: why discovery is a tool and not a job for the model. Link the tool.

**Stage 4: subagents (1 week)**
- Build: one child agent per package, each with its own context and budget.
- Done when: you have time and cost for 40 packages with one agent and with children.
- Post: when children help and when they do not.

**Stage 5: durable execution (2 weeks)**
- Build: kill a long run. See what you lose. Then add checkpoints, a job queue, and resume.
- Done when: you stop a run at package 31, resume it, lose no work, and open no duplicate PR.
- Post: how to survive a crash.

**Stage 6: Renovate trigger and run limits (1 week)**
- Verified: Renovate stops updating a branch when someone else pushes a new commit to it (https://docs.renovatebot.com/updating-rebasing/). Push a new commit. Do not amend Renovate's commit.
- Build: start the agent when a Renovate PR fails its tests. Add a cost budget, one lock per PR, no duplicate runs, back-off, and a circuit breaker.
- Done when: duplicate triggers do not cause duplicate runs, and the limits stop a run that costs too much.
- Share: let others run the agent. Package it as a GitHub Action or a command-line tool. The user brings their own model key and their own repo. You host nothing. Also post clips and one saved sample run (the event log and the PR). Do not run a hosted service for strangers in this project. Every run costs model money, and install scripts from strangers' repos would run on your server.
- Post: why you did not rebuild Renovate.

**Stage 7: hooks and rules (1 week)**
- Build: rules in a YAML file, checked before and after each tool call.
- Done when: a rule blocks a hand edit of a lockfile, and you can count how often it fires.
- Post: rules in the prompt versus rules in code.

**Stage 8: self-extending tools (1 week)**
- Build: the agent writes a tool (for example a codemod), tests it in the sandbox, and registers it.
- Done when: one upgrade that failed before now passes with an agent-written tool.
- Post: what went wrong when the agent wrote its own tools.

**Stage 9: time-travel debugger (2 weeks)**
- Build: record every step. Rewind to step N. Start a new run from there. The course does not cover this. Design it yourself.
- Done when: you rewind a failed run, fork it, and compare the two results.
- Post: log replay versus state snapshots.

**Final eval and wrap-up (1 week)**
- Build: run the final agent on the eval set, alone and behind Renovate.
- Done when: you have the final table, and you can say what each stage added.
- Post: the full story, the numbers, and what you would do differently.

## Extra reading: the System Design Primer

The primer teaches how systems handle queues, caches, and load: https://github.com/donnemartin/system-design-primer. It fits in the normal reading slot ("Read the lessons your failure needs"). It adds about 1 hour of reading in total. The dates do not change.

| Stage | Primer reading | Time |
|---|---|---|
| 0 | Four steps to design a system: step 1 (constraints) and back-of-the-envelope | 5 min |
| 1 | Latency vs throughput, HTTP verbs (idempotent), RPC, availability "in sequence" | 10 min |
| 3 | Cache: when to update the cache (optional) | 6 min |
| 4 | Asynchronism, application layer | 5 min |
| 5 | Consistency, CAP, fail-over, queues, web crawler solution | 15 min |
| 6 | Back pressure, plus one outside article on rate limiters | 5 min + article |
| Core eval and final | Step 4 (find the bottleneck), latency numbers | 5 min |

Two ways to go deeper:
- Use its four steps in every decision note. The decision template has two new parts for this: "Numbers and limits" and "Bottleneck".
- Open one outside article that the primer links for the section you read. Pick one per stage. I did not open these articles.

The primer is weak on idempotency, retries, rate limits, and circuit breakers. For those, use the course lessons in stages 5 and 6.

## If you fall behind

- Drop the primer reading first.
- Never skip the post. Make the build smaller instead.
- The core has no buffer week. If a core stage runs late, move the core eval one week. The enhancements wait.
- If you miss a Saturday, publish on the next Saturday. Do not rush a bad post.
- Skip the optional projects.
- You can stop after the core, or after any enhancement, and still have a complete story.

## Rules that keep this honest

- You write the code. The coding agent explains and reviews.
- You write your own posts, threads, and replies. The coding agent asks questions and gives feedback.
- Use a real model. Do not use the course's fake policy.
- Never let the agent edit or skip tests to pass them.
- Put a number in every post. A post without a number is an opinion.
- Credit the course. Do not copy its text or code.
