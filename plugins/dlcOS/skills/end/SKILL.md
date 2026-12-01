---
name: end
description: End-of-session wrap-up for dlcOS clients — summarize the session, route durable context to the right home (Tier 1/2/3), check off completed tasks, write daily note, compact conversation, optional git commit. Closes with a low-noise setup-checklist + weekly/monthly review due-date nudge, an Office Hours nudge, and a plugin update check. Use when the user says "we're done", "wrap up the session", "end", or invokes /dlcOS:end. Run /dlcOS:save-plan FIRST if there's unfinished work to hand off to a future session. Pairs with /dlcOS:save-plan and /dlcOS:resume-plan.
---

# end — Session Close Ritual

*Invoke as `/dlcOS:end`*

Run this at the end of every Claude Code session. It captures what happened, updates the right files, and hands off cleanly to the next session. Designed to be fast (~30 seconds) and safe to run from any dlcOS vault.

---

## Step 0 — Resolve VAULT_ROOT

Walk up from the current working directory to find the nearest **`CLAUDE.md` or `AGENTS.md`** (both carry the same dlcOS markers; a Codex-driven vault may only auto-load `AGENTS.md`, so check both and use whichever has the marker). Grep it for the line:

```
<!-- dlcOS:vault-root --> /absolute/path/to/vault
```

That path is `${VAULT_ROOT}` for the rest of this skill. If the line is missing, stop and tell the user:

> "I can't find the dlcOS vault-root marker. Add this line to your project CLAUDE.md (replace the path with your vault's absolute path):
> `<!-- dlcOS:vault-root --> /absolute/path/to/your/vault`
> Then re-run /dlcOS:end."

---

## Step 1: Generate Session Summary

Run `date '+%Y-%m-%d %H:%M'` first and take every date and time in this skill from its output: the `Updated:` stamp, the daily note's filename, the Session Context links. Don't guess the date from the conversation; a session can run past midnight.

Ask yourself:

> "Summarize this session. What decisions did we make? What's still unresolved? What context would a fresh conversation need to continue where we left off?"

Structure the answer as:

```markdown
## Session Context
*Updated: YYYY-MM-DD HH:MM*

**What changed:**
- [bullet list of actions taken]

**Decisions made:**
- [bullet list of decisions and their rationale]

**Still open:**
- [bullet list of unresolved items]

**Handoff context:**
[1-2 sentences a fresh session would need to pick up where this left off]
```

---

## Step 2: Route Session Context (do NOT dump into CLAUDE.md)

CLAUDE.md is auto-loaded into every future session's opening context. Session summaries dumped here are the #1 source of context bloat. Route by tier:

### Tier 1 — Durable context → promote into the right home (REQUIRED)

Scan the summary from Step 1. For each item that is a **permanent rule, architecture decision, resolved gotcha, or confirmed convention**, you MUST promote it now — this step is not optional:

- Cross-project knowledge (API quirks, tool behavior, workflow rules) → `${VAULT_ROOT}/Wiki/Knowledge/<topic>.md` (update existing page or create one)
- Project-specific architecture / rules → the relevant section of that project's CLAUDE.md **body** (not Session Context)
- New preferences about how Claude should work → save as a memory (feedback type) if the system supports it

"Durable" means: a future session would need this and it won't be obvious from reading the files.

**Re-read before you write.** Another session may have changed the same `CLAUDE.md` or Wiki page since you last read it. Read the file again right before each write, and edit the part you mean to change; never write back a copy you loaded earlier in the session.

**A lesson goes in as a rule, not a story.** In a `CLAUDE.md`, write at most two sentences plus a pointer. The dated account (what broke, how it was found) goes to today's daily note.

Before moving to Step 3, explicitly answer: "Did this session produce any durable knowledge? If yes, where did I write it?" If the answer is "no durable knowledge this session," state that — don't skip the question.

### Tier 2 — Episodic detail → Dailies only

Everything else from the summary (what-changed bullets, exploratory decisions, handoff prose) belongs in `${VAULT_ROOT}/Reference/Dailies/YYYY-MM-DD.md` — written in Step 5. Dailies are NOT auto-loaded, so they can be as detailed as needed.

### Tier 3 — Still-open items → route out of CLAUDE.md

