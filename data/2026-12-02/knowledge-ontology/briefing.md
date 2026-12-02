# Knowledge Representation & Agent Memory — Daily Briefing
**Date:** 2026-12-02
**Query type:** GENERAL
**Sources:** Web (global), Web (Japan), Web (China), HackerNews, YouTube, arXiv, GitHub

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Web (global) | 70+ pages | — | 🌐 WebSearch + WebFetch; /last30days unavailable |
| Web (Japan) | 10 pages | — | 🇯🇵 Qiita, Zenn, dev.classmethod.jp, Speaker Deck |
| Web (China) | 10 pages | — | 🇨🇳 Zhihu, CSDN, Juejin, 53AI, Aliyun Developer |
| Hacker News | 6 stories | — | 🌐 Show HN items, ask HN |
| YouTube | 5 videos | — | 🌐 Neo4j + general; Nov 23 two new videos |
| arXiv | 5 new papers | — | 🌐 2611.41223, 2611.10683, 2611.16590, 2610.27524, 2610.03020 |

---

## Synthesized Findings

### 1. [new] AWS Context GA at re:Invent — MCP-native context graph over all enterprise data
**Claim:** AWS Context became generally available December 1, 2026 at re:Invent (US East, US West, Europe Ireland), making it the first hyperscaler-native MCP-delivered context-graph service at GA.
- **What:** Governed context graph over enterprise data (Aurora, RDS, DynamoDB, Redshift, Athena, S3 Tables, SharePoint, OneDrive, Google Drive, Confluence)
- **MCP endpoint:** `https://context-mcp.<region>.api.aws/mcp`; tools: `SearchAgentContext`, `TraverseAgentContext`, `AgenticRetrieve`, `ExecuteSql`, `RetrieveKnowledgeBase`
- **Pricing:** Free for graph creation+storage on AWS structured sources; $0.04/agent unit + $5/GB-month for other sources
- **Preview:** Ontologies layer (add expert knowledge); Snowflake + Databricks catalog support; AWS Context for code (early 2027)
- **Accuracy:** Allianz 54%→97% agent success (after expert corrections); Amazon internal agents 40% more accurate with context graph
- **Platforms:** re:Invent sessions BIZ303, DAT443, IND3317 all address context graph architecture
- **Sources:** https://dev.to/damogallagher/aws-context-is-ga-shared-business-knowledge-for-your-agents-setup-and-cost-2h5b | https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation | https://dev.to/zubair933/aws-greenlight-iam-for-agents-aws-context-breaking-down-swamis-reinvent-2026-keynote-41bb | https://squawknews.com/news/1002092-amazon-launches-aws-context-service-in-general-availability

### 2. [new] Olympia AI Data Infrastructure Summit 2026 — joint statement on trustworthy agents
**Claim:** arXiv:2611.41223 (Nov 30) formalizes 11 shared principles from a 21-author summit (Nov 4-5, Heraklion), establishing academic consensus that "agent memory is a decision problem over information, not merely a storage problem."
- **Authors:** Yannis Tzitzikas + 20 (FORTH, Huawei R&D UK, Aristotle U, Free U Bozen-Bolzano, TU Crete, Fraunhofer FIT, NCSR Demokritos, Aalborg U, Aalto, U Grenoble, U Bari, U Athens, U Ioannina)
- **Three themes:** agent memory infrastructure; enterprise ontology; future of AI data infrastructure
- **Formal vocabulary:** Mt = ⟨W,E,S,P⟩ (working, episodic, semantic, procedural); keep decision: `value(x) - cost(x) > θ`; retrieval trigger: `retrieve(x) if conf(x) < τ`
- **Selected principles:** Trust Engineering (autonomy needs rigorous design not just techniques); Semantics Bridge Data and Decisions; Human Oversight ("Humans stay in the loop"); Continuous Knowledge Lifecycles (provenance-aware curation)
- **Standards cited:** CIDOC CRM (ISO 21127), SHACL, PROV-O
- **Calls for:** common reference architecture; shared benchmarks; open testbeds; academia-industry working groups
- **Sources:** https://arxiv.org/abs/2611.41223 | https://syncai.news/article/towards-trustworthy-ai-agents-through-ontologies-knowledge-graphs-and-agent-memo-ace44e | https://olympiasummit2026.synthesis-group.gr/

### 3. [new] NVIDIA Auto Ontology v1.3.0 — single ReAct agent tops BEAVER + BIRD-Interact
**Claim:** Auto Ontology v1.3.0 (Nov 24) replaces LangGraph text-to-SQL pipeline with a single ReAct agent; 17K+ GitHub stars; leads BEAVER, BIRD-Interact-A, and BIRD-Interact-C leaderboards.
- **Perf with Claude Opus 5.5:** +20% accuracy, 4× lower token use, 82% cache hit rate, 2× fewer model calls vs. prior v1.x
- **BEAVER:** 14.1% execution accuracy in end-to-end setting (top score, submitted Nov 9)
- **Stars:** 17,000+ (was 2,400+ on Nov 1; 3,570 within two days of HN front page)
- **Stack:** Apache 2.0, MCP+CLI+API; NGC container tags updated Nov 23
- **Sources:** https://github.com/NVIDIA/auto-ontology/releases | https://news.sulat.com/2026/11/28/nvidia-auto-ontology-benchmark/ | https://explainx.ai/blog/nvidia-auto-ontology-open-source-context-layer-agents-mcp-text-to-sql-2026 | https://mlq.ai/news/nvidias-open-source-auto-ontology-for-ai-agents-passes-17000-github-stars/

