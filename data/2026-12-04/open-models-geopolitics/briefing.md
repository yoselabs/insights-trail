# Open-Source & Non-US Foundation Models — Daily Briefing
**Date:** 2026-12-04
**Query type:** GENERAL
**Sources:** Hacker News, Web (global), Web (Japan), Web (China), Polymarket, Bluesky (partial)

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 4 stories | ~941+557 pts, ~415+ comments | 🌐 Qwen4-35B-A3B 941pts/223c; MiniMax M4 557+pts |
| Bluesky | 2 profiles | — | 🌐 Low signal Dec 4; Techmeme profile found; no high-engagement posts captured |
| Polymarket | 1 market | $109K+ volume | 🌐 Chinese model ban odds |
| Web (global) | 48 pages | — | 🌐 via WebSearch; major outlets |
| Web (Japan) | 9 pages | — | 🇯🇵 Zenn (5), Qiita (4), GIGAZINE, PC Watch |
| Web (China) | 14 pages | — | 🇨🇳 Zhihu (6), CSDN (3), Juejin (1), Sohu/163/Thepaper (4) |

---

## Synthesized Findings

### 1. [new] Qwen4-35B-A3B: First Open-Weight Qwen4, Apache 2.0, Runs Locally 🌐 🇯🇵 🇨🇳

**Claim:** Alibaba released the first open-weight Qwen4 model (Qwen4-35B-A3B, Apache 2.0) on Dec 4, ending 18 days of API-only withholding after the Qwen4-Max flagship.
- **Architecture:** 35B total / ~3B active per token; 256 routed experts; Gated DeltaNet + Sparse Attention; n-gram embeddings (~20.5B extra); native 1M context; multimodal (text/image/video)
- **Benchmarks:** 61.8 on DeepSWE v1.1; 86.9 on GPQA; 51.7 on NL2Repo-Bench; Artificial Analysis Intelligence Index 25 (vs Mistral Large 4: 26, Qwen3.8-Flash-Next: 28); tops AA 40B–150B open-weight tier
- **Local:** Unsloth compressed → 24GB Mac; Ollama default 36-37GB; 84 tokens/sec on M5 MacBook Pro (Simon Willison)
- **Ecosystem:** Day-0 support in transformers, vLLM, SGLang, llama.cpp, MLX, Ollama
- **Qwen4-27B:** Transformers code merged Dec 3 (Anton Vlasjuk, Hugging Face); dense architecture (Gated DeltaNet + QSA, Multi-Token Prediction, hidden dim 5120); no weights released yet, no date
- **HN reaction:** 941 points, 223 comments — largest HN thread for any Chinese model Dec 4; @jakswa: "Its prose is so much better so far"
- **Chinese community:** Zhihu surge of posts; "community relief that first Qwen4 open weights finally arrived"; @zhuanlan: "Only 3B activated per inference; some capabilities approach 100B-class models"
- **Japanese coverage:** PC Watch, labmemo.com, GIGAZINE all covered Dec 4; Zenn article on Qwen4 variants (Nov 9) updated with "Qwen4-35B-A3B now released"

**URLs:** https://pandaily.com/qwen4-35b-a3b-open-weights | https://technode.com/2026/12/04/alibaba-opens-qwen4-35b-a3b-with-multimodal-input-and-million-token-context/ | https://aiweekly.co/alerts/alibaba-open-sources-qwen4-35b-a3b-with-1m-token-context | https://artificialanalysis.ai/models/qwen4-35b-a3b | https://pasqualepillitteri.it/en/news/38774/qwen4-lands-in-transformers-qwen4-27b | https://news.ycombinator.com/item?id=50755448

---

### 2. [new] MiniMax M4: 2.74T MoE Optimized for Domestic Chips; Weights Pending 🌐 🇯🇵 🇨🇳

