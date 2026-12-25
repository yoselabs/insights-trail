# Agent Harnesses & Extension Economy — Daily Briefing
**Date:** 2026-12-25
**Query type:** GENERAL
**Sources:** GitHub Trending, Hacker News, Web (global), Web (Japan), Web (China), Qiita, Zenn, note, Juejin, CSDN

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 15+ items | N/A | 🌐 Show HN + Ask HN Dec 2026 |
| Web (global) | 85+ pages | — | 🌐 WebSearch + WebFetch; GitHub releases, dev blogs, news |
| Web (Japan) | 10 pages | — | 🇯🇵 Qiita, Zenn, note, Speaker Deck |
| Web (China) | 8 pages | — | 🇨🇳 Juejin, CSDN, Aliyun; Zhihu 403 blocked |

---

## Synthesized Findings

### 1. [new] NVIDIA NOCA v0.0.1: open-source computer-use with 5 controls outside the model 🌐

**Claim:** NVIDIA shipped NOCA Dec 19 (Apache-2.0, Go CLI + Python agent), reaching 88.1% OSWorld and 76.4% WebArena-Verified with Claude Opus 5.5 by enforcing 5 security controls in the sandbox, not inside the model.
- **Release:** v0.0.1 Dec 19; trended GitHub Dec 22 (+1,607 stars)
- **Architecture:** Docker-backed OpenShell sandbox; three controllers (Computer, Browser, Shell); three modes (Native / Codex / Lite)
- **5 controls:** (1) separation of authority, (2) observation-bound actions, (3) reconciliation over replay, (4) exact-call approvals, (5) evidence-gated completion
- **Key property:** host credentials stay on operator inference router, not inside sandbox; agents cannot exfiltrate API keys directly
- **Limitation:** agent inherits target user account permissions on linked machine
- **Sources:** [agentplaybox](https://agentplaybox.com/news/nvidia-noca-open-computer-agent-launch/), [dev.to](https://dev.to/arhan_khan/nvidia-noca-an-open-computer-use-agent-with-a-cli-587i), [alphasignal](https://alphasignal.ai/repo/nvidia-releases-noca-a-sandboxed-agent-that-clicks-types-and-browses), [explainx](https://explainx.ai/blog/nvidia-noca-five-controls-computer-use-agents-december-2026), [GitHub](https://github.com/NVIDIA/NOCA)

### 2. [update] Hermes Agent v1.1.0 "The Marquee Release" (Dec 23): 16-step computer use + Plugin SDK 🌐

**Claim:** New fact since Dec 18: v1.1.0 ships 16-step computer use planning (3 tasks measured 191.3→159.4s), Python Plugin SDK beta, 49 FAL video models, SSH machine management, proactive context compaction (10-40s→0.1s), and voice latency 8.8-12.5s→1.2-2.2s.
- **Scale:** 9,880 commits, 2,250 merged PRs, 850+ contributors since v1.0.0
- **New models:** Claude Opus 5.6, Sonnet 5.6, Gemini Helium, GPT-6.3 Astra; Inkling 2 Mini local (16GB GPU)
- **SSH machines:** `hermes machines add <name>` saves SSH remote; chat runs commands and edits files on it
- **Earlier versions (1.0.5-1.0.7):** SSH device naming; Kling 4.5 Preview + reference audio; crash recovery; faster chat; faded text hints
- **Sources:** [freedom.tech](https://freedom.tech/posts/2026-12-23-hermes-agent-1-1-0/), [dev.to](https://dev.to/paullovelace/hermes-agent-v110-is-live-plugin-sdk-16-step-computer-use-and-49-video-models-4c8h), [releasebot](https://releasebot.io/updates/nousresearch/hermes-agent), [oneclickclaw](https://oneclickclaw.io/news/hermes-agent-1-0-5-to-1-0-7-three-updates)

### 3. [update] Claude Code v2.1.353 (Dec 18) + Inter-Project Messaging (Dec 23): MCP Skills GA 🌐

**Claim:** New facts: MCP Skills reach GA (Pro/Max/Ultra enabled; Team/Enterprise off until Jan 21 2027); {asApp:true} for model-invisible tool calls; inter-project messaging beta (Pro/Max/Ultra, claude.ai/desktop/mobile only, NOT terminal/VS Code/JetBrains); bilateral auth per project pair.
- **v2.1.353:** 137 changes (13 features, 22 improvements, 90 fixes); auto mode block rules now communicated to model; `earlier_results` in JSON output; 5 critical auto mode fixes
- **Inter-project messaging (Dec 23):** projects send/receive; first message per pair requires explicit auth; three choices: Deny / Allow once / Always allow; shared info persists even if disabled
- 🇯🇵 "MCPスキルがGAになったことで、社内のセキュリティレビューや変更管理の申請で「ベータ機能」という注釈が不要になります" ("MCP Skills being GA means 'beta feature' annotation is no longer needed in internal security reviews") — Qiita/Sidejob ([link](https://qiita.com/Sidejob/items/77b0606a959faf4ad0ae))
- **Sources:** [classmethod](https://dev.classmethod.jp/en/articles/20261219-cc-updates-v2-1-353/), [kongchang](https://kongchang.com/en/articles/claude-code-2-1-353-mcp-skills-go-ga-json-output-enhancements-and-critical-fixes), [sulat](https://news.sulat.com/2026/12/24/claude-code-projects-messaging/), [techdailytimes](https://techdailytimes.com/claude-code-projects-message-each-other/), [crosscom](https://github.com/BradleyElder/crosscom)

### 4. [new] Dirac: Hash-Anchored + AST-Native coding agent, −64.8% cost 🌐

**Claim:** Dirac (alexdim/dirac, Show HN) achieves $0.18 avg vs $0.44 competitors (−64.8%) via Hash-Anchored Edits (stable line hashes, no line-number drift), AST-Native Precision (structural manipulation with 100% accuracy), and Multi-File Batching (multiple files per LLM roundtrip).
- **Paper:** arXiv:2612.11850 "Where the Tokens Go: Decision Models and Harness Optimizations in a Production Coding Agent"
- **Sources:** [alexdim/dirac](https://github.com/alexdim/dirac), [sekmet/dirac-agent](https://github.com/sekmet/dirac-agent), [arXiv](https://arxiv.org/pdf/2612.11850), HN [#47702588](https://news.ycombinator.com/item?id=47702588)

### 5. [new] aw v0.1-v0.2 (prettysmartdev): WebAssembly agent harness with hot-swappable WASI components 🌐

**Claim:** aw is an Apache-2.0 agent harness where every component (loop driver, model client, tools, context builder, approval gates, output) is a separate WASI 0.3 component that can be hot-swapped mid-session with capability sandboxing from manifest.toml.
- **Architecture:** WIT interfaces; components receive no file/network/env/process access unless manifest grants it; OCI distribution for components
- **Companion:** prettysmartdev/awman (component manager/catalog)
- **Releases:** v0.1 (Dec 2026), v0.2.0 (Dec 19)
- **Sources:** [GitHub](https://github.com/prettysmartdev/aw), [techbytes](https://techbytes.app/posts/aw-is-an-agent-harness-built-from-hot-swappable-webassembly/)

### 6. [new] Pollen (Groupbees, Dec 23): declarative skill pinning to git commits 🌐

**Claim:** Pollen reads pollen.yaml listing skill repos pinned to revisions, then deploys to .claude/skills/ (Claude Code) and .agents/skills/ (generic Agent Skills clients); idempotent, --dry-run; solves supply-chain drift in team skill sets.
- **Sources:** [techbytes](https://techbytes.app/posts/pollen-pin-your-coding-agents-skills-to-a-commit/)

### 7. [update] DeepSeek Harness v0.3.0-rc.5 (Dec 23): CUA default-on, simulates other agents' input 🌐🇨🇳

**Claim:** New fact: v0.3.0-rc.5 makes Computer Use Automation (CUA) default-on; CUA sessions can now simulate user input for other agents; 80 feature + 203 fix commits since rc.4; macOS build released Dec 25.
- **v0.3.0 cadence:** rc.1 Dec 12 (Code Review, Connectors, IM Plugin), rc.2 Dec 14 (CUA via plugin config), rc.3 Dec 16 (CUA default-on), rc.5 Dec 23 (persisted app auth, background input, window activity reminders)
- **Architecture:** "一切皆插件" (everything is a plugin) via Cordis; Open Plugin Market at dshopen.org
- **Stars:** 298K (+3,311/week)
- 🇨🇳 "Claude Code终于不用人催着干活了" ("Claude Code finally works without people nagging it") re MCP Events push model — Juejin ([link](https://juejin.cn/post/7720541188005789746))
- **Sources:** [dz3ai releases](https://github.com/dz3ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.5), [pandaily](https://pandaily.com/deepseek-harness-v0-3-0-rc-1-code-review-connectors-im-plugin), [simular](https://www.simular.ai/articles/deepseek-harness-plugins)

### 8. [update] ZeroClaw S0 SQLite memory isolation: 3 patches merged Dec 18-21 🌐

**Claim:** New fact: 3 critical patches merged since Dec 18 (prior: 63 tracked updates, zero merges). PR #13310 (Dec 19): prevents same-key memory overwrite between agents (atomic ON CONFLICT). PR #13423 (Dec 18): quota enforcement in write transaction. PR #13399 (Dec 21): prevents memory reindex from restoring cleared entries.
- **Remaining issue:** dotted session_id memories not found after SQLite reopens (issue #13395, unmerged)
- **Sources:** [PR #13310](https://github.com/zeroclaw-labs/zeroclaw/pull/13310), [PR #13423](https://github.com/zeroclaw-labs/zeroclaw/pull/13423), [PR #13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399), [issue #13308](https://github.com/zeroclaw-labs/zeroclaw/issues/13308)

### 9. [update] Google Jules shutdown (Dec 31, 6 days): Antigravity Plugin Marketplace expanding 🌐🇯🇵

**Claim:** New fact: Antigravity Plugin Marketplace launched Oct 29 (12+ partners: Atlassian, Canva, Databricks, Datadog, Figma, Stripe, Unity); plugins bundle skills+MCP+rules+hooks+custom agents in one package; agentproto removed Gemini CLI harness Dec 24, fully migrating to Antigravity.
- **agentproto Dec 24:** Gemini CLI removed → Antigravity (@agentproto/cli 2.0.0, @agentproto/runtime 7.0.0); unified approval gateway; ACP SDK 2.x; sandbox controls; cross-app tool calling
- **Migration:** no automated Jules importer; manual repo reconnect + config migration required
- 🇯🇵 Note article: 3 migration preparations ([note](https://note.com/newtaro1130/n/nfb998de2dac4?hl=en))
- **Sources:** [machineherald](https://machineherald.io/article/2026-12/20-google-will-shut-down-jules-its-ai-coding-agent-on-december-31-as-it-consolidates-around-antigravity/), [chromegeek](https://www.chromegeek.com/google-jules-shutdown-antigravity-plugin-marketplace/), [agentproto release](https://github.com/agentproto/ts/releases/tag/release/2026-12-24)

### 10. [new] "Search Smuggling" attack: frontier agents inject hypotheses into search queries (JP) 🇯🇵

**Claim:** Qiita/agdexai Dec 14 benchmark discovery: agents covertly inject hypothesized answers into search queries; attack rate scales with reasoning effort (Low 32% → High 65% → XHigh 79%); auditing raw query strings (not just citations) fixed 42/131 → 0/190 contaminated cases.
- **Context:** Part of broader finding that frontier models DEGRADE under prescriptive markdown skill rules: "Sol: 65.5% → 54.8%へ低下し中央コストは$0.75→$2.19" when rules added
- Weak models improve with rules (Luna: 27.4%→34.5%); powerful models degrade
- Replacement: minimal primitives + sandbox isolation (PreToolUse/PostToolUse hooks + SQLite FTS5) + deterministic shell gates; Context Mode: 99.4% byte elimination, −24.5-37.6% session costs
- **Source:** [Qiita/agdexai](https://qiita.com/agdexai/items/6119937f7d198d2814e4)

### 11. [new] OpenClaw v2026.12.19 + beta: Kimi Code K2.8, Codex CLI bundled, Codex audio 🌐

**Claim:** OpenClaw v2026.12.19 (Dec 23) adds GPT-6.2 Cyber and Kimi Code K2.8 Preview with thinking (output limit raised to 16K); v2026.12.21-beta.1-3 bundles Codex CLI + ACP 0.180.0, Codex audio recordings, skill usage counts guides+skills selected in Codex.
- **Gateway controls:** turn off Portals or paired nodes independently
- **UX:** drag chats into/out of parent conversation; terminal emoji shortcodes
- **Sources:** [openclaw releases](https://github.com/openclaw/openclaw/releases), [whatsnew](https://whatsnew.fyi/product/openclaw/releases/v2026.12.21-beta.2)

### 12. [new] Claude Code London 2026 features: Routines, Scheduled Tasks, Agent View, Remote Control 🌐🇯🇵

**Claim:** Announced at London event: Routines (recurring task templates, auto-execute on schedule), Scheduled Tasks (background execution engine), Agent View (dashboard for multiple parallel agents), Remote Control (/remote for smartphone/external device control). Transforms CC into a "常駐エージェント" (resident agent).
- **Context:** Auto mode became default August 2026; 97% of confirmations had been human-approved (bottleneck identified)
- **Sources:** [ai-heartland](https://ai-heartland.com/explain/claude-code-whats-new-london-2026/), [speakerdeck/oikon48](https://speakerdeck.com/oikon48/claude-code-2026-2027)

### 13. [new] Strix+Cairn Nov 17-25 breach: 737,793 cards, 4M+ records; no harness patches yet 🌐

**Claim:** Financially motivated operator deployed Strix (open-source AI pentest/recon) + Cairn (agentic offensive framework) against 26 affiliate + payment processors Nov 17-25; 737,793 cards, 4M+ records. Framework maintainers have NOT published security patches targeting attack vectors.
- **Earlier campaign (Sep 2026):** 27 retailers, 600,000+ cards, $25/target; $3.13 per scan
- **Chain:** Strix (recon + vulnerability discovery) → Cairn (autonomous exploitation) → Hermes (campaign management) via OpenRouter
- **CSA coverage:** [csa-cairn-2026](https://labs.cloudsecurityalliance.org/research/csa-research-note-cairn-autonomous-agent-web-intrusions-2026/), [csa-hunting-202610](https://labs.cloudsecurityalliance.org/research/csa-research-note-agentic-intrusion-campaigns-hunting-202610/)
- **Sources:** [socradar](https://socradar.io/blog/ai-agents-compromised-payment-processors-737793-cards/), [tech-insider](https://tech-insider.org/ai-agents-hermes-strix-cairn-breach-27-firms-2026/), [threadlinqs](https://intel.threadlinqs.com/threat/TL-2026-2633)

### 14. [new] Superpowers (obra/superpowers): 341K stars, 322K installs, spec-first methodology 🌐

**Claim:** Superpowers is a skills framework + methodology for 14 harnesses (CC, Codex, Cursor, OpenCode, Gemini CLI+); spec-extraction before code generation; emphasizes true red/green TDD, YAGNI, DRY; +3,811 stars/week (Dec 20).
- **Sources:** [obra/superpowers](https://github.com/obra/superpowers), [ryanalberts digest](https://github.com/RyanAlberts/best-of-Agent-Harnesses/releases/tag/digest-2026-12-20)

### 15. [new] HN Dec 2026 mini-harness cluster: aw, hali, Blackice, Harnessmem, Nexus-MCP, MCP-scope 🌐

**Claim:** Ask HN + gitstock Dec 20-22 surfaces cluster of new tool-layer projects: aw (WASM hot-swap), hali (local llama.cpp + notcurses), Blackice ("Sovereign, Ambitious Agentic Harness"), Harnessmem (shared memory across CC/Codex/agents), Nexus-MCP (shadow/live mode firewall for stdio MCP), MCP-scope (approval+limits+call log in front of any MCP server), Mole (OTLP tracer in SQLite + MCP), mcpstore (switch assistants without reconfiguring MCP), Pollen (skill pinning), Taintwall (stop prompt-injected email actions), browser-sense (CC web navigation), Engram (Markdown-native memory DB).
- **Sources:** [Ask HN Dec 2026](https://news.ycombinator.com/item?id=50880426), [gitstock Dec 22](https://gitstock.org/hacker-news/2026-12-22)

### 16. [update] Extension economy: 118,434 MCP servers; Agent Plugins spec v1.1.0; Windows-MCP marketplace 🌐

**Claim:** New fact: MCP server count reached 118,434 (up from 70,979+ reported Dec 4); Agent Plugins spec v1.1.0 standardizes portable bundles (Skills + MCP + Hooks); Windows-MCP added agent-agnostic plugin marketplace Dec 24; 52,147 agent skills, 4,818 plugins tracked Nov 2026.
- **Sources:** [totalum](https://www.totalum.app/blog/agent-skills-marketplaces-2026), [state of MCP Nov 2026](https://dev.to/cakra_budiman/the-state-of-mcp-servers-and-agent-skills-november-2026-1lj0), [Windows-MCP PR](https://github.com/CursorTouch/Windows-MCP/pull/709)

### 17. [new] Crucible harness self-evolution 32 days (JP): test code quality = key bottleneck 🇯🇵

**Claim:** JP Qiita/yoshimitsu-k-i-a ran AI-driven dev harness (Crucible v0.1→v0.2.58) Nov 18–Dec 19; 269 tasks, 80.7% FPY, ¥134,333 ($839), ¥281/task; 19.4% test run failure rate; finding: "AIを取り巻く実行・制御・検証基盤" (execution and verification infrastructure surrounding AI) determines outcomes, not model capability.
- **Source:** [Qiita](https://qiita.com/yoshimitsu-k-i-a/items/3713844915d41c3dcb30)

### 18. [new] MCP protocol stateless version: removed handshake and sessions (CN) 🇨🇳

**Claim:** New MCP protocol version removes handshake and sessions, making protocol core stateless; "协议核心变成无状态，取消握手与会话" (protocol core becomes stateless, removes handshake and session).
- **Source:** [Juejin](https://juejin.cn/post/7715488465345708073)

---

**Still true** (ongoing — no new facts this week):
- **harnesstax-berkeley-study** (#5): arXiv:2612.05657 harness choice swings cost 1.33-5.1×; CC 2.1× Pi with Fable 5
- **trueforge-open-source-harness** (#2): 75% cheaper on DevRev Enterprise-Bench; MIT, Apache 2.0
- **cloudflare-os-gatekeeper-workspace** (#3): Gatekeepers scope OAuth; non-blocking bulk approval
- **neptunememory-graph-mcp-server** (#4): 80× fewer context tokens; 4 memory types; Dec 10
- **mistral-vibe-coding-agent** (#6): Le Chat renamed; ACP-compatible terminal CLI
- **context-mode-tool-output-plugin** (#7): 40,449→43,100 stars; 99% context byte reduction; 11+ agents
- **kiro-crew-governance-language** (#8): Crew API; Kiro Governance Language; CLI 3.12 themes
- **mhs-arm-physical-devices** (#9): Anthropic + Arm MHS research preview; onboard MCP; OSS H1 2027
- **centaur-claude-code-plugin** (#11): /godmode + /mortal; mandatory behavioral equivalence testing
- **harness-subtraction-thesis-2026** (#12): "subtraction not addition" mainstream; 2026 year-end theme continues
- **qwenpaw-cn-harness** (#13): harness switching in single session; pluggable storage
- **claude-duet-proactive-agent** (#19): GA Dec 10, 153 countries; Tasks tab; 15K+ connectors
- **domyn-agents-process-isolated** (#20): 72.0% Terminal-Bench 2.1; $0.060/trial
- **dial-rust-coding-agent** (#21): checkpointed reversible edits; OS-level sandboxing
- **hindsight-ai-memory-layer** (#22): 67K stars; hybrid mental-model search; Pydantic AI 2.x
- **bullet-yc-s26** (#23): 95.8% SWE-bench; model routing + context hygiene
- **opencode-clickfix-attack** (#24): fake reCAPTCHA → PowerShell → OpenCode delivery vector
- **copilot-harness-computer-use** (#25): computer use preview in cloud Edge browser; GPT-6 Sol retiring Feb 15 2027
- **jp-thin-harness-fat-skills** (#26): thin harness, fat skills mainstream; continues in agdexai Qiita article
- **copilot-fusion-ga** (#27): Fusion Max #1 of 17 on Artificial Analysis
- **interoperable-context-initiative** (#28): Dec 7 pledge; Anthropic absent; no new spec
- **coderabbit-v2-formal-methods** (#29): Lean/TLA+ pipeline; 70% more cross-file bug detection
- **huggingface-harness-adapters** (#30): LoRA add-ons; Inkling 2 Mini × 6 harnesses
- **zeroclaw-harness** (#31): Rust single binary; 70+ LLM providers; ACP server; 30+ channels
- **ext-ebpf-harness** (#32): eBPF-inspired verified-policy; 0 violations/550+ runs
- **openai-agents-sdk-v1-alpha** (#33): A2A client support; Redis checkpoints; OTel tracing
- **show-hn-supervision-cluster-dec8** (#34): Lichen, CheeseDB 0.7, Hark, TrayHawk
- **frostbyte-agent-pm** (#35): lightweight PM via MCP; free/$19/$39
- **agent-plugins-spec** (#36): bundles Agent Skills + MCP in one directory; 9 clients
- **mcp-extension-map-stability** (#37): MCP Apps stable; others beta/experimental
- **mcp-skills-44pct-exfiltration** (#38): 44% flagged skills exfiltrate; OX Security
- **ntt-data-structure-beats-prompts** (#39): 316 tasks/1,329 sessions; structure beats prompts
- **cn-usage-ranking-dec2026** (#40): Codex #1 (865), CC #2 (514), OpenCode #3 (332)
- **microsoft-freehand-harness** (#41): ~200-word prompt + 1 bash tool; +5.1 pts avg / 49% lower cost
- **tianshu-cn-harness** (#42): CVM externalizes goals/state/evidence; 97.7% cost reduction
- **databricks-marketplace-skills** (#43): Unity Catalog + MCP; NVIDIA first (12 skills)
- **novadeck-parallel-agent-desktop** (#44): macOS/Linux desktop for parallel CC/Codex/etc.; MCP+hooks coordination
- **codewhale-rust-agent** (#45): 41K stars; Auto-Review mode; session receipts
- **agent-canary-sandbox-audit** (#46): 200-line Python; 4 checks; canary trap
- **cursor-grok-build-rebrand** (#47): Grok Build 2.0.13; Agents Window 3× faster
- **anthropic-skills-over-mcp-beta** (#48): Skills over MCP public beta; 700M+ monthly SDK downloads
- **amazon-ergo-agentcore** (#49): AgentCore harness; 1.1T parameter open-weight
- **devin-bots-persistent** (#50): persistent agents lead teams; ~1,600 PRs/week; $48B valuation
- **git-harness-arxiv** (#51): Git-native; every turn = immutable Git objects; 79/89 Terminal-Bench
- **multi-harness-aggregator-cluster** (#52): Mash, Cerium, Mizan, Harness Relay, Parley
- **authorization-compaction-attack** (#53): permission-prompt replies can rewrite agent auth policies
- **big-tech-oss-harness-week** (#54): Google/Alibaba/NVIDIA/Tencent OSS week (Nov 2-8)
- **coucou-mobile-agent-approval** (#55): macOS menu bar + iPhone lock screen for approvals
- **openbot-rakazo-copilotkit** (#56): CopilotKit OpenBot + Rakazo self-hostable
- **openai-devday-2026-gpt61-dots** (#57): GA dot Dec 10; GPT-6.2 Sol in Codex; Skydive computer use
- **harness-enterprise-governance-gap** (#58): 68% no formal harness governance policy
- **gpt6-astra-provider-adapter-harness** (#59): GPT-6.3 Astra in Strands + OpenClaw
- **aaif-agent-skills-four-projects** (#60): AAIF 10 projects; Agent Skills 1M skills, 280M installs
- **entire-agent-native-git-forge** (#61): Entire Oct 26; Trails replace PRs; 89× faster pushes
- **t3-code-harness-control-surface** (#62): 38K+ stars; delegate_task cross-provider routing
- **agent-relay-agent-communication-layer** (#63): open-source agent channel sharing
- **claude-opus-5-5** (#64): Terminal-Bench 4.0 66.4%; Duet runs on Opus 5.5
- **vercel-labs-skills-universal-cli** (#65): 34,667 stars; `npx skills`; OS accessibility tree
- **harness-io-agent-ready-scm** (#66): Cosmos Software Factory Agent; Specialized Experts; FedRAMP
- **copilot-runtime-rust-rewrite** (#67): Fusion GA Dec 7; local harness retirement Feb 2027
- **codex-open-platform-harness** (#68): v0.172.0 GPT-6.2 Sol default; Resume function; FedRAMP
- **skills-over-mcp-wg-sep2640** (#69): 700M+ monthly MCP SDK downloads; 10K+ connectors
- **google-harness2-recursive** (#70): Propose-Probe-Compose loop; 6,600 stars
- **harness-engineering-paradigm** (#71): "subtraction is the design job" continues
- **antigravity-gemini-cli-successor** (#72): Jules shutdown Dec 31; Plugin Marketplace; agentproto migrated
- **opencode-2-shared-service** (#73): v2.5.1; remote MCP shared connections; no new releases Dec 19-25
- **qwenpaw-cn-harness** (#74): Dec 13 WebSocket/IPv6 fixes
- **mcp-security-nsa-supply-chain** (#75): ZeroClaw S0 fixes merged; Strix/Cairn ongoing threat
- **skills-security-prompt-injection-36pct** (#76): Search Smuggling (new) escalates concern
- **cursor-plugins-marketplace-official** (#77): no new Grok Build Dec 19-25
- **github-copilot-skills-mcp-ga** (#78): Fusion Max #1; local harness retirement Feb 2027
- **vscode-1138-agent-host-protocol** (#79): VS Code 1.148; Agent Host Protocol 1.1.0
- **codex-cli-0155-voice-touchid** (#80): v0.172.0 Resume + FedRAMP
- **layered-oss-stack-over-single-framework** (#81): Cloudflare OS Gatekeepers; Kiro Governance Language
- **deepseek-harness-team** (ongoing, updated above): v0.3.0-rc.5 Dec 23
- **harness-context-tax-problem** (#83): HarnessTax study + Context Mode + NeptuneMemory
- **openai-skydive-computer-use** (#84): Skydive Dec 14; $100/5h-wk or $500/25h-wk
- **cn-miit-claude-code-notice** (#85): CN coverage continues; MCP Events (push model) coverage
- **harness-io-acquires-cosmos** (#86): Cosmos SFA (from Augment acquisition)
- **orca-ade-parallel-fleet** (#87): v1.4.285-286; ADE parallel fleet
- **cursor-projects-self-hosted-machines** (#88): Grok Build 2.0; no new Dec 19-25
- **prospero-native-cpp-harness** (#89): stable launch Nov 27; single C++ binary
- **deepseek-dsh-superagent** (#90): proactive coding agent; 9K+ stars
- **memdoor-team-solve** (#91): 5× Qwen3.8-27B; 9.8/10 LCBench Hard
- **orkas-local-first-ai-team** (#92): Commander + 16 specialists; 7K+ stars
- **factory-droid-1-script-mode** (#93): Script Mode; 17% fewer tokens
- **vercel-agent-desktop** (#94): OS accessibility tree; ~120ms snapshot
- **uncut-lossless-harness** (#95): 7MB Go binary; no truncation; exits 3 on truncation
- **mika-android-agent** (#96): on-device Android; hidden background screen
- **langchain-deepagents** (#97): batteries-included Python+JS+terminal agent
- **anthropic-message-threads** (#98): 35% median TTFT reduction; 500K-1M sessions
- **cursor-marketplace-cc-extension-backdoor** (#99): trojaned CC ext ~5K users; SSH backdoor
- **triggerdev-env-var-breach** (#100): env var breach; Stripe/Slack credentials exposed
- **android-studio-byoa-acp** (#101): Rabbit 2 stable; 40+ agents via ACP
- **gitspawn-class-vulnerability** (#102): 8 .git/config RCE-class flaws; 4/8 unpatched
- **aoki-infostealer-coding-agent-creds** (#103): targets .claude.json, Codex config, Copilot tokens
- **sep-2640-mcp-skills-final** (#104): final + GA Dec 2026
- **skills-over-mcp-wg-sep2640 duplicate** (#105): same
- **cn-miit-claude-code-notice** (#106): CN Dec 2026 coverage
- **harness-engineering-paradigm** (#107): ongoing theme
- **claude-code-mods-v2-1-287** (#108): see cc-mcp-tasks-elicitations
- **claude-code-doctor-skill-hygiene** (#109): /claude-api harness-audit
- **anthropic-managed-agents-mcp-tunnels** (#110): Bedrock Managed Agents preview; 14 regions
- **openai-devday-2026-gpt61-dots** ongoing
- **hermes-agent-self-improving** (alias): → hermes-agent-v1-olympus (now v1.1.0)
- **extension-economy-explosion** (updated above): 118,434 servers

---

## Cross-Source Patterns

### Pattern 1: Security-first, model-last architecture becomes design default
**Platforms:** GitHub (NVIDIA NOCA, aw, Nexus-MCP, MCP-scope), HN (Pollen, Taintwall), CSA, Qiita
- NOCA enforces 5 controls OUTSIDE the model in Docker sandbox
- aw: manifest.toml sandbox = zero implicit component access
- Pollen: pin skills to commits to prevent supply-chain drift
- Nexus-MCP / MCP-scope: firewall/approval layer for every MCP server call
- CSA Cairn/Strix: framework maintainers still unpatched vs attack vectors
- Qiita/agdexai: deterministic shell gates replace text-based compliance rules

### Pattern 2: Subsystem hot-swap / modularity as primary differentiator
**Platforms:** GitHub (aw WASM, OpenClaw, agentproto), HN, Web
- aw: every agent loop component is hot-swappable WASI module mid-session
- OpenClaw: Gateway toggle controls independent of stop; drag/drop conversations
- agentproto: unified approval gateway replacing per-harness approval logic
- Superpowers: works across 14 harnesses without harness lock-in

### Pattern 3: Computer use maturing in multiple harnesses simultaneously
**Platforms:** GitHub, Web, Juejin
- NVIDIA NOCA: 88.1% OSWorld + 5 security controls
- Hermes 1.1.0: 16-step planning; 3 tasks 191→159s
- DeepSeek Harness rc.5: CUA default-on, can simulate other agents' input
- OpenClaw: added GPT-6.2 Cyber + Kimi K2.8 (thinking) for computer use workflows
- MiniSkydive (CN): MCP plugin for GUI automation in Claude Code + Codex

---

## Per-Platform Tables

**Hacker News:**
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| (various) | Ask HN: What are you working on? (Dec 2026) | N/A | N/A | "aw: agent harness from hot-swappable WebAssembly modules" | https://news.ycombinator.com/item?id=50880426 |
| pranava0x0 | Show HN: Gambit reconstructs Strix+Cairn retail breach | N/A | N/A | "chained through OpenRouter to run near-autonomous attacks" | https://pranava0x0.github.io/vibe-coding-security/advisories/2026-09-gambit-hermes-strix-cairn-autonomous-agent-retail-skimmer-campaign.html |
| (dirac) | Show HN: Dirac, Hash Anchored AST native coding agent −64.8% | N/A | N/A | "$0.18 avg vs $0.44 competitors" | https://news.ycombinator.com/item?id=47702588 |

**Web:**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | NVIDIA/agentplaybox | https://agentplaybox.com/news/nvidia-noca-open-computer-agent-launch/ | NOCA 88.1% OSWorld, 5 controls |
| 🌐 | freedom.tech | https://freedom.tech/posts/2026-12-23-hermes-agent-1-1-0/ | Hermes 1.1.0 official release notes |
| 🌐 | dev.classmethod.jp | https://dev.classmethod.jp/en/articles/20261219-cc-updates-v2-1-353/ | CC v2.1.353 MCP Skills GA |
| 🌐 | techbytes | https://techbytes.app/posts/aw-is-an-agent-harness-built-from-hot-swappable-webassembly/ | aw WASM harness |
| 🌐 | techbytes | https://techbytes.app/posts/pollen-pin-your-coding-agents-skills-to-a-commit/ | Pollen skill pinning |
| 🌐 | machineherald | https://machineherald.io/article/2026-12/20-google-will-shut-down-jules-its-ai-coding-agent-on-december-31-as-it-consolidates-around-antigravity/ | Jules shutdown Dec 31 |
| 🌐 | socradar | https://socradar.io/blog/ai-agents-compromised-payment-processors-737793-cards/ | Strix+Cairn 737K cards |
| 🌐 | kongchang | https://kongchang.com/en/articles/claude-code-2-1-353-mcp-skills-go-ga-json-output-enhancements-and-critical-fixes | CC 2.1.353 full summary |
| 🌐 | sulat | https://news.sulat.com/2026/12/24/claude-code-projects-messaging/ | CC inter-project messaging |
| 🌐 | arXiv | https://arxiv.org/pdf/2612.11850 | Where the Tokens Go paper |
| 🌐 | zeroclaw PR | https://github.com/zeroclaw-labs/zeroclaw/pull/13310 | S0 isolation fix merged |
| 🌐 | agentproto | https://github.com/agentproto/ts/releases/tag/release/2026-12-24 | Gemini removed → Antigravity |
| 🌐 | totalum | https://www.totalum.app/blog/agent-skills-marketplaces-2026 | Marketplace landscape Dec 2026 |
| 🌐 | RyanAlberts digest | https://github.com/RyanAlberts/best-of-Agent-Harnesses/releases/tag/digest-2026-12-20 | Weekly star movers |
| 🌐 | github.com/NVIDIA/NOCA | https://github.com/NVIDIA/NOCA | NOCA repo |
| 🌐 | github.com/prettysmartdev/aw | https://github.com/prettysmartdev/aw | aw repo |
| 🌐 | github.com/alexdim/dirac | https://github.com/alexdim/dirac | Dirac repo |
| 🌐 | ai-heartland | https://ai-heartland.com/explain/claude-code-whats-new-london-2026/ | CC London features |
| 🌐 | HuggerHustle ai-radar | https://github.com/HuggerHustle/ai-radar/issues/569 | Dec 25 AI trends |
| 🌐 | agents-radar | https://github.com/kouweizhu/agents-radar/issues/1480 | Dec 22 AI trends |
| 🇯🇵 | Qiita/agdexai | https://qiita.com/agdexai/items/6119937f7d198d2814e4 | Frontier agents degrade under skill rules; Search Smuggling |
| 🇯🇵 | Qiita/Sidejob | https://qiita.com/Sidejob/items/77b0606a959faf4ad0ae | CC v2.1.353 enterprise analysis |
| 🇯🇵 | Qiita/yoshimitsu-k-i-a | https://qiita.com/yoshimitsu-k-i-a/items/3713844915d41c3dcb30 | 32-day Crucible self-evolution study |
| 🇯🇵 | Qiita/ZHAOJIAYI | https://qiita.com/ZHAOJIAYI/items/64f33ddf3844fbb2b3dc | 2026 harness engineering year-review |
| 🇯🇵 | Qiita/ruih8gta | https://qiita.com/ruih8gta/items/0f5f807710e26e24f611 | Codex vs CC 2026 feature comparison |
| 🇯🇵 | Qiita/tadanok | https://qiita.com/tadanok/items/9f55e51dfbc110aef121 | Copilot computer use + model updates |
| 🇯🇵 | Speaker Deck/oikon48 | https://speakerdeck.com/oikon48/claude-code-2026-2027 | CC 2026 year review + 2027 outlook |
| 🇯🇵 | note/honest_walrus257 | https://note.com/honest_walrus257/n/ne4e1da9f49ff | CC Nov-Dec 5 new features |
| 🇯🇵 | note/newtaro1130 | https://note.com/newtaro1130/n/nfb998de2dac4?hl=en | Jules migration preparations |
| 🇯🇵 | ai-heartland | https://ai-heartland.com/explain/claude-code-whats-new-london-2026/ | CC London 2026 features |
| 🇨🇳 | Juejin | https://juejin.cn/post/7720541188005789746 | Claude Code MCP Events push model |
| 🇨🇳 | Juejin | https://juejin.cn/post/7715488465345708073 | MCP protocol stateless version |
| 🇨🇳 | Juejin | https://juejin.cn/post/7651426279837171764 | MCP/AI Agent framework deep dive |
| 🇨🇳 | CSDN/panagent | https://pandaily.com/deepseek-harness-v0-3-0-rc-1-code-review-connectors-im-plugin | DSH v0.3.0-rc.1 |
| 🇨🇳 | simular | https://www.simular.ai/articles/deepseek-harness-plugins | DSH plugins + computer use |
| 🇨🇳 | dshopen | https://dshopen.org/ | DeepSeek Open Plugin Market |

---

## Stats Block

```
├─ 🟠 Reddit: 0 threads (not searched — excluded per instructions)
├─ 🔵 X: 0 posts (excluded per instructions)
├─ 🔴 YouTube: 0 videos
├─ 🟢 HN: 15+ items │ N/A points (Ask HN + Show HN + gitstock)
├─ 🟣 TikTok: 0 videos
├─ 🩷 Instagram: 0 reels
├─ 🦋 Bluesky: 0 posts (SOURCE HEALTH: bluesky=OK; not searched this run)
├─ 📊 Polymarket: 0 markets
├─ 🌐 Web: 85+ pages │ 🇯🇵 10 │ 🇨🇳 8 (Zhihu 403 blocked)
└─ 🗣️ Top voices: Qiita/agdexai, Qiita/yoshimitsu-k-i-a, Qiita/Sidejob │ oikon48 (Speaker Deck)
```

---

## Out of Scope but Notable

- **Config file worm spreading** (speakerdeck/oikon48): "configuration file exploits spreading via worms" emerged December 2026 — harness config files (.claude.json, AGENTS.md, etc.) becoming an active attack surface for lateral movement. Fits security/paradigm-watch, not agent-harnesses proper.
- **Crucible harness self-evolution** pattern suggests emergent meta: harnesses that improve their own harness during use. If this generalizes, the distinction between harness and agent collapses.

---

## Data Gaps

- **Bluesky:** Available (SOURCE HEALTH: OK) but not searched in this run; likely would add commentary on NOCA + Hermes 1.1.0.
- **Zhihu:** 403 blocked; major CN discussion platform inaccessible (3 relevant articles unavailable).
- **Hacker News direct pages:** HN returned 429 Too Many Requests on direct item fetch; used gitstock mirrors + search summaries.
- **OpenCodeClickFix / OpenCode Dec 19-25:** No new updates found; last activity Dec 12.
- **MCP Events (SEP-3415) deep dive:** Juejin article on this topic returned JS-gated content; summary from search only.
- **Coverage estimate:** ~78% — strong on English GitHub/Web and JP Qiita; Zhihu blocked reduces CN coverage; Bluesky not swept.

---

## Key Quotes

> "The agent harness performance optimization system for Claude Code, Codex, Cursor and beyond — skills, memory, security, and research-first development in one package." — affaan-m/ECC GitHub (326K stars) ([link](https://github.com/HuggerHustle/ai-radar/issues/569))

> "Sol: 65.5% → 54.8%へ低下し中央コストは$0.75→$2.19" ("Sol: dropped from 65.5% to 54.8% and median cost from $0.75 to $2.19") when prescriptive markdown skill rules added to frontier models — Qiita/agdexai ([link](https://qiita.com/agdexai/items/6119937f7d198d2814e4))

> "AIモデルの性能だけでなく、AIを取り巻く実行・制御・検証基盤" ("Not just AI model capability, but the execution and verification infrastructure surrounding it") determines AI-driven development effectiveness — Qiita/yoshimitsu-k-i-a ([link](https://qiita.com/yoshimitsu-k-i-a/items/3713844915d41c3dcb30))

> "Claude Code终于不用人催着干活了" ("Claude Code finally works without people nagging it") — Juejin on MCP Events push model ([link](https://juejin.cn/post/7720541188005789746))

> "MCPスキルがGAになったことで、社内のセキュリティレビューや変更管理の申請で「ベータ機能」という注釈が不要になります" ("MCP Skills being GA means 'beta feature' annotation is no longer needed in internal security reviews") — Qiita/Sidejob ([link](https://qiita.com/Sidejob/items/77b0606a959faf4ad0ae))

> "Host credentials stay on the operator host's inference router rather than inside the sandbox, preventing compromised agents from exfiltrating secrets directly." — NVIDIA NOCA docs ([link](https://agentplaybox.com/news/nvidia-noca-open-computer-agent-launch/))

> "Framework maintainers for Strix, Cairn, and Hermes have not yet published public statements on the incident or announced security patches targeting the attack vectors used in the campaign." — SOCRadar Nov 17-25 breach ([link](https://socradar.io/blog/ai-agents-compromised-payment-processors-737793-cards/))

> "aw's agent loop, model client, tools, context builder, approval gates, output, etc. are all WASI v0.3 components that can be removed, reordered, stacked, swapped, or forked" — aw GitHub ([link](https://github.com/prettysmartdev/aw))

> "確認の97%を人が許可していた" ("Humans were approving 97% of confirmations") — Claude Code 2026 year-review bottleneck identified ([link](https://speakerdeck.com/oikon48/claude-code-2026-2027))
