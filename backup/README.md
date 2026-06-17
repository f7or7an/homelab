# backup/ — Backups & Restore  [Phase 9]

Für „Monate weg" essenziell. Ziel: jeder Stand aus Repo + Backup rekonstruierbar.

## Geplant
- **Nächtlich** (cron auf dem Pi):
  - pro Site `mysqldump` → `backup/dumps/<site>-<datum>.sql` (gitignored)
  - `wp-content` (Themes/Plugins/Uploads) als tar
- **Offsite**: `rclone` → Backblaze B2 / S3-kompatibel (Ziel noch zu wählen).
- **Restore-Skript**: Dump einspielen + Volume wiederherstellen.
- Aufbewahrung: z. B. 7 täglich + 4 wöchentlich.
