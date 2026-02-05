# Einrichtung

Die **Einrichtung** erscheint automatisch, wenn die Anwendung zum ersten Mal gestartet wird und noch keine Konfiguration vorhanden ist. Sie müssen sie nur **einmal** durchführen.

---

## Wann wird die Einrichtung angezeigt?

- Beim ersten Start der Anwendung
- Wenn die Konfigurationsdatei noch nicht existiert

---

## Welche Angaben sind nötig?

| Feld | Erklärung |
|------|-----------|
| **Logo** (optional) | Ein Bild, das oben in der Navigation angezeigt wird (z.B. Ihr Vereins- oder Feuerwehrlogo). Erlaubt: JPEG, PNG, GIF, SVG, WebP (max. 2 MB) |
| **WebApp Name** | Vollständiger Name Ihrer Anwendung, z.B. „Drohnendashboard Feuerwehr Musterstadt“ |
| **Short Name** | Kurzer Name, der unter dem App-Icon erscheint, wenn die WebApp installiert wird (z.B. „DB F Musterstadt“) |
| **Navigations-Titel** | Wird in der Kopfzeile angezeigt, oft identisch mit dem WebApp-Namen |
| **WebApp Passwort** | Das gemeinsame Passwort für alle Nutzer zum Einloggen |
| **Admin Passwort** | separates Passwort für erweiterte Funktionen (Bearbeiten, Löschen, Dokumente hochladen usw.) |
| **Einsatzdoku URL** | Wenn Sie das Drohnen-Einsatztagebuch nutzen: Link zu dieser Anwendung. Kann auch später in der Konfiguration ergänzt werden |
| **Datenbank-Pfad** | Wo die Daten gespeichert werden sollen. Es werden empfohlene Pfade angeboten; ein eigener Pfad ist möglich |

---

## Tipps zur Einrichtung

- **Datenbank-Pfad**: Speichern Sie die Datenbank idealerweise **außerhalb** des öffentlich zugänglichen Web-Verzeichnisses (z.B. unter `/var/data/` unter Linux). Der Standardpfad `db/` ist weniger sicher.
- **Admin-Passwort**: Merken Sie sich das Admin-Passwort gut – Sie brauchen es für alle Verwaltungsfunktionen.
- **Einsatzdoku**: Wenn Sie das Einsatztagebuch parallel nutzen, ist es sinnvoll, denselben Datenbank-Pfad zu verwenden, damit beide Anwendungen auf dieselben Daten zugreifen können.

Nach dem Absenden des Formulars wird die Datenbank eingerichtet. Danach können Sie sich mit dem WebApp-Passwort anmelden.

---

## Screenshots

*(Screenshots können hier eingefügt werden.)*
