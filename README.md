# homelab

Docker Compose configs for my home server, a Fujitsu Futro S720 thin client running Ubuntu Server 24.04 without a GUI.

It started as a way to get my own DNS and VPN at home. I also use it to test my own utilities and try things out.

## Network

```
Internet → main router ~ Wi-Fi ~ second router (bridge) → server
```

The main router is in another room, and I didn't feel like running a cable through the apartment. A second router picks up the Wi-Fi and feeds the server over Ethernet. My PS5 is plugged into it too.

For remote access I use Tailscale, installed directly on the host. It also points my phone at Pi-hole, so ads are blocked on mobile data as well.

## What's running

| Folder | Services | Ports |
|---|---|---|
| `pihole` | Pi-hole | 53, 8090 |
| `npm` | Nginx Proxy Manager | 80, 443, 81 |
| `core` | Vaultwarden, Unbound, Watchtower | 8082, 5335 |
| `monitoring` | Grafana, Prometheus, node-exporter | 3002, 9090 |
| `dozzle` | container logs | 8088 |
| `filebrowser` | file storage | 8085 |

## Setup

Every service has its own folder and runs separately:

```bash
cd services/pihole
cp .env.example .env   # fill in your values
docker compose up -d
```

Only `pihole` needs a `.env`. Before starting `core`, create the Vaultwarden volume:

```bash
docker volume create vaultwarden-data
```

## Troubleshooting

**VPN unreachable from outside.** I started with wg-easy. The WAN address on my router was `10.x.x.x` and didn't match my public IP, so I'm behind the provider's NAT and port forwarding can't work. Switched to Tailscale.

**wg-easy web UI had no password.** `docker inspect` showed the variable was named `- PASSWORD_HASH`: a stray dash in the compose file. The app ignored it and ran without a login.

**Config folder "missing".** The volume was set to `~/.wg-easy`, but the container had been started with `sudo`, so `~` meant `/root`. Absolute paths are safer here.

**Pi-hole rejected my password.** Pi-hole v6 ignores `WEBPASSWORD`. The new variable is `FTLCONF_webserver_api_password`.
