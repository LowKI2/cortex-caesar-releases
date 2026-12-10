# Cortex Caesar

**Discord-Server verständlich aufbauen und verwalten – mit eigenem Bot, ohne Administrator-Recht.**

Discord-Rechte sind ein Labyrinth aus Häkchen. Cortex Caesar zeigt deinen Server wie in Discord, du stellst in Klartext ein, Caesar prüft alles und setzt es erst um, wenn du es übernimmst. Alles läuft auf deinem Rechner, mit einem Bot, der nur dir gehört.

> **Beta** – bitte zuerst auf einem Test-Server ausprobieren.

## Download

**[CortexCaesar-Windows.zip (neueste Version)](https://github.com/LowKI2/cortex-caesar-releases/releases/latest/download/CortexCaesar-Windows.zip)** · [alle Versionen](https://github.com/LowKI2/cortex-caesar-releases/releases)

Windows 10/11, kein Python nötig. Entpacken, `CortexCaesar.exe` starten, der Assistent führt durch Bot, Token und Einladung. Ausführlich: [Anleitung](ANLEITUNG.md).

## Was Caesar kann

**Bereiche mit Kapitänen**
Teams, Gewerke oder Gilden als Bereiche. Kapitäne nehmen Leute nur in *ihren* Bereich auf und entfernen sie wieder – per Rechtsklick auf die Person → Apps → *Caesar: Aufnehmen*. Dafür brauchen sie kein „Rollen verwalten“, das in Discord immer für den ganzen Server gilt. Kapitäne sind gleichgestellt, Admins und Bots sind tabu. Jede Aktion steht im Audit-Log.

**Aufbauen mit Vorschau**
Kategorien, Kanäle, Rollen und Rechte als Entwurf: Standard · kein Zugriff · nur lesen · sehen & schreiben · Verwalten. „Als Rolle ansehen“ zeigt, was ein Mitglied sieht. Vor dem Übernehmen eine Liste aller Änderungen, Prüfung auf Fehler und gefährliche Rechte, Schnappschuss für Rückgängig.

**Selbst-Freischaltung**
Neue klicken in einem Landing-Kanal, warum sie da sind, und bekommen ihren Bereich – optional mit Eingabe (z. B. Charaktername als Spitzname).

**Sicherheit zuerst**
- Ein eigener Bot pro Server, Token im Windows-Tresor.
- Bot mit Administrator-Recht? Caesar verweigert die Arbeit.
- Rollen, die Kapitäne vergeben (und die man sich selbst freischalten kann), haben keine Verwaltungsrechte – frisch geprüft bei jeder Vergabe. Die Kapitän-Rolle selbst ist ein Etikett; auf Wunsch darf sie höchstens „Verwalten“ in den Kanälen ihres eigenen Bereichs haben.
- Die Oberfläche läuft nur auf deinem Rechner und ist mit einem Sitzungs-Schlüssel geschützt – andere Programme oder Benutzer auf dem PC kommen nicht hinein.
- Keine Telemetrie, keine Cloud. Details: [Datenschutz](DATENSCHUTZ.md).

## Hinweise

- Das Programm ist nicht digital signiert. Windows SmartScreen fragt beim ersten Start: *Weitere Informationen → Trotzdem ausführen*.
- Die Befehle für Kapitäne laufen, solange der Caesar-Dienst auf deinem Rechner läuft.
- Freeware, ohne Gewähr: [Lizenz](LIZENZ.txt). Der Quellcode ist nicht öffentlich.
- Unabhängiges Projekt von BZi Studio, keine Verbindung zu Discord.

[Änderungen](CHANGELOG.md)
