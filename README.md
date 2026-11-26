# TCXL — Serverless P2P Real-Time Communication Protocol

**TCXL** is an ultra-lightweight, zero-dependency, end-to-end encrypted Peer-to-Peer (P2P) real-time communication protocol and native Android (Kotlin) SDK. Built as a modern, minimal alternative to heavy C++-based stacks like WebRTC, TCXL delivers reliable messaging, chunked file transfers, adaptive voice/video calling, and seamless connection migration over a single UDP socket.

> **Status:** Active Development & Stress Testing (Internal Pre-Release)  
> **Creator & Architect:** Md. Abdul Ahad Sarker (মোঃ আব্দুল আহাদ সরকার) — [@ONEFREM-org](https://github.com/ONEFREM-org)

---

## Core Highlights & Capabilities

### 1. Ultra-Lightweight Zero-Dependency Core
* **Pure Kotlin Engine (`org.tcxl.core`):** Zero third-party libraries and zero heavy native `.so` binaries.
* **Minimal Footprint:** Core engine adds **< 120 KB** to an Android APK (compared to ~15–40+ MB added by standard WebRTC native libraries).
* **Compact Binary Framing:** Uses a **26-byte binary header** (`TCXL` magic bytes, version, packet type, flags, channel ID, `senderTag`, sequence, timestamp, payload length) instead of multi-kilobyte text SDP exchanges.

### 2. Cryptographic Identity & End-to-End Encryption
* **Permanent Peer ID:** Each device generates and persists an **ECDH (`secp256r1`)** keypair; its `Peer ID` is cryptographically derived from the `SHA-256` hash of its public key.
* **AES-256-GCM Security:** Every message, call signal, file chunk, and audio/video frame is encrypted end-to-end using `AES-256-GCM` (12-byte random IV + 128-bit authentication tag).
* **91-Byte Handshake:** Full mutual key exchange happens in a single lightweight `HANDSHAKE` / `HANDSHAKE_ACK` round trip without a central signaling server.

### 3. Zero-Server Discovery & Internet NAT Traversal
* **Local Auto-Discovery (`TcxlDiscovery`):** Devices on the same Wi-Fi or hotspot discover each other automatically via UDP broadcast (`HELLO`) with zero configuration.
* **Pure Kotlin RFC 5389 STUN (`TcxlNat`):** Probes public endpoints directly from the active UDP socket to determine external `IP:Port` and classify NAT behavior (`Cone NAT` vs. `Symmetric NAT`).
* **Compact Invite URI & Hole Punching:** Generates a ~50–60 character `tcxl://` invite token and performs simultaneous UDP Hole Punching (`PUNCH`) across both public and local endpoints.

### 4. Seamless Connection Migration (Wi-Fi ↔ Mobile Data)
* Unlike legacy sessions bound strictly to IP/port pairs, TCXL embeds a 4-byte `senderTag` in packet headers.
* If a peer switches networks or its NAT port changes mid-call or mid-transfer, the receiving node cryptographically verifies the `AES-256-GCM` tag and migrates the session to the new `IP:Port` **with zero call drops and zero re-handshaking**.

### 5. Peer-Assisted Encrypted Blind Relay
* When strict firewalls, Symmetric NAT, or restrictive VPNs block direct UDP Hole Punching, TCXL can fall back to routing traffic through any reachable volunteer/peer node (`RELAY` envelope).
* Relay nodes only read the 4-byte routing tag and forward packets blindly—they cannot decrypt any user data.

### 6. Low-Bandwidth Adaptive Voice & Video Calling
* **Voice (`TcxlAudio`):**
  * **16 kHz Wideband `AMR-WB` (`12.65 kbps`)** with **In-Band Piggyback FEC** (`~28 kbps` total), recovering lost 20ms frames automatically under packet loss.
  * Automatic **4:1 IMA-ADPCM** fallback for universal device compatibility.
  * Built-in `AcousticEchoCanceler` (AEC), `NoiseSuppressor` (NS), and bounded real-time jitter queue.
* **Video (`TcxlVideo`):**
  * Hardware **`MediaCodec` H.264 (AVC)** encoding & GPU surface decoding (`240x320`, periodic keyframes for fast recovery) with automatic JPEG fallback.
  * **Dynamic Network-Adaptive Bitrate & FPS:** Automatically scales between:
    * **4G / Wi-Fi:** `180 kbps` @ ~13 fps
    * **3G / Moderate:** `85 kbps` @ ~9 fps
    * **2G / High Loss:** `38 kbps` @ ~6 fps
  * Combined live Audio + Video call footprint measured at **~26–27 KB/s** (`~775 KB` over 29 seconds).

### 7. Reliable Chunked File Transfer (`TcxlTransfer`)
* Splits files and media (tested up to 25 MB) into **1,100-byte MTU-safe chunks**.
* **Sliding-Window Delivery (12 in-flight chunks)** with out-of-order reassembly, duplicate filtering, and **Smoothed RTT (`SRTT`) Adaptive Timeouts**.
* Verifies complete end-to-end file integrity via **SHA-256** checksum before delivery.

### 8. Built-In Stress & Chaos Testing Suite
* Integrated **Network Chaos Simulator (`TcxlChaosConfig`)** capable of injecting artificial latency (e.g., `250ms` cross-continent delay), jitter, and packet loss (e.g., `10%` UDP drops).
* Verified 100% SHA-256 intact delivery of multi-megabyte media files (`1.13 MB` video) and continuous voice/chat operation under simulated high-latency lossy conditions and live port-switch migrations.

---

## Protocol Architecture Overview

    +---------------------------------------------------------+
    |                 Application Layer (UI)                  |
    +---------------------------------------------------------+
                              |
    +---------------------------------------------------------+
    |             TcxlEngine (Unified P2P SDK)                |
    |  - Session & Peer State    - Connection Migration       |
    |  - Adaptive RTT (SRTT)     - Blind Relay Routing        |
    +---------+---------------+---------------+---------------+
              |               |               |
    +---------v---+   +-------v-----+   +-----v---------------+
    | TcxlAudio   |   | TcxlVideo   |   | TcxlTransfer        |
    | AMR-WB+FEC  |   | H.264 Codec |   | 1100B Sliding Win   |
    | ADPCM       |   | 2G/3G/4G    |   | SHA-256 Integrity   |
    +---------+---+   +-------+-----+   +-----+---------------+
              |               |               |
    +---------v---------------v---------------v---------------+
    |   TcxlCrypto (ECDH P-256 + SHA-256 ID + AES-256-GCM)    |
    +-------------------------+-------------------------------+
                              |
    +-------------------------v-------------------------------+
    |      TcxlPacket (26-Byte Binary Header Framing)         |
    +-------------------------+-------------------------------+
                              |
    +-------------------------v-------------------------------+
    |  TcxlTransport (UDP Socket + Chaos Sim) | TcxlDiscovery |
    |  TcxlNat (RFC 5389 STUN + Hole Punch)   | LAN Broadcast |
    +---------------------------------------------------------+

---

## TCXL vs. WebRTC (Summary)

| Feature | WebRTC | TCXL |
| :--- | :--- | :--- |
| **Core Footprint** | ~15–40+ MB (Native C++ `.so`) | **< 120 KB (Pure Kotlin)** |
| **Handshaking** | Multi-KB Text SDP + Signaling Server | **26B Header + 91B Key (`tcxl://`)** |
| **Wi-Fi ↔ 4G Switch** | Drops / Requires ICE Restart | **Seamless Connection Migration** |
| **File Chunking + SHA-256** | Manual implementation required | **Built-in Sliding Window + SHA-256** |
| **Audio / Video Codecs** | Opus + VP8/H.264 | **AMR-WB + FEC (~28kbps) & Adaptive H.264** |
| **Strict NAT Relay** | Dedicated TURN Server | **Peer-Assisted Encrypted Blind Relay** |

---

## Roadmap
- [x] 26-Byte Binary Protocol & Raw UDP Transport
- [x] Permanent Cryptographic Identity & AES-256-GCM Encryption
- [x] Zero-Server Local Auto-Discovery & RFC 5389 STUN Hole Punching
- [x] AMR-WB + FEC Audio & Adaptive 2G/3G/4G H.264 Video Calling
- [x] Sliding-Window Chunked File Transfer with SHA-256 Verification
- [x] Connection Migration & Peer-Assisted Blind Relay
- [ ] Extended Cross-Network & Multi-Device Field Stress Testing
- [ ] Public Open-Source SDK Release

---

**Author:** Md. Abdul Ahad Sarker (মোঃ আব্দুল আহাদ সরকার)  
**GitHub:** [ONEFREM-org](https://github.com/ONEFREM-org)# TCXL
Zero-dependency serverless P2P real-time communication protocol &amp; Android SDK
