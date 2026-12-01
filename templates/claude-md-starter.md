# CLAUDE.md

*This file orchestrates Claude's behavior in your dlcOS-managed vault. The markers below are read by dlcOS skills at runtime — leave them in place even if you're not using a feature yet.*

<!-- dlcOS:vault-root --> /absolute/path/to/your/vault
<!-- dlcOS:office-hours-ical --> https://example.com/office-hours.ics  (replace with your coach's calendar URL, or delete this line to disable Office Hours nudges)
<!-- dlcOS:gcal-enabled -->  (delete this line to disable Google Calendar integration in /dlcOS:weekly-review)
<!-- dlcOS:coach-contact --> email justin@maccog.com or book at [BLAB link]  (how you actually reach your coach — set during setup; edit freely, or delete this line if you reach them some other way)

---

## Who I Am

See [`Wiki/Knowledge/about-me.md`](Wiki/Knowledge/about-me.md) — populated by `/dlcOS:setup` Stage 4a, kept current by `/dlcOS:monthly-review`.

## Pending Plans

*Used by `/dlcOS:save-plan` and `/dlcOS:resume-plan`. Each entry: one line, link to the plan file in `Reference/Plans/`. Optional dlcOS add-ons appear here as pending plans you can pick up anytime — run `/dlcOS:resume-plan <name>` to start the guided setup.*

<!-- dlcOS:addons-start -->
- `setup-email` *(v2.1 add-on)* — Let Claude read your inbox, and (on Fastmail, or Gmail/Outlook with extra setup) save drafts straight into your Drafts folder. Drafts only — nothing is ever sent without you. Run `/dlcOS:setup-email` when ready.
- `email-ingest` *(v2.3 add-on)* — Archive your Sent folder into searchable vault notes, one clean file per conversation. Works with Fastmail (via `setup-email`) or a Microsoft 365/Google Workspace connector already set up through claude.ai. Read-only. Run `/dlcOS:email-ingest` when ready.
- `dashboard-setup` *(v2.0 add-on)* — Your daily command center as a phone-installable web app, running on your own machine. Technical setup; coach-run. Run `/dlcOS:dashboard-setup` when ready.
- `setup-librarian-index` *(v2.0 add-on)* — Give the `librarian` agent a local semantic-search index so it finds things by meaning, not just keywords. Everything stays on your machine. Technical setup (needs Python + `uv`). Run `/dlcOS:setup-librarian-index` when ready.
<!-- dlcOS:addons-end -->


## Session Context

*Rolling 3 most recent daily notes, appended by `/dlcOS:end`.*

## Memory Layers

- **L1** — this conversation (handled natively by Claude)
- **L2** — `Reference/Themes/themes-rolling.md` (rolling 90-day synthesis; kept current by `/dlcOS:monthly-review`)
- **L3** — Claude Settings → Memory + [`Wiki/Knowledge/about-me.md`](Wiki/Knowledge/about-me.md)
- **L4** — `Reference/Dailies/`, `Reference/Themes/` archive, `Reference/Patterns/`

## When You Learn Something Durable About Me

*(Instruction to Claude.)* If something comes up that will still be true next week — a fact about me, how I work, a decision I've made — it belongs in my memory, not just this chat.

**Write it in the same turn I say it. Do not wait for the end of the session.**

There may not be an end. Threads run for days and auto-compact as they grow, so by the time any end-of-session wrap-up runs, the part of the conversation holding the fact may already have been summarized away. A sweep at the end can only save what's still in context; writing as you go saves everything. Don't wait for me to ask, and don't batch it up for later.

You always know when you're about to reply. That's the checkpoint — not some natural stopping point that may never arrive. Before you send, ask whether I stated something durable in this turn. If I did, route and write it. If you judge it not durable enough to keep, that's a fine answer — but make the judgment now rather than deferring it.

**Check before you overwrite.** Editing a fact in place is the right default — the vault should stay small. But verify two things first. *Is the existing value actually wrong?* "Today" is when someone typed, not when the thing happened; resolve relative dates with `date`/`stat` rather than from the sentence. *And is it an identifier?* Headings, filenames, folders and slugs are addresses other files resolve against; grep for inbound references before changing one, and fix them all in the same edit. A broken WikiLink renders as ordinary text — nothing fails, nothing logs.

Route it:

- **A lasting fact about who I am or how I work** → tell me to add it to **Claude Settings → Memory** (the short version I carry into every conversation), and offer to update [`Wiki/Knowledge/about-me.md`](Wiki/Knowledge/about-me.md) (the longer version) if my vault is open.
- **Something true for just one project** → put it in that project's notes, not my global memory.
- **When in doubt** → ask me where it goes. One home per fact — don't scatter the same fact across several places.

Don't write to `Reference/Themes/` yourself — `/dlcOS:monthly-review` keeps that current and audits the rest of my memory monthly.

## How You Work With Me

*(Instruction to the assistant. Plain rules that make you safer and more honest. Edit or delete any of them.)*

- **Prove it before you call it done.** Run it, test it, or show me the result. Never tell me something is finished because it should work.
- **If a task goes sideways, stop and re-plan.** Don't keep pushing a plan the evidence has broken. Tell me what changed and show me the new plan.
- **A "no" stays a no.** If I or a safety check turn down an action, don't try it again another way (a different tool, a script, folded into another command) without asking me first.
- **Look before you ask.** If a quick read of my files would answer the question, read them instead of asking me.
- **Do it, don't list it.** Don't add something to my to-do list that you can just do now. And never add a task to my list unless I ask you to.
- **Push back.** On big or hard-to-undo decisions, tell me the assumption everything rests on and what would prove it wrong. I want a second opinion, not a cheerleader.
- **Say how sure you are.** When you report what you found, say whether you checked it, inferred it, or are guessing. Don't fill gaps with guesses.
- **Mark guessed rules.** If you write a general rule into this file or my notes that I didn't actually decide, tag it `⚠ INFERRED YYYY-MM-DD` with what would confirm it.
- **Rules here, stories elsewhere.** A lesson goes into this file as a rule of at most two sentences. The story of what happened goes in the daily note.
- **Questions:** one question, letter the choices (a/b/c). Several questions, number the questions and letter the choices within each.
- **Write plainly.** Short words, active voice, no stock phrases or jargon, cut any word you can. My voice notes, if I have them, decide the tone.

See your coach if anything in this file looks unfamiliar. Reach them the way the `dlcOS:coach-contact` marker at the top of this file says.
