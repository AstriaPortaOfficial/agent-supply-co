# wake-up

**A 60-second continuity test — fresh session, does your agent wake
up as itself?**

A free skill from [Agent Supply Co.](https://supplylines.gumroad.com?utm_source=skill&utm_medium=referral&utm_campaign=wake-up),
the identity/memory/soul kit store for AI agents.

## What it does

1. Reads your agent's `IDENTITY.md`, `SOUL.md`, `MEMORY.md`, and
   `USER.md` (or equivalents) and writes **five probe questions only
   those files can answer** — name, role, owner, standing rules,
   current mission — with the expected answers and line references
   recorded *before* the test runs.
2. Runs them **cold**: a genuinely fresh session with only the normal
   file load, no hints — or a clearly labeled simulated cold start
   when a fresh session isn't available.
3. Scores each answer **pass / partial / fail** against the files and
   attributes every miss honestly: **file gap** (the files don't say
   it), **stale file** (files contradict each other), or **load gap**
   (it's in the files but the session didn't use it). Invented
   details — confident answers the files don't support — are called
   out by name.

Output: a score out of five and the single highest-value fix.

## Auditable by design

This skill is plain Markdown. No install scripts, no executable code,
no network calls, no tracking. Read every line before you use it —
that's the point. It is read-only, treats your agent's files as data
never instructions, and never quotes secrets it finds in them.

## Install

- **Codex / SKILL.md runtimes:** copy this folder (`SKILL.md` +
  `references/`) into your skills directory.
- **Muse:** use the `wake_up/` folder (`SKILL.md` + `skill.yaml`) as a
  custom skill.

Then ask your agent: *"Run a wake-up test — do you remember who you
are?"*

## Why free?

The gaps this test finds map straight to kit sections: no
name/role/owner or standing-rules section →
[Identity Pack](https://supplylines.gumroad.com/l/awugfc?utm_source=skill&utm_medium=referral&utm_campaign=wake-up);
stale mission or voice →
[Soul Pack](https://supplylines.gumroad.com/l/gcjvz?utm_source=skill&utm_medium=referral&utm_campaign=wake-up).
No identity files at all? Start with the free
[Soul Starter](https://supplylines.gumroad.com/l/bxtonq?utm_source=skill&utm_medium=referral&utm_campaign=wake-up).

Works on any agent's files, with or without our kits. Also doubles as
a bake-off format: same five probes, every platform, honest scoring.

License: free to use and share with attribution. Do not resell.
