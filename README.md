# homelab

Reproduzierbarer Heim-Server: 3 WordPress-Editoren, Tapo-Kamera-Stack und sicherer Fernzugriff —
entwickelt lokal (dieser PC), produktiv auf dem **Raspberry Pi 5** (`192.168.1.235`).

> **Privates Repo.** Secrets liegen ausschließlich in `.env` (gitignored). Im Repo nur `.env.example`.

Vollständiger Bauplan & Begründungen: **[PLAN.md](PLAN.md)**

## Aufbau

```
sites/        3 WordPress-Instanzen (je wordpress + mariadb)  → flowtech, vogelperspektive, oksug
shared/       phpMyAdmin + Mailpit (nur intern, 127.0.0.1)
tunnel/       Cloudflare Tunnel (öffentlicher Zugriff auf die Editoren)  [Phase 5]
cameras/      go2rtc Live + Recorder + Retention-Pruner  [Phase 7]
monitoring/   Uptime Kuma (Watchdog + Push)  [Phase 9]
pi-setup/     Pi-Härtung, Docker, Tailscale, Auto-Updates  [Phase 1–2]
backup/       DB-Dumps + wp-content + Offsite  [Phase 9]
docs/         Dogado-Deploy, Kamera-Onboarding, Runbook
```

## Lokaler Start (dieser PC)

Einmalig das gemeinsame Docker-Netz anlegen:

```powershell
docker network create websites
```

Pro Site `.env` aus `.env.example` erstellen (lokal sind bereits passende `.env` mit den
bestehenden Zugangsdaten vorhanden, damit die vorhandenen Volumes nahtlos weiterlaufen):

```powershell
# Altes Setup aus C:\websites stoppen, damit keine Namens-/Port-Kollision entsteht:
#   docker compose -f C:\websites\flowtech\docker-compose.yml down   (analog für die anderen)

docker compose -f shared/compose.yml up -d
docker compose -f sites/flowtech/compose.yml up -d
docker compose -f sites/vogelperspektive/compose.yml up -d
docker compose -f sites/oksug/compose.yml up -d
```

| Site | lokal | später öffentlich (Phase 5) |
|---|---|---|
| flowtech | http://localhost:8080 | https://ft.flow-tech.org |
| vogelperspektive | http://localhost:8082 | https://vp.flow-tech.org |
| oksug | http://localhost:8083 | https://oksug.flow-tech.org |
| phpMyAdmin | http://localhost:8081 | — (nur via Tailscale) |
| Mailpit | http://localhost:8025 | — (nur via Tailscale) |

## Wichtige Konventionen

- **Images sind gepinnt** (`mariadb:12.2`, `wordpress:php8.3-apache`) — kein blindes `:latest`.
- Vor dem Produktivgang auf dem Pi werden **alle Passwörter rotiert** (frischer Import). Die lokalen
  `.env` enthalten bewusst noch die alten Entwicklungs-Zugangsdaten für nahtlose Volume-Kompatibilität.
- `WP_BIND` lokal `0.0.0.0`, auf dem Pi `127.0.0.1` (Veröffentlichung nur über den Tunnel).
