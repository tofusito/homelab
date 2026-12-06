# Homelab: Docker stacks for a single home server

> **ES:** Referencia de mi homelab: media, domótica, automatización y red en un solo servidor con Docker, publicado con túneles de Cloudflare sin abrir puertos.

Docker Compose stacks for one home server, managed with [Dockhand](https://github.com/Finsys/dockhand): media, home automation, workflow automation, networking and a few self-hosted apps. Web services go out through Cloudflare Tunnels, so the router needs no open ports for them; the only port forward is for WireGuard.

This is a working reference, not a plug-and-play distribution. Before you reuse a stack, fill in its `.env` from `.env.example`, review what it exposes, and adapt paths, IPs and domains to your network.

## Architecture

```mermaid
flowchart LR
  U[Browser / phone] --> CF[Cloudflare Tunnel]
  R[Remote device] --> TS[Tailscale / WireGuard]
  CF --> HA[Home Assistant]
  CF --> MEDIA[Jellyfin · Jellyseerr · Bazarr]
  CF --> APPS[n8n · Forgejo · Actual Budget · Portfolio]
  CF --> DH[Dockhand]
  TS --> LAN[Home LAN]
  subgraph VPN[Gluetun VPN container]
    QB[qBittorrent]
    ARR[Sonarr · Radarr · Prowlarr]
  end
  ARR --> QB
  QB --> NET((VPN provider))
  HA --> Z[Zigbee2MQTT · Matter · MQTT · Voice]
  AG[Hermes · OpenClaw] --> SP[Docker socket proxy]
  SP --> SOCK[(docker.sock, read-only)]
  PH[Pi-hole] -. DNS .-> LAN
```

## Design decisions

- **No inbound ports for web services.** Each stack that is reachable from the Internet ships its own `cloudflared` container (8 stacks). The exception is WireGuard (`vpn` stack), which publishes its UDP port.
- **Torrent traffic stays behind the VPN.** qBittorrent, Sonarr, Radarr and Prowlarr use `network_mode: "service:gluetun"`: they share the Gluetun network namespace, so their traffic leaves only through the VPN tunnel.
- **AI agents never get the raw Docker socket.** Hermes and OpenClaw talk to Docker through [docker-socket-proxy](https://github.com/Tecnativa/docker-socket-proxy), which mounts the socket read-only. OpenClaw's proxy is read-only (`POST=0`). Hermes's proxy can also start, stop and restart existing containers; build, exec, secrets, swarm and system calls stay blocked.
- **Unprivileged users where the image allows it.** LinuxServer.io images run as `PUID`/`PGID` 1000, and the DDNS updater runs as `user: "1000:1000"`. Some services still need root or extra privileges: Home Assistant runs privileged, and WireGuard needs `NET_ADMIN`.
- **Remote admin access over a private network.** Tailscale works as a subnet router and exit node; WireGuard is the fallback.
- **Secrets stay out of Git.** Each stack has a `.env.example` with placeholders; the real `.env` is gitignored.

## Stacks

| Stack | What it runs |
|---|---|
| `dockhand` | Dockhand UI and the main Cloudflare tunnel |
| `mediaserver` | Gluetun, qBittorrent, Sonarr, Radarr, Prowlarr, Jellyfin, Jellyseerr, Bazarr, Unpackerr |
| `homeassistant` | Home Assistant, Mosquitto, Zigbee2MQTT, Matter Server, Matter Hub, Ring-MQTT, Wyoming voice (Speech-to-Phrase, Piper), Scrypted, Autoheal |
| `n8n` | n8n and an MCP proxy for Home Assistant |
| `actualbudget` | Actual Budget and a small REST API sidecar for automations |
| `forgejo` | Self-hosted Git |
| `hermes` | Telegram AI agent with a scoped Docker proxy ([details](docker/stacks/hermes/README.md)) |
| `openclaw` | AI coding assistant (gateway and CLI) with a read-only Docker proxy |
| `tailscale` | Mesh VPN, subnet router and exit node |
| `vpn` | WireGuard server and Cloudflare DDNS |
| `pihole` | Network-wide DNS ad blocking |
| `nginx` | Nginx Proxy Manager (legacy reverse proxy) |
| `portfolio` | Static personal site |

The repo also keeps one stack for a personal app.

## Layout

```text
homelab/
├── docker/
│   ├── images/gluetun/      # Gluetun with a port-forwarding helper for qBittorrent
│   └── stacks/<stack>/
│       ├── compose.yaml     # Docker Compose definition
│       └── .env.example     # Variables with placeholders (copy to .env)
└── .github/workflows/       # yamllint on every pull request
```

## Usage

```bash
cd docker/stacks/mediaserver
cp .env.example .env    # fill in real values
docker compose up -d
```

Common variables:

| Variable | Meaning | Example |
|---|---|---|
| `DOCKER_DATA_DIR` | Root for container config and state | `/srv/docker` |
| `DATA_DIR` | Media, downloads and other bulk data | `/srv/data` |
| `HOST_IP` | Server LAN IP (Pi-hole) | `192.168.1.10` |
| `LAN_SUBNET` | Subnet that Tailscale advertises | `192.168.1.0/24` |
| `TUNNEL_TOKEN` | Cloudflare Tunnel token for the stack | — |

Prerequisites: Docker with Compose v2, a domain on Cloudflare, and VPN provider credentials for Gluetun.

## Health checks

Docker health checks cover Forgejo, n8n, Actual Budget, OpenClaw, qBittorrent and the Matter server; Autoheal restarts the Home Assistant containers labelled for it.
