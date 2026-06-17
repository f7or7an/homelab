# Kamera-Onboarding (Tapo TC65)

## 1. RTSP/ONVIF aktivieren (einmalig, Tapo-App)
- Kamera → Einstellungen → **Erweiterte Einstellungen → Kamerakonto** → Benutzername + Passwort anlegen.
- Falls vorhanden: „RTSP/ONVIF" bzw. „Drittanbieter-Kompatibilität" einschalten.
- Test (vom PC/Pi): `ffprobe rtsp://<user>:<pass>@192.168.1.103:554/stream1`
- Stream1 = HD, Stream2 = SD.

## 2. Feste IP
- Im Router DHCP-Reservierung auf die MAC der Kamera (aktuell `192.168.1.103`).

## 3. Internet-Isolation  (Phase 6)
- Über den **Archer MR600** (nicht Starlink): Kamera-MAC in die Zugriffssteuerung/Blacklist → kein WAN.
- Firmware-Update: kurz entsperren → updaten → wieder sperren.

## 4. SD-Aufnahmen (best effort)
- `pytapo` gegen Port 8800 testen. Wenn nicht unterstützt → Server-Mitschnitt (go2rtc/Recorder) ist die Quelle.
