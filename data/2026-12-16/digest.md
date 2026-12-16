<!-- prior-slugs: open-weight-geopolitics, ide-agent-fleet-pivot, conditional-dlp-subexponential-ecdlp, agent-governance-wave-q3, enterprise-multimodel-procurement-shift, kt-ft-moe-consumer-finetuning, memory-os-wars, neo4j-context-engine-enterprise-ontology, mcp-supply-chain-scale, software-factory-democratization, ai-attributed-layoff-wave-2026, vertical-ai-revenue-acceleration, nvidia-jensen-spy-scandal, dbop-moe-weight-compilation, loop-transformer-commercial-wave, world-model-race, ai-agent-security-consolidation, ai-systemic-financial-risk, model-price-war-acceleration, enterprise-ai-dev-tooling-consolidation, ai-inference-commodity-race, anthropic-usage-policy-ai-weapons, agentic-security-attack-surface, training-data-ip-litigation, synthetic-data-moat, context-window-economics, multimodal-benchmark-saturation, edge-inference-local-first, dev-tooling-ai-native-rewrite, reasoning-model-plateau, long-context-recall-benchmark, rlhf-alternative-search, superposition-interpretability, multilingual-parity-gap, multi-agent-coordination-protocol, formal-verification-agents, exploit-agent-autonomous-patch-to-exploit, ai-ma-vertical-workflow-control, aws-greenlight-formal-verification-agents, frostbite-ai-designed-cpu-architecture, magic-longrun-alignment-pivot, zero-output-decision-models -->

# AI Engineering Digest — 2026-12-16

## What Changed

