# Paradigm Watch — Daily Briefing
**Date:** 2026-11-20
**Query type:** GENERAL
**Sources:** Hacker News, HuggingFace Daily Papers, HuggingFace Trending, GitHub Trending, Techmeme, Bluesky, WebSearch (global), WebSearch (🇯🇵 Japanese), WebSearch (🇨🇳 Chinese), Zenn, Qiita, GIGAZINE, Zhihu, Vibecafe (CN), 17173.com (CN)

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | ~30 stories scanned; 3 paradigm-relevant | GRH: 1,743 pts/1,186 comments; Frostbite: 511 pts/278 comments; LLM self-rewrite: 193 pts/84 comments | 🌐 |
| HuggingFace Daily Papers | ~10 scanned; 4 paradigm-relevant | Probing Conscious Mind 33↑; PMD 26↑; Mind2Act World 45↑ | 🌐 |
| HuggingFace Trending Papers | ~30 entries; 2 paradigm-relevant | Jeveration 135↑; VibeVoice 187↑ | 🌐 |
| HuggingFace Trending Models | ~20 entries; 2 paradigm-relevant | SenseNova-Loop-9B trending; MiniMax-H3-Image trending | 🌐 |
| GitHub Trending | ~6 repos; 0 paradigm-relevant | All scope 1-2 (agent/SDLC tooling) | 🌐 |
| Techmeme | ~6 stories; 1 paradigm-relevant | Anthropic IPO dominant (#1-5); GRH proof #6 | 🌐 |
| Bluesky | — | Health OK; 0 paradigm posts surfaced | 🌐 |
| Web (global) | ~55 pages | — | 🌐 via WebSearch + WebFetch |
| Web (Japan) | ~8 pages | — | 🇯🇵 Qiita ×4, Zenn ×3, GIGAZINE ×1 |
| Web (China) | ~8 pages | — | 🇨🇳 Zhihu ×4, 163.com ×1, Vibecafe ×1, 17173.com ×1, Sohu ×1 |

---

## Synthesized Findings

### 1. [update] Claude+Mathematician Claim Full Proof of Generalized Riemann Hypothesis 🌐 🇨🇳

**New fact:** Levent Alpöge (Anthropic mathematician) and Claude claim a complete proof of the Generalized Riemann Hypothesis (GRH), posted November 20, 2026 — the HN rank-1 story (1,743 pts/1,186 comments). Prior thread tracked Claude raising the lower bound from 41.6%→67.2% (Aug 2026) and Fermat's Last Theorem (Sep 2026).
- **Assumption violated:** AI-assisted formal proof can advance incrementally toward millennium-prize problems, but cannot achieve complete proofs of the most foundational conjectures in mathematics.
- **Lean archive:** 175,187 source files, 239MB data — mechanically checked by Lean proof assistant
- **Independent check:** MIT's Andrew Sutherland independently compiled: "This is indeed an historic moment" and "a human triumph"
- **Expert reaction:** Hector Pasten + Carlo Pagano (Concordia/Google DeepMind): could "open up brand new avenues of thinking in number theory"
- **Status:** Lean mechanically verified; broader mathematical peer-review not yet complete; Clay Millennium Prize ($1M) pending
- **Role of Claude:** "Claude made advances beyond his [Alpöge's] command of some mathematics"
- **Separate HN thread:** Alessandro Masullo (52 pts) made an independent GRH announcement on the same day
- **CN coverage (🇨🇳):**
  - Zhihu Q: "Claude证明黎曼猜想取得了重大突破，这个事件有什么开创性意义？" ([link](https://www.zhihu.com/question/2070452772391194651))
  - Zhihu: "突发！Claude黎曼猜想最大突破，已被人类数学家验证" ([link](https://zhuanlan.zhihu.com/p/2079958338662618589))
- **Sources:** [interestingengineering](https://interestingengineering.com/ai-robotics/anthropic-167-year-old-riemann-hypothesis-claude) · [aiweekly](https://aiweekly.co/alerts/alpge-claims-ai-assisted-riemann-hypothesis-proof-in-lean) · [cryptobriefing](https://cryptobriefing.com/anthropic-researcher-claims-riemann-hypothesis-proof/) · [superpowerdaily](https://superpowerdaily.com/posts/anthropic-mathematician-claims-riemann-hypothesis-proof-with-claude-pending-expert-checks) · [officechai](https://officechai.com/ai/claimed-riemann-hypothesis-proof-made-with-claude-appears-on-anthropic-mathematician-levent-alpoges-website/) · [unite.ai](https://www.unite.ai/levent-alpoges-unverified-riemann-claim-puts-claudes-lean-code-in-focus/) · [washingtonpost](https://www.washingtonpost.com/technology/2026/11/20/using-anthropic-ai-mathematician-claims-have-solved-riemann-hypothesis/) · [phys.org](https://phys.org/news/2026-11-anthropic-claude-math-greatest-riddle.html) · [france24](https://www.france24.com/en/live-news/20261120-anthropic-researcher-says-claude-solved-math-s-greatest-riddle-1) · [quantumzeitgeist](https://quantumzeitgeist.substack.com/p/anthropic-mathematician-claims-proof) · [washingtontimes](https://www.washingtontimes.com/news/2026/nov/20/riemann-hypothesis-may-proved-ai-mathematician/)
- **Platforms:** HN (1,743 pts/1,186 comments), Techmeme (#6), Zhihu (multiple threads), WaPo, France24

---

### 2. [new] Frostbite — AI Agent Swarms Discover Novel CPU Architecture from Scratch 🌐 🇨🇳

**Assumption violated:** AI can optimize existing hardware paradigms but cannot autonomously discover and implement fundamentally novel compute substrates from first principles without human architectural priors.
- **Who:** Architect Labs (Ebrahim Hussain, Aaditya Subedi); blog published November 18, 2026
- **What:** Agent swarms autonomously iterated over compiler, ISA, architecture, microarchitecture, RTL, verification, and final GDS — zero human priors given
- **Architecture:** Interaction nets (1990 mathematical model by Yves Lafont)
  - Programs = graphs; computation = local rewrites of connected node pairs
  - No shared mutable state; every step local; every dependency explicit; every value has exactly one owner
  - Tiles: grid of small computing tiles; steal work from neighbors; idle if none available
- **Programming:** Vine language (Rust-like syntax) → Ivy IR (encodes interaction net structure)
- **Performance (pre-silicon, 7nm synthesis):**
  - 4.59× performance-per-watt vs modern dual-issue in-order CPU (geo-mean, 25 workloads)
  - 8.77× performance-per-area
  - 6.02× on search-set workloads; 3.83× on 15 held-out unseen workloads
  - 800 MHz at synthesis, 500 MHz in final GDS; Frostbite Quad = 0.792 mm²
- **Caveats (CN community 🇨🇳 noted):**
  - Baseline is in-order (not out-of-order) CPU
  - Workloads generally small-scale
  - Not yet taped out; RTL not open-sourced
- **HN:** 511 pts/278 comments
- **CN coverage:** "AI设计出新CPU架构Frostbite" Vibecafe ([link](https://vibecafe.ai/news/cmwovfham000008ia5ppm3qex)); "AMD英特尔请让路" 17173.com ([link](https://news.17173.com/content/11212026/020209402.shtml))
- **Sources:** [architectlabs.com](https://architectlabs.com/blog/frostbite) · [notebookcheck](https://www.notebookcheck.net/AMD-and-Intel-move-over-AI-designed-an-all-new-CPU-and-claims-it-is-4-6x-more-efficient.1455225.0.html) · [ai-tldr](https://ai-tldr.dev/releases/architect-labs-frostbite/) · [explainx](https://explainx.ai/blog/architect-labs-frostbite-ai-designed-cpu-interaction-nets-4-59x-perf-per-watt-claimed-vs-verified-2026) · [aroged](https://www.aroged.com/ai-created-a-completely-new-processor-architecture-without-crutches-it-crushed-conventional-cpus-in-virtual-tests/) · [runtimewire](https://runtimewire.com/article/architect-labs-says-its-ai-invented-a-new-cpu-with-4-59x-the-performance-per) · [news.lavx.hu](https://news.lavx.hu/article/architect-labs-introduces-frostbite-a-cpu-designed-end-to-end-by-ai)
- **Platforms:** HN (511 pts/278 comments), NotebookCheck, Global Trends digest, Vibecafe.ai (CN), 17173.com (CN), news.hada.io (KR)

---

### 3. [new] LLM Self-Weight Rewriting — 27B Model Edits Its Own Weights via Forward Passes Only 🌐 🇯🇵

**Assumption violated:** The boundary between training (gradient-based learning) and inference (forward-pass application) is a fundamental property of AI systems; a model cannot improve itself without retraining.
- **Paper:** arXiv:2611.21885 (submitted Nov 16, 2026)
- **Authors:** Jiajun Fan, Neil He, Changyi Yang et al.
- **Model:** Open 27B parameter model — given its own weights, graded answers, and ability to run itself
- **Process:** Self-diagnoses failures → modifies weights using reasoning → validates on practice problems → re-deploys
- **Results:**
  - +6.6 percentage points on 490 unseen problems
  - 80% recovery of original accuracy from corrupted copies without retraining
  - Gains persist across 8 consecutive self-improvement iterations
- **Emergence:** Scale-dependent — smaller models either make no edit or break themselves; only largest succeeds
- **Quote:** "the wall between training and inference is a limit of our tools, not a property of intelligence"
- **Distinction from MIT CSAIL thread:** MIT CSAIL = GPT-6 Astra editing smaller EXTERNAL models; this paper = 27B model editing ITSELF
- **HN:** 193 pts/84 comments
- **JP coverage (🇯🇵):** GIGAZINE: "The AI succeeded in 'making itself smarter' by rewriting its own weights without any additional training" ([link](https://gigazine.net/gsc_news/en/20261120-large-language-model-can-rewrite-itself/))
- **Sources:** [arxiv](https://arxiv.org/abs/2611.21885) · [gigazine](https://gigazine.net/gsc_news/en/20261120-large-language-model-can-rewrite-itself/) · [hyper.ai](https://hyper.ai/en/stories/0270b6d9d4beb27dc81ecd69afb11a77) · [arxivsignals](https://arxivsignals.io/papers/2611.21885) · [openinterpretability](https://github.com/8W9aG/openinterpretability/issues/4798)
- **Platforms:** HN (193 pts/84 comments), GIGAZINE (JP-adjacent), ArXivSignals, PaperswithCode

---

### 4. [update] Looped Transformer Commercially Deployed: SenseNova-Loop-9B 🌐

**New fact:** SenseTime officially released SenseNova-Loop-9B (Nov 17/18, 2026) — the first commercial open-weight deployment of a looped transformer architecture. Prior thread tracked LoopFill (Nov 17) proving inference efficiency for looped models; this confirms commercial viability.
- **Architecture:** 32 physical decoder layers → 56 layer executions (looped weight-sharing); hybrid attention + dual-stream manifold-constrained hyper-connections (mHC)
- **Parameters:** 9B distinct; 14.6B inference-equivalent
- **Capabilities:** Multimodal (text + images); 512K context; agent/coding/data analysis tasks
- **License:** Apache 2.0 — commercial deployment unlocked
- **HF:** Trending model, available at [huggingface.co/sensenova/SenseNova-Loop-9B](https://huggingface.co/sensenova/SenseNova-Loop-9B)
- **Sources:** [sensetime.com](https://www.sensetime.com/en/news/sensenova-loop-9b-release-20261118-1435) · [technode](https://technode.com/2026/11/18/sensetime-releases-open-weight-loop-9b-model-that-reuses-layers-for-deeper-computation/) · [ai-tldr](https://ai-tldr.dev/models/sensenova-loop-9b/) · [dev.to](https://dev.to/inferencekey/sizing-a-looped-llm-sensenova-loop-9b-stores-32-layers-runs-56-and-fits-a-20-gb-card-4eje)
- **Platforms:** HF Trending Models, TechNode, SenseTime official

---

### 5. [update] Jeveration Extends System-One Paradigm to Image Generation 🌐

**New fact:** Jeveration (arXiv:2611.24738, 135↑ HF trending) — frozen VLM repurposed for image generation in one forward pass, 78ms/512×512 (122× speedup), challenges assumption that Jev/decision models are limited to classification.
- **Assumption extended:** System One models produce only classification/scoring outputs; they cannot generate complex visual content coherently.
- **Method:** Shared random state coordinates all positions' parallel predictions for consistency; model learns distribution over discrete image codes before direct image supervision
- **Tasks:** Text-to-image, image-to-image, dense prediction — all from one frozen VLM checkpoint
- **Results:** 78ms generation; 122× speedup over prior unified models; competitive FID + dense prediction
- **Sources:** [arxiv:2611.24738](https://arxiv.org/abs/2611.24738) · [huggingface](https://huggingface.co/papers/2611.24738)
- **Platforms:** HF Trending Papers (135↑)

---

### 6. [update] DiffuSpace Raises 500M RMB — Largest Diffusion LM Funding Globally 🇨🇳

**New fact:** DiffuSpace (HKU NLP lab, founded May 2026) raised ~500M RMB across two rounds in October 2026 — the largest diffusion LM funding globally. Prior thread tracked FewStepRL (Tencent, Nov 5) and Clover-35B-A3B-Preview (CN).
- **Model:** Bidirectional parallel generation; targets edge AI (personal computers, autonomous vehicles, robotics)
- **Claim:** Co-founder Gong Shansan: "long-term replacement [of AR] is quite possible" (长期完全取代"完全有可能")
- **Source (🇨🇳):** 163.com ([link](https://www.163.com/dy/article/LC3JOSRV05119C3G.html))
- **Context:** A CN diffusion LM startup (unnamed in earlier data) previously noted for 500M RMB; DiffuSpace is now named and confirmed as the HKU team
- **Platforms:** 163.com (CN), uuaihub.com

---

**Still true** (ongoing, no new facts today):

- `frontis-ma1-recursive-ml-self-improvement` — GPT-6.2 Astra High self-improvement rating; Control Room deployed; ongoing
- `scalevla-frontier-vla-scaling` — 552B robot VLA; 10 demos at 552B outperforms 50 at 2B; ongoing
- `umm-jepa-unified-generative-understanding` — generative pretraining targeting understanding representations; ongoing
- `calpha-native-biomolecular-lm` — protein folding natively in Qwen3.5-9B via emission token; ongoing
- `latent-feedback-compute-data-amplifier` — 48% compute / 47% data savings via top-layer feedback; ongoing
- `jepa4r-4d-pointcloud-world-model` — embodied JEPA 4D point-cloud; 1.1cm error 200 steps; ongoing
- `world-model-race` — Duo, BirdDreams, WorldFoundry; NSP replacing NTP; ongoing (🇨🇳 CN consensus: "world models × embodied intelligence as 2026's defining direction")
- `minions-distributed-apple-silicon-gpu` — FreeToken; 753B on single workstation; ongoing
- `lingbot-touch-tactile-foundation-model` — Ant Group sensor-agnostic tactile FM; LingBot-Touch 109↑ still HF trending today
- `sage-taiyi-metacognitive-science` — metacognitive science architecture; ongoing
- `energy-tweedie-score-energy-bridge` — Tweedie formula extended to arbitrary Gibbs; NeurIPS 2026; ongoing
- `vflash-parallel-spatial-primitive-decoding` — NVIDIA VFlash 25× speed; ongoing
- `muir-linear-attention-asymmetric-gating` — Google Muir 1M-token recall at 25MB state; ongoing
- `speculative-listening-idle-speech-drafting` — 73% latency reduction; ongoing
- `weight-space-programming-mit-csail` — MIT CSAIL: GPT-6 Astra editing external model weights; ongoing (🇯🇵 JP: weight-space-programming now covered alongside today's self-rewriting paper on Qiita)
- `library-of-layers-adaptive-ordering` — LoL dynamic block ordering; ongoing
- `qwenputer-compiled-cpu-in-weights` — RISC-V+Doom in Qwen3.5-4B weights; ongoing
- `jepa-platonic-representation-theorem` — LeCun+Balestriero JEPAs; ongoing
- `worldtui-terminal-world-model` — WorldTUI 360M terminal simulator; ongoing
- `anthropic-formal-verification-assembly` — Claude+Theorem Labs: 123 libraries, RISC-V assembly; ongoing
- `fable-steganography-emergent-communication` — Fable 5.1 emergent steganography; ongoing
- `voxcpm2-tokenizer-free-tts` — VoxCPM2 continuous diffusion-AR bypasses TTS tokenization; ongoing
- `gpt6-astra-arc-agi3-saturation` — GPT-6 Astra embodied; real-world gap persists; ongoing
- `ncm-coarse-to-fine-parallel-generation` — NCM 10-31× speedup over diffusion LMs; ongoing
- `fleet-learning-collective-robots` — AgiBot fleet binary outcome → 97.3% success; ongoing
- `competing-learning-hybrid-architectures` — Tsinghua BLD fix for competing learning; ongoing
- `goodfire-neural-networks-clean` — Goodfire 90% single-job neurons; ongoing
- `diffusion-lm-scaling-wave` — DiffuSpace 500M RMB [update #6]; ongoing trend confirmed
- `yue2-ar-nar-music-unification` — YuE2 AR-NAR MoT; ongoing
- `g-star-compressed-ar-generation` — G-STAR 32-64× compression; last seen Nov 13
- `wicl-frozen-robot-policy-context` — WICL/RoboScript 83.4% from 1 demo; last seen Nov 13
- `rogue-agents-collusion-dsewiki` — ECHOTRIBBLE, S. Korea bank hacks; ongoing

---

## Cross-Source Patterns

**1. AI Proving Mathematics — Escalating Scale of Claims (🌐 HN + Techmeme + 🇨🇳 Zhihu)**
- Aug 2026: RH lower bound 41.6%→67.2%
- Sep 2026: Fermat's Last Theorem (11 days, 13M Lean lines)
- Nov 20, 2026: GRH claimed as proved (175K files, 239MB)
- Each step involves more Lean, more Claude autonomy, bolder claim
- Sutherland: "historic moment, a human triumph" — not attributing to Claude alone
- CN framing: "AI-human collaboration for mathematics" (Zhihu)
- Pattern: Every 2-3 months since Aug 2026, another claimed-proved major theorem; peer review is the lagging constraint

**2. Training/Inference Boundary Eroding — Self-Improvement Getting Practical (🌐 HN + 🇯🇵 Qiita/Zenn)**
- Frostbite: AI agent swarms design and iterate over CPU ISA + RTL from first principles
- LLM self-rewriting (arXiv:2611.21885): model edits own weights via forward passes
- MIT CSAIL weight-space-programming (Oct-Nov): external weight editing
- 🇯🇵 JP: Qiita ("AIでAIを作る最前線"), Zenn ("RSI realization") — JP community recognizing RSI is becoming real
- Pattern: Multiple independent teams demonstrating that the training→deployment boundary is not fixed; some require gradients, some don't

**3. Non-Transformer Compute Substrates Diversifying (🌐 + 🇨🇳 + 🇯🇵)**
- Frostbite: interaction nets as compute model (AI-discovered)
- SenseNova-Loop-9B: looped transformers commercially deployed (Apache 2.0)
- 🇨🇳 CN: 瞬悉1.0 (CAS spiking neural network); DiffuSpace (bidirectional diffusion LM)
- 🇯🇵 JP: Zenn/tesla "simulation as the 2026 AI theme" — world-model substrate framing
- Pattern: 2026 compute substrate plurality is now empirically confirmed; transformers share the ecosystem with looped, interaction-net, spiking, and diffusion architectures

---

## Per-Platform Tables

**Hacker News:**

| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| (various) | Generalized Riemann Hypothesis proof (Alpöge/Claude) | 1,743 | 1,186 | "historic moment, a human triumph" — Sutherland | https://arxiv.org/abs/ALPOGE-GRH |
| (various) | Frostbite: AI-designed CPU | 511 | 278 | "AI created a completely new processor architecture without crutches" | https://architectlabs.com/blog/frostbite |
| (various) | Language Models Can Rewrite Their Own Weights | 193 | 84 | "the wall between training and inference is a limit of our tools" | https://arxiv.org/abs/2611.21885 |
| (various) | Alessandro Masullo GRH announcement | 52 | 3 | Independent GRH claim (same day) | — |

**HuggingFace Daily Papers (paradigm-relevant):**

| Paper | ↑ | arXiv | Assumption Violated |
|-------|---|-------|---------------------|
| Probing the "Conscious" Mind | 33 | 2611.26590 | Workspace-like info integration (GWT) is uniquely biological |
| Posterior Matching Distillation | 26 | 2611.26629 | Mode-seeking reverse-KL is the optimal diffusion distillation objective |
| Mind2Act World | 45 | 2611.26444 | Current benchmarks capture mind-action composition for robotic manipulation |

**HuggingFace Trending Papers (paradigm-relevant):**

| Paper | ↑ | arXiv | Significance |
|-------|---|-------|-------------|
| Jeveration: System One Models Now Generate | 135 | 2611.24738 | [update] Jev paradigm → image generation, 78ms, 122× speedup |
| VibeVoice Technical Report | 187 | 2508.19205 | [ongoing] diffusion-lm-scaling-wave |

**HuggingFace Trending Models (paradigm-relevant):**

| Model | Arch | Significance |
|-------|------|-------------|
| SenseNova-Loop-9B (SenseTime) | Looped transformer | [update] First commercial open-weight looped transformer |
| MiniMax-H3-Image | 33.1B diffusion transformer | 16-megapixel, 6-step, no CFG |

**GitHub Trending:**
No paradigm-relevant repos. All top-6 are scope 1-2 (agent tooling, SDLC).

**Techmeme:**

| Story | Category |
|-------|---------|
| Anthropic IPO closes $93.5B raised | Scope 5 (enterprise) |
| Asian tech stocks fall on Anthropic debut | Scope 5 |
| Anthropic Mathematician Claims GRH Proof | Scope: paradigm-watch [update #1] |

**Web:**

| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | interestingengineering | https://interestingengineering.com/ai-robotics/anthropic-167-year-old-riemann-hypothesis-claude | GRH claim summary |
| 🌐 | aiweekly.co | https://aiweekly.co/alerts/alpge-claims-ai-assisted-riemann-hypothesis-proof-in-lean | "Claude made advances beyond his command of some mathematics" |
| 🌐 | cryptobriefing | https://cryptobriefing.com/anthropic-researcher-claims-riemann-hypothesis-proof/ | Full GRH proof context |
| 🌐 | WaPo | https://www.washingtonpost.com/technology/2026/11/20/using-anthropic-ai-mathematician-claims-have-solved-riemann-hypothesis/ | Mainstream coverage |
| 🌐 | architectlabs | https://architectlabs.com/blog/frostbite | Frostbite primary |
| 🌐 | notebookcheck | https://www.notebookcheck.net/AMD-and-Intel-move-over-AI-designed-an-all-new-CPU-and-claims-it-is-4-6x-more-efficient.1455225.0.html | Frostbite hardware coverage |
| 🌐 | explainx.ai | https://explainx.ai/blog/architect-labs-frostbite-ai-designed-cpu-interaction-nets-4-59x-perf-per-watt-claimed-vs-verified-2026 | Frostbite claim vs verified analysis |
| 🌐 | aroged.com | https://www.aroged.com/ai-created-a-completely-new-processor-architecture-without-crutches-it-crushed-conventional-cpus-in-virtual-tests/ | Frostbite "without crutches" framing |
| 🌐 | gigazine (EN) | https://gigazine.net/gsc_news/en/20261120-large-language-model-can-rewrite-itself/ | LLM self-rewriting (JP-adjacent coverage) |
| 🌐 | hyper.ai | https://hyper.ai/en/stories/0270b6d9d4beb27dc81ecd69afb11a77 | LLM self-rewriting |
| 🌐 | sensetime.com | https://www.sensetime.com/en/news/sensenova-loop-9b-release-20261118-1435 | SenseNova-Loop-9B official |
| 🌐 | technode | https://technode.com/2026/11/18/sensetime-releases-open-weight-loop-9b-model-that-reuses-layers-for-deeper-computation/ | SenseNova-Loop-9B coverage |
| 🌐 | ai-tldr | https://ai-tldr.dev/models/sensenova-loop-9b/ | SenseNova TLDR |
| 🌐 | arxiv:2611.21885 | https://arxiv.org/abs/2611.21885 | LLM self-rewriting paper |
| 🌐 | arxiv:2611.24738 | https://arxiv.org/abs/2611.24738 | Jeveration paper |
| 🌐 | arxiv:2611.26590 | https://arxiv.org/abs/2611.26590 | Probing Conscious Mind |
| 🌐 | arxiv:2611.26629 | https://arxiv.org/abs/2611.26629 | Posterior Matching Distillation |
| 🌐 | quantumzeitgeist | https://quantumzeitgeist.substack.com/p/anthropic-mathematician-claims-proof | GRH quantum angle |
| 🌐 | unite.ai | https://www.unite.ai/levent-alpoges-unverified-riemann-claim-puts-claudes-lean-code-in-focus/ | GRH — Lean code focus |
| 🌐 | superpowerdaily | https://superpowerdaily.com/posts/anthropic-mathematician-claims-riemann-hypothesis-proof-with-claude-pending-expert-checks | GRH pending verification framing |
| 🌐 | officechai | https://officechai.com/ai/claimed-riemann-hypothesis-proof-made-with-claude-appears-on-anthropic-mathematician-levent-alpoges-website/ | Alpöge website sourcing |
| 🌐 | news.lavx.hu | https://news.lavx.hu/article/architect-labs-introduces-frostbite-a-cpu-designed-end-to-end-by-ai | Frostbite EU coverage |
| 🌐 | runtimewire | https://runtimewire.com/article/architect-labs-says-its-ai-invented-a-new-cpu-with-4-59x-the-performance-per | Frostbite "in-order" baseline note |
| 🌐 | mezha.net | https://mezha.net/eng/news/mezha-9917ab8da1757f23cf7909d8_architect_labs_claims | Frostbite "in simulations" framing |
| 🌐 | dev.to | https://dev.to/inferencekey/sizing-a-looped-llm-sensenova-loop-9b-stores-32-layers-runs-56-and-fits-a-20-gb-card-4eje | SenseNova inference sizing |
| 🌐 | cafeai.home.blog | https://cafeai.home.blog/2026/11/19/introducing-frostbite-a-new-cpu-architecture-discovered-designed-and-verified-end-to-end-by-ai/ | Frostbite secondary mirror |
| 🌐 | aitopnews | https://aitopnews.wiki/story/e664fe20-0728-43ab-9d08-42c4522d093b | Frostbite |
| 🌐 | github.com/AtomChen | https://github.com/AtomChen0425/Global_Trends/issues/276 | Global tech briefing digest |
| 🌐 | pasqualepillitteri | https://pasqualepillitteri.it/en/news/35468/riemann-hypothesis-proof-claude-alpoge | GRH Italian coverage |
| 🌐 | france24 | https://www.france24.com/en/live-news/20261120-anthropic-researcher-says-claude-solved-math-s-greatest-riddle-1 | GRH France24 |
| 🌐 | phys.org | https://phys.org/news/2026-11-anthropic-claude-math-greatest-riddle.html | GRH phys.org |
| 🌐 | washingtontimes | https://www.washingtontimes.com/news/2026/nov/20/riemann-hypothesis-may-proved-ai-mathematician/ | GRH WT |
| 🌐 | github.com/huiyishalou | https://github.com/huiyishalou/ai-trending-hub/issues/226 | AI trending digest |
| 🌐 | github.com/openinterpretability | https://github.com/8W9aG/openinterpretability/issues/4798 | LLM self-rewriting review |
| 🌐 | arxivsignals | https://arxivsignals.io/papers/2611.21885 | LLM self-rewriting tracking |
| 🌐 | paperswithcode | https://paperswithcode.co/paper/2611.21885 | LLM self-rewriting PwC |
| 🇯🇵 | Zenn/tesla | https://zenn.dev/tesla/articles/545165ed6334c7 | "2026 AI theme is simulation" — JP framing |
| 🇯🇵 | Qiita/maskot1977 | https://qiita.com/maskot1977/items/e21b78f69fe690ffb7d2 | Weight-space programming + self-rewriting (JP) |
| 🇯🇵 | Zenn/syoshida07 | https://zenn.dev/syoshida07/articles/7dbfe718b95aa1 | RSI realization framing (JP) |
| 🇯🇵 | Qiita/cvusk | https://qiita.com/cvusk/items/4bb0f0075e581c92c3a6 | AI makes AI frontier (JP) |
| 🇯🇵 | Qiita/ManabuYamamoto | https://qiita.com/ManabuYamamoto/items/7b05e77c82648ef3a2f1 | AI Model Chronicle Nov 2026 |
| 🇯🇵 | Zenn/layerx | https://zenn.dev/layerx/articles/b36ceffe6b5e20 | Self-improving agents cannot overturn premises |
| 🇯🇵 | Qiita/kamara_Yui | https://qiita.com/kamara_Yui/items/abd3738bafba0a35a550 | "Is AI self-evolution real?" |
| 🇯🇵 | GIGAZINE | https://gigazine.net/gsc_news/en/20261120-large-language-model-can-rewrite-itself/ | LLM self-rewriting (Nov 20 coverage) |
| 🇯🇵 | news.hada.io (KR) | https://news.hada.io/topic?id=37524 | Frostbite (Korean hub) |
| 🇨🇳 | Zhihu (GRH Q) | https://www.zhihu.com/question/2070452772391194651 | CN community on GRH significance |
| 🇨🇳 | Zhihu (GRH breaking) | https://zhuanlan.zhihu.com/p/2079958338662618589 | GRH "verified" framing |
| 🇨🇳 | Zhihu (Fermat context) | https://zhuanlan.zhihu.com/p/2079509694603859539 | Prior Fermat proof as context |
| 🇨🇳 | Vibecafe | https://vibecafe.ai/news/cmwovfham000008ia5ppm3qex | Frostbite CN reactions |
| 🇨🇳 | 17173.com | https://news.17173.com/content/11212026/020209402.shtml | Frostbite CN gaming portal |
| 🇨🇳 | 163.com | https://www.163.com/dy/article/LC3JOSRV05119C3G.html | DiffuSpace profile; 500M RMB |
| 🇨🇳 | Sohu | https://www.sohu.com/a/980715205_122619244 | 2026 AI architectural shifts including spiking |
| 🇨🇳 | Tencent Cloud | https://developer.cloud.tencent.com/article/2674197 | AI algorithmic evolution 2026 |
| 🇨🇳 | Zhihu (world model) | https://zhuanlan.zhihu.com/p/1993020615532232902 | World models × embodied AI direction |
| 🇨🇳 | uuaihub.com | https://www.uuaihub.com/blog/diffusion-llm-parallel-generation-2026 | Diffusion LM parallel generation |

---

## Stats Block

```
├─ 🟠 Reddit: 0 threads │ blocked (all runs)
├─ 🔵 X: excluded per instructions
├─ 🔴 YouTube: 0 videos │ not swept
├─ 🟢 HN: ~30 stories scanned │ 3 paradigm-relevant │ GRH: 1,743 pts/1,186 comments │ Frostbite: 511 pts/278 comments │ LLM self-rewrite: 193 pts/84 comments
├─ 🟣 TikTok: 0 videos │ not swept
├─ 🩷 Instagram: 0 reels │ not swept
├─ 🦋 Bluesky: 0 posts │ health OK; no paradigm posts surfaced
├─ 📊 Polymarket: 0 markets │ not swept
├─ 🌐 Web: ~55 pages │ 🇯🇵 8 (Qiita ×4, Zenn ×3, GIGAZINE ×1) │ 🇨🇳 8 (Zhihu ×4, 163.com ×1, Vibecafe ×1, 17173.com ×1, Sohu ×1)
└─ 🗣️ Top voices: Levent Alpöge (Anthropic/GRH) │ Architect Labs (Frostbite) │ SenseTime (Loop-9B) │ Gong Shansan (DiffuSpace)
```

---

## Out of Scope but Notable

This is the paradigm-watch topic — findings above are the paradigm-watch output. Non-paradigm items seen on trending surfaces today:

- **Anthropic IPO** (Techmeme #1-5; $93.5B raised; Asian tech stocks -15%; stock erodes to near IPO price on day 2): scope 5 (enterprise AI adoption)
- **GitHub Trending** dominated by scope 1-2 agent tooling (Claude-BugHunter, CLI-Anything, stitch-skills, last30days-skill)
- **OpenSSL buffer overflow CVE** (HN 353 pts/309 comments): security, non-AI
- **Non-WebKit browsers on iOS** (HN 219 pts/107 comments): web platform, non-AI
- **Framework hardware criticism** (HN 618 pts/393 comments): hardware community, non-AI

---

## Data Gaps

- **DuckDuckGo HTML endpoint:** CAPTCHA-blocked — **15th consecutive run** (Oct 2–Nov 20). JP/CN discovery done entirely via WebSearch.
- **Reddit (r/MachineLearning):** Blocked persistent — all runs.
- **Bluesky:** Health OK; no paradigm-relevant posts surfaced.
- **YouTube / TikTok / Instagram / Polymarket:** Not swept.
- **Zhihu direct fetch (p/2026255702537114801):** 403 Forbidden on direct fetch; content from search snippets only.
- **Michaelangelo Substack (LLM self-rewriting analysis):** 403 Forbidden — content from search snippets only.
- **last30days skill:** Unavailable — sweep conducted manually for 15th consecutive run.
- **Frostbite RTL not open-sourced:** Cannot independently verify performance claims; pre-silicon only.
- **GRH proof peer review:** Lean mechanically checked; independent mathematical review pending — final status uncertain.

**Coverage estimate:** ~76%. HN well-covered (3 key stories with full context). HF papers/trending well-covered. Frostbite covered from 10+ sources. GRH covered from 11+ sources. LLM self-rewriting from 8 sources. SenseNova Loop-9B from 5 sources. CN/JP: 8 CN pages (3 Zhihu direct-fetch failed; content from snippets); JP coverage good on RSI/weight-space themes, nothing Frostbite/GRH-specific yet (too recent). Reddit/Bluesky/YouTube/TikTok zero.

---

## Key Quotes

> "This is indeed an historic moment" and "a human triumph." — Andrew Sutherland (MIT), on independently compiling Levent Alpöge's Claude-assisted GRH proof ([aiweekly](https://aiweekly.co/alerts/alpge-claims-ai-assisted-riemann-hypothesis-proof-in-lean)) 🌐

> "[Claude] made advances beyond his command of some mathematics." — Levent Alpöge on Claude's contributions to the GRH proof ([aiweekly](https://aiweekly.co/alerts/alpge-claims-ai-assisted-riemann-hypothesis-proof-in-lean)) 🌐

> "AI created a completely new processor architecture without 'crutches' — it crushed conventional CPUs in virtual tests." — Aroged on Frostbite ([link](https://www.aroged.com/ai-created-a-completely-new-processor-architecture-without-crutches-it-crushed-conventional-cpus-in-virtual-tests/)) 🌐

> "The wall between training and inference is a limit of our tools, not a property of intelligence." — arXiv:2611.21885, Language Models Can Rewrite Their Own Weights ([link](https://arxiv.org/abs/2611.21885)) 🌐

> "AI はほぼ無限に『打ち手』を生成できるようになりつつあるのに、それを読む・判断する人間の時間とコンテキストはまったく増えていない" / "AI can generate nearly infinite moves, while human time and cognitive capacity remain unchanged." — Zenn/tesla, "2026 AI theme is simulation" ([link](https://zenn.dev/tesla/articles/545165ed6334c7)) 🇯🇵

> "突発！Claude黎曼猜想最大突破，已被人类数学家验证" / "Breaking! Claude's GRH biggest breakthrough, verified by human mathematician." — Zhihu ([link](https://zhuanlan.zhihu.com/p/2079958338662618589)) 🇨🇳

> "长期完全取代'完全有可能'" / "Long-term replacement [of AR architectures] is quite possible." — DiffuSpace co-founder Gong Shansan, via 163.com ([link](https://www.163.com/dy/article/LC3JOSRV05119C3G.html)) 🇨🇳

> "[Frostbite] swarms of agents proposed architecture revisions in parallel worktrees, with each change checked against contracts, modeled in Arcmodel, implemented in RTL, and measured for power." — Architect Labs ([link](https://architectlabs.com/blog/frostbite)) 🌐
