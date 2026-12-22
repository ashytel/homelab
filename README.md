# homelab

Docker Compose configs for my home server, a Fujitsu Futro S720 thin client running Ubuntu Server 24.04 without a GUI.

It started as a way to get my own DNS and VPN at home. I also use it to test my own utilities and try things out.

## Network

```
Internet → main router ~ Wi-Fi ~ second router (bridge) → server
```

The main router is in another room, and I didn't feel like running a cable through the apartment. A second router picks up the Wi-Fi and feeds the server over Ethernet. My PS5 is plugged into it too.

## What's running

| Folder | Services | Ports |
|---|---|---|
| `pihole` | Pi-hole | 53, 8090 |
| `wg-easy` | WireGuard with a web UI | 51820/udp, 51821 |
| `npm` | Nginx Proxy Manager | 80, 443, 81 |
| `core` | Vaultwarden, Unbound, Watchtower | 8082, 5335 |
| `monitoring` | Grafana, Prometheus, node-exporter | 3002, 9090 |
| `dozzle` | container logs | 8088 |
| `filebrowser` | file storage | 8085 |

VPN clients go through Pi-hole, so ad blocking works outside the house as well.

## Setup

Every service has its own folder and runs separately:

```bash
cd services/pihole
cp .env.example .env   # fill in your values
docker compose up -d
```

Only `pihole` and `wg-easy` need a `.env`. Before starting `core`, create the Vaultwarden volume:

```bash
docker volume create vaultwarden-data
```