**Claim:** MiniMax M4 (Dec 3) is the largest Chinese open-weight-announced model, notable for achieving 3× GB300 single-chip throughput on Huawei Ascend 950DT using only 13% of GB300 compute — a software-hardware co-design proof of concept.
- **Architecture:** 2.74T total / 66B active per token; 1M context; 631M ViT; MSA2 sparse attention (16-token blocks from 2K window, 4.48× prefill + 8× decode); MFlashKV (async SSD offload for KV cache)
- **Chip perf:** Ascend 950DT single-chip decoding: 1,589 tokens/sec; single-user: 100 tokens/sec = 3× Kimi K3.1 on Nvidia GB300 (despite 13% compute, 50% HBM)
- **Also on:** Alibaba T-Head Zhenwu M890 supernodes
- **Pricing:** $0.80 input / $3.10 output / $0.05 cached per 1M; reasoning always on
- **Self-reported benchmarks:** 27/30 best; FrontierCode-AA: 33.0; Razavi-Bench (chip design): 94.3; Finance Agent v2: 66.7; OSWorld v2.1: 80.0
- **Third-party:** Agent Arena Index #1 open-source (1,194 pts); $0.35/task median; +27 pts vs Hy4 #2
- **Weights:** "Within a few weeks" — pending internal + third-party safety review; nothing shipped Dec 4
- **Stock:** MiniMax HK: +19% Dec 3 close, +48% intraday Dec 4; Z.ai (GLM) stock +20%
- **Chinese reaction (Zhihu/Sohu/163):** "国产芯片突破" (domestic chip breakthrough) framing dominant; "去英伟达化" narrative; The Paper: "全面降低对单一芯片生态依赖" (fully reduces dependence on single chip ecosystem)
- **Japanese:** Zenn TakumiTOKUNAGA Dec 4 technical deep-dive; notes three open verification gaps
- **Global Times (state media):** "MiniMax unveils AI model for Chinese chips as domestic computing advances following DeepSeek"

> "Taking 3D and voxel demos with a grain of salt until people test it on real codebases" — developer community on vendor demos

**URLs:** https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come | https://winbuzzer.com/2026/12/04/minimax-m4-ai-huawei-chips-nvidia-text-output-per-chip-test-xcxwbn/ | https://www.marktechpost.com/2026/12/03/minimax-m4-open-weight-2-74t-moe-model/ | https://www.globaltimes.cn/page/202612/1375619.shtml | https://zhuanlan.zhihu.com/p/2111976051190649120 | https://zenn.dev/t_tokunaga/articles/2026-12-04-minimax-m4-technical-report | https://news.ycombinator.com/item?id=50747624

---

### 3. [update] Jensen Huang Senate Testimony: Chip Smuggling Admitted; Nvidia Stock -4% 🌐

**New fact since Nov 27:** Huang testified publicly Dec 3 and admitted on record that Nvidia chips were smuggled to China — reversing prior public denials. Commerce Secretary Lutnick to follow Dec 17.
- **Testimony:** Dec 3, Senate Banking Committee (~3.5 hours); Chairman Tim Scott; bipartisan hostile questioning
- **Huang admission:** "Regretfully, I do believe that computers are being smuggled with our chips in it." — first public acknowledgment
- **"Four pillars":** (1) all chip companies comply with export controls; (2) customers comply; (3) Fleet Intelligence location verification; (4) verification at customers' customers
- **Warren:** "You lied to the public, and you lied to your investors"
- **Trump donation:** Warren highlighted Nvidia's $25M contribution to Trump White House ballroom shortly before H200 China sales authorized
- **Dec 1:** Huang gave closed-door prepared testimony to House Intelligence + Foreign Affairs + China Committees
- **Stock:** NVDA ~-1% during hearing; -4% by Dec 4
- **Nvidia compliance overhaul (Nov 30):** Fleet Intelligence mandatory for all non-US neoclouds; >100K GPUs currently tracked; 3 new C-suite roles: CCO (reports to Board + CEO), CSO, VP Global Intelligence/National Security; background: Megaspeed (Singapore neocloud) under federal investigation
- **Follow-up:** Commerce Secretary Howard Lutnick to testify publicly Dec 17 before Senate Banking

**URLs:** https://www.cnbc.com/2026/12/03/nvidia-ceo-jensen-huang-testimony-live-updates.html | https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huang-blamed-supply-chain-leakages-for-chip-smuggling/ | https://www.inc.com/melissa-angell/jensen-huang-admits-nvidia-chips-were-smuggled-into-china-at-senate-hearing/91446586 | https://casrai.org/news/nvidia-overhauls-chip-export-control-compliance-fleet-intelligence-congress-2026 | https://shattered.io/nvidia-fleet-intelligence-100000-gpus-chip-smuggling-tracking-nov-30/ | https://finance.yahoo.com/technology/ai/articles/nvidia-stock-falls-jensen-huang-120706225.html

---

