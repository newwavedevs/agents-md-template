# AGENTS.md template

A short template for an `AGENTS.md` (or `CLAUDE.md`) file: the file AI coding agents read before they change your code. The same file gets a new engineer productive faster, because it answers the questions they would otherwise ask in their first week.

Copy [`AGENTS.md`](AGENTS.md) to the root of your repository and fill in the blanks.

## What goes in it

1. **Project overview.** What the product does, which services it talks to and where each part's code lives.
2. **Build and test commands.** The exact commands, including any seeded database or environment variables the tests need.
3. **Code conventions.** Where business logic goes, naming and what a pull request needs before review.
4. **What not to touch.** Each prohibition paired with what to do instead (payments, migrations, authorization).
5. **Where to start reading.** How the code is organized and which files to read first.

## Three rules that make it work

- **Pair every "don't" with a "do".** A list of prohibitions with no alternatives makes agents explore more and do less.
- **Keep the main file short.** Aim for 100 to 150 lines at the root; put module details in `AGENTS.md` files inside those modules.
- **Update it in the same pull request as the code.** A stale file misleads agents and people alike.

The reasoning and sources are in [A codebase documented for AI agents onboards the next engineer in days](https://newwavedevs.com/blog/codebase-documented-for-ai-agents-onboarding/).

Related: [AI code review checklist](https://github.com/newwavedevs/ai-code-review-checklist), [remote developer interview questions](https://github.com/newwavedevs/remote-developer-interview-questions).

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use and adapt it freely; a link back is appreciated.

Maintained by [New Wave Devs](https://newwavedevs.com/), an IT staff augmentation company that places vetted senior engineers in product teams.
