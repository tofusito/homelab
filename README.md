# Homelab: Docker stacks for a single home server

> **ES:** Referencia de mi homelab actual: domótica, media, notas con Obsidian y agentes de IA en un solo servidor con Docker, publicados con un túnel de Cloudflare.

Docker Compose stacks for one home server, managed with [Dockhand](https://github.com/Finsys/dockhand): home automation, media, an Obsidian notes server with an MCP API, an AI agent workspace and a few small apps. Public web access goes through a single Cloudflare Tunnel.

This is a working reference, not a plug-and-play distribution. Before you reuse a stack, fill in its `.env` from `.env.example`, review what it exposes, and adapt paths, IPs and domains to your network.

## Architecture

```mermaid
flowchart LR
  U[Browser / phone / MCP client] --> CF[Cloudflare Tunnel + Access]
  R[Remote device] --> TS[Tailscale subnet router]
  CF --> HA[Home Assistant]
  CF --> OBS[Obsidian web + MCP API]
  CF --> SYNC[CouchDB for LiveSync]
  CF --> MEDIA[Jellyseerr · Bazarr · *arr UIs]
  CF --> OB[OpenBot portal]
  TS --> LAN[Home LAN]
  subgraph VPN[Gluetun VPN namespace]
    QB[qBittorrent]
    ARR[Sonarr · Radarr · Prowlarr]
  end
  QB --> NET((VPN provider))
  HA --> Z[Zigbee2MQTT · Matter · MQTT · Scrypted]
  OBS <--> SYNC
  OB --> V[(Notes vault)]
  OBS --> V
  PH[Pi-hole] -. DNS .-> LAN
```

## Design decisions

- **One tunnel, no inbound web ports.** The `network` stack runs a single `cloudflared` container on a shared `proxy` Docker network. Other stacks join `proxy`, and the tunnel reaches them by container name.
- **Torrent traffic stays behind the VPN.** qBittorrent, Sonarr, Radarr and Prowlarr use `network_mode: "service:gluetun"`, so their traffic leaves only through the WireGuard tunnel to the VPN provider.
- **The Obsidian API key never leaves the server.** The Local REST API plugin listens only inside the Obsidian container. A Caddy sidecar shares that network namespace and adds the key to each request, so clients authenticate with Cloudflare Access instead.
- **Hardened small services.** Several services run with `read_only: true`, `cap_drop: [ALL]` and `no-new-privileges`, and most containers have memory limits. OpenBot also uses a custom seccomp profile.
- **Unprivileged users where the image allows it.** LinuxServer.io images run as `PUID`/`PGID` 1000, and the portal runs as `user: "1000:1000"`. Home Assistant still runs privileged for Bluetooth and USB, and Dockhand mounts the Docker socket because it manages the stacks.
- **Remote admin access over a private network.** Tailscale works as a subnet router and exit node.
- **Secrets stay out of Git.** Each stack has a `.env.example` with placeholders; the real `.env` and secret files are gitignored or live outside the repo.

## Stacks

| Stack | What it runs |
|---|---|
| `network` | `cloudflared` and the shared `proxy` network |
| `dockhand` | Dockhand UI to manage the stacks |
| `homeassistant` | Home Assistant, Mosquitto, Zigbee2MQTT, Matter Server, Matter Hub, Ring-MQTT, Scrypted |
| `mediaserver` | Gluetun, qBittorrent, Sonarr, Radarr, Prowlarr, Jellyfin, Jellyseerr, Bazarr, Unpackerr |
| `obsidian` | Obsidian web ([linuxserver/obsidian](https://docs.linuxserver.io/images/docker-obsidian/)), a Caddy proxy for the Local REST API/MCP, and CouchDB for Self-hosted LiveSync |
| `openbot` | [OpenBot](https://github.com/nightly-labs/openbot) AI agents with the notes vault mounted, and an nginx portal for static pages |
| `tailscale` | Mesh VPN, subnet router and exit node |
| `pihole` | Network-wide DNS ad blocking |
| `firecrawl` | Self-hosted web scraping API, bound to localhost |
| `portfolio` | Static personal site |

The repo also keeps the stacks for a few personal apps.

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

Create the shared network once, then start the tunnel and any other stack:

```bash
cd docker/stacks/network && cp .env.example .env && docker compose up -d
cd ../obsidian && cp .env.example .env    # fill in real values
docker compose up -d
```

Common variables:

| Variable | Meaning | Example |
|---|---|---|
| `DOCKER_DATA_DIR` | Root for container config and state | `/srv/docker` |
| `DATA_DIR` | Media, downloads, notes and other bulk data | `/srv/data` |
| `HOST_IP` | Server LAN IP (Pi-hole, LAN-only ports) | `192.168.1.10` |
| `LAN_SUBNET` | Subnet that Tailscale advertises | `192.168.1.0/24` |
| `LAN_INTERFACE` | Network interface for Matter | `eth0` |
| `TUNNEL_TOKEN` | Cloudflare Tunnel token | — |

Prerequisites: Docker with Compose v2, a domain on Cloudflare, and VPN provider credentials for Gluetun.
