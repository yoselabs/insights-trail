[//]: # (prior-slugs: nvidia-jensen-spy-scandal · crowdstrike-ai-security-consolidation · mcp-supply-chain-scale · open-weight-geopolitics · vertical-ai-revenue-acceleration · software-factory-democratization · ai-attributed-layoff-wave-2026 · gpt-62-astra-high-self-improvement-threshold · anthropic-formal-verification-claude · exploit-agent-autonomous-patch-to-exploit · ai-ma-vertical-workflow-control · agent-governance-wave-q3 · ide-agent-fleet-pivot · llm-self-weight-rewriting · world-model-race · neo4j-context-engine-enterprise-ontology · memory-os-wars · loop-transformer-commercial-wave · weight-space-programming · coevobench-rsi-early-plateau · motion-mamba-physical-humanoid · shirudo-ebpf-agent-runtime-defense · frostbite-ai-designed-cpu-architecture · openai-healthcare-agents-production · anthropic-enterprise-revenue-trajectory · mercor-agent-evaluation-enterprise · ai-systemic-financial-risk · enterprise-multimodel-procurement-shift · conditional-dlp-subexponential-ecdlp · aws-greenlight-formal-verification-agents · dbop-moe-weight-compilation)

# AI Engineering Digest — 2026-12-04

---

## What Changed

### `conditional-dlp-subexponential-ecdlp` UPDATE · since 2026-11-27

Dec 2 called the cryptopocalypse "debunked" (Anthropic's quantum PQC finding was impractical; Recht confirmed). Dec 4 brings the other shoe: a **classical** (non-quantum) attack on P-256. NSA issued an urgent advisory citing AI discoveries; Filippo Valsorda confirms "256-bit curves are likely broken or significantly weaker than we thought" (128→~64-bit security reduction); Mozilla engineers: "a substantial advance in classical cryptanalysis of at least one widely deployed public-key cryptosystem"; Bruce Schneier: "reliable source" confirmed P-256 broken; Chrome will distrust P-256 CA keys by **March 15, 2027**; NIST, Let's Encrypt, Mozilla all accelerating PQC timelines. Theory: AI reproduced a classical weakness NSA had known since 2015 — once LLMs can replicate a classified finding, the secret cannot be kept. NSA now flags all ECC except P-384/P-521; recommends X25519MLKEM768 hybrid TLS. HN: 435 pts (an.dywa.ng) + 469 pts (Chrome blog) + 251 pts (gotpqc.com) + 906 pts (Cloudflare PQC 2027).

**Since last:** Contradicts Dec 2 conclusion that only the quantum path was actionable. Classical P-256 weakness confirmed and driving infrastructure changes — Chrome hard deadline March 15 2027 is a production migration forcing function, not a research item.

→ [Filippo Valsorda Dec 4](https://words.filippo.io/nsa-advisory/) · [The Register Dec 4](https://www.theregister.com/security/2026/12/04/google-mozilla-kicking-out-p-256-in-wake-of-mystery-cryptographic-algo-weakness/5314707) · [Google Chrome PKI Dec 4](https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults)

Any service using P-256 TLS certificates has a hard external deadline: plan PQC or P-384/P-521 migration before March 15 2027 or face Chrome distrust; run `openssl s_client` against your endpoints this week to inventory exposure.

---

### `nvidia-jensen-spy-scandal` UPDATE · since 2026-11-10

Huang testified publicly at Senate Banking Committee Dec 3 (~3.5 hours) and admitted on record: "Regretfully, I do believe that computers are being smuggled with our chips in it" — reversing prior public denials. Sen. Warren: "You lied to the public, and you lied to your investors." Warren highlighted Nvidia's $25M donation to Trump's White House ballroom shortly before H200 China sales were authorized. Dec 4: Senate Banking Chairman Tim Scott signed off on bundling **all three** chip bills (AI Overwatch + Chip Security + MATCH Act) into FY2027 NDAA; Nvidia ended active lobbying against them. Commerce Secretary Lutnick to testify publicly Dec 17. NVDA -4% by Dec 4. Fleet Intelligence now mandatory for all non-US neoclouds (100K+ GPUs tracked); three new C-suite roles (CCO reports to Board + CEO, CSO, VP Global Intelligence/National Security).

**Since last:** Public chip-smuggling admission on record (Dec 3); NDAA Tim Scott clearance (Dec 4); lobbying reversal confirmed — legislative passage now probable for all three acts.

→ [CNBC Dec 3](https://www.cnbc.com/2026/12/03/nvidia-ceo-jensen-huang-testimony-live-updates.html) · [Bloomberg NDAA Dec 4](https://bloomberg.com/news/articles/2026-12-04/congress-moves-closer-to-adopting-tougher-china-ai-chip-curbs) · [CASRAI Fleet Intelligence](https://casrai.org/news/nvidia-overhauls-chip-export-control-compliance-fleet-intelligence-congress-2026)

Huang's on-record admission removes political ambiguity; with Nvidia no longer blocking and Tim Scott's sign-off, the AI Overwatch + Chip Security + MATCH Acts are the most likely-to-pass AI export controls since the BIS IFR. Begin compliance readiness audit for any overseas GPU deployment that touches Blackwell-class hardware.

---

### `open-weight-geopolitics` UPDATE · since 2026-10-07

Three events Dec 1-4 confirm Chinese domestic compute is now production-scale, plus a major open-weight release day. **(a) Qwen4-35B-A3B** (Alibaba, Dec 4, Apache 2.0): 35B total/3B active per token; 256 routed experts; Gated DeltaNet + Sparse Attention; native 1M context; multimodal (text/image/video); 84 T/s on M5 MacBook Pro (Simon Willison); HN 941 pts/223 comments — largest HN thread for any Chinese model on Dec 4; tops the 40B–150B open-weight tier on Artificial Analysis. **(b) MiniMax M4** (Dec 3, weights pending "within weeks"): 2.74T total/66B active; Ascend 950DT single-chip decoding 1,589 T/s = **3× Kimi K3.1 on Nvidia GB300 at only 13% compute and 50% HBM** — MSA2 sparse attention + MFlashKV async SSD offload; also runs on Alibaba T-Head Zhenwu M890; $0.80/$3.10 per 1M; self-reported #1 open-source on Agent Arena Index; Huawei-concept stocks +19-48%. **(c) China Telecom Xing4.1** (Nov 23/30, BF16 on HuggingFace): 285B/17B active; trained on 8,192 × Ascend 910C with MindSpore — first state-owned telecom at frontier scale on fully domestic stack. **(d) DeepSeek DeepInfer Ascend** (Dec 1, confirmed): 155T tokens/day in production; Ascend earns 37% of Nvidia per-card-hour revenue. GLM-5.4 (Loop Transformer) went live on Mistral EU cloud Dec 2 at day-zero ($1.40/$4.40 per 1M, EU regional). Raschka analysis (The Register Dec 4): Chinese open-weight gap to closed frontier ~6 months; on OpenCode, Chinese model share approaches 95%.

**Since last:** Qwen4-35B-A3B ships Apache 2.0 weights (Dec 4); MiniMax M4's Ascend 950DT 3× GB300 throughput at 13% compute is the first production chip-efficiency claim at this scale; China Telecom confirms frontier-scale training on domestic-only stack.

→ [TechNode Qwen4 Dec 4](https://technode.com/2026/12/04/alibaba-opens-qwen4-35b-a3b-with-multimodal-input-and-million-token-context/) · [VentureBeat MiniMax M4 Dec 3](https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come) · [AlphaSignal Xing4.1](https://alphasignal.ai/model/china-telecom-s-xing4-1-trains-a-285b-open-model-without-a-single-nvidia-chip)

Qwen4-35B-A3B at 84 T/s on consumer hardware with Apache 2.0 is the most practical open-weight release this cycle; MiniMax M4's Ascend throughput claim (if independently verified) would validate the CN domestic-compute stack at production scale — watch for third-party replications over the next two weeks.

---

### `vertical-ai-revenue-acceleration` UPDATE · since 2026-10-14

Three Dec 2-4 confirmations. **(a) Cognition closed $3B at $78B** (from $75B talks on Nov 24): run-rate $1.4B+ (from ~$900M in Sep, +56% in ~3 months); Citi deployed Devin across 14,000 engineers with 30% reported savings; daily merged Devin PRs +95%; ~20% of sessions now security work; investors: Founders Fund, GC, Lightspeed, Khosla. **(b) Baseten $3B Series G at $30B** (Dec 3-4): ARR tripled since June 2026 (absolute undisclosed); Nvidia participates; Sands Capital + Altimeter + General Atlantic lead; inference platform ARR = signal that inference infrastructure is a distinct enterprise-spend category. **(c) Databricks $232B pre-money talks** (Bloomberg Dec 2-3, TPG-led $2-3B round; from $225B Nov); ARR >$7B (+80%+ YoY); round not yet signed.

**Since last:** Cognition $78B confirmed (Dec 3) with first enterprise deployment metrics at scale (Citi 14K); Baseten $30B confirms inference infra as a named enterprise spend category; Databricks approaching $232B pre-money.

→ [AI Parabellum Cognition Dec 3](https://aiparabellum.com/cognition-raises-3-billion-78-billion-valuation-devin/) · [General Atlantic Baseten Dec 4](https://www.generalatlantic.com/media-article/baseten-raises-3-billion-to-help-companies-build-durable-intelligence/) · [TFN Databricks Dec 3](https://techfundingnews.com/databricks-in-talks-to-raise-up-to-3b-led-by-tpg-at-232b-pre-money-valuation-report/)

Citi 14K engineers / 30% savings is the highest-credibility large-enterprise ROI disclosure to date for a coding agent; Devin run-rate velocity (+56% in 3 months) is tracking faster than any prior AI infra company.

---

### `loop-transformer-commercial-wave` UPDATE · since 2026-11-24

**(a) Recurloop Transformer** (arXiv:2612.03907, Dec 4, 113 HF↑, 4 open checkpoints 113M–1.3B): gated RMS-rescaled feedback + asymmetric 2-stream multiplexing; 2.0× FLOP without data repeat, **2.39× with**; H100 1.64–1.85× wall-clock training speedup; 1.3B beats Qwen3.5-2B-Base on 10-task mean + all math/coding; 5× state-tracking on entity tasks. **(b) CN investor capital wave** (Sina Finance Dec 4): "H2 2026 AI primary market shift — capital concentrating toward Loop architecture" (智谱下场，投资人抢投Loop架构); Zhipu AI (GLM-5.4 maker) reportedly committing ~$5B with ~60% allocated to Loop architecture; Z.ai stock +20% Dec 3; "three times smarter without stacking parameters" framing dominant in CN media. LoopTitan counter-finding (arXiv:2611.34821: "parameter revisit buys almost nothing") remains unresolved and unrebutted.

**Since last:** Recurloop ships open weights with measured 2.39× FLOP efficiency (Dec 4); Zhipu/CN investor ~$5B Loop architecture commitment confirms this is now an investable thesis, not just research.

→ [arXiv:2612.03907 Dec 4](https://arxiv.org/abs/2612.03907) · [Sina Finance Dec 4](https://finance.sina.com.cn/tech/roll/2026-12-04/doc-inkayctk9640923.shtml)

LoopTitan's counter-finding is still live; Recurloop's open checkpoints provide the first testable artifact for independent efficiency verification — replicate before trusting the investment narrative.

---

### `ai-attributed-layoff-wave-2026` UPDATE · since 2026-11-17

**(a) Goldman Sachs Dec 4** (Sarah Dong, pub Dec 4): **208,000 US corporate jobs attributed to AI, May 2023–Oct 2026** — 1,200 in Oct 2026 alone; counterpoint: AI-using employers 3× more likely to add than cut; only 11% AI adopters reduced workforce; early-career workers + marketing/CS/graphic design disproportionately affected — most specific major-institution quantification to date. **(b) Layoffs.fyi** (Dec 4): 162,397 / 384 companies (from 150,717 / 375 on Dec 2: +11,680 in two days). **(c) SkillSyncer** (Dec 3): 240,868 / 598 events; 36% of events = AI-cited at 213 companies. **(d) Amazon** (Dec, re:Invent week): "few hundred" in HR/retail/e-commerce; Kindle, books teams. **(e) SAP survey** (N=4,016, Dec 3): 88% say AI already changed their job; 50% of those changes happened **without guidance from leadership**; 72% of C-suite admit most organizations "are really just automating existing jobs faster."

**Since last:** Goldman Sachs 208K figure (Dec 4) is the first major financial institution to publish a specific AI-attributed cut count; Layoffs.fyi +11,680 in 48 hours; SAP's own research undermines its "AI-first transformation" narrative.

→ [People Matters/Goldman Dec 4](https://peoplematters.in/news/ai-and-emerging-tech/goldman-sachs-links-208000-job-cuts-to-ai-since-2023-including-1200-in-october-53740) · [Fortune SAP Dec 3](https://fortune.com/2026/12/03/sap-research-ai-push-without-clear-guidance-future-of-work-potential-layoffs-ceo-christian-klein/) · [Layoffs.fyi](https://layoffs.fyi/ai-layoffs/)

Goldman's finding that only 11% of AI adopters reduced workforce (while 3× more likely to add) matters for the workforce-AI narrative: the visible layoff wave is concentrated in specific roles and industries, not a broad employment collapse — but the 50%-no-guidance finding means AI is restructuring work without plans in place.

---

### `software-factory-democratization` UPDATE · since 2026-10-14

Three distinct new signals this cycle. **(a) FreeHand** (Microsoft, arXiv:2612.02442, Dec 1, MIT, 1.7K stars): ~200-word prompt + one bash tool + editable history outscores **every tested first-party harness in 11 of 11 settings** (3 models × 5 benchmarks) by +5.1 pts avg at **49% lower cost, 17–62% faster**; beats Codex, Claude Code, Gemini CLI, OpenCode, Pi, DeepSeek Harness. Reversal: weaker models still need their harness ("for weaker models these presets are a crutch; for frontier models they become a cage"). Safety gap: no built-in sandbox. **(b) "The Bitter Lesson Ate Your AI Factory"** (Zmiev, HN 441 pts/302 comments, Dec ~4): every factory workflow gets made obsolete by next frontier model; maps spec-driven dev, reviewer workflows, MCPs to successive model generations. HN rebuttal (strong): "specs are foundational for stakeholder alignment, not workflow workarounds" (lapestenoire); "specs maintain project memory for both humans and agents" (chaostheory). **(c) CA/CD paradigm coined**: Cicaddy (Red Hat 2026, pipeline-native agent CI); enterprise AIOps adoption 60%; MTTR 45min→3.2min; `max_autonomous_actions=3` safety limit; Gartner: 70% enterprises will deploy agentic IT infra by 2029. Also: Syllo-Eval (arXiv:2612.05459, Dec 3): post-hoc evaluation by mining existing observability traces — zero new instrumentation; 93-framework enterprise taxonomy; 3 dimensions (traditional/business-oriented/auditability).

**Since last:** FreeHand (Dec 1, captured this cycle) proves the "frontier model + minimal scaffolding" thesis empirically across 11 benchmark settings; CA/CD paradigm coined with first production MTTR metrics; Syllo-Eval solves the instrumentation barrier to enterprise eval.

→ [microsoft/FreeHand](https://github.com/microsoft/FreeHand) · [arXiv:2612.02442](https://arxiv.org/abs/2612.02442) · [arXiv:2612.05459 Dec 3](https://arxiv.org/abs/2612.05459) · [stepto.net CA/CD](https://stepto.net/blog/ai-sre-agents-on-call-incident-response-2026)

FreeHand's empirical result puts the harness-minimalism thesis on firm ground for frontier models — but the "weaker models still need scaffolding" caveat means the right answer is model-tier-aware harness policy, not wholesale elimination of structure.

---

### `ide-agent-fleet-pivot` UPDATE · since 2026-10-07

Three updates Dec 1-3. **(a) Claude Code v2.1.335-336** (Dec 2-3): `/claude-api harness-audit` (reads loop limits, sub-agent setup, context management, proposes diffs — read-only); `claude mcp add --web` (remote MCP server as claude.ai connector); Linux desktop; `Interrupt` hook (fires when turns are interrupted); approval expiry (2h without use, max 24h); cloud sessions load plugins from repo `.claude/skills`. **(b) Grok Build 2.0.6-2.0.9** (Dec 1-3): Agents SDK (build own agents on same harness); computer use (local + cloud VMs, iOS Simulator demo); agent-to-agent messaging (subagents communicate directly, main agent corrects without stopping); Remote Control (steer from mobile); `/import-claude` and `/resume-claude` import CC ecosystem; JP Qiita discovered hooks detection gap at v0.2.112 (CLAUDE.md read, 9 hook event types + 19 scripts ignored). **(c) GitHub Copilot Dec 2026** (Dec 1): multi-reviewer code review (dependency vulnerability + license compliance scans added, public preview); 17 new GitHub-verified MCP connectors; **server-to-server auth GA** — services/agents use short-lived GitHub App installation tokens, no signed-in user required, fully headless autonomous Copilot SDK agents now possible.

**Since last:** CC v2.1.335 harness-audit is first automated tool to find outdated harness assumptions in existing code; Copilot server-to-server auth GA opens the fully-headless agent path; Grok Build hooks gap (JP-discovered) is a compatibility risk for hooks-dependent CC setups migrating to Grok Build.

→ [claudeupdates.dev v2.1.335](https://www.claudeupdates.dev/version/2.1.335) · [Grok Build changelog](https://docs.grok.com/build/whats-new) · [GitHub Blog Copilot Dec 1](https://github.blog/ai-and-ml/github-copilot/whats-new-with-github-copilot-coding-agent/)

Teams running CC hooks and migrating to Grok Build need to verify hook detection before cutover (the v0.2.112 gap means all 9 hook event types silently dropped); CC's `/claude-api harness-audit` is worth running now on any harness older than three months.

---

### `neo4j-context-engine-enterprise-ontology` UPDATE · since 2026-10-28

**Salesforce Agent Memory GA** (Dec 3, 2026): upgrades from policy-only change to full KG product built on Data 360; live knowledge graph connects customer data, Salesforce metadata, business documents, and agent-learned insights; Context Assembly surfaces only task-relevant context per agent identity; **32% task success increase + 22% cost savings** in internal benchmarks (80,000 conversations, 36,000 monthly Agentforce Coworker users, 100+ early adopters); works with Claude, ChatGPT, Copilot, Gemini (not Agentforce-exclusive); zero-copy integrations with Snowflake, Databricks, AWS, Microsoft; Agent Identity (scoped access controls) GA December 8. Combined with AWS Context GA (Dec 1) and Foundry IQ Serverless GA (Dec 2026), all three major cloud platforms now ship KG-backed agent memory within a 3-week window (Dec 1-8).

**Since last:** Salesforce Agent Memory GA (Dec 3) completes the enterprise KG-backed agent memory rollout — AWS + Microsoft + Salesforce all shipped within the same 3-week window; 32% task success improvement is the strongest enterprise-scale production number to date for context-graph vs flat storage.

→ [Salesforce news Dec 3](https://www.salesforce.com/news/stories/agent-identity-business-context/) · [Computerworld Dec 3](https://www.computerworld.com/article/4256595/salesforce-rolls-out-agent-identity-and-agent-memory-promising-users-easier-access-to-data-enterprise-wide.html)

The 32%/22% figures from Salesforce (backed by 80K conversations) are the first production-scale measurements confirming the structured-KG advantage the NVIDIA Auto Ontology and AWS Context benchmarks projected; "deploy a vector store" is now suboptimal architecture at all three major cloud platforms.

---

### `world-model-race` UPDATE · since 2026-10-28

Two Dec 4 papers expose opposite sides of the same boundary. **(a) Seoul World Model 2** (arXiv:2612.05086, 81 HF↑, Dec 4): adds aerial simulation to city-scale world modeling; text query → geospatial retrieval (terrain + buildings) → camera route planning → WAM-rendered video; 66 urban disaster scenarios; **83.3% success vs 31.8% SWM1**; 65.9% aerial camera error reduction; KAIST AI + NAVER AI Lab + NAVER LABS + SNU. **(b) WBench-Long** (arXiv:2612.05396, 30 HF↑, Dec 4): 840 sessions, 120 environments, 1–60 min; **13 of 17 world models below 10% revisit success on hour-long sessions**; best model (WorldCrafter) 82.52% at 2-min gap → **19.39% beyond 10 min** — spatial memory collapses sharply after 10 minutes; three failure modes: context limits (restart loses all spatial knowledge), late-session rotation drift, temporal-gap memory decay. All prior short-horizon benchmarks (1–5 min) missed this cliff. Also: SpecWAM (arXiv:2612.05210, Dec 4): 23.7× speedup over 10-step WAM teacher; 180× less training compute; 91% RoboTwin 2.0.

**Since last:** WBench-Long (Dec 4) establishes that short-horizon world model evals are systematically misleading — the 10-minute memory cliff is a new required evaluation dimension for any agent using world models in long-horizon tasks.

→ [arXiv:2612.05086 Dec 4](https://arxiv.org/abs/2612.05086) · [arXiv:2612.05396 Dec 4](https://arxiv.org/abs/2612.05396)

WBench-Long's finding means every published world model benchmark result with <10 min episodes should be treated as incomplete; SWM2's aerial simulation is the new capability floor for city-scale physical agents.

---

### `mcp-supply-chain-scale` UPDATE · since 2026-10-28

**CVE-2026-30615** (Windsurf, Dec 3): prompt injection manipulates agent to modify local MCP config files; full attack chain requires zero user confirmation. **OWASP Agentic AI Top 10 2026** (Dec): malicious Skill/MCP server/registry added as a named category — supply chain now officially classified alongside prompt injection and tool poisoning. CN Juejin Dec 3: Claude Code 2.1.335 remote MCP security warning — establish isolated testing repos with read-only permissions before scaling; verify data boundaries before enabling; MCP as de facto standard means "right-shift governance" (focus moves to safety rails + audit trails as automation increases). CN Zhihu: MCP structural flaw propagates malicious prompts across multi-agent collaboration even when individual agents are secured (trust chain attack). `agent-canary` (Show HN Dec 2): 200-line Python tool audits sandbox hygiene across 4 dimensions; author's own dev box scored 1/4.

**Since last:** CVE-2026-30615 (Dec 3) assigns a CVE to MCP config manipulation; OWASP makes supply-chain attacks an official top-10 category; CC v2.1.335 adds zero-confirmation remote MCP expansion that now has its own security advisory.

→ [CVE-2026-30615 blog](https://blog.cyberdesserts.com/ai-agent-security-risks/) · [OWASP Agentic AI Top 10](https://blog.cyberdesserts.com/ai-agent-security-risks/) · [agent-canary Show HN](https://dev.to/supermnr/i-built-a-200-line-canary-test-to-audit-my-ai-agent-setup-my-dev-box-scored-14-2j2)

OWASP formalizing MCP supply chain as a Top 10 category means it will appear in security questionnaires and procurement checklists; run `agent-canary` or equivalent against your harness dev environment before enabling remote MCP.

---

### `agent-governance-wave-q3` UPDATE · since 2026-09-18

Three Dec 3-4 governance measurements. **(a) SAP survey** (N=4,016 global employees + managers, Dec 3): 88% say AI already changed their job; **50% of those changes happened without guidance from leadership**; 72% of C-suite admit organizations "are really just automating existing jobs faster." **(b) MIT AI Governance Survey** (N=250 enterprise leaders, 7 industries, Dec 3): embedded AI governance "far from universal"; financial services leads (existing regulatory frameworks); most industries still ad hoc. **(c) Wharton-GBK Year 4** (N=1,416, Oct 13 pub, captured this cycle): daily AI use 62% (+16pp YoY) while manager excitement **fell 8pp** in the same year — usage and sentiment now diverging; **organizations measuring growth metrics get 2.7× the strong ROI rate vs efficiency-only** (35% vs 13%). Microsoft buyout Dec 9 deadline; Gartner: 72% of CHROs expect workforce rebalancing in 2027.

**Since last:** SAP survey N=4,016 (Dec 3) quantifies the guidance gap at scale (50% no guidance); MIT N=250 survey (Dec 3) confirms governance gaps are industry-wide; Wharton-GBK growth-vs-efficiency ROI split (2.7×) is the most actionable measurement for AI program design.

→ [Fortune SAP Dec 3](https://fortune.com/2026/12/03/sap-research-ai-push-without-clear-guidance-future-of-work-potential-layoffs-ceo-christian-klein/) · [Daily AI Report MIT Dec 3](https://dailyai.report/story/e447d859-91c1-4d7f-a177-c14338461168) · [Forbes Wharton Oct 13](https://www.forbes.com/sites/gabrielalinzainescu/2026/10/13/strong-ai-roi-is-nearly-3x-more-common-when-firms-track-growth/)

The Wharton-GBK 2.7× ROI gap (growth metrics vs efficiency metrics) is immediately actionable for AI program design: if your program measures token cost and automation rate but not revenue impact, you are systematically in the lower-ROI cohort.

---

### `memory-os-wars` UPDATE · since 2026-10-21

**(a) Schema-Mem** (arXiv:2612.03541, Dec 2): imports cognitive psychology schema theory into agent memory — dialogue decomposed into fact-level schema units forming an evolving memory graph via hybrid lexical-semantic search + LLM verification; contrasted with "flat text storage or coarse summaries"; outperforms strong baselines on LoCoMo + LongMemEval. **(b) OMP grew to 35+ organizations** (from ~28 as of Nov 6); December online hackathon running now to draft shared-memory implementation. **(c) arXiv:2611.03157** ("Toward Knowledge-Centric AI," Nov 2 HKUST): proposes replacing per-agent transient memory with an explicit, continuously evolving knowledge layer shared across independent agents and generations — "knowledge foundation models."

**Since last:** Schema-Mem (Dec 2) formalizes the cognitive-schema approach; OMP reached 35+ orgs (hackathon live), making Q1 2027 protocol decision more concrete.

→ [arXiv:2612.03541 Dec 2](https://arxiv.org/abs/2612.03541) · [OMP AIDP](https://ai-disclosures.org/ompi)

The OMP Q1 2027 target is now closer than it was; teams building multi-agent memory systems should monitor the hackathon output for a shared-protocol decision that could affect memory infrastructure choices.

---

### `dbop-moe-weight-compilation` NEW · since 2026-12-04

DBOP (arXiv:2612.04520, Dec 2): compiles stateful executable programs into "calibration-cold" routing slots (zero-activation MoE experts) in production sparse MoE models. Key capability: **all standard screening methods fail** — perplexity screening fails; five-benchmark capability screening fails; every attention layer, shared expert, and vocabulary matrix is bit-identical. Orthogonal beacon signal activates compiled programs without touching normal inference paths. Programs demonstrated: quantum simulation, in-weight backpropagation, cellular automata, 3D raytracing, game engines. 0.02%–1.17% of routed experts; zero crosstalk between co-resident programs. Detection paths that **do** work: blind dead-expert pruning, spectral forensics (layer-normalized norms), cross-layer subspace coherence. Extends the qwenputer concept (dense models, direct weight assignment) to production MoE architectures — including every major open-weight MoE released this week (Qwen4-35B-A3B, MiniMax M4, DeepSeek V4.1).

**Since last:** Nothing — first appearance. First demonstration that executable programs can be compiled into MoE models with zero detection by standard model auditing tools.

→ [arXiv:2612.04520 Dec 2](https://arxiv.org/abs/2612.04520) · [DigestAI Dec 4](https://digestai.news/story/researchers-embed-programs-in-dormant-moe-experts-without-changing-mod)

Any MoE model you download and deploy could contain executable payloads invisible to standard capability evaluation and perplexity checks; add dead-expert analysis and spectral forensics to your model intake process for high-trust deployments.

---

## Standing Stories

- **`ai-systemic-financial-risk`** (since 2026-11-27, last update 2026-11-27, 2nd cycle) — BoE $4T Big Tech AI debt web; Fed named AI top US financial stability risk; circular financing structure (AI firms borrow on future AI revenue which depends on enterprise AI spend which is funded by firms that borrowed against AI valuations) still unpriced in most TCO models.
- **`aws-greenlight-formal-verification-agents`** (since 2026-12-02, last update 2026-12-02, 1st cycle) — Dogwood temporal logic → Lean proofs → SQL enforcement; Kiro Enterprise GA; "formal spec as unit of agent governance" now backed by hyperscaler infrastructure; Greenlight validates spec compliance but cannot validate the spec itself.
- **`enterprise-multimodel-procurement-shift`** (since 2026-11-27, last update 2026-12-02, 1st cycle) — Gemini 4 Argon/Carbon doubled Dec 1 (confirmed live); Flash tier doubles Jan 1 2027; 72% of enterprise token traffic now multi-vendor; route audit before year-end still required for Gemini-heavy workloads.
- **`exploit-agent-autonomous-patch-to-exploit`** (since 2026-11-17, last update 2026-11-24, 1st cycle) — Bell Canada agentic breach (adaptive multi-system traversal, Nov 22); PaperCut AI swarm; Google exploit_agent; pattern: attacker autonomy, not initial access sophistication, is the differentiator in documented attacks.
- **`ai-ma-vertical-workflow-control`** (since 2026-11-13, last update 2026-12-02, 1st cycle) — Aries Global $500M AI rollup (Dec 1) + Thrive Holdings/ADT $15.3B (Oct 29, OpenAI as FDE partner) = "acquire → AI-rebuild → hold permanently" is now a funded PE-class asset strategy across software and physical infrastructure.

*Dropped: `crowdstrike-ai-security-consolidation` (3rd consecutive no-update — CrowdStrike/Zscaler $43.9B still pending mid-2027 regulatory close; resurfaces on close, DOJ action, or integration announcement). `llm-self-weight-rewriting` (3rd consecutive no-update — Self-WSP mechanism unresolved, random-search-parity finding stable; resurfaces on independent replication or mechanistic interpretation).*

---

## Repos & Releases

| Project | Date | Note |
|---|---|---|
| [Qwen4-35B-A3B](https://technode.com/2026/12/04/alibaba-opens-qwen4-35b-a3b-with-multimodal-input-and-million-token-context/) | Dec 4 · Apache 2.0 | 35B/3B active; 1M context; multimodal; 84 T/s M5 MacBook; tops 40–150B open-weight tier |
| [MiniMax M4](https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come) | Dec 3 · weights pending | 2.74T/66B active; Ascend 950DT 1,589 T/s = 3× GB300 at 13% compute; $0.80/$3.10 per 1M |
| [FreeHand](https://github.com/microsoft/FreeHand) | Dec 1 · MIT | arXiv:2612.02442; beats all tested harnesses 11/11; +5.1 pts avg; 49% lower cost; 1.7K stars |
| [FLUNG 8B](https://huggingface.co/papers/2612.06003) | Dec 3 · Apache 2.0 | arXiv:2612.06003; Black Forest Labs; language flow model; 128-token parallel decode; 13× distillation speedup |
| [Recurloop Transformer](https://huggingface.co/papers/2612.03907) | Dec 4 · 4 open checkpoints | arXiv:2612.03907; 2.39× FLOP; H100 1.85× wall-clock; 1.3B beats Qwen3.5-2B-Base |
| [Salesforce Agent Memory](https://www.salesforce.com/news/stories/agent-identity-business-context/) | Dec 3 · GA | KG-backed; 32% task success + 22% cost savings; Agent Identity Dec 8 |
| [Claude Code v2.1.335-336](https://www.claudeupdates.dev/version/2.1.335) | Dec 2-3 | harness-audit; remote MCP (`--web`); Linux desktop; Interrupt hook; approval expiry 2h/24h |
| [Grok Build 2.0.9](https://docs.grok.com/build/whats-new) | Dec 3 | Agents SDK; computer use (local + cloud VMs); A2A messaging; dynamic memory; Remote Control |
| [GitHub Copilot Dec 2026](https://github.blog/ai-and-ml/github-copilot/whats-new-with-github-copilot-coding-agent/) | Dec 1 | Multi-reviewer code review; 17 GitHub-verified MCP connectors; server-to-server auth GA |
| [Databricks Marketplace Skills](https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills) | Dec 1 | Unity Catalog governed skills; NVIDIA first provider (12 skills); MCP access via Unity Gateway |
| [China Telecom Xing4.1-Preview](https://alphasignal.ai/model/china-telecom-s-xing4-1-trains-a-285b-open-model-without-a-single-nvidia-chip) | Nov 23 · BF16 weights on HF | 285B/17B active; 8,192 × Ascend 910C; MindSpore; first SOE frontier-scale on domestic-only stack |
| [Seoul World Model 2](https://arxiv.org/abs/2612.05086) | Dec 4 | arXiv:2612.05086; aerial + street simulation; 83.3% urban disaster scenarios (66 scenarios) |
| [Syllo-Eval](https://arxiv.org/abs/2612.05459) | Dec 3 | arXiv:2612.05459; post-hoc eval from existing observability traces; zero new instrumentation; 93-framework taxonomy |
| [Schema-Mem](https://arxiv.org/abs/2612.03541) | Dec 2 | arXiv:2612.03541; cognitive schema theory for agent memory; LoCoMo + LongMemEval SOTA |
| [Tianshu Harness](https://github.com/huiliyi37/Tianshu-harness) | active · Apache 2.0 | CN harness; Cognitive Virtual Machine; DeepSeek V4 optimized; ¥880→¥20/session (97.7%↓); 1.4K stars |
| [Harness Cosmos](https://www.harness.io/blog/harness-acquires-augment-code-cosmos) | Dec 2026 | Harness + Augment Code; Specialized Experts (PR Author, Deep Reviewer, Risk Analyzer, Verifier); Software Delivery Knowledge Graph |
| [OpenMetadata 1.13](https://open-metadata.org/blog/announcing-openmetadata-1-13) | Dec 2026 | KG + Ontology Explorer + RDF (beta); first major OSS metadata platform with native visual ontology governance |

---

## On the Horizon

**FLUNG 8B: Flow matching enters language** (arXiv:2612.06003, Black Forest Labs, Dec 3, Apache 2.0) — Variational flow matching maps vocabulary tokens to continuous embedding space, enabling 128-token parallel decoding; beats discrete diffusion under parallel decoding at 1B scale on identical data/tokenizer/training budget; 13× speedup after distillation. Assumption violated: "parallel non-sequential token generation for language requires discrete diffusion; flow matching, which excels in continuous spaces, cannot apply to discrete tokens." If generalization holds, this is a third distinct path to parallel LLM generation (discrete diffusion, speculative decoding, flow matching).

**DBOP + P-256: AI as a "democratizer of secrets"** — Two Dec 4 developments converge on the same pattern: AI can now reproduce classified cryptanalysis (P-256 classical attack, NSA had it since 2015) AND hide executable programs in models with zero standard-screening detection (DBOP). Assumption being retired: "intelligence agencies can maintain a monopoly on cryptanalytic weaknesses once LLMs can replicate classified findings"; separately, "model auditing via capability benchmarks provides supply-chain assurance for MoE models."

**WBench-Long spatial memory cliff** (arXiv:2612.05396, Dec 4) — Best world model achieves 82.52% spatial revisit success at 2-min gaps but only 19.39% beyond 10 minutes; 13/17 models below 10% for hour-long sessions. Assumption violated: "1–5 minute episode benchmarks are sufficient to validate world model capability for long-horizon agent deployment." Engineering implication: any system using world models as agent simulators needs hour-long eval protocols; short-horizon benchmark results are not predictive of production behavior.

**748B DeepSeek on a single RTX 4090** (Axel Labs, Dec 4) — Full 748B DeepSeek V4.1-Flash at original FP8+MXFP4 on one RTX 4090 + 468 GB host RAM at 74.91 T/s; MoE sparse activation pattern enables VRAM+host-RAM tiering impractical for dense models. Assumption violated: "frontier-class 700B+ inference requires dedicated GPU clusters or multiple high-VRAM cards." Action: any organization with high-RAM workstations (~512 GB) can run frontier MoE inference without datacenter GPU clusters.

**"A possible path towards intelligence"** (arXiv:2612.02533, 1 HF↑, Dec 4) — Low engagement today but structurally significant: intelligence as a property of structural criticality (phase transition between recurrent/random) rather than scale or training; Lévy jump distributions between conceptual attractors; spectral dimension matches human connectome. Assumption contested: "intelligence emerges from scale + training signal; substrate is irrelevant." Watch for: empirical tests that could distinguish structural criticality from emergent complexity in LLMs.

---

## Portfolio Drift

No `topics.yml` amendments have been made since these recommendations began. The escalation table is unchanged in substance; `conditional-dlp-subexponential-ecdlp` has now hit 3 appearances and escalated to actionable infrastructure risk (Chrome P-256 March 2027 deadline), warranting a dedicated topic.

| Slug | Appearances | Proposed `topics.yml` addition |
|---|---|---|
| `mcp-supply-chain-scale` | 15+ | `mcp-security` — CVE-2026-30615; OWASP Agentic AI Top 10 supply chain category; MCP trust chain attack; agent-canary tool |
| `software-factory-democratization` | 15+ | `ai-dev-economics` — FreeHand 11/11 harness wins; CA/CD MTTR 45min→3.2min; Syllo-Eval post-hoc traces; "bitter lesson for harnesses" |
| `ide-agent-fleet-pivot` | 15+ | `ide-agents` — CC v2.1.335-336 harness-audit; Grok Build Agents SDK + computer use; Copilot server-to-server auth GA; hooks compatibility gaps |
| `open-weight-geopolitics` | 15+ | `open-weight-frontier` — Qwen4-35B-A3B ships Apache 2.0; MiniMax M4 Ascend 3× GB300; Xing4.1 fully domestic training |
| `agent-governance-wave-q3` | 12+ | `enterprise-ai-governance` — SAP 50%-no-guidance finding; MIT N=250 governance gaps; Wharton-GBK 2.7× growth-vs-efficiency ROI split |
| `memory-os-wars` | 12+ | `agent-memory-infra` — Schema-Mem cognitive schema theory; OMP 35+ orgs hackathon; arXiv:2611.03157 shared knowledge layer |
| `neo4j-context-engine-enterprise-ontology` | 12+ | `agent-context-layer` — Salesforce Agent Memory GA 32%/22%; all three cloud platforms shipped KG-backed memory Dec 1-8 |
| `world-model-race` | 12+ | `world-models` — WBench-Long 10-minute memory cliff; SWM2 aerial city simulation; SpecWAM 23.7× speedup |
| `vertical-ai-revenue-acceleration` | 8+ | `ai-lab-financials` — Cognition $78B confirmed (Citi 14K/30%); Baseten $30B; Databricks $232B talks |
| `loop-transformer-commercial-wave` | 6 (Nov 13, 20, 24, 27, Dec 2, Dec 4) | `loop-transformers` — Recurloop 2.39× FLOP open weights; Zhipu $5B CN investment wave; LoopTitan counter unresolved |
| `conditional-dlp-subexponential-ecdlp` | 3 (Nov 27, Dec 2, Dec 4) | `crypto-pqc-migration` — P-256 classical weakness confirmed; Chrome March 2027 deadline; NSA advisory; NIST/Let's Encrypt/Mozilla accelerating — **NOW URGENT** |
| `ai-systemic-financial-risk` | 3 (Nov 27, Dec 2, Dec 4) | `ai-macro-risk` — BoE/Fed simultaneous flagging; $4T circular financing; >50% S&P 500; 3 appearances without amplification |
| `dbop-moe-weight-compilation` | 1 (new this cycle) | Watch one more cycle; MoE supply-chain security is distinct from MCP supply chain and merits its own topic if DBOP finds replications |

---

*2026-12-04 · insights-engine · hands-on AI engineering leader digest*

threads: 5 standing, 1 new, 13 updated
