# Turingmaschinen-Baukasten – Mathematik interaktiv

Programmiere eine Turingmaschine über ihre Zustandstabelle, sieh dem animierten Band zu und bestehe die automatischen Tests.

*Turing machine workshop* – Program a Turing machine via its state table, watch the animated tape and pass the automatic tests.

Lernspiel der Abteilung **Mathematische Logik** für die Spiele-Seite des Mathematischen Instituts
(Universität Freiburg), eingebettet unter `https://gloredhel.mathematik.privat/spiele/#turingmaschine`.

## Screenshot
![Vorschau](screenshot.png)

## Funktionen
- 4 Aufgaben (Binär +1, Palindrom, unär addieren, Klammern) mit je 6–10 Tests
- Schritt/Lauf/Reset, Tempo, Warnung bei doppelten Regeln
- Beispiele „fleißiger Biber“ mit 2 und 3 Zuständen
- Deutsch und Englisch (`?lang=de|en`, sonst Browsersprache), Dark Mode, reduzierte Bewegung
- Abschnitt „Die Mathematik dahinter“ direkt im Spiel

## Mathematische Konzepte
- Turingmaschinen und Berechenbarkeit
- Halteproblem
- Fleißiger Biber (Radó)

## Projektstruktur

- `index.html`: komplette Anwendung (HTML, CSS, JavaScript in einer Datei, keine externen Ressourcen).
- `show.py`: Python-GTK3/WebKit2-Wrapper für die Vollbildanzeige (X, ESC oder Q schließt).
- `start-turingmaschine`: Startskript für den Galadriel-Kiosk.
- `screenshot.png`: Vorschaukachel für die Spiele-Übersicht (960×600, `index.html?demo=1`).

## Starten der Anwendung

### Standalone (lokaler Browser)
`index.html` in einem modernen Webbrowser öffnen. `?demo=1` zeigt einen festen Demo-Zustand.

### Standalone (Vollbild-Fenster)
```bash
python3 show.py
```
Benötigt `python3-gi` und `gir1.2-webkit2-4.1` (Ubuntu 24.04).

### Spiele-Seite
Das Bau-Skript `tools/spiele-bauen.sh` im Repo `math-it/mathematik-startseite` übernimmt
`index.html` und `screenshot.png` in das Spiele-Paket.

## Repository und Spiegel

- Hauptrepo: `git@elrond.mathematik.privat:math-it/turingmaschine.git` (gitlab.mathematik.privat) – hier entwickeln.
- Spiegel (automatisch, nur lesen): https://gitlab.uni-freiburg.de/math-it/turingmaschine und
  https://github.com/Huskynarr/turingmaschine

## Lizenz
MIT, siehe [LICENSE](LICENSE).