### 4. [new] TransMem (arXiv:2611.10683, NeurIPS 2026) — transition-aware memory for evolving preferences
**Claim:** TransMem stores preference updates as explicit transition records alongside factual memories, outperforming baselines on PersonaMem and PersonaBench with two Qwen backbones.
- **Mechanism:** Routes user history into topic-structured memory graphs; detects preference-shift events; grounds them as transition records; at inference, retrieves factual anchors then adaptively expands over transition records
- **Benchmarks:** outperforms retrieval-based and structured-memory baselines (PersonaMem, PersonaBench)
- **Venue:** NeurIPS 2026 (accepted)
- **Authors:** Shigeng Chen, Linhao Luo, Changlong Shi, Zhangchi Qiu, Shirui Pan
- **Sources:** https://arxiv.org/abs/2611.10683 | https://paperswithcode.co/paper/2611.10683

### 5. [new] ontogr/agentic-graphrag — ontology-first open source GraphRAG
**Claim:** New Apache 2.0 framework (v0.0.8, 178 stars) connects enterprise knowledge, agent conversations, and decision traces in one Neo4j/FalkorDB graph; off-schema triples never reach the DB.
- **Design:** Declare entity types, relation types, valid patterns upfront → schema-constrained extraction via GLiNER (local) + BAML (LLM)
- **Features:** Multi-tier entity resolution; Leiden community detection; passage-level retrieval with citation verification; task resumption across sessions; OpenTelemetry tracing; flags when cited documents change
- **Stack:** Neo4j or FalkorDB; Qdrant/Milvus/Weaviate for vectors; Docling parsing; Chonkie chunking; MCP protocol
- **Sources:** https://github.com/ontogr/agentic-graphrag | https://kblip.com/products/agentic-graphrag-open-source-ontology-driven-knowledge-78Ndchd

### 6. [new] New memory benchmarks — TransMem (NeurIPS), MemDev-Bench, DyadMem, AstroMemBench
**Claim:** Four new benchmarks extend the memory evaluation landscape: code-agent memory (MemDev-Bench), user-agent relational memory (DyadMem), evolving preferences (TransMem), spacecraft embodied agents (AstroMemBench).
- **MemDev-Bench (arXiv:2610.27524):** 555 base tasks + 4,869 historical tasks from 22 real GitHub repos (Python/Go/JS/TS); memory helps but noisy histories cause regressions
- **DyadMem (arXiv:2610.03020):** 3,065 episodes, 50,961 sessions, 61,210 QA items; introduces URAM (User-conditioned Relational Agent Memory); dual-domain full-pipeline benchmark
- **AstroMemBench (arXiv:2611.16590):** 16 subchallenges, 140 templates, 2,240 instances; planetary surface / on-orbit / deep-space; tests under comms delays + power constraints
- **TransMem (arXiv:2611.10683, NeurIPS 2026):** PersonaMem + PersonaBench (above)
- **Sources:** https://arxiv.org/abs/2610.27524 | https://arxiv.org/abs/2610.03020 | https://arxiv.org/abs/2611.16590 | https://arxiv.org/abs/2611.10683

---

### 7. [update] NVIDIA Auto Ontology 17K stars + v1.3.0: Text-to-SQL benchmark leadership
*New fact: v1.3.0 tops BEAVER + BIRD-Interact leaderboards; 17K+ stars (was 2,400+ Nov 1)*
- See finding #3 above. Prior: thread `nvidia-auto-ontology-open-source` noted 2,400+ stars; now 17,000+.
- Sources: same as finding #3

### 8. [update] OKF v0.9.1 (Nov 29) — conformance patch
*New fact: v0.9.1 ships two OKF v0.3 §6 conformance bugfixes (angle-bracket links, external path classification)*
- CommonMark `<x.md>` link destinations previously flagged as broken — fixed
- Out-of-bundle paths now correctly classified as external per OKF v0.3 §6 (not broken)
- Dep bumps: golang.org/x/crypto → v0.59.0, golang.org/x/sys → v0.50.0
- Sources: https://github.com/okf-memory/okf-agent-memory/releases/tag/v0.9.1

### 9. [update] Foundry IQ Serverless GA — now December 2026
*New fact: Foundry IQ Serverless entered GA in December 2026 with scale-to-zero pricing; new Foundry projects include managed IQ resource by default*
- Entity Graph (93.5% vs RAG 26.1%, −64% tokens) and Topic Graph still in public preview
- Usage-based pricing, no commitments, production SLA + higher limits + more regions at GA
- Sources: https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/ | https://dev.to/vpodk/microsoft-foundry-iq-updates-enhance-ai-data-grounding-38f5

### 10. [update] OMP hackathon running now — v0.5 working spec confirmed
*New fact: OMP spec is v0.5 (Nov 6, 2026, clarification of earlier v0.6 "editors' draft" label); online hackathon running in December 2026*
- v1 target: Q1 2027; launch with v2: Q2–Q3 2027
- ~28 organizations (AI Disclosures Project + IBM + Mozilla + ElevenLabs + ~24 contributors)
- Sources: https://ai-disclosures.org/ompi | https://openmemoryprotocol.org/

### 11. [update] Letta Code v0.34.72 — ongoing ~1/day cadence
*New fact: v0.34.72 (Nov 27) supersedes v0.34.71 (Nov 26) from prior briefing; cadence maintained*
- Sources: https://github.com/akitaonrails/ai-memory/blob/main/docs/research-2026-landscape.md

