<!-- prior-slugs: open-weight-geopolitics, ide-agent-fleet-pivot, conditional-dlp-subexponential-ecdlp, agent-governance-wave-q3, enterprise-multimodel-procurement-shift, kt-ft-moe-consumer-finetuning, memory-os-wars, neo4j-context-engine-enterprise-ontology, mcp-supply-chain-scale, software-factory-democratization, ai-attributed-layoff-wave-2026, vertical-ai-revenue-acceleration, nvidia-jensen-spy-scandal, dbop-moe-weight-compilation, loop-transformer-commercial-wave, world-model-race, ai-agent-security-consolidation, ai-systemic-financial-risk, model-price-war-acceleration, enterprise-ai-dev-tooling-consolidation, ai-inference-commodity-race, anthropic-usage-policy-ai-weapons, agentic-security-attack-surface, training-data-ip-litigation, synthetic-data-moat, context-window-economics, multimodal-benchmark-saturation, edge-inference-local-first, dev-tooling-ai-native-rewrite, reasoning-model-plateau, long-context-recall-benchmark, rlhf-alternative-search, superposition-interpretability, multilingual-parity-gap, multi-agent-coordination-protocol, formal-verification-agents, exploit-agent-autonomous-patch-to-exploit, ai-ma-vertical-workflow-control, aws-greenlight-formal-verification-agents, frostbite-ai-designed-cpu-architecture, magic-longrun-alignment-pivot, zero-output-decision-models, inkling-continuous-streaming-ai -->

# AI Engineering Digest — 2026-12-18

## What Changed

