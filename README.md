# Tools

Sammlung kleiner, fokussierter Web-Tools – jeweils eigenständig als einzelne HTML-Datei ohne Build-Schritt, direkt im Browser nutzbar.

## Übersicht

| Tool | Beschreibung | Live | Doku |
| --- | --- | --- | --- |
| **Fotobogen** | Druckfertige Fotobögen in 10×15 und 10×14,8 cm (1–4 Spalten × 1–4 Zeilen, bis zu 16 Fotos pro Blatt) ohne Ränder, direkt speicher-, teil- und druckbar. | [Öffnen](https://falkeyn.github.io/tools/fotobogen/) | [README](https://github.com/Falkeyn/tools/blob/main/fotobogen/README.md) |
| **Umfrage-Explorer** | Rohdaten-Analyse für Lamapoll-Umfragen (CSV/TSV/XLSX) mit Cross-Filtering, Skalen-Analyse und Sankey. | [Öffnen](https://falkeyn.github.io/tools/umfrage-explorer/) | [README](https://github.com/Falkeyn/tools/blob/main/umfrage-explorer/README.md) |

## Prinzipien

- **Ein Zweck pro Tool:** kompakt, lokal im Browser, keine Datenübertragung an Server.
- **Kein Build-Schritt:** jedes Tool liegt in `<tool-name>/index.html` mit zugehöriger `<tool-name>/README.md`.
- **Datenschutz:** Rohdaten und Exporte werden nicht ins Repository committet (siehe `.gitignore`).
