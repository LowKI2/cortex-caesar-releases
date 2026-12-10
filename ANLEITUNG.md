# Anleitung

Cortex Caesar baut und verwaltet deinen Discord-Server über eine verständliche Oberfläche. Ein eigener Bot führt aus, was du einstellst – und nur das. Alles läuft auf deinem Rechner.

> **Beta:** Bitte zuerst auf einem Test-Server ausprobieren. Rückmeldungen helfen sehr.

## 1. Was du brauchst

- Windows 10 oder 11 (mit Microsoft Edge WebView2 – ist auf aktuellen Systemen schon da)
- Einen Discord-Server, auf dem du Admin bist
- Ein paar Minuten für den eigenen Bot (Schritt 2)

## 2. Eigenen Bot anlegen

Jeder Server bekommt seinen eigenen Bot. Das ist sicherer: Ein verlorener Schlüssel betrifft nur diesen Server.

1. Im [Discord Developer Portal](https://discord.com/developers/applications) auf **New Application**, Namen vergeben (z. B. „Caesar“).
2. Links **Bot** → **Reset Token** → den Token kopieren. Er ist der Schlüssel zu deinem Bot – nie weitergeben.
3. Auf derselben Seite unter **Privileged Gateway Intents** den **Server Members Intent** einschalten (nötig für die Mitgliederliste und `/bereich mitglieder`). Den Message Content Intent braucht Caesar nicht.

## 3. Caesar starten

1. Beim Zip unter *Eigenschaften* **Zulassen** anhaken, dann entpacken. Den Ordner an einen festen Platz legen, z. B. in *Dokumente* – nicht in „Programme“, nicht direkt unter `C:\` und nicht in einen OneDrive-/Cloud-Ordner. Deine Einstellungen landen dort im Unterordner `data`.
2. **CortexCaesar.exe** doppelklicken. Beim ersten Mal warnt Windows, weil das Programm nicht signiert ist: **Weitere Informationen → Trotzdem ausführen**.
3. Der Assistent führt durch alles: Token einfügen (Caesar legt ihn im Windows-Tresor ab), Bot prüfen, **auf den Server einladen** und **Server scannen**.

Caesar startet **nur lesend**. Rechte zum Ändern gibst du später bewusst frei.

## 4. Aufbauen: Kanäle, Rollen, Rechte

Im Reiter **Aufbauen** siehst du deinen Server wie in Discord, mit den Rollen in Farbe an jedem Kanal.

- Kategorien, Kanäle und Rollen anlegen, umbenennen, verschieben.
- Rechte je Rolle in Klartext: Standard · kein Zugriff · nur lesen · sehen & schreiben · Verwalten.
- **Als Rolle ansehen** zeigt, was ein Mitglied mit bestimmten Rollen sieht.
- Alles ist erst ein **Entwurf**. **Vorschau & Übernehmen** zeigt jede Änderung, prüft sie und setzt sie dann um. Löschen nur mit Eintippen des Servernamens. Vor jedem Übernehmen speichert Caesar einen Schnappschuss.
- Für das Übernehmen braucht der Bot mehr Rechte: Knopf **Bot-Rechte erweitern** (Einladungslink mit genau den nötigen Rechten).

**Wichtig:** Den Bot nie mit **Administrator** einladen. Caesar verweigert dann die Arbeit.

## 5. Verwalten: Bereiche mit Kapitänen

Ein **Bereich** ist z. B. ein Gewerk, Team oder eine Gilde: eine **Mitglied-Rolle** plus die Kategorien, die dazugehören. **Kapitäne** nehmen Leute in ihren Bereich auf und entfernen sie – nur in ihrem eigenen. Dafür brauchen sie kein „Rollen verwalten“ (das gilt in Discord immer für den ganzen Server).

1. Reiter **Verwalten** → **+ Bereich**: Name, Mitglied-Rolle (eine vorhandene Rolle), Kategorien.
2. **Kapitän-Rolle vorbereiten**: legt die Rolle „Kapitän <Bereich>“ als Entwurf unter *Aufbauen* an – als Etikett, das die Kanäle des Bereichs sieht, ohne Moderationsrechte. Dort übernehmen, danach im Bereich als Kapitän-Rolle auswählen. Wer Kapitänen mehr geben will, stellt unter *Aufbauen* für die Kapitän-Rolle die Stufe „Verwalten“ ein – Caesar erlaubt das nur in den Kanälen des eigenen Bereichs (Achtung: dazu gehört auch Kanäle umbenennen und löschen).
3. In Discord die **Caesar-Rolle über die Bereichs- und Kapitän-Rollen ziehen** (Servereinstellungen → Rollen). Caesar kann nur Rollen vergeben, die unter seiner eigenen stehen.
4. Bei einem Mitglied **Zum Kapitän** wählen, dann **Vorschau & Übernehmen**.

Kapitäne sind gleichgestellt: Keiner kann einen anderen Kapitän entfernen. Admins, der Server-Besitzer und Bots sind für Kapitäne tabu.

## 6. Der Dienst: Befehle in Discord

Die Befehle für Kapitäne funktionieren nur, solange der **Dienst** läuft.

1. **Caesar-Dienst starten.bat** doppelklicken und das Fenster offen lassen.
2. Discord einmal neu laden (**Strg+R**), damit die Befehle erscheinen.

Für Kapitäne in Discord:

| Was | Wie |
|---|---|
| Jemanden aufnehmen | Rechtsklick auf die Person → **Apps** → **Caesar: Aufnehmen** (oder `/bereich aufnehmen`) |
| Jemanden entfernen | Rechtsklick → **Apps** → **Caesar: Entfernen** (oder `/bereich entfernen`) |
| Mitglieder anzeigen | `/bereich mitglieder` |

Ist jemand Kapitän in mehreren Bereichen, fragt Caesar nach dem Bereich. Antworten sieht nur, wer den Befehl benutzt hat. Jede Aktion steht im Discord-Audit-Log („via Cortex Caesar, <Kapitän> (Kapitän <Bereich>)“), auf Wunsch auch in einem Log-Kanal.

**Caesar-Dienst pruefen.bat** prüft Rechte, Rollen-Reihenfolge und Einstellungen und sagt, was fehlt.

## 7. Sicherheit

- **Token:** liegt im Windows-Tresor, nie in einer Datei. Wenn er doch irgendwo gelandet ist: im Developer Portal **Reset Token** – der alte ist sofort ungültig.
- **Kein Administrator** für den Bot. Rollen mit Verwaltungsrechten gehören in Discord über die Caesar-Rolle.
- Caesar prüft bei **jedem** Befehl frisch in Discord, ob die Person Kapitän ist und ob die vergebene Rolle harmlos ist (keine Verwaltungs- oder Moderationsrechte). Die Kapitän-Rolle darf höchstens „Verwalten“ im eigenen Bereich haben.
- Die Oberfläche läuft nur auf deinem Rechner (127.0.0.1) und ist mit einem Sitzungs-Schlüssel geschützt, den nur das Caesar-Fenster kennt. Keine Telemetrie, keine Cloud.

## 8. Grenzen der Beta

- Der Dienst läuft nur, solange der Rechner an ist und das Fenster offen bleibt.
- Kein automatisches Update: neue Version herunterladen und die beiden `.exe`-Dateien ersetzen. Der Ordner `data` bleibt.
- Noch nicht dabei: Gast-Stufe (nur lesen), Beitrittsanfragen mit Annehmen-Knopf, Einrichtungsassistent mit Server-Typen.
- Die Selbst-Freischaltung in einem Landing-Kanal (Knopf → Rolle) gibt es schon, sie wird in der Beta noch über die Kommandozeile eingerichtet: Eingabeaufforderung im Caesar-Ordner öffnen, `CortexCaesar-Dienst.exe --help` zeigt alle Befehle mit Beispielen.
- Unter Windows 11 mit eingeschalteter „Intelligenter App-Steuerung“ (Smart App Control) startet das unsignierte Programm nicht.
