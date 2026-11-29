# Unified Architecture & Strategy: Edge System 1 Reflex Mesh, Multi-Tier Agent Topology, and Telemetry Pipeline

**Document Status:** Approved Architecture & Operational Strategy  
**Date:** November 2026  
**Author:** Antigravity / Franklin Diaz  
**Scope:** `lab.bitsmasher.net` Autonomous Operations, NVIDIA Jetson Nano 2GB Cluster, OpenClaw Fleet, and Public Telemetry  

---

## 1. Executive Summary & Architectural Vision

The Bitsmasher Lab intelligence infrastructure has evolved from ad-hoc single-agent prompt executions into an enterprise-grade, multi-tier biological computing architecture. 

Historically, large autoregressive language models (14B–70B parameters) were invoked for trivial operational tasks—such as classifying prompt intent, scanning for leaked secrets, or evaluating whether a subagent completed its homework. This resulted in:
1. **Severe Latency Overhead:** 1.5s–6s token generation latency per evaluation turn.
2. **Resource Waste & VRAM Starvation:** Running classification prompts on the primary workstation (`chonk`'s AMD Radeon RX 9070 XT 16GB) caused page-pinning pressure and competed with heavy coding models.
3. **Availability Fragility:** Relying on the 400W Windows gaming host (`10.10.9.69`) for routing created bottlenecks whenever the machine was asleep or dedicated to gaming.

### The Unified Paradigm: The Biological Reflex Arc
We partition compute into two distinct functional layers inspired by mammalian neuroanatomy:
* **System 1 (The Cerebellum / Reflex Mesh):** An always-on, ultra-low-power (<40W total across 4 nodes) NVIDIA Jetson Nano 2GB cluster running non-generative classification models (`tev1:0.8b` and `nomic-embed-text:latest`). These nodes execute instantaneous categorical decisions, boundary guardrails, memory indexing, and session observation in **15ms–40ms** with calibrated probability vectors and **zero token hallucination**.
* **System 2 (The Cerebral Cortex / Deep Reasoning):** On-demand, high-VRAM execution engines (workstation `chonk` running `devstral-small-2:latest` / Qwen 2.5 Coder 14B under ROCm, the Windows gaming rig running 35B+ MoE models on demand, and Google Gemini 2.5 Flash for 1M context analysis).

```mermaid
flowchart TD
    subgraph S1["System 1: Edge Reflex Mesh (Always-On Jetson Cluster <40W)"]
        direction TB
        N900["node900 (10.10.12.90)\nIntent & Agent Dispatcher\n(tev1:0.8b @ :11434)"]
        N901["node901 (10.10.12.91)\nReal-Time Guardrail & Secret Sniffer\n(tev1:0.8b @ :11434)"]
        N902["node902 (10.10.12.92)\nSemantic Memory & Embeddings\n(nomic-embed-text @ :11434)"]
        N903["node903 (10.10.12.93)\nSession Observer & Evaluator\n(tev1:0.8b @ :11434)"]
    end

    subgraph S2["System 2: Deep Reasoning & Agent Fleet (High VRAM / On-Demand)"]
        Chonk["chonk (10.10.8.60)\nAMD RX 9070 XT 16GB\ndevstral-small-2 / Qwen 2.5 Coder 14B"]
        WinHost["Windows Gaming Host (10.10.9.69)\nqwen3.6:latest / 35B MoE\n(On-Demand Heavy Fallback)"]
        Cloud["Google AI Studio / OpenRouter\nGemini 2.5 Flash / Claude 3.5\n(1M Context / Complex Synthesis)"]
    end

    Inbound["Inbound Request / Webhook / Chat Turn"] --> N900
    N900 -->|Triage & Route| N901
    N901 -->|Admitted & Clean| Chonk
    N901 -.->|Violation Detected| Reject["Reject / Safe Fallback"]
    Chonk <-->|Vector Retrieval| N902
    Chonk -.->|VRAM OOM / Heavy Task| WinHost
    Chonk -.->|Broad Research / 1M Ctx| Cloud
    Chonk -->|Turn Trajectory| N903
    N903 -->|Convergence & Rubric Score| Complete["Step Approved / Exit Turn"]
```

---

## 2. System 1: Distributed Edge Mesh Anatomy

The edge mesh resides on subnet `10.10.12.90–93`. Each node is an NVIDIA Jetson Nano 2GB Developer Kit (T210 quad-core ARM A57 @ 1.43 GHz, 128-core Maxwell CUDA GPU, 2GB unified LPDDR4, 11GB swap) running Linux Tegra (L4T R32.7.6 / JetPack 4.6) with Docker 24.0.2 (`nvidia` runtime).

### 2.1. Node Workload Sharding

| Node | IP | Service Port | Model / Engine | Role & Operational Boundary |
| :--- | :--- | :--- | :--- | :--- |
| **`node900`** | `10.10.12.90` | `11434` (Ollama) | `tev1:0.8b` (833 MB) | **Ingress Triage & Dispatcher:** Classifies incoming turns into target agents (`infra`, `database`, `puzzle`, `research`, `website`, `finance`, `main`) via `/v1/systemone`. Evaluates urgency and compute tier. |
| **`node901`** | `10.10.12.91` | `11434` (Ollama) | `tev1:0.8b` (833 MB) | **Security Guardrail:** Pre-execution audit of prompts and tool parameters for secret leakage (private keys, API tokens), prompt injection, and host escape commands. |
| **`node902`** | `10.10.12.92` | `11434` (Ollama) | `nomic-embed-text:latest` (274 MB) | **Semantic Memory Engine:** Generates 768-dimensional vector embeddings for OpenClaw memory searches and trajectory archives via `/api/embeddings`. |
| **`node903`** | `10.10.12.93` | `11434` (Ollama) | `tev1:0.8b` (833 MB) | **Session Observer & Rubric Evaluator:** Offloads OpenClaw utility model checks. Scores task convergence against rubrics; cuts stuck loops early. Mounts `/mnt/clusterfs2` via resilient systemd automount. |

### 2.2. Tev1 Single-Pass Classification Engine
Tev1 replaces token generation with mathematical probability distribution over explicit criteria schemas at `/v1/systemone`:
* **Zero Hallucination:** Outputs floating-point logits (0.00–1.00) directly matching the user-defined rubric.
* **Batch Evaluation:** Evaluates up to 64 independent boolean, categorical, or rubric questions in a single forward pass.
* **Latency Profile:** 15ms–40ms total inference time over Gigabit Ethernet.

```jsonc
// Example /v1/systemone Ingress Schema
{
  "model": "tev1:0.8b",
  "state": "The primary PostgreSQL database on chonk is throwing connection pool timeout errors under heavy load.",
  "questions": {
    "target_agent": {
      "type": "choice",
      "instructions": "Which specialist agent should triage this event?",
      "criteria": {
        "infra": "Host OS, Docker daemon, network interfaces, and cluster operations",
        "database": "Database servers, migrations, query pools, and SQL storage",
        "research": "Documentation and external web research"
      }
    },
    "urgent": {
      "type": "choice",
      "instructions": "Is immediate operator attention required?",
      "criteria": {
        "yes": "Immediate operator intervention is needed",
        "no": "Can be logged or deferred"
      }
    }
  }
}
```

### 2.3. Edge Hardware & MicroSD Wear Hardening
Because Jetson Nano 2GB nodes run on microSD storage, 24/7 continuous duty requires filesystem wear protection:
1. **Mount Flags:** Root filesystem mounted with `noatime,nodiratime` to eliminate metadata writes.
2. **Volatile Journald:** Capped at 32MB in memory (`Storage=volatile`, `RuntimeMaxUse=32M`) to prevent continuous flash writes.
3. **Resilient Automount:** NFS mounts configured via systemd automount:
   ```text
   _netdev,auto,x-systemd.automount,x-systemd.requires=network-online.target,timeo=14,retrans=2,nofail
   ```

---

## 3. System 2: Deep Reasoning & Model Tiering

To prevent unexpected cloud API costs and maximize hardware utilization, compute allocation follows a strict cost-gated hierarchy:

```
[Inbound Request]
       │
       ▼
[Tev1 System 1 Router @ node900]
       ├── Trivial / Routine ────────► Local ROCm (RX 9070 XT @ chonk)
       ├── Deep Reasoning (Free) ────► Google Gemini 2.5 Flash (1M Ctx)
       ├── Heavy Local Code/MoE ─────► Windows Gaming Rig (35B MoE @ 10.10.9.69)
       └── Paid Cloud Escalation ────► Gate: Operator Confirmation Required
```

1. **Local Workstation Tier (`chonk`):**
   - Hardware: AMD Ryzen 9, 64GB DDR5, AMD Radeon RX 9070 XT (16GB VRAM, ROCm 6.2).
   - Models: `devstral-small-2:latest` (24B quantized), `qwen2.5-coder:14b`, `llama3.2:3b`.
   - Role: Zero-cost primary agent operations.
2. **Local Heavy Compute Tier (Windows Gaming Rig `10.10.9.69`):**
   - Models: `qwen3.6:latest` (35B MoE), `tev1:4b` (high-precision rubric scoring).
   - Role: Burst capacity when powered on.
3. **Cloud Free Tier (Google AI Studio / OpenRouter):**
   - Models: `gemini-2.5-flash` (1M token context window).
   - Role: Massive repository ingestion, broad research synthesis, cross-codebase audits.

---

## 4. Telemetry & Metrics Pipeline Architecture

Monitoring edge AI nodes with 2GB total RAM requires a strict separation of concerns to avoid swap thrashing.

```mermaid
flowchart LR
    subgraph JetsonNodes["Jetson Nano Edge Nodes (10.10.12.90-93)"]
        NE["node_exporter (:9100)\n~18 MB RAM"]
        TF["Textfile Collector\nThermals + Docker Health"]
        Ollama["ollama-jetson (:11434)\ntev1:0.8b / nomic-embed"]
    end

    subgraph ChonkCaller["Workstation chonk (10.10.8.60)"]
        Router["OpenClaw System 1 Middleware\n& export_lab_metrics.py"]
        InferenceMetrics["Caller-Side Metrics Engine\nLatency, Slots, Confidence"]
    end

    subgraph K8s["K3s Cluster Monitoring (10.10.12.3 / 10.10.16.66)"]
        Prom["Prometheus Operator"]
        Blackbox["blackbox_exporter\nGET /api/tags (60s)"]
        Grafana["Grafana Dashboards & Alerts"]
    end

    subgraph PublicUI["Public Bitsmasher Website"]
        MetricsPage["/lab/metrics/ Dashboard\n3-Tier View: Edge | Local | Cloud"]
    end

    TF -->|Scratch Export| NE
    Prom -->|Scrape :9100| NE
    Blackbox -->|Liveness Probe| Ollama
    Router -->|Inference Calls| Ollama
    Router --> InferenceMetrics
    InferenceMetrics -->|Aggregated Telemetry| MetricsPage
    Prom --> Grafana
```

### 4.1. Layer A: Lightweight On-Node Host Health (~20MB RAM)
* **`prometheus/node-exporter` (ARM64) on Port 9100:** Minimal resource footprint (~18MB resident memory).
* **Textfile Collector (`/var/lib/node_exporter/textfile_collector`):**
  - Jetson Thermal Zones (`/sys/devices/virtual/thermal/thermal_zone*/temp`).
  - Container health and restart counters (`docker inspect -f '{{.RestartCount}}' ollama-jetson`).
* **Liveness Probing via `blackbox_exporter`:**
  - Probes `GET http://10.10.12.90–93:11434/api/tags` every 60 seconds.
  - **Zero Synthetic Inference:** Never executes dummy `/v1/systemone` calls on automated intervals to prevent eviction of the model weights from GPU memory.
* **Prometheus Alerting Thresholds:**
  - `MemAvailable < 150 MiB` or `SwapUsed > 50%`
  - `ThermalZoneTemp > 75°C`
  - `RootFilesystemAvail < 15%`
  - `ContainerRestartCount > 0`

### 4.2. Layer B: Caller-Side Inference Telemetry (0MB Jetson Overhead)
All inference profiling is recorded from the caller on `chonk` (`10.10.8.60`):
* `jetson_inference_duration_seconds`: Histogram measuring roundtrip decision latency by node and model.
* `jetson_inference_requests_total`: Counter tracking total decisions, HTTP statuses, and timeouts.
* `jetson_systemone_confidence`: Histogram recording calibrated decision confidence scores.
* `jetson_systemone_batch_slots`: Number of criteria evaluated per single forward pass.

### 4.3. Layer C: Public Operations Dashboard (`/lab/metrics/`)
The public-facing laboratory metrics dashboard (`https://bitsmasher.net/lab/metrics/`) is updated to reflect the 3-tier architecture:
1. **Edge Jetson Tier (System 1):** Sub-second classification turns, zero hallucinated tokens, continuous 24/7 reflex mesh status.
2. **Local ROCm Tier (System 2):** High-throughput local token generation on `chonk`'s RX 9070 XT.
3. **Cloud Tier (System 2):** Large-context deep reasoning turns via Google Gemini and OpenRouter.

---

## 5. Implementation Roadmap & Execution Gates

| Phase | Milestone | Deliverables | Verification Gate |
| :--- | :--- | :--- | :--- |
| **Phase 1** | **Ansible Node Exporter Rollout** | Deploy ARM64 `node_exporter` + thermal textfile scripts to `node900`–`node903`. | `curl -s http://10.10.12.90:9100/metrics \| grep node_thermal` |
| **Phase 2** | **K3s ServiceMonitor & Blackbox Config** | Add Endpoints, ServiceMonitor, and 60s `/api/tags` HTTP probe to Prometheus Operator. | Prometheus Target state `UP` for all 4 Jetson nodes. |
| **Phase 3** | **`node902` Memory Engine Deployment** | Restore SD card using `ddrescue` image, clean L4T 32.7.6 flash, deploy `nomic-embed-text`. | `curl -s http://10.10.12.92:11434/api/embeddings` returns 768-dim vector. |
| **Phase 4** | **Public Metrics Pipeline Convergence** | Update `export_lab_metrics.py`, `HighLevelDesign.md`, and `/lab/metrics/` UI for 3-tier reporting. | `python3 export_lab_metrics.py` generates valid v2.5 `metrics.json`. |
| **Phase 5** | **Lab Manual Synchronization** | Update `sections/hardware.tex`, `sections/agents.tex`, recompile `manual.md` and HTML pages. | Exact parity across LaTeX, Markdown, and static HTML manual assets. |
