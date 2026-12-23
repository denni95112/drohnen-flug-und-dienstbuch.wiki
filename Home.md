# Drohnen-Flug-und-Dienstbuch

Willkommen im Wiki zum **Drohnen-Flug-und-Dienstbuch**! Diese Anwendung unterstützt Drohnengruppen und BOS-Einheiten (Behörden und Organisationen mit Sicherheitsaufgaben) bei der Verwaltung von Flügen, Diensten und Einsätzen.

> [!WARNING]
> **Sie nutzen noch Version 1.1.8 oder älter?** Lesen Sie vor dem Update die Seite [Updates](Updates). Der alte Updater löscht die Datenbank, wenn sie im Programmordner liegt.

---

## Was ist das Drohnen-Flug-und-Dienstbuch?

Das Drohnen-Flug-und-Dienstbuch ist eine Webanwendung, mit der Sie:

- **Flüge dokumentieren** – Start und Landung mit Pilot, Drohne, Akku und Standort erfassen
- **Simulator-Stunden eintragen** – Gemeinsame Simulatorzeit für mehrere Piloten, zählt als Flugzeit
- **Dienste und Einsätze erfassen** – Übungen, Einsätze und Verwaltungstermine mit Teilnehmern eintragen
- **Piloten im Blick behalten** – Sehen, wer die Mindestflugzeit erfüllt hat
- **Standorte verwalten** – Flugstandorte mit GPS-Koordinaten anlegen
- **Dokumente bereitstellen** – PDFs für alle Nutzer zugänglich machen (z. B. Merkblätter, Checklisten)

Sie können die Anwendung im Browser öffnen oder auf dem Smartphone, Tablet oder Computer [als App installieren](PWA-installieren).

---

## So sieht die Anwendung aus

Am Computer steht das Menü links. Nach der Anmeldung sehen Sie das [Dashboard](Dashboard) mit allen Piloten:

![Dashboard am Computer](images/dashboard.png)

Auf dem Handy liegen die wichtigsten Seiten unten. Unter **„Mehr“** finden Sie alle weiteren. Die helle oder dunkle Ansicht richtet sich nach Ihrem Gerät und lässt sich im Menü umschalten.

<img src="images/handy-dashboard.png" alt="Dashboard auf dem Handy, helle Ansicht" width="260"> <img src="images/handy-dashboard-dunkel.png" alt="Dashboard auf dem Handy, dunkle Ansicht" width="260"> <img src="images/handy-menue.png" alt="Geöffnetes Menü „Mehr“ auf dem Handy" width="260">

Alle Menüpunkte erklärt die Seite [Menü und Hinweise](Kopfzeilen-Benachrichtigungen).

---

## Erste Schritte

1. **Einrichten** – Ist die Anwendung noch nicht eingerichtet, folgen Sie der [Einrichtung](Einrichtung).
2. **Anmelden** – Melden Sie sich mit dem gemeinsamen Passwort an, siehe [Anmeldung](Anmeldung-Login).
3. **Drohnen und Piloten anlegen** – Unter [Drohnen](Drohnen-verwalten) und [Piloten](Piloten-verwalten).
4. **Standort anlegen** – Legen Sie vor dem Flug unter [Standorte](Flugstandorte) den Flugstandort an.
5. **Flug starten** – Auf dem [Dashboard](Dashboard) mit **„Flug starten“**.

---

## Übersicht der Seiten

| Menüpunkt | Wiki-Seite | Kurzbeschreibung |
|-----------|------------|------------------|
| Start | [Dashboard](Dashboard) | Übersicht aller Piloten, Flüge starten und beenden |
| Flüge | [Alle Flüge anzeigen](Alle-Flüge-anzeigen) | Vergangene Flüge durchsuchen und anzeigen |
| Flüge | [Manueller Flugeintrag](Manueller-Flugeintrag) | Flug nachtragen |
| Dienste | [Dienstbuch](Dienstbuch) | Alle Dienste anzeigen und bearbeiten |
| Dienste | [Dienst hinzufügen](Dienst-hinzufügen) | Dienste, Einsätze und Verwaltungstermine anlegen |
| Piloten | [Piloten verwalten](Piloten-verwalten) | Piloten anlegen und bearbeiten |
| Simulator | [Simulator-Stunden](Simulator-Stunden) | Simulatorzeit für mehrere Piloten eintragen |
| Standorte | [Flugstandorte](Flugstandorte) | Start- und Landeorte anlegen |
| Drohnen | [Drohnen verwalten](Drohnen-verwalten) | Drohnen anlegen und verwalten |
| Akkus | [Akku-Übersicht](Akku-Übersicht) | Akkunutzung pro Drohne einsehen |
| Dokumente | [Dokumente](Dokumente) | PDF-Dokumente hochladen und herunterladen |
| Verwaltung | [Verwaltung](Admin-Seite) | Datenbank, Einstellungen, Logo und API-Tokens (nur Admins) |
| Datenbank-Update | [Datenbank-Update](Datenbank-Update) | Datenbank nach einem Versionswechsel anpassen |
| Als Admin anmelden | [Admin-Anmeldung](Admin-Login) | Rechte als Admin, Admin-Modus beenden |
| Über die App | [Über die App](Über) | Projekt, Kontakt und Version |
| Über die App | [Changelog](Changelog) | Änderungen aller Versionen |

Weitere Themen: [Anmeldung](Anmeldung-Login), [Einrichtung](Einrichtung), [Updates](Updates), [Menü und Hinweise](Kopfzeilen-Benachrichtigungen), [PWA – Als App installieren](PWA-installieren)

---

## Tipps für die Nutzung

- **Flugstandorte**: Beim Start eines Fluges stehen die Standorte der **letzten 7 Tage** zur Auswahl.
- **Einsatztagebuch**: Das [Drohnen-Einsatztagebuch](https://github.com/denni95112/drohnen-einsatztagebuch) kann Piloten, Drohnen und Standorte aus dem Flug- und Dienstbuch übernehmen und Flüge dorthin übertragen. Erstellen Sie dafür in der [Verwaltung](Admin-Seite) einen API-Token und tragen Sie ihn im Einsatztagebuch ein.
- **Admin-Passwort**: Damit bearbeiten und löschen Sie Flüge und Dienste, laden Dokumente hoch und öffnen die [Verwaltung](Admin-Seite).
- **Sicherung**: Laden Sie in der [Verwaltung](Admin-Seite) regelmäßig die Datenbank herunter.

---

## Hilfe und Kontakt

Der Menüpunkt **„Hilfe“** in der Anwendung öffnet dieses Wiki. Bei Fragen zum Projekt:

- **Website**: [https://open-drone-tools.de/](https://open-drone-tools.de/)
- **E-Mail**: info@open-drone-tools.de
