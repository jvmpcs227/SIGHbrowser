# SIGH Browser

**SIGH** is a local-first, privacy-hardened desktop browser built with a native Rust/WGPU interface shell and an isolated C++ Chromium Content engine—with zero background telemetry, zero cloud accounts, and hardware-backed local encryption.

## Platform Rollout Roadmap
1. **Windows (Alpha First)** — Active development & security auditing
2. **Linux** — In development
3. **macOS** — Planned

## Core Architecture & Privacy Guarantees
- **Zero-Telemetry Cold Boot:** All Chromium background services, update pings, and Google endpoints are stripped and blocked at the network layer.
- **Post-Quantum Transport & WebRTC Hardening:** Enforces TLS 1.3 with `X25519MLKEM768` hybrid key exchange and disables non-proxied WebRTC UDP (`disable_non_proxied_udp`) to prevent local IP leaks.
- **True Private Windows:** Launches a separate OS process backed by an isolated temporary profile directory that is erased when the window closes.
- **Local-Only Encrypted Vault & Multi-Session Notepad:** Credentials and notes are sealed on disk using Windows DPAPI and ChaCha20-Poly1305—never synced to external servers.

## Releases & Security Disclosures
- **Binaries & Checksums:** Signed Windows builds and `SHA-256` verification hashes will be published under [Releases](https://github.com/jvmpcs227/sigh-browser/releases).
- **Source Code:** Core engine source remains private during closed alpha and will open after pre-release security audits complete.
