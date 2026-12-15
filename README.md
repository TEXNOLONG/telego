# telEgo

> High-performance Telegram proxy gateway in Go with TLS fronting and native WEB transport.

telEgo is an event-driven gateway for authorized Telegram connectivity scenarios. It combines MTProxy-compatible transport, TLS-shaped fronting, optional WEB transport, and operational tooling in one Go service.

## Core capabilities

- FakeTLS and Obfuscated2 transport modes.
- Native WEB transport over HTTPS or WebSocket.
- Telegram Middle-End link pools with repair and refresh.
- SNI-aware masking and configurable cover domains.
- Replay protection and connection desynchronization detection.
- Multi-user secrets with per-user traffic accounting.
- Per-IP and per-user connection limits.
- Prometheus metrics and structured logs.
- Hot configuration reload.
- Docker and systemd-friendly deployment.

## Architecture

    client
      |
      v
    listener and protocol detection
      |- FakeTLS / Obfuscated2
      |- WEB / WebSocket carrier
      |
      v
    security and policy layer
      |- replay protection
      |- limits
      |- SNI policy
      |- probe handling
      |
      v
    event-driven relay
      |- direct DC connections
      |- Middle-End link pools

## Requirements

- Linux server with public TCP access.
- Go toolchain for development.
- Docker for containerized deployment.
- DNS name and TLS certificate for managed HTTPS setups.

## Build

    go build ./cmd/telego
    go test ./...

## Run locally

    ./telego --help

Use the example configuration as a starting point, generate unique secrets, and keep configuration files outside version control.

## Production checklist

- Use a dedicated VPS or isolated host.
- Store secrets with restrictive file permissions.
- Expose only the ports required by the selected transports.
- Enable Prometheus metrics on a protected interface.
- Configure log rotation and health checks.
- Test upgrades on a disposable instance before rollout.

## Configuration areas

| Area | Examples |
| --- | --- |
| Listener | address, ports, protocol carriers |
| Security | secrets, replay cache, SNI policy |
| Middle-End | links, DC selection, repair policy |
| Limits | per-IP, per-user, global connection caps |
| Observability | logs, metrics, connection identifiers |
| Operations | reload, storage, Docker, systemd |

## Safety and legal use

Operate the gateway only where you have authorization and where local law permits the service. This software is infrastructure, not a way to bypass access controls or conceal unauthorized traffic.

## Status

Production-oriented Go networking project. Transport behavior and deployment defaults should be reviewed for every target network and release.

## License

See LICENSE.
