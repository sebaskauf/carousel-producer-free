---
name: carousel-build
description: "Baut aus einer Slide-Spec eine fertige animierte Social-Carousel (Instagram/LinkedIn) im Stil des Nutzers (Beispiel-Look: Claude-Code-Editorial) und rendert sie zu MP4 + Cover-JPG + optionalem <5MB-GIF + Preview-Gallery. Enthaelt die Stil-DNA und eine Motiv-Bibliothek (handgezeichnete Kringel/Unterstriche/Highlighter, Cursor-Klick, Terminal-Fenster, Clash/VS, Typewriter-Prompt, Code-Cover). Nutze diesen Skill IMMER wenn aus einem Slide-/Carousel-Konzept echte Slides gebaut, gestylt oder gerendert werden sollen, wenn der carousel-producer-Agent eine Slide-Spec uebergibt, oder wenn jemand 'Carousel bauen', 'Slides rendern', 'animierte Slideshow' sagt. Auch wenn nur 'mach daraus die Slides' gesagt wird und ein Konzept/Spec vorliegt."
---

# Carousel Build — Slide-Spec zu gerenderter Carousel

Dieser Skill verwandelt eine **Slide-Spec** (was auf jeder Slide steht + welche Assets sie braucht)
in fertige, animierte Carousel-Slides im Stil des Nutzers und rendert sie aus.
Jede Slide entsteht komplett als Code. Er ist das "Werk" der Carousel-Pipeline. Das "Gehirn"
(Thema -> Konzept -> Slide-Spec) ist [[carousel-konzept]], gebaut wird mit dem `hyperframes`-Skill.

Warum dieser Skill existiert: Ohne festen Stil und feste Bausteine wuerde jeder neue Post anders
und schlechter aussehen. Dieser Skill konserviert das Handwerk, das funktioniert. Der LOOK kommt aus
zwei Quellen: der mitgelieferte Beispiel-Look (`references/stil-dna.md`: Editorial-Serif auf Cream,
Terracotta-Maskottchen, handgezeichnete Marker) plus die Overrides aus der `carousel-profil.md` des
Nutzers — seine Farben, seine Motiv-Vorlieben, seine Stimmung schlagen den Beispiel-Look.

## Voraussetzungen

- `hyperframes`-Skill (HTML -> Video-Engine). CLI: `npx --yes hyperframes@0.6.98 render -c <slide>.html -o renders/<slide>.mp4`
- `ffmpeg` (Frame-Export, GIF-Konvertierung)
- Fonts: Georgia (Serif), Impact (Display), "Bradley Hand" (Handschrift), JetBrains Mono/Menlo — auf macOS vorinstalliert; auf anderen Systemen aehnliche installierte Fonts in `design.md` eintragen

## Eingabe: die Slide-Spec

Erwarte ein Array von Slides. Pro Slide mindestens: `n` (Nummer), `pattern` (Archetyp, siehe unten),
`kicker`, `headline`, optionale `copy`/`sub`/Felder, und `motiv` (das eine Code-Motiv, das die
Slide traegt). Beispiel:

```json
{ "total": 8, "format": "instagram", "slides": [
  { "n": 1, "pattern": "cover", "kicker": "...", "headline": "...", "motiv": "terminal" },
  { "n": 3, "pattern": "idea", "kicker": "Die Idee", "headline": "Ein System statt Handarbeit.",
    "mark": "circle:System", "motiv": "flow" }
] }
```

Wenn keine formale Spec vorliegt, aber Inhalt + Reihenfolge klar sind: leite die `pattern` pro Slide
selbst ab (Cover zuerst, CTA zuletzt, dazwischen passend) und baue los.

## Ablauf

1. **Projekt vorbereiten.** Arbeite in einem HyperFrames-Projekt-Ordner (z.B.
   `~/Downloads/<thema>-carousel/`). Falls keiner existiert: die Projekt-Vorlage
   `~/Documents/Projects/carousel-producer-free/template/projekt/` kopieren (sie hat schon
   `package.json`, `hyperframes.json`, `preview-gallery.html`) oder `npx hyperframes init`. Lege
   `design.md` an: Stil-DNA als Basis, dann die Overrides aus `carousel-profil.md` (Farben,
   Motiv-Vorlieben, hell/dunkel) drueberschreiben.
