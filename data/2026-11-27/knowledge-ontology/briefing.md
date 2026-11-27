# Knowledge Ontology & Agent Memory — Daily Briefing
**Date:** 2026-11-27
**Query type:** GENERAL
**Sources:** Web (global), Web (Japan), Web (China), Hacker News, GitHub releases, arXiv

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 5 stories (carried) | ~350+ pts, ~200+ comments | HN:50411467, 50402212, 49581240, 49508317, 49945933 — no new posts Nov 25-27 |
| Web (global) | 22 pages | — | 🌐 arXiv, GitHub, blogs, news |
| Web (Japan) | 11 pages | — | 🇯🇵 Qiita ×6, Zenn ×5; DDG HTML CAPTCHA-blocked |
| Web (China) | 8 pages | — | 🇨🇳 53AI ×3, Juejin ×3, CSDN ×1, other ×1 |

---

## Synthesized Findings

### 1. [new] MAPE: Automatic Memory Design via Program Evolution — +12% at 35% cost

**Claim:** MAPE (arXiv:2611.17068, Nov 12) automatically evolves whole agent memory programs from minimal seeds, discovering two reusable patterns; achieves +12% accuracy over manual baselines at 35% serving cost.

**Evidence:**
- **Framework:** standardized lifecycle interface + iterative diagnosis-proposal loop; treats memory as an evolvable program, not a hand-designed component
- **Pattern 1 — Raw-conversation retention:** preserves granular details that summaries omit; serves as retrievable evidence at query time
- **Pattern 2 — Query-Routed Scaffolding (QRS):** routes each query to intent-specific scaffold combining targeted extraction + deterministic computation + deliberation
- **QRS transplant:** applied to 5 human-designed memory systems → accuracy improves in every case
- **Benchmarks:** LoCoMo and LongMemEval; +12% absolute accuracy over manually designed baselines; 35% of serving cost
- Code: [GitHub/ash-ding/MAPE](https://github.com/ash-ding/MAPE)
- Source: [arXiv:2611.17068](https://arxiv.org/abs/2611.17068)

**Platforms:** arXiv 🌐

---

### 2. [new] Procedure Inference as Memory: OKF-indexed episodes cut turns 39%, tokens 69%

**Claim:** "Procedure Inference as Memory" (arXiv:2611.34576) introduces OKF-indexed episodic memory + Procedure Memory that learns reusable decision procedures from episodes, reducing conversational turns by 39% and tokens by 69% over full-history context.

**Evidence:**
- **OKF episodic memory:** organizes recruiter interactions + retrieves via lineage; F1 0.93-0.95 at medium/high preference overlap; 69% fewer tokens vs full-history
- **Procedure Memory:** learns recurring decision patterns via prompted reflection or RL; converts observed patterns into reusable rules
- **PersonaMem-v2 benchmark:** 50.2% vs 48.6% for full-history methods
- **Model efficiency:** GPT-5.6 Luna ≈ GPT-5.4 at lower cost with Procedure Memory
- **Domain:** multi-session hiring assistant; patterns generalize to any multi-session procedural agent
- Source: [arXiv:2611.34576](https://arxiv.org/abs/2611.34576)

**Platforms:** arXiv 🌐

---

### 3. [update] OKF v0.3 Spec: Google adds agent skills + lifecycle fields + standalone org

**Claim:** Google OKF v0.3 (announced Nov 18 on Google Cloud Blog) adds two new agent skills (`okf-generate`, `okf-consume`), a formal extension model, `superseded_by` for safe deprecation, and moves the spec to its own GitHub org. OKF tool v0.9.0 (Nov 21) achieved conformance with this spec.

**Evidence:**
- **`okf-generate`:** writes, updates, migrates, and validates OKF bundles
- **`okf-consume`:** answers questions from bundles while reporting trust tier, freshness, and attestation result
- **`superseded_by`:** deprecated concepts point to replacements; enables safe knowledge migration
- **Extension model:** `x-<producer>-<name>` keys; unknown keys must be preserved by producers
- **OKF Use Cases:** community guides for Avro/Protobuf/OpenAPI integration boundaries
- **Repo moved** from GoogleCloudPlatform to standalone org: [open-knowledge-format/open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format/)
- **Breaking changes:** relative paths resolve from containing file (not bundle root); only current verifications count toward trust tier
- Sources: [Google Cloud Blog](https://cloud.google.com/blog/products/data-analytics/introducing-okf-v0-3), [ITBrief](https://itbrief.news/story/google-updates-open-knowledge-format-with-v0-3-rules), [FDE Interviews analysis](https://fdeinterviews.com/blog/open-knowledge-format-okf-0-3-what-changed)
- 🇯🇵 JP community actively adopting OKF post-v0.3: [Qiita/engchina](https://qiita.com/engchina/items/7afbb3145b7aff0a0e69), [Qiita/hironakamura_ai](https://qiita.com/hironakamura_ai/items/f99ed383f4346d2882d4), [Qiita/ktdatascience](https://qiita.com/ktdatascience/items/70f531ffdaf3aa0a3eeb), [Zenn/finatext](https://zenn.dev/finatext/articles/2ea88e4b1c2e5b), [Zenn/abalol](https://zenn.dev/abalol/articles/0a8d54f1087bad)
- Quote (JP): 「OKFは、MCP が Agent と外部ツールをつなぎ、A2A が Agent 同士をつなぐなら、OKF は Agent が読む知識そのものをファイル化する」/ "If MCP connects agents to tools and A2A connects agents to agents, OKF converts the knowledge agents read into files itself" — Qiita/engchina

**Platforms:** Web 🌐, Qiita 🇯🇵, Zenn 🇯🇵

---

### 4. [update] Cognee v1.6.11: auto-ontology with GLiNER, guidance pruning, model upgrade

**Claim:** Cognee v1.6.11 (Nov 26) adds agent guidance pruning after 20 inactive sessions, shifts default model to gpt-6-luna; v1.6.6 (Nov 4) added conflict review on by default; and Cognee announced auto-ontology (Nov 19) — LLM-free taxonomy learned from customer data using GLiNER.

**Evidence:**
- **v1.6.11 (Nov 26):** Agent guidance filtered after 20 inactive sessions (reduces context bloat); BROAD search 32MB→512MB; Worker process support; Granola connector; default LLM: gpt-5.6-luna → gpt-6-luna; local embeddings: perplexity-ai/pplx-embed-v1-0.6b
- **Auto-ontology (Nov 19):** taxonomy learned from customer's own data; LLM-free extraction using GLiNER; no manual ontology authoring required
- **v1.6.6 (Nov 4):** conflict review on by default — humans pick winning fact when contradictions found
- **OMP PR #6631:** still implementing OMP v0.6 memory object (ongoing)
- Source: [Cognee changelog](https://docs.cognee.ai/changelog)

**Platforms:** Web (GitHub) 🌐

---

### 5. [update] Letta Code v0.34.71: Antigravity CLI workers, still ~1 release/day

**Claim:** Letta Code v0.34.71 (Nov 26) adds Antigravity CLI workers support and multiple stability fixes; cadence maintained at ~1 release/day since the project launched.

**Evidence:**
- v0.34.71 (Nov 26): Antigravity CLI workers; task description recording in traces; Codex model persistence; lifecycle persistence with ListAgents; delta preservation across cache breakpoints; cloud option validation; LLM throttling improvements; image model selection by task type
- v0.34.70 (Nov 23): code comment cleanup, low-value unit test deletion (covered in prior briefing)
- Cadence: ~1 release/day continuously maintained
- Source: [GitHub v0.34.71](https://github.com/letta-ai/letta-code/releases/tag/v0.34.71)

**Platforms:** GitHub 🌐

---

### 6. [new] 🇨🇳 Taobao Live Streaming LLM Wiki + OKF: +39% coding quality, 60%→90% repo accuracy

**Claim:** Alibaba's Taobao Live Streaming team published (53AI, Nov 20) their "LiveX Wiki" agent knowledge base combining LLM Wiki, OKF, and Git, achieving +39.15% coding quality improvement over no knowledge base and +30.1% over vector RAG.

**Evidence:**
- **Different team from Nov 18 Taobao Flash article** (live streaming vs commerce/payments)
- **Architecture:** 3-layer (business domains → scenarios → shared knowledge); YAML frontmatter + Markdown + Git version control
- **Progressive disclosure:** agents read domain/scenario summaries first, drill into implementation chains and dependencies, verify against current code
- **Knowledge production:** humans define boundaries; agents conduct cross-repository investigation; LLM-assisted compilation; human verification of ambiguous findings
- **Results:** +39.15% coding quality vs no KB; +30.1% vs traditional RAG vector DBs; repo location accuracy 60%→90%
- **Key insight:** "Structure accuracy + continuous verification over comprehensive coverage"; this is NOT fully automated — maintenance cost is real
- Source: [53AI Nov 20](https://www.53ai.com/news/RAG/2026112017689.html) 🇨🇳

**Platforms:** 53AI 🇨🇳

---

### 7. [new] 🇨🇳 Alibaba Cloud Bailian Wiki: LLM-ontology-KG for enterprise agents (TODAY)

**Claim:** Alibaba Cloud Bailian Wiki (53AI, Nov 27 — today) is a SOTA knowledge base service that uses an LLM-constructed ontology knowledge graph to connect business objects across documents, achieving 2.83x–4.57x improvement over keyword methods on financial documents.

**Evidence:**
- Automatic topic page generation from enterprise materials (manuals, formulas, tables, code)
- LLM-constructed ontology KG: connects entities ("batch → raw materials → store → product → order") across documents
- Natural language querying: single API call; semantic context maintained
- **Performance vs WeKnora:** video-to-text search +12.01pp; image similarity +7.69pp; 2.83x/4.57x over keyword methods; latency 250-440ms
- Use cases: dairy batch tracking, insurance policy compliance, e-commerce code-to-wiki
- Source: [53AI Nov 27](https://www.53ai.com/news/RAG/2026112769107.html) 🇨🇳

**Platforms:** 53AI 🇨🇳

---

### 8. [update] AgentKG v0.14.1: conversational memory as live queryable KG

**Claim:** AgentKG v0.14.1 (Nov 18) updates the conversational memory-as-KG system with MCP integration; builds on v0.14.0 (Oct 26).

**Evidence:**
- Semantic search, topic clustering, entity tracking, MCP integration; Elastic License 2.0
- Source: [Zenodo](https://zenodo.org/records/24326625)

**Platforms:** Web 🌐

---

**Still true** (ongoing, no new facts):
- #aml-cycle2-results-nov19 — MemoraX still #1; no Cycle 3 announced
- #okf-v090-v3-conformance — v0.9.0 latest tool; spec details expanded in Finding #3 above
- #foundry-iq-ignite-entity-topic-graphs — no new Ignite announcements; Serverless GA still expected Dec 2026
- #hex-40-knowledge-engine — no new updates; public beta ongoing
- #auto-ontology-bench-arXiv-2611-27734 — no new updates
- #decision-context-forge-dc-behavioral-memory — no new updates
- #taobao-flash-ontology-platform — extended by Taobao Live Wiki (different team, same theme)
- #query-routing-survey-semantic-graph-rag — no new updates
- #hn-agent-memory-opentelemetry-debate — HN:50411467 still referenced; no new HN thread Nov 25-27
- #cn-53ai-nebula-graph-ontology-enterprise-nov24 — superseded by Nov 27 Bailian Wiki article as latest 53AI piece
- #agent-micro-kernel-skill-mcp-kg-juejin-nov23 — ongoing
- #ragflow-ontology-service-v1-rc3 — PR #21413 still OPEN; fix PR #22083 addresses separate regression
- #open-memory-protocol-omp-ibm-mozilla — still v0.6 editors' draft; Dec hackathon upcoming
- #mirix-2-provenance-hypergraph — no new updates
- #typegraph-v075-ontology-enforcement — no new updates
- #letta-frontiermemory-1-learning-benchmark — no new updates
- #securegard-ontology-governance-0pct-asr — no new updates
- #graph-mediated-llm-survey-2611-05953 — no new updates
- #cn-53ai-ontology-coding-agents-nov13 — ongoing
- #netflix-operational-kg-quipudb-autorca — no new updates
- #ragflow-v1-ga-agent-native-database — no new updates
- #autoontic-arXiv-2611-15467 — no new updates
- #53ai-4layer-ontology-decision-nov10 — ongoing
- #anthropic-agent-memory-components — ongoing; #dreaming framing cited across community
- #neo4j-ontology-graph-spec — ongoing
- #salesforce-agentforce-memory-policy — no new updates
- #phoenixai-contextbase-unified-context — no new updates
- #openrecall-zk-mcp-memory — no new updates
- #thinker-dependency-keyed-context-cache — no new updates
- #luminaria-memo-human-session-kg — no new updates
- #meld-distributed-memory-protocol — no new updates
- #nornicdb-cognitive-graph-decay — no new updates
- #jitknow-48-ontology-kg-retrieval — no new updates
- #nodes-2026-memmachine-oss — no new updates
- #memory-tax-rag-outperforms-memory — no new updates
- #connected-data-london-2026 — recordings still expected
- #route-to-remember-opsd-hybrid-memory — no new updates
- #oracle-ai-agent-memory-26-8 — no new updates
- #puppygraph-zero-etl-six-hop — no new updates
- #okf-agent-memory-hn-bm25 — v0.9.0 latest; spec background in Finding #3
- #okf-v02-provenance-trust — updated via spec v0.3 (Finding #3)
- #okf-v01-structural-interoperability — ongoing
- #nvidia-auto-ontology-open-source — no new updates
- #hindsight-v120-proprietary-models — no new release detected
- #falkordb-graphrag-sdk-v160-agentic — no new updates
- #memskill-neurips-2026-learnable-memory-skills — no new updates
- #letta-pro-cloud-tier — no new updates
- #cn-53ai-ontology-context-engineering-telecom — extended by Taobao Live Wiki (Nov 20)
- #allegrograph-graphtalker-2-context-management — no new updates
- #grafana-knowledge-graph-ga — no new updates
- #agentkg-v0130-conversational-memory-kg — updated to v0.14.1 (Finding #8)
- #forrester-context-layer-landscape — Q1 2027 Wave in preparation
- #iswc-2026-knowledge-graph-conference — concluded
- #ibm-iswc-2026-agentic-memory-kg — no new updates
- #nodes-2026-conference — concluded
- #graphwise-events-oct-2026 — no new updates
- #nvidia-agent-knowledge-foundation — no new updates
- #langchain-context-rot-deep-agents — no new updates
- #neo4j-context-engine-launch — no new updates
- #past-dev-beam-dolphinbench — no new updates
- #mem0-graph-memory-oss-removed — no new updates
- #bm25-beats-commercial-memory — no new updates
- #context-graph-convergence-enterprise — Taobao Live Wiki + Bailian Wiki add more data points
- #cognee-releases — updated (Finding #4)
- #hindsight-50k-stars — no new release
- #zep-ce-retired-graphiti-open-source — Graphiti v0.32.1 still latest; no new release
- #fabric-iq-ontology-mcp — no new updates
- #zep-v4-context-api-hyperedges — no new updates
- #semantica-oss-graph-native-context — no new updates
- #hindsight-memlake-object-storage — no new updates
- #aml-agent-memory-leaderboard — no new leaderboard cycle
- #benchmark-proliferation-memory — MAPE adds to the method landscape
- #mem0-v2-token-efficiency — no new updates
- #databricks-genie-ontology — no new post-Nov 21 updates
- #cn-53ai-ontology-kg-world-model-path — extended by Nov 20 + Nov 27 articles
- #dell-ai-platform-kg-semantic-layer — no new updates
- #jp-devio2026-4-layer-context-stack — no new updates
- #jp-ontology-for-data-engineers-zenn — no new updates
- #jp-graph-infra-ai-agents-index-free — no new updates
- #cn-ontology-strategic-return — strengthened by Nov 27 Bailian Wiki
- #ontology-as-reliability-infrastructure — ongoing
- #llm-guided-ontology-kg-construction-ijckg2026 — concluded
- #benchmark-vendor-inflation-measured — no new updates
- #architecture-beats-model-scale — MAPE directly confirms: auto-evolved architecture beats manual design
- #jp-two-layer-memory-write-gate — no new updates
- #cn-agent-memory-os-paradigm-shift — no new updates
- #magma-multi-graph-agent-memory — no new updates
- #agent-memory-convergence-yaml-markdown-git — Taobao Live Wiki + Bailian Wiki + OKF v0.3 add confirmatory data
- #neo4j-agentmemory-dotnet — no new updates
- #dense-mem-mcp-evidence-provenance — no new updates
- #wazootech-sparql-self-improving-harness — no new updates
- #jp-memory-tax-qiita-coverage — no new updates
- #jp-zenn-netflix-e2e-kg-autosre — no new updates
- #jp-zenn-kg-graph-traversal-contract — no new updates
- #jp-zenn-ontology-define-first-induce — no new updates
- #jp-layered-implementation-path — no new updates
- #google-knowledge-graph-context-graph — no new updates
- #cn-3-layer-agent-memory-architecture — no new updates
- #cn-agent-memory-failure-root-causes — no new updates
- #hindsight-cloud-v10-api-stability — no new updates
- #hindsight-v0100-multimodal-memory — no new updates
- #hindsight-memory-benchmark-leader — no new updates
- #databricks-context-engineer-cert — no new updates
- #neo4j-labs-agent-memory-nams — no new updates
- #jp-acro-engineering-graphrag-vs-okf-benchmark — OKF has evolved to v0.3 since this benchmark
- #hn-5-mistakes-kg-memory — no new updates
- #hn-getcassis-entity-graph-complexity — no new updates
- #rage-kg-2026-keynote-abstraction — concluded
- #subgoal-memory-graph-gui-agents — no new updates
- #scopemem-latent-memory-frozen-gui — no new updates
- #graphwise-ontology-powered-data-products — no new updates
- #qiita-conference-2026-autumn-ontology — concluded
- #cn-ccks-2026 — concluded
- #active-ontology-atlan-2026 — no new updates
- #iswc-2026-main-track-papers — concluded
- #jp-coa-deployment-53pct-variance — no new updates
- #evoontology-self-evolving-mcp-server — no new updates
- #trikedb-cyberagent-lightweight-ontology-yaml — no new updates
- #mcp-ontology-integration-protocol — no new updates
- #jp-ontology-driven-graphrag-construction — no new updates
- #jp-ontology-to-tool-mechanical-generation — no new updates
- #cn-llms-reshape-ontology-engineering — Taobao Live Wiki confirms LLM-assisted compilation + human verification
- #tencent-tbox-abox-framing — no new updates
- #vector-db-market-growth — no new updates
- #ontology-guardrails-framing — no new updates
- #jp-zenn-bare64-ontology-practice — no new updates
- #dkgi-kg-as-files — no new updates
- #qemem-relevance-sufficiency-gap — no new updates
- #agentonto-enterprise-analytics — no new updates
- #zoominfo-workbounce-semantic-kg — no new updates
- #arxiv-2610-32725-ontology-kg-climate — no new updates
- #cn-53ai-pole-plus-o-mongodb-agent-memory — no new updates
- #jp-zenn-kg-memory-entity-resolution — no new updates
- #jp-cybernetics-ontology-unnecessary-counterargument — no new updates
- #cn-cn-agent-os-ontology-job-baseline — no new updates
- #graphwise-oakley-semantic-layer-pe — no new updates
- #skan-ai-aow-agentic-ontology-of-work — no new updates
- #memos-memory-os-proactive-scheduling — no new updates
- #ansatz-continual-graph-memory-math — no new updates
- #hgp-on-device-hybrid-graph-memory — no new updates
- #agenticsystemcore-110-domain-layer-sparql — no new updates
- #open-semantic-interchange-osi-ontology — no new updates
- #xferagent-cross-agent-experience-transfer — no new updates
- #structmem-acl2026-18x-token-efficiency — no new updates
- #memory-trap-safety-benign-chats — no new updates

---

## Cross-Source Patterns

### Pattern A: Memory programs are becoming learnable artifacts
- 🌐 MAPE (arXiv:2611.17068): whole memory programs evolved automatically; manual design suboptimal
- 🌐 OKF + Procedure Inference (arXiv:2611.34576): OKF-indexed episodes → learned decision procedures
- 🌐 Cognee auto-ontology (Nov 19): taxonomies learned from data, not authored
- 🌐 Anthropic "dreaming" (prior): background reorganization as architecture
- **Signal:** memory/ontology design is becoming a learnable, automatable problem rather than a purely manual engineering task

### Pattern B: Production CN teams validate OKF/LLM Wiki + Git over raw RAG
- 🇨🇳 Taobao Flash (Nov 18, prior): 54.2% Top-1 literal hit vs 42.8% baseline (commerce team)
- 🇨🇳 Taobao Live Wiki (Nov 20, today): +39.15% coding quality vs no KB; +30.1% vs RAG (live streaming team)
- 🇨🇳 Bailian Wiki (Nov 27, today): 2.83x/4.57x over keyword methods (Alibaba Cloud enterprise product)
- 🌐 OKF v0.3 spec (Nov 18): agent skills for generating/consuming bundles shipped by Google
- **Signal:** Alibaba teams are converging independently on structured KB over vector RAG for coding agents; OKF as the structural substrate

### Pattern C: OKF gaining traction across all three regions simultaneously
- 🌐 OKF v0.3 (Google, Nov 18): agent skills, extension model, standalone org
- 🇯🇵 JP community: Qiita/Zenn active OKF adoption; multiple articles on v0.3 features
- 🇨🇳 CN community: 53AI Taobao Live Wiki explicitly uses OKF/LLM Wiki principles
- 🌐 OKF tool v0.9.0 (Nov 21): write protection, change history, v0.3 conformance
- **Signal:** OKF moving from Google spec paper to multi-region practitioner adoption faster than predecessor formats

### Pattern D: Architecture beats model scale (reinforced by MAPE)
- 🌐 MAPE: auto-evolved architecture +12% at 35% cost — directly quantifies architecture advantage
- 🌐 past.dev: truth-tracking beats similarity search
- 🌐 Memory Tax: source-augmented retrieval (architecture) beats dedicated memory systems
- 🌐 FrontierMemory: Opus 5.5 73.3% (dreaming architecture) vs Grok 4.7 37.8%
- **Signal:** growing experimental evidence that memory ARCHITECTURE (what to store + when to retrieve + how to structure) dominates model capability in memory-intensive tasks

---

## Per-Platform Tables

**Hacker News:**
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| mthines | Agent memory needs its OpenTelemetry moment | 191 | 112 | "agent memory is strictly harmful" (slopinthebag) | [link](https://news.ycombinator.com/item?id=50411467) |
| (Anthropic) | The Components of Agent Memory | 159 | 88 | "dreaming = background reorganization" | [link](https://news.ycombinator.com/item?id=50402212) |
| — | OKF Agent Memory | ~200 | — | v0.9.0 released Nov 21 | [link](https://news.ycombinator.com/item?id=49581240) |
| — | Agent memory as a file format | — | — | text-native memory discussion | [link](https://news.ycombinator.com/item?id=49508317) |
| — | Agents don't need memory, they need documentation | — | — | counter-thesis to episodic memory | [link](https://news.ycombinator.com/item?id=49945933) |

**Web:**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | MAPE paper (arXiv:2611.17068) | [link](https://arxiv.org/abs/2611.17068) | Auto-evolve memory programs; +12% at 35% cost |
| 🌐 | Procedure Inference (arXiv:2611.34576) | [link](https://arxiv.org/abs/2611.34576) | OKF episodic + Procedure Memory; 69% fewer tokens |
| 🌐 | Google Cloud Blog OKF v0.3 | [link](https://cloud.google.com/blog/products/data-analytics/introducing-okf-v0-3) | Formal conformance, agent skills, standalone org |
| 🌐 | ITBrief OKF v0.3 | [link](https://itbrief.news/story/google-updates-open-knowledge-format-with-v0-3-rules) | Media coverage of OKF v0.3 |
| 🌐 | FDE Interviews OKF v0.3 analysis | [link](https://fdeinterviews.com/blog/open-knowledge-format-okf-0-3-what-changed) | Breaking changes explained |
| 🌐 | Cognee changelog | [link](https://docs.cognee.ai/changelog) | v1.6.11; auto-ontology; guidance pruning |
| 🌐 | Letta Code v0.34.71 | [link](https://github.com/letta-ai/letta-code/releases/tag/v0.34.71) | Antigravity CLI workers; Nov 26 |
| 🌐 | AgentKG v0.14.1 | [link](https://zenodo.org/records/24326625) | Conversational memory as live KG; MCP |
| 🌐 | kxdevelopers agent memory overview | [link](https://kxdevelopers.com/blogs/best-ai-agent-memory-libraries-2026) | Three design clusters comparison |
| 🌐 | RAGFlow PR #21413 | [link](https://github.com/infiniflow/ragflow/pull/21413) | Ontology service: still OPEN; fix PR #22083 separate |
| 🇯🇵 | Qiita/engchina (OKF knowledge layer) | [link](https://qiita.com/engchina/items/7afbb3145b7aff0a0e69) | OKF = files for agent-readable knowledge, not KM |
| 🇯🇵 | Qiita/ktdatascience (OKF 1700 files) | [link](https://qiita.com/ktdatascience/items/70f531ffdaf3aa0a3eeb) | OKF applied to personal 1,700-file Markdown KB |
| 🇯🇵 | Qiita/hironakamura_ai (OKF write+verify) | [link](https://qiita.com/hironakamura_ai/items/f99ed383f4346d2882d4) | OKF validation; `type` = only required field |
| 🇯🇵 | Qiita/zumax (OKF spec) | [link](https://qiita.com/zumax/items/bda5528e85b9da17ad60) | OKF spec overview |
| 🇯🇵 | Zenn/finatext (LLM Wiki → OKF) | [link](https://zenn.dev/finatext/articles/2ea88e4b1c2e5b) | OKF as standardization of Karpathy's LLM Wiki pattern |
| 🇯🇵 | Zenn/abalol (OKF State Aware RAG) | [link](https://zenn.dev/abalol/articles/0a8d54f1087bad) | OKF + State Aware RAG automates spec→ADR pipeline |
| 🇯🇵 | Zenn/knowledge_graph (KG design) | [link](https://zenn.dev/knowledge_graph/articles/kg-agent-ontology-design) | KG as agent memory design; entity resolution barrier |
| 🇯🇵 | koiyal.com (ontology revival) | [link](https://koiyal.com/blog/why-ontology-matters-in-ai-era) | Ontology revival in AI era; history from semantic web |
| 🇨🇳 | 53AI Nov 27 (Bailian Wiki) | [link](https://www.53ai.com/news/RAG/2026112769107.html) | LLM-ontology-KG; 2.83x-4.57x over keywords |
| 🇨🇳 | 53AI Nov 20 (Taobao Live Wiki) | [link](https://www.53ai.com/news/RAG/2026112017689.html) | LLM Wiki + OKF + Git; +39.15% coding quality |
| 🇨🇳 | Juejin (enterprise ontology trends) | [link](https://juejin.cn/post/7662583562122166310) | 10 agent trends; KG+vector as long-term memory standard |
| 🇨🇳 | CSDN AI Agent engineer graph | [link](https://blog.csdn.net/qq_17859117/article/details/163308287) | Ontology as baseline skill for AI Agent engineers |

---

## Stats Block

```
├─ 🟠 Reddit: 0 (inaccessible)
├─ 🔵 X: 0 (search engine only; no authenticated sweep)
├─ 🔴 YouTube: 0 (no new NODES/CDL content this window)
├─ 🟢 HN: 5 stories (carried from prior) │ ~350+ pts │ ~200+ comments │ no new Nov 25-27
├─ 🟣 TikTok: 0
├─ 🩷 Instagram: 0
├─ 🦋 Bluesky: 0 (no topic-specific signal detected)
├─ 📊 Polymarket: 0
├─ 🌐 Web: 22 pages │ 🇯🇵 11 │ 🇨🇳 8
└─ 🗣️ Top voices: 53AI/Alibaba teams (CN), Qiita/engchina (JP), arXiv/ash-ding (MAPE), Google OKF team (spec)
```

---

## Out of Scope but Notable

- **"From Reflection to Co-Evolution: Self-Evolving Agents with Locally Verified Memory" (arXiv:2611.10382)** — agents that co-evolve skills and memory through local verification loops, rather than external benchmarks. Fits this topic tangentially (agent learning + memory) but the emphasis is more on autonomous capability evolution than knowledge representation structure. Worth watching for a separate agent-harnesses topic. Source: [arXiv:2611.10382](https://arxiv.org/pdf/2611.10382)

---

## Data Gaps

- **Reddit.com**: inaccessible (no API access)
- **X/Twitter**: no authenticated API sweep; 0 posts this window
- **YouTube**: no new NODES/CDL content in this 3-day window (Nov 25-27)
- **TikTok / Instagram / Polymarket**: 0 results; topic does not generate short-form video or prediction market content
- **DuckDuckGo HTML endpoint (JP/CN)**: CAPTCHA-blocked; both JP/CN passes done via WebSearch native-language queries instead
- **Juejin Nov 23 "六要素建模" article**: dynamic rendering — page returned "Please wait..."; content extracted only from search snippet
- **Bluesky**: 0 topic-specific signals Nov 25-27
- **Cognee auto-ontology details**: no dedicated blog post URL found; announcement via changelog only
- **SOURCE HEALTH**: bluesky=OK (noted, but limited direct coverage)
- **Coverage estimate:** ~74%. Major sources covered: HN (carried), arXiv, GitHub releases, Google Cloud Blog, 53AI, Qiita, Zenn. Missing: Reddit, full Bluesky sweep, YouTube/NODES new content, full Juejin Nov 23 article.

---

## Key Quotes

> "MAPE discovers that computation should shift from memory construction (LLM-based) toward selective processing at query time" — MAPE paper ([arXiv:2611.17068](https://arxiv.org/abs/2611.17068))

> 「OKFは、MCP が Agent と外部ツールをつなぎ、A2A が Agent 同士をつなぐなら、OKF は Agent が読む知識そのものをファイル化する」/ "If MCP connects agents to tools and A2A connects agents to agents, OKF converts the knowledge agents read into files itself" — Qiita/engchina ([link](https://qiita.com/engchina/items/7afbb3145b7aff0a0e69)) 🇯🇵

> "Structure accuracy + continuous verification over comprehensive coverage" — 53AI on Taobao Live Wiki ([link](https://www.53ai.com/news/RAG/2026112017689.html)) 🇨🇳

> "Agent memory is strictly harmful...it remembers the wrong things" — slopinthebag on [HN:50411467](https://news.ycombinator.com/item?id=50411467)

> "Agents don't need memory, they need documentation" — [HN:49945933](https://news.ycombinator.com/item?id=49945933) (counter-thesis)

> "Only current verifications count toward the trust tier" — OKF v0.3 spec ([Google Cloud Blog](https://cloud.google.com/blog/products/data-analytics/introducing-okf-v0-3))

> "人得到的是'这次按支付时间算'，Agent得到的只能是一次猜测" / "Humans get 'use payment date this time', agents only get a guess" — 53AI Taobao Flash ([link](https://www.53ai.com/news/knowledgegraph/2026111823074.html)) 🇨🇳
