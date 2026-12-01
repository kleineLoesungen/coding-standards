---
name: dokumentation
description: Standards für Dokumentation im Code und der Anwendung (README, Architektur-Entscheidungen, Changelog). Anwenden, wenn Code geschrieben oder geändert wird, ein Projekt angelegt wird, Features dazukommen oder Dokumentation erstellt bzw. aktualisiert wird.
---

# Dokumentation

Ziel: Ein neuer Mensch (oder ein Claude ohne Kontext) kann das Projekt in 10 Minuten starten und versteht, warum es so gebaut ist.

## Im Code

- **Kommentare erklären das Warum**, nicht das Was. Was der Code tut, sollen Namen und Struktur zeigen.
- **Öffentliche Schnittstellen** (exportierte Funktionen, Klassen, API-Endpunkte) haben einen Doc-Kommentar im Format der Sprache (TSDoc, rustdoc, PHPDoc): Zweck, Parameter, Rückgabe, mögliche Fehler.
- **Workarounds und Besonderheiten** bekommen einen Kommentar mit Grund und ggf. Link (Issue, Doku).
- `TODO` nur mit Kontext: `// TODO(grund): was fehlt`.
- Kommentare werden mit dem Code geändert — veraltete Kommentare sind schlimmer als keine.

## README.md (Pflicht in jedem Projekt)

In dieser Reihenfolge, kurz gehalten:

1. **Was** — ein, zwei Sätze, wofür die Anwendung da ist.
2. **Schnellstart** — Voraussetzungen und die Befehle zum Installieren, Starten und Testen (kopierbar).
3. **Konfiguration** — alle Umgebungsvariablen/Einstellungen mit Bedeutung und Beispielwert (Beispiel-Datei wie `.env.example` mitliefern).
4. **Aufbau** — die wichtigsten Ordner in je einer Zeile.
5. **Deployment/Betrieb** — falls relevant: wie und wohin.

## Entscheidungen

- Wichtige Architektur-Entscheidungen (Framework, Datenbank, Auth, Datenmodell) als kurze ADR in `docs/adr/NNNN-titel.md`: Kontext, Entscheidung, Konsequenzen. Eine halbe Seite reicht.

## Für Nutzer

- Sichtbare Änderungen kommen in `CHANGELOG.md` (Format: Keep a Changelog).
- Hat die Anwendung Endnutzer, gibt es eine kurze Bedienungsanleitung (`docs/benutzung.md` oder in der App selbst).

## Für Claude

- Jedes Projekt hat eine knappe `CLAUDE.md`: Zweck, Befehle (Build, Test, Lint), Besonderheiten. Keine Wiederholung dieser Standards.
- Wenn eine Änderung README, Konfiguration oder Bedienung betrifft, wird die Dokumentation im selben Commit angepasst.
