# Homelab-Plan v2: Pi-5-Server für flora-hortus-home + WordPress + Kameras

> Stand: 2026-06-17 · Server: Raspberry Pi 5 (`192.168.1.235`, SD 512 GB, SSD später)
> Domain: **flow-tech.org** · Router: TP-Link **Archer MR600** · Gateway `192.168.1.1` = **Starlink**
> Standort A = Pi/Starlink/Kameras/Garten · Standort B = Garten 50 km entfernt

## Architektur-Entscheidungen (verbindlich)
1. **Zwei Repos, ein Pi, ein Sicherheitskonzept** — kein Code-Merge:
   - **`homelab`** (dieses Repo) = Infra/Hosting: WordPress, Kamera-Infra, Cloudflare-Tunnel, Tailscale, Pi-Setup, Backup, Monitoring, **Security-Konzept (Quelle der Wahrheit)**.
   - **`flora-hortus-home`** = Smart-Home-App (NestJS-Server + Mantine-WebUI + ESP32-Firmware + Sizing/Regel-Engine + **neues Kamera-Modul**).
2. **WordPress = separate Hosting-Last** (eigenes Docker-Netz, eigener öffentlicher Zugang), nicht Teil des Smart-Home-UI.
3. **Zwei Sicherheitsebenen:**
   - **Öffentlich (Browser) via Cloudflare Tunnel + Access (E-Mail + MFA):** flora-WebUI, 3 WordPress-Editoren, Kamera-UI. Origins bleiben `localhost`-gebunden (kein offener Port, nur ausgehender Tunnel) + flora-JWT als zweite Tür.
   - **Privat, nur via Tailscale:** MQTT-Broker, SSH, phpMyAdmin, direkte DB. Niemals öffentlich.
