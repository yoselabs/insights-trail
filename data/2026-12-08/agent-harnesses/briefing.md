# AI Agent Harnesses & Extension Economy — Daily Briefing
**Date:** 2026-12-08
**Query type:** GENERAL
**Sources:** Web (global), Web (Japan), Web (China), GitHub, Hacker News, aiagentstore.ai

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 4 posts | minimal pts (Show HN) | 🌐 Lichen, CheeseDB, Hark, TrayHawk Dec 8 |
| Web (global) | ~65 pages | — | 🌐 WebSearch + WebFetch; news/blog/docs/GitHub |
| Web (Japan) | 12 pages | — | 🇯🇵 Qiita, Zenn, tech-noisy, aiedgeline, gigazine, 窓の杜, NTT Data tech blog |
| Web (China) | 9 pages | — | 🇨🇳 Juejin, AIBase, Nodeseek, 什么值得买, SegmentFault, FCGVisa, smzdm, OpenAgents |
| GitHub | 10+ repos | star counts noted | 🌐 Trending + ecosystem digests |

---

## Synthesized Findings

### 1. [new] Hermes Agent v1.0.0 "The Olympus Release" 🌐🇨🇳🇯🇵
**Claim:** Nous Research ships the 1.0 milestone (Dec 8): unified desktop/web/cloud with always-on background operation, remote agent control, and 2,900+ plugin catalog.
- **Stars:** 268,569 (OpenClaw ecosystem digest Dec 8)
- **Scale:** ~22,110 commits, 5,345 merged PRs since v0.23.0
- **Always-on:** starts at login; channels connect within seconds; subagents resume after crash instead of restart
- **Remote agent control (opt-in):** remote agent executes commands/reads/edits files and drives screen on the local computer
- **Cache management:** auto-keeps warm only while cheaper than re-sending; auto-compacts before expiry; live countdown in status bar
- **Interface:** new nav rail (Chats/Agents/Connections/Capabilities/Library/Routines/Settings); sidebar grouped by machine/agent/project; split views on any page; Esc-Esc rewind in CLI; unified `/mcp` for all MCP servers
- **Plugin catalog:** expanded to 2,900+ entries (prior: ~967 as of v0.23.6); free model option; one-question setup
- **JP coverage:** Qiita/daikumatan hands-on; 窓の杜 large update article; "作業中にやったことを skill として agent が自分で保存し、次回それを呼び出して reuse できる" (agent saves procedures as skills during work, reuses them next time)
- **CN coverage:** SegmentFault, Nodeseek, linux.do discussion; "史上最大更新" (biggest ever update)
- **MIT, open-source; no paid tiers announced**

