# Homelab-Plan v4: Pi-5-Server für flora-hortus-home + WordPress + Kameras

> Stand: 2026-06-18 · Server: Raspberry Pi 5 **flora-pi** (`192.168.1.235`, Debian 13, aarch64, 8 GB, SD 512 GB, SSD später)
> Router: TP-Link **Archer MR600** · Gateway `192.168.1.1` = **Starlink** (CGNAT) · Domains unter **flow-tech.org**
> Standort A = Pi/Starlink/Kameras/Garten · Standort B = Garten 50 km entfernt

## Architektur-Entscheidungen (verbindlich)
1. **Drei Repos, ein Pi, ein Sicherheitskonzept:**
   - **`flora-hortus-home`** = Smart-Home/Garten-App. **Local-first, reines FOSS, KEINE Accounts/Logins.** Kameras = neues flora-Modul. Persistenz Postgres/TimescaleDB. Fernzugriff (später) via **self-hosted WireGuard**.
   - **`homelab`** (dieses Repo) = WordPress-Hosting + Kamera-Infra + Pi-Setup + Backup + Monitoring. FOSS.
   - **`firewall`** (privat) = **Cloudflare** (WordPress-Editoren extern, nur zugelassene Geräte via Access), **MR600/ufw**-Regeln, **WireGuard**-Configs, Netz-Doku/Pflege.
2. **Zwei Fernzugriffs-Wege, bewusst getrennt:**
   - **WordPress-Editoren:** extern erreichbar via **Cloudflare Tunnel + Access** — **nur zugelassene Geräte/Identitäten**. Konfiguration im `firewall`-Repo (nicht in homelab/flora).
   - **flora-Steuerung:** bleibt privat, **self-hosted WireGuard** (FOSS, kein Account). Wegen Starlink-CGNAT über den **Dogado-vServer** als öffentlichen WireGuard-Hub (bestehender Account, kein neuer Login).
3. **WordPress = separate Hosting-Last** (eigenes Docker-Netz), nicht Teil des flora-UI.
4. **Standort B → Mini-Gateway + WireGuard:** lokaler MQTT-Broker an B wird zum Pi an A gebridged (verschlüsselt).
5. **flora-Persistenz = Postgres/TimescaleDB** (eigener Container), getrennt von WordPress' MariaDB. Push-Notifs via **self-hosted ntfy** (kein ntfy.sh).

## 1. Zieltopologie
```
                      Internet (Starlink, CGNAT — keine öffentliche IP)
            ┌──────────────────────────────┴───────────────────────────────┐
   Cloudflare Tunnel + Access                        self-hosted WireGuard (FOSS)
   (nur WordPress-Editoren,                          Hub = Dogado-vServer
    nur zugelassene Geräte)                          (flora-Remote + Standort B)
            └──────────────────────────────┬───────────────────────────────┘
                          Raspberry Pi 5 "flora-pi" (Standort A) — Docker, 24/7
   ┌──────────────┬───────────────┬──────────────┬───────────────┬──────────────┐
   3× WordPress    flora-server    flora-webui     TimescaleDB     go2rtc+Recorder
   + MariaDB       (NestJS:3000)   (Mantine)       (flora-Daten)   (Kamera-Engine)
   + cloudflared   mosquitto (MQTT, lokal) · phpMyAdmin/Mailpit (lokal) · ntfy · Uptime-Kuma
                                      │ RTSP (nur LAN)        │ WireGuard-Bridge
                          Tapo-Kameras (isoliert, kein WAN)   Standort B: Gateway + ESP32s
```

## 2. Pi 5 — Betrieb beider Stacks
- **Container-Ziel:** 3× (wordpress+mariadb), cloudflared, flora-server, flora-webui, timescaledb, mosquitto, go2rtc, recorder, pruner, ntfy, phpmyadmin, mailpit, uptime-kuma. (WireGuard läuft als System-Dienst, nicht zwingend als Container.)
- **RAM 8 GB reicht**; Flaschenhals **SD-Karte** → **SSD-Nachrüstung priorisiert**; Kamera-KI (Frigate/Hailo) erst nach SSD.
- Alle Images arm64-fähig ✅.

