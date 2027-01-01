# Open Models & Geopolitics — Daily Briefing
**Date:** 2027-01-01
**Query type:** GENERAL
**Sources:** Web (global), Web (Japan), Web (China), BenchLM, AirReleaseTracker, SCMP, Chip Dispatch, Mistral, VOA Chinese, CSDN, Juejin, Smzdm, Huxiu, Qiita, Gihyo.jp

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Reddit | — | — | Excluded per instructions |
| X/Twitter | — | — | Excluded per instructions |
| Hacker News | — | — | No HN data this pass |
| Bluesky | — | — | Search returned no direct posts |
| Polymarket | 2 markets | ~$110K vol | Resolved market monitoring |
| Web (global) | 62 pages | — | 🌐 WebSearch + WebFetch |
| Web (Japan) | 7 pages | — | 🇯🇵 Qiita, Gihyo.jp, PC Watch, Livedoor, Hashout, GIGAZINE |
| Web (China) | 14 pages | — | 🇨🇳 CSDN, Juejin, Smzdm, Huxiu, VOA Chinese, Sohu, 21 Caijing, Eastmoney, Tencent News |

---

## Synthesized Findings

### 1. [new] Export Controls Modernization Act (ECMA) Takes Effect January 1, 2027

**Claim:** ECMA became US law January 1 without Trump's signature; Blackwell-class chips now fully banned from China; $1.2M fines per violation; codifies Nov 2026 BIS IFR into permanent statute.

**Evidence:**
- Passed 331–0 in House (Dec 21), unanimous Senate (Dec 20); Trump declined to sign Dec 27
- **Restricted chips** (21,000+ TPP, ~Blackwell tier): zero licenses permitted to China; complete prohibition
- **Covered chips** (12M–21K TPP): case-by-case licensing for China-linked customers
- **Remote access**: 12M TPP threshold — cloud providers must now license Chinese access to US-jurisdiction compute
- **Penalties**: civil fines 4× to $1.2M per violation; criminal statute of limitations 5yr → 10yr
- **AI Model Extraction Attackers List**: new designee list for adversarial extraction actors
- Existing operators: must obtain licenses by February 17, 2027
- Nvidia not expected major earnings impact: already excluded China data centers from Q4 guidance; H200 still permitted under current rules

**Platforms:** Chip Dispatch, Legal500, Chipsact.com, AgentBreaking, IBTimes, VLSI.kr, Particle News, CBSnews, Yahoo News

Sources: https://chipsact.com/export-controls-modernization-act/ | https://chipdispatch.com/articles/congress-votes-3310-to-hardwire-ai-chip-export-controls-into-law | https://agentbreaking.com/blog/export-controls-modernization-act-2026-ai-chip-rules-dec28 | https://www.legal500.com/intelligence/global/government-public-sector/congress-codifies-ai-chip-export-controls-what-the-export-controls-modernization-act-of-2026-means-for-chip-exporters-data-centers-and-their-customers | https://chipdispatch.com/articles/penalties-jump-to-1-2-million-as-ai-chip-export-law-takes-effect-without-trump-s | https://mx.ibtimes.com/us-china-ai-chip-export-ban-10104

---

### 2. [new] China Weighs Rare Earth Export Ban; Trade Truce Extended to July 10

**Claim:** China considering broad rare earth restrictions (incl. outright ban) in retaliation for ECMA; trade truce extended from Jan 10 to July 10, 2027; no final decision yet.

**Evidence:**
- Dec 23: Reuters cited two sources — China considering rare earth restrictions possibly including outright ban
- China controls ~91% global rare earth refining; materials essential for chips, aircraft, phones (few near-term substitutes)
- China MFA Dec 21: "resolute measures to firmly safeguard its own sovereignty, security, and development interests"
- China MofCOM Dec 22: US law "harms commercial interests of US chip, cloud service and software companies"
- Trade truce extended: Jan 10 expiry → July 10, 2027 (six months, fragile)
- China strategy: "先輕後重" (Bloomberg) — "light first, then escalate"; rare earth not the only lever
- Prior restriction: China restricted 7 of 17 rare earth elements in April 2025 during Trump tariffs
- 🇨🇳 Chinese community framing: "封锁反而成了催化剂" ("the blockade has become a catalyst") — Sina

