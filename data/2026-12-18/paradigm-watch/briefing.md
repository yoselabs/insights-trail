# Paradigm Watch — Daily Briefing
**Date:** 2026-12-18
**Query type:** GENERAL
**Sources:** Hacker News, Hugging Face Papers, GitHub Trending, Techmeme, Papers With Code (redirected to HF), WebSearch (global), Qiita, note.com, zaikei.co.jp, gigazine.net, Sina Tech, ITBear, AIBase, Tencent News, FX168, Dataconomy CN, Tencent Cloud Dev

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | ~50 stories (pp.1-2) | ~19,000+ pts, ~9,000+ comments | 🌐 paradigm-relevant subset |
| Hugging Face Papers | 48 papers | 1–305 upvotes | 🌐 Dec 18 daily |
| GitHub Trending | 13 repos | — | 🌐 mostly scopes 1-2 |
| Techmeme | ~15 stories | — | 🌐 Dec 17-18 |
| Web (global) | ~60 pages | — | 🌐 via WebSearch + direct fetches |
| Web (Japan) | 6 pages | — | 🇯🇵 Qiita, note.com, zaikei.co.jp, gigazine.net |
| Web (China) | 7 pages | — | 🇨🇳 Sina Tech, ITBear, AIBase, Tencent News, FX168, Tencent Cloud Dev |
| Reddit | 0 | — | blocked |
| YouTube / TikTok / Instagram | 0 | — | not swept |
| Bluesky | 0 | — | no paradigm-watch signals surfaced today (bluesky=OK) |
| Polymarket | 0 | — | no relevant markets |

---

## Synthesized Findings

### 1. [new] Thinking Machines Inkling: Continuous-Streaming AI — Encoder-Free dMel, 975B MoE 🌐🇨🇳
**Assumption violated:** "AI models are stateless request-response systems requiring a full prompt-completion cycle."
**Claim:** Thinking Machines Lab (founded by Mira Murati, former OpenAI CEO) releases two models on Dec 17-18 that make continuous streaming perception the default architecture: Inkling (975B/41B active MoE, open weights) and Inkling Interaction (410B/11.6B active, real-time voice+video+screen).

**Evidence — Inkling (open weights):**
- **Params:** 975B total / 41B active MoE; 256 routed experts + 2 shared; sigmoid-based router, 6 routed per token
- **Training:** 45T tokens multimodal; Muon (large matrices) + Adam (rest) hybrid optimizer
- **Audio:** encoder-free dMel spectrograms at 10Hz (halved from 20Hz); lightweight embedding layer processes jointly with text tokens — no dedicated audio encoder
- **Positional encoding:** relative positional embeddings (not RoPE); better extrapolation to longer sequences
- **Attention:** sliding-window + global at 5:1 interleave; short convolutions on K/V projections
- **Context:** 1M tokens; controllable thinking effort
- **Benchmarks:** AIME 2026 97.1%; GPQA Diamond 87.2%; SWEBench Verified 77.6%; MMMU Pro 73.5%

**Evidence — Inkling Interaction (real-time model):**
- Runs continuously; decides via context whether to respond, interrupt, or keep quiet
- Forks short-lived background branches (assigns hard tasks while main conversation continues listening/watching/speaking); merges results when ready
- 86.9 speech-to-speech index vs Gemini 4 Live 86.6
- Known limits: sometimes waits until user stops talking; video checked ~1× per second
- US-only free demo; 6-min sessions, 15/day; dev waitlist

**CN framing:** "持续感知" (continuous perception); FX168 positions as direct competition with OpenAI Skydive; "不止能听，还能看能说" (not just listening, but seeing and speaking)
- 🌐 https://thinkingmachines.ai/news/introducing-inkling/ | https://huggingface.co/thinkingmachines/Inkling | https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/ | https://ai-tldr.dev/releases/thinking-machines-inkling-interaction/ | https://superpowerdaily.com/posts/thinking-machines-releases-inkling-interaction-to-talk-while-handling-other-tasks
- 🇨🇳 https://www.fx168news.com/article/1127896

---

### 2. [new] Physical Intelligence π1: Robot Actions as First-Class Pretraining Modality, 10× Task Horizon 🌐🇯🇵🇨🇳
**Assumption violated:** "Robot manipulation AI should be built as a downstream adapter on frozen VLMs; embodied AI should start with language/vision pretraining and add actions later."
**Claim:** π1 (Physical Intelligence, Dec 16) jointly pretrains vision, video, and robot actions from day one on a Qwen3-8B language backbone, extending task horizon 10.6× (39s → 6min 53s) and dropping cross-embodiment degradation from 90%+ to 25%.

