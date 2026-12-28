# Smartstore Hamm – So funktioniert's

Mobile Seite zum Smartstore im Stadtteil Hamm: Sprachauswahl (Deutsch, English, Türkçe, Polski, Русский, فارسی), Erklärvideo hochkant (9:16) in der gewählten Sprache mit Untertiteln und Sprachausgabe, Anleitung in 5 Schritten.

- Seite: https://budnicoupons.github.io/smartstoreHamm/
- Direkt in einer Sprache: `#de`, `#en`, `#tr`, `#pl`, `#ru`, `#fa` (z. B. `…/smartstoreHamm/#tr`)
- QR-Code (Druck): `qr/qr-smartstore-hamm.svg` bzw. `.png`

## Aufbau
- `index.html` – Seite (reines HTML/JS, keine externen Dienste)
- `assets/video/<sprache>.mp4` – Video je Sprache (720×1280, ohne Tonspur)
- `assets/cues.json` – Texte und Zeiten der Untertitel; dieselben Texte nutzt die Sprachausgabe
- `assets/config.json` – `audioInVideo`: Sprachen, deren Video eine eigene Tonspur hat (dann ist die Geräte-Stimme aus)

## Sprachausgabe
Aktuell spricht die Stimme des Geräts (Web Speech API). Gibt es für eine Sprache keine Stimme (z. B. Persisch auf manchen Geräten), erscheint ein Hinweis; die Untertitel bleiben. Aufgenommene Sprecherstimmen können später in die Videos eingebettet werden.
