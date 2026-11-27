# Open-Source Models & AI Geopolitics — Daily Briefing
**Date:** 2026-11-27
**Query type:** GENERAL
**Sources:** WebSearch, WebFetch, Zhihu, CSDN, Juejin, Sina Finance, 21st Century Business Herald, Nikkei, Yahoo Japan, note.com, Zenn, Polymarket, BenchLM, Jumohub

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Web (global) | 38 pages | — | 🌐 WebSearch + WebFetch; news, blogs, analysis |
| Web (Japan) 🇯🇵 | 9 pages | — | Nikkei, Yahoo Japan, Zenn, note.com, Chosun JP |
| Web (China) 🇨🇳 | 13 pages | — | Zhihu, Juejin, CSDN, Sina Finance, 21jingji, Jumohub |
| Polymarket | 1 market | $109K volume | 🌐 Chinese AI model ban market |
| BenchLM | 90 models | — | 🌐 Open-weight leaderboard Nov 23 update |

---

## Synthesized Findings

### 1. [update] Jensen Huang Reinstated as Nvidia CEO (Nov 23) — 11-Day Gap Closes; Trump Intervened Directly 🌐

**Claim:** Nvidia board unanimously reinstated Huang as CEO/President on Nov 23 after Trump personally intervened; stock +31%; compliance structure changed; China chip shipments remain halted; Huang faces Congress Dec 1 (closed-door House) and Dec 3 (public Senate).
- **New since Nov 20:** Reinstatement itself; Trump's personal call to board; Huang scheduled for congressional testimony; Schumer: reinstatement "highlights importance of legislating tighter export controls"; Nikkei: compliance officer now reports to board (not CEO)
- **Evidence:**
  - Nov 12: Huang resigned; Colette Kress interim CEO; National Security Committee formed
  - Nov 12–23 (Kress): Nvidia halted all H200 China shipments; Q3 booked $2.4B China Hopper sales but no forward guidance
  - Nov 23: Board reinstated Huang; "received input from senior levels of the United States government"; Trump said he discussed Huang with Xi Jinping
  - Trump: "We have to protect our geniuses" — said Huang might otherwise go to China
  - Governance change: chief compliance officer now reports directly to board, not CEO (constraining Huang's authority)
  - Huang expected at House closed-door inquiry Dec 1, Senate public hearing Dec 3
  - BNN Bloomberg Nov 25: "Huang's return fuels Washington fight over China's chip access"
  - 21st Century Business Herald (CN): "黄仁勋回归，但合规总监改向董事会汇报，其权威受到约束" — Huang returned but constrained
- **Platforms:** CNBC, Bloomberg, Washington Post, TechCrunch, Nikkei (JP), Chosun Japan (JP), 21jingji (CN), Sina Finance (CN), Yahoo Japan (JP)

---

### 2. [update] BenchLM Reshuffled: DeepSeek V4.1 Flash-1017 Takes #1 at 70.1 🌐🇨🇳

**Claim:** BenchLM Nov 23 recalibration moved DeepSeek V4.1 Flash-1017 to #1/70.1 (from #4/64.4), dropping Kimi K3.1 Pro to #2/69.9. DS leads OpenCode with 158T tokens/day Nov 24 (5 consecutive weeks, 2.27× #2).
- **Evidence:**
  - BenchLM open-weight top 10 (Nov 23): DS V4.1 Flash-1017 70.1 (#1), Kimi K3.1 Pro 69.9 (#2), Hy4 preview 68.1 (#3), Ling 3.1 Flash 66.6 (#4), Kimi K3 65.5 (#5), Qwen3.8 Max 65.4 (#6), GLM-5.3 63.5 (#7), Ornith 63.1 (#8), MiMo-V2.6-Pro 62.9 (#9), MiMo-V2.6-Flash 62.6 (#10)
  - Highest open-weight (#1 DS V4.1 Flash at 70.1) sits at #22 overall; frontier leader scores 93.3
  - Jumohub CN (Nov 27): Hy4 preview #1/73.03, MiMo-V2.6-Pro #2/68.81, Qwen3.8 Max #3/66.45, DS V4.1 Flash #4/64.19 (different weighting)
  - Sina Finance (CN): DeepSeek V4.1 Flash-1017 leads global usage for 29–30 consecutive weeks
- **Platforms:** BenchLM, Jumohub (CN), Chaincatcher (CN), Sina Finance (CN)

---

### 3. [update] GLM-5.4 "Loop Transformer" Released Nov 23 — Z.ai Contradicts Its Own Roadmap 🌐🇨🇳

**Claim:** Z.ai launched GLM-5.4 on Nov 23 — a 750B Loop Transformer that reuses 28 layers twice, despite previously announcing GLM-5.4/5.5 would be skipped in favor of GLM-6.0. No benchmarks published; open weights pending "safety hardening."
- **Evidence:**
  - Architecture: 28 shared layers looped twice; gated progressive updating; mixed KV cache; sparse index reuse; builds on existing 750B MoE GLM-5 base (no weight addition)
  - Claims: intelligence equivalent to 2T–3T parameter models; 200 tok/s off-peak; 70–80 tok/s peak
  - Capabilities: vision input, 1M-token context, 128K output tokens
  - 30B ablation gains: AIME25 +11.3 (19.17→30.42), GPQA-Diamond +8.7 (47.62→56.31); output length −10–14%
  - KingBench 4: #1 open model, #7 overall; vs DS V4.1 Flash: 36.6% win / 30.2% tie / 33.2% loss
  - **Availability:** Z.ai Chat, ZCode, GLM Coding Plan only; API PAYG "coming soon" pending security review; open weights after "safety hardening" with no date/license
  - **Contradiction:** Z.ai founder Tang Jie (Aug 31) named GLM-6.0 as the next flagship with "full self-training" (完全自训练 / RSI). GLM-5.4 contradicts this but GLM-6.0 roadmap has not been retracted
- **Chinese community (Juejin/Zhihu):** "首款Loop Transformer旗舰模型，瞄准'泛Coding'方向" (first Loop Transformer flagship targeting generalized coding); some skepticism about absence of published benchmarks
- **Platforms:** technology.org, mlq.ai, datacamp, Juejin (CN), Zhihu (CN), Airosetta (CN)

---

### 4. [update] Huawei 4096-Bit Custom HBM Design — Announced for ISSCC 2027 🌐🇨🇳

**Claim:** Huawei researchers designed a custom HBM chip with 4,096-bit interface (double HBM4's 2,048-bit), to be presented at ISSCC 2027 in San Francisco in February. Not yet in production; 960DT still depends on Samsung/SK Hynix HBM.
- **New since Nov 20:** HBM design announcement itself
- **Evidence:**
  - Specs: 64 channels (HBM4 uses 32), 4,096-bit data interface, 5-layer wafer hybrid bonding, integrated read/write controllers
  - Ascend 960DT target bandwidth: 9.6TB/s (exceeds Nvidia B300)
  - **Still a design, not production:** "The report did not establish how close the technology is to commercial production"
  - HBM crisis continues: CXMT HBM3E yields 20–30% (vs SK Hynix 70%); Nvidia has ~73× advantage in usable domestic HBM supply
  - Huawei raising Ascend 950DT price to >RMB 250K (~$37K); telling some customers to source own HBM
- **Context from prior briefing:** HBM smuggled via server packages; melt-solder loophole; ~$4K/unit; 13M-unit stockpile running low
- **Platforms:** TechNode, The Star (MY), King of Computer Media (TW), TrendForce

---

### 5. [new] Zhihu + DeepSeek Content Partnership + 150M RMB Investment (Nov 27) 🇨🇳

**Claim:** Zhihu opened its entire Q&A/article archive to DeepSeek search via API and made a 150M RMB minority investment in DeepSeek through the Lisi Xingshen Fund on Nov 27.
- **Evidence:**
  - DeepSeek can query Zhihu's Q&A, articles, trending lists, topic discussions across tech/science/career/finance/education
  - Attribution: AI-generated content marks source, title, abstract, author; users can click through to original
  - Investment: Zhihu committed ¥1.5B to the Lisi Xingshen Fund; 150M RMB portion allocated to DeepSeek (minority stake); fund size nearly equals Zhihu's current market cap
- **Significance:** First major Chinese knowledge platform to open structured content access to a Chinese AI lab; sets model for content-AI partnerships with attribution layer
- **Platforms:** KuCoin News, WorldAttention, Sina Finance (CN), Sohu (CN)

---

### 6. [update] BIS IFR + NDAA Legislation: "High Probability" of Tighter Controls 🌐

**Claim:** BIS IFR (Nov 19) in force; NDAA chip bill negotiations ongoing with Senate Majority Leader Thune saying "high probability" of tighter controls; Huang faces congressional testimony Dec 1 & 3; Commerce approved ~879K chips to China in prior 6 months.
- **New since Nov 20:** Huang congressional testimony dates confirmed (Dec 1 closed-door House, Dec 3 public Senate); Maybank analysis on impact; ~879K chip approval count disclosed by Rep. Mast
- **BIS IFR details (ongoing from Nov 20):** Worldwide license for >12M TPP at data centers; 5 SE Asia countries (Indonesia, Malaysia, Singapore, Thailand, Brazil) added; rescinds Biden AI Diffusion Rule; 90-day grace; comments due Jan 19 2027
- **NDAA:** Chip Security Act + AI Overwatch + MATCH Act in Senate package; no deal yet; Thune/Wicker: "high probability"
- **Other:** Trump discussed Nvidia/Huang with Xi; US reportedly considering requiring firms to disclose Chinese AI model use (Reuters Nov 18)
- **Platforms:** Skadden, Fenwick, Semafor, CNBC, TechNode Global, VoltGrid News

---

### 7. [ongoing] Qwen4 Open Weights Still Missing; API-Only Flagship Through Nov 27

**Claim:** Qwen4-Max launched Nov 16 API-only; as of Nov 27, still zero open weights published; "27B open-weight tier soon" claim unverified since launch.
- Alibaba published no Qwen4-27B date, model card, or license terms as of Nov 27
- Qwen HuggingFace: 700M+ cumulative downloads; 300K+ community derivatives; API-only flagship may slow derivative growth

**Still true (ongoing from prior briefing):**
- qwen4-apsara-announcement / qwen4-max-api-only-launch: API-only flagship continues; no open weights

---

### 8. [update] DeepSeek V4 Pro Fully Retired; V4.1 Pro Still Absent; Super-Agent Open-Sourced 🌐🇨🇳

**Claim:** V4 Pro retired Nov 19 (confirmed); V4.1 Pro remains unreleased through Nov 27; dsh-superagent MIT coding prototype (Nov 1) cleared 11.5K stars — missed in prior briefing.
- **V4.1 Pro:** no model ID, pricing, or release date; last official mention conditional ("until V4.1-Pro launches"); V4-Pro-0813 is now fully retired with no auto-redirect
- **dsh-superagent (Nov 1, MIT):** Router+Worker architecture; monitors GitHub + Feishu (ByteDance chat); 11.5K stars, 1.2K forks within days; prototype, not official product; aimed at Claude Code; p95 task completion 15.7 min vs 29.5 min baseline
- **API expansion (Nov 13):** web search ($0.75/1K — <8% of OpenAI/Claude pricing), URL read, OCR, ASR, TTS on deepseek-flash
- **Zhihu partnership (Nov 27):** Zhihu content now searchable via DeepSeek API + 150M RMB investment
- **Platforms:** thenextweb, helpnetsecurity, Sina Finance (CN), sandbase.ai

---

### 9. [update] MOFCOM AI Export Controls: Final Catalogue Still Pending 🌐🇨🇳

**Claim:** Comment period closed Nov 15; no final catalogue published as of Nov 27; MOFCOM reviewing; existing open-source (Hugging Face weights) and API access remain exempt.
- Existing open-source explicitly exempted from all regimes
- Future open-weight releases may need registration/approval before overseas distribution
- DeepSeek and MiniMax already registered for export (Oct 22-23)
- **Platforms:** Jones Day, CSA Labs, ai-pulse-lab.com (CN), torck.io

---

### 10. [update] Mistral Large 4 Claims Dense200 Visual Grounding Edge 🌐

**Claim:** Mistral Large 4 claims 42% vs GPT-6 Astra 41% on Dense200 visual grounding benchmark (Nov 26-27) — a 1-point lead on a single test; Roboflow Vision Evals shows Mistral 51st/73 at 56.8% vs GPT-6 Astra 9th/73 at 83.4%.
- BenchLM: Mistral Large 4 #17 open-weight at 56.4 (unchanged from prior briefing)
- Voxtral 3 (voice, 50+ langs) and 26 product updates confirmed in November
- **Platforms:** Dataconomy, OrcaRouter, DEV Community

---

**Still true (ongoing — no new facts)**
- **nvidia-jensen-huang-spy-scandal** (pre-Nov 23 events): Huang resigned Nov 12; Kress interim CEO; DOJ Megaspeed probe; House Democrats probing Nvidia/Megaspeed influence Nov 20
- **unemployment-labs-blackwell-fingerprint**: 6 Chinese models carry Blackwell GPU init fingerprints; ongoing forensic dimension
- **meituan-longcat-mit-weights**: LongCat-2.5 MIT released Nov 9; 50K Ascend 910C training confirmed; no new updates
- **huawei-ascend-960-connect2026** / **huawei-960dt-ahead-of-schedule**: Ascend 960DT Q1 2027 (3 quarters ahead), 960PR Q3 2027; 2 PFLOPS FP8, 288GB HBM, 9.6TB/s; ongoing
- **deepseek-v5-huawei-pretraining-plans**: V5 to pretrain on 160K Ascend 950DT; 2027; unconfirmed; ongoing
- **moonshot-ipo-arrcayman-restructured**: HKEX Q1 2027; ~$50B val; ARR $1B→$2B by Dec; Cayman restructured; CAC probe ongoing
- **kimi-k3-weights-open-source**: K3.1 Pro BenchLM #2/69.9 (recalibrated); Agent Arena #1 open-weight/#13 overall; ongoing
- **china-mofcom-export-controls-draft-oct16**: Comment closed Nov 15; final catalogue pending; ongoing
- **baidu-ernie-55-flash-base**: 280B/14B MoE, 33.5T tokens, Baidu license; no updates
- **deepseek-deepinfer-open-source**: Apache 2.0; dual NVIDIA/Ascend production; ongoing
- **china-domestic-chip-mass-pivot**: Domestic AI chip share >52.3% Q1 2026; Huawei >50% Oct; ongoing
- **xi-brics-ai-open-source-zone**: WAICO 37-nation bloc; BRICS AI open-source zone; ongoing
- **double-curtain-us-china-export-controls**: Seven-layer tightening continues; Apache 2.0 weights remain outside all regimes
- **polymarket-us-chinese-model-ban**: ~10% Yes (unchanged from Nov 20)
- **rasa-senate-pending-cloud-loophole**: "High probability" Thune; no NDAA deal yet; ongoing
- **tencent-hy4-open-source-release**: Released Nov 4; Apache 2.0 preview; BenchLM #3/68.1 (Jumohub #1/73.03); ongoing
- **glm-6-full-self-training-announced**: GLM-5.4 contradicts roadmap but GLM-6.0 unretracted; ongoing
- **mistral-large4-le-chonk**: GA Nov 5; weights Oct 29; Dense200 claim Nov 26; ongoing
- **carnegie-china-us-ai-talent**: China 40.6% global AI researcher share vs US 34.2%; ongoing
- **chinese-models-global-share-30pct**: ~30% global open-source; 89% US enterprise; ongoing

---

## Cross-Source Patterns

**Pattern 1: Huang reinstatement = Trump vs China hawks tension**
- 🌐 CNBC, Bloomberg, TechCrunch, Washington Post all report Trump direct intervention
- 🌐 Schumer (Democrat): reinstatement "highlights need for tighter legislative export controls"
- 🇨🇳 Sina Finance, Epochtimes: "China's AI compute predicament unresolved despite Huang's return"
- 🇯🇵 Nikkei: "structural risk of charismatic CEO dependency highlighted"
- Key quote: Trump said Huang might have gone to work in China — framing geopolitical talent risk

**Pattern 2: Chinese open-weight dominance accelerating**
- 🌐 DeepSeek V4.1 Flash-1017 #1 on BenchLM; 158T tokens/day OpenCode
- 🌐 Fortune Nov 26: 89% US enterprise open-weight spend on Chinese models
- 🇨🇳 People's Daily Nov 27: state media celebrating global open-source leadership
- 🌐 29-30 consecutive weeks Chinese models at #1 on OpenRouter
- Signal across HN + tech blogs: Chinese open-source commoditizing US closed-model revenue

**Pattern 3: Huawei HBM sovereignty — both crisis and leap**
- 🌐 Nov 27 HBM 4096-bit design announcement (ISSCC 2027) simultaneous with ongoing HBM shortage
- 🌐 TrendForce: CXMT yields 20–30%; customers sourcing own HBM; 950DT price raised
- 🇨🇳 Jumohub/CN tech media: Huawei Ascend ecosystem strength framed as strategic resilience
- Signal: Huawei playing long game on HBM while still dependent on Samsung/SK Hynix for 960DT

---

## Per-Platform Tables

**Web:**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | CNBC | https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html | Huang reinstatement; stock +31% |
| 🌐 | Bloomberg | https://www.bloomberg.com/news/articles/2026-11-23/nvidia-reinstates-jensen-huang-as-ceo-with-government-input | Government input; Trump role |
| 🌐 | TechCrunch | https://techcrunch.com/2026/11/23/nvidia-reverses-course-and-brings-jensen-huang-back-as-ceo/ | 11-day timeline; reinstatement details |
| 🌐 | Washington Post | https://www.washingtonpost.com/technology/2026/11/23/nvidia-board-reinstates-jensen-huang-after-us-government-input/ | Trump spoke "directly" to board |
| 🌐 | Fortune | https://fortune.com/2026/11/23/the-11-days-that-brought-jensen-huang-back-to-nvidia/ | Compliance officer to board; 11-day timeline |
| 🌐 | CNBC | https://www.cnbc.com/2026/11/25/jensen-huang-nvidia-ai-talent-race.html | AI talent race framing |
| 🌐 | BNN Bloomberg | https://www.bnnbloomberg.ca/business/artificial-intelligence/2026/11/25/jensen-huangs-return-to-nvidia-fuels-washington-fight-over-chinas-chip-access/ | Fuels Washington fight |
| 🌐 | TechCrunch | https://techcrunch.com/2026/11/17/nvidia-is-abandoning-china-after-jensen-huangs-ouster/ | China H200 halt during Kress tenure |
| 🌐 | mlq.ai | https://mlq.ai/news/zai-launches-glm-54-a-750-billion-parameter-model-built-on-a-looped-transformer/ | GLM-5.4 details |
| 🌐 | DataCamp | https://www.datacamp.com/blog/glm-5-4 | KingBench 4 performance |
| 🌐 | Xenospectrum | https://xenospectrum.com/en/glm-5-4-loop-transformer-comparison/ | Loop Transformer architecture |
| 🌐 | Stackademic | https://stackademic.com/blog/glm-5-4-loop-transformer-28-layers-reasoning | 30B ablation gains |
| 🌐 | BenchLM | https://benchlm.ai/best/open-source | Full open-weight leaderboard Nov 23 |
| 🌐 | TechNode | https://technode.com/2026/11/27/huawei-plans-to-unveil-hbm-design-to-challenge-samsung-and-sk-hynix/ | Huawei 4096-bit HBM |
| 🌐 | The Star (MY) | https://www.thestar.com.my/tech/tech-news/2026/11/27/huawei-teases-next-gen-ai-memory-chip-to-take-on-samsung-hynix | HBM design teaser |
| 🌐 | KOCPC (TW) | https://en.kocpc.com.tw/archives/28300 | ISSCC 2027; 9.6TB/s bandwidth |
| 🌐 | TrendForce | https://www.trendforce.com/news/2026/11/03/news-china-reportedly-obtains-smuggled-hbm-via-server-packages-huawei-960dt-faces-domestic-hbm-shortage/ | HBM shortage; smuggling |
| 🌐 | KuCoin News | https://www.kucoin.com/news/flash/zhihu-partners-with-deepseek-for-content-integration-and-minority-investment | Zhihu+DeepSeek partnership |
| 🌐 | WorldAttention | https://worldattention.com/stories/zhihu-deepseek-strategic-content-partnership-and-investment-november-2026-3103ca8df7 | Partnership details |
| 🌐 | Skadden | https://www.skadden.com/insights/publications/2026/11/ai-diffusion-2-bis-introduces-new-export-controls | BIS IFR analysis |
| 🌐 | Fenwick | https://www.fenwick.com/insights/publications/bis-announces-new-export-controls-remote-access-ai-chips | BIS IFR details |
| 🌐 | TechNode Global | https://technode.global/2026/11/20/us-chip-curbs-to-slow-chinas-ai-development-widen-pressure-on-domestic-supply-says-maybank/ | Maybank analysis |
| 🌐 | Semafor | https://www.semafor.com/article/11/12/2026/a-high-probability-congress-pushes-tighter-export-controls-following-nvidia-scandal | "High probability" NDAA quote |
| 🌐 | VoltGrid News | https://voltgridnews.com/story/ai-chip-export-bills-thune-wicker-say-no-deal-yet-on-3-in-ndaa | Thune/Wicker no deal yet |
| 🌐 | CNBC | https://www.cnbc.com/2026/11/19/nvidia-amd-china-chip-sales-congress.html | 879K chips to China in 6 months |
| 🌐 | qcode.cc | https://qcode.cc/en/glm-6-release-date | GLM-5.4 contradicts GLM-6.0 roadmap |
| 🌐 | sandbase.ai | https://blog.sandbase.ai/deepseek-v4-1-pro-release-status-2026/ | V4.1 Pro still unreleased |
| 🌐 | shattered.io | https://shattered.io/qwen4-launch-alibaba-open-source-promise-doubt-470-models-2026/ | Qwen4 open weights delayed |
| 🌐 | newszest.in | https://www.newszest.in/2026/11/qwen4-4-models-named-0-open-weights.html | Qwen4: 0 open weights as of Nov 27 |
| 🌐 | Dataconomy | https://dataconomy.com/2026/11/27/mistral-large-4-tops-gpt-6-astra-on-visual-grounding/ | Dense200 benchmark claim |
| 🌐 | OrcaRouter | https://www.orcarouter.ai/blog/mistral-large-4-visual-grounding-eval | Mistral 51st of 73 Roboflow overall |
| 🌐 | Fortune | https://fortune.com/2026/11/26/global-businesses-open-weight-ai/ | 89% US enterprise on Chinese open-weight |
| 🌐 | People's Daily EN | http://en.people.cn/n3/2026/1127/c90000-20523834.html | China open-source state media framing |
| 🌐 | thenextweb | https://thenextweb.com/news/deepseek-super-agent-open-source-coding-agent | dsh-superagent MIT Nov 1 |
| 🌐 | helpnetsecurity | https://www.helpnetsecurity.com/2026/11/02/deepseek-dsh-superagent/ | dsh-superagent details |
| 🌐 | HN | https://news.ycombinator.com/item?id=50334038 | China AI export controls HN thread |
| 🇯🇵 | Nikkei | https://www.nikkei.com/article/DGXZQOGN232LV0T21C26A1000000/ | Huang reinstatement; JP business perspective |
| 🇯🇵 | Yahoo Japan | https://news.yahoo.co.jp/articles/7ad1c47246368598936179c186bfb6537aa5afe7 | Huang reinstatement + Anthropic IPO |
| 🇯🇵 | Nikkei X Tech | https://xtech.nikkei.com/atcl/nxt/column/18/00001/12197/ | Charismatic CEO dependency risk |
| 🇯🇵 | Zaikei | https://www.zaikei.co.jp/article/20261126/879253.html | Congressional investigation of Trump intervention |
| 🇯🇵 | Chosun JP | https://www.chosunonline.com/site/data/html_dir/2026/11/24/2026112480009.html | Huang: "honored to return" |
| 🇯🇵 | note.com | https://note.com/sugerpowder/n/na9c8cccdb2b8 | Weekly AI news Nov 2-8; China strategy |
| 🇯🇵 | Zenn | https://zenn.dev/t_tokunaga/articles/2026-07-10-china-llm-api-inference-economics | Chinese LLM API inference economics |
| 🇯🇵 | Zenn | https://zenn.dev/kent_kamome/articles/4955d3f10940f9 | Chinese AI for JP enterprise |
| 🇯🇵 | ai-souken.com | https://www.ai-souken.com/article/chinese-ai-model-overview | Japanese overview of Chinese AI models |
| 🇨🇳 | Juejin | https://juejin.cn/post/7711176736180830223 | GLM-5.4 launch; Loop Transformer details |
| 🇨🇳 | Juejin | https://juejin.cn/post/7711659559320846371 | Z.ai Loop Transformer architecture analysis |
| 🇨🇳 | Zhihu | https://zhuanlan.zhihu.com/p/2108218154220634432 | GLM-5.4 Loop Transformer deep dive |
| 🇨🇳 | Zhihu | https://zhuanlan.zhihu.com/p/2108493387246719055 | AI daily digest Nov 24 |
| 🇨🇳 | Sina Finance | https://finance.sina.com.cn/roll/2026-11-14/doc-iniysrce7356371.shtml | DeepSeek API <8% of OpenAI price |
| 🇨🇳 | Sina Finance | https://finance.sina.com.cn/roll/2026-11-23/doc-inizszee2269294.shtml | DS V4.1 Flash #1 usage 30 weeks |
| 🇨🇳 | Sina Finance | https://cj.sina.com.cn/articles/view/4064535506/f243e3d207201ijyq | Congress Dec 1/3 hearings for Huang |
| 🇨🇳 | 21st Century Business Herald | https://www.21jingji.com/article/20261125/herald/0e7211bcf91a7d9509c46e84ab90bceb.html | Huang return supply chain analysis |
| 🇨🇳 | Sohu | https://www.sohu.com/a/1107029581_313745 | Zhihu+DeepSeek content partnership |
| 🇨🇳 | CNBLOGS | https://www.cnblogs.com/vibecodinghuanzhe/p/23375880 | DeepInfer dual NVIDIA/Ascend support |
| 🇨🇳 | Juejin | https://juejin.cn/post/7696060856838750243 | October open-source model survey |
| 🇨🇳 | Jumohub | https://www.jumohub.com/leaderboards/open_source/ | CN leaderboard Nov 27 |
| 🇨🇳 | Epochtimes | https://www.epochtimes.com/gb/26/11/23/n14893941.htm | "China AI compute predicament unresolved" |
| 🇨🇳 | People's Daily EN | http://en.people.cn/n3/2026/1127/c90000-20523834.html | State media open-source framing |

**Polymarket:**
| Market Title | Odds | Volume | URL |
|-------------|------|--------|-----|
| US removes public access to major Chinese AI model in 2026 | Yes ~10% | $109K | https://polymarket.com/event/us-government-removes-public-access-to-a-major-chinese-ai-model-in-2026-20260703203328223 |

---

## Stats Block

```
├─ 🟠 Reddit: 0 (excluded per topic instructions)
├─ 🔵 X: 0 (excluded per topic instructions)
├─ 🔴 YouTube: 0 (not searched)
├─ 🟢 HN: 1 story | active discussion on China AI export controls
├─ 🟣 TikTok: 0 (excluded)
├─ 🩷 Instagram: 0 (excluded)
├─ 🦋 Bluesky: 0 (OK per source health; no posts surfaced via WebSearch)
├─ 📊 Polymarket: 1 market │ $109K volume
├─ 🌐 Web: 38 pages │ 🇯🇵 9 │ 🇨🇳 13
└─ 🗣️ Top voices: Jensen Huang (Nvidia), Trump, Thune/Wicker (NDAA), Chuck Schumer | Z.ai/Zhipu AI, DeepSeek, Zhihu
```

---

## Out of Scope but Notable

- **Anthropic IPO preparations** (mentioned in Yahoo Japan): Out of scope (US frontier lab product news), but Anthropic's IPO trajectory is becoming a geopolitical signal about closed-source lab dominance vs. Chinese open-weight commoditization. Worth watching in a separate topic.
- **DeepSeek dsh-superagent** (Nov 1): Crosses into agent-harnesses territory; coding agent watching team chats, aimed at Claude Code. 11.5K stars. Included here because it's a DeepSeek open-source release.

---

## Data Gaps

- **Bluesky**: Source health marked OK; WebSearch returned no on-topic Bluesky posts for this topic this week. Zero entries in table.
- **Reddit**: Excluded per topic instructions.
- **YouTube**: No targeted search performed; likely has coverage of Huang scandal/reinstatement.
- **TikTok/Instagram**: Excluded per topic instructions.
- **MOFCOM final catalogue**: Closed Nov 15 for comments; no final version surfaced — gap in Chinese regulatory tracking.
- **Nvidia China chip shipment status post-reinstatement**: It is unclear whether Huang reinstatement restores China chip sales or whether the halt remains in effect; no official announcement found.
- **Coverage estimate**: ~82% — strong coverage of English + CN sources; JP coverage solid on Huang/reinstatement but light on model-specific JP community analysis; Bluesky zero; YouTube zero.

---

## Key Quotes

> "We have to protect our geniuses" — Donald Trump, on reinstating Jensen Huang (CNBC, Nov 23) — https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html

> "新たな産業革命が始まる時期にエヌビディアに戻ることができ、光栄だ" ("I am honored to return to Nvidia at the dawn of a new industrial revolution") — Jensen Huang (Chosun Japan, Nov 24) — https://www.chosunonline.com/site/data/html_dir/2026/11/24/2026112480009.html

> "黄仁勋回归，但合规总监改向董事会汇报，其权威受到约束" ("Huang returned, but the compliance officer now reports to the board — his authority is constrained") — 21st Century Business Herald (CN, Nov 25) — https://www.21jingji.com/article/20261125/herald/0e7211bcf91a7d9509c46e84ab90bceb.html

> "DeepSeek联网搜索API价格不到OpenAI、Claude的8%" ("DeepSeek web search API at less than 8% of OpenAI/Claude pricing") — Sina Finance (CN, Nov 14) — https://finance.sina.com.cn/roll/2026-11-14/doc-iniysrce7356371.shtml

> "GLM-5.4は首款Loop Transformer旗舰模型，瞄准'泛Coding'方向" (GLM-5.4 is the first Loop Transformer flagship, targeting generalized coding) — Juejin (CN, Nov 23) — https://juejin.cn/post/7711176736180830223

> "It's not just about chips anymore — the Huang affair has made the AI race as much about personnel and governance as it is about hardware" — BNN Bloomberg (Nov 25) — https://www.bnnbloomberg.ca/business/artificial-intelligence/2026/11/25/jensen-huangs-return-to-nvidia-fuels-washington-fight-over-chinas-chip-access/

> "知乎通过丽思行深基金间接投资DeepSeek1.5亿元人民币" ("Zhihu invested 150M RMB in DeepSeek through the Lisi Xingshen Fund") — Sohu (CN, Nov 27) — https://www.sohu.com/a/1107029581_313745

> "ファン氏の復帰でNVIDIAが『カリスマ経営者依存』の構造的リスクを抱えることが浮き彫りになった" ("Huang's return highlights Nvidia's structural risk of charismatic CEO dependency") — Nikkei X Tech (JP, Nov 23) — https://xtech.nikkei.com/atcl/nxt/column/18/00001/12197/
