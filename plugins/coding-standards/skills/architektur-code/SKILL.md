---
name: architektur-code
description: Standards für Architektur und Code mit Fokus auf Wartbarkeit. Immer anwenden, wenn Code geschrieben, geändert, refaktoriert oder reviewt wird oder Struktur- und Betriebs-Entscheidungen anstehen (neue Module, Abhängigkeiten, Datenmodelle, Konfiguration, Deployment, Logging, Releases).
---

# Architektur & Code

Ziel: Code, den man in einem Jahr ohne Kontext noch versteht und gefahrlos ändern kann.

## Architektur

- **Einfach vor clever.** Die einfachste Lösung, die die Anforderung erfüllt. Keine Abstraktion auf Vorrat — erst beim dritten ähnlichen Fall verallgemeinern.
- **Klare Schichten.** Fachlogik getrennt von Ein-/Ausgabe (UI, HTTP, Datenbank, Dateisystem). Fachlogik ist ohne diese testbar.
- **Abhängigkeiten zeigen nach innen.** Fachlogik kennt keine Frameworks; Adapter am Rand übersetzen.
- **Struktur nach Fachlichkeit**, nicht nach Technik (`features/invoice/` statt `controllers/`, `services/`), sobald ein Projekt mehr als eine Handvoll Dateien hat.
- **Neue Abhängigkeiten bewusst.** Nur aufnehmen, wenn sie aktiv gepflegt sind und spürbar Aufwand sparen. Wenige Zeilen eigener Code sind oft besser als ein Paket.
- **Konfiguration** kommt aus Umgebung/Config-Datei, nie hart im Code.

## Code

- **Sprache im Code ist Englisch:** Bezeichner, Kommentare, Doc-Kommentare, Log-Meldungen, Commit-Messages und Branch-Namen. Texte für Nutzer (UI, Fehlermeldungen in der Oberfläche) in der Sprache der Anwendung, ausgelagert statt hart im Code.
- **Namen erklären Absicht.** Funktionen als Verb (`calculateTotal`), Booleans als Frage (`isActive`, `hasAccess`). Keine unklaren Abkürzungen.
- **Kleine Einheiten.** Eine Funktion macht eine Sache; über ~40 Zeilen oder mehr als 3 Verschachtelungsebenen ist ein Signal zum Aufteilen. Früh zurückkehren statt tief verschachteln.
- **Typen nutzen.** Strikteste sinnvolle Einstellung des Compilers/Linters (z. B. `strict` in TypeScript, Clippy in Rust, `declare(strict_types=1)` in PHP). Kein `any`/Unterdrücken ohne Kommentar mit Begründung.
- **Fehler explizit behandeln.** Nie still verschlucken. Fehler dort behandeln, wo man sinnvoll reagieren kann, sonst mit Kontext weiterreichen. Nutzern verständliche Meldungen, Logs mit Details.
- **Keine Duplikate von Fachlogik.** Gleiche Regel an genau einer Stelle.
- **Kein toter Code**, keine auskommentierten Blöcke — dafür gibt es Git.
- **Formatter und Linter** des Ökosystems verwenden und Warnungen beheben, nicht ignorieren.

## Betrieb von Web-Apps und Diensten (12-Factor)

Gilt für Server-Anwendungen und APIs, nicht für Desktop- oder CLI-Apps.

- **Konfiguration nur über Umgebungsvariablen**; dieselbe Build-Version läuft unverändert in Dev, Test und Produktion.
- **Unterstützende Dienste** (Datenbank, Cache, Mail, Storage) nur per URL/Config angebunden und ohne Code-Änderung austauschbar.
- **Build, Release, Run getrennt:** Build erzeugt ein Artefakt (z. B. Docker-Image), das mit Konfiguration ausgerollt wird. Am laufenden System wird nichts geändert.
- **Zustandslos:** Sessions, Uploads und Jobs liegen in Datenbank, Cache oder Storage — nie im Prozess-Speicher oder auf der lokalen Platte.
- **Eigener HTTP-Server auf einem Port**, TLS und Domain übernimmt ein Reverse-Proxy davor.
- **Skalieren über mehr Prozesse/Container**; Web und Hintergrund-Jobs als getrennte Prozesse.
- **Schnell starten, sauber beenden:** Bei SIGTERM laufende Anfragen abschließen, Verbindungen schließen, dann beenden. Ein Health-Endpoint (`/health`) meldet Bereitschaft.
- **Dev wie Prod:** lokal dieselben Dienste wie in Produktion (z. B. Postgres statt SQLite), am einfachsten per `docker-compose.yml` im Repo.
- **Logs nach stdout/stderr**, strukturiert (JSON) mit Level und Zeitstempel — keine eigenen Logdateien.
- **Migrationen und Admin-Aufgaben** als versionierte Befehle im Repo, die mit demselben Code und derselben Config laufen — nie per Hand in der Datenbank.

## Tests

- Fachlogik hat Unit-Tests; kritische Abläufe (Login, Speichern, Bezahlen o. Ä.) mindestens einen End-to-End- oder Integrationstest.
- Jeder behobene Bug bekommt einen Test, der ihn reproduziert.
- Tests sind lesbar: ein Verhalten pro Test, Name beschreibt das erwartete Verhalten.

## Änderungen

- Kleine, in sich abgeschlossene Commits im Format Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`).
- Versionen nach **Semantic Versioning** (`MAJOR.MINOR.PATCH`): MAJOR bei Breaking Changes, MINOR bei neuen Funktionen, PATCH bei Fehlerbehebungen. Releases als Git-Tag `vX.Y.Z` mit Eintrag im Changelog. Vor `1.0.0` darf sich alles ändern.
- Refactoring und Verhaltensänderung nicht im selben Commit.
- Vor Abschluss: Build, Linter und Tests laufen grün.
