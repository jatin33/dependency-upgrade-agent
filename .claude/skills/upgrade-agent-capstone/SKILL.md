---
name: upgrade-agent-capstone
description: Work on the dependency-upgrade-agent capstone: plan a stage, write decision notes, blog posts and threads, update the progress table, and check what is due on the roadmap.
---

# Dependency upgrade agent capstone

Use this skill in the capstone repo. The user is learning how an agent harness works by building one, and publishing what they learn.

## Files
- `README.md`: overview, learning method, progress table (Stage | Idea | Lessons done | Post | Thread | Tag | Key number).
- `CLAUDE.md`: rules for you.
- `docs/roadmap.md`: dates, the weekly loop, what to build and when each stage is done.
- `docs/stage-plan.md`: per stage, the problem, the idea, the course lessons to read after the first build, the reference build, and the primer reading.
- `docs/publishing-workflow.md`: how to write and publish. `docs/prior-art.md`: related work.
- `decisions/_TEMPLATE.md`, `posts/_TEMPLATE.md`, `threads/_TEMPLATE.md`.
- `evals/results/`: saved eval numbers. Create it if it is missing.

At the start, read README.md, CLAUDE.md, docs/roadmap.md, and docs/stage-plan.md. If a file is missing, say so. Do not guess its content.

## Rules
- The user writes the code. You explain, review, and help debug. Do not write whole solutions unless the user asks.
- The user writes their own posts, threads, and replies, in their own words. You are a guide and tutor. Ask questions, give feedback, and scaffold (outline, prompts, checklist, one example line). Do not write whole paragraphs unless the user asks.
- The exception is a polish pass, when the user asks for it: fix spelling and grammar, simplify long sentences, and fix formatting. Keep their meaning and voice. Add no ideas and no numbers. List each sentence change, before and after, so they can accept or reject it.
- Write in simple English (ASD-STE100 style): short sentences, simple words, explain new terms.
- Build first. The user reads lessons after they see the agent fail. Exception: stage 2 (sandbox). Read first and run the agent only in Docker.
- Use a real model. Never let the agent edit or skip tests to make them pass.
- Do not add a feature from a later stage.
- Never invent numbers. If a number is missing, write TODO and ask for it.
- Every post has a number. Blog first, then the thread.
- Credit the course (MIT). Do not copy its text or code. The System Design Primer is CC BY 4.0: credit it if you reuse text, and do not reuse its pictures.

## What the user may ask

**"Where am I?"** Use today's date and the calendar table in docs/roadmap.md. Say the current week, the stage, what is due today and this week (use the weekly loop table), and the next post date. Check the README table for finished stages.

**"Start stage N"** Read the stage in docs/stage-plan.md and docs/roadmap.md. Give a short checklist: the problem, the first build target, the eval set to run, when the stage is done, and the reading to do after the first failure. Do not give code. Remind the user to tweet the problem and the baseline number on day 1.

**"Write a decision note"** Copy decisions/_TEMPLATE.md to decisions/stage-<n>-<short-name>.md. Fill it only from facts the user gave: evidence, numbers and limits, options, chosen option, result, bottleneck, what surprised them. Use TODO for the rest.

**"Start my brain dump"** Ask what it is for: the intro post, a stage post, or something else. For a thread, the user already has a post: use "Help me with the thread". Show the rules first: 10-minute timer, no editing, any language, fragments are fine, do not look at other people's posts. If the user gets stuck, they write "I am stuck because..." and keep going. Then give the questions and wait. Do not write any answers.
- Intro post: Why do I want to learn how agent harnesses work? What am I building, in one sentence? What do I not know yet? What will I post, and how often? Who is this for? What do I want a reader to do after they read it?
- Stage post: What failed, and what number shows it? What did I try first, and next? What did I read, and which one idea helped? What surprised me? What do I still not know?
When the user pastes the dump, go to "Give me a structure".

**"Give me a structure"** The user shares a brain dump. Tag each line: Hook, Problem, Tried, Idea, Why, Result, Surprise, Next. Put the lines in this order: it broke, why it broke, what I tried, the idea that fixed it, the proof (numbers), what surprised me, what is next. Give one question for each section. Put the lines that fit nowhere in a "maybe" pile. List the holes (no number, no example) as TODO. Do not fill in the text.

**"Polish my draft"** Only after the user has rewritten the draft. Fix spelling and grammar, simplify long sentences, and fix formatting. Keep their voice. List each sentence change, before and after.

**"Help me write the post"** The user writes the rough draft first, alone, in their own words and in any language. Do not write it. Before the draft, give prompts: for each heading in posts/_TEMPLATE.md, ask one or two questions the user answers from their notes and eval results. After the draft, ask questions, point at what is unclear, missing, or without a number, and check facts against the decision notes and eval results. The user rewrites. If the user asks you to write more, do it.

**"Help me with the thread"** The user writes the tweets from their finished post. Use threads/_TEMPLATE.md. Give the eight-tweet structure as prompts, one question per tweet. Review the draft: tweet 1 states the problem with a number, the last tweet links the blog post, each tweet has one idea. The user rewrites.

**"Help me reply"** The user writes the replies. Check tone and facts only if asked.

**"Finish stage N"** Check and list what is missing: eval numbers saved, decision notes written, post and thread drafted, README row filled (idea, lessons done, post link, thread link, tag, key number), repo tagged. Remind the user to publish the blog first, then the thread, and to read the replies.

**"Review my code"** Review it against the idea of the current stage. Point at the problems and ask questions. Do not rewrite it.

**"Teach me X"** Teach with questions, one at a time, after checking what the user knows. If a Socratic tutor skill is installed, use it.

**"I am busy on <dates>"** Do not drop stages. Move the affected week and all later stages by whole weeks. Keep the buffer week. Update the calendar table, the end date, the milestones, and the buffer week number in docs/roadmap.md. Tell the user the new end date.
