# 02. Ecosystem Integration Blueprint: The Arc ↔ PMDL ↔ ISC

This document maps the exact technical boundaries, existing interfaces, and integration contracts required for **The Arc** to orchestrate **[Poor Man's Defense Lakehouse (PMDL)](https://github.com/dotness/Poor-Mans-Defense-Lakehouse)** as its data/intelligence backbone and **[Intent-Swarm-Commander (ISC)](https://github.com/dotness/Intent-Swarm-Commander)** as its tactical execution arm.

---

## 1. Existing Component Inventory

### 1.1 PMDL (`Poor-Mans-Defense-Lakehouse` v0.3.0)
* **Core Mission**: Ultra-lean, Zero-JVM sovereign defense data platform runnable on a single Linux VM.
* **Data & Storage Stack**:
  * **Ingestion Bus**: Eclipse Mosquitto MQTT (`:1883`) → crash-resilient local disk buffer (`/tmp/artemis/buffer`) → Temporal `FlushBufferWorkflow` → MinIO S3 (`:9000`, partitioned Parquet).
  * **Vectorized Analytics**: Embedded DuckDB (direct S3 columnar SQL over Parquet, sub-second AAR queries).
  * **Knowledge Graph**: Memgraph (`:7687`, openCypher) + **Knowledge Discovery Graph (KDG)** with automated structural indexing, lineage (`DERIVED_FROM`, `PRODUCED`), and cross-project `SAME_AS` entity resolution.
  * **Operational State & Cache**: PostgreSQL 16 (projects, memberships, TTL policies), Redis (semantic cache).
* **Control & API Layer**:
  * FastAPI with **9 domain facades & 46 REST routes** behind Traefik v3.
  * Temporal Server (`:7233`) running `FlushBufferWorkflow`, `OsintImportWorkflow`, `KDGEnrichmentWorkflow`, and `RetentionCleanupWorkflow`.
  * **Security**: JWT Bearer auth + Project Membership RBAC (`owner`/`member`/`admin`) guaranteeing **0% cross-project existence leakage** via parameterized Cypher (`n.project_id IN $member_projects`) and S3 prefix confinement.
  * **Existing AI**: Google ADK 2.0 `DynamicAgentLoop` with 6 **read-only** tools (`query_analytics`, `query_graph`, `get_schema_info`, `discover_workspace_schema`, `find_cross_project_entities`, `get_data_lineage`).

### 1.2 ISC (`Intent-Swarm-Commander`)
* **Core Mission**: Translates high-level SMEAC military intents into coordinated multi-drone missions with SORA 2.5 safety verification and HITL enforcement.
* **Control & Execution Stack**:
  * FastAPI Backend (`:8000`) + Tactical Web Dashboard (`:8080`, Leaflet.js).
  * Temporal Server (`:7233`) orchestrating SMEAC parsing, safety validation, HITL wait signals, and command dispatch.
  * **AI Agents**: Pydantic-AI (`PlannerAgent` → `SwarmCommandDTO`, `GuardianCriticAgent` → SORA 2.5 altitude/geofence/density checks).
  * **MCP Auth & Policy Gateway**: Exposes 5 scoped MCP JSON-RPC tools (`ingest_smeac`, `get_order_status`, `execute_swarm_command`, `get_swarm_telemetry`, `request_hitl_approval`) protected by fail-closed JIT ephemeral tokens (`swarm:{swarm_id}:*`).
  * **Edge Stack**: Raspberry Pi 5 Edge API (`:8090`), YOLO-E Computer Vision, MAVSDK / PX4 Autopilot v1.14, ROS 2 Humble & Gazebo Harmonic 3D sim.
  * **Audit**: Cryptographic AAR signing (`scripts/generate_aar_signing_key.py`, `scripts/verify_audit_bundle.py`).

---

## 2. Role Separation: Why Three Systems, Not One Monolith?

Keeping **PMDL**, **ISC**, and **The Arc** as cleanly decoupled bounded contexts prevents tight coupling and mirrors modern open C2 architectures:

| System | Bounded Context | Owns | Does NOT Own |
| :--- | :--- | :--- | :--- |
| **PMDL** | *Data, Memory & Intelligence Plane* | Raw/Medallion storage, DuckDB SQL, Memgraph KDG, OSINT ingestion, TTL retention, dataset lineage | Kinetic/swarm command dispatch, HITL operational command approval, tactical COA planning |
| **ISC** | *Tactical Effector & Swarm Plane* | SMEAC-to-waypoint decomposition, SORA 2.5 airspace safety critic, MAVSDK/PX4 flight control, edge YOLO-E vision | Multi-source theater intelligence fusion, strategic multi-swarm planning, cross-mission continual learning |
| **The Arc** | *Cognitive Command & Learning Plane* | Proactive OODA loop, multi-domain COP, multi-COA synthesis, OPORD/SMEAC authoring, unified HITL governance, **self-learning memory & AAR reflection** | Low-level Parquet compaction/TTL, direct MAVLink/PX4 flight control loops |

---

## 3. End-to-End Closed-Loop OODA & Learning Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Edge as "ISC Edge Swarm\n(PX4 + YOLO-E)"
    participant Bus as "Telemetry Bus\n(MQTT / NATS)"
    participant PMDL as "PMDL\n(MinIO + DuckDB + Memgraph)"
    participant ArcHot as "The Arc (Hot Path)\nCommand Agent"
    participant CMD as "Human Commander\n(COP & HITL)"
    participant ISC as "ISC MCP Gateway\n& Temporal Swarm"
    participant ArcCold as "The Arc (Cold Path)\nSelf-Learning Engine"

    Note over Edge,PMDL: 1. OBSERVE — High-Frequency Telemetry & Detections
    Edge->>Bus: Publish nav (QoS 0) & YOLO detections (QoS 1)
    Bus->>PMDL: Buffer -> Parquet (MinIO) & :TargetObservation (Memgraph)

    Note over PMDL,ArcHot: 2. ORIENT — Proactive Correlation & Context
    Bus-->>ArcHot: Real-time alert event (detection / EW anomaly)
    ArcHot->>PMDL: Query Memgraph KDG + DuckDB historical baseline
    PMDL-->>ArcHot: Correlated threat envelope + cited evidence IDs

    Note over ArcHot,CMD: 3. DECIDE — COA Synthesis & HITL Gate
    ArcHot->>ArcHot: Generate 2-3 COAs + Draft SMEAC (Local LLM)
    ArcHot->>CMD: Present Glass-Box COA & Draft SMEAC on COP
    CMD->>ArcHot: Approve COA #2 (Cryptographic HITL Sign-off)

    Note over ArcHot,Edge: 4. ACT — Scoped MCP Execution via ISC
    ArcHot->>ISC: MCP ingest_smeac (JIT token: swarm:alpha:orders:write)
    ISC->>ISC: Temporal workflow + Guardian Critic (SORA 2.5 + Memgraph geofences)
    ISC->>Edge: Dispatch validated MAVSDK mission commands

    Note over PMDL,ArcCold: 5. LEARN — Post-Mission AAR & Sleep-Time Consolidation
    ArcCold->>PMDL: DuckDB AAR analytics + Memgraph mission lineage
    ArcCold->>ArcCold: Extract lessons, update Episodic memory, draft SOP refinement
    ArcCold->>CMD: Propose new Procedural SOP (with simulation eval score)
    CMD->>ArcCold: Approve & sign SOP promotion
```

---

## 4. Concrete Integration Contracts

### 4.1 The Arc → PMDL (Intelligence & Memory Queries)
The Arc integrates with PMDL via **two complementary channels**:
1. **Control & Analytical Plane (HTTPS REST + MCP Wrapper)**:
   * Wraps PMDL's existing REST endpoints (`/api/v1/discovery/workspace/{project_id}`, `/api/v1/discovery/cross-project`, `/api/v1/discovery/lineage/...`, DuckDB query endpoint, Memgraph read-only Cypher endpoint) as **typed MCP Tools** so The Arc's command agent uses a single uniform tool protocol (MCP) across both PMDL and ISC.
   * **Auth**: The Arc authenticates using a dedicated service identity (JWT / SPIFFE) mapped to explicit `project_members` roles in PMDL, preserving PMDL's 0% existence-leakage confinement.
2. **Real-Time Event Plane (MQTT / NATS Bridge)**:
   * Subscribes to PMDL's Mosquitto topics (`telemetry/swarms/+/+/detections`, `telemetry/swarms/+/+/health`, and future `telemetry/ew/+/anomalies`) for sub-second OODA triggers without polling.
   * Writes The Arc's own **Mission Decisions**, **COA Artifacts**, and **AAR Summaries** back into a dedicated PMDL project (`arc-command-ops`) so they gain automatic KDG lineage (`PRODUCED`, `DERIVED_FROM`) and TTL governance!

### 4.2 The Arc → ISC (Tactical Swarm Command)
The Arc treats ISC as a **pluggable Effector MCP Server** using ISC's existing contract (`specs/001-isc-mvp-system/contracts/mcp-tools.md`):

| MCP Tool | Required Scope | Used By The Arc For |
| :--- | :--- | :--- |
| `ingest_smeac` | `swarm:{id}:orders:write` | Submitting commander-approved SMEAC orders drafted by The Arc's Synthetic Staff Officer |
| `get_order_status` | `swarm:{id}:orders:read` | Tracking Temporal workflow state, safety critic violations, and execution progress |
| `execute_swarm_command` | `swarm:{id}:commands:execute` | Triggering execution of pre-verified commands (only after HITL clearance) |
| `get_swarm_telemetry` | `swarm:{id}:telemetry:read` | On-demand fallback state check if MQTT/NATS stream is degraded |
| `request_hitl_approval` | `swarm:{id}:hitl:request` | Synchronizing HITL approval state between The Arc COP and ISC's HITL Gateway |

### 4.3 Closing the ISC ↔ PMDL Loop (Existing Compatibility Blueprint)
ISC's `docs/analysis/compatibility_with_pmdl.md` already identified 4 high-value integrations that **The Arc** should treat as Phase 0 prerequisites:
1. **Replace ISC HTTP telemetry polling with MQTT push** (`telemetry/swarms/<swarm_id>/<drone_id>/{navigation,battery,detections,health}`) using QoS 0 for nav and QoS 1 for detections/alerts.
2. **Upload YOLO-E target thumbnails to MinIO** (`s3://tactical-snapshots/...`) and emit `:TargetObservation` nodes in Memgraph so The Arc's COP can display visual ground-truth evidence inside the HITL approval modal.
3. **Upgrade ISC's `GuardianCriticAgent`** from static `config/restricted_zones.json` to live Memgraph queries for dynamic no-fly zones, SAM/EW envelopes, and weather hazards.
4. **Vectorized AAR via DuckDB** over `s3://telemetry/swarms/<swarm_id>/**/*.parquet` to feed The Arc's Self-Learning Engine.

---

## 5. Architectural Gaps & Harmonization Requirements

Because PMDL and ISC were developed independently, unifying them under **The Arc** exposes **five concrete harmonization tasks**:

1. **Temporal Federation vs. Shared Cluster**:
   * Both PMDL and ISC run Temporal on `:7233`.
   * *Recommendation*: Run a **single Temporal server per C2 node** with isolated **Temporal Namespaces** (`pmdl-data`, `isc-swarm`, `arc-command`) to preserve Zero-JVM / single-VM RAM budgets while maintaining strict domain isolation.
2. **Unified Identity & Token Exchange**:
   * PMDL uses JWTs with PostgreSQL `project_members`; ISC uses custom JIT scoped tokens via its MCP Auth Gateway.
   * *Recommendation*: Introduce a lightweight central identity/token broker (e.g., **Keycloak** or lean **SPIFFE/SPIRE + OIDC/JWT issuer**) that mints short-lived, scope-attenuated tokens accepted by Traefik, PMDL, and ISC.
3. **Unified HITL State Machine (Avoid Double-Prompting)**:
   * Both The Arc (at the COA/SMEAC level) and ISC (at the `strike`/`abort` command level) enforce HITL.
   * *Recommendation*: Pass a cryptographically signed `commander_approval_token` from The Arc's HITL gate into ISC's `ingest_smeac` metadata. ISC still runs its deterministic **Guardian Critic (SORA 2.5)** independently (defense-in-depth), and only re-prompts the commander if safety constraints changed since approval or if the token expired.
4. **Replacing Cloud-Only LLM Dependencies**:
   * PMDL currently uses Google ADK (`gemini-2.5-flash-lite`) and ISC uses Pydantic-AI (`Gemini/OpenAI`).
   * *Recommendation*: Route all three systems through an **OpenAI-compatible local inference gateway** (e.g., **LiteLLM Proxy** or direct **vLLM / Ollama** endpoint) so The Arc, PMDL, and ISC operate 100% offline under DDIL.
5. **Single-Broker vs. DDIL Mesh Messaging**:
   * Mosquitto MQTT works great on a single VM, but lacks native multi-node store-and-forward JetStream replication and leaf-node clustering under intermittent links.
   * *Recommendation*: Keep Mosquitto at the ultra-lightweight edge OR replace/bridge it with **NATS JetStream** (which natively speaks **MQTT v3.1.1** out of the box!) to gain zero-config DDIL leaf-node sync and durable streams without changing drone MQTT client code.
