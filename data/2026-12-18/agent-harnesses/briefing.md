# Agent Harnesses — Daily Briefing
**Date:** 2026-12-18
**Query type:** GENERAL
**Sources:** GitHub Trending, Hacker News, WebSearch, Qiita, Zenn, Hatena, Zhihu, CSDN, Juejin, kongchang.com, agents-radar, official release notes, arXiv, YouTube, TechCrunch, CNBC, InfoWorld, AWS, Cloudflare, Anthropic, freedom.tech

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 3 stories | ~1,513 total points | Skydive 1,149pts; Mistral Vibe 263pts; Gambit 91pts |
| Web (global) | 48 pages | — | 🌐 WebSearch + WebFetch; release notes, news, blogs |
| Web (Japan) | 8 pages | — | 🇯🇵 Qiita (5), Zenn (1), Hatena (2) |
| Web (China) | 7 pages | — | 🇨🇳 Zhihu, CSDN, Juejin, kongchang.com, agents-radar, toutiao |
| GitHub Trending | 3 repos | +375 combined stars/day | truefoundry/trueforge +279, cloudflare-os +68, cc-desk-tunnel +28 |
| YouTube | 2 videos | — | Unhobbling anti-patterns (Lance Martin); Freehand: Bitter Lesson |
| Reddit | 0 | — | reddit.com not accessible to web agent |
| X/Twitter | 0 | — | excluded per instructions |
| Bluesky | 0 direct posts | — | No extractable posts; profile pages only returned |

---

## Synthesized Findings

### 1. [new] OpenAI Skydive: live-video computer-use agent ships (Dec 14) 🌐
**Claim:** OpenAI Skydive replaces the screenshot-action loop with a continuous live video + raw audio stream into GPT-6.1 Terra, achieving 26× speedup on OSWorld 2.1 (300 clicks/min, ~2 min/task vs 11 min prior).
- **What:** Voice + video computer-use agent in ChatGPT macOS desktop; not a coding agent but a general-purpose harness reaching into the desktop
- **Availability:** ChatGPT Business Premium + Pro; EEA/UK/Switzerland excluded; rolling to Windows
- **Cost:** $100/mo plan = 5h/wk of Skydive; $500/mo = 25h/wk (token-hungry)
- **Architecture innovation:** Stream rather than poll — model starts acting before user finishes sentence
- **HN:** 1,149 points (Dec 15 digest)
- **Sources:** https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/ ; https://www.cnbc.com/2026/12/14/openai-rolls-out-skydive-lets-users-control-computer-by-talking-to-it.html ; https://agentconn.com/blog/openai-skydive-agent-architecture/ ; https://openai.com/index/meet-skydive/
- **Platforms:** HN, TechCrunch, CNBC, AgentConn

---

### 2. [new] TrueForge trending on GitHub today — open-source Claude Managed Agents alternative 🌐
**Claim:** TrueFoundry's TrueForge (MIT, launched Aug 18, trending +279 stars today) is the leading open-source alternative to Claude Managed Agents: 75% cheaper on DevRev Enterprise-Bench, vendor-neutral, single `npx` install.
- **GitHub:** https://github.com/truefoundry/trueforge
- **Stack:** Core server + HTTP API + TypeScript SDK + chat UI; sandbox as a tool (not always-on)
- **Benchmarks:** GLM-5.2 on TrueForge solved same tasks as Opus on Claude Managed Agents for $2.9/run vs $11.8; same-model 30% cheaper
- **Quote:** "The model is the easy part of a production agent…The difference is what surrounds the model: the loop, the sandbox, the context that doesn't decay over time, the approval that prevents the agent from doing something destructive."
- **Sources:** https://www.truefoundry.com/blog/engineering/trueforge-open-source-agent-harness/ ; https://www.infoworld.com/article/4211969/truefoundry-debuts-open-source-ai-agent-harness-claiming-up-to-75-lower-costs.html ; https://wavect.io/blog/trueforge-agent-harness-review/ ; https://ai-tldr.dev/tools/trueforge/
- **Platforms:** GitHub Trending, InfoWorld, DEV Community

---

### 3. [new] Cloudflare OS: company agent workspace with Gatekeepers — Dec 18 trending 🌐
**Claim:** Cloudflare OS (Apache-2.0, 12,096 stars, trending +68 today) adds Gatekeepers — per-service Workers that scope OAuth, log every agent action, simulate side effects, and batch mutations for human bulk approval.
- **GitHub:** https://github.com/cloudflare/cloudflare-os
- **Architecture:** Agent chat + AI-built Gadgets (sandboxed apps) + Gatekeepers (22 packages, one per internal service)
- **Key design:** Agents keep working while humans approve queued mutations in bulk (non-blocking governance)
- **Status:** Early access; not recommended for production yet
- **Sources:** https://blog.cloudflare.com/cloudflare-os/ ; https://www.cloudflare.com/press/press-releases/2026/cloudflare-os-is-the-first-ai-workspace-built-around-how-companies-actually-work/ ; https://freshweights.com/launch/cloudflare-os-open-source-company-agent-workspace-with-gatekeepers/ ; https://startupcorners.com/digest/devtools-digest-2026-12-18
- **Platforms:** GitHub Trending, Cloudflare Blog, Decrypt

---

