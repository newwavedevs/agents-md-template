# AGENTS.md template

A short template for an `AGENTS.md` (or `CLAUDE.md`) file: the file AI coding agents read before they change your code. The same file gets a new engineer productive faster, because it answers the questions they would otherwise ask in their first week.

Copy [`AGENTS.md`](AGENTS.md) to the root of your repository and fill in the blanks.

If the repository already has a CLAUDE.md, Claude Code reads that file by default instead of AGENTS.md. Add the line @AGENTS.md to your CLAUDE.md so Claude Code reads this file too.

## What goes in it

1. **Project overview.** What the product does, which services it talks to and where each part's code lives.
2. **Build and test commands.** The exact commands, including any seeded database or environment variables the tests need.
3. **Code conventions.** Where business logic goes, naming and what a pull request needs before review.
4. **What not to touch.** Each prohibition paired with what to do instead (payments, migrations, authorization).
5. **Where to start reading.** How the code is organized and which files to read first.

## Three rules that make it work

- **Pair every "don't" with a "do".** In Augment Code's tests on its own codebase, files with 15 or more "don'ts" and no "dos" made the agent explore too much, stay cautious and do less work.
- **Keep the main file short.** In the same tests, files of 100 to 150 lines performed best. Put module details in AGENTS.md files inside those modules.
- **Update it in the same pull request as the code.** A stale file misleads agents and people alike.

The reasoning and sources are in [A codebase documented for AI agents onboards the next engineer in days](https://newwavedevs.com/blog/codebase-documented-for-ai-agents-onboarding/).

Related: [AI code review checklist](https://github.com/newwavedevs/ai-code-review-checklist), [remote developer interview questions](https://github.com/newwavedevs/remote-developer-interview-questions).

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use and adapt it freely. If you share it or a modified version, keep the "Template from" line at the top of AGENTS.md: it credits New Wave Devs and links back here.

Maintained by [New Wave Devs](https://newwavedevs.com/), an IT staff augmentation company that places vetted senior engineers in product teams.
