# Modes of Operation

## A. Anonymous / Quick Chat
- Temporary keypair on launch
- Direct P2P messaging (IP-based)
- Messages only stored in memory

## B. Persistent Client (Local-only)
- Permanent keypair stored locally
- Messages stored locally
- P2P messaging between single devices

## C. Node-backed Multi-Client
- Node holds permanent keypair, signs messages, handles networking
- Multiple clients connect via local auth
- Node connects to other nodes via online auth

See [Authentication](auth.md) and [Flow Summary](flow.md) for details.
