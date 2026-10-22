# Connectivity and Relay

All session traffic is ENet/UDP. There are three reachability paths.

## 1. Direct

The client connects to the host's `ip:port`; the invitation is a `gc1.…` code
containing host, port, session token, project id and mode. This works on a LAN or
loopback and over the internet only when the host's UDP port is reachable
(manual port forwarding or optional UPnP).

The add-on does not read or replace the editor's global `MultiplayerAPI`; each
session owns a dedicated `ENetMultiplayerPeer` polled from the plugin.

## 2. Rendezvous short code

A 6-character code (for example `AB12CD`) is registered with the bundled Python
rendezvous service, which maps it to either a direct endpoint or a relay room.
The rendezvous is only a lookup service over plain HTTP; it carries no session
traffic and does not authenticate hosts. Short codes expire after 600 seconds by
default and are refreshed while the session is open.

Short codes need the client to know the rendezvous URL. The relay host derives it
as `http://<relay-host>:9080` unless configured otherwise; pasting a long relay
code embeds it automatically.

## 3. Relay (default)

Both the host and every client connect *outbound* to a relay server, so no port
forwarding is needed and sessions work behind NAT, CGNAT or restrictive
firewalls. Relay is the default hosting path; if no relay address is configured,
the host falls back to a direct session with a warning.

A relay invitation (`gc2.…`) embeds the relay host/port, room, token and
rendezvous URL. The relay:

- assigns the host application id `1` and clients `2, 3, …`;
- rewrites each forwarded frame's origin so peers cannot spoof identity;
- emits membership events and closes the room when the host leaves;
- never interprets application payloads;
- enforces the room token and, optionally, a relay-wide password.

## Running the relay

```sh
GODOT=/path/to/godot tools/relay_server/run.sh --port 45900
```

Options: `--port`, `--max-clients`, `--bind`, `--projects-dir` (pass `""` to
disable the mirror), `--help`. Open the UDP port in the firewall. The wrapper
imports the project once to build the GDScript class cache on a fresh checkout.

Background control (relay + rendezvous + mirror, PID files and logs under
`tools/relay_server/run/`):

```sh
GODOT=/path/to/godot tools/relay_server/relayctl.sh start \
  --port 45900 --rendezvous-port 9080
tools/relay_server/relayctl.sh status    # restart | stop
```

`relayctl.sh` is a convenience wrapper, not a supervisor: it does not restart on
crash or survive a reboot. Use systemd, another supervisor, or Docker for
unattended deployments.

## Requiring a relay password

Set `GODOT_COLLAB_RELAY_PASSWORD` when starting the relay:

```sh
GODOT_COLLAB_RELAY_PASSWORD='choose-a-secret' \
  GODOT=/path/to/godot tools/relay_server/run.sh --port 45900
```

Every host and every client must enter the same value in the dock's **relay
password** field. The relay hashes it with SHA-256 and compares hashes in constant
time; a missing or wrong password is rejected before a room is created or joined,
so strangers cannot create rooms or consume project-mirror resources.

Important properties:

- The password is **not** embedded in `gc1`/`gc2` codes, **not** stored in
  `EditorSettings`, and **not** stored by the rendezvous service. Share it out of
  band and re-enter it after restarting the editor.
- It is an access gate, not encryption. ENet/UDP is plaintext; use WireGuard, SSH
  or a TLS tunnel when confidentiality is required.
- Password support uses relay protocol version `2`; relay hosts, clients and the
  relay must run a matching build.
- Changing the variable requires restarting the relay. Existing rooms persist
  until they close.

## Docker

The image runs the relay (UDP `45900`) and the rendezvous (TCP `9080`) together:

```sh
docker build -f tools/relay_server/Dockerfile -t godot-collab-relay:4.7.2 .
docker run --rm -p 45900:45900/udp -p 9080:9080/tcp \
  -e GODOT_COLLAB_RELAY_PASSWORD='choose-a-secret' \
  godot-collab-relay:4.7.2
```

Or with Compose from `tools/relay_server/`:

```sh
GODOT_COLLAB_RELAY_PASSWORD='choose-a-secret' docker compose up -d --build
```

The project mirror must be bind-mounted to be visible on the host and to survive
container recreation (`docker-compose.yml` does this by default; override the host
side with `COLLAB_MIRROR_DIR`). Without a bind mount, the image's `VOLUME`
declaration creates an anonymous volume that is invisible on the host.

## Project mirror (optional)

With `--projects-dir` (or `MIRROR_DIR` in Docker), the first host to register a
room uploads its project through the normal transfer protocol into
`live_<project_name>/`. Later clients are replayed the mirror state, and live file
edits are applied to it. The mirror is host-authoritative, one-way (host to
relay), never executed, path-guarded and capped (2 MiB per file, 20000 entries).
It is a convenience cache for late joiners, not a backup. `project.godot` is
stored only from the initial pull; later `PROJECT_SETTINGS` changes are applied
live to clients but not written into the mirror.

Deployment details, Docker, systemd, TLS and upgrade notes are on
[[Hosting a Relay]]. See also the in-repository
[relay server README](https://github.com/F1dg3tXD/godot-collab/blob/main/tools/relay_server/README.md).