Sources: https://superpowerdaily.com/posts/china-is-weighing-a-rare-earth-export-ban-in-response-to-us-ai-chip-curbs-reuters-says | https://www.outlookindia.com/international/us-ai-chip-ban-china-ecma-2026-law-donald-trump-rare-earth-export-ban-us-china-trade | https://www.ctol.digital/news/us-china-ai-chip-rare-earth-ban-asml-nvidia-export-controls-2027/ | https://udn.com/news/story/6811/9972884 | https://www.sina.cn/weibo/detail/5379142016303945.html

---

### 3. [update] GLM-5.4 Open Weights Released December 23 — 754B Loop Transformer, Custom License

**Claim:** Z.ai released GLM-5.4 open weights Dec 23; 754B Loop Transformer; license threshold dropped from $100B → $10B within 24 hours of release; community notes over-reasoning bug; BenchLM #9 (66.1).

**Evidence:**
- Dec 23: `zai-org/GLM-5.4` on HuggingFace; MXFP8 variant 780GB; BF16 variant 1.5TB
- **Architecture**: 78 stored layers; 28 shared middle layers run twice per forward pass → 106 effective layers; context 1M tokens
- **License change**: Z.ai set $100B MaaS revenue threshold for security review, then silently lowered to $10B within 24 hours
- 🇨🇳 Chinese community: "开源许可正在从法律文本变成竞争工具" ("open-source licensing is becoming a competitive tool") — smzdm.com
- Self-hosting minimum: 4× Nvidia GB300, 8× B300, or 8× AMD MI350X/MI355X — 780GB floor
- Compatible with Huawei Ascend 950DT and Alibaba T-Head Zhenwu M890
- Community optimization: RadixArk mixed-precision compresses 705GB → 384GB
- **Reasoning bug (🇯🇵 Qiita + 🇨🇳 CSDN confirmed independently)**: max setting causes 480-second internal thought loop without output
  - 🇯🇵 Quote: "GLM-5.4のmax設定は1.85秒〜3.17秒で思考ストリームを返し始めたものの、そのまま480秒（8分）連続で内部思考だけを出力し続けました" ("max setting returned thought stream then output only internal thinking for 8 minutes straight") — @whitemarshall on Qiita (https://qiita.com/whitemarshall/items/c90d3fdbbb955f82ebd2)
  - 🇨🇳 Chinese CSDN confirms: "能看截图了，就是想得有点多" ("it can read screenshots now, but it thinks a bit too much") — https://blog.csdn.net/luwei42768/article/details/171245960
- Cost advantage: $0.022 vs Claude Sonnet 5.6's $0.060 per dashboard generation (3× savings when working correctly)
- BenchLM: #9 open-weight at 66.1 (previously unlisted at this version)
- 🇯🇵 Gihyo.jp frames as "inference deepening without parameter increase" — "パラメータ数を増やさず推論を深化"

Sources: https://freshsynapse.com/articles/glm-5-4-open-weights-2026-12-24/ | https://cellcog.ai/blog/glm-5-4/ | https://gihyo.jp/article/2026/12/glm-5-4 | https://qiita.com/whitemarshall/items/c90d3fdbbb955f82ebd2 | https://post.smzdm.com/p/arzz4wng/ | https://blog.csdn.net/luwei42768/article/details/171245960 | https://www.huxiu.com/article/4916913.html | https://blog.csdn.net/CSDNzhizunbao/article/details/171294485

---

### 4. [new] Mistral 5 Flash + Nano Preview Released December 17 (NemoChonks) — Nvidia Partnership

**Claim:** Mistral released two open-weight previews Dec 17 (Flash 422B/24B active, Nano 95B/7B) built jointly with Nvidia; Flash scores 40 on AA Intelligence Index — just 1 point behind DeepSeek V4.1 Flash; became top non-Chinese open-weight model.

**Evidence:**
- Dec 17: `mistralai/NemoChonk-Flash-422B-A24B-Preview` on HuggingFace (258.3GB, 13 shards)
- **Flash** (422B/24B active MoE): $0.21/$0.60 per M input/output; AA Intelligence Index 40.4; BenchLM #2 (75.1)
- **Nano** (95B/7B active): runs on single Nvidia Hopper GPU; $0.105/$0.30 per M tokens
- License: Mistral Ecosystem Open-Weight 5 (modified MIT; "free unless you make a lot of money from them")
- Built jointly with NVIDIA under "Nemotron Coalition" — explains NemoChonks name
- Flash performance: 68% win rate over Kimi K3.1 Pro; 64% win rate over DeepSeek V4.1 Flash-1214 (Mistral-reported)
- Independent: Mistral 5 Flash "trails DeepSeek by one point in independent test at nearly identical cost" — IBTimes
- OutsideChina: Flash is "top open-weights model developed outside China in Artificial Analysis Intelligence Index"
- Multimodal: text + image inputs; 1M context; 256K output tokens; function calling, structured outputs
- Available in Mistral Vibe app to all paid users
- 🇯🇵 GIGAZINE Dec 18: Strata developer toolkit added support same day; "performance comparable to Claude Haiku 5.5"

Sources: https://mistral.ai/news/mistral-5/ | https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview | https://tech-insider.org/mistral-5-flash-nano-open-weights-nvidia-422b-95b-0-21-per-million/ | https://casrai.org/news/mistral-5-nano-flash-open-weight-previews-nvidia-2026 | https://officechai.com/ai/mistral-5-flash-becomes-the-top-open-weights-model-developed-outside-china-in-artificial-analysis-intelligence-index/ | https://mx.ibtimes.com/mistral-5-flash-deepseek-test-6759 | https://gigazine.net/gsc_news/en/20261218-mistral-5-flash-nano/

---

### 5. [new] Kimi K3.2 Flash Released December 22 — API Only, No Open Weights Yet

**Claim:** Moonshot AI released Kimi K3.2 Flash (first Flash model) Dec 22; $0.30/$1.20 per M tokens; no size disclosed; weights announced but not available; deployed across Kimi product suite.

**Evidence:**
- Dec 22: available in Kimi Work, Kimi Code, Kimi.ai, Kimi app
- Pricing: $0.30/$1.20 per M input/output tokens
- Context: 1M tokens; multimodal (text + images + video)
- No parameter count published; no official model card as of Dec 28
- Weights announced as "coming" but no HuggingFace repo as of Dec 28
- Reasoning effort: Low/Medium/High/Xhigh/Max
- 🇨🇳 Context: Wenxuecity reported Moonshot model release delayed due to BIS compute restrictions; K3.2 Flash is the first post-delay delivery

Sources: https://felloai.com/kimi-k3-2-flash/ | https://www.yottalabs.ai/post/kimi-k3-2-flash-size-open-weights-pricing-hardware-requirements | https://aireleasetracker.com/model/moonshot/kimi-k3.2-flash | https://cheapestinference.com/blog/kimi-k3-2-flash/ | https://www.wenxuecity.com/news/2026/12/01/126852043.html

---

### 6. [update] Huawei Ascend 960DT on Track for Q1 2027; Eric Xu Confirms 2027 Training Shift; Nvidia China Share Falls to 34%

**Claim:** SCMP: Huawei rotating chair Eric Xu confirmed major training infrastructure shift to Ascend SuperPoD in 2027; 960DT on track for Q1 2027 (3 quarters ahead of schedule); Nvidia China data-center AI share fell to 34% vs Huawei 28% in H1 2026.

**Evidence:**
- Eric Xu Zhijun (Huawei rotating chair): "Starting from next year, a lot of AI model training will be based on SuperPoD or SuperCluster based on Ascend 950DT"
- Nvidia China data-center AI chip share: 34% in H1 2026 (down from 55% in 2025); 678K units shipped, down 44% YoY
- Huawei: 572K accelerators shipped H1 2026 (up from ~300K); 28% share — gap with Nvidia now 6 percentage points
- 1,000+ Atlas SuperPoD units deployed; 370+ enterprise customers
- **Ascend 960DT** (training): Q1 2027 (3 quarters ahead of schedule); 2 PFLOPS FP8, 288GB HBM, 9.6 TB/s bandwidth, 2.2 TB/s interconnect; supports MXFP8, HiF4, FP4
- **Ascend 960PR** (inference): Q3 2027 (1 quarter ahead); FP4 performance "doubles expectations"
- Huawei target: 10T-parameter Chinese AI models by 2027 on Ascend
- 🇨🇳 Juejin framing: "国产算力拐点已至" ("domestic computing power inflection point has arrived") — https://juejin.cn/post/7699033523931398170
- 🇨🇳 Sohu: "DeepSeek示范换挡昇腾，国内巨头可以抄作业了" ("DeepSeek shows how to switch to Ascend — domestic giants can copy the homework")

Sources: https://www.scmp.com/tech/big-tech/article/3367955/china-see-major-shift-huawei-ai-model-training-2027-rotating-chair | https://www.scmp.com/tech/big-tech/article/3367832/huawei-quickens-ai-chip-pace-promises-next-entrant-3-quarters-early | https://wccftech.com/huawei-ascend-960dt-980-roadmap-q1-2027-outpace-nvidia-rubin/ | https://mlq.ai/news/huawei-pulls-forward-ascend-960-roadmap-as-it-targets-million-processor-ai-systems/ | https://chipdispatch.com/articles/34-nvidia-s-china-ai-chip-share-slips-as-domestic-training-ramps | https://chipdispatch.com/articles/huawei-forecasts-10t-parameter-chinese-ai-models | https://juejin.cn/post/7699033523931398170 | https://timeline.sohu.com/news/456FmqM7Nc

---

### 7. [update] DeepSeek V4.1 Pro: Expected Late January / Pre-Spring Festival; V4.1 Flash-1214 Maintains BenchLM #1

**Claim:** DeepSeek V4.1 Pro still unreleased January 1; multiple trackers forecast late January or early February (before Spring Festival); V4.1 Flash-1214 maintains BenchLM open-weight #1 at 79.3.

**Evidence:**
- V4.1 Pro: no official announcement, no model ID, no pricing
- Tracker (low confidence): Jan 23 estimate based on 40-day cadence
- "Pre-Spring Festival" timeline cited by multiple analysts; Spring Festival 2027 = ~Jan 29
- Auxiliary model routing added to harness hinting at imminent launch
- V4.1 Flash-1214 (MIT): BenchLM #1 open-weight 79.3; #14 overall; gap to Mistral 5 Flash now 4.2 points (was wider)

Sources: https://stealthmodels.com/deepseek-v4-1-pro | https://waifuai.github.io/llm-countdowns/deepseek/deepseek-v4-1-pro/ | https://news.aibase.com/flash/348266122363526701 | https://benchlm.ai/best/open-source

---

**Still true** (ongoing threads with no new facts since Dec 18):

- **deepseek-250b-ipo-shanghai** [#9]: $250B valuation; Feb 6, 2027 filing target unchanged; 7-month revenue ¥475M ($70.7M)
- **qwen4-apsara-announcement** / **qwen4-max-api-only-launch**: Qwen4-27B still not released; no ETA; Qwen4-35B-A3B remains only open-weight
- **minimax-m4-cryptanalysis-safety-hold**: MiniMax M4 weights still held; API-only (18+ days past "within a few weeks")
- **china-mofcom-ai-export-controls-draft-oct16**: MOFCOM final catalogue still pending; open-source exempt; promulgation expected early 2027 (possible bundled with Jan DeepSeek R1 anniversary)
- **moonshot-ipo-arrcayman-restructured**: HKEX Q1 2027 IPO; no public prospectus yet; Goldman/CICC/Deutsche underwriters
- **deepseek-v5-huawei-pretraining-plans**: 160K Ascend 950DT plan; Inner Mongolia; still "in selection phase"; unconfirmed
- **huawei-960dt-ahead-of-schedule**: 960DT Q1 2027 confirmed on track (now updated in finding #6)
- **bis-remote-access-rule-nov15**: ECMA now codifies this into permanent statute (see finding #1); Feb 17 deadline
- **polymarket-us-chinese-model-ban**: ~8% Yes; resolves Dec 31, 2026 — now resolved (market closed)
- **us-china-ai-safety-talks-sep24**: Trade truce extended July 10, 2027 (see finding #2)
- **chinese-models-global-share-30pct**: No new data; ~80%+ OpenRouter routing unchanged
- **deepseek-safety-tiered-policy**: L1/L2/L3 framework; no change Dec 18–Jan 1
- **mistral-vibe-medium-35**: Mistral Vibe active; no updates Dec 18–Jan 1
- **glm-6-full-self-training-announced**: GLM-6.0 roadmap unretracted; GLM-5.4 open weights released (see finding #3)
- **double-curtain-us-china-export-controls**: ECMA adds 11th layer (see finding #1)
- **china-domestic-chip-mass-pivot**: No new pivot news beyond Juejin/Sohu Ascend framing in finding #6
- **kimi-k31-official-teaser** / **kimi-k3-weights-open-source**: K3.2 Flash now out (see finding #5); K3.1 Pro BenchLM #5 unchanged
- **mistral-frontier-moe-silent**: Mistral 5 (NemoChonks) released Dec 17 (see finding #4); no flagship since

---

## Cross-Source Patterns

### Pattern 1: ECMA as inflection point → rare earth response → 2025 bifurcation tightens
- **Platforms:** Chip Dispatch, Legal500, IBTimes, Outlook India, CTOL Digital, VOA Chinese, 21 Caijing, Taiwan UDN, Eastmoney
- Signal: ECMA (law + Jan 1) + China rare earth threat + trade truce extension = tightening bifurcation on both sides; each side raising stakes while maintaining partial truce (July 10 deadline is next flashpoint)
- Quote: "Short-term risks involve expansion slowdown and maintenance difficulties rather than overnight business collapse" — VOA Chinese

### Pattern 2: Ascend inflection — training, not just inference
- **Platforms:** SCMP, Chip Dispatch, WCCFTech, Tom's Hardware, Juejin, Sohu
- Signal: Eric Xu's explicit "2027 training shift" statement + 960DT Q1 arrival + Nvidia China share 34% (H1 2026) = Ascend crossover from inference to training is industry-confirmed, not just projected
- Quote: "国产算力拐点已至" ("domestic computing power inflection point has arrived") — Juejin

### Pattern 3: Open-weight licensing as competitive weapon
- **Platforms:** smzdm.com (🇨🇳), freshsynapse.com (🌐), cellcog.ai (🌐)
- Signal: GLM-5.4 license threshold changed from $100B → $10B within 24 hours; "open-source licensing is becoming a competitive tool rather than purely legal framework"
- Implication: Chinese labs moving from Apache/MIT to custom licenses with strategic carve-outs for large enterprise competitors

### Pattern 4: French-Chinese open-weight convergence vs US-Chinese bifurcation
- **Platforms:** Mistral, Officechai, IBTimes, gihyo.jp (🇯🇵)
- Signal: Mistral 5 Flash (FR/Nvidia) now sits 1 point behind DeepSeek V4.1 Flash-1214 on AA index; GLM-5.4 on Mistral EU cloud; EU open-weight infra increasingly co-produced with Chinese lab architectures while US chips (Nvidia) power Mistral's NemoChonks

---

## Per-Platform Tables

**Web:**

| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | Chip Dispatch | https://chipdispatch.com/articles/congress-votes-3310-to-hardwire-ai-chip-export-controls-into-law | ECMA 331-0 passage; $1.2M fines; Jan 1 effective |
| 🌐 | Chipsact.com | https://chipsact.com/export-controls-modernization-act/ | Best ECMA provision summary; Feb 17 deadline |
| 🌐 | Legal500 | https://www.legal500.com/intelligence/global/government-public-sector/congress-codifies-ai-chip-export-controls-what-the-export-controls-modernization-act-of-2026-means-for-chip-exporters-data-centers-and-their-customers | Law firm analysis of ECMA scope |
| 🌐 | AgentBreaking | https://agentbreaking.com/blog/export-controls-modernization-act-2026-ai-chip-rules-dec28 | Trump Dec 27 non-signature announcement |
| 🌐 | Superpowerdaily | https://superpowerdaily.com/posts/china-is-weighing-a-rare-earth-export-ban-in-response-to-us-ai-chip-curbs-reuters-says | Reuters rare earth ban sourcing |
| 🌐 | CTOL Digital | https://www.ctol.digital/news/us-china-ai-chip-rare-earth-ban-asml-nvidia-export-controls-2027/ | Trade truce extension to July 10 |
| 🌐 | OutlookIndia | https://www.outlookindia.com/international/us-ai-chip-ban-china-ecma-2026-law-donald-trump-rare-earth-export-ban-us-china-trade | Combined ECMA + rare earth coverage |
| 🌐 | FreshSynapse | https://freshsynapse.com/articles/glm-5-4-open-weights-2026-12-24/ | GLM-5.4 license $100B→$10B change detail |
| 🌐 | Cellcog.ai | https://cellcog.ai/blog/glm-5-4/ | GLM-5.4 specs, license, API price |
| 🌐 | Xerj.org | https://xerj.org/science/glm-5-4-open-weights | Architecture specs Loop Transformer |
| 🌐 | Mistral.ai | https://mistral.ai/news/mistral-5/ | Official Mistral 5 announcement |
| 🌐 | CASRAI | https://casrai.org/news/mistral-5-nano-flash-open-weight-previews-nvidia-2026 | Mistral 5 policy note |
| 🌐 | Officechai | https://officechai.com/ai/mistral-5-flash-becomes-the-top-open-weights-model-developed-outside-china-in-artificial-analysis-intelligence-index/ | Non-China top open-weight claim |
| 🌐 | IBTimes | https://mx.ibtimes.com/mistral-5-flash-deepseek-test-6759 | 1-point gap Mistral 5 Flash vs DeepSeek |
| 🌐 | FelloAI | https://felloai.com/kimi-k3-2-flash/ | Kimi K3.2 Flash specs |
| 🌐 | Yottalabs | https://www.yottalabs.ai/post/kimi-k3-2-flash-size-open-weights-pricing-hardware-requirements | K3.2 Flash no param count disclosed |
| 🌐 | Benchlm.ai | https://benchlm.ai/best/open-source | Jan 1 rankings; Mistral 5 Flash #2 at 75.1 |
| 🌐 | SCMP | https://www.scmp.com/tech/big-tech/article/3367955/china-see-major-shift-huawei-ai-model-training-2027-rotating-chair | Eric Xu Huawei training shift 2027 |
| 🌐 | SCMP | https://www.scmp.com/tech/big-tech/article/3367832/huawei-quickens-ai-chip-pace-promises-next-entrant-3-quarters-early | 960DT Q1 2027 confirmed |
| 🌐 | WCCFTech | https://wccftech.com/huawei-ascend-960dt-980-roadmap-q1-2027-outpace-nvidia-rubin/ | 960DT/960PR specs |
| 🌐 | Tom's Hardware | https://www.tomshardware.com/tech-industry/artificial-intelligence/huawei-details-ai-accelerator-roadmap-pulls-in-next-generation-ascend-npus-by-quarters-fp4-performance-of-the-ascend-960pr-doubles-expectations | 960PR FP4 doubles expectations |
| 🌐 | Chip Dispatch | https://chipdispatch.com/articles/34-nvidia-s-china-ai-chip-share-slips-as-domestic-training-ramps | Nvidia 34% / Huawei 28% H1 2026 |
| 🌐 | StealthModels | https://stealthmodels.com/deepseek-v4-1-pro | DS V4.1 Pro pre-Spring Festival timing |
| 🌐 | Shattered.io | https://shattered.io/deepseek-250-billion-ipo-valuation-shanghai-star-market-february-6-filing-dec-11/ | DeepSeek IPO Feb 6 filing |
| 🌐 | Mistral.ai | https://mistral.ai/news/mistral-crash-dynamics/ | Crashtral open weights Jan 2027 |
| 🇯🇵 | Qiita | https://qiita.com/whitemarshall/items/c90d3fdbbb955f82ebd2 | GLM-5.4 vs Claude Sonnet 5.6; 8-min reasoning bug |
| 🇯🇵 | Gihyo.jp | https://gihyo.jp/article/2026/12/glm-5-4 | JP tech press: Loop Transformer architecture |
| 🇯🇵 | PC Watch | https://pc.watch.impress.co.jp/docs/news/2167519.html | JP press: 744B model "2T-3T class" claim |
| 🇯🇵 | Livedoor | https://news.livedoor.com/article/detail/33141438/ | JP news: GLM-5.4 open-weight as free release |
| 🇯🇵 | Hashout.jp | https://hashout.jp/ai/16857/ | JP community: 1-month delay narrative |
| 🇯🇵 | GIGAZINE | https://gigazine.net/gsc_news/en/20261218-mistral-5-flash-nano/ | Mistral 5 Flash; Strata dev support |
| 🇯🇵 | ai-revolution.co.jp | https://ai-revolution.co.jp/media/china-ai-export-control-draft/ | MOFCOM draft analysis for JP enterprises |
| 🇨🇳 | CSDN | https://blog.csdn.net/luwei42768/article/details/171245960 | GLM-5.4 "thinks too much" review |
| 🇨🇳 | CSDN | https://blog.csdn.net/CSDNzhizunbao/article/details/171294485 | GLM-5.4 "within 5% of Opus 5.5" |
| 🇨🇳 | CSDN | https://blog.csdn.net/chunmiao3032/article/details/173057234 | Deployment guide 780GB model |
| 🇨🇳 | Smzdm | https://post.smzdm.com/p/arzz4wng/ | License-as-competitive-tool framing |
| 🇨🇳 | Smzdm | https://post.smzdm.com/p/a4qqnz2l/ | GLM-5.4 specs + ModelScope availability |
| 🇨🇳 | Huxiu | https://www.huxiu.com/article/4916913.html | Skepticism on 2T-3T performance claim |
| 🇨🇳 | Juejin | https://juejin.cn/post/7699033523931398170 | Ascend inflection point; Nvidia 34% |
| 🇨🇳 | Sohu | https://timeline.sohu.com/news/456FmqM7Nc | "Copy the homework" Ascend adoption framing |
| 🇨🇳 | Sohu | https://timeline.sohu.com/news/5mfZ1L0jHJ | Huawei Ascend ¥47B investment |
| 🇨🇳 | VOA Chinese | https://www.voachinese.com/a/what-to-know-about-how-new-us-chip-export-curbs-would-impact-china-and-the-world-20261230/8241848.html | ECMA China impact analysis |
| 🇨🇳 | VOA Chinese | https://www.voachinese.com/a/year-ender-beyond-chip-export-controls-how-congress-seeks-to-reshape-us-china-si-competition-20261225/8240074.html | US Congress AI agenda beyond ECMA |
| 🇨🇳 | 21 Caijing | https://m.21jingji.com/article/20261229/herald/b7c9b37c173d6bcbbc31bc0f73c64429.html | Post-ECMA US Congressional agenda |
| 🇨🇳 | Taiwan UDN | https://udn.com/news/story/6811/9972884 | Bloomberg "先輕後重" retaliation analysis |
| 🇨🇳 | Eastmoney | https://caifuhao.eastmoney.com/news/20261222075335112451660 | China counter-options: rare earth + equipment maintenance |
| 🇨🇳 | Tencent News | https://news.qq.com/rain/a/20261016A0E5RS00 | MOFCOM draft: what's in vs out |
| 🇨🇳 | Sina | https://www.sina.cn/weibo/detail/5379142016303945.html | "Blockade as catalyst" framing |
| 🇨🇳 | Wenxuecity | https://www.wenxuecity.com/news/2026/12/01/126852043.html | BIS caused Zhipu/Moonshot model delays |
| 🇨🇳 | OFweek | https://mp.ofweek.com/ai/a956714887677 | "Policy + competition squeeze" Ascend analysis |
| 🇨🇳 | Zhihu (blocked) | https://zhuanlan.zhihu.com/p/2048464721083470807 | CN model landscape comparative (HTTP 403) |

---

## Stats Block

```
├─ 🟠 Reddit: 0 threads (excluded)
├─ 🔵 X/Twitter: 0 posts (excluded)
├─ 🔴 YouTube: 0 videos (not searched)
├─ 🟢 HN: 0 stories (not searched)
├─ 🟣 TikTok: 0 videos (not searched)
├─ 🩷 Instagram: 0 reels (not searched)
├─ 🦋 Bluesky: 0 posts (search returned no direct posts)
├─ 📊 Polymarket: 2 markets | ~$110K vol (polymarket-us-chinese-model-ban resolved Dec 31)
├─ 🌐 Web: 62 pages | 🇯🇵 7 | 🇨🇳 14
└─ 🗣️ Top voices: @whitemarshall (Qiita), Eric Xu (Huawei rotating chair), Reuters sources (rare earth), VOA Chinese
```

---

## Out of Scope but Notable

- **Grok 5 (SpaceXSI, Dec 31)**: Closed-source US frontier model released New Year's Eve. Excluded — US frontier, not open-source/geopolitics driver. Could shift Polymarket "Chinese company #1 AI model" odds for 2027.
- **ECMA creates "AI Model Extraction Attackers List"**: This new designee list has no precedent in export control law — could be used to target open-weight distillation actors. Worth tracking as potential new mechanism against Chinese open-weight proliferation (distinct from chip controls).
- **Huawei Ascend 980 (leaked)**: SCMP coverage mentions Ascend 980 alongside 960DT; specs suggest bandwidth-over-compute architecture. Not confirmed for 2027. Potential paradigm shift if 980 targets inference at scale distinct from training. Sources: https://migovi.com/en/huawei-ascend-960dt-ascend-980-bang-thong/

---

## Data Gaps

- **Bluesky**: No structured retrieval; WebSearch found no substantive posts on this topic
- **HN / Reddit**: Excluded per instructions (Reddit) or not queried (HN); HN likely has significant discussion on ECMA that is missing
- **Polymarket**: Markets for 2026 Chinese AI model rank (Dec 31 resolution) — outcome data not yet available; "US removes public access to Chinese AI" resolved ~8% Yes
- **Zhihu**: HTTP 403 on target article; partial coverage via search snippets only
- **CSDN**: One article URL returned HTTP 521; partial coverage
- **DeepSeek V5 / V4.1 Pro timing**: No official information; tracker-only speculation
- **GLM-5.4 independent benchmarks**: Z.ai claims based on 30B ablation study; no third-party flagship benchmarks yet
- **DuckDuckGo HTML endpoint**: Both JP and CN passes returned CAPTCHA; fell back to WebSearch
- **last30days skill**: Skill not available in this run environment; direct WebSearch/WebFetch substituted; social media pass (Reddit/HN/TikTok/Instagram) largely missing
- **Estimated coverage:** ~68% (strong on ECMA, GLM-5.4, Mistral 5, Huawei Ascend; missing social media signals, Reddit/HN discussion, Polymarket resolution data, official DeepSeek/Qwen updates)

---

## Key Quotes

> "Starting from next year, a lot of AI model training will be based on SuperPoD or SuperCluster based on Ascend 950DT." — Eric Xu Zhijun (Huawei rotating chair), SCMP ([link](https://www.scmp.com/tech/big-tech/article/3367955/china-see-major-shift-huawei-ai-model-training-2027-rotating-chair))

> "GLM-5.4のmax設定は1.85秒〜3.17秒で思考ストリームを返し始めたものの、そのまま480秒（8分）連続で内部思考だけを出力し続けました" ("GLM-5.4's max setting began returning thought stream in 1.85–3.17s, then output only internal thinking for 8 minutes straight") — @whitemarshall on Qiita ([link](https://qiita.com/whitemarshall/items/c90d3fdbbb955f82ebd2))

> "開源許可正在從法律文本變成競爭工具" ("Open-source licensing is becoming a competitive tool rather than purely a legal framework") — smzdm.com community discussion on GLM-5.4 license change ([link](https://post.smzdm.com/p/arzz4wng/))

> "国产算力拐点已至" ("The domestic computing power inflection point has arrived") — Juejin, on DeepSeek 160K Ascend order and Nvidia China share fall ([link](https://juejin.cn/post/7699033523931398170))

> "封锁反而成了催化剂，中国算力正加速构建自己的底座" ("The blockade has become a catalyst — China's computing power is accelerating construction of its own foundation") — Sina Weibo ([link](https://www.sina.cn/weibo/detail/5379142016303945.html))

> "China will take resolute measures to firmly safeguard its own sovereignty, security, and development interests" — China MFA spokesperson Guo Jiakun, Dec 21, on ECMA

> "Mistral 5 Flash becomes the top open-weights model developed outside China in Artificial Analysis Intelligence Index" — Officechai ([link](https://officechai.com/ai/mistral-5-flash-becomes-the-top-open-weights-model-developed-outside-china-in-artificial-analysis-intelligence-index/))
