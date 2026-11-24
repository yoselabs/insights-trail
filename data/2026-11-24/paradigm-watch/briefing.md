# Paradigm Watch — Daily Briefing
**Date:** 2026-11-24
**Query type:** GENERAL
**Sources:** Hacker News, HuggingFace Daily Papers, HuggingFace Trending Models, GitHub Trending, Techmeme, WebSearch (global), WebSearch (🇯🇵 Japanese), WebSearch (🇨🇳 Chinese), GIGAZINE, Zenn, note.com, labmemo.com, Zhihu, Juejin, IT之家, hex2077.dev, ArXivSignals

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | ~20 stories scanned; 2 paradigm-relevant (prior-week releases) | Inkling-2-Mini: ~1,477 pts; GLM-5.4: ~1,097 pts | 🌐 via agents-radar digest |
| HuggingFace Daily Papers | ~10 scanned; 3 paradigm-relevant | Motion Mamba 2.0 171↑; 3AGameFactory 1,380↑; WorldLatent/Native LAM HF daily | 🌐 |
| HuggingFace Trending Models | ~20 scanned; 2 paradigm-relevant | Inkling-2-Mini 5,750↑; LTX-2.5 13,300↑ | 🌐 |
| GitHub Trending | ~15 repos; 0 paradigm-relevant | All scope 1-2 (agent tooling, SDLC) | 🌐 |
| Techmeme | ~6 stories; 0 paradigm-relevant | Dominated by Jensen Huang/Nvidia political scandal | 🌐 |
| Bluesky | — | Health OK; not swept today | 🌐 |
| Web (global) | ~50 pages | — | 🌐 via WebSearch + WebFetch |
| Web (Japan) | ~10 pages | — | 🇯🇵 GIGAZINE ×1, Zenn ×1, note.com ×1, labmemo.com ×1, ai-revolution.co.jp ×1, YouTube ×2 |
| Web (China) | ~8 pages | — | 🇨🇳 Zhihu ×1, Juejin ×1 (blocked), IT之家 ×1, hex2077.dev ×1, 36kr ×1, CSDN ×1 |

---

## Synthesized Findings

### 1. [update] Loop Transformer Mainstream — Inkling-2-Mini + GLM-5.4 (Four Deployments This Week) 🌐 🇯🇵 🇨🇳

**New fact:** Two more commercial looped transformer deployments this week: Inkling-2-Mini (Thinking Machines Lab, Nov 20, HN ~1,477 pts, HF 5,750↑) and GLM-5.4 (Z.ai/Zhipu, Nov 23, HN ~1,097 pts) — bringing the week's total to four (after SenseNova-Loop-9B Nov 18 and LoopFill Nov 17). The paradigm has gone from experimental to multi-vendor production in one week.
- **Assumption violated:** Weight-reuse loops are an inference efficiency trick, not a production-grade compute paradigm.
- **Inkling-2-Mini** (Thinking Machines Lab, Nov 20):
  - **Architecture:** 24-layer sparse MoE decoder; first + last 6 layers run once, middle 12 layers loop ×3 → 48 effective layer applications; 26.4B total / 3.4B active / 5.4B effective per token
  - **Efficiency claim:** compute-equivalent gain 1.51–1.91× for looped middle layers vs 1.24–1.36× for non-looped
  - **Benchmarks:** DeepSWE v1.1 48.2%; SWE-bench Pro v2 Hard 77.9%; BrowseComp 79.0%
  - **Access:** 20GB footprint; runs on MacBook Pro 32GB (Ollama); 1M context; Apache 2.0
  - **JP 🇯🇵:** Zenn (kun432): 「真ん中の12層が3回ループ」 / "middle 12 layers loop three times"; note.com (npaka): 「コード修正DeepSWE v1.1でQwen3.8-27Bを上回りました」 / "surpasses Qwen3.8-27B on DeepSWE v1.1"; GIGAZINE covered day-of; labmemo.com: 「26.4BループMoEがMacBookで動く」/ "26.4B Loop MoE runs on MacBook"
  - **CN 🇨🇳:** IT之家: 「多项表现在100B以内领先」/ "leads multiple benchmarks under 100B"; Juejin breakdown (blocked on fetch); GitHub CN digest (mofish) day-of
- **GLM-5.4** (Z.ai/Zhipu, Nov 23):
  - **Architecture:** 750B; 78 distinct layers, 106 total passes; middle 28 layers (layers 27–54) run twice with gated blending between iterations
  - **Benchmarks (30B test model):** AIME25 +11.3 pts (19.17→30.42); GPQA-Diamond +8.7 pts (47.62→56.31); AA-LCR +7.5 pts; MMLU-Pro +3.3 pts; output tokens -2.0–14.9%
  - **Claim:** 750B achieves performance of 2–3T-parameter models
  - **Availability:** Live for GLM Coding Plan subscribers; `glm-5.4[1m]` model ID; open-weight release pending safety check
  - **Limitation:** Official model card and benchmarks not published as of Nov 24; treat numbers as provisional
  - **JP 🇯🇵:** GIGAZINE (Nov 24): 「各層を2回ずつ実行するLoop Transformer」 / "Loop Transformer executing each layer twice"; xenospectrum.com detailed analysis
  - **CN 🇨🇳:** Zhihu: 「不靠堆参数，靠循环计算提升模型智力？」 / "improving model intelligence through cyclic computation rather than stacking parameters?"; Sina CN; 36kr
