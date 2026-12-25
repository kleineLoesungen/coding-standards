# coding-standards

Einheitliche Qualitäts-Standards für alle Projekte von kleineLoesungen — als Plugin für Claude Code.

Das Repo ist ein Claude-Code-Marketplace mit einem Plugin `coding-standards`. Es enthält drei Skills, die Claude automatisch lädt, wenn sie zur Aufgabe passen:

| Skill | Inhalt |
| --- | --- |
| `architektur-code` | Nachvollziehbarkeit für Menschen, Architektur, Code-Qualität, 12-Factor-Betrieb, Tests, Pull Requests, SemVer |
| `dokumentation` | Kommentare, README, Produktseite, OpenAPI, ADRs, Changelog, CLAUDE.md |
| `security` | OWASP ASVS 5.0 Level 1: Eingaben, Auth, Secrets, Daten, Fehlerverhalten, Abhängigkeiten, SBOM |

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

## Zugrunde liegende Standards

Zuletzt gegen die offiziellen Quellen geprüft: 2026-12-25.

| Thema | Standard | Version |
| --- | --- | --- |
| Security-Anforderungen | [OWASP ASVS](https://github.com/OWASP/ASVS) | 5.0.0 |
| Security-Risiken | [OWASP Top 10](https://top10.owasp.org/2025/0x00_2025-Introduction/) | 2025 |
| Passwörter | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) | laufend |
| KI-Assistenten | [OpenSSF-Leitfaden](https://best.openssf.org/Security-Focused-Guide-for-AI-Code-Assistant-Instructions) | 2025-08-01 |
| SBOM | [CycloneDX / ECMA-424](https://ecma-international.org/publications-and-standards/standards/ecma-424/) | 1.7 |
| API-Beschreibung | [OpenAPI](https://spec.openapis.org/oas/v3.2.0.html) | 3.2.0 |
| API-Fehler | [RFC 9457](https://datatracker.ietf.org/doc/html/rfc9457) | 2023 |
| Versionierung | [Semantic Versioning](https://semver.org/) | 2.0.0 |
| Changelog | [Keep a Changelog](https://keepachangelog.com/en/2.0.0/) | 2.0.0 |
| Commits | [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) | 1.0.0 |
| Betrieb | [Twelve-Factor App](https://12factor.net/) | laufend |
| Code-Review | [Google Engineering Practices](https://google.github.io/eng-practices/review/reviewer/looking-for.html) | laufend |

## Standards ändern

1. Skill unter `plugins/coding-standards/skills/<name>/SKILL.md` anpassen.
2. `version` in `plugins/coding-standards/.claude-plugin/plugin.json` erhöhen.
3. Eintrag in `CHANGELOG.md` ergänzen.
4. `claude plugin validate .` ausführen, dann PR.

Regel für Inhalte: nur, was wirklich gilt und Wirkung hat. Kurz bleiben — jede Zeile kostet Kontext.
