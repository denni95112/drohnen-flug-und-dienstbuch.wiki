# Einrichtung

Die **Einrichtung** erscheint beim ersten Aufruf der Anwendung, solange die Datei `config/config.php` fehlt. Sie führen sie **einmal** durch. Danach ist die Seite gesperrt.

---

## Voraussetzungen

- PHP 7.4 oder neuer mit der Erweiterung **SQLite3**
- Für das [Update-Tool](Updates) zusätzlich die PHP-Erweiterung **zip**
- Der Webserver braucht Schreibrechte im Ordner der Anwendung und im Ordner der Datenbank

---

## Welche Angaben sind nötig?

Alle Felder ohne den Zusatz „optional“ sind Pflichtfelder.

### Eure Einheit

| Feld | Erklärung |
|------|-----------|
| **Name der App** | Vollständiger Name, z. B. „Drohnendashboard Feuerwehr Musterstadt“ |
| **Kurzname** | Steht unter dem App-Symbol, wenn Sie die Anwendung [als App installieren](PWA-installieren), z. B. „DB F Musterstadt“ |
| **Name der Einheit** | Steht im Menü und auf der Anmeldeseite, z. B. „Drohnengruppe Musterstadt“ |
| **Logo (optional)** | Erscheint im Menü und auf der Anmeldeseite. JPEG, PNG, GIF, SVG oder WebP, höchstens 2 MB |

### Passwörter

| Feld | Erklärung |
|------|-----------|
| **Anmelde-Passwort** | Gemeinsames Passwort für alle Nutzer |
| **Admin-Passwort** | Schaltet nach der Anmeldung die [Admin-Funktionen](Admin-Login) frei |

### Datenbank

| Feld | Erklärung |
|------|-----------|
| **Speicherort** | Vorgeschlagene Pfade für Ihr Betriebssystem oder „Eigener Pfad“ |
| **Eigener Pfad** | Erscheint nur bei der Auswahl „Eigener Pfad“. Er enthält auch den Dateinamen, z. B. `/var/data/drone-dashboard-database.sqlite` |

### Einsatztagebuch

| Feld | Erklärung |
|------|-----------|
| **Adresse (optional)** | Adresse Ihres Drohnen-Einsatztagebuchs. Im Menü erscheint dann der Punkt „Einsatztagebuch“ |

Klicken Sie zum Schluss auf **„App einrichten“**. Die Anwendung legt die Datenbank an und zeigt die [Anmeldeseite](Anmeldung-Login).

---

## Tipps zur Einrichtung

- **Datenbank außerhalb des Web-Verzeichnisses**: Am sichersten ist ein Pfad wie `/var/data/` unter Linux oder `C:/data/` unter Windows. Bei `db/` liegt die Datenbank im Ordner der Anwendung. Dort schützt sie unter Apache die mitgelieferte `.htaccess` (mit `AllowOverride All`). Für Nginx und IIS stehen die nötigen Regeln in der [README](https://github.com/denni95112/drohnen-flug-und-dienstbuch#-sicherheit).
- **Eigene Datenbank für jede App**: Verwenden Sie für das Einsatztagebuch **nicht** dieselbe Datenbankdatei. Beide Apps haben getrennte Datenbanken und tauschen Daten über einen API-Token aus, siehe [Einsatztagebuch verbinden](Admin-Seite#einsatztagebuch-verbinden).
- **Passwörter aufbewahren**: Vergessene Passwörter lassen sich nur mit Zugriff auf den Server [zurücksetzen](Anmeldung-Login#passwort-auf-dem-server-zurücksetzen), wenn kein Admin mehr angemeldet ist.

---

## Später ändern

| Angabe | Wo |
|--------|----|
| Name der Einheit, Passwörter, Logo | [Verwaltung](Admin-Seite) |
| Adresse des Einsatztagebuchs | `config/config.php`, Eintrag `external_documentation_url` |
| Speicherort der Datenbank | `config/config.php`, Eintrag `database_path`. Verschieben Sie auch die Datei selbst |
| Name der App, Kurzname | `manifest.json`, Einträge `name` und `short_name` |
