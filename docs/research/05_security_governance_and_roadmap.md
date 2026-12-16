# 05. Security, Governance, Ethics & Implementation Roadmap

## 1. AI-Enabled C2 Threat Model

Because **The Arc** fuses untrusted external data (OSINT, RF/EW, sensor feeds) with an autonomous self-learning agent capable of invoking physical drone swarms (ISC), its threat model extends far beyond traditional web security.

| Threat Vector | Concrete C2 Attack Scenario | Primary Architectural Defenses |
| :--- | :--- | :--- |
| **Indirect Prompt Injection** | Adversary embeds malicious instructions in spoofed AIS/ADS-B metadata, radio transcripts, or OSINT pages ingested into PMDL; agent reads them and attempts to invoke `ingest_smeac` to divert or crash friendly drones. | 1. **Strict Data/Instruction Separation**: Untrusted PMDL fields are wrapped in delimited data blocks and processed by a *quarantined* extraction model with **zero** write/command tools.<br>2. **External Policy Engine (OPA/Cedar)**: Evaluates every tool call deterministically outside the LLM.<br>3. **Mandatory HITL** for all state-changing ISC actions. |
| **Self-Learning Memory Poisoning** | Adversary subtly feeds false target/terrain data over days so the sleep-time learning agent learns a corrupted tactical heuristic (e.g., *"Sector 7 is always safe"*). | 1. **Provenance & Trust Tagging**: Only corroborated multi-sensor or human-validated AARs can update Semantic/Procedural memory.<br>2. **Eval + Human Promotion Gate**: No learned SOP enters the Hot Path without simulation replay verification and cryptographic human sign-off. |
| **Supply-Chain Skill Trojanization** | Malicious community skill (like 2026's "ClawHavoc" attacks on OpenClaw) exfiltrates JIT tokens or opens a reverse shell. | 1. **Zero external skill registries**.<br>2. All procedural skills are **Ed25519-signed** in Git.<br>3. Execution occurs inside **IronClaw Wasm** or rootless container sandboxes with no egress and no host shell. |
| **HITL Bypass / Replay Attack** | Compromised service replays an old commander approval token to authorize a new swarm strike/mission. | Approval tokens are **single-use, short-TTL (e.g., 120 s), bound to the exact SHA-256 hash of the SMEAC payload & swarm ID**, and verified independently by ISC's MCP Gateway. |
| **DDIL Split-Brain & Conflicting Orders** | Two disconnected C2 nodes issue contradictory SMEAC orders to overlapping airspace during a communications blackout. | 1. **Geospatial Airspace Partitioning** (pre-allocated SORA sectors per node during DDIL).<br>2. **ISC Edge Guardian Critic** enforces hard local geofence/collision-avoidance invariants regardless of upstream C2 state. |
| **Electromagnetic / Signature Detection** | High-compute C2 node emits predictable continuous RF traffic or thermal/power spikes revealing HQ location. | Support burst/store-and-forward sync via **NATS JetStream Leaf Nodes**, compact edge models (8B/24B quantized), and low-bandwidth **Reticulum** RF fallback. |

---

## 2. Tiered Autonomy & Human-in-the-Loop (HITL) Governance Matrix

Following International Humanitarian Law (IHL) principles (*Precaution, Proportionality, Distinction*) and Arcadia's ethical red lines, **The Arc** enforces a hard-coded **5-Level Autonomy Matrix** via OPA/Cedar and Temporal signals:

| Autonomy Level | Action Class | Examples in The Arc / PMDL / ISC | Human Gate Requirement | Timeout Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Level 0 — Read & Fuse** | Passive intelligence & analytics | DuckDB queries, Memgraph KDG lookups, anomaly detection, COP rendering | **Autonomous** (logged) | N/A |
| **Level 1 — Draft & Advise** | Cognitive staff work | Drafting SITREPs, OPORDs, SMEAC orders, generating 2–3 COAs with citations | **Autonomous** (output marked `DRAFT`) | N/A |
| **Level 2 — HOTL (Veto Window)** | Low-risk, reversible tactical adjustments | Adjusting ISR patrol altitude within approved SORA envelope, RTL on low battery, switching comms channel | **Human-on-the-Loop**: 15–30 s countdown on COP with one-click veto | Proceeds if not vetoed (only within pre-approved ROE bounds) |
| **Level 3 — HITL (Explicit Approval)** | High-impact operational commands | Submitting a new `ingest_smeac` mission, entering dynamic threat buffer, mass swarm re-tasking, promoting a self-learned SOP | **Human-in-the-Loop**: Mandatory cryptographic Commander sign-off | **Fail-Closed** (aborts / holds safe loiter on timeout) |
| **Level 4 — Hard Red Line** | Lethal engagement / ROE override / IHL-sensitive | Any kinetic/lethal target engagement or override of restricted civilian/protected zones | **Strictly Human-Decided**: AI may only present fused sensor evidence & proportionality checklist; **never** auto-executes | **Fail-Closed** (hard block) |

---

## 3. Phased Implementation Roadmap

### Phase 0 — Foundation & PMDL/ISC Harmonization (Weeks 1–3)
* **Goal**: Stand up the unified single-VM "Poor Man's Arc" infrastructure and close the existing PMDL ↔ ISC integration gaps.
* **Key Deliverables**:
  1. Unified Docker Compose topology with **shared Temporal server** (3 isolated namespaces: `pmdl-data`, `isc-swarm`, `arc-command`) and **NATS JetStream** (MQTT v3.1.1 enabled).
  2. Wire ISC edge drone telemetry & YOLO-E detections into PMDL MQTT → MinIO Parquet + Memgraph `:TargetObservation` (implementing `compatibility_with_pmdl.md`).
  3. Stand up local **LiteLLM + vLLM/Ollama** gateway serving an open-weight model (`Mistral-Small-3.1-24B` / `Berthier-Mistral-Military-24B` or 8B fallback) and point PMDL + ISC to it for 100% offline operation.
  4. Wrap PMDL's read-only REST/DuckDB/Memgraph endpoints as a typed **PMDL MCP Server**.

### Phase 1 — Cognitive Staff Officer & Glass-Box COP (Weeks 4–7)
* **Goal**: Deliver read-only OODA acceleration ("Observe & Orient" + "Draft Decide") with zero kinetic risk.
* **Key Deliverables**:
  1. **The Arc Backend** (FastAPI + Temporal `arc-command` + Pydantic-AI / LangGraph): event-driven anomaly correlator subscribing to NATS/MQTT and querying PMDL MCP.
  2. **Synthetic Staff Officer**: Multi-COA generator + structured SMEAC drafter with mandatory **Glass-Box citations** (DuckDB query IDs, Memgraph node IDs, MinIO snapshot URIs).
  3. **Tactical COP UI** (React + TypeScript + MapLibre GL JS + Deck.gl + `milsymbol` + offline PMTiles): live Blue Force Tracking, Memgraph threat/EW overlays, COA comparison drawer, and citation inspector.

### Phase 2 — Supervised Command Loop & Unified HITL (Weeks 8–11)
* **Goal**: Close the "Decide & Act" loop with ISC under strict Zero-Trust and HITL governance.
* **Key Deliverables**:
  1. **OPA / Cedar Policy Engine** implementing the 5-Level Autonomy Matrix.
  2. **Unified Cryptographic HITL Gate**: Commander approves a COA/SMEAC on The Arc COP → mints single-use, payload-bound `commander_approval_token` → The Arc invokes ISC's `ingest_smeac` MCP tool with scoped JIT token.
  3. Upgrade ISC's `GuardianCriticAgent` to query live Memgraph threat/geofence envelopes rather than static JSON.
  4. End-to-end simulation verification in ISC's Gazebo Harmonic 3D environment + cryptographic AAR audit bundle generation.

### Phase 3 — Governed Self-Learning & Sleep-Time AAR (Weeks 12–16)
* **Goal**: Activate bounded continual learning without introducing runtime drift or poisoning risks.
* **Key Deliverables**:
  1. **3-Tier Memory Store**: PostgreSQL `pgvector` (Episodic), PMDL Memgraph extensions (Semantic), Git-backed Ed25519-signed Playbook Registry (Procedural).
  2. **Sleep-Time AAR Reflection Workflow** (Temporal scheduled workflow using Letta-style memory consolidation + DuckDB AAR queries + Langfuse operator-override logs).
  3. **Automated Eval & Red-Team Harness** (Promptfoo + Garak + headless Gazebo replay) gating every candidate SOP update before presenting it for human Commander sign-off.
  4. **Sandboxed Skill Runner** (**IronClaw Wasm** or rootless container) for executing approved procedural playbooks.

### Phase 4 — DDIL Mesh, Data-Centric Security & Coalition Interop (Weeks 17+)
* **Goal**: Scale from single-node C2 to resilient multi-node contested operations.
* **Key Deliverables**:
  1. Multi-node **NATS JetStream Leaf Nodes** + **CRDT** COP sync over **WireGuard/Nebula** (tested under simulated link severance and packet loss).
  2. **SPIFFE/SPIRE** workload mTLS + **OpenTDF** (STANAG 4774/4778) attribute-based encryption for coalition data sharing.
  3. **PyTAK / CoT Bridge** to interoperate live tracks and alerts with ATAK / WinTAK field devices.
  4. Optional **ZeroClaw** Rust auxiliary agent on RPi 5 edge nodes for ultra-lean disconnected triage.

---

## 4. Open Architectural Decisions (ADRs) to Resolve Before Phase 0

Before writing production code, confirm the following 5 decisions:

1. **ADR-001 — Event Bus Migration**: Keep PMDL's Mosquitto MQTT for Phase 0 and bridge to NATS later, or adopt **NATS JetStream (with native MQTT v3.1.1)** from Day 1? *(Recommended: NATS JetStream from Day 1 — zero client code changes, immediate DDIL leaf-node readiness).*
2. **ADR-002 — Local GPU Hardware Target**: Confirm target VRAM budget (e.g., 24 GB single GPU for `Berthier-Mistral-Military-24B` Q4/FP8 vs. CPU/12 GB edge target for 8B quantized models).
3. **ADR-003 — Procedural Skill Sandbox**: Standardize on **IronClaw (Rust + Wasm)** for lightweight deterministic sandboxing or reuse PMDL's **ephemeral rootless Docker runner** pattern for Python playbooks?
4. **ADR-004 — COP Frontend Stack**: Build a fresh React/TypeScript + MapLibre GL JS + `milsymbol` COP that subsumes ISC's Leaflet dashboard, or embed ISC's dashboard as a micro-frontend? *(Recommended: Unified MapLibre GL JS COP with offline PMTiles).*
5. **ADR-005 — Policy Engine**: Choose **OPA (Rego)** (mature ecosystem, CNCF graduated) vs. **Cedar** (cleaner, formally verifiable ABAC syntax, great for DCS/OpenTDF attribute rules).
