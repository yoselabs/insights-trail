# Open-Source & Non-US Foundation Models — Daily Briefing
**Date:** 2026-12-08
**Query type:** GENERAL
**Sources:** Hacker News, Polymarket, Web (global), Web (Japan), Web (China), Bluesky (checked, no high-signal posts)

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 2 threads | ~1026 pts/247c (Qwen4); ~557+ pts (MiniMax) | 🌐 Both from Dec 4 |
| Polymarket | 1 market | $109K+ volume | 🌐 Chinese model ban |
| Web (global) | 55+ pages | — | 🌐 via WebSearch, major outlets |
| Web (Japan) | 14 pages | — | 🇯🇵 Qiita (8), Zenn (7), synon.co.jp, AIBase/ja, zaikei.co.jp |
| Web (China) | 18 pages | — | 🇨🇳 Zhihu (5), Juejin (8), CSDN (4), Sina/36kr/Guancha/Sohu |

---

## Synthesized Findings

### 1. [new] DeepSeek Safety Tiered Policy: L1/L2/L3 Framework Published Dec 3, Pulled Dec 4–5 🌐 🇯🇵 🇨🇳

**Claim:** DeepSeek published its first written framework for restricting open-weight releases of frontier models (Dec 3), then silently removed it within ~26 hours; no explanation given, policy page returns HTTP 403.
- **Framework:** 4 risk domains (cyber-offense, chem/bio, harmful manipulation, loss of control); 3 tiers per domain:
  - **L1:** below strongest open-weight model → weights may be released
  - **L2:** at/above best open-weight, below frontier → 7-member ethics committee approval required
  - **L3:** at/above frontier → open-weight release BLOCKED unless red-line analysis produces documented margin of safety