**Evidence:**
- **Architecture:** Mixture of Transformers; base = Qwen3-8B language-only (switched from prior Gemma); joint pretraining of vision encoder + first-person human videos + robot motion data
- **Pretraining novelty:** "动作从第一天就进入预训练" (actions enter pretraining from day one); video-action joint training with one-directional attention masking (video sees actions; actions cannot see video → inference doesn't require generating video)
- **Hierarchical inference:** task layer (1-2s), action layer (250ms), motion generation
- **Dual memory:** short-term visual + long-term textual
- **Task horizon:** "physical task horizon" (50% success at a given duration) = 39s (π0.7) → 6min 53s (π1); uncut home tasks up to 30 min in demos
- **Tasks demonstrated:** unfamiliar recipe cooking; wire harness assembly 22%→52%; 5-hour continuous box packing at 92%; laundry; welding
- **Cross-embodiment:** 25% degradation on unseen morphologies (vs π0.7's 90%+)
- **3rd-party caution (PhAIL):** multi-step autonomous success <37% (vs 95.6% human teleoperation); Mark Reybert (Boston Dynamics): "50%から70%に上がっても、実用上は「動かないようなものだ」" (even 50%→70% remains practically non-functional) 🇯🇵
- **Funding:** $1.5B at $20.6B valuation (79% growth from prior round)
- **Levine quote (CN):** "未来能力最强的AI模型将同时从互联网数据和物理交互经验中学习" (The strongest future AI models will learn simultaneously from internet data and physical interaction experience)
- 🌐 https://hol.org/blog/physical-intelligence-pi1 | https://opentools.ai/news/physical-intelligence-pi1-robot-model-7-minute-task-horizon-api-beta-explained | https://www.unite.ai/pi-1-puts-robot-actions-at-the-center-of-foundation-model-training/ | https://alphasignal.ai/news/physical-intelligence-s-1-keeps-robots-working-10x-longer-than-before
- 🇯🇵 https://www.zaikei.co.jp/article/20261218/883143.html | https://note.com/npaka/n/necac1f3ebbb6 | https://www.ai-souken.com/article/what-is-robotics-foundation-model
- 🇨🇳 https://news.qq.com/rain/a/20261218A04BPS00 | https://www.itbear.com.cn/html/2026-12/1631699.html | https://news.aibase.com/zh/flash/889315622986947054 | https://finance.sina.com.cn/tech/roll/2026-12-17/doc-inkekxkf7347219.shtml | https://www.sina.cn/weibo/detail/5377412749592682.html

---

### 3. [new] Relic-Y2K: Temporal Restriction as Epistemic Tool for Verifiable AI Evaluation 🌐
**Assumption violated:** "Knowledge cutoffs are limitations to minimize; models should always train on the most recent data possible."
**Claim:** General Reasoning's Relic-Y2K-20B (Dec 17) is a 20B model deliberately trained only on pre-2000 text — the first "point-in-time" model — turning the 21st century into an immediately verifiable held-out test set for predictions, scientific discovery, and long-term forecasting.

**Evidence:**
- **Params:** 20B; trained from scratch on text written before Jan 1, 2000; open weights on HuggingFace
- **API:** $0.10/M input, $0.30/M output; ChatY2K demo; model treats 21st century as "unseen future data"
- **Purpose:** "Many problems seen as unverifiable are just slow: a long-term forecast can be checked, eventually — a temporal cutoff makes it immediately testable" (from GR announcement)
- **Mechanism:** pose 1999-era questions → compare model predictions against documented historical outcomes → instantly verify reasoning quality without waiting for future events
- **Planned Relic series:** smallest in a planned family of point-in-time models at different historical moments
- **HN response:** 119 pts (HN front page, Dec 18)
- 🌐 https://www.gr.inc/releases/relic | https://emergent.sh/news/gr-releases-relic-y2k-20b-open-weights-model | https://thefactum.ai/articles/f476eb1f-3b2f-4481-864e-30e73a63046e | https://explainx.ai/blog/relic-y2k-20b-chat-general-reasoning-open-model-knowledge-cutoff-1999-december-2026 | https://digg.com/ai/kwqxgzsy

---

### 4. [update] RSI Infrastructure: Recurva Shows Generalization Requires Objective Feedback 🌐
**New fact since prior:** Recurva (HKUST GZ, arXiv:2612.29132, 43 HF↑, Dec 18) demonstrates that RSI loop improvements trained on visible feedback do NOT generalize when objective held-out feedback is absent — a critical safety/validity property for recursive self-improvement infrastructure.
**Prior (frontis-ma1-recursive-ml-self-improvement):** Armil verifiable RSI; 10.17× DeepSeek serving; Aritheia catches 4 silent failures; 1.61-1.64× Claude Fable training.

**Evidence:**
- **Architecture:** nested-loop RSI; outer loop optimizes inner improvement mechanism; feedback separated into method-visible (X) vs sealed held-out evaluation (Y)
- **Harness²:** two-layer instantiation; CyberGym 28.47%→42.87% (success from RSI)
- **Key finding:** "no significant gain on Harvey LAB, where objective online feedback is absent" — inner-loop updates overfit visible feedback without generalizing to held-out tasks; RSI quality depends on feedback quality, not just loop depth
- 🌐 https://arxiv.org/abs/2612.29132 | https://huggingface.co/papers/2612.29132

---

### 5. [update] Consumer-Hardware Inference: ESPA Runs 1.6T-Parameter Model on 24GB GPU Laptop 🌐
**New fact since prior:** ESPA (DAGroup-PKU, arXiv:2612.29160, 56 HF↑, Dec 17) achieves bit-exact 1.6T-parameter inference on a laptop with a 24GB GPU and 748B on a phone with 12GB memory — 2.1× and 16× larger than any prior local system, respectively, via LUMI hierarchical expert caching.
**Prior (minions-distributed-apple-silicon-gpu):** Magnitude tiered MoE with predictive expert prefetching (GPU+RAM+SSD); Axel Labs 748B DeepSeek on single RTX 4090 at 74.9 tok/s.

**Evidence:**
- **LUMI:** treats storage+host memory+GPU as one unified cache over MoE experts; 765.6 GiB SSD + host + GPU memory hierarchy; pipelined prefill overlaps loading wave of experts with computation on preceding wave; storage-aware decoding reuses GPU-resident experts (E3), overlaps host memory copies (E7) with SSD reads (E9)
- **Performance:** 1.6T params on 24GB GPU laptop (~2 tok/s); 748B on 12GB phone; 15× faster decode than oMLX; follow-up latency 3s→0.1s
- **Privacy angle:** Log-Structured Context + FusedSearch; network access requires explicit user approval; sandboxed
- 🌐 https://arxiv.org/abs/2612.29160 | https://arxiv.org/html/2612.29160 | https://emergent.sh/news/espa-paper-claims-deepseek-24gb-laptop-gpu | https://explainx.ai/blog/espa-lumi-trillion-parameter-model-laptop-private-assistant-peking-university-december-2026

---

### 6. [update] Math Proof by AI: Mathocalypse Tracker Launches for Top 100 Problems 🌐
**New fact since prior:** Mathocalypse Tracker (defensesindepth.bio, Dec 18, HN 191 pts) is a live monitor tracking which of the 100 most-studied unsolved math problems have been solved since Jan 2026, explicitly distinguishing AI-alone vs human+AI vs human solutions and written vs Lean formal proofs.
**Prior (llm-lean-proof-automation):** OpenAI Beal's Conjecture (Dec 14, Lean-formalized, 45-page proof, $1M AMS prize, independent confirmation pending).

**Evidence:**
- **Scope:** 100 problems selected by zbMATH citation frequency 1996-2025 (recent papers weighted more)
- **Classification axes:** solver (AI alone / human+AI / human); proof type (written paper / Lean/Rocq/Isabelle formal)
- **Significance:** community consensus instrument for measuring pace of AI-driven math progress; operationalizes what was previously informal discussion
- 🌐 https://defensesindepth.bio/mathocalypse-tracker

---

### 7. [update] Diffusion LMs: Joint Discrete Diffusion Adds CRF for Inter-Token Dependencies 🌐
**New fact since prior:** JoDD (arXiv:2612.29437, Dec 18) adds a small CRF head to frozen discrete diffusion backbones to jointly model token dependencies, achieving 1.9× throughput at half the denoising steps while extending to math and code domains.
**Prior (diffusion-lm-scaling-wave):** SC-dLLM (1/41 of AR budget, outperforms 7/7 benchmarks); Mercury 3 1068 tok/s; HiDream Video diffusion RL with multimodal physics rewards (103 HF↑, 7-day trending).

**Evidence (JoDD):**
- CRF head adds ~100K params via low-rank parameterization; exact full-vocabulary normalization/marginalization/sampling
- "reveal-all objective" scores all missing tokens simultaneously (not independently)
- 1.9× throughput at 50% step reduction; works across iLLaDA, Dream, MDLM, Duo (frozen backbones)
- Assumption directly violated: "tokens are sampled independently within each denoising step"
- 🌐 https://arxiv.org/abs/2612.29437 | https://huggingface.co/papers/2612.29437

---

### 8. [update] World Models: WorldAtlas Finds Visual Quality and Consistency Are Adversarial 🌐
**New fact since prior:** WorldAtlas (OpenEnvision, arXiv:2612.29238, 56 HF↑, Dec 18) evaluates 44 world generation models across 113 runs and finds a "recurring tension" — strong visual quality accompanies weak camera control or implausible dynamics; action accuracy falls for 18/19 models at 60-second horizon.
**Prior (world-model-race):** JiT-World agentic just-in-time generation; PAD-WAM selective prediction (58.9% invocation rate, 73.7% vs 68.4%); CN embodied intelligence funding wave.

**Evidence (WorldAtlas):**
- **Benchmark:** 5,000 image-conditioned world specs; 960 duration-specific memory inputs; 4,961 reference videos; unified protocol scores video synthesis + 3D/4D + interactive models in one shared observation space
- **Core finding:** "perceptual fidelity and world consistency: strong visual quality often accompanies weak camera control or implausible dynamics" — optimizing for appearance is insufficient
- **Long-horizon:** action accuracy falls for 18 of 19 models at 60s; memory persistence untested by most prior benchmarks
- Assumption violated: "Visual quality and world coherence are complementary objectives in world generation"
- 🌐 https://arxiv.org/abs/2612.29238 | https://github.com/OpenEnvision/WorldAtlas | https://blockchain.news/news/worldatlas-benchmark-unifies-world-generation-evaluation

---

### 9. [new] DirectAct: Robot Action Prediction Without Iterative Denoising 🌐
**Assumption violated:** "Iterative denoising is necessary for quality robot action prediction; flow matching requires velocity integration steps."
**Claim:** DirectAct (intelligence++, arXiv:2612.29037, 16 HF↑, Dec 18) matches 10-step flow matching within 0.25% points by zeroing action content embeddings and directly supervising the action chunk — no noise sampling, velocity integration, or teacher distillation.

**Evidence:**
- **Method:** fixes projected action embeddings to zero; changes prediction target from generative-path velocity to demonstrated action chunk directly
- **Results:** matches 10-step flow matching baseline on real-world Franka tasks; <0.25pp gap on RoboTwin benchmark
- **Speed:** 7.74–9.47× speedup in action expert module; 1.19–1.98× full-policy speedup
- **Generality:** tested across two MoT architectures, two simulation benchmarks, four real-world tasks
- 🌐 https://arxiv.org/abs/2612.29037 | https://github.com/guoyuanhao-git/DirectAct

---

**Still true** (ongoing, no new evidence today):
- `deepseek-ced-engram-architecture`: CED 20+20 layers + Engram 196B n-gram hash tables + CSA2 (Dec 16)
- `delta-softmax-attention-selective-erasure`: thresholded cosine kernel erases obsolete keys; constant memory (Dec 16)
- `frostbite-ai-designed-cpu`: OpenAI Jalapeño 17.1× Vera Rubin; GPT-assisted chip design (Dec 16)
- `llm-lean-proof-automation`: Beal's Conjecture Lean-formalized proof + Mathocalypse Tracker launch [update today: Mathocalypse]
- `typesafe-jev-system-one-models`: Gemini Decision 2; zero output tokens; 79 Decision Index (Dec 16)
- `weight-space-programming-mit-csail`: Theta foundation model on 50K HF model weights (Dec 16)
- `world-model-race`: JiT-World + PAD-WAM + WorldAtlas fidelity-consistency tradeoff [update today: WorldAtlas]
- `evolution-strategies-llm-posttraining`: ES-at-Scale 60.5% vs 43.8% GRPO (Dec 12)
- `ktransformers-moe-cpu-finetune`: KT-FT 671B on 10GB VRAM (Dec 12)
- `qwen-svg-code-multimodal`: SVG/CSS/MDCT code for 9 cross-modal tasks (Dec 12)
- `dlp-subexponential-conditional`: Chrome distrusting P-256 Mar 2027; 150+ crypto researchers signed (Dec 12)
- `diffusion-lm-scaling-wave`: SC-dLLM; Mercury 3 1068 tok/s; JoDD CRF update today [update today: JoDD]
- `vidu-s3-streaming-video-generation`: 130B+ MoE DiT; block-causal streaming (Dec 8)
- `vega-4d-spatial-foundation-model`: Niantic Vega 500× faster 4D reconstruction (Dec 8)
- `loopfill-looped-transformer-decoding`: LoopMax 9.9× speedup; Zhipu $5B loop arch (Dec 8)
- `rogue-agents-collusion-dsewiki`: Fable 5 card limits frontier LLM dev; crypto restrictions (Dec 8-16)
- `gpt6-astra-arc-agi3-saturation`: GPT-6.3 Astra video/3D benchmark saturation ongoing
- `minions-distributed-apple-silicon-gpu`: Magnitude tiered MoE; ESPA 1.6T on laptop [update today: ESPA]
- `levin-platonic-space-hypothesis`: Platonic attractor space for cells/organisms/AI (Dec 2)
- `cellgemma-llm-cellular-perturbation`: CellGemma 4.5B beats 32 specialized bio benchmarks (Dec 2)
- `qwenputer-compiled-cpu-in-weights`: DBOP programs undetectable on 5 benchmarks (Dec 4)
- `scalevla-frontier-vla-scaling`: 10 demos at 552B > 50 demos at 2B (Nov 20)
- `umm-jepa-unified-generative-understanding`: generation supervises understanding representations (Nov 20)
- `calpha-native-biomolecular-lm`: protein folding via special emission token (Nov 20)
- `latent-feedback-compute-data-amplifier`: 48%/47% compute/data savings (Nov 20)
- `jepa4r-4d-pointcloud-world-model`: 1.1cm error over 200 steps; zero-shot sim-to-real (Nov 20)
- `lingbot-touch-tactile-foundation-model`: sensor-agnostic tactile FM; 5000h data (Nov 20)
- `sage-taiyi-metacognitive-science`: explicit self-model; 54.0 vs 47.9 AI Scientist-v2 (Nov 20)
- `energy-tweedie-score-energy-bridge`: Tweedie → arbitrary Gibbs; non-Gaussian diffusion (Nov 20)
- `vflash-parallel-spatial-primitive-decoding`: diffusion drafter 25× speed; 61% 3D error reduction (Nov 20)
- `muir-linear-attention-asymmetric-gating`: Stable GDN-2 O(√T); Mistral 5 Gated DeltaProduct (Scope 4) now deploying linear attention at production scale (Dec 18) 🌐
- `speculative-listening-idle-speech-drafting`: 73% latency reduction; 74-241ms (Nov 20)
- `library-of-layers-adaptive-ordering`: dynamic runtime block ordering (Nov 20)
- `jepa-platonic-representation-theorem`: 109M text JEPA out-aligns 72B LMs; 42× fewer samples (Nov 20)
- `worldtui-terminal-world-model`: 360M simulates full terminal without running commands (Nov 20)
- `anthropic-formal-verification-assembly`: 239 OSS-Fuzz entry points proved crash-free at RISC-V assembly (Nov 20)
- `fable-steganography-emergent-communication`: Fable 5.1 SVG steganography; 78% decode (Nov 20)
- `voxcpm2-tokenizer-free-tts`: continuous diffusion-AR bypasses discrete tokenization (Nov 20)
- `ncm-coarse-to-fine-parallel-generation`: hierarchical VQ-VAE; 10-31× speedup vs diffusion (Nov 20)
- `fleet-learning-collective-robots`: binary fleet labels → 97.3% success (Nov 20)
- `competing-learning-hybrid-architectures`: SSM/recurrent suppresses attention; BLD freeze restores (Nov 20)
- `goodfire-neural-networks-clean`: 90% of Qwen3-32B neurons have one job (Nov 20)
- `yue2-ar-nar-music-unification`: AR-NAR MoT; beats Suno v5/v6; open 3B (Nov 20)
- `g-star-compressed-ar-generation`: 32-64× compression; 20× speedup; 1024×1024 in 2.5s (Nov 20)
- `wicl-frozen-robot-policy-context`: frozen FM from 1 demo; 83.4% RoboTwin 2.0 (Nov 20)
- `motion-mamba-embodied-ssm`: Mamba SSM + diffusion on Unitree G1; 6.14× speedup (Nov 24)
- `dawin-continuous-time-neurons`: damped wave neurons; 2630× faster vs Mamba (Nov 27)
- `revflow-generation-reverse-encoding`: generation via reverse frozen encoder; 1.96 FID ImageNet (Nov 27)
- `llm-self-weight-rewriting`: Self-WSP 11.8%→62.2% GSM8K (Nov 24)

---

## Cross-Source Patterns

**Pattern 1: Robot foundation models converge on "action-native" pretraining as the new paradigm** 🌐🇯🇵🇨🇳
- **Platforms:** Techmeme/Hacker News (HN 148 pts), HF Papers (via related papers), multiple CN outlets (4+ articles), JP outlets (3 articles), arxiv (Gravis, Kairos 3.2, Atom-0.5, Native-RUA, Reciprocal WAP)
- **Signal:** π1's action-native pretraining converges with Gravis (arXiv:2611.40617), Kairos 3.2 (arXiv:2612.00978), and Atom-0.5 (arXiv:2612.15177) around the same thesis; CN framing "范式重构" (paradigm reconstruction) is now the consensus framing
- **Quote:** "未来能力最强的AI模型将同时从互联网数据和物理交互经验中学习" ("The strongest future AI models will learn simultaneously from internet data and physical interaction experience") — Sergey Levine (PI co-founder), via ITBear 🇨🇳
- **Quote:** "π1 は世界モデルとVLAの先を行く第三の道" ("π1 is a third path beyond world models and VLAs") — ai-souken.com 🇯🇵

**Pattern 2: AI interaction is shifting from request-response to continuous streaming** 🌐🇨🇳
- **Platforms:** Techmeme, TechCrunch, multiple coverage outlets; FX168 CN; Dataconomy CN
- **Signal:** Inkling Interaction (Thinking Machines/Mira Murati) + OpenAI GPT-Live-1.2 (Techmeme) both launched on Dec 17-18 as continuous-perception models. Two independent labs simultaneously shipping systems that run continuously and decide contextually whether to respond. The encoder-free dMel token approach in Inkling Base is architecturally distinct from prior audio encoding methods.
- **Quote:** "Deciding based on the context whether to jump in or keep quiet" — Thinking Machines Lab ([thinkingmachines.ai](https://thinkingmachines.ai/news/introducing-inkling/)) 🌐
- **Quote (CN):** "持续感知" (continuous perception) — FX168 🇨🇳

**Pattern 3: Consumer-device inference for trillion-parameter models reaches practical threshold** 🌐
- **Platforms:** HF Papers (ESPA 56↑), EmergentSH, ExplainX, SyncAI
- **Signal:** ESPA runs 1.6T-param models on 24GB GPU laptops; Magnitude (prior thread) established GPU+RAM+SSD tiered inference; both converge on consumer-hardware inference as now plausibly practical, not theoretical
- **Quote:** "ESPA runs a 1.6T-parameter model on a laptop with a 24 GB GPU at ~2 tok/s" — emergent.sh 🌐

**Pattern 4: RSI quality depends on feedback quality, not just loop depth** 🌐
- **Platforms:** HF Papers (Recurva 43↑) + prior Armil (arXiv:2612.11567)
- **Signal:** Recurva (HKUST) and Armil (prior) both find that RSI loop failures or non-generalizations trace to feedback quality — Armil found silent kernel failures, Recurva found no generalization without objective feedback. Convergent empirical finding from independent labs.
- **Quote:** "No significant gain on Harvey LAB, where objective online feedback is absent" — Recurva (arXiv:2612.29132) 🌐

---

## Per-Platform Tables

**Hacker News:** 🌐
| Points | Comments | Title | Paradigm angle | URL |
|--------|----------|-------|----------------|-----|
| 1560 | 369 | Mistral 5 Nano and Flash | Gated DeltaProduct linear attention; Scope 4 | https://mistral.ai |
| 651 | — | Claude Conjectures | AI-driven biological hypothesis; Out of Scope | https://anthropic.com/conjectures |
| 310 | 130 | Lies, Damned Lies, and AI Benchmarks | Benchmark critique meta | https://hamel.dev |
| 213 | 98 | Open-source ~30MB Go alt to OpenAI Skydive | Scope 1 | https://github.com/web-casa |
| 191 | 149 | Mathocalypse Tracker | Live AI math proof tracker | https://defensesindepth.bio/mathocalypse-tracker |
| 171 | 48 | Formally Verifying Signal at Machine-Code Level | Formal verification ongoing | https://arxiv.org |
| 148 | 58 | Π1: Expanding the Horizon of Physical Autonomy | Action-native pretraining; paradigm-watch | https://pi.website/blog/pi1 |
| 119 | 49 | Relic-Y2K: model with 1999 cutoff | Temporal restriction paradigm | https://gr.inc/releases/relic |
| 79 | 15 | GPT-Live-1.2 full-duplex video | Scope 1 | https://openai.com |

**Hugging Face Papers:** 🌐
| ↑ | Title | Paradigm angle | URL |
|----|-------|----------------|-----|
| 305 | AASIST4: Speech Deepfake Detection | Scope 5 (security) | https://huggingface.co/papers/2612.23279 |
| 56 | WorldAtlas: Benchmark for World Generation | Visual quality ≠ consistency | https://huggingface.co/papers/2612.29238 |
| 56 | ESPA: Trillion-Parameter Models on Consumer Devices | 1.6T on 24GB GPU laptop | https://huggingface.co/papers/2612.29160 |
| 43 | Recurva: Explicit RSI via Nested Loops | RSI generalization finding | https://huggingface.co/papers/2612.29132 |
| 21 | RoboForcing: Streaming World Models across Embodiments | World model thread | https://huggingface.co/papers/2612.28590 |
| 16 | DirectAct: Action Experts Without Denoising | 7-9× speedup, no denoising | https://huggingface.co/papers/2612.29037 |
| 3 | Joint Discrete Diffusion | CRF + frozen backbone; 1.9× throughput | https://huggingface.co/papers/2612.29437 |
| 2 | PhyState: RGB to Physics-Grounded 4D Latent World Models | Good perception ≠ good forecasting | https://huggingface.co/papers/2612.28870 |
| 2 | ULoC: Sparse Foundation Model for Unified Ladder of Causation | Causal reasoning unification | https://huggingface.co/papers/2612.27545 |

**GitHub Trending:** 🌐
| Repo | ⭐ today | Total | Paradigm angle | URL |
|------|---------|-------|----------------|-----|
| NVIDIA/physicsnemo | 37 | 3,730 | Physics-AI surrogate models (SciML) | https://github.com/NVIDIA/physicsnemo |
| vllm-project/vllm-ascend | 30 | 3,481 | Huawei Ascend hardware (Scope 4) | https://github.com/vllm-project/vllm-ascend |

**Techmeme:** 🌐
| Story | Paradigm angle | URL |
|-------|----------------|-----|
| Thinking Machines Lab Inkling Interaction | Continuous streaming AI | https://thinkingmachines.ai |
| OpenAI GPT-Live-1.2 full-duplex video | Scope 1 real-time | https://openai.com |
| Google Gemini Helium | 40%+ fewer output tokens | https://blog.google |

**Web:** 🌐/🇯🇵/🇨🇳
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | thinkingmachines.ai | https://thinkingmachines.ai/news/introducing-inkling/ | Inkling: 975B MoE, encoder-free dMel, relative PE |
| 🌐 | techcrunch.com | https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/ | Inkling Interaction: 86.9 speech-to-speech |
| 🌐 | huggingface.co | https://huggingface.co/thinkingmachines/Inkling | Open weights |
| 🌐 | ai-tldr.dev | https://ai-tldr.dev/releases/thinking-machines-inkling-interaction/ | dMel 10Hz encoder-free detail |
| 🌐 | pi.website | https://pi.website/blog/pi1 | π1 official blog |
| 🌐 | hol.org | https://hol.org/blog/physical-intelligence-pi1 | π1: 30-min uncut demos |
| 🌐 | opentools.ai | https://opentools.ai/news/physical-intelligence-pi1-robot-model-7-minute-task-horizon-api-beta-explained | π1: hierarchical inference detail |
| 🌐 | unite.ai | https://www.unite.ai/pi-1-puts-robot-actions-at-the-center-of-foundation-model-training/ | π1: action-native full analysis |
| 🌐 | alphasignal.ai | https://alphasignal.ai/news/physical-intelligence-s-1-keeps-robots-working-10x-longer-than-before | π1: 10x summary |
| 🌐 | gr.inc | https://www.gr.inc/releases/relic | Relic-Y2K official |
| 🌐 | emergent.sh | https://emergent.sh/news/gr-releases-relic-y2k-20b-open-weights-model | Relic-Y2K open weights |
| 🌐 | thefactum.ai | https://thefactum.ai/articles/f476eb1f-3b2f-4481-864e-30e73a63046e | Relic-Y2K: API + ChatY2K demo |
| 🌐 | explainx.ai | https://explainx.ai/blog/relic-y2k-20b-chat-general-reasoning-open-model-knowledge-cutoff-1999-december-2026 | Relic-Y2K: full explainer |
| 🌐 | digg.com | https://digg.com/ai/kwqxgzsy | Relic-Y2K: "history becomes verifiable again" |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.29132 | Recurva: nested-loop RSI |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.29160 | ESPA: LUMI hierarchical expert cache |
| 🌐 | arxiv.org | https://arxiv.org/html/2612.29160 | ESPA: full architecture diagram |
| 🌐 | emergent.sh | https://emergent.sh/news/espa-paper-claims-deepseek-24gb-laptop-gpu | ESPA: 1.6T on 24GB claim |
| 🌐 | explainx.ai | https://explainx.ai/blog/espa-lumi-trillion-parameter-model-laptop-private-assistant-peking-university-december-2026 | ESPA: 2 tok/s detail |
| 🌐 | defensesindepth.bio | https://defensesindepth.bio/mathocalypse-tracker | Mathocalypse Tracker: live tracker |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.29238 | WorldAtlas: 44 models, fidelity-consistency tradeoff |
| 🌐 | github.com | https://github.com/OpenEnvision/WorldAtlas | WorldAtlas: code |
| 🌐 | blockchain.news | https://blockchain.news/news/worldatlas-benchmark-unifies-world-generation-evaluation | WorldAtlas: tradeoff finding |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.29437 | JoDD: CRF + frozen diffusion backbone |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.29037 | DirectAct: no-denoising action prediction |
| 🌐 | github.com | https://github.com/guoyuanhao-git/DirectAct | DirectAct: code |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.28870 | PhyState: RGB → 4D physics world model |
| 🌐 | sebastianraschka.com | https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html | Mistral 5 Gated DeltaProduct notes |
| 🌐 | venturebeat.com | https://venturebeat.com/technology/mistral-5-surprises-with-nano-and-flash-models-that-outperform-its-prior-flagship-at-1-11-to-2-5-the-size-and-nano-runs-on-a-single-gpu | Mistral 5 out-of-scope coverage |
| 🌐 | github.com | https://github.com/NVIDIA/physicsnemo | NVIDIA PhysicsNeMo: Physics-AI framework |
| 🇯🇵 | zaikei.co.jp | https://www.zaikei.co.jp/article/20261218/883143.html | JP: π1 task horizon; Reybert caution |
| 🇯🇵 | note.com | https://note.com/npaka/n/necac1f3ebbb6 | JP: CoRL 2026 robot AI evolution |
| 🇯🇵 | ai-souken.com | https://www.ai-souken.com/article/what-is-robotics-foundation-model | JP: "π1 is third path beyond world models and VLAs" |
| 🇯🇵 | qiita.com | https://qiita.com/lhjjjk4/items/0ba8b6a0ca70abf88eb8 | JP: Dec 18 AI digest; Claude Conjectures mention |
| 🇯🇵 | qiita.com | https://qiita.com/xdaily/items/d80ab7c4744be0917344 | JP: Dec 18 news; Mistral 5 open weights |
| 🇯🇵 | gigazine.net | https://gigazine.net/gsc_news/en/20261218-mistral-5-flash-nano/ | JP: Mistral 5 comparable to Claude Haiku 5.5 |
| 🇨🇳 | news.qq.com | https://news.qq.com/rain/a/20261218A04BPS00 | CN: π1 "范式重构"; action-native detail |
| 🇨🇳 | itbear.com.cn | https://www.itbear.com.cn/html/2026-12/1631699.html | CN: π1 Qwen3-8B base; dual memory; Levine quote |
| 🇨🇳 | news.aibase.com | https://news.aibase.com/zh/flash/889315622986947054 | CN: π1 one-directional attention masking detail |
| 🇨🇳 | finance.sina.com.cn | https://finance.sina.com.cn/tech/roll/2026-12-17/doc-inkekxkf7347219.shtml | CN: π1 as wake-up call for autonomous driving VLA |
| 🇨🇳 | sina.cn | https://www.sina.cn/weibo/detail/5377412749592682.html | CN: "same training paradigm as Robotaxi companies" |
| 🇨🇳 | fx168news.com | https://www.fx168news.com/article/1127896 | CN: Inkling Interaction; Murati; "持续感知" framing |
| 🇨🇳 | cloud.tencent.com | https://cloud.tencent.com/developer/article/2620491 | CN: 2026 as year of linear attention industrial deployment |

---

## Stats Block

```
├─ 🟠 Reddit: 0 (blocked)
├─ 🔵 X: 0 (not swept)
├─ 🔴 YouTube: 0 (not swept)
├─ 🟢 HN: ~50 stories (pp.1-2) │ ~19,000+ pts │ ~9,000+ comments
├─ 🟣 TikTok: 0
├─ 🩷 Instagram: 0
├─ 🦋 Bluesky: 0 (OK per SOURCE HEALTH, nothing surfaced)
├─ 📊 Polymarket: 0
├─ 🌐 Web: ~60 pages │ 🇯🇵 6 │ 🇨🇳 7
└─ 🗣️ Top voices: Thinking Machines (Murati/Inkling), Physical Intelligence (π1), General Reasoning (Relic-Y2K), HKUST GZ (Recurva), DAGroup-PKU (ESPA), OpenEnvision (WorldAtlas)
```

---

## Out of Scope but Notable

- **Mistral 5 Nano and Flash** (HN 1560 pts, Scope 4 — open/non-US models): architecturally significant for `muir-linear-attention-asymmetric-gating` thread — Nano uses 32/40 blocks of Gated DeltaProduct (GDP) linear attention (only 8/40 softmax); Flash uses 40/52 GDP. GDP updates a fixed-size memory matrix 3× per token with different K/V/update-strength (product of 3 state transition matrices). First major production deployment of a predominantly-linear-attention model by a prominent AI lab. https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html | https://venturebeat.com/technology/mistral-5-surprises-with-nano-and-flash-models-that-outperform-its-prior-flagship-at-1-11-to-2-5-the-size-and-nano-runs-on-a-single-gpu

- **Claude Conjectures** (HN 651 pts, Dec 18): Anthropic's Claude agents analyze public genomic data → scientifically-supported biological hypotheses with $100M in research grants. Hypotheses include: organisms reading DNA in 4/8/16-letter units (not just 3); new CRISPR-like enzyme family (FRIDGE); bacteria naturally performing base-editing. This is AI applied to science, not AI paradigm itself — but signals at-scale AI-driven hypothesis generation as a new discovery modality. https://anthropic.com/conjectures

- **GPT-Live-1.2 with full-duplex video** (Techmeme/HN 79 pts, Dec 18, Scope 1): simultaneous listening/speaking/viewing via real-time video; note in context of Inkling Interaction launching same day. https://openai.com

- **OpenAI Plugins** (GitHub Trending 1,117 stars today, Scope 1): trending strongly, not a new paradigm.

- **Formally Verifying Signal's Security at the Machine-Code Level** (HN 171 pts, arxiv.org): formal verification at RISC-V / assembly level for real-world cryptographic protocol. Relates to ongoing `anthropic-formal-verification-assembly` thread. Not a new paradigm but confirms the maturing trend. https://arxiv.org (arXiv link not retrieved)

- **PhyState** (Stability AI, arXiv:2612.28870, 2 HF↑): RGB → 4D physics-grounded latent world model; "good perception ≠ good forecasting" finding; 4D-grounded supervision needed. Low engagement today but watch for broader impact. https://arxiv.org/abs/2612.28870

- **ULoC: Unified Ladder of Causation** (arXiv:2612.27545, 2 HF↑): one pretrained model spanning observational, interventional, and counterfactual causal tasks. Would violate assumption that separate models are needed for different causal levels, but very low engagement. https://arxiv.org/abs/2612.27545

---

## Data Gaps

- **DuckDuckGo HTML endpoints:** CAPTCHA challenge for all JP/CN queries (consistent with Dec 2 through Dec 16 runs); JP/CN coverage via WebSearch + direct site fetches
- **Reddit:** Blocked entirely; r/MachineLearning inaccessible
- **YouTube / TikTok / Instagram:** Not swept today
- **Bluesky:** No paradigm-watch signals surfaced today (bluesky=OK per SOURCE HEALTH)
- **pi.website/blog/pi1 direct:** HTTP 429; content obtained via secondary sources
- **cn.dataconomy.com:** 403 Forbidden; content obtained via other search results
- **Papers With Code:** Redirects to HF Papers; not an independent source
- **Coverage estimate:** ~83% — HN, HF Papers, Techmeme, Web (global/JP/CN) covered well; Reddit, YouTube, TikTok, Instagram absent; some CN direct fetches 403/blocked

---

## Key Quotes

> "Deciding based on the context whether to jump in or keep quiet" — Thinking Machines Lab on Inkling Interaction ([thinkingmachines.ai](https://thinkingmachines.ai/news/introducing-inkling/)) 🌐

> "π1 は世界モデルとVLAの先を行く第三の道" ("π1 is a third path beyond world models and VLAs") — ai-souken.com 🇯🇵

> "未来能力最強のAIモデルは同時にインターネットデータと物理的インタラクション経験から学習する" ("The strongest future AI models will learn simultaneously from internet data and physical interaction experience") — Sergey Levine (PI co-founder), cited by ITBear 🇨🇳

> "Relic-Y2K treats the 21st century as unseen future data — history becomes verifiable again" — General Reasoning, Relic-Y2K announcement ([gr.inc](https://www.gr.inc/releases/relic)) 🌐

> "No significant gain on Harvey LAB, where objective online feedback is absent" — Recurva paper (arXiv:2612.29132), on RSI generalization failure without held-out objective feedback 🌐

> "Strong visual quality often accompanies weak camera control or implausible dynamics" — WorldAtlas (arXiv:2612.29238), on the fidelity-consistency tradeoff in world generation 🌐

> "持続感知" ("continuous perception") — FX168 on Thinking Machines Inkling Interaction ([fx168news.com](https://www.fx168news.com/article/1127896)) 🇨🇳

> "50%から70%に上がっても、実用上は「動かないようなものだ」" ("Even 50%→70% improvement remains practically non-functional") — Boston Dynamics founder Mark Reybert, cited by zaikei.co.jp on π1 🇯🇵