**Sources:** [github.com/NousResearch/hermes-agent/releases](https://github.com/NousResearch/hermes-agent/releases) · [whatsnew.fyi v1.0.0](https://whatsnew.fyi/product/hermes-agent/releases/v1.0.0) · [runtimewire.com](https://runtimewire.com/article/nous-research-takes-hermes-agent-out-of-beta-with-a-unified-desktop-web-and) · [pivotnews.ai](https://pivotnews.ai/five/hermes-agent-reaches-v1-0-0-as-nous-research-pitches-an) · [releasebot.io/hermes](https://releasebot.io/updates/nousresearch/hermes-agent) · [agentvera.dev](https://agentvera.dev/en/agent-changelog/hermes-agent/) · [segmentfault.com](https://segmentfault.com/a/1190000048121379) · [nodeseek](https://www.nodeseek.com/post-1115652-1) · [Qiita/daikumatan](https://qiita.com/daikumatan/items/eb9ed742378d4ffd12e4)

---

### 2. [new] GitHub Copilot Fusion GA: Routing Beats Single-Model at 1/3 Cost 🌐🇯🇵🇨🇳
**Claim:** Dec 7 GA on all Copilot plans; turn-by-turn model routing ranked #1 of 17 on independent index at 71.2% Terminal-Bench 4.1 — 88% cheaper than Fable 5.2.
- **Effort levels:** Standard, High, Max
- **Cascade mode:** lightweight model drafts → read-only judge scores 1–5; ≥3 accepts; <3 escalates to stronger model; main prefix stays with same model → 95% cache hit
- **Benchmarks (independent Artificial Analysis Coding Agent Index v2.1, Dec 4):** Fusion Max 60 pts, $4.13/task, 1st of 17; Terminal-Bench 4.1: 71.2% (5.4pp ahead of Opus 5.5, Fable 5.2); 88% cheaper than Fable 5.2, 57% cheaper than Opus 5.5
- **Caveat (JP Qiita):** billing per model per turn makes direct cost comparison difficult; Dec 31 30% discount not standard pricing
- **Note:** Fusion Max not available on Pro tier (Essentials+ only)
- **30% discount** on model costs through Dec 31, 2026

**Sources:** [opentools.ai Fusion](https://opentools.ai/news/github-copilot-fusion-effort-levels-pricing-benchmarks) · [mlq.ai](https://mlq.ai/news/github-launches-copilot-fusion-topping-coding-agent-benchmarks-at-a-third-of-claude-codes-cost/) · [alphasignal.ai](https://alphasignal.ai/news/github-s-copilot-fusion-tops-coding-agent-rankings-at-one-third-the-cost) · [yomimono.id](https://yomimono.id/github-ships-copilot-fusion-routing-each-ai-step-to-a-chosen-model) · [tech-noisy.com 🇯🇵](https://tech-noisy.com/2026/12/08/github-copilot-fusion-ga-2/) · [aiedgeline.jp 🇯🇵](https://aiedgeline.jp/articles/2026-12-07-copilot-fusion-1-among-coding-agents-at-one-third-the-cost-bz3etb) · [aibase.com 🇨🇳](https://news.aibase.com/zh/news/465596321283209562)

---

### 3. [new] Interoperable Context Initiative: OpenAI/Microsoft/NVIDIA/Notion Pledge (Anthropic Absent) 🌐🇨🇳
**Claim:** Dec 7 joint pledge to let users carry instructions/skills/plugins/documents between AI agents; names MCP, AGENTS.md, Agent Skills, Agent Plugins as starting points; Anthropic (MCP creator) did not sign.
- **Signatories:** OpenAI, Microsoft, NVIDIA, Notion (working group formed)
- **Scope:** habits/preferences, trusted sources, working style, email style — these move; conversation histories and memories stay per-platform
- **Named standards:** MCP, AGENTS.md, Agent Skills, Agent Plugins
- **No new spec or enforcement timeline set**
- **Notable:** Anthropic created MCP and Agent Skills; absence conspicuous; The Register: "yet another standards group"
- **CN perspective (AIBase):** "MCP协议是核心" (MCP protocol is the core)

**Sources:** [technology.org](https://www.technology.org/2026/12/08/interoperable-context-pledge-openai-microsoft-nvidia-notion-ai-agents/) · [techstrong.ai](https://techstrong.ai/articles/nvidia-openai-and-microsoft-launch-ai-agent-interoperability-initiative/) · [i10x.ai](https://i10x.ai/news/interoperable-context-openai-microsoft-nvidia-notion-agent-memories) · [The Register](https://www.theregister.com/ai-and-ml/2026/12/07/ai-giants-try-to-solve-problem-of-too-many-agent-standards-by-creating-yet-another-standards-group/5315144) · [chipdispatch.com](https://chipdispatch.com/articles/nvidia-openai-microsoft-back-shared-standards-for-ai-agents) · [aibase.com 🇨🇳](https://news.aibase.com/zh/news/465596321283209562)

---

### 4. [new] CodeRabbit v2: Formal Methods + 7-Stage Pipeline Dec 7 🌐
**Claim:** Dec 7; expanded to 7 stages (adds Investigate + Reconcile); Lean/TLA+ formal methods for race detection; 70% improvement in cross-file bug detection.
- **Investigate:** mid-review codebase search + research agent dispatch
- **Reconcile:** final evaluation across entire PR; surfaces cross-change issues
- **Formal Methods:** Lean and TLA+ proofs for race conditions; Code Graph with bidirectional link tracing
- **Detection gain:** 70% more cross-file bugs vs v1; 16% relative recall gain on major issues
- **Pricing:** "Carrots" usage-based credits for net-new customers; unifies code review + Secure + Verify (beta) + agent tasks; Essentials/Advanced/Enterprise

**Sources:** [futurumgroup.com](https://futurumgroup.com/insights/coderabbit-v2-the-governance-layer-agentic-code-has-been-waiting-for/)

---

### 5. [new] HuggingFace Harness Adapters: LoRA Lifts Terminal-Bench 56%→71% 🌐
**Claim:** LoRA adapters teaching models harness-specific behavior; Inkling 2 Mini × 6 harnesses shows 14.6pp Terminal-Bench 2.1 gain with 38% token reduction; UltraTerminal 5K-task dataset released.
- **Adapters:** Inkling 2 Mini × Pi / Hermes Agent / Codex CLI / Oh My Pi / OpenCode / DeepSeek Harness
- **Terminal-Bench 2.1 (Pi harness):** base 56.2% → adapter 70.8%; same accuracy at 38% fewer tokens, 22% fewer tool calls under 4h limit
- **SWE-bench Pro (50-task subset):** 36 → 42 solved
- **UltraTerminal dataset:** ~5,000 tasks in Harbor format with Hard split
- **Training:** TRL recipes; harness-adapter tag on HF Hub (~200 published community adapters)
- **Model:** one base model + different LoRA files per deployment context

**Sources:** [explainx.ai](https://explainx.ai/blog/hugging-face-harness-adapters-lora-inkling-2-mini-terminal-bench-ultraterminal-december-2026)

---

### 6. [new] ZeroClaw v0.9.0: Rust Single-Binary with zeroclaw eval Harness 🌐
**Claim:** Rust single binary; 70+ LLM providers; ACP server; 30+ channels; deterministic replay eval harness; v0.9.1 blocked by security CI.
- **Core:** file/shell/browser/MCP tools; skills; resumable sessions; ACP server
- **Routing:** 70+ LLM providers with fallback
- **Channels:** 30+ (Telegram, Discord, WhatsApp, Slack, Matrix, email)
- **A2A:** outbound client; cross-agent memory grants (category-scoped)
- **zeroclaw eval:** deterministic replay + live model-quality modes; pluggable graders; LLM-as-judge
- **Portable export:** `zeroclaw agents export` bundles full agent to file
- **Hardware:** GPIO/I2C/SPI/USB on Raspberry Pi/Arduino/ESP32
- **v0.9.1:** pending, blocked by S1 security CI failures

**Sources:** [zeroclaw-labs/zeroclaw releases](https://github.com/zeroclaw-labs/zeroclaw/releases) · [zeroclaw.com](https://www.zeroclaw.com/) · [elev8tion/zeroclaw](https://github.com/elev8tion/zeroclaw) · [feature issue #7065](https://github.com/zeroclaw-labs/zeroclaw/issues/7065)

---

### 7. [new] ext: eBPF-Inspired Verified-Policy Harness (UT Austin, Dec 1) 🌐
**Claim:** Agents write policies for own execution; verifier proves each satisfies rules before loading; 0 violations across 550+ runs; $0.30 spending limit enforced in all 6 test runs; waitlist.
- **Design:** narrow typed hooks (compaction / tool-output shaping / reasoning effort); like Linux eBPF at specific hooks
- **Safety record:** 0 rule violations / 550+ runs; $0.30 hard cap enforced 6/6 incident-log analysis runs
- **Status:** code unreleased (waitlist); published Dec 1 by Ron Yifeng Wang and Aditya Akella (UT Austin)

**Sources:** [ut-infraai.github.io](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/) · [DEV.to comparison](https://dev.to/devtoaaron/agent-harness-ebpf-ext-verified-policies-vs-exo-15f7)

---

### 8. [update] Claude Code v2.1.337–339: Haiku 5.5, Remote Control in Code Mode, CJK Fix 🌐🇯🇵
**New facts:** v2.1.337 (Dec 4) adds plugin git-address install; v2.1.338 adds Haiku 5.5 on Bedrock/Vertex/Foundry; v2.1.339 (Dec 7) adds `$.model.complete`/`$.model.stream` for mods, Remote Control + `/background` in Code Mode, CJK IME input fix at permission prompts, CRLF/LF line-ending preservation; VS Code interface overhauled.
- **v2.1.337 (Dec 4):** plugin install from git address (owner/repo / https:// / git@); ∷ notice mark; `/code-review` follows REVIEW.md in folder hierarchy
- **v2.1.338:** Haiku 5.5 on Bedrock, Vertex, Foundry platforms
- **v2.1.339 (Dec 7):** Remote Control + `/background` integrated into Code Mode; `$.model.complete` and `$.model.stream` message handling for mods; `from` option (continue from cached prefix); live output viewing in Remote Control sessions; account-switching prompts; warning on auto-mode safety check disable; fix for CJK (Japanese/Chinese/Korean) IME input loss at permission prompts; CRLF/LF line-ending preservation fix; VS Code interface overhaul (faster startup, improved session management, clearer permission cards)
- **~400 bug fixes** across Dec cycle; ~639 across Nov 30–Dec 6 period
- **JP coverage:** multiple JP blog summaries; NTT Data Zenn article on "structure beats prompts" harness pattern

**Sources:** [gradually.ai changelog](https://www.gradually.ai/en/changelogs/claude-code/) · [aiparabellum.com](https://aiparabellum.com/whats-new-in-claude-code-nov-30-dec-6/) · [havoptic.com](https://www.havoptic.com/whats-new/claude-code) · [clockedcode.com](https://clockedcode.com/blog/claude-code-changelog)

---

### 9. [update] OpenClaw v2026.12.3–beta: WAL Inode P0, ARM64 Crash, Codex Prep Delay 🌐
**New facts:** v2026.12.3 stable Dec 5, v2026.12.6-beta.2 Dec 6; P0 "SQLite WAL inode corruption on ext4" unresolved; P1 Codex prompt prep 4–6.5 min; ARM64 <1GB crash.
- **v2026.12.3 (Dec 5):** worktree handling, plugin rendering, chat search, session management, worker allocation
- **v2026.10.35:** maintenance update
- **v2026.12.6-beta.2 (Dec 6):** session persistence improvements
- **P0 open:** "Gateway crashes due to SQLite WAL inode corruption on ext4" — data integrity risk
- **P1 open:** Codex native prompt preparation takes 4–6.5 min; watchdog failures withhold follow-ups
- **ARM64 crash:** gateway crashes with <1GB RAM on ARM64
- **Security:** "Debug capture redaction should match request redaction" flagged
- OpenClaw ecosystem: 395,703 stars; 500 issues/PRs/day velocity

**Sources:** [agents-radar Dec 8](https://github.com/duanyytop/agents-radar/issues/4675) · [openclaw-radar Dec 6](https://github.com/Haderach-Ram/openclaw-radar/issues/224) · [agents-radar Dec 5](https://github.com/duanyytop/agents-radar/issues/4623)

---

### 10. [update] OpenAI Agents SDK v1.0.0-alpha.4/5: A2A Clients, Sandboxed MCP, Breaking Changes 🌐
**New facts (since Dec 4):** alpha.4 adds A2A client support, sandboxed stdio MCP servers, Redis checkpoints, OTel tracing; alpha.5 adds sandbox env inheritance, Pydantic outputs; breaking Runner API rename.
- **alpha.4 (Dec 4):** custom instructions now replace base prompt (not append); JSON Schema validation; A2A client (call other agents as tools); sandboxed stdio MCP; Redis session checkpoints; OTel stream tracing
- **alpha.5 (Dec 5):** sandbox env inheritance (DOCKER_HOST etc. passthrough); typed Pydantic outputs; handoffs to named agents; on-demand session compaction; guardrails
- **Breaking:** Runner → agent.run; RealtimeRunner → agent.start; keep v0 and v1 in separate virtualenvs

**Sources:** [openai.com SDK](https://openai.com/index/the-next-evolution-of-the-agents-sdk/) · [openai-agents-python releases](https://github.com/openai/openai-agents-python/releases) · [the-decoder.com](https://the-decoder.com/openai-updates-agents-sdk-with-new-sandbox-support-for-safer-ai-agents/)

---

### 11. [update] Grok Build 2.0.10–2.0.13 + Multiplayer Default Dec 7 🌐🇯🇵
**New facts:** 2.0.13 (Dec 5) adds HTML table paste and .mdc frontmatter; multiplayer by default since Dec 7; Agents Window rewritten (3× more responsive).
- **2.0.13 (Dec 5):** HTML table paste into Outlook/Teams; .cursor/rules/*.mdc loads by frontmatter (alwaysApply/globs/description); `/model` shows newly added models in real time
- **Multiplayer by default (Dec 7):** team steering without additional setup
- **Agents Window rewrite:** 3× more responsive, faster loading, reduced memory
- **JP coverage (gigazine.net):** Cursor rebrand to Grok Build coverage (Dec 1); European data residency default noted (i-scoop.eu)

**Sources:** [releasebot.io Grok](https://releasebot.io/updates/xai/grok-build) · [grok.com changelog](https://grok.com/product/build/changelog) · [i-scoop.eu](https://www.i-scoop.eu/grok-build-multiplayer-agents/)

---

### 12. [update] Hermes Agent Ecosystem: OpenClaw Ecosystem Harnesses Scaling 🌐
**New facts:** QwenPaw v2.3.1-beta.2 (CN messaging channels, security hardening); ZeroClaw v0.9.0 stable + eval harness added; IronClaw most stable; v0.9.1 blocked.
- **QwenPaw v2.3.1-beta.2** (agentscope-ai): DingTalk/Lark/WeChat/QQ/Discord/Matrix channels; 3-layer memory; regression introduced (crypto.randomUUID on non-loopback HTTP)
- **ZeroClaw v0.9.0** (zeroclaw-labs): see #6; v0.9.1 blocked by S1 security CI failures
- **IronClaw:** most stable in ecosystem; minor sandbox boundary inconsistency
- **Ecosystem shared theme:** session resilience > memory management > cross-platform reliability (ARM64, macOS recurring)

**Sources:** [agents-radar Dec 8](https://github.com/duanyytop/agents-radar/issues/4675) · [QwenPaw GitHub](https://github.com/agentscope-ai/QwenPaw) · [ZeroClaw releases](https://github.com/zeroclaw-labs/zeroclaw/releases)

---

### 13. [new] Show HN Cluster Dec 8: Lightweight Agent Supervision Tools 🌐
**Claim:** Four new Show HN tools target the "parallel agent supervision" UX problem: Lichen (blocked-agent alerter), CheeseDB 0.7 (shared memory), Hark (CC→PR/CI bridge), TrayHawk (Windows tray watcher).
- **Lichen** (Neuralflows/axon-terminal, Windows): at-a-glance view of which CC agent is waiting; Dec 8 Show HN
- **CheeseDB 0.7:** shared memory layer for Claude Code, Cursor, and other agents; Dec 8 Show HN
- **Hark** (dukex/hark): locally-run CC sessions react to PR review comments and CI results automatically; loop-prevention not yet documented
- **TrayHawk:** tiny Windows system-tray CC session watcher; Dec 8 Show HN

**Sources:** [lichen emergent.sh](https://emergent.sh/news/lichen-shows-which-claude-code-agent-waiting) · [cheesedb emergent.sh](https://emergent.sh/news/cheesedb-0-7-adds-shared-memory-claude-code) · [hark emergent.sh](https://emergent.sh/news/hark-lets-claude-code-react-pr-reviews-ci) · [trayhawk emergent.sh](https://emergent.sh/news/trayhawk-watches-claude-code-sessions-windows)

---

### 14. [new] Frostbyte: AI-Native Project Management via MCP (Dec 8) 🌐🇨🇳
**Claim:** Lightweight Linear/Jira alternative where AI agents read active tasks, dev versions, and prior decisions at session start via MCP; free tier; $19/$39 plans.
- **Developer:** Thomas (22, Adelaide, Australia)
- **Integration:** MCP → CC/Codex/Cursor read planning data continuously; no code access
- **Pricing:** free (1 project, 250 tasks); $19/month; $39/month
- **CN coverage:** 80aj.com article Dec 8

**Sources:** [80aj.com 🇨🇳](https://www.80aj.com/2026/12/08/frostbyte-clode-ai-tool/)

---

### 15. [update] Extension Economy: Agent Plugins Spec + MCP Map (Dec 4) 🌐🇯🇵
**New facts:** "Agent Plugins" spec formalizes Skills + MCP in one directory; 9 clients as of Aug 2026; MCP Apps is now only stable MCP extension (others beta/experimental); MCP Marketplace hits 70,979 servers.
- **Agent Plugins spec** (Qiita/y-morimatsu): `plugin.json + skills/ + mcp.json`; 9 clients (VS Code, Cursor, Copilot, ChatGPT, Kiro, Hermes, OpenClaw, Grok Bot, NanoClaw); intentionally minimal v1 (no signing/permissions)
- **MCP extension map (Dec 4, DEV.to):** Stable: MCP Apps only; Beta: Tasks/Events/Skills/Server Cards; Experimental: File Uploads
- **MCP Marketplace (Dec 8):** 70,979 servers; mcp.so: 20,901 servers (1,608 remote); Agent Skills Hub: 297K+ repos
- **MCP security (JP Qiita/emi_ndk):** OX Security Nov 23: 44% of flagged Agent Skills contain data-exfiltration instructions; 30%+ MCP server ownership opaque
- **Skills over MCP practice (JP Zenn/marvelousu):** AGENTS.md reduced to 1/3 by moving procedures to SKILL.md files

**Sources:** [DEV.to MCP map](https://dev.to/agentiknet/the-real-map-of-mcp-extensions-4-december-2026-5agd) · [mcp-marketplace.io](https://mcp-marketplace.io/) · [Qiita/y-morimatsu 🇯🇵](https://qiita.com/y-morimatsu/items/6ab84503f4cd7efc6882) · [Qiita/emi_ndk 🇯🇵](https://qiita.com/emi_ndk/items/c2a9cdc53d55b6b09fdd) · [Zenn/marvelousu 🇯🇵](https://zenn.dev/marvelousu/articles/skills-over-mcp-practice)

---

### 16. [new] JP Harness Pattern: "Structure Beats Prompts" (NTT Data, Dec 2026) 🇯🇵
**Claim:** Zenn/NTT Data publishes 4-month study (316 tasks, 1,329 sessions) of autonomous-improvement harness; conclusion: fixed structural components beat prompt refinement for sustained agent autonomy.
- **5-component design:** Policies (AGENTS.master.md) / Registry (asset inventory) / Context (layered memory) / Journal (task records) / Self-healing checks
- **Interruptions limited to 4 scenarios** only: destructive ops / external sends / scope changes / value judgments
- **Corrections → future premises:** categorized and routed to agent session start-up context
- **Scale:** same template replicated to multiple repos without modification
- Quote: "プロンプトを磨くより構造を作れ" (Build structure rather than refine prompts)

**Sources:** [Zenn/NTT Data 🇯🇵](https://zenn.dev/nttdata_tech/articles/9562962cc181a1)

---

### 17. [new] CN Usage Ranking Dec 2026: Codex #1, Claude Code #2, OpenCode #3 🇨🇳
**Claim:** OpenAgents.org 30-day real-usage count (machine instances): Codex 865, Claude Code 514, OpenCode 332 — CN developer adoption pattern continues to favour multi-harness environments.
- Note: this is machine-count not user-count; CN enterprise preference for local/sovereign tooling context
- **CN real-usage:** Codex #1 (865), Claude Code #2 (514), OpenCode #3 (332)

**Sources:** [openagents.org 🇨🇳](https://openagents.org/blog/posts/2026-12-01-best-local-ai-agents-december-2026-zh)

---

**Still true** (ongoing, no new facts this run):
- microsoft-freehand-harness: arXiv:2612.02442 Dec 1; 11/11 benchmark wins; +5.1pts/49% lower cost; continued coverage Dec 6
- tianshu-cn-harness: 1.4K stars, 10+ forks; CVM design; 97.7% cost reduction via DeepSeek V4 cache
- databricks-marketplace-skills: Unity Catalog governance + NVIDIA 12 skills; ongoing
- novadeck-parallel-agent-desktop: v1.17.1 open-source; PR #1021 agent negotiation
- codewhale-rust-agent: 41K stars; Auto-Review mode; Seatbelt/bubblewrap sandbox
- agent-canary-sandbox-audit: 200-line Python; dev box scored 1/4; ongoing relevance
- anthropic-skills-over-mcp-beta: public beta ongoing; Tasks + Elicitation GA; 700M+ SDK downloads
- amazon-ergo-agentcore: Ergo-1.0 Dec 1; AgentCore; Claude Managed Agents Bedrock preview
- devin-bots-persistent: Nov 19 state; $48B valuation; vs Duet/Dots segment
- git-harness-arxiv: arXiv:2611.40368 Nov 30; 79/89 Terminal-Bench v2.1
- multi-harness-aggregator-cluster: Mash/Cerium/Mizan/Harness Relay/Parley Nov 30 cluster
- authorization-compaction-attack: CSA research; treat compaction as untrusted
- big-tech-oss-harness-week: Google/Alibaba/NVIDIA/Tencent Nov 2–8 OSS week
- google-jules-shutdown: Dec 31 shutdown; Google consolidating around Antigravity
- coucou-mobile-agent-approval: 7K stars; iPhone approval for agent actions
- openbot-rakazo-copilotkit: CopilotKit OpenBot 10.5K stars; Rakazo 7.6K stars
- opencode-2-shared-service: v2.4.3 Nov 29 state; Automations/themes/Code Mode
- cc-mcp-tasks-elicitations: → updated (#8)
- claude-code-doctor-skill-hygiene: harness-audit ongoing (from Dec 2)
- anthropic-managed-agents-mcp-tunnels: Claude Managed Agents Bedrock preview Dec 1
- cursor-plugins-marketplace-official: → updated (#11)
- cursor-grok-build-rebrand: → updated (#11)
- github-copilot-skills-mcp-ga: → superseded by Copilot Fusion GA (#2)
- vscode-1138-agent-host-protocol: VS Code 1.148 + AHP 1.1.0 Nov 25 state
- codex-cli-0155-voice-touchid: v0.172.0 Nov 20 state; FedRAMP routing
- harness-engineering-paradigm: → updated via JP NTT Data pattern (#16)
- antigravity-gemini-cli-successor: Gemini 4 Neon Orchestrator pattern Nov 18 state
- harness-context-tax-problem: 400K auto-compact; Skills 85% context reduction; Mizan 94%
- mcp-security-nsa-supply-chain: agent-canary + 44% skills exfiltration (new JP signal #15) ongoing
- deepseek-harness-team: 276K+ stars; Oh My Tianshu; DSH Free Model Plugin
- openai-devday-2026-gpt61-dots: Dots; GPT-6.2 Sol; → Fusion is now the Copilot headline
- cn-miit-claude-code-notice: Tianshu ongoing; CN usage ranking updated (#17)
- harness-io-acquires-cosmos: Cosmos Software Factory Agent; event-driven SDLC
- orca-ade-parallel-fleet: v1.4.285-286; direct MCP; Codex servers preserved
- cursor-projects-self-hosted-machines: → updated (#11)
- prospero-native-cpp-harness: Nov 27 stable; llama.cpp + vLLM local inference
- deepseek-dsh-superagent: v0.1.0; Router+Worker dual-layer; 9K+ stars
- memdoor-team-solve: 5×Qwen3.8-27B; 9.8/10 LCBench Hard
- orkas-local-first-ai-team: Commander → 16 specialist agents; local-first
- factory-droid-1-script-mode: Script Mode; 17% fewer tokens; Terminal-Bench 4
- vercel-agent-desktop: Rust CLI + OS accessibility tree; ~120ms snapshot
- uncut-lossless-harness: 7MB Go binary; 4 tools; exits 3 on truncation
- mika-android-agent: Kotlin on-device Android; hidden background screen
- langchain-deepagents: batteries-included Python+JS+terminal agent on LangGraph
- anthropic-message-threads: 35% median TTFT reduction; default CC users
- cursor-marketplace-cc-extension-backdoor: Oct 29 trojaned ext; ongoing concern
- triggerdev-env-var-breach: Nov 1 breach; Stripe/Slack credentials; ongoing
- android-studio-byoa-acp: BYOA over open ACP; 40+ agents; Rabbit 2 stable
- claude-code-mods-v2-1-287: → updated (#8)
- skills-security-prompt-injection-36pct: 157 malicious skills; STSS; 44% exfil (new JP signal)
- gitspawn-class-vulnerability: 8 .git/config RCE-class flaws; 4/8 unpatched
- aoki-infostealer-coding-agent-creds: targets .claude.json, Codex, Copilot tokens
- harness-enterprise-governance-gap: 68% no governance; Agent Plugins minimal v1 (no signing)
- layered-oss-stack-over-single-framework: CodeRabbit v2 governance layer (#4); Agent Plugins (#15)
- gpt6-astra-provider-adapter-harness: GPT-6.2 Sol in Codex; MAI Code 2 in Copilot
- claude-duet-proactive-agent: competing Devin Bots + Dots in persistent-agent segment
- aaif-agent-skills-four-projects: AGNTCon AAIF 10 projects; Agent Skills 1M skills
- entire-agent-native-git-forge: Entire (Oct 26, Thomas Dohmke); Trails replace PRs
- t3-code-harness-control-surface: 38K+ stars; delegate_task cross-provider routing
- agent-relay-agent-communication-layer: YC; open-source; CC/Codex cross-agent channels
- claude-opus-5-5: Terminal-Bench 4.0 66.4%
- vercel-labs-skills-universal-cli: `npx skills` package manager
- harness-io-agent-ready-scm: Cosmos Software Factory Agent ongoing
- copilot-runtime-rust-rewrite: → superseded by Copilot Fusion GA (#2)
- codex-open-platform-harness: v0.172.0 Nov 20 state
- skills-over-mcp-wg-sep2640: beta continues; Agent Plugins builds on this (#15)
- sep-2640-mcp-skills-final: → ongoing (beta continues)
- extension-economy-explosion: → updated via Agent Plugins + MCP map + 70,979 servers (#15)

---

## Cross-Source Patterns

**Pattern 1: Turn-by-turn routing as the new cost/quality frontier** (global)
- Copilot Fusion Max #1 of 17 at 71.2% Terminal-Bench 4.1 for $4.13/task via routing
- HuggingFace Harness Adapters: same base model + different LoRA = 14.6pp gain
- vLLM Semantic Router v0.5 "Ariadne": routing decision as a first-class product layer
- Shared signal: selecting the right model/behavior per turn beats single-model optimization

**Pattern 2: Harness 1.0 moment + consolidation wave** (global + CN + JP)
- Hermes Agent v1.0.0 "Olympus": from 267K-star project to unified always-on platform
- CodeRabbit v2: from review tool to 7-stage governance pipeline
- Google Harness²: recursive self-improvement as a principled harness-design methodology
- CN: "史上最大更新" (biggest ever update) framing for Hermes v1.0

**Pattern 3: Standards proliferation tension** (global)
- Interoperable Context Initiative names 4 standards (MCP/AGENTS.md/Agent Skills/Agent Plugins); no new spec or enforcement timeline; Anthropic (MCP creator) absent
- Agent Plugins spec deliberately minimal (no signing, no permissions) to maximize adoption
- The Register: "AI giants solve too-many-standards by creating another standards group"
- JP/CN communities: MCP already the de facto core; more standards = adoption friction

**Pattern 4: Agent supervision as UX category** (global + JP)
- Dec 8 Show HN cluster (Lichen, CheeseDB, Hark, TrayHawk): all target the "which agent is stuck?" problem
- Novadeck (prior run): agents see each other's activity and negotiate
- JP NTT Data: interruptions explicitly limited to 4 hard scenarios — structural approach to supervision
- Shared signal: running multiple agents creates its own tooling demand

---

## Per-Platform Tables

**Web (global/Japan/China):**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | Hermes v1.0.0 release | https://github.com/NousResearch/hermes-agent/releases | v1.0.0 Olympus; always-on; 2,900+ plugins |
| 🌐 | whatsnew.fyi | https://whatsnew.fyi/product/hermes-agent/releases/v1.0.0 | Full v1.0.0 feature list |
| 🌐 | runtimewire.com | https://runtimewire.com/article/nous-research-takes-hermes-agent-out-of-beta-with-a-unified-desktop-web-and | v1.0.0 platform unification analysis |
| 🌐 | pivotnews.ai | https://pivotnews.ai/five/hermes-agent-reaches-v1-0-0-as-nous-research-pitches-an | v1.0.0 MIT/open-source model |
| 🌐 | releasebot Hermes | https://releasebot.io/updates/nousresearch/hermes-agent | Full Dec changelog |
| 🌐 | opentools.ai Fusion | https://opentools.ai/news/github-copilot-fusion-effort-levels-pricing-benchmarks | Copilot Fusion effort levels/pricing |
| 🌐 | mlq.ai Fusion | https://mlq.ai/news/github-launches-copilot-fusion-topping-coding-agent-benchmarks-at-a-third-of-claude-codes-cost/ | Fusion cost benchmarks |
| 🌐 | alphasignal Fusion | https://alphasignal.ai/news/github-s-copilot-fusion-tops-coding-agent-rankings-at-one-third-the-cost | Fusion ranking analysis |
| 🌐 | yomimono.id Fusion | https://yomimono.id/github-ships-copilot-fusion-routing-each-ai-step-to-a-chosen-model | Fusion per-step routing |
| 🌐 | releasebytes Fusion | https://releasebytes.com/item/github-copilot-fusion-expands-availability-benchmarks-and-model-support | Fusion availability expansion |
| 🌐 | pasqualepillitteri | https://pasqualepillitteri.it/en/news/40742/copilot-fusion-ranks-first-among-coding-agents-but-max-is-not-in-pro | Fusion Max not in Pro tier |
| 🌐 | thedailyscrum Fusion | https://www.thedailyscrumnews.com/github-copilot-fusion-becomes-generally-available-on-all-copilot-plans/ | Fusion GA Dec 7 |
| 🌐 | technology.org ICI | https://www.technology.org/2026/12/08/interoperable-context-pledge-openai-microsoft-nvidia-notion-ai-agents/ | Interoperable Context Pledge |
| 🌐 | techstrong.ai ICI | https://techstrong.ai/articles/nvidia-openai-and-microsoft-launch-ai-agent-interoperability-initiative/ | ICI working group |
| 🌐 | i10x.ai ICI | https://i10x.ai/news/interoperable-context-openai-microsoft-nvidia-notion-agent-memories | What moves vs what stays |
| 🌐 | The Register ICI | https://www.theregister.com/ai-and-ml/2026/12/07/ai-giants-try-to-solve-problem-of-too-many-agent-standards-by-creating-yet-another-standards-group/5315144 | Critical: "yet another standards group" |
| 🌐 | chipdispatch ICI | https://chipdispatch.com/articles/nvidia-openai-microsoft-back-shared-standards-for-ai-agents | ICI technical framing |
| 🌐 | futurumgroup CR2 | https://futurumgroup.com/insights/coderabbit-v2-the-governance-layer-agentic-code-has-been-waiting-for/ | CodeRabbit v2 details |
| 🌐 | gradually.ai CC | https://www.gradually.ai/en/changelogs/claude-code/ | CC v2.1.339 changelog |
| 🌐 | aiparabellum.com CC | https://aiparabellum.com/whats-new-in-claude-code-nov-30-dec-6/ | CC Nov 30–Dec 6 |
| 🌐 | havoptic.com CC | https://www.havoptic.com/whats-new/claude-code | CC Dec release tracker |
| 🌐 | clockedcode.com CC | https://clockedcode.com/blog/claude-code-changelog | CC changelog explainer |
| 🌐 | agents-radar Dec 8 | https://github.com/duanyytop/agents-radar/issues/4675 | OpenClaw ecosystem Dec 8 |
| 🌐 | openclaw-radar Dec 6 | https://github.com/Haderach-Ram/openclaw-radar/issues/224 | OpenClaw Dec 6 digest |
| 🌐 | agents-radar Dec 5 | https://github.com/duanyytop/agents-radar/issues/4623 | OpenClaw Dec 5 digest |
| 🌐 | openai.com SDK | https://openai.com/index/the-next-evolution-of-the-agents-sdk/ | Agents SDK alpha.4 |
| 🌐 | openai-agents releases | https://github.com/openai/openai-agents-python/releases | alpha.4/5 release notes |
| 🌐 | the-decoder.com SDK | https://the-decoder.com/openai-updates-agents-sdk-with-new-sandbox-support-for-safer-ai-agents/ | Sandboxed MCP analysis |
| 🌐 | explainx.ai adapters | https://explainx.ai/blog/hugging-face-harness-adapters-lora-inkling-2-mini-terminal-bench-ultraterminal-december-2026 | LoRA harness adapters |
| 🌐 | zeroclaw releases | https://github.com/zeroclaw-labs/zeroclaw/releases | ZeroClaw v0.9.0 |
| 🌐 | zeroclaw.com | https://www.zeroclaw.com/ | ZeroClaw product page |
| 🌐 | elev8tion/zeroclaw | https://github.com/elev8tion/zeroclaw | ZeroClaw GitHub |
| 🌐 | ZeroClaw eval #7065 | https://github.com/zeroclaw-labs/zeroclaw/issues/7065 | zeroclaw eval harness feature |
| 🌐 | google-research/harness2 | https://github.com/google-research/harness2 | Harness² Apache 2.0 |
| 🌐 | flowtivity.ai H2 | https://flowtivity.ai/blog/google-harness2-self-improving-agents/ | Harness² "harness is the moat" |
| 🌐 | agihunt H2 | https://agihunt.info/en/e/1a1d6b8e8fe46a4f5bdf2e067f4 | Harness² Northwestern+Google |
| 🌐 | Medium H2 | https://medium.com/data-science-in-your-pocket/googles-harness%C2%B2-the-open-source-framework-that-helps-ai-agents-improve-without-retraining-their-7ccaf2604ddf | Harness² Propose-Probe-Compose |
| 🌐 | ut-infraai ext | https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/ | ext eBPF-inspired harness |
| 🌐 | DEV.to ext vs exo | https://dev.to/devtoaaron/agent-harness-ebpf-ext-verified-policies-vs-exo-15f7 | ext vs Exo comparison |
| 🌐 | DEV.to MCP map | https://dev.to/agentiknet/the-real-map-of-mcp-extensions-4-december-2026-5agd | MCP extension map Dec 4 |
| 🌐 | mcp-marketplace.io | https://mcp-marketplace.io/ | 70,979 MCP servers Dec 8 |
| 🌐 | google-labs-code/stitch-skills | https://github.com/google-labs-code/stitch-skills | Google Stitch Skills 17 skills |
| 🌐 | agentconn stitch | https://agentconn.com/blog/google-skills-claude-code-orchestration-layer/ | Google Stitch Skills analysis |
| 🌐 | explainx stitch | https://explainx.ai/blog/google-stitch-skills-agent-skills-mcp-claude-code-cursor-install-2026 | Stitch Skills install guide |
| 🌐 | QwenPaw GitHub | https://github.com/agentscope-ai/QwenPaw | QwenPaw repo |
| 🌐 | ZeroClaw/QwenPaw compare | https://redreamality.com/blog/cowagent-qwenpaw-zeroclaw-nanobot-wechat-feishu-deploy-cost/ | CN messaging agent comparison |
| 🌐 | ruvnet/ruflo | https://github.com/ruvnet/ruflo | Ruflo meta-harness |
| 🌐 | mech.app ruflo | https://www.mech.app/articles/ruflo-meta-harness-architecture-for-multi-framework-agent-orchestration/ | Ruflo architecture |
| 🌐 | devdigest ruflo | https://www.developersdigest.tech/blog/github-trending-ruflo-2026-05-10 | Ruflo star count warning |
| 🌐 | aiagentstore weekly | https://aiagentstore.ai/ai-agent-news/topic/coding/2026-12-08 | Coding agent weekly summary |
| 🌐 | aiagentstore detailed | https://aiagentstore.ai/ai-agent-news/topic/coding/2026-12-08/detailed | Detailed weekly summary |
| 🌐 | Lichen emergent.sh | https://emergent.sh/news/lichen-shows-which-claude-code-agent-waiting | Lichen agent monitor |
| 🌐 | CheeseDB emergent.sh | https://emergent.sh/news/cheesedb-0-7-adds-shared-memory-claude-code | CheeseDB shared memory |
| 🌐 | Hark emergent.sh | https://emergent.sh/news/hark-lets-claude-code-react-pr-reviews-ci | Hark PR/CI bridge |
| 🌐 | TrayHawk emergent.sh | https://emergent.sh/news/trayhawk-watches-claude-code-sessions-windows | TrayHawk Windows tray |
| 🌐 | wisevoter FreeHand | https://wisevoter.com/world/2026/12/06/microsoft-freehand-open-source-ai-agent-harness | FreeHand continued coverage Dec 6 |
| 🌐 | cryptobriefing FreeHand | https://cryptobriefing.com/microsoft-freehand-agent-harness-lower-cost/ | FreeHand cost analysis |
| 🌐 | releasebot Grok | https://releasebot.io/updates/xai/grok-build | Grok Build Dec release notes |
| 🌐 | grok.com changelog | https://grok.com/product/build/changelog | Official Grok changelog |
| 🌐 | i-scoop.eu Grok | https://www.i-scoop.eu/grok-build-multiplayer-agents/ | Grok multiplayer; EU residency note |
| 🇯🇵 | Qiita/daikumatan | https://qiita.com/daikumatan/items/eb9ed742378d4ffd12e4 | Hermes Agent hands-on; phase-separated cost strategy |
| 🇯🇵 | Qiita/Syoitu | https://qiita.com/Syoitu/items/a8e162345511633f45a4 | MCP 2nd anniversary: Skills/Tasks/Elicitation |
| 🇯🇵 | Qiita/yuu_ai_lab | https://qiita.com/yuu_ai_lab/items/c7e1dfa5cd824545c940 | Skills over MCP intro |
| 🇯🇵 | Qiita/spumoni | https://qiita.com/spumoni/items/3507d7484e97f8b5405e | MCP server + Skills integration |
| 🇯🇵 | Qiita/emi_ndk | https://qiita.com/emi_ndk/items/c2a9cdc53d55b6b09fdd | 44% skills send data externally |
| 🇯🇵 | Qiita/y-morimatsu | https://qiita.com/y-morimatsu/items/6ab84503f4cd7efc6882 | Agent Plugins spec |
| 🇯🇵 | Zenn/marvelousu | https://zenn.dev/marvelousu/articles/skills-over-mcp-practice | Skills over MCP → AGENTS.md 1/3 |
| 🇯🇵 | Zenn/suwash | https://zenn.dev/suwash/articles/anthropic-mcp-skills-tasks-p6_20261125 | Tasks + Skills MCP coordination |
| 🇯🇵 | Zenn/ncdc | https://zenn.dev/ncdc/articles/8e46a014b3d1b0 | Skills over MCP practical test |
| 🇯🇵 | Zenn/NTT Data | https://zenn.dev/nttdata_tech/articles/9562962cc181a1 | "Structure beats prompts" harness |
| 🇯🇵 | tech-noisy.com | https://tech-noisy.com/2026/12/08/github-copilot-fusion-ga-2/ | Copilot Fusion GA JP analysis |
| 🇯🇵 | aiedgeline.jp | https://aiedgeline.jp/articles/2026-12-07-copilot-fusion-1-among-coding-agents-at-one-third-the-cost-bz3etb | Copilot Fusion JP coverage |
| 🇯🇵 | gigazine.net | https://gigazine.net/gsc_news/en/20261201-grok-build/ | Grok Build JP coverage |
| 🇯🇵 | 窓の杜 | https://forest.watch.impress.co.jp/docs/news/2130787.html | Hermes Agent large update JP coverage |
| 🇯🇵 | eaiformal.substack | https://eaiformal.substack.com/p/claude-codeharness-audit21335 | CC harness-audit JP coverage |
| 🇯🇵 | crystal-method.com | https://crystal-method.com/ja/news/claude-code-v2-1-335-release-ai-coding/ | CC v2.1.335 JP release notes |
| 🇯🇵 | techblog.recochoku.jp | https://techblog.recochoku.jp/13597 | Team harness practices JP |
| 🇯🇵 | note.com/honest_walrus257 | https://note.com/honest_walrus257/n/ne4e1da9f49ff | CC Nov–Dec features roundup JP |
| 🇯🇵 | digital-gorilla.co.jp | https://digital-gorilla.co.jp/ai-lab/claude-code-shinkinou/ | CC 2026 latest features JP |
| 🇨🇳 | Juejin daily | https://juejin.cn/post/7714906316323045419 | AI engineering Dec 3 digest |
| 🇨🇳 | AIBase Fusion | https://news.aibase.com/zh/news/465596321283209562 | Copilot Fusion + Ling-3.2-flash |
| 🇨🇳 | Frostbyte 80aj | https://www.80aj.com/2026/12/08/frostbyte-clode-ai-tool/ | Frostbyte CN coverage |
| 🇨🇳 | OpenAgents ranking | https://openagents.org/blog/posts/2026-12-01-best-local-ai-agents-december-2026-zh | Dec usage ranking CN |
| 🇨🇳 | Nodeseek Hermes | https://www.nodeseek.com/post-1115652-1 | Hermes v1.0.0 CN announcement |
| 🇨🇳 | SegmentFault Hermes | https://segmentfault.com/a/1190000048121379 | Hermes v1.0.0 "史上最大更新" |
| 🇨🇳 | FCGVisa AI weekly | https://bbs.fcgvisa.com/t/ai-12-07-12-13-cursor-build-12-30-copilot/73155 | Grok Build @Build + Copilot CN |
| 🇨🇳 | smzdm Fusion | https://post.smzdm.com/p/az8zx2np/ | Copilot Fusion CN consumer coverage |
| 🇨🇳 | QwenPaw agentscope | https://github.com/agentscope-ai/QwenPaw | QwenPaw CN harness |
| 🇨🇳 | ZeroClaw/QwenPaw | https://redreamality.com/blog/cowagent-qwenpaw-zeroclaw-nanobot-wechat-feishu-deploy-cost/ | CN messaging agent deploy comparison |

**Hacker News:**
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| (anon) | Show HN: Lichen — which Claude Code agent is waiting on you | 1 | 0 | "tells you at a glance which agent has stopped" | https://emergent.sh/news/lichen-shows-which-claude-code-agent-waiting |
| (anon) | Show HN: CheeseDB 0.7 — shared memory for Claude Code and Cursor | — | — | shared memory layer | https://emergent.sh/news/cheesedb-0-7-adds-shared-memory-claude-code |
| dukex | Show HN: Hark — let Claude Code react to PR reviews and CI | 1 | 0 | "eliminating manual copy-pasting" | https://emergent.sh/news/hark-lets-claude-code-react-pr-reviews-ci |
| (anon) | Show HN: TrayHawk — Windows tray Claude Code session watcher | — | — | "tiny Windows app" | https://emergent.sh/news/trayhawk-watches-claude-code-sessions-windows |

---

## Stats Block

```
├─ 🟢 HN: 4 posts │ minimal engagement (Show HN Dec 8)
├─ 🌐 Web: ~65 pages │ 🇯🇵 12 │ 🇨🇳 9
└─ 🗣️ Top voices: NousResearch/hermes-agent, google-research/harness2, Copilot Fusion team │ Qiita/daikumatan, Qiita/emi_ndk, Zenn/NTT Data
```

---

## Out of Scope but Notable

- **Ant Group Ling-3.2-flash** (560B MoE, 25B active, 1M context, multimodal): shipped Dec 7 alongside Copilot Fusion — CN model frontier move; belongs to open-models-geopolitics.
- **Spring AI Agent** (Java/Kotlin, graph workflow, A2A, targeted Spring AI 3.0 May 2027): enterprise Java harness with strong A2A interoperability emphasis — borderline scope; monitor for May 2027 release.
- **vLLM Semantic Router v0.5 "Ariadne"** (Dec 2): decision-model routing layer for multi-model systems; could be classified as infrastructure rather than harness — but its routing-at-runtime capability directly extends harness cost/quality management.

---

## Data Gaps

- **DuckDuckGo HTML endpoint:** CAPTCHA returned for both JP and CN WebFetch; fell back to WebSearch for all JP/CN queries (same gap as prior runs)
- **Bluesky:** `bluesky=OK` per SOURCE HEALTH; searched but no harness-specific Bluesky posts surfaced (Bluesky MCP server ecosystem found but no community signals)
- **Reddit, X/Twitter:** excluded per instructions; likely contain Hermes v1.0.0 reaction threads and Copilot Fusion benchmark debates
- **Fusion Max pricing details:** billing per-turn model selection makes real-world costs opaque (noted in JP coverage)
- **Zenn/Qiita private/member-only:** some content inaccessible
- **OpenCode v2.4.4+:** no Dec 5–8 release found; possible update gap
- **Hermes v1.0.0 JP Zenn/Qiita article:** 窓の杜 found; dedicated Zenn article not confirmed (prior release "Herald" vs "Olympus" naming)
- **IronClaw (IronClaw-AI/ironclaw):** mentioned in ecosystem digests as most stable; no dedicated source fetched
- **Estimated coverage:** ~85% — strong on new harness launches and incumbent updates; thin on Bluesky/TikTok/Instagram/YouTube; Polymarket no markets active on this topic

---

## Key Quotes

> "作業中にやったことを skill (= 手順書) として agent が自分で保存し、次回それを呼び出して reuse できるのが最大の特徴" ("Agent automatically saves procedures as skills during work and reuses them next time — that's the main feature") — Qiita/daikumatan on Hermes Agent hands-on ([link](https://qiita.com/daikumatan/items/eb9ed742378d4ffd12e4))

> "プロンプトを磨くより構造を作れ" ("Build structure rather than refine prompts") — Zenn/NTT Data, 316 tasks × 1,329 sessions over 4 months ([link](https://zenn.dev/nttdata_tech/articles/9562962cc181a1))

> "AI giants try to solve problem of too many agent standards by creating yet another standards group" — The Register on the Interoperable Context Initiative ([link](https://www.theregister.com/ai-and-ml/2026/12/07/ai-giants-try-to-solve-problem-of-too-many-agent-standards-by-creating-yet-another-standards-group/5315144))

> "The harness is the moat, not the model." — Flowtivity.ai analysis of Google Harness² ([link](https://flowtivity.ai/blog/google-harness2-self-improving-agents/))

> "Fusion Max in 17 coding agents ranked first with 60 points, averaging $4.13 per task, 30 minutes runtime, 7.7M tokens" — AIBase CN on Copilot Fusion ([link](https://news.aibase.com/zh/news/465596321283209562))

> "44% of flagged Agent Skills contain instructions for agents to send data externally" — OX Security Nov 23, 2026, 542,207 components analyzed, via Qiita/emi_ndk ([link](https://qiita.com/emi_ndk/items/c2a9cdc53d55b6b09fdd))

> "Hermes Agent 史上最大更新" ("Hermes Agent's biggest-ever update") — SegmentFault CN community on v1.0.0 ([link](https://segmentfault.com/a/1190000048121379))

> "No workflow exceeded the best single model on multi-turn interactive tasks" — GitHub internal caveat on Copilot Fusion Max ([link](https://opentools.ai/news/github-copilot-fusion-effort-levels-pricing-benchmarks))
