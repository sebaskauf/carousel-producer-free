# Code-Cover-Beispiel

Ein scroll-stoppendes Karussell-Cover komplett aus Code (kein generiertes Bild): dunkler Marken-Gradient + Glow, Mini-Terminal als Held-Motiv, Font-Mix (Serif-Italic + Display-Wort mit Hand-Kringel + Handschrift mit Highlighter), "weiterswipen"-Pill, Seitenzahl.

- `slide-1.html` — die Composition (1080x1350, statisch, `data-width`/`data-height` am Root sind Pflicht)
- `beispiel-render.png` — so sieht das gerenderte Ergebnis aus

Rendern:
```bash
npx --yes hyperframes@0.6.98 render -c slide-1.html -o cover.mp4 --quality high
```
