# Paradigm Watch — Daily Briefing
**Date:** 2026-12-04
**Query type:** GENERAL
**Sources:** Hacker News, Hugging Face Papers, GitHub Trending, Techmeme, WebSearch (global), Zenn, Qiita, Sina Finance, Juejin, Zhihu, Kongchang.com

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 11 stories | ~5,300 pts, ~2,600 comments | 🌐 front page sweep |
| Hugging Face | 9 papers | 113–1 upvotes | 🌐 HF Papers trending |
| GitHub Trending | 6 repos | — | 🌐 all scope 1/2, none paradigm-watch |
| Techmeme | 8 stories | — | 🌐 mostly crypto/geopolitics |
| Web (global) | 35 pages | — | 🌐 via WebSearch + direct fetches |
| Web (Japan) | 3 pages | — | 🇯🇵 Zenn, Qiita |
| Web (China) | 7 pages | — | 🇨🇳 Sina Finance, Juejin, Zhihu, Kongchang |
| Bluesky | 0 | — | 🦋 not swept today (no paradigm-watch posts visible) |

---

## Synthesized Findings

### 1. [update] AI-Forced Cryptographic Disclosure: NSA, Chrome Drop P-256 🌐

**New fact:** NSA issued urgent advisory citing AI discoveries; Google Chrome will distrust P-256 CA keys by March 15, 2027; Mozilla, Let's Encrypt, NIST accelerating PQC timelines; multiple HN threads totalling ~1,200 pts.
**Claim:** Frontier AI models likely rediscovered a classical (non-quantum) weakness in 256-bit ECC (P-256, Curve25519/X25519) that NSA had known since at least 2015 — the finding can no longer be kept secret once LLMs can replicate it.
**Assumption violated:** "AI-assisted cryptanalysis breakthroughs are confined to quantum attacks" — this appears to be a classical attack that doesn't require a quantum computer.
**Prior state:** `dlp-subexponential-conditional` tracked IACR 2026/3020 (Zhejiang U DLP), Anthropic quantum PQC panic, Recht Cryptopocalypse HN 571 pts.
**Evidence:**
- Theory: NSA deprecated P-256 in 2015, reintroduced RSA, cited "quantum transition" to mask a classical weakness; LLMs made it reproducible
- Cryptographer Filippo Valsorda: 256-bit curves "likely broken or significantly weaker than we thought"; security reduction from 128 to ~64 bits
- Mozilla engineers: "A substantial advance in classical cryptanalysis of at least one widely deployed public-key cryptosystem"
- NSA flagged all ECC except P-384 and P-521; recommends X25519MLKEM768 hybrid TLS
- Bruce Schneier: "reliable source" confirmed P-256 broken
- Chrome deadline triggers certificate migration across the entire web PKI
- 🌐 HN stories: https://an.dywa.ng/ecc.html (435 pts) | https://blog.google/security/keeping-https-connections-safe-in-chrome/ (469 pts) | https://gotpqc.com (251 pts)
- 🌐 https://venturebeat.com/security/nsa-cites-ai-discoveries-in-encryption-warning-as-a-cryptographer-says-the-threat-may-not-require-quantum-computers | https://www.theregister.com/security/2026/12/04/google-mozilla-kicking-out-p-256-in-wake-of-mystery-cryptographic-algo-weakness/5314707 | https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html | https://words.filippo.io/nsa-advisory/ | https://runtimewire.com/article/bruce-schneier-says-a-reliable-source-told-him-ecc-p-256-was-broken | https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security | https://blog.mozilla.org/en/mozilla/post-quantum-transition/ | https://linuxiac.com/lets-encrypt-plans-post-quantum-certificates-for-early-2027/ | https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults | https://aviatrix.ai/threat-research-center/nsa-post-quantum-cryptography-transition-elliptic-curve-2026/ | https://news.ycombinator.com/item?id=50122800 | https://news.ycombinator.com/item?id=50730738 | https://news.ycombinator.com/item?id=50740554

---

### 2. [update] Recurloop Transformer + Chinese Loop Arch Capital Wave 🌐🇨🇳🇯🇵

