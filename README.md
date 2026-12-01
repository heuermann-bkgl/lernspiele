# Lernspiele

Sammlung von Lernspielen und Unterrichts-Websites. Jede Website liegt in einem eigenen Ordner.
Die Startseite (`index.html`) zeigt automatisch alle Einträge aus `sites.json`.

Adresse: https://heuermann-bkgl.github.io/lernspiele/

## Neue Website hinzufügen

1. Neuen Ordner anlegen, z. B. `zellen-klasse7/`.
2. Die Startdatei der Website dort als `index.html` speichern (dazu passende PDFs, Bilder usw. in denselben Ordner).
3. In `sites.json` einen Eintrag ergänzen:
   ```json
   {
     "ordner": "zellen-klasse7",
     "titel": "Titel der Website",
     "fach": "Biologie",
     "stufe": "Klasse 7",
     "thema": "Zellen",
     "beschreibung": "Ein Satz, worum es geht.",
     "icon": "🔬",
     "bild": "zellen-klasse7/vorschau.svg"
   }
   ```
   `bild` ist freiwillig: ein Vorschaubild für die Kachel (sonst wird das `icon` gezeigt).
4. Hochladen (commit und push). Nach ein bis zwei Minuten ist die Seite online unter
   `https://heuermann-bkgl.github.io/lernspiele/<ordner>/`.

## Hinweise

- Keine personenbezogenen Daten (keine echten Namen von Schülerinnen und Schülern, keine Noten).
- Keine Prüfungsaufgaben veröffentlichen.
- Die Spiele speichern Spielstände nur im Browser des jeweiligen Geräts (localStorage) und senden keine Daten.