### 4. [update] NDAA Chip Bills: Tim Scott Clears All Three; Nvidia Stops Lobbying Against 🌐

**New fact since Nov 27:** Senate Banking Chairman Tim Scott signed off Dec 4 on bundling AI Overwatch + Chip Security + MATCH Acts into FY2027 NDAA; Nvidia ended active lobbying against; Bloomberg: "Congress moves closer."
- **AI Overwatch Act:** bars Nvidia + others from selling Blackwell-class processors to China/countries of concern for 18 months minimum
- **Chip Security Act:** mandates location tracking / inventory monitoring for exported AI chips; BIS alerts on diversion
- **MATCH Act:** pushes US allies to restrict semiconductor equipment sales to China (ASML lithography pressure)
- **Status:** "negotiators milestone" — still must pass both chambers + Presidential signature
- **Nvidia:** ended active lobbying; announced compliance overhaul Nov 30 as pre-hearing gesture

**URLs:** https://bloomberg.com/news/articles/2026-12-04/congress-moves-closer-to-adopting-tougher-china-ai-chip-curbs | https://explainx.ai/blog/tim-scott-clears-ai-overwatch-chip-security-match-acts-ndaa-december-2026 | https://aiweekly.co/alerts/scott-clears-ai-overwatch-chip-security-match-acts-for-ndaa | https://casrai.org/news/nvidia-stands-down-lobbying-us-ndaa-chip-export-restrictions-2026

---

### 5. [new] China Telecom Xing4.1-Preview: 285B on Fully Domestic Stack 🌐 🇨🇳

**Claim:** State-owned China Telecom's Xingchen AGI Lab trained a 285B MoE model entirely on 8,192 Huawei Ascend 910C chips using MindSpore — first SOE at this scale on a fully domestic stack with no Nvidia hardware.
- **Specs:** 285B total / ~17B active per token; 45 layers; 256 routed experts (8 selected + 1 shared); 1M context
- **Architecture:** borrows MLA + DeepSeek Sparse Attention from DS V3.2; "built around Ascend 910C rather than simply ported"
- **Stack:** MindSpore (domestic framework); Ascend 910C
- **Release:** GitHub Nov 23; BF16 weights on HuggingFace Nov 25; broad announcement Nov 30
- **Significance:** First state-owned telecom lab demonstrating frontier-scale pretraining on domestic compute independently; validates Chinese domestic AI hardware for training, not just inference

**URLs:** https://tech-quire.com/articles/china-telecom-xing4-preview-huawei-ascend-910c/ | https://alphasignal.ai/model/china-telecom-s-xing4-1-trains-a-285b-open-model-without-a-single-nvidia-chip | https://emergent.sh/news/xing4-1-preview-285b-open-model-trained | https://chipdispatch.com/articles/china-telecom-says-285b-xing-model-trained-on-8-192-huawei-chips

---

### 6. [update] DeepSeek DeepInfer Ascend: Production Open-Sourced; Earns 37% of Nvidia Per-Card Revenue 🌐 🇨🇳

**New fact since Nov 27:** Dec 1 DeepSeek released production-grade Ascend 950DT inference code (Apache 2.0) with live operating metrics — Ascend earns 37% of Nvidia's per-card-hour revenue at identical API pricing.
- **Release:** Dec 1; 259-file commit; Apache 2.0; deepseek-recipe Rust library with Python bindings
- **Cluster:** Ascend 950DT-PC16 UBL128; average input ~98K tokens
- **Metrics vs Nvidia SM100:**
  - TTFT: 277ms (Ascend) vs 205ms (Nvidia)
  - Output: 138 tokens/sec vs not itemized
  - Revenue: 117.9 CNY/card-hour ($17.60) vs 318.1 CNY ($47.50) = **37% of Nvidia**
  - Ascend requires 1.24 prefill cards per decode card vs Nvidia 1:1
  - Cache hit rate: 97.20%
- **Scale:** 155T tokens/day across multi-vendor accelerators in production
- **Chinese market reaction:** Huawei-concept stocks (华为概念股) rallied on Dec 1

**URLs:** https://casrai.org/news/deepseek-deepinfer-huawei-ascend-950dt-inference-code-2026 | https://www.huaweicentral.com/deepseek-reveals-huawei-ascend-earns-37-of-nvidia-ai-chip-revenue-per-hour/ | https://news.aibase.com/news/603652631433735017 | https://www.caixinglobal.com/2026-12-02/deepseek-opens-a-way-to-run-its-ai-models-on-huawei-chips-102510945.html

