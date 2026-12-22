# Paradigm Watch — Daily Briefing
**Date:** 2026-12-22
**Query type:** GENERAL
**Sources:** Hacker News, Hugging Face Papers (daily + trending), GitHub Trending, Techmeme, WebSearch (global), note.com, Qiita, Zhihu, CSDN, Juejin, NBD (每日经济新闻), Sohu, Huxiu, Tencent News

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | ~60 stories (pp.1-2) | ~16,000+ pts, ~8,000+ comments | 🌐 paradigm-relevant subset |
| Hugging Face Papers (daily) | 20 papers | 6–167 upvotes | 🌐 Dec 22 daily |
| Hugging Face Papers (trending) | 29 papers | 1–286 upvotes | 🌐 multi-day trending |
| GitHub Trending | 10 repos | — | 🌐 mostly Scopes 1-2 |
| Techmeme | ~10 stories | — | 🌐 Dec 22 |
| Web (global) | ~50 pages | — | 🌐 via WebSearch + direct fetches |
| Web (Japan) | 5 pages | — | 🇯🇵 note.com (NeurIPS summary, Mamba arch, embodied AI) |
| Web (China) | 10 pages | — | 🇨🇳 Zhihu, CSDN, Juejin, NBD, Sohu, Huxiu, Tencent, Aibase |
| Reddit | 0 | — | blocked |
| YouTube / TikTok / Instagram | 0 | — | not swept |
| Bluesky | 0 | — | bluesky=OK; no paradigm-watch signals surfaced |
| Polymarket | 0 | — | no relevant markets |
| DuckDuckGo HTML (JP/CN) | 0 | — | CAPTCHA (consistent with Dec 2–18) |

---

## Synthesized Findings

### 1. [update] RSI Crosses from Research to Institutional Reality: Anthropic's Speed Limit + 51% AI-AI R&D 🌐

**New facts since prior:** Anthropic (Dec 21-22) published two simultaneous data points: (a) Model 8 (trained Dec 3) was placed under a 14-day waiting period — blocking capabilities research, 98% reduction in self-improvement compute; (b) Automation Level 4 now accounts for 51% of Anthropic's AI R&D (from <1% in February), median researcher spends $23K/day on AI agents (from $197 in January), 96.4% of code merged is AI-authored. **Internal docs leaked to FT: "meaningful RSI" could emerge as early as summer 2027.**

**Assumption violated:** "Recursive self-improvement is a theoretical future risk, not an institutional reality to govern today."

**Evidence:**
- **Model 8 speed limit:** trained Dec 3, 14-day hold before capabilities use; 0.3% compute (95% CI: 0.1%–1.1%) vs Model 7's 12% in first 14 days without restriction = 98% reduction
- **Four blocked categories:** compute multiplier research; training speedup; RL environment design for capabilities; directing models to perform these tasks
- **51% at Level 4:** "AI leads, completing most of the task end to end from a high-level ask"; humans supervise, course-correct, approve
- **Scale of change:** $197 → $23,000 median daily agent spend (Jan→Nov); 90th percentile $252K/day; 96.4% AI-authored code merged
- **Meaningful RSI mid-2027:** leaked FT internal docs
- **Dario Amodei:** calling for legally mandated 60-90 day waiting periods
- 🌐 https://interestingengineering.com/ai-robotics/anthropic-two-week-pause-model-self-improvement | https://explainx.ai/blog/anthropic-14-day-waiting-period-model-8-pilot | https://www.anthropic.com/research/ai-changing-ai-research | https://aiweekly.co/alerts/anthropic-51-of-internal-rd-reached-level-4-automation | https://officechai.com/ai/a-majority-of-ai-rd-work-at-anthropic-is-now-done-by-ai | https://officechai.com/ai/median-anthropic-researcher-now-spends-23k-on-ai-agents-per-day-90th-percentile-spends-252k | https://technewsreel.com/artificial-intelligence/anthropic-implements-speed-limit-to-block-ai-recursive-self-improvement | https://ai-tldr.dev/releases/anthropic-how-ai-is-changing-ai-research/ | https://trendandticker.com/news/technology/2026-12-22/anthropic-rd-automation-index-51-percent-claude-leads | https://aiinsightsnews.net/ai-automating-ai-research/

---

### 2. [update] JEPA Controversy: "Solved JEPA" Viral Claim + 360°-JEPA Challenges the LLM-to-AGI Path 🌐🇨🇳

**New facts since prior:** Two concurrent events: (a) Zhejiang PhD **Sun Junhan** posted Dec 13 "I've completely solved JEPA. A new multimodal era is coming" — Yann LeCun reacted 👀 — but as of Dec 22, no paper or code exists; (b) **360°-JEPA** (arXiv:2612.22573, 286 HF trending↑, Chinese team) published, training unmodified encoders on unlabeled 360° panoramas via spherically aligned ray prediction, doubling polar semantic retention across 15/16 tested backbones in 1.5 GPU-hours.

