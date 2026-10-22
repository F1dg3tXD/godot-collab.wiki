# Contributing

## Ground rules

- Engine: **Godot 4.7.2 stable**, GDScript only, strict typing.
- Add-on path: `addons/godot_collab/`.
- No native extensions, C#, custom engine builds or third-party dependencies.
  The only non-GDScript code is the Python standard-library rendezvous service
  and Docker/Compose/shell tooling under `tools/`.
- All collaboration behavior must work from the editor; never require running the
  user's game.
- Never read or replace the editor's global `MultiplayerAPI`/`SceneMultiplayer`
  peer. Each session owns a dedicated `ENetMultiplayerPeer` polled from
  `EditorPlugin._process`.
- Wire messages are plain dictionaries encoded with `var_to_bytes`. Object
  encoding must stay disabled (`var_to_bytes(payload, true)` and
  `bytes_to_var(..., true)` are forbidden).
- The plugin must enable and disable cleanly.

## Code conventions

- Match the surrounding code: strict typing, explicit error handling,
  descriptive names, small focused scripts.
- Keep UI free of protocol logic. `CollabDock` and `CollabToolbar` emit intent
  signals and render state; `plugin.gd` is the only place that wires services.
- Follow the existing no-comment style in the add-on source unless a comment is
  genuinely warranted.
- Never leave essential behavior as a TODO, placeholder or mock, and never
  disguise unimplemented functionality as success.
- Verify uncertain Godot API names/signatures against the installed engine.
- Keep attribution: the 2D cursor scene and viewport-polling technique are
  adapted from [GodotTogether](https://github.com/Wolfyxon/GodotTogether) and
  must retain credit in the source comments and docs.

## Verification

Run before proposing a change:

```sh
# Parse smoke (expect no output)
~/.apps/Godot/Godot_v4.7.2-stable_linux.x86_64 --headless --editor --quit 2>&1 \
  | grep -iE "SCRIPT ERROR|Parse Error|Compile Error|Failed to load"

# Headless suite (expect 412 checks, 0 failures / RESULT: PASS)
~/.apps/Godot/Godot_v4.7.2-stable_linux.x86_64 --headless \
  --script addons/godot_collab/tests/run_tests.gd

# Rendezvous tests (expect OK)
python3 tools/rendezvous_server/test_rendezvous.py
```

When behavior changes, update the relevant documentation and the test suite
together. The project wiki is the documentation home: update [[Architecture]],
[[Security]], [[Testing]] and [[Limitations]] as applicable, plus the user-facing
pages ([[Getting Started]], [[Invitation Codes]],
[[Scene and File Collaboration]], [[Connectivity and Relay]],
[[Hosting a Relay]], [[Settings Reference]], [[FAQ]]). Add checks for new wire
fields, caps and safety rules rather than relying on manual testing.

## Repository layout

```
addons/godot_collab/
  plugin.cfg, plugin.gd        EditorPlugin entry point + signal wiring
  core/                        constants, settings, logging, identity
  network/                     wire protocol, ENet session manager,
                               relay protocol/server, participants
  session/                     coordinator, invite codes, rendezvous, UPnP,
                               connectivity
  presence/                    cursor sampling, cursor state, 3D markers,
                               2D cursors
  collaboration/               scene contexts/ops, node ids, diff watcher,
                               save, workspace authoring, source files
  project_transfer/            manifest + chunked transfer manager
  security/                    path guard + rate limiter
  ui/                          dock + toolbar
  assets/                      editorNodeVis + cursor_2d scenes and sprites
  tests/                       headless test harness
tests/minimal_project/         minimal project for manual two-editor tests
tools/rendezvous_server/       stdlib HTTP rendezvous + tests
tools/relay_server/            relay, wrappers, Dockerfile, compose
```

Documentation lives in this wiki; the repository has no `docs/` directory.

## Pull requests

- Keep changes focused and explain behavioral impact.
- Do not claim internet/NAT or GUI-only behavior as verified without actually
  testing it; state exactly what was run.
- Include the verification commands and results in the PR description.
