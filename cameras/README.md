# cameras/ — Tapo TC65 Live + Aufnahme  [Phase 7]

Leichtgewichtig (go2rtc), Frigate-kompatibel für späteres KI-Upgrade.

## Bausteine (geplant)
- **go2rtc**: RTSP rein → WebRTC/MSE Browser-Live (niedrige Latenz), UI auf Port 1984.
- **Recorder**: ffmpeg/MediaMTX schreibt segmentierte `.mp4` (z. B. 10-Min-Stücke) nach `recordings/` (gitignored).
- **Retention-Pruner**: Cron/Container, löscht nach **einstellbarer Grenze** — exakt „letzte X GB" ODER „letzte N Stunden".
  Konfig über `.env` (`RETENTION_GB`, `RETENTION_HOURS`).

## Voraussetzung (einmalig, Tapo-App)
- Kamerakonto anlegen (Erweitert → Kamerakonto), RTSP/ONVIF aktivieren.
- RTSP-URL: `rtsp://<user>:<pass>@192.168.1.103:554/stream1` (HD) / `/stream2` (SD).
- Siehe `../docs/camera-onboarding.md`.

## SD-Zugriff (best effort)  [Phase 8]
- Versuch via `pytapo` (Port 8800) auf SD-Aufnahmen. Firmware-/modellabhängig — wenn die TC65 es nicht zulässt,
  bleibt der Server-Mitschnitt die verlässliche Quelle.

## .env (geplant)
```
CAM1_RTSP=rtsp://user:pass@192.168.1.103:554/stream1
RETENTION_GB=50
RETENTION_HOURS=5
```
