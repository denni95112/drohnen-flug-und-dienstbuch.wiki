# Dashboard (Startseite)

Das Dashboard ist die **zentrale Startseite** der Anwendung. Sie öffnen es über den Menüpunkt **Start**. Hier sehen Sie alle aktiven Piloten auf einen Blick und können Flüge starten und beenden.

![Startseite mit Pilotenliste, Status und Flugzeit](images/dashboard.png)

---

## Was sehen Sie auf dem Dashboard?

Unter der Überschrift **„Wer fliegt?“** steht, wie viele Piloten in der Luft, startbereit und nicht startbereit sind. Darunter folgt die Pilotenliste in dieser Reihenfolge.

### Status der Piloten

| Status | Farbe | Bedeutung |
|--------|-------|-----------|
| **In der Luft** | Orange | Ein Flug läuft. Die Uhr zeigt die Flugzeit, darunter steht die Startzeit. |
| **Startbereit** | Grün | Die benötigten Flugminuten sind erreicht und der Pilot ist nicht gesperrt. |
| **Flugzeit fehlt** | Rot | Die benötigten Flugminuten der letzten 3 Monate sind noch nicht erreicht. Ein Flug kann trotzdem gestartet werden. |
| **Fernpilotenschein ungültig** | Rot | Beim Piloten ist die Sperre aktiviert und kein Schein ist gültig. **„Flug starten“** ist ausgegraut. Fehlt auch Flugzeit, stehen beide Hinweise da. |

### Flugzeit

- Der Balken zeigt die Flugminuten der **letzten 3 Monate**, zum Beispiel „58 von 45 min“. Der Strich in der Mitte markiert die benötigten Minuten.
- Der Balken ist grün, wenn die Minuten erreicht sind, sonst rot.
- Bei startbereiten Piloten steht **„nächster Flug bis …“**. Ab diesem Datum reicht die Flugzeit ohne weiteren Flug nicht mehr aus.
- Es zählen beendete Flüge, [nachgetragene Flüge](Manueller-Flugeintrag) und [Simulator-Stunden](Simulator-Stunden).

Die benötigten Minuten legen Sie unter [Piloten](Piloten-verwalten) fest.

### Suchen und filtern

- **Pilot suchen** – zeigt nur Piloten, deren Name den Suchtext enthält.
- **Alle**, **In der Luft**, **Startbereit** – schränkt die Liste auf diesen Status ein.

---

## Wie starte ich einen Flug?

1. Klicken Sie beim Piloten auf **„Flug starten“**.
2. Wählen Sie den **Standort**. Zur Auswahl stehen die Standorte der **letzten 7 Tage**. Fehlt der Standort, legen Sie ihn vorher unter [Standorte](Flugstandorte) an.
3. Wählen Sie die **Drohne**.
4. Geben Sie die **Akku-Nummer** ein (ab 1).
5. Klicken Sie auf **„Jetzt starten“**.

Gibt es nur einen Standort oder nur eine Drohne, ist die Auswahl schon eingetragen.

![Dialog „Flug starten“ mit Standort, Drohne und Akku-Nummer](images/flug-starten.png)

---

## Wie beende ich einen Flug?

1. Klicken Sie beim Piloten auf **„Landen“**.
2. Bestätigen Sie die Frage **„Flug beenden?“**.

---

## Auf dem Handy

Auf schmalen Bildschirmen liegt das Menü unten. Die übrigen Seiten finden Sie dort unter **Mehr**.

<img src="images/handy-dashboard.png" alt="Startseite auf dem Handy" width="300">

---

## Hinweise

- **Standort ist Pflicht**: Ohne einen Standort aus den letzten 7 Tagen können Sie auf dem Dashboard keinen Flug starten.
- **Mehrere Geräte**: Die Liste aktualisiert sich alle 30 Sekunden. Ist ein Pilot schon auf einem anderen Gerät gestartet, wird kein zweiter Flug angelegt.
- **Deaktivierte Piloten** fehlen in der Liste. Nur ein noch laufender Flug bleibt sichtbar, damit Sie ihn beenden können.
- **Simulator**: Simulatorzeit tragen Sie unter [Simulator](Simulator-Stunden) ein. In der Drohnenauswahl steht der Simulator nicht.
- **Erste Schritte**: Sind noch keine Piloten angelegt, zeigt das Dashboard drei Schritte bis zum ersten Flug: Drohnen, Piloten und Standort anlegen.
