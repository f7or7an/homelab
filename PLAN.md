# Homelab-Plan: Pi-5-Server, WordPress-Editoren & Tapo-Kameras

> Stand: 2026-06-17 · Ziel-Server: Raspberry Pi 5 (`192.168.1.235`, SD 512 GB, SSD später) · Dev-Maschine: dieser PC (`192.168.1.250`)
> Domain: **flow-tech.org** (Hosts: ft/vp/oksug) · Router: TP-Link **Archer MR600** · Gateway `192.168.1.1` = **Starlink**

---

## 0. Leitprinzipien
1. **Pi 5 = einziger Produktionsserver** (24/7). PC ist nur Dev-/Analysemaschine.
2. **Zwei Zugangsebenen:** öffentlich = nur Editoren via **Cloudflare Tunnel + Access** (Login-Gate). Admin (SSH, phpMyAdmin, Kamera-UI) = nur via **Tailscale**.
3. **Kein Port-Forwarding** (Starlink CGNAT) — alles ausgehend über Tunnel.
4. **Secrets nie ins Git** (`.env` gitignored, Repo privat).
5. **Reproduzierbar** aus Repo + Backups. **Updates kontrolliert.** **Beobachtbar aus der Ferne** (Uptime Kuma + Push).

## 1. Netzwerk & Sicherheit

### 1.1 Ist-Zustand (gemessen + korrigiert)
- Flaches Netz `192.168.1.0/24`. **Gateway `192.168.1.1` = Starlink-Router** (Web-UI dort zeigt Starlink).
- TP-Link **Archer MR600**: hängt laut Topologie hinter dem Switch und liefert ein zweites Netz / dient als AP. Dev-PC, Pi und Kamera sind aber alle im **Starlink-Netz** `192.168.1.0/24`.
- Pi 5 `.235` (SSH offen), Tapo TC65 `.103` (443+8800 offen, RTSP 554 zu), PC `.250`.

### 1.2 ⚠️ Konsequenz der Starlink-Korrektur (Kamera-Isolation)
Der **Starlink-Standardrouter hat praktisch keine Firewall-/Geräte-Block-Funktionen** — man kann der Kamera dort den Internetzugang nicht sauber sperren. Der **Archer MR600** kann das (MAC-basierte Zugriffssteuerung / Blacklist), hat aber kein echtes VLAN.

**Empfohlene Ziel-Topologie für Isolation (Phase 6):**
- Starlink → **MR600 (WAN-Port)** → Switch → Pi + Kamera(s).
- Dann ist der **MR600 das Gateway** für Kamera & Server und macht NAT + Zugriffssteuerung.
- Kamera: feste IP + **Internet via MR600-Blacklist sperren** (Cloud-Phone-Home aus), nur Pi greift lokal per RTSP zu.
- Alternativ minimal (ohne Umkabeln): Kamera bleibt im Starlink-Netz, Isolation nur „so gut es geht" — schwächer. → Beim Umsetzen entscheiden.
- **Offene Aktion:** Management-IP des MR600 finden (eigenes Subnetz, z. B. `192.168.0.1`?) und Modus klären (Router vs. AP).

### 1.3 Risiko-Hinweis Tapo
Consumer-Tapo telefoniert in die Hersteller-Cloud und hatte CVEs → Internet sperren + nur lokal + Firmware aktuell ist die zentrale Schutzmaßnahme.

## 2. Pi 5 — Grundinstallation & Härtung  → `pi-setup/`
- Eigener sudo-User, **SSH key-only** (Passwort aus), `ufw` (nur SSH aus LAN/Tailnet), `fail2ban`.
- `unattended-upgrades` (nur Security, Auto-Reboot-Fenster).
- Docker Engine + Compose v2 (alle Images arm64-fähig ✅).
- **Tailscale** auf Pi + Laptop + Handy (privater Admin-Zugang).
- **SD-Hinweis:** 512 GB schnelle Karte ok für Start; für 24/7-Dauerbetrieb (DB-Schreiblast, Kamera-Aufnahme) **SSD nachrüsten** — Aufnahmen ggf. von Anfang an auf separatem Storage.

