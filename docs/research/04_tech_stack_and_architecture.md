# 04. Comprehensive Technology Stack & Reference Architecture

This document defines the recommended technology stack for **The Arc**, engineered around **sovereignty, Zero-JVM leanness, DDIL resilience, and native compatibility with PMDL and ISC**.

---

## 1. Layer-by-Layer Technology Evaluation

### Layer 1 — Sovereign LLM & Inference Engine
| Component | Primary Recommendation | Strong Alternative | Rationale |
| :--- | :--- | :--- | :--- |
| **Inference Runtime** | **vLLM** (GPU Command Post) + **llama.cpp / Ollama** (CPU/Edge Fallback) | **SGLang** (high-throughput structured generation) | OpenAI-compatible API; supports constrained JSON/grammar decoding (XGrammar/Outlines) so SMEAC & COA outputs never violate schemas. |
| **LLM Gateway** | **LiteLLM Proxy** (self-hosted) | Direct OpenAI-compatible router in FastAPI | Unifies PMDL, ISC, and The Arc behind one local routing layer with automatic fallback (e.g., local 24B → compact 8B edge model under thermal/power stress). |
| **Command / Staff Model (24B–32B)** | **`Mistral-Small-3.1-24B`** or **`Berthier-Mistral-Military-24B`** (Hugging Face `racineai/Berthier-Mistral-Military-24B`) | **Qwen3-32B** / **Llama-4-Scout** (quantized FP8/Q4_K_M) | 24B fits on a single 24 GB VRAM GPU (e.g., RTX 4090 / L4 / Jetson AGX Thor); Berthier is specifically continued-pre-trained on 4B military/NATO tokens. |
| **Edge / Tactical Fallback (3B–8B)** | **Qwen3-8B** or **Mistral-Nemo-12B** (Q4_K_M GGUF) | **Phi-4-mini** (3.8B) | Runs on CPU or compact edge GPU during disconnected DDIL operations for report triage and emergency re-routing. |
| **Embeddings (Episodic RAG)** | **`bge-m3`** or **`nomic-embed-text-v2`** (local ONNX/llama.cpp) | `e5-mistral-7b-instruct` | Multilingual (NATO coalition support), lightweight, runs 100% offline. |

### Layer 2 — Agent Orchestration, Sandboxing & Self-Learning
| Component | Primary Recommendation | Strong Alternative | Rationale |
| :--- | :--- | :--- | :--- |
| **Durable Execution Spine** | **Temporal** (shared server, dedicated `arc-command` namespace) | Restate | Already deployed in both PMDL and ISC; guarantees durable HITL waits, crash recovery, and deterministic workflow replay. |
| **Hot-Path Command Agents** | **Pydantic-AI** (strict typed agents) + **LangGraph** (stateful cyclic OODA graphs) | CrewAI / Microsoft Agent Framework | ISC already uses Pydantic-AI; pairing typed outputs with LangGraph's cyclic state machine gives full glass-box observability over OODA loops. |
| **Sandboxed Skill Execution** | **IronClaw (Rust + Wasm)** or **Rootless Docker / Firecracker microVM** | **NanoClaw** (1 container per agent) | Eliminates OpenClaw-style RCE/command injection; learned procedural scripts execute with strict capability whitelists and zero host filesystem access. |
| **Ultra-Lean Edge Agent** | **ZeroClaw** (3.4 MB Rust binary) | Custom Python asyncio daemon | Sub-10 ms cold start on Raspberry Pi 5 / tactical edge nodes where full Python/Node stacks are too heavy. |
| **Cold-Path Self-Learning** | **Letta (MemGPT)** pattern + **PMDL Memgraph** + **PostgreSQL `pgvector`** | **LangMem** + **Zep / Graphiti** | Supports temporal episodic/semantic/procedural memory and asynchronous "sleep-time compute" AAR consolidation. |
| **Tool Protocol** | **Model Context Protocol (MCP)** (JSON-RPC over Streamable HTTP / stdio) | A2A (Agent-to-Agent) for peer C2 nodes | ISC already exposes an MCP Auth Gateway (`ingest_smeac`, etc.); wrapping PMDL as an MCP server gives The Arc a single uniform tool plane. |

