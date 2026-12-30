# Claude Skills

Sammlung von Skills für [Claude Code](https://code.claude.com/docs). Ein Skill ist eine Anleitung, die Claude für eine bestimmte Aufgabe lädt.

## Übersicht

| Skill | Was er macht | Aufruf |
|---|---|---|
| [paper-analyzer](.claude/skills/paper-analyzer/SKILL.md) | Macht aus einem wissenschaftlichen Paper einen ausführlichen HTML-Artikel, wahlweise erzählend, akademisch oder knapp | `/paper-analyzer` |
| [paper-comic](.claude/skills/paper-comic/SKILL.md) | Erklärt die Methode eines Papers in Bildern, als Sketchnote oder Paper-Grafik | `/paper-comic` |
| [paper-deck](.claude/skills/paper-deck/SKILL.md) | Baut aus Papern oder Artikeln eine gestaltete Präsentation (PPTX und PDF) | `/paper-deck` |
| [clean-claude-memory](.claude/skills/clean-claude-memory/SKILL.md) | Geht Claudes gespeicherte Projekt-Erinnerungen einzeln durch und räumt sie auf | `/clean-claude-memory` |

Die Paper-Skills liefern Ergebnisse auf Deutsch oder Englisch und starten auch bei passenden Anfragen in normaler Sprache. `clean-claude-memory` startet nur per Aufruf.

## Benutzen

**In diesem Repo:** Claude Code hier öffnen und den Aufruf eintippen, zum Beispiel `/paper-analyzer`.

**In allen eigenen Projekten:** den gewünschten Ordner nach `~/.claude/skills/` kopieren:

```bash
mkdir -p ~/.claude/skills
cp -r .claude/skills/paper-analyzer ~/.claude/skills/
```

`paper-comic` und `paper-deck` brauchen zusätzlich ein Werkzeug, das Bilder erzeugen kann.

## Aufbau

```text
.claude/skills/   die Skills, je ein Ordner mit einer SKILL.md
archiv/           altes Python-Skript (Tesla-Kurschart), nicht mehr gepflegt
```

`archiv/tesla-chart.py` läuft nicht ohne Weiteres: Die Kursdatei `tsla.csv` ist nicht enthalten.

## Herkunft

- Die drei Paper-Skills sind angepasste Fassungen von [zsyggg/paper-craft-skills](https://github.com/zsyggg/paper-craft-skills). Details stehen in [PAPER-CRAFT-SOURCE.md](.claude/skills/PAPER-CRAFT-SOURCE.md).
- `clean-claude-memory` ist ein übernommener Skill (Version 1.0.0), ergänzt um einen Abschnitt für Cloud-Sitzungen.
