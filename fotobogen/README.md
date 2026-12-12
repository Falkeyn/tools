# Fotobogen

Minimalistisches Web-Tool zur Erstellung druckfertiger Fotobögen in den Formaten **10×15 cm** und **10×14,8 cm** (2 oder 4 Fotos pro Blatt) ohne Ränder und Zwischenräume.

- **Live:** https://falkeyn.github.io/tools/fotobogen/
- **Technik:** eine Datei (`index.html`), kein Build-Schritt, keine externen Bibliotheken, offline per Doppelklick nutzbar.
- **Datenschutz:** vollständig client-seitig im Arbeitsspeicher; kein `fetch`/XHR, keine Übertragung von Fotos.
- **UI-Sprache:** Deutsch.

## Aufbau (`index.html`)

Fünf aufeinanderfolgende Blöcke in einer Datei:

1. **Formate, Layout-Konstanten & Zustand:** `FORMATS` (`10x15`, `10x14.8`), `LAYOUTS` (`2`, `4`), `state` (`format`, `count`, `active`, `slots[0..3]`).
2. **Geometrie, Auto-Ausrichtung & Zeichen-Engine:** `getCellRect`, `getBaseRot`, `getEffectiveRot`, `getPanBounds`, `clampSlotPan`, `drawSlot`, `renderSheetCanvas`.
3. **Bildladen & Vorschaubild-Erzeugung:** `loadImageFile`, `makePreview` (max. `1200 px` für flüssige Vorschau), `assignMultipleFiles`, `replaceActiveFile`.
4. **UI-Synchronisierung, Stage-Layout & Druck/Export:** `layoutSheetFrame` (`ResizeObserver`), `rebuildSlotGrid`, `updateGuides`, `syncPickerMultiplicity`, `patchJpegDensity`, `buildExportBlob`, `doSave`, `doShare`, `doPrint`.
5. **Gesten, Tastatur & Ereignisse:** Ein-Finger-Panning, Zwei-Finger-Pinch-to-Zoom, Doppeltippen, Mausrad-Zoom, Drag-and-Drop, Tastatursteuerung, Theme-Umschalter.

## Formate & Exportmaße

| Format | Papiermaß | Export-Canvas | JFIF-Dichte | Zellen (4er) | Zellen (2er) |
| --- | --- | --- | --- | --- | --- |
| **10×15** | 100 × 150 mm | `1800 × 2700 px` | `180 px/cm` (~457 DPI) | `900 × 1350 px` | `1800 × 1350 px` |
| **10×14,8** | 100 × 148 mm | `1800 × 2664 px` | `180 px/cm` (~457 DPI) | `900 × 1332 px` | `1800 × 1332 px` |

## Verbindliche Entscheidungen (Invarianten)

