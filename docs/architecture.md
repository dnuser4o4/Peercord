# High-Level Architecture

## Identity & Trust
- Ed25519 long-term keypairs for signing
- X25519 + ChaCha20-Poly1305 for session encryption
- Optional future: Double-Ratchet or MLS

## Transport
- Default: QUIC (NAT-friendly)
- Optional: WebRTC, TCP fallback

## Peer Discovery
- Bootstrap via static peer list
- Later: DHT (Kademlia) for scalable discovery
- STUN/TURN for NAT traversal; relays for unreachable peers

## Message Layer
- Framing via protobuf/MessagePack
- Message types: HELLO, AUTH, MSG, ACK, TYPING, PRESENCE, INVITE, FILE, SYNC
- IDs via ULID, messages signed per sender key

## Storage
- Default: ephemeral (memory)
- Optional: SQLite for nodes or preserve mode
- Per-conversation flags: ephemeral, local_only, replicated(n), history_length, retention_days

## End-to-End Encryption
- 1:1: X3DH-like handshake, per-session ratchet later
- Groups: sender keys initially → MLS later

## Authorization
- Owner → admins → members hierarchy
- All control messages signed; servers verify without decrypting

See [MVP](mvp.md) for first implementation.
