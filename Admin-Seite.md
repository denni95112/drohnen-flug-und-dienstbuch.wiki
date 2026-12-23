# Verwaltung und API-Tokens

In der **Verwaltung** sichern Sie die Datenbank, ändern Name, Passwörter und Logo und erstellen **API-Tokens**. Die Seite ist nur für Admins sichtbar.

---

## Wo finde ich die Verwaltung?

1. Melden Sie sich [als Admin an](Admin-Login).
2. Klicken Sie im Menü auf **„Verwaltung“**. Auf dem Handy finden Sie den Punkt unter **„Mehr“**.

![Verwaltung](images/verwaltung.png)

---

## Datenbank

- **Datenbank herunterladen** – Speichert eine Sicherung, z. B. `flug-dienstbuch_backup_2026-12-23_142400.sqlite`. Bewahren Sie sie außerhalb des Servers auf.
- **Datenbank hochladen** – Spielt eine Sicherung ein (`.sqlite` oder `.db`) und **ersetzt alle Daten**. Die Anwendung prüft die Datei vorher. Ist sie keine gültige Datenbank dieser App, wird nichts geändert. Auch die API-Tokens haben danach den Stand der Sicherung.
- **Datenbank löschen** – Löscht nach einer Rückfrage alle Daten, z. B. Flüge, Dienste, Piloten und Drohnen, auch die API-Tokens. Laden Sie vorher eine Sicherung herunter.
- **Datenbank neu anlegen** – Erscheint nur, wenn es keine Datenbank gibt, und legt eine leere an.

> [!NOTE]
> Die Sicherung enthält nur die Datenbank. [Dokumente](Dokumente) und Dateien zu Standorten liegen verschlüsselt im Ordner `uploads/`, der Schlüssel dazu steht in `config/config.php`. Sichern Sie beides zusätzlich auf dem Server.

---

## Einstellungen

- **Name der Einheit** – Steht im Menü und auf der Anmeldeseite.
- **Neues Anmelde-Passwort** – Gilt für alle Nutzer. Danach müssen sich alle anderen Geräte neu anmelden.
- **Neues Admin-Passwort** – Gilt ab der nächsten [Admin-Anmeldung](Admin-Login).

---

## Logo

Das Logo erscheint im Menü am Computer und auf der Anmeldeseite.

- **Logo hochladen** – Erlaubt sind JPEG, PNG, GIF, SVG und WebP. Ein vorhandenes Logo wird ersetzt.
- **Logo löschen** – Entfernt das Logo nach einer Rückfrage.

Das Symbol der [installierten App](PWA-installieren) ändert sich dadurch nicht.

---

## API-Tokens

Mit einem API-Token greift ein anderes Programm **ohne Anmeldung** auf die Daten zu, zum Beispiel das [Drohnen-Einsatztagebuch](https://github.com/denni95112/drohnen-einsatztagebuch).

![API-Tokens](images/api-tokens.png)

### Token erstellen

1. Geben Sie unter **„Name des Tokens“** eine Bezeichnung ein, z. B. „Einsatztagebuch“.
2. Tragen Sie bei Bedarf unter **„Gültig bis (leer = unbegrenzt)“** Datum und Uhrzeit ein.
3. Klicken Sie auf **„Token erstellen“**.
4. Klicken Sie auf **„Token kopieren“** und bewahren Sie den Token sicher auf. Er wird **nur einmal** angezeigt.

### Vorhandene Tokens

Die Tabelle zeigt Name, Status, Erstellt, Zuletzt genutzt und Gültig bis.

| Status | Bedeutung |
|--------|-----------|
| **Aktiv** | Der Token funktioniert |
| **Abgelaufen** | Das Datum unter „Gültig bis“ ist vorbei |
| **Widerrufen** | Der Token wurde von einem Admin gesperrt |

Mit **„Widerrufen“** sperren Sie einen Token nach einer Rückfrage sofort und endgültig, zum Beispiel bei Verlust.

### Einsatztagebuch verbinden

1. Öffnen Sie im Einsatztagebuch die Verwaltung.
2. Tragen Sie unter **„Verbindung zum Flug- und Dienstbuch“** bei **„Adresse“** die Adresse Ihres Flug- und Dienstbuchs ein, z. B. `https://mein-server.de/flug-dienstbuch`.
3. Fügen Sie den Token bei **„API-Token“** ein.
4. Prüfen Sie die Verbindung mit **„Verbindung testen“** und klicken Sie auf **„Verbindung speichern“**.

Personal, Drohnen und Flugstandorte kommen danach aus dem Flug- und Dienstbuch, Flüge werden dorthin übertragen.

Eigene Programme senden den Token im Header `Authorization: Bearer <token>`.

---

## Weitere Verwaltung

- **Update-Tool** – Neue Version suchen und installieren, siehe [Updates](Updates)
- **Datenbank-Update** – Datenbank an die installierte Version anpassen, siehe [Datenbank-Update](Datenbank-Update)
- **Changelog** – Änderungen aller Versionen, siehe [Changelog](Changelog)
- **Über die App** – Autor, Kontakt und Lizenz, siehe [Über die App](Über)

---

## Hinweise

- **Token geheim halten**: Wer einen Token hat, kann Daten lesen, anlegen und löschen, auch Flüge und Dienste. Widerrufen Sie ihn, wenn er in falsche Hände geraten sein könnte.
- **Dateigröße**: Wie groß eine hochgeladene Datei sein darf, legt der Server fest (`upload_max_filesize` und `post_max_size` in der `php.ini`).
