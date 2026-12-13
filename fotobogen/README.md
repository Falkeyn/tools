# Fotobogen

Minimalistisches Web-Tool zur Erstellung druckfertiger Fotobögen in den Formaten **10×15 cm** und **10×14,8 cm** (frei wählbare Teilung **1–4 Spalten × 1–4 Zeilen**, bis zu 16 Fotos pro Blatt) ohne Ränder und Zwischenräume.

- **Live:** https://falkeyn.github.io/tools/fotobogen/
- **Technik:** eine Datei (`index.html`), kein Build-Schritt, keine externen Bibliotheken, offline per Doppelklick nutzbar.
- **Datenschutz:** vollständig client-seitig im Arbeitsspeicher; kein `fetch`/XHR, keine Übertragung von Fotos.
- **UI-Sprache:** Deutsch.

## Aufbau (`index.html`)

Fünf aufeinanderfolgende Blöcke in einer Datei:

1. **Formate, Layout-Konstanten & Zustand:** `FORMATS` (`10x15`, `10x14.8`), `fmtSelect` (Format-Dropdown mit Druckdialog-Bezeichnungen), `state` (`format`, `cols` `1..4`, `rows` `1..4`, `active`, `slots[0..15]`).
2. **Geometrie, Auto-Ausrichtung & Zeichen-Engine:** `getCellRect`, `getCanonicalCellSize`, `getBaseRot`, `getEffectiveRot`, `getPanBounds`, `clampSlotPan`, `drawSlot`, `renderSheetCanvas`.
3. **Bildladen & Vorschaubild-Erzeugung:** `loadImageFile`, `makePreview` (max. `1200 px` für flüssige Vorschau), `assignMultipleFiles`, `replaceActiveFile`.
4. **UI-Synchronisierung, Stage-Layout & Druck/Export:** `layoutSheetFrame` (`ResizeObserver`), `rebuildSlotGrid`, `rebuildGuides`, `updateGuides`, `syncPickerMultiplicity`, `patchJpegDensity`, `buildExportBlob`, `doSave`, `doShare`, `doPrint`.
5. **Gesten, Tastatur & Ereignisse:** `applyFormat`, `applyGrid`, Ein-Finger-Panning, Zwei-Finger-Pinch-to-Zoom, Doppeltippen, Mausrad-Zoom, Drag-and-Drop, Tastatursteuerung, Theme-Umschalter.

## Formate & Exportmaße

| Format | Dropdown-Bezeichnung | Export-Canvas | JFIF-Dichte | Zellbreiten (1–4 Spalten) | Zellhöhen (1–4 Zeilen) |
| --- | --- | --- | --- | --- | --- |
| **10×15** | `10×15 cm · 4×6″ · 4R · KG (100×150 mm)` | `1800 × 2700 px` | `180 px/cm` (~457 DPI) | `1800 / 900 / 600 / 450 px` | `2700 / 1350 / 900 / 675 px` |
| **10×14,8** | `10×14,8 cm · Postkarte · Hagaki · P (100×148 mm)` | `1800 × 2664 px` | `180 px/cm` (~457 DPI) | `1800 / 900 / 600 / 450 px` | `2664 / 1332 / 888 / 666 px` |

## Verbindliche Entscheidungen (Invarianten)

