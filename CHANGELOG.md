# Changelog

Alle nennenswerten Änderungen an den Standards. Format nach [Keep a Changelog 2.0.0](https://keepachangelog.com/en/2.0.0/), Versionen nach [Semantic Versioning](https://semver.org/).

## [0.3.0] - 2026-12-25

### Added

- Nachvollziehbarkeit für Menschen als oberste Regel für Code, mit messbaren Grenzen im Linter.
- Regeln für prüfbare Pull Requests: ein Thema, Leseführung in der Beschreibung, Merge nur nach Prüfung durch einen Menschen.
- Security: sicheres Verhalten im Fehlerfall, Protokollierung von Sicherheitsereignissen, Passwortregeln, Prüfung neuer Pakete, gepinnte GitHub Actions.
- API-Fehler einheitlich nach RFC 9457.
- Übersicht der zugrunde liegenden Standards mit Versionen im README.

### Changed

- Produktseite liegt in `site/index.html` statt `docs/index.html` und wird per GitHub Actions veröffentlicht, damit Doku aus `docs/` nicht auf der Website landet.
- Auf aktuelle Fassungen gehoben: OWASP Top 10:2025, ASVS 5.0, OpenAPI 3.2, CycloneDX 1.7, Keep a Changelog 2.0.0.
- bcrypt ist nur noch für Altsysteme vorgesehen; neue Projekte nutzen Argon2id.

## [0.2.0] - 2026-12-01

### Added

- Englisch als Sprache im Code, OpenAPI, SBOM, 12-Factor, Semantic Versioning, OWASP ASVS und Produktseite.

## [0.1.0] - 2026-12-01

### Added

- Plugin mit den Skills `architektur-code`, `dokumentation` und `security`.
