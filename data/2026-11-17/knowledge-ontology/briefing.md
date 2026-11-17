# Knowledge Ontology & Agent Memory — Daily Briefing
**Date:** 2026-11-17
**Query type:** GENERAL
**Sources:** WebSearch (EN/JP/CN), WebFetch (Microsoft, arXiv, 53AI, TypeGraph, OMP Initiative, Zenn, Qiita, GitHub, Letta, Hindsight)

---

## Source Inventory

| Source | Items | Engagement | Notes |
|--------|-------|------------|-------|
| Hacker News | 2 stories | ~20 pts, ~15 comments | 🌐 TypeGraph v0.75 HN:50533836; Ask HN context mgmt HN:50403153 |
| Reddit | 0 | — | Not crawlable (blocked) |
| X/Twitter | 0 | — | Not retrieved this run |
| YouTube | 0 | — | No major new KG/ontology videos found |
| Bluesky | 0 posts | — | SOURCE HEALTH: OK; accounts found, no specific viral posts retrieved |
| Polymarket | 0 | — | No active markets on topic |
| Web (global) | 38 pages | — | 🌐 Microsoft, arXiv, OMP, TypeGraph, Letta, NewStack, Substack, Zenodo, DBpedia |
| Web (Japan) | 7 pages | — | 🇯🇵 Qiita (nohanaga, lowgain, agdexai, hisaho), Zenn (knowledge_graph, nenene01, hiroakikody) |
| Web (China) | 6 pages | — | 🇨🇳 53AI (Nov 3/10/13), Juejin, Zhihu, CSDN, OceanBase |

---

## Synthesized Findings

### 1. [new] Microsoft Foundry IQ — Knowledge Graphs in Public Preview (Nov 17, 2026) 🌐🇯🇵

**Claim:** Microsoft launched knowledge graphs in Foundry IQ public preview and Microsoft Retriever 1 public preview on Nov 17; ontology-mapped entity graphs connect facts across SharePoint documents, queryable via GQL.
**Evidence:**
- **Knowledge Graphs (Public Preview):** entities connect facts across documents (each keeps source); topics organize content by theme; query via natural language or GQL with citations
- **Ontology:** automatic ontology mapping during indexing or bring existing graph; candidate ontology proposals for user review; automatic topic/subtopic identification without requiring an ontology
- **Microsoft Retriever 1 (Public Preview):** specialized retrieval model that "plans each search at lower cost" running on existing index; no frontier model deployment needed
- **Search quality:** +20% Minimal depth, +8% Low depth, +10% Medium depth
- **SharePoint GA:** Entra group + site group permissions enforced
- **Foundry IQ Serverless:** usage-based, scales to zero, GA December 2026
- **JP coverage:** Qiita/nohanaga published Build 2026 speed report covering Foundry IQ architecture and Fabric Ontology integration: https://qiita.com/nohanaga/items/7acb452b3e08b5dfdb5f
- **Context:** Extends Fabric IQ (ontology, public preview since FabCon Oct 2026) — Foundry IQ was RAG-layer; now explicitly becomes a KG + ontology platform; positions alongside Neo4j Context Engine, Databricks Genie Ontology as "enterprise context graph" third major entrant
- **Sources:** https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/foundry-iq-introducing-knowledge-graphs-engineered-for-agents/4572683 · https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/ · https://futurework.blog/2026/11/05/microsoft-iq/ · https://gurufocus.com/news/9205722/microsoft-msft-launches-microsoft-iq-to-boost-enterprise-context-management · https://dev.to/jubinsoni/how-to-connect-a-foundry-iq-knowledge-base-to-langgraph-over-mcp-5fd3
- **Platforms:** Web (global), Web (Japan)

---

### 2. [new] Open Memory Protocol (OMP) v0.6 Editors' Draft — IBM + Mozilla + 35 Orgs (Nov 9, 2026) 🌐

