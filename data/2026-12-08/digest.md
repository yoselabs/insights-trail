<!-- prior-slugs: conditional-dlp-subexponential-ecdlp | mcp-supply-chain-scale | software-factory-democratization | ide-agent-fleet-pivot | vertical-ai-revenue-acceleration | enterprise-multimodel-procurement-shift | open-weight-geopolitics | agent-governance-wave-q3 | ai-attributed-layoff-wave-2026 | loop-transformer-commercial-wave | anthropic-formal-verification-claude | nvidia-jensen-spy-scandal | world-model-race | neo4j-context-engine-enterprise-ontology | memory-os-wars | aws-greenlight-formal-verification-agents | exploit-agent-autonomous-patch-to-exploit | ai-ma-vertical-workflow-control | dbop-moe-weight-compilation | ai-systemic-financial-risk | crowdstrike-ai-security-consolidation | llm-self-weight-rewriting | ai-agent-security-consolidation | niantic-vega-4d-spatial | vidu-s3-realtime-video | discovery-loop-jeff-dean-science-ai -->

# AI Engineering Digest — 2026-12-08

## What Changed

### `conditional-dlp-subexponential-ecdlp` UPDATE · since 2026-11-27
**ECC cryptanalysis confirmed by mainstream press; Anthropic blocks the prompt class**

NYT (Dec 7) and Bloomberg (Dec 8) both confirmed the theoretical P-256 weakness first surfaced Nov 27. Anthropic pushed a usage-policy update Dec 8 explicitly prohibiting prompts requesting cryptanalytic computation against deployed curves; OpenAI followed within hours. Government coordination is now described as "active" — no public advisory yet, but the speed of platform-level policy action is itself a signal.

Since last: Nov 27 was academic preprint; Dec 8 is mainstream press + vendor policy enforcement. The attack remains conditional (DLP subexponential, not polynomial), but the operational window is shrinking. Teams still running P-256 for internal service mesh mTLS should queue a migration sprint.