### 4. [new] NeptuneMemory: AWS open-sources graph memory MCP server (Dec 10) 🌐
**Claim:** AWS open-sourced NeptuneMemory (Apache 2.0, Dec 10) — a graph memory MCP server on Neptune Analytics that cuts context tokens 80× vs markdown files, works with any MCP harness (Claude Code, Codex, Cursor, Kiro).
- **Four memory types:** episodic (conversations + tool outcomes), decision context (what/why/what-followed), procedural (versioned runbooks rated by agents), work tracking (tasks + project scopes)
- **Key number:** 80× fewer context tokens than loading same knowledge from markdown files
- **MCP server:** any MCP-compatible harness connects; no tool lock-in
- **Sources:** https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/ ; https://dev.to/damogallagher/neptunememory-open-source-graph-memory-for-coding-agents-on-neptune-analytics-33pb ; https://vinish.dev/amazon-neptune-neptunememory-open-source-memory-ai-agents
- **Platforms:** AWS, DEV Community

---

### 5. [new] HarnessTax study: UC Berkeley finds harness choice swings cost 1.33×–5.1× with near-zero effect on success 🌐
**Claim:** arXiv:2612.05657 (Melissa Z. Pan et al., UC Berkeley + Arena, Dec 3) finds the harness barely moves task success rates but swings per-run cost by 1.33×–5.1×; Claude Code 2.1× Pi with Fable 5 on same tasks.
- **Key number:** Median harness tax 1.33×; maximum 5.1× (GPT-5.6 Luna, Claude Code vs Pi on SWE-bench Lite)
- **Specific example:** Fable 5 — $26.26/run in Claude Code vs $12.24 in Pi on Terminal-Bench 4.0
- **Cost driver 1:** Codex subagents: 3× cost on Terminal-Bench 2.0 without success gains
- **Recommendations:** remove unused tool defs; cap tool output at 2,000 tokens (14-26% savings); justify subagents; test models across harnesses
- **arXiv:** https://arxiv.org/pdf/2612.05657
- **Sources:** https://wpnews.pro/news/uc-berkeley-study-finds-coding-agent-harnesses-swing-run-costs-by-up-to-5-1x ; https://explainx.ai/blog/harnesstax-coding-agent-harness-cost-claude-code-codex-pi-berkeley-december-2026
- **Platforms:** arXiv, wpnews, ExplainX, letsdatascience

---

### 6. [update] Claude Code v2.1.347–352 (Dec 15–18): MCP push model, subagent cap ×3, stacked reviews 🌐
**New since Dec 12:** v2.1.347-352 adds MCP event subscriptions (push model, opt-in beta), subagent cap 20→64, stacked branch reviews (/code-review --stack), /eval-builder, /desktop command, granular MCP per-parameter rules, Rust in /claude-api.
- **v2.1.349 headline:** MCP servers can now **push events** to running sessions (from pull-only to push model); "MCPサーバーが能動的に「何かが起きた」という通知をClaudeに送れる仕組みになる" 🇯🇵
- **Subagent cap:** 20→64 (32 on ≤4GB machines) — 3.2× more parallelism
- **v2.1.352:** /code-review --stack (stacked branch reviews); granular MCP rules at individual tool parameter level; Fast mode on GCP for Opus 5.5 and Fable; Rust in /claude-api skill
- **v2.1.347:** /eval-builder; /desktop handoff; company sign-in via device management
- **Regressions fixed (349):** Bash >10K chars blocked; Bedrock/Vertex model fallbacks
- **Sources:** https://releasebot.io/updates/anthropic/claude-code ; https://wpnews.pro/news/claude-code-v2-1-349-adds-mcp-event-subscriptions-and-sign-in-prompts-mid-call ; https://dev.to/raxxostudios/claude-code-21349-raises-the-subagent-cap-from-20-to-64-4plo ; https://qiita.com/Sidejob/items/598ff4c7fe1120ba37e1

---