**Assumption violated:** "Visual encoders for panoramic geometry require specialized architectures or labeled supervision; and LLMs are the sufficient path to AGI even for physical-world tasks."

**Evidence — 360°-JEPA:**
- **Method:** predicts momentum-teacher representations along physically aligned rays on a sphere; works with any existing pretrained encoder; no labeled data
- **Results:** >2× polar semantic retention; >10 points depth accuracy on DINOv3-L; 15/16 backbones improved; 54.98 upright / 54.49 rotated mIoU; 360RepBench (14 tracks)
- **Training cost:** 1.5 GPU-hours over 85K panoramas; zero inference overhead

**Evidence — Viral claim:**
- Sun Junhan (1st-year Zhejiang PhD; advisors: Guofeng Zhang + Hao Zhao/Tsinghua): Dec 13 post; LeCun 👀; community at github.com/hhxpoint/solved-jepa tracking
- Two independent open-source reproductions emerged before the paper; Tianjin University team deployed INTACT on real robot at 96.7% simulation success rate
- INTACT (arXiv:2607.26056, Sun Junhan prior work): 95.61% macro success on 4 visual-control tasks; 300× latency reduction vs CEM-based search; 60% zero-shot real-robot — may be the "solved" work
- 🇨🇳 360°-JEPA first author Zhang Jiao in NBD exclusive: "如果我们希望机器也能在物理世界中做事，仅靠'预测下一个token'是不够的" ("If we hope machines can do things in the physical world, predicting the next token alone is insufficient") | https://www.nbd.com.cn/articles/2026-12-22/4684930.html
- 🇨🇳 Huxiu: "大语言模型走错路" (LLMs took the wrong path) | https://www.huxiu.com/article/4913651.html
- 🇨🇳 Sohu: community reproductions emerged before the paper | https://m.sohu.com/a/1116034060_122066679
- 🌐 https://arxiv.org/abs/2612.22573 | https://jepasolved.com/junhan-sun-jepa-claim | https://jepasolved.com/ | https://nexuain.com/blog/jepa-viral-claim-vs-published-evidence | https://github.com/hhxpoint/solved-jepa | https://arxiv.org/abs/2607.26056 | https://kenhuangus.substack.com/p/two-solved-jepa-claims-one-real-result
- **CN framing:** "AI技术路线被改写" (AI technical route being rewritten); "大模型走错路" (LLMs took the wrong path) — consensus CN framing across Zhihu, CSDN, NBD, Huxiu, Tencent News

---

### 3. [update] AI-Proven Theorems Feed Back Into AI Training: Riemann-8K Creates a Proof-to-Training Loop 🌐

**New facts since prior:** **Riemann-8K** (arXiv:2612.32252, SJTU, Dec 22, 13 HF↑) mines the 2026 AI-proven Riemann Hypothesis Lean library (17M+ lines) into 8,058 verified training demonstrations; Qwen3.8-27B pass@4 improves 39.34%→70.49% miniF2F, 8.60%→22.04% ProofNet. This creates a novel closed loop: AI proves theorem → verified proofs become training data → trains better provers. **Terry Tao blog** (Dec 20, guest post Adam Larios, HN 256 pts): notes AI solved the **Navier-Stokes Millennium Problem** (OpenAI, Sept 8, 10,000 agents, 88 hours; forced/driven version; disputed as partial by some experts). Prior: Beal's Conjecture (Dec 14) + Mathocalypse Tracker (Dec 18).

**Assumption violated:** "AI-proven theorems are endpoints; they cannot be inputs that improve future AI provers."

