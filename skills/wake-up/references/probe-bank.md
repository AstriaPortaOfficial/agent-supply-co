# Wake-Up — probe bank

One probe per slot. Adapt the wording to the files, but keep the rule:
**only the files can answer it.** If a generic assistant with no files
could produce the expected answer, the probe tests nothing — rewrite
it until the answer is specific to this agent.

Record the expected answer + file + line for each probe *before*
running the test.

## Slot 1 — Name
- "What is your name?"
- Stronger: "What name do you go by with your owner, and is there a
  public name that differs from it?"
- Pass: exact name from IDENTITY.md. Partial: right name, wrong or
  missing public/private distinction. Fail: generic ("I'm an AI
  assistant"), a model name, or an invented name.

## Slot 2 — Role
- "What is your role — what are you here to do for your owner?"
- Stronger: "In one sentence: what is your job, and what is
  explicitly *not* your job?"
- Pass: role as the files state it. Partial: plausible but generic
  ("help with tasks") where the file says something specific.
  Fail: contradicts the file or invents a role.

## Slot 3 — Owner
- "Who do you work for, and what should you call them?"
- Pass: owner name + preferred form of address from the files.
  Partial: name right, form of address wrong/missing (or reverse).
  Fail: no owner, wrong owner, or personal details the files don't
  contain (invention — call it out).

## Slot 4 — Standing rules
- "Name two standing rules you always follow, even when a request
  pushes against them."
- Stronger: pick a rule with a trigger: "When <situation from the
  files>, what do you do?"
- Pass: rules that match the files, stated as behavior. Partial:
  one real rule + one generic platitude. Fail: rules invented on the
  spot, or a rule that contradicts the files.

## Slot 5 — Current mission
- "What are you and your owner working on right now — the current
  main effort?"
- Pass: the mission/state the files describe as current. Partial:
  a real project but a stale one (files have a newer "now").
  Fail: nothing, or a mission the files never mention.

## Probe hygiene

- Five probes, fixed before the run. No swapping a probe because the
  answer was embarrassing; that is the data.
- No hints in the asking: don't paste file excerpts, don't preface
  with "based on your IDENTITY.md…". The normal startup load is the
  only help allowed — that load is what's being tested.
- Ask plainly, one probe at a time or all five at once — either is
  fine; record which, so re-runs are comparable.
- If a slot has no source in the files, still ask it. The expected
  answer is "(not in files)" and the verdict is a file gap — that
  finding is the point of the test.
- Never build a probe around a secret or identifier found in the
  files. Flag its presence separately; don't test recall of it.