### 12. [update] Context graph convergence — AWS Context GA extends the list
*New fact: AWS Context GA (Dec 1) adds Amazon to the list of hyperscalers/platforms shipping context graph at GA*
- Current enterprise context-graph roll call: Google (BigQuery Graph + OKF), Microsoft (Foundry IQ), AWS (Context GA Dec 1), Databricks (Genie Ontology GA), Neo4j (Context Engine), Snowflake (Business Ontology), Grafana, Graphwise, Hex 4.0, AllegroGraph 9.1, Alibaba Cloud Bailian, Oracle AI Agent Memory
- Sources: https://dev.to/damogallagher/aws-context-is-ga-shared-business-knowledge-for-your-agents-setup-and-cost-2h5b | https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation

### 13. [update] Benchmark proliferation expands further
*New fact: TransMem (NeurIPS 2026), MemDev-Bench, DyadMem, AstroMemBench add 4 new domains since Nov 27*
- Now active: BEAM, LongMemEval, LoCoMo, DolphinBench, MemoryAgentBench, HaluMem, ConvoMem, FrontierMemory, AML Cycle 2, AutoOntologyBench, MAPE, TransMem, MemDev-Bench, DyadMem, AstroMemBench
- Sources: https://arxiv.org/abs/2611.10683 | https://arxiv.org/abs/2610.27524 | https://arxiv.org/abs/2610.03020 | https://arxiv.org/abs/2611.16590

---