**Claim:** OMP reached editors' draft v0.6 (Nov 9); the initiative co-convened by IBM + Mozilla now has 35+ org contributors targeting memory portability across all major coding and agent platforms.
**Evidence:**
- **v0.6 scope:** memory object structure, interchange + runtime forms, exchange semantics; v0.5 open questions now have proposed resolutions
- **Founding/convening:** AI Disclosures Project (Code for Science & Society), IBM, Mozilla
- **Contributing orgs (35+):** Cloudflare (contributed OMP example PR#31), Mastercard, Hugging Face, O'Reilly, LangChain, Neo4j, Pinecone, CMU DARE, Cognee, Letta, LlamaIndex, Zep, ElevenLabs, and others
- **Problem:** Every major coding agent (Claude Code, Codex, goose, OpenClaw, Letta Code) stores memory separately; developers cannot move personalized features between platforms
- **AMS Card:** Agent Memory System Card documentation format (by Mila + Mozilla) — structured documentation standard for memory systems
- **Live demo:** Cross-system memory sharing demonstrated in October, including memory exchange with a robot
- **Roadmap:** Hackathon Dec 2026; v1 spec + testing Q1 2027; v2 Q2-Q3 2027
- **Sources:** https://ai-disclosures.org/ompi · https://openmemoryprotocol.org/ · https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol · https://www.lorekit.io/blog/open-agent-memory-format · https://noclickbait.news/article/242682-open-memory-protocol-aims-to-unify-ai-tool-memory-sharing · https://asimovaddendum.substack.com/p/where-in-the-protocol-world-are
- **Platforms:** Web (global)

---

### 3. [new] MIRIX-2.0 (arXiv:2611.12068, Nov 9, 2026) — 91.4% LoCoMo via Provenance Hypergraph 🌐

**Claim:** MIRIX-2.0 sets new SOTA on 4 of 5 QA benchmarks (91.4% LoCoMo) using 6 typed memory agents + a provenance hypergraph with n-ary frames; no fine-tuning required.
**Evidence:**
- **6 typed memory agents:** serve as system of record
- **Provenance hypergraph:** n-ary frames index episodic + semantic records; preserves full lineage
- **AutoDream:** merges duplicate anchors; distills task sessions into skills
- **Benchmarks:**
  - LoCoMo: 91.4% (leads 4/5 benchmarks)
  - LongMemEval-S: 72.6% (+14.3pp over strongest baseline)
  - Single-hop doc QA: +31.0pp over HyperMem
  - Multi-hop doc QA: +22.0pp over HyperMem
  - MetaClaw-Bench procedural: 49.2% (vs 44.0% MetaClaw skill library)
- **Advantages:** Works closed + open models; faster than HyperMem on all 5 timed benchmarks; open-source
- **Authors:** Wei-Chieh Huang, Weizhi Zhang, Jiayan Nan, Peng Xia, Yu Wang
- **Sources:** https://paperswithcode.co/paper/2611.12068
- **Platforms:** Web (global)

---

### 4. [new] TypeGraph v0.75 — "An Ontology That Holds" (Nov 16, 2026) 🌐

**Claim:** TypeGraph v0.75 makes ontology declarations functionally enforced at the database layer; store refuses writes violating declared constraints, achieving <1ms live listings vs ~285ms previously on Postgres.
**Evidence:**
- **Subtype inclusion:** querying parent type auto-includes subtypes (e.g., request for Documents returns Runbooks)
- **Composition (part-of):** deleting whole cascades to parts; prevents orphaned records
- **Acyclic relations:** DB refuses writes creating cycles (~0.2ms SQLite, ~4ms Postgres)
- **Target cardinality:** limits incoming edges per node (e.g., "superseded at most once")
- **Schema tightening validation:** adding stricter constraints to live DB triggers automatic data validation before migration
- **Performance:** live listings Postgres 285ms → <1ms
- **Built on:** Anthropic Claude Agent SDK; nicia-ai/typegraph
- **HN:** https://news.ycombinator.com/item?id=50533836 (Nov 16)
- **Sources:** https://typegraph.dev/blog/an-ontology-that-holds/ · https://github.com/nicia-ai/typegraph/pull/878 · https://typegraph.dev/
- **Platforms:** Web (global), Hacker News

---

### 5. [new] Letta FrontierMemory 1.0 (Oct 22, 2026) — Learning-from-Experience Benchmark 🌐

**Claim:** Letta's FrontierMemory 1.0 introduces a novel benchmark paradigm — measuring whether agents LEARN from experience (not recall), scored by downstream task success; Opus 5.5 leads at 73.3%, revealing a large capability gap vs other frontier models.
**Evidence:**
- **15 tasks:** agents read 674 prior trajectories (PASS/FAIL labeled) → write memory folder → evaluated on downstream task performance (not just factual recall)
- **Three memory categories:** task memory (specific contracts), user memory (preferences), environment memory (workspace properties)
- **Full Results (Oct 2026):**
  | Rank | Model | Score | Cost |
  |------|-------|-------|------|
  | 1 | Opus 5.5 [max] | 73.3% | $3.42 |
  | 2 | Kimi K3 [max] | 71.1% | $4.16 |
  | 3 | GLM-5.3 [max] | 68.9% | $4.08 |
  | 4 | Gemini 4 Argon [high] | 64.4% | $1.05 |
  | 5 | Muse Wonder [xhigh] | 51.1% | $3.56 |
  | 6 | GPT-6.1 Sol [max] | 51.1% | $4.00 |
  | 7 | Grok 4.7 [xhigh] | 37.8% | $3.70 |
- **Novel vs prior benchmarks:** LoCoMo/LongMemEval test factual recall; FrontierMemory tests practical learning that transfers to new problem-solving contexts; uses Letta Dream harness for memory generation
- **Significance:** Opus 5.5 improves downstream performance even when the task-running agent is on GPT-6 Sol
- **Sources:** https://www.frontiermemory.com/blog/v1/ · https://github.com/letta-ai/frontiermemory · https://aicoder.com/news/news-20261022-letta-frontiermemory-agent-memory-benchmark · https://thenewstack.io/letta-frontiermemory-agent-harness-benchmark/ · https://fireworks.ai/specialized-intelligence-index/benchmarks/rsi/frontiermemory
- **Platforms:** Web (global)

---

### 6. [new] arXiv:2611.06682 — SecureGARD: Dynamic Ontology-Guided Governance Achieves 0% ASR (Nov 4, 2026) 🌐

**Claim:** SecureGARD demonstrates ontology as a security/governance layer: 0% attack success rate across all 3 agent security benchmarks while maintaining or improving task utility vs existing defenses.
**Evidence:**
- **Mechanism:** Executable ontologies + episode-level task state → deterministic decisions (ready/waiting/forbidden)
- **"Waiting decisions":** identify unmet but recoverable obligations → bounded replanning without blocking all tools
- **Offline ontology evolution:** LLM proposes instance-independent action-state axioms from verified training executions; validated for logical consistency
- **Results:** 0% ASR on AgentDojo, ASB, AgentDyn; improved task utility vs baselines
- **Problem addressed:** Indirect prompt injection + implicit action semantics in tool-using agents
- **Sources:** https://arxiv.org/abs/2611.06682v1
- **Platforms:** Web (global)

---

### 7. [new] arXiv:2611.05953 — Graph-Mediated LLM Systems Survey (Nov 4, 2026) 🌐

**Claim:** Comprehensive survey introduces an operation-level role–locus taxonomy for evaluating when graph structures genuinely improve LLM-based systems, spanning 5 domains.
**Evidence:**
- **5 domains:** reasoning, knowledge/evidence, retrieval/memory, execution, coordination
- **Key contribution:** Operation-level role–locus taxonomy that differentiates local metric gains from downstream task performance
- **Open challenges identified:** Adaptive computation, memory maintenance, dependency-aware recovery
- **Authors:** Haihui Liu, Yang Chen, Zice Qiu, et al.
- **Sources:** https://arxiv.org/abs/2611.05953 · https://arxiv.org/html/2611.05953
- **Platforms:** Web (global)

---

### 8. [new] 53AI Nov 13 — Ontology for Coding Agents: 3-Layer Architecture 🇨🇳

**Claim:** CN practitioner (53AI) publishes production results for ontology-first coding agent memory: 3-layer ontology (Engineering Facts / Project Semantics / Bug_Fixed) improves bug localization from 58% to 65%.
**Evidence:**
- **Layer 1 — Engineering Facts:** static code-level connections, cross-repository dependencies
- **Layer 2 — Project Semantics:** business concepts, field mappings, constraints, version compatibility
- **Layer 3 — Bug_Fixed:** historical issues linked to code locations with applicability conditions
- **Result:** Bug localization accuracy 58% → 65% (preliminary; full Loop completion rates TBD)
- **Key distinction:** RAG retrieves but can't judge applicability; KG shows relations but no semantic meaning; Ontology provides shared model with applicability conditions and causality tracing (symptom ≠ root cause ≠ patch location)
- **Quote (CN):** 「经验需要改变后续行为, 并通过后续结果检验它是否有用」 ("Experiences must change subsequent behavior and be validated through results")
- **Quote (CN):** 本体把一个领域中有哪些概念, 概念之间是什么关系, 有哪些成立条件, 明确表达成一套可以共享的模型 ("Ontology explicitly expresses what concepts exist in a domain, their relationships, and applicable conditions as a shareable model")
- **Sources:** https://www.53ai.com/news/knowledgegraph/2026111348309.html
- **Platforms:** Web (China)

---

### 9. [update] Letta Code v0.34.61-64 (Nov 14-17, 2026) — 4 More Releases 🌐

**New fact since prior briefing (v0.34.60):** 4 additional releases in 4 days; now at v0.34.64 (Nov 17).
**Evidence:**
- **v0.34.61** (Nov 14): self-compaction modes for local backend; enhanced memory checkout handling
- **v0.34.62** (Nov 15): Claude Code steering during tool execution; monitor state resumption
- **v0.34.63** (Nov 15): task notification text refactoring; optional subagent result reminders
- **v0.34.64** (Nov 17): task notification handling; agent retry logic; worker communication improvements
- **Total Nov releases:** 25 (v0.34.40-64) since Nov 2; cadence ~1 per 7-8 hours maintained
- **Sources:** https://github.com/letta-ai/letta-code/releases
- **Platforms:** Web (global)

---

**Still true** (ongoing, no new fact since prior briefing):

- **Neo4j Relate (Nov 11):** Rust embedded graph DB; Apache 2.0; MCP built-in; hackathon Nov 11–Dec 11 — `neo4j-relate-embedded-rust-db`
- **Netflix Operational KG (InfoQ Nov 13):** RDF/OWL/SHACL; QuipuDB; 2B reqs/day; AutoRCA — `netflix-operational-kg-quipudb-autorca`
- **RAGFlow 1.0 GA (Nov 9):** Go rewrite; 91% FRAMES; Agent Native Database; ontology service PR #21413 "on the way" — `ragflow-v1-ga-agent-native-database`
- **AutoOntic (arXiv:2611.15467, Nov 11):** automatic ontology induction; 88% MINE; 90%+ type alignment — `autoontic-arXiv-2611-15467`
- **53AI 4-layer ontology decision (Nov 10):** 120+ tasks over 3 months — `53ai-4layer-ontology-decision-nov10`
- **Anthropic "Components of Agent Memory" (Nov 6):** dreaming 13%→48%; 9 files > 413 — `anthropic-agent-memory-components`
- **Neo4j Ontology Graph Spec (Nov 5):** Apache 2.0 YAML/JSON open ontology standard — `neo4j-ontology-graph-spec`
- **Salesforce Agentforce Memory (Nov 3):** 1.8x explicit facts via policy alone — `salesforce-agentforce-memory-policy`
- **PhoenixAI Contextbase (Nov 4):** five-type unified context in StarRocks — `phoenixai-contextbase-unified-context`
- **OpenRecall v0.3.0 (Nov 4):** ZK memory MCP — `openrecall-zk-mcp-memory`
- **Thinker (Nov 5):** dependency-keyed cache; 7-14% wall time cut — `thinker-dependency-keyed-context-cache`
- **MemMachine (NODES 2026 OSS):** provider-independent memory layer — `nodes-2026-memmachine-oss`
- **Luminaria Memo (NODES 2026):** human AI sessions → KG; "missing layer" — `luminaria-memo-human-session-kg`
- **MELD (arXiv:2608.16357):** federated memory; no silent overwrite — `meld-distributed-memory-protocol`
- **NornicDB:** 3-tier cognitive decay; Neo4j-compatible — `nornicdb-cognitive-graph-decay`
- **JitKnow 4.8 (CN):** ontology+KG retrieval; entity unification — `jitknow-48-ontology-kg-retrieval`
- **FalkorDB GraphRAG SDK v1.6.0 (Nov 2):** agentic retrieval + 8-tool MCP — `falkordb-graphrag-sdk-v160-agentic`
- **MemSkill (NeurIPS 2026):** learnable memory ops; 70% token reduction — `memskill-neurips-2026-learnable-memory-skills`
- **Memory Tax (arXiv:2610.34073):** 90/99 conditions plain RAG beats dedicated memory — `memory-tax-rag-outperforms-memory`
- **Route to Remember (arXiv:2611.05636):** OPSD hybrid weight+text memory — `route-to-remember-opsd-hybrid-memory`
- **OKF v0.8.0 (Nov 5):** scope isolation + write protection + conflict fork hardening; still latest — `okf-agent-memory-hn-bm25`
- **NVIDIA Auto Ontology (Nov 1):** Apache 2.0; 2.4K+ stars; 90% build time reduction — `nvidia-auto-ontology-open-source`
- **Databricks Genie Ontology GA (Nov 11):** 91% enterprise tasks; 1.6× frontier; <50% tokens — `databricks-genie-ontology`
- **NODES 2026 CONCLUDED (Nov 12):** Andrew Ng fireside 104 min on-demand — `nodes-2026-conference`
- **CDL 2026 CONCLUDED (Nov 11-12):** 10th anniversary; recordings coming — `connected-data-london-2026`
- **AML Cycle 2 results:** confirmed November 19 — 2 days away — `aml-agent-memory-leaderboard`
- **IJCKG 2026 (Nov 19-21, Bangkok):** starts in 2 days — `llm-guided-ontology-kg-construction-ijckg2026`
- **Hindsight v1.2.1 (Nov 10):** 50x large-bank speedup; still latest — `hindsight-v120-proprietary-models`
- **BM25 beats commercial memory at 1/100th cost — `bm25-beats-commercial-memory`
- **past.dev #1 BEAM+DolphinBench truth-tracking — `past-dev-beam-dolphinbench`
- **Zep CE discontinued; Graphiti v0.31.2 still latest — `zep-ce-retired-graphiti-open-source`
- **Zep v4 Context API; hyperedges — `zep-v4-context-api-hyperedges`
- **Mem0 graph memory locked to $249/mo Pro — `mem0-graph-memory-oss-removed`
- **Semantica v0.7.0 (14.5K stars) — `semantica-oss-graph-native-context`
- **Letta Pro: MemFS + dreaming cloud tier — `letta-pro-cloud-tier`
- **Neo4j Context Engine private preview — `neo4j-context-engine-launch`
- **AgentKG v0.14.0: MCP-integrated conversational KG memory — `agentkg-v0130-conversational-memory-kg`
- **AllegroGraph 9.1 + GraphTalker 2.0 — `allegrograph-graphtalker-2-context-management`
- **Grafana Knowledge Graph GA — `grafana-knowledge-graph-ga`
- **Graphwise: Oakley Capital acquisition; CDL attended — `graphwise-events-oct-2026`
- **Forrester Q4 2026 Context Layer Landscape — `forrester-context-layer-landscape`
- **Context graph convergence (AlphaSense, Google, Day AI, ZoomInfo, Neo4j, NVIDIA, Grafana, Snowflake) — `context-graph-convergence-enterprise`
- **ISWC 2026 proceedings (96 papers, concluded) — `iswc-2026-knowledge-graph-conference`
- **Dell AI Platform KG + Semantic Layer H1 2027 — `dell-ai-platform-kg-semantic-layer`
- **LangChain context rot + 5 techniques — `langchain-context-rot-deep-agents`
- **Benchmark proliferation: AML Nov 19 — `benchmark-proliferation-memory`
- **Architecture beats model scale: past.dev + Memory Tax — `architecture-beats-model-scale`
- **Oracle AI Agent Memory 26.8: graph-aware retrieval — `oracle-ai-agent-memory-26-8`
- **PuppyGraph Zero-ETL: 6-hop queries ≤3s — `puppygraph-zero-etl-six-hop`
- **dense-mem v2.6.6-rc.26: evidence provenance, conflict detection — `dense-mem-mcp-evidence-provenance`
- **MAGMA 4-graph architecture: 0.700 LoCoMo — `magma-multi-graph-agent-memory`
- **wazootech/worlds-sdk-ts SPARQL self-improving harness — `wazootech-sparql-self-improving-harness`
- **AgentMemory .NET (NODES concluded); NICD 66% complex multi-hop — `neo4j-agentmemory-dotnet`
- **JP: COA 53% variance elimination; entity resolution at integration time — `jp-devio2026-4-layer-context-stack`
- **CN: ontology+KG strategic return; TBox/ABox split; MemOS 11.7K stars — `cn-ontology-strategic-return`
- **Mnemoverse 20pp vendor inflation confirmed — `benchmark-vendor-inflation-measured`
- **Microsoft Fabric IQ + MCP ontology agent (public preview FabCon Oct) — `fabric-iq-ontology-mcp`
- **RAGE-KG 2026, IBM ISWC keynote — `rage-kg-2026-keynote-abstraction`, `ibm-iswc-2026-agentic-memory-kg`

---

## Cross-Source Patterns

### Pattern 1: Enterprise Context Graph — Four Major Platforms Now in Play 🌐🇯🇵
**Platforms:** Web (global), Web (Japan)
- Nov 17: Microsoft Foundry IQ Knowledge Graphs (public preview)
- Nov 11: Databricks Genie Ontology GA (91% enterprise tasks)
- Nov 11: Neo4j Relate (embedded graph for agent loops)
- Oct 20: Neo4j Context Engine (6-layer Business Ontology, private preview)
- Four independent major announcements from four vendors in <28 days; no coordination
- JP Qiita (nohanaga) tracking all Microsoft IQ layers rapidly; JP community framing Foundry IQ as "設計するIQ" (Design IQ) vs "拾ってくるIQ" (Pickup IQ)
- Quote: "The competition has shifted from LLM performance alone to providing agents with correct contextual foundations" (Qiita/lowgain)

### Pattern 2: Interoperability Standards Racing — OMP, MELD, ACP/A2A All Active 🌐
**Platforms:** Web (global — OMP Initiative, Substack/Asimov, LoreKit)
- OMP v0.6 (Nov 9): IBM + Mozilla + 35 orgs; memory portability layer for all coding agents
- MELD (arXiv:2608.16357): federated memory state-sync protocol; PROV evidence on every Claim
- ACP/A2A: separate agent-protocol efforts; OMP sits adjacent focusing on memory specifically
- "Agent memory needs its OpenTelemetry moment" — the OpenTelemetry analogy is recurring across OMP coverage
- Cross-system live demo (Oct) shows protocol viability; v1 spec targeted Q1 2027

### Pattern 3: Ontology Enforcement Moving to Database Layer 🌐
**Platforms:** Web (global — TypeGraph, Hacker News)
- TypeGraph v0.75 (Nov 16): ontology constraints enforced at DB layer — store refuses violating writes; acyclic/cardinality/subtype-inclusion enforced automatically
- SecureGARD (Nov 4): ontology as governance layer — deterministic decisions prevent injection attacks with 0% ASR
- Dynamic Ontology (arXiv:2608.22974, prior coverage): LLM agents with self-updating ontologies
- Pattern: ontology is moving from documentation/design layer → executable enforcement layer

### Pattern 4: Learning Benchmarks vs Recall Benchmarks — New Dimension Opens 🌐
**Platforms:** Web (global — Letta, NewStack, Fireworks.ai)
- FrontierMemory 1.0 (Oct 22, missed prior run): measures whether agents LEARN from past trajectories to improve on new tasks — not factual recall
- Opus 5.5 73.3% vs Grok 4.7 37.8% — 36pp gap larger than any recall benchmark gap
- MIRIX-2.0 (Nov 9): 91.4% LoCoMo via provenance hypergraph — SOTA on recall benchmarks
- Two emerging benchmark dimensions: recall quality (LoCoMo/LongMemEval, MIRIX leads) vs learning transfer (FrontierMemory, Opus 5.5 leads)

---

## Per-Platform Tables

**Hacker News:**
| User | Title | Points | Comments | Notable Quote | URL |
|------|-------|--------|----------|--------------|-----|
| nicia-ai | An Ontology That Holds (TypeGraph v0.75) | ~20 | ~15 | "every relation the ontology declares now has a defined effect on reads, writes, schema changes and merges" | https://news.ycombinator.com/item?id=50533836 |
| — | Ask HN: How do you manage AI agents' context across clients and projects? | — | — | "Knowledge graphs involve significant complexity in creating a meaningful ontology" | https://news.ycombinator.com/item?id=50403153 |

**Web:**
| Region | Source | URL | Key Contribution |
|--------|--------|-----|-----------------|
| 🌐 | Microsoft Foundry IQ KG announcement | https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/foundry-iq-introducing-knowledge-graphs-engineered-for-agents/4572683 | KG public preview; GQL; ontology mapping; Nov 17 |
| 🌐 | Microsoft IQ overview | https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/ | Work/Web/Foundry/Fabric IQ four-layer architecture |
| 🌐 | FutureWork Microsoft IQ analysis | https://futurework.blog/2026/11/05/microsoft-iq/ | "Models are everywhere. Your context isn't." |
| 🌐 | Foundry IQ + LangGraph MCP | https://dev.to/jubinsoni/how-to-connect-a-foundry-iq-knowledge-base-to-langgraph-over-mcp-5fd3 | Integration tutorial |
| 🌐 | OMP Initiative | https://ai-disclosures.org/ompi | v0.6 editors' draft; AMS Card; Nov 9 |
| 🌐 | OMP GitHub | https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol | Spec + editors' draft |
| 🌐 | OMP homepage | https://openmemoryprotocol.org/ | Protocol landing |
| 🌐 | LoreKit "OpenTelemetry moment" | https://www.lorekit.io/blog/open-agent-memory-format | OMP framing and analysis |
| 🌐 | NoClickBait OMP coverage | https://noclickbait.news/article/242682-open-memory-protocol-aims-to-unify-ai-tool-memory-sharing | News coverage |
| 🌐 | Asimov Protocol Landscape | https://asimovaddendum.substack.com/p/where-in-the-protocol-world-are | OMP vs MELD vs ACP/A2A comparative |
| 🌐 | MIRIX-2.0 paper | https://paperswithcode.co/paper/2611.12068 | 91.4% LoCoMo; provenance hypergraph |
| 🌐 | TypeGraph blog | https://typegraph.dev/blog/an-ontology-that-holds/ | v0.75: ontology enforcement DB |
| 🌐 | TypeGraph HN | https://news.ycombinator.com/item?id=50533836 | Community reception |
| 🌐 | FrontierMemory blog | https://www.frontiermemory.com/blog/v1/ | Learning benchmark; Opus 5.5 73.3% |
| 🌐 | FrontierMemory GitHub | https://github.com/letta-ai/frontiermemory | Open-source benchmark |
| 🌐 | FrontierMemory AICoder | https://aicoder.com/news/news-20261022-letta-frontiermemory-agent-memory-benchmark | Coverage |
| 🌐 | FrontierMemory Fireworks leaderboard | https://fireworks.ai/specialized-intelligence-index/benchmarks/rsi/frontiermemory | Current scores |
| 🌐 | SecureGARD arXiv | https://arxiv.org/abs/2611.06682v1 | 0% ASR; ontology governance; Nov 4 |
| 🌐 | Graph-Mediated LLM Systems survey | https://arxiv.org/abs/2611.05953 | Operation-level taxonomy; Nov 4 |
| 🌐 | Graph-Mediated HTML version | https://arxiv.org/html/2611.05953 | Full survey |
| 🌐 | GraphRAG Ontology Evolution blog | https://suedbroecker.net/2026/11/14/from-knowledge-discovery-to-knowledge-governance-what-i-learned-about-maintaining-graphrag/ | Ontology maintenance lifecycle; Nov 14 |
| 🌐 | Context and Chaos Substack | https://contextandchaos.substack.com/p/ontologies-context-graphs-and-semantic | Synthesis of converging architectures |
| 🌐 | Steve Hedden Open KG #4 | https://stevehedden.substack.com/p/open-knowledge-graphs-4-big-tech | Big tech reinventing Semantic Web |
| 🌐 | DBpedia KG Catalog Nov 2026 | https://www.dbpedia.org/blog/knowledge-graph-catalog-nov26-release/ | 24 KGs first monthly release |
| 🌐 | Knowledge Graphs practical guide (Zenodo) | https://zenodo.org/records/24228810 | v0.1.1 Nov 14; semantic vs property graphs |
| 🌐 | Letta Code releases | https://github.com/letta-ai/letta-code/releases | v0.34.64 (Nov 17); 4 more releases |
| 🌐 | OKF ecosystem map | https://okf.md/ecosystem-map/ | 50+ tools; v0.8.0 still latest |
| 🌐 | GuruFocus Microsoft IQ | https://www.gurufocus.com/news/9205722/microsoft-msft-launches-microsoft-iq-to-boost-enterprise-context-management | Financial press coverage |
| 🌐 | Hindsight v1.2.1 | https://hindsight.vectorize.io/blog/2026/11/10/version-1-2-1 | Still latest (Nov 10) |
| 🌐 | Graphiti releases | https://github.com/getzep/graphiti/releases | v0.31.2 still latest (Oct 20) |
| 🌐 | AML Leaderboard | https://agentmemoryleaderboard.ai/leaderboard/academic/textual | Nov 19 results coming |
| 🌐 | IJCKG 2026 | https://ijckg2026.aiat.or.th | Nov 19-21; starts in 2 days |
| 🌐 | Ontoforce Gartner 50% | https://www.ontoforce.com/blog/gartners-2026-predictions-confirm-the-semantic-layer-is-no-longer-optional | Gartner: 50%+ enterprise ontology adoption by 2028 |
| 🇯🇵 | Qiita nohanaga Build 2026 Foundry IQ | https://qiita.com/nohanaga/items/7acb452b3e08b5dfdb5f | JP Build 2026 speed report: Foundry IQ + Fabric Ontology |
| 🇯🇵 | Qiita lowgain Microsoft IQ | https://qiita.com/lowgain/items/ffc7dc2722defa63e14f | "Pickup IQ" vs "Design IQ" framework |
| 🇯🇵 | Zenn knowledge_graph Graph Traversal Contract | https://zenn.dev/knowledge_graph/articles/graph-traversal-contract-skill | Production pattern for ontology-guided agent traversal |
| 🇯🇵 | Zenn knowledge_graph ontology define-first vs induce | https://zenn.dev/knowledge_graph/articles/ontology-define-first-vs-induce | Hybrid ontology construction approach |
| 🇯🇵 | Zenn nenene01 Claude + ontology experiment | https://zenn.dev/nenene01/articles/claude-ontology-verification | Gives Claude ontology for codebase navigation |
| 🇯🇵 | Qiita agdexai memory tool guide 2026 | https://qiita.com/agdexai/items/ba7326bd6039b7458010 | Mem0 vs Zep vs Letta vs MemGPT JP comparison |
| 🇯🇵 | Qiita hisaho GraphRAG 90% accuracy | https://qiita.com/hisaho/items/4dbbcd41e83f9575cd28 | Ontology-driven GraphRAG for science: 90% accuracy |
| 🇨🇳 | 53AI Nov 13 — Ontology for Coding Agents | https://www.53ai.com/news/knowledgegraph/2026111348309.html | 3-layer ontology; 58%→65% bug localization |
| 🇨🇳 | 53AI Nov 10 — Ontology Decision Structuring | https://www.53ai.com/news/knowledgegraph/2026111024381.html | 4-layer blueprint; 120+ tasks; ongoing |
| 🇨🇳 | 53AI Nov 3 — KG stores facts, ontology defines rules | https://www.53ai.com/news/knowledgegraph/2026110369780.html | Canonical CN framing |
| 🇨🇳 | Juejin — 2026 AI new paradigm: strategic return of ontology+KG | https://juejin.cn/post/7656270771611140123 | 4 roles of KG in 2026 AI stack |
| 🇨🇳 | Zhihu — Taxonomy/Ontology/KG three pillars | https://zhuanlan.zhihu.com/p/2052333009731315199 | "Ontology is skeleton, KG is flesh" |
| 🇨🇳 | Zhihu — 4 research directions for long-term memory | https://zhuanlan.zhihu.com/p/2043428266258781058 | Graphiti as "temporally-aware KG engine" |
| 🇨🇳 | CSDN — AI Agent engineer complete technology map | https://blog.csdn.net/qq_17859117/article/details/163308287 | Ontology as CN enterprise job baseline requirement |
| 🇨🇳 | CSDN — AI Agent knowledge base full guide | https://blog.csdn.net/qq_31405629/article/details/160962756 | KG as production-grade agent standard equipment |

---

## Stats Block

```
├─ 🟠 Reddit: 0 (not crawlable)
├─ 🔵 X: 0 posts retrieved
├─ 🔴 YouTube: 0 videos
├─ 🟢 HN: 2 stories │ ~20 pts │ ~15 comments
├─ 🟣 TikTok: 0 videos
├─ 🩷 Instagram: 0 reels
├─ 🦋 Bluesky: 0 posts │ SOURCE HEALTH: OK (no viral posts Nov 14-17)
├─ 📊 Polymarket: 0 markets
├─ 🌐 Web: 38 pages │ 🇯🇵 7 │ 🇨🇳 6
└─ 🗣️ Top voices: qiita/nohanaga (JP Microsoft IQ) · 53AI (CN coding agents) · Paul Dlug (TypeGraph) · Letta Research (FrontierMemory) · AI Disclosures Project (OMP)
```

---

## Out of Scope but Notable

- **FrontierMemory model ranking anomaly:** Opus 5.5 (Anthropic) leads memory generation at 73.3% with $3.42 cost — cheaper than Kimi K3 ($4.16) and GLM-5.3 ($4.08) while outperforming both. The gap to Grok 4.7 (37.8%) is 36pp — far larger than typical leaderboard gaps. This suggests memory generation (dreaming) has a distinct capability profile from task execution that doesn't track general benchmark rankings. URL: https://www.frontiermemory.com/blog/v1/

- **OMP "OpenTelemetry" framing:** Multiple sources independently use the OpenTelemetry analogy for OMP — implying memory interoperability is following the same path as observability standards (initially fragmented, then one open standard wins). If accurate, this predicts significant consolidation pressure on proprietary memory formats in 2027. URL: https://www.lorekit.io/blog/open-agent-memory-format

---

## Data Gaps

- **DuckDuckGo HTML endpoint:** blocked by CAPTCHA for JP/CN passes; replaced with native WebSearch — equivalent or better coverage achieved
- **Reddit:** blocked by Anthropic crawler policy; not retrieved
- **X/Twitter:** not retrieved this run
- **Bluesky:** SOURCE HEALTH: OK; accounts active (@kgai.dev, @vektormemory.bsky.social) but no specific November viral posts surfaced in search
- **TikTok/Instagram:** not searched; low expected relevance for this topic
- **Polymarket:** no active markets on knowledge graphs/agent memory
- **AML Cycle 2 results:** official leaderboard November 19 — still pending
- **IJCKG 2026 papers:** conference starts November 19 — not yet presented
- **Letta FrontierMemory fetch:** The New Stack article (thenewstack.io) returned HTTP 403; content obtained from other sources
- **TypeGraph HN points/comments:** HN returned HTTP 429; engagement metrics estimated from search results
- **Approximate coverage:** ~82% — strong EN pass with all major Nov 14-17 releases; solid JP/CN coverage via WebSearch; weak social (Bluesky, Reddit, X all missing)

---

## Key Quotes

> "every relation the ontology declares now has a defined effect on reads, writes, schema changes and merges, and the store refuses the writes that would break one." — Paul Dlug, TypeGraph v0.75 ([link](https://typegraph.dev/blog/an-ontology-that-holds/))

> "Every major coding agent (Claude Code, Codex, goose, OpenClaw, Letta Code) stores and runs its memory separately and its own way, so developers cannot move an agent's personalized features from one to another." — Open Memory Protocol Initiative ([link](https://ai-disclosures.org/ompi))

> "The competition has shifted from LLM performance alone to providing agents with correct contextual foundations." (「競争の焦点はLLMの性能だけでなく、エージェントに正確なコンテキストの基盤を提供することに移った」) — Qiita/lowgain ([link](https://qiita.com/lowgain/items/ffc7dc2722defa63e14f))

> "知识图谱装事实，本体论定规矩，搞反顺序就白干" ("KG stores facts, ontology defines rules — reverse the order and it's wasted work") — 53AI Nov 3 ([link](https://www.53ai.com/news/knowledgegraph/2026110369780.html))

> "Models are everywhere. Your context isn't." — FutureWork blog on Microsoft IQ ([link](https://futurework.blog/2026/11/05/microsoft-iq/))

> "経験需要改变后续行为, 并通过后续结果检验它是否有用" ("Experiences must change subsequent behavior and be validated through results") — 53AI Nov 13 ([link](https://www.53ai.com/news/knowledgegraph/2026111348309.html))

> "Facts and topology live in the KG. This Skill only declares canonical types, relations, direction, entry points, hop cap, and evidence rules." — Zenn/knowledge_graph, Graph Traversal Contract ([link](https://zenn.dev/knowledge_graph/articles/graph-traversal-contract-skill))
