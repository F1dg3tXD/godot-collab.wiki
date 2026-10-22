# Getting Started

## Install

1. Copy `addons/godot_collab/` into your Godot 4.7.2 project (or clone this
   repository and open it). The add-on path must remain
   `res://addons/godot_collab/`.
2. Open **Project > Project Settings > Plugins** and enable **Godot Collab**.
3. A dock appears and the top toolbar gains **Host**, **Join**, **Paste & Join**,
   **Copy Code**, **Request Snapshot** and **Disconnect** next to the playtest
   controls.

All preferences are stored under `godot_collab/*` in the editor's per-user
`EditorSettings`; session tokens are never written to committed project files.
Disabling the plugin removes its dock, toolbar, network peers, timers and UPnP
mappings.

## Choose a workspace mode

The host chooses the mode per session; clients see it in the dock.

- **Host workspace** — full collaboration. The host owns the authoritative scene
  revision, node-id table, participant list and project files. Scene operations,
  shared saving, file sync, workspace authoring and project download are enabled.
  Incoming files are written to disk but never executed.
- **Git presence** — presence and cursors only. Scene sync is disabled and
  project download is refused; local files are never overwritten. Normal Git
  remains responsible for commits. Use this when each collaborator works on their
  own checkout.

## Host a session

1. Enter a username in the dock.
2. Pick the workspace mode.
3. Leave **Use a relay server** ticked unless you are hosting directly on a LAN.
   - Relay (default): enter the relay address (`host` or `host:port`). If the
     relay is password-protected, also enter the shared **relay password**.
   - Direct LAN: uncheck relay and choose the UDP port.
4. Optionally enable **Register a short invite code**, **Require host approval for
   new participants**, and UPnP.
5. Click **Host** in the toolbar, then **Copy Code** and share the invitation.

A relay invitation is a long `gc2.…` code; it embeds the relay endpoint, room,
session token and rendezvous URL. Pasting it auto-configures the client's relay
address, port and rendezvous URL, after which six-character short codes from the
same server work with no manual setup. A direct invitation is `gc1.…`.

## Join a session

- Click **Paste & Join** to read an invitation from the clipboard, or paste it
  into the dock's code field and click **Join**.
- If the relay has a password, enter it in the dock *before* joining. The
  password is intentionally not part of the invitation code; get it from the
  relay operator out of band.
- With **Require host approval** enabled on the host, the client shows
  "Waiting for host approval" until approved or denied.
- The client mirrors the host scene on join in host-workspace mode. Existing
  local files are reconciled by `FILE_SYNC_MANIFEST`: the client uploads only
  files the host lacks, and the host's copy wins per file.

## During a session

- Move through the editor normally; the add-on never consumes editor input.
- **Save Shared Scene** persists accepted remote edits on the host. A client's
  Ctrl+S is promoted to a shared save request handled by the host. Optional
  debounced auto-save is available.
- **Request Snapshot** downloads a full host-owned project snapshot to a
  user-chosen directory (validated and size-capped).
- **Disconnect** ends the session and removes remote cursors/markers.

## Next steps

- [[Invitation Codes]] explains what each code contains and how sharing works.
- [[Scene and File Collaboration]] covers editing, conflicts, saving and files.
- [[Connectivity and Relay]] for deployment, passwords and Docker.
- [[Settings Reference]] for every preference and its default.
- [[FAQ]] for quick answers, and [[Limitations]] before relying on behavior in
  production.