- **Pattern across both JP/CN:** dominant framing = 「パラメータを増やさずに性能向上」 / 不堆参数只堆深度 / "capability without parameter cost" — resonates with hardware-constrained deployment culture in both regions
- **Sources (Inkling):** [thinkingmachines.ai](https://thinkingmachines.ai/news/inkling-2-mini/) · [venturebeat](https://venturebeat.com/technology/thinking-machines-wows-with-inkling-2-mini-looped-transformer-model-that-runs-locally-on-laptops) · [marktechpost](https://www.marktechpost.com/2026/11/21/thinking-machines-inkling-2-mini-looped-transformer/) · [unite.ai](https://www.unite.ai/thinking-machines-lab-releases-inkling-2-mini-for-local-devices/) · [wccftech](https://wccftech.com/thinking-machines-unveils-inkling-2-mini-a-powerful-26b-ai-model-that-runs-locally-on-macbooks-with-just-32gb-ram/) · [mlq.ai](https://mlq.ai/news/thinking-machines-releases-inkling-2-mini-an-open-looped-model-that-runs-on-a-laptop/) · [mindstudio](https://www.mindstudio.ai/blog/inkling-2-mini-looped-transformer) · [HF model](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · [Zenn/kun432](https://zenn.dev/kun432/scraps/4d44c5ccf5bf2d) · [note.com/npaka](https://note.com/npaka/n/n05062185b9eb) · [labmemo.com](https://labmemo.com/inkling-2-mini-thinking-machines-2026-11/) · [IT之家](https://www.ithome.com/1/030/907.htm)
- **Sources (GLM-5.4):** [simonwillison.net](https://simonwillison.net/2026/Nov/23/glm-54/) · [datacamp](https://www.datacamp.com/blog/glm-5-4) · [dealroom](https://dealroom.co/news/175167-z-ai-s-glm-5-4-loops-layers-to-rival-2-3t-models-at-750b-parameters/) · [mlq.ai](https://mlq.ai/news/zai-launches-glm-54-a-750-billion-parameter-model-built-on-a-looped-transformer/) · [agentspulse](https://agentspulse.github.io/tutorials/glm-5-4-loop-transformer/) · [GIGAZINE](https://gigazine.net/news/20261124-glm-5-4/) · [xenospectrum](https://xenospectrum.com/glm-5-4-loop-transformer-comparison/) · [Zhihu](https://zhuanlan.zhihu.com/p/2108343813202768479)
- **Platforms:** HN (~1,477 + ~1,097 pts), HF Trending Models (5,750↑), JP (GIGAZINE, Zenn, note.com, labmemo.com, 2× YouTube), CN (Zhihu, Juejin, IT之家, 36kr, Sina)

---

### 2. [update] GPT-6.2 Astra Invents Novel Proof Strategy — Smoktunowicz Gap Theorem in 94 Minutes 🌐

**New fact:** GPT-6.2 Astra produced the first-ever formal Lean proof of Smoktunowicz's 2006 gap theorem — 1,794 lines, 11 files, 94 minutes, $21.58 — by inventing a new mathematical concept when standard Mathlib routes were unavailable.
- **Assumption violated** (from prior thread): AI-assisted formal proof can advance incrementally toward millennium-prize problems, but cannot autonomously innovate proof strategies when standard libraries fail.
- **Theorem:** A finitely-generated graded algebra over a field with no zero divisors and finite-dimensional degree-zero part has Gelfand–Kirillov dimension ≤2 or ≥3; no middle ground exists.
- **Novel strategy:** Three theorems required by the published proof were absent from Lean's Mathlib. Astra invented "capacity" — a metric measuring the minimum dimensional defect across subspaces — and built the proof on that new quantity instead of following the established route.
- **Significance:** First known formal proof of this theorem in Lean; Astra now leads the Autoform-Hard leaderboard at 49/56 (vs GPT-6.2 Sol 48/56, Claude Fable 5.2 48/56).
- **Context with GRH:** Prior thread tracked the Nov 20 GRH proof claim (Lean-verified, 175K files, $1M Clay Prize pending peer review). Smoktunowicz is a smaller theorem but demonstrates a qualitatively different capability — autonomous mathematical creativity when resources are absent, not just scale.
- **Sources:** [vals.ai](https://www.vals.ai/blogs/smoktunowicz-gap-theorem) · [the-decoder.com](https://the-decoder.com/gpt-6-2-astra-solved-a-math-theorem-no-other-ai-could-crack-then-invented-its-own-proof-strategy/) · [emergent.sh](https://emergent.sh/news/gpt-6-2-astra-formalizes-smoktunowicz-s-gap) · [36kr EN](https://eu.36kr.com/en/p/4077608933954436) · [alphasignal.ai](https://alphasignal.ai/news/openai-s-gpt-6-2-astra-proves-a-math-theorem-no-computer-ever-could)
- **Platforms:** Web (global); HN not yet spiked for this specific story today

---

### 3. [update] Weight-Space Programming Wave — WeightCode + WeightLoop 🌐

**New fact:** Two new WSP papers extend the MIT CSAIL weight-space programming paradigm to practical applications: WeightCode achieves 0%→99.8% on composition tasks without any gradient training; WeightLoop closes 5.10–18.56% error gap in scientific predictors using experimental feedback.
- **Assumption violated** (from prior thread): Direct weight manipulation requires specialized frontier models as editors and is limited to reading/understanding weights — this week shows practical engineering of capabilities via weight programs.
- **WeightCode** (arXiv:2611.25476):
  - Frozen LM writes executable programs that install new computations directly into trained network weights
  - **Results:** 0%→99.8% command composition; 0%→98.4% new robot pickup actions; 8.84–17.62 ImageNet accuracy points (net gains preserving clean accuracy, outperforming best of 8 fine-tuning methods)
  - **Transferability:** Programs retain 83–110% of source-network gains on average when rerun on independent networks
- **WeightLoop** (arXiv:2611.07319):
  - Converts experimental feedback (scientific measurements) into persistent model updates via WSP
  - **Results:** 5.10–18.56% lower primary error across four scientific predictors; weather RMSE -13.28% from modifying 4 output-bias parameters
- **Relationship to prior thread:** MIT CSAIL (Oct-Nov) established that GPT-6 Astra can read/write external model weights; WeightCode and WeightLoop show this becoming a practical engineering tool.
- **Sources:** [arxiv:2611.25476](https://arxiv.org/abs/2611.25476) · [arxiv HTML](https://arxiv.org/html/2611.25476) · [PwC](https://paperswithcode.co/paper/2611.25476) · [arxiv:2611.07319](https://arxiv.org/pdf/2611.07319)
- **Platforms:** ArXiv, Papers With Code

---

### 4. [update] LLM Self-Weight Editing Scales Down to 0.8B — Self-WSP 🌐

**New fact:** Self-WSP (arXiv:2611.28833) shows Qwen3.5-0.8B editing its own weights without gradient training; GSM8K 11.8%→62.2%, MATH500 7.0%→32.2% — sometimes with only 16 parameter changes. Critical caveat: model shows "little understanding" of edits; random search performs comparably, raising interpretability questions.
- **Assumption violated** (from prior thread arXiv:2611.21885): Self-weight editing is scale-dependent — only the largest models succeed; smaller models either make no edit or break themselves.
- **New nuance:** 0.8B succeeds, contradicting the 27B threshold in the prior paper — but the mechanism may be search/brute-force, not reasoning. This distinguishes emergent capability from guided improvement.
- **Sources:** [arxiv:2611.28833](https://arxiv.org/abs/2611.28833) · [PwC](https://paperswithcode.co/paper/2611.28833)
- **Platforms:** ArXiv, Papers With Code

---

### 5. [new] Motion Mamba 2.0 — Mamba SSM Deployed on Physical Humanoid Robot 🌐

**Assumption violated:** Transformer-based architectures are sufficient/dominant for robot motion generation; recurrent SSM architectures offer no practical advantage for embodied control.
- **Paper:** arXiv:2611.29897 (Peking University, Nov 23, 2026)
- **Architecture:** Mamba-based root-body diffusion model (non-transformer); Persistent Content Memory (PCM) stores compressed Mamba recurrent states + text features in dynamically updated content slots; local attention reads PCM
- **Why Mamba over Transformer:** Bounded attention caches limit access to distant motion history; Mamba's recurrent state provides persistent, compressed long-horizon memory across the full trajectory
- **Results:**
  - RTX 4090 latency: 1,685ms → 276ms (6.14× speedup)
  - Accurate terminal control over rollouts up to 39.52 seconds
  - **Real-world:** Deployed on Unitree G1 humanoid robot for sequential text-guided actions and interactive locomotion
- **HF engagement:** 171 upvotes on HF Daily Papers (Nov 24)
- **Why notable for paradigm-watch:** This is the first paper to show Mamba SSM providing a concrete, deployed advantage for physical robot long-horizon motion — not benchmark improvement on simulation, but working hardware control.
- **Sources:** [arxiv:2611.29897](https://arxiv.org/abs/2611.29897) · [arXiv HTML](https://arxiv.org/html/2611.29897) · [HuggingFace](https://huggingface.co/papers/2611.29897) · [PwC](https://paperswithcode.co/paper/2611.29897) · [GitHub](https://github.com/AIGeeksGroup/MotionMamba2.0) · [hyper.ai](https://hyper.ai/en/papers/2611.29897)
- **Platforms:** HF Daily Papers (171↑)

---

### 6. [update] World Model Race — WorldLatent Unifies 4D Perception+Generation; Native LAM 🌐

**New fact:** WorldLatent (Google/U Maryland, arXiv:2611.31209, Nov 23) achieves specialist-level zero-shot 4D perception + coherent generation + controllable editing from a single model in one unified 4D latent space — perception and generation as complementary denoising, not separate pipelines. Native LAM (arXiv:2611.30898) adds: PAWlicy achieves 93.6% on RoboTwin 2.0 with zero-shot transfer across robots/scenes/hands.
- **Assumption violated** (from prior thread): World models require separate specialized systems for perception vs. generation; they cannot unify 4D tasks in a single latent protocol.
- **WorldLatent details:**
  - **Who:** Jingxi Chen, Yujia Chen, Cornelia Fermuller, Yiannis Aloimonos, Wen-Sheng Chu (U Maryland), Du Tran (Google)
  - Multimodal VAE compresses 4D appearance + geometry + dynamics → single structured latent
  - Both perception and generation operate as denoising processes in the same latent space
  - Zero-shot: depth estimation, camera estimation, generation, editing — all from one model
- **Native LAM details (arXiv:2611.30898):**
  - Pretrained video world model serves dual purpose (inverse + forward dynamics) via learnable dynamics registers
  - PAWlicy (their VLA training paradigm): 93.6% RoboTwin 2.0
  - Zero-shot transfer from new robots, scenes, and human hands to robot hands
- **Sources:** [arxiv:2611.31209](https://arxiv.org/abs/2611.31209) · [HF](https://huggingface.co/papers/2611.31209) · [PwC](https://paperswithcode.co/paper/2611.31209) · [ArXivSignals](https://arxivsignals.io/papers/2611.31209) · [arxiv:2611.30898](https://arxiv.org/abs/2611.30898)
- **Platforms:** HF Daily Papers, ArXiv

---

### 7. [update] CoEvoBench — Recursive Self-Improvement Hits Early Plateau 🌐

**New fact:** CoEvoBench (Zhejiang U/Alibaba/SJTU, arXiv:2611.27116, Nov 20) empirically measures recursive co-evolution of model+harness: first improvement delivers ~75% of total gain; in 25 of 28 improving runs, the first rise was the largest. Models then stall. Bottleneck: "turning feedback from an improved system into the next one."
- **Assumption violated** (implicit in frontis-ma1 thread): Recursive self-improvement can compound gains continuously given adequate feedback and time budget.
- **Benchmark:** 5 agentic domains; 24-hour fixed compute budget; LLMs as researchers co-evolving model+harness simultaneously
- **Additional finding:** Co-evolution succeeds on interactive tasks but rarely on complex, long-horizon coding problems; >4/5 of gap to instruction-tuned reference closed on interactive domains
- **Context:** Distinct from GPT-6.2 Astra's "High self-improvement" rating (which measures single-step capability threshold, not iterative compounding). CoEvoBench measures recursive iteration — and finds a plateau after the first step.
- **Sources:** [arxiv:2611.27116 via ArXivSignals](https://arxivsignals.io/papers/2611.27116) · [katie-coevobench GitHub](https://github.com/iamvolshi/katie-coevobench) · [hex2077.dev daily](https://hex2077.dev/docs/2026-11/2026-11-24/)
- **Platforms:** ArXiv, hex2077.dev daily digest

---

**Still true** (ongoing, no new facts today):

- `frostbite-ai-designed-cpu` — AI swarms design novel CPU (interaction nets); 4.59× perf/watt; pre-silicon
- `typesafe-jev-system-one-models` — Jeveration: frozen VLM generates images in 78ms (122×); Decisions API GA
- `diffusion-lm-scaling-wave` — DiffuSpace 500M RMB; Mercury 3; FewStepRL; diffusion LM as parallel post-AR track (CN confirms still active)
- `scalevla-frontier-vla-scaling` — ScaleVLA 552B; 10 demos at 552B > 50 demos at 2B
- `umm-jepa-unified-generative-understanding` — generative pretraining targeting understanding representations
- `calpha-native-biomolecular-lm` — protein folding natively in Qwen3.5-9B via emission token
- `latent-feedback-compute-data-amplifier` — 48% compute / 47% data savings via top-layer feedback
- `jepa4r-4d-pointcloud-world-model` — embodied JEPA 4D point-cloud; 1.1cm error over 200 steps
- `minions-distributed-apple-silicon-gpu` — FreeToken; 753B on single workstation
- `lingbot-touch-tactile-foundation-model` — Ant Group sensor-agnostic tactile FM
- `sage-taiyi-metacognitive-science` — metacognitive architecture for scientific discovery
- `energy-tweedie-score-energy-bridge` — Tweedie formula extended to arbitrary Gibbs; NeurIPS 2026
- `vflash-parallel-spatial-primitive-decoding` — NVIDIA VFlash 25× speed
- `muir-linear-attention-asymmetric-gating` — Google Muir 1M-token recall at 25MB state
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

---

## Cross-Source Patterns

**1. Loop Transformer as Dominant Architecture Story This Week (🌐 HN + HF + 🇯🇵 JP + 🇨🇳 CN)**
- Three distinct deployments in 4 days: Inkling-2-Mini (Nov 20), SenseNova-Loop-9B (Nov 18), GLM-5.4 (Nov 23)
- Combined HN engagement: ~1,477 + ~1,097 = ~2,574 pts; HF: 5,750↑ (Inkling alone)
- JP community: "capability without parameter cost" — aligns with MacBook/consumer hardware interest
- CN community: 「循环计算」framing competing with diffusion LMs as post-transformer paradigm
- Pattern: Loop transformer has gone from single research proposal (LoopFill, Nov 17) → 3 commercial deployments (Nov 18-23) in one week — faster commercial adoption than any prior non-transformer architecture this year

**2. Weight-Space Programming Wave — 4+ Papers in One Week (🌐 ArXiv)**
- WeightCode (2611.25476), Self-WSP (2611.28833), WeightLoop (2611.07319): all published this week
- MIT CSAIL "weight-space programming" (Oct-Nov) proved concepts; this week shows applications
- Scale finding reversal: Self-WSP works at 0.8B (prior paper said only 27B+)
- Pattern: WSP moving from "remarkable demo" to engineering toolkit; interpretability gap remains

**3. AI Autonomous Mathematical Creativity (🌐 global)**
- Nov 20: GRH claimed proved (175K Lean files, Clay Prize pending)
- Nov 24: Smoktunowicz gap theorem formally proven in 94 mins, novel "capacity" concept invented
- Both involve Claude/Astra inventing mathematical machinery when standard approaches unavailable
- Pattern: AI math capabilities no longer limited to searching known proof routes; AI now fills Mathlib gaps with novel mathematical ideas

---

## Per-Platform Tables

**Hacker News:**

| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| (various) | Inkling-2-Mini: Thinking Machines looped transformer | ~1,477 | — | "runs locally on laptops; loops middle 12 layers 3×" | https://thinkingmachines.ai/news/inkling-2-mini/ |
| (various) | GLM-5.4: Z.ai Loop Transformer flagship 750B | ~1,097 | — | "loops 28 layers twice to rival 2-3T models" | https://simonwillison.net/2026/Nov/23/glm-54/ |
| fzakaria | 2035 came early (Nix/WASM) | 890 | 333 | "any Nix package, 300K versions, straight from browser" | https://fzakaria.com/2026/11/23/2035-came-early |
| (various) | LLM agents work for parent companies, not for you | 790 | 335 | (scope 1; noted as out-of-scope) | https://michaelharley.net/posts/2026/11/01/llm-agents-work-for-their-parent-companies-not-for-you/ |
| sous-labs | Songe: training engine using idle compute | 117 | 34 | "Quick Dreams / Deep Dreams adapter fine-tuning on idle GPU" | https://github.com/sous-labs/songe |

**HuggingFace Daily Papers (paradigm-relevant):**

| Paper | HF↑ | arXiv | Assumption Violated |
|-------|-----|-------|---------------------|
| Motion Mamba 2.0 | 171 | 2611.29897 | [new] Transformer-dominant for robot motion; Mamba SSM deployed on physical G1 humanoid |
| 3AGameFactory-Motion | 1,380 | 2611.30013 | Agents write motion programs (not neural outputs) for 3D animation — neural-output-only paradigm |
| World Models as Native Latent Action Models | (daily) | 2611.30898 | [update] Separate perception/generation pipelines required |
| WorldLatent: Unified 4D Latent | (daily) | 2611.31209 | [update] Perception and generation require separate specialized architectures |

**HuggingFace Trending Models (paradigm-relevant):**

| Model | HF↑ | Architecture | Notes |
|-------|-----|--------------|-------|
| thinkingmachines/Inkling-2-Mini | 5,750 | Looped Transformer (MoE) | [update] Commercial looped transformer; Apache 2.0 |
| Lightricks/LTX-2.5 | 13,300 | DiT (video+audio) | "Open world model with open weights"; multishot generation; world-model-race adjacent |
| sensenova/SenseNova-Loop-9B | 681 | Looped Transformer | [ongoing] Still trending from Nov 18 release |

**GitHub Trending:**

No paradigm-relevant repos. All top entries are scope 1-2 (agent tooling, SDLC methodology).

**Techmeme:**

No AI research/architecture stories. Dominated by Jensen Huang/Nvidia political scandal.

**Web:**

| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | thinkingmachines.ai | https://thinkingmachines.ai/news/inkling-2-mini/ | Inkling-2-Mini official announcement |
| 🌐 | venturebeat | https://venturebeat.com/technology/thinking-machines-wows-with-inkling-2-mini-looped-transformer-model-that-runs-locally-on-laptops | Inkling-2-Mini mainstream coverage |
| 🌐 | marktechpost | https://www.marktechpost.com/2026/11/21/thinking-machines-inkling-2-mini-looped-transformer/ | "26B Looped MoE Runs on 32GB Mac" |
| 🌐 | mlq.ai (Inkling) | https://mlq.ai/news/thinking-machines-releases-inkling-2-mini-an-open-looped-model-that-runs-on-a-laptop/ | Architecture detail |
| 🌐 | mlq.ai (GLM-5.4) | https://mlq.ai/news/zai-launches-glm-54-a-750-billion-parameter-model-built-on-a-looped-transformer/ | GLM-5.4 overview |
| 🌐 | simonwillison.net | https://simonwillison.net/2026/Nov/23/glm-54/ | GLM-5.4 (Simon Willison deep-read) |
| 🌐 | datacamp | https://www.datacamp.com/blog/glm-5-4 | GLM-5.4 generalized coding framing |
| 🌐 | dealroom | https://dealroom.co/news/175167-z-ai-s-glm-5-4-loops-layers-to-rival-2-3t-models-at-750b-parameters/ | GLM-5.4 |
| 🌐 | agentspulse | https://agentspulse.github.io/tutorials/glm-5-4-loop-transformer/ | GLM-5.4 architecture limits |
| 🌐 | dev.to/amananandrai | https://dev.to/amananandrai/loop-transformers-thinking-deeper-without-getting-bigger-glm-54-inkling-2-mini-501m | Both models side-by-side |
| 🌐 | HuggingFace Inkling | https://huggingface.co/thinkingmachines/Inkling-2-Mini | 5,750↑ trending |
| 🌐 | vals.ai | https://www.vals.ai/blogs/smoktunowicz-gap-theorem | Smoktunowicz proof details |
| 🌐 | the-decoder.com | https://the-decoder.com/gpt-6-2-astra-solved-a-math-theorem-no-other-ai-could-crack-then-invented-its-own-proof-strategy/ | Smoktunowicz novel strategy |
| 🌐 | emergent.sh | https://emergent.sh/news/gpt-6-2-astra-formalizes-smoktunowicz-s-gap | Smoktunowicz formal proof |
| 🌐 | 36kr EN | https://eu.36kr.com/en/p/4077608933954436 | Smoktunowicz in 94 mins |
| 🌐 | alphasignal.ai | https://alphasignal.ai/news/openai-s-gpt-6-2-astra-proves-a-math-theorem-no-computer-ever-could | Smoktunowicz |
| 🌐 | arxiv:2611.25476 | https://arxiv.org/abs/2611.25476 | WeightCode |
| 🌐 | arxiv:2611.28833 | https://arxiv.org/abs/2611.28833 | Self-WSP |
| 🌐 | arxiv:2611.07319 | https://arxiv.org/pdf/2611.07319 | WeightLoop |
| 🌐 | arxiv:2611.29897 | https://arxiv.org/abs/2611.29897 | Motion Mamba 2.0 |
| 🌐 | arxiv:2611.31209 | https://arxiv.org/abs/2611.31209 | WorldLatent |
| 🌐 | arxiv:2611.30898 | https://arxiv.org/abs/2611.30898 | Native LAM |
| 🌐 | arxivsignals:2611.27116 | https://arxivsignals.io/papers/2611.27116 | CoEvoBench |
| 🌐 | github/AIGeeksGroup/MotionMamba2.0 | https://github.com/AIGeeksGroup/MotionMamba2.0 | Motion Mamba 2.0 code |
| 🌐 | HF Motion Mamba | https://huggingface.co/papers/2611.29897 | 171↑ |
| 🌐 | HF WorldLatent | https://huggingface.co/papers/2611.31209 | WorldLatent |
| 🌐 | LTX-2.5 HF | https://huggingface.co/Lightricks/LTX-2.5 | 13,300↑ open world model |
| 🌐 | hex2077.dev | https://hex2077.dev/docs/2026-11/2026-11-24/ | CN AI daily digest |
| 🌐 | agents-radar digest | https://github.com/kouweizhu/agents-radar/issues/1101 | HN AI digest |
| 🌐 | agents-radar digest | https://github.com/kouweizhu/agents-radar/issues/1102 | HN AI digest |
| 🌐 | unite.ai | https://www.unite.ai/thinking-machines-lab-releases-inkling-2-mini-for-local-devices/ | Inkling-2-Mini |
| 🌐 | wccftech | https://wccftech.com/thinking-machines-unveils-inkling-2-mini-a-powerful-26b-ai-model-that-runs-locally-on-macbooks-with-just-32gb-ram/ | Inkling-2-Mini |
| 🌐 | mindstudio | https://www.mindstudio.ai/blog/inkling-2-mini-looped-transformer | Inkling architecture |
| 🌐 | katie-coevobench | https://github.com/iamvolshi/katie-coevobench | CoEvoBench public harness |
| 🌐 | PwC:2611.25476 | https://paperswithcode.co/paper/2611.25476 | WeightCode |
| 🌐 | PwC:2611.28833 | https://paperswithcode.co/paper/2611.28833 | Self-WSP |
| 🌐 | PwC:2611.29897 | https://paperswithcode.co/paper/2611.29897 | Motion Mamba 2.0 |
| 🌐 | PwC:2611.31209 | https://paperswithcode.co/paper/2611.31209 | WorldLatent |
| 🌐 | hyper.ai | https://hyper.ai/en/papers/2611.29897 | Motion Mamba 2.0 |
| 🌐 | 36kr Raschka | https://36kr.com/p/3638903169125511 | CN: Transformer vs diffusion LM framing |
| 🌐 | CSDN architectures | https://blog.csdn.net/csdnnews/article/details/171227189 | CN: post-Transformer landscape |
| 🇯🇵 | GIGAZINE (GLM-5.4) | https://gigazine.net/news/20261124-glm-5-4/ | JP same-day GLM-5.4 coverage |
| 🇯🇵 | xenospectrum.com | https://xenospectrum.com/glm-5-4-loop-transformer-comparison/ | GLM-5.4 benchmark analysis |
| 🇯🇵 | Zenn/kun432 | https://zenn.dev/kun432/scraps/4d44c5ccf5bf2d | Inkling-2-Mini JP analysis |
| 🇯🇵 | note.com/npaka | https://note.com/npaka/n/n05062185b9eb | "loops 3× for deeper computation" |
| 🇯🇵 | labmemo.com | https://labmemo.com/inkling-2-mini-thinking-machines-2026-11/ | Inkling-2-Mini JP |
| 🇯🇵 | ai-revolution.co.jp | https://ai-revolution.co.jp/media/what-is-inkling-2-mini/ | Full JP explainer |
| 🇨🇳 | Zhihu (GLM-5.4) | https://zhuanlan.zhihu.com/p/2108343813202768479 | 「循环计算提升模型智力」 |
| 🇨🇳 | IT之家 | https://www.ithome.com/1/030/907.htm | Inkling-2-Mini 100B-under leader |
| 🇨🇳 | Juejin | https://juejin.cn/post/7711231601589370915 | Inkling-2-Mini breakdown |
| 🇨🇳 | hex2077.dev daily | https://hex2077.dev/docs/2026-11/2026-11-24/ | Full CN AI daily |
| 🇨🇳 | 36kr architecture | https://36kr.com/p/3638903169125511 | Raschka 2026 predictions |
| 🇨🇳 | CSDN next-gen models | https://blog.csdn.net/csdnnews/article/details/171227189 | CN post-Transformer landscape |

---

## Stats Block

```
├─ 🟠 Reddit: 0 threads │ blocked (all runs)
├─ 🔵 X: excluded per instructions
├─ 🔴 YouTube: 0 videos │ 2 JP-language YouTube links noted; not swept for content
├─ 🟢 HN: ~20 stories scanned │ 2 paradigm-relevant (Inkling-2-Mini ~1,477 pts; GLM-5.4 ~1,097 pts) │ via agents-radar digest
├─ 🟣 TikTok: 0 videos │ not swept
├─ 🩷 Instagram: 0 reels │ not swept
├─ 🦋 Bluesky: 0 posts │ health OK; not swept today
├─ 📊 Polymarket: 0 markets │ not swept
├─ 🌐 Web: ~50 pages │ 🇯🇵 10 (GIGAZINE ×1, Zenn ×1, note.com ×1, labmemo.com ×1, ai-revolution.co.jp ×1, xenospectrum.com ×1, YouTube ×2, alphaxiv ×1) │ 🇨🇳 8 (Zhihu ×1, Juejin ×1 blocked, IT之家 ×1, hex2077.dev ×1, 36kr ×1, CSDN ×1, Sina ×1)
└─ 🗣️ Top voices: Thinking Machines Lab (Inkling-2-Mini) │ Z.ai/Zhipu (GLM-5.4) │ Vals AI/GPT-6.2 Astra (Smoktunowicz) │ Peking U (Motion Mamba 2.0) │ Google/UMD (WorldLatent)
```

---

## Out of Scope but Notable

- **3AGameFactory-Motion** (arXiv:2611.30013, 1,380 HF↑): Peking U agent writes compact parametric skeleton + motion programs; deterministic executor handles rigging + kinematics. Challenges end-to-end neural generation for 3D animation (scope 1-adjacent but structural paradigm shift for constrained generative tasks). [https://arxiv.org/abs/2611.30013]
- **LTX-2.5** (Lightricks, 13,300 HF↑): Open-weight video+audio DiT; self-described "open world model"; native multishot generation across scenes; dynamic compute allocation per scene complexity. High engagement — world-model framing is starting to reach video generation products. [https://huggingface.co/Lightricks/LTX-2.5]
- **Songe** (HN 117 pts): Local model training with idle compute; adapter fine-tuning on-device without sending data to cloud. Privacy-first personalized model improvement — scope 1-2 but challenges the assumption that effective model improvement requires cloud infrastructure. [https://github.com/sous-labs/songe]
- **"2035 came early"** (HN 890 pts): Nix 300K packages in browser via WebAssembly — not AI, but a software substrate shift relevant to future local AI deployment environments. [https://fzakaria.com/2026/11/23/2035-came-early]
- **Techmeme dominated by Jensen Huang/Nvidia political scandal** (Nov 24): Zero AI research stories in Techmeme top-10 today — entire AI policy/governance surface consumed by US domestic politics around Nvidia.

---

## Data Gaps

- **DuckDuckGo HTML endpoint:** CAPTCHA-blocked — **16th consecutive run** (Oct 2–Nov 24). JP/CN discovery done via WebSearch in Japanese/Chinese + direct page fetches.
- **last30days skill:** Unavailable — sweep conducted manually for 16th consecutive run.
- **Reddit (r/MachineLearning):** Blocked persistent — all runs. r/ML community reactions unknown.
- **Bluesky:** Health OK; not swept in this run.
- **YouTube / TikTok / Instagram / Polymarket:** Not swept.
- **Zhihu direct fetch (GLM-5.4 article):** 403 Forbidden — content from search snippets only.
- **Juejin (Inkling-2-Mini breakdown):** Page returned "Please wait" — content from search snippets only.
- **Techmeme:** Zero AI research stories today (Nvidia/political scandal dominates) — no Techmeme coverage of loop transformers or math proofs available.
- **HN point counts:** Approximate (via agents-radar digest); direct HN front-page fetch did not show Inkling/GLM as current front-page stories (posted earlier this week).
- **GLM-5.4 official benchmarks:** Not published as of Nov 24; 30B test model numbers are proxy only; treat 750B claims as provisional.

**Coverage estimate:** ~72%. Loop transformer wave very well covered (Inkling-2-Mini 12+ sources, GLM-5.4 10+ sources). Smoktunowicz proof from 5 sources. WeightCode/Self-WSP from 2-3 sources each. Motion Mamba 2.0 from 6 sources. WorldLatent/Native LAM from 3-4 sources each. CoEvoBench from 2 sources. Reddit/Bluesky/YouTube/TikTok zero. Zhihu and Juejin partially blocked.

---

## Key Quotes

> "A 26B-parameter looping transformer small enough to run on laptops with sufficient power for agentic tasks" (「26Bパラメータのループトランスフォーマーで、ラップトップで動作できるほど小さく、エージェント的な作業に十分なパワー」) — Zenn/kun432 on Inkling-2-Mini ([link](https://zenn.dev/kun432/scraps/4d44c5ccf5bf2d)) 🇯🇵

> "Improving model intelligence through 'cyclic computation' rather than stacking parameters?" (「不靠堆参数，靠循环计算提升模型智力？」) — Zhihu on GLM-5.4 ([link](https://zhuanlan.zhihu.com/p/2108343813202768479)) 🇨🇳

> "GPT-6.2 Astra solved a math theorem no other AI could crack, then invented its own proof strategy" — The Decoder ([link](https://the-decoder.com/gpt-6-2-astra-solved-a-math-theorem-no-other-ai-could-crack-then-invented-its-own-proof-strategy/)) 🌐

> "The model defines capacity as the smallest defect among subspaces — a quantity from existing research that Astra repurposed to bypass three deep theorems missing from Mathlib." — Vals AI on Smoktunowicz proof ([link](https://www.vals.ai/blogs/smoktunowicz-gap-theorem)) 🌐

> "Programs retain 83–110% of their source-network gains on average when rerun on independent networks." — WeightCode arXiv:2611.25476 ([link](https://arxiv.org/abs/2611.25476)) 🌐

> "The model shows little understanding of the edits it makes, and WSP driven by random search sometimes performs comparably." — Self-WSP arXiv:2611.28833, critical limitation ([link](https://arxiv.org/abs/2611.28833)) 🌐

> "Bounded attention caches limit access to distant history." — Motion Mamba 2.0, arXiv:2611.29897, on why Mamba SSM outperforms transformers for long-horizon humanoid control ([link](https://arxiv.org/abs/2611.29897)) 🌐

> "Current LLM researchers make a strong first improvement, then stall — the first candidate delivering about three quarters of the total gain." — CoEvoBench arXiv:2611.27116, on recursive co-evolution limits ([link](https://arxivsignals.io/papers/2611.27116)) 🌐
