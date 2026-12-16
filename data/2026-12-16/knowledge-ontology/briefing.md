# Knowledge Ontology & Agent Memory — Daily Briefing
**Date:** 2026-12-16
**Query type:** GENERAL
**Sources:** Web (global), Hacker News, Web (Japan), Web (China), Bluesky, ArXiv

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 4 stories | 740 pts, 229 comments | 🌐 bitter lesson #2 HN, 3 Show HNs |
| Web (global) | 38 pages | — | 🌐 WebSearch + WebFetch |
| Web (Japan) | 7 pages | — | 🇯🇵 Qiita, Zenn, note, GIGAZINE |
| Web (China) | 7 pages | — | 🇨🇳 CSDN, Juejin, Zhihu, OceanBase, Alibaba Cloud |
| Bluesky | 0 posts | — | No on-topic posts found this cycle |
| Polymarket | 0 markets | — | No relevant markets |

---

## Synthesized Findings

### 1. [new] Salesforce Agent Identity + Agent Memory launch with knowledge graph + domain ontology (Dec 3, 2026)

**Claim:** Salesforce added the context layer to Agentforce — a knowledge graph + domain ontology (data relationship layer) + identity-scoped Context Assembly — with GA Dec 3; Agent Identity GA Dec 8. 32% task success increase, 22% cost savings in internal benchmarks.
**Key facts:**
- **Built on:** Data 360 platform; zero-copy to Snowflake, Databricks, AWS, Microsoft
- **Ontology layer:** domain-level ontology — sales and service agents read the same data with separate definitions; connects customer data, Salesforce metadata, business documents, agent-learned insights
- **Context Assembly:** identity-scoped — each agent receives only the data/knowledge/memory relevant to its task; reduces token consumption
- **Agent Identity + Scoped Access:** distinct identity per agent; defines what it can access/do on behalf of an employee; audit logs separate agent actions from human actions
- **Interop:** works with Claude, ChatGPT, Copilot, Gemini via APIs, SDKs, MCP
- **Region tag:** 🌐
- Sources: https://www.salesforce.com/news/stories/agent-identity-business-context/ · https://theagenticreview.com/articles/2026-12-04-salesforce-gives-ai-agents-shared-customer-memory-and-individual-identities/ · https://moorinsightsstrategy.com/field-notes/salesforce-gives-agents-an-id-badge-and-a-shared-brain/ · https://www.computerworld.com/article/4256595/salesforce-rolls-out-agent-identity-and-agent-memory-promising-users-easier-access-to-data-enterprise-wide.html

### 2. [new] "The Bitter Lesson for Agent Memory": raw log + SQL beats specialized systems at 1/20 cost (Dec 2, 2026) 🌐 / 🇯🇵

**Claim:** Arjun Kumar's essay (hatchery.build, Dec 2) — raw event logs + SQLite FTS5 beats ALL dedicated memory systems on five benchmarks while costing 95% less; HN:50779419 reached #2 (719 pts, 214 comments).
**Key data:**
- **DolphinBench:** raw log 85.7% @ $4.73 vs Mem0 70.7% @ $96.21 (1/20 cost)
- **Scaling advantage:** gains widened with longer histories (+13.8pp at BEAM-10M vs +6.4pp at BEAM-100K)
- **Model scaling:** GPT-6 Luna 87.2% → GPT-6.1 Sol 93.8% (+6.6pp); consolidation ("dreaming") showed -0.011 on Opus 5.5 — frontier models no longer benefit from pre-compression
- **Proposed architecture:** three-tier: hot cache (materialized views) / index (high-scent pointers) / event log (lossless source)
- **Community reaction:** deeply divided — many HN users confirm memory harms their agents in production; a minority defends structured memory for multi-hop reasoning
- **Related Show HNs:** CocoMem (HN:50842501, Dec 11) — 2.4–4.7× improvement over Claude Code alone with simple materialization; Ampup Memory (HN:50856791, Dec 12, Rust) — Haiku 7%→35% on Orca, −25% cost by learning from trajectories
- 🇯🇵 **JP coverage:** Qiita/yangon (Dec 6) with full data translation; GIGAZINE (Dec 9) mainstream JP reach
- 🇨🇳 **CN reaction:** circulating but NOT accepted — CN practitioners cite ChipXplore (97.39% with KG, 5.63× faster) as counter-evidence; "hybrid KG + raw log" framing gaining ground in CN community
- Sources: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory · https://news.ycombinator.com/item?id=50779419 · https://qiita.com/yangon/items/5c2c270dffb88b5c660d · https://gigazine.net/news/20261209-bitter-lesson-for-agent-memory/ · https://news.ycombinator.com/item?id=50842501 · https://news.ycombinator.com/item?id=50856791

### 3. [new] arXiv:2612.14093 — "Living, Governed Agent Memory in PostgreSQL" (Dec 8, 2026)

**Claim:** Chandan Rajah's post-graph-rag framework extends PostgreSQL with three additive lifecycle layers — continuous-time decaying signals, concept overlays (self-auditing ontologies), and UPDATE-only governance — achieving 97.44% accuracy on relation signals at 14.62 QPS.
**Key details:**
- **Layer 1:** Continuous-time Signals — latent accumulators with exponential decay and bounded readout; avoids hard forgetting
- **Layer 2:** Concept Overlay — builds taxonomic structures and self-auditing ontologies; +12.5pp thematic synthesis with complete dossier suppression
- **Layer 3:** Governance — UPDATE-only tombstoning + batched provenance; audit-compliant; no destructive deletes
- **Safety:** hub-safe mechanisms spare all 36 test hubs vs 63.9% poisoning without protection
- **Code:** https://github.com/crajah/post-graph-rag, https://github.com/crajah/post-graph
- **Region tag:** 🌐
- Source: https://arxiv.org/abs/2612.14093

