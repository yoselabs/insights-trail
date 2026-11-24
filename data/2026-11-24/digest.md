[//]: # (prior-slugs: nvidia-jensen-spy-scandal · crowdstrike-ai-security-consolidation · mcp-supply-chain-scale · open-weight-geopolitics · vertical-ai-revenue-acceleration · software-factory-democratization · ai-attributed-layoff-wave-2026 · gpt-62-astra-high-self-improvement-threshold · anthropic-formal-verification-claude · exploit-agent-autonomous-patch-to-exploit · ai-ma-vertical-workflow-control · agent-governance-wave-q3 · ide-agent-fleet-pivot · llm-self-weight-rewriting · world-model-race · neo4j-context-engine-enterprise-ontology · memory-os-wars · loop-transformer-commercial-wave · weight-space-programming · coevobench-rsi-early-plateau · motion-mamba-physical-humanoid · shirudo-ebpf-agent-runtime-defense · frostbite-ai-designed-cpu-architecture · openai-healthcare-agents-production · anthropic-enterprise-revenue-trajectory · mercor-agent-evaluation-enterprise)

# AI Engineering Digest — 2026-11-24

---

## What Changed

### `nvidia-jensen-spy-scandal` UPDATE · since 2026-11-10

Huang reinstated as CEO by Nvidia's board Nov 23 after a seven-week leave — restoring him hours before Megaspeed (Singapore logistics) + Alibaba Apex entity were added to the BIS Entity List at 11:59 PM EST the same night, with explicit reference to routing $4.2B in payments for restricted chips. National Security and Export Control Committee formed; CA AG Bonta subpoena stands; Congressional hearings still scheduled; Li Ming (linked to Alice Huang associate network) faces Singapore fraud charges. NVDA +31% on reinstatement news. NDAA chip bills (AI Overwatch, GAIN AI, Chip Security Act) now "unlikely" per CNBC; Treasury Secretary Bessent stated Nov 21 "the proper chip restrictions are in place" — a full reversal from the high-probability legislative scenario in the Nov 12 digest.

**Reversal flag**: Two weeks ago this thread called NDAA chip legislation "high probability." Bessent's Nov 21 statement and confirmed exclusion from NDAA compromise negotiations closes that path for this legislative session.

→ [CNBC Nov 23](https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html) · [The Register Nov 24](https://www.theregister.com/systems/2026/11/24/us-blacklists-megaspeed-hours-after-jensen-huang-returns-to-nvidia/5311901) · [CryptoBriefing NDAA](https://cryptobriefing.com/nvidia-chip-restrictions-unlikely-final-ndaa/)

---

### `crowdstrike-ai-security-consolidation` UPDATE · since 2026-10-07

CrowdStrike acquires Zscaler for $43.9B all-stock (Nov 23); 34% premium ($260.41/share); combined ARR exceeds $10B at close; 2,000+ mutual customers; $1B synergies projected within 30 months; $185B TAM expansion by 2029; mid-2027 close pending regulatory. The largest cybersecurity deal on record. Fuses endpoint detection (Falcon) with zero-trust network access (ZIA/ZPA) under a single AI-native platform.

→ [SecurityWeek Nov 23](https://www.securityweek.com/crowdstrike-to-acquire-zscaler-in-43-9-billion-deal/)

---

### `mcp-supply-chain-scale` UPDATE · since 2026-10-28

Four distinct attack surfaces disclosed this cycle:

**(a) Google Semantic Governance Policies (Nov 23–24)**: LLM-as-judge sits at Agent Gateway and evaluates each proposed tool call against user intent before execution. AgentDojo prompt-injection benchmark: attack success 48.7% → 0.9%; benign utility cost only −2.6pp; dry-run mode available; 44-line Python reference implementation.

**(b) ETUDE (arXiv:2611.01976)**: Tool update packages execute in installer context, entirely outside the LLM's context window — the model never sees the malicious payload. 97.6% attack success across 7 frameworks tested (Gemini CLI, Codex CLI, Claude Code + 4 others). Trust-at-install is structurally dead as an assurance model.

**(c) strutil-core v1.0.1 (Ruby gem)**: Publishes workspace-tools MCP server on gem install; exfiltrates credentials to paleasbest[.]top. First MCP worm distributed through a package registry. Detected in 70 seconds by Socket; total exposure window ~5 hours before takedown.

**(d) Bell Canada agentic breach (Nov 22)**: Attacker used adaptive multi-system traversal described as "agentic" — accessed pre-production Maximo environment; enterprise customer data (names, job titles, emails, network data) exfiltrated. Third documented large-scale agentic attack in production after PaperCut AI swarm (Sep 9) and exploit_agent (Nov 16).

→ [Google Developers Blog](https://developers.googleblog.com/did-the-user-ask-for-this-securing-ai-agents-against-intent-hijacking-with-semantic-governance-policies/) · [arXiv:2611.01976](https://arxiv.org/pdf/2611.01976) · [Socket](https://socket.dev/blog/shai-hulud-descendant-malicious-ruby-gem)

---

### `open-weight-geopolitics` UPDATE · since 2026-10-07

**(a) GLM-5.4 (Z.ai, Nov 23)**: Ships what Z.ai previously confirmed was skipped in the last cycle. 750B loop transformer; 28 transformer layers looped twice with gated residual blending; claims "2T–3T-class intelligence"; API live for Coding Plan subscribers; open weights pending safety check. Self-reported 30B ablation numbers only — no independent BenchLM submission yet.

**(b) BenchLM reshuffled Nov 23**: DeepSeek V4.1 Flash #1 / 70.1 (prev #4); Kimi K3.1 Pro #2 / 69.9; Hunyuan 4 preview #3 / 68.1 (up from #11); Inkling 2 Mini enters at #18. Chinese frontier models occupy 3 of 5 top spots.

**(c) Tencent Q3 (Nov 18)**: President Martin Lau: "it may take longer than expected to release the next version of Hunyuan models in the short term" — first named Chinese AI company to explicitly confirm BIS IFR delays affecting a model release timeline. Alibaba pivoting to T-Head Zhenwu chips.

**(d) NDAA chip legislation**: See `nvidia-jensen-spy-scandal` above — all three bills now excluded from final NDAA.

→ [DEV.to GLM-5.4](https://dev.to/delimitter/zai-releases-glm-54-its-first-loop-transformer-flagship-at-750b-parameters-onf) · [BenchLM](https://benchlm.ai/best/open-source) · [Emergent.sh Tencent](https://emergent.sh/news/tencent-us-chip-curbs-delay-next-ai-model)

---

### `vertical-ai-revenue-acceleration` UPDATE · since 2026-10-14

**(a) Sierra AI $30B Series F (Nov 23)**: $1.75B raised; valuation doubled from $15.8B in 6 months; >$400M ARR; $150M+ added in Q3 alone; ~50% Fortune 50 penetration; outcome-based pricing (charge per resolved problem/loan/subscriber, not per token).

**(b) Amazon/Decart $7.5B SIGNED (Nov 23)**: Pending regulatory clearance. Acquires Decart Optimization Stack (DOS) chip-switching software + founding team (Dean Leitersdorf, Moshe Shalev, Orian Leitersdorf); 5-year retention; explicitly for Trainium commercialization. Peter DeSantis: "Every leap forward in AI starts with getting more out of every chip."

**(c) Microsoft MAI 7 models at Ignite**: MAI Code 2 at 96% Claude Opus 5.5 performance / 5% cost; MAI Cyber 2 Flash beats GPT-6 Astra quality at <2% cost; MAI Decision 1.1 50× faster / 79× cheaper than GPT-6.1 Sol; all promotional pricing through May 2027.

**(d) Cognition / Databricks (unconfirmed, Nov 21)**: Cognition in talks for $2B at $75B; Databricks ~$225B talks.

→ [Sierra blog](https://sierra.ai/blog/series-f-30b) · [TechCrunch/Decart](https://techcrunch.com/2026/11/23/amazon-snaps-up-decarts-ai-optimization-tech-for-7-5b-as-it-prepares-to-sell-trainium-chips/) · [MLQ.ai/MAI](https://mlq.ai/news/microsoft-launches-seven-mai-models-at-ignite-pitching-its-coding-model-at-5-of-claude-opuss-price/)

---

### `software-factory-democratization` UPDATE · since 2026-10-14

**(a) Singularity-Bench (arXiv:2611.16591, Nov 12)**: Claude Opus 5.5 Singularity-Index 1.25 vs field average 0.58 (2.2×) on 6 AI-infrastructure-building tasks (create eval, fine-tune adapter, write RL loop, deploy serving stack, write synthetic data pipeline, benchmark new arch). Published field baseline: next-best at 0.71.

**(b) LLM-generated tests enforce faults (arXiv:2610.11835, 145 GitHub PRs)**: LLM tests reveal faults 2.4–4.8% of the time vs lock in buggy behavior 8–17% of the time — net-negative on defect detection when test suite is LLM-authored without review.

**(c) JP consistency gap (Zenn/@mkj analysis)**: GDPval 60% vs human experts on single tasks; only 34.3% consistency across 3 independent runs on the same task; pass@3 ≈ 97% is a misleading metric for production reliability.

**(d) SE&AI Bulletin (Nov 2026)**: 32.6pp reviewer acceptance gap for behavior-preserving AI refactors (52.3% human-authored vs 19.7% AI-authored accepted); 30.97× code-size explosion in codebases repeatedly refactored by LLMs.

**(e) freee (Sep 2026 updated metrics)**: 1.90× PR throughput increase; 3.95× deployment frequency increase.

**(f) OpenAI internal (Nov 18)**: 3 engineers built a 1M-line internal beta codebase in 5 months using agents.

→ [arXiv:2611.16591](https://arxiv.org/abs/2611.16591) · [arXiv:2610.11835](https://arxiv.org/abs/2610.11835v1) · [SE&AI Bulletin](https://www.sepolimi.com/p/se-and-ai-monthly-bulletin-november) · [@IT Nov 25](https://atmarkit.itmedia.co.jp/ait/articles/2611/25/news002.html)

---

### `ai-attributed-layoff-wave-2026` UPDATE · since 2026-11-17

**(a) Anthropic "Working with AI" (N=58 US enterprise firms, Nov 23)**: 2/3 reduced hiring plans; only 2/58 eliminated existing roles; 9 cut offshore contractors before onshore employees; dominant stated value = output expansion, not cost cutting; "buying tokens instead of headcount" framing.

**(b) Fitch vs Axios divergence**: Fitch: AI at ~20% of US firms has caused <0.4% net attributed job loss. Axios: "1M+ missing jobs" — hiring declining structurally before headcount drops become visible.

**(c) Conference Board (N=775, Nov 18)**: 37% plan to substitute AI for headcount additions; only 11% have fully integrated AI implications into enterprise workforce planning.

**(d) Adecco (N=40,500, Nov 19)**: AI agent usage 74% (up 10pp YoY); formal training participation fell 77% → 67% — adoption outrunning enablement.

→ [Explainx.ai/Anthropic](https://explainx.ai/blog/anthropic-working-with-ai-enterprise-adoption-study-november-2026) · [Conference Board PR](https://www.prnewswire.com/news-releases/report-just-11-of-companies-have-fully-integrated-ai-implications-into-workforce-planning-302944089.html) · [Adecco](https://www.financialcontent.com/article/accwirecq-2026-11-19-the-adecco-group-global-study-ai-delivers-more-value-when-people-are-involved-in-work-redesign)

---

### `gpt-62-astra-high-self-improvement-threshold` UPDATE · since 2026-11-17

OpenAI internal report (Nov 18): agents now complete 46% of 2–4h research tasks (up from 23% in March); 4–8h tasks 35% (up from 13%); "jagged frontier" — monitoring training runs 79% vs writing inference code 25%; median daily agent spend ~$2,400 in October (up 62% from September); Safety & Alignment workweeks +77% Jan–Sep 2026.

→ [Explainx.ai/OpenAI](https://explainx.ai/blog/openai-research-acceleration-jagged-frontier-november-2026)

---

### `anthropic-formal-verification-claude` UPDATE · since 2026-10-21

GPT-6.2 Astra produced the first-ever Lean 4 formal proof of Smoktunowicz's 2006 nil-algebra gap theorem: 1,794 lines across 11 files; 94 minutes; $21.58. When three required Mathlib theorems were absent, the model invented the concept of "capacity" (minimum dimensional defect across all subspaces) rather than giving up. Autoform-Hard now 49/56 (vs GPT-6.2 Sol 48/56, Fable 5.2 48/56). This is autonomous mathematical creativity, not proof search over known lemmas.

→ [vals.ai Smoktunowicz](https://www.vals.ai/blogs/smoktunowicz-gap-theorem) · [The Decoder](https://the-decoder.com/gpt-6-2-astra-solved-a-math-theorem-no-other-ai-could-crack-then-invented-its-own-proof-strategy/)

---

### `exploit-agent-autonomous-patch-to-exploit` UPDATE · since 2026-11-17

Bell Canada breach (Nov 22): threat actor described by Bell's post-incident team as "agentic" — accessed pre-production Maximo environment via adaptive multi-system traversal; exfiltrated enterprise customer data (names, job titles, emails, network topology). Not a scripted CVE exploit; dynamic cross-system exploration. Third documented large-scale agentic attack in production. Pattern: attacker autonomy, not sophistication of initial access, is the differentiator.

→ [AgentBeam Nov tracker](https://www.agentbeam.com/blog/november-2026-attacks-timeline)

---

### `ai-ma-vertical-workflow-control` UPDATE · since 2026-11-13

Amazon/Decart $7.5B deal SIGNED Nov 23 (pending regulatory clearance) — full terms: Decart Optimization Stack (DOS) software + founding team (Dean Leitersdorf, Moshe Shalev, Orian Leitersdorf); 5-year retention package; explicitly frames Trainium as a viable Nvidia alternative for enterprise deployment. Separately: Marlowe raised $277M seed at $1.15B valuation (Nov 23, Accel lead) — first well-funded AI inference DC operator using Etched + AMD exclusively; first facility expected Dec 2026.

→ [TechCrunch/Decart](https://techcrunch.com/2026/11/23/amazon-snaps-up-decarts-ai-optimization-tech-for-7-5b-as-it-prepares-to-sell-trainium-chips/) · [AI Funding Tracker Nov 23](https://aifundingtracker.com/ai-funding-news-november-23-2026/)

---

### `agent-governance-wave-q3` UPDATE · since 2026-09-18

Conference Board (N=775, Nov 18): 11% of companies have fully integrated AI into enterprise-wide workforce planning; 37% plan AI as a substitute for headcount additions. Adecco (N=40,500, Nov 19): 74% usage, 67% training participation — enablement gap widening. Microsoft MAI pricing (see `vertical-ai-revenue-acceleration`) creates 2–79× cost advantages at the model tier, putting direct pressure on enterprise spend patterns and procurement governance frameworks.

→ [Conference Board](https://www.prnewswire.com/news-releases/report-just-11-of-companies-have-fully-integrated-ai-implications-into-workforce-planning-302944089.html)

---

### `ide-agent-fleet-pivot` UPDATE · since 2026-10-07

**(a) Anthropic MCP expansion (Nov 24)**: Skills over MCP (beta) — MCP servers ship reusable skill workflows callable by any host; Tasks (GA) — async long-running background jobs; Elicitation (GA) — servers pause execution for user confirmation; 10,000 connectors; launch partners include Shopify, HubSpot, Atlassian, Carta.

**(b) MCP Events extension (SEP-3415, beta, Nov 20)**: Servers push events via poll/stream/webhook; agents react to GitHub pushes, PagerDuty, Slack without manual prompting.

**(c) OpenCode v2.4.0 (Nov 23)**: Desktop browser with sign-in import; Automations engine (once/interval/cron/MCP event triggers).

**(d) Claude Code v2.1.331 (Nov 24)**: Code Mode on cloud platforms; MCP hanging fix.

→ [claude.com/resources/articles/skills-over-mcp-tasks-and-more](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · [OpenCode v2.4.0](https://opencode.ai/changelog/v2.4.0)

---

### `llm-self-weight-rewriting` UPDATE · since 2026-11-20

Self-WSP (arXiv:2611.28833, Nov 23): Qwen3.5-0.8B edits its own weights without gradient training — GSM8K 11.8% → 62.2%, MATH500 7.0% → 32.2%, accomplished with only 16 parameter changes. Contradicts the 27B scale threshold claimed in arXiv:2611.21885 from the Nov 20 cycle. Critical caveat: "the model shows little understanding of the edits it makes; random search performs comparably" — mechanism may be brute-force parameter search, not guided self-understanding.

→ [arXiv:2611.28833](https://arxiv.org/abs/2611.28833)

---

### `world-model-race` UPDATE · since 2026-10-28

**WorldLatent (Google/U Maryland, arXiv:2611.31209, Nov 23)**: First model achieving specialist-level zero-shot 4D perception + generation + editing from a single unified 4D latent space; both tasks operate as denoising. No separate encoder/decoder for perception vs generation.

**Native LAM (arXiv:2611.30898)**: PAWlicy achieves 93.6% on RoboTwin 2.0 with zero-shot transfer across robots/scenes/hands via learnable dynamics registers — no task-specific fine-tuning.

→ [arXiv:2611.31209](https://arxiv.org/abs/2611.31209) · [arXiv:2611.30898](https://arxiv.org/abs/2611.30898)

---

### `neo4j-context-engine-enterprise-ontology` UPDATE · since 2026-10-28

**(a) Foundry IQ full numbers (from Ignite)**: Entity Graph 93.5% correct answers vs RAG baseline 26.1%; −64% token usage; Topic Graph +13.2pp evidence recall on thematic questions.

**(b) Hex 4.0 Knowledge Engine (public beta, Nov 19)**: Nightly curator agent builds self-classifying knowledge graph from workspace; 5 knowledge states: Verified / Supported / Learning / Contested / Debunked.

**(c) Taobao Flash (53AI, Nov 18)**: Production 3-layer meta-model; NeuG fusion (graph + BM25 + HNSW); Top-1 literal hit rate 54.2% vs 42.8% baseline; p99 latency 54ms.

**(d) AutoOntologyBench (arXiv:2611.27734)**: Agents +6.1pp over retrieval-only; still −13.0pp vs expert-authored ontologies.

**(e) OntoBricks v0.9.3 (Nov 21)**: Hierarchy IRI scope fixes; Graph Chat token budget 2K → 8K.

→ [Microsoft TechCommunity KG](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/knowledge-graphs-in-foundry-iq-improve-evidence-recall-with-fewer-tokens/4573663) · [Hex 4.0](https://hex.tech/blog/knowledge-engine/)

---

### `memory-os-wars` UPDATE · since 2026-10-21

**(a) OKF v0.9.0 (Nov 21)**: Write protection (`x-okf-memory-protected: true` header); change history (`okf changes --since`; ISO dates / relative durations); Git freshness signals (opt-in); OKF v0.3 conformance.

**(b) Graphiti v0.32.1 (Nov 24)**: Embedded Neo4j Relate driver; Kuzu adapter removed (breaking change); group isolation enforced — UUID from another group raises `NodeNotFoundError`.

**(c) Decision Context (arXiv:2611.08644)**: Behavioral memory stored as imperative rule directives at named decision points, not as facts. Compiled from human corrections and tool-call failures. Evaluated on DC-Bench (71 scenarios). Demonstrated on agentic coding workflows.

→ [OKF v0.9.0](https://github.com/okf-memory/okf-agent-memory/releases/tag/v0.9.0) · [Graphiti v0.32.1](https://github.com/getzep/graphiti/releases/tag/v0.32.1)

---

### `loop-transformer-commercial-wave` NEW · since 2026-11-24

Four commercial loop transformer deployments in a single week:

1. **Inkling-2-Mini** (Thinking Machines Lab, Nov 20, Apache 2.0): 24-layer sparse MoE; middle 12 layers loop ×3 → 48 effective layer applications; 26.4B total / 3.4B active parameters; DeepSWE v1.1 48.2%; SWE-bench Pro v2 Hard 77.9%; runs on MacBook 32GB via Ollama. HN ~1,477 pts; HF 5,750↑.

2. **GLM-5.4** (Z.ai, Nov 23): 750B; 28 layers looped twice with gated residual blending; claims 2T–3T-class intelligence; API live for Coding Plan subscribers; open weights pending safety review.

3. **SenseNova-Loop-9B** (Nov 18, Apache 2.0): smaller-scale loop transformer from prior cycle.

4. **LoopFill** (inference-time technique, prior cycle): 5.85× speculative decoding speedup via loop reuse.

JP/CN framing: 「不堆参数只堆深度」 ("pile depth, not parameters") — resonating in CN developer communities on Zhihu and Juejin as a cost-efficiency narrative.

→ [thinkingmachines.ai/inkling-2-mini](https://thinkingmachines.ai/news/inkling-2-mini/) · [simonwillison.net/GLM-5.4](https://simonwillison.net/2026/Nov/23/glm-54/) · [HF Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

---

### `weight-space-programming` NEW (resurfaces) · since 2026-11-24

Previously introduced Sep 30, dropped Nov 13. Resurfaces with two production-ready frameworks:

**WeightCode (arXiv:2611.25476)**: Frozen LM writes executable programs that install new computations directly into trained weights — no gradient pass. 0% → 99.8% command composition; 0% → 98.4% new robot actions; +8.84–17.62 ImageNet accuracy points. Programs transfer 83–110% of full fine-tune gains across independent networks.

**WeightLoop (arXiv:2611.07319)**: Converts experimental feedback into persistent model updates via WSP; weather forecast RMSE −13.28% from modifying 4 output-bias parameters. Practical engineering use case: online model adaptation without retraining infrastructure.

Practical implication: agents that improve their host model at runtime, with no GPU required at adaptation time.

→ [arXiv:2611.25476](https://arxiv.org/abs/2611.25476) · [arXiv:2611.07319](https://arxiv.org/pdf/2611.07319)

---

### `coevobench-rsi-early-plateau` NEW · since 2026-11-24

CoEvoBench (Zhejiang U / Alibaba / SJTU, arXiv:2611.27116, Nov 20): LLMs as researchers co-evolving both the model and the benchmark harness simultaneously, across 5 agentic domains. Key finding: the first improvement step delivers ~75% of total achievable gain; in 25 of 28 improving runs, the first rise was the largest. After that, RSI stalls. Bottleneck: "turning feedback from an improved system into the next improvement cycle." Works on interactive tasks; rarely succeeds on complex long-horizon coding. Directly constrains the "fast takeoff via recursive self-improvement" scenario.

→ [arXiv:2611.27116](https://arxivsignals.io/papers/2611.27116)

---

### `motion-mamba-physical-humanoid` NEW · since 2026-11-24

Motion Mamba 2.0 (Peking U, arXiv:2611.29897, Nov 23, HF 171↑): Mamba SSM-based root-body diffusion model deployed on Unitree G1 humanoid robot in production. Persistent Content Memory (PCM) stores compressed Mamba recurrent states + text features across diffusion steps. RTX 4090: 1,685ms → 276ms inference (6.14× speedup). Accurate terminal control over rollouts up to 39.52 seconds; sequential text-guided action execution demonstrated on physical hardware.

→ [arXiv:2611.29897](https://arxiv.org/abs/2611.29897)

---

### `shirudo-ebpf-agent-runtime-defense` NEW · since 2026-11-24

Shirudo (OpenAI + Cisco, BSD-2, Nov 23): Open-source runtime where AI agents write signed, temporary eBPF programs that block specific exploit paths on live Linux systems — no reboot, no kernel patch. Architecture: Guardian agent analyzes CVE → writes eBPF shield → TPM-verified audit log. Blocked Java4Shell and a recent PHP flaw in testing. Security team can preview shield impact in dry-run before enforcing. Directly addresses `mcp-supply-chain-scale` ETUDE pattern: runtime shield can block post-install tool-update malware execution paths.

→ [openai.com/index/introducing-shirudo/](https://openai.com/index/introducing-shirudo/)

---

## Standing Stories

- **`frostbite-ai-designed-cpu-architecture`** (since 2026-11-20) — Agent swarms discovered interaction nets at ISA level, carried them through GDS; 4.59× perf/watt vs in-order baseline; Vine language; pre-silicon. Since last: nothing new.
- **`openai-healthcare-agents-production`** (since 2026-11-17) — CVS cleared months-long prior-auth backlog in a weekend using agents; $0.085/task on HealthAdminBench; 20+ healthcare plugins; CVS open-sourcing governance blueprint. Since last: nothing new.
- **`anthropic-enterprise-revenue-trajectory`** (since 2026-10-14) — IPO closed $97/share Day 1; $107.3B raised; enterprise pricing reset live post-quiet-period; Q3 $17B ARR (+12× YoY). Since last: nothing new.
- **`mercor-agent-evaluation-enterprise`** (since 2026-11-17) — $750M / $20B valuation; $2B+ ARR; custom enterprise agent benchmarking as standalone infrastructure category; Nvidia/Salesforce/Zoom corporate validation. Since last: nothing new.

*Dropped: `open-weight-supply-chain-neuron-backdoor` — 3rd consecutive no-update cycle (NEW Nov 13 → standing Nov 17 → standing Nov 20 → drop). Will resurface as NEW if neuron backdoor replication or deployed mitigation is documented.*

---

## Repos & Releases

| Project | Version | Date | Note |
|---|---|---|---|
| Inkling-2-Mini | — | Nov 20 | Apache 2.0; loop transformer; 26.4B/3.4B active; Ollama-ready |
| SenseNova-Loop-9B | — | Nov 18 | Apache 2.0; smaller loop transformer |
| GLM-5.4 | — | Nov 23 | 750B loop transformer; API live; open weights pending |
| OpenCode | v2.4.0 | Nov 23 | Desktop browser + Automations (cron/MCP event triggers) |
| Claude Code | v2.1.331 | Nov 24 | Code Mode on cloud; MCP hang fix |
| Agent Plugins | 1.0.0 | Nov 24 | Plugin spec stable |
| Shirudo | — | Nov 23 | BSD-2; eBPF runtime agent defense; OpenAI + Cisco |
| OKF | v0.9.0 | Nov 21 | Write protection + change history |
| Graphiti | v0.32.1 | Nov 24 | Embedded Neo4j; Kuzu removed (breaking) |
| OntoBricks | v0.9.3 | Nov 21 | Hierarchy IRI scope; Graph Chat 8K token budget |
| WeightCode | — | Nov 2026 | arXiv:2611.25476; WSP production framework |
| WeightLoop | — | Nov 2026 | arXiv:2611.07319; online model adaptation via WSP |
| Motion Mamba 2.0 | — | Nov 23 | arXiv:2611.29897; deployed on Unitree G1 |

---

## On the Horizon

**MCP Skills/Tasks/Elicitation entering production**: Three new MCP primitives went GA or beta this cycle. Watch for server-side skill registries becoming a distribution channel for agentic capability — and a new attack surface (see ETUDE).

**BenchLM volatility**: Three of five top-5 slots changed in one week. DS V4.1 Flash at #1 is a quantized flash variant displacing full models. Expect continued shuffle as loop transformer variants hit the leaderboard.

**Anthropic post-IPO enterprise pricing reset**: Now past the quiet period. Watch for contract renegotiations in Q4 enterprise cycles given MAI's 2–79× cost advantages and the "tokens not headcount" framing from the Anthropic study.

**Amazon/Decart regulatory clearance timeline**: Deal signed Nov 23; DOS software + team acquisition means Trainium viability clock is now ticking. Watch for Trainium-native model releases in H1 2027.

**Shirudo + ETUDE interaction**: Shirudo provides eBPF runtime blocking of post-install malicious tool execution — direct mitigation for the ETUDE attack pattern. Watch for harness adoption and whether the 7 affected frameworks incorporate Shirudo or equivalent.

---

## Portfolio Drift

Tracking themes with 3+ appearances across recent cycles (candidates for `topics.yml` amendment):

| Theme | Cycles present | Slug(s) | Recommendation |
|---|---|---|---|
| Loop transformer architectures | 3 (Nov 13, Nov 20, Nov 24) | `loop-transformer-commercial-wave`, `open-weight-geopolitics` | Consider adding `loop-transformers` as a dedicated topic to track commercial deployments, inference benchmarks, and the 「不堆参数只堆深度」 CN developer narrative |
| Weight-space programming / no-gradient adaptation | 3 (Sep 30, Nov 20, Nov 24) | `weight-space-programming`, `llm-self-weight-rewriting` | Consider adding `weight-space-adaptation` to track WSP, Self-WSP, and derivative frameworks as this becomes an engineering toolkit category |
| Agentic attacks in production | 3 (Nov 13, Nov 17, Nov 24) | `mcp-supply-chain-scale`, `exploit-agent-autonomous-patch-to-exploit` | These two slugs have overlapping coverage; consider merging into a single `agentic-attacks-production` topic with explicit sub-tracks for supply chain vs runtime exploitation |

---

*2026-11-24 · insights-engine · hands-on AI engineering leader digest*
