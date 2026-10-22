# Limitations

This page is deliberately explicit about what is **not** implemented or verified.
Do not assume more than is listed here.

## Verification status

- The headless suite passes (396 checks, 0 failures), but GUI-only behavior is
  **not** covered by it: dock/toolbar state, cursor drawing, approval prompts,
  shared-save UI, project download and 2D cursor rendering require two
  interactive editors.
- Cross-internet connectivity, NAT/CGNAT traversal and the relay/rendezvous
  services are **loopback/locally tested only**. There is no evidence yet from two
  real networks.
- Testing so far is on **Linux**. Windows and macOS are untested.
- Godot **4.7.2 non-mono** is the supported engine; C# is unavailable.

## Networking

- **No encryption.** ENet/UDP and rendezvous HTTP are plaintext. Invitation
  tokens are shared bearer secrets, not authenticated identities.
- **Relay passwords are optional and coarse-grained.** Enforced only at
  registration, over plaintext transport. No per-user accounts, password
  rotation without a relay restart, or audit trail. The password is not embedded
  in invitations or stored in editor settings, so every host/client must enter it
  after an editor restart.
- **No automatic reconnection or fallback.** If a relay stops or the host leaves,
  clients disconnect; there is no migration. UPnP is best-effort and often fails.
- The rendezvous maps short codes to endpoints (direct or relay) but is not a
  relay and does not authenticate hosts. It is a plain-HTTP service by default.
- The relay project mirror is host-authoritative and one-way. It is a
  convenience cache, not a backup: size caps apply (2 MiB per file, 20000 files),
  and later `PROJECT_SETTINGS` changes are not written into the mirror.
- `relayctl.sh` is not a supervisor: it does not restart on crash or survive
  reboot.

## Presence and cursors

- The 3D cursor is a configurable point along the remote camera ray, **not** a
  surface-picked hit.
- 2D sampling only occurs while the sender's 2D main screen is visible; otherwise
  the last position goes stale after 3 seconds. Receivers must have a 2D view.
- A 2D cursor can be off-screen when the receiver's view is panned far away; it
  is not clamped or surfaced.
- Cursor animation (`idle`, `idle_hover`, `grab`, `grab_file_*`) is inferred from
  held buttons and drag-and-drop payloads. Surface/object hover is not detected,
  and some editor panels do not expose their drag payload.

## Scene and resource synchronization

- Only supported property types and node operations are synced. Arbitrary live
  script editors, import settings, animation editors, shaders, particle/tilemap/
  material sub-editors and custom inspectors that render to a texture are not
  synchronized.
- Source-file edits are synced to disk but do not hot-reload a running editor.
- Embedded resources are capped at 64 KiB and executable payloads are refused.
  Not every resource kind is supported.
- Embedded-resource edits can take up to ~1.5 seconds to appear, and two edits
  inside the same window may collapse to the final value.
- Container values are bounded (4096 elements, depth 6).
- Reserved properties (`name`, `owner`, `transform`, `global_transform`, `script`)
  are excluded from the generic property path because they have dedicated
  handling.

## Workspace and transfer

- Only files the editor can load are eligible for sync. Extension-less files,
  unknown extensions, `*.import` metadata and `project.godot` are intentionally
  excluded.
- `project.godot` is replaced by an allow-listed `PROJECT_SETTINGS` editor-state
  sync (`application/*`, `autoload/`, `input/`, `global_group/`, `layer_names/`);
  other project settings are not synced, and Godot 4.7.2 cannot refresh the
  Project Settings dock after in-memory application.
- Transfer has per-file and total caps and writes only inside the approved
  directory.
- The relay mirror stores only the initial `project.godot`; late joiners relying
  on the mirror may receive older configuration.

## Saving and Git

- Shared saving persists scenes that received remote edits; it is not a
  version-control system.
- **Git presence** mode is presence/cursors only: scene sync and download are
  disabled and local files are never overwritten. Git must move commits.

See the full list in
[docs/LIMITATIONS.md](https://github.com/F1dg3tXD/godot-collab/blob/main/docs/LIMITATIONS.md).
