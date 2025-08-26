# Identity & Key Management

| Mode | Key | Storage | Purpose |
|------|-----|--------|---------|
| Anonymous / Ephemeral | Temporary keypair | Client memory | Quick throwaway chats |
| Persistent / Main Identity | Permanent keypair | Client local storage or Node | Multi-client sync, offline messages |
| Node | Holds main identity key | Node storage | Signs messages, handles networking, optional offline storage |

- All messages are signed to verify identity.
- Nodes are optional but required for multi-client/offline support.
- Clients never hold main identity key unless local-only mode.

See [Modes of Operation](modes.md) for how keys are used in different modes.