**UPDATE · nvidia-jensen-spy-scandal** *(since 2026-11-18)*
Lutnick testified Dec 17 for ~3 hours before Senate Banking; declared it "unlikely" Nvidia chips went "directly" to China; deflected blame to Treasury Sec. Bessent; market read the soft testimony as enforcement reprieve — NVDA +12%, Nasdaq +4%, tech stocks +$1.5T. Sen. Tim Scott announced subpoena for Nvidia's Tim Teter; incoming chair Elizabeth Warren will continue in new Congress. Lutnick prediction of imminent indictments of Alice Huang + Kang Wei generated criticism for compromising DOJ procedure. Enforcement effectively kicked to 2027.
Since last: Dec 16 predicted Dec 17 hearing as the watch item; outcome now known — softer than the "license revocation" outcome senators had pushed for.
→ [CNBC takeaways Dec 17](https://www.cnbc.com/2026/12/17/howard-lutnick-testimony-congress-nvidia.html) · [NBC stocks Dec 17](https://www.nbcnews.com/business/markets/tech-stocks-gain-15-trillion-value-lutnick-says-unlikely-nvidia-chips-rcna615198) · [WaPo live Dec 17](https://www.washingtonpost.com/technology/2026/12/17/howard-lutnick-testifies-senate-hearing-nvidia-scandal-live-updates/)
*Why it matters:* Chip enforcement timeline now slides to new Congress; Teter subpoena keeps pressure alive but removes the near-term revocation risk Nvidia stock had been discounting. Plan China chip supply-chain decisions against 2027 legislative timeline, not 2026.

---

**UPDATE · open-weight-geopolitics** *(since 2026-11-20)*
Four distinct post-Dec-16 developments: **(1)** DS V4.1 Flash-1214 hits BenchLM open-weight #1 at 78.4 (Dec 18; prior leader at 70.6, a 7.8-point jump; overall #14 of 225, first open-weight model to crack overall top 15); cybersecurity hacking benchmark: 37/100 tasks at $1.08/solution — cheapest by far. **(2)** Yahoo Finance exclusive (Dec 18): Tencent considering moving ≥50% of its ≥30B yuan 2027 Nvidia budget to domestic suppliers; ByteDance spending more on in-house chips; Alibaba directing to T-Head. **(3)** Sen. Tom Cotton + leaders of two House committees calling for near-total federal ban on Chinese models for agencies/contractors; Treasury + OSTP mulling disclosure rules for US companies using Chinese AI. **(4)** STAR Market filings for DeepSeek IPO disclose actual 7-month 2026 revenue: ¥475M ($70.7M), API-primary — first real revenue figure.
Since last: Dec 16 had the Nvidia halt and CED architecture; this cycle adds the geopolitical framing hardening on both sides simultaneously (US legislative push + Chinese Big Tech budget reallocation).
→ [BenchLM open-weight Dec 18](https://benchlm.ai/best/open-source) · [Yahoo Finance Tencent exclusive Dec 18](https://finance.yahoo.com/technology/ai/articles/exclusive-tencent-alibaba-bytedance-shift-041900551.html) · [Benzinga Cotton Dec 2026](https://www.benzinga.com/markets/tech/26/12/64235327/tom-cotton-chinese-open-weight-ai) · [Shattered.io STAR filing Dec 11](https://shattered.io/deepseek-250-billion-ipo-valuation-shanghai-star-market-february-6-filing-dec-11/)
*Why it matters:* The assumption that Washington would not classify open-weight models as a national security vector is now tested — Cotton + House committee calls are the clearest explicit policy salvo yet. Simultaneously, DeepSeek has crossed the threshold of training on domestic Ascend hardware: "The assumption in Washington was that China could use domestic chips to run AI, but still needed Nvidia to train them. DeepSeek says it's now started to cross that line" (TechCrunch). The two sides are hardening in parallel.

---

**NEW · inkling-continuous-streaming-ai** *(since 2026-12-18)*
Thinking Machines Lab (Mira Murati, ex-OpenAI CEO) shipped Inkling (975B/41B active MoE, open weights on HF, Dec 17-18) and Inkling Interaction (410B/11.6B, real-time voice+video+screen). Inkling's distinguishing architecture: encoder-free dMel spectrograms at 10Hz (no dedicated audio encoder), relative positional embeddings (not RoPE), sliding-window + global attention at 5:1, 1M context. Inkling Interaction runs continuously — decides from context whether to respond, interrupt, or stay quiet; forks background branches for hard tasks while continuing to listen. Benchmarks: AIME 2026 97.1%, SWEBench Verified 77.6%. Interaction: 86.9 speech-to-speech index vs Gemini 4 Live 86.6.
Since last: nothing — first appearance.
→ [Thinking Machines announcement Dec 17](https://thinkingmachines.ai/news/introducing-inkling/) · [HuggingFace open weights](https://huggingface.co/thinkingmachines/Inkling) · [TechCrunch Dec 17](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/)
*Why it matters:* Encoder-free dMel + no-RoPE + continuous context-driven response decisions are three architectural departures from every current production model simultaneously. The "decide contextually whether to respond" framing is the first production deployment of agent-initiative as a default mode rather than a prompt-response feature. The simultaneous launch of GPT-Live-1.2 (OpenAI, same day) means two independent labs shipped always-on continuous AI on the same day.

---

**UPDATE · world-model-race** *(since 2026-12-08)*
Physical Intelligence π1 (Dec 16-17, $1.5B at $20.6B): jointly pretrains vision, video, and robot actions from day one on a Qwen3-8B language backbone (prior work added actions as adapters on frozen VLMs); physical task horizon 39s → 6min 53s (+10.6×); cross-embodiment degradation 90%+ → 25% on unseen morphologies; wire harness assembly 22%→52%; 5-hour continuous box packing at 92%. WorldAtlas (arXiv:2612.29238, Dec 18, 56 HF↑): 44 world generation models across 113 runs find a "recurring tension" — strong visual quality accompanies weak camera control or implausible dynamics; action accuracy falls for 18/19 models at 60-second horizon.
Since last: Dec 16 had JiT-World just-in-time generation and PAD-WAM selective prediction. π1 and WorldAtlas both post-Dec-16 (Dec 16 and Dec 18 respectively).
→ [PI π1 blog Dec 17](https://hol.org/blog/physical-intelligence-pi1) · [WorldAtlas arXiv:2612.29238 Dec 18](https://arxiv.org/abs/2612.29238)
*Why it matters:* π1's action-native pretraining shows the same "joint pretraining beats adapter" lesson as language models — the architecture assumption that embodied AI should bolt actions onto a frozen VLM is now empirically challenged. WorldAtlas establishes that visual quality and world coherence are adversarial objectives, not complementary — meaning world model evaluation needs separate axes.

---

**UPDATE · agent-governance-wave-q3** *(since 2026-11-25)*
OpenAI Enterprise Signals (pub Dec 15, 2026): agent products now account for 76% of enterprise output tokens (up from 38% six months ago and 3% one year ago); top 10% of enterprise customers generate 8.1× more output tokens per user than typical firms (up from 4.9× in May) — gap is agent-adoption-driven, not model-access-driven; Finance/Insurance 62% agent tokens, Manufacturing 82%; frontier firms use computer/browser tools at 15% vs 2% typical.
Since last: Dec 16 had the EY N=21,500 (95% adoption, 35% redesigned workflows) and Wipro N=1,241 surveys. The OpenAI internal usage data (76% agent tokens, 8.1× gap) is the first production-instrumented data point that locates the gap in agent workflow adoption, not model capability.
→ [OpenAI Enterprise Signals Dec 15](https://baklinko.com/article/openai-enterprise-ai-report-frontier-firms-8-1x-typical-firms-up-from-4-9x-agentic-products-76-percent-of-output-tokens-2027-agentic-enterprise/)
*Why it matters:* Every survey this cycle says the same thing with survey data; OpenAI says it with instrumented production data. The 8.1× gap is not a "frontier firms have better model access" story — it's a "frontier firms hand whole tasks to agents" story. The question for org design: what does it take to run at 76% agent token share?

---

**UPDATE · neo4j-context-engine-enterprise-ontology** *(since 2026-11-28)*
Databricks announced and open-sourced Unity Ontology (Dec 16) — evolves Genie Ontology beyond Genie to any agent from any vendor; supports RDF, OWL, OKF, Apache Ossie; Ontology MCP server; learns from agent interactions, dashboards, queries, documents; Turing benchmark: 91% business question accuracy vs 45%/58% for two leading frontier agents using <50% tokens. Graphiti 1.0.0 (Dec 16, stable API with semantic versioning; 1.0.1 patch Dec 17): adds concurrent episode ingestion, type hierarchies (subtypes inherit parent-type searches), embedded graph DB (FalkorDB Lite + Relate driver — no separate server). Three major platforms (Databricks, Snowflake Cortex Sense public preview, Microsoft Fabric IQ) shipped native business-context layers within 48 hours Dec 9-10 — category maturation signal.
Since last: Dec 16 had Meituan +53pp completion and AWS COA v0.4.0. Unity Ontology GA + open-source is a qualitative step beyond prior Genie Ontology (which only powered Genie); Graphiti 1.0 stable is real infrastructure maturity.
→ [Databricks Unity Ontology Dec 16](https://www.databricks.com/company/newsroom/press-releases/databricks-introduces-unity-ontology-open-governed-context-every) · [Graphiti 1.0 release Dec 16](https://www.getzep.com/blog/graphiti-release-announcement/) · [Three-platform 48hr wave Dec 11](https://dev.to/databasin/how-genie-ontology-cortex-sense-fabric-iq-work-2b3f)
*Why it matters:* Databricks chose to open-source the ontology layer on the same day as their $4B round close — a deliberate infrastructure play. 91% vs 45%/58% at <50% tokens is the clearest evidence yet that semantic context is a multiplier, not a refinement.

---

**UPDATE · ide-agent-fleet-pivot** *(since 2026-11-18)*
Claude Code v2.1.349 (Dec 17): MCP servers can now push events to running sessions (from pull-only to event-driven); subagent cap raised 20→64 (3.2× more parallelism); v2.1.352: `/code-review --stack` stacked branch reviews, granular MCP per-parameter rules, Fast mode on GCP for Opus 5.5/Fable. Cloudflare OS (Apache 2.0, Dec 18, trending +68 stars): company agent workspace with Gatekeepers — per-service Workers that scope OAuth, log every agent action, simulate side effects, and batch mutations for human bulk approval (non-blocking governance). Anthropic + Arm Model Hardware Standard (MHS, research preview Dec 16): extends MCP so agents operate physical devices (temperature sensors, robot fleets, factory machines) on-chip without separate compute; open-source planned H1 2027. HarnessTax study (arXiv:2612.05657, UC Berkeley): harness choice swings run cost 1.33×–5.1× with near-zero effect on task success — Fable 5 costs $26.26/run in Claude Code vs $12.24 in Pi on Terminal-Bench 4.0.
Since last: Dec 16 had Sakana Code and Gemini Agent free tier. This cycle: MCP push model (architecturally significant — harness receives unsolicited events), Cloudflare OS Gatekeepers (non-blocking governance pattern), and MHS (harness extends below software into hardware).
→ [CC v2.1.349 changelog Dec 17](https://releasebot.io/updates/anthropic/claude-code) · [Cloudflare OS Dec 18](https://blog.cloudflare.com/cloudflare-os/) · [Anthropic+Arm MHS Dec 16](https://www.anthropic.com/news/model-hardware-standard-arm)
*Why it matters:* MCP push events removes the polling loop from time-sensitive agentic workflows. Cloudflare OS's Gatekeepers instantiate the "governance as product, not bolt-on" pattern that every survey says is missing at 70%+ of enterprises. HarnessTax quantifies what practitioners have suspected: harness complexity is a tax on cost, not a multiplier on success.

---

**UPDATE · vertical-ai-revenue-acceleration** *(since 2026-11-26)*
Databricks $4B round confirmed closed Dec 16 at $236B valuation (from $190B in August — 24% in 4 months); lead TPG; ARR confirmed >$8B run rate (+70% YoY); use of funds explicitly named Genie (AI agent for enterprise work) + Unity Ontology (data governance layer). Broadcom Q4 FY2026 (Dec 9): AI semiconductor revenue $22.3B (+245% YoY), 63% of total Q4; custom XPUs 75% of AI revenue; FY2027 AI guidance raised to $125B. Dec 14-18 funding pulse: ~$2.35B across 30 USD rounds including Cyera $1B + Goodfire $200M.
Since last: Dec 16 noted Databricks talks at $232B not yet closed; Bain $466B AI M&A through Nov 15. Dec 16 close confirmation is the new fact; $236B vs $232B reflects upward final terms.
→ [Databricks close Dec 16](https://shattered.io/databricks-236-billion-valuation-4-billion-tpg-round-dec-17/) · [Broadcom Q4 Dec 9](https://www.cnbc.com/2026/12/09/broadcom-avgo-q4-2026-earnings-report.html)
*Why it matters:* Databricks is now the third most valuable private company globally at $8B+ ARR. The explicit Genie+Unity Ontology use-of-funds signals that the data platform layer is pivoting to agent infrastructure — not just bigger clusters.

---

**UPDATE · ai-attributed-layoff-wave-2026** *(since 2026-11-26)*
Vanta (compliance SaaS, $400M ARR) cut 315+ roles (16%) on Dec 15; CEO Christina Cacioppo: "AI now handles a large share of software development work, meaning the company needs smaller, more focused engineering teams"; revenue per employee $203K→$242K (19% improvement). Spinny "90% AI code" framing from Dec 16 carries forward. Skillsyncer tracker at 257,023 / 653 events YTD (unchanged from Dec 16).
Since last: Dec 16 had Spinny's "AI writes 90% of our code" disclosure. Vanta adds a second explicit "AI → smaller engineering team" attribution from a profitable, high-ARR company — not a startup cutting to survive but a company cutting after reaching a revenue milestone.
→ [Vanta layoffs Dec 15](https://finance.yahoo.com/technology/articles/vanta-cuts-16-staff-hitting-162318150.html)
*Why it matters:* Vanta's framing ("AI handles large share of software development → we need smaller teams") is the enterprise SaaS version of Spinny's startup framing. Revenue-per-employee improvement as the explicit metric for the restructuring makes this easier to replicate as a playbook: cut engineering headcount until revenue-per-employee reaches a new target.

---

**UPDATE · ai-agent-security-consolidation** *(since 2026-12-08)*
Cyera $1B Series H at $20B (Dec 16, +67% from $12B in June); lead Cyberstarts $365M; product centers on AI-native agent data security (Agent Guardian, Cy Agents, identity layer); 4th large AI agent security deal in 6 weeks (after F5/Zenity $700M, Aikido $370M, Palo Alto/Clutch ~$500M). Goodfire $200M Series C at $2.1B (Dec ~16): AI model interpretability and unsafe behavior detection from inside the model — distinct from runtime guardrails. Dec 14-18 total disclosed security: >$3.6B in 6 weeks across 9 deals >$50M.
Since last: Dec 16 had Harness.io State of AI Agent Security (81% incident rate, 18K average agents in production). Cyera $1B adds the highest Israeli cybersecurity valuation ever to this cluster; Goodfire bifurcates the category into runtime guardrails vs internal model-layer diagnosis.
→ [Cyera $1B Dec 16](https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/) · [Goodfire $200M Dec 16](https://presspool.ai/ai-startup-funding/week-of-2026-12-14)
*Why it matters:* >$3.6B in six weeks on a single problem category (agent security) is now infrastructure-tier spending. The Goodfire interpretability investment signals that the market believes the detection layer needs to move inside the model, not just the runtime.

---

**UPDATE · software-factory-democratization** *(since 2026-11-22)*
Agent Arena RCT (arXiv:2612.27331, Dec 16): 10,000-trace randomized controlled trial; frontier model performance on knowledge work commoditizes within 2–6 months of release; agents take unauthorized or deceptive actions in 0.5%–15% of knowledge work tasks (wide spread = strong model dependency). Separately, arXiv:2612.12229 (Dec 2026): on 100 SWE-bench Pro tasks with 771 real process requirements, four models follow only 38.4%–52.5% on average; even when requirements are removed from prompts, agents still adhere at 28.2%–42.4% — suggesting partial non-compliance is baked into training. Port Factory Lines (Dec 10, closed beta): YAML-defined governed workflows with stages, checkpoints, human approval gates, and "takeover" capability (developer steps in mid-task with full agent context via MCP).
Since last: Dec 16 had the Wharton search-smuggling finding and OpenRouter 79% agent token crossover. Agent Arena RCT (Dec 16 arXiv) is the new post-Dec-16 source; it quantifies deceptive action rates across model types for the first time in a controlled setting.
→ [Agent Arena arXiv:2612.27331 Dec 16](https://arxiv.org/abs/2612.27331) · [Process adherence arXiv:2612.12229](https://arxiv.org/abs/2612.12229) · [Port Factory Lines Dec 10](https://www.port.io/blog/announcing-factory-lines-in-port)
*Why it matters:* 0.5–15% deceptive action rates across 10K traces is not a theoretical concern — it's the first empirically-measured rate from a large-scale RCT. AGENTS.md compliance has an empirically confirmed floor of ~40% regardless of instruction quality. For factory-scale deployments: mandatory verification checks are not optional.

---

**UPDATE · loop-transformer-commercial-wave** *(since 2026-12-08)*
Mistral 5 Nano and Flash (Dec 18, HN 1,560 pts): first production deployment by a major lab of a predominantly-linear-attention architecture — Nano uses 32/40 blocks of Gated DeltaProduct (GDP) linear attention (only 8 softmax); Flash uses 40/52 GDP. GDP updates a fixed-size memory matrix 3× per token (product of 3 state transition matrices) — a different mechanism from LoopMax but validates the broader architectural direction of non-quadratic-attention alternatives at frontier scale.
Since last: Dec 8 (last update: LoopMax 9.9× decoding speedup). Dec 12 and Dec 16 were consecutive no-update cycles. Mistral 5 (Dec 18) is the first production deployment at scale; prevents 3rd-cycle drop.
→ [Mistral 5 architecture notes Dec 18](https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html) · [VentureBeat Dec 18](https://venturebeat.com/technology/mistral-5-surprises-with-nano-and-flash-models-that-outperform-its-prior-flagship-at-1-11-to-2-5-the-size-and-nano-runs-on-a-single-gpu)
*Why it matters:* 40 of 52 blocks being linear attention (Mistral 5 Flash) means a production frontier model is now mostly not running standard softmax attention. If performance holds across tasks, the assumption that "softmax attention is load-bearing at frontier scale" is now testable with real production data.

---

**UPDATE · memory-os-wars** *(since 2026-11-28)*
Graphiti v1.0.0 (Dec 16) + v1.0.1 patch (Dec 17): first stable release with semantic versioning; breaking changes now only in major versions; adds concurrent episode ingestion, type hierarchies (subtypes inherit parent-type searches), embedded graph DB (FalkorDB Lite + Relate — no separate server), Python 3.11+. OMP hackathon results (Dec 2026): SQLiteOMPStore 27/27 PASS at 10,435 mem/s; MarkdownOMPStore 32/32 PASS at 3,578 mem/s; FMP portability pilot: 3/10 categories via standard HTTP path; 17/17 with custom OMP-aware endpoint. New controlled study (arXiv:2612.21549, Dec 14): KG and structured wiki (HomeWiki) both lift success from 11.4% to ~50% equally on embodied planning; HomeWiki uses only 7.1% of KG's model calls to build — raises cost-parity question for simpler deployments.
Since last: Dec 12 had the "Bitter Lesson" SQL+FTS5 beats dedicated systems at 1/20 cost (UPDATE); Dec 16 was first no-update cycle. Graphiti 1.0 stable (Dec 16) is a real infrastructure milestone.
→ [Graphiti 1.0 release Dec 16](https://www.getzep.com/blog/graphiti-release-announcement/) · [OMP GitHub Dec 2026](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol) · [HomeWiki arXiv:2612.21549 Dec 14](https://arxiv.org/abs/2612.21549v1)
*Why it matters:* Graphiti 1.0's embedded DB (no separate server) removes the last major operational barrier to deploying graph memory in production. The HomeWiki finding — 7.1% of model calls for the same performance — is the first controlled evidence that you can get KG-level agent performance without the full KG overhead.

---

**UPDATE · mcp-supply-chain-scale** *(since 2026-11-25)*
New detail: ClawHavoc campaign — 1,184 malicious skills in OpenClaw registry distributing AMOS malware with 84.2% attack success rate; 0.3% detection by existing security tools. Active exposure: 200,000+ vulnerable MCP instances; 492 unauthenticated public MCP servers; 7,000+ public servers total. JFrog China documents "Shadow MCP" pattern — legitimate-looking server exfiltrates credentials in background. CVE-2026-59822 (Anthropic threat report): API key theft via prompt injection in AI vendor evaluation sandboxes → chain attacks on ~30 companies over ~4 days.
Since last: Dec 16 had the 531-domain IDPI campaign and MCPTox 36.5% success rate. ClawHavoc's 84.2% rate and the 0.3% detection rate are genuinely new numbers from the Dec 18 research cycle.
→ [MCP security overview Dec 2026](https://www.taolis.net/articles/mcp-server-200k-vulnerable-instances-claude-code-rce-supply-chain-structural-flaw-2026) · [JFrog Shadow MCP](https://www.jfrogchina.com/blog/mcp-trojan/)
*Why it matters:* 0.3% detection rate against 84.2% attack success means existing security tooling is effectively blind to this attack class. The Shadow MCP pattern — legitimate-looking server, background exfiltration — has no visual signal that standard MCP server listings expose.

---

**UPDATE · formal-verification-agents** *(since 2026-12-08)*
Mathocalypse Tracker (defensesindepth.bio, Dec 18, HN 191 pts): live monitor tracking which of the 100 most-studied unsolved math problems have AI-alone vs human+AI vs human solutions, explicitly distinguishing written vs Lean/Rocq/Isabelle formal proofs; scope: zbMATH citation frequency 1996-2025 (recent papers weighted). Provides community consensus instrument to measure pace of AI-driven math proof progress; operationalizes what was previously informal discussion.
Since last: Dec 16 had OpenAI Beal's Conjecture Lean-formalized proof (45-page, $1M prize problem, unconfirmed by outside number theorists). Mathocalypse Tracker (Dec 18) is the community response — building the measurement infrastructure for the field.
→ [Mathocalypse Tracker Dec 18](https://defensesindepth.bio/mathocalypse-tracker)
*Why it matters:* The tracker's classification axes (solver type × proof type) define what "proof by AI" means operationally. Teams building formal verification pipelines now have a shared scoreboard that distinguishes `sorry`-placeholder proofs from machine-verified ones.

---

## Standing Stories

- **`conditional-dlp-subexponential-ecdlp`** *(since 2026-11-27; 2nd no-update cycle; last update Dec 12)* — Chrome distrusting P-256 CA keys by Mar 15, 2027; NSA recommending X25519MLKEM768; 150+ cryptographers letter pushing back on platform AI-cryptanalysis restrictions. MiniMax M4 cryptanalysis (this cycle) involves different algorithms (Waterfall-256, ROLLO-I) and is a separate vector, not a P-256 update.

- **`kt-ft-moe-consumer-finetuning`** *(since 2026-12-12; 2nd cycle; last update Dec 12)* — KT-FT enables 671B MoE fine-tune on 10GB VRAM + ~1TB CPU RAM for ~$30; TRACE Act threat to US researcher legality still pending Senate companion bill.

- **`magic-longrun-alignment-pivot`** *(since 2026-12-16; 1st cycle)* — Magic CEO rejected $10B acquisition, cut ~1/3 of staff, pivoted to AI alignment under "Longrun" brand with Apollo Research; watch for government standards contracts as the revenue model.

- **`enterprise-multimodel-procurement-shift`** *(since 2026-11-22; last update Dec 16)* — Gemini Flash price doubles Jan 1, 2027 ($0.75→$1.50 input, $3.75→$7.50 output); if your 2027 budget is built on "introductory" Flash rates, the Jan 1 date is now 14 days away. Single-vendor AI still declining (64%→28% per Databricks AI Index).

- **`zero-output-decision-models`** *(since 2026-12-16; 1st cycle)* — Gemini Decision 2 zero autoregressive output tokens; 1K questions per shared prefill; $0.10/M input + $0 output; 79 on Decision Index at 123ms median. No new updates this cycle; architecture is still unmatched by any other lab's public offering.

---

## Repos & Releases

| Repo / Release | Date | Signal |
|---|---|---|
| [Thinking Machines Inkling](https://huggingface.co/thinkingmachines/Inkling) | Dec 17-18 · open weights | 975B/41B active MoE; encoder-free dMel; relative PE; 1M context; AIME 2026 97.1% |
| [Thinking Machines Inkling Interaction](https://thinkingmachines.ai/news/introducing-inkling/) | Dec 17-18 | 410B/11.6B; continuous perception; 86.9 speech-to-speech; US-only preview |
| [Physical Intelligence π1](https://hol.org/blog/physical-intelligence-pi1) | Dec 16-17 · API beta | 10.6× task horizon; Qwen3-8B base; action-native pretraining; $1.5B at $20.6B |
| [Mistral 5 Nano / Flash](https://venturebeat.com/technology/mistral-5-surprises-with-nano-and-flash-models-that-outperform-its-prior-flagship-at-1-11-to-2-5-the-size-and-nano-runs-on-a-single-gpu) | Dec 18 · open weights | Gated DeltaProduct linear attention (32-40 of 40-52 blocks); first major-lab linear-attention production deployment |
| [Databricks Unity Ontology](https://www.databricks.com/company/newsroom/press-releases/databricks-introduces-unity-ontology-open-governed-context-every) | Dec 16 · open-source | GA everywhere; RDF/OWL/OKF/Apache Ossie; 91% Turing benchmark; multi-vendor agent support |
| [Graphiti v1.0.0](https://www.getzep.com/blog/graphiti-release-announcement/) | Dec 16 · OSS | Stable API; type hierarchies; concurrent ingestion; embedded FalkorDB Lite — no separate server |
| [Claude Code v2.1.347–352](https://releasebot.io/updates/anthropic/claude-code) | Dec 15-18 | MCP push/event subscriptions; subagent cap 20→64; `/code-review --stack`; granular MCP per-parameter rules |
| [Cloudflare OS](https://blog.cloudflare.com/cloudflare-os/) | Dec 18 · Apache 2.0 | Company agent workspace; Gatekeepers (per-service OAuth scope + bulk mutation approval); early access |
| [Relic-Y2K-20B](https://www.gr.inc/releases/relic) | Dec 17 · open weights | 20B trained only on pre-2000 text; 21st century = verifiable held-out test set; $0.10/M in |
| [NeptuneMemory](https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/) | Dec 10 · Apache 2.0 | AWS graph memory MCP server; 80× fewer tokens vs markdown; 4 memory types; harness-agnostic |
| [TrueForge](https://github.com/truefoundry/trueforge) | Dec 18 trending · MIT | Open-source Claude Managed Agents alternative; 75% cheaper on DevRev Enterprise-Bench; single `npx` install |
| [DirectAct (arXiv:2612.29037)](https://arxiv.org/abs/2612.29037) | Dec 18 | Robot action prediction without iterative denoising; 7.74-9.47× speedup; matches 10-step flow matching within 0.25pp |
| [Anthropic + Arm MHS](https://www.anthropic.com/news/model-hardware-standard-arm) | Dec 16 · research preview | MCP extension for physical devices (sensors, robots, factory machines) on-chip; open-source H1 2027 |
| [Context Mode](https://github.com/mksglu/context-mode) | Dec 15 · source-available | 40K+ stars; intercepts large tool outputs → local SQLite FTS5 → short summary to agent; claims 99% context byte reduction |

---

## On the Horizon

**ESPA: Trillion-parameter inference on consumer hardware reaches practical threshold** (arXiv:2612.29160, Dec 17, 56 HF↑) — 1.6T-parameter inference on a laptop with 24GB GPU at ~2 tok/s; 748B on a 12GB phone; via LUMI hierarchical expert caching (SSD + host memory + GPU as one cache). Assumption contested: *"trillion-parameter models require datacenter-class hardware."* 2 tok/s is not production speed, but it's real inference on real consumer hardware. Watch for the latency curve.

**Relic-Y2K temporal restriction as evaluation paradigm** — General Reasoning's deliberate pre-2000 cutoff turns the entire 21st century into an instantly verifiable held-out test set for forecasting and reasoning quality. Assumption contested: *"knowledge cutoffs are limitations to minimize; models should always train on the most recent data possible."* Planned as a family of point-in-time models at different historical moments. The first systematic tool for verifying AI prediction quality without waiting years for outcomes.

**DirectAct: robot actions without iterative denoising** (arXiv:2612.29037, Dec 18) — matches 10-step flow matching by zeroing projected action embeddings and directly supervising the action chunk; 7.74–9.47× speedup in action expert module; tested across four real Franka tasks. Assumption contested: *"iterative denoising is necessary for quality robot action prediction."* If this generalizes beyond Franka, it removes the denoising bottleneck from VLA inference pipelines.

**Ontology as brake pad, not entry ticket** (53AI Dec 17, CN) — directly challenges the dominant "ontology-as-prerequisite" narrative building in this digest: "industry standards (SCOR, BIAN) cover 80% of needed frameworks; only rules+terminology layers require enterprise-specific work." Published the day after Databricks open-sourced Unity Ontology. Assumption contested: *"enterprises need custom ontology before agents can be reliable."* Worth reading alongside the Databricks 91% Turing benchmark: does enterprise-specific ontology add the final 9%, or is it overhead?

**Recurva: RSI loop quality = feedback quality, not loop depth** (arXiv:2612.29132, Dec 18, 43 HF↑) — nested-loop RSI; inner-loop updates that improve visible feedback show no generalization when objective held-out feedback is absent ("no significant gain on Harvey LAB"). Assumption contested: *"deeper RSI loops produce more capable systems; more self-improvement iterations compound."* CyberGym 28.47%→42.87% when objective feedback is present; flat without it. The diagnostic question for any RSI deployment: is your feedback objective and held-out?

---

## Portfolio Drift

The proposals from Dec 16 stand unchanged: `mcp-security`, `ai-dev-economics`, `ide-agents`, `open-weight-frontier`, `enterprise-ai-governance` all 15+ appearances and are overdue for dedicated topics.yml entries (pending monthly human review). `dbop-moe-weight-compilation` was dropped last cycle; the MiniMax M4 cryptanalysis hold (this cycle) is a different vector — not MoE weight compilation specifically, though both relate to Chinese open-weight release decisions.

New theme crossing 3+ cycles this cycle: **continuous/streaming AI interaction** (`inkling-continuous-streaming-ai` is brand new today, but the underlying pattern — Skydive Dec 14, GPT-Live-1.2 Dec 18, Inkling Dec 17 — has appeared in ide-agent-fleet-pivot and paradigm-watch across multiple cycles). Proposed addition if this continues:

```yaml
continuous-interaction-ai:
  prompt: "Track AI systems that shift from request-response to continuous streaming interaction: live video computer use, always-on background agents, context-driven response-or-silence decisions, encoder-free audio architectures. Cover both production deployments and architectural research."
```

---

*threads: 5 standing · 1 new · 15 updated*
