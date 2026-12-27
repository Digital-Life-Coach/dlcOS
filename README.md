# dlcOS — The Digital Life Coach OS

Claude Code plugin marketplace for [MacCog](https://maccog.com) AI Coaching clients. The code is public so clients can install it; the license limits use to active clients.

This repository ships an opinionated set of Claude Code skills **and subagents** that give clients a working AI-augmented workflow on day one — file-based GTD, plan handoff between sessions, weekly review, a setup wizard that walks through onboarding, and a small fleet of agents for drafting, vault search, web research, and vault health.

## Who this is for

This marketplace is built for active MacCog AI Coaching clients. If you're a client, see `docs/client-quickstart.md` to get started.

If you're not a client and you've stumbled across this repo, that's fine — there's nothing sensitive here, but the skills are tailored to a specific coaching relationship and workflow. They won't be useful in isolation.

## What's inside

All skills are namespaced under `/dlcOS:` — type `/dlcOS:` and tab-complete to see them all grouped together.

| Skill | What it does |
|---|---|
| `/dlcOS:setup` | One-time setup wizard. Run this first. |
| `/dlcOS:save-plan` | Park an in-progress plan for a future session to critique and execute. |
| `/dlcOS:resume-plan` | Pick up a plan saved by `/dlcOS:save-plan`. Critiques first, then executes. |
| `/dlcOS:end` | End-of-session ritual. Summarizes, routes durable knowledge, surfaces Office Hours. |
| `/dlcOS:weekly-review` | Friday GTD review. Tasks, projects, someday, optional Google Calendar. |
| `/dlcOS:monthly-review` | Monthly memory maintenance. Synthesizes themes, audits memory for staleness and drift. |
| `/dlcOS:morning-brief` | Interactive setup for a per-client daily brief. |
| `/dlcOS:draft` | Draft an email, post, or proposal in your voice (spawns the `drafter` agent), then pick where it goes. |
| `/dlcOS:vault-lint` | Interactively check your vault for broken links and fix the safe ones (spawns `vault-hygiene`). Also flags bloated `CLAUDE.md`/`AGENTS.md` files and, on request, slims them without losing a line. |
| `/dlcOS:vault-sweep` | Unattended vault health sweep — detects and logs, fixes nothing. Good for a schedule. |
| `/dlcOS:vault-deep-clean` | Twice-a-year clean-out. Audits config, CLAUDE.md/AGENTS.md drift, memory, and stale files; moves dead files to your archive folder, never deletes. Coach-run, report-only by default. |
| `/dlcOS:careful` | Safety mode for risky work. Warns before commands that permanently delete or discard work; you decide each time. |
| `/dlcOS:cross-review` | Second opinion before "done": a different AI reviews your change or plan read-only, then every finding is checked before you see it. |
| `/dlcOS:promote-lessons` | Approve lessons your learning agents propose, so they get smarter over time. |
| `/dlcOS:setup-email` | *(add-on)* Let Claude read your inbox. Saves drafts into Drafts on Fastmail (easy) or Gmail (needs your own Google Cloud project); read-only on Microsoft 365. Never sends. |
| `/dlcOS:dashboard-setup` | *(add-on)* Install your own dashboard web app on your own machine (macOS or Linux). Coach-run. |
| `/dlcOS:setup-librarian-index` | *(add-on)* Provision a local semantic-search index so `librarian` finds by meaning, not just keywords. |
| `/dlcOS:memory-harden` | *(add-on)* Move Claude's hidden local memory file into your vault where you can see it. |

Coming later: `/dlcOS:inbox-triage` for inbox-zero workflow.

## Agents

Subagents are specialists an agent can hand a focused task to. In Claude Code they auto-discover under scoped names; in Codex the same instructions are handed to a `spawn_agent` subagent (see the note under **Install**). Each resolves your vault path automatically. In Claude Code, invoke one with `@dlcOS:<name>`, ask in plain language ("use webscout to research X"), or let a skill spawn it.

| Agent | What it does |
|---|---|
| `dlcOS:librarian` | Curated search over your vault — returns a synthesized answer with citations, not raw file dumps. Keyword-based out of the box; upgrades to semantic search with the `setup-librarian-index` add-on. |
| `dlcOS:drafter` | Writes prose in *your* voice (emails, posts, proposals), driven by `Wiki/Knowledge/voice.md`. Returns a draft; never sends. Usually reached via `/dlcOS:draft`. |
| `dlcOS:webscout` | Open-web research — pulls primary sources first, returns a cited brief with a confidence rating. |
| `dlcOS:vault-hygiene` | Vault health — finds broken WikiLinks and repairs the safe ones. Reached via `/dlcOS:vault-lint` (fix) or `/dlcOS:vault-sweep` (report). |

`librarian` and `drafter` **learn across sessions**: they propose small lessons at the end of a run that you approve with `/dlcOS:promote-lessons`, stored in a private `~/.claude/agents/<name>-learned.md` companion file they read on every future run.

## Install

**The vault is the product; the model is switchable.** dlcOS ships packaging for two harnesses off the same `skills/` directory. Install whichever you actually use — or both, against one vault.

**Claude Code:**
```
/plugin marketplace add Digital-Life-Coach/dlcOS
/plugin install dlcOS@dlcOS
/reload-plugins
```

**Codex:**
```
codex plugin marketplace add https://github.com/Digital-Life-Coach/dlcOS
codex plugin add dlcOS@dlcOS
```

Then run `/dlcOS:setup` to scaffold your AI workspace. Setup writes both `CLAUDE.md` and `AGENTS.md`, so either agent arrives knowing the same things about you.

**One difference worth knowing:** both harnesses have subagents, but only Claude Code has a *named agent registry* — the four agents below auto-discover there as `dlcOS:<name>`. Codex spawns anonymous subagents instead (`spawn_agent`), so the skills that use agents pass the agent file's instructions as the task. The agent markdown ships in both plugin caches, so nothing is lost; you just name the work instead of naming the worker.

## Updates

`/dlcOS:end` checks for plugin updates at session close and prints a one-line nudge if a newer version is available.

Claude Code: `/plugin update`. Codex: `codex plugin marketplace upgrade` then `codex plugin add dlcOS@dlcOS`.

## Support

- Docs: `docs/client-quickstart.md`, `docs/skills-reference.md`, `docs/troubleshooting.md`
- Office Hours: see your Office Hours calendar (publicly readable iCal feed configured during setup)
- Direct: text Justin at the number from your onboarding session

## License

MacCog client use only. See `LICENSE`.
