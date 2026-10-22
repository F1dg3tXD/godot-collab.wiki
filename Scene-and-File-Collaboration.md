# Scene and File Collaboration

This page describes what happens in a **host-workspace** session. For presence-only sessions, see **Git presence mode** below.

The host owns the workspace: it validates operations, keeps the authoritative
scene revision and node-id table, approves participants (optionally), and
distributes files. Clients submit work; the host decides and broadcasts the
result. Nobody needs to run the project.

## Joining

1. The host admits the client (immediately, or after **Approve** when
   **Require host approval** is enabled). Denied/pending clients get no workspace
   access.
2. The host sends the current scene snapshot and its file manifest.
3. With `auto_apply_snapshot` on (the default), the client applies the snapshot
   immediately. With it off, the snapshot is held as *pending* until **Apply
   pending** (or discarded).
4. The client uploads only files the host lacks; the host's copy wins per file.

Sessions are scene-scoped: every open scene is tracked separately, so two peers
can edit different scenes at once and switching tabs never re-targets work.

## What syncs

| Area | Behaviour |
| --- | --- |
| Node structure | Create (supported types), remove, rename, reparent |
| Transforms | `Node3D` position/rotation/scale |
| Inspector properties | General storable properties from `get_property_list()`, including slash sub-properties such as `surface_material_override/0` and `theme_override_*` |
| Resources | File-backed resources by validated `res://` path; embedded/path-less resources inline (64 KiB cap) |
| Embedded-resource edits | Detected by a slower deep scan and synced as property updates |
| Multiple scenes | Each open scene has its own context, revision and node-id map |
| Source files | Eligible files are written to disk on every peer; see below |
| Project settings | Allow-listed configuration applied as editor state, never by copying `project.godot` |
| Saved scenes | Saved scene files propagate to peers that do not have the scene open (and to the relay mirror) |

Operation payloads never carry executable objects: object serialization is
disabled on the wire, and inline resources containing scripts or packed scenes
are refused.

## Conflicts

The host accepts operations in arrival order. When two peers change the same
property, the later accepted operation wins at the host and is broadcast; an
operation whose base revision cannot be reconciled is rejected and the sender is
asked to resynchronize. Rejections surface as dock messages and conflict notices,
never silent drops. Revisions are per scene, so activity in one scene does not
invalidate work in another.

## Saving

- Remote edits appear live in the host's edited scene and mark it dirty.
- The host persists dirty scenes even if it never focuses them. **Save shared
  scene** (dock) persists all dirty host contexts and then saves the focused
  scene.
- **Ctrl+S** is promoted to a shared save. On a client it is forwarded to the
  host; the host must be connected.
- Optional auto-save waits for `saving/auto_save_delay` seconds of inactivity.
- Only scenes that received accepted remote edits are saved. The add-on does not
  replace on-disk files while ignoring in-memory unsaved changes.
- In Git presence mode, Ctrl+S stays local.

## Source files

The file watcher scans eligible project files (scripts, shaders, scenes,
resources, importable assets, text files, `.uid` sidecars, `export_presets.cfg`)
and relays adds, changes, renames (add + delete) and deletes through the host.
Files are written to disk and never executed or imported by the add-on.

Not synced:

- `project.godot` (replaced by host `PROJECT_SETTINGS` editor state);
- `*.import` metadata (machine-local; regenerated on import);
- extension-less or unknown files, temporary junk;
- generated/vendor directories (`.godot/`, `.git/`, `.vscode/`, `.idea/`,
  `.import/`, `android/`) and **`addons/`**.

Excluding `addons/` is deliberate: live-editing the add-on's own scripts inside
the editor can crash the editor and every client that receives the bytes.

A scene file currently **open** in the editor is driven by the operation stream,
not by raw file writes, so a peer's open scene is never overwritten underneath
it. A scene file that is not open can travel as an ordinary file.

Setting `collaboration/sync_source_files` and
`collaboration/allow_workspace_authoring` gates this behaviour. See
[[Settings Reference]].

## Creating new content

- **New scene…** asks the host to create an empty scene in the shared workspace.
- Scripts, resources and assets created in the editor are picked up
  automatically by the file watcher; there is no separate "add file" dialog.
- Size limits apply (2 MiB per workspace file). Larger projects should use
  project download.

## Project download

**Download project** (dock) requests a full host-owned snapshot. The client
chooses a directory, transfers are chunked and SHA-256 checked, and both the
per-file and total limits apply. Paths are guarded against traversal and symlink
escapes, and `.godot/`/`.git/` are excluded. After download the copy must contain
`project.godot` and can be opened as a normal project.

## Git presence mode

When the host chooses **Git presence**, the session is presence + cursors only:

- scene sync is disabled;
- project download is refused;
- local files are never overwritten;
- Ctrl+S stays local.

Normal Git remains responsible for moving commits. Use this when every
collaborator has their own checkout. Presence mode is independent of the relay
and approval settings.

## Relay project mirror

When the relay is started with `--projects-dir`, it keeps a live mirror of the
host's project for late joiners. It is host-authoritative, one-way (host to
relay), path-guarded, capped, and never executed. It is a convenience cache, not
a backup. See [[Hosting a Relay]].

For the protocol-level details (message types, node-id reconciliation,
resynchronization), see [[Architecture]].