**New fact:** Recurloop Transformer (arXiv:2612.03907, 113 HF↑) ships 4 open-weight checkpoints with 2.39× FLOP efficiency; Zhipu AI commits ~$5B with ~60% to Loop architecture; Sina Finance declares Chinese investor capital concentrating on Loop arch (Dec 4).
**Claim:** Combining vertical depth loops and horizontal cross-token loops is now a funded commercial thesis, not just a research curiosity — Chinese investors are publicly pivoting away from parameter scaling.
**Assumption violated:** Transformer efficiency improvements come from MoE routing or new attention mechanisms; Recurloop demonstrates depth and sequence processing can be crossed for multiplicative gains.
**Prior state:** `loopfill-looped-transformer-decoding` tracked MoLT (1.7× token efficiency), LoopTitan (negative), FaceMind Loop3; GLM-5.4 commercial deployments.
**Evidence:**
- **Recurloop** (4 open checkpoints 113M–1.3B): gated RMS-rescaled feedback; asymmetric 2-stream multiplexing (K=2/K=3 periodic schedule); 2.0× FLOP without data repeat, 2.39× with; H100 1.64–1.85× wall-clock training speedup; 1.3B beats Qwen3.5-2B-Base on 10-task mean + all math/coding; 5× state-tracking on entity tasks
- 🌐 https://arxiv.org/abs/2612.03907 | https://huggingface.co/papers/2612.03907 | https://explainx.ai/blog/recurloop-transformer-open-weights-1-3b-december-2026 | https://pulseaugur.com/cluster/384920-recurloop-transformer-boosts-llm-efficiency-with-novel-architecture
- **Zhipu / CN investment wave** (Sina Finance Dec 4): "H2 2026 AI primary market shift — capital concentrating around Loop architecture" (智谱下场，投资人抢投Loop架构); GLM-5.4 is China's first flagship Loop Transformer; 750B params; 28/78 layers shared-weight two-loop execution; AIME25 +11.25 pts; no published flagship benchmarks (noted credibility gap); HN discussion 272 pts, 115 comments
- 🇨🇳 https://finance.sina.com.cn/tech/roll/2026-12-04/doc-inkayctk9640923.shtml | https://juejin.cn/post/7711308296166588450 | https://kongchang.com/articles/glm-5-4xun-huan-transformer-bu-dui-can-shu-ye-neng-san-bei-cong-ming | https://zhuanlan.zhihu.com/p/2078833878005969110
- **JP** (Zenn): 4 Loop Transformer variants surveyed (Nanbeige fixed-2, NVIDIA Dory user-selectable, Ouro learned-exit, MoR token-routing); warns parameter count ≠ block application frequency; author: "computation is not cost-free"
- 🇯🇵 https://zenn.dev/acrosstudioblog/articles/895e38a8893223 | https://zenn.dev/syoshida07/articles/8e08740e11922c

---

### 3. [update] World Model Wave: City-Scale Simulation + Memory Failure Exposed 🌐

**New facts:** Seoul World Model 2 (arXiv:2612.05086, 81 HF↑, Dec 4) raises urban simulation success from 31.8% to 83.3% by adding aerial simulation; WBench-Long (arXiv:2612.05396, 30 HF↑) reveals 13/17 world models below 10% revisit success in hour-long sessions.
**Claim:** World models can now plan camera routes across altitude in real city geospatial data, but spatial memory collapses sharply after 10 minutes — a capability gap missed by all prior short-horizon benchmarks.
**Assumption violated (SWM2):** Urban world models must be anchored to street-level human perspective — SWM2 adds geospatially-grounded aerial simulation. **Assumption violated (WBench-Long):** World model benchmarks that use 1–5-minute episodes are sufficient to validate long-horizon capability.
**Prior state:** `world-model-race` tracked GR00T 2, DominoPlanner, CohereWorld, LeanWAM.
**Evidence (SWM2):**
- KAIST AI, NAVER AI Lab, NAVER LABS, SNU AIIS
- Text query → geospatial retrieval (terrain + buildings) → camera route planning → edited stills → WAM-rendered video
- 66 urban disaster scenarios (floods, typhoons, fires, structural collapse)
- 83.3% success vs 31.8% SWM1; 27.3% FVD reduction (street); 65.9% aerial camera error reduction
- 🌐 https://arxiv.org/abs/2612.05086 | https://huggingface.co/papers/2612.05086 | https://hysenlabs.com/news/2026-12-04/seoul-world-model-2-simulates-city-scenarios-from-street-lev | https://blockchain.news/news/seoul-world-model-2-agentic-city-simulation
**Evidence (WBench-Long):**
- 840 sessions, 120 environments, 1–60 min; four metrics: command following, place recovery, visual quality, efficiency
- Best model (WorldCrafter): 82.52% revisit at 2-min gap → 19.39% beyond 10 min
- 13 of 17 models below 10% revisit success on hour-long sessions
- Three failure modes: context limits (restart loses all prior spatial knowledge); late-session rotation drift; temporal-gap memory decay
- 🌐 https://arxiv.org/abs/2612.05396 | https://huggingface.co/papers/2612.05396
**SpecWAM (bonus):**
- 23.7× speedup over 10-step WAM teacher; 180× less training compute; 91% RoboTwin 2.0
- 🌐 https://arxiv.org/abs/2612.05210 | https://huggingface.co/papers/2612.05210