---

### 7. [update] GLM-5.4 Available on Mistral EU Cloud Day-Zero; API Live 🌐

**New fact since Nov 27:** GLM-5.4 (Loop Transformer, released Nov 23) went live on Mistral EU cloud Dec 2 at "day zero" — first Chinese top-tier model available on European sovereign endpoints on release day.
- **Mistral Cloud:** Dec 2; endpoint `zai-glm-5-4`; EU regional only; $1.40 input / $0.26 cached / $4.40 output per 1M (unchanged from GLM-5.3)
- **Z.ai API:** $1.40/$4.40; Coding Plan Nov 23; public API Dec 2; 1M context, 128K output, image input
- **Architecture:** 28 GLM-5 layers run × 2 iterations with per-token gates; hybrid KV cache (global sharing + sliding window); reuses first-pass sparse attention indices
- **Open weights:** Still under Z.ai "safety hardening"; no HF weights published Dec 4; GLM-5.3 still newest on HF

**URLs:** https://inite.ai/en/news/mistral-cloud-adds-z-ai-s-glm-5-4-with-1m-token-context | https://syncai.news/article/glm-5-4-is-now-available-on-mistral-cloud-on-day-zero-acaf4f | https://theindependentai.com/news/2026-12-03/glm-5-4-loop-transformer-mistral | https://cellcog.ai/blog/glm-5-4/

---

### 8. [update] China Domestic Chip Pivot: MiniMax M4 Shows 3× GB300 Throughput; Production-Scale Validation 🌐 🇨🇳

**New fact since Nov 27:** Three independent events Dec 1-4 confirm Chinese frontier labs are running production AI on domestic chips at competitive cost: DeepSeek (inference), MiniMax (throughput efficiency), China Telecom (pretraining).
- **MiniMax M4:** 1,589 T/s per 950DT chip = 3× GB300 at 13% compute (MSA2 + MFlashKV innovation)
- **DeepSeek DeepInfer:** 155T tokens/day production on Ascend; earns 37% of Nvidia per-card revenue
- **Xing4.1:** 285B training on 8,192 × 910C fully domestic; MindSpore
- **Huawei production:** 300K chips 2025 → 600K 2026; total 1.6M across all models; triopoly (Ascend + Cambricon + Moore Threads) taking shape
- **China government:** approved AI hardware supplier list excludes Nvidia
- **Huawei CloudRobo:** open-source robot world model on Ascend; Dec 2026 partnerships

**URLs:** https://www.ainchina.com/blog/huawei-ascend-12-billion-ai-chip-surge-global-bifurcation-2026/ | https://presenc.ai/research/chinese-ai-chips-landscape-2026 | https://emergent.sh/news/huawei-open-sources-ascend-robot-model

---

