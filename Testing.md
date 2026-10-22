# Testing

## Automated headless suite

```sh
~/.apps/Godot/Godot_v4.7.2-stable_linux.x86_64 --headless \
  --script addons/godot_collab/tests/run_tests.gd
```

Expected result: **396 checks, 0 failures** and `RESULT: PASS`. A failure prints
each failed check and exits non-zero. Baseline noise at exit includes ~19 leaked
`ObjectDB` instances and 3 resources still in use (pre-existing).

Parse smoke (should print nothing):

```sh
~/.apps/Godot/Godot_v4.7.2-stable_linux.x86_64 --headless --editor --quit 2>&1 \
  | grep -iE "SCRIPT ERROR|Parse Error|Compile Error|Failed to load"
```

Rendezvous unit tests (expect `OK`, 6 tests):

```sh
python3 tools/rendezvous_server/test_rendezvous.py
```

The suite covers, among other things:

- protocol framing/validation, including bad magic, truncation, oversized
  payloads and per-message shapes;
- relay framing round trips, register/registered/member data, rejects;
- relay **password** enforcement (wrong/missing rejected before room creation,
  matching host/client accepted);
- invitation code encoding/decoding for direct and relay forms;
- path guard, rate limiter, node-id allocation, property value encoding;
- loopback host/client handshakes, scene operations, multi-scene isolation;
- workspace rename/delete, join-time `FILE_SYNC_MANIFEST` catch-up, project
  settings sync, relay workspace sync and the relay project mirror;
- cursor state, 3D marker manager, 2D cursor scene creation and the
  2D viewport-to-canvas mapping.

## Relay smoke test

```sh
GODOT=~/.apps/Godot/Godot_v4.7.2-stable_linux.x86_64 \
  tools/relay_server/run.sh --port 45900
```

Or background control (relay + rendezvous + mirror):

```sh
GODOT=~/.apps/Godot/Godot_v4.7.2-stable_linux.x86_64 \
  tools/relay_server/relayctl.sh start --port 45900 --rendezvous-port 9080
tools/relay_server/relayctl.sh status
tools/relay_server/relayctl.sh stop
```

With `GODOT_COLLAB_RELAY_PASSWORD` set, verify the relay logs that password
protection is enabled (never the value) and that a client with a blank/wrong
password is rejected.

## Two-editor manual checks

The headless suite cannot exercise GUI-only behavior: dock/toolbar state, cursor
drawing, approval prompts, shared save UI, downloads and 2D cursor rendering.
Reproduce those with two interactive editors:

1. Install and enable the plugin in two copies (for example `/tmp/alice` and
   `/tmp/bob`). Disable/re-enable; no errors, dock and toolbar cleanly removed and
   restored.
2. Host in Alice (relay or direct), join in Bob; both docks show connected and
   two participants.
3. Move the pointer over Alice's 3D view: Bob sees a live `editorNodeVis` avatar
   with an animated cursor; switching Alice to the 2D main screen moves the
   representation to a live 2D cursor in Bob's 2D view (idle/hover/grab). Pan and
   zoom on Bob's side: the 2D cursor must stay at the same scene position. The 2D
   cursor only appears while the 2D main screen is visible on the sender. Test
   both directions.
4. Verify normal orbit/pan/zoom/selection still work on both sides.
5. Mirror scene on join; apply transforms, renames, reparents, property edits,
   resource assignments and node add/remove. No rebroadcast loops; conflicts
   produce notices.
6. Save Shared Scene and Ctrl+S behavior; restart and confirm persisted changes.
7. Test file sync: add/rename/delete a scene and a script, check both sides, and
   verify `addons/` is never synced. Check join-time catch-up for a late client.
8. Verify project-settings sync applies the allow-listed settings in memory on
   the client without rewriting its `project.godot`.
9. Test approval, deny, kick, disconnect, and host departure. There is no
   automatic reconnection.
10. Test a relay session end-to-end, including short codes, the long `gc2.…`
    code, a relay password if enabled, the mirror directory and Docker.
11. Verify the direct-hosting fallback when relay is ticked but no address is
    configured.
12. Test project download after a fresh join: choose a directory, verify hashes,
    caps and that `.godot/`/`.git/` are excluded.

Full reproducible steps:
[docs/TESTING.md](https://github.com/F1dg3tXD/godot-collab/blob/main/docs/TESTING.md).
