# TCXL — Serverless P2P Real-Time Communication Protocol

**TCXL** is an ultra-lightweight, zero-dependency, end-to-end encrypted Peer-to-Peer (P2P) real-time communication protocol and native Android (Kotlin) SDK. Built as a modern, minimal alternative to heavy C++-based stacks like WebRTC, TCXL delivers global peer discovery, reliable messaging, chunked file transfers, hardware-adaptive voice/video calling, and seamless connection migration over a single UDP socket.

> **Status:** Active Development & Stress Testing (Internal Pre-Release)  
> **Creator & Architect:** Md. Abdul Ahad Sarker — [@ONEFREM-org](https://github.com/ONEFREM-org)

---

## Core Highlights & Verified Capabilities

### 1. Ultra-Lightweight Zero-Dependency Core
* **Pure Kotlin Engine (`org.tcxl.core`):** Zero third-party libraries and zero heavy native `.so` binaries.
* **Minimal Footprint:** Core engine adds **< 120 KB** to an Android APK (compared to ~15–40+ MB added by standard WebRTC native libraries).
* **Compact Binary Framing:** Uses a **26-byte binary header** (`TCXL` magic bytes, version, packet type, flags, channel ID, `senderTag`, sequence, timestamp, payload length) instead of multi-kilobyte text SDP exchanges.

### 2. Zero-Server Global Discovery & 1-Line Connect API
* **Global Kademlia DHT (`TcxlDht`):** Pure Kotlin Bencode + BEP-5 DHT client (`get_peers`, `announce_peer` with `implied_port=1`, iterative XOR-distance lookup). Tested connecting to **1,980+ live global DHT nodes** with zero owned central servers.
* **Local Auto-Discovery (`TcxlDiscovery`):** Devices on the same Wi-Fi or hotspot discover each other automatically via UDP broadcast (`HELLO`) with zero configuration.
* **1-Line Unified Developer API:** Developers only need to call `engine.connect(peerId)` (or pass a compact ~50-char `tcxl://` link). TCXL automatically orchestrates LAN discovery → Global DHT lookup → Hole Punching → Blind Relay fallback.

### 3. NAT Traversal, Simultaneous Hole Punching & Blind Relay
* **Pure Kotlin RFC 5389 STUN (`TcxlNat`):** Probes public endpoints directly from the active UDP socket to determine external `IP:Port` and classify NAT behavior (`Cone NAT` vs. `Symmetric NAT`).
* **Relay-Assisted Simultaneous Hole Punching (`PUNCH_ME`):** Coordinates simultaneous bi-directional UDP hole punching through a rendezvous peer so both NAT firewalls open at the exact same millisecond.
* **Peer-Assisted Encrypted Blind Relay (`RELAY`):** When strict firewalls, Symmetric NAT, or restrictive VPNs block direct UDP Hole Punching, TCXL routes packets through any reachable peer node. Relay nodes only read the 4-byte routing tag and cannot decrypt any E2E user traffic.

### 4. Seamless Connection Migration (Wi-Fi ↔ Mobile Data)
* TCXL embeds a 4-byte `senderTag` in packet headers.
* If a peer switches networks or its NAT port changes mid-call or mid-transfer, the receiving node cryptographically verifies the `AES-256-GCM` tag and migrates the session to the new `IP:Port` **with zero call drops and zero re-handshaking**.

### 5. Cryptographic Identity & End-to-End Encryption
* **Permanent Peer ID:** Each device generates and persists an **ECDH (`secp256r1`)** keypair; its `Peer ID` is cryptographically derived from the `SHA-256` hash of its public key.
* **AES-256-GCM Security:** Every message, call signal, file chunk, and audio/video frame is encrypted end-to-end using `AES-256-GCM` (12-byte random IV + 128-bit authentication tag) via a lightweight **91-byte handshake**.

### 6. Low-Bandwidth Adaptive Voice & Hardware-Aware Video Calling
* **Voice (`TcxlAudio`):**
  * **16 kHz Wideband `AMR-WB` (`12.65 kbps`)** with **In-Band Piggyback FEC** (`~28 kbps` total), automatically recovering lost 20ms frames under packet loss.
  * Automatic **4:1 IMA-ADPCM** fallback for universal device compatibility.
  * Built-in `AcousticEchoCanceler` (AEC), `NoiseSuppressor` (NS), and bounded real-time jitter queue.
* **Video (`TcxlVideo`):**
  * **Zero-Copy GPU Surface H.264 (`MediaCodec`) Pipeline:** Automatically probes device camera & codec hardware capabilities (supporting up to `1080p FHD`, `4K UHD`, or `8K UHD` depending on device hardware) with UDP large-frame fragmentation and GPU matrix orientation scaling.
  * **6-Tier Dynamic Network-Adaptive Ladder:** Scales automatically between **2G (`38 kbps` @ 8 fps)** → **3G (`120 kbps`)** → **4G (`400 kbps`)** → **HD 720p (`1.2 Mbps`)** → **FHD 1080p (`3 Mbps`)** → **Ultra 4K/8K (`8+ Mbps`)** based on live RTT and packet loss.
  * Measured live 29-second combined Voice + Video call footprint: **~775 KB (~26–27 KB/s)**.

### 7. Reliable Chunked File Transfer (`TcxlTransfer`)
* Splits files and media (tested up to 25 MB) into **1,100-byte MTU-safe chunks** with **Sliding-Window Delivery (12 in-flight chunks)**, out-of-order reassembly, duplicate filtering, and **Smoothed RTT (`SRTT`) Adaptive Timeouts**.
* Verifies complete end-to-end file integrity via **SHA-256** checksum before delivery.

### 8. Built-In Stress & Chaos Testing Suite
* Integrated **Network Chaos Simulator (`TcxlChaosConfig`)** capable of injecting artificial latency (`250ms`), jitter, and packet loss (`10%` UDP drops).
* Verified 100% SHA-256 intact delivery of multi-megabyte media files (`1.13 MB` video) and continuous voice/chat/migration under simulated lossy high-latency and strict-relay conditions.

---

## Protocol Architecture Overview

    +---------------------------------------------------------+
    |                 Application Layer (UI)                  |
    +---------------------------------------------------------+
                              |
    +---------------------------------------------------------+
    |             TcxlEngine (Unified P2P SDK)                |
    |  - 1-Line connect(peerId)  - Connection Migration       |
    |  - Adaptive RTT (SRTT)     - Blind Relay & PUNCH_ME     |
    +------+---------------+---------------+------------------+
           |               |               |
    +------v-----+   +-----v-------+   +---v------------------+
    | TcxlAudio  |   | TcxlVideo   |   | TcxlTransfer         |
    | AMR-WB+FEC |   | H.264 Surf  |   | 1100B Sliding Window |
    | ~28 kbps   |   | 2G <-> 4K/8K|   | SHA-256 Integrity    |
    +------+-----+   +-----+-------+   +---+------------------+
           |               |               |
    +------v---------------v---------------v------------------+
    |   TcxlCrypto (ECDH P-256 + SHA-256 ID + AES-256-GCM)    |
    +-------------------------+-------------------------------+
                              |
    +-------------------------v-------------------------------+
    |      TcxlPacket (26-Byte Binary Header Framing)         |
    +-------------------------+-------------------------------+
                              |
    +-------------------------v-------------------------------+
    | TcxlTransport (UDP + Chaos Sim) | TcxlDht (Global BEP5) |
    | TcxlNat (RFC 5389 STUN + Punch) | TcxlDiscovery (LAN)   |
    +---------------------------------------------------------+

---

## TCXL vs. WebRTC (Current Comparison)

| Feature | WebRTC | TCXL |
| :--- | :--- | :--- |
| **Core Footprint** | ~15–40+ MB (Native C++ `.so`) | **< 120 KB (Pure Kotlin)** |
| **Peer Discovery** | Requires custom Signaling Server | **Built-in Global DHT + LAN Broadcast** |
| **Handshaking** | Multi-KB Text SDP + ICE | **26B Header + 91B Key (`connect(peerId)`)** |
| **Wi-Fi ↔ 4G Switch** | Drops / Requires ICE Restart | **Seamless Connection Migration** |
| **File Chunking + SHA-256** | Manual implementation required | **Built-in Sliding Window + SHA-256** |
| **Audio / Video Codecs** | Opus + VP8/H.264 | **AMR-WB + FEC (~28kbps) & 2G–8K Adaptive H.264** |
| **Strict NAT Relay** | Dedicated TURN Server | **Peer-Assisted Blind Relay + Simultaneous Punch** |

---

## Minimal Developer Integration (Preview)

    val tcxl = TcxlEngine(context = applicationContext, listener = myListener)
    tcxl.start()

    // Connect locally or worldwide using just a 12-character Peer ID:
    tcxl.connect("3AD20E56D250")
    tcxl.sendMessage(peerId, "Hello from TCXL!")

---

## Roadmap
- [x] 26-Byte Binary Protocol & Raw UDP Transport
- [x] Permanent Cryptographic Identity & AES-256-GCM Encryption
- [x] Zero-Server Local Auto-Discovery & RFC 5389 STUN Hole Punching
- [x] Global BEP-5 Kademlia DHT & 1-Line `connect(peerId)` API
- [x] Relay-Assisted Simultaneous Hole Punching & Blind Relay Fallback
- [x] AMR-WB + FEC Audio (~28 kbps) & Hardware-Aware 2G–8K H.264 Video
- [x] Sliding-Window Chunked File Transfer with SHA-256 Verification
- [x] Seamless Connection Migration & Built-in Chaos Stress Lab
- [ ] Multi-Device Cross-Region Field Stress Testing
- [ ] Public Open-Source SDK Release (JitPack / Maven)

---

**Author:** Md. Abdul Ahad Sarker  
**GitHub:** [ONEFREM-org](https://github.com/ONEFREM-org)
