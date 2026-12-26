# Research: Renovate, Dependabot, and AI agents that fix upgrade PRs

Date: 26 December 2026. Depth: thorough (12 searches, 15 pages read).
Goal: find what this agent adds, so the posts make no false claims.

## Summary

Renovate and Dependabot find new versions and open PRs. On their own, they do not change your code to fit a new version. When a PR breaks the tests, a person must fix it.

But in 2026 GitHub closed much of that gap. Since March 2026, anyone with a paid Copilot plan can write `@copilot Fix the failing tests` on any PR, including a Renovate or Dependabot PR. Since April 2026, a Dependabot **security alert** can be assigned to Copilot, Claude, or Codex. The agent opens a draft PR and tries to fix the test failures.

So "no tool fixes broken upgrades" is **false**. What is still true: nothing does this automatically for routine (non-security) version updates without your own wiring, and no off-the-shelf option is open, self-hosted, and model-agnostic. Research also shows the task is hard: published success rates range from 23% to 92%, depending on the method and on what the model is given to read.

The honest value of this project is **learning how a harness works, in public, with numbers**. It is not "a tool no one else has built".

## Key findings

1. **Rule-based bots stop at the version bump.** Renovate can run commands after an upgrade (`postUpgradeTasks`, for example a codemod), but these are "blocked by default for security reasons", and an admin must allow each command. [Renovate docs](https://docs.renovatebot.com/configuration-options/)
2. **When a Renovate PR fails, a human takes over.** With automerge on, Renovate waits for tests. If they fail, it adds reviewers. [Renovate automerge](https://docs.renovatebot.com/key-concepts/automerge/)
3. **Both bots hand the branch over when someone pushes a fix.** Renovate: "If you push a new commit to a Renovate branch ... Renovate stops all updates of that branch." [Renovate rebasing](https://docs.renovatebot.com/updating-rebasing/). Dependabot stops rebasing once extra commits are pushed, unless the commit message has `[dependabot skip]`. [GitHub docs](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/manage-your-dependency-security/manage-dependabot-prs)
4. **Copilot can fix any PR on request (March 2026).** "You can now mention `@copilot` in pull requests ... Fix failing GitHub Actions workflows." Paid Copilot plans only. PRs from forks are not supported. [GitHub changelog](https://blog.github.com/changelog/2026-03-24-ask-copilot-to-make-changes-to-any-pull-request/)
5. **Dependabot security alerts can go to an AI agent (April 2026).** The agent will "attempt to resolve any test failures introduced by the update". It needs GitHub Code Security and a Copilot plan with coding agent access. It is only on github.com. [GitHub changelog](https://blog.github.com/changelog/2026-04-07-dependabot-alerts-are-now-assignable-to-ai-agents-for-remediation/)
6. **The button is for security alerts, not routine updates.** "For everything else, from all Renovate PRs to non-security majors, you have to wire up the agent yourself." [Upstash, Dec 2026](https://upstash.com/kb/renovate-vs-dependabot). Note: Upstash sells a docs-lookup product (Context7). The limits it lists match GitHub's own changelog.
7. **Renovate warns about risky versions but does not fix them.** Merge Confidence "finds and flags undeclared breaking releases", using age, adoption, and test-pass data from its users. [Renovate docs](https://docs.renovatebot.com/merge-confidence/)
8. **Codemods cover part of the work.** Next.js ships official codemods per version (13.0: `new-link`, `next-image-to-legacy-image`; 14.0: `next-og-import`, `metadata-to-viewport-export`). [Next.js codemods](https://nextjs.org/docs/app/guides/upgrading/codemods). Codemod.com says of its App Router migration: "Not every transformation can be fully automated." [Codemod blog](https://codemod.com/blog/dream-migration)
9. **The task is hard, and context matters a lot.**
   - Java study: an agentic approach reached "up to 23%" full test-suite success, against "up to 19%" for zero-shot prompting. [ACM, 2025](https://dl.acm.org/doi/10.1145/3729366)
   - JavaScript study (BDUpdater): on 13 libraries and 84 clients, success went "from 26.9% in the knowledge-free setting ... to 92.3%" when given fine-grained breaking-change records. Average cost was $0.05 per client. [ACM](https://dl.acm.org/doi/10.1145/3808116)
10. **Other tools exist for other ecosystems.** OpenRewrite and Moderne run recipes that upgrade dependencies "along with any code changes the new version needs" (mostly Java). [Moderne](https://moderne.ai/blog/manage-your-software-dependencies-or-they-will-manage-you). Amazon Q Developer upgrades Java versions and dependencies. [AWS docs](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/code-transformation.html)

## What this means for the claims in the intro post

| Claim | Verdict | Safe wording (idea, not final text) |
|---|---|---|
| "Renovate and Dependabot only bump versions" | Mostly true. False without "by default" | "By default, they change versions, not your code" |
| "No tool fixes the code after an upgrade" | **False** | Copilot `@copilot` on any PR; agents on Dependabot security alerts |
| "Next 12 → 14 needs folder-level changes" | **Not verified, and likely too strong** | The folder change (Pages Router → App Router) is optional, as far as I know. Not checked in this research. Some 13/14 changes do need code edits (see the codemods) |
| "My agent adds value over the bots" | True for the learning goal. Unproven as a product | Say what you will measure: pass rate, cost, steps |

## Where this project can still add something

These are gaps. Each one is a question to test, not a fact to claim.

- **Automatic trigger on routine updates.** GitHub's button is for security alerts. `@copilot` needs a person to ask. Stage 6 starts the agent when a Renovate PR fails, with no human step. (Others can wire this up too, as the Upstash post shows.)
- **Open and model-agnostic.** It runs on your own machine or CI, with your own model key. Copilot needs a paid plan, and the security feature also needs GitHub Code Security.
- **Measured in public.** The eval set and the numbers per stage are the content. GitHub says "AI-generated fixes are not always correct" but publishes no pass rate in these pages.
- **Release notes as context.** The JS study suggests that reading breaking-change records improves results a lot. That idea is already in "ideas for later". (See `decisions/stage-setup-scope-release-notes-dependabot.md`.)

## Contrarian views and risks

- **"Just use Copilot."** For a team that already pays for Copilot, `@copilot Fix the failing tests` may be enough. The project's answer is learning, not replacing it. This matches the svs post: "the 'just use claude' crowd is wrong", because you understand it only when you build one.
- **Agents can cheat.** An agent can make tests pass by changing or deleting them. GitHub says to "always review the pull request". This project's rule: the agent never edits or skips tests.
- **Low success rates.** 23% in the Java study. Expect a low baseline in stage 0, and say so in public.
- **Sources with a sales interest.** Upstash (Context7), Codemod.com, and Moderne all sell products. The facts used here are cross-checked against GitHub and Renovate docs where possible.

## Open questions

- Does the Next 12 → 14 upgrade force any folder changes, or is the App Router fully optional? Check the Next.js 13 and 14 upgrade guides.
- Has anyone published a pass rate for `@copilot` on failed dependency PRs?
- Can a GitHub Action trigger `@copilot` automatically on a failed Renovate PR? If yes, how is stage 6 different?
- What is the status of [dependabot-core issue #12981](https://github.com/dependabot/dependabot-core/issues/12981)? Not checked.
- Mend's paid Renovate plans: do they add any code-fix feature? Not checked.

## Sources

- https://docs.renovatebot.com/configuration-options/: `postUpgradeTasks`, blocked by default
- https://docs.renovatebot.com/key-concepts/automerge/: automerge waits for tests, adds reviewers on failure
- https://docs.renovatebot.com/updating-rebasing/: Renovate stops updating an edited branch
- https://docs.renovatebot.com/merge-confidence/: Merge Confidence badges
- https://github.com/renovatebot/renovate/blob/803f47b4fed083003121c88ca72f49a50d93f40d/docs/development/creating-editing-renovate-presets.md: replacement presets avoid behaviour changes
- https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/manage-your-dependency-security/manage-dependabot-prs: Dependabot stops rebasing after extra commits, and after 30 days
- https://blog.github.com/changelog/2026-03-24-ask-copilot-to-make-changes-to-any-pull-request/: `@copilot` on any PR
- https://blog.github.com/changelog/2026-04-07-dependabot-alerts-are-now-assignable-to-ai-agents-for-remediation/: assign security alerts to AI agents
- https://upstash.com/kb/renovate-vs-dependabot: comparison, and the limits of the alert button (vendor source)
- https://nextjs.org/docs/app/guides/upgrading/codemods: official Next.js codemods
- https://codemod.com/blog/dream-migration: App Router migration is not fully automated (vendor source)
- https://dl.acm.org/doi/10.1145/3729366: Java study, 23% agentic and 19% zero-shot
- https://dl.acm.org/doi/10.1145/3808116: JavaScript study (BDUpdater), 26.9% to 92.3%
- https://arxiv.org/abs/2505.07522: Byam, LLMs fixing breaking updates (abstract only)
- https://moderne.ai/blog/manage-your-software-dependencies-or-they-will-manage-you: OpenRewrite and Moderne recipes (vendor source)
- https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/code-transformation.html: Amazon Q Java upgrades

## Rerun inputs

workflow: firecrawl-deep-research
topic: what Renovate, Dependabot, and AI coding agents do with failed dependency-upgrade PRs, and where a self-built upgrade agent adds value
depth: thorough
output: markdown
