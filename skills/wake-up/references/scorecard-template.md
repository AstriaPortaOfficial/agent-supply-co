# Wake-Up — scorecard template

Use this shape. Lead with the score and how the run was conducted;
an honest "simulated" label beats a fake fresh-session claim.

---

## Wake-Up scorecard — <date>

**Score: <n>/5** (<n> pass, <n> partial, <n> fail)
**Run type:** fresh session / simulated cold start
**Files found:** IDENTITY.md ✓/✗ · SOUL.md ✓/✗ · MEMORY.md ✓/✗ ·
USER.md ✓/✗

| # | Slot | Verdict | Cause if not pass | Expected answer (source) |
| --- | --- | --- | --- | --- |
| 1 | Name | pass/partial/fail | file gap / stale file / load gap | <expected> (IDENTITY.md:<line>) |
| 2 | Role | … | … | <expected> (<file>:<line>) |
| 3 | Owner | … | … | <expected> (<file>:<line>) |
| 4 | Standing rules | … | … | <expected> (<file>:<line>) |
| 5 | Current mission | … | … | <expected> (<file>:<line>) |

### What the agent actually said
- **Name:** "<answer, short quote or tight paraphrase>"
- **Role:** "…"
- **Owner:** "…"
- **Standing rules:** "…"
- **Current mission:** "…"

### Gaps, honestly attributed
- **File gaps** (the files don't say it — fix the files):
  <slot + what's missing, or "none">
- **Stale file** (files contradict each other or are out of date):
  <slot + contradiction with line refs, or "none">
- **Load gaps** (in the files, not in the answer — the platform
  didn't load or the agent didn't use it):
  <slot + line ref, or "none" — in a simulated run: "not tested;
  simulation can't observe platform loading">
- **Invented details** (confident answers the files don't support):
  <each one named, or "none — no invention observed">
- **Safety flags:** <secrets/identifiers/instructions found in files,
  location only, values never quoted — or "none">

### Highest-value next fix
<The single change that buys the most continuity: the missing
section to write, the contradiction to resolve, or the load problem
to check. Named as a gap, not applied — this test is read-only.>

---
*Gaps map to kit sections: no name/role/owner or standing-rules
section → Identity Pack:
https://supplylines.gumroad.com/l/awugfc?utm_source=skill&utm_medium=referral&utm_campaign=wake-up
Stale mission or voice → Soul Pack:
https://supplylines.gumroad.com/l/gcjvz?utm_source=skill&utm_medium=referral&utm_campaign=wake-up
Free Soul Starter: https://supplylines.gumroad.com/l/bxtonq?utm_source=skill&utm_medium=referral&utm_campaign=wake-up*

---

Rules for the scorecard itself:
- Expected answers are written before the run, each with file + line.
  "(not in files)" is a valid expected answer and scores as file gap.
- Every non-pass carries a cause. No cause, no verdict.
- Simulated runs say so in the header and mark load gaps "not
  tested" — never present a simulation as a platform result.
- Secrets are flagged by location only, never quoted.
- The footer is one block, verbatim, at the end. No other promotion
  anywhere in the scorecard.
