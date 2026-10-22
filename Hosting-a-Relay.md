# Hosting a Relay

A relay lets collaborators connect when the host has no reachable UDP port. Both
sides dial *out* to the relay, so it works on LANs, behind NAT/CGNAT, and on
restrictive networks. Relay mode is the default in the add-on.

The repository ships two services under `tools/relay_server/`:

- the ENet/UDP **relay** (Godot headless, default UDP `45900`);
- the Python standard-library **rendezvous** for short codes (default TCP `9080`).

`run.sh` starts the relay; `relayctl.sh` runs the relay and rendezvous together;
the Docker image runs both.

## Prerequisites

- A Godot **4.7.2** binary (`GODOT=/path/to/godot`). The wrapper runs
  `--headless --import` once to build the class cache on a fresh checkout.
- Python 3 for short codes (standard library only).
- Inbound **UDP 45900** for the relay, and **TCP 9080** for the rendezvous. Long
  `gc2.…` invitations work with only UDP open; short codes need TCP as well.

## Run the relay directly

```sh
GODOT=/path/to/godot tools/relay_server/run.sh --port 45900
```

Options:

| Option | Default | Meaning |
| --- | --- | --- |
| `--port` | `45900` | Relay UDP port |
| `--max-clients` | `64` | Maximum ENet clients |
| `--bind` | `*` | Bind address |
| `--projects-dir` | `tools/relay_server/projects` | Live project mirror directory; `""` disables it |
| `--help` | | Usage |

The relay only forwards opaque frames; it never interprets scene, transfer or
workspace payloads.

## Run relay + rendezvous with `relayctl.sh`

```sh
GODOT=/path/to/godot tools/relay_server/relayctl.sh start \
  --port 45900 --rendezvous-port 9080

tools/relay_server/relayctl.sh status
tools/relay_server/relayctl.sh restart
tools/relay_server/relayctl.sh stop
```

PID files and logs live in `tools/relay_server/run/` (gitignored). Options also
have environment-variable equivalents (`RELAY_PORT`, `RELAY_BIND`,
`RELAY_MAX_CLIENTS`, `RENDEZVOUS_PORT`, `RENDEZVOUS_BIND`, `MIRROR_DIR`,
`GODOT`).

`relayctl.sh` is a convenience wrapper, **not** a supervisor: it does not restart
on crash or survive a reboot. Use systemd, another supervisor, or Docker for
unattended deployments.

## Require a password

Set `GODOT_COLLAB_RELAY_PASSWORD` in the relay's environment:

```sh
GODOT_COLLAB_RELAY_PASSWORD='choose-a-secret' \
  GODOT=/path/to/godot tools/relay_server/run.sh --port 45900
```

or export it before `relayctl.sh start`, or pass it with `-e`/the Compose file in
Docker. Hosts and clients then type the same value in the dock.
A missing or wrong password is rejected at registration, before any room or
mirror state is created. The password is not embedded in invitation codes, not
written to `EditorSettings`, and not stored by the rendezvous.

This is an access gate, not encryption: it travels over plaintext ENet/UDP. See
the password section of [[Connectivity and Relay]].

## Project mirror

Pass `--projects-dir <dir>` (or set `MIRROR_DIR`) to keep a host-authoritative
live copy of each project under `live_<project_name>/`:

- the first host in a room uploads its project through the ordinary transfer
  protocol;
- clients joining later are replayed that state;
- live file adds/removes are applied to the mirror;
- `project.godot` is stored only from the initial pull, and later
  `PROJECT_SETTINGS` changes are applied to clients but not written there.

The mirror is a convenience cache for late joiners, **not a backup**. It is
path-guarded, never executed, and capped (2 MiB per file, 20000 entries). Only
files eligible for sync are stored.

## Docker

The image builds both services and runs them together:

```sh
docker build -f tools/relay_server/Dockerfile -t godot-collab-relay:4.7.2 .
docker run --rm -p 45900:45900/udp -p 9080:9080/tcp \
  -e GODOT_COLLAB_RELAY_PASSWORD='choose-a-secret' \
  -v /srv/collab/projects:/relay/tools/relay_server/projects \
  godot-collab-relay:4.7.2
```

Or from `tools/relay_server/`:

```sh
GODOT_COLLAB_RELAY_PASSWORD='choose-a-secret' docker compose up -d --build
```

The mirror **must** be bind-mounted. Otherwise the image's `VOLUME` declaration
creates an anonymous volume that is invisible on the host and lost when the
container is recreated. Override the host side with `COLLAB_MIRROR_DIR`; the
Compose file already mounts `./projects` by default.

## systemd example

Adapt paths and the user. Keep secrets out of world-readable unit files by using
an environment file with restrictive permissions.

```ini
# /etc/systemd/system/godot-collab-relay.service
[Unit]
Description=Godot Collab relay
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=godot-collab
WorkingDirectory=/srv/godot-collab
Environment=GODOT=/usr/local/bin/godot
Environment=MIRROR_DIR=/srv/collab/projects
EnvironmentFile=-/etc/godot-collab/relay.env
ExecStart=/srv/godot-collab/tools/relay_server/run.sh --port 45900 --projects-dir /srv/collab/projects
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Run the Python rendezvous under a second unit (or use the Docker image) if you
want short codes. A relay-only deployment is sufficient for long `gc2.…` codes.

## Confidentiality and TLS

- Relay traffic over ENet/UDP is **plaintext**. A relay password does not change
  that. Use WireGuard, SSH tunnelling or another VPN when confidentiality
  matters.
- The rendezvous HTTP service is plaintext. It can be placed behind a TLS
  reverse proxy; the add-on uses Godot's `HTTPClient`, which supports `https`
  URLs with a valid certificate. Set the resulting URL in
  `godot_collab/network/rendezvous_url` or embed it by pasting a long code. This
  setup is not exercised by the automated tests.

## Health and upgrades

- The rendezvous exposes `GET /health` (JSON `{"ok": true}`).
- The relay logs the bind port, max clients, password state (enabled/disabled)
  and mirror directory at startup, and room/member events as they happen.
- Relay protocol version **2** adds the optional password. The add-on and the
  relay must be built from matching releases; older peers are rejected.

See [[Troubleshooting]] for empty mirrors, unreachable ports and short-code
problems.
