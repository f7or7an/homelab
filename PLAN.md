# Homelab-Plan v3: Pi-5-Server für flora-hortus-home + WordPress + Kameras

> Stand: 2026-06-17 · Server: Raspberry Pi 5 **flora-pi** (`192.168.1.235`, Debian 13, aarch64, 8 GB, SD 512 GB, SSD später)
> Router: TP-Link **Archer MR600** · Gateway `192.168.1.1` = **Starlink** · Domains unter **flow-tech.org**
> Standort A = Pi/Starlink/Kameras/Garten · Standort B = Garten 50 km entfernt

## Architektur-Entscheidungen (verbindlich)
1. **Drei getrennte Repos, ein Pi, ein Sicherheitskonzept:**
   - **`flora-hortus-home`** = Smart-Home-App (NestJS + Mantine + ESP32 + Sizing/Regel-Engine + **neues Kamera-Modul**). **Bleibt local-first, KEIN Cloudflare.**
   - **`homelab`** (dieses Repo) = Hosting/Infra: WordPress, Kamera-Infra, Pi-Setup, Tailscale, Backup, Monitoring, **Security-Konzept (Quelle der Wahrheit)**. **KEIN Cloudflare.**
   - **separates privates Repo (du)** = individuelle **Cloudflare**-Konfiguration, Netzwerk-Doku, Pflege. Cloudflare existiert **nur dort**.
