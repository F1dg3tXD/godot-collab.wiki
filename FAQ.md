# FAQ

## Does it work without running the game?

Yes. Everything runs inside the Godot editor: scene edits, files, cursors and
saving use editor APIs. Collaborators never have to launch the project.

## Do we need the same project?

Open the same project, or separate checkouts of it. In host-workspace mode the
host is authoritative: joining peers receive the host scene snapshot and file
manifest, and unavoidable differences (for example a different project revision)
are reported as dock warnings. Git presence mode is intended for independent
checkouts.

## Can two people edit the same scene at once?

Yes. Edits are structured operations applied under a host-authoritative,
per-scene revision. When two peers change the same property, the operation the
host accepts later wins and is broadcast. Rejected operations produce a visible
conflict/resync notice instead of being silently dropped.

## Will it overwrite my files?

In **host-workspace** mode, eligible project files are host-authoritative and may
be added, changed or removed to match the host. Scenes you have open are driven
by the operation stream and are not overwritten as raw files. `project.godot`,
`*.import` metadata, `addons/`, unknown extensions and generated directories are
never transferred as files.

In **Git presence** mode, scene sync and project download are disabled and local
files are never overwritten.

## Does it commit to Git?

No. The add-on never runs Git commands. Git presence mode deliberately leaves
commits to normal Git; host-workspace mode writes files but does not stage or
commit them.

## Is traffic encrypted?

No. ENet/UDP and the rendezvous HTTP are plaintext by default. A relay password
is an access gate, not encryption. Use a VPN (WireGuard/SSH) or a TLS-terminated
reverse proxy when confidentiality is required. See [[Security]].

## Is a relay required?

No. Direct LAN/loopback sessions work with a `gc1.…` invitation and a reachable
UDP port. Relay is the default for internet use because both sides connect
outbound. If no relay address is configured, hosting falls back to direct with a
warning.

## Do all peers need the same add-on version?

Yes. The application protocol version is checked during the handshake, and the
relay protocol is versioned separately. Version mismatches are rejected rather
than allowed to desync. Protected relays use relay protocol v2, so older builds
cannot register.

## Why isn't the relay password in the invitation code?

An invitation is easy to forward or leak; a server-wide secret should not travel
with it. The password is entered in the dock on the host and every client, kept
in memory for that editor session, and shared out of band. It is never written to
`EditorSettings`, the rendezvous, or project files. See
[[Connectivity and Relay]].

## Does it replace the editor's MultiplayerAPI?

No. Each session owns a dedicated `ENetMultiplayerPeer` polled by the plugin. The
editor's global multiplayer peer is untouched, and the add-on does not interfere
with game networking.

## What happens when the host leaves?

The session ends. On a relay, the room closes when the host disconnects; direct
peers are disconnected. There is no automatic reconnection or host migration:
reconnect manually with a new invitation.

## Can I reconnect automatically after a drop?

No. Reconnection and fallback between direct and relay are not implemented. See
[[Limitations]].

## Why don't I see remote 2D cursors?

The sender only samples the 2D view while it is the visible main screen; the last
position goes stale after 3 seconds. The receiver must also have the 2D view
visible. Check `godot_collab/cursors/show_2d_cursors` and see
[[Troubleshooting]].

## Why is `project.godot` missing from file sync?

Copying it would fight each editor's machine-local configuration. The host
instead sends an allow-listed set of settings as editor state (`PROJECT_SETTINGS`);
clients apply them in memory and never rewrite their own file. See
[[Scene and File Collaboration]].

## Are there participant limits?

Yes. Direct hosting uses `network/max_peers` (default 8, maximum 64). The relay
has its own `--max-clients` limit (default 64) and room capacity. Limits are
enforced at registration.

## Where are preferences stored?

In the editor's per-user `EditorSettings` under `godot_collab/*`, not in the
project. Session tokens and the relay password are never persisted. See
[[Settings Reference]].

## Is it production-ready?

All eight original milestones are implemented and the headless suite passes. The
project is explicit about what is not verified: cross-internet relay/NAT behavior
and GUI-only behaviors are loopback/parse tested at most, and the add-on has no
encryption. Read [[Limitations]] before depending on it.

## What license is it under?

MIT. See [LICENSE](https://github.com/F1dg3tXD/godot-collab/blob/main/LICENSE).

## How can I contribute or report a problem?

See [[Contributing]] and the
[issue tracker](https://github.com/F1dg3tXD/godot-collab/issues). Include the
add-on version, your OS, and the Output panel log.
