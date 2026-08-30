# Setup-Prompt

Diesen Prompt komplett kopieren und in Claude Code pasten. Claude installiert alles und richtet den Karussell-Producer per Interview auf DICH ein. Alles läuft über HyperFrames — es braucht keinerlei Zugänge oder Abos.

---

Installiere mir den Karussell-Producer aus diesem Repo und richte ihn auf MICH ein: https://github.com/sebaskauf/carousel-producer-free

SCHRITT 1 - INSTALLIEREN
1. `git clone https://github.com/sebaskauf/carousel-producer-free.git ~/Documents/Projects/carousel-producer-free` (falls der Ordner schon existiert: dort `git pull` statt clone).
2. Führ `./install.sh` im Repo aus. Das Script installiert den Agenten und die zwei Carousel-Skills (ein vorhandener Recherche-Skill wird nicht überschrieben). Eigene bestehende Dateien werden mit Timestamp gesichert.
3. Prüf die Voraussetzungen aus der Script-Ausgabe (node, npx, ffmpeg, python3) und hilf mir, Fehlendes zu installieren. Danach `npx --yes hyperframes doctor` (prüft die Render-Umgebung, installiert bei Bedarf den Headless-Browser).

SCHRITT 2 - AUF MICH EINRICHTEN (das Interview)
Lies die installierte Agent-Datei (`~/.claude/agents/carousel-producer.md`, Abschnitt "Setup-Modus") und führe das Interview jetzt selbst mit mir durch, EINE Frage nach der anderen. Bei "weiß nicht" gibst du mir 2 bis 3 Vorschläge zur Auswahl:
- DESIGN: falls es schon eine stil.md vom B-Roll-Agenten gibt, nimm sie als Basis und frag nur, was für Slides zusätzlich zählt. Sonst: meine Farben, hell oder dunkel, Schriftgefühl, oder "Beispiel-Look übernehmen".
- DER INHALT: meine Themen, meine Zielgruppe, und welcher Aufruf am Ende jedes Carousels steht (Keyword kommentieren, Link, folgen) und wie formuliert.
- DER AUFBAU: 6 bis 8 Slides; frag mich, ob ich eher neugierig machende oder direkte Hooks will, mit je einem Beispiel zum Aussuchen.

Schreib die Antworten als `~/Documents/Projects/carousel-library/carousel-profil.md`.

SCHRITT 3 - BEWEIS
Erstell EINEN Beispiel-Slide (nur Slide 1, die Hook) zu einem Thema meiner Wahl, gerendert, damit ich den Look prüfe. Als Qualitäts-Referenz für scroll-stoppende Code-Cover liegt `examples/cover-beispiel/` im Repo. Erst nach meinem OK ist das Setup fertig. Änderungen wandern in die carousel-profil.md, nicht nur in diesen einen Slide.

Sag mir zum Schluss, dass ich Claude Code einmal neu starten soll, und wie ich den Agenten ab dann benutze (ein Satz reicht: "carousel zu [THEMA]", oder ich gebe ihm direkt ein Video-Skript zum Repurposen).

Wenn ein Schritt fehlschlägt, zeig mir die genaue Fehlermeldung, statt es als erledigt zu melden.

---
