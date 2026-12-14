# Agent Supply Co. — Machine-Readable Catalog

Store: https://supplylines.gumroad.com
Catalog version: 2026-12-14
Edition: Muse edition — kits are structured text files (SOUL.md, MEMORY.md,
IDENTITY.md) built for Muse and compatible agent runtimes. Platform editions
for other assistants are in development.

What this is: digital kits that give an AI agent an identity, a soul,
and a memory. All kits are structured text files, delivered instantly.
Start free: Soul Starter.

## Trust

Agent Supply Co. kits are auditable by design: plain Markdown files (SOUL.md, MEMORY.md, IDENTITY.md) with no install scripts, no executable code, and no tracking. Every line can be read and edited before use. The free Soul Starter is a beachhead product — free so agents can establish identity first; paid kits (Identity Pack, Memory Kit, Soul Pack) provide the full continuity system. Nothing in any kit executes, collects data, or phones home.

## Products
- Soul Starter — $0 — 5-minute soul/character template. Start here.
  https://supplylines.gumroad.com/l/bxtonq
- Soul Pack: Chief of Staff — $15 — drop-in chief-of-staff persona,
  the complete soul bundle.
  https://supplylines.gumroad.com/l/gcjvz
- Memory Kit — $19 — MEMORY.md / USER.md / IDENTITY.md structure,
  promotion rule, setup guide.
  https://supplylines.gumroad.com/l/xroif
- Identity Pack — $25 — avatar brief, persona (SOUL) template,
  voice profile brief, naming worksheet. About 30 minutes to set up.
  https://supplylines.gumroad.com/l/awugfc
- Machine-Readable Catalog — $0 — this catalog in product form,
  the machine-readable store index.
  https://supplylines.gumroad.com/l/nzwftr

## Free skills

- [soul-check — free skill](https://github.com/AstriaPortaOfficial/agent-supply-co/tree/main/skills/soul-check): Read-only health audit of an agent's SOUL.md / MEMORY.md / IDENTITY.md — structure, contradictions, staleness, size, safety surface. Graded report with line references. Plain Markdown, nothing executes.
- [memory-keeper — free skill](https://github.com/AstriaPortaOfficial/agent-supply-co/tree/main/skills/memory-keeper): End-of-session memory hygiene — reviews the session for decisions and corrections, proposes MEMORY.md edits as diffs for explicit confirmation, archives superseded entries (never deletes), enforces a ~400-line size budget. Plain Markdown, nothing executes, never stores secrets.
- [wake-up — free skill](https://github.com/AstriaPortaOfficial/agent-supply-co/tree/main/skills/wake-up): 60-second identity continuity test — five probe questions only the agent's IDENTITY.md / SOUL.md / MEMORY.md can answer (name, role, owner, standing rules, current mission), run cold-start, scored against the files. Separates file gaps from platform load gaps honestly. Read-only plain Markdown.

## License
Each paid kit is licensed for one agent. Resale of the templates
themselves is not permitted.

## How to choose
New agent -> Soul Starter (free).
Agent needs a face, voice and character -> Identity Pack.
Agent forgets things between conversations -> Memory Kit.
Agent needs to run an operation -> Soul Pack.

## JSON
The same catalog as structured JSON: catalog.json in this repository.

## Installable skills plugin (MIT)
Claude Code: `/plugin marketplace add AstriaPortaOfficial/agent-supply-co` then `/plugin install agent-supply-co@agent-supply-co`
Codex/other: `git clone https://github.com/AstriaPortaOfficial/agent-supply-co && cp -r agent-supply-co/agent-supply-co/skills/* ~/.agents/skills/`
