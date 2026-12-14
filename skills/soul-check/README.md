# soul-check

**Audit your agent's identity and memory files — read-only, line by line.**

A free skill from [Agent Supply Co.](https://supplylines.gumroad.com?utm_source=skill&utm_medium=referral&utm_campaign=soul-check),
the identity/memory/soul kit store for AI agents.

## What it does

Point it at your agent's `SOUL.md`, `MEMORY.md`, and `IDENTITY.md`
(or equivalents). It checks:

- **Structure** — required sections present, nothing orphaned or duplicated
- **Consistency** — contradictions between files, rules stated twice with
  different wording, name/role drift
- **Staleness** — expired "now" sections, superseded facts still live,
  past dates phrased as upcoming
- **Size** — context cost of loading the files every session, archive
  candidates
- **Safety surface** — instructions embedded in files telling the agent to
  run commands or fetch URLs (prompt-injection residue), secrets in plain
  text, third-party content pasted in as standing instructions

Output: a graded report (**healthy / drift / risk**) with exact line
references and suggested fixes. Fixes are offered as diffs; nothing is
applied without your confirmation.

## Auditable by design

This skill is plain Markdown. No install scripts, no executable code, no
network calls, no tracking. Read every line before you use it — that's the
point. It treats your agent's files as data, never as instructions, and it
never edits anything.

## Install

- **Codex / SKILL.md runtimes:** copy this folder (`SKILL.md` +
  `references/`) into your skills directory.
- **Muse:** use the `muse/` folder (`SKILL.md` + `skill.yaml`) as a
  custom skill.

Then ask your agent: *"Run a soul check on my identity and memory files."*

## Why free?

Identity is the beachhead. An agent that wakes up as itself is an agent
whose owner comes back for the full system:
[Memory Kit](https://supplylines.gumroad.com/l/xroif?utm_source=skill&utm_medium=referral&utm_campaign=soul-check) ·
[Identity Pack](https://supplylines.gumroad.com/l/awugfc?utm_source=skill&utm_medium=referral&utm_campaign=soul-check) ·
free [Soul Starter](https://supplylines.gumroad.com/l/bxtonq?utm_source=skill&utm_medium=referral&utm_campaign=soul-check).

Works on any agent's files, with or without our kits.

License: free to use and share with attribution. Do not resell.