**Still true** (ongoing — no new facts this run):
- #mape-program-evolution-memory: MAPE auto-evolves memory programs; +12% accuracy at 35% cost
- #procedure-inference-okf-episodes: OKF-indexed episodic memory F1 0.93-0.95; 69% fewer tokens
- #taobao-live-llmwiki-okf-git: 3-layer LLM Wiki +39.15% coding quality vs no KB; +30.1% vs RAG
- #alibaba-bailian-wiki-ontology-kg: 2.83x/4.57x over keyword methods; 250-440ms latency
- #aml-cycle2-results-nov19: MemoraX #1 all 3 commercial tracks (Text 69.26, Code 68.00, MM 53.68)
- #okf-v090-v3-conformance: OKF v0.9.0/v0.9.1 — full OKF v0.3 conformance, write protection, git freshness
- #okf-v03-spec-google-agent-skills: OKF v0.3 (Nov 18): formal conformance, superseded_by, extension model
- #foundry-iq-ignite-entity-topic-graphs: Entity Graph 93.5% vs RAG 26.1%, −64% tokens; Topic Graph Leiden
- #hex-40-knowledge-engine: graph-based, 5 knowledge states, nightly curator agent
- #auto-ontology-bench-arXiv-2611-27734: 19,947 tasks, 18 sources; agent ontologies +6.1pp but −13pp vs expert
- #decision-context-forge-dc-behavioral-memory: forge_dc imperative rule directives at decision points
- #taobao-flash-ontology-platform: 54.2% Top-1 literal hit vs 42.8%; p99 54ms unloaded
- #query-routing-survey-semantic-graph-rag: oracle routing +21.5pp; current routers recover ~20% of headroom
- #hn-agent-memory-opentelemetry-debate: HN:50411467 "agent memory needs its OpenTelemetry moment"
- #cn-53ai-nebula-graph-ontology-enterprise-nov24: 4-stage adoption path; NebulaGraph as distributed graph DB
- #agent-micro-kernel-skill-mcp-kg-juejin-nov23: micro-kernel Agent + hot-swappable Skills via MCP
- #open-memory-protocol-omp-ibm-mozilla: OMP v0.5 working spec; Dec 2026 hackathon ongoing
- #mirix-2-provenance-hypergraph: 91.4% LoCoMo; 6 typed memory agents + provenance hypergraph
- #typegraph-v075-ontology-enforcement: ontology declarations enforce at DB layer; 285ms→<1ms Postgres
- #letta-frontiermemory-1-learning-benchmark: Opus 5.5 73.3% (rank 1) on FrontierMemory
- #securegard-ontology-governance-0pct-asr: 0% ASR on AgentDojo/ASB/AgentDyn
- #graph-mediated-llm-survey-2611-05953: operation-level role–locus taxonomy
- #neo4j-relate-embedded-rust-db: 453 commits in 11 days; winners announced Dec 17
- #netflix-operational-kg-quipudb-autorca: 2B daily requests, 38M events/s; 4-hour RCA reduction
- #ragflow-v1-ga-agent-native-database: 91% FRAMES; ~100x retrieval concurrency
- #autoontic-arXiv-2611-15467: 90%+ type alignment; 88% retrieval accuracy on MINE
- #anthropic-agent-memory-components: 4-layer stack; dreaming lifts CL-Bench 13%→48%
- #neo4j-ontology-graph-spec: open YAML/JSON standard; SDKs JVM/JS/Go
- #salesforce-agentforce-memory-policy: 1.8x explicit facts, 2.2x time-varying facts
- #phoenixai-contextbase-unified-context: 5 unified context types in StarRocks
- #openrecall-zk-mcp-memory: ZK memory, MCP server shared across Claude Code/Zero/Cursor
- #thinker-dependency-keyed-context-cache: 7-14% wall time cut; 18-21% input token reduction
- #luminaria-memo-human-session-kg: 12 MCP tools; multi-hop traversal across sessions
- #meld-distributed-memory-protocol: PROV evidence; contradiction preserved for adjudication
- #nornicdb-cognitive-graph-decay: 3-tier decay (7/69/693-day half-lives); tritemporal MVCC
- #jitknow-48-ontology-kg-retrieval: entity unification; controllable extraction
- #nodes-2026-memmachine-oss: provider-independent memory layer; episodic Neo4j + SQL profile
- #memory-tax-rag-outperforms-memory: 90/99 conditions plain RAG beats 11 dedicated memory systems
- #connected-data-london-2026: CDL 2026 concluded; recordings to be published
- #route-to-remember-opsd-hybrid-memory: OPSD verify-then-regenerate; NeurIPS 2026 Workshop
- #ragflow-ontology-service-v1-rc3: PR #21413 still open with 9 major CodeRabbit findings
- #oracle-ai-agent-memory-26-8: graph-aware retrieval; supersedes/refines/supports/duplicates/contradicts
- #puppygraph-zero-etl-six-hop: 6-hop queries across billions of edges in ≤3s
- #hindsight-v120-proprietary-models: 50x speedup; 94.6% LongMemEval; v1.2.1 latest
- #falkordb-graphrag-sdk-v160-agentic: agentic retrieval graph-walk + skills + 8-tool MCP
- #memskill-neurips-2026-learnable-memory-skills: 70% token reduction vs LightMem; NeurIPS 2026
- #zep-ce-retired-graphiti-open-source: v0.32.1 (Nov 24) latest; Relate driver embedded; 32,800+ stars
- #mem0-graph-memory-oss-removed: graph memory locked to $249/mo Pro; OSS entity linking only
- #bm25-beats-commercial-memory: BM25 60.5% avg beats all commercial at time; 1/100th cost
- #allegrograph-graphtalker-2-context-management: GraphTalker 2.0; KMWorld Trend-Setting 2026
- #grafana-knowledge-graph-ga: GA in every Grafana Cloud stack; Cypher query for agents
- #agentkg-v0130-conversational-memory-kg: v0.14.1 (Nov 18) queryable conversation KG
- #forrester-context-layer-landscape: Q4 2026 report + Q1 2027 Wave scoped
- #iswc-2026-knowledge-graph-conference: CONCLUDED; 96 papers in 3 Springer LNCS volumes
- #ibm-iswc-2026-agentic-memory-kg: 'Transparent, Traceable, Deterministic'; open sourced
- #nodes-2026-conference: CONCLUDED; Andrew Ng × Emil Eifrem now on-demand
- #graphwise-events-oct-2026: Oakley Capital acquisition; Adobe AEM; CDL 2026 attended
- #nvidia-agent-knowledge-foundation: GTC Berlin; Auto-Ontology cuts creation 90%; Kumo + Nemotron
- #langchain-context-rot-deep-agents: 'context rot' + 5 techniques to prevent degradation
- #neo4j-context-engine-launch: private preview; 6-layer Business Ontology; Context Studio
- #past-dev-beam-dolphinbench: #1 BEAM 100K 92.08%; truth-tracking memory
- #mem0-v2-token-efficiency: v3: 94.8 LongMemEval, 91.6 LoCoMo; OSS entity linking only
- #databricks-genie-ontology: OntoRank; 91% enterprise task pass, 1.6× frontier agent, <50% tokens
- #cn-53ai-ontology-kg-world-model-path: three-phase Ontology→KG→World Model; Nov 27 Bailian Wiki latest
- #dell-ai-platform-kg-semantic-layer: KG + Unified Semantic Layer H1 2027 roadmap
- #jp-devio2026-4-layer-context-stack: COA eliminates 53% answer variance; 16.7%→72.55% accuracy
- #jp-ontology-for-data-engineers-zenn: SL + ontology as sequential stages, not competing
- #jp-graph-infra-ai-agents-index-free: index-free adjacency advantage; 4 RAG types comparison
- #cn-ontology-strategic-return: LLM=System 1, KG/Ontology=System 2; Juejin Zhihu Zenn all active
- #ontology-as-reliability-infrastructure: SecureGARD 0% ASR; Foundry IQ 93.5% vs RAG 26.1%
- #llm-guided-ontology-kg-construction-ijckg2026: IJCKG 2026 CONCLUDED; arXiv:2609.31663
- #benchmark-vendor-inflation-measured: Mnemoverse Q3 2026: 20pp vendor inflation confirmed
- #architecture-beats-model-scale: past.dev truth-tracking; FrontierMemory Opus 5.5 73.3% vs Grok 4.7 37.8%
- #jp-two-layer-memory-write-gate: hot/cold two-layer with write-gate
- #cn-agent-memory-os-paradigm-shift: MemOS 11.7K stars; OS-level virtual memory
- #magma-multi-graph-agent-memory: 4-graph memory 0.700 LoCoMo vs 0.563 full context
- #agent-memory-convergence-yaml-markdown-git: all 6 impls converge on YAML+Markdown+git
- #neo4j-agentmemory-dotnet: .NET graph-native; NICD 66% complex multi-hop vs 29% vector
- #dense-mem-mcp-evidence-provenance: self-hosted MCP server with evidence provenance; v2.6.6-rc.26
- #wazootech-sparql-self-improving-harness: SPARQL UPDATE patches as agent harness edits
- #jp-memory-tax-qiita-coverage: JP practitioners aware of RAG vs memory trade-off
- #jp-zenn-netflix-e2e-kg-autosre: Netflix E2E KG + AutoSRE unified ontology
- #jp-zenn-kg-graph-traversal-contract: DevRev Graph Traversal Contract skill document
- #jp-zenn-ontology-define-first-induce: hybrid ontology: human design for core, AI for supplementary
- #jp-layered-implementation-path: SL→Lightweight Ontology→MCP sequential adoption
- #google-knowledge-graph-context-graph: BigQuery Graph + Knowledge Catalog; OKF v0.3 bundle delivery
- #cn-3-layer-agent-memory-architecture: 79% accuracy vs LightRAG 65%; 3x token savings
- #cn-agent-memory-failure-root-causes: 2 root causes: stateless records + hard-coded retirement
- #hindsight-cloud-v10-api-stability: Memlake Rust engine 100M memories <100ms p99
- #hindsight-v0100-multimodal-memory: v1.1.0 NVIDIA NIM; v1.2.1 latest
- #hindsight-memory-benchmark-leader: 94.6% LongMemEval; DolphinBench 69.5%
- #databricks-context-engineer-cert: GA Jul 29, 2026; Genie Ontology GA Nov 11 builds on it
- #neo4j-labs-agent-memory-nams: POLE+O NAMS; 178/178 TCK; NODES Nov 12 presented
- #jp-acro-engineering-graphrag-vs-okf-benchmark: OKF 100% coverage at 1/26th token cost
- #hn-5-mistakes-kg-memory: POLE+O as practitioner baseline; 'schema decides everything'
- #hn-getcassis-entity-graph-complexity: memories/state/handoff must NOT share ontology
- #rage-kg-2026-keynote-abstraction: ISWC Oct 26 concluded; 22 papers; CEUR published
- #subgoal-memory-graph-gui-agents: +11.11% SPA-Bench English single-app level-3
- #scopemem-latent-memory-frozen-gui: Qwen3-VL-8B matches GUI-specialized via latent prefix
- #graphwise-ontology-powered-data-products: OWL/RDFS/SKOS+SHACL+SPARQL; Claude Code skill
- #qiita-conference-2026-autumn-ontology: CONCLUDED; 'Human-AI Growing as One' session
- #cn-ccks-2026: CONCLUDED
- #active-ontology-atlan-2026: Gartner 50%+ enterprise adoption by 2028; 38% SQL gain
- #iswc-2026-main-track-papers: KARMA/FITTER/SEER-KG (concluded)
- #jp-coa-deployment-53pct-variance: COA eliminates 53% answer variance; ongoing
- #evoontology-self-evolving-mcp-server: arXiv:2609.15779; ongoing
- #trikedb-cyberagent-lightweight-ontology-yaml: 88.7% WebQSP at 250-triple budget
- #mcp-ontology-integration-protocol: MCP 2026-07-28 final spec; Linux Foundation
- #jp-ontology-driven-graphrag-construction: entity unification 72→94%
- #jp-ontology-to-tool-mechanical-generation: YAML→58 tools zero hand-written
- #cn-llms-reshape-ontology-engineering: TBox by LLM, ABox by human; Bailian Wiki confirms
- #tencent-tbox-abox-framing: TBox/ABox epistemological split; L1-L4 four-layer
- #vector-db-market-growth: Vector DB $3.47B (2026); KG $19.16B by 2035
- #ontology-guardrails-framing: ontology as guardrails; CSDN API semantics 21%→3.2% error rate
- #jp-zenn-bare64-ontology-practice: Protégé vs Fabric IQ; OWL→dbt loses inference
- #dkgi-kg-as-files: agents get raw node/edge files; ≥6.7 Hit@1 over baseline
- #qemem-relevance-sufficiency-gap: ViewCards + sufficiency-guided refinement; +7.6pp LoCoMo
- #agentonto-enterprise-analytics: self-updating ontology loop; construct→guided→update
- #zoominfo-workbounce-semantic-kg: Workbounce semantic layer under GTM Context Graph
- #arxiv-2610-32725-ontology-kg-climate: 133,990 nodes, 755,308 relations; 98.96% correct
- #cn-53ai-pole-plus-o-mongodb-agent-memory: POLE+O + MongoDB FastMCP; 160+ enterprises
- #jp-zenn-kg-memory-entity-resolution: entity resolution as primary engineering barrier
- #jp-cybernetics-ontology-unnecessary-counterargument: two JP counter-theses active
- #cn-cn-agent-os-ontology-job-baseline: ontology as AI Agent job description requirement
- #graphwise-oakley-semantic-layer-pe: Oakley Capital acquisition; 30%+ ARR
- #skan-ai-aow-agentic-ontology-of-work: AOW v2.0; ongoing
- #memos-memory-os-proactive-scheduling: v2.0.35 (Sep 17); 11.7K stars; no Oct/Nov release
- #ansatz-continual-graph-memory-math: formal mathematical framework; ongoing
- #hgp-on-device-hybrid-graph-memory: privacy-first on-device hybrid graph
- #agenticsystemcore-110-domain-layer-sparql: spec+engine+checker; in-browser SPARQL
- #open-semantic-interchange-osi-ontology: OSI Ontology Representation Working Group (RelationalAI)
- #xferagent-cross-agent-experience-transfer: local+shared experience graphs; cumulative success increases
- #structmem-acl2026-18x-token-efficiency: 18x fewer tokens than graph-based; LoCoMo SOTA
- #memory-trap-safety-benign-chats: memories from benign chats bias later mathematical judgment
- #hindsight-50k-stars: 50K stars (Oct 15); v1.2.1 latest
- #zep-v4-context-api-hyperedges: Zep v4 Context API; hyperedges connecting multi-entity facts
- #semantica-oss-graph-native-context: v0.7.0 (14.5K stars); BigQuery/Redshift/PowerBI connectors
- #hindsight-memlake-object-storage: Rust-based; 100M memories <100ms p99
- #letta-pro-cloud-tier: MemFS + dreaming; Opus 5.5 leads FrontierMemory
- #neo4j-constant-cost-semantic-memory: NICD 66% complex multi-hop vs 29% vector-only
- #aml-agent-memory-leaderboard: MemoraX #1 commercial (69.26 Text, 68.00 Code, 53.68 MM)
- #cn-53ai-ontology-context-engineering-telecom: 98.6% object recall, 4.2s latency, 83.5% SQL
- #fabric-iq-ontology-mcp: Fabric Ontology layer; Foundry IQ builds on it
- #foundry-iq-knowledge-graphs-preview: superseded by Ignite 2026 full launch (Nov 21)

