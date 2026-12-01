---
name: vault-lint
description: Run a vault health check interactively (broken links, aging Inbox, plus an instruction-file size and rules-not-stories lint of your CLAUDE.md files) — spawn the dlcOS:vault-hygiene agent in fix mode to find broken WikiLinks (and aging Inbox items / empty sections), repair the safe ones, and report. Use when the user says /dlcOS:vault-lint, "check my vault", "find broken links", "clean up my vault", or after a big reorganization that may have left dangling links. For unattended/scheduled report-only runs use /dlcOS:vault-sweep instead.
---

# /dlcOS:vault-lint — Interactive Vault Health Check

Thin wrapper that spawns the `dlcOS:vault-hygiene` subagent in **fix mode** and surfaces its report.


> **Harness note — how to reach the agent.**
> - **Claude Code:** `Agent` tool with `subagent_type: dlcOS:vault-hygiene` (auto-discovered from the plugin).
> - **Codex:** no named-agent registry, but `spawn_agent` exists. **Check the file is actually there first** (`ls agents/vault-hygiene.md` relative to the plugin dir) — it ships today because Codex copies the whole plugin directory into its cache, not because `.codex-plugin/plugin.json` declares an `agents` key (it has none). That's an undeclared side effect, not a contract; if a future Codex version narrows to manifest-declared copying, the file silently stops shipping. If present, spawn and pass its contents as instructions. If missing, drop straight to the inline rung below rather than erroring.
> - **Neither (or the Codex file check above came up empty):** do the work inline in this session, following `agents/vault-hygiene.md` if you can find a copy of it, or its intent (FIX-mode link repair) if you can't. The agent exists to keep the main context clean, not because the work needs a separate process. Slower and noisier, never wrong.

## Steps

1. **Spawn the agent** *(where subagents exist and, on Codex, the agent file actually exists — see harness note above)*. Use the `Agent` tool with `subagent_type: dlcOS:vault-hygiene`. Tell it explicitly: *"Run in FIX mode. Resolve the vault root from the `dlcOS:vault-root` marker."* In Codex, `spawn_agent` with that file's contents as the task. Without either, run its FIX-mode instructions inline.
2. **Present the report verbatim.** The agent returns a structured markdown report (broken links found/fixed, aging Inbox items, empty sections). Show it.
3. **Walk through anything it flagged for manual review.** For ambiguous broken links (multiple candidate targets) or aging Inbox items, ask the user how to resolve each — the agent deliberately doesn't auto-fix these. Use `AskUserQuestion` (multiSelect where it's a batch) if the harness has it; otherwise a numbered list.
4. **Confirm.** Report how many links were auto-fixed and how many items still need the user's judgment.

## Instruction-file lint (CLAUDE.md size + rules-not-stories)

Run this alongside step 1 (or alone when the user says "why is my CLAUDE.md so big", "audit my CLAUDE.md"). It is deterministic, read-only and needs only Python 3:

```bash
python3 "<plugin dir>/skills/vault-lint/scripts/claude_md_lint.py" --vault "${VAULT_ROOT}" [--global-md ~/.claude/CLAUDE.md] [--memory-index <path>]
```

`VAULT_ROOT` comes from the `dlcOS:vault-root` marker, as in step 1. It ranks CLAUDE.md/AGENTS.md files by size, estimates startup load per launch folder, flags sections that read as dated incident write-ups, dead links and paths, `INFERRED` markers older than 30 days, Session Context blocks over 3 entries, and duplicate lines. Exit 2 means a check crashed: say so, never call it clean.

Present the report. For each flagged write-up section, propose a one- or two-sentence rule to keep in place and a destination file for the story. Edit only what the user approves, and migrate the text before cutting it. The full procedure (approval per file, restore point, loss check) is the Slim pass below. The story-share number runs low: use it to pick files to read, not to size a move.

## Slim pass (opt-in)

Run only when the user asks ("slim my CLAUDE.md", "why is this so big") or when the lint ranks a file as large and the user agrees to look. Never run it as part of the default check. Report first, edit only with approval.

