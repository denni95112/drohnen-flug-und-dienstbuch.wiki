# Piloten

Unter **Piloten** legen Sie alle Drohnenpiloten an und bearbeiten ihre Daten. Das können alle angemeldeten Nutzer. Aktive Piloten erscheinen im [Dashboard](Dashboard) und in den Auswahllisten.

![Liste der Piloten mit Status und Fernpilotenscheinen](images/piloten.png)

---

## Neuen Piloten anlegen

1. Klicken Sie auf **„Pilot anlegen“**.
2. Geben Sie den **Namen** ein.
3. Passen Sie bei Bedarf den Wert bei **„Benötigte Flugminuten in 3 Monaten“** an (Vorgabe: 45). Es zählt immer der Zeitraum der letzten 3 Monate bis heute.
4. Optional: **A1/A3 Fernpilotenschein** und **A2 Fernpilotenschein** mit **Nummer** und **Gültig bis**
5. Optional: **„Sperren, wenn kein Schein gültig ist“**
6. Klicken Sie auf **„Pilot anlegen“**.

![Dialog „Pilot anlegen“](images/pilot-anlegen.png)

---

## Vorhandene Piloten

Zu jedem Piloten sehen Sie die benötigten Flugminuten, die ID, beide Fernpilotenscheine und den Status:

| Status | Bedeutung |
|--------|-----------|
| **Aktiv** | Der Pilot steht im Dashboard und in den Auswahllisten. |
| **Gesperrt, kein gültiger Schein** | Die Sperre ist aktiviert und kein Schein ist gültig. |
| **Deaktiviert** | Der Pilot ist ausgeblendet, seine Flüge bleiben erhalten. |

Läuft ein Schein in den nächsten 60 Tagen ab, steht dort zum Beispiel **„Läuft in 30 Tagen ab“**. Ist er nicht mehr gültig, steht dort **„Abgelaufen“**.

Mit **„Sortieren nach“** ordnen Sie die Liste nach **Name**, **ID**, **Ablauf A1/A3** oder **Ablauf A2**. Bei den Ablaufdaten steht der Schein oben, der zuerst abläuft. Piloten ohne Ablaufdatum stehen am Ende.

---

## Sperre bei ungültigem Fernpilotenschein

Ist **„Sperren, wenn kein Schein gültig ist“** aktiviert, kann der Pilot im Dashboard keinen Flug starten. Es lassen sich für ihn auch keine Flüge [nachtragen](Manueller-Flugeintrag).

- **Ein** gültiger Schein genügt, A1/A3 oder A2.
- Entscheidend ist das Datum bei **„Gültig bis“**. Am letzten Gültigkeitstag gilt der Schein noch. Ohne Datum gilt er nicht als gültig.
- [Simulator-Stunden](Simulator-Stunden) können Sie trotz Sperre eintragen.

---

## Piloten bearbeiten, deaktivieren oder löschen

- **Bearbeiten** – Sie können alle Angaben ändern und mit **„Änderungen speichern“** übernehmen.
- **Deaktivieren** – Setzen Sie beim Bearbeiten den Haken **„Pilot deaktivieren“**. Der Pilot fehlt dann auf der Startseite und in den Auswahllisten. Ohne den Haken ist er wieder aktiv.
- **Löschen** – Das ist nur möglich, wenn für den Piloten keine Flüge eingetragen sind. Auch Simulator-Stunden zählen als Flüge.

> [!WARNING]
> Beim Löschen verschwindet der Pilot auch aus den Teilnehmerlisten im [Dienstbuch](Dienstbuch), und die Personenstunden sinken. War er bei Diensten dabei, deaktivieren Sie ihn stattdessen.
