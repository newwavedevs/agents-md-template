# AGENTS.md

<!-- Template from https://github.com/newwavedevs/agents-md-template
     Keep this file short (aim for 100 to 150 lines). Put module details in
     AGENTS.md files next to the code they describe. Update this file in the
     same pull request as the code it describes. -->

## Project overview

- What the product does, in two sentences: ______
- Services it talks to: ______ (what each one is for)
- Where the code lives:
  - `______/` — ______
  - `______/` — ______

## Build and test

Run these exactly as written:

```
# install
______
# run the app locally
______
# run the tests (needs: ______ seeded database / env vars)
______
```

## Code conventions

- Business logic goes in ______, not in ______.
- Naming: ______.
- A pull request needs before review: passing CI, one change only, ______.

## What not to touch, and what to do instead

Every rule says what to do instead.

- **Payments:** do not change payment behaviour directly. Put the change behind a feature flag and add a test on the old path.
- **Migrations:** never edit a migration that has already run. Add a new migration and flag it in the pull request.
- **Authorization:** do not change access rules on your own. Route the change to ______ (owner) and explain the reasoning in the pull request description.
- ______: ______ → instead ______.

## Where to start reading

1. `______` — entry point
2. `______` — core domain model
3. `______` — how requests flow through the system
