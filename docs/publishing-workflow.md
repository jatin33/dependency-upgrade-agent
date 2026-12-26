# Publishing workflow

Write while you build. Do not write after.

## Loop for each stage
1. Build first. Make a rough version with a real model. Run it on the eval set. Save the failing log and the baseline number.
2. Read after the failure. Do the lessons listed under "Read after your first build" that the failure needs. Keep evidence for each lesson: the command, the exit code, and the output. For hard ideas, use a Socratic tutor (see README) and keep your skill map and wrong answers for the post.
3. Improve your version. Write a decision note (`decisions/_TEMPLATE.md`) each time you choose between options. Re-run the eval. Tag the repo.
4. Read the reference build if the stage has one. Run it. Compare it with yours. Note the differences.
5. Exception: stage 2 (sandbox). Read first, then build.
6. Write a rough draft of the post yourself, alone, in your own words (`posts/_TEMPLATE.md`). See "Write the draft yourself" below.
7. Write the thread yourself, from your post (`threads/_TEMPLATE.md`).
8. Publish the blog first. Then post the thread with a link.
9. Fill in the row in the README table.
10. Read the replies. Save useful pushback for the next stage.

## Write the draft yourself

You write. The coding agent is your guide and tutor. It gives you a structure, asks questions, and gives feedback. It writes your ideas for you only if you ask. At the end, it can fix spelling, formatting, and long sentences.

| Step | You | The coding agent |
|---|---|---|
| 1. Brain dump | Write it. 10 minutes, with a timer. Own words, any language. Do not edit. | Nothing. |
| 2. Structure | Share the dump. Choose the order. | Gives a structure for your dump: sections, and one question for each. It does not fill in the text. |
| 3. Rough draft | Answer each question in 2 to 4 sentences. Bad sentences are fine. Mark holes with TODO. | Nothing. |
| 4. Feedback | Share the draft. | Asks questions. Points at what is unclear or has no number. Checks your facts against your notes. |
| 5. Rewrite | Rewrite. Read it aloud. Cut what does not help. | Nothing. |
| 6. Polish | Ask for it when the rewrite is done. | Fixes spelling and grammar. Simplifies long sentences. Fixes formatting. Lists every change. |

**Step 1: rules for the brain dump**
- 10-minute timer. No editing. Any language. Fragments are fine.
- Do not look at other people's posts first.
- If you get stuck, write "I am stuck because..." and keep going.

**Step 1: brain dump questions for the intro post**
- Why do I want to learn how agent harnesses work?
- What am I building, in one sentence?
- What do I not know yet?
- What will I post, and how often?
- Who is this for?
- What do I want a reader to do after they read it?

**Step 1: brain dump questions for a stage post**
- What failed? What number shows it?
- What did I try first? What did I try next?
- What did I read, and which one idea helped?
- What surprised me?
- What do I still not know?

**Step 2: how the structure is made**
1. Tag each line of your dump: Hook (the failure and the number), Problem, Tried, Idea, Why, Result, Surprise, Next. Lines that fit no tag go in a "maybe" pile.
2. Put the tagged lines in this order: it broke, why it broke, what I tried, the idea that fixed it, the proof (numbers), what surprised me, what is next.
3. Each section gets one question for you to answer.
4. Holes (no number, no example) go on a TODO list.

**Rules for writing that is easy to follow**
- One idea in each paragraph. 2 to 4 sentences.
- The first sentence gives the answer. The rest explains it.
- Give a real example or a number before an abstract word.
- Explain each new term the first time you use it.
- Use short words and short sentences. If a sentence has two "and" words, split it.
- Read it aloud. Where you stumble, rewrite.

**Step 6: what polish means**
- The agent fixes spelling and grammar, simplifies long sentences, and fixes formatting (headings, lists, tables).
- It keeps your meaning and your voice. It adds no new ideas and no new numbers.
- It lists each sentence change as before and after. You accept or reject each one.

**Threads.** Write tweet 1 (the problem and the number) and the last tweet (the link) first. Then fill the middle. One idea in each tweet. Ask for a polish at the end.

**Replies.** Write them yourself. Ask for a check only if you are unsure about tone or facts.

If you draft in another language, that is fine. Write your meaning first. Then write the English yourself, and ask for feedback on it.

## Credit the course
- The course is MIT licensed. Check `LICENSE` in the repo if you reuse any code.
- Name the lessons that helped you. Link to the course.
- Do not copy the course text or code into your posts. Write in your own words.
- The System Design Primer is CC BY 4.0. If you reuse its text, credit "Donne Martin, System Design Primer, CC BY 4.0" and link to it. Do not reuse its pictures. Many of them come from other authors. Draw your own.
- Say how your work is different from the course reference builds. See `docs/prior-art.md`.

## Where to publish
- Blog: Hashnode, publication "Jatin's Dev Journal" (https://jatinpanjwanispeaks.hashnode.dev). Chosen 26 Dec 2026. Drafts are pasted in by hand (the API needs a Pro plan).
- Twitter: one thread per stage.
- Publish an intro post first. It lists all the stages. Every later post links to it.

## Cadence
One post every one to two weeks. Hard stages take two weeks. The others take one week. See `docs/roadmap.md`.