4. **Standort B → Mini-Gateway + Tailscale:** kleines Gerät an B im Tailnet, lokaler MQTT-Broker an B wird zum Pi an A gebridged. ESP32s reden lokal; der Tunnel ist verschlüsselt.
5. **Kameras = neues flora-Modul** (Server-Endpunkte + „Kameras"-Seite im WebUI + DB-Entitäten), gespeist von einer go2rtc/Recorder-Infra.
6. **flora-Persistenz = Postgres/TimescaleDB** (eigener Container), getrennt von WordPress' MariaDB.

## 1. Zieltopologie

```
                      Internet (Starlink, CGNAT — keine öffentliche IP)
                                      │
        ┌─────────────────────────────┴──────────────────────────────┐
        │ Cloudflare Tunnel (cloudflared)  +  Access (E-Mail + MFA)    │  ← nur Web-UIs
        │   ft/vp/oksug.flow-tech.org · app.flow-tech.org · cam.…      │
        │ Tailscale (WireGuard-Mesh)                                   │  ← SSH, MQTT, DB, Admin
        └─────────────────────────────┬──────────────────────────────┘
                          Raspberry Pi 5 (Standort A) — Docker, 24/7
   ┌──────────────┬───────────────┬──────────────┬───────────────┬──────────────┐
   flora-server   flora-webui     TimescaleDB     mosquitto       go2rtc+Recorder
   (NestJS:3000)  (Mantine)       (flora-Daten)   (MQTT, privat)  (Kamera-Engine)
   3× WordPress + MariaDB · phpMyAdmin/Mailpit (privat) · Uptime-Kuma · cloudflared · tailscale
                                      │ RTSP (nur LAN)        │ MQTT-Bridge (Tailscale)
                          Tapo-Kameras (isoliert, kein WAN)   Standort B: Mini-Gateway + ESP32s
```

## 2. Repos & Verantwortung
| Repo | Inhalt | Deploy |
|---|---|---|
| **homelab** | WordPress-Stacks, Kamera-Infra (go2rtc/Recorder/Pruner), cloudflared, Tailscale-Setup, pi-setup, backup, monitoring, Security-Doku | `infra`-Ebene |
| **flora-hortus-home** | flora-server, flora-webui, shared, firmware, **cameras-Modul** (neu), TimescaleDB-Anbindung | App-Ebene |

Gemeinsame Klammer: **dieses PLAN.md + ein gemeinsames Docker-Compose-Overlay auf dem Pi**, das beide Stacks startet, plus das eine Sicherheitskonzept.

## 3. Pi 5 — Betrieb beider Stacks
- **Container-Inventar (Ziel):** flora-server, flora-webui, timescaledb, mosquitto, go2rtc, recorder, pruner, 3× (wordpress+mariadb), phpmyadmin, mailpit, cloudflared, tailscale, uptime-kuma.
- **⚠️ Ressourcen:** TimescaleDB + 3× MariaDB + Kamera-Aufnahme/Transcoding ist für eine **SD-Karte** grenzwertig. Start auf SD ok, **SSD-Nachrüstung priorisiert** (Aufnahmen + DBs auf SSD). Kamera-KI (Frigate/Hailo) erst nach SSD.
- Alle Images arm64-fähig ✅.

## 4. Netzwerk & Sicherheit
- **Öffentlich (Cloudflare):** nur Web-UIs, je Host eigene Access-Policy (nur deine E-Mail, MFA). flora-Origin & WP hören `127.0.0.1`, erreichbar nur durch cloudflared.
- **Privat (Tailscale):** SSH, MQTT (1883), phpMyAdmin, Postgres, MariaDB. Standort-B-Gateway ist Tailnet-Node.
- **Kamera-Isolation (Phase 6):** `192.168.1.1` = Starlink (kaum Firewall) → Isolation über **MR600** (Kamera-MAC kein WAN; ggf. Umkabelung Starlink→MR600→Switch→Pi/Kamera). Nur der Pi liest RTSP.
- **flora-Härtung übernehmen/erweitern:** JWT (vorhanden) + Cloudflare Access davor; MQTT-TLS+ACL aktivieren (flora P6-Lücke); kein anonymes mosquitto in Prod.

## 5. flora-Integration (App-seitige Arbeit)
- **TimescaleDB:** `DATABASE_URL` setzen → flora nutzt Postgres-Repos (statt Datei-Store). Eigener Container + Volume + Backup.
- **Kamera-Modul (Spec):**
  - Server: `cameras`-Modul (NestJS) — Entitäten Kamera (RTSP-URL, Standort, Retention-GB/Std), Endpunkte (Liste, Live-URL, Aufnahmen, Einstellungen); spricht mit go2rtc.
  - WebUI: „Kameras"-Seite (Live-Kacheln via go2rtc WebRTC/MSE + Wiedergabe der Segmente). i18n DE/EN.
  - Infra (homelab): go2rtc (Ingest+WebRTC), Recorder (segmentierte mp4), Pruner (GB/Stunden-Retention). Frigate-kompatibel für spätere KI.
  - SD-Zugriff der Tapo TC65: best effort via `pytapo` (Port 8800); sonst Server-Mitschnitt als verlässliche Quelle.
- **Standorte:** flora kennt „1 Standort/Garten" + mehrere Gärten → Standort A & B als zwei Gärten/Standort-Einträge. **Neu:** Geräte-Routing je Standort über MQTT-Topics + B-Gateway-Bridge.

## 6. WordPress (homelab)
- 3 Sites (`ft/vp/oksug.flow-tech.org`) via Cloudflare Tunnel + Access. Lokal bereits auf gepinnte Images migriert (`mariadb:12.2`, `wordpress:php8.3-apache`), Secrets in `.env`.
- Dogado-Deploy-Workflow für Live-Gang (siehe `docs/deploy-dogado.md`).

## 7. Updates / Monitoring / Backup
- OS: `unattended-upgrades`. Container: gepinnt + Watchtower/Renovate im Fenster.
- **Uptime Kuma** überwacht beide Stacks (WP, flora, Kamera-RTSP, MQTT) + ntfy/Push (flora nutzt ntfy bereits — gemeinsam nutzen).
- **Backup:** nächtlich `pg_dump` (flora/Timescale) + `mysqldump` (WP) + `wp-content` + flora-Datei-Store/Configs → lokal **+ Offsite** (rclone). Für „Monate weg" kritisch.

## 8. Phasen
| Phase | Inhalt | Status |
|---|---|---|
| 0 | Analyse beider Repos, Entscheidungen | ✅ |
| 3a | homelab: WordPress-Refactor lokal | ✅ |
| B | homelab + flora auf GitHub (f7or7an) | offen — homelab-Push ausstehend |
| 1–2 | Pi härten + Docker + Tailscale | offen |
| 4 | WordPress + flora-Stack auf Pi (TimescaleDB) | offen |
| 5 | Cloudflare Tunnel + Access (Web-UIs) | offen |
| 6 | Netz/Kamera-Isolation (MR600) | offen |
| 7 | go2rtc/Recorder/Pruner + flora-Kamera-Modul | offen |
| 8 | Standort-B-Gateway + MQTT-Bridge | offen |
| 9 | Monitoring + Backup + Offsite | offen |
| 10 | Dogado-Deploy | offen |
| später | Kamera-KI (Frigate/Hailo, nach SSD) | offen |

## 9. Offene Punkte
1. Cloudflare-Account/Zone `flow-tech.org` aktiv?
2. GitHub: leeres privates `homelab`-Repo anlegen (für Push) — gh CLI nicht installiert.
3. Pi-SSH-Zugang: in Raspberry-Pi-Imager gesetzter User/Passwort?
4. Standort-B-Gateway: welche Hardware (Pi Zero 2 W / weiterer Pi)?
5. Offsite-Backup-Ziel (z. B. Backblaze B2).
6. MR600: Management-IP/Modus für Kamera-Isolation.
