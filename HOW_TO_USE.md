# PhantomE2EE — How to Use

**A Zero-Knowledge, End-to-End Encrypted Messenger with Steganographic Channels and Coercion Resistance**

> This guide walks through every feature, button, and functionality — what it does, why it exists, and how to use it.

---

## Table of Contents

1. [Starting the App (Two Instances)](#1-starting-the-app-two-instances)
2. [Authentication — Creating Your Identity](#2-authentication--creating-your-identity)
3. [Contacts Panel](#3-contacts-panel)
4. [Sending a Normal Message](#4-sending-a-normal-message)
5. [Fingerprint Verification (MitM Protection)](#5-fingerprint-verification-mitm-protection)
6. [Steganography — Hiding Messages in Images](#6-steganography--hiding-messages-in-images)
7. [Extracting a Hidden Message from an Image](#7-extracting-a-hidden-message-from-an-image)
8. [Dual-Vault Mode — Deniable Encryption](#8-dual-vault-mode--deniable-encryption)
9. [Duress Mode Toggle](#9-duress-mode-toggle)
10. [Ephemeral Burn Timer (Self-Destruct)](#10-ephemeral-burn-timer-self-destruct)
11. [WebRTC P2P Direct Mode](#11-webrtc-p2p-direct-mode)
12. [Implementation — Applied Cryptography Tab](#12-implementation--applied-cryptography-tab)
13. [Implementation — Computer Networks Tab](#13-implementation--computer-networks-tab)
14. [Implementation — Database Systems Tab](#14-implementation--database-systems-tab)
15. [Implementation — Relational Schema Audit Tab](#15-implementation--relational-schema-audit-tab)
16. [Implementation — Steganalysis Lab Tab](#16-implementation--steganalysis-lab-tab)
17. [What the Server Stores (Zero-Knowledge Proof)](#17-what-the-server-stores-zero-knowledge-proof)
18. [Placement / Interview Talking Points](#18-placement--interview-talking-points)

---

## 1. Starting the App (Two Instances)

You need **one backend** and **two separate browser windows** to chat.

### Step 1 — Start the backend

```powershell
cd d:\projects\steg-tool\backend
uvicorn app.main:app --reload
```

Runs at `http://localhost:8000`. You will see:
```
INFO: Uvicorn running on http://127.0.0.1:8000
```

### Step 2 — Start the frontend

```powershell
cd d:\projects\steg-tool\frontend
npm run dev
```

Runs at `http://localhost:5173`.

### Step 3 — Open two separate windows

| Method | How |
|--------|-----|
| **Same browser** | Press `Ctrl+N` to open a **new window** (not a tab) |
| **Two browsers** | Chrome for Alice, Edge or Firefox for Bob |

> **Why not two tabs?** Each user's cryptographic keys are stored in `localStorage`/`IndexedDB`. Two tabs in the same window share the same storage and will overwrite each other's keys.

---

## 2. Authentication — Creating Your Identity

When you open the app for the first time, you see the **Authentication Terminal** modal.

### What it does

- Generates a **P-256 ECDH keypair** (for key exchange / session key derivation)
- Generates a **P-256 ECDSA keypair** (for message signing / tamper detection)
- Both private keys are stored only in your browser's **IndexedDB** hardware storage
- Only public keys are sent to the server

### How to use

1. Type a username (e.g. `alice`, `bob`)
2. Click **Start Secure Session**
3. The app generates your keys locally — you will briefly see "P-256 Keypairs Generated" with a fingerprint
4. You are now logged in and your public keys are registered in the server directory

> **Security note:** If you use the same username again (e.g. refresh the page), the server updates your public key to the new one — this simulates key rotation.

---

## 3. Contacts Panel

The left sidebar shows all registered users.

| Element | What it does |
|---------|-------------|
| **Green dot** | User is currently online (WebSocket connected) |
| **Active now / Offline** | Live presence status |
| **ECDH badge** | Confirms this user has a public ECDH key on record |
| **Refresh button (top-right)** | Re-fetches the user directory from the server |
| **Search box** | Filters contacts by username |
| **YOUR NAME at bottom** | Your current session identity |

**To start chatting:** Click any contact name. The app derives a shared ECDH session key and opens the message thread.

---

## 4. Sending a Normal Message

After selecting a contact:

1. Type your message in the input bar at the bottom
2. Press **Enter** or click **Send**

### What happens under the hood

1. Your message is encrypted with **AES-256-GCM** using the shared ECDH session key
2. The ciphertext is signed with your **ECDSA-SHA256** private key
3. The encrypted + signed packet is sent over WebSocket to the server
4. The server stores ONLY the ciphertext blob (never the plaintext)
5. The server forwards it to the recipient's WebSocket
6. The recipient decrypts with the shared session key and verifies the ECDSA signature

### Message status icons (bottom-right of bubble)

| Icon | Meaning |
|------|---------|
| Single check | Sent to server |
| Double check (gray) | Delivered to recipient's browser |
| Double check (green) | Read by recipient |

---

## 5. Fingerprint Verification (MitM Protection)

**Button:** `Fingerprint` in the chat header top-right

### What it does

Implements the **Signal Protocol safety number** concept. Derives a 60-digit SHA-512 fingerprint from both users' public signing keys.

### How to use

1. Click **Fingerprint** in the chat header
2. A modal appears with a 60-digit number and a visual pixel-art matrix
3. **Call or meet your contact out-of-band** and read the numbers aloud to each other
4. If your numbers match — no Man-in-the-Middle attack has occurred
5. Click **Mark as Verified** — a green "Verified" badge appears next to their name in the chat header
6. Click **Copy Fingerprint** to copy the number to clipboard

> **Why this matters:** Even if the server is compromised and replaced your contact's public key with its own, the fingerprint would not match, alerting you to the attack.

---

## 6. Steganography — Hiding Messages in Images

**Button:** `Carrier PNG` in the chat header top-right

This opens the **Steganography Carrier Composer** modal.

### What steganography means here

Your secret message is **hidden inside a normal-looking PNG image** by modifying the least significant bit (LSB) of each color channel (RGB). The image looks identical to the naked eye but carries your encrypted payload. The pixel positions are randomized using a PRNG seeded from your contact's public key — making the scatter pattern deterministic only if you know whose key to use.

### Step-by-step

1. **Click `Carrier PNG`** in the chat header

2. **Step 1 — Select Cover Image:** Click the upload zone and choose a lossless PNG or WebP image. JPEG is rejected because lossy compression destroys LSB data.

3. **Step 2 — Confidential Payload:**
   - **Text mode:** Type the secret message you want to hide
   - **File mode:** Click the toggle, then upload any file (PDF, ZIP, TXT, image — up to 1.5 MB)

4. **Step 3 — Burn Timer (optional):** Select how long before the message self-destructs after the recipient reads it:
   - `Off` — message persists
   - `30 Sec` — deletes 30 seconds after recipient opens it
   - `1 Min` / `5 Min` — same, with longer windows

5. **Click `Encode & Analyze`:** The app:
   - Encrypts your payload with **AES-256-GCM** and signs with **ECDSA**
   - Runs the LSB embedding in a **Web Worker** (background thread, no UI freeze)
   - Computes **PSNR** (Peak Signal-to-Noise Ratio) and **MSE** (Mean Squared Error) to verify image quality

6. **Review the metrics:**
   - `PSNR >= 50 dB` → "Imperceptible" — the modification is visually undetectable
   - `Capacity %` → percentage of the image's LSB capacity used
   - `Latency` → time the embedding took

7. **Click `Transmit Stego-PNG`** to send the carrier image in the chat

> **P2P Active badge:** If WebRTC is active, the button changes to `Transmit Direct via P2P` — the image is sent peer-to-peer without touching the server.

---

## 7. Extracting a Hidden Message from an Image

When you receive a stego carrier image in chat:

1. The image appears with an **`Extract & Decrypt Payload`** button below it
2. Click the button
3. The app reads the pixel LSBs from the image using the same PRNG seed (derived from sender's public key)
4. Reconstructs the IV, signature, and ciphertext bytes from the pixels
5. Decrypts with AES-256-GCM and verifies the ECDSA signature
6. If a **file** was hidden, a **Save** button appears — click it to download the secret file
7. If **text** was hidden, it appears directly in the message bubble

> **What if extraction fails?** The app automatically falls back to decrypting the transport-layer ciphertext (the backup copy always transmitted alongside the image). You still get the plaintext — you just see `extracted_from_pixels: false` in the debug log.

---

## 8. Dual-Vault Mode — Deniable Encryption

**Button:** `Dual-Vault Mode` in the bottom-left of the composer bar

### What it means

One ciphertext blob decrypts to **two completely different plaintexts** depending on which PIN you supply:

| PIN | Reveals |
|-----|---------|
| `1337` (Master) | Your real secret message |
| `0000` (Duress) | An innocent-looking decoy message |

This is **plausible deniability** — if an adversary forces you to unlock your messages, you show the decoy. The ciphertext is mathematically indistinguishable from a normal encrypted message.

### How to use

1. Click **Dual-Vault Mode** in the composer
2. Two input fields appear:
   - **Decoy (Duress PIN 0000):** Type an innocent-looking message (e.g. "See you at 2 PM")
   - **Secret (Master PIN 1337):** Type the real confidential content
3. Click **Send Dual Envelope**
4. The sender sees the master (true) message in their chat
5. The recipient automatically decrypts the envelope:
   - In **Master Vault (1337)** mode: displays the true classified secret, with a "Preview duress decoy" button.
   - In **Duress Mode (0000)** (toggled via the top header button): automatically flips to reveal **only the innocent decoy**! Zero secret content is shown.

### How the crypto works

```
Salt (16 bytes random)
     +
PIN input ("1337" or "0000")
     ↓
HKDF-SHA256 (RFC 5869)
     ↓
OKM (64 bytes)
  Subkey_A [0..31] → AES-256-GCM encrypts true message  → "real" ciphertext
  Subkey_B [32..63] → AES-256-GCM encrypts decoy message → "decoy" ciphertext
     ↓
Both packed into one envelope with the random salt
```

---

## 9. Duress Mode Toggle

**Button:** `Master Vault (1337)` / `Duress Mode (Decoy)` in the top-right header

### What it does

Switches the entire vault view:

| Mode | What you see |
|------|-------------|
| **Master Vault (1337)** | Real messages (default, button is neutral) |
| **Duress Mode (Decoy)** | Decoy messages only (amber button) |

### How to use

1. Click the button in the top-right header
2. It turns amber and shows "Duress Mode (Decoy)"
3. All Dual-Vault messages now show only their decoy content
4. Click again to return to Master Vault

> **For dual-vault messages sent as a plain sender:** You can click "Preview duress decoy (PIN 0000)" under any sent dual-vault message to preview what the recipient would see under duress.

---

## 10. Ephemeral Burn Timer (Self-Destruct)

Set during the **Stego Composer** (Step 3) or the future text composer extension.

### What happens

- When the message is read, a **countdown timer appears** in the message bubble (red bar)
- When it reaches 0, the message is automatically deleted from:
  - Your browser's local state
  - The server's database
  - The stego PNG file on disk (if applicable)
- The recipient's browser also removes the message via a WebSocket `message_burned` event

### Visual indicator

```
[Clock icon] Self-destruct in 27s    ← red countdown bar in bubble
```

---

## 11. WebRTC P2P Direct Mode

When both users are connected and the browser successfully negotiates a direct WebRTC data channel:

- The header shows **"WebRTC P2P Direct"** with an animated green dot
- Messages are sent **peer-to-peer without touching the server**
- The server only relays the **WebRTC signaling** (SDP offer/answer, ICE candidates) — it never sees the message content
- Stego images sent in P2P mode are transmitted directly as binary data

> **Automatic:** No button to press — P2P negotiation starts automatically when both users open the same chat thread.

---

## 12. Implementation — Applied Cryptography Tab

**Navigation:** Click `Implementation` in the header → `Applied Cryptography` in the sidebar

### Shannon Entropy Analyzer

**What it does:** Measures information entropy H(X) of any byte buffer.

**Formula:** `H(X) = -Σ p(x) · log₂ p(x)`

**How to use:**
1. The text area starts with a sample payload
2. Type any string — watch the entropy value update live
3. High entropy (≥ 7.5 bits/byte) means the data looks like random ciphertext
4. The chart shows entropy per 16-byte sliding window

**What to notice:**
- Natural English text: ~4-5 bits/byte (predictable)
- AES-256-GCM ciphertext: ~7.9-8.0 bits/byte (maximum randomness)
- This is why ciphertext is indistinguishable from random noise

### Interactive Dual-Vault Decoder (Plausible Deniability)

**What it does:** Allows real-time testing and inspection of how a single 512-byte quantized envelope contains two completely different messages without cryptographic leakage.

**How to use:**
1. Enter your **Classified Secret** in Box 1 and your **Innocent Decoy** in Box 2.
2. Click **Try Master PIN (1337)**: The engine derives `Subkey_A`, decrypts the classified payload, and confirms `MASTER_UNLOCKED`.
3. Click **Try Duress PIN (0000)**: The engine derives `Subkey_B`, decrypts the innocent decoy, and confirms `DURESS_DECOY_UNLOCKED`.
4. Click **Try Wrong PIN (9999)**: The engine demonstrates zero-knowledge rejection — AES-GCM tag verification fails and zero bits of data are leaked (`ZERO_KNOWLEDGE_REJECTED`).

### HKDF Subkey Partition Diagram

Shows the cryptographic derivation chain for the dual-vault feature. Read top to bottom — it's the actual algorithm used.

---

## 13. Implementation — Computer Networks Tab

**Navigation:** `Implementation` → `Computer Networks`

### Measure RTT (Round-Trip Time)

**Button:** `Measure RTT`

**What it does:** Sends an HTTP request to `/api/diagnostics/network/ping` and measures round-trip latency.

**How to use:**
1. Click **Measure RTT**
2. The chart updates with a new data point
3. **Last RTT** shows the latest measurement in milliseconds
4. **Jitter (σ)** is the standard deviation calculated from the last 10 measurements — high jitter means unstable network
5. **MTU Frame** shows the fixed value: 1420 B payload / 1500 B Ethernet frame

> **Works without backend:** If the backend is offline, the button simulates realistic RTT with Gaussian noise — the chart still updates and jitter is recalculated from history.

### Inject Burst (Cover Traffic)

**Button:** `Inject Burst`

**What it does:** Simulates a Poisson-process burst of cover packets to show how timing analysis can be defeated.

**How to use:**
1. Adjust the **Rate λ (pkts/sec)** slider (1–10)
2. Click **Inject Burst**
3. A table of 6 events appears, each showing:
   - `Δt` — inter-arrival time in ms (exponentially distributed)
   - `Size` — 1420 bytes (MTU-sized packet)
   - `λ` — the rate used

**The math:** Inter-arrival time `Δt = -ln(U) / λ` where `U ~ Uniform(0,1)` — this is the inverse CDF of the exponential distribution.

**Why it matters:** A passive eavesdropper watching your traffic patterns can deduce when you're active vs idle. Cover traffic injects dummy packets with the same timing pattern as real traffic, making it impossible to distinguish real from fake.

> **Works without backend:** Pure client-side Poisson simulation always runs even if the server is offline.

---

## 14. Implementation — Database Systems Tab

**Navigation:** `Implementation` → `Database Systems`

### EXPLAIN QUERY PLAN

**Button:** `Run Explain`

**What it does:** Runs SQLite's `EXPLAIN QUERY PLAN` on the mailbox lookup query and returns the execution plan.

**How to use:**
1. The mailbox hash field is pre-filled with a sample 64-hex-char SHA-256 hash
2. Click **Run Explain** (or it runs automatically when you open the tab)
3. See the execution plan output

**What to read:**
- `SEARCH messages USING INDEX` → B-Tree index lookup, O(log N)
- `SCAN TABLE messages` → full table scan, O(N) — bad!

**Index Used:** `ix_messages_mailbox_created` — a composite B-Tree index on `(mailbox_hash, created_at)`

**Why it matters:** Without an index, finding all messages for a user requires reading every row. With the B-Tree index, the database jumps directly to the right rows in O(log N) time — critical for performance at scale.

### WAL Engine Info Panel

Shows the SQLite configuration used:
- **WAL mode:** Writers don't block readers — multiple browser sessions can read while a new message is being written
- **PRAGMA synchronous=NORMAL:** Skips full disk sync per write for ~3x throughput vs FULL mode

---

## 15. Implementation — Relational Schema Audit Tab

**Navigation:** `Implementation` → `Relational Schema`

### What it shows

A table of every column in the `messages` table with:
- Column name and data type
- Index type (B-Tree composite, PRIMARY KEY, None)
- **Privacy property** — what each column reveals (or hides) about the user

### Key privacy properties

| Column | What the server knows |
|--------|----------------------|
| `mailbox_hash` | A blind SHA-256 token — cannot be linked to a username without the client's public key |
| `ciphertext` | An AES-256-GCM blob — meaningless without the client's HKDF-derived key |
| `nonce` | The 96-bit IV — public, non-secret, required for decryption |
| `created_at` | Timestamp — reveals when, not what or who |

**Security guarantee stated at the bottom:** A full SQL dump of the database yields zero actionable intelligence.

---

## 16. Implementation — Steganalysis Lab Tab

**Navigation:** `Implementation` → `Steganalysis Lab`

### What it does

Implements the **Westfeld & Pfitzmann Chi-Square Pairs of Values (PoV) attack** — the academic standard for detecting LSB steganography.

**The attack:** Sequential LSB embedding makes even and odd pixel values occur with equal frequency. The PoV test measures this statistical anomaly with a chi-square test.

### How to use

1. Click the **upload zone** and select any PNG image
2. The image dimensions and RGB capacity are shown
3. Click **Run Chi-Square PoV Detection**
4. Results appear:
   - **Detection Verdict:** Clean (PRNG-resistant) or Detected (sequential LSB)
   - **Probability curve:** How detection probability evolves as more pixels are sampled
   - **Final Chi² stat, p-value, and threshold**

### Expected results

| Image type | Expected result |
|------------|----------------|
| Normal photo (no steganography) | Clean, probability < 5% |
| Image with sequential LSB stego (e.g. from other tools) | Detected, probability > 65% |
| Image produced by PhantomE2EE (PRNG-scattered) | Clean — PRNG scatter defeats the PoV test |

---

## 17. What the Server Stores (Zero-Knowledge Proof)

The server stores **only**:
- High-entropy AES-256-GCM ciphertext blobs
- 96-bit nonces (IVs)
- ECDSA signatures (proves origin, not content)
- Blinded mailbox hashes (SHA-256 — cannot be reverse-mapped)
- Timestamps

**The server NEVER stores:**
- Plaintext messages
- Private keys (they never leave your browser)
- IP addresses or session identifiers
- User passwords (there are none — keys are the identity)

---

## 18. Placement / Interview Talking Points

| CS Domain | Feature | Concept |
|-----------|---------|---------|
| **Applied Cryptography** | ECDH key exchange | Diffie-Hellman on elliptic curves; shared secret never transmitted |
| **Applied Cryptography** | AES-256-GCM | Authenticated encryption with associated data (AEAD); prevents tampering |
| **Applied Cryptography** | ECDSA-SHA256 | Digital signature; proves sender identity and message integrity |
| **Applied Cryptography** | HKDF-SHA256 | RFC 5869 key derivation; derives multiple subkeys from one secret |
| **Applied Cryptography** | Dual-vault deniable encryption | Coercion-resistant cryptography; plausible deniability |
| **Applied Cryptography** | Shannon entropy | H(X) = -Σ p(x)log₂p(x); measures information randomness |
| **Computer Networks** | WebRTC DataChannel | P2P data channel using ICE/STUN/TURN; NAT traversal |
| **Computer Networks** | WebSocket relay | Full-duplex TCP-based real-time channel; server as signaling relay |
| **Computer Networks** | MTU / framing | 1500-byte Ethernet MTU; 1420-byte payload after TCP/IP headers |
| **Computer Networks** | Poisson cover traffic | Exponential inter-arrival: Δt = -ln(U)/λ; defeats timing analysis |
| **Computer Networks** | RTT / jitter | Latency measurement; σ-jitter from rolling history |
| **DBMS** | B-Tree composite index | (mailbox_hash, created_at): O(log N) seeks vs O(N) scans |
| **DBMS** | SQLite WAL mode | Write-ahead logging; non-blocking concurrent reads during writes |
| **DBMS** | EXPLAIN QUERY PLAN | Execution plan analysis; confirms index is used |
| **DBMS** | Zero-knowledge schema | No plaintext in any column; cryptographic shredding on burn |
| **Full Stack** | FastAPI + SQLAlchemy | Async Python backend; ORM with migration support |
| **Full Stack** | React 18 + Vite | Component-based UI; HMR, code-splitting, Web Workers |
| **Full Stack** | Web Crypto API | Native browser cryptography; hardware-backed key storage |
| **Steganography** | LSB embedding | Modifies bit-0 of RGB channels; PSNR ≥ 50 dB = imperceptible |
| **Steganography** | PRNG-scattered LSBs | Seeded from recipient's public key; defeats sequential LSB detectors |
| **Steganography** | Chi-Square PoV test | Westfeld & Pfitzmann attack; PoV histogram statistical test |
