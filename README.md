# WISSORA

WISSORA ist ein eigenes, deutschsprachiges Wissenslexikon. Besucher können veröffentlichte Artikel lesen und durchsuchen. Schreiben und Verwalten ist nur für freigeschaltete Administratoren möglich.

## Funktionen

- Öffentliche Startseite, Artikelliste und Suche
- Artikel lesen, erstellen, bearbeiten, veröffentlichen und löschen
- Registrierung mit automatisch erzeugtem Anzeigenamen und E-Mail-Adresse
- E-Mail-Bestätigung vor der ersten Anmeldung
- Rollen: Leser, Admin und Hauptadministrator
- Nur der Hauptadministrator kann Admin-Rechte vergeben oder entziehen
- PostgreSQL-Datenbank und serverseitige Sitzungen

## Render-Deployment

1. In Render **New → Blueprint** auswählen.
2. Das GitHub-Repository `Lianus57/Wikipedia` verbinden.
3. Render liest die Einstellungen aus `render.yaml`. Webservice und PostgreSQL-Datenbank anlegen lassen.
4. Im Webservice unter **Environment** die Variablen setzen:

| Key | Wert |
| --- | --- |
| `OWNER_EMAIL` | E-Mail-Adresse des Hauptadministrator-Kontos |
| `BASE_URL` | Vollständige Render-URL, z. B. `https://henry-wiki.onrender.com` |
| `SMTP_HOST` | SMTP-Server des E-Mail-Anbieters |
| `SMTP_PORT` | `587` (oder der Port deines Anbieters) |
| `SMTP_USER` | SMTP-Benutzername |
| `SMTP_PASS` | SMTP-Passwort bzw. App-Passwort |
| `SMTP_FROM` | Absenderadresse für Bestätigungsmails |

`DATABASE_URL` und `SESSION_SECRET` werden durch den Blueprint eingerichtet. `NODE_ENV` wird auf `production` gesetzt.

**Wichtig:** SMTP-Zugangsdaten ausschließlich in Render unter Environment eintragen. Niemals in GitHub-Dateien oder im Chat veröffentlichen.

## Hauptadministrator einrichten

- `OWNER_EMAIL` auf die gewünschte Betreiber-E-Mail setzen.
- Mit genau dieser E-Mail-Adresse über die Website registrieren.
- Nach erfolgreicher E-Mail-Bestätigung erhält dieses Konto die Rolle `owner`.
- Der angezeigte Betreibername dieses Kontos lautet **Henry Schneider**.
- Im Dashboard kann der Hauptadministrator weitere bestätigte Konten zu Admins machen oder Admin-Rechte wieder entziehen.

Die Betreiber-E-Mail wird nicht als öffentlicher Anzeigename verwendet.

## Lokal starten

Node.js 20 oder neuer und eine PostgreSQL-Datenbank werden benötigt.

1. `npm install`
2. Eine lokale `.env` anhand von `.env.example` erstellen und Werte eintragen.
3. `npm start`

Gesundheitsprüfung: `/health`

## Sicherheit und Inhalte

Passwörter werden gehasht gespeichert. Bestätigungslinks laufen nach 24 Stunden ab. Nur Inhalte veröffentlichen, die du rechtmäßig teilen darfst. Keine privaten Kontaktdaten oder sensiblen Angaben anderer Personen ohne Erlaubnis veröffentlichen.