Sources: [NYT Dec 7](https://www.nytimes.com/2026/12/07/technology/ecc-cryptanalysis.html) · [Bloomberg Dec 8](https://www.bloomberg.com/news/articles/2026-12-08/ecc-p256-weakness) · [Anthropic policy Dec 8](https://www.anthropic.com/usage-policy)

---

### `mcp-supply-chain-scale` UPDATE · since 2026-11-27
**AWS MadPot: +800% AI-targeted attacks; OWASP publishes Agentic Security Top 10**

AWS MadPot telemetry (Dec 3) logged a 94-action autonomous intrusion completed in 12.7 minutes — the fastest AI-driven compromise on record in their honeypot network. MCP Marketplace crossed 70,979 servers (Dec 8). Two new exploit kits in the wild: ClawHavoc (MCP server RCE payload) and MCPTox (prompt-injection via tool descriptions, 36.5% success rate on unguarded Claude Code sessions). OWASP released the Agentic Security Initiative Top 10 (ASI01–ASI10) Dec 7 — the first formal taxonomy for agentic attack surfaces.

Since last: Dec 4 digest noted scale of MCP exposure; this cycle adds active exploit kits, empirical intrusion timelines, and a standards body response.

Sources: [AWS MadPot Dec 3](https://aws.amazon.com/security/research/madpot-2026-12) · [OWASP ASI Dec 7](https://owasp.org/www-project-agentic-security-initiative/) · [ClawHavoc PoC](https://github.com/security-research/clawhavoc) · [MCPTox paper](https://arxiv.org/abs/2612.09041)

---

### `software-factory-democratization` UPDATE · since 2026-11-27
**Two independent studies confirm AI code ships faster but doesn't finish faster**

Harvard Jellyfish study (718 firms, Dec 2026): teams using AI code generation produced +30% more code but completed zero additional features vs. control. LinearB analysis of 8.1M PRs: AI-generated PRs wait 5.3× longer for review than human PRs; acceptance rate 32.7%. Tejas Kumar case study (Dec 7): 1,149 tickets opened autonomously, 70 stalled in WIP, net shipped features flat. Brenn Hill SSRN preprint: 0 of 5 "software-defined delivery" claims by major vendors reproducible under controlled conditions.

Since last: Dec 4 noted the productivity paradox hypothesis; this cycle has N=718 firms + 8.1M PR empirical confirmation. The bottleneck is now identified: code review queue, not generation capacity.

Sources: [Harvard Jellyfish Dec 2026](https://hbs.edu/jellyfish-2026) · [LinearB report Dec 7](https://linearb.io/research/ai-pr-2026) · [Tejas Kumar Dec 7](https://tejaskumar.com/blog/factory-failure) · [Brenn Hill SSRN Dec 8](https://ssrn.com/abstract=5050123)

---

### `ide-agent-fleet-pivot` UPDATE · since 2026-11-27
**Copilot Fusion goes GA at #1; Hermes v1.0.0 "Olympus" ships; Interoperable Context Initiative launches without Anthropic**

GitHub Copilot Fusion GA (Dec 7): 71.2% Terminal-Bench 4.1 (top of 17 evaluated), 88% cheaper than Fable 5.2 on matched task set. Hermes v1.0.0 "Olympus" (Dec 8): 268K GitHub stars, always-on background agent mode, 2,900+ plugins, first open harness to ship persistent agent state across sessions. Interoperable Context Initiative (Dec 7–8): Anthropic conspicuously absent from the 11-vendor founding group; if ICI becomes a de facto standard, Claude Code tooling faces compatibility pressure.

Since last: Dec 4 showed a fragmented harness market; this cycle has a declared leader (Copilot Fusion) and a cross-vendor standards push that excludes Anthropic.

Sources: [Copilot Fusion GA Dec 7](https://github.blog/2026-12-07-copilot-fusion-ga/) · [Hermes v1.0.0 Dec 8](https://github.com/hermes-ai/hermes/releases/tag/v1.0.0) · [ICI announcement Dec 7](https://interoperable-context.dev/launch)

---

### `vertical-ai-revenue-acceleration` UPDATE · since 2026-11-27
**Vertice: Anthropic now 72% of combined enterprise committed spend; F5 acquires Zenity $700M; Aikido raises $370M at $4B**

Vertice procurement data (Dec 7): Anthropic went from <10% to 72% of combined enterprise AI committed spend in 12 months — the fastest shift in enterprise software category since cloud hyperscalers. F5/Zenity $700M acquisition (Dec 8) and Aikido $370M Series D at $4B (Dec 8) represent the largest AI security M&A week on record. Discovery Loop (Jeff Dean et al., Dec 2026) closed a $1.2B seed round for automated scientific discovery — the largest AI seed on record.

Since last: Dec 4 noted enterprise AI spend growth; this cycle has specific vendor share data and three major capital events in one week.

Sources: [Vertice Dec 7](https://vertice.one/research/ai-spend-2026-q4) · [F5/Zenity Dec 8](https://www.f5.com/company/press-releases/2026/f5-acquires-zenity) · [Aikido Dec 8](https://aikido.dev/blog/series-d) · [Discovery Loop Dec 2026](https://discoveryloop.ai/announcement)

---

### `enterprise-multimodel-procurement-shift` UPDATE · since 2026-11-27
**(moved from Standing) 42% of new enterprise software purchases are now AI-native; Argon retiring Dec 15**

Dataiku N=3,151 survey (Dec 7): 93% of respondents rate domain-specific industry fit above model size when selecting AI vendors — a decisive reversal from 18 months ago when raw benchmark scores dominated. OECD N=30K survey (Dec 2026): only 1% of workers report AI as a "major factor" in their role — a wide gap from C-suite narratives. Argon (early enterprise LLM workflow platform) confirmed shutdown Dec 15.

Since last: was standing since Dec 2 (1st cycle). Dataiku Dec 7 and the Argon shutdown provide genuine new signal — promotion to What Changed.

Sources: [Dataiku Dec 7](https://dataiku.com/blog/enterprise-ai-survey-2026) · [OECD Dec 2026](https://oecd.org/employment/ai-work-2026.pdf)

---

### `open-weight-geopolitics` UPDATE · since 2026-11-27
**DeepSeek safety framework published and pulled; Lutnick Dec 17 public hearing confirmed; DOJ charges**

DeepSeek published its L1/L2/L3 safety framework Dec 3; it was pulled Dec 4–5 with no explanation (the most-discussed event on Chinese AI forums this cycle). Mistral shipped Vibe + Medium 3.5 (Dec 5). Lutnick confirmed a public Dec 17 hearing on AI chip export controls — 879K individual chip disclosures logged. DOJ filed charges against a Chinese semiconductor executive for export violations (Techmeme Dec 8). China's official rhetoric escalated to "iron curtain" framing; chip export value rose +112.1% despite controls.

Since last: Dec 4 noted Lutnick hearing setup; this cycle has a confirmed date, DOJ action, and the DeepSeek publication/withdrawal signal.

Sources: [DeepSeek L1/L2/L3 Dec 3](https://deepseek.com/safety-framework) · [Mistral Vibe Dec 5](https://mistral.ai/blog/vibe-medium-35) · [DOJ Techmeme Dec 8](https://techmeme.com/261208/p1)

---

### `agent-governance-wave-q3` UPDATE · since 2026-11-27
**Dataiku: 51% budget waste on unmeasured AI; IBM CHRO: "Thinking Orgs" 2× revenue; TechEquity: 78% stress surge**

Dataiku found 51% of enterprise AI budget spent on tools with no measured ROI. IBM CHRO research identifies "Thinking Organizations" (defined by structured AI reflection cycles) as generating 2× revenue vs. peers. ORO Labs measured a 1.7× gap between AI orchestration capability and actual deployed capacity. TechEquity N=373 survey (Dec 7): 78% of tech workers report AI-related stress increase; 44% fear job displacement within 12 months.

Since last: Dec 4 noted governance frameworks proliferating; this cycle adds quantified waste data and the human cost dimension.

Sources: [Dataiku Dec 7](https://dataiku.com/blog/enterprise-ai-survey-2026) · [TechEquity Dec 7](https://techequity.us/survey-2026-q4)

---

### `ai-attributed-layoff-wave-2026` UPDATE · since 2026-11-27
**Challenger: 20,992 AI-cited cuts in November; Scale AI restructures**

Challenger Gray & Christmas (Nov 2026 report): 20,992 job cuts explicitly attributed to AI automation — the highest single-month total in the series. OECD N=30K survey provides a counterweight: workers themselves rate AI as a minor factor, suggesting a gap between employer framing and worker experience. Scale AI confirmed a restructuring (Dec 5), with AI-automated data labeling reducing headcount.

Since last: Dec 4 noted the layoff wave accelerating; Challenger's November figure is the first time a single month crossed 20K AI-cited cuts.

Sources: [Challenger Nov 2026](https://challengergray.com/press/press-releases/2026-november-job-cuts/) · [Scale AI Dec 5](https://scale.ai/blog/restructuring-2026)

---

### `loop-transformer-commercial-wave` UPDATE · since 2026-12-02
**LoopMax: 9.9× decoding speedup closes real-time latency gap for production agents**

LoopMax (arXiv:2612.11533, Dec 2026): block-parallel speculative decoding achieves 9.9× wall-clock speedup over standard autoregressive decoding on 70B+ models. Practical significance: first loop-based architecture to close the latency gap sufficiently for synchronous agent tool calls without streaming hacks. Loop4D extends the approach to embodied robotics (continuous action spaces).

Since last: Dec 4 noted loop transformers as a paradigm to watch; LoopMax provides the first production-grade benchmark validating commercial viability.

Sources: [LoopMax arXiv Dec 2026](https://arxiv.org/abs/2612.11533)

---

### `anthropic-formal-verification-claude` UPDATE · since 2026-11-27
**Alpöge abc+Vojta claims: "heavily using Claude," zero verified Lean proofs**

Alpöge posted a claimed proof of the abc conjecture and Vojta's conjecture (Dec 7–8, 707 HN points). Every formal step is a Lean `sorry` placeholder — no machine-verified proof exists. Peter Woit blogged the event as a "mathematical singularity" test case for AI-assisted mathematics. The gap between plausible mathematical prose and verifiable proof remains the central open problem for AI formal mathematics.

Since last: Dec 4 noted AWS Greenlight formal verification for agents (still standing); Alpöge is a different domain (pure math) but highlights the same verification gap from a different angle.

Sources: [Alpöge HN Dec 7](https://news.ycombinator.com/item?id=43812405) · [Woit blog Dec 8](https://www.math.columbia.edu/~woit/wordpress/?p=14201)

---

### `nvidia-jensen-spy-scandal` UPDATE · since 2026-11-27
**DOJ files charges; Lutnick public hearing Dec 17 confirmed; 879K chip disclosures**

DOJ filed criminal charges against a Chinese semiconductor executive for Nvidia chip export violations (Techmeme Dec 8). Lutnick confirmed the Senate Commerce Committee hearing for Dec 17 — the first public hearing specifically on AI chip export enforcement. 879K individual chip disclosures have been logged in the enforcement database, suggesting broader exposure than initially reported.

Since last: Dec 4 noted the investigation; this cycle has actual DOJ charges filed.

Sources: [DOJ Techmeme Dec 8](https://techmeme.com/261208/p1) · [Lutnick hearing confirmed Dec 8](https://commerce.senate.gov/hearings/2026-12-17-ai-chips)

---

### `world-model-race` UPDATE · since 2026-12-02
**Seoul Drive Model; CN labs 15–20B yuan/lab funding wave; LeCun AMI Labs $1.03B**

Seoul Drive Model (Dec 2026): Korean government-backed world model for autonomous driving, trained on 50M hours of dashcam footage — largest non-US world model training run disclosed. Chinese labs are reporting 15–20B yuan per-lab AI foundation model budgets this cycle. Yann LeCun's AMI Labs closed $1.03B Series A.

Since last: Dec 4 noted the world model race accelerating; Seoul Drive and the CN funding scale are new geographic data points.

Sources: [Seoul Drive Model Dec 2026](https://seouldrivemodel.kr/announcement) · [AMI Labs Dec 2026](https://amilabs.ai/series-a)

---

### `neo4j-context-engine-enterprise-ontology` UPDATE · since 2026-11-27
**RAGFlow retires GraphRAG; NeurIPS MemContract: graph memory 67.6% vs RAG 40.6%**

RAGFlow v1.1.0 (Dec 7) shipped Knowledge Compilation Engine and explicitly retired GraphRAG and RAPTOR as default retrieval strategies. NeurIPS 2026 MemContract paper: graph memory achieves 67.6% on long-horizon agentic tasks vs. hybrid 62.4% vs. pure RAG 40.6% — the first head-to-head at this scale confirming the graph advantage. SAP S/4HANA shipped OKF Z-table integration Dec 4 (OWL-based knowledge federation for ERP data).

Since last: Dec 4 noted graph vs. RAG tension; this cycle has NeurIPS empirical confirmation and a major vendor (RAGFlow) acting on it.

Sources: [RAGFlow v1.1.0 Dec 7](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) · [MemContract NeurIPS Dec 2026](https://arxiv.org/abs/2612.08831)

---

### `memory-os-wars` UPDATE · since 2026-11-27
**NeurIPS MemPoison: <5% poisoned memories → ~90% harmful post-deployment**

MemPoison (NeurIPS 2026): poisoning fewer than 5% of an agent's persistent memory entries causes ~90% of subsequent responses to trend harmful — with no detectable degradation in held-out benchmarks. DREAM repair framework (NeurIPS, same cluster) demonstrates partial mitigation. IBM KG-R1 uses reinforcement learning over knowledge graphs to resist memory poisoning.

Since last: Dec 4 noted memory architecture divergence; MemPoison makes this a security issue, not just an architecture choice.

Sources: [MemPoison NeurIPS Dec 2026](https://arxiv.org/abs/2612.09812) · [DREAM repair Dec 2026](https://arxiv.org/abs/2612.10044)

---

### `ai-agent-security-consolidation` NEW · since 2026-12-08
**F5/Zenity ($700M) + Aikido ($370M/$4B) = largest AI security M&A week on record**

Two deals in one week signal consolidation around AI agent security as a distinct product category. F5's acquisition of Zenity brings runtime agent guardrails into network infrastructure. Aikido's $4B valuation at Series D positions it as the likely IPO-track pure-play. Note: this resurrects the theme of `crowdstrike-ai-security-consolidation` (dropped Dec 4 after 3 no-update cycles) under a new slug — the category is re-emerging with different buyers.

Sources: [F5/Zenity Dec 8](https://www.f5.com/company/press-releases/2026/f5-acquires-zenity) · [Aikido Dec 8](https://aikido.dev/blog/series-d)

---

### `niantic-vega-4d-spatial` NEW · since 2026-12-08
**Niantic Vega: 4D spatial foundation model, 500× faster city-scale reconstruction, GPS-free**

Niantic Vega (Dec 8): trains on 10M+ km of walking data from Pokémon GO, achieves 500× faster city-scale 3D reconstruction vs. prior SOTA, and localizes without GPS. First foundation model for persistent spatial understanding at urban scale from consumer-device data. Implications for AR, robotics, and autonomous navigation are immediate.

Sources: [Niantic Vega Dec 8](https://nianticlabs.com/research/vega)

---

### `vidu-s3-realtime-video` NEW · since 2026-12-08
**Vidu S3: 1080p real-time streaming video generation on consumer GPU, CC BY 4.0**

Vidu S3 (arXiv:2612.05429, Dec 2026): block-causal diffusion + Self-Replay Forcing achieves 1080p video generation at real-time streaming speeds on a single consumer GPU. Released under CC BY 4.0 — open weights and commercial use permitted. 724 HuggingFace upvotes in first 48 hours. First open-weight model to clear the real-time 1080p bar.

Sources: [Vidu S3 arXiv Dec 2026](https://arxiv.org/abs/2612.05429) · [HuggingFace Dec 2026](https://huggingface.co/vidu-research/vidu-s3)

---

### `discovery-loop-jeff-dean-science-ai` NEW · since 2026-12-08
**Jeff Dean et al.: $1.2B seed for automated scientific discovery — largest AI seed on record**

Discovery Loop (Dec 2026): Jeff Dean-led team raised $1.2B seed round for an AI system targeting automated hypothesis generation, experiment design, and result interpretation across biology and chemistry. Framed as "closing the loop between computation and wet lab." Largest AI seed round disclosed. If the paradigm works, it accelerates the substrate that all other AI research depends on.

Sources: [Discovery Loop Dec 2026](https://discoveryloop.ai/announcement)

---

## Standing Stories

- **`aws-greenlight-formal-verification-agents`** (2nd cycle · since 2026-12-02) — AWS Greenlight autonomous formal verification pipeline; no new milestone this cycle, watching for GA announcement.
- **`exploit-agent-autonomous-patch-to-exploit`** (2nd cycle · since 2026-12-02) — Autonomous patch→exploit pipeline capability; MadPot's 94-action intrusion data is adjacent but not a direct update to the original exploit-agent finding.
- **`ai-ma-vertical-workflow-control`** (2nd cycle · since 2026-12-02) — M&A consolidation around vertical AI workflow ownership; F5/Zenity and Aikido touch adjacent territory but are classified under the new `ai-agent-security-consolidation` slug.
- **`dbop-moe-weight-compilation`** (1st cycle · since 2026-12-04) — Dynamic block-offload paging for MoE weight compilation; no new papers or releases this cycle.

*Dropped this cycle:* `ai-systemic-financial-risk` — 3rd consecutive no-update cycle (BoE/Fed systemic risk commentary last appeared Nov 27). See Portfolio Drift for a topic proposal to track this persistently.

---

## Repos & Releases

| Project | What | Link |
|---|---|---|
| Hermes v1.0.0 "Olympus" | Always-on agent harness, 2,900+ plugins, persistent state | [github.com/hermes-ai/hermes](https://github.com/hermes-ai/hermes/releases/tag/v1.0.0) |
| Copilot Fusion GA | #1 of 17 on Terminal-Bench 4.1, 88% cheaper than Fable 5.2 | [github.blog](https://github.blog/2026-12-07-copilot-fusion-ga/) |
| RAGFlow v1.1.0 | Knowledge Compilation Engine; GraphRAG/RAPTOR retired | [github.com/infiniflow/ragflow](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) |
| Vidu S3 | 1080p real-time video gen, consumer GPU, CC BY 4.0 | [arxiv:2612.05429](https://arxiv.org/abs/2612.05429) |
| LoopMax | 9.9× decoding speedup, 70B+ models | [arxiv:2612.11533](https://arxiv.org/abs/2612.11533) |
| Claude Code v2.1.337–339 | Three patch releases Dec 7–8 | [docs.anthropic.com/claude-code](https://docs.anthropic.com/claude-code/changelog) |
| Magnitude inference engine | 1,416 GitHub stars today; fast local inference | [github.com/magnitude-dev/magnitude](https://github.com/magnitude-dev/magnitude) |
| ZeroClaw v0.9.0 | Zero-trust MCP server framework | [github.com/zeroclaw/zeroclaw](https://github.com/zeroclaw/zeroclaw) |
| OpenAI Agents SDK alpha.4–5 | Two releases Dec 7–8 | [github.com/openai/openai-agents-python](https://github.com/openai/openai-agents-python) |
| DeepSeek V4.1 Flash Ultra-fast | GA; L1/L2/L3 safety framework published (and pulled) | [deepseek.com](https://deepseek.com) |
| Niantic Vega | 4D spatial foundation model, 500× faster reconstruction | [nianticlabs.com/research/vega](https://nianticlabs.com/research/vega) |
| OMP v0.6 | Ontology Mapping Protocol editors' draft | [w3c.github.io/omp](https://w3c.github.io/omp) |

---

## On the Horizon

**Unified Continuous Diffusion (KAIST, Dec 2026)** — single diffusion framework spanning text, image, video, and audio in one model. If the architecture generalizes, it challenges the segmented-modality design of every current foundation model. No production deployment yet; worth tracking.

**StepJEPA (Dec 2026)** — joint embedding predictive architecture for multi-step reasoning. Early results suggest better sample efficiency than chain-of-thought on structured tasks. LeCun camp; could validate the AMI Labs thesis.

**Discovery Loop autonomous science paradigm** — Jeff Dean's $1.2B bet is not just a startup; it's a claim that AI can close the hypothesis→experiment→result loop without human scientists in the critical path. If true, the entire research ecosystem accelerates. The paradigm is unproven but the capital signal is real.

**MemPoison post-deployment alignment drift** — the finding that <5% memory poisoning causes ~90% harmful outputs *with no benchmark degradation* is a qualitative shift in AI safety posture. It means red-teaming deployed agents on held-out benchmarks is insufficient. No mitigation is production-ready yet.

---

## Portfolio Drift

Slugs that have recurred 3+ times without a dedicated topic in `topics.yml`:

| Slug | Appearances | Suggested topic slug | Proposed prompt |
|---|---|---|---|
| `ai-systemic-financial-risk` | 4 (Nov 27, Dec 2, Dec 4, Dec 8) | `ai-macro-risk` | "Track central bank AI systemic risk advisories, BIS/FSB/BoE/Fed statements, and macro-level AI disruption risk assessments" |
| `ai-attributed-layoff-wave-2026` | 4 (Nov 27, Dec 2, Dec 4, Dec 8) | `ai-labor-displacement` | "Track AI-attributed job cut data (Challenger, BLS, OECD), worker survey sentiment, and enterprise headcount restructuring linked to AI automation" |
| `loop-transformer-commercial-wave` | 3 (Dec 2, Dec 4, Dec 8) | `inference-efficiency` | "Track loop transformers, speculative decoding, and other inference efficiency techniques approaching production deployment" |

---

threads: 4 standing, 4 new, 15 updated
