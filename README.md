<p align="center">
  <img src="logo.png" width="128" height="128" alt="NAS-Sync-Logo">
</p>

<h1 align="center">NAS Sync</h1>

<p align="center">
  Hält Ordner zwischen einem Windows-PC und einem NAS synchron – z. B. OneNote-Notizbücher.<br>
  Läuft unauffällig im Hintergrund mit einem Symbol im Infobereich.
</p>

<p align="center">
  <a href="https://github.com/phillipunzen/nas-sync-releases/releases/latest"><b>⬇ Neueste Version herunterladen</b></a>
</p>

---

## Was das Programm macht

- **Zwei-Wege-Abgleich:** Lokal geändert → aufs NAS. Auf dem NAS neuer → auf den PC. Auf beiden Seiten geändert → Sie entscheiden, welche Version bleibt (oder behalten beide).
- **Betriebsarten:** Zwei-Wege, *Nur hochladen* (PC → NAS) oder *Nur herunterladen* (NAS → PC); Löschungen wahlweise übertragen.
- **Ganze Ordner** inklusive Unterordnern, mit Ausschlussmustern (z. B. `*.tmp`, `bin`, `obj`).
- **Ältere Versionen:** Überschriebene und gelöschte Dateien werden platzsparend als ZIP gesichert und lassen sich wiederherstellen.
- **Verlauf:** Wann wurde was hoch- oder heruntergeladen, gelöscht oder wiederhergestellt – filterbar und durchsuchbar.
- **Hinweis beim Herunterfahren**, wenn noch Änderungen nicht auf dem NAS sind – Sie entscheiden, ob trotzdem heruntergefahren wird.
- **Automatische Updates:** Neue Versionen werden gemeldet und auf Wunsch geprüft installiert.

## Download und Installation

Auf der [Release-Seite](https://github.com/phillipunzen/nas-sync-releases/releases/latest) `NasSync-Setup-<version>.exe` herunterladen und ausführen (Windows 10/11, 64 Bit). Ein separates .NET ist nicht nötig.

Da der Installer nicht signiert ist, zeigt SmartScreen ggf. „Der Computer wurde durch Windows geschützt“ → *Weitere Informationen* → *Trotzdem ausführen*.

Die Prüfsumme jeder Version steht in `SHA256SUMS.txt`. Das Programm prüft sie bei automatischen Updates selbst.
