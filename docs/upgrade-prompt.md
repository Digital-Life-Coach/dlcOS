# Upgrade prompt for existing clients

A coach emails the block below to a client who already runs dlcOS. The client opens Claude Code (or Codex) in their vault folder, pastes the whole prompt, and answers its questions. It works for any version: it reads the CHANGELOG and applies the upgrade notes for every version newer than the one installed.

What it does, in order: updates the plugin (skills and agents ship inside it), then brings the client's own `CLAUDE.md` and `AGENTS.md` up to date from the new starter templates, showing each change and asking first. It never touches the client's notes, memory files, or the agents' learned-lessons files.

---

## Email text (copy from here)

Hi,

A new version of dlcOS is out. To update, open Claude Code (or Codex) in your vault folder, paste everything in the grey box below, and press Enter. It will tell you what it's about to change and ask before it touches your files. It takes about five minutes.

If anything looks odd, stop and reply to this email.

```text
Please update my dlcOS install to the latest version. Work through these steps in order, and stop and ask me if anything fails or looks wrong.

1. Find my vault. Look in the CLAUDE.md or AGENTS.md in this folder (or the nearest one above it) for a line starting with <!-- dlcOS:vault-root -->. That path is my vault. If you can't find it, stop and tell me.

2. Note my current dlcOS version before you change anything, and tell me what it is.
   - Claude Code: run `claude plugin list` and find dlcOS.
   - Codex: run `codex plugin list` and find dlcOS.

3. Update the plugin. This updates every dlcOS skill and agent.
   - Claude Code: run `claude plugin marketplace update dlcOS`, then `claude plugin update dlcOS@dlcOS`.
   - Codex: run `codex plugin marketplace upgrade dlcOS`, then `codex plugin remove dlcOS@dlcOS`, then `codex plugin add dlcOS@dlcOS`. Do not delete anything under ~/.codex/.tmp/marketplaces/.
   Then run the list command again and tell me the new version. If it didn't change, stop and tell me.

4. Find the updated dlcOS folder that holds CHANGELOG.md and templates/:
   - Claude Code: ~/.claude/plugins/marketplaces/dlcOS/
   - Codex: ~/.codex/.tmp/marketplaces/dlcOS/ (or, if ~/.codex/config.toml lists dlcOS with source_type = "local", the source path it gives)

5. Read CHANGELOG.md there. For every version newer than my old one, find its "Upgrade note" if it has one, and list them for me in plain words before doing anything.

6. Back up my instruction files: copy CLAUDE.md and AGENTS.md in my vault to CLAUDE.md.bak-<today's date> and AGENTS.md.bak-<today's date>. Run `date +%F` for the date. Don't overwrite an existing backup.

7. Compare my CLAUDE.md with templates/claude-md-starter.md, and my AGENTS.md with templates/agents-md-starter.md. Find whole sections the template has that my file lacks (for this version, the "How you work with me" section). Show me each missing section and ask before adding it. Add only what I approve, in the same place the template puts it.
   Never replace or reword what's already in my files. They hold my own settings and preferences. Keep every line that starts with <!-- dlcOS: exactly as it is. If CLAUDE.md and AGENTS.md both exist, keep their dlcOS sections matching.

8. Apply any other upgrade notes from step 5 the same way: show me, ask, then do it.

9. Leave these alone: my notes and Wiki pages, my memory files, and anything under ~/.claude/agents/ (the agents' learned lessons, which belong to me).

10. Finish with a short report: old version, new version, what you changed and where, the backup file names, and anything you skipped. Then tell me to close this window and open a new session, so the updated skills load.
```

Thanks,

---

## Notes for the coach

- Codex's three-step reinstall matters: upgrading the marketplace alone leaves skills running from the old cache (see `troubleshooting.md` § duplicate skills).
- Step 7 is the only step that edits client files, and it adds sections without rewording existing ones. A client who customized their starter keeps their wording.
- Every release that changes the starter templates or needs a manual step must say so in a CHANGELOG **Upgrade note**, because step 5 reads those notes.