2. **Pro Slide eine `slide-<n>.html` bauen.** Jede Slide ist eine eigenstaendige HyperFrames-
   Composition (1080x1350, kein `<template>`-Wrapper, `data-composition-id="main"`,
   `window.__timelines["main"]=tl`). Stil-DNA + den passenden Pattern + die noetigen Motive
   verwenden. Layout-vor-Animation (erst End-Zustand als statisches HTML/CSS, dann Entrances).
   Lies dafuer:
   - `references/stil-dna.md` — Farben, Fonts, Abstaende, Don'ts (IMMER zuerst)
   - `references/slide-patterns.md` — die Archetypen (cover, problem, idea, list, terminal, clash, verdict, cta)
   - `references/motif-library.md` — die wiederverwendbaren Bausteine (Kringel, Unterstrich, Highlighter, Cursor, Terminal, Code-Cover, Clash, Typewriter) als Copy-Paste-Code
4. **Rendern + verifizieren.** Render jede Slide zu MP4, zieh einen Settle-Frame raus, bau einen
   Kontaktbogen und SCHAU IHN AN, bevor du fertig meldest. Nutze `scripts/render-all.sh` und
   `scripts/contact-sheet.py`. Typische Fehler: Text laeuft aus der Spalte (Spaltenbreite/Font
   pruefen), tote Abstaende (Inhalt vertikal zentrieren statt `margin-top:auto` ans Ende kleben),
   Motive ueberlappen Footer.
5. **Exportieren.** Statische JPGs (`export-static/slide-<n>.jpg`, voller Aufloesung, fuer
   LinkedIn-PDF), optional <5MB-Loop-GIFs (`scripts/gif.sh`, palettegen/paletteuse), und die
   `preview-gallery.html` aktualisieren (lädt `renders/slide-<n>.mp4`).
6. **Ausgeben.** Gallery oeffnen (`open preview-gallery.html`) + Kontaktbogen an den User schicken.

## Harte Qualitaets-Regeln (sonst sieht es billig aus)

- **Cover = statisch + scroll-stoppend, aus purem Code.** Grosser Font-Mix (Serif-Italic +
  Display-Wort + Handschrift) + mind. ein handgezeichneter Mark + EIN starkes Motiv (Terminal,
  Diagramm, Riesen-Zahl, CSS-Objekt) + bewusste Tiefe (Gradient/Glow/Schatten statt flacher
  Flaeche). KEINE Animation noetig. Fertige Referenz: `examples/cover-beispiel/` im Repo.
  Details: Pattern `cover`.
- **Body-Slides: Text via HTML, nie im KI-Bild.** Bildmodelle verhunzen eingebetteten Text.
- **Weniger Text, mehr Visual.** Wenn eine Slide nach Textwand aussieht, kuerzen und ein Motiv
  die Aussage tragen lassen. Tote Flaeche ist ein Bug, kein Feature.
- **Motive tragen die Slides, nicht Figuren.** Keine selbstgezeichneten Maskottchen/Gesichter als
  SVG (wirkt billig, wurde mehrfach verworfen) — stattdessen die Dinge selbst zeigen: das Terminal,
  das Diagramm, die Zahl, das gezeichnete Objekt, den Vergleich.
- **Motive bewusst, nicht zufaellig.** Kringel/Unterstrich/Highlighter heben EIN Schluesselwort
  hervor, nicht drei. Cursor klickt etwas Konkretes. Terminal zeigt echten Ablauf.
- Echte Umlaute (ä/ö/ü/ß), keine Em-Dashes, Voice = dein Nutzer (sein voice-profil, siehe `references/voice-regeln.md`).

## HyperFrames-Tabus (brechen den Render)

Kein `Math.random`/`Date.now`, keine `repeat:-1` (endlich rechnen), Timeline synchron + `{paused:true}`,
nur visuelle Properties animieren, `gsap.set` auf spaeter-erscheinende Clips vermeiden (stattdessen
`tl.set(...)` im Timeline-Verlauf). Details im `hyperframes`-Skill.

## Output-Formate

- **Instagram-Carousel (primaer):** pro Slide ein MP4 (Cover als statisches MP4/JPG). Reihenfolge = Slide-Nummer.
- **LinkedIn:** statische JPGs als Dokument-PDF, ODER <5MB-Loop-GIFs (animiert nur <5MB & <400 Frames).

## Bei Korrekturen

Wenn dein Nutzer eine Slide kritisiert: erst den Settle-Frame anschauen, das konkrete Problem benennen
(Abstand? Ausschnitt? Motiv?), gezielt fixen, neu rendern, gegenpruefen. Wiederkehrende Lektionen
gehoeren in die `carousel-profil.md` bzw. `design.md` des Nutzers (Stil) oder in `references/stil-dna.md` (Handwerk).
