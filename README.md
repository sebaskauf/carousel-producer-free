# Carousel-Producer (HyperFrames-Edition) — Claude-Code-Agent

Ein Claude-Code-Agent, der aus einem einzigen Thema (oder deinem Video-Skript) einen fertigen, animierten Instagram-Karussell-Post produziert: recherchiert, wählt den value-stärksten Angle, baut 5 bis 8 Slides mit Hook, Inhalt und CTA und rendert alles (MP4 pro Slide + statische JPGs) mit Preview-Gallery. Du musst nur noch posten.

Jede Slide entsteht **komplett als Code** über [HyperFrames](https://www.npmjs.com/package/hyperframes): Typo-Cover mit Font-Mix, Terminal-Fenster mit echten Abläufen, Diagramme, Flows, Zeitachsen, handgezeichnete Marks, animierte Zahlen. Pixelgenau, markentreu, jederzeit änderbar — und ohne jegliche Zugänge oder Abos. Wie stark ein Cover aus purem Code aussieht, zeigt [`examples/cover-beispiel/`](examples/cover-beispiel/).

Aus dem KI-Content-System-Modul der [SKAILE Academy](https://www.skool.com/skaile-academy). Es gibt auch eine Ausbaustufe mit KI-generierten Charakteren, Cover-Szenen und Themen-Bildern über Higgsfield: [carousel-producer-plugin](https://github.com/sebaskauf/carousel-producer-plugin).

## Wichtig: nicht kopieren, einrichten

Beim Setup interviewt dich Claude (Themen, Zielgruppe, Stil, CTA) und schreibt deine Antworten in eine `carousel-profil.md` — ab dann sieht jeder Post nach DIR aus, nicht nach dem Ersteller.

## Installation

Den kompletten Prompt aus [`SETUP-PROMPT.md`](SETUP-PROMPT.md) in Claude Code kopieren. Claude installiert Agent + Skills, führt das Interview und beweist das Setup mit einem gerenderten Beispiel-Slide in deinem Look.

## Benutzung (nach dem Setup)

```
carousel zu [THEMA]
```

Oder mit deinem Video-Skript als Input (Repurposing), oder "recherchier ein Thema und mach ein Carousel draus".

## Was drin ist

```
agent/carousel-producer.md      Orchestrator-Agent (Setup-Interview, Pipeline, Qualitäts-Bar)
skills/carousel-konzept/        Thema → Angle → Slide-Spec (das "Gehirn")
skills/carousel-build/          Slide-Spec → gebaute + gerenderte Slides (Stil-DNA, Patterns, Motive inkl. Code-Cover, Render-Scripts)
skills/tiefe-recherche/         Helfer: Themen-Recherche mit Quellen
template/projekt/               Projekt-Vorlage (package.json, hyperframes.json, Preview-Gallery)
examples/cover-beispiel/        fertiges Code-Cover als Referenz (HTML + Render)
install.sh                      Installation mit Backup
SETUP-PROMPT.md                 der Prompt, der alles einrichtet
```

## Voraussetzungen

- [Claude Code](https://claude.com/claude-code)
- Node.js ≥ 18 und ffmpeg (fürs Rendern), python3 (Kontaktbogen)

## Lizenz

MIT (siehe [LICENSE](LICENSE)).

Gebaut von [Sebastian Kauffmann](https://github.com/sebaskauf) (SKAILE) mit Claude Code.
