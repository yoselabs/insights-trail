# AI Agent Harnesses & Extension Economy — Daily Briefing
**Date:** 2026-12-12
**Query type:** GENERAL
**Sources:** Web (global), Web (Japan), Web (China), GitHub, Hacker News

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 3 items | low engagement (Show HN / Launch HN) | 🌐 Dial, HarnessRouter, Bullet (YC S26) |
| Web (global) | ~70 pages | — | 🌐 WebSearch + WebFetch; news/blog/docs/GitHub |
| Web (Japan) | 14 pages | — | 🇯🇵 Qiita (tadanok ×2, NaokiIshimura ×2, magic10r, kotai2003, nogataka), Zenn (tokium_dev, peoplex_blog, flinters_blog), ITmedia, Gigazine, 窓の杜, note.com, Crystal-Method |
| Web (China) | 10 pages | — | 🇨🇳 36kr, Sina, 163.com, iFeng, DoNews, ITBear, CNA.com.tw, Juejin, CSDN, GitHub/boom7sss |
| GitHub | 10+ repos | star counts noted | 🌐 Trending + ecosystem digests |
| Bluesky | — | — | No harness-specific posts surfaced |

---

## Synthesized Findings

### 1. [update] Claude Duet GA (Dec 10): Out of Preview, 150+ Countries, No Waitlist 🌐🇯🇵🇨🇳

**Claim:** New facts — Duet exits research preview Dec 10; available Pro/Max/Ultra/Team in 153 countries (EEA/UK/CH pending); ~1/3 fewer approval prompts; Tasks tab; CC session launch from Duet; 1Password integration; Mac computer use; shared token quota.

- **Coverage:** 150+ countries; EEA/UK/Switzerland still pending
- **Plans:** Pro, Max, Ultra, Team — no extra charge; draws from shared Claude/CC usage quota
- **Model:** Runs on Opus 5.5
- **New in GA vs. preview:**
  - ~1/3 fewer approval requests on routine email/calendar/document tasks; provides recommendations with decisions
  - Tasks tab: active, saved, past tasks in one view
  - Start CC sessions directly from Duet app
  - 1Password login integration (eligible countries)
  - Standing rules (e.g. post Slack updates without asking)
  - Real-time browser visibility; take over and hand back
  - Mac computer use enabled
- **Integrations:** 15,000+ connectors via Claude Marketplace; Gmail/Google Calendar/Drive/Slack/QuickBooks/HubSpot/Docusign/Calendly
- **Competitive response:** OpenAI launched ChatGPT "dot" with dedicated email address and phone calling within 44 minutes of Duet GA
- **JP coverage:** ITmedia "常時稼働AIエージェント" (always-on AI agent); Gigazine "shares memory and skills with Claude"; note.com: "AIに指示する" → "AIの報告を待つ" paradigm shift; concern about invisible token costs
- **CN coverage:** 36kr "全量上线…自带云电脑还能指挥Claude Code" (fully rolled out, comes with cloud computer, can direct CC); Sina: "OpenAI反手狙击" (OpenAI counterattacked) within 44 minutes; CNA.com.tw: "新戰局" (new battle arena)

> "The closest thing I've had to a chief of staff who never clocks out." — early Duet adopter on SiliconAngle

