# Architecture

Godot does not replicate arbitrary editor edits, so Godot Collab uses a
**structured operation protocol** and a host-authoritative model rather than
overwriting `.tscn` files. Everything runs inside the editor process.

## Design constraints

- Godot **4.7.2 stable**, GDScript only, strict typing.
- The add-on never touches the editor's global `MultiplayerAPI`; each session
  owns a dedicated `ENetMultiplayerPeer` polled manually from
  `EditorPlugin._process`.
- Wire messages are plain dictionaries encoded with `var_to_bytes`; object
  encoding is never enabled, so a peer cannot smuggle a serialized `Object` or
  script across.
- The plugin enables and disables cleanly: no leftover nodes, timers, peers,
  callbacks or UPnP mappings.
- `plugin.gd` is the only place that connects services together. UI code is
  presentation only and contains no protocol logic.

## Components

| Area | Components |
| --- | --- |
| Core | `CollabConstants`, `CollabSettings`, `CollabLog`, `CollabIdentity` |
| Wire | `CollabProtocol`, `CollabRelayProtocol`, `CollabRelayServer`, `CollabSessionManager` |
| Session | `CollabSessionCoordinator`, `CollabInviteCode`, `CollabRendezvousClient`, `CollabUpnpForwarder`, `CollabConnectivity` |
| Presence | `CollabPresenceService`, `CollabCursorState`, `CollabMarkerManager`, `CollabCursor2DManager`, `CollabUserMarker` |
| Scene | `CollabSceneOperations`, `CollabNodeIdMap`, `CollabDiffWatcher`, `CollabSceneContext`, `CollabSceneSyncService`, `CollabWorkspaceService`, `CollabSaveService` |
| Transfer | `CollabProjectManifest`, `CollabTransferManager` |
| Security | `CollabPathGuard`, `CollabRateLimiter` |
| UI | `CollabDock`, `CollabToolbar` |

## Protocol

`CollabProtocol` frames application messages with magic, `PROTOCOL_VERSION` (6),
message type, and length (10-byte header, `MAX_PACKET_PAYLOAD` 4 MiB). Decode
validates magic, version, length and per-type payload shape.

Message families:

- handshake: `HELLO`, `WELCOME`, `REJECT`, `PING`, `PONG`;
- presence: `PARTICIPANT_LIST`, `PARTICIPANT_JOIN`, `PARTICIPANT_LEAVE`,
  `PARTICIPANT_UPDATE`;
- approval: `JOIN_PENDING`, `JOIN_APPROVED`, `JOIN_DENIED`;
- cursors: `CURSOR_UPDATE`, `SCENE_FOCUS`;
- scene: `OPS`, `OPS_ACK`, `OPS_REJECT`, `SNAPSHOT_REQUEST`,
  `SNAPSHOT_RESPONSE`, `RESYNC_REQUIRED`, `CONFLICT_NOTICE`;
- saving: `SAVE_REQUEST`, `SAVE_RESULT`;
- transfer: `TRANSFER_MANIFEST`, `TRANSFER_REQUEST`, `TRANSFER_CHUNK`,
  `TRANSFER_FILE_DONE`, `TRANSFER_COMPLETE`, `TRANSFER_CANCEL`,
  `TRANSFER_ERROR`;
- workspace: `WORKSPACE_REQUEST`, `WORKSPACE_RESULT`, `FILE_APPLY`, `FILE_REMOVE`,
  `SCENE_LIST`, `FILE_SYNC_MANIFEST`, `PROJECT_SETTINGS`.

Reliable delivery is used for session management, scene operations and transfer
control; the ~25 Hz cursor stream is unreliable-ordered.

## Host-authoritative scene operations

Operations: `create`, `remove`, `rename`, `reparent`, `transform`, `property`.
Each carries a session/op id, source peer, scene identity, stable session node id,
base revision, type and validated arguments.

- **Node identity:** `CollabNodeIdMap` maps host-authoritative stable ids to local
  nodes on every peer, so renames/reparents do not break targeting. A rejoining
  client reconciles ids to the host's.
- **Properties:** `OP_PROPERTY` is driven by `get_property_list()`, covering the
  general Inspector property set (including slash sub-properties such as
  `surface_material_override/0` and `theme_override_*`), both directions.
- **Resources:** file-backed resources travel by validated `res://` path;
  embedded/path-less resources are serialized inline (size-capped) and rebuilt.
  Inline payloads carrying executable content (scripts, packed scenes) are
  refused. Unresolvable path-backed resources are retried for up to 20 seconds
  instead of clearing the property.