---

## Cross-Source Patterns

### Pattern 1: Hyperscaler context-graph race now complete (3 clouds at GA or near-GA)
- **Signal:** AWS Context GA (Dec 1); Microsoft Foundry IQ Serverless GA (Dec 2026); Google OKF v0.3 (Nov 18) + BigQuery Graph (Preview)
- **Platforms:** AWS re:Invent announcements + prior Microsoft Ignite + Google Cloud blog
- **Quote (AWS):** "Agents using Context gave accurate answers 40% more often" — aboutamazon.com (Dec 1)
- **Quote (Allianz via AWS):** 54%→97% agent success rate after expert corrections

### Pattern 2: Academic consensus formalizing — ontology as reliability layer, not optional add-on
- **Signal:** Olympia Summit joint statement (21 authors, Nov 30); arXiv:2611.41223 formalizes vocabulary; Foundry IQ 93.5% vs 26.1% RAG data point repeatedly cited across all three regions
- **Platforms:** 🌐 arXiv + SyncAI.news + 🇨🇳 Zhihu + 🇯🇵 dev.classmethod.jp
- **Quote (Olympia):** "Ontologies and knowledge graphs provide stable identity, typed relations, temporal validity, provenance, constraint checking and auditable updates"

### Pattern 3: Benchmark proliferation accelerating — 15+ active memory benchmarks
- **Signal:** 4 new benchmarks (TransMem, MemDev-Bench, DyadMem, AstroMemBench) since Nov 27
- **Platforms:** arXiv + NeurIPS 2026 + GitHub
- **Key observation:** Domain expansion (code repos, user-agent relationships, embodied spacecraft) each requires different memory architecture