### 4. [update] NVIDIA Auto Ontology v1.4.0: BigQuery + conversation answers (Dec 9, 2026)

**Claim:** v1.4.0 adds Google BigQuery support, answers from conversation transcripts, and additional SQL/answer error checks. First known Google datasource integration.
**New since prior briefing (was v1.3.0):**
- Google BigQuery support added
- Answers from conversation transcripts (optional)
- Improved foreign-key inference: extension-table keys recognized as FK to parent tables
- Preserves certified descriptions during recompilation
- 95%-distinct threshold for unique-column detection; semantic FK confirmation via lowest-distinct-values comparison
- **Background:** v1.3.0 (Nov 24) was BEAVER #1 (14.1%), BIRD-Interact-A/#-C #1; 17K+ stars; +20% accuracy, 4× lower tokens
- Sources: https://github.com/NVIDIA/auto-ontology/releases · https://catalog.ngc.nvidia.com/orgs/nvidia/-/helm-charts/auto-ontology/-

### 5. [update] AWS Context Ontology Accelerator v0.4.0: visual ontology designer + chat (Dec 7, 2026)

**Claim:** v0.4.0 ships a visual graph-based ontology designer with undo/history/AI chat and version rollback — the first interactive UI for the AWS COA.
**New since prior briefing:**
- Visual ontology designer: edit-as-graph, undo, history, competency questions, query console, AI assistant (preview-before-applying)
- "Chat with your ontology" added
- 2-hop drawing around focus class (above 150 classes in designer)
- Accept proposal → auto-publish new version and deploy; rollback available from Versions tab
- Improved graph layout: less node overlap, better spacing of attribute markers and edge labels
- **Background:** COA v0.3.5 was prior version; AWS Context GA Dec 1 at re:Invent (bank 54%→97%, Amazon internal +40%)
- Sources: https://github.com/aws/context-ontology-accelerator/releases · https://aws.github.io/context-ontology-accelerator/ · https://dev.to/onepoint/context-ontology-accelerator-teaching-your-ai-agents-what-your-data-actually-means-1h84

### 6. [update] OMP v0.1 runtime/shared-memory spec merged; December hackathon in-flight (Dec 7, 2026)