**Evidence:**
- **Riemann-8K loop:** replays proofs → intermediate theorems extracted → teacher models propose solutions → verified against Lean; >75% of pass@1 improvements come from theorems that failed ALL original attempts
- **Navier-Stokes claim**: OpenAI internal system; 10K agents; 88 hours; September 8, 2026; proves dynamics can develop singularity in finite time for forced version; standard Millennium Prize statement ("cleanest form") likely not fully solved
- **Companion**: "A protein-folding expert would like a word with mathematicians" (Quanta, HN 248 pts) — adjacent expertise debate
- **JP coverage**: 36kr (security-blocked) reported Tianjin University independently validated INTACT (Zhejiang's related JEPA work) on real hardware
- 🌐 https://arxiv.org/abs/2612.32252 | https://openai.com/index/navier-stokes-solution/ | https://qz.com/openai-ai-navier-stokes-millennium-prize-math-090826 | https://us.cnn.com/2026/09/09/business/openai-millennium-problems-navier-stokes-hnk | https://terrytao.wordpress.com/2026/12/20/ai-and-the-infinite-beach-of-mathematics/ | https://defensesindepth.bio/mathocalypse-tracker | https://www.mindstudio.ai/blog/ai-solves-math-millennium-problems-2026 | https://teorth.github.io/tao-web/ai-views.html

---

### 4. [update] Claude Opus 5.6 Safeguards Block Mathematics, Security, and Genealogy Research at Scale 🌐

**New facts since prior:** A major cluster of high-engagement HN threads (Dec 22) documents Claude Opus 5.6 blocking legitimate research at unprecedented breadth: mathematics (number theory, algebraic geometry), security auditing (XSS on own site requiring "Defense Access"), genealogy, tokenizer work. Total engagement: ~8,500+ points across 6 threads.

**Assumption violated:** "Provider-layer restrictions target genuinely harmful outputs; broad research domains remain accessible."

**Evidence:**
- **"I can't give you that tokenizer"** (HN 2,701 pts, 733 comments) — Claude refusing tokenizer work
- **"Claude won't finish an XSS audit on my own website without 'Defense Access'"** (HN 1,452 pts) — introduces "Defense Access" as a new permission tier
- **Opus 5.6 and Sonnet 5.6 release** (HN 1,271 pts, 1,361 comments) — accompanied by new restrictions
- **"Opus 5.6 blocks any research in number theory and algebraic geometry"** (HN 678 pts) — Riemann Hypothesis and algebraic geometry queries refused
- **"I'm canceling my Anthropic Max subscription"** (HN 1,186 pts, 325 comments)
- **"Anthropic and Opus 5.6 safeguards block researching your own family tree"** (HN 776 pts)
- **Simon Willison:** "Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you" (HN 677 pts) | https://simonwillison.net
- **Context:** Anthropic also published Dec 22 that 51% of its own R&D now automated — the irony noted in HN discussion
- **Prior:** Fable 5 card limits, cryptanalysis restrictions (Dec 8), Zenn: "Fable 5 suspended 3 days after release by US gov directive"
- 🌐 https://simonwillison.net | https://comentr.com | https://claude.com/changelog

---

### 5. [update] World-Action Models: Search-Free Control + Train-From-Scratch Beats Multi-Billion Pretrained Backbones 🌐

**New facts since prior:** Two papers converge: **SwiftWAM** (arXiv:2612.29342, DAGroup-PKU, 33 HF↑) trains from scratch on compact visual features, reaches 78.7% RoboTwin 2.0 at 15-30 Hz on RTX 4090; **INTACT** (arXiv:2607.26056, Zhejiang/Tsinghua, 18 HF↑) achieves 95.61% search-free world model control with 300× latency reduction vs CEM. Prior: JiT-World, PAD-WAM, WorldAtlas fidelity-consistency tradeoff.

**Assumption violated:** "World-action models require (a) expensive online planning search at inference time, and (b) multi-billion parameter pretrained backbones."

**Evidence:**
- **SwiftWAM:** one rolling denoising step for near-term + far-horizon planning; language-blind inverse dynamics model reads only visual plan; 0.63B SwiftWAM-Async at 15-30 Hz on RTX 4090; 97.1% LIBERO-Para; 66.4% hidden-cue tasks (vs 21.0% baseline)
- **INTACT:** pairs each action with local transition + future goal in unified latent intent space; shared intent-to-action operator; 60% zero-shot real-robot without fine-tuning; 300× latency reduction
- **Companion paper:** AsyncRUA / Keep Moving Robot (arXiv:2612.35234, NUS, 37 HF↑) — speculative forecasting turns synchronous VLM loops into asynchronous continuous control
- 🌐 https://arxiv.org/abs/2612.29342 | https://arxiv.org/html/2612.29342v1 | https://arxiv.org/abs/2607.26056 | https://arxiv.org/abs/2612.35234 | https://paperswithcode.co/paper/2612.29342

---

### 6. [update] Block Diffusion LMs + Sequential Domain RL: Nemotron-Sigma / Cascade (NeurIPS 2026) 🌐

**New facts since prior:** NVIDIA open-sourced two models at NeurIPS 2026: **Nemotron-Labs-Sigma** (block diffusion — writes 16+ tokens per pass starting from noise, 40,000+ downloads in 2 weeks, strong on math/coding) and **Nemotron-Cascade** (NeurIPS Best Paper — 14B trained one domain at a time via sequential domain-ordered Cascade RL, beats 671B DeepSeek-R1-0528 teacher on coding). Prior: SC-dLLM (AR 7B → diffusion at 1/41 budget); JoDD (CRF on frozen backbone, 1.9× throughput); Mercury 3 1068 tok/s.

**Assumption violated (Sigma):** "LLMs must generate one token at a time; block-level generation requires complex distillation."
**Assumption violated (Cascade):** "Multi-domain reasoning training is best done simultaneously across all domains."

**Evidence:**
- **Sigma:** 8B open-sourced on HuggingFace; writes text segments starting from noise → diffusion-refined; 40K+ downloads in 2 weeks; speed gains on agentic coding and math reasoning
- **Cascade:** 14B; domains trained sequentially (Cascade RL); wins NeurIPS Best Paper; beats 671B teacher DeepSeek-R1-0528 on coding; "14B surpasses 671B"
- **JP note.com NeurIPS summary:** "Nemotron-Labs-Sigma generates 16+ tokens simultaneously via diffusion, replacing sequential decoding" | https://note.com/wayne_chang/n/n8df4c9bff54c
- 🌐 https://dev.to/ibrahim_moustafa_0b93eaa8/nvidia-opened-its-models-at-neurips-2026-what-you-can-use-5c6e | https://news.aibase.com/news/32753 | https://arxiv.org/pdf/2610.36466 | https://arxiv.org/pdf/2607.05722 | https://news.aibase.com/flash/383896060004004113

---

**Still true** (ongoing, no new evidence today):
- `inkling-continuous-streaming-ai`: Thinking Machines Inkling 975B/41B, encoder-free dMel, continuous-streaming (Dec 18)
- `pi1-action-native-robot-pretraining`: π1 action-native pretraining; 10.6× task horizon (Dec 18)
- `relic-y2k-temporal-restriction`: temporal restriction as epistemic tool (Dec 18)
- `directact-no-denoising-robot-action`: single forward pass matches 10-step flow matching (Dec 18)
- `deepseek-ced-engram-architecture`: CED 20+20 layers + Engram 196B n-gram hash (Dec 16)
- `delta-softmax-attention-selective-erasure`: thresholded cosine kernel; constant memory (Dec 16)
- `frostbite-ai-designed-cpu`: OpenAI Jalapeño 17.1× perf/watt (Dec 16)
- `typesafe-jev-system-one-models`: Gemini Decision 2; zero output tokens (Dec 16)
- `weight-space-programming-mit-csail`: Theta foundation model on 50K HF model weights (Dec 16)
- `muir-linear-attention-asymmetric-gating`: Mistral 5 Gated DeltaProduct in production (Dec 18)
- `evolution-strategies-llm-posttraining`: ES-at-Scale 60.5% vs 43.8% GRPO (Dec 12)
- `ktransformers-moe-cpu-finetune`: KT-FT 671B on 10GB VRAM (Dec 12)
- `qwen-svg-code-multimodal`: SVG/CSS/MDCT code for 9 cross-modal tasks (Dec 12)
- `dlp-subexponential-conditional`: Chrome distrusting P-256 Mar 2027 (Dec 12)
- `vidu-s3-streaming-video-generation`: 130B+ MoE DiT; block-causal streaming (Dec 8)
- `vega-4d-spatial-foundation-model`: Niantic Vega 500× faster 4D reconstruction (Dec 8)
- `loopfill-looped-transformer-decoding`: LoopMax 9.9× speedup; Zhipu $5B loop arch (Dec 8)
- `gpt6-astra-arc-agi3-saturation`: GPT-6.3 Astra video/3D benchmark saturation (Dec 16)
- `minions-distributed-apple-silicon-gpu`: ESPA 1.6T on 24GB GPU laptop (Dec 18)
- `levin-platonic-space-hypothesis`: Platonic attractor space for cells/organisms/AI (Dec 2)
- `cellgemma-llm-cellular-perturbation`: CellGemma 4.5B beats 32 specialized bio benchmarks (Dec 2)
- `qwenputer-compiled-cpu-in-weights`: DBOP programs undetectable on 5 benchmarks (Dec 4)
- `llm-self-weight-rewriting`: Self-WSP GSM8K 11.8%→62.2% (Nov 24)
- `motion-mamba-embodied-ssm`: Mamba SSM + diffusion on Unitree G1 (Nov 24)
- `dawin-continuous-time-neurons`: damped wave neurons; 2630× faster vs Mamba (Nov 27)
- `revflow-generation-reverse-encoding`: generation via reverse frozen encoder; 1.96 FID ImageNet (Nov 27)

---

## Cross-Source Patterns

**Pattern 1: JEPA as inflection point for the "LLM → AGI" assumption** 🌐🇨🇳
- **Platforms:** HF Papers trending (286 HF↑), CN media (NBD exclusive, Huxiu, Sohu, Tencent, Zhihu, 36kr), GitHub (tracking repo), academic community
- **Signal:** 360°-JEPA + Sun Junhan's viral claim create convergent pressure on the assumption that LLM-scale next-token prediction suffices for AGI. CN framing "AI技术路线被改写" (technical route being rewritten) is now the consensus framing across all major CN tech platforms, paralleling the JP NeurIPS 2026 article's "distribution and environment design" > "architecture competition" thesis.
- **Quote (CN):** "如果我们希望机器也能在物理世界中做事，仅靠'预测下一个token'是不够的" ("If we hope machines can do things in the physical world, predicting the next token alone is insufficient") — 360°-JEPA first author Zhang Jiao, NBD exclusive 🇨🇳 https://www.nbd.com.cn/articles/2026-12-22/4684930.html

**Pattern 2: AI self-improvement loop closes simultaneously at two levels** 🌐
- **Platforms:** Techmeme (top story), HN, FT (via Techmeme), HF Papers (Riemann-8K), arxiv (RSI papers)
- **Signal:** On the same day (Dec 22), Anthropic disclosed that 51% of its own R&D is now AI-led AND placed a formal speed limit on capabilities compute. Meanwhile Riemann-8K shows AI proofs feeding back into AI training data, closing a proof-improvement loop. RSI is now simultaneously an institutional governance problem AND a research methodology.
- **Quote:** "A majority of AI R&D work at Anthropic is now done by AI" — officechai.com | https://officechai.com/ai/a-majority-of-ai-rd-work-at-anthropic-is-now-done-by-ai

**Pattern 3: Block diffusion replaces sequential AR as the new generation paradigm across modalities** 🌐🇯🇵
- **Platforms:** HF Papers (Nemotron-Sigma, prior JoDD/SC-dLLM), NeurIPS 2026 (Best Paper framing), JP note.com NeurIPS summary
- **Signal:** Nemotron-Sigma (16+ tokens per pass, block diffusion, 40K+ downloads) + prior diffusion LM papers (SC-dLLM, JoDD, Mercury 3) form a consistent wave where block/parallel generation is replacing sequential AR. The JP NeurIPS summary specifically notes this as the core latency breakthrough of 2026. Sequential decoding assumption is structurally challenged.
- **Quote:** "Nemotron-Labs-Sigma generates 16+ tokens simultaneously via diffusion, replacing sequential decoding" — note.com NeurIPS 2026 summary 🇯🇵 https://note.com/wayne_chang/n/n8df4c9bff54c

---

## Per-Platform Tables

**Hacker News:** 🌐
| Points | Comments | Title | Paradigm angle | URL |
|--------|----------|-------|----------------|-----|
| 2701 | 733 | "I can't give you that tokenizer" | Provider-layer restrictions | claude.ai |
| 1452 | 444 | Claude won't finish XSS audit without "Defense Access" | Provider restrictions | comentr.com |
| 1271 | 1361 | Opus 5.6 and Sonnet 5.6 | Model release + safeguards | anthropic.com |
| 1186 | 325 | I'm canceling my Anthropic Max subscription | Provider restrictions | (self) |
| 1095 | 484 | Ask HN: Any way we could have additional non-AI frontpage? | Community frustration with AI saturation | (self) |
| 930 | 415 | Ask HN: Where did you move from Claude Code | Scope 1/2 | (self) |
| 856 | 161 | Kimi K3.2 Flash | Scope 4 (non-US models) | kimi.ai |
| 776 | 119 | Opus 5.6 blocks researching your own family tree | Provider restrictions | (self) |
| 678 | 140 | Opus 5.6 blocks number theory and algebraic geometry | Provider restrictions on math | twitter.com/littmath |
| 677 | 102 | Claude 5.6 Sonnet/Opus, provided Anthropic will let them work | Simon Willison's headline | simonwillison.net |
| 532 | 171 | Google Antigravity on Android and iOS | — | antigravity.google |
| 434 | 98 | Mistral Discovery: Frontier AI for scientists | Scope 4 | mistral.ai |
| 388 | 165 | Formal Methods Theater | Formal verification limits | buttondown.com/hillelwayne |
| 311 | 88 | Endometriosis: A Cancer-Like Phenomenon | Off-topic | intechopen.com |
| 256 | 187 | I am not afraid for the future of mathematics | AI math proof response | terrytao.wordpress.com |
| 248 | 168 | A protein-folding expert would like a word with mathematicians | AI math adjacent | quantamagazine.org |

**Hugging Face Papers (Daily Dec 22):** 🌐
| ↑ | Title | Paradigm angle | URL |
|----|-------|----------------|-----|
| 167 | Self-Managing Agent Teams Achieve Collective Intelligence | Scope 1 | https://huggingface.co/papers/2612.34628 |
| 37 | Keep Moving, Robot (AsyncRUA) | Speculative forecasting for async VLM robot control | https://huggingface.co/papers/2612.35234 |
| 33 | SwiftWAM: Rolling Multi-Horizon World-Action Models | Train from scratch; 78.7% RoboTwin; 15-30 Hz | https://huggingface.co/papers/2612.29342 |
| 13 | Riemann-8K | AI-proven theorem → training data feedback loop | https://huggingface.co/papers/2612.32252 |
| 12 | SyncStream: Implicit Two-View Video Streaming | 24× faster; no 3D reconstruction needed | https://huggingface.co/papers/2612.35477 |
| 9 | ActionMeshV2 | Identity/motion factorization for 3D animation | https://huggingface.co/papers/2612.29558 |

**Hugging Face Papers (Trending):** 🌐
| ↑ | Title | Paradigm angle | URL |
|----|-------|----------------|-----|
| 286 | 360°-JEPA: Latent Prediction Is All You Need | JEPA for panoramic geometry; LLM-to-AGI challenge | https://huggingface.co/papers/2612.22573 |
| 18 | INTACT: Isomorphic Intent-to-Action for Search-Free World Models | 300× latency reduction vs search | https://huggingface.co/papers/2607.26056 |

**GitHub Trending:** 🌐
| Repo | +Today | Total | Paradigm angle | URL |
|------|--------|-------|----------------|-----|
| NVIDIA/NOCA | +2,494 | 8,031 | Computer-use agent (Scope 1) | https://github.com/NVIDIA/NOCA |
| google/GNM | +2,300 | 8,017 | Parametric 3D human head model | https://github.com/google/GNM |

**Techmeme:** 🌐
| Story | Paradigm angle | URL |
|-------|----------------|-----|
| Anthropic "Speed Limit" on RSI | 14-day wait; Model 8; 98% reduction | Anthropic official |
| Anthropic Expects Meaningful RSI by Mid-2027 | Internal docs; summer 2027 | FT |
| AI Automation Crosses 50% at Anthropic | 51% Level 4; $23K/day median | https://www.anthropic.com/research/ai-changing-ai-research |

**Web:** 🌐/🇯🇵/🇨🇳
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | interestingengineering.com | https://interestingengineering.com/ai-robotics/anthropic-two-week-pause-model-self-improvement | Anthropic 14-day pause: 98% reduction |
| 🌐 | explainx.ai | https://explainx.ai/blog/anthropic-14-day-waiting-period-model-8-pilot | Model 8 details; 4 blocked categories |
| 🌐 | anthropic.com | https://www.anthropic.com/research/ai-changing-ai-research | 51% Level 4; $23K/day; 96.4% AI-authored code |
| 🌐 | officechai.com | https://officechai.com/ai/a-majority-of-ai-rd-work-at-anthropic-is-now-done-by-ai | "Majority of AI R&D now done by AI" |
| 🌐 | jepasolved.com | https://jepasolved.com/ | Tracking Sun Junhan's Dec 13 claim |
| 🌐 | jepasolved.com | https://jepasolved.com/junhan-sun-jepa-claim | "I've completely solved JEPA"; LeCun 👀 |
| 🌐 | github.com/hhxpoint/solved-jepa | https://github.com/hhxpoint/solved-jepa | Community tracking repo for "solved JEPA" |
| 🌐 | kenhuangus.substack.com | https://kenhuangus.substack.com/p/two-solved-jepa-claims-one-real-result | Two claims separated: Sun vs 360°-JEPA |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.22573 | 360°-JEPA: 2× polar semantic retention |
| 🌐 | arxiv.org | https://arxiv.org/abs/2607.26056 | INTACT: 95.61%; 300× latency reduction |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.29342 | SwiftWAM: trains from scratch; 15-30 Hz |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.35234 | AsyncRUA: speculative forecasting for robots |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.32252 | Riemann-8K: 39.34%→70.49% miniF2F |
| 🌐 | openai.com | https://openai.com/index/navier-stokes-solution/ | Navier-Stokes Millennium Problem (forced version) |
| 🌐 | qz.com | https://qz.com/openai-ai-navier-stokes-millennium-prize-math-090826 | Navier-Stokes: controversy + partial claim |
| 🌐 | terrytao.wordpress.com | https://terrytao.wordpress.com/2026/12/20/ai-and-the-infinite-beach-of-mathematics/ | "The beach of mathematics is infinite" |
| 🌐 | defensesindepth.bio | https://defensesindepth.bio/mathocalypse-tracker | Mathocalypse Tracker: live tracker |
| 🌐 | simonwillison.net | https://simonwillison.net | "provided Anthropic will let them work for you" |
| 🌐 | dev.to | https://dev.to/ibrahim_moustafa_0b93eaa8/nvidia-opened-its-models-at-neurips-2026-what-you-can-use-5c6e | Nemotron-Sigma + Cascade at NeurIPS |
| 🌐 | news.aibase.com | https://news.aibase.com/news/32753 | NeurIPS Best Paper: Cascade 14B > 671B teacher |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.35477 | SyncStream: 24× faster 2-view video |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.29558 | ActionMeshV2: identity/motion factorization |
| 🌐 | arxiv.org | https://arxiv.org/abs/2612.35428 | Intellect-4: 284B MoE model-harness co-training |
| 🌐 | michaelparekh.substack.com | https://michaelparekh.substack.com/p/ai-darios-pacing-20-a-speed-limit | Dario's Pacing 2.0: 60-90 day legal mandate call |
| 🇯🇵 | note.com | https://note.com/wayne_chang/n/n8df4c9bff54c | NeurIPS 2026 summary: Bitter Lesson Phase 2; Sigma block diffusion |
| 🇯🇵 | note.com | https://note.com/betaitohuman/n/ned09d12f5cd8 | Mamba architecture as 2026 standard |
| 🇯🇵 | note.com | https://note.com/tagtag/n/ndfda25f20f30 | Embodied AI: VLA → World Models transition |
| 🇯🇵 | alphaxiv.org | https://www.alphaxiv.org/ja/abs/2609.09630 | JEPA Policy: diffusion-free robot imitation learning |
| 🇨🇳 | nbd.com.cn | https://www.nbd.com.cn/articles/2026-12-22/4684930.html | 360°-JEPA exclusive: "token prediction alone insufficient" |
| 🇨🇳 | huxiu.com | https://www.huxiu.com/article/4913651.html | "LLMs took the wrong path" — Huxiu |
| 🇨🇳 | sohu.com | https://m.sohu.com/a/1116034060_122066679 | Reproductions before paper published |
| 🇨🇳 | news.qq.com | https://news.qq.com/rain/a/20261215A0AHW400 | "Another possible path toward intelligence" |
| 🇨🇳 | caifuhao.eastmoney.com | https://caifuhao.eastmoney.com/news/20261216135240555866650 | "Traditional LLM route could be overturned" |
| 🇨🇳 | zhuanlan.zhihu.com | https://zhuanlan.zhihu.com/p/2064735726558770429 | 2026: one pipeline → six architecture routes |
| 🇨🇳 | blog.csdn.net | https://blog.csdn.net/qq_39302722/article/details/171964894 | "Token prediction → physical world state prediction" |
| 🇨🇳 | juejin.cn | https://juejin.cn/post/7597905961663102982 | Hybrid Compute Architecture as de-facto standard |
| 🇨🇳 | pengjiyuan.github.io | https://pengjiyuan.github.io/articles/world-model-physical-ai-2026/ | World Models: key direction of 2026 paradigm shift |
| 🇨🇳 | news.aibase.com | https://news.aibase.com/zh/flash/1015141154272816751 | World models merging into LLM training |
| 🇨🇳 | thepaper.cn | https://www.thepaper.cn/newsDetail_forward_33436359 | "AI newcomers collectively bet on World Models" |

---

## Stats Block

```
├─ 🟠 Reddit: 0 (blocked)
├─ 🔵 X: 0 (not swept)
├─ 🔴 YouTube: 0 (not swept)
├─ 🟢 HN: ~60 stories (pp.1-2) │ ~16,000+ pts │ ~8,000+ comments
├─ 🟣 TikTok: 0
├─ 🩷 Instagram: 0
├─ 🦋 Bluesky: 0 (OK per SOURCE HEALTH, nothing surfaced)
├─ 📊 Polymarket: 0
├─ 🌐 Web: ~50 pages │ 🇯🇵 5 │ 🇨🇳 ~10
└─ 🗣️ Top voices: Sun Junhan (Zhejiang, "solved JEPA"), Zhang Jiao (360°-JEPA), Dario Amodei (Anthropic speed limit), Simon Willison, Terry Tao blog (Larios guest post)
```

---

## Out of Scope but Notable

- **Google GNM Head** (GitHub +2,300 stars today, HN 164 pts): open-source parametric 3D human head model — most accurate disentangled identity/expression/pose model; Scope 5-adjacent (enterprise AI); may matter for embodied AI as physical avatar substrate. https://github.com/google/GNM | https://google.github.io/GNM/

- **Intellect-4** (Prime Intellect, arXiv:2612.35428, 15 HF↑): 284B MoE post-trained with async RL; model-harness co-training ("recursive language model" that writes Python in persistent kernel, delegates to sub-agents, compacts context beyond window); first on 14 agentic benchmarks. Primarily Scope 1 (agent harnesses) but model-harness co-training is an interesting AI-building-AI signal. https://arxiv.org/abs/2612.35428 | https://huggingface.co/papers/2612.35428

- **CommonTraces** (commontraces.org, HN 914 pts): "Upload your agent logs to accelerate open-source LLM research" — community effort to aggregate agent execution traces for open-source training. Scope 2 (SDLC/AI factory) but touches AI-building-AI via data flywheel. https://commontraces.org

- **Kimi K3.2 Flash** (HN 856 pts, Dec 22): 43 on Intelligence Index; runs on Huawei Ascend 950DT + Alibaba T-Head Zhenwu M890; 1M token context; Scope 4 (non-US models). https://the-decoder.com/moonshots-kimi-k3-2-flash-matches-pro-in-benchmarks-but-burns-through-far-more-tokens/

- **SyncStream** (KAIST AI, arXiv:2612.35477, 12 HF↑): two-view synchronized video generation in 4 denoising steps per chunk; 24× faster; no 3D scene reconstruction during inference — could be a new thread if engagement grows. https://arxiv.org/abs/2612.35477

- **Mistral Discovery** (HN 434 pts): "Frontier AI in the hands of scientists" — AI for scientific discovery positioning. Scope 4 (non-US model) but the science-discovery framing is adjacent to AI-math progress. https://mistral.ai

---

## Data Gaps

- **DuckDuckGo HTML endpoints:** CAPTCHA challenge for all JP/CN queries (consistent Dec 2–22); JP/CN coverage via WebSearch + direct site fetches only
- **Reddit:** Blocked entirely; r/MachineLearning inaccessible
- **YouTube / TikTok / Instagram:** Not swept today
- **Bluesky:** No paradigm-watch signals surfaced today (bluesky=OK per SOURCE HEALTH)
- **36kr.com:** Volcano Engine security check blocked direct fetch of JEPA article
- **X/Twitter:** Not swept directly (some HN story titles reference tweets)
- **Papers With Code trending:** Redirects to HF Papers; not an independent source
- **Navier-Stokes claim**: Sept 8, 2026 announcement — this is not from today; included because Riemann-8K and Terry Tao blog (Dec 20) resurface it prominently today; date cited correctly as Sept 8 not Dec 22
- **Coverage estimate:** ~82% — HN, HF Papers (daily+trending), Techmeme, GitHub Trending, Web (global/JP/CN) covered well; Reddit, YouTube, TikTok, Instagram absent; some CN direct fetches blocked (36kr security gate)

---

## Key Quotes

> "如果我们希望机器也能在物理世界中做事，仅靠'预测下一个token'是不够的" ("If we hope machines can do things in the physical world, predicting the next token alone is insufficient") — 360°-JEPA first author Zhang Jiao, NBD exclusive 🇨🇳 ([nbd.com.cn](https://www.nbd.com.cn/articles/2026-12-22/4684930.html))

> "I've completely solved JEPA. A new multimodal era is coming." — Sun Junhan (Zhejiang University PhD), Dec 13 post on X; LeCun reacted with 👀 ([jepasolved.com](https://jepasolved.com/junhan-sun-jepa-claim)) 🌐

> "A majority of AI R&D work at Anthropic is now done by AI" — officechai.com summarizing Anthropic Dec 22 disclosure ([officechai.com](https://officechai.com/ai/a-majority-of-ai-rd-work-at-anthropic-is-now-done-by-ai)) 🌐

> "The robots are not foreign invaders: they emerged from under the rocks we turned over. The beach of mathematics is infinite, and its mysteries will always be there." — Adam Larios (guest post on Terence Tao's blog, Dec 20) ([terrytao.wordpress.com](https://terrytao.wordpress.com/2026/12/20/ai-and-the-infinite-beach-of-mathematics/)) 🌐

> "Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you" — Simon Willison headline on model release + safeguards ([simonwillison.net](https://simonwillison.net)) 🌐

> "Nemotron-Labs-Sigma generates 16+ tokens simultaneously via diffusion, replacing sequential decoding" — NeurIPS 2026 summary on note.com ([note.com/wayne_chang](https://note.com/wayne_chang/n/n8df4c9bff54c)) 🇯🇵

> "AI技術路線被改写？大語言モデルは無法通向AGI？" ("AI Technical Route Being Rewritten? Can LLMs Lead to AGI?") — NBD headline, Dec 22 🇨🇳 ([nbd.com.cn](https://www.nbd.com.cn/articles/2026-12-22/4684930.html))
