# Umfrage-Explorer

Eigenständiges Web-Tool zur Auswertung von **Lamapoll**-Rohdaten (CSV, TSV, XLSX) direkt im Browser.

- **Live:** https://falkeyn.github.io/tools/umfrage-explorer/
- **Technik:** eine Datei (`index.html`, ~136 KB), kein Build-Schritt, offline per Doppelklick nutzbar.
- **Datenschutz:** kein `fetch`/XHR, gesamte Auswertung im Arbeitsspeicher. Einzige externe Ressource: SheetJS `0.18.5` (`cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js`), nur lazy bei `.xlsx`.
- **UI-Sprache:** Deutsch.

## Aufbau (`index.html`)

Fünf aufeinanderfolgende Blöcke (veröffentlicht stets als eine Datei):

1. **Markup & CSS:** Startscreen/Dropzone, Header mit Plausibilitäts-Toggle, Filterleiste, Tabs, 5 Ansichten, `#tooltip`.
2. **Parser & Modell:** `decodeBytes` (UTF-8 mit Windows-1252-Fallback, BOM-Entfernung), `detectDelim`, `parseDelimited` (RFC 4180), `loadXLSX`, `classify`, `buildModel`, `state`.
3. **Helfer & Karten:** Tooltips, Paletten, Filter (`basis`, `matches`, `sel`, `toggle`, `toggleAll`), `counts`, Karten (`barCard`, `histBlock`, `propBlock`, `divBlock`, `itemsCard`, `textCard`).
4. **Ansichten & Spezialgrafiken:** `setView`, `rebuildViews`, `buildZeit`, `drawSankey`.
5. **Kacheln, Freitexte, Tabelle, Events:** `renderTiles`, `renderQuotes`, `renderTable`, `layoutMasonry`, `render`, `handleFile`, Sticky-Filterleiste (`stickySpacer`, `bleedBar`).

### Spaltenerkennung & State

- Fragen über `Frage N` im Header; Gruppierung nach gemeinsamem ` - `-Präfix. Heuristiken für Checkboxen (konstanter Wert), numerische vs. kategoriale Matrix, Single-Choice vs. Freitext (Eindeutigkeit, Länge, E-Mail). Separat: `Attribut*` und Metadaten (ID, Datum, Dauer, Antwortquote, Abschluss, Sprache, Seitenzeiten).
- **Pflicht-Fallback:** Manuelle Typ-Überschreibung je Frage (`state.override[gkey]`) darf nicht entfernt werden.

```js
const state = {
  filters:{}, excluded:new Set(), trust:true, mask:true, view:'fragen',
  stages:['','','',''], override:{}, mode:{}, msort:{}, skew:{},
  qexp:{}, order:{}, skHeight:null, skPct:false
};
```

- `basis()` = alle Zeilen minus `excluded` (Blacklist) und bei `trust:true` minus leere/Test-Zeilen.
- `matches`/`sel()` = ODER innerhalb einer Dimension, UND zwischen Dimensionen.
- `counts(dimKey)` liefert `cb` (Basis) und `cs` (Auswahl). Balkengeometrie kommt immer aus `cb`, farbige Füllung = Anteil `cs`.

## Ansichten

| Bereich | Inhalt |
| --- | --- |
| **Fragen** | Fragekarten im Masonry-Layout |
| **Zeit** | Antwort-Timeline und Seitenverlauf |
| **Flüsse** | Sankey-Diagramm zwischen Dimensionen |
| **Freitexte** | Gruppierte offene Antworten |
| **Tabelle** | Rohdatentabelle |

Matrix-Fragen bieten im Kartenkopf drei Modi: **Verteilung** (Balken mit gemeinsamem Maximum je Frage), **Proportionen** (100-%-Balken, Mini-Achse mit Ø/KI, Antwortquote rechts, nichtlinearer Streck-Slider), **Analyse** (nullzentrierte Hauptansicht).

## Verbindliche Entscheidungen (Invarianten)

Diese Regeln wurden aus konkreten Fehlern abgeleitet und dürfen nicht still verändert werden:

- **Cross-Filter:** Keine zusätzlichen Balken. Bestehende Balken werden grau (`cb`), darin zeigt die farbige Füllung den Auswahlanteil (`cs`) im Verhältnis zum Ganzen.
- **Geometrie `Analyse`:**
  - `mid = (min + max) / 2`, `h = (max - min) / 2`, `centered = raw - mid` (`min`/`max` aus Skalenkonfiguration inkl. leerer Stufen).
  - Jede Zeile = 100 % der Antwortenden, identische Länge `L`; gemeinsame Null-Vertikale (ungerade Stufen: Mitte halbiert; gerade Stufen: Grenze auf 0).
  - Mittelwert-Marker: `x_0 + m * (L / h)` mit `m = Ø - mid`. Multiplikator unveränderlich – garantiert `|m|/h ≤ Überhang-Anteil`, Marker bleibt stets im Balken auf der Überhangseite.
  - Mittelwerte & Konfidenzintervalle stets über die volle Basis (unabhängig vom Filter), damit sich beim Filtern nichts verschiebt.
  - Zentrierte Achse mit expliziter `0`; Nicht-Antwortende außerhalb des Balkens (`228/300` + Punkt, rot ab > 20 %, Klick filtert „ohne Antwort“).
  - Rechts immer zentrierter + roher Mittelwert mit 2 Nachkommastellen (`+1,34 · Ø 4,84`).
