---
name: dokumentation
description: Standards für Dokumentation im Code und der Anwendung (README, Produktseite site/index.html, API-Doku nach OpenAPI, Architektur-Entscheidungen, Changelog). Anwenden, wenn Code geschrieben oder geändert wird, ein Projekt angelegt wird, Features, Abläufe oder API-Endpunkte dazukommen oder sich ändern oder Dokumentation erstellt bzw. aktualisiert wird.
---

# Dokumentation

Ziel: Ein neuer Mensch (oder ein Claude ohne Kontext) kann das Projekt in 10 Minuten starten und versteht, warum es so gebaut ist.

## Im Code

- **Kommentare auf Englisch** und sie erklären das Warum, nicht das Was. Was der Code tut, sollen Namen und Struktur zeigen.
- **Öffentliche Schnittstellen** (exportierte Funktionen, Klassen, API-Endpunkte) haben einen Doc-Kommentar im Format der Sprache (TSDoc, rustdoc, PHPDoc): Zweck, Parameter, Rückgabe, mögliche Fehler.
- **Workarounds und Besonderheiten** bekommen einen Kommentar mit Grund und ggf. Link (Issue, Doku).
- `TODO` nur mit Kontext: `// TODO(reason): what is missing`.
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

## APIs

- Jede HTTP-API ist in einer **OpenAPI-Spezifikation** beschrieben: `openapi.yaml` im Repo, von Hand gepflegt oder aus dem Code generiert, pro Projekt einheitlich. Version 3.2, oder 3.1, solange Generator oder Linter des Projekts 3.2 nicht unterstützen.
- Die Spezifikation ist die verbindliche Quelle: Pfade, Parameter, Request/Response-Schemas, Fehlerantworten, Authentifizierung und je ein Beispiel.
- Fehlerantworten im Format **Problem Details** (RFC 9457, `application/problem+json`) statt eines eigenen Formats.
- Die Spezifikation wird im selben Commit wie die API-Änderung angepasst und per Linter geprüft (z. B. Redocly CLI oder Spectral), am besten in der CI.
- Breaking Changes nur mit neuer API-Version (z. B. `/v2/`) und Eintrag im Changelog.

## Für Nutzer

- Sichtbare Änderungen kommen in `CHANGELOG.md` nach **Keep a Changelog 2.0.0**: aus Nutzersicht formuliert, kein Abzug der Commits. Breaking Changes beginnen mit `**Breaking:**` und nennen den Weg zum Umstieg.
- Braucht die Bedienung mehr als die Produktseite zeigt, gibt es zusätzlich eine Anleitung (`docs/benutzung.md` oder in der App selbst).

## Produktseite (Pflicht in jedem Projekt)

Eine einfache Seite, die Nutzern die App vorstellt — `site/index.html`. Der Ordner `site/` enthält nur, was öffentlich sein soll; interne Doku (ADRs usw.) bleibt in `docs/`.

**Technik**
- Genau eine HTML-Datei: CSS inline im `<style>`, höchstens wenig Vanilla-JS, kein Framework, kein Build-Schritt.
- Keine externen Ressourcen (CDNs, Web-Fonts, Tracking) — Systemschriften verwenden. Bilder nur als lokale Dateien unter `site/img/`.
- Responsiv und auf dem Smartphone gut lesbar; sinnvolle `<title>`- und `<meta name="description">`-Angaben.
- Veröffentlicht wird per GitHub Actions: die Vorlage `templates/pages.yml` aus diesem Skill-Ordner als `.github/workflows/pages.yml` ins Projekt kopieren. Die SHAs der Actions dabei auf den neuesten Release aktualisieren. Einmalig im Repo unter Settings → Pages die Quelle „GitHub Actions“ wählen (dem Nutzer als Hinweis geben).

**Inhalt, in dieser Reihenfolge**
1. **Kopf:** Name der App und ein Satz, welches Problem sie löst.
2. **Key-Features:** 3–6 Kacheln mit je Titel und einem Satz Nutzen — aus Sicht des Nutzers, nicht der Technik.
3. **Anwendungsbeispiele:** 2–4 typische Abläufe als nummerierte Schritte („So planst du ein Training: 1. … 2. … 3. …“), wo möglich mit Screenshot.
4. **Loslegen:** Link zur App, Download oder Installationsbefehl.
5. **Fuß:** aktuelle Version, Link zum Repo und zum Changelog.

**Regeln**
- Sprache der Seite ist die Sprache der Nutzer der App (nicht zwingend Englisch wie der Code).
- Nur beschreiben, was die App wirklich kann — keine geplanten Features.
- Kommt ein Feature dazu oder ändert sich ein Ablauf, wird die Seite im selben Commit angepasst.

## Für Claude

- Jedes Projekt hat eine knappe `CLAUDE.md`: Zweck, Befehle (Build, Test, Lint), Besonderheiten. Keine Wiederholung dieser Standards.
- Wenn eine Änderung README, Konfiguration oder Bedienung betrifft, wird die Dokumentation im selben Commit angepasst.
