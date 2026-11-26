# StayOS & TravOS Agentic Travel Mesh (`stayos-travel-mesh`)

[![AI-DLC Architecture](https://img.shields.io/badge/Architecture-AI--DLC_Enterprise_Mesh-c59b38?style=for-the-badge)](https://github.com/Amz34/stayos-travel-mesh)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B_%7C_FastAPI-15803d?style=for-the-badge)](https://github.com/Amz34/stayos-travel-mesh)
[![Zero-Token Deterministic Core](https://img.shields.io/badge/Runtime-Zero--Token_Deterministic_%2B_Vertex_AI-1d4ed8?style=for-the-badge)](https://github.com/Amz34/stayos-travel-mesh)
[![License: MIT](https://img.shields.io/badge/License-MIT-0c0d0e?style=for-the-badge)](./LICENSE)

> **Enterprise Cleanroom Synthesis of Multi-Agent Travel Planning (`TripDoc v3`), 4-Stage Hybrid Travel Recommendation Pipelines, Video/Reel-to-Location Intelligence, Brochure Inventory Extraction, and `HostOS / StayOS` Multi-Tenant Hotel PMS & WhatsApp AI Concierge.**  
> Engineered with **AI-DLC (AI-Driven Development Lifecycle)** architectural wiring by **Aamir Zameer ([Az. Consultants](https://amz34.github.io/az-consultants-cloud/))**.

---

## 1. Executive Architecture & AI-DLC Wiring

Modern travel technology and hospitality platforms fail when they rely on unconstrained single-pass LLM wrappers that hallucinate hotel distances, blow through traveler budgets, or require heavy GPU daemons.

**`stayos-travel-mesh`** decouples travel orchestration into **five deterministic, composable engines**:

```mermaid
flowchart TD
    subgraph ClientSurface ["1. Client & B2B Partner Surfaces"]
        WEB["Web & Mobile Booking Portals"]
        WA["WhatsApp Cloud API & IG DM Concierge"]
        B2B["B2B Group Brochure / PDF Upload"]
    end

    subgraph CoreEngines ["2. StayOS & TravOS 5-Engine Core (AI-DLC Wired)"]
        E1["Engine 1: TripDoc v3 Multi-Agent Planner\n+ Dynamic Budget Supervisor"]
        E2["Engine 2: 4-Stage Recommendation Pipeline\n(Hard Filter -> L2 Score -> pgvector -> Explain)"]
        E3["Engine 3: Reel / Video -> Location Intelligence\n(PySceneDetect + OpenCV + pHash + Vision)"]
        E4["Engine 4: Marketplace & Brochure Extractor\n(Structured Inventory Matching + Webhooks)"]
        E5["Engine 5: HostOS / StayOS Multi-Tenant PMS\n(Allotments, Folios, Check-In & AI Employees)"]
    end

    subgraph VerificationGates ["3. AI-DLC Governance & Pre-Flight Gates"]
        G1["Anti-Hallucination Confidence Scoring (>=0.92)"]
        G2["Budget Ceiling Supervisor Intervention"]
        G3["WhatsApp OpenGraph & Schema Parity Gate"]
    end

    WEB --> E1
    WEB --> E2
    WA --> E5
    B2B --> E4
    WEB --> E3

    E1 --> G1
    E1 --> G2
    E2 --> G1
    E5 --> G3
```

---

## 2. The Five Core Engines

| # | Engine Module | CLI Subcommand | Core Engineering Capability |
| :--- | :--- | :--- | :--- |
| **1** | **Multi-Agent AI Trip Planner (`TripDoc v3`)** | `stayos-mesh plan` | Parallel multi-city routing (`Origin → Makkah → Madinah → Airport`), day-wise itinerary synthesis, **Budget Supervisor** that automatically shifts vehicle/hotel tiers when budget ceilings are breached, and anti-hallucination confidence scoring. |
| **2** | **4-Stage Travel Recommendation Engine** | `stayos-mesh recommend` | **Stage 1**: Hard constraint filtering (walking distance, pax capacity, wheelchair access) → **Stage 2**: Deterministic feature scoring → **Stage 3**: Semantic vector similarity re-ranking → **Stage 4**: Natural-language explanation generation. |
| **3** | **Reel / Video → Location Timeline Intelligence** | `stayos-mesh reel-locate` | Scene boundary detection (`PySceneDetect`), keyframe extraction (`OpenCV`), perceptual hash (`pHash`) deduplication, landmark coordinate grounding, and chronological itinerary timeline assembly. |
| **4** | **Travel Marketplace & Brochure PDF Extractor** | `stayos-mesh extract-brochure` | Parses raw B2B travel brochures, PDF text, and group requisitions into structured room-block allotments, check-in windows, and wholesale contract rate matches. |
| **5** | **HostOS / StayOS — Multi-Tenant Hotel PMS** | `stayos-mesh pms-status` | Multi-tenant hotel operating system managing direct room allotments, front-desk folios, voucher generation, and 24x7 trilingual (`EN / العربية / اردو`) WhatsApp & Instagram DM AI employees. |

---

## 3. Quick Start & CLI Usage

### Run Directly via CLI (`stayos-mesh`)

```bash
# 1. Generate a Budget-Supervised Multi-City Umrah TripDoc v3
python3 stayos_mesh.py plan --guests 4 --makkah-nights 4 --madinah-nights 3 --budget-sar 1450 --json

# 2. Run the 4-Stage Hotel & Fleet Recommendation Engine
python3 stayos_mesh.py recommend --city MAKKAH --max-walk-m 450 --budget-nightly 220 --elderly true --json

# 3. Run Reel/Video -> Location Intelligence Timeline Extractor
python3 stayos_mesh.py reel-locate --reel-url "https://instagram.com/reel/haramain-sanctuary-tour" --json

# 4. Extract Structured Room Allotments from a B2B Brochure / Group Request
python3 stayos_mesh.py extract-brochure --text "Group of 18 pilgrims arriving Jeddah 14 Dec, need 5 nights Makkah 5-star shuttle + 3 nights Madinah near Northern Gate + private coach" --json

# 5. Inspect HostOS / StayOS Multi-Tenant Hotel PMS & WhatsApp AI Employee Status
python3 stayos_mesh.py pms-status --tenant "aima-intl-ksa" --json
```

---

## 4. License & Attribution

Released under the **MIT License**. Architected and maintained by **Aamir Zameer ([Az. Consultants](https://amz34.github.io/az-consultants-cloud/))**.
