# Minimal Viable Product (MVP)

- CLI TUI: add/remove peers, list conversations, open channel, send text
- Transport: QUIC between public IPs
- Crypto: generate/load identity keys, handshake, AEAD encryption
- Discovery: hardcoded peers.toml
- Community Node: SQLite DB with channels, members, messages; optional relay & offline delivery

## Future Enhancements
- Qt UI, responsive design
- Mobile app
- Multi-user rooms & central server
- MLS for group chats
- Voice/video and file transfer

See [Architecture](architecture.md) for technical details.