- Actionable → `${VAULT_ROOT}/Action/TASKS.md` (with priority tag)
- Blocked on external reply → inline, never a standalone file. Active project → `@waiting` task in `${VAULT_ROOT}/Action/TASKS.md` under that project's section. No project home → bullet in a `## Waiting On` section at the bottom of `${VAULT_ROOT}/Action/TASKS.md`.
- Idea, not yet actionable → `${VAULT_ROOT}/Action/IDEAS.md` or `${VAULT_ROOT}/Inbox/ideas.md`

Never leave a growing "Still open" bullet list inside CLAUDE.md.

### The Session Context block in CLAUDE.md

After routing above, the CLAUDE.md `## Session Context` section is **only a rolling pointer list**, max 3 entries, newest first:

```markdown
## Session Context

Recent sessions (see daily for full detail):
- [2026-04-17](Reference/Dailies/2026-04-17.md) — one-line hook
- [2026-04-16](Reference/Dailies/2026-04-16.md) — one-line hook
- [2026-04-15](Reference/Dailies/2026-04-15.md) — one-line hook
```

**Hard rules:**
- Max 3 links. When adding today's, drop the oldest.
- Each line ≤120 chars. The hook is a tight phrase, not a summary.
- No "What changed / Decisions / Still open" subsections here — those live in the daily.
- If multiple projects were touched, write the pointer into EACH project's CLAUDE.md, each pointing to the same daily.

---

## Step 3: Check Off Completed Tasks

Review what was accomplished this session. If any tasks in `${VAULT_ROOT}/Action/TASKS.md` were completed during this session, mark them `[x]`.

**Important:** Only check off tasks that THIS session actually completed. Do not scan for previously-checked tasks or archive anything — archiving is handled by the daily brief.

### Pending Plans check