## 3. Sicherheit
- **Pi gehärtet (erledigt):** key-based SSH, Passwort-/Root-Login aus, ufw (SSH nur LAN), fail2ban, unattended-upgrades.
- **WordPress extern:** ausschließlich hinter **Cloudflare Access** (zugelassene Geräte/Identitäten); Origins `127.0.0.1`-gebunden, nur via cloudflared (kein offener Port). WP-eigener Login + 2FA als zweite Tür.
- **flora/MQTT/DB/SSH:** nie öffentlich; Zugriff lokal bzw. via WireGuard.
- **Kamera-Isolation (firewall-Repo):** `192.168.1.1` = Starlink (kaum Firewall) → Isolation über **MR600** (Kamera-MAC kein WAN; ggf. Umkabelung Starlink→MR600→Switch→Pi/Kamera). Nur der Pi liest RTSP.

## 4. WordPress (homelab) — #2-Priorität
- Lokal bereits auf gepinnte Images migriert, Secrets in `.env`.
- **Auf den Pi bringen:** DB-Dumps (`backup/dumps/`) + `wp_data`-Volumes (ganzes `/var/www/html`) übertragen → auf dem Pi `docker compose up`. **Passwörter rotieren** (frische `.env` auf dem Pi).
- **Extern (firewall-Repo):** cloudflared auf dem Pi → `ft/vp/oksug.flow-tech.org`, Access-Policy „nur zugelassene Geräte". Dogado = Live-Hosting der fertigen Seiten (`docs/deploy-dogado.md`).

## 5. flora-Integration (App-seitig, FOSS)
- **TimescaleDB:** `DATABASE_URL` → Postgres-Repos. Eigener Container/Volume/Backup.
- **Kamera-Modul (Spec):** NestJS-`cameras`-Modul (Entitäten Kamera RTSP/Standort/Retention; Endpunkte Liste/Live/Aufnahmen) ↔ go2rtc; „Kameras"-Seite im WebUI (WebRTC-Live + Wiedergabe), i18n DE/EN. Tapo TC65 SD-Zugriff best effort via `pytapo`, sonst Server-Mitschnitt.
- **Standorte:** A & B als zwei Gärten/Standort-Einträge; Geräte-Routing je Standort über MQTT + B-Gateway (WireGuard-Bridge).
- **ntfy** self-hosted auf dem Pi.

## 6. Phasen
| Phase | Inhalt | Status |
|---|---|---|
| 0 | Analyse beider Repos, Entscheidungen | ✅ |
| 1 | Doku + Commit + Push + Veröffentlichen (Kontinuität) | in Arbeit |
| 2 | **WordPress fertig + auf dem Pi mit Container-Daten** | nächster Schritt |
| 3 | Cloudflare + Dogado: Editoren extern (zugelassene Geräte) | danach |
| — | Pi-Härtung + Docker | ✅ erledigt |
| 4 | Kamera-Isolation (MR600) | offen |
| 5 | flora-Stack (TimescaleDB) auf den Pi | offen |
| 6 | go2rtc/Recorder/Pruner + flora-Kamera-Modul | offen |
| 7 | Standort-B-WireGuard-Gateway + MQTT-Bridge | offen |
| 8 | self-hosted ntfy + Uptime-Kuma + Backup/Offsite | offen |
| später | Kamera-KI (nach SSD), flora P5/P6 | offen |

## 7. Offene Punkte
1. Push aller Repos (User-Terminal; siehe README/STATE).
2. Dogado-Produkt: echter vServer (root, UDP für WireGuard)? Für WG-Hub nötig.
3. Cloudflare-Account/Zone `flow-tech.org` aktiv + „zugelassene Geräte" definieren (firewall-Repo).
4. Standort-B-Gateway-Hardware; Offsite-Backup-Ziel; MR600-Management-IP/Modus.
