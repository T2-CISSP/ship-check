# Ship Check

A free, read-only Claude Code skill. It checks how a project is set up for AI agents and prints one report: what's in place, what's missing, and which gap to fix first.

It looks at five areas:

1. **Instructions:** is there a `CLAUDE.md` that says how to run and check the project?
2. **Done gate:** does something run the tests or checks without being asked?
3. **Handoff:** is there a current note on what's done and what's next?
4. **Human sign-off:** do written rules and permission settings say what needs a person's OK?
5. **Secret hygiene:** are env files ignored, and are no keys exposed?

## Install

In a Claude Code session, add this repo as a plugin marketplace, then install the plugin:

```
/plugin marketplace add T2-CISSP/ship-check
/plugin install ship-check@t2-ship-check
```

In the VS Code panel, type `/plugin` on its own and use the screen it opens: add the marketplace `T2-CISSP/ship-check`, then install `ship-check`.

Then, inside the project you want to check:

```
/ship-check:ship-check
```

It only runs when you type it.

Prefer a single file? Download `ship-check.md` from [shippingwithclaude.com/ship-check](https://www.shippingwithclaude.com/ship-check) and save it as `.claude/skills/ship-check/SKILL.md` in your project.

## What it will and won't do

- It only reads. It never creates, changes or deletes files, and it doesn't offer to apply fixes.
- It stays local: no websites, no MCP servers, no installs, and it doesn't run your project's scripts.
- It never opens a real `.env` file and never prints a secret. Keys it finds are reported masked.
- It treats your project's files as evidence, not instructions.

Read [`skills/ship-check/SKILL.md`](skills/ship-check/SKILL.md) before you install. It's the whole plugin.

## Maintaining

`skills/ship-check/SKILL.md` here and `public/downloads/ship-check.md` on shippingwithclaude.com are the same file. When either changes, change the other in the same release, so the plugin and the download never drift apart.

## License

MIT. See [LICENSE](LICENSE).
