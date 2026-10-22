# Security

## Threat model

The add-on is designed for collaborating with people you trust, over networks you
control or tunnel. It is **not** a confidentiality or strong-identity system.

- **No encryption by default.** ENet/UDP and the rendezvous HTTP are plaintext.
  Use WireGuard, SSH, or a TLS-terminated reverse proxy if traffic must be
  confidential.
- Invitation codes are **temporary credentials** (default TTL 600 seconds), not
  identities. Anyone with a valid room code and token can join unless the host
  has enabled approval or the relay has a password.
- The relay password is a shared server gate, not per-user authentication. It is
  sent over plaintext ENet/UDP on registration.

## Protections

- **Host approval (opt-in).** New participants can be held in `JOIN_PENDING`
  until the host approves or denies them. Enable it on untrusted networks.
- **Session tokens.** Relay and direct sessions can require the token embedded in
  the invitation. The relay enforces the room token at registration.
- **Relay password.** Setting `GODOT_COLLAB_RELAY_PASSWORD` requires a matching
  password before a room can be created or joined. The relay compares SHA-256
  hashes in constant time, avoids logging the secret, and rejects before any room
  or mirror state is created. The password is not embedded in invitation codes,
  not written to `EditorSettings`, and not stored by the rendezvous service.
- **Bounded input.** Message types and sizes, scene-operation rates, transfer
  sizes, recursion depth and container element counts are capped. The wire
  decoder rejects malformed, oversized or wrongly shaped packets.
- **No object serialization on the wire.** `var_to_bytes(payload, true)` and
  `bytes_to_var(..., true)` are never used, so peers cannot send serialized
  `Object`s or scripts.
- **Path safety.** `CollabPathGuard` rejects absolute paths, traversal and
  symlink escapes before any filesystem operation. Transferred files are written
  to disk, never executed or imported.
- **Inline resource limits.** Embedded resources are capped (64 KiB); inline
  payloads carrying scripts or packed scenes are refused.
- **Rendezvous hardening.** The lookup service validates input, rate-limits
  failed lookups, stores entries in memory only, and never carries session
  traffic.
- **Clean disable.** Disabling the plugin tears down peers, timers, callbacks and
  UPnP mappings.

## Relay password details

- Environment variable: `GODOT_COLLAB_RELAY_PASSWORD` on the relay process.
- Entered in the dock's secret field on the host and every client; held in memory
  for the editor session and never persisted.
- Checked at `REGISTER`; wrong/missing values receive an explicit relay error and
  are disconnected shortly after the error is flushed.
- Changing the password requires restarting the relay. Existing rooms persist
  until they close.
- Protected relays use relay protocol v2; older peers cannot register.

## Recommended safe configuration

- Keep **require invite token** and **approve joins** enabled.
- Put a password on any relay reachable from the public internet.
- Share invitation codes and relay passwords out of band, and rotate the relay
  password if it leaks.
- Prefer LAN or a trusted network for testing; run the relay and rendezvous behind
  a VPN or TLS reverse proxy for wider use.
- Set conservative per-file/total transfer limits and a dedicated download
  directory.
- Only approve participants you expect.

See [docs/SECURITY.md](https://github.com/F1dg3tXD/godot-collab/blob/main/docs/SECURITY.md)
for the full threat model.
