# Anmeldung

Ohne **Anmeldung** können Sie keine Flüge erfassen und keine Daten einsehen.

---

## So melden Sie sich an

1. Öffnen Sie die Adresse der Anwendung im Browser.
2. Geben Sie das **gemeinsame Passwort** ein. Alle Nutzer verwenden dasselbe Passwort, es gibt keine einzelnen Benutzerkonten.
3. Klicken Sie auf **„Anmelden“**.

![Anmeldeseite](images/anmeldung.png)

Danach öffnet sich das [Dashboard](Dashboard). Sie bleiben auf diesem Gerät **30 Tage** angemeldet.

---

## Abmelden

Klicken Sie im Menü auf **„Abmelden“**. Auf dem Handy finden Sie den Punkt unter **„Mehr“**.

---

## Hinweise

- **Falsches Passwort**: Nach **fünf Fehlversuchen** innerhalb von 15 Minuten sperrt der nächste Versuch die Anmeldung für **75 Minuten**, auch mit dem richtigen Passwort. Die Sperre gilt für die IP-Adresse. Nutzen mehrere Geräte denselben Internetanschluss, kann sie alle betreffen.
- **Passwort geändert**: Ändert ein Admin das Anmelde-Passwort, müssen sich alle anderen Geräte neu anmelden.
- **Passwort vergessen**: Fragen Sie Ihren Admin. Er kann in der [Verwaltung](Admin-Seite) unter „Einstellungen“ ein neues Anmelde-Passwort setzen, solange er selbst noch angemeldet ist.

---

## Passwort auf dem Server zurücksetzen

Kommt niemand mehr in die Anwendung oder ist das Admin-Passwort verloren, setzen Sie das Passwort in der Konfigurationsdatei zurück. Dafür brauchen Sie Zugriff auf den Server.

1. Sichern Sie die Datei `config/config.php`.
2. Erzeugen Sie den Hash des neuen Passworts:
   ```bash
   php -r 'echo password_hash("NeuesPasswort", PASSWORD_DEFAULT), PHP_EOL;'
   ```
3. Tragen Sie die Ausgabe in `config/config.php` zwischen einfachen Anführungszeichen ein: bei `password_hash` für das Anmelde-Passwort oder bei `admin_hash` für das Admin-Passwort.

Bereits angemeldete Geräte bleiben dabei angemeldet. Sollen sie sich neu anmelden müssen, ändern Sie das Anmelde-Passwort stattdessen in der [Verwaltung](Admin-Seite).

> [!WARNING]
> Löschen Sie `config/config.php` nicht, um die Einrichtung zu wiederholen. Die Datei enthält den Schlüssel für die hochgeladenen Dokumente und Standort-Dateien. Ohne ihn lassen sie sich nicht mehr öffnen.
