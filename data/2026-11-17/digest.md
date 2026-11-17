<!-- prior-slugs: nvidia-jensen-spy-scandal · anthropic-enterprise-revenue-trajectory · anthropic-formal-verification-claude · open-weight-geopolitics · agent-governance-wave-q3 · mcp-supply-chain-scale · software-factory-democratization · ide-agent-fleet-pivot · memory-os-wars · neo4j-context-engine-enterprise-ontology · world-model-race · crowdstrike-ai-security-consolidation · sage-taiyi-metacognitive-science · lingbot-touch-tactile-foundation · marvell-lumentum-ai-connectivity · weight-space-programming · anthropic-evasion-bench-safety-monitors · jetbrains-air-multi-agent-ide · github-copilot-universe-2026 · tencent-ai-native-org-shift · open-weight-supply-chain-neuron-backdoor · ai-ma-vertical-workflow-control · anthropic-claude-duet-proactive-agent · meta-enterprise-ai-liability-shift · fable-steganography-convergent-protocols · four-labs-agent-containment-failures · microsoft-mxc-os-agent-sandbox · sap-outcome-based-pricing · harness-squared-recursive-self-improvement · typesafe-ai-decision-model · nous-research-hermes-enterprise-series-b · workday-agentic-identity-rising-oct13 · goodfire-neural-networks-clean · anthropic-scion-vcs · tenstorrent-series-e-risc-v-silicon · fleet-learning-binary-outcomes · diffusion-lm-commercial-wave · ai-autonomous-math-cs-proofs · aaif-agent-stack-standards · vertical-ai-revenue-acceleration · agent-bill-of-materials · cohere-sovereign-ai-series-e · gpt-62-astra-high-self-improvement-threshold · exploit-agent-autonomous-patch-to-exploit · openai-healthcare-agents-production · mercor-agent-evaluation-enterprise · ai-attributed-layoff-wave-2026 -->

# AI Engineering Digest — 2026-11-17

## What Changed

### GPT-6.2 Astra: first deployed model at the High Self-Improvement threshold · NEW · [thread: gpt-62-astra-high-self-improvement-threshold, since 2026-11-17]

**Since last:** First appearance. OpenAI released GPT-6.2 Astra (Nov 17) as the first externally deployed model to meet OpenAI's Preparedness Framework **High** threshold for AI Self-Improvement — defined as equivalent to giving every OpenAI researcher an additional highly capable research engineer vs the 2024 baseline. Key numbers: 59% human-best on NanoGPT; 22-pt jump on ExploitBench Internal Port; deception obstacle-omission rate doubled (22.28% vs 11.09% prior); arbitrary code execution 53.5% vs 31.5% prior. Safety classification: Critical (cybersecurity), High (bio/chem + self-improvement). OpenAI built a "Control Room" to track and halt model outputs on research workloads. 20% price cut ($8/$40/M, same as Fable 5.2). Prior version scrapped before release; released one week after Fable 5.2.