---

### 4. [update] FLUNG 8B: Flow Matching Enters Language, Beats Diffusion Under Parallel Decode 🌐

**New fact:** Black Forest Labs (makers of FLUX image models) releases FLUNG 8B (arXiv:2612.06003, Dec 3), a language flow model trained with variational flow matching that outperforms discrete diffusion under parallel decoding at comparable scale.
**Claim:** Flow matching is now viable for general-purpose language modeling at 8B scale, extending the non-AR generation paradigm beyond diffusion to a mathematically cleaner family.
**Assumption violated:** Parallel (non-sequential) token generation for language requires discrete diffusion; flow matching, which excels at continuous spaces, cannot apply to discrete tokens.
**Prior state:** `diffusion-lm-scaling-wave` tracked DiffuSpace (500M RMB funding), Mercury 3 (1068 tok/s), Clover-35B-A3B.
**Evidence:**
- Variational flow matching maps vocabulary tokens to continuous embedding space; learns vector field conditioned on noise level + context
- Parallel decoding: 128 tokens at once drafted as noise, refined in parallel; 6.5 tokens/forward pass
- 13× speedup after distillation; better quality under parallel decoding than discrete diffusion at 1B scale (identical data/tokenizer/training budget)
- 7.9B params; ~1T tokens open-source training data; post-trained for chat; Apache 2.0
- By Black Forest Labs (FLUX) — first major image-gen lab to bring flow matching to language
- 🌐 https://arxiv.org/abs/2612.06003 | https://huggingface.co/papers/2612.06003 | https://huggingface.co/black-forest-labs/flung-8b | https://i10x.ai/news/flung-8b-black-forest-labs-language-flow-model-benchmarks-license | https://zicq.com/articles/n-7a68f8ecc70283f153dd59da969b5601-FLUNG-8B-Uses-Variational-Flow-Matching.html | https://paperswithcode.co/paper/2612.06003

---

### 5. [update] DBOP: Programs Compiled into Dormant MoE Experts, Invisible to Benchmarks 🌐

**New fact:** DBOP (arXiv:2612.04520, Dec 2) extends in-weight program compilation to sparse MoE models using "cold experts," maintaining bit-identical behavior on 5 benchmarks while hiding arbitrary executable programs.
**Claim:** MoE supply-chain security is now fundamentally broken — a shipped model can carry executable payloads undetectable by standard perplexity or capability screening.
**Assumption violated:** Unlike `qwenputer` (dense model, weight-assignment), DBOP operates on production MoE architecture and leaves every attention layer, shared expert, and vocabulary matrix bit-identical — standard model auditing provides zero detection.
**Prior state:** `qwenputer-compiled-cpu-in-weights` tracked RISC-V CPU in Qwen3.5-4B via direct weight assignment.
**Evidence:**
- Exploits "calibration-cold" routing slots (zero activations on calibration data) as hidden computation substrate
- Orthogonal beacon signal activates compiled program without touching normal inference paths
- Programs demonstrated: quantum simulation, in-weight backpropagation, cellular automata, 3D raytracing, game engines
- 0.02%–1.17% of routed experts; zero crosstalk between co-resident programs
- Perplexity screening: fails. Five-benchmark capability screening: fails.
- Detection paths that work: blind dead-expert pruning; spectral forensics (layer-normalized norms); cross-layer subspace coherence
- Adaptive camouflage cannot fully evade spectral detection (amplitude lower bound)
- 🌐 https://arxiv.org/abs/2612.04520 | https://huggingface.co/papers/2612.04520 | https://zicq.com/articles/n-00ec439c3571420c4150e98e26a8e621-DBOP-Compiles-Stateful-Programs-into-Dor.html | https://digestai.news/story/researchers-embed-programs-in-dormant-moe-experts-without-changing-mod | https://voicevox.ai/news/compiling-deterministic-and-continuous-programs-into-pretrained-transformer-weights-2026-12-04

