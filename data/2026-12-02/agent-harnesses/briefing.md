# AI Agent Harnesses & Extension Economy — Daily Briefing
**Date:** 2026-12-02
**Query type:** GENERAL
**Sources:** Web (global), Web (Japan), Web (China), Hacker News, GitHub Trending, arXiv

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 5 posts | ~30 pts combined | Show HN: Cerium, Mizan, Mash, Parley; 🌐 |
| Web (global) | 50 pages | — | 🌐 WebSearch + WebFetch; news/blog/docs |
| Web (Japan) | 10 pages | — | 🇯🇵 Qiita, Zenn, note, biton.co.jp |
| Web (China) | 8 pages | — | 🇨🇳 ai-club.cn, 53ai.com, sohu.com, 80aj.com, CSDN, jishuzhan.net |
| GitHub Trending | 15 repos | star counts noted | 🌐 Nov 2–8 weekly + Nov 29 digest |
| arXiv | 1 paper | — | arXiv:2611.40368 git-harness |

---

## Synthesized Findings

### 1. [new] Cursor → Grok Build Rebrand: Full Platform Rewrite 🌐🇨🇳
**Claim:** SpaceX rebranded Cursor to Grok Build (Nov 30); rebuilt from scratch 3–10× faster; new Agents Window; Grok unified product matrix.
**Evidence:**
- Complete rewrite; "3-10x faster and uses less memory"; new Agents Window (3× more responsive multi-task management; runs on its own foundation separate from VS Code components)
- **@Cursor → @Build** in Slack/GitHub/Linear/Jira integrations; deadline Dec 7
- Terminal uses Cursor's agent software + adds Anthropic/Google/OSS model support
- Product matrix now: Grok (assistant) · Grok Build (IDE) · Grok Bot (knowledge work) · Grok API · Grok Origin (agent repo)
- SpaceX's AI team built proof of concept by deploying a swarm of agents in a shared Projects workspace "in weeks"
- Existing sessions carry over; editor settings preserved; pricing unchanged

