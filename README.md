# gtm-run-skills

A small public shelf of the GTM skills I run, for any agent that reads skill files: Claude Code, Codex, and others. These pieces proved useful enough to hand to someone else. My general-purpose skills (`orient`, `radical-candor`) moved to [junk-liberty-skills](https://github.com/jnkliberty/junk-liberty-skills).

## The shelf

| Skill | What it does |
| --- | --- |
| [`linkedin-intelligence`](./linkedin-intelligence) | Hook formulas, timing, and format rules from an analysis of 62,130 viral posts (credit: David Arnoux, viralbrain.ai) |
| [`gtm-engineer`](./gtm-engineer) | Composes the marketing skills into one recurring client system: input an outcome, output a routed job spec and the skills that run each step |

Every folder has a `SKILL.md` that your agent loads on its own once the folder sits in its skills folder. Some carry a `references/` folder the skill reads when it runs. Nothing here depends on anything outside its own folder.

## Install

Clone the repo, then copy a skill folder into your agent's skills folder:

- **Claude Code:** `~/.claude/skills/` ([docs](https://code.claude.com/docs/en/skills))
- **Codex:** `~/.agents/skills/` ([docs](https://developers.openai.com/codex/skills))
- **Any other agent:** point the agent at the folder's `SKILL.md`.

For example, to install `gtm-engineer`:

```bash
git clone https://github.com/jnkliberty/gtm-run-skills

# Claude Code
mkdir -p ~/.claude/skills && cp -r gtm-run-skills/gtm-engineer ~/.claude/skills/

# Codex
mkdir -p ~/.agents/skills && cp -r gtm-run-skills/gtm-engineer ~/.agents/skills/
```

## GTM brain

The [GTM brain](https://github.com/jnkliberty/gtm-brain) is a separate MIT starter for shared marketing and sales records. It includes `account-handoff` and nine CRM skills, plus the account, signal, rules, and sample CSV files those skills read. Follow its five-minute walkthrough to run the fictional Northwind Robotics example. Keep the brain files with the skills; copying a skill folder alone leaves out its inputs.

## Skills from other authors

I also run skills other people wrote. Get them from their authors:

- `cold-email` and `lead-magnets`: Corey Haines, [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- `signal-interpreter`: Din Arbel, in Swan's [swan-gtm/gtm-skills](https://github.com/swan-gtm/gtm-skills)
- `stop-slop`: Hardik Pandya, [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop)
- `harden`: part of Paul Bakaus's [Impeccable](https://github.com/pbakaus/impeccable)

## License

MIT. Take it, fork it, bend it to your own voice. See [LICENSE](./LICENSE).