- **Rand- und fugenlos:** `getCellRect` teilt die Gesamtfläche per `Math.round(col * totalW / cols)` und `Math.round(row * totalH / rows)` lückenlos auf – `0 px` Abstand zwischen Fotos und zum Blattrand.
- **Leeres Raster ohne Rahmen-Optik:** Leere Felder werden ausschließlich durch durchgehende `1 px`-Trennlinien (`sheet-guides`) von Rand zu Rand und ein mittiges `+` unterteilt – keine eingerückten Rahmen oder abgerundeten Boxen. Trennsegmente zwischen zwei gefüllten Nachbarfeldern werden automatisch ausgeblendet und nie in den Export gezeichnet.
- **Mehrfachauswahl nach freien Plätzen:** `syncPickerMultiplicity` aktiviert `multiple` ab 2 freien Feldern und schaltet bei genau 1 freiem Feld auf Einzelauswahl um; der Button zeigt stets die verfügbare Anzahl (`Bis zu 4 Fotos wählen`, `Bis zu 3 Fotos hinzufügen`, `1 Foto hinzufügen`). Nach dem Hinzufügen bleibt `state.active = null`, damit weitere freie Plätze sichtbar bleiben (nur **Ersetzen** hält den ersetzten Slot aktiv).
- **Automatische Ausrichtung:** `getBaseRot` dreht ein Foto um `90°`, sobald `(natW > natH) !== (cellW > cellH)`. Manuelle `90°`-Drehungen addieren sich über `rotOffset`.
- **Cover & geklemmtes Panning:** Einheitliche `drawSlot`-Mathematik für Vorschau und Export. `zoom` liegt in `[1, 5]`; `panX`/`panY` werden strikt auf `[-maxPan, +maxPan]` begrenzt, sodass gefüllte Felder niemals weiße Ränder zeigen.
- **Slot-Erhalt bei Layoutwechsel:** `state.slots` hält stets 4 Plätze vor; beim Wechsel `4 ↔ 2` bleiben Fotos 3 und 4 erhalten, aktive Fotos passen Ausrichtung und Panning automatisch an.
- **Echte Papierfarbe:** Die Blattfläche bleibt auch im Dark-Theme `#ffffff` (WYSIWYG-Druckvorschau); Auswahlrahmen und Trennlinien liegen ausschließlich im Interaktions-Overlay, nie im Export.
- **Ein-Bildschirm-Layout & Hinweis-Toast:** `100dvh` ohne Seiten-Scroll auf Mobil- und Desktop-Viewports; der Hinweis-Toast schwebt oben unterhalb der Kopfzeile (`top: calc(env(safe-area-inset-top) + 54px)`), damit Kontext- und Aktionsleiste nie verdeckt werden.
- **Native Systemdialoge:** `<input type="file" accept="image/*">` ohne `capture`-Attribut (öffnet auf Mobilgeräten direkt das Fotoalbum), Web Share Level 2 (`navigator.share` mit JPEG-Datei und Download-Fallback) sowie `@page { size: 100mm 150mm; margin: 0; }` bzw. `100mm 148mm` für den Druck.
- **Leerer Startzustand:** Keine Demo-Fotos, keine externen Verweise.

## Bekannte Grenzen

- Tatsächlich randloser Druck hängt vom jeweiligen Druckertreiber bzw. den AirPrint-/Systemdruck-Einstellungen (Randlos-Option) ab.
- `<input type="file" multiple>` kann im nativen Dateidialog des Betriebssystems technisch keine exakte Maximalzahl erzwingen; überzählige Fotos werden client-seitig ignoriert und per Toast gemeldet.
- `navigator.share({ files })` (Web Share Level 2) wird nicht von allen Desktop-Browsern unterstützt; in diesem Fall speichert das Tool die JPEG-Datei automatisch lokal.
- Extrem große Originalbilder werden zur flüssigen Touch-Bedienung in der Vorschau auf max. `1200 px` herunterskaliert; Export und Druck nutzen stets das volle Originalbild.

## Prüfliste nach Änderungen

- Jekyll- & Offline-Check: keine rohen Liquid-Delimiters (doppelte geschweifte Klammern oder Prozent-Tags), keine externen Skripte/Stylesheets oder Netzwerkanfragen.
- Browser-Test (Playwright/Chromium): Light- & Dark-Theme, Viewports `375×667`, `390×844`, `430×932`, `844×390`, `1200×800`, kein Overflow (`scrollHeight <= innerHeight`, `scrollWidth <= innerWidth`), fehlerfreie Konsole.
- Raster- & Auswahl-Prüfung: durchgehende `1 px`-Trennlinien im leeren Zustand (`sheet-guides`), automatisches Ausblenden zwischen gefüllten Nachbarfeldern, dynamisches `multiple`-Attribut (`4 → 3 → 1 → 0` freie Felder).
- Export-Prüfung: Exakte JPEG-Abmessungen (`1800×2700` und `1800×2664`), JFIF-APP0-Header (`units = 2`, `180 × 180 px/cm`), keine weißen Pixel an Rändern oder Zellgrenzen.
- Layout- & Gesten-Prüfung: Auto-Drehung bei `4 ↔ 2`, Slot-Erhalt (3 & 4), Panning-Klemmung bei `zoom > 1`, Ersetzen (Zoom-Reset), Löschen, Share-Hook und `@media print`-Vorschau (`100×148 mm` / `100×150 mm` PDF).
