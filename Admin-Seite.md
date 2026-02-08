# Admin-Seite (Verwaltung & API-Tokens)

Die **Admin-Seite** ist die zentrale Verwaltungsoberfläche für Administratoren. Sie ist nur nach [Admin-Login](Admin-Login) erreichbar und bietet Zugriff auf Datenbank, Einstellungen, Logo, **API-Tokens** und weitere Verwaltungstools.

---

## Wo finde ich die Admin-Seite?

1. Als [Admin anmelden](Admin-Login).
2. Im Menü **Verwaltung** (oder über die Navigation) auf **„Admin“** klicken – in vielen Setups öffnet sich zuerst das Admin-Login-Modal; nach erfolgreicher Anmeldung können Sie zur Admin-Seite navigieren (z. B. über einen Link „Admin“ oder „Verwaltung“ im Menü).
3. Direkt: `pages/admin.php` (z. B. `http://ihre-domain/pages/admin.php`).

---

## Bereiche der Admin-Seite

### Datenbank

- **Datenbank herunterladen** – Sichern Sie die SQLite-Datei als Backup (z. B. `flug-dienstbuch_backup_YYYY-MM-DD_HHMMSS.sqlite`).
- **Datenbank hochladen** – Ersetzen Sie die aktuelle Datenbank durch eine hochgeladene Datei (.sqlite, .db). Achtung: Alle bestehenden Daten werden überschrieben.
- **Datenbank neu anlegen** – Falls keine Datenbank existiert: Weiterleitung zum Setup, um eine neue Datenbank anzulegen.
- **Datenbank löschen** – Entfernt die Datenbankdatei (mit Bestätigung). Alle Daten gehen verloren.

### Einstellungen

- **Name der Einheit** – Der Anzeigename in der Kopfzeile („Navigations-Titel“). Änderung wirkt sofort.
- **Admin-Passwort ändern** – Neues Passwort für den Admin-Login setzen.
- **Anmelde-Passwort ändern** – Neues gemeinsames Passwort für alle Nutzer setzen.

### Logo

- **Logo hochladen** – Neues Logo auswählen und speichern (z. B. für Kopfzeile oder PWA). Erlaubte Formate: JPEG, PNG, GIF, SVG, WebP.
- **Logo löschen** – Aktuelles Logo entfernen (mit Bestätigung).

### API-Tokens

API-Tokens ermöglichen den **Zugriff auf die API ohne Anmeldung im Browser** – z. B. für das [Drohnen-Einsatztagebuch](https://github.com/denni95112/drohnen-einsatztagebuch), das Piloten, Drohnen und Flugstandorte per API abrufen und Flüge übertragen kann.

- **Neuer Token erstellen**
  - **Name** – Bezeichnung (z. B. „Einsatztagebuch“), Pflichtfeld.
  - **Ablauf (optional)** – Datum/Uhrzeit, bis wann der Token gültig ist. Leer = kein Ablauf.
  - Nach „Token erstellen“ wird der **Token-Wert nur einmal** angezeigt. Ihn kopieren und sicher aufbewahren – er wird später nicht wieder angezeigt.

- **Vorhandene Tokens**
  - Tabelle mit: Name, Erstellt, Zuletzt genutzt, Läuft ab, Status (aktiv/abgelaufen).
  - **Token widerrufen** – Macht einen Token sofort ungültig (z. B. bei Verlust oder bei Wechsel der Integration).

**Verwendung des Tokens (z. B. im Einsatztagebuch):**  
API-URL = Basis-URL Ihres Flug-Dienstbuchs (z. B. `https://mein-server.de/flug-dienstbuch`). Token im Einsatztagebuch unter Einrichtung oder Administration eintragen. Die API erwartet den Token im Header: `Authorization: Bearer <token>`.

### Weitere Verwaltung

- **Update-Tool öffnen** – Link zum integrierten Updater.
- **Changelog** – Änderungshistorie der Anwendung.
- **Über** – Projekt- und Versionsinformationen.
- **Datenbank-Update** – Migrationen ausführen (z. B. nach einem Software-Update).

---

## Hinweise

- **Nur für Admins**: Die Admin-Seite ist nur sichtbar und erreichbar, wenn Sie als Admin angemeldet sind.
- **Token-Sicherheit**: API-Tokens haben dieselben Rechte wie ein angemeldeter Admin (je nach API). Token geheim halten und bei Verdacht widerrufen.
- **Backup**: Vor Datenbank-Upload oder -Löschung empfiehlt sich ein Download der aktuellen Datenbank als Backup.

---
