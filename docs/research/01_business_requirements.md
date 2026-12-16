# 01. Business & Operational Requirements — The Arc

## 1. Conceptual Inspiration vs. Deliberate Divergence (Project Arcadia)

**Project Arcadia** (France's sovereign AI-enabled C2 initiative under AMIAD/DGA) provides a clear set of high-level operational concepts for modern, contested-environment C2. **The Arc** adopts those *strategic principles* while intentionally rejecting Arcadia's heavy institutional, hardware, and vendor-specific design.

| Dimension | Project Arcadia (Reference Concept) | What The Arc Adopts (Idea & Requirement) | What The Arc Intentionally Does NOT Copy |
| :--- | :--- | :--- | :--- |
| **Core Mission** | Compress the OODA loop to overcome the "digital fog of war" | Real-time sensor-to-decision compression across PMDL intelligence and ISC swarms | Nation-state armored division doctrine & legacy battlefield radio hierarchies |
| **Topology** | Decentralized mesh of tactical edge servers (Galaad) | Edge-capable, DDIL-resilient nodes that run autonomously when disconnected | Custom ruggedized military vehicle server racks & proprietary defense hardware |
| **Cognitive Layer** | Sovereign domain-tuned LLM (Berthier-24B) acting as a synthetic staff officer | Local/sovereign open-weight LLM + agentic orchestration for SMEAC/OPORD synthesis & COA generation | Multi-million-euro supercomputer pre-training (ASGARD/CEA) as a prerequisite |
| **Execution Coupling** | Bidirectional augmentation of SICS (Scorpion vehicles/drones) | Bidirectional augmentation of **ISC** via MCP tools, Temporal workflows, and MQTT telemetry | Proprietary Atos/Eviden SICS APIs & manned armored vehicle tablets |
| **Multi-Domain COP** | Tactical COP + Electromagnetic COP (COP EM / BRCE) | Extensible multi-layer COP supporting physical tracks, threat envelopes, and EW/cyber/RF anomalies | Dedicated national SIGINT/EW regiment organizational structure |
| **Security Model** | Zero-Trust + Data-Centric Security (DCS) for coalition need-to-know | Attribute-based, object-level encryption & zero-leakage multi-tenant RBAC | Classified national cryptographic hardware modules (use open standards like OpenTDF/SPIFFE) |
| **Ethics & Control** | Strict Human-in-the-Loop (HITL) aligned with IHL | Hard-enforced HITL/HOTL gates in code for high-impact and ROE-sensitive actions | Paper-only governance; The Arc enforces HITL cryptographically and via Temporal signals |
| **Interoperability** | NATO FMN & STANAG compliance | Open protocols (MCP, MQTT, CoT/TAK, STANAG-inspired SMEAC/OPORD schemas) | Heavy multi-year NATO CWIX certification overhead in MVP phases |
| **Adaptability** | Static model updates on release cycles | **The Arc Differentiator**: Governed, continual self-learning from AARs & mission feedback | Unbounded runtime self-modification without evaluation gates |

---

## 2. Target Stakeholders & User Personas

| Persona | Primary Goals | Key Interactions with The Arc |
| :--- | :--- | :--- |
| **Tactical Commander** | Maintain battlespace clarity, issue high-level intent, approve/reject high-impact actions rapidly | Reviews synthesized COP, compares AI-generated Courses of Action (COAs), approves/rejects HITL gates, signs off on SMEAC orders |
| **Staff Officer / Intelligence Analyst** | Fuse multi-source telemetry, OSINT, and threat graphs; draft OPORDs/SMEACs 3–4× faster | Queries PMDL via natural language, validates cross-source correlations, edits AI-drafted SMEAC orders, runs AAR reviews |
| **Swarm Operator (ISC Bridge)** | Monitor drone fleet health, airspace safety (SORA 2.5), and mission execution | Monitors live drone telemetry & YOLO-E detections, intervenes on exceptions/aborts, tunes safety envelopes |
| **AI Governance & Security Auditor** | Ensure zero-trust compliance, prevent prompt/data poisoning, audit self-learning changes | Reviews cryptographic AAR audit logs, approves/rejects learned SOP promotions, monitors red-team/eval metrics |

---

## 3. Functional Requirements (`FR`)

### 3.1 Cognitive OODA & Decision Support
* **`FR-01` — Continuous Multi-Source Orientation**: The Arc MUST continuously ingest and correlate structured telemetry, computer-vision detections (ISC YOLO-E), geospatial/threat zones, and OSINT/graph intelligence from PMDL to maintain a live, queryable situational model.
* **`FR-02` — Anomaly & Micro-Event Correlation**: The Arc MUST detect compound patterns across disparate feeds (e.g., correlating a drone visual detection with an RF/EW anomaly or historical Memgraph entity) and surface prioritized tactical alerts with confidence scores and source citations ("glass-box" provenance).
* **`FR-03` — Course of Action (COA) Generation & Comparison**: Given a Commander's Intent or an emerging threat alert, The Arc MUST generate 2–3 distinct tactical Courses of Action (e.g., *Conservative/Low-Risk*, *Balanced*, *Rapid/High-Tempo*) detailing resource utilization (swarm battery, airframes), risk against known threat envelopes, and estimated time to objective.
* **`FR-04` — Synthetic Staff Officer (SMEAC / OPORD Drafting)**: The Arc MUST translate natural-language commander intent and consolidated field reports into structured, schema-validated **SMEAC** orders (compatible with ISC's `ingest_smeac` contract) and standardized operational summaries (SITREP/OPORD).

### 3.2 Bidirectional Swarm Command & Execution (ISC Integration)
* **`FR-05` — Scoped Command Dispatch**: The Arc MUST dispatch validated SMEAC orders and swarm tasks to ISC exclusively through authenticated, least-privilege **MCP JSON-RPC** tool calls using ephemeral Just-In-Time (JIT) scoped tokens (`swarm:{id}:orders:write`, etc.).
* **`FR-06` — Live Mission Supervision & Dynamic Re-Tasking**: The Arc MUST monitor active ISC Temporal workflow states and live drone telemetry. When mission anomalies occur (e.g., drone battery critical, link degradation, new threat zone detected in Memgraph), The Arc MUST propose dynamic re-routing or re-tasking plans.
* **`FR-07` — Multi-Domain Common Operational Picture (COP)**: The Arc MUST provide a unified tactical map combining Blue Force Tracking (ISC drones/assets), Red/Unknown detections (PMDL Memgraph `:TargetObservation`), geofences/SORA envelopes, and extensible overlay layers (RF/EW jamming zones, weather, logistics).

### 3.3 Governed Self-Learning & Adaptation
* **`FR-08` — Automated After-Action Review (AAR) Generation**: After every mission (or on-demand), The Arc MUST query PMDL's DuckDB Parquet telemetry and Memgraph event lineage to produce a structured AAR: planned vs. actual execution, energy/battery efficiency, detection accuracy, HITL latency, and constraint violations.
* **`FR-09` — 3-Tier Continual Memory**: The Arc MUST maintain persistent, structured memory separated into:
  1. *Episodic Memory*: Timestamped mission narratives, decisions, and outcomes.
  2. *Semantic Memory*: Verified battlefield facts, asset capabilities, and doctrinal rules (backed by PMDL Memgraph + KDG).
  3. *Procedural Memory*: Reusable tactical playbooks, prompt templates, and multi-step coordination skills.
* **`FR-10` — Gated Self-Improvement (Human-Approved Promotion)**: During offline/idle windows ("sleep-time compute"), the self-learning agent MUST analyze AARs and operator corrections to draft *candidate* improvements (refined heuristics, updated playbooks, improved SMEAC templates). Candidate updates MUST pass automated regression/simulation checks and receive explicit human approval before entering active C2 execution.

### 3.4 Human Governance & Interoperability
* **`FR-11` — Tiered Human-in-the-Loop (HITL) / Human-on-the-Loop (HOTL)**: Every autonomous action MUST be classified by impact tier. Low-risk read/analysis actions execute autonomously; medium-risk tactical re-routing supports HOTL (veto window); high-impact actions (strike/engagement, ROE overrides, restricted airspace entry, mass abort) MUST block on cryptographic HITL commander approval with fail-safe timeout behavior.
* **`FR-12` — Open Standards & Coalition Interoperability**: The Arc MUST expose clean, open, versioned interfaces (OpenAPI/REST, MCP, MQTT/NATS, and optional Cursor-on-Target / CoT for TAK ecosystems) so external sensors, allied C2 tools, or new effector swarms can plug in without modifying core logic.

---

## 4. Non-Functional Requirements (`NFR`)

| ID | Category | Requirement | Target / Verification Metric |
| :--- | :--- | :--- | :--- |
| **`NFR-01`** | **DDIL & Edge Autonomy** | Must operate in Denied, Degraded, Intermittent, and Limited bandwidth conditions. Loss of uplink to cloud/HQ must not halt local C2, local LLM inference, or local PMDL/ISC execution. | 100% core OODA & SMEAC loop continuity with external internet severed; automatic CRDT/event reconciliation on reconnect. |
| **`NFR-02`** | **OODA Tempo & Latency** | Cognitive support must accelerate, never bottleneck, tactical decisions. | Telemetry-to-COP render < 500 ms; Anomaly alert < 2 s; Draft SMEAC/COA generation < 10 s on local 24B LLM (or < 3 s on compact edge model). |
| **`NFR-03`** | **Zero-Trust & DCS** | Security must be enforced at the workload and data-object level, assuming the network may be compromised. | mTLS/SPIFFE between services; ABAC policy enforcement (OPA/Cedar); 0% cross-project/cross-coalition existence leakage (extending PMDL's RBAC). |
| **`NFR-04`** | **Adversarial AI Resilience** | System must resist prompt injection via untrusted sensor/OSINT inputs, memory poisoning, and supply-chain skill attacks. | Strict data/instruction separation; sandboxed tool execution (Wasm/microVM/rootless container); zero unsigned third-party skills allowed. |
| **`NFR-05`** | **Deterministic Auditability** | Every observation, LLM prompt/response, tool call, HITL decision, and memory mutation must be immutably logged. | Tamper-evident, cryptographically signed AAR & decision audit bundles (extending ISC's signing pipeline). |
| **`NFR-06`** | **Zero-JVM Lean Footprint** | Align with PMDL's philosophy: deployable on a single Linux VM or ruggedized edge server without heavy JVM/Hadoop/Spark clusters. | Core stack (excluding optional Gazebo 3D sim & heavy 24B GPU VRAM) runnable within 8–16 GB RAM on a single Linux host. |
| **`NFR-07`** | **Explainability ("Glass Box")** | No opaque black-box orders. Every recommendation must include verifiable citations (Parquet query, Memgraph node ID, doctrinal rule). | 100% of COA and SMEAC proposals linked to traceable evidence IDs in UI and audit log. |
| **`NFR-08`** | **Sovereignty & Open Weights** | Must support 100% offline, self-hosted open-weight LLMs (e.g., Mistral/Berthier, Qwen, Llama) with pluggable provider abstraction. | Zero hard-coded SaaS LLM APIs; seamless switch between local vLLM/Ollama and remote APIs via config. |
| **`NFR-09`** | **Fault Tolerance & Durability** | Long-running C2 missions and HITL waits must survive process crashes, power loss, and network flaps. | Durable workflow execution (Temporal) with crash-resilient local telemetry buffering (PMDL disk buffer / NATS JetStream). |

---

## 5. Capabilities Traceability Matrix (Arcadia → The Arc → PMDL & ISC)

| Arcadia Pillar | The Arc Requirement | Already Provided by PMDL | Already Provided by ISC | Net-New Capability The Arc Must Build |
| :--- | :--- | :--- | :--- | :--- |
| **OODA Compression** | `FR-01`, `FR-02`, `FR-03` | DuckDB analytics, Memgraph KDG, 6-tool read-only RAG | SMEAC parsing (`PlannerAgent`), live telemetry | **Proactive event-driven OODA loop**, multi-COA generator, cross-source anomaly fusion |
| **Synthetic Staff Officer** | `FR-04`, `NFR-08` | Google ADK (Gemini) — *cloud-dependent* | Pydantic-AI (Gemini/OpenAI) — *cloud-dependent* | **Sovereign local LLM serving** (vLLM/llama.cpp + Berthier/Mistral), doctrinal RAG, OPORD/SITREP synthesis |
| **SICS Augmentation** | `FR-05`, `FR-06`, `FR-07` | MQTT broker, MinIO snapshots | MCP Gateway, Temporal SMEAC engine, PX4/YOLO-E edge | **Unified Multi-Domain COP UI**, closed-loop mission supervisor, dynamic re-tasking agent |
| **Self-Learning C2** *(Arc Beyond Arcadia)* | `FR-08`, `FR-09`, `FR-10` | Parquet history, KDG lineage, TTL retention | Cryptographic AAR signing script | **Continual Learning Engine** (Episodic/Semantic/Procedural memory, sleep-time AAR reflection, eval-gated SOP promotion) |
| **Decentralized / DDIL** | `NFR-01`, `NFR-09` | Single-VM Zero-JVM, crash-resilient disk buffer | Local RPi 5 edge node, Gazebo sim | **Multi-node DDIL mesh sync** (NATS JetStream leaf nodes / Zenoh + CRDTs), edge-local model fallback |
| **Zero-Trust & DCS** | `NFR-03`, `NFR-04` | JWT auth, Project Membership RBAC (0% leakage) | MCP Auth Gateway, JIT scoped tokens, SORA Guardian Critic | **Unified Identity & ABAC Policy Plane** (SPIFFE + OPA/Cedar), **OpenTDF** data-centric labeling, prompt/memory-poisoning defenses |
| **HITL / Ethical Red Lines** | `FR-11`, `NFR-05`, `NFR-07` | Read-only SQL/Cypher guardrails | HITL Approval Modal + Temporal signal gate | **Unified Tiered Autonomy Matrix** (HOTL veto + HITL crypto-sign), Glass-Box citation UI, end-to-end audit chain |
