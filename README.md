# coding-standards

Einheitliche Qualitäts-Standards für alle Projekte von kleineLoesungen — als Plugin für Claude Code.

Das Repo ist ein Claude-Code-Marketplace mit einem Plugin `coding-standards`. Es enthält drei Skills, die Claude automatisch lädt, wenn sie zur Aufgabe passen:

| Skill | Inhalt |
| --- | --- |
| `architektur-code` | Architektur, Code-Qualität, 12-Factor-Betrieb, Tests, Commits, SemVer — Fokus Wartbarkeit |
| `dokumentation` | Kommentare, README, Produktseite, OpenAPI, ADRs, Changelog, CLAUDE.md |
| `security` | OWASP ASVS Level 1: Eingaben, Auth, Secrets, Daten, Abhängigkeiten, SBOM |

Manuell aufrufen geht auch, z. B. `/coding-standards:security`.

## In einem Projekt einbinden

`templates/settings.json` als `.claude/settings.json` ins Projekt kopieren (oder die Einträge in eine bestehende Datei übernehmen) und committen. Claude Code bietet beim Öffnen des Projekts an, den Marketplace hinzuzufügen und das Plugin zu installieren.

Manuell geht es so:

```bash
claude plugin marketplace add kleineLoesungen/coding-standards
claude plugin install coding-standards@kleineloesungen
```

Für die Produktseite (`site/index.html`) zusätzlich `plugins/coding-standards/skills/dokumentation/templates/pages.yml` als `.github/workflows/pages.yml` übernehmen und einmalig unter Settings → Pages die Quelle „GitHub Actions“ wählen. Das erledigt Claude beim Anlegen der Seite selbst – bis auf die Einstellung.

In die Projekt-`CLAUDE.md` gehören nur projektspezifische Dinge — die Standards stehen hier.

## Standards ändern

1. Skill unter `plugins/coding-standards/skills/<name>/SKILL.md` anpassen.
2. `version` in `plugins/coding-standards/.claude-plugin/plugin.json` erhöhen.
3. `claude plugin validate .` ausführen, dann PR.

Regel für Inhalte: nur, was wirklich gilt und Wirkung hat. Kurz bleiben — jede Zeile kostet Kontext.