### Layer 3 — Tactical Mesh, DDIL & Event Transport
| Component | Primary Recommendation | Strong Alternative | Rationale |
| :--- | :--- | :--- | :--- |
| **Event & Telemetry Bus** | **NATS JetStream** (with native MQTT v3.1.1 enabled) | **Eclipse Zenoh** (native ROS 2 / edge pub-sub) or Mosquitto bridge | **Critical upgrade for DDIL**: NATS JetStream is a single ~20 MB Go binary (Zero-JVM), natively speaks MQTT so ISC/PMDL clients work unchanged, and supports **Leaf Nodes** that buffer locally during link loss and auto-sync upon reconnection! |
| **Disconnected State Sync** | **NATS JetStream KV** + **CRDTs (Automerge / Yjs)** | ElectricSQL / PowerSync | Enables multiple disconnected C2 posts to update COP annotations and merge conflict-free once mesh connectivity returns. |
| **Mesh Overlay Network** | **Nebula** or **WireGuard + Tailscale/Headscale** (self-hosted) | **Reticulum** (for ultra-low-bandwidth RF/LoRa/HF tactical links) | Encrypted peer-to-peer mesh without central cloud brokers; Reticulum is uniquely suited for severely jammed RF/LoRa fallback. |

### Layer 4 — Data & Knowledge Platform (PMDL Backbone)
| Component | Technology (Inherited from PMDL) | Enhancement for The Arc |
| :--- | :--- | :--- |
| **Object Lakehouse** | **MinIO (S3) + Apache Parquet** | Add dedicated `arc-command-ops` project bucket for signed COA snapshots, OPORDs, and AAR bundles. |
| **Vectorized Analytics** | **DuckDB** | Power sub-second AAR metrics, battery-depletion curves, and multi-mission anomaly baselines. |
| **Tactical Knowledge Graph** | **Memgraph (`:7687`, openCypher) + KDG** | Extend ontology with `:CommanderIntent`, `:COA`, `:MissionOutcome`, `:LessonLearned`, and `:EWEnvelope` (COP EM) nodes. |
| **Transactional & Vector DB** | **PostgreSQL 16 + `pgvector`** | Store Episodic memory embeddings, HITL approval ledger, and signed Procedural SOP registry. |
| **Hot Cache** | **Redis / Valkey** | Low-latency COP state cache and semantic query caching. |

