# tunnel/ — Cloudflare Tunnel + Access  [Phase 5]

Öffentlicher, login-geschützter Zugriff auf die WordPress-Editoren. Kein Port-Forwarding (Starlink CGNAT).

## Schritte (Kurz)
1. Zone `flow-tech.org` bei Cloudflare aktiv (Nameserver auf Cloudflare).
2. Tunnel anlegen (`cloudflared tunnel create homelab`) → Credentials-JSON nach `tunnel/credentials/` (gitignored).
3. `config.yml` aus `config.example.yml` ableiten, Tunnel-ID + Credentials-Pfad eintragen.
4. `cloudflared`-Container auf dem Pi (im `websites`-Netz) starten.
5. **Cloudflare Access**: pro Hostname eine Policy „Allow → Emails: deine@mail" mit E-Mail-OTP/SSO.

## TLS / Subdomains — entschieden: einstufig
Hostnamen: `ft.flow-tech.org`, `vp.flow-tech.org`, `oksug.flow-tech.org` (Kamera später `cam.flow-tech.org`).
Diese liegen eine Ebene unter der Zone und sind vom kostenlosen **Universal SSL** (`*.flow-tech.org`) gedeckt — kein ACM nötig.
