# homelab

Reproduzierbares Hosting/Infra-Repo für den **Raspberry Pi 5** (`flora-pi`, `192.168.1.235`):
3 WordPress-Editoren, Kamera-Infra und sicherer **privater** Fernzugriff (Tailscale).
Entwickelt lokal (dieser PC), produktiv auf dem Pi.

> **Privates Repo.** Secrets liegen ausschließlich in `.env` (gitignored). Im Repo nur `.env.example`.
> **Kein Cloudflare hier** — öffentlicher Zugriff/Cloudflare wird (falls überhaupt) in einem **separaten privaten Repo** verwaltet.
> Smart-Home-App liegt separat in **flora-hortus-home** (local-first, kein Cloudflare).

Vollständiger Bauplan & Begründungen: **[PLAN.md](PLAN.md)**

## Aufbau

```
sites/        3 WordPress-Instanzen (je wordpress + mariadb)  → flowtech, vogelperspektive, oksug
shared/       phpMyAdmin + Mailpit (nur intern, 127.0.0.1)
cameras/      go2rtc Live + Recorder + Retention-Pruner  [Phase 7, speist flora-Kamera-Modul]
monitoring/   Uptime Kuma (Watchdog + Push via ntfy)  [Phase 9]
pi-setup/     Pi-Härtung, Docker, Tailscale, Auto-Updates  [Phase 1–2]
backup/       DB-Dumps + wp-content + Offsite  [Phase 9]
docs/         Dogado-Deploy, Kamera-Onboarding, Runbook
```

## Lokaler Start (dieser PC)

Einmalig das gemeinsame Docker-Netz anlegen:

```powershell
docker network create websites
```

Pro Site liegt lokal eine `.env` (bestehende Dev-Zugangsdaten, damit die vorhandenen Volumes
nahtlos weiterlaufen); im Repo nur `.env.example`.

```powershell
docker compose -f shared/compose.yml up -d
docker compose -f sites/flowtech/compose.yml up -d
docker compose -f sites/vogelperspektive/compose.yml up -d
docker compose -f sites/oksug/compose.yml up -d
```

| Site | lokal | Fernzugriff |
|---|---|---|
| flowtech | http://localhost:8080 | privat via Tailscale |
| vogelperspektive | http://localhost:8082 | privat via Tailscale |
| oksug | http://localhost:8083 | privat via Tailscale |
| phpMyAdmin | http://localhost:8081 | privat via Tailscale |
| Mailpit | http://localhost:8025 | privat via Tailscale |

## Wichtige Konventionen

- **Images sind gepinnt** (`mariadb:12.2`, `wordpress:php8.3-apache`) — kein blindes `:latest`.
- Vor dem Produktivgang auf dem Pi werden **alle Passwörter rotiert** (frischer Import).
- `WP_BIND` lokal `0.0.0.0`; auf dem Pi `127.0.0.1` (Zugriff nur via Tailscale).
- **Kein** öffentlicher Zugang aus diesem Repo — bombensicher = Geräte/Web nur im privaten Tailnet.
