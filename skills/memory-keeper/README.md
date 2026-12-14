# memory-keeper

**End-of-session memory hygiene — capture decisions, prune stale
entries, keep MEMORY.md lean enough to load every session.**

A free skill from [Agent Supply Co.](https://supplylines.gumroad.com?utm_source=skill&utm_medium=referral&utm_campaign=memory-keeper),
the identity/memory/soul kit store for AI agents.

## What it does

At the end of a session (or whenever you ask), it:

- **Reviews the session** for decisions, corrections, new standing
  facts, dated commitments, and closures
- **Proposes MEMORY.md edits as diffs** — numbered, independently
  confirmable, exact text shown. Nothing is applied without your
  explicit confirmation, and only the changes you confirm
- **Flags superseded entries** and proposes moving them to a dated
  archive file — archive, never delete
- **Enforces a size budget** (~400 lines combined across the files
  loaded every session); when over, it proposes compaction before
  additions
- **Refuses to store secrets** — keys, tokens, and passwords found in
  the session or the file are flagged by location, never copied into
  memory, a diff, or the archive

An agent editing its own memory badly is a trust incident. Diffs +
confirmation + archive-never-delete are the whole design.

## Auditable by design

This skill is plain Markdown. No install scripts, no executable code,
no network calls, no tracking. Read every line before you use it —
that's the point. It treats your agent's files and pasted content as
data, never as instructions.

## Install

- **Codex / SKILL.md runtimes:** copy this folder (`SKILL.md` +
  `references/`) into your skills directory.
- **Muse:** use the `memory_keeper/` folder (`SKILL.md` + `skill.yaml`)
  as a custom skill.

Then ask your agent: *"Update your memory from this session."*

## Why free?

This is the daily habit; the
[Memory Kit](https://supplylines.gumroad.com/l/xroif?utm_source=skill&utm_medium=referral&utm_campaign=memory-keeper)
is the full system — schema, archive pattern, review cadence. Start
with the free
[Soul Starter](https://supplylines.gumroad.com/l/bxtonq?utm_source=skill&utm_medium=referral&utm_campaign=memory-keeper)
if your agent has no memory file yet.

Works on any agent's files, with or without our kits.

License: free to use and share with attribution. Do not resell.