2. **Kein öffentliches Exposing aus flora/homelab.** Fernzugriff ausschließlich **privat via Tailscale/WireGuard** (WireGuard ist auch flora's dokumentierter Weg). „Bombensicher" = nichts hört nach außen; alles im privaten Tailnet.
3. **WordPress = separate Hosting-Last** (eigenes Docker-Netz), nicht Teil des Smart-Home-UI.
4. **Standort B → Mini-Gateway + Tailscale:** lokaler MQTT-Broker an B wird zum Pi an A gebridged. ESP32s reden lokal; Transport verschlüsselt.
5. **Kameras = neues flora-Modul** (Server-Endpunkte + „Kameras"-Seite im WebUI + DB-Entitäten), gespeist von go2rtc/Recorder-Infra (in homelab).
6. **flora-Persistenz = Postgres/TimescaleDB** (eigener Container), getrennt von WordPress' MariaDB.

## 1. Zieltopologie

```
                      Internet (Starlink, CGNAT — keine öffentliche IP)
                                      │
                         Tailscale (WireGuard-Mesh, privat)
                 SSH · flora-WebUI · WordPress · phpMyAdmin · MQTT · Kamera-UI
                                      │
                          Raspberry Pi 5 "flora-pi" (Standort A) — Docker, 24/7
   ┌──────────────┬───────────────┬──────────────┬───────────────┬──────────────┐
   flora-server   flora-webui     TimescaleDB     mosquitto       go2rtc+Recorder
   (NestJS:3000)  (Mantine)       (flora-Daten)   (MQTT, privat)  (Kamera-Engine)
   3× WordPress + MariaDB · phpMyAdmin/Mailpit (privat) · Uptime-Kuma · tailscale
                                      │ RTSP (nur LAN)        │ MQTT-Bridge (Tailscale)
                          Tapo-Kameras (isoliert, kein WAN)   Standort B: Mini-Gateway + ESP32s
```
*(Optionaler öffentlicher Zugang läuft separat über dein Cloudflare-Repo und ist hier bewusst nicht enthalten.)*

## 2. Repos & Verantwortung
| Repo | Inhalt |
|---|---|
| **flora-hortus-home** | flora-server, flora-webui, shared, firmware, Kamera-Modul (neu), TimescaleDB. Local-first. |
| **homelab** | WordPress-Stacks, Kamera-Infra (go2rtc/Recorder/Pruner), pi-setup, backup, monitoring, Tailscale, Security-Doku. |
| **(privat, du)** | Cloudflare, Netzwerk-Doku, Pflege. |

## 3. Pi 5 — Betrieb beider Stacks
- **Container-Ziel:** flora-server, flora-webui, timescaledb, mosquitto, go2rtc, recorder, pruner, 3× (wordpress+mariadb), phpmyadmin, mailpit, tailscale, uptime-kuma.
- **RAM 8 GB reicht**; Flaschenhals ist die **SD-Karte** (TimescaleDB + 3× MariaDB + Kamera-Aufnahme). **SSD-Nachrüstung priorisiert**; Kamera-KI (Frigate/Hailo) erst nach SSD.
- Alle Images arm64-fähig ✅.

## 4. Netzwerk & Sicherheit
- **Privat (Tailscale):** SSH, flora-WebUI, WordPress, phpMyAdmin, MQTT (1883), DBs. Nichts öffentlich.
- **Kamera-Isolation (Phase 6):** `192.168.1.1` = Starlink (kaum Firewall) → Isolation über **MR600** (Kamera-MAC kein WAN; ggf. Umkabelung Starlink→MR600→Switch→Pi/Kamera). Nur der Pi liest RTSP.
- **Pi-Härtung:** key-based SSH (eingerichtet), Passwort-Login abschalten, `ufw` (nur Tailnet/LAN), `fail2ban`, `unattended-upgrades`. flora-JWT + MQTT-TLS/ACL aktivieren.

## 5. flora-Integration (App-seitig)
- **TimescaleDB:** `DATABASE_URL` setzen → Postgres-Repos statt Datei-Store. Eigener Container + Volume + Backup.
- **Kamera-Modul (Spec):** NestJS-`cameras`-Modul (Entitäten Kamera mit RTSP-URL/Standort/Retention; Endpunkte Liste/Live/Aufnahmen) spricht mit go2rtc; „Kameras"-Seite im WebUI (WebRTC-Live + Wiedergabe), i18n DE/EN. SD-Zugriff der Tapo TC65 best effort via `pytapo`, sonst Server-Mitschnitt.
- **Standorte:** A & B als zwei Gärten/Standort-Einträge; Geräte-Routing je Standort über MQTT + B-Gateway-Bridge.

## 6. WordPress (homelab)
- 3 Sites lokal auf gepinnte Images migriert (`mariadb:12.2`, `wordpress:php8.3-apache`), Secrets in `.env`.
- Fernzugriff privat via Tailscale. Dogado-Deploy für Live-Gang (`docs/deploy-dogado.md`).

## 7. Updates / Monitoring / Backup
- OS: `unattended-upgrades`. Container: gepinnt + Watchtower/Renovate im Fenster.
- **Uptime Kuma** überwacht beide Stacks (WP, flora, Kamera-RTSP, MQTT) + ntfy-Push (flora nutzt ntfy bereits).
- **Backup:** nächtlich `pg_dump` (flora) + `mysqldump` (WP) + `wp-content` → lokal **+ Offsite** (rclone).

## 8. Phasen
| Phase | Inhalt | Status |
|---|---|---|
| 0 | Analyse beider Repos, Entscheidungen | ✅ |
| 3a | homelab: WordPress-Refactor lokal | ✅ |
| B | homelab + flora auf GitHub (f7or7an) | flora ✅ / homelab-Push offen (dein Terminal) |
| C/1 | Pi: key-based SSH | ✅ eingerichtet |
| 1–2 | Pi härten (Passwort-Login aus, ufw, fail2ban, unattended-upgrades) + Docker + Tailscale | nächster Schritt |
| 4 | WordPress + flora-Stack auf Pi (TimescaleDB) | offen |
| 6 | Netz/Kamera-Isolation (MR600) | offen |
| 7 | go2rtc/Recorder/Pruner + flora-Kamera-Modul | offen |
| 8 | Standort-B-Gateway + MQTT-Bridge | offen |
| 9 | Monitoring + Backup + Offsite | offen |
| 10 | Dogado-Deploy | offen |
| später | Kamera-KI (nach SSD) | offen |

## 9. Offene Punkte
1. homelab-Push (leeres privates Repo + `git push` in deinem Terminal).
2. Standort-B-Gateway: welche Hardware (Pi Zero 2 W / weiterer Pi)?
3. Offsite-Backup-Ziel (z. B. Backblaze B2).
4. MR600: Management-IP/Modus für Kamera-Isolation.
