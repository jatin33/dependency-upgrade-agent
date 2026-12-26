# Where do models stop and tools start? I'm building a harness to find out

In a [post](https://x.com/_svs_/status/2131757345549975618), svs says: "build a harness, blog about it". The post claims that "when the harness penny drops, when you see it for what it is, you will never look at software the same again. the 'just use claude' crowd is wrong". That made me curious enough to build my own.

My understanding is that a harness is basically a model plus memory, a sandbox, tools, and more.

So I have decided to build an agent that automates package upgrades and the changes or breakages that come with them. I chose this because, by default, Renovate and Dependabot only bump version numbers. For example, when you upgrade [Next.js from 12 to 14](https://nextjs.org/docs/app/guides/upgrading/codemods), a person still has to fix the Link and Image code, or find the right codemod.

I know Copilot can fix that code for you, but it can't teach me how harnesses work.

I don't know yet how efficient or accurate my agent will be, what it will cost in tokens, or how far it can go before a human has to step in.

The plan has two parts:
- The core harness: 4 stages over about 9 weeks, until the end of February. The agent loop and tools, a sandbox, and context and memory, measured on a test set.
- Enhancements after that, like starting the agent when a Renovate PR fails.

Each stage gets its own post, with a measured number. You can follow the progress in the [README](https://github.com/jatin33/dependency-upgrade-agent#progress).

I plan to post every week or two, on Saturday, about my progress and what I learn.

To start: developers and engineers, what's the worst package upgrade you or your agent got wrong?
