# STATE — Kontinuitäts-Übersicht (für neue Sessions)

> Stand: 2026-06-18. Diese Datei fasst zusammen, was erledigt ist und wo es weitergeht.
> Drei Repos auf GitHub-User **f7or7an**: `flora-hortus-home`, `homelab`, `firewall`.

## Big Picture
- **Pi 5 „flora-pi"** (`192.168.1.235`, Debian 13, aarch64, 8 GB, SD 512 GB) = einziger Produktionsserver, Standort A (Starlink, CGNAT).
- **flora-hortus-home** = Smart-Home/Garten-App (NestJS+Mantine+ESP32). Local-first, **reines FOSS, keine Accounts**. Kameras werden neues flora-Modul. Persistenz: Postgres/TimescaleDB. Fernzugriff später via **self-hosted WireGuard**.
- **homelab** (dieses Repo) = WordPress-Hosting + Kamera-Infra + Pi-Setup + Backup + Monitoring. FOSS.
- **firewall** = privates Repo: **Cloudflare** (WordPress-Editoren extern nur für zugelassene Geräte via Access), **MR600/ufw**-Regeln, WireGuard-Configs, Netz-Doku.
- **Cloudflare nur für WordPress-Editoren**, nicht für flora. WireGuard (FOSS) für flora-Remote wegen Starlink-CGNAT über den **Dogado-vServer** als öffentlichen Hub (bestehender Account, kein neuer Login).

## Erledigt ✅
- **WordPress lokal refactored** (homelab/sites/*): Secrets in `.env` (gitignored), Images gepinnt (`mariadb:12.2`, `wordpress:php8.3-apache`). Läuft lokal auf diesem PC (8080/8082/8083), Daten in den Volumes erhalten.
- **DB-Sicherungen** in `backup/dumps/` (flowtech 22 Tabellen, vogelperspektive 30, oksug leer/0).
- **Pi gehärtet (Phase 1–2):** key-based SSH (`C:\Users\flori\.ssh\homelab_pi`, User `adm-fveit`), **Passwort-/Root-Login aus**, **ufw** (SSH nur LAN), **fail2ban**, **unattended-upgrades**, **Docker 29.5 + Compose v5.1**. Tailscale wieder entfernt (Account-Pflicht, vom User abgelehnt).
- **WordPress läuft auf dem Pi** (`~/homelab`, 3 Sites + shared, alle `unless-stopped`, Docker boot-enabled). Daten migriert & verifiziert (flowtech 22 Tabellen, vogelperspektive 30, oksug leer). **Passwörter rotiert** → `~/homelab/PROD-CREDENTIALS.txt` (chmod 600) auf dem Pi. Binding `127.0.0.1`. siteurl noch `192.168.1.108` → wird in Schritt 3 per `wp search-replace` gesetzt. (`~/homelab` auf dem Pi ist aktuell nur kopiert, kein git-Clone — nach dem Push optional klonen.)

## Offen / Nächste Schritte (Reihenfolge)
1. **Push & Veröffentlichen aller Repos** (Auth nur im User-Terminal möglich; siehe README).
2. ✅ **WordPress auf den Pi** erledigt. Rest: **siteurl/home auf echte Hostnamen** setzen (zusammen mit Schritt 3).
3. **Cloudflare + Dogado** (firewall-Repo): cloudflared + Access, sodass die Editoren nur von zugelassenen Geräten extern erreichbar sind.
4. Kamera-Isolation am MR600; flora-Stack (TimescaleDB) auf den Pi; go2rtc + flora-Kamera-Modul; Standort-B-WireGuard-Gateway; Monitoring/Backup/Offsite.

## Zugänge / Referenzen
- Pi-SSH-Key: `C:\Users\flori\.ssh\homelab_pi` (key-only). Details/Passwort: Memory `pi-server`.
- Entscheidungen: Memory `architecture-decisions`.
- Lokale Dev-`.env` der Sites enthalten die bestehenden Dev-Passwörter (gitignored).
