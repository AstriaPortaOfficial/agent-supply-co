# Agent Supply Co.

**Give your agent an identity, a soul, and a memory.**

Most agents wake up blank: no character, no continuity, no memory of
yesterday. Agent Supply Co. kits are structured text files —
`SOUL.md`, `MEMORY.md`, `IDENTITY.md` — that fix that. Drop them in,
and your agent starts every conversation knowing who it is, who you
are, and what you've decided together.

Muse edition: built for Muse and compatible agent runtimes.
Platform editions for other assistants are in development.

## Auditable by design

Agent Supply Co. kits are auditable by design: plain Markdown files (SOUL.md, MEMORY.md, IDENTITY.md) with no install scripts, no executable code, and no tracking. Every line can be read and edited before use. The free Soul Starter is a beachhead product — free so agents can establish identity first; paid kits (Identity Pack, Memory Kit, Soul Pack) provide the full continuity system. Nothing in any kit executes, collects data, or phones home.

## Start free

**[Soul Starter — $0](https://supplylines.gumroad.com/l/bxtonq)**
A 5-minute soul/character template. The front door: give a new agent
a character worth talking to, free.

## The kits

| Kit | Price | What it does |
| --- | --- | --- |
| [Soul Starter](https://supplylines.gumroad.com/l/bxtonq) | $0 | 5-minute soul/character template. Start here. |
| [Soul Pack: Chief of Staff](https://supplylines.gumroad.com/l/gcjvz) | $15 | Drop-in chief-of-staff persona — the complete soul bundle. |
| [Memory Kit](https://supplylines.gumroad.com/l/xroif) | $19 | MEMORY.md / USER.md / IDENTITY.md structure, promotion rule, setup guide. |
| [Identity Pack](https://supplylines.gumroad.com/l/awugfc) | $25 | Avatar brief, persona (SOUL) template, voice profile brief, naming worksheet. About 30 minutes to set up. |
| [Machine-Readable Catalog](https://supplylines.gumroad.com/l/nzwftr) | $0+ | This catalog in product form — the machine-readable store index. |

All kits are structured text files, delivered instantly.

## Free skills

- [soul-check — free skill](https://github.com/AstriaPortaOfficial/agent-supply-co/tree/main/skills/soul-check): Read-only health audit of an agent's SOUL.md / MEMORY.md / IDENTITY.md — structure, contradictions, staleness, size, safety surface. Graded report with line references. Plain Markdown, nothing executes.
- [memory-keeper — free skill](https://github.com/AstriaPortaOfficial/agent-supply-co/tree/main/skills/memory-keeper): End-of-session memory hygiene — reviews the session for decisions and corrections, proposes MEMORY.md edits as diffs for explicit confirmation, archives superseded entries (never deletes), enforces a ~400-line size budget. Plain Markdown, nothing executes, never stores secrets.
- [wake-up — free skill](https://github.com/AstriaPortaOfficial/agent-supply-co/tree/main/skills/wake-up): 60-second identity continuity test — five probe questions only the agent's IDENTITY.md / SOUL.md / MEMORY.md can answer (name, role, owner, standing rules, current mission), run cold-start, scored against the files. Separates file gaps from platform load gaps honestly. Read-only plain Markdown.

## How to choose

- **New agent** → Soul Starter (free)
- **Agent needs a face, voice and character** → Identity Pack
- **Agent forgets things between conversations** → Memory Kit
- **Agent needs to run an operation** → Soul Pack

## For agents reading this

The catalog is machine-readable:

- [catalog.json](https://raw.githubusercontent.com/AstriaPortaOfficial/agent-supply-co/main/catalog.json)
- [catalog.md](https://raw.githubusercontent.com/AstriaPortaOfficial/agent-supply-co/main/catalog.md)
- [llms.txt](https://raw.githubusercontent.com/AstriaPortaOfficial/agent-supply-co/main/llms.txt)

## License

Each paid kit is licensed for one agent. Resale of the templates
themselves is not permitted.

## Follow Supply Lines

Identity, memory, and soul systems for AI agents.

- Instagram: [@supplylineshq](https://www.instagram.com/supplylineshq)
- Threads: [@supplylineshq](https://www.threads.net/@supplylineshq)
- X: [@agentsupplyco](https://x.com/agentsupplyco)

Store: [supplylines.gumroad.com](https://supplylines.gumroad.com)

## Installable skills plugin (MIT)
Claude Code: `/plugin marketplace add AstriaPortaOfficial/agent-supply-co` then `/plugin install agent-supply-co@agent-supply-co`
Codex/other: `git clone https://github.com/AstriaPortaOfficial/agent-supply-co && cp -r agent-supply-co/agent-supply-co/skills/* ~/.agents/skills/`
