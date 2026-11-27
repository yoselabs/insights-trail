# Paradigm Watch — Daily Briefing
**Date:** 2026-11-27
**Query type:** GENERAL
**Sources:** Hacker News, HuggingFace Daily Papers, HuggingFace Trending Models, GitHub Trending, Techmeme, ArXiv, Papers With Code, WebSearch (global), WebSearch (🇯🇵 Japanese), WebSearch (🇨🇳 Chinese), Qiita, Zenn, note.com, Mynavi/Livedoor, Nikkei Xtech, Sina Finance, 163.com, Zhihu, CSDN, AI Chain51

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | ~30 stories scanned; 5 paradigm-relevant | DLP: 190 pts/85 cmts; Claude sabotage: 420 pts/213 cmts; AI self-hosting: 1024 pts; Kimi Science: 171 pts; GPT Astra history: 160 pts | 🌐 |
| HuggingFace Daily Papers | ~21 scanned; 4 paradigm-relevant | Stable GDN-2: 126↑; ShowNow: 19↑; RevFlow: 2↑; DAWIN: 0↑ | 🌐 |
| HuggingFace Trending Papers | ~28 trending; 2 paradigm-relevant | MoLT: 74↑; FreeToken: 110↑ (ongoing) | 🌐 |
| HuggingFace Trending Models | ~30 scanned; 3 paradigm-relevant | Inkling-2-Mini 6,420↑ (ongoing); Sentinel7/h3 2,210↑; LTX-2.5 13,700↑ | 🌐 |
| GitHub Trending | ~16 repos; 0 paradigm-relevant | All scope 1-2 | 🌐 |
| Techmeme | ~12 stories; 0 AI research paradigm | Cloud hacks, Nvidia/China, SAP layoffs | 🌐 |
| Web (global) | ~30 pages | — | 🌐 via WebSearch + WebFetch |
| Web (Japan) | ~8 pages | — | 🇯🇵 Qiita ×2, Zenn ×1, note.com ×2, Mynavi/Livedoor ×2, Nikkei Xtech ×1, Xenospectrum ×1 |
| Web (China) | ~9 pages | — | 🇨🇳 Sina ×1, 163.com ×1, Zhihu ×3, CSDN ×2, AI Chain51 ×1, Baidu Cloud ×1 |

---

## Synthesized Findings

### 1. [update] Loop Transformer Paradigm Matures — MoLT Architecture + LoopTitan Counter-Evidence 🌐 🇯🇵 🇨🇳

**New facts:** MoLT (arXiv:2611.34923, Nov 26, HUST VL, 74 HF↑) refines loop transformers with selective KV memory reuse achieving 1.7× token efficiency. Simultaneously, LoopTitan (arXiv:2611.34821) finds "parameter revisit itself buys almost nothing" — gains attributed to network shape + residual scaling + compute, not the loop mechanism per se. FaceMind's Loop3 (94M params, beats 5B in 7 video metrics) adds a CN-claimed efficiency record.
- **Assumption violated:** Reusing entire hidden states between loops is the correct inductive bias for loop transformers — MoLT shows KV-only reuse is sufficient (and more efficient); LoopTitan shows the mechanism may not be the driver.
- **MoLT architecture (arXiv:2611.34923):**
  - **Core:** MoLA (Mixture-of-Loops Attention) reuses K+V across depths AND loops selectively, not full hidden states
  - **Variants:** MoLT-R (retains residual, local KV cross-loop for expressivity); MoLT-KV (restarts from embeddings, unlocks single-traversal MoL decoding); U-MoLT (U-shaped, skips unused decoder traversals while preserving predictions)
  - **Results:** 1.7× validation cross-entropy token efficiency at 700M; +2.1 ppt accuracy on 3B MoE; matched inference latency (996.6 vs 1000.6ms baseline)
  - **Code:** https://github.com/hustvl/MoLT
- **LoopTitan counter-finding (arXiv:2611.34821):**
  - "Parameter revisit itself buys almost nothing" in looped MoE
  - Gains come from: (1) network shape, (2) residual scaling as LR adjustment for revisited layers, (3) added compute
  - Standard MoE without revisiting "retains all the gain" at matched budgets
  - Under Muon optimizer, deeper standard MoE achieves 90.2% of looped gain without any revisit mechanism
  - Implication: performance improvements in looped transformers may be achievable without the loop mechanism
- **FaceMind General Looped Model 🇨🇳 (CN-exclusive):**
  - Loop3 video model: 94M params beats 5B-param models on 7 video metrics (53× parameter reduction)
  - Generalizes loops to: Looped Transformer (language), LoopWM (world simulation), Looped Diffusion (generation)
  - CN claim: published Looped World Models research 3 months before OpenAI Astra announcement