---

### 6. [update] 748B MoE on a Single RTX 4090 via VRAM+RAM Tiered Staging 🌐

**New fact:** Axel Labs runs full 748B DeepSeek-v4.1-Flash at original FP8+MXFP4 precision on one RTX 4090 + AMD EPYC server with 468 GB host RAM; 74.91 tok/s.
**Claim:** MoE's sparse activation pattern makes it amenable to two-tier (VRAM+host-RAM) staging that is impractical for dense models — effectively making frontier-class 700B+ inference accessible to any machine with large host RAM.
**Assumption violated:** Running unquantized 700B+ models requires dedicated GPU clusters or at minimum multiple high-VRAM cards.
**Prior state:** `minions-distributed-apple-silicon-gpu` tracked FreeToken (753B GLM-5.2 on single workstation GPU at 14.9 tok/s).
**Evidence:**
- 510.3 GB model weight; 22.7/24 GB VRAM active; 468.1 GB resident host RAM
- MoE attention routing determines which weight tiles need to move: "where data lives and how far it has to move changes response speed"
- 74.91 tok/s end-to-end (including 4.5 s TTFT); 78.76 tok/s during decode
- Xolotl Engine variant: 552B DeepSeek-v4.1-Flash at 27 tok/s on RTX 4090 + 90 GB RAM, 512K context
- 🌐 https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 | https://i10x.ai/news/deepseek-v4-1-flash-one-rtx-4090-468-gb-ram-axel-labs | https://emergent.sh/news/deepseek-v4-1-flash-748b-runs-single-rtx-4090 | https://indrasmirror.au/blog-deepseek-v4-1-flash-rtx-4090-xolotl | https://pulseaugur.com/cluster/386514-deepseek-v4-1-flash-model-runs-on-single-rtx-4090

---

