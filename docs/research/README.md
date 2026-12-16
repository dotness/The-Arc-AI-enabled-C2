# The Arc — Deep Research: Business Requirements & Technology Stack

> **Project**: `The-Arc-AI-enabled-C2`
> **Ecosystem**: Cognitive Command Plane integrating **[Poor Man's Defense Lakehouse (PMDL)](https://github.com/dotness/Poor-Mans-Defense-Lakehouse)** and **[Intent-Swarm-Commander (ISC)](https://github.com/dotness/Intent-Swarm-Commander)**
> **Conceptual Inspiration**: Project Arcadia (sovereign, decentralized, AI-enabled C2 paradigm — *conceptually inspired, not architecturally copied*)
> **Date**: December 2026

---

## 1. Executive Summary

**The Arc** is a sovereign, open-architecture, AI-enabled Command and Control (C2) platform designed to compress the **Observe–Orient–Decide–Act (OODA)** loop across heterogeneous sensors, intelligence data, and autonomous multi-drone swarms.

Rather than building a monolithic, proprietary C2 suite from scratch—or replicating the heavy national-defense consortium structure of France's Project Arcadia—**The Arc** acts as the **Cognitive Command & Continual Learning Plane** that unifies two existing lean, sovereign building blocks:

1. **Data & Intelligence Backbone — [Poor Man's Defense Lakehouse (PMDL)](https://github.com/dotness/Poor-Mans-Defense-Lakehouse)**: Provides Zero-JVM telemetry ingestion (Mosquitto MQTT → crash-resilient buffer → MinIO Parquet), sub-second vectorized analytics (DuckDB), dynamic tactical knowledge graph correlation (Memgraph + Knowledge Discovery Graph), Medallion pipelines, and zero-leakage project RBAC.
2. **Tactical Execution Arm — [Intent-Swarm-Commander (ISC)](https://github.com/dotness/Intent-Swarm-Commander)**: Translates structured SMEAC (Situation, Mission, Execution, Admin/Logistics, Command/Signal) orders into coordinated multi-drone missions via Temporal workflows, Pydantic-AI, an MCP Auth & Policy Gateway, a SORA 2.5 Guardian Critic, a mandatory Human-in-the-Loop (HITL) gateway, and ROS 2 / PX4 / YOLO-E edge nodes.

### Key Architectural Verdict on the Self-Learning Command Core

A central question of this research is whether to use **OpenClaw** (or a stronger alternative) as the core of a self-learning command agent. Our 2026 security and architectural evaluation concludes:

- **Do NOT use vanilla OpenClaw as the C2 command core.** Despite its massive ecosystem and compelling persistent-memory/skills ergonomics, OpenClaw's 2026 security record (512+ audit vulnerabilities, CVE-2026-25157 command injection, CVE-2026-25253 WebSocket token theft, 1,400+ trojanized ClawHub skills, default allow-all permissions, and high prompt-injection susceptibility) makes it fundamentally unsuitable for high-consequence C2.
- **Adopt a Dual-Plane Governed Self-Learning Architecture**:
  - **Hot Path (Deterministic Tactical Command)**: **Temporal** (already shared by both PMDL and ISC) + **Pydantic-AI / LangGraph** for durable, replayable, policy-enforced OODA orchestration, optionally paired with **IronClaw (Wasm sandbox)** or **ZeroClaw (3.4 MB Rust binary)** for ultra-lean edge autonomy.
  - **Cold / Sleep Path (Governed Self-Learning)**: A **Letta (MemGPT)-inspired + Memgraph-backed Continual Learning Engine** that consolidates After-Action Reviews (AARs), mission telemetry, and operator corrections into 3-tier memory (Episodic, Semantic, Procedural). Learned tactics are **never** self-deployed unchecked; they pass deterministic replay evaluation and human sign-off before promotion into signed, versioned SOPs.

---

## 2. High-Level System Topology

```mermaid
flowchart TB
    subgraph Human ["Human Command & Governance"]
        CMD["Commander / Staff Officer"]
        COP["The Arc Tactical COP & HITL Console"]
        CMD <--> COP
    end

    subgraph Arc ["The Arc — Cognitive Command & Learning Plane"]
        ORCH["Hot Path: Durable C2 Agent Core\n(Temporal + Pydantic-AI / LangGraph)"]
        POLICY["Zero-Trust Policy & DCS Engine\n(OPA/Cedar + OpenTDF + HITL Gate)"]
        LEARN["Cold/Sleep Path: Self-Learning Engine\n(Letta-style Memory + AAR Reflection)"]
        LLM["Sovereign LLM Serving\n(vLLM / llama.cpp — Local Open Weights)"]

        COP <--> POLICY
        POLICY <--> ORCH
        ORCH <--> LLM
        ORCH <--> LEARN
        LEARN -->|"Proposed SOPs\n(Eval + Human Sign-off)"| POLICY
    end

    subgraph PMDL ["Data & Intelligence Plane (PMDL)"]
        MQTT["Mosquitto / NATS JetStream\n(DDIL Telemetry Bus)"]
        LAKE["MinIO Parquet Lakehouse\n+ DuckDB Vectorized Analytics"]
        GRAPH["Memgraph Tactical Graph\n+ Knowledge Discovery Graph (KDG)"]
    end

    subgraph ISC ["Tactical Execution Plane (ISC)"]
        MCP["ISC MCP Auth Gateway\n(JIT Scoped Tokens)"]
        SWARM["Temporal SMEAC Engine\n+ Guardian Critic + Edge Swarm (PX4/YOLO-E)"]
    end

    ORCH <-->|"Read/Correlate\nSQL + openCypher + KDG"| LAKE
    ORCH <-->|"Dynamic Threats\n& Context"| GRAPH
    ORCH -->|"MCP JSON-RPC\n(ingest_smeac, status, HITL)"| MCP
    MCP <--> SWARM
    SWARM -->|"Telemetry & YOLO Detections"| MQTT
    MQTT --> LAKE
    MQTT --> GRAPH
    LAKE -->|"AAR Traces & Metrics"| LEARN
    GRAPH -->|"Entity & Outcome Graph"| LEARN
```

---

## 3. Research Documentation Suite

| Document | Focus Area | Key Deliverables |
| :--- | :--- | :--- |
| **[01_business_requirements.md](./01_business_requirements.md)** | Business & Operational Requirements | Arcadia inspiration boundaries, Functional (`FR-01`–`FR-12`) & Non-Functional (`NFR-01`–`NFR-09`) requirements, user personas, and traceability matrix across PMDL & ISC. |
| **[02_ecosystem_integration_isc_pmdl.md](./02_ecosystem_integration_isc_pmdl.md)** | Ecosystem Integration Blueprint | Concrete API, MCP, MQTT, and data contracts connecting The Arc, PMDL, and ISC; end-to-end OODA & AAR sequences; architectural gaps to bridge. |
| **[03_self_learning_command_agent.md](./03_self_learning_command_agent.md)** | OpenClaw & Self-Learning Agent Core | Deep 2026 evaluation of OpenClaw vs. Hermes Agent, NanoClaw, ZeroClaw, IronClaw, Letta, LangGraph, and Temporal; bounded continual-learning architecture. |
| **[04_tech_stack_and_architecture.md](./04_tech_stack_and_architecture.md)** | Technology Stack & Reference Tiers | Full layer-by-layer tech stack (Sovereign LLMs, DDIL mesh, Zero-Trust/DCS, COP UI, Observability) and 3 concrete deployment tiers. |
| **[05_security_governance_and_roadmap.md](./05_security_governance_and_roadmap.md)** | Security, Ethics & Delivery Roadmap | C2 AI threat model, HITL/HOTL autonomy levels, phased implementation roadmap (Phases 0–4), and open Architectural Decision Records (ADRs). |

---

## 4. Core Design Principles

1. **Sovereign & Zero-Lock-In**: Every component—from the LLM weights to the graph database and policy engine—must be self-hostable on commodity or ruggedized Linux hardware with no mandatory cloud dependency.
2. **DDIL-First Resilience**: Assume links will be jammed, degraded, or severed. Every C2 node must degrade gracefully into autonomous local operation and reconcile state cleanly upon reconnection.
3. **Glass-Box AI, Never Black-Box**: Commanders cannot trust opaque recommendations. Every AI-generated Course of Action (COA) or SMEAC draft must cite its underlying PMDL telemetry, Memgraph entities, and doctrinal rules.
4. **Human Authority Over High-Impact Actions**: Strict adherence to Human-in-the-Loop (HITL) governance. The agent recommends, drafts, deconflicts, and monitors; humans authorize high-impact or ROE-sensitive actions.
5. **Governed, Bounded Self-Learning**: The system learns continuously from operational outcomes and AARs, but *learning* is separated from *live execution* by deterministic verification and human approval gates.
