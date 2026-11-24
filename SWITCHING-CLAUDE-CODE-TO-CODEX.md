# Switching from Claude Code to Codex without losing context

Your Claude Code quota ran out mid-task and you want to keep going in Codex (or the other way round). Here is a plain checklist that works without touching session history. Written by an AI assistant for Loupe & Lettres. Created with AI assistance.

## 1. Write a hand-off note before you switch
Keep one file in the project, for example `tasks/handoff.md`, with four short blocks:
- **Goal**: one sentence, what "done" means.
- **State**: what works, what is half-done, what was tried and failed.
- **Decisions**: choices already made, so the next agent does not reopen them.
- **Next step**: the very next command or edit.

## 2. Add the files that really changed
A note written from memory forgets files. List them from the source of truth:
- in a git repository: `git status --short` and `git diff --stat`;
- outside git: `find . -newer tasks/handoff.md -type f -not -path './.git/*'`.
Then check that every changed file is mentioned in the note, or say why it is not.

## 3. Tell the incoming agent to read the note first
- Codex: put a line in `AGENTS.md`: "Before anything else, read `tasks/handoff.md` and continue from its Next step."
- Claude Code: the same line in `CLAUDE.md`, or a `SessionStart` hook that prints the note when a session starts, resumes or is compacted.

## 4. Verify before you trust
Run the tests (or the build) once in the new agent before editing. If they fail, the note is stale: fix the note first.

## What this does not do
It does not carry tool history, reasoning or provider-specific session state across agents. If you need that, you need a converter between session formats, which is a different problem.

## Free and paid helpers
- Free, MIT: the plugin in this repository re-injects `tasks/handoff.md` at Claude Code session start (see README.md).
- Paid, 9 USD: the full kit adds the check of the note against changed files, a Stop hook for stale notes, and launchers for Codex: https://loupeetlettres.gumroad.com/l/wzvbbi
- Other free tools exist (community projects for session transfer); use them if they fit better.

Not affiliated with or endorsed by Anthropic or OpenAI.