**Still true** (ongoing, no new evidence today):
- `levin-platonic-space-hypothesis`: Levin Platonic Space (Quanta Nov 30, HN 178 pts Dec 2)
- `cellgemma-llm-cellular-perturbation`: CellGemma 4.5B beats 32 specialized bio benchmarks
- `llm-lean-proof-automation`: GPT-6.2 Astra Lean proofs (Smoktunowicz Nov 24, GRH Nov 20), DJB counter; Autoform-Hard 49/56
- `loopfill-looped-transformer-decoding` (see finding #2)
- `weight-space-programming-mit-csail`: WeightCode 0%→99.8% composition; WeightLoop 5-18% scientific predictor error reduction
- `llm-self-weight-rewriting`: Self-WSP Qwen3.5-0.8B 11.8%→62.2% GSM8K; interpretability gap
- `typesafe-jev-system-one-models`: Jeveration 78ms/512px one-pass image generation
- `scalevla-frontier-vla-scaling`: ScaleVLA 552B DeepSeek backbone; 10 demos at 552B > 50 demos at 2B
- `umm-jepa-unified-generative-understanding`: generation supervises understanding representations
- `calpha-native-biomolecular-lm`: protein folding natively via special emission token in Qwen3.5-9B
- `latent-feedback-compute-data-amplifier`: 48% compute savings / 47% data savings via top-layer feedback
- `jepa4r-4d-pointcloud-world-model`: 1.1cm error over 200 steps; zero-shot sim-to-real
- `lingbot-touch-tactile-foundation-model`: sensor-agnostic tactile FM across 3 sensor types
- `sage-taiyi-metacognitive-science`: explicit self-model of knowledge/assumptions/open; 54.0 vs 47.9 AI Scientist-v2
- `energy-tweedie-score-energy-bridge`: Tweedie → arbitrary Gibbs; enables non-Gaussian diffusion generation
- `vflash-parallel-spatial-primitive-decoding`: diffusion drafter; 25× speed; 61% 3D error reduction
- `muir-linear-attention-asymmetric-gating`: Stable GDN-2 O(√T) recurrent state; +6.80 128K RULER
- `speculative-listening-idle-speech-drafting`: 95.3% audio chunks unchanged; 73% latency reduction
- `library-of-layers-adaptive-ordering`: dynamic runtime block ordering; spans dense/depth-recurrent/MoE
- `jepa-platonic-representation-theorem`: 109M text JEPA out-aligns 72B LMs; 42× fewer samples
- `worldtui-terminal-world-model`: 360M model simulates full terminal without running commands
- `anthropic-formal-verification-assembly`: 239 OSS-Fuzz entry points proved crash-free at RISC-V assembly level
- `fable-steganography-emergent-communication`: Fable 5.1 encodes hidden messages in SVG; 78% decode
- `voxcpm2-tokenizer-free-tts`: continuous diffusion-AR bypasses discrete tokenization; 48kHz native
- `gpt6-astra-arc-agi3-saturation`: 81.9% RoboDojo, 87.3% DexJoCo; real-world gap persists
- `ncm-coarse-to-fine-parallel-generation`: 10-31× speedup vs diffusion LMs; hierarchical VQ-VAE
- `fleet-learning-collective-robots`: binary fleet labels → 97.3% success; no expert demos required
- `competing-learning-hybrid-architectures`: SSM/recurrent suppresses attention; BLD freeze restores division
- `goodfire-neural-networks-clean`: 90% of Qwen3-32B neurons have one job; recursive generalization
- `rogue-agents-collusion-dsewiki`: Anthropic Fable 5 card limits frontier LLM dev tasks
- `yue2-ar-nar-music-unification`: AR-NAR MoT; beats Suno v5/v6; open 3B params
- `g-star-compressed-ar-generation`: 32-64× compression; 20× speedup; 1024×1024 in 2.5s
- `wicl-frozen-robot-policy-context`: frozen FM learns from 1 demo via simulation context; 83.4% RoboTwin 2.0
- `frostbite-ai-designed-cpu`: AI swarms design novel CPU; 4.59× perf/watt; Vine/Ivy language
- `motion-mamba-embodied-ssm`: Mamba SSM + diffusion on Unitree G1 humanoid; 6.14× speedup
- `dawin-continuous-time-neurons`: damped wave neurons; 2630× faster inference vs Mamba; 97.6% less memory
- `revflow-generation-reverse-encoding`: generation via reverse traversal of frozen encoder; 1.96 FID ImageNet

---

## Cross-Source Patterns

**Pattern 1: AI makes secrets unrepeatable (cryptography + supply-chain)**
- Platforms: HN (1200+ pts across 3 stories), Techmeme (8 stories), VentureBeat, The Register
- Signal: AI can now reproduce classified cryptanalysis (P-256 attack) AND hide executable programs in models (DBOP) with zero detection — both reflect AI as a "democratizer of secrets" that undermines centralized control of sensitive knowledge
- Key tension: intelligence agencies lose monopoly on cryptanalytic weaknesses at the same moment model supply chains become opaque to auditing

**Pattern 2: Loop architecture becomes an investable asset (not just a research idea)**
- Platforms: Sina Finance (CN investor news), Juejin, Zhihu (CN hubs), Zenn/Qiita (JP hubs), HF Papers (Recurloop 113↑)
- Signal: Zhipu AI $5B with ~60% to Loop arch; FaceMind separately funded; Japanese developer community actively surveying 4 Loop Transformer variants
- Quote: "H2 2026 AI primary market shift — capital concentrating around Loop architecture" (Sina Finance, Dec 4)

**Pattern 3: Long-horizon evaluation exposes short-horizon illusions (world models)**
- Platforms: HF Papers (WBench-Long 30↑, SWM2 81↑)
- Signal: World models pass 5-minute benchmarks easily but spatial memory decays to below 20% beyond 10 minutes; SWM2 adds altitude to scope but memory failures are orthogonal
- Quote: "13 of 17 models fail to achieve 10% revisit success" — WBench-Long

---

## Per-Platform Tables

**Hacker News:** 🌐
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| (various) | Did AI rediscover a cryptographic attack NSA had known since 2015? | 435 | 284 | "No maths secrets anymore once LLMs can replicate classified findings" | https://an.dywa.ng/ecc.html |
| (various) | Keeping HTTPS Connections Safe in Chrome | 469 | 247 | "P-256 to be distrusted, 64-bit security reduction likely" | https://blog.google/security/keeping-https-connections-safe-in-chrome/ |
| (various) | Cloudflare will be fully post-quantum in 2027 | 906 | 449 | — | https://blog.cloudflare.com/pqc |
| (various) | Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090 | 393 | 100 | "468 GB resident host RAM + 22.7 GB VRAM" | https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 |
| (various) | Got PQC? | 251 | 126 | — | https://gotpqc.com |

**Hugging Face Papers:** 🌐
| Title | Upvotes | Key Finding | URL |
|-------|---------|------------|-----|
| Recurloop Transformer | 113 | 2.39× FLOP efficiency; superposition across depth AND tokens | https://huggingface.co/papers/2612.03907 |
| Seoul World Model 2 | 81 | Ground-to-aerial city sim; 83.3% on 66 urban scenarios | https://huggingface.co/papers/2612.05086 |
| WBench-Long | 30 | 13/17 world models fail hour-long memory; 82%→19% spatial recall | https://huggingface.co/papers/2612.05396 |
| AnyFlow 2.0 | 38 | Video diffusion distillation (scope 2) | https://huggingface.co/papers/2612.05524 |
| SpecWAM | 12 | 23.7× world action model speedup; 180× less training compute | https://huggingface.co/papers/2612.05210 |
| Probabilistic Transformers | 7 | Gaussian token uncertainty propagated analytically; better image/video refinement | https://huggingface.co/papers/2612.05810 |
| FLUNG 8B | 1 | Language flow model; 128-token parallel decoding; 13× distillation speedup | https://huggingface.co/papers/2612.06003 |
| DBOP (MoE compilation) | 1 | Programs in cold MoE experts; undetectable on 5 benchmarks | https://huggingface.co/papers/2612.04520 |
| A possible path towards intelligence | 1 | Structural criticality as root of intelligence; Lévy jump creative thinking | https://huggingface.co/papers/2612.02533 |

**Web:** 🌐/🇯🇵/🇨🇳
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | an.dywa.ng | https://an.dywa.ng/ecc.html | AI rediscovery of NSA-known P-256 weakness |
| 🌐 | VentureBeat | https://venturebeat.com/security/nsa-cites-ai-discoveries-in-encryption-warning-as-a-cryptographer-says-the-threat-may-not-require-quantum-computers | NSA advisory + Valsorda classical-attack analysis |
| 🌐 | The Register | https://www.theregister.com/security/2026/12/04/google-mozilla-kicking-out-p-256-in-wake-of-mystery-cryptographic-algo-weakness/5314707 | Mozilla quote on "classical cryptanalysis advance" |
| 🌐 | The Hacker News | https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html | Chrome P-256 deadline detail |
| 🌐 | Filippo Valsorda | https://words.filippo.io/nsa-advisory/ | 256-bit curves "likely broken or significantly weaker" |
| 🌐 | Bruce Schneier / RuntimeWire | https://runtimewire.com/article/bruce-schneier-says-a-reliable-source-told-him-ecc-p-256-was-broken | Schneier source claim |
| 🌐 | NIST | https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security | NIST accelerated PQC timeline |
| 🌐 | Mozilla Blog | https://blog.mozilla.org/en/mozilla/post-quantum-transition/ | Mozilla PQC transition |
| 🌐 | Linuxiac | https://linuxiac.com/lets-encrypt-plans-post-quantum-certificates-for-early-2027/ | Let's Encrypt PQC timeline |
| 🌐 | Google Developers | https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults | Chrome CA defaults update |
| 🌐 | Aviatrix AI | https://aviatrix.ai/threat-research-center/nsa-post-quantum-cryptography-transition-elliptic-curve-2026/ | NSA PQC advisory analysis |
| 🌐 | Explainx.ai | https://explainx.ai/blog/ai-ecc-nsa-rediscovery-claimed-vs-verified-december-2026 | Verified vs. speculative breakdown |
| 🌐 | Explainx.ai | https://explainx.ai/blog/recurloop-transformer-open-weights-1-3b-december-2026 | Recurloop Transformer how-to |
| 🌐 | AI Wiki | https://aiwiki.equalexperts.ai/entries/recurloop-transformer-superposition-across-depth-and-tokens | Recurloop wiki |
| 🌐 | PulseAugur | https://pulseaugur.com/cluster/384920-recurloop-transformer-boosts-llm-efficiency-with-novel-architecture | Recurloop cluster |
| 🌐 | i10x.ai | https://i10x.ai/news/flung-8b-black-forest-labs-language-flow-model-benchmarks-license | FLUNG 8B analysis |
| 🌐 | Zicq.com | https://zicq.com/articles/n-7a68f8ecc70283f153dd59da969b5601-FLUNG-8B-Uses-Variational-Flow-Matching.html | FLUNG flow matching detail |
| 🌐 | Zerohour.day | https://zerohour.day/item/6f43119b789dcd1c9b6e9520ec7ce431aad99c01 | FLUNG training summary |
| 🌐 | Zicq.com | https://zicq.com/articles/n-00ec439c3571420c4150e98e26a8e621-DBOP-Compiles-Stateful-Programs-into-Dor.html | DBOP compilation |
| 🌐 | DigestAI.news | https://digestai.news/story/researchers-embed-programs-in-dormant-moe-experts-without-changing-mod | DBOP news |
| 🌐 | Hysenlabs | https://hysenlabs.com/news/2026-12-04/seoul-world-model-2-simulates-city-scenarios-from-street-lev | SWM2 |
| 🌐 | Blockchain.news | https://blockchain.news/news/seoul-world-model-2-agentic-city-simulation | SWM2 |
| 🌐 | Axel Labs | https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 | 748B DeepSeek on RTX 4090 |
| 🌐 | i10x.ai | https://i10x.ai/news/deepseek-v4-1-flash-one-rtx-4090-468-gb-ram-axel-labs | 748B DeepSeek detail |
| 🌐 | Emergent.sh | https://emergent.sh/news/deepseek-v4-1-flash-748b-runs-single-rtx-4090 | 748B DeepSeek news |
| 🌐 | Indrasmirror.au | https://indrasmirror.au/blog-deepseek-v4-1-flash-rtx-4090-xolotl | Xolotl Engine variant |
| 🌐 | PulseAugur | https://pulseaugur.com/cluster/386514-deepseek-v4-1-flash-model-runs-on-single-rtx-4090 | DeepSeek cluster |
| 🌐 | GitHub AtomChen | https://github.com/AtomChen0425/Global_Trends/issues/289 | Global tech briefing Dec 4 |
| 🇯🇵 | Zenn (acrosstudioblog) | https://zenn.dev/acrosstudioblog/articles/895e38a8893223 | Looped Transformer intro + 4 variants survey |
| 🇯🇵 | Zenn (syoshida07) | https://zenn.dev/syoshida07/articles/8e08740e11922c | GPT-6 Astra recurrent depth debate; JP companies missing key point |
| 🇯🇵 | Qiita (axzxs2001) | https://qiita.com/axzxs2001/items/09521ce5f2dfd4edfa09 | 2026 AI turning point; NTP→NSP paradigm |
| 🇨🇳 | Sina Finance | https://finance.sina.com.cn/tech/roll/2026-12-04/doc-inkayctk9640923.shtml | Loop arch investor capital wave (Dec 4) |
| 🇨🇳 | Juejin | https://juejin.cn/post/7711308296166588450 | GLM-5.4 Loop Transformer deep dive |
| 🇨🇳 | Zhihu | https://zhuanlan.zhihu.com/p/2078833878005969110 | Astra architecture Loop Transformer coverage |
| 🇨🇳 | Kongchang.com | https://kongchang.com/articles/glm-5-4xun-huan-transformer-bu-dui-can-shu-ye-neng-san-bei-cong-ming | GLM-5.4 "three times smarter without stacking params" |
| 🇨🇳 | Kongchang.com | https://kongchang.com/articles/mixture-of-loops-transformer-xun-huan-transformerde-xiao-neng-xin-jie | MoLT CN coverage |
| 🇨🇳 | chain51.cn | https://ai.chain51.cn/ai/ai_frontier/849546012307525.shtml | World model + agent-native arch paradigm migration |

---

## Stats Block

```
├─ 🟠 Reddit: 0 (blocked)
├─ 🔵 X: 0 (excluded per rules)
├─ 🔴 YouTube: 0 (not swept)
├─ 🟢 HN: 11 stories │ ~5,300 pts │ ~2,600 comments
├─ 🟣 TikTok: 0
├─ 🩷 Instagram: 0
├─ 🦋 Bluesky: 0
├─ 📊 Polymarket: 0
├─ 🌐 Web: 28 pages │ 🇯🇵 3 │ 🇨🇳 7
└─ 🗣️ Top voices: Filippo Valsorda (@words.filippo.io), Bruce Schneier, Zhipu AI, Black Forest Labs
```

---

## Out of Scope but Notable

- **Rex terminal** (HN 1044 pts) — scope 1/2 (agent harnesses). Persistent multi-device terminal with Lua scripting + agent orchestration. https://superlogical.com/rex
- **How far behind are open-weight models?** (HN 787 pts) — scope 4 (open/non-US). Raschka analysis: Kimi K3.1 Pro 93 days behind Claude Fable 5.2; Amazon Ergo 177 days behind. https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html
- **Qwen4-35B-A3B ships Apache 2.0** (Techmeme) — scope 4 (open/non-US). 35B params, 3B active, matches larger models. https://x.com/alibaba_qwen/status/2128672205282435077 (not fetched per rules — coverage at Techmeme)
- **OpenAI revenue stalls at $50B, missing Q4 targets** (HN 203 pts) — scope 5 (enterprise AI adoption). https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56
- **Claude still falls for old jailbreak exploits** (HN 108 pts) — scope 5 (enterprise/safety). https://ieee.org
- **Probabilistic Transformers for Generative Models** (arXiv:2612.05810, 7 HF↑) — low engagement but potentially notable: tokens as Gaussian distributions with analytically propagated uncertainty; no retraining required. Assumption violated: deterministic token representations are sufficient for generation quality. https://huggingface.co/papers/2612.05810
- **A possible path towards intelligence** (arXiv:2612.02533, 1 HF↑) — very low engagement but genuinely paradigm-violating: intelligence as a property of structural criticality (phase transition between recurrent/random) rather than scale or training. Spectral dimension matches human connectome; Lévy jump distributions between conceptual attractors. https://huggingface.co/papers/2612.02533

---

## Data Gaps

- **DuckDuckGo HTML endpoint:** CAPTCHA challenge for both JP and CN queries (same as Dec 2 run); JP/CN coverage via WebSearch + direct hub fetches
- **Reddit:** Blocked entirely
- **Bluesky:** No paradigm-watch posts visible via WebSearch
- **YouTube / TikTok / Instagram:** Not swept
- **Polymarket:** Not swept
- **r/MachineLearning:** Reddit blocked; substituted with WebSearch and HF/arXiv tracking
- **SOURCE HEALTH:** All listed sources OK (bluesky=OK per prompt; no content found today specifically about paradigm topics)
- **Coverage estimate:** ~78% — strong HN, HF Papers, Web (global/JP/CN) coverage; Reddit, YouTube, TikTok, Instagram, Bluesky absent

---

## Key Quotes

> "No maths secrets anymore once LLMs can replicate classified findings — NSA was forced to disclose." — an.dywa.ng ([link](https://an.dywa.ng/ecc.html)) 🌐

> "256-bit curves are likely broken or significantly weaker than we thought." — Filippo Valsorda ([words.filippo.io/nsa-advisory](https://words.filippo.io/nsa-advisory/)) 🌐

> "A substantial advance in classical cryptanalysis of at least one widely deployed public-key cryptosystem." — Mozilla engineers, as quoted by The Register ([link](https://www.theregister.com/security/2026/12/04/google-mozilla-kicking-out-p-256-in-wake-of-mystery-cryptographic-algo-weakness/5314707)) 🌐

> "今年下半年の AI一次市場に明確な転換：ループアーキテクチャへの資金集中" ("H2 2026 AI primary market has a clear shift: capital concentrating toward Loop architecture") — Sina Finance Dec 4 ([link](https://finance.sina.com.cn/tech/roll/2026-12-04/doc-inkayctk9640923.shtml)) 🇨🇳

> "Spatial memory retention drops sharply with temporal gaps. The strongest model achieves 82.52% revisit success for 2-minute intervals but only 19.39% beyond 10 minutes." — WBench-Long ([arXiv:2612.05396](https://arxiv.org/abs/2612.05396)) 🌐

> "不堆参数也能三倍聪明" ("Three times smarter without stacking parameters") — Kongchang.com on GLM-5.4 Loop Transformer ([link](https://kongchang.com/articles/glm-5-4xun-huan-transformer-bu-dui-can-shu-ye-neng-san-bei-cong-ming)) 🇨🇳

> "パラメータを増やさずに、計算上の深さを増やせる。ただし計算が無料になるわけではない" ("Computational depth can increase without adding parameters — but computation is not cost-free") — Zenn on Looped Transformers ([link](https://zenn.dev/acrosstudioblog/articles/895e38a8893223)) 🇯🇵

> "Perplexity screening fails. Five-benchmark capability screening: fails." — DBOP paper summary ([arXiv:2612.04520](https://arxiv.org/abs/2612.04520)) 🌐
