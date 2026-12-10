# Datenschutz

Cortex Caesar läuft vollständig auf deinem Rechner. Es gibt keinen Server von BZi Studio, keine Telemetrie, keine Analyse und keine Cloud. Caesar spricht nur mit Discord – über die offizielle Schnittstelle und mit deinem eigenen Bot.

> Keine Rechtsberatung. Wenn du Caesar für eine größere Community oder einen Verein einsetzt, prüfe deine eigenen Pflichten (z. B. Hinweis an die Mitglieder, siehe unten).

## Was Caesar speichert – und wo

Alles liegt im Ordner `data` neben der exe. Löschst du den Ordner, ist alles weg.

| Datei | Inhalt |
|---|---|
| `app.json` | deine Bots: Anzeigename, Name und Application-ID des Bots. Der Anzeigename steht auch als Grund im Discord-Audit-Log. |
| `<bot>/scan-<server>.json`, `letzter-scan.json` | Aufbau des Servers: Servername, Rollen, Kanäle, Rechte. Bei Rechten für einzelne Personen steht deren Discord-ID dabei. **Keine Nachrichten.** |
| `<bot>/entwurf-<server>.json` | dein Entwurf unter „Aufbauen“ (wie der Scan, inkl. Kanalbeschreibungen und ggf. Personen-IDs bei Einzelrechten) |
| `<bot>/schnappschuesse/` | Stand des Servers vor jedem Übernehmen (für „Rückgängig“), Inhalt wie beim Scan |
| `<bot>/verwalten-<server>.json` | Bereiche und **Kapitäne (Discord-IDs der Kapitäne)**, optional Log-Kanal |
| `<bot>/bereiche-<server>.json` | Einstellungen der Selbst-Freischaltung (Rollen, Kanal, Texte) |
| `<bot>/nachrichten-<server>.json` | Kanal- und Nachrichten-IDs der Info-Nachrichten, die Caesar postet |
| `<bot>/protokoll.jsonl`, `dienst.jsonl` | Zeit, Kürzel des Servers, Bereich bzw. Zahl und Art der Änderungen, Ergebnis – **keine Personen-IDs, keine Personennamen** (bei „Aufbauen“ können Rollen- und Kanalnamen dabei sein) |

Der **Bot-Token** liegt nicht in diesen Dateien, sondern in der Windows-Anmeldeinformationsverwaltung (Tresor) deines Benutzerkontos.

Die **Mitgliederliste** im Reiter „Verwalten“ liest Caesar nur live von Discord, wenn du ihn öffnest. Sie wird nicht gespeichert.

Die Fensteranzeige nutzt Microsoft WebView2; Windows kann dafür temporäre Dateien in deinem Benutzerordner anlegen.

## Was Caesar an Discord schickt

- Lesen: Rollen, Kanäle, Rechte, Mitglieder (für die Mitgliederliste und Prüfungen).
- Schreiben, nur wenn du es übernimmst oder ein Kapitän einen Befehl nutzt: Rollen und Kanäle anlegen/ändern, Rollen an Personen vergeben oder entziehen, Spitznamen (bei der Selbst-Freischaltung mit Charaktername), Nachrichten des Bots, das Profilbild des Bots (wenn du eins setzt) und die Befehle für Kapitäne (werden beim Start des Dienstes in Discord eingerichtet).
- Jede Änderung trägt einen Grund im Discord-Audit-Log, z. B. „via Cortex Caesar, Kapitän X (Kapitän Bühne)“. Das Audit-Log sehen Admins des Servers.

## Hinweis an deine Mitglieder (Vorlage)

> Auf diesem Server hilft der Bot **Caesar** bei der Rollenvergabe. Kapitäne können Mitglieder über Caesar in ihren Bereich aufnehmen und daraus entfernen. Caesar speichert dafür beim Server-Admin, wer Kapitän ist, und liest Rollen und Mitgliederliste von Discord. Nachrichten liest Caesar nicht. Jede Änderung steht im Audit-Log des Servers. Fragen an: <Admin>.

## Löschen

1. Im Fenster unter **Bot & Zugang** den Token löschen und den Bot entfernen.
2. Den Ordner `data` löschen. Ist er schon weg: in der Windows-Anmeldeinformationsverwaltung („Windows-Anmeldeinformationen“) die Einträge mit `cortex-caesar` entfernen.
3. In Discord den Bot vom Server werfen (Servereinstellungen → Integrationen) und im Developer Portal die Application löschen.