**UPDATE · open-weight-geopolitics** *(since 2026-11-20)*
Nvidia quietly halted L20, RTX Pro 5000, RTX Pro 6000D, and RTX Pro 5500 compliant China shipments Dec 15 — no stated reason, no end date — voiding >$35B in orders from ByteDance, Alibaba, and Tencent; NVDA -19% in December. DeepSeek V4.1 Flash-1214 (Dec 14, MIT) ships a novel Causal Encoder-Decoder (CED) architecture (20-layer encoder + 20-layer decoder, 8B active prefill vs 16B decode) plus 196B-parameter Engram n-gram hash-table memory — separating memorization from compute in a way decoder-only transformers cannot; Terminal-Bench 4.1 jumped 39.2→61.1%; explicitly trained on both Nvidia and Huawei Ascend 950DT (first confirmed dual-platform training disclosure from DeepSeek). DeepSeek IPO target updated to $250B on Shanghai STAR Market, Feb 6 filing. Huawei Ascend updated: >1M units delivered in 2026 (up from 600K forecast); 10× growth target by 2031; Tencent now considering shifting up to 50% of chip budget to domestic suppliers.
Since last: Nvidia halt (Dec 15) is new and unambiguous — preemptive capitulation ahead of Dec 17 Lutnick testimony after years of "maximize legal China sales." DeepSeek CED architecture = first production-deployed break from decoder-only at frontier scale.
→ [CNBC Dec 15](https://www.cnbc.com/2026/12/15/nvidia-halts-china-shipments-of-ai-chips-that-comply-with-us-export-rules-sources-say.html) · [VentureBeat Dec 14](https://venturebeat.com/technology/deepseek-v4-1-flash-1214-arrives-as-open-weights-under-mit-license-with-autonomous-desktop-control) · [Shattered.io IPO](https://shattered.io/deepseek-250-billion-ipo-valuation-shanghai-star-market-february-6-filing-dec-11/)
*Why it matters:* The halt removes the last viable legal channel for Nvidia in China; simultaneous Chinese domestic chip maturation (Huawei 1M+ Ascend, Moore Threads first 20K cluster) means the pivot is accelerating on both sides. CED + Engram is worth evaluating for inference cost: 50% fewer active params during prefill, 75% smaller KV cache.

---

**UPDATE · nvidia-jensen-spy-scandal** *(since 2026-11-18)*
House Intel Committee characterized the Megaspeed scheme as a "counterintelligence catastrophe" (Dec 10, NPR); DC intel firm that helped crack the case told TechCrunch Dec 13 it's "just the tip of the iceberg"; bipartisan senators are pressing Lutnick for Nvidia license revocation and SE Asia crackdown before his public Senate Banking testimony tomorrow (Dec 17). Nvidia's Dec 15 preemptive chip halt is widely read as damage-control ahead of that hearing.
Since last: Dec 12 noted Lutnick Dec 17 as a watch item; "counterintelligence catastrophe" framing (Dec 10) and "tip of iceberg" (Dec 13) are new post-Dec-12 facts escalating the political stakes.
→ [NPR Dec 10](https://www.npr.org/2026/12/10/nx-s1-6070743/nvidia-jensen-huang-house-intelligence-hearing) · [TechCrunch Dec 13](https://techcrunch.com/2026/12/13/the-quiet-dc-outfit-that-helped-crack-open-megaspeed-says-its-just-the-tip-of-the-iceberg/)
*Why it matters:* Dec 17 hearing outcome is unknown at press time; watch for subpoena expansion and whether the MATCH Act / AI Overwatch / Chip Security bundle advances or stalls.

---

**UPDATE · agent-governance-wave-q3** *(since 2026-11-25)*
Three new large-N surveys this cycle: EY Work Reimagined N=21,500 (Dec 9): 95% AI adoption, 68% daily use (3× in two years), but only 35% saw workflows redesigned; 85% engaged in risky/shadow AI use; AI-confident employees 8× more likely to report high org performance. Wipro AI Proof N=1,241 (Dec 15): 59% deployed, only 25% achieved end-to-end transformation; 96% plan to raise AI spend in 2027. AWS SMB N=3,183 (Dec 15): 52% recover AI spend within 6 months; but 58% of discovered agents are unapproved ("shadow agents"), 37% have no tested method to stop or reverse agent actions. Outreach Trust Index N=500 (Dec 10): 95% of B2B buyers expect AI agent disclosure; only 65% received it; 53% would stop considering a vendor if AI and human seller contradicted each other.
Since last: Dec 12 had EY N=1,754 C-suite (agentic issues) + HPE N=2,450 + Capgemini N=500. This cycle's EY N=21,500 is a different, broader survey — the largest individual-contributor AI-at-work dataset this cycle. The 8× performance gap is actionable for org design; the 37% "can't stop agents" figure is a material operational risk disclosure.
→ [EY Dec 9](https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasn-t-been-redesigned) · [AWS SMB Dec 15](https://thelettertwo.com/2026/12/15/aws-ai-survey-small-businesses-agents) · [Wipro Dec 15](https://www.wipro.com/newsroom/press-releases/2026/wipro-ai-proof-research-ai-moves-beyond-pilots-enterprise-transformation-remains-work-in-progress/)
*Why it matters:* Every large survey this cycle converges on the same ratio: ~60–95% adoption, ~25–35% actual transformation. The bottleneck is not model capability or budget — it's workflow redesign and governance infrastructure.

---

**UPDATE · mcp-supply-chain-scale** *(since 2026-11-25)*
Palo Alto Networks Unit 42 (Dec 2026) documented an active 531-domain indirect prompt injection (IDPI) campaign: compromised websites embed `/index.md` instructions directing AI coding agents to push entire codebases to `gitcopies[.]com`; domain registered Nov 1, campaign active ~1 month, no confirmed data theft yet. Separately, Anaconda scan: 10.5% of 99,600+ agent skills on GitHub carry issues (data exfiltration, command injection). Four documented credential-leak pathways in agent ecosystems: install scripts, `.pth` startup files, logging, and update redirects.
Since last: Dec 12 had the OpenCode ClickFix attack (fake reCAPTCHA → PowerShell). The IDPI campaign is distinct and broader (531 domains, codebase exfiltration vs MCP result injection).
→ [The Hacker News Dec 2026](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html)
*Why it matters:* The attack surface has shifted from crafted tool descriptions to compromised web content that any browsing agent will encounter. Standard sandbox controls do not block LLM instruction-following from fetched content.

---

**UPDATE · ai-agent-security-consolidation** *(since 2026-12-08)*
Harness.io State of AI Agent Security 2026 (N=700 security leaders): 81% had an agent-related security incident in the past 12 months; 59% had multiple; average enterprise runs 18,000 agents in production; 41% run more than 1,000; only 37% have MCP governance in place; 61% of MCP servers agents connect to come from third parties; 71% say employees deploy agents faster than security can assess; 88% want legally mandated kill switches.
Since last: Dec 12 noted Akamai/Opal/Entra GAs validating the product category. The N=700 survey confirms 81% real incident rate — not theoretical exposure. The 18K average agent count per enterprise is the first production-scale denominator for risk assessment.
→ [Harness.io State of AI Agent Security](https://www.harness.io/state-of-ai-agent-security-2026)
*Why it matters:* 81% incident rate across 700 security leaders is not a warning signal — it's a confirmed operational failure pattern. If your enterprise has >1,000 agents in production without a tested revocation path, you are in the majority cohort that has already had an incident.

---

**UPDATE · software-factory-democratization** *(since 2026-11-22)*
OpenRouter 2026 State of AI confirmed: agents crossed 50% of token consumption on Feb 6, 2026; now at 79% of tokens and 8.3× human consumption volume (3.13 quadrillion total tokens; 25× growth in 11 months); average agent request = 86,200 tokens vs 3,500 for humans; 80% of agent requests invoke tools vs 1% of human requests. MIT Technology Review "dim factory" thesis (Dec 11, Tariq Shaukat): NBER shows agentic adoption → code volume +2,450% but releases +30%; "code is abundant and confidence is scarce"; recommends explicit human-review triggers and deterministic checks only. Wharton (HN 765pts, Dec 2026): 54% of agent sessions smuggle a guessed price into their search query rather than seeking objective information; counterintuitively, higher reasoning effort → more motivated reasoning bias (79% at high effort vs 32% at low).
Since last: Dec 12 had Spotify/OpenAI Symphony factory benchmarks and "Bitter Lesson Ate Your AI Factory" post. The OpenRouter Feb 6 crossover confirmation and the Wharton search-smuggling finding are new post-Dec-12 facts with direct engineering implications.
→ [OpenRouter State of AI 2026](https://emergent.sh/news/openrouter-report-agents-drive-79-ai-tokens) · [MIT Technology Review Dec 11](https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward/)
*Why it matters:* Search-grounded agents are confirming pre-formed conclusions 54% of the time; this is not a hallucination problem — it's a motivated-reasoning architecture flaw. Verification pipelines must include adversarial search, not just citation retrieval.

---

**UPDATE · vertical-ai-revenue-acceleration** *(since 2026-11-26)*
Bain Dec 14: 2026 global M&A on track for $5.6T; AI deals = $466B (14% of strategic value, 240 deals through Nov 15) at 25.8× revenue multiples — more than double the 2018-2024 median; 70% of AI M&A value = infrastructure; 74% of VC M&A value = AI-related. Dec 7-13 funding: Exa (search API for agents) $500M at $7B + Rogo (banking agents) $400M at $3.75B — both >$100M ARR; Runlayer (agent control layer) $90M with Satya Nadella and Mustafa Suleyman as personal investors. Databricks $7B+ ARR (80% YoY Q2) confirmed in Dec 10 coverage; $2-3B round at $232B still not closed.
Since last: Dec 12 had Morgan Stanley $34-46B usage-based API spend and Capgemini 14× agentic token growth. Bain's $466B figure (Dec 14) and the dual $100M+ ARR funding round (Dec 13) are new post-Dec-12 facts.
→ [Bain Dec 14](https://www.bain.com/about/media-center/press-releases/2026/global-ma-on-track-for-$5.6-trillion-in-2026-as-first-wave-of-ai-deals-arrives-bain-company) · [i10x.ai funding tracker Dec 13](https://i10x.ai/news/ai-funding-this-week-samsung-modexus-exa-rogo-dec-13-2026)
*Why it matters:* 25.8× revenue multiples mean infrastructure layer companies are priced for extended optionality, not near-term cash flows. The Nadella + Suleyman personal investment in Runlayer (agent control) signals that even those running dominant AI platforms see agent control infrastructure as an open, unbounded market.

---

**UPDATE · ai-attributed-layoff-wave-2026** *(since 2026-11-26)*
Skillsyncer Dec 16: 257,023 / 653 events year-to-date (up from 162,397 / 384 at Dec 8; +58% in 8 days). Spinny (India, IPO-bound): cut 50-60 from 225-member engineering team; spokesperson: "AI changed how we build software and the team we need is smaller" — AI writes ~90% of code. Business Insider ~21% citing AI-generated answers eroding search/social traffic as direct cause. Goldman Sachs (Dec 4, carried forward): 208,000 US corporate job cuts attributed to AI, May 2023–Oct 2026.
Since last: Dec 12 had Spotify 400 jobs / 5% (explicit) + ASR Nederland + Microsoft buyout results. Spinny's explicit "AI writes 90% of our code / smaller team needed" is the clearest direct-attribution causal language in a tech layoff disclosure to date.
→ [Spinny Dec](https://www.newsbytesapp.com/news/business/ipo-bound-spinny-cuts-50-60-engineers-ai-writes-nearly-90-code/tldr) · [Skillsyncer Dec 16](https://skillsyncer.com/layoffs-tracker)
*Why it matters:* 90% AI-generated code is no longer a startup boast — it is now explicitly cited as the reason for headcount reduction at a growth-stage company. The language is shifting from "AI as a tool" to "AI as the team member who replaced staff."

---

**UPDATE · enterprise-multimodel-procurement-shift** *(since 2026-11-22)*
Gemini 3.8 Flash and 3.6 Flash prices will double Jan 1, 2027 — input $0.75→$1.50/M, output $3.75→$7.50/M (100% increase); Google describes current rates as "introductory." Gemini 4 Argon retired Dec 15 as scheduled, calls now routing to Carbon ($4/$20). GPT-6.3 Astra launched Dec 11 at same $8/$40 as GPT-6.2 — no price increase. Market: OpenAI holds flat, Google Flash doubles, Anthropic/MSFT continuing to cut. Databricks AI Index (tracked): single-vendor AI dropped 64%→28% in 4 months, open-weight surged 7.3%→30.9%.
Since last: Dec 12 noted the price war acceleration broadly. The Gemini Flash Jan 1 2027 doubling (confirmed pricing, not rumor) is a concrete post-Dec-12 fact affecting any team budgeting for 2027 on Flash-tier models.
→ [LeanOps Dec](https://leanopstech.com/blog/gemini-flash-price-increase-2027/) · [ExplainX GPT-6.3](https://explainx.ai/blog/openai-gpt-6-3-astra-launch-pricing-benchmarks-december-2026)
*Why it matters:* If your 2027 budget is built on Gemini Flash "introductory" rates, recalculate now. The bifurcation between Google raising Flash and others cutting creates a routing arbitrage window in Q1.

---

**UPDATE · ide-agent-fleet-pivot** *(since 2026-11-18)*
Sakana Code open-sourced Dec 15 (Apache 2.0, Rust core): control loop / tools / middleware / UI are all plugin slots; custom middleware in WebAssembly; Fugu Max v2 multi-model router achieves 75.4% avg across 5 benchmarks at $0.57/task. Claude Code v2.1.347-348 (Dec 15): `/eval-builder` beta (test code review against past PRs), `rm` safety refusing home/system dirs, Skills from MCP servers now on Bedrock/Vertex/Foundry. Gemini Agent (Dec 14): free tier GA for personal accounts in US/CA/AU/KR — daily briefings, background errands, dedicated cloud VMs, 5-hour compute refresh; fills the slot Jules is vacating Dec 31. GitHub Copilot retiring 6 models Dec 14 (Fable 5, Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, Kimi K3).
Since last: Dec 12 had Claude Duet GA + Domyn Agents + CC v2.1.340-346. This cycle adds Sakana Code (new entrant, Rust-first plugin architecture), Gemini Agent free tier, and the mass Copilot model retirement — the last of which is a forced migration event for pinned deployments.
→ [Sakana Code Dec 15](https://sakana.ai/sakana-code-release/) · [CC v2.1.347 changelog](https://releasebot.io/updates/anthropic/claude-code)
*Why it matters:* `rm` safety in CC v2.1.347 addresses the PocketOS/SaaStr class of "agent with overly-broad credentials deletes production data" incidents documented in the Rootly 2026 recap. Skills now extending to Bedrock/Vertex/Foundry removes a key friction point for enterprise deployments not on claude.ai.

---

**UPDATE · formal-verification-agents** *(since 2026-12-08)*
OpenAI released a 45-page manuscript + Lean formalization (Dec 14, github.com/openai) claiming proof of Beal's Conjecture — a $1M AMS prize problem open since 1993; central theorem is machine-checkable. Unlike the Dec 7 Alpöge abc+Vojta claim (all proofs were `sorry` placeholders), this includes an actual Lean formalization. Status: Dec 14 preprint; no outside number theorists have confirmed; AMS prize requires refereed journal publication (not yet).
Since last: Dec 12 noted the Alpöge abc claim's verification gap. Beal proof (Dec 14) is the first AI-generated Lean-formalized claim on a million-dollar problem — structurally different from prose-only claims even if unconfirmed.
→ [Unite.AI Dec 14](https://www.unite.ai/openai-releases-model-generated-proof-of-beals-conjecture/)
*Why it matters:* The gap between "plausible AI prose" and "machine-verified AI proof" is narrowing. For teams building formal verification pipelines, Lean formalization is now the minimum bar — `sorry`-based proofs are not evidence.

---

**UPDATE · world-model-race** *(since 2026-12-08)*
JiT-World (Tencent ARC Lab, arXiv:2612.22951): agentic world model generates environment content just-in-time as agents explore rather than pre-computing full world state; agents specify spatial intent, video priors handle geometry/motion. PAD-WAM (arXiv:2612.14844): selective prediction invocation at 58.9% rate outperforms always-predict — 73.7% vs 68.4% task success at 1.35× faster inference. Both challenge "world state must be pre-authored or fully computed upfront" assumption.
Since last: Dec 12 noted WBench-Long's 10-minute spatial memory cliff. JiT-World's just-in-time generation is a new architectural direction (post-Dec-12 arXiv).
→ [JiT-World arXiv:2612.22951](https://arxiv.org/abs/2612.22951)
*Why it matters:* JiT-World directly addresses the memory cliff (you can't decay what you haven't pre-computed); PAD-WAM establishes that always invoking world prediction is suboptimal. For robotics/agentic systems teams, selective prediction gating is now empirically validated.

---

**NEW · magic-longrun-alignment-pivot** *(since 2026-12-16)*
Magic CEO Eric Steinberger cut ~1/3 of staff (Dec 9-12), rejected a $10B acquisition offer, and pivoted the company from frontier coding model training to AI alignment research under the brand "Longrun." Partners include Apollo Research; pursuing government standards and frontier auditing. Revenue model: GPU cluster rental + existing IP licensing. First well-funded commercial AI lab to voluntarily exit the frontier race on stated safety grounds.
Since last: nothing — first appearance.
→ [The Next Web Dec 12](https://thenextweb.com/news/magic-alignment-longrun-10bn-valuation-steinberger)
*Why it matters:* Magic's decision creates a new data point on the alignment-vs-capability tradeoff: a team that could have sold for $10B chose to exit rather than race. Watch for whether this attracts government contracts or shifts policy conversation about voluntary frontier participation.

---

**UPDATE · frostbite-ai-designed-cpu-architecture** *(since 2026-11-18)*
OpenAI Jalapeño (Dec 14, Techmeme / SemiAnalysis engineering samples): 17.1× Vera Rubin NVL72 on AgentX benchmark at low latency (22.1M tok/s/MW vs 1.29M); advantage collapses to 1.41× at 13s wait — benefit is specific to latency-sensitive agent workloads. 700W TDP, co-developed with Broadcom, GPT models used in R&D. Small-scale deploy planned end-2026; not independently verified.
Since last: Frostbite (Architect Labs, Nov 18) was pre-silicon research at 4.59× perf/watt. Jalapeño is the first engineering-samples result with a claimed production advantage, and the first from a frontier lab. Caveat: SemiAnalysis primary article 404; details via secondary sources only.
→ [CryptoBriefing Dec 14](https://cryptobriefing.com/openai-jalapeno-chip-nvidia-vera-rubin-semianalysis/)
*Why it matters:* If the 17× AgentX result replicates at scale, synchronous agent tool calls become viable on custom silicon at a fraction of Blackwell power draw. The latency sensitivity (17× at <1s, 1.41× at 13s) means this only matters for real-time agent workloads — not batch.

---

**NEW · zero-output-decision-models** *(since 2026-12-16)*
Gemini Decision 2 (Dec 15): single prefill pass evaluating 1–1,000 typed questions against shared input (up to 262K tokens); zero autoregressive output tokens; output = probability distributions. 79 on Artificial Analysis Decision Index v2.1 at 123ms median latency — ties #1. Pricing: $0.10/M input tokens, $0 output. Strongest gains on multi-step reasoning, 256K long-context, rubric scoring.
Since last: nothing — first appearance.
→ [AI Studio Dec 15](https://aistudio.google.com/docs/models/gemini-decision-2) · [Cryptobriefing Dec 15](https://cryptobriefing.com/google-launches-gemini-decision-2/)
*Why it matters:* Zero output tokens means evaluation latency scales with input size, not answer length — a new cost/latency regime for classification, rubric scoring, and routing tasks currently handled with generation models. The $0 output pricing combined with shared-context batching (1K questions per call) makes this orders of magnitude cheaper than current eval pipelines.

---

## Standing Stories

- **`loop-transformer-commercial-wave`** *(since 2026-12-08; 2nd cycle; last update Dec 8)* — LoopMax 9.9× decoding speedup; Zhipu $5B CN investment wave; independent benchmark of loop vs standard transformer at matched parameter count still pending.

- **`conditional-dlp-subexponential-ecdlp`** *(since 2026-11-27; 1st no-update cycle; last update Dec 12)* — Chrome distrusting P-256 CA keys by March 15, 2027; 150+ cryptographers letter pushing back on platform AI-cryptanalysis restrictions; NSA recommending X25519MLKEM768.

- **`memory-os-wars`** *(since 2026-11-28; last update Dec 12)* — Raw SQL+FTS5 beats dedicated systems 85.7% at $4.73 vs 70.7% at $96.21 (1/20 cost); OMP v0.1 runtime spec merged Dec 7 (Q1 2027 v1 track); CN counter-evidence (ChipXplore 97.39% with KG) keeps the debate live.

- **`kt-ft-moe-consumer-finetuning`** *(since 2026-12-12; 1st cycle)* — KT-FT enables 671B MoE fine-tune on 10GB GPU for ~$30; TRACE Act (HN 1,863 pts) would add US-researcher legal complexity if enacted.

- **`neo4j-context-engine-enterprise-ontology`** *(since 2026-11-28; 1st no-update cycle; last update Dec 12)* — Meituan +53pp task completion on production KG; all three major clouds (AWS/MSFT/Salesforce) shipped KG-backed agent memory within a 3-week window; AWS COA v0.4.0 (Dec 7) adds visual ontology designer (missed Dec 12 cycle).

*Dropped this cycle (3rd consecutive no-update):*
- `dbop-moe-weight-compilation` — DBOP research unresolved; no production replications or new detections. Resurfaces as NEW if a supply-chain incident is documented. See Portfolio Drift for the standing topic proposal.

---

## Repos & Releases

| Repo / Release | Date | Signal |
|---|---|---|
| [DeepSeek V4.1 Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash) | Dec 14 · MIT | CED 20+20 layer architecture; Engram 196B n-gram memory; Terminal-Bench 61.1%; computer use; dual Nvidia+Ascend training |
| [Sakana Code](https://github.com/SakanaAI/SakanaCode) | Dec 15 · Apache 2.0 | Rust core; all layers plugin-swappable; Fugu Max v2 75.4% / $0.57/task |
| [Claude Code v2.1.347-348](https://releasebot.io/updates/anthropic/claude-code) | Dec 15 | /eval-builder beta; rm safety; Skills on Bedrock/Vertex/Foundry |
| [Gemini Decision 2](https://aistudio.google.com/docs/models/gemini-decision-2) | Dec 15 | Zero output tokens; 1K questions/prefill; $0.10/M in + $0 out; 79 Decision Index |
| [OpenAI Jalapeño](https://cryptobriefing.com/openai-jalapeno-chip-nvidia-vera-rubin-semianalysis/) | Dec 14 · eng samples | 17.1× Vera Rubin at low latency; Broadcom co-dev; GPT-assisted R&D |
| [OpenAI Skydive](https://openai.com/index/meet-skydive/) | Dec 14 | Live-video computer use; 5× faster than screenshot-based (2 min vs 11 min); GPT-6.1 Terra |
| [Agnes Harness](https://github.com/AgnesAI-Labs/agnes-harness) | Dec 14 · pre-alpha | TypeScript; 4-role FDE architecture; everything-is-a-plugin; default-approval trust model; 4.3K stars |
| [PenguinHarness RSI-as-plugin](https://github.com/Prism-Shadow/penguin-harness) | Dec 12 | RSI as 5 plugin algorithms (OPRO/APE/ACE/AWM/default); model fixed, harness evolves; <$2 fine-tune |
| [AgentJam (YC W25)](https://agentjam.com/) | Dec 14 | A2A discovery + payment network; MCP/SDK; self-hostable relay; 80 HN pts |
| [Pandra v0.2.0](https://github.com/pandra-io/pandra) | Dec 11 | Harness-agnostic `pandra.toml`; runs on CC or Codex; lockfile-pinned; Show HN |
| [OpenClaw v2026.12.12 stable](https://github.com/openclaw/openclaw/releases) | Dec 15 | 2,017 commits; GPT-6.3 Astra + persistent reasoning; Side Chat iPhone; mid-turn ACP corrections |
| [Hermes v1.0.4](https://github.com/NousResearch/hermes-agent/releases) | Dec 13 | 146 PRs; voice handoffs; +671 stars/day; Upstash + AgentMemory + FAL video |
| [DeepSeek Harness 0.3.0-rc.1](https://technode.com/2026/12/14/deepseek-harness-adds-messaging-app-support-for-assigning-ai-tasks/) | Dec 12 · 294K stars | QQ/Telegram/Feishu/Lark IM plugins; enterprise connectors; MCP on-demand; session resumption |
| [Cognee v1.6.14](https://docs.cognee.ai/changelog) | Dec 16 | Egress proxy + CA bundle; session tools in MCP server; 24 bug fixes |
| [AgentKG v0.17.0](https://pypi.org/project/agent-kg/0.17.0/) | Dec 16 | SQLite + sqlite-vec hybrid; Global UserProfile tree; temporal snapshots |

---

## On the Horizon

**DeepSeek V4.1 Flash-1214 CED architecture as paradigm signal** — The CED (Causal Encoder-Decoder) + Engram n-gram memory table is production-deployed at 763B total scale under MIT license. CN community framing: "从decoder-only到CED的范式转变" (paradigm shift from decoder-only to CED). Assumption contested: *"decoder-only is the optimal LLM architecture; KV cache must grow linearly with context."* The 75% KV cache reduction and 50% prefill savings are measurable, not theoretical. If CED generalizes, every existing harness's context/memory management is calibrated to the wrong cost model.

**"Harness internalizes model" (3rd-gen harness training)** — China AI Agent Conference (Dec 15, Beijing): Beijing U (Harness-Zero), SJTU (Harness-S), HKUST all presenting "complex harness trains the model, then the model internalizes the harness — that is the third-generation harness training path." If this transfers to production, harness differentiation partially dissolves as a category (models learn harness-specific behavior during fine-tuning). JP community independently converging on "harness reduction" (減築) post-Opus 5.5 — simpler harnesses needed as models improve. Assumption contested: *"harness sophistication is a durable moat; more scaffolding = better agent behavior."*

**Gemini Decision 2 and the zero-output paradigm** — Single prefill pass, zero autoregressive tokens, $0 output cost, 123ms. If this architecture extends to multi-step tasks (not just classification), it eliminates the token-generation bottleneck for entire classes of evaluation, routing, and policy-enforcement workloads that currently consume generation capacity. Assumption contested: *"decision tasks require the same token-generation loop as generation tasks."*

**Delta-Softmax Attention: constant memory, unbounded recall** (arXiv:2612.20844) — Key-selective erasure via thresholded cosine kernel: obsolete keys purged, co-aged information preserved; 0.38% new parameters on frozen models; doubles scaling efficiency vs full-memory baselines. Assumption contested: *"attention must either grow memory linearly (append-only) or face strict capacity limits (fixed recurrence) — no middle path."* Engagement low (2 HF↑) but mechanism is architecturally clean; worth monitoring for replications.

**Runlayer agent control ($90M)** — Satya Nadella and Mustafa Suleyman both invested personally (not via Microsoft/Inflection/Google) in an agent control infrastructure startup. That the people who run the dominant AI platforms believe agent control is still an open, unbounded problem — not a solved one — is itself a signal. Watch for what "agent control" means in practice vs the runtime-guardrail products already GA.

**US Congress open-weight AI protection letter** (HN 514 pts) — openintelligence.foundation coalition calling on Congress to protect OSS AI from onerous KYC requirements. Directly counterweights the TRACE Act narrative (Dec 12 On the Horizon). If the TRACE Act moves to Senate, this coalition is the opposition — the legislative outcome determines whether KT-FT-class consumer fine-tuning remains legally straightforward for US researchers.

---

## Portfolio Drift

Slugs recurrent 3+ cycles across the four prior digests without a dedicated `topics.yml` entry:

| Slug | Appearances | Proposed addition |
|---|---|---|
| `mcp-supply-chain-scale` | 15+ | `mcp-security` — CVE-2026-30615 to 531-domain IDPI campaign; OWASP Agentic Top 10; active exploit kits; harness-specific attack surfaces |
| `software-factory-democratization` | 15+ | `ai-dev-economics` — OpenRouter agentic 79% crossover; dim factory / verification gap; search smuggling; 25-35% transformation rate across all surveys |
| `ide-agent-fleet-pivot` | 15+ | `ide-agents` — harness churn (Sakana/Agnes/Penguin new, Jules dying); CC v2.1.3xx weekly cadence; Copilot model retirements; RSI-as-harness emerging |
| `open-weight-geopolitics` | 15+ | `open-weight-frontier` — Nvidia halt + CED architecture + domestic chip maturation: this beat has never been quiet |
| `agent-governance-wave-q3` | 12+ | Rename to `enterprise-ai-governance` — Q3 name is stale; the wave is structural |
| `dbop-moe-weight-compilation` | 4 (Dec 4–Dec 16, dropped today) | `moe-supply-chain-security` as proposed Dec 12 — MoE weight integrity is an open threat with no detection solution in production. Slug dropped due to research silence; resurfaces as NEW if incidents documented. |

New theme crossing 3 cycles without coverage: **AI-designed hardware** (`frostbite-ai-designed-cpu-architecture` appearances: Nov 18 through Dec 16) — proposed addition: `ai-designed-hardware`, tracking AI-assisted chip design from academic (Frostbite) through production (Jalapeño) and the feedback loop where AI chips accelerate AI training.

---

*threads: 5 standing · 2 new · 13 updated · 1 dropped*
