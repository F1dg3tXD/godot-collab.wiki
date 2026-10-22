# Settings Reference

All preferences live under `godot_collab/*` in the editor's per-user
**EditorSettings**, not in the project. Find them with **Editor > Editor
Settings** and search for `godot_collab`. The dock surfaces the common ones;
the rest are edited here.

Session tokens and the relay password are deliberately **not** stored: tokens
exist only for the session, and the password is held in memory by the dock.
Settings are not committed to the repository.

## Identity

| Key | Default | Meaning |
| --- | --- | --- |
| `godot_collab/identity/username` | `""` | Display name shown to other collaborators |

## Network

| Key | Default | Meaning |
| --- | --- | --- |
| `godot_collab/network/udp_port` | `45899` | UDP port used for direct hosting |
| `godot_collab/network/max_peers` | `8` | Maximum remote peers (1-64) |
| `godot_collab/network/rendezvous_url` | `""` | Short-code service URL; blank auto-derives `http://<relay-host>:9080` in relay mode |
| `godot_collab/network/use_relay` | `true` | Use a relay by default; uncheck to host directly on a LAN |
| `godot_collab/network/relay_address` | `""` | Relay host or `host:port` |
| `godot_collab/network/relay_port` | `45900` | Relay UDP port used when the address has no explicit port |
| `godot_collab/network/advertise_host` | `""` | Public host/IP placed in direct invitations (blank = auto) |
| `godot_collab/network/enable_upnp` | `false` | Attempt UPnP UDP port forwarding when direct hosting |

## Cursors and presence

| Key | Default | Meaning |
| --- | --- | --- |
| `godot_collab/cursors/show_labels` | `true` | Draw usernames next to remote cursors |
| `godot_collab/cursors/marker_size` | `8.0` | Remote 2D cursor sprite size in pixels (8 = native) |
| `godot_collab/cursors/marker_depth` | `12.0` | Distance along the remote 3D camera ray to place the 3D cursor |
| `godot_collab/cursors/show_3d_markers` | `true` | Show live 3D markers for remote participants |
| `godot_collab/cursors/marker_3d_scale` | `1.0` | Scale of the 3D participant markers |
| `godot_collab/cursors/show_2d_cursors` | `true` | Show live 2D cursors in the 2D editor view |

The 3D cursor is a point along the remote ray, not a surface-picked hit. See
[[Limitations]].

## Collaboration and saving

| Key | Default | Meaning |
| --- | --- | --- |
| `godot_collab/collaboration/auto_apply_snapshot` | `true` | Apply the host snapshot automatically on join; when off, snapshots wait for **Apply pending** |
| `godot_collab/collaboration/allow_workspace_authoring` | `true` | Allow creating scenes and adding files to the shared workspace (always off in Git presence) |
| `godot_collab/collaboration/sync_source_files` | `true` | Relay eligible source-file changes to the host |
| `godot_collab/saving/auto_save` | `false` | Automatically save the shared scene after inactivity |
| `godot_collab/saving/auto_save_delay` | `8.0` | Inactivity seconds before auto-save (2-120) |

`project.godot` is not a synced file; the host's allow-listed configuration is
applied as `PROJECT_SETTINGS` editor state. Files under `addons/` are never
synced.

## Project transfer

| Key | Default | Meaning |
| --- | --- | --- |
| `godot_collab/transfer/download_dir` | `""` | Download directory; blank uses the editor's user data |
| `godot_collab/transfer/max_file_mb` | `64` | Maximum size of one transferred file (MiB) |
| `godot_collab/transfer/max_total_mb` | `512` | Maximum total download size (MiB) |

## Security

| Key | Default | Meaning |
| --- | --- | --- |
| `godot_collab/security/require_invite_token` | `true` | Require the session token from the invitation; disable only for trusted LAN testing |
| `godot_collab/security/approve_joins` | `false` | Hold new participants for host approval (recommended on untrusted networks) |

The relay password is **not** an Editor Setting. It is entered in the dock for
the current editor session; see
the password section of [[Connectivity and Relay]].
