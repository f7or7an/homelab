# pi-setup/ — Pi 5 Härtung & Basis  [Phase 1–2]

Reihenfolge der Einrichtung auf dem Pi (`192.168.1.235`, Pi OS Lite 64-bit).

## Checkliste
1. **User & SSH**: eigener sudo-User, Public-Key hinterlegen, dann in `/etc/ssh/sshd_config`
   `PasswordAuthentication no`, `PermitRootLogin no`.
2. **Firewall**: `ufw default deny incoming` / `allow outgoing`; `ufw allow from 192.168.1.0/24 to any port 22`.
3. **fail2ban** für SSH.
4. **Auto-Updates**: `unattended-upgrades` (nur Security), Reboot-Fenster 04:30.
5. **Docker**: `curl -fsSL https://get.docker.com | sh`, User in `docker`-Gruppe, Compose v2 prüfen.
6. **Tailscale**: `curl -fsSL https://tailscale.com/install.sh | sh` + `tailscale up`; danach Admin-UIs nur via Tailnet.
7. **Storage**: Kamera-Aufnahmen auf separatem Pfad; SSD-Nachrüstung einplanen (siehe PLAN §2).

> Skripte werden hier abgelegt, sobald Phase 1 startet. Noch nichts ausgeführt.
