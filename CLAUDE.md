# CLAUDE.md

Statische Website für seuza.ch (Lab von Martin Weber). Kein Build, keine Abhängigkeiten.

## Struktur

- `index.html`: die gesamte Seite, CSS und JSON-LD inline.
- `README.md`: Kurzbeschreibung.

## Konventionen

- Sprache der Seite: Deutsch (`lang="de"`); Commit-Messages und Doku auf Deutsch oder Englisch.
- Keine externen Ressourcen (Fonts, CDNs, Tracker); alles inline halten.
- Bei Änderungen SEO-Tags aktuell halten: `<title>`, description, canonical, Open Graph, Twitter Card, JSON-LD.
- Dark Mode über CSS-Variablen in `:root` und `prefers-color-scheme`.
- Semantisches HTML und Barrierefreiheit beachten (Kontrast, Fokus-Stile).
- Vor dem Commit lokal prüfen: `python3 -m http.server 8000`.
- Direkt auf `main` committen.