- **Testing:** all candidates evaluated with service-layer protections disabled (content filters don't travel with released weights)
- **Committee:** 7+ members (mgmt, safety, legal, policy, model, product, ops); external experts may be invited
- **Policy stated:** "We remain committed to the open-weight approach"
- **Removal timeline:** Wayback capture Dec 3 ~12:30 UTC shows policy live; Dec 4 ~14:36 UTC — gone; PDF returns 403 by Dec 6
- **Unconfirmed:** legal employee used AI to draft for EU regulatory compliance without authorization (no official response)
- **Chinese reaction (36kr, QQ News, Juejin):** "改写规则，不是所有模型都能开源" ("Rewrites rules: not all models can be open-sourced"); Juejin analysis: "what wasn't written in the summary" = L3 models may never be open-sourced
- **Japanese reaction (zaikei.co.jp, AIBase/ja):** "AIのオープンウェイト公開に3段階の審査" (3-stage review for open-weight publishing); "理由は説明なし" (no explanation given for removal) — framed as transparency concern
- **Significance:** First formal gating mechanism by a Chinese open-weight lab; potentially signals V5 and future flagships may stay closed

**URLs:** https://casrai.org/news/deepseek-systemic-risk-policy-open-weight-release-limits-2026 | https://shattered.io/deepseek-four-risk-areas-mit-weights-open-weight-policy-dec-6/ | https://fourweekmba.com/ai-deepseek-pulls-its-new-ai-risk-policy-from-its-website/ | https://insertfuture.com/en/article/deepseek-limits-open-source-releases-safety | https://thenextweb.com/news/deepseek-open-weights-safety-policy-frontier-models | https://news.sulat.com/2026/12/08/deepseek-safety-policy/ | https://aiweekly.co/alerts/deepseek-sets-three-tier-gate-on-frontier-open-weight-releases | https://36kr.com/p/4097103784330247 | https://juejin.cn/post/7714906316323176491 | https://www.zaikei.co.jp/article/20261206/880770.html | https://news.aibase.com/zh/news/78975679618894867 | https://dev.to/976905690/deepseek-publishes-a-systemic-risk-policy-that-puts-open-weights-behind-a-committee-h46

---

### 2. [new] Mistral Vibe + Medium 3.5: European Coding Agent Launches Dec 5 🌐

**Claim:** Mistral rebuilt Le Chat as "Vibe" on December 5, merging chatbot and coding agent into one product; backed by Mistral Medium 3.5 (128B, 77.6% SWE-bench Verified), targeting "chonky codebases" and async overnight agents.
- **Product scope:** Terminal CLI (Apache 2.0), VS Code, JetBrains, Zed (Agent Client Protocol), desktop app, web sessions, Slack
- **Async agents:** write code, run tests, open pull requests while teams are offline
- **Model:** Mistral Medium 3.5 — 128B dense, 256K context, 77.6% SWE-bench Verified; $1.50/$7.50 per 1M tokens
- **Pricing:** Vibe Pro $14.99/mo; Team $24.99/user
- **Competition:** Direct challenge to Claude Code, Codex CLI, Cursor
- **Significance:** Mistral is the principal European frontier-open-weight lab; Vibe expands from model provider to developer platform

**URLs:** https://mistral.ai/news/vibe-remote-agents-mistral-medium-3-5/ | https://newzino.com/story/mistral-launches-vibe-coding-agent | https://technewsreel.com/software-and-development/mistral-ai-rebrands-le-chat-as-vibe-to-target-complex-coding-workflows | https://emergent.sh/news/mistral-vibe-coding-agent-targets-large | https://www.marktechpost.com/2026/05/02/mistral-ai-launches-remote-agents-in-vibe-and-mistral-medium-3-5-with-77-6-swe-bench-verified-score/

---

### 3. [update] Qwen4-35B-A3B Ecosystem Grows; Qwen4-27B Misses Expected Window 🌐 🇯🇵

**New facts since Dec 4:** HN thread reached 1026 pts/247c (up from 941/223); model entered BenchLM at #24; Qwen4-27B did NOT release in its expected Dec 6–10 window — still no weights Dec 8.
- **BenchLM #24:** new entry; Artificial Analysis score 25 (Mistral Large 4 scores 26)
- **JP community:** 8 Qiita articles + Zenn scrap within 4 days; focus on 16GB GPU deployment, cost comparison vs Claude
  - *Quote:* "56.8Bパラメータの内訳" (Qiita/redrouter) — detailed config.json analysis of 56.8B total vs 3B active architecture
  - Uncensored fork already listed on bf16.ai at $0.058/M (Qiita/bf16ai)
- **Developer split (HN):** @ksimukka (4 days using for coding, happy); @bernds74 (misread loops, hallucinated non-determinism); Simon Willison: 84 tokens/sec on M5 MacBook Pro
- **Qwen4-27B status:** No HuggingFace repo; model card says "Qwen4 open series now on its way"; dense architecture (not MoE); no date given
- **Two-tier strategy confirmed:** Qwen4-Max API-only flagship ($1.50/$4.50) + Qwen4-35B-A3B open (Apache 2.0) = ecosystem seeding via open model, monetize frontier via API

**URLs:** https://news.ycombinator.com/item?id=50755448 | https://trendoday.com/hacker-news/story/50755448-qwen4-35b-a3b | https://benchlm.ai/best/open-source | https://qiita.com/redrouter/items/7883e94c31fe3835734a | https://qiita.com/ykmori/items/53513e14b61c1d5bb936 | https://qiita.com/yoxi957/items/59215c8202164926aac6 | https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026 | https://dev.to/shaktitiwari/qwen4-in-2026-a-closed-flagship-an-open-35b-and-the-ecosystem-that-actually-matters-2kgl

---

### 4. [update] MiniMax M4: Open Weights Still Not Shipped 5 Days After Announcement 🌐 🇯🇵 🇨🇳

**New fact since Dec 4:** Still no weights Dec 8 (day 5 since "within a few weeks" promise); no model card, no HuggingFace repo, no license.
- **Tom's Hardware Dec 8:** "reportedly matches Nvidia GB300 speeds" — adds "reportedly" caveat; third-party independent verification still absent
- **Dataconomy Dec 8:** confirms performance claims unverified as of Dec 8
- **Chinese reaction:** 5+ CSDN/Juejin deep-dives on MSA2 architecture; "国产芯片用明白了" (domestic chips properly utilized) sentiment; "去英伟达化" framing dominant in state-adjacent media
- **JP reaction:** Zenn/t_tokunaga technical deep-dive Dec 4 notes "three open verification gaps"
- **Pattern:** "open-weight promised, not shipped" — now confirmed for 5+ days (MiniMax M4), 6+ days (GLM-5.4), 4+ days (Qwen4-27B)

**URLs:** https://ustechautomations.com/resources/blog/minimax-m4-open-weights-release-date-and-license | https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits | https://dataconomy.com/2026/12/08/minimax-claims-m4-matches-nvidia-gb300-speeds-on-huaweis/ | https://zenn.dev/t_tokunaga/articles/2026-12-04-minimax-m4-technical-report | https://juejin.cn/post/7715642495338889266 | https://blog.csdn.net/csdnnews/article/details/172031514

---

### 5. [update] Lutnick Confirms PUBLIC Hearing Dec 17; Commerce Dept 879K Chip Disclosure 🌐

**New facts since Dec 4:** Lutnick upgraded from closed-door to PUBLIC hearing Dec 17 (Lutnick: "I have nothing to hide"); Commerce Dept disclosure of 879K+ AI chip sales approvals to Chinese-affiliated companies.
- **Initial:** Senate Banking offered closed transcribed interview; Lutnick declined, then agreed to full public testimony
- **879K chips:** Commerce approved >879,000 sales of Nvidia and AMD AI chips to Chinese-affiliated companies, some with military ties (disclosed during hearing context)
- **Megaspeed (Singapore):** Under federal investigation for alleged chip diversion to China; Lutnick's handling of this case is a core issue
- **CFR analysis (post-hearing):** "Can Washington stop AI chip smuggling?" — notes technical difficulty of physical location verification

**URLs:** https://www.cnbc.com/2026/12/02/howard-lutnick-nvidia-china-senate-banking.html | https://gazewire.com/technology-innovation/semiconductors/commerce-secretary-lutnick-to-face-senate-on-chip-export-controls-and-megaspeed-case | https://tldrdailynews.com/news/top-news/politics/lutnick-faces-dec-17-senate-hearing-as-lawmakers-demand-answers-on-nvidia-chip-diversion-i8lnjgtad | https://www.cfr.org/articles/after-jensen-huangs-testimony-can-washington-stop-ai-chip-smuggling | https://thehill.com/policy/technology/6260692-congress-ai-chip-export-controls/

---

### 6. [update] China "Iron Curtain" Rhetoric; Chip Export Value Surges 112% 🌐 🇨🇳

**New facts since Dec 4:** Foreign Ministry explicitly deployed "iron curtain" language Dec 4; China chip export VALUE +112.1% in first 11 months (Dec 8 data point).
- **Guo Jiakun Dec 4:** "building a technology 'iron curtain' wins no support" — first time Foreign Ministry used this specific phrase in AI context
- **Context:** Came same day as NDAA Tim Scott sign-off + post-Huang testimony; China framing = US acts isolated, not mainstream
- **Chip export value:** +112.1% YoY (first 11 months 2026 vs 2025); volume only +3.1%; H1 2026: $177B in chip exports
- **Interpretation:** Primarily memory price inflation from global AI hardware demand, not production surge; but value gain strengthens China's negotiating position in export control discussions

**URLs:** https://casrai.org/news/china-foreign-ministry-tech-iron-curtain-export-controls-2026 | https://hongkongfp.com/2026/12/05/china-warns-against-tech-iron-curtain-of-export-controls/ | https://chipdispatch.com/articles/china-s-foreign-ministry-brands-us-chip-curbs-a-tech-iron-curtain | https://dailycaller.com/2026/12/08/china-exported-just-3-more-chips-their-total-value-more-than-doubled/ | https://www.tomshardware.com/tech-industry/china-claims-chip-exports-nearly-doubled-to-177-billion-in-the-first-half-of-2026

---

### 7. [update] DeepSeek V4.1 Flash Ultra-fast GA; DeepSeek V4.2 Rumored Dec 11 🌐

**New fact since Dec 4:** Fireworks AI took DeepSeek V4.1 Flash Ultra-fast out of preview to GA on Dec 2; 1,200+ T/s; 4.7× faster; trackers predict DeepSeek V4.2 Flash Dec 11 (unconfirmed).
- **Ultra-fast:** Same weights, no quality change; median TTFT improved 1.4×; SWE-bench agent loop: 14.8 min → 6.0 min
- **Competitive coding:** 12s vs 56s per problem on LiveCodeBench; identical pass-rate
- **V4.2 prediction:** Opper.ai tracker; multiple tracking sites; no official DeepSeek confirmation; V4.1 Pro still not released Dec 8
- **Abliterated forks:** 2,254 downloads on top fork (dealignai/DeepSeek-V4.1-Flash-UNCENSORED-FP8); refusals drop from 94% to 1%; 9+ APIs serving uncensored version

**URLs:** https://fireworks.ai/blog/ultra-fast-now-generally-available | https://aiunderstanding.org/news/fireworks-launches-ultra-fast-endpoint-for-deepseek-v4-1-flash-1017 | https://www.unite.ai/fireworks-ai-takes-deepseek-v4-1-flash-1017-ultra-fast-out-of-preview/ | https://dev.to/aihubmix/deepseek-v5-or-v42-checking-the-release-clues-and-pinning-a-baseline-before-it-ships-41hp | https://shattered.io/deepseek-v4-1-flash-uncensored-abliterated-2026/

---

**Still true** (ongoing, no new facts this period):

- **china-domestic-chip-mass-pivot**: MiniMax M4 (Ascend 950DT 3×GB300), DeepSeek DeepInfer (155T tok/day), Xing4.1 (285B on 910C) — Dec 1-4 events stand; no new pivot confirmations Dec 5-8
- **minimax-m4-open-weight-frontier**: 2.74T/66B active; $0.80/$3.10; Agent Arena #1; MiniMax stock +48% intraday Dec 4; weights still pending
- **qwen4-35b-a3b-first-open-weights**: Apache 2.0 weights released Dec 4; local deployment validated on consumer hardware
- **china-telecom-xing4-1-ascend**: 285B/17B active on 8,192 Ascend 910C; no new updates
- **nvidia-jensen-huang-spy-scandal**: Senate Dec 3; smuggling admitted; stock -4%; Lutnick Dec 17 public (confirmed Dec 2)
- **rasa-senate-pending-cloud-loophole**: NDAA package still needs both chambers + signature; no floor vote yet
- **deepseek-huawei-ascend-cuda-parity**: DeepInfer production open-sourced Dec 1; 37% Nvidia per-card revenue; 155T tok/day
- **glm-54-loop-transformer**: Z.ai API + Mistral EU cloud Dec 2; weights pending "safety hardening" — no date
- **double-curtain-us-china-export-controls**: Now 9-layer: DHS ban + MOFCOM No.48 (interim) + BIS IFR + Nvidia 51% + Fleet Intelligence + NDAA bills (Tim Scott Dec 4) + Huang admission + Schumer demands + China "iron curtain" counter-rhetoric; Apache 2.0 weights remain outside all regimes
- **chinese-models-global-share-30pct**: 80%+ OpenRouter, ~95% OpenCode; gap ~6-7 months; unchanged
- **bis-remote-access-rule-nov15**: IFR in force Nov 19; 90-day grace ongoing; comments due Jan 19 2027
- **qwen4-apsara-announcement**: Qwen4-Max API-only ($1.50/$4.50); Qwen4-35B-A3B first open weights Dec 4; Qwen4-27B still pending Dec 8
- **moonshot-ipo-arrcayman-restructured**: HKEX Q1 2027; Goldman/CICC/Deutsche underwriters; $50B val; ARR $2B by Dec; unchanged
- **huawei-960dt-ahead-of-schedule**: 960DT Q1 2027 on track; 2 PFLOPS FP8, 288GB HBM; no new updates Dec 5-8
- **polymarket-us-chinese-model-ban**: ~8% Yes; $109K+ volume; resolves Dec 31
- **china-mofcom-ai-export-controls-draft-oct16**: Comment closed Nov 15; promulgation expected early 2027; open-source exempt
- **kimi-k31-official-teaser**: BenchLM #2/69.6 (slight drop from 69.7)
- **benchlm-oct16-rankings-step5-ling**: Dec 8: DS V4.1 Flash #1/70.3; Kimi K3.1 Pro #2/69.6; Hy4 #3/68.1; Qwen4-35B-A3B #24 new entry
- **deepseek-v41-pro-2t-leak**: V4.1 Pro still not released Dec 8; tracker predicts V4.2 Flash Dec 11
- **glm-6-full-self-training-announced**: GLM-6.0 roadmap unretracted; GLM-5.4 API live; open weights pending
- **deepseek-deepinfer-open-source**: Apache 2.0; Ascend 950DT production; dual NVIDIA/Ascend; 155T tok/day — ongoing
- **openeurollm-european-sovereign**: GLM-5.4 Mistral EU cloud day-zero; Mistral Vibe new data point (European sovereign AI platform)
- **mistral-frontier-moe-silent**: Mistral Large 4 weights Oct 29; Vibe Dec 5 adds agent platform dimension
- **deepseek-zhipu-self-chip-development**: DeepInfer Ascend open-sourced; full dual-stack production confirmed
- **jp-deepseek-japanese-cultural-benchmark**: Japanese Qiita/Zenn engagement high Dec 5-8 on both Qwen4 deployment and DeepSeek policy removal
- **deepseek-v5-huawei-pretraining-plans**: Unconfirmed; still "in selection phase" per industry sources; no new confirmation
- **xi-brics-ai-open-source-zone**: WAICO / BRICS framing unchanged; Qwen4-35B-A3B Apache 2.0 continues trajectory
- **huawei-ascend-ecosystem-inflection**: 600K 2026 production; 950DT production validated by MiniMax+DeepSeek; 960DT Q1 2027 on track
- **mistral-samsung-series-d-third-axis**: Unchanged; Vibe = new data point for Mistral as gateway model
- **open-weights-decelerationist-accelerationist**: DeepSeek policy (even if pulled) signals possible future closing of frontier weights — escalates bifurcation concern
- **opencode-sitemap-leak-unreleased-models**: GLM-5.4 API live Dec 2; DS V4.1 Pro still not released Dec 8; Kimi K4 mid-2027
- **deepseek-star-market-ipo-citic**: $12B round; STAR 2027 IPO; own inference chip — unchanged
- **tencent-hy4-open-source-release**: Hy4 BenchLM #3/68.1 unchanged
- **xiaomi-mimo-v26-tops-leaderboard**: BenchLM #9/62.9; Jumohub CN #2 — unchanged

---

## Cross-Source Patterns

**Pattern 1: DeepSeek policy removal drives "open-weight future" anxiety**
- DeepSeek published then pulled its first formal framework for restricting releases (Dec 3-5)
- Platforms: 36kr, Sina Finance, Juejin, QQ News (CN); zaikei.co.jp, AIBase/ja, Zenn/shirochan (JP); CASRAI, NextWeb, TechTimes, DEV Community (global)
- Quote: "DeepSeek改写规则，不是所有模型都能开源" (DeepSeek rewrites rules: not all models can be open-sourced) — 36kr
- Quote: "AIのオープンウェイト公開に3段階の審査―最先端級は安全上の余裕が条件" (3-stage review for open-weight publishing; safety margin required for frontier-class) — Zaikei.co.jp

**Pattern 2: Open-weight promised, not delivered (fifth week of this pattern)**
- MiniMax M4: 5 days since "within weeks" → no weights; GLM-5.4: 16+ days → no weights; Qwen4-27B: expected Dec 6-10 window missed
- Platforms: HN, DEV, Betanews (global); multiple CSDN/Juejin (CN)
- Quote: "MiniMax Just Shipped M4 — a 3 Trillion-Parameter Open-Weight Flagship You Can't Download Yet" — DEV Community headline

**Pattern 3: Mistral expands beyond models into agent platform**
- Vibe (Dec 5) = Mistral's first full developer-facing coding platform; Medium 3.5 (128B) powers remote agents
- Platforms: Mistral blog, DEV, Emergent, Newzino (global)
- Significance: European sovereign AI strategy shifts from "our models are open-weight" to "our platform is the EU's coding infrastructure"

**Pattern 4: Chinese domestic chip narrative reinforced across all media**
- Tom's Hardware, Dataconomy, CSDN, Juejin, Zhihu, Guancha, Global Times — all covering MiniMax M4 Ascend performance
- Despite "reportedly" caveat in English coverage, Chinese media treating 1,589 T/s figure as established
- Quote: "国产芯片用明白了" (domestic chips properly utilized) — Zhihu framing

---

## Per-Platform Tables

**Hacker News:** 🌐
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| (HF post) | Qwen4-35B-A3B | 1026 | 247 | @simonw: "Running it on M5 MacBook Pro...going at about 84 tokens/second" | https://news.ycombinator.com/item?id=50755448 |
| (MiniMax post) | MiniMax-M4, an open-weight, natively multimodal MoE model | 557+ | 192+ | "Taking 3D and voxel demos with a grain of salt until people test it on real codebases" | https://news.ycombinator.com/item?id=50747624 |

**Polymarket:** 🌐
| Market Title | Odds | Volume | URL |
|-------------|------|--------|-----|
| US Government removes public access to a major Chinese AI model in 2026 | Yes ~8% | $109K+ | https://polymarket.com/event/us-government-removes-public-access-to-a-major-chinese-ai-model-in-2026-20260703203328223 |

**Web (global):** 🌐
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | CASRAI | https://casrai.org/news/deepseek-systemic-risk-policy-open-weight-release-limits-2026 | DeepSeek L1/L2/L3 policy details |
| 🌐 | Shattered.io | https://shattered.io/deepseek-four-risk-areas-mit-weights-open-weight-policy-dec-6/ | Policy analysis Dec 6 |
| 🌐 | FourWeekMBA | https://fourweekmba.com/ai-deepseek-pulls-its-new-ai-risk-policy-from-its-website/ | Policy removal timeline |
| 🌐 | NextWeb | https://thenextweb.com/news/deepseek-open-weights-safety-policy-frontier-models | Policy + open weights future |
| 🌐 | Mistral | https://mistral.ai/news/vibe-remote-agents-mistral-medium-3-5/ | Vibe + Medium 3.5 official |
| 🌐 | Mistral | https://newzino.com/story/mistral-launches-vibe-coding-agent | Vibe rebrand coverage |
| 🌐 | Tom's Hardware | https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits | M4 Ascend "reportedly" caveat |
| 🌐 | Dataconomy | https://dataconomy.com/2026/12/08/minimax-claims-m4-matches-nvidia-gb300-speeds-on-huaweis/ | Dec 8: still unverified |
| 🌐 | Fireworks AI | https://fireworks.ai/blog/ultra-fast-now-generally-available | DeepSeek Ultra-fast GA |
| 🌐 | Al Jazeera | https://www.aljazeera.com/news/2026/12/3/nvidia-ceo-jensen-huang-testifies-before-us-senate-key-takeaways | Senate hearing summary |
| 🌐 | The Hill | https://thehill.com/policy/technology/6260692-congress-ai-chip-export-controls/ | Post-hearing bipartisan rally |
| 🌐 | CNBC | https://www.cnbc.com/2026/12/02/howard-lutnick-nvidia-china-senate-banking.html | Lutnick agrees to public hearing |
| 🌐 | CASRAI | https://casrai.org/news/china-foreign-ministry-tech-iron-curtain-export-controls-2026 | China "iron curtain" statement |
| 🌐 | HKFP | https://hongkongfp.com/2026/12/05/china-warns-against-tech-iron-curtain-of-export-controls/ | Dec 5 coverage |
| 🌐 | Daily Caller | https://dailycaller.com/2026/12/08/china-exported-just-3-more-chips-their-total-value-more-than-doubled/ | +112.1% chip export value |
| 🌐 | BenchLM | https://benchlm.ai/best/open-source | Dec 8 rankings; Qwen4-35B-A3B #24 |
| 🌐 | LLMCheck | https://llmcheck.net/blog/state-of-open-source-local-llms-december-2026/ | Qwen4-35B-A3B #1 on Mac |
| 🌐 | CFR | https://www.cfr.org/articles/after-jensen-huangs-testimony-can-washington-stop-ai-chip-smuggling | Post-hearing analysis |
| 🌐 | DEV Community | https://dev.to/shaktitiwari/qwen4-in-2026-a-closed-flagship-an-open-35b-and-the-ecosystem-that-actually-matters-2kgl | Qwen4 two-tier strategy |
| 🌐 | Betanews | https://betanews.com/article/minimax-m4-model-api-launch/ | MiniMax M4 open weights status |

**Web (Japan):** 🇯🇵
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🇯🇵 | Qiita/ykmori | https://qiita.com/ykmori/items/53513e14b61c1d5bb936 | Qwen4-35B-A3B on RTX 4000 Ada |
| 🇯🇵 | Qiita/nakanokensetsu | https://qiita.com/nakanokensetsu/items/b8a0f0d3f3e19229e0b6 | Active 3B architecture analysis |
| 🇯🇵 | Qiita/yoxi957 | https://qiita.com/yoxi957/items/59215c8202164926aac6 | Qwen4 + MiniMax M4 MoE cost boundary |
| 🇯🇵 | Qiita/redrouter | https://qiita.com/redrouter/items/7883e94c31fe3835734a | config.json deep-dive |
| 🇯🇵 | Qiita/bf16ai | https://qiita.com/bf16ai/items/9811e06d34b1ebbeec3d | Uncensored fork on bf16.ai |
| 🇯🇵 | Qiita/tobisako | https://qiita.com/tobisako/items/9cf8d151e44c1eb24eb3 | Mac deployment excitement |
| 🇯🇵 | Qiita/lumichy | https://qiita.com/lumichy/items/7c659f10133aedd32d41 | 16GB GPU pi-agent deployment |
| 🇯🇵 | Zenn/t_tokunaga | https://zenn.dev/t_tokunaga/articles/2026-12-04-minimax-m4-technical-report | MiniMax M4 technical deep-dive |
| 🇯🇵 | Zenn/kun432 | https://zenn.dev/kun432/scraps/1fa065bdb6c0ab | Qwen4-35B-A3B first impressions |
| 🇯🇵 | Zenn/boluoji | https://zenn.dev/boluoji/articles/a4b97586d8b2dc | Chinese model API cost comparison |
| 🇯🇵 | Zenn/kometan | https://zenn.dev/kometan/articles/5b32a9a6188203 | Switching from Claude to OpenCode + OpenRouter |
| 🇯🇵 | Zaikei | https://www.zaikei.co.jp/article/20261206/880770.html | DeepSeek L1-L3 policy in Japanese |
| 🇯🇵 | AIBase/ja | https://news.aibase.com/ja/news/741035633383679764 | DeepSeek policy removal — "理由は説明なし" |
| 🇯🇵 | Synon | https://synon.co.jp/article/news/2026-12-05-ai-tech-news | Dec 5 AI news roundup Japan |

**Web (China):** 🇨🇳
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🇨🇳 | Zhihu | https://zhuanlan.zhihu.com/p/2112313934057361828 | "Domestic chips properly utilized" |
| 🇨🇳 | Zhihu | https://zhuanlan.zhihu.com/p/2112238336379196536 | M4 technical report analysis |
| 🇨🇳 | Juejin | https://juejin.cn/post/7714906316323176491 | DeepSeek policy deep-dive; "what wasn't in the summary" |
| 🇨🇳 | Juejin | https://juejin.cn/post/7715642495338889266 | MiniMax M4: MSA2 + Rust browser deep teardown |
| 🇨🇳 | Juejin | https://juejin.cn/post/7716442249123332130 | "Track-switching window" framing |
| 🇨🇳 | Juejin | https://juejin.cn/post/7715067232682180650 | M4 MSA2 + KV cache offload analysis |
| 🇨🇳 | CSDN | https://blog.csdn.net/csdnnews/article/details/172031514 | "How to build frontier models on domestic chips" |
| 🇨🇳 | CSDN | https://blog.csdn.net/aidoudoulong/article/details/171848260 | "Domestic model rising moment" |
| 🇨🇳 | 36kr | https://36kr.com/p/4097103784330247 | "DeepSeek rewrites rules: not all models can be open-sourced" |
| 🇨🇳 | Sina Finance | https://finance.sina.com.cn/tech/roll/2026-12-04/doc-inkaxnvn8677811.shtml | DeepSeek safety red lines |
| 🇨🇳 | QQ News | https://news.qq.com/rain/a/20261204A083E100 | "DeepSeek rewrites rules" breaking news |
| 🇨🇳 | Guancha | https://www.guancha.cn/CaiJing/2026_12_04_911038.shtml | "3× Nvidia on domestic chips — how?" |
| 🇨🇳 | MOFCOM | https://www.mofcom.gov.cn/zwgk/zcfb/art/2026/art_0a31a3c9ac404f7a9b0e917ce3412997.html | Official MOFCOM No.48 text |
| 🇨🇳 | AIBase ZH | https://news.aibase.com/zh/news/78975679618894867 | Policy pulled + Ascend migration framing |

---

## Stats Block

```
├─ 🟠 Reddit: 0 (inaccessible to crawler)
├─ 🔵 X: 0 (excluded)
├─ 🔴 YouTube: 0 (not covered)
├─ 🟢 HN: 2 threads │ ~1,583+ pts │ ~440+ comments
├─ 🟣 TikTok: 0
├─ 🩷 Instagram: 0
├─ 🦋 Bluesky: checked; no high-signal on-topic posts captured
├─ 📊 Polymarket: 1 market │ $109K+ volume
├─ 🌐 Web: 55+ pages │ 🇯🇵 14 │ 🇨🇳 18
└─ 🗣️ Top voices: @simonw (HN) │ Zenn:t_tokunaga │ Qiita:redrouter, ykmori, bf16ai │ Juejin:7714906316323176491 (DeepSeek policy deep-dive)
```

---

## Out of Scope but Notable

- **DeepSeek V4.1 Flash Abliterated/Uncensored forks** (ongoing since Oct): 2,254 downloads on top fork (dealignai/DeepSeek-V4.1-Flash-UNCENSORED-FP8); 9+ hosted APIs; refusals 94% → 1%. Not geopolitics per se, but illustrates why L3 open-weight gating matters — safety layers don't travel with weights. https://shattered.io/deepseek-v4-1-flash-uncensored-abliterated-2026/
- **Mistral Crashtral** (Dec 3): 1.5B physics foundation model trained on 40,000 vehicle crash simulations; millimeter-level crash trajectory prediction; first non-language Mistral foundation model. Signals European physics AI vertical emerging. https://www.business-standard.com/technology/artificial-intelligence/mistral-s-new-ai-model-can-cut-car-crash-simulation-time-to-mere-seconds-126120800271_1.html

---

## Data Gaps

- **Reddit:** Inaccessible (HTTP 400); community discussion on DeepSeek policy removal likely high-volume
- **X/Twitter:** Excluded per instructions; likely major signal on DeepSeek policy removal
- **YouTube:** Not covered; model launch review content missed
- **TikTok / Instagram:** Not covered
- **Bluesky:** Checked; no high-engagement on-topic posts captured Dec 8
- **DuckDuckGo HTML:** CAPTCHA challenge blocked both JP and CN native-language queries; fell back to WebSearch with native-language terms + site: filters
- **Last30days skill:** Not present in this repository; Reddit, X, YouTube, TikTok, Instagram scrapers unavailable
- **Third-party MiniMax M4 performance benchmarks:** As of Dec 8, only MiniMax's own numbers available; Tom's Hardware and others adding "reportedly" caveat
- **Approximate coverage:** ~72% (strong on web/HN/CN/JP; weak on social media platforms)

---

## Key Quotes

> "DeepSeek改写规则，不是所有模型都能开源" ("DeepSeek rewrites rules: not all models can be open-sourced") — 36kr, Dec 4 2026 ([36kr](https://36kr.com/p/4097103784330247))

> "Open-weight release may not proceed [for L3 models] unless the red-line analysis concludes with an internally documented margin of safety." — DeepSeek AI Systemic Risk Management Policy Summary, Dec 3 2026 ([CASRAI](https://casrai.org/news/deepseek-systemic-risk-policy-open-weight-release-limits-2026))

> "AIのオープンウェイト公開に3段階の審査―最先端級は安全上の余裕が条件" (3-stage review for open-weight publishing; safety margin required for frontier-class) — Zaikei.co.jp, Dec 6 2026 ([Zaikei](https://www.zaikei.co.jp/article/20261206/880770.html))

> "MiniMax Just Shipped M4 — a 3 Trillion-Parameter Open-Weight Flagship You Can't Download Yet" — DEV Community headline, Dec 2026 ([DEV](https://dev.to/paullovelace/minimax-just-shipped-m4-a-3-trillion-parameter-open-weight-flagship-you-cant-download-yet-1hjd))

> "I have nothing to hide. See you on the 17th!" — Commerce Secretary Howard Lutnick agreeing to public Senate testimony, Dec 2 2026 ([CNBC](https://www.cnbc.com/2026/12/02/howard-lutnick-nvidia-china-senate-banking.html))

> "Building a technology 'iron curtain' wins no support." — Chinese Foreign Ministry spokesperson Guo Jiakun, Dec 4 2026 ([CASRAI](https://casrai.org/news/china-foreign-ministry-tech-iron-curtain-export-controls-2026))

> "Mistral launches Vibe, folding its chatbot and a coding agent into one product" — Newzino, Dec 5 2026 ([Newzino](https://newzino.com/story/mistral-launches-vibe-coding-agent))

> "国産芯片用明白了" (Domestic chips properly utilized) — Zhihu framing of MiniMax M4 Ascend performance, Dec 2026 ([Zhihu](https://zhuanlan.zhihu.com/p/2112313934057361828))