- **Exakt gleiche Teilung (`0 px` Abweichung):** Sowohl `1800`, `2700` als auch `2664` sind restlos durch `1`, `2`, `3` und `4` (`kgV = 12`) teilbar. `layoutSheetFrame` rastet zusätzlich auch das Vorschau-Blatt auf Vielfache von `12` ein (bei ganzzahligem `dpr` `1` oder `2`), sodass alle Felder in Vorschau, DOM-Grid und Export identische ganzzahlige Maße haben und ohne Spalten oder Ränder (`0 px`) abschließen.
- **Leeres Raster ohne Rahmen-Optik:** Leere Felder werden ausschließlich durch dynamisch erzeugte `1 px`-Trennlinien (`rebuildGuides` / `sheet-guides`) von Rand zu Rand und ein mittiges `+` unterteilt – keine eingerückten Rahmen oder abgerundeten Boxen. Trennsegmente zwischen zwei gefüllten Nachbarfeldern werden über `updateGuides` automatisch ausgeblendet und nie in den Export gezeichnet.
- **Kanonische Auto-Ausrichtung:** `getBaseRot` leitet die Zellorientierung direkt aus `getCanonicalCellSize` (physikalisches Druckmaß) ab – Hoch-/Querformat-Fotos drehen sich bei Abweichung automatisch um `90°`, exakte Quadrate (`2×3` auf `10×15` = `900×900 px`) bleiben ungedreht (`0°`). Manuelle `90°`-Drehungen addieren sich über `rotOffset`.
- **Mehrfachauswahl nach freien Plätzen:** `syncPickerMultiplicity` aktiviert `multiple` ab 2 freien Feldern und schaltet bei genau 1 freiem Feld (`1×1` oder letztes freies Feld) auf Einzelauswahl um; der Button zeigt stets die verfügbare Anzahl (`1 Foto wählen`, `Bis zu N Fotos wählen/hinzufügen`, `1 Foto hinzufügen`). Nach dem Hinzufügen bleibt `state.active = null`, damit weitere freie Plätze sichtbar bleiben (nur **Ersetzen** hält den ersetzten Slot aktiv).
- **Cover & geklemmtes Panning:** Einheitliche `drawSlot`-Mathematik für Vorschau und Export. `zoom` liegt in `[1, 5]`; `panX`/`panY` werden strikt auf `[-maxPan, +maxPan]` begrenzt, sodass gefüllte Felder niemals weiße Ränder zeigen.
- **16-Slot-Erhalt bei Rasterwechsel:** `state.slots` hält stets 16 Plätze (`4×4`) vor; beim Umschalten von Spalten/Zeilen bleiben vorhandene Fotos erhalten, aktive Fotos passen Panning und Ausrichtung automatisch an.
- **Format-Dropdown & mobiles Verhalten:** Natives `<select id="fmtSelect">` mit `font-size: 16px` verhindert ungewollten Auto-Zoom in iOS Safari; schmale Ansicht zeigt kompakte Kurzlabels, breite Ansicht ab `900 px` erweiterte Alias-Namen. Der Hinweis-Toast sitzt direkt oben in `.stage`, sodass weder eine ein- noch eine zweizeilige Kopfzeile oder die unteren Leisten verdeckt werden.
- **Echte Papierfarbe & Ein-Bildschirm-Layout:** `100dvh` ohne Seiten-Scroll; die Blattfläche bleibt auch im Dark-Theme `#ffffff` (WYSIWYG-Druckvorschau).
- **Native Systemdialoge & leerer Startzustand:** `<input type="file" accept="image/*">` ohne `capture`-Attribut, Web Share Level 2 mit Download-Fallback, `@page { size: 100mm 150mm; margin: 0; }` bzw. `100mm 148mm`; keine Demo-Fotos, keine externen Verweise.

## Bekannte Grenzen

- Tatsächlich randloser Druck hängt vom jeweiligen Druckertreiber bzw. den AirPrint-/Systemdruck-Einstellungen (Randlos-Option) ab.
- `<input type="file" multiple>` kann im nativen Dateidialog des Betriebssystems technisch keine exakte Maximalzahl erzwingen; überzählige Fotos werden client-seitig ignoriert und per Toast gemeldet.
- `navigator.share({ files })` (Web Share Level 2) wird nicht von allen Desktop-Browsern unterstützt; in diesem Fall speichert das Tool die JPEG-Datei automatisch lokal.
- Extrem große Originalbilder werden zur flüssigen Touch-Bedienung in der Vorschau auf max. `1200 px` herunterskaliert; Export und Druck nutzen stets das volle Originalbild.

## Prüfliste nach Änderungen

- Jekyll- & Offline-Check: keine rohen Liquid-Delimiters (doppelte geschweifte Klammern oder Prozent-Tags), keine externen Skripte/Stylesheets oder Netzwerkanfragen.
- Browser-Test (Playwright/Chromium): Light- & Dark-Theme, Viewports `360×640`, `375×667`, `390×844`, `430×932`, `844×390`, `1200×800`, kein Overflow (`scrollHeight <= innerHeight`, `scrollWidth <= innerWidth`), fehlerfreie Konsole.
- Vollständige 32er-Matrix (`1..4 Spalten × 1..4 Zeilen × 2 Formate`): `0 px`-Abweichung aller Zellgrößen in Vorschau-Canvas, DOM-Grid und Export; kanonische Auto-Ausrichtung (inkl. Quadrat-Sonderfall `2×3` auf `10×15`).
- Raster- & Auswahl-Prüfung: dynamische `sheet-guides` (`24` Segmente bei `4×4`, `0` bei `1×1`), Ausblenden zwischen gefüllten Nachbarfeldern, dynamisches `multiple`-Attribut und Format-Dropdown-Bezeichnungen.
- Export-Prüfung: Exakte JPEG-Abmessungen (`1800×2700` und `1800×2664`), JFIF-APP0-Header (`units = 2`, `180 × 180 px/cm`), keine weißen Pixel an Rändern oder Zellgrenzen (u. a. `4×4` und `2×4`), Share-Hook und `@media print`-Vorschau (`100×148 mm` / `100×150 mm` PDF).
