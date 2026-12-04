# AI Agent Harnesses & Extension Economy — Daily Briefing
**Date:** 2026-12-04
**Query type:** GENERAL
**Sources:** Web (global), Web (Japan), Web (China), Hacker News, GitHub Trending, arXiv

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 3 posts | ~4 pts combined | Show HN: Agni, agent-canary, Novadeck; 🌐 |
| Web (global) | 70 pages | — | 🌐 WebSearch + WebFetch; news/blog/docs/arXiv |
| Web (Japan) | 12 pages | — | 🇯🇵 Qiita, Zenn, ITmedia, Publickey, GameMakers, note |
| Web (China) | 8 pages | — | 🇨🇳 Zhihu, CSDN, cnblogs, GitHub CN forks |
| GitHub Trending | 20 repos | star counts noted | 🌐 Dec 1–3 radar |
| arXiv | 1 paper | — | arXiv:2612.02442 FreeHand |

---

## Synthesized Findings

### 1. [new] Microsoft FreeHand: "The Bitter Lesson Comes to Agent Harnesses" 🌐
**Claim:** A ~200-word prompt + one bash tool + editable history outscores every tested first-party harness 11/11 at 49% lower cost with frontier models.
**Evidence:**
- **Paper:** arXiv:2612.02442 (Dec 1, 2026); open-sourced simultaneously
- **Design:** no rules, no preset workflow, no tool suite — model controls strategy, timeouts, history pruning via bash
- **Benchmarks (5: Terminal-Bench 4, Terminal-Bench Science, Agents' Last Exam, OSWorld 2.1, AutomationBench):**
  - Beats Codex, Claude Code, Gemini CLI, OpenCode, Pi, DeepSeek Harness in all 11 settings (3 models × 5 benchmarks minus 4 runs)
  - **+5.1 pts avg; 49% lower cost; 17–62% faster** than competing harnesses
- **Reversal:** weaker models still perform better with their first-party harness — "FreeHand is a frontier-only thesis"
- **Safety gap:** no built-in sandbox; research used isolated containers; released app runs with user permissions
- **1.7K stars, MIT, Alpha, PyPI**
- Quote: "For weaker models these presets are a crutch; for frontier models they become a cage."

**Sources:** [microsoft/FreeHand](https://github.com/microsoft/FreeHand) · [arXiv:2612.02442](https://arxiv.org/abs/2612.02442) · [AI Weekly](https://aiweekly.co/alerts/microsoft-open-sources-freehand-harness-beats-rivals-11-of-11) · [Ground Truth](https://groundtruth.day/news/microsoft-freehand-agent-harness-paper.html) · [i10x.ai](https://i10x.ai/news/freehand-agent-harness-codex-claude-code-cost-study) · [Sulat](https://news.sulat.com/2026/12/04/freehand-harness/)

---

### 2. [new] Tianshu / 天枢: CN Community Harness with Cognitive Virtual Machine 🇨🇳
**Claim:** Apache 2.0 TypeScript harness built for DeepSeek V4 and CN model ecosystem; CVM (Cognitive Virtual Machine) externalizes goal/state/evidence/permissions from conversation history; 97-99% prefix cache hit rate; 10+ community forks already.
**Evidence:**
- **CVM description (CN):** "把目标、状态、证据、资源、权限与终止条件从对话历史中外部化，由运行时持续管理" (externalizes goals/state/evidence/resources/permissions/termination conditions from conversation history; runtime manages them continuously)
- **75 hook modules** across 5 lifecycle phases; Sensorium tracks 6 dimensions (momentum, pressure, verification coverage, complexity, familiarity, stability)
- **Stigmergy memory:** self-decaying pheromone-style; no manual pruning needed
- **Task contracts:** each task has independent TaskContract with goals, scope, constraints, success criteria
- **DeepSeek V4 optimization:** ¥880 → ¥20 per session (97.7% cost reduction); 97-99% steady-state cache hit rate
- **25 provider presets:** DeepSeek, Claude, GPT, Gemini, GLM, Kimi Code, Grok, Qwen, MiniMax, Doubao, Ollama, SiliconFlow, etc.
- **Interfaces:** pure ANSI TUI + Tauri desktop (macOS/Windows/Linux); same agent kernel shared
- **1.4K stars, 97 forks, 1,074 commits, 2,100+ test cases**
- Community: QQ group 1017892942, WeChat community, Discord, Tianshu.club
- **Oh My Tianshu** (huiliyi37/oh-my-tianshu): MIT fork of DeepSeek Harness adding vision, cross-session memory, verification gate, agent routing, semantic+graph code search, file rollback

**Sources:** [huiliyi37/Tianshu-harness](https://github.com/huiliyi37/Tianshu-harness) · [EveryDev listing](https://www.everydev.ai/tools/tianshu-harness) · [DeepWiki](https://deepwiki.com/huiliyi37/Tianshu-harness) · [oh-my-tianshu](https://github.com/huiliyi37/oh-my-tianshu)

---

### 3. [new] Databricks Marketplace Skills: Governed Extension Distribution via Unity Catalog 🌐
**Claim:** Databricks adds Skills to its Marketplace (Dec 1); NVIDIA is first provider (12 skills); agents access via Unity Gateway CLI over MCP; Unity Catalog enforces permissions, audit logs, and automatic provider updates.
**Evidence:**
- **Skills = SKILL.md + optional reference materials**; follows open Agent Skills spec
- **NVIDIA's 12 skills:** GPU development, NeMo AutoModel fine-tuning, Model Optimizer (post-training quantization), scientific research, training/inference engineering
- **MCP access:** Unity Gateway CLI; skills load live over MCP or download locally; Claude Code/Codex/Gemini CLI/OpenCode/GitHub Copilot supported
- **Governance:** permissions inherited from Unity Catalog; complete audit logs; provider revocation; auto-updates propagated
- **Install:** few clicks in Databricks Marketplace → installed as governed securables in org's Unity Catalog
- Context: 8 major skills marketplaces by Q2 2026 (up from 1 in Dec 2025)

**Sources:** [Databricks blog](https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills) · [AlphaSignal](https://alphasignal.ai/news/databricks-lets-nvidia-skills-train-coding-agents-on-gpu-workflows) · [Superpower Daily](https://superpowerdaily.com/posts/databricks-adds-governed-ai-agent-skills-to-its-marketplace-starting-with-nvidia) · [Data Phoenix](https://dataphoenix.info/news/databricks-marketplace-unity-gateway-skills)

---

### 4. [new] Novadeck v1.17.1: Parallel Agent Desktop with Conflict Resolution 🌐
**Claim:** Open-source macOS/Linux desktop (Dec 2) runs Claude Code, Codex, Antigravity, OpenCode, Pi in parallel real terminals; installs MCP server + hooks so agents see each other's activity and negotiate shared resources.
**Evidence:**
- Solves CPU contention, macOS runner consumption, and other parallel-session conflicts
- **PR #1021:** agents negotiate what they share among themselves with factual context — not just coordination but actual resource-sharing logic
- **Install:** curl script; also Windows and portable builds
- Author runs 4–6 Claude sessions in parallel; built to avoid manual copy-paste between sessions
- Free and open-source

**Sources:** [novadeck-org/novadeck](https://github.com/novadeck-org/novadeck) · [novadeck.dev](https://novadeck.dev/) · [Show HN](https://wpnews.pro/news/show-hn-desktop-app-where-my-coding-agents-sort-it-out-without-me)

---

### 5. [new] Codewhale: Rust Coding Agent with OS Sandbox and Auto-Review Mode 🌐
**Claim:** Open-source Rust coding agent with Seatbelt (macOS) + bubblewrap (Linux) OS sandboxing; Auto-Review permission mode uses a reviewer model to gate routine calls and block high-risk ones; 41K GitHub stars.
**Evidence:**
- **Interfaces:** terminal (codewhale), headless exec (codewhale exec), web client on 127.0.0.1 (codewhale web)
- **Permission modes:** Ask, Accept Edits (default), Plan (read-only), Auto-Review, Full Access
- **Auto-Review:** a second reviewer model approves/blocks calls automatically; reduces manual interruption
- **Sandboxing:** in sandboxed modes, blocks reads of ~/.ssh, ~/.aws, .env; Windows has no OS sandbox yet
- **Session receipts:** durable log of every session
- Dec 3, 2026: active commits; 41K stars

**Sources:** [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) · [GUIDE.md](https://github.com/codewhale-hq/Codewhale/blob/main/docs/GUIDE.md)

---

### 6. [new] agent-canary: 200-Line Sandbox Audit Tool (Show HN Dec 2) 🌐
**Claim:** Zero-dependency Python tool audits whether coding-agent shells (CC, Cursor, OpenClaw, Codex, n8n) leak secrets; author's own dev box scored 1/4.
**Evidence:**
- **Four checks:** host credential isolation (~/.ssh, ~/.aws, ~/.kube, ~/.docker, etc.), env/.env hygiene, blast-radius (cloud metadata 169.254.169.254, local services), egress port 443
- **Canary trap:** 127.0.0.1:9999 listener detects if prompt-injected agent exfiltrates canary keys
- **Context:** Motivated by Nov 17 PyPI compromise of MS agent-framework v1.26.1/1.26.2 and Signal's Nov 20 screenshot blocking
- Practical: author's dev box scored 1/4 — 3 of 4 checks failed

**Sources:** [Show HN](https://wpnews.pro/news/show-hn-200-line-local-python-harness-to-audit-ai-agent-sandbox-leaks) · [DEV.to article](https://dev.to/supermnr/i-built-a-200-line-canary-test-to-audit-my-ai-agent-setup-my-dev-box-scored-14-2j2)

---

### 7. [update] Claude Code v2.1.335–336: harness-audit, Remote MCP, Linux Desktop 🌐🇯🇵
**New fact:** v2.1.335 (Dec 2) adds `/claude-api harness-audit` (finds outdated harness code, proposes diffs), `claude mcp add --web` (remote MCP server as claude.ai connector), and Linux desktop support.
**Evidence:**
- **`/claude-api harness-audit`:** reads loop limits, sub-agent setup, context management, reminders, session-start code for older-model assumptions; proposes diffs; read-only, never runs code
- **`claude mcp add --web`:** adds remote MCP server as claude.ai connector from terminal (paid plans); org accounts blocked outside connector directory on Team/Enterprise — noted by dev.classmethod.jp
- **Linux desktop:** `/desktop` command and `claude --desktop` now available
- **Tab completion** for all /model, /effort, /mcp, /advisor, /tui, /color, /plugin, /config
- **`Interrupt` hook:** fires when turns are interrupted; indicates who stopped (person/session/system)
- **Approvals** expire after 2h without use, always after 24h max
- Cloud sessions now load plugins/mods from repo `.claude/skills` folders
- `/claude-api prompt-audit` enhanced: flags problematic instructions and delegation patterns
- v2.1.336 (Dec 3): active changelog
- **JP coverage:** Qiita/xdaily daily news; dev.classmethod.jp deep-dive; Korean community GitHub issue (roomedia/ax-trend)

**Sources:** [claudeupdates.dev](https://www.claudeupdates.dev/version/2.1.335) · [dev.classmethod.jp](https://dev.classmethod.jp/en/articles/20261203-cc-updates-v2-1-335/) · [Sulat harness-audit](https://news.sulat.com/2026/12/03/claude-code-harness-audit/) · [DEV.to](https://dev.to/raxxostudios/claude-code-21335-adds-an-audit-for-outdated-agent-code-1629) · [Releasebot](https://releasebot.io/updates/anthropic/claude-code)

---

### 8. [update] Grok Build 2.0.6–2.0.9: Agents SDK, Computer Use, Agent-to-Agent Messaging 🌐🇯🇵
**New fact:** Dec 1-3 builds (2.0.6-2.0.9) ship Agents SDK (build own agents on same harness), computer use (local + cloud VMs), agent-to-agent messaging; JP Qiita reveals hooks detection gap at v0.2.112.
**Evidence:**
- **Agents SDK:** build own agents/apps on the same harness; launch examples: triage agent (labels/routes issues) + code-review agent per PR
- **Computer use:** local + cloud VMs; iOS Simulator demo shown; agents drive desktop apps
- **Agent-to-agent messaging:** subagents in a session communicate directly; main agent corrects subagent without stopping it
- **Remote Control:** steer session from Grok Build mobile app while compute runs on machine
- **Multiplayer Projects:** team members share agent sessions + context
- **Dynamic memory:** agents learn from sessions, carry knowledge forward
- **Dec versions:** 2.0.6 (Dec 1, session pickers show open sessions); 2.0.7 (Dec 2, headless startup improved, MCP sign-in for SSH/tmux, `grok mcp list-tools`); 2.0.9 (Dec 3, `grok about` JSON, `grok generate-rule`, `--resume=-N`, workflow naming in `--tools`)
- **Compatibility:** /import-claude (CC permissions/env/MCP/hooks); /resume-claude and /resume-codex pick up prior sessions
- **JP Qiita gap (kai_kou):** 🇯🇵 v0.2.112 — Hooks = 0 despite 9 hook event types + 19 scripts in .claude/settings.json; "compatibility declaration and actual parser implementation didn't align at version 0.2.112"
- Quote: "SpaceX rewrote it from scratch. It's 3-10x faster and uses less memory."

**Sources:** [Releasebot Grok](https://releasebot.io/updates/xai/grok-build) · [grok.com/news](https://grok.com/news/cursor-is-now-grok-build) · [docs.grok.com/build/whats-new](https://docs.grok.com/build/whats-new) · [Qiita/kai_kou](https://qiita.com/kai_kou/items/437335f2f74d1ec3b18b) · [GameMakers JP](https://gamemakers.jp/article/2026_12_01_152436/) · [DevOps.com](https://devops.com/spacex-renames-cursor-grok-build-and-agents-did-the-heavy-lifting)

---

### 9. [update] GitHub Copilot Dec 2026: Multi-Reviewer Review, 17 Connectors, Server-to-Server Auth GA 🌐
**New fact:** Dec 1 — multi-reviewer code review (public preview); 17 new GitHub-verified MCP connectors; server-to-server auth GA for no-user agent requests.
**Evidence:**
- **Multi-reviewer code review** (Dec 1, public preview): multiple AI reviewers per PR; dependency vulnerability + license compliance scans added
- **17 new connectors** (GitHub-verified MCP servers, public preview): Azure DevOps, Cypress, Trello, Semgrep + 13 more
- **Server-to-server auth GA**: services/agents use short-lived GitHub App installation tokens; no signed-in user required; enables fully autonomous Copilot SDK agents
- **Copilot CLI updates:** session reliability, MCP workflow improvements, extension and model controls, transcript experience improvements
- Multi-file edits + terminal commands in autonomous agent loop; plan-before-code option now available

**Sources:** [wisevoter](https://wisevoter.com/world/2026/12/01/github-copilot-multi-reviewer-code-review) · [Help Net Security](https://www.helpnetsecurity.com/2026/12/01/github-ai-code-review-agents/) · [App Dev Magazine](https://appdevelopermagazine.com/github-copilot-adds-new-connectors/) · [GitHub Blog](https://github.blog/ai-and-ml/github-copilot/whats-new-with-github-copilot-coding-agent/)

---

### 10. [update] OpenClaw v2026.12.2: In-Place Updates Fixed, 500 PRs/Day Activity 🌐
**New fact:** v2026.12.2 (Dec 2) fixes tight-disk update logic (no more full state copies); P0 Docker entrypoint bug; 244 PRs merged in 24h; model behavior profiles PR.
**Evidence:**
- **v2026.12.2:** tight-disk update: in-place updates no longer demand full state copy; plugin advisory stall fixed; service-account install ownership guidance
- **PR #211877:** operators select model behavior profiles in agent configuration
- **PR #211869:** Gemini API-key access fix for specific models; Ollama non-response fix
- **P0 bug (#205402):** Docker entrypoint hangs at "Database engines" post-update — blocking gateway startup
- **P1 ongoing (#196199):** Codex helper completions failing since v2026.10.10 (89+ days)
- 500 PRs/day, 244 merged; 233 issues updated

**Sources:** [OpenClaw digest Dec 4](https://github.com/datnguyenquy94/news-radar/issues/1285) · [openclaw releases](https://github.com/openclaw/openclaw/releases)

---

### 11. [update] Harness.io Acquires Augment Code: Autonomous SDLC from Idea to Code 🌐
**New fact:** Harness acquired Cosmos + Auggie CLI + Code Context Engine from Augment Code (Oct 8, 2026); now publicly confirmed and shipping as Harness Cosmos Software Factory Agent with event-driven workflows and Specialized Experts.
**Evidence:**
- **Acquired:** Cosmos, Auggie CLI, Code Context Engine, team
- **Now:** Harness Cosmos Software Factory Agent
- **Specialized Experts:** PR Author, Deep Reviewer, Risk Analyzer, Verifier
- **Code Context Engine:** connects codebase understanding with Software Delivery Knowledge Graph
- **Event-driven:** triggered by tickets/PRs/schedules/webhooks
- When PR reviewer comments or check fails → agent fixes on same PR
- Integrates with existing Harness delivery/security/runtime agents

**Sources:** [Harness blog](https://www.harness.io/blog/harness-acquires-augment-code-cosmos) · [The New Stack](https://thenewstack.io/harness-augment-cosmos-acquisition/) · [DevOps.com](https://devops.com/harness-acquires-augment-code-assets-to-expand-reach-into-ai-coding)

---

### 12. [update] JP Harness Community: Multi-Harness Workflows + Hooks Gap Research 🇯🇵
**New fact:** Dec 2026 JP community publishes multi-harness workflow patterns (CC design → Grok implement); headless CC→Grok automation; empirical proof of Grok Build hooks detection gap; "11 CC skills = all harness infrastructure."
**Evidence:**
- **Zenn/gemcook:** CC+Codex for design/architecture → Grok Build for implementation+X search, via custom `grok-mcp` MCP server; token conservation via unused SuperGrok subscription
- **Zenn/koedesk:** CC calling Grok Build headlessly for X ad target extraction — harness chaining in production
- **Zenn/ryuka_lucas:** "Created 11 Skills with Claude Code, and They Were All Harness Components" — signals skills development organically produces harness infrastructure rather than domain skills
- **Qiita/kai_kou:** Empirical hooks detection gap in Grok Build v0.2.112 (see #8)
- **Qiita/xdaily:** Dec 3 LLM daily news: CC 400K auto-compact confirmed; ongoing Skills over MCP coverage
- Quote (JP): "決めた仕様に沿って実装とテストを進めてもらいます" (Delegate to Grok with finalized specs)

**Sources:** [Zenn/gemcook](https://zenn.dev/gemcook/articles/77dbd8491b920a) · [Zenn/koedesk](https://zenn.dev/koedesk/articles/claude-code-grok-x-ad-targeting) · [Zenn/ryuka_lucas](https://zenn.dev/ryuka_lucas/articles/agent-teams-harness-engineering) · [Qiita/xdaily](https://qiita.com/xdaily/items/cb1902d19f798ebd04a5)

---

### 13. [update] Extension Economy: Governance Layer Becomes Permanent; ECC Hits 315K Stars 🌐🇨🇳
**New fact:** Databricks Marketplace (see #3) + multi-reviewer Copilot code review + server-to-server auth GA add enterprise governance as a first-class extension economy layer; ECC reaches 315K stars (global rank #15).
**Evidence:**
- **ECC (affaan-m/ECC, now mirrored at legeZZZ/ECC):** 315K stars, global rank #15; performance optimization system (skills/instincts/memory/security/research-first dev)
- **Governance now multi-layer:** Databricks Unity Catalog permissions per skill access; Copilot multi-reviewer + vuln scans; CC approval expiry (2h/24h)
- CN signal: Awesome-MCP-ZH (yzfly, active Dec 2026); Tianshu's CN model ecosystem focus (DeepSeek/GLM/Qwen/etc.) represents CN-sovereign tooling preference
- Skills marketplaces: 8 major ones by Q2 2026; Claude-BugHunter (+1,593 stars/day Dec 3); superpowers (+975/day); new harness/harness-skills from Harness.io for CI/CD workflows via CC/Cursor/Copilot

**Sources:** [star-history ECC](https://www.star-history.com/affaan-m/ecc/) · [Databricks](https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills) · [agensi.io marketplaces](https://www.agensi.io/learn/best-ai-agent-skills-marketplaces-2026) · [harness/harness-skills](https://github.com/harness/harness-skills) · [Awesome-MCP-ZH](https://github.com/yzfly/Awesome-MCP-ZH)

---

**Still true** (ongoing, no new facts this run):
- anthropic-skills-over-mcp-beta: Skills over MCP public beta ongoing; JP/CN coverage continues
- amazon-ergo-agentcore: AgentCore + Ergo Dec 1 state; Claude Managed Agents Bedrock preview
- devin-bots-persistent: Devin Bots Nov 19 state; $48B; competing with Duet/Dots
- git-harness-arxiv: arXiv:2611.40368 Nov 30; 79/89 Terminal-Bench v2.1
- multi-harness-aggregator-cluster: Mash/Cerium/Mizan/Harness Relay/Parley Nov 30 Show HN cluster
- authorization-compaction-attack: CSA research note; treat compaction as untrusted
- big-tech-oss-harness-week: Google/Alibaba/NVIDIA/Tencent Nov 2–8 OSS week
- google-jules-shutdown: Dec 31 shutdown; Google consolidating around Antigravity
- coucou-mobile-agent-approval: 7K stars; iPhone approval for agent actions
- openbot-rakazo-copilotkit: CopilotKit OpenBot 10.5K stars; Rakazo 7.6K stars
- hermes-agent-self-improving: v0.23.6 Dec 1 state; 267K stars; Desktop shell default Dec 2
- opencode-2-shared-service: v2.4.3 Nov 29 state; Automations/themes/Code Mode
- cc-mcp-tasks-elicitations: → updated (#7)
- claude-code-doctor-skill-hygiene: → updated (#7)
- anthropic-managed-agents-mcp-tunnels: Claude Managed Agents Bedrock preview Dec 1
- cursor-plugins-marketplace-official: → updated (#8)
- cursor-grok-build-rebrand: → updated (#8)
- github-copilot-skills-mcp-ga: → updated (#9)
- vscode-1138-agent-host-protocol: VS Code 1.148 + AHP 1.1.0 Nov 25 state
- codex-cli-0155-voice-touchid: Codex CLI v0.172.0 Nov 20 state
- harness-engineering-paradigm: → updated (#12)
- antigravity-gemini-cli-successor: Gemini 4 Neon Orchestrator pattern Nov 18 state
- harness-context-tax-problem: 400K auto-compact + Skills 85% reduction ongoing
- mcp-security-nsa-supply-chain: CSA attacks + supply chain active; agent-canary reinforces (#6)
- deepseek-harness-team: 276K+ stars; Oh My Tianshu (new CN fork); DSH Free Model Plugin
- openai-devday-2026-gpt61-dots: GPT-6.2 Sol in Codex; Dots vs Duet vs Devin Bots
- cn-miit-claude-code-notice: → updated (#2 Tianshu, #13 ECC 315K)
- harness-io-acquires-cosmos: → updated (#11)
- orca-ade-parallel-fleet: v1.4.285-286 adds direct MCP; Codex servers preserved
- cursor-projects-self-hosted-machines: → updated (#8)
- prospero-native-cpp-harness: Nov 27 stable; llama.cpp + vLLM local
- deepseek-dsh-superagent: v0.1.0; Router+Worker dual-layer; 9K+ stars
- memdoor-team-solve: 5×Qwen3.8-27B; 9.8/10 LCBench Hard
- orkas-local-first-ai-team: Commander → 16 specialist agents; local-first
- factory-droid-1-script-mode: Script Mode; 17% fewer tokens; Terminal-Bench 4
- vercel-agent-desktop: Rust CLI + OS accessibility tree; ~120ms snapshot
- uncut-lossless-harness: 7MB Go binary; 4 tools; exits 3 on truncation
- mika-android-agent: Kotlin on-device Android agent; hidden background screen
- langchain-deepagents: batteries-included Python+JS+terminal agent on LangGraph
- anthropic-message-threads: 35% median TTFT reduction; default for CC users
- cursor-marketplace-cc-extension-backdoor: Oct 29 trojaned ext; ongoing concern
- triggerdev-env-var-breach: Nov 1 breach; Stripe/Slack credentials; ongoing
- android-studio-byoa-acp: BYOA over open ACP; 40+ agents; Rabbit 2 stable
- claude-code-mods-v2-1-287: → updated (#7)
- skills-security-prompt-injection-36pct: 157 malicious skills; STSS attestation
- gitspawn-class-vulnerability: 8 .git/config RCE-class flaws; 4/8 unpatched
- aoki-infostealer-coding-agent-creds: targets .claude.json, Codex, Copilot tokens
- harness-enterprise-governance-gap: 68% no governance policy; reinforced by agent-canary finding (#6)
- layered-oss-stack-over-single-framework: → updated (#13)
- gpt6-astra-provider-adapter-harness: GPT-6.2 Sol in Codex; MAI Code 2 in Copilot
- claude-duet-proactive-agent: Competing with Devin Bots + Dots in persistent-agent segment
- aaif-agent-skills-four-projects: AGNTCon AAIF 10 projects; Agent Skills 1M skills
- entire-agent-native-git-forge: Entire (Oct 26, Thomas Dohmke); Trails replace PRs
- t3-code-harness-control-surface: 38K+ stars; delegate_task cross-provider routing
- agent-relay-agent-communication-layer: YC; open-source; CC/Codex cross-agent channels
- claude-opus-5-5: Terminal-Bench 4.0 66.4%
- vercel-labs-skills-universal-cli: `npx skills` package manager
- harness-io-agent-ready-scm: → updated (#11)
- copilot-runtime-rust-rewrite: → updated (#9)
- codex-open-platform-harness: v0.172.0 Nov 20 state
- skills-over-mcp-wg-sep2640: → ongoing (beta continues)
- sep-2640-mcp-skills-final: → ongoing (beta continues)
- extension-economy-explosion: → updated (#13)

---

## Cross-Source Patterns

**Pattern 1: Minimal harness + frontier model > spec'd harness + frontier model** (global)
- FreeHand paper (arXiv:2612.02442, Dec 1) proves this empirically across 11 settings
- 49% lower cost; 5.1 pts avg score improvement
- Reversal for weaker models = harness scaffolding still needed as model capability floor
- Aligns with "harness as crutch vs cage" thesis

**Pattern 2: Harness interop becoming a product feature** (global + JP)
- Grok Build 2.0: /import-claude, /resume-claude, /resume-codex — explicitly importing CC ecosystem
- Novadeck: agents see each other's sessions; PR #1021 agent negotiation
- JP Zenn/gemcook: CC+Codex design → Grok implementation via MCP tunnel
- Multi-harness aggregators (Cerium/Mizan/Mash) from Dec 2 run + Novadeck this run = emerging category

**Pattern 3: Governed extension economy hardening** (global + CN)
- Databricks Marketplace + Unity Catalog: enterprise-grade governed skills for the first time
- Copilot multi-reviewer + server-to-server auth GA: Copilot becoming headless-safe
- CN Tianshu's Apache 2.0 + DeepSeek optimization = CN sovereign harness-engineering culture
- ECC at 315K stars = skills-as-performance-system now mainstream

**Pattern 4: Security enforcement moving from advisory to tooling** (global)
- agent-canary: audit tool catches leaks that documentation doesn't
- CC harness-audit: automated review of outdated harness assumptions
- Codewhale Auto-Review mode: reviewer model gates calls automatically
- Trend: active auditing tools replacing passive "follow best practices" guidance

---

## Per-Platform Tables

**Web (global):**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | microsoft/FreeHand | https://github.com/microsoft/FreeHand | Minimal harness; 11/11 benchmark wins |
| 🌐 | arXiv:2612.02442 | https://arxiv.org/abs/2612.02442 | "Bitter Lesson" paper |
| 🌐 | AI Weekly | https://aiweekly.co/alerts/microsoft-open-sources-freehand-harness-beats-rivals-11-of-11 | FreeHand coverage |
| 🌐 | Ground Truth | https://groundtruth.day/news/microsoft-freehand-agent-harness-paper.html | FreeHand analysis |
| 🌐 | Sulat | https://news.sulat.com/2026/12/04/freehand-harness/ | FreeHand vs OpenCode |
| 🌐 | i10x.ai | https://i10x.ai/news/freehand-agent-harness-codex-claude-code-cost-study | FreeHand cost study |
| 🌐 | novadeck-org/novadeck | https://github.com/novadeck-org/novadeck | Parallel agent desktop |
| 🌐 | novadeck.dev | https://novadeck.dev/ | Novadeck site |
| 🌐 | Show HN Novadeck | https://wpnews.pro/news/show-hn-desktop-app-where-my-coding-agents-sort-it-out-without-me | Show HN write-up |
| 🌐 | getagni/agni | https://github.com/getagni/agni | Educational harness; GLM5.2 70% SWE |
| 🌐 | HN Agni | https://news.ycombinator.com/item?id=50746752 | Show HN: Agni |
| 🌐 | Show HN Agni | https://wpnews.pro/news/show-hn-i-built-a-coding-agent-to-learn-harness-engineering | Agni write-up |
| 🌐 | Show HN agent-canary | https://wpnews.pro/news/show-hn-200-line-local-python-harness-to-audit-ai-agent-sandbox-leaks | Sandbox audit tool |
| 🌐 | DEV.to agent-canary | https://dev.to/supermnr/i-built-a-200-line-canary-test-to-audit-my-ai-agent-setup-my-dev-box-scored-14-2j2 | author scored 1/4 |
| 🌐 | codewhale-hq/Codewhale | https://github.com/codewhale-hq/Codewhale | Rust agent 41K stars |
| 🌐 | Databricks blog | https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills | Marketplace Skills launch |
| 🌐 | AlphaSignal Databricks | https://alphasignal.ai/news/databricks-lets-nvidia-skills-train-coding-agents-on-gpu-workflows | NVIDIA skills |
| 🌐 | Superpower Daily | https://superpowerdaily.com/posts/databricks-adds-governed-ai-agent-skills-to-its-marketplace-starting-with-nvidia | Databricks Skills |
| 🌐 | claudeupdates.dev | https://www.claudeupdates.dev/version/2.1.335 | CC v2.1.335 125 changes |
| 🌐 | Releasebot CC | https://releasebot.io/updates/anthropic/claude-code | CC Dec changelog |
| 🌐 | Sulat harness-audit | https://news.sulat.com/2026/12/03/claude-code-harness-audit/ | harness-audit explained |
| 🌐 | DEV.to harness-audit | https://dev.to/raxxostudios/claude-code-21335-adds-an-audit-for-outdated-agent-code-1629 | harness-audit coverage |
| 🌐 | kongchang.com | https://kongchang.com/en/articles/claude-code-v2-1-335-update-remote-mcp-connections-and-enhanced-terminal-experience | CC v2.1.335 bilingual |
| 🌐 | Releasebot Grok | https://releasebot.io/updates/xai/grok-build | Grok Build Dec release notes |
| 🌐 | grok.com/news | https://grok.com/news/cursor-is-now-grok-build | Official rebrand announcement |
| 🌐 | Grok docs | https://docs.grok.com/build/whats-new | Grok Build new features |
| 🌐 | Grok changelog | https://grok.com/product/build/changelog | Grok Build changelog |
| 🌐 | DevOps.com Grok | https://devops.com/spacex-renames-cursor-grok-build-and-agents-did-the-heavy-lifting | SpaceX agents did the work |
| 🌐 | wisevoter Copilot | https://wisevoter.com/world/2026/12/01/github-copilot-multi-reviewer-code-review | Multi-reviewer review |
| 🌐 | Help Net Security | https://www.helpnetsecurity.com/2026/12/01/github-ai-code-review-agents/ | Copilot review agents |
| 🌐 | App Dev Magazine | https://appdevelopermagazine.com/github-copilot-adds-new-connectors/ | Copilot 17 connectors |
| 🌐 | GitHub Blog | https://github.blog/ai-and-ml/github-copilot/whats-new-with-github-copilot-coding-agent/ | Copilot coding agent what's new |
| 🌐 | OpenClaw digest | https://github.com/datnguyenquy94/news-radar/issues/1285 | OpenClaw Dec 4 |
| 🌐 | openclaw releases | https://github.com/openclaw/openclaw/releases | OpenClaw v2026.12.2 |
| 🌐 | Harness blog | https://www.harness.io/blog/harness-acquires-augment-code-cosmos | Augment acquisition |
| 🌐 | The New Stack | https://thenewstack.io/harness-augment-cosmos-acquisition/ | Harness/Augment analysis |
| 🌐 | star-history ECC | https://www.star-history.com/affaan-m/ecc/ | ECC 313.6K stars global #15 |
| 🌐 | AI Radar Dec 3 | https://github.com/HuggerHustle/ai-radar/issues/378 | Trending repos Dec 3 |
| 🌐 | harness/harness-skills | https://github.com/harness/harness-skills | Harness CI/CD skills collection |
| 🌐 | Adyen agent-marketplace | https://github.com/Adyen/agent-marketplace | Agent resource installer CLI |
| 🌐 | morphllm comparison | https://www.morphllm.com/comparisons/grok-build-vs-claude-code | Grok Build vs CC comparison |

**Web (Japan):**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🇯🇵 | Qiita/kai_kou | https://qiita.com/kai_kou/items/437335f2f74d1ec3b18b | Grok Build hooks detection gap at v0.2.112 |
| 🇯🇵 | Qiita/xdaily | https://qiita.com/xdaily/items/cb1902d19f798ebd04a5 | Dec 3 LLM daily news (CC 400K + Skills) |
| 🇯🇵 | Zenn/gemcook | https://zenn.dev/gemcook/articles/77dbd8491b920a | CC+Codex design → Grok implementation workflow |
| 🇯🇵 | Zenn/koedesk | https://zenn.dev/koedesk/articles/claude-code-grok-x-ad-targeting | CC→Grok headless automation |
| 🇯🇵 | Zenn/ryuka_lucas | https://zenn.dev/ryuka_lucas/articles/agent-teams-harness-engineering | 11 CC skills = all harness components |
| 🇯🇵 | @IT (atmarkit) | https://atmarkit.itmedia.co.jp/ait/articles/2612/01/news074.html | Skills over MCP practical guide (Dec 1) |
| 🇯🇵 | ITmedia | https://www.itmedia.co.jp/news/article/2611/27/2000003513/ | Skills over MCP mainstream JP coverage |
| 🇯🇵 | Publickey | https://www.publickey1.jp/blog/26/mcpskills_over_mcpmcp.html | Skills over MCP technical details |
| 🇯🇵 | GameMakers.jp | https://gamemakers.jp/article/2026_12_01_152436/ | Grok Build terminal CC import/resume |
| 🇯🇵 | manabinoyakata | https://manabinoyakata.com/2026/12/02/grok-build-guide/ | Grok Build guide Dec 2 |
| 🇯🇵 | Qiita/kurogoma939 | https://qiita.com/kurogoma939/items/ca63b44a2bafab1fecbe | Harness Engineering 2026 year review |
| 🇯🇵 | Zenn/suwash | https://zenn.dev/suwash/articles/agentic-coding-clis_20260807 | 6 coding harnesses cross-agent design |

**Web (China):**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🇨🇳 | huiliyi37/Tianshu-harness | https://github.com/huiliyi37/Tianshu-harness | Tianshu CVM harness; DeepSeek V4 optimized |
| 🇨🇳 | oh-my-tianshu | https://github.com/huiliyi37/oh-my-tianshu | DSH MIT fork; full-featured |
| 🇨🇳 | Zhihu MCP guide | https://zhuanlan.zhihu.com/p/2010143969758188866 | Best MCP servers 2026 CN |
| 🇨🇳 | cnblogs/aifrontiers | https://www.cnblogs.com/aifrontiers/p/19692571 | MCP/Skills/Agent/OpenClaw guide |
| 🇨🇳 | cnblogs/package | https://www.cnblogs.com/package/articles/20136494 | 10 MCP servers for agents |
| 🇨🇳 | Awesome-MCP-ZH | https://github.com/yzfly/Awesome-MCP-ZH | CN MCP resource curation |
| 🇨🇳 | CSDN MCP/Agent | https://blog.csdn.net/m0_65555479/article/details/147048882 | 8 agent frameworks + MCP integration |
| 🇨🇳 | mcp-docs.cn | https://mcp-docs.cn/clients | CN MCP client documentation |

**Hacker News:**
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| annanay | Show HN: I built a coding agent to learn Harness Engineering (Agni) | 2 | 0 | "GLM5.2 ~70% SWE-bench at $0.33/task" | https://news.ycombinator.com/item?id=50746752 |
| (anon) | Show HN: 200-line Python sandbox audit (agent-canary) | — | — | "my dev box scored 1/4" | https://wpnews.pro/news/show-hn-200-line-local-python-harness-to-audit-ai-agent-sandbox-leaks |
| mzpkdev | Show HN: Desktop app where my coding agents sort it out (Novadeck) | — | — | "runs 4-6 Claude sessions in parallel" | https://wpnews.pro/news/show-hn-desktop-app-where-my-coding-agents-sort-it-out-without-me |

---

## Stats Block

```
├─ 🟢 HN: 3 posts │ ~4 combined pts
├─ 🌐 Web: ~70 pages │ 🇯🇵 12 │ 🇨🇳 8
└─ 🗣️ Top voices: microsoft/FreeHand, huiliyi37/Tianshu-harness, Databricks/NVIDIA │ Qiita/kai_kou, Zenn/gemcook
```

---

## Out of Scope but Notable

- **LongHorizon-Harness** (AMAP-ML/LongHorizon-Harness, 1.9K stars, Oct 21): computer-use loop harness; WeaveBench 51.8%→80.7%, OSWorld 2.0 2.8%→8.3%; Manager/Executor/Auditor three-role system — this overlaps with ai-software-factory (orchestration pipeline for multi-step workflows) but the harness infrastructure layer is in scope; the computer-use benchmark results belong to open-models-geopolitics / broader eval space.
- **agent-beacon** (Asymptote-Labs/agent-beacon, 3.9K stars): cross-harness memory layer capturing sessions from 20+ harnesses; reusable via MCP or Skills — interesting multi-harness infrastructure but no Dec 4 release event; monitor for further development.
- **ECC at 315K stars / global rank #15**: a skills/performance system, not a model — but its scale is a paradigm signal about the skills layer becoming as important as the agent layer itself.

---

## Data Gaps

- **DuckDuckGo HTML endpoint:** CAPTCHA returned for both JP and CN WebFetch calls; fell back to WebSearch — same gap as Dec 2 run
- **Reddit, X/Twitter:** excluded per instructions; likely contain FreeHand "bitter lesson" discussion and Grok Build hooks gap reactions
- **Bluesky:** `bluesky=OK` per SOURCE HEALTH; no specific harness-focused Bluesky posts surfaced (Bluesky MCP server for coding agents found — postoncehq/bluesky-mcp — but no harness community signals)
- **Hermes v0.23.7+:** desktop shell default change noted but no tagged release; full Dec 4 state unclear
- **OpenCode v2.4.4+:** no Dec 2026 post-v2.4.3 release found; possible update window
- **GitHub Copilot CLI exact version:** release notes tracked via Releasebot but specific version number not surfaced
- **Zenn private articles:** some member-only content inaccessible
- **Estimated coverage:** ~83% — strong on new harness launches, incumbent updates, extension economy; thin on Bluesky, TikTok/Instagram/YouTube (no platforms returning harness-specific content); no Polymarket markets active on this topic

---

## Key Quotes

> "For weaker models these presets are a crutch; for frontier models they become a cage." — Microsoft FreeHand paper (arXiv:2612.02442) ([link](https://arxiv.org/abs/2612.02442))

> "Grok Build CLI、CLAUDE.mdは読んでもhooksは検出しなかった" ("Grok Build CLI reads CLAUDE.md but hooks were not detected") — Qiita/kai_kou, empirical Grok Build v0.2.112 investigation ([link](https://qiita.com/kai_kou/items/437335f2f74d1ec3b18b))

> "把目标、状态、证据、资源、权限与终止条件从对话历史中外部化，由运行时持续管理" ("Externalizes goals, state, evidence, resources, permissions, and termination conditions from conversation history; the runtime continuously manages them") — Tianshu Harness README, on CVM design ([link](https://github.com/huiliyi37/Tianshu-harness))

> "My dev box scored 1/4" — agent-canary author, Show HN Dec 2 ([link](https://dev.to/supermnr/i-built-a-200-line-canary-test-to-audit-my-ai-agent-setup-my-dev-box-scored-14-2j2))

> "決めた仕様に沿って実装とテストを進めてもらいます。何を作るか、既存の設計をどこまで変えるかは、Claude Code や Codex 側で詰めておきます。" ("Specifications are finalized before delegation; Grok handles implementation+testing per requirements") — Zenn/gemcook on multi-harness design/implementation split ([link](https://zenn.dev/gemcook/articles/77dbd8491b920a))

> "FreeHand outscores every tested model's own first-party harness in 11 of 11 settings, by 5.1 points on average at 49% lower cost." — aiweekly.co summary ([link](https://aiweekly.co/alerts/microsoft-open-sources-freehand-harness-beats-rivals-11-of-11))

> "Skills installed from the Databricks Marketplace inherit Unity Catalog permissions, audit logs, and automatic provider updates." — Databricks blog ([link](https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills))

> "Created 11 Skills with Claude Code, and They Were All Harness Components" — Zenn/ryuka_lucas, finding that skill development organically produces harness infrastructure ([link](https://zenn.dev/ryuka_lucas/articles/agent-teams-harness-engineering))
