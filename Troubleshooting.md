# Troubleshooting

## The plugin fails with `Could not find type "CollabRelayServer"`

`class_name` types are resolved from `.godot/global_script_class_cache.cfg`, which
is generated and not committed. Run the editor once, or:

```sh
godot --headless --import
```

The relay wrapper `run.sh` and the Docker build do this automatically.

## `Cannot open file 'user://godot_collab_recv_...tres'`

Older builds externalised an inline resource to a temporary `user://` file and
then deleted it. The scene itself is intact; the missing resource only produced
a load error. Current builds detach the rebuilt resource from its temp path, so
new saves embed it as a sub-resource.

On plugin load the add-on also repairs existing text scenes/resources: it strips
stale `user://godot_collab_recv_*` / `user://godot_collab_inline_*`
`[ext_resource]` declarations and replaces their uses with `null`. The temp file
and its content are gone, so the affected property cannot be reconstructed.

If the message appears once after upgrading, reopen the project; the repair runs
at startup. A scene that is already open may keep the null property in memory
until it is reopened. Binary `.scn`/`.res` files cannot be repaired textually;
re-save those from the editor after opening them.

## Relay connection fails or falls back to direct

- Confirm **Use a relay server** is ticked and the address is correct
  (`host` or `host:port`). An empty address intentionally falls back to direct
  hosting with a warning.
- Open the relay's **UDP** port in the host firewall. The rendezvous uses TCP
  port `9080` separately; publishing only UDP breaks short codes but long `gc2.…`
  codes still work.
- If the relay sets `GODOT_COLLAB_RELAY_PASSWORD`, enter it on **both** sides.
  A missing/wrong password is rejected before room creation with an explicit
  relay error. The password is not in the invitation code.
- Relay protocol v2 is required; an older add-on or relay build is rejected.
- There is no automatic relay fallback or reconnection once connected. If the
  relay stops, reconnect manually.

## Short codes do not resolve

- Short codes need a configured rendezvous URL on the client. Paste a long
  `gc2.…` code from the same server once; it embeds and configures the URL.
- Check TCP `9080` reachability, or place the rendezvous behind TLS and configure
  its URL explicitly.
- Codes expire after 600 seconds but are refreshed while the session is open.

## Relay project mirror is empty on the host

- Start the relay with `--projects-dir` (or `MIRROR_DIR`); by default the Docker
  image mirrors under `/relay/tools/relay_server/projects`.
- In Docker, bind-mount the mirror directory. Without it, the image's `VOLUME`
  declaration creates an anonymous volume whose contents are invisible on the
  host and lost on recreation.
- Check the relay log line that reports the resolved mirror directory.
- Mirroring is host-authoritative and capped (2 MiB/file, 20000 files). Larger
  content is skipped; use project download for a complete copy.

## Files show a red X in the Filesystem dock

Only files the editor can load are synced. Extension-less files, unknown
extensions, `*.import` metadata and `project.godot` are intentionally not
transferred, so peers never receive a broken import marker. A red X appears when
a foreign `.import` sidecar produces an invalid import; it is not a file the
add-on syncs.

## Remote 2D cursors do not appear

- Both peers must run this version of the add-on.
- The 2D cursor is sampled only while the **2D main screen is the visible
  screen** on the sender. In the 3D/Script screens the last 2D position goes
  stale (3 seconds).
- The receiver must have the 2D view visible (or switch to it) to see the cursor.
- Check that `godot_collab/cursors/show_2d_cursors` is enabled in Editor
  Settings.
- If the peer is scrolled far away in canvas space, the cursor may be off-screen
  until you pan.

## Remote cursors disappear after a while

Cursor state is discarded after 3 seconds without a fresh sample. For 2D this
happens when the sender leaves the 2D screen; for 3D when the sender leaves the
3D view or the session stalls.

## Host sees "Already in a session"

Disconnect before starting a new session. Enabling/disabling the plugin tears
down the session cleanly; a crashed editor may leave the peer gone, but rooms on
a relay close when the host's connection drops.

## Shared save seems to do nothing

- Only scenes that received accepted remote edits are marked for saving.
- Check the dock messages for save results and conflicts.
- On a client, Ctrl+S is forwarded to the host; the host must remain connected.

## Enabling the plugin leaves leftovers

The plugin is expected to remove the dock, toolbar, peers, timers and UPnP
mappings on disable. If you see leftovers, capture the Output panel and file an
issue with steps to reproduce.