Read the `## Pending Plans` section in CLAUDE.md. If any entry is older than 14 days (compare the saved date in the entry's note against today), flag it to the user:

> "Heads up: `<slug>` was saved on `<date>` and hasn't been resumed. Run `/dlcOS:resume-plan` or let me know if it should be abandoned."

Do NOT remove entries here — only `/dlcOS:resume-plan` removes them on successful completion. This is a visibility check only.

**Refresh the summary of any plan this session worked on.** For each plan file in `${VAULT_ROOT}/Reference/Plans/` that this session changed or advanced, rewrite its frontmatter `summary:` line in the format `/dlcOS:save-plan` defines (goal, `Last (date): what happened`, `Next: the next step and who it waits on`). Insert the line after `status:` if it's missing.

### Unsaved / partial plan check

Two cases trigger `/dlcOS:save-plan` before continuing:

1. **Unsaved plan** — this session produced a multi-step approach that was proposed but never executed, and it is NOT already in `## Pending Plans`.
2. **Partially enacted plan** — execution started but didn't finish. Reconstruct the plan from Step 1's "Still open" bullets + what was actually completed, mark done-vs-remaining explicitly, and hand to `/dlcOS:save-plan` so the next session can resume with full context.

Skip only if the session was pure execution that fully completed, or pure exploration with no plan-shaped artifact left behind.

---

## Step 3b: Sweep Read Articles (vault only)

Only run if the current working directory is inside `${VAULT_ROOT}`.

Scan `${VAULT_ROOT}/Inbox/Reading List/*.md` for any file whose frontmatter has `Status: Read` (case-insensitive). For each match:

1. Move it to `${VAULT_ROOT}/Wiki/Articles/`
2. If a file with the same name already exists, append `-<YYYYMMDD>` to the incoming filename (then `-2`, `-3` if that exists too)
3. Log the moves in a single bullet under the daily note's session block (e.g. `**Read sweep:** 3 articles → Wiki/Articles/`)

**Never move a file onto an existing one.** A plain `mv` silently replaces the file already there, and a vault without git has no way back. Every move in any dlcOS skill checks the destination first and uses `mv -n` as a second guard.

```bash
VAULT_ROOT="<resolved above>"
DEST="${VAULT_ROOT}/Wiki/Articles"
mkdir -p "$DEST"
for f in "${VAULT_ROOT}/Inbox/Reading List"/*.md; do
  [ -f "$f" ] || continue
  awk '/^---$/{n++; next} n==1 && tolower($0) ~ /^status:[[:space:]]*read[[:space:]]*$/ {found=1} END{exit !found}' "$f" || continue
  name=$(basename "$f" .md); target="$DEST/$name.md"
  [ -e "$target" ] && target="$DEST/$name-$(date +%Y%m%d).md"
  i=2; while [ -e "$target" ]; do target="$DEST/$name-$(date +%Y%m%d)-$i.md"; i=$((i+1)); done
  mv -n "$f" "$target"
  [ -e "$f" ] && echo "⚠ not moved (destination appeared): $f"
done
```

If no files match, say nothing — silent success.

---

## Step 4: Append to Daily Note

Append a session block to `${VAULT_ROOT}/Reference/Dailies/YYYY-MM-DD.md` (create the file if it doesn't exist for today).

Use this format:

```markdown
---

## Session: [project or topic name]

**What changed:**
- [same bullets from Step 1]

**Decisions made:**
- [same bullets from Step 1]

**Files modified:**
- [list key files changed]
```

**Append, don't overwrite.** Multiple sessions will each add their own block to the same daily note. Use `---` as a separator between session blocks. Open the file in append mode (`>>` in shell, `"a"` in Python), never write mode, and test whether it exists inside the same command that writes: another session's `/dlcOS:end` can create it a minute after you last looked. A "create the file" step that writes the whole file wipes out that session's block.

---

## Step 4b: Choice Check (lite)

List the choices you made on the user's behalf this session where their instruction was silent: a default you picked, a file you chose to edit, a reading of an ambiguous request, something you skipped. Leave out choices the user made or confirmed.

For each one, ask: would the user be surprised or unhappy to find out later? Flag a choice if it touched **money, outgoing mail or messages, someone else's records, an outside service or account, or anything that deletes or overwrites**, or if a wrong guess would be costly to undo.

Append to the daily note's session block:

```markdown
**Choices I made for you:**
- [choice] (why) [⚠ worth a look]
```

Keep it to the five most important. Then tell the user only about the flagged ones, one line each, and ask whether any should change. If none are flagged, say nothing in chat; the list in the daily note is enough. This step changes nothing; it only reports.

---

## Step 5: Compact Conversation

After completing all file writes, tell the user:

> "All session data saved. Run `/compact` now if you're continuing this session."

Do NOT attempt to run `/compact` yourself — it's a CLI command that only the user can invoke. This step is a **reminder**, not an action.

---

## Step 6: Git Commit + Worktree Merge-Back

Two cases. Both run from any cwd inside a git repo; skip silently if not in one — and "silently" means **don't narrate it to the user at all.** Not every dlcOS client's vault is a git repo (plenty aren't); a running commentary like "checking for a git repo... not one, skipping the commit" is confusing, unrequested detail to someone who's never heard of git and didn't ask. Check `git rev-parse --git-dir` first; if it fails, move straight to Step 6b with zero mention of git in this session's reply. Only speak up if a commit actually happens (or a real merge conflict needs the user's attention) — mundane version-control plumbing on a vault where it never came up isn't a visible session-close item.

```bash
GIT_DIR=$(git rev-parse --git-dir 2>/dev/null) || exit 0
COMMON_DIR=$(git rev-parse --git-common-dir 2>/dev/null)
REPO_ROOT=$(git rev-parse --show-toplevel)

# Worktree iff per-worktree git dir differs from the common dir
IN_WORKTREE=0
[ "$(cd "$GIT_DIR" && pwd)" != "$(cd "$COMMON_DIR" && pwd)" ] && IN_WORKTREE=1
```

### Case A — main checkout (`IN_WORKTREE=0`)

Commit only what this session wrote. Concurrent sessions can write to the same main; if `git status` shows files this session didn't touch, **stage only the files this session wrote** (the daily note, CLAUDE.md updates, anything Step 2 routed). Do not blanket `git add -A` when other sessions may be mid-flight.

If you can't tell whether a changed file is yours, leave it out. Claiming another session's half-finished work is worse than leaving one of yours for the next commit.

```bash
# Stage the specific paths this session wrote (substitute the actual list)
git add Reference/Dailies/YYYY-MM-DD.md path/to/CLAUDE.md ...

# Closed-plan guard: a plan already in Reference/Plans/completed/ must never
# come back at the top level, where it would read as live work again.
for f in $(git diff --cached --name-only --diff-filter=AM -- 'Reference/Plans/*.md'); do
  b=$(basename "$f")
  [ "$f" = "Reference/Plans/$b" ] && [ -f "$REPO_ROOT/Reference/Plans/completed/$b" ] || continue
  git restore --staged -- "$f"
  echo "⚠ unstaged $f: a closed copy exists in completed/. Tell the user; don't commit it."
done

git diff --cached --quiet || git commit -m "end: <brief session description>"
```

If no staged changes, skip the commit.

### Case B — inside a worktree (`IN_WORKTREE=1`)

Common when a Claude Code session is launched from the macOS app rather than the terminal — the app spawns the session inside a worktree on a side branch. Without merge-back, commits land on the worktree branch and `main` never sees them, even when the main-side session-close commit cites the worktree commit hash. Fix:

1. **Commit on the worktree branch** (same scoped-stage rule as Case A).
2. **Identify the main checkout and target branch:**
   ```bash
   WT_BRANCH=$(git rev-parse --abbrev-ref HEAD)
   WT_PATH=$REPO_ROOT
   MAIN_PATH=$(git worktree list --porcelain | awk '/^worktree /{print $2; exit}')
   MAIN_BRANCH=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's|^origin/||')
   MAIN_BRANCH=${MAIN_BRANCH:-main}
   ```
3. **Refuse if main has uncommitted changes** (concurrent session mid-flight — merging now will collide):
   ```bash
   if [ -n "$(git -C "$MAIN_PATH" status --porcelain)" ]; then
     echo "⚠️  $MAIN_PATH has uncommitted changes — skipping worktree merge-back."
     echo "    When ready: cd $MAIN_PATH && git merge --no-ff $WT_BRANCH && git worktree remove $WT_PATH"
     exit 0
   fi
   ```
4. **Merge worktree branch → main, then remove the worktree:**
   ```bash
   git -C "$MAIN_PATH" checkout "$MAIN_BRANCH"
   if git -C "$MAIN_PATH" merge --no-ff "$WT_BRANCH" -m "end: merge worktree $WT_BRANCH"; then
     git -C "$MAIN_PATH" worktree remove "$WT_PATH" 2>/dev/null \
       || git -C "$MAIN_PATH" worktree remove --force "$WT_PATH"
     git -C "$MAIN_PATH" branch -d "$WT_BRANCH" 2>/dev/null
     echo "✅ Merged $WT_BRANCH → $MAIN_BRANCH and removed worktree."
   else
     echo "⚠️  Merge conflict $WT_BRANCH → $MAIN_BRANCH. Resolve manually in $MAIN_PATH."
   fi
   ```
5. After the worktree is removed, cwd is invalid. The remaining steps (Office Hours nudge, plugin update check) tolerate this — they're network calls and don't need a live cwd.

**Why a skill step, not a Stop hook:** a hook fires on every session end regardless of context — would auto-commit half-finished mid-task work. The skill scopes naturally to "things this session wrote" because it just wrote them.

---

## Step 6b: Setup Checklist + Review Due-Dates Nudge

One compact, low-noise block. If nothing below is `pending` or overdue, print nothing — don't manufacture a nudge just to say something.

### Setup checklist

Look for `${VAULT_ROOT}/Reference/dlcOS-setup-checklist.md`. If it doesn't exist, copy it from `${TEMPLATES}/setup-checklist.md` (silent, one-time — this is what retrofits the checklist onto a vault that predates this feature). Resolve `${TEMPLATES}` the same way `/dlcOS:setup` Step 2 does — it is **not** the plugin install/cache dir on either harness:

- Claude Code: `~/.claude/plugins/marketplaces/dlcOS/templates/`
- Codex: git install (`source_type = "git"`) → `~/.codex/.tmp/marketplaces/dlcOS/templates/`; local registration (`source_type = "local"`) → `<source path from [marketplaces.dlcOS] in ~/.codex/config.toml>/templates/`. The `source` value is a URL on git installs — never treat it as a path without checking `source_type`.
- Dev checkout (either harness): `<repo-root>/templates/`

**Auto-flip detectable items to `done`** before reading pending state (edit the file in place, don't just report — the client should see the table itself update over time):
- "See what Claude remembers locally" → `done` if `${VAULT_ROOT}/Reference/Memory/README.md` exists.
- "Semantic search over your vault" → `done` if `<!-- dlcOS:librarian-index -->` is present in the nearest `CLAUDE.md` or `AGENTS.md`.
- "A daily morning brief" → `done` if `${VAULT_ROOT}/Reference/dlcOS-morning-brief.md` exists.

The "Add another Wiki area" row has no reliable completion marker — leave it to the client's manual dismiss/done edit.

For every row still `pending`, add one line to the nudge block:

```
- <item> → <command>
```

### Weekly / monthly review due-dates

Read `<!-- dlcOS:weekly-review-last --> YYYY-MM-DD` and `<!-- dlcOS:monthly-review-last --> YYYY-MM-DD` from the nearest `CLAUDE.md` or `AGENTS.md`. If both files carry the marker and disagree, `CLAUDE.md`'s value is authoritative — use it, and reconcile `AGENTS.md` to match (see the precedence rule in `weekly-review/SKILL.md` Step 4e) so a stale value doesn't keep computing the wrong overdue count on every future run. For each:

- **Marker absent** → treat as overdue (never run). Don't say "never run" alarmingly; just nudge.
- **Marker present** → compute days since that date against today.
  - Weekly: overdue at **7+ days**.
  - Monthly: overdue at **30+ days**.

Add a line per overdue review:

```
- Weekly review is <N> days overdue → /dlcOS:weekly-review
- Monthly review is <N> days overdue → /dlcOS:monthly-review
```

### Printing it

If there's at least one pending checklist item or one overdue review, print once, together:

```
📋 A few things worth a look (dismiss any of these by editing Reference/dlcOS-setup-checklist.md):
   - Semantic search over your vault → /dlcOS:setup-librarian-index
   - Weekly review is 9 days overdue → /dlcOS:weekly-review
```

If everything is `done`/`dismissed` and both reviews are within their window, skip this step's output entirely — no empty checkmark spam.

---

## Step 7: Office Hours Nudge

Check whether the client has configured an Office Hours iCal feed. Look for this line in the nearest `CLAUDE.md` or `AGENTS.md`:

```
<!-- dlcOS:office-hours-ical --> https://calendar.google.com/calendar/ical/.../basic.ics
```

If the line is present, fetch the feed and find the next upcoming event:

```bash
ICAL_URL="<extracted from CLAUDE.md>"
ICAL=$(curl -sf "$ICAL_URL" 2>/dev/null) || exit 0   # skip silently on failure
TODAY=$(date +%Y%m%d)

echo "$ICAL" | awk -v today="$TODAY" '
  /BEGIN:VEVENT/        { in_event=1; dtstart=""; summary="" }
  in_event && /^DTSTART/ {
    val=$0; sub(/^DTSTART[^:]*:/, "", val)
    dtstart=substr(val, 1, 8)          # YYYYMMDD
  }
  in_event && /^SUMMARY:/ { summary=substr($0, 9) }
  /END:VEVENT/ && in_event {
    in_event=0
    if (dtstart >= today && dtstart != "") {
      # Format: YYYYMMDD → Month D
      y=substr(dtstart,1,4); m=substr(dtstart,5,2)+0; d=substr(dtstart,7,2)+0
      months="Jan Feb Mar Apr May Jun Jul Aug Sep Oct Nov Dec"
      split(months, mo, " ")
      printf "📅 Next Office Hours: %s %d\n", mo[m], d
      exit
    }
  }
'
```

If the config line is absent or the fetch fails or no upcoming events are found, skip this step silently — no message, no error.

---

## Step 8: Plugin Update Check

Check whether a newer version of the dlcOS plugin is available:

```bash
LATEST=$(gh api repos/Digital-Life-Coach/dlcOS/releases/latest --jq '.tag_name' 2>/dev/null)
```

- If `gh` is not installed, or the command fails (including 404 if no releases have been cut yet), skip silently.
- If `$LATEST` is returned, compare it against the installed plugin version (visible in `/plugin list`). If a newer version is available, print:

> "🔄 dlcOS update available: `<version>`. Run `/plugin update dlcOS@dlcOS` to upgrade."

---

## What /dlcOS:end Does NOT Do

These are handled by `/dlcOS:morning-brief`, not `/dlcOS:end`:

- Archive checked tasks to `Action/COMPLETED.md`
- Process `Inbox/` folder
- Reprioritize PROJECTS.md or create next actions
- Promote SOMEDAY items

`/dlcOS:end` is a **save and summarize** ritual, not a **review and plan** ritual. Keep it fast.