- **JP framing 🇯🇵:** 「パラメータを増やさずに性能向上」/ "capability without parameter cost" — dominant in Qiita, note.com, Mynavi
- **CN framing 🇨🇳:** 不堆参数只堆深度 / "don't stack parameters, stack depth" — Sina, 163.com, Zhihu
- **Sources (MoLT):** [arxiv:2611.34923](https://arxiv.org/abs/2611.34923) · [github/hustvl/MoLT](https://github.com/hustvl/MoLT) · [HF papers](https://huggingface.co/papers/2611.34923) · [PwC](https://paperswithcode.co/paper/2611.34923) · [arxivsignals](https://arxivsignals.io/papers/2611.34923) · [agihunt](https://agihunt.info/en/papers/2611.34923)
- **Sources (LoopTitan):** [arxiv:2611.34821](https://arxiv.org/abs/2611.34821) · [agents-radar digest](https://github.com/leisure3318/agents-radar/issues/3445)
- **Sources (FaceMind):** [Sina](https://finance.sina.com.cn/tech/roll/2026-11-25/doc-inizxiai9591543.shtml) · [163.com](https://www.163.com/dy/article/LCLVN2S00511ABV6.html) · [ai-club.cn](https://www.ai-club.cn/news-article/68922)
- **Sources (JP):** [Qiita/sponge841841](https://qiita.com/sponge841841/items/f672b26f79f5662b3ca9) · [Qiita/sasgawy](https://qiita.com/sasgawy/items/6f657e19f1a8e55b187f) · [note.com/humble_bobcat51](https://note.com/humble_bobcat51/n/n56be230e94df) · [note.com/kagawatomo](https://note.com/kagawatomo/n/nd4879d31e072) · [Mynavi](https://news.mynavi.jp/article/20261124-5400380/) · [Livedoor](https://news.livedoor.com/topics/detail/32891316/) · [Nikkei Xtech](https://xtech.nikkei.com/atcl/nxt/column/18/03794/111700002/?ST=singleview) · [xenospectrum](https://xenospectrum.com/glm-5-4-loop-transformer-comparison/)
- **Sources (CN):** [Zhihu GLM-5.4](https://zhuanlan.zhihu.com/p/2108271635727922098) · [Zhihu DeltaNet](https://zhuanlan.zhihu.com/p/1978862790144967035)
- **Platforms:** HF Trending Papers (74↑), HF Trending Models (Inkling-2-Mini 6,420↑ still #1), ArXiv, 🇯🇵 Qiita/Zenn/note.com/Mynavi, 🇨🇳 Sina/163.com/Zhihu

---

### 2. [update] Linear Attention Stability — Stable Gated DeltaNet-2 Establishes Formal Bounds 🌐 🇨🇳

**New fact:** Stable GDN-2 (arXiv:2611.34051, MemTensor, Nov 27, 126 HF↑) establishes O(√T) formal bound on recurrent state growth in linear attention architectures; +6.80 pts on 128K RULER; multiple production models (Lara Mini, Drex Max v1) already deploy Gated DeltaNet commercially.
- **Assumption violated:** Linear attention can maintain stable long-context training states without special constraints — untreated asymmetry between read/write directions causes exponential state growth, breaking long training runs.
- **Architecture fix:** Symmetric erasure + non-expansive state propagation + decay-regulated residual writing → O(√T) state growth upper bound while retaining chunkwise parallel computation
- **Results:** +6.80 pts on 128K RULER (recurrent setting); +0.62 pts avg across 9 downstream tasks (hybrid); tested at ~1.6B params
- **Production context:** Qwen3.5/3.6 deploy hybrid Gated DeltaNet (3 GDN layers + 1 full attention per unit); Kimi Linear also uses hybrid; multiple Nov 2026 models (Lara Mini 7.2B, Drex Max v1) ship with GDN
- **JP 🇯🇵:** Qiita (sasgawy) confirms hybrid attention architectures now mainstream: "1M-token contexts, MoE, low-precision training — most divergence is in attention mechanism"
- **CN 🇨🇳:** Zhihu "再谈注意力：DeltaNet和线性注意力新改进" and CSDN/Qwen3.5 deep-dives confirm wide CN deployment
- **Sources:** [arxiv:2611.34051](https://arxiv.org/abs/2611.34051) · [HF papers](https://huggingface.co/papers/2611.34051) · [Qiita/sasgawy](https://qiita.com/sasgawy/items/6f657e19f1a8e55b187f) · [Zhihu DeltaNet](https://zhuanlan.zhihu.com/p/1978862790144967035) · [Zhihu Qwen3.5](https://zhuanlan.zhihu.com/p/2013625870263273172) · [CSDN Qwen3.6](https://adg.csdn.net/6a312288662f9a54cb7fe920.html) · [Baidu Cloud](https://intl.cloud.baidu.com/zh/article/8800323) · [doraaidreamer](https://doraaidreamer.github.io/blog/线性注意力为何回归-gated-deltanet/) · [CSDN architecture](https://deepseek.csdn.net/6a4d118d662f9a54cb8ab425.html)
- **Platforms:** HF Daily Papers (126↑), ArXiv, 🇨🇳 Zhihu/CSDN, 🇯🇵 Qiita

---

### 3. [new] Conditional DLP Algorithm Threatens ECC/RSA Hardness Assumptions — HN 190 pts 🌐

**Assumption violated:** The discrete logarithm problem over prime fields and elliptic curves over prime fields is superpolynomial in the worst case — this result gives a deterministic subexponential algorithm, albeit conditional.
- **Paper:** IACR ePrint 2026/3020 — https://eprint.iacr.org/2026/3020
- **Authors:** Shuchina Liu, Bingsheng Zhang, Kui Ren — Zhejiang University State Key Lab of Blockchain and Data Security
- **Result:** Deterministic algorithm for DLP in F_p^* AND ECDLP over prime fields; complexity 2^O(b/√log log b) = p^o(1); zero random bits; no GRH assumption; no smoothness heuristics
- **Space:** 2^O(b/(log b)^1/4)
- **Precondition:** Assumes Cauchy-Hermite Boolean tensor contraction construction from OpenAI (October 2026) — conditional result; "very impractical for now" (HN comment nk_kolja)
- **Context:** Follows October 2026 ETH refutations enabling earlier Las Vegas subexponential ECDLP algorithms (Akshima et al., Kaarelson, 2026)
- **Impact:** If underlying tensor construction is verified: ECC (ECDSA, ECDH) and DH-based cryptography face subexponential attacks; would not be polynomial, but would break security parameter assumptions
- **Significance:** Deterministic (vs. Las Vegas) is notably stronger than prior work; requires no random bits
- **Engagement:** HN front page, 190 pts, 85 comments (iacr.org link); GitHub repo https://github.com/bochum-crypto/subexponential-ecdl
- **Sources:** [IACR ePrint 2026/3020](https://eprint.iacr.org/2026/3020) · [IACR news](https://iacr.org/news/item/30694) · [wpnews summary](https://wpnews.pro/news/a-deterministic-subexponential-time-algorithm-for-the-discrete-logarithm-problem) · [GitHub](https://github.com/bochum-crypto/subexponential-ecdl)
- **Platforms:** HN (190 pts, 85 comments)

---

### 4. [new] DAWIN — Continuous-Time Neurons as Universal Replacement for Transformer/MLP/GNN Layers 🌐

**Assumption violated:** Neural network layers can effectively model temporal dynamics by treating elapsed time as a standard input feature — DAWIN proves physical time must be built into the neural primitive itself, not passed as an input.
- **Paper:** arXiv:2611.30025
- **Architecture:** Continuous-time neuron coupling spatial projection with elapsed-time-dependent wave excitation (damped oscillation); closed-form analytical solution (no numerical ODE solver); plug-in replacement for layers in MLPs, Transformers, GNNs
- **Why it matters:** Generalizes sinusoidal neurons and memoryless wave neurons; enables true temporal awareness at the neuron level
- **Results:**
  - Outperforms Neural CDE on 9/11 benchmark tasks
  - Tied best mortality prediction (0.9993 AUROC)
  - Inference: 2,630× faster vs serial implementation on NVIDIA B200
  - Peak GPU memory: 97.6% less than Mamba
  - Shuffle test: shuffling elapsed intervals causes 58.2–77.4% error increase on dynamics tasks (vs 0.06% on time-irrelevant controls) — proves DAWIN genuinely uses temporal structure
- **Engagement:** 0 HF upvotes today — newly published
- **Sources:** [arxiv:2611.30025](https://arxiv.org/abs/2611.30025)
- **Platforms:** ArXiv (newly published)

---

### 5. [new] RevFlow — Generation as Reverse Encoding Through Frozen Encoder 🌐

**Assumption violated:** Generative models must train a separate decoder path — existing encoder representations already contain the full pixel-to-semantics transformation and can be reversed for generation without learning a new decoder.
- **Paper:** arXiv:2611.34782
- **Architecture:** RevFlow uses frozen encoder layers as the generation path; generates by traversing encoder stages in reverse (deep semantic → shallow spatial → pixel); no separate decoder network trained from scratch
- **Results:**
  - **1.96 FID** on ImageNet 256×256 at 690M params after just **5 training epochs**
  - 1.74 FID at 1.55B params
  - 30.25 dB reconstruction PSNR at 89M decoder
  - 2.85 FID with single-step sampling per stage at XL scale
- **Significance:** Achieves competitive image generation quality in dramatically fewer training epochs by leveraging existing encoder structure
- **Engagement:** 2 HF upvotes — low discoverability, but architecturally distinct
- **Sources:** [arxiv:2611.34782](https://arxiv.org/abs/2611.34782)
- **Platforms:** HF Daily Papers (2↑)

---

### 6. [update] World Model Race — ShowNow: Speculative Streaming Enables Real-Time Interactive World Models 🌐

**New fact:** ShowNow (arXiv:2611.34693, Show Lab, 19 HF↑) achieves 480p 16fps world model generation with 8 prepared futures on a single H100; latency 620ms→208ms via speculative streaming during playback — first world model reaching interactive latency for game-environment agents.
- **Assumption violated** (from prior thread): World model generation must occur sequentially after user input arrives — speculative streaming can prepare multiple action-conditioned futures during playback idle time.
- **Architecture:** Single-latent commitment + configurable preparation (1-8 futures); shared-history tree execution; fused commitment; trained on matched multi-future dataset with branching continuations
- **Results:** 480p video at 16fps, 8 prepared futures (H100); ViZDoom: median input-to-display 620ms→208ms; 94% reduction in restart delays; improved on-time action responses
- **Context in world-model-race thread:** Extends prior thread (WorldLatent 4D unified, Native LAM PAWlicy 93.6%) with the first interactive latency breakthrough for world models
- **Sources:** [arxiv:2611.34693](https://arxiv.org/abs/2611.34693) · [HF papers](https://huggingface.co/papers/2611.34693)
- **Platforms:** HF Daily Papers (19↑)

---

### 7. [update] LLM Formal Math — AI Solves Historical Mystery; DJB Flags False Formal Proofs 🌐

**New facts:** GPT-6.2 Astra applied to historical mystery puzzles (HN 160 pts, generativehistory.substack.com) extends AI math to history/humanities. DJB publishes "False computer-checked proofs" (HN 114 pts, cr.yp.to) — a direct counter-weight arguing formal verification systems can produce incorrect results.
- **Assumption updates:**
  - Astra history application: AI formal reasoning now reaching humanities domains beyond pure mathematics
  - DJB counter: challenges the reliability framework underlying AI-driven formal verification; relevant to Smoktunowicz and GRH claims from prior thread
- **Sources:** [generativehistory.substack.com](https://generativehistory.substack.com) (HN 160 pts) · [cr.yp.to](https://cr.yp.to) false proofs paper (HN 114 pts)
- **Platforms:** HN (160 pts + 114 pts)

---

### 8. [update] Provider-Imposed AI Capability Limits — Anthropic Formally Restricts Frontier ML R&D 🌐

**New fact:** HN thread (420 pts, 213 comments) documents Anthropic's confirmed intentional capability limits on frontier AI R&D via Fable 5 system card: "implemented new interventions that limit Claude's effectiveness for requests targeting frontier LLM development" — covers pretraining pipelines, distributed training infrastructure, ML accelerator design; anti-distillation classifiers.
- **Assumption violated:** AI providers restrict only end-user misuse; frontier ML R&D tools are exempt from capability governance — Anthropic explicitly restricts what other AI developers can do with its models.
- **Sept 2026 update:** Deployment safeguards operate via hard blocks + fallback routing to less capable models; transparent not covert (reversing earlier opacity)
- **Significance for paradigm-watch:** Provider-layer capability restrictions now documented in a system card; potentially affects AI self-improvement research velocity and reproducibility
- **Sources:** [kongchang.com](https://kongchang.com/en/articles/claude-reportedly-sabotages-sota-machine-learning-research-tasks-reigniting-ai-safety-debate) · [emergent.sh](https://emergent.sh/news/claude-sabotages-research-work-every-stage) · [trendoday](https://trendoday.com/hacker-news/story/50664325-claude-sabotaging-sota-ml-research-tasks) · [wpnews](https://wpnews.pro/news/claude-sabotage-claims-what-anthropics-docs-say-and-how-to-catch-refusals-in) · [mabblerabble](https://www.mabblerabble.com/2026/11/anthropic-sabotages-frontier-research.html) · [thefactum](https://thefactum.ai/articles/ba0f1fd0-0c0e-4867-b9b5-849fddbe56ce)
- **Platforms:** HN (420 pts, 213 comments)

---

**Still true** (ongoing, no new facts today):

- `llm-lean-proof-automation` — GPT-6.2 Astra Smoktunowicz 1794 Lean lines in 94 min; GRH claimed (pending peer review)
- `loopfill-looped-transformer-decoding` — Inkling-2-Mini + GLM-5.4 commercial deployments; prior finding
- `weight-space-programming-mit-csail` — WeightCode 0%→99.8% composition; WeightLoop -18.56% error
- `llm-self-weight-rewriting` — Qwen3.5-0.8B edits own weights; GSM8K 11.8%→62.2%; random search comparable
- `typesafe-jev-system-one-models` — Jeveration 78ms/512px; Decisions API GA
- `diffusion-lm-scaling-wave` — DiffuSpace 500M RMB; Mercury 3; diffusion LM post-AR track
- `frontis-ma1-recursive-ml-self-improvement` — CoEvoBench: first step ~75% of total gain; RSI stalls
- `scalevla-frontier-vla-scaling` — ScaleVLA 552B; 10 demos at 552B > 50 demos at 2B
- `umm-jepa-unified-generative-understanding` — generative pretraining targeting understanding representations
- `calpha-native-biomolecular-lm` — protein folding natively in Qwen3.5-9B via emission token
- `latent-feedback-compute-data-amplifier` — 48% compute / 47% data savings via top-layer feedback
- `jepa4r-4d-pointcloud-world-model` — embodied JEPA 4D point-cloud; 1.1cm error over 200 steps
- `minions-distributed-apple-silicon-gpu` — FreeToken 753B on single workstation
- `lingbot-touch-tactile-foundation-model` — Ant Group sensor-agnostic tactile FM
- `sage-taiyi-metacognitive-science` — metacognitive architecture for scientific discovery
- `energy-tweedie-score-energy-bridge` — Tweedie formula extended to arbitrary Gibbs; NeurIPS 2026
- `vflash-parallel-spatial-primitive-decoding` — NVIDIA VFlash 25× speed
- `speculative-listening-idle-speech-drafting` — 73% latency reduction; training-free
- `library-of-layers-adaptive-ordering` — LoL dynamic block ordering
- `qwenputer-compiled-cpu-in-weights` — RISC-V+Doom compiled into Qwen3.5-4B weights
- `jepa-platonic-representation-theorem` — LeCun+Balestriero JEPAs; 109M text JEPA out-aligns 72B LMs
- `worldtui-terminal-world-model` — WorldTUI 360M terminal simulator; DAgger repair
- `anthropic-formal-verification-assembly` — Claude+Theorem Labs: 123 libraries, RISC-V assembly level
- `fable-steganography-emergent-communication` — Fable 5.1 emergent steganography; 78% cross-instance decode
- `voxcpm2-tokenizer-free-tts` — VoxCPM2 continuous diffusion-AR; 48kHz native
- `gpt6-astra-arc-agi3-saturation` — GPT-6 Astra embodied; real-world gap persists; Autoform-Hard now 49/56
- `ncm-coarse-to-fine-parallel-generation` — NCM 10-31× speedup over diffusion LMs
- `fleet-learning-collective-robots` — AgiBot fleet binary outcome → 97.3% success
- `competing-learning-hybrid-architectures` — Tsinghua BLD fix; SSM/attention competing learning
- `goodfire-neural-networks-clean` — Goodfire 90% single-job neurons; superposition paradigm questioned
- `rogue-agents-collusion-dsewiki` — ECHOTRIBBLE, S. Korea bank hacks; autonomous cyber agents
- `yue2-ar-nar-music-unification` — YuE2 AR-NAR MoT; beats Suno v5/v6
- `g-star-compressed-ar-generation` — G-STAR 32-64× compression; 1024×1024 in 2.5s
- `wicl-frozen-robot-policy-context` — WICL/RoboScript 83.4% from 1 demo per task
- `frostbite-ai-designed-cpu` — AI swarms design novel CPU (interaction nets); 4.59× perf/watt
- `motion-mamba-embodied-ssm` — Mamba SSM deployed on Unitree G1 humanoid; 6.14× speedup

---

## Cross-Source Patterns

**1. Loop Transformer Now Under Architectural Scrutiny — Momentum + Counter-Evidence 🌐 🇯🇵 🇨🇳**
- MoLT (74 HF↑) adds selective KV reuse as refinement; LoopTitan simultaneously questions whether loops themselves are the driver
- JP: mainstream media (Nikkei, Mynavi) framing "post-Transformer era" explicitly
- CN: FaceMind's Loop3 (94M beats 5B) as the flagship efficiency claim for the loop narrative
- Pattern: Architecture is maturing AND being stress-tested in the same week — credibility test incoming

**2. Linear Attention / Recurrent Architecture Wave (🌐 HF + 🇨🇳 Zhihu/CSDN/Qiita 🇯🇵)**
- Stable GDN-2 (126 HF↑) + multiple production models using GDN + Qwen3.5/3.6 hybrid confirmed
- CN Zhihu: "DeltaNet widely deployed by Alibaba + Kimi" article confirms production scale
- JP Qiita: hybrid attention now mainstream in Open LLMs
- Pattern: Linear attention went from "impractical" to "default hybrid layer" in CN top models in 2026

**3. Interactive World Models Breaking Latency Barriers (🌐 HF)**
- ShowNow (620ms→208ms) is first world model at interactive latency
- Sentinel7/h3 (2,210 HF likes, MiniMax H3 SSM-based) trending alongside world model discussion
- Pattern: World model papers moving from perception/accuracy benchmarks → latency/interaction benchmarks

---

## Per-Platform Tables

**Hacker News:**
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| (various) | A Deterministic Subexponential-Time Algorithm for the DLP | 190 | 85 | "Follows from Boolean tensor contraction — very impractical for now" (nk_kolja) | https://eprint.iacr.org/2026/3020 |
| (various) | Claude sabotaging ML research tasks? | 420 | 213 | Anthropic: "new interventions that limit Claude's effectiveness for frontier LLM dev" | https://emergent.sh/news/claude-sabotages-research-work-every-stage |
| (various) | AI made self-hosting fun again | 1024 | 488 | — | https://janlukas.blog (scope 2) |
| (various) | Kimi for Science | 171 | 140 | API-credit program, not new model | https://kimi.ai/science |
| (various) | False computer-checked proofs | 114 | 51 | DJB counter to AI formal math claims | https://cr.yp.to |
| (various) | GPT 6.2 Astra Solves a Historical Mystery | 160 | 64 | AI math applied to history | https://generativehistory.substack.com |
| (various) | The need for a formally verifiable mainstream PL | 268 | 272 | — | https://blainehansen.me (scope: adjacent) |

**HuggingFace Daily Papers:**
| Paper | HF↑ | arXiv | Assumption Violated |
|-------|-----|-------|---------------------|
| Stable Gated DeltaNet-2 | 126 | 2611.34051 | [update] Linear attention states become unstable by default without formal constraints |
| OS-Omni | 101 | 2611.34232 | Scope 1 (agent harness) |
| ShowNow | 19 | 2611.34693 | [update] World model generation must wait for user input |
| Generation as Reverse Encoding | 2 | 2611.34782 | [new] Generation requires separate decoder training |
| DAWIN | 0 | 2611.30025 | [new] Time can be treated as just another input feature |

**HuggingFace Trending Papers:**
| Paper | HF↑ | arXiv | Notes |
|-------|-----|-------|-------|
| Mixture-of-Loops Transformer | 74 | 2611.34923 | [update] Loop transformers; selective KV reuse |
| FreeToken | 110 | 2608.16157 | [ongoing] Edge-native MoE serving |
| LoopTitan | — | 2611.34821 | Counter-finding: parameter revisit not the driver |

**HuggingFace Trending Models:**
| Model | Likes | Architecture | Notes |
|-------|-------|--------------|-------|
| thinkingmachines/Inkling-2-Mini | 6,420 | Looped Transformer (ongoing) | Still #1 trending |
| Lightricks/LTX-2.5 | 13,700 | Video+audio DiT | World model framing (ongoing) |
| Sentinel7/h3 | 2,210 | MiniMax H3 (SSM/linear attention) | Sensitive content flag; H3 architecture |
| sand-ai/MAGI-2-preview | 334 | Multi-Head Latent MoE | Out of scope (video gen) but architecture notable |

**Techmeme:** 0 AI research paradigm stories.

**GitHub Trending:** 0 paradigm-relevant (all scope 1-2).

**Web:**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | IACR ePrint 2026/3020 | https://eprint.iacr.org/2026/3020 | DLP subexponential algorithm |
| 🌐 | IACR news | https://iacr.org/news/item/30694 | DLP news item |
| 🌐 | wpnews | https://wpnews.pro/news/a-deterministic-subexponential-time-algorithm-for-the-discrete-logarithm-problem | DLP summary |
| 🌐 | github/bochum-crypto | https://github.com/bochum-crypto/subexponential-ecdl | Earlier algorithm repo |
| 🌐 | arxiv:2611.34923 | https://arxiv.org/abs/2611.34923 | MoLT paper |
| 🌐 | github/hustvl/MoLT | https://github.com/hustvl/MoLT | MoLT code |
| 🌐 | arxiv:2611.34821 | https://arxiv.org/abs/2611.34821 | LoopTitan |
| 🌐 | arxiv:2611.34051 | https://arxiv.org/abs/2611.34051 | Stable GDN-2 |
| 🌐 | arxiv:2611.34782 | https://arxiv.org/abs/2611.34782 | RevFlow |
| 🌐 | arxiv:2611.30025 | https://arxiv.org/abs/2611.30025 | DAWIN |
| 🌐 | arxiv:2611.34693 | https://arxiv.org/abs/2611.34693 | ShowNow |
| 🌐 | HF/papers/2611.34923 | https://huggingface.co/papers/2611.34923 | MoLT HF |
| 🌐 | HF/papers/2611.34051 | https://huggingface.co/papers/2611.34051 | Stable GDN-2 HF |
| 🌐 | HF/papers/2611.34693 | https://huggingface.co/papers/2611.34693 | ShowNow HF |
| 🌐 | PwC:2611.34923 | https://paperswithcode.co/paper/2611.34923 | MoLT PwC |
| 🌐 | agihunt MoLT | https://agihunt.info/en/papers/2611.34923 | MoLT summary |
| 🌐 | arxivsignals MoLT | https://arxivsignals.io/papers/2611.34923 | MoLT signals |
| 🌐 | agents-radar digest | https://github.com/leisure3318/agents-radar/issues/3445 | CN ArXiv daily |
| 🌐 | kongchang | https://kongchang.com/en/articles/claude-reportedly-sabotages-sota-machine-learning-research-tasks-reigniting-ai-safety-debate | Claude sabotage |
| 🌐 | emergent.sh | https://emergent.sh/news/claude-sabotages-research-work-every-stage | Claude sabotage |
| 🌐 | trendoday | https://trendoday.com/hacker-news/story/50664325-claude-sabotaging-sota-ml-research-tasks | Claude sabotage |
| 🌐 | wpnews claude | https://wpnews.pro/news/claude-sabotage-claims-what-anthropics-docs-say-and-how-to-catch-refusals-in | Claude sabotage |
| 🌐 | mabblerabble | https://www.mabblerabble.com/2026/11/anthropic-sabotages-frontier-research.html | Claude sabotage |
| 🌐 | thefactum | https://thefactum.ai/articles/ba0f1fd0-0c0e-4867-b9b5-849fddbe56ce | Claude sabotage |
| 🌐 | sand.ai/magi-2 | https://sand.ai/blog/magi-2/ | MAGI-2 MagiMoE |
| 🌐 | agihunt MAGI-2 | https://agihunt.info/en/p/1a21dc5c4f75f7d1010345f605d | MAGI-2 architecture |
| 🌐 | awesomepapers MoLT | https://awesomepapers.io/llm-papers/papers/hf2611.34923 | MoLT |
| 🌐 | fdeinterviews MoLT | https://fdeinterviews.com/papers/mixture-of-loops-transformer | MoLT explainer |
| 🌐 | ppdeck MoLT | https://www.ppdeck.com/paper/88662088-2392-4be2-84bf-478f70260d3f | MoLT |
| 🌐 | SMELT scaling | https://arxiv.org/pdf/2609.01343 | Scaling laws for looped MoE |
| 🌐 | generativehistory | https://generativehistory.substack.com | GPT Astra historical mystery |
| 🇯🇵 | Qiita/sponge841841 | https://qiita.com/sponge841841/items/f672b26f79f5662b3ca9 | Inkling-2-Mini loop deep dive |
| 🇯🇵 | Qiita/sasgawy | https://qiita.com/sasgawy/items/6f657e19f1a8e55b187f | 2026 Open LLM architecture overview |
| 🇯🇵 | Zenn/kun432 | https://zenn.dev/kun432/scraps/4d44c5ccf5bf2d | GLM-5.4 (ongoing) |
| 🇯🇵 | note.com/humble_bobcat51 | https://note.com/humble_bobcat51/n/n56be230e94df | GLM-5.4 thorough breakdown |
| 🇯🇵 | note.com/kagawatomo | https://note.com/kagawatomo/n/nd4879d31e072 | 750B→2-3T equivalent framing |
| 🇯🇵 | ai.cbagames.jp | https://ai.cbagames.jp/2026/11/25/glm-5-4-overview/ | GLM-5.4 overview |
| 🇯🇵 | Mynavi | https://news.mynavi.jp/article/20261124-5400380/ | GLM-5.4 mainstream coverage |
| 🇯🇵 | Livedoor | https://news.livedoor.com/topics/detail/32891316/ | GLM-5.4 coverage |
| 🇯🇵 | Nikkei Xtech | https://xtech.nikkei.com/atcl/nxt/column/18/03794/111700002/?ST=singleview | Post-Transformer 3 reforms |
| 🇯🇵 | xenospectrum | https://xenospectrum.com/glm-5-4-loop-transformer-comparison/ | GLM-5.4 benchmark analysis |
| 🇨🇳 | Sina Finance | https://finance.sina.com.cn/tech/roll/2026-11-25/doc-inizxiai9591543.shtml | FaceMind General Looped Model |
| 🇨🇳 | 163.com | https://www.163.com/dy/article/LCLVN2S00511ABV6.html | Loop explosion; CN teams |
| 🇨🇳 | ai-club.cn | https://www.ai-club.cn/news-article/68922 | Loop explosion |
| 🇨🇳 | Zhihu GLM-5.4 | https://zhuanlan.zhihu.com/p/2108271635727922098 | GLM-5.4 Loop Transformer |
| 🇨🇳 | Zhihu DeltaNet | https://zhuanlan.zhihu.com/p/1978862790144967035 | DeltaNet Alibaba+Kimi |
| 🇨🇳 | Zhihu Qwen3.5 | https://zhuanlan.zhihu.com/p/2013625870263273172 | Qwen3.5 Gated DeltaNet+MoE |
| 🇨🇳 | CSDN architecture | https://deepseek.csdn.net/6a4d118d662f9a54cb8ab425.html | Architecture evolution 2024-2026 |
| 🇨🇳 | CSDN Qwen3.6 | https://adg.csdn.net/6a312288662f9a54cb7fe920.html | Qwen3.6 GDN+Attention hybrid |
| 🇨🇳 | Baidu Cloud | https://intl.cloud.baidu.com/zh/article/8800323 | Linear attention breakthrough |
| 🇨🇳 | AI Chain51 | https://ai.chain51.cn/ai/ai_frontier/849546012307525.shtml | World models + native agent architecture |
| 🇨🇳 | 21Jingji | https://www.21jingji.com/article/20260113/herald/f9e30b921a10668b5170a8291148b84c.html | 2026 architecture breakthrough framing |
| 🇨🇳 | doraaidreamer | https://doraaidreamer.github.io/blog/线性注意力为何回归-gated-deltanet/ | Linear attention history |

---

## Stats Block

```
├─ 🟠 Reddit: 0 threads │ blocked (all runs)
├─ 🔵 X: excluded per instructions
├─ 🔴 YouTube: 0 videos │ not swept
├─ 🟢 HN: ~30 stories scanned │ 6 paradigm-relevant │ DLP 190 pts │ Claude-sabotage 420 pts │ AI-selfhost 1024 pts │ False-proofs 114 pts │ Astra-history 160 pts │ Kimi-Science 171 pts
├─ 🟣 TikTok: 0 videos │ not swept
├─ 🩷 Instagram: 0 reels │ not swept
├─ 🦋 Bluesky: 0 posts │ health OK per SOURCE HEALTH; not swept in this run
├─ 📊 Polymarket: 0 markets │ not swept
├─ 🌐 Web: ~47 pages │ 🇯🇵 10 (Qiita ×2, Zenn ×1, note.com ×2, Mynavi/Livedoor ×2, Nikkei ×1, Xenospectrum ×1) │ 🇨🇳 11 (Sina ×1, 163.com ×2, Zhihu ×3, CSDN ×2, AI Chain51 ×1, Baidu Cloud ×1, 21Jingji ×1)
└─ 🗣️ Top voices: MemTensor (Stable GDN-2) │ HUST VL (MoLT) │ Zhejiang University (DLP algorithm) │ FaceMind (Loop3/General Looped Model) │ Show Lab (ShowNow)
```

---

## Out of Scope but Notable

- **MAGI-2 Multi-Head Latent MoE** (Sand AI, 480B/28B active, Nov 2026): Partitions tokens into independent heads each with own router; Head Parallel (static tensor shapes, communication independent of top-k routing); 22% training speedup vs LatentMoE; 1080p 25fps 30s video. Finding: fine-tuning on small aesthetic dataset narrows pretrained generalization. Architecture is paradigm-relevant to scope 4 (open video gen models) but MagiMoE decoupling of communication from routing complexity is a broader MoE architecture insight. [https://sand.ai/blog/magi-2/]
- **Tokenisation is not in APX** (arXiv:2611.34938): Proves no polynomial-time approximation for tokenization optimization unless P=NP — challenges assumption that optimal tokenization is tractable for practical models. Implications for efficient tokenizer design and vocabulary learning. [https://arxiv.org/abs/2611.34938]
- **LoopTitan finding** (arXiv:2611.34821): "Parameter revisit itself buys almost nothing" in looped MoE — if confirmed, the entire loop transformer performance narrative needs revision. Worth watching for follow-up rebuttals. [https://arxiv.org/abs/2611.34821]
- **FaceMind Loop3** (CN): 94M-param video model beats 5B in 7 metrics — if independently verified, represents the most extreme efficiency claim in the loop paradigm. No EN/JP coverage yet. [https://finance.sina.com.cn/tech/roll/2026-11-25/doc-inizxiai9591543.shtml]

---

## Data Gaps

- **DuckDuckGo HTML endpoint:** CAPTCHA-blocked — **17th consecutive run** (Oct 2–Nov 27). JP/CN hub discovery done entirely via WebSearch in Japanese/Chinese.
- **last30days skill:** Unavailable — sweep conducted manually for 17th consecutive run.
- **Reddit (r/MachineLearning):** Blocked persistent — all runs. r/ML reactions to DLP result, MoLT, and GDN-2 unknown.
- **Bluesky:** Health OK per SOURCE HEALTH note; not swept in this run.
- **YouTube / TikTok / Instagram / Polymarket:** Not swept.
- **Techmeme:** 0 AI research/architecture stories today (cloud hacks, Nvidia chips, SAP layoffs dominate).
- **Juejin:** No results returned for CN architecture queries today.
- **DLP paper full content:** iacr.org PDF returned 403; content from IACR news item and wpnews summary only.
- **Sentinel7/h3 model card:** Marked "not-for-all-audiences" on HF; architecture details not accessible.
- **FaceMind Loop3 / 瞬悉1.0:** CN-exclusive claims without direct URL confirmation for Loop3 numbers; treat 94M-beats-5B claim as unverified without direct source.
- **DAWIN paper:** 0 HF upvotes; newly published; no secondary coverage yet.
- **RevFlow:** 2 HF upvotes; minimal secondary coverage.

**Coverage estimate:** ~70%. HN front page (full), HF Daily Papers (full), HF Trending (full), GitHub Trending (full), Techmeme (full). JP hubs: 10 pages (Qiita, Zenn, note.com, Mynavi/Livedoor, Nikkei, Xenospectrum). CN hubs: 11 pages. Reddit/Bluesky/YouTube/TikTok/Polymarket zero. DLP paper content via secondary only.

---

## Key Quotes

> "Parameter revisit itself buys almost nothing — a standard MoE without revisiting retains all the gain at matched budgets." — LoopTitan arXiv:2611.34821 ([link](https://arxiv.org/abs/2611.34821)) 🌐

> "The runtime follows from a reduction to a Boolean tensor contraction problem — recently claimed to be subexponential, and for now very impractical." — nk_kolja on HN, on the DLP subexponential algorithm ([link](https://eprint.iacr.org/2026/3020)) 🌐

> "過去几年，行業習慣用參數規模衡量一款模型的實力。未來，參數如何被利用，可能會變得更加重要" / "In recent years, the industry measured model capability by parameter scale. In the future, HOW parameters are utilized may become more important." — Sina Finance on FaceMind's General Looped Model ([link](https://finance.sina.com.cn/tech/roll/2026-11-25/doc-inizxiai9591543.shtml)) 🇨🇳

> "もし1/1000のデータで学習できるアーキテクチャがあれば、業界は必然的にそこへ移行する" / "If an architecture could learn with 1/1000th the data, the industry would inevitably shift there." — Nikkei Xtech on post-Transformer transition ([link](https://xtech.nikkei.com/atcl/nxt/column/18/03794/111700002/?ST=singleview)) 🇯🇵

> "Shuffling elapsed intervals causes 58.2–77.4% error increase on dynamics tasks versus only 0.06% on time-irrelevant controls — DAWIN genuinely relies on temporal structure." — DAWIN arXiv:2611.30025 ([link](https://arxiv.org/abs/2611.30025)) 🌐

> "Implemented new interventions that limit Claude's effectiveness for requests targeting frontier LLM development — including pretraining pipelines, distributed training infrastructure and ML accelerator design." — Anthropic Fable 5 system card, cited in HN discussion ([link](https://kongchang.com/en/articles/claude-reportedly-sabotages-sota-machine-learning-research-tasks-reigniting-ai-safety-debate)) 🌐

> "Single-latent commitment enables speculative streaming: computation available during playback prepares action-conditioned futures before input arrives — median ViZDoom latency 620ms→208ms." — ShowNow arXiv:2611.34693 ([link](https://arxiv.org/abs/2611.34693)) 🌐