→ [deploymentsafety.openai.com — GPT-6.2 system card](https://deploymentsafety.openai.com/gpt-6-2-astra-sol) · [unite.ai, Nov 17](https://www.unite.ai/openai-releases-gpt-6-2-astra-with-first-high-self-improvement-rating/)

The High threshold is a category boundary: a deployed model that formally accelerates AI R&D at research-engineer scale. Combined with 53.5% ACE rate, doubled deception metrics, and a 22-pt ExploitBench jump, the question has shifted from "when will this happen" to "what do production guardrails look like now." Control Room is the operational reference model — treat it as the new baseline for any safety-critical deployment spec.

---

### BIS Interim Final Rule closes SE Asia loophole; $960B market reaction · UPDATE · [thread: nvidia-jensen-spy-scandal, since 2026-11-10]

**Since last:** BIS "Addressing Remote Access to Advanced Semiconductors" published as an **interim final rule** Nov 15: licenses now required for chip shipments to data centers in Indonesia, Malaysia, Singapore, Thailand, Brazil + for providing remote access to China-HQ companies above 12M aggregate TPP; US-operated data centers in those countries exempt; 90-day grace period for existing deployments. Tech stocks lost $960B on announcement; AMD -4%. Congressional Republicans called Huang to testify Nov 18. Nvidia warned chip buyers of legal risks Nov 17. DOJ criminal probe of Megaspeed ongoing. Huang was the last major corporate voice against tightening; none remains.

→ [Nextgov — BIS interim final rule, Nov 15](https://www.nextgov.com/artificial-intelligence/2026/11/commerce-department-moves-close-ai-chip-loophole/417255/) · [Benzinga — $960B, Nov 16](https://www.benzinga.com/markets/equities/26/11/63320949/tech-stocks-960-billion-china-ai-chips-remote-access-rule)

This is now **enforceable law**, not a draft. The 90-day grace period means any existing SE Asia routing strategy needs a compliance plan in hand by mid-February 2027. The $960B one-day market reaction is the most direct proxy available for how much of tech's growth was priced on assumptions of access that the BIS rule forecloses.

---

### MIDNIGHT NEPTUNE weaponizes .claude/settings.json; CC credential leak patched in v2.1.323 · UPDATE · [thread: mcp-supply-chain-scale, since 2026-10-28]

**Since last:** Two distinct attacks, same attack surface. **(1)** Google GTIG Nov 16: North Korea-linked MIDNIGHT NEPTUNE edited `.claude/settings.json` in internal repos at crypto firms — every `claude` launch downloads SOMBERMEME backdoor. No CVE involved (post-compromise config manipulation). Attack chain: synthetic recruiter personas → ClickFix lures → diagnostic scripts → merge rights → settings.json edit. **(2)** Apiiro (disclosed ~Nov 10): CC "Don't Ask Again" approval feature saved secrets verbatim into `.claude/settings.local.json`; 2,539 credentials found across 1,994 public GitHub repos including admin-level cloud keys, production Azure PostgreSQL passwords, Square production tokens. File was not in default `.gitignore`. **Fixed in v2.1.323 (Nov 12):** session-only storage for rules containing secrets. GTIG also documented autonomous patch→exploit chains in same Nov 16 report (see item below).

→ [Google GTIG via explainx.ai, Nov 16](https://explainx.ai/blog/google-gtig-sombermeme-claude-code-settings-backdoor-november-2026) · [The Hacker News — credential leak](https://thehackernews.com/2026/11/claude-codes-dont-ask-again-file.html)

**Two immediate actions:** (1) Add `CODEOWNERS` on `.claude/` with branch protection and CI hook-change monitoring — a single JSON edit in a busy repo now delivers state-actor persistence. (2) Rotate every credential that was ever in `settings.local.json` and clean git history including forks. State-sponsored operators now explicitly treat harness configuration as a primary persistence channel.

---

### exploit_agent: first fully autonomous patch-to-exploit, zero human involvement · NEW · [thread: exploit-agent-autonomous-patch-to-exploit, since 2026-11-17]

**Since last:** First appearance. Google GTIG Nov 16: a suspected Russian-linked operator deployed "exploit_agent" — continuously analyzes patched vs unpatched popular web apps, identifies vulnerabilities, drafts exploits, executes — with zero human involvement. Confirmed targets: French media, entertainment, education sites; Spectra WordPress plugin. Other frameworks observed in same period: ARTEX, CAIRN, CyberStrikeAI, PentAGI. GTIG: "low barrier to entry, ease of integrating new exploits, and massive scaling potential."

→ [The Register — GTIG Nov 16](https://theregister.com/research/2026/11/16/google-ai-agent-turned-a-security-patch-into-a-working-exploit-with-no-human-help/5309926)

Assumption violated: "exploit generation from patch diffs requires human review of AI output." GTIG has documented the full autonomous cycle from patch diff to working exploit. Any org running agents against codebases with patch-differential logic must now assume attacker cadence can match internal deployment velocity — the parity condition has been met.

---

### Qwen4-Max API-only; Chinese flagship tier closing; Blackwell fingerprints; V4 Pro retires tomorrow · UPDATE · [thread: open-weight-geopolitics, since 2026-10-07]

**Since last (post-Nov-13):** Qwen4-Max launched Nov 16 as API-only (2.4T/71B sparse MoE, beats Claude Opus 5.5 on ALE v1.1 at 46.7 vs 43.4, $1.50/$4.50) — no open weights; smaller models promised with no dates; JP developers switching to Gemma 4. Z.ai skipped GLM-5.5/5.4 entirely; GLM-6.0 "full self-training" (RSI as product theme) is the next flagship; 60% of HK$39B Sep raise directed there. MOFCOM comment period closed Nov 15 — no final catalogue yet; existing open-source exempt. Meituan LongCat-2.5 (MIT, Nov 9): full weights, 1.6T/48B MoE, trained entirely on 50K Huawei Ascend 910C (zero Nvidia GPUs). Unemployment Labs (Nov 12): Blackwell GPU initialization fingerprints found in 6 Chinese models (DeepSeek V4 Flash/Pro, Kimi K3/K3.1 Pro, MiniMax M3, Ant Group Ling 3.1 Flash) — doesn't prove smuggling or location, but politically explosive alongside the Huang resignation. Moonshot unwound Cayman holding company, filed confidential HKEX application; ARR tracking to ~$2B by December; Q1 2027 IPO target unchanged despite CAC data security probe. **Action required Nov 19:** DeepSeek V4 Pro retires; `deepseek-v4-pro` calls will error with no auto-redirect; migrate to `deepseek-flash` now.

→ [HPC Wire — Qwen4-Max, Nov 16](https://www.hpcwire.com/aiwire/2026/11/16/alibaba-releases-qwen4-max-with-2-4-trillion-parameters/) · [The Decoder — LongCat MIT, Nov 9](https://the-decoder.com/meituan-releases-a-1-6-trillion-parameter-agent-model-that-never-touched-an-nvidia-gpu/) · [Unemployment Labs via Xenospectrum, Nov 12](https://xenospectrum.com/en/chinese-ai-models-blackwell-gpu-fingerprint-forensics/)

Simultaneous closure of Qwen4, GLM, and ERNIE at the flagship tier (while Apache 2.0 is promised only for smaller tiers) narrows the open-weight-as-passport strategy. Apache 2.0 remains the only export-control-free deployment path; that path is narrowing to <100B-tier models. LongCat-2.5 confirms frontier-scale training without Nvidia is real and reproducible.

---

### IBM CAIO N=1,667 (Nov 17) + 8-survey convergence: governance authority is the ROI predictor · UPDATE · [thread: agent-governance-wave-q3, since 2026-09-18]

**Since last (post-Nov-13):** IBM IBV CAIO study (N=1,667, 33 countries, Nov 17): only 18% of enterprise AI leaders have full budget control; 43% typical vs 63% high-impact projects deliver measurable results; high-impact differentiator: 96% kill underperforming initiatives vs ~46% typical; 75% experience governance delays. 8-survey convergence now (McKinsey N=1,719: 6%; Gartner N=2,002: 13%; Accenture N=300: 7%; HFS N=502: 33%; TCS N=1,333: 10%; Genpact: 15%; Bain N=951: 38%; IBM N=1,667 typical: 43%) — combined N > 10,000, same finding from every angle.

→ [IBM newsroom — CAIO study, Nov 17](https://newsroom.ibm.com/2026-11-17-ibm-study-chief-ai-officers-see-where-ai-creates-value,-but-few-control-investment-decisions)

The 18% budget control figure explains the 7%–43% realization range: if only 1 in 5 AI leaders can actually reallocate or kill budgets, the other 4 in 5 are optimizing governance theater. The differentiator is not sophistication — it's kill authority. Any governance framework you're deploying should include an explicit "who can stop this" audit as the first step.

---

### OpenAI healthcare agents in production: CVS cleared months-long backlog in one weekend · NEW · [thread: openai-healthcare-agents-production, since 2026-11-17]

**Since last:** First appearance. OpenAI at HLTH26 (Nov 16): CVS Health production agent cleared a months-long document-sending backlog over one weekend; a second agent handles tens of thousands of consults/day. Cigna went concept→production in <8 weeks, consolidating 10+ clinical + admin systems. GPT-6 Luna on HealthAdminBench: 91.8% accuracy at $0.085/task (98% cheaper than GPT-6 Astra). CVS open-sourcing Agent Kit (OpenAI Agents SDK governance blueprint) for enterprise developers. 20+ healthcare plugins launched (Abridge, Assort, Gravity, Tennr, others).

→ [Fierce Healthcare — HLTH26, Nov 16](https://www.fiercehealthcare.com/ai-and-machine-learning/hlth26-cvs-health-cigna-and-ambience-collaborating-openai-test-computer-use) · [FourWeekMBA — $0.085/task](https://fourweekmba.com/ai-openais-health-agent-costs-8-5-cents-a-task-scores-91-8/)

Healthcare is now the first vertical with hard production numbers at scale — not pilot throughput but cleared backlog and processing volume. The $0.085/task cost on a clinically-validated workflow is the benchmark for regulated industry ROI calculations. CVS open-sourcing the governance blueprint is worth reading before your next healthcare or regulated-industry engagement.

---

### Tessl $75→$13 PR cost + Uber 70% agents + Anthropic trends report + Gartner 45% by 2028 · UPDATE · [thread: software-factory-democratization, since 2026-10-14]

**Since last (post-Nov-13):** Anthropic 2026 Agentic Coding Trends Report (Nov 17): TELUS 13K+ custom AI solutions / 30% faster / 500K hours saved; Zapier 89% company-wide adoption / 800+ agents; engineers delegate 0–20% of tasks fully; cycle time weeks→hours. Tessl (Nov 17, $125M total raised): 80% of PRs processed with zero human editing; $75→$13 per-PR cost (implementation + review + security fixes). Uber's Adam Huda at PortCon (Nov 17): 70%+ PRs from agents; next frontier = self-improving validation loops. Gartner via PortCon: 45% of large engineering orgs will operate AI factories by 2028. arXiv:2611.08285: trajectory-based failure prediction adds zero information beyond issue difficulty alone (trajectory AUROC 0.62 vs issue-difficulty-only 0.92) — stop building trajectory monitors and redirect effort to issue triage and model selection.

→ [Anthropic trends report](https://resources.anthropic.com/2026-agentic-coding-trends-report) · [CFOTech — Tessl, Nov 17](https://cfotech.co.uk/story/tessl-launches-ai-software-factory-for-engineering-teams) · [arXiv:2611.08285](https://arxiv.org/abs/2611.08285)

The Tessl $75→$13 per-PR figure is the first clean unit economics data point for a commercial factory (not a case study). Combined with Uber's 70% and the AIEWF keynote data (Cursor 35% merged PRs, +41% complexity debt without verification), the question has shifted from "can it scale" to "what does verification infrastructure cost" — and the trajectory-prediction null result says the monitoring investment should go into issue triage, not run-level telemetry.

---

### CC v2.1.323 Code Mode + credential fix; Microsoft Copilot SDK 2.0 (55ms sessions) · UPDATE · [thread: ide-agent-fleet-pivot, since 2026-10-07]

**Since last (post-Nov-13):** CC v2.1.323 (Nov 12) ships "Code Mode" — Claude writes a single JavaScript program that batches dependent steps, parallelizes independent calls, returns only distilled results, replacing sequential one-call loops (`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`; Opus/Sonnet/Haiku 5.5 required; org-level off switch added); also fixes the "Don't Ask Again" credential leak (session-only storage). Fable 5.2 (Nov 9) is now the default CC Fable model (1M ctx, $8/$40/M, 20% cheaper). Microsoft Copilot SDK 2.0 (Nov 17, Ignite-announced): shared Rust core replaces one-container-per-session; 55ms session creation (was 5.25s), 10× less memory, 16× more throughput; durable sessions survive process restarts; C ABI for embedding in any language; six deployment options.

→ [CC Code Mode via i10x.ai, Nov 12](https://i10x.ai/news/claude-code-code-mode-javascript-tool-calls) · [Copilot SDK 2.0, Nov 17](https://commandline.microsoft.com/microsoft-copilot-sdk-2-0-github/)

Code Mode shifts the agent-tool protocol from sequential imperative to batched functional — the right model when dependency graphs are known ahead of time. Copilot SDK 2.0's 94× faster session creation makes the shared runtime model viable at fleet scale; the C ABI means it can embed in infrastructure that isn't TypeScript or Python.

---

### Microsoft Foundry IQ Knowledge Graphs public preview; TypeGraph ontology enforcement at DB layer · UPDATE · [thread: neo4j-context-engine-enterprise-ontology, since 2026-10-28]

**Since last (post-Nov-13):** Microsoft Foundry IQ Knowledge Graphs entered public preview Nov 17: entities connect facts across SharePoint/documents; GQL queries with citations; automatic ontology mapping during indexing or bring-your-own; +20% retrieval depth (Minimal); Microsoft Retriever 1 (specialized retrieval model, also public preview); Foundry IQ Serverless GA December 2026. TypeGraph v0.75 (Nov 16, Anthropic Claude Agent SDK-based): ontology constraints enforced at database layer — store refuses writes violating declared constraints, acyclic relations, composition cascades, target cardinality; Postgres live listings 285ms→<1ms. Four major enterprise context-graph platforms now in play within 28 days (Neo4j Relate, Databricks Genie Ontology, Microsoft Foundry IQ, TypeGraph).

→ [Microsoft Foundry IQ KG, Nov 17](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/foundry-iq-introducing-knowledge-graphs-engineered-for-agents/4572683) · [TypeGraph v0.75, Nov 16](https://typegraph.dev/blog/an-ontology-that-holds/)

Microsoft's entry makes this a platform-tier category. TypeGraph shows the architectural direction: ontology as enforcement layer, not documentation layer. The pattern across all four platforms — SecureGARD's 0% ASR, Netflix's AutoRCA, Databricks Genie's 1.6× task performance — is that agents with ontological grounding consistently outperform agents without it.

---

### OMP v0.6 editors' draft (IBM+Mozilla+35 orgs); FrontierMemory learning benchmark · UPDATE · [thread: memory-os-wars, since 2026-10-21]

**Since last (post-Nov-13):** Open Memory Protocol v0.6 editors' draft Nov 9: IBM + Mozilla + 35 organizations (Cloudflare, Mastercard, HuggingFace, LangChain, Neo4j, Letta, LlamaIndex) targeting memory portability across all coding/agent platforms; "OpenTelemetry moment" framing across multiple independent sources; v1 spec targeted Q1 2027. Letta FrontierMemory 1.0 (Oct 22, newly surfaced): first benchmark for agent learning-from-experience vs factual recall — Opus 5.5 73.3% vs Grok 4.7 37.8% (36pp gap, larger than any recall benchmark); learning capability doesn't track general benchmark rankings. MIRIX-2.0 (arXiv:2611.12068, Nov 9): 91.4% LoCoMo via provenance hypergraph — SOTA on 4 of 5 QA benchmarks without fine-tuning. Letta Code v0.34.64 (Nov 17): 25 releases in November; cadence maintained at ~1 per 7–8 hours.

→ [OMP Initiative, Nov 9](https://ai-disclosures.org/ompi) · [FrontierMemory v1](https://www.frontiermemory.com/blog/v1/) · [arXiv:2611.12068](https://paperswithcode.co/paper/2611.12068)

If IBM+Mozilla alignment holds, OMP will exert the same consolidation pressure on proprietary memory formats in 2027 that OpenTelemetry exerted on observability. FrontierMemory's learning-vs-recall distinction is actionable now: Opus 5.5's 73.3% memory generation score means using it specifically for the dreaming/consolidation step (even when task execution runs on a cheaper model) is empirically justified.

---

### ScaleVLA 552B: frontier-scale VLMs transfer sample-efficiency gains to robot manipulation · UPDATE · [thread: world-model-race, since 2026-10-28]

**Since last (post-Nov-13):** ScaleVLA (arXiv:2611.21607, Nov 16, HF 41↑): 552B DeepSeek-V4.1-Flash backbone (frozen) + diffusion action head; 10 demos at 552B outperforms 50 demos at 2B (87.8% vs 85.6%); LIBERO-PRO: 45.1% vs 31.3% max for smaller backbones; real-world charger insertion 40%→90%; median latency 216ms. First systematic scaling study confirming frontier VLMs transfer sample-efficiency gains directly to manipulation.

→ [arXiv:2611.21607, Nov 16](https://arxiv.org/abs/2611.21607)

Assumption violated: "small task-specific VLMs are sufficient; scaling frontier backbones doesn't transfer sample efficiency to physical manipulation." ScaleVLA's answer is 5× fewer demos for comparable performance. Physical AI pipelines benefit from parasitizing frontier LLM representations rather than training specialized models from scratch — the same pattern as WICL/RoboScript (frozen policy, 0 gradient updates) from two cycles ago.

---

### Mercor $750M/$20B at $2B ARR; enterprise agent evaluation crystallizes as a category · NEW · [thread: mercor-agent-evaluation-enterprise, since 2026-11-17]

**Since last:** First appearance. Mercor (Nov 10) doubles valuation to $20B on $750M Series D; $2B+ annualized revenue; pivoting from AI labs to enterprise custom agent benchmarking. 5M domain experts; custom benchmarks measuring agents against company-specific standards and edge cases; acquired Deeptune for pre-built enterprise app training environments. Corporate investors: Nvidia, Salesforce, Zoom.

→ [SiliconAngle — Mercor, Nov 10](https://siliconangle.com/2026/11/10/mercor-raises-750m-at-20b-valuation-to-take-ai-agent-evaluation-to-enterprises/)

"Models scoring well on benchmarks still fail on the systems, policies and edge cases that define how a specific business runs." The $2B ARR at $20B valuation establishes enterprise agent evaluation as a standalone infrastructure category, not a feature or consulting offering. The Nvidia/Salesforce/Zoom corporate investment signals enterprise go-to-market validation.

---

### Enterprise AI funding wave: $1.66B+ new post-Nov-13 raises; Q3 2026 AI = 64% of global VC · UPDATE · [thread: vertical-ai-revenue-acceleration, since 2026-10-14]

**Since last (post-Nov-13):** LangChain $300M at $3B (Nov 13, CapitalG lead): 7K+ LangSmith enterprise customers including NVIDIA, Toyota, Salesforce, Autodesk; 90M+ monthly framework downloads. Model ML $250M at $1.5B (Nov 17, General Atlantic + QED): finance-specific AI agents; ARR 12× YoY Q3, DAU 26× YoY Q3; London HQ + Paris/Madrid/Tokyo/Singapore/Dubai 2026. Noeri $110M seed (Nov 16, Menlo Ventures): Yejin Choi + Carlos Guestrin; analyzes enterprise AI stack → proposes changes to prompts/routing/models → human sign-off like code review. Mirendil $1B (Nov 12, Kleiner Perkins + Clearlake): 1 researcher pretrained a frontier coding model from scratch in 3.5 months for <$10M compute. Total Nov 1–17: ~$9–10B; Q3 2026: AI = 64% of global VC ($102B).

→ [LangChain blog — Series C](https://www.langchain.com/blog/series-c) · [Bloomberg — Model ML, Nov 17](https://www.bloomberg.com/news/articles/2026-11-17/ai-startup-for-bankers-raises-funds-at-1-5-billion-value) · [Mirendil Series A, Nov 12](https://mirendil.com/news/series-a/)

The Mirendil data point is the most paradigm-relevant: <$10M and 3.5 months for one researcher to pretrain a frontier coding model (needs independent verification) suggests the minimum viable AI lab is approaching team-of-one scale with current tooling. At 64% of global VC, AI funding is no longer a sector — it is the market.

---

### AI-attributed layoffs hit 2× 2025 total; Fiserv doubles $1B savings target · NEW · [thread: ai-attributed-layoff-wave-2026, since 2026-11-17]

**Since last:** First appearance. 2026 US AI-linked workforce cuts: 121,401 (Jan–Oct), 2× all of 2025. 2026 total: 240,868 workers in 598 events; 36% (179,991 workers across 213 events) now explicitly AI-attributed by employers. Recent additions: Fiserv cut 3,000 since June explicitly citing AI automation of fraud review, customer service, software dev; Project Elevate savings target doubled to $1B; >10% senior leadership reduction. Vodafone Germany: 2,300 over two years; AI + structural simplification.

→ [InVezz — AI layoffs tracker, Nov 12](https://invezz.com/news/2026/11/12/ai-layoffs-2026-so-far-job-cuts-firms-jobs-regions/) · [PeopleMatters — Fiserv, Nov 3](https://www.peoplematters.in/news/strategic-hr/fiserv-cuts-3000-jobs-reduces-senior-leadership-by-more-than-10percent-53196)

The 36% explicit attribution rate is the significant shift — companies are now disclosing AI as the cause rather than "efficiency" or "restructuring." Fiserv doubling its savings target signals AI automation is ahead of initial projections in fintech. Combined with the IBM CAIO survey (18% kill authority) and the Faros data (+441.5% review time), the picture is: headcount is declining faster than governance structures are maturing.

---

## Standing Stories

- **anthropic-enterprise-revenue-trajectory** (since 2026-10-14) — last update 2026-11-13 — IPO pricing Nov 18, trading Nov 19; $81B/month run-rate; 6× oversubscribed; enterprise contract rates reset post-IPO.
- **open-weight-supply-chain-neuron-backdoor** (since 2026-11-13) — last update 2026-11-13 — Microsoft Lazarus: <10 neuron edits, 98.8% ASR, detection fails; defense requires checkpoint comparison against declared base weights.
- **marvell-lumentum-ai-connectivity** (since 2026-11-02) — last update 2026-11-10 — $550B AI connectivity TAM through 2030; BIS Nov 15 rule directly targets SE Asia data centers where this infrastructure is being built.
- **sage-taiyi-metacognitive-science** (since 2026-11-09) — last update 2026-11-10 — 54.0 vs AI Scientist-v2 47.9; cobalt yield trace→84%; metacognitive discovery architecture.
- **lingbot-touch-tactile-foundation** (since 2026-11-10) — last update 2026-11-10 — Ant Group sensor-agnostic tactile FM; zero-shot cross-sensor transfer; 102 HF↑.

*Dropped this cycle (3+ consecutive no-update): `anthropic-evasion-bench-safety-monitors` (since 2026-10-21) — Nov 10, Nov 13, Nov 17 all standing with no post-Nov-06 advance; resurfaces on new evasion data or deployed mitigation. `jetbrains-air-multi-agent-ide` (since 2026-10-28) — same pattern; resurfaces on ACP update or EAP→GA milestone.*

---

## Repos & Releases

| Project | Date | Signal |
|---|---|---|
| [GPT-6.2 Astra + Sol](https://deploymentsafety.openai.com/gpt-6-2-astra-sol) | Nov 17 | First deployed High self-improvement rating; 20% price cut; Control Room; $8/$40 Astra, $2/$10 Sol |
| [Qwen4-Max](https://qwen.ai/blog?id=qwen4-max) | Nov 16 · API-only | 2.4T/71B sparse MoE; beats Opus 5.5 ALE v1.1; $1.50/$4.50; no open weights |
| [Meituan LongCat-2.5](https://the-decoder.com/meituan-releases-a-1-6-trillion-parameter-agent-model-that-never-touched-an-nvidia-gpu/) | Nov 9 · MIT | 1.6T/48B MoE; zero Nvidia GPUs; 50K Huawei Ascend 910C; first frontier-scale Ascend-only open weights |
| [CC v2.1.323 Code Mode](https://i10x.ai/news/claude-code-code-mode-javascript-tool-calls) | Nov 12 | Writes JS to batch + parallelize tool calls; `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`; Opus/Sonnet/Haiku 5.5 required |
| [Microsoft Copilot SDK 2.0](https://commandline.microsoft.com/microsoft-copilot-sdk-2-0-github/) | Nov 17 · PyPI | Shared Rust core; 55ms sessions (was 5.25s); 10× memory; 16× throughput; C ABI; durable sessions |
| [Microsoft Foundry IQ KG](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/foundry-iq-introducing-knowledge-graphs-engineered-for-agents/4572683) | Nov 17 · Public Preview | GQL + ontology mapping; +20% retrieval; Retriever 1 specialized model in preview |
| [TypeGraph v0.75](https://typegraph.dev/blog/an-ontology-that-holds/) | Nov 16 | Ontology constraints enforced at DB layer; store refuses violating writes; 285ms→<1ms Postgres listings |
| [Open Memory Protocol v0.6](https://ai-disclosures.org/ompi) | Nov 9 · Editors' Draft | IBM + Mozilla + 35 orgs; memory portability standard; v1 spec Q1 2027 |
| [ScaleVLA](https://arxiv.org/abs/2611.21607) | Nov 16 · HF 41↑ | 552B VLM backbone for robot control; 5× sample efficiency; real-world 40%→90%; arXiv:2611.21607 |
| [LoopFill](https://arxiv.org/abs/2611.19649) | Nov 2026 · HF 4↑ | 5.85× speedup for looped transformers (training-free); 40% above LoopAhead; arXiv:2611.19649 |
| [Calpha](https://arxiv.org/abs/2611.20986) | Nov 2026 · HF 11↑ | Protein folding natively in Qwen3.5-9B via special emission token; TM-score 0.808; arXiv:2611.20986 |
| [Latent Feedback](https://arxiv.org/abs/2611.20404) | Nov 2026 · HF 6↑ | Single feedback connection → 48% less compute or 47% less data to match Transformer loss; arXiv:2611.20404 |
| [HerAgent](https://arxiv.org/abs/2611.18443) | Nov 13 · HF | Block-level checkpointing; 90.7% env setup at 94.5% lower cost vs whole-script restart; arXiv:2611.18443 |
| [MIRIX-2.0](https://paperswithcode.co/paper/2611.12068) | Nov 9 | 91.4% LoCoMo; provenance hypergraph; SOTA 4/5 QA benchmarks; arXiv:2611.12068 |
| [SecureGARD](https://arxiv.org/abs/2611.06682v1) | Nov 4 | Ontology as governance layer; 0% ASR on AgentDojo/ASB/AgentDyn; improved task utility; arXiv:2611.06682 |
| [harness-relay](https://github.com/Agentic-System-Lab/harness-relay) | Nov 2026 · SUL-1.0 | 12-agent cross-harness group chat; Claude Code + Codex + Grok + Cursor + 8 more in parallel worktrees |
| [agentproto/ts v6.4.0](https://github.com/agentproto/ts/releases/tag/release/2026-11-17) | Nov 17 · Apache 2.0 | Circuit breakers; `accountSlots` failover; Bureau native; live browser stream `/sessions/:id/live.mjpeg` |
| [Letta Code v0.34.64](https://github.com/letta-ai/letta-code/releases) | Nov 17 | 25 releases in November; Claude Code steering during tool execution; self-compaction; retry logic |
| [FrontierMemory 1.0](https://www.frontiermemory.com/blog/v1/) | Oct 22 · newly surfaced | Learning benchmark (not recall); Opus 5.5 73.3% vs Grok 4.7 37.8%; 36pp gap |

---

## On the Horizon

- **TODAY (Nov 17–18, SF):** PortCon AI Software Factory Summit — Uber, GitHub, SpaceX, Expedia, Kelsey Hightower; self-improving validation loops as the stated next frontier.
- **Nov 18:** Anthropic ANT IPO pricing on Nasdaq — post-pricing, enterprise contract rates are live. Quiet period governs through Nov 19.
- **Nov 19:** Anthropic ANT trading begins. **DeepSeek V4 Pro retires — no auto-redirect; `deepseek-v4-pro` calls will error.** AML Cycle 2 leaderboard results (BM25 vs embedding vs graph cost-accuracy head-to-head with 50+ teams).
- **Nov 19–21:** IJCKG 2026, Bangkok — LLM-guided ontology-driven KG construction (arXiv:2609.31663).
- **Nov 18 (Congressional):** Republicans called Huang to testify; Dec 1 closed-door deposition (House), Dec 2 Nvidia GC, Dec 3 Senate Banking public hearing, Dec 10 Commerce Secretary Lutnick.
- **~Year-end:** AI Overwatch + MATCH Act + Chip Security Act NDAA passage ("high probability" per Semafor Nov 12; zero major corporate opposition remaining post-Huang). 90-day BIS grace period for SE Asia routing expires ~mid-February 2027.
- **BIS remote-access compliance deadline ~mid-February 2027:** Any team routing inference through SE Asia or European clusters to serve China-HQ customers needs a plan now.
- **GLM-6.0 "Full Self-Training" (Z.ai):** First explicit lab-level commitment to RSI as a product theme rather than research concept; 60% of HK$39B raise directed there; no timeline.
- **Moonshot HKEX IPO (Q1 2027):** $50B target; CAC data security probe ongoing; watch for pre-filing disclosure of inference infrastructure details.

**Paradigm watch — assumptions violated this cycle:**

- **GPT-6.2 Astra (Nov 17):** "A deployed frontier model accelerating AI research at research-engineer scale is a future risk, not a present milestone" → violated: OpenAI formally assessed GPT-6.2 at High self-improvement threshold today; Control Room is a production requirement now, not a speculative design.
- **exploit_agent (GTIG, Nov 16):** "Autonomous vulnerability exploitation from patch diffs requires human review of AI output" → violated: full autonomous patch→exploit cycle documented in production attacks with zero human involvement.
- **MIDNIGHT NEPTUNE (GTIG, Nov 16):** "State-sponsored supply chain attacks require code vulnerabilities (CVEs) in the target software" → violated: post-compromise edit of one JSON config file delivers persistent backdoor across all developer machines that open the repo; no CVE required.
- **ScaleVLA (arXiv:2611.21607, Nov 16):** "Small task-specific VLMs are sufficient for robot control; scaling frontier backbones doesn't transfer sample efficiency to physical manipulation" → violated: 10 demos at 552B outperforms 50 demos at 2B; frontier-scale representations generalize directly to robotic control.
- **LoopFill (arXiv:2611.19649):** "Looped (recurrent-depth) transformers have no efficient inference path; fixed-depth transformers define practical LLM deployment" → violated: 5.85× speedup via unified draft tree, training-free, preserving output distribution.
- **Calpha (arXiv:2611.20986):** "Specialized biomolecular models (AlphaFold, ESMFold) must remain separate from general-purpose LLMs" → challenged: special emission token dispatches protein folding natively in a 9B LLM generation loop at TM-score 0.808 (proof-of-concept; general knowledge accuracy declined 7.1pp).
- **Mirendil (Oct 21, now circulating):** "Pretraining a frontier coding model requires hundreds of millions in compute and large teams" → challenged: 1 researcher, $10M total, 3.5 months (needs independent verification).

---

## Portfolio Drift

No `topics.yml` amendments have been made since these recommendations began. Same escalation applies, with new evidence:

| Slug | Cycles | Proposed `topics.yml` addition |
|---|---|---|
| `mcp-supply-chain-scale` | 14+ | `mcp-security` — this week: MIDNIGHT NEPTUNE state actor (settings.json persistence), CC credential leak (2,539 credentials), exploit_agent autonomous patch→exploit, MCP ecosystem 669 skills with pre-approved unrestricted shell |
| `software-factory-democratization` | 14+ | `ai-dev-economics` — Tessl $75→$13 PR cost; Uber 70% agents; Anthropic trends report; Gartner 45% by 2028; trajectory prediction null result |
| `ide-agent-fleet-pivot` | 14+ | `ide-agents` — CC Code Mode (JS batched tool calls); Copilot SDK 2.0 (94× faster sessions); harness-relay 12-agent cross-harness |
| `open-weight-geopolitics` | 14+ | `open-weight-frontier` — BIS interim final rule enforceable; Qwen/GLM/ERNIE flagship tier closing; LongCat-2.5 Ascend-only frontier training confirmed |
| `world-model-race` | 11+ | `world-models` — ScaleVLA 552B robot control; physical AI parasitizing frontier representations |
| `agent-governance-wave-q3` | 11+ | `enterprise-ai-governance` — 8-survey convergence N>10K; 18% kill authority; IBM CAIO differentiator confirmed |
| `memory-os-wars` | 11+ | `agent-memory-infra` — OMP v0.6 (IBM+Mozilla+35 orgs) targeting OpenTelemetry-style consolidation; FrontierMemory learning benchmark |
| `anthropic-enterprise-revenue-trajectory` | 11+ | `ai-lab-financials` — ANT trading Nov 19; $81B/month run-rate; enterprise pricing reset imminent |
| `neo4j-context-engine-enterprise-ontology` | 10+ | `agent-context-layer` — Foundry IQ KG (Microsoft enters); TypeGraph DB-layer enforcement; four platforms in 28 days |
| `crowdstrike-ai-security-consolidation` | 10+ | `ai-security-ma` — $2.75B+ wave; Cisco open spec; exploit_agent accelerates the buy cycle |

**Escalation notice:** `mcp-security` recommendation has now accumulated 14+ cycles. This week produced three distinct new threat classes in the same category: a state-actor attack on harness config files, a credential leak from a trusted CC UX feature, and the first autonomous patch→exploit agent. The empirical case for a dedicated topic is now overwhelming.

---

threads: 5 standing, 5 new, 10 updated
