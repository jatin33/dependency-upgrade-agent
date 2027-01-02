# Dependency Upgrade Agent (capstone project)

> **This project has moved.** I now build a folder assistant instead: https://github.com/jatin33/folder-assistant-harness. It uses the same harness parts and is easier to test and demo. This repo stays as a record of the first plan.

An agent that upgrades the packages in a repo, fixes the code that breaks, and opens a pull request (PR).

This is a capstone project. The goal is to learn how an agent harness works by building one. A harness is the system around a language model. It runs the loop, calls tools, manages context, and enforces safety rules.

- Language: Python 3.10 or newer.
- Learning: build first, then read. Use the course [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch). Read only the lessons your failures need. Up to 47 hours of reading in total, plus about 12 hours of reference builds. Exception: read first for stage 2 (sandbox).
- Lesson names in these docs were checked against course commit `354f8e74` (2026-12-23). Check again if the course changes.
- Each stage starts with a failure you can measure. Each stage adds one idea to fix it. Each stage gets one blog post and one thread.

## Two parts
- Core harness (stages 0 to 3, done by 28 February 2027): the agent loop, tools, sandbox, context and memory, measured on an eval set.
- Enhancements (after the core): memory across runs, package discovery, subagents, durable execution, then the Renovate trigger, rules, self-written tools, and a time-travel debugger. From the Renovate stage, the agent starts when a Renovate PR fails its tests.

## Learning method
- Build a rough version first. Then read the lessons your failure needs.
- For hard ideas, use a Socratic tutor after your first build. One option is Jane Street's `socratic-tutor` skill: https://github.com/janestreet/agent_skills
- Install: `npx skills add https://github.com/janestreet/agent_skills --skill socratic-tutor`. Read its SKILL.md before you install it. A skill is a set of instructions for the agent.
- Pass the tutor's final assessment before you improve your version.
- While you build, you write the code. The coding agent explains, reviews, and helps you debug. See `CLAUDE.md`.
- Use the tutor for the hard ideas (context compaction, durable execution, idempotency). Just read the easy lessons.
- Extra reading: the [System Design Primer](https://github.com/donnemartin/system-design-primer), for stages 0, 1, 3, 4, 5, 6, and 10. About 1 hour of reading in total. See `docs/stage-plan.md` and `docs/prior-art.md`.
- Keep your skill map and the questions you got wrong. Use them in the "What I learned from the lessons" part of each post.

## Docs
- `CLAUDE.md` - rules for the coding agent
- `.claude/skills/upgrade-agent-capstone/SKILL.md` - a skill for Claude Code. It helps with stages, decision notes, posts, threads, and the progress table
- `docs/roadmap.md` - the full plan: build, read, post, with dates
- `docs/stage-plan.md` - the stages, with the lessons to read after your first build
- `docs/publishing-workflow.md` - how to write while you build
- `docs/prior-art.md` - the course's related work, tools, papers, benchmarks
- `decisions/_TEMPLATE.md` - one note per decision
- `posts/_TEMPLATE.md` - blog post
- `threads/_TEMPLATE.md` - Twitter thread

## Progress

| Stage | Idea | Lessons done | Post | Thread | Tag | Key number |
|---|---|---|---|---|---|---|
| **Core** | | | | | | |
| 0 | Eval set and baseline | | | | | |
| 1 | Agent loop and tools | | | | | |
| 2 | Sandbox and permissions | | | | | |
| 3 | Context and memory | | | | | |
| Core eval | Results table and demo | | | | | |
| **Enhancements** | | | | | | |
| M | Memory across runs | | | | | |
| 1b | Package discovery | | | | | |
| 4 | Subagents | | | | | |
| 5 | Durable execution | | | | | |
| 6 | Renovate trigger and run limits | | | | | |
| 7 | Hooks and rules | | | | | |
| 8 | Self-extending tools | | | | | |
| 9 | Time-travel debugger | | | | | |
| 10 | Final eval | | | | | |
