# Deployment nach Dogado

Live-Sites laufen bei Dogado (vorbereiteter Linux-/WordPress-Host), **nicht** durch den Tunnel.
Der Pi ist die Bau-/Editierumgebung.

## Quelle der Wahrheit
- Theme + eigener Code: in diesem Repo (Git).
- Inhalte (DB + Uploads): aus der jeweiligen WP-Instanz exportieren.

## Migrationsweg (je nach Dogado-Produkt)
1. **Plugin-Weg (einfach):** All-in-One WP Migration oder Duplicator → Export-Paket → in der Dogado-WP importieren.
2. **Manuell (SSH/SFTP):**
   - `wp db export` (oder mysqldump) → in Dogado-DB importieren (phpMyAdmin/MySQL).
   - `wp-content` per SFTP/rsync hochladen.
   - URLs anpassen: `wp search-replace 'http://localhost:PORT' 'https://domain'`.
3. TLS/Domain bei Dogado konfigurieren.

> Genaues Verfahren hängt vom gebuchten Produkt ab (Managed WordPress vs. vServer mit SSH). Vor dem ersten Deploy hier konkretisieren.