**Still true** (ongoing from prior briefing, no new facts this week):
- **bis-remote-access-rule-nov15** (thread): BIS IFR in force since Nov 19; 90-day grace ongoing; comments due Jan 19 2027
- **qwen4-apsara-announcement** / **qwen3-8-max-open-weights-pending**: Qwen4-Max API-only flag ($1.50/$4.50) unchanged; Qwen4-27B still pending weights (now updated above)
- **unemployment-labs-blackwell-fingerprint**: 6 Chinese models with Blackwell GPU fingerprints; no new reporting
- **meituan-longcat-mit-weights**: LongCat-2.5 (MIT, 1.6T/48B, 50K Ascend 910C) unchanged
- **deepseek-api-expansion-nov13**: Web search $0.75/1K + voice on deepseek-flash; unchanged
- **glm-6-full-self-training-announced**: GLM-6.0 roadmap unretracted; GLM-5.4 Loop Transformer now on API
- **moonshot-ipo-arrcayman-restructured**: HKEX Q1 2027 target; $50B val; ARR $1B→$2B by Dec; investor lawsuit settlement talks ongoing
- **huawei-960dt-ahead-of-schedule**: 960DT Q1 2027 on track; 2 PFLOPS FP8, 288GB HBM; no new slip
- **baidu-ernie-55-flash-base**: No new updates
- **mistral-large4-le-chonk**: Large 4 unchanged; Crashtral (1.5B physics model Dec 3) is out-of-topic scope
- **deepseek-v4-pro-retirement-reversed**: V4-Pro-0813 retired Nov 19; V4.1 Pro still not released Dec 4
- **china-mofcom-ai-export-controls-draft-oct16**: Comment closed Nov 15; final catalogue still not published Dec 4
- **polymarket-us-chinese-model-ban**: ~8% Yes (↓ from 10% Nov 27); $109K+ volume; market resolves Dec 31
- **kimi-k31-official-teaser**: BenchLM #2/69.7 (Dec 3); Agent Arena #22/71.7
- **benchlm-oct16-rankings-step5-ling**: Dec 3 rankings: DS V4.1 Flash #1/70.3; Kimi K3.1 Pro #2/69.7; Hy4 #3/68.1; 91 models
- **tencent-hy4-open-source-release**: Hy4 BenchLM #3/68.1 unchanged
- **chinese-models-global-share-30pct**: Chinese models 80%+ OpenRouter; ~95% OpenCode (Register Dec 4); open-weight frontier ~6-7 months behind closed models per Epoch AI; Raschka: Kimi K3.1 Pro matched Fable 5.1 in 93 days
- **deepseek-v41-pro-2t-leak**: Still unreleased Dec 4; no repo/model card/pricing
- **deepseek-v4-1-flash-release**: BenchLM #1/70.3; 155T tokens/day production (DeepInfer disclosure)
- **huawei-ascend-ecosystem-inflection**: Ascend production 600K 2026; MiniMax M4 3× GB300 throughput; Xing4.1 training confirmation
- **jp-deepseek-japanese-cultural-benchmark**: Japanese security risk survey updated Nov 8 (Qiita); pragmatic hybrid usage growing
- **nvidia-51pct-non-chinese-customer-rule**: Fleet Intelligence now codified as formal compliance mandate
- **trump-diffusion-rule-remote-compute**: BIS IFR unchanged; Lutnick Dec 17 public hearing upcoming
- **xi-brics-ai-open-source-zone**: WAICO / BRICS framing unchanged; ongoing
- **openeurollm-european-sovereign**: GLM-5.4 on Mistral EU cloud = closest to European sovereign Chinese model access
- **deepseek-zhipu-self-chip-development**: DeepInfer Ascend open-sourced Dec 1; confirms full dual-stack production
- **mistral-samsung-series-d-third-axis**: Unchanged; GLM-5.4 on Mistral Cloud day-zero is new cooperation data point
- **double-curtain-us-china-export-controls**: Now 8-layer: DHS ban + MOFCOM No.48 (pending) + BIS IFR + Nvidia 51% + Fleet Intelligence mandate + NDAA bills advancing (Tim Scott Dec 4) + Huang testimony + Schumer demands; Apache 2.0 weights remain outside all regimes

---

## Cross-Source Patterns

**Pattern 1: Chinese domestic compute goes production in a week**
- Three events Dec 1-4: DeepSeek DeepInfer Ascend open-sourced (Dec 1), MiniMax M4 built for 950DT (Dec 3), China Telecom Xing4.1 on Ascend 910C (Nov 23/30)
- Platforms: Zhihu, CSDN, Sohu/163, Global Times, VentureBeat, Caixin Global, Register
- Quote: "MiniMax M4 on Ascend 950DT's single-chip decoding throughput reaches 1,589 tokens/second, 3 times higher than Kimi K3.1 deployed on NVIDIA GB300, while the 950DT's HBM capacity and computing power are only 50% and 13% respectively of the GB300." (Zhihu/MiniMax technical report)

