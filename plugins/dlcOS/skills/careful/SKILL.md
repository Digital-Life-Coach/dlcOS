---
name: careful
description: >-
  Safety guardrails for destructive commands. Warns before the AI deletes folders
  (rm -rf), force-pushes, discards uncommitted work (git reset --hard, git checkout .),
  wipes database tables (DROP, TRUNCATE) or prunes Docker. You decide each time:
  proceed or cancel. Use when the user says "/dlcOS:careful", "be careful", "safety
  mode", "careful mode" or "prod mode", or when working on a live site, a shared
  system or anything hard to undo.
allowed-tools:
  - Bash
  - Read
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "bash ${CLAUDE_SKILL_DIR}/bin/check-careful.sh"
          statusMessage: "Checking for destructive commands..."
---

# /dlcOS:careful: a safety check before risky commands

Careful mode adds a pause before the AI runs a command that could permanently destroy work. It does not block anything. It warns, tells you what the command would do, and you decide.

## How to turn it on

Say "/dlcOS:careful" or "be careful". It stays on for the current conversation only. To turn it off, end the conversation or start a new one. Turn it on again whenever you are working on something live, shared, or hard to undo.

## What it watches for

| Command | What it does | Why it matters |
|---|---|---|
| `rm -rf`, `rm -r` | Deletes a folder and everything in it | No trash can; it is gone |
| `git push --force` or `-f` | Overwrites the shared copy of your project | Teammates can lose work |
| `git reset --hard` | Throws away all unsaved changes | Work since your last save is lost |
| `git checkout .`, `git restore .` | Throws away all unsaved changes | Same loss, different command |
| `DROP TABLE`, `DROP DATABASE` | Deletes database tables | Data loss |
| `TRUNCATE` | Empties a database table | Data loss |
| `docker system prune`, `docker rm -f` | Removes containers and images | Can stop running services |
| `kubectl delete` | Removes live server resources | Can take a service down |

## What it allows without asking

Deleting rebuildable folders is safe, so these pass without a warning:
`node_modules`, `.next`, `dist`, `__pycache__`, `.cache`, `build`, `.turbo`, `coverage`.

## What you will see

When a command matches, the AI stops and shows a message that starts with `[careful]`, such as "Destructive: recursive delete (rm -r). This permanently removes files." Read it, then choose to proceed or cancel. If you are unsure, cancel and ask the AI what the command would remove.

## Claude Code

Claude Code enforces this with a hook. The hook runs `bin/check-careful.sh` (in this skill's folder) before every Bash command, and Claude Code asks you to confirm any match. This is real enforcement: the AI cannot skip it.

## Codex

Codex has no equivalent command hook here, so on Codex this skill works as an instruction, not as enforcement. When careful mode is on, the AI must follow these rules:

1. Before running any command that matches the table above, and is not one of the safe folders, stop.
2. Tell you in plain words what the command would do and what could be lost.
3. Run it only after you say yes in the chat. A yes covers that one command, not later ones.

Because this depends on the AI following instructions, treat it as a strong reminder rather than a guarantee. For work you cannot afford to lose, keep a backup or commit your changes first.

## Credits

The check script is adapted from the gstack project by Garry Tan (MIT License). See `LICENSE-gstack`.
