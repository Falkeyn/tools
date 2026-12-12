# AGENTS.md – Arbeitsregeln für dieses Repository

Verbindliche Leitlinien für alle Aufgaben in `Falkeyn/tools`.

## 1. Lebendes Regelwerk

- **Wissen erst am Ende sichern:** Während ein neues Tool entsteht oder laufend geändert wird, noch keine Tool-Dokumentation (`<tool-name>/README.md`) schreiben und keine Zwischenstände festschreiben. Erst nach Abschluss und auf ausdrückliche Aufforderung des Nutzers (z. B. `learn` oder „Wissen sichern“) werden Beschreibung, Invarianten und Erkenntnisse dauerhaft festgehalten:
  - Allgemeine Prinzipien → hier in `AGENTS.md`.
  - Tool-spezifische Regeln & Invarianten → in `<tool-name>/README.md`.
- Jede Aufgabe startet mit dem Lesen dieser Datei und – bei bestehenden Tools – der jeweiligen `<tool-name>/README.md`.

## 2. Sprache & Stil

- **Dialog:** auf Russisch.
- **Alle veröffentlichten Dateien** (Tool-UI, Code-Kommentare, `README.md`, `AGENTS.md`, Commit-Nachrichten): **auf Deutsch**.
- **Kompaktheit:** kurz, strukturiert, auf den Punkt – keine Textwände; Tabellen und Stichpunkte statt Prosa.

## 3. Struktur & GitHub Pages

- Ein `kebab-case`-Ordner pro Tool direkt im Root:
  - `<tool-name>/index.html` → `https://falkeyn.github.io/tools/<tool-name>/`
  - `<tool-name>/README.md` (Beschreibung, Architektur, Invarianten, Grenzen, Prüfliste)
- **Kein Root-`index.html`:** Die Root-`README.md` dient als Übersicht und wird über GitHub Pages (Branch `main`, `/ (root)`, ohne `.nojekyll`) automatisch gerendert.
- **Jekyll-Regel:** Keine rohen Liquid-Delimiters (doppelte geschweifte Klammern oder Prozent-Tags) in HTML- oder Markdown-Dateien.
- **Copyright-Fußzeile:** Jede Tool-Seite enthält eine dezente Fußzeile mit Copyright, Nickname und GitHub-Link (`© Falkeyn · GitHub` → `https://github.com/Falkeyn` und `https://github.com/Falkeyn/tools`).
- Bei jedem neuen Tool die Übersichtstabelle in der Root-`README.md` ergänzen.

## 4. Architektur & Datenschutz

- **Einzeldatei-Prinzip:** Standardmäßig eine eigenständige `index.html` ohne Build-Schritt, direkt per Doppelklick offline nutzbar.
- **Client-only:** Keine Übertragung von Nutzerdaten (`fetch`/XHR für Daten tabu). Externe Bibliotheken nur begründet, lazy geladen und in der Tool-README dokumentiert.
- **Leerer Startzustand:** Keine Demo-Daten, keine Hinweise auf fremde Dateien.
- **Öffentliches Repository:** Niemals Rohdaten, Exporte oder personenbezogene Daten committen (`.gitignore` sperrt `*.csv`, `*.tsv`, `*.xlsx`, `*.xls`, `*.ods`, `*.sav`, `*.parquet`). Keine Arbeitgeber-, Kunden- oder internen Projektnamen in veröffentlichten Dateien nennen.

## 5. Design- & Entwicklungsprinzipien

- **Minimalismus & Dichte:** Redundante Beschriftungen streichen; jedes entbehrliche Element wird nicht gezeichnet.
- **Geometrische & mathematische Ehrlichkeit:** Skalen, Achsen und Multiplikatoren niemals „für die Optik“ verbiegen. Widerspricht ein Wunsch der korrekten Geometrie, direkt darauf hinweisen statt still anzupassen.
- **Vollständigkeit:** Gebündelte Änderungslisten vollständig abarbeiten, nicht nur die größten Punkte.
- **Transparenz bei Auslassungen:** Muss etwas entfernt oder weggelassen werden, in einer Zeile explizit nennen – niemals still auslassen.
- **1:1-Vorgaben respektieren:** Soll eine Datei unverändert übernommen werden, exakt kopieren und per Hash prüfen.

## 6. Arbeitsablauf & Prüfung

- **Artifact-First-Vorschau:** Neue Tools und Änderungen an bestehenden Tools werden immer zuerst als lokales HTML-Artefakt (Vorschau direkt in Antigravity) erstellt bzw. aus der Hauptversion ins Artefakt kopiert, dort bearbeitet und im Preview getestet. Erst nach Freigabe wird das Artefakt in die Hauptversion im Repository (`<tool-name>/index.html`) übernommen.
- Änderungen im Browser verifizieren (Playwright/Chromium): Light- und Dark-Theme, Viewports ca. 430–1200 px, fehlerfreie Konsole.
- Tool-spezifische Prüfpunkte aus `<tool-name>/README.md` vor Abschluss abarbeiten.
