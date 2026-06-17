# homelab

Reproduzierbares Hosting/Infra-Repo für den **Raspberry Pi 5** (`flora-pi`, `192.168.1.235`):
3 WordPress-Editoren + Kamera-Infra. Entwickelt lokal (dieser PC), produktiv auf dem Pi.

> **Privates Repo.** Secrets nur in `.env` (gitignored); im Repo nur `.env.example`.
> **Kein Cloudflare-Code hier.** Der externe Zugriff auf die WordPress-Editoren (Cloudflare Tunnel + Access,
> **nur zugelassene Geräte**) wird im separaten privaten Repo **`firewall`** konfiguriert.
> Smart-Home-App liegt separat in **flora-hortus-home** (local-first, reines FOSS, keine Accounts).
> Aktueller Gesamtstatus & Wiedereinstieg: **[STATE.md](STATE.md)** · Bauplan: **[PLAN.md](PLAN.md)**

## Aufbau
```
sites/        3 WordPress-Instanzen (je wordpress + mariadb)  → flowtech, vogelperspektive, oksug
shared/       phpMyAdmin + Mailpit (nur intern, 127.0.0.1)
cameras/      go2rtc Live + Recorder + Retention-Pruner  [speist flora-Kamera-Modul]
monitoring/   Uptime Kuma + self-hosted ntfy  [Watchdog/Push]
pi-setup/     Pi-Härtung, Docker, Auto-Updates  [erledigt]
backup/       DB-Dumps + wp-content + Offsite
docs/         Dogado-Deploy, Kamera-Onboarding, Runbook
```

## Lokaler Start (dieser PC)
```powershell
docker network create websites
docker compose -f shared/compose.yml up -d
docker compose -f sites/flowtech/compose.yml up -d
docker compose -f sites/vogelperspektive/compose.yml up -d
docker compose -f sites/oksug/compose.yml up -d
```

| Dienst | lokal | extern |
|---|---|---|
| flowtech | http://localhost:8080 | Cloudflare Access (zugelassene Geräte) → `firewall`-Repo |
| vogelperspektive | http://localhost:8082 | Cloudflare Access (zugelassene Geräte) → `firewall`-Repo |
| oksug | http://localhost:8083 | Cloudflare Access (zugelassene Geräte) → `firewall`-Repo |
| phpMyAdmin | http://localhost:8081 | nur lokal / WireGuard |
| Mailpit | http://localhost:8025 | nur lokal / WireGuard |

## Push / Veröffentlichen (Auth nur im User-Terminal)
Leeres privates Repo `homelab` auf GitHub anlegen, dann:
```powershell
cd C:\Users\flori\source\repos\homelab   # Remote ist bereits gesetzt (f7or7an)
git push -u origin main
```

## Konventionen
- **Images gepinnt** (`mariadb:12.2`, `wordpress:php8.3-apache`) — kein blindes `:latest`.
- **Passwörter auf dem Pi rotieren** (frischer Import); lokal stehen Dev-Creds in `.env`.
- `WP_BIND` lokal `0.0.0.0`; auf dem Pi `127.0.0.1` (extern nur über cloudflared/Access).
- **Nur die WordPress-Editoren** sind (gated) extern erreichbar; flora/MQTT/DB/SSH niemals öffentlich.