**Pattern 2: Open-weight promised, not shipped — again**
- MiniMax M4: "open-weight" in headline; weights pending safety review "within weeks"
- GLM-5.4: Loop Transformer available on API + Mistral; weights "under review"
- Qwen4-27B: in Transformers code; weights not released
- Only exception: Qwen4-35B-A3B (Apache 2.0 shipped Dec 4)
- Platforms: HN, DEV Community, multiple English outlets
- Quote: "Qwen 4 Is Downloadable, MiniMax M4 Is a Promise" — DEV Community headline (https://dev.to/ibrahim_moustafa_0b93eaa8/qwen-4-is-downloadable-minimax-m4-is-a-promise-hc0)

**Pattern 3: US export control enforcement escalation — hardware track**
- Jensen Huang chip smuggling admission (Dec 3) + NDAA Tim Scott sign-off (Dec 4) + Commerce Sec Lutnick Dec 17 hearing = three days of back-to-back escalation
- Platforms: CNBC, NPR, Al Jazeera, Washington Post, Bloomberg, TechCrunch
- Nvidia compliance overhaul + ending NDAA lobbying = company capitulating to legislative momentum

**Pattern 4: Chinese open-source as sovereignty strategy (reinforced)**
- Qwen4-35B-A3B Apache 2.0 + DeepSeek Ascend open-source + Xing4.1 BF16 weights: all public Apache/open
- Register Dec 4: "Open Weights Are Now Statecraft"; CSIS: "China's Open-Weight Challenge to U.S. AI Leadership"
- Chinese models 80%+ OpenRouter, ~95% OpenCode; gap to closed frontier ~6 months (unchanged per Raschka)

---

## Per-Platform Tables

**Hacker News:** 🌐
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| (HF post) | Qwen4-35B-A3B | 941 | 223 | @simonw: "Running it on M5 MacBook Pro...going at about 84 tokens/second" | https://news.ycombinator.com/item?id=50755448 |
| (MiniMax post) | MiniMax-M4, an open-weight, natively multimodal MoE model | 557+ | 192 | @throwa356262: "None of these findings affect standardized or production cryptography" | https://news.ycombinator.com/item?id=50747624 |
| (comment) | Artificial Analysis benchmarks for Qwen4 | — | — | @vopi: "Scores 25 on AA Index v5.0.2 (Mistral Large 4 scores 26!)" | https://news.ycombinator.com/item?id=50755735 |
| (comment) | MiniMax M4 technical report | — | — | @gmerc (Qwen4): "RTX-6000 MaxQ 96GB — 1M context, 438 t/s" | https://news.ycombinator.com/item?id=50755448 |

**Polymarket:** 🌐
| Market Title | Odds | Volume | URL |
|-------------|------|--------|-----|
| US Government removes public access to a major Chinese AI model in 2026 | Yes ~8% | $109K+ | https://polymarket.com/event/us-government-removes-public-access-to-a-major-chinese-ai-model-in-2026-20260703203328223 |

**Web (global):** 🌐
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | VentureBeat | https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come | MiniMax M4 full launch details |
| 🌐 | TechNode | https://technode.com/2026/12/04/alibaba-opens-qwen4-35b-a3b-with-multimodal-input-and-million-token-context/ | Qwen4-35B-A3B specs |
| 🌐 | CNBC | https://www.cnbc.com/2026/12/03/nvidia-ceo-jensen-huang-testimony-live-updates.html | Senate testimony live |
| 🌐 | Bloomberg | https://bloomberg.com/news/articles/2026-12-04/congress-moves-closer-to-adopting-tougher-china-ai-chip-curbs | NDAA progress |
| 🌐 | The Register | https://www.theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471 | Raschka analysis; gap 3-6 months |
| 🌐 | CASRAI | https://casrai.org/news/nvidia-overhauls-chip-export-control-compliance-fleet-intelligence-congress-2026 | Nvidia compliance overhaul Nov 30 |
| 🌐 | CASRAI | https://casrai.org/news/deepseek-deepinfer-huawei-ascend-950dt-inference-code-2026 | DeepInfer Ascend open-source |
| 🌐 | Huawei Central | https://www.huaweicentral.com/deepseek-reveals-huawei-ascend-earns-37-of-nvidia-ai-chip-revenue-per-hour/ | 37% revenue figure |
| 🌐 | Caixin | https://www.caixinglobal.com/2026-12-02/deepseek-opens-a-way-to-run-its-ai-models-on-huawei-chips-102510945.html | DeepSeek Ascend |
| 🌐 | AlphaSignal | https://alphasignal.ai/model/china-telecom-s-xing4-1-trains-a-285b-open-model-without-a-single-nvidia-chip | Xing4.1 key framing |
| 🌐 | AI Weekly | https://aiweekly.co/alerts/scott-clears-ai-overwatch-chip-security-match-acts-for-ndaa | NDAA Tim Scott |
| 🌐 | Winbuzzer | https://winbuzzer.com/2026/12/04/minimax-m4-ai-huawei-chips-nvidia-text-output-per-chip-test-xcxwbn/ | M4 Ascend vs GB300 test |
| 🌐 | thearcofpower | https://thearcofpower.com/blog/open-weights-statecraft-us-china | Open weights as statecraft |
| 🌐 | CSIS | https://www.csis.org/analysis/chinas-open-weight-challenge-us-ai-leadership | CSIS analysis |
| 🌐 | AI China | https://www.ainchina.com/blog/huawei-ascend-12-billion-ai-chip-surge-global-bifurcation-2026/ | Silicon Curtain bifurcation |

**Web (Japan):** 🇯🇵
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🇯🇵 | Zenn | https://zenn.dev/t_tokunaga/articles/2026-12-04-minimax-m4-technical-report | MiniMax M4 deep-dive Dec 4 |
| 🇯🇵 | Zenn | https://zenn.dev/puchifan/articles/c60ec0d8d36c14 | Qwen4 variants analysis (pre-release) |
| 🇯🇵 | Zenn | https://zenn.dev/akari1106/articles/3a050fde72159d | Local LLM guide; Chinese models assessment |
| 🇯🇵 | Zenn | https://zenn.dev/helloworld/articles/074671b77f030c | Dev switched from Qwen to Gemma 4 (trust concerns) |
| 🇯🇵 | Zenn | https://zenn.dev/gemcook/articles/98898f757ff5f8 | Qwen4-Max cost reduction analysis |
| 🇯🇵 | Qiita | https://qiita.com/n_hiraoka/items/9ce3d2b6b21101b015f6 | Security risk survey of Chinese open-weight models (Oct 10) |
| 🇯🇵 | Qiita | https://qiita.com/A7_data/items/944ff4b1e344ddb9ef78 | Japanese dev testing Chinese API as Claude Code backend |
| 🇯🇵 | GIGAZINE | https://gigazine.net/gsc_news/en/20261204-qwen4-35b-a3b | Qwen4-35B-A3B English coverage |
| 🇯🇵 | PC Watch | https://pc.watch.impress.co.jp/docs/news/2161928.html | Qwen4-35B-A3B Japanese coverage |

**Web (China):** 🇨🇳
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🇨🇳 | Zhihu | https://zhuanlan.zhihu.com/p/2111976051190649120 | MiniMax M4 on Ascend hands-on |
| 🇨🇳 | Zhihu | https://zhuanlan.zhihu.com/p/2111862638477063708 | MiniMax stock +20% pre-release reaction |
| 🇨🇳 | Zhihu | https://zhuanlan.zhihu.com/p/2112132896379114757 | Qwen4-35B-A3B Chinese community reception |
| 🇨🇳 | Zhihu | https://zhuanlan.zhihu.com/p/2112127158659424963 | "New king MiniMax M4; who says Chinese models are falling behind?" |
| 🇨🇳 | Zhihu | https://zhuanlan.zhihu.com/p/670574382 | Daily model roundup Dec 4 |
| 🇨🇳 | CSDN | https://hwcomputing.csdn.net/6b120f53e5f4ca4eff95f09c.html | MiniMax M4 KV cache + SSD technical |
| 🇨🇳 | CSDN | https://blog.csdn.net/aidoudoulong/article/details/171847889 | M4 vs V4.1 Flash comparison |
| 🇨🇳 | CSDN | https://blog.csdn.net/csdnnews/article/details/171867057 | MiniMax M4 on Baidu Token Exchange day-zero |
| 🇨🇳 | Juejin | https://juejin.cn/post/7714979094501130275 | M4 vs V4.1 Flash selection guide |
| 🇨🇳 | Sohu | https://www.sohu.com/a/1110029437_553580 | "Breaking! MiniMax M4 online; first Ascend 950DT use" |
| 🇨🇳 | 163/Netease | https://www.163.com/dy/article/LDA3ASNT0511CPVM.html | Ascend 950DT 1,589 T/s vs GB300 |
| 🇨🇳 | The Paper | https://www.thepaper.cn/newsDetail_forward_34621963 | +44% intraday; "reduces single-chip ecosystem dependence" |
| 🇨🇳 | BigGo Finance | https://finance.biggo.com/news/c262d18f-c77d-430c-9a2e-0563a6a80310 | DeepSeek Ascend open-source; Huawei concept stocks rally |
| 🇨🇳 | Global Times | https://www.globaltimes.cn/page/202612/1375619.shtml | State media: MiniMax M4 as domestic chip advance |

---

## Stats Block

```
├─ 🟠 Reddit: 0 (inaccessible to crawler)
├─ 🔵 X: 0 (excluded)
├─ 🔴 YouTube: 0 (not covered)
├─ 🟢 HN: 4 stories │ ~1,498+ pts │ ~415+ comments
├─ 🟣 TikTok: 0
├─ 🩷 Instagram: 0
├─ 🦋 Bluesky: 2 profiles observed │ 0 on-topic posts captured
├─ 📊 Polymarket: 1 market │ $109K+ volume
├─ 🌐 Web: 48 pages │ 🇯🇵 9 │ 🇨🇳 14
└─ 🗣️ Top voices: @simonw (HN), @vopi (HN), @gmerc (HN) │ Techmeme (Bluesky, low signal) │ Zenn:t_tokunaga, Qiita:n_hiraoka
```

---

## Out of Scope but Notable

- **Mistral Crashtral (Dec 3):** 1.5B physics foundation model trained on 40,000 vehicle crash simulations; millimeter-level crash trajectory prediction; open weights Jan 2027 — Mistral's first non-language foundation model; worth watching as physics AI vertical https://que.com/mistrals-crashtral-teaches-machine-learning-the-physics-of-a-car-crash-in-seconds-not-hours/ | https://syncai.news/article/mistral-ai-releases-crashtral-a-1-5b-crash-simulation-foundation-model-353862
- **Huawei CloudRobo (Dec 2026):** Huawei open-sourced a robot world model trained on Ascend; Dec partnerships onboarding — first Huawei robotics open-source entry; embodied AI pivot from chip maker https://emergent.sh/news/huawei-open-sources-ascend-robot-model

---

## Data Gaps

- **Reddit:** Inaccessible to this agent's crawler (HTTP 400 domain block); no community discussion captured
- **X/Twitter:** Excluded per instructions; likely high signal on model releases
- **YouTube:** Not covered; model launch video content missed
- **TikTok / Instagram:** Not covered
- **Bluesky:** Technically accessible but no high-engagement on-topic posts identified Dec 4; Techmeme profile found but specific posts not extracted
- **DuckDuckGo HTML endpoint:** CAPTCHA challenge on both JP and CN queries; fell back to WebSearch with native-language terms
- **Zhihu direct fetch:** HTTP 403; content extracted from search aggregation
- **DeepSeek V4.1 Pro:** Not released Dec 4; no coverage to report
- **Last30days skill:** Unavailable in this run; Reddit, X, YouTube, TikTok, Instagram, Bluesky platform-specific scrapers not available; HN and Polymarket manually searched
- **Approximate coverage:** ~72% (strong on web/HN/CN/JP; weak on social media platforms)

---

## Key Quotes

> "Regretfully, I do believe that computers are being smuggled with our chips in it." — Jensen Huang, Senate Banking Committee, Dec 3 2026 ([CNBC](https://www.cnbc.com/2026/12/03/nvidia-ceo-jensen-huang-testimony-live-updates.html))

> "You lied to the public, and you lied to your investors." — Sen. Elizabeth Warren to Jensen Huang, Dec 3 2026 ([Washington Post](https://www.washingtonpost.com/technology/2026/12/03/jensen-huang-hearing-live-updates-nvidia-ceo-testify-before-senate-committee/))

> "Taking 3D and voxel demos with a grain of salt until people test it on real codebases." — HN community on MiniMax M4 vendor demos ([HN](https://news.ycombinator.com/item?id=50747624))

> "Qwen 4 Is Downloadable, MiniMax M4 Is a Promise" — DEV Community headline, Dec 4 2026 ([DEV](https://dev.to/ibrahim_moustafa_0b93eaa8/qwen-4-is-downloadable-minimax-m4-is-a-promise-hc0))

> "On OpenCode, the dominant coding agent, the figure [Chinese model share] approaches 95%." — The Register, Dec 4 2026 ([Register](https://www.theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471))

> "Chinese AI will inevitably arrive." (中国のAIは必ず来る) — Qiita developer, testing MiniMax as Claude Code backend ([Qiita](https://qiita.com/A7_data/items/944ff4b1e344ddb9ef78))

> "MiniMax M4 fully reduces dependence on a single chip ecosystem." (充分降低对单一芯片生态依赖) — The Paper (澎湃新闻), Dec 4 2026 ([Thepaper](https://www.thepaper.cn/newsDetail_forward_34621963))

> "The gap always fluctuates a bit due to release cycles, but on average, I'd say it stayed more or less the same over the course of the year." — Sebastian Raschka on Chinese open-weight vs closed-weight gap ([Register](https://www.theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471))