**Claim:** PR #53 merged Dec 7, 2026 — OMP runtime and shared-memory v0.1 proposal adopted; portable .mem bundles against v0.6 now being tested in the December online hackathon.
**New since prior briefing (was v0.5 working spec):**
- Runtime + shared-memory v0.1 merged Dec 7
- Online hackathon running Dec 2026 (in-flight)
- .mem bundles against v0.6 (implementation report Issue #54)
- Participants: Pinecone, Letta, IBM, Mozilla, Block/goose, AAIF, Pi, Gemini contributors
- v1 spec still targeting Q1 2027
- Sources: https://ai-disclosures.org/ompi · https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol · https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/issues/54

### 7. [update] Foundry IQ Serverless now GA; knowledge graphs in public preview (December 2026)

**Claim:** Foundry IQ Serverless hit GA in December 2026 with usage-based pricing and production SLA; knowledge graphs with GQL querying remain in public preview; topics can propose candidate ontologies automatically.
**New since prior briefing (was "Serverless GA December 2026" on roadmap):**
- Serverless GA: scales to zero, no sizing, production SLA, higher limits, more regions
- Knowledge Graphs: map entities with your ontology, GQL querying with source citations
- Topics: auto-identified from embeddings, organized as corpus sitemap; topics propose candidate ontologies for review
- Background: Entity Graph (93.5% vs RAG 26.1%, −64% tokens) + Topic Graph (Leiden) + Microsoft Retriever 1 (−⅓ tokens, +8-11pp recall) from Ignite 2026 (Nov 17/21) still active
- Sources: https://learn.microsoft.com/en-us/azure/search/whats-new · https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/foundry-iq-introducing-knowledge-graphs-engineered-for-agents/4572683

### 8. [update] AgentKG v0.15.1 → v0.17.0 on PyPI (Dec 2–16, 2026)

**Claim:** AgentKG released v0.15.1 (Dec 2) and advanced to v0.17.0 on PyPI; SQLite + sqlite-vec hybrid query (semantic + graph traversal) with MCP server and Global UserProfile tree.
- Hybrid query: semantic seeding (sqlite-vec) + structural graph traversal expansion
- Global UserProfile tree accumulates preferences across interactions; temporal snapshots
- Sources: https://pypi.org/project/agent-kg/0.17.0/ · https://zenodo.org/records/24738119 · https://github.com/Flux-Frontiers/agent_kg

### 9. [update] Cognee v1.6.12 + v1.6.14: storage reduction + proxy support (Dec 4, Dec 16)

**Claim:** v1.6.12 reduced storage by removing edge-text vectors and migrating Postgres graph to new table layout; v1.6.14 (today) adds egress proxy + CA bundle support and session tools in MCP server.
- v1.6.12 (Dec 4): 1-bit indexes for pgvector; Azure Blob Storage; reliable Slack/Asana connectors; data migrations
- v1.6.14 (Dec 16): 4 new features, 24 bug fixes; explicit egress proxy + CA bundle for URL fetching; session tools in MCP
- Sources: https://docs.cognee.ai/changelog · https://github.com/topoteretes/cognee

### 10. [update] Neo4j Relate hackathon: ends today (Dec 16), winners Dec 17

**Claim:** Neo4j Relate hackathon (Nov 11–Dec 16) collected 1,977 participants; winners announced Dec 17 — prizes include Mac Studio M5 Max (1st), two Mac mini M6 units (2nd, 3rd).
- Not yet concluded as of today; winning projects not yet published
- Background: Relate is an AI-native embedded graph DB in Rust; sub-ms reads; 100% openCypher + 97%+ GQL; MCP built-in
- Sources: https://relate.devpost.com/ · https://neo4j.com/blog/graph-database/announcing-the-relate-by-neo4j-hackathon-2026-build-ai-agents-on-an-embedded-graph-database/

### 11. [new] serradura/okf: Ruby OKF ecosystem (MCP server, TUI, interactive graph, Claude Code plugin) 🌐

**Claim:** serradura/okf is a comprehensive Ruby OKF implementation with four gems, an MCP server (14 read tools), full-screen TUI, and Claude Code plugin — the most feature-complete third-party OKF implementation detected.
- Four gems: okf (agent skill, CLI, library, interactive graph), okf-mcp (14 read tools, any MCP host), okf-tui (full-screen terminal UI), okf-pro (enforces at three enforcement doors)
- Claude Code plugin included; 100% local; Docker image
- Also: W4G1/okf (pure-Rust OKF CLI toolkit)
- OKF spec still at v0.3 (Google, Nov 18); tool still at v0.9.1 (Nov 29) — no v1.0 yet
- Sources: https://github.com/serradura/okf · https://github.com/serradura/okf-gem · https://openknowledgeformat.com/ecosystem · https://github.com/W4G1/okf

---

**Still true (ongoing — no new facts this cycle):**
- aws-context-ga-reinvent-2026: AWS Context GA Dec 1 (54%→97% bank, +40% internal); Ontologies in preview
- olympia-summit-2026-joint-statement: arXiv:2611.41223 joint statement; Mt=⟨W,E,S,P⟩ formal vocab; 11 principles
- nvidia-auto-ontology-v130: v1.3.0 baseline (BEAVER #1, 17K+ stars) — now superseded by v1.4.0
- transmem-neurips2026-evolving-memory: TransMem (NeurIPS 2026) transition-aware personal memory graphs
- agentic-graphrag-ontology-first-oss: ontogr/agentic-graphrag v0.0.8 ontology-first Neo4j/FalkorDB GraphRAG
- memdev-bench-dyadmem-astromembench: three new memory benchmarks (MemDev, DyadMem, AstroMemBench)
- mape-program-evolution-memory: MAPE auto-evolves memory programs; +12% at 35% cost
- procedure-inference-okf-episodes: OKF-indexed episodic memory; F1 0.93-0.95; 69% fewer tokens
- taobao-live-llmwiki-okf-git: 3-layer LLM Wiki + OKF + Git; coding quality +39.15% vs no KB
- alibaba-bailian-wiki-ontology-kg: Bailian Wiki KG; 2.83x/4.57x over keywords; 250-440ms
- aml-cycle2-results-nov19: MemoraX #1 commercial (69.26 Text, 68.00 Code); Resurface OSS #1 Text (61.22)
- okf-v090-v3-conformance: OKF v0.9.1 (Nov 29) latest; v0.3 spec (Nov 18) conformant
- okf-v03-spec-google-agent-skills: OKF v0.3 formal conformance, okf-generate+okf-consume skills
- foundry-iq-knowledge-graphs-preview: Entity Graph 93.5% vs RAG 26.1%; Microsoft Retriever 1
- hex-40-knowledge-engine: Hex 4.0 Knowledge Engine graph-based with 5 knowledge states
- auto-ontology-bench-arXiv-2611-27734: AutoOntologyBench 19,947 tasks; +6.1pp over retrieval-only but −13pp vs expert
- decision-context-forge-dc-behavioral-memory: forge_dc behavioral signals → imperative rule directives
- taobao-flash-ontology-platform: 3-layer meta-model; NeuG Gen 3; 54.2% vs 42.8%; p99 54ms
- query-routing-survey-semantic-graph-rag: oracle routing +21.5pp; current routers recover ~20% of headroom
- hn-agent-memory-opentelemetry-debate: HN:50411467 (191 pts) 'needs its OpenTelemetry moment'; too early consensus
- cn-53ai-nebula-graph-ontology-enterprise-nov24: NebulaGraph enterprise AI semantics; 4-stage adoption
- agent-micro-kernel-skill-mcp-kg-juejin-nov23: CN micro-kernel + hot-swappable Skills + composite KG layer
- netflix-operational-kg-quipudb-autorca: RDF/OWL/SHACL/SPARQL production stack; 2B daily requests; 4-hour reduction
- ragflow-v1-ga-agent-native-database: RAGFlow 1.0 GA Go rewrite; 91% FRAMES
- ragflow-ontology-service-v1-rc3: PR #21413 still open (branch yingfeng:ontology)
- autoontic-arXiv-2611-15467: 6-stage ontology induction; 90%+ type alignment; 88% retrieval accuracy
- 53ai-4layer-ontology-decision-nov10: 4-layer ontology decision structuring; 120+ tasks on Dify/Neo4j/Alibaba
- anthropic-agent-memory-components: 4-layer stack; dreaming CL-Bench 13%→48%; 9 files > 413 files
- neo4j-ontology-graph-spec: Neo4j Ontology Graph Spec (Nov 5, Apache 2.0); YAML/JSON standard
- salesforce-agentforce-memory-policy: policy-only change → 1.8x explicit facts (Nov 3 prior update)
- phoenixai-contextbase-unified-context: five unified context types in StarRocks
- openrecall-zk-mcp-memory: OpenRecall v0.3.0 ZK end-to-end encrypted memory
- thinker-dependency-keyed-context-cache: Thinker dependency-keyed knowledge cache; 7-14% wall time cut
- luminaria-memo-human-session-kg: human AI sessions → Neo4j KG via 12 MCP tools
- meld-distributed-memory-protocol: MELD state-sync for federated agent memories
- nornicdb-cognitive-graph-decay: 3-tier cognitive decay (episodic 7-day, semantic 69-day, procedural 693-day)
- mirix-2-provenance-hypergraph: MIRIX-2.0 91.4% LoCoMo; 6 typed memory agents + provenance hypergraph
- typegraph-v075-ontology-enforcement: TypeGraph v0.75 ontology declarations enforce read/write at DB layer
- securegard-ontology-governance-0pct-asr: 0% ASR on AgentDojo/ASB/AgentDyn
- graph-mediated-llm-survey-2611-05953: operation-level role–locus taxonomy survey
- neo4j-relate-embedded-rust-db: 1,977 hackathon participants, ends Dec 16, winners Dec 17
- oracle-ai-agent-memory-26-8: graph-aware retrieval; supersedes/refines/supports/duplicates/contradicts tags
- puppygraph-zero-etl-six-hop: virtual graph over PostgreSQL/Snowflake/Iceberg; 6-hop ≤3s
- okf-agent-memory-hn-bm25: v0.9.1 latest; BM25 1/100th cost; HN:49581240
- okf-v02-provenance-trust: provenance+trust+lifecycle; v0.3 adds superseded_by + agent skills
- okf-v01-structural-interoperability: all 6 canonical impls converge on YAML+Markdown+git
- nvidia-auto-ontology-open-source: 17K+ stars; tops BEAVER+BIRD-Interact
- hindsight-v120-proprietary-models: v1.2.1 (Nov 10); 50x speedup; 94.6% LongMemEval
- falkordb-graphrag-sdk-v160-agentic: v1.6.0 (Nov 2) agentic retrieval; 8-tool MCP
- memskill-neurips-2026-learnable-memory-skills: 70% token reduction; zero-shot transfer
- letta-code-releases: v0.34.72 (Nov 27) latest; daily cadence
- cn-53ai-ontology-context-engineering-telecom: 98.6% object recall; 83.5% SQL first-pass
- allegrograph-graphtalker-2-context-management: AllegroGraph 9.1 + GraphTalker 2.0
- grafana-knowledge-graph-ga: Knowledge Graph GA in every Grafana Cloud stack; Cypher
- agentkg-v0130-conversational-memory-kg: now v0.17.0 (see finding #8)
- forrester-context-layer-landscape: Q4 2026 report; Q1 2027 Wave scoped
- iswc-2026-knowledge-graph-conference: CONCLUDED; 96 papers in 3 Springer LNCS volumes
- ibm-iswc-2026-agentic-memory-kg: Transparent/Traceable/Deterministic agentic memory via KGs; open sourced
- nodes-2026-conference: CONCLUDED; Andrew Ng × Emil Eifrem now on-demand; winners announced Dec 17
- graphwise-events-oct-2026: Oakley Capital; Adobe AEM; attended CDL 2026
- nvidia-agent-knowledge-foundation: GTC Berlin; Auto-Ontology cuts creation time 90%
- langchain-context-rot-deep-agents: 'context rot' + 5 techniques
- neo4j-context-engine-launch: 6-layer Business Ontology; Context Studio; private preview
- past-dev-beam-dolphinbench: truth-tracking; #1 BEAM; #1 DolphinBench
- mem0-graph-memory-oss-removed: graph memory locked to $249/mo Pro; 69.2K stars
- bm25-beats-commercial-memory: BM25 60.5% avg; AML Cycle 2 MemoraX now leads at 69.26
- context-graph-convergence-enterprise: now includes Salesforce (see finding #1)
- cognee-releases: v1.6.14 today (see finding #9)
- hindsight-50k-stars: v1.2.1 latest; no new release Nov 11–Dec 16
- zep-ce-retired-graphiti-open-source: v0.32.1 (Nov 24) still latest
- fabric-iq-ontology-mcp: Unified Semantic Modeling + MCP; Foundry IQ Serverless now GA
- zep-v4-context-api-hyperedges: Zep v4 Context API; hyperedges
- semantica-oss-graph-native-context: v0.7.0 (14.5K stars); BigQuery/Redshift/PowerBI; W3C PROV-O
- hindsight-memlake-object-storage: 100M memories <100ms p99
- letta-pro-cloud-tier: MemFS + dreaming; Opus 5.5 73.3% FrontierMemory
- neo4j-constant-cost-semantic-memory: NICD 66% complex multi-hop vs 29% vector-only
- aml-agent-memory-leaderboard: MemoraX #1 commercial; Resurface #1 OSS
- benchmark-proliferation-memory: 15+ active memory benchmarks
- mem0-v2-token-efficiency: v3 94.8 LongMemEval, 91.6 LoCoMo
- databricks-genie-ontology: OntoRank GA; 91% enterprise task pass; <50% tokens
- cn-53ai-ontology-kg-world-model-path: Ontology→KG→World Model; Bailian Wiki latest production extension
- dell-ai-platform-kg-semantic-layer: KG + Unified SL H1 2027 roadmap
- jp-devio2026-4-layer-context-stack: COA eliminates 53% answer variance; 16.7%→72.55%
- jp-ontology-for-data-engineers-zenn: SL + ontology sequential not competing (dominant JP view)
- jp-graph-infra-ai-agents-index-free: index-free adjacency advantage
- cn-ontology-strategic-return: LLM=System 1, KG/Ontology=System 2 persists Dec 2026
- ontology-as-reliability-infrastructure: SecureGARD 0% ASR; Foundry IQ 93.5% vs RAG 26.1%; AWS 54%→97%
- llm-guided-ontology-kg-construction-ijckg2026: IJCKG 2026 CONCLUDED
- benchmark-vendor-inflation-measured: 20pp vendor inflation confirmed
- architecture-beats-model-scale: past.dev truth-tracking; FrontierMemory Opus 5.5 73.3% vs Grok 4.7 37.8%
- jp-two-layer-memory-write-gate: hot/cold two-layer memory with write-gate
- cn-agent-memory-os-paradigm-shift: MemOS 11.7K stars; OS-level virtual memory
- magma-multi-graph-agent-memory: 4-graph memory; 0.700 LoCoMo
- agent-memory-convergence-yaml-markdown-git: YAML+Markdown+git convergence; CN production validated
- neo4j-agentmemory-dotnet: AgentMemory .NET; NICD 66% complex multi-hop
- dense-mem-mcp-evidence-provenance: self-hosted evidence provenance; typed claims; PostgreSQL+pgvector
- wazootech-sparql-self-improving-harness: SPARQL UPDATE patches + gated eval
- jp-memory-tax-qiita-coverage: JP practitioners aware of memory tax trade-off
- jp-zenn-netflix-e2e-kg-autosre: Netflix E2E KG + AutoSRE unified ontology
- jp-zenn-kg-graph-traversal-contract: Graph Traversal Contract skill document
- jp-zenn-ontology-define-first-induce: hybrid ontology: human design for core + AI for supplementary
- jp-layered-implementation-path: SL → Lightweight Ontology → MCP sequential adoption
- google-knowledge-graph-context-graph: BigQuery Graph + Knowledge Catalog; OKF v0.3 bundle delivery
- cn-3-layer-agent-memory-architecture: Atomic Facts → Entity Cards → Memory Graph; 79% vs LightRAG 65%
- cn-agent-memory-failure-root-causes: 2 root causes — stateless records + hard-coded retirement
- hindsight-cloud-v10-api-stability: v1.0 API stability guarantee; 100M memories <100ms p99
- hindsight-v0100-multimodal-memory: NVIDIA NIM; v1.2.1 latest
- hindsight-memory-benchmark-leader: 94.6% LongMemEval; hs-rerank-1 default
- databricks-context-engineer-cert: Context Engineer Certification GA Jul 29
- neo4j-labs-agent-memory-nams: POLE+O NAMS; 178/178 TCK
- jp-acro-engineering-graphrag-vs-okf-benchmark: OKF 100% coverage at 1/26th token cost
- hn-5-mistakes-kg-memory: POLE+O as practitioner baseline; 'schema decides everything'
- hn-getcassis-entity-graph-complexity: memories/state/handoff must NOT share ontology
- rage-kg-2026-keynote-abstraction: CONCLUDED; 22 papers; CEUR published
- subgoal-memory-graph-gui-agents: Subgoal-aware Memory Graph; +11.11% SPA-Bench
- scopemem-latent-memory-frozen-gui: ScopeMem; Qwen3-VL-8B matches GUI-specialized agents
- graphwise-ontology-powered-data-products: OWL/RDFS/SKOS + SHACL + SPARQL workshop
- qiita-conference-2026-autumn-ontology: CONCLUDED; 'Human-AI Growing as One' session
- cn-ccks-2026: CONCLUDED
- active-ontology-atlan-2026: Gartner 50%+ enterprise adoption by 2028; 38% SQL gain confirmed
- iswc-2026-main-track-papers: KARMA/FITTER/SEER-KG published
- jp-coa-deployment-53pct-variance: COA eliminates 53% answer variance
- evoontology-self-evolving-mcp-server: EvoOntology self-evolving ontology via MCP
- trikedb-cyberagent-lightweight-ontology-yaml: 250-triple budget; 88.7% WebQSP
- mcp-ontology-integration-protocol: MCP 2026-07-28 final spec; universal ontology delivery layer
- jp-ontology-driven-graphrag-construction: entity unification 72→94%
- jp-ontology-to-tool-mechanical-generation: YAML ontology → 58 tools zero hand-written
- cn-llms-reshape-ontology-engineering: TBox by LLM, ABox by human validates
- tencent-tbox-abox-framing: TBox/ABox split; L1/L2/L3/L4 four-layer
- vector-db-market-growth: Vector DB $3.47B (2026); KG $19.16B by 2035
- ontology-guardrails-framing: ontology as reliability infrastructure; cross-regional convergence
- jp-zenn-bare64-ontology-practice: Protégé vs Fabric IQ graduated adoption
- dkgi-kg-as-files: agents get raw node/edge files; ≥6.7 Hit@1 over baseline
- qemem-relevance-sufficiency-gap: ViewCards + sufficiency-guided refinement; 91.43% LoCoMo
- agentonto-enterprise-analytics: self-updating ontology loop; construct→guided→update
- zoominfo-workbounce-semantic-kg: Workbounce semantic knowledge layer activated
- arxiv-2610-32725-ontology-kg-climate: 133,990 nodes, 755,308 relations; 98.96% correct
- cn-53ai-pole-plus-o-mongodb-agent-memory: POLE+O + MongoDB FastMCP; 160+ enterprises
- jp-zenn-kg-memory-entity-resolution: entity resolution primary barrier in KG-based memory
- jp-cybernetics-ontology-unnecessary-counterargument: two JP counter-theses still active
- cn-cn-agent-os-ontology-job-baseline: ontology as CN AI Agent engineer baseline requirement
- graphwise-oakley-semantic-layer-pe: Oakley Capital; 30%+ ARR
- skan-ai-aow-agentic-ontology-of-work: AOW v1.0/v2.0
- memos-memory-os-proactive-scheduling: MemOS v2.0.35 (Sep 17); 11.7K stars; no new release
- ansatz-continual-graph-memory-math: formal mathematical framework for continual graph memory
- hgp-on-device-hybrid-graph-memory: on-device hybrid graph storage for privacy-first agents
- agenticsystemcore-110-domain-layer-sparql: spec+engine+checker; in-browser SPARQL
- open-semantic-interchange-osi-ontology: OSI (RelationalAI + Snowflake); Ontology Representation Working Group
- xferagent-cross-agent-experience-transfer: local+shared experience graphs; cumulative success increases
- structmem-acl2026-18x-token-efficiency: 18x fewer tokens than graph-based; LoCoMo SOTA
- memory-trap-safety-benign-chats: memories from benign chats bias later judgments
- cn-53ai-ontology-coding-agents-nov13: 3-layer for coding agents; bug localization 58%→65%
- letta-frontiermemory-1-learning-benchmark: Letta FrontierMemory 1.0; Opus 5.5 73.3% (rank 1)
- connected-data-london-2026: CDL 2026 CONCLUDED; 45+ presentations; recordings pending
- route-to-remember-opsd-hybrid-memory: OPSD verify-then-regenerate router; matches text-memory baselines
- memory-tax-rag-outperforms-memory: 90/99 conditions plain RAG beats 11 dedicated memory systems
- nodes-2026-conference: CONCLUDED; Nov 23 Meta KG self-learning + ontology-guided federation videos
- letta-code-releases: v0.34.72 (Nov 27) latest; ongoing ~1/day cadence

---

## Cross-Source Patterns

**Pattern 1: The "bitter lesson" debate splits the memory community**
- Platforms: HN (719 pts, 214 comments), Qiita (Dec 6), GIGAZINE (Dec 9), CSDN weekly, OceanBase
- Signal: Raw log + SQL outperforms specialized systems at 1/20 cost on English benchmarks (DolphinBench 85.7% vs 70.7%); CN community cites counter-evidence (KG-based ChipXplore 97.39%); JP coverage straightforward; synthesis position emerging: three-tier (hot cache / index / event log) rather than pure binary choice
- Quotes: "My agents perform worse on tasks the more they remember about past conversations" — academia_hack (HN); "知識グラフ不要論の登場により、メモリシステムの設計哲学が根本から問い直されています" (emergence of KG-unnecessary argument forces fundamental rethinking of memory system design philosophy) — GIGAZINE

**Pattern 2: Enterprise context layer convergence continues — Salesforce joins the club**
- Platforms: Web (global), Web (China), Web (Japan), HN
- Signal: Salesforce Dec 3 launch adds to list of AWS (Dec 1 GA), Microsoft (Ignite), Databricks, Snowflake, Neo4j, NVIDIA, Oracle, Alibaba, Google — 14+ vendors now independently converging on knowledge graph + ontology as the agent context layer
- CN community notes "知识图谱不再是高端可选项，而是生产级Agent的标配" (KG no longer premium optional, now standard for production agents)
- Key quote: "three vendors, one bet" — aicontext.substack.com (https://aicontext.substack.com/p/three-vendors-one-bet-what-the-context)

**Pattern 3: OKF ecosystem proliferating (Ruby, Rust, Go, Python implementations active)**
- Platforms: Web (global), HN (ongoing BM25 discussion)
- Signal: serradura/okf (Ruby, 4-gem ecosystem + MCP), W4G1/okf (Rust), okf-memory/okf-agent-memory (Go, v0.9.1) all active; OKF spec at v0.3 (Google, Nov 18) with no v1.0 yet; spec becoming a multi-vendor standard rather than single-vendor tool

---

## Per-Platform Tables

**Hacker News:**
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| gradienthiker | The Bitter Lesson for Agent Memory | 719 | 214 | "Weight space programming during sleep to directly update model weights" | https://news.ycombinator.com/item?id=50779419 |
| kasimlohar | Show HN: Engram – Agent-maintained Markdown knowledge graph in Git | 7 | 4 | "how do you stop memory decay? Important things could be forgotten" | https://news.ycombinator.com/item?id=50834222 |
| ampup_memteam | Show HN: Local agent memory that learns from agent trajectories, in Rust | 13 | 11 | "Haiku from under 7% to over 35% on Orca; costs −25%" | https://news.ycombinator.com/item?id=50856791 |
| cocomem_dev | Show HN: Simple materialization over sessions beats complicated memory | 4 | — | "2.4–4.7× answers right vs Claude Code on its own" | https://news.ycombinator.com/item?id=50842501 |

**Web:**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | Salesforce announcement | https://www.salesforce.com/news/stories/agent-identity-business-context/ | Agent Memory + Agent Identity + Context Assembly GA Dec 3/8 |
| 🌐 | Hatchery bitter lesson essay | https://hatchery.build/blog/the-bitter-lesson-for-agent-memory | Raw log + SQL, DolphinBench 85.7% at $4.73 |
| 🌐 | arXiv:2612.14093 | https://arxiv.org/abs/2612.14093 | Living governed Postgres memory, Dec 8, 97.44% |
| 🌐 | NVIDIA auto-ontology v1.4.0 | https://github.com/NVIDIA/auto-ontology/releases | BigQuery support, conversation answers, Dec 9 |
| 🌐 | AWS COA v0.4.0 releases | https://github.com/aws/context-ontology-accelerator/releases | Visual ontology designer + chat, Dec 7 |
| 🌐 | OMP GitHub PR #53 | https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol | v0.1 runtime merged Dec 7 |
| 🌐 | Foundry IQ what's-new | https://learn.microsoft.com/en-us/azure/search/whats-new | Serverless GA December 2026 |
| 🌐 | AgentKG v0.17.0 PyPI | https://pypi.org/project/agent-kg/0.17.0/ | v0.15.1→v0.17.0 Dec 2–16 |
| 🌐 | Cognee changelog | https://docs.cognee.ai/changelog | v1.6.12 (Dec 4), v1.6.14 (Dec 16 today) |
| 🌐 | serradura/okf | https://github.com/serradura/okf | Ruby OKF ecosystem (MCP, TUI, graph, Claude Code plugin) |
| 🌐 | W4G1/okf | https://github.com/W4G1/okf | Pure-Rust OKF CLI |
| 🌐 | The Agentic Review Salesforce | https://theagenticreview.com/articles/2026-12-04-salesforce-gives-ai-agents-shared-customer-memory-and-individual-identities/ | Scoped identities detail |
| 🌐 | Moor Insights Salesforce | https://moorinsightsstrategy.com/field-notes/salesforce-gives-agents-an-id-badge-and-a-shared-brain/ | Analyst framing |
| 🌐 | Computerworld Salesforce | https://www.computerworld.com/article/4256595/salesforce-rolls-out-agent-identity-and-agent-memory-promising-users-easier-access-to-data-enterprise-wide.html | Enterprise adoption context |
| 🌐 | Neo4j Relate hackathon | https://relate.devpost.com/ | 1,977 participants; ends Dec 16; winners Dec 17 |
| 🌐 | Three vendors one bet | https://aicontext.substack.com/p/three-vendors-one-bet-what-the-context | Context layer convergence |
| 🌐 | TechTarget standardize context | https://techtarget.com/news/move-to-standardize-context-for-ai-is-significant-but-just-a-start/877046 | MCP standardization news |
| 🌐 | OceanBase 3 paradigms | https://open.oceanbase.com/blog/25796261152 | CN: 3 agent memory paradigms 2026 |
| 🌐 | Agentic Review Salesforce | https://theagenticreview.com/articles/2026-12-04-salesforce-gives-ai-agents-shared-customer-memory-and-individual-identities/ | scoped identities |
| 🌐 | last30days.ai bitter lesson | https://last30days.ai/today/2026-12-07/bitter-lesson-for-agent-memory | Aggregated HN/web coverage |
| 🌐 | AI context substack | https://aicontext.substack.com/p/three-vendors-one-bet-what-the-context | Three vendors, one bet |
| 🌐 | Engram GitHub | https://github.com/kasimlohar/engram | Show HN project |
| 🌐 | OMP implementation report | https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol/issues/54 | .mem bundles against v0.6 |
| 🌐 | AmpUp Memory HN | https://news.ycombinator.com/item?id=50856791 | Rust trajectory learning |
| 🌐 | Foundry IQ knowledge graphs | https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/foundry-iq-introducing-knowledge-graphs-engineered-for-agents/4572683 | Entity/topic graph details |
| 🌐 | OKF ecosystem page | https://openknowledgeformat.com/ecosystem | All OKF implementations |
| 🌐 | AgentKG Zenodo | https://zenodo.org/records/24738119 | v0.15.1 release notes |
| 🌐 | AgentKG GitHub | https://github.com/Flux-Frontiers/agent_kg | SQLite + sqlite-vec hybrid |
| 🌐 | CocoMem HN | https://news.ycombinator.com/item?id=50842501 | Simple materialization |
| 🌐 | RAGFlow PR #21413 | https://github.com/infiniflow/ragflow/pull/21413 | Ontology service still open |
| 🌐 | AI learning guides memory | https://ailearningguides.com/ai-agent-memory-mem0-letta-zep/ | Comparative context |
| 🌐 | Developers Digest best memory 2026 | https://www.developersdigest.tech/blog/best-ai-agent-memory-providers-2026 | Memory provider landscape |
| 🌐 | Mnemoverse Q3 2026 | https://mnemoverse.com/docs/library/ai-memory-solutions-2026-q3 | 20pp vendor inflation confirmed |
| 🌐 | NVIDIA auto-ontology NGC | https://catalog.ngc.nvidia.com/orgs/nvidia/-/containers/auto-ontology/- | Container |
| 🌐 | AWS COA docs | https://aws.github.io/context-ontology-accelerator/ | Designer features |
| 🇯🇵 | Qiita/yangon bitter lesson | https://qiita.com/yangon/items/5c2c270dffb88b5c660d | JP full data translation (Dec 6) |
| 🇯🇵 | GIGAZINE bitter lesson | https://gigazine.net/news/20261209-bitter-lesson-for-agent-memory/ | JP mainstream reach (Dec 9) |
| 🇯🇵 | Qiita/ariefwara context layer | https://qiita.com/ariefwara/items/ffe85f2802c8b4f6464a | Practical RAG/KG/memory codesign |
| 🇯🇵 | Zenn/agdexai memory guide 2026 | https://zenn.dev/agdexai/articles/agent-memory-management-2026 | Mem0/Zep/Letta/Cognee comparison |
| 🇯🇵 | Note/samurai_ai Graphiti guide | https://note.com/samurai_ai/n/n2235cf080317 | Pydantic × Graphiti 5× precision |
| 🇯🇵 | Note/shimmyo_lab 3-axis framework | https://note.com/shimmyo_lab/n/nabd7470ab38a | Forms/Functions/Dynamics |
| 🇯🇵 | alphaxiv JP 2611.41223 | https://www.alphaxiv.org/ja/abs/2611.41223 | Olympia summit JP coverage |
| 🇨🇳 | CSDN weekly Nov 30–Dec 7 | https://blog.csdn.net/qq_39302722/article/details/171964894 | Agent infra week review |
| 🇨🇳 | Juejin KG in agent era | https://juejin.cn/post/7659217583691431976 | KG no longer optional (Dec 2026) |
| 🇨🇳 | Juejin ontology strategic return | https://juejin.cn/post/7656270771611140123 | LLM=System 1, KG=System 2 (ongoing) |
| 🇨🇳 | CSDN AI Agent tech map | https://blog.csdn.net/qq_17859117/article/details/163308287 | Ontology as CN engineer baseline |
| 🇨🇳 | Alibaba Cloud Bailian release notes | https://help.aliyun.com/zh/model-studio/application-release-notes | Wiki+KG shipped Nov 24 |
| 🇨🇳 | Zhihu chip+KG perspective | https://zhuanlan.zhihu.com/p/2041662685666862585 | Agent cognitive substrate framing |

---

## Stats Block

```
├─ 🟠 Reddit: 0 threads (no Dec 2026 posts found on-topic)
├─ 🔵 X: 0 posts (excluded per instructions)
├─ 🔴 YouTube: 0 videos
├─ 🟢 HN: 4 stories │ 743 pts │ 229 comments
├─ 🟣 TikTok: 0 videos
├─ 🩷 Instagram: 0 reels
├─ 🦋 Bluesky: 0 posts (no on-topic posts found this cycle)
├─ 📊 Polymarket: 0 markets
├─ 🌐 Web: 36 pages │ 🇯🇵 7 │ 🇨🇳 7
└─ 🗣️ Top voices: @gradienthiker (HN bitter lesson), @academia_hack (HN), @yangon (Qiita), @agdexai (Zenn)
```

---

## Out of Scope but Notable

- **MCP market $28.46B by 2035** (openpr.com, Dec 2026): MCP surpassed 400M monthly SDK downloads, fourfold increase during 2026 — https://openpr.com/news/4715299/model-context-protocol-market-to-reach-usd-28-46-billion-by-2035 — Relevant to this topic's ontology delivery layer but scope is broader MCP infrastructure
- **Microsoft/OpenAI/NVIDIA/Notion working group** on adopting MCP + A2A + Agent Skills standards (techtarget.com) — governance, not specific tool release — https://techtarget.com/news/move-to-standardize-context-for-ai-is-significant-but-just-a-start/877046
- **Liel** (Bluesky sphere, Dec 2026): single-file graph database for local-first AI memory, SQLite-like but graph-native — not enough details to confirm as new independent project, worth monitoring

---

## Data Gaps

- **DuckDuckGo HTML endpoint:** Returned CAPTCHA; Japanese and Chinese passes conducted via WebSearch in native languages and targeted hub fetches instead
- **Bluesky:** No on-topic knowledge graph / ontology / agent memory posts found this cycle
- **Reddit:** No Dec 2026 on-topic posts returned by search (reddit.com excluded per instructions)
- **TikTok / Instagram / YouTube:** Not covered (no results returned by search)
- **RAGFlow PR #21413:** Status still uncertain (open/merged unknown as of Dec 16)
- **Neo4j Relate hackathon winners:** Not yet announced (Dec 17 announcement)
- **Graphiti/Zep:** No new release detected since v0.32.1 (Nov 24)
- **Coverage estimate:** ~78% — missing Reddit, YouTube, TikTok/Instagram, some Bluesky; enterprise web coverage good; research/HN/JP/CN coverage good

---

## Key Quotes

> "My agents perform worse on tasks the more they remember about past conversations. They'll do weird things like ask me to clear something with a coworker they believe is working on related topics." — academia_hack on HN ([link](https://news.ycombinator.com/item?id=50779419))

> "When I stopped allowing claude to put stuff in memory, and purged the memory it had built up over months of use, my results became better almost instantly." — jaapz on HN ([link](https://news.ycombinator.com/item?id=50779419))

> "Letting an agent run SQL queries and FTS5 search over raw event logs sets the Pareto frontier on cost and accuracy." — CocoMem team, Show HN ([link](https://news.ycombinator.com/item?id=50842501))

> "Agent に自身のイベントログに対するSQLクエリと検索を実行させることで、主要なメモリベンチマークのすべてにおいて専門のメモリシステムを上回るか匹敵する" ("Allowing agents to run SQL queries over event logs beats or matches all major benchmarks") — @yangon, Qiita Dec 6 ([link](https://qiita.com/yangon/items/5c2c270dffb88b5c660d))

> "Knowledge graphs are no longer a 'premium optional feature' but standard equipment for production-level Agents" (知識グラフは不再是"高端可选项"，而是生产级Agent的标配) — Juejin Dec 2026 ([link](https://juejin.cn/post/7659217583691431976))

> "There is no magic stuff with this, no vector db or anything, just helped agent search better." — CocoMem developer, HN ([link](https://news.ycombinator.com/item?id=50842501))

> "Context Assembly automatically brings together only the relevant data, business knowledge, and memory an agent needs for the task at hand, based on its identity and permissions." — Salesforce Agent Memory announcement ([link](https://www.salesforce.com/news/stories/agent-identity-business-context/))

> "relation signals reach 97.44 percent accuracy with 100 percent rank neutrality" — arXiv:2612.14093 (Chandan Rajah) ([link](https://arxiv.org/abs/2612.14093))
