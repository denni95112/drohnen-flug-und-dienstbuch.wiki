# Standorte

Unter **Standorte** legen Sie die **Start- und Landeorte** an. Beim Flugstart im [Dashboard](Dashboard) wählen Sie einen davon aus.

![Liste der Standorte, angemeldet als Admin](images/standorte.png)

---

## Wann muss ein Standort angelegt sein?

- Beim **Flugstart** im [Dashboard](Dashboard) stehen die Standorte der **letzten 7 Tage** zur Auswahl.
- Beim [Nachtragen eines Flugs](Manueller-Flugeintrag) stehen die Standorte zur Auswahl, die **am Tag des Flugs** angelegt wurden und höchstens 7 Tage alt sind.

Für einen Ort, an dem Sie später wieder fliegen, legen Sie den Standort deshalb neu an.

---

## Einen neuen Standort anlegen

1. Klicken Sie auf **„Standort anlegen“**.
2. Geben Sie den **Namen des Standorts** ein.
3. Klicken Sie auf **„Meine Position übernehmen“** oder tragen Sie **Breitengrad** und **Längengrad** von Hand ein. Beide Angaben sind Pflicht.
4. Ergänzen Sie bei Bedarf eine **Beschreibung**.
5. Der Haken bei **„Übungsflug“** ist gesetzt. Entfernen Sie ihn bei einem Einsatz.
6. Klicken Sie auf **„Standort anlegen“**.

![Dialog „Standort anlegen“](images/standort-anlegen.png)

### Position übernehmen

- Der Browser fragt nach der Erlaubnis für den Standort.
- Die Suche dauert bis zu 30 Sekunden. Danach steht unter der Schaltfläche, wie genau die Position ist.
- Die Funktion arbeitet nur, wenn Sie die App über **HTTPS** aufrufen.
- Wird keine Position gefunden, versuchen Sie es im Freien noch einmal oder tragen Sie die Koordinaten von Hand ein.

---

## Vorhandene Standorte

Die Liste zeigt die neuesten Standorte zuerst, jeweils mit:

- Name und Kennzeichnung **Einsatz** oder **Übung**
- Beschreibung
- Datum und Uhrzeit, Position und ID

Mit **„Nur Einsätze“** blenden Sie die Übungen aus. **„Karte“** öffnet die Position in Google Maps.

---

## Datei zu einem Standort

Zu jedem Standort können Sie **eine Datei** ablegen, zum Beispiel eine Karte oder Genehmigung.

1. Klicken Sie beim Standort auf **„Datei hochladen“** und wählen Sie die Datei.
2. Bestätigen Sie die Rückfrage.

Danach steht an dieser Stelle **„Datei herunterladen“**.

- Erlaubt sind PDF, JPG, PNG, GIF, DOC und DOCX mit höchstens **10 MB**.
- Ohne Anpassung nimmt PHP nur Dateien bis 2 MB an. Wie der Betreiber des Servers das ändert, steht unter [Dokumente](Dokumente).
- Die Datei wird verschlüsselt gespeichert.
- Eine hochgeladene Datei lässt sich **nicht mehr ersetzen**.

---

## Bearbeiten und löschen

| Aktion | Wer | Hinweis |
|--------|-----|---------|
| **Bearbeiten** | Nur Admins | Name, Beschreibung, „Angelegt am“ und „Übungsflug“. Die Position lässt sich nicht ändern, legen Sie dafür einen neuen Standort an. |
| **Löschen** | Alle Nutzer | Nur möglich, wenn für den Standort keine Flüge eingetragen sind. Eine hochgeladene Datei wird mit gelöscht. |
