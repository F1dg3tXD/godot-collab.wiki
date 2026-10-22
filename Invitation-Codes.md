# Invitation Codes

An invitation is a temporary credential that tells a client where the session is
and which token to present. Codes are generated on the host, copied with
**Copy Code**, and consumed with **Paste & Join** (or by pasting into the dock's
code field and pressing **Join**).

## Code kinds

| Form | Kind | Carries |
| --- | --- | --- |
| `gc1.…` | Direct | Host, UDP port, session token, project id, workspace mode |
| `gc2.…` | Relay | Relay host/port, room, session token, project id, mode, rendezvous URL |
| `AB12CD` | Short code | Six characters resolved by the rendezvous service |
| `host:port` | Address | A bare endpoint (no token, default mode) |

`gc1` and `gc2` payloads are base64url-encoded JSON with a protocol version
field. A code whose version does not match the running add-on is rejected as
`invitation protocol version mismatch`, so every participant should run the same
release.

## Long codes

A **direct** `gc1.…` code works offline on a LAN or loopback. Over the internet
it requires the host's UDP port to be reachable (port forwarding or UPnP).

A **relay** `gc2.…` code contains everything needed to reach the routed session,
including the relay endpoint and room. Because it also embeds the rendezvous URL,
pasting it configures the client's relay address, relay port and rendezvous URL
automatically; six-character short codes from that same server then work with no
manual setup.

## Short codes

Short codes are six characters from an alphabet that omits look-alikes
(`I`, `O`, `0`, `1`). The host registers the code with the rendezvous service and
the client looks it up:

1. The lookup returns either a direct endpoint or a relay room (plus token,
   project id, mode and, for relay entries, the rendezvous URL).
2. The client then connects exactly as it would from a long code.

Properties:

- Codes expire after **600 seconds** (`INVITE_TTL_SECONDS`) and the host
  refreshes its registration every 120 seconds while the session is open.
- The rendezvous is a lookup service only. It does not relay session traffic,
  does not authenticate hosts, and stores entries in memory.
- The client must know the rendezvous URL. Paste a long `gc2.…` code once, or set
  `godot_collab/network/rendezvous_url` in Editor Settings. With relay mode the
  host derives `http://<relay-host>:9080` when no URL is configured.
- Failed lookups are rate-limited; see [[Troubleshooting]] if a code stops
  resolving.

## What is *not* in the code

- **The relay password.** Protected relays expect it in the dock's secret field
  on the host and every client. Share it separately; see
  the password section of [[Connectivity and Relay]].
- **Your project files.** Invitations only describe how to reach the session.
- **Encryption.** Codes and traffic are plaintext; an invitation should be
  treated like a temporary password.

## Safety

- Anyone with a valid code *and* its token can attempt to join. Keep **Require
  invite token** on, and enable **Require host approval** on untrusted networks.
- Do not post invitation codes publicly. If a code leaks, end the session (the
  room and token stop being useful) and share a new one.
- Codes from different add-on versions are not interchangeable; update both
  sides instead of trying to work around a version error.

See [[Connectivity and Relay]] for deployment and
[[Hosting a Relay]] for hosting.
