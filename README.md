# Bangle.js 2 App Builder

Eine angenehme Web-App, um Apps für die **Bangle.js 2** Smartwatch zu bauen und zu
verwalten — mit **Live-Emulator**, damit du deinen Code sofort siehst, ohne ihn
jedes Mal auf die Uhr laden zu müssen.

Alles steckt in einer einzigen Datei (`index.html`). Kein Build-Schritt, keine
Abhängigkeiten. Einfach im Browser öffnen oder auf GitHub Pages hosten.

![Screenshot](docs/screenshot.png)

## Features

- **🖥️ Live-Emulator** — ein nachgebauter Espruino-`Graphics`-Kontext plus
  `Bangle`- und `E`-API rendert deinen Code direkt auf einen 176×176-Watch-Screen.
  Timer (`setInterval`), Touch, Swipe und der Hardware-Knopf (`BTN1`) funktionieren.
- **🗂️ Projektverwaltung** — mehrere Apps anlegen, umbenennen, duplizieren,
  löschen. Alles wird automatisch im Browser (`localStorage`) gespeichert.
- **📋 Vorlagen** — Digital-Uhr, Zähler, springender Ball, Menü-App, leere App.
- **🎨 Icon-Editor** — zeichne dein 24×24-App-Icon direkt im Browser.
- **📝 Metadaten** — App-ID, Name, Version, Typ, Beschreibung; mit `app.info`-Vorschau.
- **📦 Import / Export** — Projekte als `.json` sichern/laden oder als
  Bangle-App-Dateien (`app.js` + `app.info`) für den offiziellen App-Loader.

## Benutzung

1. `index.html` in einem modernen Browser öffnen (Chrome, Edge, Firefox).
2. Ein Projekt aus der Seitenleiste wählen oder **„＋ Aus Vorlage"** klicken.
3. Code schreiben — mit **▶ Ausführen** oder <kbd>Strg</kbd>+<kbd>Enter</kbd>
   siehst du das Ergebnis sofort im Emulator rechts.
4. Auf den Watch-Screen tippen/ziehen simuliert Touch & Swipe; der seitliche
   Knopf bzw. **BTN1** simuliert die Hardware-Taste.

### Auf die echte Uhr bringen

Der Builder erzeugt normalen Bangle.js-/Espruino-Code. Um ihn auf die Uhr zu
laden: **Export → App-Dateien**, dann die Dateien über den
[Bangle App Loader](https://banglejs.com/apps/) oder die Espruino Web IDE
installieren. (Direktes Hochladen per Web Bluetooth aus dem Builder heraus ist
als nächster Schritt geplant.)

## Emulator — was unterstützt wird

Der Emulator bildet einen praxisnahen Teil der Bangle.js-2-API ab:

- **Graphics (`g`)**: `clear`, `fillRect`/`drawRect`, `fillCircle`/`drawCircle`,
  `fillEllipse`, `drawLine`, `lineTo`/`moveTo`, `fillPoly`/`drawPoly`,
  `drawString` (mehrzeilig + Ausrichtung), `setFont` (Bitmap `NxM` & `Vector`),
  `setColor`/`setBgColor` (RGB 0–1, `#rrggbb`, Namen), `setPixel`, `drawImage`
  (unkomprimiert), `theme`, u. v. m.
- **Bangle**: `loadWidgets`/`drawWidgets`, `setUI`, `on('touch'|'drag'|'swipe')`,
  `appRect`, `buzz`, Batterie-/Sensor-Stubs.
- **E**: `showMessage`, `showMenu` (interaktiv), `showAlert`, `showPrompt`.
- **Global**: `setWatch`/`clearWatch` (BTN1), `setInterval`/`setTimeout`,
  `require(...)` (Storage u. a. als Stub), `print`, `console`.

Nicht abgedeckte APIs werden als No-Op gestubt, damit fremder App-Code nicht
sofort abstürzt. Der Emulator ist eine Entwicklungshilfe — für das endgültige
Verhalten immer auf echter Hardware testen.

## Technik

Reines HTML/CSS/JavaScript, keine Frameworks, kein Build. Der Nutzer-Code läuft
in einer `with`-Proxy-Sandbox, sodass alle Bangle-Globals bereitstehen und Timer
bei jedem Lauf sauber zurückgesetzt werden.
