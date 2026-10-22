# Godot Collab

Godot Collab is a real Godot 4.7.2 **editor add-on** that adds Roblox-Studio-style
multiplayer collaboration to the Godot editor. It is not a game that imitates the
editor: it runs inside the editor process, uses the editor's own 3D/2D viewports
and docks, and never requires running the user's project.

Two or more people open the same project (or separate checkouts), connect over
ENet/UDP directly, through a short invite code, or through a relay that works
behind NAT/CGNAT, and see each other's live cursors while editing scenes and
project files under a host-authoritative model.

## Highlights

- Live remote **3D avatars/cursors** and **2D cursors** (idle/hover/grab
  animations, usernames, per-user colours).
- Host-authoritative **scene operations**: create, remove, rename, reparent,
  `Node3D` transforms, and the general Inspector property set (including slash
  sub-properties such as `surface_material_override/0`).
- Resource reference sync, including embedded/path-less resources with caps and
  executable-payload refusal.
- **Multi-scene** collaboration: peers can edit different open scenes at once.
- **Shared saving** (explicit and optional auto-save) and Ctrl+S promotion.
- **Source-file sync** for eligible project files, with join-time catch-up
  (`FILE_SYNC_MANIFEST`) and editor-state `PROJECT_SETTINGS` sync.
- **Project download** (chunked, hashed, path-guarded) and optional relay-side
  live project mirrors.
- Three connectivity paths: direct LAN, rendezvous short code, relay.
- Optional **relay password** (`GODOT_COLLAB_RELAY_PASSWORD`) and host approval.

## Documentation map

| Page | Contents |
| --- | --- |
| [[Getting Started]] | Install, host/join a session, workspace modes |
| [[Invitation Codes]] | `gc1`/`gc2`/short codes, expiry, safety |
| [[Scene and File Collaboration]] | Editing, conflicts, saving, file sync, download, Git presence |
| [[Connectivity and Relay]] | Direct, short codes, relay, passwords |
| [[Hosting a Relay]] | Deployment, Docker, systemd, mirror, TLS and upgrades |
| [[Settings Reference]] | Every `godot_collab/*` Editor Setting and its default |
| [[FAQ]] | Common questions answered briefly |
| [[Architecture]] | Components, protocol, scene/file sync, presence internals |
| [[Security]] | Threat model, protections, safe configuration |
| [[Testing]] | Headless suite and two-editor manual checks |
| [[Troubleshooting]] | Common problems and fixes |
| [[Limitations]] | What is not implemented or verified |
| [[Contributing]] | Repository conventions and verification commands |

The authoritative in-repository documents remain
[README.md](https://github.com/F1dg3tXD/godot-collab/blob/main/README.md),
[ARCHITECTURE.md](https://github.com/F1dg3tXD/godot-collab/blob/main/docs/ARCHITECTURE.md),
[SECURITY.md](https://github.com/F1dg3tXD/godot-collab/blob/main/docs/SECURITY.md),
[TESTING.md](https://github.com/F1dg3tXD/godot-collab/blob/main/docs/TESTING.md) and
[LIMITATIONS.md](https://github.com/F1dg3tXD/godot-collab/blob/main/docs/LIMITATIONS.md).
This wiki summarizes them and is kept in sync with released behavior.

## Requirements

- Godot **4.7.2 stable**, non-mono (GDScript only, no C#).
- The add-on at `addons/godot_collab/`.
- For internet sessions: a relay reachable by every participant (the default),
  or a reachable host UDP port for direct sessions.

No native extensions, custom engine builds, or third-party GDScript dependencies
are used. The only non-GDScript services are the Python standard-library
rendezvous server and Docker/shell tooling under `tools/`.
