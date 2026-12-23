# Dokumente

Unter **Dokumente** stellen Admins **PDF-Dateien** bereit, die alle angemeldeten Nutzer ansehen und herunterladen können, zum Beispiel Merkblätter, Checklisten oder Betriebsanleitungen.

![Liste der Dokumente, angemeldet als Admin](images/dokumente.png)

---

## Was kann ich mit Dokumenten machen?

| Aktion | Wer | Erklärung |
|--------|-----|-----------|
| **Suchen** | Alle Nutzer | Sucht in Dateiname und Beschreibung |
| **Vorschau** | Alle Nutzer | Öffnet das PDF in einem neuen Tab |
| **Herunterladen** | Alle Nutzer | Speichert das PDF auf dem Gerät |
| **Dokument hochladen** | Nur Admins | Fügt eine neue PDF-Datei hinzu |
| **Löschen** | Nur Admins | Entfernt das Dokument nach einer Rückfrage endgültig |

---

## Dokument hochladen (Admin)

1. Melden Sie sich als Admin an, siehe [Admin Login](Admin-Login).
2. Klicken Sie auf **„Dokument hochladen“**.
3. Wählen Sie eine **PDF-Datei** mit höchstens **10 MB** aus.
4. Geben Sie bei Bedarf eine **Beschreibung** ein. Sie erleichtert die Suche.
5. Klicken Sie im Dialog auf **„Dokument hochladen“**.

![Dialog „Dokument hochladen“](images/dokument-hochladen.png)

---

## Hinweise

- Die Dateien werden **verschlüsselt** auf dem Server gespeichert.
- Ohne Anpassung nimmt PHP nur Dateien bis 2 MB an. Für Dateien bis 10 MB setzt der Betreiber des Servers in der `php.ini` zum Beispiel `upload_max_filesize = 10M` und `post_max_size = 12M`.
- Ein Dokument lässt sich nicht ändern. Laden Sie die neue Fassung hoch und löschen Sie die alte.
