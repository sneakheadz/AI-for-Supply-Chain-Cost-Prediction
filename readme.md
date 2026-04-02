<div align="center">

# 🏭 Supply Chain Intelligence MAS

### Production-Grade Multi-Agent System for Autonomous Supply Chain Pricing Intelligence

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)](https://terraform.io)
[![NVIDIA](https://img.shields.io/badge/NVIDIA-76B900?logo=nvidia&logoColor=white)](https://nvidia.com)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://python.org)

---

*Powered by **Llama-3.3-70B-Instruct** | Orchestrated via **LangGraph** | Deployed on **Azure Kubernetes Service***

---

[Architecture](#-architecture-overview) •
[Agents](#-agent-roster) •
[Infrastructure](#-infrastructure) •
[Getting Started](#-getting-started) •
[Security](#-security) •
[Contributing](#-contributing)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Architecture Overview](#-architecture-overview)
- [Agent Roster](#-agent-roster)
- [The ReAct Reasoning Loop](#-the-react-reasoning-loop)
- [Infrastructure](#-infrastructure)
- [Getting Started](#-getting-started)
- [Configuration](#-configuration)
- [Security](#-security)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🔍 Overview

The **Supply Chain Intelligence MAS** is an enterprise-grade, autonomous multi-agent system
designed to monitor global macroeconomic conditions, quantitatively forecast supply chain
disruptions, assess financial exposure, and generate hyper-personalized client communications —
all with minimal human intervention.

Instead of forcing a single model to handle every cognitive task, we decompose the problem space
into **four specialized AI agents**, each powered by the same **Llama-3.3-70B-Instruct** foundation model but equipped with distinct system prompts, permissions, and toolsets.

### 🎯 What Problem Does This Solve?

| Without MAS | With MAS |
|-------------|----------|
| Manual monitoring of commodity markets | 24/7 autonomous market surveillance |
| Days to assess pricing impact | Minutes to generate validated forecasts |
| Generic, delayed client communications | Hyper-personalized B2B emails in real-time |
| Human error in financial calculations | Sandboxed Python execution with self-healing code |
| Reactive pricing decisions | Proactive, confidence-gated pricing updates |

### 🔑 Key Capabilities

- **Real-time market intelligence** from Bing Search, Bloomberg, and maritime databases
- **Quantitative forecasting** with sandboxed Python code execution and self-correcting ReAct loops
- **Vector-powered contract analysis** using Azure AI Search over proprietary SLA documents
- **Automated B2B communications** with CRM-integrated, JSON-structured output payloads
- **Human-in-the-loop gates** that halt execution when forecast confidence drops below 85%
- **Zero public internet exposure** — all agents operate within private Azure VNet

---

## 🏗️ Architecture Overview
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          PRIVATE AZURE VNET (10.0.0.0/16)                      │
│                                                                                 │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                    AZURE KUBERNETES SERVICE (AKS)                        │   │
│  │                  (NVIDIA B300/H200 GPU Node Pools)                       │   │
│  │                                                                          │   │
│  │   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐             │   │
│  │   │   Agent 1    │    │   Agent 2    │    │   Agent 3    │             │   │
│  │   │  Market Intel│───▶│  Quant Analyst│───▶│  SC Strategist│           │   │
│  │   │  Gatherer    │    │  (Code Interp)│    │              │             │   │
│  │   └──────┬───────┘    └──────┬───────┘    └──────┬───────┘             │   │
│  │          │                   │                    │                     │   │
│  │          ▼                   ▼                    ▼                     │   │
│  │   ┌──────────────────────────────────────────────────┐                 │   │
│  │   │              LangGraph Orchestrator               │                 │   │
│  │   │           (ReAct Loop + State Machine)            │                 │   │
│  │   └──────────────────────┬───────────────────────────┘                 │   │
│  │                          │                                              │   │
│  │                          ▼                                              │   │
│  │                   ┌──────────────┐                                      │   │
│  │                   │   Agent 4    │                                      │   │
│  │                   │  Client Comms│                                      │   │
│  │                   │     Lead     │                                      │   │
│  │                   └──────────────┘                                      │   │
│  │                                                                          │   │
│  │   ┌─────────────┐  ┌─────────────┐  ┌──────────────────────────────┐  │   │
│  │   │ Azure Cache │  │  Azure AI   │  │  Llama-3.3-70B-Instruct      │  │   │
│  │   │ for Redis   │  │  Search     │  │  Inference Containers         │  │   │
│  │   │ (Short-term │  │  (Vector DB)│  │  (NVIDIA TensorRT-LLM)        │  │   │
│  │   │  Memory)    │  │             │  │                               │  │   │
│  │   └─────────────┘  └─────────────┘  └──────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────────┐   │
│  │  Private        │  │  Azure Key      │  │  Azure Monitor +            │   │
│  │  Endpoints      │  │  Vault          │  │  Application Insights       │   │
│  └─────────────────┘  └─────────────────┘  └─────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────┘
│                        │                          │
▼                        ▼                          ▼
┌─────────────┐       ┌────────────────┐        ┌─────────────────┐
│ Bloomberg   │       │  Bing Search   │        │  Salesforce /   │
│ REST APIs   │       │  API           │        │  Dynamics 365   │
│ Maritime DB │       │                │        │  CRM APIs       │
└─────────────┘       └────────────────┘        └─────────────────┘

> **Full interactive architecture diagram** available in [`ARCHITECTURE.md`](./ARCHITECTURE.md)

---

## 🤖 Agent Roster

### Overview Matrix

| Agent | Role | Primary Tools | Output |
|-------|------|---------------|--------|
| [Agent 1: Market Intel Gatherer](#agent-1-market-intel-gatherer) | Autonomous data extraction | Bing Search, Bloomberg, Maritime DB | Raw market data payload |
| [Agent 2: Quant Analyst](#agent-2-quantitative-analyst) | Mathematical validation & forecasting | Python sandbox (sandboxed) | Probability forecast + confidence score |
| [Agent 3: SC Strategist](#agent-3-supply-chain-strategist) | Business logic & risk assessment | Azure AI Search (Vector DB) | Margin impact + pricing delta |
| [Agent 4: Client Comms Lead](#agent-4-client-communications-lead) | Contextual content generation | Salesforce/Dynamics 365 CRM APIs | Final JSON execution payload |

---

### Agent 1: Market Intel Gatherer
┌─────────────────────────────────────────────────────┐
│  AGENT 1: MARKET INTEL GATHERER                     │
│  ─────────────────────────────────────────────────  │
│  Model:  Llama-3.3-70B-Instruct                     │
│  Mode:   Always-On Autonomous Monitoring            │
│                                                     │
│  PERMISSIONS:                                       │
│  ✅ Read: External APIs (Bing, Bloomberg)           │
│  ✅ Read: Maritime shipping databases               │
│  ❌ Write: Any internal systems                     │
│  ❌ Execute: Code                                   │
│                                                     │
│  TOOLS:                                             │
│  • Azure Bing Search API                            │
│  • Bloomberg REST API (futures data)                │
│  • Baltic Exchange / Maritime DB REST               │
│                                                     │
│  TRIGGER CONDITIONS:                                │
│  • Geopolitical events in key shipping lanes        │
│  • WTI/Brent crude futures movement > ±3%          │
│  • Baltic Dry Index deviation > ±5%                 │
│  • Natural disaster events near logistics hubs      │
└─────────────────────────────────────────────────────┘

**What it does:**
Continuously polls global news feeds and financial APIs. When a geopolitical event is 
detected (e.g., Strait of Hormuz disruption, Panama Canal congestion), it immediately 
fetches the latest WTI/Brent crude futures, Brent/WTI spread, and Baltic Dry Index (BDI) 
rates, packaging them into a structured raw data payload.

📄 [Full Agent 1 Documentation →](./docs/agents/agent-01-market-intel.md)

---

### Agent 2: Quantitative Analyst
┌─────────────────────────────────────────────────────┐
│  AGENT 2: QUANTITATIVE ANALYST (Code Interpreter)   │
│  ─────────────────────────────────────────────────  │
│  Model:  Llama-3.3-70B-Instruct                     │
│  Mode:   On-Demand (triggered by Agent 1)           │
│                                                     │
│  PERMISSIONS:                                       │
│  ✅ Read: Raw data from Agent 1                     │
│  ✅ Execute: Python in isolated sandbox             │
│  ✅ Read: Historical price time-series data         │
│  ❌ Write: Any external systems                     │
│  ❌ Network: No outbound internet from sandbox      │
│                                                     │
│  TOOLS:                                             │
│  • Sandboxed Python Runtime (gVisor isolated)       │
│  • NumPy, Pandas, SciPy, Statsmodels               │
│  • Historical commodity price dataset (internal)    │
│                                                     │
│  SELF-HEALING CAPABILITIES:                         │
│  • Autonomous code rewrite on execution failure     │
│  • Up to 5 retry attempts before human escalation   │
│  • Outputs confidence score (0.0 - 1.0)            │
└─────────────────────────────────────────────────────┘

**What it does:**
Receives the raw market data payload and writes Python code to compute rolling averages,
run OLS/ARIMA regressions, and generate a probabilistic price-spike forecast with a 
confidence score. If code execution fails, the agent autonomously rewrites and retries.

📄 [Full Agent 2 Documentation →](./docs/agents/agent-02-quant-analyst.md)

---

### Agent 3: Supply Chain Strategist
┌─────────────────────────────────────────────────────┐
│  AGENT 3: SUPPLY CHAIN STRATEGIST                   │
│  ─────────────────────────────────────────────────  │
│  Model:  Llama-3.3-70B-Instruct                     │
│  Mode:   On-Demand (triggered by Agent 2)           │
│                                                     │
│  PERMISSIONS:                                       │
│  ✅ Read: Agent 2 forecast payload                  │
│  ✅ Read: Azure AI Search (Vector DB)               │
│  ✅ Read: Internal margin/contract data (via RAG)   │
│  ❌ Write: Any external systems                     │
│  ❌ Execute: Code                                   │
│                                                     │
│  TOOLS:                                             │
│  • Azure AI Search (vector similarity search)       │
│  • RAG pipeline over:                               │
│    - Logistics contracts                            │
│    - SLA agreements                                 │
│    - Historical margin data                         │
│    - Penalty clause indexes                         │
│                                                     │
│  DEBATE GATE:                                       │
│  • Cross-validates with Agent 2 findings           │
│  • HALTS system if confidence < 85%                 │
│  • Routes to human operator queue on halt           │
└─────────────────────────────────────────────────────┘

**What it does:**
Queries the vector database containing proprietary logistics contracts and SLA agreements 
using semantic similarity search. Calculates exact financial exposure and determines the 
precise percentage price adjustment required to protect margins without violating SLA 
penalty clauses. Participates in the agent debate gate.

📄 [Full Agent 3 Documentation →](./docs/agents/agent-03-supply-chain-strategist.md)

---

### Agent 4: Client Communications Lead
┌─────────────────────────────────────────────────────┐
│  AGENT 4: CLIENT COMMUNICATIONS LEAD                │
│  ─────────────────────────────────────────────────  │
│  Model:  Llama-3.3-70B-Instruct                     │
│  Mode:   On-Demand (post human-approval gate)       │
│                                                     │
│  PERMISSIONS:                                       │
│  ✅ Read: Agent 3 strategy payload                  │
│  ✅ Read: CRM client profiles                       │
│  ✅ Write: JSON execution payload (output only)     │
│  ❌ Write: Directly to CRM (requires human gate)   │
│  ❌ Send: Emails directly (requires human gate)     │
│                                                     │
│  TOOLS:                                             │
│  • Salesforce REST API (read-only)                  │
│  • Microsoft Dynamics 365 API (read-only)           │
│  • Client contract history retrieval               │
│  • Industry-specific tone calibration              │
│                                                     │
│  OUTPUT FORMAT:                                     │
│  • Strict JSON schema (see api-reference.md)        │
│  • Per-client personalization variables             │
│  • Macroeconomic justification block               │
└─────────────────────────────────────────────────────┘

**What it does:**
Fetches client profiles from CRM, then drafts hyper-personalized B2B price adjustment
emails for each affected customer, explaining the specific macroeconomic factors driving 
the change. Outputs a strict JSON execution payload — which awaits human sign-off before
any email is dispatched.

📄 [Full Agent 4 Documentation →](./docs/agents/agent-04-client-comms.md)

---

## 🔄 The ReAct Reasoning Loop
                ┌─────────────────────────────┐
                │   MARKET ANOMALY DETECTED    │
                │   (Agent 1 Trigger)          │
                └──────────────┬──────────────┘
                               │
                               ▼
      ┌────────────────────────────────────────────┐
      │                  PLAN                       │
      │  Orchestrator decomposes the event into     │
      │  subtasks and assigns to specialist agents  │
      └──────────────────────┬─────────────────────┘
                             │
                             ▼
      ┌────────────────────────────────────────────┐
      │                 EXECUTE                     │
      │  • Agent 1: Fetch Bloomberg futures         │
      │  • Agent 2: Write + run Python analytics    │
      │  • Agent 3: Query vector DB (RAG)           │
      └──────────────────────┬─────────────────────┘
                             │
                             ▼
      ┌────────────────────────────────────────────┐
      │                 OBSERVE                     │
      │  Agents review tool output.                 │
      │  If Python fails → Agent 2 rewrites code   │
      │  and re-executes (up to 5 retries)         │
      └──────────────────────┬─────────────────────┘
                             │
                             ▼
      ┌────────────────────────────────────────────┐
      │                  DEBATE                     │
      │  Agent 2 ←──────────────────→ Agent 3      │
      │                                             │
      │  Cross-validate forecast findings           │
      │                                             │
      │  Confidence ≥ 85%?                          │
      │       YES ──────────────────────┐           │
      │       NO  ──→ HUMAN ESCALATION  │           │
      └─────────────────────────────────┼───────────┘
                                        │
                                        ▼
      ┌────────────────────────────────────────────┐
      │               HUMAN GATE                   │
      │  Manager reviews payload in secure portal  │
      │  OIDC/SAML authenticated approval          │
      │  APPROVE ──────────────────────┐           │
      │  REJECT  ──→ Loop back or halt │           │
      └────────────────────────────────┼───────────┘
                                       │
                                       ▼
      ┌────────────────────────────────────────────┐
      │                 OUTPUT                      │
      │  Final JSON payload generated by Agent 4   │
      │  • Pricing updates per client segment      │
      │  • Personalized email copy                 │
      │  • Macroeconomic justification blocks      │
      │  • CRM action metadata                     │
      └────────────────────────────────────────────┘

📄 [Detailed ReAct Loop Documentation →](./docs/reasoning-loop.md)

---

## 🏗️ Infrastructure

### Compute & Orchestration

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Container Orchestration | Azure Kubernetes Service (AKS) | Workload scheduling, autoscaling |
| GPU Nodes | NVIDIA B300 / H200 | High-throughput LLM inference |
| GPU Management | NVIDIA Operator for Kubernetes | TPS optimization, GPU scheduling |
| Inference Runtime | NVIDIA TensorRT-LLM | Llama-3.3-70B quantized inference |
| Agent Framework | LangGraph | ReAct loop orchestration |

### Data & Memory

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Long-Term Memory | Azure AI Search | Vector embeddings of past decisions |
| Short-Term Memory | Azure Cache for Redis | Inter-agent context sharing |
| Code Sandbox | gVisor (runsc) | Isolated Python execution |
| Secret Management | Azure Key Vault | API keys, credentials |

### Security & Networking

| Component | Technology | Purpose |
|-----------|-----------|---------|
| IaC Provisioning | Terraform | Immutable infrastructure |
| Identity | OIDC / SAML | Passwordless enterprise auth |
| Network Isolation | Azure Private VNet + Private Endpoints | Zero public exposure |
| API Gateway | Azure API Management | Rate limiting, auth, observability |
| Monitoring | Azure Monitor + App Insights | Full-stack observability |

📄 [Full Infrastructure Documentation →](./docs/infrastructure/)

---

## 🚀 Getting Started

### Prerequisites

```bash
# Required tooling
az --version          # Azure CLI >= 2.50.0
kubectl version       # >= 1.28
terraform --version   # >= 1.6.0
helm version          # >= 3.12.0
python --version      # >= 3.11
