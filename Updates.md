# Updates

Neue Versionen installieren Admins mit dem **Update-Tool** in der Anwendung oder von Hand.

> [!WARNING]
> **Vor dem Update von Version 1.1.9 oder älter unbedingt lesen:** Der Updater bis 1.1.8 löscht Dateien, die nicht zum Release gehören. Liegt die Datenbank im Programmordner (z. B. `db/drone-dashboard-database.sqlite`), **wird sie beim Update gelöscht**. Der Updater von 1.1.9 löscht Programmdateien, wenn das Release auf dem Server nicht vollständig entpackt wurde. Ersetzen Sie zuerst den Updater, wie unten beschrieben.

---

## Von Version 1.1.9 oder älter aktualisieren

Welche Version installiert ist, steht am Ende jeder Seite. Sie brauchen Zugriff auf die Dateien auf dem Server, z. B. per FTP oder SSH.

1. Öffnen Sie als Admin die Admin-Seite und laden Sie die **Datenbank herunter**. Bewahren Sie die Datei außerhalb des Servers auf. Vor Version 1.1.4 gibt es diese Seite nicht. Kopieren Sie dann die Datenbankdatei vom Server.
2. Laden Sie auf GitHub beim [neuesten Release](https://github.com/denni95112/drohnen-flug-und-dienstbuch/releases/latest) **„Source code (zip)“** herunter und entpacken Sie die Datei.
3. Ersetzen Sie auf dem Server die Datei `updater/updater.php` durch die Datei aus dem Release.
4. Starten Sie **erst danach** das Update im Update-Tool.
5. Führen Sie das [Datenbank-Update](Datenbank-Update) aus.

Vor Version 1.1.0 gibt es kein Update-Tool. [Aktualisieren Sie dann von Hand](#von-hand-aktualisieren).

Ersetzen Sie die Datei auch, wenn Ihre Datenbank außerhalb des Programmordners liegt. Der Updater bis 1.1.8 erneuert sich beim Update nicht selbst und löscht auch andere eigene Dateien im Programmordner.

---

## Ab Version 1.1.10 aktualisieren

1. Melden Sie sich [als Admin an](Admin-Login).
2. Laden Sie in der [Verwaltung](Admin-Seite) mit **„Datenbank herunterladen“** eine Sicherung herunter.
3. Klicken Sie im Menü auf **„Version … verfügbar“** oder in der Verwaltung auf **„Update-Tool“**.
4. Lesen Sie die angezeigten Änderungen. Mit **„Auf Updates prüfen“** suchen Sie erneut nach einer neuen Version.
5. Klicken Sie auf **„Jetzt aktualisieren“** und bestätigen Sie die Rückfrage.
6. Lassen Sie die Seite offen, bis **„Update abgeschlossen“** erscheint. Das kann einige Minuten dauern.
7. Klicken Sie auf **„Seite neu laden“**.
8. Steht im Menü **„Datenbank-Update“** mit einem farbigen Punkt, führen Sie es aus, siehe [Datenbank-Update](Datenbank-Update).

### Was macht das Update-Tool?

- Es legt vorher ein Backup im Ordner `backups/` der Anwendung an. Die Datenbank ist darin **nur** enthalten, wenn sie im Ordner `db/` liegt.
- Konfiguration, hochgeladene Dateien und Datenbank bleiben unverändert.
- Schlägt das Update fehl, stellt es den alten Stand wieder her.
- Alte Backups löscht es nicht. Entfernen Sie nicht mehr benötigte Backups auf dem Server von Hand.

---

## Von Hand aktualisieren

Dieser Weg eignet sich, wenn das Update-Tool nicht funktioniert.

1. Laden Sie als Admin die Datenbank herunter und sichern Sie den Ordner der Anwendung auf dem Server.
2. Laden Sie beim [neuesten Release](https://github.com/denni95112/drohnen-flug-und-dienstbuch/releases/latest) **„Source code (zip)“** herunter und entpacken Sie die Datei.
3. Kopieren Sie den **Inhalt** des entpackten Ordners über die vorhandenen Dateien und überschreiben Sie diese. Kopieren Sie auch die Datei `.htaccess` mit, sie kann als versteckte Datei ausgeblendet sein. Eigene Änderungen daran müssen Sie danach wieder eintragen.
4. **Löschen Sie den alten Ordner nicht.** Darin liegen Ihre Daten: `config/config.php`, `uploads/`, `manifest.json` und bei der Einstellung `db/` auch die Datenbank.
5. Melden Sie sich [als Admin an](Admin-Login) und führen Sie das [Datenbank-Update](Datenbank-Update) aus.

---

## Wenn es nicht klappt

| Problem | Lösung |
|---------|--------|
| **App nach dem Update nicht erreichbar**, z. B. „View file not found“ | Es fehlen Programmdateien. Spielen Sie die Version [von Hand](#von-hand-aktualisieren) noch einmal ein. Ihre Daten bleiben erhalten |
| **„Das Release konnte nicht vollständig entpackt werden“** | Auf dem Server fehlt Speicherplatz, auch im temporären Ordner von PHP. An der App wurde nichts geändert |
| **„Updates sind noch nicht möglich“** | Auf dem Server fehlt die PHP-Erweiterung `zip`. Das Update-Tool zeigt die Schritte zur Installation an |
| **„Datei konnte nicht geschrieben werden (Schreibrechte prüfen)“** | Der Webserver braucht Schreibrechte im gesamten Ordner der Anwendung |
| **„Die Suche nach Updates hat nicht geklappt“** | Der Server konnte die Versionen nicht von GitHub laden. Prüfen Sie seine Internetverbindung. Meldet das Protokoll einen Zertifikatsfehler, legen Sie die Datei [cacert.pem](https://curl.se/ca/cacert.pem) in den Ordner der Anwendung. Sonst aktualisieren Sie von Hand |

Das Protokoll des Update-Tools liegt auf dem Server in `logs/updater.log`.
