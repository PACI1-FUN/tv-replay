# TV-Replay

Was jetzt läuft, was heute noch kommt und welches Replay bald verschwindet. Für Zattoo (Schweiz) und FL1. Teil der App-Familie DAYEZO.

- **App öffnen:** https://paci1-fun.github.io/tv-replay/
- Programmdaten und Bilder: öffentlicher TV-Programmführer von Swisscom. Die App ist inoffiziell.

## Aufbau

- `index.html`: Senderliste, Laden der Daten und Oberfläche, ohne Build-Schritt
- Die Anleitung steht in der App unter «Hilfe»
- `fonts/`: Fredoka und Nunito (SIL Open Font License), `assets/`: App-Icon
- Design: `.claude/skills/dayezo-ui-app/`, App-Farbe Indigo #3F5BD9

## Gespeicherte Daten

Alles bleibt im Browser: `tvr:settings` und `tvr:catorder` (unverändert seit der ersten Version), `tvr:ui` (Anbieter, Lieblingssender, Darstellung), `tvr:watch` (Merkliste, Gesehenes) und die geladenen Tage in der IndexedDB `tv-replay`.

## Veröffentlichen

GitHub Pages baut aus `main`: Ein Merge ist sofort online.
