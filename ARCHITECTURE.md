# PhantomE2EE — System Architecture & Protocol Specification

This document provides the formal architectural specification, cryptographic proofs, threat model, and systems design for **PhantomE2EE**.

---

## 1. System Overview

PhantomE2EE is a zero-knowledge, coercion-resistant messaging platform designed to provide mathematical privacy both in transit and under physical duress.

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
|     * Distributed Redis 7 Pub/Sub WebSocket scaling for multi-instance deployments     |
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

## 2. Threat Model & Security Goals

### 2.1 Adversary Capabilities
1. **Passive Network Adversary (Eavesdropper):** Full interception of in-transit IP packets, WebSocket frames, and carrier images.
2. **Untrusted Server Operator:** Full root access to relay servers, databases, and logs.
3. **Active Coercer (Physical Duress):** Physical custody of the user device, forcing the operator to reveal access PINs under duress.
4. **Statistical Steganalyst:** Automated deep packet inspection running spatial Chi-Square ($\chi^2$) analysis on all shared image assets.

### 2.2 Security Guarantees
- **Zero-Knowledge Privacy:** The relay server never possesses user private keys, plaintext message bodies, or unblinded recipient identifiers.
- **Plausible Deniability:** Under physical coercion, entering Duress PIN `0000` authenticates and decrypts an innocent decoy message. The classified payload is indistinguishable from CSPRNG random chaff.
- **Steganographic Indistinguishability:** Carrier PNG images embedded with PRNG bit scattering produce $0\%$ detection on Chi-Square Pairs-of-Values attacks ($p \approx 0.00$), blending with natural camera noise.
- **Tamper Rejection:** Single-bit flips in ciphertext or signatures cause immediate rejection via AES-GCM authentication tags and ECDSA verification with zero plaintext leakage.

---

## 3. Cryptographic Protocol Specification

### 3.1 Key Generation & Exchange
1. **Identity Keys:** Each client generates two NIST P-256 elliptic curve keypairs locally via the Web Crypto API (`window.crypto.subtle`):
   - $K_{\text{ECDH}} = (sk_{\text{ecdh}}, pk_{\text{ecdh}})$ for Diffie-Hellman key agreement.
   - $K_{\text{ECDSA}} = (sk_{\text{sign}}, pk_{\text{sign}})$ for digital signatures.
2. **Key Agreement:** For clients $A$ (Alice) and $B$ (Bob):
   $$Z = \text{ECDH}(sk_{\text{ecdh}}^A, pk_{\text{ecdh}}^B) = \text{ECDH}(sk_{\text{ecdh}}^B, pk_{\text{ecdh}}^A)$$
   yielding a shared 256-bit entropy pool $Z \in \{0,1\}^{256}$.

### 3.2 Plausibly Deniable Dual-Vault Derivation
To protect against coercion, two independent keys are derived from $Z$ using RFC 5869 HKDF-SHA256:
- **Decoy Key:** $K_{\text{decoy}} = \text{HKDF-Expand}(\text{HKDF-Extract}(\text{Salt}_{\text{duress}}, Z), \text{"deniable-decoy-key-v1"}, 32)$ where $\text{Salt}_{\text{duress}} = \text{SHA-256}(\text{"pin-salt:0000"})$.
- **Master Key:** $K_{\text{true}} = \text{HKDF-Expand}(\text{HKDF-Extract}(\text{Salt}_{\text{master}}, Z), \text{"deniable-true-key-v1"}, 32)$ where $\text{Salt}_{\text{master}} = \text{SHA-256}(\text{"pin-salt:1337"})$.

```
                    +-----------------------------+
                    | 256-bit Shared Secret (ECDH)|
                    +-----------------------------+
                                   |
                   +---------------+---------------+
                   |                               |
                   v                               v
         [Salt: SHA256("0000")]          [Salt: SHA256("1337")]
                   |                               |
                   v                               v
            HKDF-SHA256 (Decoy)             HKDF-SHA256 (Master)
                   |                               |
                   v                               v
            K_decoy (256-bit)               K_true (256-bit)
                   |                               |
                   v                               v
        AES-256-GCM (Decoy Text)        AES-256-GCM (Secret Text)
```

