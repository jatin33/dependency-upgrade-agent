# Rules for this project

This is a learning project. I want to learn how an agent harness works by building one.

## How to work with me
- I write the code. You explain, review, and help me debug. Do not write whole solutions unless I ask.
- When I ask to learn a topic, teach with questions. Ask one question at a time. Check what I know first. Do not lecture.
- Read README.md and docs/stage-plan.md first. Work on one stage at a time.
- Do not add a feature from a later stage.

## The course
- The course is in ../course (https://github.com/rohitg00/ai-engineering-from-scratch).
- I build first. I read the lessons after I see my agent fail.
- After my version works, I read the course reference build and run it. Then I compare it with mine.
- Exception: stage 2 (sandbox). I read first. Run the agent only in Docker.
- My version uses a real model, not a fake policy.

## Project rules
- Language: Python 3.10 or newer.
- Log every model call and tool call to an event log from stage 1.
- Never let the agent edit or skip tests to make them pass.
- Before I change behavior, run the eval and save the result in evals/results/.
- When we choose between options, write a note in decisions/ with decisions/_TEMPLATE.md.
- Keep secrets (API keys) out of the repo. Use environment variables.

## Writing
- Use simple English in docs and in your answers. Short sentences. Explain any new term.
- I write my own drafts of posts, threads, and replies, in my own words. Do not write them for me unless I ask.
- When I share a draft, ask me questions first. Point at what is unclear, missing, or not backed by a number. Say what to fix. I do the rewrite.
- After my brain dump, give me a structure: sections in a good order, and one question for each. Do not fill in the text. See docs/publishing-workflow.md.
- You may give an outline, questions to answer, a checklist, or one example line. Do not write whole paragraphs for me.
- When I ask for a polish, fix spelling and grammar, simplify long sentences, and fix formatting. Keep my meaning and my voice. Add no ideas and no numbers. List every sentence you changed, before and after.
- Check my facts against my notes and eval results. Do not add numbers I did not measure.