### Layer 5 — Zero-Trust & Data-Centric Security (DCS)
| Component | Primary Recommendation | Strong Alternative | Rationale |
| :--- | :--- | :--- | :--- |
| **Workload Identity** | **SPIFFE / SPIRE** (short-lived X.509 SVIDs / mTLS) | Internal PKI + Traefik mTLS | Cryptographic identity for every agent, MCP server, and edge node—zero static API keys. |
| **Authorization (ABAC/RBAC)** | **Open Policy Agent (OPA)** or **Cedar** | Casbin | Externalizes ROE, airspace, and coalition need-to-know policies out of LLM prompts into deterministic, auditable policy-as-code. |
| **Data-Centric Security (DCS)** | **OpenTDF** (Open Trusted Data Format) | Custom Envelope Encryption (age/libsodium) | Open-source implementation of NATO **STANAG 4774/4778** data-centric security: encrypts individual data objects with embedded ABAC metadata policies (Arcadia's exact DCS capability, without proprietary lock-in). |
| **Secrets & Signing Keys** | **OpenBao** (open-source Vault fork) + Ed25519 keys | SOPS + Age | Manages JIT token signing keys and cryptographic AAR/HITL signature verification. |

### Layer 6 — Multi-Domain Tactical UI (COP) & Coalition Interoperability
| Component | Primary Recommendation | Strong Alternative | Rationale |
| :--- | :--- | :--- | :--- |
| **Frontend Framework** | **React 19 + TypeScript + Vite** (or **SvelteKit**) | Vanilla JS (current ISC dashboard) | Rich state management needed for synchronized GIS map, COA comparison cards, Glass-Box citation inspector, and real-time HITL queue. |
| **Tactical GIS Engine** | **MapLibre GL JS + Deck.gl** (self-hosted PMTiles / offline MBTiles) | **CesiumJS** (3D terrain/airspace) or Leaflet.js | Offline-first vector tiles (critical for DDIL!), WebGL GPU rendering of hundreds of swarm tracks, RF heatmaps, and threat cones. |
| **Military Symbology** | **`milsymbol`** (JS library for **MIL-STD-2525D / NATO APP-6D**) | Custom SVG markers | Industry-standard tactical symbology rendered natively on MapLibre/Deck.gl with zero external dependencies. |
| **Tactical Interoperability** | **Cursor on Target (CoT) Bridge** via **PyTAK** ↔ **OpenTAKServer / ATAK** | STANAG 4586 / Link-16 gateway (future) | Instantly connects The Arc's COP to field operators running **ATAK / WinTAK / iTAK** on Android/Windows tablets. |

### Layer 7 — Observability, Evals & Red-Teaming
| Component | Primary Recommendation | Strong Alternative | Rationale |
| :--- | :--- | :--- | :--- |
| **Telemetry & Tracing** | **OpenTelemetry** + **Grafana / Prometheus / Loki** (or **VictoriaMetrics**) | Jaeger + SigNoz | End-to-end distributed traces across The Arc → PMDL → ISC Temporal workflows. |
| **LLM & Agent Observability** | **Langfuse** (self-hosted, MIT) | Phoenix (Arize) | Captures every prompt, retrieved Memgraph/DuckDB citation, token latency, and operator feedback score for AAR learning. |
| **Adversarial & Regression Evals** | **Promptfoo** + **Garak** + **ISC Headless Gazebo Replay** | DeepEval | Automated CI gate that red-teams prompt injections and benchmarks candidate self-learned SOPs before human promotion. |

---

## 2. Three Concrete Deployment Tiers

### Tier A — "Poor Man's Arc" (Single-Node Sovereign Dev / Tactical Edge)
* **Hardware**: 1× Linux Workstation or Mini-Server (32–64 GB RAM, 1× 24 GB VRAM GPU e.g. RTX 4090 / L4, 1 TB NVMe).
* **Stack**: Docker Compose running unified Temporal (`pmdl-data`, `isc-swarm`, `arc-command`), NATS JetStream (MQTT enabled), MinIO, DuckDB, Memgraph, PostgreSQL 16 (`pgvector`), vLLM (`Berthier-Mistral-Military-24B` Q4/FP8), The Arc FastAPI + React/MapLibre COP, and ISC Backend + Edge Sim.
* **Use Case**: Solo developer prototyping, lab exercises, disconnected platoon/company edge server.

### Tier B — Decentralized Tactical Mesh (Multi-Node DDIL Brigade)
* **Hardware**: 3–5× Ruggedized Edge Servers (e.g., NVIDIA Jetson AGX Thor / rugged x86) interconnected over WireGuard/Nebula + optional Reticulum RF fallback.
* **Stack**: Each node runs a full local Tier A stack with **NATS JetStream Leaf Nodes** + **CRDT COP sync** + **SPIFFE/SPIRE** mTLS + **OPA** policies.
* **Behavior under Jamming**: If Node 2 is isolated, it continues local PMDL ingestion, local LLM COA drafting, and local ISC swarm control seamlessly; upon reconnection, JetStream and CRDTs reconcile telemetry, Memgraph updates, and AARs automatically.

### Tier C — Coalition / Interoperable Deployment (NATO FMN-Ready)
* **Additions over Tier B**: **OpenTDF** data-centric encryption (STANAG 4774/4778 attribute labeling for coalition need-to-know), **PyTAK / OpenTAKServer** CoT bridge for allied ATAK users, **OpenBao** HSM-backed PKI, and federated Temporal + KDG cross-coalition entity sharing with 0% leakage.