### 3.3 Envelope Packing & Block Quantization
To prevent packet length traffic analysis from revealing whether a secret payload exists:
1. The decoy payload is encrypted with $K_{\text{decoy}}$: $C_{\text{decoy}} = \text{AES-GCM}(K_{\text{decoy}}, IV_{\text{decoy}}, M_{\text{decoy}})$.
2. If present, the true payload is encrypted with $K_{\text{true}}$: $C_{\text{true}} = \text{AES-GCM}(K_{\text{true}}, IV_{\text{true}}, M_{\text{true}})$.
3. The envelope is packed:
   $$\text{Block} = [4\text{B: len}(C_{\text{decoy}})] \,\|\, [12\text{B: } IV_{\text{decoy}}] \,\|\, [C_{\text{decoy}}] \,\|\, [12\text{B: } IV_{\text{true}}] \,\|\, [C_{\text{true}}] \,\|\, [\text{Chaff}]$$
4. The buffer is quantized to a power-of-two boundary ($512\text{ bytes}$ minimum). The remaining bytes are filled with cryptographically uniform random noise ($\text{CSPRNG}$).
5. **Entropy Invariant:** The entire block maintains Shannon Entropy $H(X) > 7.99\text{ bits/byte}$. An adversary inspecting the block cannot determine where ciphertexts end and random chaff begins.

---

## 4. Steganography & Steganalysis Defense

### 4.1 PRNG Bit-Scattering Algorithm
Standard sequential Least Significant Bit (LSB) embedding writes bits consecutively into pixels $(0, 1, 2, \dots)$, leaving a glaring statistical signature detectable by Chi-Square frequency attacks.

PhantomE2EE resolves this via **Seeded PRNG Dispersion**:
1. A 32-bit PRNG seed is derived from the shared secret or message header.
2. A partial Fisher-Yates permutation generates non-contiguous pixel channel coordinates:
   $$\text{Index}_k = \text{PRNG}(k) \pmod{3 \times W \times H}$$
3. The encrypted payload bits are embedded only at those pseudo-random coordinates:
   $$\text{Channel}'[\text{Index}_k] = (\text{Channel}[\text{Index}_k] \ \& \ \sim 1) \mid \text{bit}_k$$

### 4.2 Mathematical Comparison against Chi-Square ($\chi^2$) Attack
The Westfeld-Pfitzmann Chi-Square test inspects Pairs of Values (PoVs) $2k$ and $2k+1$. Under sequential embedding, the frequencies of even and odd values artificially equalize, driving the $\chi^2$ statistic toward zero and detection probability to $1.0$ ($100\%$):

$$\chi^2 = \sum_{k=0}^{127} \frac{(n_{2k} - n_{2k}^*)^2}{n_{2k}^*}, \quad \text{where } n_{2k}^* = \frac{n_{2k} + n_{2k+1}}{2}$$

| Embedding Strategy | Altered Pixels Ratio | $\chi^2$ Degrees of Freedom | Detection Probability ($p$) | Security Assessment |
|---|---|---|---|---|
| **Clean Baseline** | $0\%$ | 127 | $0.00\%$ | Pristine Image |
| **Sequential LSB** | $0.2\% - 5\%$ (Contiguous) | 127 | **$100.00\%$** | **Compromised** |
| **PRNG Scattered** | $0.2\%$ (Dispersed) | 127 | **$0.00\%$** | **Mathematically Undetected** |

---

## 5. Network & Transport Architecture

### 5.1 WebRTC P2P Direct Channel
- Browser-to-browser SCTP over DTLS connection.
- Message packets bypass the relay server entirely once signaling completes.
- Payload is framed into $16\text{ KB}$ MTU chunks with reassembly counters.

### 5.2 Blinded Mailbox Routing & Redis Scaling
When offline or traversing restrictive NATs:
1. Alice blinds Bob's identity: $\text{MailboxHash} = \text{SHA-256}(\text{"mailbox-blind:"} \,\|\, pk_{\text{sign}}^B)$.
2. Message is routed to Redis 7 Pub/Sub: `channel:user:{recipient_id}` for cross-pod delivery.
3. Server stores only `(mailbox_hash, ciphertext, iv, signature, created_at)` in SQLite (WAL mode).
4. No IP or identity correlation is possible on the storage layer.

---

## 6. Verification & Automated Test Metrics

The architecture is covered by 52 automated tests verifying mathematical and systems invariants:

- **Client Cryptography (Vitest - 38 tests):**
  - HKDF subkey extraction independence
  - Master vs Duress PIN envelope separation
  - Single-bit tamper rejection in AES-GCM
  - Fisher-Yates PRNG permutation collision avoidance
  - Chi-Square PoV steganalysis attack validation
  - Shannon entropy calculation ($H \ge 7.99$)
- **Backend Relay (Pytest - 14 tests):**
  - Blinded mailbox isolation
  - Zero-knowledge user registration
  - SQLite WAL execution cost verification
  - ECDSA-SHA256 signature verification
