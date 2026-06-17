# Runbook — „Was tun wenn …"

## Eine Site ist down
1. Via Tailscale auf den Pi (SSH).
2. `docker compose -f sites/<site>/compose.yml ps` / `logs`.
3. `docker compose -f sites/<site>/compose.yml up -d` (restart: unless-stopped greift normalerweise automatisch).

## DB startet nicht nach Update
- Image-Tag prüfen — niemals MariaDB-Major **downgraden** (Volume ist versionsabhängig, aktuell 12.2).

## Fernzugriff (Tailscale) funktioniert nicht
- `tailscale status` auf dem Pi; Tailnet-Verbindung des Clients prüfen; Starlink-Internet prüfen.

## Kamera kein Bild
- RTSP testen (`ffprobe …`); Kamera-Strom/LAN; ggf. Internet-Sperre kurz prüfen (Firmware).

## Restore aus Backup
- Siehe `backup/README.md` (DB-Dump einspielen + wp-content zurück).

## Wichtig bei Abwesenheit
- Uptime Kuma muss Push liefern. Vor Abreise: alle Monitore grün, Backup+Offsite getestet.