**1. Report.** Take the largest files from the lint (default: the 3 biggest, plus any named in a write-up finding). For each, read it in full, then sort every `## ` section into one class:

- **RULE:** a standing instruction an agent needs before acting here. Keep.
- **REFERENCE:** facts looked up (paths, commands, IDs). Keep.
- **WRITE-UP:** a dated story of how a rule was learned (found, broke, fixed). Propose a move.
- **SESSION-LOG:** session history or changelog. Propose trimming to the newest few entries and moving the rest.
- **STALE:** no longer true. Only with evidence you can quote from disk. No evidence, no STALE.
- **DUPLICATE:** the same rule already in a parent instruction file. Name where.

Check your section byte totals against `wc -c`; if they are off by more than 5%, you did not read the whole file, so say so and do not report a movable total. For each WRITE-UP, write the exact kept text (the rule in at most two sentences, plus a pointer to the destination) and name the destination: the folder's `History.md`, or its `CHANGELOG.md` or `SESSIONS.md` if one exists. Standing rules, gates and open decisions stay in the instruction file even when they sit inside a story: move the story around them. A rule the user never decided keeps or gets an `INFERRED YYYY-MM-DD, unconfirmed` tag.

Where the harness has subagents, the sorting of large files can go to read-only subagents (one to three files each); otherwise do it inline. Label each claim Supported (quote it), Inferred or Unverifiable.

**2. Approve, one file at a time.** Show each file's table, the kept text and the destination, then ask for a clear yes for that file. Use `AskUserQuestion` if the harness has it, otherwise plain chat. One yes covers one file only. No answer means no edit. Personal writing (journals, family notes) is never touched even if its instruction file is flagged.

**3. Restore point.** Before the first edit, confirm one exists, as `/dlcOS:vault-deep-clean` requires:

- Vault is a git repo: the working tree is committed, or you make a checkpoint commit first (with the user's OK).
- No git: confirm a backup finished after the last change to every file you will edit (see the `<!-- dlcOS:backup -->` marker from setup). If you cannot confirm it, apply **only moves** the user approved: text copied to its destination, and no content edits to the instruction file beyond replacing the moved section with its pointer. Say this limit out loud.

Also copy each file to be edited to a scratch location. The loss check needs the original.

**4. Apply: move, never delete.**

- Write the full original section, verbatim, to the destination first (append under a dated heading; create `History.md` if none exists). Re-read the destination to confirm it landed whole.
- Then replace the section in the instruction file with the approved kept text. Use the approved wording as is.
- No text is ever deleted. A line leaves the instruction file only by landing in the destination.

**5. Loss check, every edited file:**

```bash
python3 "<plugin dir>/skills/vault-lint/scripts/claude_md_lint.py" --loss-check <saved original> <edited CLAUDE.md> <destination file> [<more destinations>]
```

It confirms every non-blank line of the saved original appears in the edited file or a destination (whitespace ignored). Exit 1 lists the missing lines: put each back where it belongs, or into the destination, and re-run until it prints OK. Do not report the file done before that.

**6. Re-run the lint** and report startup load before and after. Do not commit; leave that to the user or the end-of-session routine.

### Memory index files

If the vault has a memory index (a `MEMORY.md`-style list of pointers; pass it as `--memory-index`), the slim pass covers it for **dead pointers only**. For each dead pointer the lint reports, propose the corrected path, or removal of the line if the target is truly gone. Apply only approved fixes, under the same restore-point rule. Never move, shorten or delete the content of memory files or their shards, and never name a memory file in a deletion prompt before reading its full text.

## Notes

- The agent only auto-fixes *safe* repairs (unambiguous moved/deleted wikilinks). It never edits planning docs or `Inbox/` drafts.
- If the vault isn't a git repo, the agent still finds broken links but can't diagnose *why* they broke (no move/delete history) — that's expected.
- This is the interactive entry point. The scheduled, write-nothing-but-a-log version is `/dlcOS:vault-sweep`.