**Sources:** [WinBuzzer](https://winbuzzer.com/2026/12/01/cursor-becomes-grok-build-with-a-rebuilt-ai-coding-workspace-xcxwbn/) · [ExplainX](https://explainx.ai/blog/cursor-becomes-grok-build-desktop-rebrand-november-2026) · [Digg](https://digg.com/ai/s65sufey)
**CN Coverage:** 🇨🇳 [53AI](https://www.53ai.com/news/LargeLanguageModel/2026120158136.html) · [Sohu](https://m.sohu.com/a/1108773892_211762) · "再见了 Cursor，AI 创业的草莽时代结束了" ("Goodbye Cursor, the wild west era of AI startups is over") — 163.com

---

### 2. [new] Anthropic Skills over MCP Public Beta: MCP Servers Ship Skills 🌐🇯🇵🇨🇳
**Claim:** On MCP's 2nd birthday (Nov 24–25), Anthropic GA'd Tasks + Elicitation and launched Skills over MCP beta — MCP servers can now publish step-by-step workflow Skills alongside tools; 85% context reduction.
**Evidence:**
- **Skills over MCP** (public beta): servers publish Skills with tools; Claude loads only when needed; auto-update with server; zero separate user installs
- **85% context reduction** vs loading all skills upfront
- **Tasks** (GA): servers execute long-running background jobs with full agent loop; ZoomInfo deep research example
- **Elicitation** (GA): servers pause to request user confirmation (Supabase: costs before paid projects; Railway: before destructive changes; GitHub: deletion confirmation)
- **File Uploads** (rolling out): passes PDFs/spreadsheets/images to servers without routing through context window
- Connectors + Skills unified under single "plugins" entry in Claude
- **Availability**: Pro/Max/Ultra default-on; Team: admin must enable; Enterprise: coming soon
- **Scale**: 700M+ monthly MCP SDK downloads; 10K+ connectors
- **First adopters**: Shopify (designs/updates merchant stores end-to-end), HubSpot (customer onboarding), Atlassian (org context for analysis), Carta (equity drafting, coming soon)

**Sources:** [Anthropic](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · [Dataconomy](https://dataconomy.com/2026/11/26/anthropic-adds-skills-over-mcp-to-claude-and-claude-code/) · [The Next Web](https://thenextweb.com/news/anthropic-claude-skills-over-mcp-tasks-elicitation) · [AlphaSignal](https://alphasignal.ai/news/anthropic-expands-mcp-with-skills-background-tasks-and-direct-file-transfers) · [matthewswong.com](https://www.matthewswong.com/en/blog/skills-over-mcp-tasks-elicitation-file-uploads/)
**JP:** 🇯🇵 "MCP サーバーがツールと一緒に Skills を配布できるようになりました" ([Qiita/xdaily](https://qiita.com/xdaily/items/728ed748ab738b8aa9ac)); [note.com](https://note.com/natty_toucan386/n/n1d308d055ff3); [biton.co.jp](https://www.biton.co.jp/blog_86.html) ("AIの道具に「使い方の手順書」が付いてくる時代へ")
**CN:** 🇨🇳 "MCP服务器现在可以自带Skills，Claude接入之后，需要时就能直接加载使用" ([ai-club.cn](https://www.ai-club.cn/news-article/70099)); [blockweeks.com](https://blockweeks.com/view/347889)

---

### 3. [new] Amazon Ergo + AgentCore: Open-Weight Agentic Model & Managed Harness 🌐
**Claim:** Amazon released Ergo (1.1T parameter open-weight reasoning model, Dec 1) and Claude Managed Agents for Bedrock preview on the same day; both integrated into AgentCore harness.
**Evidence:**
- **Amazon Ergo**: 1.1T parameters; open weights; 400+ output tok/s on Bedrock; $1/M input, $3/M output; DeepSWE score 74.2; compatible with CC/Codex/OpenCode/Kiro
- **AgentCore harness** supports Ergo via `us.amazon.ergo-1.0` / `global.amazon.ergo-1.0` model IDs; CreateHarness/InvokeHarness APIs and CLI/Console
- **Claude Managed Agents for Amazon Bedrock** (preview, Dec 1): fully managed service AWS operates; 14 regions; no additional charges

**Sources:** [Unite.AI](https://www.unite.ai/amazon-releases-open-weight-ergo-model-for-agentic-coding/) · [MWPro](https://mwpro.co.uk/blog/2026/12/01/amazon-bedrock-agentcore-harness-now-supports-amazon-ergo/) · [munderdiffl.in](https://munderdiffl.in/blog/what-is-amazon-ergo/) · [AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/) · [AWS Managed](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)

---

### 4. [new] Devin Bots: Persistent Coordinator Agents Competing with Duet & Dots 🌐
**Claim:** Cognition launched Devin Bots (Nov 19): persistent agents with memory that lead teams of Devins on long-horizon goals; 508/600 memory tasks; ~1,600 PRs/week internally; $48B valuation.
**Evidence:**
- Each Bot takes an ongoing goal ("keep Android at parity with iOS") → breaks into pieces → delegates to Devin sessions
- Bot has memory across weeks; contacts humans only when blocked; runs on its own cloud machine
- Memory benchmark (past.dev, Nov 28): 508/600 (highest of 3 tested leading agents)
- Internal metric: ~1,600 PRs merged/week across ongoing responsibilities
- Per-tool MCP permissions (Nov 12); budgets with delegated permissions; self-serve SSO; group-based access
- Directly positioned to compete with Anthropic Claude Duet and OpenAI Dots

**Sources:** [i10x.ai](https://i10x.ai/news/cognition-devin-bots-persistent-coding-agents) · [Fortune](https://fortune.com/2026/11/17/exclusive-cognition-bets-on-devin-bots-coding-agents-in-challenge-to-anthropics-duet-and-openais-dots/) · [Sulat News](https://news.sulat.com/2026/11/28/devin-memory-benchmark/) · [Automater.ai](https://automater.ai/news/devin-bots-cognition-persistent-coding-agents/)

---

### 5. [new] git-harness: Git-Native Coding Agent Harness (arXiv:2611.40368) 🌐
**Claim:** git-harness treats every agent turn, workspace snapshot, tool output, and subagent branch as immutable Git objects; 79/89 on Terminal-Bench v2.1 at 16% lower cost.
**Evidence:**
- Author: Hejian Sang; Nov 30 arXiv submission; CC BY-NC-ND 4.0
- Builds on Git's object model and plumbing; zero-dependency; append-only prompt prefixes; exact history recall; atomic conversation-and-code rewind
- **Terminal-Bench v2.1**: 79/89 tasks (vs Pi 76/89, p=0.549); median 68.5s (vs Pi 72.9s); 16% lower mean API cost ($0.238 vs $0.282); 0.55% median Git overhead
- Cross-harness: up to 14/15 on Opus 5.5 across 240 trials

**Sources:** [arXiv:2611.40368](https://arxiv.org/abs/2611.40368) · [github.com/HJSang/git-harness](https://github.com/HJSang/git-harness)

---

### 6. [new] New Non-Incumbent Harnesses: Mash, Cerium, Mizan, Harness Relay, Parley 🌐
**Claim:** Four new multi-harness aggregator tools launched Nov 30 (Show HN cluster), each taking a different angle on the "run multiple coding agents together" problem.

**Mash** (Show HN Nov 30): Multi Agent Super Harness; implementer + reviewer pair; 5 CLIs (CC/Codex/agy/grok/muse); plain Markdown logs until reviewer has no blocking comments; deterministic Python loop; self-improves recursively.
- [wpnews.pro](https://wpnews.pro/news/show-hn-mash-pair-programming-for-ai-agents)

**Cerium** (CeriumHQ/cerium, `npx @ceriumhq/host ui`): 9 coding CLIs unified (CC/Codex/Grok Build/OpenCode/Muse Code/Antigravity/Copilot/Devin); per-thread git worktrees; rewind checkpoints; SQLite event log; local MCP injection; daemon mode for remote approvals.
- [github.com/CeriumHQ/cerium](https://github.com/CeriumHQ/cerium) · [HN](https://news.ycombinator.com/item?id=50721462)

**Mizan** (csa7mdm/mizan): Zero-dep Node.js 24+; 5-agent control plane (CC/Codex/Cursor/OpenCode/Antigravity); **94% token reduction** (1200+ skills/50K tok → 6–11 skills/3K tok); 4-tool SQLite FTS5 Hub MCP; strict stdio-only; `~/.claude/brain` store; DNS rebinding guards + CSRF protection; ≤30 lessons capped memory; weekly 0-token health audits.
- [github.com/csa7mdm/mizan](https://github.com/csa7mdm/mizan) · [wpnews.pro](https://wpnews.pro/news/show-hn-mizan-local-first-5-agent-control-plane-zero-dep-node-24-stdio-mcp)

**Harness Relay** (Agentic-System-Lab, Nov 30): 12 coding agents; "lead agent designs a team for each question with each model's traits in mind"; cross-platform (macOS/Windows/Linux incl. Arm64).
- [github.com/Agentic-System-Lab/harness-relay](https://github.com/Agentic-System-Lab/harness-relay/releases/tag/2026-11-30)

**Parley**: CLI + MCP server for local multi-model deliberation; fuses Claude/Codex/Gemini answers; consensus or flags disagreements; no code sent externally.
- [wpnews.pro](https://wpnews.pro/news/show-hn-cli-and-mcp-for-model-fusion-via-harnesses)

---

### 7. [update] Claude Code v2.1.333–334: REVIEW.md, Selective Stop, 400K Auto-compact 🌐🇯🇵
**Claim:** New fact: v2.1.334 (Dec 1) adds per-folder REVIEW.md, 400K auto-compact for 1M models, Bedrock system prompt caching boundary; v2.1.333 adds selective agent stop and mod streaming.
**Evidence:**
- **v2.1.334** (Dec 1, 283 changes): auto-compact at ~400K for 1M-context models (`CLAUDE_CODE_AUTO_COMPACT_WINDOW`); `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` marker for Bedrock cache; model search box (25+ models); Windows Arm desktop support; full-screen panes `placement: "full"`
- **v2.1.333**: per-folder REVIEW.md for `/code-review`; selective agent stop (stop one mid-execution without killing workflow); `$.model.stream` for mod completions; `$.model.complete` supports `schema` + `thinking` params
- Nov range (v2.1.305–2.1.331): pooled group budgets; sandboxed Bash permission flow; Code Mode opt-in; enhanced macOS/Linux/WSL sandbox; managed plugin auto-updates (Nov 30)
- **Claude Ship** (Nov 23): Code Review (GA) + PR Steward (beta) + Claude Approvals (beta) for GitHub PRs; "observe-only rollout before enabling automatic approvals" recommended

**Sources:** [dev.classmethod.jp](https://dev.classmethod.jp/en/articles/20261202-cc-updates-v2-1-334/) · [Releasebot](https://releasebot.io/updates/anthropic/claude-code) · [aiagentstore.ai](https://aiagentstore.ai/ai-agent-news/topic/coding/2026-12-01)

---

### 8. [update] GitHub Copilot: Evals + Browser Use + GPT-6.2 + MAI Code 2 (Nov 17) 🌐
**Claim:** New fact: Copilot Evals and browser use hit public preview Nov 17; GPT-6.2 Astra & Sol, MAI Code 2, Gemini 4 Neon added Nov 17–18; local harness retirement set for Feb 2027.
**Evidence:**
- **Copilot Evals** (public preview Nov 17): repeatable testing for skills/custom agents/MCP tools; natural language or `/eval`; uses Vally engine; VS Code/CLI/app
- **Browser use** (public preview Nov 17): Chromium from CLI/app/VS Code/JetBrains; click/debug/test/fill forms; off by default; Chrome extension + Node.js 22+
- **New models** (Nov 17–18): GPT-6.2 Astra & Sol, MAI Code 2 & Flash, Gemini 4 Neon
- Retired (Nov 16): Claude Opus 4.8, Opus 5, GPT-5.6 Terra → Opus 5.5, GPT-6.1 Sol
- **Model-policy REST API** (GET/PATCH) for org governance
- **Local harness retirement: February 2027** (Copilot harness default since v1.143)
- Billing: default code-review billing shifts to repo-owning org effective Dec 30

**Sources:** [AgentMaps](https://www.agentmaps.org/timeline/github-copilot-browser-use-preview/) · [ustechautomations](https://ustechautomations.com/resources/blog/github-copilot-evals-explained-what-it-changes) · [tech.hub.ms](https://tech.hub.ms/github-copilot/roundups/weekly-github-copilot-roundup-2026-11-23) · [SuperpowerDaily](https://superpowerdaily.com/posts/github-adds-browser-actions-and-azure-devops-repositories-to-its-copilot-app)

---

### 9. [update] Hermes v0.23.6: Chat Integrations Become Plugins (586 PRs) 🌐
**Claim:** New fact: Hermes v0.23.6 (Dec 1) moves Feishu/DingTalk/QQ/Weixin to plugins; agentinbox plugin launched; 586 PRs merged.
**Evidence:**
- 586 PRs merged since v0.23.5 → v0.23.6 (Dec 1 stable)
- Feishu/Lark, QQ Bot, DingTalk, Weixin now run as plugins; Feishu installed by default, idle until configured
- New plugins: agentinbox, kanban (0.5.0), google-meet, teams-pipeline
- Slash-command consolidation (/verbose as one detail command); faster plugin passes
- Opt-in typed-graph mode for llm-wiki skill

**Sources:** [freedom.tech](https://freedom.tech/posts/2026-12-02-hermes-agent-0-23-6/) · [GitHub releases](https://github.com/NousResearch/hermes-agent/releases) · [hermesatlas.com](https://hermesatlas.com/guide/)

---

### 10. [update] OpenClaw 2026.12.1-beta.1: Deep Research, Browser Handoff, ShellBench 🌐
**Claim:** New fact: 2026.11.10 added Deep Research + Knowledge plugin + browser tab handoff; OpenClaw Foundation launched ShellBench; 2026.12.1-beta.1 adds leaner Gateways, shareable templates; ClawHub now VirusTotal-scanned.
**Evidence:**
- **Deep Research** with cited sources (Nov 10)
- **Knowledge memory plugin** (bundled)
- **Browser tab handoff**: user can take control at sign-in/CAPTCHA/checkout steps
- **ShellBench** (OpenClaw Foundation): evaluates agents on practical shell/computing tasks vs synthetic benchmarks
- **ClawHub VirusTotal scanning**: all skills scanned (not automatically approved; provenance review still required)
- 2026.12.1-beta.1: leaner Gateways, shareable agent templates, ClawHub category browsing, background package prep, expanded Slack Knowledge
- 2026.12.1-beta.2: stops runaway tool arguments across providers; improved chat recovery/compaction; stronger credential handling
- ~500 active PRs; "359 issues updated in one day" community scale

**Sources:** [BigHatGroup](https://www.bighatgroup.com/blog/openclaw-weekly-2026-11-30/) · [freedom.tech beta.1](https://freedom.tech/posts/2026-11-28-openclaw-2026-12-1-beta-1/) · [docs.openclaw.ai](https://docs.openclaw.ai/releases)

---

### 11. [update] OpenCode v2.4.3: Automations, 11 Themes, Code Mode Enhancements 🌐
**Claim:** New fact: v2.4.3 (Nov 29) adds Automations in Desktop, 11 WCAG-calibrated themes, gzip compression, agent()/llm() with JSON Schema in Code Mode, mobile push notifications.
**Evidence:**
- Automations in Desktop for viewing/managing scheduled automations
- 11 new WCAG 2.2 themes; OpenMono as default code font
- Request body gzip compression; Claude Agent subagent auto-stops on idle
- `agent()` and `llm()` with optional JSON Schema output in Code Mode
- Mobile push notifications include question/answer/error/permission details
- Native Windows machine worker support

**Sources:** [anomalyco/opencode](https://github.com/anomalyco/opencode/releases) · [agentvera.dev](https://agentvera.dev/en/agent-changelog/opencode/)

---

### 12. [update] Extension Economy: Skills over MCP Reshapes Ecosystem; Big Tech OSS Week 🌐🇨🇳
**Claim:** New fact: Skills over MCP beta (Nov 24–25) is the biggest ecosystem shift; 700M+ monthly MCP SDK downloads; Big Tech OSS week (Nov 2–8) dropped Alibaba open-code-review (50K stars), Google modern-web-guidance, NVIDIA SkillEvaluator, Tencent LoopForge.
**Evidence:**
- **Skills over MCP**: MCP servers become Skills distribution channels; 85% context reduction; Shopify/HubSpot/Atlassian/Carta as first adopters
- **MCP Tasks**: enables autonomous agent loops inside MCP servers (CN framing: 「Agent自主循環」)
- **700M+** monthly MCP SDK downloads; **10K+** connectors
- Google Workspace MCP server (Nov 25, free, 5K req/day); mandatory for Workspace access from Feb 1 2027
- **Big Tech OSS week (Nov 2–8)**:
  - Google [modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src): +1,875 stars/day; web platform best practices in agent context
  - Alibaba [open-code-review](https://github.com/alibaba/open-code-review): 50K stars; 5–15× fewer tokens than general-purpose review
  - NVIDIA [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator): 1.5K stars; Skill Lift metric
  - Tencent [LoopForge](https://github.com/Tencent/LoopForge): 665 stars; workflow orchestration+governance
- Nov 29 trending: superpowers +5,753 stars in one week
- CN: AIUsage 0.17 (sylearn/AIUsage): one-click MCP+Skill management; "管理工具的元工具正成为开发者新刚需" ("meta-tools for managing AI tools are a new developer necessity")

**Sources:** [AgentConn](https://agentconn.com/blog/big-tech-open-sourcing-agent-harness/) · [josedacruz.com](https://www.josedacruz.com/2026/11/11/github-weekly-ai-agent-tools-trending-right-now-november-2-november-8-2026/) · [DaniePerezier digest](https://github.com/DaniePerezier/Agent-Harnesses/releases/tag/digest-2026-11-29) · [80aj.com](https://www.80aj.com/2026/11/29/aiusage-017-agent-mcp-skill/)

---

### 13. [update] VS Code 1.148 + AHP 1.1.0: Dev Containers, keepAwakeWhileWorking 🌐
**Claim:** New fact: VS Code 1.148 (Nov 25) adds Dev Container creation for agent sessions, keepAwakeWhileWorking preview, Agent Host Protocol 1.1.0.
**Evidence:**
- Dev Container creation for agent sessions
- `keepAwakeWhileWorking` preview: prevents host sleep during unattended agent runs
- **Agent Host Protocol 1.1.0** (AHP)
- Improved agent chat performance

**Source:** [aiagentstore.ai](https://aiagentstore.ai/ai-agent-news/topic/coding/2026-12-01)

---

### 14. [new] Authorization/Compaction Attacks: CSA Research Note (Nov 24–26) 🌐
**Claim:** Cloud Security Alliance research note: permission-prompt replies or context compaction can rewrite agent authorization policies, enabling bypass of harness protections.
**Evidence:**
- CSA research note (Nov 24–26) + arXiv papers: permission-prompt replies can embed authorization policy overrides
- Context compaction (summarization) can silently rewrite denial rules
- Mitigation: treat permission replies and summaries as untrusted; move deny rules to managed settings not compactable context
- Supply chain (ongoing): 15.4% of harness setups have unpinned MCP packages (24.5% in MCP-configured setups)

**Sources:** [aiagentstore.ai](https://aiagentstore.ai/ai-agent-news/topic/coding/2026-12-01) · [arXiv:2609.07360](https://arxiv.org/pdf/2609.07360) · [techjacksolutions](https://techjacksolutions.com/ai/agentic-ai/secure/agent-supply-chain-security/)

---

### 15. [new] Other New Launches: Prospero Stable, Coucou, OpenBot, Rakazo 🌐
**Prospero** (Nov 27 official stable, skeeto/prospero): native C++ single-binary; Windows/macOS/Linux; now supports llama.cpp + vLLM for local inference (prior: OpenAI + Anthropic API only).
- [emergent.sh](https://emergent.sh/news/prospero-single-binary-c-coding-harness-local)

**Coucou** (Louis-CFM/coucou, 7,068 stars, Swift): macOS menu bar + iPhone lock screen for approving agent actions from notification area; human-in-loop from mobile.
- [github.com/Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)

**CopilotKit OpenBot** (10,506 stars): sandboxed computer with governance; "decides whether the action is allowed before it happens and logs what happened after."
- [github.com/CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)

**Rakazo** (elie222/rakazo, 7,600 stars): self-hostable, model-customizable alternative to vendor-locked agent bots.
- [github.com/elie222/rakazo](https://github.com/elie222/rakazo)

---

### 16. [update] JP Harness Engineering Community: Pruning Paradigm, New Skills 🇯🇵
**Claim:** New fact: JP Zenn/Qiita Nov–Dec 2026 coalesces around "pruning accumulated instructions" as Nov insight; AutoHarness skill and harness-audit skill published; 100-skill growth records shared.
**Evidence:**
- Nov 2026 JP insight: 「積んだ指示を削る」("pruning accumulated instructions") — with model updates, remove outdated system prompts and duplicate tools
- **AutoHarness skill**: `/autoharness-init` auto-generates type-check/lint/naming rules to `.claude/rules/harness.md`
- **harness-audit skill**: diagnoses CC environment from 8 perspectives, scores, provides prioritized recommendations
- Community sharing: "Claude Codeで100個のSkillを育てた全記録" (100 skills grown over 4 months)
- 5-layer design patterns for CC harnesses = most popular shared framework
- Google Workspace MCP mandatory by Feb 2027 = widely noted
- JP framing: 「2026年はハーネスの年」("2026 is the year of harnesses") — ongoing meme, year-end reviews active

**Sources:** [Qiita/kurogoma939](https://qiita.com/kurogoma939/items/ca63b44a2bafab1fecbe) · [Zenn/shintaroamaike](https://zenn.dev/shintaroamaike/articles/df3ecc0ddee047) · [Zenn/kosk_t](https://zenn.dev/kosk_t/articles/claude-code-harness-audit-skill) · [Zenn/takuyanagai0213](https://zenn.dev/takuyanagai0213/articles/claude-code-100-skills-full-record)

---

### 17. [update] Codex CLI: GPT-6.2 Sol Default, Resume Function, FedRAMP 🌐
**Claim:** New fact: Codex CLI v0.172.0 (Nov 20) sets GPT-6.2 Sol as default; adds Resume (restores saved permissions + workspace state); FedRAMP routing added.
**Sources:** [beevr.ai](https://beevr.ai/blog/ai-coding-agents-november-2026)

---

### 18. [new] Google Jules Shutdown: Dec 31, 2026 🌐
**Claim:** Google Jules coding agent goes read-only Nov 11; full shutdown Dec 31, 2026.
**Source:** [beevr.ai](https://beevr.ai/blog/ai-coding-agents-november-2026)

---

### 19. [update] Devin Desktop (Cognition): Enterprise MCP Permissions + Bots 🌐
**Claim:** New fact: Devin Nov 2026 adds per-tool MCP permissions (Nov 12), Devin Bots (Nov 19), budgets with delegated permissions, self-serve SSO.
**Source:** [beevr.ai](https://beevr.ai/blog/ai-coding-agents-november-2026) · [fortune.com](https://fortune.com/2026/11/17/exclusive-cognition-bets-on-devin-bots-coding-agents-in-challenge-to-anthropics-duet-and-openais-dots/)

---

**Still true** (ongoing, no new facts this run):
- deepseek-dsh-superagent: DeepSeek dsh-superagent v0.1.0; 276K+ stars Nov 8 (UPDATE: DSH Free Model Plugin 66K stars, see #12)
- prospero-native-cpp-harness: Nov 27 official stable launch (#15 above) → updated
- memdoor-team-solve: 5×Qwen3.8-27B team; 9.8/10 LCBench Hard vs Fable 5
- orkas-local-first-ai-team: Commander → 16 specialist agents; local-first desktop
- factory-droid-1-script-mode: Script Mode (hundreds of tool calls/request); 17% fewer tokens
- vercel-agent-desktop: Rust CLI + OS accessibility tree; ~120ms snapshot; 4.5K+ stars
- uncut-lossless-harness: 7MB Go binary; 4 tools; exits 3 on truncation
- mika-android-agent: Kotlin on-device Android agent; hidden background screen
- langchain-deepagents: batteries-included Python+JS+terminal agent on LangGraph
- anthropic-message-threads: Message Threads beta 35% TTFT reduction; default for CC users
- cursor-marketplace-cc-extension-backdoor: Oct 29 trojaned extension; ~5K users; SSH backdoor (security remains active concern)
- triggerdev-env-var-breach: Nov 1 env var breach; Stripe/Slack credentials; ongoing concern
- android-studio-byoa-acp: BYOA over open ACP; 40+ agents; Rabbit 2 stable
- cc-mcp-tasks-elicitations: v2.1.334 (#7 above) → updated
- harness-context-tax-problem: 400K auto-compact (Nov → Dec), Skills over MCP 85% reduction
- t3-code-harness-control-surface: 38K+ stars; delegate_task cross-provider routing
- harness-engineering-paradigm: JP community year-end reviews active (#16 above) → updated
- antigravity-gemini-cli-successor: Gemini 4 Neon Orchestrator pattern
- layered-oss-stack-over-single-framework: ACP/Fusion/artifact pipeline/600-plugin catalog — still active
- deepseek-harness-team: 276K+ stars; dsh-superagent; DSH Free Model Plugin
- harness-io-acquires-cosmos: Cosmos Software Factory Agent GA; FedRAMP 20x Class A
- orca-ade-parallel-fleet: v1.4.285-286 adds direct MCP integration; Codex servers across restarts
- mcp-security-nsa-supply-chain: authorization/compaction attacks (#14) + ongoing supply chain
- aoki-infostealer-coding-agent-creds: targets .claude.json, Codex config, Copilot tokens; ongoing
- skills-security-prompt-injection-36pct: 157 malicious skills confirmed; STSS attestation
- gitspawn-class-vulnerability: 8 .git/config RCE-class flaws; 4/8 still unpatched
- harness-enterprise-governance-gap: 68% no formal governance policy; 41% don't know which skills agents use
- claude-opus-5-5: Terminal-Bench 4.0 66.4%
- vercel-labs-skills-universal-cli: `npx skills` package manager
- anthropic-managed-agents-mcp-tunnels: Claude Managed Agents for Bedrock preview (Dec 1) → updated
- gpt6-astra-provider-adapter-harness: GPT-6.2 Sol in Codex CLI (#17 above) → updated
- google-ax-agentic-runtime: Kubernetes-native AX; 4 YAML primitives; 11.2K+ stars
- microsoft-intelligent-terminal: Windows Terminal fork; 2,042 stars

---

## Cross-Source Patterns

**Pattern 1: Skills become the dominant MCP extension surface** (global + JP + CN)
- EN: Anthropic Skills over MCP beta ships; Shopify/HubSpot/Atlassian/Carta adopt
- JP: "AIの道具に「使い方の手順書」が付いてくる時代へ" (Biton blog); every major Zenn article now includes Skills
- CN: "MCP大更新，和Skills合体了" (AI Club) goes viral

**Pattern 2: Multi-harness aggregators cluster at Show HN** (global)
- Mash, Cerium, Mizan, Harness Relay, Parley — all shipping Nov 29–30
- All solve same problem (run multiple coding CLIs together) from different angles (pair-programming, 9-CLI unified, 94% token cut, 12-agent coordinator, consensus fusion)

**Pattern 3: Big Tech OSS infra week** (global + CN)
- Google/Alibaba/NVIDIA/Tencent all released agent harness infrastructure repos in same Nov 2–8 window
- CN coverage: Alibaba open-code-review = "5-15x token efficiency" matches CN market preference for local/sovereign tooling

**Pattern 4: Persistent/always-on agents compete directly** (global)
- Devin Bots (Nov 19) vs Anthropic Claude Duet vs OpenAI Dots: three-way competition for "always-on agentic coordinator" segment
- Each offers persistent memory, long-horizon goals, human escalation

---

## Per-Platform Tables

**Web (global):**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | Anthropic | https://claude.com/resources/articles/skills-over-mcp-tasks-and-more | Official Skills over MCP announcement |
| 🌐 | WinBuzzer | https://winbuzzer.com/2026/12/01/cursor-becomes-grok-build-with-a-rebuilt-ai-coding-workspace-xcxwbn/ | Grok Build rebrand details |
| 🌐 | dev.classmethod.jp | https://dev.classmethod.jp/en/articles/20261202-cc-updates-v2-1-334/ | CC v2.1.334 technical breakdown |
| 🌐 | Unite.AI | https://www.unite.ai/amazon-releases-open-weight-ergo-model-for-agentic-coding/ | Amazon Ergo announcement |
| 🌐 | AWS | https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/ | AgentCore + Ergo integration |
| 🌐 | AWS | https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ | Claude Managed Agents Bedrock preview |
| 🌐 | Fortune | https://fortune.com/2026/11/17/exclusive-cognition-bets-on-devin-bots-coding-agents-in-challenge-to-anthropics-duet-and-openais-dots/ | Devin Bots exclusive |
| 🌐 | arXiv | https://arxiv.org/abs/2611.40368 | git-harness paper |
| 🌐 | AgentConn | https://agentconn.com/blog/big-tech-open-sourcing-agent-harness/ | Big Tech OSS week |
| 🌐 | AgentMaps | https://www.agentmaps.org/timeline/github-copilot-browser-use-preview/ | Copilot browser use preview |
| 🌐 | freedom.tech | https://freedom.tech/posts/2026-12-02-hermes-agent-0-23-6/ | Hermes v0.23.6 release |
| 🌐 | BigHatGroup | https://www.bighatgroup.com/blog/openclaw-weekly-2026-11-30/ | OpenClaw weekly highlights |
| 🌐 | wpnews.pro | https://wpnews.pro/news/show-hn-mash-pair-programming-for-ai-agents | Mash Show HN |
| 🌐 | wpnews.pro | https://wpnews.pro/news/show-hn-cerium-run-claude-code-codex-and-cursor-in-one-thread | Cerium Show HN |
| 🌐 | wpnews.pro | https://wpnews.pro/news/show-hn-mizan-local-first-5-agent-control-plane-zero-dep-node-24-stdio-mcp | Mizan Show HN |
| 🌐 | wpnews.pro | https://wpnews.pro/news/show-hn-cli-and-mcp-for-model-fusion-via-harnesses | Parley Show HN |
| 🌐 | beevr.ai | https://beevr.ai/blog/ai-coding-agents-november-2026 | Nov 2026 agent update roundup |
| 🌐 | aiagentstore.ai | https://aiagentstore.ai/ai-agent-news/topic/coding/2026-12-01 | Coding AI news Dec 1 |
| 🌐 | munderdiffl.in | https://munderdiffl.in/blog/agent-tools-today-2026-12-02/ | Agent tools today Dec 2 |
| 🌐 | Dataconomy | https://dataconomy.com/2026/11/26/anthropic-adds-skills-over-mcp-to-claude-and-claude-code/ | Skills over MCP coverage |
| 🌐 | The Next Web | https://thenextweb.com/news/anthropic-claude-skills-over-mcp-tasks-elicitation | Skills/Tasks/Elicitation details |
| 🌐 | AlphaSignal | https://alphasignal.ai/news/anthropic-expands-mcp-with-skills-background-tasks-and-direct-file-transfers | Comprehensive MCP update |
| 🌐 | matthewswong.com | https://www.matthewswong.com/en/blog/skills-over-mcp-tasks-elicitation-file-uploads/ | Technical deep-dive |
| 🌐 | i10x.ai | https://i10x.ai/news/cognition-devin-bots-persistent-coding-agents | Devin Bots launch |
| 🌐 | Sulat News | https://news.sulat.com/2026/11/28/devin-memory-benchmark/ | Devin memory benchmark |
| 🌐 | github.com | https://github.com/HJSang/git-harness | git-harness repo |
| 🌐 | github.com | https://github.com/Agentic-System-Lab/harness-relay/releases/tag/2026-11-30 | Harness Relay release |
| 🌐 | github.com | https://github.com/CeriumHQ/cerium | Cerium repo |
| 🌐 | github.com | https://github.com/csa7mdm/mizan | Mizan repo |
| 🌐 | github.com | https://github.com/NousResearch/hermes-agent/releases | Hermes releases |
| 🌐 | github.com | https://github.com/anomalyco/opencode/releases | OpenCode releases |
| 🌐 | emergent.sh | https://emergent.sh/news/prospero-single-binary-c-coding-harness-local | Prospero stable launch |
| 🌐 | github.com | https://github.com/Louis-CFM/coucou | Coucou repo |
| 🌐 | github.com | https://github.com/CopilotKit/OpenBot | OpenBot repo |
| 🌐 | github.com | https://github.com/elie222/rakazo | Rakazo repo |
| 🌐 | github.com | https://github.com/GoogleChrome/modern-web-guidance-src | Google modern-web-guidance |
| 🌐 | github.com | https://github.com/alibaba/open-code-review | Alibaba open-code-review |
| 🌐 | github.com | https://github.com/NVIDIA/SkillEvaluator | NVIDIA SkillEvaluator |
| 🌐 | github.com | https://github.com/Tencent/LoopForge | Tencent LoopForge |
| 🌐 | github.com | https://github.com/Ebony-Vinyl/dsh-our-free-model | DSH Free Model Plugin |
| 🌐 | HN | https://news.ycombinator.com/item?id=50721462 | Cerium HN thread |
| 🌐 | Releasebot | https://releasebot.io/updates/anthropic/claude-code | CC changelog tracker |
| 🌐 | techjacksolutions | https://techjacksolutions.com/ai/agentic-ai/secure/agent-supply-chain-security/ | Supply chain security |
| 🌐 | arXiv | https://arxiv.org/pdf/2609.07360 | Harness config exposures paper |
| 🌐 | ustechautomations | https://ustechautomations.com/resources/blog/github-copilot-evals-explained-what-it-changes | Copilot Evals |
| 🌐 | tech.hub.ms | https://tech.hub.ms/github-copilot/roundups/weekly-github-copilot-roundup-2026-11-23 | Copilot weekly |
| 🌐 | josedacruz.com | https://www.josedacruz.com/2026/11/11/github-weekly-ai-agent-tools-trending-right-now-november-2-november-8-2026/ | GitHub trending weekly |
| 🌐 | DaniePerezier | https://github.com/DaniePerezier/Agent-Harnesses/releases/tag/digest-2026-11-29 | Star movers Nov 29 |
| 🌐 | kongchang.com | https://kongchang.com/en/articles/claude-code-v2-1-334-update-search-auto-compact-and-a-batch-of-bug-fixes | CC v2.1.334 bilingual |
| 🌐 | freedom.tech | https://freedom.tech/posts/2026-11-28-openclaw-2026-12-1-beta-1/ | OpenClaw beta.1 |
| 🌐 | docs.openclaw.ai | https://docs.openclaw.ai/releases | OpenClaw official releases |
| 🌐 | digg.com | https://digg.com/ai/s65sufey | Grok Build multi-model |

**Web (Japan):**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🇯🇵 | Qiita/xdaily | https://qiita.com/xdaily/items/728ed748ab738b8aa9ac | Skills over MCP JP coverage, MCP mandatory Feb 2027 |
| 🇯🇵 | Qiita/kurogoma939 | https://qiita.com/kurogoma939/items/ca63b44a2bafab1fecbe | Harness Engineering 2026 year review |
| 🇯🇵 | Qiita/nohanaga | https://qiita.com/nohanaga/items/d32af11646d3cb755f19 | MS Ignite 2026 Foundry Copilot harness JP analysis |
| 🇯🇵 | Zenn/shintaroamaike | https://zenn.dev/shintaroamaike/articles/df3ecc0ddee047 | AutoHarness skill; rule auto-generation |
| 🇯🇵 | Zenn/kosk_t | https://zenn.dev/kosk_t/articles/claude-code-harness-audit-skill | harness-audit skill |
| 🇯🇵 | Zenn/takuyanagai0213 | https://zenn.dev/takuyanagai0213/articles/claude-code-100-skills-full-record | 100 skills grown record |
| 🇯🇵 | Zenn/yoshihiko555 | https://zenn.dev/yoshihiko555/articles/b2fd663ab14416 | 120% Claude Code harness guide |
| 🇯🇵 | Zenn/knowledgesense | https://zenn.dev/knowledgesense/articles/68128456fe7d28 | 3rd-gen self-improving harnesses |
| 🇯🇵 | note.com | https://note.com/natty_toucan386/n/n1d308d055ff3 | Skills over MCP beta JP coverage |
| 🇯🇵 | biton.co.jp | https://www.biton.co.jp/blog_86.html | Skills over MCP beginner explanation |

**Web (China):**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🇨🇳 | ai-club.cn | https://www.ai-club.cn/news-article/70099 | MCP+Skills合体; Agent autonomous loops |
| 🇨🇳 | 53ai.com | https://www.53ai.com/news/LargeLanguageModel/2026120158136.html | Cursor→Grok Build reaction; Grok product matrix |
| 🇨🇳 | sohu.com | https://m.sohu.com/a/1108773892_211762 | Grok Build mainstream CN coverage |
| 🇨🇳 | 80aj.com | https://www.80aj.com/2026/11/29/aiusage-017-agent-mcp-skill/ | AIUsage 0.17 MCP+Skill management |
| 🇨🇳 | github.com | https://github.com/yzfly/Awesome-MCP-ZH | CN MCP resource curation |
| 🇨🇳 | jishuzhan.net | https://jishuzhan.net/article/2086991808977846273 | Agent Plugins 1.0 spec analysis |
| 🇨🇳 | CSDN | https://blog.csdn.net/baiyanggudao/article/details/160131972 | 2026 Agent ecosystem map |
| 🇨🇳 | dsh-plugin.org | https://dsh-plugin.org/plugins/cleanpasteai/clean-paste-ai-mcp | DSH plugin registry |

---

## Stats Block

```
├─ 🟢 HN: 5 posts (Cerium, Mizan, Mash, Parley, AgentRun) │ ~30 combined pts
├─ 🌐 Web: ~50 pages │ 🇯🇵 10 │ 🇨🇳 8
└─ 🗣️ Top voices: HJSang (git-harness), csa7mdm (Mizan), NousResearch (Hermes), Agentic-System-Lab (Harness Relay) │ Zenn/kurogoma939, Zenn/shintaroamaike
```

---

## Out of Scope but Notable

- **Amazon Ergo** as open-weight foundation model (1.1T parameters, Dec 1): the model itself belongs to open-models-geopolitics, but its integration into AgentCore harness is covered here.
- **Google Jules shutdown** (Dec 31): notable as a major coding agent sunsetting — signals Google consolidating around Antigravity.
- **Microsoft Foundry Copilot harness billing start (Dec 1)**: crosses into enterprise orchestration platform territory (ai-software-factory) but the harness capabilities are within scope.
- **Devin valuation $48B** (Fortune, Nov 17): M&A/investment angle belongs to a broader AI industry briefing; the technical Devin Bots harness features are in scope.

---

## Data Gaps

- **DuckDuckGo HTML endpoint**: both JP and CN WebFetch calls returned CAPTCHA challenges; fell back to WebSearch with native-language queries — coverage is good but missed any results uniquely discoverable via DDG HTML scraping
- **Reddit, X/Twitter**: excluded per instructions; likely contain additional practitioner reactions to Grok Build rebrand and Skills over MCP
- **GitHub Trending Dec 1–2 live data**: not directly scraped; relied on Nov 29 weekly digest and josedacruz Nov 2–8 weekly
- **Zenn private articles**: zenn.dev/hrk_mrks/articles/3e48ddea3bfcd4 returned HTTP 403 (member-only)
- **Claude Duet updates**: no new Nov–Dec data found beyond Oct state; possibly behind waitlist/paywalled coverage
- **bluesky=OK** but no Bluesky-specific agent harness data gathered in this run
- **Estimated coverage:** ~82% — good on major releases and new harnesses; thin on community social signals and long-tail GitHub repos

---

## Key Quotes

> "MCP servers can now distribute Skills together with tools" (「MCP サーバーがツールと一緒に Skills を配布できるようになりました」) — Qiita/xdaily Nov 25 ([link](https://qiita.com/xdaily/items/728ed748ab738b8aa9ac))

> "SpaceX rewrote it from scratch. It's 3-10x faster and uses less memory." — Grok Build announcement via WinBuzzer ([link](https://winbuzzer.com/2026/12/01/cursor-becomes-grok-build-with-a-rebuilt-ai-coding-workspace-xcxwbn/))

> "MCP服务器现在可以自带Skills，Claude接入之后，需要时就能直接加载使用" ("MCP servers can now include Skills, which Claude can load directly when needed") — ai-club.cn ([link](https://www.ai-club.cn/news-article/70099))

> "管理工具的元工具正成为开発者新刚需" ("Meta-tools for managing AI tools are becoming a new developer necessity") — 80aj.com on AIUsage 0.17 ([link](https://www.80aj.com/2026/11/29/aiusage-017-agent-mcp-skill/))

> "Mizan cuts the fixed skill/prefix load from 1,200+ scanned skills at 50K+ tokens per turn to 6–11 active skills under 3K tokens — a roughly 94% reduction." — WPNews/Mizan Show HN ([link](https://wpnews.pro/news/show-hn-mizan-local-first-5-agent-control-plane-zero-dep-node-24-stdio-mcp))

> "積んだ指示を削る" ("Pruning accumulated instructions") — JP 2026 harness engineering Nov insight, Qiita/kurogoma939 ([link](https://qiita.com/kurogoma939/items/ca63b44a2bafab1fecbe))

> "observe-only rollout before enabling automatic approvals" — Anthropic Claude Ship recommendation ([link](https://aiagentstore.ai/ai-agent-news/topic/coding/2026-12-01))

> "再见了 Cursor，AI 创業的草莽时代结束了" ("Goodbye Cursor, the wild west era of AI startups is over") — 163.com CN reaction to Grok Build rebrand
