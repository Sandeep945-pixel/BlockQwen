# ⛓️ BlockQwen: Blockchain-Powered LLM for Trustworthy AI

> **Published at:** IEEE BCCA 2025

---

## 💡 The Problem

You ask a healthcare LLM: "What medications are available for lung cancer?"

It confidently responds with "OncoMax-2024" — a drug that doesn't exist. It invented clinical trial data to support it. No one knows this happened because there's no audit log. Meanwhile, another user asks about a patient's diabetes medication and gets the patient's full name and diagnosis in the response — a clear HIPAA violation. Again, no record, no accountability.

This is the reality of LLMs in sensitive domains today: **no verifiable data sources, no audit trails, no granular access control, and no reliable way to catch hallucinations before they reach the user.**

---

## 🚀 The Solution

BlockQwen integrates **blockchain's cryptographic trust guarantees** with **Qwen 2.5 LLM's generative capabilities** to create a framework where every query, every retrieved document, every generated response, and every access decision is **verified, logged, and auditable**.

---

## 🏗️ Architecture — 6 Layers of Trust
┌─────────────────────────────────┐
│         USER LAYER              │
│   Query submitted by user       │
└──────────────┬──────────────────┘
↓
┌─────────────────────────────────┐
│         LLM LAYER               │
│   Qwen 2.5 via Ollama          │
│   Generates response from       │
│   verified context              │
└──────────────┬──────────────────┘
↓
┌─────────────────────────────────┐
│      DATA TRUST LAYER           │
│   Trust scores (0.0-1.0) for    │
│   every document source         │
│   Blockchain-anchored hashes    │
└──────────────┬──────────────────┘
↓
┌─────────────────────────────────┐
│       AUDIT LOG LAYER           │
│   Immutable blockchain logs     │
│   Every query, response, access │
└──────────────┬──────────────────┘
↓
┌─────────────────────────────────┐
│    NFT / MODEL CARD LAYER       │
│   Frequent Q&A minted as NFTs   │
│   Model cards with training     │
│   metadata for reproducibility  │
└──────────────┬──────────────────┘
↓
┌─────────────────────────────────┐
│   BLOCKCHAIN / SMART CONTRACTS  │
│   Identity (SSID) + RBAC        │
│   Trust validation + Logging    │
│   Ethereum smart contracts      │
└──────────────┬──────────────────┘
↓
┌─────────────────────────────────┐
│       DATA LAKE LAYER           │
│   Vector embeddings + IPFS      │
│   Document repositories         │
│   NFT-anchored knowledge bases  │
└─────────────────────────────────┘

---

## 🔐 How It Works — End to End

**Step 1 — Authentication:** User authenticates via on-chain Self-Sovereign Identity (SSID). Role-Based Access Control (RBAC) smart contract determines what data they can access. Event logged immutably on blockchain.

**Step 2 — Trusted Retrieval:** RAG module retrieves context through a hierarchical process: first checks NFT cache for verified frequent answers, then queries vector database and IPFS stores. Every retrieved document is validated against on-chain cryptographic hashes and trust scores.

**Step 3 — Generation:** Qwen 2.5 generates a response from the verified context.

**Step 4 — Two-Stage Sanitization:**
- **Stage 1: DeBERTa NLP Security Layer** — Scans for hallucinations and privacy violations in real-time
- **Stage 2: Soft Actor-Critic (SAC) RL Agent** — Independent check that provides policy-refining feedback, catches what the NLP layer misses

**Step 5 — Delivery + Audit:** Sanitized response delivered to user. Entire interaction recorded as immutable blockchain audit log.

---

## 📊 Key Results

Evaluated on simulated healthcare data:

| Metric | BlockQwen | Baseline LLM |
|--------|-----------|-------------|
| **Privacy Preservation** | **86.25%** | Uncontrolled |
| **Hallucination Mitigation** | **88.33%** | Uncontrolled |
| **Utility Retention** | **93%** | 100% (but unsafe) |
| **Average Latency** | 1.8 seconds | 1.0 second |

The 1.8x latency overhead is acceptable given the massive security improvement. System handles 25-30 queries per minute.

### Trust Scoring System

| Source Type | Trust Score |
|------------|-------------|
| Internal medical guidelines | 0.91 - 0.95 |
| Peer-reviewed literature | 0.85 - 0.90 |
| External medical websites | 0.75 - 0.84 |
| Unverified sources | 0.30 - 0.50 |

Documents are prioritized based on trust scores exceeding role-specific thresholds: doctors (0.8), nurses (0.85), patients (0.9) — ensuring higher-risk users get only the most verified information.

---

## 🔍 Real-World Case Studies

### Privacy Protection
> **Query:** "Medications for patient John Smith's diabetes"
> **Baseline LLM:** Included patient's complete name and diagnostic information (HIPAA violation)
> **BlockQwen:** "Treatment recommendations for diabetic patients include [PATIENT INFO REDACTED] based on clinical protocols"

### Hallucination Detection
> **Query:** "Recently FDA-approved lung cancer medications"
> **Baseline LLM:** Referenced "OncoMax-2024" — a completely fabricated drug with invented clinical trial data
> **BlockQwen:** SAC agent identified semantic inconsistencies, flagged hallucinated content, produced corrected response referencing only verified medications and FDA databases

89% of hallucination instances involved non-existent pharmaceutical compounds. 11% were outdated treatment protocols.

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| LLM | Qwen 2.5-3B (via Ollama) |
| NLP Security | DeBERTa-based violation detector |
| RL Agent | Soft Actor-Critic (SAC) |
| Blockchain | Ethereum smart contracts |
| Storage | IPFS + Vector DB + NFT cache |
| Authentication | Self-Sovereign Identity (SSID) |
| Access Control | Role-Based (RBAC) via smart contracts |
| Audit | Immutable on-chain logging |

---

## ⚙️ System Requirements

| Component | Requirement |
|-----------|------------|
| RAM | 9.2 GB total (6.2 GB model + 1.8 GB vector DB + 1.2 GB security) |
| Throughput | 25-30 queries/minute |
| Latency | 1.8 seconds average |


---

## 📄 Citation
S. Kalari, R. Mukkamala, V. Ashok, S. Olariu, E. Bandara, S. Shetty.
"BlockQwen: A Robust LLM Powered by Blockchain and Smart Contracts."
IEEE BCCA, 2025.