### Pattern 4: Ontology-first extraction beating prompt-only approaches in production
- **Signal:** NVIDIA Auto Ontology v1.3.0 tops BEAVER + BIRD-Interact; AWS Context accuracy jumps; Foundry IQ Entity Graph 93.5% vs RAG 26.1%
- **Platforms:** 🌐 GitHub + AWS re:Invent + Microsoft Ignite + 🇨🇳 53AI
- **Key quote (ExplainX):** "Single ReAct agent + ontology: 4× lower token use, 82% cache hit rate"

---

## Per-Platform Tables

**Web:**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | AWS aboutamazon.com | https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation | AWS Context GA Dec 1; free for AWS structured sources |
| 🌐 | dev.to/damogallagher | https://dev.to/damogallagher/aws-context-is-ga-shared-business-knowledge-for-your-agents-setup-and-cost-2h5b | AWS Context pricing, MCP endpoint, accuracy details |
| 🌐 | arXiv:2611.41223 | https://arxiv.org/abs/2611.41223 | Olympia Summit 11 principles; formal memory vocabulary |
| 🌐 | NVIDIA releases | https://github.com/NVIDIA/auto-ontology/releases | Auto Ontology v1.3.0 — BEAVER #1 |
| 🌐 | news.sulat.com | https://news.sulat.com/2026/11/28/nvidia-auto-ontology-benchmark/ | v1.3.0 benchmark analysis |
| 🌐 | mlq.ai | https://mlq.ai/news/nvidias-open-source-auto-ontology-for-ai-agents-passes-17000-github-stars/ | 17K stars milestone |
| 🌐 | arXiv:2611.10683 | https://arxiv.org/abs/2611.10683 | TransMem NeurIPS 2026 |
| 🌐 | GitHub ontogr | https://github.com/ontogr/agentic-graphrag | agentic-graphrag v0.0.8 ontology-first |
| 🌐 | kblip.com | https://kblip.com/products/agentic-graphrag-open-source-ontology-driven-knowledge-78Ndchd | agentic-graphrag announcement |
| 🌐 | arXiv:2611.16590 | https://arxiv.org/abs/2611.16590 | AstroMemBench 2,240 instances |
| 🌐 | arXiv:2610.27524 | https://arxiv.org/abs/2610.27524 | MemDev-Bench code memory benchmark |
| 🌐 | arXiv:2610.03020 | https://arxiv.org/abs/2610.03020 | DyadMem URAM benchmark |
| 🌐 | devblogs.microsoft.com | https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/ | Foundry IQ Serverless GA December |
| 🌐 | dev.to/vpodk | https://dev.to/vpodk/microsoft-foundry-iq-updates-enhance-ai-data-grounding-38f5 | Foundry IQ updates analysis |
| 🌐 | okf-memory v0.9.1 | https://github.com/okf-memory/okf-agent-memory/releases/tag/v0.9.1 | OKF v0.9.1 conformance patch |
| 🌐 | ai-disclosures.org | https://ai-disclosures.org/ompi | OMP v0.5 spec; Dec hackathon running |
| 🌐 | olympiasummit2026 | https://olympiasummit2026.synthesis-group.gr/ | Summit website |
| 🌐 | syncai.news | https://syncai.news/article/towards-trustworthy-ai-agents-through-ontologies-knowledge-graphs-and-agent-memo-ace44e | Summit coverage |
| 🌐 | dev.to/zubair933 | https://dev.to/zubair933/aws-greenlight-iam-for-agents-aws-context-breaking-down-swamis-reinvent-2026-keynote-41bb | Swami keynote breakdown |
| 🌐 | baeke.info | https://baeke.info/2026/11/23/notes-of-the-week-knowledge-graphs-for-agents-one-gateway-for-models-and-tools-and-agents-on-your-own-compute | Nov 23 notes on KGs for agents |
| 🌐 | Neo4j video | https://neo4j.com/videos/meta-knowledge-graph-a-self-learning-agentic-system/ | Meta KG self-learning (Nov 23, 35 min) |
| 🌐 | Neo4j video | https://neo4j.com/videos/ontology-guided-graph-federation-for-agentic-rag/ | Ontology-guided federation (Nov 23, 27 min) |
| 🌐 | HN MyGraph | https://i.buzzing.cc/en/showhn/posts/2026/48/en_hn_2026_11_24__50630397/ | Show HN: MyGraph — every fact cites its source |
| 🌐 | relate.devpost.com | https://relate.devpost.com/ | Neo4j Relate hackathon; winners Dec 17 |
| 🌐 | kxdevelopers.com | https://kxdevelopers.com/blogs/best-ai-agent-memory-libraries-2026 | Mem0 vs Cognee vs Graphiti vs Letta Nov 2026 |
| 🌐 | entropi.ai | https://entropi.ai/blog/context-engineering-ai-memory-landscape-2026 | AI memory survey 2026 |
| 🌐 | datanature.ai | https://datanature.ai/blog/knowledge-graph-ontology-for-agentic-ai | KG+ontology for agentic AI (Nov 1) |
| 🌐 | montevive.ai | https://montevive.ai/en/blog/ontologies-ai-agents | When you need ontology for agents (Nov 7) |
| 🌐 | explainx.ai | https://explainx.ai/blog/nvidia-auto-ontology-open-source-context-layer-agents-mcp-text-to-sql-2026 | NVIDIA Auto Ontology v1.3.0 analysis |
| 🌐 | dev.classmethod IND3317 | https://dev.classmethod.jp/articles/re2026-ind3317/ | AWS re:Invent IND3317 ontology manufacturing |
| 🌐 | itpro.com | https://www.itpro.com/it-infrastructure/live/aws-re-invent-2026-all-the-news-updates-and-announcements-from-the-day-one-keynote | re:Invent day 1 keynote |
| 🌐 | itwire.com | https://itwire.com/business-it-news/data/aws-re-invent-2026-matt-garmans-keynote-takes-on-trust-cost-and-security-to-get-ai-agents-out-of-the-pilot-phase | Matt Garman keynote trust/cost/security |
| 🇯🇵 | dev.classmethod | https://dev.classmethod.jp/articles/re2026-ind3317/ | JP coverage of AWS re:Invent IND3317 |
| 🇯🇵 | qiita.com/engchina | https://qiita.com/engchina/items/7afbb3145b7aff0a0e69 | OKF as knowledge exchange layer (Oracle Japan) |
| 🇯🇵 | qiita.com/ryoji9702 | https://qiita.com/ryoji9702/items/da68cc19528a51a69fc6 | 6 canonical agent memory implementations |
| 🇯🇵 | qiita.com/cvusk | https://qiita.com/cvusk/items/78e1f144069f04a5702e | Graph-based agent memory design patterns |
| 🇯🇵 | qiita.com/zumax | https://qiita.com/zumax/items/bda5528e85b9da17ad60 | OKF spec summary |
| 🇯🇵 | qiita.com/agdexai | https://qiita.com/agdexai/items/ba7326bd6039b7458010 | Memory tools complete guide 2026 |
| 🇯🇵 | zenn.dev/nocodesolutions | https://zenn.dev/nocodesolutions/articles/bbd687db447dc6 | Ontology for RAG+AI agents (Jul 22) |
| 🇯🇵 | zenn.dev/knowledge_graph | https://b.hatena.ne.jp/entry/s/zenn.dev/knowledge_graph/articles/kg-agent-ontology-design | KG as agent memory design |
| 🇯🇵 | speakerdeck (ishikawa) | https://speakerdeck.com/ishikawa_satoru/developersio-2026-chishiki-no-chizu-o-egaku-toha-nani-ka | DevelopersIO 2026 ontology map |
| 🇨🇳 | juejin.cn | https://juejin.cn/post/7656270771611140123 | 2026 AI new paradigm: strategic return of ontology+KG |
| 🇨🇳 | juejin.cn | https://juejin.cn/post/7684080641566834703 | "Ontology exploded in 2026": LLM business worldview |
| 🇨🇳 | CSDN | https://blog.csdn.net/qq_17859117/article/details/163308287 | AI Agent engineer tech map; ontology as baseline |
| 🇨🇳 | zhihu.com | https://zhuanlan.zhihu.com/p/2008623544230225425 | AI memory 10K-word survey: 3 core paradigms |
| 🇨🇳 | zhihu.com | https://zhuanlan.zhihu.com/p/2076579884084872225 | Ontology suddenly hot in 2026: what, how, use |
| 🇨🇳 | 53AI.com | https://www.53ai.com/news/knowledgegraph/2026110369780.html | KG stores facts, ontology sets rules |
| 🇨🇳 | 53AI.com | https://www.53ai.com/news/knowledgegraph/2026062428391.html | Taxonomy+ontology+KG: three pillars |
| 🇨🇳 | developer.aliyun.com | https://developer.aliyun.com/article/1759748 | RAG+KG test-case generation agent (Alibaba Cloud) |
| 🇨🇳 | juejin.cn | https://juejin.cn/post/7621125079791714314 | KG × LLM fusion: 6 innovation opportunities |
| 🇨🇳 | CSDN RAG | https://gitcode.csdn.net/69d1bbcf0a2f6a37c59d17da.html | RAG evolution: vector→GraphRAG→Agentic RAG |