- **Skalenpalette (`DIV_L` / `DIV_D`):**
  - `DIV_L = { neg:['#e29877','#941a00'], pos:['#468f63','#00572d'], mid:'#c4c4c4' }`
  - `DIV_D = { neg:['#9e6449','#ffb68e'], pos:['#72ae87','#6eeea2'], mid:'#5a5a5a' }`
  - Stufenzahl dynamisch aus Skalenlänge; Sättigung wächst von grauer Mitte nach außen. Grün ist bewusst dunkler als die warme Seite (Protanopie/Deuteranopie): OKLab ΔE ≈ 8,9 (4–7 Stufen) bzw. ≈ 6 (ab 8 Stufen), monotone Helligkeit ≥ 0,06 je Hälfte. Änderungen nur gegen diese Messwerte.
- **Auswahl-Markierung:** Einheitlich in allen Grafiken: Häkchen am Label + blauer Rahmen `2 px` mit `1 px` Abstand. Keine anderen Hervorhebungen.
- **Balken-Details:** Kleinster Wert > 0 als Punkt (Breite = Höhe); `0` Stimmen = kein Balken, Text/Zahl grau; `2 px` Abstand zwischen Segmenten/Balken.
- **Tooltips:** `TIP_DELAY = 3000` ms auf dem Balken (+ `:hover`-Check); bleiben bis zum Verlassen der Karte (`'.card, .quote, .panel, #filterbar, section'`) offen, wechseln innerhalb der Karte sofort, schließen bei Rebuild. Filterleiste nutzt natives `title`.
- **Filterleiste:** Einzeilig, sticky mit horizontalem Scroll ohne sichtbare Scrollbar (Edge-Bleed). Zweistöckige Bubbles (Frage / Antwort) mit `×`; gewählte Fragen vorn, Attribute/Meta hinten; einwertige Attribute ausgeblendet. Zähler links: `85 / 622 −23` (fett blau / grau / rot mit Minus, gleiche Schriftgröße); rotes Mini-Minus schaltet Blacklist der aktuellen Auswahl um.
- **Antwort-Reihenfolge:** Single-/Multiple-Choice per Drag-and-Drop über die gesamte Zeile sortierbar (kein Griff, Schwelle 4 px, Schatten + grauer Platzhalter) → `state.order` / `applyOrder` (wirkt in Karte, Filter-Dropdown, Sankey; nur pro Datei-Session). Matrizen behalten die Fragebogen-Reihenfolge (validierte Skalen); Ø-Sortierung nur über optionalen Legenden-Toggle (standardmäßig aus).
- **Skalen-Legende:** Klick auf eine Stufe filtert alle Matrix-Zeilen gleichzeitig (Straight-Lining-Erkennung). Gestrichelter Rahmen = Teilauswahl, durchgehend blau = alle Zeilen.
- **Scroll-Stabilität:** Tab-eigene Scroll-Position; `keepPlace(gkey, fn)` verankert geklickte Karte bei Modus-/Typwechsel (Ausnahme: Browser-Hochziehen am unteren Seitenende bei kürzerem Inhalt).
- **Sankey (`Flüsse`):** Auto-Höhe + Resize-Griff (`state.skHeight`); Knoten und Flüsse klickbar (Fluss wählt beide Enden); `%`-Toggle erhält reale Proportionen in Stufe 1 und normiert Stufen 2+ prozentual zur Vorstufe.
- **Freitexte:** Nach Frage gruppiert, Masonry; große Kursivschrift ohne Anführungszeichen, einheitliche Dauer-Leiste (Ausreißer abgeschnitten, nach Seitenzeiten segmentiert), darunter ID + eindeutige Attribute. Klick filtert Person und wechselt zu `Fragen` (bleibt bei aktiver Personenauswahl). Höhenlimit mit Verlauf + „Mehr anzeigen“.
- **Startscreen:** Strikt leer – keine Demo-Daten, keine Verweise auf fremde Dateien.

## Bekannte Grenzen

- Ursprüngliche Single-Choice-Reihenfolge im Roh-Export nicht enthalten (Workaround: manuelles Drag-and-Drop).
- Streck-Slider absichtlich nur in `Proportionen` (würde in `Analyse` Null-Linie und Marker-Geometrie brechen).
- Ab 8 Skalenstufen sinkt CVD-Farbabstand auf ≈ 6 ΔE (Kompensation durch Achse, Null-Linie, Beschriftungen).
- `.xlsx`-Import erfordert CDN-Zugriff (voll offline nur durch Einbetten von SheetJS, ≈ +1 MB).

## Prüfliste nach Änderungen

- Browser-Test (Playwright/Chromium): Light- & Dark-Theme, 430–1200 px, fehlerfreie Konsole.
- Testdaten-Mix: verschiedene Trennzeichen, mehrere Attribute, große Datei (~600+ Antworten), 5-/6-/7-stufige Skalen, Einzelstimme, Freitexte.
- Alle Tabs und alle 3 Matrix-Modi prüfen; in `Analyse` Balken- und Marker-Koordinaten vor/nach Filterung vergleichen (müssen identisch bleiben).
