# monitoring/ — Uptime Kuma  [Phase 9]

Watchdog für „Monate weg": überwacht alle Sites + Kamera-Dienst und schickt Push (Telegram/E-Mail) bei Ausfall.

## Geplant
- `uptime-kuma`-Container auf dem Pi (nur via Tailscale erreichbar).
- Monitore: HTTP-Checks der WP-Container, TCP-Check Kamera-RTSP, Ping Pi.
- Benachrichtigung: Telegram-Bot oder SMTP (Mailpit ist nur lokal — für echte Mails externen SMTP nutzen).