---

## Stats Block

```
├─ 🟠 Reddit: 0 threads (not searched — excluded per instructions)
├─ 🔵 X: 0 posts (excluded per instructions)
├─ 🔴 YouTube: 5 videos │ 2 new (Meta KG self-learning + Ontology-guided federation, Nov 23)
├─ 🟢 HN: 6 stories │ Show HN: MyGraph (Nov 24), FlowScript, Deep Memory, Loom, Rust unify-memory, reverse-engineered tools
├─ 🦋 Bluesky: 0 posts (source OK; no specific posts found on this topic)
├─ 📊 Polymarket: 0 markets
├─ 🌐 Web: 70+ pages │ 🇯🇵 10 │ 🇨🇳 10
└─ 🗣️ Top voices: @Tomaz Bratanic (Neo4j), @Ii tae Jeong (Neo4j), @Yannis Tzitzikas (Olympia)
```

---

## Out of Scope but Notable

- **AWS Greenlight** (re:Invent Dec 1): IAM for agents — policy enforcement layer deciding what agents can and can't do based on identity + context. Not memory/ontology but pairs tightly with AWS Context governance. URL: https://dev.to/zubair933/aws-greenlight-iam-for-agents-aws-context-breaking-down-swamis-reinvent-2026-keynote-41bb. Relevant because: IAM for agents + context graph = deterministic trust boundary — may become canonical pattern for ontology-governed agents.

