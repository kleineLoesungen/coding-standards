---
name: security
description: Security-Standards für alle Projekte. Immer anwenden, wenn Code Eingaben verarbeitet, Daten speichert, Authentifizierung/Berechtigungen, Secrets, Netzwerk, Dateien, Abhängigkeiten, Releases oder Deployment betrifft — und bei jedem Code-Review.
---

# Security

Ziel: Die typischen Fehler (OWASP Top 10:2025) gar nicht erst machen.

Maßstab ist **OWASP ASVS 5.0, Level 1** als Mindestniveau für jede Anwendung mit Netzwerkzugang. Verarbeitet sie personenbezogene Daten oder hat sie Nutzerkonten, gezielt die Level-2-Anforderungen zu Authentifizierung, Sessions und Zugriffskontrolle prüfen. Die Punkte unten sind die Kurzfassung und gehen stellenweise bewusst über Level 1 hinaus (z. B. SBOM, Security-Header, Protokollierung); bei Unsicherheit gilt der ASVS. Anforderungen mit Version zitieren, z. B. `v5.0.0-8.2.2`.

## Eingaben und Ausgaben

- **Allen Eingaben misstrauen** — Formulare, URL-Parameter, Header, Dateien, Antworten fremder APIs. Am Rand validieren (Typ, Länge, Format, erlaubte Werte), am besten mit Schema (z. B. Zod, serde, Symfony Validator).
- **Datenbank nur mit Parametern** (Prepared Statements/ORM), nie Strings zusammenbauen.
- **Ausgaben kontextgerecht escapen** (HTML, Attribute, URLs). Kein `innerHTML`/`v-html`/`|raw` mit Nutzerdaten.
- **Keine Shell-Befehle mit Nutzereingaben.** Wenn unvermeidbar: Argumente als Liste übergeben, nie über eine Shell.
- **Dateipfade aus Eingaben** normalisieren und auf erlaubtes Verzeichnis prüfen (Path Traversal). Uploads nach Typ und Größe begrenzen.
- **Nur erlaubte Felder** annehmen und ausgeben, nie ganze Datenobjekte durchreichen (Mass Assignment, ungewollt sichtbare Felder).

## Authentifizierung und Berechtigung

- Etablierte Bibliotheken nutzen, nichts selbst bauen. Passwörter mit Argon2id speichern (mindestens 19 MiB Speicher, 2 Iterationen, Parallelität 1), ersatzweise scrypt; bcrypt nur in Altsystemen.
- **Passwortregeln:** mindestens 8 Zeichen, empfohlen 15; gegen Liste häufiger Passwörter prüfen; keine Pflicht für Sonderzeichen, kein regelmäßiger Zwangswechsel, Einfügen aus Passwortmanagern erlauben. Bei sensiblen Daten zweiten Faktor oder Passkeys anbieten.
- **Berechtigung serverseitig bei jeder Anfrage prüfen** — auch für Objekte per ID (darf dieser Nutzer genau diesen Datensatz?).
- Sessions/Cookies: `HttpOnly`, `Secure`, `SameSite`. Schutz gegen CSRF bei zustandsändernden Anfragen.
- Rate Limiting für Login und andere teure oder sensible Endpunkte.

## Secrets

- **Nie Secrets im Repo** — auch nicht in Tests, Beispielen oder Commit-Historie. `.env` steht in `.gitignore`, eine `.env.example` ohne echte Werte liegt bei.
- Secrets kommen aus Umgebungsvariablen oder einem Secret-Store.
- Ist ein Secret einmal committed, gilt es als kompromittiert: sofort rotieren.

## Daten

- Nur speichern, was gebraucht wird (Datensparsamkeit, DSGVO).
- Keine Passwörter, Tokens oder personenbezogenen Daten in Logs.
- Fehlermeldungen an Nutzer ohne Stacktraces oder interne Details.
- Externe Verbindungen nur über HTTPS/TLS; Zertifikatsprüfung nie abschalten.

## Fehler und Protokollierung

- **Im Fehlerfall sicher bleiben (fail closed).** Schlägt eine Prüfung fehl oder ist ein Dienst nicht erreichbar, wird der Zugriff verweigert und die Transaktion zurückgerollt.
- **Sicherheitsereignisse protokollieren:** Anmeldungen (erfolgreich und fehlgeschlagen), verweigerte Zugriffe, unerwartete Fehler — mit Zeit (UTC), Nutzer-ID und Aktion. Bei Auffälligkeiten soll jemand benachrichtigt werden.

## Abhängigkeiten und Betrieb

- **Jedes neue Paket vor der Installation prüfen:** Existiert es wirklich unter genau diesem Namen, wer pflegt es, wann kam der letzte Release? KI-Assistenten erfinden Paketnamen, die Angreifer dann registrieren.
- Lockfile committen. Regelmäßig auf bekannte Lücken prüfen (`npm audit`, `cargo audit`, `composer audit`) und Updates einspielen (z. B. Dependabot).
- **SBOM pro Release** im Format CycloneDX (aktuell 1.7, ECMA-424) erzeugen und dem Release beilegen (z. B. `@cyclonedx/cyclonedx-npm`, `cargo-cyclonedx`, `cyclonedx/cyclonedx-php-composer` oder sprachübergreifend Syft), am besten automatisch in der CI.
- **GitHub Actions** auf vollständige Commit-SHA pinnen (Version als Kommentar), mit minimalen `permissions` pro Job; Dependabot für `github-actions` hält die SHAs aktuell.
- Container und Dienste laufen nicht als root; nur nötige Ports öffnen.
- Security-Header setzen (Content-Security-Policy, `X-Content-Type-Options`, HSTS), wo die Anwendung Web ausliefert.

## Im Review

Bei jeder Änderung kurz prüfen: Neue Eingabe? Neue Berechtigung? Neues Secret? Neue Abhängigkeit? Was passiert im Fehlerfall? Wenn etwas zutrifft, die Punkte oben abhaken.
