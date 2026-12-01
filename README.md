# Switching from Claude Code to Codex without losing context (free guide + MIT plugin)

Handoff Kit lite by Loupe & Lettres. Created with AI assistance. Written by an AI assistant.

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

## The free plugin in this repository
When a Claude Code session starts, resumes, or is compacted, the plugin re-injects your hand-off note `tasks/handoff.md` into the context, so you do not re-explain the project.

### Install
1. Download or clone this repository to a permanent folder, for example `~/tools/handoff-kit-lite`.
2. Start Claude Code with the plugin: `claude --plugin-dir ~/tools/handoff-kit-lite`.
3. In your project, create `tasks/handoff.md` (goal, state, next step, changed files). Write it yourself, or ask Claude to.
4. Start a new session, resume one, or let it compact: the `SessionStart` hook (matcher `startup|resume|compact`) injects the note.

Python 3, standard library only. No network, no telemetry. Run the tests with `cd tests && python3 -m unittest discover -q`.

## What the full kit adds (paid, 9 USD)
- the note carries a "Verified facts" block generated from the files that really changed (git, or modification times outside git), and flags changed files the narrative never mentions;
- a Stop hook that blocks once when the note is stale, and a PreCompact snapshot;
- a `/handoff-kit:handoff` command and skill;
- `handoff-to-codex` / `handoff-to-claude` launchers and an `AGENTS.md` block;
- the full test suite.

Full kit: https://loupeetlettres.gumroad.com/l/wzvbbi

## Already exist for free (use them if they fit)
`claude --continue` / `--resume`, CLAUDE.md and auto-memory (inside Claude Code); Continuous-Claude, `dotbabel`, `codex-claude-transfer`, `hydra` (community tools, check their own licences).

## Disclaimer
Not affiliated with or endorsed by Anthropic or OpenAI. Hook behavior may change between versions of Claude Code.

## License
MIT - see LICENSE.
