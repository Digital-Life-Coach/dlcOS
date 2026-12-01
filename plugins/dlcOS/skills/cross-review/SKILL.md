---
name: cross-review
description: >-
  Get an independent, read-only review of your current work before calling it done. Reviews a git diff or a plan file for real defects using a second AI (a different model family when Codex or Claude Code is installed alongside, otherwise a fresh subagent), then the main agent checks every finding before reporting it. Use when you say /dlcOS:cross-review, "second opinion", "have another model review this", or before declaring a consequential code change or plan done.
---

# cross-review: an independent check before "done"

*Invoke as `/dlcOS:cross-review`*

A reviewer that did not write the work, and ideally comes from a different model family, misses different things than the author. This skill gets that review, then makes the main agent verify each finding so you only see real problems.

**Cost and safety.** The review uses your plan's usage (your Codex or Claude plan, whichever runs it). It is read-only: the reviewer changes no files. Nothing in your project or vault changes because of a review.

## When to run it

- You ask for it, or
- before saying "done" on a change that touches money, client data, a production deploy, or a plan someone will execute. Offer it in one line. Do not run it on routine edits.

## Step 1: Pick the target

- **Code:** the repo root and the diff: `git diff` (unstaged), `git diff --staged`, or `git diff <base>...HEAD` for a branch. If the diff is empty, stop and say so.
- **Plan:** the plan file path.

## Step 2: Write the brief

Save a short brief to a temp file (the session scratchpad, or the system temp dir). Include what the change is for (one or two sentences from this session), the target, and these rules:

- Report only real defects: wrong behavior, broken edge cases, security or data-loss risks, a plan step that will fail. No style notes.
- Each finding: `file:line`, what breaks, and a concrete input or scenario that shows it.
- Read the surrounding code before claiming anything. Do not edit files.
- If nothing is wrong, say "no findings".

Give the reviewer the diff or file path and the brief, never your own conclusions. It should form its own view.

## Step 3: Run the reviewer (pick the first rung that applies)

> **Harness note.**
> 1. **In Claude Code, `codex` installed and signed in** (`command -v codex`; `codex login status` if unsure). Run Codex headless and read-only, with Codex's default model:
>    ```bash
>    codex exec --ephemeral --sandbox read-only \
>      -C "<repo root>" -o "<scratch>/cross-review.txt" "$(cat <brief file>)"
>    ```
>    Read-only blocks network access, which is fine for a review. Allow up to 15 minutes, then read the output file. If `codex` errors about the model being unsupported, update Codex (ask first) and retry.
> 2. **In Codex, `claude` CLI available** (`command -v claude`). Run it read-only and print-only:
>    ```bash
>    cd "<repo root>" && claude -p --permission-mode plan "$(cat <brief file>)"
>    ```
>    If no `claude` CLI, use `spawn_agent` with a fresh reviewer prompt: the brief, the target, and no session history.
> 3. **Otherwise,** spawn a fresh subagent. In Claude Code use the `Agent` tool with the general-purpose type. Give it the brief and the target (the diff or file path), not your reasoning. If there are no subagents at all, tell the user the review cannot run independently and offer to re-read the work yourself as a weaker fallback.

On rung 3, tell the user plainly: **this reviewer is the same model family as the author, so the review is less independent.** Rungs 1 and 2 use a different family.

## Step 4: Verify every finding yourself

This step is the point. Before showing a finding, read the cited lines and run or reason through the scenario. Label each:

- **Confirmed:** you reproduced it or traced it through the code.
- **Plausible:** you cannot prove it either way.
- **Rejected:** wrong, with the reason.

Never relay a finding you have not checked. Reviewers sometimes invent a defect that reads well.

## Step 5: Report

Show confirmed findings first, then plausible ones, then a one-line count of rejected ones. Name which reviewer ran (for example "Codex, different model family" or "fresh subagent, same family"). Fix confirmed findings only if the user asks or the session's task already covers it.

## Push-back conditions

- **Empty diff or missing plan file:** stop and say so.
- **Reviewer fails or times out:** show the error plainly and offer the next rung down. Do not pretend a review happened.
- **The user wants the reviewer to fix things:** this skill is read-only. Report findings, then fix in the main session.
