# PhantomE2EE — Zero-Knowledge E2EE, Plausible Deniability & Systems Engineering Platform

[![Backend Tests](https://img.shields.io/badge/pytest-14%20passed-brightgreen)]()
[![Frontend Tests](https://img.shields.io/badge/vitest-38%20passed-brightgreen)]()
[![Total Verification](https://img.shields.io/badge/total%20tests-52%20passing-brightgreen)]()
[![Plausible Deniability](https://img.shields.io/badge/Crypto-HKDF%20Dual--State%20AEAD-cyan)]()
[![Computer Networks](https://img.shields.io/badge/Networks-RTT%20%7C%20MTU%20%7C%20Poisson%20Traffic-emerald)]()
[![Database Systems](https://img.shields.io/badge/Database-EXPLAIN%20Plan%20%7C%20B--Tree%20%7C%20WAL-amber)]()
[![WebRTC](https://img.shields.io/badge/WebRTC-P2P%20DataChannel-blue)]()
[![Steganalysis](https://img.shields.io/badge/Steganalysis-%CF%87%C2%B2%20PoV%20Attack%20Lab-orange)]()
[![Zero Knowledge](https://img.shields.io/badge/Security-Zero--Knowledge%20E2EE-white)]()

**PhantomE2EE** is a research-grade, full-stack privacy and systems engineering platform. Built with **React 18**, **FastAPI**, **Web Crypto API**, and **SQLAlchemy**, it demonstrates practical implementations of core computer science fundamentals across **Applied Cryptography**, **Computer Networks**, and **Database Systems (DBMS)**.

---

## 1. Core Engineering Pillars

```
+-----------------------------------------------------------------------------------------+
|                                    PHANTOME2EE ARCHITECTURE                             |
+-----------------------------------------------------------------------------------------+
|  1. APPLIED CRYPTOGRAPHY                                                                |
|     * RFC 5869 HKDF-SHA256 Dual-Subkey Derivation (Master PIN 1337 vs Duress PIN 0000)   |
|     * Web Crypto API: P-256 ECDH Key Agreement + AES-256-GCM Authenticated Encryption  |
|     * P-256 ECDSA-SHA256 Digital Signatures (Non-repudiation & Tamper Resistance)      |
|     * Shannon Entropy Calculation: H(X) = -SUM p(x) * log2 p(x) with sliding window    |
+-----------------------------------------------------------------------------------------+
|  2. COMPUTER NETWORKS & PROTOCOLS                                                       |
|     * Ethernet MTU Framing (1500 B MTU / 1420 B TCP Payload / 16 KB WebRTC Slices)     |
|     * Full-Duplex WebSocket Signaling & State Machine (sent -> delivered -> read)       |
|     * WebRTC P2P DataChannels (Direct browser-to-browser SCTP bypassing server)         |
|     * Poisson Cover Traffic Injection (delta_t = -ln(U)/lambda) against timing analysis|
|     * Rolling RTT and Jitter (sigma) Latency Tracking Oscilloscope                      |
+-----------------------------------------------------------------------------------------+
|  3. DATABASE SYSTEMS & STORAGE ENGINES                                                  |
|     * SQLite Write-Ahead Logging (WAL) & PRAGMA synchronous=NORMAL Concurrency          |
|     * Per-Connection Event Listeners: PRAGMA busy_timeout=5000 & foreign_keys=ON        |
|     * Composite B-Tree Index (mailbox_hash, created_at): O(log N) Seeks vs O(N) Scans   |
|     * EXPLAIN QUERY PLAN Live Execution Cost Verification                               |
|     * Cryptographic Shredding & Ephemeral Message Burning                               |
+-----------------------------------------------------------------------------------------+
|  4. STEGANOGRAPHY & STEGANALYSIS                                                        |
|     * PRNG-Scattered LSB Embedding via Web Workers (O(K) Partial Fisher-Yates Permute)  |
|     * Imperceptible Distortion Bounds (PSNR >= 50 dB, MSE < 0.5)                        |
|     * Westfeld & Pfitzmann Chi-Square (chi^2) Pairs of Values (PoV) Attack Resistance   |
+-----------------------------------------------------------------------------------------+
```

---

## 2. End-to-End Dataflow & Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Alice as Alice (Client A)
    participant Relay as FastAPI Async Relay
    participant DB as SQLite (WAL Mode)
    actor Bob as Bob (Client B)

    Note over Alice,Bob: Zero-Knowledge Key Registration
    Alice->>Alice: Web Crypto generateKey(P-256 ECDH + ECDSA)
    Alice->>Relay: POST /api/users/register {public_ecdh_key, public_sign_key}
    Relay->>DB: INSERT INTO users (keys only, zero private data)

    Note over Alice,Bob: Plausibly Deniable Message Exchange
    Alice->>Alice: deriveSharedSecretBytes(Alice.ecdhPriv, Bob.ecdhPub)
    Alice->>Alice: HKDF Subkey A (Master 1337) + Subkey B (Duress 0000)
    Alice->>Alice: AES-256-GCM Encrypt + Quantize to 512B Block
    Alice->>Alice: ECDSA Sign(ciphertext)
    Alice->>Relay: WS /ws/{alice_id} {ciphertext, iv, signature, mailbox_hash}
    Relay->>DB: INSERT INTO messages (blinded token, ciphertext only)
    Relay-->>Bob: WS Relay packet
    Bob->>Bob: ECDSA Verify(Alice.signPubKey) -> Abort if tampered
    Bob->>Bob: Master Mode (1337) -> Reveals Classified Secret
    Bob->>Bob: Duress Mode (0000) -> Reveals Decoy Message (Zero Secret Leakage)
```

---

## 3. Computer Science Fundamentals & Complexity Analysis

| CS Domain | Concept | Implementation | Complexity |
|---|---|---|---|
| **Cryptography** | Key Derivation | HKDF-SHA256 (RFC 5869) dual subkey expand | $O(\text{len}(\text{secret}))$ |
| **Cryptography** | Information Theory | Shannon Entropy calculation across byte distributions | $O(N)$ time, $O(1)$ space (256 bins) |
| **Steganography** | Bit Scattering | Partial Fisher-Yates shuffle using Mulberry32 PRNG | $O(K)$ time where $K = \text{bits to embed}$ |
| **Networks** | Traffic Shaping | Inverse CDF of Exponential Distribution $\Delta t = -\frac{\ln(U)}{\lambda}$ | $O(1)$ per packet |
| **Networks** | Telemetry | Rolling window standard deviation $\sigma = \sqrt{\frac{1}{N}\sum(x_i - \mu)^2}$ | $O(W)$ where $W = 15$ |
| **DBMS** | Query Optimization | Composite B-Tree index on `(mailbox_hash, created_at)` | **$O(\log N)$ Seek** vs $O(N)$ Scan |
| **DBMS** | Concurrency | SQLite WAL (Write-Ahead Logging) + `PRAGMA busy_timeout=5000` | Non-blocking concurrent reads |

---

## 4. Production Performance & Build Optimizations

The frontend build has been optimized using Vite and Rollup chunk splitting to eliminate monolithic bundle warnings:

* **Production Code Splitting:**
  * `index.js` (App logic): **92 kB** (down from 646 kB)
  * `vendor-icons.js` (`lucide-react` tree-shaken icons): **22 kB**
  * `vendor-charts.js` (`recharts` & D3 telemetry components): **531 kB**
  * `stego.worker.js` (Isolated background thread): **3.3 kB**
* **Memory Hygiene:**
  * Web Worker embedding tasks cleanly terminate on modal unmount via `useRef` handles.
  * Preview blobs are systematically revoked via `URL.revokeObjectURL()` to prevent client memory leaks.

---

## 5. Verification & Test Suite

The platform contains 52 unit and integration tests across all four pillars:

```powershell
# Frontend Unit & Subsystem Tests (38 passing)
cd frontend
npx vitest run

# Backend API & Cryptography Tests (14 passing)
cd backend
python -m pytest tests/ -v

# Production Bundle Verification (Zero build warnings)
cd frontend
npm run build
```

---

## 6. How to Run Locally

### Prerequisites
* Python 3.10+
* Node.js 18+

### Step 1: Start Backend Relay
```powershell
cd backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```
*Backend runs on `http://127.0.0.1:8000`*

### Step 2: Start Frontend Client
```powershell
cd frontend
npm install
npm run dev
```
*Frontend runs on `http://localhost:5173` (or `http://localhost:3000` depending on port config)*

### Step 3: Connect Two Clients
* Open `http://localhost:5173` in **Browser Window 1** (e.g. Chrome) $\rightarrow$ Register as `alice`.
* Open `http://localhost:5173` in **Browser Window 2** (e.g. Edge / Private Window) $\rightarrow$ Register as `bob`.
* Select peer from contact list and test E2EE chat, Stego-PNG carrier transmission, and Dual-Vault coercion resistance.

---

## 7. Placement & Technical Interview Talking Points

1. **Applied Cryptography:** Why use HKDF over simple hashing? HKDF enforces the extract-then-expand paradigm, ensuring subkeys A and B are statistically independent even when derived from a shared secret.
2. **Plausible Deniability:** How does Duress Mode defend against coercion? A single ciphertext block contains both plaintexts padded with random chaff to a power-of-two boundary ($512\text{ B}$). Without PIN `1337`, the classified payload is computationally indistinguishable from random chaff.
3. **Computer Networks:** Why is Poisson cover traffic necessary if messages are already encrypted? Encryption protects message *content*, but packet metadata (packet size, transmission frequency, burst intervals) leaks user activity patterns. Generating $\Delta t \sim \text{Exp}(\lambda)$ traffic defeats statistical traffic analysis.
4. **Database Systems:** What is the difference between an Index Scan and an Index Seek? A full table scan inspects every row ($O(N)$). An index seek traverses the B-Tree from the root node to leaf pages in $O(\log N)$ time, directly retrieving the row pointer.