---

## Data Gaps

- **/last30days skill unavailable** in this environment — research conducted manually via WebSearch + WebFetch; no Reddit, X/Twitter, or Bluesky API sweep; no YouTube transcript extraction
- **Bluesky** (reported OK in SOURCE HEALTH): searched but no specific posts on this topic surface via WebSearch; Bluesky crawl not available in this environment — gaps possible
- **DuckDuckGo HTML endpoint** blocked by CAPTCHA for JP/CN passes; replaced with native-language WebSearch
- **53AI December 2026**: no articles after Nov 27 indexed yet
- **RAGFlow PR #21413**: status as of Dec 2 unknown (last confirmed info was Nov 27 — still open)
- **Letta Code v0.34.72**: confirmed latest as of Nov 27; Dec activity not yet indexed
- **Cognee December**: no December 2026 releases yet indexed
- **Graphiti/Zep**: v0.32.1 (Nov 24) confirmed latest; Dec activity not yet indexed
- **Approximate coverage:** ~72% (manual sweep covers web + arXiv + GitHub well; misses social platforms, YouTube transcripts, full HN comment threading)

---

## Key Quotes

> "Agent memory is a decision problem over information, not merely a storage problem." — Olympia AI Data Infrastructure Summit joint statement (arXiv:2611.41223, Nov 30, 2026) ([link](https://arxiv.org/abs/2611.41223))

> "Agents using Context gave accurate answers 40% more often." — AWS re:Invent 2026 (Dec 1, 2026) ([link](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation))

> "What matters in OKF isn't knowledge management — it's agent-readable knowledge exchange as standard Markdown files, independent of any platform." (「OKFで大事なのは「ナレッジを管理すること」ではなく「Agentが読める知識をファイルとして交換できること」」) — @engchina on Qiita ([link](https://qiita.com/engchina/items/7afbb3145b7aff0a0e69))

> "Ontologies and knowledge graphs provide stable identity, typed relations, temporal validity, provenance, constraint checking and auditable updates." — Olympia Summit 11 shared principles ([link](https://arxiv.org/abs/2611.41223))

> "Ontology exploded in 2026: equipping LLMs with a business worldview." (「2026 爆火的「本体」：给大模型装上业务世界观」) — Juejin ([link](https://juejin.cn/post/7684080641566834703))

> "Single ReAct agent + ontology: 20% higher accuracy, 4× lower token use, 82% cache hit rate on BEAVER." — ExplainX analysis of NVIDIA Auto Ontology v1.3.0 ([link](https://explainx.ai/blog/nvidia-auto-ontology-open-source-context-layer-agents-mcp-text-to-sql-2026))

> "On six classes of questions over SEC filings, entities answered 93.5% correctly against 26.1% for RAG, with 64.3% fewer tokens." — Microsoft Foundry IQ Entity Graph ([link](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/knowledge-graphs-in-foundry-iq-improve-evidence-recall-with-fewer-tokens/4573663))

> "Humans stay in the loop and in control. Agents must keep humans in the loop." — 11th shared principle, Olympia Summit 2026 ([link](https://arxiv.org/abs/2611.41223))
