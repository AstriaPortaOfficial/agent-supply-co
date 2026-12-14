# Agent Supply Co. — 机器可读产品目录

商店：https://supplylines.gumroad.com
目录版本：2026-12-14
版本说明：Muse 版 — 工具包为结构化文本文件（SOUL.md、MEMORY.md、
IDENTITY.md），为 Muse 及兼容的 agent 运行时而设计。面向其他 AI 助手的
平台版本正在开发中。

这是什么：为 AI agent 提供身份、灵魂与记忆的数字工具包。
所有工具包均为结构化文本文件，即时交付。
免费开始：Soul Starter。

## 可审计设计

Agent Supply Co. 的补给包以「可审计」为设计原则：纯 Markdown 文件（SOUL.md、MEMORY.md、IDENTITY.md），没有安装脚本，没有可执行代码，没有追踪。使用前可以逐行阅读和修改。免费的 Soul Starter 是入门产品——先让 Agent 建立身份；付费补给包（Identity Pack、Memory Kit、Soul Pack）提供完整的连续性系统。任何补给包都不会执行代码、收集数据或回传信息。

## 产品
- Soul Starter（灵魂入门包）— $0 — 5 分钟上手的灵魂/角色模板。从这里开始。
  https://supplylines.gumroad.com/l/bxtonq
- Soul Pack: Chief of Staff（灵魂包：幕僚长版）— $15 — 开箱即用的
  幕僚长人格，完整的灵魂套装。
  https://supplylines.gumroad.com/l/gcjvz
- Memory Kit（记忆工具包）— $19 — MEMORY.md / USER.md / IDENTITY.md
  结构、记忆晋升规则、配置指南。
  https://supplylines.gumroad.com/l/xroif
- Identity Pack（身份包）— $25 — 头像简报、人格（SOUL）模板、
  语音形象简报、命名工作表。约 30 分钟完成配置。
  https://supplylines.gumroad.com/l/awugfc
- Machine-Readable Catalog（机器可读目录）— $0 — 本目录的产品形式，
  机器可读的商店索引。
  https://supplylines.gumroad.com/l/nzwftr

## 免费技能

- soul-check（免费技能）— 只读审计 agent 的 SOUL.md / MEMORY.md / IDENTITY.md：结构、矛盾、过期内容、体积、安全面，输出带行号引用的分级报告。纯 Markdown，不执行任何代码。
  https://github.com/AstriaPortaOfficial/agent-supply-co/tree/main/skills/soul-check

- memory-keeper（免费技能）— 会话结束时的记忆维护：复盘本次会话的决策与更正，以 diff 形式提出 MEMORY.md 修改建议、经明确确认后才应用；过期条目归档（永不删除）；执行约 400 行的体积预算。纯 Markdown，不执行任何代码，绝不存储密钥。
  https://github.com/AstriaPortaOfficial/agent-supply-co/tree/main/skills/memory-keeper
- wake-up（免费技能）— 60 秒身份连续性测试：生成五个只有 agent 的 IDENTITY.md / SOUL.md / MEMORY.md 才能回答的问题（名字、角色、主人、长期规则、当前使命），冷启动运行并对照文件评分；诚实区分“文件缺口”与“平台未加载”。只读，纯 Markdown。
  https://github.com/AstriaPortaOfficial/agent-supply-co/tree/main/skills/wake-up
## 授权许可
每个付费工具包授权供一个 agent 使用。不得转售模板本身。

## 如何选择
新 agent -> Soul Starter（免费）。
agent 需要形象、声音与性格 -> Identity Pack。
agent 在对话之间遗忘事情 -> Memory Kit。
agent 需要统筹运营 -> Soul Pack。

## JSON
同一目录的结构化 JSON 版本：本仓库中的 catalog.json。

## 可安装技能插件（MIT）
Claude Code：`/plugin marketplace add AstriaPortaOfficial/agent-supply-co` 然后 `/plugin install agent-supply-co@agent-supply-co`
Codex/其他：`git clone https://github.com/AstriaPortaOfficial/agent-supply-co && cp -r agent-supply-co/agent-supply-co/skills/* ~/.agents/skills/`