- **Multi-scene:** each open scene has its own `CollabSceneContext`, so peers can
  edit different scenes at once and the host switching tabs never reverts edits.
  Scene-scoped snapshots and revision checks detect divergence and request a
  resync.
- **Change detection:** `CollabDiffWatcher` performs debounced snapshot/diff scans
  to catch edits made through normal editor panels, because many resource types
  do not emit `changed`. Deep scans are throttled.
- **Conflicts:** host-authoritative and deterministic by accepted-operation order
  plus base revision. Conflicts are surfaced as visible notices, never silently
  dropped.

## Saving

`CollabSaveService` keeps accepted remote edits live in the host's edited scene
and marks it dirty. **Save Shared Scene** uses the editor save APIs; only scenes
that received remote edits are persisted, and on-disk files are never replaced
while ignoring in-memory unsaved changes. Optional debounced auto-save is
available. A client's Ctrl+S becomes a `SAVE_REQUEST` handled by the host.

## Workspace and source files

`CollabWorkspaceService` lets the host validate and distribute new scenes and
changed/deleted project files.

- Eligibility follows what the editor can load: recognised resource/import/text
  extensions plus `.uid` sidecars travel. `addons/`, generated/vendor directories
  (`.godot/`, `.git/`, `.vscode/`, `.idea/`, `.import/`, `android/`), temporary
  junk, extension-less/unknown files, `project.godot` and `*.import` metadata are
  excluded.
- On admit, the host sends a `FILE_SYNC_MANIFEST` and its own files (256 files /
  64 MiB per manifest, 2 MiB per file). The client uploads only files the host
  lacks; the host wins per file.
- A file open in the editor is protected on receivers (driven by the operation
  stream). The host relays its saved open scenes raw so peers that do not have the
  scene open and the relay mirror see the saved content.
- Transferred files are written to disk, never executed.
- `project.godot` is never transferred as a file. Instead, an allow-listed subset
  of project settings (`application/*`, `autoload/`, `input/`, `global_group/`,
  `layer_names/`) is sent as `PROJECT_SETTINGS`, applied in memory on clients and
  never written to their `project.godot`.

## Project transfer

`CollabProjectManifest` + `CollabTransferManager` implement a host-owned project
snapshot download: eligible-file manifest with sizes and per-file SHA-256,
bounded chunked transfer, progress/cancel/retry, a user-chosen directory and
configurable per-file/total caps. `CollabPathGuard` rejects absolute paths,
traversal and symlink escapes, so all writes stay inside the approved workspace.

## Presence

- 3D pointers are sampled in `_forward_3d_gui_input`; 2D pointers are sampled by
  polling the editor's 2D viewport every frame. Canvas input forwarding is not
  reliably delivered to regular add-ons, so `_forward_canvas_gui_input` remains
  only a secondary path. The polling approach is adapted from
  [GodotTogether](https://github.com/Wolfyxon/GodotTogether).
- 2D canvas positions are read in the embedding `SubViewportContainer`'s local
  space (bounds-checked against its visible rect) and mapped with the inverse of
  `Viewport.get_final_transform()`. The editor's pan/zoom lives in the global
  canvas transform, which that transform includes (plain
  `get_canvas_transform()` is identity). A stretch shrink, if the editor ever
  uses one, is divided out first.
- Remote 3D participants get a live `editorNodeVis` marker: the body follows the
  remote camera and the sprite rides the configured ray depth. Remote 2D
  participants get a live `assets/cursor_2d.tscn` node inside the editor's 2D
  viewport, sharing the scene's canvas space without being part of the scene.
- Cursor state is interpolated and discarded after 3 seconds of staleness.

## Relay architecture

`CollabRelayProtocol` (version 2) frames relay traffic with a 10-byte `GCRL`
header: `REGISTER`, `REGISTERED`, `DATA`, `MEMBER_JOIN`, `MEMBER_LEAVE`, `ERROR`,
`KICK`. `DATA` carries `u32 origin` and `u32 destination` plus the wrapped
`CollabProtocol` bytes. The `REGISTER` payload carries an optional relay password.

`CollabSessionManager` queues outbound application packets until `REGISTERED`,
then flushes them. The relay assigns app ids and never parses application
payloads. An optional server-side mirror is described in
[[Connectivity and Relay]].

## Further reading

The full in-repository architecture document, including data flow and caps, is
[docs/ARCHITECTURE.md](https://github.com/F1dg3tXD/godot-collab/blob/main/docs/ARCHITECTURE.md).