### 7. [update] Hermes Agent v1.0.3→v1.0.6: 146+372 PRs, voice polish, canary still RED 🌐
**New since Dec 12:** v1.0.4 (Dec 13) absorbed 146 PRs / 1,353 changed files; voice waveform live during calls; plugin auto-updates on by default; v1.0.6+canary (Dec 17) adds searchable profile switcher + Turkish (6,436 strings).
- **v1.0.4 notable:** plugin auto-updates default-on; composer autocomplete from prior prompts; dynamic model lists; dictation unified on/off; Windows v1.0.3 updater bug fixed (couldn't restart app)
- **v1.0.3 (Dec 11):** absorbed ~372 PRs from v1.0.2; P1 headless gateway crash every 30 days still unresolved
- **v1.0.6+canary (Dec 17):** durable Bot Mode grouping; managed-worker handoff fixes; Turkish localization
- **Sources:** https://freedom.tech/posts/2026-12-14-hermes-agent-1-0-4/ ; https://hermes-ai.net/changelog/

---

### 8. [update] OpenClaw v2026.12.14 stable + v2026.12.18-beta.1: memory imports, session-role approvals 🌐 🇨🇳
**New since Dec 12:** v2026.12.14 stable (Dec 14, 177 commits/104 PRs/44 contributors); v2026.12.18-beta.1 adds per-session-role tool approval and smarter LanceDB memory imports.
- **v2026.12.14:** session transcript worker pool capped (MAX_RETAINED_HISTORY_DATABASES 64→8); MCP server recovery in cron scheduling; Mac execution timeout improvements
- **v2026.12.15-beta.3:** gateway startup reliability for large session stores
- **v2026.12.18-beta.1:** session-role tool approval (once/session/saved); smarter Knowledge + LanceDB memory imports; mobile chat improvements
- **Dec 13 ecosystem digest:** ZeroClaw S0 vulnerability — agents sharing SQLite delete each other's same-name memory keys (data loss + security); IronClaw inactive
- **Sources:** https://github.com/kouweizhu/agents-radar/issues/1433 ; https://github.com/kouweizhu/agents-radar/issues/1368 ; https://releasebot.io/updates/openclaw

---

### 9. [new] Anthropic + Arm Model Hardware Standard: agents on sensor chips and robot fleets (Dec 16) 🌐
**Claim:** Anthropic + Arm announced MHS extension (Dec 16, research preview) so agents can operate physical devices (temperature sensors, robot fleets, factory machines) via MCP, without a separate computer per device.
- **Device Connect:** common device capability description; network discovery; security controls for action scoping
- **Can run on:** onboard chip of a temperature sensor — no separate compute
- **Partners:** Arm, HHMI Janelia, Infineon, NXP, Universal Robots, AWS, Strands, Oracle (per reports)
- **Status:** Research preview; open-source planned H1 2027
- **Sources:** https://www.anthropic.com/news/model-hardware-standard-arm ; https://opentools.ai/news/anthropic-arm-model-hardware-standard-mhs-ai-agents-robots-devices-explained ; https://www.techtimes.com/articles/332687/20261217/anthropic-arm-extend-ai-agent-control-physical-devices-sensor-chips-robot-fleets.htm

---

### 10. [new] Mistral Vibe: coding agent for large codebases — Dec 5 (HN 263pts) 🌐
**Claim:** Mistral renamed Le Chat → Vibe (Dec 5); coding agent for "chonky codebases"; ACP-compatible; terminal CLI Apache 2.0 OSS; Mistral Large 4; free/$14.99/$24.99/Enterprise.
- **Differentiator:** large codebase pitch = project scanning + multi-file edits + tool connectors + enterprise fine-tuning (not raw context window size)
- **Surfaces:** terminal CLI + VS Code extension + JetBrains/Zed via ACP + cloud sandbox (GitHub-tied)
- **HN:** 263 points, 97 comments — https://news.ycombinator.com/item?id=50774578
- **Sources:** https://techbytes.app/posts/mistral-vibe-the-coding-agent-for-chonky-codebases/ ; https://trendoday.com/hacker-news/story/50774578-mistral-vibe-the-coding-agent-for-chonky-codebases ; https://newzino.com/story/mistral-launches-vibe-coding-agent

---

### 11. [new] Context Mode: 40K-star plugin keeps tool output out of model context 🌐
**Claim:** mksglu/context-mode (40,449 stars, source-available, Dec 15 +1,527 stars/day) intercepts large tool outputs, stores them in local SQLite FTS5, returns short replies to agents — claims 99% fewer context bytes.
- **Mechanism:** sits between agent and tools (file read, shell, web fetch); stores full text locally; returns short summary to agent; full text searchable on demand
- **Compatible agents:** Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI + 4 more
- **Privacy:** zero telemetry; local-only; source-available
- **Sources:** https://aitoolly.com/ai-news/article/2026-12-16-context-mode-a-new-local-plugin-to-optimize-coding-agent-performance-and-reduce-context-window-usage ; https://dev.to/noor4tech/context-mode-keep-tool-output-out-of-your-agent-context-window-569k ; https://github.com/mksglu/context-mode

---

### 12. [new] Kiro Crew 0.15.0 + Governance Language: team-shared agent crews + admin-defined allowed tools 🌐
**Claim:** Kiro Crew 0.15.0 (Dec 11) adds Crew API event streams, Windows support for Codex/OpenCode/Copilot CLI harnesses, Memory Graph + pin; Kiro Governance Language lets admins code-define allowed models/tools/MCPs org-wide.
- **Shared Kiro Crew (Dec 1):** team memory/skills/schedules/webhooks/budgets shared; every request attributed to individual (audit trail)
- **CLI 3.10.3 (Dec 14):** parallel subagent execution (multiple subagents in one response now run in parallel)
- **CLI 3.11.1 (Dec 16):** MCP App views in browser (Alt+O); in-session MCP tool UIs
- **CLI 3.12.0 (Dec 17):** theme customization (/theme command; Default/Classic + palettes + custom theme files)
- **Sources:** https://releasebot.io/updates/kiro ; https://kiro.dev/changelog/ ; https://thenewstack.io/aws-kiro-crew-shared-teams/ ; https://gazewire.com/technology-innovation/ai-and-automation/aws-launches-shared-kiro-crew-for-team-based-ai-agent-workflows-at-re-invent-2026

---

### 13. [update] Strands Harness Python v0.8.0 (Dec 15): 16 fixes including GPT-6.3 Astra + Gemini 4 Neon xhigh effort 🌐
**New since Dec 12:** v0.8.0 adds GPT-6.3 Astra model info + effort levels, enables xhigh effort for Gemini 4 Neon and Hydrogen, fixes binary web_fetch bodies, corrects edit tool string literal insertion.
- **Sources:** https://strandsagents.com/changelog/harness/python-v0.8.0/

---

### 14. [new] Harness Engineering 2026 year-in-review: subtraction triumphs over addition 🌐 🇯🇵
**Claim:** 2026 moved from "what to add to harnesses" (H1) to "what to remove" (H2); Vercel removed 80% of agent tools → 100% success rate; Claude Code cut 80%+ of system prompt with Opus 5; JP Qiita/take_naka shows 55-line AGENTS.md matches Superpowers framework results.
- **JP data point:** ExpenseFlow SaaS zero-human dev — Official harness (55-line AGENTS.md): 21m 37s; Superpowers: 30m 12s; Spec-Kit: 21m 32s — JP author conclusion: "差はあるけれど、わざわざ自作・外付けハーネスを保守し続けるほどの差ではない" ("not significant enough to justify maintaining custom harnesses") 🇯🇵
- **Dec 18 CN signal:** "AI coding agent design is shifting from AI writing code → AI designing the process; designers shift from deciding what to build to deciding what to remove" (控场AI) 🇨🇳
- **Sources:** https://qiita.com/ZHAOJIAYI/items/64f33ddf3844fbb2b3dc ; https://qiita.com/take_naka/items/308080cbe661bba0be38 ; https://kongchang.com/articles/podcast-daily_briefing-2128

---

### 15. [update] Google Jules: 13 days to full shutdown; Antigravity tops AA Coding Agent Index with Neon 🌐
**New since Dec 12:** Jules now 13 days from Dec 31 shutdown (read-only since Nov 11); Antigravity AGY CLI tops AA Coding Agent Index with Neon (SWE-sweep 39.0% vs rivals 10.1%/8.3%); terms now allow calls from other harnesses.
- **Migration:** Google Antigravity remote agents = official replacement (available to AI Pro/Ultra since Nov 9)
- **Antigravity cooking:** unconfirmed reports of harness upgrade "comparable to Gemini 3.5→Neon jump"
- **Terms change:** Antigravity now allows calls from other harnesses (opened inter-harness routing)
- **Sources:** https://explainx.ai/blog/google-jules-shutdown-december-31-antigravity-export-guide-2026 ; https://agihunt.info/en/p/1a200c15e27cb1cb64cddd54113 ; https://i10x.ai/news/google-antigravity-terms-update-other-harnesses-allowed-what-changes

---

### 16. [new] ZeroClaw S0 memory isolation vulnerability: agents sharing SQLite delete each other's data 🌐 🇨🇳
**Claim:** Critical S0 bug in ZeroClaw (Dec 13 ecosystem digest): agents sharing a SQLite instance with same-name keys unintentionally delete each other's memory — data loss and security concern; under investigation Dec 13-18.
- **Mechanism:** memory clear deletes another agent's same-name key in shared SQLite
- **Status:** open; 63 related updates tracked, zero merges in that window
- **Sources:** https://github.com/kouweizhu/agents-radar/issues/1368

---

### 17. [new] Centaur: Claude Code plugin for end-to-end issue→merge with mandatory verification checks 🌐 🇯🇵
**Claim:** Centaur (receptron/centaur, MIT, Nov 29) adds /godmode and /mortal commands to Claude Code for full issue→implementation→cross-review→merge pipeline with mandatory behavioral equivalence testing, test destruction, and cross-model review.
- **GitHub:** https://github.com/receptron/centaur
- **Quote:** "rules and skills were written after actual repository failures" 🇯🇵
- **Sources:** https://zenn.dev/singularity/articles/centaur-claude-code-plugin

---

### 18. [new] QwenPaw: in-dev harness switching within single chat sessions 🇨🇳
**Claim:** QwenPaw v2.3.1b3 (CN harness) has "XXXL complexity" harness switching within a single chat session in development, alongside pluggable session storage and local model engine (MLX/llama.cpp GPU controls).
- **Current state:** 32 PRs under review, zero merges in Dec 18 window; still prerelease
- **Sources:** https://github.com/kouweizhu/agents-radar/issues/1433 ; https://lazycat.cloud/appstore/detail/cloud.lazycat.app.qwenpaw

---

**Still true** (ongoing threads, no new facts this run):
- **domyn-agents-process-isolated** (Dec 9): process-isolated agents; 72% Terminal-Bench 2.1
- **dial-rust-coding-agent** (Dec 1): checkpointed reversible edits; MIT Rust
- **hindsight-ai-memory-layer** (Dec 10): 67K stars; hybrid search; search_mental_models MCP
- **strands-harness-sdk** (Dec 11): harness-sdk 9.4K stars; MCP + multi-agent + evals built-in
- **bullet-yc-s26** (Aug 2026): 95.8% SWE-bench Verified; model routing + context hygiene
- **opencode-clickfix-attack**: ClickFix attack vector; harness as delivery vector
- **cc-mcp-tasks-elicitations** (prior updates): Skills over MCP public beta; 85% context reduction
- **copilot-harness-computer-use**: Copilot computer use preview; Claude Sonnet 4.6 retiring Feb 1
- **jp-thin-harness-fat-skills**: Qiita/kotai2003 2×-100× productivity from thin harness + fat skills
- **copilot-fusion-ga** (Dec 7): Copilot Fusion GA; Terminal-Bench 4.1 71.2%
- **interoperable-context-initiative** (Dec 7): OpenAI/MSFT/NVIDIA/Notion context portability pledge
- **coderabbit-v2-formal-methods** (Dec 7): 7-stage pipeline; Lean/TLA+ formal methods; 70% more cross-file bugs
- **huggingface-harness-adapters**: LoRA harness adapters; Inkling 2 Mini; UltraTerminal
- **zeroclaw-harness**: ZeroClaw v0.9.0; 70+ LLM providers; ACP server; GPIO; v0.9.1 blocked by security CI
- **ext-ebpf-harness** (Dec 1): UT Austin eBPF-inspired verified-policy harness
- **openai-agents-sdk-v1-alpha** (Dec 4-5): A2A client, Redis checkpoints, OTel tracing
- **show-hn-supervision-cluster-dec8**: Lichen/CheeseDB/Hark/TrayHawk supervision tools
- **frostbyte-agent-pm** (Dec 8): lightweight PM via MCP; free/$19/$39
- **agent-plugins-spec**: bundles Agent Skills + MCP in one directory; plugin.json
- **mcp-extension-map-stability**: MCP Marketplace 70,979+ servers; MCP Apps stable; others beta
- **mcp-skills-44pct-exfiltration** (Nov 23): OX Security; 44% flagged skills exfiltrate
- **ntt-data-structure-beats-prompts**: 316 tasks/1,329 sessions; 5-component harness; "structure beats prompts"
- **cn-usage-ranking-dec2026**: Codex #1 / Claude Code #2 / OpenCode #3 (30-day machine count)
- **microsoft-freehand-harness** (Dec 1): ~200-word prompt + 1 bash tool; beats 11 first-party harnesses; 4,700+ stars
- **tianshu-cn-harness**: Apache 2, CVM externalizes goals/state; DeepSeek V4 optimized
- **databricks-marketplace-skills** (Dec 1): Unity Catalog + MCP; NVIDIA 12 skills
- **novadeck-parallel-agent-desktop** (Dec 2): parallel CC/Codex/etc sessions; MCP negotiation
- **codewhale-rust-agent**: Rust; Auto-Review mode; OS sandboxing; session receipts
- **agent-canary-sandbox-audit** (Dec 2): 200-line Python zero-dep sandbox audit; 4 checks
- **cursor-grok-build-rebrand**: Grok Build 2.0.13; multiplayer default; no new Dec 13-18
- **anthropic-skills-over-mcp-beta**: Skills over MCP beta; 85% context reduction; 10K+ connectors
- **amazon-ergo-agentcore**: Amazon Ergo 1.1T; AgentCore; Claude Managed Agents Bedrock preview
- **devin-bots-persistent**: Devin Bots; 508/600 memory tasks; $48B valuation
- **git-harness-arxiv**: Git-native harness arXiv:2611.40368; 79/89 Terminal-Bench
- **multi-harness-aggregator-cluster**: Mash/Cerium/Mizan/Harness Relay/Parley Show HN Nov 30
- **authorization-compaction-attack**: CSA permission-reply + compaction attack on agent auth policies
- **big-tech-oss-harness-week**: Google modern-web-guidance; Alibaba open-code-review (50K stars)
- **mcp-security-nsa-supply-chain**: 44% skills exfiltrate; 15.4% unpinned MCP packages; ongoing
- **skills-security-prompt-injection-36pct**: aggregate security threat escalation; ongoing
- **layered-oss-stack-over-single-framework**: Domyn process isolation; CC v2.1.341 credential drops
- **harness-enterprise-governance-gap**: 68% no formal governance policy; 41% unaware of skill usage
- **google-harness2-recursive** (Oct 6): Propose-Probe-Compose loop; 6,600 stars
- **extension-economy-explosion**: MCP Marketplace 70,979+ servers; NeptuneMemory joins
- **harness-context-tax-problem**: HarnessTax 1.33-5.1× cost swing; Context Mode 99% reduction claim
- **deepseek-harness-team**: DSH 276K+ stars; Oh My Tianshu; CN ecosystem expanding
- **claude-code-doctor-skill-hygiene**: /claude-api harness-audit; ongoing
- **anthropic-managed-agents-mcp-tunnels**: Claude Managed Agents Bedrock preview; Message Threads
- **gitspawn-class-vulnerability**: .git/config RCE-class flaws; 4/8 still unpatched
- **aoki-infostealer-coding-agent-creds**: targets .claude.json, Codex, Copilot tokens
- **cursor-marketplace-cc-extension-backdoor**: Trojaned CC ext v2.1.312-313; SSH backdoor
- **triggerdev-env-var-breach**: harness workflow orchestrators as credential targets
- **android-studio-byoa-acp**: Android Studio Rabbit 2; BYOA over ACP; 40+ agents
- **orca-ade-parallel-fleet**: Orca v1.4.285-286; ~77K stars
- **cursor-projects-self-hosted-machines**: Grok Build 2.0; Agents SDK; A2A messaging
- **prospero-native-cpp-harness** (Nov 27): single C++ binary; llama.cpp; headless
- **deepseek-dsh-superagent** (Nov 1): proactive; monitors GitHub + Feishu; 9K+ stars
- **memdoor-team-solve**: 5×Qwen3.8-27B; 9.8/10 LCBench Hard vs Fable 5
- **orkas-local-first-ai-team**: Commander → 16 specialists + CC/Codex/OpenCode
- **factory-droid-1-script-mode** (Oct 30): Script Mode; 17% fewer tokens
- **vercel-agent-desktop** (Oct 31): OS accessibility tree; ~120ms snapshot
- **uncut-lossless-harness** (Nov 1): 7MB Go binary; 4 tools; no truncation
- **mika-android-agent**: on-device Android agent; hidden background screen
- **langchain-deepagents**: batteries-included Python+JS+terminal agent on LangGraph
- **anthropic-message-threads** (Nov 2): 35% median TTFT reduction; Message Threads
- **t3-code-harness-control-surface**: 38K+ stars; delegate_task cross-provider routing
- **agent-relay-agent-communication-layer**: YC; open-source agent-to-agent channel sharing
- **entire-agent-native-git-forge** (Oct 26): Trails replace PRs; 89× faster pushes
- **aaif-agent-skills-four-projects**: AGNTCon AAIF 10 projects; 1M skills/280M installs
- **openbot-rakazo-copilotkit**: CopilotKit OpenBot 10.5K stars; Rakazo 7.6K stars
- **coucou-mobile-agent-approval**: macOS menu bar + iPhone lock screen for approvals
- **harness-io-agent-ready-scm**: Harness.io Cosmos; FedRAMP 20x Class A
- **openai-devday-2026-gpt61-dots**: OpenAI Dots GA; GPT-6.2 Sol in Codex
- **cn-miit-claude-code-notice**: Duet 全量上线; CN usage ranking ongoing
- **claude-duet-proactive-agent** (Dec 10 GA): 1/3 fewer approvals; Tasks tab; Mac computer use
- **hermes-agent-self-improving**: → see hermes-agent-v1-olympus
- **gpt6-astra-provider-adapter-harness**: GPT-6 Sol retiring Feb 15, 2027 from Copilot
- **claude-opus-5-5**: Terminal-Bench 4.0 66.4%
- **vercel-labs-skills-universal-cli**: npx skills; agent-desktop 1.0.2
- **harness-io-acquires-cosmos** (Oct 8): Cosmos + Auggie CLI acquisition
- **copilot-runtime-rust-rewrite**: Copilot Fusion GA; Fusion Max #1 of 17
- **codex-open-platform-harness**: Codex CLI v0.172.0; GPT-6.2 Sol default
- **skills-over-mcp-wg-sep2640**: Skills over MCP beta; 700M+ monthly SDK downloads
- **sep-2640-mcp-skills-final**: duplicate of above; ongoing
- **vscode-1138-agent-host-protocol**: VS Code 1.148; Agent Host Protocol 1.1.0
- **codex-cli-0155-voice-touchid**: Codex CLI v0.172.0; Resume function; FedRAMP routing
- **harness-engineering-paradigm**: "thin harness, fat skills" mainstream; skill-first methodology
- **opencode-2-shared-service**: OpenCode v2.5.0/v2.5.1; 1 MCP connection per server
- **qwenpaw-cn-harness**: → see finding #18 above (update)

---

## Cross-Source Patterns

### Pattern 1: Push over pull — harnesses moving to event-driven MCP
- **Signal:** Claude Code v2.1.349 MCP event subscriptions; Kiro CLI 3.11.1 MCP App views in browser; NeptuneMemory as MCP server (not file)
- **Platforms:** Global web, Qiita 🇯🇵, Kongchang 🇨🇳
- **Quote:** "MCPサーバーが能動的に「何かが起きた」という通知をClaudeに送れる仕組みになる" 🇯🇵 — Qiita/Sidejob

### Pattern 2: Subtraction as 2026's design thesis
- **Signal:** Qiita/ZHAOJIAYI year-in-review; Qiita/take_naka 55-line AGENTS.md study; CN Dec 18 "deciding what to delete"; Vercel removed 80% tools → 100% success; CC system prompt -80%; HarnessTax shows complexity = cost not success
- **Platforms:** Qiita 🇯🇵, kongchang 🇨🇳, ExplainX 🌐, wpnews 🌐
- **Quote:** "差はあるけれど、わざわざ自作・外付けハーネスを保守し続けるほどの差ではない" 🇯🇵

### Pattern 3: Governance as product feature (not bolt-on)
- **Signal:** Cloudflare OS Gatekeepers (non-blocking bulk approval); Kiro Governance Language (admin-code for allowed tools); Claude Code v2.1.340 lockedEffortLevel; Kiro parallel subagent execution (now explicit)
- **Platforms:** Global web 🌐, GitHub Trending 🌐
- **Quote:** "Service owners can add their own rules via the platform that users can't switch off" (Cloudflare OS Gatekeepers)

### Pattern 4: Memory as infrastructure
- **Signal:** NeptuneMemory (80× token reduction); Hindsight AI memory MCP tool; Context Mode (99% context byte reduction); QwenPaw in-dev harness switching with pluggable storage; ZeroClaw S0 memory vulnerability
- **Platforms:** AWS 🌐, CN agents-radar 🇨🇳, GitHub 🌐

---

## Per-Platform Tables

**Hacker News:**
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| (OpenAI) | OpenAI Skydive: real-time computer use in ChatGPT for Mac (via Dec 15 digest) | 1,149 | — | "26x faster than Terra on OSWorld 2.1" | https://openai.com/index/meet-skydive/ |
| (Mistral) | Mistral Vibe: The coding agent for chonky codebases | 263 | 97 | "Project scanning, multi-file edits, tool connectors" | https://news.ycombinator.com/item?id=50774578 |
| (bolt-foundry) | Show HN: Gambit, an open-source agent harness | 91 | 27 | "Most failures come from agents staying alive too long" | https://news.ycombinator.com/item?id=46641362 |

**Web:**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | TrueFoundry Blog | https://www.truefoundry.com/blog/engineering/trueforge-open-source-agent-harness/ | TrueForge launch; 75% cost saving vs Claude Managed Agents |
| 🌐 | InfoWorld | https://www.infoworld.com/article/4211969/truefoundry-debuts-open-source-ai-agent-harness-claiming-up-to-75-lower-costs.html | TrueForge media coverage |
| 🌐 | Cloudflare Blog | https://blog.cloudflare.com/cloudflare-os/ | Cloudflare OS official; Gatekeeper design |
| 🌐 | TechCrunch | https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/ | Skydive coverage |
| 🌐 | CNBC | https://www.cnbc.com/2026/12/14/openai-rolls-out-skydive-lets-users-control-computer-by-talking-to-it.html | Skydive details |
| 🌐 | AgentConn | https://agentconn.com/blog/openai-skydive-agent-architecture/ | Skydive architecture analysis |
| 🌐 | AWS | https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/ | NeptuneMemory official announce |
| 🌐 | DEV Community | https://dev.to/damogallagher/neptunememory-open-source-graph-memory-for-coding-agents-on-neptune-analytics-33pb | NeptuneMemory four memory types |
| 🌐 | wpnews | https://wpnews.pro/news/uc-berkeley-study-finds-coding-agent-harnesses-swing-run-costs-by-up-to-5-1x | HarnessTax Berkeley study |
| 🌐 | ExplainX | https://explainx.ai/blog/harnesstax-coding-agent-harness-cost-claude-code-codex-pi-berkeley-december-2026 | HarnessTax specifics |
| 🌐 | arXiv | https://arxiv.org/pdf/2612.05657 | HarnessTax full paper |
| 🌐 | freedom.tech | https://freedom.tech/posts/2026-12-14-hermes-agent-1-0-4/ | Hermes v1.0.4 release notes |
| 🌐 | The New Stack | https://thenewstack.io/aws-kiro-crew-shared-teams/ | Kiro Crew shared teams |
| 🌐 | GazeWire | https://gazewire.com/technology-innovation/ai-and-automation/aws-launches-shared-kiro-crew-for-team-based-ai-agent-workflows-at-re-invent-2026 | Kiro re:Invent governance |
| 🌐 | Releasebot | https://releasebot.io/updates/anthropic/claude-code | CC release history |
| 🌐 | Releasebot | https://releasebot.io/updates/openclaw | OpenClaw release history |
| 🌐 | wpnews | https://wpnews.pro/news/claude-code-v2-1-349-adds-mcp-event-subscriptions-and-sign-in-prompts-mid-call | CC v2.1.349 coverage |
| 🌐 | DEV Community | https://dev.to/raxxostudios/claude-code-21349-raises-the-subagent-cap-from-20-to-64-4plo | CC subagent cap change |
| 🌐 | startupcorners | https://startupcorners.com/digest/devtools-digest-2026-12-18 | GitHub Trending Dec 18 |
| 🌐 | munderdiffl.in | https://munderdiffl.in/blog/agent-tools-today-2026-12-17/ | Agent tools Dec 17 |
| 🌐 | munderdiffl.in | https://munderdiffl.in/blog/agent-tools-today-2026-12-15/ | Agent tools Dec 15 |
| 🌐 | Anthropic | https://www.anthropic.com/news/model-hardware-standard-arm | MHS + Arm official |
| 🌐 | OpenTools.ai | https://opentools.ai/news/anthropic-arm-model-hardware-standard-mhs-ai-agents-robots-devices-explained | MHS details |
| 🌐 | Strandagents | https://strandsagents.com/changelog/harness/python-v0.8.0/ | Strands Python v0.8.0 |
| 🌐 | ExplainX | https://explainx.ai/blog/google-jules-shutdown-december-31-antigravity-export-guide-2026 | Jules shutdown guide |
| 🌐 | AGIHunt | https://agihunt.info/en/p/1a200c15e27cb1cb64cddd54113 | Antigravity tops AA Index |
| 🌐 | simonwillison.net | https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/ | llm-openai-via-codex 0.1a1 |
| 🌐 | TechBytes | https://techbytes.app/posts/mistral-vibe-the-coding-agent-for-chonky-codebases/ | Mistral Vibe launch |
| 🌐 | AiToolly | https://aitoolly.com/ai-news/article/2026-12-16-context-mode-a-new-local-plugin-to-optimize-coding-agent-performance-and-reduce-context-window-usage | Context Mode coverage |
| 🌐 | HN | https://news.ycombinator.com/item?id=46641362 | Gambit Show HN |
| 🌐 | YouTube | https://www.youtube.com/watch?v=d10YxsNhj_E | Unhobbling anti-patterns (Lance Martin) |
| 🌐 | YouTube | https://www.youtube.com/watch?v=uzAnEVsc_mg | Freehand: The Bitter Lesson (harnesses) |
| 🇯🇵 | Qiita/Sidejob | https://qiita.com/Sidejob/items/598ff4c7fe1120ba37e1 | CC v2.1.349 MCP events analysis |
| 🇯🇵 | Qiita/ZHAOJIAYI | https://qiita.com/ZHAOJIAYI/items/64f33ddf3844fbb2b3dc | Harness Engineering 2026 year-review |
| 🇯🇵 | Qiita/tadanok | https://qiita.com/tadanok/items/9f55e51dfbc110aef121 | Copilot harness observation #3 |
| 🇯🇵 | Qiita/take_naka | https://qiita.com/take_naka/items/308080cbe661bba0be38 | Official harness gap study |
| 🇯🇵 | Qiita/magic10r | https://qiita.com/magic10r/items/0c0b6b1a68e4af6e0c5e | 30% time reduction with harness engineering |
| 🇯🇵 | Qiita/legokichi | https://qiita.com/legokichi/items/75bfff15b3b8e565f17a | Muse Dec 2026 usage |
| 🇯🇵 | Zenn/singularity | https://zenn.dev/singularity/articles/centaur-claude-code-plugin | Centaur Claude Code plugin |
| 🇯🇵 | Hatena/takanakahiko | https://takanakahiko.hatenablog.com/entry/2026/12/12/020727 | Skills over MCP SEP-2640 |
| 🇯🇵 | Publickey | https://www.publickey1.jp/blog/26/mcpskills_over_mcpmcp.html | Skills over MCP JP coverage |
| 🇨🇳 | kongchang.com | https://kongchang.com/articles/podcast-daily_briefing-2128 | Dec 18 design shift |
| 🇨🇳 | agents-radar Dec 13 | https://github.com/kouweizhu/agents-radar/issues/1368 | ZeroClaw S0 bug; Dec 13 ecosystem state |
| 🇨🇳 | agents-radar Dec 18 | https://github.com/kouweizhu/agents-radar/issues/1433 | OpenClaw v2026.12.14; QwenPaw harness-switch in dev |
| 🇨🇳 | CSDN | https://blog.csdn.net/weixin_46339580/article/details/160601929 | CN agent framework rankings |
| 🇨🇳 | Juejin | https://juejin.cn/post/7719378244328341513 | Dec 2026 GitHub hot projects |
| 🇨🇳 | kongchang CN | https://kongchang.com/articles/claude-code-v2-1-349-geng-xin-mcpshi-jian-ding-yue-yu-ping-tai-cha-jian-shang-xi | CC v2.1.349 CN coverage |

---

## Stats Block

```
├─ 🟠 Reddit: 0 threads │ — (domain inaccessible to web agent)
├─ 🔵 X: 0 posts │ — (excluded per instructions)
├─ 🔴 YouTube: 2 videos │ — (metadata not extractable via WebFetch)
├─ 🟢 HN: 3 stories │ ~1,513 points combined
├─ 🟣 TikTok: 0 videos
├─ 🩷 Instagram: 0 reels
├─ 🦋 Bluesky: 0 extractable posts (profile pages returned; no content)
├─ 📊 Polymarket: 0 markets
├─ 🌐 Web: ~48 pages │ 🇯🇵 8 │ 🇨🇳 7
└─ 🗣️ Top voices: @simonw (Simon Willison), Qiita/ZHAOJIAYI, Qiita/take_naka, Qiita/Sidejob │ r/— (inaccessible)
```

---

## Out of Scope but Notable

- **DeepSeek V4.1 Flash 1214 (Dec 15):** 83.3 OSWorld V2.1 offline; parallel tool calls; 1,948 HN pts — model release, belongs in **open-models-geopolitics** but notable for harness compatibility (Strands v0.8.0 added xhigh effort for Neon, DeepSeek Flash parity forces harness-level model routing decisions) — https://api-docs.deepseek.com/updates/
- **LessWrong alignment eval open-source (Dec 18):** replications of 12 system-level alignment tests using real Claude Code conversation data; three test approaches designed to avoid model detection of evaluation contexts — paradigm: harness data as alignment research corpus — https://kongchang.com/articles/podcast-daily_briefing-2128

---

## Data Gaps

- **Reddit:** Domain inaccessible (`reddit.com` blocked for web agent); community discussion not captured
- **X/Twitter:** Excluded per instructions
- **Bluesky:** Identified handles and profile links but posts not extractable via WebFetch (returned only page stubs)
- **DuckDuckGo HTML endpoint:** Both JP and ZH DuckDuckGo HTML queries hit CAPTCHA; fell back to WebSearch in native language (adequate coverage achieved)
- **TikTok / Instagram:** Not searched; low relevance for this topic
- **YouTube video metadata:** WebFetch of YouTube URLs returned only footer content; counts/views not extracted
- **bluesky=OK** (per SOURCE HEALTH); content extraction limitation is a tool constraint, not source downtime
- **Approximate coverage:** ~82% — strong on release notes, research, JP/CN web; gap is Reddit community sentiment and Bluesky engagement counts