## 3. WordPress: Migration PC → Pi + Absicherung  → `sites/`
- Secrets in `.env` (erledigt), Images gepinnt (`mariadb:12.2`, `wordpress:php8.3-apache`).
- Migration pro Site: `mysqldump` + `wp_data`-Volume (tar) → Pi → Restore → starten.
- **Auf dem Pi Passwörter rotieren** (frischer Import), `WP_BIND=127.0.0.1`.
- WP-Härtung: Auto-Security-Updates, kein „admin"-User, 2FA, Cloudflare Access davor.

## 4. Cloudflare Tunnel + Access  → `tunnel/`  [Phase 5]
- Domain-Zone `flow-tech.org` auf Cloudflare. `cloudflared`-Container auf dem Pi.
- Ingress: `ft.flow-tech.org → flowtech-wp:80`, `vp.flow-tech.org → vogelperspektive-wp:80`, `oksug.flow-tech.org → oksug-wp:80`.
- **Access-Policy** je Host: nur deine E-Mail (OTP/SSO). phpMyAdmin **nicht** veröffentlichen.
- ✅ **TLS:** Einstufige Hostnamen sind vom kostenlosen Universal SSL (`*.flow-tech.org`) gedeckt — kein ACM nötig.

## 5. Kamera-Stack (Tapo TC65)  → `cameras/`  [Phase 7]
- **RTSP einmalig in Tapo-App aktivieren** (Kamerakonto) → `rtsp://user:pass@192.168.1.103:554/stream1`.
- **go2rtc** (latenzarme Browser-Live-Ansicht) + **Recorder** (segmentierte mp4) + **Retention-Pruner** (einstellbar „X GB" / „5 Std").
- **SD-Zugriff best effort** via `pytapo` (Port 8800) — falls TC65/Firmware es zulässt; sonst ist der Server-Mitschnitt die verlässliche Quelle.
- **Frigate-kompatibel** gebaut → KI/Objekterkennung später (ggf. Hailo-8L) ohne Umbau.

## 6. Dogado-Deployment  → `docs/deploy-dogado.md`  [Phase 10]
- Live-Sites laufen bei Dogado (nicht durch den Tunnel). Theme/Code in Git; Vollmigration via All-in-One WP Migration / Duplicator oder `wp-cli`+SFTP.

## 7. Updates / Monitoring / Backup  → `monitoring/`, `backup/`  [Phase 9]
- OS: `unattended-upgrades`. Container: gepinnt + Watchtower/Renovate im Fenster. WP: Auto-Security.
- **Uptime Kuma** überwacht Sites + Kamera, Push bei Ausfall.
- Backup: nächtlich DB-Dumps + `wp-content` → lokal **+ Offsite** (rclone). Für „Monate weg" kritisch.

## 8. Phasen
| Phase | Inhalt | Status |
|---|---|---|
| 0 | Analyse, Domain, Modelle | ✅ erledigt |
| 3 | Repo-Gerüst + Compose-Refactor (lokal) | ✅ dieser Stand |
| 1–2 | Pi härten + Docker + Tailscale | offen |
| 4 | WordPress PC → Pi migrieren | offen |
| 5 | Cloudflare Tunnel + Access | offen |
| 6 | Netz-Topologie + Kamera-Isolation (MR600) | offen |
| 7 | Kamera-Stack go2rtc + Recorder + Pruner | offen |
| 8 | (best effort) pytapo SD-Zugriff | offen |
| 9 | Monitoring + Backup + Offsite | offen |
| 10 | Dogado-Deploy | offen |
| später | Frigate/KI | offen |

## 9. Offene Punkte
1. MR600: Management-IP + Modus (Router/AP); Ziel-Topologie für Isolation festlegen.
2. Cloudflare-Account vorhanden? Zone `flow-tech.org` dort aktiv?
3. ~~TLS-Tiefe~~ — entschieden: einstufige Hostnamen (kostenloses Universal SSL).
4. Offsite-Backup-Ziel (z. B. Backblaze B2).