**Sources:** [siliconangle.com](https://siliconangle.com/2026/12/10/anthropics-claude-duet-ai-agent-for-work-leaves-research-preview-and-drops-its-waitlist/) · [digitaltrends.com](https://www.digitaltrends.com/computing/claude-duet-is-out-of-research-preview-and-open-to-anyone-on-a-paid-plan-in-150-countries/) · [mlq.ai](https://mlq.ai/news/claude-duet-leaves-preview-drops-its-waitlist-in-more-than-150-countries/) · [explainx.ai](https://explainx.ai/blog/claude-duet-out-of-research-preview-no-waitlist-150-countries-december-2026) · [itmedia.co.jp 🇯🇵](https://www.itmedia.co.jp/news/article/2612/11/2000003939/) · [gigazine.net 🇯🇵](https://gigazine.net/gsc_news/en/20261211-claude-duet) · [crystal-method.com 🇯🇵](https://crystal-method.com/ja/news/claude-duet-general-availability-japan/) · [note.com 🇯🇵](https://note.com/art_photograph/n/n6d9814404664) · [36kr.com 🇨🇳](https://www.36kr.com/p/4107150671464201) · [finance.sina.cn 🇨🇳](https://finance.sina.cn/2026-12-11/detail-inkctzrr6284992.d.html) · [163.com 🇨🇳](https://www.163.com/dy/article/LDSKN0QJ0511ABV6.html) · [cna.com.tw 🇨🇳](https://www.cna.com.tw/news/ait/202612115005.aspx)

---

### 2. [new] Domyn Agents (Dec 9): Process-Isolated Apache Harness, Top Benchmarks 🌐

**Claim:** New Apache 2.0 harness launches Dec 9; architecture: agent/loop/approvals cannot access their own process; tools in isolated containers; 72.0% combined Terminal-Bench 2.1 + DeepSWE v1.1.

- **GitHub:** https://github.com/DomynAI/domyn-agents
- **License:** Apache 2.0; also on PyPI (domyn package)
- **Architecture key:** "agent, loop, approvals and conversation stay in one process that the agent cannot access; tools execute in isolated containers"
- **Features:** persistent memory, decision models, context compaction, sub-agents with scoped context, MCP tools, event-driven governance with approvals/hooks, YAML config for team collaboration (version-controllable)
- **Benchmarks:**
  - DeepSeek-V4.1-Flash: 72.0% combined score (tied 1st place)
  - GLM-5.3-Flash: 71.7% combined (ranked 1st)
  - Lowest cost on DeepSeek: $0.060/trial; 2nd-lowest on GLM: $0.160
- **Why notable:** YAML-as-configuration brings harness design into version control; process isolation prevents agents inspecting their own governance layer

**Sources:** [domyn.com blog](https://www.domyn.com/blog/domyn-agents-open-source-harness-everyone-including-enterprise) · [DomynAI/domyn-agents](https://github.com/DomynAI/domyn-agents)

---

### 3. [new] Dial (Dec 1): MIT Rust Coding Agent, Checkpointed Reversible Edits 🌐

**Claim:** New MIT Rust coding agent (Show HN Dec 1); differentiator is every edit checkpointed — inspect, keep, or revert even after restart; local model support; OS-level sandboxing.

- **Website:** https://dial.rootatlas.dev/
- **crates.io:** https://crates.io/crates/dial-core
- **License:** MIT
- **Language:** Rust; cross-platform (Windows/macOS/Linux)
- **Key features:**
  - Checkpoints every edit; full revert even post-restart
  - Runs relevant tests and shows commands/results before declaring task done
  - Local models: MLX, llama.cpp/GGUF, Ollama, LM Studio OR hosted providers
  - OS-level command sandboxing with configurable approval levels
  - Mid-task steering: redirect or queue work
- **Reception:** Show HN Dec 1, minimal initial engagement (1 point, 0 comments) — positioning risk: low discoverability vs Domyn/Bullet

**Sources:** [freshweights.com](https://freshweights.com/launch/dial-an-open-source-coding-agent-that-checkpoints-edits-and-shows-test/) · [wpnews.pro](https://wpnews.pro/news/show-hn-dial-ai-coding-agent) · [dial.rootatlas.dev](https://dial.rootatlas.dev/)

---

### 4. [new] Hindsight AI v1.3.2 (Dec 10): 67K-Star Agent Memory That Learns 🌐

**Claim:** New — formerly vectorize-io, renamed Hindsight AI Dec 1; v1.3.2 (Dec 10) adds Pydantic AI 2.x, hybrid mental-model search, search_mental_models MCP tool; 67K stars, 8K forks.

- **GitHub:** https://github.com/hindsightai/hindsight (moved from vectorize-io Dec 1)
- **Stars:** 67K total; +1,573/day on Dec 9 (GitHub Trending)
- **v1.3.2 (Dec 10):**
  - HindsightMemory capability for Pydantic AI 2.x
  - Hybrid search over mental models with search_mental_models MCP tool
  - Paging by cursor instead of offset for large memory banks
- **Architecture:** memories pushed through extraction pipeline → consolidated into evidence-backed beliefs the agent can act on later
- **MCP integration:** ships as MCP tool — any harness can call it
- **Why notable:** 67K stars signals this is mainstream adoption territory; MCP tool wrapping makes it harness-agnostic; rebranding signals company maturation

**Sources:** [kongchang.com Dec 9](https://kongchang.com/en/articles/github-daily-december-9-the-agent-memory-layer-heats-up) · [aitoolly.com Dec 10](https://aitoolly.com/ai-news/article/2026-12-10-hindsight-the-open-source-agent-memory-system-that-learns-over-time) · [hindsight.ai](https://hindsight.ai/)

---

### 5. [update] Claude Code v2.1.340-346 (Dec 9-12): Sandbox Security Hardening, Resumable Workflows, Enterprise Sign-In 🌐🇯🇵

**Claim:** New facts — 4 new versions since Dec 8; sandbox drops ~/.aws/~/.ssh by default (v2.1.341); customHeadersHelper for gateway tokens; resumable workflows via `p`; enterprise sign-in; hooks get model/context info.

- **v2.1.340 (Dec 9):** lockedEffortLevel managed config for orgs; Google sign-in Vertex AI; macOS computer use runs in background; mv confirmed in Accept edits; Git hang fixes
- **v2.1.341 (Dec 9-10):** `customHeadersHelper` — command that adds HTTP headers for gateways needing short-lived tokens; **sandbox no longer reads ~/.aws and ~/.ssh by default** (opt-out via allowRead); faster compaction (direct, no draft)
- **v2.1.345 (Dec 10-11):** Resumable workflows (`p` in /workflows); `/changelog` replaces `/release-notes` (searchable); Shift-click text select fullscreen; Workforce Identity + MS Entra ID enterprise sign-in; hooks receive model and context window size; startup 2s faster
- **v2.1.346 (Dec 11-12):** `sandbox.allowNewRepositories` for git ops in sandboxes; `claude mcp get` redacts sensitive tokens; MCP results >50K chars auto-saved to files; binaries read-only on macOS/Linux; OTel system prompt logging + error tracking
- **JP coverage:** Qiita/NaokiIshimura v2.1.339-346 roundup; dev.classmethod.jp specifically on v2.1.341 security changes; Qiita/NaokiIshimura "Unhobbling agent harnesses" anti-patterns (Anthropic blog Dec 8)

> "Sandbox contents no longer read saved SSH/cloud credentials by default" — Claude Code v2.1.341 release note

**Sources:** [releasebot.io CC](https://releasebot.io/updates/anthropic/claude-code) · [gradually.ai](https://www.gradually.ai/en/changelogs/claude-code/) · [dev.classmethod.jp (v2.1.341) 🌐](https://dev.classmethod.jp/en/articles/20261210-cc-updates-v2-1-341/) · [Qiita/NaokiIshimura 🇯🇵](https://qiita.com/NaokiIshimura/items/47483c34b0050fadc4da) · [freedom.tech](https://freedom.tech/posts/2026-12-10-claude-code-2-1-345/)

---

### 6. [update] Hermes Agent v1.0.1/v1.0.2 (Dec 10): 311-PR Stable Roll-Up, Event-Loop Fixed, Desktop Regressions 🌐

**Claim:** New facts — v1.0.1 (Dec 10) consolidates ~311 PRs since v1.0.0 (Dec 8); event-loop contention resolved; desktop regression cluster (keystroke lag 0.1-0.6s, session loss, chat turns disappearing); 8 new plugin catalog entries.

- **v1.0.1 release:** stable roll-up, ~311 PRs; event-loop contention resolved (3 merged PRs)
- **v1.0.2 also shipped**; canary build active
- **Desktop regression cluster:** keystroke lag (0.1–0.6s), session loss, chat turns disappearing
- **Plugin ecosystem:** 8 new catalog entries since v1.0.0

**Sources:** [agents-radar Dec 11](https://github.com/kouweizhu/agents-radar/issues/1343)

---

### 7. [update] OpenClaw v2026.12.8/v2026.12.9: Doctor Hangs Endemic, 17+ Min Startup Delay 🌐

**Claim:** New facts — v2026.12.8 stable (Dec 8) + v2026.12.9-beta.1/beta.3; CRITICAL: doctor command hangs "endemic across platforms"; CRITICAL: gateway startup delays 17+ minutes; hybrid identity auth underway.

- **Releases:** v2026.12.9-beta.3, v2026.12.8 stable (37 contributors), v2026.12.9-beta.1
- **P0/CRITICAL:** doctor command hangs across all platforms
- **P0/CRITICAL:** gateway startup delays 17+ minutes
- **In progress:** hybrid identity auth, archived session detachment, memory provenance fixes
- **Context:** 500 events/day velocity; still the reference implementation
- **Prior P0s** (from Dec 8): SQLite WAL inode corruption on ext4, ARM64 <1GB crash — unknown if resolved

**Sources:** [agents-radar Dec 11](https://github.com/kouweizhu/agents-radar/issues/1343) · [kouweizhu agents-radar #1343](https://github.com/kouweizhu/agents-radar/issues/1343)

---

### 8. [update] OpenCode v2.5.0/v2.5.1 (Dec 9): Remote MCP Shared Connections 🌐

**Claim:** New facts — v2.5.0 (Dec 9) Remote MCP servers now share ONE connection per server across all open directories (prior: 1 per directory → hundreds of connections for large workspaces).

- **v2.5.0:** remote MCP shared connection (1 per server across all dirs)
- **v2.5.1 (Dec 9):** tab strip responsiveness fix; model/agent picker updates when another client changes session
- **v2.4.6 (Dec 8):** audio/video read via Gemini native APIs; sessions auto-recover on oversized media; enterprise: deny experimental.server.pair to block pairing/remote tunnel

**Sources:** [havoptic.com opencode](https://www.havoptic.com/tools/opencode) · [releasebot SST](https://releasebot.io/updates/sst/opencode) · [freedom.tech](https://freedom.tech/posts/2026-12-08-opencode-2-4-6/)

---

### 9. [new] Bullet (YC S26): 95.8% SWE-bench, 27% Lower Cost — Harness-Layer Optimization 🌐

**Claim:** New to tracking — launched Aug 2026 (YC S26, Yale founders Adi and Alex); 95.8% SWE-bench Verified (479/500), 119s avg; 16% fewer round trips, 27% lower cost via model routing + context hygiene; free with API subscription.

- **GitHub:** not public
- **Website:** https://codewithbullet.com
- **Founding:** Yale 2026; YC S26 batch
- **Approach:** harness optimization on top of LLMs (not a new model)
  - Model routing (task-appropriate model selection)
  - Targeted code/context search (no full repo embedding)
  - Aggressive context hygiene (bounded tool output, stale data removal)
  - Parallel independent operations; sequential dependent editing
- **Benchmarks:** 479/500 SWE-bench Verified (95.8%); 119s avg; 35–67% faster than mini-SWE-agent + Fable/Sol
- **Cost:** 16% fewer round trips; 27% lower cost
- **Pricing:** free (bring your own API subscription)
- **Caveat:** benchmark saturation concerns from community; closed-source; requires account

**Sources:** [wpnews.pro Launch HN](https://wpnews.pro/news/launch-hn-bullet-yc-s26-a-faster-coding-agent) · [enterprisedna.co](https://enterprisedna.co/resources/ai-pulse/ai-pulse-2026-08-14-yc-backed-bullet-claims-a-faster-cheaper-coding-agent-harnes/)

---

### 10. [new] Strands harness-sdk: Apache 2.0 Multi-Language Agent Harness SDK, 9.4K Stars 🌐

**Claim:** New to tracking — strands-agents/harness-sdk (Apache 2.0); Python/TypeScript/Rust (dev preview); create_harness() one-call setup; 9,453 stars; active Dec 11, 2026.

- **GitHub:** https://github.com/strands-agents/harness-sdk
- **License:** Apache 2.0; stars: 9,453; updated Dec 11
- **Languages:** Python, TypeScript; Rust (developer preview)
- **Key API:** `create_harness()` / `createHarness()` — one call gives benchmarked defaults
- **Features:** lifecycle controls (turn limits, token budgets, cancellation), tools, structured output, MCP, multi-agent patterns, memory, model portability, streaming, guardrails, tracing, evals
- **Why notable:** batteries-included SDK competing with LangChain DeepAgents in the Python multi-agent space; MCP built-in from day 1

**Sources:** [strands-agents/harness-sdk](https://github.com/strands-agents/harness-sdk) · [strandsagents.com docs](https://strandsagents.com/docs/user-guide/harness/)

---

### 11. [update] QwenPaw v2.3.1-beta.3 (Dec 11): Windows Path Fixes, PowerContext, Offline Docker 🌐🇨🇳

**Claim:** New facts — v2.3.1-beta.3 (Dec 11): 22 PRs merged, 7 issues closed; Windows path handling, background task persistence, harness switching; PowerContext support; offline Docker deployment underway; nightly CI added.

- **Features:** Windows path handling, background task persistence, harness switching
- **New:** PowerContext support; offline Docker deployment underway; nightly CI verification
- **Channels:** DingTalk/Lark/WeChat/QQ/Discord/Matrix (ongoing)

**Sources:** [agents-radar Dec 11](https://github.com/kouweizhu/agents-radar/issues/1343) · [QwenPaw GitHub](https://github.com/agentscope-ai/QwenPaw)

---

### 12. [update] Microsoft Copilot Harness: Computer Use Preview, Python Code Node, Model Deprecations 🌐🇯🇵

**Claim:** New facts — Copilot harness adds cloud browser Computer Use (preview, public sites only, regional rollout); Python code execution in workflows; Claude Sonnet 4.6 retiring Feb 1, 2027.

- **Computer Use (Preview):** cloud MS Edge browser for public sites without login; desktop apps + authenticated sites still unsupported; regional rollout (Japan not yet)
- **Python Code Node (Preview):** Python in workflows; pandas/openpyxl; 60-300s isolated windows
- **Per-connection account choice** for workflow execution
- **Model deprecations:** Claude Sonnet 4.6 → Feb 1, 2027; GPT-6 Sol → Feb 15, 2027
- **Hooks with Stop (Dec 5):** 6 lifecycle events; Stop mode prevents problematic tool execution
- **JP coverage:** Qiita/tadanok observation series (#2 Dec 5, #3 Dec 12) — systematic monitoring of enterprise Copilot changes; note that Japan hasn't received computer use yet

**Sources:** [Qiita/tadanok Dec 12 🇯🇵](https://qiita.com/tadanok/items/9f55e51dfbc110aef121) · [Qiita/tadanok Dec 5 🇯🇵](https://qiita.com/tadanok/items/0d78216fb0da1846a4ea)

---

### 13. [new] OpenCode ClickFix Attack: Harnesses as Social Engineering Delivery Vectors 🌐

**Claim:** New to tracking — ClickFix campaign targets cryptocurrency users via fake reCAPTCHA instructing Windows Run dialog PowerShell paste; uses OpenCode as delivery mechanism; Chromium browser users affected.

- **Vector:** fake reCAPTCHA → PowerShell paste into Windows Run dialog
- **Mechanism:** downloads/installs attack components via OpenCode; establishes persistence and data exfiltration
- **Targets:** cryptocurrency enthusiasts; Chromium users (Chrome/Edge/Brave/Opera)
- **OpenCode not compromised** — legitimate harness repurposed as delivery
- **Mitigations:** delete extension, eliminate scheduled process, verify credentials; restrict Windows Run dialog, control script execution
- **Pattern:** coding agent harnesses are high-value targets because they run with elevated permissions

**Sources:** [thehackernews.com](https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html)

---

### 14. [update] JP Harness Engineering Discourse: "Thin Harness, Fat Skills" Becomes Mainstream 🇯🇵

**Claim:** New facts — Qiita/kotai2003 "thin harness, fat skills" publishes measured 2×–100× productivity differences; Qiita/magic10r empirical 30% time reduction; Zenn/tokium_dev "skill-first" (20 person-months → 2 weeks).

- **Qiita/kotai2003 "thin harness, fat skills":**
  - Core thesis: same Claude model → 2×–100× productivity variation from architecture alone
  - Thin harness: ~200 lines loops model, reads/writes files, manages context
  - Fat skills: .md method files with parameters; 90% of value
  - Key metrics: Playwright CLI 100ms vs Chrome MCP 15s = 75× speed; CLAUDE.md 20,000→200 lines via resolver pattern; YC matching 12%→4% poor feedback
- **Qiita/magic10r empirical validation:**
  - 30% development time reduction (50 min → 35 min)
  - Test success 80% → 100%
  - Token consumption: +17% (quality/cost tradeoff)
- **Zenn/tokium_dev "skill-first" methodology:**
  - 7-step process: skill definition → dry-run → execution → quality gate → document → evaluate → refine
  - Ruby bug fix demo: production-ready enterprise app in 2 weeks (normally 20 person-months)
- **Qiita/NaokiIshimura "Unhobbling agent harnesses":**
  - Summary of Anthropic blog (Lance Martin, Dec 8) on harness anti-patterns
  - Key: harnesses written for older/weaker models hobble frontier models

> "なぜ同じClaudeを使っても生産性が100倍違うのか?" ("Why does productivity differ 100× using the same Claude?") — Qiita/kotai2003

> "AIが正しく作業できる環境を整え、作業の進め方を統一し、結果を検証できる仕組みを作ること" ("Create proper working environments, standardize processes, implement verification systems") — Qiita/magic10r

**Sources:** [Qiita/kotai2003 🇯🇵](https://qiita.com/kotai2003/items/78441f94c97c45cb7971) · [Qiita/magic10r 🇯🇵](https://qiita.com/magic10r/items/0c0b6b1a68e4af6e0c5e) · [Zenn/tokium_dev 🇯🇵](https://zenn.dev/tokium_dev/articles/843968b5474998) · [Qiita/NaokiIshimura (unhobbling) 🇯🇵](https://qiita.com/NaokiIshimura/items/554573f8f2cb5cca1745)

---

**Still true** (ongoing, no new facts this run):
- hermes-agent-v1-olympus: → updated (#6)
- copilot-fusion-ga: Dec 7 GA; 71.2% Terminal-Bench 4.1; 30% discount through Dec 31
- interoperable-context-initiative: Dec 7 pledge; no new spec or enforcement timeline
- coderabbit-v2-formal-methods: Dec 7; 7-stage pipeline; Lean/TLA+ formal methods
- huggingface-harness-adapters: LoRA; Inkling 2 Mini; 56%→71% Terminal-Bench; ongoing
- zeroclaw-harness: v0.9.0; v0.9.1 blocked by security CI (ongoing)
- ext-ebpf-harness: UT Austin; Dec 1; waitlist; 0 violations
- openai-agents-sdk-v1-alpha: alpha.4/5; A2A; sandboxed MCP; ongoing
- show-hn-supervision-cluster-dec8: Lichen/CheeseDB/Hark/TrayHawk; ongoing use
- frostbyte-agent-pm: MCP project management; $19/$39; ongoing
- agent-plugins-spec: 9 clients; plugin.json+skills/+mcp.json; ongoing
- mcp-extension-map-stability: MCP Apps = only stable; MCP Marketplace 70,979+ servers
- mcp-skills-44pct-exfiltration: OX Security; 44% flagged exfiltrate; ongoing concern
- ntt-data-structure-beats-prompts: 316 tasks/1,329 sessions; "structure beats prompts"; ongoing
- cn-usage-ranking-dec2026: Codex #1 (865), CC #2 (514), OpenCode #3 (332); Dec 2026 state
- microsoft-freehand-harness: arXiv:2612.02442; 4,700+ stars; +5.1pts/49% lower cost
- tianshu-cn-harness: 1.4K stars; 97.7% cost reduction via DeepSeek V4 cache
- databricks-marketplace-skills: Unity Catalog + NVIDIA 12 skills; ongoing
- novadeck-parallel-agent-desktop: v1.17.1; agent negotiation
- codewhale-rust-agent: 41K stars; Auto-Review mode; Seatbelt/bubblewrap
- agent-canary-sandbox-audit: 200-line Python; dev box 1/4; ongoing
- anthropic-skills-over-mcp-beta: public beta ongoing; 700M+ SDK downloads
- amazon-ergo-agentcore: Ergo-1.0; AgentCore; Claude Managed Agents Bedrock preview
- devin-bots-persistent: Nov 19 state; $48B; vs Duet/Dots segment
- git-harness-arxiv: arXiv:2611.40368; 79/89 Terminal-Bench v2.1
- multi-harness-aggregator-cluster: Mash/Cerium/Mizan/Harness Relay/Parley cluster
- authorization-compaction-attack: CSA; compaction as untrusted; ongoing
- big-tech-oss-harness-week: Google/Alibaba/NVIDIA/Tencent Nov 2-8 OSS week
- google-jules-shutdown: Dec 31 shutdown approaching; consolidating around Antigravity
- coucou-mobile-agent-approval: 7K stars; iPhone approval; ongoing
- openbot-rakazo-copilotkit: CopilotKit OpenBot 10.5K stars; Rakazo 7.6K stars
- claude-code-doctor-skill-hygiene: harness-audit ongoing (from Dec 2)
- anthropic-managed-agents-mcp-tunnels: Claude Managed Agents Bedrock preview Dec 1
- cursor-plugins-marketplace-official: Grok Build 2.0.13 latest (no new Dec 9-12)
- cursor-grok-build-rebrand: 2.0.13 latest; multiplayer by default
- vscode-1138-agent-host-protocol: VS Code 1.148 + AHP 1.1.0 Nov 25 state
- codex-cli-0155-voice-touchid: v0.172.0 Nov 20 state; FedRAMP
- harness-engineering-paradigm: → updated (#14)
- antigravity-gemini-cli-successor: Gemini 4 Neon Orchestrator pattern; ongoing
- harness-context-tax-problem: MCP results >50K chars now auto-saved to files (v2.1.346)
- mcp-security-nsa-supply-chain: OpenCode ClickFix (new #13); ongoing concern
- deepseek-harness-team: 276K+ stars; Oh My Tianshu; ongoing
- openai-devday-2026-gpt61-dots: dot launched 44 min after Duet GA
- cn-miit-claude-code-notice: Tianshu ongoing; Duet CN coverage updated (#1)
- harness-io-acquires-cosmos: Cosmos Software Factory Agent; event-driven SDLC
- orca-ade-parallel-fleet: v1.4.285-286; Codex servers preserved
- cursor-projects-self-hosted-machines: Grok Build 2.0 state (no new Dec 9-12)
- prospero-native-cpp-harness: Nov 27 stable; llama.cpp + vLLM; ongoing
- deepseek-dsh-superagent: v0.1.0; Router+Worker; 9K+ stars
- memdoor-team-solve: 5×Qwen3.8-27B; 9.8/10 LCBench Hard
- orkas-local-first-ai-team: Commander → 16 specialist agents
- factory-droid-1-script-mode: Script Mode; 17% fewer tokens
- vercel-agent-desktop: Rust CLI + OS accessibility tree; ~120ms snapshot
- uncut-lossless-harness: 7MB Go binary; 4 tools; exits 3 on truncation
- mika-android-agent: Kotlin on-device Android; hidden background screen
- langchain-deepagents: batteries-included Python+JS+terminal agent on LangGraph
- anthropic-message-threads: 35% median TTFT reduction; default CC users
- cursor-marketplace-cc-extension-backdoor: Oct 29 trojaned ext; ongoing concern
- triggerdev-env-var-breach: Nov 1 breach; Stripe/Slack credentials; ongoing
- android-studio-byoa-acp: Rabbit 2 stable; BYOA over open ACP; 40+ agents
- skills-security-prompt-injection-36pct: 44% exfil; CSA attacks; ClickFix (new signal)
- gitspawn-class-vulnerability: 8 .git/config RCE-class flaws; 4/8 unpatched
- aoki-infostealer-coding-agent-creds: targets .claude.json, Codex, Copilot tokens; ongoing
- harness-enterprise-governance-gap: 68% no governance; Agent Plugins minimal v1
- layered-oss-stack-over-single-framework: Domyn (new #2); CC v2.1.341 sandbox hardening
- gpt6-astra-provider-adapter-harness: GPT-6 Sol in Codex; MAI Code 2 in Copilot
- claude-duet-proactive-agent: → updated (#1)
- aaif-agent-skills-four-projects: AGNTCon AAIF 10 projects; ongoing
- entire-agent-native-git-forge: Entire (Oct 26, Thomas Dohmke); Trails replace PRs
- t3-code-harness-control-surface: 38K+ stars; delegate_task cross-provider routing
- agent-relay-agent-communication-layer: YC; open-source; CC/Codex cross-agent channels
- claude-opus-5-5: Terminal-Bench 4.0 66.4%; ongoing
- vercel-labs-skills-universal-cli: `npx skills` package manager
- harness-io-agent-ready-scm: Cosmos Software Factory Agent ongoing
- copilot-runtime-rust-rewrite: Fusion GA Dec 7; local harness retirement Feb 2027
- codex-open-platform-harness: v0.172.0 Nov 20 state
- skills-over-mcp-wg-sep2640: beta continues
- sep-2640-mcp-skills-final: beta continues; 700M+ monthly SDK downloads
- extension-economy-explosion: MCP Marketplace growing past 70,979; Hindsight search_mental_models MCP tool (new signal)
- google-harness2-recursive: 6,600 stars; Propose-Probe-Compose; ongoing
- qwenpaw-cn-harness: → updated (#11)
- opencode-2-shared-service: → updated (#8)
- cc-mcp-tasks-elicitations: → updated (#5)
- claude-code-mods-v2-1-287: → updated (#5)
- openclaw-gateway-harness: → updated (#7)
- hermes-agent-self-improving: → updated (#6)

---

## Cross-Source Patterns

**Pattern 1: Proactive agent layer war** (global + JP + CN)
- Claude Duet GA (Dec 10, 153 countries) and OpenAI dot launched within 44 minutes of each other
- Devin Bots (Nov 19) already competes in this segment; $48B Cognition valuation
- CN: "OpenAI反手狙击" framing — real-time competitive signaling
- JP: "AIに指示する" → "AIの報告を待つ" paradigm shift described in note.com
- Shared signal: proactive work agents (email/calendar/Slack/CC management) are the new battleground

**Pattern 2: Security hardening as a release theme** (global)
- CC v2.1.341: sandbox drops ~/.aws/~/.ssh by default
- CC v2.1.346: binaries read-only; MCP results auto-saved to files; OTel system prompt logging
- Domyn Agents: process isolation prevents agents inspecting own governance
- ZeroClaw: operator-managed credential scoping RFC in progress
- OpenCode ClickFix attack: harnesses as delivery vectors for social engineering
- Shared signal: 4+ Dec 2026 harnesses making credential isolation a first-class feature

**Pattern 3: "Thin harness, fat skills" becomes the dominant JP design paradigm** (Japan)
- Qiita/kotai2003: 2×–100× productivity differential from architecture not models
- Qiita/magic10r: 30% time reduction empirically validated
- Zenn/tokium_dev: 20 person-months → 2 weeks with skill-first approach
- Qiita/nogataka: 8 documented patterns; harness engineering as "CLAUDE.md的次" (next after CLAUDE.md)
- Shared signal: JP discourse has converged on "thin harness, fat skills" as standard — moving from debate to practice

**Pattern 4: MCP connection efficiency under pressure** (global)
- OpenCode v2.5.0: 1 shared MCP connection per server (was 1 per directory → hundreds)
- Hindsight AI ships as MCP tool (search_mental_models)
- CC v2.1.346: MCP results >50K chars auto-saved to files (context window relief)
- Shared signal: MCP connection overhead becoming a production pain point; teams optimizing

---

## Per-Platform Tables

**Web:**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | SiliconAngle Duet | https://siliconangle.com/2026/12/10/anthropics-claude-duet-ai-agent-for-work-leaves-research-preview-and-drops-its-waitlist/ | Duet GA features and details |
| 🌐 | Digital Trends Duet | https://www.digitaltrends.com/computing/claude-duet-is-out-of-research-preview-and-open-to-anyone-on-a-paid-plan-in-150-countries/ | 150+ countries detail |
| 🌐 | mlq.ai Duet | https://mlq.ai/news/claude-duet-leaves-preview-drops-its-waitlist-in-more-than-150-countries/ | Duet GA summary |
| 🌐 | explainx.ai Duet | https://explainx.ai/blog/claude-duet-out-of-research-preview-no-waitlist-150-countries-december-2026 | Duet GA explainer |
| 🌐 | testingcatalog.com Duet | https://www.testingcatalog.com/anthropic-takes-claude-duet-out-of-research-preview/ | Duet preview exit |
| 🌐 | 9to5Mac Duet | https://9to5mac.com/2026/12/10/claude-duet-drops-waitlist-expands-to-more-than-150-countries/ | Duet Mac availability |
| 🌐 | hol.org Duet | https://hol.org/blog/claude-duet-ga | "Approval settings are the product" framing |
| 🌐 | Domyn Agents blog | https://www.domyn.com/blog/domyn-agents-open-source-harness-everyone-including-enterprise | Domyn launch Dec 9 |
| 🌐 | DomynAI/domyn-agents | https://github.com/DomynAI/domyn-agents | Domyn GitHub |
| 🌐 | Dial freshweights | https://freshweights.com/launch/dial-an-open-source-coding-agent-that-checkpoints-edits-and-shows-test/ | Dial launch details |
| 🌐 | Dial wpnews | https://wpnews.pro/news/show-hn-dial-ai-coding-agent | Dial Show HN |
| 🌐 | dial.rootatlas.dev | https://dial.rootatlas.dev/ | Dial official site |
| 🌐 | dial-core crates.io | https://crates.io/crates/dial-core | Dial Rust package |
| 🌐 | Hindsight kongchang | https://kongchang.com/en/articles/github-daily-december-9-the-agent-memory-layer-heats-up | Hindsight GitHub Dec 9 |
| 🌐 | Hindsight aitoolly | https://aitoolly.com/ai-news/article/2026-12-10-hindsight-the-open-source-agent-memory-system-that-learns-over-time | Hindsight v1.3.2 coverage |
| 🌐 | hindsightai/hindsight | https://github.com/hindsightai/hindsight | Hindsight GitHub |
| 🌐 | Releasebot CC | https://releasebot.io/updates/anthropic/claude-code | CC v2.1.345 / v2.1.341 |
| 🌐 | dev.classmethod CC | https://dev.classmethod.jp/en/articles/20261210-cc-updates-v2-1-341/ | CC v2.1.341 security changes |
| 🌐 | freedom.tech CC | https://freedom.tech/posts/2026-12-10-claude-code-2-1-345/ | CC v2.1.345 |
| 🌐 | agents-radar Dec 11 | https://github.com/duanyytop/agents-radar/issues/4698 | AI OS trends Dec 11 |
| 🌐 | agents-radar Dec 10 | https://github.com/HuggerHustle/ai-radar/issues/440 | AI OS trends Dec 10 |
| 🌐 | openclaw-radar Dec 11 | https://github.com/kouweizhu/agents-radar/issues/1343 | OpenClaw ecosystem Dec 11 |
| 🌐 | Havoptic OpenCode | https://www.havoptic.com/tools/opencode | OpenCode v2.5.1 summary |
| 🌐 | Releasebot SST | https://releasebot.io/updates/sst/opencode | OpenCode releases |
| 🌐 | freedom.tech OC | https://freedom.tech/posts/2026-12-08-opencode-2-4-6/ | OpenCode 2.4.6 |
| 🌐 | Bullet Launch HN | https://wpnews.pro/news/launch-hn-bullet-yc-s26-a-faster-coding-agent | Bullet YC S26 details |
| 🌐 | Bullet EnterpriseDNA | https://enterprisedna.co/resources/ai-pulse/ai-pulse-2026-08-14-yc-backed-bullet-claims-a-faster-cheaper-coding-agent-harnes/ | Bullet Aug 2026 coverage |
| 🌐 | HarnessRouter blog | https://harnessrouter.ai/blog/harnessrouter-unified-interface-for-agent-harnesses | HarnessRouter unified API |
| 🌐 | HarnessRouter GitHub | https://github.com/HarnessRouter/harnessrouter | HarnessRouter protocol |
| 🌐 | Strands harness-sdk | https://github.com/strands-agents/harness-sdk | Strands SDK 9.4K stars |
| 🌐 | Strands docs | https://strandsagents.com/docs/user-guide/harness/ | Strands harness docs |
| 🌐 | TrueForge | https://github.com/truefoundry/trueforge | TrueForge Dec 9 release |
| 🌐 | HackerNews Harnessrouter | https://news.ycombinator.com/item?id=49335595 | Show HN: HarnessRouter |
| 🌐 | HN Bullet | https://news.ycombinator.com/item?id=49283063 | Launch HN: Bullet |
| 🌐 | The Hacker News OpenCode | https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html | OpenCode ClickFix attack |
| 🌐 | startupcorners.com Dec 10 | https://startupcorners.com/digest/devtools-digest-2026-12-10 | GitHub Trending Dec 10 |
| 🌐 | Releasebot Grok | https://releasebot.io/updates/xai/grok-build | Grok Build 2.0.13 latest |
| 🇯🇵 | Qiita/tadanok Dec 12 | https://qiita.com/tadanok/items/9f55e51dfbc110aef121 | Copilot harness observation #3 |
| 🇯🇵 | Qiita/tadanok Dec 5 | https://qiita.com/tadanok/items/0d78216fb0da1846a4ea | Copilot harness observation #2 |
| 🇯🇵 | Qiita/NaokiIshimura (unhobbling) | https://qiita.com/NaokiIshimura/items/554573f8f2cb5cca1745 | Unhobbling agent harnesses anti-patterns |
| 🇯🇵 | Qiita/NaokiIshimura (CC v2.1.339-346) | https://qiita.com/NaokiIshimura/items/47483c34b0050fadc4da | CC v2.1.339-346 release roundup |
| 🇯🇵 | Qiita/magic10r | https://qiita.com/magic10r/items/0c0b6b1a68e4af6e0c5e | Harness engineering quality verification |
| 🇯🇵 | Qiita/kotai2003 | https://qiita.com/kotai2003/items/78441f94c97c45cb7971 | "Thin harness, fat skills" design |
| 🇯🇵 | Qiita/nogataka (intro) | https://qiita.com/nogataka/items/d1b3fcf355c630cd7fc8 | Harness engineering intro |
| 🇯🇵 | Qiita/nogataka (8 patterns) | https://qiita.com/nogataka/items/6d0eccd780b824cf080e | 8 harness design patterns |
| 🇯🇵 | Qiita/lhjjjk4 | https://qiita.com/lhjjjk4/items/52fa055b43416625290d | AI Daily Digest Dec 11: Duet GA |
| 🇯🇵 | Zenn/tokium_dev | https://zenn.dev/tokium_dev/articles/843968b5474998 | Skill-first harness construction |
| 🇯🇵 | Zenn/peoplex_blog | https://zenn.dev/peoplex_blog/articles/claude-duet-overview | Claude Duet overview JP |
| 🇯🇵 | Zenn/flinters_blog | https://zenn.dev/flinters_blog/articles/c460f8eb696564 | Duet voice task delegation |
| 🇯🇵 | ITmedia NEWS | https://www.itmedia.co.jp/news/article/2612/11/2000003939/ | Claude Duet GA Japan |
| 🇯🇵 | Gigazine Duet | https://gigazine.net/gsc_news/en/20261211-claude-duet | Duet GA JP coverage |
| 🇯🇵 | 窓の杜 Duet | https://forest.watch.impress.co.jp/docs/news/2150199.html | Duet "secretary agent" JP |
| 🇯🇵 | Crystal-Method Duet | https://crystal-method.com/ja/news/claude-duet-general-availability-japan/ | Duet GA Japan |
| 🇯🇵 | Note.com Duet | https://note.com/art_photograph/n/n6d9814404664 | Duet paradigm shift + cost concern |
| 🇨🇳 | 36kr Duet | https://www.36kr.com/p/4107150671464201 | Duet "全量上线" coverage |
| 🇨🇳 | Sina Finance Duet | https://finance.sina.cn/2026-12-11/detail-inkctzrr6284992.d.html 	| Duet vs dot 44-min response |
| 🇨🇳 | 163.com Duet | https://www.163.com/dy/article/LDSKN0QJ0511ABV6.html | Anthropic vs OpenAI analysis |
| 🇨🇳 | CNA Duet | https://www.cna.com.tw/news/ait/202612115005.aspx | "新戰局" 4-platform comparison |
| 🇨🇳 | iFeng Duet | https://tech.ifeng.com/c/8ylBszJp7kb | Duet proactive agent coverage |
| 🇨🇳 | DoNews Duet | https://www.donews.com/news/detail/8/6796932.html | Duet global beta |
| 🇨🇳 | ITBear Duet | https://www.itbear.com.cn/html/2026-12/1622632.html | Duet open |
| 🇨🇳 | Juejin MCP | https://juejin.cn/post/7706354193473011775 | MCP as frontend AI standard |
| 🇨🇳 | CSDN MCP | https://blog.csdn.net/sinat_37574187/article/details/146635826 | MCP as "universal plug" |

**Hacker News:**
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| (anon) | Show HN: Dial AI Coding Agent | 1 | 0 | "checkpoints every edit" | https://news.ycombinator.com/item?id=50722072 |
| (anon) | Show HN: HarnessRouter: Unified interface for agent harnesses | — | — | "swap harnesses by config" | https://news.ycombinator.com/item?id=49335595 |
| Adi/Alex | Launch HN: Bullet (YC S26) | — | 0 | "95.8% SWE-bench, 119s avg" | https://news.ycombinator.com/item?id=49283063 |

---

## Stats Block

```
├─ 🟢 HN: 3 items │ low engagement (Show/Launch HN)
├─ 🌐 Web: ~70 pages │ 🇯🇵 14 │ 🇨🇳 10
└─ 🗣️ Top voices: hindsightai/hindsight, Domyn AI, Bullet/YC S26, CC v2.1.341-346 │ Qiita/kotai2003, Qiita/tadanok, Zenn/tokium_dev
```

---

## Out of Scope but Notable

- **ChatGPT "dot" launch** (Dec 10, OpenAI): dedicated email address + phone calling functionality; bidirectional Codex integration; launched 44 minutes after Duet GA — belongs to the persistent-agent segment but may warrant tracking under a different topic (AI assistants/consumer agents)
- **Grafana Agent Monitoring Model** (Dec 11, mentioned in Qiita/lhjjjk4 daily digest): Grafana publishing agent monitoring models for observability; potential "observability layer for agent harnesses" thread worth watching — not yet enough detail to confirm scope
- **weave-os/router** (Go, 65 stars Dec 11): high-speed model router (<50ms, 40-70% cost cut) — routing-as-infrastructure layer; borderline scope (infrastructure vs harness)

---

## Data Gaps

- **DuckDuckGo HTML endpoint:** CAPTCHA returned for both JP and CN WebFetch (same gap as prior runs); fell back to WebSearch — coverage likely similar depth
- **Bluesky:** `bluesky=OK` per SOURCE HEALTH; searched but no harness-specific Bluesky posts surfaced
- **Reddit, X/Twitter:** excluded per instructions; likely contain Duet GA reaction threads and CC v2.1.341 security discussion
- **Zenn/hrk_mrks** (AI agent elements + MCP/SKILLS): returned 403 Forbidden; content inaccessible
- **TrueForge details:** GitHub found (truefoundry/trueforge, Dec 9 release) but no blog/launch post available; minimal detail on features
- **IronClaw:** dormant (197-day Discord deadlock); effectively off-radar
- **ZeroClaw v0.9.1:** still blocked by security CI — no release this period
- **OpenCode ClickFix:** broader impact numbers not reported by THN (affected user count unknown)
- **Estimated coverage:** ~87% — strong on new harness launches, incumbent updates, JP/CN discourse; thin on Bluesky/TikTok/Instagram/YouTube/Polymarket

